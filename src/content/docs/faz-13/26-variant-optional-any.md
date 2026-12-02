---
title: "13.26 variant, optional, any"
description: "C++17'nin üç 'kelime dağarcığı tipi': optional ile -1 ya da NULL gibi özel değerler yerine 'belki bir değer', value_or ve bad_optional_access, optional<int>'in 8 bayt olması; variant ile Ders 4.27'deki etiketli birleşimin tip güvenli hali, index, get, get_if, holds_alternative, bad_variant_access, ve atamada eski üyenin yıkılıp yenisinin kurulması; lambdaları tek bir ziyaretçide birleştiren 'asiri' kalıbı ve std::visit'in arm64'te indise göre dallanan, gövdeleri satır içine alınmış koda inmesi; özyinelemeli bir AST'yi kalıtımsız, variant ve unique_ptr ile kurmak, 2M düğümde variant 9.4 ms, sanal fonksiyon 11.6 ms; tip silen any ve bad_any_cast; hangisi ne zaman."
---

Ders 4.27'de C'de bir **etiketli birleşim** (tagged union) kurduk: bir `enum` etiket ve bir `union`, ve bir değerin birkaç tipten biri olabildiğini söylemenin elle yönetilen yolu. Etiketi yanlış okumak, ya da bir üyeyi yazıp diğerini okumak, derleyicinin göremediği hatalardı. Ders 13.2'de de aynı yapıyı (`Etiketli`) sanal fonksiyonlarla karşılaştırmış, ve ifade problemini gördüğümüzde etiketli birleşimi "yeni işlem eklemek kolay" tarafa koymuştuk. C++17, bu fikrin tip güvenli üç halini standart kütüphaneye ekledi:

| tip | ne tutar | C'deki karşılığı |
| --- | --- | --- |
| `std::optional<T>` | ya bir `T`, ya hiçbir şey | `-1`, `NULL`, ayrı bir `bool bulundu` |
| `std::variant<A, B, C>` | tam olarak biri: `A`, `B` ya da `C` | `enum` etiket + `union` |
| `std::any` | herhangi bir tip, çalışma anında belli | `void *` + bir tip kodu |

---

## 1. Üçü birden

```cpp
// uc.cpp: optional, variant, any
#include <any>
#include <cstdio>
#include <map>
#include <optional>
#include <string>
#include <variant>
#include <vector>

// optional: "belki bir deger" -- -1 ya da NULL gibi ozel degerler yerine
static std::optional<int> indis(const std::vector<std::string> &v, const std::string &aranan) {
    for (size_t i = 0; i < v.size(); i++) if (v[i] == aranan) return (int)i;
    return std::nullopt;
}

// variant: tip guvenli etiketli birlesim (Ders 4.27)
using Deger = std::variant<long, double, std::string>;

template <class... F> struct asiri : F... { using F::operator()...; };   // lambdalari tek bir ziyaretcide birlestir

static std::string yaz(const Deger &d) {
    return std::visit(asiri{
        [](long x)               { return "tamsayi " + std::to_string(x); },
        [](double x)             { return "ondalik " + std::to_string(x); },
        [](const std::string &s) { return "metin \"" + s + "\""; },
    }, d);
}

int main() {
    std::vector<std::string> adlar{"lexer", "parser", "ir", "codegen"};
    for (const char *a : {"ir", "linker"}) {
        auto i = indis(adlar, a);
        if (i) std::printf("%-7s -> %d\n", a, *i);
        else   std::printf("%-7s -> yok (value_or(-1) = %d)\n", a, i.value_or(-1));
    }
    try { (void)indis(adlar, "yok").value(); } catch (const std::bad_optional_access &h) { std::printf("value(): %s\n", h.what()); }
    std::printf("sizeof: int %zu, optional<int> %zu, optional<double> %zu, optional<std::string> %zu\n\n",
                sizeof(int), sizeof(std::optional<int>), sizeof(std::optional<double>), sizeof(std::optional<std::string>));

    std::vector<Deger> ds{42L, 3.5, std::string("merhaba")};
    for (auto &d : ds) std::printf("index %zu: %s\n", d.index(), yaz(d).c_str());
    Deger d = 7L;
    std::printf("holds<long> %d, get<long> %ld\n", std::holds_alternative<long>(d), std::get<long>(d));
    d = "artik bir metin";                                  // eski deger (long) yikilir, string kurulur
    try { (void)std::get<long>(d); } catch (const std::bad_variant_access &h) { std::printf("get<long>: %s\n", h.what()); }
    if (auto *s = std::get_if<std::string>(&d)) std::printf("get_if<string>: %s\n", s->c_str());
    std::printf("sizeof(variant<long,double,string>) = %zu (en buyuk uye %zu + etiket)\n\n", sizeof(Deger), sizeof(std::string));

    std::map<std::string, std::any> ayar;                   // any: ne olacagi derleme aninda bilinmeyen deger
    ayar["optimizasyon"] = 2; ayar["hedef"] = std::string("arm64"); ayar["hata_ayikla"] = true;
    std::printf("optimizasyon = %d, hedef = %s, hata_ayikla tipi %s\n",
                std::any_cast<int>(ayar["optimizasyon"]), std::any_cast<std::string>(ayar["hedef"]).c_str(),
                ayar["hata_ayikla"].type() == typeid(bool) ? "bool" : "?");
    try { (void)std::any_cast<double>(ayar["optimizasyon"]); } catch (const std::bad_any_cast &h) { std::printf("any_cast<double>: %s\n", h.what()); }
    std::printf("sizeof(any) = %zu\n", sizeof(std::any));
}
```

```
$ clang++ -std=c++20 -Wall -O2 uc.cpp -o uc && ./uc
ir      -> 2
linker  -> yok (value_or(-1) = -1)
value(): bad_optional_access
sizeof: int 4, optional<int> 8, optional<double> 16, optional<std::string> 32

index 0: tamsayi 42
index 1: ondalik 3.500000
index 2: metin "merhaba"
holds<long> 1, get<long> 7
get<long>: std::get: wrong alternative for variant
get_if<string>: artik bir metin
sizeof(variant<long,double,string>) = 32 (en buyuk uye 24 + etiket)

optimizasyon = 2, hedef = arm64, hata_ayikla tipi bool
any_cast<double>: bad any cast
sizeof(any) = 32
```

---

## 2. `optional`: "belki bir değer"

C'de "bulunamadı" demenin yolları hep bir **özel değerdi**: `strchr` `NULL`, `fgetc` `EOF`, bir indis fonksiyonu `-1`. Her biri bir sözleşme, ve her biri unutulabiliyor (`v[indis(...)]`, bulunamayınca `v[-1]`). Ya da Ders 13.16'daki fabrika gibi bir `nullptr` döndürmek, ki bu da yalnızca pointer'lar için çalışıyor.

`std::optional<int>` tipin kendisinde "bu bir int olmayabilir" diyor:

- **`if (i)`** ya da `i.has_value()`: değer var mı. **`*i`**: değer (yoksa tanımsız davranış, tıpkı boş pointer gibi). **`i.value()`**: değer, yoksa `std::bad_optional_access` istisnası. **`i.value_or(-1)`**: yoksa bir varsayılan.
- **`return std::nullopt;`** "değer yok", ve **`return (int)i;`** kendiliğinden bir `optional`'a dönüşüyor.

Bellekte: değer ve bir `bool`. `optional<int>` 4 + 1 + 3 dolgu = **8 bayt**, `optional<double>` 16, `optional<std::string>` 32. Heap yok: değer `optional`'ın içinde, bir birleşimde. Değer yokken `T`'nin kurucusu hiç çağrılmıyor, bu yüzden varsayılan kurucusu olmayan tipler için de çalışıyor. Ders 13.5, Alıştırma 4'teki "kurucusu başarısız olabilen" `Kesir` için `static std::optional<Kesir> yap(long p, long q)` bir fabrika fonksiyonu olurdu.

---

## 3. `variant`: tip güvenli etiketli birleşim

`std::variant<long, double, std::string>`, her an bu üç tipten **tam olarak birini** tutuyor:

```
variant<long, double, string>  (32 bayt)
+---------------------------------+----------+
| birlesim: long | double | string |  etiket  |
|        (24 bayt, string kadar)   | (index)  |
+---------------------------------+----------+
```

Ders 4.27'deki etiketli birleşimin aynısı, ama:

- **Etiket otomatik.** `index()` şu an hangi tipin tutulduğunu (0, 1, 2) veriyor, ve onu elle güncellemek imkânsız.
- **Yanlış okuma yakalanıyor.** `std::get<long>(d)`, `d` bir string tutarken `std::bad_variant_access` fırlatıyor. `std::get_if<T>(&d)` ise uygunsa bir pointer, değilse `nullptr` döndürüyor: Ders 13.13'teki `dyn_cast`'in variant hali.
- **Ömür yönetiliyor.** `d = "artik bir metin";` önce eski üyeyi (`long`) yıkıyor, sonra `std::string`'i kuruyor. C'deki birleşimde bir `std::string` üyesi olsaydı, yıkıcısını kimin ne zaman çağıracağını bilmek imkânsızdı; variant bunu etiketten biliyor. variant yıkılınca da yalnızca **o anki** üyenin yıkıcısı çalışıyor.

### `std::visit` ve `asiri` kalıbı

Bir variant'ın tuttuğu değere göre farklı kod çalıştırmak, Ders 13.17'deki çift dağıtım sorununun tek dağıtımlı hali: `std::visit(ziyaretci, d)`, `d`'nin o anki tipine uyan `ziyaretci(...)` aşırı yüklemesini çağırıyor. Ziyaretçi, her tip için bir `operator()`'ü olan herhangi bir nesne olabilir. Lambdaları birleştiren iki satırlık bir yardımcı, onu yerinde yazmanın en okunaklı yolu:

```cpp
template <class... F> struct asiri : F... { using F::operator()...; };
```

`asiri`, verilen bütün lambda tiplerinden **çoklu kalıtımla** türüyor (Ders 13.12; lambdalar sınıftır, Ders 13.23) ve hepsinin `operator()`'ünü `using` ile tek bir aşırı yükleme kümesinde topluyor (Ders 13.9'daki isim gizlemeyi aşmak için). C++17'nin sınıf şablonu argüman çıkarımı (CTAD) `asiri{...}` yazınca `F...`'i lambdalardan çıkarıyor. Standart kütüphanede yok ama neredeyse her C++17 kod tabanında var (cppreference'taki adıyla `overloaded`).

Derleyici bunu ne yapıyor?

```cpp
#include <variant>
struct A { int a; }; struct B { long b; }; struct C { double c; };
template <class... F> struct asiri : F... { using F::operator()...; };
long deger(const std::variant<A, B, C> &v) {
    return std::visit(asiri{ [](const A &x) { return (long)x.a; }, [](const B &x) { return x.b * 2; }, [](const C &x) { return (long)x.c; } }, v);
}
```

```
$ clang++ -std=c++20 -O2 -fno-exceptions -S visit_asm.cpp -o -
__Z5degerRKNSt3__17variantIJ1A1B1CEEE:
	ldr	w8, [x0, #8]            ; etiket (index), birlesimden sonra
	cmp	w8, #0
	b.le	LBB0_3
	cmp	w8, #1
	b.ne	LBB0_5
	ldr	x8, [x0]                ; B: x.b * 2
	lsl	x0, x8, #1
	ret
LBB0_3:
	cbnz	w8, LBB0_6              ; index -1: "degersiz" (asagida)
	ldrsw	x0, [x0]                ; A: (long)x.a
	ret
LBB0_5:
	ldr	d0, [x0]                ; C: (long)x.c
	fcvtzs	x0, d0
	ret
LBB0_6:
	...
	bl	__ZNSt3__126__throw_bad_variant_access...
```

Ders 12.11'deki C `switch (e->t)`'nin aynısı: etiketi oku, karşılaştır, dallan. Üç lambda **satır içine alınmış**, hiçbir dolaylı çağrı yok. Çok sayıda alternatif olduğunda derleyici bunu bir atlama tablosuna çeviriyor. Tek ek: `index` −1 durumu. Bir variant'a atama sırasında yeni değerin kurucusu istisna fırlatırsa, eski değer çoktan yıkılmış ve yenisi kurulamamış oluyor: variant **"değersiz"** (valueless by exception) kalıyor ve `visit` onu bir istisnayla bildiriyor.

---

## 4. Kalıtımsız bir AST

Ders 13.17'deki ifade ağacını variant ile kuralım. Bir sorun: bir `Topla` iki `Ifade` içeriyor, ve `Ifade` de bir `Topla` olabiliyor. variant'ın boyutu en büyük üyesinden geldiği için, `Topla`'yı doğrudan içine koymak sonsuz boyutlu bir tip demek. Çözüm, özyinelemeli düğümleri bir pointer'la (`std::unique_ptr`) **kutulamak**:

```cpp
// ast_variant.cpp: ayni ifade agaci -- kalitimsiz, std::variant ile
#include <chrono>
#include <cmath>
#include <cstdio>
#include <memory>
#include <random>
#include <string>
#include <variant>

struct Topla; struct Carp;
using Ifade = std::variant<double, std::string, std::unique_ptr<Topla>, std::unique_ptr<Carp>>;   // sayi, degisken, ikili
struct Topla { Ifade sol, sag; };
struct Carp  { Ifade sol, sag; };

template <class... F> struct asiri : F... { using F::operator()...; };

static double degerle(const Ifade &e, double x) {
    return std::visit(asiri{
        [](double v) { return v; },
        [x](const std::string &) { return x; },
        [x](const std::unique_ptr<Topla> &t) { return degerle(t->sol, x) + degerle(t->sag, x); },
        [x](const std::unique_ptr<Carp> &c)  { return degerle(c->sol, x) * degerle(c->sag, x); },
    }, e);
}
static std::string yaz(const Ifade &e) {
    return std::visit(asiri{
        [](double v) { char t[32]; std::snprintf(t, sizeof t, "%g", v); return std::string(t); },
        [](const std::string &s) { return s; },
        [](const std::unique_ptr<Topla> &t) { return "(" + yaz(t->sol) + " + " + yaz(t->sag) + ")"; },
        [](const std::unique_ptr<Carp> &c)  { return yaz(c->sol) + "*" + yaz(c->sag); },
    }, e);
}

// ayni agac, Ders 13.17'deki gibi sanal fonksiyonlarla
struct VDugum { virtual ~VDugum() = default; virtual double degerle(double x) const = 0; };
struct VSayi : VDugum { double v; explicit VSayi(double a) : v(a) {} double degerle(double) const override { return v; } };
struct VDeg : VDugum { double degerle(double x) const override { return x; } };
struct VTopla : VDugum { std::unique_ptr<VDugum> a, b; double degerle(double x) const override { return a->degerle(x) + b->degerle(x); } };
struct VCarp : VDugum { std::unique_ptr<VDugum> a, b; double degerle(double x) const override { return a->degerle(x) * b->degerle(x); } };

static std::mt19937 r(26);
static void rastgele(int d, Ifade &e, std::unique_ptr<VDugum> &v) {          // ayni agaci iki temsilde kur
    int k = d == 0 ? int(r() % 2) : 2 + int(r() % 2);          // ic dugum: her zaman ikili (tam agac)
    if (k == 0) { double s = 1 + r() % 3; e = s; v = std::make_unique<VSayi>(s); }
    else if (k == 1) { e = std::string("x"); v = std::make_unique<VDeg>(); }
    else if (k == 2) { auto t = std::make_unique<Topla>(); auto vt = std::make_unique<VTopla>();
                       rastgele(d - 1, t->sol, vt->a); rastgele(d - 1, t->sag, vt->b); e = std::move(t); v = std::move(vt); }
    else { auto c = std::make_unique<Carp>(); auto vc = std::make_unique<VCarp>();
           rastgele(d - 1, c->sol, vc->a); rastgele(d - 1, c->sag, vc->b); e = std::move(c); v = std::move(vc); }
}

int main() {
    Ifade f = std::make_unique<Topla>(Topla{std::make_unique<Carp>(Carp{std::string("x"), std::string("x")}), 3.0});
    std::printf("f = %s, f(2) = %g\n", yaz(f).c_str(), degerle(f, 2));
    std::printf("sizeof(Ifade) = %zu, sizeof(Topla) = %zu\n", sizeof(Ifade), sizeof(Topla));

    Ifade e; std::unique_ptr<VDugum> v;
    rastgele(20, e, v);                                              // 2^20 yaprak, ~2M dugum
    double t1 = 1e18, t2 = 1e18, s1 = 0, s2 = 0;
    for (int k = 0; k < 5; k++) {
        auto t0 = std::chrono::steady_clock::now(); s1 = degerle(e, 0.999);
        t1 = std::min(t1, std::chrono::duration<double, std::milli>(std::chrono::steady_clock::now() - t0).count());
        t0 = std::chrono::steady_clock::now(); s2 = v->degerle(0.999);
        t2 = std::min(t2, std::chrono::duration<double, std::milli>(std::chrono::steady_clock::now() - t0).count());
    }
    std::printf("rastgele agac: variant+visit %.2f ms, sanal fonksiyon %.2f ms, sonuclar esit: %d\n", t1, t2, s1 == s2 || (std::isnan(s1) && std::isnan(s2)));
}
```

```
$ clang++ -std=c++20 -Wall -O2 ast_variant.cpp -o av && ./av
f = (x*x + 3), f(2) = 7
sizeof(Ifade) = 32, sizeof(Topla) = 64
rastgele agac: variant+visit 9.32 ms, sanal fonksiyon 11.74 ms, sonuclar esit: 1
```

(İkinci çalıştırma: 9.48 ve 11.55 ms.)

Ders 13.17 ile karşılaştıralım:

| | Visitor + kalıtım (13.17) | `variant` + `visit` |
| --- | --- | --- |
| düğüm tipleri | açık bir hiyerarşi, her biri bir sınıf | kapalı bir liste, bir `using` satırında |
| yeni işlem | yeni bir ziyaretçi sınıfı | yeni bir `visit` çağrısı, yerinde lambdalarla |
| yeni düğüm tipi | ziyaretçi arayüzüne bir saf sanal, her ziyaretçide derleme hatası | variant'a bir tip, her `visit`'te derleme hatası (hiçbir lambda uymuyor) |
| dağıtım | iki sanal çağrı | etiket karşılaştırması, satır içi gövdeler |
| sonuç | ziyaretçinin üyesinde | doğrudan dönüş değeri |
| yapraklar | heap'te ayrı nesneler | variant'ın **içinde** (sayı, değişken adı) |

Ölçümde variant %20 hızlı: yapraklar (ağacın yarısı) ayrı heap nesneleri değil, ebeveynlerinin içinde duruyor, ve her düğümde bir dolaylı çağrı yerine bir karşılaştırma var. Ders 13.17'deki iki önemli zayıflık da gidiyor: ziyaretçiler artık bir değer döndürebiliyor (`degerle` bir `double` döndürüyor), ve bir işlem için sınıf yazmak yerine yerinde lambdalar yeterli.

Bedeli: tip listesi **kapalı**. `Ifade`'nin alternatifleri tek bir `using` satırında, ve başka bir kütüphane kendi düğüm tipini ekleyemiyor (Ders 13.13'teki `Tur` etiketinin sınırlamasının aynısı). Ve `sizeof(Ifade)` en büyük alternatifin boyutu: her düğüm, en küçük alternatif bir `double` bile olsa, 32 bayt.

Ders 13.2'deki ifade probleminin tablosu, C++'ta üç ayrı cevabın yanına yerleşti: sanal fonksiyonlar (yeni tip kolay), Visitor (yeni işlem kolay, açık hiyerarşi), variant (yeni işlem kolay, kapalı küme, en hızlı). Rust'ın `enum`'u, Haskell'in ve ML'in cebirsel veri tipleri, variant'ın dile gömülmüş halleri: bu dillerde derleyiciler ağırlıklı olarak bu biçimle yazılıyor. Faz 15–17'de AST'lerimizi yazarken, Ders 13.30'daki CAS'ta da, bu üç seçenekten hangisinin uygun olduğunu tartacağız.

---

## 5. `any`: her şey

`std::any` tipini **tamamen** siliyor (Ders 13.23'teki `std::function` gibi): içinde herhangi bir kopyalanabilir tip olabilir, ve hangisi olduğu yalnızca çalışma anında, `type()` ile (RTTI, Ders 13.13) biliniyor. `std::any_cast<int>(a)` tip tutmuyorsa `std::bad_any_cast` fırlatıyor. `sizeof(any)` 32: küçük değerler için içinde bir tampon (küçük nesne optimizasyonu), büyükleri için heap.

Kullanım alanı dar: tipin **derleme anında hiç bilinemediği** yerler, örneğin bir eklentinin kendi tipini bir çerçevenin içinden geçirmesi, ya da yukarıdaki gibi bir ayar sözlüğü. Tipleri biliyorsan variant her zaman daha iyi: daha hızlı (RTTI yok, heap yok), ve derleyici eksik durumları yakalıyor. `any`, C'deki `void *`'ın, en azından yanlış tiple okumayı yakalayan hali.

---

## Alıştırmalar

**1** – Ders 13.14'teki `sayi` ayrıştırıcısını istisna yerine `std::optional<int>` döndürecek şekilde yeniden yaz. Hatanın **nedenini** de (hangi sütunda, hangi karakter) döndürmek istersen `optional` yetiyor mu? C++23'ün `std::expected<int, Hata>`'sını kullan ya da kendi `variant<int, Hata>`'nı yaz.

**2** – `ast_variant.cpp`'deki `Ifade`'ye bir `Sin` düğümü ekle (`std::unique_ptr<Sin>`). Kaç satırda derleme hatası çıkıyor? Hata mesajı Ders 13.17'deki "abstract class" mesajlarıyla karşılaştırınca ne kadar okunaklı? (İpucu: `std::visit`, hiçbir lambdanın uymadığı bir alternatif için ne der?)

**3** – `std::variant<int, int>` yazılabilir mi? `std::get<int>` ne yapar? `std::get<0>` ve `std::get<1>`? Aynı tipten iki alternatif neden yararlı olabilir (örneğin bir ayrıştırıcıda iki farklı anlamdaki sayılar)?

**4** – `variant`'ın "değersiz" durumunu üret: bir alternatifinin kopya kurucusu fırlatan bir tip yaz, variant'a o tipten bir değer atamayı dene ve `valueless_by_exception()`'ı yazdır. Bu, Ders 13.14'teki güvenlik garantilerinden hangisi?

**5** – Ders 13.2'deki `Etiketli` C struct'ını ve ölçümünü `std::variant<Daire, Dikdortgen>` ile tekrarla. Bitişik bir `std::vector<std::variant<...>>` ile Ders 13.10'daki `std::vector<std::unique_ptr<Shape>>`'i karşılaştır. Fark nereden geliyor?

<details>
<summary>Cevaplar</summary>

**1** – `std::optional<int> sayi(std::string_view s)`: rakam olmayan bir karakter görünce `return std::nullopt;`. Ama `optional` yalnızca "başarısız" diyebiliyor, nedenini değil. `std::expected<int, AyristirmaHatasi>` (C++23) ya da `std::variant<int, AyristirmaHatasi>` ikisini birden taşıyor: başarıda değer, hatada sütun ve mesaj. Ders 13.14'teki "beklenen hata için istisna kullanma" kuralının dile yerleşmiş çözümü bu.

**2** – Her `std::visit` çağrısında bir hata (burada iki: `degerle` ve `yaz`). libc++'ın mesajı genelde "no matching function for call to object of type ..." ve bir `static_assert` ("std::visit requires the visitor to be exhaustive"), ardından variant'ın iç yapısından bir zincir. Ders 13.17'deki "abstract class" mesajları hangi ziyaretçinin eksik olduğunu doğrudan söylüyordu; variant'ınki daha gürültülü ama aynı bilgiyi veriyor.

**3** – Yazılabilir. `std::get<int>` derlenmez (hangisi? belirsiz). İndisle erişim çalışır: `std::get<0>(v)` ve `std::get<1>(v)`, ve `v.index()` hangisinin tutulduğunu söyler. Kurarken `std::variant<int, int> v(std::in_place_index<1>, 5);`. Aynı tip, farklı anlam: `variant<double, double>` ile "metre" ve "saniye", ya da bir token'ın "tamsayı sabiti" ve "satır numarası" olması. Genelde iki ayrı struct tipi (`struct Metre { double v; };`) daha okunaklı.

**4** – `struct Kirilgan { Kirilgan() = default; Kirilgan(const Kirilgan &) { throw 1; } };` `std::variant<int, Kirilgan> v = 5; Kirilgan k; try { v = k; } catch (...) {}` → `v.valueless_by_exception()` doğru. Atama, yeni değeri kurmadan önce eskisini yıktı ve kurulum fırlattı: variant ne eski ne yeni değerde. Bu **temel** garanti (geçerli ama belirsiz bir durum), güçlü değil. variant, güçlü garanti için çift tampon kullanmak (boyutunu iki katına çıkarmak) yerine bu küçük "değersiz" durumu seçmiş.

**5** – Ölçüm senin. `vector<variant>` bitişik (her eleman `sizeof(variant)` kadar, heap yok) ve dağıtım satır içi bir karşılaştırma; `vector<unique_ptr<Shape>>` her elemanı ayrı bir heap nesnesine dağıtıyor ve her çağrı dolaylı. Ders 13.2'de iki etkiyi ayırmayı Alıştırma 3'e bırakmıştık: variant, Ders 13.2'deki `Etiketli` C sürümünün tip güvenli hali olduğu için o hızın aynısını vermeli.

</details>

---

## Kaynaklar

- Nicolai M. Josuttis, *C++17: The Complete Guide*, Bölüm 15 (`std::optional`), 16 (`std::variant`), 17 (`std::any`).
- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 15.4 ("Alternatives": `variant`, `optional`, `any`).
- Michael Park, "Variant Visitation", 2015 ve sonrası (mpark.github.io; `std::visit`'in uygulama teknikleri ve performansı).
- Axel Naumann, "Variant: a type-safe union for C++17", WG21 P0088.
- cppreference.com, "std::visit" (`overloaded` yardımcısı dahil) ve "std::variant::valueless_by_exception".

**Sıradaki ders:** C++ eşzamanlılık. `std::thread`, `std::mutex`, `std::atomic` ve `std::future`, ve Faz 10'da POSIX ile elle yaptıklarımızın C++'taki karşılıkları.
