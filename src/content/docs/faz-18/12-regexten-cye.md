---
title: "18.12 Vaka 2: regex'ten C'ye"
description: "Bir düzenli ifadeyi doğrudan bir C fonksiyonuna derlemek: Faz 14'teki zincir (Thompson NFA, alt küme yapısı, Moore küçültmesi) bir üreticinin içinde; re2c tarzı doğrudan kodlanmış goto/switch çıktısı ve karakter sınıflarıyla sıkıştırılmış tablo çıktısı; NFA'dan DFA'ya üstel durum patlaması; dört ifadede 200 000 rastgele girdiyle POSIX regexec'e karşı fark testi; regexec'ten 10–45 kat hızlı eşleştiriciler ve iki çıktının dallanma davranışındaki fark."
---

Faz 14'te düzenli ifadelerin kuramını kurduk: bir ifade bir NFA'ya (Thompson yapısı, Ders 14.4), NFA bir DFA'ya (alt küme yapısı, Ders 14.3), DFA en küçük DFA'ya (Moore ya da Hopcroft, Ders 14.5) dönüşüyor. O derslerde bu zincirin sonunda bir **eşleştirici** vardı: DFA'yı bir tabloda tutan ve girdiyi onun üzerinde yürüten bir C programı. Bu ders zinciri bir adım uzatıyor: DFA'yı veri olarak tutmak yerine ondan **C kodu** üretiyoruz. re2c (1994'ten beri; PHP'nin ve Ninja'nın sözcük çözümleyicileri onunla yazıldı) ve Ragel aynı şeyi yapıyor.

`regcomp`/`regexec` gibi bir kütüphane ifadeyi **çalışma anında** derleyip yorumluyor; burada ifade **derleme zamanında** biliniyor ve Ders 18.6'daki gibi yorumlayıcının işi üretim zamanına taşınıyor.

---

## 1. Zincir

`otomat` aracı Faz 14'teki üç adımı tek bir programda topluyor. Thompson yapısı, her işlem için küçük bir NFA parçası:

```c
/* ---- duzenli ifade ayristirici: birlesim < ardisiklik < tekli (* + ?) < atom ---- */
static const char *r;
static void kume_ekle(unsigned char *k, int c) { k[c >> 3] |= 1 << (c & 7); }
static int kacis(int c) { return c == 'n' ? '\n' : c == 't' ? '\t' : c == 'r' ? '\r' : c == '0' ? 0 : c; }
static Parca birlesim(void);
static Parca karakter_parcasi(const unsigned char *k) {
    Parca p = {yeni_nd(), yeni_nd()};
    memcpy(nfa[p.bas].kume, k, 32); nfa[p.bas].kume_var = 1; nfa[p.bas].hedef = p.son;
    return p;
}
static Parca atom(void) {
    unsigned char k[32] = {0};
    if (*r == '(') { r++; Parca p = birlesim(); if (*r == ')') r++; else { fprintf(stderr, "')' eksik\n"); exit(1); } return p; }
    if (*r == '.') { r++; for (int c = 0; c < 256; c++) if (c != '\n') kume_ekle(k, c); return karakter_parcasi(k); }
    if (*r == '[') {
        r++;
        int degil = *r == '^'; if (degil) r++;
        unsigned char s[32] = {0};
        int ilk = 1;
        while (*r && (*r != ']' || ilk)) {
            int a = (unsigned char)*r++;
            if (a == '\\') a = kacis((unsigned char)*r++);
            int b = a;
            if (*r == '-' && r[1] && r[1] != ']') { r++; b = (unsigned char)*r++; if (b == '\\') b = kacis((unsigned char)*r++); }
            for (int c = a; c <= b; c++) kume_ekle(s, c);
            ilk = 0;
        }
        if (*r == ']') r++;
        for (int i = 0; i < 32; i++) k[i] = degil ? (unsigned char)~s[i] : s[i];
        return karakter_parcasi(k);
    }
    int c = (unsigned char)*r++;
    if (c == '\\') {
        int d = (unsigned char)*r++;
        if (d == 'd') { for (c = '0'; c <= '9'; c++) kume_ekle(k, c); return karakter_parcasi(k); }
        if (d == 's') { kume_ekle(k, ' '); kume_ekle(k, '\t'); kume_ekle(k, '\n'); kume_ekle(k, '\r'); return karakter_parcasi(k); }
        if (d == 'w') { for (c = 0; c < 256; c++) if (isalnum(c) || c == '_') kume_ekle(k, c); return karakter_parcasi(k); }
        c = kacis(d);
    }
    kume_ekle(k, c);
    return karakter_parcasi(k);
}
static Parca tekli(void) {
    Parca p = atom();
    while (*r == '*' || *r == '+' || *r == '?') {
        char op = *r++;
        Parca y = {yeni_nd(), yeni_nd()};
        nfa[y.bas].e1 = p.bas;
        if (op != '+') nfa[y.bas].e2 = y.son;          /* * ve ?: hic gecmeden atla */
        nfa[p.son].e1 = y.son;
        if (op != '?') nfa[p.son].e2 = p.bas;          /* * ve +: tekrar */
        p = y;
    }
    return p;
}
static Parca ardisik(void) {
    if (!*r || *r == '|' || *r == ')') { Parca p = {yeni_nd(), 0}; p.son = p.bas; return p; }   /* bos */
    Parca p = tekli();
    while (*r && *r != '|' && *r != ')') { Parca q = tekli(); nfa[p.son].e1 = q.bas; p.son = q.son; }
    return p;
}
static Parca birlesim(void) {
    Parca p = ardisik();
    while (*r == '|') {
        r++;
        Parca q = ardisik(), y = {yeni_nd(), yeni_nd()};
        nfa[y.bas].e1 = p.bas; nfa[y.bas].e2 = q.bas;
        nfa[p.son].e1 = y.son; nfa[q.son].e1 = y.son;
        p = y;
    }
    return p;
}
```

Her parçanın tek bir giriş ve tek bir çıkış durumu var (`Parca`); birleşim, ardışıklık ve yıldız parçaları epsilon kenarlarıyla bağlıyor. Karakter kenarları tek bir karakter yerine 256 bitlik bir **karakter kümesi** taşıyor (`[a-z]` ya da `.` için 26 ya da 255 ayrı kenar yerine tek kenar).

Alt küme yapısı, her DFA durumunu bir NFA durum kümesinin epsilon kapanışı olarak kuruyor; 256 karakterin her biri için hedef kümeyi hesaplıyor:

```c
/* ---- alt kume yapisi: her DFA durumu bir NFA durum kumesinin epsilon kapanisi ---- */
#define EN_COK_DFA 4000
typedef struct { int *k; int n; int kabul; int gecis[256]; } DDurum;
static DDurum dfa[EN_COK_DFA];
static int dn;
static int yigin[EN_COK_NFA], isaret[EN_COK_NFA], damga;
static int kapanis(int *k, int n) {                     /* k'yi yerinde genislet, sirala; yeni boyut */
    damga++;
    int sp = 0;
    for (int i = 0; i < n; i++) { isaret[k[i]] = damga; yigin[sp++] = k[i]; }
    while (sp) {
        int s = yigin[--sp];
        int e[2] = {nfa[s].e1, nfa[s].e2};
        for (int j = 0; j < 2; j++)
            if (e[j] >= 0 && isaret[e[j]] != damga) { isaret[e[j]] = damga; k[n++] = e[j]; yigin[sp++] = e[j]; }
    }
    for (int i = 1; i < n; i++) { int x = k[i], j = i; while (j > 0 && k[j - 1] > x) { k[j] = k[j - 1]; j--; } k[j] = x; }
    return n;
}
static int dfa_bul_ya_da_ekle(int *k, int n) {
    for (int i = 0; i < dn; i++) if (dfa[i].n == n && !memcmp(dfa[i].k, k, n * sizeof *k)) return i;
    if (dn == EN_COK_DFA) { fprintf(stderr, "DFA cok buyuk\n"); exit(1); }
    DDurum *d = &dfa[dn];
    d->k = malloc(n * sizeof *k); memcpy(d->k, k, n * sizeof *k); d->n = n;
    d->kabul = 0;
    for (int i = 0; i < n; i++)                          /* birden cok kural kabul ediyorsa ONCE yazilan kazanir */
        if (nfa[k[i]].kabul && (!d->kabul || nfa[k[i]].kabul < d->kabul)) d->kabul = nfa[k[i]].kabul;
    return dn++;
}
static void alt_kume(int bas) {
    static int k[EN_COK_NFA];
    k[0] = bas;
    int n = kapanis(k, 1);
    dn = 0;
    dfa_bul_ya_da_ekle(k, n);
    for (int i = 0; i < dn; i++) {
        for (int c = 0; c < 256; c++) {
            n = 0;
            for (int j = 0; j < dfa[i].n; j++) {
                NDurum *s = &nfa[dfa[i].k[j]];
                if (s->kume_var && (s->kume[c >> 3] >> (c & 7) & 1)) k[n++] = s->hedef;
            }
            if (!n) { dfa[i].gecis[c] = -1; continue; }
            n = kapanis(k, n);
            dfa[i].gecis[c] = dfa_bul_ya_da_ekle(k, n);
        }
    }
}
```

Moore küçültmesi, durumları önce kabul etiketlerine göre ayırıp, geçişleri aynı sınıflara giden durumlar kalana kadar bölüyor (Ders 14.5):

```c
/* ---- Moore kucultmesi: kabul etiketine gore baslayip imzalar degismeyene kadar bol ---- */
static int sinif[EN_COK_DFA];
static int kucult(void) {
    int ns = 0;
    for (int i = 0; i < dn; i++) {                       /* ilk bolunme: kabul etiketi */
        int j = 0;
        for (; j < i; j++) if (dfa[j].kabul == dfa[i].kabul) break;
        sinif[i] = j < i ? sinif[j] : ns++;
    }
    for (;;) {
        static int yeni[EN_COK_DFA];
        int yn = 0;
        for (int i = 0; i < dn; i++) {
            int j = 0;
            for (; j < i; j++) {
                if (sinif[j] != sinif[i]) continue;
                int c = 0;
                for (; c < 256; c++) {
                    int a = dfa[i].gecis[c], b = dfa[j].gecis[c];
                    if ((a < 0) != (b < 0) || (a >= 0 && sinif[a] != sinif[b])) break;
                }
                if (c == 256) break;
            }
            yeni[i] = j < i ? yeni[j] : yn++;
        }
        int degisti = yn != ns;
        memcpy(sinif, yeni, dn * sizeof *sinif);
        ns = yn;
        if (!degisti) return ns;
    }
}
```

Klasik örnek (Dragon Book'un 3. bölümü):

```text
$ otomat bilgi '(a|b)*abb'
/(a|b)*abb/: NFA 14 durum, DFA 5 durum, en kucuk DFA 4 durum
```

5 durumlu DFA ve 4 durumlu en küçük DFA kitaptakilerle aynı (A–E durumları ve küçültülmüş hali). NFA kitaptakinden (11 durum) büyük, çünkü buradaki Thompson yapısı her işlem için ayrı giriş ve çıkış durumları ekliyor; alt küme yapısı bu farkı ortadan kaldırıyor.

## 2. Doğrudan kodlanmış çıktı

İlk üretim biçimi re2c'nin yaptığı gibi: her DFA durumu bir **etiket**, her geçiş bir `goto`, her durumun geçişleri bir `switch`:

```c
/* ---- C uretimi 1: dogrudan kodlanmis (her durum bir etiket, gecisler switch) ---- */
static void karakter_yaz(FILE *o, int c) {
    if (c == '\'' || c == '\\') fprintf(o, "'\\%c'", c);
    else if (isprint(c)) fprintf(o, "'%c'", c);
    else fprintf(o, "%d", c);
}
static void dogrudan_uret(FILE *o, const char *ad, const char *ifade) {
    fprintf(o, "/* %s: /%s/ icin otomat ile uretildi (%d durumlu en kucuk DFA) */\n", ad, ifade, kn);
    fprintf(o, "int %s(const char *s) {\n    const unsigned char *p = (const unsigned char *)s;\n", ad);
    fprintf(o, "    goto d%d;\n", sinif[0]);
    for (int i = 0; i < kn; i++) {
        fprintf(o, "d%d:\n    switch (*p++) {\n", i);
        for (int c = 0; c < 256; c++) {                  /* ayni hedefe giden ardisik karakterleri araliklarla */
            int h = kgecis[i][c];
            if (h < 0 || c == 0) continue;
            int son = c;
            while (son + 1 < 256 && kgecis[i][son + 1] == h) son++;
            fprintf(o, "    case ");
            karakter_yaz(o, c);
            if (son > c) { fprintf(o, " ... "); karakter_yaz(o, son); }
            fprintf(o, ": goto d%d;\n", h);
            c = son;
        }
        fprintf(o, "    case 0: return %d;\n    default: return 0;\n    }\n", kkabul[i] ? 1 : 0);
    }
    fprintf(o, "}\n");
}
```

```text
$ otomat regex '(a|b)*abb' abb_mi
/* abb_mi: /(a|b)*abb/ icin otomat ile uretildi (4 durumlu en kucuk DFA) */
int abb_mi(const char *s) {
    const unsigned char *p = (const unsigned char *)s;
    goto d0;
d0:
    switch (*p++) {
    case 'a': goto d1;
    case 'b': goto d0;
    case 0: return 0;
    default: return 0;
    }
d1:
    switch (*p++) {
    case 'a': goto d1;
    case 'b': goto d2;
    case 0: return 0;
    default: return 0;
    }
d2:
    switch (*p++) {
    case 'a': goto d1;
    case 'b': goto d3;
    case 0: return 0;
    default: return 0;
    }
d3:
    switch (*p++) {
    case 'a': goto d1;
    case 'b': goto d0;
    case 0: return 1;
    default: return 0;
    }
}
```

Girdi bitince (`case 0`) durumun kabul edip etmediği döndürülüyor; hiçbir geçişi olmayan bir karakterde (`default`) eşleşme hemen başarısız. Program sayacı, DFA'nın durumunu **kendisi** tutuyor: ayrı bir `durum` değişkeni yok. Ardışık karakterler aynı hedefe gidiyorsa tek bir `case 'a' ... 'z':` aralığına toplanıyor (bir GNU C uzantısı; Clang ve GCC destekliyor).

## 3. Tablo çıktısı

İkinci biçim, Faz 14'teki tablo eşleştiricisinin üretilmiş hali. 256 sütunlu bir tablo çoğu ifade için savurgan: `(a|b)*abb` yalnızca üç karakter grubunu ayırt ediyor (`a`, `b` ve diğerleri). **Karakter sınıfları**, bütün durumlarda aynı davranan karakterleri bir sınıfta toplayarak tabloyu küçültüyor:

```c
/* ---- C uretimi 2: tablo (karakter siniflariyla sikistirilmis) ---- */
static int ksinif[256], nks;
static void karakter_siniflari(void) {                  /* butun durumlarda ayni davranan karakterler bir sinif */
    nks = 0;
    for (int c = 0; c < 256; c++) {
        int d = 0;
        for (; d < c; d++) {
            int s = 0;
            for (; s < kn; s++) if (kgecis[s][c] != kgecis[s][d]) break;
            if (s == kn) break;
        }
        ksinif[c] = d < c ? ksinif[d] : nks++;
    }
}
static void tablo_uret(FILE *o, const char *ad, const char *ifade) {
    karakter_siniflari();
    fprintf(o, "/* %s: /%s/ icin otomat ile uretildi: %d durum x %d karakter sinifi */\n", ad, ifade, kn, nks);
    fprintf(o, "static const unsigned char %s_sinif[256] = {", ad);
    for (int c = 0; c < 256; c++) fprintf(o, "%s%d", !c ? "\n    " : c % 32 ? "," : ",\n    ", ksinif[c]);
    fprintf(o, "\n};\nstatic const %s %s_gecis[%d][%d] = {\n", kn < 127 ? "signed char" : "short", ad, kn, nks);
    for (int s = 0; s < kn; s++) {
        fprintf(o, "    {");
        for (int k = 0; k < nks; k++) {
            int c = 0; while (ksinif[c] != k) c++;
            fprintf(o, "%s%d", k ? "," : "", kgecis[s][c]);
        }
        fprintf(o, "},\n");
    }
    fprintf(o, "};\nstatic const unsigned char %s_kabul[%d] = {", ad, kn);
    for (int s = 0; s < kn; s++) fprintf(o, "%s%d", s ? "," : "", kkabul[s] ? 1 : 0);
    fprintf(o, "};\nint %s(const char *s) {\n    int d = %d;\n", ad, sinif[0]);
    fprintf(o, "    for (const unsigned char *p = (const unsigned char *)s; *p; p++)\n");
    fprintf(o, "        if ((d = %s_gecis[d][%s_sinif[*p]]) < 0) return 0;\n", ad, ad);
    fprintf(o, "    return %s_kabul[d];\n}\n", ad);
}
```

```text
$ otomat regex '(a|b)*abb' abb_mi -tablo
/* abb_mi: /(a|b)*abb/ icin otomat ile uretildi: 4 durum x 3 karakter sinifi */
static const unsigned char abb_mi_sinif[256] = {
    0,1,2,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,
};
static const signed char abb_mi_gecis[4][3] = {
    {-1,1,0},
    {-1,1,2},
    {-1,1,3},
    {-1,1,0},
};
static const unsigned char abb_mi_kabul[4] = {0,0,0,1};
int abb_mi(const char *s) {
    int d = 0;
    for (const unsigned char *p = (const unsigned char *)s; *p; p++)
        if ((d = abb_mi_gecis[d][abb_mi_sinif[*p]]) < 0) return 0;
    return abb_mi_kabul[d];
}
```

(Yalnızca sıfırlardan oluşan sınıf satırları gösterilmedi.) 4 durum × 3 sınıf; `-1` "geçiş yok". Eşleştirici iki dizi erişimiyle bir adım atıyor: karakterin sınıfı, sonra o sınıftaki hedef. flex'in ürettiği tablolar da aynı fikirle (ve daha ileri sıkıştırmalarla) kuruluyor.

## 4. Durum patlaması

Alt küme yapısı en kötü durumda üstel: *n* durumlu bir NFA'nın 2ⁿ durumlu bir DFA'sı olabilir. Bunu gerçekleştiren klasik aile, "sondan *k* + 1'inci karakter `a`" dili:

```text
$ ./patlama.sh
```

| k | NFA | DFA | en kucuk DFA |
| --- | --- | --- | --- |
| 1 | 16 | 5 | 4 |
| 2 | 22 | 9 | 8 |
| 3 | 28 | 17 | 16 |
| 4 | 34 | 33 | 32 |
| 6 | 46 | 129 | 128 |
| 8 | 58 | 513 | 512 |
| 10 | 70 | 2049 | 2048 |

NFA doğrusal büyüyor (her `(a|b)` 6 durum ekliyor), DFA ise her adımda ikiye katlanıyor: en küçük DFA bile 2^(k+1) durumlu, çünkü son *k* + 1 karakteri **hatırlamak** zorunda (Myhill–Nerode, Ders 14.5). Küçültme bunu düzeltemiyor; bu dilin daha küçük bir DFA'sı yok. *k* = 10'da 2048 durum: doğrudan kodlanmış çıktıda 2048 etiket ve `switch`, tablo çıktısında 2048 × 3'lük bir tablo.

Pratikte bu yüzden iki tür regex motoru var. DFA tabanlı olanlar (re2c, RE2, Rust'ın `regex`'i, `grep`) her girdide doğrusal zamanda çalışıyor ama bazı ifadelerde çok bellek kullanıyor; RE2 DFA'yı tembel kuruyor (yalnızca girdinin ziyaret ettiği durumları). Geri izlemeli motorlar (Perl, PCRE, Python'un `re`'si) bellek kullanmıyor ama bazı ifadelerde **üstel zamanda** çalışabiliyor (Ders 14.4'teki "felaket geri izleme"). Kod üretimi DFA tarafında: derleme zamanında bilinen ve makul büyüklükte DFA'sı olan ifadeler için ideal.

## 5. Doğruluk ve hız

Bir üreticinin doğruluğunu sınamanın en güçlü yolu, bilinen doğru bir uygulamayla **fark testi** (Ders 18.19): aynı girdileri iki uygulamaya verip sonuçları karşılaştırmak. Burada referans, sistemin POSIX `regexec`'i (`^(ifade)$` ile tam eşleşme):

```c
/* fark.c: uretilen eslestiricileri POSIX regexec ile karsilastirir ve olcer (Ders 18.12).
   uretilen.c icinde uret_d (dogrudan) ve uret_t (tablo) tanimli olmali. IFADE ve ALFABE derlemede verilir. */
#include <regex.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include "uretilen.c"

static unsigned long long tohum = 12345;
static unsigned rastgele(unsigned n) { tohum ^= tohum << 13; tohum ^= tohum >> 7; tohum ^= tohum << 17; return (unsigned)(tohum % n); }
static double simdi(void) { struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec + t.tv_nsec * 1e-9; }

int main(void) {
    regex_t re;
    if (regcomp(&re, "^(" IFADE ")$", REG_EXTENDED | REG_NOSUB)) { printf("regcomp hatasi\n"); return 1; }
    enum { N = 200000 };
    static char girdi[N][16];
    const char *alfabe = ALFABE;
    int na = (int)strlen(alfabe), eslesen = 0, fark = 0;
    for (int i = 0; i < N; i++) {
        int n = rastgele(13);
        for (int k = 0; k < n; k++) girdi[i][k] = alfabe[rastgele(na)];
        girdi[i][n] = 0;
    }
    for (int i = 0; i < N; i++) {
        int a = regexec(&re, girdi[i], 0, NULL, 0) == 0, b = uret_d(girdi[i]), c = uret_t(girdi[i]);
        eslesen += a;
        if (a != b || a != c) { if (fark++ < 3) printf("  fark: \"%s\" regexec %d, dogrudan %d, tablo %d\n", girdi[i], a, b, c); }
    }
    printf("%d rastgele girdi, %d eslesen, %d fark\n", N, eslesen, fark);
    volatile int top = 0;
    double t0 = simdi();
    for (int i = 0; i < N; i++) top += regexec(&re, girdi[i], 0, NULL, 0) == 0;
    double t1 = simdi();
    for (int tekrar = 0; tekrar < 10; tekrar++) for (int i = 0; i < N; i++) top += uret_d(girdi[i]);
    double t2 = simdi();
    for (int tekrar = 0; tekrar < 10; tekrar++) for (int i = 0; i < N; i++) top += uret_t(girdi[i]);
    double t3 = simdi();
    printf("girdi basina: regexec %.0f ns, dogrudan %.1f ns, tablo %.1f ns\n",
           (t1 - t0) / N * 1e9, (t2 - t1) / N / 10 * 1e9, (t3 - t2) / N / 10 * 1e9);
    return 0;
}
```

```text
$ ./fark.sh '(a|b)*abb' 'ab'
200000 rastgele girdi, 19283 eslesen, 0 fark
girdi basina: regexec 240 ns, dogrudan 23.9 ns, tablo 7.6 ns
$ ./fark.sh '-?[0-9]+(\.[0-9]+)?' '0123456789.-'
200000 rastgele girdi, 93706 eslesen, 0 fark
girdi basina: regexec 263 ns, dogrudan 12.0 ns, tablo 10.1 ns
$ ./fark.sh '[a-z]+@[a-z]+\.(com|org|net)' 'abcmonrgte@.'
200000 rastgele girdi, 2 eslesen, 0 fark
girdi basina: regexec 241 ns, dogrudan 9.6 ns, tablo 10.8 ns
$ ./fark.sh '(a|b)*a(a|b)(a|b)(a|b)(a|b)' 'ab'
200000 rastgele girdi, 61233 eslesen, 0 fark
girdi basina: regexec 335 ns, dogrudan 23.5 ns, tablo 7.7 ns
```

Dört ifadede 800 000 girdi, sıfır fark. Girdiler ifadenin alfabesinden rastgele seçildiği için eşleşen ve eşleşmeyen girdiler karışık; e-posta ifadesinde eşleşen yalnızca 2 tane çıktı, çünkü rastgele bir dizginin `[a-z]+@[a-z]+\.(com|org|net)` biçiminde olma olasılığı düşük. Bu, rastgele testin bilinen bir zayıflığı: kabul edilen dizgiler nadirse, kabul yolunu az sınıyor. Ders 18.19'da girdileri modelin kendisinden (burada DFA'dan) türeterek bu sorunu çözeceğiz.

Hız: üretilen eşleştiriciler `regexec`'ten 10–45 kat hızlı. `regexec` her çağrıda ifadenin derlenmiş halini (bir NFA ya da geri izleme programı) yorumluyor; üretilen kod ise DFA'nın kendisi.

İki çıktının arasındaki fark öğretici. `(a|b)*abb` ve `(a|b)*a(a|b){4}` için tablo, doğrudan kodlanmış sürümden yaklaşık 3 kat hızlı; sayı ve e-posta ifadelerinde ise ikisi birbirine yakın. Neden? Doğrudan kodlanmış sürümde her karakter bir `switch` ve bir `goto`: hedef durum, girdinin karakterine bağlı bir **dallanma**. Rastgele `a`/`b` dizileri bu dallanmayı tahmin edilemez kılıyor (her karakterde yaklaşık %50 yanlış tahmin; Faz 11). Tablo sürümünde ise bir sonraki durum bir **veri bağımlılığı** (`d = gecis[d][sinif[c]]`); dallanma yok, yalnızca iki bellek okuması. Sayı ifadesinde girdinin çoğu rakam ve geçişler çoğunlukla aynı durumda kalıyor; dallanmalar iyi tahmin ediliyor ve iki sürüm yakın. Hangi çıktının daha iyi olduğu **girdinin istatistiğine** bağlı; re2c bu yüzden birden çok çıktı biçimi sunuyor.

---

## Alıştırmalar

**1** – `[a-z]+@[a-z]+\.(com|org|net)` için en küçük DFA kaç durumlu? `otomat bilgi` ile bul ve durumların ne anlama geldiğini açıkla.

**2** – Üretilen eşleştiriciler tam eşleşme yapıyor. Bir metnin **içinde** ifadeyi aramak (`grep` gibi) için ne değişmeli? (İpucu: `.*` ile başlatmak.)

**3** – Karakter sınıfı sayısı en fazla kaç olabilir? `.` ve `[^a]` içeren bir ifadede kaç sınıf çıkar?

**4** – Fark testinde e-posta ifadesi için eşleşen girdi sayısını artırmanın bir yolu: rastgele dizgiler yerine DFA'da rastgele bir **yürüyüş** yapıp kabul durumunda durmak. Bu, `otomat`'a nasıl eklenir?

<details>
<summary>Cevaplar</summary>

**1** – `otomat bilgi` 12 durumlu en küçük DFA veriyor: başlangıç, `@`'den önce en az bir harf görülmüş, `@` görülmüş, `@`'den sonra en az bir harf, `.` görülmüş, `com`, `org` ve `net`'in önekleri (`c`, `co`, `o`, `or`, `n`, `ne`) ve kabul durumu. `.`'dan sonra yalnızca bu üç kelime gelebildiği için her öneki ayrı bir durumla hatırlamak gerekiyor; üç kelimenin ortak öneki olmadığı için hiçbiri paylaşılmıyor.

**2** – İfadenin başına `.*` eklemek (ya da DFA'nın başlangıç durumuna her karakterde kendine dönen geçişler eklemek) ve kabul durumuna ilk ulaşıldığında `1` döndürmek (girdinin sonunu beklemeden). `grep`'in DFA tabanlı çekirdeği tam bunu yapıyor.

**3** – En fazla 256 (her karakter ayrı davranıyorsa). `.` yeni satır dışındaki her karakteri aynı yere götürdüğü için, `.` ve `[^a]` içeren bir ifadede `a`, `\n`, `\0` ve "diğerleri" gibi birkaç sınıf çıkar; tam sayı ifadenin geri kalanına bağlı.

**4** – Küçük DFA'da başlangıçtan rastgele bir geçiş seçerek yürü, her adımda karakteri kaydet; kabul durumundaysan belirli bir olasılıkla dur. Sonuç her zaman kabul edilen bir dizgi olur; reddedilen dizgiler için rastgele bir karakteri değiştirmek ya da geçişi olmayan bir karakter eklemek yeterli. `fark.c`'ye bu iki üreteç eklenince her iki yol da dengeli sınanır.

</details>

---

## Kaynaklar

- Peter Bumbulis ve Donald D. Cowan, "RE2C: A More Versatile Scanner Generator", *ACM Letters on Programming Languages and Systems* 2(1–4), 1993.
- Ken Thompson, "Programming Techniques: Regular Expression Search Algorithm", *Communications of the ACM* 11(6), 1968.
- Russ Cox, "Regular Expression Matching Can Be Simple And Fast", 2007, ve "Regular Expression Matching: the Virtual Machine Approach", 2009 (çevrimiçi).
- Alfred V. Aho, Monica S. Lam, Ravi Sethi ve Jeffrey D. Ullman, *Compilers: Principles, Techniques, and Tools*, 2. baskı, 2006, Bölüm 3.6–3.9.
- Adrian D. Thurston, "Parsing Computer Languages with an Automaton Compiled from a Single Regular Expression", *CIAA* 2006 (Ragel).

**Sıradaki ders:** Vaka 3: ikili biçim DSL'i. Mesaj yapılarını tanımlayıp kodlayıcı ve çözücü üretmek; bayt sırası ve hizalama kurallarının üreticiye kodlanması; tel biçimi ile bellek düzeni arasındaki fark.
