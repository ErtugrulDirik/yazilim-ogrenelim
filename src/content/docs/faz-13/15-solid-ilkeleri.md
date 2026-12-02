---
title: "13.15 SOLID ilkeleri"
description: "Nesne yönelimli tasarımın beş ilkesini çalışan küçük kodlar üzerinde uygulamak: hesap, biçimlendirme ve dosyayı tek sınıfta toplayan bir Fatura'yı Tek Sorumluluk'la bölmek; müşteri türüne göre if zinciri yerine Indirim stratejileriyle Açık/Kapalı; Kare'nin değiştirilebilir Dikdortgen'den türeyince sozlesmeyi bozması (Liskov), sınavın kalması ve değişmez nesnelerle çözüm; tara() ve faksla()'yı zorla yazdıran şişman Cihaz arayüzünün bölünmesi (Arayüz Ayrımı) ve hatanın çalışma anından derleme anına taşınması; biçimleyicinin somut dosya yerine Yazici soyutlamasına bağlanması (Bağımlılığın Tersine Çevrilmesi) ve dosyasız sınama; ilkelerin maliyeti ve ne zaman uygulanmaması gerektiği."
---

Bu faza kadar C++'ın **mekanizmalarını** öğrendik: sınıflar, kalıtım, sanal fonksiyonlar, soyut sınıflar. Ama bir dilin özelliklerini bilmek, iyi tasarlanmış bir program yazmaya yetmiyor: aynı mekanizmalarla, değiştirilmesi her gün zorlaşan bir kod da yazılabiliyor. Robert C. Martin'in 2000'lerin başında beş harflik bir kısaltmayla topladığı **SOLID** ilkeleri, nesne yönelimli kodun "değişmeye dayanıklı" olması için beş öneri:

| harf | ilke | tek cümle |
| --- | --- | --- |
| **S** | Tek Sorumluluk (Single Responsibility) | bir sınıfın değişmesi için tek bir sebep olmalı |
| **O** | Açık/Kapalı (Open/Closed) | genişlemeye açık, değişikliğe kapalı |
| **L** | Liskov'un Yerine Koyma (Liskov Substitution) | türetilmiş tip, temelin beklendiği her yerde onun yerine geçebilmeli |
| **I** | Arayüz Ayrımı (Interface Segregation) | kimse kullanmadığı fonksiyonlara bağımlı olmaya zorlanmamalı |
| **D** | Bağımlılığın Tersine Çevrilmesi (Dependency Inversion) | üst düzey kod somut ayrıntılara değil soyutlamalara bağlı olmalı |

Bunlar yasa değil, deneyimden süzülmüş kurallar. Her biri bir **maliyetle** geliyor (daha fazla sınıf, daha fazla dolaylılık) ve her birini yanlış yerde uygulamak kodu kötüleştiriyor. Bu derste her ilkeyi, onu çiğneyen küçük bir koddan başlayıp düzelterek göreceğiz.

---

## 1. S, O ve D: bir faturanın üç adımda düzeltilmesi

Önce her şeyi yapan bir sınıf:

```cpp
// srp_ocp_dip.cpp: tek bir "her seyi yapan" Fatura sinifinin uc adimda duzeltilmesi
#include <cstdio>
#include <memory>
#include <string>
#include <vector>

// ---------------- ONCE: her sey tek sinifta ----------------
namespace once {
struct Kalem { std::string ad; double fiyat; int adet; };
class Fatura {
public:
    std::vector<Kalem> kalemler;
    std::string musteri_turu = "normal";          // "normal", "ogrenci", "kurumsal"
    double toplam() const {
        double t = 0;
        for (auto &k : kalemler) t += k.fiyat * k.adet;
        if (musteri_turu == "ogrenci") t *= 0.9;   // yeni bir indirim = bu fonksiyonu degistir
        else if (musteri_turu == "kurumsal" && t > 1000) t -= 100;
        return t;
    }
    void kaydet(const char *yol) const {          // bicimlendirme + dosya + hesap: uc sorumluluk
        std::FILE *f = std::fopen(yol, "w");
        for (auto &k : kalemler) std::fprintf(f, "%-10s %3d x %8.2f\n", k.ad.c_str(), k.adet, k.fiyat);
        std::fprintf(f, "TOPLAM %.2f\n", toplam());
        std::fclose(f);
    }
};
}
```

Bu sınıf **çalışıyor**. Sorunları, değiştirmek istediğinde ortaya çıkıyor:

- Muhasebe yeni bir indirim türü isterse `toplam()` değişiyor.
- Fatura biçimi değişirse (sütun genişliği, para birimi, PDF) `kaydet()` değişiyor.
- Dosya yerine bir ağ bağlantısına ya da veritabanına yazmak gerekirse yine `kaydet()`.
- `toplam()`'ı sınamak istersen, `kaydet()`'in dosya sistemine bağımlılığı yüzünden sınavın bir dosya oluşturması gerekiyor.

Üç farklı kişinin (muhasebeci, tasarımcı, altyapı ekibi) istekleri **aynı sınıfı** değiştiriyor. Her değişiklik diğer ikisinin kodunu kırma riski taşıyor.

### S: tek sorumluluk

"Tek sorumluluk", "tek bir iş yap" demek değil, "**değişmek için tek bir sebebin** olsun" demek. Martin'in sonradan yaptığı daha net tanım: bir sınıf tek bir **paydaşa** (aktöre) hizmet etmeli. Faturayı üçe bölüyoruz: hesap (`Fatura`), biçimlendirme (`FaturaBicimleyici`), çıktının gittiği yer (`Yazici`).

### O: açık/kapalı

`if (musteri_turu == "ogrenci")` zinciri, Ders 13.2'deki `switch` sorununun aynısı: her yeni indirim türü `toplam()`'ın kendisini değiştiriyor. İlke, sınıfın **yeni davranışlara açık** ama **kaynak kodunun değişikliğe kapalı** olmasını istiyor. Araç, Ders 13.10–13.11'deki soyut sınıf: indirimi bir arayüzün arkasına koy, her türü ayrı bir sınıf yap.

### D: bağımlılığın tersine çevrilmesi

`kaydet()`, `fopen`'a, yani somut bir mekanizmaya bağlı. İlke, üst düzey politikanın ("faturayı şu biçimde yaz") alt düzey ayrıntılara ("şu dosyaya, `fprintf` ile") değil, **ikisinin de bağlı olduğu bir soyutlamaya** bağlı olmasını istiyor. "Tersine çevirme" adı şuradan: düz tasarımda üst katman alt katmana bağlı (`Fatura → fopen`); düzeltilmiş tasarımda alt katman üst katmanın tanımladığı arayüze uyuyor (`FaturaBicimleyici → Yazici ← DosyaYazici`). Ders 13.11'deki `Yazici` arayüzü tam olarak buydu.

```cpp
// ---------------- SONRA ----------------
namespace sonra {
struct Kalem { std::string ad; double fiyat; int adet; };

// O: yeni indirim = yeni sinif; Fatura degismez
struct Indirim { virtual ~Indirim() = default; virtual double uygula(double t) const = 0; };
struct Yok       : Indirim { double uygula(double t) const override { return t; } };
struct Yuzde     : Indirim { double oran; explicit Yuzde(double o) : oran(o) {} double uygula(double t) const override { return t * (1 - oran); } };
struct EsikUstu  : Indirim { double esik, tutar; EsikUstu(double e, double u) : esik(e), tutar(u) {}
                             double uygula(double t) const override { return t > esik ? t - tutar : t; } };

// S: Fatura yalnizca hesaplar
class Fatura {
public:
    explicit Fatura(std::unique_ptr<Indirim> i) : indirim_(std::move(i)) {}
    void ekle(Kalem k) { kalemler_.push_back(std::move(k)); }
    const std::vector<Kalem> &kalemler() const { return kalemler_; }
    double ara_toplam() const { double t = 0; for (auto &k : kalemler_) t += k.fiyat * k.adet; return t; }
    double toplam() const { return indirim_->uygula(ara_toplam()); }
private:
    std::vector<Kalem> kalemler_;
    std::unique_ptr<Indirim> indirim_;
};

// D: bicimleyici somut bir dosyaya degil, bir soyutlamaya yaziyor (Ders 13.11'deki Yazici)
struct Yazici { virtual ~Yazici() = default; virtual void yaz(const std::string &s) = 0; };
struct DosyaYazici : Yazici {
    std::FILE *f;
    explicit DosyaYazici(const char *yol) : f(std::fopen(yol, "w")) {}
    ~DosyaYazici() override { if (f) std::fclose(f); }
    void yaz(const std::string &s) override { std::fputs(s.c_str(), f); }
};
struct BellekYazici : Yazici { std::string icerik; void yaz(const std::string &s) override { icerik += s; } };

// S: bicimlendirme ayri bir is
struct FaturaBicimleyici {
    static void yaz(const Fatura &fa, Yazici &y) {
        char t[64];
        for (auto &k : fa.kalemler()) { std::snprintf(t, sizeof t, "%-10s %3d x %8.2f\n", k.ad.c_str(), k.adet, k.fiyat); y.yaz(t); }
        std::snprintf(t, sizeof t, "TOPLAM %.2f\n", fa.toplam()); y.yaz(t);
    }
};
}

int main() {
    once::Fatura a; a.musteri_turu = "kurumsal";
    a.kalemler = { {"klavye", 450, 2}, {"fare", 120, 1} };
    a.kaydet("once.txt");
    std::printf("once:  toplam %.2f\n", a.toplam());

    using namespace sonra;
    Fatura b(std::make_unique<EsikUstu>(1000, 100));
    b.ekle({"klavye", 450, 2}); b.ekle({"fare", 120, 1});
    { DosyaYazici d("sonra.txt"); FaturaBicimleyici::yaz(b, d); }
    BellekYazici m; FaturaBicimleyici::yaz(b, m);          // sinamak icin dosyaya gerek yok
    std::printf("sonra: toplam %.2f, bellekteki cikti:\n%s", b.toplam(), m.icerik.c_str());
    Fatura c(std::make_unique<Yuzde>(0.10)); c.ekle({"kitap", 80, 3});
    std::printf("ogrenci: ara toplam %.2f, toplam %.2f\n", c.ara_toplam(), c.toplam());
}
```

```
$ clang++ -std=c++20 -Wall -O2 srp_ocp_dip.cpp -o s && ./s && diff once.txt sonra.txt && echo "dosyalar ayni"
once:  toplam 920.00
sonra: toplam 920.00, bellekteki cikti:
klavye       2 x   450.00
fare         1 x   120.00
TOPLAM 920.00
ogrenci: ara toplam 240.00, toplam 216.00
dosyalar ayni
```

Yeniden düzenleme (refactoring) davranışı değiştirmemeli: iki sürüm aynı toplamı ve **bayt bayt aynı** dosyayı üretiyor. Kazançlar:

- **Yeni bir indirim** (örneğin "3 al 2 öde") yeni bir sınıf, ve `Fatura`'nın tek satırı değişmiyor. Hatta Fatura başka bir kütüphanede derlenmiş olabilir.
- **Faturayı sınamak** artık dosya gerektirmiyor: `BellekYazici` çıktıyı bir string'e topluyor ve beklenen metinle karşılaştırılabiliyor (Ders 13.29'da GoogleTest ile).
- **Müşteri türü bir string olmaktan çıktı.** `"kurumsl"` gibi bir yazım hatası eskiden sessizce indirim vermiyordu; şimdi hangi indirimin kullanılacağı bir tipe bağlı ve derleyici denetliyor.

Bedeli: 1 sınıf yerine 8 tip, ve her `toplam()` çağrısında bir sanal çağrı. 30 satırlık bir betik için bu fazla. Hiç değişmeyecek bir kodu "değişmeye hazırlamak", Martin'in kendisinin "gereksiz karmaşıklık" (needless complexity) dediği koku.

---

## 2. L: Liskov'un yerine koyma ilkesi

Barbara Liskov'un 1987'de söylediği: S tipi T'nin alt tipiyse, T tipindeki nesnelerin kullanıldığı her yerde S tipindeki nesneler, **programın doğruluğunu bozmadan** kullanılabilmeli. "Bir türüdür" (is-a, Ders 13.9) ilişkisini derleyicinin kontrol ettiği tiplerden, **davranışa** genişletiyor.

Klasik bir tuzak:

```cpp
// lsp.cpp: Liskov -- "kare bir dikdortgendir" ama degistirilebilir dikdortgen degil
#include <cstdio>

namespace once {
class Dikdortgen {
public:
    virtual ~Dikdortgen() = default;
    virtual void genislik(double w) { w_ = w; }
    virtual void yukseklik(double h) { h_ = h; }
    double alan() const { return w_ * h_; }
protected:
    double w_ = 0, h_ = 0;
};
class Kare : public Dikdortgen {                 // degismez: w_ == h_
public:
    void genislik(double w) override { w_ = h_ = w; }
    void yukseklik(double h) override { w_ = h_ = h; }
};
}

// Dikdortgen'in sozlesmesine guvenen bir fonksiyon
static bool sina(once::Dikdortgen &d) {
    d.genislik(5);
    d.yukseklik(4);
    return d.alan() == 20;                        // genislik, yukseklik'ten bagimsiz olmali
}

namespace sonra {                                 // degismez nesneler: sozlesme catismiyor
struct Sekil { virtual ~Sekil() = default; virtual double alan() const = 0; };
struct Dikdortgen final : Sekil { double w, h; Dikdortgen(double a, double b) : w(a), h(b) {} double alan() const override { return w * h; }
                                  Dikdortgen genislikli(double yeni) const { return {yeni, h}; } };
struct Kare final : Sekil { double a; explicit Kare(double x) : a(x) {} double alan() const override { return a * a; }
                            Dikdortgen genislikli(double yeni) const { return {yeni, a}; } };   // sonuc artik kare degil
}

int main() {
    once::Dikdortgen d; once::Kare k;
    std::printf("once:  Dikdortgen sinavi %s, Kare sinavi %s (alan %.0f)\n",
                sina(d) ? "gecti" : "kaldi", sina(k) ? "gecti" : "kaldi", k.alan());
    sonra::Kare k2(4);
    auto r = k2.genislikli(5);
    std::printf("sonra: Kare(4).genislikli(5) bir Dikdortgen, alan %.0f; kare hala %.0f\n", r.alan(), k2.alan());
}
```

```
$ clang++ -std=c++20 -Wall -O2 lsp.cpp -o lsp && ./lsp
once:  Dikdortgen sinavi gecti, Kare sinavi kaldi (alan 16)
sonra: Kare(4).genislikli(5) bir Dikdortgen, alan 20; kare hala 16
```

Matematikte her kare bir dikdörtgen. Ama `once::Dikdortgen` matematiksel bir dikdörtgen değil, **değiştirilebilir** bir dikdörtgen, ve sözleşmesinde yazılı olmayan bir vaat var: "genişliği değiştirmek yüksekliği değiştirmez". Kare kendi değişmezini (`w_ == h_`) korumak için bu vaadi çiğnemek zorunda. Sonuç: Dikdortgen için yazılmış ve onun için doğru olan `sina`, bir Kare verilince yanlış cevap veriyor (alan 20 değil 16). Kare'yi kullanan kod, gerçek tipe bakmak (Ders 13.13'teki `dynamic_cast`) zorunda kalıyor, ve bu Açık/Kapalı ilkesini de bozuyor.

Liskov ilkesini, Ders 13.1'deki sözleşme diliyle söylemek mümkün (Meyer'in "Design by Contract"ı):

- Türetilmiş sınıf, temelin **ön koşullarını güçlendiremez** (temelin kabul ettiği her girdiyi kabul etmeli).
- Türetilmiş sınıf, temelin **son koşullarını zayıflatamaz** (temelin verdiği her sözü vermeli: burada "yüksekliğe dokunmam").
- Temelin **değişmezleri** türetilmişte de geçerli olmalı.

Bir sonraki bölümdeki `BasitYazici::tara()`'nın istisna fırlatması da aynı ilkenin ihlali: temel "tarar" diyor, türetilmiş "taramam" diyor.

Çözüm, hiyerarşiyi yeniden düşünmek. Değiştirilebilir bir Kare'nin değiştirilebilir bir Dikdortgen olmadığını kabul edip ikisini kardeş yapmak, ya da nesneleri **değişmez** yapmak: `sonra` sürümünde genişliği değiştirmek yeni bir nesne üretiyor. Bir kareyi "genişletmenin" sonucu bir dikdörtgen, ve bu tipte açıkça görünüyor. Matematikteki "her kare bir dikdörtgendir" ilişkisi değişmez nesnelerde sorunsuz: değer tipleri, Liskov ilkesiyle çok daha iyi geçiniyor.

---

## 3. I: arayüz ayrımı

```cpp
// isp.cpp: sisman bir arayuzun bolunmesi
#include <cstdio>
#include <stdexcept>

namespace once {
struct Cihaz {                                       // her cihaz her seyi yapmak zorunda
    virtual ~Cihaz() = default;
    virtual void yazdir(const char *) = 0;
    virtual void tara() = 0;
    virtual void faksla(const char *) = 0;
};
struct BasitYazici : Cihaz {
    void yazdir(const char *s) override { std::printf("  yazdir: %s\n", s); }
    void tara() override { throw std::logic_error("BasitYazici tarayamaz"); }     // zorla yazilmis
    void faksla(const char *) override { throw std::logic_error("BasitYazici fakslayamaz"); }
};
}

namespace sonra {
struct Yazdirici { virtual ~Yazdirici() = default; virtual void yazdir(const char *) = 0; };
struct Tarayici  { virtual ~Tarayici()  = default; virtual void tara() = 0; };
struct BasitYazici : Yazdirici { void yazdir(const char *s) override { std::printf("  yazdir: %s\n", s); } };
struct CokIslevli : Yazdirici, Tarayici {          // Ders 13.12: arayuzlerden coklu kalitim
    void yazdir(const char *s) override { std::printf("  [cok islevli] yazdir: %s\n", s); }
    void tara() override { std::printf("  [cok islevli] tara\n"); }
};
void belge_bas(Yazdirici &y) { y.yazdir("rapor.pdf"); }   // yalnizca ihtiyaci olani istiyor
}

int main() {
    once::BasitYazici a;
    once::Cihaz &c = a;
    c.yazdir("rapor.pdf");
    try { c.tara(); } catch (const std::exception &h) { std::printf("  calisma aninda: %s\n", h.what()); }

    sonra::BasitYazici b; sonra::CokIslevli m;
    sonra::belge_bas(b); sonra::belge_bas(m); m.tara();
    std::printf("sizeof: once::BasitYazici %zu, sonra::BasitYazici %zu, CokIslevli %zu\n",
                sizeof(once::BasitYazici), sizeof(sonra::BasitYazici), sizeof(sonra::CokIslevli));
}
```

```
$ clang++ -std=c++20 -Wall -O2 isp.cpp -o isp && ./isp
  yazdir: rapor.pdf
  calisma aninda: BasitYazici tarayamaz
  yazdir: rapor.pdf
  [cok islevli] yazdir: rapor.pdf
  [cok islevli] tara
sizeof: once::BasitYazici 8, sonra::BasitYazici 8, CokIslevli 16
```

Şişman `Cihaz` arayüzü, yalnızca yazdırabilen bir cihazı bile `tara` ve `faksla` yazmaya zorluyor. Yazılan "uygulama" bir istisna fırlatmaktan ibaret, ve hata **çalışma anında**, belki müşterinin elinde ortaya çıkıyor. Arayüzü küçük, tutarlı parçalara bölünce:

```
$ clang++ -std=c++20 -c isp_hata.cpp        # void f(sonra::BasitYazici &b) { b.tara(); }
isp_hata.cpp:2:34: error: no member named 'tara' in 'sonra::BasitYazici'
```

Aynı hata artık **derleme anında**. Her istemci (`belge_bas`) yalnızca ihtiyacı olan arayüzü istiyor ve yalnızca ona bağımlı: `Tarayici` arayüzü değişse `belge_bas` yeniden derlenmiyor bile. Çok işlevli cihaz iki arayüzü birden uyguluyor (Ders 13.12'deki çoklu kalıtım: iki vptr, 16 bayt).

---

## 4. Ne zaman uygulamamalı

SOLID ilkeleri, **değişmesi beklenen** kodun maliyetini düşürmek için var. Hepsinin ortak bedeli **dolaylılık**: daha fazla tip, daha fazla dosya, sanal çağrılar, ve bir davranışı bulmak için daha fazla atlama.

- **Değişim ekseni belli değilse bekle.** İlk sürümde `if (musteri_turu == "ogrenci")` gayet iyi. Üçüncü indirim türü geldiğinde soyutlamaya geçmek, hangi eksende değiştiğini görmüş olarak yapılan bir karar. "Üç kuralı": aynı şeyi üçüncü kez yazarken soyutla.
- **Performansın önemli olduğu iç döngülerde** sanal çağrının ve dolaylılığın bir bedeli var (Ders 13.2, 13.13). Derleyiciler bu yüzden AST düğümlerinde Açık/Kapalı'yı bilinçli olarak tersine uyguluyor: düğüm tipleri kapalı, işlemler açık (Ders 13.17'deki Visitor).
- **İlkeler OOP'ye özgü değil.** Tek sorumluluk ve bağımlılığın tersine çevrilmesi C'de de uygulanıyor: Ders 8.1'deki ADT'ler ve Ders 13.2'deki fonksiyon pointer tabloları aynı fikirleri sınıfsız gerçekleştiriyordu. C++'ta şablonlarla (Ders 13.19–13.21) aynı ilkeler, sanal çağrı olmadan, derleme zamanında uygulanabiliyor.

---

## Alıştırmalar

**1** – `sonra::Fatura`'ya "3 al 2 öde" indirimi ekle: en ucuz her üç kalemden biri bedava. Bunu `Indirim` arayüzüyle yapabiliyor musun? Arayüzün yalnızca ara toplamı alması yetiyor mu? Arayüzü nasıl değiştirirdin, ve bu değişiklik Açık/Kapalı ilkesi hakkında ne söylüyor?

**2** – `FaturaBicimleyici`'nın bir CSV sürümünü yaz. Yeni biçim için Fatura'ya ya da Yazici'ya dokunman gerekti mi? Bir "biçimleyici" arayüzü çıkarmak ne zaman anlamlı olur?

**3** – Ders 13.6'daki `std::vector<Dizgi>` düşün: bir `Dizgi`'yi `Kisi`'de üye olarak kullanmak ile `class Kisi : public Dizgi` arasındaki farkı Liskov açısından tartış. Bir kişi bir dizgi midir?

**4** – `std::ostream`'in `<<` operatörleri ve `std::istream` sınıfları SOLID'in hangi ilkelerine uyuyor, hangilerini çiğniyor? (İpucu: `std::iostream`'deki elmas, Ders 13.12.)

**5** – Bağımlılığın tersine çevrilmesini **sanal fonksiyon olmadan**, şablonla yap: `template <class Y> void bicimle(const Fatura &, Y &y)` ve `Y`'nin yalnızca bir `yaz(const std::string &)` üyesi olması gereksin. Sanal sürümle farkları neler (derleme süresi, kod boyutu, çalışma anında seçim)?

<details>
<summary>Cevaplar</summary>

**1** – Hayır: "3 al 2 öde" kalemleri görmek zorunda, yalnızca ara toplam yetmez. Arayüzü `virtual double uygula(const std::vector<Kalem> &, double ara) const` yapmak, **bütün** var olan indirimleri değiştirmeyi gerektirir. Açık/Kapalı ilkesi ancak doğru eksene göre tasarlanmış bir soyutlama için çalışıyor: soyutlamanın kendisi de değişebilir, ve ilk tasarım her ekseni öngöremez. Bu yüzden soyutlamaları ancak değişim ekseni görülünce eklemek akıllıca.

**2** – Hiçbirine dokunmadan, yeni bir `FaturaCsvBicimleyici::yaz(const Fatura &, Yazici &)` yazılır. Ortak bir `Bicimleyici` arayüzü, programın **çalışma anında** biçim seçmesi gerektiğinde (komut satırı seçeneği, kullanıcı ayarı) anlamlı; seçim derleme anında yapılıyorsa iki ayrı fonksiyon yetiyor.

**3** – Bir kişi bir dizgi değil: `Kisi`, `Dizgi`'nin bütün arayüzünü (`ekle`, `buyuk_harf`, ...) miras alır ve bir dizginin beklendiği her yerde kullanılabilir hale gelir; bu anlamsız. Kişinin bir adı **var** ("has-a"): üye. Kalıtımı yalnızca gerçek bir "is-a" ve Liskov uyumlu davranış için kullan; kod paylaşımı için birleştirme (composition) neredeyse her zaman doğrusu.

**4** – Uyduğu: Açık/Kapalı (yeni tipler için `operator<<` yazmak, akım sınıflarına dokunmadan yazdırmayı genişletiyor), Bağımlılığın Tersine Çevrilmesi (`std::ostream` bir soyutlama, arkasında dosya, string ya da konsol akım tamponu `std::streambuf`). Çiğnediği: Tek Sorumluluk (akım sınıfları biçimlendirme, yerelleştirme, hata durumu ve tamponlamayı birlikte yönetiyor), Arayüz Ayrımı (`std::iostream` hem okuma hem yazma arayüzünü taşıyor ve sanal kalıtıma ihtiyaç duyuyor).

**5** – Şablon sürümü her `Y` için ayrı bir `bicimle` kopyası üretiyor (Ders 13.19'daki örnekleme), çağrılar doğrudan ve satır içine alınabiliyor, sanal çağrı yok. Ama yazıcı derleme anında seçilmek zorunda: bir dosyadan okunan ayara göre çalışma anında seçemezsin. Hata mesajları da bir `Y`'nin `yaz` üyesi yoksa şablonun içinden geliyor ve uzun (Ders 13.21'deki concepts bunu düzeltiyor). Bu ödünleşme, Ders 13.11'in son bölümündeki tablonun bir örneği.

</details>

---

## Kaynaklar

- Robert C. Martin, *Agile Software Development: Principles, Patterns, and Practices*, 2002, Bölüm 8–12 (beş ilke, her biri için bir bölüm).
- Robert C. Martin, *Clean Architecture*, 2017, Bölüm 7–11 (tek sorumluluğun "aktör" tanımıyla yeniden yazılmış hali).
- Barbara Liskov, "Data Abstraction and Hierarchy", OOPSLA 1987 Keynote; Barbara Liskov ve Jeannette Wing, "A Behavioral Notion of Subtyping", *ACM TOPLAS*, 16(6), 1994.
- Bertrand Meyer, *Object-Oriented Software Construction* (2. baskı), Bölüm 3.3 (açık/kapalı ilkesinin ilk hali) ve 16 (sözleşmeler ve kalıtım).
- Martin Fowler, *Refactoring* (2. baskı), 2018 (davranışı koruyarak yeniden düzenleme ve "kod kokuları").

**Sıradaki ders:** Tasarım kalıpları 1. Factory, Builder ve Singleton; özellikle sonuncusunun neden bir "anti-kalıp" sayıldığı.
