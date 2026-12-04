---
title: "14.5 DFA küçültme"
description: "Alt küme yapısının ürettiği fazla durumları bulmak: iki durumun ayırt edilemezliği bir denklik bağıntısı (Ders 6.6) ve en küçük DFA, onun denklik sınıflarının bölüm otomatı; Myhill–Nerode teoremi ve en küçük DFA'nın tekliği; Moore'un tur tur imza iyileştirmesi ve Hopcroft'un 'küçük yarıyı işle' kuralıyla O(kn log n) bölüntü iyileştirmesi, ters geçişlerle C'de; Ders 14.3'teki (a|ab)* DFA'sının 4 durumdan 3'e inmesi; 2000 rastgele DFA'da Hopcroft ve Moore sonuçlarının eşbiçimli, orijinale denk ve idempotent çıkması; 'sondan n. simge' DFA'larının hiç küçülmemesi; 800 bin durumda Hopcroft 141 ms ile Moore 458 ms, 16000 durumlu zincirde 0.5 ms ile 1.9 s."
---

Ders 14.3'te alt küme yapısı, (a|ab)* dili için **4** durumlu bir DFA üretti. Ders 14.2'de aynı dil için elle **3** durumlu bir DFA yazmıştık. Fazlalık bir hata değil: alt küme yapısı doğru ama en küçük olanı aramıyor. Bir lexer üreteci için bu fark önemli: Faz 15'te bir programlama dilinin bütün token'larını tanıyan DFA'lar binlerce durumlu olabiliyor, ve tablonun boyutu durum sayısıyla doğru orantılı. Bu ders, bir DFA'nın **en küçük** halini bulmanın yolunu, ve bu en küçük halin **tek** olduğunu gösteriyor.

---

## 1. Ayırt edilemez durumlar

İki durumu birleştirebilmemiz için onların **gelecekte** aynı davranması gerekiyor: o durumlardan hangi dizgiyle devam edilirse edilsin, ikisi de ya kabul ya red etmeli.

> $p$ ve $q$ durumları **ayırt edilemez** (indistinguishable), $p \equiv q$, eğer her $w \in \Sigma^*$ için $\delta^*(p, w) \in F \iff \delta^*(q, w) \in F$.

Ayırt edilebilirlerse, onları ayıran bir **tanık** dizgi var: birinden kabule, diğerinden redde götüren bir $w$.

$\equiv$ bir **denklik bağıntısı** (Ders 6.6): yansıyan ($p \equiv p$), simetrik, geçişken. Dolayısıyla durumları **denklik sınıflarına** bölüyor. Ve önemli bir özelliği var: **geçişlerle uyumlu**. $p \equiv q$ ise her $a$ için $\delta(p, a) \equiv \delta(q, a)$ (çünkü $\delta(p, a)$'dan $w$ ile devam etmek, $p$'den $aw$ ile devam etmek). Bu, sınıfların kendisini bir DFA'nın durumları yapabilmemizi sağlıyor: **bölüm otomatı**,

$$
[q] \xrightarrow{a} [\delta(q, a)],
$$

her sınıf bir durum, ve geçiş, sınıfın herhangi bir elemanının geçişinin sınıfı (uyumluluk sayesinde hangi elemanı seçtiğimiz önemsiz). Ders 6.6'daki "denklik sınıfları üzerinde iyi tanımlı bir işlem" fikrinin, modüler aritmetikte $[a] + [b] = [a + b]$ yazmanın ta kendisi.

Ders 14.3'teki 4 durumlu DFA'da $D_0 = \{q_0\}$ ve $D_3 = \{q_0, q_2\}$: ikisi de kabul, ikisi de `a` ile $D_1$'e, `b` ile ölü duruma gidiyor. Hiçbir dizgi onları ayıramaz: $D_0 \equiv D_3$, ve onları birleştirmek 3 durumlu DFA'yı veriyor.

### Myhill–Nerode teoremi

Küçültmenin ne kadar ileri gidebileceğini dilin kendisi belirliyor. Bir dil $L$ için iki **dizgi** $x$ ve $y$'yi, gelecekleri aynıysa denk sayalım: her $z$ için $xz \in L \iff yz \in L$. Bu da bir denklik bağıntısı, $\equiv_L$, ve sınıflarının sayısına dilin **indeksi** deniyor.

> **Myhill–Nerode teoremi** (1957–58): $L$ düzenlidir ancak ve ancak $\equiv_L$'nin sonlu sayıda sınıfı vardır. Ve $L$'yi tanıyan en küçük DFA'nın durum sayısı tam olarak bu sınıfların sayısıdır.

Bir DFA'nın her durumu, onu ulaştıran dizgilerin bir kümesi, ve aynı duruma ulaştıran iki dizginin geleceği aynı: her DFA durumu, $\equiv_L$'nin bir sınıfının **içinde**. En küçük DFA, her sınıf için tam olarak bir durum. Sonuç:

- En küçük DFA **tek**: aynı dili tanıyan iki en küçük DFA, durumlarının adları dışında aynı (eşbiçimli, isomorphic).
- İki DFA'nın aynı dili tanıyıp tanımadığını bulmanın bir yolu: ikisini küçült, eşbiçimli mi bak.
- Bir dilin düzenli **olmadığını** kanıtlamanın bir yolu: sonsuz sayıda, ikişer ikişer ayırt edilebilen dizgi bul (Ders 14.6).

Ders 14.3, Alıştırma 3'te "sondan $n$. simge" dili için tam olarak bunu yapmıştık: $\{a, b\}^n$'nin $2^n$ dizgisi ikişer ikişer ayırt edilebiliyor, yani her DFA en az $2^n$ durumlu.

---

## 2. İki algoritma

İkisi de aynı fikirden başlıyor: önce bütün durumları **iki** gruba ayır (kabul edenler, etmeyenler: ε'un ayırdığı ilk fark), sonra bir grubun içinde, aynı simgeyle **farklı gruplara** giden durumlar varsa o grubu böl. Bölünecek bir şey kalmayınca gruplar tam olarak $\equiv$'nin sınıfları. Bu bir **bölüntü iyileştirme** (partition refinement): bölüntü her adımda incelir, ve en fazla $n$ blok olabileceği için durur.

**Moore** (1956): her turda **bütün** durumların "imzasını" hesapla: kendi grubu ve her simgeyle gittiği grubun numarası. Aynı imzalı durumlar aynı yeni gruba. Grup sayısı değişmeyince dur. Tur başına $O(kn)$ (imzaları sıralamak için bir $\log$ daha), ve tur sayısı en kötü durumda $n - 2$: toplam $O(kn^2)$.

**Hopcroft** (1971): her turda her şeyi yeniden hesaplamak yerine, bölünmeye **sebep olan** bir bloğu (bir "ayırıcı", splitter) al ve yalnızca ona gelen geçişlere bak. "Hangi durumlar $a$ ile $S$'ye gidiyor?" sorusunun cevabı, $S$'nin $a$ ile **ters** geçişleri, ve her blok bu kümeyle kesişen ve kesişmeyen iki parçaya bölünüyor. Asıl fikir: bir blok $Y$, $Y_1$ ve $Y_2$'ye bölündüğünde, ikisini birden yeniden ayırıcı yapmak yerine **küçüğünü** işlemek yetiyor (büyüğünün yapacağı her ayrımı, küçüğü ile eski $Y$ birlikte zaten yapıyor). Bir durum her seferinde en fazla yarısı kadar bir bloğa geçebildiği için, en fazla $\log_2 n$ kez ayırıcı olarak işleniyor: toplam $O(kn \log n)$.

```c
/* kucult.h: tam DFA'lar ve kucultme */
#ifndef KUCULT_H
#define KUCULT_H
typedef struct {
    int n, k, bas;          /* durum sayisi, alfabe boyutu, baslangic */
    int *d;                 /* d[q * k + a]: gecis */
    unsigned char *kabul;
} DFA;

DFA  dfa_yeni(int n, int k);
void dfa_sil(DFA *m);
DFA  ulasilabilir(const DFA *m);           /* baslangictan ulasilamayan durumlari at */
DFA  hopcroft(const DFA *m);               /* O(k n log n) */
DFA  moore(const DFA *m, int *tur);        /* O(k n^2) en kotu; kac tur surdugunu yazar */
int  denk(const DFA *a, const DFA *b);     /* ayni dili mi taniyorlar? (carpim otomati) */
int  esbicimli(const DFA *a, const DFA *b);/* durum adlari disinda ayni DFA mi? */
#endif
```

```c
/* kucult.c: Hopcroft ve Moore kucultmesi, denklik ve esbicimlilik denetimi */
#include <stdlib.h>
#include <string.h>
#include "kucult.h"

DFA dfa_yeni(int n, int k) {
    DFA m = { n, k, 0, calloc((size_t)n * k, sizeof(int)), calloc((size_t)n, 1) };
    return m;
}
void dfa_sil(DFA *m) { free(m->d); free(m->kabul); }

DFA ulasilabilir(const DFA *m) {
    int *yeni = malloc(m->n * sizeof(int)), *kuyruk = malloc(m->n * sizeof(int)), bas = 0, son = 0;
    for (int q = 0; q < m->n; q++) yeni[q] = -1;
    yeni[m->bas] = son; kuyruk[son++] = m->bas;                   /* BFS (Ders 9.14) */
    while (bas < son) {
        int q = kuyruk[bas++];
        for (int a = 0; a < m->k; a++) { int r = m->d[q * m->k + a]; if (yeni[r] < 0) { yeni[r] = son; kuyruk[son++] = r; } }
    }
    DFA r = dfa_yeni(son, m->k);
    for (int i = 0; i < son; i++) {
        int q = kuyruk[i];
        r.kabul[i] = m->kabul[q];
        for (int a = 0; a < m->k; a++) r.d[i * m->k + a] = yeni[m->d[q * m->k + a]];
    }
    free(yeni); free(kuyruk);
    return r;
}

/* bolumden (her durumun sinif numarasi) bolum DFA'sini kur */
static DFA bolum(const DFA *m, const int *sinif, int s) {
    DFA r = dfa_yeni(s, m->k);
    r.bas = sinif[m->bas];
    for (int q = 0; q < m->n; q++) {
        r.kabul[sinif[q]] = m->kabul[q];
        for (int a = 0; a < m->k; a++) r.d[sinif[q] * m->k + a] = sinif[m->d[q * m->k + a]];
    }
    return r;
}

/* ---- Hopcroft: bolum iyilestirme. Bloklar 'eleman' dizisinde bitisik araliklar. ---- */
DFA hopcroft(const DFA *m) {
    int n = m->n, k = m->k;
    int *eleman = malloc(n * sizeof(int)), *yer = malloc(n * sizeof(int)), *blok = malloc(n * sizeof(int));
    int *ilk = malloc(n * sizeof(int)), *sonu = malloc(n * sizeof(int)), *isaret = calloc(n, sizeof(int));
    int *is = malloc(n * sizeof(int)), *is_icinde = calloc(n, sizeof(int)), is_n = 0;
    int *dokunulan = malloc(n * sizeof(int)), *ayirici = malloc(n * sizeof(int));
    /* ters gecisler: ters[a] icinde, her r icin r'ye a ile gelen q'lar (CSR bicimi) */
    int *ters_bas = calloc((size_t)(n + 1) * k, sizeof(int)), *ters = malloc((size_t)n * k * sizeof(int));
    for (int q = 0; q < n; q++) for (int a = 0; a < k; a++) ters_bas[a * (n + 1) + m->d[q * k + a] + 1]++;
    for (int a = 0; a < k; a++) for (int r = 0; r < n; r++) ters_bas[a * (n + 1) + r + 1] += ters_bas[a * (n + 1) + r];
    int *yaz = malloc((size_t)(n + 1) * k * sizeof(int)); memcpy(yaz, ters_bas, (size_t)(n + 1) * k * sizeof(int));
    for (int q = 0; q < n; q++) for (int a = 0; a < k; a++) { int r = m->d[q * k + a]; ters[(size_t)a * n + yaz[a * (n + 1) + r]++] = q; }
    free(yaz);

    /* baslangic bolumu: {kabul edenler}, {etmeyenler} */
    int b = 0, j = 0;
    for (int deger = 1; deger >= 0; deger--) {
        int bas = j;
        for (int q = 0; q < n; q++) if (m->kabul[q] == deger) { eleman[j] = q; yer[q] = j; blok[q] = b; j++; }
        if (j > bas) { ilk[b] = bas; sonu[b] = j; b++; }
    }
    for (int i = 0; i < b; i++) { is[is_n++] = i; is_icinde[i] = 1; }

    while (is_n) {
        int S = is[--is_n]; is_icinde[S] = 0;
        int sn = sonu[S] - ilk[S];
        memcpy(ayirici, eleman + ilk[S], sn * sizeof(int));          /* S'nin bu anki uyeleri */
        for (int a = 0; a < k; a++) {
            int dn = 0;
            for (int i = 0; i < sn; i++) {                            /* X = S'ye a ile gelenler */
                int r = ayirici[i];
                for (int t = ters_bas[a * (n + 1) + r]; t < ters_bas[a * (n + 1) + r + 1]; t++) {
                    int q = ters[(size_t)a * n + t], Y = blok[q];
                    int hedef = ilk[Y] + isaret[Y];                   /* q'yu blogunun isaretli on kismina tasi */
                    if (yer[q] >= hedef) {
                        int p = eleman[hedef];
                        eleman[hedef] = q; eleman[yer[q]] = p; yer[p] = yer[q]; yer[q] = hedef;
                        if (isaret[Y]++ == 0) dokunulan[dn++] = Y;
                    }
                }
            }
            for (int i = 0; i < dn; i++) {                            /* dokunulan her blogu ikiye bol */
                int Y = dokunulan[i], mi = isaret[Y], boy = sonu[Y] - ilk[Y];
                isaret[Y] = 0;
                if (mi == boy) continue;                              /* tamami isaretli: bolunme yok */
                int Z = b++;                                          /* isaretli kisim yeni blok Z olur */
                ilk[Z] = ilk[Y]; sonu[Z] = ilk[Y] + mi; ilk[Y] += mi;
                for (int t = ilk[Z]; t < sonu[Z]; t++) blok[eleman[t]] = Z;
                if (is_icinde[Y]) { is[is_n++] = Z; is_icinde[Z] = 1; }           /* Y bekliyorsa ikisi de */
                else { int kucuk = (sonu[Z] - ilk[Z] <= sonu[Y] - ilk[Y]) ? Z : Y;  /* degilse kucugu yeter */
                       is[is_n++] = kucuk; is_icinde[kucuk] = 1; }
            }
        }
    }
    DFA r = bolum(m, blok, b);
    free(eleman); free(yer); free(blok); free(ilk); free(sonu); free(isaret); free(is); free(is_icinde);
    free(dokunulan); free(ayirici); free(ters_bas); free(ters);
    return r;
}

/* ---- Moore: imza iyilestirme. Her turda sinif(q) <- (sinif(q), sinif(d(q,0)), ..., sinif(d(q,k-1))) ---- */
static int k_g; static const int *imza_g;
static int imza_kars(const void *x, const void *y) {
    const int *a = imza_g + *(const int *)x * (k_g + 1), *b = imza_g + *(const int *)y * (k_g + 1);
    for (int i = 0; i <= k_g; i++) if (a[i] != b[i]) return a[i] < b[i] ? -1 : 1;
    return 0;
}
DFA moore(const DFA *m, int *tur) {
    int n = m->n, k = m->k, s = 0;
    int *sinif = malloc(n * sizeof(int)), *imza = malloc((size_t)n * (k + 1) * sizeof(int)), *sira = malloc(n * sizeof(int));
    for (int q = 0; q < n; q++) sinif[q] = m->kabul[q];
    s = 2; *tur = 0;
    for (;;) {
        (*tur)++;
        for (int q = 0; q < n; q++) {
            imza[(size_t)q * (k + 1)] = sinif[q];
            for (int a = 0; a < k; a++) imza[(size_t)q * (k + 1) + 1 + a] = sinif[m->d[q * k + a]];
            sira[q] = q;
        }
        k_g = k; imza_g = imza;
        qsort(sira, n, sizeof(int), imza_kars);
        int yeni_s = 0;
        for (int i = 0; i < n; i++) {
            if (i > 0 && imza_kars(&sira[i - 1], &sira[i])) yeni_s++;
            sinif[sira[i]] = yeni_s;
        }
        yeni_s++;
        if (yeni_s == s) break;                                     /* sinif sayisi degismedi: sabit nokta */
        s = yeni_s;
    }
    DFA r = bolum(m, sinif, s);
    free(sinif); free(imza); free(sira);
    return r;
}

/* ---- denklik: carpim otomatinda, kabul durumlari farkli bir cifte ulasilabiliyor mu? ---- */
int denk(const DFA *a, const DFA *b) {
    long N = (long)a->n * b->n;
    unsigned char *gor = calloc(N, 1); long *kuyruk = malloc(N * sizeof(long)), bas = 0, son = 0;
    kuyruk[son++] = (long)a->bas * b->n + b->bas; gor[kuyruk[0]] = 1;
    int sonuc = 1;
    while (bas < son) {
        long c = kuyruk[bas++]; int p = c / b->n, q = c % b->n;
        if (a->kabul[p] != b->kabul[q]) { sonuc = 0; break; }
        for (int x = 0; x < a->k; x++) {
            long y = (long)a->d[p * a->k + x] * b->n + b->d[q * b->k + x];
            if (!gor[y]) { gor[y] = 1; kuyruk[son++] = y; }
        }
    }
    free(gor); free(kuyruk);
    return sonuc;
}

/* ---- esbicimlilik: iki baslangictan ayni anda BFS, durumlari birebir esle ---- */
int esbicimli(const DFA *a, const DFA *b) {
    if (a->n != b->n || a->k != b->k) return 0;
    int *es = malloc(a->n * sizeof(int)), *kuyruk = malloc(a->n * sizeof(int)), bas = 0, son = 0, sonuc = 1;
    for (int i = 0; i < a->n; i++) es[i] = -1;
    es[a->bas] = b->bas; kuyruk[son++] = a->bas;
    while (bas < son && sonuc) {
        int p = kuyruk[bas++], q = es[p];
        if (a->kabul[p] != b->kabul[q]) sonuc = 0;
        for (int x = 0; x < a->k && sonuc; x++) {
            int p2 = a->d[p * a->k + x], q2 = b->d[q * b->k + x];
            if (es[p2] < 0) { es[p2] = q2; kuyruk[son++] = p2; }
            else if (es[p2] != q2) sonuc = 0;
        }
    }
    free(es); free(kuyruk);
    return sonuc && son == a->n;
}
```

Uygulamanın ayrıntıları:

- **Bloklar bitişik aralıklar.** Bütün durumlar tek bir `eleman` dizisinde, her blok `[ilk, sonu)` aralığı. Bir bloğu bölmek, işaretli elemanları aralığın başına **yer değiştirerek** toplamak ve aralığı ikiye ayırmak: hiç bellek ayırmadan, $O(\text{işaretli eleman sayısı})$. `yer[q]`, $q$'nun dizideki konumu.
- **Ters geçişler** CSR biçiminde (Ders 8.19'daki sıkıştırılmış satır), bir kez hesaplanıyor: `ters_bas[a][r]` ile `ters_bas[a][r+1]` arası, $a$ ile $r$'ye gelen durumlar.
- **İş listesi.** `is_icinde[Y]`, Y'nin zaten bekleyip beklemediği. Y bekliyorsa ve bölündüyse, iki parçası da beklemeli (Y'nin numarası bir parçada kalıyor, diğer parça yeni bir numara alıp listeye ekleniyor). Beklemiyorsa yalnızca küçük parça ekleniyor: algoritmanın $\log n$'inin kaynağı.

Moore'un uygulaması kısa: imzaları bir diziye yazıp `qsort` ile sırala, ardışık eşit imzalara aynı numarayı ver. Kontrol için yanında iki fonksiyon daha: `denk` (iki DFA'yı **çarpım otomatında** aynı anda çalıştırıp kabul kararlarının ayrıldığı bir durum çiftine ulaşılabiliyor mu diye BFS ile bakıyor) ve `esbicimli` (iki DFA'yı başlangıçlarından aynı anda gezip durumları birebir eşliyor).

---

## 3. Sonuçlar

Ders 14.3'ün DFA'sı:

```c
/* ornek.c: Ders 14.3'teki (a|ab)* DFA'si (4 durum) ve "sondan uc" DFA'si (8 durum) */
#include <stdio.h>
#include "kucult.h"
static void yaz(const char *ad, const DFA *m) {
    printf("%s: %d durum\n", ad, m->n);
    for (int q = 0; q < m->n; q++) printf("  %s%d%s  a->%d  b->%d\n", q == m->bas ? "->" : "  ", q, m->kabul[q] ? "*" : " ", m->d[q * 2], m->d[q * 2 + 1]);
}
int main(void) {
    DFA m = dfa_yeni(4, 2);           /* D0={q0}*, D1={q0,q1}*, D2={} olu, D3={q0,q2}* */
    int g[4][2] = { {1, 2}, {1, 3}, {2, 2}, {1, 2} };
    for (int q = 0; q < 4; q++) { m.d[q * 2] = g[q][0]; m.d[q * 2 + 1] = g[q][1]; m.kabul[q] = q != 2; }
    yaz("alt kume yapisinin urettigi", &m);
    DFA h = hopcroft(&m);
    yaz("Hopcroft", &h);
    printf("denk: %d\n", denk(&m, &h));
}
```

```
$ clang -std=c11 -Wall -Wextra -O2 kucult.c ornek.c -o ornek && ./ornek
alt kume yapisinin urettigi: 4 durum
  ->0*  a->1  b->2
    1*  a->1  b->3
    2   a->2  b->2
    3*  a->1  b->2
Hopcroft: 3 durum
    0*  a->0  b->2
    1   a->1  b->1
  ->2*  a->0  b->1
denk: 1
```

4 durum 3'e indi: eski $0$ ve $3$ (yeni $2$) birleşti. Sonuç, Ders 14.2'de elle yazdığımız DFA'nın aynısı: başlangıç ($q_0$, yeni 2), "az önce `a` okudum" ($q_1$, yeni 0), ölü durum (yeni 1). Myhill–Nerode'a göre bu dil için 3'ten küçük bir DFA yok.

Şimdi iki algoritmayı rastgele DFA'larda birbirine karşı sınayalım: her rastgele DFA için Hopcroft sonucu (1) orijinale **denk** olmalı, (2) Moore sonucuyla **eşbiçimli** olmalı (en küçük DFA tek), ve (3) yeniden küçültülünce değişmemeli. Ardından iki algoritmanın hızı:

```c
/* sina.c: rastgele DFA'larda Hopcroft ile Moore'u birbirine ve orijinale karsi sina; sonra hiz */
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include "kucult.h"

static unsigned long long durum = 88172645463325252ull;
static unsigned rastgele(void) { durum ^= durum << 13; durum ^= durum >> 7; durum ^= durum << 17; return (unsigned)(durum >> 11); }
static DFA rastgele_dfa(int n, int k, int kabul_yuzde) {
    DFA m = dfa_yeni(n, k);
    for (int q = 0; q < n; q++) {
        m.kabul[q] = (int)(rastgele() % 100) < kabul_yuzde;
        for (int a = 0; a < k; a++) m.d[q * k + a] = rastgele() % n;
    }
    return m;
}
static DFA zincir(int n) {             /* q_i --a--> q_{i+1}, son durum kabul; b her yerden 0'a */
    DFA m = dfa_yeni(n, 2);
    for (int q = 0; q < n; q++) { m.d[q * 2] = q + 1 < n ? q + 1 : q; m.d[q * 2 + 1] = 0; }
    m.kabul[n - 1] = 1;
    return m;
}
static DFA sondan(int n) {             /* durum = son n simge (bit), kabul: sondan n. simge 'a' (bit 0) */
    int N = 1 << n; DFA m = dfa_yeni(N, 2);
    for (int s = 0; s < N; s++) { m.d[s * 2] = (s << 1) & (N - 1); m.d[s * 2 + 1] = ((s << 1) | 1) & (N - 1); }
    for (int s = 0; s < N; s++) m.kabul[s] = !(s >> (n - 1) & 1);
    m.bas = N - 1;                     /* baslangic: "henuz okunmayanlar b gibi" */
    return m;
}
static double ms(clock_t a, clock_t b) { return (double)(b - a) * 1000.0 / CLOCKS_PER_SEC; }

int main(void) {
    int dogru = 0, toplam = 0, tur;
    long once = 0, sonra = 0;
    for (int i = 0; i < 2000; i++) {
        int n = 2 + rastgele() % 60, k = 1 + rastgele() % 3;
        DFA m0 = rastgele_dfa(n, k, 1 + rastgele() % 99), m = ulasilabilir(&m0);
        DFA h = hopcroft(&m), mo = moore(&m, &tur), hh = hopcroft(&h);
        toplam++;
        dogru += denk(&m, &h) && esbicimli(&h, &mo) && hh.n == h.n;
        once += m.n; sonra += h.n;
        dfa_sil(&m0); dfa_sil(&m); dfa_sil(&h); dfa_sil(&mo); dfa_sil(&hh);
    }
    printf("2000 rastgele DFA: %d/%d dogru (orijinale denk, Hopcroft = Moore, tekrar kucultunce degismiyor)\n", dogru, toplam);
    printf("  ortalama durum: %.1f -> %.1f\n", (double)once / toplam, (double)sonra / toplam);
    for (int n = 3; n <= 12; n += 3) {
        DFA m = sondan(n), h = hopcroft(&m);
        printf("sondan %2d. simge: %5d durum -> %5d (kucultulemiyor)\n", n, m.n, h.n);
        dfa_sil(&m); dfa_sil(&h);
    }
    printf("\n%-26s %9s %12s %12s %8s\n", "DFA", "durum", "Hopcroft ms", "Moore ms", "Moore tur");
    int boylar[] = { 100000, 1000000 };
    for (int i = 0; i < 2; i++) {
        DFA m0 = rastgele_dfa(boylar[i], 2, 50), m = ulasilabilir(&m0); dfa_sil(&m0);
        clock_t t0 = clock(); DFA h = hopcroft(&m); clock_t t1 = clock(); DFA mo = moore(&m, &tur); clock_t t2 = clock();
        printf("%-26s %9d %12.1f %12.1f %8d   -> %d durum, esbicimli: %d\n", "rastgele (k=2)", m.n, ms(t0, t1), ms(t1, t2), tur, h.n, esbicimli(&h, &mo));
        dfa_sil(&m); dfa_sil(&h); dfa_sil(&mo);
    }
    int zboy[] = { 1000, 4000, 16000 };
    for (int i = 0; i < 3; i++) {
        DFA m = zincir(zboy[i]);
        clock_t t0 = clock(); DFA h = hopcroft(&m); clock_t t1 = clock(); DFA mo = moore(&m, &tur); clock_t t2 = clock();
        printf("%-26s %9d %12.1f %12.1f %8d   -> %d durum, esbicimli: %d\n", "zincir", m.n, ms(t0, t1), ms(t1, t2), tur, h.n, esbicimli(&h, &mo));
        dfa_sil(&m); dfa_sil(&h); dfa_sil(&mo);
    }
}
```

```
$ clang -std=c11 -Wall -O2 kucult.c sina.c -o sina && ./sina
2000 rastgele DFA: 2000/2000 dogru (orijinale denk, Hopcroft = Moore, tekrar kucultunce degismiyor)
  ortalama durum: 19.9 -> 18.2
sondan  3. simge:     8 durum ->     8 (kucultulemiyor)
sondan  6. simge:    64 durum ->    64 (kucultulemiyor)
sondan  9. simge:   512 durum ->   512 (kucultulemiyor)
sondan 12. simge:  4096 durum ->  4096 (kucultulemiyor)

DFA                            durum  Hopcroft ms     Moore ms Moore tur
rastgele (k=2)                 79642          8.9         48.2        6   -> 79642 durum, esbicimli: 1
rastgele (k=2)                796363        140.6        457.5        6   -> 796362 durum, esbicimli: 1
zincir                          1000          0.1          6.8      999   -> 1000 durum, esbicimli: 1
zincir                          4000          0.1        109.2     3999   -> 4000 durum, esbicimli: 1
zincir                         16000          0.5       1938.2    15999   -> 16000 durum, esbicimli: 1
```

(Apple M2. Program ASan ve UBSan altında da aynı sonuçları verdi.)

- **2000/2000 doğru.** Rastgele DFA'lar (2–60 durum, 1–3 simge, rastgele kabul oranı) üzerinde iki algoritma her seferinde aynı en küçük DFA'yı buldu, sonuç orijinale denk çıktı, ve küçültme idempotent: ikinci kez uygulanınca bir şey değişmiyor. Myhill–Nerode'un "en küçük DFA tek" sonucunun deneysel bir doğrulaması.
- **"Sondan $n$." DFA'ları hiç küçülmüyor.** Ders 14.3, Alıştırma 3'teki kanıtın sayısal karşılığı: $2^n$ durumun her biri gerçekten gerekli.
- **Rastgele DFA'lar neredeyse en küçük.** 800 bin durumlu rastgele bir DFA'dan yalnızca 1 durum düştü, ve Moore 6 turda bitti: rastgele geçişler durumları çok hızlı ayırt ediyor. Gerçek DFA'lar (alt küme yapısından gelenler, lexer'lar) çok daha yapılı, ve küçültme onlarda belirgin kazanç sağlıyor.
- **Zincir, Moore'un en kötü durumu.** $q_0 \xrightarrow{a} q_1 \xrightarrow{a} \cdots \xrightarrow{a} q_{n-1}$ (yalnızca sonuncusu kabul): $q_i$'yi $q_{i+1}$'den ayıran en kısa tanık $a^{n-1-i}$, yani ayrım bilgisi her turda **bir** adım geriye yayılıyor ve Moore tam $n - 1$ tur sürüyor. 16 000 durumda 1.9 saniye, ve süre $n$'nin karesiyle büyüyor (4 kat $n$, ~17 kat süre). Hopcroft aynı DFA'yı yarım milisaniyede küçültüyor: ayrımlar yalnızca ilgili ters geçişler boyunca yayılıyor.

---

## 4. Lexer'larda

Bir lexer üreteci DFA'yı **bir kez**, derleme anında üretiyor, ve tablonun boyutu derleyicinin ikili dosyasına giriyor. Ders 14.2'deki karakter sınıfları, alfabe boyutunu küçültmenin bir yoluydu. Küçültme, durum sayısını küçültmenin yolu. İkisinin birleşimi, tabloyu kat kat küçültüyor:

- `flex`, alt küme yapısından sonra her zaman bir küçültme adımı uyguluyor.
- Durum ve karakter sınıfı denklikleri **aynı fikir**: durumlar için "gelecekleri aynı", karakterler için "her durumda aynı geçişi yapıyorlar". İkisi de bir denklik bağıntısının sınıflarına bölmek, ve Hopcroft benzeri bir bölüntü iyileştirmesiyle bulunabiliyor.

Bölüntü iyileştirme, otomatların dışında da karşımıza çıkacak: Ders 16'daki **global değer numaralandırma** (iki ifadenin her zaman aynı değeri hesapladığını bulmak) ve programların **eşbiçimlilik** testleri aynı tekniği kullanıyor.

---

## Alıştırmalar

**1** – Ders 14.2'deki tamsayı sabiti DFA'sını `kucult.c` ile küçült (16 durum, 11 karakter sınıfı; ölü durumu da tabloya ekle). Kaç durum kalıyor? Hangi durumlar birleşti? Bu, kuralları elle yazarken fark etmediğimiz bir fazlalık mı?

**2** – Ders 14.4'teki regex motorunun NFA'sını Ders 14.3'teki alt küme yapısıyla DFA'ya, sonra Hopcroft ile en küçük DFA'ya çevir. `(a|b)*abb` ifadesi için her aşamadaki durum sayısı ne? (Klasik Dragon Book örneği: en küçük DFA 4 durum.)

**3** – İki düzenli ifadenin aynı dili tanıyıp tanımadığını bulan bir program yaz: ikisini DFA'ya çevir, küçült, `esbicimli` ile karşılaştır. Ders 14.4, Alıştırma 5'teki `(aa*b)*(ε|aa*)` ile `(a|ab)*`'ın denk olduğunu böyle doğrula.

**4** – Hopcroft'ta "bölünen blok iş listesinde değilse yalnızca küçük parçayı ekle" kuralını "her zaman iki parçayı da ekle" ile değiştir. Sonuç hâlâ doğru mu? Zincir DFA'sında süre ne oluyor? Rastgele DFA'larda?

**5** – Tümleyen ve kesişim: iki DFA'nın tanıdığı dillerin **kesişimini** tanıyan bir DFA'yı çarpım yapısıyla kur ($(p, q)$ durumları, $(p, q) \in F$ ancak ve ancak $p \in F_1$ ve $q \in F_2$). `denk` fonksiyonu bu yapının hangi özel halini kullanıyor? $L_1 \subseteq L_2$'yi nasıl denetlersin?

<details>
<summary>Cevaplar</summary>

**1** – Denediğimizde: 16 durum (ölü durum dahil), 16'sı da ulaşılabilir, ve Hopcroft **16** durum buldu: DFA zaten en küçük. Akla gelen adaylar gerçekten ayırt edilebilir: `EK_Ul` ile `EK_UL` (biri `l`, diğeri `L` kabul ediyor), `SEKIZ` ile `ONLUK` (`8`), `EK_l` ile `EK_L` (`l` ya da `L`). Küçültme, dikkatle elle tasarlanmış DFA'larda genelde bir şey bulmuyor; asıl kazanç, makinenin (alt küme yapısının) ürettiği DFA'larda.

**2** – Bizim motorumuzla: Thompson NFA'sı 8 durum (2'si `BOL`), alt küme yapısı **4** durum, Hopcroft 4 durum: küçültecek bir şey kalmadı. Dragon Book'un 3.7.1 örneğinde alt küme yapısı **5** durum (A..E) veriyor ve küçültme A ile C'yi birleştiriyor. Fark NFA'dan geliyor: kitabın Thompson yapısı her işlem için yeni giriş ve çıkış durumları ve daha fazla ε-geçişi ekliyor, bizimki ise yamalar sayesinde yalnızca `BOL` durumları ekliyor. Daha az ε-geçişi, daha az "aynı davranan ama farklı küme" demek. Aynı şey `(a|ab)*` için de geçerli: bizim NFA'mızdan alt küme yapısı doğrudan 3 durum veriyor, Ders 14.3'teki elle yazdığımız NFA'dan 4.

**3** – Denediğimizde `(aa*b)*(|aa*)` (11 durumlu bir NFA) ve `(a|ab)*` ikisi de 3 durumlu en küçük DFA'ya iniyor, ve iki sonuç eşbiçimli. Motorumuzda ε için boş alternatif (`(|aa*)`) yazmak gerekiyor; `ardisik`'in boş durumu bunu destekliyor. Bu yöntem, düzenli ifadelerin denkliği probleminin karar verilebilir olduğunun yapıcı bir kanıtı (ama DFA'ya çevirme üstel olabildiği için genel olarak pahalı: problem PSPACE-tam).

**4** – Sonuç doğru kalır (fazladan ayırıcı işlemek yanlış bir bölünme yaratmaz, yalnızca gereksiz iş yapar). Zincir DFA'sında her bölünme bir eleman ayırıyor ve her iki parçayı eklemek, büyük parçanın tekrar tekrar işlenmesi demek: süre $O(n^2)$'ye çıkar. Rastgele DFA'larda fark daha küçük. Hopcroft'un $\log n$'i tamamen bu kuraldan geliyor.

**5** – Çarpım: $\delta((p, q), a) = (\delta_1(p, a), \delta_2(q, a))$. `denk`, çarpımda "kabul kararları **farklı**" olan bir duruma ulaşılabiliyor mu diye bakıyor: bu, simetrik farkın ($L_1 \triangle L_2$) boş olup olmadığını denetlemek. $L_1 \subseteq L_2$ ise $L_1 \cap \overline{L_2} = \emptyset$ demek: çarpımda "$p \in F_1$ ve $q \notin F_2$" olan bir duruma ulaşılamamalı.

</details>

---

## Kaynaklar

- John Hopcroft, "An n log n Algorithm for Minimizing States in a Finite Automaton", *Theory of Machines and Computations*, Academic Press, 1971.
- Edward F. Moore, "Gedanken-Experiments on Sequential Machines", *Automata Studies*, Princeton, 1956.
- Anil Nerode, "Linear Automaton Transformations", *Proceedings of the AMS*, 9(4), 1958; John Myhill, "Finite automata and the representation of events", WADD TR-57-624, 1957.
- Hopcroft, Motwani, Ullman, *Introduction to Automata Theory, Languages, and Computation* (3. baskı), Bölüm 4.4 ("Equivalence and Minimization of Automata").
- Antti Valmari, "Fast brief practical DFA minimization", *Information Processing Letters*, 112(6), 2012 (bitişik aralıklı blok gösterimi).

**Sıradaki ders:** Düzenli olmayan diller. Pompalama önsavı, ve parantez dengesinin neden hiçbir düzenli ifadeyle tanınamadığı.
