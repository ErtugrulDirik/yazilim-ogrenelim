---
title: "19.24 Faz projesi"
description: "Fazın bütün araçlarını tek bir üreticide birleştirmek: bir görüntü işleme hattını matematiksel tanımından alıp e-graph ile sadeleştiren (simetrik filtre katsayılarını çarpanlarına ayırmak, ölü terimleri silmek), sadeleştirmeyi Z3 ile gerçel sayılarda ispatlayan, sınır çıkarımıyla şeritli, satır içi ve kök zamanlamalar için NEON FMA ve Grand Central Dispatch kodu üreten, 160 zamanlamayı ölçerek ayarlayan ve her adayı kaynak ifadelerden üretilmiş çift duyarlıklı bir referansla karşılaştıran 630 satırlık 'sinyal' aracı; 2048 × 2048 bulanıklaştırma + keskinleştirmede en iyi zamanlamanın 0,53 ms, saf kök zamanlamanın 2,38 ms, en kötünün 2,98 ms olması; bilerek eklenen yanlış bir kuralın Z3 tarafından yakalanması; maliyet modelinin FMA'yı bilmemesi yüzünden sadeleştirmenin hızı yalnızca ±%10 değiştirip hatayı yarıya indirmesi; Faz 19'un özeti."
---

Faz 19 her derste bir araç kurdu: kural motoru (19.2–19.4), e-graph (19.5–19.6), çözücüler (19.7–19.8), arama ve sentez (19.9–19.11), polihedral model ve ILP (19.12–19.15), dönüşüm üreticileri (19.16–19.18), otomatik ayarlama (19.19), hesap yapan üreticiler (19.20–19.22) ve çeviri doğrulaması (19.23). Proje bunları **tek bir hatta** birleştiriyor: bir görüntü işleme programının matematiksel tanımı girdi, doğrulanmış, sadeleştirilmiş, ayarlanmış SIMD C kodu çıktı. Her adım fazın bir dersinden geliyor ve her adımın çıktısı bir sonrakinin girdisi.

---

## 1. Mimari

```text
  hat.sy ──► ayrıştır ──► her aşama için e-graph ──► Z3: kaynak = sade ? ──► sınır çıkarımı
  (DSL)       (hat.c)      (sadelestir.c, 19.6)      (dogrula.c, 19.23)       (uret.c, 19.18)
                                                         │ hayır: kaynak ifadeye dön
                                                         ▼
                 en iyi zamanlama ◄── ölç ◄── derle ◄── C + NEON + GCD kodu ◄── zamanlama uzayı
                 (sinyal.c, 19.19)   (surucu.c: hat ile hat_ref karşılaştırması)    (kök / satır içi / şerit,
                                                                                    şerit boyu, vektör, açma, paralel)
```

`sinyal` beş C dosyası (634 satır) ve bir sürücüden oluşuyor:

| dosya | satır | ders | iş |
| --- | --- | --- | --- |
| `sinyal.h` | 35 | | ortak tanımlar |
| `hat.c` | 92 | 18.4, 15 | DSL ayrıştırıcısı |
| `sadelestir.c` | 209 | 19.5, 19.6 | gerçel aritmetikte eşitlik doygunluğu ve maliyetle çıkarım |
| `dogrula.c` | 36 | 19.8, 19.23 | sadeleştirmenin Z3 ile ispatı |
| `uret.c` | 135 | 19.14, 19.17, 19.18 | sınır çıkarımı, NEON FMA kod üretimi, şeritler, GCD |
| `sinyal.c` | 97 | 19.19 | ana akış, zamanlama araması |
| `surucu.c` | 26 | 18.19, 19.4 | üretilen kodu referansla karşılaştırma ve ölçme |

## 2. Dil

Bir hat, bir girdi görüntüsü ve sırayla tanımlanan aşamalardan oluşuyor. Her aşama, önceki aşamaların (ve girdinin) göreli kaydırmalardaki değerlerinin bir ifadesi; son aşama çıktı. Ders 19.18'deki Halide tarzı dil, sabitlerle:

```text
# bulanik.sy: ayrilabilir 3x3 Gauss bulaniklastirmasi ve keskinlestirme (unsharp mask)
girdi g
sabit k = 0.25
sabit m = 0.5
fonk yat = k * g(-1, 0) + m * g(0, 0) + k * g(1, 0)
fonk dik = k * yat(0, -1) + m * yat(0, 0) + k * yat(0, 1)
fonk cikti = g(0, 0) + 1.5 * (g(0, 0) - dik(0, 0)) + 0 * dik(0, 0)
```

Ayrılabilir 3 × 3 Gauss bulanıklaştırması (yatay ve dikey (1, 2, 1)/4) ve bir **keskinleştirme maskesi** (unsharp mask): görüntüye, kendisiyle bulanık halinin farkının 1,5 katını eklemek. Son terim (`0 * dik(0, 0)`) bilerek konmuş bir ölü terim: elle yazılmış hatlarda, parametreler değiştirilirken sıklıkla kalan türden.

```c
static int birincil(void) {
    bos();
    if (*p == '(') { p++; int e = toplamsal(); bos(); if (*p++ != ')') hata("')' bekleniyordu"); return e; }
    if (*p == '-') { p++; return ifade_yeni((Ifade){EKSI, birincil(), -1, 0, 0, 0, 0}); }
    if (isdigit((unsigned char)*p) || *p == '.') return ifade_yeni((Ifade){SAB, -1, -1, 0, 0, 0, strtod(p, (char **)&p)});
    const char *b = p;
    while (isalnum((unsigned char)*p) || *p == '_') p++;
    int n = (int)(p - b);
    if (!n) hata("ifade bekleniyordu");
    for (int i = 0; i < ns; i++) if ((int)strlen(sad[i]) == n && !strncmp(sad[i], b, n)) return ifade_yeni((Ifade){SAB, -1, -1, 0, 0, 0, sdeg[i]});
    for (int f = 0; f < na; f++)
        if ((int)strlen(A[f].ad) == n && !strncmp(A[f].ad, b, n)) {
            bos(); if (*p++ != '(') hata("'(' bekleniyordu");
            int dx = (int)strtol(p, (char **)&p, 10); bos(); if (*p++ != ',') hata("',' bekleniyordu");
            int dy = (int)strtol(p, (char **)&p, 10); bos(); if (*p++ != ')') hata("')' bekleniyordu");
            return ifade_yeni((Ifade){YUK, -1, -1, f, dx, dy, 0});
        }
    hata("bilinmeyen ad");
    return -1;
}
```

## 3. Sadeleştirme

Her aşamanın ifadesi Ders 19.6'nın motoruna veriliyor, bu kez tamsayılar yerine `double` sabitlerle. Kurallar halka aksiyomları:

```c
static const char *kural_metni[] = {
    "A + B -> B + A", "A * B -> B * A",
    "(A + B) + C -> A + (B + C)", "A + (B + C) -> (A + B) + C",
    "(A * B) * C -> A * (B * C)", "A * (B * C) -> (A * B) * C",
    "A * B + A * C -> A * (B + C)", "A * (B + C) -> A * B + A * C",
    "A - B -> A + -B", "A + -B -> A - B",
    "-A * B -> -(A * B)", "-(A * B) -> -A * B",
    "A + -A -> 0", "A - A -> 0", "--A -> A",
    "A * 1 -> A", "A * 0 -> 0", "A + 0 -> A",
    "A * B + A * C -> A * B",                             /* YANLIS kural: yalniz HATALI_KURAL ortam degiskeniyle (sinama icin) */
};
```

(Son kural bilerek **yanlış**; yalnızca `HATALI_KURAL` ortam değişkeniyle etkinleşiyor ve 5. bölümde kullanılıyor.) Maliyet modeli: çarpma 3, toplama/çıkarma/olumsuzlama 1, bellek yüklemesi 2, sabit 0. Bir aşamanın e-graph'ı Ders 19.6'daki gibi en fazla 8 tur ya da 50 000 e-düğüm büyüyor ve en ucuz terim çıkarılıyor:

```text
$ ./sinyal bulanik.sy -ara -o bulanik_en.c
== sadelestirme (e-graph) ve dogrulama (Z3, gercel sayilar)
  yat: 5 islem (3 carpma) -> 4 islem (2 carpma); 5 tur, 27 e-dugum; Z3: esit (ispat)
    once:  (((0.25 * g(-1, 0)) + (0.5 * g(0, 0))) + (0.25 * g(1, 0)))
    sonra: ((0.5 * g(0, 0)) + (0.25 * (g(-1, 0) + g(1, 0))))
  dik: 5 islem (3 carpma) -> 4 islem (2 carpma); 5 tur, 27 e-dugum; Z3: esit (ispat)
    once:  (((0.25 * yat(0, -1)) + (0.5 * yat(0, 0))) + (0.25 * yat(0, 1)))
    sonra: ((0.5 * yat(0, 0)) + (0.25 * (yat(0, -1) + yat(0, 1))))
  cikti: 5 islem (2 carpma) -> 3 islem (1 carpma); 7 tur, 135966 e-dugum; Z3: esit (ispat)
    once:  ((g(0, 0) + (1.5 * (g(0, 0) - dik(0, 0)))) + (0 * dik(0, 0)))
    sonra: (g(0, 0) + (1.5 * (g(0, 0) - dik(0, 0))))
```

İki sadeleştirme otomatik bulundu. Simetrik filtrenin katsayıları **çarpanlarına ayrıldı**: 0,25 · *a* + 0,25 · *b* = 0,25 · (*a* + *b*), bir çarpma tasarrufu. Bu, dağılma kuralının ters yönü ile değişmelilik ve birleşmeliliğin birlikte çalışmasını gerektiriyor (0,25'li iki terim ifadede yan yana değil). Ölü terim `0 * dik` silindi: `A * 0 -> 0` ve `A + 0 -> A`. `cikti` aşamasının e-graph'ı 7 turda 136 bin e-düğüme ulaştı: Ders 19.6'nın birleşmeli-değişmeli patlaması, beş terimli bir ifadede bile.

5 katsayılı bir binom filtresinde (1, 4, 6, 4, 1)/16 kazanç daha büyük:

```text
$ ./sinyal binom.sy ...
  yat: 9 islem (5 carpma) -> 7 islem (3 carpma); 6 tur, 206 e-dugum; Z3: esit (ispat)
    sonra: ((0.0625 * (g(-2, 0) + g(2, 0))) + ((0.375 * g(0, 0)) + (0.25 * (g(-1, 0) + g(1, 0)))))
  cikti: 6 islem (3 carpma) -> 2 islem (1 carpma); 8 tur, 172966 e-dugum; Z3: esit (ispat)
    once:  ((((2 * g(0, 0)) - dik(0, 0)) + (0.5 * dik(0, 0))) - (0.5 * dik(0, 0)))
    sonra: ((2 * g(0, 0)) - dik(0, 0))
```

## 4. Doğrulama: gerçel sayılar ve kayan nokta

Kurallar **gerçel sayılarda** doğru, `float`'ta değil: (*a* + *b*) + *c* ile *a* + (*b* + *c*) farklı yuvarlanabilir. Bu, derleyicilerin `-ffast-math` seçeneğinin yaptığı şey ve bilinçli bir seçim: sinyal işleme hatlarında sonuçların son bitleri değil, sinyalin kendisi önemli. Ama "gerçel sayılarda doğru" iddiasının kendisi ispatlanmalı. `dogrula.c` her yüklemeyi (`g(-1, 0)`, `yat(0, 1)`, ...) bağımsız bir gerçel değişken yapıp kaynak ile sadeleştirilmiş ifadenin eşitliğinin değilini Z3'e soruyor (Ders 19.23'ün çeviri doğrulaması, `Real` sıralamasıyla):

```c
/* dogrula.c: sadelestirmenin gercel sayilarda dogru oldugunu Z3 ile ispatlar (Ders 19.23).
   Her yukleme f(dx, dy) bagimsiz bir gercel degisken; iki ifade her atamada esit mi? */
#include <stdlib.h>
#include <string.h>
#include "sinyal.h"
static void smt(FILE *o, int e) {
    Ifade *x = &I[e];
    switch (x->op) {
    case SAB: if (x->c < 0) fprintf(o, "(- %.17g)", -x->c); else fprintf(o, "%.17g", x->c); return;
    case YUK: fprintf(o, "%s_%d_%d", A[x->f].ad, x->dx + 100, x->dy + 100); return;
    case EKSI: fprintf(o, "(- "); smt(o, x->a); fprintf(o, ")"); return;
    }
    fprintf(o, "(%c ", x->op == TOPLA ? '+' : x->op == CIKAR ? '-' : '*'); smt(o, x->a); fprintf(o, " "); smt(o, x->b); fprintf(o, ")");
}
static char ad[4096][24]; static int nad;
static void degiskenler(int e) {
    Ifade *x = &I[e];
    if (x->op == YUK) {
        char b[24]; snprintf(b, sizeof b, "%s_%d_%d", A[x->f].ad, x->dx + 100, x->dy + 100);
        for (int i = 0; i < nad; i++) if (!strcmp(ad[i], b)) return;
        strcpy(ad[nad++], b); return;
    }
    if (x->a >= 0) degiskenler(x->a);
    if (x->b >= 0) degiskenler(x->b);
}
int z3_esit(int a, int b) {
    FILE *o = fopen("sorgu.smt2", "w");
    nad = 0; degiskenler(a); degiskenler(b);
    for (int i = 0; i < nad; i++) fprintf(o, "(declare-const %s Real)\n", ad[i]);
    fprintf(o, "(assert (not (= "); smt(o, a); fprintf(o, " "); smt(o, b); fprintf(o, ")))\n(check-sat)\n");
    fclose(o);
    FILE *z = popen("z3 -T:30 sorgu.smt2", "r");
    char s[64] = ""; if (!fgets(s, sizeof s, z)) s[0] = 0;
    pclose(z);
    return !strncmp(s, "unsat", 5) ? 1 : !strncmp(s, "sat", 3) ? 0 : -1;
}
```

Gerçel aritmetikte polinom eşitliği karar verilebilir (Tarski; doğrusal olmayan gerçel aritmetik için Z3'ün `nlsat`'ı) ve bu ifadeler küçük: her sorgu milisaniyeler sürüyor. Doğrulanamayan bir sadeleştirme atılıyor ve aşamanın kaynak ifadesi kullanılıyor. Güvenlik ağını sınamak için yanlış kural (`A * B + A * C -> A * B`: ikinci terimi atıyor ve maliyeti düşürdüğü için çıkarım onu seviyor) açılınca:

```text
$ HATALI_KURAL=1 ./sinyal bulanik.sy -zaman "satir satir serit=16 vektor=1 acma=2 paralel=1"
sadelestirme dogrulanamadi; kaynak ifade kullaniliyor
sadelestirme dogrulanamadi; kaynak ifade kullaniliyor
sadelestirme dogrulanamadi; kaynak ifade kullaniliyor
  yat: 5 islem (3 carpma) -> 0 islem (0 carpma); 8 tur, 304 e-dugum; Z3: ESIT DEGIL
    sonra: g(-1, 0)
  dik: 5 islem (3 carpma) -> 0 islem (0 carpma); 8 tur, 304 e-dugum; Z3: ESIT DEGIL
    sonra: yat(0, -1)
  cikti: 5 islem (2 carpma) -> 0 islem (0 carpma); 8 tur, 197745 e-dugum; Z3: ESIT DEGIL
    sonra: g(0, 0)
```

Yanlış kural, diğer kurallarla birleşince her aşamayı tek bir yüklemeye indirdi; e-graph'ta her şey her şeye eşit oldu. Z3 üçünü de reddetti ve araç doğru (ama sadeleştirilmemiş) kodu üretti. Kural tabanına bir hata girdiğinde çıktı yavaşlıyor, yanlışlaşmıyor.

Kayan nokta farkı ayrıca ölçülüyor: sürücü, aynı dosyada kaynak ifadelerden **çift duyarlıkla**, bütün aşamaları kök olarak hesaplayan bir `hat_ref` üretiyor ve üretilen `hat`'ın çıktısıyla en büyük bağıl farkı buluyor. Bütün zamanlamalarda 8,5 · 10⁻⁸: float'ın duyarlığı düzeyinde. (İlk denemede girdiler 16 bitlik kesirlerdi ve bütün işlemler float'ta tam çıktığı için fark 0 ölçülmüştü; sınama verisi kesin olmayan değerlerle değiştirildi.)

## 5. Kod üretimi

Sınır çıkarımı Ders 19.18'deki gibi: çıktının bir noktası her aşamadan hangi göreli bölgeyi istiyor. Üç zamanlama kipi:

- **kök**: aşama bütün gereken bölge için, şeritlerden önce, bir tamponda;
- **satır içi**: tampon yok, tüketicinin ifadesine gömülü;
- **şerit**: çıktının her *S* satırlık şeridi için, şerit + kenar payı kadar.

Vektör kipinde ifade NEON'a çevriliyor ve iki kalıp **FMA**'ya dönüşüyor: *a* · *b* + *c* → `vfmaq_f32(c, a, b)`, *c* − *a* · *b* → `vfmsq_f32(c, a, b)`. İç döngü U kez açılıyor (bağımsız vektörler, Ders 11.3). Şeritler GCD'nin `dispatch_apply_f`'iyle çekirdeklere dağıtılıyor.

```c
static void yaz(int e, int dx, int dy, int v, int u, int ref) {   /* v: vektor; u: acma kaydirmasi (4u) */
    Ifade *x = &I[e];
    switch (x->op) {
    case SAB:
        if (v) fprintf(o, "vdupq_n_f32((float)%.9g)", x->c); else fprintf(o, ref ? "%.17g" : "(float)%.9g", x->c);
        return;
    case YUK: {
        int f = x->f, X = dx + x->dx, Y = dy + x->dy;
        if (f > 0 && !ref && kip_[f] == 1) { fprintf(o, "("); yaz(ifd(f), X, Y, v, u, ref); fprintf(o, ")"); return; }
        if (v) fprintf(o, "vld1q_f32(&%s_t[(y + %d - %s_y0) * %s_g + (x + %d - %s_x0)])", A[f].ad, Y, A[f].ad, A[f].ad, X + 4 * u, A[f].ad);
        else fprintf(o, "%s_t[(y + %d - %s_y0) * %s_g + (x + %d - %s_x0)]", A[f].ad, Y, A[f].ad, A[f].ad, X, A[f].ad);
        return;
    }
    case EKSI:
        if (v) { fprintf(o, "vnegq_f32("); yaz(x->a, dx, dy, v, u, ref); fprintf(o, ")"); }
        else { fprintf(o, "(-"); yaz(x->a, dx, dy, v, u, ref); fprintf(o, ")"); }
        return;
    }
    if (v) {
        Ifade *a = &I[x->a], *b = &I[x->b];
        if (x->op == TOPLA && (b->op == CARP || a->op == CARP)) {   /* a*b + c -> FMA */
            int m = b->op == CARP ? x->b : x->a, c = b->op == CARP ? x->a : x->b;
            fprintf(o, "vfmaq_f32("); yaz(c, dx, dy, v, u, ref); fprintf(o, ", "); yaz(I[m].a, dx, dy, v, u, ref); fprintf(o, ", "); yaz(I[m].b, dx, dy, v, u, ref); fprintf(o, ")");
            return;
        }
        if (x->op == CIKAR && b->op == CARP) {                         /* c - a*b -> FMS */
            fprintf(o, "vfmsq_f32("); yaz(x->a, dx, dy, v, u, ref); fprintf(o, ", "); yaz(b->a, dx, dy, v, u, ref); fprintf(o, ", "); yaz(b->b, dx, dy, v, u, ref); fprintf(o, ")");
            return;
        }
        fprintf(o, "%s(", x->op == TOPLA ? "vaddq_f32" : x->op == CIKAR ? "vsubq_f32" : "vmulq_f32");
        yaz(x->a, dx, dy, v, u, ref); fprintf(o, ", "); yaz(x->b, dx, dy, v, u, ref); fprintf(o, ")");
        return;
    }
    fprintf(o, "("); yaz(x->a, dx, dy, v, u, ref); fprintf(o, " %c ", x->op == TOPLA ? '+' : x->op == CIKAR ? '-' : '*'); yaz(x->b, dx, dy, v, u, ref); fprintf(o, ")");
}
```

En iyi zamanlamanın ürettiği iç döngünün başı (iki vektörlük açmanın ilki; ikincisi aynı ifade `x + 4`'te):

```c
        for (; x + 8 <= G; x += 8) {
            vst1q_f32(&cikti_t[(y - cikti_y0) * cikti_g + (x + 0 - cikti_x0)], vfmaq_f32(vld1q_f32(&g_t[(y + 0 - g_y0) * g_g + (x + 0 - g_x0)]), vdupq_n_f32((float)1.5), vsubq_f32(vld1q_f32(&g_t[(y + 0 - g_y0) * g_g + (x + 0 - g_x0)]), (vfmaq_f32(vmulq_f32(vdupq_n_f32((float)0.5), (vfmaq_f32(vmulq_f32(vdupq_n_f32((float)0.5), vld1q_f32(&g_t[(y + 0 - g_y0) * g_g + (x + 0 - g_x0)])), vdupq_n_f32((float)0.25), vaddq_f32(vld1q_f32(&g_t[(y + 0 - g_y0) * g_g + (x + -1 - g_x0)]), vld1q_f32(&g_t[(y + 0 - g_y0) * g_g + (x + 1 - g_x0)]))))), vdupq_n_f32((float)0.25), vaddq_f32((vfmaq_f32(vmulq_f32(vdupq_n_f32((float)0.5), vld1q_f32(&g_t[(y + -1 - g_y0) * g_g + (x + 0 - g_x0)])), vdupq_n_f32((float)0.25), vaddq_f32(vld1q_f32(&g_t[(y + -1 - g_y0) * g_g + (x + -1 - g_x0)]), vld1q_f32(&g_t[(y + -1 - g_y0) * g_g + (x + 1 - g_x0)])))), (vfmaq_f32(vmulq_f32(vdupq_n_f32((float)0.5), vld1q_f32(&g_t[(y + 1 - g_y0) * g_g + (x + 0 - g_x0)])), vdupq_n_f32((float)0.25), vaddq_f32(vld1q_f32(&g_t[(y + 1 - g_y0) * g_g + (x + -1 - g_x0)]), vld1q_f32(&g_t[(y + 1 - g_y0) * g_g + (x + 1 - g_x0)]))))))))));
        }
```

Satır içi iki aşama ve FMA'lar yüzünden okunmaz bir satır: bir insanın yazmayacağı, ama bir üreticinin doğru yazdığı kod.

## 6. Otomatik ayarlama

Zamanlama uzayı: her ara aşama için {kök, satır içi, şerit}, şerit boyu {4, 16, 64}, vektör {evet, hayır}, açma {1, 2, 4}, paralel {evet, hayır}. Geçersiz birleşimler (şeritte hesaplanan bir aşamayı kök bir aşamanın tüketmesi) ve anlamsızlar (şerit yokken farklı şerit boyları) eleniyor: 160 aday. Her biri üretilip derleniyor, 2048 × 2048 görüntüde yedi kez çalıştırılıp en iyisi alınıyor, referansla karşılaştırılıyor:

```c
    if (ara) {
        printf("== otomatik ayarlama (%d x %d)\n", G, Y);
        int ara_sayisi = na - 2, seritler[] = {4, 16, 64}, acmalar[] = {1, 2, 4}, sayac = 0;
        int kipsay = 1; for (int i = 0; i < ara_sayisi; i++) kipsay *= 3;
        struct timespec t0, t1; clock_gettime(CLOCK_MONOTONIC, &t0);
        FILE *gunluk = fopen("ayar.log", "w");
        for (int km = 0; km < kipsay; km++)
            for (int si = 0; si < 3; si++) for (int v = 0; v < 2; v++) for (int ai = 0; ai < (v ? 3 : 1); ai++) for (int pr = 0; pr < 2; pr++) {
                Zamanlama z = {{0}, seritler[si], v, acmalar[ai], pr};
                int k = km, seritli = 0;
                for (int a = 1; a <= ara_sayisi; a++) { z.kip[a] = k % 3; k /= 3; seritli |= z.kip[a] == 2; }
                if (!seritli && !pr && si) continue;     /* serit boyu yalniz seritte ya da paralelde anlamli */
                if (!gecerli(&z)) continue;
                double t = dene(&z, &h); sayac++;
                fprintf(gunluk, "%.3f %.2e ", t, h); zamanlama_yaz(gunluk, &z); fprintf(gunluk, "\n");
                if (t < 0 || h < 0 || h > 1e-4) { printf("  BASARISIZ ya da HATALI (hata %.1e): ", h); zamanlama_yaz(stdout, &z); printf("\n"); continue; }
                if (t < en_t) { en_t = t; en = z; printf("  %7.3f ms  (hata %.1e)  ", t, h); zamanlama_yaz(stdout, &z); printf("\n"); }
            }
        clock_gettime(CLOCK_MONOTONIC, &t1);
        fclose(gunluk);
        printf("  %d zamanlama denendi, %.0f s; en iyi %.3f ms\n", sayac, t1.tv_sec - t0.tv_sec + (t1.tv_nsec - t0.tv_nsec) * 1e-9, en_t);
```

```text
== otomatik ayarlama (2048 x 2048)
    2.377 ms  (hata 8.5e-08)  yat:kok dik:kok serit=4 vektor=0 acma=1 paralel=0
    1.869 ms  (hata 8.5e-08)  yat:kok dik:satir serit=4 vektor=0 acma=1 paralel=0
    1.622 ms  (hata 8.5e-08)  yat:kok dik:satir serit=4 vektor=0 acma=1 paralel=1
    1.474 ms  (hata 8.5e-08)  yat:kok dik:satir serit=16 vektor=0 acma=1 paralel=1
    1.473 ms  (hata 8.5e-08)  yat:kok dik:satir serit=64 vektor=0 acma=1 paralel=1
    0.621 ms  (hata 8.5e-08)  yat:satir dik:satir serit=4 vektor=0 acma=1 paralel=1
    0.586 ms  (hata 8.5e-08)  yat:satir dik:satir serit=16 vektor=0 acma=1 paralel=1
    0.528 ms  (hata 8.5e-08)  yat:satir dik:satir serit=16 vektor=1 acma=2 paralel=1
  160 zamanlama denendi, 90 s; en iyi 0.528 ms
```

(Yalnızca en iyiyi iyileştiren satırlar yazılıyor; bütün sonuçlar `ayar.log`'da.) Seçilmiş satırlar:

| zamanlama | süre |
| --- | --- |
| `yat:kok dik:kok`, skaler, sıralı (doğrudan çeviri) | 2,38 ms |
| `yat:kok dik:kok`, vektör + açma 2, sıralı | 2,57 ms |
| `yat:kok dik:kok`, vektör, paralel çıktı | 2,62 ms |
| `yat:kok dik:serit`, şerit 64, vektör, sıralı | 2,56 ms |
| `yat:satir dik:satir`, skaler, sıralı | 2,23 ms |
| `yat:serit dik:serit`, şerit 16, vektör, açma 2, paralel | 0,65 ms |
| `yat:serit dik:satir`, şerit 16, vektör, açma 2, paralel | 0,57 ms |
| `yat:satir dik:satir`, şerit 16, vektör, açma 2, paralel | **0,53 ms** |
| en kötü aday | 2,98 ms |

Kaynağın doğrudan çevirisi (her aşama kök, skaler, sıralı) 2,38 ms; ayarlanmış kod 0,53 ms: **4,5 kat**. Kazancın çoğu paralellikten ve tamponsuz hesaptan geliyor (iki ara görüntüyü belleğe yazıp okumamak): 2048 × 2048 float bir görüntü 16 MB, iki ara aşama 32 MB'lık fazladan bellek trafiği. Kök aşamalar sıralı hesaplandığı için yalnızca çıktıyı paralelleştirmek yetmiyor (2,62 ms). Ders 19.18'deki gibi bu makinede, bu görüntü boyunda satır içi hesap şerit tamponlarından iyi; bu dersin ilk çalıştırmasında en iyi `yat:serit dik:satir` (0,519 ms) çıkmıştı, ikincisinde `yat:satir dik:satir` (0,528 ms): Ders 19.19'un gürültü payının içinde iki aday.

## 7. Sadeleştirmenin hızı

E-graph işlem sayısını düşürdü; hızı ne kadar değiştirdi? `-sadesiz` seçeneği e-graph'ı atlıyor:

| zamanlama (binom.sy, 2048 × 2048) | sadeleştirilmiş | sadeleştirilmemiş |
| --- | --- | --- |
| kök, kök, vektör, paralel | 3,40 ms, hata 9,9e-08 | 3,22 ms, hata 2,0e-07 |
| satır içi, satır içi, vektör, paralel | 1,06 ms, hata 9,9e-08 | 1,19 ms, hata 2,0e-07 |
| şerit, satır içi, vektör, paralel | 0,70 ms, hata 9,9e-08 | 0,72 ms, hata 2,0e-07 |
| kök, kök, skaler, sıralı | 2,79 ms, hata 9,9e-08 | 2,91 ms, hata 2,0e-07 |

Çarpma sayısı 5'ten 3'e inse de süre yalnızca %−6 ile %+12 arasında değişiyor; hata ise yarıya iniyor. Sebep, **maliyet modelinin** makineyi tanımaması. M2'de çarpma ve toplama FMA'da birleşiyor: 0,0625 · *a* + (0,25 · *b* + ...) dört FMA ve bir çarpma; çarpanlarına ayrılmış hali (0,0625 · (*a* + *e*) + ...) iki toplama ve üç FMA. İşlem sayısı aşağı yukarı aynı. E-graph "çarpma 3, toplama 1" modeline göre en iyiyi buldu; FMA'lı bir makinede bu model yanlış. Ders 19.4'ün ilk dersi burada yeniden karşımıza çıkıyor: optimizer, **maliyet modeli kadar** iyi. Daha iyi bir model *a* · *b* + *c* kalıbını tek bir FMA olarak fiyatlandırırdı (alıştırma 1); en iyisi ise aday ifadeleri de zamanlamalar gibi ölçmek (Ders 19.19).

Hatadaki iyileşme ise gerçek ve modelden bağımsız: çarpanlarına ayırma, yuvarlama yapılan işlem sayısını azaltıyor ve sembolik olarak ölü terimleri (`+ 0.5 * dik - 0.5 * dik`) tamamen siliyor; sadeleştirilmemiş kodda bu iki terim gerçekten hesaplanıp birbirinden çıkarılıyor ve yuvarlama hatası bırakıyor.

## 8. Faz 19'un özeti

| bölüm | dersler | bu projedeki karşılığı |
| --- | --- | --- |
| Türetilmiş kod fikri | 19.1 | DSL'deki tanım ↔ üretilen kod |
| Yeniden yazma | 19.2–19.4 | kural dili ve desen eşleştirme |
| E-graph, eşitlik doygunluğu | 19.5–19.6 | `sadelestir.c`: sıradan bağımsız sadeleştirme, maliyetle çıkarım |
| SAT, SMT | 19.7–19.8 | `dogrula.c`: Z3 |
| Süper optimizasyon, sentez | 19.9–19.11 | (alıştırma 3: aşama ifadelerini sentezlemek) |
| Polihedral model, ILP | 19.12–19.15 | sınır çıkarımı, şerit/döşeme, yasallık |
| FFTW, SPIRAL, Halide | 19.16–19.18 | DAG'den düz kod, vektörleştirme kuralları, algoritma/zamanlama ayrımı |
| Otomatik ayarlama | 19.19 | `sinyal.c`'nin arama döngüsü, gürültü |
| Hesap yapan üreticiler | 19.20–19.22 | katsayıların katlanması (alıştırma 4: türev aşamaları) |
| Doğrulama | 19.23 | Z3 ile çeviri doğrulaması + referansla fark sınaması |

Faz boyunca tekrar eden üç ders:

1. **Matematik, aramayı yener.** Sabite bölmenin teoremi (19.20) sentezi (19.11) ve SMT'yi (19.8) yendi; FFT'nin cebiri (19.16) sadeleştiriciyi; Fourier–Motzkin (19.13) kaba kuvvet zamanlama aramasını. Yapıyı bildiğinde onu üreticinin içine koy.
2. **Arama, modeli yener.** Bilmediğin yerde, özellikle makinenin davranışında, ölç: WHT ağaçları (19.17), Halide zamanlamaları (19.18), matris çekirdekleri (19.19) ve bu projedeki FMA dersi.
3. **Doğrulama, güveni yener.** Kural dosyası hatası (19.4 → 19.8, 19.23), e-graph'ın tamsayı taşması (19.5 → 19.23), yanlış kural (19.24): her biri, çıktıyı kaynağına karşı ispatlayan ya da sınayan bir adımla yakalandı.

Faz 20 bir adım yukarı çıkıyor: bu fazın üreticilerini de **üretmek**. Kural dosyalarından eşleştirici kodu (20.14), makine tanımından komut seçici (20.12), yorumlayıcıdan derleyici (Futamura, 20.6).

---

## Alıştırmalar

**1** – `sadelestir.c`'nin maliyet modelini FMA'yı bilecek hale getir: `c + a * b` biçimindeki bir toplama, içindeki çarpmayla birlikte 3'e (tek bir FMA) mal olsun. Bunun için e-düğüm maliyetini çocuklarının en iyi e-düğümüne bağlamak gerekiyor. Binom filtresinde hangi ifade seçilir?

**2** – Hatta bir dördüncü aşama ekle: `fonk kenar = cikti(1, 0) - cikti(-1, 0)`. Sınır çıkarımı `g` için hangi bölgeyi bulur? Zamanlama uzayı kaç adaya çıkar?

**3** – Bir aşamanın ifadesini Ders 19.11'in CEGIS'iyle sentezle: belirtim kaynak ifade (gerçel sayılarda), gramer yüklemeler, sabitler, +, −, ×. En küçük ifade e-graph'ınkiyle aynı mı?

**4** – Ders 19.22'nin geri mod türevini `sinyal`'e ekle: bir hattın çıktısının toplamının (Σ cikti) girdiye göre gradyanı yeni bir hat olarak üretilebilir mi? Bulanıklaştırma için gradyan hattı neye benzer?

<details>
<summary>Cevaplar</summary>

**1** – `cikar()`'da `TOPLA` e-düğümünün maliyeti şu an 1 + iki çocuğun maliyeti. FMA farkında model: çocuklardan birinin en iyi e-düğümü `CARP` ise maliyet 3 + o çarpmanın çocukları + öteki çocuk (çarpmanın kendi 3'ü sayılmaz). Bu, e-düğüm maliyetinin çocuğun **seçilen** e-düğümüne bağlı olması demek: sabit nokta yinelemesi yine çalışır ama artık ağaç maliyeti "yerel" değil (Ders 19.6'daki DAG maliyetinin bir küçük kardeşi). Binom filtresinde bu modelle çarpanlarına ayrılmamış hal (beş FMA zinciri) ile ayrılmış hal neredeyse eşit maliyetli çıkar ve çıkarım hata açısından iyi olanı seçmek için ikinci bir ölçüte (yuvarlama sayısı) ihtiyaç duyar.

**2** – `kenar` → `cikti` [*x* − 1, *x* + 1] × [*y*, *y*]; `cikti` → `g` [0, 0] ve `dik` [0, 0]; `dik` → `yat` [0, 0] × [−1, 1]; `yat` → `g` [−1, 1] × [0, 0]. Birleşim: `g`'den [*x* − 2, *x* + 2] × [*y* − 1, *y* + 1]. Üç ara aşama için 3³ = 27 kip birleşimi, şerit boyu, vektör, açma ve paralellikle (geçersizler elendikten sonra) birkaç yüz aday; uzay her aşamayla üç katına çıkıyor ve ölçüm bütçesi için Ders 19.19'un rastgele ya da eksen eksen araması gerekiyor.

**3** – Ders 19.11'in numaralandırıcısı küçük ifadelerde (`yat`'ın 4 işlemlik hali) aynı sonucu bulur, ama doğrulayıcı gerçel aritmetikte olmalı (`(declare-const ... Real)`) ve sabitler gramerde yoksa (0,25) sentezlenemez: taslaktaki gibi sabitleri delik yapıp SMT ile bulmak gerekir. Bu küçük boyda e-graph daha hızlı ve tam (bütün eşdeğer ifadeleri biliyor); sentez ise kural tabanında olmayan dönüşümleri de bulabilir (ör. bir filtrenin başka bir filtre bileşimine ayrıştırılması).

**4** – Doğrusal bir hattın (bulanıklaştırma doğrusal) gradyanı, hattın **devriği**: her aşamanın katsayıları ters kaydırmalarla uygulanıyor. ∂(Σ cikti) / ∂*g*(*x*, *y*), çıktının hangi noktalarının *g*(*x*, *y*)'yi kullandığına bakıyor; yatay (1, 2, 1)/4 filtresinin devriği yine (1, 2, 1)/4 (simetrik), dolayısıyla gradyan hattı aynı bulanıklaştırmanın bir başka uygulaması. Genel olarak geri mod, her `f(dx, dy)` okumasını tüketicinin eşleniğinin `(−dx, −dy)` kaydırmasıyla bir **yazmaya** (toplamaya) çeviriyor: Ders 19.22'nin kuralları, Ders 19.18'in sınır çıkarımıyla birleşiyor. Halide'in 2018'deki türev desteği (Li ve diğ., SIGGRAPH Asia 2018) tam olarak bunu yapıyor.

</details>

---

## Kaynaklar

- Jonathan Ragan-Kelley ve diğerleri, "Halide: A Language and Compiler for Optimizing Parallelism, Locality, and Recomputation in Image Processing Pipelines", *PLDI* 2013.
- Max Willsey ve diğerleri, "egg: Fast and Extensible Equality Saturation", *POPL* 2021.
- Leonardo de Moura ve Nikolaj Bjørner, "Z3: An Efficient SMT Solver", *TACAS* 2008.
- Markus Püschel ve diğerleri, "SPIRAL: Code Generation for DSP Transforms", *Proceedings of the IEEE* 93(2), 2005.
- Matteo Frigo, "A Fast Fourier Transform Compiler", *PLDI* 1999.
- R. Clint Whaley ve Jack J. Dongarra, "Automatically Tuned Linear Algebra Software", *SC* 1998.
- Tzu-Mao Li, Michaël Gharbi, Andrew Adams, Frédo Durand ve Jonathan Ragan-Kelley, "Differentiable Programming for Image Processing and Deep Learning in Halide", *ACM Transactions on Graphics* 37(4), 2018.
- Sumit Gulwani, Oleksandr Polozov ve Rishabh Singh, *Program Synthesis*, 2017.

---

## Ek: sinyal'in tam kaynağı

<details>
<summary>sinyal.h</summary>

```c
/* sinyal.h: Faz 19 projesi. Bir goruntu/sinyal isleme hattini matematiksel tanimindan
   e-graph ile sadelestirilmis, Z3 ile dogrulanmis, otomatik ayarlanmis SIMD C koduna ceviren arac. */
#ifndef SINYAL_H
#define SINYAL_H
#include <stdio.h>

/* ---- ifadeler: bir asamanin bir noktadaki degeri ---- */
enum { SAB, YUK, TOPLA, CIKAR, CARP, EKSI, DESEN };      /* YUK: f(dx, dy); DESEN: kural degiskeni */
typedef struct { int op, a, b, f, dx, dy; double c; } Ifade;
#define EI (1 << 16)
extern Ifade I[EI];
extern int ni;
int ifade_yeni(Ifade e);

/* ---- hat: girdi + asamalar ---- */
#define EA 16
typedef struct { char ad[16]; int kok, sade; } Asama;    /* kok: kaynaktaki ifade, sade: e-graph sonrasi */
extern Asama A[EA];
extern int na;                                            /* A[0] = girdi */
int hat_oku(const char *dosya);
void ifade_yaz(FILE *o, int e);
int islem_sayisi(int e, int *carpma);

/* ---- e-graph ile sadelestirme (Ders 19.5-19.6) ---- */
int sadelestir(int e, int iz);                            /* yeni (sade) ifadeyi dondurur */
extern int egraf_dugum, egraf_sinif, egraf_tur;

/* ---- dogrulama ---- */
int z3_esit(int a, int b);                                /* gercel sayilarda esitlik: 1 ispat, 0 karsi ornek, -1 bilinmiyor */

/* ---- zamanlama ve kod uretimi (Ders 19.14, 19.18) ---- */
typedef struct { int kip[EA]; int serit, vektor, acma, paralel; } Zamanlama;   /* kip: 0 kok, 1 satir ici, 2 seritte */
void kod_uret(FILE *o, const Zamanlama *z, int sade);
void zamanlama_yaz(FILE *o, const Zamanlama *z);
#endif
```

</details>

<details>
<summary>hat.c</summary>

```c
/* hat.c: DSL ayristiricisi.  Ornek:
     girdi g
     sabit a = 0.25
     fonk yat = a * g(-1, 0) + 0.5 * g(0, 0) + a * g(1, 0)
   Cagrilar goreli kaydirmalarla: f(dx, dy). Son fonksiyon cikti. */
#include <ctype.h>
#include <stdlib.h>
#include <string.h>
#include "sinyal.h"

Ifade I[EI];
int ni;
Asama A[EA];
int na;
int ifade_yeni(Ifade e) { if (ni == EI) { fprintf(stderr, "ifade tablosu doldu\n"); exit(1); } I[ni] = e; return ni++; }

static char sad[32][16]; static double sdeg[32]; static int ns;   /* sabitler */
static const char *p;
static int satir_no;
static void hata(const char *m) { fprintf(stderr, "satir %d: %s (\"%.20s\")\n", satir_no, m, p); exit(1); }
static void bos(void) { while (*p == ' ' || *p == '\t') p++; }
static int toplamsal(void);
static int birincil(void) {
    bos();
    if (*p == '(') { p++; int e = toplamsal(); bos(); if (*p++ != ')') hata("')' bekleniyordu"); return e; }
    if (*p == '-') { p++; return ifade_yeni((Ifade){EKSI, birincil(), -1, 0, 0, 0, 0}); }
    if (isdigit((unsigned char)*p) || *p == '.') return ifade_yeni((Ifade){SAB, -1, -1, 0, 0, 0, strtod(p, (char **)&p)});
    const char *b = p;
    while (isalnum((unsigned char)*p) || *p == '_') p++;
    int n = (int)(p - b);
    if (!n) hata("ifade bekleniyordu");
    for (int i = 0; i < ns; i++) if ((int)strlen(sad[i]) == n && !strncmp(sad[i], b, n)) return ifade_yeni((Ifade){SAB, -1, -1, 0, 0, 0, sdeg[i]});
    for (int f = 0; f < na; f++)
        if ((int)strlen(A[f].ad) == n && !strncmp(A[f].ad, b, n)) {
            bos(); if (*p++ != '(') hata("'(' bekleniyordu");
            int dx = (int)strtol(p, (char **)&p, 10); bos(); if (*p++ != ',') hata("',' bekleniyordu");
            int dy = (int)strtol(p, (char **)&p, 10); bos(); if (*p++ != ')') hata("')' bekleniyordu");
            return ifade_yeni((Ifade){YUK, -1, -1, f, dx, dy, 0});
        }
    hata("bilinmeyen ad");
    return -1;
}
static int carpimsal(void) { int e = birincil(); for (;;) { bos(); if (*p != '*') return e; p++; e = ifade_yeni((Ifade){CARP, e, birincil(), 0, 0, 0, 0}); } }
static int toplamsal(void) {
    int e = carpimsal();
    for (;;) { bos(); if (*p != '+' && *p != '-') return e; int op = *p++ == '+' ? TOPLA : CIKAR; e = ifade_yeni((Ifade){op, e, carpimsal(), 0, 0, 0, 0}); }
}
int hat_oku(const char *dosya) {
    FILE *f = fopen(dosya, "r");
    if (!f) { perror(dosya); exit(1); }
    char satir[4096];
    while (fgets(satir, sizeof satir, f)) {
        satir_no++;
        satir[strcspn(satir, "#\n")] = 0;
        p = satir; bos();
        if (!*p) continue;
        char kel[16]; int n = 0;
        while (isalpha((unsigned char)*p) && n < 15) kel[n++] = *p++;
        kel[n] = 0; bos();
        const char *b = p; while (isalnum((unsigned char)*p) || *p == '_') p++;
        int an = (int)(p - b);
        if (!strcmp(kel, "girdi")) { if (na) hata("girdi ilk satirda olmali"); snprintf(A[na++].ad, 16, "%.*s", an, b); }
        else if (!strcmp(kel, "sabit")) { snprintf(sad[ns], 16, "%.*s", an, b); bos(); if (*p++ != '=') hata("'=' bekleniyordu"); sdeg[ns++] = strtod(p, NULL); }
        else if (!strcmp(kel, "fonk")) {
            if (!na) hata("once girdi tanimlanmali");
            Asama *a = &A[na]; snprintf(a->ad, 16, "%.*s", an, b);
            bos(); if (*p++ != '=') hata("'=' bekleniyordu");
            a->kok = toplamsal(); a->sade = a->kok;
            na++;                                            /* kendisini cagiramaz: na ancak simdi artiyor */
        } else hata("girdi, sabit ya da fonk bekleniyordu");
    }
    fclose(f);
    if (na < 2) { fprintf(stderr, "en az bir fonk gerekli\n"); exit(1); }
    return na;
}
void ifade_yaz(FILE *o, int e) {
    Ifade *x = &I[e];
    switch (x->op) {
    case SAB: fprintf(o, "%g", x->c); return;
    case YUK: fprintf(o, "%s(%d, %d)", A[x->f].ad, x->dx, x->dy); return;
    case EKSI: fprintf(o, "-"); ifade_yaz(o, x->a); return;
    }
    fprintf(o, "("); ifade_yaz(o, x->a); fprintf(o, " %c ", x->op == TOPLA ? '+' : x->op == CIKAR ? '-' : '*'); ifade_yaz(o, x->b); fprintf(o, ")");
}
int islem_sayisi(int e, int *carpma) {
    Ifade *x = &I[e];
    if (x->op == SAB || x->op == YUK) return 0;
    int s = x->op == CARP ? (++*carpma, 1) : 1;
    s += islem_sayisi(x->a, carpma);
    if (x->b >= 0) s += islem_sayisi(x->b, carpma);
    return s;
}
```

</details>

<details>
<summary>sadelestir.c</summary>

```c
/* sadelestir.c: gercel aritmetikte esitlik doygunlugu (Ders 19.5-19.6'nin motoru, double sabitlerle).
   Kurallar halka aksiyomlari: bunlar gercel sayilarda dogru, float'ta YAKLASIK dogru ("hizli matematik"). */
#include <ctype.h>
#include <stdlib.h>
#include <string.h>
#include "sinyal.h"

#define EN (1 << 18)
typedef struct { int op, a, b, f, dx, dy; double c; int sinif, canli; } EDugum;
static EDugum D[EN];
static int nd, ebeveyn[EN], sabit_var[EN];
static double sabit_d[EN];
static int bul(int s) { if (s < 0) return s; while (ebeveyn[s] != s) { ebeveyn[s] = ebeveyn[ebeveyn[s]]; s = ebeveyn[s]; } return s; }
#define HT (1 << 20)
static int ht[HT];
static unsigned anahtar(const EDugum *x) {
    unsigned long long b; memcpy(&b, &x->c, 8);
    return ((unsigned)x->op * 0x9E3779B1u ^ (unsigned)bul(x->a) * 0x85EBCA77u ^ (unsigned)bul(x->b) * 0xC2B2AE3Du ^
            (unsigned)x->f * 0x27D4EB2Fu ^ (unsigned)(x->dx * 131 + x->dy) * 0x165667B1u ^ (unsigned)(b ^ b >> 32)) & (HT - 1);
}
static int ayni(const EDugum *x, const EDugum *y) {
    return x->op == y->op && bul(x->a) == bul(y->a) && bul(x->b) == bul(y->b) && x->f == y->f && x->dx == y->dx && x->dy == y->dy && !memcmp(&x->c, &y->c, 8);
}
static int ht_bul(const EDugum *x) { for (unsigned i = anahtar(x);; i = (i + 1) & (HT - 1)) { if (!ht[i]) return -1; if (ayni(&D[ht[i] - 1], x)) return ht[i] - 1; } }
static void ht_koy(int n) { for (unsigned i = anahtar(&D[n]);; i = (i + 1) & (HT - 1)) if (!ht[i]) { ht[i] = n + 1; return; } }
static void birlestir(int a, int b) {
    a = bul(a); b = bul(b);
    if (a == b) return;
    ebeveyn[b] = a;
    if (sabit_var[b] && !sabit_var[a]) { sabit_var[a] = 1; sabit_d[a] = sabit_d[b]; }
}
static int ekle(EDugum x) {
    x.a = bul(x.a); x.b = bul(x.b);
    if (x.op == SAB && x.c == 0) x.c = 0;                /* -0 ile 0 ayni sinif */
    int n = ht_bul(&x);
    if (n >= 0) return bul(D[n].sinif);
    if (nd == EN) return -1;
    n = nd++;
    x.sinif = n; x.canli = 1; D[n] = x;
    ebeveyn[n] = n; sabit_var[n] = x.op == SAB; sabit_d[n] = x.c;
    ht_koy(n);
    double r = 0; int k = 0;                              /* e-sinif analizi: sabit katlama */
    if (x.op == TOPLA && sabit_var[x.a] && sabit_var[x.b]) { r = sabit_d[x.a] + sabit_d[x.b]; k = 1; }
    if (x.op == CIKAR && sabit_var[x.a] && sabit_var[x.b]) { r = sabit_d[x.a] - sabit_d[x.b]; k = 1; }
    if (x.op == CARP && sabit_var[x.a] && sabit_var[x.b]) { r = sabit_d[x.a] * sabit_d[x.b]; k = 1; }
    if (x.op == EKSI && sabit_var[x.a]) { r = -sabit_d[x.a]; k = 1; }
    if (k) { int c = ekle((EDugum){SAB, -1, -1, 0, 0, 0, r, 0, 0}); if (c >= 0) birlestir(n, c); }
    return bul(n);
}
static int *uye, *uye_bas;
static void yeniden_kur(void) {
    for (int degisti = 1; degisti;) {
        degisti = 0;
        memset(ht, 0, sizeof ht);
        int n0 = nd;
        for (int n = 0; n < n0; n++) {
            if (!D[n].canli) continue;
            D[n].a = bul(D[n].a); D[n].b = bul(D[n].b);
            int m = ht_bul(&D[n]);
            if (m >= 0) { if (bul(D[m].sinif) != bul(D[n].sinif)) { birlestir(D[m].sinif, D[n].sinif); degisti = 1; } D[n].canli = 0; continue; }
            ht_koy(n);
        }
    }
    free(uye); free(uye_bas);
    uye = malloc(nd * sizeof *uye); uye_bas = calloc(nd + 1, sizeof *uye_bas);
    for (int n = 0; n < nd; n++) if (D[n].canli) uye_bas[bul(D[n].sinif) + 1]++;
    for (int s = 0; s < nd; s++) uye_bas[s + 1] += uye_bas[s];
    int *k = malloc(nd * sizeof *k); memcpy(k, uye_bas, nd * sizeof *k);
    for (int n = 0; n < nd; n++) if (D[n].canli) uye[k[bul(D[n].sinif)]++] = n;
    free(k);
}

/* ---- kurallar: metin olarak, A B C desen degiskenleri ---- */
static const char *kural_metni[] = {
    "A + B -> B + A", "A * B -> B * A",
    "(A + B) + C -> A + (B + C)", "A + (B + C) -> (A + B) + C",
    "(A * B) * C -> A * (B * C)", "A * (B * C) -> (A * B) * C",
    "A * B + A * C -> A * (B + C)", "A * (B + C) -> A * B + A * C",
    "A - B -> A + -B", "A + -B -> A - B",
    "-A * B -> -(A * B)", "-(A * B) -> -A * B",
    "A + -A -> 0", "A - A -> 0", "--A -> A",
    "A * 1 -> A", "A * 0 -> 0", "A + 0 -> A",
    "A * B + A * C -> A * B",                             /* YANLIS kural: yalniz HATALI_KURAL ortam degiskeniyle (sinama icin) */
};
#define NK_HEPSI (int)(sizeof kural_metni / sizeof *kural_metni)
static int NK;
typedef struct { int op, a, b; double c; char v; } P;     /* desen dugumu */
static P PD[1024]; static int npd, ksol[64], ksag[64];
static const char *q;
static int pd(P x) { PD[npd] = x; return npd++; }
static int p_top(void);
static int p_bir(void) {
    while (*q == ' ') q++;
    if (*q == '(') { q++; int e = p_top(); while (*q == ' ') q++; q++; return e; }
    if (*q == '-') { q++; return pd((P){EKSI, p_bir(), -1, 0, 0}); }
    if (isdigit((unsigned char)*q)) return pd((P){SAB, -1, -1, strtod(q, (char **)&q), 0});
    char v = *q++; return pd((P){DESEN, -1, -1, 0, v});
}
static int p_carp(void) { int e = p_bir(); for (;;) { while (*q == ' ') q++; if (*q != '*') return e; q++; e = pd((P){CARP, e, p_bir(), 0, 0}); } }
static int p_top(void) { int e = p_carp(); for (;;) { while (*q == ' ') q++; if ((*q != '+' && *q != '-') || q[1] == '>') return e; int op = *q++ == '+' ? TOPLA : CIKAR; e = pd((P){op, e, p_carp(), 0, 0}); } }

/* e-eslestirme (geri izleme ile, Ders 19.6) */
static int ik[128];
typedef struct { int kural, sinif, ik[3]; } Eslesme;
static Eslesme *E; static int ne, ekap;
static int hq[64], hs[64], nh, sk, ss;
static void ara(void) {
    if (!nh) {
        if (ne == ekap) { ekap = ekap ? 2 * ekap : 4096; E = realloc(E, ekap * sizeof *E); }
        E[ne++] = (Eslesme){sk, ss, {ik['A'], ik['B'], ik['C']}};
        return;
    }
    int qd = hq[--nh], s0 = hs[nh], s = bul(s0);
    P *d = &PD[qd];
    if (d->op == DESEN) {
        if (ik[(int)d->v]) { if (bul(ik[(int)d->v] - 1) == s) ara(); }
        else { ik[(int)d->v] = s + 1; ara(); ik[(int)d->v] = 0; }
    } else for (int i = uye_bas[s]; i < uye_bas[s + 1]; i++) {
        EDugum *x = &D[uye[i]];
        if (x->op != d->op || (d->op == SAB && x->c != d->c)) continue;
        int eski = nh;
        if (d->a >= 0) { hq[nh] = d->a; hs[nh++] = x->a; }
        if (d->b >= 0) { hq[nh] = d->b; hs[nh++] = x->b; }
        ara();
        nh = eski;
    }
    hq[nh] = qd; hs[nh++] = s0;
}
static int yerlestir(int qd) {
    P *d = &PD[qd];
    if (d->op == DESEN) return bul(ik[(int)d->v] - 1);
    if (d->op == SAB) return ekle((EDugum){SAB, -1, -1, 0, 0, 0, d->c, 0, 0});
    int a = yerlestir(d->a), b = d->b >= 0 ? yerlestir(d->b) : -1;
    if (a < 0 || (d->b >= 0 && b < 0)) return -1;
    return ekle((EDugum){d->op, a, b, 0, 0, 0, 0, 0, 0});
}
/* ifade -> e-graph */
static int ifade_ekle(int e) {
    Ifade *x = &I[e];
    if (x->op == SAB) return ekle((EDugum){SAB, -1, -1, 0, 0, 0, x->c, 0, 0});
    if (x->op == YUK) return ekle((EDugum){YUK, -1, -1, x->f, x->dx, x->dy, 0, 0, 0});
    int a = ifade_ekle(x->a), b = x->b >= 0 ? ifade_ekle(x->b) : -1;
    return ekle((EDugum){x->op, a, b, 0, 0, 0, 0, 0, 0});
}
/* cikarim: carpma 3, toplama/cikarma/eksi 1, yukleme 2, sabit 0 */
static int *eniyi; static double *maliyet;
static double op_maliyet(int op) { return op == CARP ? 3 : op == YUK ? 2 : op == SAB ? 0 : 1; }
static void cikar(void) {
    free(eniyi); free(maliyet);
    eniyi = malloc(nd * sizeof *eniyi); maliyet = malloc(nd * sizeof *maliyet);
    for (int s = 0; s < nd; s++) { maliyet[s] = 1e30; eniyi[s] = -1; }
    for (int degisti = 1; degisti;) {
        degisti = 0;
        for (int n = 0; n < nd; n++) {
            if (!D[n].canli) continue;
            double c = op_maliyet(D[n].op);
            if (D[n].a >= 0) c += maliyet[bul(D[n].a)];
            if (D[n].b >= 0) c += maliyet[bul(D[n].b)];
            int s = bul(D[n].sinif);
            if (c < maliyet[s] - 1e-9) { maliyet[s] = c; eniyi[s] = n; degisti = 1; }
        }
    }
}
static int ifadeye(int s) {                               /* e-sinifin en iyi terimini I tablosuna geri yaz */
    s = bul(s);
    if (sabit_var[s]) return ifade_yeni((Ifade){SAB, -1, -1, 0, 0, 0, sabit_d[s]});
    EDugum *x = &D[eniyi[s]];
    if (x->op == YUK) return ifade_yeni((Ifade){YUK, -1, -1, x->f, x->dx, x->dy, 0});
    int a = ifadeye(x->a), b = x->b >= 0 ? ifadeye(x->b) : -1;
    return ifade_yeni((Ifade){x->op, a, b, 0, 0, 0, 0});
}
int egraf_dugum, egraf_sinif, egraf_tur;
int sadelestir(int e, int iz) {
    nd = 0; memset(ht, 0, sizeof ht);
    if (!npd) NK = getenv("HATALI_KURAL") ? NK_HEPSI : NK_HEPSI - 1;
    if (!npd) for (int k = 0; k < NK; k++) {
        const char *ok = strstr(kural_metni[k], "->");
        char sol[64]; snprintf(sol, sizeof sol, "%.*s", (int)(ok - kural_metni[k]), kural_metni[k]);
        q = sol; ksol[k] = p_top(); q = ok + 2; ksag[k] = p_top();
    }
    int kok = ifade_ekle(e);
    yeniden_kur();
    int tur;
    for (tur = 1; tur <= 8; tur++) {
        ne = 0;
        for (int k = 0; k < NK; k++)
            for (int s = 0; s < nd; s++) {
                if (ebeveyn[s] != s || uye_bas[s + 1] == uye_bas[s]) continue;
                sk = k; ss = s; memset(ik, 0, sizeof ik); hq[0] = ksol[k]; hs[0] = s; nh = 1;
                ara();
            }
        int once = nd, tasti = 0;
        for (int i = 0; i < ne && !tasti; i++) {
            memset(ik, 0, sizeof ik);
            ik['A'] = E[i].ik[0]; ik['B'] = E[i].ik[1]; ik['C'] = E[i].ik[2];
            int r = yerlestir(ksag[E[i].kural]);
            if (r < 0 || nd > EN - 64) { tasti = 1; break; }
            birlestir(E[i].sinif, r);
        }
        yeniden_kur();
        int canli = 0, sinif = 0;
        for (int n = 0; n < nd; n++) { canli += D[n].canli; sinif += ebeveyn[n] == n && uye_bas[n + 1] > uye_bas[n]; }
        egraf_dugum = canli; egraf_sinif = sinif; egraf_tur = tur;
        if (iz) { cikar(); fprintf(stderr, "    tur %d: %d eslesme, %d e-dugum, %d e-sinif, en iyi maliyet %g\n", tur, ne, canli, sinif, maliyet[bul(kok)]); }
        if (nd == once || tasti || canli > 50000) break;
    }
    cikar();
    return ifadeye(kok);
}
```

</details>

<details>
<summary>uret.c</summary>

```c
/* uret.c: sinir cikarimi ve C/NEON kod uretimi (Ders 19.18'in uretecinin genisletilmis hali). */
#include <stdlib.h>
#include <string.h>
#include "sinyal.h"

/* ---- sinir cikarimi: ciktinin bir noktasi icin her asamadan gereken goreli bolge ---- */
static int pay[EA][4];                                     /* x0, x1, y0, y1 */
static int kip_[EA], sade_;
static int ifd(int f) { return sade_ ? A[f].sade : A[f].kok; }
static void ayak(int e, int dx, int dy) {
    Ifade *x = &I[e];
    if (x->op == SAB) return;
    if (x->op == YUK) {
        int f = x->f, X = dx + x->dx, Y = dy + x->dy;
        if (X < pay[f][0]) pay[f][0] = X; if (X > pay[f][1]) pay[f][1] = X;
        if (Y < pay[f][2]) pay[f][2] = Y; if (Y > pay[f][3]) pay[f][3] = Y;
        if (f > 0) ayak(ifd(f), X, Y);
        return;
    }
    ayak(x->a, dx, dy); if (x->b >= 0) ayak(x->b, dx, dy);
}

/* ---- ifade yazimi: (x + dx, y + dy) noktasinda; satir ici asamalar acilir ---- */
static FILE *o;
static void yaz(int e, int dx, int dy, int v, int u, int ref) {   /* v: vektor; u: acma kaydirmasi (4u) */
    Ifade *x = &I[e];
    switch (x->op) {
    case SAB:
        if (v) fprintf(o, "vdupq_n_f32((float)%.9g)", x->c); else fprintf(o, ref ? "%.17g" : "(float)%.9g", x->c);
        return;
    case YUK: {
        int f = x->f, X = dx + x->dx, Y = dy + x->dy;
        if (f > 0 && !ref && kip_[f] == 1) { fprintf(o, "("); yaz(ifd(f), X, Y, v, u, ref); fprintf(o, ")"); return; }
        if (v) fprintf(o, "vld1q_f32(&%s_t[(y + %d - %s_y0) * %s_g + (x + %d - %s_x0)])", A[f].ad, Y, A[f].ad, A[f].ad, X + 4 * u, A[f].ad);
        else fprintf(o, "%s_t[(y + %d - %s_y0) * %s_g + (x + %d - %s_x0)]", A[f].ad, Y, A[f].ad, A[f].ad, X, A[f].ad);
        return;
    }
    case EKSI:
        if (v) { fprintf(o, "vnegq_f32("); yaz(x->a, dx, dy, v, u, ref); fprintf(o, ")"); }
        else { fprintf(o, "(-"); yaz(x->a, dx, dy, v, u, ref); fprintf(o, ")"); }
        return;
    }
    if (v) {
        Ifade *a = &I[x->a], *b = &I[x->b];
        if (x->op == TOPLA && (b->op == CARP || a->op == CARP)) {   /* a*b + c -> FMA */
            int m = b->op == CARP ? x->b : x->a, c = b->op == CARP ? x->a : x->b;
            fprintf(o, "vfmaq_f32("); yaz(c, dx, dy, v, u, ref); fprintf(o, ", "); yaz(I[m].a, dx, dy, v, u, ref); fprintf(o, ", "); yaz(I[m].b, dx, dy, v, u, ref); fprintf(o, ")");
            return;
        }
        if (x->op == CIKAR && b->op == CARP) {                         /* c - a*b -> FMS */
            fprintf(o, "vfmsq_f32("); yaz(x->a, dx, dy, v, u, ref); fprintf(o, ", "); yaz(b->a, dx, dy, v, u, ref); fprintf(o, ", "); yaz(b->b, dx, dy, v, u, ref); fprintf(o, ")");
            return;
        }
        fprintf(o, "%s(", x->op == TOPLA ? "vaddq_f32" : x->op == CIKAR ? "vsubq_f32" : "vmulq_f32");
        yaz(x->a, dx, dy, v, u, ref); fprintf(o, ", "); yaz(x->b, dx, dy, v, u, ref); fprintf(o, ")");
        return;
    }
    fprintf(o, "("); yaz(x->a, dx, dy, v, u, ref); fprintf(o, " %c ", x->op == TOPLA ? '+' : x->op == CIKAR ? '-' : '*'); yaz(x->b, dx, dy, v, u, ref); fprintf(o, ")");
}
static void tampon(int f, const char *tip, const char *x0, const char *x1, const char *y0, const char *y1, const char *g) {
    fprintf(o, "%s%s *%s_t; int %s_x0, %s_y0, %s_g;\n", g, tip, A[f].ad, A[f].ad, A[f].ad, A[f].ad);
    fprintf(o, "%s%s_x0 = %s; %s_y0 = %s; %s_g = (%s) - (%s);\n", g, A[f].ad, x0, A[f].ad, y0, A[f].ad, x1, x0);
    fprintf(o, "%s%s_t = malloc(sizeof(%s) * %s_g * ((%s) - (%s)));\n", g, A[f].ad, tip, A[f].ad, y1, y0);
}
static void dongu(int f, const char *X0, const char *X1, const char *Y0, const char *Y1, int v, int U, int ref, const char *g) {
    fprintf(o, "%sfor (int y = %s; y < %s; y++) {\n%s    int x = %s;\n", g, Y0, Y1, g, X0);
    if (v) {
        fprintf(o, "%s    for (; x + %d <= %s; x += %d) {\n", g, 4 * U, X1, 4 * U);
        for (int u = 0; u < U; u++) {
            fprintf(o, "%s        vst1q_f32(&%s_t[(y - %s_y0) * %s_g + (x + %d - %s_x0)], ", g, A[f].ad, A[f].ad, A[f].ad, 4 * u, A[f].ad);
            yaz(ifd(f), 0, 0, 1, u, 0); fprintf(o, ");\n");
        }
        fprintf(o, "%s    }\n", g);
    }
    fprintf(o, "%s    for (; x < %s; x++) %s_t[(y - %s_y0) * %s_g + (x - %s_x0)] = ", g, X1, A[f].ad, A[f].ad, A[f].ad, A[f].ad);
    yaz(ifd(f), 0, 0, 0, 0, ref); fprintf(o, ";\n%s}\n", g);
}
void zamanlama_yaz(FILE *f, const Zamanlama *z) {
    static const char *kad[] = {"kok", "satir", "serit"};
    for (int a = 1; a < na - 1; a++) fprintf(f, "%s:%s ", A[a].ad, kad[z->kip[a]]);
    fprintf(f, "serit=%d vektor=%d acma=%d paralel=%d", z->serit, z->vektor, z->acma, z->paralel);
}
/* sade = 0: kaynak ifadeler (referans icin, double ve skaler); sade = 1: e-graph ciktisi */
void kod_uret(FILE *out, const Zamanlama *z, int sade) {
    o = out; sade_ = sade;
    int ref = !sade, cikti = na - 1;
    for (int a = 0; a < na; a++) { kip_[a] = ref ? 0 : z->kip[a]; pay[a][0] = pay[a][2] = 1 << 20; pay[a][1] = pay[a][3] = -(1 << 20); }
    memset(pay[cikti], 0, sizeof pay[cikti]);
    ayak(ifd(cikti), 0, 0);
    const char *ad = ref ? "hat_ref" : "hat", *tip = ref ? "double" : "float";
    const char *S = ref ? "Y" : "SERIT";
    fprintf(o, "\n/* %s: ", ad); if (ref) fprintf(o, "kaynak ifadeler, butun asamalar kok, double, skaler"); else zamanlama_yaz(o, z); fprintf(o, " */\n");
    if (!ref) fprintf(o, "#undef SERIT\n#define SERIT %d\n", z->serit);
    fprintf(o, "typedef struct { const float *g; int g_adim; float *out; int G, Y; } B_%s;\n", ad);
    /* bir serit (y0..y1) icin govde: seritte asamalar + cikti */
    fprintf(o, "static void %s_serit(void *bv, size_t i) {\n    B_%s *b = bv; int G = b->G, Y = b->Y; (void)G;\n", ad, ad);
    fprintf(o, "    int sy0 = (int)i * %s, sy1 = sy0 + %s < Y ? sy0 + %s : Y;\n", S, S, S);
    fprintf(o, "    const float *%s_t = b->g; const int %s_x0 = 0, %s_y0 = 0, %s_g = b->g_adim; (void)%s_x0; (void)%s_y0;\n", A[0].ad, A[0].ad, A[0].ad, A[0].ad, A[0].ad, A[0].ad);
    for (int a = 1; a < cikti; a++) {
        if (kip_[a] == 0) fprintf(o, "    extern %s *%s_%s_kt; extern int %s_%s_kx0, %s_%s_ky0, %s_%s_kg;\n    const %s *%s_t = %s_%s_kt; const int %s_x0 = %s_%s_kx0, %s_y0 = %s_%s_ky0, %s_g = %s_%s_kg;\n",
                                 tip, ad, A[a].ad, ad, A[a].ad, ad, A[a].ad, ad, A[a].ad, tip, A[a].ad, ad, A[a].ad, A[a].ad, ad, A[a].ad, A[a].ad, ad, A[a].ad, A[a].ad, ad, A[a].ad);
        if (kip_[a] != 2) continue;
        char x0[48], x1[48], y0[48], y1[48];
        snprintf(x0, 48, "%d", pay[a][0]); snprintf(x1, 48, "G + %d", pay[a][1]);
        snprintf(y0, 48, "sy0 + %d", pay[a][2]); snprintf(y1, 48, "sy1 + %d", pay[a][3]);
        fprintf(o, "    /* %s: seritte, kenar payiyla */\n", A[a].ad);
        tampon(a, tip, x0, x1, y0, y1, "    ");
        dongu(a, x0, x1, y0, y1, z->vektor && !ref, z->acma, ref, "    ");
    }
    fprintf(o, "    float *%s_t = b->out; const int %s_x0 = 0, %s_y0 = 0, %s_g = G;\n", A[cikti].ad, A[cikti].ad, A[cikti].ad, A[cikti].ad);
    dongu(cikti, "0", "G", "sy0", "sy1", z->vektor && !ref, z->acma, ref, "    ");
    for (int a = 1; a < cikti; a++) if (kip_[a] == 2) fprintf(o, "    free(%s_t);\n", A[a].ad);
    fprintf(o, "}\n");
    for (int a = 1; a < cikti; a++) if (kip_[a] == 0) fprintf(o, "%s *%s_%s_kt; int %s_%s_kx0, %s_%s_ky0, %s_%s_kg;\n", tip, ad, A[a].ad, ad, A[a].ad, ad, A[a].ad, ad, A[a].ad);
    /* ust duzey: kok asamalari once (siralı), sonra seritler */
    fprintf(o, "void %s(const float *g, int g_adim, float *out, int G, int Y) {\n    B_%s b = {g, g_adim, out, G, Y};\n", ad, ad);
    for (int a = 1; a < cikti; a++) {
        if (kip_[a] != 0) continue;
        char x0[48], x1[48], y0[48], y1[48];
        snprintf(x0, 48, "%d", pay[a][0]); snprintf(x1, 48, "G + %d", pay[a][1]);
        snprintf(y0, 48, "%d", pay[a][2]); snprintf(y1, 48, "Y + %d", pay[a][3]);
        fprintf(o, "    { const float *%s_t = g; const int %s_x0 = 0, %s_y0 = 0, %s_g = g_adim; (void)%s_x0; (void)%s_y0;\n", A[0].ad, A[0].ad, A[0].ad, A[0].ad, A[0].ad, A[0].ad);
        for (int c = 1; c < a; c++) if (kip_[c] == 0) fprintf(o, "      const %s *%s_t = %s_%s_kt; const int %s_x0 = %s_%s_kx0, %s_y0 = %s_%s_ky0, %s_g = %s_%s_kg;\n",
                                                             tip, A[c].ad, ad, A[c].ad, A[c].ad, ad, A[c].ad, A[c].ad, ad, A[c].ad, A[c].ad, ad, A[c].ad);
        fprintf(o, "      /* %s: kok */\n", A[a].ad);
        tampon(a, tip, x0, x1, y0, y1, "      ");
        dongu(a, x0, x1, y0, y1, z->vektor && !ref, z->acma, ref, "      ");
        fprintf(o, "      %s_%s_kt = %s_t; %s_%s_kx0 = %s_x0; %s_%s_ky0 = %s_y0; %s_%s_kg = %s_g; }\n", ad, A[a].ad, A[a].ad, ad, A[a].ad, A[a].ad, ad, A[a].ad, A[a].ad, ad, A[a].ad, A[a].ad);
    }
    fprintf(o, "    size_t n = (size_t)((Y + %s - 1) / %s);\n", S, S);
    if (z->paralel && !ref) fprintf(o, "    dispatch_apply_f(n, dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_HIGH, 0), &b, %s_serit);\n", ad);
    else fprintf(o, "    for (size_t i = 0; i < n; i++) %s_serit(&b, i);\n", ad);
    for (int a = 1; a < cikti; a++) if (kip_[a] == 0) fprintf(o, "    free(%s_%s_kt);\n", ad, A[a].ad);
    fprintf(o, "}\n");
}
```

</details>

<details>
<summary>sinyal.c</summary>

```c
/* sinyal.c: Faz 19 projesi, ana program.
   kullanim: sinyal hat.sy [-G 2048 -Y 2048] [-ara] [-zaman "kok satir ... serit=.. vektor=.. acma=.. paralel=.."] [-sadesiz] [-o cikti.c]
   1. DSL'i oku  2. her asamayi e-graph ile sadelestir  3. sadelestirmeyi Z3 ile gercel sayilarda ispatla
   4. zamanlama uzayini olcerek ara (-ara) ya da verilen zamanlamayi kullan  5. C kodu yaz */
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include "sinyal.h"

static int G = 2048, Y = 2048;
/* a, c'nin ifadesinde (satir ici asamalar uzerinden) kullaniliyor mu */
static int kullanir(int e, int a, const Zamanlama *z) {
    Ifade *x = &I[e];
    if (x->op == SAB) return 0;
    if (x->op == YUK) return x->f == a || (x->f > 0 && z->kip[x->f] == 1 && kullanir(A[x->f].sade, a, z));
    return kullanir(x->a, a, z) || (x->b >= 0 && kullanir(x->b, a, z));
}
/* gecerli zamanlama: seritte hesaplanan bir asamayi kok bir asama tuketemez (kok asamalar seritlerden once) */
static int gecerli(const Zamanlama *z) {
    for (int a = 1; a < na - 1; a++) if (z->kip[a] == 2)
        for (int c = a + 1; c < na - 1; c++) if (z->kip[c] == 0 && kullanir(A[c].sade, a, z)) return 0;
    return 1;
}
static double dene(const Zamanlama *z, double *hata) {   /* uret, derle, calistir: sure (ms) */
    FILE *f = fopen("_aday.c", "w");
    fprintf(f, "#include <stdlib.h>\n#include <arm_neon.h>\n#include <dispatch/dispatch.h>\n");
    kod_uret(f, z, 1); kod_uret(f, z, 0);
    fclose(f);
    if (system("cc -O3 -w -o _aday _aday.c surucu.c -lm")) return -1;
    char k[64]; snprintf(k, sizeof k, "./_aday %d %d", G, Y);
    FILE *p = popen(k, "r"); double t = -1; *hata = -1;
    if (fscanf(p, "%lf %lf", &t, hata) != 2) t = -1;
    pclose(p);
    return t;
}
int main(int argc, char **argv) {
    const char *dosya = NULL, *cikti = "uretilen.c", *zs = NULL; int ara = 0, sadesiz = 0;
    for (int i = 1; i < argc; i++) {
        if (!strcmp(argv[i], "-G")) G = atoi(argv[++i]); else if (!strcmp(argv[i], "-Y")) Y = atoi(argv[++i]);
        else if (!strcmp(argv[i], "-ara")) ara = 1; else if (!strcmp(argv[i], "-o")) cikti = argv[++i];
        else if (!strcmp(argv[i], "-zaman")) zs = argv[++i]; else if (!strcmp(argv[i], "-sadesiz")) sadesiz = 1; else dosya = argv[i];
    }
    if (!dosya) { fprintf(stderr, "kullanim: sinyal hat.sy [-G n -Y n] [-ara] [-zaman ...] [-o cikti.c]\n"); return 2; }
    hat_oku(dosya);
    /* 2-3. sadelestirme ve dogrulama */
    printf("== sadelestirme (e-graph) ve dogrulama (Z3, gercel sayilar)\n");
    for (int a = 1; a < na; a++) {
        int c0 = 0, c1 = 0, n0 = islem_sayisi(A[a].kok, &c0);
        A[a].sade = sadesiz ? A[a].kok : sadelestir(A[a].kok, 0);
        int n1 = islem_sayisi(A[a].sade, &c1);
        int z = z3_esit(A[a].kok, A[a].sade);
        printf("  %s: %d islem (%d carpma) -> %d islem (%d carpma); %d tur, %d e-dugum; Z3: %s\n", A[a].ad, n0, c0, n1, c1, egraf_tur, egraf_dugum,
               z == 1 ? "esit (ispat)" : z == 0 ? "ESIT DEGIL" : "bilinmiyor");
        printf("    once:  "); ifade_yaz(stdout, A[a].kok); printf("\n    sonra: "); ifade_yaz(stdout, A[a].sade); printf("\n");
        if (z != 1) { fprintf(stderr, "sadelestirme dogrulanamadi; kaynak ifade kullaniliyor\n"); A[a].sade = A[a].kok; }
    }
    /* 4. zamanlama */
    Zamanlama en = {{0}, 16, 1, 2, 1}; double en_t = 1e30, h;
    if (ara) {
        printf("== otomatik ayarlama (%d x %d)\n", G, Y);
        int ara_sayisi = na - 2, seritler[] = {4, 16, 64}, acmalar[] = {1, 2, 4}, sayac = 0;
        int kipsay = 1; for (int i = 0; i < ara_sayisi; i++) kipsay *= 3;
        struct timespec t0, t1; clock_gettime(CLOCK_MONOTONIC, &t0);
        FILE *gunluk = fopen("ayar.log", "w");
        for (int km = 0; km < kipsay; km++)
            for (int si = 0; si < 3; si++) for (int v = 0; v < 2; v++) for (int ai = 0; ai < (v ? 3 : 1); ai++) for (int pr = 0; pr < 2; pr++) {
                Zamanlama z = {{0}, seritler[si], v, acmalar[ai], pr};
                int k = km, seritli = 0;
                for (int a = 1; a <= ara_sayisi; a++) { z.kip[a] = k % 3; k /= 3; seritli |= z.kip[a] == 2; }
                if (!seritli && !pr && si) continue;     /* serit boyu yalniz seritte ya da paralelde anlamli */
                if (!gecerli(&z)) continue;
                double t = dene(&z, &h); sayac++;
                fprintf(gunluk, "%.3f %.2e ", t, h); zamanlama_yaz(gunluk, &z); fprintf(gunluk, "\n");
                if (t < 0 || h < 0 || h > 1e-4) { printf("  BASARISIZ ya da HATALI (hata %.1e): ", h); zamanlama_yaz(stdout, &z); printf("\n"); continue; }
                if (t < en_t) { en_t = t; en = z; printf("  %7.3f ms  (hata %.1e)  ", t, h); zamanlama_yaz(stdout, &z); printf("\n"); }
            }
        clock_gettime(CLOCK_MONOTONIC, &t1);
        fclose(gunluk);
        printf("  %d zamanlama denendi, %.0f s; en iyi %.3f ms\n", sayac, t1.tv_sec - t0.tv_sec + (t1.tv_nsec - t0.tv_nsec) * 1e-9, en_t);
    } else if (zs) {
        char *s = strdup(zs), *t; int a = 1;
        for (t = strtok(s, " "); t; t = strtok(NULL, " ")) {
            if (!strcmp(t, "kok")) en.kip[a++] = 0; else if (!strcmp(t, "satir")) en.kip[a++] = 1; else if (!strcmp(t, "serit")) en.kip[a++] = 2;
            else sscanf(t, "serit=%d", &en.serit), sscanf(t, "vektor=%d", &en.vektor), sscanf(t, "acma=%d", &en.acma), sscanf(t, "paralel=%d", &en.paralel);
        }
        en_t = dene(&en, &h);
        printf("== zamanlama: "); zamanlama_yaz(stdout, &en); printf("\n  %.3f ms, en buyuk goreli hata %.1e\n", en_t, h);
    }
    /* 5. cikti */
    FILE *f = fopen(cikti, "w");
    fprintf(f, "/* sinyal ile uretildi: %s, zamanlama: ", dosya); zamanlama_yaz(f, &en); fprintf(f, " */\n");
    fprintf(f, "#include <stdlib.h>\n#include <arm_neon.h>\n#include <dispatch/dispatch.h>\n");
    kod_uret(f, &en, 1); kod_uret(f, &en, 0);
    fclose(f);
    printf("== %s yazildi\n", cikti);
    return 0;
}
```

</details>

<details>
<summary>surucu.c</summary>

```c
/* surucu.c: uretilen hat()'i ayni dosyadaki hat_ref() ile karsilastirir ve olcer.
   kullanim: surucu G Y  ->  "sure_ms en_buyuk_goreli_hata" */
#include <math.h>
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
void hat(const float *g, int g_adim, float *out, int G, int Y);
void hat_ref(const float *g, int g_adim, float *out, int G, int Y);
static double simdi(void) { struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec + t.tv_nsec * 1e-9; }
int main(int argc, char **argv) {
    pthread_set_qos_class_self_np(QOS_CLASS_USER_INTERACTIVE, 0);
    int G = atoi(argv[1]), Y = atoi(argv[2]), P = 16, adim = G + 2 * P;
    float *gb = malloc(sizeof(float) * adim * (Y + 2 * P)), *g = gb + P * adim + P;
    float *out = malloc(sizeof(float) * G * Y), *ref = malloc(sizeof(float) * G * Y);
    unsigned s = 12345;
    for (long i = 0; i < (long)adim * (Y + 2 * P); i++) { s = s * 1103515245u + 12345u; gb[i] = (float)((s >> 8) * 0.70710678118654752 / 16777216.0); }   /* tam duyarlikli, kesin olmayan degerler */
    hat_ref(g, adim, ref, G, Y);
    double en = 1e9;
    for (int t = 0; t < 7; t++) { double a = simdi(); hat(g, adim, out, G, Y); double b = simdi(); if (b - a < en) en = b - a; }
    double hata = 0, olcek = 0;
    for (long i = 0; i < (long)G * Y; i++) if (fabs(ref[i]) > olcek) olcek = fabs(ref[i]);
    for (long i = 0; i < (long)G * Y; i++) { double e = fabs((double)out[i] - ref[i]) / (olcek + 1e-30); if (e > hata) hata = e; }
    printf("%.3f %.2e\n", en * 1e3, hata);
    return 0;
}
```

</details>

<details>
<summary>Makefile ve binom.sy</summary>

```make
CFLAGS = -std=c11 -O2 -Wall -Wextra
KAYNAK = sinyal.c hat.c sadelestir.c dogrula.c uret.c
sinyal: $(KAYNAK) sinyal.h
	cc $(CFLAGS) -o sinyal $(KAYNAK)
```

```text
# binom.sy: 5x5 binom (1 4 6 4 1)/16 bulaniklastirmasi, ayrilabilir; ardindan kenar vurgusu
girdi g
fonk yat = 0.0625 * g(-2, 0) + 0.25 * g(-1, 0) + 0.375 * g(0, 0) + 0.25 * g(1, 0) + 0.0625 * g(2, 0)
fonk dik = 0.0625 * yat(0, -2) + 0.25 * yat(0, -1) + 0.375 * yat(0, 0) + 0.25 * yat(0, 1) + 0.0625 * yat(0, 2)
fonk cikti = 2 * g(0, 0) - dik(0, 0) + 0.5 * dik(0, 0) - 0.5 * dik(0, 0)
```

</details>

