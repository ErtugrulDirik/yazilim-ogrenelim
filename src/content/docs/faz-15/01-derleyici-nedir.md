---
title: "15.1 Derleyici nedir"
description: "Faz 15'in haritası: bir derleyicinin aşamaları (lexer, parser, semantik analiz, ara temsil, optimizasyon, kod üretimi), her aşamanın girdisi ve çıktısı; bu fazda yazacağımız MiniC derleyicisinin 3269 satırlık on dört dosyası ve yedi aşamayı tek tek gösteren sürücüsü; altı satırlık bir programın token'ları, ağacı, tipli ağacı, bytecode'u ve çalışması; derleyici ve yorumlayıcı farkı ve aradaki yelpaze; bootstrap kavramı, T-diyagramları ve MiniC'nin kendi kaynağını neden henüz derleyemediği."
---

Faz 14'te dillerin matematiğini kurduk: düzenli diller ve DFA'lar, bağlamdan bağımsız gramerler ve yığınlı otomatlar, ve bir derleyicinin hangi soruları cevaplayıp hangilerini hiçbir zaman cevaplayamayacağı. Bu fazda o matematiği bir programa çeviriyoruz: C'nin bir alt kümesi olan **MiniC** için, hiçbir üretici araç kullanmadan, baştan sona elle yazılmış bir derleyici. Faz sonunda bu derleyici, Ders 2.13'teki sağlık hesaplayıcısını tek satırını değiştirmeden derleyip kendi sanal makinesinde çalıştırıyor olacak.

Bu ders fazın haritası. Bir derleyicinin hangi parçalardan oluştuğunu, her parçanın ne aldığını ve ne verdiğini, ve bu parçaların hangi derste yazılacağını göreceğiz.

---

## 1. Bir derleyici ne yapar

Bir **derleyici**, bir dilde yazılmış bir programı (kaynak), aynı anlama gelen başka bir dildeki programa (hedef) çeviren bir program. Clang, C'yi makine koduna çeviriyor (Ders 7.15). TypeScript derleyicisi TypeScript'i JavaScript'e, Java derleyicisi Java'yı JVM bytecode'una çeviriyor. Bu fazda MiniC'yi kendi tasarlayacağımız bir **bytecode**'a çevireceğiz, Faz 16'da bir ara temsile, Faz 18–20'de C'ye.

Çeviri, Faz 14'ün merdivenini (Ders 14.12) aşağıdan yukarı tırmanan bir dizi aşama:

| aşama | girdi | çıktı | Faz 14'teki karşılığı | MiniC'de |
|---|---|---|---|---|
| lexer (sözcük çözümleme) | karakterler | token'lar | DFA (Ders 14.2) | Ders 15.3–15.4 |
| parser (sözdizim çözümleme) | token'lar | soyut sözdizimi ağacı (AST) | PDA, CFG (Ders 14.7, 14.9) | Ders 15.6–15.11 |
| semantik analiz | AST | tipli AST | sembol tablosu, tip kuralları | Ders 15.13–15.18 |
| ara temsil (IR) | tipli AST | üç adresli kod, SSA | | Faz 16 |
| optimizasyon | IR | daha iyi IR | sağlam yaklaşık analizler (Ders 14.11) | Faz 16 |
| kod üretimi | IR | makine kodu / bytecode / C | | Ders 15.20, Faz 18–20 |

İlk üç aşamaya **ön yüz** (front end) deniyor: kaynak dile özgü, hedef makineden bağımsız. Son ikisi **arka yüz** (back end): hedefe özgü, kaynak dilden bağımsız. Ortadaki IR, ikisini ayıran sözleşme. LLVM'in başarısı tam olarak bu ayrımdan geliyor: Clang (C, C++), Rust, Swift ve Julia aynı LLVM IR'ını üretiyor ve aynı arka yüzü paylaşıyor. Faz 15, ön yüz.

Her aşamanın **görebildiği hatalar** farklı, ve Ders 14.12'de gördüğümüz gibi bu tesadüf değil:

- `3 @ 4`: lexer. `@` hiçbir token'ın başlangıcı değil.
- `x = (3 + ;`: parser. Token'lar doğru, ama gramere uymuyor.
- `x = y + 1;` (y bildirilmemiş): semantik analiz. Gramer açısından kusursuz.
- `x = 1 / (y - y);`: hiçbiri. Sıfıra bölme ancak çalışırken ortaya çıkıyor.

---

## 2. MiniC derleyicisi

Bu fazın sonunda elimizde olacak derleyici, on bir C dosyası ve üç başlık:

```
$ wc -l *.c *.h
     102 ast.c
     177 bellek.c
     299 bytecode.c
     122 hata.c
     346 lexer.c
      79 main.c
     640 parser.c
     796 sema.c
      90 tip.c
      79 vm.c
     224 yorumla.c
      39 bytecode.h
     181 minic.h
      95 vm_govde.h
    3269 total
```

| dosya | aşama | ders |
|---|---|---|
| `lexer.c` | karakterler → token'lar | 15.3, 15.4 |
| `hata.c` | satır/sütun, renkli hata mesajları | 15.5 |
| `parser.c` | token'lar → AST; Pratt ifade ayrıştırıcısı, hata kurtarma | 15.6, 15.7, 15.9, 15.10 |
| `ast.c` | düğümler ve ağaç yazdırma | 15.8 |
| `tip.c`, `sema.c` | sembol tablosu, tip denetimi, örtük dönüşümler, struct yerleşimi | 15.13, 15.15–15.17 |
| `bellek.c` | yorumlayıcı ve sanal makinenin ortak bellek modeli ve aritmetiği | 15.19 |
| `yorumla.c` | ağaç yürüyen yorumlayıcı | 15.19 |
| `bytecode.c`, `bytecode.h` | tipli AST → yığın makinesi bytecode'u | 15.20 |
| `vm.c`, `vm_govde.h` | sanal makine: `switch` ve hesaplanmış `goto` ile | 15.21 |
| `main.c` | sürücü | bu ders |

Sürücü, her aşamanın çıktısını bir bayrakla gösteriyor. Derleyiciyi bir öğrenme aracı yapan şey bu: her aşamanın ne ürettiğini görebiliyoruz.

```c
/* main.c: MiniC surucusu. Her asamanin ciktisi bir bayrakla gorulebilir. */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include "minic.h"

static void kullanim(void) {
    fprintf(stderr,
        "kullanim: minic [kip] dosya.c\n"
        "  -tokenler   lexer'in urettigi tokenler\n"
        "  -pratt      ifade ayristirmanin izi\n"
        "  -agac       ayristiricinin urettigi AST\n"
        "  -adlar      her adin hangi bildirime baglandigi\n"
        "  -yerlesim   struct duzenleri\n"
        "  -tipli      semantik analizden sonraki AST\n"
        "  -yorumla    agac yuruyen yorumlayiciyla calistir\n"
        "  -bc         bytecode'u yaz\n"
        "  (kipsiz)    bytecode'a derle ve sanal makinede calistir\n");
    exit(2);
}

static char *dosya_oku(const char *ad, int *boy) {
    FILE *f = fopen(ad, "rb");
    if (!f) { perror(ad); exit(2); }
    fseek(f, 0, SEEK_END); long n = ftell(f); fseek(f, 0, SEEK_SET);
    char *m = malloc(n + 1);
    if (fread(m, 1, n, f) != (size_t)n) { perror(ad); exit(2); }
    m[n] = 0; fclose(f);
    *boy = (int)n;
    return m;
}

int main(int argc, char **argv) {
    const char *kip = "", *ad = NULL;
    for (int j = 1; j < argc; j++) {
        if (!strcmp(argv[j], "-renkli")) renkli = true;
        else if (argv[j][0] == '-') kip = argv[j];
        else ad = argv[j];
    }
    if (!ad) kullanim();
    if (!renkli) renkli = isatty(2) && getenv("TERM") && strcmp(getenv("TERM"), "dumb");
    int boy;
    kaynak = (Kaynak){ ad, dosya_oku(ad, &boy), boy };

    int n;
    Token *t = tokenlere_ayir(&n);
    if (!strcmp(kip, "-tokenler")) {
        for (int j = 0; j < n; j++) {
            printf("%3d:%-3d %-8s", t[j].k.satir, t[j].k.sutun, TOKEN_ADLARI[t[j].tur]);
            if (t[j].tur == T_AD) printf(" %s", t[j].metin);
            if (t[j].tur == T_SAYI) printf(" %lld (%s)", (long long)t[j].deger,
                                           t[j].sayi_turu == S_INT ? "int" : t[j].sayi_turu == S_UNSIGNED ? "unsigned" : "long");
            if (t[j].tur == T_DIZGI) printf(" %d bayt", t[j].uzunluk);
            printf("\n");
        }
        return hata_sayisi != 0;
    }
    iz_pratt = !strcmp(kip, "-pratt");
    Dugum *program = ayristir(t, n);
    if (!strcmp(kip, "-agac")) { agac_yaz(program, false); return hata_sayisi != 0; }
    if (iz_pratt || hata_sayisi) return hata_sayisi != 0;

    iz_adlar = !strcmp(kip, "-adlar");
    iz_yerlesim = !strcmp(kip, "-yerlesim");
    anlamlandir(program);
    if (!strcmp(kip, "-tipli")) agac_yaz(program, true);
    if (hata_sayisi) {
        fprintf(stderr, "%d hata uretildi.\n", hata_sayisi);
        return 1;
    }
    if (!strcmp(kip, "-tipli") || iz_adlar || iz_yerlesim) return 0;
    if (!strcmp(kip, "-yorumla")) { int r = yorumla(program); fflush(stdout); return r; }
    Kod *kod = bytecode_uret(program);
    if (!strncmp(kip, "-bc", 3)) { bytecode_yaz(kod, kip[3] == '=' ? kip + 4 : NULL); return 0; }
    int r = vm_calistir(kod);
    fflush(stdout);
    return r;
}
```

---

## 3. Bir programın yolculuğu

Altı satırlık bir program:

```c
#include <stdio.h>
int kare(int x) { return x * x; }
int main(void) {
    int t = 0;
    for (int i = 1; i <= 3; i++) t += kare(i);
    printf("%d\n", t);
    return 0;
}
```

**1. Lexer**, karakterleri token'lara ayırıyor. Boşluklar ve yorumlar burada kayboluyor; her token türünü, konumunu (satır:sütun) ve değerini taşıyor. Programın 56 token'ından (ve dosya sonu işaretinden) ilk 20'si:

```
$ ./minic -tokenler ornekler/kare.c
  2:1   int     
  2:5   AD       kare
  2:9   (       
  2:10  int     
  2:14  AD       x
  2:15  )       
  2:17  {       
  2:19  return  
  2:26  AD       x
  2:28  *       
  2:30  AD       x
  2:31  ;       
  2:33  }       
  3:1   int     
  3:5   AD       main
  3:9   (       
  3:10  void    
  3:14  )       
  3:16  {       
  4:5   int     
...
```

`#include` satırı yok: MiniC'nin küçük ön işlemcisi onu atlıyor (Ders 15.4).

**2. Parser**, token'lardan programın yapısını, bir **soyut sözdizimi ağacını** kuruyor. Parantezler, noktalı virgüller ve süslü parantezler ağaçta yok: onların işi yapıyı belirtmekti, yapı artık ağacın şeklinde.

```
$ ./minic -agac ornekler/kare.c
FONKSIYON kare 'int (int)'
`-BLOK
  `-DON
    `-IKILI *
      |-AD x
      `-AD x
FONKSIYON main 'int (void)'
`-BLOK
  |-YEREL t 'int'
  | `-SAYI 0
  |-ICIN
  | |-BLOK
  | | `-YEREL i 'int'
  | |   `-SAYI 1
  | |-IKILI <=
  | | |-AD i
  | | `-SAYI 3
  | |-SONEK ++
  | | `-AD i
  | `-IFADE
  |   `-BILESIK +
  |     |-AD t
  |     `-CAGRI kare
  |       `-AD i
  |-IFADE
  | `-CAGRI printf
  |   |-DIZGI "%d\n"
  |   `-AD t
  `-DON
    `-SAYI 0
```

**3. Semantik analiz**, her adı bildirimine bağlıyor (`-> 2:14`: 2. satırın 14. sütunundaki bildirim), her ifadenin tipini buluyor, her yerel değişkene yığın çerçevesinde bir yer veriyor (`[cerceve+8]`), ve C'nin örtük işlemlerini ağaca açıkça yazıyor: bir değişkenin değerini okumak `YUKLE`, `t += kare(i)` ise "`t`'nin adresine, eski değeriyle toplamını yaz".

```
$ ./minic -tipli ornekler/kare.c
FONKSIYON kare 'int (int)' [cerceve 16 bayt]
`-BLOK
  `-DON
    `-IKILI * 'int'
      |-YUKLE 'int'
      | `-AD x 'int' -> 2:14 [cerceve+0]
      `-YUKLE 'int'
        `-AD x 'int' -> 2:14 [cerceve+0]
FONKSIYON main 'int (void)' [cerceve 16 bayt]
`-BLOK
  |-YEREL t 'int' [cerceve+0]
  | `-ATAMA 'int'
  |   |-AD t 'int' -> 4:9 [cerceve+0]
  |   `-SAYI 0 'int'
  |-ICIN
  | |-BLOK
  | | `-YEREL i 'int' [cerceve+4]
  | |   `-ATAMA 'int'
  | |     |-AD i 'int' -> 5:14 [cerceve+4]
  | |     `-SAYI 1 'int'
  | |-IKILI <= 'int'
  | | |-YUKLE 'int'
  | | | `-AD i 'int' -> 5:14 [cerceve+4]
  | | `-SAYI 3 'int'
  | |-SONEK ++ 'int'
  | | `-AD i 'int' -> 5:14 [cerceve+4]
  | `-IFADE
  |   `-BILESIK + 'int'
  |     |-AD t 'int' -> 4:9 [cerceve+0]
  |     `-CAGRI kare 'int'
  |       `-YUKLE 'int'
  |         `-AD i 'int' -> 5:14 [cerceve+4]
  |-IFADE
  | `-CAGRI printf 'int'
  |   |-CURUME 'char *'
  |   | `-DIZGI "%d\n" 'char[4]'
  |   `-YUKLE 'int'
  |     `-AD t 'int' -> 4:9 [cerceve+0]
  `-DON
    `-SAYI 0 'int'
```

**4. Kod üretimi**, tipli ağacı düz bir komut listesine çeviriyor. Bizim hedefimiz bir **yığın makinesi**: her komut bir yığından değer alıp yığına sonuç koyuyor (Ders 15.20).

```
$ ./minic -bc ornekler/kare.c
kare:  (cerceve 16 bayt)
     0  YEREL_ADR    0
     2  OKU4
     3  YEREL_ADR    0
     5  OKU4
     6  CARP
     7  KES4
     8  DON
     9  SABIT        0
    11  DON
main:  (cerceve 16 bayt)
    12  YEREL_ADR    0
    14  SABIT        0
    16  YAZ4
    17  POP
    18  YEREL_ADR    4
    20  SABIT        1
    22  YAZ4
    23  POP
    24  YEREL_ADR    4
    26  OKU4
    27  SABIT        3
    29  KE
    30  ATLA_SIFIRSA 54
    32  YEREL_ADR    0
    34  DUP
    35  OKU4
    36  YEREL_ADR    4
    38  OKU4
    39  CAGIR        0 1    ; kare
    42  TOPLA
    43  KES4
    44  YAZ4
    45  POP
    46  YEREL_ADR    4
    48  SONEK        4 1
    51  POP
    52  ATLA         24
    54  SABIT        4096
    56  YEREL_ADR    0
    58  OKU4
    59  YERLESIK     0 2    ; printf
    62  POP
    63  SABIT        0
    65  DON
    66  SABIT        0
    68  DON
```

**5. Çalıştırma**: sanal makine bu komutları yürütüyor. Aynı program, ağaç yürüyen yorumlayıcıyla da çalıştırılabiliyor.

```
$ ./minic ornekler/kare.c
14
$ ./minic -yorumla ornekler/kare.c
14
```

$1^2 + 2^2 + 3^2 = 14$.

---

## 4. Derleyici ve yorumlayıcı

Yukarıdaki son iki komut aynı sonucu iki farklı yoldan veriyor:

- **Yorumlayıcı** (`-yorumla`), programı başka bir şeye çevirmeden **çalıştırıyor**: tipli ağacın düğümlerini dolaşıp her düğümün anlamını o anda hesaplıyor (Ders 15.19).
- **Derleyici** (bytecode'a çeviren kısım), programı başka bir programa **çeviriyor**, ve çalıştırmayı başka birine (sanal makineye ya da işlemciye) bırakıyor.

Gerçek sistemler bu iki uç arasında bir yelpazede duruyor:

| sistem | ne yapıyor |
|---|---|
| eski BASIC yorumlayıcıları | her satırı her çalıştırmada yeniden ayrıştırıyor |
| Ders 14.10'daki TM simülatörü, `-yorumla` | bir kez ayrıştırıyor, ağacı yorumluyor |
| CPython, Lua, MiniC'nin sanal makinesi | bytecode'a derleyip bytecode'u yorumluyor |
| JVM, V8, LuaJIT | bytecode'u yorumluyor, sık çalışan kısımları çalışırken makine koduna derliyor (JIT, Ders 10.8) |
| Clang, GCC, rustc | önceden (ahead-of-time) makine koduna derliyor |

Yelpazenin sağına gittikçe programlar hızlanıyor, derleyici karmaşıklaşıyor. Ders 15.21'de bu farkı ölçeceğiz: aynı `fib(35)` ağaç yorumlayıcısında 1,3 saniye, bytecode sanal makinesinde 0,4 saniye, Clang'ın `-O2` ile ürettiği makine kodunda 0,03 saniye sürüyor.

---

## 5. Bootstrap

Clang C++ ile yazılmış, ve Clang ile derleniyor. GCC C++ ile yazılmış, ve GCC ile derleniyor. Rust derleyicisi Rust ile yazılmış. Bir derleyicinin kendi diliyle yazılmasına **kendi kendini barındırma** (self-hosting), onu ilk kez derlemek için gereken sürece **bootstrap** deniyor. (Ad, "kendi çizme bağcığından tutup kendini kaldırmak" deyiminden geliyor.)

Tavuk-yumurta sorunu belli: ilk Rust derleyicisini derlemek için bir Rust derleyicisi yoktu. Çözüm her zaman aynı:

1. Derleyicinin ilk sürümünü **başka bir dilde** yaz. İlk Rust derleyicisi OCaml'la yazıldı; ilk C derleyicisi, B'nin bir uzantısıyla.
2. Bu ilk derleyiciyle, kendi dilinde yazılmış ikinci sürümü derle.
3. İkinci sürümü kendisiyle bir kez daha derle. Ortaya çıkan üçüncü ikili, ikinciyle **aynı** olmalı (GCC'nin "3 aşamalı bootstrap"ı bunu her derlemede bayt bayt karşılaştırıyor). Değilse derleyicide bir hata var.

Bu süreç **T-diyagramlarıyla** çiziliyor: bir T'nin sol kolu kaynak dil, sağ kolu hedef dil, ayağı derleyicinin yazıldığı dil.

```
   MiniC ──── bytecode          MiniC ──── bytecode
        │ C │            →            │ MiniC │
        └───┘                         └───────┘
   bu fazdaki derleyici          kendi kendini barindiran surum
```

MiniC derleyicisi kendi kaynağını henüz derleyemiyor:

```
$ ./minic lexer.c
lexer.c:7:1: hata: bir tip bekleniyordu, 'const' geldi
    7 | const char *TOKEN_ADLARI[T_TUR_SAYISI] = {
      | ^~~~~
lexer.c:7:26: hata: dizi boyutu bir tamsayi sabiti olmali
    7 | const char *TOKEN_ADLARI[T_TUR_SAYISI] = {
      |                          ^~~~~~~~~~~~
...
```

Eksik olanlar `const`, `bool`, `typedef`, `enum`, işlev göstericileri, `static` yerel değişkenler, `va_list`, ve bir standart kütüphane. Alıştırma 4'te bu listenin ne kadar uzun olduğunu ve neden her birinin derleyicinin bir aşamasını büyüttüğünü tartışacağız. Ken Thompson'ın 1984 Turing Ödülü konuşması "Reflections on Trusting Trust", bootstrap'ın karanlık bir yüzünü gösteriyor: kendi kendini derleyen bir derleyiciye, **kaynak kodunda hiç görünmeyen** bir arka kapı yerleştirmek mümkün.

---

## Alıştırmalar

**1** – `ornekler/kare.c`'deki `t += kare(i)` satırını `t = t + kare(i)` yap ve `-tipli` ile `-bc` çıktılarını karşılaştır. Ağaçta ve bytecode'da ne değişti? İki yazılış C'de her zaman aynı anlama mı geliyor? (İpucu: `a[f()] += 1` ile `a[f()] = a[f()] + 1`.)

**2** – Aşağıdaki hataların her birini hangi aşama yakalar? Her biri için MiniC'de bir program yazıp `./minic` ile dene. (a) `int 3x = 5;` (b) `int x = 5` (noktalı virgül yok) (c) `int *p = 5;` (d) `int a[3]; a[5] = 1;` (e) `return;` (int döndüren bir fonksiyonda).

**3** – Python bir "yorumlayıcı" olarak bilinir, ama `python3 -m dis` ile bir fonksiyonun bytecode'unu görebilirsin. CPython yelpazenin neresinde? Bir Python programını ikinci kez çalıştırmak neden ilkinden biraz daha hızlı başlar? (İpucu: `__pycache__`.)

**4** – MiniC'nin kendi kaynağını derleyebilmesi için eksik olan özelliklerden üçünü seç (örneğin `typedef`, `enum`, işlev göstericileri) ve her birinin derleyicinin **hangi aşamalarını** değiştireceğini yaz. Hangisi lexer'ı, hangisi parser'ı, hangisi tip denetimini ve hangisi sanal makineyi etkiliyor?

<details>
<summary>Cevaplar</summary>

**1** – `t = t + kare(i)`'de ağaç bir `ATAMA`, sağ tarafında `IKILI +` ve `YUKLE t` var; `t += kare(i)`'de tek bir `BILESIK +` düğümü var. Bytecode'da bileşik atama `t`'nin adresini bir kez hesaplıyor (`YEREL_ADR`, `DUP`, `OKU4`), uzun yazılış iki kez (`YEREL_ADR` iki kere). `t` basit bir değişken olduğu için sonuç aynı. Ama `a[f()] += 1`'de `f` **bir kez**, `a[f()] = a[f()] + 1`'de **iki kez** çağrılıyor; `f`'nin bir yan etkisi varsa ya da her seferinde farklı bir değer döndürüyorsa iki yazılışın anlamı farklı. C standardı bileşik atamayı "sol taraf bir kez değerlendirilir" diye tanımlıyor, ve bizim `BILESIK` düğümümüz tam olarak bunu yapıyor.

**2** – (a) Lexer: `3x` bir sayı sabiti ile geçersiz bir sonek (`gecersiz sayi soneki 'x'`, Ders 15.4). (b) Parser: `';' bekleniyordu`. (c) Semantik analiz: tamsayıdan işaretçiye örtük dönüşüm yok. (d) Hiçbiri derleme sırasında: `a[5]` sözdizimsel ve tip açısından doğru; MiniC'nin sanal makinesi de onu yakalamıyor, çünkü `a[5]` hâlâ MiniC'nin belleğinin içinde (yığın çerçevesinin bir sonraki baytları). Clang `-Warray-bounds` ile **bu** örneği yakalıyor, çünkü indis sabit; indis bir değişken olunca Ders 14.11'in sınırına çarpıyor. (e) Semantik analiz: `'f' bir deger dondurmeli`.

**3** – CPython bytecode'a derleyip bytecode'u yorumluyor: MiniC'nin sanal makinesiyle aynı yerde. Bir modülün bytecode'u `__pycache__/*.pyc` dosyalarına yazılıyor; ikinci çalıştırmada kaynak değişmediyse lexer, parser ve derleyici atlanıyor ve doğrudan bytecode yükleniyor.

**4** – Örnekler: `typedef` parser'ı etkiliyor (bir adın tip mi değişken mi olduğu ancak sembol tablosuna bakarak bilinir, Ders 14.12'deki "lexer hilesi") ve sembol tablosunu (tip adları da bir kapsamda yaşıyor); tip sistemi değişmiyor, çünkü `typedef` yeni bir tip yaratmıyor, bir takma ad veriyor. `enum` lexer'ı değiştirmiyor; parser'a yeni bir bildirim biçimi, sembol tablosuna sabit adları ekliyor, tip denetimi onları `int` sayıyor; sanal makine değişmiyor. İşlev göstericileri her şeyi değiştiriyor: parser'da parantezli bildiriciler (`int (*f)(int)`, Ders 15.9), tip sisteminde işlev tipine işaretçi ve örtük "fonksiyon → işaretçi" çürümesi, sanal makinede adresi çalışma sırasında belli olan bir çağrı komutu (`CAGIR` şu an fonksiyon numarasını derleme sırasında biliyor).

</details>

---

## Kaynaklar

- Alfred V. Aho, Monica S. Lam, Ravi Sethi ve Jeffrey D. Ullman, *Compilers: Principles, Techniques, and Tools* (2. baskı, "Dragon Book"), Bölüm 1 ve 2.
- Robert Nystrom, *Crafting Interpreters*, Genever Benning, 2021 (craftinginterpreters.com), Bölüm 2 ("A Map of the Territory").
- Ken Thompson, "Reflections on Trusting Trust", *Communications of the ACM*, 27(8), 1984.
- Chris Lattner, "LLVM", *The Architecture of Open Source Applications*, Cilt 1, 2012.

**Sıradaki ders:** MiniC dil tanımı. Dilin EBNF grameri, anlamsal kuralları, ve derleyicinin her sürümünü Clang'ın çıktısıyla karşılaştıran test düzeni.
