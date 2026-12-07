---
title: "17.1 Sözdizim ve anlam"
description: "Bir programın biçimi ile anlamı arasındaki fark: somut sözdizim (karakterler ve gramer) ile soyut sözdizim (ağaç); parantezlerin ve önceliğin ağaçta kaybolması; aynı görünen ifadelerin C, Python ve JavaScript'te farklı sonuç vermesi; tanımsız ve belirtilmemiş davranış; anlam tanımlamanın üç yolu (işlemsel, gösterimsel, aksiyomatik) ve bu fazda kullanılacak Kucuk dili."
---

Faz 15 ve 16'da bir derleyici yazdık: MiniC kaynağını okudu, ağaç kurdu, IR üretti, optimize etti, assembly yazdı. "Derleyici doğru çalışıyor mu?" sorusuna her seferinde aynı yolla cevap verdik: aynı programı Clang ile derleyip çıktıları karşılaştırdık, 500 rastgele programda fark aradık. Bu güçlü bir sınama, ama bir ispat değil. Bir şeyin doğru olduğunu ispatlamak için önce "doğru"nun ne demek olduğunu yazmak gerekiyor: kaynak programın **anlamı** nedir, üretilen kodun anlamı nedir, ikisi ne zaman aynıdır?

Bu faz bu soruyu matematikle cevaplıyor. Faz 18–20'deki kod üreticilerinin her birinin arkasında aynı cümle duracak: *"Üretilen kodun anlamı, kaynağın anlamına eşittir."* Bu cümleyi kurabilmek için önce anlamı tanımlamayı öğreneceğiz.

---

## 1. Somut ve soyut sözdizim

Bir programın iki biçimi var:

- **Somut sözdizim** (concrete syntax): kaynak dosyadaki karakterler. Boşluklar, parantezler, noktalı virgüller, yorumlar. Faz 15'teki gramer bunu tanımlıyordu.
- **Soyut sözdizim** (abstract syntax): programın yapısı, ağaç olarak. Parantezler, öncelik kuralları ve boşluklar burada yok; yalnızca "hangi işlem, hangi işlenenlerle" var.

Anlam her zaman soyut sözdizim üzerinde tanımlanır. `1 + 2 * 3` ile `1 + (2 * 3)` farklı karakter dizileri ama aynı ağaç; ikisinin anlamı da aynı olmalı. Bu fazın dili Kucuk'ta (aşağıda tanıtılıyor) üç atama:

```c
int x;
x = 1 + 2 * 3;
x = (1 + 2) * 3;
x = ((1)) + ((2 * 3));
```

`-agac` seçeneği ayrıştırıcının kurduğu ağacı yazıyor:

```text
$ ./kucuk -agac ornek/oncelik.k
Sira
+-- Atama x
|   +-- Ikili +
|   |   +-- Sayi 1
|   |   +-- Ikili *
|   |   |   +-- Sayi 2
|   |   |   +-- Sayi 3
+-- Sira
|   +-- Atama x
|   |   +-- Ikili *
|   |   |   +-- Ikili +
|   |   |   |   +-- Sayi 1
|   |   |   |   +-- Sayi 2
|   |   |   +-- Sayi 3
|   +-- Atama x
|   |   +-- Ikili +
|   |   |   +-- Sayi 1
|   |   |   +-- Ikili *
|   |   |   |   +-- Sayi 2
|   |   |   |   +-- Sayi 3
```

Birinci ve üçüncü atamanın ağaçları aynı: fazladan parantezler hiçbir iz bırakmadı. İkincide parantez ağacın **şeklini** değiştirdi (`+` artık `*`'ın altında). Yani somut sözdizimdeki parantez yalnızca doğrusal bir metinde ağaç şeklini belirtmenin bir yolu. Ağacı tekrar metne çevirince (`-yaz`, Faz 16'daki IR yazıcısı gibi) yalnızca gereken parantezler geri geliyor:

```text
$ ./kucuk -yaz ornek/oncelik.k
int x;
x = 1 + 2 * 3;
x = (1 + 2) * 3;
x = 1 + 2 * 3;
```

Soyut sözdizimi matematikte bir **tümevarımsal tanımla** yazacağız. Kucuk'un ifadeleri:

$$
e ::= n \mid x \mid \texttt{true} \mid \texttt{false} \mid e_1 \oplus e_2 \mid -e \mid\ !e \qquad \oplus \in \{+, -, *, /, \%, <, \le, ==, \&\&, \ldots\}
$$

Bu bir gramer gibi görünüyor ama okunuşu farklı: "bir ifade ya bir sayıdır, ya bir değişkendir, ... ya da iki ifade ve bir işleçtir". Öncelik, birleşme yönü, parantez yok; bunlar ayrıştırıcının sorunu. C'deki karşılığı `kucuk.h`'deki etiketli birleşim (Ders 17.14'te bunun adı "toplam tipi" olacak):

```c
/* ---- ifade ve komut agaclari ---- */
enum {                         /* tek karakterli islecler kendi ASCII kodlarini kullanir: + - * / % < > ! */
    OP_KE = 256, OP_BE, OP_ESIT, OP_FARK, OP_VE, OP_VEYA, OP_ISE, OP_EKSI   /* <= >= == != && || ==> tekli - */
};
typedef enum { I_SAYI, I_MANTIK, I_DEG, I_IKILI, I_TEKLI } IfadeTur;
typedef struct Ifade {
    IfadeTur tur;
    int op;                    /* I_IKILI, I_TEKLI */
    long long n;               /* I_SAYI: deger, I_MANTIK: 0/1 */
    int d;                     /* I_DEG: degisken numarasi */
    struct Ifade *sol, *sag;
    int satir;
} Ifade;

typedef enum { K_ATLA, K_ATAMA, K_SIRA, K_EGER, K_IKEN, K_DOGRULA } KomutTur;
typedef struct Komut {
    KomutTur tur;
    int d;                     /* K_ATAMA: hedef degisken */
    Ifade *e;                  /* atanan deger, kosul, dogrulanan */
    struct Komut *k1, *k2;     /* K_SIRA: k1; k2   K_EGER: then/else   K_IKEN: govde */
    Ifade *degismez;           /* K_IKEN: dongu degismezi (yoksa NULL) */
    int satir;
} Komut;

typedef enum { T_YOK, T_INT, T_BOOL } Tip;
typedef struct {
    int n;                     /* degisken sayisi */
    const char *ad[64];
    Tip tip[64];               /* bildirilen tip (T_YOK: bildirilmemis) */
    Ifade *on, *son;           /* requires / ensures (yoksa NULL) */
    Komut *govde;
} Program;

extern Program P;
```

Tümevarımsal tanımın bir faydası var: ifadeler üzerine her fonksiyon (değerlendirme, tip denetimi, yazdırma, `wp`) her kurucu için bir kural yazarak tanımlanabiliyor, her özellik de kurucular üzerinde tümevarımla ispatlanabiliyor. Bu fazdaki bütün tanımlar ve ispatlar bu biçimde olacak.

## 2. Aynı ifade, farklı anlam

Sözdizimi aynı olan iki dil aynı ifadeye farklı anlam verebilir. Aynı satırları üç dilde çalıştıralım:

```c
/* anlam.c: ayni gorunen ifadeler, C'deki anlamlari (Ders 17.1). */
#include <limits.h>
#include <stdio.h>
int main(void) {
    printf("-7 / 2   = %d\n", -7 / 2);
    printf("-7 %% 2   = %d\n", -7 % 2);
    printf("7 / 2    = %d\n", 7 / 2);
    unsigned u = 0;
    printf("0u - 1   = %u\n", u - 1);
    printf("1 < 2 < 3 = %d,  3 > 2 > 1 = %d\n", 1 < 2 < 3, 3 > 2 > 1);
    printf("'a' + 1  = %d\n", 'a' + 1);
    printf("0.1 + 0.2 == 0.3 : %d\n", 0.1 + 0.2 == 0.3);
    return 0;
}
```

```text
$ clang -Wno-parentheses -o anlam anlam.c && ./anlam
-7 / 2   = -3
-7 % 2   = -1
7 / 2    = 3
0u - 1   = 4294967295
1 < 2 < 3 = 1,  3 > 2 > 1 = 0
'a' + 1  = 98
0.1 + 0.2 == 0.3 : 0
$ python3 anlam.py
-7 // 2   = -4
-7 % 2    = 1
7 / 2     = 3.5
2 ** 64   = 18446744073709551616
1 < 2 < 3 = True , 3 > 2 > 1 = True
'a' * 3   = aaa
0.1 + 0.2 == 0.3 : False
$ node anlam.js
-7 / 2    = -3.5
-7 % 2    = -1
1 < 2 < 3 = true , 3 > 2 > 1 = false
'1' + 1   = 11 , '1' - 1 = 0
2 ** 64   = 18446744073709552000
0.1 + 0.2 == 0.3 : false
```

| İfade | C | Python | JavaScript |
| --- | --- | --- | --- |
| `-7 / 2` | `-3` (sıfıra doğru keser) | `-3.5` (`/`), `-4` (`//`, aşağı yuvarlar) | `-3.5` (her sayı `double`) |
| `-7 % 2` | `-1` (bölünenin işareti) | `1` (bölenin işareti) | `-1` |
| `1 < 2 < 3` | `(1 < 2) < 3` → `1 < 3` → `1` | `1 < 2 and 2 < 3` → `True` | `true < 3` → `1 < 3` → `true` |
| `3 > 2 > 1` | `(3 > 2) > 1` → `1 > 1` → `0` | `True` | `false` |
| `2 ** 64` | (işleç yok) | tam sayı, 20 basamak | `double`'a yuvarlanmış |
| `0.1 + 0.2 == 0.3` | `0` | `False` | `false` |

Son satırda üç dil anlaşıyor, çünkü üçü de aynı IEEE 754 kuralını kullanıyor (Faz 3): anlam dil dışında, bir standartta tanımlı. `3 > 2 > 1`'de ise C ile JavaScript aynı yanlış sonucu veriyor, Python matematikteki anlamı. Clang bu yazımı bilerek reddediyor: Homebrew Clang 23.1.7, `-Wno-parentheses` vermeden `anlam.c`'yi derlemiyor:

```text
$ clang -o anlam anlam.c
anlam.c:10:55: error: chained comparison 'X < Y < Z' does not behave the same as a mathematical expression [-Wparentheses]
anlam.c:10:66: error: chained comparison 'X > Y > Z' does not behave the same as a mathematical expression [-Wparentheses]
2 errors generated.
```

Bölmede ise üç dil üç farklı şey yapıyor. Bunların hiçbiri "yanlış" değil; dil tasarımcıları farklı seçim yapmış. Ama bir C kodunu Python'a çeviren bir araç `/`'yi `//`'ye çevirirse negatif sayılarda yanlış sonuç üretir. Çevirinin doğru olması için iki dilin `/` için **ne dediği** bilinmeli. Ders 17.10'daki doğrulama koşulu üretecinde aynı sorunla karşılaşacağız: Kucuk'un `/`'si C gibi sıfıra doğru kesiyor, Z3'ün tam sayı bölmesi (`div`) ise Öklid bölmesi; ikisini eşlemek için ayrı bir tanım yazmak gerekecek.

## 3. Tanımsız ve belirtilmemiş

C standardı bazı yerlerde anlam vermiyor. İki tür boşluk var:

- **Belirtilmemiş** (unspecified): birkaç olası davranıştan biri olur, hangisi olduğu belgelenmek zorunda değil. `f() + g()`'de önce hangisinin çağrılacağı böyle.
- **Tanımsız** (undefined): standart hiçbir şey söylemiyor, program her şeyi yapabilir. Bir değişkeni sıralanmamış iki yerde hem okuyup hem değiştirmek (`a[i] = i++`) böyle; işaretli taşma da (Faz 3).

```c
/* sira.c: degerlendirme sirasi tanimsiz: f() mi g() mi once? (Ders 17.1) */
#include <stdio.h>
static int sayac = 0;
static int f(void) { sayac = sayac * 10 + 1; return 1; }
static int g(void) { sayac = sayac * 10 + 2; return 2; }
int main(void) {
    int t = f() + g();
    printf("f() + g() = %d, cagri sirasi %d\n", t, sayac);
    int i = 1;
    int a[3] = {0, 0, 0};
    a[i] = i++;                 /* tanimsiz davranis: i++ ile a[i] arasinda sira yok */
    printf("a = {%d, %d, %d}, i = %d\n", a[0], a[1], a[2], i);
    return 0;
}
```

```text
$ clang -Wall -o sira sira.c
sira.c:11:13: warning: unsequenced modification and access to 'i' [-Wunsequenced]
1 warning generated.
$ ./sira
f() + g() = 3, cagri sirasi 12
a = {0, 0, 1}, i = 2
```

Clang `f()`'yi önce çağırdı, `a[i] = i++`'de `i++`'yı önce hesaplayıp `a[1]`'e değil `a[2]`'ye yazdı. Başka bir derleyici başka sırayı seçebilir; hiçbiri hatalı olmaz. Faz 16'daki optimizasyonlar tam bu boşlukları kullanıyordu: taşma tanımsız olduğu için `i + 1 > i` her zaman doğru sayılabiliyordu.

Bir dilin anlamını matematikle yazınca bu boşluklar görünür hale geliyor: kurallarda ya bir seçim yapılıyor ya da kural yazılmıyor (o durumda program "takılıyor"; Ders 17.6). Bu fazda tanımlayacağımız dil Kucuk'ta belirtilmemiş hiçbir şey yok: işlenenler soldan sağa hesaplanıyor, `&&` ve `||` kısa devreli, sıfıra bölme ve taşma birer hata.

## 4. Anlamı tanımlamanın üç yolu

Programlama dilleri kuramında anlam üç farklı biçimde tanımlanıyor. Üçünü tek bir komut üzerinde görelim: `x = x + 1;`

**İşlemsel semantik** (operational): programın **nasıl çalıştığını** bir soyut makinenin adımlarıyla anlatır. Bir yapılandırma ⟨komut, durum⟩ çiftidir; kurallar bir yapılandırmadan ötekine geçişi tanımlar:

$$
\langle x = x + 1,\ \sigma \rangle \longrightarrow \langle \texttt{skip},\ \sigma[x \mapsto \sigma(x) + 1] \rangle
$$

Yorumlayıcı yazmanın matematiksel hali; Ders 17.6 ve 17.7.

```text
$ ./kucuk -adim -iz -g x=5 ornek/arttir.k
   0                                    {x=5}  x = x + 1;
   1 S-ATAMA-E > E-SOL > E-DEG          {x=5}  x = 5 + 1;
   2 S-ATAMA-E > E-OP                   {x=5}  x = 6;
   3 S-ATAMA                            {x=6}  skip;
bitti: 3 adim, son durum {x=6}
```

**Gösterimsel semantik** (denotational): programın **neyi gösterdiğini** bir matematiksel nesneyle verir. Bir komutun anlamı durumdan duruma bir fonksiyondur:

$$
[\![\, x = x + 1 \,]\!] = \lambda \sigma.\ \sigma[x \mapsto \sigma(x) + 1]
$$

Burada adım yok; yalnızca girdiyle çıktı arasındaki ilişki var. Bileşik bir programın anlamı parçalarının anlamlarından kurulur (bileşimsellik). Ders 17.8.

**Aksiyomatik semantik** (axiomatic): programın **ne sağladığını** mantık formülleriyle anlatır. Bir Hoare üçlüsü "önce *P* doğruysa komuttan sonra *Q* doğrudur" der:

$$
\{x = 5\}\ \ x = x + 1\ \ \{x = 6\}
$$

Bu yöntem çalıştırmadan ispatlamaya yarıyor; Ders 17.9 ve 17.10. Aynı programı kontrat olarak yazıp Ders 17.10'daki araçla Z3'e ispatlatabiliyoruz:

```c
int x;
requires x == 5;
x = x + 1;
ensures x == 6;
```

```text
$ ./kucuk -z3 ornek/arttir.k
VC1 on kosul ==> wp(govde, son kosul):
    x == 5 ==> x + 1 == 6
    z3: gecerli
1/1 VC gecerli: program sozlesmesine uyuyor
```

Üç yöntem birbirinin rakibi değil, farklı sorulara cevap veriyor. İşlemsel semantik yorumlayıcı ve derleyici yazmaya, gösterimsel semantik iki programın eşitliğini ve optimizasyonların doğruluğunu ispatlamaya, aksiyomatik semantik program doğrulamaya en uygun olanı. İyi tanımlanmış bir dilde üçü aynı anlamı verir; bu da ispatlanması gereken bir teorem (Ders 17.8'de iki semantiğin 81 durumda aynı sonucu verdiğini hesaplayacağız).

## 5. Bu fazın dilleri

Faz boyunca üç dil kullanılacak, her biri kendi aracıyla:

| Dil | Araç | Dersler | Ne için |
| --- | --- | --- | --- |
| Saf lambda calculus | `lc` | 17.2–17.5 | Hesaplamanın en küçük modeli: yalnızca fonksiyon tanımlama ve uygulama |
| Kucuk (MiniC'nin `while` alt kümesi) | `kucuk` | 17.6–17.10, 17.19, 17.20 | Durum, atama, döngü: işlemsel, gösterimsel, aksiyomatik semantik |
| Fun (küçük bir ML) | `fun` | 17.7, 17.11–17.15 | Fonksiyonlar, kapanışlar, tipler, tip çıkarımı |

Ders 17.13–17.18'de bunlara Lean 4 ve C++ eklenecek: Lean'de tipler önermelere dönüşüyor ve programlarla ispatlar yazılabiliyor.

Kucuk dilinin tamamı:

```text
program  ::= bildirim* [requires e;] komut* [ensures e;]
bildirim ::= int x, y, ...;  |  bool b, ...;
komut    ::= x = e;  |  skip;  |  assert e;
           | if (e) { komut* } [else { komut* }]
           | while (e) [invariant e;]* { komut* }
e        ::= n | true | false | x | e op e | -e | !e | (e)
op       ::= ==> (en düşük öncelik, sağa birleşir) | || | && | == != | < <= > >= | + - | * / %
```

`requires`, `ensures`, `invariant` ve `==>` (ise) yalnızca Ders 17.9'dan sonra kullanılacak; o zamana kadar Kucuk, MiniC'nin `int`, `bool`, `if` ve `while`'dan oluşan küçük bir parçası. Ayrıştırıcısı (`sozdizim.c`) Faz 15'teki öncelik tırmanmasıyla yazıldı; ağaç yapısı yukarıda. Aracın tam kaynağı Ders 17.20'nin ekinde.

---

## Alıştırmalar

**1** – `x = 2 * (3 + 4) - 1;` atamasının soyut sözdizim ağacını çiz. `-yaz` bu ağacı hangi metne çevirir? Kaç parantez kaybolur?

**2** – C'de `a / b * b + a % b == a` her `a` ve `b != 0` için doğru (C99'dan beri). Python'da `a // b * b + a % b == a` doğru mu? JavaScript'te `a / b * b + a % b` neye eşit?

**3** – `int x = INT_MAX; x = x + 1;` satırının anlamı C, Java ve Python'da nedir? Hangisinde "tanımsız" diye bir cevap var?

**4** – `sira.c`'deki `t = f() + g()` belirtilmemiş, `a[i] = i++` tanımsız. Bu iki satırın arasındaki farkı, "derleyici ne yapabilir?" sorusuyla açıkla.

<details>
<summary>Cevaplar</summary>

**1** – Kök `-`; solunda `*` (sol `2`, sağ `+`(3, 4)), sağında `1`. `-yaz` yine `2 * (3 + 4) - 1` yazar: `+`'nın etrafındaki parantez ağaç şeklini taşıdığı için gerekli, başka parantez yok; hiçbiri kaybolmaz. `((2) * (3 + 4)) - 1` yazsaydık üç çift kaybolurdu.

**2** – Python'da da doğru: `//` aşağı yuvarlıyor, `%` da buna uyacak şekilde bölenin işaretini alıyor; ikisi birlikte aynı özdeşliği sağlıyor (`-7 // 2 = -4`, `-7 % 2 = 1`, `-4·2 + 1 = -7`). JavaScript'te `/` kesirli bölme yaptığı için `a / b * b` zaten `a`'ya (yuvarlama hatasıyla) eşit, `a % b` fazladan ekleniyor: `-7 / 2 * 2 + (-7 % 2) = -7 + (-1) = -8`.

**3** – C: işaretli taşma tanımsız davranış; derleyici her şeyi varsayabilir. Java: dil tanımı ikiler tümleyeninde sarmayı zorunlu kılıyor, sonuç `-2147483648`. Python: tam sayılar sınırsız, sonuç `2147483648`. "Tanımsız" cevabı yalnızca C'de var.

**4** – Belirtilmemişte derleyici iki sıradan birini seçmek zorunda ve sonuç o iki sıranın birinin sonucu (burada `t` her iki sırada da 3, yalnızca yan etkinin sırası değişiyor). Tanımsızda derleyici hiçbir şey garanti etmiyor; satırın hiç çalışmayacağını varsayıp kodu silmesi bile standarda uygun. Birincisi "iki doğru cevaptan biri", ikincisi "cevap yok".

</details>

---

## Kaynaklar

- Glynn Winskel, *The Formal Semantics of Programming Languages*, MIT Press, 1993, Bölüm 1–2.
- Hanne Riis Nielson ve Flemming Nielson, *Semantics with Applications: An Appetizer*, Springer, 2007, Bölüm 1.
- Robert Harper, *Practical Foundations for Programming Languages*, 2. baskı, Cambridge, 2016, Bölüm 1 ("Abstract Syntax").
- ISO/IEC 9899:2018 (C17), §3.4 ("Behavior": tanımsız, belirtilmemiş, uygulamaya bağlı davranış).
- John Regehr, "A Guide to Undefined Behavior in C and C++", 2010 (blog yazıları dizisi).

**Sıradaki ders:** Lambda calculus 1. Yalnızca üç kurucusu olan bir dil: değişken, fonksiyon ve uygulama. Serbest ve bağlı değişkenler, α-dönüşümü, β-indirgeme, yerine koymanın tuzağı ve C'de bir yorumlayıcı.
