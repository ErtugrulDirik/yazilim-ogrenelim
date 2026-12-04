---
title: "14.7 Bağlamdan bağımsız gramerler"
description: "Ders 14.6'nın düzenli olmayan dillerini tanımlamanın aracı: değişkenler, uç simgeler, kurallar ve başlangıç değişkeni ile CFG tanımı; türetme, en soldan türetme ve bir gramerin dili; parse ağacı ve türetmeyle ilişkisi; BNF ve EBNF gösterimleri; bir gramerden bütün dizgileri en soldan türetmeyle BFS üreten genel bir C programı ve S → (S)S | ε'un uzunluğu 12'ye kadar tam olarak dengeli dizgileri, Catalan sayıları kadar (1, 1, 2, 5, 14, 42, 132) ürettiğinin iki yönlü doğrulanması; E → E+T | T, T → T*F | F, F → (E) | a aritmetik ifade grameri, öncelik ve birleşmenin ağaçta görünmesi; sol özyinelemenin EBNF döngüsüne çevrildiği ve BNF'in sola yaslı ağacını kuran bir özyinelemeli iniş ayrıştırıcısı, en soldan türetmesi ve hata konumu; düzenli dillerin CFG'lerin özel hali olması."
---

Ders 14.6'da sonlu otomatların sınırını gördük: iç içe yapılar, dengeli parantezler, $\{a^k b^k\}$. Bir programlama dilinin sözdizimi tam olarak bu tür yapılardan oluşuyor: bir ifadenin içinde ifade, bir bloğun içinde blok, bir `if`'in içinde `if`. Bu yapıları tanımlamak için daha güçlü bir araç gerekiyor, ve 1950'lerde iki farklı yerden aynı araç çıktı: dilbilimci Noam Chomsky'nin doğal dillerin yapısı için önerdiği **gramerler**, ve John Backus ile Peter Naur'un ALGOL 60'ı tanımlamak için kullandığı **BNF**. Bugün her programlama dilinin standardı (C'nin, Ek A'sında) sözdizimini bu araçla veriyor.

---

## 1. Tanım

Bir **bağlamdan bağımsız gramer** (context-free grammar, CFG) dört bileşenli bir yapı: $G = (V, \Sigma, R, S)$.

- $V$: **değişkenler** (nonterminals, ara simgeler) kümesi. Dilin yapısal birimleri: "ifade", "terim", "deyim".
- $\Sigma$: **uç simgeler** (terminals), dilin gerçek simgeleri. $V \cap \Sigma = \emptyset$.
- $R$: **kurallar** (productions): her biri $A \to \alpha$ biçiminde, $A \in V$ ve $\alpha \in (V \cup \Sigma)^*$. "$A$, $\alpha$ ile değiştirilebilir."
- $S \in V$: **başlangıç** değişkeni.

"Bağlamdan bağımsız", bir $A$'nın, **etrafında ne olursa olsun** $\alpha$ ile değiştirilebildiği anlamına geliyor: kuralın sol tarafında yalnızca tek bir değişken var. (Ders 14.12'de, sol tarafında bağlam olan gramerlere kısaca bakacağız.)

Dengeli parantezlerin grameri tek satır:

$$
S \to (\,S\,)\,S \;\mid\; \varepsilon
$$

İki kural (`|` "ya da"): "dengeli bir dizgi ya boştur, ya da bir parantez çiftinin içinde dengeli bir dizgi, ardından dengeli bir dizgi". Tanımın kendisi özyinelemeli, ve özyineleme iç içeliği yakalıyor: bir DFA'nın tutamadığı bilgiyi gramerin yapısı taşıyor.

### Türetme

Bir **türetme adımı**, bir dizgideki bir değişkeni kurallarından biriyle değiştirmek: $uAv \Rightarrow u\alpha v$, $A \to \alpha \in R$ ise. Bir **türetme**, başlangıç değişkeninden bir dizi adım. Yalnızca uç simgelerden oluşana kadar devam eden bir türetme bir dizgi üretiyor. Gramerin dili

$$
L(G) = \{ w \in \Sigma^* : S \Rightarrow^* w \}.
$$

$\Rightarrow^*$, "sıfır ya da daha fazla adımda". Ara adımlardaki dizgiler (değişken içerebilen) **cümle biçimleri** (sentential forms). `(())()` için bir türetme:

$$
S \Rightarrow (S)S \Rightarrow ((S)S)S \Rightarrow (()S)S \Rightarrow (())S \Rightarrow (())(S)S \Rightarrow (())()S \Rightarrow (())()
$$

Her adımda **en soldaki** değişkeni genişlettik: bir **en soldan türetme** (leftmost derivation). Değişkenleri hangi sırayla genişlettiğimiz sonucu değiştirmiyor (bağlamdan bağımsızlığın sonucu: her değişken diğerlerinden bağımsız genişliyor), ve en soldan türetme, bir dizginin "kanonik" türetmesi.

Bir dil, bir CFG tarafından üretilebiliyorsa **bağlamdan bağımsız** (context-free language, CFL).

---

## 2. Bir gramerin bütün dizgileri

Bir gramerin bir dili gerçekten tanımladığını görmenin en doğrudan yolu, ürettiği dizgileri **listelemek**. Cümle biçimleri üzerinde genişlik öncelikli arama (Ders 9.14): başlangıç değişkeninden başla, her cümle biçiminin en soldaki değişkenini her kuralıyla genişlet, uç simge sayısı sınırı aşanları buda:

```c
/* uret.c: bir baglamdan bagimsiz gramerin urettigi butun dizgileri (uzunluk <= L) en soldan turetmeyle bul.
   Gramer: buyuk harfler degisken, digerleri uc simge; "S=(S)S|" gibi satirlar ('|' bos alternatif = ε). */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct { char sol; char sag[16]; } Kural;
static Kural kural[64]; static int kural_n;

static void gramer(const char *tanim) {               /* "S=(S)S|;T=..." */
    kural_n = 0;
    const char *p = tanim;
    while (*p) {
        char sol = p[0]; p += 2;                       /* "S=" */
        for (;;) {
            int n = 0; Kural k = { sol, "" };
            while (*p && *p != '|' && *p != ';') k.sag[n++] = *p++;
            k.sag[n] = '\0'; kural[kural_n++] = k;
            if (*p == '|') { p++; continue; }
            if (*p == ';') p++;
            break;
        }
    }
}

/* basit bir dizgi kumesi (dogrusal arama yeterli) */
typedef struct { int n, kap; char **d; } Kume;
static int kume_ekle(Kume *k, const char *s) {
    for (int i = 0; i < k->n; i++) if (!strcmp(k->d[i], s)) return 0;
    if (k->n == k->kap) { k->kap = k->kap ? 2 * k->kap : 64; k->d = realloc(k->d, k->kap * sizeof *k->d); }
    k->d[k->n++] = strdup(s); return 1;
}

static int uc_sayisi(const char *s) { int n = 0; for (; *s; s++) n += !(*s >= 'A' && *s <= 'Z'); return n; }

/* cumle bicimlerinden BFS: her adimda EN SOLDAKI degiskeni her kuralla genislet */
static void uret(char bas, int L, Kume *cikti) {
    Kume gorulen = { 0 }, kuyruk = { 0 };
    char s[2] = { bas, 0 };
    kume_ekle(&gorulen, s); kume_ekle(&kuyruk, s);
    for (int i = 0; i < kuyruk.n; i++) {
        const char *f = kuyruk.d[i];
        const char *v = f; while (*v && !(*v >= 'A' && *v <= 'Z')) v++;
        if (!*v) { kume_ekle(cikti, f); continue; }            /* degisken kalmadi: dildeki bir dizgi */
        for (int r = 0; r < kural_n; r++) {
            if (kural[r].sol != *v) continue;
            char t[128];
            snprintf(t, sizeof t, "%.*s%s%s", (int)(v - f), f, kural[r].sag, v + 1);
            if (uc_sayisi(t) > L || (int)strlen(t) > 2 * L + 2) continue;   /* budama */
            if (kume_ekle(&gorulen, t)) kume_ekle(&kuyruk, t);
        }
    }
}

static int dengeli(const char *w) { long d = 0; for (; *w; w++) { d += *w == '(' ? 1 : -1; if (d < 0) return 0; } return d == 0; }

int main(void) {
    gramer("S=(S)S|");
    Kume dil = { 0 };
    uret('S', 12, &dil);
    printf("S -> ( S ) S | ε   tarafindan uretilen, uzunluk <= 12:\n");
    int katalan[] = { 1, 1, 2, 5, 14, 42, 132 };
    for (int u = 0; u <= 12; u += 2) {
        int say = 0, hepsi_dengeli = 1;
        for (int i = 0; i < dil.n; i++) if ((int)strlen(dil.d[i]) == u) { say++; hepsi_dengeli &= dengeli(dil.d[i]); }
        printf("  uzunluk %2d: %3d dizgi (Catalan C_%d = %3d), hepsi dengeli: %s\n", u, say, u / 2, katalan[u / 2], hepsi_dengeli ? "evet" : "HAYIR");
    }
    /* ters yon: uzunluk <= 12 olan butun dengeli dizgiler uretildi mi? */
    int eksik = 0, dengeli_toplam = 0;
    for (int u = 0; u <= 12; u++)
        for (long b = 0; b < (1L << u); b++) {
            char w[16]; for (int i = 0; i < u; i++) w[i] = (b >> (u - 1 - i) & 1) ? ')' : '('; w[u] = 0;
            if (!dengeli(w)) continue;
            dengeli_toplam++;
            int var = 0; for (int i = 0; i < dil.n && !var; i++) var = !strcmp(dil.d[i], w);
            eksik += !var;
        }
    printf("  uzunluk <= 12 olan %d dengeli dizginin uretilmeyeni: %d\n", dengeli_toplam, eksik);

    gramer("E=E+T|T;T=T*F|F;F=(E)|a");
    Kume ifade = { 0 };
    uret('E', 7, &ifade);
    printf("\nE -> E+T | T,  T -> T*F | F,  F -> (E) | a   uzunluk <= 7: %d dizgi\n  ", ifade.n);
    for (int i = 0; i < ifade.n && i < 24; i++) printf("%s ", ifade.d[i]);
    printf("...\n");
}
```

```
$ clang -std=c11 -Wall -Wextra -O2 uret.c -o uret && ./uret
S -> ( S ) S | ε   tarafindan uretilen, uzunluk <= 12:
  uzunluk  0:   1 dizgi (Catalan C_0 =   1), hepsi dengeli: evet
  uzunluk  2:   1 dizgi (Catalan C_1 =   1), hepsi dengeli: evet
  uzunluk  4:   2 dizgi (Catalan C_2 =   2), hepsi dengeli: evet
  uzunluk  6:   5 dizgi (Catalan C_3 =   5), hepsi dengeli: evet
  uzunluk  8:  14 dizgi (Catalan C_4 =  14), hepsi dengeli: evet
  uzunluk 10:  42 dizgi (Catalan C_5 =  42), hepsi dengeli: evet
  uzunluk 12: 132 dizgi (Catalan C_6 = 132), hepsi dengeli: evet
  uzunluk <= 12 olan 197 dengeli dizginin uretilmeyeni: 0

E -> E+T | T,  T -> T*F | F,  F -> (E) | a   uzunluk <= 7: 60 dizgi
  a a*a a+a (a) a*a*a a*a+a a+a*a (a)*a a*(a) (a*a) a+a+a (a)+a a+(a) a*a*a*a (a+a) ((a)) a*a*a+a a*a+a*a a+a*a*a (a)*a*a a*(a)*a a*a*(a) (a*a)*a a*(a*a) ...
```

Gramer verisi (`"S=(S)S|"`), program onu yorumluyor: değişkenler büyük harf, boş alternatif ε. İki yönlü bir doğrulama:

- **Ürettiği her şey dengeli.** Uzunluğu 12'ye kadar olan bütün üretilen dizgiler Ders 14.6'daki sayaçlı `dengeli` denetiminden geçiyor (**sağlamlık**: gramer fazla bir şey üretmiyor).
- **Her dengeli dizgiyi üretiyor.** $\{(, )\}^{\leq 12}$'nin bütün dizgilerini tek tek gezip dengeli olanların (197 tane) hepsinin üretildiğini denetledik (**tamlık**: gramer eksik bir şey bırakmıyor).

Uzunluk $2n$'deki dengeli dizgi sayıları **Catalan sayıları**, $C_n = \frac{1}{n+1}\binom{2n}{n}$ (Ders 6.14, 6.16): 1, 1, 2, 5, 14, 42, 132. Gramer, Catalan sayılarının özyinelemeli tanımının ($C_{n+1} = \sum_{i} C_i C_{n-i}$: ilk parantez çiftinin içi $i$ çift, dışı $n - i$ çift) bire bir sözdizimsel karşılığı.

Programın ikinci bölümü bir **aritmetik ifade** grameri, ve onun ürettiği 60 kısa dizgi: `a`, `a*a`, `a+a`, `(a)`, `a*a+a`, `(a+a)`, `((a))`... Bu grameri bölüm 4'te inceleyeceğiz.

---

## 3. Parse ağacı

Bir türetme, bir dizginin **nasıl** üretildiğini adım adım anlatıyor. Ama adımların sırası çoğunlukla önemsiz (hangi değişkeni önce genişlettiğimiz). Önemli olan, her değişkenin **hangi kuralla** genişletildiği, ve bu bilgi bir ağaç olarak çok daha iyi görünüyor:

> Bir **parse ağacı** (ayrıştırma ağacı, türetme ağacı): kökü başlangıç değişkeni, iç düğümleri değişkenler, yaprakları uç simgeler (ya da ε). $A \to X_1 X_2 \cdots X_k$ kuralıyla genişletilen bir $A$ düğümünün çocukları, soldan sağa $X_1, \ldots, X_k$. Yaprakları soldan sağa okumak, üretilen dizgiyi veriyor.

Her parse ağacı tam olarak bir en soldan türetmeye karşılık geliyor (ağacı önce-derinlik sırasıyla gezip her iç düğümde genişletmek), ve tersi. Bir derleyici için önemli olan ağaç: Ders 12.11 ve 13.17'deki **AST** (soyut sözdizimi ağacı), parse ağacından gereksiz düğümlerin (parantezler, tek çocuklu `E → T` zincirleri) atılmış hali.

---

## 4. Aritmetik ifadeler

Ders 13.30'daki ayrıştırıcının dilinin bir küçük hali:

$$
\begin{aligned}
E &\to E + T \mid T \\
T &\to T * F \mid F \\
F &\to (\,E\,) \mid a
\end{aligned}
$$

Üç değişken, üç **öncelik düzeyi**: $E$ (ifade) toplamlardan, $T$ (terim) çarpımlardan, $F$ (çarpan) atomlardan oluşuyor. `a` herhangi bir sayı ya da değişkenin yerini tutuyor (lexer'ın bir token'ı, Ders 14.1).

Gramer, öncelik ve birleşmeyi **yapısıyla** kodluyor. Bunu parse ağacında görmek için, gramerin ağacını kuran bir ayrıştırıcı:

```c
/* agac.c: E -> E+T | T, T -> T*F | F, F -> (E) | a  gramerinin parse agacini kuran ozyinelemeli inis.
   Sol ozyineleme dongulerle yaziliyor (EBNF: E -> T {+ T}), ama agac BNF'in sola yasli agaci olarak kuruluyor. */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct Dugum { char ad; int n; struct Dugum *c[3]; } Dugum;   /* ad: 'E','T','F' ya da uc simge */
static Dugum *dugum(char ad, int n, Dugum *a, Dugum *b, Dugum *c) {
    Dugum *d = malloc(sizeof *d); d->ad = ad; d->n = n; d->c[0] = a; d->c[1] = b; d->c[2] = c; return d;
}
static const char *p, *girdi;
static void hata(const char *beklenen) { printf("  hata: konum %ld, %s bekleniyordu, '%c' bulundu\n", (long)(p - girdi), beklenen, *p ? *p : '$'); exit(1); }

static Dugum *E(void);
static Dugum *F(void) {
    if (*p == 'a') { p++; return dugum('F', 1, dugum('a', 0, 0, 0, 0), 0, 0); }
    if (*p == '(') { p++; Dugum *e = E(); if (*p != ')') hata("')'"); p++;
                     return dugum('F', 3, dugum('(', 0, 0, 0, 0), e, dugum(')', 0, 0, 0, 0)); }
    hata("'a' ya da '('"); return NULL;
}
static Dugum *T(void) {
    Dugum *t = dugum('T', 1, F(), 0, 0);                         /* T -> F */
    while (*p == '*') { p++; t = dugum('T', 3, t, dugum('*', 0, 0, 0, 0), F()); }   /* T -> T * F */
    return t;
}
static Dugum *E(void) {
    Dugum *e = dugum('E', 1, T(), 0, 0);                         /* E -> T */
    while (*p == '+') { p++; e = dugum('E', 3, e, dugum('+', 0, 0, 0, 0), T()); }   /* E -> E + T */
    return e;
}

static void ciz(const Dugum *d, const char *onek, int son) {    /* agaci girintili ciz */
    printf("%s%s%c\n", onek, son ? "`-- " : "|-- ", d->ad);
    char yeni[256]; snprintf(yeni, sizeof yeni, "%s%s", onek, son ? "    " : "|   ");
    for (int i = 0; i < d->n; i++) ciz(d->c[i], yeni, i == d->n - 1);
}
/* en soldan turetme: cumle bicimini tut, en soldaki degiskeni agactaki cocuklariyla degistir */
static const Dugum *kuyruk[256]; static int kn;
static void turetme(const Dugum *kok) {
    kn = 0; kuyruk[kn++] = kok;
    for (;;) {
        for (int i = 0; i < kn; i++) printf("%c", kuyruk[i]->ad);
        int i = 0; while (i < kn && kuyruk[i]->n == 0) i++;
        if (i == kn) { printf("\n"); return; }
        printf("  =>  ");
        const Dugum *d = kuyruk[i];
        memmove(&kuyruk[i + d->n], &kuyruk[i + 1], (kn - i - 1) * sizeof *kuyruk);
        for (int j = 0; j < d->n; j++) kuyruk[i + j] = d->c[j];
        kn += d->n - 1;
    }
}

int main(int argc, char **argv) {
    for (int i = 1; i < argc; i++) {
        printf("%s:\n", argv[i]);
        p = girdi = argv[i];
        Dugum *kok = E();
        if (*p) hata("girdinin sonu");
        ciz(kok, "  ", 1);
        printf("  en soldan turetme:\n  ");
        turetme(kok);
    }
}
```

```
$ clang -std=c11 -Wall -Wextra -O2 agac.c -o agac && ./agac 'a+a*a'
a+a*a:
  `-- E
      |-- E
      |   `-- T
      |       `-- F
      |           `-- a
      |-- +
      `-- T
          |-- T
          |   `-- F
          |       `-- a
          |-- *
          `-- F
              `-- a
  en soldan turetme:
  E  =>  E+T  =>  T+T  =>  F+T  =>  a+T  =>  a+T*F  =>  a+F*F  =>  a+a*F  =>  a+a*a
```

Ağaçta `*`, `+`'dan **aşağıda**: önce `a*a` bir $T$ olarak kuruluyor, sonra bütün $T$, toplamanın sağ işleneni oluyor. Ağacı aşağıdan yukarı hesaplamak $a + (a \cdot a)$ veriyor, yani çarpma önce. Gramer bunu nasıl zorluyor? Bir `+` yalnızca $E$ düzeyinde, bir `*` yalnızca $T$ düzeyinde ortaya çıkabiliyor, ve $T$, $E$'nin bir **parçası**. Bir `+`'nın bir `*`'ın altında olabilmesinin tek yolu parantezler ($F \to (E)$):

```
$ ./agac '(a+a)*a' | tail -2
  en soldan turetme:
  E  =>  T  =>  T*F  =>  F*F  =>  (E)*F  =>  (E+T)*F  =>  (T+T)*F  =>  (F+T)*F  =>  (a+T)*F  =>  (a+F)*F  =>  (a+a)*F  =>  (a+a)*a
```

Türetme, $T \Rightarrow T * F$ ile başlıyor ve `+` ancak $F \Rightarrow (E)$ adımından sonra, parantezin **içinde** ortaya çıkıyor.

**Birleşme** de gramerde: $E \to E + T$ **sol özyinelemeli** (değişken, kendi kuralının en solunda). `a+a+a` için ağaç $(a + a) + a$, yani toplama soldan birleşiyor (çıkarma için `a-a-a` = $(a - a) - a$ olması gereken şey). $E \to T + E$ yazsaydık ağaç sağa yaslanırdı ve `a-a-a`, $a - (a - a)$ olurdu: yanlış.

Hatalı girdi için ayrıştırıcı, gramerin o noktada neyi beklediğini söylüyor:

```
$ ./agac 'a+*a'; ./agac '(a+a'
a+*a:
  hata: konum 2, 'a' ya da '(' bekleniyordu, '*' bulundu
(a+a:
  hata: konum 4, ')' bekleniyordu, '$' bulundu
```

### Sol özyineleme ve özyinelemeli iniş

Ayrıştırıcının kodu gramerin bire bir çevirisi: her değişken bir fonksiyon. Tek bir fark var: $E \to E + T$'yi doğrudan `E() { E(); ... }` diye yazmak **sonsuz özyineleme** demek (`E`, hiçbir karakter okumadan kendini çağırıyor). Özyinelemeli iniş ayrıştırıcıları sol özyinelemeyi kaldıramıyor. Çözüm, kuralın ürettiği dili bir **döngüyle** yazmak: $E \to E + T \mid T$, "$T$, ardından sıfır ya da daha fazla `+ T`" demek. Döngü sırasında ağacı sola yaslı kurarak (her yinelemede eski ağaç yeni düğümün **sol** çocuğu oluyor) gramerin ağacının aynısını elde ediyoruz. Ders 13.30'daki ayrıştırıcı da tam olarak böyleydi. Bu dönüşümü Faz 15'te sistematik olarak (sol özyinelemenin kaldırılması, LL(1) gramerler) yapacağız.

---

## 5. BNF ve EBNF

Matematiksel gösterim yerine, dil standartları kuralları metin olarak yazıyor. **BNF** (Backus–Naur Form), ALGOL 60 raporundan:

```
<ifade> ::= <ifade> "+" <terim> | <terim>
<terim> ::= <terim> "*" <carpan> | <carpan>
<carpan> ::= "(" <ifade> ")" | "a"
```

Değişkenler açılı parantezde, uç simgeler tırnakta, `::=` "türetilir". **EBNF** (Extended BNF, Niklaus Wirth 1977 ve ISO/IEC 14977), düzenli ifadelerin işleçlerini gramerlere taşıyor:

```
ifade  = terim, { "+", terim } ;
terim  = carpan, { "*", carpan } ;
carpan = "(", ifade, ")" | "a" ;
```

`{ X }` "sıfır ya da daha fazla X" (yıldız), `[ X ]` "isteğe bağlı" (?). EBNF bir CFG'den daha güçlü değil (her `{ X }`, yeni bir değişken ve iki kural olarak BNF'e açılabilir: Alıştırma 2), ama tekrarı özyineleme yerine döngü olarak anlatıyor: tam olarak özyinelemeli iniş ayrıştırıcısının yapısı. Bu yüzden pek çok dil standardı (Python, Go, JSON'un RFC 8259'u) EBNF benzeri bir gösterim kullanıyor.

---

## 6. Düzenli diller ⊂ bağlamdan bağımsız diller

Her düzenli dil bağlamdan bağımsız: bir DFA'nın her $q \xrightarrow{a} r$ geçişini bir $Q \to aR$ kuralına, her kabul durumunu $Q \to \varepsilon$ kuralına çevir. Ortaya çıkan gramerde her kuralın sağ tarafı "bir uç simge, ardından en fazla bir değişken": bir **sağ doğrusal** (right-linear) gramer. Ders 14.2'deki (a|ab)* DFA'sı:

$$
Q_0 \to a\,Q_1 \mid \varepsilon, \qquad Q_1 \to a\,Q_1 \mid b\,Q_0 \mid \varepsilon
$$

Ve kapsama **katı**: dengeli parantezler bağlamdan bağımsız ama düzenli değil (Ders 14.6). Düzenli dillerin sınırı, gramerde "değişken yalnızca en sağda" kısıtı: bir değişken bir şeyin **ortasında** göründüğünde ($S \to (S)S$'deki gibi, iki tarafında uç simgeler olan bir $S$), gramer iç içeliği, yani sınırsız belleği ifade edebiliyor.

---

## Alıştırmalar

**1** – `uret.c` ile $S \to aSb \mid \varepsilon$ gramerinin ürettiği dizgileri listele. Hangi dil? Ders 14.6'nın ilk düzenli olmayan dili.

**2** – EBNF'teki `{ X }` ve `[ X ]`'i BNF'e çeviren dönüşümü yaz: `A = B, { C } ;` kaç BNF kuralına açılıyor? Sol özyinelemeli ve sağ özyinelemeli iki çeviri arasında parse ağacı açısından fark ne?

**3** – Palindromlar ($\{a, b\}$ üzerinde) için bir CFG yaz ve `uret.c` ile uzunluğu 8'e kadar olanları üretip sayısını Ders 14.1, Alıştırma 4'teki formülle karşılaştır.

**4** – Aritmetik ifade gramerine çıkarma, bölme, tekli eksi ve sağdan birleşen üs (`^`) ekle. `2^3^2`'nin ağacı $2^{(3^2)}$ olmalı ve `-a^2`, $-(a^2)$. Hangi kurallar sol, hangileri sağ özyinelemeli olmalı?

**5** – Eşit sayıda `a` ve `b` içeren dizgiler (Ders 14.6'nın tablosunun son satırı) için bir CFG yaz. `uret.c` ve kaba kuvvet sayımıyla, uzunluğu 10'a kadar ürettiği dizgilerin tam olarak bu dil olduğunu doğrula. (İpucu: $S \to aSbS \mid bSaS \mid \varepsilon$.)

<details>
<summary>Cevaplar</summary>

**1** – `ε, ab, aabb, aaabbb, ...`: $\{a^kb^k\}$. Kural, iki tarafına aynı anda birer simge ekleyerek sayıyı "iki ucta" tutuyor: bir DFA'nın yapamadığı, gramerin tek kuralla yaptığı şey.

**2** – `A = B, { C } ;` → `A ::= B A'` ve `A' ::= C A' | ε` (sağ özyinelemeli, iki kural ve bir yeni değişken), ya da `A ::= A C | B` (sol özyinelemeli, iki kural, yeni değişken yok). İkisi aynı dili üretiyor ama ağaçları farklı: sağ özyinelemeli çeviri `B C C C`'yi sağa yaslı, sol özyinelemeli çeviri sola yaslı bir ağaçla veriyor. Bir işlemin birleşmesi önemliyse (çıkarma), hangi çevirinin seçildiği anlamı değiştiriyor.

**3** – $P \to aPa \mid bPb \mid a \mid b \mid \varepsilon$. `uret.c` uzunluk 0..8 için 1, 2, 2, 4, 4, 8, 8, 16, 16 veriyor; toplam $1 + 2 + 2 + 4 + 4 + 8 + 8 + 16 + 16 = 61$ (genel formül $2^{\lceil n/2 \rceil}$).

**4** – `E → E + T | E - T | T`, `T → T * U | T / U | U`, `U → - U | P`, `P → F ^ U | F`, `F → ( E ) | a`. Toplama/çarpma sol özyinelemeli (soldan birleşme), üs sağ özyinelemeli (`P → F ^ U`: sağ taraf yine bir üs ifadesi olabiliyor). Tekli eksinin üsten **düşük** öncelikli olması için `U` (tekli) `P`'nin (üs) üstünde: `-a^2` = $-(a^2)$. Ama `2^-1` de yazılabilsin diye üssün sağ işleneni `U`.

**5** – Sağlamlık: her kural `a` ile `b`'yi birlikte ekliyor. Tamlık: dengeli bir dizginin ilk harfi `a` ise, ona "eş" olan ilk `b` dizgiyi `a X b Y`'ye bölüyor ve `X`, `Y` yine dengeli (Ders 14.6'daki sayaç ilk kez sıfıra döndüğünde). Uzunluğu $2n$ olan bu dildeki dizgi sayısı $\binom{2n}{n}$, ve `uret.c`'nin sayıları denediğimizde tam olarak bu: uzunluk 0, 2, 4, 6, 8, 10 için 1, 2, 6, 20, 70, 252.

</details>

---

## Kaynaklar

- Noam Chomsky, "Three models for the description of language", *IRE Transactions on Information Theory*, 2(3), 1956.
- Peter Naur (ed.), "Revised Report on the Algorithmic Language ALGOL 60", *Communications of the ACM*, 6(1), 1963 (BNF).
- Niklaus Wirth, "What can we do about the unnecessary diversity of notation for syntactic definitions?", *Communications of the ACM*, 20(11), 1977 (EBNF).
- Michael Sipser, *Introduction to the Theory of Computation* (3. baskı), Bölüm 2.1 ("Context-Free Grammars").
- ISO/IEC 9899:2024 (C23), Ek A ("Language syntax summary"): C'nin bütün sözdiziminin bir CFG olarak dökümü.

**Sıradaki ders:** Belirsizlik. Bir dizginin iki farklı parse ağacı olunca ne olur, öncelik ve birleşmeyi gramerle kodlamak, ve "dangling else" problemi.
