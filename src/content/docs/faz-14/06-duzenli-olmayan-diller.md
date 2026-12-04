---
title: "14.6 Düzenli olmayan diller"
description: "Sonlu belleğin sınırı: pompalama önsavının ifadesi ve güvercin yuvası ilkesiyle kanıtı; bir DFA üzerinde x, y, z ayrıştırmasını otomatik bulan ve y'yi pompalayıp dilde kalındığını doğrulayan bir C programı; önsavı bir 'oyun' olarak kullanıp {aⁿbⁿ}'nin, kapanış özellikleriyle de dengeli parantezlerin düzenli olmadığını kanıtlamak; derinliği k'ye kadar sınırlı her DFA'nın tam olarak (^(k+1) )^(k+1) dizgisinde yanıldığı, 0'dan 6'ya kadar her k için ölçülen; Myhill–Nerode tablosunun köşegen çıkması; Python'un sınırlı derinlikli deseni ve Perl'in özyinelemeli (?1) deseniyle 'düzenli ifade' adının pratikte neden artık düzenli olmadığı; asallar, ww ve palindromlar."
---

Ders 14.2'den beri sonlu otomatların neler **yapabildiğini** gördük: tamsayı sabitleri, düzenli ifadeler, alt dizgi arama. Ders 14.5'te Myhill–Nerode teoremi, bir dilin düzenli olması için gerekli ve yeterli şartı verdi: sonlu sayıda "gelecek" sınıfı. Bu ders, o şartın **bozulduğu** dillere bakıyor: hiçbir DFA'nın, hiçbir NFA'nın, hiçbir düzenli ifadenin tanıyamayacağı diller. Ve bunların en önemlisi, bir derleyicinin her gün karşılaştığı bir dil: dengeli parantezler.

---

## 1. Sezgi: sonlu bellek

Bir DFA'nın bütün belleği hangi durumda olduğu. $n$ durumlu bir DFA, girdiden en fazla $n$ farklı "durum" hatırlayabilir. Şimdi şu dili düşün:

$$
L = \{ a^k b^k : k \geq 0 \} = \{\varepsilon, ab, aabb, aaabbb, \ldots\}
$$

Bir makinenin bu dili tanıması için, `a`'ları okurken **kaç tane** okuduğunu hatırlaması, sonra `b`'leri bununla karşılaştırması gerekiyor. Sayı ne kadar büyük olabilir? Sınırsız. $n$ durumlu bir DFA, $n + 1$ `a` okuduktan sonra (güvercin yuvası, Ders 6.15) iki farklı sayıyı aynı durumda temsil etmek zorunda kalıyor, ve o andan sonra onları ayırt edemiyor.

Bu sezgiyi kesin bir araca çevirmenin iki yolu var: Ders 14.5'teki Myhill–Nerode teoremi, ve daha eski ve daha yaygın olarak öğretilen **pompalama önsavı**.

---

## 2. Pompalama önsavı

> **Pompalama önsavı** (pumping lemma, Bar-Hillel, Perles, Shamir 1961): $L$ düzenli bir dilse, öyle bir $p \geq 1$ (pompalama uzunluğu) vardır ki, $|w| \geq p$ olan her $w \in L$ şöyle yazılabilir: $w = xyz$, ve
>
> 1. $|y| > 0$,
> 2. $|xy| \leq p$,
> 3. her $i \geq 0$ için $xy^iz \in L$.

Yani dilin yeterince uzun her dizgisinin başına yakın bir yerde "pompalanabilen" bir parça var: onu silmek ($i = 0$) ya da istediğin kadar tekrarlamak dilden çıkarmıyor.

**Kanıt.** $L$'yi tanıyan $p$ durumlu bir DFA al. $|w| \geq p$ olan $w \in L$'yi okurken DFA'nın uğradığı ilk $p + 1$ durum $r_0, r_1, \ldots, r_p$. Yalnızca $p$ farklı durum olduğu için ikisi aynı: $r_i = r_j$, $i < j \leq p$ (güvercin yuvası). $x = w_1 \cdots w_i$, $y = w_{i+1} \cdots w_j$, $z$ geri kalanı. $y$, DFA'yı $r_i$'den yine $r_i$'ye götürüyor: bir **döngü**. Döngüyü hiç dolaşmamak ya da istediğin kadar dolaşmak, $z$'yi okumaya aynı durumdan başlamak demek, ve $z$ okununca aynı kabul durumunda bitiliyor. $|y| = j - i > 0$ ve $|xy| = j \leq p$. $\blacksquare$

Kanıt yapıcı: bir DFA ve bir dizgi verilince $x$, $y$, $z$'yi bulabiliriz. Dil, `a`'larının sayısı 3'ün katı olan dizgiler; DFA, `a`'ları 3'e göre sayan 3 durumlu makine (Ders 14.2, Alıştırma 4'ün akrabası):

```c
/* pompa.c: bir DFA uzerinde pompalama onsavinin ayristirmasini bul ve dogrula.
   Dil: 'a' sayisi 3'un kati olan {a,b} dizgileri. DFA: 3 durum (a'larin sayisi mod 3). */
#include <stdio.h>
#include <string.h>

enum { N = 3 };
static int delta(int q, char c) { return c == 'a' ? (q + 1) % 3 : q; }
static int kabul_mu(const char *w) { int q = 0; for (; *w; w++) q = delta(q, *w); return q == 0; }

int main(int argc, char **argv) {
    const char *w = argc > 1 ? argv[1] : "aaabbb";   /* dilde ve |w| >= N olmali */
    int yol[64], q = 0; yol[0] = q;
    for (int i = 0; w[i]; i++) yol[i + 1] = q = delta(q, w[i]);
    printf("w = %s, durumlar:", w);
    for (int i = 0; i <= (int)strlen(w); i++) printf(" %d", yol[i]);
    printf("\n");
    /* ilk N+1 durumdan ikisi ayni olmak zorunda (guvercin yuvasi, Ders 6.15) */
    int i = -1, j = -1;
    for (int a = 0; a <= N && i < 0; a++) for (int b = a + 1; b <= N; b++) if (yol[a] == yol[b]) { i = a; j = b; break; }
    char x[64], y[64], z[64];
    snprintf(x, sizeof x, "%.*s", i, w); snprintf(y, sizeof y, "%.*s", j - i, w + i); snprintf(z, sizeof z, "%s", w + j);
    printf("durum %d, %d. ve %d. adimda tekrar ediyor: x = \"%s\", y = \"%s\", z = \"%s\"  (|xy| = %d <= %d, |y| = %d > 0)\n",
           yol[i], i, j, x, y, z, j, N, j - i);
    for (int k = 0; k <= 4; k++) {
        char t[256] = ""; strcat(t, x);
        for (int r = 0; r < k; r++) strcat(t, y);
        strcat(t, z);
        printf("  x y^%d z = %-14s %s\n", k, t, kabul_mu(t) ? "dilde" : "DILDE DEGIL");
    }
}
```

```
$ clang -std=c11 -Wall -Wextra -O2 pompa.c -o pompa && ./pompa && ./pompa babbaa
w = aaabbb, durumlar: 0 1 2 0 0 0 0
durum 0, 0. ve 3. adimda tekrar ediyor: x = "", y = "aaa", z = "bbb"  (|xy| = 3 <= 3, |y| = 3 > 0)
  x y^0 z = bbb            dilde
  x y^1 z = aaabbb         dilde
  x y^2 z = aaaaaabbb      dilde
  x y^3 z = aaaaaaaaabbb   dilde
  x y^4 z = aaaaaaaaaaaabbb dilde
w = babbaa, durumlar: 0 0 1 1 1 2 0
durum 0, 0. ve 1. adimda tekrar ediyor: x = "", y = "b", z = "abbaa"  (|xy| = 1 <= 3, |y| = 1 > 0)
  x y^0 z = abbaa          dilde
  x y^1 z = babbaa         dilde
  x y^2 z = bbabbaa        dilde
  x y^3 z = bbbabbaa       dilde
  x y^4 z = bbbbabbaa      dilde
```

`aaabbb`'de durum 0, başta ve üç `a`'dan sonra tekrar ediyor: $y = $ `aaa`, ve `aaa`'yı silmek ya da çoğaltmak `a` sayısını 3'ün katı olarak bırakıyor. `babbaa`'da ilk tekrar daha erken, ilk `b`'de: $y = $ `b`. Önsav, $y$'nin **var olduğunu** söylüyor, hangisi olacağını değil: hangi döngünün bulunacağı dizgiye bağlı.

### Önsavı kullanmak: bir oyun

Önsav düzenli dillerin bir özelliği. Bir dilin düzenli **olmadığını** göstermek için çelişki yoluyla kullanılıyor (Ders 6.3), ve kanıtı iki oyuncu arasında bir oyun olarak düşünmek, niceleyicileri (her, var) doğru sırada tutmanın en kolay yolu:

1. **Rakip** bir $p$ seçer (önsavın "öyle bir $p$ vardır"ı: rakibin hamlesi).
2. **Sen** dilden, $|w| \geq p$ olan bir $w$ seçersin.
3. **Rakip**, şartlara uyan bir $w = xyz$ bölmesi seçer.
4. **Sen**, $xy^iz \notin L$ olan bir $i$ bulursan kazanırsın.

Her $p$ ve her bölme için kazanabiliyorsan, dil düzenli değil.

**$L = \{a^k b^k\}$ düzenli değildir.** Rakip $p$'yi seçsin. $w = a^p b^p$ seç. Rakip nasıl bölerse bölsün, $|xy| \leq p$ olduğu için $x$ ve $y$ tamamen ilk $p$ simgenin, yani `a`'ların içinde: $y = a^m$, $m \geq 1$. $i = 2$ seç: $xy^2z = a^{p+m} b^p$, `a`'lar `b`'lerden fazla, dilde değil. $\blacksquare$

$w$'yi seçmek işin sanatı: $w = (ab)^p$ seçseydin rakip $y = ab$ seçer ve pompalamak dilde kalırdı (`ab`'ler bir sayı tutmuyor). İyi bir $w$, $|xy| \leq p$ şartı yüzünden rakibi dizginin "kırılgan" bir kısmına sıkıştırıyor.

---

## 3. Dengeli parantezler

$\Sigma = \{(, )\}$ üzerinde **dengeli** dizgiler: her `(` sonra gelen bir `)` ile eşleşiyor, ve hiçbir önekte `)`'lerin sayısı `(`'lerinkini aşmıyor. `(()())` dengeli, `(()`, `())(` değil.

**Düzenli değildir.** Doğrudan pompalamayla: $w = (^p )^p$ seç; $y$ tamamen `(`'lerin içinde, ve $i = 2$ fazladan `(` bırakıyor. Ama daha zarif bir yol var, **kapanış özellikleri**: düzenli diller kesişim altında kapalı (Ders 14.5, Alıştırma 5'teki çarpım yapısı). Dengeli parantez dili $D$ düzenli olsaydı, düzenli bir dille kesişimi de düzenli olurdu:

$$
D \cap L(\texttt{(}^*\texttt{)}^*) = \{ (^k )^k : k \geq 0 \}
$$

Bu, $\{a^k b^k\}$'nin harfleri değiştirilmiş hali, ve düzenli olmadığını az önce kanıtladık. Dolayısıyla $D$ düzenli değil. $\blacksquare$

Bir programlama dili açısından bu sonucun anlamı büyük: iç içe parantezler, iç içe süslü parantezler, iç içe `if`'ler, iç içe ifadeler: **hiçbiri** bir sonlu otomatla, yani bir lexer ile denetlenemez. Bir derleyicinin yapısının iki katmanlı olmasının nedeni bu. Lexer düzenli parçaları (token'ları) tanıyor; iç içe yapıyı **parser** tanıyor, ve parser'ın bir sonlu otomattan daha fazla belleği var: bir **yığın** (Ders 14.9).

### Her sonlu tahmin bir yerde yanılır

Derinliği **sınırlı** dengeli parantezler ise düzenli: derinliği en fazla $k$ olanları tanıyan $k + 2$ durumlu bir DFA kolay (derinlik $0, 1, \ldots, k$ ve bir ölü durum). Gerçek dil (sınırsız bir sayaçla) ile bu DFA'ları karşılaştıralım, ve her $k$ için DFA'nın yanıldığı **ilk** dizgiyi (shortlex sırada) bulalım:

```c
/* parantez.c: dengeli parantezler. (1) derinligi en fazla k olanlari taniyan DFA'lar ve ilk yanildiklari dizgi,
   (2) Myhill-Nerode: "(^i" onekleri ikiser ikiser ayirt edilebiliyor. */
#include <stdio.h>
#include <string.h>

static int dengeli(const char *w) {                /* gercek dil: bir sayac (sinirsiz bellek) */
    long d = 0;
    for (; *w; w++) { d += *w == '(' ? 1 : -1; if (d < 0) return 0; }
    return d == 0;
}
static int dfa_k(const char *w, int k) {           /* k+2 durum: derinlik 0..k ve olu durum */
    int q = 0;                                     /* q = derinlik, k+1 = olu */
    for (; *w; w++) {
        if (q == k + 1) return 0;
        q += *w == '(' ? 1 : -1;
        if (q < 0 || q > k) q = k + 1;
    }
    return q == 0;
}
static int ilk_hata(int k, char *bulunan) {        /* shortlex sirayla ilk uyusmazlik */
    char w[64];
    for (int u = 0; u <= 2 * k + 4; u++)
        for (long b = 0; b < (1L << u); b++) {
            for (int i = 0; i < u; i++) w[i] = (b >> (u - 1 - i) & 1) ? ')' : '(';
            w[u] = '\0';
            if (dfa_k(w, k) != dengeli(w)) { strcpy(bulunan, w); return u; }
        }
    return -1;
}

int main(void) {
    printf(" k  durum  ilk yanildigi dizgi      DFA      gercek\n");
    for (int k = 0; k <= 6; k++) {
        char w[64]; ilk_hata(k, w);
        printf("%2d  %5d  %-22s  %-7s  %s\n", k, k + 2, w, dfa_k(w, k) ? "kabul" : "red", dengeli(w) ? "kabul" : "red");
    }
    printf("\nMyhill-Nerode tablosu: satir \"(^i\", sutun \")^j\", hucre: (^i )^j dengeli mi?\n     ");
    for (int j = 0; j < 8; j++) printf(" )^%d", j);
    printf("\n");
    for (int i = 0; i < 8; i++) {
        printf("(^%d  ", i);
        for (int j = 0; j < 8; j++) {
            char w[64] = "";
            for (int t = 0; t < i; t++) strcat(w, "(");
            for (int t = 0; t < j; t++) strcat(w, ")");
            printf("  %c ", dengeli(w) ? '1' : '.');
        }
        printf("\n");
    }
}
```

```
$ clang -std=c11 -Wall -Wextra -O2 parantez.c -o parantez && ./parantez
 k  durum  ilk yanildigi dizgi      DFA      gercek
 0      2  ()                      red      kabul
 1      3  (())                    red      kabul
 2      4  ((()))                  red      kabul
 3      5  (((())))                red      kabul
 4      6  ((((()))))              red      kabul
 5      7  (((((())))))            red      kabul
 6      8  ((((((()))))))          red      kabul

Myhill-Nerode tablosu: satir "(^i", sutun ")^j", hucre: (^i )^j dengeli mi?
      )^0 )^1 )^2 )^3 )^4 )^5 )^6 )^7
(^0    1   .   .   .   .   .   .   . 
(^1    .   1   .   .   .   .   .   . 
(^2    .   .   1   .   .   .   .   . 
(^3    .   .   .   1   .   .   .   . 
(^4    .   .   .   .   1   .   .   . 
(^5    .   .   .   .   .   1   .   . 
(^6    .   .   .   .   .   .   1   . 
(^7    .   .   .   .   .   .   .   1 
```

Her $k$ için ilk hata tam olarak $(^{k+1})^{k+1}$: DFA'nın sayabileceğinden bir fazla derinlik. Hiçbir $k$ yetmiyor: bir sonraki derinlik her zaman bir hata. Yanılmayan bir DFA için sonsuz sayıda durum gerekirdi.

Altındaki tablo, Ders 14.5'teki Myhill–Nerode teoreminin bu dile uygulanması: satırlar $(^i$ önekleri, sütunlar $)^j$ sonekleri, ve hücre "birleşim dengeli mi". Tablo bir **birim matris**: her önek, yalnızca tam olarak kendi uzunluğundaki sonekle kabul ediliyor. Dolayısıyla $i \neq i'$ için $(^i$ ve $(^{i'}$, $)^i$ soneki tarafından **ayırt ediliyor**: ikisi aynı DFA durumunda olamaz. Tablo sonsuza kadar böyle devam ettiği için $\equiv_D$'nin sonsuz sayıda sınıfı var, ve Myhill–Nerode'a göre $D$ düzenli değil: pompalamaya gerek kalmadan ikinci bir kanıt.

---

## 4. "Düzenli ifade" adı pratikte

Python'un `re`'si, Perl'in, PCRE'nin ve JavaScript'in "düzenli ifadeleri", Ders 14.4'teki altı kuralın çok ötesine geçiyor. Sınırlı derinlikli parantezleri tanımak için Python'da iç içe yazmak gerekiyor:

```
$ python3 -c "import re; p=r'^(\((\((\(\)|)*\)|)*\)|)*$'  # derinligi 3'e kadar ..."
()         kabul
(())       kabul
((()))     kabul
(((())))   red
```

Derinlik 3'e kadar tanıyor, 4'te yanılıyor: yukarıdaki $k = 3$ DFA'sının tam olarak aynısı, bir düzenli ifade olarak. Perl ve PCRE ise bir **özyineleme** operatörü sunuyor: `(?1)`, "birinci grubun desenini burada tekrar uygula":

```
$ perl -e 'for my $w ("(()())", "((())", "()(()())", "())(") { printf "%-10s %s\n", $w, ($w =~ /^(\((?1)*\))*$/ ? "dengeli" : "dengesiz"); }'
(()())     dengeli
((())      dengesiz
()(()())   dengeli
())(       dengesiz
```

Bu desen, **her** derinlikteki dengeli parantezleri tanıyor, yani bu dersin kanıtladığı gibi düzenli olmayan bir dili. Bu artık bir düzenli ifade değil: Ders 14.7'deki bağlamdan bağımsız gramerlerin bir gösterimi, ve geri izleyen bir motorun yığını (özyineleme) üzerinde çalışıyor. Geri başvurular (`(a+)\1`, "aynı şeyin iki kopyası") daha da ileri gidiyor: $\{ww\}$ gibi bağlamdan bağımsız bile olmayan dilleri tanıyabiliyorlar. Bedeli Ders 14.4'teki üstel zaman ve, geri başvurularla, NP-zorluk.

Pratik kural, Stack Overflow'un efsanevi cevabındaki gibi: HTML, JSON, bir programlama dili ya da iç içe herhangi bir yapı **düzenli ifadeyle ayrıştırılmaz**. Onlar için bir ayrıştırıcı gerekiyor.

---

## 5. Başka düzenli olmayan diller

| dil | neden düzenli değil |
| --- | --- |
| $\{a^k b^k\}$ | sınırsız bir sayıyı hatırlamak |
| dengeli parantezler | aynı, iç içe |
| $\{ww : w \in \{a,b\}^*\}$ (bir dizginin iki kopyası) | $w$'nin tamamını hatırlamak |
| palindromlar $\{w : w = w^R\}$ | aynı, ters sırada |
| $\{a^{n^2}\}$, $\{a^p : p \text{ asal}\}$ | uzunluklar "düzenli aralıklarla" artmıyor (Alıştırma 3) |
| eşit sayıda `a` ve `b` içeren dizgiler | $\cap\, a^*b^* = \{a^kb^k\}$ |

İlk iki satır ve son satır, bir **yığınla** (Ders 14.9) tanınabiliyor: bağlamdan bağımsız diller. $\{ww\}$ ve asal uzunluklar bunu da aşıyor: ancak bir Turing makinesi (Ders 14.10) onları tanıyabiliyor. Bu üç katmanlı yapı, Ders 14.12'deki Chomsky hiyerarşisinin ta kendisi.

---

## Alıştırmalar

**1** – `pompa.c`'yi Ders 14.2'deki (a|ab)* DFA'sı için uyarla ve `abaab` dizgisi için ayrıştırmayı bul. $p = 3$ ama dizginin uzunluğu 5: ilk tekrar nerede? $y$ hangi parça çıkıyor?

**2** – Pompalama önsavının **tersi** doğru mu? Yani önsavın şartlarını sağlayan her dil düzenli midir? (İpucu: $\{a^i b^j c^j : i \geq 1\} \cup \{b^j c^k\}$ dilini düşün. Bu dil pompalanabiliyor ama düzenli değil.) Bu, pompalama önsavının yalnızca "düzenli değil" kanıtlamak için kullanılabildiğini, "düzenli" kanıtlamak için kullanılamadığını gösteriyor.

**3** – $\{a^{n^2} : n \geq 0\}$'nin düzenli olmadığını pompalamayla kanıtla. ($w = a^{p^2}$ seç; $xy^2z$'nin uzunluğu $p^2$ ile $(p+1)^2$ arasında kalıyor.) Asal uzunluklar için benzer bir kanıt bul.

**4** – $\{w \in \{a, b\}^* : w$ eşit sayıda `ab` ve `ba` alt dizgisi içeriyor$\}$ düzenli mi? Şaşırtıcı cevabı kanıtla. (İpucu: ilk ve son harfe bak.)

**5** – Bir lexer, C'nin `/* ... */` yorumlarını tanıyabilir mi? Yorumlar iç içe olsaydı (`/* a /* b */ c */`, bazı dillerde, örneğin Rust'ta, öyle) tanıyabilir miydi? Rust'ın lexer'ı bunu nasıl yapıyor?

<details>
<summary>Cevaplar</summary>

**1** – Durumlar: $q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_0 \xrightarrow{a} q_1 \xrightarrow{a} q_1 \xrightarrow{b} q_0$. İlk tekrar $r_0 = r_2 = q_0$: $x = \varepsilon$, $y = $ `ab`, $z = $ `aab`. `ab`'yi silmek (`aab`) ya da tekrarlamak (`ababaab`) $(a \mid ab)^*$'da kalıyor.

**2** – Tersi yanlış. Verilen dilin her uzun dizgisi pompalanabiliyor: `a` ile başlıyorsa $y$ = ilk `a` seç. Pompalamak `a` sayısını değiştiriyor ve $i \geq 1$ olduğu sürece dizgi birinci kümede kalıyor; $i = 0$'da `a`'lar bitebilir ama o zaman dizgi $b^jc^j$ biçiminde, yani ikinci kümede ($b^jc^k$). `a` ile başlamıyorsa $y$ = ilk harf: `b` ya da `c` sayısını değiştirmek ikinci kümeden çıkarmıyor. Ama dil düzenli değil: düzenli $ab^*c^*$ ile kesişimi $\{ab^jc^j\}$. Myhill–Nerode ise hem gerekli hem yeterli bir şart: bir dilin düzenli olduğunu kanıtlamak için o (ya da doğrudan bir DFA) kullanılmalı.

**3** – $w = a^{p^2}$, $y = a^m$, $1 \leq m \leq p$. $|xy^2z| = p^2 + m \leq p^2 + p < p^2 + 2p + 1 = (p+1)^2$, ve $> p^2$: iki ardışık kare arasında, kare değil. Asallar için: $w = a^q$, $q \geq p + 2$ bir asal; $i = q - m$ seç: $|xy^iz| = q - m + (q - m) m = (q - m)(1 + m)$, iki çarpanı da $> 1$, asal değil.

**4** – Düzenli! `ab` ve `ba` geçişleri dizgi boyunca **dönüşümlü** olarak geliyor (bir `a`-bloğundan `b`-bloğuna geçiş `ab`, geri dönüş `ba`). Sayıları eşit, ancak ve ancak dizgi aynı harfle başlayıp bitiyorsa (ya da boşsa). Bu dil `ε | a(a|b)*a | b(a|b)*b | a | b`: 5 durumlu bir DFA. Sayma gibi görünen her şey sınırsız bellek gerektirmiyor.

**5** – Düz C yorumları düzenli: `/\*([^*]|\*+[^*/])*\*+/` gibi bir düzenli ifade (yazması zor ama mümkün). İç içe yorumlar dengeli parantezlerin aynısı (`/*` açılış, `*/` kapanış): düzenli değil. Rust'ın lexer'ı yorum içindeyken bir **sayaç** tutuyor: saf bir sonlu otomat değil, bir sayaçlı otomat, ve gerçek lexer'ların çoğu, kâğıt üzerindeki modelin dışına bu tür küçük eklemelerle çıkıyor (Faz 15).

</details>

---

## Kaynaklar

- Yehoshua Bar-Hillel, Micha Perles, Eli Shamir, "On formal properties of simple phrase structure grammars", *Zeitschrift für Phonetik, Sprachwissenschaft und Kommunikationsforschung*, 14, 1961 (pompalama önsavlarının ilk hali).
- Michael Sipser, *Introduction to the Theory of Computation* (3. baskı), Bölüm 1.4 ("Nonregular Languages").
- Hopcroft, Motwani, Ullman, *Introduction to Automata Theory, Languages, and Computation* (3. baskı), Bölüm 4.1–4.2 (pompalama önsavı ve kapanış özellikleri).
- Dexter Kozen, *Automata and Computability*, Ders 11–12 (pompalama önsavının oyun yorumu) ve 15–16 (Myhill–Nerode).
- Philip Hazel, PCRE2 belgeleri, "pcre2pattern: Recursive patterns".

**Sıradaki ders:** Bağlamdan bağımsız gramerler. Türetme, parse ağacı, BNF ve EBNF, ve iç içe aritmetik ifadeleri tanımlayan bir gramer.
