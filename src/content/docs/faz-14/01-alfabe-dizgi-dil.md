---
title: "14.1 Alfabe, dizgi, dil"
description: "Bir derleyicinin bütün ön yüzünün üzerine kurulduğu üç biçimsel tanım: alfabe (sonlu bir simge kümesi), dizgi (alfabeden sonlu bir dizi, boş dizgi ε dahil) ve dil (dizgilerden oluşan herhangi bir küme). Dizgi işlemleri (uzunluk, ardışıklık, üs, ters), dil işlemleri (birleşim, ardışıklık, üs, Kleene yıldızı ve artısı) ve onları sonlu kümeler üzerinde hesaplayan bir C programı: AB'de iki farklı çiftin aynı dizgiyi vermesi, A∅ = ∅ ile A{ε} = A'nın farkı, (A*)* = A*, {aa, aaa}*'ın 1 hariç her uzunluğu içermesi; Σ*'nin shortlex sırayla doğal sayılarla birebir eşlenmesi ve dillerin neden sayılamaz çoklukta olduğu."
---

Faz 13'te bir ayrıştırıcı yazdık (Ders 13.30): metni okuyor, `2 * (x + 3` gördüğünde `')' bekleniyordu` diyor, `2 * (x + 3)` gördüğünde bir ağaç kuruyordu. Hangi metinleri kabul ettiğine, kodun kendisi karar veriyordu. Peki "bu programın kabul ettiği metinler" tam olarak nedir? Başka bir ayrıştırıcı aynı metinleri kabul ediyor mu? Bazı metin kümelerini tanıyan **hiçbir** program yazılabilir mi, yazılamaz mı?

Bu soruları sormak için önce "metin" ve "metin kümesi" kavramlarını matematiksel olarak tanımlamak gerekiyor. Faz 14, derleyicinin ön yüzünün (Faz 15) arkasındaki kuramı kuruyor: lexer'ın neden bir **sonlu otomat**, parser'ın neden bir **yığınlı otomat** olduğu, ve bazı soruların (bu program durur mu? bu iki fonksiyon aynı şeyi mi hesaplıyor?) neden hiçbir program tarafından cevaplanamayacağı. Her kavramı yine C'de çalışan bir programa çevireceğiz. Bu ilk ders, bütün fazın kelime dağarcığını kuruyor.

---

## 1. Alfabe ve dizgi

**Alfabe** (alphabet), sonlu ve boş olmayan bir simge kümesi. Genellikle $\Sigma$ ile gösteriliyor:

- $\Sigma = \{0, 1\}$: ikili alfabe.
- $\Sigma = \{a, b, \ldots, z\}$: küçük harfler.
- $\Sigma$ = 256 bayt değeri: bir dosyanın, ya da bir C kaynak kodunun alfabesi.
- $\Sigma = \{\texttt{int}, \texttt{if}, \texttt{(}, \texttt{)}, \textit{ad}, \textit{sayi}, \ldots\}$: bir **parser'ın** alfabesi. Lexer'dan gelen **token türleri** (Faz 15). Bir "simge" bir karakter olmak zorunda değil: sonlu bir kümenin herhangi bir elemanı.

**Dizgi** (string, sözcük), alfabeden simgelerin **sonlu** bir dizisi: $w = w_1 w_2 \cdots w_n$, her $w_i \in \Sigma$. $\Sigma = \{a, b\}$ üzerinde `abba`, `b`, `aaaa` birer dizgi.

- **Uzunluk**: $|w|$, simge sayısı. $|abba| = 4$.
- **Boş dizgi**: $\varepsilon$, hiç simgesi olmayan dizgi, $|\varepsilon| = 0$. C'deki `""`: bir karakterlik dizi (yalnızca `'\0'`), ama uzunluğu 0. Boş dizgi **bir dizgi**, ve aşağıda göreceğimiz gibi, boş **dil** ile karıştırılmamalı.
- **Ardışıklık** (concatenation): $xy$, $x$'in ardından $y$. $|xy| = |x| + |y|$. Birleşmeli ($(xy)z = x(yz)$) ama değişmeli değil ($ab \neq ba$), ve birim elemanı $\varepsilon$: $\varepsilon w = w \varepsilon = w$. Ders 6.21'in diliyle: dizgiler, ardışıklık altında bir **monoid** (birim elemanlı yarıgrup; ters eleman yok, yani grup değil).
- **Üs**: $w^0 = \varepsilon$, $w^{k+1} = w^k w$. $(ab)^3 = ababab$.
- **Ters**: $w^R$, simgeler ters sırada. $(abb)^R = bba$. $w = w^R$ ise $w$ bir **palindrom**.
- **Önek, sonek, altdizgi**: $w = xyz$ ise $x$ bir önek, $z$ bir sonek, $y$ bir altdizgi (C'deki `strncmp`, `strstr`; Ders 4.16–4.17).

$\Sigma^n$, $\Sigma$ üzerindeki $n$ uzunluklu dizgilerin kümesi: $|\Sigma^n| = |\Sigma|^n$ (Ders 6.14'teki çarpma kuralı). $\Sigma^0 = \{\varepsilon\}$. Ve

$$
\Sigma^* = \Sigma^0 \cup \Sigma^1 \cup \Sigma^2 \cup \cdots
$$

$\Sigma$ üzerindeki **bütün** dizgilerin kümesi. Sonsuz bir küme, ama her elemanı sonlu bir dizgi.

---

## 2. Dil

> Bir **dil** (language), $\Sigma^*$'nin herhangi bir altkümesidir.

Bu kadar. Her dizgi kümesi bir dil:

- $\{\varepsilon, a, aa, aaa\}$: sonlu bir dil.
- $\{a^n b^n : n \geq 0\} = \{\varepsilon, ab, aabb, aaabbb, \ldots\}$: sonsuz bir dil (Ders 14.6'nın baş kahramanı).
- Dengeli parantez dizgileri: `()`, `(())()`, ... (Ders 14.6).
- Geçerli bütün C programları: 256 baytlık alfabe üzerinde bir dil. Bir C derleyicisi, bir dizginin bu dile ait olup olmadığına **karar veren** bir program.
- Ders 13.30'daki ayrıştırıcının hatasız kabul ettiği bütün satırlar.
- $\emptyset$: **boş dil**, hiçbir dizgisi yok.
- $\{\varepsilon\}$: tek elemanı boş dizgi olan dil. $\emptyset$'den **farklı**: $|\{\varepsilon\}| = 1$, $|\emptyset| = 0$.

Bir dil hakkında sorulan temel soru, **üyelik**: verilen bir $w$ için $w \in L$ mi? Bu fazın büyük bölümü, farklı dil sınıfları için bu soruyu cevaplayan farklı makineleri inceliyor. Bir lexer, bir dizginin "geçerli bir tamsayı sabiti" dilinde olup olmadığını sorar (Ders 14.2); bir parser, bir token dizisinin "geçerli bir ifade" dilinde olup olmadığını (Ders 14.7).

### Dil işlemleri

Diller küme oldukları için birleşim ($A \cup B$), kesişim ($A \cap B$), fark ve tümleyen ($\overline{A} = \Sigma^* \setminus A$) gibi bütün küme işlemleri tanımlı (Ders 6.5). Bunlara ek olarak dizgilerden gelen işlemler:

- **Ardışıklık**: $AB = \{ xy : x \in A, y \in B \}$.
- **Üs**: $A^0 = \{\varepsilon\}$, $A^{k+1} = A^k A$.
- **Kleene yıldızı**: $A^* = A^0 \cup A^1 \cup A^2 \cup \cdots$: $A$'nın dizgilerinden **sıfır ya da daha fazlasını** art arda koyarak elde edilebilen bütün dizgiler.
- **Kleene artısı**: $A^+ = A^1 \cup A^2 \cup \cdots = AA^*$: **bir ya da daha fazlası**.

$\Sigma^*$ gösterimi bu tanımın özel bir hali: alfabeyi tek harfli dizgilerin dili olarak düşünüp yıldızını almak. Yıldızın adı Stephen Kleene'den geliyor (1951), ve Ders 14.4'teki düzenli ifadelerin `*` operatörünün kaynağı.

---

## 3. C'de diller

Sonlu dilleri bir dizgi kümesi olarak tutup bu işlemleri hesaplayalım. Sonsuz bir dili (bir yıldızı) tutamayız, ama uzunluğu bir sınıra kadar olan **ilk parçasını** hesaplayabiliriz:

```c
/* dil.c: sonlu diller uzerinde islemler. Bir dil = siralanmis, tekrarsiz bir dizgi kumesi.
   Sonsuz diller (L*) icin bir uzunluk siniri koyup ilk parcasini hesapliyoruz. */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define AZAMI 4096
#define SINIR 6                                   /* L* icin en fazla bu uzunluga kadar */

typedef struct { int n; char *d[AZAMI]; } Dil;

static int kisalex(const void *a, const void *b) {  /* once uzunluk, sonra alfabetik ("shortlex") */
    const char *x = *(char *const *)a, *y = *(char *const *)b;
    size_t lx = strlen(x), ly = strlen(y);
    return lx != ly ? (lx < ly ? -1 : 1) : strcmp(x, y);
}
static void ekle(Dil *L, const char *s) {
    for (int i = 0; i < L->n; i++) if (!strcmp(L->d[i], s)) return;   /* kume: tekrar yok */
    if (L->n == AZAMI) { fprintf(stderr, "dil cok buyuk\n"); exit(1); }
    L->d[L->n++] = strdup(s);
}
static void duzenle(Dil *L) { qsort(L->d, L->n, sizeof *L->d, kisalex); }
static void yaz(const char *ad, const Dil *L) {
    printf("%s = {", ad);
    for (int i = 0; i < L->n && i < 14; i++) printf("%s%s", i ? ", " : "", L->d[i][0] ? L->d[i] : "ε");
    printf("%s}  |%d|\n", L->n > 14 ? ", ..." : "", L->n);
}
static void bosalt(Dil *L) { for (int i = 0; i < L->n; i++) free(L->d[i]); L->n = 0; }

static void birlesim(Dil *R, const Dil *A, const Dil *B) {
    for (int i = 0; i < A->n; i++) ekle(R, A->d[i]);
    for (int i = 0; i < B->n; i++) ekle(R, B->d[i]);
    duzenle(R);
}
static void ard_arda(Dil *R, const Dil *A, const Dil *B) {      /* AB = { xy : x in A, y in B } */
    char t[64];
    for (int i = 0; i < A->n; i++)
        for (int j = 0; j < B->n; j++) {
            if (strlen(A->d[i]) + strlen(B->d[j]) >= sizeof t) continue;
            snprintf(t, sizeof t, "%s%s", A->d[i], B->d[j]);
            ekle(R, t);
        }
    duzenle(R);
}
static void yildiz(Dil *R, const Dil *A) {                       /* A* = {ε} ∪ A ∪ AA ∪ ...  (uzunluk <= SINIR) */
    ekle(R, "");
    for (int eklendi = 1; eklendi; ) {                           /* sabit noktaya kadar: R = R ∪ RA */
        eklendi = 0;
        int n = R->n;
        for (int i = 0; i < n; i++)
            for (int j = 0; j < A->n; j++) {
                char t[64];
                if (strlen(R->d[i]) + strlen(A->d[j]) > SINIR) continue;
                snprintf(t, sizeof t, "%s%s", R->d[i], A->d[j]);
                int once = R->n; ekle(R, t); eklendi |= R->n != once;
            }
    }
    duzenle(R);
}
static int esit(const Dil *A, const Dil *B) {
    if (A->n != B->n) return 0;
    for (int i = 0; i < A->n; i++) if (strcmp(A->d[i], B->d[i])) return 0;
    return 1;
}

int main(void) {
    static Dil A, B, R, S, T, E, Bos;
    ekle(&A, "a"); ekle(&A, "ab"); duzenle(&A);
    ekle(&B, "b"); ekle(&B, "ba"); ekle(&B, ""); duzenle(&B);
    ekle(&E, "");                                                /* {ε}: bos dizgiyi iceren dil */
    yaz("A", &A); yaz("B", &B);
    birlesim(&R, &A, &B); yaz("A ∪ B", &R); bosalt(&R);
    ard_arda(&R, &A, &B); yaz("AB", &R); bosalt(&R);
    ard_arda(&R, &B, &A); yaz("BA", &R); bosalt(&R);
    ard_arda(&R, &A, &Bos); yaz("A∅", &R); bosalt(&R);
    ard_arda(&R, &A, &E); printf("A{ε} = A ? %s\n", esit(&R, &A) ? "evet" : "hayir"); bosalt(&R);

    Dil *ab = &S; ekle(ab, "a"); ekle(ab, "b"); duzenle(ab);       /* Σ = {a, b} */
    yildiz(&R, ab); printf("Σ* (uzunluk <= %d): %d dizgi = 1+2+4+...+64 = %d\n", SINIR, R.n, (1 << (SINIR + 1)) - 1);
    yaz("Σ*", &R); bosalt(&R);
    yildiz(&R, &A); yaz("A*", &R);
    yildiz(&T, &R); printf("(A*)* = A* ? %s\n", esit(&T, &R) ? "evet" : "hayir"); bosalt(&T); bosalt(&R);
    Dil *aa = &T; ekle(aa, "aa"); ekle(aa, "aaa");
    yildiz(&R, aa); yaz("{aa,aaa}*", &R);
    return 0;
}
```

```
$ clang -std=c11 -Wall -Wextra -O2 dil.c -o dil && ./dil
A = {a, ab}  |2|
B = {ε, b, ba}  |3|
A ∪ B = {ε, a, b, ab, ba}  |5|
AB = {a, ab, aba, abb, abba}  |5|
BA = {a, ab, ba, baa, bab, baab}  |6|
A∅ = {}  |0|
A{ε} = A ? evet
Σ* (uzunluk <= 6): 127 dizgi = 1+2+4+...+64 = 127
Σ* = {ε, a, b, aa, ab, ba, bb, aaa, aab, aba, abb, baa, bab, bba, ...}  |127|
A* = {ε, a, aa, ab, aaa, aab, aba, aaaa, aaab, aaba, abaa, abab, aaaaa, aaaab, ...}  |33|
(A*)* = A* ? evet
{aa,aaa}* = {ε, aa, aaa, aaaa, aaaaa, aaaaaa}  |6|
```

Satır satır gözlemler:

- **$|AB| \neq |A| \cdot |B|$.** $A$'da 2, $B$'de 3 dizgi var, ama $AB$'de 6 değil 5 dizgi. `a` + `b` ve `ab` + ε ikisi de `ab`'yi üretiyor, ve dil bir küme olduğu için bir kez sayılıyor. Ardışıklık bir dizgiyi **belirsiz** biçimde parçalara ayırabiliyor: `ab`'nin nerede bölündüğü belli değil. Bu fikre Ders 14.8'de "bir cümlenin iki farklı ayrıştırması" olarak döneceğiz.
- **Değişmeli değil.** $AB \neq BA$: `abba` $AB$'de var ama $BA$'da yok.
- **$A\emptyset = \emptyset$, ama $A\{\varepsilon\} = A$.** Boş dil ardışıklığın **sıfırı** (çarpmadaki 0 gibi: hiçbir $y \in \emptyset$ yok, dolayısıyla hiçbir $xy$ yok), $\{\varepsilon\}$ ise **birimi** (çarpmadaki 1 gibi). İki farklı "boşluk" kavramı. Diller, birleşim (toplama gibi, birimi $\emptyset$) ve ardışıklık (çarpma gibi, birimi $\{\varepsilon\}$) altında bir **yarıhalka** (semiring) oluşturuyor: Ders 6.23'teki halkadan tek farkı, birleşimin tersinin olmaması.
- **$|\Sigma^{\leq 6}| = 127$.** $\sum_{n=0}^{6} 2^n = 2^7 - 1$: yıldızın her uzunluktaki dizgilerin hepsini verdiğinin sayısal kontrolü.
- **$(A^*)^* = A^*$.** Yıldızı iki kez almak bir şey eklemiyor (yıldız bir **kapanış** işlemi, idempotent). Programın `yildiz`'i bir sabit nokta yinelemesi (Ders 9.21): hiçbir yeni dizgi eklenmeyene kadar $R \leftarrow R \cup RA$. Yıldızın **en küçük** sabit nokta tanımı bu: $A^*$, $\varepsilon$'u içeren ve $A$ ile sağdan ardışıklık altında kapalı olan en küçük dil.
- **$\{aa, aaa\}^*$**: 2'ler ve 3'lerle yazılabilen her uzunluk: 0, 2, 3, 4, 5, 6, ... yani **1 hariç** her uzunluk. Tek harfli alfabe üzerindeki diller, aslında doğal sayı kümeleri. $\{2, 3\}$'ün ürettiği sayısal yarıgrup (Ders 6.21) ve "Frobenius sayısı" 1 (Alıştırma 3).

`A*`'ın ilk elemanlarına bakmak bir özelliği daha gösteriyor: hiçbir dizgide `bb` yok, ve her `b`'nin önünde bir `a` var. Ders 14.2'de bu dili tanıyan küçük bir makine (bir DFA) yazacağız, ve Ders 14.4'te onu tek satırlık bir düzenli ifadeyle anlatacağız: `(a|ab)*`.

---

## 4. Kaç dil var?

$\Sigma^*$ sonsuz, ama **sayılabilir** sonsuz: dizgileri doğal sayılarla birebir eşleyebiliriz (Ders 6.9'daki birebir ve örten fonksiyonlar). Sıralama, programın da kullandığı **shortlex**: önce uzunluğa göre, sonra alfabetik. Bu sıradaki $n$. dizgi, $n$'nin "bijektif" $|\Sigma|$ tabanlı yazılışı: rakamları $0..k-1$ yerine $1..k$ olan bir sayı sistemi (sıfır rakamı yok, ve bu yüzden `a` ile `aa` farklı sayılar).

```c
/* sirala.c: Σ*'nin elemanlarini dogal sayilarla birebir eslemek (shortlex sira = iki tabanli "bijektif" sayi) */
#include <stdio.h>
#include <string.h>

static const char SIGMA[] = "ab";
enum { K = 2 };

static void sayidan(unsigned long n, char *s) {      /* n. dizgi: 0 -> ε, 1 -> a, 2 -> b, 3 -> aa ... */
    char t[64]; int u = 0;
    while (n > 0) { n--; t[u++] = SIGMA[n % K]; n /= K; }   /* rakamlar 1..K, 0 yok */
    for (int i = 0; i < u; i++) s[i] = t[u - 1 - i];
    s[u] = '\0';
}
static unsigned long dizgiden(const char *s) {
    unsigned long n = 0;
    for (; *s; s++) n = n * K + (unsigned long)(strchr(SIGMA, *s) - SIGMA) + 1;
    return n;
}

int main(void) {
    char s[64];
    for (unsigned long n = 0; n < 16; n++) { sayidan(n, s); printf("%2lu -> %-5s -> %lu\n", n, *s ? s : "ε", dizgiden(s)); }
    sayidan(1000000, s);
    printf("1000000 -> %s -> %lu\n", s, dizgiden(s));
    printf("\"derleyici\" Σ = {a..z} olsaydi kacinci dizgi olurdu: ");
    unsigned long n = 0; for (const char *p = "derleyici"; *p; p++) n = n * 26 + (unsigned long)(*p - 'a') + 1;
    printf("%lu\n", n);
}
```

```
$ clang -std=c11 -Wall -O2 sirala.c -o sirala && ./sirala
 0 -> ε    -> 0
 1 -> a     -> 1
 2 -> b     -> 2
 3 -> aa    -> 3
 4 -> ab    -> 4
 5 -> ba    -> 5
 6 -> bb    -> 6
 7 -> aaa   -> 7
 8 -> aab   -> 8
 9 -> aba   -> 9
10 -> abb   -> 10
11 -> baa   -> 11
12 -> bab   -> 12
13 -> bba   -> 13
14 -> bbb   -> 14
15 -> aaaa  -> 15
1000000 -> bbbabaaaabaabaaaaab -> 1000000
"derleyici" Σ = {a..z} olsaydi kacinci dizgi olurdu: 881173100115
```

Her doğal sayı tam olarak bir dizgiye, her dizgi tam olarak bir sayıya karşılık geliyor: iki fonksiyon birbirinin tersi. (`ε` satırındaki hizalama kayması, `ε`'nin UTF-8'de iki bayt olmasından: `printf`'in `%-5s`'i baytları sayıyor, karakterleri değil. Ders 4.12'deki "C string'i bir bayt dizisidir" kuralının küçük bir hatırlatması.)

Peki **diller** kaç tane? Bir dil, $\Sigma^*$'nin bir altkümesi, yani her dizgi için "içinde mi, değil mi" diyen sonsuz bir bit dizisi: 0. dizgi içinde mi, 1. dizgi içinde mi, ... Bu sonsuz bit dizilerinin kümesi **sayılamaz** (Cantor'un köşegen yöntemi, Ders 6.5): onları da doğal sayılarla eşlemeye çalışan her liste, listede olmayan bir dil bırakıyor (Alıştırma 5).

Sonucu fazın sonuna (Ders 14.11) taşıyacak kadar önemli:

- **Programlar sayılabilir.** Her program (C kaynak kodu, bir Turing makinesinin tanımı) sonlu bir dizgi, yani $\Sigma^*$'nin bir elemanı. Yukarıdaki gibi numaralandırılabilir.
- **Diller sayılamaz.**

Dolayısıyla **çoğu dil için, onu tanıyan hiçbir program yoktur**. Bu bir varlık kanıtı: hangi dil olduğunu söylemiyor, yalnızca programların dillerin hepsine yetmeyeceğini. Ders 14.11'de böyle bir dile somut bir örnek bulacağız (bir programın durup durmadığı), ve derleyicilerin neden bazı soruları **asla** tam olarak cevaplayamayacağını göreceğiz.

---

## Alıştırmalar

**1** – $A = \{\varepsilon, a\}$ için $A^*$ nedir? $\emptyset^*$ nedir? (İpucu: tanıma dikkatle bak, $A^0$ her zaman neydi?) `dil.c` ile doğrula.

**2** – $L^+ = L^*$ ne zaman doğru? $\varepsilon \in L$ şartının gerekli ve yeterli olduğunu göster.

**3** – $\{aa, aaa\}^*$ 1 hariç her uzunluğu içeriyordu. $\{a^5, a^7\}^*$ hangi uzunlukları **içermiyor**? `SINIR`'ı 30 yapıp dene. En büyük eksik uzunluk ile $5 \cdot 7 - 5 - 7$ arasında bir ilişki görüyor musun? (Frobenius'un madeni para problemi; Ders 6.19'daki genişletilmiş Öklid ile bağlantısı.)

**4** – `dil.c`'ye `ters(L)` ($\{w^R : w \in L\}$) ve palindromları süzen bir fonksiyon ekle. $\{a, b\}$ üzerinde uzunluğu en fazla 6 olan kaç palindrom var? Formülü bul.

**5** – Cantor'un köşegen yöntemini dillere uygula: $L_0, L_1, L_2, \ldots$ herhangi bir dil listesi olsun ve $w_i$ shortlex sıradaki $i$. dizgi. $D = \{ w_i : w_i \notin L_i \}$ dilinin listede olmadığını göster. Bu kanıtın Ders 14.11'deki durma problemiyle bağlantısını tahmin et.

<details>
<summary>Cevaplar</summary>

**1** – $\{\varepsilon, a\}^* = \{a\}^* = \{\varepsilon, a, aa, \ldots\}$: ε eklemek bir şey değiştirmiyor. $\emptyset^* = \{\varepsilon\}$: $A^0 = \{\varepsilon\}$ her $A$ için tanım gereği, ve $A^1, A^2, \ldots$ boş. Boş dilin yıldızı boş değil.

**2** – $L^+ = L^* \setminus \{\varepsilon\}$ değil, $L^+ = LL^*$. $\varepsilon \in L$ ise $\varepsilon = \varepsilon \cdot \varepsilon \in LL^* = L^+$, dolayısıyla $L^+ \supseteq L^*$ (diğer yön her zaman doğru). $\varepsilon \notin L$ ise $L^+$'nın her dizgisi en az bir boş olmayan parça içerir ve uzunluğu $\geq 1$'dir: $\varepsilon \notin L^+$ ama $\varepsilon \in L^*$.

**3** – Eksik uzunluklar: 1, 2, 3, 4, 6, 8, 9, 11, 13, 16, 18, 23. En büyüğü $23 = 5 \cdot 7 - 5 - 7$. Genel olarak aralarında asal $p, q$ için $pq - p - q$'dan büyük her sayı $p$ ve $q$'nun negatif olmayan bir doğrusal birleşimi (Sylvester, 1884). Kanıt Ders 6.19'daki $ap + bq = 1$ özdeşliğine dayanıyor.

**4** – $n$ uzunluklu palindromlar ilk $\lceil n/2 \rceil$ simgeleriyle belirleniyor: $2^{\lceil n/2 \rceil}$ tane. 0'dan 6'ya: $1 + 2 + 2 + 4 + 4 + 8 + 8 = 29$.

**5** – $D$ listedeki her $L_i$'den en az bir dizgide ayrılıyor: $w_i$. $w_i \in L_i$ ise $w_i \notin D$; $w_i \notin L_i$ ise $w_i \in D$. Dolayısıyla $D \neq L_i$, her $i$ için. Ders 14.11'de $L_i$ yerine "$i$. programın tanıdığı dil", $w_i$ yerine "$i$. programın kendi kaynak kodu" koyup aynı köşegen hilesiyle durma probleminin kararsızlığını kanıtlayacağız.

</details>

---

## Kaynaklar

- Michael Sipser, *Introduction to the Theory of Computation* (3. baskı), Bölüm 0 ("Introduction": kümeler, dizgiler, diller) ve 1.1.
- John E. Hopcroft, Rajeev Motwani, Jeffrey D. Ullman, *Introduction to Automata Theory, Languages, and Computation* (3. baskı), Bölüm 1.5 ("The Central Concepts of Automata Theory").
- Stephen C. Kleene, "Representation of Events in Nerve Nets and Finite Automata", RAND Research Memorandum RM-704, 1951 (yıldız işleminin ve düzenli olayların ilk tanımı).
- Dexter C. Kozen, *Automata and Computability*, 1997, Ders 1–2.
- Jeffrey Shallit, *A Second Course in Formal Languages and Automata Theory*, 2008, Bölüm 2 (dizgiler üzerine kombinatorik, Frobenius problemi).

**Sıradaki ders:** Deterministik sonlu otomat. Durum diyagramı, geçiş tablosu, ve C'nin tamsayı sabitlerini (`0x1F`, `0755`, `42u`) tanıyan tablo tabanlı bir DFA.
