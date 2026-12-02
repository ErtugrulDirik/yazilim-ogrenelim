---
title: "13.7 Taşıma semantiği"
description: "Yakında yok olacak bir nesneyi kopyalamak yerine kaynağını devralmak: lvalue ve rvalue, rvalue referansı (&&) ve aşırı yükleme ile hangi sürümün seçildiği; adı olan her şeyin lvalue olduğu; std::move'un yalnızca bir tip dönüşümü olduğu ve arm64'te tek bir ret'e derlendiği; taşıma kurucusu ve taşıma ataması, taşınmış nesnenin 'boş ama geçerli' durumu; 17 push_back'te 48 kopyanın 17 kopya + 31 taşımaya, geçicilerle 0 kopyaya inmesi; noexcept unutulunca vector'ün yine kopyaladığı ve 1M elemanda sürenin iki katına çıktığı; emplace_back; beşin ve sıfırın kuralı."
---

Ders 13.6'nın sonunda şu sayıyı gördük: `std::vector<Dizgi>`'ye 17 eleman eklemek 48 kopya yapıyordu. 31'i vektör büyürken eski elemanları yeni tampona taşımak içindi: her biri bir `new[]`, bir `memcpy`, ve hemen ardından eski elemanın yıkıcısında bir `delete[]`. Eski eleman bir daha kullanılmayacaksa, tamponunu **kopyalamak** yerine **devralmak** yetmez miydi? Pointer'ı al, eskisini boşalt. Üç atama, sıfır ayırma.

Sorun şu: bir nesnenin "bir daha kullanılmayacağını" derleyici nereden bilecek? C++11'in cevabı **değer kategorileri** ve **rvalue referansları**.

---

## 1. lvalue ve rvalue

C'den beri her ifadenin bir değer kategorisi var (Ders 3'teki "atamanın sol tarafı" kuralı). Kabaca:

- **lvalue**: adı ya da kalıcı bir adresi olan ifade. `s`, `v[i]`, `*p`. Sonradan yine başvurulabilir.
- **rvalue**: geçici bir değer. `std::string("gecici")`, `s + "x"`, bir fonksiyonun değerle döndürdüğü sonuç. İfade bitince yok olacak, başka kimse ona başvuramaz.

İkinci gruptaki nesneler tam aradığımız şey: kaynakları çalınabilir, çünkü sahibi birazdan zaten ölecek. C++11, yalnızca rvalue'lara bağlanan yeni bir referans türü getirdi: **rvalue referansı**, `T &&`. Üç aşırı yüklemeyle hangisinin seçildiğine bakalım:

```cpp
// kategori.cpp: hangi asiri yukleme seciliyor?
#include <cstdio>
#include <utility>
#include <string>
void f(std::string &)        { std::puts("  f(string &)        lvalue"); }
void f(const std::string &)  { std::puts("  f(const string &)  const lvalue"); }
void f(std::string &&)       { std::puts("  f(string &&)       rvalue"); }

void ilet(std::string &&r) {
    std::puts("ilet icinde r:");
    f(r);                     // adi olan her sey lvalue
    f(std::move(r));          // yeniden rvalue yap
}
int main() {
    std::string s = "abc";
    const std::string k = "sabit";
    f(s);
    f(k);
    f(std::string("gecici"));
    f(s + "x");
    f(std::move(s));
    f(std::move(k));          // const rvalue: && baglanamaz
    ilet(std::string("t"));
}
```

```
$ clang++ -std=c++20 kategori.cpp -o kat && ./kat
  f(string &)        lvalue
  f(const string &)  const lvalue
  f(string &&)       rvalue
  f(string &&)       rvalue
  f(string &&)       rvalue
  f(const string &)  const lvalue
ilet icinde r:
  f(string &)        lvalue
  f(string &&)       rvalue
```

Satır satır:

- `s` bir lvalue: `f(string &)`. `k` const bir lvalue: `f(const string &)`.
- `std::string("gecici")` ve `s + "x"` geçici: `f(string &&)`. Fonksiyon, bu argümanın içini boşaltabileceğini **tipinden** biliyor.
- `std::move(s)`: `s` bir lvalue ama `std::move` onu rvalue gibi gösteriyor. "Bu nesneyi artık kullanmayacağım, içini alabilirsin" sözü.
- `std::move(k)` const bir nesne: içi değiştirilemeyeceği için `string &&`'e bağlanamıyor ve **sessizce** kopyalayan `const &` sürümüne düşüyor. Const nesneyi taşımaya çalışmak, hata vermeden kopyalıyor.
- `ilet` içindeki `r`'nin tipi `string &&`, ama `f(r)` **lvalue** sürümünü seçti. Kural: **adı olan her şey lvalue**. `r` fonksiyonun içinde birkaç kez kullanılabilir. İlk kullanımda içi boşaltılsaydı ikincisi boş bir nesne görürdü. Taşımak için yine açıkça `std::move(r)` gerekiyor.

### `std::move` hiçbir şey taşımıyor

Adı yanıltıcı. `std::move` yalnızca bir **tip dönüşümü**: `static_cast<T &&>(x)`. Makine düzeyinde ne üretiyor?

```cpp
#include <utility>
#include <string>
std::string &&tasi_ref(std::string &s) { return std::move(s); }
std::string *adres(std::string &s) { return &s; }
```

```
$ clang++ -std=c++20 -O2 -S move_asm.cpp -o -
__Z8tasi_refRNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEE:
	ret
__Z5adresRNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEE:
	ret
```

İkisi de tek bir `ret`: aldığı adresi (`x0`) olduğu gibi geri veriyor. `std::move` **sıfır** komut. Asıl taşıma, bu dönüşüm sayesinde seçilen **taşıma kurucusunda** oluyor. (Bozulmuş ada da bak: `std::string` aslında `std::__1::basic_string<char, std::__1::char_traits<char>, std::__1::allocator<char>>`, Ders 13.19'da şablonlarla.)

---

## 2. Taşıma kurucusu ve taşıma ataması

`Dizgi`'ye iki üye daha:

```cpp
// dizgi.hpp: kopyalanan VE tasinan Dizgi (besin kurali)
#pragma once
#include <cstdio>
#include <cstring>
#include <utility>

#ifndef TASIMA_NOEXCEPT
#define TASIMA_NOEXCEPT noexcept
#endif

class Dizgi {
public:
    Dizgi(const char *s = "") : uz_(std::strlen(s)), v_(new char[uz_ + 1]) { std::memcpy(v_, s, uz_ + 1); }
    ~Dizgi() { delete[] v_; }                                              // 1

    Dizgi(const Dizgi &o) : uz_(o.uz_), v_(new char[o.uz_ + 1]) {          // 2
        std::memcpy(v_, o.v_, uz_ + 1); ++kopya;
    }
    Dizgi &operator=(const Dizgi &o) {                                      // 3
        if (this != &o) { Dizgi g(o); takas(g); }
        return *this;
    }
    Dizgi(Dizgi &&o) TASIMA_NOEXCEPT : uz_(o.uz_), v_(o.v_) {               // 4: tampon calinir
        o.uz_ = 0; o.v_ = nullptr;                                         //    kaynak bos ama gecerli
        ++tasima;
    }
    Dizgi &operator=(Dizgi &&o) TASIMA_NOEXCEPT {                           // 5
        if (this != &o) { delete[] v_; uz_ = o.uz_; v_ = o.v_; o.uz_ = 0; o.v_ = nullptr; }
        ++tasima;
        return *this;
    }
    void takas(Dizgi &o) noexcept { std::swap(uz_, o.uz_); std::swap(v_, o.v_); }

    const char *cstr() const { return v_ ? v_ : "(bos)"; }
    size_t uzunluk() const { return uz_; }
    static inline int kopya = 0, tasima = 0;
private:
    size_t uz_;
    char  *v_;
};
```

(`TASIMA_NOEXCEPT` makrosu, bölüm 4'teki deney için.)

**Taşıma kurucusu** `Dizgi(Dizgi &&o)`: `o`'nun pointer'ını alıyor ve `o`'yu **boşaltıyor**. Hiçbir `new`, hiçbir `memcpy`. Boşaltma şart: `o` hâlâ bir nesne ve kapsamı bitince yıkıcısı çalışacak. `v_ = nullptr` yapmasaydık, çalınan tamponu `delete[]` ederdi. `delete[] nullptr` ise zararsız (Ders 13.1'deki `dizgi_sil(NULL)` gibi).

Taşınmış nesnenin durumu: **boş ama geçerli** (valid but unspecified). Yıkılabilir, üzerine yeni bir değer atanabilir. Değerine güvenmek doğru değil. `cstr()`'ın `nullptr` için `"(bos)"` döndürmesi, bu durumu da değişmezin içine almak içindi: `v_` artık ya geçerli bir tamponu ya da `nullptr`'ı gösteriyor.

**Taşıma ataması** aynı işi var olan bir nesne için yapıyor: önce kendi tamponunu bırakıyor, sonra `o`'nunkini alıyor.

### Ne zaman ne çağrılıyor

```cpp
#include <vector>
#include <string>
#include "dizgi.hpp"

static Dizgi birlestir(const Dizgi &a, const Dizgi &b) {
    std::string s = std::string(a.cstr()) + b.cstr();
    return Dizgi(s.c_str());
}
#define DURUM(ne) std::printf("%-36s kopya=%d tasima=%d\n", ne, Dizgi::kopya, Dizgi::tasima)

int main() {
    Dizgi a("merhaba");
    Dizgi b = a;                  DURUM("Dizgi b = a        (lvalue)");
    Dizgi c = std::move(a);       DURUM("Dizgi c = std::move(a)");
    std::printf("  a = %s, c = %s\n", a.cstr(), c.cstr());
    b = birlestir(b, c);          DURUM("b = birlestir(b, c) (gecici)");
    std::printf("  b = %s\n", b.cstr());
    a = Dizgi("yeni");            DURUM("a = Dizgi(\"yeni\")");

    Dizgi::kopya = Dizgi::tasima = 0;
    std::vector<Dizgi> v;
    for (int i = 0; i < 17; i++) v.push_back(c);
    std::printf("17 push_back(c):          kopya=%d tasima=%d\n", Dizgi::kopya, Dizgi::tasima);

    Dizgi::kopya = Dizgi::tasima = 0;
    std::vector<Dizgi> w;
    for (int i = 0; i < 17; i++) w.push_back(Dizgi("gecici"));
    std::printf("17 push_back(gecici):     kopya=%d tasima=%d\n", Dizgi::kopya, Dizgi::tasima);

    Dizgi::kopya = Dizgi::tasima = 0;
    std::vector<Dizgi> z;
    for (int i = 0; i < 17; i++) z.emplace_back("yerinde");
    std::printf("17 emplace_back(\"...\"):   kopya=%d tasima=%d\n", Dizgi::kopya, Dizgi::tasima);
}
```

```
$ clang++ -std=c++20 -O2 tasi.cpp -o tasi && ./tasi
Dizgi b = a        (lvalue)          kopya=1 tasima=0
Dizgi c = std::move(a)               kopya=1 tasima=1
  a = (bos), c = merhaba
b = birlestir(b, c) (gecici)         kopya=1 tasima=2
  b = merhabamerhaba
a = Dizgi("yeni")                    kopya=1 tasima=3
17 push_back(c):          kopya=17 tasima=31
17 push_back(gecici):     kopya=0 tasima=48
17 emplace_back("..."):   kopya=0 tasima=31
```

- `std::move(a)` sonrası `a` boş: tamponu `c`'ye geçti.
- `b = birlestir(b, c)`: fonksiyonun döndürdüğü değer bir geçici, `b`'ye **taşıma atamasıyla** geçti. Kopya sayısı değişmedi. Taşıma olmadan bu satır bir kopya ve bir yıkım daha demekti.
- **`push_back(c)`**: Ders 13.6'da 48 kopyaydı, şimdi **17 kopya + 31 taşıma**. 17 kopya kaçınılmaz: `c`'yi vektöre koyuyoruz ve `c` hâlâ kullanılabilir olmalı. Ama büyürken eski elemanlar artık taşınıyor.
- **`push_back(Dizgi("gecici"))`**: 0 kopya. Geçici, vektöre taşınıyor (17) ve büyüme taşınıyor (31).
- **`emplace_back("yerinde")`**: argümanları alıp nesneyi **doğrudan vektörün belleğinde** kuruyor. Geçici bile yok: yalnızca büyümenin 31 taşıması kalıyor. Ders 13.23'te bunun şablonlarla nasıl yazıldığını (mükemmel iletim, `std::forward`) göreceğiz.

---

## 3. `noexcept` neden şart

Taşıma kurucusuna `noexcept` yazdık: "bu fonksiyon istisna fırlatmaz". Peki unutsak? Aynı programı `noexcept`'siz derleyelim:

```
$ clang++ -std=c++20 -O2 -DTASIMA_NOEXCEPT= tasi.cpp -o tasi2 && ./tasi2
...
17 push_back(c):          kopya=48 tasima=0
17 push_back(gecici):     kopya=31 tasima=17
17 emplace_back("..."):   kopya=31 tasima=0
```

Taşıma kurucusu orada, ama `std::vector` büyürken onu **kullanmıyor** ve eski elemanları yine kopyalıyor. Neden?

`std::vector::push_back` **güçlü istisna garantisi** veriyor (Ders 13.14): ekleme başarısız olursa vektör eski haliyle kalıyor. Büyürken eski elemanları kopyalıyorsa bu kolay: bir kopya istisna fırlatırsa yeni tamponu atıp eskisine dönüyor, eski elemanlar hiç değişmedi. Ama eski elemanları **taşıyorsa** ve 10. taşımada bir istisna fırlarsa, ilk 9 eleman eski tamponda boşaltılmış durumda. Geri taşımak da istisna fırlatabilir: eski hale dönmek imkânsız.

Bu yüzden vektör, taşıma kurucusunu ancak **`noexcept`** ise kullanıyor (`std::move_if_noexcept`). Değilse güvenli tarafta kalıp kopyalıyor. Bedel küçük değil:

```cpp
// olc.cpp: 1M emplace_back, en iyi 7 olcum
#include <vector>
#include <chrono>
#include "dizgi.hpp"
int main() {
    double enk = 1e9;
    for (int tur = 0; tur < 7; tur++) {
        Dizgi::kopya = Dizgi::tasima = 0;
        auto t0 = std::chrono::steady_clock::now();
        {
            std::vector<Dizgi> v;
            for (int i = 0; i < 1000000; i++) v.emplace_back("bu satir otuz iki bayttan uzun bir metin");
        }
        auto t1 = std::chrono::steady_clock::now();
        double ms = std::chrono::duration<double, std::milli>(t1 - t0).count();
        if (ms < enk) enk = ms;
    }
    std::printf("1M emplace_back (en iyi): %.1f ms, kopya=%d tasima=%d\n", enk, Dizgi::kopya, Dizgi::tasima);
}
```

```
$ clang++ -std=c++20 -O2 olc.cpp -o olc && ./olc
1M emplace_back (en iyi): 26.4 ms, kopya=0 tasima=1048575
$ clang++ -std=c++20 -O2 -DTASIMA_NOEXCEPT= olc.cpp -o olc2 && ./olc2
1M emplace_back (en iyi): 53.3 ms, kopya=1048575 tasima=0
```

Bir milyon eleman, 2^20 − 1 = 1 048 575 yeniden yerleştirme. `noexcept` ile hepsi taşıma, olmadan hepsi kopya, ve süre **iki katı**. Tek bir anahtar sözcük. Kural: taşıma kurucusu ve taşıma ataması, kaynak ayırmıyorsa (ayırmamalı), `noexcept` olmalı.

---

## 4. Beşin ve sıfırın kuralı

Ders 13.6'daki üçün kuralı, taşımayla beşe çıkıyor:

> **Beşin kuralı**: yıkıcı, kopya kurucu, kopya atama, taşıma kurucusu, taşıma ataması. Birini tanımlamak zorundaysan, beşini de düşün.

Derleyicinin kurallarını bilmek gerekiyor, çünkü taşıma üyeleri kopya üyelerinden **farklı** üretiliyor:

| sen tanımladın | derleyici kopyayı üretir mi | taşımayı üretir mi |
| --- | --- | --- |
| hiçbirini | evet | evet (üye üye taşıma) |
| yıkıcı ya da kopya üyelerinden birini | evet (ama artık önerilmiyor) | **hayır** |
| taşıma üyelerinden birini | **hayır** (silinmiş) | yalnız tanımladığını |

İkinci satır sinsi: Ders 13.6'daki `Dizgi` (yıkıcı + iki kopya üyesi) **hiç taşınamıyordu**. `std::move` ile çağrılsa bile kopya kurucuya düşüyordu, hiçbir uyarı vermeden. Eski C++98 kodu C++11 derleyicisiyle bu yüzden otomatik olarak hızlanmadı.

Ve en önemli kural, Ders 13.6'nın sonunda başladığımız:

> **Sıfırın kuralı** (rule of zero): kaynak yöneten sınıflar (string, vector, akıllı pointer, dosya sarmalayıcı) beş üyeyi yazsın, ve **yalnızca** kaynak yönetsin. Geri kalan bütün sınıflar hiçbirini yazmasın.

`struct Kisi { std::string ad; int yas; };` hiçbir özel üye yazmıyor. Derleyici beşini de üye üye üretiyor, ve `std::string`'in taşıması zaten doğru olduğu için `Kisi`'nin taşıması da doğru, ve `noexcept`. Elle yazılan her özel üye bir hata fırsatı: kopya kurucuda bir alanı unutmak, taşımada kaynağı boşaltmayı unutmak, `noexcept`'i unutmak. Bu fazda yazdığımız sınıfların neredeyse hepsi sıfırın kuralına uyacak. Beşin kuralını yalnız Ders 13.24'teki akıllı pointer'ları ve Ders 13.25'teki string'i sıfırdan yazarken uygulayacağız.

---

## Alıştırmalar

**1** – Ders 13.5'teki `Dosya`'yı **taşınabilir** yap (kopyalanamaz kalsın). `std::vector<Dosya>`'ya üç dosya koy. Taşınmış bir `Dosya`'nın yıkıcısı neden `fclose` çağırmamalı? `Dosya::acik_sayisi()` doğru kalıyor mu?

**2** – Taşıma atamasındaki `if (this != &o)` gerçekten gerekli mi? `a = std::move(a);` yazınca kontrol olmasaydı ne olurdu? Standart kütüphane kendine taşıma atamasında ne garanti ediyor?

**3** – `Dizgi f() { Dizgi d("x"); return std::move(d); }` ile `return d;` arasında fark var mı? Clang'ın `-Wpessimizing-move` uyarısını oku. Hangisi daha hızlı, neden?

**4** – `const Dizgi d("x"); Dizgi e = std::move(d);` kaç kopya, kaç taşıma yapar? Bunu bir hata olarak yakalatmanın bir yolu var mı (clang-tidy'nin `performance-move-const-arg` kuralına bak)?

**5** – `std::vector<int>`'te taşıma, kopyadan ne kadar hızlı? `std::vector<std::vector<int>>` (her biri 1000 elemanlı) için 100 000 `push_back` sürelerini taşıyarak ve kopyalayarak ölç.

<details>
<summary>Cevaplar</summary>

**1** – `Dosya(Dosya &&o) noexcept : f_(o.f_) { o.f_ = nullptr; ++acik_; }` ve taşıma ataması: önce kendi `f_`'ini kapat, sonra `o`'nunkini al ve `o.f_ = nullptr`. Taşınmış nesne artık dosyanın sahibi değil: `fclose` çağırsaydı yeni sahibinin dosyasını kapatırdı. `acik_` sayacı nesne başına sayıyorsa taşıma kurucusunda artmalı (yeni bir nesne doğdu), yıkıcıda azalmalı (her nesne ölür). Ama "açık dosya" sayısı istiyorsak yıkıcıda yalnız `f_` boş değilse azaltmak ve taşımada artırmamak gerekiyor. Hangisini saydığını seç.

**2** – Kontrol olmasaydı: `delete[] v_` kendi tamponunu siler, sonra `v_ = o.v_` aynı (silinmiş) pointer'ı geri atar, `o.v_ = nullptr` da (o == this) onu sıfırlar. Sonuç boş bir nesne ve sızıntı yok: bu sürümde şans eseri zararsız. Ama genel olarak kendine taşıma tehlikeli. Standart, kütüphane tipleri için kendine taşımadan sonra nesnenin "geçerli ama belirsiz" olmasını garanti ediyor, değerinin korunmasını değil.

**3** – `return d;` daha iyi. Yerel bir değişkeni döndürmek NRVO'ya izin veriyor (hiç taşıma yok). NRVO yapılamazsa bile `return d;` otomatik olarak taşıma kabul ediliyor (C++11'den beri). `return std::move(d);` ise ifadeyi bir referansa çevirdiği için NRVO'yu engelliyor ve bir taşımayı zorluyor. Clang bunu `-Wpessimizing-move` ile uyarıyor.

**4** – 1 kopya, 0 taşıma: `std::move(d)` bir `const Dizgi &&` veriyor, `Dizgi &&`'e bağlanamıyor, kopya kurucu seçiliyor. Derleyici uyarmıyor; clang-tidy'nin `performance-move-const-arg` kontrolü bunu yakalıyor.

**5** – Ölçüm senin. `vector<int>`'in taşıması üç pointer'ı kopyalayıp kaynağı sıfırlamak, eleman sayısından bağımsız. Kopyası 1000 `int`'lik bir `new` ve `memcpy`. Fark 1–2 büyüklük mertebesi olmalı.

</details>

---

## Kaynaklar

- Howard Hinnant, Bjarne Stroustrup, Bronek Kozicki, "A Brief Introduction to Rvalue References", WG21 N2027, 2006.
- Scott Meyers, *Effective Modern C++*, Bölüm 5 (Madde 23–30: `std::move`, `std::forward`, evrensel referanslar) ve Madde 14 ("Declare functions noexcept if they won't emit exceptions").
- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 6.2.2 ("Moving Containers") ve 6.2.1 (beşin kuralı).
- R. Martinho Fernandes, "Rule of Zero", 2012 (flamingdangerzone.com).
- cppreference.com, "Value categories" ve "std::move_if_noexcept".

**Sıradaki ders:** Operatör aşırı yükleme. Faz 12'deki büyük tamsayıyı bir `BigInt` sınıfına çevirip `a + b`, `a * b` ve `std::cout << a` yazabilmek.
