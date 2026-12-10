---
title: "19.21 Sayısal çekirdek üretimi"
description: "sin ve exp gibi fonksiyonların float çekirdeklerini türetmek: aralık indirgeme, polinom yaklaşımı ve Horner biçimi; Chebyshev'in eşit salınım teoremi ve Remez değiş-tokuş algoritmasının C'de 130 satırlık bir uygulaması; aynı derecede Taylor polinomundan 34 ile 2 173 kat küçük hata; [−π/4, π/4]'teki 2 123 505 591 floatın ve [−87, 88]'deki 2 237 530 113 floatın tamamında ulp hatasını ölçmek; sabit terimi serbest bırakmanın küçük x'lerde 26 ulp hata vermesi ve x + x³r(x²) biçimiyle 9. derece çekirdeğin floatların %99,97'sini doğru yuvarlaması (Apple libm %99,92); exp'te 6. dereceyle en çok 1 ulp; vektörleştirilebilen satır içi çekirdeklerin libm çağrısından 5–17 kat hızlı olması ve bunun neden adil bir karşılaştırma olmadığı."
---

Bir bilgisayar `sin(x)`'i nasıl hesaplıyor? Donanımda bir `sin` komutu yok (x87'nin `fsin`'i bir istisnaydı ve hatalarıyla ünlüydü). Her matematik kütüphanesinin `sinf`, `expf`, `logf` fonksiyonu üç parçadan oluşuyor: girdiyi küçük bir aralığa **indirgemek** (sin için π/2'nin katlarını çıkarmak, exp için ln 2'nin katlarını), o aralıkta fonksiyonu bir **polinomla** yaklaşmak ve sonucu **yeniden kurmak**. Ortadaki polinomun katsayıları elle yazılmıyor; bir algoritma tarafından, mümkün olan en küçük hatayı verecek şekilde **hesaplanıyor**. Bu ders o algoritmayı (Remez) yazıyor, ürettiği katsayılardan float çekirdekleri üretiyor ve onları her float girdide sınıyor.

---

## 1. Neden Taylor değil?

Faz 12'de türevi sembolik olarak almıştık; sin'in Taylor serisi *x* − *x*³/6 + *x*⁵/120 − ... Neden serinin ilk birkaç terimini kullanmıyoruz? Çünkü Taylor polinomu **tek bir noktada** (0'da) mükemmel, aralığın kenarında kötü. Bir çekirdeğin aralığın **her yerinde** iyi olması gerekiyor: ölçü, en kötü durumdaki hata. Bu ölçüye göre en iyi polinom (**minimax** polinom), hatayı aralık boyunca eşit dağıtıyor:

```text
$ ./remez karsilastir
```

| fonksiyon | derece | Taylor göreli hata | minimax göreli hata | oran |
| --- | --- | --- | --- | --- |
| sin, [−π/4, π/4] | 5 | 5,13e-05 | 1,51e-06 | 34 |
| | 7 | 4,41e-07 | 3,24e-09 | 136 |
| | 9 | 2,48e-09 | 4,55e-12 | 544 |
| | 11 | 9,80e-12 | 4,51e-15 | 2 173 |
| exp, [−ln2/2, ln2/2] | 2 | 9,02e-03 | 1,72e-03 | 5 |
| | 3 | 7,94e-04 | 7,48e-05 | 11 |
| | 4 | 5,57e-05 | 2,59e-06 | 21 |
| | 5 | 3,24e-06 | 7,49e-08 | 43 |
| | 6 | 1,61e-07 | 1,86e-09 | 87 |

Aynı derecede minimax polinom Taylor'dan 5 ile 2 173 kat daha küçük en kötü hata veriyor. Float'ın bağıl duyarlığı 2⁻²⁴ ≈ 6 · 10⁻⁸: 7. derece minimax sin (3,2 · 10⁻⁹) bunun çok altında, 7. derece Taylor (4,4 · 10⁻⁷) bunun 7 katı. Yani float için **bir derece** (iki terim) tasarruf ediyoruz; her `sin` çağrısında iki çarpma ve iki toplama.

## 2. Eşit salınım

Chebyshev'in **eşit salınım teoremi** (1850'ler) minimax polinomu karakterize ediyor: *n*. dereceden *p*, sürekli bir *f*'nin [*a*, *b*] üzerindeki en iyi yaklaşımıdır ancak ve ancak hata *f* − *p*, aralıkta en az *n* + 2 noktada en büyük mutlak değerini **sırayla zıt işaretlerle** alıyorsa. En iyi polinomun hatası bir dalga gibi: aynı yükseklikte tepeler ve çukurlar.

**Remez değiş-tokuş algoritması** (Remez, 1934) bu teoremi bir iteratif yönteme çeviriyor:

1. *n* + 2 **referans noktası** seç (başlangıçta Chebyshev noktaları).
2. Bu noktalarda hatayı eşit büyüklükte ve zıt işaretli yapan polinomu bul: *p*(*xᵢ*) − *f*(*xᵢ*) = (−1)ⁱ *E*. Bilinmeyenler *n* + 1 katsayı ve *E*: *n* + 2 doğrusal denklem (Ders 6.26).
3. Bu polinomun hata fonksiyonunun **gerçek** yerel uç noktalarını bul.
4. Referansı bu uç noktalarla değiştir. En büyük hata |*E*|'ye yeterince yakınsa dur.

Bu, Ders 19.11'deki CEGIS'in sürekli bir hali: aday (polinom) sonlu bir örnek kümesinden (referans noktaları) üretiliyor, doğrulayıcı (uç nokta araması) adayın en kötü olduğu yerleri buluyor ve onlar yeni örnekler oluyor.

```c
/* Remez: n + 2 referans noktasinda hata isareti degisen esit buyuklukte olsun; sonra en buyuk hatalari bulup degis */
static double remez(void) {
    int m = n + 2;
    double x[18], E = 0;
    for (int i = 0; i < m; i++) x[i] = (a_ + b_) / 2 - (b_ - a_) / 2 * cos(M_PI * i / (m - 1));   /* Chebyshev uc noktalari */
    for (int tur = 1; tur <= 30; tur++) {
        double A[18][18], sol[18];
        for (int i = 0; i < m; i++) {                    /* sum c_j x_i^j + (-1)^i E / w(x_i) = h(x_i) */
            double p = 1;
            for (int j = 0; j <= n; j++) { A[i][j] = p; p *= x[i]; }
            A[i][n + 1] = (i % 2 ? -1 : 1) / w(x[i]);
            A[i][m] = h(x[i]);
        }
        coz(m, A, sol);
        for (int j = 0; j <= n; j++) c[j] = sol[j];
        E = fabs(sol[n + 1]);
        /* hata fonksiyonunun yerel uc noktalari: sik ornekleme + altin oran incelemesi */
        enum { S = 20000 };
        double yeni[18]; int ny = 0;
        double onceki = hata(a_), en_buyuk = 0;
        yeni[ny++] = a_;
        for (int k = 1; k < S; k++) {
            double t0 = a_ + (b_ - a_) * (k - 1) / S, t1 = a_ + (b_ - a_) * k / S, t2 = a_ + (b_ - a_) * (k + 1) / S;
            double e0 = hata(t0), e1 = hata(t1), e2 = hata(t2);
            if ((e1 > e0 && e1 >= e2) || (e1 < e0 && e1 <= e2)) {       /* yerel uc: [t0, t2] icinde incelt */
                double lo = t0, hi = t2, sg = e1 > 0 ? 1 : -1;
                for (int it = 0; it < 60; it++) {
                    double m1 = lo + (hi - lo) * 0.381966, m2 = hi - (hi - lo) * 0.381966;
                    if (sg * hata(m1) > sg * hata(m2)) hi = m2; else lo = m1;
                }
                double t = (lo + hi) / 2;
                if (ny < 18) yeni[ny++] = t;
            }
            (void)onceki;
        }
        yeni[ny++] = b_;
        /* isaret degistiren ardisik uc noktalardan en buyuklerini sec (ayni isaretlilerden buyugu) */
        double z[64]; int nz = 0;
        for (int i = 0; i < ny; i++) {
            if (nz && (hata(z[nz - 1]) > 0) == (hata(yeni[i]) > 0)) { if (fabs(hata(yeni[i])) > fabs(hata(z[nz - 1]))) z[nz - 1] = yeni[i]; }
            else z[nz++] = yeni[i];
        }
        while (nz > m) {                                 /* fazlaysa uclardan en kucugunu at */
            if (fabs(hata(z[0])) < fabs(hata(z[nz - 1]))) memmove(z, z + 1, --nz * sizeof *z); else nz--;
        }
        en_buyuk = 0;
        for (int i = 0; i < nz; i++) if (fabs(hata(z[i])) > en_buyuk) en_buyuk = fabs(hata(z[i]));
        if (iz) { printf("  tur %2d: |E| = %.3e, en buyuk hata %.3e, oran %.6f\n", tur, E, en_buyuk, en_buyuk / E); }
        if (nz == m) memcpy(x, z, m * sizeof *x);
        if (en_buyuk / E < 1 + 1e-6) break;                /* esit salinim: en iyi */
    }
    return E;
}
```

Göreli hata için ağırlık *w* = 1/*f* kullanılıyor (hata = (*p* − *f*) · *w*). sin için polinom *x* · *q*(*x*²) biçiminde (sin tek fonksiyon; çift dereceli terimler sıfır), dolayısıyla Remez *t* = *x*² değişkeninde sin(√*t*)/√*t*'yi yaklaşıyor ve derece yarıya iniyor. Yakınsama hızlı:

```text
$ ./remez iz sin 3
  tur  1: |E| = 3.236e-09, en buyuk hata 3.240e-09, oran 1.001234
  tur  2: |E| = 3.238e-09, en buyuk hata 3.238e-09, oran 1.000000
/* remez: sin x = x q(x^2), x in [-pi/4, pi/4], derece 3, en buyuk goreli hata 3.238e-09 (0.05 float ulp'si = 2^-24 biriminde) */
static inline float cekirdek_sin(float x) {
    float t = x * x;
    float q = -1.950182195e-04f;
    q = q * t + 8.332016878e-03f;
    q = q * t + -1.666665077e-01f;
    q = q * t + 1.000000000e+00f;
    return x * q;
}
```

İlk turda Chebyshev noktaları zaten en iyiye çok yakın (oran 1,0012); ikinci turda eşit salınım sağlanıyor.

## 3. Float çekirdeği

Katsayılar `double` olarak hesaplanıp float'a yuvarlanıyor ve **Horner biçiminde** bir C fonksiyonu üretiliyor: *c*₀ + *t*(*c*₁ + *t*(*c*₂ + ...)), her adımda bir çarpma ve bir toplama, Clang'ın ARM64'te varsayılan olarak tek bir FMA'ya birleştirdiği. exp için aralık indirgeme de üretiliyor:

```c
/* remez: e^r, r in [-ln2/2, ln2/2], derece 6, en buyuk goreli hata 1.856e-09 (0.03 float ulp'si = 2^-24 biriminde) */
static inline float uret_expf(float x) {
    /* aralik indirgeme: x = k ln2 + r, |r| <= ln2/2; ln2 iki parca (Cody-Waite) */
    float k = __builtin_roundf(x * 1.44269504f);
    float r = x - k * 0.693145752f;
    r = r - k * 1.42860677e-6f;
    float p = 1.383684576e-03f;
    p = p * r + 8.374815807e-03f;
    p = p * r + 4.166822508e-02f;
    p = p * r + 1.666641980e-01f;
    p = p * r + 4.999999106e-01f;
    p = p * r + 1.000000000e+00f;
    p = p * r + 1.000000000e+00f;
    /* 2^k: ussu dogrudan yaz (Ders 5.18) */
    int ki = (int)k; union { float f; unsigned u; } s = {.u = (unsigned)(ki + 127) << 23};
    return p * s.f;
}
```

Üç ayrıntı Faz 3 ve Faz 5'ten tanıdık. *k* = round(*x* / ln 2), *r* = *x* − *k* ln 2. ln 2 **iki parçada** (Cody–Waite, 1980): `0.693145752` yalnızca 16 anlamlı bit taşıyor, dolayısıyla *k* · ln2ₕᵢ (|*k*| ≤ 127) float'ta **tam**; küçük kalan `1.42860677e-6` ayrıca çıkarılıyor. Tek bir `0.693147181f` kullanılsaydı *k* · ln 2'nin yuvarlama hatası büyük *x*'lerde *r*'yi bozardı. 2^*k* ise bir float'ın üs alanına doğrudan yazılıyor (Ders 5.18). Son çarpma *p* · 2^*k* tam (yalnızca üs değişiyor).

## 4. Her floatta ölçmek

Bir çekirdeğin hatası **ulp** (unit in the last place) biriminde ölçülüyor: sonuç ile doğru değerin arasında kaç float var. Float'ların bit desenleri işaret ve büyüklükle sıralı bir tamsayıya çevrilince iki float arasındaki ulp farkı bir çıkarma (Ders 3'teki IEEE 754 düzeni). Referans `(float)sin((double)x)`: çift duyarlıklı sonucun float'a yuvarlanması, neredeyse her zaman doğru yuvarlanmış float. Ve float'lar o kadar az ki (2³²) aralıktaki **her** girdiyi denemek mümkün:

```c
int main(void) {
    float alt = ARALIK_ALT, ust = ARALIK_UST;
    long long en_bizim = 0, en_libm = 0; long n = 0, dogru_bizim = 0, dogru_libm = 0; float kotu = 0;
    for (float x = alt; x <= ust; x = nextafterf(x, INFINITY)) {
        float ref = (float)REF((double)x), b = BIZIM(x), l = LIBM(x);
        long long eb = ulp_farki(b, ref), el = ulp_farki(l, ref);
        if (eb > en_bizim) { en_bizim = eb; kotu = x; }
        if (el > en_libm) en_libm = el;
        dogru_bizim += eb == 0; dogru_libm += el == 0; n++;
    }
    printf("%ld float girdi; en buyuk hata: uretilen %lld ulp (x = %.9g), libm %lld ulp; dogru yuvarlanan: uretilen %%%.2f, libm %%%.2f\n",
```

```text
$ ./remez sin 2 > cekirdek.c && cc -O2 ... sina.c && ./s2
2123505591 float girdi; en buyuk hata: uretilen 26 ulp (x = -0.0156161571), libm 1 ulp; dogru yuvarlanan: uretilen %0.08, libm %99.92
$ ./remez sin 3 > cekirdek.c && ... && ./s3
2123505591 float girdi; en buyuk hata: uretilen 1 ulp (x = -0.785398126), libm 1 ulp; dogru yuvarlanan: uretilen %98.23, libm %99.92
```

5. derece sin 26 ulp hata veriyor, ve en kötü girdi aralığın kenarında değil, **0'a yakın** (*x* = −0,0156). Sebep, polinomun sabit terimi: göreli hata için optimize edilmiş *q*(0) = 0,9999985, 1 değil. *x* → 0'da sin *x* ≈ *x* · *q*(0) ve 1,5 · 10⁻⁶'lık göreli hata 25 ulp'e karşılık geliyor. 7. derece (*q* derece 3) 1 ulp'e iniyor ama floatların yalnızca %98,23'ü doğru yuvarlanıyor; libm %99,92.

Çare, yapıyı polinoma **zorlamak**: sin *x* = *x* + *x*³ · *r*(*x*²) biçimini kullanmak, yani sabit terimi tam 1'de sabitlemek ve Remez'i yalnızca *r* için çalıştırmak (ağırlık *t* / (sin *x* / *x*)). Son adımda *x*'e küçük bir düzeltme eklendiği için yuvarlama hatası da küçük bir terim üzerinde oluşuyor:

```c
/* remez: sin x = x + x^3 r(x^2), x in [-pi/4, pi/4], derece 2, en buyuk goreli hata 3.791e-09 (0.06 float ulp'si = 2^-24 biriminde) */
static inline float cekirdek_sin(float x) {
    float t = x * x;
    float r = -1.951528247e-04f;
    r = r * t + 8.332160302e-03f;
    r = r * t + -1.666665524e-01f;
    return x + (x * t) * r;
}
```

```text
$ ./remez sin1 2 ... && ./s1
2123505591 float girdi; en buyuk hata: uretilen 1 ulp (x = -0.785397768), libm 1 ulp; dogru yuvarlanan: uretilen %99.91, libm %99.92
$ ./remez sin1 3 ... && ./s1
2123505591 float girdi; en buyuk hata: uretilen 1 ulp (x = -0.785397768), libm 1 ulp; dogru yuvarlanan: uretilen %99.97, libm %99.92
```

Aynı derece, aynı işlem sayısı: doğru yuvarlama %98,23'ten %99,91'e çıktı. 9. dereceyle %99,97: Apple'ın libm'inden (bu aralıkta) daha iyi. exp için:

| exp derecesi | en büyük hata | doğru yuvarlanan | libm |
| --- | --- | --- | --- |
| 4 | 39 ulp | %0,11 | 1 ulp, %99,91 |
| 5 | 3 ulp | %3,61 | |
| 6 | 1 ulp | %99,33 | |

([−87, 88]'deki 2 237 530 113 floatın hepsi; en kötü durumlar hep −87 civarında, sonucun en küçük normal float'lara yaklaştığı yerde.) 5. derecenin teorik hatası 1,26 ulp sınırının altındayken ölçülen 3 ulp ve %3,61: aynı sabit terim sorunu (*p*(0) = 1,000000119), artı aralık indirgemesinin ve float Horner'ın yuvarlama hataları. 6. derecede katsayılar 1,000000000 ve 1,000000000'a yuvarlanıyor ve sonuç libm'e yaklaşıyor.

## 5. Hız ve adalet

```text
dizi uzerinde: uretilen 0.09 ns/oge, libm 1.53 ns/oge     (sin, 7. derece)
dizi uzerinde: uretilen 0.12 ns/oge, libm 1.53 ns/oge     (sin, 9. derece)
dizi uzerinde: uretilen 0.29 ns/oge, libm 1.53 ns/oge     (exp, 6. derece)
```

Üretilen çekirdekler 5–17 kat hızlı görünüyor. Bu sayılar adil **değil**, ve nedenini anlamak önemli:

- Çekirdekler satır içi (`static inline`), Clang onları dizi döngüsünde **vektörleştiriyor** (dört float birden). `sinf` ise bir kütüphane çağrısı; her öğe için bir fonksiyon çağrısı.
- `sinf` **bütün** float girdileri işliyor: 10³⁸'e kadar argümanlar için Payne–Hanek aralık indirgemesi (π'nin yüzlerce bitiyle), NaN, sonsuz, işaretli sıfır, `errno`. Bizim çekirdek yalnızca [−π/4, π/4].
- `expf` taşma ve alttaşma sınırlarını, alt normal sonuçları doğru işliyor; bizim çekirdek *x* ∈ [−87, 88] varsayıyor.

Adil bir karşılaştırma, aynı aralık indirgemesini ve özel durumları içeren tam bir `sinf` yazmak ve vektör matematik kütüphaneleriyle (Apple'ın `vForce`'u, SLEEF) karşılaştırmak olurdu. Ama ders şu: bir uygulama girdilerinin aralığını **biliyorsa** (bir oyun motorunda açılar [−π, π]'de, bir sinir ağında aktivasyonlar sınırlı), o aralık için türetilmiş, satır içi ve vektörleştirilebilir bir çekirdek bir kütüphane çağrısından bir büyüklük mertebesi hızlı olabiliyor. SPIRAL ve Halide'in "dar alan, türetilmiş kod" fikri, matematik kütüphanelerine de uygulanıyor.

## 6. Gerçek araçlar

- **Sollya** (Chevillard, Joldeş ve Lauter, 2010): minimax yaklaşımı, katsayıları doğrudan float ya da double olarak en iyileyen `fpminimax` (katsayıları önce gerçel sayılarla bulup sonra yuvarlamak yerine, Ders 6.28'deki kafes indirgemesine dayanan bir yöntemle doğrudan temsil edilebilir sayılar arasında arıyor) ve yaklaşım hatasının **sertifikalı** üst sınırları.
- **CR-LIBM**, **CORE-MATH** (Zimmermann ve diğ., 2022'den beri): **doğru yuvarlanmış** (her girdi için en yakın float) matematik fonksiyonları; ispatlar Sollya ve Gappa ile. CORE-MATH'in float fonksiyonları doğruluğunu bu dersteki gibi bütün 2³² girdiyi deneyerek de denetliyor.
- **RLIBM** (Lim ve Nagarakatte, 2021): hatayı değil, **doğru yuvarlanmış sonucun aralığını** hedef alan, polinom katsayılarını doğrusal programlamayla (Ders 19.15) bulan bir yaklaşım; bütün floatlarda doğru yuvarlanmış ve libm'lerden hızlı çekirdekler üretiyor.
- **Herbie** (Ders 19.6): ifadeleri doğruluk için yeniden yazıyor; çekirdeklerin etrafındaki formüller için.

---

## Alıştırmalar

**1** – exp çekirdeğinde de sabit terimi ve doğrusal terimi tam 1'e sabitle: *e^r* = 1 + *r* + *r*² · *s*(*r*). Remez'i *s* için nasıl kurarsın (yaklaşılan fonksiyon ve ağırlık)? 5. derecede doğru yuvarlama yüzdesi ne olur?

**2** – sin çekirdeği [−π/4, π/4] için. [−π, π]'deki bir *x* için sin *x*'i bu çekirdekle (ve aynı yolla üretilmiş bir cos çekirdeğiyle) hesaplayan aralık indirgemeyi yaz. Hangi hata kaynağı eklenir?

**3** – Remez'in hata fonksiyonunda 20 000 noktalı ızgara kullanıyoruz. Bir uç nokta iki ızgara noktası arasında kalıp kaçırılabilir mi? Bu algoritmanın doğruluğunu nasıl etkiler?

**4** – `sina.c` neden `nextafterf` ile ilerliyor? *x* += 1e-7 gibi bir adım hangi girdileri atlardı?

<details>
<summary>Cevaplar</summary>

**1** – *s*(*r*) ≈ (*e^r* − 1 − *r*) / *r*², ağırlık *r*² / *e^r* (göreli hata: (1 + *r* + *r*² *s* − *e^r*) / *e^r* = *r*² (*s* − *g*) / *e^r*). *r* = 0'da *g*(0) = 1/2 ve ağırlık 0: sin'deki gibi aralığın başını 0'dan biraz uzak tutmak ya da *g*'nin Taylor açılımını kullanmak gerekiyor. Sabit ve doğrusal terim tam olunca küçük *r*'lerde sonuç doğru yuvarlanıyor ve doğru yuvarlama yüzdesi 5. derecede %3,61'den sin'deki gibi %99'un üstüne çıkmalı. Kesin sayıyı `remez`'e bir `exp1` kipi ekleyip `sina.c` ile ölç.

**2** – *k* = round(*x* / (π/2)), *r* = *x* − *k* · π/2 (π/2 yine Cody–Waite ile iki ya da üç parçada); *k* mod 4'e göre sin *r*, cos *r*, −sin *r*, −cos *r*. Yeni hata kaynağı *r*'nin hesabı: *x* ≈ *k* π/2 iken *r* çok küçük ve π/2'nin float yaklaşımındaki hata *r*'ye göre büyük (felaket iptali, Ders 3). [−π, π]'de *k* ≤ 2 olduğu için iki parça yeterli; büyük *x*'lerde Payne–Hanek gerekiyor.

**3** – Evet: ızgara aralığından dar bir tepe kaçabilir ya da altın oran araması yanlış tepeye yakınsayabilir. Sonuç, referansın gerçek uç noktalardan biraz farklı olması ve hatanın teorik en iyiden biraz büyük kalması; **doğruluk** bozulmuyor, çünkü her turda hesaplanan *E* ve ölçülen en büyük hata karşılaştırılıyor ve oran 1'e yakınsamıyorsa algoritma bunu görüyor. Sertifikalı araçlar (Sollya) hata fonksiyonunun sınırını aralık aritmetiğiyle **ispatlıyor**; burada yalnızca örnekliyoruz.

**4** – `nextafterf(x, ∞)` bir sonraki floatı veriyor: aralıktaki her float tam bir kez denenir. 1e-7'lik sabit bir adım, 0'a yakın bölgede (floatların çok sık olduğu yerde) milyonlarca floatı atlar, 0,5 civarında ise (ardışık floatlar arası 6 · 10⁻⁸) neredeyse her floatı tekrar eder. Floatlar sayı doğrusunda düzgün dağılmıyor; "bütün girdiler" ancak bit desenleri üzerinden gezilerek denenebilir.

</details>

---

## Kaynaklar

- Jean-Michel Muller, *Elementary Functions: Algorithms and Implementation*, 3. baskı, Birkhäuser, 2016.
- Lloyd N. Trefethen, *Approximation Theory and Approximation Practice*, SIAM, 2013 (Chebyshev, eşit salınım, Remez).
- Evgeny Ya. Remez, "Sur la détermination des polynômes d'approximation de degré donnée", *Communications de la Société Mathématique de Kharkov* 10, 1934.
- William J. Cody ve William Waite, *Software Manual for the Elementary Functions*, Prentice-Hall, 1980.
- Sylvain Chevillard, Mioara Joldeş ve Christoph Lauter, "Sollya: An Environment for the Development of Numerical Codes", *ICMS* 2010.
- Jay P. Lim ve Santosh Nagarakatte, "RLIBM-32: High Performance Correctly Rounded Math Libraries for 32-bit Floating Point Representations", *PLDI* 2021.
- Alexei Sibidanov, Paul Zimmermann ve Stéphane Glondu, "The CORE-MATH Project", *ARITH* 2022.

**Sıradaki ders:** Otomatik türev kodu. Faz 12'nin sembolik türevinden ileri ve geri modlu otomatik türev kodu üretmek; gradyanın fonksiyonun kendisinden yalnızca birkaç kat pahalı olduğu "ucuz gradyan" ilkesi.

---

## Ek: remez'in tam kaynağı

<details>
<summary>remez.c</summary>

```c
/* remez.c: Remez degis-tokus algoritmasiyla en iyi (minimax) polinom yaklasimi ve float C cekirdegi uretimi (Ders 19.21).
   remez sin n     sin x = x * q(x^2), q derece n, [0, pi/4] uzerinde goreli hata en kucuk; C kodu
   remez exp n     e^r = p(r), p derece n, [-ln2/2, ln2/2] uzerinde goreli hata en kucuk; aralik indirgemeli expf
   remez iz sin n  her turda referans noktalarini ve hatayi yaz */
#include <math.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static int tur_sin, iz, bir_sabit;                     /* bir_sabit: sin icin q(0) = 1 tam (q = 1 + t r(t)) */
/* yaklasilacak fonksiyon h(t) ve agirlik w(t): hata = (q(t) - h(t)) * w(t) */
static double h0(double t) { if (t < 1e-30) return 1; double x = sqrt(t); return sin(x) / x; }   /* sin x / x, t = x^2 */
static double h(double t) {
    if (tur_sin && bir_sabit) return t < 1e-12 ? -1.0 / 6 + t / 120 : (h0(t) - 1) / t;   /* r(t) = (sin x / x - 1) / t */
    if (tur_sin) return h0(t);
    return exp(t);
}
static double w(double t) { return tur_sin && bir_sabit ? t / h0(t) : 1 / h(t); }   /* goreli hata */
static double a_, b_;                                     /* aralik */
static int n;                                             /* polinom derecesi */
static double c[16];                                      /* q(t) = sum c[j] t^j */
static double q(double t) { double s = 0; for (int j = n; j >= 0; j--) s = s * t + c[j]; return s; }
static double hata(double t) { return (q(t) - h(t)) * w(t); }

/* dogrusal sistem: Gauss eliminasyonu, kismi pivotlama (Ders 6.26) */
static void coz(int m, double A[][18], double *x) {
    for (int k = 0; k < m; k++) {
        int p = k; for (int i = k + 1; i < m; i++) if (fabs(A[i][k]) > fabs(A[p][k])) p = i;
        for (int j = 0; j <= m; j++) { double t = A[k][j]; A[k][j] = A[p][j]; A[p][j] = t; }
        for (int i = k + 1; i < m; i++) { double f = A[i][k] / A[k][k]; for (int j = k; j <= m; j++) A[i][j] -= f * A[k][j]; }
    }
    for (int i = m - 1; i >= 0; i--) { double s = A[i][m]; for (int j = i + 1; j < m; j++) s -= A[i][j] * x[j]; x[i] = s / A[i][i]; }
}
/* Remez: n + 2 referans noktasinda hata isareti degisen esit buyuklukte olsun; sonra en buyuk hatalari bulup degis */
static double remez(void) {
    int m = n + 2;
    double x[18], E = 0;
    for (int i = 0; i < m; i++) x[i] = (a_ + b_) / 2 - (b_ - a_) / 2 * cos(M_PI * i / (m - 1));   /* Chebyshev uc noktalari */
    for (int tur = 1; tur <= 30; tur++) {
        double A[18][18], sol[18];
        for (int i = 0; i < m; i++) {                    /* sum c_j x_i^j + (-1)^i E / w(x_i) = h(x_i) */
            double p = 1;
            for (int j = 0; j <= n; j++) { A[i][j] = p; p *= x[i]; }
            A[i][n + 1] = (i % 2 ? -1 : 1) / w(x[i]);
            A[i][m] = h(x[i]);
        }
        coz(m, A, sol);
        for (int j = 0; j <= n; j++) c[j] = sol[j];
        E = fabs(sol[n + 1]);
        /* hata fonksiyonunun yerel uc noktalari: sik ornekleme + altin oran incelemesi */
        enum { S = 20000 };
        double yeni[18]; int ny = 0;
        double onceki = hata(a_), en_buyuk = 0;
        yeni[ny++] = a_;
        for (int k = 1; k < S; k++) {
            double t0 = a_ + (b_ - a_) * (k - 1) / S, t1 = a_ + (b_ - a_) * k / S, t2 = a_ + (b_ - a_) * (k + 1) / S;
            double e0 = hata(t0), e1 = hata(t1), e2 = hata(t2);
            if ((e1 > e0 && e1 >= e2) || (e1 < e0 && e1 <= e2)) {       /* yerel uc: [t0, t2] icinde incelt */
                double lo = t0, hi = t2, sg = e1 > 0 ? 1 : -1;
                for (int it = 0; it < 60; it++) {
                    double m1 = lo + (hi - lo) * 0.381966, m2 = hi - (hi - lo) * 0.381966;
                    if (sg * hata(m1) > sg * hata(m2)) hi = m2; else lo = m1;
                }
                double t = (lo + hi) / 2;
                if (ny < 18) yeni[ny++] = t;
            }
            (void)onceki;
        }
        yeni[ny++] = b_;
        /* isaret degistiren ardisik uc noktalardan en buyuklerini sec (ayni isaretlilerden buyugu) */
        double z[64]; int nz = 0;
        for (int i = 0; i < ny; i++) {
            if (nz && (hata(z[nz - 1]) > 0) == (hata(yeni[i]) > 0)) { if (fabs(hata(yeni[i])) > fabs(hata(z[nz - 1]))) z[nz - 1] = yeni[i]; }
            else z[nz++] = yeni[i];
        }
        while (nz > m) {                                 /* fazlaysa uclardan en kucugunu at */
            if (fabs(hata(z[0])) < fabs(hata(z[nz - 1]))) memmove(z, z + 1, --nz * sizeof *z); else nz--;
        }
        en_buyuk = 0;
        for (int i = 0; i < nz; i++) if (fabs(hata(z[i])) > en_buyuk) en_buyuk = fabs(hata(z[i]));
        if (iz) { printf("  tur %2d: |E| = %.3e, en buyuk hata %.3e, oran %.6f\n", tur, E, en_buyuk, en_buyuk / E); }
        if (nz == m) memcpy(x, z, m * sizeof *x);
        if (en_buyuk / E < 1 + 1e-6) break;                /* esit salinim: en iyi */
    }
    return E;
}
static double en_buyuk_hata(void) { double e = 0; for (int i = 0; i <= 200000; i++) { double t = a_ + (b_ - a_) * i / 200000; if (fabs(hata(t)) > e) e = fabs(hata(t)); } return e; }
int main(int argc, char **argv) {
    if (argc == 2 && !strcmp(argv[1], "karsilastir")) {   /* ayni derecede Taylor ve minimax */
        printf("| fonksiyon | derece | Taylor goreli hata | minimax goreli hata | oran |\n| --- | --- | --- | --- | --- |\n");
        for (int f = 1; f >= 0; f--) for (n = 2; n <= 6; n++) {
            tur_sin = f;
            if (tur_sin) { a_ = 0; b_ = M_PI * M_PI / 16; } else { a_ = -M_LN2 / 2; b_ = M_LN2 / 2; }
            double fakt = 1;
            for (int j = 0; j <= n; j++) {                   /* Taylor: sin x / x = sum (-1)^j t^j / (2j+1)!, e^r = sum r^j / j! */
                if (tur_sin) { fakt = 1; for (int i = 2; i <= 2 * j + 1; i++) fakt *= i; c[j] = (j % 2 ? -1 : 1) / fakt; }
                else { fakt = 1; for (int i = 2; i <= j; i++) fakt *= i; c[j] = 1 / fakt; }
            }
            double et = en_buyuk_hata(), em = remez();
            printf("| %s | %d | %.2e | %.2e | %.0f |\n", tur_sin ? "sin" : "exp", tur_sin ? 2 * n + 1 : n, et, em, et / em);
        }
        return 0;
    }
    int k = 1;
    if (argc > 1 && !strcmp(argv[1], "iz")) { iz = 1; k = 2; }
    if (argc < k + 2) { fprintf(stderr, "kullanim: remez [iz] sin|exp n\n"); return 2; }
    tur_sin = !strncmp(argv[k], "sin", 3); bir_sabit = !strcmp(argv[k], "sin1");
    n = atoi(argv[k + 1]);
    if (tur_sin) { a_ = bir_sabit ? 1e-8 : 0; b_ = M_PI * M_PI / 16; } else { a_ = -M_LN2 / 2; b_ = M_LN2 / 2; }   /* sin1: agirlik t = 0'da sifir */
    double E = remez();
    printf("/* remez: %s, derece %d, en buyuk goreli hata %.3e (%.2f float ulp'si = 2^-24 biriminde) */\n",
           bir_sabit ? "sin x = x + x^3 r(x^2), x in [-pi/4, pi/4]" : tur_sin ? "sin x = x q(x^2), x in [-pi/4, pi/4]" : "e^r, r in [-ln2/2, ln2/2]", n, E, E / ldexp(1, -24));
    if (tur_sin && bir_sabit) {                          /* sin x = x + x t r(t): son adimda x'e kucuk bir duzeltme */
        printf("static inline float cekirdek_sin(float x) {\n    float t = x * x;\n    float r = %.9ef", (double)(float)c[n]);
        for (int j = n - 1; j >= 0; j--) printf(";\n    r = r * t + %.9ef", (double)(float)c[j]);
        printf(";\n    return x + (x * t) * r;\n}\n");
    } else if (tur_sin) {
        printf("static inline float cekirdek_sin(float x) {\n    float t = x * x;\n    float q = %.9ef", (double)(float)c[n]);
        for (int j = n - 1; j >= 0; j--) printf(";\n    q = q * t + %.9ef", (double)(float)c[j]);
        printf(";\n    return x * q;\n}\n");
    } else {
        printf("static inline float uret_expf(float x) {\n");
        printf("    /* aralik indirgeme: x = k ln2 + r, |r| <= ln2/2; ln2 iki parca (Cody-Waite) */\n");
        printf("    float k = __builtin_roundf(x * 1.44269504f);\n");
        printf("    float r = x - k * 0.693145752f;\n    r = r - k * 1.42860677e-6f;\n");
        printf("    float p = %.9ef", (double)(float)c[n]);
        for (int j = n - 1; j >= 0; j--) printf(";\n    p = p * r + %.9ef", (double)(float)c[j]);
        printf(";\n    /* 2^k: ussu dogrudan yaz (Ders 5.18) */\n");
        printf("    int ki = (int)k; union { float f; unsigned u; } s = {.u = (unsigned)(ki + 127) << 23};\n    return p * s.f;\n}\n");
    }
    return 0;
}
```

</details>

