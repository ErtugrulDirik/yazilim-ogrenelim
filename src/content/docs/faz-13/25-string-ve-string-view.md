---
title: "13.25 string ve string_view"
description: "std::string'in 24 baytına bakmak: 22 karaktere kadar hiç heap ayırması yapmayan küçük string optimizasyonu (SSO), 23. karakterde ilk new ve kapasitenin 31'e çıkması, 'derleyici-optimizasyon'un ham baytlarında karakterler, sonlandırıcı ve son bayttaki uzunluk; string_view'ün 16 baytlık sahip olmayan (pointer, uzunluk) çifti, const string& parametresine bir sabit verince yapılan gizli ayırma ve 1M çağrıda 40 ms ile 13 ms; bir satırı kopyasız kelimelere bölmek; geçici bir string'e bakan string_view'ün -Wdangling-gsl uyarısı ve heap-use-after-free; SSO'lu bir Metin sınıfını sıfırdan yazmak, ilk sürümde etiket baytının kapasitenin en yüksek baytını bozduğu hatanın ASan ile bulunması, ve 200000 rastgele işlemde std::string ile karşılaştırma."
---

C'de bir string, `'\0'` ile biten bir `char` dizisiydi, ve Faz 4'ün koca bir bölümünü `strlen`, `strcpy`, `strcat` gibi fonksiyonları sıfırdan yazmaya ve onların tuzaklarını (tampon taşması, unutulan sonlandırıcı, sahiplik) öğrenmeye harcadık. Ders 13.1'deki `Dizgi`, bu sorunları bir sınıfın içine kapatmanın ilk denemesiydi. `std::string` aynı fikrin endüstriyel hali, ve içinde Ders 13.1'de aklımıza gelmeyen bir hile var. Bu derste o hileye, onun kardeşi `std::string_view`'e bakıp ikisini birleştiren bir sınıfı sıfırdan yazıyoruz.

---

## 1. `std::string`'in içi

```cpp
// sso.cpp: std::string'in kucuk string optimizasyonu
#include <cstdio>
#include <cstdlib>
#include <new>
#include <string>
#include <string_view>

static int yeni = 0;
void *operator new(size_t n) { yeni++; if (void *p = std::malloc(n)) return p; throw std::bad_alloc(); }
void operator delete(void *p) noexcept { std::free(p); }
void operator delete(void *p, size_t) noexcept { std::free(p); }

int main() {
    std::printf("sizeof(std::string) = %zu, sizeof(std::string_view) = %zu\n", sizeof(std::string), sizeof(std::string_view));
    std::printf("bos string kapasitesi = %zu\n\n", std::string().capacity());
    std::printf("%4s %6s %9s %s\n", "uzun", "new", "kapasite", "veri nerede");
    for (int n : {0, 1, 15, 22, 23, 24, 40, 100}) {
        yeni = 0;
        std::string s(n, 'x');
        const char *d = s.data();
        bool icinde = d >= (const char *)&s && d < (const char *)&s + sizeof s;
        std::printf("%4d %6d %9zu %s\n", n, yeni, s.capacity(), icinde ? "nesnenin icinde (SSO)" : "heap'te");
    }
    // 22 karakterlik bir string'in ham baytlari
    std::string k = "derleyici-optimizasyon";
    const unsigned char *b = reinterpret_cast<const unsigned char *>(&k);
    std::printf("\n\"%s\" (%zu karakter) nesnenin 24 bayti:\n  ", k.c_str(), k.size());
    for (size_t i = 0; i < sizeof k; i++) std::printf("%02x ", b[i]);
    std::printf("\n");
}
```

```
$ clang++ -std=c++20 -O2 sso.cpp -o sso && ./sso
sizeof(std::string) = 24, sizeof(std::string_view) = 16
bos string kapasitesi = 22

uzun    new  kapasite veri nerede
   0      0        22 nesnenin icinde (SSO)
   1      0        22 nesnenin icinde (SSO)
  15      0        22 nesnenin icinde (SSO)
  22      0        22 nesnenin icinde (SSO)
  23      1        31 heap'te
  24      1        31 heap'te
  40      1        47 heap'te
 100      1       111 heap'te

"derleyici-optimizasyon" (22 karakter) nesnenin 24 bayti:
  64 65 72 6c 65 79 69 63 69 2d 6f 70 74 69 6d 69 7a 61 73 79 6f 6e 00 16
```

`std::string` 24 bayt: Ders 13.1'deki `Dizgi`'nin üç alanı (`char *`, uzunluk, kapasite) kadar. Ama boş bir string'in kapasitesi 0 değil **22**, ve 22 karaktere kadar **hiç** `new` yapılmıyor. Veri, `data()`'nın gösterdiği yer, nesnenin **kendi 24 baytının içinde**.

Bu **küçük string optimizasyonu** (SSO, small string optimization). Fikir: kısa bir string için heap'te bir tampon ayırıp onu gösteren bir pointer, bir uzunluk ve bir kapasite tutmak yerine, aynı 24 baytı **karakterlerin kendisi** için kullan. Ham baytlar bunu gösteriyor:

```
64 65 72 6c 65 79 69 63 69 2d 6f 70 74 69 6d 69 7a 61 73 79 6f 6e  00  16
 d  e  r  l  e  y  i  c  i  -  o  p  t  i  m  i  z  a  s  y  o  n  \0  22
|<------------------------ 22 karakter ------------------------->|     |
                                                         sonlandirici  uzunluk
```

İlk 22 bayt karakterler, 23. bayt `'\0'` (`c_str()` her zaman geçerli bir C string'i döndürmeli), ve son bayt **uzunluk**: `0x16` = 22. Bu son baytın en yüksek biti aynı zamanda bir **etiket**: 0 ise kısa mod, 1 ise uzun mod (o zaman 24 bayt `{pointer, uzunluk, kapasite}` olarak okunuyor). Aynı bellek, iki farklı yorum: Ders 4.27'deki **etiketli birleşim** (tagged union).

23 karakterle string kısa moda sığmıyor ve heap'e geçiyor: ilk ayırma 32 bayt (`malloc`'un boyut sınıfı, Ders 13.22), kapasite 31 (+1 sonlandırıcı). Sonrasında kapasite 16'nın katlarına yuvarlanarak büyüyor.

Neden bu kadar önemli? Gerçek programlarda string'lerin çok büyük kısmı kısa: değişken adları, anahtar sözcükler, dosya uzantıları, JSON anahtarları. Bir derleyicinin sembol tablosu, bir ayrıştırıcının token'ları, bir `std::map<std::string, ...>`'in anahtarları: hepsi SSO sayesinde ayırmasız. Bir `std::vector<std::string>`'i büyütürken (Ders 13.7) kısa string'lerin taşınması 24 baytı kopyalamaktan ibaret, ve Ders 13.23'teki `std::function`'ın küçük nesne optimizasyonu da aynı fikrin kardeşi.

Kapasite 22, libc++'a özgü. libstdc++'ta `sizeof(std::string)` 32 ve SSO kapasitesi 15; MSVC'de de 32 bayt ve 15 karakter. Ayrıntı farklı, fikir aynı.

---

## 2. `std::string_view`

Bir fonksiyon bir string'i yalnızca **okuyacaksa**, ne almalı? Ders 13.3'teki kural `const std::string &` diyordu: kopyalama yok. Ama bir tuzak var:

```cpp
// gorunum.cpp: string_view -- sahip olmayan bir (pointer, uzunluk) cifti
#include <chrono>
#include <cstdio>
#include <cstdlib>
#include <new>
#include <string>
#include <string_view>
#include <vector>

static int yeni = 0;
void *operator new(size_t n) { yeni++; if (void *p = std::malloc(n)) return p; throw std::bad_alloc(); }
void operator delete(void *p) noexcept { std::free(p); }
void operator delete(void *p, size_t) noexcept { std::free(p); }

static size_t say_ref(const std::string &s, char c) { size_t n = 0; for (char x : s) n += x == c; return n; }
static size_t say_view(std::string_view s, char c) { size_t n = 0; for (char x : s) n += x == c; return n; }

// bir satiri kelimelere bol: hic kopya yok, her parca kaynak metne bakan bir gorunum
static std::vector<std::string_view> bol(std::string_view s) {
    std::vector<std::string_view> p;
    while (!s.empty()) {
        size_t i = s.find_first_not_of(' ');
        if (i == s.npos) break;
        s.remove_prefix(i);
        size_t j = s.find(' ');
        p.push_back(s.substr(0, j));
        s.remove_prefix(j == s.npos ? s.size() : j);
    }
    return p;
}

int main() {
    const char *uzun = "bu metin otuz iki karakterden uzun oldugu icin SSO'ya sigmaz";
    yeni = 0; size_t a = say_ref(uzun, 'i');  std::printf("const string& ile: %zu 'i', %d new\n", a, yeni);
    yeni = 0; size_t b = say_view(uzun, 'i'); std::printf("string_view ile:   %zu 'i', %d new\n", b, yeni);

    std::string satir = "  int   ana ( void )  {  return 0 ; }";
    yeni = 0;
    auto kelimeler = bol(satir);
    std::printf("%zu parca (%d new, yalnizca vector'un kendisi):", kelimeler.size(), yeni);
    for (auto k : kelimeler) std::printf(" [%.*s]", (int)k.size(), k.data());
    std::printf("\n  ilk parca satirin icini gosteriyor: %d\n", kelimeler[0].data() == satir.data() + 2);

    const char *volatile kaynak = uzun;              // derleyici dongu disina tasimasin
    double t1 = 1e18, t2 = 1e18;
    for (int k = 0; k < 5; k++) {
        auto t0 = std::chrono::steady_clock::now(); size_t n = 0;
        for (int i = 0; i < 1000000; i++) n += say_ref(kaynak, 'i');
        t1 = std::min(t1, std::chrono::duration<double, std::milli>(std::chrono::steady_clock::now() - t0).count());
        t0 = std::chrono::steady_clock::now();
        for (int i = 0; i < 1000000; i++) n += say_view(kaynak, 'i');
        t2 = std::min(t2, std::chrono::duration<double, std::milli>(std::chrono::steady_clock::now() - t0).count());
        if (n == 1) std::puts("");
    }
    std::printf("1M cagri: const string& %.1f ms, string_view %.1f ms\n", t1, t2);
}
```

```
$ clang++ -std=c++20 -Wall -O2 gorunum.cpp -o gr && ./gr
const string& ile: 6 'i', 1 new
string_view ile:   6 'i', 0 new
10 parca (5 new, yalnizca vector'un kendisi): [int] [ana] [(] [void] [)] [{] [return] [0] [;] [}]
  ilk parca satirin icini gosteriyor: 1
1M cagri: const string& 40.0 ms, string_view 13.0 ms
```

`say_ref(uzun, 'i')` bir `const char *` veriyor, ama parametre `const std::string &`. Derleyici, dönüştüren kurucuyla (Ders 13.5) **geçici bir `std::string`** kuruyor: metin 22 karakterden uzun olduğu için bir `new` ve bütün karakterlerin kopyası. Yalnızca okumak için. 1M çağrıda 40 ms'nin çoğu bu ayırma ve kopya.

`std::string_view` (C++17), bir string'in **sahibi olmayan** bir görünümü: yalnızca bir `const char *` ve bir uzunluk, 16 bayt. Bir `std::string`'den, bir `const char *`'tan ya da bir dizinin herhangi bir parçasından **kopyasız** kuruluyor. `say_view` hiçbir şey ayırmadı ve 3 kat hızlı (kalan süre, `const char *`'ın uzunluğunu bulmak için `strlen` ve sayma döngüsü).

`bol` fonksiyonu, bir satırı token'lara ayıran bir lexer'ın (Faz 15) en basit hali, ve hiç string kopyalamıyor: her parça, kaynak satırın **içini** gösteren bir görünüm (ilk parçanın `data()`'sı, `satir.data() + 2`). `remove_prefix` ve `substr`, Ders 4.20'deki `strtok`'un string'i değiştirmeyen, `'\0'` yazmayan hali: yalnızca pointer'ı ve uzunluğu ayarlıyor. Tek ayırmalar vektörün kendi büyümesi.

İki not:

- **`string_view` sonlandırıcı garantisi vermiyor.** Bir parçanın sonunda `'\0'` yok (`"int"` görünümü, satırın ortasında). `printf("%s", v.data())` yanlış: satırın geri kalanını da yazar. Bu yüzden yukarıda `%.*s` ile uzunluğu açıkça verdik. Bir C API'si `'\0'` ile biten bir string istiyorsa `std::string(v).c_str()`.
- **Değerle geçirilir.** 16 bayt, iki yazmaç: `const std::string_view &` almak gereksiz bir dolaylılık.

### Sarkan görünüm

`string_view` bir sahip değil, Ders 13.24'teki ham pointer gibi bir **gözlemci**, ve ham pointer'ın bütün tehlikesini taşıyor:

```cpp
// sarkan.cpp: gecici bir string'e bakan string_view
#include <cstdio>
#include <string>
#include <string_view>
static std::string ad_yap(int i) { return "dugum_numarasi_" + std::to_string(i) + "_uzun_bir_ad"; }
int main() {
    std::string_view v = ad_yap(7);              // gecici string satir sonunda yikiliyor
    std::printf("%.*s\n", (int)v.size(), v.data());
}
```

```
$ clang++ -std=c++20 -Wall -O1 -g -fsanitize=address sarkan.cpp -o sk && ./sk
sarkan.cpp:7:26: warning: object backing the pointer will be destroyed at the end of the full-expression [-Wdangling-gsl]
==35512==ERROR: AddressSanitizer: heap-use-after-free on address 0x604000000410 ...
    #5 0x000104a98b74 in main sarkan.cpp:8
freed by thread T0 here:
    #7 0x000104a98b54 in main sarkan.cpp:7
```

`ad_yap`'ın döndürdüğü geçici `std::string`, 7. satırın sonunda yıkılıyor (Ders 13.5), ve `v` yıkılmış tamponunu gösteriyor. Clang bu kalıbı tanıyıp uyardı (`-Wdangling-gsl`, varsayılan olarak açık), ve ASan 8. satırda yakaladı. Ders 13.6, Alıştırma 2'deki `const &` ile geçicinin ömrünü uzatma kuralı burada **çalışmıyor**: `string_view` bir referans değil, bir değer. Kural: `string_view`'ü **parametre** olarak kullan (çağıranın string'i çağrı süresince yaşıyor), dönüş değeri ya da üye olarak kullanırken neye baktığından emin ol.

---

## 3. Sıfırdan SSO'lu bir string

Şimdi Ders 13.1'deki `Dizgi`'yi, libc++'ınkine benzer bir küçük string optimizasyonuyla yeniden yazalım:

```cpp
// metin.hpp: kucuk string optimizasyonlu, sifirdan bir string (24 bayt, 22 karaktere kadar heap yok)
#pragma once
#include <cstddef>
#include <cstring>
#include <string_view>
#include <utility>

class Metin {
    static constexpr size_t SSO = 22;                     // 22 karakter + '\0' + 1 bayt etiket = 24
    struct Uzun { char *v; size_t uz; size_t kap; };      // heap: 24 bayt
    union {
        Uzun uzun_;
        char kisa_[24];                                   // kisa_[23]: kalan yer (SSO) ya da 0xFF (uzun)
    };
    bool uzun_mu() const { return (unsigned char)kisa_[23] == 0xFF; }
    void kisa_uz(size_t n) { kisa_[23] = char(SSO - n); kisa_[n] = '\0'; }   // kalan yer: dolunca 0 = '\0' de olur
public:
    Metin() { kisa_uz(0); }
    Metin(std::string_view s) {
        if (s.size() <= SSO) { std::memcpy(kisa_, s.data(), s.size()); kisa_uz(s.size()); }
        else {
            char *p = new char[s.size() + 1];
            std::memcpy(p, s.data(), s.size()); p[s.size()] = '\0';
            uzun_ = {p, s.size(), s.size()};
            kisa_[23] = char(0xFF);                       // etiket: Uzun'un kap alaninin en yuksek bayti
        }
    }
    Metin(const char *s) : Metin(std::string_view(s)) {}
    ~Metin() { if (uzun_mu()) delete[] uzun_.v; }
    Metin(const Metin &o) : Metin(o.gorunum()) {}
    Metin(Metin &&o) noexcept { std::memcpy((void *)this, &o, sizeof *this); o.kisa_uz(0); }   // 24 bayti al, kaynagi bosalt
    Metin &operator=(Metin o) noexcept { char t[24]; std::memcpy(t, (void *)this, 24); std::memcpy((void *)this, &o, 24); std::memcpy((void *)&o, t, 24); return *this; }

    size_t size() const { return uzun_mu() ? uzun_.uz : SSO - (unsigned char)kisa_[23]; }
    static constexpr size_t KAP_MASKE = ~size_t(0) >> 8;   // kap'in en yuksek bayti etiketle paylasiliyor
    size_t capacity() const { return uzun_mu() ? (uzun_.kap & KAP_MASKE) : SSO; }
    const char *c_str() const { return uzun_mu() ? uzun_.v : kisa_; }
    std::string_view gorunum() const { return {c_str(), size()}; }
    Metin &operator+=(std::string_view s) {
        size_t n = size(), m = n + s.size();
        if (m <= capacity()) {                              // yer var: yerinde ekle
            char *d = uzun_mu() ? uzun_.v : kisa_;
            std::memmove(d + n, s.data(), s.size());
            if (uzun_mu()) { uzun_.uz = m; d[m] = '\0'; } else kisa_uz(m);
            return *this;
        }
        size_t kap = capacity() * 2 > m ? capacity() * 2 : m;    // ikiye katla (Ders 4.24)
        char *p = new char[kap + 1];
        std::memcpy(p, c_str(), n); std::memcpy(p + n, s.data(), s.size()); p[m] = '\0';
        if (uzun_mu()) delete[] uzun_.v;
        uzun_ = {p, m, kap};
        kisa_[23] = char(0xFF);
        return *this;
    }
    friend bool operator==(const Metin &a, const Metin &b) { return a.gorunum() == b.gorunum(); }
};
static_assert(sizeof(Metin) == 24);
```

Düzen:

```
kisa mod:  [ c0 c1 c2 ... c21 | c22 | etiket ]     etiket = 22 - uzunluk  (0..22)
uzun mod:  [ v (8 bayt) | uz (8 bayt) | kap (7 bayt) | 0xFF ]
```

- **Etiket, kalan yer.** Kısa modda son bayt `22 - uzunluk`: tam 22 karakterlik bir string'de **0**, yani aynı zamanda bir `'\0'`. Hile, Andrei Alexandrescu'nun `fbstring`'inden: dolu bir kısa string'de son bayt hem etiket hem sonlandırıcı, ve 23 baytlık alanın **hepsi** karakterler için kullanılabiliyor (burada sonlandırıcıyı ayrıca yazdığımız için 22 karakter).
- **Uzun modda 0xFF.** Kısa modda etiket en fazla 22 olduğu için 0xFF hiç çakışmıyor.
- **Taşıma, 24 baytı kopyalamak.** Hangi modda olursa olsun, nesnenin bütün durumu bu 24 bayt. Taşıma kurucusu onları kopyalayıp kaynağı boş bir kısa string yapıyor, atama da kopyala-ve-takas (Ders 13.6) ile 24 baytı yer değiştiriyor. (Clang, `memcpy`'yi önemsiz olmayan bir sınıfa uygulamayı `-Wnontrivial-memcall` ile uyarıyor; `(void *)` dönüşümü "biliyorum" demek.)

### İlk sürümdeki hata

Bu kodu doğrulamak için `std::string`'i kâhin olarak kullanan rastgele bir sınama yazdık: sekiz çift `Metin`/`std::string` üzerinde aynı rastgele işlemleri (kurma, ekleme, kopyalama, taşıma, boşaltma) uygulayıp her adımda karşılaştırıyor:

```cpp
// metin_sina.cpp: Metin'i std::string ile ayni rastgele islemlerden gecirip karsilastir
#include <cstdio>
#include <random>
#include <string>
#include <vector>
#include "metin.hpp"

int main() {
    std::mt19937 r(25);
    std::vector<Metin> m(8);
    std::vector<std::string> s(8);
    long hata = 0;
    for (int adim = 0; adim < 200000; adim++) {
        int i = r() % 8, j = r() % 8;
        switch (r() % 5) {
        case 0: { std::string t(r() % 40, char('a' + r() % 26)); m[i] = Metin(t); s[i] = t; break; }
        case 1: { std::string t(r() % 12, char('A' + r() % 26)); m[i] += t; s[i] += t; break; }
        case 2: m[i] = m[j]; s[i] = s[j]; break;                                    // kopya
        case 3: if (i != j) { m[i] = std::move(m[j]); s[i] = std::move(s[j]); s[j].clear(); } break; // tasima
        case 4: if (s[i].size() > 300) { m[i] = Metin(); s[i].clear(); } break;
        }
        if (m[i].gorunum() != s[i] || m[j].gorunum() != s[j] || m[i].c_str()[m[i].size()] != '\0') hata++;
    }
    Metin k("kisa"), u("bu metin yirmi iki karakterden uzun");
    std::printf("sizeof(Metin) = %zu; \"%s\" kapasite %zu (SSO), \"%s\" kapasite %zu (heap)\n",
                sizeof(Metin), k.c_str(), k.capacity(), u.c_str(), u.capacity());
    std::printf("200000 rastgele islem, %ld uyusmazlik\n", hata);
}
```

`capacity()`'nin ilk sürümü şuydu: `return uzun_mu() ? uzun_.kap : SSO;`. ASan ilk çalıştırmada durdurdu:

```
$ clang++ -std=c++20 -O1 -g -fsanitize=address,undefined metin_sina.cpp -o ms && ./ms     # ilk surum
==35549==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x604000000476 ...
WRITE of size 9 at 0x604000000476 thread T0
    #0 0x000100c0e870 in __asan_memmove+0x3fc
    #1 0x0001005d2cd4 in Metin::operator+=(std::__1::basic_string_view<char, std::__1::char_traits<char>>) metin.hpp:42
    #2 0x0001005d1448 in main metin_sina.cpp:17
0x604000000476 is located 0 bytes after 38-byte region [0x604000000450,0x604000000476)
allocated by thread T0 here:
    #1 0x0001005d5700 in Metin::Metin(std::__1::basic_string_view<char, std::__1::char_traits<char>>) metin.hpp:22
```

38 baytlık bir tampona (37 karakter + `'\0'`), `+=`'nin "yer var, yerinde ekle" dalı 9 bayt yazmaya çalıştı. Neden "yer var" sandı? Etiket baytı `kisa_[23]`, birleşimde `uzun_`'un 23. baytıyla aynı yer, yani little-endian `kap` alanının **en yüksek baytı**. 0xFF yazınca `kap` = 37 olmaktan çıktı, `0xFF00000000000025` oldu. `capacity()` bu dev sayıyı döndürdü ve her ekleme "yer var" dalına girdi. Düzeltme, kapasiteyi okurken o baytı maskelemek (`KAP_MASKE`): kapasite artık en fazla $2^{56} - 1$ olabilir, ki hiçbir gerçek string için sınır değil. libc++'ın bu platformdaki düzeni de etiketi kapasite alanının en yüksek bitine koyuyor ve kapasiteyi okurken o biti maskeliyor: bizim düzeltmemizin aynısı, bir bayt yerine tek bitle. (libc++'ın diğer düzeninde etiket kapasitenin en **düşük** biti ve kapasite hep çift tutuluyor.)

Hata, Ders 13.1'deki değişmez fikrinin bir örneği: "uzun modda `kap` gerçek kapasitedir" değişmezini, başka bir alanın (etiketin) yazılması gizlice bozuyordu. Düzeltmeden sonra:

```
$ clang++ -std=c++20 -Wall -O1 -g -fsanitize=address,undefined metin_sina.cpp -o ms && ASAN_OPTIONS=detect_leaks=1 ./ms
sizeof(Metin) = 24; "kisa" kapasite 22 (SSO), "bu metin yirmi iki karakterden uzun" kapasite 35 (heap)
200000 rastgele islem, 0 uyusmazlik
```

Sınamanın kendisinde de bir hata vardı: ilk sürümde `i == j` iken `m[i] = std::move(m[i])` ve ardından `s[j].clear()` yapılıyordu. `Metin` kendine taşımada değerini koruyordu (kopyala-ve-takas sayesinde), ama sınama `s[i]`'yi temizlediği için 14 575 "uyuşmazlık" raporladı. Kâhinle karşılaştırma yalnızca iki tarafa **aynı** işlemi uyguladığında anlamlı; kendine taşımanın sonucu standart tarafından belirlenmediği için (Ders 13.7, Alıştırma 2) o durumu sınamadan çıkardık.

Bir dürüstlük notu: bir birleşimin bir üyesini yazıp diğerini okumak (`uzun_`'u yazıp `kisa_[23]`'ü okumak) C'de tanımlı, C++'ta değil (Ders 4.27). Gerçek kütüphaneler bunu derleyicinin garantisine ya da `memcpy` ile okumaya dayanarak yapıyor. Eğitim amaçlı bu sürümde Clang'ın bilinen davranışına güvendik; üretim kodunda `std::bit_cast` ya da `memcpy` ile etiketi okumak daha doğru (Alıştırma 3).

---

## Alıştırmalar

**1** – `Metin`'e `reserve(n)`, `push_back(char)` ve `operator[]` ekle. Rastgele sınamaya bu işlemleri de kat. Kısa moddan uzun moda geçişin (22 → 23 karakter) ve `reserve`'ün kısa bir string'i uzun moda zorlamasının doğru çalıştığını doğrula.

**2** – Kısa moddaki sınır neden 22 değil de 23 olabilir? Sonlandırıcıyı ayrıca yazmayıp son baytın "kalan yer" etiketinin 0 olduğunda `'\0'` görevi gördüğü fbstring hilesini tam uygula. `c_str()`'nin her zaman `'\0'` ile bitmesi değişmezini nasıl korursun?

**3** – Etiketi `kisa_[23]` yerine `std::memcpy` ile okuyan bir `uzun_mu()` yaz (birleşim üyesi okumadan). Derleyici aynı tek bayt okumayı üretiyor mu? `-S` ile karşılaştır.

**4** – `std::string_view`'ü bir `std::map`'in anahtarı olarak kullanmak ne zaman güvenli? Bir lexer, kaynak dosyayı belleğe okuyup token'ları `string_view` olarak tutuyorsa, sembol tablosu (Ders 8.16) anahtarları `string_view` olabilir mi? Kaynak tamponu ne zamana kadar yaşamalı?

**5** – `std::string` yerine `Metin`'i Ders 13.22'deki gibi bir `std::unordered_map<std::string, int>`'te kullanmak için ne gerekiyor (`std::hash` özelleştirmesi, `operator==`)? 1M kısa kelime için iki sürümün ekleme süresini karşılaştır. SSO kapasitesinin 22 yerine 15 olması (libstdc++) bu ölçümü nasıl etkiler?

<details>
<summary>Cevaplar</summary>

**1** – `push_back(c)`: `char t[1] = {c}; *this += std::string_view(t, 1);`. `reserve(n)`: `n > capacity()` ise yeni tampon ayır, içeriği kopyala, eski tamponu (uzunsa) bırak, `kap = n`. `operator[](i)`: `const_cast<char *>(c_str())[i]` (const olmayan sürüm için). 22. karakterden 23.'ye geçişte `+=` yeni yol `capacity() * 2 = 44` kapasiteli bir tampon ayırıyor.

**2** – Son baytı hem etiket hem sonlandırıcı kullanmak: kısa modda etiket = 23 − uzunluk; 23 karakterlik string'de 0, yani `kisa_[23] == '\0'` ve karakterler `kisa_[0..22]`. Uzunluk 23'ten küçükse `kisa_[uzunluk] = '\0'` ayrıca yazılıyor. `c_str()`, kısa modda her zaman `'\0'` ile bitiyor: ya ayrıca yazılan sonlandırıcıyla ya da etiketin kendisiyle. Etiketin uzun mod değeri (0xFF ya da en düşük bit) bu aralıkla çakışmamalı.

**3** – `unsigned char t; std::memcpy(&t, reinterpret_cast<const char *>(this) + 23, 1); return t == 0xFF;`. Derleyici `memcpy`'yi tek bir `ldrb` yüklemesine indiriyor: aynı kod, ama artık tanımlı davranış. C++'ta tip punning'in doğru yolu bu (ya da `std::bit_cast`, Ders 13.13).

**4** – `string_view` anahtarlar, gösterdikleri karakterler **map'ten uzun yaşadığı** sürece güvenli. Kaynak dosyanın tamamını bir `std::string`'e (ya da `mmap` ile belleğe, Ders 10.7) okuyan bir derleyici, bu tamponu derleme bitene kadar tutuyorsa, token'lar ve sembol tablosu anahtarları kopyasız `string_view` olabilir. Clang tam olarak böyle yapıyor (kaynak tamponları `SourceManager`'da, `StringRef` = `string_view`'ün LLVM'deki atası). Makro genişletmesi gibi kaynakta olmayan metinler için ayrı bir arena (Ders 8.21) gerekiyor.

**5** – `template <> struct std::hash<Metin> { size_t operator()(const Metin &m) const noexcept { return std::hash<std::string_view>{}(m.gorunum()); } };` ve zaten var olan `operator==`. Ölçüm senin. Kısa kelimelerin çoğu 15 karakterden kısa olduğu için 22 ile 15 arasındaki fark küçük; 16–22 karakterlik tanımlayıcıların çok olduğu bir kod tabanında (C++'ın uzun adları) libc++'ın düzeni daha az ayırma yapıyor.

</details>

---

## Kaynaklar

- Nicolai M. Josuttis, *C++17: The Complete Guide*, Bölüm 19 (`std::string_view`, ömür tuzakları dahil).
- Andrei Alexandrescu, "fbstring" (Facebook Folly kütüphanesi, `folly/FBString.h`) ve CppCon 2016 "Small Object Optimization" konuşmaları.
- Raymond Chen, "Inside STL: The string", *The Old New Thing*, 2024 (libc++, libstdc++ ve MSVC'deki üç farklı SSO düzeni).
- libc++ kaynak kodu: `include/string` (`__short`, `__long`, `__is_long()`).
- Scott Meyers, *Effective STL*, Madde 15 ("Be aware of variations in string implementations").

**Sıradaki ders:** variant, optional, any. Ders 4.27'deki etiketli birleşimin tip güvenli hali, "belki bir değer", her şeyi tutabilen bir kutu, ve bir AST düğümünü kalıtım olmadan temsil etmek.
