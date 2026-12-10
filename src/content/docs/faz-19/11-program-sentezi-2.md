---
title: "19.11 Program sentezi 2"
description: "Karşı örnek güdümlü tümevarımsal sentez (CEGIS): örnekleri kullanıcıdan değil bir SMT doğrulayıcısından almak; Ders 19.10'un numaralandırıcısı ile Z3'ü bir döngüde birleştiren C aracı; tek bir örnekle başlayıp maksimum, mutlak değer, işaret, sıfıra doğru yarıya bölme, 4'ün katına yuvarlama ve Hacker's Delight'ın doz fonksiyonunu 0,3 saniyenin altında 64 bitte ispatlı olarak sentezlemek; taşmasız ortalamada (x + y) >> 1'den (x & y) + ((x ^ y) >> 1)'e beş taşma örneğiyle yakınsama; SyGuS biçimi; delikli bir taslağı iki çözücüyle doldurmak: x / 7'nin sihirli sayısını 8, 12, 16 ve 20 bitte sentezlemek ve doğrulamanın 20 bitte 81 saniyeye çıkması."
---

Ders 19.10'un sentezcisi örnekleri karşılayan en küçük programı buluyordu ama örneklerin **yeterli** olup olmadığını bilemiyordu: `(x - ~y) >> 1` sekiz örneğin sekizinde doğruydu ve 64 bitte yanlıştı. Ders 19.9'un süper optimizasyoncusu ise tam bir belirtimle çalışıyordu ve örnekleri kendisi büyütüyordu: Z3 bir adayı çürütünce karşı örnek test kümesine giriyordu. Bu ders ikisini birleştiriyor: numaralandırıcı **örneklerden** aday üretiyor, doğrulayıcı adayı **belirtime** karşı ispatlıyor ya da çürütüyor ve her çürütme yeni bir örnek oluyor. Bu döngünün adı **karşı örnek güdümlü tümevarımsal sentez** (counterexample-guided inductive synthesis, CEGIS; Solar-Lezama ve diğ., ASPLOS 2006).

---

## 1. Döngü

```text
örnekler = { tek bir girdi }
sonsuza kadar:
    aday = SENTEZLE(örnekler)          ; örneklerde belirtime uyan en küçük program
    yoksa: BAŞARISIZ                    ; gramerde hiçbir program yok
    karşı = DOĞRULA(aday, belirtim)     ; ∃ girdi: aday(girdi) ≠ belirtim(girdi) ?
    karşı yoksa: aday DOĞRU, dur
    örnekler += karşı
```

İki tarafın soruları çok farklı. Sentezleyici "**bu örneklerde** doğru bir program var mı?" diye soruyor: ∃*P*. ∀*x* ∈ örnekler. *P*(*x*) = *f*(*x*). Örnekler sonlu olduğu için bu iç nicelik bir "ve"ye açılıyor; numaralandırıcı ya da bir SMT çözücü bunu cevaplayabilir. Doğrulayıcı "**bu program** her girdide doğru mu?" diye soruyor: ∀*x*. *P*(*x*) = *f*(*x*), yani ∃*x*. *P*(*x*) ≠ *f*(*x*)'in sağlanamazlığı; Ders 19.8'deki her SMT sorgusu. Asıl soru, ∃*P*. ∀*x*. *P*(*x*) = *f*(*x*), iki nicelik değiştirmesi içeriyor ve doğrudan çözmek çok zor; CEGIS onu iki kolay soruya bölüyor.

Neden işe yarıyor? Her karşı örnek, o adayı ve onunla **o girdide** aynı yanlışı yapan bütün adayları kalıcı olarak eliyor. Pratikte birkaç karşı örnek, belirtimin bütün "zor bölgelerini" kapsıyor: taşma sınırları, işaret değişimleri, sıfır. Ders 19.9'daki `es_mi` aramasında altı karşı örnek yetmişti.

## 2. Araç

`cegis`, Ders 19.10'un numaralandırıcısını olduğu gibi kullanıyor (gramer aynı; her turda bankalar sıfırdan kuruluyor). Belirtim bir SMT-LIB ifadesi; örneklerin hedef değerleri de Z3'e **hesaplatılıyor**, böylece belirtimin bir de C hali yazılmıyor ve iki tanım arasında tutarsızlık riski yok:

```c
/* ---- belirtimler: x, y uzerinde 64 bitlik SMT-LIB ifadeleri (isaretli) ---- */
typedef struct { const char *ad, *aciklama, *smt; } Belirtim;
static Belirtim B[] = {
    {"maks", "isaretli max(x, y)", "(ite (bvslt x y) y x)"},
    {"mutlak", "isaretli |x|", "(ite (bvslt x (_ bv0 64)) (bvneg x) x)"},
    {"isaret", "x'in isareti: -1, 0, 1", "(ite (bvslt x (_ bv0 64)) (bvneg (_ bv1 64)) (ite (= x (_ bv0 64)) (_ bv0 64) (_ bv1 64)))"},
    {"ort", "taban((x + y) / 2), tasmadan", "((_ extract 63 0) (bvashr (bvadd ((_ sign_extend 1) x) ((_ sign_extend 1) y)) (_ bv1 65)))"},
    {"yarim", "x / 2, C'deki gibi sifira dogru", "(bvsdiv x (_ bv2 64))"},
    {"yuvarla4", "x'i 4'un katina yukari yuvarla", "(bvand (bvadd x (_ bv3 64)) (bvnot (_ bv3 64)))"},
    {"fark0", "x > y ise x - y, degilse 0 (Hacker's Delight 'doz')", "(ite (bvsgt x y) (bvsub x y) (_ bv0 64))"},
};
static Belirtim *H;
```

Doğrulama, adayın sözdizim ağacını SMT-LIB'e çevirip eşitliğin değilini soruyor; `sat` ise Z3'ün modeli bir karşı örnek:

```c
static void smt_yaz(int p, FILE *o) {
    Prog *q = &P[p];
    switch (q->op) {
    case X: fprintf(o, "x"); return;  case Y: fprintf(o, "y"); return;  case Z: fprintf(o, "z"); return;
    case C0: fprintf(o, "(_ bv0 64)"); return;  case C1: fprintf(o, "(_ bv1 64)"); return;  case C2: fprintf(o, "(_ bv2 64)"); return;
    }
    static const char *f[] = {[TOPLA] = "bvadd", [CIKAR] = "bvsub", [CARP] = "bvmul", [VE] = "bvand", [VEYA] = "bvor", [XOR] = "bvxor"};
    if (q->op <= XOR) { fprintf(o, "(%s ", f[q->op]); smt_yaz(q->a, o); fprintf(o, " "); smt_yaz(q->b, o); fprintf(o, ")"); return; }
    if (q->op == DEGIL) { fprintf(o, "(bvnot "); smt_yaz(q->a, o); fprintf(o, ")"); return; }
    if (q->op == EKSI) { fprintf(o, "(bvneg "); smt_yaz(q->a, o); fprintf(o, ")"); return; }
    if (q->op == SAG1) { fprintf(o, "(bvashr "); smt_yaz(q->a, o); fprintf(o, " (_ bv1 64))"); return; }
    if (q->op == SOL1) { fprintf(o, "(bvshl "); smt_yaz(q->a, o); fprintf(o, " (_ bv1 64))"); return; }
    if (q->op == KUCUK) { fprintf(o, "(ite (bvslt "); smt_yaz(q->a, o); fprintf(o, " "); smt_yaz(q->b, o); fprintf(o, ") (_ bv1 64) (_ bv0 64))"); return; }
    fprintf(o, "(ite (not (= "); smt_yaz(q->a, o); fprintf(o, " (_ bv0 64))) "); smt_yaz(q->b, o); fprintf(o, " "); smt_yaz(q->c, o); fprintf(o, ")");
}

/* adayi dogrula: 1 dogru; 0 yanlis (karsi ornek *kx, *ky) */
static int dogrula(int p, i64 *kx, i64 *ky) {
    FILE *o = fopen("aday.smt2", "w");
    fprintf(o, "(declare-const x (_ BitVec 64))\n(declare-const y (_ BitVec 64))\n(assert (not (= ");
    smt_yaz(p, o);
    fprintf(o, "\n  %s)))\n(check-sat)\n(get-value (x y))\n", H->smt);
    fclose(o);
    FILE *z = popen("z3 -T:60 aday.smt2", "r");
    char s[256]; int sonuc = -1;
    if (fgets(s, sizeof s, z)) sonuc = !strncmp(s, "unsat", 5) ? 1 : !strncmp(s, "sat", 3) ? 0 : -1;
    while (fgets(s, sizeof s, z)) {
        char *q = strstr(s, "#x");
        if (q && strstr(s, "(x ")) *kx = (i64)strtoull(q + 2, 0, 16);
        if (q && strstr(s, "(y ")) *ky = (i64)strtoull(q + 2, 0, 16);
    }
    pclose(z);
    if (sonuc < 0) { fprintf(stderr, "z3 cevap vermedi\n"); exit(1); }
    return sonuc;
}

int main(int argc, char **argv) {
    if (argc < 2 || !strcmp(argv[1], "liste")) { for (unsigned i = 0; i < sizeof B / sizeof *B; i++) printf("  %-9s %s\n", B[i].ad, B[i].aciklama); return 0; }
    for (unsigned i = 0; i < sizeof B / sizeof *B; i++) if (!strcmp(B[i].ad, argv[1])) H = &B[i];
    if (!H) { fprintf(stderr, "bilinmeyen hedef\n"); return 2; }
    ngirdi = strstr(H->smt, " y") || strstr(H->smt, "y)") ? 2 : 1;
    ht = calloc(HT, sizeof *ht);
    printf("%s: %s\n  belirtim: %s\n", H->ad, H->aciklama, H->smt);
    girdi[0][0] = 0; girdi[1][0] = 0; hedef[0] = hedef_deger(0, 0); nornek = 1;   /* tek bir ornekle basla */
    struct timespec t0, t1; clock_gettime(CLOCK_MONOTONIC, &t0);
    for (int tur = 1; tur <= EO; tur++) {
        int p = sentezle();
        if (p < 0) { printf("  aday bulunamadi\n"); return 1; }
        printf("  tur %2d (%2d ornek, %8ld aday): ", tur, nornek, uretilen); yaz(p);
        i64 kx = 0, ky = 0;
        if (dogrula(p, &kx, &ky)) {
            clock_gettime(CLOCK_MONOTONIC, &t1);
            printf("\n  DOGRULANDI: her 64 bitlik girdi icin belirtimi sagliyor (%.2f s)\n", t1.tv_sec - t0.tv_sec + (t1.tv_nsec - t0.tv_nsec) * 1e-9);
            return 0;
        }
        if (ngirdi == 2) printf("\n           karsi ornek x = %lld, y = %lld\n", (long long)kx, (long long)ky);
        else printf("\n           karsi ornek x = %lld\n", (long long)kx);
        girdi[0][nornek] = kx; girdi[1][nornek] = ky; hedef[nornek] = hedef_deger(kx, ky); nornek++;
    }
    printf("  ornek siniri doldu\n");
    return 1;
}
```

Başlangıçta tek bir örnek var: `x = y = 0`.

## 3. Sonuçlar

```text
$ ./cegis ort
ort: taban((x + y) / 2), tasmadan
  belirtim: ((_ extract 63 0) (bvashr (bvadd ((_ sign_extend 1) x) ((_ sign_extend 1) y)) (_ bv1 65)))
  tur  1 ( 1 ornek,        1 aday): x
           karsi ornek x = 9070970929151, y = 3
  tur  2 ( 2 ornek,      717 aday): ((x + y) >> 1)
           karsi ornek x = 9223372036854775807, y = 1
  tur  3 ( 3 ornek,     5970 aday): (x + ((y - x) >> 1))
           karsi ornek x = 4647714815454806023, y = -8160522524791142057
  tur  4 ( 4 ornek,    10522 aday): ((x >> 1) - (-y >> 1))
           karsi ornek x = -9196034158789594234, y = -4719033055177565165
  tur  5 ( 5 ornek,    11045 aday): ((y >> 1) - (-x >> 1))
           karsi ornek x = 4611686018427428377, y = -4611686018425325564
  tur  6 ( 6 ornek,   324847 aday): ((x & y) + ((x ^ y) >> 1))
  DOGRULANDI: her 64 bitlik girdi icin belirtimi sagliyor (0.24 s)
```

Bu izin her satırı Faz 5'ten bir ders. İkinci tur, bir insanın yazacağı ilk programı buldu: `(x + y) >> 1`. Z3 onu en klasik taşma örneğiyle çürüttü: en büyük 64 bitlik sayı artı 1. Üçüncü tur, ikili aramadaki taşma hatasının (Ders 19.8) bilinen "düzeltmesini" buldu: `x + (y − x) / 2`. Ama o da yanlış: `x` ve `y` zıt işaretli ve büyükse `y − x` taşıyor; Z3 tam böyle bir çift verdi. Dördüncü ve beşinci turlar iki sayıyı ayrı ayrı yarıya bölüp birleştiren, simetrik iki varyant denedi; ikisi de ayrı ayrı yuvarlamadan dolayı bir birim hatalı. Altıncı tur, hiçbir ara değeri taşmayan tek formülü buldu: `(x & y) + ((x ^ y) >> 1)`. Ortak bitler tam, farklı bitlerin yarısı. 0,24 saniye, 6 Z3 çağrısı, en sonda 64 bitin tamamı için bir ispat.

Bütün hedefler:

| hedef | belirtim | tur | son turda aday | süre | sentezlenen program |
| --- | --- | --- | --- | --- | --- |
| `maks` | işaretli max(x, y) | 7 | 42 875 | 0,18 s | `((x < y) ? y : x)` |
| `mutlak` | \|x\| | 3 | 39 053 | 0,25 s | `((0 < x) ? x : -x)` |
| `isaret` | −1, 0, 1 | 3 | 17 599 | 0,07 s | `((0 < x) - (x < 0))` |
| `ort` | ⌊(x + y) / 2⌋ | 6 | 324 847 | 0,24 s | `((x & y) + ((x ^ y) >> 1))` |
| `yarim` | x / 2, sıfıra doğru | 5 | 9 191 | 0,17 s | `((x + (x < 0)) >> 1)` |
| `yuvarla4` | 4'ün katına yukarı | 3 | 38 605 | 0,09 s | `-(-x & -(2 << 1))` |
| `fark0` | x > y ise x − y, değilse 0 | 5 | 91 548 | 0,17 s | `((x - y) * (y < x))` |

Hiçbirinde kullanıcı tek bir örnek vermedi. Ders 19.10'da `maks` için altı örneği elle seçip aşırı uyumu adım adım düzeltmiştik; burada Z3 aynı işi yaptı ve aradaki yanlış adayların hepsini (`x ^ -(x & 1)`, `(x & 1) ? y : x`, ...) kendisi çürüttü. `yarim` hedefi C'nin `x / 2`'si: aritmetik kaydırma eksi sonsuza yuvarlıyor, C sıfıra; negatif sayılara 1 eklemek farkı kapatıyor (Ders 16.11'deki derleyici kuralının ta kendisi). `fark0` ise Hacker's Delight'ın "doz" (difference or zero) fonksiyonu; sentezci onu bir çarpma ile buldu (karşılaştırmanın 0/1 sonucuyla çarpmak, dalsız bir seçim).

Ders 19.10'da şüpheyle karşıladığımız `-(-x & -(2 << 1))` artık **ispatlı**: Z3 onu 2⁶⁴ girdinin hepsinde `(x + 3) & ~3` belirtimine eşit buldu.

## 4. SyGuS

CEGIS'i bir araç olarak değil bir **problem tanımı** olarak standartlaştıran biçim **SyGuS** (syntax-guided synthesis; Alur ve diğ., FMCAD 2013): bir gramer, bir belirtim ve bir çözücü. Ortalama problemi SyGuS-IF 2 dilinde:

```lisp
(set-logic BV)
(synth-fun ort ((x (_ BitVec 64)) (y (_ BitVec 64))) (_ BitVec 64)
  ((E (_ BitVec 64)))
  ((E (_ BitVec 64) (x y #x0000000000000000 #x0000000000000001
                     (bvadd E E) (bvsub E E) (bvand E E) (bvor E E) (bvxor E E)
                     (bvnot E) (bvneg E) (bvashr E #x0000000000000001)))))
(declare-var x (_ BitVec 64))
(declare-var y (_ BitVec 64))
(constraint (= (ort x y)
               ((_ extract 63 0) (bvashr (bvadd ((_ sign_extend 1) x) ((_ sign_extend 1) y)) #b1))))
(check-synth)
```

`synth-fun` aranan fonksiyonu ve gramerini, `constraint` belirtimi veriyor; `declare-var` değişkenleri **evrensel** nicelikli. CVC5 ve özel SyGuS çözücüleri bu dosyayı doğrudan okuyor; SyGuS yarışması (2014'ten beri) her yıl bit-vektör (Hacker's Delight'tan alınmış problemler), dizgi (FlashFill) ve tamsayı izlerinde çözücüleri karşılaştırıyor. `cegis` bu dosyanın küçük bir yorumlayıcısı gibi düşünülebilir: gramer koda gömülü, belirtim bir SMT-LIB dizgisi.

## 5. Taslaklar ve iki çözücü

Numaralandırıcı küçük ifadeler için ideal, ama sabitlerde zayıf: gramerde 0, 1, 2 var ve `0x24924925` gibi bir sabiti kurmak yüzlerce düğüm ister. Solar-Lezama'nın Sketch'inde (2008) programcı programın **iskeletini** yazıyor, yalnızca **delikler** (`??`) sentezleniyor ve sentez adımı da bir çözücüye veriliyor: "bu örneklerde taslağı doğru yapan delik değerleri var mı?" sorusu, delikler bilinmeyen olmak üzere bir SMT sorgusu.

Ders 5.14'ün sabite bölme dönüşümü tam bir taslak: `x / d = (x · ??M) >> ??S`. `taslak` aracı iki deliği iki çözücülü bir CEGIS ile dolduruyor:

```c
int main(int argc, char **argv) {
    if (argc != 3) { fprintf(stderr, "kullanim: taslak W d\n"); return 2; }
    W = atoi(argv[1]); int d = atoi(argv[2]); G = 2 * W + 2;
    struct timespec t0, t1; clock_gettime(CLOCK_MONOTONIC, &t0);
    ornek[n++] = (1ull << W) - 1;                        /* tek bir ornekle basla: en buyuk x */
    for (int tur = 1; tur < 64; tur++) {
        FILE *o = fopen("sentez.smt2", "w");             /* (1) ornekleri saglayan bir M, S */
        fprintf(o, "(declare-const M (_ BitVec %d))\n(declare-const S (_ BitVec %d))\n(assert (bvule S (_ bv%d %d)))\n", G, G, G, G);
        fprintf(o, "(assert (bvult M (bvshl (_ bv1 %d) (_ bv%d %d))))\n", G, W + 2, G);   /* M en fazla W+2 bit */
        for (int i = 0; i < n; i++)
            fprintf(o, "(assert (= (bvlshr (bvmul (_ bv%llu %d) M) S) (_ bv%llu %d)))\n", ornek[i], G, ornek[i] / d, G);
        fprintf(o, "(check-sat)\n(get-value (M S))\n"); fclose(o);
        unsigned long long M = 0, S = 0;
        if (z3("sentez.smt2", &M, &S) != 1) { printf("  taslagi dolduran sabit yok\n"); return 1; }
        o = fopen("dogrula.smt2", "w");                   /* (2) her x icin dogru mu? */
        fprintf(o, "(declare-const x (_ BitVec %d))\n", W);
        fprintf(o, "(assert (not (= (bvlshr (bvmul %s (_ bv%llu %d)) (_ bv%llu %d)) (bvudiv %s (_ bv%d %d)))))\n",
                genislet("x"), M, G, S, G, genislet("x"), d, G);
        fprintf(o, "(check-sat)\n(get-value (x))\n"); fclose(o);
        unsigned long long x = 0, bos;
        int r = z3("dogrula.smt2", &x, &bos);
        printf("  tur %2d (%2d ornek): M = 0x%llx, S = %llu", tur, n, M, S);
        if (r == 0) {
            clock_gettime(CLOCK_MONOTONIC, &t1);
            printf("  -> DOGRULANDI (%.2f s)\n", t1.tv_sec - t0.tv_sec + (t1.tv_nsec - t0.tv_nsec) * 1e-9);
            return 0;
        }
        if (r < 0) { printf("  -> dogrulama zaman asimi\n"); return 1; }
        printf("  -> karsi ornek x = %llu\n", x);
        ornek[n++] = x;
    }
    return 1;
}
```

Sentez sorgusunda bilinmeyenler `M` ve `S`; her örnek bir eşitlik kısıtı (`x` sabit, dolayısıyla `x · M` doğrusal). Doğrulama sorgusunda `M` ve `S` sabit, `x` bilinmeyen. Ara aritmetik 2*W* + 2 bit genişliğinde: çarpım taşmasın ve taslak gerçekten **tam** bölmeyi yapsın.

```text
$ ./taslak 8 7
  tur  1 ( 1 ornek): M = 0x251, S = 12  -> karsi ornek x = 125
  tur  2 ( 2 ornek): M = 0x24c, S = 12  -> karsi ornek x = 251
  tur  3 ( 3 ornek): M = 0x49, S = 9  -> karsi ornek x = 112
  tur  4 ( 4 ornek): M = 0x24b, S = 12  -> DOGRULANDI (0.12 s)
$ ./taslak 16 7
  tur  1 ( 1 ornek): M = 0x2492a, S = 20  -> karsi ornek x = 57343
  tur  2 ( 2 ornek): M = 0x12493, S = 19  -> DOGRULANDI (2.48 s)
$ ./taslak 16 3
  tur  1 ( 1 ornek): M = 0x5556, S = 16  -> karsi ornek x = 56063
  tur  2 ( 2 ornek): M = 0x2aaab, S = 19  -> DOGRULANDI (4.81 s)
$ ./taslak 16 10
  tur  1 ( 1 ornek): M = 0x199a0, S = 20  -> karsi ornek x = 32768
  tur  2 ( 2 ornek): M = 0x6665, S = 18  -> karsi ornek x = 45060
  tur  3 ( 3 ornek): M = 0x1999e, S = 20  -> karsi ornek x = 36639
  tur  4 ( 4 ornek): M = 0x33337, S = 21  -> karsi ornek x = 55339
  tur  5 ( 5 ornek): M = 0x33336, S = 21  -> DOGRULANDI (3.34 s)
$ ./taslak 20 7
  tur  1 ( 1 ornek): M = 0x124929, S = 23  -> karsi ornek x = 500737
  tur  2 ( 2 ornek): M = 0x92491, S = 22  -> karsi ornek x = 921600
  tur  3 ( 3 ornek): M = 0x49249, S = 21  -> karsi ornek x = 509957
  tur  4 ( 4 ornek): M = 0x24924a, S = 24  -> DOGRULANDI (80.91 s)
```

Sentezlenen sabitler Ders 5.14'ün tablolarındakilerle aynı ailede: `x / 7` için 16 bitte `0x12493 >> 19` (≈ 2¹⁹ / 7), `x / 3` için `0x2aaab >> 19` (≈ 2¹⁹ / 3; 32 bitteki `0xAAAAAAAB >> 33`'ün küçük kardeşi). Sentezleyici aynı problemin farklı çözümlerini buluyor (`S` = 9, 12, 19, 20, ...); her karşı örnek bir yanlış yuvarlamayı eliyor. İlk turda tek bir örnek (`x = 2^W − 1`) var ve 12 bitte bu yetiyor: sentezlenen ilk sabit doğru çıktı.

Bedel yine doğrulamada: sembolik `x` ile sabit `M`'nin çarpımı. 8 bitte 0,1 saniye, 16 bitte birkaç saniye, 20 bitte 81 saniye; Ders 19.8'deki duvar. 32 ve 64 bit için CEGIS'in doğrulama adımı pratikte çalışmıyor. Ders 19.20 bu yüzden aynı sabitleri **aramadan** ve **SMT'siz**, Granlund–Montgomery teoreminin eşitsizliğinden doğrudan hesaplayacak: aramanın yerini hesap, ispatın yerini bir teorem alacak.

## 6. CEGIS'in yeri

CEGIS bu fazın geri kalanında bir kalıp olarak tekrar tekrar karşımıza çıkacak:

- **Ders 19.19 (otomatik ayarlama):** aday = bir zamanlama, "doğrulayıcı" = gerçek makinede ölçüm, karşı örnek yerine bir süre.
- **Ders 19.21 (Remez):** aday = bir polinom, doğrulayıcı = hatanın en büyük olduğu noktayı bulmak, karşı örnek = o nokta; Remez algoritması bir CEGIS döngüsü.
- **Ders 19.23 (çeviri doğrulaması):** üreticinin her çıktısı bir aday; SMT doğrulayıcısı reddederse karşı örnek bir hata raporu.
- **Ders 20.19 (örneklerden üretici sentezi):** FlashFill'in kullanıcıya "şu satırda emin değilim" diye sorması, kullanıcıyı doğrulayıcı yapan bir CEGIS.

---

## Alıştırmalar

**1** – `cegis`'e `"min"` (işaretli minimum) ve `"kirp"` (`x`'i 0 ile 2 arasına kırp: `x < 0 ? 0 : x > 2 ? 2 : x`) hedeflerini ekle. Kaç tur sürüyor? Kırpmanın en küçük programı ne kadar büyük?

**2** – CEGIS'in her turda bankaları sıfırdan kurması israf. Yeni bir örnek eklendiğinde eski bankalardan ne korunabilir? (İpucu: gözlemsel eşdeğerlik sınıfları yalnızca **bölünebilir**, birleşemez.)

**3** – `taslak`'ta ilk örnek `2^W − 1`. Onun yerine `x = 0` ile başlasaydık ne olurdu?

**4** – Doğrulayıcı bir karşı örnek yerine **her** yanlış girdiyi döndürseydi (ör. bir girdi kümesi), CEGIS daha hızlı mı yakınsardı? Bedeli ne olurdu?

<details>
<summary>Cevaplar</summary>

**1** – `min` 7 turda `((x < y) ? x : y)` (0,18 s), `maks`'ın simetriği. `kirp` için belirtim `(ite (bvslt x (_ bv0 64)) (_ bv0 64) (ite (bvsgt x (_ bv2 64)) (_ bv2 64) x))`. Bir insan iki iç içe koşul yazardı (`(x < 0) ? 0 : ((2 < x) ? 2 : x)`, 11 düğüm); CEGIS 4 turda, 0,10 saniyede çok daha küçük bir program buldu:

```text
  tur  3 ( 3 ornek,      462 aday): ((0 < x) << 1)
           karsi ornek x = 1
  tur  4 ( 4 ornek,    14268 aday): ((0 < x) + (1 < x))
  DOGRULANDI: her 64 bitlik girdi icin belirtimi sagliyor (0.10 s)
```

Sonuç yalnızca 0, 1 ya da 2 olabildiği için "kaç eşiği geçti" sayısı tam istenen değer. 7 düğüm. Kırpma aralığı [0, 2] değil [0, 100] olsaydı bu hile işe yaramazdı ve koşullu biçim gerekirdi; o zaman 100 sabitini kurmak da gramerde pahalı olurdu.

**2** – Yeni bir örnek, eski örneklerde eşit olan iki programı **ayırabilir** ama farklı olanları birleştiremez. Dolayısıyla eski bankadaki her program yeni örnekte değerlendirilip kendi sınıfına ayrılabilir; eski "atılanların" bir kısmı yeni temsilciler olarak geri döner. Artımlı numaralandırma (incremental enumeration) bunu yapıyor; ama atılan programları da saklamak gerektiği için bellek artıyor. `cegis` basitlik için sıfırdan kuruyor; her turun maliyeti zaten çoğu zaman son turunkinden küçük.

**3** – `x = 0` için her `M`, `S` çifti doğru sonuç (0) veriyor; sentezleyici rastgele bir çift döndürür (ör. `M = 0, S = 0`), doğrulayıcı hemen büyük bir karşı örnek bulur. Bir tur kaybedilir, sonuç değişmez. `2^W − 1` başlangıcı bilerek seçildi: en büyük girdi, `M`'nin büyüklüğünü hemen sınırlıyor.

**4** – Bir küme, tek bir örnekten daha çok adayı eler; tur sayısı azalabilir. Ama doğrulayıcının bütün yanlış girdileri bulması, bir model değil bütün modelleri saymak demek (#SAT), genellikle çok daha pahalı. Orta yol, her turda birkaç farklı karşı örnek istemek (bulunan modeli yasaklayıp yeniden sormak). Pratikte tek karşı örnek çoğu zaman en iyisi: CEGIS'in gücü, en **bilgilendirici** girdiyi seçmeyi çözücüye bırakmasından geliyor.

</details>

---

## Kaynaklar

- Armando Solar-Lezama, Liviu Tancau, Rastislav Bodik, Sanjit Seshia ve Vijay Saraswat, "Combinatorial Sketching for Finite Programs", *ASPLOS* 2006.
- Armando Solar-Lezama, *Program Synthesis by Sketching*, doktora tezi, UC Berkeley, 2008.
- Rajeev Alur ve diğerleri, "Syntax-Guided Synthesis", *FMCAD* 2013.
- Susmit Jha, Sumit Gulwani, Sanjit A. Seshia ve Ashish Tiwari, "Oracle-Guided Component-Based Program Synthesis", *ICSE* 2010.
- Sumit Gulwani, Oleksandr Polozov ve Rishabh Singh, *Program Synthesis*, 2017, Bölüm 5–7.
- SyGuS-IF Language Standard, sürüm 2.1, sygus-org.github.io.

**Sıradaki ders:** Polihedral model 1. Döngü yuvalarını tamsayı noktaları kümesi olarak görmek: iterasyon alanı, afin sınırlar, Presburger aritmetiği ve noktaları sayıp gezen bir C aracı.

---

## Ek: cegis'in ve taslak'ın tam kaynağı

<details>
<summary>cegis.c</summary>

```c
/* cegis.c: karsi ornek guduml sentez (Ders 19.11). Ders 19.10'un numaralandiricisi aday uretir,
   Z3 adayi belirtime karsi dogrular; yanlissa Z3'un karsi ornegi ornek kumesine eklenir.
   kullanim: cegis hedef     hedefler: cegis liste */
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

typedef int64_t i64;
enum { X, Y, Z, C0, C1, C2, TOPLA, CIKAR, CARP, VE, VEYA, XOR, DEGIL, EKSI, SAG1, SOL1, KUCUK, ITE, NOP };
static const char *ad[] = {"x", "y", "z", "0", "1", "2", "+", "-", "*", "&", "|", "^", "~", "-", ">> 1", "<< 1", "<", "?"};
static int arite(int op) { return op <= C2 ? 0 : op <= XOR || op == KUCUK ? 2 : op == ITE ? 3 : 1; }
static int degismeli(int op) { return op == TOPLA || op == CARP || op == VE || op == VEYA || op == XOR; }

#define EO 32                                    /* en cok ornek */
static int nornek, ngirdi = 2;
static i64 girdi[3][EO], hedef[EO];

/* ---- program bankasi: her program bir kez, degerleri orneklerde ---- */
#define EP (1 << 24)
typedef struct { int op, a, b, c, boy; } Prog;
static Prog P[EP];
static i64 *degerler;                            /* program p'nin degerleri: degerler[p * nornek ...] */
#define deger(p) (degerler + (size_t)(p) * nornek)
static int np, boy_bas[32];
static int oe = 1;
static long uretilen, atilan;

/* gozlemsel esdegerlik: deger vektorlerinin hash kumesi */
#define HT (1 << 25)
static int *ht;
static unsigned vhash(const i64 *v) { uint64_t h = 1469598103934665603ull; for (int i = 0; i < nornek; i++) h = (h ^ (uint64_t)v[i]) * 1099511628211ull; return (unsigned)(h ^ h >> 29); }
static int gorulmus(const i64 *v) {
    for (unsigned i = vhash(v) & (HT - 1);; i = (i + 1) & (HT - 1)) {
        if (!ht[i]) return 0;
        if (!memcmp(deger(ht[i] - 1), v, nornek * sizeof *v)) return 1;
    }
}
static void kaydet(int p) { for (unsigned i = vhash(deger(p)) & (HT - 1);; i = (i + 1) & (HT - 1)) if (!ht[i]) { ht[i] = p + 1; return; } }

static i64 hesapla(int op, i64 a, i64 b, i64 c) {
    uint64_t ua = (uint64_t)a, ub = (uint64_t)b;
    switch (op) {
    case TOPLA: return (i64)(ua + ub);  case CIKAR: return (i64)(ua - ub);  case CARP: return (i64)(ua * ub);
    case VE: return a & b;  case VEYA: return a | b;  case XOR: return a ^ b;
    case DEGIL: return ~a;  case EKSI: return (i64)(0 - ua);  case SAG1: return a >> 1;  case SOL1: return (i64)(ua << 1);
    case KUCUK: return a < b;  case ITE: return a ? b : c;
    }
    return 0;
}
static int bulunan = -1;
static int ekle(int op, int a, int b, int c, int boy) {     /* 1: hedef bulundu */
    if (np == EP) { fprintf(stderr, "banka doldu\n"); exit(1); }
    i64 *v = deger(np);
    for (int i = 0; i < nornek; i++) {
        switch (op) {
        case X: case Y: case Z: v[i] = girdi[op - X][i]; break;
        case C0: v[i] = 0; break;  case C1: v[i] = 1; break;  case C2: v[i] = 2; break;
        default: v[i] = hesapla(op, deger(a)[i], b >= 0 ? deger(b)[i] : 0, c >= 0 ? deger(c)[i] : 0);
        }
    }
    uretilen++;
    if (oe && gorulmus(v)) { atilan++; return 0; }
    P[np] = (Prog){op, a, b, c, boy};
    if (oe) kaydet(np);
    np++;
    if (!memcmp(v, hedef, nornek * sizeof *v)) { bulunan = np - 1; return 1; }
    return 0;
}
static void yaz(int p) {
    Prog *q = &P[p];
    int n = arite(q->op);
    if (!n) { printf("%s", ad[q->op]); return; }
    if (q->op == ITE) { printf("("); yaz(q->a); printf(" ? "); yaz(q->b); printf(" : "); yaz(q->c); printf(")"); return; }
    if (n == 1) {
        if (q->op == SAG1 || q->op == SOL1) { printf("("); yaz(q->a); printf(" %s)", ad[q->op]); }
        else { printf("%s", ad[q->op]); yaz(q->a); }
        return;
    }
    printf("("); yaz(q->a); printf(" %s ", ad[q->op]); yaz(q->b); printf(")");
}


/* ---- belirtimler: x, y uzerinde 64 bitlik SMT-LIB ifadeleri (isaretli) ---- */
typedef struct { const char *ad, *aciklama, *smt; } Belirtim;
static Belirtim B[] = {
    {"maks", "isaretli max(x, y)", "(ite (bvslt x y) y x)"},
    {"mutlak", "isaretli |x|", "(ite (bvslt x (_ bv0 64)) (bvneg x) x)"},
    {"isaret", "x'in isareti: -1, 0, 1", "(ite (bvslt x (_ bv0 64)) (bvneg (_ bv1 64)) (ite (= x (_ bv0 64)) (_ bv0 64) (_ bv1 64)))"},
    {"ort", "taban((x + y) / 2), tasmadan", "((_ extract 63 0) (bvashr (bvadd ((_ sign_extend 1) x) ((_ sign_extend 1) y)) (_ bv1 65)))"},
    {"yarim", "x / 2, C'deki gibi sifira dogru", "(bvsdiv x (_ bv2 64))"},
    {"yuvarla4", "x'i 4'un katina yukari yuvarla", "(bvand (bvadd x (_ bv3 64)) (bvnot (_ bv3 64)))"},
    {"fark0", "x > y ise x - y, degilse 0 (Hacker's Delight 'doz')", "(ite (bvsgt x y) (bvsub x y) (_ bv0 64))"},
};
static Belirtim *H;

static void smt_yaz(int p, FILE *o) {
    Prog *q = &P[p];
    switch (q->op) {
    case X: fprintf(o, "x"); return;  case Y: fprintf(o, "y"); return;  case Z: fprintf(o, "z"); return;
    case C0: fprintf(o, "(_ bv0 64)"); return;  case C1: fprintf(o, "(_ bv1 64)"); return;  case C2: fprintf(o, "(_ bv2 64)"); return;
    }
    static const char *f[] = {[TOPLA] = "bvadd", [CIKAR] = "bvsub", [CARP] = "bvmul", [VE] = "bvand", [VEYA] = "bvor", [XOR] = "bvxor"};
    if (q->op <= XOR) { fprintf(o, "(%s ", f[q->op]); smt_yaz(q->a, o); fprintf(o, " "); smt_yaz(q->b, o); fprintf(o, ")"); return; }
    if (q->op == DEGIL) { fprintf(o, "(bvnot "); smt_yaz(q->a, o); fprintf(o, ")"); return; }
    if (q->op == EKSI) { fprintf(o, "(bvneg "); smt_yaz(q->a, o); fprintf(o, ")"); return; }
    if (q->op == SAG1) { fprintf(o, "(bvashr "); smt_yaz(q->a, o); fprintf(o, " (_ bv1 64))"); return; }
    if (q->op == SOL1) { fprintf(o, "(bvshl "); smt_yaz(q->a, o); fprintf(o, " (_ bv1 64))"); return; }
    if (q->op == KUCUK) { fprintf(o, "(ite (bvslt "); smt_yaz(q->a, o); fprintf(o, " "); smt_yaz(q->b, o); fprintf(o, ") (_ bv1 64) (_ bv0 64))"); return; }
    fprintf(o, "(ite (not (= "); smt_yaz(q->a, o); fprintf(o, " (_ bv0 64))) "); smt_yaz(q->b, o); fprintf(o, " "); smt_yaz(q->c, o); fprintf(o, ")");
}
/* adayi dogrula: 1 dogru; 0 yanlis (karsi ornek *kx, *ky) */
static int dogrula(int p, i64 *kx, i64 *ky) {
    FILE *o = fopen("aday.smt2", "w");
    fprintf(o, "(declare-const x (_ BitVec 64))\n(declare-const y (_ BitVec 64))\n(assert (not (= ");
    smt_yaz(p, o);
    fprintf(o, "\n  %s)))\n(check-sat)\n(get-value (x y))\n", H->smt);
    fclose(o);
    FILE *z = popen("z3 -T:60 aday.smt2", "r");
    char s[256]; int sonuc = -1;
    if (fgets(s, sizeof s, z)) sonuc = !strncmp(s, "unsat", 5) ? 1 : !strncmp(s, "sat", 3) ? 0 : -1;
    while (fgets(s, sizeof s, z)) {
        char *q = strstr(s, "#x");
        if (q && strstr(s, "(x ")) *kx = (i64)strtoull(q + 2, 0, 16);
        if (q && strstr(s, "(y ")) *ky = (i64)strtoull(q + 2, 0, 16);
    }
    pclose(z);
    if (sonuc < 0) { fprintf(stderr, "z3 cevap vermedi\n"); exit(1); }
    return sonuc;
}
/* hedef degeri: belirtimi Z3 ile somut girdide hesaplat (C'de ayrica yazmamak icin) */
static i64 hedef_deger(i64 x, i64 y) {
    FILE *o = fopen("deger.smt2", "w");
    fprintf(o, "(define-fun x () (_ BitVec 64) #x%016llx)\n(define-fun y () (_ BitVec 64) #x%016llx)\n(simplify %s)\n",
            (unsigned long long)x, (unsigned long long)y, H->smt);
    fclose(o);
    FILE *z = popen("z3 deger.smt2", "r");
    char s[256] = ""; i64 v = 0;
    while (fgets(s, sizeof s, z)) { char *q = strstr(s, "#x"); if (q) v = (i64)strtoull(q + 2, 0, 16); }
    pclose(z);
    return v;
}
static int sentezle(void) {                      /* Ders 19.10'un dongusu, sifirdan */
    np = 0; bulunan = -1; uretilen = atilan = 0;
    free(degerler); degerler = malloc((size_t)EP * nornek * sizeof *degerler);   /* yerlesim ornek sayisina bagli */
    memset(ht, 0, HT * sizeof *ht);
    int bitti = 0;
    for (int boy = 1; boy <= 14 && !bitti; boy++) {
        boy_bas[boy] = np;
        if (boy == 1) {
            for (int op = X; op <= C2 && !bitti; op++) if (op >= C0 || op - X < ngirdi) bitti = ekle(op, -1, -1, -1, 1);
        } else for (int op = TOPLA; op < NOP && !bitti; op++) {
            int n = arite(op);
            if (n == 1) { for (int a = boy_bas[boy - 1]; a < boy_bas[boy] && !bitti; a++) bitti = ekle(op, a, -1, -1, boy); }
            else if (n == 2) {
                for (int sa = 1; sa <= boy - 2 && !bitti; sa++) {
                    int sb = boy - 1 - sa;
                    if (degismeli(op) && sa > sb) break;
                    for (int a = boy_bas[sa]; a < boy_bas[sa + 1] && !bitti; a++)
                        for (int b = sa == sb && degismeli(op) ? a : boy_bas[sb]; b < boy_bas[sb + 1] && !bitti; b++) bitti = ekle(op, a, b, -1, boy);
                }
            } else {
                for (int sa = 1; sa <= boy - 3 && !bitti; sa++)
                    for (int sb = 1; sa + sb <= boy - 2 && !bitti; sb++) {
                        int sc = boy - 1 - sa - sb;
                        for (int a = boy_bas[sa]; a < boy_bas[sa + 1] && !bitti; a++)
                            for (int b = boy_bas[sb]; b < boy_bas[sb + 1] && !bitti; b++)
                                for (int c = boy_bas[sc]; c < boy_bas[sc + 1] && !bitti; c++) bitti = ekle(ITE, a, b, c, boy);
                    }
            }
        }
        boy_bas[boy + 1] = np;
    }
    return bulunan;
}

int main(int argc, char **argv) {
    if (argc < 2 || !strcmp(argv[1], "liste")) { for (unsigned i = 0; i < sizeof B / sizeof *B; i++) printf("  %-9s %s\n", B[i].ad, B[i].aciklama); return 0; }
    for (unsigned i = 0; i < sizeof B / sizeof *B; i++) if (!strcmp(B[i].ad, argv[1])) H = &B[i];
    if (!H) { fprintf(stderr, "bilinmeyen hedef\n"); return 2; }
    ngirdi = strstr(H->smt, " y") || strstr(H->smt, "y)") ? 2 : 1;
    ht = calloc(HT, sizeof *ht);
    printf("%s: %s\n  belirtim: %s\n", H->ad, H->aciklama, H->smt);
    girdi[0][0] = 0; girdi[1][0] = 0; hedef[0] = hedef_deger(0, 0); nornek = 1;   /* tek bir ornekle basla */
    struct timespec t0, t1; clock_gettime(CLOCK_MONOTONIC, &t0);
    for (int tur = 1; tur <= EO; tur++) {
        int p = sentezle();
        if (p < 0) { printf("  aday bulunamadi\n"); return 1; }
        printf("  tur %2d (%2d ornek, %8ld aday): ", tur, nornek, uretilen); yaz(p);
        i64 kx = 0, ky = 0;
        if (dogrula(p, &kx, &ky)) {
            clock_gettime(CLOCK_MONOTONIC, &t1);
            printf("\n  DOGRULANDI: her 64 bitlik girdi icin belirtimi sagliyor (%.2f s)\n", t1.tv_sec - t0.tv_sec + (t1.tv_nsec - t0.tv_nsec) * 1e-9);
            return 0;
        }
        if (ngirdi == 2) printf("\n           karsi ornek x = %lld, y = %lld\n", (long long)kx, (long long)ky);
        else printf("\n           karsi ornek x = %lld\n", (long long)kx);
        girdi[0][nornek] = kx; girdi[1][nornek] = ky; hedef[nornek] = hedef_deger(kx, ky); nornek++;
    }
    printf("  ornek siniri doldu\n");
    return 1;
}
```

</details>

<details>
<summary>taslak.c</summary>

```c
/* taslak.c: deligi olan bir program taslagini iki cozuculu CEGIS ile doldurur (Ders 19.11).
   Taslak: q = (x * ??M) >> ??S, W bitlik isaretsiz x icin x / d olmali.
   Sentez adimi: bilinen orneklerde dogru olan bir (M, S) bul (Z3).  Dogrulama adimi: bu (M, S) her x icin
   dogru mu (Z3)?  Degilse karsi ornegi ekle.   kullanim: taslak W d */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
static int W, G;                                         /* G: ara aritmetigin genisligi */
static unsigned long long ornek[64]; static int n;
static int z3(const char *dosya, unsigned long long *a, unsigned long long *b) {   /* 1 sat; a, b ilk iki deger */
    char k[128]; snprintf(k, sizeof k, "z3 -T:300 %s", dosya);
    FILE *z = popen(k, "r"); char s[512]; int sonuc = -1, i = 0;
    if (fgets(s, sizeof s, z)) sonuc = !strncmp(s, "sat", 3);
    while (fgets(s, sizeof s, z)) { char *q = strstr(s, "#x"); if (!q) q = strstr(s, "#b"); if (q) { unsigned long long v = strtoull(q + 2, 0, q[1] == 'x' ? 16 : 2); if (i == 0) *a = v; else if (i == 1) *b = v; i++; } }
    pclose(z);
    return sonuc;
}
static const char *genislet(const char *v) { static char b[4][128]; static int k; k = (k + 1) & 3; snprintf(b[k], 128, "((_ zero_extend %d) %s)", G - W, v); return b[k]; }
int main(int argc, char **argv) {
    if (argc != 3) { fprintf(stderr, "kullanim: taslak W d\n"); return 2; }
    W = atoi(argv[1]); int d = atoi(argv[2]); G = 2 * W + 2;
    struct timespec t0, t1; clock_gettime(CLOCK_MONOTONIC, &t0);
    ornek[n++] = (1ull << W) - 1;                        /* tek bir ornekle basla: en buyuk x */
    for (int tur = 1; tur < 64; tur++) {
        FILE *o = fopen("sentez.smt2", "w");             /* (1) ornekleri saglayan bir M, S */
        fprintf(o, "(declare-const M (_ BitVec %d))\n(declare-const S (_ BitVec %d))\n(assert (bvule S (_ bv%d %d)))\n", G, G, G, G);
        fprintf(o, "(assert (bvult M (bvshl (_ bv1 %d) (_ bv%d %d))))\n", G, W + 2, G);   /* M en fazla W+2 bit */
        for (int i = 0; i < n; i++)
            fprintf(o, "(assert (= (bvlshr (bvmul (_ bv%llu %d) M) S) (_ bv%llu %d)))\n", ornek[i], G, ornek[i] / d, G);
        fprintf(o, "(check-sat)\n(get-value (M S))\n"); fclose(o);
        unsigned long long M = 0, S = 0;
        if (z3("sentez.smt2", &M, &S) != 1) { printf("  taslagi dolduran sabit yok\n"); return 1; }
        o = fopen("dogrula.smt2", "w");                   /* (2) her x icin dogru mu? */
        fprintf(o, "(declare-const x (_ BitVec %d))\n", W);
        fprintf(o, "(assert (not (= (bvlshr (bvmul %s (_ bv%llu %d)) (_ bv%llu %d)) (bvudiv %s (_ bv%d %d)))))\n",
                genislet("x"), M, G, S, G, genislet("x"), d, G);
        fprintf(o, "(check-sat)\n(get-value (x))\n"); fclose(o);
        unsigned long long x = 0, bos;
        int r = z3("dogrula.smt2", &x, &bos);
        printf("  tur %2d (%2d ornek): M = 0x%llx, S = %llu", tur, n, M, S);
        if (r == 0) {
            clock_gettime(CLOCK_MONOTONIC, &t1);
            printf("  -> DOGRULANDI (%.2f s)\n", t1.tv_sec - t0.tv_sec + (t1.tv_nsec - t0.tv_nsec) * 1e-9);
            return 0;
        }
        if (r < 0) { printf("  -> dogrulama zaman asimi\n"); return 1; }
        printf("  -> karsi ornek x = %llu\n", x);
        ornek[n++] = x;
    }
    return 1;
}
```

</details>

