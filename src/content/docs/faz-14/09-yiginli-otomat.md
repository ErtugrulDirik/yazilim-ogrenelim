---
title: "14.9 Yığınlı otomat"
description: "Bir sonlu otomata sınırsız ama yalnızca tepesinden erişilen bir bellek eklemek: yığınlı otomatın (PDA) altılı tanımı, yapılandırmalar ve kabul; yapılandırmalar üzerinde genişlik öncelikli arama yapan genel bir deterministik olmayan PDA simülatörü ve aⁿbⁿ, dengeli parantez ve ortayı 'tahmin eden' w wᴿ otomatları, abba'nın 14 yapılandırmalık arama izi; PDA'lar ile CFG'lerin denkliği ve bir gramerden tek durumlu bir PDA kuran yapı; deterministik PDA'ların daha zayıf olduğu; Chomsky normal formu ve aritmetik ifade gramerinin elle CNF'ye çevrilmesi; CYK algoritması, (a+a)*a'nın üçgen tablosu, 488 280 dizgide özyinelemeli inişle sıfır ayrışma, ve O(n³) ile O(n) arasındaki fark: 801 simgede 175 ms'ye karşı 0.35 µs."
---

Ders 14.6'da sonlu otomatların neden dengeli parantezleri tanıyamadığını gördük: sınırsız bir sayıyı hatırlayacak bellekleri yok. Ders 14.7'de o dilleri **üreten** gramerleri tanımladık. Bu ders, onları **tanıyan** makineyi kuruyor. Eklenecek bellek, Ders 8.4'ten tanıdığımız en basit veri yapısı: bir **yığın**. Sınırsız büyüyebilen, ama yalnızca tepesinden okunup yazılabilen bir bellek. Bir derleyicinin parser'ı tam olarak bu: Faz 15'teki LL ve LR ayrıştırıcıları, belirli türden yığınlı otomatlar.

---

## 1. Tanım

Bir **yığınlı otomat** (pushdown automaton, PDA) altı bileşenli: $P = (Q, \Sigma, \Gamma, \delta, q_0, F)$.

- $Q$, $\Sigma$, $q_0$, $F$: Ders 14.2'deki gibi durumlar, girdi alfabesi, başlangıç, kabul durumları.
- $\Gamma$: **yığın alfabesi**: yığına yazılabilen simgeler (girdi alfabesinden farklı olabilir).
- $\delta : Q \times (\Sigma \cup \{\varepsilon\}) \times (\Gamma \cup \{\varepsilon\}) \to \mathcal{P}(Q \times \Gamma^*)$.

Bir geçiş $(q, a, X) \to (r, \gamma)$: "$q$ durumunda, girdiden $a$ okuyup (ya da ε: hiç okumadan), yığının tepesindeki $X$'i çekip (ya da ε: hiç çekmeden), $r$ durumuna geç ve yığına $\gamma$ dizgisini it". Ders 14.3'teki gibi **deterministik olmayan**: aynı yapılandırmadan birden çok geçiş olabilir.

Makinenin anlık durumu bir **yapılandırma** (configuration): (durum, girdinin kalanı, yığının içeriği). Bir dizgi, girdi tamamen okunduğunda bir kabul durumunda olan **en az bir** yapılandırma dizisi varsa kabul ediliyor.

Bir PDA'nın bir DFA'dan farkı tek şey: yığın. Ama yığın sınırsız. $\{a^k b^k\}$'yi tanımak artık kolay: her `a`'da yığına bir `A` it, her `b`'de bir `A` çek, girdi bitince yığın boşsa kabul et. Ders 14.6'nın DFA'sının sayamadığı sayıyı, yığının **yüksekliği** tutuyor.

---

## 2. Bir PDA simülatörü

Ders 14.3'te bir NFA'yı, aynı anda var olan bütün kopyaların durum kümesini tutarak çalıştırdık. Bir PDA'nın kopyaları yalnızca durumda değil yığında da farklılaşabildiği için, burada her kopya bütün bir **yapılandırma**, ve onları genişlik öncelikli arama ile geziyoruz (Ders 9.14):

```c
/* pda.c: deterministik olmayan yiginli otomat simulatoru (yapilandirmalar uzerinde genislik oncelikli arama).
   Gecis: (durum, girdi simgesi ya da ε, yigin tepesi ya da ε) -> (yeni durum, yigina yazilacak dizgi). */
#include <stdio.h>
#include <string.h>

#define EPS 0
typedef struct { int q; char a, ust; int r; const char *yaz; } Gecis;   /* yaz: tepeye yazilan, ilk harf en ustte */
typedef struct { const char *ad; int bas, kabul_maske; const Gecis *g; int gn; } PDA;
typedef struct { int q, konum; char yigin[64]; } Yapi;

static int calistir(const PDA *m, const char *w, int iz) {
    static Yapi kuyruk[200000]; int bas = 0, son = 0;
    kuyruk[son++] = (Yapi){ m->bas, 0, "$" };                   /* $: yigin dibi isareti */
    while (bas < son) {
        Yapi y = kuyruk[bas++];
        int n = (int)strlen(y.yigin);
        if (iz) printf("    (q%d, %-8s, %-8s)\n", y.q, w + y.konum, y.yigin);
        if (!w[y.konum] && (m->kabul_maske >> y.q & 1)) return 1; /* girdi bitti ve kabul durumunda */
        for (int i = 0; i < m->gn; i++) {
            const Gecis *g = &m->g[i];
            if (g->q != y.q) continue;
            if (g->a != EPS && g->a != w[y.konum]) continue;
            if (g->ust != EPS && (n == 0 || y.yigin[0] != g->ust)) continue;
            Yapi z = { g->r, y.konum + (g->a != EPS), "" };
            if ((int)strlen(g->yaz) + n >= 63) continue;
            snprintf(z.yigin, sizeof z.yigin, "%s%s", g->yaz, y.yigin + (g->ust != EPS));
            if (son < 200000) kuyruk[son++] = z;
        }
    }
    return 0;
}

/* a^n b^n: a'lari yigina it, her b'de birini cek */
static const Gecis anbn_g[] = {
    { 0, 'a', EPS, 0, "A" }, { 0, 'b', 'A', 1, "" }, { 1, 'b', 'A', 1, "" },
    { 0, EPS, '$', 2, "$" }, { 1, EPS, '$', 2, "$" },
};
/* dengeli parantez: ( it, ) cek; dipte kabul */
static const Gecis paren_g[] = {
    { 0, '(', EPS, 0, "(" }, { 0, ')', '(', 0, "" }, { 0, EPS, '$', 1, "$" },
};
/* cift uzunluklu palindrom w w^R: ilk yariyi it, ORTAYI TAHMIN ET (ε gecisi), ikinci yariyi eslestir */
static const Gecis pal_g[] = {
    { 0, 'a', EPS, 0, "a" }, { 0, 'b', EPS, 0, "b" }, { 0, EPS, EPS, 1, "" },
    { 1, 'a', 'a', 1, "" }, { 1, 'b', 'b', 1, "" }, { 1, EPS, '$', 2, "$" },
};

int main(void) {
    PDA m[] = { { "a^n b^n", 0, 1 << 2, anbn_g, 5 }, { "dengeli parantez", 0, 1 << 1, paren_g, 3 }, { "w w^R", 0, 1 << 2, pal_g, 6 } };
    const char *girdiler[3][6] = { { "", "ab", "aabb", "aab", "abab", "aaabbb" },
                                   { "()", "(())()", "(()", "())(", "((()))", "" },
                                   { "abba", "aa", "abab", "baab", "abbaabba", "aba" } };
    for (int k = 0; k < 3; k++) {
        printf("%s:", m[k].ad);
        for (int i = 0; i < 6; i++) printf("  %s=%s", *girdiler[k][i] ? girdiler[k][i] : "ε", calistir(&m[k], girdiler[k][i], 0) ? "kabul" : "red");
        printf("\n");
    }
    printf("\nw w^R, 'abba' icin ziyaret edilen yapilandirmalar (durum, kalan girdi, yigin):\n");
    calistir(&m[2], "abba", 1);
}
```

```
$ clang -std=c11 -Wall -Wextra -O2 pda.c -o pda && ./pda
a^n b^n:  ε=kabul  ab=kabul  aabb=kabul  aab=red  abab=red  aaabbb=kabul
dengeli parantez:  ()=kabul  (())()=kabul  (()=red  ())(=red  ((()))=kabul  ε=kabul
w w^R:  abba=kabul  aa=kabul  abab=red  baab=kabul  abbaabba=kabul  aba=red

w w^R, 'abba' icin ziyaret edilen yapilandirmalar (durum, kalan girdi, yigin):
    (q0, abba    , $       )
    (q0, bba     , a$      )
    (q1, abba    , $       )
    (q0, ba      , ba$     )
    (q1, bba     , a$      )
    (q2, abba    , $       )
    (q0, a       , bba$    )
    (q1, ba      , ba$     )
    (q0,         , abba$   )
    (q1, a       , bba$    )
    (q1, a       , a$      )
    (q1,         , abba$   )
    (q1,         , $       )
    (q2,         , $       )
```

Üç otomat, üç fikir:

- **$a^n b^n$**: `a`'ları it, `b`'lerde çek. Yığının dibindeki `$` işareti, yığının boşaldığını anlamanın yolu: $\varepsilon$ ile `$`'ı görünce kabul durumuna geç.
- **Dengeli parantezler**: `(` it, `)` ile bir `(` çek. Tek durum yetiyor: bütün bilgi yığında. Yığının yüksekliği, Ders 14.6'daki sayacın ta kendisi, ve `)` geldiğinde çekilecek bir `(` yoksa o kopya ölüyor (sayaç negatife düştü).
- **$ww^R$** (çift uzunluklu palindromlar): ilk yarıyı it, ikinci yarıyı yığından çekerek eşleştir. Ama makine **ortanın nerede olduğunu bilmiyor**. Bunu $q_0 \xrightarrow{\varepsilon} q_1$ geçişiyle **tahmin** ediyor: her konumda "belki burası ortadır" diye bir kopya $q_1$'e geçiyor.

`abba` için gezilen yapılandırmalar bu tahmini gösteriyor: her konumda bir kopya "orta burası" diye $q_1$'e geçiyor. Beş tahmin var: orta 0, 1, 2, 3 ya da 4 harften sonra. `(q1, abba, $)` (orta en başta) boş yığınla `a`'yı eşleştiremeyip ölüyor; `(q1, bba, a$)` girdideki `b`'yi tepedeki `a` ile eşleştiremiyor; `(q1, a, bba$)` ve `(q1, , abba$)` da aynı biçimde ölüyor. Yalnızca "orta iki harften sonra" tahmini, `(q1, ba, ba$)` → `(q1, a, a$)` → `(q1, , $)` → `(q2, , $)` diye kabule ulaşıyor. Tek bir doğru tahmin yetiyor.

### Deterministik olmamak burada gerekli

Ders 14.3'te deterministik olmamanın sonlu otomatlara güç katmadığını gördük. Yığınlı otomatlarda durum farklı: **deterministik** PDA'ların (her yapılandırmada en fazla bir seçenek) tanıdığı diller, bütün bağlamdan bağımsız dillerin **katı bir alt kümesi**. $ww^R$ bunun örneği: deterministik bir makine ortayı bilmeden ilk yarıyı itmeyi ne zaman bırakacağına karar veremez (Alıştırma 3). Buna karşılık ortaya bir işaret koyan $wcw^R$ (`abcba`) deterministik bir PDA ile tanınabiliyor.

Bu fark, derleyiciler için önemli: Faz 15'teki LR ayrıştırıcıları **deterministik** PDA'lar, ve tam olarak deterministik bağlamdan bağımsız dilleri tanıyor. Bir programlama dilinin grameri bu yüzden belirsiz olmamalı (Ders 14.8) ve "bir sonraki token'a bakarak" karar verilebilecek biçimde olmalı. Doğal diller ve bazı belirsiz gramerler için ise genel (deterministik olmayan) ayrıştırma gerekiyor: bölüm 4'teki CYK.

---

## 3. PDA ve CFG: aynı güç

> Bir dil bağlamdan bağımsızdır ancak ve ancak bir PDA tarafından tanınır.

Ders 14.4'teki Kleene teoreminin bir kat üstteki karşılığı. İki yönün ilki, bir parser'ın en temel fikri: **gramerden PDA**. Yığın, en soldan türetmenin henüz işlenmemiş kısmını tutuyor:

- Tepede bir **değişken** $A$ varsa: onu çek, yerine bir $A \to \alpha$ kuralının sağ tarafını it (deterministik olmayan seçim: hangi kural?).
- Tepede bir **uç simge** $c$ varsa: girdinin sıradaki simgesi $c$ ise ikisini birlikte tüket.
- Yığın boşaldığında girdi de bitmişse kabul.

```c
/* gramerden.c: bir CFG'den, onun dilini taniyan tek durumlu bir PDA kur ve calistir.
   Yigin, en soldan turetmenin henuz islenmemis kismini tutar:
   tepede bir degisken A varsa  (ε, A) -> α  (her A -> α kurali icin, tahmin);
   tepede bir uc simge c varsa  (c, c) -> ε  (girdiyle eslestir). */
#include <stdio.h>
#include <string.h>

static const char *kural[][2] = { { "E", "T+E" }, { "E", "T" }, { "T", "F*T" }, { "T", "F" }, { "F", "(E)" }, { "F", "a" } };
enum { KN = sizeof kural / sizeof *kural };
typedef struct { int konum; char yigin[64]; } Yapi;

static int tani(const char *w, long *ziyaret) {
    static Yapi kuyruk[1 << 20]; int bas = 0, son = 0, n = (int)strlen(w);
    kuyruk[son++] = (Yapi){ 0, "E$" };
    *ziyaret = 0;
    while (bas < son) {
        Yapi y = kuyruk[bas++]; (*ziyaret)++;
        char t = y.yigin[0];
        if (t == '$') { if (y.konum == n) return 1; continue; }
        if ((int)strlen(y.yigin) - 1 > n - y.konum) continue;     /* ε kurali yok: her simge en az bir karakter */
        if (t >= 'A' && t <= 'Z') {
            for (int k = 0; k < KN; k++) if (kural[k][0][0] == t && son < (1 << 20)) {
                Yapi z = { y.konum, "" };
                snprintf(z.yigin, sizeof z.yigin, "%s%s", kural[k][1], y.yigin + 1);
                kuyruk[son++] = z;
            }
        } else if (y.konum < n && w[y.konum] == t && son < (1 << 20)) {
            Yapi z = { y.konum + 1, "" }; strcpy(z.yigin, y.yigin + 1); kuyruk[son++] = z;
        }
    }
    return 0;
}

int main(void) {
    const char *g[] = { "a", "a+a*a", "(a+a)*a", "a+*a", "((a))", "a+a+a+a" };
    for (int i = 0; i < 6; i++) { long z; int k = tani(g[i], &z); printf("%-9s %-5s (%ld yapilandirma)\n", g[i], k ? "kabul" : "red", z); }
}
```

```
$ clang -std=c11 -Wall -Wextra -O2 gramerden.c -o gramerden && ./gramerden
a         kabul (8 yapilandirma)
a+a*a     kabul (41 yapilandirma)
(a+a)*a   kabul (115 yapilandirma)
a+*a      red   (23 yapilandirma)
((a))     kabul (52 yapilandirma)
a+a+a+a   kabul (62 yapilandirma)
```

Tek durumlu bir makine: bütün iş yığında. Kabul eden bir yapılandırma dizisi, girdinin bir en soldan türetmesinin ta kendisi: her "değişkeni kuralla değiştir" adımı bir türetme adımı, her "uç simgeyi eşleştir" adımı türetilmiş dizginin bir harfini girdiyle doğrulamak. Bu, **yukarıdan aşağı** (top-down) ayrıştırmanın özü. Faz 15'teki LL(1) ayrıştırıcısı, "hangi kuralı seçeceğine" girdinin bir sonraki simgesine bakarak **deterministik** olarak karar veren bu makine. Ders 13.30'daki ve 14.7'deki özyinelemeli iniş ayrıştırıcıları da onun bir başka hali: yığın, C'nin çağrı yığını (Ders 7'deki yığın çerçeveleri).

İki not: gramerin sol özyinelemesini sağ özyinelemeye çevirdik ($E \to T + E$), çünkü $E \to E + T$, tepedeki $E$'yi hiç simge tüketmeden sonsuza kadar genişletirdi (Ders 14.7'deki özyinelemeli iniş sorununun aynısı). Ve aramayı budamak gerekiyor: ε kuralı olmadığı için her yığın simgesi en az bir girdi karakteri üretmeli, yani yığın kalan girdiden uzunsa o kopya ölebilir.

Diğer yön (PDA'dan gramer: her durum çifti $(p, q)$ için "$p$'den $q$'ya yığını değiştirmeden giden" dizgileri üreten bir $A_{pq}$ değişkeni) daha teknik ve pratikte daha az kullanılıyor (Sipser, Lemma 2.27).

---

## 4. Chomsky normal formu ve CYK

Bir PDA deterministik değilse, bütün yapılandırmaları gezmek üstel zaman alabilir. Her bağlamdan bağımsız dil için **polinom** zamanlı bir üyelik algoritması var mı? Evet, ve Ders 14.8'deki ağaç sayma programının fikrine dayanıyor: bir bölgeyi iki alt bölgeye böl. Bunun düzgün çalışması için gramerin kuralları özel bir biçimde olmalı.

> Bir gramer **Chomsky normal formundadır** (CNF) eğer her kuralı ya $A \to BC$ (iki değişken) ya da $A \to a$ (tek bir uç simge) biçimindeyse (ve en fazla $S \to \varepsilon$).

Her CFG, aynı dili (ε hariç) üreten bir CNF gramerine çevrilebiliyor. Adımlar: ε-kurallarını kaldır, birim kurallarını ($A \to B$) kaldır, uç simgeleri yeni değişkenlerin arkasına al, uzun sağ tarafları ikişerli zincirlere böl. Aritmetik ifade grameri için elle:

| adım | sonuç |
| --- | --- |
| başlangıç | $E \to E{+}T \mid T$, $T \to T{*}F \mid F$, $F \to (E) \mid a$ |
| birim kurallar ($E \to T$, $T \to F$) | $E \to E{+}T \mid T{*}F \mid (E) \mid a$, $T \to T{*}F \mid (E) \mid a$, $F \to (E) \mid a$ |
| uç simgeleri ayır | $P \to {+}$, $M \to {*}$, $L \to ($, $R \to )$ |
| ikişerli zincirler | $E \to E\,X_1 \mid T\,X_2 \mid L\,X_3 \mid a$, $X_1 \to P\,T$, $X_2 \to M\,F$, $X_3 \to E\,R$, $T \to T\,X_2 \mid L\,X_3 \mid a$, $F \to L\,X_3 \mid a$ |

10 değişken, 16 kural. Her iç düğüm tam iki çocuklu: CNF bir gramerde, $n$ uzunluklu bir dizginin her parse ağacının tam olarak $2n - 1$ iç düğümü var.

**CYK algoritması** (Cocke, Younger, Kasami; 1960'lar): $T[i][u]$, girdinin $i$. konumundan başlayan $u$ uzunluklu bölgesini üretebilen değişkenlerin kümesi. Uzunluk 1 bölgeleri $A \to a$ kurallarından, daha uzun bölgeler her bölme noktası $s$ ve her $A \to BC$ kuralı için "$B$ ilk $s$ karakteri, $C$ kalanı üretiyorsa $A$ bütün bölgeyi üretir" kuralıyla dolduruluyor. Girdi, $T[0][n]$ başlangıç değişkenini içeriyorsa dilde:

```c
/* cyk.c: Chomsky normal formundaki bir gramer icin CYK uyelik algoritmasi, O(n^3 |R|).
   Gramer: Ders 14.7'deki aritmetik ifade grameri, elle CNF'ye cevrilmis hali. */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

enum { E, T, F, X1, X2, X3, P, M, L, R, DEG_SAYI };
static const char *AD[] = { "E", "T", "F", "X1", "X2", "X3", "P", "M", "L", "R" };
typedef struct { int a, b, c; } Ikili;               /* A -> B C */
typedef struct { int a; char c; } Uc;                /* A -> c   */
static const Ikili ikili[] = {
    { E, E, X1 }, { X1, P, T },                      /* E -> E + T            */
    { E, T, X2 }, { T, T, X2 }, { X2, M, F },        /* E, T -> T * F         */
    { E, L, X3 }, { T, L, X3 }, { F, L, X3 }, { X3, E, R },   /* E, T, F -> ( E )  */
};
static const Uc uc[] = { { E, 'a' }, { T, 'a' }, { F, 'a' }, { P, '+' }, { M, '*' }, { L, '(' }, { R, ')' } };
enum { NI = sizeof ikili / sizeof *ikili, NU = sizeof uc / sizeof *uc };

/* tablo[i][u]: w[i .. i+u) bolgesini uretebilen degiskenler (bit kumesi) */
static int cyk(const char *w, int iz) {
    int n = (int)strlen(w);
    if (n == 0) return 0;
    unsigned short (*tablo)[n + 1] = calloc((size_t)n * (n + 1), sizeof(unsigned short));
    for (int i = 0; i < n; i++)
        for (int k = 0; k < NU; k++) if (uc[k].c == w[i]) tablo[i][1] |= 1u << uc[k].a;
    for (int u = 2; u <= n; u++)                      /* bolge uzunlugu */
        for (int i = 0; i + u <= n; i++)              /* bolge baslangici */
            for (int s = 1; s < u; s++)               /* bolme noktasi */
                for (int k = 0; k < NI; k++)
                    if ((tablo[i][s] >> ikili[k].b & 1) && (tablo[i + s][u - s] >> ikili[k].c & 1))
                        tablo[i][u] |= 1u << ikili[k].a;
    if (iz) {
        for (int u = n; u >= 1; u--) {
            printf("  u=%d ", u);
            for (int i = 0; i + u <= n; i++) {
                char h[32] = ""; for (int v = 0; v < DEG_SAYI; v++) if (tablo[i][u] >> v & 1) { strcat(h, AD[v]); strcat(h, ","); }
                if (*h) h[strlen(h) - 1] = 0; else strcpy(h, "-");
                printf("%-9s", h);
            }
            printf("\n");
        }
        printf("       "); for (int i = 0; i < n; i++) printf("%-9c", w[i]); printf("\n");
    }
    int sonuc = tablo[0][n] >> E & 1;
    free(tablo);
    return sonuc;
}

/* karsilastirma icin: Ders 14.7'deki ozyinelemeli inis taniyicisi */
static const char *p;
static int Ee(void);
static int Ff(void) { if (*p == 'a') { p++; return 1; } if (*p == '(') { p++; if (!Ee() || *p != ')') return 0; p++; return 1; } return 0; }
static int Tt(void) { if (!Ff()) return 0; while (*p == '*') { p++; if (!Ff()) return 0; } return 1; }
static int Ee(void) { if (!Tt()) return 0; while (*p == '+') { p++; if (!Tt()) return 0; } return 1; }
static int inis(const char *w) { p = w; return Ee() && !*p; }

int main(void) {
    printf("CYK tablosu, (a+a)*a:\n");
    printf("  -> %s\n\n", cyk("(a+a)*a", 1) ? "kabul" : "red");
    const char *sim = "a+*()";
    long top = 0, kabul = 0, fark = 0;
    char w[16];
    for (int n = 1; n <= 8; n++) {
        long say = 1; for (int i = 0; i < n; i++) say *= 5;
        for (long b = 0; b < say; b++) {
            long c = b; for (int i = 0; i < n; i++) { w[i] = sim[c % 5]; c /= 5; } w[n] = 0;
            int x = cyk(w, 0), y = inis(w);
            top++; kabul += x; fark += x != y;
        }
    }
    printf("{a,+,*,(,)} uzerinde uzunluk 1..8: %ld dizgi, %ld tanesi dilde; CYK ile ozyinelemeli inis %ld dizgide ayrisiyor\n", top, kabul, fark);
    printf("\n   n      CYK ms   inis ms\n");
    for (int n = 51; n <= 801; n = n * 2 - 1) {
        char *s = malloc(n + 1); for (int i = 0; i < n; i++) s[i] = i % 2 ? (i % 4 == 1 ? '+' : '*') : 'a'; s[n] = 0;
        clock_t t0 = clock(); int x = cyk(s, 0); clock_t t1 = clock(); int y = 0; for (int r = 0; r < 1000; r++) y += inis(s); clock_t t2 = clock();
        printf("%5d %10.2f %9.5f   %s\n", n, (t1 - t0) * 1000.0 / CLOCKS_PER_SEC, (t2 - t1) * 1000.0 / CLOCKS_PER_SEC / 1000, x && y == 1000 ? "ikisi de kabul" : "?");
        free(s);
    }
}
```

```
$ clang -std=c11 -Wall -Wextra -O2 cyk.c -o cyk && ./cyk
CYK tablosu, (a+a)*a:
  u=7 E,T      
  u=6 -        -        
  u=5 E,T,F    -        -        
  u=4 -        X3       -        -        
  u=3 -        E        -        -        -        
  u=2 -        -        X1       X3       -        X2       
  u=1 L        E,T,F    P        E,T,F    R        M        E,T,F    
       (        a        +        a        )        *        a        
  -> kabul

{a,+,*,(,)} uzerinde uzunluk 1..8: 488280 dizgi, 60 tanesi dilde; CYK ile ozyinelemeli inis 0 dizgide ayrisiyor

   n      CYK ms   inis ms
   51       0.06   0.00003   ikisi de kabul
  101       0.39   0.00005   ikisi de kabul
  201       2.87   0.00009   ikisi de kabul
  401      22.25   0.00018   ikisi de kabul
  801     175.22   0.00035   ikisi de kabul
```

(Apple M2.)

- **Tablo**, aşağıdan yukarı okunuyor. En alt satır her harfin değişkenleri. `a+a` bölgesi (uzunluk 3, konum 1) $E$: bir toplam. `(a+a)` (uzunluk 5) $E, T, F$: parantezli bir ifade her üç düzeyde de olabiliyor. En üstteki hücre $E$'yi içeriyor: kabul. Tablonun her hücresi bir bit kümesi (Ders 5.20), ve 10 değişken bir `unsigned short`'a sığıyor.
- **Doğruluk.** $\{a, +, *, (, )\}$ üzerindeki uzunluğu 8'e kadar **bütün** 488 280 dizgide CYK ile Ders 14.7'deki özyinelemeli iniş tanıyıcısı aynı kararı verdi. Dildeki 60 dizgi, Ders 14.7'de gramerin ürettiği 60 dizgiyle aynı sayı (dildeki dizgilerin hepsi tek uzunlukta: her işleç ve her parantez çifti iki simge ekliyor, uzunluk 8 hiç yok).
- **Hız.** CYK, $n$ iki katına çıkınca ~8 kat yavaşlıyor: $O(n^3 \cdot |R|)$ (bölge sayısı $n^2/2$, bölge başına $n$ bölme noktası ve her birinde $|R|$ kural). 801 simgelik bir ifade 175 ms. Özyinelemeli iniş aynı ifadeyi **0.35 µs**'de tanıyor: doğrusal zaman, yaklaşık **500 000 kat** fark.

Bu fark, bir derleyicinin neden CYK kullanmadığını açıklıyor: bir kaynak dosyası on binlerce token, ve $n^3$ kabul edilemez. Programlama dillerinin gramerleri bu yüzden doğrusal zamanda ayrıştırılabilecek biçimde (LL, LR, Faz 15) tasarlanıyor: belirsiz olmayan, deterministik bir PDA ile tanınabilen gramerler. CYK ve benzerleri (Earley, GLR) ise doğal dil işlemede, belirsiz gramerlerde ve gramer araştırmalarında kullanılıyor. CYK'nın $O(n^3)$'ü, Valiant'ın (1975) gösterdiği gibi matris çarpımına indirgenebiliyor: Ders 11.19'daki hızlı matris çarpımları, bağlamdan bağımsız ayrıştırmanın kuramsal sınırını belirliyor.

---

## Alıştırmalar

**1** – `pda.c`'ye $\{a^i b^j c^k : i = j \text{ ya da } j = k\}$ (Ders 14.8'deki doğası gereği belirsiz dil) için bir PDA ekle. Makine başta hangi eşitliği denetleyeceğini **tahmin** etmeli. Kaç durum gerekiyor?

**2** – $wcw^R$ için **deterministik** bir PDA yaz (her yapılandırmada en fazla bir geçiş). `pda.c`'nin her adımda kaç geçişin uygun olduğunu sayan bir sürümüyle, bütün girdilerde sayının ≤ 1 olduğunu doğrula.

**3** – $ww^R$ için neden deterministik bir PDA yok? Sezgisel bir kanıt ver: deterministik bir makine $a^n b b a^n$ ile $a^n b b a^n a^n b b a^n$'yi okurken ilk $a^n bb a^n$'den sonra ne yapmalı?

**4** – `cyk.c`'yi parse ağaçlarını **sayacak** şekilde değiştir: her hücrede bir bit kümesi yerine her değişken için bir sayaç. Belirsiz $E \to E+E \mid E*E \mid (E) \mid a$ gramerini CNF'ye çevirip `a+a+a+a+a` için Ders 14.8'deki 14'ü bul.

**5** – Ders 14.7'deki $S \to (S)S \mid \varepsilon$ gramerini CNF'ye çevir. ε kuralını kaldırmak kaç yeni kural üretiyor? Ortaya çıkan gramerle CYK'yı uzunluğu 12'ye kadar bütün parantez dizgilerinde çalıştırıp 197 dengeli dizginin (ε hariç 196) tanındığını doğrula.

<details>
<summary>Cevaplar</summary>

**1** – Başta bir ε geçişiyle iki koldan birine geç. Kol 1: `a`'ları it, `b`'lerde çek, `c`'leri yoksay; yığın `$` iken kabul. Kol 2: `a`'ları yoksay, `b`'leri it, `c`'lerde çek. Her kol, harflerin sırasını (`a*b*c*`) denetleyen 3 aşamalı bir durum dizisi: toplam yaklaşık 7 durum. `a^n b^n c^n`'yi iki kol da kabul ediyor: makinenin iki farklı kabul eden yolu var, ve bu, dilin doğasındaki belirsizliğin PDA'daki yansıması.

**2** – $q_0$: `a`/`b` it; `c` gelince $q_1$'e geç (yığına dokunmadan). $q_1$: girdi simgesi tepeyle eşleşirse çek; `$` görünce kabul. Orta işaretli olduğu için hiçbir yapılandırmada iki seçenek yok.

**3** – İlk $a^n bb a^n$'yi okuduktan sonra makine, dizginin burada bitip bitmediğini bilemez. Bitiyorsa yığını boşaltmış olmalıydı (ikinci yarıyı eşleştirmek için), devam ediyorsa ilk yarının bilgisini koruyor olmalıydı (`a^n bb a^n a^n bb a^n`'nin ikinci yarısını eşleştirmek için). Deterministik bir makine tek bir yol izliyor ve ikisini birden yapamıyor. Kesin kanıt, deterministik bağlamdan bağımsız dillerin tümleyen altında kapalı olmasına dayanıyor (Hopcroft–Motwani–Ullman, Bölüm 6.4).

**4** – Belirsiz gramerin CNF'si: $E \to E\,Y_1 \mid E\,Y_2 \mid L\,Y_3 \mid a$, $Y_1 \to P\,E$, $Y_2 \to M\,E$, $Y_3 \to E\,R$. Sayaçlı CYK: $N[i][u][A] = \sum_{s} \sum_{A \to BC} N[i][s][B] \cdot N[i+s][u-s][C]$. `a+a+a+a+a` için $C_4 = 14$, Ders 14.8'deki programla aynı. İki program aynı DP'nin iki yazılışı.

**5** – $S \to (S)S \mid \varepsilon$'dan ε'u kaldırınca $S \to (S)S \mid ()S \mid (S) \mid ()$ (her $S$'nin var ya da yok olduğu 4 bileşim). CNF: $L \to ($, $R \to )$, $S \to L\,A \mid L\,B \mid L\,C \mid L\,R$, $A \to S\,D$, $D \to R\,S$, $B \to R\,S$, $C \to S\,R$. Uzunluğu 12'ye kadar 196 boş olmayan dengeli dizgi tanınmalı.

</details>

---

## Kaynaklar

- Michael Sipser, *Introduction to the Theory of Computation* (3. baskı), Bölüm 2.2 ("Pushdown Automata") ve 2.1'deki "Chomsky Normal Form".
- Hopcroft, Motwani, Ullman, *Introduction to Automata Theory, Languages, and Computation* (3. baskı), Bölüm 6 (PDA'lar, CFG ile denklik, deterministik PDA'lar) ve 7.4.4 (CYK).
- Daniel H. Younger, "Recognition and parsing of context-free languages in time n³", *Information and Control*, 10(2), 1967; Tadao Kasami, "An efficient recognition and syntax-analysis algorithm for context-free languages", AFCRL-65-758, 1965.
- Leslie G. Valiant, "General context-free recognition in less than cubic time", *Journal of Computer and System Sciences*, 10(2), 1975.
- Noam Chomsky, "On certain formal properties of grammars", *Information and Control*, 2(2), 1959 (normal form).

**Sıradaki ders:** Turing makineleri. Yığın yerine sonsuz bir şerit, C'de bir Turing makinesi simülatörü, ve Church–Turing tezi.
