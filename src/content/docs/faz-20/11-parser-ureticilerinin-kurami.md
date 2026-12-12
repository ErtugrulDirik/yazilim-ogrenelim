---
title: "20.11 Parser üreticilerinin kuramı"
description: "Girdisi gramer, çıktısı ayrıştırıcı olan bir üretecin tasarımı: 291 satırlık bir LALR(1) üreteci (FIRST, kanonik LR(1) öğe kümeleri, çekirdeği aynı durumları birleştirme, çakışma bildirimi) ve ürettiği tablo + genel sürücü biçimindeki C ayrıştırıcısı; ifade gramerinde kanonik LR(1)'in 32, LALR(1)'in 17 durumu (bison'un 18'i, kabul için bir durum fazla); sarkan else'in kaydırmayla çözülmesi; LR(1) olup LALR(1) olmayan bir gramerde birleştirmenin doğurduğu iki indirge/indirge çakışması; üretilen ayrıştırıcının bir milyon sözcüğü 0,1 saniyede ayrıştırması; gramer dosyası biçiminin kendi biçimiyle tanımlanıp kendi ayrıştırıcısıyla okunması."
---

Ders 18.15'te bir LL(1) ayrıştırıcı üreteci yazdık ve LR tablo üretimini ana hatlarıyla anlattık. Bu derste LR üretecinin kendisini yazıyoruz; ama asıl ilgimiz algoritmanın ayrıntısından çok onun **yeri**: bir ayrıştırıcı üreteci, bu fazın seviye tablosunda nerede duruyor ve neden bu kadar başarılı bir "üretici üreticisi" örneği?

---

## 1. Seviye

`yacc` adını "Yet Another **Compiler-Compiler**"dan alıyor. Johnson'ın 1975'teki iddiası, bir derleyicinin en zahmetli parçalarından birini bir tanımdan üretmekti: gramer bir tanım, ayrıştırıcı onun ürünü. Ders 20.1'in diliyle:

$$
⟦\texttt{lr}⟧(\text{gramer}) = \texttt{ayristirici} \qquad ⟦\texttt{ayristirici}⟧(\text{metin}) = \text{ağaç}
$$

`lr` seviye 1 (bir program üretiyor); bir derleyicinin parçası olan bir ayrıştırıcıyı ürettiği için derleyiciye göre seviye 2. Ders 20.6'nın gözlüğüyle bakınca daha ilginç bir şey görünüyor: bir LR ayrıştırıcısı **iki parçadan** oluşuyor, gramerden bağımsız bir **sürücü** (bir yığın ve bir döngü) ve gramere özgü **tablolar**. Sürücü bir yorumlayıcı, tablolar onun programı. `lr`'nin ürettiği şey aslında yalnızca bir program (tablolar); onu çalıştıran yorumlayıcı her ayrıştırıcıda aynı.

## 2. Algoritma

Ders 18.15'in beş adımı, bu kez kodla:

**1. FIRST ve boşalabilirlik.** Hangi uç semboller bir ara sembolün başında görünebilir; hangi ara semboller boş dizgiyi üretebilir. Ders 18.15'teki sabit nokta hesabının aynısı.

**2. LR(1) öğeleri.** Bir öğe, noktalı bir kural ve bir **bakış sembolü**: `[E → E . + T, $]` "bir `E` okundu, sırada `+ T` bekleniyor ve bu kural bitince gelecek sözcük `$` olacak". Bir durumun **kapanışı**, noktanın önündeki her ara sembol için o sembolün kurallarını öğe olarak ekliyor; yeni öğenin bakış sembolü, noktadan sonraki dizinin FIRST kümesinden:

```c
static void kapanis(Durum *d) {
    for (int i = 0; i < d->n; i++) {
        Oge x = d->o[i];
        if (x.nokta >= K[x.k].n) continue;
        int B = K[x.k].sag[x.nokta];
        if (S[B].uc) continue;
        /* FIRST(beta ileri) */
        unsigned char f[MS] = {0}; int hepsi = 1;
        for (int j = x.nokta + 1; j < K[x.k].n && hepsi; j++) {
            int Y = K[x.k].sag[j];
            for (int a = 0; a < nUc; a++) if (ilk[Y][a]) f[a] = 1;
            if (!bosalir[Y]) hepsi = 0;
        }
        if (hepsi) f[x.ileri] = 1;
        for (int k = 0; k < nK; k++) if (K[k].sol == B)
            for (int a = 0; a < nUc; a++) if (f[a]) {
                Oge y = {(short)k, 0, (short)a};
                if (!oge_var(d, y)) { ... d->o[d->n++] = y; }
            }
    }
}
```

**3. Kanonik topluluk.** Başlangıç durumundan her sembol üzerinden **git** (noktayı bir ilerlet, kapanışını al) ile yeni durumlar; aynı öğe kümesi ikinci kez çıkarsa eski durum kullanılıyor. Ders 18.12'deki NFA'dan DFA'ya alt küme yapısının gramerlerdeki karşılığı.

**4. LALR(1).** Kanonik LR(1) çok durum üretiyor: aynı **çekirdeğe** (noktalı kurallar) sahip ama bakış sembolleri farklı durumlar. LALR(1), bunları birleştirip bakış kümelerini birleşime çeviriyor:

```c
static void lalr_kur(void) {
    L = calloc(MD, sizeof *L); nL = 0;
    for (int i = 0; i < nD; i++) {
        int j = 0;
        for (; j < nL; j++) if (cekirdek_esit(&D[i], &L[j])) break;
        if (j == nL) { L[nL] = D[i]; nL++; }
        else for (int k = 0; k < D[i].n; k++) if (!oge_var(&L[j], D[i].o[k])) L[j].o[L[j].n++] = D[i].o[k];
        lalr_no[i] = j;
    }
    ...
}
```

Bu, LALR(1)'in en kolay anlaşılan ama en savurgan yapımı (önce bütün LR(1) durumlarını kurmak). Bison ve yacc, DeRemer ve Pennello'nun (1982) LR(0) otomatı üzerinde bakış kümelerini doğrudan hesaplayan ilişki tabanlı algoritmasını kullanıyor; sonuç aynı, maliyeti çok daha küçük.

**5. Tablolar ve çakışmalar.** Her durumda: bir uç sembol üzerinden gidiş varsa **kaydır**, nokta sonda ve bakış sembolü bu ise **indirge**. Bir hücreye iki eylem düşerse çakışma: kaydır/indirge çakışmasında kaydırma, indirge/indirge çakışmasında gramerde önce yazılan kural seçiliyor (yacc ve bison'un varsayılanları).

## 3. Sonuçlar

```text
$ cat ifade.y
# ifade.y: sol ozyinelemeli ifade grameri (Ders 18.15'teki sol.y)
E : E '+' T | E '-' T | T ;
T : T '*' F | T '/' F | F ;
F : '(' E ')' | SAYI | AD ;
$ ./lr ifade.y
9 uc, 4 ara sembol, 10 kural
kanonik LR(1): 32 durum, LALR(1): 17 durum
cakisma: 0 kaydir/indirge, 0 indirge/indirge
$ bison -v sol.y && grep -c "^state " sol.output
18
```

Kanonik LR(1), ifade grameri için LALR(1)'in neredeyse iki katı durum üretiyor: aynı çekirdek, iç içe parantezlerin içinde ve dışında farklı bakış kümeleriyle iki kez çıkıyor. Bison'un 18 durumu bizim 17'mizden bir fazla, çünkü bison girdinin sonunu (`$end`) **kaydırıp** ayrı bir durumda kabul ediyor; biz kabulü, sanal kuralın `$` bakışıyla indirgenmesi olarak yapıyoruz. Sarkan `else`:

```text
$ ./lr eger.y
  durum 10, '"else"': kaydir/indirge cakismasi (kural 1), kaydirma secildi
7 uc, 3 ara sembol, 6 kural
kanonik LR(1): 26 durum, LALR(1): 13 durum
cakisma: 1 kaydir/indirge, 0 indirge/indirge
```

Bison da tek bir kaydır/indirge çakışması buluyor (ve 14 durum, yine bir fazla). Birleştirmenin bir bedeli var. Dragon Book'un klasik örneği (Örnek 4.58), LR(1) ama LALR(1) olmayan bir gramer:

```text
$ cat lalr_degil.y
S : 'a' A 'd' | 'b' B 'd' | 'a' B 'e' | 'b' A 'e' ;
A : 'c' ;
B : 'c' ;
$ ./lr lalr_degil.y
  durum 4, ''d'': indirge/indirge cakismasi (kural 5 ve 6)
  durum 4, ''e'': indirge/indirge cakismasi (kural 5 ve 6)
kanonik LR(1): 14 durum, LALR(1): 13 durum
cakisma: 0 kaydir/indirge, 2 indirge/indirge
$ ./lr lalr_degil.y -durumlar
durum 4:
    [A -> 'c' .,  'd' 'e']
    [B -> 'c' .,  'd' 'e']
```

Kanonik LR(1)'de `a c`'den sonra ulaşılan durum `[A → c., d]` ve `[B → c., e]` içeriyor, `b c`'den sonraki `[A → c., e]` ve `[B → c., d]`; ikisi de çakışmasız. Çekirdekleri aynı olduğu için LALR(1) onları birleştiriyor ve bakış kümeleri karışıyor: artık `d` geldiğinde `A` mı `B` mi indirgeneceği belli değil. Bu tür "gizemli" çakışmalar (programcıya göre gramer gayet açık) LALR'nin bilinen kusuru; bison 2010'dan beri onları yalnızca gerektiği yerde durumları ayırarak çözen **IELR(1)** algoritmasını sunuyor (Denny ve Malloy).

## 4. Üretilen ayrıştırıcı

`lr -c`, iki tabloyu ve gramerden bağımsız sürücüyü yazıyor:

```c
/* lr tarafindan ifade.y dosyasindan uretildi: LALR(1), 17 durum, 10 kural */
...
static const short eylem[17][9] = {
    {0,0,0,0,0,2,0,3,4},
    {0,0,0,0,0,2,0,3,4},
    {-9,-9,-9,-9,-9,0,-9,0,0},
    {-10,-10,-10,-10,-10,0,-10,0,0},
    {30000,9,10,0,0,0,0,0,0},
    ...
```

Pozitif sayılar kaydırma (hedef durum + 1), negatifler indirgeme (kural numarası), 30000 kabul, 0 hata. Sürücü Ders 15.11'deki LR döngüsü; her indirgemede bir ağaç düğümü kuruyor. Sözcük çözümleyici de genel: gramerdeki tırnaklı sözcükler (en uzun eşleşme), `SAYI`, `AD` ve `METIN` sınıfları.

```text
$ ./ifade_p "1 + 2 * (x - 3) / y"
(E (E (T (F 1))) + (T (T (T (F 2)) * (F ( (E (E (T (F x))) - (T (F 3))) ))) / (F y)))
$ ./ifade_p "1 + * 2"
sozdizimi hatasi: '*' beklenmiyordu (durum 8)
$ ./eger_p "if a then if b then x = 1 else y = 2"
(D if (E a) then (D if (E b) then (D x = (E 1)) else (D y = (E 2))))
$ ./ifade_p @buyuk.txt olc
1000001 kaydirma, 1250519 indirgeme, 0.105 s
```

Öncelik gramerin yapısından geliyor (`*` `+`'dan önce, sol birleşme sol özyinelemeden); `else` içteki `if`'e bağlandı (kaydırma seçimi). Bir milyon sözcüklük rastgele bir ifade 0,1 saniyede ayrıştırıldı: sözcük başına yaklaşık 100 ns, bunun büyük kısmı her düğüm için `calloc` ve tırnaklı sözcüklerin doğrusal taranması. Sürücünün kendisi sözcük başına birkaç tablo okuması.

## 5. Kendi gramerini okumak

`lr`'nin girdi biçimi de bir dil, ve bir gramerle tanımlanabilir. `lr`'nin girdi biçiminde:

```text
# gramer.y: lr'nin girdi biciminin kendisi, lr'nin girdi biciminde
Gramer     : Gramer Kural | Kural ;
Kural      : AD ':' Secenekler ';' ;
Secenekler : Secenekler '|' Dizi | Dizi ;
Dizi       : Dizi Oge | ;
Oge        : AD | METIN ;
```

```text
$ ./lr gramer.y
6 uc, 6 ara sembol, 10 kural
kanonik LR(1): 14 durum, LALR(1): 14 durum
cakisma: 0 kaydir/indirge, 0 indirge/indirge
$ ./lr gramer.y -c > gramer_p.c && cc -O2 -DURETILEN='"gramer_p.c"' -o gramer_p surucu.c
$ ./gramer_p @gramer.y
(Gramer (Gramer (Gramer (Gramer (Gramer (Kural Gramer : (Secenekler (Secenekler (Dizi (Dizi (Dizi) (Oge Gramer)) (Oge Kural))) | ...
```

`gramer_p`, `gramer.y`'den üretilen ve `gramer.y`'yi ayrıştıran bir program. `lr`'nin elle yazılmış `gramer_oku` fonksiyonu (yaklaşık 40 satır) bu ayrıştırıcıyla değiştirilebilir; o zaman `lr`'nin bir parçası, `lr`'nin kendisi tarafından üretilmiş olur. Bison tam olarak böyle: kendi gramer dosyası ayrıştırıcısı (`parse-gram.y`) bison ile üretiliyor ve bison'un kaynak dağıtımı, bu dosyanın önceden üretilmiş halini içeriyor (yoksa bison'u derlemek için bison gerekirdi). Ders 20.18'in konusu bu döngü: önyükleme.

Bu gramerin LR(1) ve LALR(1) durum sayılarının aynı olması da bir ipucu: girdi dili basit (iç içe yapı yok), bakış kümeleri hiç ayrışmıyor. Ders 20.16'daki dil tezgâhı, LR yerine elle okunması daha kolay bir özyinelemeli inişli ayrıştırıcı üretecek; nedeni, oradaki önyüklemenin ürettiği kodun okunabilir olmasının önemli olması.

## 6. Yerini bulmak

| Yöntem | Yıl | Tablo | Kullanıldığı yer |
| --- | --- | --- | --- |
| LR(*k*) | Knuth, 1965 | kuram; kanonik LR(1) çok büyük | — |
| SLR, LALR(1) | DeRemer, 1969–1971 | LR(0) boyutunda | yacc (1975), bison, PostgreSQL'in SQL ayrıştırıcısı |
| IELR(1) | Denny ve Malloy, 2010 | LALR'ye yakın, LR(1) gücünde | bison `%define lr.type ielr` |
| GLR | Tomita, 1986 | çakışmada çatallanan yığın | bison `%glr-parser`, Elkhound, tree-sitter'ın bazı dilleri |
| LL(*), ALL(*) | Parr, 2011–2014 | uyarlamalı bakış, çalışma anında | ANTLR 4 |
| PEG, packrat | Ford, 2004 | yok: sıralı seçim + geri izleme | birçok betik dili aracı |

Hepsi aynı kalıbı izliyor: bir gramer tanımı, bir **analiz** (FIRST, öğe kümeleri, bakışlar) ve bir **ürün** (tablo ya da kod). Fark, analizin ne kadarının üretim anında, ne kadarının ayrıştırma anında yapıldığı: LALR her şeyi üretim anında yapıyor, ALL(*) bakış kararlarını ayrıştırma anında, gerektikçe ve önbelleğe alarak veriyor. Ders 20.5'teki çevrimdışı/çevrimiçi ayrımının bir başka yüzü.

---

## Alıştırmalar

**1** – `ifade.y`'yi sol özyineleme yerine sağ özyinelemeyle yaz (`E : T '+' E | T ;`). Durum sayısı değişir mi? Ağaç nasıl değişir ve `1 - 2 - 3`'ün anlamı ne olur?

**2** – Kanonik LR(1) ile LALR(1) arasındaki fark ifade gramerinde 32'ye 17. Parantez iç içeliği gibi yapıların artmasıyla bu oran nasıl büyür? Gerçek bir dil grameri (C ya da Java) için kanonik LR(1) neden pratik değildir?

**3** – `lalr_degil.y`'yi LALR(1) yapacak en küçük değişikliği bul: dili değiştirmeden grameri değiştir.

**4** – Üretilen ayrıştırıcının hata mesajı yalnızca durum numarasını söylüyor. Tablolardan, o durumda **beklenen** sözcükleri listelemek için ne yapmalısın? Bu, hangi seviyede (`lr` mi, sürücü mü) yapılmalı?

<details>
<summary>Cevaplar</summary>

**1** – Durum sayısı değişmiyor (denedik: yine kanonik LR(1)'de 32, LALR(1)'de 17), ama ağaç sağa yaslanıyor: `./sag_p "1 - 2 - 3"` → `(E (T (F 1)) - (E (T (F 2)) - (E (T (F 3)))))`, yani `1 - (2 - 3)` = 2; doğrusu `(1 - 2) - 3` = −4. Sağ özyineleme LR'de çakışma yaratmıyor (LL'de sol özyineleme yaratıyordu), ama birleşmeyi değiştiriyor ve yığını uzun girdilerde derinleştiriyor: her `+` için bir yığın gözü, ifade bitene kadar hiçbir indirgeme yok.

**2** – Kanonik LR(1), her bağlamın (bakış kümesinin) ayrı bir kopyasını tutuyor; iç içe her yapı seviyesi (parantez, blok, ifade içinde ifade) yeni bakış kümeleri ve yeni kopyalar demek. Ders kitaplarında aktarılan ölçümlere göre gerçek diller için kanonik LR(1) LALR'nin onlarca katı duruma, Pascal ve C gibi dillerde binlerce yerine on binlerce duruma ulaşıyor; 1970'lerin belleğinde imkânsızdı. Bugün sorun daha çok tablo boyu ve üretim süresi; IELR bu yüzden gereken yerde ayırıyor.

**3** – Çakışma, `A → c` ve `B → c`'nin iki bağlamda (`a`'dan sonra ve `b`'den sonra) aynı çekirdekte birleşmesinden geliyor. Bağlamları ara sembollerle ayırmak yeter: `S : 'a' A1 'd' | 'b' B2 'd' | 'a' B1 'e' | 'b' A2 'e' ;` ve `A1`, `A2`, `B1`, `B2` hepsi `'c'`. Dil aynı; `a c`'den sonraki durum `A1 → c.` ve `B1 → c.` içeriyor, `b c`'den sonraki `A2 → c.` ve `B2 → c.`; çekirdekler artık farklı ve birleşmiyor:

```text
$ ./lr lalr3.y
kanonik LR(1): 14 durum, LALR(1): 14 durum
cakisma: 0 kaydir/indirge, 0 indirge/indirge
```

İlk akla gelen hile, `B`'ye boş bir ara sembol eklemek (`B : 'c' Bos ;`), işe yaramıyor: `A → c.` ile `Bos → .` aynı durumda yine çakışıyor (denedik: 2 indirge/indirge). IELR'nin otomatik yaptığı, bu bağlam ayrımını yalnızca gereken durumlarda yapmak.

**4** – Bir durum için, eylem tablosunda sıfır olmayan her uç sembol beklenen bir sözcük. Bu bilgi tablolarda zaten var; sürücü hata anında o satırı tarayıp listeleyebilir (bison'un `%define parse.error verbose`'u bunu yapıyor). Bilginin üretimi `lr`'de değil sürücüde yapılmalı; çünkü tablolar zaten üretildi ve sürücü bütün ayrıştırıcılarda ortak: bir kez yazılır, her gramer kazanır. Seviyeleri doğru seçmenin bir örneği (Ders 20.1, alıştırma 3).

</details>

---

## Kaynaklar

- Donald E. Knuth, "On the Translation of Languages from Left to Right", *Information and Control* 8(6), 1965.
- Frank DeRemer, "Simple LR(k) Grammars", *Communications of the ACM* 14(7), 1971; Frank DeRemer ve Thomas Pennello, "Efficient Computation of LALR(1) Look-Ahead Sets", *ACM TOPLAS* 4(4), 1982.
- Stephen C. Johnson, "Yacc: Yet Another Compiler-Compiler", Bell Laboratories CSTR 32, 1975.
- Alfred V. Aho, Monica S. Lam, Ravi Sethi ve Jeffrey D. Ullman, *Compilers: Principles, Techniques, and Tools*, 2. baskı, 2006, §4.7.
- Joel E. Denny ve Brian A. Malloy, "The IELR(1) Algorithm for Generating Minimal LR(1) Parser Tables for Non-LR(1) Grammars with Conflict Resolution", *Science of Computer Programming* 75(11), 2010.
- Terence Parr, Sam Harwell ve Kathleen Fisher, "Adaptive LL(*) Parsing: The Power of Dynamic Analysis", *OOPSLA* 2014.

**Sıradaki ders:** Kod üretici üreticisi: BURG. Bir makinenin ağaç desenleri ve maliyetlerinden, en ucuz örtüyü dinamik programlamayla bulan komut seçiciyi üretmek.

---

## Ek: lr.c'nin tam kaynağı

<details>
<summary>lr.c</summary>

```c
/* lr.c: LALR(1) ayristirici ureteci (Ders 20.11).
   lr gramer.y              durum sayilari ve cakismalar
   lr gramer.y -c > p.c     C ayristirici (tablolar + surucu + basit sozcuk cozumleyici)
   lr gramer.y -durumlar    LALR(1) durumlarinin ogeleri
   Gramer: "A : x y | z ;" bicimli kurallar; 'c' tirnakli tek karakterlik ya da "abc" sozcukler,
   buyuk harfli adlar sozcuk sinifi (SAYI, AD), digerleri ara sembol. Ilk kuralin sol tarafi baslangic.
   Yontem: kanonik LR(1) ogeleri kurulur, cekirdegi ayni durumlar birlestirilir (LALR(1)). */
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MS 128          /* sembol */
#define MK 256          /* kural */
#define MD 4096         /* LR(1) durumu */
#define MO 4096         /* durum basina oge */
typedef struct { char ad[32]; int uc; } Sembol;
typedef struct { int sol, sag[16], n; } Kural;
static Sembol S[MS]; static int nS, nUc;   /* 0: $ (son), uclar 0..nUc-1, sonra ara semboller */
static Kural K[MK]; static int nK;
static int bas;                              /* baslangic ara sembolu */

static int sembol(const char *a, int uc) {
    for (int i = 0; i < nS; i++) if (!strcmp(S[i].ad, a)) return i;
    snprintf(S[nS].ad, 32, "%s", a); S[nS].uc = uc; return nS++;
}
/* ---------------- gramer okuma ---------------- */
static char *g;
static void bos(void) { for (;;) { while (isspace((unsigned char)*g)) g++; if (*g == '#') { while (*g && *g != '\n') g++; continue; } return; } }
static int sozcuk(char *b) {                 /* 0 son, 1 ad, 2 tirnakli, 3 noktalama */
    bos();
    if (!*g) return 0;
    if (*g == '\'' || *g == '"') { char q = *g++; int n = 0; b[n++] = q; while (*g && *g != q) b[n++] = *g++; g++; b[n++] = q; b[n] = 0; return 2; }
    if (isalnum((unsigned char)*g) || *g == '_') { int n = 0; while (isalnum((unsigned char)*g) || *g == '_') b[n++] = *g++; b[n] = 0; return 1; }
    b[0] = *g++; b[1] = 0; return 3;
}
static void gramer_oku(const char *yol) {
    FILE *f = fopen(yol, "r"); if (!f) { perror(yol); exit(1); }
    static char m[1 << 16]; size_t n = fread(m, 1, sizeof m - 1, f); m[n] = 0; fclose(f);
    /* iki gecis: once sol taraflar (ara semboller), sonra kurallar */
    char b[64]; char *eski;
    sembol("$", 1);
    g = m; int t, onceki_ad = 0; char son[64] = "";
    while ((t = sozcuk(b))) {
        if (t == 3 && b[0] == ':' && onceki_ad) sembol(son, 0);
        onceki_ad = t == 1; strcpy(son, b);
    }
    /* uclar once numaralansin diye ara sembolleri sona tasiyacagiz: once uclari kaydet */
    Sembol ara[MS]; int nara = 0;
    for (int i = 1; i < nS; i++) ara[nara++] = S[i];
    nS = 1;
    g = m;
    while ((t = sozcuk(b))) {
        if (t == 2) sembol(b, 1);
        else if (t == 1) { int ara_mi = 0; for (int i = 0; i < nara; i++) if (!strcmp(ara[i].ad, b)) ara_mi = 1; if (!ara_mi) sembol(b, 1); }
    }
    nUc = nS;
    for (int i = 0; i < nara; i++) sembol(ara[i].ad, 0);
    /* kurallar; 0. kural: S' -> baslangic $ (sanal) */
    int sanal = sembol("$basla", 0);
    nK = 1;
    g = m; eski = g;
    int sol = -1;
    while ((t = sozcuk(b))) {
        if (t == 1 && sol < 0) { sol = sembol(b, 0); sozcuk(b); /* ':' */ K[nK].sol = sol; K[nK].n = 0; continue; }
        if (t == 3 && b[0] == '|') { nK++; K[nK].sol = sol; K[nK].n = 0; continue; }
        if (t == 3 && b[0] == ';') { nK++; sol = -1; continue; }
        K[nK].sag[K[nK].n++] = sembol(b, t == 2);
    }
    (void)eski;
    bas = K[1].sol;
    K[0].sol = sanal; K[0].sag[0] = bas; K[0].n = 1;
}
/* ---------------- FIRST ve bosalabilirlik ---------------- */
static unsigned char bosalir[MS], ilk[MS][MS];
static void ilk_hesapla(void) {
    for (int i = 0; i < nUc; i++) ilk[i][i] = 1;
    int degisti = 1;
    while (degisti) {
        degisti = 0;
        for (int k = 0; k < nK; k++) {
            int A = K[k].sol, hepsi = 1;
            for (int i = 0; i < K[k].n && hepsi; i++) {
                int X = K[k].sag[i];
                for (int a = 0; a < nUc; a++) if (ilk[X][a] && !ilk[A][a]) { ilk[A][a] = 1; degisti = 1; }
                if (!bosalir[X]) hepsi = 0;
            }
            if (hepsi && !bosalir[A]) { bosalir[A] = 1; degisti = 1; }
        }
    }
}
/* ---------------- LR(1) ogeleri ---------------- */
typedef struct { short k, nokta, ileri; } Oge;     /* [A -> a . b, ileri] */
typedef struct { Oge o[MO]; int n; int gecis[MS]; } Durum;
static Durum *D; static int nD;
static int oge_var(Durum *d, Oge x) { for (int i = 0; i < d->n; i++) if (d->o[i].k == x.k && d->o[i].nokta == x.nokta && d->o[i].ileri == x.ileri) return 1; return 0; }
static void kapanis(Durum *d) {
    for (int i = 0; i < d->n; i++) {
        Oge x = d->o[i];
        if (x.nokta >= K[x.k].n) continue;
        int B = K[x.k].sag[x.nokta];
        if (S[B].uc) continue;
        /* FIRST(beta ileri) */
        unsigned char f[MS] = {0}; int hepsi = 1;
        for (int j = x.nokta + 1; j < K[x.k].n && hepsi; j++) {
            int Y = K[x.k].sag[j];
            for (int a = 0; a < nUc; a++) if (ilk[Y][a]) f[a] = 1;
            if (!bosalir[Y]) hepsi = 0;
        }
        if (hepsi) f[x.ileri] = 1;
        for (int k = 0; k < nK; k++) if (K[k].sol == B)
            for (int a = 0; a < nUc; a++) if (f[a]) {
                Oge y = {(short)k, 0, (short)a};
                if (!oge_var(d, y)) { if (d->n >= MO) { fprintf(stderr, "cok oge\n"); exit(1); } d->o[d->n++] = y; }
            }
    }
}
static int oge_kars(const void *a, const void *b) { const Oge *x = a, *y = b; return x->k != y->k ? x->k - y->k : x->nokta != y->nokta ? x->nokta - y->nokta : x->ileri - y->ileri; }
static int durum_bul(Durum *d) {
    for (int i = 0; i < nD; i++) if (D[i].n == d->n && !memcmp(D[i].o, d->o, sizeof(Oge) * d->n)) return i;
    return -1;
}
static void lr1_kur(void) {
    D = calloc(MD, sizeof *D);
    Durum *d0 = &D[nD++]; d0->o[0] = (Oge){0, 0, 0}; d0->n = 1; kapanis(d0);
    qsort(d0->o, d0->n, sizeof(Oge), oge_kars);
    for (int i = 0; i < nD; i++) {
        for (int X = 0; X < nS; X++) D[i].gecis[X] = -1;
        for (int X = 0; X < nS; X++) {
            static Durum y; y.n = 0;
            for (int j = 0; j < D[i].n; j++) {
                Oge x = D[i].o[j];
                if (x.nokta < K[x.k].n && K[x.k].sag[x.nokta] == X) { x.nokta++; y.o[y.n++] = x; }
            }
            if (!y.n) continue;
            kapanis(&y); qsort(y.o, y.n, sizeof(Oge), oge_kars);
            int j = durum_bul(&y);
            if (j < 0) { if (nD >= MD) { fprintf(stderr, "cok durum\n"); exit(1); } j = nD; D[nD++] = y; }
            D[i].gecis[X] = j;
        }
    }
}
/* ---------------- LALR(1): cekirdegi ayni durumlari birlestir ---------------- */
static int cekirdek_esit(Durum *a, Durum *b) {   /* (k, nokta) kumeleri ayni mi */
    for (int i = 0; i < a->n; i++) { int var = 0; for (int j = 0; j < b->n && !var; j++) var = a->o[i].k == b->o[j].k && a->o[i].nokta == b->o[j].nokta; if (!var) return 0; }
    for (int i = 0; i < b->n; i++) { int var = 0; for (int j = 0; j < a->n && !var; j++) var = a->o[j].k == b->o[i].k && a->o[j].nokta == b->o[i].nokta; if (!var) return 0; }
    return 1;
}
static int lalr_no[MD], nL;
static Durum *L;
static void lalr_kur(void) {
    L = calloc(MD, sizeof *L); nL = 0;
    for (int i = 0; i < nD; i++) {
        int j = 0;
        for (; j < nL; j++) if (cekirdek_esit(&D[i], &L[j])) break;
        if (j == nL) { L[nL] = D[i]; nL++; }
        else for (int k = 0; k < D[i].n; k++) if (!oge_var(&L[j], D[i].o[k])) L[j].o[L[j].n++] = D[i].o[k];
        lalr_no[i] = j;
    }
    for (int j = 0; j < nL; j++) qsort(L[j].o, L[j].n, sizeof(Oge), oge_kars);
    for (int i = 0; i < nD; i++) for (int X = 0; X < nS; X++) L[lalr_no[i]].gecis[X] = D[i].gecis[X] < 0 ? -1 : lalr_no[D[i].gecis[X]];
}
/* ---------------- tablolar ---------------- */
/* eylem: 0 hata, >0 kaydir (durum+1), <0 indirge (-(kural+1)), KABUL */
#define KABUL 30000
static int eylem[MD][MS], git[MD][MS], kaydir_indirge, indirge_indirge;
static void tablolar(int yaz) {
    for (int i = 0; i < nL; i++) {
        for (int a = 0; a < nUc; a++) eylem[i][a] = L[i].gecis[a] >= 0 ? L[i].gecis[a] + 1 : 0;
        for (int A = nUc; A < nS; A++) git[i][A] = L[i].gecis[A];
        for (int j = 0; j < L[i].n; j++) {
            Oge x = L[i].o[j];
            if (x.nokta < K[x.k].n) continue;
            int a = x.ileri, yeni = x.k == 0 ? KABUL : -(x.k + 1);
            int eski = eylem[i][a];
            if (!eski || eski == yeni) { eylem[i][a] = yeni; continue; }
            if (eski > 0 && eski != KABUL) {                    /* kaydir/indirge: kaydir kazanir (bison gibi) */
                kaydir_indirge++;
                if (yaz) printf("  durum %d, '%s': kaydir/indirge cakismasi (kural %d), kaydirma secildi\n", i, S[a].ad, x.k);
            } else {                                            /* indirge/indirge: once yazilan kural kazanir */
                indirge_indirge++;
                if (yaz) printf("  durum %d, '%s': indirge/indirge cakismasi (kural %d ve %d)\n", i, S[a].ad, -eski - 1, x.k);
                if (yeni < 0 && -yeni - 1 < -eski - 1) eylem[i][a] = yeni;
            }
        }
    }
}
static void kural_yaz(FILE *o, int k, int nokta) {
    fprintf(o, "%s ->", S[K[k].sol].ad);
    for (int i = 0; i <= K[k].n; i++) { if (i == nokta) fprintf(o, " ."); if (i < K[k].n) fprintf(o, " %s", S[K[k].sag[i]].ad); }
}
/* ---------------- C ayristirici uretimi ---------------- */
static void c_dizgi(const char *s) { putchar('"'); for (; *s; s++) { if (*s == '"' || *s == '\\') putchar('\\'); putchar(*s); } putchar('"'); }
static void c_uret(const char *kaynak) {
    printf("/* lr tarafindan %s dosyasindan uretildi: LALR(1), %d durum, %d kural */\n", kaynak, nL, nK);
    printf("#include <ctype.h>\n#include <stdio.h>\n#include <stdlib.h>\n#include <string.h>\n");
    printf("enum { UC_SAYISI = %d, SEMBOL_SAYISI = %d, DURUM_SAYISI = %d, KABUL = %d };\n", nUc, nS, nL, KABUL);
    printf("static const char *const sembol_adi[] = {");
    for (int i = 0; i < nS; i++) { if (i) printf(", "); c_dizgi(S[i].ad); }
    printf("};\n");
    printf("static const unsigned char kural_sol[] = {"); for (int k = 0; k < nK; k++) printf("%s%d", k ? ", " : "", K[k].sol); printf("};\n");
    printf("static const unsigned char kural_boy[] = {"); for (int k = 0; k < nK; k++) printf("%s%d", k ? ", " : "", K[k].n); printf("};\n");
    printf("static const short eylem[%d][%d] = {\n", nL, nUc);
    for (int i = 0; i < nL; i++) { printf("    {"); for (int a = 0; a < nUc; a++) printf("%s%d", a ? "," : "", eylem[i][a]); printf("},\n"); }
    printf("};\nstatic const short git[%d][%d] = {\n", nL, nS - nUc);
    for (int i = 0; i < nL; i++) { printf("    {"); for (int A = nUc; A < nS; A++) printf("%s%d", A > nUc ? "," : "", git[i][A]); printf("},\n"); }
    printf("};\n");
    /* surucu: genel, gramerden bagimsiz */
    printf("%s",
"/* sozcuk cozumleyici: tirnakli sozcukler, SAYI, AD */\n"
"static const char *g; static char metin[64];\n"
"static int sozcuk(void) {\n"
"    for (;;) {                                                /* bosluk ve # yorumlari */\n"
"        while (isspace((unsigned char)*g)) g++;\n"
"        if (*g == '#') { while (*g && *g != '\\n') g++; continue; }\n"
"        break;\n"
"    }\n"
"    if (!*g) return 0;\n"
"    if (*g == '\\'' || *g == '\"') {                          /* METIN: tirnakli dizgi */\n"
"        for (int i = 1; i < UC_SAYISI; i++) if (!strcmp(sembol_adi[i], \"METIN\")) {\n"
"            char q = *g; int n = 0; metin[n++] = *g++;\n"
"            while (*g && *g != q) metin[n++] = *g++;\n"
"            metin[n++] = *g++; metin[n] = 0; return i;\n"
"        }\n"
"    }\n"
"    int en_iyi = -1; size_t en_uzun = 0;                     /* en uzun tirnakli eslesme */\n"
"    for (int i = 1; i < UC_SAYISI; i++) {\n"
"        const char *a = sembol_adi[i];\n"
"        if (a[0] != '\\'' && a[0] != '\"') continue;\n"
"        size_t n = strlen(a) - 2;\n"
"        if (n > en_uzun && !strncmp(g, a + 1, n) && !(isalpha((unsigned char)a[1]) && isalnum((unsigned char)g[n]))) { en_iyi = i; en_uzun = n; }\n"
"    }\n"
"    if (en_iyi >= 0) { memcpy(metin, g, en_uzun); metin[en_uzun] = 0; g += en_uzun; return en_iyi; }\n"
"    int n = 0, sinif = isdigit((unsigned char)*g) ? 1 : isalpha((unsigned char)*g) || *g == '_' ? 2 : 0;\n"
"    if (!sinif) { fprintf(stderr, \"tanimsiz karakter: %c\\n\", *g); exit(1); }\n"
"    while (sinif == 1 ? isdigit((unsigned char)*g) : (isalnum((unsigned char)*g) || *g == '_')) metin[n++] = *g++;\n"
"    metin[n] = 0;\n"
"    for (int i = 1; i < UC_SAYISI; i++) if (!strcmp(sembol_adi[i], sinif == 1 ? \"SAYI\" : \"AD\")) return i;\n"
"    fprintf(stderr, \"%s bu gramerde yok\\n\", metin); exit(1);\n"
"}\n"
"/* LR surucusu: bir yigin, iki tablo. Her indirgemede bir agac dugumu kurar. */\n"
"typedef struct Agac { int sembol, kural, n; char metin[64]; struct Agac *c[16]; } Agac;\n"
"static long kaydirma_sayisi, indirgeme_sayisi;\n"
"static Agac *ayristir(const char *girdi) {\n"
"    static int yd[100000]; static Agac *ya[100000]; int sp = 0;\n"
"    g = girdi; yd[0] = 0;\n"
"    int a = sozcuk();\n"
"    for (;;) {\n"
"        int e = eylem[yd[sp]][a];\n"
"        if (e == KABUL) return ya[sp];\n"
"        if (e > 0) {                                         /* kaydir */\n"
"            Agac *t = calloc(1, sizeof *t); t->sembol = a; t->kural = -1; strcpy(t->metin, metin);\n"
"            yd[++sp] = e - 1; ya[sp] = t; a = sozcuk(); kaydirma_sayisi++;\n"
"        } else if (e < 0) {                                  /* indirge */\n"
"            int k = -e - 1, n = kural_boy[k];\n"
"            Agac *t = calloc(1, sizeof *t); t->sembol = kural_sol[k]; t->kural = k; t->n = n;\n"
"            for (int i = 0; i < n; i++) t->c[i] = ya[sp - n + 1 + i];\n"
"            sp -= n;\n"
"            yd[sp + 1] = git[yd[sp]][kural_sol[k] - UC_SAYISI]; ya[++sp] = t; indirgeme_sayisi++;\n"
"        } else {\n"
"            fprintf(stderr, \"sozdizimi hatasi: '%s' beklenmiyordu (durum %d)\\n\", a ? metin : \"dosya sonu\", yd[sp]);\n"
"            return NULL;\n"
"        }\n"
"    }\n"
"}\n");
}

int main(int argc, char **argv) {
    if (argc < 2) { fprintf(stderr, "kullanim: lr gramer.y [-c | -durumlar]\n"); return 2; }
    gramer_oku(argv[1]);
    ilk_hesapla();
    lr1_kur();
    lalr_kur();
    int c = argc > 2 && !strcmp(argv[2], "-c");
    tablolar(!c);
    if (c) { c_uret(argv[1]); return 0; }
    printf("%d uc, %d ara sembol, %d kural\n", nUc, nS - nUc, nK);
    printf("kanonik LR(1): %d durum, LALR(1): %d durum\n", nD, nL);
    printf("cakisma: %d kaydir/indirge, %d indirge/indirge\n", kaydir_indirge, indirge_indirge);
    if (argc > 2 && !strcmp(argv[2], "-durumlar"))
        for (int i = 0; i < nL; i++) {
            printf("durum %d:\n", i);
            for (int j = 0; j < L[i].n; j++) {
                if (j && L[i].o[j].k == L[i].o[j - 1].k && L[i].o[j].nokta == L[i].o[j - 1].nokta) { printf(" %s", S[L[i].o[j].ileri].ad); continue; }
                if (j) printf("]\n");
                printf("    ["); kural_yaz(stdout, L[i].o[j].k, L[i].o[j].nokta); printf(",  %s", S[L[i].o[j].ileri].ad);
            }
            printf("]\n");
        }
    return 0;
}
```

</details>
