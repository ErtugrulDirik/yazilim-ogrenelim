---
title: "13.13 RTTI ve dönüşümler"
description: "C'nin tek (T)x dönüşümünün C++'ta dörde bölünmesi: static_cast'in çoklu kalıtımda adresi +8 ayarlaması, reinterpret_cast'in aynı bitleri bırakıp yanlış alanı okutması ve Clang'ın -Wreinterpret-base-class uyarısı; tamamlanmamış tipte C tarzı dönüşümün sessizce reinterpret'e düşmesi; bit_cast ile float bitleri; const_cast'in const-doğru olmayan bir C API'si için meşru, gerçekten const bir nesne için tanımsız olduğu (-O0'da SIGBUS, -O2'de sessiz); dynamic_cast ve typeid'nin vtable'daki RTTI girişini kullanması, __dynamic_cast çağrısı, bad_cast, -fno-rtti; 1M düğümde dynamic_cast'in 34–52 ns, etiket karşılaştırmasının 0.6 ns sürmesi; LLVM'in classof tabanlı isa<>/dyn_cast<>/cast<> sistemi ve aralık hilesi."
---

C'de bir dönüşüm yazmanın tek yolu vardı: `(T)x`. Aynı sözdizimi bir `double`'ı `int`'e yuvarlıyor, bir `void *`'ı `int *` yapıyor, bir `const`'u söküp atıyor ya da bir tamsayıyı pointer'a çeviriyordu. C++'ta Ders 13.12'den sonra bu belirsizlik bir hata kaynağı: aynı görünen bir dönüşüm, adresi **değiştirmeli** de olabilir, değiştirmemeli de. C++ dönüşümü niyetine göre dörde bölüyor, ve beşincisi, tipi çalışma anında soran `dynamic_cast`, Ders 13.10'daki tablonun henüz incelemediğimiz girişini kullanıyor.

---

## 1. Dört dönüşüm

| dönüşüm | ne yapar | ne zaman güvenli |
| --- | --- | --- |
| `static_cast<T>(x)` | derleme zamanında bilinen, anlamlı dönüşümler: sayısal, yukarı/aşağı sınıf, `void *`'dan geri | aşağı dönüşümde nesnenin gerçekten o tipte olduğunu biliyorsan |
| `dynamic_cast<T>(x)` | çalışma anında denetlenen aşağı/yan dönüşüm | her zaman (başarısızsa `nullptr` ya da istisna) |
| `const_cast<T>(x)` | yalnızca `const`/`volatile` ekler ya da söker | nesne aslında const değilse |
| `reinterpret_cast<T>(x)` | aynı bitleri başka tip olarak oku | neredeyse hiç; adresleri sayıya çevirmek, donanım kayıtları |

Uzun ve çirkin adlar bilinçli: dönüşümler kodda göze batmalı ve `grep` ile bulunabilmeli. Bir C kod tabanında `(char *)` aramak, tip dönüşümlerini bulmak için işe yaramaz.

```cpp
// donusum.cpp: static_cast, const_cast, reinterpret_cast, bit_cast ve C tarzi donusum
#include <bit>
#include <cstdint>
#include <cstdio>
#include <cstring>

struct A { long a = 1; };
struct B { long b = 2; };
struct D : A, B { long d = 3; };

struct Eksik;                                            // tamamlanmamis tip
B *c_tarzi(Eksik *e) { return (B *)e; }                 // D'nin ne oldugunu bilmeden

static void yaz(char *s) { std::printf("  yaz: %s\n", s); }   // const-dogru olmayan eski bir C API'si

int main() {
    D d;
    B *b1 = static_cast<B *>(&d);                       // +8: dogru
    B *b2 = reinterpret_cast<B *>(&d);                  // ayni bitler: yanlis
    B *b3 = (B *)&d;                                    // C tarzi: burada static_cast gibi
    B *b4 = c_tarzi(reinterpret_cast<Eksik *>(&d));     // C tarzi, tip bilinmeden: reinterpret
    std::printf("b1->b = %ld, b2->b = %ld, b3->b = %ld, b4->b = %ld\n", b1->b, b2->b, b3->b, b4->b);

    double x = 0.1;
    uint64_t u1 = std::bit_cast<uint64_t>(x);           // C++20: tanimli
    uint64_t u2; std::memcpy(&u2, &x, 8);               // C'deki tanimli yol (Ders 3.12)
    std::printf("0.1 = 0x%016llx (bit_cast), 0x%016llx (memcpy)\n", (unsigned long long)u1, (unsigned long long)u2);

    const char mesaj[] = "merhaba";                     // yiginda bir const dizi
    yaz(const_cast<char *>(mesaj));                     // yalnizca okuyacagini biliyorsak: guvenli
    static const int SABIT = 42;
    int *p = const_cast<int *>(&SABIT);
    std::printf("SABIT'e yaziliyor...\n");
    std::fflush(stdout);
    *p = 7;                                             // gercekten const bir nesne: tanimsiz
    std::printf("SABIT = %d\n", SABIT);
}
```

```
$ clang++ -std=c++20 -Wall -O2 donusum.cpp -o don && ./don
donusum.cpp:19:13: warning: 'reinterpret_cast' from class 'D *' to its base at non-zero offset 'B *' behaves differently from 'static_cast' [-Wreinterpret-base-class]
b1->b = 2, b2->b = 1, b3->b = 2, b4->b = 1
0.1 = 0x3fb999999999999a (bit_cast), 0x3fb999999999999a (memcpy)
  yaz: merhaba
SABIT'e yaziliyor...
SABIT = 42
$ clang++ -std=c++20 -O0 donusum.cpp -o don0 && ./don0; echo "exit=$?"
...
SABIT'e yaziliyor...
exit=138
```

### `static_cast` ve `reinterpret_cast`

Ders 13.12'deki çoklu kalıtım: B, D'nin içinde 8. baytta. `static_cast<B *>(&d)` 8 ekliyor ve `b1->b` doğru (2). `reinterpret_cast<B *>(&d)` hiçbir şey eklemiyor: `b2` D'nin başını, yani A parçasını gösteriyor ve `b2->b` aslında `a`'yı okuyor (1). Clang bunu fark edip uyardı, ama bu uyarı yalnızca bu özel durumu, temel sınıfa dönüşümü tanıyor.

**C tarzı dönüşüm** sırayla `const_cast`, `static_cast`, `static_cast` + `const_cast`, `reinterpret_cast`, `reinterpret_cast` + `const_cast`'i deniyor ve **ilk geçerli olanı** seçiyor. `(B *)&d`, D'nin tanımı görünürken `static_cast` gibi davrandı (b3 doğru). Ama `c_tarzi` fonksiyonunda `Eksik` tamamlanmamış bir tip: derleyici onun B'den türeyip türemediğini **bilmiyor**, `static_cast` geçersiz, ve aynı `(B *)` yazısı sessizce `reinterpret_cast`'e düştü (b4 yanlış). Hiçbir uyarı yok. Bir başlık dosyasının `#include`'unu kaldırmak, bir dönüşümün **anlamını** değiştirdi. C++ kodunda C tarzı dönüşüm yazmamanın en güçlü nedeni bu.

### `bit_cast`

Bir `double`'ın bitlerine bakmak için C'de `memcpy` kullanmıştık (Ders 3.12): `*(uint64_t *)&x` strict aliasing kuralını çiğniyordu (Ders 4.5, 4.27). C++'ta da aynı kural geçerli, ve union ile tip punning C++'ta C'den farklı olarak **tanımsız**. C++20'nin `std::bit_cast`'i `memcpy`'nin tip güvenli hali: iki tip aynı boyutta ve kopyalanabilir olmalı, sonuç aynı bitler. Derleyici ikisini de tek bir `fmov`'a derliyor. Hatta `bit_cast` `constexpr`: derleme zamanında da çalışıyor (Ders 13.21).

### `const_cast`

`const` C++'ta bir söz, ve `const_cast` o sözü geri almak. İki durum çok farklı:

- **Nesne aslında değiştirilebilirse** ama elindeki yol `const` ise: geri almak tanımlı. Tipik kullanım, `const`-doğru olmayan eski bir C API'sine (`char *` alıp yalnızca okuyan `yaz` gibi) bir `const char *` vermek. Ya da bir sınıfta `const` ve `const` olmayan iki `operator[]`'i tek gövdeden yazmak.
- **Nesne gerçekten `const` tanımlandıysa** (`static const int SABIT`): üzerine yazmak tanımsız davranış. `-O0`'da `SABIT` salt okunur bir bellek sayfasına konmuştu ve yazma `SIGBUS` ile öldü (çıkış 138). `-O2`'de program sorunsuz bitti ve `SABIT = 42` yazdı: derleyici `SABIT`'in değişemeyeceğini bilip `printf`'e doğrudan `42` sabitini verdi, ve yazmayı da... tanımsız davranışla ne isterse yaptı. Aynı program, iki derleme seçeneği, iki tamamen farklı davranış.

---

## 2. `dynamic_cast` ve RTTI

Ders 13.10'daki tabloların 1. girişi, `Shape RTTI`, henüz kullanmadığımız tek girişti. **RTTI** (run-time type information), her çok biçimli tip için derleyicinin ürettiği bir `std::type_info` nesnesi: tipin adı ve temel sınıflarının listesi. Her nesnenin vptr'si tablosunu, tablo da bu nesneyi gösteriyor. Yani bir `Shape *` elinde olan kod, **nesnenin gerçek tipini** çalışma anında öğrenebilir.

Ders 12.11'deki ifade ağacının çok biçimli bir sürümünde:

```cpp
// rtti.cpp: dynamic_cast ve typeid
#include <cstdio>
#include <typeinfo>
#include <memory>
#include <vector>

struct Dugum { virtual ~Dugum() = default; };
struct Sayi : Dugum { long v; explicit Sayi(long x) : v(x) {} };
struct Ikili : Dugum { char op; std::unique_ptr<Dugum> sol, sag;
    Ikili(char o, std::unique_ptr<Dugum> a, std::unique_ptr<Dugum> b) : op(o), sol(std::move(a)), sag(std::move(b)) {} };
struct Topla : Ikili { using Ikili::Ikili; };

static long hesapla(const Dugum *d) {
    if (auto s = dynamic_cast<const Sayi *>(d)) return s->v;
    if (auto i = dynamic_cast<const Ikili *>(d)) {            // Topla da bir Ikili
        long a = hesapla(i->sol.get()), b = hesapla(i->sag.get());
        return i->op == '+' ? a + b : a * b;
    }
    return 0;
}

int main() {
    auto e = std::make_unique<Topla>('+', std::make_unique<Sayi>(2),
                 std::make_unique<Ikili>('*', std::make_unique<Sayi>(3), std::make_unique<Sayi>(4)));
    std::printf("2 + 3 * 4 = %ld\n", hesapla(e.get()));
    const Dugum &r = *e;
    std::printf("typeid(r).name() = %s, typeid(r) == typeid(Topla): %d, == typeid(Ikili): %d\n",
                typeid(r).name(), typeid(r) == typeid(Topla), typeid(r) == typeid(Ikili));
    std::printf("dynamic_cast<const Sayi*>(&r) = %p\n", (const void *)dynamic_cast<const Sayi *>(&r));
    try {
        const Sayi &s = dynamic_cast<const Sayi &>(r);       // referans: basarisizsa istisna
        std::printf("%ld\n", s.v);
    } catch (const std::bad_cast &h) {
        std::printf("bad_cast: %s\n", h.what());
    }
}
```

```
$ clang++ -std=c++20 -Wall -O2 rtti.cpp -o rtti && ./rtti
2 + 3 * 4 = 14
typeid(r).name() = 5Topla, typeid(r) == typeid(Topla): 1, == typeid(Ikili): 0
dynamic_cast<const Sayi*>(&r) = 0x0
bad_cast: std::bad_cast
```

- **`dynamic_cast<const Sayi *>(d)`**: `d`'nin gösterdiği nesne bir Sayi (ya da Sayi'den türemiş bir şey) ise doğru ayarlanmış pointer'ı, değilse `nullptr`'ı veriyor. `if (auto s = ...)` kalıbı, denetimi ve kullanımı tek satırda topluyor.
- **Hiyerarşiyi biliyor.** Kök düğüm bir `Topla`, ama `dynamic_cast<const Ikili *>` başarılı oldu: Topla bir Ikili. `typeid` ise yalnızca **tam** tipi karşılaştırıyor: `typeid(r) == typeid(Ikili)` yanlış.
- **`typeid(r).name()`** = `5Topla`: Ders 13.3'teki bozulmuş adın tip kısmı. `c++filt -t 5Topla` "Topla" verir. Ad, standart tarafından belirlenmemiş: MSVC'de "struct Topla".
- **Referansa dönüşüm** başarısız olunca `nullptr` döndüremez (boş referans yok) ve `std::bad_cast` istisnası fırlatıyor (Ders 13.14).

### Maliyet

```cpp
struct Dugum { virtual ~Dugum(); };
struct Sayi : Dugum { long v; };
const Sayi *sayi_mi(const Dugum *d) { return dynamic_cast<const Sayi *>(d); }
```

```
$ clang++ -std=c++20 -O2 -S dc_asm.cpp -o -
__Z7sayi_miPK5Dugum:
	cbz	x0, LBB0_2                          ; nullptr ise nullptr
	adrp	x1, __ZTI5Dugum@GOTPAGE
	ldr	x1, [x1, __ZTI5Dugum@GOTPAGEOFF]    ; x1 = &typeinfo for Dugum (kaynak tip)
	adrp	x2, __ZTI4Sayi@PAGE
	add	x2, x2, __ZTI4Sayi@PAGEOFF          ; x2 = &typeinfo for Sayi (hedef tip)
	mov	x3, #0                              ; ipucu: Dugum, Sayi'nin 0. baytinda
	b	___dynamic_cast                     ; calisma zamani kutuphanesine
LBB0_2:
	ret
```

`dynamic_cast`, C++ çalışma zamanı kütüphanesindeki (`libc++abi`) genel bir `__dynamic_cast` fonksiyonuna iniyor. O fonksiyon nesnenin vptr'sinden tablosuna, tablodan `type_info`'ya gidiyor ve hedef tipi bulana kadar **temel sınıf ağacını yürüyor**. Çoklu ve sanal kalıtımda (Ders 13.12) ağaç bir graf ve `offset_to_top` girişleriyle adres ayarlamaları da hesaplanıyor. Sayi'yi `final` yaptığımızda bile Clang bu platformda aynı kodu üretti: Apple'ın ABI'sinde `type_info` nesneleri her zaman tek kopya olmayabildiği için tablo adresini doğrudan karşılaştırmak güvenli değil.

Ne kadar sürüyor? Rastgele sırada 1M düğüm, dörtte biri Sayi, geri kalanı derinliği 2–4 olan Ikili türevleri:

```cpp
// olcum.cpp: 1M dugumde "kac tanesi Ikili?" -- dynamic_cast ile etiket karsilastirmasi
#include <chrono>
#include <cstdio>
#include <memory>
#include <random>
#include <vector>

namespace rt {                                         // RTTI ile
struct Dugum { virtual ~Dugum() = default; };
struct Sayi : Dugum {};
struct Ikili : Dugum {};
struct Topla : Ikili {};
struct Carp : Ikili {};
struct CarpSabit : Carp {};                            // derinlik 4
}
namespace et {                                         // etiket ile
struct Dugum { enum T { Sayi, Topla, Carp, CarpSabit } t; explicit Dugum(T x) : t(x) {} virtual ~Dugum() = default; };
inline bool ikili_mi(const Dugum *d) { return d->t != Dugum::Sayi; }
}

template <class F> static double olc(F f) {
    double enk = 1e9;
    for (int k = 0; k < 7; k++) {
        auto t0 = std::chrono::steady_clock::now(); volatile long n = f();
        auto t1 = std::chrono::steady_clock::now(); (void)n;
        enk = std::min(enk, std::chrono::duration<double, std::nano>(t1 - t0).count());
    }
    return enk;
}

int main() {
    const int N = 1 << 20;
    std::mt19937 r(1);
    std::vector<std::unique_ptr<rt::Dugum>> a;
    std::vector<std::unique_ptr<et::Dugum>> b;
    for (int i = 0; i < N; i++) {
        int k = r() % 4;
        a.push_back(k == 0 ? std::unique_ptr<rt::Dugum>(new rt::Sayi) : k == 1 ? std::unique_ptr<rt::Dugum>(new rt::Topla)
                  : k == 2 ? std::unique_ptr<rt::Dugum>(new rt::Carp) : std::unique_ptr<rt::Dugum>(new rt::CarpSabit));
        b.push_back(std::make_unique<et::Dugum>(et::Dugum::T(k)));
    }
    long beklenen = 0;
    for (auto &p : b) beklenen += et::ikili_mi(p.get());
    double t1 = olc([&] { long n = 0; for (auto &p : a) n += dynamic_cast<rt::Ikili *>(p.get()) != nullptr; return n; });
    double t2 = olc([&] { long n = 0; for (auto &p : a) n += dynamic_cast<rt::Sayi *>(p.get()) != nullptr; return n; });
    double t3 = olc([&] { long n = 0; for (auto &p : b) n += et::ikili_mi(p.get()); return n; });
    std::printf("Ikili sayisi %ld / %d\n", beklenen, N);
    std::printf("dynamic_cast<Ikili*>: %.2f ns/dugum\n", t1 / N);
    std::printf("dynamic_cast<Sayi*>:  %.2f ns/dugum\n", t2 / N);
    std::printf("etiket karsilastirma: %.2f ns/dugum\n", t3 / N);
}
```

```
$ clang++ -std=c++20 -O2 olcum.cpp -o olcum && ./olcum
Ikili sayisi 786514 / 1048576
dynamic_cast<Ikili*>: 33.79 ns/dugum
dynamic_cast<Sayi*>:  52.07 ns/dugum
etiket karsilastirma: 0.60 ns/dugum
```

(Apple M2, libc++abi.) **50–90 kat** fark. `dynamic_cast<Sayi *>` daha yavaş, çünkü düğümlerin dörtte üçünde **başarısız** oluyor, ve başarısız bir dönüşüm, hedefin hiçbir yerde olmadığından emin olmak için bütün ağacı yürümek zorunda. Bir derleyicinin optimizasyon geçişleri, milyonlarca düğüm üzerinde sürekli "bu bir toplama mı, bu bir sabit mi" diye soruyor. Bu yüzden büyük derleyiciler RTTI'yi kapatıyor.

`-fno-rtti` ile RTTI tamamen kapatılabiliyor: tablolardaki RTTI girişleri ve `type_info` nesneleri üretilmiyor, ikili dosya küçülüyor, ve `dynamic_cast` ile `typeid` derleme hatası veriyor:

```
$ clang++ -std=c++20 -fno-rtti -c rtti.cpp
rtti.cpp:14:18: error: use of dynamic_cast requires -frtti
rtti.cpp:15:18: error: use of dynamic_cast requires -frtti
rtti.cpp:28:17: error: use of typeid requires -frtti
```

LLVM ve Clang varsayılan olarak `-fno-rtti` ile derleniyor. Peki tipi nasıl soruyorlar?

---

## 3. LLVM'in yolu: `isa<>`, `dyn_cast<>`, `cast<>`

Fikir basit: her nesnenin tipini, temelde bir **etiket alanında** sakla. Ölçümdeki `et::Dugum`'un yaptığı buydu. LLVM bunu, kullanımı `dynamic_cast` kadar rahat olan küçük bir şablon sistemiyle sarıyor:

```cpp
// kind.hpp: LLVM tarzi isa<> / dyn_cast<>: RTTI yerine bir etiket alani
#pragma once
#include <memory>

class Dugum {
public:
    enum class Tur { Sayi, Ikili_Ilk, Topla, Carp, Ikili_Son };   // Ikili'ler bir aralik
    Tur tur() const { return tur_; }
    virtual ~Dugum() = default;
protected:
    explicit Dugum(Tur t) : tur_(t) {}
private:
    const Tur tur_;
};

struct Sayi : Dugum {
    long v;
    explicit Sayi(long x) : Dugum(Tur::Sayi), v(x) {}
    static bool classof(const Dugum *d) { return d->tur() == Tur::Sayi; }
};
struct Ikili : Dugum {
    std::unique_ptr<Dugum> sol, sag;
    Ikili(Tur t, std::unique_ptr<Dugum> a, std::unique_ptr<Dugum> b) : Dugum(t), sol(std::move(a)), sag(std::move(b)) {}
    static bool classof(const Dugum *d) { return d->tur() > Tur::Ikili_Ilk && d->tur() < Tur::Ikili_Son; }
};
struct Topla : Ikili {
    Topla(std::unique_ptr<Dugum> a, std::unique_ptr<Dugum> b) : Ikili(Tur::Topla, std::move(a), std::move(b)) {}
    static bool classof(const Dugum *d) { return d->tur() == Tur::Topla; }
};
struct Carp : Ikili {
    Carp(std::unique_ptr<Dugum> a, std::unique_ptr<Dugum> b) : Ikili(Tur::Carp, std::move(a), std::move(b)) {}
    static bool classof(const Dugum *d) { return d->tur() == Tur::Carp; }
};

template <class T> bool isa(const Dugum *d) { return T::classof(d); }
template <class T> const T *dyn_cast(const Dugum *d) { return isa<T>(d) ? static_cast<const T *>(d) : nullptr; }
template <class T> const T *cast(const Dugum *d) { /* assert(isa<T>(d)); */ return static_cast<const T *>(d); }
```

```cpp
#include <cstdio>
#include "kind.hpp"
static long hesapla(const Dugum *d) {
    if (auto s = dyn_cast<Sayi>(d)) return s->v;
    auto i = cast<Ikili>(d);
    long a = hesapla(i->sol.get()), b = hesapla(i->sag.get());
    return isa<Topla>(d) ? a + b : a * b;
}
int main() {
    auto e = std::make_unique<Topla>(std::make_unique<Sayi>(2),
                 std::make_unique<Carp>(std::make_unique<Sayi>(3), std::make_unique<Sayi>(4)));
    std::printf("2 + 3 * 4 = %ld\n", hesapla(e.get()));
}
```

```
$ clang++ -std=c++20 -fno-rtti -O2 kind_demo.cpp -o kd && ./kd
2 + 3 * 4 = 14
```

Parçalar:

- **`Tur` etiketi** temelde, `const` ve `private`: kurucular onu bir kez yazıyor, kimse değiştiremiyor. Somut her sınıf kendi değerini temelin `protected` kurucusuna veriyor.
- **`classof`**: her sınıfın "şu düğüm benim türümden mi?" sorusuna cevabı. `isa<T>`, şablonun yalnızca `T::classof`'u çağırdığı ince bir sarmalayıcı (Ders 13.19).
- **Aralık hilesi.** `Ikili` soyut bir ara sınıf ve kendi etiketi yok. Onun alt sınıflarının etiketleri `Ikili_Ilk` ile `Ikili_Son` arasına diziliyor ve `classof` bir **aralık karşılaştırması**: yeni bir ikili işlem eklemek `classof`'a dokunmayı gerektirmiyor, yalnızca etiketin araya yazılmasını. Clang'ın `Stmt` sınıflarında `firstExprConstant`/`lastExprConstant` adlı tam olarak bu sınırlar var.
- **Üç dönüşüm.** `isa<T>` yalnızca soruyor. `dyn_cast<T>` `dynamic_cast` gibi: uygunsa pointer, değilse `nullptr`. `cast<T>` "eminim" diyor ve **denetlemeden** dönüştürüyor (LLVM'de hata ayıklama derlemelerinde bir `assert` ile, sürüm derlemelerinde hiçbir maliyet olmadan). Hesaplama fonksiyonunda Sayi değilse kesinlikle Ikili olduğunu bildiğimiz için `cast` kullandık.

Derlenmiş hali:

```
$ clang++ -std=c++20 -fno-rtti -O2 -S kind_asm.cpp -o -
__Z7sayi_miPK5Dugum:                    ; dyn_cast<Sayi>(d)
	ldr	w8, [x0, #8]                    ; etiket (vptr'den sonra)
	cmp	w8, #0                          ; == Tur::Sayi ?
	csel	x0, x0, xzr, eq                 ; evet: d, hayir: nullptr
	ret
__Z8ikili_miPK5Dugum:                   ; isa<Ikili>(d)
	ldr	w8, [x0, #8]
	and	w8, w8, #0xfffffffe             ; 2 veya 3 mu? (Topla = 2, Carp = 3)
	cmp	w8, #2
	cset	w0, eq
	ret
```

Bir kütüphane çağrısı yerine bir yükleme ve bir karşılaştırma. Aralık karşılaştırmasını derleyici tek bir maskeye bile indirdi. LLVM'deki gerçek `dyn_cast` boş pointer verilirse `assert` ile duruyor; boş olabilecek pointer'lar için ayrı bir `dyn_cast_if_present` var. Bizim sürümümüzde bu denetim hiç yok.

Bedeli: hiyerarşi **kapalı**. Yeni bir düğüm tipi eklemek, temeldeki `Tur` listesini değiştirmeyi gerektiriyor; bir kütüphanenin kullanıcısı kendi düğüm tipini ekleyemiyor. `dynamic_cast` ise açık hiyerarşilerde, temel sınıfı hiç bilmeyen eklentilerde bile çalışıyor. Ders 13.2'deki ifade problemi yine karşımızda: etiket, "yeni işlem eklemek kolay" tarafı (Ders 13.17'deki Visitor ve 13.26'daki `std::variant` da öyle).

---

## Alıştırmalar

**1** – `kind.hpp`'ye bir `Eksi` (tekli eksi) düğümü ekle. `Ikili` değil, ama bir `Tekli` ara sınıfı olsun ve onun da bir aralığı olsun. Etiket listesini nasıl dizersin?

**2** – `dynamic_cast<void *>(p)` ne verir? Ders 13.12'deki Dugme'de bir `Kaydedilebilir *k` için `dynamic_cast<void *>(k)` ile `static_cast<void *>(k)` farklı mı? Tablonun hangi girişi kullanılıyor?

**3** – Çoklu kalıtımda **yan dönüşüm** (cross-cast): Dugme'deki bir `Cizilebilir *`'dan `Kaydedilebilir *`'a. `static_cast` ile mümkün mü? `dynamic_cast` ile? Neden?

**4** – `const_cast`'in meşru bir kullanımı: bir sınıfta `const T &operator[](size_t) const` ve `T &operator[](size_t)` var ve ikisinin gövdesi aynı (sınır denetimi + erişim). Gövdeyi bir kez yazıp diğerinden `const_cast` ile çağır. Hangisi hangisini çağırmalı, neden tersi tehlikeli?

**5** – Ölçümü `rt::Dugum` hiyerarşisinde Sayi'yi `final` yaparak ve `typeid(*p) == typeid(rt::Sayi)` ile tekrarla. `typeid` karşılaştırması `dynamic_cast`'ten hızlı mı? Neden "Sayi mi?" sorusu için `typeid` doğru, "Ikili mi?" sorusu için yanlış?

<details>
<summary>Cevaplar</summary>

**1** – `enum class Tur { Sayi, Tekli_Ilk, Eksi, Tekli_Son, Ikili_Ilk, Topla, Carp, Ikili_Son };`. Ara sınıfların aralıkları iç içe olabilir ama çakışmamalı: her somut tip, ait olduğu bütün ara sınıfların aralıkları içinde kalacak bir yere yazılıyor. Hiyerarşi bir ağaç olduğu için, etiketleri ağacın **önce-derinlik** (preorder) sırasıyla dizmek her alt ağacı ardışık bir aralığa koyuyor.

**2** – `dynamic_cast<void *>` nesnenin **tam** nesnesinin başını veriyor: vptr'den `offset_to_top` girişini (vptr[-2]) okuyup ekliyor. Dugme için `k + (-16)` = `&d`. `static_cast<void *>(k)` ise `k`'nin kendisi (Dugme + 16). Birincisi, iki farklı temel pointer'ının aynı nesneyi gösterip göstermediğini anlamanın yolu.

**3** – `static_cast` derlenmiyor: Cizilebilir ile Kaydedilebilir arasında kalıtım ilişkisi yok ve derleyici aralarındaki uzaklığı bilemez (başka bir sınıfta başka olabilir). `dynamic_cast` çalışıyor: çalışma anında tam nesneyi (Dugme) bulup onun temel listesinde Kaydedilebilir'i arıyor ve +16'yı hesaplıyor.

**4** – Const olmayan sürüm, const sürümü çağırmalı: `T &operator[](size_t i) { return const_cast<T &>(std::as_const(*this)[i]); }`. Nesne const değil (const olmayan sürüm çağrıldı), dolayısıyla dönen referanstaki `const`'u sökmek güvenli. Tersi (const sürümün const olmayanı çağırması), const bir nesnede değiştirebilen kodu çalıştırmak demek ve gövdeye bir gün bir değişiklik eklendiğinde tanımsız davranış olur. (Meyers, Effective C++, Madde 3.)

**5** – Ölçüm senin. `typeid` karşılaştırması iki `type_info`'yu karşılaştırıyor: aynı adresteyse hızlı, değilse (Apple'da olabildiği gibi) adlarını `strcmp` ile. Ağaç yürümüyor. Ama `typeid` **tam tip** eşitliği: "Ikili mi?" sorusuna Topla ve Carp için "hayır" der. `typeid`, ancak hedef tipten türetilmiş tip olamayacağı (final) durumlarda `dynamic_cast`'in yerini tutar.

</details>

---

## Kaynaklar

- Bjarne Stroustrup, *The Design and Evolution of C++*, Bölüm 14 ("Casting"), yeni dönüşüm adlarının neden çirkin seçildiği dahil.
- Scott Meyers, *Effective C++* (3. baskı), Madde 27 ("Minimize casting").
- LLVM Programmer's Manual, "The isa<>, cast<> and dyn_cast<> templates" ve "How to set up LLVM-style RTTI for your class hierarchy" (llvm.org/docs/HowToSetUpLLVMStyleRTTI.html).
- "Itanium C++ ABI", §2.9 ("Run-Time Type Information") ve §2.9.7 (`__dynamic_cast`).
- ISO/IEC 14882:2020, §7.6.1.7 (`dynamic_cast`), §7.6.3 (C tarzı dönüşümün sıra kuralı).

**Sıradaki ders:** İstisnalar. `throw`, `try`, `catch`, yığın çözme sırasında yıkıcıların çağrılması, üç istisna güvenliği garantisi, ve istisnaların "sıfır maliyetli" denmesinin ne anlama geldiği.
