---
title: "19.15 Tamsayı doğrusal programlama"
description: "Doğrusal programın geometrisi: optimum bir köşede; simpleks yöntemi, tablo, pivot, Bland kuralı ve iki aşamalı başlangıç; C'de 220 satırlık bir LP/ILP çözücü; LP gevşetmesini yuvarlamanın neden işe yaramadığı (8,5'e karşı 3); dal-sınır; 12 sırt çantası örneğinde Faz 9'un dinamik programlamasıyla tam uyum; komut zamanlamasını zaman indisli bir ILP olarak kurmak ve kritik yol öncelikli liste zamanlamasının 5 çevrim verdiği 8 işlemlik bir DAG'de 4 çevrimlik en iyi zamanlamayı bulmak; polihedral zamanlamada Feautrier ve Pluto'nun ILP'leri: Gauss–Seidel için (1, 1) dalga cephesi, Jacobi için (1, 0) ve (1, 1) hiperdüzlemleri ve onlardan üretilen, orijinalle bit bit aynı zaman-uzay döşemesi."
---

Bu fazın arama problemlerinin çoğu bir **en iyileme** problemiydi: en kısa program (19.9), en küçük ifade (19.10), en ucuz terim (19.6), en iyi zamanlama (19.13). Her birini ya kaba kuvvetle ya da probleme özel bir algoritmayla çözdük. Bu ders bunların büyük bir kısmının **tek bir dilde** ifade edilebildiğini gösteriyor: doğrusal kısıtlar altında doğrusal bir amacı en iyilemek, değişkenlerin bir kısmı tamsayı olmak şartıyla. Tamsayı doğrusal programlama (integer linear programming, ILP) NP-zor (Karp, 1972); ama çözücüleri o kadar iyi ki derleyiciler komut zamanlamasını, yazmaç atamasını, polihedral zamanlamayı ve e-graph çıkarımını ona devrediyor.

---

## 1. Doğrusal programlama

Bir **doğrusal program** (LP): **c** · **x**'i en büyük yapan **x** ≥ 0, *A* **x** ≤ **b** kısıtları altında. Kısıtlar bir **çokyüzlü** tanımlıyor (Ders 19.12'deki iterasyon alanlarının aynı nesneler, bu kez rasyonel noktalarıyla); amacın eş değer kümeleri paralel hiperdüzlemler. Doğrusal bir fonksiyonun bir çokyüzlü üzerindeki en büyük değeri, sınırlıysa, bir **köşede** alınıyor. Dolayısıyla LP, sonlu sayıda köşe arasında bir arama.

Dantzig'in **simpleks yöntemi** (1947) bir köşeden başlayıp her adımda amacı artıran **komşu** bir köşeye geçiyor; artıran komşu kalmadığında optimum bulunmuş oluyor (çokyüzlü dışbükey olduğu için yerel en iyi = genel en iyi). Cebirsel olarak her köşe bir **taban**: *m* kısıtlı bir problemde *m* değişkenin (taban değişkenleri) kısıtlardan çözüldüğü, geri kalanların sıfır olduğu bir nokta. Bir komşuya geçmek, bir değişkeni tabana sokup bir başkasını çıkarmak: **pivot** işlemi, Ders 6.26'daki Gauss eliminasyonunun tek bir satır adımı.

Ders kitabı örneği:

```text
# ornek.lp: ders kitabi ornegi
en_buyuk 5x + 4y
6x + 4y <= 24
x + 2y <= 6
-x + y <= 1
y <= 2
```

```text
$ ./ilp ornek.lp
2 degisken, 4 kisit
LP gevsetmesi: 21   (2 pivot)
  x = 3  y = 1.5
```

Başlangıç köşesi (0, 0); ilk pivot *x*'i tabana sokup (4, 0)'a, ikincisi *y*'yi sokup (3, 1,5)'e geçiyor; orada amacı artıran komşu yok.

```c
/* ---- simpleks: iki asamali, Bland kurali; tablo yogun ---- */
static long pivot_sayisi;
typedef struct { int m, n; double *t; int *taban; } Tablo;  /* (m+1) x (n+1); son satir amac */
#define T_(T, i, j) ((T)->t[(size_t)(i) * ((T)->n + 1) + (j)])
static void pivot(Tablo *T, int r, int c) {
    pivot_sayisi++;
    double pv = T_(T, r, c);
    for (int j = 0; j <= T->n; j++) T_(T, r, j) /= pv;
    for (int i = 0; i <= T->m; i++) {
        if (i == r) continue;
        double f = T_(T, i, c);
        if (fabs(f) < 1e-12) continue;
        for (int j = 0; j <= T->n; j++) T_(T, i, j) -= f * T_(T, r, j);
    }
    T->taban[r] = c;
}
static int simpleks(Tablo *T, int sutun_siniri) {        /* en buyukle; 1 sinirsiz, 0 optimum */
    for (;;) {
        int c = -1;
        for (int j = 0; j < sutun_siniri; j++) if (T_(T, T->m, j) < -1e-9) { c = j; break; }   /* Bland: en kucuk indis */
        if (c < 0) return 0;
        int r = -1; double en = 0;
        for (int i = 0; i < T->m; i++) {
            double a = T_(T, i, c);
            if (a > 1e-9) {
                double o = T_(T, i, T->n) / a;
                if (r < 0 || o < en - 1e-12 || (fabs(o - en) < 1e-12 && T->taban[i] < T->taban[r])) { r = i; en = o; }
            }
        }
        if (r < 0) return 1;
        pivot(T, r, c);
    }
}
/* LP: amac (en buyuk) ve kisitlar; alt/ust sinirlar dal-sinirden ek kisit olarak gelir. 0 cozum var, 1 bos, 2 sinirsiz */
static int lp(const Kisit *ks, int nks, const double *c, double *x, double *deger) {
```

Üç ayrıntı:

**Bland kuralı.** Hangi değişken tabana girecek? En negatif indirgenmiş maliyete sahip olan (Dantzig'in kuralı) çoğu zaman hızlı ama **döngüye** girebiliyor: aynı tabanlar arasında sonsuza dek dönmek (yozlaşmış köşelerde). Bland'in kuralı (1977), giren ve çıkan için hep **en küçük indisli** adayı seçerek döngüyü imkânsız kılıyor. Biraz daha yavaş, ama her zaman bitiyor.

**İki aşama.** `≥` ve `=` kısıtları olunca (0, 0) bir köşe olmayabilir. Her böyle kısıta bir **yapay** değişken ekleniyor ve önce (1. aşama) yapayların toplamı sıfıra indirilmeye çalışılıyor; inemiyorsa problem **boş**. İndiyse elde edilen taban gerçek bir köşe ve 2. aşama asıl amaçla oradan devam ediyor.

**Kayan nokta.** Tablo `double`; karşılaştırmalar 10⁻⁹ toleransla. Gerçek çözücüler (CPLEX, Gurobi, HiGHS) sayısal kararlılık için çok daha dikkatli (seyrek LU ayrışımı, ölçekleme); kesin sonuç isteyen derleyiciler (isl, Z3'ün aritmetik çözücüsü) rasyonel aritmetik kullanıyor.

```c
/* LP: amac (en buyuk) ve kisitlar; alt/ust sinirlar dal-sinirden ek kisit olarak gelir. 0 cozum var, 1 bos, 2 sinirsiz */
static int lp(const Kisit *ks, int nks, const double *c, double *x, double *deger) {
    int nyap = 0, nsun = 0;                              /* gevsek ve yapay degiskenler */
    for (int i = 0; i < nks; i++) { if (ks[i].tur) nyap++; if (ks[i].tur >= 0) nsun++; }
    (void)nyap;
    int m = nks, n = nv + nks + nsun;                    /* her kisite bir gevsek (= icin kullanilmaz), >= ve = icin yapay */
    Tablo T = {m, n, calloc((size_t)(m + 1) * (n + 1), sizeof(double)), malloc(m * sizeof(int))};
    int yap = nv + nks;
    for (int i = 0; i < m; i++) {
        double isaret = ks[i].b < 0 ? -1 : 1;            /* sag taraf >= 0 olsun */
        for (int j = 0; j < nv; j++) T_(&T, i, j) = isaret * ks[i].a[j];
        T_(&T, i, n) = isaret * ks[i].b;
        int tur = ks[i].tur * (int)isaret;
        if (ks[i].tur != 0) T_(&T, i, nv + i) = isaret * (ks[i].tur < 0 ? 1 : -1);
        if (tur < 0) T.taban[i] = nv + i;
        else { T_(&T, i, yap) = 1; T.taban[i] = yap++; }
    }
    /* asama 1: yapaylarin toplamini en kucukle */
    for (int j = 0; j <= n; j++) T_(&T, m, j) = 0;
    for (int i = 0; i < m; i++) if (T.taban[i] >= nv + nks) for (int j = 0; j <= n; j++) if (j < nv + nks || j == n) T_(&T, m, j) -= T_(&T, i, j);
    simpleks(&T, n);
    if (T_(&T, m, n) < -1e-7) { free(T.t); free(T.taban); return 1; }
    for (int i = 0; i < m; i++) if (T.taban[i] >= nv + nks) {   /* tabanda kalan yapaylari cikar */
        for (int j = 0; j < nv + nks; j++) if (fabs(T_(&T, i, j)) > 1e-9) { pivot(&T, i, j); break; }
    }
    /* asama 2: asil amac (yapay sutunlar kullanilmaz) */
    for (int j = 0; j <= n; j++) T_(&T, m, j) = 0;
    for (int j = 0; j < nv; j++) T_(&T, m, j) = -c[j];
    for (int i = 0; i < m; i++) {
        int b = T.taban[i];
        if (b < nv && fabs(T_(&T, m, b)) > 0) { double f = T_(&T, m, b); for (int j = 0; j <= n; j++) T_(&T, m, j) -= f * T_(&T, i, j); }
    }
    if (simpleks(&T, nv + nks)) { free(T.t); free(T.taban); return 2; }
    for (int j = 0; j < nv; j++) x[j] = 0;
    for (int i = 0; i < m; i++) if (T.taban[i] < nv) x[T.taban[i]] = T_(&T, i, n);
    *deger = T_(&T, m, n);
    free(T.t); free(T.taban);
    return 0;
}
```

Simpleks en kötü durumda üstel sayıda pivot yapabiliyor (Klee ve Minty, 1972), ama pratikte neredeyse her zaman kısıt sayısıyla doğrusal; Spielman ve Teng'in **yumuşatılmış analizi** (2001) bunun neden böyle olduğunu açıkladı. LP'nin polinom zamanda çözülebildiği de biliniyor (Khachiyan'ın elipsoid yöntemi, 1979; Karmarkar'ın iç nokta yöntemi, 1984).

## 2. Tamsayılar

Değişkenler tamsayı olmak zorundaysa köşeler artık yetmiyor: optimum çokyüzlünün **içindeki** bir tamsayı noktasında. İlk akla gelen, LP'yi çözüp sonucu yuvarlamak. İşe yaramadığı klasik bir örnek:

```text
# tamsayi.lp: LP ve ILP cozumleri uzak
en_buyuk x + y
-2x + 2y >= 1
-8x + 10y <= 13
tamsayi x y
```

```text
$ ./ilp tamsayi.lp -iz
2 degisken, 2 kisit
LP gevsetmesi: 8.5   (2 pivot)
  dugum 7 (derinlik 6): yeni en iyi 3
ILP en iyi: 3   (13 dal-sinir dugumu, 34 pivot, 0.000 s)
  x = 1  y = 2
```

LP optimumu (4, 4,5), değeri 8,5. Çokyüzlü ince ve eğik bir şerit; (4, 4) ve (4, 5) gibi yuvarlamaların hiçbiri şeridin içinde değil. Tamsayı optimumu (1, 2), değeri 3: LP'den çok uzakta.

**Dal-sınır** (branch and bound; Land ve Doig, 1960) LP'yi bir **sınır** olarak kullanıyor. LP çözümünde bir *xₖ* tamsayı değilse (ör. 4,5), problemi ikiye böl: *xₖ* ≤ 4 ve *xₖ* ≥ 5. İki alt problemin tamsayı çözümlerinin birleşimi orijinalinkine eşit, çünkü arada tamsayı yok. Her alt problemin LP değeri, o daldaki her tamsayı çözümün değerinin bir **üst sınırı**: bu sınır şimdiye kadar bulunan en iyi tamsayı çözümden kötüyse dal **budanıyor**. Faz 9'daki geri izlemenin, en iyileme için bir sınır fonksiyonuyla hali.

```c
/* ---- dal-sinir ---- */
static double en_iyi = -INFINITY, en_iyi_x[EV];
static long dugum;
static double c_buyut[EV];
static void dal(Kisit *ks, int nks, int derinlik) {
    dugum++;
    double x[EV], v;
    int r = lp(ks, nks, c_buyut, x, &v);
    if (r == 1) return;                                  /* bos */
    if (r == 2) { printf("LP sinirsiz\n"); exit(0); }
    if (v <= en_iyi + 1e-9) return;                      /* sinir: bu dal daha iyisini veremez */
    int k = -1; double en_kesir = 0;
    for (int j = 0; j < nv; j++) {
        if (!tamsayi[j]) continue;
        double f = x[j] - floor(x[j] + 1e-9);
        double uzak = fabs(f - 0.5);
        if (f > 1e-6 && f < 1 - 1e-6 && (k < 0 || uzak < en_kesir)) { k = j; en_kesir = uzak; }   /* en kesirli */
    }
    if (k < 0) {                                         /* tamsayi cozum: yeni en iyi */
        en_iyi = v; memcpy(en_iyi_x, x, sizeof x);
        if (iz) printf("  dugum %ld (derinlik %d): yeni en iyi %g\n", dugum, derinlik, buyut ? v : -v);
        return;
    }
    Kisit *y = &ks[nks];                                 /* x_k <= taban ve x_k >= tavan */
    memset(y, 0, sizeof *y);
    y->a[k] = 1; y->b = floor(x[k]); y->tur = -1;
    dal(ks, nks + 1, derinlik + 1);
    memset(y, 0, sizeof *y);
    y->a[k] = 1; y->b = ceil(x[k]); y->tur = 1;
    dal(ks, nks + 1, derinlik + 1);
}
```

Dallanacak değişken "en kesirli" (kesirli kısmı 0,5'e en yakın) olarak seçiliyor; bu basit bir sezgi. Gerçek çözücüler **dal-kes** (branch and cut) kullanıyor: dallanmadan önce LP'ye, tamsayı noktaları kesmeyen ama kesirli optimumu kesen **kesme düzlemleri** (Gomory, 1958) ekleyip sınırı sıkılaştırıyor. Ders 19.7'deki güvercin yuvası formüllerinin çözünürlükle üstel olup kesme düzlemleriyle polinom olması buradan: bir kesme düzlemi "bu *n* + 1 değişkenin toplamı en fazla *n*" gibi **sayma** bilgisini tek satırda ifade edebiliyor.

## 3. Sınama: sırt çantası

0-1 sırt çantası (Ders 9.11) bir ILP: her eşya için bir *eᵢ* ∈ {0, 1}, Σ *wᵢ eᵢ* ≤ *C*, Σ *vᵢ eᵢ* en büyük. `uret canta` rastgele örnekler üretip Ders 9.11'in dinamik programlamasıyla çözüyor ve sonucu yorum satırına yazıyor; ILP sonucuyla karşılaştırıyoruz:

```c
    if (argc == 4 && !strcmp(argv[1], "canta")) {
        int n = atoi(argv[2]); s = strtoull(argv[3], 0, 10) * 0x9E3779B97F4A7C15ull + 1;
        int w[64], v[64], top = 0;
        for (int i = 0; i < n; i++) { w[i] = 10 + r(40); v[i] = w[i] + r(20); top += w[i]; }   /* deger agirliga yakin: zor ornekler */
        int C = top / 2;
        static int dp[64][4096];                          /* Ders 9.11'deki tablo */
        for (int i = 1; i <= n; i++) for (int c = 0; c <= C; c++) {
            dp[i][c] = dp[i - 1][c];
            if (c >= w[i - 1] && dp[i - 1][c - w[i - 1]] + v[i - 1] > dp[i][c]) dp[i][c] = dp[i - 1][c - w[i - 1]] + v[i - 1];
        }
        printf("# canta: %d esya, kapasite %d; dinamik programlama: %d\nen_buyuk", n, C, dp[n][C]);
        for (int i = 0; i < n; i++) printf(" + %d e%d", v[i], i);
        printf("\n");
        for (int i = 0; i < n; i++) printf("%s%d e%d", i ? " + " : "", w[i], i);
        printf(" <= %d\n", C);
        for (int i = 0; i < n; i++) printf("e%d <= 1\n", i);
        printf("tamsayi *\n");
        return 0;
```

| eşya | DP | ILP | dal-sınır düğümü | pivot | süre |
| --- | --- | --- | --- | --- | --- |
| 10 | 194, 227, 239 | 194, 227, 239 | 101, 49, 49 | 1 606, 744, 777 | < 1 ms |
| 20 | 455, 424, 456 | 455, 424, 456 | 787, 271, 283 | 25 737, 8 542, 9 514 | 2–5 ms |
| 30 | 658, 624, 671 | 658, 624, 671 | 1 343, 1 117, 895 | 63 056, 51 302, 43 154 | 12–16 ms |
| 40 | 903, 844, 860 | 903, 844, 860 | 1 885, 189, 411 | 124 943, 12 854, 26 492 | 4–37 ms |

12 örnekte 12 uyum. Sırt çantasının LP gevşetmesi çok iyi bir sınır (en fazla bir eşya kesirli), dolayısıyla dal-sınır az düğümde bitiyor. Ders 9.11'in DP'si *nC* zamanda; ILP ise kapasiteden bağımsız (büyük *C* değerlerinde DP'den hızlı, küçük *C*'de yavaş).

## 4. Komut zamanlaması

Bir temel bloğun işlemleri bir veri bağımlılık DAG'i oluşturuyor (Ders 16.3). Bir makine her çevrimde en fazla *W* işlem başlatabiliyorsa (çoklu yayınlı bir çekirdek), en kısa sürede biten sırayı bulmak **kaynak kısıtlı zamanlama**: NP-zor. Derleyicilerin standart çözümü **liste zamanlaması**: her çevrimde hazır işlemlerden en yüksek öncelikli *W* tanesini başlat; öncelik olarak çoğu zaman **kritik yol** (işlemden DAG'in sonuna en uzun gecikme) kullanılıyor. Bu açgözlü bir sezgi; çoğu zaman en iyi ya da en iyiye çok yakın.

ILP olarak: her işlem *i* ve çevrim *u* için bir **zaman indisli** ikili değişken *x*ᵢ,ᵤ ("*i*, *u* çevriminde başlıyor"):

$$
\sum_u x_{i,u} = 1, \qquad
\sum_u u\,x_{j,u} - \sum_u u\,x_{i,u} \ge \text{gecikme}_i \;\; (i \to j), \qquad
\sum_i x_{i,u} \le W, \qquad
M \ge \sum_u u\,x_{i,u} + \text{gecikme}_i
$$

ve *M* en küçük. Rastgele DAG'lerde (`uret zamanla`, 9–12 işlem, *W* = 2 ve 3; ILP'nin süre sınırı içinde çözebildiği yüzden fazla örnek) liste zamanlaması her seferinde ILP'nin en iyisini buldu: sezgi gerçekten iyi. Bir fark bulmak için küçük DAG'leri sistematik olarak taramak gerekti; 8 birim gecikmeli işlem, *W* = 2:

```text
op0, op1           (atası yok, kritik yol 3)
op4                (atası yok, kritik yol 2)
op2 <- op0, op1    op3 <- op0
op5 <- op3, op4    op6 <- op2, op4    op7 <- op0, op1, op4
```

Liste zamanlaması 0. çevrimde kritik yolu en uzun iki işlemi (op0, op1) seçiyor, 1. çevrimde op2 ve op3'ü (kritik yol 2, op4 ile eşit; küçük numara önce). 2. çevrimde yalnızca op4 hazır, bir yuva boş kalıyor; sonuç 5 çevrim. ILP:

```text
$ ./ilp zaman8.lp -iz
41 degisken, 71 kisit
LP gevsetmesi: 3.375   (138 pivot)
  dugum 18 (derinlik 10): yeni en iyi 5
  dugum 48 (derinlik 2): yeni en iyi 4
ILP en iyi: 4   (49 dal-sinir dugumu, 6482 pivot, 0.013 s)
  M = 4  x0_0 = 1  x1_0 = 1  x2_1 = 1  x3_2 = 1  x4_1 = 1  x5_3 = 1  x6_3 = 1  x7_2 = 1
```

0. çevrim op0, op1; 1. çevrim op2 ve **op4**; 2. çevrim op3, op7; 3. çevrim op5, op6. Kilit, op4'ün erken başlatılması: kritik yolu kısa ama **üç** işlemin atası. Kritik yol önceliği bunu göremiyor. Dal-sınır ilk tamsayı çözümü olarak liste zamanlamasının 5'ini buldu, sonra sınırla 4'e indi; LP gevşetmesi 3,375 (8 işlem / 2 genişlik = 4'ten bile zayıf bir alt sınır).

ILP zamanlaması pahalı: 12 işlemlik örnekler 0,3–5 saniye sürdü, bazıları 60 saniyede bitmedi; değişken sayısı işlem × çevrim. Üretim derleyicileri bu yüzden liste zamanlamasını kullanıyor, ILP'yi ise yazılım boru hattı (modulo scheduling) gibi sıcak döngülerde ve süper optimizasyoncularda (Ders 19.9, 4. alıştırma) tercih ediyor.

## 5. Polihedral zamanlama

Ders 19.13'te zamanlamaları kaba kuvvetle aramıştık. Feautrier'nin (1992) yaklaşımı bunu bir LP'ye çeviriyor. Düzgün bağımlılıklar için basit: θ(*i*, *j*) = *a i* + *b j* bir **bir boyutlu zamanlama** olsun; her bağımlılık mesafesi **d** için θ(**d**) ≥ 1 gerekiyor (hedef kaynaktan en az bir adım sonra). Gauss–Seidel'in mesafeleri (1, 0) ve (0, 1):

```text
# gs_zaman.lp: Gauss-Seidel icin bir boyutlu afin zamanlama theta(i, j) = a i + b j
# bagimliliklar (1, 0) ve (0, 1): theta(hedef) - theta(kaynak) >= 1
en_kucuk a + b
a >= 1
b >= 1
tamsayi a b
```

```text
$ ./ilp gs_zaman.lp
ILP en iyi: 2   (1 dal-sinir dugumu, 4 pivot, 0.000 s)
  a = 1  b = 1
```

θ = *i* + *j*: Ders 19.13'ün dalga cephesi, bu kez bir optimizasyonun sonucu olarak. Düzgün olmayan bağımlılıklarda kısıtlar "bağımlılık çokyüzlüsündeki **her** nokta için θ(*t*) − θ(*s*) ≥ 1" biçiminde, sonsuz sayıda kısıt; Feautrier bunları **Farkas lemmasıyla** (bir afin fonksiyon bir çokyüzlü üzerinde ancak ve ancak kısıtların negatif olmayan bir birleşimiyse negatif değildir) sonlu sayıda doğrusal kısıta indiriyor.

**Pluto** (Bondhugula ve diğ., 2008) amacı değiştiriyor: zamanlamanın gecikmesini değil, bağımlılık mesafelerinin bir **üst sınırını** (*u*) en aza indiriyor, ve hiperdüzlemleri birer birer, her biri öncekilerden doğrusal bağımsız olacak şekilde buluyor. Mesafeler küçük ve negatif olmayan hiperdüzlemler hem yerellik hem döşenebilirlik demek (Ders 19.14'ün tam izinli bantları). Bir boyutlu Jacobi (zaman *t*, uzay *i*; mesafeler (1, −1), (1, 0), (1, 1)):

```text
# jacobi_h1.lp: birinci hiperduzlem
en_kucuk 10 u + a + b
a - b >= 1
a >= 1
a + b >= 1
u - a + b >= 0
u - a >= 0
u - a - b >= 0
tamsayi a b u
```

```text
$ ./ilp jacobi_h1.lp
ILP en iyi: 11   (1 dal-sinir dugumu, 12 pivot, 0.000 s)
  u = 1  a = 1
$ ./ilp jacobi_h2.lp
ILP en iyi: 22   (1 dal-sinir dugumu, 20 pivot, 0.000 s)
  u = 2  a = 1  b = 1
```

İlk hiperdüzlem *t* (bütün bağımlılıkları kesin olarak taşıyor, *u* = 1). İkincisinde `b >= 1` kısıtı onu birincisinden bağımsız kılıyor ve kısıtlar ≥ 1 değil ≥ 0 (döşenebilirlik için zayıf karşılama yetiyor): sonuç *t* + *i*, *u* = 2. İkisi birlikte Ders 19.14'ün kaydırma matrisi: ((1, 0), (1, 1)), **zaman eğriltmesi** (time skewing). `poli` ile:

```text
$ ./poli bag jacobi.dongu
  akis (RAW)   A[t][i] -> A[t - 1][i - 1]   duzey 1 (t), mesafe (1, 1)
  akis (RAW)   A[t][i] -> A[t - 1][i]   duzey 1 (t), mesafe (1, 0)
  akis (RAW)   A[t][i] -> A[t - 1][i + 1]   duzey 1 (t), mesafe (1, -1)
3 bagimlilik; FM toplam 403 ara satir
$ ./poli uret jacobi.dongu '1 0; 0 1' 16
dikdortgen doseme yasal degil: donusmus uzayda negatif mesafe var
$ ./sina.sh jacobi.dongu '1 0; 1 1' 16 77 "$JC"
N = 77: orijinal ile bit bit ayni
```

Doğrudan döşeme (1, −1) yüzünden yasadışı; ILP'nin bulduğu hiperdüzlemlerle döşeme yasal ve üretilen kod orijinalle bit bit aynı. Pluto'nun gerçek ILP'si her hiperdüzlem için Farkas çarpanlarıyla birkaç düzine değişken içeriyor ve sözlüksel olarak en küçük çözümü arıyor; fikir aynı.

## 6. ILP derleyicide

| Problem | ILP biçimi | Kaynak |
| --- | --- | --- |
| Komut zamanlaması, yazılım boru hattı | zaman indisli ikili değişkenler | Eichenberger ve Davidson, 1997 |
| Yazmaç ataması | her değişken ve yazmaç için ikili değişken, girişim kısıtları | Goodwin ve Wilken, 1996 (Optimal Register Allocation) |
| Komut seçimi | DAG örtme (Ders 19.4'ün ağaçtan DAG'e genellemesi) | Wilson, Grewal ve diğ., 1994 |
| Polihedral zamanlama | Farkas çarpanlarıyla doğrusallaştırılmış afin kısıtlar | Feautrier 1992; Pluto 2008 |
| E-graph çıkarımı | her e-düğüm için "seçildi" değişkeni, DAG maliyeti | Tensat, Yang ve diğ., 2021 (Ders 19.6) |
| Süper optimizasyon | (gecikme ölçüsüyle) | 19.9 |

Açık kaynak ILP çözücüleri (HiGHS, SCIP, CBC) yüz binlerce değişkenli problemleri çözebiliyor; bu dersin 220 satırlık çözücüsü ise yüzlerce değişkenle sınırlı ama aynı algoritmanın çekirdeği.

---

## Alıştırmalar

**1** – `tamsayi.lp`'de dal-sınır izini incele: hangi değişkende, hangi değerde dallandı? İlk tamsayı çözüm neden derinlik 6'da bulundu?

**2** – Bir LP'nin optimumu iki köşe arasında bir kenar boyunca sabitse (birden çok optimum) simpleks ne döndürür? `ornek.lp`'nin amacını `6x + 4y` yaparak dene.

**3** – `zaman8.lp`'yi *W* = 3 için kur. Liste zamanlaması ve ILP kaç çevrim verir?

**4** – Ders 19.6'nın e-graph çıkarımını ILP olarak yaz: her e-düğüm *n* için *sₙ* ∈ {0, 1}, her e-sınıf *c* için *rₒ* ∈ {0, 1}. Kök sınıf seçilmeli; seçilmiş bir sınıfta en az bir e-düğüm seçilmeli; seçilmiş bir e-düğümün çocuk sınıfları seçilmeli. Amaç? Döngüler neden ek kısıt gerektirir?

<details>
<summary>Cevaplar</summary>

**1** – LP optimumu (4, 4,5): ilk dallanma *y*'de (*y* ≤ 4 ve *y* ≥ 5). *y* ≥ 5 dalı boş (şeridin dışında); *y* ≤ 4 dalında LP optimumu şerit boyunca aşağı kayıyor ve bu kez *x* kesirli çıkıyor. Şerit eğik olduğu için her dallanma optimumu yalnızca biraz kaydırıyor; ilk tamsayı noktaya (1, 2) altı dallanma sonra, 7. düğümde ulaşılıyor ve kalan 6 düğüm sınırla budanıyor. Bu, dal-sınırın bilinen zayıflığı: ince ve eğik çokyüzlülerde dal sayısı katsayıların büyüklüğüyle artıyor. Kesme düzlemleri şeridin kesirli uçlarını keserek bunu kısaltır.

**2** – `6x + 4y` ilk kısıtla (6*x* + 4*y* ≤ 24) paralel: (4, 0) ile (3, 1,5) arasındaki kenarın her noktası optimum (24). `ilp` tek pivotla (4, 0)'da duruyor (`x = 4`): Bland kuralı *x*'i tabana soktu ve oradan amacı **kesin** artıran komşu yok. Değer tek, nokta değil; bir derleyici "herhangi bir en iyi zamanlama" ile yetiniyorsa sorun yok, ama sonucun kararlı olması (girdideki küçük bir değişiklikle zıplamaması) isteniyorsa ikincil bir amaç eklemek gerekir (Pluto'nun sözlüksel en küçük çözümü).

**3** – *W* = 3'te alt sınır ⌈8/3⌉ = 3, kritik yol da 3. Liste zamanlaması 0. çevrimde üç yuvayı en yüksek öncelikli üç hazır işlemle doldurur (op0, op1 ve op4: kritik yolları 3, 3, 2), 1. çevrimde op2, op3, op7'yi, 2. çevrimde op5, op6'yı başlatır: 3 çevrim. ILP de 3 buluyor (`x4_0 = 1`: op4 yine 0. çevrimde). *W* = 2'deki fark, kıt bir yuvanın "yanlış" işleme harcanmasından doğuyordu; yuva bolken sezgi en iyiyi buluyor.

**4** – Amaç Σ maliyetₙ · *sₙ* (her seçilen e-düğüm bir kez sayılıyor: DAG maliyeti). Kısıtlar: *r*kök = 1; her *c* için Σ_{n ∈ c} *sₙ* ≥ *rₒ*; her *n* ve çocuk sınıfı *c′* için *sₙ* ≤ *r_c′*. Döngülü bir e-graph'ta (19.6'daki `a = a * 1`) bu kısıtlar bir döngüyü "kendini destekleyen" bir seçim olarak kabul eder: `s(a * 1)` seçilip `a`'nın sınıfı yalnızca bu e-düğümle karşılanabilir ve hiçbir yaprak seçilmez. Önlemek için her sınıfa bir **sıra** değişkeni (topolojik sıra, *t_c* > *t_c′*) eklenir; Tensat ve egg'in ILP çıkarıcısı bunu yapıyor.

</details>

---

## Kaynaklar

- Alexander Schrijver, *Theory of Linear and Integer Programming*, Wiley, 1986.
- Vašek Chvátal, *Linear Programming*, W. H. Freeman, 1983.
- George B. Dantzig, "Maximization of a Linear Function of Variables Subject to Linear Inequalities", *Activity Analysis of Production and Allocation*, 1951.
- Robert G. Bland, "New Finite Pivoting Rules for the Simplex Method", *Mathematics of Operations Research* 2(2), 1977.
- A. H. Land ve A. G. Doig, "An Automatic Method of Solving Discrete Programming Problems", *Econometrica* 28(3), 1960.
- Ralph E. Gomory, "Outline of an Algorithm for Integer Solutions to Linear Programs", *Bulletin of the AMS* 64(5), 1958.
- Daniel A. Spielman ve Shang-Hua Teng, "Smoothed Analysis of Algorithms: Why the Simplex Algorithm Usually Takes Polynomial Time", *Journal of the ACM* 51(3), 2004.
- Paul Feautrier, "Some Efficient Solutions to the Affine Scheduling Problem", *International Journal of Parallel Programming* 21(5–6), 1992.
- Uday Bondhugula ve diğerleri, "A Practical Automatic Polyhedral Parallelizer and Locality Optimizer", *PLDI* 2008.

**Sıradaki ders:** FFTW'nin kod üreticisi. DFT'nin Cooley–Tukey ile cebirsel ayrışımı, sembolik DAG'in sadeleştirilmesi ve düz kodlu "codelet"ler üreten mini bir genfft.

---

## Ek: ilp'nin tam kaynağı

<details>
<summary>ilp.c</summary>

```c
/* ilp.c: simpleks ve dal-sinir ile dogrusal ve tamsayi dogrusal programlama (Ders 19.15).
   kullanim: ilp dosya [-iz]
   dosya:  en_buyuk 3x + 2y          (ya da en_kucuk)
           x + y <= 4                (<=, >=, = ; sag taraf sabit)
           x + 3y <= 6
           tamsayi x y               (tamsayi degiskenler; 'tamsayi *' hepsi)
   Butun degiskenler >= 0. */
#include <ctype.h>
#include <math.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#define EV 512                                           /* en cok degisken */
#define EK 1024                                          /* en cok kisit */
static char ad[EV][16];
static int nv, nkis, tamsayi[EV], buyut, iz;
static double amac[EV];
typedef struct { double a[EV]; double b; int tur; } Kisit;   /* tur: -1 <=, 0 =, 1 >= */
static Kisit *K;

/* ---- ayristirici: dogrusal ifade 3x - 2.5y + z ---- */
static int degisken(const char *s, int n) {
    for (int i = 0; i < nv; i++) if ((int)strlen(ad[i]) == n && !strncmp(ad[i], s, n)) return i;
    if (nv == EV) { fprintf(stderr, "cok fazla degisken\n"); exit(1); }
    snprintf(ad[nv], sizeof ad[nv], "%.*s", n, s);
    return nv++;
}
static const char *p;
static void bos(void) { while (*p == ' ' || *p == '\t') p++; }
static double ifade(double *a) {                         /* katsayilari a'ya ekler, sabiti dondurur */
    double sabit = 0; int isaret = 1;
    for (;;) {
        bos();
        if (*p == '+') { p++; continue; }
        if (*p == '-') { isaret = -isaret; p++; continue; }
        double k = 1; int sayi = 0;
        if (isdigit((unsigned char)*p) || *p == '.') { k = strtod(p, (char **)&p); sayi = 1; bos(); if (*p == '*') { p++; bos(); } }
        if (isalpha((unsigned char)*p) || *p == '_') {
            const char *b = p; while (isalnum((unsigned char)*p) || *p == '_') p++;
            a[degisken(b, (int)(p - b))] += isaret * k;
        } else if (sayi) sabit += isaret * k;
        else break;
        isaret = 1;
        bos();
        if (*p != '+' && *p != '-') break;
    }
    return sabit;
}
static void oku(const char *dosya) {
    FILE *f = fopen(dosya, "r");
    if (!f) { perror(dosya); exit(1); }
    K = calloc(EK, sizeof *K);
    char satir[4096];
    while (fgets(satir, sizeof satir, f)) {
        satir[strcspn(satir, "#\n")] = 0;
        p = satir; bos();
        if (!*p) continue;
        if (!strncmp(p, "en_buyuk", 8) || !strncmp(p, "en_kucuk", 8)) { buyut = p[3] == 'b'; p += 8; ifade(amac); continue; }
        if (!strncmp(p, "tamsayi", 7)) {
            p += 7;
            for (;;) {
                bos(); if (!*p) break;
                if (*p == '*') { for (int i = 0; i < EV; i++) tamsayi[i] = 1; p++; continue; }
                const char *b = p; while (isalnum((unsigned char)*p) || *p == '_') p++;
                tamsayi[degisken(b, (int)(p - b))] = 1;
            }
            continue;
        }
        Kisit *k = &K[nkis++];
        double sol = ifade(k->a); bos();
        k->tur = p[0] == '<' ? -1 : p[0] == '>' ? 1 : 0;
        p += p[1] == '=' ? 2 : 1;
        double sag[EV] = {0};
        double s = ifade(sag);
        for (int i = 0; i < EV; i++) k->a[i] -= sag[i];
        k->b = s - sol;
    }
    fclose(f);
}

/* ---- simpleks: iki asamali, Bland kurali; tablo yogun ---- */
static long pivot_sayisi;
typedef struct { int m, n; double *t; int *taban; } Tablo;  /* (m+1) x (n+1); son satir amac */
#define T_(T, i, j) ((T)->t[(size_t)(i) * ((T)->n + 1) + (j)])
static void pivot(Tablo *T, int r, int c) {
    pivot_sayisi++;
    double pv = T_(T, r, c);
    for (int j = 0; j <= T->n; j++) T_(T, r, j) /= pv;
    for (int i = 0; i <= T->m; i++) {
        if (i == r) continue;
        double f = T_(T, i, c);
        if (fabs(f) < 1e-12) continue;
        for (int j = 0; j <= T->n; j++) T_(T, i, j) -= f * T_(T, r, j);
    }
    T->taban[r] = c;
}
static int simpleks(Tablo *T, int sutun_siniri) {        /* en buyukle; 1 sinirsiz, 0 optimum */
    for (;;) {
        int c = -1;
        for (int j = 0; j < sutun_siniri; j++) if (T_(T, T->m, j) < -1e-9) { c = j; break; }   /* Bland: en kucuk indis */
        if (c < 0) return 0;
        int r = -1; double en = 0;
        for (int i = 0; i < T->m; i++) {
            double a = T_(T, i, c);
            if (a > 1e-9) {
                double o = T_(T, i, T->n) / a;
                if (r < 0 || o < en - 1e-12 || (fabs(o - en) < 1e-12 && T->taban[i] < T->taban[r])) { r = i; en = o; }
            }
        }
        if (r < 0) return 1;
        pivot(T, r, c);
    }
}
/* LP: amac (en buyuk) ve kisitlar; alt/ust sinirlar dal-sinirden ek kisit olarak gelir. 0 cozum var, 1 bos, 2 sinirsiz */
static int lp(const Kisit *ks, int nks, const double *c, double *x, double *deger) {
    int nyap = 0, nsun = 0;                              /* gevsek ve yapay degiskenler */
    for (int i = 0; i < nks; i++) { if (ks[i].tur) nyap++; if (ks[i].tur >= 0) nsun++; }
    (void)nyap;
    int m = nks, n = nv + nks + nsun;                    /* her kisite bir gevsek (= icin kullanilmaz), >= ve = icin yapay */
    Tablo T = {m, n, calloc((size_t)(m + 1) * (n + 1), sizeof(double)), malloc(m * sizeof(int))};
    int yap = nv + nks;
    for (int i = 0; i < m; i++) {
        double isaret = ks[i].b < 0 ? -1 : 1;            /* sag taraf >= 0 olsun */
        for (int j = 0; j < nv; j++) T_(&T, i, j) = isaret * ks[i].a[j];
        T_(&T, i, n) = isaret * ks[i].b;
        int tur = ks[i].tur * (int)isaret;
        if (ks[i].tur != 0) T_(&T, i, nv + i) = isaret * (ks[i].tur < 0 ? 1 : -1);
        if (tur < 0) T.taban[i] = nv + i;
        else { T_(&T, i, yap) = 1; T.taban[i] = yap++; }
    }
    /* asama 1: yapaylarin toplamini en kucukle */
    for (int j = 0; j <= n; j++) T_(&T, m, j) = 0;
    for (int i = 0; i < m; i++) if (T.taban[i] >= nv + nks) for (int j = 0; j <= n; j++) if (j < nv + nks || j == n) T_(&T, m, j) -= T_(&T, i, j);
    simpleks(&T, n);
    if (T_(&T, m, n) < -1e-7) { free(T.t); free(T.taban); return 1; }
    for (int i = 0; i < m; i++) if (T.taban[i] >= nv + nks) {   /* tabanda kalan yapaylari cikar */
        for (int j = 0; j < nv + nks; j++) if (fabs(T_(&T, i, j)) > 1e-9) { pivot(&T, i, j); break; }
    }
    /* asama 2: asil amac (yapay sutunlar kullanilmaz) */
    for (int j = 0; j <= n; j++) T_(&T, m, j) = 0;
    for (int j = 0; j < nv; j++) T_(&T, m, j) = -c[j];
    for (int i = 0; i < m; i++) {
        int b = T.taban[i];
        if (b < nv && fabs(T_(&T, m, b)) > 0) { double f = T_(&T, m, b); for (int j = 0; j <= n; j++) T_(&T, m, j) -= f * T_(&T, i, j); }
    }
    if (simpleks(&T, nv + nks)) { free(T.t); free(T.taban); return 2; }
    for (int j = 0; j < nv; j++) x[j] = 0;
    for (int i = 0; i < m; i++) if (T.taban[i] < nv) x[T.taban[i]] = T_(&T, i, n);
    *deger = T_(&T, m, n);
    free(T.t); free(T.taban);
    return 0;
}

/* ---- dal-sinir ---- */
static double en_iyi = -INFINITY, en_iyi_x[EV];
static long dugum;
static double c_buyut[EV];
static void dal(Kisit *ks, int nks, int derinlik) {
    dugum++;
    double x[EV], v;
    int r = lp(ks, nks, c_buyut, x, &v);
    if (r == 1) return;                                  /* bos */
    if (r == 2) { printf("LP sinirsiz\n"); exit(0); }
    if (v <= en_iyi + 1e-9) return;                      /* sinir: bu dal daha iyisini veremez */
    int k = -1; double en_kesir = 0;
    for (int j = 0; j < nv; j++) {
        if (!tamsayi[j]) continue;
        double f = x[j] - floor(x[j] + 1e-9);
        double uzak = fabs(f - 0.5);
        if (f > 1e-6 && f < 1 - 1e-6 && (k < 0 || uzak < en_kesir)) { k = j; en_kesir = uzak; }   /* en kesirli */
    }
    if (k < 0) {                                         /* tamsayi cozum: yeni en iyi */
        en_iyi = v; memcpy(en_iyi_x, x, sizeof x);
        if (iz) printf("  dugum %ld (derinlik %d): yeni en iyi %g\n", dugum, derinlik, buyut ? v : -v);
        return;
    }
    Kisit *y = &ks[nks];                                 /* x_k <= taban ve x_k >= tavan */
    memset(y, 0, sizeof *y);
    y->a[k] = 1; y->b = floor(x[k]); y->tur = -1;
    dal(ks, nks + 1, derinlik + 1);
    memset(y, 0, sizeof *y);
    y->a[k] = 1; y->b = ceil(x[k]); y->tur = 1;
    dal(ks, nks + 1, derinlik + 1);
}

int main(int argc, char **argv) {
    if (argc < 2) { fprintf(stderr, "kullanim: ilp dosya [-iz]\n"); return 2; }
    iz = argc > 2 && !strcmp(argv[2], "-iz");
    oku(argv[1]);
    for (int j = 0; j < nv; j++) c_buyut[j] = buyut ? amac[j] : -amac[j];
    for (int j = nv; j < EV; j++) tamsayi[j] = 0;
    Kisit *ks = realloc(K, (nkis + EV + 8) * sizeof *K);
    memset(ks + nkis, 0, (EV + 8) * sizeof *K);
    struct timespec t0, t1; clock_gettime(CLOCK_MONOTONIC, &t0);
    double x[EV], v;
    int r = lp(ks, nkis, c_buyut, x, &v);
    long lp_pivot = pivot_sayisi;
    if (r == 1) { printf("sorun bos (hicbir nokta kisitlari saglamiyor)\n"); return 0; }
    if (r == 2) { printf("amac sinirsiz\n"); return 0; }
    printf("%d degisken, %d kisit\n", nv, nkis);
    printf("LP gevsetmesi: %g   (%ld pivot)\n", buyut ? v : -v, lp_pivot);
    int ts = 0; for (int j = 0; j < nv; j++) ts += tamsayi[j];
    if (ts) {
        dal(ks, nkis, 0);
        clock_gettime(CLOCK_MONOTONIC, &t1);
        if (en_iyi == -INFINITY) { printf("tamsayi cozum yok\n"); return 0; }
        printf("ILP en iyi: %g   (%ld dal-sinir dugumu, %ld pivot, %.3f s)\n", buyut ? en_iyi : -en_iyi, dugum, pivot_sayisi,
               t1.tv_sec - t0.tv_sec + (t1.tv_nsec - t0.tv_nsec) * 1e-9);
        memcpy(x, en_iyi_x, sizeof x);
    }
    printf("  ");
    for (int j = 0; j < nv; j++) if (fabs(x[j]) > 1e-9) printf("%s = %g  ", ad[j], fabs(x[j] - round(x[j])) < 1e-9 ? round(x[j]) : x[j]);
    printf("\n");
    return 0;
}
```

</details>

