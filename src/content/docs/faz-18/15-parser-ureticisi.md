---
title: "18.15 Vaka 5: parser üreticisi"
description: "Bir gramerden ayrıştırıcı üreten mini bir üretici: FIRST ve FOLLOW kümelerinin sabit nokta yinelemesiyle hesaplanması, LL(1) tablosu ve çakışmaların bildirilmesi; tablo ve yığınla çalışan, üretilmiş öngörülü bir ayrıştırıcı ve adım adım izi; sol özyinelemeli gramerin ve sarkan else'in LL(1) olmaması; aynı gramerlerin bison'daki LR(1) karşılığı ve LR tablo üretiminin ana hatları."
---

Ders 15.6'da MiniC'nin ayrıştırıcısını özyinelemeli inişle elle yazdık, Ders 15.11'de LR ayrıştırmanın kuramını kurduk, Ders 15.12'de bison'a bir LR ayrıştırıcı ürettirdik. Bu vaka, üreticinin içini açıyor: bir gramer dosyasını okuyup bir C ayrıştırıcısı yazan küçük bir **LL(1) ayrıştırıcı üreteci**. LL(1), LR'ye göre daha dar bir gramer sınıfı ama kuramı ve üretilen kodu bir derste baştan sona yazılabilecek kadar küçük; ANTLR'nin (LL(*)) ve birçok elle yazılmış ayrıştırıcının dayandığı yöntem.

---

## 1. Gramer dosyası

```text
# ifade.ll: sol ozyinelemesi kaldirilmis ifade grameri
E  -> T E2
E2 -> + T E2 | - T E2 | eps
T  -> F T2
T2 -> * F T2 | / F T2 | eps
F  -> ( E ) | sayi | ad
```

Faz 15'teki ifade grameri, **sol özyinelemesi kaldırılmış** haliyle: `E -> E + T` yerine `E -> T E2` ve `E2 -> + T E2 | eps`. Sol taraflarda geçen semboller ara semboller, geri kalanlar uç semboller (sözcükler); `eps` boş dizgi.

## 2. FIRST ve FOLLOW

Öngörülü bir ayrıştırıcı, bir ara sembolü açarken **bir sonraki sözcüğe bakarak** hangi kuralı uygulayacağına karar veriyor. Bunun için iki küme:

- **FIRST(α):** α'dan türetilebilen dizgilerin ilk sözcükleri (α boş dizgiye inebiliyorsa ayrıca "eps").
- **FOLLOW(A):** bir türetmede A'dan hemen sonra gelebilen sözcükler (başlangıç sembolünden sonra `$`, girdi sonu).

İkisi de bir denklem sisteminin en küçük çözümü ve Faz 16'daki veri akışı analizleri gibi **değişiklik kalmayana kadar yineleyerek** hesaplanıyor (Ders 17.8'deki Kleene yinelemesinin sonlu bir kafesteki hali: kümeler yalnızca büyüyor ve sözcük sayısıyla sınırlı):

```c
/* ---- FIRST ve FOLLOW: degisiklik kalmayana kadar yinele (Faz 16'daki sabit nokta) ---- */
static unsigned char first[EN_COK][EN_COK], follow[EN_COK][EN_COK], bosalir[EN_COK];
static int dizi_first(const int *s, int n, unsigned char *k) {   /* k |= FIRST(s); donus: s bos dizgiye inebilir mi */
    for (int i = 0; i < n; i++) {
        if (!ara[s[i]]) { k[s[i]] = 1; return 0; }
        for (int t = 0; t < ns; t++) if (first[s[i]][t]) k[t] = 1;
        if (!bosalir[s[i]]) return 0;
    }
    return 1;
}
static void first_follow(void) {
    int degisti = 1;
    while (degisti) {
        degisti = 0;
        for (int i = 0; i < nk; i++) {
            unsigned char k[EN_COK] = {0};
            int b = dizi_first(kural[i].sag, kural[i].n, k);
            int A = kural[i].sol;
            for (int t = 0; t < ns; t++) if (k[t] && !first[A][t]) { first[A][t] = 1; degisti = 1; }
            if (b && !bosalir[A]) { bosalir[A] = 1; degisti = 1; }
        }
    }
    follow[kural[0].sol][SON] = 1;                    /* baslangic sembolunden sonra girdi biter */
    degisti = 1;
    while (degisti) {
        degisti = 0;
        for (int i = 0; i < nk; i++)
            for (int j = 0; j < kural[i].n; j++) {
                int B = kural[i].sag[j];
                if (!ara[B]) continue;
                unsigned char k[EN_COK] = {0};
                int b = dizi_first(kural[i].sag + j + 1, kural[i].n - j - 1, k);
                if (b) for (int t = 0; t < ns; t++) if (follow[kural[i].sol][t]) k[t] = 1;
                for (int t = 0; t < ns; t++) if (k[t] && !follow[B][t]) { follow[B][t] = 1; degisti = 1; }
            }
    }
}
```

## 3. Tablo ve çakışmalar

LL(1) tablosu `M[A, a]`: A'yı açarken sıradaki sözcük *a* ise hangi kuralın uygulanacağı. Bir `A -> α` kuralı, FIRST(α)'daki her sözcüğün sütununa; α boşalabiliyorsa FOLLOW(A)'daki her sözcüğün sütununa yazılıyor:

```c
/* ---- tablo: M[A, a] = A -> alpha, a in FIRST(alpha) ya da (alpha bosalir ve a in FOLLOW(A)) ---- */
static int tablo[EN_COK][EN_COK], cakisma;
static void tablo_kur(int yaz) {
    for (int a = 0; a < ns; a++) for (int t = 0; t < ns; t++) tablo[a][t] = -1;
    cakisma = 0;
    for (int i = 0; i < nk; i++) {
        unsigned char k[EN_COK] = {0};
        int A = kural[i].sol;
        if (dizi_first(kural[i].sag, kural[i].n, k)) for (int t = 0; t < ns; t++) if (follow[A][t]) k[t] = 1;
        for (int t = 0; t < ns; t++) {
            if (!k[t]) continue;
            if (tablo[A][t] >= 0 && tablo[A][t] != i) {
                cakisma++;
                if (yaz) printf("CAKISMA: M[%s, %s] icin kural %d ve kural %d\n", sembol[A], sembol[t], tablo[A][t], i);
                continue;                                 /* ilk yazilan kalir */
            }
            tablo[A][t] = i;
        }
    }
}

static void kural_yaz(FILE *o, int i) {
    fprintf(o, "%s ->", sembol[kural[i].sol]);
    if (!kural[i].n) fprintf(o, " eps");
    for (int j = 0; j < kural[i].n; j++) fprintf(o, " %s", sembol[kural[i].sag[j]]);
}
static char *kume_metni(const unsigned char *k, int eps) {
    char *s; size_t n;
    FILE *o = open_memstream(&s, &n);
    int ilk = 1;
    fputc('{', o);
    for (int t = 0; t < ns; t++) if (k[t] && !ara[t]) { fprintf(o, "%s%s", ilk ? "" : ", ", sembol[t]); ilk = 0; }
    if (eps) fprintf(o, "%seps", ilk ? "" : ", ");
    fputc('}', o);
    fclose(o);
    return s;
}
```

Bir hücreye iki kural düşerse gramer **LL(1) değil**: tek bir sözcüğe bakarak karar verilemiyor.

```text
$ ll1 tablo ifade.ll
       FIRST                        FOLLOW
E      {(, sayi, ad}                {$, )}
E2     {+, -, eps}                  {$, )}
T      {(, sayi, ad}                {$, +, -, )}
T2     {*, /, eps}                  {$, +, -, )}
F      {(, sayi, ad}                {$, +, -, *, /, )}

LL(1) tablosu (hucrede kural numarasi):
          $    +    -    *    /    (    ) sayi   ad
E         .    .    .    .    .    0    .    0    0
E2        3    1    2    .    .    .    3    .    .
T         .    .    .    .    .    4    .    4    4
T2        7    7    7    5    6    .    7    .    .
F         .    .    .    .    .    8    .    9   10

 0: E -> T E2
 1: E2 -> + T E2
 2: E2 -> - T E2
 3: E2 -> eps
 4: T -> F T2
 5: T2 -> * F T2
 6: T2 -> / F T2
 7: T2 -> eps
 8: F -> ( E )
 9: F -> sayi
10: F -> ad
gramer LL(1)
```

FIRST(E2) = {+, -, eps}: E2 boş dizgiye inebiliyor; bu yüzden `E2 -> eps` kuralı FOLLOW(E2) = {$, )} sütunlarına yazıldı. Tabloda hiçbir hücrede iki kural yok.

Sol özyinelemeli özgün gramer:

```text
# sol.ll: sol ozyinelemeli ayni gramer
E -> E + T | E - T | T
T -> T * F | T / F | F
F -> ( E ) | sayi | ad
```

```text
$ ll1 tablo sol.ll
CAKISMA: M[E, (] icin kural 0 ve kural 1
CAKISMA: M[E, sayi] icin kural 0 ve kural 1
CAKISMA: M[E, ad] icin kural 0 ve kural 1
CAKISMA: M[E, (] icin kural 0 ve kural 2
CAKISMA: M[E, sayi] icin kural 0 ve kural 2
CAKISMA: M[E, ad] icin kural 0 ve kural 2
CAKISMA: M[T, (] icin kural 3 ve kural 4
CAKISMA: M[T, sayi] icin kural 3 ve kural 4
```

`E -> E + T` ve `E -> T`'nin FIRST kümeleri aynı ({(, sayı, ad}); her biri E'nin bütün sütunlarında çakışıyor. Sol özyinelemeli bir gramer **hiçbir zaman** LL(*k*) değil: `E`'yi açarken `E -> E + T`'yi seçmek, hiçbir sözcük tüketmeden yeniden `E`'yi açmak demek; ayrıştırıcı sonsuz döngüye girer. Ders 15.6'da sol özyinelemeyi bir döngüyle (`while (sozcuk == '+')`) ortadan kaldırmamızın nedeni.

Sarkan `else` (Ders 14.8'deki belirsizlik):

```text
# eger.ll: sarkan else
S -> if k then S Y | x
Y -> else S | eps
```

```text
$ ll1 tablo eger.ll
       FIRST                        FOLLOW
S      {if, x}                      {$, else}
Y      {else, eps}                  {$, else}
CAKISMA: M[Y, else] icin kural 2 ve kural 3

LL(1) tablosu (hucrede kural numarasi):
          $   if    k then    x else
S         .    0    .    .    1    .
Y         3    .    .    .    .    2

 0: S -> if k then S Y
 1: S -> x
 2: Y -> else S
 3: Y -> eps
gramer LL(1) DEGIL
```

`M[Y, else]`'de iki kural: `Y -> else S` ve `Y -> eps` (çünkü `else` FOLLOW(Y)'de: iç içe bir `if`'in Y'sinden sonra dıştakinin `else`'i gelebilir). Gramer belirsiz; LL(1) olamaz. Üretici ilk yazılan kuralı tutuyor (`else S`): `else` en yakın `if`'e bağlanıyor. C'nin seçimi de bu; bison da aynı seçimi yapıyor (aşağıda).

## 4. Üretilen ayrıştırıcı

```text
$ ll1 uret ifade.ll ifd > ifd.c
```

```c
/* ifd: ifade.ll grameri icin ll1 ile uretildi: 11 kural, 5 ara sembol, 9 uc sembol. */
#include <stdio.h>
#include <string.h>
static const char *const ifd_sembol[14] = {"E", "E2", "T", "T2", "F", "$", "+", "-", "*", "/", "(", ")", "sayi", "ad"};
static const unsigned char ifd_ara[14] = {1,1,1,1,1,0,0,0,0,0,0,0,0,0};
static const signed char ifd_kural[11][17] = {   /* uzunluk, sag taraf */
    {2, 2, 1},   /* E -> T E2 */
    {3, 6, 2, 1},   /* E2 -> + T E2 */
    {3, 7, 2, 1},   /* E2 -> - T E2 */
    {0},   /* E2 -> eps */
    {2, 4, 3},   /* T -> F T2 */
    {3, 8, 4, 3},   /* T2 -> * F T2 */
    {3, 9, 4, 3},   /* T2 -> / F T2 */
    {0},   /* T2 -> eps */
    {3, 10, 0, 11},   /* F -> ( E ) */
    {1, 12},   /* F -> sayi */
    {1, 13},   /* F -> ad */
};
```

Gramerin kendisi veriye dönüştü: semboller, kurallar (her biri bir uzunluk ve sağ taraf) ve tablo. Ayrıştırıcı ise gramerden bağımsız bir döngü:

```c
static int ifd_ayristir(const int *girdi, int iz) {
    int yigin[1024], sp = 0, i = 0;
    yigin[sp++] = 5; yigin[sp++] = 0;
    while (sp) {
        int X = yigin[--sp], a = girdi[i];
        if (!ifd_ara[X]) {
            if (X != a) { if (iz) printf("  hata: '%s' bekleniyordu, '%s' bulundu\n", ifd_sembol[X], ifd_sembol[a]); return 0; }
            if (iz && X != 5) printf("  eslestir %s\n", ifd_sembol[X]);
            i++;
            continue;
        }
        int k = ifd_tablo[X][a];
        if (k < 0) { if (iz) printf("  hata: %s icin '%s' ile baslayan kural yok\n", ifd_sembol[X], ifd_sembol[a]); return 0; }
        if (iz) { printf("  %s ->", ifd_sembol[X]); if (!ifd_kural[k][0]) printf(" eps"); for (int j = 1; j <= ifd_kural[k][0]; j++) printf(" %s", ifd_sembol[ifd_kural[k][j]]); printf("\n"); }
        for (int j = ifd_kural[k][0]; j >= 1; j--) yigin[sp++] = ifd_kural[k][j];   /* sag tarafi ters sirayla it */
    }
    return 1;
}
```

Bir yığın, başta `$` ve başlangıç sembolü. Yığının tepesinde bir uç sembol varsa sıradaki sözcükle eşleşmeli; bir ara sembol varsa tablodan bir kural seçilip sağ tarafı **ters sırayla** yığına itiliyor (ilk sembol tepede kalsın diye). Ders 14.9'daki yığınlı otomatın ta kendisi: tablo, otomatın geçiş fonksiyonu.

```text
$ ./surucu "ad + sayi * ad" iz
  E -> T E2
  T -> F T2
  F -> ad
  eslestir ad
  T2 -> eps
  E2 -> + T E2
  eslestir +
  T -> F T2
  F -> sayi
  eslestir sayi
  T2 -> * F T2
  eslestir *
  F -> ad
  eslestir ad
  T2 -> eps
  E2 -> eps
"ad + sayi * ad": kabul
```

İz, girdinin **en soldaki türetmesi**: her satır ya bir kural uygulaması ya da bir sözcük eşleşmesi. Hatalı girdiler:

```text
$ ./surucu "ad + * sayi" iz
  E -> T E2
  T -> F T2
  F -> ad
  eslestir ad
  T2 -> eps
  E2 -> + T E2
  eslestir +
  hata: T icin '*' ile baslayan kural yok
"ad + * sayi": RED
$ ./surucu "( ad + sayi" iz
  E2 -> eps
  hata: ')' bekleniyordu, '$' bulundu
"( ad + sayi": RED
```

LL(1) ayrıştırıcının hata bildirimi kesin: hata, girdinin geçerli bir önekinden çıkılan **ilk** sözcükte bulunuyor ("doğru önek özelliği"). Mesajları iyileştirmek tablodan "bu durumda hangi sözcükler beklenirdi" listesini çıkarmakla mümkün (o satırdaki dolu sütunlar).

Bu ayrıştırıcı yalnızca tanıyor; bir ağaç kurmuyor. Ağaç kurmak için her kurala bir **eylem** bağlamak gerekiyor (yacc'ın `{ $$ = ... }`'si gibi); Ders 18.14'teki sözcük çözümleyicide eylemleri bilerek dışarıda bırakmıştık, burada da öyle. Elle yazılmış bir özyinelemeli inişli ayrıştırıcının (Ders 15.6) yaptığı her işi tablo tabanlı bir sürücü de yapabilir; özyinelemeli iniş ise aynı tablonun **koda gömülmüş** hali: her ara sembol bir fonksiyon, her tablo satırı bir `switch`. Ders 18.11'deki "switch ya da tablo" karşılaştırmasının ayrıştırıcılardaki karşılığı.

## 5. LR: ana hatlar

LR ayrıştırıcılar (Ders 15.11) daha geniş bir gramer sınıfını kabul ediyor: sol özyineleme sorun değil, karar bir kuralın **sonunda** (indirgeme anında) veriliyor, başında değil. Aynı gramerler bison'da (LALR(1)):

```text
/* sol.y: sol.ll'deki sol ozyinelemeli gramer, bison icin (Ders 18.15) */
%token SAYI AD
%%
E : E '+' T | E '-' T | T ;
T : T '*' F | T '/' F | F ;
F : '(' E ')' | SAYI | AD ;
%%
```

```text
$ bison -v sol.y && grep -c "^state " sol.output
18
$ bison -v eger.y
eger.y: conflicts: 1 shift/reduce
```

Sol özyinelemeli gramer bison için sorunsuz: 18 durumlu bir otomat, çakışma yok. Sarkan `else` ise yine bir çakışma (kaydır/indirge): bison varsayılan olarak **kaydırmayı** seçiyor, yani `else`'i en yakın `if`'e bağlıyor; LL(1) üretecimizin seçimiyle aynı sonuç.

Bir LR tablosunun üretimi:

1. Gramerin **LR(0) öğelerini** kur (kuralın içinde bir nokta: `E -> E . + T`).
2. Öğe kümelerinin **kanonik topluluğunu** kur: her küme bir durum, `kapanis` ve `git` işlemleriyle (Ders 15.11'deki 12 durum). Bu, bir alt küme yapısı: Ders 18.12'deki NFA→DFA dönüşümünün gramerlerdeki karşılığı.
3. Her durum için **eylem tablosu**: kaydır (`git` kenarı bir uç sembolle), indirge (nokta sonda ve sözcük FOLLOW'da: SLR; ya da öğenin kendi bakış kümesinde: LR(1), LALR(1)), kabul.
4. **Git tablosu**: ara semboller üzerindeki geçişler.
5. Çakışmaları bildir; öncelik ve birleşme bildirimleriyle (`%left '+'`) çöz.

Sürücü yine gramerden bağımsız bir döngü ve bir yığın; tablo yine veri. LL(1) üretecindeki her parçanın (sabit nokta hesapları, tablo, çakışma bildirimi, sürücü) bir LR karşılığı var; fark, durumların sembol yerine öğe kümeleri olması. Bir LALR(1) üreteci bu dersin üretecinin birkaç katı uzunlukta (bison'un kaynağı on binlerce satır), ama yapısı aynı.

---

## Alıştırmalar

**1** – `ifade.ll`'ye üs alma işleci `^` ekle (sağa birleşen, `*`'dan önce gelen). Gramer LL(1) kalır mı?

**2** – `S -> a b | a c` grameri neden LL(1) değil? Sol çarpanlara ayırma (left factoring) ile LL(1) hale getir.

**3** – LL(1) tablosu ara sembol × uç sembol boyutunda. Üretilen `ifd_tablo` neden 14 × 14? Ne kadarı boşa gidiyor?

**4** – Üretilen ayrıştırıcının yığını 1024 elemanlı. Hangi girdi onu taşırır? Bunu üreticide nasıl önlersin?

<details>
<summary>Cevaplar</summary>

**1** – `F -> P F2`, `F2 -> ^ F | eps`, `P -> ( E ) | sayi | ad` (sağa birleşme sağ özyinelemeyle: `F2 -> ^ F`). FIRST(F2) = {^, eps}, FOLLOW(F2) = FOLLOW(F) ∪ ... içinde `^` yok; çakışma yok, gramer LL(1) kalır.

**2** – İki kuralın FIRST kümeleri ({a}) çakışıyor. `S -> a S2`, `S2 -> b | c`: ortak önek bir kez yazılıp kararı bir sonraki sözcüğe erteliyoruz.

**3** – Üretici tabloyu bütün semboller × bütün semboller olarak yazıyor (5 ara + 9 uç = 14). Uç sembol satırları (9 satır) hep boş, ara sembol sütunları (5 sütun) hep boş: 196 hücrenin yalnızca 5 × 9 = 45'i anlamlı. Ara sembol × uç sembol boyutunda ayrı numaralandırmayla tablo dörtte birine iner.

**4** – Yığın derinliği iç içe yapıların derinliğiyle büyüyor: 1000 tane iç içe parantez (`( ( ( ... ad ... ) ) )`) her `(` için `)`, `E2`, `T2` gibi sembolleri yığında bırakıyor ve taşırıyor. Üretici yığına itmeden önce sınırı denetleyip bir hata döndürmeli (bir derleyicinin hiçbir girdide çökmemesi; Ders 18.11'deki sınır denetimi) ya da yığını dinamik büyütmeli.

</details>

---

## Kaynaklar

- Alfred V. Aho, Monica S. Lam, Ravi Sethi ve Jeffrey D. Ullman, *Compilers: Principles, Techniques, and Tools*, 2. baskı, 2006, Bölüm 4.4 (LL(1)) ve 4.5–4.7 (LR).
- Philip M. Lewis II ve Richard E. Stearns, "Syntax-Directed Transduction", *Journal of the ACM* 15(3), 1968 (LL).
- Donald E. Knuth, "On the Translation of Languages from Left to Right", *Information and Control* 8(6), 1965 (LR).
- Terence Parr ve Kathleen Fisher, "LL(*): The Foundation of the ANTLR Parser Generator", *PLDI* 2011.
- GNU Bison kılavuzu, "The Bison Parser Algorithm" ve "Shift/Reduce Conflicts".

**Sıradaki ders:** Vaka 6: hesaplama çekirdeği DSL'i. Vektör ifadelerini döngülere ve NEON komutlarına çeviren bir DSL; skaler ve vektör çıktılar; indirgemelerde çoklu biriktiricilerle 12 kata varan hızlanma.
