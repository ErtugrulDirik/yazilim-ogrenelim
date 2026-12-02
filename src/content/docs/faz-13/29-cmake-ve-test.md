---
title: "13.29 CMake ve test"
description: "Elle yazılan clang++ komutlarından bir derleme sistemine: Ders 13.8'deki BigInt'i kütüphane, araç ve sınama olarak üç hedefe bölen bir CMakeLists.txt; PUBLIC/PRIVATE ile özelliklerin hedefler arasında yayılması, Ninja üreteci, compile_commands.json; FetchContent ile GoogleTest'i indirip derlemek; EXPECT_EQ, EXPECT_THROW, ASSERT ve özellik tabanlı sınama; gtest_discover_tests ve ctest; son eldeyi unutan bir hatayı limb sınırını hedefleyen sınamanın yakalaması ama 500 rastgele örnekli özellik sınamasının kaçırması; TEMIZLEYICI seçeneğiyle ASan + UBSan'lı ayrı bir derleme dizini, ve sınır dışı okuyan bir hatada sürüm derlemesinin yalnızca SegFault, temizleyicili derlemenin satır numarası vermesi."
---

Bu fazın her dersinde derleme komutlarını elle yazdık: `clang++ -std=c++20 -Wall -O2 bigint.cpp demo.cpp -o demo`. Üç dosyalık bir örnek için yeterli. Ama Ders 13.8'deki `BigInt`'i bir kütüphane olarak kullanan iki program ve bir sınama paketi olunca, her biri farklı seçeneklerle (sürüm, hata ayıklama, temizleyicili) derlenince, ve kaynak dosyalardan biri değişince yalnızca etkilenenlerin yeniden derlenmesi istenince, elle komut yazmak yetmiyor. Ders 2.11'de `make` ile bunu C için yaptık. C++ dünyasının fiili standardı **CMake**: bir derleme sistemi değil, derleme sistemi **üreten** bir araç.

---

## 1. Proje

```
proje/
├── CMakeLists.txt
├── include/bigint.hpp          Ders 13.8'deki arayuz
├── src/bigint.cpp              uygulama
├── araclar/faktoriyel.cpp      kutuphaneyi kullanan bir program
└── test/bigint_test.cpp        birim sinamalari
```

```cmake
cmake_minimum_required(VERSION 3.24)
project(BuyukSayi LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)            # clangd ve clang-tidy icin compile_commands.json

option(TEMIZLEYICI "ASan + UBSan ile derle" OFF)
if(TEMIZLEYICI)
  add_compile_options(-fsanitize=address,undefined -fno-omit-frame-pointer)
  add_link_options(-fsanitize=address,undefined)
endif()

# 1. kutuphane: bigint
add_library(bigint src/bigint.cpp)
target_include_directories(bigint PUBLIC include)          # PUBLIC: bigint'e baglanan herkes bu klasoru gorur
target_compile_options(bigint PRIVATE -Wall -Wextra -Wpedantic)

# 2. program: kutuphaneyi kullanan bir arac
add_executable(faktoriyel araclar/faktoriyel.cpp)
target_link_libraries(faktoriyel PRIVATE bigint)

# 3. sinamalar: GoogleTest'i indir ve derle
include(FetchContent)
FetchContent_Declare(googletest
  URL https://github.com/google/googletest/archive/refs/tags/v1.15.2.tar.gz
  DOWNLOAD_EXTRACT_TIMESTAMP TRUE)
FetchContent_MakeAvailable(googletest)

enable_testing()
add_executable(bigint_test test/bigint_test.cpp)
target_link_libraries(bigint_test PRIVATE bigint GTest::gtest_main)
include(GoogleTest)
gtest_discover_tests(bigint_test)
```

```cpp
#include <cstdlib>
#include <iostream>
#include "bigint.hpp"
int main(int argc, char **argv) {
    int n = argc > 1 ? std::atoi(argv[1]) : 30;
    BigInt f = 1;
    for (int i = 2; i <= n; i++) f *= i;
    std::cout << n << "! = " << f << "\n";
}
```

CMake'in modern yazımı **hedef** (target) merkezli. Üç hedef var:

- **`add_library(bigint ...)`**: bir kütüphane (varsayılan olarak statik, `libbigint.a`).
- **`add_executable(faktoriyel ...)`** ve **`add_executable(bigint_test ...)`**: iki program.

Her hedefin kendi özellikleri var (içerme klasörleri, derleme seçenekleri, bağlandığı kütüphaneler), ve **`PUBLIC`**/**`PRIVATE`** bu özelliklerin hedeflere nasıl yayıldığını söylüyor:

- `target_include_directories(bigint PUBLIC include)`: `bigint`'in kendisi `include/`'u görüyor, ve `bigint`'e bağlanan **herkes** de görüyor. `faktoriyel.cpp` `#include "bigint.hpp"` yazabiliyor, hiçbir `-I` seçeneği yazmadan.
- `target_compile_options(bigint PRIVATE -Wall ...)`: uyarılar yalnızca `bigint`'in kendi kaynakları için, kullanıcılarına bulaşmıyor.
- `target_link_libraries(faktoriyel PRIVATE bigint)`: "faktoriyel, bigint'e bağlanır": kütüphanenin `.a` dosyası, `PUBLIC` içerme klasörü ve (varsa) onun bağımlılıkları kendiliğinden geliyor.

Bu, Ders 13.15'teki bağımlılık fikrinin derleme düzeyindeki hali: her hedef neye ihtiyaç duyduğunu ve kullanıcılarına neyi açtığını söylüyor.

### Derleme

```
$ cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
-- Configuring done (2.3s)
-- Generating done (0.0s)
-- Build files have been written to: .../proje/build
$ cmake --build build
...
[12/14] Linking CXX static library lib/libgtest_main.a
[13/14] Linking CXX static library lib/libgmock_main.a
[14/14] Linking CXX executable bigint_test
$ ./build/faktoriyel 25
25! = 15511210043330985984000000
```

İki aşama:

1. **Yapılandırma** (`cmake -S . -B build`): `CMakeLists.txt`'yi okuyup `build/` klasörüne bir derleme sistemi **üretiyor**. `-G Ninja`, Ninja için `build.ninja` dosyası üret demek (`make`'in daha hızlı, makinelerin yazması için tasarlanmış bir kardeşi). Aynı `CMakeLists.txt`'den Makefile, Xcode projesi ya da Visual Studio çözümü de üretilebiliyor. `CMAKE_BUILD_TYPE=Release` `-O3 -DNDEBUG` demek; `Debug` `-g`.
2. **Derleme** (`cmake --build build`): Ninja'yı çağırıyor. Ninja her dosyanın hangi başlıklara bağlı olduğunu (derleyicinin `-MD` çıktısından, Ders 2.11'deki bağımlılık dosyaları) biliyor ve yalnızca değişenleri yeniden derliyor.

Kaynak ağacı ile derleme ağacı **ayrı** (out-of-source build): `build/` silinip yeniden oluşturulabilir, ve aynı kaynaktan farklı seçeneklerle birden çok derleme dizini olabilir (bölüm 4).

`CMAKE_EXPORT_COMPILE_COMMANDS`, `build/compile_commands.json` dosyasını üretiyor: her kaynak dosyanın tam derleme komutu. clangd (editörlerdeki C++ dil sunucusu) ve clang-tidy bu dosyayı okuyarak her dosyayı derleyicinin gördüğü gibi görüyor.

---

## 2. GoogleTest

**GoogleTest**, C++'ın en yaygın birim sınama çerçevesi. `FetchContent`, yapılandırma sırasında GoogleTest'in kaynak arşivini indirip projenin bir parçası gibi derliyor: sistemde kurulu olmasına gerek yok, ve sürümü (`v1.15.2`) projeyle birlikte sabit.

```cpp
// bigint_test.cpp: Ders 13.8'deki BigInt icin birim sinamalari
#include <gtest/gtest.h>
#include <random>
#include <string>
#include "bigint.hpp"

TEST(BigIntKurma, TamsayidanVeMetinden) {
    EXPECT_EQ(BigInt(0).ondalik(), "0");
    EXPECT_EQ(BigInt(-42).ondalik(), "-42");
    EXPECT_EQ(BigInt(std::string("000123")).ondalik(), "123");
    EXPECT_EQ(BigInt(std::string("-0")).ondalik(), "0");            // degismez: sifir negatif degil
    EXPECT_EQ(BigInt(-9223372036854775807LL - 1).ondalik(), "-9223372036854775808");
}

TEST(BigIntKurma, HataliMetinIstisnaFirlatir) {
    EXPECT_THROW(BigInt(std::string("12a3")), std::invalid_argument);
    EXPECT_THROW(BigInt(std::string("")), std::invalid_argument);
    EXPECT_THROW(BigInt(std::string("-")), std::invalid_argument);
}

TEST(BigIntAritmetik, LimbSinirindaElde) {
    BigInt a(4294967295LL);                                          // 2^32 - 1: tek limb, hepsi 1
    EXPECT_EQ((a + 1).ondalik(), "4294967296");
    EXPECT_EQ((a * a).ondalik(), "18446744065119617025");
    EXPECT_EQ((BigInt(0) - a).ondalik(), "-4294967295");
}

TEST(BigIntAritmetik, Faktoriyel) {
    BigInt f = 1;
    for (int i = 2; i <= 50; i++) f *= i;
    EXPECT_EQ(f.ondalik(), "30414093201713378043612608166064768844377641568960512000000000000");
}

TEST(BigIntKarsilastirma, IsaretVeBuyukluk) {
    EXPECT_LT(BigInt(-5), BigInt(3));
    EXPECT_LT(BigInt(-5), BigInt(-3));
    EXPECT_GT(BigInt(std::string("100000000000000000000")), BigInt(std::string("99999999999999999999")));
    EXPECT_EQ(BigInt(7) - BigInt(7), BigInt(0));
}

// ozellik tabanli sinama: rastgele sayilarla cebirsel esitlikler
TEST(BigIntOzellik, DagilmaVeTersler) {
    std::mt19937_64 r(29);
    auto rastgele = [&] { std::string s = (r() % 2) ? "-" : ""; int n = 1 + r() % 60; for (int i = 0; i < n; i++) s += char('0' + r() % 10); return BigInt(s); };
    for (int k = 0; k < 500; k++) {
        BigInt a = rastgele(), b = rastgele(), c = rastgele();
        ASSERT_EQ(a * (b + c), a * b + a * c) << "a=" << a << " b=" << b << " c=" << c;
        ASSERT_EQ((a + b) - b, a);
        ASSERT_EQ(a - a, BigInt(0));
    }
}
```

```
$ ctest --test-dir build
...
3/6 Test #3: BigIntAritmetik.LimbSinirindaElde ........   Passed    0.00 sec
4/6 Test #4: BigIntAritmetik.Faktoriyel ...............   Passed    0.00 sec
5/6 Test #5: BigIntKarsilastirma.IsaretVeBuyukluk .....   Passed    0.00 sec
6/6 Test #6: BigIntOzellik.DagilmaVeTersler ...........   Passed    0.00 sec

100% tests passed out of 6
```

- **`TEST(Grup, Ad)`** bir sınama tanımlıyor. Arkasında Ders 13.16'daki **kendini kaydeden fabrika** var: makro bir sınıf ve onu bir küresel listeye ekleyen bir `static` başlatıcı üretiyor, ve `gtest_main`'in `main`'i listedeki her sınamayı çalıştırıyor. Sınama eklemek için hiçbir yere kaydetmeye gerek yok.
- **`EXPECT_EQ(a, b)`**: eşit değilse hatayı raporla ve sınamaya **devam et**. **`ASSERT_EQ`**: eşit değilse bu sınamayı **durdur** (döngüdeki gibi, ilk hatadan sonra 500 tekrarı raporlamak anlamsızsa). Arkalarına `<<` ile ek bilgi yazılabiliyor: rastgele sınamada hangi sayıların sorun çıkardığını görmek için şart.
- **`EXPECT_THROW(ifade, tip)`**: ifadenin o tipte bir istisna fırlatmasını bekliyor (Ders 13.14).
- **`gtest_discover_tests`**, sınama programını yapılandırma sonrası bir kez çalıştırıp içindeki sınamaları listeliyor ve her birini `ctest`'e ayrı bir sınama olarak kaydediyor: `ctest -R Faktoriyel` yalnızca birini çalıştırıyor, `ctest -j8` paralel çalıştırıyor.

Sınamalar Ders 13.8'deki Python karşılaştırmasının tamamlayıcısı. Python sınaması "rastgele birçok girdide doğru mu?" diye soruyordu; bu sınamalar ise **bilinen sınırları** tek tek işaretliyor: sıfırın işareti, `LLONG_MIN`, tek limb'in taşması, hatalı girdi. Son sınama, **özellik tabanlı** (property-based) sınamanın basit bir hali: belirli çıktılar yerine her girdi için doğru olması gereken **cebirsel eşitlikleri** (dağılma, toplamanın tersi) denetliyor. Kâhin gerekmiyor: bir halka (Ders 13.21) olmanın aksiyomları kendi kendini sınıyor.

---

## 3. Bir hatayı hangi sınama yakalar?

`mutlak_topla`'nın son satırını (`if (elde) d_.push_back(...)`, en anlamlı limb'den taşan eldeyi eklemek) yorum satırı yapıp sınamaları çalıştıralım:

```
$ ./build/bigint_test
[==========] Running 6 tests from 4 test suites.
...
.../test/bigint_test.cpp:23: Failure
Expected equality of these values:
  (a + 1).ondalik()
    Which is: "0"
  "4294967296"

[  FAILED  ] BigIntAritmetik.LimbSinirindaElde (0 ms)
...
[  PASSED  ] 5 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] BigIntAritmetik.LimbSinirindaElde

 1 FAILED TEST
```

$2^{32} - 1 + 1$, tek limb'in bütün bitleri taşıyor ve sonuç ikinci bir limb gerektiriyor. Hatalı kod eldeyi atıyor ve sonuç **0**. GoogleTest iki tarafı da gösteriyor.

Asıl ilginç olan, **geçen** sınamalardan biri: 500 rastgele üçlü üzerinde dağılma ve tersler, hatayı **kaçırdı**. Neden? Rastgele 1–60 basamaklı sayılarda, toplamanın son limb'den taşması için iki sayının limb sayısının aynı olması ve en üst limb'lerinin toplamının $2^{32}$'yi aşması gerekiyor, ve bu dağılımdaki 500 deneme hatayı ortaya çıkaracak bir girdiye rastlamadı. Ders: **rastgele sınama, sınırları hedefleyen sınamaların yerini tutmuyor**. Ders 13.8'deki Python sınamasında bit uzunluklarını bilerek 31, 32, 33 diye seçmemizin nedeni buydu.

---

## 4. Temizleyicili yapılandırma

`TEMIZLEYICI` seçeneği, aynı projeyi ASan ve UBSan ile derleyen **ikinci** bir derleme dizini kurmayı tek satıra indiriyor:

```
$ cmake -S . -B build-asan -G Ninja -DCMAKE_BUILD_TYPE=Debug -DTEMIZLEYICI=ON
$ cmake --build build-asan && ctest --test-dir build-asan
100% tests passed out of 6
```

`compile_commands.json`'dan, bu dizindeki `bigint.cpp`'nin derleme komutu (kısaltılmış):

```
/usr/bin/c++ -I.../proje/include -g -std=gnu++20 -arch arm64 -fsanitize=address,undefined -fno-omit-frame-pointer ...
```

İki not: CMake varsayılan olarak sistemin derleyicisini (`/usr/bin/c++`, Apple Clang) seçti; Homebrew'un Clang'ını kullanmak için `-DCMAKE_CXX_COMPILER=clang++`. Ve `-std=gnu++20`: CMake varsayılan olarak derleyici uzantılarını açıyor, `set(CMAKE_CXX_EXTENSIONS OFF)` ile saf `-std=c++20` olur.

Şimdi farklı bir hata: `mutlak_cikar`'da, kısa olan `b`'nin sınırını denetlemeyi unutalım (`b.d_[i]`, `i < b.d_.size()` olmadan):

```
$ ctest --test-dir build                     # surum derlemesi
3/6 Test #3: BigIntAritmetik.LimbSinirindaElde ........***Exception: SegFault  0.02 sec
6/6 Test #6: BigIntOzellik.DagilmaVeTersler ...........***Failed    0.00 sec
67% tests passed, 2 tests failed out of 6

$ ctest --test-dir build-asan                # temizleyicili derleme
3/6 Test #3: BigIntAritmetik.LimbSinirindaElde ........Subprocess aborted***Exception:   0.24 sec
6/6 Test #6: BigIntOzellik.DagilmaVeTersler ...........Subprocess aborted***Exception:   0.12 sec
67% tests passed, 2 tests failed out of 6
$ ./build-asan/bigint_test --gtest_filter='BigIntOzellik.*'
==37596==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x602000000554 ...
    #0 0x000104d3ac6c in BigInt::mutlak_cikar(BigInt const&) bigint.cpp:53
    #1 0x000104d3b338 in BigInt::operator+=(BigInt const&) bigint.cpp:62
    #2 0x000104d16774 in operator+(BigInt, BigInt const&) bigint.hpp:36
```

Sürüm derlemesi şanslıydı: bir sınama bir `SegFault` ile, diğeri yanlış bir sonuçla düştü, ama nedenini söylemedi. Sınır dışı okuma, okunan çöp değer sonucu bozmasaydı ya da okunan adres eşlenmiş bir sayfadaysa, hiçbir sınama düşmezdi. Temizleyicili derleme **hatanın tam yerini** veriyor: `bigint.cpp:53`, `mutlak_cikar`. Pratik kural: sınamalar her zaman bir kez de temizleyicilerle çalışsın. Sürekli entegrasyon (CI) sistemleri genelde aynı sınama paketini üç yapılandırmada koşturuyor: sürüm, ASan + UBSan, TSan (Ders 13.27).

---

## Alıştırmalar

**1** – Projeye Ders 13.21'deki `us` şablonunu ve `Mat2`'yi bir başlık kütüphanesi (`add_library(cebir INTERFACE)`) olarak ekle ve `fib(90)` için bir sınama yaz. `INTERFACE` kütüphane neden derlenecek bir kaynak dosyası olmadan tanımlanabiliyor? (Ders 13.19: şablonlar başlıkta.)

**2** – `bigint`'i `add_library(bigint SHARED ...)` ile paylaşılan kütüphane yap (Ders 10.16). `faktoriyel` hâlâ çalışıyor mu? `otool -L build/faktoriyel` ne gösteriyor? Bir paylaşılan kütüphanenin içindeki sembollerin dışarıya açılmasını `-fvisibility=hidden` ve `__attribute__((visibility("default")))` ile nasıl denetlersin?

**3** – Ders 13.28'deki önceden derlenmiş başlığı CMake ile kur: `target_precompile_headers(bigint_test PRIVATE <gtest/gtest.h> <string>)`. Temiz bir derlemenin süresini öncesi ve sonrasıyla ölç.

**4** – `LimbSinirindaElde` sınamasını, GoogleTest'in **parametreli** sınamalarıyla (`TEST_P`, `INSTANTIATE_TEST_SUITE_P`) $2^{31}$, $2^{32} - 1$, $2^{32}$, $2^{63} - 1$, $2^{64} - 1$ gibi sınır değerlerinin hepsi için toplama, çıkarma ve çarpmayı Python'un önceden hesapladığı değerlerle karşılaştıracak şekilde genelleştir.

**5** – Projeye bir **ölçüm** hedefi ekle (Google Benchmark'ı FetchContent ile, ya da Ders 11.1'deki gibi kendi ölçüm kodunla): 1000! hesaplaması. `CMAKE_BUILD_TYPE=Release` ile `Debug` arasındaki farkı ölç. Neden ölçümler asla temizleyicili derlemeyle yapılmamalı?

<details>
<summary>Cevaplar</summary>

**1** – `add_library(cebir INTERFACE)` ve `target_include_directories(cebir INTERFACE include)`: kütüphanenin derlenecek hiçbir parçası yok, yalnızca kullanıcılarına aktardığı özellikler (içerme klasörü, gerekirse derleme seçenekleri) var. Şablonlar ve `inline` fonksiyonlar kullanıcının çeviri biriminde örneklendiği için bu yeterli. Sınama: `EXPECT_EQ(us(Mat2(1, 1, 1, 0), 90).b, 2880067194370816120L);`.

**2** – Çalışıyor. `otool -L` `@rpath/libbigint.dylib` bağımlılığını gösterir, ve CMake çalıştırılabilire derleme dizinini gösteren bir `rpath` ekler. `-fvisibility=hidden` ile varsayılan olarak hiçbir sembol dışarıya açılmaz; arayüz fonksiyonları (ve sınıf) `__attribute__((visibility("default")))` (genelde bir `BIGINT_API` makrosu) ile işaretlenir. Bu, paylaşılan kütüphanenin dinamik sembol tablosunu küçültür, yüklemeyi hızlandırır ve ODR çakışmalarını (Ders 13.28) azaltır.

**3** – Ölçüm senin. `gtest.h` büyük bir başlık ve sınama dosyası sayısı arttıkça PCH'nin kazancı artıyor; tek bir sınama dosyasında fark küçük olabilir, çünkü PCH'nin kendisini üretmek de bir derleme.

**4** – `class SinirTest : public ::testing::TestWithParam<std::tuple<std::string, std::string, std::string, std::string, std::string>> {};` (a, b, a+b, a-b, a*b), `TEST_P(SinirTest, Islemler) { auto [a, b, t, f, c] = GetParam(); ... }`, ve `INSTANTIATE_TEST_SUITE_P(Limb, SinirTest, ::testing::Values(...))` ile Python'un ürettiği satırlar. Sınama verisini bir betiğin üretmesi, Faz 18'deki kod üretiminin küçük bir örneği.

**5** – Ölçüm senin; `Debug` (`-O0`) genellikle `Release`'ten bir büyüklük mertebesi yavaş. Temizleyiciler her bellek erişimine denetim kodu ekliyor (ASan tipik olarak 2 kat, UBSan daha az, TSan 5–15 kat yavaşlatıyor) ve ayırıcıyı değiştiriyor: ölçülen şey programın kendisi değil, temizleyicinin maliyeti olur.

</details>

---

## Kaynaklar

- Craig Scott, *Professional CMake: A Practical Guide* (son baskı), Bölüm 4–8 (hedefler, özellikler, `PUBLIC`/`PRIVATE`/`INTERFACE`) ve 27 (`FetchContent`).
- CMake belgeleri, "cmake-buildsystem(7)" ve "GoogleTest" modülü (`gtest_discover_tests`).
- GoogleTest belgeleri, "GoogleTest Primer" ve "Advanced GoogleTest Topics" (parametreli sınamalar).
- Titus Winters, Tom Manshreck, Hyrum Wright, *Software Engineering at Google*, 2020, Bölüm 11–14 (sınama felsefesi, birim sınamaları, büyük sınamalar).
- Kostya Serebryany ve diğerleri, "AddressSanitizer: A Fast Address Sanity Checker", USENIX ATC 2012.

**Sıradaki ders:** Faz projesi. Faz 12'deki mini CAS'ı bu fazın araçlarıyla, OOP, Visitor ve akıllı pointer'larla C++'ta yeniden yazmak.
