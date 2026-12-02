---
title: "13.17 Tasarım kalıpları 2: Visitor"
description: "Derleyicinin en çok kullandığı kalıp: AST düğüm sınıflarına dokunmadan yeni işlemler eklemek. Bir fonksiyonun iki nesnenin dinamik tipine göre seçilmesi gereken çift dağıtım sorunu; kabul()'ün sanal çağrısı (birinci dağıtım) ve içindeki z.ziyaret(*this)'in aşırı yükleme ile derleme anında seçilmesi (ikinci dağıtım), arm64'te iki dolaylı atlama; f(x, y) = x*sin(x*y) + 3*x üzerinde yazdırma, değerlendirme, kopyalama, Ders 12.13'ün kurallarıyla sembolik türev ve düğüm sayma ziyaretçileri; türevin sonlu farkla ve Python ile doğrulanması; yeni bir Us düğümü eklemenin yedi derleme hatasıyla bütün ziyaretçileri güncellemeye zorlaması; sonucu ziyaretçinin içinde taşımak; LLVM ve Clang'daki RecursiveASTVisitor ve InstVisitor."
---

Ders 13.2'nin sonunda **ifade problemini** gördük: bir tip hiyerarşisinde yeni **tip** eklemek kolaysa (sanal fonksiyonlar), yeni **işlem** eklemek zor. Her yeni işlem, her sınıfa yeni bir sanal fonksiyon demek. Bir derleyicide durum tam olarak ikincisi: AST'nin düğüm tipleri (sayı, değişken, toplama, çağrı, döngü...) dilin tanımıyla birlikte neredeyse **sabit**, ama düğümler üzerindeki işlemler (yazdırma, tip denetimi, sabit katlama, sadeleştirme, türev, kod üretimi, hata mesajı için konum bulma...) sürekli artıyor. Her işlemi her düğüm sınıfına bir sanal fonksiyon olarak eklemek, düğüm sınıflarını bütün derleyicinin bilgisini taşıyan dev sınıflara çevirir ve Ders 13.15'teki Tek Sorumluluk ilkesini çiğner.

**Visitor** (ziyaretçi) kalıbı, işlemleri düğümlerden ayırıp her işlemi **ayrı bir sınıf** yapıyor. Ders 12.11'de C'de `switch (e->t)` ile yaptığımızın nesne yönelimli, tip güvenli hali.

---

## 1. Çift dağıtım sorunu

Bir "yazdırma" işlemini hem düğüme hem işleme göre seçmek istiyoruz:

```
                  Sayi       Degisken     Topla       Carp
Yazdirici         "%g"       ad           "(a + b)"   "a*b"
Degerlendirici    v          ortam[ad]    a + b       a * b
Turev             0          1 ya da 0    a' + b'     a'b + ab'
```

Doğru hücre **iki** nesnenin dinamik tipine bağlı: düğümün ve ziyaretçinin. C++'ın sanal fonksiyonları yalnızca **bir** nesnenin dinamik tipine göre seçim yapıyor (`this`'in). Buna **tek dağıtım** (single dispatch) deniyor. İki tipe göre seçim, **çift dağıtım** (double dispatch), dilde doğrudan yok. Visitor kalıbı onu iki tek dağıtımla kuruyor.

---

## 2. Kalıp

```cpp
// ast.hpp: ifade agaci dugumleri ve ziyaretci arayuzu
#pragma once
#include <memory>
#include <string>

struct Sayi; struct Degisken; struct Topla; struct Carp; struct Sin;

struct Ziyaretci {                                  // her dugum turu icin bir "ziyaret"
    virtual ~Ziyaretci() = default;
    virtual void ziyaret(const Sayi &) = 0;
    virtual void ziyaret(const Degisken &) = 0;
    virtual void ziyaret(const Topla &) = 0;
    virtual void ziyaret(const Carp &) = 0;
    virtual void ziyaret(const Sin &) = 0;
};

struct Ifade {
    virtual ~Ifade() = default;
    virtual void kabul(Ziyaretci &z) const = 0;     // birinci dagitim: dugumun turu
};
using IfadeP = std::unique_ptr<Ifade>;

// her dugum ayni tek satiri yaziyor: ikinci dagitim, asiri yukleme ile derleme aninda
#define KABUL void kabul(Ziyaretci &z) const override { z.ziyaret(*this); }

struct Sayi : Ifade     { double v; explicit Sayi(double x) : v(x) {} KABUL };
struct Degisken : Ifade { std::string ad; explicit Degisken(std::string a) : ad(std::move(a)) {} KABUL };
struct Topla : Ifade    { IfadeP sol, sag; Topla(IfadeP a, IfadeP b) : sol(std::move(a)), sag(std::move(b)) {} KABUL };
struct Carp : Ifade     { IfadeP sol, sag; Carp(IfadeP a, IfadeP b) : sol(std::move(a)), sag(std::move(b)) {} KABUL };
struct Sin : Ifade      { IfadeP arg; explicit Sin(IfadeP a) : arg(std::move(a)) {} KABUL };

// kisa kurucular
inline IfadeP sayi(double v) { return std::make_unique<Sayi>(v); }
inline IfadeP deg(const char *a) { return std::make_unique<Degisken>(a); }
inline IfadeP topla(IfadeP a, IfadeP b) { return std::make_unique<Topla>(std::move(a), std::move(b)); }
inline IfadeP carp(IfadeP a, IfadeP b) { return std::make_unique<Carp>(std::move(a), std::move(b)); }
inline IfadeP sin_(IfadeP a) { return std::make_unique<Sin>(std::move(a)); }
```

Bütün düzenek iki satır:

1. **`e.kabul(z)`** sanal bir çağrı: `e`'nin dinamik tipine göre, örneğin `Carp::kabul` seçiliyor. **Birinci dağıtım.**
2. **`Carp::kabul`'ün içinde `z.ziyaret(*this)`**: burada `*this`'in statik tipi `const Carp &`. Derleyici beş `ziyaret` aşırı yüklemesinden `ziyaret(const Carp &)`'ı **derleme anında** seçiyor (Ders 13.3), ve bu çağrı da sanal: `z`'nin dinamik tipine göre, örneğin `Yazdirici::ziyaret(const Carp &)`'a gidiyor. **İkinci dağıtım.**

Her düğüm sınıfının `kabul`'ü harfi harfine aynı tek satır (makro bu yüzden), ama **her birinde** `*this` farklı bir tipte ve farklı bir aşırı yüklemeyi seçtiriyor. Hile burada: düğüm, kendi tipini ziyaretçiye **söylüyor**. `kabul`'ü bir kez temelde yazmak işe yaramazdı: temelde `*this` bir `const Ifade &` olurdu.

Makine düzeyinde:

```cpp
void Carp::kabul(Ziyaretci &z) const { z.ziyaret(*this); }
```

```
$ clang++ -std=c++20 -O2 -S kabul2.cpp -o -
__ZNK4Carp5kabulER9Ziyaretci:
	mov	x8, x0              ; x8 = this (Carp)
	ldr	x9, [x1]            ; x9 = z->vptr
	ldr	x2, [x9, #24]       ; vptr[3] = ziyaret(const Carp &)   (2 yikicidan ve ziyaret(Topla)'dan sonra)
	mov	x0, x1              ; yeni this = &z
	mov	x1, x8              ; argüman = this (Carp)
	br	x2                  ; ziyaretcinin fonksiyonuna atla
```

`e.kabul(z)` bir dolaylı atlama (Ders 13.10), `kabul` de ikinci bir dolaylı atlama. Çift dağıtımın bedeli iki sanal çağrı, ve iki `this`'in yer değiştirmesi: düğüm, ziyaretçiye **argüman** olarak gidiyor.

---

## 3. Beş işlem, düğümlere dokunmadan

```cpp
// ziyaretciler.cpp: dugum siniflarina dokunmadan dort islem
#include <cmath>
#include <cstdio>
#include <map>
#include "ast.hpp"

// 1. yazdirma
struct Yazdirici : Ziyaretci {
    std::string s;
    void ziyaret(const Sayi &n) override { char t[32]; std::snprintf(t, sizeof t, "%g", n.v); s += t; }
    void ziyaret(const Degisken &n) override { s += n.ad; }
    void ziyaret(const Topla &n) override { s += "("; n.sol->kabul(*this); s += " + "; n.sag->kabul(*this); s += ")"; }
    void ziyaret(const Carp &n) override { n.sol->kabul(*this); s += "*"; n.sag->kabul(*this); }
    void ziyaret(const Sin &n) override { s += "sin("; n.arg->kabul(*this); s += ")"; }
};
static std::string yaz(const Ifade &e) { Yazdirici y; e.kabul(y); return y.s; }

// 2. degerlendirme: sonucu ziyaretcinin icinde tasi
struct Degerlendirici : Ziyaretci {
    const std::map<std::string, double> &ortam;
    double sonuc = 0;
    explicit Degerlendirici(const std::map<std::string, double> &o) : ortam(o) {}
    double hesapla(const Ifade &e) { e.kabul(*this); return sonuc; }
    void ziyaret(const Sayi &n) override { sonuc = n.v; }
    void ziyaret(const Degisken &n) override { sonuc = ortam.at(n.ad); }
    void ziyaret(const Topla &n) override { double a = hesapla(*n.sol); sonuc = a + hesapla(*n.sag); }
    void ziyaret(const Carp &n) override { double a = hesapla(*n.sol); sonuc = a * hesapla(*n.sag); }
    void ziyaret(const Sin &n) override { sonuc = std::sin(hesapla(*n.arg)); }
};

// 3. kopyalama (turev icin gerekli)
struct Kopyalayici : Ziyaretci {
    IfadeP sonuc;
    IfadeP kopya(const Ifade &e) { e.kabul(*this); return std::move(sonuc); }
    void ziyaret(const Sayi &n) override { sonuc = sayi(n.v); }
    void ziyaret(const Degisken &n) override { sonuc = deg(n.ad.c_str()); }
    void ziyaret(const Topla &n) override { auto a = kopya(*n.sol); sonuc = topla(std::move(a), kopya(*n.sag)); }
    void ziyaret(const Carp &n) override { auto a = kopya(*n.sol); sonuc = carp(std::move(a), kopya(*n.sag)); }
    void ziyaret(const Sin &n) override { sonuc = sin_(kopya(*n.arg)); }
};

// 4. sembolik turev (Ders 12.13'un kurallari): yeni bir agac uretir
struct Turev : Ziyaretci {
    std::string x;
    IfadeP sonuc;
    Kopyalayici k;
    explicit Turev(std::string d) : x(std::move(d)) {}
    IfadeP al(const Ifade &e) { e.kabul(*this); return std::move(sonuc); }
    void ziyaret(const Sayi &) override { sonuc = sayi(0); }
    void ziyaret(const Degisken &n) override { sonuc = sayi(n.ad == x ? 1 : 0); }
    void ziyaret(const Topla &n) override { auto a = al(*n.sol); sonuc = topla(std::move(a), al(*n.sag)); }
    void ziyaret(const Carp &n) override {                      // (uv)' = u'v + uv'
        auto du = al(*n.sol), dv = al(*n.sag);
        sonuc = topla(carp(std::move(du), k.kopya(*n.sag)), carp(k.kopya(*n.sol), std::move(dv)));
    }
    void ziyaret(const Sin &n) override {                       // sin(u)' = cos(u) u' = sin(u + pi/2) u'
        auto du = al(*n.arg);
        sonuc = carp(sin_(topla(k.kopya(*n.arg), sayi(1.5707963267948966))), std::move(du));
    }
};

// 5. dugum sayaci: tur basina
struct Sayac : Ziyaretci {
    int sayi_ = 0, deg_ = 0, ikili = 0, fonk = 0;
    void ziyaret(const Sayi &) override { sayi_++; }
    void ziyaret(const Degisken &) override { deg_++; }
    void ziyaret(const Topla &n) override { ikili++; n.sol->kabul(*this); n.sag->kabul(*this); }
    void ziyaret(const Carp &n) override { ikili++; n.sol->kabul(*this); n.sag->kabul(*this); }
    void ziyaret(const Sin &n) override { fonk++; n.arg->kabul(*this); }
};

int main() {
    // f(x, y) = x*sin(x*y) + 3*x
    IfadeP f = topla(carp(deg("x"), sin_(carp(deg("x"), deg("y")))), carp(sayi(3), deg("x")));
    std::map<std::string, double> ortam{{"x", 0.5}, {"y", 2}};
    Degerlendirici d(ortam);
    std::printf("f      = %s\n", yaz(*f).c_str());
    std::printf("f(0.5, 2) = %.10f\n", d.hesapla(*f));
    IfadeP df = Turev("x").al(*f);
    std::printf("df/dx  = %s\n", yaz(*df).c_str());
    std::printf("df/dx(0.5, 2) = %.10f\n", d.hesapla(*df));
    double h = 1e-6, x0 = 0.5, y0 = 2;
    std::map<std::string, double> a{{"x", x0 + h}, {"y", y0}}, b{{"x", x0 - h}, {"y", y0}};
    std::printf("sonlu fark    = %.10f\n", (Degerlendirici(a).hesapla(*f) - Degerlendirici(b).hesapla(*f)) / (2 * h));
    Sayac s; df->kabul(s);
    std::printf("df dugumleri: %d sayi, %d degisken, %d ikili, %d fonksiyon\n", s.sayi_, s.deg_, s.ikili, s.fonk);
}
```

```
$ clang++ -std=c++20 -Wall -O2 ziyaretciler.cpp -o z && ./z
f      = (x*sin(x*y) + 3*x)
f(0.5, 2) = 1.9207354924
df/dx  = ((1*sin(x*y) + x*sin((x*y + 1.5708))*(1*y + x*0)) + (0*x + 3*1))
df/dx(0.5, 2) = 4.3817732907
sonlu fark    = 4.3817732907
df dugumleri: 7 sayi, 8 degisken, 14 ikili, 2 fonksiyon
```

```
$ python3 -c "import math; x,y=0.5,2; print('%.10f'%(x*math.sin(x*y)+3*x)); print('%.10f'%(math.sin(x*y)+x*math.cos(x*y)*y+3))"
1.9207354924
4.3817732907
```

$f(x, y) = x \sin(xy) + 3x$, $\partial f / \partial x = \sin(xy) + xy \cos(xy) + 3$. Değer, türev, sonlu fark ve Python on basamakta aynı. Ham türev Ders 12.13'teki gibi şişkin (`1*sin(...)`, `x*0`, `0*x + 3*1`): sadeleştirme de bir ziyaretçi olurdu (Alıştırma 2). `cos` düğümümüz olmadığı için $\cos u = \sin(u + \pi/2)$ kullandık; Alıştırma 1 bunu düzeltiyor.

Gözlemler:

- **Beş işlem, beş sınıf, ve düğüm sınıflarında tek bir satır değişmedi.** Yeni bir işlem (tip denetimi, kod üretimi) yeni bir dosya. Ders 13.15'teki Açık/Kapalı ilkesi, **işlemler** ekseninde sağlanıyor.
- **Her işlemin durumu ziyaretçinin içinde.** Yazdırıcının biriktirdiği string, değerlendiricinin ortamı, türevin hangi değişkene göre alındığı. Ders 12.11'deki C sürümünde bunlar ekstra fonksiyon parametreleriydi.
- **Sonuç bir üyede taşınıyor.** `ziyaret` `void` döndürüyor (her ziyaretçi farklı bir tip döndürmek isterdi: `std::string`, `double`, `IfadeP`). Kalıbın en sık şikâyet edilen yanı bu: `hesapla` gibi küçük sarmalayıcılar "çağır, sonucu üyeden oku" deyimini gizliyor. Ders 13.20'de şablonlarla dönüş tipini ziyaretçinin parametresi yapacağız; Ders 13.26'daki `std::visit` de sonucu doğrudan döndürüyor.
- **Gezinmeyi kim yapıyor?** Burada her ziyaretçi alt düğümleri kendisi geziyor (`n.sol->kabul(*this)`). Yazdırıcı araya `" + "` koymak için sırayı kontrol etmek zorunda; Sayac için sıra önemsiz ve her ziyaretçide aynı gezinme kodunu tekrarlıyoruz. Gezinmeyi temele taşıyan çeşitleri bölüm 5'te.

---

## 4. Bedeli: yeni bir düğüm tipi

İfade problemi ortadan kalkmadı, yalnızca yer değiştirdi. Yeni bir **düğüm** eklemek (örneğin bir üs alma, `Us`) artık zor:

```cpp
struct Us : Ifade { IfadeP taban; int us; Us(IfadeP t, int n) : taban(std::move(t)), us(n) {} KABUL };
// ve Ziyaretci'ye: virtual void ziyaret(const Us &) = 0;
```

```
$ clang++ -std=c++20 -c z_us.cpp
z_us.cpp:16:52: error: variable type 'Yazdirici' is an abstract class
z_us.cpp:46:17: error: field type 'Kopyalayici' is an abstract class
z_us.cpp:48:41: error: non-const lvalue reference to type 'Ziyaretci' cannot bind to a value of unrelated type 'Turev'
z_us.cpp:76:20: error: variable type 'Degerlendirici' is an abstract class
z_us.cpp:84:45: error: allocating an object of abstract class type 'Degerlendirici'
z_us.cpp:84:77: error: allocating an object of abstract class type 'Degerlendirici'
z_us.cpp:85:11: error: variable type 'Sayac' is an abstract class
7 errors generated.
```

Her ziyaretçi güncellenmek zorunda. Ama bunun iyi bir yanı var: `ziyaret`'ler **saf sanal** olduğu için derleyici unutulan hiçbir ziyaretçiyi geçirmiyor. Ders 12.11'deki C `switch`'inde yeni bir `case`'i unutmak sessizce `default`'a düşerdi (`-Wswitch` uyarısı yardımcı olur ama yalnızca `default` yoksa). Visitor, "bütün işlemler bütün düğümleri ele alıyor mu?" sorusunu derleme zamanında cevaplıyor.

Bu yüzden Visitor, düğüm tiplerinin **kararlı**, işlemlerin **değişken** olduğu yerlerde doğru seçim: derleyicilerin AST'leri ve IR'ları, belge biçimleri (HTML/Markdown ağaçları), dosya sistemi gezginleri.

---

## 5. Gerçek derleyicilerde

Saf haliyle Visitor biraz hantal, ve büyük projeler iki iyileştirme yapıyor:

- **Varsayılan davranış.** Ziyaretçi temelinde saf sanal yerine, "alt düğümleri gez, başka bir şey yapma" diyen varsayılan gövdeler. Bir ziyaretçi yalnızca **ilgilendiği** düğümleri ezer: "bütün çağrıları bul" isteyen biri yalnızca `ziyaret(const Cagri &)` yazar. Bedeli, yeni bir düğüm eklendiğinde derleyicinin artık uyarmaması.
- **Sanal çağrı yerine şablon.** Clang'ın `RecursiveASTVisitor<Derived>`'ı ve LLVM'in `InstVisitor<Derived>`'ı, ziyaretçiyi **CRTP** (Ders 13.20) ile, yani türetilmiş sınıfı bir şablon parametresi olarak alarak yazıyor. Birinci dağıtım düğümün etiketine bakan bir `switch` (Ders 13.13'teki `Tur` alanı), ikinci dağıtım şablon sayesinde **derleme anında**: hiçbir sanal çağrı yok ve küçük `ziyaret` fonksiyonları satır içine alınabiliyor. `InstVisitor`, LLVM IR'ındaki yaklaşık 60 komut türünün her biri için bir `visitXxx` sunuyor ve hepsinin varsayılanı, komutun sınıf hiyerarşisinde bir üstteki `visit`'e düşmek (`visitAdd` → `visitBinaryOperator` → `visitInstruction`).

Ders 13.30'da Faz 12'nin CAS'ını C++'a taşırken bu dersteki yapıyı kullanacağız, ve Ders 13.26'da aynı ağacı `std::variant` ve `std::visit` ile, kalıtım olmadan yazacağız.

---

## Alıştırmalar

**1** – Bir `Cos` düğümü ekle. Hangi dosyalar değişiyor, hangi ziyaretçiler derlenmeyi reddediyor? `Turev`'deki $\sin(u + \pi/2)$ hilesini gerçek kuralla değiştir ($\cos' u = -\sin u \cdot u'$; tekli eksi yoksa $-1 \cdot$ ile).

**2** – Bir `Sadelestirici` ziyaretçi yaz: `0 * A → 0`, `1 * A → A`, `A + 0 → A`, iki sayının toplamı ve çarpımı → sayı (Ders 12.12'nin kurallarından bir altküme). `df`'yi sadeleştirip yazdır. Sonuç `(sin(x*y) + x*sin((x*y + 1.5708))*y) + 3` gibi bir şey olmalı. Sadeleştirici **yeni** bir ağaç mı döndürmeli, var olanı yerinde mi değiştirmeli? Ziyaretçi arayüzü `const` düğümler aldığı için hangisi mümkün?

**3** – Ziyaretçi temeline "alt düğümleri gez" varsayılanlarını ekleyen bir `GezenZiyaretci` sınıfı yaz. `Sayac`'ı ondan türeterek yeniden yaz: kaç satır kaldı? Bir `DegiskenToplayici` (ifadedeki bütün değişken adlarının kümesi) yalnızca bir fonksiyon ezerek yazılabiliyor mu?

**4** – Visitor yerine Ders 13.13'teki `isa<>`/`dyn_cast<>` ile bir `yaz` fonksiyonu yaz: `if (auto s = dyn_cast<Sayi>(e)) ... else if ...`. Yeni bir düğüm eklendiğinde ne olur? Hangisi daha hızlı (iki sanal çağrı mı, bir etiket karşılaştırma zinciri mi)?

**5** – Bir ziyaretçinin bir düğümü **değiştirmesi** gerekseydi (örneğin bütün `Sayi`'ları iki katına çıkarmak), `const` olmayan bir `Ziyaretci` arayüzü ve `kabul(Ziyaretci &)` (const olmayan) gerekirdi. İki arayüzü birden sunmanın maliyeti ne? Clang bu soruna nasıl yaklaşıyor? (İpucu: `ConstStmtVisitor` ve `StmtVisitor`.)

<details>
<summary>Cevaplar</summary>

**1** – `ast.hpp` değişiyor (ön bildirim, `Ziyaretci`'ye yeni bir saf sanal, `Cos` sınıfı) ve ziyaretçilerin hepsi `ziyaret(const Cos &)` yazana kadar derlenmiyor. Türev: `sonuc = carp(carp(sayi(-1), sin_(k.kopya(*n.arg))), std::move(du));`, ve Sin'in kuralı `carp(cos_(k.kopya(*n.arg)), std::move(du))`.

**2** – Ziyaretçi `const` düğümler alıyor, yani yerinde değiştiremez: yeni bir ağaç döndürmeli (Kopyalayici gibi, ama her düğümde kuralları uygulayarak). Önce çocukları sadeleştir, sonra düğümü: `Carp` için iki çocuk da `Sayi` ise yeni bir `Sayi`, biri 0 ise `sayi(0)`, biri 1 ise diğeri. Kuralları uygulamak için çocuğun türünü bilmek gerekiyor: burada `dynamic_cast` ya da Ders 13.13'teki etiket sistemi, Visitor'la birlikte kullanılıyor. Derleyicilerde bu kalıp yaygın: dış yapı Visitor, yerel desen eşleme `isa<>`.

**3** – `GezenZiyaretci`'de `ziyaret(const Topla &n) override { n.sol->kabul(*this); n.sag->kabul(*this); }` ve yapraklar için boş gövdeler. `Sayac` her düğümde sayıp sonra `GezenZiyaretci::ziyaret(n)` çağırarak gezinmeyi temele bırakır. `DegiskenToplayici` yalnızca `ziyaret(const Degisken &n) override { adlar.insert(n.ad); }` ezer. Bedeli: yeni bir düğüm tipi eklenince `GezenZiyaretci` varsayılan bir gövde alır ve diğer ziyaretçiler sessizce derlenir: unutulan işlemler artık hata değil.

**4** – `dyn_cast` zinciri: yeni düğüm eklenince en sondaki `else` dalına düşer (genelde bir `assert` ya da `unreachable`), derleme hatası yok. Hız: zincirin kaçıncı halkasında eşleştiğine bağlı; düğümlerin çoğu ilk birkaç türdense hızlı, değilse yavaş. Etiket üzerinde bir `switch` en hızlısı (tek dolaylı atlama, satır içine alınabilen gövdeler) ve LLVM'in `InstVisitor`'ının içi tam olarak bu.

**5** – Her düğümde iki `kabul` (const ve const olmayan) ve iki ziyaretçi temeli: kodun iki katı, ya da onu üreten bir şablon. Clang, `StmtVisitorBase<Ptr, ImplClass, RetTy>` adında tek bir şablon yazıyor ve `Ptr` parametresiyle (`std::add_pointer` ya da `make_const_ptr`) const ve const olmayan sürümleri bundan üretiyor: `StmtVisitor` ve `ConstStmtVisitor`. Aynı şablon, dönüş tipini (`RetTy`) de parametre yaparak "sonucu üyede taşı" sorununu çözüyor.

</details>

---

## Kaynaklar

- Gamma, Helm, Johnson, Vlissides, *Design Patterns*, "Visitor" (s. 331), ve "Interpreter" (s. 243).
- Andrew W. Appel, *Modern Compiler Implementation in Java* (2. baskı), Bölüm 4.3 ("Visitors"): AST'ler üzerinde Visitor ve ifade problemi.
- Philip Wadler, "The Expression Problem" (1998) ve Mads Torgersen, "The Expression Problem Revisited", ECOOP 2004.
- Clang, `clang/include/clang/AST/RecursiveASTVisitor.h` ve `StmtVisitor.h`; LLVM, `llvm/include/llvm/IR/InstVisitor.h`.
- Andrei Alexandrescu, *Modern C++ Design*, Bölüm 10 ("Visitor": döngüsel olmayan ziyaretçi ve şablonlu çeşitleri).

**Sıradaki ders:** Tasarım kalıpları 3. Composite, Observer, Strategy ve Iterator: ağaçları tek nesne gibi kullanmak, değişiklikleri haber vermek, algoritmaları değiştirilebilir yapmak ve bir koleksiyonu içini bilmeden gezmek.
