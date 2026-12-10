---
title: "19.17 SPIRAL yaklaşımı"
description: "Doğrusal dönüşümleri matris formülleri olarak yazmak: SPL dili (birim matris, Kronecker çarpımı, adım permütasyonu, kök köşegeni) ve Cooley–Tukey'in DFT_mn = (DFT_m ⊗ I_n) T (I_m ⊗ DFT_n) L olarak ifadesi; formülleri karmaşık vektörlere uygulayan bir C yorumlayıcısıyla ayrışım kurallarını sınamak; kural ağaçlarının sayısının 2²⁰'de DFT için 1,7·10¹¹'e, Walsh–Hadamard için 4,1·10¹³'e çıkması ve işlem sayısını dinamik programlamayla en aza indirmek (bölünmüş tabanın 456 ve 1 160'ına karşı 464 ve 1 176); (I_S ⊗ A ⊗ I_R) biçimini adımlı döngülere çevirmek; A ⊗ I_4'ün NEON vektör koduna ve I_4 ⊗ WHT_4'ün vld4/vst4 ile L(WHT_4 ⊗ I_4)L'ye dönüşmesi; aynı işlem sayısındaki ağaçların 2²⁰ noktada 1,1 ms ile 29,7 ms arasında çalışması ve bunun arama gerektirmesi."
---

Ders 19.16'nın genfft'i bir FFT algoritmasını (bölünmüş taban) C fonksiyonları olarak yazıp sembolik olarak çalıştırıyordu. Algoritma koda gömülüydü: başka bir ayrışım denemek, başka bir C fonksiyonu yazmak demekti. **SPIRAL** (Püschel, Moura, Johnson, Padua, Veloso ve diğerleri, Carnegie Mellon, 1998'den beri) algoritmayı da **veri** haline getiriyor: her doğrusal dönüşüm bir matris, her hızlı algoritma o matrisin seyrek matrislerin çarpımına bir **ayrışımı**, ve ayrışımlar küçük bir matris dilinde yazılmış **formüller**. Algoritmaları türetmek formülleri yeniden yazmak, kod üretmek formülleri derlemek, en iyi algoritmayı bulmak formüller uzayında aramak oluyor.

---

## 1. Dönüşümler matristir

*n* noktalı DFT, *n* × *n* bir matrisle çarpmak: DFTₙ = [ωⁿ^(*kl*)]. Walsh–Hadamard dönüşümü (WHT), girdileri ±1'lerle toplayan bir başka matris: WHT₂ = ((1, 1), (1, −1)) ve WHT₂ᵏ = WHT₂ ⊗ WHT₂ ⊗ ... ⊗ WHT₂ (*k* kez). Burada ⊗ **Kronecker çarpımı**:

$$
A \otimes B = \begin{pmatrix} a_{11} B & \cdots & a_{1n} B \\ \vdots & & \vdots \\ a_{m1} B & \cdots & a_{mn} B \end{pmatrix}
$$

SPIRAL'in formül dili SPL (signal processing language) birkaç yapı taşından oluşuyor:

| Yapı | Anlamı | Kodda |
| --- | --- | --- |
| *I*ₙ | birim matris | hiçbir şey |
| DFTₙ, WHTₙ | dönüşümün kendisi (tanımla) | yaprak codelet |
| *A* · *B* | bileşim: önce *B*, sonra *A* | ardışık iki geçiş |
| *A* ⊗ *I*ₙ | *A*'yı *n* adımlı (stride) vektörlere uygula | *A*'nın ardışık *n* kopyası, araya serpiştirilmiş |
| *I*ₘ ⊗ *A* | *A*'yı *m* bitişik bloğa uygula | döngü |
| *L*ᵐⁿₘ | adım permütasyonu: *m* adımla oku | bir matris devriği |
| *T*ᵐⁿₙ | kök köşegeni | eleman eleman çarpma |

Bu dilde Cooley–Tukey algoritması tek bir satır:

$$
\text{DFT}_{mn} = (\text{DFT}_m \otimes I_n)\; T^{mn}_n\; (I_m \otimes \text{DFT}_n)\; L^{mn}_m
$$

Sağdan sola okunuyor: girdiyi *m* adımla yeniden diz (*L*), *m* tane *n* noktalı DFT yap (*I*ₘ ⊗ DFTₙ), kök çarpmaları (*T*), *n* tane *m* noktalı DFT yap (DFTₘ ⊗ *I*ₙ). Ders 12.9'daki bütün o bit-ters sıralama, kelebek ve kök indisleri bu dört faktörün içinde. WHT için daha da basit: WHTₘₙ = (WHTₘ ⊗ *I*ₙ)(*I*ₘ ⊗ WHTₙ).

## 2. Formül yorumlayıcısı

Formüller bir C ağacı; `uygula` bir formülü karmaşık bir vektöre uyguluyor. Kronecker çarpımı, vektörü |*A*| × |*B*| boyutlu bir matris gibi görüp *B*'yi satırlara, *A*'yı sütunlara uygulamak:

```c
/* bicimler: I_n, DFT_n (tanimla), F_2, L^{mn}_m (adim permutasyonu), T^{mn}_n (kok kosegeni),
   A . B (bilesim), A (x) B (Kronecker), WHT_n (tanimla) */
enum { BIRIM, DFT, WHT, ADIM, KOK, BILESIM, KRON };
typedef struct Formul { int tur, n, m; struct Formul *a, *b; } Formul;
static Formul *f(int tur, int n, int m, Formul *a, Formul *b) { Formul *x = malloc(sizeof *x); *x = (Formul){tur, n, m, a, b}; return x; }
static int boyut(const Formul *x) {
    switch (x->tur) { case BILESIM: return boyut(x->a); case KRON: return boyut(x->a) * boyut(x->b); default: return x->n; }
}

/* y = x * v; v ve y n uzunlugunda karmasik vektorler (yerinde degil) */
static void uygula(const Formul *x, const double complex *v, double complex *y) {
    int n = boyut(x);
    switch (x->tur) {
    case BIRIM: memcpy(y, v, n * sizeof *v); return;
    case DFT: for (int k = 0; k < n; k++) { y[k] = 0; for (int j = 0; j < n; j++) y[k] += v[j] * cexp(-2 * M_PI * I * ((long)j * k % n) / n); } return;
    case WHT: for (int k = 0; k < n; k++) { y[k] = 0; for (int j = 0; j < n; j++) y[k] += __builtin_popcount(j & k) & 1 ? -v[j] : v[j]; } return;
    case ADIM: {                                         /* L^{n}_m: indis i = a*m + b (a < n/m, b < m) -> b*(n/m) + a */
        int m = x->m, q = n / m;
        for (int a = 0; a < q; a++) for (int b = 0; b < m; b++) y[b * q + a] = v[a * m + b];
        return;
    }
    case KOK: {                                          /* T^{mn}_n: kosegen w_{mn}^{i*j}, satir (i, j), i < m, j < n */
        int nn = x->m, m = n / nn;
        for (int i = 0; i < m; i++) for (int j = 0; j < nn; j++) y[i * nn + j] = v[i * nn + j] * cexp(-2 * M_PI * I * (i * j) / n);
        return;
    }
    case BILESIM: { double complex *t = malloc(n * sizeof *t); uygula(x->b, v, t); uygula(x->a, t, y); free(t); return; }
    case KRON: {                                         /* (A (x) B) v: v'yi |A| x |B| matrisi gibi gor; B satirlara, A sutunlara */
        int na = boyut(x->a), nb = boyut(x->b);
        double complex *t = malloc(n * sizeof *t), *u = malloc(nb * sizeof *u), *w = malloc(nb * sizeof *w);
        for (int i = 0; i < na; i++) { uygula(x->b, v + i * nb, t + i * nb); }
        double complex *s = malloc(na * sizeof *s), *r = malloc(na * sizeof *r);
        for (int j = 0; j < nb; j++) { for (int i = 0; i < na; i++) s[i] = t[i * nb + j]; uygula(x->a, s, r); for (int i = 0; i < na; i++) y[i * nb + j] = r[i]; }
        free(t); free(u); free(w); free(s); free(r);
        return;
    }
    }
}

/* Cooley-Tukey: DFT_{mn} = (DFT_m (x) I_n) . T^{mn}_n . (I_m (x) DFT_n) . L^{mn}_m */
static Formul *cooley_tukey(int m, int n, Formul *Dm, Formul *Dn) {
    return f(BILESIM, 0, 0, f(KRON, 0, 0, Dm, f(BIRIM, n, 0, 0, 0)),
             f(BILESIM, 0, 0, f(KOK, m * n, n, 0, 0), f(BILESIM, 0, 0, f(KRON, 0, 0, f(BIRIM, m, 0, 0, 0), Dn), f(ADIM, m * n, m, 0, 0))));
}
```

Bu yorumlayıcı hızlı değil (DFT yaprağı tanımla hesaplanıyor), amacı da bu değil: ayrışım **kurallarının** doğru olduğunu sayısal olarak sınamak. Her kural, iki formülün aynı matrisi gösterdiğine dair bir iddia.

```text
$ ./spiral dogrula
Cooley-Tukey ayrisimlari, DFT tanimina karsi en buyuk fark:
  n =  4: taban-2 3.3e-16, dengeli 2.6e-16
  n =  8: taban-2 1.2e-15, dengeli 9.9e-16
  n = 16: taban-2 2.2e-15, dengeli 2.0e-15
  n = 32: taban-2 5.3e-15, dengeli 4.0e-15
  n = 64: taban-2 1.3e-14, dengeli 9.6e-15
WHT_{mn} = (WHT_m (x) I_n)(I_m (x) WHT_n):
  2 x 2: 5.0e-16
  2 x 4: 9.9e-16
  4 x 2: 6.3e-16
  2 x 8: 9.9e-16
  8 x 2: 1.4e-15
  2 x 16: 2.7e-15
  16 x 2: 2.7e-15
  2 x 32: 7.2e-15
  32 x 2: 7.2e-15
I_4 (x) WHT_4 = L^16_4 (WHT_4 (x) I_4) L^16_4: 0.0e+00
```

"Taban-2" Cooley–Tukey'i hep 2 × *n*/2 olarak, "dengeli" yaklaşık √*n* × √*n* olarak özyinelemeli uyguluyor; ikisi de DFT tanımına yuvarlama hatası içinde eşit. Son satır 5. bölümde kullanacağımız bir **permütasyon kimliği**: bitişik bloklara uygulanan bir dönüşüm, veriyi devirip adımlı uygulayıp geri devirmekle aynı. (Kimliğin kendisi Kronecker çarpımının bilinen bir özelliği: *A* ⊗ *B* = *L* (*B* ⊗ *A*) *L*.)

## 3. Kural ağaçları

Bir formülün içindeki her DFT ya da WHT yeniden ayrıştırılabilir. Kuralların bütün uygulanış biçimleri bir **kural ağacı** (ruletree): kökte DFT₁₀₂₄, çocuklarında hangi ayrışımın hangi boyutlarla seçildiği, yapraklarda doğrudan hesaplanan küçük dönüşümler (Ders 19.16'nın codelet'leri). Kaç tane var?

```c
/* WHT_{2^k} agaclari: k'nin her siralı bolunusu (kompozisyon) cocuklar; yapraklar 1..4 */
static double wht_agac_sayisi(int k, double *b) {
    if (b[k] >= 0) return b[k];
    double s = k <= 4 ? 1 : 0;                           /* yaprak */
    /* k = k1 + ... + kt, t >= 2: her parca kendi agaci; kompozisyonlar uzerinde dinamik programlama */
    double *c = calloc(k + 1, sizeof *c);                /* c[j]: j'nin parcalarinin agac carpimlarinin toplami (t >= 1) */
    for (int j = 1; j <= k; j++) for (int p = 1; p <= j; p++) {
        double ap = p < k ? wht_agac_sayisi(p, b) : 0;   /* parca k'nin kendisi olamaz (t >= 2) */
        c[j] += ap * (j == p ? 1 : c[j - p]);
    }
    s += c[k];
    free(c);
    return b[k] = s;
}

/* DFT_{2^k} icin: Cooley-Tukey ile 2^k = 2^a * 2^b; yapraklar DFT_2, DFT_4, DFT_8, DFT_16 (Ders 19.16'nin codelet'leri) */
static const double yaprak_islem[5] = {0, 4, 16, 56, 168};
static int kok_islem(int m, int n) {                    /* T^{mn}_n'nin gercek islem sayisi: ±1, ±i bedava; (±1±i)/sqrt2 4; digerleri 6 */
    int s = 0;
    for (int i = 0; i < m; i++) for (int j = 0; j < n; j++) {
        int e = (i * j) % (m * n), N = m * n;
        if ((8L * e) % N == 0) s += ((8L * e) / N) % 2 ? 4 : 0;   /* pi/4'un kati */
        else s += 6;
    }
    return s;
}

static double dft_en_az[32], dft_agac_say[32]; static int dft_en_iyi_bol[32];
static void dft_dp(int K) {
    for (int k = 1; k <= K; k++) {
        dft_en_az[k] = k <= 4 ? yaprak_islem[k] : 1e30; dft_agac_say[k] = k <= 4 ? 1 : 0; dft_en_iyi_bol[k] = 0;
        for (int a = 1; a < k; a++) {
            int b = k - a, m = 1 << a, n = 1 << b;
            double c = n * dft_en_az[a] + m * dft_en_az[b] + kok_islem(m, n);
            dft_agac_say[k] += dft_agac_say[a] * dft_agac_say[b];
            if (c < dft_en_az[k]) { dft_en_az[k] = c; dft_en_iyi_bol[k] = a; }
        }
    }
}
```

```text
$ ./spiral say
```

| *k* | WHT₂ᵏ ağacı | DFT₂ᵏ ağacı | DFT en az işlem | en iyi ağaç |
| --- | --- | --- | --- | --- |
| 2 | 2 | 2 | 16 | 4 |
| 3 | 6 | 5 | 56 | 8 |
| 4 | 24 | 15 | 168 | 16 |
| 5 | 111 | 50 | 464 | (4 × 8) |
| 6 | 565 | 185 | 1 176 | (8 × 8) |
| 8 | 16 690 | 2 905 | 6 712 | (16 × 16) |
| 10 | 548 769 | 50 950 | 35 224 | (16 × (8 × 8)) |
| 12 | 19 277 000 | 955 995 | 173 336 | (16 × (16 × 16)) |
| 16 | 26 885 151 435 | 381 060 735 | 3 826 680 | ((16 × 16) × (16 × 16)) |
| 20 | 41 493 571 914 067 | 168 253 519 000 | 78 131 704 | ((16 × 16) × (16 × (16 × 16))) |

(DFT ağaçlarında yalnızca Cooley–Tukey kuralı, yapraklar DFT₂, DFT₄, DFT₈, DFT₁₆; WHT ağaçlarında her sıralı bölünüş, yapraklar WHT₂ ... WHT₁₆.) Ağaç sayısı üstel büyüyor: 2²⁰'de DFT için 1,7 · 10¹¹, WHT için 4,1 · 10¹³ farklı algoritma. Hepsi **doğru** (her biri kuralların uygulanması), ama farklı.

İşlem sayısı ağaçtan ağaca değişiyor ve en azını bulmak bir dinamik programlama (Faz 9): DFT₂ᵏ'nin en ucuz ağacı, bütün *k* = *a* + *b* bölünüşleri için "2ᵇ tane DFT₂ᵃ + 2ᵃ tane DFT₂ᵇ + kök çarpmaları" maliyetinin en küçüğü. Kök maliyeti Ders 19.16'daki gibi: ±1, ±*i* bedava, (±1 ± *i*)/√2 dört işlem, diğerleri altı. Sonuç ilginç: Cooley–Tukey ağaçlarıyla ulaşılabilen en iyi, *n* = 32'de 464 ve *n* = 64'te 1 176 işlem; Ders 19.16'nın bölünmüş tabanı 456 ve 1 160 veriyordu. Bölünmüş taban bir Cooley–Tukey **ağacı** değil, ayrı bir kural. SPIRAL'in kural tabanında bölünmüş taban, asal boylar için Rader, aralarında asal çarpanlar için Good–Thomas gibi onlarca kural var; arama uzayı ve en iyiye ulaşma ihtimali kurallarla büyüyor.

## 4. Formülden döngüye

Bir formülün kodu, faktörlerinin birer birer döngüye çevrilmesi. WHT için her ağaç düğümü WHTₙ = ∏ᵢ (*I*_*S*ᵢ ⊗ WHT_*N*ᵢ ⊗ *I*_*R*ᵢ) biçiminde bir çarpım (*S*ᵢ soldaki, *R*ᵢ sağdaki çocukların boylarının çarpımı); her faktör iki iç içe döngü: dışta *S* blok, içte *R* adımlı uygulama. Bu, Johnson ve Püschel'in WHT paketinin (ICASSP 2000) yorumlayıcısı:

```c
/* WHT_N'yi x[0], x[s], ..., x[(N-1)s] uzerinde uygula (Johnson-Puschel WHT paketi) */
static void wht(const Agac *a, float *x, long s) {
    if (!a->t) { yaprak[a->k](x, s); return; }
    long R = 1L << a->k, S = 1;
    for (int i = 0; i < a->t; i++) {
        const Agac *c = a->c[i];
        long Ni = 1L << c->k; R /= Ni;                   /* WHT = prod_i (I_S (x) WHT_{N_i} (x) I_R) */
        for (long j = 0; j < S; j++) {
            float *b = x + j * Ni * R * s;
            if (neon && s == 1 && R >= 4 && !c->t) {      /* A (x) I_R, R >= 4: dortlu vektorler */
                for (long k = 0; k < R; k += 4) vyaprak[c->k](b + k, R);
            } else if (neon && s == 1 && R == 1 && !c->t && c->k == 2 && S % 4 == 0) {   /* I_S (x) WHT_4 */
                for (; j < S; j += 4) v2_bitisik(x + j * 4);
                break;
            } else for (long k = 0; k < R; k++) wht(c, b + k * s, R * s);
        }
        S *= Ni;
    }
}
```

Yapraklar WHT₂ ... WHT₁₆ için düz kod (makrolarla açılmış kelebekler). Ağaç, `[a b c]` köşeli parantez sözdizimiyle veriliyor: `[4 4 4 4]` WHT₂¹⁶'yı dört WHT₁₆ faktörüne bölüyor, `[[4 4] [4 4]]` önce iki WHT₂₅₆'ya, onları da ikişer WHT₁₆'ya.

## 5. Formül yeniden yazarak vektörleştirme

Franchetti, Voronenko ve Püschel'in (2005) gözlemi SPIRAL'in en güzel fikirlerinden biri: SIMD vektörleştirmesi bir **formül** özelliği. Vektör uzunluğu ν olan bir makinede (NEON'da 4 float):

**A ⊗ *I*ν doğrudan vektör kodu.** *A*'nın her skaler işlemi, ν bitişik sütuna aynı anda uygulanıyor: `a + b` yerine `vaddq_f32(a, b)`. Hiçbir karıştırma (shuffle) gerekmiyor, çünkü *A* ⊗ *I*ν'nin tanımı tam olarak "aynı işlemi ν bitişik öğeye uygula".

**I_*m* ⊗ A sorunlu.** *A* bitişik bloklara uygulanıyor; bir vektörün dört öğesi aynı bloğun farklı öğeleri ve aynı işleme girmiyorlar. Ama 2. bölümdeki kimlik kurtarıyor: *I*ν ⊗ *A* = *L* (*A* ⊗ *I*ν) *L*. Devir, vektörleştirilebilir biçime getir, geri devir. NEON'un `vld4q_f32` komutu 16 float'ı dört vektöre **serpiştirerek** yüklüyor: tam olarak *L*¹⁶₄ permütasyonu. `vst4q_f32` tersini yapıyor.

```c
/* vektor yapraklari: (WHT_{2^k} (x) I_4), dort bitisik sutun ayni anda (SPIRAL'in A (x) I_v kurali) */
#define V2(a, b) { float32x4_t t = a; a = vaddq_f32(t, b); b = vsubq_f32(t, b); }
#define VYAPRAK(ad, m) static void ad(float *x, long s) { float32x4_t v[m]; for (int i = 0; i < m; i++) v[i] = vld1q_f32(x + i * s); \
    for (int h = 1; h < m; h *= 2) for (int i = 0; i < m; i += 2 * h) for (int j = i; j < i + h; j++) V2(v[j], v[j + h]); \
    for (int i = 0; i < m; i++) vst1q_f32(x + i * s, v[i]); }
VYAPRAK(v1, 2) VYAPRAK(v2, 4) VYAPRAK(v3, 8) VYAPRAK(v4, 16)
static void (*vyaprak[5])(float *, long) = {0, v1, v2, v3, v4};

/* (I_4 (x) WHT_4) bitisik 16 ogede: vld4 adim permutasyonu L^16_4 yapiyor; L (WHT_4 (x) I_4) L */
static void v2_bitisik(float *x) {
    float32x4x4_t q = vld4q_f32(x);
    V2(q.val[0], q.val[1]); V2(q.val[2], q.val[3]); V2(q.val[0], q.val[2]); V2(q.val[1], q.val[3]);
    vst4q_f32(x, q);
}
```

SPIRAL bu yeniden yazmaları formül düzeyinde, otomatik olarak yapıyor: bir vektörleştirme kuralı kümesi, formülü bütün faktörleri ya *A* ⊗ *I*ν ya da küçük, kayıt içi permütasyonlar olacak biçime getirene kadar yeniden yazıyor. Burada iki kuralı elle, yorumlayıcının en dış düzeyinde uyguluyoruz: birim adımlı bir yaprak *R* ≥ 4 ile çağrılıyorsa (*A* ⊗ *I*_*R*) dörder sütun birlikte, *R* = 1 ve yaprak WHT₄ ise (*I*_*S* ⊗ WHT₄) `vld4`/`vst4` ile.

## 6. Aynı işlem, farklı süre

WHT'nin her ağacı tam olarak *N* log₂ *N* toplama/çıkarma yapıyor: işlem sayısı ağaçlar arasında **hiç** değişmiyor. Süre? Apple M2, `cc -O3`, girdiler {−1, 0, 1} (toplamlar float'ta tam, sonuçlar referansla bit bit karşılaştırılabiliyor):

| ağaç | 2¹⁶ skaler | 2¹⁶ NEON | 2²⁰ skaler | 2²⁰ NEON |
| --- | --- | --- | --- | --- |
| `[1 1 ... 1]` (taban-2 yinelemeli) | 859 µs | 268 µs | 17,2 ms | 4,93 ms |
| `[2 2 ... 2]` (taban-4 yinelemeli) | 257 µs | **54 µs** | 5,10 ms | **1,09 ms** |
| `[4 4 4 4]`, `[4 4 4 4 4]` | 353 µs | 116 µs | 9,98 ms | 3,01 ms |
| `[1 [1 [1 ... [1 1]]]]` (sağ özyinelemeli) | 1 108 µs | 534 µs | | |
| `[[4 4] [4 4]]` (dengeli) | 430 µs | 411 µs | | |
| `[4 [4 [4 4]]]` | 354 µs | 118 µs | | |
| `[[[4 4] 4] 4]` | 454 µs | 457 µs | | |
| `[[2 2 2 2 2] [2 2 2 2 2]]` | | | 29,7 ms | 27,8 ms |
| `[[2 2 2 2 2 2 2 2] 2 2]` | | | 8,76 ms | 7,84 ms |
| `[2 2 [2 2 2 2 2 2 2 2]]` | | | 5,10 ms | 1,09 ms |

Bütün çalıştırmalar referansla bit bit aynı sonucu verdi. Aynı işlem sayısına rağmen en hızlı ve en yavaş ağaç arasında 2²⁰'de **27 kat** fark var. Üç sebep:

**Bellek erişimi.** Dengeli ağaç `[[2 2 2 2 2] [2 2 2 2 2]]`'nin ilk çocuğu WHT₁₀₂₄'ü 1 024 adımla (4 KB) uyguluyor. 4 KB adımlı erişim, Ders 19.14'teki devrik almada gördüğümüz önbellek kümesi çakışmalarının ta kendisi. Sağdaki ağaçlar küçük faktörleri büyük adımlarla değil, büyük faktörleri bitişik bellekte çalıştırıyor.

**Yaprak boyu.** WHT₂ yaprağı bir kelebek ve iki bellek erişimi; WHT₄ yaprağı dört kelebeği yazmaçlarda yapıp dört erişim. Taban-4 yinelemeli ağaç belleği yarı yarıya az geziyor. WHT₁₆ yaprağı ise 16 değeri yazmaçta tutmaya çalışıyor ve adımlı erişimlerle (her biri ayrı bir önbellek satırı) bu avantaj kayboluyor.

**Vektörleştirilebilirlik.** NEON kazancı ağaca bağlı: taban-4'te 4,7 kat, dengeli ağaçta neredeyse hiç (iç düzeylerdeki yapraklar birim adımla çağrılmıyor ve bizim basit kuralımız yalnızca en dış düzeye bakıyor). SPIRAL'in tam vektörleştirme kuralları formülü yeniden yazarak bu iç düzeyleri de *A* ⊗ *I*ν biçimine getirir.

Bu tablo SPIRAL'in tasarımının gerekçesi: işlem sayısı gibi basit bir maliyet modeli WHT ağaçlarını **hiç ayırt edemiyor**, ama aralarında bir büyüklük mertebesinden fazla fark var. SPIRAL bu yüzden ağaçlar uzayında **ölçerek** arıyor: dinamik programlama ile her alt boy için en hızlı ağacı ölçüp üst boylarda onları yeniden kullanmak (Bellman ilkesi yaklaşık olarak geçerli; çocuğun en iyi ağacı bağlamdan, ör. adımdan, bağımsız değil), ya da evrimsel arama. Bu, Ders 19.19'un otomatik ayarlaması.

## 7. SPIRAL'in yeri

SPIRAL'in ürettiği kod Intel'in IPP ve MKL kütüphanelerinin bazı bölümlerine girdi; aynı formüllerden çok çekirdekli (Kronecker faktörlerini çekirdeklere dağıtan paralelleştirme kuralları), dağıtık bellekli ve FPGA donanım tasarımları da üretiliyor. Kural tabanı DFT'nin ötesinde DCT, DST, FIR filtreleri, Viterbi çözücüsü, hatta matris çarpımı için genişletildi. Halide (Ders 19.18) ve TVM gibi sistemlerin "algoritmayı ve uygulamayı ayır" fikri, SPIRAL'in "dönüşümü (ne) ve formülü (nasıl) ayır" fikrinin genelleşmiş hali.

---

## Alıştırmalar

**1** – WHT₈ = WHT₂ ⊗ WHT₂ ⊗ WHT₂'nin matrisini yaz. Hangi satırı WHT₂'lerin hangi satırlarının çarpımı?

**2** – `spiral say` tablosunda 2⁵ için 111 WHT ağacı var. Yaprak sınırını 4'ten 2'ye düşürseydik (yalnızca WHT₂ ve WHT₄ yaprak) kaç olurdu?

**3** – Taban-4 yinelemeli WHT₂²⁰ (`[2 2 ... 2]`) neden en hızlısı? Faktör başına bellek trafiğini hesapla ve 2²⁰ float'ın (4 MB) M2'nin 16 MB'lık L2'sine sığdığını dikkate al.

**4** – *I*₂ ⊗ *A* için vektör uzunluğu 4 iken `vld4` işe yaramaz. Hangi NEON komutu (ya da komut çifti) *L*⁸₂'yi yapar?

<details>
<summary>Cevaplar</summary>

**1** – WHT₈[*k*, *l*] = (−1)^popcount(*k* & *l*): *k* ve *l*'nin ikili gösterimlerinin ortak 1 bitlerinin sayısının paritesi. Kronecker çarpımında satır *k* = (*k*₂ *k*₁ *k*₀)₂, üç WHT₂'nin *k*₂., *k*₁. ve *k*₀. satırlarının çarpımı; her bit ayrı bir faktörden geliyor. `uygula`'daki WHT tanımı tam bu formül (`__builtin_popcount(j & k) & 1`).

**2** – Yaprak kümesini {1, 2} ile sınırlayınca, `wht_agac_sayisi`'nda `k <= 4` koşulunu `k <= 2` yapıp yeniden sayabilirsin. Küçük *k*'lerde: *k* = 2 için 2 (yaprak 2, `[1 1]`), *k* = 3 için yaprak yok, `[1 2]`, `[2 1]`, `[1 [1 1]]`, `[[1 1] 1]`, `[1 1 1]`: 5. Her ek yaprak boyu, her düzeyde bir seçenek ekleyerek sayıyı üstel olarak artırıyor.

**3** – Her faktör bütün diziyi bir kez okuyup yazıyor: 2²⁰ float = 4 MB okuma + 4 MB yazma. Taban-2 20 faktör (160 MB trafik), taban-4 10 faktör (80 MB), WHT₁₆ yaprakları 5 faktör (40 MB) ama her biri 16 farklı adımlı akış. Dizi L2'ye sığdığı için trafik L1–L2 arasında; taban-4'ün dörtlü kelebekleri yazmaçlarda kalıyor ve NEON ile dört sütun birden işleniyor. WHT₁₆'nın 16 eş zamanlı adımlı akışı ise L1'in yol sayısını (8) aşıyor: Ders 19.14'ün 3. alıştırmasındaki küme çakışması.

**4** – `vld2q_f32` (iki vektöre serpiştirerek yükleme) *L*⁸₂'yi yapıyor: 8 float'ı (*x*₀, *x*₂, *x*₄, *x*₆) ve (*x*₁, *x*₃, *x*₅, *x*₇) olarak iki vektöre ayırıyor. Ama *I*₂ ⊗ *A*'yı vektörleştirmek için ν = 4'lük *A* ⊗ *I*₄ biçimi gerekiyor; *I*₂ ⊗ *A*'da yalnızca iki blok var. SPIRAL bu durumda *A*'yı da ayrıştırıp (*A* = *A*₁ ⊗ *A*₂) *I*₂ ⊗ *A*₁ ⊗ *A*₂ içinde ν'ye uyan bir faktör arıyor ya da vektör içi karıştırmalar (`vzip`, `vuzp`, `vtrn`) kullanıyor.

</details>

---

## Kaynaklar

- Markus Püschel, José M. F. Moura, Jeremy Johnson, David Padua, Manuela Veloso, Bryan Singer, Jianxin Xiong, Franz Franchetti ve diğerleri, "SPIRAL: Code Generation for DSP Transforms", *Proceedings of the IEEE* 93(2), 2005.
- Jeremy Johnson ve Markus Püschel, "In Search of the Optimal Walsh-Hadamard Transform", *ICASSP* 2000.
- Franz Franchetti, Yevgen Voronenko ve Markus Püschel, "Formal Loop Merging for Signal Transforms", *PLDI* 2005.
- Franz Franchetti, Yevgen Voronenko ve Markus Püschel, "A Rewriting System for the Vectorization of Signal Transforms", *VECPAR* 2006.
- Charles Van Loan, *Computational Frameworks for the Fast Fourier Transform*, SIAM, 1992 (Kronecker çarpımı ve permütasyon cebiri).
- Markus Püschel ve diğerleri, "SPIRAL: Extreme Performance Portability", *Proceedings of the IEEE* 106(11), 2018.

**Sıradaki ders:** Algoritma ile zamanlamanın ayrılması. Halide modeli: aynı algoritma, farklı zamanlamalar (döşeme, vektörleştirme, hesap yeri); küçük bir Halide tarzı DSL ve ürettiği C kodu.

---

## Ek: spiral'in tam kaynağı

<details>
<summary>spiral.c</summary>

```c
/* spiral.c: SPIRAL tarzi formul tabanli donusum ureticisinin kucuk bir hali (Ders 19.17).
   spiral dogrula            Cooley-Tukey ve WHT ayrisim kurallarini formul yorumlayicisiyla sinar
   spiral say                kural agaci sayilari; DFT icin islem sayisini en aza indiren agac (dinamik programlama)
   spiral wht k 'agac' [-neon]   WHT_(2^k)'yi verilen kural agaciyla calistirir, sinar ve olcer
       agac: yaprak "m" = WHT_(2^m) duz kodu (m <= 4), "[a b c]" = WHT_(2^(a+b+c)) = cocuklarin Kronecker urunu */
#include <arm_neon.h>
#include <complex.h>
#include <math.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

/* ================= 1. Formuller: SPL'in kucuk bir alt kumesi ================= */
/* bicimler: I_n, DFT_n (tanimla), F_2, L^{mn}_m (adim permutasyonu), T^{mn}_n (kok kosegeni),
   A . B (bilesim), A (x) B (Kronecker), WHT_n (tanimla) */
enum { BIRIM, DFT, WHT, ADIM, KOK, BILESIM, KRON };
typedef struct Formul { int tur, n, m; struct Formul *a, *b; } Formul;
static Formul *f(int tur, int n, int m, Formul *a, Formul *b) { Formul *x = malloc(sizeof *x); *x = (Formul){tur, n, m, a, b}; return x; }
static int boyut(const Formul *x) {
    switch (x->tur) { case BILESIM: return boyut(x->a); case KRON: return boyut(x->a) * boyut(x->b); default: return x->n; }
}
/* y = x * v; v ve y n uzunlugunda karmasik vektorler (yerinde degil) */
static void uygula(const Formul *x, const double complex *v, double complex *y) {
    int n = boyut(x);
    switch (x->tur) {
    case BIRIM: memcpy(y, v, n * sizeof *v); return;
    case DFT: for (int k = 0; k < n; k++) { y[k] = 0; for (int j = 0; j < n; j++) y[k] += v[j] * cexp(-2 * M_PI * I * ((long)j * k % n) / n); } return;
    case WHT: for (int k = 0; k < n; k++) { y[k] = 0; for (int j = 0; j < n; j++) y[k] += __builtin_popcount(j & k) & 1 ? -v[j] : v[j]; } return;
    case ADIM: {                                         /* L^{n}_m: indis i = a*m + b (a < n/m, b < m) -> b*(n/m) + a */
        int m = x->m, q = n / m;
        for (int a = 0; a < q; a++) for (int b = 0; b < m; b++) y[b * q + a] = v[a * m + b];
        return;
    }
    case KOK: {                                          /* T^{mn}_n: kosegen w_{mn}^{i*j}, satir (i, j), i < m, j < n */
        int nn = x->m, m = n / nn;
        for (int i = 0; i < m; i++) for (int j = 0; j < nn; j++) y[i * nn + j] = v[i * nn + j] * cexp(-2 * M_PI * I * (i * j) / n);
        return;
    }
    case BILESIM: { double complex *t = malloc(n * sizeof *t); uygula(x->b, v, t); uygula(x->a, t, y); free(t); return; }
    case KRON: {                                         /* (A (x) B) v: v'yi |A| x |B| matrisi gibi gor; B satirlara, A sutunlara */
        int na = boyut(x->a), nb = boyut(x->b);
        double complex *t = malloc(n * sizeof *t), *u = malloc(nb * sizeof *u), *w = malloc(nb * sizeof *w);
        for (int i = 0; i < na; i++) { uygula(x->b, v + i * nb, t + i * nb); }
        double complex *s = malloc(na * sizeof *s), *r = malloc(na * sizeof *r);
        for (int j = 0; j < nb; j++) { for (int i = 0; i < na; i++) s[i] = t[i * nb + j]; uygula(x->a, s, r); for (int i = 0; i < na; i++) y[i * nb + j] = r[i]; }
        free(t); free(u); free(w); free(s); free(r);
        return;
    }
    }
}
/* Cooley-Tukey: DFT_{mn} = (DFT_m (x) I_n) . T^{mn}_n . (I_m (x) DFT_n) . L^{mn}_m */
static Formul *cooley_tukey(int m, int n, Formul *Dm, Formul *Dn) {
    return f(BILESIM, 0, 0, f(KRON, 0, 0, Dm, f(BIRIM, n, 0, 0, 0)),
             f(BILESIM, 0, 0, f(KOK, m * n, n, 0, 0), f(BILESIM, 0, 0, f(KRON, 0, 0, f(BIRIM, m, 0, 0, 0), Dn), f(ADIM, m * n, m, 0, 0))));
}
static Formul *dft_agac(int n, int bolme) {              /* bolme: 0 tanim, 1 taban-2 (2 x n/2), 2 dengeli */
    if (n <= 2 || !bolme) return f(DFT, n, 0, 0, 0);
    int m = 2;
    if (bolme == 2) { m = 1; while (m * m < n) m *= 2; }
    return cooley_tukey(m, n / m, dft_agac(m, bolme), dft_agac(n / m, bolme));
}
static double fark(const Formul *a, const Formul *b) {
    int n = boyut(a);
    double complex *v = malloc(n * sizeof *v), *y = malloc(n * sizeof *y), *z = malloc(n * sizeof *z);
    double en = 0;
    for (int t = 0; t < 4; t++) {
        for (int i = 0; i < n; i++) v[i] = (rand() % 2001 - 1000) / 1000.0 + I * (rand() % 2001 - 1000) / 1000.0;
        uygula(a, v, y); uygula(b, v, z);
        for (int i = 0; i < n; i++) if (cabs(y[i] - z[i]) > en) en = cabs(y[i] - z[i]);
    }
    free(v); free(y); free(z);
    return en;
}

/* ================= 2. Kural agaclari: sayim ve en az islem ================= */
/* WHT_{2^k} agaclari: k'nin her siralı bolunusu (kompozisyon) cocuklar; yapraklar 1..4 */
static double wht_agac_sayisi(int k, double *b) {
    if (b[k] >= 0) return b[k];
    double s = k <= 4 ? 1 : 0;                           /* yaprak */
    /* k = k1 + ... + kt, t >= 2: her parca kendi agaci; kompozisyonlar uzerinde dinamik programlama */
    double *c = calloc(k + 1, sizeof *c);                /* c[j]: j'nin parcalarinin agac carpimlarinin toplami (t >= 1) */
    for (int j = 1; j <= k; j++) for (int p = 1; p <= j; p++) {
        double ap = p < k ? wht_agac_sayisi(p, b) : 0;   /* parca k'nin kendisi olamaz (t >= 2) */
        c[j] += ap * (j == p ? 1 : c[j - p]);
    }
    s += c[k];
    free(c);
    return b[k] = s;
}
/* DFT_{2^k} icin: Cooley-Tukey ile 2^k = 2^a * 2^b; yapraklar DFT_2, DFT_4, DFT_8, DFT_16 (Ders 19.16'nin codelet'leri) */
static const double yaprak_islem[5] = {0, 4, 16, 56, 168};
static int kok_islem(int m, int n) {                    /* T^{mn}_n'nin gercek islem sayisi: ±1, ±i bedava; (±1±i)/sqrt2 4; digerleri 6 */
    int s = 0;
    for (int i = 0; i < m; i++) for (int j = 0; j < n; j++) {
        int e = (i * j) % (m * n), N = m * n;
        if ((8L * e) % N == 0) s += ((8L * e) / N) % 2 ? 4 : 0;   /* pi/4'un kati */
        else s += 6;
    }
    return s;
}
static double dft_en_az[32], dft_agac_say[32]; static int dft_en_iyi_bol[32];
static void dft_dp(int K) {
    for (int k = 1; k <= K; k++) {
        dft_en_az[k] = k <= 4 ? yaprak_islem[k] : 1e30; dft_agac_say[k] = k <= 4 ? 1 : 0; dft_en_iyi_bol[k] = 0;
        for (int a = 1; a < k; a++) {
            int b = k - a, m = 1 << a, n = 1 << b;
            double c = n * dft_en_az[a] + m * dft_en_az[b] + kok_islem(m, n);
            dft_agac_say[k] += dft_agac_say[a] * dft_agac_say[b];
            if (c < dft_en_az[k]) { dft_en_az[k] = c; dft_en_iyi_bol[k] = a; }
        }
    }
}
static void dft_agac_yaz(int k) { if (!dft_en_iyi_bol[k]) { printf("%d", 1 << k); return; } printf("("); dft_agac_yaz(dft_en_iyi_bol[k]); printf(" x "); dft_agac_yaz(k - dft_en_iyi_bol[k]); printf(")"); }

/* ================= 3. WHT kodu: agac yorumlayici + duz kodlu yapraklar ================= */
typedef struct Agac { int k, t; struct Agac *c[32]; } Agac;   /* t = 0: yaprak WHT_{2^k} */
static const char *ap;
static Agac *agac_oku(void) {
    while (*ap == ' ') ap++;
    Agac *a = calloc(1, sizeof *a);
    if (*ap == '[') {
        ap++;
        for (;;) { while (*ap == ' ') ap++; if (*ap == ']') { ap++; break; } a->c[a->t] = agac_oku(); a->k += a->c[a->t]->k; a->t++; }
    } else { a->k = (int)strtol(ap, (char **)&ap, 10); if (a->k < 1 || a->k > 4) { fprintf(stderr, "yaprak 1..4 olmali\n"); exit(2); } }
    return a;
}
/* skaler yapraklar: WHT_2, WHT_4, WHT_8, WHT_16, adimli; makrolarla duz kod */
#define K2(a, b) { float t = a; a = t + b; b = t - b; }
static void yp1(float *x, long s) { K2(x[0], x[s]); }
static void yp2(float *x, long s) { float a = x[0], b = x[s], c = x[2 * s], d = x[3 * s]; K2(a, b); K2(c, d); K2(a, c); K2(b, d); x[0] = a; x[s] = b; x[2 * s] = c; x[3 * s] = d; }
static void yp3(float *x, long s) { float v[8]; for (int i = 0; i < 8; i++) v[i] = x[i * s];
    for (int h = 1; h < 8; h *= 2) for (int i = 0; i < 8; i += 2 * h) for (int j = i; j < i + h; j++) K2(v[j], v[j + h]);
    for (int i = 0; i < 8; i++) x[i * s] = v[i]; }
static void yp4(float *x, long s) { float v[16]; for (int i = 0; i < 16; i++) v[i] = x[i * s];
    for (int h = 1; h < 16; h *= 2) for (int i = 0; i < 16; i += 2 * h) for (int j = i; j < i + h; j++) K2(v[j], v[j + h]);
    for (int i = 0; i < 16; i++) x[i * s] = v[i]; }
static void (*yaprak[5])(float *, long) = {0, yp1, yp2, yp3, yp4};
/* vektor yapraklari: (WHT_{2^k} (x) I_4), dort bitisik sutun ayni anda (SPIRAL'in A (x) I_v kurali) */
#define V2(a, b) { float32x4_t t = a; a = vaddq_f32(t, b); b = vsubq_f32(t, b); }
#define VYAPRAK(ad, m) static void ad(float *x, long s) { float32x4_t v[m]; for (int i = 0; i < m; i++) v[i] = vld1q_f32(x + i * s); \
    for (int h = 1; h < m; h *= 2) for (int i = 0; i < m; i += 2 * h) for (int j = i; j < i + h; j++) V2(v[j], v[j + h]); \
    for (int i = 0; i < m; i++) vst1q_f32(x + i * s, v[i]); }
VYAPRAK(v1, 2) VYAPRAK(v2, 4) VYAPRAK(v3, 8) VYAPRAK(v4, 16)
static void (*vyaprak[5])(float *, long) = {0, v1, v2, v3, v4};
/* (I_4 (x) WHT_4) bitisik 16 ogede: vld4 adim permutasyonu L^16_4 yapiyor; L (WHT_4 (x) I_4) L */
static void v2_bitisik(float *x) {
    float32x4x4_t q = vld4q_f32(x);
    V2(q.val[0], q.val[1]); V2(q.val[2], q.val[3]); V2(q.val[0], q.val[2]); V2(q.val[1], q.val[3]);
    vst4q_f32(x, q);
}
static int neon;
/* WHT_N'yi x[0], x[s], ..., x[(N-1)s] uzerinde uygula (Johnson-Puschel WHT paketi) */
static void wht(const Agac *a, float *x, long s) {
    if (!a->t) { yaprak[a->k](x, s); return; }
    long R = 1L << a->k, S = 1;
    for (int i = 0; i < a->t; i++) {
        const Agac *c = a->c[i];
        long Ni = 1L << c->k; R /= Ni;                   /* WHT = prod_i (I_S (x) WHT_{N_i} (x) I_R) */
        for (long j = 0; j < S; j++) {
            float *b = x + j * Ni * R * s;
            if (neon && s == 1 && R >= 4 && !c->t) {      /* A (x) I_R, R >= 4: dortlu vektorler */
                for (long k = 0; k < R; k += 4) vyaprak[c->k](b + k, R);
            } else if (neon && s == 1 && R == 1 && !c->t && c->k == 2 && S % 4 == 0) {   /* I_S (x) WHT_4 */
                for (; j < S; j += 4) v2_bitisik(x + j * 4);
                break;
            } else for (long k = 0; k < R; k++) wht(c, b + k * s, R * s);
        }
        S *= Ni;
    }
}
static double simdi(void) { struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec + t.tv_nsec * 1e-9; }

int main(int argc, char **argv) {
    if (argc >= 2 && !strcmp(argv[1], "dogrula")) {
        printf("Cooley-Tukey ayrisimlari, DFT tanimina karsi en buyuk fark:\n");
        for (int n = 4; n <= 64; n *= 2) {
            Formul *D = f(DFT, n, 0, 0, 0);
            printf("  n = %2d: taban-2 %.1e, dengeli %.1e\n", n, fark(dft_agac(n, 1), D), fark(dft_agac(n, 2), D));
        }
        printf("WHT_{mn} = (WHT_m (x) I_n)(I_m (x) WHT_n):\n");
        for (int k = 2; k <= 6; k++) for (int a = 1; a < k; a++) {
            int m = 1 << a, n = 1 << (k - a);
            Formul *W = f(WHT, m * n, 0, 0, 0), *A = f(BILESIM, 0, 0, f(KRON, 0, 0, f(WHT, m, 0, 0, 0), f(BIRIM, n, 0, 0, 0)), f(KRON, 0, 0, f(BIRIM, m, 0, 0, 0), f(WHT, n, 0, 0, 0)));
            if (a == 1 || a == k - 1) printf("  %d x %d: %.1e\n", m, n, fark(A, W));
        }
        Formul *L = f(ADIM, 16, 4, 0, 0), *W4 = f(WHT, 4, 0, 0, 0), *I4 = f(BIRIM, 4, 0, 0, 0);
        Formul *sol = f(KRON, 0, 0, I4, W4), *sag = f(BILESIM, 0, 0, L, f(BILESIM, 0, 0, f(KRON, 0, 0, W4, I4), L));
        printf("I_4 (x) WHT_4 = L^16_4 (WHT_4 (x) I_4) L^16_4: %.1e\n", fark(sol, sag));
        return 0;
    }
    if (argc >= 2 && !strcmp(argv[1], "say")) {
        double b[32]; for (int i = 0; i < 32; i++) b[i] = -1;
        dft_dp(20);
        printf("| k | WHT agaci | DFT agaci | DFT en az islem | en iyi agac |\n| --- | --- | --- | --- | --- |\n");
        for (int k = 2; k <= 20; k += (k < 10 ? 1 : 2)) {
            printf("| %d | %.0f | %.0f | %.0f | ", k, wht_agac_sayisi(k, b), dft_agac_say[k], dft_en_az[k]);
            dft_agac_yaz(k); printf(" |\n");
        }
        return 0;
    }
    if (argc >= 4 && !strcmp(argv[1], "wht")) {
        int k = atoi(argv[2]); ap = argv[3]; neon = argc > 4 && !strcmp(argv[4], "-neon");
        Agac *a = agac_oku();
        if (a->k != k) { fprintf(stderr, "agacin boyu 2^%d, beklenen 2^%d\n", a->k, k); return 2; }
        long N = 1L << k;
        float *x = aligned_alloc(64, N * sizeof *x), *r = aligned_alloc(64, N * sizeof *r);
        for (long i = 0; i < N; i++) r[i] = x[i] = (float)((i * 2654435761u >> 7) % 3) - 1;   /* -1, 0, 1: toplamlar tam */
        /* referans: duz taban-2 yinelemeli WHT */
        for (long h = 1; h < N; h *= 2) for (long i = 0; i < N; i += 2 * h) for (long j = i; j < i + h; j++) { float t = r[j]; r[j] = t + r[j + h]; r[j + h] = t - r[j + h]; }
        wht(a, x, 1);
        int ayni = !memcmp(x, r, N * sizeof *x);
        double en = 1e9;
        int tekrar = (int)(1e8 / (N * k)) + 1;
        for (int t = 0; t < 5; t++) { double s0 = simdi(); for (int q = 0; q < tekrar; q++) wht(a, x, 1); double s1 = simdi(); if ((s1 - s0) / tekrar < en) en = (s1 - s0) / tekrar; }
        printf("WHT_2^%d %s%s: %s, %.1f us, %.2f ns/(N log N)\n", k, argv[3], neon ? " (NEON)" : "", ayni ? "referansla ayni" : "FARKLI", en * 1e6, en * 1e9 / (N * k));
        return 0;
    }
    fprintf(stderr, "kullanim: spiral dogrula | say | wht k 'agac' [-neon]\n");
    return 2;
}
```

</details>

