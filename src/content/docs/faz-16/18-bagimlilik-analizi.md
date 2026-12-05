---
title: "16.18 Bağımlılık analizi"
description: "İki bellek erişiminin sırasının değiştirilip değiştirilemeyeceği: akış, karşı, çıktı ve girdi bağımlılıkları; döngü taşımalı bağımlılıklar, uzaklık ve yön vektörleri; afin indisler ve bağımlılığın bir tamsayı denklemi olması; Faz 6'daki doğrusal Diophantus denklemlerinden GCD testi; sınırları ve yönleri hesaba katan Banerjee testi; yedi örnekte iki testin ve kaba kuvvet tam testin karşılaştırılması; döngü değiştirme ve paralellik için yön vektörlerinin okunması; Clang'ın vektörleştiricisinin aynı kararları."
---

Ders 16.17'deki dönüşümlerin hepsi aynı soruya takıldı: iki turun sırasını değiştirebilir miyiz? Cevap, iki turun **aynı bellek konumuna** erişip erişmediğine bağlı. Skaler değişkenler için bu soruyu SSA cevaplıyordu: ud zincirleri açık. Diziler için durum farklı: `A[i]` ve `A[j]` aynı eleman mı, `i` ve `j`'nin değerlerine bağlı. Bu derste dizi indislerinin, döngü sayaçlarının doğrusal fonksiyonları olduğu durumda bu soruyu cevaplayan klasik testleri yazıyoruz. Kaynak Faz 6'nın tamsayı lineer cebiri.

---

## 1. Bağımlılık türleri

İki komut *S*₁ ve *S*₂ aynı konuma erişiyor ve *S*₁ önce çalışıyorsa:

| *S*₁ | *S*₂ | Ad | Örnek |
| --- | --- | --- | --- |
| yazar | okur | **akış** (flow, gerçek) | `x = ...; ... = x` |
| okur | yazar | **karşı** (anti) | `... = x; x = ...` |
| yazar | yazar | **çıktı** (output) | `x = ...; x = ...` |
| okur | okur | girdi | sıra önemsiz |

Akış bağımlılığı gerçek bir veri akışı: değer *S*₁'den *S*₂'ye geçiyor. Karşı ve çıktı bağımlılıkları ise yalnızca **aynı adın** yeniden kullanılmasından doğuyor; yeniden adlandırarak (yeni bir değişken, yeni bir dizi) ortadan kaldırılabilirler. SSA'nın skaler değişkenler için yaptığı tam olarak bu: her tanıma yeni bir ad vererek karşı ve çıktı bağımlılıklarını yok ediyor.

Bir döngüde bağımlılık aynı turun içinde olabilir ya da bir turdan başka bir tura **taşınabilir** (loop-carried): `A[i] = A[i-1] + 1`'de *i*'inci tur, (*i*−1)'inci turun yazdığını okuyor. Turların sırasını değiştiren her dönüşüm (değiştirme, paralel çalıştırma, vektörleştirme) yalnızca taşınan bağımlılıklarla ilgileniyor.

## 2. Uzaklık ve yön

İç içe *d* döngüde bir tur, sayaçlarının vektörüyle (*i*₁, ..., *i*_d) adlandırılıyor ve turlar **sözlük sırasıyla** çalışıyor: (1, 5) (2, 0)'dan önce. *S*₁ (*i*) turunda yazıyor, *S*₂ (*j*) turunda aynı elemanı okuyorsa:

- **Uzaklık vektörü:** *j* − *i*. `A[i][j] = A[i-1][j+1]` için (1, −1).
- **Yön vektörü:** her bileşenin işareti: `<` (sonraki turda), `=` (aynı turda), `>` (önceki turda). (1, −1) → (<, >).

Bir bağımlılıkta kaynak hedeften önce çalıştığı için uzaklık vektörü her zaman sözlük sırasında **pozitif**: ilk sıfır olmayan bileşeni pozitif. Bir dönüşüm, bir bağımlılığın uzaklık vektörünü negatife çeviriyorsa geçersiz: hedef kaynaktan önce çalışmış olurdu. Örnekler:

- **Döngü değiştirme** bileşenlerin yerini değiştirir. (1, −1) → (−1, 1): negatif. `A[i][j] = A[i-1][j+1]`'de değiştirme **geçersiz**. (0, 1) → (1, 0): pozitif kalır, geçerli.
- **Paralel çalıştırma**: dış döngü ancak hiçbir bağımlılık dış döngüde taşınmıyorsa (ilk bileşen her bağımlılıkta 0) paralel çalıştırılabilir.
- **Vektörleştirme** (Ders 16.19): bir döngü *VF* turunu birlikte çalıştırıyor; uzaklığı *VF*'den küçük bir akış bağımlılığı olmamalı.

## 3. Bağımlılık bir denklem

İndisler döngü sayaçlarının **afin** fonksiyonlarıysa (*a*₀ + *a*₁ *i*₁ + ... sabit katsayılarla), *S*₁'in (*i*) turundaki yazması ile *S*₂'nin (*i'*) turundaki okuması aynı elemana iniyorsa:

$$a_0 + \sum_k a_k i_k = b_0 + \sum_k b_k i'_k$$

Bağımlılık, bu denklemin döngü sınırları içinde **tamsayı** bir çözümü olması. Bu, Faz 6'da gördüğümüz tamsayı lineer programlamanın bir örneği ve genel olarak NP-tam; derleyiciler bu yüzden hızlı ama **sağduyulu** testler kullanıyor: "bağımsız" dediklerinde kesin, "bağımlılık olabilir" dediklerinde belki yanılıyorlar (Ders 14.11'deki doğru yönde yanılma).

```cpp
/* bagimlilik.cpp: dongu yuvalarinda veri bagimliligi testleri (Ders 16.18).
   Her dizi indisi dongu sayaclarinin dogrusal (afin) bir fonksiyonu: c0 + c1*i1 + c2*i2 + ...
   Bir yazma A[f(i)] ile bir erisim A[g(i')] arasinda bagimlilik: f(i) = g(i') olan iki yineleme.
   GCD testi: tamsayi cozumun varligi (sinirlari bilmez).
   Banerjee testi: sinirlar ve yon (<, =, >) icinde f - g'nin 0'i alip alamayacagi (gercel gevsetme).
   Tam test: kucuk sinirlarda butun yineleme ciftlerini dene. */
#include <algorithm>
#include <cstdio>
#include <numeric>
#include <string>
#include <vector>

struct Afin { long c0; std::vector<long> c; };          /* c0 + sum c[k] * i_k */
struct Erisim { std::vector<Afin> indis; };              /* her boyut icin bir afin ifade */
struct Ornek {
    const char *kod;
    int derinlik;
    std::vector<std::pair<long, long>> sinir;            /* her sayac icin [alt, ust] */
    Erisim yazma, okuma;
};

/* ---- GCD testi: sum a_k i_k - sum b_k i'_k = b0 - a0 tamsayi cozumu ancak gcd(a, b) | (b0 - a0) ise ---- */
static bool gcd_bagimsiz(const Afin &f, const Afin &g) {
    long d = 0;
    for (long x : f.c) d = std::gcd(d, x);
    for (long x : g.c) d = std::gcd(d, x);
    long sag = g.c0 - f.c0;
    if (d == 0) return sag != 0;
    return sag % d != 0;
}

/* ---- Banerjee: h = f(i) - g(i') fonksiyonunun, yon kisitlari altindaki en kucuk ve en buyuk degeri.
   Her duzeyin terimi a*i - b*i' ayri ayri sinirlanir; dogrusal bir fonksiyonun bir cokgendeki uc
   degerleri koselerdedir. yon: '<' (i < i'), '=' , '>' , '*' (kisit yok). ---- */
static void terim_sinir(long a, long b, long L, long U, char yon, double &en_az, double &en_cok) {
    std::vector<std::pair<long, long>> kose;
    if (yon == '*') kose = {{L, L}, {L, U}, {U, L}, {U, U}};
    else if (yon == '=') kose = {{L, L}, {U, U}};
    else if (yon == '<') { if (L + 1 > U) { en_az = 1e18; en_cok = -1e18; return; } kose = {{L, L + 1}, {L, U}, {U - 1, U}}; }
    else { if (L + 1 > U) { en_az = 1e18; en_cok = -1e18; return; } kose = {{L + 1, L}, {U, L}, {U, U - 1}}; }
    en_az = 1e18; en_cok = -1e18;
    for (auto [i, j] : kose) { double v = (double)a * i - (double)b * j; en_az = std::min(en_az, v); en_cok = std::max(en_cok, v); }
}
static bool banerjee_bagimsiz(const Afin &f, const Afin &g, const Ornek &o, const std::string &yon) {
    double az = (double)(f.c0 - g.c0), cok = az;
    for (int k = 0; k < o.derinlik; k++) {
        double a, b;
        terim_sinir(f.c[k], g.c[k], o.sinir[k].first, o.sinir[k].second, yon[k], a, b);
        if (a > b) return true;                          /* bu yon bu sinirlarda imkansiz */
        az += a; cok += b;
    }
    return az > 0 || cok < 0;                            /* 0 araliga girmiyor */
}

static long deger(const Afin &f, const std::vector<long> &i) {
    long v = f.c0;
    for (size_t k = 0; k < i.size(); k++) v += f.c[k] * i[k];
    return v;
}

int main() {
    std::vector<Ornek> ornekler = {
        {"for i: A[i] = A[i-1] + 1", 1, {{1, 10}}, {{{0, {1}}}}, {{{-1, {1}}}}},
        {"for i: A[2i] = A[2i+1]", 1, {{0, 10}}, {{{0, {2}}}}, {{{1, {2}}}}},
        {"for i in 0..9: A[i] = A[i+20]", 1, {{0, 9}}, {{{0, {1}}}}, {{{20, {1}}}}},
        {"for i in 0..10: A[i] = A[10-i]", 1, {{0, 10}}, {{{0, {1}}}}, {{{10, {-1}}}}},
        {"for i, j: A[i][j] = A[i][j-1]", 2, {{0, 5}, {1, 5}}, {{{0, {1, 0}}, {0, {0, 1}}}}, {{{0, {1, 0}}, {-1, {0, 1}}}}},
        {"for i, j: A[i][j] = A[i-1][j+1]", 2, {{1, 5}, {0, 4}}, {{{0, {1, 0}}, {0, {0, 1}}}}, {{{-1, {1, 0}}, {1, {0, 1}}}}},
        {"for i: A[i][i] = A[i+1][i]", 1, {{0, 10}}, {{{0, {1}}, {0, {1}}}}, {{{1, {1}}, {0, {1}}}}},
    };
    for (auto &o : ornekler) {
        printf("%s\n", o.kod);
        /* indis indis testler: bir boyut bagimsizlik kanitlarsa yeter */
        bool gcd = false;
        for (size_t d = 0; d < o.yazma.indis.size(); d++) gcd |= gcd_bagimsiz(o.yazma.indis[d], o.okuma.indis[d]);
        printf("  GCD testi:      %s\n", gcd ? "bagimsiz" : "bagimlilik olabilir");
        std::vector<std::string> yonler = {""};
        for (int k = 0; k < o.derinlik; k++) {
            std::vector<std::string> y;
            for (auto &s : yonler) for (char c : {'<', '=', '>'}) y.push_back(s + c);
            yonler = y;
        }
        printf("  Banerjee:      ");
        int olasi = 0;
        for (auto &y : yonler) {
            bool bag = false;
            for (size_t d = 0; d < o.yazma.indis.size(); d++) bag |= banerjee_bagimsiz(o.yazma.indis[d], o.okuma.indis[d], o, y);
            if (!bag) { printf(" (%s)", y.c_str()); olasi++; }
        }
        printf("%s\n", olasi ? "  yonlerinde bagimlilik olabilir" : " hicbir yonde bagimlilik yok");
        /* tam test: yazma i'de, okuma i''de ayni elemana; once calisan kaynak */
        std::vector<long> i(o.derinlik), j(o.derinlik);
        std::vector<std::pair<std::string, int>> uzaklik;
        auto say = [&](auto &&self, std::vector<long> &v, int k, auto &&ic) -> void {
            if (k == o.derinlik) { ic(); return; }
            for (v[k] = o.sinir[k].first; v[k] <= o.sinir[k].second; v[k]++) self(self, v, k + 1, ic);
        };
        say(say, i, 0, [&] {
            say(say, j, 0, [&] {
                for (size_t d = 0; d < o.yazma.indis.size(); d++) if (deger(o.yazma.indis[d], i) != deger(o.okuma.indis[d], j)) return;
                std::string s = "(";
                for (int k = 0; k < o.derinlik; k++) s += (k ? ", " : "") + std::to_string(j[k] - i[k]);
                s += ")";
                auto it = std::find_if(uzaklik.begin(), uzaklik.end(), [&](auto &x) { return x.first == s; });
                if (it == uzaklik.end()) uzaklik.push_back({s, 1}); else it->second++;
            });
        });
        printf("  tam test:       ");
        if (uzaklik.empty()) printf("bagimlilik yok\n");
        else {
            printf("uzaklik (okuma - yazma):");
            for (auto &[s, n] : uzaklik) printf(" %s x%d", s.c_str(), n);
            printf("\n");
        }
    }
    return 0;
}
```

## 4. GCD testi

Faz 6'daki doğrusal Diophantus denklemi teoremi: *a*₁ *x*₁ + ... + *a*_n *x*_n = *c*'nin tamsayı çözümü ancak ve ancak gcd(*a*₁, ..., *a*_n) | *c* ise vardır. Bağımlılık denklemini bu biçime yazarsak (bütün *i* ve *i'*'ler bilinmeyen, katsayılar *a*_k ve −*b*_k, sağ taraf *b*₀ − *a*₀) **GCD testi** çıkıyor: gcd sağ tarafı bölmüyorsa hiç tamsayı çözüm yok, erişimler bağımsız. Sınırları hiç hesaba katmıyor.

## 5. Banerjee testi

GCD testi `A[i] = A[i+20]` (0 ≤ *i* ≤ 9) gibi durumlarda yetersiz: gcd(1, 1) = 1 her şeyi böler, ama *i* − *i'* = 20 sınırlar içinde imkansız. Banerjee testi denklemi **gerçel sayılarda** ve sınırlar içinde inceliyor: *h* = *f*(*i*) − *g*(*i'*) fonksiyonunun bölgedeki en küçük ve en büyük değerini hesapla; 0 bu aralıkta değilse çözüm yok. *h* doğrusal olduğu için uç değerleri bölgenin köşelerinde; her döngü düzeyinin terimi ayrı ayrı sınırlanıp toplanabiliyor.

Yönlerle birlikte daha güçlü: her düzey için bir yön (<, =, >) varsayıp bölgeyi o yönle kısıtla (*i* < *i'* ise bölge bir üçgen) ve testi her yön vektörü için ayrı uygula. Sonuç, bağımlılığın **hangi yönlerde** olabileceği: tam olarak dönüşümlerin istediği bilgi.

## 6. Yedi örnek

Araç her örnekte iki testi ve küçük sınırlarda bütün tur çiftlerini deneyen **tam** testi çalıştırıyor:

```text
$ clang++ -std=c++20 -O2 -o bagimlilik bagimlilik.cpp && ./bagimlilik
for i: A[i] = A[i-1] + 1
  GCD testi:      bagimlilik olabilir
  Banerjee:       (<)  yonlerinde bagimlilik olabilir
  tam test:       uzaklik (okuma - yazma): (1) x9
for i: A[2i] = A[2i+1]
  GCD testi:      bagimsiz
  Banerjee:       hicbir yonde bagimlilik yok
  tam test:       bagimlilik yok
for i in 0..9: A[i] = A[i+20]
  GCD testi:      bagimlilik olabilir
  Banerjee:       hicbir yonde bagimlilik yok
  tam test:       bagimlilik yok
for i in 0..10: A[i] = A[10-i]
  GCD testi:      bagimlilik olabilir
  Banerjee:       (<) (=) (>)  yonlerinde bagimlilik olabilir
  tam test:       uzaklik (okuma - yazma): (10) x1 (8) x1 (6) x1 (4) x1 (2) x1 (0) x1 (-2) x1 (-4) x1 (-6) x1 (-8) x1 (-10) x1
for i, j: A[i][j] = A[i][j-1]
  GCD testi:      bagimlilik olabilir
  Banerjee:       (=<)  yonlerinde bagimlilik olabilir
  tam test:       uzaklik (okuma - yazma): (0, 1) x24
for i, j: A[i][j] = A[i-1][j+1]
  GCD testi:      bagimlilik olabilir
  Banerjee:       (<>)  yonlerinde bagimlilik olabilir
  tam test:       uzaklik (okuma - yazma): (1, -1) x16
for i: A[i][i] = A[i+1][i]
  GCD testi:      bagimlilik olabilir
  Banerjee:       hicbir yonde bagimlilik yok
  tam test:       bagimlilik yok
```

- **`A[i] = A[i-1] + 1`.** Gerçek bir akış bağımlılığı, uzaklık 1, yön (<). İki test de "olabilir" diyor, Banerjee yönü doğru buluyor. Bu döngü ne paralel çalışabilir ne doğrudan vektörleştirilebilir (önek toplamı; Ders 16.19'daki vektörleştiricimizin reddettiği `onek` döngüsü).
- **`A[2i] = A[2i+1]`.** Çiftler yazılıyor, tekler okunuyor. 2*i* − 2*i'* = 1: gcd 2, 1'i bölmüyor. GCD testi tek başına kanıtlıyor.
- **`A[i] = A[i+20]`** (0 ≤ *i* ≤ 9). GCD yetmiyor, Banerjee sınırları kullanarak kanıtlıyor: *i* − *i'* en az −9, 20'ye ulaşamaz.
- **`A[i] = A[10-i]`.** Uzaklıklar −10'dan 10'a: dizi ortadan katlanıyor. *i* < 5 turlarında okuma, aynı elemanın yazılmasından önce (karşı bağımlılık, negatif uzaklık bu yüzden "okuma önce"), *i* > 5'te sonra (akış). Üç yön de mümkün.
- **`A[i][j] = A[i][j-1]`.** Uzaklık (0, 1): bağımlılık yalnızca iç döngüde taşınıyor. Dış döngü (`i`) paralel çalışabilir; değiştirme geçerli ((1, 0) olur).
- **`A[i][j] = A[i-1][j+1]`.** (1, −1), yön (<, >). Değiştirme geçersiz. (Bu tür döngüler önce **eğme** (skewing) ile, *j'* = *j* + *i* yazılarak geçerli bir biçime sokulabilir.)
- **`A[i][i] = A[i+1][i]`.** Her boyut tek başına bir çözüme izin veriyor: birinci boyut *i* = *i'* + 1 (yön >), ikinci boyut *i* = *i'* (yön =). Yönsüz bakılsaydı iki boyut da "olabilir" derdi. Yön vektörleriyle her yön en az bir boyutta imkansız çıkıyor: hiçbir tur çifti iki koşulu birlikte sağlamıyor. **Birleşik** (coupled) indisler gerçek derleyicilerde daha güçlü testler gerektiriyor: Delta testi, Omega testi (Pugh 1991) bütün boyutları birlikte, tam tamsayı programlamayla çözüyor.

## 7. Clang'ın kararları

Clang'ın döngü vektörleştiricisi aynı soruları soruyor. Aynı döngülerin tek boyutlu olanları:

```c
/* clang_bag.c: Clang'in vektorlestiricisinin bagimlilik kararlari (Ders 16.18). */
int A[1000];
void onceki(void) { for (int i = 1; i < 1000; i++) A[i] = A[i - 1] + 1; }
void cift_tek(void) { for (int i = 0; i < 400; i++) A[2 * i] = A[2 * i + 1]; }
void uzak(void) { for (int i = 0; i < 10; i++) A[i] = A[i + 20]; }
void ileri(void) { for (int i = 0; i < 999; i++) A[i] = A[i + 1] + 1; }
```

```text
$ clang -O2 -Rpass=loop-vectorize -Rpass-analysis=loop-vectorize -Rpass-missed=loop-vectorize -c clang_bag.c
clang_bag.c:3:57: remark: loop not vectorized: unsafe dependent memory operations in loop. Use #pragma clang loop distribute(enable) to allow loop distribution to attempt to isolate the offending operations into a separate loop
clang_bag.c:3:21: remark: loop not vectorized [-Rpass-missed=loop-vectorize]
clang_bag.c:4:23: remark: the cost-model indicates that vectorization is not beneficial [-Rpass-analysis=loop-vectorize]
clang_bag.c:4:23: remark: interleaved loop (interleaved count: 4) [-Rpass=loop-vectorize]
clang_bag.c:6:20: remark: vectorized loop (vectorization width: 4, interleaved count: 4) [-Rpass=loop-vectorize]
```

- `onceki` (uzaklık 1 akış bağımlılığı): "unsafe dependent memory operations", vektörleştirilmedi.
- `cift_tek`: bağımsızlık kanıtlandı; ama erişimler adımlı (her ikinci eleman) ve maliyet modeli vektörleştirmeyi kârlı bulmadı, yalnızca turları dörderli iç içe geçirdi (interleave).
- `uzak`: hiç not yok: 10 turluk döngü vektörleştiriciden önce tamamen açıldı (Ders 16.17).
- `ileri` (`A[i] = A[i+1] + 1`): bir karşı bağımlılık var (*i*'inci tur, (*i*+1)'inci turun yazacağı elemanı **önce** okuyor), ama vektörleştirildi. Vektör kodunda dört eleman önce birlikte okunuyor, sonra birlikte yazılıyor: okumalar yine yazmalardan önce, yön korunuyor. Karşı bağımlılıklar ileri doğruysa vektörleştirmeye engel değil.

LLVM'in bu analizi `LoopAccessAnalysis` ve `DependenceAnalysis` geçişlerinde; indislerin afin biçimini çıkarmak için Ders 16.1'de kapalı biçimini gördüğümüz `ScalarEvolution`'ı kullanıyor.

---

## Alıştırmalar

**1** – `for (i = 0; i < 100; i++) A[3*i + 2] = A[6*i]` için GCD testini uygula. Sonra 0 ≤ *i* < 100 sınırlarıyla küçük bir tam test yaz: bağımlılık var mı, uzaklıkları ne?

**2** – `bagimlilik.cpp`'ye `for i, j: A[i][j] = A[j][i]` (devrik) örneğini ekle (sınırlar 0..4). Yön vektörleri neler? Bu döngünün dış düzeyi paralel çalıştırılabilir mi?

**3** – Karşı bağımlılığı yeniden adlandırmayla nasıl ortadan kaldırırsın? `for (i = 0; i < n; i++) A[i] = A[i+1] + 1;`'i karşı bağımlılığı olmayan bir biçime çevir.

**4** – GCD testi neden döngü sınırlarını hiç kullanmıyor da yine de doğru (sağduyulu)? Hangi yönde yanılabilir?

<details>
<summary>Cevaplar</summary>

**1** – 3*i* + 2 = 6*i'* → 3*i* − 6*i'* = −2; gcd(3, 6) = 3, −2'yi bölmüyor: bağımsız. Tam test de hiç çift bulmaz: 3*i* + 2 hep 3'e göre 2 kalanlı, 6*i'* hep 0 kalanlı.

**2** – Yazma (*i*, *j*), okuma (*j'*, *i'*): *i* = *j'* ve *j* = *i'*. Eklenen örnekte Banerjee dokuz yönün hepsini "olabilir" buluyor: iki boyutu ayrı ayrı sınırlıyor ve her biri tek başına her yöne izin veriyor. Tam test ise yalnızca üç tür uzaklık buluyor: (0, 0) (köşegen: aynı turda önce okunup sonra yazılan eleman), (*k*, −*k*) ve (−*k*, *k*). Yani bağımlılıklar (<, >) ve (>, <) yönlerinde: köşegenin üstündeki (*i*, *j*) elemanı bir turda yazılıyor, (*j*, *i*) turunda okunuyor. Dış döngü bağımlılık taşıdığı için paralel değil; birleşik indisler yine basit testlerin sınırını gösteriyor.

**3** – Okunan değerleri önce bir kopyaya almak: `B[i] = A[i+1]` (ayrı bir döngüde, bütün `i` için), sonra `A[i] = B[i] + 1`. Karşı bağımlılık "A[i+1] okunmadan önce üzerine yazılmasın" diyordu; artık okunan `B`, yazılan `A`. Bu dizi için ek bellek demek; skalerlerde SSA aynı şeyi bedava yapıyor.

**4** – GCD testi bir **gereklilik** koşulunu sınıyor: sınırlar içinde bir tamsayı çözüm varsa, sınırsız bir tamsayı çözüm de vardır. Sınırsız çözüm yoksa sınırlı da yok: "bağımsız" kararı her zaman doğru. Ters yönde yanılabilir: sınırsız çözüm vardır ama hiçbiri sınırlar içinde değildir (`A[i] = A[i+20]` örneği); o zaman "olabilir" der ve bir dönüşümü gereksiz yere engeller.

</details>

---

## Kaynaklar

- Utpal Banerjee, *Dependence Analysis for Supercomputing*, Kluwer, 1988.
- Randy Allen ve Ken Kennedy, *Optimizing Compilers for Modern Architectures*, Bölüm 2–3.
- William Pugh, "The Omega Test: a fast and practical integer programming algorithm for dependence analysis", Supercomputing 1991.
- Gina Goff, Ken Kennedy ve Chau-Wen Tseng, "Practical Dependence Testing", PLDI 1991.
- Michael Wolfe, *High Performance Compilers for Parallel Computing*, Bölüm 5.

**Sıradaki ders:** Vektörleştirme kuramı. Döngü vektörleştirme ve SLP; Ders 11'deki intrinsic kodunu bu kez derleyicinin üretmesi.
