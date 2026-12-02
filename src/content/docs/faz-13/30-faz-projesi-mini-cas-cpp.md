---
title: "13.30 Faz projesi: C++'ta mini CAS"
description: "Faz 12'deki mini CAS'ı bu fazın araçlarıyla yeniden yazmak: tek bir Ziyaretci arayüzünün etrafında yedi düğüm tipi, shared_ptr<const> ile değişmez ve paylaşılan düğümler, her işlemin (yazdırma, değerlendirme, türev, sadeleştirme, sayma) ayrı bir dosyada ayrı bir ziyaretçi olması; __int128 ile taşmayı denetleyen Kesir; özyinelemeli inişli ayrıştırıcı ve std::function ile komut kancası; oturum: 1/3 + 1/6 = 1/2, x*x*x = x^3, türevler, hata mesajları; 20000 rastgele ifadede sadeleştirme ve türevin ASan + UBSan altında sınanması; ham pointer anahtarlı önbellekte adresin yeniden kullanılmasıyla oluşan ABA hatası ve onun iki derlemenin farklı düğüm sayısı vermesiyle bulunması; paylaşım sayesinde 10. türevin 5 milyar düğümlük ağaç yerine 120228 düğüm ve 42 MB olması (Ders 12.13'te 8. türevde bellek bitiyordu), değerlerin Taylor serileriyle on basamakta doğrulanması."
---

Ders 12.14'te Faz 12'nin bütün parçalarını, 1900 satır C ile bir komut satırı cebir sistemine bağladık. Bu faz projesi aynı sistemin **ifade katmanını** (ağaç, ayrıştırma, yazdırma, sadeleştirme, türev) bu fazda öğrendiklerimizle yeniden yazıyor. Amaç C kodunu satır satır C++'a çevirmek değil, aynı sorunun nesne yönelimli ve modern C++ ile nasıl **farklı** çözüldüğünü görmek. Ve bir yan kazanç: Ders 12.13'ün sonunda bizi durduran **ifade şişmesi** sorunu, bu fazın bir aracıyla, akıllı pointer'larla, büyük ölçüde ortadan kalkıyor.

---

## 1. Tasarım

```
  cas.cpp           komut satiri, tanimlar, komutlar (turev, degerle, boyut)        66 satir
  ayristirici.*     metin -> agac, ozyinelemeli inis (12.11)                       69
  ------------------------------------------------------------------------------------
  turev.cpp         Ziyaretci: sembolik turev, paylasimli (12.13)                   70
  sadele.cpp        Ziyaretci: kural tabanli sadelestirme (12.12)                  119
  yazdir.cpp        Ziyaretci: oncelikli yazdirma ve dugum sayma                    53
  degerle.cpp       Ziyaretci: double degerlendirme                                 31
  ------------------------------------------------------------------------------------
  ifade.hpp         7 dugum tipi, Ziyaretci arayuzu, kurucular                      54
  kesir.hpp         tasma denetimli kesir (12.6)                                    41
  ------------------------------------------------------------------------------------
                                                                           toplam  503
```

Fazın dersleri, tasarımın her kararında:

| karar | ders |
| --- | --- |
| düğümler bir sınıf hiyerarşisi, işlemler ayrı ziyaretçiler | 13.10, 13.17 |
| her işlem kendi dosyasında, yalnızca `ifade.hpp`'ye bağlı | 13.15 (tek sorumluluk, açık/kapalı) |
| düğümler **değişmez** ve `std::shared_ptr<const Ifade>` ile paylaşılıyor | 13.24 |
| hiçbir sınıf yıkıcı, kopya ya da taşıma yazmıyor | 13.7 (sıfırın kuralı) |
| `Kesir` operatörleri, `<=>` | 13.8 |
| hatalı girdi, sıfıra bölme, taşma: istisnalar | 13.14 |
| ayrıştırıcının komutları bilmemesi: `std::function` kancası | 13.23 |
| `CMakeLists.txt`, kütüphane + program, temizleyici seçeneği | 13.29 |

En önemli karar **değişmezlik**. Ders 12.11'deki C ağacında her düğümün tek bir sahibi vardı ve bir alt ağacı iki yerde kullanmak onu **kopyalamak** demekti (`i_kopya`). Burada bir düğüm kurulduktan sonra hiç değişmiyor (`const Ifade`), bu yüzden onu birden çok ebeveynin paylaşması güvenli: kimse onu diğerlerinin altından değiştiremez. `shared_ptr` paylaşılan sahipliği ve son kullanıcı bırakınca silmeyi hallediyor. Bunun türev üzerindeki etkisini bölüm 5'te göreceğiz.

---

## 2. Çekirdek

```cpp
// kesir.hpp: tasmayi denetleyen 64 bitlik kesir (Ders 12.6'nin C++ hali)
#pragma once
#include <compare>
#include <cstdint>
#include <stdexcept>
#include <string>

class Kesir {
public:
    Kesir(int64_t p = 0, int64_t q = 1) {
        if (q == 0) throw std::domain_error("sifira bolme");
        if (q < 0) { p = -p; q = -q; }
        int64_t g = ebob(p < 0 ? -p : p, q);
        p_ = p / g; q_ = q / g;
    }
    int64_t pay() const { return p_; }
    int64_t payda() const { return q_; }
    bool tamsayi_mi() const { return q_ == 1; }
    double ondalik() const { return double(p_) / double(q_); }
    std::string metin() const { return q_ == 1 ? std::to_string(p_) : std::to_string(p_) + "/" + std::to_string(q_); }

    friend Kesir operator+(Kesir a, Kesir b) { return yap(K(a.p_) * b.q_ + K(b.p_) * a.q_, K(a.q_) * b.q_); }
    friend Kesir operator-(Kesir a, Kesir b) { return yap(K(a.p_) * b.q_ - K(b.p_) * a.q_, K(a.q_) * b.q_); }
    friend Kesir operator*(Kesir a, Kesir b) { return yap(K(a.p_) * b.p_, K(a.q_) * b.q_); }
    friend Kesir operator/(Kesir a, Kesir b) { if (b.p_ == 0) throw std::domain_error("sifira bolme"); return yap(K(a.p_) * b.q_, K(a.q_) * b.p_); }
    Kesir operator-() const { return Kesir(-p_, q_); }
    friend bool operator==(const Kesir &, const Kesir &) = default;
    friend std::strong_ordering operator<=>(Kesir a, Kesir b) { return K(a.p_) * b.q_ <=> K(b.p_) * a.q_; }
private:
    using K = __int128;                                    // ara sonuclar icin 128 bit
    int64_t p_, q_;
    static int64_t ebob(int64_t a, int64_t b) { while (b) { int64_t t = a % b; a = b; b = t; } return a ? a : 1; }
    static Kesir yap(K p, K q) {                           // 128 bitten sadelestirip 64 bite sigdir
        if (q < 0) { p = -p; q = -q; }
        K a = p < 0 ? -p : p, b = q;
        while (b) { K t = a % b; a = b; b = t; }
        if (a > 1) { p /= a; q /= a; }
        if (p > INT64_MAX || p < -INT64_MAX || q > INT64_MAX) throw std::overflow_error("kesir 64 bite sigmiyor");
        return Kesir((int64_t)p, (int64_t)q);
    }
};
```

Faz 12'deki büyük sayılar yerine 64 bitlik pay ve payda: ara sonuçlar 128 bitte (`__int128`, Clang ve GCC'nin uzantısı) hesaplanıp sadeleştiriliyor, ve sonuç 64 bite sığmıyorsa bir istisna fırlıyor. Taşma **sessizce** yanlış bir sonuç vermiyor (Ders 3'teki işaretli taşmanın tanımsızlığı). Alıştırma 1, Ders 13.8'deki `BigInt`'i buraya takmak.

```cpp
// ifade.hpp: degismez ifade agaci. Dugumler shared_ptr<const> ile paylasilir: agac aslinda bir DAG.
#pragma once
#include <memory>
#include <string>
#include "kesir.hpp"

struct Sayi; struct Degisken; struct Topla; struct Carp; struct Bol; struct Us; struct Fonk;

struct Ziyaretci {                                         // Ders 13.17
    virtual ~Ziyaretci() = default;
    virtual void ziyaret(const Sayi &) = 0;
    virtual void ziyaret(const Degisken &) = 0;
    virtual void ziyaret(const Topla &) = 0;
    virtual void ziyaret(const Carp &) = 0;
    virtual void ziyaret(const Bol &) = 0;
    virtual void ziyaret(const Us &) = 0;
    virtual void ziyaret(const Fonk &) = 0;
};

struct Ifade {
    virtual ~Ifade() = default;
    virtual void kabul(Ziyaretci &z) const = 0;
};
using IP = std::shared_ptr<const Ifade>;                   // Ders 13.24: paylasilan, degismez

#define KABUL void kabul(Ziyaretci &z) const override { z.ziyaret(*this); }
struct Sayi : Ifade     { Kesir k; explicit Sayi(Kesir x) : k(x) {} KABUL };
struct Degisken : Ifade { std::string ad; explicit Degisken(std::string a) : ad(std::move(a)) {} KABUL };
struct Topla : Ifade    { IP a, b; Topla(IP x, IP y) : a(std::move(x)), b(std::move(y)) {} KABUL };
struct Carp : Ifade     { IP a, b; Carp(IP x, IP y) : a(std::move(x)), b(std::move(y)) {} KABUL };
struct Bol : Ifade      { IP a, b; Bol(IP x, IP y) : a(std::move(x)), b(std::move(y)) {} KABUL };
struct Us : Ifade       { IP taban, us; Us(IP x, IP y) : taban(std::move(x)), us(std::move(y)) {} KABUL };
struct Fonk : Ifade     { std::string ad; IP arg; Fonk(std::string f, IP x) : ad(std::move(f)), arg(std::move(x)) {} KABUL };
#undef KABUL

// kurucular (Ders 13.16'daki fabrika fonksiyonlari)
inline IP sayi(Kesir k) { return std::make_shared<const Sayi>(k); }
inline IP deg(std::string a) { return std::make_shared<const Degisken>(std::move(a)); }
inline IP topla(IP a, IP b) { return std::make_shared<const Topla>(std::move(a), std::move(b)); }
inline IP carp(IP a, IP b) { return std::make_shared<const Carp>(std::move(a), std::move(b)); }
inline IP bol(IP a, IP b) { return std::make_shared<const Bol>(std::move(a), std::move(b)); }
inline IP us(IP a, IP b) { return std::make_shared<const Us>(std::move(a), std::move(b)); }
inline IP fonk(std::string f, IP a) { return std::make_shared<const Fonk>(std::move(f), std::move(a)); }
inline IP eksi(IP a) { return carp(sayi(-1), std::move(a)); }
inline IP cikar(IP a, IP b) { return topla(std::move(a), eksi(std::move(b))); }

// islemler (her biri ayri bir ziyaretci, ayri bir dosyada)
std::string yaz(const IP &e);                                        // yazdir.cpp
double degerle(const IP &e, const std::string &x, double deger);     // degerle.cpp
IP turev(const IP &e, const std::string &x);                         // turev.cpp
IP sadelestir(const IP &e);                                          // sadele.cpp
struct Sayim { size_t agac, dag; };                                  // dugum sayisi: agac olarak, paylasilan (DAG) olarak
Sayim say(const IP &e);                                              // yazdir.cpp
const Kesir *sabit_mi(const IP &e);                                  // sadele.cpp: Sayi ise degeri
```

Yedi düğüm tipi, Ders 13.17'deki gibi her biri tek satırlık bir `kabul` ile. Fark, çocukların tipi: `std::unique_ptr<Ifade>` yerine `std::shared_ptr<const Ifade>`. `const`, düğümlerin değişmez olduğunu derleyiciye de söylüyor: bir ziyaretçi bir düğümü değiştirmeye kalksa derlenmez. Çıkarma (`cikar`) ve tekli eksi (`eksi`) ayrı düğüm değil, `a + (-1)*b`: kuralların sayısını azaltan bir **kanonik biçim** (Ders 12.12).

Dosyanın sonundaki bildirimler, sistemin bütün dış arayüzü. Hangi işlemin hangi ziyaretçiyle yapıldığı, `ifade.hpp`'yi kullanan kimseyi ilgilendirmiyor: ziyaretçi sınıfları birer `.cpp` dosyasının adsız isim alanında (Ders 13.28), dışarıya sembol bile vermiyor.

---

## 3. Dört ziyaretçi

**Yazdırma.** Her ziyaret, yazdığı ifadenin öncelik düzeyini de bırakıyor, ve ebeveyn gerekirse parantez ekliyor. `a + (-3)*b`, `a - 3*b` olarak yazılıyor.

```cpp
// yazdir.cpp: oncelige gore parantezleyen yazdirici ve dugum sayaci
#include <unordered_set>
#include "ifade.hpp"

namespace {
enum Oncelik { TOPLAMA = 1, CARPMA = 2, EKSI = 3, USSEL = 4, ATOM = 5 };

struct Yazdirici : Ziyaretci {
    std::string s;
    int onc = ATOM;                                        // son yazilan ifadenin onceligi
    std::string alt(const IP &e, int gereken) {
        Yazdirici y; e->kabul(y);
        return y.onc < gereken ? "(" + y.s + ")" : y.s;
    }
    void ziyaret(const Sayi &n) override { s = n.k.metin(); onc = n.k.tamsayi_mi() && n.k.pay() >= 0 ? ATOM : CARPMA; }
    void ziyaret(const Degisken &n) override { s = n.ad; onc = ATOM; }
    void ziyaret(const Topla &n) override {
        auto sb = alt(n.b, TOPLAMA + 1);                   // a + (-1)*b  ->  a - b
        if (auto c = dynamic_cast<const Carp *>(n.b.get()); c && sabit_mi(c->a) && sabit_mi(c->a)->pay() < 0) {
            Kesir k = -*sabit_mi(c->a);                    // a + (-3)*b  ->  a - 3*b
            s = alt(n.a, TOPLAMA) + " - " + (k == Kesir(1) ? alt(c->b, TOPLAMA + 1) : k.metin() + "*" + alt(c->b, CARPMA + 1));
        }
        else if (auto k = sabit_mi(n.b); k && k->pay() < 0)
            s = alt(n.a, TOPLAMA) + " - " + (-*k).metin();
        else s = alt(n.a, TOPLAMA) + " + " + sb;
        onc = TOPLAMA;
    }
    void ziyaret(const Carp &n) override {
        if (auto k = sabit_mi(n.a); k && *k == Kesir(-1)) { s = "-" + alt(n.b, EKSI); onc = EKSI; return; }
        s = alt(n.a, CARPMA) + "*" + alt(n.b, CARPMA + 1); onc = CARPMA;
    }
    void ziyaret(const Bol &n) override { s = alt(n.a, CARPMA) + "/" + alt(n.b, CARPMA + 1); onc = CARPMA; }
    void ziyaret(const Us &n) override { s = alt(n.taban, ATOM) + "^" + alt(n.us, ATOM); onc = USSEL; }
    void ziyaret(const Fonk &n) override { s = n.ad + "(" + yaz(n.arg) + ")"; onc = ATOM; }
};

struct Sayac : Ziyaretci {                                 // agac boyutu ve tekil dugum sayisi
    size_t agac = 0;
    std::unordered_set<const Ifade *> gorulen;
    void gez(const IP &e) { e->kabul(*this); }
    void say(const Ifade &n) { agac++; gorulen.insert(&n); }
    void ziyaret(const Sayi &n) override { say(n); }
    void ziyaret(const Degisken &n) override { say(n); }
    void ziyaret(const Topla &n) override { say(n); gez(n.a); gez(n.b); }
    void ziyaret(const Carp &n) override { say(n); gez(n.a); gez(n.b); }
    void ziyaret(const Bol &n) override { say(n); gez(n.a); gez(n.b); }
    void ziyaret(const Us &n) override { say(n); gez(n.taban); gez(n.us); }
    void ziyaret(const Fonk &n) override { say(n); gez(n.arg); }
};
}

std::string yaz(const IP &e) { Yazdirici y; e->kabul(y); return y.s; }
Sayim say(const IP &e) { Sayac s; s.gez(e); return {s.agac, s.gorulen.size()}; }
```

`Sayac`, ağacı iki şekilde sayıyor: **ağaç olarak** (bir düğüm iki ebeveyni varsa iki kez sayılır, yani ağaç "açılsaydı" kaç düğüm olurdu) ve **paylaşımlı olarak** (bellekteki farklı düğüm nesnelerinin sayısı, bir `unordered_set` ile adreslere bakarak). İkisi arasındaki fark bölüm 5'in konusu.

**Değerlendirme.**

```cpp
// degerle.cpp: ifadeyi bir noktada double olarak hesapla
#include <cmath>
#include <stdexcept>
#include "ifade.hpp"

namespace {
struct Degerlendirici : Ziyaretci {
    const std::string &x; double deger, sonuc = 0;
    Degerlendirici(const std::string &d, double v) : x(d), deger(v) {}
    double h(const IP &e) { e->kabul(*this); return sonuc; }
    void ziyaret(const Sayi &n) override { sonuc = n.k.ondalik(); }
    void ziyaret(const Degisken &n) override {
        if (n.ad == "pi") { sonuc = M_PI; return; }
        if (n.ad == "e")  { sonuc = M_E; return; }
        if (n.ad != x) throw std::runtime_error("degeri bilinmeyen degisken: " + n.ad);
        sonuc = deger;
    }
    void ziyaret(const Topla &n) override { double a = h(n.a); sonuc = a + h(n.b); }
    void ziyaret(const Carp &n) override { double a = h(n.a); sonuc = a * h(n.b); }
    void ziyaret(const Bol &n) override { double a = h(n.a); sonuc = a / h(n.b); }
    void ziyaret(const Us &n) override { double a = h(n.taban); sonuc = std::pow(a, h(n.us)); }
    void ziyaret(const Fonk &n) override {
        double a = h(n.arg);
        if (n.ad == "sin") sonuc = std::sin(a); else if (n.ad == "cos") sonuc = std::cos(a);
        else if (n.ad == "exp") sonuc = std::exp(a); else if (n.ad == "ln") sonuc = std::log(a);
        else throw std::runtime_error("bilinmeyen fonksiyon: " + n.ad);
    }
};
}

double degerle(const IP &e, const std::string &x, double deger) { Degerlendirici d(x, deger); return d.h(e); }
```

**Türev.** Ders 12.13'ün kuralları, ama bir farkla:

```cpp
// turev.cpp: Ders 12.13'un kurallari, bu kez paylasimli: alt ifadeler kopyalanmiyor, ayni dugum paylasiliyor
#include <stdexcept>
#include <unordered_map>
#include "ifade.hpp"

namespace {
bool icerir(const IP &e, const std::string &x);

struct Iceren : Ziyaretci {                                // e, x'e bagli mi?
    const std::string &x; bool evet = false;
    explicit Iceren(const std::string &d) : x(d) {}
    void ziyaret(const Sayi &) override {}
    void ziyaret(const Degisken &n) override { evet = n.ad == x; }
    void ziyaret(const Topla &n) override { evet = icerir(n.a, x) || icerir(n.b, x); }
    void ziyaret(const Carp &n) override { evet = icerir(n.a, x) || icerir(n.b, x); }
    void ziyaret(const Bol &n) override { evet = icerir(n.a, x) || icerir(n.b, x); }
    void ziyaret(const Us &n) override { evet = icerir(n.taban, x) || icerir(n.us, x); }
    void ziyaret(const Fonk &n) override { evet = icerir(n.arg, x); }
};
bool icerir(const IP &e, const std::string &x) { Iceren i(x); e->kabul(i); return i.evet; }

struct Turev : Ziyaretci {
    const std::string &x;
    const IP *su_an = nullptr;                             // ziyaret edilen dugumun kendisi (paylasmak icin)
    IP sonuc;
    std::unordered_map<const Ifade *, std::pair<IP, IP>> onbellek;   // ayni alt ifadenin turevini bir kez al; anahtar canli tutulur
    explicit Turev(const std::string &d) : x(d) {}
    IP d(const IP &e) {
        if (auto it = onbellek.find(e.get()); it != onbellek.end()) return it->second.second;
        const IP *onceki = su_an; su_an = &e;
        e->kabul(*this);
        su_an = onceki;
        onbellek[e.get()] = {e, sonuc};
        return sonuc;
    }
    void ziyaret(const Sayi &) override { sonuc = sayi(0); }
    void ziyaret(const Degisken &n) override { sonuc = sayi(n.ad == x ? 1 : 0); }
    void ziyaret(const Topla &n) override { auto da = d(n.a); sonuc = topla(da, d(n.b)); }
    void ziyaret(const Carp &n) override {                 // (uv)' = u'v + uv'   -- u ve v kopyalanmiyor, paylasiliyor
        auto du = d(n.a), dv = d(n.b);
        sonuc = topla(carp(du, n.b), carp(n.a, dv));
    }
    void ziyaret(const Bol &n) override {                  // (u/v)' = (u'v - uv') / v^2
        auto du = d(n.a), dv = d(n.b);
        sonuc = bol(cikar(carp(du, n.b), carp(n.a, dv)), us(n.b, sayi(2)));
    }
    void ziyaret(const Us &n) override {
        const IP &e = *su_an;
        if (!icerir(n.us, x)) {                            // (u^c)' = c u^(c-1) u'
            sonuc = carp(carp(n.us, us(n.taban, cikar(n.us, sayi(1)))), d(n.taban));
        } else if (!icerir(n.taban, x)) {                  // (a^v)' = a^v ln(a) v'
            sonuc = carp(carp(e, fonk("ln", n.taban)), d(n.us));
        } else {                                           // (u^v)' = u^v (v' ln u + v u'/u)
            sonuc = carp(e, topla(carp(d(n.us), fonk("ln", n.taban)), bol(carp(n.us, d(n.taban)), n.taban)));
        }
    }
    void ziyaret(const Fonk &n) override {                 // zincir kurali
        const IP &e = *su_an;
        IP f;
        if (n.ad == "sin") f = fonk("cos", n.arg);
        else if (n.ad == "cos") f = eksi(fonk("sin", n.arg));
        else if (n.ad == "exp") f = e;                     // exp(u)' = exp(u) u': dugumun kendisi paylasiliyor
        else if (n.ad == "ln") f = bol(sayi(1), n.arg);
        else throw std::runtime_error("turevi bilinmeyen fonksiyon: " + n.ad);
        sonuc = carp(f, d(n.arg));
    }
};
}

IP turev(const IP &e, const std::string &x) { Turev t(x); return t.d(e); }
```

C sürümünde çarpım kuralı `IKI(CARP, D(u), K(v))` diyordu: `K` = `i_kopya`, $v$'nin **derin kopyası**. Burada `carp(du, n.b)`: `n.b` bir `shared_ptr`, ve onu yeni düğüme koymak bir referans sayacı artırımı. $u$ ve $v$ kopyalanmıyor, **paylaşılıyor**. `exp(u)' = exp(u) u'` kuralında `f = e`: türev, düğümün **kendisini** gösteriyor. Bir de önbellek: aynı alt ifadenin türevi bir kez alınıyor ve sonraki her istekte aynı sonuç düğümü döndürülüyor. Paylaşılan bir alt ifadenin türevi de paylaşılıyor.

**Sadeleştirme.** Aşağıdan yukarı: önce çocukları sadeleştir, sonra düğüme bir dizi kural uygula. Ders 12.12'deki kural tablosunun bir altkümesi, ve benzer terimleri birleştiren iki genelleme (`katsayi` ve `ussu`): $k_1 A + k_2 A \to (k_1 + k_2) A$ ve $A^m A^n \to A^{m+n}$.

```cpp
// sadele.cpp: asagidan yukari kural tabanli sadelestirme (Ders 12.12'nin bir altkumesi)
#include <stdexcept>
#include <unordered_map>
#include <utility>
#include "ifade.hpp"

const Kesir *sabit_mi(const IP &e) { auto s = dynamic_cast<const Sayi *>(e.get()); return s ? &s->k : nullptr; }

namespace {
bool sifir(const IP &e) { auto k = sabit_mi(e); return k && *k == Kesir(0); }
bool bir(const IP &e)   { auto k = sabit_mi(e); return k && *k == Kesir(1); }

bool esit(const IP &a, const IP &b);                       // yapisal esitlik

struct Esitlik : Ziyaretci {                               // a'yi ziyaret et, b ile karsilastir
    const Ifade *b; bool sonuc = false;
    explicit Esitlik(const Ifade *x) : b(x) {}
    template <class T> const T *ayni() { return dynamic_cast<const T *>(b); }
    void ziyaret(const Sayi &n) override { auto o = ayni<Sayi>(); sonuc = o && o->k == n.k; }
    void ziyaret(const Degisken &n) override { auto o = ayni<Degisken>(); sonuc = o && o->ad == n.ad; }
    void ziyaret(const Topla &n) override { auto o = ayni<Topla>(); sonuc = o && esit(n.a, o->a) && esit(n.b, o->b); }
    void ziyaret(const Carp &n) override { auto o = ayni<Carp>(); sonuc = o && esit(n.a, o->a) && esit(n.b, o->b); }
    void ziyaret(const Bol &n) override { auto o = ayni<Bol>(); sonuc = o && esit(n.a, o->a) && esit(n.b, o->b); }
    void ziyaret(const Us &n) override { auto o = ayni<Us>(); sonuc = o && esit(n.taban, o->taban) && esit(n.us, o->us); }
    void ziyaret(const Fonk &n) override { auto o = ayni<Fonk>(); sonuc = o && o->ad == n.ad && esit(n.arg, o->arg); }
};
bool esit(const IP &a, const IP &b) { if (a == b) return true; Esitlik e(b.get()); a->kabul(e); return e.sonuc; }

std::pair<Kesir, IP> katsayi(const IP &e) {                // 3*A -> (3, A),  A -> (1, A)
    if (auto c = dynamic_cast<const Carp *>(e.get()); c && sabit_mi(c->a)) return {*sabit_mi(c->a), c->b};
    return {Kesir(1), e};
}
std::pair<IP, Kesir> ussu(const IP &e) {                   // A^3 -> (A, 3),  A -> (A, 1)
    if (auto u = dynamic_cast<const Us *>(e.get()); u && sabit_mi(u->us)) return {u->taban, *sabit_mi(u->us)};
    return {e, Kesir(1)};
}

struct Sadelestirici : Ziyaretci {
    const IP *su_an = nullptr;
    IP sonuc;
    std::unordered_map<const Ifade *, std::pair<IP, IP>> onbellek;   // anahtar dugumu de tutar: adresi yeniden kullanilamaz
    IP s(const IP &e) {
        if (auto it = onbellek.find(e.get()); it != onbellek.end()) return it->second.second;
        const IP *onceki = su_an; su_an = &e;
        e->kabul(*this);
        su_an = onceki;
        onbellek[e.get()] = {e, sonuc};
        return sonuc;
    }
    void ziyaret(const Sayi &) override { sonuc = *su_an; }
    void ziyaret(const Degisken &) override { sonuc = *su_an; }
    void ziyaret(const Topla &n) override {
        IP a = s(n.a), b = s(n.b);
        auto ka = sabit_mi(a), kb = sabit_mi(b);
        if (ka && kb) { sonuc = sayi(*ka + *kb); return; }                 // 2 + 3 -> 5
        if (sifir(a)) { sonuc = b; return; }                               // 0 + A -> A
        if (sifir(b)) { sonuc = a; return; }                               // A + 0 -> A
        if (ka) { sonuc = topla(b, a); return; }                           // sayilar saga: 3 + x -> x + 3
        auto [k1, t1] = katsayi(a); auto [k2, t2] = katsayi(b);
        if (esit(t1, t2)) { sonuc = s(carp(sayi(k1 + k2), t1)); return; } // 2*A + 3*A -> 5*A, A - A -> 0
        if (auto ta = dynamic_cast<const Topla *>(a.get()); ta && kb && sabit_mi(ta->b)) {   // (A + 2) + 3 -> A + 5
            sonuc = s(topla(ta->a, sayi(*sabit_mi(ta->b) + *kb))); return;
        }
        sonuc = (a == n.a && b == n.b) ? *su_an : topla(a, b);             // degismediyse eski dugumu paylas
    }
    void ziyaret(const Carp &n) override {
        IP a = s(n.a), b = s(n.b);
        auto ka = sabit_mi(a), kb = sabit_mi(b);
        if (ka && kb) { sonuc = sayi(*ka * *kb); return; }
        if (sifir(a) || sifir(b)) { sonuc = sayi(0); return; }             // 0*A -> 0
        if (bir(a)) { sonuc = b; return; }                                 // 1*A -> A
        if (bir(b)) { sonuc = a; return; }
        if (kb) { sonuc = s(carp(b, a)); return; }                         // sayilar sola: x*3 -> 3*x
        if (auto cb = dynamic_cast<const Carp *>(b.get()); ka && cb && sabit_mi(cb->a)) {  // 2*(3*A) -> 6*A
            sonuc = s(carp(sayi(*ka * *sabit_mi(cb->a)), cb->b)); return;
        }
        auto [u1, n1] = ussu(a); auto [u2, n2] = ussu(b);
        if (esit(u1, u2)) { sonuc = s(us(u1, sayi(n1 + n2))); return; }    // A*A -> A^2, A^2*A -> A^3
        if (auto ba = dynamic_cast<const Bol *>(a.get())) { sonuc = s(bol(carp(ba->a, b), ba->b)); return; }  // (A/B)*C -> (A*C)/B
        if (auto bb = dynamic_cast<const Bol *>(b.get())) { sonuc = s(bol(carp(a, bb->a), bb->b)); return; }  // A*(B/C) -> (A*B)/C
        sonuc = (a == n.a && b == n.b) ? *su_an : carp(a, b);
    }
    void ziyaret(const Bol &n) override {
        IP a = s(n.a), b = s(n.b);
        auto ka = sabit_mi(a), kb = sabit_mi(b);
        if (kb && *kb == Kesir(0)) throw std::domain_error("sifira bolme");
        if (ka && kb) { sonuc = sayi(*ka / *kb); return; }
        if (sifir(a)) { sonuc = sayi(0); return; }                         // 0/A -> 0 (A != 0 varsayimi, Ders 12.12)
        if (bir(b)) { sonuc = a; return; }                                 // A/1 -> A
        if (esit(a, b)) { sonuc = sayi(1); return; }                       // A/A -> 1
        sonuc = (a == n.a && b == n.b) ? *su_an : bol(a, b);
    }
    void ziyaret(const Us &n) override {
        IP a = s(n.taban), b = s(n.us);
        auto ka = sabit_mi(a), kb = sabit_mi(b);
        if (kb && *kb == Kesir(0)) { sonuc = sayi(1); return; }            // A^0 -> 1
        if (kb && *kb == Kesir(1)) { sonuc = a; return; }                  // A^1 -> A
        if (ka && kb && kb->tamsayi_mi() && kb->pay() >= 0 && kb->pay() <= 64) {   // 2^10 -> 1024 (kesin)
            Kesir r(1); for (int64_t i = 0; i < kb->pay(); i++) r = r * *ka; sonuc = sayi(r); return;
        }
        if (auto u = dynamic_cast<const Us *>(a.get()); u && kb && sabit_mi(u->us)) {   // (A^2)^3 -> A^6
            sonuc = us(u->taban, sayi(*sabit_mi(u->us) * *kb)); return;
        }
        sonuc = (a == n.taban && b == n.us) ? *su_an : us(a, b);
    }
    void ziyaret(const Fonk &n) override {
        IP a = s(n.arg);
        if (sifir(a) && (n.ad == "sin")) { sonuc = sayi(0); return; }     // sin(0) -> 0
        if (sifir(a) && (n.ad == "cos" || n.ad == "exp")) { sonuc = sayi(1); return; }
        if (bir(a) && n.ad == "ln") { sonuc = sayi(0); return; }
        if (auto f = dynamic_cast<const Fonk *>(a.get()); f && n.ad == "ln" && f->ad == "exp") { sonuc = f->arg; return; }  // ln(exp(A)) -> A
        sonuc = a == n.arg ? *su_an : fonk(n.ad, a);
    }
};
}

IP sadelestir(const IP &e) { Sadelestirici s; IP onceki = e, simdi = s.s(e);
    for (int i = 0; i < 8 && !esit(onceki, simdi); i++) { Sadelestirici t; onceki = simdi; simdi = t.s(simdi); }   // sabit noktaya kadar
    return simdi; }
```

Bir kural uygulanmadıysa ve çocuklar değişmediyse eski düğüm **olduğu gibi** döndürülüyor (`*su_an`): sadeleştirme de paylaşımı koruyor. Kurallar bir ifadeyi tek geçişte sabit noktaya getiremeyebildiği için (bir kuralın sonucu başka bir kuralın girdisi olabilir) `sadelestir`, ifade değişmeyi bırakana kadar (en fazla 9 tur) tekrarlıyor: Ders 9.21'deki sabit nokta yinelemesi.

`Esitlik`, iki ağacın **yapısal** eşitliği: önce pointer'lar (aynı düğümse hemen doğru), sonra iç içe karşılaştırma. Bir ziyaretçi ile `dynamic_cast` (Ders 13.13) birlikte: ziyaretçi birinci ağacın tipini, `dynamic_cast` ikincisinin tipini çözüyor, yani Ders 13.17'deki çift dağıtım sorununa üçüncü bir çözüm.

---

## 4. Ayrıştırıcı ve komut satırı

```cpp
// ayristirici.hpp: metinden ifade agacina (Ders 12.11'in ozyinelemeli inisi, C++ ile)
#pragma once
#include <functional>
#include <stdexcept>
#include <string>
#include <string_view>
#include <vector>
#include "ifade.hpp"

struct AyristirmaHatasi : std::runtime_error {
    size_t sutun;
    AyristirmaHatasi(const std::string &m, size_t s) : std::runtime_error(m), sutun(s) {}
};

// cagri(ad, argumanlar) -> ifade: komutlar (turev, sadelestir...) ve tanimlar icin bir kanca
using Cozucu = std::function<IP(const std::string &, const std::vector<IP> &)>;
IP ayristir(std::string_view metin, const Cozucu &coz);
```

```cpp
#include <cctype>
#include <vector>
#include "ayristirici.hpp"

namespace {
class Ayristirici {
public:
    Ayristirici(std::string_view m, const Cozucu &c) : m_(m), coz_(c) {}
    IP tam() { IP e = ifade(); bosluk(); if (i_ < m_.size()) hata("beklenmeyen karakter"); return e; }
private:
    std::string_view m_; size_t i_ = 0; const Cozucu &coz_;
    [[noreturn]] void hata(const std::string &s) { throw AyristirmaHatasi(s, i_); }
    void bosluk() { while (i_ < m_.size() && std::isspace((unsigned char)m_[i_])) i_++; }
    bool gor(char c) { bosluk(); if (i_ < m_.size() && m_[i_] == c) { i_++; return true; } return false; }
    void bekle(char c) { if (!gor(c)) hata(std::string("'") + c + "' bekleniyordu"); }

    IP ifade() {                                           // ifade := terim (('+' | '-') terim)*
        IP e = terim();
        for (;;) { if (gor('+')) e = topla(e, terim()); else if (gor('-')) e = cikar(e, terim()); else return e; }
    }
    IP terim() {                                           // terim := tekli (('*' | '/') tekli)*
        IP e = tekli();
        for (;;) { if (gor('*')) e = carp(e, tekli()); else if (gor('/')) e = bol(e, tekli()); else return e; }
    }
    IP tekli() { return gor('-') ? eksi(tekli()) : ussel(); }   // -x^2 = -(x^2)
    IP ussel() { IP t = atom(); return gor('^') ? us(t, tekli()) : t; }   // sagdan birlesmeli: 2^3^2 = 2^(3^2)
    IP atom() {
        bosluk();
        if (gor('(')) { IP e = ifade(); bekle(')'); return e; }
        if (i_ < m_.size() && std::isdigit((unsigned char)m_[i_])) {
            int64_t n = 0;
            while (i_ < m_.size() && std::isdigit((unsigned char)m_[i_])) {
                if (n > (INT64_MAX - 9) / 10) hata("sayi cok buyuk");
                n = n * 10 + (m_[i_++] - '0');
            }
            return sayi(Kesir(n));
        }
        if (i_ < m_.size() && (std::isalpha((unsigned char)m_[i_]) || m_[i_] == '_')) {
            size_t b = i_;
            while (i_ < m_.size() && (std::isalnum((unsigned char)m_[i_]) || m_[i_] == '_')) i_++;
            std::string ad(m_.substr(b, i_ - b));
            if (!gor('(')) return coz_(ad, {});            // degisken ya da tanim
            std::vector<IP> arg;
            if (!gor(')')) { do arg.push_back(ifade()); while (gor(',')); bekle(')'); }
            return coz_(ad, arg);                          // fonksiyon ya da komut
        }
        hata(i_ < m_.size() ? std::string("beklenmeyen '") + m_[i_] + "'" : "ifade eksik");
    }
};
}

IP ayristir(std::string_view metin, const Cozucu &coz) { return Ayristirici(metin, coz).tam(); }
```

Ders 12.11'deki öncelik tırmanmasının yerine düz bir özyinelemeli iniş: her öncelik düzeyi bir fonksiyon. Ayrıştırıcı `turev`, `sadelestir` ya da kullanıcının tanımlarını **bilmiyor**: bir ad ya da bir çağrı görünce, kurulurken verilen `Cozucu` fonksiyonuna (bir `std::function`, Ders 13.23) soruyor. Hata, sütun numarasıyla bir istisna (Ders 13.14'teki `AyristirmaHatasi`'nın aynısı).

```cpp
// cas.cpp: komut satiri. Her satir bir ifade ya da bir tanim (ad := ifade).
#include <cstdio>
#include <iostream>
#include <map>
#include <string>
#include "ayristirici.hpp"

class Oturum {
public:
    std::string calistir(const std::string &satir) {
        if (auto p = satir.find(":="); p != std::string::npos) {           // tanim
            std::string ad = kirp(satir.substr(0, p));
            IP e = sadelestir(ayristir(satir.substr(p + 2), cozucu()));
            tanimlar_[ad] = e;
            return ad + " := " + yaz(e);
        }
        return yaz(sadelestir(ayristir(satir, cozucu())));
    }
private:
    std::map<std::string, IP> tanimlar_;
    static std::string kirp(std::string s) { while (!s.empty() && s.back() == ' ') s.pop_back(); while (!s.empty() && s[0] == ' ') s.erase(0, 1); return s; }
    static std::string ad_al(const IP &e) {                // turev(f, x): ikinci arguman bir degisken olmali
        if (auto d = dynamic_cast<const Degisken *>(e.get())) return d->ad;
        throw std::runtime_error("degisken bekleniyordu: " + yaz(e));
    }
    Cozucu cozucu() {
        return [this](const std::string &ad, const std::vector<IP> &a) -> IP {
            auto sayi_kontrol = [&](size_t n) { if (a.size() != n) throw std::runtime_error(ad + ": " + std::to_string(n) + " arguman bekleniyordu"); };
            if (a.empty()) {
                if (auto it = tanimlar_.find(ad); it != tanimlar_.end()) return it->second;   // tanimi yerine koy
                return deg(ad);
            }
            if (ad == "sin" || ad == "cos" || ad == "exp" || ad == "ln") { sayi_kontrol(1); return fonk(ad, a[0]); }
            if (ad == "turev") {                           // turev(f, x) ya da turev(f, x, n)
                if (a.size() != 2 && a.size() != 3) throw std::runtime_error("turev: 2 ya da 3 arguman");
                int n = a.size() == 3 ? (int)sabit_mi(sadelestir(a[2]))->pay() : 1;
                IP e = a[0];
                for (int i = 0; i < n; i++) e = sadelestir(turev(e, ad_al(a[1])));
                return e;
            }
            if (ad == "sadelestir") { sayi_kontrol(1); return sadelestir(a[0]); }
            if (ad == "degerle") {                         // degerle(f, x, deger): kesirse kesin, degilse double
                sayi_kontrol(3);
                std::string x = ad_al(a[1]);
                double v = degerle(a[0], x, degerle(a[2], x, 0));
                char t[64]; std::snprintf(t, sizeof t, "%.15g", v);
                return deg(t);                             // sonucu metin olarak tasiyan bir yaprak
            }
            if (ad == "boyut") { sayi_kontrol(1); auto s = say(a[0]); return deg("agac " + std::to_string(s.agac) + ", paylasimli " + std::to_string(s.dag)); }
            throw std::runtime_error("bilinmeyen fonksiyon: " + ad);
        };
    }
};

int main() {
    Oturum o;
    std::string satir;
    while (std::printf("> "), std::fflush(stdout), std::getline(std::cin, satir)) {
        if (satir.empty() || satir[0] == '#') { std::printf("%s\n", satir.c_str()); continue; }
        std::printf("%s\n", satir.c_str());
        try { std::printf("  %s\n", o.calistir(satir).c_str()); }
        catch (const AyristirmaHatasi &h) { std::printf("  %*s^ %s\n", (int)h.sutun + 2, "", h.what()); }
        catch (const std::exception &h) { std::printf("  hata: %s\n", h.what()); }
    }
    std::printf("\n");
}
```

`Oturum`, tanımları bir `std::map<std::string, IP>`'de tutuyor. `f := x^3 - 2*x + 1` tanımından sonra `f`'nin her geçtiği yere **aynı düğüm** konuyor: kopyalama değil, paylaşım. Komutlar (`turev`, `degerle`, `boyut`) ayrıştırma **sırasında** çalışıyor: `turev(f, x)` ayrıştırıcının içinden çağrılıyor ve sonucu bir ifade olarak geri dönüyor, ki `degerle(turev(g, x), x, pi)` gibi iç içe kullanım kendiliğinden çalışsın (Ders 12.14'teki "ifadenin içindeki komutlar").

```cmake
cmake_minimum_required(VERSION 3.24)
project(MiniCAS LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
option(TEMIZLEYICI "ASan + UBSan" OFF)
if(TEMIZLEYICI)
  add_compile_options(-fsanitize=address,undefined -fno-omit-frame-pointer)
  add_link_options(-fsanitize=address,undefined)
endif()
add_library(cascekirdek src/yazdir.cpp src/degerle.cpp src/turev.cpp src/sadele.cpp src/ayristirici.cpp)
target_include_directories(cascekirdek PUBLIC src)
target_compile_options(cascekirdek PRIVATE -Wall -Wextra)
add_executable(cas src/cas.cpp)
target_link_libraries(cas PRIVATE cascekirdek)
```

---

## 5. Oturum

```
$ cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
$ cmake --build build
$ ./build/cas < oturum.txt
> # kesin aritmetik ve sadelestirme
> 1/3 + 1/6
  1/2
> 2^10 - 24
  1000
> (2/3)^4 * 81/16
  1
> x + 0 + 0*y
  x
> x*x*x
  x^3
> 3*(2*x) - 6*x
  0
> ln(exp(x + 1))
  x + 1
> # tanimlar ve turev
> f := x^3 - 2*x + 1
  f := x^3 - 2*x + 1
> turev(f, x)
  3*x^2 - 2
> turev(f, x, 2)
  6*x
> turev(f, x, 4)
  0
> g := x*sin(x)
  g := x*sin(x)
> turev(g, x)
  sin(x) + x*cos(x)
> turev(sin(x)/x, x)
  (cos(x)*x - sin(x))/x^2
> turev(x^x, x)
  x^x*(ln(x) + 1)
> turev(2^x, x)
  2^x*ln(2)
> turev(ln(x^2 + 1), x)
  2*x/(x^2 + 1)
> degerle(f, x, 3)
  22
> degerle(turev(g, x), x, pi)
  -3.14159265358979
> # DAG: art arda turevde paylasim
> h := x^2*exp(sin(x))/(1 + x)
  h := x^2*exp(sin(x))/(x + 1)
> boyut(h)
  agac 11, paylasimli 11
> boyut(turev(h, x, 1))
  agac 38, paylasimli 23
> boyut(turev(h, x, 3))
  agac 722, paylasimli 140
> boyut(turev(h, x, 6))
  agac 287562, paylasimli 2431
> # hatalar
> 2 * (x + 3
              ^ ')' bekleniyordu
> turev(f, 2)
  hata: degisken bekleniyordu: 2
> 1/0
  hata: sifira bolme
```

Satır satır:

- **Kesin aritmetik.** $\frac13 + \frac16 = \frac12$, $(\frac23)^4 \cdot \frac{81}{16} = 1$: kesirler hiç yuvarlanmıyor.
- **Benzer terimler.** `x*x*x` → `x^3` (`ussu` iki kez), `3*(2*x) - 6*x` → `0` (önce `6*x`'e katlanıyor, sonra `katsayi` ile $6 - 6 = 0$).
- **Türevler** Ders 12.13'teki C sürümünün verdikleriyle aynı biçimde, ve bazıları daha temiz: `ln(x^2 + 1)`'in türevi `2*x/(x^2 + 1)` (`(A/B)*C → (A*C)/B` kuralı sayesinde).
- **İç içe komutlar.** `degerle(turev(g, x), x, pi)`: $\sin \pi + \pi \cos \pi = -\pi$.
- **Hatalar** her biri farklı bir katmandan: ayrıştırıcı (`')' bekleniyordu`, sütun işaretiyle), komut (`degisken bekleniyordu`), sadeleştirici (`sifira bolme`). Hiçbiri programı sonlandırmıyor: hepsi bir `catch`'te yakalanıp bir sonraki satıra geçiliyor.

---

## 6. Sınama ve bir hata

Ders 12.13'teki sınamanın C++ hali: 20 000 rastgele ifade üretip (1) sadeleştirmenin değeri koruduğunu ve (2) sadeleştirilmiş türevin sonlu farkla uyuştuğunu denetleyen bir program, ASan ve UBSan altında:

```cpp
// sina.cpp: rastgele ifadelerde (1) sadelestirme degeri korur mu, (2) turev sonlu farkla uyusur mu
#include <cmath>
#include <cstdio>
#include <random>
#include "ifade.hpp"

static std::mt19937 r(30);
static IP rastgele(int d) {
    int k = d == 0 ? int(r() % 2) : int(r() % 9);
    switch (k) {
    case 0: return sayi(Kesir(1 + r() % 5, 1 + r() % 3));
    case 1: return deg("x");
    case 2: return topla(rastgele(d - 1), rastgele(d - 1));
    case 3: return cikar(rastgele(d - 1), rastgele(d - 1));
    case 4: return carp(rastgele(d - 1), rastgele(d - 1));
    case 5: return bol(rastgele(d - 1), topla(sayi(2), carp(deg("x"), deg("x"))));   // payda hic sifir olmasin
    case 6: return us(rastgele(d - 1), sayi(Kesir(1 + r() % 3)));
    case 7: { const char *f[] = {"sin", "cos", "exp"}; return fonk(f[r() % 3], rastgele(d - 1)); }
    default: return fonk("ln", topla(sayi(1), us(rastgele(d - 1), sayi(2))));           // ln(1 + u^2): tanimli
    }
}

int main() {
    long n = 0, sade_ok = 0, turev_ok = 0, atla = 0;
    for (int i = 0; i < 20000; i++) {
        IP e = rastgele(4);
        IP s;
        try { s = sadelestir(e); } catch (const std::exception &) { atla++; continue; }   // kesir tasmasi
        double x0 = 0.37, h = 1e-6;
        double f0 = degerle(e, "x", x0), fs = degerle(s, "x", x0);
        IP d = turev(e, "x"), ds;
        try { ds = sadelestir(d); } catch (const std::exception &) { atla++; continue; }
        double fp = degerle(e, "x", x0 + h), fm = degerle(e, "x", x0 - h);
        double t = degerle(ds, "x", x0), fark = (fp - fm) / (2 * h);
        if (!std::isfinite(f0) || !std::isfinite(t) || std::fabs(f0) > 1e6 || std::fabs(t) > 1e6) { atla++; continue; }
        n++;
        sade_ok += std::fabs(f0 - fs) <= 1e-9 * std::fmax(1, std::fabs(f0));
        bool tu = std::fabs(fark - t) <= 1e-4 * std::fmax(1, std::fabs(t));
        turev_ok += tu;
        if (!tu && n - turev_ok <= 2) std::printf("  uyusmadi: %s\n    turev %s = %g, sonlu fark %g\n", yaz(e).c_str(), yaz(ds).c_str(), t, fark);
    }
    std::printf("%ld ifade (%ld atlandi): sadelestirme %ld uyumlu, turev %ld uyumlu\n", n, atla, sade_ok, turev_ok);
}
```

```
$ clang++ -std=c++20 -O1 -g -fsanitize=address,undefined -Isrc src/yazdir.cpp src/degerle.cpp src/turev.cpp src/sadele.cpp test/sina.cpp -o sina_a
$ ASAN_OPTIONS=detect_leaks=1 ./sina_a
19942 ifade (58 atlandi): sadelestirme 19942 uyumlu, turev 19942 uyumlu
```

Hepsi uyumlu, ve hiçbir bellek hatası ya da sızıntı yok. 58 ifade atlandı: ya sabit katlama `Kesir`'in 64 bitini aştı ve bir `overflow_error` fırladı, ya da değer sonsuz ya da çok büyüktü ve sonlu fark anlamsızdı.

Ama bu sınamadan **önce** bir hata bulmuştuk, ve onu hiçbir sınama değil, iki derlemenin farklı sonuç vermesi buldu. Oturumu bir kez normal, bir kez ASan ile derleyip çıktıları karşılaştırdığımızda tek bir satır farklıydı:

```
$ diff <(./build/cas < oturum.txt) <(./cas_asan < oturum.txt)
51c51
<   agac 266696, paylasimli 2397
---
>   agac 287562, paylasimli 2431
```

Aynı ifadenin 6. türevi, iki derlemede **farklı** boyutta. İki sonuç da sonlu farkla doğru değeri veriyordu: hata değerde değil, yapıdaydı. Kaynağı, `Sadelestirici`'nin önbelleğinin ilk hali:

```cpp
std::unordered_map<const Ifade *, IP> onbellek;            // anahtar: ham pointer
...
return onbellek[e.get()] = sonuc;
```

Sadeleştirici, kural uygularken **geçici** düğümler kuruyor: `s(carp(b, a))`, yeni bir `Carp` düğümünü sadeleştirip önbelleğe koyuyor, ve o geçici düğüm, son `shared_ptr`'ı gidince **siliniyor**. Önbellekte ise onun adresi anahtar olarak kalıyor. Biraz sonra kurulan başka bir düğüm `malloc`'tan **aynı adresi** alırsa, önbellek ona tamamen ilgisiz bir düğümün sadeleştirilmiş halini döndürüyor. Buna **ABA sorunu** deniyor: bir adres A'dan B'ye, sonra yine "A"ya dönüyor (aynı adres, farklı nesne) ve adrese bakan kod farkı göremiyor. ASan, serbest bırakılan belleği hemen yeniden kullanmadığı için (bir karantinada tutuyor) adres çakışmaları farklı yerlerde oluyordu ve sonuç değişiyordu. Değerler yine de doğru çıktı, çünkü bu kurallar altında yanlış eşleşmeler büyük olasılıkla eşdeğer ifadeleri birbirine bağlıyordu; ama bu bir şanstı, garanti değil.

Düzeltme, önbelleğin **anahtar düğümü de tutması**:

```cpp
std::unordered_map<const Ifade *, std::pair<IP, IP>> onbellek;   // anahtar dugumu de tutar: adresi yeniden kullanilamaz
...
onbellek[e.get()] = {e, sonuc};
```

Önbellekte bir `shared_ptr` olarak durduğu sürece düğüm silinemiyor, ve adresi başka bir nesneye verilemiyor. Ders 13.24'ün sahiplik dersinin bir başka yüzü: ham pointer bir **gözlemci**, ve gözlemlediği nesnenin ömrü hakkında hiçbir şey bilmiyor. Bir adresi kalıcı olarak saklıyorsan, o adresteki nesnenin de yaşamasını sağlamalısın. Düzeltmeden sonra iki derleme aynı çıktıyı veriyor (`agac 287562, paylasimli 2431`), ve aynı düzeltme türev önbelleğine de uygulandı.

Bu hatanın dersi bir sınama tekniği: aynı programı farklı derleyici seçenekleriyle, farklı temizleyicilerle, farklı bellek ayırıcılarla çalıştırıp çıktıları karşılaştırmak, **deterministik olmaması gereken** yerdeki bir deterministik olmayışı ortaya çıkarıyor. Bunun genelleştirilmiş adı **diferansiyel sınama** (differential testing), ve derleyicilerin kendisini sınamanın en güçlü yollarından biri (Csmith gibi araçlar, aynı rastgele C programını farklı derleyicilerle derleyip sonuçları karşılaştırarak yüzlerce derleyici hatası buldu).

---

## 7. Paylaşım ve ifade şişmesi

Ders 12.13'ün sonunda, $f = \frac{x^2 e^{\sin x}}{1 + x}$'in art arda türevlerinde ağacın her adımda 6–10 kat büyüdüğünü, 6. türevin 1.7 milyon düğüm (sadeleştirmeyle 267 bin) olduğunu ve 8. türevde programın belleği bitirip öldüğünü görmüştük. Aynı deneyi paylaşımlı ağaçla yapalım:

```cpp
// art_arda.cpp: x^2*exp(sin(x))/(1 + x)'in art arda turevleri -- agac boyutu, paylasimli boyut, sure
#include <chrono>
#include <cmath>
#include <cstdio>
#include "ifade.hpp"
int main() {
    IP h = bol(carp(us(deg("x"), sayi(2)), fonk("exp", fonk("sin", deg("x")))), topla(sayi(1), deg("x")));
    IP e = h;
    std::printf("   n         agac   paylasimli    sure (ms)   deger x=0.37\n");
    for (int n = 1; n <= 10; n++) {
        auto t0 = std::chrono::steady_clock::now();
        e = sadelestir(turev(e, "x"));
        double ms = std::chrono::duration<double, std::milli>(std::chrono::steady_clock::now() - t0).count();
        auto s = say(e);
        std::printf("%4d %12zu %12zu %12.1f   %.10g\n", n, s.agac, s.dag, ms, degerle(e, "x", 0.37));
    }
}
```

```
$ clang++ -std=c++20 -O2 -Isrc src/yazdir.cpp src/degerle.cpp src/turev.cpp src/sadele.cpp test/art_arda.cpp -o aa
$ /usr/bin/time -l ./aa
   n         agac   paylasimli    sure (ms)   deger x=0.37
   1           38           23          0.1   0.8044951473
   2          147           55          0.1   2.440175039
   3          722          140          0.3   1.536885384
   4         4454          361          0.8   -2.172217654
   5        33159          934          2.7   -31.12654929
   6       287562         2431          6.2   6.505069734
   7      2835165         6374         10.4   -18.99810217
   8     31249193        16836         15.6   1804.26948
   9    380314574        44805         40.4   -6564.625188
  10   5061894789       120228        121.1   36341.8716
       56.30 real        55.71 user         0.26 sys
            42057728  maximum resident set size
```

İki sütun aynı ifadenin iki ölçüsü:

- **Ağaç** boyutu, ifadenin tamamen açılmış hali: Ders 12.13'teki C sürümünün tuttuğu şey. 6. türevde 287 562 (C sürümünde 267 013: sadeleştirme kuralları biraz farklı), 10. türevde **5 milyar**.
- **Paylaşımlı** boyut, bellekte gerçekten var olan düğüm sayısı. 6. türevde **2 431**, 10. türevde **120 228**. Ağacın her adımda ~10 kat büyümesine karşılık, paylaşımlı yapı ~2.6 kat büyüyor.

C sürümü 8. türevde (31 milyon düğüm) belleği bitirmişti. C++ sürümü 10. türevi, 5 milyar düğümlük bir ağacı, **42 MB** bellekle temsil ediyor. Türev ve sadeleştirme adımlarının kendisi milisaniyeler (10. adım 121 ms). Ders 12.13, Alıştırma 4'te sorduğumuz şeyin cevabı bu: ortak alt ifadeleri paylaşmak (bir **DAG**), türevin kopyalarından gelen şişmeyi büyük ölçüde ortadan kaldırıyor. Ve bunu, değişmez düğümler ve `shared_ptr` ile, neredeyse hiç ek kod yazmadan elde ettik: paylaşım, tasarımın doğal sonucu.

Sağdaki değerler, 6. türevin $x = 0.37$'deki değeri gibi, bağımsız bir yöntemle doğrulandı. SymPy bu makinede kurulu değildi; onun yerine Python'da **kesik Taylor serileriyle** (Ders 12.13, Alıştırma 3'teki ileri mod otomatik türevin genelleştirilmiş hali) aynı türevleri sembolik ifade kurmadan hesaplayan küçük bir betik yazdık:

```python
# taylor.py: h(x) = x^2 exp(sin x) / (1 + x)'in x0 = 0.37'deki ilk 10 turevi, kesik Taylor serileriyle (otomatik turev)
import math
N = 11
def carp(a, b): return [sum(a[i] * b[k - i] for i in range(k + 1)) for k in range(N)]
def bol(a, b):
    c = [0.0] * N
    for k in range(N): c[k] = (a[k] - sum(c[i] * b[k - i] for i in range(k))) / b[0]
    return c
def exp_(a):                                       # e' = a' e
    e = [math.exp(a[0])] + [0.0] * (N - 1)
    for k in range(1, N): e[k] = sum(i * a[i] * e[k - i] for i in range(1, k + 1)) / k
    return e
def sin_cos(a):                                    # s' = a' c, c' = -a' s
    s, c = [math.sin(a[0])] + [0.0] * (N - 1), [math.cos(a[0])] + [0.0] * (N - 1)
    for k in range(1, N):
        s[k] = sum(i * a[i] * c[k - i] for i in range(1, k + 1)) / k
        c[k] = -sum(i * a[i] * s[k - i] for i in range(1, k + 1)) / k
    return s, c
x0 = 0.37
x = [x0, 1.0] + [0.0] * (N - 2)
bir = [1.0] + [0.0] * (N - 1)
h = bol(carp(carp(x, x), exp_(sin_cos(x)[0])), [bir[i] + x[i] for i in range(N)])
for n in range(1, N): print(f"{n:4d}   {h[n] * math.factorial(n):.10g}")
```

```
$ python3 test/taylor.py
   1   0.8044951473
   2   2.440175039
   3   1.536885384
   4   -2.172217654
   5   -31.12654929
   6   6.505069734
   7   -18.99810217
   8   1804.26948
   9   -6564.625188
  10   36341.8716
```

On türevin hepsi on basamakta aynı. Sembolik türev ve otomatik türev, tamamen farklı iki yoldan aynı sayılara ulaştı.

Bir uyarı: programın toplam süresi **56 saniye**, ve bunun neredeyse hepsi türevde değil, `say` ve `degerle`'de. İkisi de ağacı **ağaç olarak** geziyor: paylaşılan bir düğümü her ebeveyni için yeniden ziyaret ediyor, ve 10. türevde 5 milyar düğüm ziyareti yapıyor. DAG'ı DAG olarak gezmek (her düğümü bir kez, sonucu önbelleğe alarak), Alıştırma 3. Paylaşım, yalnızca onu bilen algoritmalar için bir kazanç.

SymPy aynı ifadenin 6. türevini 877 düğümle veriyordu (Ders 12.13): n-li toplama ve çarpma düğümleri, kanonik sıralama ve terim birleştirme ile. 2 431 paylaşımlı düğüm, o sayının üç katından az; ama yazdırıldığında 287 562 düğümlük bir ifade. Kanonik bir biçim (Ders 12.12, 12.14'teki $\mathbb{Q}[x]$ biçimi) ile paylaşım birbirinin yerini tutmuyor, birbirini tamamlıyor.

---

## Alıştırmalar

**1** – `Kesir`'i Ders 13.8'deki `BigInt` üzerine kur (`Kesir` bir şablon olsun: `template <Halka T> class Kesir`, Ders 13.21). Bunun için `BigInt`'e bölme ve kalan gerekiyor (Ders 13.8, Alıştırma 1). `sina.cpp`'nin 58 atlanan ifadesi artık sınanabiliyor mu?

**2** – Ziyaretçileri `std::variant` ile yeniden yaz (Ders 13.26): `using Ifade = std::variant<Sayi, Degisken, std::shared_ptr<const Topla>, ...>`. Hangi kodun kısaldığını, hangisinin uzadığını karşılaştır. `art_arda.cpp`'nin süreleri ne oluyor?

**3** – `say` ve `degerle`'yi DAG farkındalıklı yap: her düğümün sonucunu bir `unordered_map<const Ifade *, double>`'da sakla (bölüm 6'nın dersini unutma: bu kez önbellek kısa ömürlü, ve gezilen ağaç gezinme boyunca yaşıyor; ABA olabilir mi?). `art_arda`'nın toplam süresi ne oluyor? Ağaç boyutunu (5 milyar) bu şekilde nasıl hesaplarsın? (İpucu: her düğümün ağaç boyutu, çocuklarınınkinin toplamı artı bir.)

**4** – **Hash-consing**: düğüm kurucularını (`topla`, `carp`, ...) yapısal olarak eşit bir düğüm zaten varsa **onu** döndürecek şekilde değiştir (düğümleri `(tip, çocukların adresleri, değer)` anahtarlı bir tabloda tut). Artık iki eşit ifade her zaman aynı adreste: `esit` bir pointer karşılaştırmasına iniyor. Paylaşımlı düğüm sayısı ne kadar düşüyor? Tablodaki düğümler ne zaman silinmeli? (İpucu: `weak_ptr`, Ders 13.24.)

**5** – Ders 12.14'teki C CAS'ının `genislet` ve polinom EBOB komutlarını ekle: `Q[x]`'te bir polinom sınıfı (Ders 12.7–12.8'in C++ hali, `Kesir` katsayılarla), bir ifadeyi polinoma çeviren ve geri çeviren iki ziyaretçi. `genislet((x + 1)^10)` ve `ebob(x^4 - 1, x^6 - 1)`'i hesapla.

<details>
<summary>Cevaplar</summary>

**1** – `Kesir<BigInt>` kurucusunda EBOB için `%` gerekiyor; Öklid algoritması (Ders 6.19) `BigInt` için de aynı kod. Taşma istisnası artık hiç fırlamıyor ve `sina.cpp`'deki `try`/`catch`'ler gereksizleşiyor. Bedel: her sabit katlama birkaç `vector` ayırması; rastgele sınama birkaç kat yavaşlar, ama 58 ifade de sınanır.

**2** – Düğüm tipleri bir `using` satırına ve beş küçük struct'a iniyor, ziyaretçi sınıfları `std::visit` ile yerinde lambdalara dönüşüyor, ve sonuçlar doğrudan dönüş değeri (Ders 13.26'daki tablo). `Esitlik` iki variant'ı aynı anda ziyaret eden `std::visit(f, a, b)` ile çok daha kısa yazılıyor (iki argümanlı visit, çift dağıtımın ta kendisi). Süreler: değerlendirmede Ders 13.26'daki gibi biraz hızlanma bekleniyor; türev ve sadeleştirmede süreyi bellek ayırma belirlediği için fark küçük olmalı. Ölçüm senin.

**3** – Önbellekli `degerle` her düğümü bir kez ziyaret ediyor: 10. türev için 120 228 ziyaret, birkaç milisaniye. Ağaç boyutu: `boyut(n) = 1 + boyut(sol) + boyut(sag)`, önbellekle her düğüm için bir kez; 5 milyar `size_t`'ye sığıyor. ABA burada olmuyor: önbellek yalnızca **gezilen ağacın** düğümlerinin adreslerini tutuyor, ve ağaç gezinme boyunca canlı (`e`'nin sahibi çağıran). Bölüm 6'daki hata, önbellek **geçici** düğümleri de tuttuğu için oluyordu.

**4** – Paylaşımlı düğüm sayısı belirgin biçimde düşer, çünkü farklı yollardan kurulmuş ama yapısal olarak aynı alt ifadeler (örneğin iki ayrı `cos(x)` düğümü) tek bir düğüme iner. Tablo düğümleri `weak_ptr` olarak tutmalı: tablo bir düğümü hayatta tutmamalı, son kullanıcı bırakınca silinebilmeli. Tablodan ölü girişleri temizlemek için ara sıra bir tarama, ya da düğümün yıkıcısında kendini tablodan silmesi. Hash-consing, derleyicilerin IR'ında (LLVM'in sabitleri `ConstantInt::get` ile tekil) ve SymPy'nin önbellekli yapıcılarında (Ders 12.13) kullanılan teknik.

**5** – `Polinom` sınıfı: `std::vector<Kesir>` katsayılar, Ders 12.7'deki toplama/çarpma, Ders 12.8'deki bölme ve Öklid. İfade → polinom ziyaretçisi: sayılar sabit polinom, `x` birinci derece, `+`/`*` polinom işlemleri, `^` tamsayı üs için tekrarlı çarpma, başka bir şey (bir `sin`, başka bir değişken) görünce "polinom değil" istisnası. Polinom → ifade: Horner biçimi ya da terimlerin toplamı. `ebob(x^4 - 1, x^6 - 1) = x^2 - 1`.

</details>

---

## Kaynaklar

- Joel S. Cohen, *Computer Algebra and Symbolic Computation: Elementary Algorithms*, 2002 (otomatik sadeleştirme ve ifade temsili).
- Jean-Christophe Filliâtre ve Sylvain Conchon, "Type-Safe Modular Hash-Consing", ML Workshop 2006.
- Andreas Griewank ve Andrea Walther, *Evaluating Derivatives* (2. baskı), Bölüm 13 (Taylor serileriyle yüksek mertebeden türevler).
- William M. McKeeman, "Differential Testing for Software", *Digital Technical Journal*, 10(1), 1998; Xuejun Yang ve diğerleri, "Finding and Understanding Bugs in C Compilers" (Csmith), PLDI 2011.
- Ders 12.11–12.14'ün kaynakları ve bu fazın bütün kaynakları.

**Sıradaki faz:** Faz 14, Hesaplama kuramı ve biçimsel diller. Bu fazda elle yazdığımız ayrıştırıcının neden bir yığınlı otomat, lexer'ın neden bir sonlu otomat olduğu, ve bazı optimizasyonların neden hiçbir derleyici tarafından yapılamayacağı.
