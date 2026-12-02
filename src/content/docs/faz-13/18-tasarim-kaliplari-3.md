---
title: "13.18 Tasarım kalıpları 3"
description: "Dört kalıp daha: Composite ile dosya ve klasörü aynı arayüzden kullanmak ve toplam boyutun özyinelemeyle hesaplanması; o ağacın üzerinde açık bir yığınla derinlik öncelikli gezen ve range-for'u çalıştıran bir Iterator (begin, end, *, ++, ==); hücreler arası bağımlılıkları güncelleyen bir Observer, abonelikleri RAII nesnesiyle bırakmak ve bırakılmayan aboneliğin ASan'da stack-use-after-scope olarak patlaması; Strategy'yi vermenin dört yolu ve 1M int sıralamada sanal fonksiyon 63 ms, fonksiyon pointer'ı 63 ms, std::function 81 ms, şablon parametresi lambda 51 ms, qsort 83 ms; kalıpların C++'ta dil özelliklerine dönüşmesi."
---

Ders 13.16 nesne oluşturmayı, Ders 13.17 bir ağaç üzerinde işlem eklemeyi işledi. Bu ders, Faz 13'ün geri kalanında ve derleyici fazlarında sık göreceğimiz dört kalıbı daha topluyor: biri **yapısal** (Composite), üçü **davranışsal** (Iterator, Observer, Strategy). Bir yan gözlem de olacak: C++'ta bu kalıpların çoğu artık kalıp olmaktan çıkıp dilin ya da standart kütüphanenin bir parçası olmuş durumda.

---

## 1. Composite: parça ve bütün aynı arayüzde

Bir dosya sistemi: klasörler dosyaları ve başka klasörleri içeriyor. "Bu klasörün boyutu ne?" sorusu, içindeki her şeyin boyutunun toplamı, ve içindekilerin bir kısmı da klasör. **Composite** (bileşik) kalıbı, yaprakları (dosya) ve dalları (klasör) **aynı arayüzün** arkasına koyuyor: istemci bir öğenin tek bir dosya mı yoksa bir ağaç mı olduğunu bilmek zorunda değil.

```cpp
// bilesik.cpp: Composite (dosya agaci) ve onun uzerinde bir Iterator
#include <cstdio>
#include <memory>
#include <string>
#include <vector>

class Oge {                                            // yaprak da dal da ayni arayuz
public:
    explicit Oge(std::string ad) : ad_(std::move(ad)) {}
    virtual ~Oge() = default;
    virtual long boyut() const = 0;
    virtual void yaz(int girinti) const = 0;
    virtual const std::vector<std::unique_ptr<Oge>> *cocuklar() const { return nullptr; }
    const std::string &ad() const { return ad_; }
private:
    std::string ad_;
};

class Dosya : public Oge {
public:
    Dosya(std::string ad, long b) : Oge(std::move(ad)), bayt_(b) {}
    long boyut() const override { return bayt_; }
    void yaz(int g) const override { std::printf("%*s%s (%ld)\n", g, "", ad().c_str(), bayt_); }
private:
    long bayt_;
};

class Klasor : public Oge {
public:
    using Oge::Oge;
    Klasor &ekle(std::unique_ptr<Oge> o) { ic_.push_back(std::move(o)); return *this; }
    long boyut() const override { long t = 0; for (auto &o : ic_) t += o->boyut(); return t; }   // ozyinelemeli
    void yaz(int g) const override {
        std::printf("%*s%s/ (%ld)\n", g, "", ad().c_str(), boyut());
        for (auto &o : ic_) o->yaz(g + 2);
    }
    const std::vector<std::unique_ptr<Oge>> *cocuklar() const override { return &ic_; }

    // Iterator: agacin butun ogelerini derinlik oncelikli sirayla gez
    class iterator {
    public:
        explicit iterator(const Oge *kok) { if (kok) yigin_.push_back(kok); }
        const Oge &operator*() const { return *yigin_.back(); }
        iterator &operator++() {
            const Oge *o = yigin_.back(); yigin_.pop_back();
            if (auto c = o->cocuklar())
                for (auto it = c->rbegin(); it != c->rend(); ++it) yigin_.push_back(it->get());
            return *this;
        }
        bool operator==(const iterator &b) const { return yigin_.empty() && b.yigin_.empty(); }
    private:
        std::vector<const Oge *> yigin_;              // Ders 8.4: ozyineleme yerine acik yigin
    };
    iterator begin() const { return iterator(this); }
    iterator end() const { return iterator(nullptr); }
private:
    std::vector<std::unique_ptr<Oge>> ic_;
};

int main() {
    auto kok = std::make_unique<Klasor>("proje");
    auto src = std::make_unique<Klasor>("src");
    src->ekle(std::make_unique<Dosya>("bigint.cpp", 4210)).ekle(std::make_unique<Dosya>("cas.cpp", 7980));
    auto test = std::make_unique<Klasor>("test");
    test->ekle(std::make_unique<Dosya>("sina.cpp", 1530));
    src->ekle(std::move(test));
    kok->ekle(std::make_unique<Dosya>("CMakeLists.txt", 610)).ekle(std::move(src)).ekle(std::make_unique<Dosya>("README.md", 2048));

    kok->yaz(0);
    std::printf("toplam: %ld bayt\n", kok->boyut());
    std::printf("gezinti:");
    for (const Oge &o : *kok) std::printf(" %s", o.ad().c_str());        // range-for, Iterator sayesinde
    std::printf("\n");
}
```

```
$ clang++ -std=c++20 -Wall -O2 bilesik.cpp -o b && ./b
proje/ (16378)
  CMakeLists.txt (610)
  src/ (13720)
    bigint.cpp (4210)
    cas.cpp (7980)
    test/ (1530)
      sina.cpp (1530)
  README.md (2048)
toplam: 16378 bayt
gezinti: proje CMakeLists.txt src bigint.cpp cas.cpp test sina.cpp README.md
```

`Klasor::boyut()` her çocuğuna `boyut()` diye soruyor, ve çocuk bir klasörse soru özyinelemeyle iniyor. Hangi çocuğun ne olduğuna hiç bakılmıyor: Ders 13.10'un sanal fonksiyonları ve Ders 13.11'in arayüzü işi yapıyor. Composite kalıbını aslında defalarca kullandık: Ders 12.11'deki ifade ağacı ve Ders 13.17'deki AST de Composite (bir `Topla` iki `Ifade` içeren bir `Ifade`). Derleyicinin yapı taşı bu.

`std::unique_ptr` ağacın **sahipliğini** ifade ediyor (Ders 13.24): bir klasör içindekilerin sahibi, ve kök yıkılınca bütün ağaç Ders 13.5'in kurallarıyla, alttan üste yıkılıyor. Hiçbir `delete` yazmadık.

Bir tasarım kararı: `ekle` yalnızca Klasor'da. GoF'un orijinal Composite'i `ekle`'yi temel arayüze de koyup yapraklarda hata fırlatmayı öneriyordu (hepsi aynı arayüz olsun diye), ama bu Ders 13.15'teki Arayüz Ayrımı ve Liskov ilkelerine aykırı: dosyaya bir şey eklemek bir derleme hatası olmalı.

Bir de küçük bir tuzak: `yaz(int girinti)` için ilk yazdığımız sürümde temelde varsayılan bir argüman vardı (`int girinti = 0`). `kok->yaz()` derlenmedi, çünkü `kok`'un statik tipi `Klasor *` ve Klasor'un `yaz`'ında varsayılan yok: Ders 13.10, Alıştırma 4'teki "varsayılan argümanlar statik tipten gelir" kuralı.

---

## 2. Iterator: içini bilmeden gezmek

Programın son satırı `for (const Oge &o : *kok)`. Range-for (Ders 13.3) aslında şu kodun kısaltması:

```cpp
for (auto it = kok->begin(), son = kok->end(); it != son; ++it) { const Oge &o = *it; ... }
```

Bir tipi range-for ile gezilebilir yapmak için `begin()` ve `end()` yetiyor. Döndürdükleri **yineleyici** (iterator) nesnesinin de üç işlemi desteklemesi gerekiyor: `*it` (şu anki öğe), `++it` (sonrakine geç), `it != son` (bitti mi?). C++20'de `operator==` tanımlamak `!=`'yi de veriyor (Ders 13.8).

**Iterator** kalıbı, bir koleksiyonu **iç yapısını açığa çıkarmadan** sırayla gezmenin yolu. Kullanıcı `Klasor`'ün çocuklarını bir vektörde tuttuğunu, ağacın kaç düzey derin olduğunu ya da gezinmenin nasıl yapıldığını bilmiyor. Bu yineleyici, Ders 8.7'deki ağaç gezinmesinin özyinelemeli halini bir **açık yığına** (Ders 8.4) çeviriyor: yığının tepesi şu anki öğe, `++` onu çıkarıp çocuklarını ters sırayla ekliyor (ki ilk çocuk tepede olsun). Özyinelemeyi bir nesnenin içine "dondurmak" gerekiyor, çünkü gezinme her `++`'da duraklayıp kontrolü çağırana veriyor. C++20'nin eşyordamları (coroutines) bunu derleyiciye yaptırabiliyor; Ders 13.23'te yineleyici kategorilerine ve `<algorithm>` ile nasıl birleştiklerine döneceğiz.

`end()`, boş yığınlı bir yineleyici, ve iki yineleyici ikisi de boşsa eşit. Bu basit bir "nöbetçi" (sentinel) tasarımı: yalnızca bitip bitmediğini karşılaştırmak için doğru, iki rastgele konumu karşılaştırmak için değil.

---

## 3. Observer: değişikliği haber vermek

Bir hesap tablosu: `tutar = fiyat * adet`, `kdv = tutar * 0.20`. Fiyat değişince tutar, tutar değişince KDV güncellenmeli. Fiyat hücresinin, kendisine kimin bağlı olduğunu **bilmemesi** gerekiyor (yarın bir grafik de bağlanabilir). **Observer** (gözlemci) kalıbı: bir nesne (konu) değişikliklerini, kendisine **abone olan** bilinmeyen sayıda nesneye (gözlemciler) bildirir.

```cpp
// gozlemci.cpp: Observer -- bir hucre degisince ona bagli hucreler guncellenir
#include <cstdio>
#include <functional>
#include <memory>
#include <string>
#include <vector>

class Hucre {
public:
    using Dinleyici = std::function<void(double)>;
    class Abonelik {                                   // RAII: yikilinca aboneligi birakir
    public:
        Abonelik(Hucre *h, size_t i) : h_(h), i_(i) {}
        Abonelik(Abonelik &&o) noexcept : h_(o.h_), i_(o.i_) { o.h_ = nullptr; }
        Abonelik(const Abonelik &) = delete;
        ~Abonelik() { if (h_) h_->dinleyiciler_[i_] = nullptr; }
    private:
        Hucre *h_; size_t i_;
    };

    explicit Hucre(std::string ad, double v = 0) : ad_(std::move(ad)), v_(v) {}
    double deger() const { return v_; }
    const std::string &ad() const { return ad_; }
    void ayarla(double v) {
        if (v == v_) return;                           // degismediyse kimseyi rahatsiz etme
        v_ = v;
        std::printf("  %s = %g\n", ad_.c_str(), v_);
        for (auto &d : dinleyiciler_) if (d) d(v_);    // haber ver
    }
    [[nodiscard]] Abonelik abone_ol(Dinleyici d) {
        dinleyiciler_.push_back(std::move(d));
        return Abonelik(this, dinleyiciler_.size() - 1);
    }
private:
    std::string ad_;
    double v_;
    std::vector<Dinleyici> dinleyiciler_;
};

int main() {
    Hucre fiyat("fiyat", 100), adet("adet", 3), tutar("tutar"), kdv("kdv");
    auto hesapla = [&](double) { tutar.ayarla(fiyat.deger() * adet.deger()); };
    auto a1 = fiyat.abone_ol(hesapla);
    auto a2 = adet.abone_ol(hesapla);
    auto a3 = tutar.abone_ol([&](double t) { kdv.ayarla(t * 0.20); });   // zincir: tutar -> kdv

    std::printf("adet 3 -> 5:\n");  adet.ayarla(5);
    std::printf("fiyat 100 -> 80:\n"); fiyat.ayarla(80);
    {
        auto gecici = kdv.abone_ol([](double k) { std::printf("  [ekran] kdv: %.2f\n", k); });
        std::printf("ekran acikken adet 5 -> 6:\n"); adet.ayarla(6);
    }                                                    // ekran kapandi: abonelik birakildi
    std::printf("ekran kapandiktan sonra adet 6 -> 7:\n"); adet.ayarla(7);
    std::printf("adet 7 -> 7 (degisiklik yok):\n"); adet.ayarla(7);
}
```

```
$ clang++ -std=c++20 -Wall -O2 -g -fsanitize=address gozlemci.cpp -o g && ./g
adet 3 -> 5:
  adet = 5
  tutar = 500
  kdv = 100
fiyat 100 -> 80:
  fiyat = 80
  tutar = 400
  kdv = 80
ekran acikken adet 5 -> 6:
  adet = 6
  tutar = 480
  kdv = 96
  [ekran] kdv: 96.00
ekran kapandiktan sonra adet 6 -> 7:
  adet = 7
  tutar = 560
  kdv = 112
adet 7 -> 7 (degisiklik yok):
```

- **Gözlemciler birer `std::function`.** GoF'un orijinalinde gözlemciler bir `Gozlemci` arayüzünden türüyordu (`virtual void guncelle()`). C++'ta bir lambda (Ders 13.23) yetiyor ve gözlemcinin bir sınıf olması bile gerekmiyor.
- **Değişiklikler zincirleniyor.** `adet` → `tutar` → `kdv`: her hücre yalnızca kendi dinleyicilerini tanıyor, ve yayılma kendiliğinden oluyor. Değer değişmediyse bildirim yok (son satır), ki bu sonsuz döngüleri de önlüyor (iki hücre birbirini dinlerse).
- **Abonelik bir RAII nesnesi** (Ders 13.5). `gecici` kapsamdan çıkınca yıkıcısı dinleyiciyi listeden siliyor, ve ekran bir daha haber almıyor. `[[nodiscard]]`, dönüş değerini yok sayan bir `kdv.abone_ol(...)` çağrısını uyarıyla yakalıyor (yok sayılan abonelik hemen yıkılıp aboneliği bırakırdı).

### Observer'ın en tipik hatası

Aboneliği bırakmayı unutmak:

```cpp
// sarkan.cpp: aboneligi birakmayan gozlemci
#include <cstdio>
#include <functional>
#include <string>
#include <vector>
struct Konu {
    std::vector<std::function<void(int)>> d;
    void haber(int v) { for (auto &f : d) f(v); }
};
struct Ekran {
    std::string baslik = "durum ekrani";
    void goster(int v) { std::printf("  %s: %d\n", baslik.c_str(), v); }
};
int main() {
    std::setvbuf(stdout, nullptr, _IONBF, 0);
    Konu k;
    {
        Ekran e;
        k.d.push_back([&e](int v) { e.goster(v); });   // e'yi referansla yakala
        k.haber(1);
    }                                                   // e yikildi, lambda hala listede
    k.haber(2);
}
```

```
$ clang++ -std=c++20 -O1 -g -fsanitize=address sarkan.cpp -o sk && ./sk
  durum ekrani: 1
==34695==ERROR: AddressSanitizer: stack-use-after-scope on address 0x00016efc9f57 ...
    ...
    #4 0x000100e361e4 in Ekran::goster(int) sarkan.cpp:12
    #5 0x000100e361e4 in main::$_0::operator()(int) const sarkan.cpp:19
```

Konu, ömrü kendisinden kısa bir gözlemciye referans tutuyor (lambda `e`'yi `&` ile yakaladı). `e` yıkıldıktan sonraki bildirim, yığında artık var olmayan bir nesneye ulaştı. Ders 13.1'deki "eski iç pointer" sorununun bir başka yüzü: iki nesnenin ömrü arasındaki ilişki kodun hiçbir yerinde yazılı değil. Çözümler: RAII abonelik (yukarıdaki gibi), ya da gözlemciyi bir `std::weak_ptr` (Ders 13.24) üzerinden tutup her bildirimde hâlâ yaşayıp yaşamadığına bakmak.

Ders 13.27'de iş parçacıkları eklendiğinde Observer daha da zorlaşacak: bir iş parçacığı bildirim yaparken diğeri abonelikten çıkıyorsa, liste ve gözlemcinin ömrü bir kilitle korunmalı.

---

## 4. Strategy: algoritmayı değiştirilebilir yapmak

**Strategy** (strateji) kalıbı, bir algoritmanın değişebilen bir parçasını dışarıdan verilen bir nesneye bırakıyor. Ders 13.15'teki `Indirim` sınıfları bir Strategy'ydi. Ders 4.11'deki `qsort`'un karşılaştırma fonksiyonu da: sıralama algoritması sabit, "hangisi önce gelir?" kararı çağırandan geliyor.

C++'ta bir stratejiyi vermenin dört yolu var, ve maliyetleri farklı. 1M rastgele `int`'i artan sırayla sıralayan aynı `std::sort`, karşılaştırıcıyı dört farklı biçimde alıyor:

```cpp
// strateji.cpp: ayni siralama, karsilastirma stratejisini vermenin dort yolu
#include <algorithm>
#include <chrono>
#include <cstdio>
#include <cstdlib>
#include <functional>
#include <random>
#include <vector>

struct Karsilastirici {                                    // klasik GoF Strategy: arayuz + sanal
    virtual ~Karsilastirici() = default;
    virtual bool once_mi(int a, int b) const = 0;
};
struct Artan : Karsilastirici { bool once_mi(int a, int b) const override { return a < b; } };
struct Azalan : Karsilastirici { bool once_mi(int a, int b) const override { return a > b; } };

static bool artan_fn(int a, int b) { return a < b; }
static int  artan_c(const void *a, const void *b) { int x = *(const int *)a, y = *(const int *)b; return (x > y) - (x < y); }

template <class F> static double olc(const std::vector<int> &kaynak, F sirala) {
    double enk = 1e18;
    for (int k = 0; k < 5; k++) {
        std::vector<int> v = kaynak;
        auto t0 = std::chrono::steady_clock::now();
        sirala(v);
        double ms = std::chrono::duration<double, std::milli>(std::chrono::steady_clock::now() - t0).count();
        if (!std::is_sorted(v.begin(), v.end())) std::printf("SIRALANMADI\n");
        enk = std::min(enk, ms);
    }
    return enk;
}

int main(int argc, char **) {
    std::mt19937 r(7);
    std::vector<int> v(1 << 20);
    for (auto &x : v) x = (int)r();
    Artan artan; Azalan azalan;
    const Karsilastirici &k = argc > 5 ? static_cast<const Karsilastirici &>(azalan) : artan;   // calisma aninda secim
    std::function<bool(int, int)> fobj = [](int a, int b) { return a < b; };

    std::printf("1M int siralama (en iyi 5):\n");
    std::printf("  sanal fonksiyon (Strategy nesnesi) %6.1f ms\n", olc(v, [&](auto &w) { std::sort(w.begin(), w.end(), [&](int a, int b) { return k.once_mi(a, b); }); }));
    std::printf("  fonksiyon pointer'i               %6.1f ms\n", olc(v, [&](auto &w) { std::sort(w.begin(), w.end(), &artan_fn); }));
    std::printf("  std::function                     %6.1f ms\n", olc(v, [&](auto &w) { std::sort(w.begin(), w.end(), fobj); }));
    std::printf("  lambda (sablon parametresi)       %6.1f ms\n", olc(v, [&](auto &w) { std::sort(w.begin(), w.end(), [](int a, int b) { return a < b; }); }));
    std::printf("  C qsort                           %6.1f ms\n", olc(v, [&](auto &w) { std::qsort(w.data(), w.size(), sizeof(int), artan_c); }));
}
```

```
$ clang++ -std=c++20 -O2 strateji.cpp -o st && ./st
1M int siralama (en iyi 5):
  sanal fonksiyon (Strategy nesnesi)   62.9 ms
  fonksiyon pointer'i                 63.3 ms
  std::function                       80.9 ms
  lambda (sablon parametresi)         51.1 ms
  C qsort                             82.7 ms
```

(Apple M2. Strateji nesnesi `argc`'ye bağlı seçiliyor, ki derleyici hangisi olduğunu bilip sanallığı kaldıramasın: Ders 13.10.)

| yol | çalışma anında değiştirilebilir mi | çağrı | süre |
| --- | --- | --- | --- |
| sanal fonksiyon (GoF) | evet | dolaylı, satır içine alınamaz | 63 ms |
| fonksiyon pointer'ı | evet | dolaylı, satır içine alınamaz | 63 ms |
| `std::function` | evet | dolaylı + tip silme katmanı | 81 ms |
| şablon parametresi (lambda) | hayır, derleme anında | doğrudan, **satır içine alınıyor** | 51 ms |
| `qsort` | evet | dolaylı, `void *` üzerinden | 83 ms |

Sanal fonksiyon ve fonksiyon pointer'ı aynı: ikisi de Ders 13.2'deki gibi bir dolaylı atlama. `std::function` bir katman daha ekliyor (içinde ne tür bir çağrılabilir şey olduğunu "silen" bir sarmalayıcı, Ders 13.26'daki `std::any`'nin akrabası). Lambda ise `std::sort`'a bir **şablon parametresi** olarak gidiyor: derleyici her farklı karşılaştırıcı için `std::sort`'un ayrı bir kopyasını üretiyor (Ders 13.19'daki örnekleme) ve `a < b` doğrudan sıralama döngüsünün içine gömülüyor. %20 daha hızlı, ama karşılaştırıcı derleme anında belli olmalı. `qsort`, aynı algoritma ailesinin C hali: her karşılaştırmada iki `void *` ve tamsayı yerine bir üç-yollu sonuç.

Ders 13.11'in sonundaki üç yollu tablo burada sayılarla karşımızda. Strateji çalışma anında değişmiyorsa (çoğu zaman değişmiyor) şablon; değişiyorsa sanal fonksiyon ya da `std::function`.

---

## 5. Kalıplar dile dönüşünce

Peter Norvig 1996'da *Design Patterns*'taki 23 kalıbın 16'sının, birinci sınıf fonksiyonları olan dinamik bir dilde "görünmez ya da çok daha basit" hale geldiğini gösterdi. C++ da o yönde ilerledi:

| GoF kalıbı | C++'taki karşılığı |
| --- | --- |
| Iterator | yineleyiciler ve range-for, `<algorithm>`, C++20 ranges |
| Strategy | lambda + şablon, `std::function` |
| Observer | `std::function` listesi; Qt'nin sinyal/yuva sistemi |
| Command | lambda |
| Template Method | CRTP (Ders 13.20) ya da NVI (Ders 13.11) |
| Visitor | `std::variant` + `std::visit` (Ders 13.26) |
| Singleton | fonksiyon içi `static` (Ders 13.16) |
| Prototype | sanal `clone()` |

Kalıpların sözlük olarak değeri sürüyor: "bu bir Observer" demek, yapının yanında **sorunlarını da** (ömür, yeniden giriş, iş parçacığı güvenliği) hatırlatıyor.

---

## Alıştırmalar

**1** – `Klasor::iterator`'a bir derinlik bilgisi ekle (yığına `(Oge*, int)` çiftleri koy) ve gezinti sırasında girintili yazdır. Bu, `yaz()`'ın özyinelemeli sürümünü yineleyiciyle yazmak demek. Hangisi daha kolay okunuyor?

**2** – `Hucre` aboneliklerini bir vektörde indisle tutuyor ve bırakılan girişleri `nullptr` yapıyor. Binlerce kez abone olup bırakan bir programda ne olur? Daha iyi bir veri yapısı öner. Bir dinleyicinin, bildirim **sırasında** kendi aboneliğini bırakması ya da yeni bir abonelik eklemesi neden tehlikeli? (İpucu: `push_back` sırasında vektörün yeniden yerleşmesi, Ders 13.6.)

**3** – `fiyat` ve `adet` ikisi de `tutar`'ı hesaplıyor. Hem fiyatı hem adedi aynı anda değiştiren bir işlemde `tutar` iki kez hesaplanıyor ve araya geçici, yanlış bir değer giriyor ("glitch"). Bir `toplu_guncelleme` mekanizmasıyla bildirimleri işlem sonuna erteleyerek bunu nasıl önlersin?

**4** – Strategy ölçümüne `std::sort`'a `std::less<int>{}` vermeyi ve karşılaştırıcısız `std::sort(w.begin(), w.end())`'i ekle. Lambda ile farklı mı? Neden?

**5** – Ders 13.17'deki `Ifade` ağacı için, Composite'teki gibi bütün düğümleri derinlik öncelikli gezen bir yineleyici yaz. Bunu Visitor ile yazılmış `Sayac`'la karşılaştır: hangi işlemler yineleyiciyle, hangileri ziyaretçiyle daha doğal?

<details>
<summary>Cevaplar</summary>

**1** – `std::vector<std::pair<const Oge *, int>> yigin_;`, `++`'da çocukları `derinlik + 1` ile ekle, ve `derinlik()` diye bir üye. Döngü: `for (auto it = kok->begin(); it != kok->end(); ++it) printf("%*s%s\n", 2 * it.derinlik(), "", (*it).ad().c_str());`. Ama klasörün toplam boyutu gibi alt ağaçtan **yukarı** taşınan bilgi gereken işlemler (alt ağacı bitirdikten sonra bir şey yapmak) yineleyicide zor: özyineleme, dönüşte iş yapmayı bedavaya veriyor.

**2** – Vektör `nullptr`'larla dolarak sınırsız büyür ve her bildirim bütün ölü girişleri de gezer. İndis yerine bir `std::map<int, Dinleyici>` (benzersiz bir sayaçla anahtar) ya da bırakılan girişleri yeniden kullanan bir serbest liste. Bildirim sırasında: `push_back` vektörü yeniden yerleştirirse `for (auto &d : dinleyiciler_)` döngüsünün yineleyicisi eski tamponu gösterir (Ders 13.1'deki eski iç pointer). Yaygın çözümler: bildirimden önce listenin bir kopyasını almak, ya da bildirim sırasında gelen değişiklikleri bir kuyruğa yazıp sonra uygulamak.

**3** – Bir `Toplu` RAII nesnesi: kurulunca bir sayaç artar, yıkılınca azalır; sayaç sıfırdan büyükken `ayarla` dinleyicileri çağırmak yerine hücreyi "kirli" listesine ekler, sayaç sıfıra inince her kirli hücre için bir kez bildirim yapılır. Hesap tabloları ve arayüz kütüphaneleri (Qt, React) bu "toplama" yaklaşımını kullanıyor.

**4** – İkisi de lambda kadar hızlı: `std::less<int>` de boş bir sınıf ve `operator()`'ü satır içine alınıyor. Karşılaştırıcısız `std::sort` zaten `std::less<>` kullanıyor. Hızı belirleyen, karşılaştırıcının **tipinin** şablon parametresi olması: fonksiyon pointer'ı da şablon parametresi, ama tipi `bool (*)(int, int)` ve **hangi** fonksiyonu gösterdiği bir çalışma anı değeri.

**5** – Düz bir sorgulama (bütün değişkenleri topla, belli bir düğümü bul, düğüm say) yineleyiciyle doğal ve `std::count_if`, `std::find_if` gibi algoritmalarla birleşiyor. Düğümün türüne göre farklı davranan ve alt sonuçları birleştiren işlemler (değerlendirme, yazdırma, türev) Visitor'la doğal: yineleyici sırayı veriyor ama yapıyı (hangi çocuğun hangi operatörün sol tarafı olduğunu) kaybediyor.

</details>

---

## Kaynaklar

- Gamma, Helm, Johnson, Vlissides, *Design Patterns*, "Composite" (s. 163), "Iterator" (s. 257), "Observer" (s. 293), "Strategy" (s. 315).
- Peter Norvig, "Design Patterns in Dynamic Languages", 1996 (norvig.com/design-patterns).
- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 13 ("Algorithms") ve 7.3 (lambda).
- Scott Meyers, *Effective STL*, Madde 46 ("Consider function objects instead of functions as algorithm parameters": `sort` ile `qsort` karşılaştırması).
- Jonathan Boccara, "The Observer Pattern in C++" ve Herb Sutter, "Elements of Modern C++ Style" (RAII abonelikler).

**Sıradaki ders:** Şablonlar 1. Fonksiyon ve sınıf şablonları, derleyicinin bir şablonu her tip için yeniden ürettiği örnekleme, ve bunun ikili dosyada nasıl kod şişmesine dönüştüğü.
