---
title: "13.10 Sanal fonksiyonlar"
description: "virtual ile Ders 13.2'deki elle yazılmış tablonun derleyiciye geçmesi: override ve final; sizeof(Shape)'in 16'dan 24'e çıkması ve vptr'nin nesnenin 0. baytında olduğu (-fdump-record-layouts); -fdump-vtable-layouts ile Square'in 8 girişlik tablosu, offset_to_top ve RTTI girişleri, iki yıkıcı; vptr'yi çalışan programda elle okuyup nm'deki adreslerle eşlemek; sanal çağrının arm64'te ldr/ldr/br, x86-64'te mov/jmp olarak C sürümüyle aynı çıkması (tek fark uzaklık 8 yerine 16); final ve nitelikli çağrıyla sanallığın kaldırılması; kurucunun vptr'yi temel çağrıldıktan sonra yazdığı ve bu yüzden kurucu içinden sanal çağrının temelinkine gittiği."
---

Ders 13.9'u şu soruyla bitirdik: bir `Shape *` üzerinden çağrılan fonksiyon, **nesnenin gerçek tipine** göre nasıl seçilir? Ders 13.2'de bunu C'de yaptık: her nesnenin başına bir tablo pointer'ı, her tipe bir fonksiyon tablosu, ve her çağrıda tablodan geçen dolaylı bir atlama. C++'ta tek bir anahtar sözcük aynı işi görüyor: `virtual`. Bu derste derleyicinin ürettiğini, Ders 13.2'de elle yazdığımızla **bayt bayt** karşılaştıracağız.

---

## 1. Hiyerarşi, `virtual` ile

```cpp
// sekil.hpp: Ders 13.2'deki hiyerarsi, bu kez virtual ile
#pragma once
#include <cstdio>

class Shape {
public:
    Shape(double x, double y) : x_(x), y_(y) {}
    virtual ~Shape() = default;
    virtual double alan() const { return 0; }
    virtual double cevre() const { return 0; }
    virtual void yaz() const { std::printf("%s @ (%g, %g)", ad(), x_, y_); }
    virtual const char *ad() const { return "Shape"; }
protected:
    double x_, y_;
};

class Circle : public Shape {
public:
    Circle(double x, double y, double r) : Shape(x, y), r_(r) {}
    double alan() const override { return 3.14159265358979 * r_ * r_; }
    double cevre() const override { return 2 * 3.14159265358979 * r_; }
    void yaz() const override { Shape::yaz(); std::printf(" r=%g", r_); }   // "super"
    const char *ad() const override { return "Circle"; }
private:
    double r_;
};

class Rect : public Shape {
public:
    Rect(double x, double y, double w, double h) : Shape(x, y), w_(w), h_(h) {}
    double alan() const override { return w_ * h_; }
    double cevre() const override { return 2 * (w_ + h_); }
    void yaz() const override { Shape::yaz(); std::printf(" %gx%g", w_, h_); }
    const char *ad() const override { return "Rect"; }
protected:
    double w_, h_;
};

class Square final : public Rect {                 // final: bundan turetilemez
public:
    Square(double x, double y, double a) : Rect(x, y, a, a) {}
    void yaz() const override { Shape::yaz(); std::printf(" a=%g", w_); }
    const char *ad() const override { return "Square"; }
};
```

```cpp
#include <memory>
#include <vector>
#include "sekil.hpp"

static double toplam_alan(const std::vector<std::unique_ptr<Shape>> &v) {
    double t = 0;
    for (const auto &s : v) t += s->alan();               // dinamik tipe gore
    return t;
}

int main() {
    std::vector<std::unique_ptr<Shape>> v;
    v.push_back(std::make_unique<Circle>(0, 0, 1));
    v.push_back(std::make_unique<Rect>(2, 0, 3, 4));
    v.push_back(std::make_unique<Square>(-1, 5, 2));
    for (const auto &s : v) { s->yaz(); std::printf("  alan=%.4f cevre=%.4f\n", s->alan(), s->cevre()); }
    std::printf("toplam alan = %.4f\n", toplam_alan(v));
    std::printf("sizeof: Shape %zu, Circle %zu, Rect %zu, Square %zu\n",
                sizeof(Shape), sizeof(Circle), sizeof(Rect), sizeof(Square));

    // vptr'yi elle oku: nesnenin ilk 8 bayti
    for (const auto &s : v) {
        void *const *vptr = *reinterpret_cast<void *const *const *>(s.get());
        std::printf("%-6s nesne %p  vptr %p  vptr[2](alan) %p\n", s->ad(), (void *)s.get(), (void *)vptr, vptr[2]);
    }
}
```

```
$ clang++ -std=c++20 -Wall -O2 demo.cpp -o demo && ./demo
Circle @ (0, 0) r=1  alan=3.1416 cevre=6.2832
Rect @ (2, 0) 3x4  alan=12.0000 cevre=14.0000
Square @ (-1, 5) a=2  alan=4.0000 cevre=8.0000
toplam alan = 19.1416
sizeof: Shape 24, Circle 32, Rect 40, Square 40
Circle nesne 0x104d1de20  vptr 0x104510010  vptr[2](alan) 0x10450c9d4
Rect   nesne 0x104d1de50  vptr 0x104510078  vptr[2](alan) 0x10450ca8c
Square nesne 0x104d1de90  vptr 0x1045100d0  vptr[2](alan) 0x10450ca8c
```

İlk dört satır, Ders 13.2'deki C programının çıktısıyla harfi harfine aynı. `toplam_alan` artık doğru fonksiyonu çağırıyor: Ders 13.9'da `s->yaz()` hep Shape'inkini çağırıyordu, şimdi nesnenin **dinamik tipine** göre seçiliyor.

Yeni anahtar sözcükler:

- **`virtual`**: "bu fonksiyon, nesnenin gerçek tipine göre seçilsin". Temelde bir kez yazmak yeterli: türetilmiş sınıflarda aynı imzalı fonksiyon da kendiliğinden sanal.
- **`override`**: "bu fonksiyon temeldeki bir sanal fonksiyonu eziyor". Zorunlu değil, ama bir yazım hatası (`alan() const` yerine `alan()`, `const`'u unutmak) sessizce **yeni** bir fonksiyon tanımlayıp hiçbir şeyi ezmemek demek. `override` ile derleyici bunu hata olarak yakalıyor (Alıştırma 1).
- **`final`**: sınıfta "bundan türetilemez", fonksiyonda "bundan sonra ezilemez". Bölüm 4'te bir optimizasyon kapısı açtığını göreceğiz.
- **`virtual ~Shape()`**: sanal yıkıcı. `std::unique_ptr<Shape>`, nesneyi bir `Shape *` üzerinden siliyor, ve doğru yıkıcının çağrılması için bu şart. Nedenini Ders 13.11'de bir sızıntıyla göreceğiz.

---

## 2. vptr: nesnenin başındaki 8 bayt

`sizeof(Shape)` Ders 13.9'da 16'ydı, şimdi **24**. Ders 13.2'deki C sürümüyle aynı. Ekstra 8 bayt:

```
$ clang++ -std=c++20 -Xclang -fdump-record-layouts -fsyntax-only demo.cpp
         0 | class Circle
         0 |   class Shape (primary base)
         0 |     (Shape vtable pointer)
         8 |     double x_
        16 |     double y_
        24 |   double r_
           | [sizeof=32, dsize=32, align=8,
           |  nvsize=32, nvalign=8]
```

**vtable pointer** (vptr), nesnenin 0. baytında: Ders 13.2'deki `const ShapeVtable *vt` alanının tam yeri. C'de kendimiz bildirmiştik, burada derleyici gizlice ekliyor. Sınıfın en az bir sanal fonksiyonu varsa her nesne bir vptr taşıyor, yoksa taşımıyor (Ders 13.9'daki 16 bayt).

---

## 3. vtable: tipin tablosu

Clang tabloları da yazdırabiliyor:

```
$ clang++ -std=c++20 -Xclang -fdump-vtable-layouts -c demo.cpp -o /dev/null
Vtable for 'Square' (8 entries).
   0 | offset_to_top (0)
   1 | Square RTTI
       -- (Rect, 0) vtable address --
       -- (Shape, 0) vtable address --
       -- (Square, 0) vtable address --
   2 | Square::~Square() [complete]
   3 | Square::~Square() [deleting]
   4 | double Rect::alan() const
   5 | double Rect::cevre() const
   6 | void Square::yaz() const
   7 | const char *Square::ad() const
```

Ders 13.2'deki `SQUARE_VT` ile karşılaştıralım:

| C (`SQUARE_VT`) | C++ (Square vtable) |
| --- | --- |
| `"Square"` (ad alanı) | 1: Square RTTI (`typeinfo for Square`) |
| `r_sil` | 2–3: iki yıkıcı |
| `r_alan` (Rect'ten miras) | 4: `Rect::alan` (miras) |
| `r_cevre` (Rect'ten miras) | 5: `Rect::cevre` (miras) |
| `sq_yaz` (ezilmiş) | 6: `Square::yaz` (ezilmiş) |
| | 7: `Square::ad` |
| | 0: `offset_to_top` |

Aynı yapı. Farklar:

- **vptr tablonun başını değil, 2. girişi gösteriyor.** "vtable address" satırları, nesnelerin vptr'sinin tam olarak 2. girişe işaret ettiğini söylüyor. Böylece `vptr[0]` ilk sanal fonksiyon, `vptr[-1]` RTTI, `vptr[-2]` `offset_to_top`. Negatif girişler, `dynamic_cast` (Ders 13.13) ve çoklu kalıtım (Ders 13.12) için.
- **İki yıkıcı.** `[complete]` (`D1`) nesneyi yıkıyor ama belleği bırakmıyor (yığındaki nesne için). `[deleting]` (`D0`) yıkıp `operator delete` çağırıyor (`delete p` için). Ders 13.2'deki `c_sil`'in `free(s)` yapması, ikincisinin karşılığıydı.
- **Miras, aynı adres.** Square'in 4. ve 5. girişleri Rect'in fonksiyonları: kare için ayrı alan kodu yok.

### Çalışan programda vptr

Yukarıdaki programın son üç satırı, her nesnenin ilk 8 baytını okuyup vptr'yi ve tablonun `alan` girişini (`vptr[2]`: iki yıkıcıdan sonra) yazdırıyor. Bunları programın sembol tablosuyla eşleyelim:

```
$ nm -C demo | grep -E "vtable for|Circle::alan|Rect::alan" | sort
00000001000009d4 t Circle::alan() const
0000000100000a8c t Rect::alan() const
0000000100004000 s vtable for Circle
0000000100004068 s vtable for Rect
00000001000040c0 s vtable for Square
```

`nm`'in adresleri dosyadaki adresler; çalışan programda macOS her şeyi rastgele bir miktar kaydırıyor (ASLR, Ders 10.16). Kaydırma: `0x104510010 - 0x100004010 = 0x450c000`. Bunu çıkarınca:

- Circle'ın vptr'si `0x100004010` = `vtable for Circle` **+ 16**. Rect'inki `0x100004078` = `0x100004068 + 16`. Square'inki `0x1000040d0` = `0x1000040c0 + 16`. vptr, her zaman tablonun başından iki giriş (16 bayt) sonrası.
- Circle'ın `vptr[2]`'si `0x1000009d4` = `Circle::alan`. Rect'in ve Square'in `vptr[2]`'si **aynı adres**, `0x100000a8c` = `Rect::alan`. Ders 13.2'deki `s[1]->vt->alan == s[2]->vt->alan: 1` satırının C++ hali.

Tablolar `s` bölümünde, yani salt okunur veride. Tip başına bir tane, program açılırken hazır. Ders 13.2'deki `static const ShapeVtable` gibi.

---

## 4. Sanal çağrı, komut komut

```cpp
#include "sekil.hpp"
double bir_alan(const Shape *s) { return s->alan(); }
double kare_alan(const Square *q) { return q->alan(); }   // final: sanalligi kaldirilabilir
double nitelikli(const Shape *s) { return s->Shape::alan(); }
```

```
$ clang++ -std=c++20 -O2 -S cagri.cpp -o -
__Z8bir_alanPK5Shape:
	ldr	x8, [x0]            ; x8 = s->vptr
	ldr	x1, [x8, #16]       ; x1 = vptr[2] (alan)
	br	x1
__Z9kare_alanPK6Square:
	ldp	d0, d1, [x0, #24]   ; w_ ve h_
	fmul	d0, d0, d1
	ret
__Z9nitelikliPK5Shape:
	movi.2d	v0, #0000000000000000
	ret
```

Ders 13.2'deki C sürümü:

```
_bir_alan:                              ; C, Ders 13.2
	ldr	x8, [x0]
	ldr	x1, [x8, #8]
	br	x1
```

Tek fark uzaklık: C tablomuzda `alan`'dan önce bir `ad` pointer'ı vardı (8 bayt), C++'ta iki yıkıcı (16 bayt). x86-64'te de aynı tablo:

```
$ clang++ -std=c++20 -O2 --target=x86_64-linux-gnu -S x86.cpp -o -
_Z8bir_alanPK5Shape:
	movq	(%rdi), %rax
	jmpq	*16(%rax)                       # TAILCALL
```

`virtual`, Ders 13.2'de elle yazdığımız mekanizmanın **ta kendisi**, ve maliyeti de aynı: iki bellek okuması, bir dolaylı atlama, satır içine alma yok (Ders 13.2'deki ölçüm).

Diğer iki fonksiyon, derleyicinin sanallığı ne zaman **kaldırabildiğini** gösteriyor (devirtualization):

- **`kare_alan`**: `q` bir `Square *` ve Square `final`. `*q`'nun dinamik tipi Square'den başka bir şey olamaz (ondan türetilemez). Derleyici `Square`'in `alan`'ının `Rect::alan` olduğunu biliyor ve onu **satır içine alıyor**: tek bir çarpma. Tablo yok, çağrı yok.
- **`nitelikli`**: `s->Shape::alan()` "tam olarak Shape'inkini çağır" diyor (Circle'ın `yaz`'ındaki `Shape::yaz()` gibi). Nitelikli çağrı sanal değil: derleyici `return 0`'ı satır içine aldı.

Derleyici ayrıca nesnenin tipini kendisi görebildiğinde de (`Circle c(...); c.alan();` gibi yerel bir nesne) sanallığı kaldırıyor. Bağlama zamanı optimizasyonu (LTO) ve "bütün program" bilgisiyle bir sınıfın hiç türetilmediğini kanıtlayabildiğinde de.

---

## 5. Kurucudaki sanal çağrı

Bir sanal fonksiyonu kurucunun içinden çağırırsak ne olur?

```cpp
// kurucuda.cpp: kurucu ve yikici icinden sanal cagri
#include <cstdio>
struct Temel {
    Temel()          { std::printf("Temel() icinde ad() = %s\n", ad()); }
    virtual ~Temel() { std::printf("~Temel() icinde ad() = %s\n", ad()); }
    virtual const char *ad() const { return "Temel"; }
    void goster() const { std::printf("goster(): %s\n", ad()); }
};
struct Turev : Temel {
    Turev()  { std::printf("Turev() icinde ad() = %s\n", ad()); }
    ~Turev() override { std::printf("~Turev() icinde ad() = %s\n", ad()); }
    const char *ad() const override { return "Turev"; }
};
int main() { Turev t; t.goster(); }
```

```
$ clang++ -std=c++20 -O2 kurucuda.cpp -o kd && ./kd
Temel() icinde ad() = Temel
Turev() icinde ad() = Turev
goster(): Turev
~Turev() icinde ad() = Turev
~Temel() icinde ad() = Temel
```

Nesne bir `Turev`, ama `Temel`'in kurucusu ve yıkıcısı içinde `ad()` **Temel**'inkini çağırıyor. Bu bir tasarım kararı: Temel kurulurken Turev'in üyeleri **henüz kurulmamış**. `Turev::ad` bir üyeyi okusaydı (`return isim_.c_str();`), başlatılmamış belleği okurdu. Yıkıcıda da aynı: `~Temel` çalışırken Turev'in üyeleri **çoktan yıkılmış**.

Mekanizma çok basit, ve türetilmiş kurucunun koduna bakınca görünüyor:

```cpp
struct Temel { Temel(); virtual ~Temel(); virtual int f() const; };
struct Turev : Temel { Turev(); int f() const override; };
Turev::Turev() {}
```

```
$ clang++ -std=c++20 -O2 -S vptr_yaz.cpp -o -
__ZN5TurevC2Ev:
	...
	bl	__ZN5TemelC2Ev                      ; once temel: vptr = Temel'in tablosu
	adrp	x8, __ZTV5Turev@GOTPAGE
	ldr	x8, [x8, __ZTV5Turev@GOTPAGEOFF]    ; x8 = &vtable for Turev
	add	x8, x8, #16                         ; + 16: ilk sanal fonksiyon girisi
	str	x8, [x0]                            ; this->vptr = Turev'in tablosu
	...
```

Her kurucu, temel kurucular döndükten **sonra** ve üyeleri kurmadan önce, vptr'yi **kendi** tablosuna ayarlıyor (`_ZTV5Turev`, "vtable for Turev"). Temel kurucusu çalışırken vptr Temel'in tablosunu gösteriyor, ve o sırada yapılan her sanal çağrı Temel'inkine gidiyor. Ders 13.2'deki C kodunda `shape_baslat`'ın `vt`'yi parametre olarak alması, ve `Square`'in `rect_baslat`'a kendi tablosunu vermesi aynı soruna farklı bir çözümdü: orada tablo baştan son haliyle yazılıyordu, ve `rect_baslat` içinden bir sanal çağrı Square'inkine giderdi. C++ bilinçli olarak tersini seçiyor. Yıkıcılar da tersine yürüyor: her yıkıcı, gövdesine girerken vptr'yi kendi tablosuna geri alıyor.

---

## Alıştırmalar

**1** – `Circle`'daki `alan`'ın `const`'unu sil ve `override`'ı bırak. Hata mesajı ne? Şimdi `override`'ı da sil: program derleniyor mu, ve `toplam_alan` ne veriyor?

**2** – `Shape`'e `virtual void tasi(double, double)` ekle ama yalnızca temelde tanımla. Square'in tablosu kaç girişe çıkar? Yeni giriş tabloda nereye eklenir? (Önce tahmin et, `-fdump-vtable-layouts` ile doğrula.) Bu, temel sınıfa sanal fonksiyon eklemenin neden bütün türetilmiş sınıfların yeniden derlenmesini gerektirdiğini nasıl açıklıyor?

**3** – Programda `vptr[2]`'yi okuyup bir fonksiyon pointer'ına çevirerek `alan`'ı **elle** çağır: `using F = double (*)(const Shape *); F f = reinterpret_cast<F>(vptr[2]); f(s.get());`. Çalışıyor mu? Neden bu taşınabilir değil?

**4** – Sanal fonksiyonların varsayılan argümanları: `virtual void f(int n = 1)` temelde, `void f(int n = 2) override` türetilmişte. Bir `Temel *` üzerinden `p->f()` hangi gövdeyi ve hangi `n`'i kullanır? Neden?

**5** – Ders 13.2'deki ölçümü C++ sürümüyle tekrarla (`std::vector<Shape *>` ve `virtual`). Sonra Square'i `final` yapmanın ve döngüde `static_cast<const Square *>` kullanmanın etkisine bak. Ne zaman `final` bir hız kazancı olur, ne zaman olmaz?

<details>
<summary>Cevaplar</summary>

**1** – `override` ile: "non-virtual member function marked 'override' hides virtual member function". `override` olmadan derleniyor, `-Wall` yalnızca bir uyarı veriyor: "'Circle::alan' hides overloaded virtual function [-Woverloaded-virtual]". Circle'daki `double alan()` (const değil) yeni ve **sanal olmayan** bir fonksiyon. Circle'ın tablosundaki giriş Shape'in `alan`'ı kalıyor ve `toplam_alan`, Circle için 0 topluyor: 19.1416 yerine `toplam alan = 16.0000` (12 + 4).

**2** – Bir giriş, Shape'in sanal fonksiyonlarının **sonuna**, bildirim sırasıyla eklenir; türetilmiş sınıfların kendi yeni sanal fonksiyonları (varsa) ondan sonra gelir. Square: 9 giriş. Sırayı değiştirmek, temeli kullanan her derlenmiş kodun `[x8, #16]` gibi uzaklıklarını geçersiz kılar. Bu yüzden bir kütüphanenin ABI'sini korumak için yeni sanal fonksiyonlar en sona eklenir ve bütün kullanıcılar yeniden derlenir.

**3** – Itanium ABI'de çalışır: sanal fonksiyon sıradan bir fonksiyon ve `this`'i ilk argüman olarak alıyor. Taşınabilir değil: tablonun düzeni (iki yıkıcı, girişlerin sırası) ABI'ye bağlı, MSVC'de farklı; üye fonksiyonun çağrı kuralı da her platformda sıradan fonksiyonunkiyle aynı olmak zorunda değil. Standart açısından tanımsız davranış.

**4** – Gövde dinamik tipe göre (türetilmişinki), ama varsayılan argüman **statik tipe** göre (temelinki): `n = 1`. Varsayılan argümanlar çağrı yerinde, derleme zamanında ekleniyor ve derleyici yalnızca `Temel *`'ı görüyor. Kural: sanal fonksiyonlarda varsayılan argümanı ezmede değiştirme (Meyers, Effective C++, Madde 37).

**5** – Ölçüm senin. `final`, yalnızca derleyici statik tipin `final` bir sınıf olduğunu **gördüğünde** işe yarıyor (`const Square *` üzerinden çağrı). Bir `Shape *` dizisinde dinamik tip yine bilinmiyor ve `final`'ın bir etkisi yok.

</details>

---

## Kaynaklar

- Stanley B. Lippman, *Inside the C++ Object Model*, Bölüm 4.2 ("Virtual Member Functions") ve 5.2 (kurucuda vptr ayarı).
- "Itanium C++ ABI", §2.5 ("Virtual Table Layout"): `offset_to_top`, RTTI ve sanal fonksiyon girişleri, §5.1.4 (`D0`, `D1`, `D2`).
- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 5.3–5.5 (somut ve soyut tipler, sanal fonksiyonlar).
- Scott Meyers, *Effective C++* (3. baskı), Madde 9 ("Never call virtual functions during construction or destruction") ve 37.
- Jan Hubička, "Devirtualization in C++" (blog serisi, 2014), ve Clang'ın `-fstrict-vtable-pointers` belgeleri.

**Sıradaki ders:** Soyut sınıflar ve arayüzler. Saf sanal fonksiyon (`= 0`), örneği oluşturulamayan sınıflar, ve sanal yıkıcıyı unutunca bir `Circle`'ın yarısının nasıl silindiği.
