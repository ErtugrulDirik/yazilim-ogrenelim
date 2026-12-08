---
title: "18.16 Vaka 6: hesaplama çekirdeği DSL'i"
description: "Vektör ifadelerini döngülere ve NEON intrinsics'e çeviren bir DSL: eleman eleman çıktılar ve indirgemeler; ifade ağacı yerine DAG; elemana göre değişmeyen hesapların döngü dışına çıkması; skaler ve NEON üretimi, kalan elemanlar döngüsü ve çoklu biriktiriciler; Clang'ın aynı skaler kodda çarpmaları vektörleştirip toplamaları sırayla yapması ve nedeni; DSL anlamının toplama sırasını serbest bırakması; nokta çarpımda 16 kata varan hızlanma ve sonuçtaki küçük farklar."
---

Faz 11'de NEON intrinsics'i elle yazdık (Ders 11.14): `vld1q_f32`, `vfmaq_f32`, `vaddvq_f32`, kalan elemanlar için bir skaler döngü, gecikmeyi gizlemek için birden çok biriktirici. Her yeni çekirdek için aynı iskeleti yeniden yazmak gerekiyordu. Bu vaka o iskeleti bir **üreticiye** koyuyor: kullanıcı çekirdeği vektör ifadeleriyle yazıyor (Halide, ISPC, NumPy'nin ifadeleri ve GPU shader dilleri gibi; Ders 18.1), araç skaler ya da NEON C kodu üretiyor. Ders 18.18'de aynı aracın optimizasyon geçişlerine döneceğiz.

---

## 1. Dil

```text
# saxpy: y = a*x + y, BLAS'in en bilinen cekirdegi
cekirdek saxpy(n; float a; float x[n]; float y[n]; out float z[n]) {
    z = a * x + y;
}
```

```text
# nokta carpim ve en buyuk mutlak fark
cekirdek nokta(n; float x[n]; float y[n]; out float s; out float m) {
    s = toplam(x * y);
    m = enbuyuk(mutlak(x - y));
}
```

Bir çekirdeğin parametreleri skalerler (`float a`), aynı uzunlukta vektörler (`float x[n]`) ve çıktılar (`out`). Gövde üç tür satırdan oluşuyor: geçici bir değer (`t = a * x;`), eleman eleman bir çıktı vektörü (`z = a * x + y;`) ve skaler bir çıktıya **indirgeme** (`s = toplam(x * y);`, `m = enbuyuk(...)`). Vektörlerle skalerler serbestçe karışıyor: `a * x`, `a`'yı her elemana uyguluyor (yayma, broadcasting). Döngü, indis, bellek ve SIMD şeritleri dilde yok; hepsi üreticinin işi.

## 2. Ara temsil: DAG

Ayrıştırıcı ifadeleri bir ağaç olarak değil, bir **DAG** (yönlü döngüsüz çizge) olarak kuruyor: her düğüm bir işlem ve işlenenlerinin düğüm numaraları; aynı işlem aynı işlenenlerle ikinci kez istenirse yeni düğüm kurulmuyor, var olan döndürülüyor (Faz 16'daki değer numaralandırma; Ders 18.18'de ayrıntılı):

```c
/* ---- ara temsil ---- */
typedef enum { D_SABIT, D_SKALER, D_YUKLE, D_TOPLA, D_CIKAR, D_CARP, D_BOL, D_EN_AZ, D_EN_COK, D_KOK, D_MUTLAK, D_EKSI } DTur;
static const char *dad[] = {"sabit", "skaler", "yukle", "topla", "cikar", "carp", "bol", "en_az", "en_cok", "kok", "mutlak", "eksi"};
typedef struct { DTur tur; int a, b; float f; int param; int degisken; } Dugum;   /* degisken: elemana gore degisir mi */
static Dugum d[4096]; static int nd;
static int opt = 1;                     /* 0: hash-consing ve sadelestirme kapali */
static int katlanan, sadelesen, paylasilan;

static int dugum(DTur t, int a, int b, float f, int param) {
```

Her düğüm bir bilgi daha taşıyor: **elemana göre değişip değişmediği** (`degisken`). Bir vektör yüklemesi değişken; bir skaler parametre, bir sabit ve yalnızca bunlardan hesaplanan bir değer değişmez. Değişmez düğümler döngünün **dışında** bir kez hesaplanıyor; Faz 16'daki döngüde değişmeyen kodun dışarı taşınması (LICM) burada DAG'ın kurulurken kendiliğinden geliyor.

```text
$ cekirdek ir nokta.ck
  %0   = yukle   x
  %1   = yukle   y
  %2   = carp    %0, %1
  %3   = cikar   %0, %1
  %4   = mutlak  %3
  s += toplam %2
  m <- enbuyuk %4
5 dugum, 3 aritmetik islem (3 eleman basina); katlanan 0, sadelesen 0, paylasilan 2
```

## 3. Skaler üretim

```text
$ cekirdek skaler saxpy.ck
/* saxpy: cekirdek ile uretildi (skaler) */
#include <math.h>
void saxpy(int n, float a, const float *restrict x, const float *restrict y, float *restrict z) {
    for (int i = 0; i < n; i++) {
        const float t2 = a * x[i];
        const float t4 = t2 + y[i];
        z[i] = t4;
    }
}
```

Girdi vektörleri `const float *restrict`, çıktılar `float *restrict`. `restrict`, vektörlerin birbiriyle örtüşmediğini C derleyicisine söylüyor (Ders 11.5, 16.20); DSL'in anlamı bunu bir **sözleşme** olarak koyuyor: çağıran aynı diziyi hem girdi hem çıktı olarak veremez. Bu sözleşme olmasaydı C derleyicisi her yazmadan sonra girdileri yeniden okumak zorunda kalırdı.

## 4. NEON üretimi

```text
$ cekirdek neon nokta.ck -acilim=2
/* nokta: cekirdek ile uretildi (NEON, 2 x 4 serit) */
#include <arm_neon.h>
#include <math.h>
void nokta(int n, const float *restrict x, const float *restrict y, float *restrict s, float *restrict m) {
    float32x4_t b0_0 = vdupq_n_f32(0.0f);
    float32x4_t b0_1 = vdupq_n_f32(0.0f);
    float32x4_t b1_0 = vdupq_n_f32(-INFINITY);
    float32x4_t b1_1 = vdupq_n_f32(-INFINITY);
    int i = 0;
    for (; i + 8 <= n; i += 8) {
        const float32x4_t u2_0 = vmulq_f32(vld1q_f32(x + i + 0), vld1q_f32(y + i + 0));
        const float32x4_t u3_0 = vsubq_f32(vld1q_f32(x + i + 0), vld1q_f32(y + i + 0));
        const float32x4_t u4_0 = vabsq_f32(u3_0);
        const float32x4_t u2_1 = vmulq_f32(vld1q_f32(x + i + 4), vld1q_f32(y + i + 4));
        const float32x4_t u3_1 = vsubq_f32(vld1q_f32(x + i + 4), vld1q_f32(y + i + 4));
        const float32x4_t u4_1 = vabsq_f32(u3_1);
        b0_0 = vaddq_f32(b0_0, u2_0);
        b1_0 = vmaxnmq_f32(b1_0, u4_0);
        b0_1 = vaddq_f32(b0_1, u2_1);
        b1_1 = vmaxnmq_f32(b1_1, u4_1);
    }
    b0_0 = vaddq_f32(b0_0, b0_1);
    float s0 = vaddvq_f32(b0_0);
    b1_0 = vmaxnmq_f32(b1_0, b1_1);
    float s1 = vmaxnmvq_f32(b1_0);
    for (; i < n; i++) {   /* kalan elemanlar */
        const float t2 = x[i] * y[i];
        const float t3 = x[i] - y[i];
        const float t4 = fabsf(t3);
        s0 += t2;
        s1 = fmaxf(s1, t4);
    }
    *s = s0;
    *m = s1;
}
```

Üretilen kodun yapısı Faz 11'deki elle yazılmış çekirdeklerin aynısı:

- **Yayma:** döngü dışı değerler `vdupq_n_f32` ile dört şeride kopyalanıyor.
- **Ana döngü:** her turda `4 × acilim` eleman; her DAG düğümü bir NEON intrinsic'i (`vmulq_f32`, `vsubq_f32`, `vabsq_f32`, ...). İfade çevirisi yine bir katamorfizma (Ders 17.18): her düğüm türü için bir intrinsic adı.
- **Çoklu biriktiriciler:** her indirgeme için `acilim` kadar bağımsız biriktirici (`b0_0`, `b0_1`). Bir `fadd`'in gecikmesi birkaç çevrim; tek bir biriktiriciyle her toplama bir öncekini beklemek zorunda. Bağımsız biriktiriciler bu bekleyişleri üst üste bindiriyor (Ders 11.2'deki gecikme ve verim farkı).
- **Yatay indirgeme:** döngüden sonra biriktiriciler birleştiriliyor ve `vaddvq_f32` / `vmaxnmvq_f32` ile dört şerit tek bir sayıya indiriliyor.
- **Kalan elemanlar:** `n`, `4 × acilim`'in katı değilse son elemanlar skaler döngüyle.

```c
/* ---- C uretimi ---- */
static int acilim = 1;
static void imza(void) {
    printf("void %s(int %s", ck_ad, uzunluk_ad);
    for (int i = 0; i < np; i++) {
        if (prm[i].vektor) printf(", %sfloat *restrict %s", prm[i].cikti ? "" : "const ", prm[i].ad);
        else if (prm[i].cikti) printf(", float *restrict %s", prm[i].ad);
        else printf(", float %s", prm[i].ad);
    }
    printf(")");
}
/* skaler bir dugumun C ifadesi (eleman indisi: i, okunan gecici adlari t<no>) */
static void skaler_ifade(int i, int ofs_k) {
    const Dugum *x = &d[i];
    switch (x->tur) {
    case D_SABIT: {                                  /* gecerli bir C float sabiti: 2 -> 2.0f */
        char b[48];
        snprintf(b, sizeof b, "%.9g", x->f);
        printf("%s%sf", b, strpbrk(b, ".eni") ? "" : ".0");
        return;
    }
    case D_SKALER: printf("%s", prm[x->param].ad); return;
    case D_YUKLE: printf("%s[i%s]", prm[x->param].ad, ofs_k ? " + k" : ""); return;
    default: break;
    }
    printf("t%d", i);
}
static void skaler_govde(const char *ofs) {           /* dongu icindeki degisken dugumler, sirayla */
    for (int i = 0; i < nd; i++) {
        if (!canli[i] || !d[i].degisken || d[i].tur < D_TOPLA) continue;
        printf("        const float t%d = ", i);
        const Dugum *x = &d[i];
        static const char *op[] = {0, 0, 0, " + ", " - ", " * ", " / "};
        if (x->tur <= D_BOL) { skaler_ifade(x->a, 0); printf("%s", op[x->tur]); skaler_ifade(x->b, 0); }
        else if (x->tur <= D_EN_COK) { printf("%s(", x->tur == D_EN_AZ ? "fminf" : "fmaxf"); skaler_ifade(x->a, 0); printf(", "); skaler_ifade(x->b, 0); printf(")"); }
        else if (x->tur == D_EKSI) { printf("-"); skaler_ifade(x->a, 0); }
        else { printf("%s(", x->tur == D_KOK ? "sqrtf" : "fabsf"); skaler_ifade(x->a, 0); printf(")"); }
        printf(";\n");
    }
    for (int c = 0; c < nc; c++) {
        printf("        ");
        if (cikti[c].tur == C_VEKTOR) { printf("%s[i] = ", prm[cikti[c].param].ad); skaler_ifade(cikti[c].deger, 0); }
        else if (cikti[c].tur == C_TOPLAM) { printf("s%d += ", c); skaler_ifade(cikti[c].deger, 0); }
        else { printf("s%d = fmaxf(s%d, ", c, c); skaler_ifade(cikti[c].deger, 0); printf(")"); }
        printf(";\n");
    }
    (void)ofs;
}
static void dongu_disi(void) {                         /* elemana gore degismeyen hesaplar dongunun disinda */
    for (int i = 0; i < nd; i++) {
        if (!canli[i] || d[i].degisken || d[i].tur < D_TOPLA) continue;
        printf("    const float t%d = ", i);
        const Dugum *x = &d[i];
        static const char *op[] = {0, 0, 0, " + ", " - ", " * ", " / "};
        if (x->tur <= D_BOL) { skaler_ifade(x->a, 0); printf("%s", op[x->tur]); skaler_ifade(x->b, 0); }
        else if (x->tur <= D_EN_COK) { printf("%s(", x->tur == D_EN_AZ ? "fminf" : "fmaxf"); skaler_ifade(x->a, 0); printf(", "); skaler_ifade(x->b, 0); printf(")"); }
        else if (x->tur == D_EKSI) { printf("-"); skaler_ifade(x->a, 0); }
        else { printf("%s(", x->tur == D_KOK ? "sqrtf" : "fabsf"); skaler_ifade(x->a, 0); printf(")"); }
        printf(";\n");
    }
}
static void skaler_uret(void) {
    printf("/* %s: cekirdek ile uretildi (skaler) */\n#include <math.h>\n", ck_ad);
    imza(); printf(" {\n");
    dongu_disi();
    for (int c = 0; c < nc; c++) if (cikti[c].tur != C_VEKTOR) printf("    float s%d = %s;\n", c, cikti[c].tur == C_TOPLAM ? "0.0f" : "-INFINITY");
    printf("    for (int i = 0; i < %s; i++) {\n", uzunluk_ad);
    skaler_govde("");
    printf("    }\n");
    for (int c = 0; c < nc; c++) if (cikti[c].tur != C_VEKTOR) printf("    *%s = s%d;\n", prm[cikti[c].param].ad, c);
    printf("}\n");
}

/* NEON: 4 serit; acilim K kadar bagimsiz yinelemeyi (ve indirgeme biriktiricisini) yan yana */
static void neon_deger(int i, int k) {
    const Dugum *x = &d[i];
    switch (x->tur) {
    case D_SABIT: case D_SKALER: printf("v%d", i); return;        /* dongu disinda yayinlandi */
    case D_YUKLE: printf("vld1q_f32(%s + i + %d)", prm[x->param].ad, 4 * k); return;
    default: break;
    }
    if (!x->degisken) printf("v%d", i); else printf("u%d_%d", i, k);
}
static void neon_uret(void) {
    printf("/* %s: cekirdek ile uretildi (NEON, %d x 4 serit) */\n#include <arm_neon.h>\n#include <math.h>\n", ck_ad, acilim);
    imza(); printf(" {\n");
    dongu_disi();
    for (int i = 0; i < nd; i++)                       /* dongu disi degerler vektore yayinlanir */
        if (canli[i] && !d[i].degisken) {
            printf("    const float32x4_t v%d = vdupq_n_f32(", i);
            skaler_ifade(i, 0);
            printf(");\n");
        }
    for (int c = 0; c < nc; c++)
        if (cikti[c].tur != C_VEKTOR)
            for (int k = 0; k < acilim; k++)
                printf("    float32x4_t b%d_%d = vdupq_n_f32(%s);\n", c, k, cikti[c].tur == C_TOPLAM ? "0.0f" : "-INFINITY");
    printf("    int i = 0;\n    for (; i + %d <= %s; i += %d) {\n", 4 * acilim, uzunluk_ad, 4 * acilim);
    for (int k = 0; k < acilim; k++)
        for (int i = 0; i < nd; i++) {
            if (!canli[i] || !d[i].degisken || d[i].tur < D_TOPLA) continue;
            const Dugum *x = &d[i];
            static const char *fn[] = {0, 0, 0, "vaddq_f32", "vsubq_f32", "vmulq_f32", "vdivq_f32", "vminnmq_f32", "vmaxnmq_f32", "vsqrtq_f32", "vabsq_f32", "vnegq_f32"};
            printf("        const float32x4_t u%d_%d = %s(", i, k, fn[x->tur]);
            neon_deger(x->a, k);
            if (x->b >= 0) { printf(", "); neon_deger(x->b, k); }
            printf(");\n");
        }
    for (int k = 0; k < acilim; k++)
        for (int c = 0; c < nc; c++) {
            printf("        ");
            if (cikti[c].tur == C_VEKTOR) { printf("vst1q_f32(%s + i + %d, ", prm[cikti[c].param].ad, 4 * k); neon_deger(cikti[c].deger, k); printf(");\n"); }
            else { printf("b%d_%d = %s(b%d_%d, ", c, k, cikti[c].tur == C_TOPLAM ? "vaddq_f32" : "vmaxnmq_f32", c, k); neon_deger(cikti[c].deger, k); printf(");\n"); }
        }
    printf("    }\n");
    for (int c = 0; c < nc; c++)                       /* biriktiricileri birlestir, yatay indirge */
        if (cikti[c].tur != C_VEKTOR) {
            for (int k = 1; k < acilim; k++)
                printf("    b%d_0 = %s(b%d_0, b%d_%d);\n", c, cikti[c].tur == C_TOPLAM ? "vaddq_f32" : "vmaxnmq_f32", c, c, k);
            printf("    float s%d = %s(b%d_0);\n", c, cikti[c].tur == C_TOPLAM ? "vaddvq_f32" : "vmaxnmvq_f32", c);
        }
    printf("    for (; i < %s; i++) {   /* kalan elemanlar */\n", uzunluk_ad);
    skaler_govde("");
    printf("    }\n");
    for (int c = 0; c < nc; c++) if (cikti[c].tur != C_VEKTOR) printf("    *%s = s%d;\n", prm[cikti[c].param].ad, c);
    printf("}\n");
}

int main(int argc, char **argv) {
    if (argc < 3) { fprintf(stderr, "kullanim: cekirdek (ir|skaler|neon) dosya.ck [-O0] [-acilim=K]\n"); return 1; }
    for (int i = 3; i < argc; i++) {
        if (!strcmp(argv[i], "-O0")) opt = 0;
        else if (!strncmp(argv[i], "-acilim=", 8)) acilim = atoi(argv[i] + 8);
    }
    FILE *f = fopen(argv[2], "rb");
    if (!f) { perror(argv[2]); return 1; }
    static char metin[1 << 16];
    metin[fread(metin, 1, sizeof metin - 1, f)] = 0;
    fclose(f);
    cekirdek_oku(metin);
    for (int i = 0; i < nc; i++) isaretle(cikti[i].deger);
    if (!opt) for (int i = 0; i < nd; i++) canli[i] = 1;   /* -O0: olu kod da uretilir */
    if (!strcmp(argv[1], "ir")) ir_yaz();
    else if (!strcmp(argv[1], "skaler")) skaler_uret();
    else if (!strcmp(argv[1], "neon")) neon_uret();
    return 0;
}
```

## 5. Ölçüm

Skaler, NEON (`acilim=1`) ve NEON (`acilim=4`) sürümlerini aynı programda derleyip 4096 elemanlı (L1 önbelleğe sığan) vektörlerde ölçen bir betik (`olc.sh`; her sürüm 20 000 kez, beş ölçümün en iyisi):

```text
$ ./olc.sh saxpy.ck "f(N, a, x, y, z)"
vektor farki 0, skaler sonuc 0 / 0, neon 0 / 0
eleman basina: skaler 0.090 ns, neon 0.095 ns (0.9 kat), neon 4 acilim 0.057 ns (1.6 kat)
$ ./olc.sh nokta.ck "f(N, x, y, &s, &m)"
vektor farki 0, skaler sonuc -10.4199 / 10.5, neon -10.42 / 10.5
eleman basina: skaler 0.848 ns, neon 0.205 ns (4.1 kat), neon 4 acilim 0.075 ns (11.4 kat)
$ ./olc.sh ic.ck "f(N, x, y, &s)"
vektor farki 0, skaler sonuc -10.4199 / 0, neon -10.42 / 0
eleman basina: skaler 0.830 ns, neon 0.201 ns (4.1 kat), neon 4 acilim 0.054 ns (15.4 kat)
```

(`ic.ck` yalnızca nokta çarpımı: `s = toplam(x * y);`.)

İki çok farklı tablo:

**saxpy**'de skaler ve NEON (`acilim=1`) aynı hızda. Bunun nedeni Clang'ın skaler döngüyü **kendisi** vektörleştirmesi (Ders 11.15): eleman eleman bağımsız bir döngüde vektörleştirmeyi engelleyen hiçbir şey yok. Üreticinin NEON çıktısı bu durumda gereksiz; açılım hafif bir kazanç getiriyor.

**İndirgemelerde** ise NEON yaklaşık 4 kat, dört biriktiriciyle 12–16 kat hızlı. Clang'ın skaler nokta çarpımına ne yaptığına bakalım:

```text
$ clang -O2 -S ic_skaler.c   (döngünün gövdesi)
LBB0_7:                                 ; =>This Inner Loop Header: Depth=1
	ldp	q1, q2, [x11, #-32]
	ldp	q3, q4, [x11], #64
	ldp	q5, q6, [x12, #-32]
	ldp	q7, q16, [x12], #64
	fmul.4s	v1, v1, v5
	mov	s5, v1[3]
	mov	s17, v1[2]
	mov	s18, v1[1]
	fmul.4s	v2, v2, v6
	mov	s6, v2[3]
	mov	s19, v2[2]
	...
	fadd	s0, s0, s1
	fadd	s0, s0, s18
	fadd	s0, s0, s17
	fadd	s0, s0, s5
	...
```

Clang **çarpmaları** vektörleştirdi (`fmul.4s`, 16 eleman bir turda) ama **toplamaları** tek tek, sırayla yaptı (`fadd s0, s0, ...` zinciri; her biri bir öncekini bekliyor). Neden? Kayan noktalı toplama **birleşmeli değil** (Faz 3): `(a + b) + c` ile `a + (b + c)` farklı yuvarlanabilir. C'nin anlamı skaler döngüdeki toplama sırasını sabitliyor (`s += x[0]*y[0]`, sonra `x[1]*y[1]`, ...); dört bağımsız biriktirici kullanmak sırayı değiştirmek demek ve derleyici buna ancak `-ffast-math` (ya da `-fassociative-math`) ile izin veriyor. Nokta çarpım ile maksimumun birlikte hesaplandığı `nokta.ck`'de Clang vektörleştirmeyi tamamen bıraktı:

```text
$ clang -O2 -Rpass-missed=loop-vectorize -c nokta_skaler.c
nk.c:6:5: remark: the cost-model indicates that vectorization is not beneficial [-Rpass-missed=loop-vectorize]
```

DSL'in avantajı burada: **toplamın sırası DSL'in anlamının parçası değil.** `toplam(e)` "elemanların toplamı" demek; hangi sırayla toplanacağını belirtmiyor (Ders 18.5'teki gibi bir anlam kararı, bu kez bilinçli olarak gevşek). Üretici bu serbestliği kullanıp dört bağımsız biriktirici kuruyor; C derleyicisi aynı serbestliği C kodundan çıkaramıyor. Bedeli de ölçümde görünüyor: skaler sonuç `-10.4199`, NEON sonucu `-10.42`. Farklı sıra, farklı yuvarlama; hangisinin "doğru" olduğu sorusu anlamsız, ikisi de gerçek toplamın 4096 terimlik yuvarlanmış birer yaklaşımı. Bir DSL bunu belgelemeli; kullanıcı sıralı toplama istiyorsa (bit bit tekrarlanabilir sonuçlar için) ayrı bir işleç (`sirali_toplam`) sunulabilir.

## 6. DSL'in sınırları ve uzantıları

- **Tek döngü.** Bütün satırlar aynı döngüde hesaplanıyor (döngü birleştirme, Faz 16.17, bedavaya); ama bir satırın bir başka satırın **bütün** sonucuna ihtiyaç duyduğu çekirdekler (önce toplamı hesapla, sonra her elemanı toplama böl) iki döngü gerektirir. Halide bu tür "aşamaları" ve her aşamanın nerede hesaplanacağını (schedule) ayrı ayrı tanımlatıyor: algoritma ile çizelge ayrılığı.
- **Bellek düzeni.** Vektörler bitişik `float` dizileri; matrisler, adımlı erişim ve döşeme (Faz 11.19) yok.
- **Başka hedefler.** Aynı DAG'dan AVX2, SVE ya da bir GPU çekirdeği üretmek yalnızca üretim katmanının değişmesi demek; DSL'in kullanıcısı hiçbir şey değiştirmiyor. Bir DSL'in en büyük getirilerinden biri bu: donanım değişince yalnızca üretici yeniden yazılıyor.

---

## Alıştırmalar

**1** – `cekirdek neon saxpy.ck -acilim=4` çıktısında kaç `vld1q_f32` var? Aynı vektörün aynı turda iki kez yüklendiği bir çekirdek kur; üretici bunu nasıl ele alıyor?

**2** – `enbuyuk` indirgemesi için birden çok biriktirici kullanmak sonucu değiştirir mi? `toplam` ile farkı ne?

**3** – `n = 4097` için NEON çıktısı doğru çalışır mı? Hangi satır hangi elemanları işler? `olc_iskelet.c`'yi değiştirip sına.

**4** – `cekirdek` DSL'ine bir `sirali_toplam` indirgemesi eklesen NEON üreticisi onu nasıl üretmeli? Hızı ne olur?

<details>
<summary>Cevaplar</summary>

**1** – Her açılım için `x` ve `y` birer kez: 8 yükleme. Üretici yüklemeleri DAG düğümü olarak değil, her kullanımda yerinde (`vld1q_f32(x + i + 4*k)`) yazıyor; aynı vektör bir turda iki düğümde kullanılırsa iki yükleme yazılır. Clang bu ortak alt ifadeyi (aynı adresten iki okuma, arada yazma yok) kendisi birleştiriyor; üreticide bir yükleme düğümünü bir kez yazılan bir yerel değişkene çevirmek daha temiz olurdu.

**2** – Değiştirmez: maksimum birleşmeli ve değişmeli, her sırada aynı sonucu verir (NaN'lar hariç; `vmaxnmq_f32` ve `fmaxf` NaN'ı aynı biçimde yok sayıyor). Toplamda sıra yuvarlamayı değiştiriyor; maksimumda yuvarlama yok.

**3** – Evet: ana döngü `i + 4·acilim <= n` koşuluyla ilk 4096 elemanı (acilim=1 için 1024 tur) işler, kalan 1 eleman skaler döngüde. `N`'yi 4097 yapıp skaler sonuçla karşılaştırmak bunu gösterir; vektör çıktısında fark 0, toplamda yuvarlama farkı kalır.

**4** – Sıralı toplam bağımsız biriktiricilere bölünemez; NEON'da çarpmalar vektörleştirilip toplamlar Clang'ın yaptığı gibi şeritlerden tek tek sırayla eklenir (ya da ARM SVE'nin `fadda` gibi sıralı indirgeme komutlarıyla). Hız skaler sürüme yakın olur: darboğaz bağımlı `fadd` zinciri.

</details>

---

## Kaynaklar

- Jonathan Ragan-Kelley ve diğerleri, "Halide: A Language and Compiler for Optimizing Parallelism, Locality, and Recomputation in Image Processing Pipelines", *PLDI* 2013.
- Matt Pharr ve William R. Mark, "ispc: A SPMD Compiler for High-Performance CPU Programming", *InPar* 2012.
- ARM, *Arm Neon Intrinsics Reference* (çevrimiçi).
- David Goldberg, "What Every Computer Scientist Should Know About Floating-Point Arithmetic", *ACM Computing Surveys* 23(1), 1991.
- LLVM belgeleri, "Auto-Vectorization in LLVM" (indirgemeler ve kayan nokta).

**Sıradaki ders:** DSL'de tip sistemi. Alan tipleri ve birim denetimi (kg, m, s); vücut kitle indeksinin birim güvenli bir DSL'i; ölçekli birimler ve otomatik dönüşüm; Mars Climate Orbiter'ın birim hatası.
