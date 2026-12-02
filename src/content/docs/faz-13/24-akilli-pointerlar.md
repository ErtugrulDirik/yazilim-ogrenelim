---
title: "13.24 Akıllı pointer'lar"
description: "Sahipliği tiplere yazmak: tek sahipli unique_ptr'ın bir ham pointer kadar (8 bayt) olduğu ve new/delete ile elle yazılmış koddan bayt bayt aynı kodu ürettiği, kopyalanamayıp yalnızca taşınabildiği; durumsuz silicinin boş temel optimizasyonuyla bedava, fonksiyon pointer'ı silicinin 16 bayt olduğu, Ders 13.5'teki Dosya'nın tek satırlık hali; özyinelemeli bağlı liste ve otomatik yıkım; paylaşılan sahiplik: shared_ptr'ın 16 baytı ve kontrol bloğu, new ile 2, make_shared ile 1 ayırma, use_count; iki Kisi'nin birbirini tutunca 160 baytın sızması (LeakSanitizer) ve weak_ptr ile çözüm; tek ayırmalı, atomik ya da atomik olmayan sayaçlı Ortak<T>'yi sıfırdan yazmak, placement new ve kopya başına 8.5 / 6.3 / 3.8 / 0.3 ns."
---

Ders 13.1'den beri her derste aynı soruyla karşılaştık: **bu belleği kim serbest bırakacak?** Ders 13.5'in RAII'si "kurucuda al, yıkıcıda bırak" dedi, Ders 13.6–13.7 kopyalama ve taşımanın bu kuralı nasıl bozabileceğini gösterdi. Bu ders, RAII'yi heap'teki **herhangi bir** nesneye uygulayan standart sınıfları işliyor. Fikir: bir pointer'ın tipi, sadece neyi gösterdiğini değil, gösterdiği şeyin **sahibinin kim olduğunu** da söylesin.

| tip | sahiplik | kopyalanabilir mi | maliyet |
| --- | --- | --- | --- |
| `T *` (ham) | yok: sadece bakıyor | evet | sıfır |
| `std::unique_ptr<T>` | tek sahip | hayır, yalnızca taşınır | sıfır |
| `std::shared_ptr<T>` | paylaşılan, son sahip siler | evet (sayaç artar) | kontrol bloğu + atomik sayaç |
| `std::weak_ptr<T>` | sahip değil, ama nesnenin hâlâ yaşayıp yaşamadığını bilir | evet | kontrol bloğu |

---

## 1. `unique_ptr`: tek sahip, sıfır maliyet

```cpp
// tekil.cpp: unique_ptr -- tek sahip, sifir maliyet
#include <cstdio>
#include <memory>

struct Dugum { int v; std::unique_ptr<Dugum> sonraki; ~Dugum() { std::printf("  ~Dugum(%d)\n", v); } };

struct FcloseSil { void operator()(std::FILE *f) const { std::printf("  fclose\n"); std::fclose(f); } };
using DosyaP = std::unique_ptr<std::FILE, FcloseSil>;          // Ders 13.5'teki Dosya, tek satirda

std::unique_ptr<Dugum> liste(int n) {                           // sahiplik donus degeriyle cikiyor
    std::unique_ptr<Dugum> bas;
    for (int i = n; i >= 1; i--) bas = std::make_unique<Dugum>(i, std::move(bas));
    return bas;
}

int main() {
    std::printf("sizeof: ham pointer %zu, unique_ptr<int> %zu, unique_ptr<FILE, FcloseSil> %zu, unique_ptr<FILE, int(*)(FILE*)> %zu\n",
                sizeof(int *), sizeof(std::unique_ptr<int>), sizeof(DosyaP), sizeof(std::unique_ptr<std::FILE, int (*)(std::FILE *)>));
    {
        auto l = liste(3);
        auto l2 = std::move(l);                                  // kopya yok: tasima
        std::printf("l bos mu: %d, l2->v = %d\n", l == nullptr, l2->v);
        std::printf("kapsam bitiyor:\n");
    }
    {
        DosyaP f(std::fopen("deneme.txt", "w"));
        std::fputs("merhaba\n", f.get());
        std::printf("dosya kapsami bitiyor:\n");
    }
}
```

```
$ clang++ -std=c++20 -Wall -O2 tekil.cpp -o tk && ./tk
sizeof: ham pointer 8, unique_ptr<int> 8, unique_ptr<FILE, FcloseSil> 8, unique_ptr<FILE, int(*)(FILE*)> 16
l bos mu: 1, l2->v = 1
kapsam bitiyor:
  ~Dugum(1)
  ~Dugum(2)
  ~Dugum(3)
dosya kapsami bitiyor:
  fclose
```

- **Kopyalanamaz, taşınabilir.** `unique_ptr`'ın kopya kurucusu `= delete` (Ders 13.6'daki üçüncü seçenek), ve taşıma kurucusu pointer'ı alıp kaynağı boşaltıyor (Ders 13.7). "Tek sahip" kuralı tipin içinde: iki `unique_ptr` aynı nesneyi gösteremez, ve Ders 13.6'daki çift `delete` bu yüzden imkânsız.

```
$ clang++ -std=c++20 -c kopya_hata.cpp      # auto a = std::make_unique<int>(5); auto b = a;
kopya_hata.cpp:2:51: error: call to implicitly-deleted copy constructor of 'unique_ptr<int>'
```

- **Sahiplik açıkça el değiştiriyor.** `liste` fonksiyonu bir `unique_ptr` döndürüyor: "bu listenin sahibi artık sensin". `std::move(bas)` ise "bu düğümün sahibi artık yeni düğüm". Bir fonksiyonun imzası, belleği kimin bırakacağını söylüyor, ve bunu yanlış anlamak derlenmiyor.
- **Özyinelemeli yıkım.** Bir `Dugum`, bir sonrakinin sahibi. `l2` yıkılınca ilk düğüm yıkılıyor, onun `sonraki` üyesi ikinci düğümü yıkıyor, ve böyle devam ediyor: Ders 8.2'deki `liste_sil` döngüsü yazılmadan. (Bir dikkat: milyonlarca düğümlük bir listede bu özyineleme yığını taşırabilir; Alıştırma 1.)
- **`std::make_unique<T>(args...)`**, Ders 13.23'teki `yap`: argümanları mükemmel iletimle kurucuya veriyor. C++20'de `Dugum` gibi kurucusu olmayan bir topluluk (aggregate) tip de parantezli argümanlarla kurulabiliyor.

### Silici ve boş temel optimizasyonu

`unique_ptr<T, D>`'nin ikinci şablon parametresi bir **silici** (deleter): yıkılırken `delete p` yerine `D()(p)` çağrılıyor. `FcloseSil`, Ders 13.5'teki `Dosya` sınıfının bütün işini tek satırda yapıyor: `DosyaP` hem RAII hem taşınabilir.

Boyutlara dikkat: `FcloseSil` ile **8 bayt**, `int (*)(FILE *)` (bir fonksiyon pointer'ı silici) ile **16 bayt**. `FcloseSil` durumu olmayan boş bir sınıf, ve `unique_ptr` onu Ders 13.9, Alıştırma 4'teki **boş temel optimizasyonuyla** (ya da `[[no_unique_address]]`) sıfır baytta saklıyor. Fonksiyon pointer'ı ise bir değer, ve her nesnede tutulması gerekiyor. Lambda silici (`[](FILE *f) { fclose(f); }`) de boş bir sınıf: bedava.

### Makine düzeyinde

```cpp
#include <memory>
void kullan(int *);
void ham()    { int *p = new int(7); kullan(p); delete p; }
void akilli() { auto p = std::make_unique<int>(7); kullan(p.get()); }
int oku_ham(int *p) { return *p; }
int oku_akilli(const std::unique_ptr<int> &p) { return *p; }
```

```
$ clang++ -std=c++20 -O2 -fno-exceptions -S up_asm.cpp -o -
__Z3hamv:
	add	x29, sp, #16
	mov	w0, #4
	bl	__Znwm                  ; operator new(4)
	mov	x19, x0
	mov	w8, #7
	str	w8, [x0]
	bl	__Z6kullanPi
	mov	x0, x19
	mov	w1, #4
	b	__ZdlPvm                ; operator delete(p, 4)
__Z6akilliv:
	add	x29, sp, #16
	mov	w0, #4
	bl	__Znwm
	mov	x19, x0
	mov	w8, #7
	str	w8, [x0]
	bl	__Z6kullanPi
	mov	x0, x19
	mov	w1, #4
	b	__ZdlPvm
__Z7oku_hamPi:
	ldr	w0, [x0]
	ret
__Z10oku_akilliRKNSt3__110unique_ptrIiNS_14default_deleteIiEEEE:
	ldr	x8, [x0]                ; once unique_ptr'in icindeki pointer
	ldr	w0, [x8]                ; sonra int
	ret
```

`ham` ile `akilli` **bayt bayt aynı** (istisnalar açık olsaydı `akilli`'de bir iniş pedi olurdu ve `ham`, `kullan` fırlatırsa belleği **sızdırırdı**: Ders 13.14). `unique_ptr` bir soyutlama, ama bedeli sıfır.

Son iki fonksiyon bir kullanım dersi veriyor: `const std::unique_ptr<int> &` alan fonksiyon, bir pointer'a pointer alıyor ve bir dolaylılık fazla. Ayrıca sahiplikle ilgilenmeyen bir fonksiyonu gereksiz yere bir sahiplik biçimine bağlıyor. Kural:

> Sahipliği **almayan** fonksiyonlar `T *` ya da `T &` alsın. `unique_ptr<T>` değerle almak "sahipliği bana ver" demek, `unique_ptr<T> &` almak "sahipliğini değiştirebilirim" demek.

Akıllı pointer'lar ham pointer'ları yasaklamıyor: ham pointer artık yalnızca "sahip olmayan gözlemci" anlamına geliyor.

---

## 2. `shared_ptr`: paylaşılan sahiplik

Bazen bir nesnenin tek bir sahibi yok. Ders 12.13'teki türev ifadesinin ortak alt ifadeleri (Alıştırma 4'teki DAG), bir önbellekteki girdiler, birden çok iş parçacığının kullandığı bir yapılandırma: nesne, **son kullanıcısı bıraktığında** silinmeli. `shared_ptr` bunu bir **referans sayacıyla** yapıyor.

```cpp
// paylasimli.cpp: shared_ptr, kontrol blogu, dongu ve weak_ptr
#include <cstdio>
#include <cstdlib>
#include <memory>
#include <new>
#include <string>

static int yeni = 0;
void *operator new(size_t n) { yeni++; if (void *p = std::malloc(n)) return p; throw std::bad_alloc(); }
void operator delete(void *p) noexcept { std::free(p); }
void operator delete(void *p, size_t) noexcept { std::free(p); }

struct Kisi {
    std::string ad;
    std::shared_ptr<Kisi> es;            // guclu: es'i hayatta tutar
    std::weak_ptr<Kisi> es_zayif;        // zayif: tutmaz
    explicit Kisi(std::string a) : ad(std::move(a)) {}
    ~Kisi() { std::printf("  ~Kisi(%s)\n", ad.c_str()); }
};

int main() {
    std::printf("sizeof: shared_ptr %zu, weak_ptr %zu\n", sizeof(std::shared_ptr<int>), sizeof(std::weak_ptr<int>));
    yeni = 0; { std::shared_ptr<int> a(new int(5)); }      std::printf("shared_ptr(new int): %d ayirma\n", yeni);
    yeni = 0; { auto a = std::make_shared<int>(5); }       std::printf("make_shared<int>:    %d ayirma\n", yeni);

    auto a = std::make_shared<Kisi>("Ada");
    std::printf("a.use_count = %ld\n", a.use_count());
    {
        auto b = a, c = a;                                   // kopya: sayac artar, nesne kopyalanmaz
        std::printf("iki kopya sonrasi use_count = %ld\n", a.use_count());
    }
    std::printf("kopyalar gitti, use_count = %ld\n", a.use_count());
    std::weak_ptr<Kisi> w = a;
    std::printf("weak_ptr: use_count %ld, expired %d\n", w.use_count(), w.expired());
    a.reset();
    std::printf("a.reset() sonrasi: expired %d, lock() bos mu: %d\n", w.expired(), w.lock() == nullptr);

    std::printf("dongu (guclu-guclu):\n");
    {
        auto x = std::make_shared<Kisi>("Ali"), y = std::make_shared<Kisi>("Ayse");
        x->es = y; y->es = x;                                 // birbirini hayatta tutuyor
    }
    std::printf("  (kapsam bitti, yikici cagrilmadi)\n");
    std::printf("dongu (guclu-zayif):\n");
    {
        auto x = std::make_shared<Kisi>("Can"), y = std::make_shared<Kisi>("Cem");
        x->es = y; y->es_zayif = x;
    }
}
```

```
$ clang++ -std=c++20 -Wall -O1 -g -fsanitize=address paylasimli.cpp -o ps && ASAN_OPTIONS=detect_leaks=1 ./ps
sizeof: shared_ptr 16, weak_ptr 16
shared_ptr(new int): 2 ayirma
make_shared<int>:    1 ayirma
a.use_count = 1
iki kopya sonrasi use_count = 3
kopyalar gitti, use_count = 1
weak_ptr: use_count 1, expired 0
  ~Kisi(Ada)
a.reset() sonrasi: expired 1, lock() bos mu: 1
dongu (guclu-guclu):
  (kapsam bitti, yikici cagrilmadi)
dongu (guclu-zayif):
  ~Kisi(Can)
  ~Kisi(Cem)
==35371==ERROR: LeakSanitizer: detected memory leaks
Indirect leak of 80 byte(s) in 1 object(s) allocated from:
    ...
    #10 0x000102e2cf74 in main paylasimli.cpp:40
Indirect leak of 80 byte(s) in 1 object(s) allocated from:
    ...
SUMMARY: AddressSanitizer: 160 byte(s) leaked in 2 allocation(s).
```

### Kontrol bloğu

`sizeof(shared_ptr) = 16`: iki pointer. Biri nesneyi, diğeri bir **kontrol bloğunu** gösteriyor:

```
shared_ptr a ---+--> [ Kisi nesnesi ]
                |
                +--> kontrol blogu: { vptr | guclu sayac | zayif sayac | (silici, allocator) }
shared_ptr b ---+    (ayni iki pointer)
```

Kontrol bloğu nesnenin **dışında**: `shared_ptr<int>(new int(5))` iki ayırma yapıyor (int'in kendisi ve blok). `make_shared<int>(5)` ise **tek** bir ayırmada blok ile nesneyi yan yana koyuyor: yarı ayırma, ve nesne ile sayaç aynı önbellek satırında. Bu yüzden `make_shared` her zaman tercih ediliyor. Sızan 80 baytlık bloklar `make_shared`'in tek ayırmasıydı: 24 baytlık kontrol bloğu (vptr ve iki sayaç) + 56 baytlık `Kisi` (`string` 24, `shared_ptr` 16, `weak_ptr` 16).

- **Kopya, nesneyi değil sayacı çoğaltıyor.** `auto b = a, c = a;` iki sayaç artırımı; `use_count` 3. Kopyalar yıkılınca sayaç 1'e iniyor.
- **Son sahip siliyor.** `a.reset()` sayacı 0'a indirdi ve `~Kisi(Ada)` hemen çalıştı.
- **Sayaç atomik.** İki iş parçacığı aynı nesnenin `shared_ptr`'larını aynı anda kopyalayıp yıkabiliyor: artırma ve azaltma Ders 10.12'deki atomik işlemler. Bu, tek iş parçacıklı bir programda bile ödenen bir bedel (bölüm 3'teki ölçüm). Dikkat: atomik olan **sayaç**; gösterilen nesneye erişim değil, ve aynı `shared_ptr` **değişkenine** iki iş parçacığından yazmak da değil.
- **Silici kontrol bloğunda.** `shared_ptr`'ın silicisi tipin parçası değil (`unique_ptr`'ın aksine): farklı silicili `shared_ptr<FILE>`'lar aynı tipte. Kontrol bloğunun vptr'si bu yüzden var (tip silme, Ders 13.23'teki `std::function` gibi). Bir sonucu: `shared_ptr<Taban>`, `make_shared<Turetilmis>()`'ten kurulduğunda Taban'ın yıkıcısı sanal olmasa bile **doğru** yıkıcı çağrılıyor (Ders 13.11'deki tuzağın shared_ptr'da olmaması), çünkü silici kurulduğu anda Turetilmis tipiyle yakalandı.

### Döngüler ve `weak_ptr`

Referans sayımının bilinen zaafı: Ali, Ayşe'nin sahibi; Ayşe, Ali'nin. Kapsam bitince `x` ve `y` değişkenleri gidiyor, ama her nesnenin sayacı 1'de kalıyor: **birbirlerini hayatta tutuyorlar**. Hiçbir yıkıcı çalışmadı ve LeakSanitizer 160 bayt buldu. "Indirect leak": iki blok birbirinden erişilebilir, ama programın hiçbir yerinden erişilemiyor. Ders 10.20'deki çöp toplayıcı bu döngüleri bulabiliyordu (erişilebilirlik izleyerek); referans sayımı bulamıyor.

Çözüm, döngünün bir kolunu **zayıf** yapmak. `weak_ptr` nesneyi hayatta tutmuyor (güçlü sayacı artırmıyor), ama kontrol bloğunu tutuyor (zayıf sayacı artırıyor), dolayısıyla nesnenin **hâlâ yaşayıp yaşamadığını** sorabiliyor:

- `w.expired()`: nesne silindi mi?
- `w.lock()`: yaşıyorsa bir `shared_ptr` (sayacı artırarak, ki kullanırken silinmesin), değilse boş.

Can–Cem çiftinde Cem'den Can'a giden bağlantı zayıf: Can'ın güçlü sayacı yalnızca `x`, ve kapsam bitince ikisi de yıkıldı. Kontrol bloğunun kendisi, zayıf sayaç da 0'a inene kadar yaşıyor: `make_shared`'in tek ayırmasında bu, nesnenin **belleğinin** (yıkıcısı çağrılmış olsa da) son `weak_ptr` gidene kadar bırakılamaması demek.

Tasarım kuralı: bir ağaçta ebeveyn çocuklarının sahibi (`unique_ptr` ya da `shared_ptr`), çocuktan ebeveyne giden bağlantı ham pointer ya da `weak_ptr`. Ders 13.18'deki gözlemciler için de `weak_ptr` tutmak, sarkan gözlemci sorununun bir çözümüydü.

---

## 3. Sıfırdan bir paylaşılan pointer

Mekanizmayı görmek için kendimiz yazalım: `make_shared` gibi tek ayırmalı, ve sayacın atomik olup olmadığı bir şablon parametresi.

```cpp
// ortak.hpp: sifirdan, basit bir referans sayimli pointer (make_shared gibi tek ayirma)
#pragma once
#include <atomic>
#include <cstddef>
#include <new>
#include <utility>

template <class T, bool Atomik = true>
class Ortak {
    struct Blok {
        std::conditional_t<Atomik, std::atomic<long>, long> sayac{1};
        alignas(T) unsigned char yer[sizeof(T)];          // nesne kontrol blogunun icinde
        T *nesne() { return std::launder(reinterpret_cast<T *>(yer)); }
    };
    Blok *b_ = nullptr;
    explicit Ortak(Blok *b) : b_(b) {}
    void birak() {
        if (!b_) return;
        long kalan;
        if constexpr (Atomik) kalan = b_->sayac.fetch_sub(1, std::memory_order_acq_rel) - 1;   // Ders 10.12
        else kalan = --b_->sayac;
        if (kalan == 0) { b_->nesne()->~T(); delete b_; }   // son sahip: once nesne, sonra blok
        b_ = nullptr;
    }
public:
    Ortak() = default;
    template <class... A> static Ortak yap(A &&...a) {    // Ders 13.23'teki mukemmel iletim
        Blok *b = new Blok;
        try { ::new (b->yer) T(std::forward<A>(a)...); }  // yerinde kurma (placement new)
        catch (...) { delete b; throw; }
        return Ortak(b);
    }
    Ortak(const Ortak &o) noexcept : b_(o.b_) {
        if (!b_) return;
        if constexpr (Atomik) b_->sayac.fetch_add(1, std::memory_order_relaxed); else ++b_->sayac;
    }
    Ortak(Ortak &&o) noexcept : b_(std::exchange(o.b_, nullptr)) {}
    Ortak &operator=(Ortak o) noexcept { std::swap(b_, o.b_); return *this; }   // kopyala-ve-takas (Ders 13.6)
    ~Ortak() { birak(); }

    T *get() const { return b_ ? b_->nesne() : nullptr; }
    T &operator*() const { return *get(); }
    T *operator->() const { return get(); }
    long kac_sahip() const { return b_ ? (long)b_->sayac : 0; }
    explicit operator bool() const { return b_ != nullptr; }
};
```

Bu fazın neredeyse her dersi burada bir satırda:

- **Beşin kuralı** (Ders 13.7): yıkıcı, kopya kurucu, taşıma kurucusu, ve kopyala-ve-takas ile tek bir atama operatörü (değerle aldığı için hem kopya hem taşıma ataması). Kaynak yöneten bir sınıf: sıfırın kuralının **istisnası** olan, kuralı başkalarına mümkün kılan tür.
- **Placement new**: `::new (b->yer) T(...)`, bellek ayırmadan, **verilen adreste** kurucuyu çağırıyor. Ders 13.5'teki "`new` = ayır + kur"un ikinci yarısı tek başına. Tersi de elle: `nesne()->~T()` yıkıcıyı çağırıyor ama belleği bırakmıyor, bellek `delete b_` ile birlikte gidiyor. `alignas(T)` baytların `T` için doğru hizalanmasını sağlıyor (Ders 4.26), `std::launder` derleyiciye "bu baytlarda artık bir `T` yaşıyor" diyor.
- **İstisna güvenliği** (Ders 13.14): `T`'nin kurucusu fırlatırsa blok sızdırılmadan bırakılıyor ve istisna yeniden fırlatılıyor.
- **Bellek sırası** (Ders 10.13): artırma `relaxed` (yeni bir sahip zaten var olan bir sahipten türüyor, sıralama gerekmiyor), azaltma `acq_rel` (sayacı 0'a indiren iş parçacığı, diğer bütün iş parçacıklarının nesneye yaptığı yazmaları görmeli ki onu güvenle yıkabilsin).
- **`if constexpr`** (Ders 13.21): atomik olmayan sürüm, aynı şablondan derleme anında seçiliyor.

```cpp
#include <chrono>
#include <cstdio>
#include <memory>
#include <string>
#include <vector>
#include "ortak.hpp"

struct Iz { std::string ad; explicit Iz(const char *a) : ad(a) { std::printf("  + %s\n", a); } ~Iz() { std::printf("  - %s\n", ad.c_str()); } };

template <class P> static double kopya_ns(const P &kaynak) {
    double enk = 1e18;
    for (int k = 0; k < 5; k++) {
        std::vector<P> v; v.reserve(1000000);
        auto t0 = std::chrono::steady_clock::now();
        for (int i = 0; i < 1000000; i++) v.push_back(kaynak);      // her kopya bir sayac artirimi
        v.clear();                                                  // her yikim bir azaltma
        enk = std::min(enk, std::chrono::duration<double, std::nano>(std::chrono::steady_clock::now() - t0).count() / 1e6);
    }
    return enk;
}

int main() {
    {
        auto a = Ortak<Iz>::yap("paylasilan");
        Ortak<Iz> b = a;
        { Ortak<Iz> c = b; std::printf("  uc sahip: %ld\n", a.kac_sahip()); }
        a = Ortak<Iz>();                                           // a birakti
        std::printf("  a birakti, kalan: %ld, b->ad = %s\n", b.kac_sahip(), b->ad.c_str());
        std::printf("  son sahip kapsamdan cikiyor:\n");
    }
    std::printf("kopyala + yik, kopya basina:\n");
    std::printf("  std::shared_ptr        %.2f ns\n", kopya_ns(std::make_shared<int>(1)));
    std::printf("  Ortak<int> (atomik)    %.2f ns\n", kopya_ns(Ortak<int>::yap(1)));
    std::printf("  Ortak<int, false>      %.2f ns\n", kopya_ns(Ortak<int, false>::yap(1)));
    std::printf("  ham pointer            %.2f ns\n", kopya_ns((int *)nullptr));
}
```

```
$ clang++ -std=c++20 -Wall -O2 ortak_demo.cpp -o od && ./od
  + paylasilan
  uc sahip: 3
  a birakti, kalan: 1, b->ad = paylasilan
  son sahip kapsamdan cikiyor:
  - paylasilan
kopyala + yik, kopya basina:
  std::shared_ptr        8.50 ns
  Ortak<int> (atomik)    6.32 ns
  Ortak<int, false>      3.84 ns
  ham pointer            0.29 ns
$ clang++ -std=c++20 -O1 -g -fsanitize=address ortak_demo.cpp -o od_a && ASAN_OPTIONS=detect_leaks=1 ./od_a > /dev/null && echo "ASan: temiz"
ASan: temiz
```

Kopya başına maliyet (bir vektöre koy ve sonra yık: bir artırma, bir azaltma, ve vektörün kendi işi):

- **Ham pointer 0.3 ns**: yalnızca 8 baytı yazmak.
- **Atomik olmayan sayaç 3.8 ns**: sayacı okuyup yazmak, aynı önbellek satırına bir milyon kez.
- **Atomik sayaç 6.3 ns**: arm64'te `ldadd` / `ldaddal` (LSE atomikleri). Tek iş parçacığında bile, sıradan bir artırmadan pahalı.
- **`std::shared_ptr` 8.5 ns**: ek olarak bir zayıf sayaç, ve kontrol bloğunun sanal yıkıcısı ile silicisi.

Ham pointer'dan **30 kat** pahalı. Bu yüzden `shared_ptr`'ı **değerle geçirmek** (her çağrıda bir kopya) yaygın bir performans hatası: sahipliği almayan bir fonksiyon `const T &` ya da `T *` almalı, tıpkı `unique_ptr` için olduğu gibi. Ve çoğu zaman paylaşılan sahiplik gerçekten gerekmiyor: bir yapının tek bir sahibi olduğunu fark edip `unique_ptr`'a geçmek, hem hızlı hem de kimin neyi yönettiğini daha açık söyleyen bir tasarım.

---

## Alıştırmalar

**1** – `liste(1000000)` ile bir milyon düğümlük bir liste kur ve yıkılmasına izin ver. Ne oluyor? (Yığın taşması: her `~Dugum` bir sonrakinin yıkıcısını çağırıyor.) `Dugum`'a, düğümleri bir döngüyle tek tek ayıran bir yıkıcı yaz: `while (sonraki) sonraki = std::move(sonraki->sonraki);`. Neden çalışıyor?

**2** – `std::shared_ptr<int> a(new int(5)); std::shared_ptr<int> b(a.get());` ne olur? İki kontrol bloğu mu, bir mi? Program nerede çöker? `std::enable_shared_from_this` hangi durumda bu sorunu çözmek için var?

**3** – `Ortak`'a bir `weak_ptr` eşdeğeri ekle: blokta ikinci bir sayaç, ve nesne yıkılınca bloğun hemen değil, zayıf sayaç da 0'a inince bırakılması. `lock()`'u atomik olarak nasıl yazarsın? (İpucu: güçlü sayaç 0 değilse artıran bir karşılaştır-ve-değiştir döngüsü, Ders 10.12.)

**4** – Ders 13.10'daki `std::vector<std::unique_ptr<Shape>>` yerine `std::vector<std::shared_ptr<Shape>>` kullan. Ne değişir? Shape'in yıkıcısını sanal olmaktan çıkar (Ders 13.11) ve iki sürümü ASan ile çalıştır: hangisi sızdırıyor, hangisi sızdırmıyor, neden?

**5** – `kopya_ns`'i iki iş parçacığıyla çalıştır: ikisi de aynı `shared_ptr`'ın kopyalarını oluşturup yıksın (Ders 13.27). Kopya başına süre ne oluyor? `Ortak<int, false>` ile aynısını yapınca sonuç nedir?

<details>
<summary>Cevaplar</summary>

**1** – Bir milyon iç içe yıkıcı çağrısı, her biri bir yığın çerçevesi: varsayılan 8 MB'lık yığın taşar ve `SIGSEGV`. Döngülü yıkıcıda `sonraki = std::move(sonraki->sonraki)` atamasında eski `sonraki` (bir sonraki düğüm) yıkılıyor, ama onun `sonraki`'si önceden boşaltılmış (taşındı) olduğu için yıkıcısı özyinelemeye girmiyor. Her adımda tek bir düğüm, sabit yığın derinliği.

**2** – İki ayrı kontrol bloğu oluşur, ikisi de sayacı 1 olan. `b` yıkılınca int'i siler, `a` yıkılınca aynı int'i **tekrar** siler: çift `delete` (Ders 13.6). `enable_shared_from_this<T>`'den türeyen bir sınıf, kendi kontrol bloğuna giden bir `weak_ptr` taşıyor ve bir üye fonksiyonun içinden `shared_from_this()` ile **var olan** bloğu paylaşan bir `shared_ptr` alabiliyor. `shared_ptr<T>(this)` yazmak ise yukarıdaki hatanın aynısı.

**3** – Blok: `atomic<long> guclu{1}, zayif{1}` (bütün güçlüler birlikte bir zayıf sayılıyor). Güçlü 0'a inince nesneyi yık ve zayıfı azalt; zayıf 0'a inince bloğu sil. `lock()`: `long n = guclu.load(); while (n != 0 && !guclu.compare_exchange_weak(n, n + 1)) {}` ve `n == 0` ise boş döndür. Sayaç 0'ken artırmak (ölü bir nesneyi diriltmek) yasak, bu yüzden basit bir `fetch_add` yetmiyor.

**4** – Sahiplik paylaşılır hale geliyor (gereksiz yere) ve her kopya bir atomik işlem. Sanal olmayan yıkıcıyla: `unique_ptr<Shape>` sürümü Ders 13.11'deki hatayı yapar (`delete` statik tip üzerinden, türetilmişin yıkıcısı çağrılmaz). `shared_ptr` sürümü **doğru** çalışır: `make_shared<Circle>()` ile kurulan kontrol bloğu silicisini Circle tipiyle yakaladı, ve sonra `shared_ptr<Shape>`'e dönüştürülse de Circle'ın yıkıcısını çağırıyor. Bu bir koruma değil, bir yan etki: sınıflar yine sanal yıkıcı taşımalı.

**5** – Ölçüm senin. İki iş parçacığı aynı sayacın önbellek satırını sürekli birbirinden alıyor (Ders 11.17'deki "yanlış paylaşım"ın gerçek paylaşım hali): kopya başına süre birkaç kat artar. `Ortak<int, false>` ile sayaç **yanlış** çıkar: iki iş parçacığının `++`/`--`'leri birbirini ezer (Ders 10.10'daki yarış), nesne erken silinir ya da hiç silinmez. Atomiklik bir performans bedeli değil, doğruluk şartı.

</details>

---

## Kaynaklar

- Scott Meyers, *Effective Modern C++*, Bölüm 4 (Madde 18–22: `unique_ptr`, `shared_ptr`, `weak_ptr`, `make_unique`/`make_shared` ve pimpl).
- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 15.2.1 ("unique_ptr and shared_ptr").
- Herb Sutter, "GotW #91: Smart Pointer Parameters", 2013 (akıllı pointer'ları fonksiyonlara nasıl geçirmeli).
- Peter Dimov ve diğerleri, Boost.SmartPtr belgeleri (`shared_ptr`'ın tarihçesi ve kontrol bloğu tasarımı).
- libc++ kaynak kodu: `include/__memory/unique_ptr.h`, `include/__memory/shared_ptr.h` (`__shared_weak_count`, `__shared_ptr_emplace`).

**Sıradaki ders:** string ve string_view. `std::string`'in küçük string optimizasyonu, 24 baytın içine kaç karakter sığdığı, ve kendi basit `std::string`'imizi sıfırdan yazmak.
