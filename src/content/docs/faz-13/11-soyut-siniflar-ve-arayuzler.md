---
title: "13.11 Soyut sınıflar ve arayüzler"
description: "Saf sanal fonksiyon (= 0) ile örneği oluşturulamayan sınıf ve derleyicinin eksik fonksiyonları tek tek listelemesi; yalnızca saf sanal fonksiyonlardan oluşan bir Yazici arayüzü, konsol ve bellek uygulamaları, arayüzün üzerine kurulu ortak kod; tablodaki [pure] girişlerin __cxa_pure_virtual'a gitmesi ve kurucudan dolaylı yoldan çağrılınca 'Pure virtual function called!' ile çökmesi; sanal olmayan yıkıcıyla temel pointer üzerinden silmenin 16000 baytlık bir vektörü sızdırması (LeakSanitizer); Clang'ın soyut tipte bu durumu kesin tanımsız davranış sayıp -O2'de new'i bile silerek yerine brk koyması; kural: çok biçimli temelin yıkıcısı ya public virtual ya protected non-virtual."
---

Ders 13.10'daki `Shape`'in `alan()`'ı `return 0` yapıyordu. Ama "bir şeklin alanı 0'dır" doğru değil: Shape'in **kendisinin** bir alanı yok, yalnızca somut şekillerin var. `Shape s(0, 0);` diye bir nesne kurmanın da anlamı yok. Bu derste bunu dile dökmenin yolunu, ve onunla birlikte gelen en önemli kuralı görüyoruz: çok biçimli bir temelin yıkıcısı sanal olmalı.

---

## 1. Saf sanal fonksiyon

```cpp
virtual double alan() const = 0;
```

Sondaki `= 0`, fonksiyonu **saf sanal** (pure virtual) yapıyor: "bu fonksiyon var, ama burada gövdesi yok, her somut türetilmiş sınıf onu yazmak zorunda". En az bir saf sanal fonksiyonu olan sınıf **soyut** (abstract): ondan nesne oluşturulamıyor, yalnızca türetilebiliyor ve pointer ya da referansla kullanılabiliyor.

Yalnızca saf sanal fonksiyonlardan (ve sanal bir yıkıcıdan) oluşan soyut sınıfa genelde **arayüz** (interface) deniyor. Java ve C#'taki `interface` anahtar sözcüğünün C++'taki karşılığı bu: ayrı bir kavram değil, bir kullanım biçimi.

```cpp
// arayuz.cpp: saf sanal fonksiyonlarla bir arayuz ve iki uygulamasi
#include <cstdio>
#include <string>
#include <memory>

class Yazici {                                         // arayuz: yalnizca "ne"
public:
    virtual ~Yazici() = default;
    virtual void yaz(const char *s) = 0;               // saf sanal
    virtual size_t yazilan() const = 0;
    void satir(const char *s) { yaz(s); yaz("\n"); }   // arayuzun uzerine kurulu ortak kod
};

class KonsolYazici : public Yazici {
public:
    void yaz(const char *s) override { n_ += std::fputs(s, stdout) >= 0 ? std::char_traits<char>::length(s) : 0; }
    size_t yazilan() const override { return n_; }
private:
    size_t n_ = 0;
};

class BellekYazici : public Yazici {
public:
    void yaz(const char *s) override { tampon_ += s; }
    size_t yazilan() const override { return tampon_.size(); }
    const std::string &icerik() const { return tampon_; }
private:
    std::string tampon_;
};

static void rapor(Yazici &y, int n) {                  // yalnizca arayuzu biliyor
    for (int i = 1; i <= n; i++) {
        char t[32]; std::snprintf(t, sizeof t, "satir %d", i);
        y.satir(t);
    }
}

int main() {
    KonsolYazici k;
    rapor(k, 2);
    BellekYazici b;
    rapor(b, 3);
    std::printf("konsol %zu bayt, bellek %zu bayt: [%s]\n", k.yazilan(), b.yazilan(), b.icerik().c_str());
    std::printf("sizeof(Yazici) = %zu\n", sizeof(Yazici));
}
```

```
$ clang++ -std=c++20 -Wall -O2 arayuz.cpp -o ar && ./ar
satir 1
satir 2
konsol 16 bayt, bellek 24 bayt: [satir 1
satir 2
satir 3
]
sizeof(Yazici) = 8
```

`rapor`, çıktının nereye gittiğini bilmiyor: ekrana, belleğe, ya da yarın yazacağımız bir dosyaya ya da sokete. Sınamak için bir `BellekYazici` vermek yeterli: çıktı bir string'de, karşılaştırılabilir. Ders 13.15'te bunun adını koyacağız: **bağımlılığın tersine çevrilmesi**, `rapor` somut bir sınıfa değil bir soyutlamaya bağlı.

`satir`, arayüzün içinde ama sanal **değil**: bütün yazıcılar için aynı, ve saf sanal `yaz`'ı kullanıyor. Arayüz yalnızca "ne"yi söylemek zorunda değil, "ne"nin üzerine kurulu ortak davranışı da taşıyabiliyor. Bu kalıbın bir adı var, **sanal olmayan arayüz** (NVI, non-virtual interface): dışarıya sanal olmayan fonksiyonlar açılıyor, onlar da içeride (genelde `private` ya da `protected`) sanal fonksiyonları çağırıyor. Ortak ön ve son koşullar (kilit almak, değişmezi denetlemek, kayıt tutmak) tek bir yerde kalıyor.

`sizeof(Yazici) = 8`: yalnızca vptr. Veri üyesi olmayan bir arayüzün bütün maliyeti, her nesnede bir pointer.

### Derleyicinin denetimi

```cpp
void f(){ Yazici y; }
struct Eksik : Yazici { void yaz(const char*) override {} };
void g(){ Eksik e; }
```

```
$ clang++ -std=c++20 -c soyut_hata.cpp
soyut_hata.cpp:2:18: error: variable type 'Yazici' is an abstract class
./arayuz.cpp:9:18: note: unimplemented pure virtual method 'yaz' in 'Yazici'
./arayuz.cpp:10:20: note: unimplemented pure virtual method 'yazilan' in 'Yazici'
soyut_hata.cpp:4:17: error: variable type 'Eksik' is an abstract class
```

Soyut sınıf nesnesi kurulamıyor, ve bütün saf sanal fonksiyonları yazmayan türetilmiş sınıf da soyut kalıyor: `Eksik` `yazilan`'ı unuttu. Derleyici eksik olanları tek tek listeliyor. Ders 13.2'deki C tablosunda bir girişi doldurmayı unutmak çalışma anında bir `NULL` fonksiyon pointer'ı çağırıp çökmek demekti. Burada derleme hatası.

### Tablodaki saf sanal giriş

```
$ clang++ -std=c++20 -Xclang -fdump-vtable-layouts -c arayuz.cpp -o /dev/null
Vtable for 'Yazici' (6 entries).
   0 | offset_to_top (0)
   1 | Yazici RTTI
       -- (Yazici, 0) vtable address --
   2 | Yazici::~Yazici() [complete]
   3 | Yazici::~Yazici() [deleting]
   4 | void Yazici::yaz(const char *) [pure]
   5 | size_t Yazici::yazilan() const [pure]

$ nm arayuz.o | grep -i pure
                 U ___cxa_pure_virtual
```

Soyut sınıfın da bir tablosu var (kurucusu çalışırken vptr onu gösterecek, Ders 13.10). Saf sanal girişler boş değil: C++ çalışma zamanı kütüphanesindeki `__cxa_pure_virtual` fonksiyonunu gösteriyor. Bu fonksiyon tek bir şey yapıyor: bir hata yazıp programı sonlandırmak. Peki bu giriş ne zaman çağrılabilir, madem soyut bir nesne kurulamıyor?

```cpp
// saf_cagri.cpp: kurucudan, dolayli yoldan saf sanal cagri
#include <cstdio>
struct Temel {
    Temel() { hazirla(); }                         // kurucuda vptr = Temel'in tablosu
    virtual ~Temel() = default;
    void hazirla() { std::printf("hazirla: %d\n", deger()); }
    virtual int deger() const = 0;
};
struct Turev : Temel { int deger() const override { return 42; } };
int main() { Turev t; t.hazirla(); }
```

```
$ clang++ -std=c++20 -Wall -O0 saf_cagri.cpp -o sc && ./sc
libc++abi: Pure virtual function called!
```

Ders 13.10'un son bölümü: Temel'in kurucusu çalışırken vptr Temel'in tablosunu gösteriyor, ve o tablonun `deger` girişi `__cxa_pure_virtual`. Kurucunun içinde `deger()`'i doğrudan çağırsaydık Clang uyarırdı; araya sanal olmayan `hazirla`'yı koyunca derleyici bunu göremiyor. Bu hata, bir arayüzün kurucusunda "hazırlık" yapma isteğinin klasik sonucu. Çözüm: kurulumdan sonra çağrılan ayrı bir `baslat()` adımı, ya da hazırlığı türetilmiş sınıfın kurucusuna bırakmak.

---

## 2. Sanal yıkıcı neden şart

Ders 13.10'daki `std::vector<std::unique_ptr<Shape>>`, nesneleri bir `Shape *` üzerinden siliyordu. `delete s;` iki şey yapıyor: `s`'nin gösterdiği nesnenin yıkıcısını çağırıyor, sonra belleği bırakıyor. Hangi yıkıcı? Yıkıcı da bir üye fonksiyon, ve sanal değilse **statik tipe** göre seçiliyor (Ders 13.9). Statik tip `Shape *`.

```cpp
// yikici2.cpp: soyut olmayan temel, sanal olmayan yikici
#include <cstdio>
#include <vector>
struct Shape {
    ~Shape() { std::printf("  ~Shape\n"); }                    // virtual YOK
    virtual double alan() const { return 0; }
};
struct Polygon : Shape {
    std::vector<double> koseler;                               // kendi kaynagi var
    explicit Polygon(int n) : koseler(2 * n, 1.0) {}
    ~Polygon() { std::printf("  ~Polygon (%zu double birakiliyor)\n", koseler.size()); }
    double alan() const override { return 0; }
};
int main() {
    std::setvbuf(stdout, nullptr, _IONBF, 0);
    Shape *s = new Polygon(1000);
    std::printf("delete s:\n");
    delete s;
}
```

```
$ clang++ -std=c++20 -Wall -g -fsanitize=address yikici2.cpp -o yk2
yikici2.cpp:18:5: warning: delete called on non-final 'Shape' that has virtual functions but non-virtual destructor [-Wdelete-non-abstract-non-virtual-dtor]
$ ASAN_OPTIONS=detect_leaks=1 ./yk2
delete s:
  ~Shape
==33813==ERROR: LeakSanitizer: detected memory leaks
Direct leak of 16000 byte(s) in 1 object(s) allocated from:
    #0 0x00010497145c in _Znwm+0x6c (libclang_rt.asan_osx_dynamic.dylib:arm64+0x6545c)
    ...
    #5 0x0001043e8f70 in std::__1::vector<double, std::__1::allocator<double>>::vector[abi:nqe230102](unsigned long, double const&) vector.h:169
    #7 0x0001043e8b64 in Polygon::Polygon(int) yikici2.cpp:10
    #9 0x0001043e88fc in main yikici2.cpp:16
```

`~Polygon` **hiç çağrılmadı**. Yalnızca `~Shape` çalıştı, ve Polygon'un üyesi olan vektörün yıkıcısı da Polygon'un yıkıcısının bir parçası olduğu için o da çalışmadı: 1000 köşe × 2 × 8 bayt = **16000 bayt** sızdı. Nesnenin "yarısı" silindi. Standart açısından durum daha da kötü: türetilmiş bir nesneyi sanal yıkıcısı olmayan bir temel pointer'ı üzerinden silmek **tanımsız davranış**. Sızıntı, tanımsız davranışın bu derleyicide aldığı biçim.

Clang derlerken uyardı. Uyarının ilginç bir kardeşi var: Shape **soyut** olsaydı (`alan() const = 0`), Clang daha da ileri gidiyor:

```
$ clang++ -std=c++20 -O2 -S yikici.cpp -o -        # ayni program, Shape soyut
yikici.cpp:17:5: warning: delete called on 'Shape' that is abstract but has non-virtual destructor [-Wdelete-abstract-non-virtual-dtor]
_main:
	stp	x29, x30, [sp, #-16]!
	mov	x29, sp
	adrp	x0, l_str@PAGE
	add	x0, x0, l_str@PAGEOFF
	bl	_puts                   ; "delete s:"
	brk	#0x1                    ; tuzak: program burada durur
```

`new` bile yok. Mantık şu: Shape soyutsa, bir `Shape *`'ın gösterdiği nesne **kesinlikle** türetilmiş bir tip. Sanal olmayan yıkıcıyla onu silmek **her zaman** tanımsız davranış. Tanımsız davranışa ulaşan bir yolun hiç çalışmayacağını varsayabilen optimizasyoncu (Ders 2.12), `delete`'e giden bütün yolu "erişilemez" sayıp siliyor ve yerine bir tuzak komutu (`brk`) koyuyor. Program `SIGTRAP` ile ölüyor (çıkış kodu 133). Sızıntıdan iyi: hata en azından gürültülü.

### Kural

Ders 13.10'daki Shape'te `virtual ~Shape() = default;` yazmamızın nedeni buydu. Yıkıcı sanal olunca tablonun 2. ve 3. girişleri türetilmiş sınıfın yıkıcılarını gösteriyor, ve `delete s` önce `~Polygon`'u (o da üyelerini ve sonra `~Shape`'i) çağırıyor.

> Çok biçimli kullanılan (bir temel pointer'ı üzerinden silinebilecek) bir sınıfın yıkıcısı **ya `public` ve `virtual`, ya da `protected` ve sanal olmayan** olmalı. (Sutter, C++ Coding Standards, Madde 50)

İkinci seçenek: temel üzerinden silmeye **hiç izin verme**. `protected` bir yıkıcıyla `delete s` derleme hatası veriyor, ama türetilmiş sınıflar kendi yıkıcılarından temelinkini çağırabiliyor. Sanal yıkıcının bedeli olan vptr'yi istemediğin ama yine de kalıtım kullandığın durumlar için (Ders 13.20'deki CRTP gibi).

Sanal yıkıcının maliyeti sıfıra yakın: sınıfın zaten başka sanal fonksiyonları varsa vptr zaten orada, tabloya iki giriş ekleniyor. Bu yüzden pratik kural daha basit: **bir sınıfın herhangi bir sanal fonksiyonu varsa, yıkıcısı da sanal olsun**.

Tersi de doğru: `std::string`, `std::vector` gibi sanal yıkıcısı **olmayan** sınıflardan çok biçimli kullanım için türetme. `class Yigin : public std::vector<int>` yazıp bir `std::vector<int> *` üzerinden silersen, aynı sızıntı.

### Saf sanal yıkıcı

Bir sınıfı soyut yapmak istiyorsun ama saf sanal yapılacak başka fonksiyon yok. Yıkıcıyı saf sanal yap, ama **gövdesini de yaz**:

```cpp
struct Isaretci { virtual ~Isaretci() = 0; };
Isaretci::~Isaretci() = default;      // tanim sart: turetilmis yikicilar bunu cagiracak
```

Saf sanal bir fonksiyonun gövdesi olabiliyor. `= 0` "türetilmiş sınıflar bunu ezmek zorunda" diyor, "gövdesi yok" demiyor. Yıkıcı için gövde zorunlu, çünkü her türetilmiş yıkıcı sonunda temelinkini çağırıyor (Ders 13.9). Unutulursa bağlayıcı "undefined symbol: Isaretci::~Isaretci()" diyor.

---

## 3. Soyut sınıf mı, şablon mu, fonksiyon mu?

Arayüz, "farklı davranışları aynı kod arkasında kullanmak" için tek yol değil. Bu fazda üçünü de göreceğiz:

| | çalışma anında seçim | maliyet | ne zaman |
| --- | --- | --- | --- |
| soyut sınıf + `virtual` | evet | vptr, dolaylı çağrı | tip, çalışma anında belli olur (dosyadan okunan şekiller, eklentiler) |
| şablon (Ders 13.19–13.21) | hayır, derleme anında | kod şişmesi, sıfır çağrı maliyeti | tip derleme anında belli, hız önemli |
| `std::function` / geri çağırma (Ders 13.23) | evet | tip silme, genelde bir ayırma | tek bir fonksiyonluk arayüz |

Derleyicilerde üçü de var. LLVM'in `Pass` sınıfları uzun yıllar soyut bir temelden türetiliyordu (çalışma anında bir pass listesi kurmak için); yeni pass yöneticisi ise CRTP ve şablonlarla aynı işi tablosuz yapıyor (Ders 13.20).

---

## Alıştırmalar

**1** – `Yazici`'ya bir `DosyaYazici` ekle (Ders 13.5'teki `Dosya` RAII sınıfını bir üye olarak kullan). `rapor`'a dokunmadan çalıştığını göster. `DosyaYazici`'nın yıkıcısını yazman gerekiyor mu?

**2** – `std::vector<std::unique_ptr<Shape>>` ile `std::vector<Shape *>` arasındaki farkı yıkıcı açısından açıkla. Ders 13.10'daki programda Shape'in yıkıcısını sanal olmaktan çıkar ve ASan ile çalıştır. Circle, Rect ve Square'in hiçbir kaynağı yok: sızıntı olur mu? Yine de neden yanlış?

**3** – `Yazici`'nın yıkıcısını `protected` ve sanal olmayan yap. `std::unique_ptr<Yazici> p = std::make_unique<BellekYazici>();` derleniyor mu? `BellekYazici b; Yazici &y = b;` ile kullanım? Hangi kullanım biçimlerine izin veriyor, hangilerine vermiyor?

**4** – Bir arayüzün **kopyalanmasını** yasaklamak neden iyi bir fikir? `Yazici a = b;` (b bir `BellekYazici`) yazıldığında ne olurdu? (Yazici soyut olduğu için derlenir mi?) `Yazici &operator=(const Yazici &)` ise?

**5** – NVI kalıbıyla `Yazici`'yı yeniden düzenle: `yaz` sanal olmayan ve `public` olsun, gövdesinde `assert(s != nullptr)` ve bir sayaç artırımı yapıp `private` ve saf sanal `yaz_ic`'i çağırsın. `yazilan()` artık neden sanal olmak zorunda değil?

<details>
<summary>Cevaplar</summary>

**1** – `class DosyaYazici : public Yazici { Dosya d_; size_t n_ = 0; public: explicit DosyaYazici(const char *yol) : d_(yol, "w") {} ... };`. Yıkıcı yazmaya gerek yok: derleyicinin ürettiği yıkıcı `d_`'yi yıkıyor ve `Dosya`'nın yıkıcısı `fclose` çağırıyor. Yazici'nın yıkıcısı sanal olduğu için `DosyaYazici`'nın üretilen yıkıcısı da sanal. Sıfırın kuralı (Ders 13.7) kalıtımla da çalışıyor.

**2** – `std::vector<Shape *>` nesnelerin sahibi değil: vektör yıkılınca pointer'lar gidiyor, nesneler kalıyor (elle `delete` gerekiyor). `unique_ptr` sahibi, ve yıkılınca `delete` çağırıyor. Sanal olmayan yıkıcıyla: Circle/Rect/Square'in yıkıcılarının yapacak işi olmadığı için ASan sızıntı görmeyebilir, ama `delete` yine tanımsız davranış: `operator delete`'e yanlış boyut gidebilir (sized deallocation) ve bir gün bir türetilmiş sınıfa `std::string` üyesi eklendiğinde sızıntı başlar. Doğruluk, "şu an çalışıyor"dan bağımsız.

**3** – `unique_ptr<Yazici>` derlenmiyor: `unique_ptr`'ın silicisi `delete p` çağırıyor ve yıkıcı `protected`. Referans ve pointer ile çok biçimli **kullanım** serbest (`rapor(b, 3)` çalışıyor), çok biçimli **silme** yasak. Sahiplik her zaman somut tipte kalıyor.

**4** – `Yazici a = b;` derlenmez: soyut bir tipte değişken olamaz. Ama `Yazici &r1 = b1, &r2 = b2; r1 = r2;` derlenir (derleyicinin ürettiği `Yazici::operator=` var) ve yalnızca Yazici parçasını atar: dilimleme, bu kez atamada (Ders 13.9). BellekYazici'nın tamponu kopyalanmaz. Çok biçimli temellerde kopya kurucu ve kopya atamayı `protected` ya da `= delete` yapmak bu hatayı önler.

**5** – `public: void yaz(const char *s) { assert(s); n_ += std::strlen(s); yaz_ic(s); } size_t yazilan() const { return n_; } private: virtual void yaz_ic(const char *s) = 0; size_t n_ = 0;`. Sayım artık temelde tek bir yerde yapıldığı için her uygulamanın kendi sayacını tutmasına ve `yazilan`'ı ezmesine gerek yok. Türetilmiş sınıflar `private` bir sanal fonksiyonu ezebiliyor (erişim, ezmeyi değil çağırmayı kısıtlıyor).

</details>

---

## Kaynaklar

- Scott Meyers, *Effective C++* (3. baskı), Madde 7 ("Declare destructors virtual in polymorphic base classes") ve 34 (arayüz ile uygulama kalıtımı).
- Herb Sutter ve Andrei Alexandrescu, *C++ Coding Standards*, Madde 39 (sanal fonksiyonları sanal olmayan yap: NVI) ve 50 ("Make base class destructors public and virtual, or protected and nonvirtual").
- Herb Sutter, "Virtuality", *C/C++ Users Journal*, Eylül 2001 (gotw.ca/publications/mill18.htm).
- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 5.3 ("Abstract Types").
- "Itanium C++ ABI", §3.2.6 (`__cxa_pure_virtual`).

**Sıradaki ders:** Çoklu ve sanal kalıtım. İki temelden türeyen bir sınıf, elmas problemi, ve ikinci temele dönüşürken pointer'ın neden değiştiği (thunk'lar).
