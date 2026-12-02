---
title: "13.6 Kopyalama"
description: "Bir nesneyi kopyalamak ne demek: derleyicinin ürettiği üye üye kopyanın pointer tutan sınıfta sığ kopya olması ve ASan'ın yakaladığı çift serbest bırakma; kopya kurucu ve kopya atama ile derin kopya; önce yeni kaynağı alıp sonra eskisini bırakan atama ve kendine atamanın neden tehlikeli olduğu (saf sürümün içeriği nasıl çöpe çevirdiği); kopyala-ve-takas deyimi; kopyaların sayılması: değerle geçirme, referansla geçirme, değer döndürme (kopya atlama) ve 17 push_back'in 48 kopyaya mal olması; üçün kuralı ve hiçbir özel üye yazmayan sınıfın neden doğru çalıştığı."
---

Ders 13.5'teki `Dosya` sınıfında iki gizemli satır vardı: `Dosya(const Dosya &) = delete;` ve aynısının atama hali. Kopyalamayı **yasaklıyorduk**. Neden? Kopyalamak, C'de `struct a = b;` yazmak kadar sıradan bir işlem. Ama bir kaynağa **sahip olan** nesne için "kopya" sözcüğünün iki farklı anlamı var, ve derleyici yanlış olanı seçiyor.

---

## 1. Derleyicinin kopyası: sığ

Ders 13.5'teki gibi kurucusu ve yıkıcısı olan bir `Dizgi`, ama kopyalama hakkında hiçbir şey söylemeyen:

```cpp
// sig.cpp: kopyalamayi tanimlamayan bir kaynak sahibi sinif
#include <cstdio>
#include <cstring>

class Dizgi {
public:
    Dizgi(const char *s = "") : uz_(std::strlen(s)), v_(new char[uz_ + 1]) {
        std::memcpy(v_, s, uz_ + 1);
    }
    ~Dizgi() { delete[] v_; }
    const char *cstr() const { return v_; }
    void buyuk_harf() { for (size_t i = 0; i < uz_; i++) if (v_[i] >= 'a' && v_[i] <= 'z') v_[i] -= 32; }
private:
    size_t uz_;
    char  *v_;
};

int main() {
    std::setvbuf(stdout, nullptr, _IONBF, 0);
    Dizgi a("merhaba");
    Dizgi b = a;                        // derleyicinin urettigi kopya kurucu
    b.buyuk_harf();
    std::printf("a = %s, b = %s\n", a.cstr(), b.cstr());
    std::printf("a.v_ = %p, b.v_ = %p\n", (const void *)a.cstr(), (const void *)b.cstr());
}                                       // iki yikici, ayni tampon
```

```
$ clang++ -std=c++20 -g -fsanitize=address sig.cpp -o sig && ./sig
a = MERHABA, b = MERHABA
a.v_ = 0x6020000000d0, b.v_ = 0x6020000000d0
==33160==ERROR: AddressSanitizer: attempting double-free on 0x6020000000d0 in thread T0:
    #1 0x000104fc5128 in Dizgi::~Dizgi() sig.cpp:10
    #3 0x000104fc4aa8 in main sig.cpp:25
freed by thread T0 here:
    #1 0x000104fc5128 in Dizgi::~Dizgi() sig.cpp:10
    #3 0x000104fc4a8c in main sig.cpp:25
previously allocated by thread T0 here:
    #1 0x000104fc4fec in Dizgi::Dizgi(char const*) sig.cpp:7
    #3 0x000104fc49c4 in main sig.cpp:20
```

(`setvbuf` satırı, program çöktüğünde tamponda bekleyen çıktının kaybolmaması için.)

Kopya kurucu yazmadığımızda derleyici bir tane **üretiyor**: her üyeyi sırayla kopyalıyor. Ders 4.25'teki `struct` atamasının aynısı. `uz_` için doğru. `v_` için ise yalnızca **pointer kopyalanıyor**, gösterdiği tampon değil. Sonuç:

```
a: [uz_=7 | v_ ]---+
                   +--> "merhaba\0"   (tek tampon)
b: [uz_=7 | v_ ]---+
```

Üç belirti, üçü de ASan çıktısında:

1. **Paylaşılan durum.** `b.buyuk_harf()` `a`'yı da değiştirdi: ikisi de `MERHABA`. İki ayrı nesne olmaları gerekirken tek bir değeri paylaşıyorlar.
2. **Aynı adres.** `a.v_ == b.v_`.
3. **Çift serbest bırakma.** `main` bitince `b`'nin, sonra `a`'nın yıkıcısı çalışıyor (ters sıra). İkincisi zaten serbest bırakılmış tamponu bir kez daha `delete[]` ediyor. ASan bunu yakalıyor. ASan'sız çalışan bir programda heap'in iç yapısı bozulur ve sonradan, ilgisiz bir yerde çöker.

Buna **sığ kopya** (shallow copy) deniyor: nesnenin kendisi kopyalanıyor, sahip olduğu kaynak değil. İstediğimiz ise **derin kopya** (deep copy): `b`, kendi tamponunu alıp içine `a`'nınkini kopyalasın.

---

## 2. Kopya kurucu ve kopya atama

Kopyalamanın iki biçimi var ve ikisini ayrı ayrı tanımlamak gerekiyor:

- **Kopya kurucu** `Dizgi(const Dizgi &o)`: **yeni** bir nesneyi var olan birinden kuruyor. `Dizgi b = a;`, `Dizgi b(a);`, bir nesneyi değerle fonksiyona geçirmek.
- **Kopya atama** `Dizgi &operator=(const Dizgi &o)`: **var olan** bir nesnenin değerini değiştiriyor. `c = a;`. Burada hedefin **zaten bir tamponu var** ve önce onunla ilgilenmek gerekiyor.

```cpp
// dizgi.hpp: derin kopyalayan Dizgi ve uclu kural
#pragma once
#include <cstdio>
#include <cstring>
#include <utility>

class Dizgi {
public:
    Dizgi(const char *s = "") : uz_(std::strlen(s)), v_(new char[uz_ + 1]) {
        std::memcpy(v_, s, uz_ + 1);
    }
    ~Dizgi() { delete[] v_; }

    Dizgi(const Dizgi &o) : uz_(o.uz_), v_(new char[o.uz_ + 1]) {      // 1. kopya kurucu
        std::memcpy(v_, o.v_, uz_ + 1);
        ++kopya;
    }
    Dizgi &operator=(const Dizgi &o) {                                  // 2. kopya atama
        if (this != &o) {
            char *yeni = new char[o.uz_ + 1];       // once yenisini al: basarisiz olursa *this bozulmaz
            std::memcpy(yeni, o.v_, o.uz_ + 1);
            delete[] v_;                            // sonra eskiyi birak
            v_ = yeni; uz_ = o.uz_;
        }
        ++atama;
        return *this;
    }

    const char *cstr() const { return v_; }
    size_t uzunluk() const { return uz_; }
    void buyuk_harf() { for (size_t i = 0; i < uz_; i++) if (v_[i] >= 'a' && v_[i] <= 'z') v_[i] -= 32; }

    static inline int kopya = 0, atama = 0;
private:
    size_t uz_;
    char  *v_;
};
```

Kopya kurucu, Ders 13.5'teki kurucunun aynısı: yeni bir tampon ayır, içeriği kopyala. Parametre `const Dizgi &`: referans olmak **zorunda**, değerle (`Dizgi o`) alsaydı o parametreyi kurmak için kopya kurucuyu çağırmak gerekirdi, yani kendisini, sonsuza kadar.

Kopya atama daha incelikli. Sıra şöyle:

1. **Yeni kaynağı al.** `new` başarısız olursa (istisna fırlatır, Ders 13.14) henüz hiçbir şeye dokunmadık ve `*this` eski değeriyle sağlam. Ders 13.1'deki `buyut`'un "başarısız işlem nesneyi bozmasın" kuralı.
2. **İçeriği kopyala.**
3. **Eski kaynağı bırak**, yenisini yerleştir.
4. **`*this` döndür**, ki `a = b = c` zincirlenebilsin (Ders 13.4).

`if (this != &o)` ise **kendine atamaya** karşı. `c = c` kimse bilerek yazmaz, ama `a[i] = a[j]` (i == j olduğunda) ya da iki referansın aynı nesneyi göstermesi gayet olası.

### Kendine atama neden tehlikeli

Sırayı ters yapan, "önce eskisini sil" diyen saf bir sürüm:

```cpp
// saf.cpp: kendine atamayi dusunmeyen kopya atama
#include <cstdio>
#include <cstring>
struct Dizgi {
    size_t uz; char *v;
    Dizgi(const char *s) : uz(std::strlen(s)), v(new char[uz + 1]) { std::memcpy(v, s, uz + 1); }
    ~Dizgi() { delete[] v; }
    Dizgi(const Dizgi &o) : uz(o.uz), v(new char[uz + 1]) { std::memcpy(v, o.v, uz + 1); }
    Dizgi &operator=(const Dizgi &o) {
        delete[] v;                          // o == *this ise o.v de gitti
        uz = o.uz;
        v = new char[uz + 1];
        std::memcpy(v, o.v, uz + 1);         // serbest birakilmis bellekten oku
        return *this;
    }
};
int main() {
    Dizgi a("merhaba");
    Dizgi &takma = a;
    a = takma;                               // dolayli kendine atama
    std::printf("%s\n", a.v);
}
```

```
$ clang++ -std=c++20 -g -fsanitize=address saf.cpp -o saf && ./saf
==33205==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x6020000000f8 ...
READ of size 9 at 0x6020000000f8 thread T0
    #1 0x000102dc7e08 in printf+0x5c (libclang_rt.asan_osx_dynamic.dylib:arm64+0x23e08)
    #2 0x0001025e8984 in main saf.cpp:21
0x6020000000f8 is located 0 bytes after 8-byte region [0x6020000000f0,0x6020000000f8)
allocated by thread T0 here:
    #1 0x0001025e8c08 in Dizgi::operator=(Dizgi const&) saf.cpp:12
```

Yorumda "serbest bırakılmış bellekten oku" yazdık, ama ASan başka bir şey söylüyor ve hata daha sinsi. `o` ile `*this` aynı nesne olduğu için `o.v` ile `v` **aynı değişken**. 12. satırda `v`'ye yeni tampon atanınca `o.v` da yeni tamponu gösteriyor. `memcpy`, yeni ve **başlatılmamış** tamponu kendi üstüne kopyalıyor. "merhaba" kayboldu, yerinde çöp var ve sonunda `'\0'` yok. `printf` 8 baytlık tamponun sonunu aşıp okumaya devam ediyor. Hata atamada yapıldı ama bir satır sonra, `printf`'te patladı: ASan olmadan program büyük olasılıkla çöp yazdırıp yoluna devam ederdi.

### Kopyala ve takas

İki kuralı (önce yeni kaynak, kendine atama) tek seferde çözen bir deyim var:

```cpp
// takas.cpp: kopyala-ve-takas ile kopya atama
#include <cstdio>
#include <cstring>
#include <utility>
class Dizgi {
public:
    Dizgi(const char *s = "") : uz_(std::strlen(s)), v_(new char[uz_ + 1]) { std::memcpy(v_, s, uz_ + 1); }
    ~Dizgi() { delete[] v_; }
    Dizgi(const Dizgi &o) : uz_(o.uz_), v_(new char[o.uz_ + 1]) { std::memcpy(v_, o.v_, uz_ + 1); }
    Dizgi &operator=(Dizgi o) {              // degerle al: kopya kurucu burada calisti
        takas(o);                            // o'nun tamponu artik bizim, bizimki o'nun
        return *this;
    }                                        // o yikilir ve eski tamponumuzu goturur
    void takas(Dizgi &o) noexcept { std::swap(uz_, o.uz_); std::swap(v_, o.v_); }
    const char *cstr() const { return v_; }
private:
    size_t uz_; char *v_;
};
int main() {
    Dizgi a("bir"), b("iki");
    a = b; b = b;
    std::printf("a = %s, b = %s\n", a.cstr(), b.cstr());
}
```

```
$ clang++ -std=c++20 -g -fsanitize=address takas.cpp -o takas && ./takas
a = iki, b = iki
```

Atama operatörü parametresini **değerle** alıyor: kopyayı çağıran tarafta kopya kurucu yapıyor. Sonra iki pointer'ı takas ediyoruz (hiçbir şey ayırmayan, başarısız olamayan bir işlem, bu yüzden `noexcept`). Fonksiyon bitince `o` yıkılıyor ve **bizim eski tamponumuzu** serbest bırakıyor. Kendine atamada da doğru: `b = b`, `b`'nin kopyasını alıp takas ediyor. Bedeli: kendine atamada bile bir kopya, ve hedefin tamponu zaten yeterince büyükse onu yeniden kullanma fırsatının kaybı. Ders 13.7'de bu deyim, taşıma ile birlikte daha da kullanışlı olacak.

---

## 3. Kopyalar nerede gizleniyor

Kopya kurucuyu sayan sürümle:

```cpp
#include <vector>
#include "dizgi.hpp"

static size_t say(Dizgi d) { return d.uzunluk(); }           // degerle: kopya
static size_t say_ref(const Dizgi &d) { return d.uzunluk(); } // referansla: kopya yok
static Dizgi yap(const char *s) { Dizgi d(s); d.buyuk_harf(); return d; }

#define DURUM(ne) std::printf("%-34s kopya=%d atama=%d\n", ne, Dizgi::kopya, Dizgi::atama)

int main() {
    Dizgi a("merhaba");
    Dizgi b = a;  b.buyuk_harf();
    std::printf("a = %s, b = %s, ayri tampon: %d\n", a.cstr(), b.cstr(), a.cstr() != b.cstr());
    DURUM("Dizgi b = a");
    Dizgi c; c = a;            DURUM("c = a");
    c = c;                     DURUM("c = c (kendine atama)");
    say(a);                    DURUM("say(a) degerle");
    say_ref(a);                DURUM("say_ref(a) referansla");
    Dizgi d = yap("donus");    DURUM("Dizgi d = yap(...)");
    std::printf("d = %s\n", d.cstr());

    Dizgi::kopya = 0;
    std::vector<Dizgi> v;
    for (int i = 0; i < 17; i++) v.push_back(a);
    std::printf("17 push_back: kopya=%d (kapasite %zu)\n", Dizgi::kopya, v.capacity());
}
```

```
$ clang++ -std=c++20 -g -fsanitize=address derin.cpp -o derin && ./derin
a = merhaba, b = MERHABA, ayri tampon: 1
Dizgi b = a                        kopya=1 atama=0
c = a                              kopya=1 atama=1
c = c (kendine atama)              kopya=1 atama=2
say(a) degerle                     kopya=2 atama=2
say_ref(a) referansla              kopya=2 atama=2
Dizgi d = yap(...)                 kopya=2 atama=2
d = DONUS
17 push_back: kopya=48 (kapasite 32)
```

ASan artık sessiz ve `a` ile `b` gerçekten ayrı. Sayılar:

- **`Dizgi b = a`** `=` işaretine rağmen atama değil, **kurma**: kopya kurucu. `c = a` ise var olan `c`'ye atama.
- **Değerle geçirme** bir kopya (bir `new`, bir `memcpy`, fonksiyon sonunda bir `delete[]`). `const &` ile geçirme sıfır kopya. C++'ta büyük nesneler bu yüzden `const &` ile geçiriliyor (Ders 13.3).
- **Değer döndürme kopya yapmadı.** `yap` içindeki yerel `d`, doğrudan çağıranın `d`'sinin yerinde kuruluyor: buna **dönüş değeri optimizasyonu** (RVO, NRVO) ya da genel adıyla **kopya atlama** (copy elision) deniyor. Derleyici, çağıranın yığın çerçevesindeki yeri gizli bir pointer olarak fonksiyona veriyor ve fonksiyon nesneyi orada kuruyor (Faz 7'deki çağrı kurallarında büyük bir struct'ın döndürülme biçimi).
- **17 `push_back`, 48 kopya.** 17'si elemanların kendisi. Kalan 31'i `std::vector`'ın büyürken yaptığı **yeniden yerleştirme**: kapasite 1, 2, 4, 8, 16, 32 diye büyürken her seferinde eski elemanlar yeni tampona kopyalanıyor: 1 + 2 + 4 + 8 + 16 = 31. Her biri bir `new[]`, bir `memcpy` ve eski kopya için bir `delete[]`. Oysa eski elemanlar hemen ardından yıkılacak: onları **kopyalamak yerine tamponlarını devralmak** yeterli olurdu. Ders 13.7'nin konusu tam olarak bu.

---

## 4. Üçün kuralı

Kopyalamayla ilgili bütün sorun, sınıfın elle yönettiği bir kaynaktan (`v_`) çıktı. Bu bir kurala dönüşüyor:

> **Üçün kuralı** (rule of three): bir sınıf **yıkıcı**, **kopya kurucu** ya da **kopya atama**'dan birini kendisi tanımlamak zorundaysa, büyük olasılıkla üçünü de tanımlamalı.

Mantığı: özel bir yıkıcı yazdıysan sınıf bir kaynağa sahip, ve derleyicinin ürettiği üye üye kopya o kaynağı paylaştıracak. Üç seçenek var:

1. **Derin kopya** (bu dersteki `Dizgi`): kopyalamak, kaynağı da kopyalamak demek.
2. **Kopyalamayı yasakla** (Ders 13.5'teki `Dosya`): `= delete`. Bir açık dosyayı "kopyalamak" anlamsız.
3. **Paylaşılan sahiplik**: kaynağı paylaş ama kaç nesnenin paylaştığını say, sonuncusu bıraksın (Ders 13.24'teki `shared_ptr`).

Kuralın öbür yüzü daha önemli: kaynağı **zaten doğru kopyalanan** üyelere bırakırsan hiçbir şey yazmana gerek yok.

```cpp
#include <string>
#include <cstdio>
struct Kisi { std::string ad; int yas; };     // hicbir ozel uye yazilmadi
int main() {
    Kisi a{"Ada", 36}, b = a;
    b.ad += " Lovelace";
    std::printf("a = %s, b = %s\n", a.ad.c_str(), b.ad.c_str());
}
```

```
$ clang++ -std=c++20 -g -fsanitize=address uretilen.cpp -o ur && ./ur
a = Ada, b = Ada Lovelace
```

`Kisi`'nin ürettirilen kopya kurucusu, üyeleri üye üye kopyalıyor, ve `std::string`'in kopya kurucusu **derin** kopya yapıyor (Ders 13.25'te kendimiz yazacağız). Kaynak yönetimini küçük, tek işi o olan sınıflara (string, vector, akıllı pointer) bırakıp geri kalan sınıfları onlardan kurmak, Ders 13.7'de adını koyacağımız **sıfırın kuralı**.

---

## Alıştırmalar

**1** – `dizgi.hpp`'deki `Dizgi`'ye `ekle(const char *)` ekle. Kopya atamayı, hedefin kapasitesi yeterliyse **yeniden ayırma yapmadan** kopyalayacak şekilde değiştir (kapasite alanı gerekecek). Kopyala-ve-takas bunu neden yapamaz?

**2** – Bir `Dizgi` dizisini (`Dizgi d[3]`) başka bir diziye kopyalamak için ne yazmak gerekiyor? `std::array<Dizgi, 3>` ile `a = b` ne yapar? Kaç kopya atama çağrılır?

**3** – Kopya kurucusu `explicit` olan bir sınıfı değerle bir fonksiyona geçirmeye çalış. Ne olur? Neden kopya kurucular neredeyse hiç `explicit` yapılmaz?

**4** – Ders 13.2'deki `Shape` hiyerarşisini düşün: bir `Shape` değişkenine bir `Circle` atarsan (`Shape s = c;` C++'ta) ne kopyalanır? Bu duruma neden "dilimleme" (slicing) deniyor? (Ders 13.9'da göreceğiz; şimdi tahmin et.)

**5** – `vector<Dizgi>`'nin 17 `push_back` için 48 kopya yapmasını, döngüden önce bir satır ekleyerek 17'ye indir.

<details>
<summary>Cevaplar</summary>

**1** – `if (this != &o) { if (o.uz_ + 1 <= kap_) { memcpy(v_, o.v_, o.uz_ + 1); uz_ = o.uz_; } else { /* yeni tampon, eskisini bırak */ } }`. Kopyala-ve-takas her zaman parametreyi kopya kurucuyla kurduğu için her zaman yeni bir tampon ayırıyor: hedefin var olan tamponunu kullanma fırsatı yok. `std::vector`'ın kopya ataması bu yüzden kopyala-ve-takas kullanmıyor.

**2** – C dizileri atanamaz (`d2 = d1` derlenmez); bir döngüyle elemanları tek tek atamak ya da `std::copy` gerekiyor. `std::array<Dizgi, 3>` bir struct içine sarılmış bir dizi olduğu için derleyicinin ürettiği atama, elemanların atamasını çağırıyor: 3 kopya atama.

**3** – `explicit Dizgi(const Dizgi &)` varsa, değerle geçirme (`say(a)`) ve `Dizgi b = a;` "no matching constructor" hatası verir: bunlar **örtük** kopyalama. Yalnızca `Dizgi b(a);` çalışır. Değer anlamına sahip bir tipin kopyalanabilmesi o kadar temel bir beklenti ki (`vector`, `return`, değerle parametre) explicit kopya kurucu tipi neredeyse kullanılamaz hale getiriyor.

**4** – Yalnızca `Circle`'ın içindeki `Shape` parçası (vptr hariç, Ders 13.10) kopyalanıyor; `r` alanı kesilip atılıyor. Nesne, türetilmiş tipin "dilimi" haline geliyor. Çok biçimli nesneler bu yüzden değerle değil pointer ya da referansla tutuluyor.

**5** – `v.reserve(17);` Kapasite baştan ayrıldığı için yeniden yerleştirme yok: yalnızca 17 kopya. Ders 13.7'de, bir taşıma kurucusu ekleyince `reserve` olmadan da yeniden yerleştirmenin kopyasız olduğunu göreceğiz.

</details>

---

## Kaynaklar

- Scott Meyers, *Effective C++* (3. baskı), Madde 5 ("Know what functions C++ silently writes and calls"), 6, 11 ("Handle assignment to self in operator=") ve 12 ("Copy all parts of an object").
- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 6.2 ("Copy and Move").
- Herb Sutter, *Exceptional C++*, Madde 38–41 (kopya atama ve istisna güvenliği).
- Marshall Cline, "C++ FAQ", "Assignment Operators" bölümü (isocpp.org/wiki/faq/assignment-operators).
- ISO/IEC 14882:2020, §11.4.5.3 (kopya kurucu), §11.4.6 (kopya atama), §11.10.6 (kopya atlama).

**Sıradaki ders:** Taşıma semantiği. lvalue ve rvalue, kaynağı kopyalamak yerine çalan taşıma kurucusu, `std::move`'un aslında hiçbir şeyi taşımadığı, ve 48 kopyanın 17'ye inmesi.
