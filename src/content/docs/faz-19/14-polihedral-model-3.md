---
title: "19.14 Polihedral model 3"
description: "Dönüştürülmüş bir çokyüzlüyü tarayan döngüleri üretmek: alanı x = T⁻¹c ile yeni değişkenlere taşımak, Fourier–Motzkin ile içten dışa izdüşümler alıp her düzeyin max/min/ceild/floord sınırlarını çıkarmak ve gereksiz sınırları yine FM ile atmak (Ancourt–Irigoin, CLooG); Gauss–Seidel'in dalga cephesi, (1, −1) bağımlılığının kaydırılmış hali ve üçgen bir alanın değiştirilmiş döngüleri; döşemeyi yeni boyutlar olarak eklemek ve 'tam izinli' olma şartı; üretilen dokuz döngü yuvasının üç farklı N'de elle yazılmış orijinallerle bit bit aynı sonuç vermesi; 4000 × 4000 devrik almada döşemenin 45 ms'yi 14,5 ms'ye indirmesi, 4096'da 2'nin kuvveti çakışmaları; matris çarpımında yasal ve doğru döşemenin düz ikj'nin 27 GFLOP/s'sini geçememesi ve nedeni."
---

Ders 19.13 bir dönüşümün **yasal** olup olmadığını ve hangi döngülerin **paralel** olduğunu söyledi. Bu ders son adımı atıyor: dönüştürülmüş iterasyon kümesini tarayan **C kodunu** üretmek. Bu adım sanıldığından zor: (*i*, *j*) ↦ (*i* + *j*, *j*) gibi bir dönüşümden sonra iterasyon alanı bir paralelkenar ve onun döngü sınırları orijinal sınırlardan doğrudan okunamıyor. Ancourt ve Irigoin'in (1991) gözlemi, bu sınırların Fourier–Motzkin eliminasyonunun **ara sonuçları** olduğu: FM'i bir boşluk testi olarak değil, bir **izdüşüm** aracı olarak kullanmak.

---

## 1. Yeni değişkenler

*T* unimodülerse dönüşüm **c** = *T* **x** tersinir ve tersi de tamsayı: **x** = *T*⁻¹ **c**. Orijinal kısıtlar *A* **x** + *B* **n** + **c₀** ≥ 0 iken, yeni değişkenlerde *A T*⁻¹ **c** + *B* **n** + **c₀** ≥ 0. Kısıt matrisinin sol bloğunu *T*⁻¹ ile çarpmak yeterli. Ters, kesirli Gauss–Jordan ile hesaplanıp tamsayı olduğu denetleniyor:

```c
/* T'nin tersi (unimodul oldugu icin tamsayi): Gauss-Jordan, kesirlerle */
static long Tters[ED][ED];
static int ters_al(void) {
    Kesir M[ED][2 * ED];
    for (int i = 0; i < nd; i++) for (int j = 0; j < 2 * nd; j++) M[i][j] = kes(j < nd ? T[i][j] : (j - nd == i), 1);
    for (int c = 0; c < nd; c++) {
        int r = c; while (r < nd && !M[r][c].p) r++;
        if (r == nd) return 0;
        for (int j = 0; j < 2 * nd; j++) { Kesir t = M[c][j]; M[c][j] = M[r][j]; M[r][j] = t; }
        Kesir piv = M[c][c];
        for (int j = 0; j < 2 * nd; j++) M[c][j] = carp(M[c][j], kes(piv.q, piv.p));
        for (int i = 0; i < nd; i++) {
            if (i == c || !M[i][c].p) continue;
            Kesir f = M[i][c];
            for (int j = 0; j < 2 * nd; j++) M[i][j] = topla(M[i][j], carp(kes(-f.p, f.q), M[c][j]));
        }
    }
    for (int i = 0; i < nd; i++) for (int j = 0; j < nd; j++) { if (M[i][nd + j].q != 1) return 0; Tters[i][j] = M[i][nd + j].p; }
    return 1;
}
```

(*i* + *j*, *j*) için *T*⁻¹ = ((1, −1), (0, 1)): *i* = *c*₁ − *c*₂, *j* = *c*₂. Gövdedeki orijinal indisler de buradan hesaplanıyor.

## 2. İzdüşümler

Yeni değişkenler (*c*₁, ..., *c*ₙ) sırasıyla taranacak. *c*ₗ'nin döngü sınırları yalnızca *c*₁, ..., *c*ₗ₋₁ ve parametrelere bağlı olmalı. Bunu sağlamanın yolu, sistemi **içten dışa** izdüşürmek: *D*ₙ tam sistem; *D*ₙ₋₁, *D*ₙ'den *c*ₙ'nin FM ile yok edilmesi; ...; *D*₁ yalnızca *c*₁ ve parametreleri içeriyor. *D*ₗ'de *c*ₗ'yi içeren her satır, *c*ₗ için bir alt ya da üst sınır: katsayısı *a* > 0 ise *c*ₗ ≥ ⌈−(geri kalan)/*a*⌉, *a* < 0 ise *c*ₗ ≤ ⌊(geri kalan)/|*a*|⌋. Birden çok alt sınır `max`, birden çok üst sınır `min` ile birleşiyor.

FM izdüşümleri **gereksiz** satırlarla dolu: başka satırlardan çıkan satırlar. Her biri bir `max`/`min` argümanı olarak koda girerse kod hem okunmaz hem yavaş olur. Bir satırın gereksiz olup olmadığını yine FM söylüyor: satırın **değili** (*a* · **c** + *b* ≤ −1) geri kalan satırlarla birlikte boş bir sistem veriyorsa, satır ötekilerden çıkıyor:

```c
/* r satiri, S'nin geri kalanindan cikiyor mu?  S \ {r} ve r'nin degili (-r - 1 >= 0) bos mu */
static int gereksiz(const Sistem *S, int r) {
    Sistem U = {S->nv, NULL, 0, 0, 0};
    for (int i = 0; i < S->n; i++) if (i != r) sis_ekle(&U, S->s[i].a, S->s[i].esit);
    long a[ES + 1];
    for (int k = 0; k <= S->nv; k++) a[k] = -S->s[r].a[k];
    a[S->nv] -= 1;
    sis_ekle(&U, a, 0);
    int b = sis_bos_mu(&U);
    free(U.s);
    return b;
}

static void kod_uret(FILE *o, long B, const int *paralel) {
    (void)B;
    yeni_ad();
    int nv = nyeni, L = dongu_sayisi();
    Sistem S = {nv, NULL, 0, 0, 0};
    for (int r = 0; r < nk; r++) {                       /* alan kisitlari: x = Tters c */
        long a[ES + 1] = {0};
        int cb = dose ? nd : 0;
        for (int j = 0; j < nd; j++) for (int k = 0; k < nd; k++) a[cb + j] += K[r].c[k] * Tters[k][j];
        for (int k = 0; k < np; k++) a[cb + nd + k] = K[r].c[nd + k];
        a[nv] = K[r].c[sutun()];
        sis_ekle(&S, a, K[r].esit);
    }
    if (dose) for (int k = 0; k < nd; k++) {             /* B*d_k <= c_k <= B*d_k + B - 1 */
        long a[ES + 1] = {0}, Bk = Bs[k];
        a[nd + k] = 1; a[k] = -Bk; sis_ekle(&S, a, 0);
        memset(a, 0, sizeof a); a[nd + k] = -1; a[k] = Bk; a[nv] = Bk - 1; sis_ekle(&S, a, 0);
    }
    { long a[ES + 1] = {0}; for (int k = 0; k < np; k++) { memset(a, 0, sizeof a); a[L + k] = 1; a[nv] = -1; sis_ekle(&S, a, 0); } }
    Sistem D[2 * ED];                                    /* D[l]: l'den icteki degiskenler yok edilmis */
    D[L - 1] = S;
    for (int l = L - 2; l >= 0; l--) {
        Sistem U = {nv, NULL, 0, 0, 0};
        for (int i = 0; i < D[l + 1].n; i++) sis_ekle(&U, D[l + 1].s[i].a, D[l + 1].s[i].esit);
        fm_ele(&U, l + 1);
        D[l] = U;
    }
    fprintf(o, "    for (long %s = ", yad[0]);
    for (int l = 0; l < L; l++) {
        Sistem *Q = &D[l];
        int alt[64], ust[64], na = 0, nu = 0;
        for (int i = 0; i < Q->n; i++) {
            long c = Q->s[i].a[l];
            if (!c) continue;
            /* d. duzeyin disindaki sinirlar zaten dis dongulerde: yalniz bu duzeyi baglayan, gereksiz olmayanlar */
            if (gereksiz(Q, i)) continue;
            if (c > 0) alt[na++] = i; else ust[nu++] = i;
        }
        if (l) fprintf(o, "%*sfor (long %s = ", 4 * (l + 1), "", yad[l]);
        for (int t = 0; t < 2; t++) {
            int n = t ? nu : na, *ix = t ? ust : alt;
            for (int m = 0; m < n - 1; m++) fprintf(o, t ? "min(" : "max(");
            for (int m = 0; m < n; m++) {
                const long *a = Q->s[ix[m]].a; long c = a[l];
                long b[ES + 1];
                for (int k = 0; k <= nv; k++) b[k] = t ? a[k] : -a[k];   /* alt: c v >= -rest -> v >= ceil(-rest / c) */
                long bol = t ? -c : c;
                if (bol == 1) ifade_yaz(o, b, nv, l);
                else { fprintf(o, t ? "floord(" : "ceild("); ifade_yaz(o, b, nv, l); fprintf(o, ", %ld)", bol); }
                if (m) fprintf(o, ")");
                if (m < n - 1) fprintf(o, ", ");
            }
            if (!t) fprintf(o, "; %s <= ", yad[l]);
        }
        fprintf(o, "; %s++)%s\n", yad[l], paralel && paralel[dose ? l % nd : l] && (!dose || l >= nd) ? "   /* paralel */" : "");
    }
    fprintf(o, "%*s{\n", 4 * (L + 1), "");
    for (int k = 0; k < nd; k++) {                       /* orijinal indisler: x = Tters c */
        long a[ES + 1] = {0};
        for (int j = 0; j < nd; j++) a[(dose ? nd : 0) + j] = Tters[k][j];
        fprintf(o, "%*s    long %s = ", 4 * (L + 1), "", ad[k]); ifade_yaz(o, a, nv, -1); fprintf(o, ";\n");
    }
    fprintf(o, "%*s    %s\n%*s}\n", 4 * (L + 1), "", deyim, 4 * (L + 1), "");
    for (int l = 0; l < L; l++) free(D[l].s);
}
```

Döngü değişkenleri `c1, c2, ...` adını alıyor (CLooG'un adlandırması); gövdede orijinal `i`, `j` yeniden hesaplanıp deyim aynen yazılıyor. Ders 19.13'ün paralellik analizi, paralel döngüleri bir yorumla işaretliyor.

## 3. Üretilen döngüler

Üçgen alanda döngü değiştirme:

```text
$ ./poli uret ucgen.dongu '0 1; 1 0'
/* poli uret: (i, j) -> (j, i) */
    for (long c1 = 0; c1 <= N - 1; c1++)
        for (long c2 = c1; c2 <= N - 1; c2++)   /* paralel */
            {
                long i = c2;
                long j = c1;
                A[i][j] = A[i][j-1] + B[0][j];
            }
```

Orijinalde `j` 0'dan `i`'ye gidiyordu; değiştirilince `i` artık `j`'den `N − 1`'e gidiyor. 0 ≤ *j* ≤ *i* ≤ *N* − 1 üçgeninin iki farklı dilimlenişi; FM bunu kendiliğinden buldu. (0, 1) bağımlılığı (1, 0) oldu: dış döngüde taşınıyor ve iç döngü paralel.

Gauss–Seidel'in dalga cephesi:

```text
$ ./poli uret gs.dongu '1 1; 0 1'
/* poli uret: (i, j) -> (i + j, j) */
    for (long c1 = 2; c1 <= 2 * N - 2; c1++)
        for (long c2 = max(c1 - N + 1, 1); c2 <= min(c1 - 1, N - 1); c2++)   /* paralel */
            {
                long i = c1 - c2;
                long j = c2;
                A[i][j] = A[i-1][j] + A[i][j-1];
            }
```

Dış döngü köşegenleri (*c*₁ = *i* + *j*) 2'den 2*N* − 2'ye geziyor; her köşegen üzerinde *j* hem 1 ≤ *j* ≤ *N* − 1 hem 1 ≤ *i* = *c*₁ − *j* ≤ *N* − 1 olmalı: `max(c1 - N + 1, 1)` ve `min(c1 - 1, N - 1)`. Elle yazılınca bu sınırlarda bir-eksik hatası yapmak çok kolay. (1, −1) bağımlılıklı alanın kaydırılmış hali:

```text
$ ./poli uret capraz.dongu '1 0; 1 1'
/* poli uret: (i, j) -> (i, i + j) */
    for (long c1 = 1; c1 <= N - 1; c1++)
        for (long c2 = c1; c2 <= c1 + N - 2; c2++)   /* paralel */
            {
                long i = c1;
                long j = -c1 + c2;
                A[i][j] = A[i-1][j+1] + 1;
            }
```

## 4. Döşeme

**Döşeme** (tiling, Faz 11.17 ve 11.19'daki bloklama) da bir çokyüzlü dönüşümü, ama boyut ekleyen bir dönüşüm. Her *c*ₖ için bir **döşeme değişkeni** *d*ₖ ekleniyor:

$$
B \cdot d_k \;\le\; c_k \;\le\; B \cdot d_k + B - 1
$$

Yeni değişken sırası (*d*₁, ..., *d*ₙ, *c*₁, ..., *c*ₙ): önce döşemeler, sonra döşemenin içindeki noktalar. Kod üretimi aynı algoritma; tek fark sistemin iki kat boyutlu olması ve kısıtların döşeme değişkenleriyle eklenmesi. Döşeme boyu boyut başına ayrı verilebiliyor (`32,256,2048`).

Dikdörtgen döşeme ne zaman yasal? Bir döşemenin bütün noktaları bir sonraki döşemeye geçmeden çalışıyor; dolayısıyla bir bağımlılık bir döşemeden **geri** bir döşemeye gidiyorsa yanlış. Yeterli koşul (Irigoin ve Triolet, 1988): dönüştürülmüş uzayda her bağımlılık mesafesinin **her bileşeni** ≥ 0 olmalı. Böyle döngü bantlarına **tam izinli** (fully permutable) deniyor, çünkü aralarındaki her sıra yasal. Denetim yine bir dizi FM boşluk testi:

```c
/* dikdortgen doseme ancak donusmus uzayda her bagimlilik mesafesinin her bileseni >= 0 ise yasal
   (donguler "tam izinli": aralarinda her sira yasal) */
static int tam_izinli(void) {
    long T0[ED][ED]; memcpy(T0, T, sizeof T);
    int iyi = 1;
    for (int x = 0; x < ne && iyi; x++) for (int y = 0; y < ne && iyi; y++) {
        if (strcmp(E[x].dizi, E[y].dizi) || (!E[x].yaz && !E[y].yaz)) continue;
        for (int l0 = 0; l0 < nd && iyi; l0++) {
            Sistem B = {bnv(), NULL, 0, 0, 0};
            alan_ekle(&B, 0); alan_ekle(&B, nd);
            erisim_esit(&B, &E[x], &E[y]);
            birim_donusum(); sira_ekle(&B, l0, 1); memcpy(T, T0, sizeof T);
            for (int m = 0; m < nd && iyi; m++) {       /* T_m(t) - T_m(s) <= -1 olabilir mi */
                Sistem S = {bnv(), NULL, 0, 0, 0};
                for (int i = 0; i < B.n; i++) sis_ekle(&S, B.s[i].a, B.s[i].esit);
                long a[ES + 1] = {0};
                for (int k = 0; k < nd; k++) { a[nd + k] = -T[m][k]; a[k] = T[m][k]; }
                a[S.nv] = -1;
                sis_ekle(&S, a, 0);
                if (!sis_bos_mu(&S)) iyi = 0;
                free(S.s);
            }
            free(B.s);
        }
    }
    return iyi;
}
```

```text
$ ./poli uret capraz.dongu '1 0; 0 1' 16
dikdortgen doseme yasal degil: donusmus uzayda negatif mesafe var
$ ./poli uret capraz.dongu '1 0; 1 1' 16
/* poli uret: (i, j) -> (i, i + j), doseme 16 x 16 */
    for (long d1 = 0; d1 <= floord(N - 1, 16); d1++)
        for (long d2 = d1; d2 <= min(floord(N - 2, 8), floord(16 * d1 + N + 13, 16)); d2++)
            for (long c1 = max(max(1, 16 * d1), 16 * d2 - N + 2); c1 <= min(min(N - 1, 16 * d1 + 15), 16 * d2 + 15); c1++)
                for (long c2 = max(c1, 16 * d2); c2 <= min(c1 + N - 2, 16 * d2 + 15); c2++)   /* paralel */
                    {
                        long i = c1;
                        long j = -c1 + c2;
                        A[i][j] = A[i-1][j+1] + 1;
                    }
```

(1, −1) mesafesi orijinal uzayda negatif bir bileşen taşıyor: döşenemez. Kaydırma (*i*, *i* + *j*) mesafeyi (1, 0)'a götürüyor ve döşeme yasal oluyor. Bu, Wolf ve Lam'ın (1991) "önce kaydır, sonra döşe" tarifinin otomatik hali. Kaydırılmış paralelkenarı kare döşemelerle kesince sınırlar karmaşıklaşıyor (`floord(16 * d1 + N + 13, 16)`): bunları elle türetmek hata demek, FM ise mekanik olarak buluyor. Matris çarpımı (*i*, *k*, *j*) sırasında:

```text
$ ./poli uret matcarp.dongu '1 0 0; 0 0 1; 0 1 0' 32
/* poli uret: (i, j, k) -> (i, k, j), doseme 32 x 32 x 32 */
    for (long d1 = 0; d1 <= floord(N - 1, 32); d1++)
        for (long d2 = 0; d2 <= floord(N - 1, 32); d2++)
            for (long d3 = 0; d3 <= floord(N - 1, 32); d3++)
                for (long c1 = max(0, 32 * d1); c1 <= min(N - 1, 32 * d1 + 31); c1++)   /* paralel */
                    for (long c2 = max(0, 32 * d2); c2 <= min(N - 1, 32 * d2 + 31); c2++)
                        for (long c3 = max(0, 32 * d3); c3 <= min(N - 1, 32 * d3 + 31); c3++)   /* paralel */
                            {
                                long i = c1;
                                long j = c3;
                                long k = c2;
                                C[i][j] += A[i][k] * B[k][j];
                            }
```

## 5. Sınama

Bir kod üreticisinin çıktısı, her zaman olduğu gibi, bağımsız bir referansla karşılaştırılmalı (Ders 18.19). `sina.sh` (tam hali aşağıda), `poli`'nin ürettiği gövdeyi ve **elle yazılmış** orijinal döngüyü aynı rastgele başlangıç verisiyle çalıştırıp dizileri `memcmp` ile karşılaştırıyor. Diziler kenarlarda bir öğe pay bırakılarak ayrılıyor, böylece `A[i][j-1]` gibi sınır dışı okumalar da tanımlı belleğe düşüyor. Yasal bir dönüşüm her öğeyi **aynı** işlenenlerle, aynı işlemle hesapladığı için kayan nokta sonuçları bile bit bit aynı olmalı (toplamaların sırası değişmiyor, yalnızca iterasyonların sırası değişiyor):

```text
$ for n in 7 50 101; do ./sina.sh gs.dongu '1 1; 0 1' 0 $n "$GS"; ...; done | sort | uniq -c
   9 N = 101: orijinal ile bit bit ayni
   9 N = 50: orijinal ile bit bit ayni
   9 N = 7: orijinal ile bit bit ayni
```

```sh
#!/bin/sh
# sina.sh dosya 'T' B N 'orijinal dongu': poli'nin urettigi kodu elle yazilmis orijinal donguyle
# ayni rastgele veride calistirir ve dizileri bit bit karsilastirir.
D=$1; TM=$2; B=$3; N=$4; ORJ=$5
./poli uret "$D" "$TM" $( [ "$B" -gt 0 ] && echo $B ) > govde.inc || exit 1
cat > sina.c <<C
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#define floord(n, d) (((n) < 0) ? -((-(n) + (d) - 1) / (d)) : (n) / (d))
#define ceild(n, d) (((n) < 0) ? -((-(n)) / (d)) : ((n) + (d) - 1) / (d))
#define max(a, b) ((a) > (b) ? (a) : (b))
#define min(a, b) ((a) < (b) ? (a) : (b))
enum { M = $N + 2 };
static double Ab[2][M][M], Bb[2][M][M], Cb[2][M][M];
int main(void) {
    long N = $N;
    unsigned long long s = 88172645463325252ull;
    for (int k = 0; k < 2; k++) for (int i = 0; i < M; i++) for (int j = 0; j < M; j++) {
        if (!k) { s ^= s << 13; s ^= s >> 7; s ^= s << 17; Ab[0][i][j] = (s % 1000) / 7.0; s ^= s << 13; s ^= s >> 7; s ^= s << 17; Bb[0][i][j] = (s % 1000) / 9.0; Cb[0][i][j] = 0; }
        else { Ab[1][i][j] = Ab[0][i][j]; Bb[1][i][j] = Bb[0][i][j]; Cb[1][i][j] = Cb[0][i][j]; }
    }
    {   double (*A)[M] = (double (*)[M])&Ab[0][1][1], (*B)[M] = (double (*)[M])&Bb[0][1][1], (*C)[M] = (double (*)[M])&Cb[0][1][1];
        (void)A; (void)B; (void)C;
        $ORJ
    }
    {   double (*A)[M] = (double (*)[M])&Ab[1][1][1], (*B)[M] = (double (*)[M])&Bb[1][1][1], (*C)[M] = (double (*)[M])&Cb[1][1][1];
        (void)A; (void)B; (void)C;
#include "govde.inc"
    }
    int esit = !memcmp(Ab[0], Ab[1], sizeof Ab[0]) && !memcmp(Bb[0], Bb[1], sizeof Bb[0]) && !memcmp(Cb[0], Cb[1], sizeof Cb[0]);
    printf("N = %ld: %s\n", N, esit ? "orijinal ile bit bit ayni" : "FARKLI");
    return !esit;
}
C
cc -O1 -w -o sina sina.c && ./sina
```

Dokuz yapılandırma (Gauss–Seidel'de kaydırma, döşeme ve kaydırılmış döşeme; çapraz alanda kaydırma ve kaydırılmış döşeme; üçgende değiştirme ve değiştirilmiş döşeme; matris çarpımında iki döşenmiş döngü sırası), üç boy, 27 sınama, hepsi aynı. N = 7 ve 101 döşeme boylarının katı değil: kenar döşemeleri de sınandı.

## 6. Ölçüm

Doğru kod ile hızlı kod ayrı şeyler. İki çekirdek, Apple M2, `cc -O3`.

**Devrik alma** (`B[j][i] = A[i][j]`, float). Saf döngüde `A` satır satır, `B` sütun sütun dolaşılıyor: `B`'ye her yazma farklı bir önbellek satırına. Döşeme, bir *B* × *B* bloğun hem okunan hem yazılan satırlarını önbellekte tutuyor:

| döşeme | N = 4000 | N = 4096 |
| --- | --- | --- |
| yok | 45,4 ms | 101,7 ms |
| 8 | 21,5 ms | 27,2 ms |
| 16 | 16,5 ms | 70,5 ms |
| 32 | 19,9 ms | 69,6 ms |
| 64 | 14,5 ms | 70,4 ms |
| 128 | 16,9 ms | 89,8 ms |

N = 4000'de en iyi döşeme 3,1 kat kazandırıyor. N = 4096'da tablo tuhaf: yalnızca 8'lik döşeme işe yarıyor. 4096 float = 16 KB'lık satır adımı, bir sütundaki öğeleri önbelleğin **aynı kümesine** düşürüyor (Ders 11.19'daki "2'nin kuvveti geri döndü"); 8'den fazla satır aynı kümede yarışınca (M2'nin L1'i 8 yollu) döşeme önbellekte kalmıyor. Polihedral model **yasallığı** kesin söylüyor, ama hangi döşeme boyunun iyi olduğunu söyleyemiyor: o, makinenin önbellek düzenine bağlı.

**Matris çarpımı** (N = 2048, float; işlem sayısı 2*N*³):

| varyant | süre | GFLOP/s |
| --- | --- | --- |
| *ikj* (döşemesiz) | 0,663 s | 25,9 |
| *ikj*, 16 × 16 × 16 | 1,707 s | 10,1 |
| *ikj*, 32 × 32 × 32 | 1,393 s | 12,3 |
| *ikj*, 64 × 64 × 64 | 1,026 s | 16,8 |
| *ikj*, 128 × 128 × 128 | 0,971 s | 17,7 |
| *ikj*, 32 × 256 × 2048 | 0,663 s | 25,9 |
| *ikj*, 64 × 128 × 512 | 0,939 s | 18,3 |

(N = 1024'te saf *ijk* 1,32 s, 1,6 GFLOP/s; *ikj* 0,078 s, 27,4 GFLOP/s.) Döngü değiştirme 17 kat kazandırdı; döşeme ise **hiçbir** boyutta düz *ikj*'yi geçmedi, küçük döşemelerde yarı yarıya yavaşlattı. Neden? *ikj*'nin iç döngüsü `C[i][j] += A[i][k] * B[k][j]`: her iterasyonda `C[i][j]` okunup yazılıyor, `B[k][j]` okunuyor; hepsi ardışık, donanım ön getiricisi (prefetcher) mükemmel çalışıyor ve M2'nin 16 MB'lık L2'si `B`'nin büyük kısmını zaten tutuyor. Darboğaz önbellek kaçırmaları değil, iç döngüdeki **yükleme ve saklama** sayısı. Döşeme bunu azaltmıyor; aksine iç döngüyü kısaltıp (`min`/`max` sınırları, döngü başlangıç maliyeti) vektörleştirmenin verimini düşürüyor. Ders 11.19'da 97,5 GFLOP/s'e ulaşmak için **yazmaç döşemesi** (bir 8 × 8'lik `C` bloğunu 16 yazmaçta tutan bir mikro çekirdek) gerekmişti: o, `C`'ye yapılan yükleme/saklamaları 8 kat azaltan, polihedral modelin "döngü açma ve birleştirme" (unroll-and-jam) adıyla ifade edebildiği ama burada üretmediğimiz bir dönüşüm.

Bu ölçümler fazın bir sonraki bölümünün gerekçesi. Polihedral model **ne yapılabileceğini** kesin olarak söylüyor: hangi dönüşümler yasal, hangi döngüler paralel, döşenmiş kodun sınırları ne. **Ne yapılması gerektiğini** söylemek için bir maliyet modeline ya da ölçüme ihtiyaç var. Ders 19.18 algoritma ile zamanlamayı ayıran Halide'i, Ders 19.19 zamanlamayı ölçerek seçen otomatik ayarlamayı kuruyor.

## 7. Gerçek araçlar

| Araç | Ne yapıyor |
| --- | --- |
| **CLooG** (Bastoul, 2004) | çokyüzlü tarama kodu üretimi; Quilleré–Rajopadhye–Wilde algoritması (birden çok deyimin alanlarını ayrık parçalara bölüp her parçayı ayrı tarıyor) |
| **isl** AST üreticisi (Grosser, Verdoolaege, Cohen, 2015) | CLooG'un halefi; koşulları ve kenar döşemelerini ayırarak daha temiz kod |
| **Pluto** (Bondhugula, 2008) | otomatik zamanlama (ILP), tam izinli bantlar, döşeme ve paralelleştirme; kaynak-kaynak C dönüştürücü |
| **Polly** (Grosser, 2012), **Graphite** | LLVM ve GCC içinde polihedral optimizasyon; `clang -mllvm -polly` |
| **PPCG** (Verdoolaege ve diğ., 2013) | aynı modelden CUDA ve OpenCL kodu |
| **MLIR affine** lehçesi | polihedral modelin bir ara temsil olarak derleyici altyapısına girmesi |

---

## Alıştırmalar

**1** – `poli uret gs.dongu '1 1; 0 1' 16` ile kaydırılmış Gauss–Seidel'i döşe. Döşemelerin hangi sırayla çalıştırılması gerekiyor? Döşeme düzeyinde bir dalga cephesi (döşemelerin paralel çalıştırılması) nasıl elde edilir?

**2** – Üretilen kodda bir sınır gereksiz olduğu halde atılmamış olabilir mi? `gereksiz` fonksiyonu yalnızca aynı izdüşümdeki satırlara bakıyor; dış döngülerin sınırlarından çıkan bir iç sınır neden yine de yazılıyor?

**3** – Devrik almada N = 4096 için 8'lik döşemenin neden işe yaradığını ve 16'lık döşemenin neden yaramadığını, M2'nin L1 önbelleğinin boyutu (128 KB), satır boyu (128 bayt) ve yol sayısı (8) üzerinden hesapla.

**4** – Matris çarpımında `C[i][j]`'yi iç döngünün dışına çıkarmak için hangi dönüşüm gerekiyor? Bu bir afin zamanlama mı?

<details>
<summary>Cevaplar</summary>

**1** – Kaydırılmış uzayda mesafeler (1, 0) ve (1, 1); döşemeler arası bağımlılıklar da aynı yönlerde: (*d*₁, *d*₂) döşemesi (*d*₁ − 1, *d*₂) ve (*d*₁ − 1, *d*₂ − 1) döşemelerinden sonra çalışmalı. Üretilen kod döşemeleri sözlüksel sırayla geziyor: yasal. Döşeme düzeyinde paralellik için döşeme değişkenlerine ikinci bir kaydırma uygulamak gerekir: (*d*₁ + *d*₂, *d*₂) gibi bir dönüşümle aynı "döşeme köşegenindeki" döşemeler bağımsız olur. Pluto bunu tam izinli bandın ilk satırını toplayarak yapıyor (dalga cephesi döşemesi).

**2** – Bir iç sınır (*c*₂ ≤ 16*d*₂ + 15 gibi) dış döngülerin değişkenlerine bağlı olduğu için onlardan "çıkamaz"; ama bazen *d*₂'nin aralığı bu sınırın hiçbir zaman etkin olmadığını garanti eder. `gereksiz`, satırı aynı izdüşümün geri kalanından çıkarmaya çalışıyor; dış düzeylerin izdüşümleri bu sistemin içinde zaten var (FM onları içeriye taşıdı), dolayısıyla çoğu durum yakalanıyor. Kaçanlar, tamsayı yuvarlamasından kaynaklanan durumlar: rasyonel olarak gerekli ama tamsayılarda gereksiz bir sınır. isl'in AST üreticisi bu yüzden sınırları tamsayı kesinliğinde sadeleştiriyor.

**3** – 128 KB / (8 yol × 128 bayt) = 128 küme; bir adresin kümesi (adres / 128) mod 128. 16 KB'lık satır adımı 128 satırlık blok demek: art arda satırlar **aynı kümeye** düşüyor. Bir *B* × *B* döşemede `B`'nin *B* farklı satırına yazılıyor; *B* ≤ 8 ise hepsi 8 yola sığıyor, *B* = 16 ise aynı kümede 16 satır yarışıyor ve her yazma bir öncekini atıyor. N = 4000'de (16 000 baytlık adım) satırlar farklı kümelere dağılıyor ve büyük döşemeler de çalışıyor.

**4** – `C[i][j]`'yi bir yazmaçta tutup *k* döngüsünü içe almak (*ijk* sırası, iç döngü indirgeme) ya da birkaç `C` öğesini birden tutup *i* ve *j* döngülerini açmak (unroll-and-jam). Döngü sırası değiştirmek afin bir zamanlama; ama "bir değeri yazmaçta tutmak" (skaler değiştirme, scalar replacement) bir **depolama** dönüşümü, zamanlamanın değil bellek yerleşiminin değişmesi. Polihedral derleyiciler bunu ayrı bir geçişte yapıyor; Halide (Ders 19.18) ise bir zamanlama komutu olarak (`compute_at`, `store_at`) doğrudan ifade ediyor.

</details>

---

## Kaynaklar

- Corinne Ancourt ve François Irigoin, "Scanning Polyhedra with DO Loops", *PPoPP* 1991.
- Cédric Bastoul, "Code Generation in the Polyhedral Model Is Easier Than You Think", *PACT* 2004.
- Fabien Quilleré, Sanjay Rajopadhye ve Doran Wilde, "Generation of Efficient Nested Loops from Polyhedra", *International Journal of Parallel Programming* 28(5), 2000.
- François Irigoin ve Rémi Triolet, "Supernode Partitioning", *POPL* 1988.
- Michael E. Wolf ve Monica S. Lam, "A Data Locality Optimizing Algorithm", *PLDI* 1991.
- Tobias Grosser, Sven Verdoolaege ve Albert Cohen, "Polyhedral AST Generation Is More Than Scanning Polyhedra", *ACM TOPLAS* 37(4), 2015.
- Tobias Grosser, Armin Größlinger ve Christian Lengauer, "Polly: Performing Polyhedral Optimizations on a Low-Level Intermediate Representation", *Parallel Processing Letters* 22(4), 2012.

**Sıradaki ders:** Tamsayı doğrusal programlama. Simpleks yöntemi, dal-sınır ve kesme düzlemleri; zamanlama problemlerini ILP olarak kurup çözmek.

---

## Ek: poli'nin tam kaynağı

<details>
<summary>poli.c</summary>

```c
/* poli.c: dongu yuvalari icin kucuk bir polihedral arac (Ders 19.12-19.14).
   kullanim: poli say dosya [N0]       iterasyon alani: kisitlar, N = N0.. icin nokta sayisi, Ehrhart polinomu
             poli ciz dosya N          iki boyutlu alanin noktalari, yurutme sirasiyla
             poli ayak dosya N         her erisimin dokundugu farkli dizi ogesi sayisi
             poli bos dosya N          alan bos mu: Fourier-Motzkin (rasyonel) ve sayma (tamsayi)
             poli bag dosya            bagimliliklar: tur, duzey, mesafe vektoru (Fourier-Motzkin ile)
             poli yasal dosya 'a b; c d'   donusum matrisinin yasalligi ve paralel donguler
             poli zaman dosya          kucuk tamsayili donusumler arasinda yasal ve paralel olanlari ara
             poli uret dosya 'T' [B]   T ile donusturulmus (B verilirse BxB.. dosenmis) alani tarayan C kodu
   dosya:   parametre N
            dongu i 0 N-1              (alt ve ust sinir afin; max(a, b) ve min(a, b) olabilir)
            dongu j 0 i
            kosul i - 2*j >= 0         (ek afin kosul: >= ya da <=)
            yaz A[i][j]   oku A[i][j-1]   oku B[j]
            deyim A[i][j] = A[i][j-1] + B[j];     (uretilen kodun govdesi) */
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ---- degiskenler: once dongu degiskenleri, sonra parametreler; son sutun sabit ---- */
#define ED 12
static char ad[ED][8];
static int nd, np;                                       /* dongu degiskeni ve parametre sayisi */
static int sutun(void) { return nd + np; }               /* sabitin sutunu */
typedef struct { long c[ED + 1]; } Afin;                 /* sum c[k] * v[k] + c[sabit] */
typedef struct { long c[ED + 1]; int esit; } Kisit;      /* afin >= 0 (esit ise = 0) */
#define EK 256
static Kisit K[EK];
static int nk;
typedef struct { char dizi[8]; int yaz; int boyut; Afin ind[4]; } Erisim;
static Erisim E[16];
static int ne;
static char deyim[512];

/* ---- afin ifade ayristirici: 2*i - j + N - 1 ---- */
static const char *p;
static void bos(void) { while (*p == ' ' || *p == '\t') p++; }
static int degisken_bul(const char *s, int n) {
    for (int i = 0; i < nd + np; i++) if ((int)strlen(ad[i]) == n && !strncmp(ad[i], s, n)) return i;
    fprintf(stderr, "bilinmeyen ad: %.*s\n", n, s); exit(1);
}
static Afin afin(void) {
    Afin a; memset(&a, 0, sizeof a);
    int isaret = 1;
    bos();
    if (*p == '-') { isaret = -1; p++; } else if (*p == '+') p++;
    for (;;) {
        bos();
        long k = 1; int sayi = 0;
        if (isdigit((unsigned char)*p)) { k = strtol(p, (char **)&p, 10); sayi = 1; bos(); if (*p == '*') { p++; bos(); sayi = 0; } }
        if (!sayi) {
            const char *b = p;
            while (isalnum((unsigned char)*p) || *p == '_') p++;
            a.c[degisken_bul(b, (int)(p - b))] += isaret * k;
        } else a.c[ED] += isaret * k;
        bos();
        if (*p == '+') { isaret = 1; p++; } else if (*p == '-') { isaret = -1; p++; } else break;
    }
    return a;
}
/* sabit sutunu ED'de tutuluyor; kisitlara gecerken sutun() konumuna tasinir */
static Kisit kisit(Afin a, int isaret) {
    Kisit k; memset(&k, 0, sizeof k);
    for (int i = 0; i < nd + np; i++) k.c[i] = isaret * a.c[i];
    k.c[sutun()] = isaret * a.c[ED];
    return k;
}
/* alt sinir: max(a, b, ...) ya da tek ifade; her biri v - a >= 0 kisiti */
static void sinir(int v, int ust) {
    bos();
    if (!strncmp(p, ust ? "min(" : "max(", 4)) {
        p += 4;
        for (;;) {
            Afin a = afin();
            Kisit k = kisit(a, ust ? 1 : -1); k.c[v] += ust ? -1 : 1;   /* ust: a - v >= 0, alt: v - a >= 0 */
            K[nk++] = k;
            bos();
            if (*p == ',') { p++; continue; }
            if (*p == ')') p++;
            break;
        }
        return;
    }
    Afin a = afin();
    Kisit k = kisit(a, ust ? 1 : -1); k.c[v] += ust ? -1 : 1;
    K[nk++] = k;
}

static void oku(const char *dosya) {
    FILE *f = fopen(dosya, "r");
    if (!f) { perror(dosya); exit(1); }
    char satir[512];
    /* iki gecis: once butun adlar (parametreler sonda olsun diye), sonra kisitlar */
    char park[ED][8]; int npark = 0;
    while (fgets(satir, sizeof satir, f)) {
        char a[16], b[16];
        if (sscanf(satir, " parametre %15s", a) == 1) strcpy(park[npark++], a);
        else if (sscanf(satir, " dongu %15s", b) == 1) strcpy(ad[nd++], b);
    }
    for (int i = 0; i < npark; i++) strcpy(ad[nd + i], park[i]);
    np = npark;
    rewind(f);
    int v = 0;
    while (fgets(satir, sizeof satir, f)) {
        satir[strcspn(satir, "\n#")] = 0;
        p = satir; bos();
        if (!strncmp(p, "dongu", 5)) {
            p += 5; bos(); while (isalnum((unsigned char)*p)) p++;
            sinir(v, 0); sinir(v, 1); v++;
        } else if (!strncmp(p, "deyim", 5)) {
            p += 5; bos(); snprintf(deyim, sizeof deyim, "%s", p);
        } else if (!strncmp(p, "kosul", 5)) {            /* kosul a >= b  ya da  kosul a <= b */
            p += 5;
            Afin a = afin(); bos();
            int buyuk = p[0] == '>';
            p += 2;
            Afin b = afin();
            for (int i = 0; i <= ED; i++) a.c[i] -= b.c[i];
            K[nk++] = kisit(a, buyuk ? 1 : -1);
        } else if (!strncmp(p, "yaz", 3) || !strncmp(p, "oku", 3)) {
            while (*p) {
                bos();
                if (!*p) break;
                Erisim *e = &E[ne++];
                e->yaz = !strncmp(p, "yaz", 3); p += 3; bos();
                int n = 0; while (isalnum((unsigned char)*p)) e->dizi[n++] = *p++;
                e->dizi[n] = 0; e->boyut = 0;
                while (*p == '[') { p++; e->ind[e->boyut++] = afin(); bos(); p++; }
                bos();
            }
        }
    }
    fclose(f);
}

static void afin_yaz(const long *c, int sabit_sutun) {
    int ilk = 1;
    for (int i = 0; i < nd + np; i++) {
        if (!c[i]) continue;
        if (c[i] < 0) printf(ilk ? "-" : " - "); else if (!ilk) printf(" + ");
        if (labs(c[i]) != 1) printf("%ld", labs(c[i]));
        printf("%s", ad[i]); ilk = 0;
    }
    long s = c[sabit_sutun];
    if (s || ilk) { if (s < 0) printf(ilk ? "-%ld" : " - %ld", -s); else printf(ilk ? "%ld" : " + %ld", s); }
}

/* ---- tamsayi noktalarini gez: k. degiskenin sinirlari, daha icteki degiskenleri icermeyen kisitlardan ---- */
static long deger[ED];
static long bolum_tavan(long a, long b) { return a >= 0 ? (a + b - 1) / b : -((-a) / b); }   /* b > 0 */
static long bolum_taban(long a, long b) { return a >= 0 ? a / b : -((-a + b - 1) / b); }
static int sinirlar(int k, long *alt, long *ust) {
    *alt = -1000000000; *ust = 1000000000;
    for (int r = 0; r < nk; r++) {
        long a = K[r].c[k];
        if (!a) continue;
        int icte = 0;
        for (int j = k + 1; j < nd; j++) if (K[r].c[j]) icte = 1;
        if (icte) continue;
        long geri = K[r].c[sutun()];                     /* a*v_k + geri >= 0 */
        for (int j = 0; j < nd + np; j++) if (j != k) geri += K[r].c[j] * deger[j];
        if (a > 0) { long l = bolum_tavan(-geri, a); if (l > *alt) *alt = l; }
        else { long u = bolum_taban(geri, -a); if (u < *ust) *ust = u; }
    }
    return *alt <= *ust;
}
typedef void (*Ziyaret)(void);
static void gez(int k, Ziyaret z) {
    if (k == nd) { z(); return; }
    long alt, ust;
    if (!sinirlar(k, &alt, &ust)) return;
    for (deger[k] = alt; deger[k] <= ust; deger[k]++) gez(k + 1, z);
}
static long sayac;
static void say_z(void) { sayac++; }

/* ---- Ehrhart: sayilari bir polinoma uydur (Lagrange, kesirli katsayilar) ---- */
typedef struct { long long p, q; } Kesir;
static long long ebob(long long a, long long b) { a = llabs(a); b = llabs(b); while (b) { long long t = a % b; a = b; b = t; } return a ? a : 1; }
static Kesir kes(long long p, long long q) { if (q < 0) { p = -p; q = -q; } long long g = ebob(p, q); return (Kesir){p / g, q / g}; }
static Kesir topla(Kesir a, Kesir b) { return kes(a.p * b.q + b.p * a.q, a.q * b.q); }
static Kesir carp(Kesir a, Kesir b) { return kes(a.p * b.p, a.q * b.q); }
static void polinom(const long *x, const long *y, int n, Kesir *kat) {  /* kat[0..n-1]: sum kat[i] N^i */
    for (int i = 0; i < n; i++) kat[i] = kes(0, 1);
    for (int i = 0; i < n; i++) {                        /* L_i(N) = prod (N - x_j) / (x_i - x_j) */
        Kesir t[ED + 2]; for (int k = 0; k < n; k++) t[k] = kes(0, 1);
        t[0] = kes(1, 1);
        long long payda = 1;
        for (int j = 0; j < n; j++) {
            if (j == i) continue;
            for (int k = n - 1; k >= 0; k--) t[k] = topla(k ? t[k - 1] : kes(0, 1), carp(t[k], kes(-x[j], 1)));
            payda *= x[i] - x[j];
        }
        for (int k = 0; k < n; k++) kat[k] = topla(kat[k], carp(t[k], kes(y[i], payda)));
    }
}
static void polinom_yaz(const Kesir *kat, int n, const char *pn) {
    int ilk = 1;
    for (int k = n - 1; k >= 0; k--) {
        if (!kat[k].p) continue;
        long long a = kat[k].p;
        printf("%s", a < 0 ? (ilk ? "-" : " - ") : ilk ? "" : " + ");
        a = llabs(a);
        int bir = a == 1 && kat[k].q == 1 && k > 0;
        if (!bir) { if (kat[k].q == 1) printf("%lld", a); else printf("%lld/%lld", a, kat[k].q); }
        if (k) printf("%s%s", bir ? "" : "·", pn);
        if (k > 1) printf("^%d", k);
        ilk = 0;
    }
    if (ilk) printf("0");
}

/* ---- ayak izi: bir erisimin dokundugu farkli ogeler ---- */
static Erisim *ae;
static long *gorulen; static long ngorulen, kapg;
static void ayak_z(void) {
    long v[4];
    for (int d = 0; d < ae->boyut; d++) {
        v[d] = ae->ind[d].c[ED];
        for (int j = 0; j < nd + np; j++) v[d] += ae->ind[d].c[j] * deger[j];
    }
    long anahtar = 0;
    for (int d = 0; d < ae->boyut; d++) anahtar = anahtar * 100003 + v[d] + 50000;
    if (ngorulen == kapg) { kapg = kapg ? 2 * kapg : 1024; gorulen = realloc(gorulen, kapg * sizeof *gorulen); }
    gorulen[ngorulen++] = anahtar;
}
static int lkiyas(const void *a, const void *b) { long x = *(const long *)a, y = *(const long *)b; return (x > y) - (x < y); }

/* ---- cizim ---- */
static char tuval[64][64]; static int sira_no;
static void ciz_z(void) {
    int i = (int)deger[0], j = (int)deger[1];
    if (i >= 0 && i < 64 && j >= 0 && j < 64) tuval[i][j] = sira_no < 10 ? '0' + sira_no : sira_no < 36 ? 'a' + sira_no - 10 : '*';
    sira_no++;
}


/* ================= Ders 19.13: Fourier-Motzkin, bagimliliklar, zamanlamalar ================= */
/* Bir sistem: nv degisken + sabit sutunu; satir: sum a[k] x[k] + a[nv] >= 0 (esit ise = 0) */
#define ES 64                                            /* en cok degisken */
typedef struct { long a[ES + 1]; char esit; } Satir;
typedef struct { int nv; Satir *s; int n, kap; int bos; } Sistem;
static void sis_ekle(Sistem *S, const long *a, int esit) {
    if (S->n == S->kap) { S->kap = S->kap ? 2 * S->kap : 32; S->s = realloc(S->s, S->kap * sizeof *S->s); }
    Satir *r = &S->s[S->n];
    memset(r, 0, sizeof *r);
    memcpy(r->a, a, (S->nv + 1) * sizeof *a); r->esit = (char)esit;
    /* normallestir: ebob'a bol; esitsizlikte sabiti tabana yuvarla (tamsayi sikilastirmasi) */
    long g = 0;
    for (int k = 0; k < S->nv; k++) { long x = labs(r->a[k]), y = g; while (x) { long t = y % x; y = x; x = t; } g = y; }   /* EBOB */
    if (g == 0) g = 1;
    int sifir = 1;
    for (int k = 0; k < S->nv; k++) if (r->a[k]) sifir = 0;
    if (sifir) {                                        /* yalniz sabit: dogru mu yanlis mi */
        if (esit ? r->a[S->nv] != 0 : r->a[S->nv] < 0) S->bos = 1;
        return;
    }
    if (g > 1) {
        if (esit) { if (r->a[S->nv] % g) { S->bos = 1; return; } for (int k = 0; k <= S->nv; k++) r->a[k] /= g; }
        else { for (int k = 0; k < S->nv; k++) r->a[k] /= g; r->a[S->nv] = bolum_taban(r->a[S->nv], g); }
    }
    for (int i = 0; i < S->n; i++)                     /* tekrar eden satiri atma */
        if (S->s[i].esit == r->esit && !memcmp(S->s[i].a, r->a, (S->nv + 1) * sizeof(long))) return;
    S->n++;
}
static long fm_satir_sayisi;
static void fm_ele(Sistem *S, int k) {                  /* k. degiskeni yok et */
    Sistem T = {S->nv, NULL, 0, 0, S->bos};
    int e = -1;
    for (int i = 0; i < S->n; i++) if (S->s[i].esit && S->s[i].a[k]) { e = i; break; }
    if (e >= 0) {                                       /* esitlikle yerine koy */
        long *q = S->s[e].a, ak = q[k];
        for (int i = 0; i < S->n; i++) {
            if (i == e) continue;
            long b = S->s[i].a[k], r[ES + 1];
            long m = ak > 0 ? ak : -ak, sg = ak > 0 ? 1 : -1;
            for (int j = 0; j <= S->nv; j++) r[j] = m * S->s[i].a[j] - sg * b * q[j];
            sis_ekle(&T, r, S->s[i].esit);
        }
    } else {
        for (int i = 0; i < S->n; i++) if (!S->s[i].a[k]) sis_ekle(&T, S->s[i].a, S->s[i].esit);
        for (int i = 0; i < S->n; i++) {
            long p = S->s[i].a[k];
            if (p <= 0) continue;
            for (int j = 0; j < S->n; j++) {
                long n = S->s[j].a[k];
                if (n >= 0) continue;
                long r[ES + 1];
                for (int t = 0; t <= S->nv; t++) r[t] = -n * S->s[i].a[t] + p * S->s[j].a[t];
                sis_ekle(&T, r, 0);
            }
        }
    }
    free(S->s);
    *S = T;
    fm_satir_sayisi += S->n;
}
static int sis_bos_mu(const Sistem *S0) {               /* rasyonel bosluk (tamsayi sikilastirmasiyla) */
    Sistem S = {S0->nv, NULL, 0, 0, S0->bos};
    for (int i = 0; i < S0->n; i++) sis_ekle(&S, S0->s[i].a, S0->s[i].esit);
    for (int k = 0; k < S.nv && !S.bos; k++) fm_ele(&S, k);
    int b = S.bos;
    free(S.s);
    return b;
}

/* Bagimlilik sistemi: degiskenler [s(nd) | t(nd) | parametreler(np)], sabit nv'de */
static int bnv(void) { return 2 * nd + np; }
static void alan_ekle(Sistem *S, int kayma) {           /* iterasyon alani, s ya da t kopyasinda */
    for (int r = 0; r < nk; r++) {
        long a[ES + 1] = {0};
        for (int k = 0; k < nd; k++) a[kayma + k] = K[r].c[k];
        for (int k = 0; k < np; k++) a[2 * nd + k] = K[r].c[nd + k];
        a[S->nv] = K[r].c[sutun()];
        sis_ekle(S, a, K[r].esit);
    }
    long a[ES + 1] = {0};                               /* parametreler >= 1 */
    for (int k = 0; k < np; k++) { memset(a, 0, sizeof a); a[2 * nd + k] = 1; a[S->nv] = -1; sis_ekle(S, a, 0); }
}
static void erisim_esit(Sistem *S, const Erisim *x, const Erisim *y) {   /* x(s) = y(t) */
    for (int d = 0; d < x->boyut; d++) {
        long a[ES + 1] = {0};
        for (int k = 0; k < nd; k++) { a[k] += x->ind[d].c[k]; a[nd + k] -= y->ind[d].c[k]; }
        for (int k = 0; k < np; k++) a[2 * nd + k] = x->ind[d].c[nd + k] - y->ind[d].c[nd + k];
        a[S->nv] = x->ind[d].c[ED] - y->ind[d].c[ED];
        sis_ekle(S, a, 1);
    }
}
/* donusum matrisi T (nd x nd); duzey l: T_1..T_{l-1} esit, T_l(t) - T_l(s) >= 1 (once) ya da tersi */
static long T[ED][ED];
static void sira_ekle(Sistem *S, int l, int yon) {     /* yon 1: T(t) T(s)'den sonra l. duzeyde; 0: l. duzeye kadar esit */
    for (int m = 0; m <= l && m < nd; m++) {
        long a[ES + 1] = {0};
        for (int k = 0; k < nd; k++) { a[nd + k] = T[m][k]; a[k] = -T[m][k]; }
        if (m < l || !yon) sis_ekle(S, a, 1);
        else { a[S->nv] = -1; sis_ekle(S, a, 0); }
    }
}
static void birim_donusum(void) { memset(T, 0, sizeof T); for (int k = 0; k < nd; k++) T[k][k] = 1; }

typedef struct { int kaynak, hedef, duzey; long mesafe[ED]; int sabit[ED]; } Bag;
static Bag bag[256]; static int nbag;
/* mesafe d = t - s: diger degiskenleri yok edip d_k'nin araligini bul */
static void mesafe_bul(const Sistem *S0, Bag *b) {
    for (int k = 0; k < nd; k++) {
        Sistem S = {bnv() + 1, NULL, 0, 0, 0};          /* ek degisken: d_k, sutun bnv() */
        for (int i = 0; i < S0->n; i++) {
            long a[ES + 1] = {0};
            memcpy(a, S0->s[i].a, bnv() * sizeof(long)); a[S.nv] = S0->s[i].a[S0->nv];
            sis_ekle(&S, a, S0->s[i].esit);
        }
        long a[ES + 1] = {0}; a[nd + k] = 1; a[k] = -1; a[bnv()] = -1; sis_ekle(&S, a, 1);   /* t_k - s_k - d = 0 */
        for (int v = 0; v < bnv(); v++) fm_ele(&S, v);
        long alt = -1000000, ust = 1000000;
        for (int i = 0; i < S.n; i++) {
            long c = S.s[i].a[bnv()], sabit = S.s[i].a[S.nv];
            if (!c) continue;
            if (S.s[i].esit) { alt = ust = -sabit / c; break; }
            if (c > 0) { long l = bolum_tavan(-sabit, c); if (l > alt) alt = l; } else { long u = bolum_taban(sabit, -c); if (u < ust) ust = u; }
        }
        b->sabit[k] = alt == ust; b->mesafe[k] = alt;
        if (!b->sabit[k]) b->mesafe[k] = alt > 0 ? 1 : ust < 0 ? -1 : 0;   /* yalniz isaret: +, -, * */
        if (!b->sabit[k] && alt <= 0 && ust >= 0) b->mesafe[k] = 2;         /* * : her iki isaret */
        free(S.s);
    }
}
static void bagimliliklar(int yaz_cikti) {
    nbag = 0;
    birim_donusum();
    for (int x = 0; x < ne; x++) for (int y = 0; y < ne; y++) {
        if (strcmp(E[x].dizi, E[y].dizi) || (!E[x].yaz && !E[y].yaz)) continue;
        for (int l = 0; l < nd; l++) {                  /* kaynak s, hedef t; s, t'den l. duzeyde once */
            Sistem S = {bnv(), NULL, 0, 0, 0};
            alan_ekle(&S, 0); alan_ekle(&S, nd);
            erisim_esit(&S, &E[x], &E[y]);
            sira_ekle(&S, l, 1);
            if (sis_bos_mu(&S)) { free(S.s); continue; }
            Bag *b = &bag[nbag++];
            b->kaynak = x; b->hedef = y; b->duzey = l;
            mesafe_bul(&S, b);
            free(S.s);
            if (!yaz_cikti) continue;
            const char *tur = E[x].yaz && !E[y].yaz ? "akis (RAW)" : !E[x].yaz ? "karsit (WAR)" : "cikti (WAW)";
            printf("  %-12s %s", tur, E[x].dizi);
            for (int d = 0; d < E[x].boyut; d++) { printf("["); afin_yaz(E[x].ind[d].c, ED); printf("]"); }
            printf(" -> %s", E[y].dizi);
            for (int d = 0; d < E[y].boyut; d++) { printf("["); afin_yaz(E[y].ind[d].c, ED); printf("]"); }
            printf("   duzey %d (%s), mesafe (", l + 1, ad[l]);
            for (int k = 0; k < nd; k++) {
                if (k) printf(", ");
                if (b->sabit[k]) printf("%ld", b->mesafe[k]); else printf("%s", b->mesafe[k] == 1 ? "+" : b->mesafe[k] == -1 ? "-" : "*");
            }
            printf(")\n");
        }
    }
}
/* donusum T altinda: yasal mi (her bagimlilik sonraya gidiyor mu), hangi duzeyler paralel */
static int donusum_denetle(int yaz_cikti, int *paralel) {
    for (int l = 0; l < nd; l++) paralel[l] = 1;
    int yasal = 1;
    for (int x = 0; x < ne; x++) for (int y = 0; y < ne; y++) {
        if (strcmp(E[x].dizi, E[y].dizi) || (!E[x].yaz && !E[y].yaz)) continue;
        long T0[ED][ED]; memcpy(T0, T, sizeof T);
        for (int l0 = 0; l0 < nd; l0++) {              /* her ozgun bagimlilik duzeyi icin */
            Sistem B = {bnv(), NULL, 0, 0, 0};
            alan_ekle(&B, 0); alan_ekle(&B, nd);
            erisim_esit(&B, &E[x], &E[y]);
            birim_donusum(); sira_ekle(&B, l0, 1); memcpy(T, T0, sizeof T);
            if (sis_bos_mu(&B)) { free(B.s); continue; }
            for (int l = 0; l <= nd; l++) {             /* yeni sirada: l. duzeyde geriye (ya da hepsi esit) */
                Sistem S = {bnv(), NULL, 0, 0, 0};
                for (int i = 0; i < B.n; i++) sis_ekle(&S, B.s[i].a, B.s[i].esit);
                if (l < nd) {
                    for (int m = 0; m < l; m++) { long a[ES + 1] = {0}; for (int k = 0; k < nd; k++) { a[nd + k] = T[m][k]; a[k] = -T[m][k]; } sis_ekle(&S, a, 1); }
                    long a[ES + 1] = {0}; for (int k = 0; k < nd; k++) { a[nd + k] = -T[l][k]; a[k] = T[l][k]; } a[S.nv] = -1; sis_ekle(&S, a, 0);
                } else sira_ekle(&S, nd - 1, 0);
                if (!sis_bos_mu(&S)) {
                    yasal = 0;
                    if (yaz_cikti) printf("  YASAL DEGIL: %s bagimliligi (duzey %d) yeni sirada %s\n", E[x].dizi, l0 + 1, l < nd ? "geriye gidiyor" : "ayni zamana dusuyor");
                }
                free(S.s);
            }
            for (int l = 0; l < nd; l++) {              /* l. duzey bu bagimliligi tasiyor mu: once esit, l'de ileri */
                Sistem S = {bnv(), NULL, 0, 0, 0};
                for (int i = 0; i < B.n; i++) sis_ekle(&S, B.s[i].a, B.s[i].esit);
                sira_ekle(&S, l, 1);
                if (!sis_bos_mu(&S)) paralel[l] = 0;
                free(S.s);
            }
            free(B.s);
        }
    }
    return yasal;
}
static int unimodul(int n) {                            /* 2x2 ve 3x3 icin determinant +-1 */
    long d = n == 2 ? T[0][0] * T[1][1] - T[0][1] * T[1][0]
           : T[0][0] * (T[1][1] * T[2][2] - T[1][2] * T[2][1]) - T[0][1] * (T[1][0] * T[2][2] - T[1][2] * T[2][0]) + T[0][2] * (T[1][0] * T[2][1] - T[1][1] * T[2][0]);
    return d == 1 || d == -1;
}
static void matris_yaz(void) {
    printf("(");
    for (int m = 0; m < nd; m++) {
        if (m) printf(", ");
        int ilk = 1;
        for (int k = 0; k < nd; k++) {
            long c = T[m][k];
            if (!c) continue;
            if (c < 0) printf(ilk ? "-" : " - "); else if (!ilk) printf(" + ");
            if (labs(c) != 1) printf("%ld", labs(c));
            printf("%s", ad[k]); ilk = 0;
        }
        if (ilk) printf("0");
    }
    printf(")");
}


/* ================= Ders 19.14: tarama kodu uretimi ve doseme ================= */
/* T'nin tersi (unimodul oldugu icin tamsayi): Gauss-Jordan, kesirlerle */
static long Tters[ED][ED];
static int ters_al(void) {
    Kesir M[ED][2 * ED];
    for (int i = 0; i < nd; i++) for (int j = 0; j < 2 * nd; j++) M[i][j] = kes(j < nd ? T[i][j] : (j - nd == i), 1);
    for (int c = 0; c < nd; c++) {
        int r = c; while (r < nd && !M[r][c].p) r++;
        if (r == nd) return 0;
        for (int j = 0; j < 2 * nd; j++) { Kesir t = M[c][j]; M[c][j] = M[r][j]; M[r][j] = t; }
        Kesir piv = M[c][c];
        for (int j = 0; j < 2 * nd; j++) M[c][j] = carp(M[c][j], kes(piv.q, piv.p));
        for (int i = 0; i < nd; i++) {
            if (i == c || !M[i][c].p) continue;
            Kesir f = M[i][c];
            for (int j = 0; j < 2 * nd; j++) M[i][j] = topla(M[i][j], carp(kes(-f.p, f.q), M[c][j]));
        }
    }
    for (int i = 0; i < nd; i++) for (int j = 0; j < nd; j++) { if (M[i][nd + j].q != 1) return 0; Tters[i][j] = M[i][nd + j].p; }
    return 1;
}
/* yeni degiskenler: [dose(nd, varsa) | c(nd) | parametreler]; adlar */
static int nyeni, dose;
static char yad[ES][8];
static void yeni_ad(void) {
    nyeni = 0;
    if (dose) for (int k = 0; k < nd; k++) snprintf(yad[nyeni++], 8, "d%d", k + 1);
    for (int k = 0; k < nd; k++) snprintf(yad[nyeni++], 8, "c%d", k + 1);
    for (int k = 0; k < np; k++) snprintf(yad[nyeni++], 8, "%s", ad[nd + k]);
}
static int dongu_sayisi(void) { return dose ? 2 * nd : nd; }
static void ifade_yaz(FILE *o, const long *a, int n, int haric) {   /* sum a[k] v[k] + a[n]; haric: yazilmayacak degisken */
    int ilk = 1;
    for (int k = 0; k < n; k++) {
        if (k == haric || !a[k]) continue;
        if (a[k] < 0) fprintf(o, ilk ? "-" : " - "); else if (!ilk) fprintf(o, " + ");
        if (labs(a[k]) != 1) fprintf(o, "%ld * ", labs(a[k]));
        fprintf(o, "%s", yad[k]); ilk = 0;
    }
    if (a[n] || ilk) { if (a[n] < 0) fprintf(o, ilk ? "-%ld" : " - %ld", -a[n]); else fprintf(o, ilk ? "%ld" : " + %ld", a[n]); }
}
/* r satiri, S'nin geri kalanindan cikiyor mu?  S \ {r} ve r'nin degili (-r - 1 >= 0) bos mu */
static int gereksiz(const Sistem *S, int r) {
    Sistem U = {S->nv, NULL, 0, 0, 0};
    for (int i = 0; i < S->n; i++) if (i != r) sis_ekle(&U, S->s[i].a, S->s[i].esit);
    long a[ES + 1];
    for (int k = 0; k <= S->nv; k++) a[k] = -S->s[r].a[k];
    a[S->nv] -= 1;
    sis_ekle(&U, a, 0);
    int b = sis_bos_mu(&U);
    free(U.s);
    return b;
}
/* dikdortgen doseme ancak donusmus uzayda her bagimlilik mesafesinin her bileseni >= 0 ise yasal
   (donguler "tam izinli": aralarinda her sira yasal) */
static int tam_izinli(void) {
    long T0[ED][ED]; memcpy(T0, T, sizeof T);
    int iyi = 1;
    for (int x = 0; x < ne && iyi; x++) for (int y = 0; y < ne && iyi; y++) {
        if (strcmp(E[x].dizi, E[y].dizi) || (!E[x].yaz && !E[y].yaz)) continue;
        for (int l0 = 0; l0 < nd && iyi; l0++) {
            Sistem B = {bnv(), NULL, 0, 0, 0};
            alan_ekle(&B, 0); alan_ekle(&B, nd);
            erisim_esit(&B, &E[x], &E[y]);
            birim_donusum(); sira_ekle(&B, l0, 1); memcpy(T, T0, sizeof T);
            for (int m = 0; m < nd && iyi; m++) {       /* T_m(t) - T_m(s) <= -1 olabilir mi */
                Sistem S = {bnv(), NULL, 0, 0, 0};
                for (int i = 0; i < B.n; i++) sis_ekle(&S, B.s[i].a, B.s[i].esit);
                long a[ES + 1] = {0};
                for (int k = 0; k < nd; k++) { a[nd + k] = -T[m][k]; a[k] = T[m][k]; }
                a[S.nv] = -1;
                sis_ekle(&S, a, 0);
                if (!sis_bos_mu(&S)) iyi = 0;
                free(S.s);
            }
            free(B.s);
        }
    }
    return iyi;
}
static long Bs[ED];                                     /* her boyutun doseme boyu */
static void kod_uret(FILE *o, long B, const int *paralel) {
    (void)B;
    yeni_ad();
    int nv = nyeni, L = dongu_sayisi();
    Sistem S = {nv, NULL, 0, 0, 0};
    for (int r = 0; r < nk; r++) {                       /* alan kisitlari: x = Tters c */
        long a[ES + 1] = {0};
        int cb = dose ? nd : 0;
        for (int j = 0; j < nd; j++) for (int k = 0; k < nd; k++) a[cb + j] += K[r].c[k] * Tters[k][j];
        for (int k = 0; k < np; k++) a[cb + nd + k] = K[r].c[nd + k];
        a[nv] = K[r].c[sutun()];
        sis_ekle(&S, a, K[r].esit);
    }
    if (dose) for (int k = 0; k < nd; k++) {             /* B*d_k <= c_k <= B*d_k + B - 1 */
        long a[ES + 1] = {0}, Bk = Bs[k];
        a[nd + k] = 1; a[k] = -Bk; sis_ekle(&S, a, 0);
        memset(a, 0, sizeof a); a[nd + k] = -1; a[k] = Bk; a[nv] = Bk - 1; sis_ekle(&S, a, 0);
    }
    { long a[ES + 1] = {0}; for (int k = 0; k < np; k++) { memset(a, 0, sizeof a); a[L + k] = 1; a[nv] = -1; sis_ekle(&S, a, 0); } }
    Sistem D[2 * ED];                                    /* D[l]: l'den icteki degiskenler yok edilmis */
    D[L - 1] = S;
    for (int l = L - 2; l >= 0; l--) {
        Sistem U = {nv, NULL, 0, 0, 0};
        for (int i = 0; i < D[l + 1].n; i++) sis_ekle(&U, D[l + 1].s[i].a, D[l + 1].s[i].esit);
        fm_ele(&U, l + 1);
        D[l] = U;
    }
    fprintf(o, "    for (long %s = ", yad[0]);
    for (int l = 0; l < L; l++) {
        Sistem *Q = &D[l];
        int alt[64], ust[64], na = 0, nu = 0;
        for (int i = 0; i < Q->n; i++) {
            long c = Q->s[i].a[l];
            if (!c) continue;
            /* d. duzeyin disindaki sinirlar zaten dis dongulerde: yalniz bu duzeyi baglayan, gereksiz olmayanlar */
            if (gereksiz(Q, i)) continue;
            if (c > 0) alt[na++] = i; else ust[nu++] = i;
        }
        if (l) fprintf(o, "%*sfor (long %s = ", 4 * (l + 1), "", yad[l]);
        for (int t = 0; t < 2; t++) {
            int n = t ? nu : na, *ix = t ? ust : alt;
            for (int m = 0; m < n - 1; m++) fprintf(o, t ? "min(" : "max(");
            for (int m = 0; m < n; m++) {
                const long *a = Q->s[ix[m]].a; long c = a[l];
                long b[ES + 1];
                for (int k = 0; k <= nv; k++) b[k] = t ? a[k] : -a[k];   /* alt: c v >= -rest -> v >= ceil(-rest / c) */
                long bol = t ? -c : c;
                if (bol == 1) ifade_yaz(o, b, nv, l);
                else { fprintf(o, t ? "floord(" : "ceild("); ifade_yaz(o, b, nv, l); fprintf(o, ", %ld)", bol); }
                if (m) fprintf(o, ")");
                if (m < n - 1) fprintf(o, ", ");
            }
            if (!t) fprintf(o, "; %s <= ", yad[l]);
        }
        fprintf(o, "; %s++)%s\n", yad[l], paralel && paralel[dose ? l % nd : l] && (!dose || l >= nd) ? "   /* paralel */" : "");
    }
    fprintf(o, "%*s{\n", 4 * (L + 1), "");
    for (int k = 0; k < nd; k++) {                       /* orijinal indisler: x = Tters c */
        long a[ES + 1] = {0};
        for (int j = 0; j < nd; j++) a[(dose ? nd : 0) + j] = Tters[k][j];
        fprintf(o, "%*s    long %s = ", 4 * (L + 1), "", ad[k]); ifade_yaz(o, a, nv, -1); fprintf(o, ";\n");
    }
    fprintf(o, "%*s    %s\n%*s}\n", 4 * (L + 1), "", deyim, 4 * (L + 1), "");
    for (int l = 0; l < L; l++) free(D[l].s);
}

int main(int argc, char **argv) {
    if (argc < 3) { fprintf(stderr, "kullanim: poli say|ciz|ayak dosya [N]\n"); return 2; }
    oku(argv[2]);
    for (int i = 0; i < np; i++) deger[nd + i] = argc > 3 ? atol(argv[3]) : 0;
    if (!strcmp(argv[1], "say")) {
        printf("iterasyon alani (%d boyut, %d parametre), %d kisit:\n", nd, np, nk);
        for (int r = 0; r < nk; r++) { printf("  "); afin_yaz(K[r].c, sutun()); printf(K[r].esit ? " = 0\n" : " >= 0\n"); }
        long x[ED + 4], y[ED + 4]; int n = nd + 1, ek = 3, n0 = argc > 3 ? atoi(argv[3]) : 1;
        printf("  N:      ");
        for (int t = 0; t < n + ek; t++) { deger[nd] = t + n0; sayac = 0; gez(0, say_z); x[t] = t + n0; y[t] = sayac; printf("%8ld", (long)t + n0); }
        printf("\n  nokta:  ");
        for (int t = 0; t < n + ek; t++) printf("%8ld", y[t]);
        printf("\n");
        Kesir kat[ED + 2];
        polinom(x, y, n, kat);
        printf("  Ehrhart polinomu (N = %d..%d noktasindan): ", n0, n0 + n - 1); polinom_yaz(kat, n, ad[nd]); printf("\n");
        int tutar = 1;
        for (int t = n; t < n + ek; t++) {
            Kesir v = kes(0, 1), us = kes(1, 1);
            for (int k = 0; k < n; k++) { v = topla(v, carp(kat[k], us)); us = carp(us, kes(x[t], 1)); }
            if (v.q != 1 || v.p != y[t]) tutar = 0;
        }
        printf("  N = %d..%d ile sinama: %s\n", n0 + n, n0 + n + ek - 1, tutar ? "tutuyor (polinom)" : "TUTMUYOR");
    } else if (!strcmp(argv[1], "ciz")) {
        memset(tuval, '.', sizeof tuval);
        long N = deger[nd];
        gez(0, ciz_z);
        printf("    j ");
        for (int j = 0; j < N; j++) printf("%d", j % 10);
        printf("\n");
        for (int i = 0; i < N; i++) { printf("i %2d  ", i); for (int j = 0; j < N; j++) putchar(tuval[i][j]); printf("\n"); }
        printf("%d nokta; karakter, noktanin yurutme sirasindaki yeri (0-9, a-z, sonra *)\n", sira_no);
    } else if (!strcmp(argv[1], "ayak")) {
        sayac = 0; gez(0, say_z);
        printf("N = %ld: %ld iterasyon\n", deger[nd], sayac);
        for (int e = 0; e < ne; e++) {
            ae = &E[e]; ngorulen = 0;
            gez(0, ayak_z);
            qsort(gorulen, ngorulen, sizeof *gorulen, lkiyas);
            long farkli = 0;
            for (long i = 0; i < ngorulen; i++) farkli += !i || gorulen[i] != gorulen[i - 1];
            printf("  %s %s", ae->yaz ? "yaz" : "oku", ae->dizi);
            for (int d = 0; d < ae->boyut; d++) { printf("["); afin_yaz(ae->ind[d].c, ED); printf("]"); }
            printf(": %ld erisim, %ld farkli oge\n", ngorulen, farkli);
        }
    }
    else if (!strcmp(argv[1], "bos")) {                 /* alan bos mu: FM (rasyonel) ve sayma (tamsayi) */
        Sistem S = {nd + np, NULL, 0, 0, 0};
        for (int r = 0; r < nk; r++) sis_ekle(&S, K[r].c, K[r].esit);
        int fm = sis_bos_mu(&S);
        sayac = 0; gez(0, say_z);
        printf("FM: %s; N = %ld icin sayma: %ld nokta\n", fm ? "bos" : "bos degil", deger[nd], sayac);
    } else if (!strcmp(argv[1], "bag")) {
        bagimliliklar(1);
        printf("%d bagimlilik; FM toplam %ld ara satir\n", nbag, fm_satir_sayisi);
    } else if (!strcmp(argv[1], "yasal") && argc > 3) {
        const char *q = argv[3];                         /* 'a b; c d' satir satir */
        for (int m = 0; m < nd; m++) for (int k = 0; k < nd; k++) { char *son; T[m][k] = strtol(q, &son, 10); q = son; while (*q == ';' || *q == ' ') q++; }
        int par[ED];
        printf("donusum (%s", ad[0]); for (int k = 1; k < nd; k++) printf(", %s", ad[k]); printf(") -> "); matris_yaz(); printf("\n");
        int y = donusum_denetle(1, par);
        printf("  %s", y ? "yasal" : "yasal degil");
        if (y) { printf("; paralel duzeyler:"); int h = 0; for (int l = 0; l < nd; l++) if (par[l]) { printf(" %d", l + 1); h = 1; } if (!h) printf(" yok"); }
        printf("\n");
    } else if (!strcmp(argv[1], "uret") && argc > 3) {
        const char *q = argv[3];
        for (int m = 0; m < nd; m++) for (int k = 0; k < nd; k++) { char *son; T[m][k] = strtol(q, &son, 10); q = son; while (*q == ';' || *q == ' ') q++; }
        long B = argc > 4 ? atol(argv[4]) : 0;           /* tek sayi ya da boyut basina "32,128,512" */
        dose = B > 0;
        if (dose) { const char *b = argv[4]; for (int k = 0; k < nd; k++) { Bs[k] = strtol(b, (char **)&b, 10); if (*b == ',') b++; else { for (int m = k + 1; m < nd; m++) Bs[m] = Bs[k]; break; } } }
        int par[ED];
        if (!donusum_denetle(0, par)) { fprintf(stderr, "donusum yasal degil\n"); return 1; }
        if (!ters_al()) { fprintf(stderr, "donusum unimodul degil\n"); return 1; }
        if (dose && !tam_izinli()) { fprintf(stderr, "dikdortgen doseme yasal degil: donusmus uzayda negatif mesafe var\n"); return 1; }
        printf("/* poli uret: (");
        for (int k = 0; k < nd; k++) printf("%s%s", k ? ", " : "", ad[k]);
        printf(") -> "); matris_yaz();
        if (dose) { printf(", doseme"); for (int k = 0; k < nd; k++) printf("%s%ld", k ? " x " : " ", Bs[k]); }
        printf(" */\n");
        kod_uret(stdout, B, par);
    } else if (!strcmp(argv[1], "zaman")) {               /* katsayilari -1..2 olan unimodul matrisleri dene */
        int deg[] = {-1, 0, 1, 2}, n2 = nd * nd, toplam = 0, yasal_sayi = 0;
        for (long kod = 0; kod < (1L << (2 * n2)); kod++) {
            for (int t = 0; t < n2; t++) T[t / nd][t % nd] = deg[kod >> (2 * t) & 3];
            if (!unimodul(nd)) continue;
            toplam++;
            int par[ED];
            if (!donusum_denetle(0, par)) continue;
            yasal_sayi++;
            int ic = par[nd - 1], dis = par[0], agirlik = 0;
            for (int t = 0; t < n2; t++) agirlik += labs(T[t / nd][t % nd]);
            if (!ic && !dis) continue;
            printf("  "); matris_yaz(); printf("   paralel:"); for (int l = 0; l < nd; l++) if (par[l]) printf(" %d", l + 1);
            printf("   (katsayi toplami %d)\n", agirlik);
        }
        printf("%d unimodul donusumden %d tanesi yasal\n", toplam, yasal_sayi);
    }
    return 0;
}
```

</details>

