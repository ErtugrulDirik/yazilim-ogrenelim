---
title: "17.18 Kategori teorisi 2"
description: "Funktorlar arasındaki oklar: doğal dönüşümler ve doğallık kare; monad, saf ve bağla işlemleri ve üç yasası; Option ile başarısız olabilen hesaplar, durum monadı; C++23'te optional::and_then; katamorfizma (fold) ve anamorfizma (unfold), hilomorfizma; bir ifade dilinin değerlendiricisini, optimize edicisini, C yazıcısını ve yığın makinesi derleyicisini katlama olarak yazmak; Lean'de optimizasyonun ve derleyicinin doğruluk ispatı ve iki doğru dönüşümün bileşkesinin doğruluğu; C++'ta aynı zincirle C kodu üretip derlemek."
---

Ders 17.17'de nesneler, oklar ve funktorlar vardı. Bu ders bir kat yukarı çıkıyor: funktorların **arasındaki** oklar (doğal dönüşümler), bir funktorun kendisiyle bileşmesi (monad) ve bir veri yapısını yapısına göre tek bir kalıpla tüketmek (katamorfizma). Sonunda bunları birleştirip bu fazın ana iddiasını küçük ama tam bir örnekte ispatlıyoruz: bir kod üreticisi, anlamı koruyan dönüşümlerin bileşkesidir ve bileşkenin doğruluğu parçaların doğruluğundan gelir.

---

## 1. Doğal dönüşümler

İki funktor *F* ve *G* arasında bir **doğal dönüşüm** η, her tip α için bir $\eta_\alpha : F\,\alpha \to G\,\alpha$ fonksiyonu; öyle ki her $f : \alpha \to \beta$ için

$$
G f \circ \eta_\alpha = \eta_\beta \circ F f
$$

```text
   F α ──η_α──→ G α
    │            │
 F f│            │G f
    ↓            ↓
   F β ──η_β──→ G β
```

Kare "değişmeli": iki yoldan gidince aynı sonuç. Programlamada bir doğal dönüşüm, kabın **şeklini** değiştiren ama elemanlara dokunmayan çokbiçimli bir fonksiyon: listenin başını almak (`List → Option`), ters çevirmek (`List → List`), bir ağacı listeye düzleştirmek. Elemanlara dokunmadığı için önce elemanları dönüştürüp sonra şekli değiştirmek, önce şekli değiştirip sonra elemanları dönüştürmekle aynı. Ders 17.13'teki "bedava teoremler" tam olarak bu kare: parametrik her `∀α. F α → G α` fonksiyonu doğal.

```text
-- ---- dogal donusum: her α icin List α → Option α, eslemeyle yer degistirir
def bas? : List α → Option α
  | []     => none
  | a :: _ => some a

theorem bas_dogal (f : α → β) (xs : List α) : bas? (xs.map f) = (bas? xs).map f := by
  cases xs <;> rfl
```

İspat iki durumla (`[]` ve `a :: _`) ve `rfl`: Lean karenin iki yolunu da hesaplayıp aynı terimi buluyor.

## 2. Monad

Bir **monad**, bir funktor *M* ve iki işlem:

$$
\mathrm{saf} : \alpha \to M\,\alpha \qquad \mathrm{bagla} : M\,\alpha \to (\alpha \to M\,\beta) \to M\,\beta
$$

ve üç yasa (Haskell'de `return` ve `>>=`):

$$
\begin{aligned}
\mathrm{bagla}\ (\mathrm{saf}\ a)\ k &= k\ a & \text{(sol birim)}\\
\mathrm{bagla}\ m\ \mathrm{saf} &= m & \text{(sağ birim)}\\
\mathrm{bagla}\ (\mathrm{bagla}\ m\ k)\ h &= \mathrm{bagla}\ m\ (\lambda a.\ \mathrm{bagla}\ (k\ a)\ h) & \text{(birleşme)}
\end{aligned}
$$

Sezgi: $M\,\alpha$, "α üreten bir **hesaplama**" (başarısız olabilen, durum taşıyan, birden çok sonuç veren, girdi/çıktı yapan...). `saf` hiçbir şey yapmayan bir hesaplama; `bagla` iki hesaplamayı **sıralıyor**: birincinin sonucunu ikinciye veriyor. Yasalar, Ders 17.17'deki kategori yasalarının hesaplamalar için hali: `saf` birim, sıralama birleşmeli. Kleisli kategorisi denen yapıda oklar $\alpha \to M\,\beta$ biçimindeki fonksiyonlar, bileşke `bagla` ile; monad yasaları o kategorinin yasaları.

Neden önemli? Ders 17.4'te ihtiyaç ile çağrının yan etkileri öngörülemez kıldığını gördük. Moggi (1989) yan etkileri **tipte** göstermeyi önerdi: yan etkili bir hesaplamanın tipi `M α`, saf bir değerinki `α`. Wadler (1992) bunu Haskell'e taşıdı; `IO` monadı Haskell programlarının girdi/çıktısını sıralıyor. Monad, Kucuk'taki `;`'nin genellemesi: "önce bunu yap, sonucunu kullanarak şunu yap".

**Option monadı:** hesaplama başarısız olabilir. `bagla none k = none`: bir adım başarısız olursa gerisi atlanıyor.

```text
-- ---- monad: saf (return) ve bagla (>>=), uc yasa
def bagla : Option α → (α → Option β) → Option β
  | none,   _ => none
  | some a, k => k a

theorem sol_birim (a : α) (k : α → Option β) : bagla (some a) k = k a := rfl
theorem sag_birim (m : Option α) : bagla m some = m := by cases m <;> rfl
theorem birlesme (m : Option α) (k : α → Option β) (h : β → Option γ) :
    bagla (bagla m k) h = bagla m (fun a => bagla (k a) h) := by cases m <;> rfl

-- basarisiz olabilen hesap: sifira bolme
def bolm (a b : Nat) : Option Nat := if b = 0 then none else some (a / b)
#eval bagla (bolm 100 5) (fun x => bolm x 2)
#eval bagla (bolm 100 0) (fun x => bolm x 2)

-- durum monadi: σ → α × σ; sayac ile agac etiketleme
def Durum (σ α : Type) := σ → α × σ
def Durum.saf (a : α) : Durum σ α := fun s => (a, s)
def Durum.bagla (m : Durum σ α) (k : α → Durum σ β) : Durum σ β := fun s => let (a, s') := m s; k a s'
def yeniNo : Durum Nat Nat := fun n => (n, n + 1)

inductive Agac where
  | yaprak : String → Agac
  | dugum  : Agac → Agac → Agac
deriving Repr

def etiketle : Agac → Durum Nat (List (String × Nat))
  | .yaprak s  => Durum.bagla yeniNo (fun n => Durum.saf [(s, n)])
  | .dugum l r => Durum.bagla (etiketle l) (fun a => Durum.bagla (etiketle r) (fun b => Durum.saf (a ++ b)))
#eval (etiketle (.dugum (.yaprak "x") (.dugum (.yaprak "y") (.yaprak "z"))) 0).1
```

`sag_birim` ve `birlesme` iki durumla ispatlanıyor, `sol_birim` tanım gereği. Ders 17.10'daki sıfıra bölme: `bolm` 0 bölende `none` dönüyor ve zincir kendiliğinden duruyor.

C++23'te `std::optional`'ın `and_then`'i tam bu `bagla`:

```cpp
// monad.cpp: optional bir monad gibi: and_then = bagla (>>=) (Ders 17.18).
#include <cstdio>
#include <optional>
#include <string>

std::optional<int> sayi_oku(const std::string &s) {
    if (s.empty()) return std::nullopt;
    int r = 0;
    for (char c : s) { if (c < '0' || c > '9') return std::nullopt; r = r * 10 + (c - '0'); }
    return r;
}
std::optional<int> bol(int a, int b) { return b ? std::optional<int>(a / b) : std::nullopt; }

// iki sayiyi oku ve bol: her adim basarisiz olabilir; and_then hatayi kendiliginden yayar
std::optional<int> hesap(const std::string &x, const std::string &y) {
    return sayi_oku(x).and_then([&](int a) {
        return sayi_oku(y).and_then([&](int b) { return bol(a, b); });
    });
}

int main() {
    const char *girdiler[][2] = {{"100", "7"}, {"100", "0"}, {"1x0", "7"}, {"", "3"}};
    for (auto &g : girdiler) {
        auto r = hesap(g[0], g[1]);
        printf("hesap(\"%s\", \"%s\") = %s\n", g[0], g[1], r ? std::to_string(*r).c_str() : "yok");
    }
    // monad yasalari, bir ornekte: sol birim, sag birim
    auto k = [](int a) { return bol(a, 3); };
    printf("sol birim: %d   sag birim: %d\n", std::optional<int>(12).and_then(k) == k(12),
           sayi_oku("42").and_then([](int a) { return std::optional<int>(a); }) == sayi_oku("42"));
}
```

```text
$ clang++ -std=c++23 -O2 -o monad monad.cpp && ./monad
hesap("100", "7") = 14
hesap("100", "0") = yok
hesap("1x0", "7") = yok
hesap("", "3") = yok
sol birim: 1   sag birim: 1
```

Üç başarısızlık türü (sıfır bölen, sayı olmayan girdi, boş girdi) tek bir yoldan, hiçbir `if` yazmadan yayıldı. Rust'ın `?` işleci, Swift'in `try`'ı, JavaScript'in `?.`'sı aynı monadın sözdizimi şekerleri.

**Durum monadı:** $\mathrm{Durum}\ \sigma\ \alpha = \sigma \to \alpha \times \sigma$, bir durum alıp bir sonuç ve yeni bir durum döndüren hesaplama. `bagla`, durumu bir adımdan ötekine **gizlice** taşıyor; Kucuk'taki σ'nın fonksiyonel karşılığı. Yukarıdaki kesitin sonundaki `etiketle`, bir ağacın yapraklarını sırayla numaralıyor; sayaç hiçbir değişkene atanmadan, yalnızca bağlamalarla ilerliyor. Çıktısı (Bölüm 4'teki `lean` çalıştırmasının üçüncü satırı) `[("x", 0), ("y", 1), ("z", 2)]`.

## 3. Katamorfizma ve anamorfizma

Ders 17.14'te özyinelemeli tiplerin denklemlerini yazdık: $L = 1 + A \times L$. Bu denklemin sağ tarafı bir funktor: $F\,X = 1 + A \times X$. Bir **cebir**, $F\,C \to C$ biçiminde bir fonksiyon: "boş liste için bir *C*, bir eleman ve bir *C* için bir *C*". **Katamorfizma** (fold, katlama), bir cebirden yapının tamamını tüketen tek fonksiyonu kuruyor: her kurucuyu cebirdeki karşılığıyla değiştir.

İfade ağacı için $F\,X = \mathbb{N} + \mathit{Ad} + X \times X + X \times X$ ve `Ifade.katla` dört fonksiyon alıyor: sayı, değişken, toplama ve çarpma için:

```text
-- ---- katamorfizma: ifade agaci uzerinde fold; her yorum bir cebir
inductive Ifade where
  | sayi : Nat → Ifade
  | dg : String → Ifade
  | topla : Ifade → Ifade → Ifade
  | carp : Ifade → Ifade → Ifade
deriving Repr

def Ifade.katla (s : Nat → α) (d : String → α) (t c : α → α → α) : Ifade → α
  | sayi n    => s n
  | dg x      => d x
  | topla a b => t (katla s d t c a) (katla s d t c b)
  | carp a b  => c (katla s d t c a) (katla s d t c b)

def deger (ρ : String → Nat) : Ifade → Nat := Ifade.katla id ρ (· + ·) (· * ·)
def boyut : Ifade → Nat := Ifade.katla (fun _ => 1) (fun _ => 1) (fun a b => a + b + 1) (fun a b => a + b + 1)
def cKodu : Ifade → String := Ifade.katla toString id (fun a b => s!"({a} + {b})") (fun a b => s!"({a} * {b})")
```

```text
-- ---- optimizasyon de bir katlama: sabit katlama ve x*1, x+0 sadelestirmesi
def sade (a : Ifade) : Ifade := match a with
  | .topla (.sayi 0) b => b
  | .topla b (.sayi 0) => b
  | .carp (.sayi 1) b  => b
  | .carp b (.sayi 1)  => b
  | .topla (.sayi x) (.sayi y) => .sayi (x + y)
  | .carp (.sayi x) (.sayi y)  => .sayi (x * y)
  | e => e

def opt : Ifade → Ifade := Ifade.katla .sayi .dg (fun a b => sade (.topla a b)) (fun a b => sade (.carp a b))

theorem sade_dogru (ρ : String → Nat) (e : Ifade) : deger ρ (sade e) = deger ρ e := by
  unfold sade
  split <;> simp_all [deger, Ifade.katla]

theorem opt_dogru (ρ : String → Nat) (e : Ifade) : deger ρ (opt e) = deger ρ e := by
  induction e with
  | sayi n => rfl
  | dg x => rfl
  | topla a b iha ihb =>
    show deger ρ (sade (.topla (opt a) (opt b))) = _
    rw [sade_dogru]; simp [deger, Ifade.katla] at *; rw [iha, ihb]
  | carp a b iha ihb =>
    show deger ρ (sade (.carp (opt a) (opt b))) = _
    rw [sade_dogru]; simp [deger, Ifade.katla] at *; rw [iha, ihb]
```
 Bir ifade üzerindeki her yapısal özyinelemeli fonksiyon bir katlama:

- `deger`: sayıya kimlik, değişkene ortam, toplamaya `+`, çarpmaya `*`.
- `boyut`: her yaprağa 1, her düğüme iki alt boyutun toplamı artı 1.
- `cKodu`: her düğüme parantezli bir C ifadesi metni. **Bir kod üreticisi bir katamorfizma**: AST'den hedef dilin metnine.
- `opt`: her düğümü önce alt düğümleri optimize ettikten sonra `sade` ile sadeleştir; aşağıdan yukarıya bir **dönüşüm**, Faz 16.10'daki sabit katlama.

Katamorfizmanın gücü bir genel teoremde: iki katlamayı art arda yapmak bazen tek bir katlamaya **birleştirilebiliyor** (fold fusion), ara yapı hiç kurulmadan. Ders 17.17'deki eşleme birleştirmenin genellemesi.

**Anamorfizma** (unfold, açılım) tersi: bir tohumdan, her adımda "dur ya da bir eleman ve yeni tohum" diyen bir fonksiyonla bir yapı **üretiyor**. **Hilomorfizma**, bir açılımın ardından bir katlama: özyinelemenin kendisi. Faktöriyel = (*n*, *n* − 1, ..., 1) listesini aç, çarpımla katla:

```cpp
// kata.cpp: katamorfizma (fold) ve anamorfizma (unfold); kod uretimi bir katlama (Ders 17.18).
#include <cstdio>
#include <cstdlib>
#include <functional>
#include <memory>
#include <optional>
#include <string>
#include <vector>

// ---- liste uzerinde: unfold bir tohumdan liste uretir, fold listeyi tek degere indirir
template <typename T, typename S>
std::vector<T> acilim(S tohum, std::function<std::optional<std::pair<T, S>>(S)> adim) {
    std::vector<T> r;
    while (auto p = adim(tohum)) { r.push_back(p->first); tohum = p->second; }
    return r;
}
template <typename T, typename A>
A katla(const std::vector<T> &v, A bas, std::function<A(A, T)> f) {
    for (const T &x : v) bas = f(bas, x);
    return bas;
}

// ---- ifade agaci ve genel katlama: her kurucu icin bir fonksiyon (bir "cebir")
struct Ifade {
    enum { SAYI, DEG, TOPLA, CARP } tur;
    long n; std::string ad;
    std::shared_ptr<Ifade> a, b;
};
using P = std::shared_ptr<Ifade>;
P sayi(long n) { return std::make_shared<Ifade>(Ifade{Ifade::SAYI, n, "", nullptr, nullptr}); }
P deg(std::string s) { return std::make_shared<Ifade>(Ifade{Ifade::DEG, 0, s, nullptr, nullptr}); }
P topla(P a, P b) { return std::make_shared<Ifade>(Ifade{Ifade::TOPLA, 0, "", a, b}); }
P carp(P a, P b) { return std::make_shared<Ifade>(Ifade{Ifade::CARP, 0, "", a, b}); }

template <typename A>
struct Cebir {
    std::function<A(long)> sayi;
    std::function<A(const std::string &)> deg;
    std::function<A(A, A)> topla, carp;
};
template <typename A>
A kata(const P &e, const Cebir<A> &c) {
    switch (e->tur) {
    case Ifade::SAYI: return c.sayi(e->n);
    case Ifade::DEG: return c.deg(e->ad);
    case Ifade::TOPLA: return c.topla(kata(e->a, c), kata(e->b, c));
    default: return c.carp(kata(e->a, c), kata(e->b, c));
    }
}

// uc cebir: optimizasyon (P -> P), C kodu (string), dugum sayisi (int)
Cebir<P> sadelestir{
    sayi, deg,
    [](P a, P b) {
        if (a->tur == Ifade::SAYI && b->tur == Ifade::SAYI) return sayi(a->n + b->n);
        if (a->tur == Ifade::SAYI && a->n == 0) return b;
        if (b->tur == Ifade::SAYI && b->n == 0) return a;
        return topla(a, b);
    },
    [](P a, P b) {
        if (a->tur == Ifade::SAYI && b->tur == Ifade::SAYI) return sayi(a->n * b->n);
        if ((a->tur == Ifade::SAYI && a->n == 0) || (b->tur == Ifade::SAYI && b->n == 0)) return sayi(0);
        if (a->tur == Ifade::SAYI && a->n == 1) return b;
        if (b->tur == Ifade::SAYI && b->n == 1) return a;
        return carp(a, b);
    }};
Cebir<std::string> c_kodu{
    [](long n) { return std::to_string(n); }, [](const std::string &s) { return s; },
    [](std::string a, std::string b) { return "(" + a + " + " + b + ")"; },
    [](std::string a, std::string b) { return "(" + a + " * " + b + ")"; }};
Cebir<int> boyut{[](long) { return 1; }, [](const std::string &) { return 1; },
                 [](int a, int b) { return a + b + 1; }, [](int a, int b) { return a + b + 1; }};

int main() {
    // Collatz dizisi: unfold ile uret, fold ile topla
    std::function<std::optional<std::pair<long, long>>(long)> collatz = [](long n) -> std::optional<std::pair<long, long>> {
        if (n == 0) return std::nullopt;
        return std::pair{n, n == 1 ? 0 : n % 2 ? 3 * n + 1 : n / 2};
    };
    auto dizi = acilim<long, long>(27, collatz);
    long enb = katla<long, long>(dizi, 0, [](long a, long x) { return x > a ? x : a; });
    printf("27'den Collatz: %zu terim, en buyuk %ld\n", dizi.size(), enb);

    // hilomorfizma: faktoriyel = unfold (n, n-1, ..., 1) sonra carpimla fold
    std::function<std::optional<std::pair<long, long>>(long)> geri_say = [](long n) -> std::optional<std::pair<long, long>> {
        if (n == 0) return std::nullopt;
        return std::pair{n, n - 1};
    };
    printf("20! = %ld\n", katla<long, long>(acilim<long, long>(20, geri_say), 1, [](long a, long x) { return a * x; }));

    // kod uretimi = sadelestir cebiri ile katla, sonra c_kodu cebiri ile katla
    P e = topla(carp(sayi(1), topla(deg("x"), carp(sayi(2), sayi(3)))), carp(deg("y"), sayi(0)));
    P o = kata(e, sadelestir);
    std::string kod = kata(o, c_kodu);
    printf("once:  %s  (%d dugum)\n", kata(e, c_kodu).c_str(), kata(e, boyut));
    printf("sonra: %s  (%d dugum)\n", kod.c_str(), kata(o, boyut));

    // uretilen C'yi derleyip calistir
    FILE *f = fopen("uretilen.c", "w");
    fprintf(f, "#include <stdio.h>\nint main(void) { long x = 10, y = 7; printf(\"%%ld\\n\", %s); return 0; }\n", kod.c_str());
    fclose(f);
    printf("uretilen.c derleniyor ve calisiyor: ");
    fflush(stdout);
    return system("cc -o uretilen uretilen.c && ./uretilen");
}
```

```text
$ clang++ -std=c++23 -O2 -o kata kata.cpp && ./kata
27'den Collatz: 112 terim, en buyuk 9232
20! = 2432902008176640000
once:  ((1 * (x + (2 * 3))) + (y * 0))  (11 dugum)
sonra: (x + 6)  (3 dugum)
uretilen.c derleniyor ve calisiyor: 16
```

C++ sürümü aynı ifadeyi üç cebirle (`sadelestir`, `c_kodu`, `boyut`) katlıyor; `sadelestir` ayrıca `y * 0 → 0` kuralını da içerdiği için ifade 11 düğümden 3 düğüme (`x + 6`) indi. Üretilen C metni bir dosyaya yazılıp derlendi ve 16 verdi (`x = 10`). Kod üreticisi = katlama ∘ katlama.

## 4. Doğruluğun ispatı

Lean sürümünde aynı zincir var: `opt` ile sadeleştir, `derle` ile bir **yığın makinesinin** komutlarına çevir. Yığın makinesi Faz 15'teki bytecode VM'in özü: `it n` yığına koyar, `yukle x` değişkenin değerini koyar, `topla`/`carp` üstteki iki değeri alıp sonucu koyar.

```text
-- ---- kod uretimi: yigin makinesine derleme ve dogrulugu
inductive Komut where
  | it : Nat → Komut
  | yukle : String → Komut
  | topla : Komut
  | carp : Komut
deriving Repr

def calistir (ρ : String → Nat) : List Komut → List Nat → List Nat
  | [], s => s
  | .it n :: k, s => calistir ρ k (n :: s)
  | .yukle x :: k, s => calistir ρ k (ρ x :: s)
  | .topla :: k, b :: a :: s => calistir ρ k ((a + b) :: s)
  | .carp :: k, b :: a :: s => calistir ρ k ((a * b) :: s)
  | _ :: k, s => calistir ρ k s

def derle : Ifade → List Komut
  | .sayi n    => [.it n]
  | .dg x      => [.yukle x]
  | .topla a b => derle a ++ derle b ++ [.topla]
  | .carp a b  => derle a ++ derle b ++ [.carp]

-- derle de bir katlamadir
theorem derle_katla (e : Ifade) :
    derle e = e.katla (fun n => [.it n]) (fun x => [.yukle x]) (fun a b => a ++ b ++ [.topla]) (fun a b => a ++ b ++ [.carp]) := by
  induction e <;> simp [derle, Ifade.katla, *]

theorem derle_dogru_ek (ρ : String → Nat) (e : Ifade) (k : List Komut) (s : List Nat) :
    calistir ρ (derle e ++ k) s = calistir ρ k (deger ρ e :: s) := by
  induction e generalizing k s with
  | sayi n => rfl
  | dg x => rfl
  | topla a b iha ihb => simp only [derle, List.append_assoc, List.singleton_append, iha, ihb]; rfl
  | carp a b iha ihb => simp only [derle, List.append_assoc, List.singleton_append, iha, ihb]; rfl

theorem derle_dogru (ρ : String → Nat) (e : Ifade) : calistir ρ (derle e) [] = [deger ρ e] := by
  simpa [calistir] using derle_dogru_ek ρ e [] []

-- uretim zinciri: derle ∘ opt, iki dogru donusumun bileskesi
theorem zincir_dogru (ρ : String → Nat) (e : Ifade) : calistir ρ (derle (opt e)) [] = [deger ρ e] := by
  rw [derle_dogru, opt_dogru]

def ornek := Ifade.topla (.carp (.sayi 1) (.topla (.dg "x") (.carp (.sayi 2) (.sayi 3)))) (.carp (.dg "y") (.sayi 0))
def ρ : String → Nat := fun x => if x = "x" then 10 else 7
#eval cKodu ornek
#eval cKodu (opt ornek)
#eval (boyut ornek, boyut (opt ornek))
#eval derle (opt ornek)
#eval (calistir ρ (derle ornek) [], calistir ρ (derle (opt ornek)) [], deger ρ ornek)
```

Üç teorem:

1. **`opt_dogru`**: her ortam ρ ve her ifade *e* için `deger ρ (opt e) = deger ρ e`. Optimizasyon anlamı koruyor. İspat *e* üzerinde tümevarım; her düğümde önce `sade_dogru` (tek adımlık sadeleştirmenin doğruluğu, `sade`'nin yedi durumu tek tek `simp_all` ile), sonra tümevarım hipotezleri.
2. **`derle_dogru`**: `calistir ρ (derle e) [] = [deger ρ e]`. Derlenmiş kodu boş yığınla çalıştırmak, ifadenin değerini tek elemanlı bir yığında bırakıyor. Doğrudan tümevarım işlemiyor (`derle a ++ derle b ++ [topla]`'yı çalıştırırken *a*'nın kodundan sonra yığında başka şeyler ve ardından başka komutlar var); ispat önce daha **genel** bir önsavı (`derle_dogru_ek`) kanıtlıyor: *herhangi* bir devam kodu *k* ve *herhangi* bir yığın *s* için `calistir ρ (derle e ++ k) s = calistir ρ k (deger ρ e :: s)`. Ders 17.9'daki "değişmezi güçlendir" dersinin aynısı: daha genel önermeyi ispatlamak daha kolay, çünkü tümevarım hipotezi de daha güçlü.
3. **`zincir_dogru`**: `calistir ρ (derle (opt e)) [] = [deger ρ e]`. İspat iki satır: önce `derle_dogru`, sonra `opt_dogru` ile yeniden yazma. **Doğruluk bileşke altında korunuyor**; yeni bir tümevarım gerekmedi.

```text
$ lean Monad.lean
some 10
none
[("x", 0), ("y", 1), ("z", 2)]
"((1 * (x + (2 * 3))) + (y * 0))"
"((x + 6) + (y * 0))"
(11, 7)
[Komut.yukle "x", Komut.it 6, Komut.topla, Komut.yukle "y", Komut.it 0, Komut.carp, Komut.topla]
([16], [16], 16)
```

Çıktının son satırları ispatlanan şeyi bir örnekte gösteriyor: optimize edilmemiş ve optimize edilmiş kod aynı değeri (16) veriyor ve bu değer `deger`'in verdiğiyle aynı. Ama asıl kazanç `#eval` satırları değil, dosyanın **hatasız derlenmesi**: üç teorem her ifade ve her ortam için doğru.

Bu, CompCert'in (Ders 17.16) yaptığının oyuncak ölçekte bir hali. CompCert C'den ARM/x86 assembly'ye yaklaşık yirmi ara dilden geçiyor; her geçiş için ayrı bir "anlam korunur" teoremi ispatlanmış ve bütün derleyicinin doğruluğu bunların bileşkesi. Yang ve arkadaşlarının rastgele test aracı Csmith (2011) GCC ve LLVM'de yüzlerce hata bulurken CompCert'in doğrulanmış kısımlarında hiç hata bulamadı.

## 5. Faz 18–20'ye köprü

Bu dersin yapısı bundan sonraki fazların şablonu:

- Bir DSL'in **sözdizimi** bir cebirsel veri tipi (Ders 17.14).
- **Semantiği** bir katlama: `deger` (Ders 17.8'deki gösterimsel semantiğin ta kendisi; bileşimsel olduğu için bir katlama).
- **Optimizasyonları** ve **kod üreticileri** de katlamalar ya da katlamaların bileşkesi.
- **Doğruluk**: her aşama için "anlam korunur" teoremi; bütün zincir için bileşke.

Faz 18'de DSL'lerden C üreten araçlar yazarken çoğunu ispatlamayacağız; ama bu yapıyı akılda tutmak her aşamayı ayrı ayrı sınamayı (altın dosyalar, Ders 17.11'deki gibi rastgele programlarla fark testi) mümkün kılıyor. Faz 20'deki "üretici üreten üreticiler" ise katlamanın kendisini üretecek.

---

## Alıştırmalar

**1** – `List.reverse`'in doğal bir dönüşüm olduğunu Lean'de ispatla: `(xs.map f).reverse = xs.reverse.map f`. (`simp` yeterli mi?)

**2** – `sade`'ye `carp b (sayi 0) => sayi 0` kuralını ekle. `sade_dogru` ve `opt_dogru` hâlâ derleniyor mu? `carp b (sayi 0) => b` (yanlış kural) eklersen ne olur?

**3** – Liste monadı: `saf a = [a]`, `bagla xs k = (xs.map k).join` (her sonuca *k*'yi uygula, sonuç listelerini birleştir). Bu monad hangi tür hesaplamayı temsil ediyor? `bagla [1, 2] (fun x => [x, x * 10])` neye eşit?

**4** – `derle`'yi değiştirip toplamada işlenen sırasını ters çevir (`derle b ++ derle a ++ [topla]`). `derle_dogru` hâlâ doğru mu? Çıkarma işlemi olsaydı?

<details>
<summary>Cevaplar</summary>

**1** – `theorem t (f : α → β) (xs : List α) : (xs.map f).reverse = xs.reverse.map f := by simp [List.map_reverse]`; Lean'in kütüphanesinde bu eşitlik hazır bir `simp` önsavı. Elle: *xs* üzerinde tümevarım ve `List.reverse_cons`, `List.map_append`.

**2** – Doğru kural eklenince ikisi de derleniyor: `sade_dogru`'daki `simp_all` yeni durumda `deger ρ b * 0 = 0`'ı da kapatıyor. Yanlış kural (`=> b`) eklenince `sade_dogru` bu durumda `deger ρ b = deger ρ b * 0`'ı ispatlayamıyor ve dosya derlenmiyor: hatalı optimizasyon derleme zamanında reddediliyor. Ders 17.11'deki rastgele testin yakaladığını burada ispat yakalıyor, üstelik her girdi için.

**3** – Belirlenimci olmayan hesaplama (birden çok olası sonuç): her adım bir sonuçlar listesi üretiyor ve sonraki adım her biri için ayrı ayrı çalışıyor. `bagla [1, 2] (fun x => [x, x * 10]) = [1, 10, 2, 20]`. Prolog'daki geri izlemenin ve Python liste kavramalarının (`[y for x in xs for y in k(x)]`) altındaki yapı.

**4** – Toplama değişmeli olduğu için teorem doğru kalıyor ama ispat değişiyor. Denendiğinde Lean iki yerde duruyor: `derle_dogru_ek`'in `topla` durumundaki `rfl` (`deger b + deger a` ile `deger a + deger b` tanım gereği aynı değil; `rfl` yerine `simp [calistir, deger, Ifade.katla, Nat.add_comm]` yazınca kapanıyor) ve `derle_katla` (artık yanlış bir önerme: katlamadaki sıra da değiştirilmeli). Çıkarma olsaydı teorem yanlış olurdu: makine `a - b` yerine `b - a` hesaplardı ve hiçbir ispat derlenmezdi.

</details>

---

## Kaynaklar

- Eugenio Moggi, "Notions of Computation and Monads", *Information and Computation* 93(1), 1991.
- Philip Wadler, "Monads for Functional Programming", *Advanced Functional Programming*, LNCS 925, 1995.
- Erik Meijer, Maarten Fokkinga ve Ross Paterson, "Functional Programming with Bananas, Lenses, Envelopes and Barbed Wire", *FPCA* 1991.
- Graham Hutton, "A Tutorial on the Universality and Expressiveness of Fold", *Journal of Functional Programming* 9(4), 1999.
- Graham Hutton ve Joel Wright, "Compiling Exceptions Correctly", *Mathematics of Program Construction*, LNCS 3125, 2004 (yığın makinesine derleyicinin doğruluğu).
- Xuejun Yang, Yang Chen, Eric Eide ve John Regehr, "Finding and Understanding Bugs in C Compilers", *PLDI* 2011.
- Bartosz Milewski, *Category Theory for Programmers*, 2019, Bölüm 9–10 (doğal dönüşüm), 20–22 (monad), 23 (F-cebirleri).

**Sıradaki ders:** Soyut yorumlama. Cousot çerçevesi, somut ve soyut alanlar, Galois bağlantısı; aralık alanında Kucuk programlarını çalıştırmadan analiz etmek; genişletme ile sonlanma, daraltma ile kesinlik; Faz 16'daki veri akışı analizinin bu çerçevenin özel bir hali olması.
