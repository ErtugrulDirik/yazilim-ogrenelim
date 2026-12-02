---
title: "13.3 C'den C++'a"
description: "C++'a C'nin bildiğimiz kısmından geçmek: clang++/g++ ile derleme ve C kodunun C++'ta neden derlenmeyebileceği (void* dönüşümü, yeni anahtar sözcükler, sizeof('a')); referansın assembly'de pointer'la birebir aynı kod olduğu; NULL'ın aşırı yüklemede belirsizlik yaratması ve nullptr; isim alanları ve argümana bağlı arama (ADL); fonksiyon aşırı yükleme ve onu bağlayıcıya taşıyan isim bozma (_Z4karei'yi harf harf okumak, c++filt); C ile C++'ı aynı programda birleştiren extern \"C\" ve unutulduğunda çıkan bağlayıcı hatası."
---

İki derstir C'de nesne kuruyoruz ve her seferinde aynı kalıpları elle yazıyoruz: `dizgi_` öneki, ilk parametrede nesne, kurucu ve yıkıcıyı hatırlamak, tablo pointer'ını doldurmak. C++ bunların hepsini dile taşıyor. Ama önce C++'ın **C'ye en yakın** kısmına bakalım: sınıflardan bağımsız, ama hepsinin üzerine kurulduğu birkaç özellik. Her birinin derleyicide ve bağlayıcıda neye dönüştüğünü göreceğiz.

---

## 1. Derleyici: `clang++` ve `g++`

C++ ayrı bir dil ama C ile aynı derleyici ailesi tarafından derleniyor: `clang` yerine `clang++`, `gcc` yerine `g++`. Fark yalnızca isim değil: `++` sürümü dosyayı C++ olarak okuyor ve C++ standart kütüphanesini (`libc++` ya da `libstdc++`) bağlıyor. Bu fazda `-std=c++20` kullanacağız.

C++ büyük ölçüde C'yi içeriyor, ama **tamamen değil**. Ders 4'ten beri yazdığımız sıradan bir C programı:

```c
#include <stdio.h>
#include <stdlib.h>
int main(void) {
    int *p = malloc(4 * sizeof *p);      /* C: void* -> int* kendiliginden */
    int new = 3, class = 4;              /* C'de sıradan adlar */
    printf("sizeof('a') = %zu\n", sizeof('a'));
    printf("new + class = %d\n", new + class);
    free(p);
    return 0;
}
```

```
$ clang -std=c11 -Wall farklar.c -o fc && ./fc
sizeof('a') = 4
new + class = 7
$ clang++ -std=c++20 -x c++ farklar.c -o fcc
farklar.c:4:10: error: cannot initialize a variable of type 'int *' with an rvalue of type 'void *'
farklar.c:5:9: error: expected unqualified-id
farklar.c:7:38: error: expected a type
3 errors generated.
```

- **`void *` kendiliğinden dönüşmüyor.** C'de `malloc`'un sonucu her pointer tipine sessizce atanabiliyordu (Ders 4.9). C++ bunu tip güvenliğine aykırı buluyor: açık bir dönüşüm gerekiyor (`static_cast<int *>(malloc(...))`, Ders 13.13). C++'ta zaten `malloc` yerine `new` kullanılacak.
- **Yeni anahtar sözcükler.** `new`, `class`, `this`, `delete`, `template`, `namespace`, `private`, `virtual`... C'de bunları değişken adı olarak kullanmış kod C++'ta derlenmiyor.
- **Karakter sabitinin tipi.** C'de `'a'` bir `int` (4 bayt), C++'ta bir `char`:

```cpp
#include <cstdio>
int main() { std::printf("sizeof('a') = %zu\n", sizeof('a')); }
```

```
$ clang++ -std=c++20 sizeofc.cpp -o s && ./s
sizeof('a') = 1
```

Bu küçük fark aşırı yükleme yüzünden önemli: C++'ta `f('a')`, `f(int)` değil `f(char)`'ı çağırmalı. Başlık dosyaları da değişti: C'nin `<stdio.h>`'ı C++'ta `<cstdio>`, içindeki adlar `std::` isim alanında (`std::printf`). Eski adlar da çalışıyor ama C++ kodunda yenileri yazılıyor.

---

## 2. Referans

C'de bir fonksiyonun argümanını değiştirebilmesi için adresini geçiriyorduk (Ders 4.7). C++ bunun için ayrı bir sözdizimi getiriyor: **referans**.

```cpp
void arttir_p(int *p) { *p += 1; }
void arttir_r(int &r) { r += 1; }
int  oku_r(const int &r) { return r; }
```

`int &r`, "bir `int`'in başka adı". Çağıran `arttir_r(x)` yazıyor, `&x` değil, ve fonksiyonun içinde `r` doğrudan `x` gibi kullanılıyor. Peki makine düzeyinde ne?

```
$ clang++ -std=c++20 -O2 -S ref.cpp -o -
__Z8arttir_pPi:
	ldr	w8, [x0]
	add	w8, w8, #1
	str	w8, [x0]
	ret
__Z8arttir_rRi:
	ldr	w8, [x0]
	add	w8, w8, #1
	str	w8, [x0]
	ret
__Z5oku_rRKi:
	ldr	w0, [x0]
	ret
```

İki fonksiyonun kodu **bayt bayt aynı**: referans, bir adres olarak `x0`'da geçiyor. Referans makine için bir pointer, fark yalnızca dilde:

| | pointer `int *p` | referans `int &r` |
| --- | --- | --- |
| boş olabilir mi | evet (`NULL`) | hayır: her zaman bir nesneye bağlı |
| başka nesneye yönlendirilebilir mi | evet (`p = &y`) | hayır: bağlandığı nesneye ömür boyu bağlı |
| erişim | `*p`, `p->x` | `r`, `r.x` |
| aritmetik | `p + 1` | yok |

`const int &` ise C++'ta çok sık göreceğin bir kalıp: "değiştirmeyeceğim, ama kopyalamak yerine adresini ver". Büyük bir nesneyi (`std::string`, `std::vector`) değerle geçirmek onu kopyalıyor, `const &` ile geçirmek tek bir adres. Fonksiyon adlarının sonundaki tuhaf harfler (`Pi`, `Ri`, `RKi`) bölüm 4'ün konusu.

---

## 3. Aşırı yükleme ve `nullptr`

C'de her fonksiyonun adı tek olmalıydı: `abs`, `labs`, `fabs`. C++'ta aynı adla, parametre tipleri farklı birden çok fonksiyon yazılabiliyor. Derleyici çağrıdaki argümanlara bakıp doğrusunu seçiyor. Buna **aşırı yükleme** (overloading) deniyor:

```cpp
// asiri.cpp: asiri yukleme, isim alanlari, nullptr
#include <cstdio>
#include <cstddef>

namespace geo {
    struct Nokta { double x, y; };
    double uzaklik2(Nokta a, Nokta b) { double dx = a.x - b.x, dy = a.y - b.y; return dx * dx + dy * dy; }
    namespace detay { int sayac = 0; }
}

int    kare(int x)    { return x * x; }
long   kare(long x)   { return x * x; }
double kare(double x) { return x * x; }

void bak(int)    { std::puts("bak(int)"); }
void bak(char *) { std::puts("bak(char*)"); }

int main() {
    std::printf("%d %ld %g\n", kare(3), kare(3L), kare(1.5));
    geo::Nokta a{0, 0}, b{3, 4};
    std::printf("uzaklik^2 = %g\n", geo::uzaklik2(a, b));
    std::printf("uzaklik^2 = %g (ADL)\n", uzaklik2(a, b));   // geo:: yazmadan
    geo::detay::sayac++;
    bak(0);          // 0 bir int
    bak(nullptr);    // nullptr yalnizca pointer olabilir
}
```

```
$ clang++ -std=c++20 -Wall asiri.cpp -o asiri && ./asiri
9 9 2.25
uzaklik^2 = 25
uzaklik^2 = 25 (ADL)
bak(int)
bak(char*)
```

Seçim **derleme zamanında**, yalnızca argümanların **statik tipine** bakılarak yapılıyor. Çalışma anında hiçbir maliyeti yok: Ders 13.2'deki tablonun tersine, burada derleyici hangi fonksiyonun çağrılacağını kesin olarak biliyor.

Aşırı yükleme, C'den gelen eski bir alışkanlığı bozuyor. C'de boş pointer `NULL` yazılıyordu, ve `NULL` genelde `0` ya da `((void*)0)` olarak tanımlı bir makro. C++'ta `void *` dönüşmediği için `NULL` bir **tamsayı** sabiti olmak zorunda (`0` ya da `0L`, clang'da `__null`). Sonuç:

```cpp
#include <cstddef>
void bak(int);
void bak(char *);
void f() { bak(NULL); }
```

```
$ clang++ -std=c++20 -c nullbak.cpp
nullbak.cpp:4:12: error: call to 'bak' is ambiguous
nullbak.cpp:2:6: note: candidate function
nullbak.cpp:3:6: note: candidate function
1 error generated.
```

Boş pointer demek istedik ama derleyici bir tamsayı görüyor. C++11'in çözümü `nullptr`: tipi `std::nullptr_t` olan, **her pointer tipine** dönüşen ama **hiçbir tamsayıya** dönüşmeyen bir sabit. C++ kodunda boş pointer her zaman `nullptr`.

---

## 4. İsim alanları ve isim bozma

C'de önek kullanıyorduk (`dizgi_ekle`). C++'ta bunun dil karşılığı **isim alanı** (namespace): `geo::uzaklik2`, `geo::detay::sayac`. İsim alanları iç içe olabiliyor ve `std`, standart kütüphanenin isim alanı.

Programdaki `uzaklik2(a, b)` satırına dikkat: `geo::` yazmadık ama derleyici fonksiyonu buldu. Bu **argümana bağlı arama** (ADL, argument-dependent lookup): bir fonksiyon adı nitelenmemişse, argümanların tiplerinin tanımlandığı isim alanlarına da bakılıyor. `a`'nın tipi `geo::Nokta` olduğu için `geo` aranıyor. `std::cout << x` yazıp `std::operator<<` demek zorunda kalmamamızın nedeni bu (Ders 13.8).

### Bağlayıcı aşırı yüklemeyi bilmiyor

Burada bir sorun var. Bağlayıcı (Ders 7.16), C'den beri **yalnızca adlarla** çalışıyor: bir nesne dosyasında `kare` diye bir sembol arar, başka birinde bulur. Ama programımızda **üç** `kare` var. Bağlayıcı hangisinin hangisi olduğunu nasıl bilecek?

Derleyici her fonksiyona, parametre tiplerini ve isim alanını **adın içine kodlayan** benzersiz bir sembol adı veriyor. Buna **isim bozma** (name mangling) deniyor:

```
$ clang++ -std=c++20 -c asiri.cpp -o asiri.o && nm asiri.o | grep ' T '
00000000000000d0 T __Z3bakPc
00000000000000a8 T __Z3baki
000000000000008c T __Z4kared
0000000000000054 T __Z4karei
0000000000000070 T __Z4karel
0000000000000000 T __ZN3geo8uzaklik2ENS_5NoktaES0_
00000000000000f8 T _main
```

Linux, macOS ve çoğu Unix'te kullanılan kurallar **Itanium C++ ABI**'den geliyor (adı ilk hedef işlemciden kalma, bugün x86-64 ve ARM'da da geçerli). macOS her C sembolünün başına bir `_` daha eklediği için burada `__Z` görüyoruz. Linux'ta `_Z`. Harf harf okuyalım:

| sembol | okunuşu |
| --- | --- |
| `_Z` `4kare` `i` | bozulmuş ad; 4 harfli ad `kare`; parametre `int` |
| `_Z` `4kare` `l` / `d` | aynı ad; parametre `long` / `double` |
| `_Z` `3bak` `Pc` | `P` = pointer, `c` = `char`: `bak(char *)` |
| `_Z8arttir_r` `Ri` / `RKi` | `R` = referans, `K` = const: `int &`, `const int &` |
| `_Z` `N 3geo 8uzaklik2 E` `N S_ 5Nokta E` `S0_` | `N...E` iç içe ad `geo::uzaklik2`; ilk parametre `geo::Nokta` (`S_` = "daha önce gördüğüm `geo`"); ikinci parametre `S0_` = "daha önce gördüğüm ikinci şey", yani yine `geo::Nokta` |

`S_`, `S0_` gibi **yerine koymalar** (substitution), uzun adların tekrar tekrar yazılmasını önlüyor. Şablonlarla (Ders 13.19) bozulmuş adların yüzlerce karaktere çıktığını göreceğiz.

Dönüş tipinin ada **girmediğine** dikkat: `int kare(int)` ile `long kare(int)` aynı sembolü üretirdi. Bu yüzden C++'ta yalnızca dönüş tipiyle farklılaşan aşırı yükleme yasak.

Bozulmuş adı geri çevirmek için `c++filt`:

```
$ nm asiri.o | grep -E ' [TDS] ' | awk '{print $3}' | c++filt
bak(char*)
bak(int)
kare(double)
kare(int)
kare(long)
geo::detay::sayac
geo::uzaklik2(geo::Nokta, geo::Nokta)
_main
```

`main` bozulmuyor: işletim sistemi onu bu adla arıyor. Değişkenler (`geo::detay::sayac`) de isim alanını adlarında taşıyor.

---

## 5. C ile C++'ı birleştirmek: `extern "C"`

Bir C kütüphanesini (bütün POSIX, `libc`, Faz 12'deki büyük sayı kodu...) C++'tan çağırmak istiyoruz. C derleyicisi bozma yapmıyor:

```c
int kare(int x) { return x * x; }
```

```
$ clang -c kare_c.c && nm kare_c.o
0000000000000000 T _kare
```

C++ tarafı fonksiyonu C++ gibi bildirirse:

```cpp
#include <cstdio>
int kare(int x);                       // C fonksiyonu, ama C++ gibi bildirildi
int main() { std::printf("%d\n", kare(7)); }
```

```
$ clang++ yanlis.cpp kare_c.o -o y
Undefined symbols for architecture arm64:
  "kare(int)", referenced from:
      _main in yanlis-d609ea.o
   NOTE: found '_kare' in kare_c.o, declaration possibly missing 'extern "C"'
ld: symbol(s) not found for architecture arm64
```

C++ derleyicisi `__Z4karei` arıyor, nesne dosyasında `_kare` var. Bağlayıcı (Apple'ınki nazik davranıp) eksik olanı bile söylüyor: `extern "C"`. Bu bildirim, derleyiciye "bu adları C kurallarıyla, bozmadan kullan" diyor. Hem C hem C++'tan dahil edilen başlıkların standart biçimi:

```c
/* kare.h: hem C hem C++'tan dahil edilebilen baslik */
#ifndef KARE_H
#define KARE_H
#ifdef __cplusplus
extern "C" {
#endif
int kare(int x);
#ifdef __cplusplus
}
#endif
#endif
```

```
$ clang++ dogru.cpp kare_c.o -o d && ./d
49
```

`__cplusplus` makrosu yalnızca C++ derleyicisinde tanımlı. C derleyicisi `extern "C"`'yi bilmediği için onu görmemeli. Sistemindeki `<stdio.h>`'ı açarsan aynı kalıbı (`__BEGIN_DECLS` makrosu ardında) bulacaksın.

`extern "C"` ile bildirilmiş bir fonksiyon aşırı yüklenemez: C'de bir ad bir sembol. Ters yön de mümkün: bir C++ fonksiyonunu `extern "C"` ile tanımlarsan C kodu onu çağırabilir. Ders 10.16'daki `dlsym` ile yüklenen eklentilerin giriş fonksiyonları, bu yüzden hep `extern "C"`.

---

## 6. Küçük kolaylıklar

Sınıflara geçmeden önce, bundan sonra her derste kullanacağımız birkaç küçük özellik:

```cpp
#include <cstdio>
#include <vector>
int main() {
    std::vector<int> v{5, 3, 8};
    for (auto x : v) std::printf("%d ", x);            // aralik tabanli for
    auto toplam = 0L;                                    // long
    for (const auto &x : v) toplam += x;
    std::printf("\ntoplam=%ld\n", toplam);
    bool b = true;                                       // bool bir anahtar sozcuk
    std::printf("sizeof(bool)=%zu, b+b=%d\n", sizeof b, b + b);
}
```

```
$ clang++ -std=c++20 auto.cpp -o au && ./au
5 3 8 
toplam=16
sizeof(bool)=1, b+b=2
```

- **`auto`**: değişkenin tipini başlatıcıdan çıkar. `0L` bir `long` olduğu için `toplam` da `long`. Tip hâlâ derleme zamanında sabit: `auto` dinamik tip değil.
- **Aralık tabanlı `for`**: `for (auto x : v)` her elemanın **kopyasını**, `for (const auto &x : v)` her elemana bir **referansı** veriyor. Ders 13.23'te bunun yineleyicilere nasıl açıldığını göreceğiz.
- **`std::vector`**: Ders 4.24'teki dinamik dizinin standart kütüphanedeki hali. İç yapısını Ders 13.22'de kendi yazdığımızla karşılaştıracağız.
- **`bool`, `true`, `false`** C++'ta anahtar sözcük (C'de `<stdbool.h>` gerekiyordu).
- **Küme parantezli başlatma**: `geo::Nokta a{0, 0}`, `std::vector<int> v{5, 3, 8}`. Daraltan dönüşümlere (örneğin `int x{2.5}`) izin vermiyor.

---

## Alıştırmalar

**1** – Ders 12.6'daki kesir kodundan bir dosyayı `clang++ -x c++` ile derlemeye çalış. Çıkan her hatayı sınıflandır: `void *` dönüşümü mü, anahtar sözcük mü, başka bir şey mi? Kodu **hem C hem C++** olarak derlenecek hale getir.

**2** – Aşağıdakilerin bozulmuş adlarını önce kafandan yaz, sonra `nm` ile doğrula: `void f(const char *)`, `double geo::alan(double, double)`, `void g(int &&)`, `void h(unsigned long, ...)`. (İpucu: `O` rvalue referans, `m` unsigned long, `z` üç nokta.)

**3** – `int f(int)` ve `int f(const int)` birlikte tanımlanabilir mi? `int f(int *)` ve `int f(const int *)`? Neden biri olur biri olmaz? Bozulmuş adlarla açıkla.

**4** – `void yaz(long)` ve `void yaz(double)` varken `yaz(3)` ne yapar? `yaz(3.0f)`? Derleyicinin hata mesajını oku ve "tam eşleşme, yükseltme, dönüşüm" sıralamasını araştır.

**5** – Bir C++ fonksiyonunu `extern "C"` ile tanımlayıp C'den çağır. Sonra aynı adla bir aşırı yükleme eklemeye çalış. Hata ne diyor?

<details>
<summary>Cevaplar</summary>

**1** – Tipik hatalar: `rat *r = malloc(...)` (`void *` dönüşümü), `new` ya da `class` adlı yerel değişkenler, `const` bir string sabitini `char *`'a atamak (C++'ta string sabitinin tipi `const char[N]`). Her iki dilde derlenen biçim: `malloc` sonucuna açık `(rat *)` dönüşümü ve anahtar sözcük olan adları değiştirmek. C'nin tasarlanmış başlatıcıları (`.x = 1`) C++20'de var ama sıra zorunlu.

**2** – `_Z1fPKc`, `_ZN3geo4alanEdd`, `_Z1gOi`, `_Z1hmz`. (macOS'ta başlarına bir `_` daha.)

**3** – `int f(int)` ve `int f(const int)` **aynı fonksiyon**: değerle geçirilen parametrenin üst düzey `const`'u yalnızca fonksiyonun içini ilgilendiriyor, çağıranı değil, ve ikisi de `_Z1fi` olarak bozuluyor. "Yeniden tanım" hatası. `int *` ile `const int *` ise **farklı tipler** (`_Z1fPi` ve `_Z1fPKi`): biri gösterdiği şeyi değiştirebilir, diğeri değiştiremez. Aşırı yükleme serbest.

**4** – `yaz(3)`: `int`'ten `long`'a ve `double`'a geçiş ikisi de "dönüşüm" sıralamasında, eşit. Derleyici "ambiguous" diyor. `yaz(3.0f)`: `float`'tan `double`'a "yükseltme" (promotion), `float`'tan `long`'a "dönüşüm". Yükseltme daha iyi, `yaz(double)` seçilir.

**5** – `extern "C" int topla(int a, int b) { return a + b; }` C'den çağrılabilir. Aynı adla `extern "C" int topla(double, double)` eklemek "conflicting types" ya da "declaration of 'topla' has a different language linkage" hatası veriyor: C bağlantısında bir ad yalnızca bir sembol olabilir. `extern "C"` olmayan bir `int topla(double, double)` ise serbest: o bozulmuş adla ayrı bir sembol.

</details>

---

## Kaynaklar

- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 1 ("The Basics") ve 3.2 (isim alanları).
- Bjarne Stroustrup, *Programming: Principles and Practice Using C++* (3. baskı), Bölüm 2–4.
- "Itanium C++ ABI", Bölüm 5.1 ("Mangling") (itanium-cxx-abi.github.io/cxx-abi/abi.html).
- ISO/IEC 14882:2020 (C++20), Annex C.1 ("C++ and ISO C": iki dil arasındaki uyumsuzlukların tam listesi).
- Herb Sutter ve Bjarne Stroustrup, "A name for the null pointer: nullptr", WG21 N2431, 2007.

**Sıradaki ders:** Sınıflar. `class`, `public` ve `private`, üye fonksiyonlar ve Ders 13.1'deki ilk parametrenin `this` adıyla nasıl gizlendiği, assembly'de.
