---
title: "13.21 Concepts ve constexpr"
description: "Şablonların iki C++20 genişlemesi. Concepts: bir şablonun gereksinimlerini imzaya yazmak; std::sort'a list verince 114 satır ve 4 hata, ranges::sort'a verince 22 satır ve 'does not satisfy random_access_range'; kendi Halka ve Boyutlu kavramlarımız, Halka olan her tip için hızlı üs alma ve 2x2 matrisle fib(90); kısaltılmış auto parametre. constexpr ve consteval: 10000'e kadar asalları ve CRC-32 tablosunu derleme anında hesaplamak, static_assert ile crc32(\"123456789\") == CBF43926 doğrulaması, asal tablosunun tamamen sabitlere katlanıp yalnızca 1024 baytlık CRC tablosunun __const bölümünde kalması; string'lerle switch; derleme anı yorumlayıcısının taşmayı ve bilinmeyen değeri hata olarak yakalaması."
---

Ders 13.19 ve 13.20 iki sorunu açık bıraktı. Birincisi şablon hata mesajları: şablonun neye ihtiyaç duyduğu hiçbir yerde yazılı değil, ve gereksinim karşılanmadığında hata şablonun derinliklerinden geliyor. İkincisi SFINAE'nin okunmazlığı: `std::enable_if_t<std::is_integral_v<T>, int> = 0` bir niyet bildirmenin en dolambaçlı yolu. C++20'nin **concepts**'i ikisini birden çözüyor. Dersin ikinci yarısı şablonların diğer derleme anı yüzüne bakıyor: sıradan C++ fonksiyonlarını **derleyicinin içinde** çalıştırmak (`constexpr`).

---

## 1. Hata mesajı farkı

Bir `std::list`'i sıralamaya çalışalım. `std::sort` rastgele erişimli yineleyici istiyor (`it + n`, `it2 - it1`), `list`'in yineleyicisi ise yalnızca ileri ve geri gidebiliyor (Ders 13.23):

```cpp
#include <algorithm>
#include <list>
void f(std::list<int> &l) { std::sort(l.begin(), l.end()); }
```

```
$ clang++ -std=c++20 -c hata_eski.cpp 2>&1 | wc -l
     114
$ clang++ -std=c++20 -c hata_eski.cpp 2>&1 | grep error:
.../include/c++/v1/__algorithm/make_heap.h:37:31: error: invalid operands to binary expression ('std::__list_iterator<int, void *>' and 'std::__list_iterator<int, void *>')
.../include/c++/v1/__algorithm/partial_sort.h:43:85: error: invalid operands to binary expression (...)
.../include/c++/v1/__algorithm/sort_heap.h:39:37: error: invalid operands to binary expression (...)
.../include/c++/v1/__algorithm/sort.h:869:86: error: invalid operands to binary expression (...)
```

114 satır, 4 hata, ve dördü de **kütüphanenin içinden**: `make_heap.h`, `partial_sort.h`, `sort.h`. Hiçbiri bizim dosyamızda değil. "İki yineleyici arasında `-` yok" demek istiyor, ama bunu `std::sort`'un içindeki introsort'un yığın sıralama yolunun derinliklerinde fark ediyor. Aynı işin C++20 sürümü:

```cpp
#include <algorithm>
#include <list>
void f(std::list<int> &l) { std::ranges::sort(l); }
```

```
$ clang++ -std=c++20 -c hata_yeni.cpp 2>&1 | wc -l
      22
$ clang++ -std=c++20 -c hata_yeni.cpp
hata_yeni.cpp:3:29: error: no matching function for call to object of type 'const __sort'
.../ranges_sort.h:64:3: note: candidate template ignored: constraints not satisfied [with _Range = std::list<int> &, _Comp = ranges::less, _Proj = identity]
.../ranges_sort.h:61:13: note: because 'std::list<int> &' does not satisfy 'random_access_range'
.../__ranges/concepts.h:116:59: note: because 'iterator_t<std::list<int, std::allocator<int>> &>' (aka '__list_iterator<int, void *>') does not satisfy 'random_access_iterator'
.../__iterator/concepts.h:218:36: note: because 'derived_from<_ITER_CONCEPT<std::__list_iterator<int, void *> >, random_access_iterator_tag>' evaluated to false
```

Tek bir hata, **bizim** satırımızda, ve bir neden zinciri: "list bir `random_access_range` değil, çünkü yineleyicisi bir `random_access_iterator` değil". Fark, `ranges::sort`'un imzasında gereksinimin **yazılı** olması: şablon gövdesine hiç girilmeden, çağrı yerinde denetleniyor.

---

## 2. Concept yazmak

Bir **concept**, tipler üzerinde derleme anında değerlendirilen, adı olan bir koşul (Ders 13.20'deki tip özelliklerinin bir genellemesi). En güçlü yazım biçimi `requires` ifadesi: "bu tipteki değerlerle şu ifadeler geçerli olmalı".

```cpp
// kavram.cpp: kendi concept'lerimiz
#include <concepts>
#include <cstdio>
#include <string>
#include <vector>

template <class T>
concept Halka = requires(T a, T b) {                 // "toplama, cikarma, carpma ve 0/1 var"
    { a + b } -> std::convertible_to<T>;
    { a - b } -> std::convertible_to<T>;
    { a * b } -> std::convertible_to<T>;
    T(0); T(1);
};

template <class K>
concept Boyutlu = requires(const K &k) { { k.size() } -> std::convertible_to<size_t>; };

// us alma: ikiye bolerek (Ders 6.18), her Halka icin
template <Halka T>
T us(T taban, unsigned n) {
    T sonuc(1);
    while (n) { if (n & 1) sonuc = sonuc * taban; taban = taban * taban; n >>= 1; }
    return sonuc;
}

// 2x2 matris: Halka'yi saglayan bir kullanici tipi
struct Mat2 {
    long a, b, c, d;
    Mat2(long x = 0) : a(x), b(0), c(0), d(x) {}           // T(0), T(1): skalar * birim
    Mat2(long p, long q, long r, long s) : a(p), b(q), c(r), d(s) {}
    friend Mat2 operator+(Mat2 x, Mat2 y) { return {x.a + y.a, x.b + y.b, x.c + y.c, x.d + y.d}; }
    friend Mat2 operator-(Mat2 x, Mat2 y) { return {x.a - y.a, x.b - y.b, x.c - y.c, x.d - y.d}; }
    friend Mat2 operator*(Mat2 x, Mat2 y) { return {x.a * y.a + x.b * y.c, x.a * y.b + x.b * y.d, x.c * y.a + x.d * y.c, x.c * y.b + x.d * y.d}; }
};

// kisaltilmis bicim: auto parametre + concept
void boyut_yaz(const Boyutlu auto &k) { std::printf("boyut %zu\n", (size_t)k.size()); }

int main() {
    std::printf("us(3, 13) = %d, us(1.5, 4) = %g\n", us(3, 13), us(1.5, 4));
    Mat2 f = us(Mat2(1, 1, 1, 0), 90);                      // [[F91 F90] [F90 F89]]
    std::printf("fib(90) = %ld\n", f.b);
    static_assert(Halka<int> && Halka<double> && Halka<Mat2>);
    static_assert(!Halka<std::string>);                      // + var, - ve * yok
    boyut_yaz(std::vector<int>(4)); boyut_yaz(std::string("merhaba"));
}
```

```
$ clang++ -std=c++20 -Wall -O2 kavram.cpp -o kv && ./kv
us(3, 13) = 1594323, us(1.5, 4) = 5.0625
fib(90) = 2880067194370816120
boyut 4
boyut 7
$ python3 -c "a,b=0,1
for i in range(90): a,b=b,a+b
print('python fib(90) =',a)"
python fib(90) = 2880067194370816120
```

- **`template <Halka T>`**: `class T` yerine bir concept adı. "T herhangi bir tip değil, bir Halka olmalı". Matematikteki **halka** (Ders 6'daki soyut cebir): toplama, çıkarma, çarpma ve 0 ile 1. Ders 6.18'deki hızlı üs alma algoritması yalnızca bunlara ihtiyaç duyuyor, dolayısıyla tamsayılar, `double`'lar, Faz 12'deki büyük sayılar, kesirler, polinomlar ve **matrisler** için aynı kod çalışıyor.
- **Matrisle Fibonacci.** $\begin{pmatrix}1 & 1\\1 & 0\end{pmatrix}^n = \begin{pmatrix}F_{n+1} & F_n\\F_n & F_{n-1}\end{pmatrix}$. `us`, `Mat2`'yi hiç bilmeden onun 90. kuvvetini 7 kare alma ve birkaç çarpma ile hesapladı, ve Python'la aynı sonucu verdi. Algoritmayı bir kez, **soyut cebir** düzeyinde yazmak: Faz 19'daki matematik tabanlı kod üreticilerinin temel fikri.
- **`static_assert(!Halka<std::string>)`**: concept'ler sıradan `bool` değerler gibi de kullanılabiliyor. `std::string`'in `+`'sı var ama `-`'si yok.
- **Kısaltılmış biçim.** `const Boyutlu auto &k`, `template <Boyutlu K> void boyut_yaz(const K &k)`'nın kısaltması. Parametresi `auto` olan her fonksiyon (C++20) örtük olarak bir şablon.

Gereksinim karşılanmayınca:

```
$ clang++ -std=c++20 -c kv_hata.cpp       # us(std::string("ab"), 3); boyut_yaz(42);
kv_hata.cpp:2:11: error: no matching function for call to 'us'
./kavram.cpp:19:11: note: because 'std::string' does not satisfy 'Halka'
./kavram.cpp:10:9: note: because 'a - b' would be invalid: invalid operands to binary expression ('std::string' and 'std::string')
kv_hata.cpp:2:37: error: no matching function for call to 'boyut_yaz'
./kavram.cpp:37:22: note: because 'int' does not satisfy 'Boyutlu'
./kavram.cpp:16:45: note: because 'k.size()' would be invalid: member reference base type 'const int' is not a structure or union
```

Mesaj, concept'in **hangi satırının** tutmadığını gösteriyor: string'in `-`'si yok.

### Concepts nasıl çalışıyor

Bir concept, Ders 13.20'deki SFINAE'nin dil tarafından tanınan hali: kısıtı karşılamayan aday, aşırı yükleme kümesinden eleniyor. Ek olarak:

- **Kısıtlar sıralanabiliyor.** `template <std::integral T> f(T)` ve `template <std::signed_integral T> f(T)` birlikte olabiliyor: `signed_integral`, `integral`'i **içeriyor** (tanımında `integral<T> && ...` var), dolayısıyla daha özel ve `int` için o seçiliyor. SFINAE'de bu belirsizlik hatası olurdu.
- **Sözdizimsel, anlamsal değil.** `Halka` yalnızca operatörlerin **var** olduğunu denetliyor, toplama değişmeli mi, çarpma toplama üzerine dağılıyor mu, bunları değil. `Mat2`'nin çarpması değişmeli değil ve yine de bir halka (değişmeli olmayan halka), ama `Halka`, `-`'yi toplama olarak tanımlayan saçma bir tipi de kabul eder. Concept'ler, gerçek gereksinimin (aksiyomların) yalnızca **görünen** kısmını yakalıyor.

Ders 13.20'deki `ebob`'un concept'li hali tek satır: `template <std::integral T> T ebob(T a, T b)`. Standart `<concepts>` başlığı `integral`, `floating_point`, `same_as`, `derived_from`, `convertible_to`, `equality_comparable`, `totally_ordered`, `invocable` gibi temel kavramları sunuyor; `<iterator>` ve `<ranges>` de yineleyici ve aralık kavramlarını.

---

## 3. `constexpr`: derleyicinin içinde çalışan kod

Ders 13.20'deki şablon "programları" tipler üzerinde çalışıyordu ve yazması zordu. C++11'den beri, gittikçe genişleyen bir **sıradan C++** altkümesi derleme anında çalıştırılabiliyor: döngüler, değişkenler, diziler, `std::array`, C++20'den beri `std::vector` ve `std::string` bile (derleme anında ayrılan bellek derleme anında bırakıldığı sürece).

```cpp
// derleme_ani.cpp: constexpr ve consteval ile derleme aninda hesaplama
#include <array>
#include <cstdint>
#include <cstdio>
#include <string_view>

// 1. Eratosthenes kalburu: derleme aninda, sonuc programin icine gomulu bir dizi
template <size_t N>
constexpr auto asallar() {
    std::array<bool, N> bilesik{};
    size_t say = 0;
    for (size_t i = 2; i < N; i++) {
        if (bilesik[i]) continue;
        say++;
        for (size_t j = i * i; j < N; j += i) bilesik[j] = true;
    }
    return say;
}
template <size_t N, size_t K>
constexpr std::array<uint32_t, K> asal_tablosu() {
    std::array<bool, N> bilesik{};
    std::array<uint32_t, K> t{};
    size_t k = 0;
    for (size_t i = 2; i < N && k < K; i++) {
        if (bilesik[i]) continue;
        t[k++] = (uint32_t)i;
        for (size_t j = i * i; j < N; j += i) bilesik[j] = true;
    }
    return t;
}
constexpr size_t ASAL_SAYISI = asallar<10000>();
constexpr auto ASALLAR = asal_tablosu<10000, ASAL_SAYISI>();
static_assert(ASAL_SAYISI == 1229 && ASALLAR[0] == 2 && ASALLAR[ASAL_SAYISI - 1] == 9973);

// 2. CRC-32 tablosu (Ders 5.19'daki), derleme aninda
constexpr std::array<uint32_t, 256> crc_tablosu() {
    std::array<uint32_t, 256> t{};
    for (uint32_t i = 0; i < 256; i++) {
        uint32_t c = i;
        for (int k = 0; k < 8; k++) c = (c & 1) ? 0xEDB88320u ^ (c >> 1) : c >> 1;
        t[i] = c;
    }
    return t;
}
constexpr auto CRC_T = crc_tablosu();
constexpr uint32_t crc32(std::string_view s) {
    uint32_t c = 0xFFFFFFFFu;
    for (unsigned char b : s) c = CRC_T[(c ^ b) & 0xFF] ^ (c >> 8);
    return c ^ 0xFFFFFFFFu;
}
static_assert(crc32("123456789") == 0xCBF43926u);          // standart kontrol degeri

// 3. consteval: YALNIZCA derleme aninda cagrilabilir
consteval uint32_t ad_ozeti(std::string_view s) { return crc32(s); }

int main(int argc, char **argv) {
    std::printf("%zu asal, ilk bes: %u %u %u %u %u, son: %u\n", ASAL_SAYISI,
                ASALLAR[0], ASALLAR[1], ASALLAR[2], ASALLAR[3], ASALLAR[4], ASALLAR[ASAL_SAYISI - 1]);
    std::printf("crc32(\"123456789\") = %08X (derleme aninda)\n", crc32("123456789"));
    std::printf("crc32(argv[0])     = %08X (calisma aninda, ayni fonksiyon)\n", crc32(argv[0]));
    switch (crc32(argc > 1 ? argv[1] : "")) {                // string'lerle switch: case'ler derleme aninda
    case ad_ozeti("ekle"): std::puts("komut: ekle"); break;
    case ad_ozeti("sil"):  std::puts("komut: sil"); break;
    default:               std::puts("komut: bilinmiyor");
    }
}
```

```
$ clang++ -std=c++20 -Wall -O2 derleme_ani.cpp -o da && ./da sil && ./da xyz | tail -1
1229 asal, ilk bes: 2 3 5 7 11, son: 9973
crc32("123456789") = CBF43926 (derleme aninda)
crc32(argv[0])     = 699CF9A1 (calisma aninda, ayni fonksiyon)
komut: sil
komut: bilinmiyor
$ python3 -c "import zlib; print('%08X' % zlib.crc32(b'123456789'))"
CBF43926
```

Programın derlenmesi bittiğinde 10000'e kadar bütün asal sayılar bulunmuş, CRC-32 tablosu kurulmuş ve standart kontrol değeri (`"123456789"` → `CBF43926`, Python'un `zlib`'iyle aynı) **doğrulanmış** oldu. Biri tabloyu üreten fonksiyonu bozarsa program **derlenmiyor**: `static_assert` bir sınama, ama çalıştırılması gerekmeyen bir sınama.

- **`constexpr` fonksiyon**, hem derleme anında hem çalışma anında çağrılabiliyor. `crc32("123456789")` derleme anında hesaplandı (argüman sabit), `crc32(argv[0])` çalışma anında (argüman bilinmiyor): **aynı kod**. Ders 5.19'da CRC tablosunu ya elle bir C dosyasına yazmak ya da program açılırken bir döngüyle doldurmak zorundaydık.
- **`constexpr` değişken** (`ASALLAR`, `CRC_T`), değeri derleme anında hesaplanmak **zorunda** olan bir sabit.
- **`consteval` fonksiyon** (C++20, "immediate function"), **yalnızca** derleme anında çağrılabiliyor. `case` etiketleri zaten sabit olmak zorunda, ve `ad_ozeti` sayesinde string'lerle bir `switch` yazabildik: her etiket derleme anında bir CRC değerine dönüştü. (Gerçek bir programda iki farklı komutun aynı CRC'yi vermesi, yani çakışma, denetlenmeli: Alıştırma 4.)

### Ürettiği kod

```
$ size -m da | grep -E "__text|__const"
	Section __text: 348
	Section __const: 1024
$ clang++ -std=c++20 -O2 -S derleme_ani.cpp -o - | grep -A3 "^__ZL5CRC_T:"
__ZL5CRC_T:
	.long	0                               ; 0x0
	.long	1996959894                      ; 0x77073096
	.long	3993919788                      ; 0xee0e612c
```

CRC tablosu, salt okunur veri bölümünde 256 × 4 = **1024 baytlık hazır bir dizi** olarak duruyor: program açılırken hiçbir başlatma kodu çalışmıyor. Asal tablosu ise hiç yok: programda yalnızca altı elemanı (sabit indislerle) kullanıldığı için derleyici o altı değeri doğrudan komutlara gömüp diziyi tamamen attı. CRC tablosu kaldı, çünkü `crc32(argv[0])` çalışma anında ona ihtiyaç duyuyor.

### Derleme anı bir yorumlayıcı

Derleyici `constexpr` kodu çalıştırırken onu **yorumluyor** (Clang'da bir AST yorumlayıcısı, son sürümlerde bir bayt kodu yorumlayıcısı), ve bu yorumlayıcı çalışma anının affettiği hataları affetmiyor:

```cpp
uint32_t h(const char *s){ return ad_ozeti(s); }
constexpr int tasan(){ int x = 2147483647; return x + 1; }
constexpr int y = tasan();
```

```
$ clang++ -std=c++20 -c da_hata.cpp
da_hata.cpp:2:35: error: call to consteval function 'ad_ozeti' is not a constant expression
da_hata.cpp:2:44: note: function parameter 's' with unknown value cannot be used in a constant expression
da_hata.cpp:3:15: error: constexpr function never produces a constant expression [-Winvalid-constexpr]
da_hata.cpp:3:53: note: value 2147483648 is outside the range of representable values of type 'int'
```

- `consteval` bir fonksiyona çalışma anı değeri vermek derleme hatası.
- İşaretli taşma, sınır dışı dizi erişimi, boş pointer'ı okumak, başlatılmamış değişkeni kullanmak: Ders 2.12'deki **bütün tanımsız davranışlar**, sabit ifade değerlendirmesinde **derleme hatası**. Çalışma anında `-fsanitize=undefined` ile aradığımız hataları, derleme anında bedavaya yakalıyor. `constexpr` kod, bir anlamda sınanmış kod.

Sınırları da var: derleme anında sistem çağrısı, dosya okuma, `printf`, `reinterpret_cast` ve (C++23 öncesi) `static` yerel değişkenler yok. Ve derleme süresi: 10000'lik kalbur anında bitiyor, ama milyonlarca adımlık bir hesap derlemeyi dakikalarca uzatabiliyor (Clang varsayılan olarak 1 048 576 adımda durduruyor, `-fconstexpr-steps`).

### `if constexpr`

Son bir araç: koşulu derleme anında değerlendirilen ve seçilmeyen dalı **hiç örneklemeyen** bir `if`. Ders 13.20, Alıştırma 3'te SFINAE'nin iki aşırı yüklemesini tek bir fonksiyona indirmişti. `if constexpr (std::is_integral_v<T>) ... else ...` ile bir şablonun içinde tipe göre farklı kod yazmak, özelleştirmeye ya da SFINAE'ye gerek bırakmıyor.

Bu üç araç (concepts, `constexpr`, `if constexpr`), şablon metaprogramlamayı Ders 13.20'deki "tip özellikleri ve kısmi özelleştirme dili"nden, sıradan C++ yazmaya yaklaştırdı. Faz 18–20'de kod üreticileri yazarken, bir kısım kodu C++'ın kendi derleyicisine ürettirmenin (bir dilin içinde **gömülü DSL**) bu araçlarla nasıl yapıldığına döneceğiz.

---

## Alıştırmalar

**1** – Ders 13.8'deki `BigInt`'in `Halka`'yı sağladığını `static_assert` ile doğrula, ve `us(BigInt(3), 200)` ile $3^{200}$'ü hesapla. Python'la karşılaştır. Ders 12.6'daki kesirlerin C++ sürümünü yazarsan, $\begin{pmatrix}1 & 1\\1 & 0\end{pmatrix}$ matrisi `Mat2` yerine hangi tiple genelleştirilebilir? (İpucu: `template <Halka T> struct Matris2`.)

**2** – Bir `Sirali` kavramı yaz: `<` ile karşılaştırılabilen ve `<`'si bool döndüren tipler. Ders 13.19'daki `en_buyuk`'u `template <Sirali T>` ile yeniden yaz ve Nokta ile hata mesajını Ders 13.19'dakiyle karşılaştır.

**3** – `std::integral` kısıtlı bir `f` ile `std::signed_integral` kısıtlı bir `f`'yi aynı programa koy. `f(5)`, `f(5u)`, `f(5.0)` hangisini seçer? Aynısını SFINAE ile (`enable_if`) yapmaya çalış: neden belirsizlik hatası alıyorsun?

**4** – Bir komut listesinin CRC'lerinin çakışmadığını derleme anında denetleyen bir `consteval bool cakisma_yok(std::array<std::string_view, N>)` yaz ve `static_assert` ile kullan. Bilinçli olarak çakışan iki string bul (CRC-32 için 6 harfli rastgele string'lerle bir Python betiği ile, doğum günü paradoksu: kaç deneme gerekir?).

**5** – `asal_tablosu<1000000, ...>` ile milyona kadar asalları derleme anında hesaplamayı dene. Derleme ne kadar sürüyor? Hangi hata ile duruyor? `-fconstexpr-steps` ile sınırı yükselt. Aynı tabloyu çalışma anında hesaplamak ne kadar sürüyor? Hangi durumda derleme anı doğru seçim?

<details>
<summary>Cevaplar</summary>

**1** – `static_assert(Halka<BigInt>);` geçiyor: `BigInt(long long)` ile `T(0)` ve `T(1)`, operatörler serbest fonksiyon olarak var. `us(BigInt(3), 200)` Python'un `3**200`'üyle aynı. `template <Halka T> struct Matris2 { T a, b, c, d; ... };` ve onun da `Halka` olması için `Matris2(T x)` kurucusu ve operatörler: `us(Matris2<BigInt>(1, 1, 1, 0), 1000)` ile fib(1000), taşmadan.

**2** – `template <class T> concept Sirali = requires(const T &a, const T &b) { { a < b } -> std::convertible_to<bool>; };`. Mesaj: "because 'Nokta' does not satisfy 'Sirali'... because 'a < b' would be invalid". Hata, şablon gövdesinden değil çağrı yerinden.

**3** – `f(5)`: ikisi de uyuyor, `signed_integral` daha kısıtlı (`integral`'i içeriyor) ve seçiliyor. `f(5u)`: yalnızca `integral`. `f(5.0)`: hiçbiri, hata. SFINAE'de iki `enable_if` koşulu derleyici için bağımsız iki ifade: birinin diğerini içerdiğini bilemiyor, `int` için ikisi de geçerli ve eşit derecede iyi: "call to 'f' is ambiguous". Concept'lerin "içerme" (subsumption) kuralı, yalnızca adı konmuş concept'ler ve onların `&&` ile birleşimleri üzerinden çalışıyor.

**4** – İki iç içe döngüyle `crc32(a[i]) != crc32(a[j])`. CRC-32'nin çıktısı 32 bit: doğum günü paradoksuyla yaklaşık $\sqrt{2^{32}} \approx 65000$ rastgele string'de çakışma olasılığı %50'ye yaklaşıyor. Bir Python betiği bir sözlükte CRC → string tutarak birkaç saniyede bir çift bulur.

**5** – Ölçüm senin. Clang yaklaşık 1M değerlendirme adımında "constexpr evaluation hit maximum step limit" diyor. Sınırı yükseltince derleme saniyelerden dakikalara çıkabiliyor; aynı kalbur çalışma anında birkaç milisaniye. Derleme anı, tablo küçük ve sık kullanılıyorsa (CRC tabloları, trigonometri tabloları, ayrıştırıcı durum tabloları) ya da sonucun doğruluğunun derleme anında **kanıtlanması** isteniyorsa doğru seçim. Büyük tablolar için bir kod üreticisiyle (bir betiğin ürettiği `.cpp` dosyası, Faz 18) derleme dışında üretmek daha iyi.

</details>

---

## Kaynaklar

- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 8 ("Concepts and Generic Programming") ve 1.6 (`constexpr`, `consteval`).
- Andrew Sutton, Bjarne Stroustrup, "Design of Concept Libraries for C++", SLE 2011; ve WG21 P0734 ("Wording Paper, C++ extensions for Concepts").
- Alexander Stepanov ve Paul McJones, *Elements of Programming*, 2009 (concept'lerin matematiksel kökeni: halka, yarıgrup, sıralama aksiyomları).
- Ben Deane ve Jason Turner, "constexpr ALL the Things!", CppCon 2017.
- cppreference.com, "Constraints and concepts", "constexpr specifier" ve "consteval specifier"; Clang belgeleri, `-fconstexpr-steps` ve `-fconstexpr-depth`.

**Sıradaki ders:** STL konteynerleri. `vector`, `list`, `map` ve `unordered_map`'in iç yapısı, ve Faz 8'de yazdığımız kendi yapılarımızla performans karşılaştırması.
