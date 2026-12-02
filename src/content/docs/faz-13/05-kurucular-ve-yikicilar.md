---
title: "13.5 Kurucular ve yıkıcılar"
description: "Ders 13.1'deki elle çağrılan kurucu/yıkıcı çiftinin dile girmesi: kurucu, başlatma listesi ve neden gövdede atamanın const ve referans üyeler için yetmediği; varsayılan, dönüştüren, yetki devreden kurucu ve explicit; Iz sınıfıyla her nesne türünün (yerel, iç kapsam, geçici, üye, dizi, heap, static yerel, küresel) ne zaman kurulup ne zaman yıkıldığının ölçülmesi; üyelerin bildirim sırasıyla kurulup ters sırayla yıkılması ve -Wreorder-ctor; derleyicinin her çıkış yoluna yıkıcı çağrısı eklediği (x86-64); RAII ile üç erken dönüşte bile fclose'u unutmayan Dosya sınıfı."
---

Ders 13.1'de ömür hatalarının iki büyüğünü görmüştük: yıkıcıyı **hiç** çağırmamak (sızıntı) ve yıkılmış nesneyi kullanmak. İkisinin de kökü aynı: kurucu ve yıkıcı sıradan fonksiyonlardı ve onları çağırmak programcıya kalmıştı. C++'ta kurucu ve yıkıcı **dilin parçası**: derleyici bir nesne oluştuğunda kurucuyu, nesnenin ömrü bittiğinde yıkıcıyı **kendisi** çağırıyor. Bu dersin büyük fikri bu, ve adı RAII.

---

## 1. Kurucu

Kurucu (constructor), adı sınıfın adıyla aynı olan ve dönüş tipi olmayan bir üye fonksiyon. Ders 12.6'daki kesri sınıf yapalım:

```cpp
// kesir.cpp: kurucu cesitleri
#include <cstdio>
#include <cstdlib>

class Kesir {
public:
    Kesir() : Kesir(0, 1) {}                          // varsayilan kurucu, yetki devreder
    Kesir(long p) : Kesir(p, 1) {}                    // donusturen kurucu: long -> Kesir
    Kesir(long p, long q) : pay_(p), payda_(q) {      // asil kurucu
        if (payda_ == 0) { std::fprintf(stderr, "payda 0\n"); std::abort(); }
        if (payda_ < 0) { pay_ = -pay_; payda_ = -payda_; }
        long a = std::labs(pay_), b = payda_;
        while (b) { long t = a % b; a = b; b = t; }
        if (a > 1) { pay_ /= a; payda_ /= a; }
    }
    void yaz() const { std::printf("%ld/%ld\n", pay_, payda_); }
private:
    long pay_, payda_;                                // degismez: payda_ > 0, ebob = 1
};

struct Sabitli {
    const int n;                                      // atanamaz: yalnizca baslatilir
    int &ref;                                         // referans da oyle
    Sabitli(int a, int &r) : n(a), ref(r) {}
};

void goster(Kesir k) { k.yaz(); }

int main() {
    Kesir a, b(6, -8), c = 5;
    a.yaz(); b.yaz(); c.yaz();
    goster(7);                                        // 7 -> Kesir(7) kendiliginden
    int x = 1; Sabitli s(3, x); s.ref = 9;
    std::printf("s.n = %d, x = %d\n", s.n, x);
}
```

```
$ clang++ -std=c++20 -Wall kesir.cpp -o kesir && ./kesir
0/1
-3/4
5/1
7/1
s.n = 3, x = 9
```

`Kesir b(6, -8)` satırı yazıldığı anda nesne **sadeleştirilmiş ve paydası pozitif**: değişmez ilk andan itibaren sağlanmış. Ders 13.1'deki `Zaman c;`'nin içi çöplü bekleyen hali C++'ta yok. Bir nesne ancak bir kurucusu tamamlandığında var oluyor.

### Başlatma listesi

`: pay_(p), payda_(q)` kısmı **üye başlatma listesi**. Kurucunun gövdesi (`{ ... }`) çalışmadan **önce**, her üyeyi doğrudan verilen değerle kuruyor. Gövdede `pay_ = p;` yazmak da sonuçta aynı değeri verir, ama iki farkla:

- **Başlatma ile atama farklı şeyler.** Gövdeye girildiğinde bütün üyeler zaten kurulmuş oluyor. Gövdedeki `pay_ = p`, var olan bir nesneye yeni değer **atamak**. Basit tiplerde fark yok, ama üye bir `std::string` olsaydı önce boş bir string kurulur, sonra üstüne kopyalanırdı: iki iş.
- **Bazı üyeler atanamaz.** `const` bir üye ve bir referans yalnızca **başlatılabilir**:

```cpp
struct Sabitli {
    const int n;
    Sabitli(int a) { n = a; }
};
struct Yok { Yok(int); };
Yok y;
```

```
$ clang++ -std=c++20 -c sabit_hata.cpp
sabit_hata.cpp:3:5: error: constructor for 'Sabitli' must explicitly initialize the const member 'n'
sabit_hata.cpp:3:24: error: cannot assign to non-static data member 'n' with const-qualified type 'const int'
sabit_hata.cpp:6:5: error: no matching constructor for initialization of 'Yok'
```

### Kurucu çeşitleri

- **Varsayılan kurucu**: argümansız çağrılabilen kurucu (`Kesir a;`). Hiç kurucu yazmazsan derleyici bir tane üretiyor: her üyeyi varsayılan biçimde kuruyor (ya da `= 0` gibi bir başlatıcısı varsa onunla). **Herhangi bir** kurucu yazdığın anda bu üretim duruyor: son hata satırındaki `Yok y;` bu yüzden derlenmiyor. Geri istemek için `Yok() = default;`.
- **Yetki devreden kurucu** (delegating constructor): `Kesir() : Kesir(0, 1) {}`. Bütün doğrulama tek bir kurucuda kalıyor.
- **Dönüştüren kurucu**: tek argümanlı bir kurucu, o tipten sınıfa **kendiliğinden dönüşüm** tanımlıyor. `Kesir c = 5` ve `goster(7)` bu yüzden çalışıyor: derleyici `7`'den sessizce bir `Kesir` kuruyor. Kesir için istediğimiz bu, ama çoğu zaman sürpriz. `explicit` anahtar sözcüğü bunu kapatıyor:

```
$ sed 's/    Kesir(long p)/    explicit Kesir(long p)/' kesir.cpp > kesir2.cpp
$ clang++ -std=c++20 -c kesir2.cpp
kesir2.cpp:30:24: error: no viable conversion from 'int' to 'Kesir'
kesir2.cpp:32:5: error: no matching function for call to 'goster'
```

Ders 13.13'teki `explicit` dönüşüm işleçleri de aynı fikirde. Pratik kural: tek argümanlı kurucuyu, dönüşümün **anlamı kesin olarak aynıysa** (5 ile 5/1 gibi) explicit yapma, gerisinde yap. `std::vector<int> v = 10;` bu yüzden derlenmiyor: on elemanlı bir vektör, "10" sayısı değil.

---

## 2. Yıkıcı ve nesne ömrü

Yıkıcı (destructor) `~SinifAdi()`: argümansız, dönüş tipi yok, sınıf başına bir tane. Ne zaman çağrıldığını görmek için her kuruluşu ve yıkılışı yazdıran bir sınıf:

```cpp
// iz.cpp: kurucu ve yikici ne zaman calisiyor?
#include <cstdio>

struct Iz {
    const char *ad;
    explicit Iz(const char *a) : ad(a) { std::printf("  + %s\n", ad); }
    ~Iz()                              { std::printf("  - %s\n", ad); }
};

struct Ikili {
    Iz ilk, ikinci;                             // bildirim sirasi: once ilk, sonra ikinci
    Ikili() : ikinci("ikinci uye"), ilk("ilk uye") { std::printf("  Ikili govdesi\n"); }
    ~Ikili() { std::printf("  ~Ikili govdesi\n"); }
};

Iz kuresel("kuresel");                          // main'den once kurulur

Iz yap(const char *a) { return Iz(a); }

void fonk() {
    static Iz yerel_static("static yerel");     // ilk cagrida bir kez
    std::printf("  fonk calisti\n");
}

int main() {
    std::printf("main basladi\n");
    Iz a("a");
    {
        Iz b("b");
        Iz c("c");
        std::printf("ic kapsam bitiyor\n");
    }
    std::printf("gecici:\n");
    std::printf("  uzunluk = %zu\n", sizeof(Iz("gecici")));        // sizeof degerlendirmez
    (void)yap("dondurulen");                                        // ifade sonunda olur
    std::printf("uyeler:\n");
    { Ikili k; }
    std::printf("dizi:\n");
    { Iz d[2] = { Iz("d0"), Iz("d1") }; }
    std::printf("heap:\n");
    Iz *h = new Iz("heap");
    delete h;
    fonk(); fonk();
    std::printf("main bitiyor\n");
}
```

```
$ clang++ -std=c++20 -Wall iz.cpp -o iz && ./iz
iz.cpp:12:15: warning: field 'ikinci' will be initialized after field 'ilk' [-Wreorder-ctor]
  + kuresel
main basladi
  + a
  + b
  + c
ic kapsam bitiyor
  - c
  - b
gecici:
  uzunluk = 8
  + dondurulen
  - dondurulen
uyeler:
  + ilk uye
  + ikinci uye
  Ikili govdesi
  ~Ikili govdesi
  - ikinci uye
  - ilk uye
dizi:
  + d0
  + d1
  - d1
  - d0
heap:
  + heap
  - heap
  + static yerel
  fonk calisti
  fonk calisti
main bitiyor
  - a
  - static yerel
  - kuresel
```

Bu çıktı C++ nesne ömrünün neredeyse bütün kurallarını gösteriyor:

| nesne | kuruluş | yıkılış |
| --- | --- | --- |
| yerel (`a`, `b`, `c`) | tanımlandığı satırda | kapsamın sonunda, **ters sırayla** (`c` sonra `b`) |
| geçici (`yap(...)`'ın sonucu) | ifadenin içinde | ifadenin sonunda (`;`) |
| üye (`ilk`, `ikinci`) | sınıfın gövdesinden **önce**, **bildirim sırasıyla** | sınıfın yıkıcı gövdesinden **sonra**, ters sırayla |
| dizi elemanı | 0'dan başlayarak | sondan başlayarak |
| heap (`new`) | `new` satırında | `delete` satırında, ve yalnızca orada |
| static yerel | ilk çağrıda bir kez | `main` bittikten sonra |
| küresel | `main`'den önce | `main` bittikten sonra, ters sırayla |

Üç incelik:

- **Üyelerin sırası listede yazıldığı gibi değil.** Başlatma listesine `ikinci`'yi önce yazdık, ama `ilk` önce kuruldu: üyeler **sınıfta bildirildikleri sırayla** kuruluyor. Derleyici bunu `-Wreorder-ctor` ile uyarıyor, çünkü bir üye diğerinin değerine dayanarak başlatılıyorsa (`b(a + 1)`) yanlış sırada yazmak, henüz kurulmamış bir üyeyi okumak demek.
- **Ters sıra kuralı her yerde aynı.** Sonra kurulan önce yıkılıyor: yerellerde, üyelerde, dizilerde, küresellerde. Sebebi: sonra kurulan nesne, öncekine bağlı olabilir (`Iz c` kurulurken `b`'yi kullanmış olabilir), dolayısıyla `b`'den önce gitmeli. Ders 13.1'deki "önce tampon, sonra struct" kuralının genellemesi.
- **`sizeof` ifadeyi değerlendirmiyor**: `Iz("gecici")` hiç kurulmadı. `sizeof` yalnızca tipe bakıyor.

`new` ve `delete`, `malloc` ve `free`'nin kurucu bilen halleri: `new Iz("heap")` önce bellek ayırıyor, sonra o adreste kurucuyu çağırıyor. `delete h` önce yıkıcıyı çağırıyor, sonra belleği bırakıyor. `malloc` ile ayrılan bellekte kurucu **çalışmaz**: C++'ta nesne yaratmak için `malloc` kullanılmaz.

---

## 3. Derleyici yıkıcıyı nereye koyuyor

"Kapsamın sonunda çağrılır" ne demek, fonksiyonun ortasında bir `return` varsa? Kurucusu ve yıkıcısı başka bir dosyada olan (satır içine alınamayan) bir sınıfla deneyelim:

```cpp
struct K { int *p; K(); ~K(); void kullan(); };
int f(bool b) {
    K k;
    if (b) return 1;
    k.kullan();
    return 2;
}
```

```
$ clang++ -std=c++20 -O2 -fno-exceptions --target=x86_64-linux-gnu -S kapsam.cpp -o -
_Z1fb:
	pushq	%rbp
	pushq	%rbx
	pushq	%rax                    # yiginda k icin 8 bayt
	movl	%edi, %ebp
	movq	%rsp, %rdi              # this = &k
	callq	_ZN1KC1Ev@PLT           # K::K()
	movl	$1, %ebx                # donus degeri 1 (b dogruysa)
	testl	%ebp, %ebp
	jne	.LBB0_2                     # b ise dogrudan yikiciya
	movq	%rsp, %rdi
	callq	_ZN1K6kullanEv@PLT      # k.kullan()
	movl	$2, %ebx                # donus degeri 2
.LBB0_2:
	movq	%rsp, %rdi
	callq	_ZN1KD1Ev@PLT           # K::~K(): her iki yol da buradan geciyor
	movl	%ebx, %eax
	addq	$8, %rsp
	popq	%rbx
	popq	%rbp
	retq
```

İki `return`, ama tek bir çıkış: derleyici dönüş değerini `ebx`'e koyup her iki yolu da yıkıcı çağrısına (`_ZN1KD1Ev`, `D1` = tam nesne yıkıcısı) yönlendirmiş. Kurucu `_ZN1KC1Ev` (`C1` = tam nesne kurucusu). `C2`/`D2` adlı ikinci sürümler de var ve kalıtımda temel sınıf parçasını kurmak için kullanılıyor (Ders 13.12).

`-fno-exceptions`'ı kodu kısa tutmak için verdik. İstisnalar açıkken bir de `kullan()`'ın istisna fırlatıp fonksiyondan çıktığı **üçüncü** bir yol var: o yolda da `~K()` çağrılıyor, ama farklı bir mekanizmayla (Ders 13.14).

---

## 4. RAII: kaynak = nesne

Şimdi bu mekanizmayı bir kaynağı yönetmek için kullanalım. Fikir: bir kaynağı (dosya, bellek, kilit, soket) **kurucuda al**, **yıkıcıda bırak**. Nesnenin ömrü kaynağın ömrü oluyor ve derleyici yıkıcıyı her çıkış yoluna koyduğu için kaynak **hiçbir yolda unutulmuyor**. Adı tuhaf bir kısaltma: **RAII**, "Resource Acquisition Is Initialization" (kaynak edinmek, başlatmaktır). Stroustrup'un kendisi de adın iyi olmadığını söylüyor; asıl işi yapan yıkıcı.

```cpp
// dosya.hpp: RAII ile FILE* sarmalayici
#pragma once
#include <cstdio>

class Dosya {
public:
    Dosya(const char *yol, const char *kip) : f_(std::fopen(yol, kip)) {
        ++acik_;
    }
    ~Dosya() {
        if (f_) std::fclose(f_);
        --acik_;
    }
    Dosya(const Dosya &) = delete;              // kopyalanamaz: Ders 13.6
    Dosya &operator=(const Dosya &) = delete;

    bool acik() const { return f_ != nullptr; }
    bool satir_oku(char *t, int n) { return f_ && std::fgets(t, n, f_); }
    void yaz(const char *s) { if (f_) std::fputs(s, f_); }

    static int acik_sayisi() { return acik_; }
private:
    std::FILE *f_;
    static inline int acik_ = 0;
};
```

```cpp
#include <cstdio>
#include <cstring>
#include "dosya.hpp"

// ilk satiri "#" ile baslayan dosyalari reddet; kac satir oldugunu dondur
int satir_say(const char *yol) {
    Dosya d(yol, "r");
    if (!d.acik()) return -1;                   // erken donus 1
    char t[256];
    if (!d.satir_oku(t, sizeof t)) return 0;    // erken donus 2
    if (t[0] == '#') return -2;                 // erken donus 3
    int n = 1;
    while (d.satir_oku(t, sizeof t)) n++;
    return n;                                   // her yolda ~Dosya calisir
}

int main() {
    {
        Dosya w("a.txt", "w"); w.yaz("bir\niki\nuc\n");
        Dosya y("b.txt", "w"); y.yaz("# yorum\nveri\n");
        std::printf("yazarken acik: %d\n", Dosya::acik_sayisi());
    }
    const char *yollar[] = { "a.txt", "b.txt", "yok.txt" };
    for (const char *y : yollar)
        std::printf("%-8s -> %2d  (acik dosya: %d)\n", y, satir_say(y), Dosya::acik_sayisi());
}
```

```
$ clang++ -std=c++20 -Wall -O2 raii.cpp -o raii && ./raii
yazarken acik: 2
a.txt    ->  3  (acik dosya: 0)
b.txt    -> -2  (acik dosya: 0)
yok.txt  -> -1  (acik dosya: 0)
```

`satir_say`'in dört çıkışı var ve hiçbirinde `fclose` yazmadık. Her çağrıdan sonra açık dosya sayısı 0. Yazma bloğunun sonunda da iki dosya `fclose` ile kapanıp tamponları diske yazıldı: aksi halde okuma tarafı boş dosya görürdü.

Aynı fonksiyonun C'deki hali, Linux çekirdeğinde de kullanılan `goto` ile temizlik kalıbı olurdu:

```c
int satir_say(const char *yol) {
    int sonuc;
    FILE *f = fopen(yol, "r");
    if (!f) return -1;
    char t[256];
    if (!fgets(t, sizeof t, f)) { sonuc = 0; goto son; }
    if (t[0] == '#') { sonuc = -2; goto son; }
    sonuc = 1;
    while (fgets(t, sizeof t, f)) sonuc++;
son:
    fclose(f);
    return sonuc;
}
```

Doğru, ama her yeni erken çıkışta `goto son`'u hatırlamak gerekiyor, ve iki kaynak varsa iki etiket, doğru sırada. C++ sürümünde bu iş derleyicinin. Üstelik istisnalarla (Ders 13.14) C'de hiç olmayan bir çıkış yolu ekleniyor ve `goto` ona yetişemiyor.

`Dosya(const Dosya &) = delete` satırı şimdilik bir bilmece: bir `Dosya`'yı kopyalarsak ne olur? İki nesne aynı `FILE *`'ı tutar ve **ikisinin de** yıkıcısı `fclose` çağırır. Bunu ve çözümlerini Ders 13.6 ve 13.7'de işleyeceğiz. Ders 13.24'te göreceğimiz `std::unique_ptr` ve standart kütüphanedeki `std::fstream`, `std::lock_guard`, `std::vector` hepsi RAII sınıfları.

---

## Alıştırmalar

**1** – Ders 13.4'teki `Dizgi` sınıfına kurucu (`Dizgi(const char *ilk = "")`) ve yıkıcı ekle. `Iz` gibi yazdıran bir sürümle, bir fonksiyon içinde üç `Dizgi` oluşturup erken `return` ile çıkınca üçünün de yıkıldığını göster. ASan ile sızıntı olmadığını doğrula.

**2** – `Iz` ile şunları dene ve kuruluş/yıkılış sırasını önceden tahmin et: `Iz x = Iz("x");`, `const Iz &r = Iz("r");` (sonra birkaç satır daha), `Iz("adsiz");` (isimsiz, tek başına bir satır). Geçici nesnenin ömrü `const &`'e bağlanınca ne oluyor?

**3** – İki küresel nesne iki **farklı** `.cpp` dosyasında tanımlıysa ve birinin kurucusu diğerini kullanıyorsa ne olur? ("static initialization order fiasco") `fonk()` içindeki `static` yerel nesne bunu nasıl çözüyor?

**4** – `Kesir`'in kurucusu payda 0 olunca `abort` ediyor. Bunun yerine nesneyi "geçersiz" bir durumda bırakıp `gecerli()` diye sorulabilir yapmak ile istisna fırlatmak arasındaki farkları düşün. Hangisi değişmezi daha iyi koruyor?

**5** – `new Iz[3]` ile ayrılan diziyi `delete` (köşeli parantezsiz) ile silersen ne olur? ASan ne diyor? `new[]` diziye kaç eleman olduğunu `delete[]` için nerede saklıyor olabilir?

<details>
<summary>Cevaplar</summary>

**1** – Kurucu tamponu ayırır, yıkıcı `delete[] v_;` (ya da `free`) yapar. Erken `return` sırasında üç nesne ters sırayla yıkılır. ASan sızıntı bildirmez. Kopyalama henüz tanımlı olmadığı için bir `Dizgi`'yi değerle bir fonksiyona geçirme: derleyicinin ürettiği kopya, tamponu iki kez serbest bırakır (Ders 13.6'nın konusu).

**2** – `Iz x = Iz("x");`: C++17'den beri tek bir nesne kuruluyor (zorunlu kopya atlama, "guaranteed copy elision"), bir `+ x` ve kapsam sonunda bir `- x`. `const Iz &r = Iz("r");`: geçici nesnenin ömrü referansın ömrüne **uzatılıyor**, kapsam sonuna kadar yaşıyor. `Iz("adsiz");`: kuruluyor ve aynı satırın sonunda yıkılıyor; `std::lock_guard<std::mutex>(m);` yazıp kilidin hemen bırakılması gerçek hayatta bu yüzden yapılan bir hata.

**3** – Farklı çeviri birimlerindeki küresellerin kurulma sırası **belirsiz**: biri, henüz kurulmamış diğerini kullanabilir. Fonksiyon içindeki `static` nesne ilk çağrıldığında kuruluyor ("Meyers singleton", Ders 13.16): kullanılmadan önce kurulduğu garanti. C++11'den beri bu kuruluş iş parçacığı açısından da güvenli (derleyici bir koruma bayrağı ve kilit ekliyor).

**4** – "Geçersiz durum" yaklaşımında her işlem önce `gecerli()` diye sormalı ve değişmez "ya geçerlidir ya da işaretlidir"e zayıflıyor: unutan biri geçersiz nesneyi kullanır. İstisna fırlatan kurucuda nesne **hiç oluşmuyor**: kurucusu tamamlanmamış bir nesne yok ve yıkıcısı da çağrılmıyor. Değişmez tam korunuyor. Bedeli istisna mekanizması (Ders 13.14). Üçüncü yol: kurucuyu `private` yapıp `std::optional<Kesir> Kesir::yap(p, q)` gibi bir fabrika fonksiyonu (Ders 13.16, 13.26).

**5** – Tanımsız davranış. Clang derlerken `-Wmismatched-new-delete` ile uyarıyor; çalışırken ASan "attempting free on address which was not malloc()-ed" diyor. Neden "malloc edilmemiş" bir adres? Itanium ABI'de, yıkıcısı önemsiz olmayan tiplerin dizileri için `new[]` istenen bellekten 8 (ya da 16) bayt fazla ayırıp **başa eleman sayısını** yazıyor ("array cookie") ve kullanıcıya ondan sonraki adresi veriyor. `delete[]` bu sayıyı okuyup o kadar yıkıcı çağırıyor ve asıl bloğun başını serbest bırakıyor. `delete` ise yalnızca ilk elemanın yıkıcısını çağırıp kullanıcıya verilen adresi, yani bloğun başından 8 bayt sonrasını serbest bırakmaya çalışıyor: ASan'ın gördüğü, hiç ayrılmamış bir adres.

</details>

---

## Kaynaklar

- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 5.2.2 (kurucular ve yıkıcılar) ve 6.3 (kaynak yönetimi).
- Bjarne Stroustrup, *The Design and Evolution of C++*, Bölüm 16.5 (RAII'nin istisnalarla birlikte doğuşu).
- Scott Meyers, *Effective C++* (3. baskı), Madde 4 ("Make sure that objects are initialized before they're used") ve 13 ("Use objects to manage resources").
- Stanley B. Lippman, *Inside the C++ Object Model*, Bölüm 2 ("The Semantics of Constructors") ve 6.1 (nesne ömrü).
- "Itanium C++ ABI", §5.1.4 (kurucu ve yıkıcı türlerinin `C1`/`C2`/`D0`/`D1`/`D2` kodlaması) ve §2.7 (array cookie).

**Sıradaki ders:** Kopyalama. Kopya kurucu ve kopya atama, `Dizgi`'yi kopyalayınca neden programın çöktüğü, sığ ve derin kopya, ve üçün kuralı.
