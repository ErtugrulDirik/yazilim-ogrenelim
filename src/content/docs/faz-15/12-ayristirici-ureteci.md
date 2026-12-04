---
title: "15.12 Ayrıştırıcı üreteçleri"
description: "Lexer ve ayrıştırıcıyı elle yazmak yerine bir gramerden üretmek: aynı hesap makinesi dili üç kez, flex ve bison ile (13 + 34 satır, 3377 satır üretilmiş C), ANTLR 4 ile (16 satırlık gramer + 28 satırlık Java ziyaretçisi), ve elle (51 satır C, Pratt ayrıştırıcısı); öncelik bildirimleri olmadan bison'un 20 kaydırma/indirgeme çakışması; üç hatalı girdide üç farklı hata mesajı; 6,4 MB'lık, 200 000 satırlık bir girdide aynı çıktı ve 0,03 s, 0,10 s ve 0,89 s; ve GCC ile Clang'ın neden elle yazılmış ayrıştırıcı kullandığı."
---

Ders 15.3–15.11'de lexer'ı ve ayrıştırıcıyı elle yazdık, ve Ders 15.11'de LR tablolarının bir programla üretilebileceğini gördük. Bu fikrin endüstrideki adı **ayrıştırıcı üreteci** (parser generator): bir gramer dosyası alıp ayrıştırıcının kaynak kodunu üreten bir program. 1970'lerde Unix'le birlikte doğan **lex** ve **yacc** ("yet another compiler-compiler"), ve onların GNU sürümleri **flex** ve **bison**, bu fikrin klasik örnekleri; **ANTLR** ise bugün en yaygın kullanılan modern üreteç.

Yol haritasının bu fazdaki kuralı açık: önce elle yaz, araçları sonra **karşılaştırma için** göster. Bu derste aynı küçük dili üç yoldan uygulayıp karşılaştırıyoruz.

---

## 1. Dil

Bir hesap makinesi dili: 26 tek harfli değişken, atama ve yazdırma deyimleri, dört işlem, tekli eksi ve parantezler.

```
x = 2 + 3 * 4;
y = (x - 4) / 2 * -3;
yaz x;
yaz y;
yaz x * y - -y;
```

---

## 2. flex ve bison

**flex**, düzenli ifadelerden bir lexer üretiyor. Her kural bir düzenli ifade ve onu tanıyınca çalışacak C kodu:

```c
%{
/* hesap.l: hesap makinesi dilinin flex lexer'i. */
#include "hesap.tab.h"
%}
%option noyywrap yylineno nounput noinput
%%
[ \t\r\n]+      ;
"yaz"           return YAZ;
[0-9]+          { yylval.sayi = atol(yytext); return SAYI; }
[a-z]           { yylval.ad = yytext[0] - 'a'; return AD; }
[-+*/()=;]      return yytext[0];
.               { fprintf(stderr, "satir %d: beklenmeyen karakter '%s'\n", yylineno, yytext); exit(1); }
%%
```

flex bu kuralları Ders 14.4'teki Thompson yapısıyla bir NFA'ya, Ders 14.3'teki alt küme yapısıyla bir DFA'ya çevirip Ders 14.5'teki gibi küçültüyor, ve DFA'nın tablosunu C dizileri olarak yazıyor. Birden fazla kural aynı girdiyi tanıyorsa iki kural uygulanıyor: **en uzun eşleşme** (Ders 15.3), eşitlikte **ilk yazılan kural**. `"yaz"` kuralının `[a-z]`'den önce yazılması bu yüzden önemli değil (`yaz` üç harf, `[a-z]` bir harf), ama `if` gibi bir anahtar sözcük, ad kuralından (`[a-z]+`) önce yazılmalı.

**bison**, bir LALR(1) ayrıştırıcı üretiyor (Ders 15.11). Gramer kuralları BNF'te, her kuralın yanında bir **anlamsal eylem**: kural indirgendiğinde çalışacak C kodu. `$1`, `$2`, ... sağ taraftaki simgelerin değerleri, `$$` sol tarafın değeri:

```c
%{
/* hesap.y: hesap makinesi dilinin bison grameri. Belirsiz ifade grameri + oncelik bildirimleri. */
#include <stdio.h>
#include <stdlib.h>
int yylex(void);
extern int yylineno;
void yyerror(const char *m) { fprintf(stderr, "satir %d: %s\n", yylineno, m); exit(1); }
static long degisken[26];
%}
%error-verbose
%union { long sayi; int ad; }
%token <sayi> SAYI
%token <ad> AD
%token YAZ
%type <sayi> ifade
%left '+' '-'
%left '*' '/'
%right EKSI
%%
program : /* bos */ | program deyim ;
deyim   : AD '=' ifade ';'          { degisken[$1] = $3; }
        | YAZ ifade ';'             { printf("%ld\n", $2); }
        ;
ifade   : ifade '+' ifade           { $$ = $1 + $3; }
        | ifade '-' ifade           { $$ = $1 - $3; }
        | ifade '*' ifade           { $$ = $1 * $3; }
        | ifade '/' ifade           { if (!$3) yyerror("sifira bolme"); $$ = $1 / $3; }
        | '-' ifade %prec EKSI      { $$ = -$2; }
        | '(' ifade ')'             { $$ = $2; }
        | SAYI
        | AD                        { $$ = degisken[$1]; }
        ;
%%
int main(void) { return yyparse(); }
```

İfade grameri **belirsiz** (`ifade : ifade '+' ifade | ...`), ve belirsizliği `%left`/`%right` bildirimleri çözüyor: aynı satırdakiler aynı öncelikte, sonraki satırlar daha güçlü. Tekli eksi için `%prec EKSI`, kuralın önceliğini `-` işlecininki yerine `EKSI`'ninki yapıyor. Bu bildirimleri çıkarırsak:

```
$ bison oncelksiz.y
oncelksiz.y: conflicts: 20 shift/reduce
```

Ders 15.11'deki belirsiz gramerin 4 çakışmasının bu dildeki karşılığı: dört ikili işleç ve tekli eksi, her biri dört işlecin her biriyle, 20 kaydırma/indirgeme kararı. Bison bunları "kaydır" diye çözer ve **yanlış** bir ayrıştırıcı üretir (`2 * 3 + 4` = `2 * (3 + 4)`).

```
$ flex hesap.l && bison -d hesap.y && clang -O2 -o bison_hesap hesap.tab.c lex.yy.c
$ ./bison_hesap < ornek.hs
14
-15
-225
```

---

## 3. ANTLR

ANTLR (Terence Parr, 1989'dan beri) farklı bir aileden: **yukarıdan aşağı** çalışıyor, ama LL(1)'in sınırına takılmıyor. ANTLR 4'ün algoritması ALL(*) ("adaptive LL(*)"), bir karar noktasında gerektiği kadar ileriye bakıyor, gerekirse sınırsız. Lexer ve ayrıştırıcı aynı dosyada:

```text
// Hesap.g4: hesap makinesi dilinin ANTLR 4 grameri. Oncelik, alternatiflerin sirasiyla veriliyor.
grammar Hesap;
program : deyim* EOF ;
deyim   : AD '=' ifade ';'                 # atama
        | 'yaz' ifade ';'                  # yaz
        ;
ifade   : '-' ifade                        # eksi
        | ifade op=('*' | '/') ifade       # carpma
        | ifade op=('+' | '-') ifade       # toplama
        | '(' ifade ')'                    # parantez
        | SAYI                             # sayi
        | AD                               # ad
        ;
SAYI    : [0-9]+ ;
AD      : [a-z] ;
BOSLUK  : [ \t\r\n]+ -> skip ;
```

İki fark göze çarpıyor. Birincisi, **öncelik alternatiflerin sırasıyla** veriliyor: önce yazılan alternatif daha güçlü bağlıyor. İkincisi, ifade kuralı **sol özyinelemeli** (`ifade : ifade op ifade`), ve bu bir LL ayrıştırıcısı için Ders 15.6'da sonsuz döngü demekti. ANTLR 4 bu özel durumu tanıyıp kuralı içeride bir öncelik tırmanma döngüsüne (Ders 15.7) çeviriyor.

ANTLR anlamsal eylemleri gramere gömmek yerine bir **ayrıştırma ağacı** üretiyor ve onun üzerinde gezecek bir **ziyaretçi** sınıfı (Ders 15.8, Alıştırma 4) iskeleti veriyor. Etiketler (`# atama`, `# toplama`) her alternatife ayrı bir `visitXxx` metodu açıyor:

```java
// Hesapla.java: ANTLR'nin urettigi ayristiriciyi kullanip agaci bir ziyaretciyle degerlendirir.
import org.antlr.v4.runtime.*;
public class Hesapla extends HesapBaseVisitor<Long> {
    long[] degisken = new long[26];
    StringBuilder cikti = new StringBuilder();
    public Long visitAtama(HesapParser.AtamaContext c) { degisken[c.AD().getText().charAt(0) - 'a'] = visit(c.ifade()); return 0L; }
    public Long visitYaz(HesapParser.YazContext c) { cikti.append(visit(c.ifade())).append('\n'); return 0L; }
    public Long visitEksi(HesapParser.EksiContext c) { return -visit(c.ifade()); }
    public Long visitCarpma(HesapParser.CarpmaContext c) {
        long a = visit(c.ifade(0)), b = visit(c.ifade(1));
        return c.op.getText().equals("*") ? a * b : a / b;
    }
    public Long visitToplama(HesapParser.ToplamaContext c) {
        long a = visit(c.ifade(0)), b = visit(c.ifade(1));
        return c.op.getText().equals("+") ? a + b : a - b;
    }
    public Long visitParantez(HesapParser.ParantezContext c) { return visit(c.ifade()); }
    public Long visitSayi(HesapParser.SayiContext c) { return Long.parseLong(c.getText()); }
    public Long visitAd(HesapParser.AdContext c) { return degisken[c.getText().charAt(0) - 'a']; }
    public static void main(String[] a) throws Exception {
        HesapParser p = new HesapParser(new CommonTokenStream(new HesapLexer(CharStreams.fromStream(System.in))));
        HesapParser.ProgramContext agac = p.program();
        if (p.getNumberOfSyntaxErrors() > 0) System.exit(1);
        Hesapla h = new Hesapla();
        h.visit(agac);
        System.out.print(h.cikti);
    }
}
```

ANTLR'nin hedef dilleri arasında C yok (Java, C++, C#, Python, JavaScript, Go, Swift...); burada Java hedefini kullanıyoruz.

```
$ java -jar antlr.jar -visitor -no-listener Hesap.g4 && javac -cp antlr.jar -d sinif *.java
$ java -cp antlr.jar:sinif Hesapla < ornek.hs
14
-15
-225
```

---

## 4. Elle

```c
/* el.c: ayni dil icin elle yazilmis lexer ve Pratt ayristiricisi (Ders 15.3 ve 15.7'nin kucuk hali). */
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static char *p;                                 /* girdide okunan yer */
static int satir = 1;
static long degisken[26];

static void hata(const char *beklenen) {
    char gelen[16];
    if (*p) snprintf(gelen, sizeof gelen, "'%c'", *p); else strcpy(gelen, "dosya sonu");
    fprintf(stderr, "satir %d: %s bekleniyordu, %s geldi\n", satir, beklenen, gelen);
    exit(1);
}
static void bosluk(void) { while (isspace((unsigned char)*p)) { if (*p == '\n') satir++; p++; } }
static int bak(void) { bosluk(); return *p; }
static void bekle(char c, const char *ne) { if (bak() != c) hata(ne); p++; }

static int guc(int op) { return op == '+' || op == '-' ? 1 : op == '*' || op == '/' ? 2 : 0; }

static long ifade(int min) {
    long sol;
    int c = bak();
    if (c == '-') { p++; sol = -ifade(3); }
    else if (c == '(') { p++; sol = ifade(1); bekle(')', "')'"); }
    else if (isdigit(c)) sol = strtol(p, &p, 10);
    else if (islower(c) && !isalpha((unsigned char)p[1])) { sol = degisken[c - 'a']; p++; }
    else hata("bir ifade");
    for (;;) {
        int op = bak(), g = guc(op);
        if (!g || g < min) return sol;
        p++;
        long sag = ifade(g + 1);
        if (op == '/' && !sag) { fprintf(stderr, "satir %d: sifira bolme\n", satir); exit(1); }
        sol = op == '+' ? sol + sag : op == '-' ? sol - sag : op == '*' ? sol * sag : sol / sag;
    }
}

int main(void) {
    static char girdi[1 << 26];
    girdi[fread(girdi, 1, sizeof girdi - 1, stdin)] = 0;
    p = girdi;
    while (bak()) {
        if (!strncmp(p, "yaz", 3) && !isalpha((unsigned char)p[3])) { p += 3; printf("%ld\n", ifade(1)); }
        else if (islower(*p) && !isalpha((unsigned char)p[1])) { int v = *p++ - 'a'; bekle('=', "'='"); degisken[v] = ifade(1); }
        else hata("bir deyim");
        bekle(';', "';'");
    }
}
```

Lexer yok: token'lar, ayrıştırıcı istedikçe doğrudan karakterlerden okunuyor (tek harfli adlar ve sayılar için bu yetiyor). İfadeler Ders 15.7'deki Pratt ayrıştırıcısının küçük bir hali.

```
$ clang -O2 -o el el.c && ./el < ornek.hs
14
-15
-225
```

---

## 5. Karşılaştırma

**Boyut.** Yazdığımız satırlar ve üretilen satırlar:

```
$ wc -l hesap.l hesap.y Hesap.g4 Hesapla.java el.c
      13 hesap.l
      34 hesap.y
      16 Hesap.g4
      28 Hesapla.java
      51 el.c
     142 total
$ wc -l hesap.tab.c lex.yy.c HesapParser.java HesapLexer.java
    1598 hesap.tab.c
    1779 lex.yy.c
     520 HesapParser.java
     153 HesapLexer.java
    4050 total
```

Gramerler kısa (47 satır flex+bison, 44 satır ANTLR+ziyaretçi), ama elle yazılmış sürüm de yalnızca 51 satır. Bu dil için fark yok denecek kadar az; fark, dil büyüdükçe açılıyor.

**Hata mesajları.** Üç hatalı girdi:

```
== x = 3 + ;
bison: satir 1: syntax error, unexpected ';', expecting SAYI or AD or '-' or '('
el:    satir 1: bir ifade bekleniyordu, ';' geldi
antlr: line 1:8 mismatched input ';' expecting {'-', '(', SAYI, AD}
== yaz (1 + 2;
bison: satir 1: syntax error, unexpected ';'
el:    satir 1: ')' bekleniyordu, ';' geldi
antlr: line 1:10 missing ')' at ';'
== x = 4 y;
bison: satir 1: syntax error, unexpected AD
el:    satir 1: ';' bekleniyordu, 'y' geldi
antlr: line 1:6 extraneous input 'y' expecting ';'
```

Bison, `%error-verbose` ile, LALR tablosunun o durumdaki dolu sütunlarını "bekleniyordu" listesine çeviriyor (Ders 15.6, Alıştırma 3). Liste uzun olunca (ikinci örnek) vazgeçip yalnızca "unexpected" diyor. ANTLR en bilgili mesajları veriyor: eksik bir `)` için "missing ')'", fazla bir token için "extraneous input". ANTLR'nin hata kurtarması bir token ekleyip ya da silip devam etmeyi deniyor (Ders 15.10'daki ifade düzeyinde kurtarma), ve bu tahmini mesaja yansıtıyor. Elle yazılmış ayrıştırıcının mesajları en kısa, ama yazarın istediği kadar iyileştirilebilir: her `hata` çağrısı, bağlamı bilen bir yerde.

**Hız.** 200 000 satırlık (6,4 MB) rastgele bir girdi:

```
$ wc -l < buyuk.hs
  200006
$ ./olc.sh        # her ayristirici 5 kez, en kisa sure
./bison_hesap                        0.09 s
./el                                 0.03 s
java -cp antlr.jar:sinif Hesapla     0.87 s
$ for k in ./bison_hesap ./el "java -cp antlr.jar:sinif Hesapla"; do $k < buyuk.hs | md5 -q; done
9dc3d6d20d45967ecc2d8bfd55b48e45
9dc3d6d20d45967ecc2d8bfd55b48e45
9dc3d6d20d45967ecc2d8bfd55b48e45
```

Üçü de aynı 20 000 satırlık çıktıyı üretiyor (aynı MD5). Elle yazılmış ayrıştırıcı en hızlısı, bison onun yaklaşık üç katı sürede, ANTLR otuz katı kadar. ANTLR'nin süresinin bir kısmı Java sanal makinesinin başlaması (küçük bir girdide 0,07 s), çoğu ise bütün girdinin **ayrıştırma ağacını** bellekte kurup sonra gezmesi. Bison ve elle yazılmış sürüm değerleri ayrıştırırken hesaplıyor, hiç ağaç kurmuyor.

---

## 6. GCC ve Clang neden elle yazıyor

GCC'nin C++ ayrıştırıcısı 2004'e (GCC 3.4) kadar bison ile üretiliyordu, C ayrıştırıcısı 2006'ya (GCC 4.1) kadar. İkisi de elle yazılmış özyinelemeli iniş ayrıştırıcılarıyla değiştirildi. Clang ise ilk günden elle yazıldı. Nedenler, bu dersin karşılaştırmasının büyük bir dildeki karşılıkları:

- **C ve C++ bağlamdan bağımsız değil.** `T * x;`'in bir bildirim mi çarpma mı olduğu sembol tablosuna bağlı (Ders 14.12, 15.9). Bir LALR ayrıştırıcıda bu, lexer'ın sembol tablosuna bakıp farklı token'lar ürettiği "lexer hilesi" ve gramerde yüzlerce çakışmayla yaşamak demek. C++'ta durum daha kötü: `a < b > c`'nin bir şablon mu iki karşılaştırma mı olduğu, `a`'nın bir şablon olup olmadığına bağlı, ve bazen keyfi uzaklıkta bir ileri bakış gerekiyor.
- **Hata mesajları ve kurtarma.** Bir LALR ayrıştırıcının hata anındaki bilgisi bir durum numarası ve bir tablo satırı; "`if`'in koşulunu kapatan `)` eksik" demek için gereken bağlamı bilmiyor. Elle yazılmış ayrıştırıcıda her hata, bağlamın bilindiği bir fonksiyonun içinde (Ders 15.5, 15.10).
- **Hız.** Tablo güdümlü ayrıştırıcılar her token için bir tablo araması ve dolaylı bir atlama yapıyor; elle yazılmış kodda bu kararlar derleyicinin optimize ettiği doğrudan dallar.
- **Araçlar.** Clang'ın ayrıştırıcısı kod tamamlama, yeniden düzenleme ve dil sunucusu (clangd) için de kullanılıyor; ayrıştırıcının her adımına kod eklenebilmesi bu yüzden önemli.

Üreteçlerin yeri hâlâ büyük: SQL motorları (PostgreSQL'in ayrıştırıcısı bison), yapılandırma ve sorgu dilleri, alana özgü diller (Faz 18), prototipler. Gramer değişkense, dil küçükse ve hata mesajları kritik değilse, bir gramer dosyası binlerce satır elle yazılmış koddan daha kolay okunuyor ve değiştiriliyor.

---

## Alıştırmalar

**1** – Bison'un `--report=all` seçeneği `hesap.output` dosyasına LALR durumlarını, öğelerini ve tablosunu yazıyor. Dosyayı oluştur ve Ders 15.11'deki `lr.c`'nin çıktısıyla karşılaştır. Kaç durum var? `%left` bildirimleri hangi çakışmaları nasıl çözmüş?

**2** – Hesap diline `if (ifade) deyim` ve `if (ifade) deyim else deyim` ekle (bison'da). Bison kaç çakışma raporluyor? `%expect` bildirimini araştır. Aynı eklemeyi elle yazılmış ayrıştırıcıya yapmak kaç satır sürüyor?

**3** – ANTLR grameriyle `HesapParser`'ın ürettiği ağacı görmek için ANTLR'nin `TestRig` aracını kullan (`java -cp antlr.jar:sinif org.antlr.v4.gui.TestRig Hesap program -tree`). Ağaç, Ders 15.8'deki AST'ye mi yoksa Ders 14.7'deki ayrıştırma ağacına mı benziyor?

**4** – Hız karşılaştırmasında ANTLR'nin ağaç kurmasının etkisini ayırmak için ne yapardın? Bison sürümüne de bir ağaç kurdurup sonra gezdirmek adil bir karşılaştırma olur mu?

<details>
<summary>Cevaplar</summary>

**1** – 26 durum (0'dan 25'e). Bison her durumdaki öğeleri Ders 15.11'deki nokta gösterimiyle yazıyor. `--report=all` ile, öncelik bildirimlerinin çözdüğü her çakışma için bir satır da var; bu dilde tam 20 tane, öncelik bildirimleri olmadan raporlanan 20 çakışmanın her biri için bir tane. Örneğin tekli eksinin kuralı (kural 9) için "Conflict between rule 9 and token '+' resolved as reduce ('+' < EKSI)": `-a + b`'de önce `-a` indirgeniyor.

**2** – Sallanan else: bir kaydırma/indirgeme çakışması (Ders 15.11, Alıştırma 1). Bison kaydırarak çözüyor ve "conflicts: 1 shift/reduce" uyarısı veriyor; `%expect 1` bu sayıyı beklendiği gibi kabul edip uyarıyı susturuyor (sayı değişirse yine uyarıyor, bu da yeni ve istenmeyen bir çakışmayı yakalıyor). Elle yazılmış ayrıştırıcıda `if` için yaklaşık 8 satır: `kosul` okuma, deyimi ayrıştırma, `if (kabul(else))`. Çakışma düşünmeden çözülüyor.

**3** – ANTLR'nin ağacı bir **ayrıştırma ağacı**: her kural bir düğüm, her token (`;`, `(`, `)`) bir yaprak. AST'ye dönüştürmek, ziyaretçinin ya da ayrı bir geçişin işi. Ağaç S-ifadesi biçiminde yazılıyor, Ders 15.8'in 3. alıştırmasındaki gibi.

**4** – ANTLR'de ağaç kurmayı kapatıp (`parser.setBuildParseTree(false)`) değerleri gramere gömülü eylemlerle hesaplamak (ANTLR buna izin veriyor) adil bir karşılaştırma olur; ayrıca JVM'in başlama ve ısınma süresini ayırmak için aynı girdiyi aynı süreçte birkaç kez ayrıştırıp ilk turu saymamak gerekir. Bison sürümüne ağaç kurdurmak da adil bir karşılaştırma, ama farklı bir soruyu cevaplıyor: "ağaç gerektiğinde hangisi hızlı?". İkisi de anlamlı; bir derleyici her durumda bir AST kuruyor.

</details>

---

## Kaynaklar

- John R. Levine, *flex & bison*, O'Reilly, 2009.
- Stephen C. Johnson, "Yacc: Yet Another Compiler-Compiler", Bell Laboratories, 1975.
- Terence Parr, *The Definitive ANTLR 4 Reference*, Pragmatic Bookshelf, 2013.
- Terence Parr, Sam Harwell ve Kathleen Fisher, "Adaptive LL(*) Parsing: The Power of Dynamic Analysis", OOPSLA 2014.
- GCC 3.4 sürüm notları (yeni C++ ayrıştırıcısı) ve GCC 4.1 sürüm notları (yeni C ayrıştırıcısı).
- GNU Bison kılavuzu, "Shift/Reduce Conflicts" ve "%expect".

**Sıradaki ders:** Ad çözümleme. İç içe kapsamlar, Ders 8.16'daki sembol tablosu, gölgeleme ve tanımsız değişken hataları: semantik analizin ilk adımı.
