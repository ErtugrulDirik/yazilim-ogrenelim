---
title: "18.20 C++ ile iç DSL"
description: "Kod üretimini konak dilin derleyicisine yaptırmak: ifade şablonlarında a + b * c + a'nın hesap yapmayıp tipinde bir ifade ağacı taşıması, CRTP, atamada tek döngü ve geçici vektörsüz hesap; naif işleç aşırı yüklemesine karşı 2,7 kat; derleyicinin gösterdiği ağaç tipi; constexpr ile derleme zamanında CRC-32 tablosu, static_assert ile doğrulama, dizgilerle switch ve derleyicinin son tersine çevirmeyi sabitlere katması; iç DSL'in sınırları ve hata mesajları."
---

Bu fazda kod üretmek için hep **ayrı bir araç** yazdık: bir ayrıştırıcı, bir üretici, bir derleme adımı. Ders 18.2'de iç DSL'lerin başka bir yol sunduğunu gördük: konak dilin içinde kalmak. C++'ta bu yol daha da ileri gidiyor: şablonlar ve `constexpr` ile **C++ derleyicisinin kendisi** bir kod üreticisi oluyor. Programcı alan ifadelerini sıradan C++ olarak yazıyor; derleyici onları derleme zamanında çözümlüyor, dönüştürüyor ve optimize edilmiş makine koduna çeviriyor. Eigen (doğrusal cebir), Blaze, Boost.Spirit (ayrıştırıcılar), `std::format` ve `fmt` (biçim dizgilerini derleme zamanında denetliyor) bu yöntemle yazılmış.

---

## 1. Problem: geçici nesneler

Vektörler için `+` ve `*` işleçlerini aşırı yüklemek (Faz 13) doğal bir iç DSL: `d = a + b * c + a`. Naif uygulama:

```cpp
// ---- naif: her islem gecici bir vektor uretir
struct NVektor {
    std::vector<float> v;
    explicit NVektor(size_t n) : v(n) {}
    float operator[](size_t i) const { return v[i]; }
};
static NVektor operator+(const NVektor &a, const NVektor &b) { NVektor r(a.v.size()); for (size_t i = 0; i < r.v.size(); i++) r.v[i] = a[i] + b[i]; return r; }
static NVektor operator*(const NVektor &a, const NVektor &b) { NVektor r(a.v.size()); for (size_t i = 0; i < r.v.size(); i++) r.v[i] = a[i] * b[i]; return r; }
```

`a + b * c + a` üç işlem, dolayısıyla üç **geçici vektör**: önce `b * c` için bir milyon elemanlık bir vektör ayrılıp dolduruluyor, sonra `a + (geçici)` için ikincisi, sonra üçüncüsü. Üç döngü, üç bellek ayırma, her eleman belleğe yazılıp tekrar okunuyor. Elle yazılmış C ise tek bir döngü olurdu: `for (i) d[i] = a[i] + b[i] * c[i] + a[i];`. Ders 18.16'daki DSL'in yaptığı da buydu.

## 2. İfade şablonları

Todd Veldhuizen'in 1995'teki fikri: işleçler **hesap yapmasın**, yalnızca ne hesaplanacağını kaydeden küçük bir nesne döndürsün; hesap ancak sonuç bir vektöre atanınca, tek bir döngüde yapılsın. Hile, kaydın bir **tip** olması:

```cpp
// ---- ifade sablonlari: islecler hesaplamaz, bir dugum tipi dondurur
template <typename T> struct Ifade {                      // CRTP: her dugum kendi tipini bilir
    float operator[](size_t i) const { return static_cast<const T &>(*this)[i]; }
};
template <typename A, typename B> struct Topla : Ifade<Topla<A, B>> {
    const A &a; const B &b;
    Topla(const A &a, const B &b) : a(a), b(b) {}
    float operator[](size_t i) const { return a[i] + b[i]; }
};
template <typename A, typename B> struct Carp : Ifade<Carp<A, B>> {
    const A &a; const B &b;
    Carp(const A &a, const B &b) : a(a), b(b) {}
    float operator[](size_t i) const { return a[i] * b[i]; }
};
struct Vektor : Ifade<Vektor> {
    std::vector<float> v;
    explicit Vektor(size_t n) : v(n) {}
    float operator[](size_t i) const { return v[i]; }
    template <typename T> Vektor &operator=(const Ifade<T> &e) {   // tek dongu: agac her eleman icin acilir
        for (size_t i = 0; i < v.size(); i++) v[i] = e[i];
        return *this;
    }
};
template <typename A, typename B> Topla<A, B> operator+(const Ifade<A> &a, const Ifade<B> &b) {
    return Topla<A, B>(static_cast<const A &>(a), static_cast<const B &>(b));
}
template <typename A, typename B> Carp<A, B> operator*(const Ifade<A> &a, const Ifade<B> &b) {
    return Carp<A, B>(static_cast<const A &>(a), static_cast<const B &>(b));
}

// derleyicinin "uretip" adini koydugu tip: ifadenin agaci
template <typename T> void tip_yaz(const T &) { std::puts(__PRETTY_FUNCTION__); }
```

- `Topla<A, B>` ve `Carp<A, B>` iki işlenene **başvuru** tutan küçük yapılar; `operator[]` yalnızca o elemanı hesaplıyor.
- `Ifade<T>` taban sınıfı CRTP (curiously recurring template pattern): her düğüm kendi tipini taban sınıfa şablon argümanı olarak veriyor, böylece `operator[]` sanal fonksiyon olmadan doğru düğüme gidiyor.
- `Vektor::operator=` bir `Ifade<T>` alıyor ve **tek bir döngüde** `e[i]`'yi her eleman için hesaplıyor. `e[i]` çağrısı ağaç boyunca iniyor; ama ağacın şekli bir **tip** olduğu için derleyici bütün çağrıları satır içine alıp tek bir ifadeye indiriyor.

`a + b * c + a`'nın tipi derleyicinin kendisinin gösterdiği haliyle:

```text
void tip_yaz(const T &) [T = Topla<Topla<Vektor, Carp<Vektor, Vektor>>, Vektor>]
```

`Topla<Topla<Vektor, Carp<Vektor, Vektor>>, Vektor>`: ifadenin ayrıştırma ağacı (Faz 15), C++'ın tip sistemi içinde. C++ derleyicisi burada hem DSL'in ayrıştırıcısı (işleç önceliği C++'tan geliyor) hem de üreticisi (şablon örnekleme, satır içi alma ve optimizasyon).

```text
$ clang++ -std=c++20 -O2 ifade_sablon.cpp && ./a.out
fark: 0 eleman; eleman basina naif 0.46 ns, ifade sablonu 0.17 ns (2.7 kat)
```

Aynı sonuç, 2,7 kat hızlı (bir milyon elemanlı vektörler; beş ölçümün en iyisi). Fark, geçici vektörlerin bellek ayırma ve bellek trafiğinden geliyor: ifade şablonu sürümü her elemanı bir kez okuyup bir kez yazıyor. Eigen'in bir matris ifadesini (`D = A * B + C`) tek bir döngüde ve gerekirse SIMD ile hesaplaması aynı yöntemle.

Bedelleri de gerçek:

- **Başvuruların ömrü.** `auto e = a + b * c;` yazmak bir vektör değil, geçici nesnelere başvurular tutan bir ifade nesnesi saklar; `b * c`'nin düğümü ifadenin sonunda yok olur ve `e` sarkan başvurular taşır (Faz 13'teki sarkan başvuru hatası). Eigen'in belgelerinde "`auto` ile Eigen ifadesi saklamayın" diye özel bir uyarı var.
- **Hata mesajları.** Bir tip hatası, bu iç içe şablon tiplerinin tamamını içeren mesajlar üretir (Ders 17.13).
- **Derleme süresi.** Her farklı ifade şekli yeni şablon örneklemeleri demek.

## 3. `constexpr`: derleyicide çalışan kod

C++11'den beri `constexpr` fonksiyonlar derleme zamanında çalıştırılabiliyor; C++20 ile döngüler, diziler ve yerel değişkenler serbestçe kullanılabiliyor. Bu, derleyicinin içinde çalışan bir **yorumlayıcı** demek: bir tabloyu ayrı bir üretici yazmadan, kaynak kodun içinde hesaplatmak mümkün.

```cpp
// derleme_zamani.cpp: constexpr ile derleme zamaninda kod/veri uretimi (Ders 18.20)
#include <array>
#include <cstdint>
#include <cstdio>

// ---- CRC-32 tablosu: program calismadan, derleyicinin icinde hesaplanir
constexpr std::array<uint32_t, 256> crc_tablosu() {
    std::array<uint32_t, 256> t{};
    for (uint32_t i = 0; i < 256; i++) {
        uint32_t c = i;
        for (int k = 0; k < 8; k++) c = c & 1 ? 0xEDB88320u ^ (c >> 1) : c >> 1;
        t[i] = c;
    }
    return t;
}
constexpr auto TABLO = crc_tablosu();
constexpr uint32_t crc32(const char *s, size_t n) {
    uint32_t c = 0xFFFFFFFFu;
    for (size_t i = 0; i < n; i++) c = TABLO[(c ^ (uint8_t)s[i]) & 0xFF] ^ (c >> 8);
    return c ^ 0xFFFFFFFFu;
}
// derleme zamaninda dogrulama: bilinen deger yanlissa program derlenmez
static_assert(crc32("123456789", 9) == 0xCBF43926u, "CRC-32 kontrol degeri");

// ---- dize anahtarli switch: case etiketleri derleme zamaninda hesaplanan ozetler
constexpr uint32_t operator""_crc(const char *s, size_t n) { return crc32(s, n); }
__attribute__((noinline)) static int komut(const char *s, size_t n) {
    switch (crc32(s, n)) {
    case "baslat"_crc: return 1;
    case "durdur"_crc: return 2;
    case "durum"_crc:  return 3;
    default:           return 0;
    }
}

int main() {
    std::printf("TABLO[1] = 0x%08X, crc32(\"123456789\") = 0x%08X\n", TABLO[1], crc32("123456789", 9));
    const char *k[] = {"durdur", "durum", "yok"};
    for (const char *s : k) std::printf("komut(\"%s\") = %d\n", s, komut(s, __builtin_strlen(s)));
}
```

- `crc_tablosu()` 256 girişlik CRC-32 tablosunu bir döngüyle hesaplıyor; `constexpr auto TABLO = ...` derleyiciyi bunu derleme zamanında yapmaya zorluyor. Programda bu döngü yok; yalnızca tablonun kendisi veri bölümünde.
- `static_assert(crc32("123456789", 9) == 0xCBF43926u)`: CRC-32'nin standart kontrol değeri. Tablo ya da algoritma yanlış olsaydı program **derlenmezdi**; bir testin derleme zamanına taşınması.
- `"baslat"_crc` bir kullanıcı tanımlı sabit (user-defined literal): bir dizginin CRC'sini derleme zamanında hesaplıyor; `switch`'in `case` etiketleri sabit olmak zorunda olduğu için bu ancak `constexpr` ile mümkün. Dizgilerle `switch` yazmanın (C ve C++'ta doğrudan olmayan) bir yolu.

```text
$ ./derleme_zamani
TABLO[1] = 0x77073096, crc32("123456789") = 0xCBF43926
komut("durdur") = 2
komut("durum") = 3
komut("yok") = 0
```

`komut` fonksiyonunun makine kodu:

```text
$ clang++ -std=c++20 -O2 -S derleme_zamani.cpp
__ZL5komutPKcm:                         ; @_ZL5komutPKcm
	cbz	x1, LBB1_7
	mov	w8, #-1                         ; =0xffffffff
	adrp	x9, __ZL5TABLO@PAGE
	add	x9, x9, __ZL5TABLO@PAGEOFF
LBB1_2:                                 ; =>This Inner Loop Header: Depth=1
	ldrb	w10, [x0], #1
	eor	w10, w10, w8
	and	x10, x10, #0xff
	ldr	w10, [x9, x10, lsl #2]
	eor	w8, w10, w8, lsr #8
	subs	x1, x1, #1
	b.ne	LBB1_2
	mov	w9, #42409                      ; =0xa5a9
	movk	w9, #16304, lsl #16
	cmp	w8, w9
	b.eq	LBB1_9
	mov	w9, #31749                      ; =0x7c05
	movk	w9, #48282, lsl #16
	cmp	w8, w9
	b.eq	LBB1_8
	mov	w9, #60135                      ; =0xeae7
	movk	w9, #36545, lsl #16
	cmp	w8, w9
	b.ne	LBB1_7
	mov	w0, #2                          ; =0x2
	ret
LBB1_7:
	mov	w0, #0                          ; =0x0
	ret
```

Döngü, çalışma zamanında hesaplanması gereken tek şey: girdinin CRC'si. `case` etiketleri üç sabit: `0x3FB0A5A9`, `0xBC9A7C05`, `0x8EC1EAE7`. Bunlar `durum`, `baslat`, `durdur`'un CRC'lerinin **tersleri** (`~0xC04F5A56 = 0x3FB0A5A9`): derleyici `crc32`'nin son satırındaki `c ^ 0xFFFFFFFF`'yi girdi tarafında yapmak yerine üç sabite katladı ve karşılaştırmayı tersine çevrilmemiş değerle yaptı. Bir kod üreticisinin yapacağı bir optimizasyonu, derleyici `constexpr` sayesinde kendisi yaptı.

(Dikkat: farklı dizgilerin CRC'leri çakışabilir; çakışırsa derleyici "duplicate case value" hatası verir, ama girdi tarafında bir çakışma, `komut`'un yanlış bir komutu tanıması demek. Gerçek bir uygulamada CRC eşleşmesinden sonra dizginin kendisi karşılaştırılmalı.)

## 4. İç ve dış, yeniden

| | Dış DSL + üretici (bu faz) | C++ iç DSL (şablonlar, `constexpr`) |
| --- | --- | --- |
| Sözdizimi | serbest | C++'ın içinde: işleçler, fonksiyonlar, sabitler |
| Üretim zamanı | ayrı bir adım | C++ derlemesinin içinde |
| Çıktıyı görmek | üretilen C okunabilir | ancak assembly'de |
| Hata mesajları | DSL'in kavramlarıyla | şablon örnekleme zincirleri |
| Hedef dil | C (ya da herhangi bir dil) | yalnızca C++ |
| Analiz | modelin tamamı üzerinde | şablon metaprogramlamayla, sınırlı |
| Derleme süresi | üretici hızlı, C derlemesi ayrı | ağır şablonlarda uzun |

Ders 18.16'daki `cekirdek` DSL'i ile bu dersteki ifade şablonları aynı işi yapıyor: vektör ifadelerini geçicisiz tek bir döngüye çevirmek. İfade şablonları C++ programcısı için daha az sürtünmeli (yeni araç yok); dış DSL ise indirgemelerdeki toplama sırası serbestliği (Ders 18.16) gibi kendi anlamını tanımlayabiliyor ve C ya da başka bir hedef için üretebiliyor.

---

## Alıştırmalar

**1** – `Vektor` sınıfına `operator*(float, const Ifade<T>&)` (skalerle çarpım) eklemek için hangi düğüm tipi gerekir? Skaler bir başvuru olarak mı, değer olarak mı saklanmalı?

**2** – `auto e = a + b * c; Vektor d(N); d = e;` neden tanımsız davranış olabilir? Hangi düğüm hangi nesneye sarkan bir başvuru tutuyor?

**3** – `crc_tablosu`'nu `constexpr` yerine `consteval` yapmanın farkı ne?

**4** – Bu dersteki ifade şablonları `d = d + a` (sonuç bir işlenenle aynı) için doğru çalışır mı? `d = a + d[...]` gibi kaydırılmış bir erişim olsaydı?

<details>
<summary>Cevaplar</summary>

**1** – `SkalerCarp<T>` gibi bir düğüm: bir `float` ve bir ifade. Skaler **değer olarak** saklanmalı: `2.0f * a` gibi bir ifadede `2.0f` geçici bir nesne; başvuruyla saklanırsa ifadenin sonunda ölür. Eigen da skalerleri değerle saklıyor.

**2** – `b * c` bir `Carp<Vektor, Vektor>` geçicisi; `a + (b * c)` ise `Topla<Vektor, Carp<...>>` ve ikinci işleneni `Carp` geçicisine bir **başvuru** olarak tutuyor. Tam ifadenin sonunda `Carp` geçicisi yok oluyor; `e` artık var olmayan bir nesneye başvuruyor. `d = e;` o başvuruyu okuyor: tanımsız davranış. (Bu derste `Topla` ve `Carp` işlenenleri `const A &` olarak tutuyor; Eigen, iç düğümleri değerle ve yalnızca yaprak vektörleri başvuruyla tutarak bu sorunu azaltıyor.)

**3** – `constexpr` bir fonksiyon hem derleme hem çalışma zamanında çağrılabilir; `consteval` ("immediate function") **yalnızca** derleme zamanında çağrılabilir, çalışma zamanında çağrılmaya çalışılırsa derleme hatası olur. Tablo üretimi gibi işlerde `consteval` niyeti açık eder ve yanlışlıkla çalışma zamanına kaymasını önler.

**4** – `d = d + a` doğru çalışır: her eleman yalnızca kendi indisindeki `d[i]`'yi okuyup aynı indise yazıyor. Kaydırılmış bir erişimde (`d[i]`'yi hesaplarken `d[i-1]` okunuyorsa) tek döngü, önceki elemanların **yeni** değerlerini okur; naif sürüm ise geçici bir vektöre yazıp sonra kopyaladığı için eski değerleri okur. Sonuçlar farklılaşır: örtüşme (aliasing) sorunu (Ders 11.5, 16.20). Eigen bunu `noalias()` ile kullanıcıya bırakıyor.

</details>

---

## Kaynaklar

- Todd L. Veldhuizen, "Expression Templates", *C++ Report* 7(5), 1995.
- Gaël Guennebaud, Benoît Jacob ve diğerleri, Eigen belgeleri, "Lazy Evaluation and Aliasing" ve "C++11 and the auto keyword".
- Krzysztof Czarnecki ve Ulrich W. Eisenecker, *Generative Programming*, Addison-Wesley, 2000, Bölüm 10 (statik metaprogramlama).
- Bjarne Stroustrup, *A Tour of C++*, 3. baskı, 2022, Bölüm 7 ve 1.6 (`constexpr`, `consteval`).
- Victor Zverovich, {fmt} kütüphanesi belgeleri (derleme zamanında biçim dizgisi denetimi).

**Sıradaki ders:** C ön işlemcisiyle üretim. X-makrolarla tek kaynaktan `enum`, ad tablosu, `switch` ve yapı üretmek; ön işlemcinin sınırları.
