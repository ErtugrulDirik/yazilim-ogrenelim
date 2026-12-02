---
title: "13.8 Operatör aşırı yükleme"
description: "Faz 12'deki büyük tamsayıyı bn_topla(&r, &a, &b) yazmaktan kurtarıp a + b yazılabilen bir BigInt sınıfına çevirmek: operatörün yalnızca özel adlı bir fonksiyon olduğu (operator+= üye, operator+ serbest fonksiyon) ve bozulmuş adları (_ZN6BigIntpLERKS_, _ZssRK6BigIntS1_); += ile + arasındaki iş bölümü ve parametreyi değerle alıp taşımadan yararlanmak; C++20'nin = default ile üretilen == ve tek bir <=> ile gelen dört karşılaştırması; ostream'e yazan operator<< ve friend; dönüştüren kurucu sayesinde a + 5; kullanıcı tanımlı sabit 123..._b; 2^256, 100! ve fib(500); 20000 rastgele çiftte Python ile sınama; hangi operatörlerin aşırı yüklenmemesi gerektiği."
---

Faz 12'de büyük tamsayı kodunu C'de yazdık ve şöyle kullandık:

```c
bn a, b, r;
bn_baslat(&a); bn_baslat(&b); bn_baslat(&r);
bn_ondaliktan(&a, "123456789012345678901234567890");
bn_u64(&b, 987654321);
bn_carp(&r, &a, &b);
char *s = bn_ondaliga(&r); printf("%s\n", s); free(s);
bn_sil(&a); bn_sil(&b); bn_sil(&r);
```

Matematikte `a * b` yazdığımız bir şey için yedi satır, ve her biri bir hata fırsatı (`bn_sil`'i unutmak, `free`'yi unutmak). Bu derste aynı veri yapısını, `int` kadar doğal kullanılan bir C++ sınıfına çeviriyoruz: Ders 13.5'in kurucuları, Ders 13.7'nin taşıması, ve bu dersin konusu, **operatör aşırı yükleme**.

---

## 1. Operatör, adı tuhaf bir fonksiyon

C++'ta `a + b`, `a` ve `b` sınıf tipindeyse, şu çağrıya dönüşüyor:

```cpp
operator+(a, b)      // serbest fonksiyon olarak tanımlıysa
a.operator+(b)       // uye fonksiyon olarak tanimliysa
```

`operator+`, adı `operator+` olan sıradan bir fonksiyon. Aşırı yükleme kuralları da Ders 13.3'tekilerle aynı: derleyici argüman tiplerine bakıp doğru sürümü seçiyor. Yeni operatör icat edilemiyor (`**` yok), öncelik ve birleşme değiştirilemiyor (`a + b * c` her zaman `a + (b * c)`), ve en az bir argüman kullanıcı tanımlı bir tip olmalı (`int + int`'i yeniden tanımlayamazsın).

---

## 2. Arayüz

```cpp
// bigint.hpp: Faz 12'deki bn, bu kez operatorleriyle bir sinif
#pragma once
#include <compare>
#include <cstdint>
#include <iosfwd>
#include <string>
#include <vector>

class BigInt {
public:
    BigInt(long long v = 0);                              // donusturen kurucu: 5 -> BigInt
    explicit BigInt(const std::string &ondalik);          // "123..." -> BigInt (explicit)

    BigInt &operator+=(const BigInt &b);
    BigInt &operator-=(const BigInt &b);
    BigInt &operator*=(const BigInt &b);
    BigInt operator-() const;                             // tekli eksi

    friend bool operator==(const BigInt &a, const BigInt &b) = default;
    friend std::strong_ordering operator<=>(const BigInt &a, const BigInt &b);
    friend std::ostream &operator<<(std::ostream &os, const BigInt &x);

    std::string ondalik() const;
    size_t limb_sayisi() const { return d_.size(); }
private:
    bool negatif_ = false;                                // degismez: sifir hic negatif degil
    std::vector<uint32_t> d_;                             // degismez: bastaki limb sifir degil

    static int  mutlak_kars(const BigInt &a, const BigInt &b);
    void mutlak_topla(const BigInt &b);                   // |this| += |b|
    void mutlak_cikar(const BigInt &b);                   // |this| -= |b|, |this| >= |b|
    void duzelt();
};

// ikili operatorler, bilesik atamalardan uretiliyor: a degerle gelir, uzerine eklenir
inline BigInt operator+(BigInt a, const BigInt &b) { return a += b; }
inline BigInt operator-(BigInt a, const BigInt &b) { return a -= b; }
inline BigInt operator*(BigInt a, const BigInt &b) { return a *= b; }

inline BigInt operator""_b(const char *s) { return BigInt(std::string(s)); }   // 123456789012345678901234_b
```

Temsil Ders 12.2'dekinin aynısı: işaret ve `uint32_t` limb dizisi, en anlamsız limb önde. Tek fark, C'deki elle yönetilen `uint32_t *d; size_t n, kap;` üçlüsü yerine bir `std::vector<uint32_t>`. Bunun sonucu büyük: **BigInt hiçbir özel üye yazmıyor**. Yıkıcı, kopya ve taşıma, vektörün kendi üyelerinden üretiliyor. Ders 13.7'deki sıfırın kuralı.

İki değişmez var: baştaki limb hiçbir zaman sıfır değil (sıfır, boş vektör), ve sıfır hiçbir zaman negatif değil. İkincisi önemli: `-0` ile `0`'ın iki farklı temsili olsaydı, `==`'yi alan alan karşılaştırarak yazamazdık.

### Üye mi, serbest mi?

- **`+=`, `-=`, `*=` üye.** Sol tarafı değiştiriyorlar ve `*this`'i döndürüyorlar, Ders 13.4'teki zincirleme gibi. Sol taraf mutlaka bir `BigInt` olmalı.
- **`+`, `-`, `*` serbest.** Simetrik olmalılar. `a + 5` ve `5 + a` ikisi de çalışmalı. Üye olsaydı `5 + a`, `5.operator+(a)` demek olurdu ve `int`'in üyesi yok. Serbest fonksiyonda **iki** argüman da dönüştürülebiliyor: `5`, dönüştüren kurucu (`BigInt(long long)`, Ders 13.5) ile `BigInt`'e çevriliyor.
- **`<<` serbest ve `friend`.** Sol tarafı bir `std::ostream`, ve onun sınıfına üye ekleyemeyiz.

### `+`, `+=`'den üretiliyor

```cpp
inline BigInt operator+(BigInt a, const BigInt &b) { return a += b; }
```

Bütün iş `+=`'de. `+` yalnızca bir kopyaya ekleyip döndürüyor. İki inceliği var:

- **Sol argüman değerle.** Kopyayı zaten almamız gerekiyor (sonuç yeni bir nesne), ve değerle almak, çağıran bir **geçici** verdiğinde kopyanın yerine taşımayı mümkün kılıyor. `a + b + c`'de ilk `a + b`'nin sonucu geçici: ikinci `+`'ya kopyalanmadan taşınıyor ve `c` doğrudan onun üstüne ekleniyor.
- **Tutarlılık.** `a = a + b` ile `a += b` her zaman aynı sonucu veriyor, çünkü aynı kod.

---

## 3. Uygulama

```cpp
#include "bigint.hpp"
#include <algorithm>
#include <ostream>
#include <stdexcept>

void BigInt::duzelt() {
    while (!d_.empty() && d_.back() == 0) d_.pop_back();
    if (d_.empty()) negatif_ = false;
}

BigInt::BigInt(long long v) {
    negatif_ = v < 0;
    uint64_t m = negatif_ ? 0 - (uint64_t)v : (uint64_t)v;   // LLONG_MIN icin de dogru
    while (m) { d_.push_back((uint32_t)m); m >>= 32; }
}

BigInt::BigInt(const std::string &s) {
    size_t i = 0;
    bool eksi = false;
    if (i < s.size() && (s[i] == '-' || s[i] == '+')) eksi = s[i++] == '-';
    if (i == s.size()) throw std::invalid_argument("bos sayi");
    for (; i < s.size(); i++) {
        if (s[i] < '0' || s[i] > '9') throw std::invalid_argument("rakam degil: " + s);
        uint64_t elde = (uint64_t)(s[i] - '0');              // this = this * 10 + rakam
        for (auto &l : d_) { uint64_t t = (uint64_t)l * 10 + elde; l = (uint32_t)t; elde = t >> 32; }
        if (elde) d_.push_back((uint32_t)elde);
    }
    negatif_ = eksi;
    duzelt();
}

int BigInt::mutlak_kars(const BigInt &a, const BigInt &b) {
    if (a.d_.size() != b.d_.size()) return a.d_.size() < b.d_.size() ? -1 : 1;
    for (size_t i = a.d_.size(); i-- > 0;)
        if (a.d_[i] != b.d_[i]) return a.d_[i] < b.d_[i] ? -1 : 1;
    return 0;
}

void BigInt::mutlak_topla(const BigInt &b) {
    if (d_.size() < b.d_.size()) d_.resize(b.d_.size(), 0);
    uint64_t elde = 0;
    for (size_t i = 0; i < d_.size(); i++) {
        uint64_t t = (uint64_t)d_[i] + (i < b.d_.size() ? b.d_[i] : 0) + elde;
        d_[i] = (uint32_t)t; elde = t >> 32;
        if (!elde && i >= b.d_.size()) break;
    }
    if (elde) d_.push_back((uint32_t)elde);
}

void BigInt::mutlak_cikar(const BigInt &b) {
    int64_t odunc = 0;
    for (size_t i = 0; i < d_.size(); i++) {
        int64_t t = (int64_t)d_[i] - (i < b.d_.size() ? b.d_[i] : 0) - odunc;
        odunc = t < 0; d_[i] = (uint32_t)(t + (odunc << 32));
        if (!odunc && i >= b.d_.size()) break;
    }
    duzelt();
}

BigInt &BigInt::operator+=(const BigInt &b) {
    if (negatif_ == b.negatif_) { mutlak_topla(b); return *this; }
    if (mutlak_kars(*this, b) >= 0) { mutlak_cikar(b); return *this; }
    BigInt t = b; t.mutlak_cikar(*this); return *this = std::move(t);   // |b| > |this|: isaret b'nin
}
BigInt &BigInt::operator-=(const BigInt &b) { return *this += -b; }

BigInt &BigInt::operator*=(const BigInt &b) {                     // okul carpmasi (Ders 12.3)
    if (d_.empty() || b.d_.empty()) { d_.clear(); negatif_ = false; return *this; }
    std::vector<uint32_t> r(d_.size() + b.d_.size(), 0);
    for (size_t i = 0; i < d_.size(); i++) {
        uint64_t elde = 0;
        for (size_t j = 0; j < b.d_.size(); j++) {
            uint64_t t = (uint64_t)d_[i] * b.d_[j] + r[i + j] + elde;
            r[i + j] = (uint32_t)t; elde = t >> 32;
        }
        r[i + b.d_.size()] = (uint32_t)elde;
    }
    d_ = std::move(r);
    negatif_ = negatif_ != b.negatif_;
    duzelt();
    return *this;
}

BigInt BigInt::operator-() const { BigInt r = *this; if (!r.d_.empty()) r.negatif_ = !r.negatif_; return r; }

std::strong_ordering operator<=>(const BigInt &a, const BigInt &b) {
    if (a.negatif_ != b.negatif_) return a.negatif_ ? std::strong_ordering::less : std::strong_ordering::greater;
    int k = BigInt::mutlak_kars(a, b);
    if (a.negatif_) k = -k;
    return k < 0 ? std::strong_ordering::less : k > 0 ? std::strong_ordering::greater : std::strong_ordering::equal;
}

std::string BigInt::ondalik() const {
    if (d_.empty()) return "0";
    std::vector<uint32_t> t = d_;
    std::string s;
    while (!t.empty()) {                                   // 10^9'a bol, kalan 9 basamak (Ders 12.4)
        uint64_t kalan = 0;
        for (size_t i = t.size(); i-- > 0;) {
            uint64_t x = (kalan << 32) | t[i];
            t[i] = (uint32_t)(x / 1000000000u); kalan = x % 1000000000u;
        }
        while (!t.empty() && t.back() == 0) t.pop_back();
        for (int k = 0; k < 9; k++) { s.push_back(char('0' + kalan % 10)); kalan /= 10; }
    }
    while (s.size() > 1 && s.back() == '0') s.pop_back();
    if (negatif_) s.push_back('-');
    std::reverse(s.begin(), s.end());
    return s;
}

std::ostream &operator<<(std::ostream &os, const BigInt &x) { return os << x.ondalik(); }
```

Algoritmalar Faz 12'den tanıdık: elde zinciriyle toplama (12.2), okul çarpması (12.3), onluk tabana çevirmek için $10^9$'a tekrar tekrar bölme (12.4). İşaretli toplama, işaretsiz iki yardımcıya iniyor: işaretler aynıysa mutlak değerler toplanıyor, farklıysa büyükten küçük çıkarılıyor ve sonuç büyüğün işaretini alıyor.

Hatalı bir string için kurucu `throw` ediyor. İstisnaları Ders 13.14'te işleyeceğiz; şimdilik "kurucu başarısız oldu ve nesne hiç oluşmadı" demek yeterli (Ders 13.5, Alıştırma 4).

### Karşılaştırmalar: `==` ve `<=>`

C++20 öncesinde karşılaştırmalar için altı operatör yazmak gerekiyordu: `==`, `!=`, `<`, `<=`, `>`, `>=`. Şimdi iki tane:

- **`operator== = default`**: derleyici üyeleri bildirim sırasıyla karşılaştıran bir `==` üretiyor: önce `negatif_`, sonra `d_` (vektörün kendi `==`'si). Bu ancak temsil **kanonik** olduğu için doğru: aynı sayının iki farklı temsili olsaydı (`-0` ile `0`, ya da baştaki fazladan sıfır limb'ler), alan alan eşitlik sayısal eşitliği vermezdi. Değişmezler burada kendini ödüyor. `!=` kendiliğinden `==`'den türetiliyor.
- **`operator<=>`**, "uzay gemisi" operatörü: tek bir karşılaştırmada küçük, eşit ya da büyük olduğunu söylüyor (C'deki `strcmp` ya da Faz 12'deki `bn_kars` gibi). Derleyici `a < b`'yi `(a <=> b) < 0` olarak yeniden yazıyor, ve `>`, `<=`, `>=` için de aynısı. `<=>`'yi `= default` yapamadık: alan alan sıralama sayısal sıralama değil (`d_`'yi sözlük sırasıyla karşılaştırmak, en anlamsız limb'den başlardı).

### `<<` ve `std::cout`

`std::cout << "a = " << a << "\n"` şöyle okunuyor: `operator<<(operator<<(operator<<(std::cout, "a = "), a), "\n")`. Her `<<` akımın kendisini (`std::ostream &`) döndürüyor ve bir sonraki ona yazıyor: Ders 13.4'teki `*this` döndürerek zincirleme. Bit kaydırma operatörünün akım işlemi için "ödünç alınması" C++'ın en eski operatör aşırı yüklemelerinden biri. `operator<<`'u yazdığımızda `std::cout` bizim `BigInt`'imizi `int` gibi yazdırabiliyor. Çağrıyı bulmak için `std::` yazmamıza gerek kalmamasının nedeni de ADL (Ders 13.3).

`operator<<` `friend` ilan edildi ama aslında hiçbir özel üyeye dokunmuyor (yalnızca `ondalik()` çağırıyor). Arkadaş yapmak, onu sınıfın arayüzünün bir parçası olarak sınıfın içinde bildirmenin yaygın bir yolu.

### Kullanıcı tanımlı sabit

```cpp
inline BigInt operator""_b(const char *s) { return BigInt(std::string(s)); }
```

Bir sayı sabitinin sonuna `_b` yazınca derleyici bu fonksiyonu, **sabitin metniyle** çağırıyor. `123456789012345678901234567890_b`, `long long`'a sığmayan bir sayı, ama metin olarak hiçbir sorun yok. Standart kütüphanedeki `100ms`, `"abc"s` bu mekanizmayla yazılmış. (Alt çizgisiz adlar standarda ayrılmış.)

---

## 4. Kullanım

```cpp
#include <iostream>
#include "bigint.hpp"

static BigInt faktoriyel(int n) { BigInt r = 1; for (int i = 2; i <= n; i++) r *= i; return r; }

int main() {
    BigInt a = 123456789012345678901234567890_b, b = -987654321;
    std::cout << "a     = " << a << "\n"
              << "b     = " << b << "\n"
              << "a + b = " << a + b << "\n"
              << "a - b = " << a - b << "\n"
              << "a * b = " << a * b << "\n"
              << "a > b : " << (a > b) << ", -a < b : " << (-a < b) << ", a == a + 0 : " << (a == a + 0) << "\n";
    BigInt iki = 2, p = 1;
    for (int i = 0; i < 256; i++) p *= iki;
    std::cout << "2^256 = " << p << "\n";
    BigInt f = faktoriyel(100);
    std::cout << "100!  = " << f << "\n       (" << f.ondalik().size() << " basamak, " << f.limb_sayisi() << " limb)\n";
    BigInt x = 0, y = 1;
    for (int i = 0; i < 500; i++) { BigInt z = x + y; x = std::move(y); y = std::move(z); }
    std::cout << "fib(500) = " << x << "\n";
}
```

```
$ clang++ -std=c++20 -Wall -Wextra -O2 bigint.cpp demo.cpp -o demo && ./demo
a     = 123456789012345678901234567890
b     = -987654321
a + b = 123456789012345678900246913569
a - b = 123456789012345678902222222211
a * b = -121932631124828532112482853211126352690
a > b : 1, -a < b : 1, a == a + 0 : 1
2^256 = 115792089237316195423570985008687907853269984665640564039457584007913129639936
100!  = 93326215443944152681699238856266700490715968264381621468592963895217599993229915608941463976156518286253697920827223758251185210916864000000000000000000000000
       (158 basamak, 17 limb)
fib(500) = 139423224561697880139724382870407283950070256587697307264108962948325571622863290691557658876222521294125
```

`b = -987654321` dönüştüren kurucu, `a + 0` hem dönüştüren kurucu hem serbest `operator+`, `-a` tekli eksi, `r *= i` bir `int`'i `BigInt`'e çevirip çarpıyor. Fibonacci döngüsündeki `std::move`'lar, üç değişkenin dönüşümlü kaydırılmasında hiç kopya yapılmamasını sağlıyor. Sonuçlar Python'un tamsayılarıyla birebir aynı:

```
$ python3 -c "import math; a=123456789012345678901234567890; b=-987654321; print(a+b, a-b, a*b); print(2**256); print(math.factorial(100)) ..."
123456789012345678900246913569 123456789012345678902222222211 -121932631124828532112482853211126352690
115792089237316195423570985008687907853269984665640564039457584007913129639936
93326215443944152681699238856266700490715968264381621468592963895217599993229915608941463976156518286253697920827223758251185210916864000000000000000000000000
139423224561697880139724382870407283950070256587697307264108962948325571622863290691557658876222521294125
```

### Rastgele sınama

Birkaç örnek, işaret kombinasyonlarını ve limb sınırlarını sınamaya yetmez. Python'un keyfi büyüklükteki tamsayıları mükemmel bir kâhin (oracle):

```cpp
// sina.cpp: stdin'den "a b" ciftleri oku, a+b a-b a*b ve karsilastirmayi yaz
#include <iostream>
#include <string>
#include "bigint.hpp"
int main() {
    std::string sa, sb;
    while (std::cin >> sa >> sb) {
        BigInt a(sa), b(sb);
        std::cout << a + b << ' ' << a - b << ' ' << a * b << ' ' << (a < b) << ' ' << (a == b) << '\n';
    }
}
```

```python
# sina.py: rastgele ciftler uret, C++ sonuclarini Python'un tamsayilariyla karsilastir
import random, subprocess, sys
random.seed(13)
ciftler = []
for _ in range(20000):
    u = random.choice([0, 1, 5, 31, 32, 33, 64, 100, 300, 1000])
    a = random.getrandbits(u) * random.choice([-1, 1])
    b = random.choice([a, -a, a + 1, random.getrandbits(random.choice([0, 32, 64, 500]))]) * random.choice([-1, 1])
    ciftler.append((a, b))
girdi = "".join(f"{a} {b}\n" for a, b in ciftler)
cikti = subprocess.run([sys.argv[1]], input=girdi, capture_output=True, text=True).stdout.split("\n")
hata = 0
for (a, b), satir in zip(ciftler, cikti):
    beklenen = f"{a + b} {a - b} {a * b} {int(a < b)} {int(a == b)}"
    if satir != beklenen:
        hata += 1
        if hata <= 3: print("FARKLI:", a, b, satir)
print(f"{len(ciftler)} cift, {hata} hata")
```

```
$ clang++ -std=c++20 -O2 -g -fsanitize=address,undefined bigint.cpp sina.cpp -o sina && python3 sina.py ./sina
20000 cift, 0 hata
```

Bit uzunlukları bilinçli seçildi: 31, 32, 33 bit limb sınırının iki yanını, `b = a`, `b = -a` ve `b = a + 1` ise sonucun sıfır ya da tek limb olduğu, işaretin değiştiği durumları zorluyor. Sınama ASan ve UBSan altında çalıştı: hiçbir bellek ya da taşma hatası yok.

---

## 5. Makine düzeyinde

Operatörler gerçekten sıradan fonksiyonlar mı? Sembol tablosuna bakalım:

```
$ clang++ -std=c++20 -O2 -c bigint.cpp && nm bigint.o | ... | c++filt
__ZN6BigIntpLERKS_      BigInt::operator+=(BigInt const&)
__ZN6BigIntmIERKS_      BigInt::operator-=(BigInt const&)
__ZN6BigIntmLERKS_      BigInt::operator*=(BigInt const&)
__ZNK6BigIntngEv        BigInt::operator-() const
__ZssRK6BigIntS1_       operator<=>(BigInt const&, BigInt const&)
__ZlsRNSt3__113basic_ostreamIcNS_11char_traitsIcEEEERK6BigInt   operator<<(std::ostream&, BigInt const&)
__ZN6BigIntC1Ex         BigInt::BigInt(long long)
```

Itanium ABI, her operatöre iki harflik bir kod veriyor: `pL` (`+=`, "plus-assign"), `mI` (`-=`), `mL` (`*=`), `ng` (tekli eksi, "negate"), `ss` (`<=>`, "spaceship"), `ls` (`<<`, "left shift"), `pl` (`+`), `eq` (`==`). Geri kalanı Ders 13.3'teki gibi: `N6BigInt...E` sınıfın adı, `RKS_` "const referans, daha önce gördüğüm tipe (BigInt)". `operator+` listede yok: `inline` tanımlandığı ve her kullanımda satır içine alındığı için ayrı bir sembole gerek kalmadı.

Yani `a + b` ile `bn_topla(&r, &a, &b)` arasında makine düzeyinde fark yok. Operatör aşırı yükleme tamamen bir **sözdizimi** özelliği: maliyeti sıfır, ve okunabilirliğe katkısı büyük.

---

## 6. Ne zaman aşırı yüklememeli

Operatör aşırı yüklemenin kötü bir şöhreti var, ve hak edilmiş. Kurallar:

- **Okuyanın beklediğini yap.** `+` toplama gibi davranmalı: değişmeli olmasa bile (string birleştirme) argümanlarını değiştirmemeli. Bir `operator+` yazıp içinde bir dosyaya yazmak, ya da `*` ile "nokta çarpımı" mı "çapraz çarpım" mı belirsiz bırakmak kötü.
- **`&&`, `||` ve `,`'u aşırı yükleme.** Yerleşik `&&` kısa devre yapıyor: sol taraf yanlışsa sağı hiç hesaplanmıyor. Aşırı yüklenmiş `operator&&` sıradan bir fonksiyon, ve fonksiyon çağrılmadan önce **iki** argüman da hesaplanıyor. `p && p->x` gibi kalıplar sessizce bozulur.
- **Tekli `&`'i aşırı yükleme.** Nesnenin adresini almayı imkânsız hale getirir (`std::addressof` bu yüzden var).
- **Tutarlı aileler yaz.** `+` varsa `+=` de olsun, `==` varsa `!=` de (C++20'de kendiliğinden), `<` varsa diğer üçü de (`<=>` ile kendiliğinden).

Operatörlerin en çok işe yaradığı yer matematiksel tipler: büyük tamsayılar, kesirler, karmaşık sayılar, vektörler, matrisler, polinomlar. Faz 12'nin bütün tipleri bu listede. Faz 19'da matematik tabanlı kod üreticileri yazarken, sembolik ifadeler için `+` ve `*`'ı aşırı yüklemek ifade ağacı kurmanın en doğal yolu olacak (Ders 13.30'da bir ön gösterim).

---

## Alıştırmalar

**1** – `BigInt`'e `/=` ve `%=` ekle (Ders 12.4'teki Algoritma D, ya da önce bölen tek limb'ken basit bölme). C'nin kuralı: bölüm sıfıra doğru, kalanın işareti bölünenin. Python'un `//` ve `%`'i farklı davranıyor: sınama betiğini buna göre düzenle.

**2** – `a * b`'yi Ders 12.3'teki Karatsuba ile hızlandır (limb sayısı 32'den büyükse). 100000! hesaplarken süreyi ölç. Hangi limb sayısında okul çarpmasından hızlı oluyor?

**3** – `BigInt`'e `explicit operator bool() const` ekle (sıfır değilse doğru). `if (x)` çalışıyor mu? `int n = x;`? `x + true`? `explicit` olmasaydı ne olurdu?

**4** – `std::hash<BigInt>` özelleştirmesi yazıp `std::unordered_set<BigInt>` kullan (Ders 13.22). Faz 8'deki hash fonksiyonlarından hangisini seçerdin?

**5** – `++` için iki biçim var: `++x` (önek) ve `x++` (sonek). İkisini de yaz. Sonek biçimi neden bir `int` parametre alıyor? Hangisi daha pahalı, neden?

<details>
<summary>Cevaplar</summary>

**1** – Tek limb bölen için: en anlamlı limb'den başlayıp `(kalan << 32 | d[i]) / b` (`ondalik()`'teki döngü). Genel durum için Algoritma D. İşaret: bölümün işareti `a.neg != b.neg`, kalanın işareti `a`'nınki. Python'da `a // b` eksi sonsuza doğru yuvarlıyor; C kuralını Python'da `int(a / b)` ile değil (kayan nokta!), `q = abs(a) // abs(b) * (1 if (a < 0) == (b < 0) else -1)` ve `r = a - q * b` ile hesapla.

**2** – Ölçüm senin. Ders 12.3'te C sürümünde eşik birkaç düzine limb civarındaydı. `std::vector`'ın her ara sonuç için ayırma yapması eşiği yukarı itebilir: ara tamponlar için bir kez ayrılan bir çalışma alanı kullanmak (Ders 8.21) yardım eder.

**3** – `if (x)` çalışıyor: `if`, `while`, `!`, `&&` gibi "bağlamsal bool dönüşümü" yerlerinde `explicit` dönüşüm de kullanılıyor. `int n = x;` ve `x + true` derlenmiyor. `explicit` olmasaydı, `bool` sessizce `int`'e yükselebildiği için `int n = x;` 0 ya da 1 olur, `x + true` ise... `BigInt + bool`, `bool`'un `long long`'a ve oradan `BigInt`'e dönüşmesiyle mi, yoksa `x`'in `bool`'a ve `true`'nun `int`'e dönüşmesiyle mi olacak? Belirsizlik hatası. C++98'de bu sorun "safe bool idiom" adlı bir hileyle çözülüyordu; C++11'in `explicit operator bool` hepsinin yerini aldı.

**4** – `template <> struct std::hash<BigInt> { size_t operator()(const BigInt &x) const noexcept { ... } };`. Limb'leri bir hash fonksiyonuna (Ders 8.13'teki FNV-1a ya da limb'leri karıştıran bir çarpma/kaydırma) besle; işareti de kat. Eşit sayılar eşit hash vermeli: kanonik temsil burada da işe yarıyor.

**5** – `BigInt &operator++() { return *this += 1; }` ve `BigInt operator++(int) { BigInt eski = *this; ++*this; return eski; }`. `int` parametre, iki fonksiyonun bozulmuş adlarını (ve aşırı yükleme seçimini) ayırmak için kullanılan bir işaret: değeri yok. Sonek biçimi, eski değeri döndürmek için bir **kopya** yapmak zorunda: `BigInt` için bir vektör ayırma. Döngülerde `++i` yazma alışkanlığının kaynağı bu (yerleşik `int` için derleyici farkı zaten siliyor).

</details>

---

## Kaynaklar

- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 6.4 ("Operator Overloading") ve 6.5 (kullanıcı tanımlı sabitler).
- Scott Meyers, *Effective C++* (3. baskı), Madde 10 ("Have assignment operators return a reference to *this"), 24 ("Declare non-member functions when type conversions should apply to all parameters").
- Scott Meyers, *More Effective C++*, Madde 6 (önek ve sonek `++`), 7 ("Never overload &&, ||, or ,"), 22 (`op=` ile `op` ilişkisi).
- Herb Sutter, Jens Maurer, Walter E. Brown, "Consistent comparison", WG21 P0515, 2017 (`<=>`'nin tasarımı).
- "Itanium C++ ABI", §5.1.5.1 (operatör adlarının kodlanması: `pl`, `pL`, `ss`, `ls` ...).

**Sıradaki ders:** Kalıtım. Temel ve türetilmiş sınıf, `protected`, türetilmiş nesnenin bellekteki düzeni ve Ders 13.2'deki elle yazılmış struct gömmenin C++'taki karşılığı.
