---
title: "14.8 Belirsizlik"
description: "Bir dizginin birden çok parse ağacı olunca: belirsiz gramerin tanımı ve bir derleyici için anlamı; bölge üzerinde dinamik programlamayla bir dizginin parse ağaçlarını sayan C programı; E → E+E | E*E | (E) | a'da a+a*a'nın 2, a*a+a*a'nın 5, k terimli bir toplamın Catalan sayısı kadar (k = 20'de 1 767 263 190) ağacı olması, katmanlı gramerde hep 1; öncelik ve birleşmeyi gramerin katmanlarıyla kodlamak ve iki gramerin uzunluğu 9'a kadar aynı 257 dizgiyi ürettiğinin doğrulanması; sallanan else: if-if-else'in iki okunuşu, eşleşmiş/eşleşmemiş deyim grameriyle tek okunuşa indirmek (116 dizgide aynı dil), C'nin kuralı ve Clang'ın -Wdangling-else uyarısı; belirsizliğin karar verilemezliği ve doğası gereği belirsiz diller."
---

Ders 14.7'deki aritmetik ifade gramerini üç katmanla ($E$, $T$, $F$) yazmıştık, ve `a+a*a`'nın ağacında çarpmanın toplamanın altında kaldığını gördük. Neden bu kadar uğraştık? Çok daha kısa bir gramer aynı dili üretiyor:

$$
E \to E + E \mid E * E \mid (\,E\,) \mid a
$$

Bu derste bu kısa gramerin neyi yanlış yaptığına, ve bir programlama dilinin en eski sözdizimi tuzaklarından birine bakıyoruz.

---

## 1. Tanım

> Bir gramer **belirsizdir** (ambiguous), eğer dilinde **iki farklı parse ağacı** (eşdeğer olarak: iki farklı en soldan türetmesi) olan en az bir dizgi varsa.

Kısa gramerde `a+a*a` için iki ağaç var:

```
        E                        E
      / | \                    / | \
     E  +  E                  E  *  E
     |   / | \              / | \   |
     a  E  *  E            E  +  E  a
        |     |            |     |
        a     a            a     a

   a + (a * a)              (a + a) * a
```

İki ağaç aynı dizgiyi üretiyor, ama bir derleyici için çok farklı iki şey söylüyor: soldaki çarpmayı önce, sağdaki toplamayı önce yapıyor. $a = 2$ için biri 6, diğeri 8. Bir derleyicinin ön yüzünün işi metinden **anlam** çıkarmak, ve parse ağacı anlamın yapısı (Ders 13.17'deki AST, ağacın sadeleştirilmiş hali). Belirsiz bir gramer, programcının yazdığı metnin ne anlama geldiğini **söylemiyor**.

Belirsizlik gramerin bir özelliği, dilin değil: aynı dil için belirsiz olmayan bir gramer genellikle var (Ders 14.7'deki katmanlı gramer). Bölüm 4'te bunun her zaman mümkün olmadığını göreceğiz.

---

## 2. Ağaçları saymak

Bir dizginin bir gramerde kaç parse ağacı olduğunu hesaplayalım. Fikir, Ders 9.11'deki dinamik programlama: $N(A, i, j)$, $A$ değişkeninin $w$'nin $[i, j)$ bölgesini kaç farklı ağaçla ürettiği. Her $A \to X_1 \cdots X_k$ kuralı için bölgeyi $k$ parçaya bölmenin bütün yollarını dene, her parçanın ağaç sayılarını **çarp**, kurallar ve bölmeler üzerinden **topla**:

```c
/* say.c: bir dizginin bir gramerde KAC parse agaci oldugunu say (bolge uzerinde dinamik programlama).
   Gramer: buyuk harfler degisken, digerleri uc simge; ε kurali ve birim dongusu (A -> B -> A) yok varsayiliyor. */
#include <stdio.h>
#include <string.h>

typedef unsigned long long u64;
typedef struct { char sol; char sag[8]; } Kural;
static Kural R[32]; static int Rn;
static const char *w; static int n;
static u64 not_[26][64][64]; static char var_[26][64][64];

static void gramer(const char *g) {
    Rn = 0;
    while (*g) {
        char sol = g[0]; g += 2;
        for (;;) { Kural k = { sol, "" }; int i = 0; while (*g && *g != '|' && *g != ';') k.sag[i++] = *g++; R[Rn++] = k;
                   if (*g == '|') { g++; continue; } if (*g == ';') g++; break; }
    }
}
static u64 say(char A, int i, int j);
static u64 parcala(const char *s, int i, int j) {          /* s'nin simgeleri w[i..j)'yi kac bicimde uretir */
    if (!*s) return i == j;
    if (i >= j) return 0;                                   /* ε yok: her simge en az bir karakter */
    if (!(s[0] >= 'A' && s[0] <= 'Z')) return w[i] == s[0] ? parcala(s + 1, i + 1, j) : 0;
    u64 t = 0;
    int kalan = (int)strlen(s) - 1;                         /* geri kalan simgelerin her biri en az 1 karakter */
    for (int m = i + 1; m <= j - kalan; m++) {
        u64 a = say(s[0], i, m);
        if (a) t += a * parcala(s + 1, m, j);
    }
    return t;
}
static u64 say(char A, int i, int j) {
    if (var_[A - 'A'][i][j]) return not_[A - 'A'][i][j];
    var_[A - 'A'][i][j] = 1;
    u64 t = 0;
    for (int r = 0; r < Rn; r++) if (R[r].sol == A) t += parcala(R[r].sag, i, j);
    return not_[A - 'A'][i][j] = t;
}
static u64 agac_sayisi(const char *g, const char *girdi) {
    gramer(g); w = girdi; n = (int)strlen(girdi);
    memset(var_, 0, sizeof var_);
    return say(R[0].sol, 0, n);
}

int main(void) {
    const char *belirsiz = "E=E+E|E*E|(E)|a";
    const char *katmanli = "E=E+T|T;T=T*F|F;F=(E)|a";
    const char *ornek[] = { "a", "a+a", "a+a*a", "a+a+a", "(a+a)*a", "a*a+a*a", "a+a+a+a", "a+*a" };
    printf("%-10s %10s %10s\n", "dizgi", "belirsiz", "katmanli");
    for (int i = 0; i < 8; i++) printf("%-10s %10llu %10llu\n", ornek[i], agac_sayisi(belirsiz, ornek[i]), agac_sayisi(katmanli, ornek[i]));
    printf("\na+a+...+a (k tane a): belirsiz gramerde agac sayisi\n");
    char t[64];
    for (int k = 1; k <= 20; k++) {
        int u = 0; for (int i = 0; i < k; i++) { if (i) t[u++] = '+'; t[u++] = 'a'; } t[u] = 0;
        printf("  k=%2d: %llu%s", k, agac_sayisi(belirsiz, t), k % 4 == 0 ? "\n" : "");
    }
    /* sallanan else: i = "if b then", e = "else", x = bir deyim */
    const char *ifb = "S=iS|iSeS|x";
    const char *ifd = "S=M|U;M=iMeM|x;U=iS|iMeU";
    const char *de[] = { "x", "ix", "ixex", "iix", "iixex", "iixexex", "iiixex", "ixeix", "iiixexex" };
    printf("\n%-10s %10s %10s   (i = if b then, e = else)\n", "deyim", "belirsiz", "eslesmis");
    for (int i = 0; i < 9; i++) printf("%-10s %10llu %10llu\n", de[i], agac_sayisi(ifb, de[i]), agac_sayisi(ifd, de[i]));
}
```

```
$ clang -std=c11 -Wall -Wextra -O2 say.c -o say && ./say
dizgi        belirsiz   katmanli
a                   1          1
a+a                 1          1
a+a*a               2          1
a+a+a               2          1
(a+a)*a             1          1
a*a+a*a             5          1
a+a+a+a             5          1
a+*a                0          0

a+a+...+a (k tane a): belirsiz gramerde agac sayisi
  k= 1: 1  k= 2: 1  k= 3: 2  k= 4: 5
  k= 5: 14  k= 6: 42  k= 7: 132  k= 8: 429
  k= 9: 1430  k=10: 4862  k=11: 16796  k=12: 58786
  k=13: 208012  k=14: 742900  k=15: 2674440  k=16: 9694845
  k=17: 35357670  k=18: 129644790  k=19: 477638700  k=20: 1767263190

deyim        belirsiz   eslesmis   (i = if b then, e = else)
x                   1          1
ix                  1          1
ixex                1          1
iix                 1          1
iixex               2          1
iixexex             1          1
iiixex              3          1
ixeix               1          1
iiixexex            3          1
```

İlk tablo:

- **`a+a*a` belirsiz gramerde 2 ağaçlı**, yukarıda çizdiğimiz ikisi. Katmanlı gramerde 1.
- **`a+a+a` de 2 ağaçlı**: $(a + a) + a$ ve $a + (a + a)$. Toplama birleşmeli olduğu için sonuç aynı, ama çıkarma için ($(5 - 3) - 1 = 1$, $5 - (3 - 1) = 3$) değil. Belirsizlik yalnızca öncelikle değil, **birleşmeyle** de ilgili.
- **`a*a+a*a` 5 ağaçlı.** Dört işlenen, üç işleç, ve her işleç ağacın kökü olabilir.
- **`a+*a`** hiçbir gramerde yok: 0 ağaç, yani dilde değil. Sayma, üyelik sorusunu da cevaplıyor (sayı > 0).

İkinci tablo, $k$ terimli bir toplamın ağaç sayısı: 1, 1, 2, 5, 14, 42, 132, ... yine **Catalan sayıları** ($C_{k-1}$, Ders 14.7). Bir işleç dizisini parantezlemenin bütün yolları, ikili ağaçların sayısı. 20 terimli bir toplamın **1.7 milyar** farklı parse ağacı var. Belirsiz bir gramerle çalışan, bütün ağaçları üreten bir ayrıştırıcı (bazı genel ayrıştırma algoritmaları böyle çalışıyor) bu yüzden ağaçları tek tek değil, paylaşılan bir yapı ("parse ormanı", Ders 13.30'daki DAG'ın akrabası) olarak tutmak zorunda.

Sayma programının kendisi, Ders 14.9'daki CYK algoritmasının ve Faz 15'teki genel ayrıştırıcıların temel fikri: bir bölgeyi alt bölgelere bölüp sonuçları birleştirmek. Karmaşıklığı $O(n^3)$ civarında: $O(n^2)$ bölge, her birinde $O(n)$ bölme noktası.

---

## 3. Öncelik ve birleşmeyi gramerle kodlamak

Katmanlı gramer, belirsizliği iki kuralla kaldırıyor:

**Öncelik → katmanlar.** Her öncelik düzeyi için bir değişken: düşük öncelikli işleç üst katmanda ($E$, toplama), yüksek öncelikli alt katmanda ($T$, çarpma). Bir `+` yalnızca $E$'de, bir `*` yalnızca $T$'de ortaya çıkabildiği için, bir `+` bir `*`'ın altına ancak parantezle ($F \to (E)$) girebiliyor. Ağaç, öncelik sırasının dışında kurulamıyor.

**Birleşme → özyinelemenin yönü.** $E \to E + T$: işlecin **sol** işleneni aynı katman ($E$, yani başka bir toplam olabilir), sağ işleneni bir alt katman ($T$, toplam olamaz). `a+a+a`'nın tek okunuşu $(a + a) + a$: soldan birleşme. Sağdan birleşen bir işleç için (üs, atama) tersi: $P \to F \mathbin{\hat{}} P$.

İki gramerin gerçekten **aynı dili** ürettiğini Ders 14.7'deki üreticiyle doğrulayalım: ikisinin de uzunluğu sınıra kadar ürettiği dizgileri sıralayıp karşılaştır:

```c
/* ayni_dil.c: iki gramer cifti ayni dili mi uretiyor? (Ders 14.7'deki uret.c ile, uzunluk <= L) */
#define main uret_main
#include "../07/uret.c"
#undef main
static int kars(const void *a, const void *b) { return strcmp(*(char *const *)a, *(char *const *)b); }
static void karsilastir(const char *g1, const char *g2, int L) {
    Kume a = { 0 }, b = { 0 };
    gramer(g1); uret(g1[0], L, &a);
    gramer(g2); uret(g2[0], L, &b);
    qsort(a.d, a.n, sizeof *a.d, kars); qsort(b.d, b.n, sizeof *b.d, kars);
    int ayni = a.n == b.n;
    for (int i = 0; ayni && i < a.n; i++) ayni = !strcmp(a.d[i], b.d[i]);
    printf("%-26s ile %-26s uzunluk <= %d: %d ve %d dizgi, ayni dil: %s\n", g1, g2, L, a.n, b.n, ayni ? "evet" : "HAYIR");
}
int main(void) {
    karsilastir("E=E+E|E*E|(E)|a", "E=E+T|T;T=T*F|F;F=(E)|a", 9);
    karsilastir("S=iS|iSeS|x", "S=M|U;M=iMeM|x;U=iS|iMeU", 11);
}
```

```
$ clang -std=c11 -w -O2 ayni_dil.c -o ayni_dil && ./ayni_dil
E=E+E|E*E|(E)|a            ile E=E+T|T;T=T*F|F;F=(E)|a    uzunluk <= 9: 257 ve 257 dizgi, ayni dil: evet
S=iS|iSeS|x                ile S=M|U;M=iMeM|x;U=iS|iMeU   uzunluk <= 11: 116 ve 116 dizgi, ayni dil: evet
```

Birinci satır: uzunluğu 9'a kadar her iki gramer de aynı 257 dizgiyi üretiyor. Dil aynı, yalnızca katmanlı gramer her dizgiye **tek** bir yapı veriyor. (İkinci satırın gramerlerine bölüm 4'te geleceğiz.)

Bu yöntemin bedeli gramerin büyümesi: C'nin 15 öncelik düzeyi, standardın Ek A'sında 15 ayrı değişken (`multiplicative-expression`, `additive-expression`, `shift-expression`, ... `assignment-expression`) demek. Faz 15'te göreceğimiz ayrıştırıcı üreteçleri (yacc, bison) bu yüzden başka bir yol da sunuyor: belirsiz kısa grameri yazıp yanına bir **öncelik tablosu** (`%left '+'`, `%left '*'`) eklemek, ve ayrıştırıcının çakışmaları bu tabloya göre çözmesi. Ders 13.30'daki öncelik tırmanmalı ayrıştırıcı da aynı fikrin el yazımı hali.

---

## 4. Sallanan else

Programlama dillerinin en ünlü belirsizliği. Basitleştirilmiş bir deyim grameri ($i$: `if (b)`, $e$: `else`, $x$: herhangi bir deyim):

$$
S \to i\,S \mid i\,S\,e\,S \mid x
$$

`if (a) if (b) x; else y;`, yani $i\,i\,x\,e\,x$, iki biçimde okunabiliyor:

```
if (a)                         if (a)
    if (b) x;                      if (b) x;
    else y;                    else y;

else, IKINCI if'e ait          else, BIRINCI if'e ait
```

Birinci okunuşta `a` doğru ve `b` yanlışsa `y` çalışıyor; ikincisinde `a` yanlışsa. `else` hangi `if`'e ait? Gramer söylemiyor: say.c'nin ikinci tablosunda `iixex` belirsiz gramerde 2 ağaçlı, `iiixex` 3 ağaçlı (`else` üç `if`'ten herhangi birine ait olabilir).

Neredeyse bütün diller (C, C++, Java, JavaScript, Pascal) aynı kuralı seçiyor: **`else`, en yakın eşleşmemiş `if`'e aittir** (soldaki okunuş). Bu kural da bir gramerle kodlanabiliyor. Deyimleri ikiye ayır:

- **Eşleşmiş** ($M$): her `if`'inin bir `else`'i olan deyimler.
- **Eşleşmemiş** ($U$): en az bir `if`'i `else`'siz kalan deyimler.

$$
\begin{aligned}
S &\to M \mid U \\
M &\to i\,M\,e\,M \mid x \\
U &\to i\,S \mid i\,M\,e\,U
\end{aligned}
$$

Kilit kural $M \to i\,M\,e\,M$: bir `else`'in önündeki deyim **eşleşmiş** olmak zorunda. Yani `else`'siz bir `if`, bir `else`'in önünde duramaz: `else`, kendisinden önceki eşleşmemiş `if`'lerin en yakınını almak zorunda kalıyor. say.c'nin tablosunda bu gramerin sütunu hep 1, ve `ayni_dil`'in ikinci satırı, uzunluğu 11'e kadar iki gramerin aynı 116 dizgiyi ürettiğini gösteriyor: dil aynı, okunuş tek.

C'de bu kuralın sonucunu görelim, girintinin **yalan söylediği** bir programla:

```c
#include <stdio.h>
static void dene(int a, int b) {
    printf("a=%d b=%d: ", a, b);
    if (a)
        if (b) printf("x\n");
    else                                   /* girinti yalan soyluyor */
        printf("y\n");
    if (!a) printf("(hicbir sey)\n");
}
int main(void) { dene(1, 1); dene(1, 0); dene(0, 1); dene(0, 0); }
```

```
$ clang -std=c11 -Wall -O2 sallanan.c -o sallanan && ./sallanan
sallanan.c:6:5: warning: add explicit braces to avoid dangling else [-Wdangling-else]
1 warning generated.
a=1 b=1: x
a=1 b=0: y
a=0 b=1: (hicbir sey)
a=0 b=0: (hicbir sey)
```

Girinti `else`'in ilk `if`'e ait olduğunu söylüyor, ama derleyici onu ikinciye bağladı: `a=1 b=0` için `y` yazdırıldı, `a=0` için hiçbir şey. Gramer girintiyi görmüyor. Clang, tam olarak bu durum için `-Wall` içinde bir uyarı veriyor: "add explicit braces to avoid dangling else". Python bu sorunu girintiyi **sözdiziminin parçası** yaparak, Go ve Rust her `if` gövdesinde süslü parantezi **zorunlu** tutarak, Ada ve Bash ise her `if`'i bir `end if` / `fi` ile kapatarak hiç yaşamıyor: hepsi dili, belirsizliğin ortaya çıkamayacağı biçimde tasarlamak.

---

## 5. Belirsizliğin sınırları

İki teorem, belirsizliğin neden bir "araçla bulunup düzeltilecek" şey olmadığını gösteriyor:

- **Bir CFG'nin belirsiz olup olmadığı karar verilemez** (Cantor 1962; Floyd 1962; Chomsky ve Schützenberger 1963). Verilen bir gramer için "belirsiz mi?" sorusunu her gramer için doğru cevaplayan bir algoritma yok. Ders 14.11'deki kararsızlığın bir örneği, ve kanıtı Post'un denklik probleminden geliyor. Pratikte ayrıştırıcı üreteçleri daha **dar** bir sınıfı (LR(1), Faz 15) denetliyor: bir gramer LR(1) ise kesinlikle belirsiz değil, ve üreteç bir çakışma bildiriyorsa gramer ya belirsiz ya da yalnızca LR(1) değil.
- **Doğası gereği belirsiz diller var.** Bazı bağlamdan bağımsız diller için **hiçbir** belirsiz olmayan gramer yok. Klasik örnek:

$$
L = \{ a^i b^j c^k : i = j \text{ ya da } j = k \}
$$

$a^n b^n c^n$ biçimindeki dizgiler iki koşulu da sağlıyor, ve her gramerde bu dizgilerin bazıları iki farklı yoldan (biri $a$'larla $b$'leri, diğeri $b$'lerle $c$'leri eşleştiren) türetilmek zorunda (Parikh 1961/1966). Neyse ki programlama dillerinde böyle yapılar pek yok: bir dilin tasarımcısı, belirsizliği gramerden atabileceği biçimde tasarlıyor.

---

## Alıştırmalar

**1** – `say.c` ile `a*a*a*a*a` için iki gramerdeki ağaç sayısını hesapla. Belirsiz gramerde `(a+a)+(a+a)` kaç ağaçlı? Parantezlerin ağaç sayısını neden düşürdüğünü açıkla.

**2** – Belirsiz grameri `E → E+E | E*E | (E) | a` ile Ders 14.7, Alıştırma 4'teki genişletilmiş gramerin (çıkarma, bölme, tekli eksi, üs) belirsiz bir sürümünü yaz. `-a^2`, `a-a-a` ve `a^a^a` için ağaç sayılarını hesapla. Katmanlı gramerde hepsi 1 olmalı.

**3** – Ders 14.7'deki $S \to (S)S \mid \varepsilon$ belirsiz mi? Peki $S \to SS \mid (S) \mid \varepsilon$? İkinci gramerde `()()()`'ın kaç ağacı var? (İpucu: ε yüzünden `say.c` doğrudan kullanılamıyor; $\varepsilon$ bir dizgiyi sonsuz sayıda ağaçla üretebiliyor mu?)

**4** – Sallanan else gramerine `while (b) S` (sembol $w$) ekle. $w\,i\,x\,e\,x$ belirsiz mi? Eşleşmiş/eşleşmemiş gramerinde `while`'ı hangi değişkenlere eklemek gerekir?

**5** – Kendi deyim gramerini, sallanan else'in hiç ortaya çıkamayacağı biçimde (Ada gibi `if ... then ... else ... end if`) tasarla. Ağaç sayısının hep 1 olduğunu `say.c` ile 8 simgeye kadar bütün dizgilerde doğrula.

<details>
<summary>Cevaplar</summary>

**1** – Belirsiz gramerde $C_4 = 14$, katmanlı gramerde 1. `(a+a)+(a+a)`: 1 ağaç. Parantezler bir alt ifadeyi tek bir $F$'ye (belirsiz gramerde tek bir `(E)`'ye) kapatıyor, ve dış toplamın iki işleneni artık tek parça: yalnızca bir `+` serbest kalıyor. Parantezler, programcının belirsizliği **elle** çözmesi.

**2** – `E → E+E | E-E | E*E | E/E | -E | E^E | (E) | a`. `a-a-a`: 2, `a^a^a`: 2, `-a^2`: 2 (eksi önce mi, üs önce mi). Belirsizlik her işleç çiftinde ortaya çıkıyor.

**3** – $S \to (S)S \mid \varepsilon$ belirsiz değil: bir dizginin ilk parantezinin eşi tek, ve kural tam olarak oradan bölüyor. $S \to SS \mid (S) \mid \varepsilon$ belirsiz ve kötüsü: `()()()` iki ağaçtan fazla (birleşme gibi: $(SS)S$, $S(SS)$), ve ε yüzünden **sonsuz** sayıda ağaç var ($S \to SS \to S\varepsilon \to \ldots$, herhangi bir yere istediğin kadar ε eklenebiliyor). Bu yüzden ε kuralları ve birim döngüleri, gramerleri Ders 14.9'daki Chomsky normal formuna çevirirken ilk temizlenen şeyler.

**4** – $w\,i\,x\,e\,x$ belirsiz değil (yalnızca bir `if` var), ama $i\,w\,i\,x\,e\,x$ belirsiz: `else` içteki ya da dıştaki `if`'e ait olabilir, ve aradaki `while` bunu değiştirmiyor. `M → w M` ve `U → w U`: `while`'ın gövdesi eşleşmişse kendisi de eşleşmiş.

**5** – `S → i S e S f | i S f | x` ($f$: `end if`). Her `if` kendi `end if`'i ile kapandığı için bir `else`'in hangi `if`'e ait olduğu her zaman belli: en yakın **kapanmamış** `if`, ve onun `end if`'i ile sınırlı. `say.c`'nin döngüsüyle $\{i, e, f, x\}$ üzerindeki her dizgide sayı 0 ya da 1 çıkmalı.

</details>

---

## Kaynaklar

- Michael Sipser, *Introduction to the Theory of Computation* (3. baskı), Bölüm 2.1 ("Ambiguity").
- Aho, Lam, Sethi, Ullman, *Compilers: Principles, Techniques, and Tools* (2. baskı), Bölüm 4.2.5 (belirsizlik), 4.3.2 (belirsizliği kaldırmak, sallanan else'in eşleşmiş/eşleşmemiş grameri) ve 4.8 (belirsiz gramerleri öncelik bildirimleriyle kullanmak).
- Rohit J. Parikh, "On Context-Free Languages", *Journal of the ACM*, 13(4), 1966 (doğası gereği belirsiz diller).
- Robert W. Floyd, "On ambiguity in phrase structure languages", *Communications of the ACM*, 5(10), 1962; David G. Cantor, "On the ambiguity problem of Backus systems", *Journal of the ACM*, 9(4), 1962.
- ISO/IEC 9899:2024 (C23), §6.8.4.1 ("The if statement": "An else is associated with the lexically nearest preceding if that is allowed by the syntax").

**Sıradaki ders:** Yığınlı otomat. Bir sonlu otomata bir yığın eklemek, bağlamdan bağımsız gramerlerle denkliği, Chomsky normal formu ve her CFG için $O(n^3)$'te çalışan CYK algoritması.
