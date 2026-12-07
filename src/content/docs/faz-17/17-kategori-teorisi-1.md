---
title: "17.17 Kategori teorisi 1"
description: "Yapıyı içeriden değil oklardan tanımlamak: nesne, morfizma, birim ve bileşke, birim ve birleşme yasaları; tipler ve fonksiyonlar kategorisi; Faz 6'dan örnekler (sıralı kümeler, monoidler); başlangıç ve bitiş nesneleri, çarpım ve toplamın evrensel özelliği; funktorlar ve iki yasası; Lean'de kategori ve funktor yapıları, Option, List ve ağaç için yasaların ispatı; C++'ta yasaların rastgele girdilerle sınanması ve yasayı bozan bir eşleme."
---

Bu fazda aynı kalıp defalarca karşımıza çıktı: Ders 17.5'te `mul` tek bir B kombinatörüne, yani fonksiyon bileşkesine indi; Ders 17.8'de sıranın anlamı iki fonksiyonun bileşkesiydi; Ders 17.12'de bileşkenin tipi `('a -> 'b) -> ('c -> 'a) -> 'c -> 'b` çıktı; Ders 17.14'te tipler toplama ve çarpmaya uydu. **Kategori teorisi**, bu ortak yapının matematiği: nesnelerin içine bakmadan, yalnızca aralarındaki oklarla (morfizmalarla) ve okların nasıl bileştiğiyle konuşuyor. Eilenberg ve Mac Lane 1945'te cebirsel topolojide icat etti; Lambek 1960'larda tipli lambda calculus ile bağını kurdu; Moggi ve Wadler 1990'larda programlamaya taşıdı.

Bu dersin araçları tanımlar ve iki yasa. Ders 17.18'deki monad ve katamorfizmalar, Faz 18–20'deki kod üreticilerin "dönüşümlerin bileşkesi" olarak görülmesi bunların üzerine kuruluyor.

---

## 1. Kategori

Bir **kategori** şunlardan oluşuyor:

- **Nesneler**: *A*, *B*, *C*, ...
- Her *A*, *B* çifti için **morfizmalar** (oklar) kümesi Hom(*A*, *B*); bir ok $f : A \to B$.
- Her nesne için bir **birim** ok $\mathrm{id}_A : A \to A$.
- **Bileşke**: $f : A \to B$ ve $g : B \to C$ için $g \circ f : A \to C$.

ve iki yasa:

$$
\mathrm{id}_B \circ f = f = f \circ \mathrm{id}_A \qquad h \circ (g \circ f) = (h \circ g) \circ f
$$

Bu kadar. Okların "fonksiyon" olması gerekmiyor, nesnelerin "küme" olması da. Örnekler:

| Kategori | Nesneler | Oklar | Bileşke |
| --- | --- | --- | --- |
| **Tip** | tipler | fonksiyonlar | fonksiyon bileşkesi |
| Bir sıralı küme (Faz 6) | elemanlar | *a* ≤ *b* ise tek bir ok *a* → *b* | geçişlilik |
| Bir monoid (Faz 6) | tek bir nesne | monoidin elemanları | monoid işlemi |
| Faz 16'daki CFG | temel bloklar | yollar | yolları uç uca eklemek |
| Kucuk programları | durum kümesi | kısmi durum fonksiyonları (Ders 17.8) | sıra (`;`) |

Monoid örneği öğretici: tek nesneli bir kategoride her ok kendisinden kendisine, bileşke monoid işlemi, birim ok monoidin birim elemanı; yasalar monoidin birim ve birleşme aksiyomlarının ta kendisi. Kategori, "birden çok nesneli monoid" olarak da düşünülebilir.

Lean'de tanım, yasalarıyla birlikte bir yapı:

```text
-- ---- kategori: nesneler, morfizmalar, birim, bileske ve yasalar
structure Kategori where
  Nesne : Type 1
  Ok    : Nesne → Nesne → Type
  birim : (A : Nesne) → Ok A A
  bilesk : Ok B C → Ok A B → Ok A C
  sol_birim : ∀ (f : Ok A B), bilesk (birim B) f = f
  sag_birim : ∀ (f : Ok A B), bilesk f (birim A) = f
  birlesme  : ∀ (h : Ok C D) (g : Ok B C) (f : Ok A B), bilesk h (bilesk g f) = bilesk (bilesk h g) f

-- Type: nesneler tipler, morfizmalar fonksiyonlar; yasalarin hepsi tanim geregi (rfl)
def Tipler : Kategori where
  Nesne := Type
  Ok A B := A → B
  birim _ := fun x => x
  bilesk g f := fun x => g (f x)
  sol_birim _ := rfl
  sag_birim _ := rfl
  birlesme _ _ _ := rfl
```

`Tipler` kategorisinde üç yasanın ispatı `rfl`: fonksiyon bileşkesi tanım gereği birleşmeli ve kimlikle bileşke tanım gereği aynı fonksiyon. Programlama açısından anlamı: `f(g(h(x)))`'i nasıl parantezlersek parantezleyelim aynı; bir **boru hattı** (Unix `|`, Faz 16'daki geçişler, bu fazdaki `derle ∘ opt`) yalnızca sırasıyla tanımlı.

## 2. Evrensel özellikler

Kategori teorisinde yapılar içleriyle değil, diğer nesnelerle ilişkileriyle tanımlanıyor. Ders 17.14'teki çarpım tipi:

**Çarpım.** *A* × *B*, iki ok $\pi_1 : A \times B \to A$, $\pi_2 : A \times B \to B$ (`fst`, `snd`) taşıyan bir nesne; öyle ki her *X* ve her $f : X \to A$, $g : X \to B$ için $\pi_1 \circ h = f$ ve $\pi_2 \circ h = g$ olan **tek** bir $h : X \to A \times B$ var ($h = \langle f, g \rangle$, `fun x -> (f x, g x)`).

```text
            X
          ╱ │ ╲
       f ╱  │h  ╲ g
        ↙   ↓    ↘
       A ← A×B → B
          π₁   π₂
```

**Toplam** aynı tanımın okları ters çevrilmiş hali (kategori teorisinde "dual"): $\iota_1 : A \to A + B$, $\iota_2 : B \to A + B$ (`inl`, `inr`) ve her $f : A \to X$, $g : B \to X$ için tek bir $[f, g] : A + B \to X$ (`fun s -> case s of inl a -> f a | inr b -> g b`). Ders 17.14'teki $C^{A + B} \cong C^A \times C^B$ eşyapısı bu tanımın ta kendisi.

**Bitiş nesnesi** 1: her *X*'ten tek bir ok var (her şeyi atan fonksiyon). **Başlangıç nesnesi** 0: her *X*'e tek bir ok var (boş tipten fonksiyon: hiç durum yok, `absurd`). Ders 17.15'te ⊤ ve ⊥ olarak karşılaştık.

Bu tanımların gücü: aynı tanım farklı kategorilerde farklı şeyleri veriyor. Sıralı kümede çarpım en büyük alt sınır (Faz 6'daki kafeste ⊓, Faz 16.4'teki veri akışı buluşması), toplam en küçük üst sınır (⊔); mantıkta (önermeler ve ispatlar) çarpım ∧, toplam ∨. Ders 17.15'teki Curry–Howard eşlemesi, aslında üç kategorinin (tipler, önermeler, kartezyen kapalı kategoriler) aynı yapıda olmasının bir yansıması (Lambek).

## 3. Funktor

Bir **funktor** *F*, bir kategoriden ötekine yapıyı koruyan bir eşleme: her *A* nesnesini bir *F A* nesnesine, her $f : A \to B$ okunu bir $F f : F A \to F B$ okuna götürüyor ve

$$
F\,\mathrm{id}_A = \mathrm{id}_{F A} \qquad F(g \circ f) = F g \circ F f
$$

Programlamada (tipler kategorisinden kendisine) bir funktor, bir **tip kurucusu** (`Option`, `List`, `Agac`) ve bir **esle** (map) fonksiyonu: bir kabın içindeki her değere bir fonksiyon uygulayıp kabın **şeklini koruyan** işlem. Yasalar tam olarak "şekli korumak" demek: kimliği eşlemek hiçbir şey yapmamalı, iki eşlemeyi art arda yapmak bileşkeyi bir kez eşlemekle aynı olmalı.

Lean'de yasalarıyla birlikte bir tip sınıfı (Ders 17.13'teki ad-hoc çokbiçimlilik) ve üç örnek:

```text
-- ---- funktor: nesneleri ve morfizmalari tasir, birimi ve bileskeyi korur
class Funktor (F : Type → Type) where
  esle : (α → β) → F α → F β
  birim_yasasi   : ∀ (x : F α), esle id x = x
  bileske_yasasi : ∀ (g : β → γ) (f : α → β) (x : F α), esle (g ∘ f) x = esle g (esle f x)

-- Option: kutu ya bos ya dolu
instance : Funktor Option where
  esle f
    | none   => none
    | some a => some (f a)
  birim_yasasi x := by cases x <;> rfl
  bileske_yasasi g f x := by cases x <;> rfl

-- List: tumevarimla
def listeEsle (f : α → β) : List α → List β
  | []      => []
  | a :: as => f a :: listeEsle f as

instance : Funktor List where
  esle := listeEsle
  birim_yasasi xs := by
    induction xs with
    | nil => rfl
    | cons a as ih => simp [listeEsle, ih]
  bileske_yasasi g f xs := by
    induction xs with
    | nil => rfl
    | cons a as ih => simp [listeEsle, ih]

-- ikili agac
inductive Agac (α : Type) where
  | yaprak : Agac α
  | dugum  : Agac α → α → Agac α → Agac α

def Agac.esle (f : α → β) : Agac α → Agac β
  | yaprak      => yaprak
  | dugum l a r => dugum (esle f l) (f a) (esle f r)

instance : Funktor Agac where
  esle := Agac.esle
  birim_yasasi t := by
    induction t with
    | yaprak => rfl
    | dugum l a r ihl ihr => simp [Agac.esle, ihl, ihr]
  bileske_yasasi g f t := by
    induction t with
    | yaprak => rfl
    | dugum l a r ihl ihr => simp [Agac.esle, ihl, ihr]
```

```text
$ lean Kategori.lean
[2, 3, 4]
some 42
[3, 2, 1]
```

`Option` için yasalar iki durumla (`none`, `some`) ispatlanıyor; `List` ve `Agac` için yapı üzerinde tümevarımla (Ders 17.16'daki gibi). Lean dosyayı hatasız derlediğine göre altı yasanın hepsi ispatlı.

Yasaları bozan bir "eşleme": listeyi eşlerken tersine de çeviren `tersEsle`. `example : tersEsle id [1, 2, 3] ≠ [1, 2, 3] := by decide` satırı birim yasasının bozulduğunu **hesaplayarak** ispatlıyor.

## 4. Yasaları sınamak

C++'ta ispat yok; ama yasaları Ders 17.11'deki gibi rastgele girdilerle sınayabiliriz:

```cpp
// funktor.cpp: funktor yasalarini rastgele girdilerle sinamak (Ders 17.17).
//   birim:   esle(id) = id          bileske: esle(g . f) = esle(g) . esle(f)
#include <algorithm>
#include <cstdio>
#include <functional>
#include <optional>
#include <random>
#include <vector>

// ---- bileske ve birim: tipler ve fonksiyonlar kategorisi
template <typename G, typename F>
auto bilesk(G g, F f) { return [=](auto x) { return g(f(x)); }; }
inline auto birim = [](auto x) { return x; };

// ---- uc "esle": optional, vector ve yasayi bozan bir sahtesi
template <typename T, typename F>
auto esle_opt(F f, const std::optional<T> &x) { return x.transform(f); }          // C++23
template <typename T, typename F>
auto esle_vec(F f, const std::vector<T> &v) {
    std::vector<decltype(f(v[0]))> r;
    for (const T &x : v) r.push_back(f(x));
    return r;
}
template <typename T, typename F>
auto esle_sahte(F f, const std::vector<T> &v) {      // esler ve en fazla 3 eleman tutar
    auto r = esle_vec(f, v);
    if (r.size() > 3) r.resize(3);
    return r;
}

int main() {
    std::mt19937 rng(17);
    std::uniform_int_distribution<int> d(-50, 50), n(0, 6);
    auto f = [](int x) { return x * 3 + 1; };
    auto g = [](int x) { return x % 7; };
    int opt_ok = 0, vec_ok = 0, sahte_birim = 0, sahte_bileske = 0;
    const int N = 10000;
    for (int i = 0; i < N; i++) {
        std::optional<int> o = n(rng) ? std::optional<int>(d(rng)) : std::nullopt;
        std::vector<int> v(n(rng));
        for (int &x : v) x = d(rng);
        opt_ok += esle_opt(birim, o) == o && esle_opt(bilesk(g, f), o) == esle_opt(g, esle_opt(f, o));
        vec_ok += esle_vec(birim, v) == v && esle_vec(bilesk(g, f), v) == esle_vec(g, esle_vec(f, v));
        sahte_birim += esle_sahte(birim, v) == v;
        sahte_bileske += esle_sahte(bilesk(g, f), v) == esle_sahte(g, esle_sahte(f, v));
    }
    printf("optional: %d/%d girdide iki yasa da tutuyor\n", opt_ok, N);
    printf("vector:   %d/%d\n", vec_ok, N);
    printf("sahte:    birim yasasi %d/%d, bileske yasasi %d/%d\n", sahte_birim, N, sahte_bileske, N);
}
```

```text
$ clang++ -std=c++23 -O2 -o funktor funktor.cpp && ./funktor
optional: 10000/10000 girdide iki yasa da tutuyor
vector:   10000/10000
sahte:    birim yasasi 5785/10000, bileske yasasi 10000/10000
```

`std::optional::transform` (C++23) ve vektör eşlemesi iki yasayı da her girdide sağlıyor. `esle_sahte` (eşleyip en fazla 3 eleman tutan) birim yasasını yalnızca 3 ya da daha az elemanlı girdilerde sağlıyor (rastgele uzunluk 0–6 arasında, yaklaşık 4/7'si); bileşke yasasını ise hep sağlıyor: önce kesip sonra eşlemek ile önce eşleyip sonra kesmek aynı. Tek bir yasanın sınanması yetmiyor; ikisi birlikte "şekli koru" diyor.

Yasalar neden önemli? Çünkü derleyiciler ve programcılar onlara dayanarak **dönüşüm** yapıyor. Bileşke yasası **eşleme birleştirme** (map fusion) optimizasyonunun gerekçesi: `xs.map(f).map(g)` iki geçiş ve bir ara liste; `xs.map(g ∘ f)` tek geçiş. Haskell'in GHC derleyicisi bu dönüşümü kurallarla yapıyor; C++'ta `std::views::transform` zincirleri tembel olduğu için aynı birleşme kendiliğinden oluyor. Yasayı bozan bir "funktor" için bu optimizasyon programın anlamını değiştirirdi. Faz 16.17'deki döngü birleştirme (loop fusion), aynı eşitliğin döngü düzeyindeki hali.

## 5. Kod üretimi açısından

Bir kod üreticisi bir dildeki programları başka bir dildeki programlara eşliyor. Kategori diliyle düşünmek iki soruyu netleştiriyor:

- **Bileşimsellik.** Üreticinin bir funktor gibi davranması, büyük bir programın çevirisinin parçalarının çevirilerinden kurulması demek: $T(S_1; S_2) = T(S_1); T(S_2)$. Ders 17.8'deki gösterimsel semantiğin bileşimselliği aynı özellik ($\mathcal{C}[\![S_1;S_2]\!] = \mathcal{C}[\![S_2]\!] \circ \mathcal{C}[\![S_1]\!]$): anlam fonksiyonu, programlar kategorisinden fonksiyonlar kategorisine bir funktor.
- **Boru hattı.** Faz 16'daki derleyici bir dönüşüm zinciriydi (ayrıştır → IR → SSA → optimize → assembly). Her aşama doğruysa (anlamı koruyorsa), bileşkeleri de doğru; doğruluk bileşke altında korunuyor. Ders 17.18'de bunu Lean'de küçük bir derleyici için ispatlayacağız.

---

## Alıştırmalar

**1** – Doğal sayılar ve ≤ bir kategori oluşturuyor (bir okun varlığı *a* ≤ *b* demek). Bu kategoride çarpım ve toplam nedir? Başlangıç nesnesi var mı? Bitiş nesnesi?

**2** – `Pair α := α × α` için `esle f (a, b) = (f a, f b)` bir funktor mu? Yasaları kâğıtta ispatla. `esle f (a, b) = (f b, f a)` olsaydı?

**3** – `Funktor` sınıfını `Prod γ` için (`fun α => γ × α`, yalnızca ikinci bileşeni eşleyen) Lean'de yaz ve yasaları ispatla.

**4** – `std::set<int>` üzerinde "her elemana *f* uygula" bir funktor mu? Hangi yasa, hangi *f*'ler için sorun çıkarır?

<details>
<summary>Cevaplar</summary>

**1** – *a* × *b* = min(*a*, *b*) (en büyük alt sınır), *a* + *b* = max(*a*, *b*). Başlangıç nesnesi 0 (her sayıdan küçük-eşit). Bitiş nesnesi yok: her sayıdan büyük-eşit bir doğal sayı yok.

**2** – Birinci tanım funktor: `esle id (a, b) = (a, b)` ve `esle (g ∘ f) (a, b) = (g (f a), g (f b)) = esle g (esle f (a, b))`. İkincisi değil, iki yasa da bozuluyor: `esle id (a, b) = (b, a) ≠ (a, b)`; `esle (g ∘ f) (a, b) = (g (f b), g (f a))` ama `esle g (esle f (a, b)) = esle g (f b, f a) = (g (f a), g (f b))`, çünkü iki takas birbirini götürüyor.

**3** – `instance : Funktor (Prod γ) where esle f p := (p.1, f p.2); birim_yasasi _ := rfl; bileske_yasasi _ _ _ := rfl`. İki yasa tanım gereği.

**4** – Bileşke yasası sağlanıyor (kümeleri birer birer eşleyince sonuç küme aynı). Birim yasası da. Asıl sorun şekil: *f* birebir değilse (örneğin `x % 2`) eleman sayısı değişiyor, yani "şekli korumak" sezgisi bozuluyor; yine de yasalar gereği bir funktor. Haskell'in `Data.Set`'inin `Functor` örneği olmamasının nedeni farklı: eşlemenin sonucunda sıralama için `Ord` gerekiyor, funktorun tipi buna izin vermiyor.

</details>

---

## Kaynaklar

- Saunders Mac Lane, *Categories for the Working Mathematician*, 2. baskı, Springer, 1998, Bölüm 1.
- Bartosz Milewski, *Category Theory for Programmers*, 2019, Bölüm 1–8.
- Benjamin C. Pierce, *Basic Category Theory for Computer Scientists*, MIT Press, 1991.
- Joachim Lambek ve Philip J. Scott, *Introduction to Higher Order Categorical Logic*, Cambridge, 1986.
- Samuel Eilenberg ve Saunders Mac Lane, "General Theory of Natural Equivalences", *Transactions of the AMS* 58, 1945.
- Simon Peyton Jones, Andrew Tolmach ve Tony Hoare, "Playing by the Rules: Rewriting as a Practical Optimisation Technique in GHC", *Haskell Workshop* 2001.

**Sıradaki ders:** Kategori teorisi 2. Doğal dönüşümler; monadlar ve yasaları, Option ve durum monadı; katlama ve açılım (katamorfizma, anamorfizma); bir ifade dilinin optimize edicisini ve yığın makinesine derleyicisini Lean'de katlama olarak yazıp doğruluğunu ispatlamak.
