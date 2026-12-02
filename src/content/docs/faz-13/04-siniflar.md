---
title: "13.4 Sınıflar"
description: "class anahtar sözcüğü ile Ders 13.1'deki iki tasarımı birleştirmek: struct boyutu herkese görünür ama alanlar private; class ile struct arasındaki tek fark (varsayılan erişim); üye fonksiyonun sınıf içinde ve dışında tanımı; const üye fonksiyon ve this'in tipi; static veri üyesi ve static üye fonksiyon; derleyicinin private ve const ihlallerini yakalaması; üye fonksiyonun gizli ilk parametre olarak this aldığı: C sürümüyle bayt bayt aynı arm64 kodu, x86-64'te rdi; *this döndürerek zincirleme; üye fonksiyonların nesnenin boyutuna eklemediği."
---

Ders 13.1'in sonunda iki tasarım arasında kalmıştık. Opak struct kapsüllemeyi derleyiciye yaptırıyor ama nesneyi heap'e zorluyor. Görünür struct nesneyi yığına koyabiliyor ama kapsülleme bir sözleşmeden ibaret (`_` öneki). C++'ın **sınıfı** (class) ikisini birleştiriyor: struct'ın düzeni ve boyutu her dosyaya görünür, ama alanlarına yalnızca sınıfın kendi fonksiyonları dokunabilir.

---

## 1. Zaman, bu kez sınıf olarak

```cpp
// zaman.hpp: Ders 13.1'deki Zaman, bu kez sinif olarak
#pragma once
#include <cstdio>

class Zaman {
public:
    bool ayarla(int sa, int dk, int sn);        // false = gecersiz, nesne degismez
    void ekle(long sn);
    long saniye() const { return toplam_sn; }   // sinif icinde tanimli: inline
    void yaz(char t[9]) const;
    static int kac_tane() { return sayac; }     // this yok: sinif duzeyinde

private:
    long toplam_sn = 0;                         // degismez: 0 <= toplam_sn < 86400
    static int sayac;
};
```

```cpp
#include "zaman.hpp"

int Zaman::sayac = 0;                           // static uyenin tek tanimi

bool Zaman::ayarla(int sa, int dk, int sn) {
    if (sa < 0 || sa > 23 || dk < 0 || dk > 59 || sn < 0 || sn > 59) return false;
    toplam_sn = sa * 3600L + dk * 60L + sn;     // this->toplam_sn
    ++sayac;
    return true;
}
void Zaman::ekle(long sn) {
    toplam_sn = ((toplam_sn + sn) % 86400 + 86400) % 86400;
}
void Zaman::yaz(char t[9]) const {
    std::snprintf(t, 9, "%02ld:%02ld:%02ld", toplam_sn / 3600, toplam_sn / 60 % 60, toplam_sn % 60);
}
```

```cpp
#include <cstdio>
#include "zaman.hpp"
int main() {
    Zaman a, b;
    char t[9];
    a.ayarla(23, 59, 30); a.ekle(45);  a.yaz(t); std::printf("a = %s\n", t);
    b.ayarla(0, 0, 10);   b.ekle(-20); b.yaz(t); std::printf("b = %s\n", t);
    std::printf("gecersiz: %d, kac_tane = %d, sizeof(Zaman) = %zu\n",
                a.ayarla(25, 0, 0), Zaman::kac_tane(), sizeof(Zaman));
    const Zaman &c = a;
    std::printf("c.saniye() = %ld\n", c.saniye());
}
```

```
$ clang++ -std=c++20 -Wall -O2 zaman.cpp demo.cpp -o demo && ./demo
a = 00:00:15
b = 23:59:50
gecersiz: 0, kac_tane = 2, sizeof(Zaman) = 8
c.saniye() = 15
```

Ders 13.1'deki C sürümüyle aynı çıktı ve aynı `sizeof`. Satır satır ne değişti:

- **`public:` ve `private:`** birer **erişim belirteci** (access specifier). Ardından gelen her üyenin kimin tarafından kullanılabileceğini söylüyor. `public` herkes, `private` yalnızca sınıfın kendi üye fonksiyonları. Üçüncüsü `protected`, kalıtımla birlikte Ders 13.9'da.
- **Üye fonksiyonlar** sınıfın içinde bildiriliyor. Tanım ya sınıfın içinde (`saniye`), ya dışında `Zaman::ekle` diye nitelenerek yapılıyor. `Zaman::` bir isim alanı gibi çalışıyor (Ders 13.3).
- **Üyelere çıplak adla erişim.** `ekle`'nin içinde `toplam_sn` yazıyoruz, `z->toplam_sn` değil. Derleyici bunu `this->toplam_sn` olarak okuyor. `this`'in nereden geldiğine bölüm 3'te bakacağız.
- **Varsayılan üye başlatıcısı.** `long toplam_sn = 0;` Her `Zaman` nesnesi bu değerle doğuyor. C'deki başlatılmamış `Zaman c;` sorunu küçülüyor (kurucularla tamamen kapanacak, Ders 13.5).
- **Çağrı sözdizimi.** `zaman_ekle(&a, 45)` yerine `a.ekle(45)`. Bir pointer üzerinden `p->ekle(45)`.

### `class` ve `struct`

C++'ta `struct` da üye fonksiyon, erişim belirteci ve her şeyi alabiliyor. İkisi arasındaki **tek** fark varsayılan erişim: `class`'ta ilk belirteçten önceki üyeler `private`, `struct`'ta `public`. Yaygın gelenek: değişmezi olan, alanları gizli tipler için `class`, değişmezi olmayan "veri torbaları" için (`struct Nokta { double x, y; }`) `struct`.

---

## 2. Derleyici neyi yakalıyor

```cpp
#include "zaman.hpp"
void f(Zaman &z, const Zaman &k) {
    z.toplam_sn = -5;
    k.ekle(10);
}
```

```
$ clang++ -std=c++20 -c hile.cpp
hile.cpp:3:7: error: 'toplam_sn' is a private member of 'Zaman'
hile.cpp:4:5: error: 'this' argument to member function 'ekle' has type 'const Zaman', but function is not marked const
2 errors generated.
```

İlk hata kapsülleme: Ders 13.1'deki opak tipin koruması, ama artık `sizeof(Zaman)` herkesin bildiği 8 bayt ve `Zaman a;` yığında. İkinci hata `const` doğruluğu: `k` bir `const Zaman &`, ve `ekle` nesneyi değiştiren bir fonksiyon.

Parametre listesinden sonra gelen **`const`** (`long saniye() const`), "bu fonksiyon nesneyi değiştirmez" sözü. C'deki `size_t dizgi_uzunluk(const Dizgi *d)` imzasının karşılığı. Bir `const` nesne üzerinde yalnızca `const` üye fonksiyonlar çağrılabiliyor. Bozulmuş adda da görünüyor: `Zaman::yaz` için sembol `_ZNK5Zaman3yazEPc`, buradaki `K` const'u kodluyor (aşağıdaki `nm` çıktısına bak).

Erişim denetimi **yalnızca derleme zamanında**. Çalışan programda `private` diye bir şey yok: aynı bellek, aynı komutlar. Bir pointer dönüşümüyle (`*(long *)&z = -5`) korumayı aşmak mümkün. `private` kazara hataya karşı bir koruma, kötü niyete karşı değil.

---

## 3. `this`: gizli ilk parametre

Ders 13.1'de her fonksiyonun ilk parametresi nesnenin kendisiydi. C++'ta o parametre hâlâ orada, yalnızca yazılmıyor. Ders 13.1'deki C fonksiyonu ile buradaki üye fonksiyonun derlenmiş halini karşılaştıralım:

```
$ clang++ -std=c++20 -O2 -S zaman.cpp -o -
__ZN5Zaman4ekleEl:
	ldr	x8, [x0]                ; x8 = this->toplam_sn
	add	x8, x8, x1              ; + sn
	mov	x9, #10583
	movk	x9, #52817, lsl #16
	movk	x9, #51360, lsl #32
	movk	x9, #6213, lsl #48     ; 86400'e bölmek için sihirli sayı (Ders 5.14)
	smulh	x9, x8, x9
	asr	x10, x9, #13
	add	x9, x10, x9, lsr #63
	mov	w10, #20864
	movk	w10, #1, lsl #16       ; w10 = 86400
	msub	x8, x9, x10, x8         ; x8 = x8 - (x8 / 86400) * 86400
	add	x9, x8, x10
	cmp	x8, #0
	csel	x8, x9, x8, mi          ; negatifse 86400 ekle
	str	x8, [x0]                ; this->toplam_sn = x8
	ret

$ diff <(C surumu: zaman_ekle) <(C++ surumu: Zaman::ekle) && echo AYNI
AYNI
```

`this` **`x0`'da**, yani ilk argüman yazmacında geliyor ve `sn` ikinci argüman olarak `x1`'de. Ders 13.1'deki `zaman_ekle(Zaman *z, long sn)`'in koduyla tek bir komut bile farklı değil. Üye fonksiyon, ilk parametresi `Zaman *const this` (const üye fonksiyonda `const Zaman *const this`) olan sıradan bir fonksiyon.

x86-64'te de aynı: `this` ilk argüman yazmacı `rdi`'de.

```cpp
struct Hesap {
    long bakiye;
    int  no;
    void yatir(long m);
};
void Hesap::yatir(long m) { bakiye += m; }

struct HesapC { long bakiye; int no; };
void hesap_yatir(HesapC *self, long m) { self->bakiye += m; }

void kullan(Hesap &h) { h.yatir(100); }
```

```
$ clang++ -std=c++20 -O2 --target=x86_64-linux-gnu -fno-inline -S uye.cpp -o -
_ZN5Hesap5yatirEl:
	addq	%rsi, (%rdi)            # this->bakiye += m
	retq
_Z11hesap_yatirP6HesapCl:
	addq	%rsi, (%rdi)            # self->bakiye += m
	retq
_Z6kullanR5Hesap:
	movl	$100, %esi              # m = 100; rdi zaten &h
	jmp	_ZN5Hesap5yatirEl
```

`h.yatir(100)` çağrısında `h`'nin adresi `rdi`'ye (zaten oradaydı, `h` bir referans), `100` da `rsi`'ye konuyor. Microsoft'un 32 bit x86 ABI'si `this`'i ayrı bir yazmaçta (`ecx`, "thiscall") geçiriyordu; 64 bit ABI'lerin hepsinde `this` sıradan bir ilk argüman.

Sembol tablosu sınıfın bütün parçalarını gösteriyor:

```
$ nm zaman.o | c++filt
__ZN5Zaman4ekleEl        Zaman::ekle(long)
__ZN5Zaman5sayacE        Zaman::sayac
__ZN5Zaman6ayarlaEiii    Zaman::ayarla(int, int, int)
__ZNK5Zaman3yazEPc       Zaman::yaz(char*) const
```

`saniye` ve `kac_tane` yok: sınıfın içinde tanımlanan fonksiyonlar kendiliğinden **`inline`**, çağrıldıkları yere gömülüyorlar ve ayrı bir sembol gerekmiyor (Ders 13.28'de bunun tek tanım kuralıyla ilişkisi).

### `this`'i görmek

`this` bir anahtar sözcük ve fonksiyon içinde açıkça kullanılabiliyor:

```cpp
#include <cstdio>
struct Sayac {
    int n = 0;
    Sayac &arttir() { ++n; return *this; }             // zincirleme icin kendini dondur
    void kim() const { std::printf("this = %p, &n = %p\n", (const void *)this, (const void *)&n); }
};
int main() {
    Sayac s[2];
    s[0].kim(); s[1].kim();
    s[0].arttir().arttir().arttir();
    std::printf("s[0].n = %d, sizeof(Sayac) = %zu\n", s[0].n, sizeof(Sayac));
}
```

```
$ clang++ -std=c++20 -O2 bu.cpp -o bu && ./bu
this = 0x16fa2a080, &n = 0x16fa2a080
this = 0x16fa2a084, &n = 0x16fa2a084
s[0].n = 3, sizeof(Sayac) = 4
```

- `s[0]` için `this` dizinin başı, `s[1]` için 4 bayt ötesi: üye fonksiyon her çağrıda **hangi nesne için** çağrıldığını bu adresle öğreniyor.
- `return *this` nesnenin kendisine bir referans döndürüyor ve `s.arttir().arttir()` gibi **zincirleme** çağrıları mümkün kılıyor. `std::cout << a << b` aynı fikre dayanıyor (Ders 13.8).
- `sizeof(Sayac) = 4`: yalnızca `n`. Üye fonksiyonlar nesnenin içinde **yer kaplamıyor**: kodları bir kez, metin bölümünde (Ders 4.21) duruyor ve bütün nesneler paylaşıyor. Nesnenin boyutunu yalnızca veri üyeleri belirliyor. (Bu kural Ders 13.10'da `virtual` ile değişecek: gizli bir vptr eklenecek.)

---

## 4. `static` üyeler

`static int sayac;` bir **static veri üyesi**: her nesnede bir kopyası yok, bütün `Zaman`'lar için tek bir tane var. `sizeof(Zaman)`'a dahil değil. Ders 13.1'deki dosya düzeyinde `static int canli`'nin karşılığı, ama artık `private` erişimle korunuyor ve adı `Zaman::sayac`.

Sınıf tanımı ona yalnızca bir **bildirim** veriyor. Bellekte yer ayıran **tanım**, tam olarak bir `.cpp` dosyasında yazılmalı: `int Zaman::sayac = 0;`. Unutulursa bağlayıcı "undefined symbol" diyor. (C++17'den beri `static inline int sayac = 0;` yazıp tanımı sınıfın içinde yapmak da mümkün.)

`static int kac_tane()` bir **static üye fonksiyon**: `this` parametresi yok, bu yüzden normal (static olmayan) üyelere erişemiyor ve bir nesne olmadan `Zaman::kac_tane()` diye çağrılıyor. Makine düzeyinde sıradan bir C fonksiyonu, yalnızca adı sınıfın içinde ve `private` üyelere erişimi var.

---

## Alıştırmalar

**1** – Ders 13.1'deki `Dizgi`'yi bir sınıfa çevir: `ekle`, `ekle_kar`, `uzunluk`, `cstr`. Kurucu ve yıkıcıyı henüz yazma; şimdilik `baslat()` ve `bitir()` üye fonksiyonları kullan. `sizeof(Dizgi)` ne çıkıyor? Opak C sürümünün `sizeof`'u kullanıcıya hiç görünmüyordu; C++ sürümünde uygulama değişirse kimler yeniden derlenmek zorunda?

**2** – `this`'in tipi nedir? `Zaman::ekle` içinde `this = nullptr;` yazmayı dene. `Zaman::yaz` (const) içinde `this->toplam_sn = 0;`? Hata mesajları `this`'in tipi hakkında ne söylüyor?

**3** – Bir `Zaman *p = nullptr;` üzerinden `p->saniye()` çağır. Program ne yapar? `-fsanitize=undefined` ile derleyince ne olur? Neden bu "çalışabilir" ama yine de tanımsız davranış?

**4** – İki farklı sınıfın aynı adlı üye fonksiyonu (`A::f()` ve `B::f()`) için bozulmuş adları tahmin et. Bir sınıfın içinde `void f()` ve `void f() const` birlikte olabilir mi? Hangisinin seçileceğine ne karar verir?

**5** – `private` erişimi bir `friend` bildirimiyle başka bir fonksiyona açılabiliyor. `Zaman`'a `friend bool esit(const Zaman &, const Zaman &);` ekle ve bu fonksiyonu sınıfın dışında `toplam_sn`'e doğrudan erişerek yaz. Bu, kapsüllemeyi bozar mı?

<details>
<summary>Cevaplar</summary>

**1** – `sizeof(Dizgi)` = 24 (`char *`, iki `size_t`). Struct'ın düzeni başlık dosyasında olduğu için, bir alan eklemek ya da sırasını değiştirmek o başlığı içeren **her** dosyanın yeniden derlenmesini gerektiriyor: `sizeof` ve alan konumları onların koduna gömülü. C++'ta bu sorunu çözmek için opak C tasarımına geri dönülüyor: sınıf yalnızca bir `Uygulama *` pointer'ı tutuyor ("pimpl" kalıbı).

**2** – Static olmayan bir üye fonksiyonda `this`'in tipi `Zaman *`, const üye fonksiyonda `const Zaman *`. `this` bir **prvalue** (geçici değer), değişken değil: `this = nullptr` "expression is not assignable" hatası verir. Const fonksiyondaki atama "cannot assign to non-static data member within const member function" hatası verir.

**3** – `saniye()` satır içine alınmış `ldr x0, [x0]` demek: adres 0'dan okumaya çalışır ve program `SIGSEGV` ile ölür. Üye veriye dokunmayan bir fonksiyon (örneğin yalnızca `printf("merhaba")` yapan) "çalışır" gibi görünebilir, çünkü `this` hiç kullanılmaz. Ama standart, boş pointer üzerinden üye fonksiyon çağrısını tanımsız sayıyor ve optimizasyoncu `this != nullptr` olduğunu varsayabilir. UBSan "member call on null pointer of type 'Zaman'" diye yakalıyor.

**4** – `_ZN1A1fEv` ve `_ZN1B1fEv` (`v` = parametre yok). `f()` ve `f() const` birlikte olabilir: farklı semboller (`_ZN1A1fEv` ve `_ZNK1A1fEv`) ve farklı `this` tipleri. Const olmayan bir nesnede const olmayan sürüm, const bir nesnede (ya da `const &` üzerinden) const sürüm seçiliyor. Standart kütüphanede `operator[]`'in iki sürümü tam olarak böyle.

**5** – `friend`, erişim iznini **sınıfın kendisi** verdiği için kapsüllemeyi bozmuyor: hangi fonksiyonların içeriye dokunabileceği hâlâ tek bir yerde, sınıf tanımında listeli. Değişmezi bozabilecek kodun kümesi büyüyor, ama bilinen ve sınırlı kalıyor. `friend` fonksiyon üye değil: `this`'i yok, iki nesneyi de parametre olarak alıyor. Ders 13.8'deki `operator<<` tipik bir `friend`.

</details>

---

## Kaynaklar

- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 2.3 ve 5.2 (sınıflar, somut tipler).
- Bjarne Stroustrup, *Programming: Principles and Practice Using C++* (3. baskı), Bölüm 8 ("Technicalities: Classes, etc.").
- Stanley B. Lippman, *Inside the C++ Object Model*, Bölüm 4.1 ("Member Function Invocation": üye fonksiyonun sıradan fonksiyona dönüştürülmesi).
- Scott Meyers, *Effective C++* (3. baskı), Madde 3 ("Use const whenever possible") ve Madde 22 ("Declare data members private").
- "System V Application Binary Interface, AMD64 Architecture Processor Supplement" ve "Procedure Call Standard for the Arm 64-bit Architecture" (argüman yazmaçları).

**Sıradaki ders:** Kurucular ve yıkıcılar. Başlatma listesi, varsayılan kurucu, nesnenin ömrü ve kapsamdan çıkınca kendiliğinden çağrılan yıkıcıyla RAII: bir daha `fclose`'u unutmayan dosya sarmalayıcı.
