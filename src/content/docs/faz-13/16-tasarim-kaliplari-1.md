---
title: "13.16 Tasarım kalıpları 1"
description: "Nesne oluşturmayla ilgili üç kalıp: metinden ('daire 2.5') nesne üreten ve türlerin kendilerini static başlatıcılarla kaydettiği bir Factory, fabrikanın koduna dokunmadan yeni tür eklemek; private kurucuyu yalnızca iç içe Insaci sınıfının çağırabildiği, zincirleme çağrılarla kurulan ve kur()'da doğrulanan değişmez bir DerlemeKomutu (Builder); Meyers singleton'u, derleyicinin eklediği __cxa_guard_acquire/release koruması ve ldaprb ile hızlı yol; singleton'un sorunları: gizli bağımlılık, sınanamazlık ve bir küresel nesnenin yıkıcısından çağrılınca yıkılmış Gunluk'e yazan program; çözüm olarak bağımlılığı parametreyle vermek."
---

**Tasarım kalıbı** (design pattern), sık karşılaşılan bir tasarım sorununa adı konmuş, tekrar kullanılabilir bir çözüm. Kavram mimar Christopher Alexander'dan geliyor; yazılımdaki karşılığını 1994'te Gamma, Helm, Johnson ve Vlissides'in *Design Patterns* kitabı ("Dörtlü Çete", GoF) 23 kalıpla kurdu. Kalıplar bir kütüphane değil, bir **sözlük**: "burada bir Visitor kullandım" demek, birkaç sınıflık bir yapıyı tek kelimeyle anlatıyor.

GoF kalıpları üç gruba ayrılıyor: **oluşturucu** (nesnelerin nasıl kurulduğu), **yapısal** (nesnelerin nasıl birleştiği) ve **davranışsal** (nesnelerin nasıl iletiştiği). Bu ders oluşturucu kalıplardan üçüne bakıyor. Ders 13.17 ve 13.18 diğer ikisini işleyecek.

---

## 1. Factory: kim kuracağını bilmeden kurmak

Ders 13.10'daki şekiller programın içinde, `std::make_unique<Circle>(...)` diye kuruluyordu. Ya şekiller bir dosyadan geliyorsa? `"daire 2.5"` satırını okuyan kod, hangi sınıfı kuracağını **çalışma anında** öğreniyor. İlk akla gelen bir `if` zinciri, ve Ders 13.15'teki Açık/Kapalı ilkesini çiğniyor: her yeni şekil, okuyucunun kodunu değiştiriyor. Fabrika (factory) bu kararı tek bir yere topluyor, ve yeni türler fabrikaya **kendilerini kaydediyor**:

```cpp
// fabrika.cpp: metinden nesne ureten fabrika ve kendini kaydeden turler
#include <cstdio>
#include <functional>
#include <map>
#include <memory>
#include <sstream>
#include <string>

struct Sekil {
    virtual ~Sekil() = default;
    virtual double alan() const = 0;
    virtual std::string ad() const = 0;
};

// fabrika: ad -> "parametre akimindan nesne kur" fonksiyonu
class SekilFabrikasi {
public:
    using Kurucu = std::function<std::unique_ptr<Sekil>(std::istream &)>;
    static SekilFabrikasi &ornek() { static SekilFabrikasi f; return f; }
    bool kaydet(const std::string &ad, Kurucu k) { return tablo_.emplace(ad, std::move(k)).second; }
    std::unique_ptr<Sekil> uret(const std::string &satir) const {
        std::istringstream g(satir);
        std::string ad; g >> ad;
        auto it = tablo_.find(ad);
        if (it == tablo_.end()) return nullptr;
        return it->second(g);
    }
private:
    std::map<std::string, Kurucu> tablo_;
};

// her tur kendi dosyasinda kendini kaydedebilir: fabrikanin kodu hic degismez
struct Daire : Sekil {
    double r;
    explicit Daire(double x) : r(x) {}
    double alan() const override { return 3.14159265358979 * r * r; }
    std::string ad() const override { return "daire"; }
};
static bool daire_kayitli = SekilFabrikasi::ornek().kaydet("daire",
    [](std::istream &g) { double r; g >> r; return std::make_unique<Daire>(r); });

struct Dikdortgen : Sekil {
    double w, h;
    Dikdortgen(double a, double b) : w(a), h(b) {}
    double alan() const override { return w * h; }
    std::string ad() const override { return "dikdortgen"; }
};
static bool dik_kayitli = SekilFabrikasi::ornek().kaydet("dikdortgen",
    [](std::istream &g) { double w, h; g >> w >> h; return std::make_unique<Dikdortgen>(w, h); });

int main() {
    const char *girdi[] = { "daire 1", "dikdortgen 3 4", "ucgen 3 4 5", "daire 2.5" };
    for (const char *s : girdi) {
        auto p = SekilFabrikasi::ornek().uret(s);
        if (p) std::printf("%-16s -> %-10s alan %.4f\n", s, p->ad().c_str(), p->alan());
        else   std::printf("%-16s -> bilinmeyen tur\n", s);
    }
    std::printf("kayitlar: daire %d, dikdortgen %d\n", daire_kayitli, dik_kayitli);
}
```

```
$ clang++ -std=c++20 -Wall -O2 fabrika.cpp -o fab && ./fab
daire 1          -> daire      alan 3.1416
dikdortgen 3 4   -> dikdortgen alan 12.0000
ucgen 3 4 5      -> bilinmeyen tur
daire 2.5        -> daire      alan 19.6350
kayitlar: daire 1, dikdortgen 1
```

Parçalar:

- **Fabrika fonksiyonu** `uret`, bir `std::unique_ptr<Sekil>` döndürüyor: çağıran, somut tipi hiç görmeden bir **sahip** pointer alıyor (Ders 13.24). Bulamazsa `nullptr` (ya da bir istisna, Ders 13.14).
- **Kayıt tablosu** bir `std::map<std::string, Kurucu>`: adı, nesneyi kuracak bir fonksiyona bağlıyor. Fonksiyonlar birer **lambda** (`[](std::istream &g) { ... }`, Ders 13.23). `std::function` herhangi bir çağrılabilir şeyi tutabilen bir sarmalayıcı.
- **Kendini kaydetme.** `static bool daire_kayitli = ...kaydet(...)`, küresel bir değişkenin başlatıcısı. Ders 13.5'te gördüğümüz gibi küreseller `main`'den önce kuruluyor, yani `main` başladığında bütün türler kayıtlı. `Daire` başka bir `.cpp` dosyasında olsaydı, fabrikanın ne başlığı ne kaynağı değişirdi: yeni bir dosya eklemek yeni bir tür eklemek demek. Derleyici geçişlerini, test durumlarını ve komut satırı seçeneklerini kaydeden sistemler (LLVM'in `static RegisterPass<...>`'ı, GoogleTest'in `TEST` makrosu, Ders 13.29) tam bu kalıbı kullanıyor.

Fabrikanın kendisi bir `static` yerel değişken (`ornek()`). Neden küresel değil? Ders 13.5, Alıştırma 3'teki **static başlatma sırası** sorunu: `daire_kayitli`'nın başlatıcısı fabrikayı kullanıyor, ve fabrika başka bir dosyada küresel olsaydı, `daire_kayitli`'dan **önce** kurulacağının garantisi olmazdı. Fonksiyon içindeki `static` ise ilk çağrıda kuruluyor. Bu, birazdan göreceğimiz Singleton'un ta kendisi.

### Fabrika metodu

GoF'un "Factory Method"u biraz farklı: nesne oluşturmayı bir **sanal fonksiyona** bırakmak. Ders 13.2, Alıştırma 2'deki `kopya` ("sanal kurucu"), bir nesnenin kendi tipinde bir kopyasını oluşturan sanal bir `clone()` fonksiyonuydu. Bir fabrika metodu.

---

## 2. Builder: adım adım kurmak

Bazı nesnelerin çok sayıda, çoğu isteğe bağlı parametresi var. Bir derleyici komutu: derleyici, standart, optimizasyon düzeyi, bir uyarı listesi, temizleyiciler, kaynak dosyalar, çıktı adı. Bunu bir kurucuyla yazmak:

```cpp
DerlemeKomutu k("clang++", "c++20", 2, {}, {}, {"cas.cpp", "bigint.cpp"}, "cas");
```

Hangi argüman hangisi? `2` optimizasyon mu, uyarı sayısı mı? Kurucu aşırı yüklemeleri bir çözüm değil: parametre kombinasyonları üstel büyüyor. Builder (inşacı) kalıbı, kurmayı ayrı bir nesneye bırakıyor:

```cpp
// insaci.cpp: Builder -- cok parametreli bir derleyici komutunu adim adim kurmak
#include <cstdio>
#include <stdexcept>
#include <string>
#include <vector>

class DerlemeKomutu {                          // degismez: kurulduktan sonra degismiyor
public:
    std::string metin() const {
        std::string s = derleyici_ + " -std=" + standart_ + " -O" + std::to_string(opt_);
        for (auto &u : uyarilar_) s += " -W" + u;
        for (auto &t : temizleyiciler_) s += (t == temizleyiciler_.front() ? " -fsanitize=" : ",") + t;
        for (auto &k : kaynaklar_) s += " " + k;
        return s + " -o " + cikti_;
    }
    class Insaci;
private:
    DerlemeKomutu() = default;                 // yalnizca insaci kurabilir
    std::string derleyici_ = "clang++", standart_ = "c++20", cikti_ = "a.out";
    int opt_ = 0;
    std::vector<std::string> uyarilar_, temizleyiciler_, kaynaklar_;
};

class DerlemeKomutu::Insaci {
public:
    Insaci &derleyici(std::string d) { k_.derleyici_ = std::move(d); return *this; }
    Insaci &standart(std::string s)  { k_.standart_ = std::move(s); return *this; }
    Insaci &optimizasyon(int o)      { if (o < 0 || o > 3) throw std::invalid_argument("O0..O3"); k_.opt_ = o; return *this; }
    Insaci &uyari(std::string u)     { k_.uyarilar_.push_back(std::move(u)); return *this; }
    Insaci &temizleyici(std::string t) { k_.temizleyiciler_.push_back(std::move(t)); return *this; }
    Insaci &kaynak(std::string k)    { k_.kaynaklar_.push_back(std::move(k)); return *this; }
    Insaci &cikti(std::string c)     { k_.cikti_ = std::move(c); return *this; }
    DerlemeKomutu kur() const {
        if (k_.kaynaklar_.empty()) throw std::logic_error("en az bir kaynak dosya gerekli");
        if (k_.opt_ > 1 && !k_.temizleyiciler_.empty()) std::fprintf(stderr, "  not: -O%d ile temizleyici yigin izlerini bozabilir\n", k_.opt_);
        return k_;
    }
private:
    DerlemeKomutu k_;
};

int main() {
    auto hizli = DerlemeKomutu::Insaci{}.optimizasyon(2).kaynak("cas.cpp").kaynak("bigint.cpp").cikti("cas").kur();
    auto sinama = DerlemeKomutu::Insaci{}
                      .uyari("all").uyari("extra")
                      .temizleyici("address").temizleyici("undefined")
                      .optimizasyon(1).kaynak("sina.cpp").cikti("sina")
                      .kur();
    std::printf("%s\n%s\n", hizli.metin().c_str(), sinama.metin().c_str());
    try { DerlemeKomutu::Insaci{}.cikti("bos").kur(); }
    catch (const std::exception &h) { std::printf("hata: %s\n", h.what()); }
}
```

```
$ clang++ -std=c++20 -Wall -O2 insaci.cpp -o ins && ./ins
clang++ -std=c++20 -O2 cas.cpp bigint.cpp -o cas
clang++ -std=c++20 -O1 -Wall -Wextra -fsanitize=address,undefined sina.cpp -o sina
hata: en az bir kaynak dosya gerekli
```

- **Her parametrenin adı var.** `.optimizasyon(2)` neyin 2 olduğunu söylüyor. Varsayılanları değiştirmek istemediğin parametreleri hiç yazmıyorsun.
- **Zincirleme** (fluent interface): her ayarlayıcı `*this`'e bir referans döndürüyor (Ders 13.4'teki `arttir()` ve Ders 13.8'deki `<<`).
- **Doğrulama tek yerde.** `kur()` bütün parametreleri birlikte görüp **nesneler arası** kuralları denetleyebiliyor: "en az bir kaynak dosya", "yüksek optimizasyonla temizleyici". Tek tek ayarlayıcılar bunu yapamazdı.
- **Sonuç değişmez.** `DerlemeKomutu`'nun hiç ayarlayıcısı yok ve kurucusu `private`: yalnızca iç içe `Insaci` sınıfı kurabiliyor (iç içe sınıflar dıştakinin `private` üyelerine erişebiliyor). Kurulmuş bir komut her zaman `kur()`'un denetiminden geçmiş bir komut. Ders 13.15'teki Liskov örneğinde gördüğümüz gibi, değişmez nesneler hakkında düşünmek çok daha kolay.

C++20'nin tasarlanmış başlatıcıları (`Ayarlar{.opt = 2, .cikti = "cas"}`), parametreleri bir struct'ta toplayıp adlandırmanın daha hafif bir yolu. Doğrulama gerekmeyen basit durumlar için Builder'ın yerini tutabiliyor.

---

## 3. Singleton: tek örnek

**Singleton** (tekil) kalıbı iki şeyi birden garanti etmeye çalışıyor: bir sınıfın **yalnızca bir örneği** olsun, ve bu örneğe **her yerden** erişilebilsin. C++'taki standart yazılışı Scott Meyers'ten:

```cpp
// tekil.cpp: Meyers singleton ve yikim sirasi sorunu
#include <cstdio>
#include <string>
#include <vector>

class Gunluk {                                         // "tek ornek" kayit tutucu
public:
    static Gunluk &ornek() { static Gunluk g; return g; }   // ilk cagrida kurulur
    void yaz(const std::string &s) {
        if (!canli_) std::printf("  !! yikilmis Gunluk'e yaziliyor: \"%s\"\n", s.c_str());
        satirlar_.push_back(s);
    }
    size_t boyut() const { return satirlar_.size(); }
    Gunluk(const Gunluk &) = delete;
    Gunluk &operator=(const Gunluk &) = delete;
    ~Gunluk() {                                        // kapanirken diske "yaz"
        for (auto &l : satirlar_) std::printf("  gunluk: %s\n", l.c_str());
        canli_ = false;
    }
private:
    Gunluk() { std::printf("Gunluk kuruldu\n"); }
    std::vector<std::string> satirlar_;
    bool canli_ = true;
};
```

Kurucu `private` (dışarıda kimse bir `Gunluk` kuramaz), kopyalama silinmiş (kopya da yapılamaz), ve tek örnek `ornek()` içindeki `static` yerel değişken. C++11'den beri standart, fonksiyon içi `static` nesnelerin **iş parçacığı açısından güvenli** biçimde, tam bir kez kurulmasını garanti ediyor. Derleyici bunu nasıl yapıyor?

```cpp
struct G { G(); int n; };
G &ornek() { static G g; return g; }
```

```
$ clang++ -std=c++20 -O2 -S koruma.cpp -o -
__Z5ornekv:
	...
	adrp	x8, __ZGVZ5ornekvE1g@PAGE           ; koruma degiskeni ("guard variable for ornek()::g")
	add	x8, x8, __ZGVZ5ornekvE1g@PAGEOFF
	ldaprb	w8, [x8]                            ; edinim (acquire) anlamli bayt okumasi
	tbz	w8, #0, LBB0_2                      ; kurulmamissa yavas yola
LBB0_1:
	adrp	x0, __ZZ5ornekvE1g@PAGE             ; hizli yol: &g'yi dondur
	add	x0, x0, __ZZ5ornekvE1g@PAGEOFF
	ret
LBB0_2:
	...
	bl	___cxa_guard_acquire                ; kilidi al; baskasi kurduysa 0 doner
	cbz	w0, LBB0_1
	...
	bl	__ZN1GC1Ev                          ; G::G()
	...
	bl	___cxa_guard_release                ; "kuruldu" isaretle, bekleyenleri uyandir
	b	LBB0_1
```

Derleyici `g`'nin yanına gizli bir **koruma değişkeni** (`_ZGVZ5ornekvE1g`, "guard variable") ekliyor. Hızlı yolda tek bir **edinim anlamlı** yükleme (`ldaprb`, Ders 10.13'teki bellek modeli) ve bir dal: nesne kurulmuşsa üç komutta adres dönüyor. Yavaş yol yalnızca ilk çağrıda: `__cxa_guard_acquire` bir kilit alıyor (iki iş parçacığı aynı anda gelirse biri bekliyor), kurucuyu çağırıyor, `__cxa_guard_release` bayrağı yazıp kilidi bırakıyor. Kurucu istisna fırlatırsa (iniş pedi, Ders 13.14) `__cxa_guard_abort` çağrılıyor ve bir sonraki çağrı yeniden deniyor. Ders 10.11'deki "bir kez başlat" (`pthread_once`) mekanizmasının dile gömülmüş hali.

### Singleton'un sorunları

Singleton, GoF kalıpları arasında en çok eleştirileni ve çoğu zaman bir **anti-kalıp** sayılıyor. Neden?

**1. Gizli bağımlılık.** Bir fonksiyon `Gunluk::ornek().yaz(...)` çağırıyorsa, imzası bunu söylemiyor. `void hesapla(int)` dışarıdan saf bir fonksiyon gibi görünüyor, ama içeride bir küresel durumu değiştiriyor. Bir küresel değişkenin bütün sorunları, bir sınıf kılığında.

**2. Sınanamazlık.** `hesapla`'yı sınarken günlük yazılmasını istemiyorsan ya da günlüğe ne yazıldığını denetlemek istiyorsan, yapabileceğin bir şey yok: `Gunluk::ornek()` her zaman **o** günlüğü döndürüyor. Ders 13.15'teki Bağımlılığın Tersine Çevrilmesi'nin tam tersi: üst düzey kod somut, tek bir uygulamaya kilitli. Sınavlar arasında durumu sıfırlamak da mümkün değil.

**3. Yıkım sırası.** "Tek örnek" ne zaman yıkılıyor? Ders 13.5'teki küreseller gibi, `main` bittikten sonra, kuruluşun tersi sırayla. Ve bu sıra, singleton'un ilk ne zaman **kullanıldığına** bağlı:

```cpp
struct Baglanti {                                      // kuresel, Gunluk'ten ONCE kuruluyor
    Baglanti()  { std::printf("Baglanti kuruldu\n"); }
    ~Baglanti() {
        std::printf("~Baglanti: gunluge yaziliyor...\n");
        Gunluk::ornek().yaz("baglanti kapandi");       // Gunluk coktan yikildi
    }
};
Baglanti baglanti;

int main() {
    std::setvbuf(stdout, nullptr, _IONBF, 0);
    Gunluk::ornek().yaz("basladi");
    Gunluk::ornek().yaz("calisiyor");
    std::printf("main bitiyor, gunlukte %zu satir\n", Gunluk::ornek().boyut());
}
```

```
$ clang++ -std=c++20 -O0 -g tekil.cpp -o tk && ./tk
Baglanti kuruldu
Gunluk kuruldu
main bitiyor, gunlukte 2 satir
  gunluk: basladi
  gunluk: calisiyor
~Baglanti: gunluge yaziliyor...
  !! yikilmis Gunluk'e yaziliyor: "baglanti kapandi"
```

`baglanti` küresel olduğu için `main`'den önce kuruldu. `Gunluk` ise `main`'in içinde ilk kullanıldığında kuruldu, yani **sonra**. Ters sırayla yıkım: önce Gunluk (iki satırı "diske yazdı"), sonra Baglanti. Baglanti'nın yıkıcısı Gunluk'e yazmaya çalıştı ve **yıkılmış bir nesneyi** kullandı. "baglanti kapandi" satırı hiçbir zaman yazılmayacak: günlüğün işi bitti. Programın en önemli günlük satırı, kapanışta olan bir hatanın kaydı, sessizce kayboldu. (`canli_` denetimi hatayı görünür kılmak için; aslında yıkılmış bir nesnenin üyesini okumak da tanımsız davranış. Programı ASan ile de çalıştırdık ve bu örnekte hiçbir şey bildirmedi: tanımsız davranış, araçlar yakalamasa da tanımsız.)

Hatanın kaynağı, iki nesnenin ömürleri arasındaki ilişkinin **hiçbir yerde yazılı olmaması**. Baglanti, Gunluk'e bağlı, ama bunu ancak yıkıcısının gövdesine bakan biri görebilir.

### Çözüm: bağımlılığı göster

Singleton'un yerine çoğu zaman şu yeterli: tek bir örnek **oluştur** (genellikle `main`'de), ve ona ihtiyacı olanlara **parametre olarak ver**:

```cpp
int main() {
    Gunluk gunluk;                          // omru acikca main'e bagli
    Baglanti baglanti(gunluk);              // gunluk'e bagli oldugu imzasinda yaziyor
    calistir(baglanti, gunluk);
}                                           // ters sira: once baglanti, sonra gunluk
```

Buna **bağımlılık enjeksiyonu** (dependency injection) deniyor ve yeni bir mekanizma değil: Ders 13.15'teki `FaturaBicimleyici::yaz(fatura, yazici)` tam olarak buydu. Ömürler açık, sıra Ders 13.5'in kurallarıyla garantili, ve sınavda gerçek `Gunluk` yerine bir `BellekGunluk` verilebiliyor (Gunluk bir arayüz olursa).

Singleton'un meşru kullanımları da var: gerçekten tek olan **donanım** ya da **süreç düzeyinde** kaynaklar (standart çıktı, `std::cout` bir singleton), ve durumu olmayan ya da yalnızca bir kez yazılan kayıt tabloları (yukarıdaki fabrika). Ölçüt: singleton'u kullanan kod onun var olduğunu unutsa bile doğru çalışmalı.

---

## Alıştırmalar

**1** – Fabrikaya bir `Ucgen` ekle (üç kenar, Heron formülü). Fabrikanın kodunu değiştirmeden, ayrı bir `.cpp` dosyasında kendini kaydetsin. Programı bu dosyayla ve dosyasız bağla: `ucgen 3 4 5` satırının sonucu ne oluyor? Bu dosyayı bir **statik kütüphaneye** (`.a`) koyunca kayıt neden kaybolabiliyor? (İpucu: bağlayıcı, kimsenin başvurmadığı nesne dosyalarını kütüphaneden almaz.)

**2** – Fabrikanın `uret`'i kayıtlı olmayan bir tür için `nullptr` döndürüyor. Bunun yerine istisna fırlatmanın ve `std::optional`/`std::expected` döndürmenin artıları ve eksileri neler?

**3** – `DerlemeKomutu::Insaci`'nın `kur()`'unu `&&` ile niteleyip (`DerlemeKomutu kur() &&`) içindeki nesneyi kopyalamak yerine taşı. Zincirleme çağrılar bir geçici üzerinde çalıştığı için `Insaci{}.....kur()` hâlâ derleniyor mu? `Insaci i; i.kur();`?

**4** – `tekil.cpp`'yi, Baglanti'nın kurucusunda `Gunluk::ornek()`'i bir kez çağıracak şekilde değiştir. Yıkım sırası ne oluyor? Bu "düzeltme" neden kırılgan?

**5** – Meyers singleton'unun koruma değişkeni her `ornek()` çağrısında bir `ldaprb` maliyeti getiriyor. Çok sık çağrılan bir yerde bundan nasıl kaçınırsın? Derleyicinin bu korumayı hiç koymadığı durumlar var mı? (İpucu: `constexpr` kurucu ve sabit başlatma, Ders 13.21.)

<details>
<summary>Cevaplar</summary>

**1** – Ayrı dosyayla bağlayınca kayıt `main`'den önce yapılıyor ve `ucgen 3 4 5` → alan 6. Dosyasız "bilinmeyen tur". Statik kütüphanede: bağlayıcı bir `.a`'dan yalnızca çözümlenmemiş bir sembolü tanımlayan nesne dosyalarını alıyor. `ucgen.o`'daki hiçbir sembole kimse başvurmuyorsa (tek işi kendini kaydetmek), dosya hiç bağlanmıyor ve başlatıcısı çalışmıyor. Çözümler: `-Wl,-force_load` (macOS) / `--whole-archive` (Linux), ya da `main`'den küçük bir "bağla" fonksiyonunu çağırmak. LLVM'in `InitializeAllTargets()` fonksiyonları bu yüzden var.

**2** – `nullptr`: ucuz, ama çağıran denetlemeyi unutabilir ve bir sonraki satırda çöker. İstisna: unutmak imkânsız, ama bilinmeyen tür sık rastlanan bir durumsa pahalı (Ders 13.14) ve kontrol akışını gizliyor. `std::expected<unique_ptr<Sekil>, Hata>` (C++23): hem unutması zor hem ucuz, ve hatanın **nedenini** de taşıyabiliyor ("bilinmeyen tür" mü, "eksik parametre" mi). Girdi bir kullanıcı dosyasıysa bilinmeyen tür beklenen bir durum: istisna değil, değer.

**3** – `kur() &&` yalnızca rvalue bir `Insaci` üzerinde çağrılabiliyor. `Insaci{}.optimizasyon(2)` bir `Insaci &` döndürüyor (lvalue), dolayısıyla zincirin sonundaki `.kur()` derlenmiyor. Çözüm: ayarlayıcıların `&&` sürümlerini de yazıp `Insaci &&` döndürmek (`return std::move(*this);`), ya da `std::move(i).kur()` yazmak. Bu, C++'ta "taşıyan builder"ın tipik bir sürtünmesi.

**4** – Gunluk artık Baglanti'nın kurucusu sırasında, yani Baglanti'nın **kuruluşu tamamlanmadan önce** kuruluyor. Kuruluşu ilk biten Gunluk olduğu için yıkım sırası tersine dönüyor: önce Baglanti, sonra Gunluk, ve "baglanti kapandi" yazılıyor. Kırılgan, çünkü doğruluk, kurucudaki görünüşte anlamsız bir çağrıya bağlı. Biri onu "kullanılmıyor" diye silerse hata geri gelir. Bağımlılık hâlâ hiçbir imzada yazılı değil.

**5** – Referansı bir kez alıp yerel bir değişkende tut (`Gunluk &g = Gunluk::ornek();` döngüden önce). Kurucusu `constexpr` olan ve sabit ifadeyle başlatılan nesneler (`static constinit` ya da `constexpr` başlatıcılı küreseller) **sabit başlatma** ile, program yüklenirken veri bölümüne yazılmış olarak doğuyor: koruma değişkeni ve kilit yok. Kurucunun yan etkisi yoksa ve derleyici bunu kanıtlayabiliyorsa, fonksiyon içi `static` için de korumayı kaldırabiliyor.

</details>

---

## Kaynaklar

- Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides, *Design Patterns: Elements of Reusable Object-Oriented Software*, 1994, Bölüm 3 ("Creational Patterns": Abstract Factory, Builder, Factory Method, Prototype, Singleton).
- Scott Meyers, *Effective C++* (3. baskı), Madde 4 (fonksiyon içi static ile başlatma sırası); Scott Meyers ve Andrei Alexandrescu, "C++ and the Perils of Double-Checked Locking", *Dr. Dobb's Journal*, 2004.
- Andrei Alexandrescu, *Modern C++ Design*, Bölüm 6 ("Implementing Singletons": ömür sorunları ve "Phoenix Singleton") ve Bölüm 8 (nesne fabrikaları).
- Miško Hevery, "Singletons are Pathological Liars", 2008 (testing.googleblog.com).
- "Itanium C++ ABI", §3.3.2 (`__cxa_guard_acquire`, `__cxa_guard_release`, `__cxa_guard_abort`).

**Sıradaki ders:** Tasarım kalıpları 2: Visitor. Çift dağıtım, ve bir derleyicinin AST'si üzerinde yazdırma, değerlendirme ve türev alma işlemlerini düğüm sınıflarına dokunmadan eklemek.
