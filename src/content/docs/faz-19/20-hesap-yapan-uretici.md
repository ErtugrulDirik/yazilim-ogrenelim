---
title: "19.20 Hesap yapan üretici"
description: "Ders 5.14'te elle hesapladığımız sabite bölme sihirli sayılarını her bölen için hesaplayan bir üretici: en küçük p için m = ⌈2^p / d⌉ ve hata e = m·d − 2^p ≤ 2^(p−W) koşulu, koşulun neden yeterli olduğunun dört satırlık ispatı, m W+1 bit gerektirdiğinde 'ek' düzeltmesi; işaretli bölme için Hacker's Delight'ın algoritması; 15 bölenin 32 bitte 2³² girdinin tamamıyla, 64 bitte 10⁸ rastgele ve sınır girdisiyle sınanması; Clang'ın aynı bölenler için ürettiği sabitlerle karşılaştırma; 641'in 2³² + 1'i bölmesinin (Euler, 1732) üreticide e = 1 olarak görünmesi; aramanın (Ders 19.11), ispatlamanın (Ders 19.8) ve hesaplamanın üç yolunun karşılaştırması."
---

Ders 5.14'te `x / 3`'ün neden `(x · 0xAAAAAAAB) >> 33` olduğunu elle bulduk ve bir programla bütün 2³² girdide denedik. Ders 19.8'de aynı eşitliği SMT ile ispatlamaya çalıştık ve Z3 dokuz dakikada sonuç veremedi. Ders 19.11'de sabiti bir taslağın deliği olarak **sentezledik**: 16 bitte birkaç saniye, 20 bitte 81 saniye. Bu ders dördüncü yolu gösteriyor ve onun neden doğru yol olduğunu: sabiti ne aramak ne de ispatlamak, bir **teoremin** koşulundan doğrudan **hesaplamak**. Bu, derleyicilerin yaptığı şey (Granlund ve Montgomery, PLDI 1994) ve libdivide gibi kütüphanelerin çalışma anında yaptığı şey.

---

## 1. Teorem

*W* bitlik işaretsiz *x* ve *d* ≥ 1 için ⌊*x* / *d*⌋'yi bir çarpma ve bir kaydırmayla hesaplamak istiyoruz: ⌊*x* · *m* / 2ᵖ⌋. *m*'yi 2ᵖ / *d*'ye yakın, biraz büyük seçelim: *m* = ⌈2ᵖ / *d*⌉ ve **hata** *e* = *m* · *d* − 2ᵖ (0 ≤ *e* < *d*).

**Teorem.** *e* ≤ 2^(*p*−*W*) ise her 0 ≤ *x* < 2^*W* için ⌊*x m* / 2ᵖ⌋ = ⌊*x* / *d*⌋.

**İspat.** *x m* / 2ᵖ = *x* (2ᵖ + *e*) / (*d* · 2ᵖ) = *x* / *d* + *x e* / (*d* · 2ᵖ). İkinci terim negatif değil ve *x* < 2^*W* olduğu için *x e* / (*d* · 2ᵖ) < 2^*W* · 2^(*p*−*W*) / (*d* · 2ᵖ) = 1 / *d*. *x* / *d*'nin kesirli kısmı en fazla (*d* − 1) / *d*; ona 1 / *d*'den küçük bir sayı eklemek toplamı bir sonraki tamsayıya ulaştıramaz. Taban değişmez. ∎

Teorem bir **yeterli koşul** veriyor ve onu sağlayan sabitleri bulmak artık bir döngü: *p* = *W*'den başlayıp koşul sağlanana kadar artır. *p* = *W* + ⌈log₂ *d*⌉ her zaman sağlıyor (o zaman 2^(*p*−*W*) ≥ *d* > *e*), dolayısıyla döngü en fazla ⌈log₂ *d*⌉ + 1 adımda bitiyor. En küçük *p*, en küçük kaydırmayı ve çoğu zaman en küçük *m*'yi veriyor.

```c
/* Isaretsiz: en kucuk p >= W, m = tavan(2^p / d), e = m d - 2^p <= 2^(p - W) olsun.
   Teorem: o zaman her 0 <= x < 2^W icin taban(x m / 2^p) = taban(x / d).
   Ispat: x m / 2^p = x / d + x e / (d 2^p) ve x e / (d 2^p) < 2^W e / (d 2^p) <= 1 / d;
   x / d'nin kesirli kismi en fazla (d - 1) / d oldugu icin toplamin tabani degismez. */
typedef struct { int p, ek; u128 m; u128 e; } Sihir;
static Sihir isaretsiz(int W, uint64_t d) {
    Sihir s = {0, 0, 0, 0};
    for (int p = W; p <= W + log2_tavan(d); p++) {
        u128 iki_p = (u128)1 << p;
        u128 m = (iki_p + d - 1) / d, e = m * d - iki_p;
        if (e <= ((u128)1 << (p - W))) { s.p = p; s.m = m; s.e = e; break; }
    }
    s.ek = s.m >> W != 0;                                /* m W+1 bit: "ek" (add) duzeltmesi gerekir */
    return s;
}
```

Bir ayrıntı: *m* < 2^*W* ise *m* bir *W* bitlik yazmaca sığıyor ve kod tek çarpma: `(x · m) >> p` (64 bitte 128 bitlik çarpımın üst yarısı, AArch64'te `umulh`). *m* ≥ 2^*W* ise *m* **W + 1** bit; *m* = 2^*W* + *m′* yazıp *x m* = *x* · 2^*W* + *x m′*'yi taşmadan hesaplamak gerekiyor. Ders 5.14'ün "ek düzeltmesi": *t* = (*x m′*) >> *W*, sonra (*t* + ((*x* − *t*) >> 1)) >> (*p* − *W* − 1). Ortadaki `(x - t) >> 1` toplamanın taşmaması için (Ders 19.8'deki taşmasız ortalamanın bir hali).

```c
static void uret_u(int W, uint64_t d) {
    const char *T = W == 32 ? "uint32_t" : "uint64_t", *G = W == 32 ? "uint64_t" : "unsigned __int128";
    char mb[64], eb[64];
    if (!(d & (d - 1))) { printf("static inline %s bolu%llu(%s x) { return x >> %d; }   /* 2'nin kuvveti */\n", T, (unsigned long long)d, T, log2_tavan(d)); return; }
    Sihir s = isaretsiz(W, d);
    u128_yaz(s.m, mb); u128_yaz(s.e, eb);
    printf("/* x / %llu, %d bit isaretsiz: p = %d, m = tavan(2^%d / %llu) = %s, e = m*d - 2^p = %s <= 2^%d\n",
           (unsigned long long)d, W, s.p, s.p, (unsigned long long)d, mb, eb, s.p - W);
    if (!s.ek) {
        printf("   m %d bite sigiyor: q = (x * m) >> %d */\n", W, s.p);
        printf("static inline %s bolu%llu(%s x) { return (%s)(((%s)x * 0x%llxull) >> %d); }\n", T, (unsigned long long)d, T, T, G, (unsigned long long)s.m, s.p);
    } else {
        uint64_t mk = (uint64_t)(s.m - ((u128)1 << W));
        printf("   m %d+1 bit: m = 2^%d + 0x%llx; t = (x * (m - 2^%d)) >> %d, q = (t + ((x - t) >> 1)) >> %d */\n", W, W, (unsigned long long)mk, W, W, s.p - W - 1);
        printf("static inline %s bolu%llu(%s x) {\n    %s t = (%s)(((%s)x * 0x%llxull) >> %d);\n    return (t + ((x - t) >> 1)) >> %d;\n}\n",
               T, (unsigned long long)d, T, T, T, G, (unsigned long long)mk, W, s.p - W - 1);
    }
}
```

## 2. Çıktı

```text
$ ./bolen u 32 3
/* x / 3, 32 bit isaretsiz: p = 33, m = tavan(2^33 / 3) = 2863311531, e = m*d - 2^p = 1 <= 2^1
   m 32 bite sigiyor: q = (x * m) >> 33 */
static inline uint32_t bolu3(uint32_t x) { return (uint32_t)(((uint64_t)x * 0xaaaaaaabull) >> 33); }
$ ./bolen u 32 7
/* x / 7, 32 bit isaretsiz: p = 35, m = tavan(2^35 / 7) = 4908534053, e = m*d - 2^p = 3 <= 2^3
   m 32+1 bit: m = 2^32 + 0x24924925; t = (x * (m - 2^32)) >> 32, q = (t + ((x - t) >> 1)) >> 2 */
static inline uint32_t bolu7(uint32_t x) {
    uint32_t t = (uint32_t)(((uint64_t)x * 0x24924925ull) >> 32);
    return (t + ((x - t) >> 1)) >> 2;
}
$ ./bolen u 64 7
/* x / 7, 64 bit isaretsiz: p = 67, m = tavan(2^67 / 7) = 21081993227096630419, e = m*d - 2^p = 5 <= 2^3
   m 64+1 bit: m = 2^64 + 0x2492492492492493; t = (x * (m - 2^64)) >> 64, q = (t + ((x - t) >> 1)) >> 2 */
static inline uint64_t bolu7(uint64_t x) {
    uint64_t t = (uint64_t)(((unsigned __int128)x * 0x2492492492492493ull) >> 64);
    return (t + ((x - t) >> 1)) >> 2;
}
```

Her çıktı, doğruluğunun **gerekçesini** yorum olarak taşıyor: *p*, *m*, *e* ve teoremin koşulu. Okuyan biri (ya da Ders 19.23'teki bağımsız bir denetleyici) bu üç sayıyla teoremi kontrol edebilir; üreticiye güvenmesi gerekmiyor. Bu, **ispat taşıyan kod** (proof-carrying code; Necula, POPL 1997) fikrinin en küçük örneği.

```text
$ ./bolen tablo 32
```

| *d* | *p* | *m* | *e* | ek? |
| --- | --- | --- | --- | --- |
| 3 | 33 | 2 863 311 531 | 1 | |
| 5 | 34 | 3 435 973 837 | 1 | |
| 6 | 34 | 2 863 311 531 | 2 | |
| 7 | 35 | 4 908 534 053 | 3 | evet |
| 9 | 33 | 954 437 177 | 1 | |
| 10 | 35 | 3 435 973 837 | 2 | |
| 11 | 35 | 3 123 612 579 | 1 | |
| 12 | 35 | 2 863 311 531 | 4 | |
| 13 | 34 | 1 321 528 399 | 3 | |
| 25 | 35 | 1 374 389 535 | 7 | |
| 100 | 37 | 1 374 389 535 | 28 | |
| 641 | 32 | 6 700 417 | 1 | |
| 1000 | 38 | 274 877 907 | 56 | |
| 1 000 000 007 | 62 | 4 611 685 987 | 854 414 005 | evet |
| 2 147 483 647 | 63 | 4 294 967 299 | 2 147 483 645 | evet |

İlginç satırlar:

- **6, 12 = 3 · 2ᵏ**: *m* 3'ünkiyle aynı, *p* biraz büyük. Bölmek 2'nin kuvvetine bölmekle 3'e bölmenin birleşimi; üretici bunu ayrıca bilmiyor, teorem kendiliğinden buluyor.
- **641**: *p* = 32, yani hiç kaydırma yok, ve *e* = 1. Çünkü 641 · 6 700 417 = 2³² + 1: Euler'in 1732'de bulduğu, Fermat'nın beşinci sayısının (2³² + 1) asal olmadığını gösteren çarpanlara ayırma. Sihirli sayı tablosunda bir sayı kuramı sonucu.
- **7, 10⁹ + 7, 2³¹ − 1**: *m* 33 bit; ek düzeltmesi gerekiyor. 7'nin "zor" olduğunu Ders 5.14'te deneyerek bulmuştuk; teorem onu bir tablo satırına indiriyor.

## 3. İşaretli bölme

C'nin işaretli bölmesi sıfıra doğru yuvarlıyor (−7 / 2 = −3). Hacker's Delight'ın (Warren, §10.3) algoritması önce |*n*ₖ|'yi (−2^(W−1) ile 2^(W−1) − 1 arasında *d* ile bölündüğünde kalanı *d* − 1 olan en büyük sayıyı) hesaplıyor, sonra 2ᵖ / |*n*ₖ| ve 2ᵖ / *d* bölümlerini *p* her arttığında ikiyle çarpıp güncelleyerek koşul sağlanana kadar ilerliyor. Sonuç bir işaretli *M* ve bir kaydırma *s*; *M* negatif çıkarsa (ör. *d* = 7'de *M* = 0x92492493 işaretli yorumda negatif) çarpımın üstüne *x* ekleniyor, en sonda negatif bölümlere 1 eklenerek sıfıra doğru yuvarlama sağlanıyor:

```c
/* Isaretli (Hacker's Delight, Sekil 10-1): d >= 2 icin M ve s; q = mulhs(M, x) [+ x], >> s, sonra negatifse +1 */
static void isaretli(int W, int64_t d, int64_t *M, int *sh) {
    u128 iki = (u128)1 << (W - 1);
    u128 ad = d < 0 ? -(u128)d : (u128)d;
    u128 t = iki + ((uint64_t)d >> 63);
    u128 anc = t - 1 - t % ad;                           /* |nc| */
    int p = W - 1;
    u128 q1 = iki / anc, r1 = iki - q1 * anc, q2 = iki / ad, r2 = iki - q2 * ad, delta;
    u128 mask = W == 64 ? ~(u128)0 >> 64 : ((u128)1 << W) - 1;
    do {
        p++;
        q1 = (2 * q1) & mask; r1 = (2 * r1) & mask;
        if (r1 >= anc) { q1 = (q1 + 1) & mask; r1 = (r1 - anc) & mask; }
        q2 = (2 * q2) & mask; r2 = (2 * r2) & mask;
        if (r2 >= ad) { q2 = (q2 + 1) & mask; r2 = (r2 - ad) & mask; }
        delta = ad - r2;
    } while (q1 < delta || (q1 == delta && r1 == 0));
    u128 m = (q2 + 1) & mask;
    *M = W == 32 ? (int64_t)(int32_t)(uint32_t)m : (int64_t)(uint64_t)m;
    if (d < 0) *M = -*M;
    *sh = p - W;
}
```

```text
$ ./bolen s 32 7
/* x / 7, 32 bit isaretli: M = -1840700269 (0x92492493), s = 2, M < 0 oldugu icin x eklenir */
static inline int32_t bolus7(int32_t x) {
    int32_t q = (int32_t)(((int64_t)x * -1840700269ll) >> 32) + x;
    q >>= 2;
    return q + (int32_t)((uint32_t)q >> 31);   /* negatifse 1 ekle: sifira dogru */
}
```

## 4. Sınama

Teorem yeterli; peki kod teoremi doğru uyguluyor mu? Üreticinin kendisi hata yapabilir (bir kaydırmayı bir eksik yazmak, bir işareti karıştırmak). 15 bölen için üretilen 45 fonksiyon (32 bit işaretsiz, 32 bit işaretli, 64 bit işaretsiz) şöyle sınandı: 32 bitte 2³² girdinin **hepsi**, 64 bitte 10⁸ rastgele girdi (dörtte birinden fazlası küçük sayılar: `r() >> (r() & 63)`) ve dokuz sınır girdisi (0, 1, *d* − 1, *d*, *d* + 1, 2⁶⁴ − 1, 2⁶⁴ − 2, *d*'nin 2⁶⁴'ten küçük en büyük katı ve bir eksiği). Referans, bölenin `volatile` bir değişkenden okunduğu gerçek bir `udiv`/`sdiv` (derleyicinin kendi sihirli sayısını kullanması engelleniyor; Ders 19.8'deki gibi):

```text
$ ./sina_uret.sh
```

| *d* | 32 bit işaretsiz, 2³² girdi: hata | 32 bit işaretli, 2³² girdi: hata | 64 bit işaretsiz, 10⁸ + 9 girdi: hata |
| --- | --- | --- | --- |
| 3 | 0 | 0 | 0 |
| 5 | 0 | 0 | 0 |
| 6 | 0 | 0 | 0 |
| 7 | 0 | 0 | 0 |
| 9 | 0 | 0 | 0 |
| 10 | 0 | 0 | 0 |
| 11 | 0 | 0 | 0 |
| 12 | 0 | 0 | 0 |
| 13 | 0 | 0 | 0 |
| 25 | 0 | 0 | 0 |
| 100 | 0 | 0 | 0 |
| 641 | 0 | 0 | 0 |
| 1000 | 0 | 0 | 0 |
| 1 000 000 007 | 0 | 0 | 0 |
| 2 147 483 647 | 0 | 0 | 0 |

Toplam 1 dakika 33 saniye: 30 × 2³² ≈ 1,3 · 10¹¹ bölme ve 1,5 · 10⁹ 64 bitlik deneme, sıfır hata. 32 bitte bu bir **ispat** (girdi uzayının tamamı); 64 bitte ise yalnızca sınama. 64 bitin güvencesi teoremden ve üretici çıktısının taşıdığı üç sayının denetiminden geliyor (Ders 19.23 bu denetimi ayrı bir programla yapıyor).

## 5. Derleyici ne yapıyor?

Aynı bölenler için Clang'ın ürettiği sabitler:

```text
== uint32_t x / 3
	mov	w8, #43691                      ; =0xaaab
	movk	w8, #43690, lsl #16
	umull	x8, w0, w8
	lsr	x0, x8, #33
== uint32_t x / 7
	mov	w8, #18725                      ; =0x4925
	movk	w8, #9362, lsl #16
	umull	x8, w0, w8
	lsr	x8, x8, #32
	sub	w9, w0, w8
	add	w8, w8, w9, lsr #1
	lsr	w0, w8, #2
== uint32_t x / 641
	mov	w8, #15745                      ; =0x3d81
	movk	w8, #102, lsl #16
	umull	x8, w0, w8
	lsr	x0, x8, #32
== uint32_t x / 1000000007
	mov	w8, #48739                      ; =0xbe63
	movk	w8, #4832, lsl #16
	umull	x8, w0, w8
	lsr	x8, x8, #32
	sub	w9, w0, w8
	add	w8, w8, w9, lsr #1
	lsr	w0, w8, #29
== uint64_t x / 7
	mov	x8, #9363                       ; =0x2493
	movk	x8, #37449, lsl #16
	movk	x8, #18724, lsl #32
	movk	x8, #9362, lsl #48
	umulh	x8, x0, x8
	sub	x9, x0, x8
	add	x8, x8, x9, lsr #1
	lsr	x0, x8, #2
== int32_t x / 7
	mov	w8, #9363                       ; =0x2493
	movk	w8, #37449, lsl #16
	smull	x8, w0, w8
	lsr	x8, x8, #32
	add	w8, w8, w0
	asr	w9, w8, #2
	add	w0, w9, w8, lsr #31
```

(`ret`'ler çıkarıldı.) Altısı da üreticininkiyle **aynı**: 3 için `0xAAAAAAAB >> 33`; 7 için `0x24924925` ve ek düzeltmesi, son kaydırma 2; 641 için `0x663D81` (= 6 700 417, kaydırma 32: yalnızca çarpımın üst yarısı); 10⁹ + 7 için `0x12E0BE63` (= *m* − 2³²) ve son kaydırma 29 (= *p* − *W* − 1 = 62 − 32 − 1); 64 bitte 7 için `0x2492492492492493` ve `umulh`; işaretli 7 için `0x92492493`, `+ x`, `asr #2` ve işaret biti eklemesi (`add w0, w9, w8, lsr #31`). LLVM'in `UnsignedDivisionByConstantInfo` sınıfı aynı teoremin bir uygulaması; GCC'de `choose_multiplier` fonksiyonu. Bir derleyicinin bu kısmı, bu dersin aracından farklı değil.

## 6. Üç yolun karşılaştırması

Aynı problemi bu fazda dört kez çözdük:

| yol | ders | 32 bit sabit | 64 bit sabit | güven |
| --- | --- | --- | --- | --- |
| kaba kuvvet sınama | 5.14, 19.8 | 2³² girdi, 2–4 s | imkânsız (2⁶⁴ girdi) | ispat, ama yalnızca 32 bitte |
| SMT ile ispat | 19.8 | Z3 9 dakikada bitmedi | denenmedi | ispat (bitseydi) |
| sentez (CEGIS + taslak) | 19.11 | 20 bitte 81 s; 32 bitte pratik değil | imkânsız | ispat (doğrulayıcı bitseydi) |
| **hesap (teorem)** | 19.20 | mikrosaniye | mikrosaniye | ispat: teorem + üç sayının denetimi |

Arama ve çözücüler, problemin yapısını **bilmediğimiz** durumlar için. Yapıyı bildiğimizde (bu durumda: çarpma ile bölme arasındaki ilişkinin bir eşitsizliği) matematik aramanın yerini alıyor ve hem daha hızlı hem daha güvenilir. Bu fazın genel dersi de bu: türetilmiş kod üretmenin en iyi yolu, problemin matematiğini üreticinin **içine** koymak. FFTW'nin cebiri (19.16), SPIRAL'in Kronecker kimlikleri (19.17), polihedral modelin Fourier–Motzkin'i (19.12–19.14) ve sıradaki derste Chebyshev'in eşit salınım teoremi (19.21) aynı fikrin örnekleri.

---

## Alıştırmalar

**1** – Teoremin koşulu *e* ≤ 2^(*p*−*W*) yerine *e* < 2^(*p*−*W*) olsaydı tablo değişir miydi? Koşulun eşitlik halinin gerçekten gerekli olduğu bir bölen bul.

**2** – *x* yalnızca 0 ≤ *x* < 2¹⁶ değerlerini alıyorsa (*W* = 16, ama 32 bitlik yazmaçlarda) `x / 7` için ek düzeltmesi gerekir mi? Teoremi *W* = 16 ile uygula.

**3** – `x % d` (kalan) için ne üretilmeli? Kaç komut?

**4** – *d* çalışma anında bilinen ama döngü boyunca sabit bir sayıysa (ör. bir hash tablosunun boyu), sihirli sayıyı ne zaman ve nasıl hesaplarsın? libdivide'ın yaklaşımını tarif et.

<details>
<summary>Cevaplar</summary>

**1** – 2 ile 10⁶ arasındaki bölenlerin yalnızca 11'inde fark var:

```text
d = 641: <= ile p = 32, < ile p = 42
d = 1282: <= ile p = 33, < ile p = 43
d = 2564: <= ile p = 34, < ile p = 44
...
11 bolende fark
```

Hepsi 641 · 2ᵏ. 641'de *p* = 32 için *e* = 1 = 2⁰ = 2^(*p*−*W*): eşitlik durumu. Kesin eşitsizlik isteseydik *p* 42'ye çıkardı ve *m* çok daha büyük olurdu. İspat *x* < 2^*W* kesin eşitsizliğini kullandığı için *e* = 2^(*p*−*W*) da yeterli; `<=` doğru ve en iyi seçim. Eşitliğin ne kadar nadir olduğu da sayı kuramından geliyor: *e* = 2^(*p*−*W*) ancak *m d* = 2ᵖ + 2^(*p*−*W*) = 2^(*p*−*W*) (2^*W* + 1), yani *d*'nin 2^*W* + 1'i bölmesiyle mümkün. 2³² + 1 = 641 · 6 700 417 ve bu iki asaldan başka böleni yok.

**2** – *W* = 16: *p* = 16'dan başla. *p* = 19 için *m* = ⌈2¹⁹ / 7⌉ = 74 899, *e* = 74 899 · 7 − 524 288 = 5, 2^(19−16) = 8: koşul sağlanıyor. *m* = 74 899 < 2³², dolayısıyla 32 bitlik bir çarpmada ek düzeltmesi **gerekmez**: `(x * 74899) >> 19`. Girdi aralığını bilmek kodu basitleştiriyor; derleyiciler bu yüzden değer aralığı analizinden (Ders 17.19) yararlanıyor. (Ders 19.11'deki taslak 16 bitte 0x12493 = 74 899 ve *S* = 19'u bulmuştu.)

**3** – *r* = *x* − *q* · *d*: bölümü hesapla, `msub` ile (AArch64'te tek komut: `msub r, q, d, x`) çıkar. Toplam: bölüm komutları + 1 (*d* sabit olduğu için çoğu zaman `mov` + `msub`). Bölen 2'nin kuvvetiyse `x & (d − 1)`.

**4** – Bölen her değiştiğinde (bir kez) sihirli sayıyı hesapla, bir yapıya (*m*, *p*, ek bayrağı) koy ve her bölmede o yapıyı kullan. libdivide bunu yapıyor: `libdivide_u32_gen(d)` yukarıdaki döngünün benzerini çalıştırıyor (128 bitlik ara işlemlerle), `libdivide_u32_do(x, &yapi)` bayrağa göre iki koddan birini seçiyor. Hesap bir bölmeden pahalı ama milyonlarca bölmeye yayılınca bedava; bir "çalışma anı üreticisi", Ders 20'deki kısmi değerlendirmenin bir önizlemesi.

</details>

---

## Kaynaklar

- Torbjörn Granlund ve Peter L. Montgomery, "Division by Invariant Integers using Multiplication", *PLDI* 1994.
- Henry S. Warren, *Hacker's Delight*, 2. baskı, 2013, Bölüm 10.
- Niels Möller ve Torbjörn Granlund, "Improved Division by Invariant Integers", *IEEE Transactions on Computers* 60(2), 2011.
- Daniel Lemire, Owen Kaser ve Nathan Kurz, "Faster Remainder by Direct Computation: Applications to Compilers and Software Libraries", *Software: Practice and Experience* 49(6), 2019.
- George C. Necula, "Proof-Carrying Code", *POPL* 1997.
- ridiculous_fish, libdivide (libdivide.com).

**Sıradaki ders:** Sayısal çekirdek üretimi. Remez algoritmasıyla en iyi polinom yaklaşımı, Horner biçiminde `sin` ve `exp` çekirdekleri ve bütün float girdilerde ulp hatasının ölçülmesi.

---

## Ek: bolen'in tam kaynağı

<details>
<summary>bolen.c</summary>

```c
/* bolen.c: sabite bolme icin sihirli sayiyi hesaplayan ve C kodu ureten arac (Ders 19.20).
   bolen u W d       isaretsiz W bitlik (32 ya da 64) x / d icin C fonksiyonu ve dogruluk gerekcesi
   bolen s W d       isaretli (C'nin sifira dogru bolmesi)
   bolen tablo W     birkac bolen icin ozet
   bolen sertifika W a b   a <= d <= b icin "d m p" satirlari */
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
typedef unsigned __int128 u128;
static int log2_tavan(uint64_t d) { int l = 0; while ((u128)1 << l < d) l++; return l; }
static void u128_yaz(u128 x, char *b) {                  /* ondalik */
    char t[64]; int n = 0;
    if (!x) { strcpy(b, "0"); return; }
    while (x) { t[n++] = '0' + (int)(x % 10); x /= 10; }
    for (int i = 0; i < n; i++) b[i] = t[n - 1 - i];
    b[n] = 0;
}
/* Isaretsiz: en kucuk p >= W, m = tavan(2^p / d), e = m d - 2^p <= 2^(p - W) olsun.
   Teorem: o zaman her 0 <= x < 2^W icin taban(x m / 2^p) = taban(x / d).
   Ispat: x m / 2^p = x / d + x e / (d 2^p) ve x e / (d 2^p) < 2^W e / (d 2^p) <= 1 / d;
   x / d'nin kesirli kismi en fazla (d - 1) / d oldugu icin toplamin tabani degismez. */
typedef struct { int p, ek; u128 m; u128 e; } Sihir;
static Sihir isaretsiz(int W, uint64_t d) {
    Sihir s = {0, 0, 0, 0};
    for (int p = W; p <= W + log2_tavan(d); p++) {
        u128 iki_p = (u128)1 << p;
        u128 m = (iki_p + d - 1) / d, e = m * d - iki_p;
        if (e <= ((u128)1 << (p - W))) { s.p = p; s.m = m; s.e = e; break; }
    }
    s.ek = s.m >> W != 0;                                /* m W+1 bit: "ek" (add) duzeltmesi gerekir */
    return s;
}
static void uret_u(int W, uint64_t d) {
    const char *T = W == 32 ? "uint32_t" : "uint64_t", *G = W == 32 ? "uint64_t" : "unsigned __int128";
    char mb[64], eb[64];
    if (!(d & (d - 1))) { printf("static inline %s bolu%llu(%s x) { return x >> %d; }   /* 2'nin kuvveti */\n", T, (unsigned long long)d, T, log2_tavan(d)); return; }
    Sihir s = isaretsiz(W, d);
    u128_yaz(s.m, mb); u128_yaz(s.e, eb);
    printf("/* x / %llu, %d bit isaretsiz: p = %d, m = tavan(2^%d / %llu) = %s, e = m*d - 2^p = %s <= 2^%d\n",
           (unsigned long long)d, W, s.p, s.p, (unsigned long long)d, mb, eb, s.p - W);
    if (!s.ek) {
        printf("   m %d bite sigiyor: q = (x * m) >> %d */\n", W, s.p);
        printf("static inline %s bolu%llu(%s x) { return (%s)(((%s)x * 0x%llxull) >> %d); }\n", T, (unsigned long long)d, T, T, G, (unsigned long long)s.m, s.p);
    } else {
        uint64_t mk = (uint64_t)(s.m - ((u128)1 << W));
        printf("   m %d+1 bit: m = 2^%d + 0x%llx; t = (x * (m - 2^%d)) >> %d, q = (t + ((x - t) >> 1)) >> %d */\n", W, W, (unsigned long long)mk, W, W, s.p - W - 1);
        printf("static inline %s bolu%llu(%s x) {\n    %s t = (%s)(((%s)x * 0x%llxull) >> %d);\n    return (t + ((x - t) >> 1)) >> %d;\n}\n",
               T, (unsigned long long)d, T, T, T, G, (unsigned long long)mk, W, s.p - W - 1);
    }
}
/* Isaretli (Hacker's Delight, Sekil 10-1): d >= 2 icin M ve s; q = mulhs(M, x) [+ x], >> s, sonra negatifse +1 */
static void isaretli(int W, int64_t d, int64_t *M, int *sh) {
    u128 iki = (u128)1 << (W - 1);
    u128 ad = d < 0 ? -(u128)d : (u128)d;
    u128 t = iki + ((uint64_t)d >> 63);
    u128 anc = t - 1 - t % ad;                           /* |nc| */
    int p = W - 1;
    u128 q1 = iki / anc, r1 = iki - q1 * anc, q2 = iki / ad, r2 = iki - q2 * ad, delta;
    u128 mask = W == 64 ? ~(u128)0 >> 64 : ((u128)1 << W) - 1;
    do {
        p++;
        q1 = (2 * q1) & mask; r1 = (2 * r1) & mask;
        if (r1 >= anc) { q1 = (q1 + 1) & mask; r1 = (r1 - anc) & mask; }
        q2 = (2 * q2) & mask; r2 = (2 * r2) & mask;
        if (r2 >= ad) { q2 = (q2 + 1) & mask; r2 = (r2 - ad) & mask; }
        delta = ad - r2;
    } while (q1 < delta || (q1 == delta && r1 == 0));
    u128 m = (q2 + 1) & mask;
    *M = W == 32 ? (int64_t)(int32_t)(uint32_t)m : (int64_t)(uint64_t)m;
    if (d < 0) *M = -*M;
    *sh = p - W;
}
static void uret_s(int W, int64_t d) {
    const char *T = W == 32 ? "int32_t" : "int64_t", *G = W == 32 ? "int64_t" : "__int128";
    int64_t M; int sh;
    isaretli(W, d, &M, &sh);
    int ek = d > 0 && M < 0;
    printf("/* x / %lld, %d bit isaretli: M = %lld (0x%llx), s = %d%s */\n", (long long)d, W, (long long)M,
           (unsigned long long)(W == 32 ? (uint32_t)M : (uint64_t)M), sh, ek ? ", M < 0 oldugu icin x eklenir" : "");
    printf("static inline %s bolus%lld(%s x) {\n    %s q = (%s)(((%s)x * %lldll) >> %d)%s;\n    q >>= %d;\n    return q + (%s)((u%s)q >> %d);   /* negatifse 1 ekle: sifira dogru */\n}\n",
           T, (long long)d, T, T, T, G, (long long)M, W, ek ? " + x" : "", sh, T, T + 0, W - 1);
}
int main(int argc, char **argv) {
    if (argc == 4 && (argv[1][0] == 'u' || argv[1][0] == 's')) {
        int W = atoi(argv[2]);
        if (argv[1][0] == 'u') uret_u(W, strtoull(argv[3], 0, 10)); else uret_s(W, strtoll(argv[3], 0, 10));
        return 0;
    }
    if (argc == 5 && !strcmp(argv[1], "sertifika")) {   /* her d icin "d m p" satiri (Ders 19.23'un denetleyicisine) */
        int W = atoi(argv[2]); uint64_t a = strtoull(argv[3], 0, 10), b = strtoull(argv[4], 0, 10);
        for (uint64_t d = a; d <= b; d++) { if (!(d & (d - 1))) continue; Sihir s = isaretsiz(W, d); char mb[64]; u128_yaz(s.m, mb); printf("%llu %s %d\n", (unsigned long long)d, mb, s.p); }
        return 0;
    }
    if (argc == 3 && !strcmp(argv[1], "tablo")) {
        int W = atoi(argv[2]);
        uint64_t ds[] = {3, 5, 6, 7, 9, 10, 11, 12, 13, 25, 100, 641, 1000, 1000000007ull, 2147483647ull};
        printf("| d | p | m | e | ek? |\n| --- | --- | --- | --- | --- |\n");
        for (unsigned i = 0; i < sizeof ds / sizeof *ds; i++) {
            Sihir s = isaretsiz(W, ds[i]); char mb[64], eb[64]; u128_yaz(s.m, mb); u128_yaz(s.e, eb);
            printf("| %llu | %d | %s | %s | %s |\n", (unsigned long long)ds[i], s.p, mb, eb, s.ek ? "evet" : "");
        }
        return 0;
    }
    fprintf(stderr, "kullanim: bolen u|s W d | bolen tablo W\n");
    return 2;
}
```

</details>

