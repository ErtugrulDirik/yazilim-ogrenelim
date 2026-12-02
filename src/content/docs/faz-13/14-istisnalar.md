---
title: "13.14 İstisnalar"
description: "Hatayı, onu ele alabilecek yere kadar dönüş değerleriyle taşımak yerine throw ile fırlatmak: std::runtime_error'dan türeyen bir AyristirmaHatasi, catch bloklarının sırası, iç içe çağrılarda yığın çözme sırasında her yıkıcının ters sırayla çalıştığı; üç güvenlik garantisi (temel, güçlü, fırlatmaz) ve N'inci kopyada fırlatan bir tiple vector'ün push_back'te güçlü, yerinde insert'te yalnızca temel garanti verdiği ([1 2 2 3 4]); noexcept sözünün çiğnenmesinde std::terminate; 'sıfır maliyet' modeli: x86-64'te landing pad ve __gcc_except_tab, mutlu yolda hiçbir denetim komutu olmaması; ölçüm: mutlu yolda istisna hata kodundan hızlı (4–7 ns, 14–25 ns), hata yolunda ~2.7 µs; -fno-exceptions ve ikili boyut."
---

C'de bir hata, çağrı zincirinin her basamağında elle taşınıyordu. Ders 12'deki ayrıştırıcıların hepsi şöyle kodlarla doluydu:

```c
int r = alt_islem(...);
if (r != 0) { temizle(...); return r; }
```

Her fonksiyon, çağırdığı her fonksiyonun sonucunu denetlemek, kendi kaynaklarını bırakmak ve hatayı bir üste iletmek zorunda. Bir `if`'i unutmak hatayı **sessizce yutmak** demek. Daha da kötüsü, bazı işlemlerin hata döndürecek bir yeri yok: kurucular (Ders 13.5), operatörler (`a + b` bir hata kodu döndüremez, Ders 13.8), yıkıcılar. C++'ın cevabı **istisnalar** (exceptions).

---

## 1. `throw`, `try`, `catch` ve yığın çözme

```cpp
// cozme.cpp: istisna firlatilinca yigin nasil cozuluyor
#include <cstdio>
#include <stdexcept>
#include <string>

struct Iz {
    const char *ad;
    explicit Iz(const char *a) : ad(a) { std::printf("  + %s\n", ad); }
    ~Iz() { std::printf("  - %s\n", ad); }
};

class AyristirmaHatasi : public std::runtime_error {
public:
    AyristirmaHatasi(const std::string &m, int s) : std::runtime_error(m), sutun(s) {}
    int sutun;
};

static int rakam(char c, int sutun) {
    Iz iz("rakam");
    if (c < '0' || c > '9') throw AyristirmaHatasi(std::string("rakam bekleniyordu: '") + c + "'", sutun);
    return c - '0';
}
static int sayi(const char *s) {
    Iz iz("sayi");
    int n = 0;
    for (int i = 0; s[i]; i++) n = n * 10 + rakam(s[i], i);
    return n;
}
int main() {
    for (const char *girdi : { "2024", "20x4" }) {
        std::printf("sayi(\"%s\"):\n", girdi);
        try {
            Iz iz("try blogu");
            int n = sayi(girdi);
            std::printf("  = %d\n", n);
        } catch (const AyristirmaHatasi &h) {             // en ozel tip once
            std::printf("  yakalandi: %s (sutun %d)\n", h.what(), h.sutun);
        } catch (const std::exception &h) {               // genel temel
            std::printf("  baska bir hata: %s\n", h.what());
        }
    }
}
```

```
$ clang++ -std=c++20 -Wall -O2 cozme.cpp -o cozme && ./cozme
sayi("2024"):
  + try blogu
  + sayi
  + rakam
  - rakam
  ... (4 rakam)
  - sayi
  = 2024
  - try blogu
sayi("20x4"):
  + try blogu
  + sayi
  + rakam
  - rakam
  + rakam
  - rakam
  + rakam
  - rakam
  - sayi
  - try blogu
  yakalandi: rakam bekleniyordu: 'x' (sutun 2)
```

`sayi`, `rakam`'ın dönüş değerini hiç denetlemiyor: `n * 10 + rakam(...)` yalnızca mutlu yolu yazıyor. `'x'` görülünce `rakam` bir `AyristirmaHatasi` nesnesi **fırlatıyor** (`throw`), ve şunlar oluyor:

1. `rakam`'ın geri kalanı çalışmıyor. `rakam`'ın yerel `iz`'i yıkılıyor (`- rakam`).
2. `sayi`'nin döngüsü ve `return`'ü çalışmıyor. `sayi`'nin `iz`'i yıkılıyor (`- sayi`).
3. `try` bloğunun geri kalanı (`= %d`) çalışmıyor. `try` bloğunun `iz`'i yıkılıyor (`- try blogu`).
4. Fırlatılan nesnenin tipine uyan ilk `catch` bloğu çalışıyor.

1–3. adımların adı **yığın çözme** (stack unwinding): istisna, fırlatıldığı yerden yakalandığı yere kadar her yığın çerçevesini kapatıyor ve her çerçevedeki her yerel nesnenin yıkıcısını, Ders 13.5'teki ters sırayla, çağırıyor. Ders 13.5'te "yıkıcıyı derleyici her çıkış yoluna koyar" dediğimiz yolların üçüncüsü bu. RAII'nin gerçek gücü burada ortaya çıkıyor: Ders 13.5'teki `Dosya`, bir istisna `satir_say`'i ortasından terk etse bile kapanıyor. C'deki `goto temizle` kalıbının istisnalara karşılığı yok.

Birkaç kural:

- **Fırlatılan şey bir nesne.** Herhangi bir tip olabilir (`throw 42;` bile), ama gelenek `std::exception`'dan türetmek. Standart kütüphane bir hiyerarşi sunuyor: `std::runtime_error`, `std::invalid_argument`, `std::out_of_range`, `std::bad_alloc` (bellek bitti, `new` fırlatır), Ders 13.13'teki `std::bad_cast`. `what()` sanal bir fonksiyon ve bir açıklama döndürüyor.
- **`catch` blokları sırayla deneniyor.** İlk uyan seçiliyor, ve kalıtım dikkate alınıyor: `catch (const std::exception &)` AyristirmaHatasi'ni da yakalardı. Bu yüzden özel tipler önce. Ders 13.13'teki `dynamic_cast`'e benzer bir eşleşme yapılıyor: arka planda aynı RTTI bilgisi kullanılıyor.
- **Referansla yakala.** `catch (std::exception h)` değerle yakalar ve Ders 13.9'daki gibi **dilimler**: AyristirmaHatasi'nin `sutun`'u kaybolur. `catch (const T &)` her zaman doğrusu.
- **`throw;`** (argümansız), bir `catch` bloğunun içinde yakalanan istisnayı olduğu gibi yeniden fırlatıyor: "kısmen ele aldım, gerisi yukarının işi".
- **`catch (...)`** her şeyi yakalıyor. Genelde yalnızca en dış katmanda ya da temizlik yapıp `throw;` ile yeniden fırlatmak için.

Hiçbir `catch` uymazsa istisna `main`'den de çıkıyor ve program `std::terminate` ile sonlanıyor.

---

## 2. İstisna güvenliği garantileri

Yığın çözme yerel nesneleri temizliyor, ama yarıda kalan bir işlemin değiştirdiği **kalıcı** durum ne olacak? Bir fonksiyonun bir istisnaya karşı ne söz verdiği, Dave Abrahams'ın tanımladığı üç düzeyle anlatılıyor:

| garanti | söz |
| --- | --- |
| **temel** (basic) | hiçbir şey sızmaz, bütün nesneler geçerli bir durumda kalır (değişmezler sağlam), ama hangi durumda olduğu belli değil |
| **güçlü** (strong) | işlem ya tamamen başarılı olur ya da hiç olmamış gibi: durum, çağrıdan önceki haliyle aynı ("commit or rollback") |
| **fırlatmaz** (nothrow) | işlem hiç istisna fırlatmaz (`noexcept`) |

Bunları `std::vector` üzerinde görelim. Kopya kurucusu ve kopya ataması, sayaç bitince fırlatan bir tip:

```cpp
// guvenlik.cpp: N'inci kopyada istisna firlatan bir tip ile vector'un guclu garantisi
#include <cstdio>
#include <stdexcept>
#include <vector>

struct Kirilgan {
    static inline int kalan = 1000;                       // kac kopyadan sonra firlatsin
    int v;
    explicit Kirilgan(int x) : v(x) {}
    Kirilgan(const Kirilgan &o) : v(o.v) { if (--kalan < 0) throw std::runtime_error("kopya basarisiz"); }
    Kirilgan &operator=(const Kirilgan &o) { if (--kalan < 0) throw std::runtime_error("atama basarisiz"); v = o.v; return *this; }
};

static void goster(const char *ne, const std::vector<Kirilgan> &v) {
    std::printf("%-28s boyut=%zu kapasite=%zu [", ne, v.size(), v.capacity());
    for (auto &k : v) std::printf(" %d", k.v);
    std::printf(" ]\n");
}

int main() {
    std::vector<Kirilgan> v;
    for (int i = 1; i <= 4; i++) v.push_back(Kirilgan(i));    // kapasite 4'e cikar
    goster("baslangic", v);
    Kirilgan::kalan = 2;                                     // buyurken 3. kopyada firlat
    try {
        v.push_back(Kirilgan(5));                            // yeniden yerlestirme gerekiyor
    } catch (const std::exception &h) {
        std::printf("push_back: %s\n", h.what());
    }
    goster("istisnadan sonra", v);

    Kirilgan::kalan = 1000;
    v.reserve(8);                                            // yer var: yerinde kaydirma yapilacak
    goster("reserve(8)", v);
    Kirilgan::kalan = 3;
    try {
        v.insert(v.begin(), Kirilgan(0));                    // basa ekleme: yalnizca temel garanti
    } catch (const std::exception &h) {
        std::printf("insert: %s\n", h.what());
    }
    goster("insert istisnasindan sonra", v);
}
```

```
$ clang++ -std=c++20 -Wall -O2 -g -fsanitize=address guvenlik.cpp -o gv && ./gv
baslangic                    boyut=4 kapasite=4 [ 1 2 3 4 ]
push_back: kopya basarisiz
istisnadan sonra             boyut=4 kapasite=4 [ 1 2 3 4 ]
reserve(8)                   boyut=4 kapasite=8 [ 1 2 3 4 ]
insert: atama basarisiz
insert istisnasindan sonra   boyut=5 kapasite=8 [ 1 2 2 3 4 ]
```

- **`push_back` güçlü garanti veriyor.** Vektör dolu, yeni bir tampon ayırıp eski 4 elemanı oraya kopyalaması gerekiyor. 3. kopyada istisna fırladı. Vektör, yeni tampondaki 2 kopyayı yıkıp tamponu bıraktı ve istisnayı yeniden fırlattı. Sonuç: boyut, kapasite ve içerik çağrıdan **öncekiyle aynı**. Ders 13.7'de `noexcept` olmayan taşıma kurucusunu kullanmamasının sebebi buydu: taşımak, eski elemanları değiştirir ve geri dönüşü imkânsız kılar.
- **Yerinde `insert` yalnızca temel garanti veriyor.** Kapasite yeterliyken başa eklemek, elemanları **yerinde** birer sağa kaydırmak demek: önce son eleman yeni bir yere kopyalanıyor (boyut 5), sonra her eleman bir sağdakine atanıyor, sonra yeni değer başa yazılıyor. Üçüncü işlemde (`2`'yi `3`'ün yerine atarken) istisna fırladı. Vektör geçerli: 5 eleman, hiçbir sızıntı (ASan sessiz), her eleman sağlam bir `Kirilgan`. Ama içerik `[1 2 2 3 4]`: ne eski hali ne de istenen `[0 1 2 3 4]`. Geri almak, atamaları tersine yapmayı gerektirirdi ve onlar da fırlatabilir.

Garantiler bir **sözleşme**: bir fonksiyonun belgesinde hangisini verdiği yazmalı. Standart kütüphane bunu her fonksiyon için tek tek belirtiyor. Kendi kodunda kural:

- **Yıkıcılar, takas (`swap`), taşıma işlemleri ve serbest bırakma fırlatmamalı.** Diğer bütün garantiler bunların üzerine kuruluyor. C++11'den beri yıkıcılar varsayılan olarak `noexcept`.
- **Güçlü garanti için kalıp: önce kopyada çalış, sonra fırlatmayan bir işlemle yerleştir.** Ders 13.6'daki kopyala-ve-takas atama tam olarak bu: kopya kurucu fırlatabilir (ama henüz `*this`'e dokunulmadı), takas fırlatamaz. Ders 13.1'deki `buyut`'un "önce yeni tamponu al, sonra eskisini bırak" kuralı da.
- **Güçlü garanti pahalı olabilir.** Yerinde `insert` için güçlü garanti, bütün vektörü kopyalamak demek olurdu. Kütüphane, hızlı ama zayıf olanı seçmiş.

### `noexcept` sözü

`noexcept` bir fonksiyon "istisna fırlatmam" diyor ve derleyici buna güveniyor: çağıranlarda istisna temizliği kodu üretmiyor, `vector` taşıma kurucusunu seçiyor. Söz çiğnenirse?

```cpp
#include <cstdio>
#include <stdexcept>
void ic() { throw std::runtime_error("beklenmedik"); }
void dis() noexcept { ic(); }               // soz: istisna cikmayacak
int main() {
    try { dis(); } catch (...) { std::puts("yakalandi"); }
}
```

```
$ clang++ -std=c++20 -O2 nx.cpp -o nx && ./nx; echo "exit=$?"
libc++abi: terminating due to uncaught exception of type std::runtime_error: beklenmedik
exit=134
```

`main`'deki `catch (...)` hiçbir şey yakalayamadı: istisna `dis`'in sınırına ulaştığı anda `std::terminate` çağrıldı ve program `abort` ile (sinyal 6, çıkış 134) öldü. `noexcept`, istisnanın dışarı **çıkmayacağının** garantisi, içeride hiç oluşmayacağının değil. Yıkıcılar varsayılan olarak `noexcept` olduğu için, bir yıkıcıdan istisna fırlatmak da aynı sonucu doğuruyor.

---

## 3. Maliyet: "sıfır maliyetli" istisnalar

İstisnaların nasıl çalıştığına bakmadan maliyetini anlamak zor. Ders 13.5'teki yıkıcı örneğini, bu sefer istisnalar **açık** derleyelim:

```cpp
struct K { K(); ~K(); };
void belki_firlatir();
void f() {
    K k;
    belki_firlatir();
}
```

```
$ clang++ -std=c++20 -O2 --target=x86_64-linux-gnu -S inis.cpp -o -
_Z1fv:
.Lfunc_begin0:
	pushq	%rbx
	subq	$16, %rsp
	leaq	15(%rsp), %rdi
	callq	_ZN1KC1Ev@PLT               # K::K()
.Ltmp0:
	callq	_Z14belki_firlatirv@PLT
.Ltmp1:
	leaq	15(%rsp), %rdi
	callq	_ZN1KD1Ev@PLT               # mutlu yol: K::~K()
	addq	$16, %rsp
	popq	%rbx
	retq
.LBB0_2:                                # INIS PEDI (landing pad)
.Ltmp2:
	movq	%rax, %rbx                  # istisna nesnesini sakla
	leaq	15(%rsp), %rdi
	callq	_ZN1KD1Ev@PLT               # istisna yolu: K::~K()
	movq	%rbx, %rdi
	callq	_Unwind_Resume@PLT          # cozmeye devam et
.Lfunc_end0:
GCC_except_table0:
	...
	.uleb128 .Ltmp0-.Lfunc_begin0           # >> Call Site 2 <<
	.uleb128 .Ltmp1-.Ltmp0                  #   Call between .Ltmp0 and .Ltmp1
	.uleb128 .Ltmp2-.Lfunc_begin0           #     jumps to .Ltmp2
	.byte	0                               #   On action: cleanup
```

Üç parça:

1. **Mutlu yol**: `belki_firlatir()`'dan sonra **hiçbir denetim yok**. Bir `if`, bir bayrak, bir karşılaştırma yok. Ders 13.5'teki `-fno-exceptions` koduyla aynı komutlar.
2. **İniş pedi** (landing pad), `retq`'den sonra, normal akışın hiç ulaşmadığı bir yerde: yalnızca istisna yolunda çalışacak temizlik kodu. Yıkıcıyı çağırıyor ve `_Unwind_Resume` ile çözmeye bir üst çerçevede devam ediyor.
3. **İstisna tablosu** (`GCC_except_table0`, macOS'ta `__gcc_except_tab` bölümü), ayrı bir veri bölümünde: "`.Ltmp0` ile `.Ltmp1` arasındaki çağrıdan istisna gelirse `.Ltmp2`'ye in". Tabloyu ayrıca, her fonksiyonun yığın çerçevesinin nasıl geri alınacağını anlatan **çözme bilgisi** (`.eh_frame` ya da macOS'ta `__unwind_info`) tamamlıyor. Ders 10.19'daki hata ayıklayıcının yığın izini kurmak için okuduğu bilgiyle aynı tür bilgi.

`throw` çalıştığında `__cxa_throw` istisna nesnesini heap'e koyuyor ve **çözücüyü** (unwinder) çağırıyor. Çözücü iki geçiş yapıyor: önce dönüş adreslerini takip edip her çerçevenin tablosunda uyan bir `catch` arıyor (bulamazsa `terminate`), sonra aynı yolu tekrar yürüyüp her çerçevenin iniş pedini çalıştırıyor. Her adımda tablolarda ikili arama, RTTI karşılaştırması ve çerçeve çözme bilgisinin yorumlanması var.

Bu tasarımın adı **"sıfır maliyetli istisnalar"** (zero-cost exceptions), ve adı yalnızca **mutlu yol** için doğru. Ölçelim: 10 derinlikli bir çağrı zinciri, en dipte bir hata olasılığı. Bir sürüm her basamakta hata kodu denetliyor, diğeri istisna fırlatıyor:

```cpp
// maliyet.cpp: hata kodu ile istisna -- mutlu yol ve hata yolu
#include <algorithm>
#include <chrono>
#include <cstdio>
#include <stdexcept>

#define ENGEL() asm volatile("" ::: "memory")       // derleyici ozyinelemeyi katlamasin

__attribute__((noinline)) static int kod_derin(int d, int x, int *sonuc) {   // her seviyede kontrol
    ENGEL();
    if (d == 0) { if (x < 0) return -1; *sonuc = x; return 0; }
    int r = kod_derin(d - 1, x, sonuc);
    if (r) return r;
    *sonuc += 1;
    return 0;
}
__attribute__((noinline)) static int ist_derin(int d, int x) {               // kontrol yok
    ENGEL();
    if (d == 0) { if (x < 0) throw std::invalid_argument("negatif"); return x; }
    return ist_derin(d - 1, x) + 1;
}

template <class F> static double ns(int n, F f) {
    double enk = 1e18;
    for (int k = 0; k < 5; k++) {
        auto t0 = std::chrono::steady_clock::now();
        for (int i = 0; i < n; i++) f(i);
        enk = std::min(enk, std::chrono::duration<double, std::nano>(std::chrono::steady_clock::now() - t0).count() / n);
    }
    return enk;
}

int main() {
    const int N = 200000, D = 10;
    volatile long t = 0;
    double a = ns(N, [&](int i) { int s; if (kod_derin(D, i, &s) == 0) t += s; });
    double b = ns(N, [&](int i) { t += ist_derin(D, i); });
    double c = ns(N, [&](int i) { int s; if (kod_derin(D, -i - 1, &s) != 0) t += 1; });
    double d = ns(N, [&](int i) { try { t += ist_derin(D, -i - 1); } catch (const std::invalid_argument &) { t += 1; } });
    std::printf("derinlik %d, %d cagri, en iyi 5 olcum\n", D, N);
    std::printf("mutlu yol:  hata kodu %7.1f ns   istisna %7.1f ns\n", a, b);
    std::printf("hata yolu:  hata kodu %7.1f ns   istisna %7.1f ns\n", c, d);
}
```

```
$ clang++ -std=c++20 -O2 maliyet.cpp -o mal && ./mal && ./mal | tail -2
derinlik 10, 200000 cagri, en iyi 5 olcum
mutlu yol:  hata kodu    24.7 ns   istisna     6.8 ns
hata yolu:  hata kodu    14.4 ns   istisna  2669.7 ns
mutlu yol:  hata kodu    13.8 ns   istisna     4.4 ns
hata yolu:  hata kodu    10.9 ns   istisna  2672.8 ns
```

(Apple M2, libc++abi ve macOS'un çözücüsü; iki ardışık çalıştırma.) Mutlu yol sayıları çalıştırmadan çalıştırmaya oynuyor, ama yönü sabit:

- **Mutlu yolda istisna sürümü daha hızlı.** Hata kodu sürümü her basamakta bir karşılaştırma, bir dal ve sonucu bellek üzerinden taşıma yapıyor. İstisna sürümü yalnızca toplama. "İstisnalar yavaştır" önyargısının tersine, hata **olmadığında** istisnalar genelde hata kodlarından ucuz.
- **Hata yolunda istisna ~2.7 µs**: hata kodunun ~200 katı. 10 çerçevenin tablolarını aramak, çözme bilgisini yorumlamak ve istisna nesnesini ayırmak. Linux'ta libgcc'nin çözücüsüyle sayılar farklı ama aynı büyüklük mertebesinde.

Buradan çıkan kural: istisnalar **istisnai** durumlar için. Bir dosyanın açılamaması, bir girdinin bozuk olması, belleğin bitmesi: nadiren olan ve olduğunda büyük olasılıkla birkaç katman yukarıda ele alınacak hatalar. Bir sözlükte anahtarın bulunamaması gibi **beklenen** sonuçlar için istisna kullanmak (Python'un `KeyError` alışkanlığı) C++'ta pahalı. Onlar için `std::optional` (Ders 13.26) ya da C++23'ün `std::expected`'ı var.

### `-fno-exceptions`

Tabloların bir de **boyut** maliyeti var:

```cpp
#include <string>
#include <vector>
#include <cstdio>
int main(int argc, char **argv) {
    std::vector<std::string> v;
    for (int i = 0; i < argc; i++) v.emplace_back(argv[i]);
    std::printf("%zu\n", v.size());
}
```

```
$ clang++ -std=c++20 -O2 boyut.cpp -o b1 && size -m b1
	Section __text: 1280
	Section __gcc_except_tab: 80
	Section __unwind_info: 160
$ clang++ -std=c++20 -O2 -fno-exceptions boyut.cpp -o b2 && size -m b2
	Section __text: 860
```

Bu küçük programda kod %33 küçüldü (iniş pedleri gitti) ve tablolar tamamen kayboldu. Gömülü sistemler, oyun motorları, Google'ın C++ kodu ve LLVM/Clang `-fno-exceptions` ile derleniyor. Bunun bedeli: `throw` yazılamıyor, `new` bellek bitince fırlatmak yerine programı sonlandırıyor, ve hataları taşımak için yine dönüş değerlerine (LLVM'de `llvm::Error` ve `llvm::Expected<T>`) dönmek gerekiyor. C++ topluluğunun istisnalar konusundaki bölünmüşlüğü bu yüzden hiç kapanmadı.

---

## Alıştırmalar

**1** – Ders 13.8'deki `BigInt(const std::string &)` kurucusu hatalı girdide fırlatıyordu. `"12a3"` ile kurmaya çalışan bir `try`/`catch` yaz ve `what()`'ı yazdır. Kurucu fırlatınca kısmen doldurulmuş `d_` vektörüne ne oluyor? (Ders 13.5'teki "kurucusu tamamlanmamış nesne" kuralını hatırla.)

**2** – `cozme.cpp`'deki `catch` bloklarının sırasını değiştir. Derleyici uyarıyor mu? Hangi blok çalışıyor?

**3** – Bir `catch (std::exception h)` (değerle) ile `AyristirmaHatasi`'ni yakala ve `h.what()`'ı yazdır. `sutun`'a erişebiliyor musun? `throw;` ile yeniden fırlatıp dışarıda `AyristirmaHatasi &` olarak yakalamaya çalış: hangi tip fırlatılıyor, `throw h;` ile fark ne?

**4** – Ders 13.6'daki saf kopya atamayı (önce `delete[]`, sonra `new`) hangi garantiyi veriyor? `new` fırlatırsa nesne hangi durumda kalır? Kopyala-ve-takas sürümü hangisini veriyor?

**5** – `maliyet.cpp`'deki hata yolunda derinliği 1, 10 ve 100 yap. İstisnanın maliyeti derinlikle nasıl büyüyor? Hata kodununki?

<details>
<summary>Cevaplar</summary>

**1** – `catch (const std::invalid_argument &h)` → "rakam degil: 12a3". Kurucu fırlatınca, o ana kadar **tamamen kurulmuş** üyeler (`negatif_` ve `d_`) ters sırayla yıkılıyor: vektörün yıkıcısı tamponunu bırakıyor. `BigInt`'in kendi yıkıcısı ise çağrılmıyor, çünkü nesne hiç var olmadı. Hiçbir şey sızmıyor; RAII üyeler, kurucunun yarıda kalmasını da kapsıyor.

**2** – `std::exception` önce gelirse AyristirmaHatasi'ni de o yakalıyor ve ikinci blok hiç çalışmıyor. Clang, varsayılan olarak açık olan `-Wexceptions` ile "exception of type 'const AyristirmaHatasi &' will be caught by earlier handler" uyarısı veriyor.

**3** – Değerle yakalamak dilimliyor: `h` artık bir `std::exception`, `sutun` yok. `h.what()` dilimlemeden sonra `std::exception::what()`'ı çağırıyor ve libc++'ta `std::exception` döndürüyor: runtime_error'ın mesajı kayboldu. `throw;` ise yakalanan **asıl** nesneyi (AyristirmaHatasi) yeniden fırlatıyor ve dışarıdaki `catch (AyristirmaHatasi &)` onu yakalıyor. `throw h;` dilimlenmiş kopyayı fırlatır: dışarıda yalnızca `std::exception` olarak yakalanabilir.

**4** – Saf sürüm hiçbir garanti vermiyor: `delete[] v` sonrasında `new` fırlatırsa `v` serbest bırakılmış belleği gösteriyor ve yıkıcı onu ikinci kez silecek. Değişmez bozuk, temel garanti bile yok. Ders 13.6'daki "önce yeni tampon" sürümü ve kopyala-ve-takas güçlü garanti veriyor.

**5** – Ölçüm senin. İstisnanın maliyeti yaklaşık olarak derinlikle doğrusal büyüyor (her çerçeve için bir tablo araması ve çözme adımı), artı sabit bir başlangıç maliyeti (nesneyi ayırmak, çözücüyü başlatmak). Hata kodunun maliyeti de derinlikle doğrusal ama katsayısı bir karşılaştırma ve bir dal.

</details>

---

## Kaynaklar

- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 4 ("Error Handling").
- David Abrahams, "Exception-Safety in Generic Components", *Generic Programming*, LNCS 1766, 2000 (üç garantinin kaynağı).
- Herb Sutter, *Exceptional C++*, Madde 8–19 (istisna güvenliği üzerine klasik bölüm).
- "Itanium C++ ABI: Exception Handling" (itanium-cxx-abi.github.io/cxx-abi/abi-eh.html): iki geçişli çözme, `__cxa_throw`, kişilik fonksiyonu.
- Herb Sutter, "Zero-overhead deterministic exceptions: Throwing values", WG21 P0709, 2019 (istisnaların maliyeti ve bölünmüş topluluk üzerine).
- Google C++ Style Guide, "Exceptions" bölümü; LLVM Programmer's Manual, "Recoverable Errors" (`llvm::Error`, `llvm::Expected`).

**Sıradaki ders:** SOLID ilkeleri. Nesne yönelimli tasarımın beş ilkesi, her biri için küçük bir kodu adım adım düzelterek.
