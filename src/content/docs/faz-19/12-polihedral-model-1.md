---
title: "19.12 Polihedral model 1"
description: "Döngü yuvalarını tamsayı noktaları kümesi olarak görmek: iterasyon alanı, afin sınırlar ve kısıt matrisi; modelin üç bileşeni (alan, erişim fonksiyonları, zamanlama); döngü yuvasını okuyup kısıtlara çeviren, noktalarını yürütme sırasıyla gezen, sayan ve çizen bir C aracı; nokta sayısının N'nin polinomu olması (Ehrhart): üçgende N(N+1)/2, dörtyüzlüde N³/6 + N²/2 + N/3; j ≤ i/2 koşulunda yarı polinom; bant matriste parçalı polinom ve 5N − 6'nın ancak N ≥ 3'te tutması; erişimlerin ayak izi ve matris çarpımında her öğenin N kez kullanılması; Presburger aritmetiği ve karar verilebilirliği."
---

Faz 16'nın döngü dönüşümleri (Ders 16.17) ve bağımlılık analizi (Ders 16.18) her dönüşümü ayrı bir kural olarak ele alıyordu: döngü değiştirme (interchange) şu koşulda yasal, döngü kaydırma (skewing) şu durumda işe yarar, döngü birleştirme (fusion) şöyle yapılır. Her dönüşümün kendi yasallık denetimi, kendi kod üreticisi vardı ve dönüşümleri **bileştirmek** (önce kaydır, sonra değiştir, sonra döşe) her seferinde yeni bir özel durum demekti.

**Polihedral model** bütün bu dönüşümleri tek bir matematiksel çerçeveye koyuyor. Fikir Ders 6.28'in son bölümünde ortaya çıkmıştı: bir döngü yuvasının yürüttüğü iterasyonlar, bir tamsayı vektör kümesi; döngü sınırları afinse bu küme bir **çokyüzlünün** (polyhedron) tamsayı noktaları. Bir döngü dönüşümü, bu noktalara uygulanan bir afin fonksiyon; yasallığı, bir başka çokyüzlünün boş olup olmadığı; dönüştürülmüş kod, yeni çokyüzlüyü tarayan döngüler. Üç ders boyunca bu çerçeveyi kuracağız: bu ders kümeleri, 19.13 bağımlılıkları ve zamanlamaları, 19.14 kod üretimini.

---

## 1. Üç bileşen

Bir alt üçgen üzerinde önek toplamı:

```c
for (int i = 0; i <= N - 1; i++)
    for (int j = 0; j <= i; j++)
        A[i][j] = A[i][j - 1] + B[j];         /* S */
```

Polihedral model bu programı üç nesneyle tarif ediyor:

**İterasyon alanı.** `S` deyiminin çalıştığı (*i*, *j*) çiftleri: *D* = { (*i*, *j*) ∈ ℤ² | 0 ≤ *i* ≤ *N* − 1, 0 ≤ *j* ≤ *i* }. Döngü sınırları doğrusal eşitsizlikler; *N* bir **parametre** (derleme anında bilinmeyen ama döngü boyunca sabit bir tamsayı).

**Erişim fonksiyonları.** Her dizi erişimi, iterasyon vektöründen dizi indisine bir afin fonksiyon: `A[i][j]` için (*i*, *j*) ↦ (*i*, *j*), `A[i][j - 1]` için (*i*, *j*) ↦ (*i*, *j* − 1), `B[j]` için (*i*, *j*) ↦ (*j*).

**Zamanlama.** Her iterasyonun **ne zaman** çalıştığı: (*i*, *j*) ↦ (*i*, *j*), sözlüksel sırayla. Ders 19.13'ün konusu bu zamanlamayı değiştirmek: (*i*, *j*) ↦ (*j*, *i*) döngü değiştirme, (*i*, *j*) ↦ (*i* + *j*, *j*) kaydırma.

Bu üçlünün güzelliği, döngülerin **sözdiziminden** kurtulması. `for` döngüleri, `while` ile yazılmış eşdeğerleri ya da başka bir sırayla iç içe geçmiş halleri aynı üç nesneye iniyor. Bir derleyici bu nesneleri dönüştürüp sonra sıfırdan döngü yazıyor.

Modelin şartı **afinlik**: döngü sınırları, koşullar ve dizi indisleri döngü değişkenlerinin ve parametrelerin afin fonksiyonları olmalı (sabit katsayılarla toplam). `A[i * j]`, `A[B[i]]`, `for (j = 0; j < i * i; j++)` modelin dışında. Bu kısıtlar altında modellenebilen program parçalarına **statik kontrol parçası** (static control part, SCoP) deniyor; sayısal çekirdeklerin (matris işlemleri, şablon hesapları, görüntü filtreleri) büyük çoğunluğu SCoP.

## 2. Kısıt matrisi

`poli` aracı bir döngü yuvası tanımını okuyup iterasyon alanını kısıtlara çeviriyor:

```text
# ucgen.dongu: alt ucgen uzerinde bir onek toplami
parametre N
dongu i 0 N-1
dongu j 0 i
yaz A[i][j]   oku A[i][j-1]   oku B[j]
```

Her afin ifade bir katsayı vektörü; her sınır bir kısıt satırı: alt sınır *a* için *v* − *a* ≥ 0, üst sınır *b* için *b* − *v* ≥ 0. `max(a, b)` biçimli bir alt sınır **iki** kısıta açılıyor (*v* ≥ *a* ve *v* ≥ *b*); `min` da öyle. Sınırlar bu yüzden çokyüzlünün yüzleri, döngü yuvasının kendisi değil.

```c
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
```

```text
$ ./poli say ucgen.dongu
iterasyon alani (2 boyut, 1 parametre), 4 kisit:
  i >= 0
  -i + N - 1 >= 0
  j >= 0
  i - j >= 0
  N:             1       2       3       4       5       6
  nokta:         1       3       6      10      15      21
  Ehrhart polinomu (N = 1..3 noktasindan): 1/2·N^2 + 1/2·N
  N = 4..6 ile sinama: tutuyor (polinom)
```

Matris biçiminde, değişkenler (*i*, *j*, *N*, 1) sırasıyla:

$$
\begin{pmatrix} 1 & 0 & 0 & 0 \\ -1 & 0 & 1 & -1 \\ 0 & 1 & 0 & 0 \\ 1 & -1 & 0 & 0 \end{pmatrix}
\begin{pmatrix} i \\ j \\ N \\ 1 \end{pmatrix} \ge 0
$$

Ders 6.28'deki "döngü yuvası indeks uzayında" fikrinin genel hali: *A* **x** + *B* **n** + **c** ≥ 0, burada **x** iterasyon vektörü, **n** parametre vektörü.

## 3. Noktaları gezmek

Bir kısıt kümesinin tamsayı noktalarını **sözlüksel sırayla** gezmek, döngüyü çalıştırmak demek. Dıştaki değişkenler sabitlenince her kısıt içteki ilk değişken için bir alt ya da üst sınır veriyor: katsayısı pozitifse alt, negatifse üst. Birden çok alt sınırın en büyüğü, birden çok üst sınırın en küçüğü alınıyor; bölmelerde tavan ve taban dikkatle hesaplanıyor (negatif sayılarda C'nin `/`'si sıfıra doğru yuvarladığı için ayrı fonksiyonlar):

```c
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
```

Bu yöntem bir şart koşuyor: *k*. değişkenin sınırlarını veren kısıtlar daha **içteki** değişkenleri içermemeli. Kaynak koddan gelen bir döngü yuvası bunu kendiliğinden sağlıyor (bir döngünün sınırı yalnızca dıştaki değişkenlere bağlı). Dönüştürülmüş bir alanda sağlamıyor; Ders 19.14'te kısıtları Fourier–Motzkin eliminasyonuyla bu biçime getireceğiz.

`ciz` kipi iki boyutlu alanı ve yürütme sırasını gösteriyor:

```text
$ ./poli ciz ucgen.dongu 8
    j 01234567
i  0  0.......
i  1  12......
i  2  345.....
i  3  6789....
i  4  abcde...
i  5  fghijk..
i  6  lmnopqr.
i  7  stuvwxyz
36 nokta; karakter, noktanin yurutme sirasindaki yeri (0-9, a-z, sonra *)
```

Her karakter bir iterasyon, değeri onun kaçıncı çalıştığı. Satır satır, soldan sağa: sözlüksel sıra.

## 4. Kaç nokta? Ehrhart

Bir döngü yuvası kaç kez çalışıyor? Üçgende 1, 3, 6, 10, 15, 21: *N*(*N* + 1)/2. Bu bir rastlantı değil. **Ehrhart teoremi** (1962): köşeleri tamsayı olan bir çokyüzlü *P* için *t* · *P*'deki (*t* kat büyütülmüş) tamsayı noktalarının sayısı *t*'nin bir **polinomu**; derecesi çokyüzlünün boyutu, baş katsayısı hacmi. Parametrik döngü yuvaları için genellemesi (Clauss ve Loechner, 1998): nokta sayısı *N*'nin **parçalı yarı polinomu**.

`poli say`, *d* boyutlu bir alanın *N* = 1, ..., *d* + 1'deki nokta sayılarından Lagrange ara değerlemesiyle (Ders 12.7) *d*. dereceden bir polinom kuruyor ve onu üç yeni *N* değerinde sınıyor:

```c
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
```

```text
$ ./poli say dortyuzlu.dongu
  N:             1       2       3       4       5       6       7
  nokta:         1       4      10      20      35      56      84
  Ehrhart polinomu (N = 1..4 noktasindan): 1/6·N^3 + 1/2·N^2 + 1/3·N
  N = 5..7 ile sinama: tutuyor (polinom)
$ ./poli say matcarp.dongu
  nokta:         1       8      27      64     125     216     343
  Ehrhart polinomu (N = 1..4 noktasindan): N^3
  N = 5..7 ile sinama: tutuyor (polinom)
```

Dörtyüzlü (0 ≤ *k* ≤ *j* ≤ *i* < *N*): *N*(*N* + 1)(*N* + 2)/6, Ders 6.14'teki tekrarlı kombinasyon sayısı; baş katsayı 1/6, birim küpten kesilen dörtyüzlünün hacmi. Matris çarpımı: *N*³.

**Yarı polinom.** Bir kısıt rasyonel bir köşe üretirse sayı artık tek bir polinom değil:

```text
# yarim.dongu: j <= i/2
parametre N
dongu i 0 N-1
dongu j 0 i
kosul i - 2*j >= 0
```

```text
$ ./poli say yarim.dongu
iterasyon alani (2 boyut, 1 parametre), 5 kisit:
  i >= 0
  -i + N - 1 >= 0
  j >= 0
  i - j >= 0
  i - 2j >= 0
  N:             1       2       3       4       5       6
  nokta:         1       2       4       6       9      12
  Ehrhart polinomu (N = 1..3 noktasindan): 1/2·N^2 - 1/2·N + 1
  N = 4..6 ile sinama: TUTMUYOR
$ ./poli ciz yarim.dongu 9
    j 012345678
i  0  0........
i  1  1........
i  2  23.......
i  3  45.......
i  4  678......
i  5  9ab......
i  6  cdef.....
i  7  ghij.....
i  8  klmno....
```

Her satırda ⌊*i*/2⌋ + 1 nokta; toplam *N* çiftse *N*²/4 + *N*/2, tekse (*N* + 1)²/4. Tek bir formülle: *N*²/4 + *N*/2 + [*N* tek]/4. Katsayılardan biri *N*'nin **paritesine** göre değişiyor: bir **yarı polinom** (quasi-polynomial), dönemi 2. Çokyüzlünün köşelerinden biri (*N* − 1, (*N* − 1)/2) yalnızca tek *N*'de tamsayı; dönem, köşelerin paydalarının en küçük ortak katı.

**Parçalı polinom.** Bant matris çarpımı (her satırda köşegenin iki yanında ikişer öğe):

```text
# bant.dongu: bant matris, genislik 2
parametre N
dongu i 0 N-1
dongu j max(0, i-2) min(N-1, i+2)
yaz Y[i]  oku Y[i]  oku A[i][j-i]  oku X[j]
```

```text
$ ./poli say bant.dongu
  N:             1       2       3       4       5       6
  nokta:         1       4       9      14      19      24
  Ehrhart polinomu (N = 1..3 noktasindan): N^2
  N = 4..6 ile sinama: TUTMUYOR
$ ./poli say bant.dongu 3
  N:             3       4       5       6       7       8
  nokta:         9      14      19      24      29      34
  Ehrhart polinomu (N = 3..5 noktasindan): 5·N - 6
  N = 6..8 ile sinama: tutuyor (polinom)
$ ./poli ciz bant.dongu 8
    j 01234567
i  0  012.....
i  1  3456....
i  2  789ab...
i  3  .cdefg..
i  4  ..hijkl.
i  5  ...mnopq
i  6  ....rstu
i  7  .....vwx
```

*N* ≤ 3'te matrisin tamamı bandın içinde (*N*²), *N* ≥ 3'te bant tam genişlikte ve uçlarda kırpılıyor (5*N* − 6). Sayı, parametre uzayının farklı **odalarında** (chambers) farklı polinomlar. Bu, `max` ve `min` sınırlarının hangisinin etkin olduğunun *N*'ye bağlı olmasından geliyor. Barvinok'un algoritması (1994) sabit boyutta bu parçalı yarı polinomları polinom zamanda hesaplıyor; isl ve barvinok kütüphaneleri polihedral derleyicilerde bunu kullanıyor: bir döngünün kaç kez çalışacağını, bir dizinin kaç öğesine dokunulacağını, iki işlemcinin ne kadar veri paylaşacağını **sembolik** olarak bilmek.

## 5. Ayak izi

Erişim fonksiyonları iterasyon alanını dizi indislerine taşıyor; görüntü kümesinin boyu, o erişimin **ayak izi** (footprint): kaç farklı öğeye dokunulduğu.

```text
$ ./poli ayak ucgen.dongu 100
N = 100: 5050 iterasyon
  yaz A[i][j]: 5050 erisim, 5050 farkli oge
  oku A[i][j - 1]: 5050 erisim, 5050 farkli oge
  oku B[j]: 5050 erisim, 100 farkli oge
$ ./poli ayak matcarp.dongu 64
N = 64: 262144 iterasyon
  yaz C[i][j]: 262144 erisim, 4096 farkli oge
  oku C[i][j]: 262144 erisim, 4096 farkli oge
  oku A[i][k]: 262144 erisim, 4096 farkli oge
  oku B[k][j]: 262144 erisim, 4096 farkli oge
```

Matris çarpımında her dizi *N*³ kez erişiliyor ama yalnızca *N*² farklı öğesi var: her öğe *N* kez **yeniden kullanılıyor**. Faz 11.19'daki bloklamanın bütün kazancı bu yeniden kullanımı önbelleğe sığdırmaktı. Polihedral model bu sayıyı **hesaplayabiliyor**: erişim fonksiyonu (*i*, *j*, *k*) ↦ (*i*, *k*) *j* yönünde sabit (çekirdeği (0, 1, 0)), dolayısıyla `A[i][k]` her *j* turunda yeniden kullanılıyor. Bir döşemenin (tile) ayak izi de aynı şekilde sayılıyor: *B* × *B* × *B*'lik bir döşemede her dizi için *B*² öğe. Ders 19.14'te döşeme boyutunu bu hesapla seçeceğiz; Ders 19.19'da ise aynı seçimi ölçerek yapacağız.

## 6. Presburger aritmetiği

İterasyon alanları, erişim görüntüleri, bağımlılıklar (Ders 19.13) hep aynı türden kümeler: tamsayılar üzerinde, toplama, sabitle çarpma, karşılaştırma ve "ve/veya/değil/var/her" ile tanımlanan kümeler. Bu dil, **Presburger aritmetiği** (Mojżesz Presburger, 1929): çarpmasız doğal sayılar aritmetiğinin birinci mertebeden teorisi. Presburger'in ispatladığı şey şaşırtıcı: bu teori **karar verilebilir**. Her cümlesinin doğru mu yanlış mı olduğunu bir algoritma bulabiliyor. Çarpmayı eklemek (Peano aritmetiği) teoriyi karar verilemez yapıyor (Gödel, 1931; Ders 14.9'un sonuçlarının mantıktaki karşılığı).

Bu ayrım polihedral modelin sınırını tam olarak çiziyor. `A[i][j - 1]`, `j <= i`, `i - 2*j >= 0` Presburger'de; `A[i * j]`, `j <= i * i` değil. Afinlik şartı keyfi bir kısıtlama değil: modelin sorduğu her sorunun (bu iki iterasyon aynı öğeye dokunuyor mu? bu dönüşüm yasal mı? bu küme boş mu?) **cevaplanabilir** olmasının bedeli. Karmaşıklık yine de yüksek: Presburger cümlelerine karar vermek iki katlı üstel zaman alabiliyor (Fischer ve Rabin, 1974). Pratikte ise polihedral derleyicilerin karşılaştığı sorular küçük ve hızlı çözülüyor; Pugh'un **Omega testi** (1991) ve Verdoolaege'nin **isl** kütüphanesi (2010) bu soruları tamsayı kesinliğinde cevaplıyor. Bir sonraki ders bu cevapların en temel aracını, Fourier–Motzkin eliminasyonunu yazıyor.

---

## Alıştırmalar

**1** – `dongu i 0 N-1`, `dongu j i N-1`, `dongu k i j` alanının nokta sayısını `poli say` ile bul. Polinomu kombinatorik olarak açıkla.

**2** – Bir LU ayrışımının döngü yuvası `for k < N, for i in k+1..N-1, for j in k+1..N-1` biçiminde. İç deyim kaç kez çalışır? Baş katsayı neden 1/3?

**3** – `yarim.dongu`'da `kosul i - 3*j >= 0` olsaydı yarı polinomun dönemi ne olurdu? `poli say` ile N = 1..12 sayılarını alıp üç ayrı polinoma ayır.

**4** – `for (i = 0; i < N; i++) for (j = 0; j < M; j++) A[i + j] += B[i][j];` için `A`'nın ayak izi nedir? `poli`'ye ikinci bir parametre ekleyerek doğrula.

<details>
<summary>Cevaplar</summary>

**1** – 0 ≤ *i* ≤ *k* ≤ *j* ≤ *N* − 1: üç değişken, sıralı ve eşitliğe izin veren. Bu, *N* değerden tekrarlı 3'lü seçim: C(*N* + 2, 3) = *N*(*N* + 1)(*N* + 2)/6, dörtyüzlüyle aynı polinom (değişkenlerin adları ve sırası farklı, çokyüzlü birim kübün aynı altıda biri).

**2** – Σ_{k=0}^{N−1} (*N* − 1 − *k*)² = Σ_{m=0}^{N−1} *m*² = (*N* − 1)*N*(2*N* − 1)/6 = *N*³/3 − *N*²/2 + *N*/6. Baş katsayı 1/3, çünkü iterasyon alanı bir köşesi kesik bir piramit: (*k*, *i*, *j*) küpünün *i* > *k*, *j* > *k* bölgesi, hacmi küpün üçte biri. LU'nun 2*N*³/3 kayan nokta işlemi (bir çarpma, bir çıkarma) buradan geliyor.

**3** – *N* = 1..12 için sayılar 1, 2, 3, 5, 7, 9, 12, 15, 18, 22, 26, 30: farklar 1, 1, 2, 2, 2, 3, 3, 3, ... Her satırda ⌊*i*/3⌋ + 1 nokta; köşe (*N* − 1, (*N* − 1)/3) yalnızca *N* ≡ 1 (mod 3) için tamsayı: dönem 3. *N* mod 3'ün her değeri için ayrı bir ikinci dereceden polinom çıkıyor; baş katsayıları aynı (1/6, alanın hacmi), alt dereceli katsayılar dönemli.

**4** – `A[i + j]` için indisler 0'dan *N* + *M* − 2'ye: *N* + *M* − 1 farklı öğe, *NM* erişim. Erişim fonksiyonu (*i*, *j*) ↦ *i* + *j* bire bir değil; çekirdeği (1, −1) yönü: aynı köşegen üzerindeki iterasyonlar aynı öğeye dokunuyor. `poli`'de `parametre M` ekleyip `dongu j 0 M-1` yazmak ve `ayak` kipini iki parametreyle çalıştırmak gerekir (araç şu an tüm parametrelere aynı değeri veriyor; `main`'de `deger[nd + i]`'yi ayrı ayrı okumak küçük bir değişiklik).

</details>

---

## Kaynaklar

- Paul Feautrier ve Christian Lengauer, "Polyhedron Model", *Encyclopedia of Parallel Computing*, Springer, 2011.
- Eugène Ehrhart, "Sur les polyèdres rationnels homothétiques à n dimensions", *Comptes Rendus de l'Académie des Sciences* 254, 1962.
- Philippe Clauss ve Vincent Loechner, "Parametric Analysis of Polyhedral Iteration Spaces", *Journal of VLSI Signal Processing* 19(2), 1998.
- Alexander Barvinok, "A Polynomial Time Algorithm for Counting Integral Points in Polyhedra When the Dimension is Fixed", *Mathematics of Operations Research* 19(4), 1994.
- William Pugh, "The Omega Test: A Fast and Practical Integer Programming Algorithm for Dependence Analysis", *Supercomputing* 1991.
- Sven Verdoolaege, "isl: An Integer Set Library for the Polyhedral Model", *ICMS* 2010.
- Mojżesz Presburger, "Über die Vollständigkeit eines gewissen Systems der Arithmetik ganzer Zahlen, in welchem die Addition als einzige Operation hervortritt", 1929.
- Alexander Schrijver, *Theory of Linear and Integer Programming*, Wiley, 1986, Bölüm 7–8.

**Sıradaki ders:** Polihedral model 2. Bağımlılık çokyüzlüleri, Fourier–Motzkin eliminasyonu, afin zamanlamalar ve bir dönüşümün yasallığının bir çokyüzlünün boşluğuna indirgenmesi.

