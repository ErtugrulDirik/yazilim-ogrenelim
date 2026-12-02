---
title: "13.20 Şablonlar 2"
description: "Şablonları derleme anında çalışan fonksiyonlar olarak kullanmak: tam özelleştirme ve kısmi özelleştirme ile TipAdi<vector<string*>>'ın 'vector<string*>' yazdırması; pointer_mi ve ayni_mi'yi sıfırdan yazıp static_assert ile denetlemek; SFINAE: enable_if ile yalnızca tamsayılar için ebob ve 'requirement is_integral_v<double> was not satisfied' hatası, decltype(k.size()) ile size()'ı olan ve olmayan kaplar için iki ayrı sürüm; CRTP: temel sınıfın türetilmişi şablon parametresi olarak bilmesi, alan()'ın tek bir fmul'a derlenmesi, 4M karede -ffast-math ile CRTP 0.6 ms, sanal 3.7 ms; Karsilastirilabilir karışımı ve tip başına nesne sayacı; LLVM'in PassInfoMixin'i ve InstVisitor'ı."
---

Ders 13.19'da şablonları "her tip için kodu kopyalayan" bir mekanizma olarak gördük. Ama şablonlar daha fazlası: derleyici, bir şablonun hangi sürümünü seçeceğine **derleme anında karar veriyor**, ve bu karar mekanizması kendi başına bir programlama dili. Bu derste üç aracını görüyoruz: tiplere göre farklı kod seçen **özelleştirme**, seçilemeyen sürümleri sessizce eleyen **SFINAE**, ve sanal fonksiyonların yaptığını tablosuz yapan **CRTP**.

---

## 1. Özelleştirme

Bir şablonun bazı tipler için **farklı** bir tanımı olabiliyor:

```cpp
// ozel.cpp: tam ve kismi ozellestirme, kendi tip ozelliklerimiz
#include <cstdio>
#include <string>
#include <vector>

// birincil sablon
template <class T> struct TipAdi { static const char *ad() { return "bilinmeyen"; } };
// tam ozellestirmeler: belirli tipler
template <> struct TipAdi<int>    { static const char *ad() { return "int"; } };
template <> struct TipAdi<double> { static const char *ad() { return "double"; } };
template <> struct TipAdi<std::string> { static const char *ad() { return "string"; } };
// kismi ozellestirmeler: bir tip ailesi
template <class T> struct TipAdi<T *> {
    static std::string ad() { return std::string(TipAdi<T>::ad()) + "*"; }
};
template <class T> struct TipAdi<std::vector<T>> {
    static std::string ad() { return "vector<" + std::string(TipAdi<T>::ad()) + ">"; }
};
template <class T, size_t N> struct TipAdi<T[N]> {
    static std::string ad() { return std::string(TipAdi<T>::ad()) + "[" + std::to_string(N) + "]"; }
};

// standart <type_traits>'in iki parcasini sifirdan: derleme anindaki "fonksiyonlar"
template <class T> struct pointer_mi       { static constexpr bool deger = false; };
template <class T> struct pointer_mi<T *>  { static constexpr bool deger = true; };
template <class A, class B> struct ayni_mi       { static constexpr bool deger = false; };
template <class A>          struct ayni_mi<A, A> { static constexpr bool deger = true; };

int main() {
    std::printf("%s\n", std::string(TipAdi<int>::ad()).c_str());
    std::printf("%s\n", TipAdi<double **>::ad().c_str());
    std::printf("%s\n", TipAdi<std::vector<std::string *>>::ad().c_str());
    std::printf("%s\n", TipAdi<int[16]>::ad().c_str());
    std::printf("%s\n", TipAdi<char>::ad());
    static_assert(pointer_mi<int *>::deger && !pointer_mi<int>::deger);
    static_assert(ayni_mi<long, long>::deger && !ayni_mi<long, int>::deger);
    std::printf("pointer_mi<char*> = %d, ayni_mi<int, signed> = %d\n", pointer_mi<char *>::deger, ayni_mi<int, signed>::deger);
}
```

```
$ clang++ -std=c++20 -Wall -O2 ozel.cpp -o oz && ./oz
int
double**
vector<string*>
int[16]
bilinmeyen
pointer_mi<char*> = 1, ayni_mi<int, signed> = 1
```

- **Tam özelleştirme** (`template <> struct TipAdi<int>`), tek bir tip için tamamen ayrı bir tanım. `std::hash<BigInt>` (Ders 13.8, Alıştırma 4) böyle yazılıyor.
- **Kısmi özelleştirme** (`template <class T> struct TipAdi<T *>`), bir **desen**: "herhangi bir şeye pointer". Derleyici `TipAdi<double **>` için önce `T * = double **` eşleşmesini buluyor (`T = double *`), sonra `TipAdi<double *>` için yine (`T = double`), sonra tam özelleştirme `TipAdi<double>`. Özyineleme, derleme anında.
- **En özel eşleşme kazanıyor.** `TipAdi<char>` için hiçbir özelleştirme uymuyor ve birincil şablon seçiliyor.

`pointer_mi` ve `ayni_mi`, standart `<type_traits>` başlığındaki `std::is_pointer` ve `std::is_same`'in birebir aynısı. **Tip özellikleri** (type traits) derleme anında tipler üzerinde çalışan **fonksiyonlar**: girdileri tip, çıktıları bir `constexpr` değer ya da başka bir tip. `static_assert` bu değerleri derleme anında denetliyor ve yanlışsa derlemeyi durduruyor: program çalışmadan önce "çalıştırılan" bir sınav. `ayni_mi<int, signed>` doğru: `signed` ile `int` aynı tipin iki adı.

Fonksiyon şablonları kısmi özelleştirilemiyor (yalnızca tam). Onlar için aşırı yükleme kullanılıyor, ve bu bizi bir sonraki konuya getiriyor.

---

## 2. SFINAE

Bir aşırı yükleme kümesinde bir şablon aday olduğunda, derleyici şablon argümanlarını **imzaya** yerine koyuyor. Bu yerine koyma geçersiz bir tip ya da ifade üretirse (örneğin `int::deger_tipi`), bu bir **hata değil**: o aday sessizce kümeden çıkarılıyor ve diğerlerine bakılıyor. Kuralın adı, ilk harflerinden: **SFINAE**, "Substitution Failure Is Not An Error". Bu kural, imzaya bir koşul gömerek şablonları seçmenin aracı oldu:

```cpp
// sfinae.cpp: "yerine koyma hatasi bir hata degildir"
#include <cstdio>
#include <list>
#include <string>
#include <type_traits>
#include <vector>

// 1. enable_if: yalnizca tamsayi tipleri icin
template <class T, std::enable_if_t<std::is_integral_v<T>, int> = 0>
T ebob(T a, T b) { while (b) { T t = a % b; a = b; b = t; } return a; }

// 2. iki asiri yukleme, biri secilemezse digeri: "boyut() var mi?"
template <class T>
auto eleman_say(const T &k, int) -> decltype(k.size(), size_t()) { return k.size(); }   // tercih edilen (int)
template <class T>
size_t eleman_say(const T &k, long) { size_t n = 0; for (auto it = std::begin(k); it != std::end(k); ++it) n++; return n; }

template <class T> size_t say(const T &k) { return eleman_say(k, 0); }   // 0 bir int: once ilki denenir

struct Torba {                                     // size() yok, ama gezilebilir
    int v[3] = {1, 2, 3};
    const int *begin() const { return v; }
    const int *end() const { return v + 3; }
};

int main() {
    std::printf("ebob(84, 36) = %d, ebob(84L, 35L) = %ld\n", ebob(84, 36), ebob(84L, 35L));
    std::vector<int> v(5); std::list<double> l(7); Torba t; std::string s = "merhaba";
    std::printf("say: vector %zu, list %zu, Torba %zu, string %zu\n", say(v), say(l), say(t), say(s));
}
```

```
$ clang++ -std=c++20 -Wall -O2 sfinae.cpp -o sf && ./sf
ebob(84, 36) = 12, ebob(84L, 35L) = 7
say: vector 5, list 7, Torba 3, string 7
$ clang++ -std=c++20 -c sf_hata.cpp        # double g(){ return ebob(8.0, 6.0); }
sf_hata.cpp:2:20: error: no matching function for call to 'ebob'
./sfinae.cpp:10:3: note: candidate template ignored: requirement 'std::is_integral_v<double>' was not satisfied [with T = double]
```

**`enable_if`**. `std::enable_if_t<koşul, int>`, koşul doğruysa `int`, yanlışsa **hiçbir şey** (tanımsız bir tip). `T = double` için ikinci şablon parametresinin tipi yerine konamıyor, aday eleniyor ve başka aday kalmadığı için "no matching function". Clang'ın mesajı, elemenin sebebini de söylüyor. `%` operatörü `double` için tanımsız olduğu için bu kısıt doğru: kısıt olmasaydı hata yine Ders 13.19'daki gibi gövdenin içinden gelirdi.

**İfade SFINAE'si**. `eleman_say`'in ilk sürümünün dönüş tipi `decltype(k.size(), size_t())`: virgül operatörlü bir ifadenin tipi, yani `size_t`, ama ancak `k.size()` **geçerli bir ifadeyse**. `Torba` için `k.size()` geçersiz, yerine koyma başarısız, aday eleniyor ve ikinci sürüm (elemanları tek tek sayan) seçiliyor. Vektör ve string için iki aday da geçerli: o zaman `0` argümanı devreye giriyor. `0` bir `int`, ve `int` parametreli sürüm `long` parametreliden **daha iyi eşleşme** (Ders 13.3, tam eşleşme ile dönüşüm), dolayısıyla `size()`'lı sürüm tercih ediliyor. `int`/`long` bir **öncelik** hilesi.

`std::list::size()` C++11'den beri sabit zamanlı, ama genel olarak bu kalıp "varsa hızlı yolu kullan, yoksa genel yola düş" demek. `std::distance`, yineleyici rastgele erişimliyse `son - bas`, değilse adım adım sayıyor: aynı fikir, yineleyici kategorisine göre (Ders 13.23).

SFINAE güçlü ama okunması zor: niyet ("yalnızca tamsayılar için") bir dönüş tipinin ya da varsayılan bir şablon argümanının içine gizli. C++20'nin **concepts**'i (Ders 13.21) aynı işi `template <std::integral T>` ya da `requires requires(T k) { k.size(); }` diye, açıkça yazmanın yolu. SFINAE'yi yine de bilmek gerekiyor: C++20 öncesi bütün standart kütüphane ve LLVM'in büyük kısmı onunla yazılmış.

---

## 3. CRTP: sanal fonksiyonsuz çok biçimlilik

Tuhaf görünen bir kalıp: bir sınıf, **kendisini** şablon argümanı olarak verdiği bir temelden türüyor.

```cpp
struct Kare : Sekil<Kare> { ... };
```

Adı da buradan: **CRTP**, "Curiously Recurring Template Pattern" (merak uyandıracak biçimde yinelenen şablon kalıbı; James Coplien, 1995). Temel sınıf, türetilmiş sınıfın **tipini** şablon parametresi olarak biliyor ve `this`'i ona `static_cast` ile çevirebiliyor. Sanal fonksiyonun çalışma anında yaptığı işi (türetilmişin fonksiyonunu bulmak), CRTP derleme anında yapıyor.

```cpp
// crtp.cpp: Curiously Recurring Template Pattern -- sanal fonksiyonsuz cok bicimlilik
#include <chrono>
#include <cstdio>
#include <vector>

// --- 1. statik cok bicimlilik: temel, turetilmisi sablon parametresi olarak biliyor
template <class Turetilmis>
struct Sekil {
    double alan() const { return static_cast<const Turetilmis &>(*this).alan_hesapla(); }   // sanal degil
    double iki_kat_alan() const { return 2 * alan(); }                                        // ortak kod
};
struct Kare : Sekil<Kare>   { double a; double alan_hesapla() const { return a * a; } };
struct Daire : Sekil<Daire> { double r; double alan_hesapla() const { return 3.14159265358979 * r * r; } };

template <class S> double toplam(const std::vector<S> &v) { double t = 0; for (auto &s : v) t += s.alan(); return t; }

// --- ayni sey sanal fonksiyonla
struct SSekil { virtual ~SSekil() = default; virtual double alan() const = 0; };
struct SKare : SSekil { double a; explicit SKare(double x) : a(x) {} double alan() const override { return a * a; } };
double stoplam(const std::vector<SSekil *> &v) { double t = 0; for (auto *s : v) t += s->alan(); return t; }

// --- 2. karisim (mixin): turetilmisin == ve < 'sinden diger karsilastirmalari uret (C++20 oncesi)
template <class T> struct Karsilastirilabilir {
    friend bool operator!=(const T &a, const T &b) { return !(a == b); }
    friend bool operator>(const T &a, const T &b) { return b < a; }
    friend bool operator<=(const T &a, const T &b) { return !(b < a); }
    friend bool operator>=(const T &a, const T &b) { return !(a < b); }
};
struct Surum : Karsilastirilabilir<Surum> {
    int buyuk, kucuk;
    friend bool operator==(const Surum &a, const Surum &b) { return a.buyuk == b.buyuk && a.kucuk == b.kucuk; }
    friend bool operator<(const Surum &a, const Surum &b) { return a.buyuk != b.buyuk ? a.buyuk < b.buyuk : a.kucuk < b.kucuk; }
};

// --- 3. tip basina sayac: her turetilmis tip kendi static uyesini alir
template <class T> struct NesneSayaci {
    static inline int canli = 0;
    NesneSayaci() { ++canli; }
    NesneSayaci(const NesneSayaci &) { ++canli; }
    ~NesneSayaci() { --canli; }
};
struct Dugum : NesneSayaci<Dugum> {};
struct Kenar : NesneSayaci<Kenar> {};

template <class F> static double ms(F f) {
    double enk = 1e18;
    for (int k = 0; k < 5; k++) {
        auto t0 = std::chrono::steady_clock::now(); volatile double r = f(); (void)r;
        enk = std::min(enk, std::chrono::duration<double, std::milli>(std::chrono::steady_clock::now() - t0).count());
    }
    return enk;
}

int main() {
    std::vector<Kare> kareler(1 << 22); for (size_t i = 0; i < kareler.size(); i++) kareler[i].a = (i % 100) * 0.5;
    std::vector<SKare> sk; sk.reserve(kareler.size()); for (auto &k : kareler) sk.emplace_back(k.a);
    std::vector<SSekil *> sp; for (auto &k : sk) sp.push_back(&k);
    std::printf("Kare{3}.iki_kat_alan() = %g, Daire{1}.alan() = %.5f\n", Kare{{}, 3}.iki_kat_alan(), Daire{{}, 1}.alan());
    std::printf("4M kare, toplam alan: CRTP %.2f ms, sanal %.2f ms (sonuclar esit: %d)\n",
                ms([&] { return toplam(kareler); }), ms([&] { return stoplam(sp); }), toplam(kareler) == stoplam(sp));

    Surum a{{}, 1, 4}, b{{}, 1, 10};
    std::printf("1.4 < 1.10: %d, 1.4 >= 1.10: %d, 1.4 != 1.4: %d\n", a < b, a >= b, a != a);
    { Dugum d1, d2, d3; Kenar e1; std::printf("canli: Dugum %d, Kenar %d\n", Dugum::canli, Kenar::canli); }
    std::printf("kapsamdan sonra: Dugum %d, Kenar %d\n", Dugum::canli, Kenar::canli);
}
```

```
$ clang++ -std=c++20 -Wall -O2 crtp.cpp -o crtp && ./crtp
Kare{3}.iki_kat_alan() = 18, Daire{1}.alan() = 3.14159
4M kare, toplam alan: CRTP 3.62 ms, sanal 3.65 ms (sonuclar esit: 1)
1.4 < 1.10: 1, 1.4 >= 1.10: 0, 1.4 != 1.4: 0
canli: Dugum 3, Kenar 1
kapsamdan sonra: Dugum 0, Kenar 0
$ clang++ -std=c++20 -O2 -ffast-math crtp.cpp -o crtp2 && ./crtp2
...
4M kare, toplam alan: CRTP 0.62 ms, sanal 3.65 ms (sonuclar esit: 1)
...
```

### Statik çok biçimlilik

`Sekil<Kare>::alan()`'ın içinde `*this`, aslında bir `Kare`'nin temel parçası (Ders 13.9'daki düzen: temel 0. baytta), ve `static_cast<const Kare &>` bunu derleme anında bilinen bir dönüşümle türetilmişe çeviriyor. `iki_kat_alan()` gibi **ortak kod** temelde bir kez yazılıyor ama her türetilmiş tip için ayrı örnekleniyor. Derlenmiş hali:

```
$ clang++ -std=c++20 -O2 -S crtp_asm.cpp -o -       # double bir(const Kare &k) { return k.alan(); }
__Z3birRK4Kare:
	ldr	d0, [x0]
	fmul	d0, d0, d0
	ret
```

Tablo yok, çağrı yok, vptr yok (`Kare` 8 bayt): `alan()` → `alan_hesapla()` → `a * a`, tek bir `fmul`. Ders 13.10'daki `final` ile sanallığın kaldırılmasının, her zaman garanti olan hali.

Ölçüm ilginç bir ders veriyor. Varsayılan seçeneklerle iki sürüm **aynı hızda** (3.6 ms): sanal çağrının maliyeti görünmüyor. Neden? Darboğaz çağrı değil, `t += ...` toplamaları. Kayan nokta toplaması birleşmeli değil (Ders 3'teki yuvarlama), derleyici toplama sırasını değiştiremiyor, ve her toplama bir öncekinin sonucunu bekliyor: 4M × ~3 çevrimlik bir bağımlılık zinciri (Ders 11.2'deki gecikme). Sıra dışı yürütme (out-of-order) sanal çağrıları bu zincirin gölgesinde paralel yürütüyor. `-ffast-math` ile derleyiciye toplama sırasını değiştirme izni verince CRTP sürümü **vektörleşiyor** (Ders 11.15) ve 6 kat hızlanıyor (0.6 ms). Sanal sürüm vektörleşemiyor: her elemanda hangi fonksiyonun çağrılacağı belli değil. CRTP'nin gerçek kazancı tek bir çağrının bedeli değil, derleyicinin **görüş alanı**: satır içine alma, onu izleyen bütün optimizasyonların kapısını açıyor.

### Bedeli

CRTP'de `Sekil<Kare>` ile `Sekil<Daire>` **farklı tipler**, ortak bir temelleri yok. Ders 13.10'daki `std::vector<std::unique_ptr<Shape>>` gibi karışık bir koleksiyon kurulamıyor: `std::vector<Kare>` ve `std::vector<Daire>` ayrı ayrı. `toplam` bir şablon ve her tip için ayrı örnekleniyor (Ders 13.19'daki kod şişmesi). CRTP, tipin **derleme anında** bilindiği yerler için. Karışık koleksiyonlar için ya sanal fonksiyonlar ya da Ders 13.26'daki `std::variant`.

### Karışımlar (mixins)

CRTP'nin ikinci kullanımı, türetilmiş sınıfa **hazır işlevsellik eklemek**:

- **`Karsilastirilabilir<T>`**: türetilmiş sınıf yalnızca `==` ve `<` yazıyor, temel dört operatörü daha üretiyor (her biri `T` tipinde parametre aldığı için temelin `T`'yi bilmesi gerekiyor). C++20'de `<=>` bunu gereksiz kıldı (Ders 13.8), ama Boost.Operators kütüphanesi bu kalıpla yazılmış.
- **`NesneSayaci<T>`**: her tip için **ayrı** bir sayaç. `NesneSayaci<Dugum>` ve `NesneSayaci<Kenar>` iki farklı örnekleme, dolayısıyla iki ayrı `static` üye. Sıradan bir temel sınıfla bütün türetilmişler tek bir sayacı paylaşırdı. Ders 13.13'teki `classof`'u ya da bir sınıfın adını her türetilmiş sınıfta yeniden yazmadan üretmek için de aynı hile kullanılıyor.

### LLVM'de CRTP

LLVM'in yeni geçiş yöneticisinde her optimizasyon geçişi şöyle tanımlanıyor:

```cpp
struct SabitKatlama : PassInfoMixin<SabitKatlama> {
    PreservedAnalyses run(Function &F, FunctionAnalysisManager &AM);
};
```

`PassInfoMixin<T>`, `name()` gibi yardımcıları T'nin tipinden üretiyor. Geçiş yöneticisi geçişleri bir listede tutmak için sonunda bir tip silme sarmalayıcısı (bir sanal arayüz) kullanıyor, ama geçişin kendi kodu ve onun çağırdığı analizler şablonlarla bağlanıyor: sanal çağrı yalnızca en dış sınırda, her geçiş çalıştırmasında bir kez. Ders 13.17'de sözünü ettiğimiz `InstVisitor<Derived>` de CRTP: `visit(I)`, komutun etiketine göre bir `switch` yapıp `static_cast<Derived *>(this)->visitAdd(I)`'yi çağırıyor, ve türetilmiş sınıfın ezmediği her `visitXxx`, temelin varsayılanına düşüyor. Çift dağıtım, iki sanal çağrı yerine bir `switch` ve bir derleme anı seçimiyle.

---

## Alıştırmalar

**1** – `TipAdi`'na `const T` ve `T &` için kısmi özelleştirmeler ekle. `TipAdi<const std::vector<int *> &>::ad()` ne yazdırıyor? Özelleştirmelerin sırası (hangisinin önce eşleştiği) nasıl belirleniyor?

**2** – `std::remove_pointer`'ı sıfırdan yaz: `template <class T> struct pointersiz { using tip = T; };` ve bir kısmi özelleştirme. `pointersiz<int ***>::tip` nedir? Bütün pointer katmanlarını soyan bir `tum_pointersiz` yaz (özyinelemeyle).

**3** – `say` fonksiyonunu C++20 concepts ile yeniden yaz: `if constexpr (requires { k.size(); })`. `int`/`long` öncelik hilesine artık gerek var mı?

**4** – CRTP'de türetilmiş sınıf `alan_hesapla`'yı yazmayı unutursa ne olur? Hata ne zaman ve nerede çıkıyor? Bir de `struct Daire2 : Sekil<Kare>` (yanlış tip) yazmayı dene: derleyici yakalıyor mu? Temelin kurucusunu `private` yapıp `friend Turetilmis;` ekleyerek bunu nasıl önlersin?

**5** – Ders 13.17'deki Visitor'ı CRTP ile yeniden yaz: `template <class D, class Sonuc> struct Ziyaretci { Sonuc ziyaret(const Ifade &e) { switch (e.tur()) { case Tur::Sayi: return static_cast<D*>(this)->sayi(static_cast<const Sayi &>(e)); ... } } };`. Bu, Ders 13.17'deki "sonucu üyede taşı" sorununu nasıl çözüyor? Ne kaybediliyor?

<details>
<summary>Cevaplar</summary>

**1** – `template <class T> struct TipAdi<const T> { ... "const " + ... }` ve `TipAdi<T &>`. Sonuç "const vector<int*>&" gibi bir şey (yazım sırası seçimine bağlı). Kısmi özelleştirmeler arasında "daha özel olan" kazanıyor: biri diğerinin bütün eşleşmelerini kapsıyorsa, kapsanan daha özel. Hiçbiri diğerinden daha özel değilse ve ikisi de uyuyorsa çağrı belirsiz ve hata.

**2** – `template <class T> struct pointersiz<T *> { using tip = T; };` → `pointersiz<int ***>::tip` = `int **` (tek katman). `template <class T> struct tum_pointersiz { using tip = T; }; template <class T> struct tum_pointersiz<T *> { using tip = typename tum_pointersiz<T>::tip; };` → `int`. Ders 13.19, Alıştırma 5'teki `typename` burada gerekli: `tum_pointersiz<T>::tip` bağımlı bir ad.

**3** – `template <class T> size_t say(const T &k) { if constexpr (requires { k.size(); }) return k.size(); else { size_t n = 0; for (auto &x : k) { (void)x; n++; } return n; } }`. Tek fonksiyon, iki dal, ve `if constexpr` seçilmeyen dalı hiç örneklemediği için `Torba`'da `k.size()` derlenmeye çalışılmıyor. Öncelik hilesine gerek kalmıyor.

**4** – `alan_hesapla` yoksa hata `Sekil<Kare>::alan()` **örneklendiğinde**, yani biri `alan()`'ı çağırdığında çıkıyor: "no member named 'alan_hesapla' in 'Kare'". Çağıran yoksa hiç çıkmıyor. `Daire2 : Sekil<Kare>` derleniyor ve `alan()`, bir Daire2'yi Kare sanıp `static_cast` ile tanımsız davranışa giriyor. Önlem: `Sekil` içinde `private: Sekil() = default; friend Turetilmis;`. Artık yalnızca `Turetilmis` (Kare) `Sekil<Kare>`'yi kurabilir, ve `Daire2`'nin kurucusu derlenmez.

**5** – Dönüş tipi bir şablon parametresi olduğu için her ziyaretçi kendi tipini doğrudan döndürüyor: `Degerlendirici : Ziyaretci<Degerlendirici, double>` ve `return ziyaret(*n.sol) + ziyaret(*n.sag);`. Sanal çağrı yok ve küçük ziyaret fonksiyonları satır içine alınabiliyor. Kaybedilen: ziyaretçiler artık ortak bir temele sahip değil (bir `Ziyaretci &` parametresi alan genel bir `gez` fonksiyonu yazılamıyor), ve düğümlerin bir etiket alanı taşıması gerekiyor (Ders 13.13). Clang'ın `StmtVisitor`'ı tam olarak bu tasarım.

</details>

---

## Kaynaklar

- David Vandevoorde, Nicolai M. Josuttis, Douglas Gregor, *C++ Templates: The Complete Guide* (2. baskı), Bölüm 8 ("Compile-Time Programming"), 16 (özelleştirme), 19 ("Implementing Traits"), 21.2 (CRTP).
- James O. Coplien, "Curiously Recurring Template Patterns", *C++ Report*, Şubat 1995.
- Andrei Alexandrescu, *Modern C++ Design*, Bölüm 2 ("Techniques") ve 3 ("Typelists").
- LLVM, "Writing an LLVM Pass" (New Pass Manager) ve `llvm/include/llvm/IR/PassManager.h` (`PassInfoMixin`), `llvm/include/llvm/IR/InstVisitor.h`.
- cppreference.com, "SFINAE" ve "std::enable_if".

**Sıradaki ders:** Concepts ve constexpr. C++20'nin şablon gereksinimlerini açıkça yazmayı sağlayan concepts'i, derleme anında çalışan fonksiyonları (`constexpr`, `consteval`), ve bir asal sayı tablosunun programın içine hazır olarak gömülmesini.
