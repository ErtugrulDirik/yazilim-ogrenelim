---
title: "19.16 FFTW'nin kod üreticisi"
description: "FFTW'nin iki katmanı: derleme anında üretilen düz kodlu codelet'ler ve çalışma anında onları ölçerek birleştiren planlayıcı; genfft fikrini C'de 220 satırda kurmak: DFT'yi gerçek sayı işlemlerinden oluşan hash-consing'li bir DAG olarak yazmak, kurulurken sadeleştirmek (x·1, x·0, −(−x), a + (−b), sabitleri pozitif tutmak) ve DAG'den C kodu yazmak; tanımdan, taban-2 Cooley–Tukey'den ve bölünmüş tabandan türetilen codelet'lerin işlem sayıları: n = 64'te 9 924/1 240, 964/332 ve 912/248, sonuncusunun Yavne'nin 4n log₂ n − 6n + 8 formülüyle ve FFTW'nin kendi codelet'iyle aynı olması; simetrik birim köklerinin bit bit aynı üretilmesinin önemi; paylaşımsız ağacın 24 992 işlem tutması; uzun çift duyarlıkla sınama ve n = 64'te taban-2 döngüsünden 2,4, saf DFT'den 22 kat hızlı codelet."
---

Ders 12.9'da FFT'yi bir **algoritma** olarak yazdık: böl ve yönet, bit-ters sıralama, kelebekler, birim kökleri tablosu. O kod her boyut için aynı döngülerden geçiyordu ve boyutu çalışma anında öğreniyordu. FFTW (Fastest Fourier Transform in the West; Frigo ve Johnson, MIT, 1997) farklı bir şey yapıyor: küçük boyutlar için (2, 3, ..., 64) FFT kodunu **elle yazmıyor**, DFT'nin matematiksel tanımından bir program ile **türetiyor**. Bu programın adı **genfft**; OCaml'da yazılmış, yaklaşık 2 500 satırlık bir sembolik cebir sistemi. Ürettiği düz kodlu (döngüsüz, dallanmasız) C fonksiyonlarına **codelet** deniyor. Frigo'nun "A Fast Fourier Transform Compiler" makalesi (PLDI 1999) bu fazın kaynaklarından biri ve FFTW, J. H. Wilkinson Sayısal Yazılım Ödülü'nü (1999) aldı.

Bu ders genfft'in çekirdeğini sıfırdan kuruyor.

---

## 1. İki katman

FFTW'nin mimarisi iki parçalı:

- **Codelet'ler**, derleme anında üretilen, sabit boyutlu küçük DFT'ler. Her biri yüzlerce satırlık düz kod: toplamalar, çarpmalar, geçici değişkenler. Döngü yok, kok tablosu yok; sabitler koda gömülü.
- **Planlayıcı** (planner), çalışma anında büyük bir DFT'yi (ör. *n* = 1 048 576) codelet'lere bölmenin yollarını deniyor: 1 048 576 = 64 · 16 384, 16 384 = 64 · 256, ... ya da 32 · 32 768, ... Her planı **gerçekten ölçüyor** (`FFTW_MEASURE`) ve en hızlısını saklıyor. Bu, Ders 19.19'un otomatik ayarlaması.

Bu bölünme bilinçli: matematiksel olarak her şeyin bilindiği küçük boyutlarda **türetme** (sembolik, derleme anında, ne kadar pahalı olursa olsun), makineye bağlı belirsizliğin baskın olduğu büyük boyutlarda **ölçme**.

## 2. DFT bir DAG

*n* noktalı DFT:

$$
X_k = \sum_{j=0}^{n-1} x_j \, \omega^{jk}, \qquad \omega = e^{-2\pi i / n}
$$

genfft bunu karmaşık sayılarla değil, **gerçek** sayı işlemleriyle tutuyor: her karmaşık değer iki gerçek düğüm (gerçel ve sanal kısım), her karmaşık çarpma dört gerçek çarpma ve iki toplama. Düğümler Ders 19.2'deki gibi hash-consing'li: aynı işlem aynı işlenenlerle iki kez kurulmuyor. Dolayısıyla ortak alt ifadeler **kendiliğinden** paylaşılıyor ve sonuç bir ağaç değil, bir DAG.

```c
/* ---- dugumler: gercek sayi ifadeleri, hash-consing (Ders 19.2) ---- */
enum { SAB, GIRDI, TOPLA, CIKAR, CARP, EKSI };
typedef struct { int op, a, b, idx; double c; } Dugum;
#define ED (1 << 20)
static Dugum N[ED];
static int nd, ht[1 << 21];
static int dugum(int op, int a, int b, int idx, double c) {
    unsigned long long bit; memcpy(&bit, &c, 8);
    unsigned h = (unsigned)op * 0x9E3779B1u ^ (unsigned)a * 0x85EBCA77u ^ (unsigned)b * 0xC2B2AE3Du ^ (unsigned)idx * 0x27D4EB2Fu ^ (unsigned)(bit ^ bit >> 29);
    unsigned m = (1 << 21) - 1, i = h & m;
    for (; ht[i]; i = (i + 1) & m) {
        Dugum *d = &N[ht[i] - 1];
        if (d->op == op && d->a == a && d->b == b && d->idx == idx && !memcmp(&d->c, &c, 8)) return ht[i] - 1;
    }
    N[nd] = (Dugum){op, a, b, idx, c};
    ht[i] = nd + 1;
    return nd++;
}
```

Sadeleştirme ayrı bir geçiş değil: her düğüm **kurulurken** "akıllı kurucular" kuralları uyguluyor. Ders 19.4'ün kural tabanlı sadeleştiricisinin aynısı, ama kurallar C fonksiyonlarına gömülü:

```c
/* ---- akilli kuruculer: sadelestirme kurallari kurulurken uygulanir ---- */
static int k(double c) { if (c == 0) c = 0; return dugum(SAB, -1, -1, 0, c); }
static int sab_mi(int x, double c) { return N[x].op == SAB && N[x].c == c; }
static int eksi(int a) {
    if (N[a].op == SAB) return k(-N[a].c);
    if (N[a].op == EKSI) return N[a].a;
    return dugum(EKSI, a, -1, 0, 0);
}
static int cikar(int a, int b);
static int topla(int a, int b) {
    if (sab_mi(a, 0)) return b;
    if (sab_mi(b, 0)) return a;
    if (N[a].op == SAB && N[b].op == SAB) return k(N[a].c + N[b].c);
    if (N[b].op == EKSI) return cikar(a, N[b].a);       /* a + (-b) = a - b */
    if (N[a].op == EKSI) return cikar(b, N[a].a);
    if (a > b) { int t = a; a = b; b = t; }              /* degismeli: kanonik sira */
    return dugum(TOPLA, a, b, 0, 0);
}
static int cikar(int a, int b) {
    if (sab_mi(b, 0)) return a;
    if (sab_mi(a, 0)) return eksi(b);
    if (a == b) return k(0);
    if (N[a].op == SAB && N[b].op == SAB) return k(N[a].c - N[b].c);
    if (N[b].op == EKSI) return topla(a, N[b].a);       /* a - (-b) = a + b */
    if (N[a].op == EKSI) return eksi(topla(N[a].a, b)); /* -a - b = -(a + b) */
    return dugum(CIKAR, a, b, 0, 0);
}
static int carp(int a, int b) {

    if (N[b].op == SAB) { int t = a; a = b; b = t; }     /* sabit hep solda */
    if (N[a].op == SAB && N[b].op == SAB) return k(N[a].c * N[b].c);
    if (N[a].op == SAB) {
        double c = N[a].c;
        if (c == 0) return k(0);
        if (c == 1) return b;
        if (c == -1) return eksi(b);
        if (c < 0) return eksi(carp(k(-c), b));          /* sabitler pozitif: c*x ve -c*x paylasilir */
        if (N[b].op == EKSI) return eksi(carp(a, N[b].a));
    }
    return dugum(CARP, a, b, 0, 0);
}
```

Kuralların çoğu Faz 12'den tanıdık (`x + 0 = x`, `x · 1 = x`, `a − a = 0`). İkisi FFT'ye özgü ve önemli:

**Olumsuzlamayı dışarı it.** `a + (−b)` yerine `a − b`, `−a − b` yerine `−(a + b)`. Olumsuzlamalar böylece işlemlerin içinde eriyor ve ayrı bir komut olarak kalmıyor.

**Sabitleri pozitif tut.** `−c · x` her zaman `−(c · x)` olarak kuruluyor. FFT'nin sabitleri işaretleriyle birlikte geliyor (cos 3π/4 = −√½); bu kural sayesinde √½ · *x* ile −√½ · *x* **aynı** çarpmayı paylaşıyor, işaret sonraki toplamada bir çıkarmaya dönüşüyor. Kuralı kaldırınca:

| n | kuralla: + / × | kuralsız: + / × |
| --- | --- | --- |
| 16 | 144 / 24 | 144 / 28 |
| 32 | 372 / 84 | 372 / 94 |
| 64 | 912 / 248 | 912 / 268 |

(Bölünmüş taban algoritması.) Frigo'nun makalesi bu kuralı genfft'in en etkili sadeleştirmelerinden biri olarak anlatıyor.

## 3. Birim kökleri, bit bit

Paylaşımın bir şartı var: aynı sayı **bit bit aynı** `double` olmalı. cos(π/8) ile sin(3π/8) matematikte eşit, ama `cos(M_PI / 8)` ile `sin(3 * M_PI / 8)` son bitte farklı çıkabiliyor; hash-consing onları iki ayrı sabit sayar ve paylaşım kaybolur. Çözüm, her açıyı simetriyle [0, π/4] aralığına indirip yalnızca orada `cos`/`sin` çağırmak; diğer bütün değerler bu ikisinin işaret ve yer değişimleri:

```c
/* w^e = exp(-2 pi i e / n). Simetrik acilar icin bit bit ayni sayilar uretmek gerekiyor (cos(pi/8) ile
   sin(3pi/8) ayni dugum olsun): aci (pi/4) * (8e/n), yani sekizde birlik dilim d ve dilim icinde r/n. */
static void birim_kok(int e, int n, double *c, double *s) {
    e %= n; if (e < 0) e += n;
    long p = 8L * e, d = p / n, r = p % n;
    static const double tam[8][2] = {{1, 0}, {M_SQRT1_2, M_SQRT1_2}, {0, 1}, {-M_SQRT1_2, M_SQRT1_2},
                                     {-1, 0}, {-M_SQRT1_2, -M_SQRT1_2}, {0, -1}, {M_SQRT1_2, -M_SQRT1_2}};
    double cc, ss;
    if (r == 0) { cc = tam[d][0]; ss = tam[d][1]; }
    else {
        double a, b;                                     /* x = aci - (d/2) * pi/2 icin (cos x, sin x) */
        if (d % 2 == 0) { double t = M_PI / 4 * r / n; a = cos(t); b = sin(t); }
        else { double t = M_PI / 4 * (n - r) / n; a = sin(t); b = cos(t); }   /* pi/4 + x = pi/2 - t */
        switch (d / 2) {                                 /* ceyrek donusu */
        case 0: cc = a; ss = b; break;  case 1: cc = -b; ss = a; break;
        case 2: cc = -a; ss = -b; break; default: cc = b; ss = -a; break;
        }
    }
    *c = cc; *s = -ss;                                   /* ileri DFT: exp(-i aci) */
}
```

π/4'ün katları (1, √½, 0, ...) bir tablodan geliyor; böylece *x* · 1, *x* · 0 gibi çarpmalar tam sayılarla karşılaşıp sadeleşiyor. Bu ayrıntı, sembolik bir üreticinin **sayısal** bir yüzü olduğunu hatırlatıyor: matematiksel eşitliği makinede eşitliğe çevirmek bilinçli bir tasarım gerektiriyor.

## 4. Üç türetme

DFT'yi üç farklı matematiksel kimlikten kurup aynı sadeleştiriciden geçirelim:

```c
/* ---- uc algoritma ---- */
static void tanim(const K *x, K *X, int n) {             /* X_k = sum_j x_j w^(jk) */
    for (int kk = 0; kk < n; kk++) {
        K t = {k(0), k(0)};
        for (int j = 0; j < n; j++) t = kt(t, kok_carp(x[j], j * kk, n));
        X[kk] = t;
    }
}

static void ikili(const K *x, int adim, K *X, int n) {   /* Cooley-Tukey, taban 2, zamanda seyreltme */
    if (n == 1) { X[0] = x[0]; return; }
    K *E = malloc(n / 2 * sizeof *E), *O = malloc(n / 2 * sizeof *O);
    ikili(x, 2 * adim, E, n / 2);
    ikili(x + adim, 2 * adim, O, n / 2);
    for (int kk = 0; kk < n / 2; kk++) {
        K t = kok_carp(O[kk], kk, n);
        X[kk] = kt(E[kk], t); X[kk + n / 2] = kc(E[kk], t);
    }
    free(E); free(O);
}

static void bolunmus(const K *x, int adim, K *X, int n) {   /* bolunmus taban (Yavne 1968): n/2 + n/4 + n/4 */
    if (n == 1) { X[0] = x[0]; return; }
    if (n == 2) { X[0] = kt(x[0], x[adim]); X[1] = kc(x[0], x[adim]); return; }
    K *U = malloc(n / 2 * sizeof *U), *Z = malloc(n / 4 * sizeof *Z), *Y = malloc(n / 4 * sizeof *Y);
    bolunmus(x, 2 * adim, U, n / 2);                     /* cift indisler */
    bolunmus(x + adim, 4 * adim, Z, n / 4);              /* 4m + 1 */
    bolunmus(x + 3 * adim, 4 * adim, Y, n / 4);          /* 4m + 3 */
    for (int kk = 0; kk < n / 4; kk++) {
        K a = kok_carp(Z[kk], kk, n), b = kok_carp(Y[kk], 3 * kk, n);
        K s = kt(a, b), d = kc(a, b);
        K jd = {d.i, eksi(d.r)};                         /* -i * d */
        X[kk] = kt(U[kk], s);
        X[kk + n / 2] = kc(U[kk], s);
        X[kk + n / 4] = kt(U[kk + n / 4], jd);
        X[kk + 3 * n / 4] = kc(U[kk + n / 4], jd);
    }
    free(U); free(Z); free(Y);
}
```

**Tanım**, yukarıdaki toplam, *n*² karmaşık çarpma. **Taban-2 Cooley–Tukey** (1965): çift ve tek indisli girdilerin iki yarım boy DFT'si, sonra *n*/2 kelebek. **Bölünmüş taban** (Yavne, 1968; Duhamel ve Hollmann, 1984): çift indisler bir *n*/2 DFT'si, 4*m* + 1 ve 4*m* + 3 indisler iki *n*/4 DFT'si; kök çarpmaları iki küçük DFT'ye paylaştırılıyor.

```text
$ ./genfft say
```

| n | tanım: + / × | taban-2: + / × | bölünmüş: + / × |
| --- | --- | --- | --- |
| 2 | 4 / 0 | 4 / 0 | 4 / 0 |
| 4 | 24 / 0 | 16 / 0 | 16 / 0 |
| 8 | 124 / 8 | 52 / 4 | 52 / 4 |
| 16 | 564 / 56 | 148 / 28 | 144 / 24 |
| 32 | 2 404 / 280 | 388 / 108 | 372 / 84 |
| 64 | 9 924 / 1 240 | 964 / 332 | 912 / 248 |

Üç gözlem:

**Sadeleştirici tek başına çok iş yapıyor.** Tanımın sade hali *n* = 64'te 4 096 karmaşık çarpma, yani 16 384 gerçek çarpma ve 12 288 toplama içerirdi. Sadeleştirici bunu 1 240 çarpma ve 9 924 toplamaya indirdi: ωʲᵏ'nin değerlerinin çoğu tekrar ediyor, ±1 ve ±*i* çarpmaları kayboluyor. Ama yine de *O*(*n*²): sadeleştirme, **algoritmayı** değiştiremiyor.

**Algoritma asıl farkı yaratıyor.** Taban-2 ve bölünmüş taban *O*(*n* log *n*). Aynı sadeleştiriciyle, aynı DAG yapısında, yalnızca hangi matematiksel kimlikten başlandığı değişti.

**Bölünmüş taban sayıları bilinen en iyiler.** Toplam 912 + 248 = 1 160; Yavne'nin formülü 4*n* log₂ *n* − 6*n* + 8 = 4 · 64 · 6 − 384 + 8 = 1 160. *n* = 8, 16, 32 için de formül 56, 168, 456 veriyor: tablodakilerle aynı. FFTW'nin kendi `n1_64` codelet'inin başındaki yorum da "912 FP additions, 248 FP multiplications" diyor. 220 satırlık bir C programı, genfft'in 2'nin kuvvetlerindeki sonuçlarını yeniden üretti. (Johnson ve Frigo 2007'de bölünmüş tabanın bu sayısını, 1968'den beri ilk kez, ölçekli kök çarpmalarıyla yaklaşık %6 iyileştirdiler; genfft'in sembolik yapısı bu tür keşiflerin aracı oldu.)

**Paylaşım.** Aynı DAG'i ağaç olarak (her ortak alt ifadeyi her kullanıldığı yerde yeniden hesaplayarak) saysaydık:

```text
$ ./genfft agac
  n =  4: DAG    16 islem, agac       24 islem
  n =  8: DAG    56 islem, agac      176 islem
  n = 16: DAG   168 islem, agac      896 islem
  n = 32: DAG   456 islem, agac     4960 islem
  n = 64: DAG  1160 islem, agac    24992 islem
```

*n* = 64'te 21 kat. FFT'nin bütün gücü ara sonuçları paylaşmaktan geliyor; hash-consing bunu, algoritmayı yazan kişinin hiçbir şey yapmasına gerek kalmadan sağlıyor.

## 5. Kod üretimi

DAG, çıktılardan başlayarak sonradan-sıralı geziliyor; her işlem düğümü bir `const double tN` oluyor:

```c
static int *ad_no, sayac;
static void yaz_ifade(int x, FILE *o) {
    Dugum *d = &N[x];
    if (d->op == SAB) { fprintf(o, "%.17g", d->c); return; }
    if (d->op == GIRDI) { fprintf(o, "%s[%d]", d->idx & 1 ? "xi" : "xr", d->idx >> 1); return; }
    fprintf(o, "t%d", ad_no[x]);
}

static void yaz(int x, FILE *o) {                        /* sonradan sirali: once cocuklar */
    Dugum *d = &N[x];
    if (d->op == SAB || d->op == GIRDI || ad_no[x]) return;
    if (d->a >= 0) yaz(d->a, o);
    if (d->b >= 0) yaz(d->b, o);
    ad_no[x] = ++sayac;
    fprintf(o, "    const double t%d = ", sayac);
    if (d->op == EKSI) { fprintf(o, "-"); yaz_ifade(d->a, o); }
    else { yaz_ifade(d->a, o); fprintf(o, " %c ", d->op == TOPLA ? '+' : d->op == CIKAR ? '-' : '*'); yaz_ifade(d->b, o); }
    fprintf(o, ";\n");
}
```

*n* = 8:

```c
/* n = 8 DFT codelet'i (bolunmus algoritma): 52 toplama, 4 carpma; genfft ile uretildi */
static void dft8(const double *xr, const double *xi, double *yr, double *yi) {
    const double t1 = xr[0] + xr[4];
    const double t2 = xr[2] + xr[6];
    const double t3 = t1 + t2;
    const double t4 = xr[1] + xr[5];
    const double t5 = xr[3] + xr[7];
    const double t6 = t4 + t5;
    const double t7 = t3 + t6;
    const double t8 = xi[0] + xi[4];
    const double t9 = xi[2] + xi[6];
    const double t10 = t8 + t9;
    const double t11 = xi[1] + xi[5];
    const double t12 = xi[3] + xi[7];
    const double t13 = t11 + t12;
    const double t14 = t10 + t13;
    const double t15 = xr[0] - xr[4];
    const double t16 = xi[2] - xi[6];
    const double t17 = t15 + t16;
    const double t18 = xr[1] - xr[5];
    const double t19 = 0.70710678118654757 * t18;
    const double t20 = xi[1] - xi[5];
    const double t21 = 0.70710678118654757 * t20;
    const double t22 = t19 + t21;
    const double t23 = xi[3] - xi[7];
    const double t24 = 0.70710678118654757 * t23;
    const double t25 = xr[3] - xr[7];
    const double t26 = 0.70710678118654757 * t25;
    const double t27 = t24 - t26;
    const double t28 = t22 + t27;
    const double t29 = t17 + t28;
    const double t30 = xi[0] - xi[4];
    const double t31 = xr[2] - xr[6];
    const double t32 = t30 - t31;
    const double t33 = t21 - t19;
    const double t34 = t26 + t24;
    const double t35 = t33 - t34;
    const double t36 = t32 + t35;
    const double t37 = t1 - t2;
    const double t38 = t11 - t12;
    const double t39 = t37 + t38;
    const double t40 = t8 - t9;
    const double t41 = t4 - t5;
    const double t42 = t40 - t41;
    const double t43 = t15 - t16;
    const double t44 = t33 + t34;
    const double t45 = t43 + t44;
    const double t46 = t30 + t31;
    const double t47 = t22 - t27;
    const double t48 = t46 - t47;
    const double t49 = t3 - t6;
    const double t50 = t10 - t13;
    const double t51 = t17 - t28;
    const double t52 = t32 - t35;
    const double t53 = t37 - t38;
    const double t54 = t40 + t41;
    const double t55 = t43 - t44;
    const double t56 = t46 + t47;
    yr[0] = t7; yi[0] = t14;
    yr[1] = t29; yi[1] = t36;
    yr[2] = t39; yi[2] = t42;
    yr[3] = t45; yi[3] = t48;
    yr[4] = t49; yi[4] = t50;
    yr[5] = t51; yi[5] = t52;
    yr[6] = t53; yi[6] = t54;
    yr[7] = t55; yi[7] = t56;
}
```

52 toplama, 4 çarpma. Dört çarpmanın hepsi √½ ile (t19, t21, t24, t26): 8 noktalı DFT'de ω, ω³, ω⁵, ω⁷'nin hepsi (±1 ± *i*)/√2, ve pozitif sabit kuralı sayesinde tek bir sabit dört yerde paylaşılıyor. Kod okunur değil; okunması gerekmiyor. Doğruluğu **ürettiği yöntemden** ve sınamadan geliyor.

## 6. Doğruluk ve hız

Üç algoritmanın 4 boyuttaki codelet'leri, 1 000'er rastgele girdide, DFT'nin tanımıyla hesaplanan referansa karşı sınandı (referans açıyı (*jk* mod *n*) ile küçültüyor; Apple ARM64'te `long double` `double` ile aynı olduğu için bu önemli: indirgenmemiş 400 radyanlık açılar referansın kendisine 10⁻¹³'lük hata katıyordu). Aynı tabloda codelet'lerin hızı, Ders 12.9'daki gibi yinelemeli bir taban-2 FFT ve saf bir DFT döngüsüyle (ikisi de önceden hesaplanmış kök tablosu kullanıyor) karşılaştırılıyor; Apple M2, `cc -O3`:

| n | en büyük hata (bölünmüş / taban-2 / tanım) | saf DFT | taban-2 döngü | tanım codelet | taban-2 codelet | bölünmüş codelet |
| --- | --- | --- | --- | --- | --- | --- |
| 8 | 2,4e-15 / 2,2e-15 / 2,8e-15 | 46 ns | 35 ns | 15 ns | 11 ns | 11 ns |
| 16 | 5,3e-15 / 5,1e-15 / 4,4e-15 | 184 ns | 75 ns | 56 ns | 19 ns | 18 ns |
| 32 | 8,0e-15 / 8,0e-15 / 8,4e-15 | 720 ns | 148 ns | 335 ns | 50 ns | 52 ns |
| 64 | 1,8e-14 / 1,4e-14 / 1,5e-14 | 3 154 ns | 346 ns | 1 962 ns | 150 ns | 142 ns |

Hatalar çift duyarlığın beklenen düzeyinde (girdiler [−1, 1]'de, çıktılar *n* büyüklüğünde). *n* = 64'te bölünmüş taban codelet'i, aynı algoritmanın döngülü haline göre 2,4 kat, saf DFT'ye göre 22 kat hızlı. Kazancın kaynağı işlem sayısından çok **yapı**: kök tablosu okumaları, bit-ters sıralama, döngü sınırları, dizi indisleri yok; bütün değerler yazmaçlarda ya da yığında, Clang ise düz kodu serbestçe zamanlıyor. Taban-2 ve bölünmüş taban codelet'leri arasındaki fark (%5 daha az işleme karşılık %2–5 hız) işlemlerin artık darboğaz olmadığını gösteriyor: 64 noktada 2 320 baytlık girdi ve çıktı, yazmaç baskısı ve yığın trafiği.

## 7. genfft'in diğer hileleri

Bu dersin aracı genfft'in yalnızca iskeleti. Gerçeğinde:

- **Ağ devriği** (network transposition): bir doğrusal DAG'in devriği (okların yönü ters çevrilmiş hali) aynı dönüşümün devriğini hesaplıyor. genfft DAG'i devirip sadeleştiriyor, yeniden devirip yine sadeleştiriyor; bazı sadeleştirmeler yalnızca devrik yönde görünür oluyor.
- **Önbellekten bağımsız zamanlama**: DAG'in düğümlerini, yazmaç sayısından bağımsız olarak az taşma (spill) üretecek bir sırayla yazmak; hangi sıranın iyi olduğu, DAG'i özyinelemeli olarak ikiye bölerek seçiliyor.
- **FMA ve SIMD**: çarpma-toplama birleşik komutları için ayrı sadeleştirme kuralları; iki ya da dört DFT'yi aynı anda hesaplayan SIMD codelet'leri (Ders 19.17'nin konusu).
- **Gerçel ve çok boyutlu dönüşümler**, kosinüs ve sinüs dönüşümleri, 2'nin kuvveti olmayan boyutlar (asal boyutlar için Rader algoritması).

---

## Alıştırmalar

**1** – `genfft c 4` çıktısındaki 16 toplamayı DFT₄'ün matrisiyle eşleştir. Neden hiç çarpma yok?

**2** – Tanım algoritmasında *n* = 8 için 8 çarpma kalıyor. Hangi kök değerlerinden geliyorlar? Neden tam 8?

**3** – `carp`'taki "sabit hep solda" satırını kaldırırsan `√½ · x` ile `x · √½` ayrı düğümler olur mu? Sayımlar değişir mi?

**4** – Her adımda dört çeyrek DFT (girdiler *q* + 4*m*, *q* = 0..3), kökler ωᵏ, ω²ᵏ, ω³ᵏ ve bir DFT₄ kelebeği (±*i* yine çarpmasız). Tek bir 2'lik adımla (*n* = 2, 8, 32 gibi 4'ün kuvveti olmayan boylar için) birleştirilince:

| n | taban-2 | taban-4 | bölünmüş |
| --- | --- | --- | --- |
| 16 | 148 / 28 | 144 / 24 | 144 / 24 |
| 32 | 388 / 108 | 376 / 88 | 372 / 84 |
| 64 | 964 / 332 | 920 / 264 | 912 / 248 |

Taban-4 ikisinin arasında; *n* = 16'da bölünmüş tabanla aynı. Bölünmüş taban, çift indislerde taban-2'nin, tek indislerde taban-4'ün daha az kök çarpmasını birleştirerek ikisinden de iyi.

</details>

---

## Kaynaklar

- Matteo Frigo, "A Fast Fourier Transform Compiler", *PLDI* 1999.
- Matteo Frigo ve Steven G. Johnson, "The Design and Implementation of FFTW3", *Proceedings of the IEEE* 93(2), 2005.
- James W. Cooley ve John W. Tukey, "An Algorithm for the Machine Calculation of Complex Fourier Series", *Mathematics of Computation* 19(90), 1965.
- R. Yavne, "An Economical Method for Calculating the Discrete Fourier Transform", *AFIPS Fall Joint Computer Conference* 1968.
- Pierre Duhamel ve H. Hollmann, "Split Radix FFT Algorithm", *Electronics Letters* 20(1), 1984.
- Steven G. Johnson ve Matteo Frigo, "A Modified Split-Radix FFT with Fewer Arithmetic Operations", *IEEE Transactions on Signal Processing* 55(1), 2007.

**Sıradaki ders:** SPIRAL yaklaşımı. Dönüşümleri Kronecker çarpımı formülleriyle ifade etmek, formülleri yeniden yazarak farklı algoritmalar türetmek ve NEON SIMD kodu üretmek.

---

## Ek: genfft'in tam kaynağı

<details>
<summary>genfft.c</summary>

```c
/* genfft.c: DFT'yi sembolik bir DAG olarak kurup sadelestiren ve duz kodlu C codelet'leri ureten
   kucuk bir FFTW genfft benzeri (Ders 19.16).
   kullanim: genfft say                      n = 2..64 icin islem sayilari, uc algoritma
             genfft agac                     ortak alt ifadeler paylasilmasaydi kac islem olurdu
             genfft c n [tanim|ikili|bolunmus]  n noktali codelet'in C kodu */
#include <math.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ---- dugumler: gercek sayi ifadeleri, hash-consing (Ders 19.2) ---- */
enum { SAB, GIRDI, TOPLA, CIKAR, CARP, EKSI };
typedef struct { int op, a, b, idx; double c; } Dugum;
#define ED (1 << 20)
static Dugum N[ED];
static int nd, ht[1 << 21];
static int dugum(int op, int a, int b, int idx, double c) {
    unsigned long long bit; memcpy(&bit, &c, 8);
    unsigned h = (unsigned)op * 0x9E3779B1u ^ (unsigned)a * 0x85EBCA77u ^ (unsigned)b * 0xC2B2AE3Du ^ (unsigned)idx * 0x27D4EB2Fu ^ (unsigned)(bit ^ bit >> 29);
    unsigned m = (1 << 21) - 1, i = h & m;
    for (; ht[i]; i = (i + 1) & m) {
        Dugum *d = &N[ht[i] - 1];
        if (d->op == op && d->a == a && d->b == b && d->idx == idx && !memcmp(&d->c, &c, 8)) return ht[i] - 1;
    }
    N[nd] = (Dugum){op, a, b, idx, c};
    ht[i] = nd + 1;
    return nd++;
}
/* ---- akilli kuruculer: sadelestirme kurallari kurulurken uygulanir ---- */
static int k(double c) { if (c == 0) c = 0; return dugum(SAB, -1, -1, 0, c); }
static int sab_mi(int x, double c) { return N[x].op == SAB && N[x].c == c; }
static int eksi(int a) {
    if (N[a].op == SAB) return k(-N[a].c);
    if (N[a].op == EKSI) return N[a].a;
    return dugum(EKSI, a, -1, 0, 0);
}
static int cikar(int a, int b);
static int topla(int a, int b) {
    if (sab_mi(a, 0)) return b;
    if (sab_mi(b, 0)) return a;
    if (N[a].op == SAB && N[b].op == SAB) return k(N[a].c + N[b].c);
    if (N[b].op == EKSI) return cikar(a, N[b].a);       /* a + (-b) = a - b */
    if (N[a].op == EKSI) return cikar(b, N[a].a);
    if (a > b) { int t = a; a = b; b = t; }              /* degismeli: kanonik sira */
    return dugum(TOPLA, a, b, 0, 0);
}
static int cikar(int a, int b) {
    if (sab_mi(b, 0)) return a;
    if (sab_mi(a, 0)) return eksi(b);
    if (a == b) return k(0);
    if (N[a].op == SAB && N[b].op == SAB) return k(N[a].c - N[b].c);
    if (N[b].op == EKSI) return topla(a, N[b].a);       /* a - (-b) = a + b */
    if (N[a].op == EKSI) return eksi(topla(N[a].a, b)); /* -a - b = -(a + b) */
    return dugum(CIKAR, a, b, 0, 0);
}
static int carp(int a, int b) {
    if (N[b].op == SAB) { int t = a; a = b; b = t; }     /* sabit hep solda */
    if (N[a].op == SAB && N[b].op == SAB) return k(N[a].c * N[b].c);
    if (N[a].op == SAB) {
        double c = N[a].c;
        if (c == 0) return k(0);
        if (c == 1) return b;
        if (c == -1) return eksi(b);
        if (c < 0) return eksi(carp(k(-c), b));          /* sabitler pozitif: c*x ve -c*x paylasilir */
        if (N[b].op == EKSI) return eksi(carp(a, N[b].a));
    }
    return dugum(CARP, a, b, 0, 0);
}

/* ---- karmasik sayilar: iki gercek dugum ---- */
typedef struct { int r, i; } K;
static K kt(K x, K y) { return (K){topla(x.r, y.r), topla(x.i, y.i)}; }
static K kc(K x, K y) { return (K){cikar(x.r, y.r), cikar(x.i, y.i)}; }
/* w^e = exp(-2 pi i e / n). Simetrik acilar icin bit bit ayni sayilar uretmek gerekiyor (cos(pi/8) ile
   sin(3pi/8) ayni dugum olsun): aci (pi/4) * (8e/n), yani sekizde birlik dilim d ve dilim icinde r/n. */
static void birim_kok(int e, int n, double *c, double *s) {
    e %= n; if (e < 0) e += n;
    long p = 8L * e, d = p / n, r = p % n;
    static const double tam[8][2] = {{1, 0}, {M_SQRT1_2, M_SQRT1_2}, {0, 1}, {-M_SQRT1_2, M_SQRT1_2},
                                     {-1, 0}, {-M_SQRT1_2, -M_SQRT1_2}, {0, -1}, {M_SQRT1_2, -M_SQRT1_2}};
    double cc, ss;
    if (r == 0) { cc = tam[d][0]; ss = tam[d][1]; }
    else {
        double a, b;                                     /* x = aci - (d/2) * pi/2 icin (cos x, sin x) */
        if (d % 2 == 0) { double t = M_PI / 4 * r / n; a = cos(t); b = sin(t); }
        else { double t = M_PI / 4 * (n - r) / n; a = sin(t); b = cos(t); }   /* pi/4 + x = pi/2 - t */
        switch (d / 2) {                                 /* ceyrek donusu */
        case 0: cc = a; ss = b; break;  case 1: cc = -b; ss = a; break;
        case 2: cc = -a; ss = -b; break; default: cc = b; ss = -a; break;
        }
    }
    *c = cc; *s = -ss;                                   /* ileri DFT: exp(-i aci) */
}
static K kok_carp(K x, int e, int n) {                  /* x * w^e */
    double c, s; birim_kok(e, n, &c, &s);
    int C = k(c), S = k(s);
    return (K){cikar(carp(C, x.r), carp(S, x.i)), topla(carp(C, x.i), carp(S, x.r))};
}

/* ---- uc algoritma ---- */
static void tanim(const K *x, K *X, int n) {             /* X_k = sum_j x_j w^(jk) */
    for (int kk = 0; kk < n; kk++) {
        K t = {k(0), k(0)};
        for (int j = 0; j < n; j++) t = kt(t, kok_carp(x[j], j * kk, n));
        X[kk] = t;
    }
}
static void ikili(const K *x, int adim, K *X, int n) {   /* Cooley-Tukey, taban 2, zamanda seyreltme */
    if (n == 1) { X[0] = x[0]; return; }
    K *E = malloc(n / 2 * sizeof *E), *O = malloc(n / 2 * sizeof *O);
    ikili(x, 2 * adim, E, n / 2);
    ikili(x + adim, 2 * adim, O, n / 2);
    for (int kk = 0; kk < n / 2; kk++) {
        K t = kok_carp(O[kk], kk, n);
        X[kk] = kt(E[kk], t); X[kk + n / 2] = kc(E[kk], t);
    }
    free(E); free(O);
}
static void bolunmus(const K *x, int adim, K *X, int n) {   /* bolunmus taban (Yavne 1968): n/2 + n/4 + n/4 */
    if (n == 1) { X[0] = x[0]; return; }
    if (n == 2) { X[0] = kt(x[0], x[adim]); X[1] = kc(x[0], x[adim]); return; }
    K *U = malloc(n / 2 * sizeof *U), *Z = malloc(n / 4 * sizeof *Z), *Y = malloc(n / 4 * sizeof *Y);
    bolunmus(x, 2 * adim, U, n / 2);                     /* cift indisler */
    bolunmus(x + adim, 4 * adim, Z, n / 4);              /* 4m + 1 */
    bolunmus(x + 3 * adim, 4 * adim, Y, n / 4);          /* 4m + 3 */
    for (int kk = 0; kk < n / 4; kk++) {
        K a = kok_carp(Z[kk], kk, n), b = kok_carp(Y[kk], 3 * kk, n);
        K s = kt(a, b), d = kc(a, b);
        K jd = {d.i, eksi(d.r)};                         /* -i * d */
        X[kk] = kt(U[kk], s);
        X[kk + n / 2] = kc(U[kk], s);
        X[kk + n / 4] = kt(U[kk + n / 4], jd);
        X[kk + 3 * n / 4] = kc(U[kk + n / 4], jd);
    }
    free(U); free(Z); free(Y);
}

/* ---- sayim ve kod uretimi ---- */
static char *gorulen; static int toplama, carpma, olumsuz;
static double agac_boyu(int x, double *bellek) {      /* paylasim olmasaydi: agac olarak islem sayisi */
    if (bellek[x] >= 0) return bellek[x];
    Dugum *d = &N[x];
    double v = (d->op == TOPLA || d->op == CIKAR || d->op == CARP) ? 1 : 0;
    if (d->a >= 0) v += agac_boyu(d->a, bellek);
    if (d->b >= 0) v += agac_boyu(d->b, bellek);
    return bellek[x] = v;
}
static void say(int x) {
    if (gorulen[x]) return;
    gorulen[x] = 1;
    Dugum *d = &N[x];
    if (d->op == TOPLA || d->op == CIKAR) toplama++;
    if (d->op == CARP) carpma++;
    if (d->op == EKSI) olumsuz++;
    if (d->a >= 0) say(d->a);
    if (d->b >= 0) say(d->b);
}
static void kur(int n, int alg, K *X) {
    nd = 0; memset(ht, 0, sizeof ht);
    K *x = malloc(n * sizeof *x);
    for (int j = 0; j < n; j++) x[j] = (K){dugum(GIRDI, -1, -1, 2 * j, 0), dugum(GIRDI, -1, -1, 2 * j + 1, 0)};
    if (alg == 0) tanim(x, X, n); else if (alg == 1) ikili(x, 1, X, n); else bolunmus(x, 1, X, n);
    free(x);
    free(gorulen); gorulen = calloc(nd, 1); toplama = carpma = olumsuz = 0;
    for (int kk = 0; kk < n; kk++) { say(X[kk].r); say(X[kk].i); }
}
static int *ad_no, sayac;
static void yaz_ifade(int x, FILE *o) {
    Dugum *d = &N[x];
    if (d->op == SAB) { fprintf(o, "%.17g", d->c); return; }
    if (d->op == GIRDI) { fprintf(o, "%s[%d]", d->idx & 1 ? "xi" : "xr", d->idx >> 1); return; }
    fprintf(o, "t%d", ad_no[x]);
}
static void yaz(int x, FILE *o) {                        /* sonradan sirali: once cocuklar */
    Dugum *d = &N[x];
    if (d->op == SAB || d->op == GIRDI || ad_no[x]) return;
    if (d->a >= 0) yaz(d->a, o);
    if (d->b >= 0) yaz(d->b, o);
    ad_no[x] = ++sayac;
    fprintf(o, "    const double t%d = ", sayac);
    if (d->op == EKSI) { fprintf(o, "-"); yaz_ifade(d->a, o); }
    else { yaz_ifade(d->a, o); fprintf(o, " %c ", d->op == TOPLA ? '+' : d->op == CIKAR ? '-' : '*'); yaz_ifade(d->b, o); }
    fprintf(o, ";\n");
}
int main(int argc, char **argv) {
    static const char *adlar[] = {"tanim", "ikili", "bolunmus"};
    if (argc >= 2 && !strcmp(argv[1], "say")) {
        printf("| n | tanim: + / * | ikili: + / * | bolunmus: + / * |\n| --- | --- | --- | --- |\n");
        for (int n = 2; n <= 64; n *= 2) {
            printf("| %d |", n);
            for (int a = 0; a < 3; a++) { K *X = malloc(n * sizeof *X); kur(n, a, X); printf(" %d / %d%s |", toplama, carpma, olumsuz ? " (+eksi)" : ""); free(X); }
            printf("\n");
        }
        return 0;
    }
    if (argc >= 2 && !strcmp(argv[1], "agac")) {          /* ortak alt ifadeler paylasilmasaydi */
        for (int n = 4; n <= 64; n *= 2) {
            K *X = malloc(n * sizeof *X); kur(n, 2, X);
            double *b = malloc(nd * sizeof *b); for (int i = 0; i < nd; i++) b[i] = -1;
            double top = 0; for (int kk = 0; kk < n; kk++) top += agac_boyu(X[kk].r, b) + agac_boyu(X[kk].i, b);
            printf("  n = %2d: DAG %5d islem, agac %8.0f islem\n", n, toplama + carpma, top);
            free(b); free(X);
        }
        return 0;
    }
    if (argc >= 3 && !strcmp(argv[1], "c")) {
        int n = atoi(argv[2]), a = 2;
        if (argc > 3) for (int i = 0; i < 3; i++) if (!strcmp(argv[3], adlar[i])) a = i;
        K *X = malloc(n * sizeof *X); kur(n, a, X);
        ad_no = calloc(nd, sizeof *ad_no); sayac = 0;
        printf("/* n = %d DFT codelet'i (%s algoritma): %d toplama, %d carpma; genfft ile uretildi */\n", n, adlar[a], toplama, carpma);
        printf("static void dft%d(const double *xr, const double *xi, double *yr, double *yi) {\n", n);
        for (int kk = 0; kk < n; kk++) { yaz(X[kk].r, stdout); yaz(X[kk].i, stdout); }
        for (int kk = 0; kk < n; kk++) {
            printf("    yr[%d] = ", kk); yaz_ifade(X[kk].r, stdout); printf("; yi[%d] = ", kk); yaz_ifade(X[kk].i, stdout); printf(";\n");
        }
        printf("}\n");
        return 0;
    }
    fprintf(stderr, "kullanim: genfft say | genfft c n [tanim|ikili|bolunmus]\n");
    return 2;
}
```

</details>

