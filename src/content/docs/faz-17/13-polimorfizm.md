---
title: "17.13 Çokbiçimlilik"
description: "Bir kodun birden çok tipte çalışmasının üç yolu: parametrik çokbiçimlilik ve System F (açık tip soyutlaması ve uygulaması, Lean'de 2. dereceden tipler, tipli Church sayıları, parametriklik ve bedava teoremler); ad-hoc çokbiçimlilik (aşırı yükleme, C++ kavramları, tip sınıfları); alt tipleme (kalıtım, Liskov, fonksiyon tiplerinde ko- ve kontravaryans); C++ şablonlarının örnekleme modeli ve hata mesajlarındaki farkın nedeni."
---

Ders 17.12'deki `'a -> 'a` tipi "her tip için çalışır" diyordu. Programlama dillerinde "bir kod birden çok tipte çalışır" cümlesinin üç farklı anlamı var; Strachey 1967'de ilk ikisini ayırdı, Cardelli ve Wegner 1985'te üçüncüsünü ekledi:

| Tür | Ne demek | Örnek |
| --- | --- | --- |
| **Parametrik** | Aynı kod, tipe bakmadan her tipte | `fun x -> x`, C++ `template<typename T> T kimlik(T)`, Java generics |
| **Ad-hoc** | Aynı ad, tipe göre farklı kod | `+`'nın `int` ve `double` için ayrı makine komutları, C++ aşırı yükleme, Haskell tip sınıfları |
| **Alt tipleme** | Bir tipin değeri, beklenen başka bir tipin yerine geçer | `Kare*`'nin `Sekil*` beklenen yere verilmesi |

---

## 1. Parametrik: System F

HM'de ∀ yalnızca en dışta ve örtük. **System F** (Girard 1972, Reynolds 1974 birbirinden bağımsız) tip soyutlamasını açık bir dil yapısı yapıyor:

$$
e ::= \cdots \mid \Lambda \alpha.\, e \mid e\ [T] \qquad T ::= \cdots \mid \alpha \mid \forall \alpha.\, T
$$

$\Lambda \alpha.\, e$ bir tip parametresi alan fonksiyon, $e\ [T]$ ona bir tip vermek. Kimlik $\Lambda \alpha.\, \lambda x{:}\alpha.\, x : \forall \alpha.\, \alpha \to \alpha$; `kimlik [int] 5`. Kurallar Ders 17.11'deki T-Fun ve T-Uyg'nin tip düzeyindeki kopyaları:

$$
\frac{\Gamma, \alpha \vdash e : T}{\Gamma \vdash \Lambda \alpha.\, e : \forall \alpha.\, T}
\qquad
\frac{\Gamma \vdash e : \forall \alpha.\, T}{\Gamma \vdash e\ [S] : T[\alpha := S]}
$$

C++ şablonları sözdiziminde buna çok benziyor: `kimlik<int>(5)`, tip argümanı açıkça yazılabiliyor. Lean'de tipler sıradan argümanlar olduğu için System F doğrudan yazılabiliyor:

```text
/- SistemF.lean: tip soyutlama ve tip uygulama acikca yazilinca (Ders 17.13). -/

-- System F'te kimlik: Λα. λx:α. x  ;  Lean'de tip de bir arguman
def kimlik : (α : Type) → α → α := fun (α : Type) (x : α) => x
#eval kimlik Nat 5
#eval kimlik Bool true

-- HM'nin reddettigi ornek: parametre olarak polimorfik bir fonksiyon (2. derece tip)
def ikisine : ((α : Type) → α → α) → Nat × Bool :=
  fun f => (f Nat 1, f Bool true)
#eval ikisine kimlik

-- Church sayilari System F'te: ∀α. (α → α) → α → α
def CSayi : Type 1 := (α : Type) → (α → α) → α → α
def sifir : CSayi := fun _ _ x => x
def ard (n : CSayi) : CSayi := fun α f x => f (n α f x)
def topla (m n : CSayi) : CSayi := fun α f x => m α f (n α f x)
def carp (m n : CSayi) : CSayi := fun α f => m α (n α f)
def sayiya (n : CSayi) : Nat := n Nat (· + 1) 0
def uc : CSayi := ard (ard (ard sifir))
#eval sayiya (carp uc (topla uc uc))

#check CSayi
#check @ikisine
```

```text
$ lean SistemF.lean
5
true
(1, true)
18
CSayi : Type 1
ikisine : ((α : Type) → α → α) → Nat × Bool
```

Üç şeye dikkat:

- `ikisine`'nin tipi `((α : Type) → α → α) → Nat × Bool`: ∀ okun solunda, Ders 17.12'de HM'nin reddettiği 2. dereceden tip. Lean bunu kabul ediyor çünkü tipi biz yazdık; çıkarmaya çalışmıyor. System F'te tip çıkarımı karar verilemez (Wells, 1994); bu yüzden tip açıkça yazılan diller System F'in gücünü, tip çıkaran diller HM'nin kolaylığını seçiyor. Haskell ikisinin arasında: HM, artı kullanıcı tipini yazarsa yüksek dereceli tipler.
- Ders 17.3'teki Church sayıları artık **tipli**: `CSayi = ∀α. (α → α) → α → α`. `carp uc (topla uc uc)` = 3 · 6 = 18. Tipsiz lambda calculus'taki `add true pair` gibi anlamsızlıklar artık yazılamıyor.
- `CSayi : Type 1`. ∀α'nın α'sı `Type`'ın elemanları arasında dolaştığı için tipin kendisi bir üst evrende. System F'te ∀α. α → α'nın α'sı kendisi de olabiliyor (**impredikatif**); Lean tutarlılık için buna izin vermiyor (**predikatif**, Ders 17.16'da evrenler).

### Parametriklik

Bir fonksiyon `(α : Type) → α → α` tipindeyse, α hakkında hiçbir şey bilmiyor: α'nın elemanlarını karşılaştıramaz, toplayamaz, yazdıramaz; tipe bakarak dallanamaz bile:

```text
-- parametriklik: fonksiyon, aldigi tipe bakarak dallanamaz
def hile : (α : Type) → α → α := fun α x => if α = Nat then x else x
```

```text
$ lean Hile.lean
Hile.lean:2:44: error(lean.synthInstanceFailed): failed to synthesize instance of type class
  Decidable (α = Nat)
```

"α, `Nat`'a eşit mi?" sorusunun hesaplanabilir bir cevabı yok. Elindeki tek α değeri argüman olduğu için bu tipteki her (sonlanan) fonksiyon kimlik olmak zorunda. Reynolds'un **parametriklik** teoremi bunu genelleştiriyor; Wadler'in "bedava teoremleri" (1989) tipten doğrudan denklemler çıkarıyor: `f : ∀α. List α → List α` ise her `g` için `f (map g xs) = map g (f xs)`. `f` elemanlara dokunamadığı için yalnızca listeyi yeniden düzenleyebiliyor (ters çevirmek, ilk üçünü almak...), elemanları önce dönüştürmek ya da sonra dönüştürmek fark etmiyor. Ders 17.18'de bunun adı **doğal dönüşüm** olacak.

C++ şablonları parametrik **değil**: `if constexpr (std::is_same_v<T, int>)` ya da şablon özelleştirmesiyle bir şablon tipe göre farklı davranabiliyor. Bedava teoremler C++'ta geçerli değil.

## 2. C++ şablonları: örnekleme

```cpp
// polimorfizm.cpp: parametrik, ad-hoc ve alt tipleme (Ders 17.13).
#include <concepts>
#include <cstdio>
#include <functional>
#include <string>
#include <vector>

// ---- parametrik: her T icin ayni kod; derleyici her kullanilan T icin bir kopya uretir
template <typename T>
T kimlik(T x) { return x; }

template <typename T>
std::vector<T> ters(std::vector<T> v) {
    for (size_t i = 0, j = v.size(); i + 1 < j; i++, j--) std::swap(v[i], v[j - 1]);
    return v;
}

// ---- ad-hoc: ayni ad, tipe gore farkli kod (asiri yukleme)
std::string goster(int x) { return "int " + std::to_string(x); }
std::string goster(bool b) { return b ? "true" : "false"; }
std::string goster(const std::string &s) { return "\"" + s + "\""; }

// concept: sablona bir kisit (Haskell'deki tip sinifina en yakin sey)
template <typename T>
concept Toplanabilir = requires(T a, T b) { { a + b } -> std::same_as<T>; };

template <Toplanabilir T>
T topla_hepsi(const std::vector<T> &v, T sifir) {
    for (const T &x : v) sifir = sifir + x;
    return sifir;
}

// ---- alt tipleme: Kare bir Sekil'dir; Sekil bekleyen her yere verilebilir
struct Sekil { virtual double alan() const = 0; virtual ~Sekil() = default; };
struct Kare : Sekil { double a; explicit Kare(double a) : a(a) {} double alan() const override { return a * a; } };
struct Daire : Sekil { double r; explicit Daire(double r) : r(r) {} double alan() const override { return 3.14159 * r * r; } };

double toplam_alan(const std::vector<const Sekil *> &v) {
    double t = 0;
    for (auto *s : v) t += s->alan();
    return t;
}

// varyans: Sekil alan bir fonksiyon, Kare alan bir fonksiyonun yerine gecebilir (parametrede ters yon)
using KareIsleyici = std::function<double(const Kare &)>;
using SekilIsleyici = std::function<double(const Sekil &)>;
double kareye_uygula(const KareIsleyici &f) { Kare k(3); return f(k); }

int main() {
    printf("%d %s\n", kimlik(42), kimlik(std::string("merhaba")).c_str());
    auto v = ters(std::vector<int>{1, 2, 3, 4});
    printf("ters: %d %d %d %d\n", v[0], v[1], v[2], v[3]);
    printf("%s, %s, %s\n", goster(7).c_str(), goster(true).c_str(), goster(std::string("x")).c_str());
    printf("topla_hepsi: %d %s\n", topla_hepsi(std::vector<int>{1, 2, 3}, 0),
           topla_hepsi(std::vector<std::string>{"a", "b", "c"}, std::string()).c_str());
    Kare k(2); Daire d(1);
    printf("toplam alan: %.4f\n", toplam_alan({&k, &d}));
    SekilIsleyici alan = [](const Sekil &s) { return s.alan(); };
    printf("Sekil isleyicisi Kare isleyicisi yerine: %.1f\n", kareye_uygula(alan));
}
```

```text
$ clang++ -std=c++20 -O2 -o polimorfizm polimorfizm.cpp && ./polimorfizm
42 merhaba
ters: 4 3 2 1
int 7, true, "x"
topla_hepsi: 6 abc
toplam alan: 7.1416
Sekil isleyicisi Kare isleyicisi yerine: 9.0
```

Şablon bir kez yazılıyor ama derleyici **her kullanılan tip için ayrı bir kopya** üretiyor (monomorfizasyon). Nesne dosyasındaki semboller:

```text
$ nm -C polimorfizm.o | grep -E " (kimlik|ters)<"
std::vector<int> ters<int>(std::vector<int>)
std::string kimlik<std::string>(std::string)
int kimlik<int>(int)
```

`kimlik<int>` ve `kimlik<std::string>` ayrı makine kodları. Avantajı hız (her kopya kendi tipine göre optimize ediliyor, sanal çağrı yok); bedeli kod boyutu ve derleme süresi. ML ve Java ise tek bir kopya üretip değerleri tek tip bir temsille (kutulanmış işaretçi) taşıyor; Java'da tip argümanları çalışma zamanında siliniyor (type erasure). Rust ve C++ monomorfize ediyor, Swift ikisinin karışımını kullanıyor.

Daha önemli fark tip denetiminin **ne zaman** yapıldığı. System F ve HM'de bir çokbiçimli fonksiyon **bir kez**, tanımında denetleniyor; her tip için doğru olduğu garanti. C++ şablonu ise her örneklendiğinde, o tiple yeniden denetleniyor: şablon tanımı neredeyse hiç denetlenmiyor, hata ancak bir tip verilince ve şablonun **içinde** çıkıyor:

```cpp
// hatalar.cpp: derleyicinin reddettigi uc kullanim (Ders 17.13). Her biri ayri derlenir: -DHATA=1, 2, 3.
#include <concepts>
#include <functional>
#include <vector>
template <typename T>
concept Toplanabilir = requires(T a, T b) { { a + b } -> std::same_as<T>; };
template <Toplanabilir T> T topla_hepsi(const std::vector<T> &v, T s) { for (auto &x : v) s = s + x; return s; }
template <typename T> T topla_kisitsiz(const std::vector<T> &v, T s) { for (auto &x : v) s = s + x; return s; }
struct Sekil { virtual double alan() const { return 0; } virtual ~Sekil() = default; };
struct Kare : Sekil { double alan() const override { return 1; } };
struct Nokta { int x, y; };
int main() {
#if HATA == 1
    topla_hepsi(std::vector<Nokta>{}, Nokta{});      // kisit sablonun kapisinda reddedilir
#elif HATA == 2
    topla_kisitsiz(std::vector<Nokta>{}, Nokta{});   // hata sablonun icinde, ornekleme sirasinda
#elif HATA == 3
    std::function<double(const Sekil &)> f = [](const Kare &k) { return k.alan(); };   // parametre kovaryant olamaz
#endif
}
```

```text
$ clang++ -std=c++20 -fsyntax-only -DHATA=2 hatalar.cpp
hatalar.cpp:8:96: error: invalid operands to binary expression ('Nokta' and 'const Nokta')
1 error generated.
```

Hata 8. satırda, şablonun gövdesinde (`s + x`); kullanıcının yazdığı 16. satırda değil. Gerçek kütüphanelerde bu, onlarca satırlık örnekleme zincirleri demek. C++ şablonları bu anlamda **tipsiz** bir makro dili gibi davranıyor: Ders 17.4'teki makroların ad ile çağrısı, tiplerin dünyasında.

## 3. Ad-hoc: aşırı yükleme ve kavramlar

`goster(int)`, `goster(bool)`, `goster(std::string)` üç ayrı fonksiyon; derleyici argümanın tipine göre seçiyor. Bu, tip bilgisinin kod seçmek için kullanılması: parametrikliğin tam tersi.

C++20'nin **kavramları** (concepts) ad-hoc çokbiçimliliği parametrik bir şablona kısıt olarak ekliyor: `template <Toplanabilir T>` "yalnızca `+`'sı olan tipler için". Kısıt, şablonun kapısında denetleniyor:

```text
$ clang++ -std=c++20 -fsyntax-only -DHATA=1 hatalar.cpp
hatalar.cpp:14:5: error: no matching function for call to 'topla_hepsi'
hatalar.cpp:7:29: note: candidate template ignored: constraints not satisfied [with T = Nokta]
hatalar.cpp:7:11: note: because 'Nokta' does not satisfy 'Toplanabilir'
hatalar.cpp:6:49: note: because 'a + b' would be invalid: invalid operands to binary expression ('Nokta' and 'Nokta')
```

Hata artık kullanıcının satırında (14) ve nedeni açık: `Nokta`, `Toplanabilir`'i sağlamıyor çünkü `a + b` geçersiz. Bu, Haskell'in 1989'daki **tip sınıflarının** (Wadler ve Blott) C++ karşılığı; Lean'deki `class`/`instance` aynı fikir (Ders 17.17'deki `Funktor` sınıfı). Bir fark kalıyor: Haskell ve Lean şablonun gövdesini de kısıta göre denetliyor (gövde kısıtta olmayan bir işlem kullanırsa tanımda hata), C++ ise gövdeyi hâlâ yalnızca örneklemede denetliyor.

Tip sınıflarının nasıl derlendiği de öğretici: her kısıt, fonksiyona fazladan bir argüman olarak geçirilen bir **sözlük** (işlem işaretçileri tablosu) oluyor. `topla_hepsi :: Toplanabilir a => [a] -> a -> a`, çalışma zamanında `topla_hepsi(sozluk, v, s)` ve sözlük `+`'nın adresini taşıyor. C++'ın sanal fonksiyon tablosunun (Faz 13) değere değil tipe bağlı hali.

## 4. Alt tipleme

`Kare`, `Sekil`'in bir alt tipi: $\texttt{Kare} <: \texttt{Sekil}$. **Kapsama kuralı**:

$$
\frac{\Gamma \vdash e : S \quad S <: T}{\Gamma \vdash e : T}
$$

Bir alt tipin değeri, üst tip beklenen her yerde kullanılabilir (`toplam_alan({&k, &d})`). Barbara Liskov'un yerine koyma ilkesi (1987) bunun davranışsal hali: alt tip, üst tipin bütün sözleşmelerini (Ders 17.9'daki ön ve son koşullar) sağlamalı.

Fonksiyon tiplerinde alt tipleme ilginç:

$$
\frac{T_1 <: S_1 \quad S_2 <: T_2}{S_1 \to S_2 <: T_1 \to T_2}
$$

Sonuç tipi **aynı yönde** (kovaryant): daha özel bir şey döndüren fonksiyon, daha genel bir şey döndüren yerine geçer. Parametre tipi **ters yönde** (kontravaryant): daha **genel** bir şey kabul eden fonksiyon, daha özel bir şey kabul eden yerine geçer. Bir `Kare` işleyicisi bekleyen kod ona hep `Kare` verecek; `Sekil` işleyicisi `Kare`'yi de kabul ettiği için sorun yok. `polimorfizm.cpp`'nin son satırı bunu yapıyor (`kareye_uygula(alan)`). Tersi:

```text
$ clang++ -std=c++20 -fsyntax-only -DHATA=3 hatalar.cpp
hatalar.cpp:18:42: error: no viable conversion from '(lambda at hatalar.cpp:18:46)' to 'std::function<double (const Sekil &)>'
1 error generated.
```

`Kare` alan bir lambda, `Sekil` bekleyen bir `std::function`'a konamıyor: o `std::function` bir `Daire` ile çağrılabilirdi. Java'nın dizileri bu kuralı çiğniyor (`String[]`, `Object[]`'in alt tipi sayılıyor; diziye yazmak hem okuma hem yazma olduğu için değişmez, invariant olmalıydı) ve bedeli çalışma zamanında atılan `ArrayStoreException`. Ders 17.11'deki "tip sistemi çürük mü?" sorusunun pratikteki karşılığı.

## 5. Karşılaştırma

| | ML/Haskell | Lean | C++ şablon | Java generics |
| --- | --- | --- | --- | --- |
| ∀'nın yeri | en dışta (HM) | her yerde | her yerde (şablon parametresi) | sınıf/metot başında |
| Tip çıkarımı | tam | kısmi (yazılı tiplerle) | argümanlardan (çıkarım değil eşleme) | kısmi |
| Denetim zamanı | tanımda bir kez | tanımda bir kez | her örneklemede | tanımda bir kez |
| Parametrik mi | evet | evet | hayır (özelleştirme) | evet, ama `instanceof` ile delinebilir |
| Derleme | tek kopya (kutulu) | tek kopya | tip başına kopya | tek kopya (silme) |
| Ad-hoc | tip sınıfları | tip sınıfları | aşırı yükleme, kavramlar | aşırı yükleme, arayüzler |

---

## Alıştırmalar

**1** – System F'te $\forall \alpha.\, \alpha \to \alpha \to \alpha$ tipinde kaç farklı (sonlanan) fonksiyon vardır? Bu tip Ders 17.3'teki neyin tipi?

**2** – `template<typename T> T ilk(std::vector<T> v) { return v[0]; }` parametrik mi? Bedava teoremi `ilk(map g v) == g(ilk(v))` C++'ta her zaman doğru mu?

**3** – `Sekil* (*)(Kare*)` tipindeki bir fonksiyon işaretçisine `Kare* f(Sekil*)` atanabilir mi? C++ buna izin veriyor mu? Kuramsal olarak izin vermeli mi?

**4** – Haskell'de `show :: Show a => a -> String`. Bunu sözlük geçirerek C'ye çevir: `Show` sözlüğü nasıl bir yapı olur, `show 3` ve `show True` nasıl derlenir?

<details>
<summary>Cevaplar</summary>

**1** – İki: ilk argümanı ya da ikinci argümanı döndüren. Bunlar Church `true` ve `false`; tip, Church mantık değerlerinin tipi. Parametriklik başka bir seçeneği dışlıyor.

**2** – Parametrik gibi görünüyor ama C++ bunu garanti etmiyor: `ilk<int>` için ayrı bir özelleştirme yazılıp başka bir şey döndürülebilir. Özelleştirme yoksa teorem doğru (boş vektörde ikisi de tanımsız davranış). Ayrıca `g`'nin yan etkisi varsa (sayaç artırma) iki taraf farklı sayıda `g` çağırıyor; bedava teoremler saf fonksiyonlar için.

**3** – Kuramsal olarak evet: `Kare* f(Sekil*)`, parametrede daha genel (kontravaryant) ve sonuçta daha özel (kovaryant), dolayısıyla `Sekil* (*)(Kare*)`'nın alt tipi. C++ fonksiyon işaretçileri arasında böyle bir dönüşümü örtük olarak yapmıyor (yalnızca sanal fonksiyonların dönüş tiplerinde kovaryansa izin veriyor); bir sarmalayıcı lambda ya da `std::function` gerekiyor, `std::function` ise bunu kabul ediyor.

**4** – `struct ShowSozluk { char *(*goster)(const void *); };` ve `char *show(const ShowSozluk *d, const void *x) { return d->goster(x); }`; `ShowSozluk show_int = {int_goster}, show_bool = {bool_goster};`. `show 3` → `show(&show_int, &uc)`, `show True` → `show(&show_bool, &dogru)`. Derleyici, tip çıkarımının bulduğu tipe göre hangi sözlüğün geçirileceğine karar veriyor.

</details>

---

## Kaynaklar

- Christopher Strachey, "Fundamental Concepts in Programming Languages", 1967 ders notları (yeniden basım: *Higher-Order and Symbolic Computation* 13, 2000).
- Luca Cardelli ve Peter Wegner, "On Understanding Types, Data Abstraction, and Polymorphism", *Computing Surveys* 17(4), 1985.
- John C. Reynolds, "Towards a Theory of Type Structure", *Programming Symposium*, LNCS 19, 1974; ve "Types, Abstraction and Parametric Polymorphism", *IFIP* 1983.
- Philip Wadler, "Theorems for Free!", *FPCA* 1989.
- Philip Wadler ve Stephen Blott, "How to Make Ad-hoc Polymorphism Less Ad Hoc", *POPL* 1989.
- Barbara Liskov, "Data Abstraction and Hierarchy", *OOPSLA* 1987 (açılış konuşması).
- Benjamin C. Pierce, *Types and Programming Languages*, MIT Press, 2002, Bölüm 15–16 (alt tipleme) ve 23 (System F).
- Bjarne Stroustrup, Andrew Sutton ve diğerleri, "Concepts: The Future of Generic Programming", 2017.

**Sıradaki ders:** Cebirsel veri tipleri. Toplam ve çarpım tipleri, C'de etiketli birleşimler ve desen eşleme; tiplerin eleman sayılarının toplama, çarpma ve üs alma kurallarına uyması, dağılma ve curry eşyapıları, listeler ve ağaçlar için denklemler (Faz 6'daki halka yapısı).
