---
title: "15.6 Özyinelemeli iniş"
description: "Bir grameri doğrudan bir ayrıştırıcıya çevirmek: her değişken bir fonksiyon, her alternatif bir sonraki token'a bakan bir dal, her uç simge bir eşleştirme; EBNF'teki { } ve [ ]'nin döngü ve if olarak karşılıkları; çağrı izini yazan bir özyinelemeli iniş ayrıştırıcısı; LL(1) koşulu ve FIRST/FOLLOW kümelerini sabit noktaya kadar hesaplayıp LL(1) tablosunu kuran ve çakışmaları bulan bir C programı; sol özyinelemenin 4 çakışması, sol çarpanlara ayırma ve sallanan else'in kaçınılmaz çakışması; aynı girdinin açık bir yığınla, tablo güdümlü ayrıştırılması ve bunun özyinelemeli inişle adım adım aynı olması; ve MiniC'nin ayrıştırıcısının LL(1)'den saptığı tek yer."
---

Ders 14.7'de bir dizgiyi bir gramere göre ayrıştıran küçük bir program yazmıştık, Ders 14.9'da ise bunun bir yığınlı otomat olduğunu görmüştük. Bu derste o fikri sistemli bir yönteme çeviriyoruz: **özyinelemeli iniş** (recursive descent). GCC'nin, Clang'ın, Go'nun, Rust'ın, V8'in ve TypeScript'in ayrıştırıcıları bu yöntemle elle yazılmış. Yöntem neredeyse mekanik: gramerin her kuralı bir fonksiyona dönüşüyor. Ama her gramer buna uygun değil, ve hangilerinin uygun olduğunu söyleyen kesin bir ölçüt var: **LL(1)**.

---

## 1. Gramerden fonksiyona

Çeviri kuralları:

| gramerde | ayrıştırıcıda |
|---|---|
| değişken `A` | `void A(void)` fonksiyonu |
| `A → α \| β` | bir sonraki token'a bakan bir `if`/`switch`: hangisi `α` ile başlayabilir, hangisi `β` ile |
| uç simge `x` | `eslestir(x)`: bir sonraki token `x` değilse hata, öyleyse ilerle |
| değişken `B` (sağ tarafta) | `B()` çağrısı |
| EBNF `{ x }` | `while (bir sonraki token x ile başlayabilir) { x }` |
| EBNF `[ x ]` | `if (bir sonraki token x ile başlayabilir) { x }` |

"Bir sonraki token"a **ileri bakış** (lookahead) deniyor. Ayrıştırıcı hiçbir zaman geri dönmüyor: bir alternatife bir kez girdiyse o alternatifi bitirmek zorunda. Bu yüzden ileri bakış, doğru alternatifi her zaman **tek başına** belirleyebilmeli.

Ders 14.8'deki katmanlı ifade gramerinin sol özyinelemesiz biçimi:

```c
/* inis.c: ayni LL(1) gramer icin ozyinelemeli inis ayristiricisi. Her degisken bir fonksiyon;
   hangi kuralin secilecegine bir sonraki token'a (ileri bakis) bakarak karar veriliyor.
     E  -> T E'          E' -> + T E' | - T E' | ε
     T  -> F T'          T' -> * F T' | / F T' | ε
     F  -> ( E ) | sayi | ad | - F                                    */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static char *tok[64]; static int n, i, d;
static const char *bak(void) { return i < n ? tok[i] : "$"; }
static void iz(const char *kural) { printf("%*s%s\n", d * 2, "", kural); }
static void eslestir(const char *t) {
    if (strcmp(bak(), t)) { printf("HATA: '%s' bekleniyordu, '%s' geldi\n", t, bak()); exit(1); }
    i++;
}

static void E(void); static void E_(void); static void T(void); static void T_(void); static void F(void);

static void E(void)  { iz("E -> T E'"); d++; T(); E_(); d--; }
static void E_(void) {
    if (!strcmp(bak(), "+") || !strcmp(bak(), "-")) {       /* FIRST(+ T E') = {+}, FIRST(- T E') = {-} */
        char op[2] = { bak()[0], 0 };
        iz(op[0] == '+' ? "E' -> + T E'" : "E' -> - T E'"); d++; eslestir(op); T(); E_(); d--;
    } else iz("E' -> ε");                                  /* FOLLOW(E') = { ), $ } */
}
static void T(void)  { iz("T -> F T'"); d++; F(); T_(); d--; }
static void T_(void) {
    if (!strcmp(bak(), "*") || !strcmp(bak(), "/")) {
        char op[2] = { bak()[0], 0 };
        iz(op[0] == '*' ? "T' -> * F T'" : "T' -> / F T'"); d++; eslestir(op); F(); T_(); d--;
    } else iz("T' -> ε");
}
static void F(void) {
    const char *t = bak();
    if (!strcmp(t, "(")) { iz("F -> ( E )"); d++; eslestir("("); E(); eslestir(")"); d--; }
    else if (!strcmp(t, "sayi")) { iz("F -> sayi"); eslestir("sayi"); }
    else if (!strcmp(t, "ad")) { iz("F -> ad"); eslestir("ad"); }
    else if (!strcmp(t, "-")) { iz("F -> - F"); d++; eslestir("-"); F(); d--; }
    else { printf("HATA: F bekleniyordu, '%s' geldi\n", t); exit(1); }
}

int main(int argc, char **argv) {
    char girdi[256];
    strcpy(girdi, argc > 1 ? argv[1] : "sayi * ( ad - sayi )");
    for (char *t = strtok(girdi, " "); t; t = strtok(NULL, " ")) tok[n++] = t;
    E();
    eslestir("$");
    printf("kabul\n");
}
```

```
$ ./inis "sayi * ( ad - sayi )"
E -> T E'
  T -> F T'
    F -> sayi
    T' -> * F T'
      F -> ( E )
        E -> T E'
          T -> F T'
            F -> ad
            T' -> ε
          E' -> - T E'
            T -> F T'
              F -> sayi
              T' -> ε
            E' -> ε
      T' -> ε
  E' -> ε
kabul
```

Girintili iz, **ayrıştırma ağacının** ta kendisi: her satır bir düğüm, girinti derinlik. Fonksiyonların çağrı yığını, ağacın kökten o anki düğüme giden yolu.

Hata da kendiliğinden çıkıyor: bir fonksiyon, ileri bakışın hiçbir alternatifle başlayamadığını gördüğünde neyi beklediğini biliyor.

```
$ ./inis "sayi + * ad"
E -> T E'
  T -> F T'
    F -> sayi
    T' -> ε
  E' -> + T E'
    T -> F T'
HATA: F bekleniyordu, '*' geldi
```

---

## 2. LL(1) koşulu

`E'` fonksiyonu `+` görünce `E' → + T E'` alternatifini, `-` görünce `E' → - T E'`'yi seçiyor. Ama **başka bir şey** görünce `E' → ε`'yi seçiyor. Bu güvenli mi? Ancak `E'`'nin ardından gelebilecek token'lar (`)` ve dosya sonu) `+` ve `-`'den farklıysa. İki kümeye ihtiyacımız var:

- **FIRST(α)**: `α`'dan türetilen dizgilerin **ilk** uç simgeleri; `α` boş dizgiyi türetebiliyorsa `ε` de.
- **FOLLOW(A)**: bir türetmede `A`'nın hemen **ardından** gelebilecek uç simgeler; `A` en sonda olabiliyorsa `$` (dosya sonu).

Bir gramer **LL(1)**'dir, eğer her `A → α | β` için:

1. FIRST(α) ve FIRST(β) ayrık (iki alternatif aynı token'la başlayamıyor), ve
2. `β` boş dizgiyi türetebiliyorsa, FIRST(α) ve FOLLOW(A) ayrık (`ε`'yi seçmekle `α`'yı seçmek karışmıyor).

İsim: soldan sağa okuyan (**L**eft-to-right), en soldaki türetmeyi kuran (**L**eftmost), **1** token ileri bakan.

İki kümeyi de **sabit noktaya kadar yineleyerek** hesaplıyoruz (Ders 14.5'teki Moore algoritması ve 14.7'deki türetme gibi): her kural, kümelere bir şey ekleyebildiği sürece kuralları tekrar tekrar uygula.

- FIRST: `A → X₁X₂…Xₙ` için `FIRST(X₁)`'i `FIRST(A)`'ya ekle; `X₁` boşu türetebiliyorsa `FIRST(X₂)`'yi de, ve böyle devam. Hepsi boşu türetebiliyorsa `ε`'yi de.
- FOLLOW: `A → αBβ` için `FIRST(β) - {ε}`'yu `FOLLOW(B)`'ye ekle; `β` boşu türetebiliyorsa `FOLLOW(A)`'yı da.

Kümeler yalnızca büyüyor ve sonlu, dolayısıyla yineleme bitiyor. Bu iki kümeden **LL(1) tablosu** çıkıyor: `M[A, a]`, `A`'yı genişletirken ileri bakış `a` ise kullanılacak kural. Bir hücreye iki kural düşüyorsa gramer LL(1) değil.

```c
/* ll1.c: bir gramerin FIRST ve FOLLOW kumelerini hesaplar, LL(1) tablosunu kurar ve cakismalari bulur. */
#include <stdbool.h>
#include <stdio.h>
#include <string.h>

enum { AZ = 64 };
static char simge[AZ][16]; static int sn;      /* butun simgeler; 0: ε, 1: $ */
static bool degisken[AZ];
static int kural_sol[AZ], kural_sag[AZ][8], kural_n[AZ], kn;
static bool first[AZ][AZ], follow[AZ][AZ];     /* first[X][a]: a in FIRST(X); a == 0: ε */

static int bul(const char *s) {
    for (int i = 0; i < sn; i++) if (!strcmp(simge[i], s)) return i;
    strcpy(simge[sn], s);
    return sn++;
}

/* ---- gramer: "A -> x B | y" satirlari; sag tarafi bos olan alternatif ε ---- */
static void gramer_oku(const char *metin) {
    sn = 0; kn = 0; memset(degisken, 0, sizeof degisken);
    bul("ε"); bul("$");
    char kopya[2048]; strcpy(kopya, metin);
    for (char *satir = strtok(kopya, "\n"); satir; satir = strtok(NULL, "\n")) {
        char *ok = strstr(satir, "->");
        char sol[16]; sscanf(satir, "%15s", sol);
        int A = bul(sol); degisken[A] = true;
        char *p = ok + 2;
        for (;;) {
            kural_sol[kn] = A; kural_n[kn] = 0;
            char tok[16]; int n;
            while (sscanf(p, "%15s%n", tok, &n) == 1 && strcmp(tok, "|")) {
                if (strcmp(tok, "ε")) kural_sag[kn][kural_n[kn]++] = bul(tok);
                p += n;
            }
            kn++;
            if (sscanf(p, "%15s%n", tok, &n) == 1) p += n; else break;
        }
    }
}

/* ---- FIRST: sabit noktaya kadar yinele ---- */
static bool dizi_first(int *x, int n, bool *sonuc) {   /* FIRST(x1...xn); ε uretebiliyorsa true */
    for (int i = 0; i < n; i++) {
        for (int a = 1; a < sn; a++) if (first[x[i]][a]) sonuc[a] = true;
        if (!first[x[i]][0]) return false;
    }
    return true;
}

static void first_hesapla(void) {
    memset(first, 0, sizeof first);
    for (int a = 0; a < sn; a++) if (!degisken[a]) first[a][a] = true;
    for (bool degisti = true; degisti; ) {
        degisti = false;
        for (int r = 0; r < kn; r++) {
            bool s[AZ] = {0};
            bool eps = dizi_first(kural_sag[r], kural_n[r], s);
            int A = kural_sol[r];
            for (int a = 1; a < sn; a++) if (s[a] && !first[A][a]) first[A][a] = degisti = true;
            if (eps && !first[A][0]) first[A][0] = degisti = true;
        }
    }
}

/* ---- FOLLOW: A -> αBβ ise FIRST(β) - ε ⊆ FOLLOW(B); β ε uretebiliyorsa FOLLOW(A) ⊆ FOLLOW(B) ---- */
static void follow_hesapla(void) {
    memset(follow, 0, sizeof follow);
    follow[kural_sol[0]][1] = true;              /* baslangic simgesinin ardinda $ */
    for (bool degisti = true; degisti; ) {
        degisti = false;
        for (int r = 0; r < kn; r++)
            for (int i = 0; i < kural_n[r]; i++) {
                int B = kural_sag[r][i];
                if (!degisken[B]) continue;
                bool s[AZ] = {0};
                bool eps = dizi_first(kural_sag[r] + i + 1, kural_n[r] - i - 1, s);
                if (eps) for (int a = 1; a < sn; a++) if (follow[kural_sol[r]][a]) s[a] = true;
                for (int a = 1; a < sn; a++) if (s[a] && !follow[B][a]) follow[B][a] = degisti = true;
            }
    }
}

static void kume_yaz(const char *ad, int X, bool k[AZ][AZ]) {
    printf("  %s(%s) = {", ad, simge[X]);
    bool ilk = true;
    for (int a = 0; a < sn; a++) if (k[X][a] && (a == 0 || !degisken[a])) { printf("%s%s", ilk ? " " : ", ", simge[a]); ilk = false; }
    printf(" }\n");
}

static void kural_yaz(int r) {
    printf("%s ->", simge[kural_sol[r]]);
    if (!kural_n[r]) printf(" ε");
    for (int i = 0; i < kural_n[r]; i++) printf(" %s", simge[kural_sag[r][i]]);
}

/* ---- LL(1) tablosu: M[A][a] = A -> α, a ∈ FIRST(α), ya da α ε uretiyorsa a ∈ FOLLOW(A) ---- */
static int M[AZ][AZ];

/* ---- tablo gudumlu LL(1) ayristirma: acik bir yigin, her adimda M[tepe, girdi] ---- */
static void ayristir(const char *girdi) {
    int g[64], gn = 0; char kopya[256]; strcpy(kopya, girdi);
    for (char *t = strtok(kopya, " "); t; t = strtok(NULL, " ")) g[gn++] = bul(t);
    g[gn++] = 1;                                 /* $ */
    int yigin[64], yn = 0, i = 0;
    yigin[yn++] = 1; yigin[yn++] = kural_sol[0];  /* $ S */
    printf("  %-26s %-24s %s\n", "yigin (tepe sagda)", "girdi", "eylem");
    while (yn) {
        char y[128] = "", gi[128] = "";
        for (int j = 0; j < yn; j++) { strcat(y, simge[yigin[j]]); strcat(y, " "); }
        for (int j = i; j < gn; j++) { strcat(gi, simge[g[j]]); strcat(gi, " "); }
        printf("  %-26s %-24s ", y, gi);
        int X = yigin[--yn];
        if (!degisken[X]) {
            if (X != g[i]) { printf("HATA: '%s' bekleniyordu\n", simge[X]); return; }
            printf(X == 1 ? "kabul\n" : "eslestir\n");
            i++;
            continue;
        }
        int r = M[X][g[i]];
        if (r < 0) { printf("HATA: M[%s, %s] bos\n", simge[X], simge[g[i]]); return; }
        kural_yaz(r); printf("\n");
        for (int j = kural_n[r] - 1; j >= 0; j--) yigin[yn++] = kural_sag[r][j];   /* sag tarafi ters sirayla it */
    }
}

static void tablo(const char *ad, const char *metin, const char *girdi) {
    gramer_oku(metin);
    first_hesapla(); follow_hesapla();
    printf("== %s\n", ad);
    for (int X = 0; X < sn; X++) if (degisken[X]) kume_yaz("FIRST", X, first);
    for (int X = 0; X < sn; X++) if (degisken[X]) kume_yaz("FOLLOW", X, follow);
    memset(M, -1, sizeof M);
    int cakisma = 0;
    for (int r = 0; r < kn; r++) {
        bool s[AZ] = {0};
        int A = kural_sol[r];
        if (dizi_first(kural_sag[r], kural_n[r], s))
            for (int a = 1; a < sn; a++) if (follow[A][a]) s[a] = true;
        for (int a = 1; a < sn; a++) {
            if (!s[a] || degisken[a]) continue;
            if (M[A][a] >= 0) {
                printf("  CAKISMA M[%s, %s]: ", simge[A], simge[a]);
                kural_yaz(M[A][a]); printf("  ile  "); kural_yaz(r); printf("\n");
                cakisma++;
            } else M[A][a] = r;
        }
    }
    if (!cakisma) {
        printf("  LL(1) tablosu (%d kural, cakisma yok):\n", kn);
        for (int A = 0; A < sn; A++) if (degisken[A])
            for (int a = 1; a < sn; a++) if (M[A][a] >= 0) { printf("    M[%s, %s] = ", simge[A], simge[a]); kural_yaz(M[A][a]); printf("\n"); }
        if (girdi) { printf("  '%s' ayristirmasi:\n", girdi); ayristir(girdi); }
    }
    printf("\n");
}

int main(void) {
    tablo("sol ozyinelemeli ifade grameri",
          "E -> E + T | T\n"
          "T -> T * F | F\n"
          "F -> ( E ) | sayi\n", NULL);
    tablo("sol ozyineleme kaldirilmis ifade grameri",
          "E -> T E'\n"
          "E' -> + T E' | - T E' | ε\n"
          "T -> F T'\n"
          "T' -> * F T' | / F T' | ε\n"
          "F -> ( E ) | sayi | ad | - F\n", "sayi * ( ad - sayi )");
    tablo("sallanan else (sol carpanlarina ayrilmis)",
          "S -> if E S S' | x\n"
          "S' -> else S | ε\n"
          "E -> k\n", NULL);
}
```

```
$ ./ll1
== sol ozyinelemeli ifade grameri
  FIRST(E) = { (, sayi }
  FIRST(T) = { (, sayi }
  FIRST(F) = { (, sayi }
  FOLLOW(E) = { $, +, ) }
  FOLLOW(T) = { $, +, *, ) }
  FOLLOW(F) = { $, +, *, ) }
  CAKISMA M[E, (]: E -> E + T  ile  E -> T
  CAKISMA M[E, sayi]: E -> E + T  ile  E -> T
  CAKISMA M[T, (]: T -> T * F  ile  T -> F
  CAKISMA M[T, sayi]: T -> T * F  ile  T -> F

== sol ozyineleme kaldirilmis ifade grameri
  FIRST(E) = { -, (, sayi, ad }
  FIRST(T) = { -, (, sayi, ad }
  FIRST(E') = { ε, +, - }
  FIRST(F) = { -, (, sayi, ad }
  FIRST(T') = { ε, *, / }
  FOLLOW(E) = { $, ) }
  FOLLOW(T) = { $, +, -, ) }
  FOLLOW(E') = { $, ) }
  FOLLOW(F) = { $, +, -, *, /, ) }
  FOLLOW(T') = { $, +, -, ) }
  LL(1) tablosu (12 kural, cakisma yok):
    M[E, -] = E -> T E'
    M[E, (] = E -> T E'
    M[E, sayi] = E -> T E'
    M[E, ad] = E -> T E'
    M[T, -] = T -> F T'
    M[T, (] = T -> F T'
    M[T, sayi] = T -> F T'
    M[T, ad] = T -> F T'
    M[E', $] = E' -> ε
    M[E', +] = E' -> + T E'
    M[E', -] = E' -> - T E'
    M[E', )] = E' -> ε
    M[F, -] = F -> - F
    M[F, (] = F -> ( E )
    M[F, sayi] = F -> sayi
    M[F, ad] = F -> ad
    M[T', $] = T' -> ε
    M[T', +] = T' -> ε
    M[T', -] = T' -> ε
    M[T', *] = T' -> * F T'
    M[T', /] = T' -> / F T'
    M[T', )] = T' -> ε
  'sayi * ( ad - sayi )' ayristirmasi:
  yigin (tepe sagda)         girdi                    eylem
  $ E                        sayi * ( ad - sayi ) $   E -> T E'
  $ E' T                     sayi * ( ad - sayi ) $   T -> F T'
  $ E' T' F                  sayi * ( ad - sayi ) $   F -> sayi
  $ E' T' sayi               sayi * ( ad - sayi ) $   eslestir
  $ E' T'                    * ( ad - sayi ) $        T' -> * F T'
  $ E' T' F *                * ( ad - sayi ) $        eslestir
  $ E' T' F                  ( ad - sayi ) $          F -> ( E )
  $ E' T' ) E (              ( ad - sayi ) $          eslestir
  $ E' T' ) E                ad - sayi ) $            E -> T E'
  $ E' T' ) E' T             ad - sayi ) $            T -> F T'
  $ E' T' ) E' T' F          ad - sayi ) $            F -> ad
  $ E' T' ) E' T' ad         ad - sayi ) $            eslestir
  $ E' T' ) E' T'            - sayi ) $               T' -> ε
  $ E' T' ) E'               - sayi ) $               E' -> - T E'
  $ E' T' ) E' T -           - sayi ) $               eslestir
  $ E' T' ) E' T             sayi ) $                 T -> F T'
  $ E' T' ) E' T' F          sayi ) $                 F -> sayi
  $ E' T' ) E' T' sayi       sayi ) $                 eslestir
  $ E' T' ) E' T'            ) $                      T' -> ε
  $ E' T' ) E'               ) $                      E' -> ε
  $ E' T' )                  ) $                      eslestir
  $ E' T'                    $                        T' -> ε
  $ E'                       $                        E' -> ε
  $                          $                        kabul

== sallanan else (sol carpanlarina ayrilmis)
  FIRST(S) = { if, x }
  FIRST(E) = { k }
  FIRST(S') = { ε, else }
  FOLLOW(S) = { $, else }
  FOLLOW(E) = { if, x }
  FOLLOW(S') = { $, else }
  CAKISMA M[S', else]: S' -> else S  ile  S' -> ε
```

Üç gramer, üç ders:

- **Sol özyineleme LL(1) ile bağdaşmıyor.** `E → E + T | T`'de iki alternatif de `(` ya da `sayi` ile başlıyor: FIRST/FIRST çakışması. Daha kötüsü, bu kuralı doğrudan bir fonksiyona çevirmek `void E(void) { E(); ... }` verir: girdiden tek token okumadan **sonsuz özyineleme**. Ders 14.8'deki öncelik katmanlarının sol özyinelemeyle yazılmasının nedeni, sol birleşmeyi (`a - b - c` = `(a - b) - c`) ifade etmekti.
- **Sol özyineleme kaldırılabilir**: `E → E + T | T` yerine `E → T E'`, `E' → + T E' | ε`. Gramer aynı dili tanıyor ve LL(1). Ama ağaç artık sağa yaslanıyor: `a - b - c`'nin ağacı `a - (b - c)` biçiminde. Doğru anlamı geri kazanmak ayrıştırıcının işi: EBNF'te `E → T { ("+" | "-") T }` yazıp `{ }`'yi bir `while` döngüsüne çevirmek, sol birleşmeyi döngünün kendisiyle sağlıyor. Ders 15.7'deki Pratt ayrıştırıcısı bu fikrin genellemesi.
- **Sallanan else hiçbir LL(1) gramerle ifade edilemiyor.** Ortak öneki (`if E S`) çarpanlarına ayırdıktan sonra bile `S' → else S | ε` kuralında, `else` hem FIRST(else S)'de hem FOLLOW(S')'de. Ders 14.8'deki eşleşmiş/eşleşmemiş deyim grameri belirsiz değil ama LL(1) de değil. Pratikte çözüm basit: çakışmayı **"else'i gördüysen al"** diye çözmek. Özyinelemeli inişte bu kendiliğinden oluyor (`if (kabul(K_ELSE)) ...`), ve `else`'i en yakın `if`'e bağlıyor (Ders 15.9).

---

## 3. Tablo güdümlü LL(1)

LL(1) tablosuyla ayrıştırıcı, hiç özyineleme kullanmadan da yazılabilir: Ders 14.9'daki yığınlı otomat. Yığının tepesi bir uç simgeyse girdiyle eşleştir; bir değişkense `M[tepe, ileri bakış]` kuralını bul, değişkeni çıkar ve kuralın sağ tarafını **ters sırayla** it (ilk simge tepede olsun diye). Yukarıdaki çıktının ortasındaki iz, aynı girdi için bunu gösteriyor. Sağ sütundaki kural dizisini özyinelemeli inişin iziyle karşılaştır: **satır satır aynı**. İki ayrıştırıcı aynı en sol türetmeyi aynı sırayla kuruyor. Birinde yığın açık bir dizi, ötekinde C'nin çağrı yığını (Ders 7.11).

Hangisi daha iyi? Tablo güdümlü ayrıştırıcının kodu dilden bağımsız (yalnızca tablo değişiyor), bu yüzden ayrıştırıcı **üreteçleri** bunu tercih ediyor (Ders 15.12). Elle yazılmış özyinelemeli iniş ise daha esnek:

- Her fonksiyonun içine istediğin kodu koyabilirsin: AST düğümü kurmak, sembol tablosuna bakmak, iyi bir hata mesajı yazmak (Ders 15.5).
- LL(1)'in **dışına** çıkmak gerektiğinde, tek bir yerde bir token daha ileriye bakabilirsin.
- Hata kurtarma (Ders 15.10) ve derinlemesine bağlama duyarlı kararlar (C++'ın "bu bir tip mi, ifade mi?" sorusu) kolayca eklenebiliyor.

---

## 4. MiniC'nin ayrıştırıcısı LL(1) mi?

Neredeyse. Ders 15.2'deki gramerin deyim ve bildirim kısmı LL(1): her deyim türü ayrı bir anahtar sözcükle başlıyor (`if`, `while`, `return`...), bildirimler bir tip anahtar sözcüğüyle, ve geri kalan her şey bir ifade deyimi. MiniC'nin `deyim` fonksiyonu bu yüzden ileri bakışa göre bir `switch`.

LL(1)'in yetmediği tek yer, **cast** ile parantezli ifade arasındaki seçim: ikisi de `(` ile başlıyor. `(int)x` bir cast, `(x)` bir parantezli ifade. Fark ikinci token'da: bir tip anahtar sözcüğü mü? MiniC'nin `onek` fonksiyonu burada **iki** token ileriye bakıyor (`tip_baslar(sonraki()->tur)`), yani bu kural LL(2). Aynı durum `sizeof (int)` ile `sizeof (x)` arasında da var.

C'nin kendisinde ise bu karar **sonsuz** ileri bakışla bile verilemiyor: `(T) * x`, `T` bir `typedef` adıysa bir cast, bir değişkense bir çarpma. Karar sembol tablosuna bakmayı gerektiriyor: Ders 14.12'deki "lexer hilesi". MiniC'de `typedef` olmaması, ayrıştırıcıyı bundan kurtarıyor.

---

## Alıştırmalar

**1** – `ll1.c`'ye MiniC'nin deyim gramerinin bir parçasını ver: `S → if ( E ) S | if ( E ) S else S | while ( E ) S | { L } | E ;`, `L → S L | ε`, `E → ad | sayi`. Kaç çakışma var? Sol çarpanlara ayırdıktan sonra kaç tane kalıyor?

**2** – `inis.c`'deki `E'` ve `T'` fonksiyonlarını EBNF'teki `{ }`'nin karşılığı olan `while` döngüleriyle yeniden yaz: `E → T { (+|-) T }`. İzin nasıl değişiyor? Her fonksiyonu bir değer döndürecek şekilde değiştir ve `8 - 3 - 2`'nin 3 (sol birleşmeli) çıktığını göster.

**3** – `ll1.c`'nin tablo güdümlü ayrıştırıcısı bir hata bulduğunda (`HATA: M[F, *] bos`) neyi beklediğini nasıl söyleyebilir? Tablonun `F` satırındaki dolu hücreleri bir "bekleniyordu" listesine çevir.

**4** – Ders 14.9'daki CYK algoritması **her** bağlamdan bağımsız grameri ayrıştırabiliyordu, ama $O(n^3)$ zamanda. LL(1) ayrıştırıcının karmaşıklığı nedir? Neden derleyiciler CYK yerine LL ya da LR kullanıyor?

<details>
<summary>Cevaplar</summary>

**1** – Çarpanlara ayırmadan önce, iki `if` kuralı FIRST'te `if`'i paylaşıyor: `M[S, if]`'de bir çakışma. Ortak öneki çarpanlarına ayırınca (`S → if ( E ) S S'`, `S' → else S | ε`) geriye yalnızca `M[S', else]` çakışması kalıyor, bu da sallanan else'in kaçınılmaz çakışması. `L → S L | ε` sorunsuz: FIRST(S L) kümesi `if`, `while`, `{`, `ad` ve `sayi`'den oluşuyor, FOLLOW(L) ise yalnızca `}`. Programın çıktısı da bunu doğruluyor: ilk gramerde tek çakışma `M[S, if]`, ikincide tek çakışma `M[S', else]`.

**2** – `static void E(void) { T(); while (bak() == '+' || bak() == '-') { eslestir(...); T(); } }`. İz düzleşiyor: `E'` ve `T'` düğümleri yok, `T`'ler aynı derinlikte art arda geliyor. Değer döndüren sürümde `long v = T(); while (...) { op; long w = T(); v = op == '+' ? v + w : v - w; } return v;` sol birleşmeyi kendiliğinden sağlıyor: `8 - 3 - 2` önce `8 - 3 = 5`, sonra `5 - 2 = 3`. Sağa yaslanan `E'` ağacını doğrudan değerlendirmek ise `8 - (3 - 2) = 7` verirdi.

**3** – `F` satırında dolu olan sütunlar `(`, `sayi`, `ad` ve `-`. Hata mesajı: "`(`, `sayi`, `ad` ya da `-` bekleniyordu, `*` geldi". Bison'un `%error-verbose` seçeneği tam olarak bunu yapıyor (Ders 15.12). Ders 15.5'teki gibi iyi bir mesaj için bunun yanına bir de **bağlam** eklemek gerekiyor ("bir ifade bekleniyordu"), bunu ise tablo bilemiyor.

**4** – $O(n)$: her adımda ya bir token tüketiliyor ya da bir değişken genişletiliyor, ve bir LL(1) gramerde (sol özyineleme olmadığı için) bir token tüketilmeden yapılabilecek genişletme sayısı gramerin büyüklüğüyle sınırlı. CYK'nin $n^3$'ü, 10 000 token'lık bir dosya için $10^{12}$ işlem demek: Ders 14.9'da 801 simgelik bir ifade 175 ms sürmüştü. Programlama dilleri bu yüzden LL ya da LR ile ayrıştırılabilecek şekilde **tasarlanıyor**; CYK ve onun pratik akrabası GLR ise doğal diller ve belirsiz gramerler için.

</details>

---

## Kaynaklar

- Aho, Lam, Sethi ve Ullman, *Compilers* (2. baskı), Bölüm 4.4 ("Top-Down Parsing").
- Niklaus Wirth, *Compiler Construction*, Addison-Wesley, 1996, Bölüm 4 (özyinelemeli iniş, Oberon için).
- Robert Nystrom, *Crafting Interpreters*, Bölüm 6 ("Parsing Expressions").
- D. J. Rosenkrantz ve R. E. Stearns, "Properties of Deterministic Top-Down Grammars", *Information and Control*, 17(3), 1970.

**Sıradaki ders:** İfade ayrıştırma. Öncelik tırmanma ve Pratt ayrıştırıcısı: on üç öncelik düzeyini tek bir döngüye ve bir tabloya indirmek, ve `1 + 2 * 3`'ün adım adım izi.
