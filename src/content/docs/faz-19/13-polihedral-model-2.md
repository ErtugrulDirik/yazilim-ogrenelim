---
title: "19.13 Polihedral model 2"
description: "Bağımlılıkları çokyüzlü olarak yazmak: kaynak ve hedef iterasyonları, erişim eşitliği ve sözlüksel öncelik düzeylere bölünerek; Fourier–Motzkin eliminasyonu, eşitliklerle yerine koyma, tamsayı sıkılaştırması ve rasyonel/tamsayı farkı (Omega testinin karanlık gölgesi); bir bağımlılık çokyüzlüsünden mesafe vektörünü çıkarmak; afin zamanlamalar ve yasallığın bir 'ihlal çokyüzlüsünün' boşluğuna indirgenmesi; hangi döngünün paralel olduğunu bulmak; Gauss–Seidel taramasında döngü değiştirmenin yasal ama paralelliksiz, (i + j, j) kaydırmasının iç döngüyü paralel yapması; (1, −1) bağımlılığında değiştirmenin yasadışılığı; küçük katsayılı 72 unimodüler dönüşüm arasında yasal ve paralel olanları arayan bir zamanlayıcı; Feautrier ve Pluto."
---

Ders 19.12 bir döngü yuvasını üç nesneye indirdi: iterasyon alanı, erişim fonksiyonları, zamanlama. Bu ders dördüncü nesneyi ekliyor: **bağımlılıklar**. Bir dönüşüm (yeni bir zamanlama) ancak bağımlılıkları koruyorsa yasal: bir değeri yazan iterasyon, onu okuyan iterasyondan önce çalışmaya devam etmeli. Faz 16'nın bağımlılık analizi (Ders 16.18) bunu mesafe vektörleri ve GCD testiyle yapıyordu; burada aynı soruyu kesin bir geometri problemi olarak soruyoruz ve tek bir araçla cevaplıyoruz: bir doğrusal eşitsizlik sisteminin çözümü var mı?

---

## 1. Bağımlılık çokyüzlüsü

Gauss–Seidel tarzı bir tarama:

```text
# gs.dongu: Gauss-Seidel benzeri iki boyutlu tarama
parametre N
dongu i 1 N-1
dongu j 1 N-1
yaz A[i][j]  oku A[i-1][j]  oku A[i][j-1]
```

`A[i][j]`'ye (*i*, *j*) iterasyonunda yazılan değer, (*i* + 1, *j*) iterasyonunda `A[i-1][j]` olarak okunuyor. Genel olarak: bir yazma erişimi *W* ile bir okuma erişimi *R* arasında, ancak ve ancak şu koşulları sağlayan bir (*s*, *t*) çifti varsa bir **akış bağımlılığı** (read after write, RAW) var:

- *s* ∈ *D* ve *t* ∈ *D* (ikisi de gerçek iterasyonlar),
- *W*(*s*) = *R*(*t*) (aynı öğeye dokunuyorlar),
- *s* ≺ *t* (yazma okumadan önce).

İlk iki koşul doğrusal eşitsizlikler ve eşitlikler. Üçüncüsü, sözlüksel öncelik, doğrusal değil (bir "veya"), ama **düzeylere** bölünebiliyor: *s* ≺ *t* ancak ve ancak bir *l* için *s*₁ = *t*₁, ..., *s*ₗ₋₁ = *t*ₗ₋₁ ve *s*ₗ < *t*ₗ. Her düzey ayrı bir çokyüzlü: **bağımlılık çokyüzlüsü**. Boş değilse, o düzeyde bir bağımlılık var ve *l*. döngü onu **taşıyor**. Okuma-yazma sırası tersse **karşıt** (write after read, WAR), iki yazma arasındaysa **çıktı** (write after write, WAW) bağımlılığı; aynı yöntemle.

`poli bag` her erişim çifti ve her düzey için bu çokyüzlüyü kuruyor. Değişkenler (*s*, *t*, *N*); iterasyon alanı iki kez (biri *s*, biri *t* için) kopyalanıyor:

```c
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
```

Geriye bu çokyüzlülerin **boş olup olmadığını** sormak kalıyor.

## 2. Fourier–Motzkin eliminasyonu

Bir doğrusal eşitsizlik sisteminden bir değişkeni **yok etmek** (eliminate): *x*'i içermeyen ama *x* için bir çözüm olduğunda ve ancak o zaman sağlanan bir sistem bulmak. Fourier'nin (1826) ve Motzkin'in (1936) yöntemi, Gauss eliminasyonunun (Ders 6.26) eşitsizlikler için hali. *x*'in katsayısına göre satırları üç kümeye ayır:

- *x*'in katsayısı pozitif olanlar: *x* için alt sınırlar, *a* · *x* ≥ *L*;
- negatif olanlar: üst sınırlar, *b* · *x* ≤ *U*;
- sıfır olanlar: *x*'ten bağımsız.

Bir *x* ancak ve ancak her alt sınır her üst sınırdan küçükse var: her (alt, üst) çifti için *b* · *L* ≤ *a* · *U*. Yeni sistem, *x*'ten bağımsız satırlar artı bu çiftlerin bütün birleşimleri. Bütün değişkenler yok edilince geriye yalnızca sabitler kalıyor; içlerinde "−3 ≥ 0" gibi yanlış bir satır varsa sistem boş.

```c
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
```

Üç ayrıntı önemli:

**Eşitlikler.** Bir satır eşitlikse (*a* · *x* + ... = 0), onu iki eşitsizliğe bölmek yerine *x*'i ondan çözüp öteki satırlara yerine koymak daha iyi: satır sayısı artmıyor. Erişim eşitlikleri (*W*(*s*) = *R*(*t*)) bu yolla hemen *s* ya da *t* değişkenlerinden birini siliyor.

**Tamsayı sıkılaştırması.** Her satır katsayılarının EBOB'una bölünüyor. Bir eşitsizlik 2*x* − 1 ≥ 0 ise *x* ≥ 1/2; tamsayılarda *x* ≥ 1. Bölmede sabitin **tabanını** almak (⌊−1/2⌋ = −1, yani *x* − 1 ≥ 0) bunu kendiliğinden yapıyor. Bir eşitlikte EBOB sabiti bölmüyorsa (2*x* = 1) sistem tamsayılarda boş. `A[2*i]` yazıp `A[2*i+1]` okuyan bir döngüde bağımlılık bu satırla, ilk adımda reddediliyor: Faz 16'daki **GCD testi** burada kendiliğinden çıkıyor. (Bu dersin ilk sürümünde EBOB döngüsü 0 ile başlayan bir yardımcı fonksiyon kullanıyordu ve `ebob(0, 0)` 1 döndürüyordu; ilk katsayı sıfır olan her satırın EBOB'u 1 çıkıyor, sıkılaştırma ve GCD testi sessizce kapanıyordu. `A[2*i] = A[4*j + 1]` örneği, alıştırma 2, var olmayan iki karşıt bağımlılık bildirince hata bulundu. Bağımlılık analizinde böyle bir hata **güvenli** taraftadır, fazladan bağımlılık üretir; ama bir dönüşümü gereksiz yere yasaklar.)

**Patlama.** *p* alt ve *q* üst sınır varsa yeni sistemde *p* · *q* satır var; her eliminasyon satır sayısının karesini alabiliyor ve *n* değişkende sonuç iki katlı üstel. Tekrar eden satırları atmak çok yardımcı oluyor; burada çözülen sistemler (6–9 değişken) birkaç yüz ara satır üretiyor. Daha büyük sistemler için gereksiz satırları doğrusal programlamayla atan sürümler (Chernikov, Imbert) ya da simpleks tabanlı yöntemler (Ders 19.15) kullanılıyor.

**Rasyonel ve tamsayı.** FM, sistemi **rasyonel** sayılarda çözüyor. Rasyonel bir çözüm olup tamsayı çözümü olmayan bir sistem için FM "boş değil" diyebilir: 2 ≤ 3*y* − 2*x* ≤ 2 ve 0 ≤ *x* ≤ 1 gibi sistemlerde ince bir kayma çokyüzlüsü tamsayı noktalarının arasından geçiyor. Bu durumda `poli` var olmayan bir bağımlılık bildirir. Sonuç **güvenli**: fazladan bir bağımlılık, bir dönüşümün gereksiz yere reddedilmesine yol açar ama yanlış kod üretmez. Pugh'un **Omega testi** (1991), FM'i tamsayılar için kesinleştiriyor: her eliminasyonda gerçek gölgenin yanında bir **karanlık gölge** (yalnızca tamsayı çözümü kesin olan bölge) hesaplıyor ve ikisi farklıysa aradaki ince şeritleri tek tek deniyor.

```text
$ ./poli bag ucgen.dongu
  akis (RAW)   A[i][j] -> A[i][j - 1]   duzey 2 (j), mesafe (0, 1)
1 bagimlilik; FM toplam 136 ara satir
$ ./poli bag gs.dongu
  akis (RAW)   A[i][j] -> A[i - 1][j]   duzey 1 (i), mesafe (1, 0)
  akis (RAW)   A[i][j] -> A[i][j - 1]   duzey 2 (j), mesafe (0, 1)
2 bagimlilik; FM toplam 256 ara satir
$ ./poli bag matcarp.dongu
  cikti (WAW)  C[i][j] -> C[i][j]   duzey 3 (k), mesafe (0, 0, +)
  akis (RAW)   C[i][j] -> C[i][j]   duzey 3 (k), mesafe (0, 0, +)
  karsit (WAR) C[i][j] -> C[i][j]   duzey 3 (k), mesafe (0, 0, +)
3 bagimlilik; FM toplam 705 ara satir
```

## 3. Mesafe vektörleri

Bir bağımlılık çokyüzlüsünden **mesafe** *d* = *t* − *s*'yi çıkarmak için yeni değişkenler ekleyip (*d*ₖ = *t*ₖ − *s*ₖ) diğer bütün değişkenleri FM ile yok etmek yeterli; kalan sistem *d*ₖ'nin aralığını veriyor. Aralık tek bir sayıysa mesafe sabit (**düzgün** bağımlılık); değilse yalnızca işareti biliniyor:

```c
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
```

Matris çarpımında `C[i][j]`'nin üç bağımlılığı da (0, 0, +): aynı (*i*, *j*) için *k* ilerledikçe; mesafe *k* yönünde 1'den *N* − 1'e kadar değişiyor, yalnızca pozitif olduğu biliniyor. Bu, bir **indirgeme** (reduction): `C[i][j] += ...`'nin bütün güncellemeleri aynı hücreye. *i* ve *j* döngüleri hiçbir bağımlılık taşımıyor: paralel.

## 4. Zamanlamalar ve yasallık

Bir **afin zamanlama** her iterasyona bir "zaman" vektörü atıyor: θ(**x**) = *T* **x**. *T* = *I* orijinal sıra. *T* unimodülerse (tamsayı ve determinantı ±1, Ders 6.28) dönüşüm tamsayı noktalarını tamsayı noktalarına birebir götürüyor ve yeni iterasyonlar yeni bir döngü yuvasıyla taranabiliyor (Ders 19.14). Döngü değiştirme, ters çevirme ve kaydırma (skewing) hepsi unimodüler:

$$
\underbrace{\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}}_{\text{değiştirme}} \qquad
\underbrace{\begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix}}_{\text{ters çevirme}} \qquad
\underbrace{\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}}_{\text{kaydırma}}
$$

ve çarpımları da öyle: dönüşümleri bileştirmek, matrisleri çarpmak.

*T* ancak ve ancak her bağımlılık (*s*, *t*) için *T* *t* ≻ *T* *s* ise **yasal**: yeni sırada da kaynak hedeften önce. Bunu denetlemek için **ihlal çokyüzlüsü** kuruluyor: bağımlılık çokyüzlüsü artı "yeni sırada *t*, *s*'den önce ya da aynı anda". Sözlüksel ters sıra yine düzeylere bölünüyor; her biri bir FM boşluk testi. Hepsi boşsa dönüşüm yasal.

Aynı yöntemle **paralellik** de bulunuyor: yeni yuvanın *l*. döngüsü, hiçbir bağımlılığı **taşımıyorsa** (*T*₁ ... *T*ₗ₋₁ eşitken *T*ₗ'de ileri giden bir bağımlılık yoksa) paralel: o döngünün iterasyonları herhangi bir sırada, aynı anda çalışabilir.

```c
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
```

```text
$ ./poli yasal gs.dongu '1 0; 0 1'
donusum (i, j) -> (i, j)
  yasal; paralel duzeyler: yok
$ ./poli yasal gs.dongu '0 1; 1 0'
donusum (i, j) -> (j, i)
  yasal; paralel duzeyler: yok
$ ./poli yasal gs.dongu '1 1; 0 1'
donusum (i, j) -> (i + j, j)
  yasal; paralel duzeyler: 2
```

Gauss–Seidel'in iki bağımlılığı (1, 0) ve (0, 1) iki döngüyü de bağlıyor: orijinal sırada da değiştirilmiş sırada da paralel döngü yok. **Kaydırma** (*i* + *j*, *j*) ise iki mesafeyi (1, 0) ve (1, 1)'e götürüyor: ikisi de **dış** döngüde ilerliyor, iç döngü hiçbir şey taşımıyor. Dış döngü bir **dalga cephesi** (wavefront): *i* + *j* = sabit köşegeni üzerindeki bütün noktalar bağımsız ve paralel hesaplanabilir. Ders 9'daki dinamik programlama tablolarının (düzenleme uzaklığı gibi) paralelleştirilmesi tam bu dönüşüm.

Yasadışı bir dönüşüm:

```text
# capraz.dongu: (1, -1) mesafeli bagimlilik
parametre N
dongu i 1 N-1
dongu j 0 N-2
yaz A[i][j]  oku A[i-1][j+1]
```

```text
$ ./poli yasal capraz.dongu '0 1; 1 0'
donusum (i, j) -> (j, i)
  YASAL DEGIL: A bagimliligi (duzey 1) yeni sirada geriye gidiyor
  yasal degil
$ ./poli yasal capraz.dongu '1 0; 1 1'
donusum (i, j) -> (i, i + j)
  yasal; paralel duzeyler: 2
```

(1, −1) değiştirilince (−1, 1) oluyor: hedef kaynaktan **önce**. Faz 16'nın kuralı ("değiştirme ancak mesafe vektörünün yönü bozulmuyorsa") burada bir çokyüzlünün boş olmamasıyla ifade edildi. Önce kaydırıp (*i*, *i* + *j*), mesafeyi (1, 0)'a çevirirsek iç döngü paralel olur; Ders 19.14 bu kaydırılmış alanın döngülerini üretecek.

Matris çarpımında altı döngü sırasının hepsi yasal (indirgeme bağımlılığı hep pozitif kalıyor):

```text
$ ./poli yasal matcarp.dongu '0 0 1; 1 0 0; 0 1 0'
donusum (i, j, k) -> (k, i, j)
  yasal; paralel duzeyler: 2 3
$ ./poli yasal matcarp.dongu '1 0 0; 0 0 1; 0 1 0'
donusum (i, j, k) -> (i, k, j)
  yasal; paralel duzeyler: 1 3
```

İkincisi Faz 11.19'daki *ikj* sırası: en içteki *j* döngüsü paralel ve `B[k][j]`, `C[i][j]` boyunca ardışık: vektörleştirilebilir.

## 5. Zamanlama aramak

Yasallık denetimi bir kez yazıldıktan sonra, **iyi** bir dönüşüm bulmak bir arama problemi. `poli zaman`, katsayıları {−1, 0, 1, 2} kümesinden olan bütün unimodüler matrisleri deneyip yasal olanları ve hangi döngülerinin paralel olduğunu yazıyor (Ders 19.9'daki süper optimizasyonun döngüler için bir hali):

```text
$ ./poli zaman gs.dongu
  (2i + j, -i - j)   paralel: 2   (katsayi toplami 5)
  (i + 2j, -i - j)   paralel: 2   (katsayi toplami 5)
  (i + j, -j)   paralel: 2   (katsayi toplami 3)
  (i + 2j, -j)   paralel: 2   (katsayi toplami 4)
  (i + j, -i)   paralel: 2   (katsayi toplami 3)
  (2i + j, -i)   paralel: 2   (katsayi toplami 4)
  (i + j, i)   paralel: 2   (katsayi toplami 3)
  (2i + j, i)   paralel: 2   (katsayi toplami 4)
  (i + j, j)   paralel: 2   (katsayi toplami 3)
  (i + 2j, j)   paralel: 2   (katsayi toplami 4)
  (2i + j, i + j)   paralel: 2   (katsayi toplami 5)
  (i + 2j, i + j)   paralel: 2   (katsayi toplami 5)
  (i + j, 2i + j)   paralel: 2   (katsayi toplami 5)
  (i + j, i + 2j)   paralel: 2   (katsayi toplami 5)
72 unimodul donusumden 22 tanesi yasal
```

72 adaydan 22'si yasal; 14'ü bir paralel döngü veriyor, hepsi iç döngüyü paralel yapıyor (Gauss–Seidel'de dış döngü hiçbir dönüşümle paralel olamaz: iki bağımlılık iki bağımsız yönde). Hepsinin ilk satırı *i* + *j*'nin bir katı ya da *i* + 2*j*, 2*i* + *j* gibi bir varyantı: dalga cephesinin eğimi. En küçük katsayılılar (toplam 3) dört tane; (*i* + *j*, *j*) bunlardan biri. `capraz.dongu`'da 72 adaydan 36'sı yasal ve aralarında **dış** döngüyü paralel yapanlar da var:

```text
$ ./poli zaman capraz.dongu | grep "paralel: 1"
  (-i - j, -j)   paralel: 1   (katsayi toplami 3)
  (i + j, -j)   paralel: 1   (katsayi toplami 3)
  (-i - j, i)   paralel: 1   (katsayi toplami 3)
  (i + j, i)   paralel: 1   (katsayi toplami 3)
  (-i - j, 2i + j)   paralel: 1   (katsayi toplami 5)
  (i + j, 2i + j)   paralel: 1   (katsayi toplami 5)
```

(*i* + *j*, −*j*) altında mesafe (1, −1) → (0, 1): dış döngü (*i* + *j*) hiçbir şey taşımıyor. Dış döngüde paralellik, iş parçacıkları arasında daha az eşzamanlama demek (iç döngü paralelliği her dış turda bir bariyer gerektirir).

Kaba kuvvet arama küçük boyutlarda işe yarıyor; 3 boyutta 4⁹ = 262 144 aday, 4 boyutta 4¹⁶. Gerçek polihedral derleyiciler zamanlamayı bir **optimizasyon problemi** olarak kuruyor. Feautrier (1992) her bağımlılık için "hedef zamanı kaynak zamanından en az 1 büyük" kısıtlarını Farkas lemmasıyla doğrusallaştırıp gecikmeyi en aza indiren bir doğrusal program çözüyor. **Pluto** (Bondhugula, Hartono, Ramanujam ve Sadayappan, PLDI 2008) aynı kısıtlarla, bağımlılık **mesafelerinin bir üst sınırını** en aza indiren bir tamsayı doğrusal programı çözüyor: küçük mesafeler hem yerellik (veri yakında kullanılıyor) hem döşenebilirlik (Ders 19.14) demek. GCC'nin Graphite'ı ve LLVM'in Polly'si bu yaklaşımları kullanıyor. Ders 19.15'te ILP'yi kendimiz çözeceğiz.

---

## Alıştırmalar

**1** – `for i, for j: A[i][j] = A[i-1][j-1] + A[i-1][j+1]` için bağımlılıkları bul. Döngü değiştirme yasal mı? Hangi kaydırma iç döngüyü paralel yapar?

**2** – `A[2*i] = A[2*i + 1]` döngüsünde FM'in hangi satırı bağımlılığı reddettiğini izle. Aynı testi `A[2*i] = A[4*j + 1]` (iki döngülü) için yap.

**3** – 2 ≤ 3*y* − 2*x* ≤ 2, 0 ≤ *x* ≤ 1 sisteminin rasyonel çözümü var mı, tamsayı çözümü var mı? `poli`'nin sıkılaştırması bunu yakalar mı?

**4** – Matris çarpımının *k* döngüsünü **dışarı** almak (`(k, i, j)`) yasal; ama bu sırada *k* döngüsü paralel mi? Neden değil, ve indirgemelerin paralelleştirilmesi için ne gerekir?

<details>
<summary>Cevaplar</summary>

**1** – İki akış bağımlılığı: (1, 1) ve (1, −1). Değiştirme (1, −1)'i (−1, 1)'e götürdüğü için yasal değil. Kaydırma (*i*, *i* + *j*) mesafeleri (1, 2) ve (1, 0)'a götürüyor; ikisi de dış döngüde taşınıyor, iç döngü paralel. `poli zaman` ile bütün seçenekleri listele.

**2** – Erişim eşitliği 2*i*ₛ − 2*i*ₜ − 1 = 0; EBOB 2 sabit 1'i bölmüyor ve `sis_ekle` sistemi hemen boş işaretliyor:

```text
$ ./poli bag a2.dongu
0 bagimlilik; FM toplam 3 ara satir
$ ./poli bag a2b.dongu
  cikti (WAW)  A[2i] -> A[2i]   duzey 2 (j), mesafe (0, +)
1 bagimlilik; FM toplam 80 ara satir
```

İkinci örnekte okuma ile yazma arasındaki eşitlik 2*i* − 4*j* − 1 = 0: EBOB(2, 4) = 2, yine 1'i bölmüyor; okuma ile yazma arasında bağımlılık yok. Kalan tek bağımlılık gerçek: aynı *i* için her *j* turu `A[2*i]`'ye yeniden yazıyor (çıktı bağımlılığı, *j* tarafından taşınıyor).

**3** – Rasyonel çözüm var: *x* = 0, *y* = 2/3. Tamsayı çözümü yok: *x* = 0 için 3*y* = 2, *x* = 1 için 3*y* = 4; ikisinde de *y* tamsayı değil. `poli bos` alanı iki yoldan sınıyor:

```text
$ cat ince.dongu
parametre N
dongu x 0 1
dongu y -N N
kosul 3*y - 2*x >= 2
kosul 3*y - 2*x <= 2
$ ./poli bos ince.dongu 5
FM: bos degil; N = 5 icin sayma: 0 nokta
```

FM "boş değil" diyor, noktaları tek tek saymak sıfır buluyor. FM önce *x*'i yok ediyor: *x*'in alt sınırları (0 ve (3*y* − 2)/2) ile üst sınırları (1 ve (3*y* − 2)/2) çapraz birleşince *y* için 2/3 ≤ *y* ≤ 4/3 gibi sınırlar çıkıyor; sıkılaştırma bunları 1 ≤ *y* ≤ 1'e indiriyor, ama *y* = 1 için gereken *x* = 1/2 artık görünmüyor: bilgi ilk adımda kayboldu. Omega testi burada karanlık gölgeyi hesaplayıp gerçek gölgeden farklı olduğunu görür ve *x* = 0, 1 şeritlerini ayrı ayrı dener.

**4** – (*k*, *i*, *j*) sırasında *k* döngüsü indirgeme bağımlılığını (0, 0, +) → (+, 0, 0) **taşıyor**: paralel değil. Farklı *k* turları aynı `C[i][j]`'ye ekliyor. İndirgemeler toplamanın **birleşmeliliğiyle** paralelleştirilebilir (her iş parçacığı kendi kısmi toplamını tutar, sonda birleştirilir), ama bu bağımlılık analizinin değil, **işlemin cebirinin** bilgisi: polihedral model onu ayrıca tanımadıkça kayan noktada sonuçlar biraz değişebileceği için yapmıyor. Ders 19.18'deki Halide bunu `rfactor` zamanlama komutuyla açıkça istiyor.

</details>

---

## Kaynaklar

- Paul Feautrier, "Dataflow Analysis of Array and Scalar References", *International Journal of Parallel Programming* 20(1), 1991.
- Paul Feautrier, "Some Efficient Solutions to the Affine Scheduling Problem. Part I. One-Dimensional Time", *International Journal of Parallel Programming* 21(5), 1992.
- Uday Bondhugula, Albert Hartono, J. Ramanujam ve P. Sadayappan, "A Practical Automatic Polyhedral Parallelizer and Locality Optimizer", *PLDI* 2008.
- William Pugh, "The Omega Test: A Fast and Practical Integer Programming Algorithm for Dependence Analysis", *Supercomputing* 1991.
- Michael E. Wolf ve Monica S. Lam, "A Loop Transformation Theory and an Algorithm to Maximize Parallelism", *IEEE Transactions on Parallel and Distributed Systems* 2(4), 1991.
- Alexander Schrijver, *Theory of Linear and Integer Programming*, Wiley, 1986, Bölüm 12 (Fourier–Motzkin).
- Randy Allen ve Ken Kennedy, *Optimizing Compilers for Modern Architectures*, Morgan Kaufmann, 2001, Bölüm 2–3.

**Sıradaki ders:** Polihedral model 3. Dönüştürülmüş bir çokyüzlüyü tarayan döngüleri Fourier–Motzkin ile üretmek (CLooG yaklaşımı), döşemenin (tiling) yeni boyutlar olarak eklenmesi ve üretilen kodun sınanıp ölçülmesi.

