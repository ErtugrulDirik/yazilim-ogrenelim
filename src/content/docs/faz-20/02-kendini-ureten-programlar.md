---
title: "20.2 Kendini üreten programlar"
description: "Kendi kaynak metnini yazdıran 176 baytlık bir C programı (quine) ve neden 'kaynağı bir dosyadan okumak' sayılmadığı; quine'ın iki parçası: bir veri olarak kendi tarifi ve o tarifi iki kez kullanan kod; Kleene'nin özyineleme teoremi ve yapıcı ispatının bir kod üreticisi olarak yazılması: herhangi bir govde(kendi, ...) fonksiyonunu kendi tam kaynağıyla çağıran program üreten 50 satırlık kleene; quine, kendi boyunu ve özetini bilen program (2398 bayt, wc ile aynı) ve her nesilde sayacını artıran program; durma probleminin ispatında kendine referans; λ-calculus'taki Y birleştiricisi ve sabit nokta teoremleriyle bağlantı."
---

Ders 20.1'de bir program başka bir programın metnini üretti. En uç durum, bir programın **kendi** metnini üretmesi. Bu bir bulmaca gibi görünüyor: programın içine kendi metnini koymak istesek, o metin programın içinde de bulunmak zorunda; o da kendi metnini içermeli... Sonsuz bir iç içelik. Yine de bu mümkün ve mümkün olmasının nedeni, bütün meta programlamanın dayandığı bir teorem: Kleene'nin **özyineleme teoremi** (1938). Bu ders teoremi bir bulmaca olarak değil, bir **kod üretme tekniği** olarak ele alıyor; Ders 20.18'deki önyükleme ve Ders 20.6'daki Futamura projeksiyonları aynı fikrin başka yüzleri.

---

## 1. Bir quine

Kendi kaynak metnini yazdıran programa, Hofstadter'in *Gödel, Escher, Bach*'ında (1979) filozof W. V. O. Quine'ın adıyla **quine** deniyor. Kural: program girdi okumuyor; kendi dosyasını açmak da yasak (o bir hile, kendine referans değil, işletim sistemine referans). C'de:

```c
#include <stdio.h>
int main(void){const char*s="#include <stdio.h>%cint main(void){const char*s=%c%s%c;printf(s,10,34,s,34,10);return 0;}%c";printf(s,10,34,s,34,10);return 0;}
```

```text
$ cc -std=c11 -Wall -o q q.c && ./q > q2.c && diff q.c q2.c && echo AYNI
AYNI
$ wc -c q.c
     176 q.c
```

Nasıl çalışıyor? Program iki parçadan oluşuyor:

- **Veri:** `s` dizgisi. Programın bir **tarifi**: kendisi hariç bütün metin, kendi yerinde bir `%s` deliğiyle.
- **Kod:** `printf(s, 10, 34, s, 34, 10)`. Tarifi **iki kez** kullanıyor: bir kez **biçim** olarak (programın iskeleti olarak yazdırılıyor), bir kez **veri** olarak (`%s` deliğine, kendi yerine konuyor).

`10` ve `34`, satır sonu ve çift tırnağın ASCII kodları (Ders 0.2): dizginin içine `"` ya da `\n` yazmak bir kaçış gerektirirdi, kaçış da kendi kaçışını gerektirirdi (Ders 20.1'deki ters bölü patlaması). `%c` ile karakteri sayı olarak vermek bu sonsuz geri gidişi kesiyor.

Bütün quine'ların özü bu ikinci madde: **aynı metni hem kod hem veri olarak kullanmak**. Sonsuz iç içelik oluşmuyor, çünkü program kendi metnini **içermiyor**; kendi metnini **hesaplıyor**. Tarif yalnızca bir kez var; ikinci kopya çalışma anında, tarifin kendisine uygulanmasıyla üretiliyor.

## 2. Kleene'nin özyineleme teoremi

Quine bir merak konusu olarak kalabilirdi. Kleene'nin teoremi onun bir **genelleme** olduğunu söylüyor: bir program yalnızca kendi metnini yazdırmakla kalmaz, kendi metniyle **her şeyi** yapabilir.

**Teorem (Kleene, 1938).** İki girdili her program *t* için öyle bir program *e* vardır ki her *y* için

$$
⟦e⟧(y) = ⟦t⟧(e, y).
$$

Yani *t* "bir program metni ve bir girdi alıp bir şey yapan" herhangi bir programsa, *e* aynı şeyi **kendi metni** üzerinde yapan bir program. Quine, *t*'nin ilk girdisini yazdırıp ikincisini yok saydığı özel durum: ⟦*e*⟧(*y*) = *e*.

İspat yapıcı: *e*'yi *t*'den **kuran** bir yöntem veriyor. Bu yöntem bir kod üreticisi; yazalım. Girdi, şu imzayı tanımlayan bir C dosyası (teoremdeki *t*):

```c
int govde(const char *kendi, int argc, char **argv);
```

Çıktı, `govde`'yi **kendi tam kaynak metniyle** çağıran bir C programı (teoremdeki *e*):

```c
/* kleene.c: Kleene ozyineleme teoreminin yapici ispati, bir kod uretici olarak (Ders 20.2).
   Girdi: "int govde(const char *kendi, int argc, char **argv)" fonksiyonunu tanimlayan bir C dosyasi.
   Cikti: govde'yi, kendi = <ciktinin TAM kaynak metni> ile cagiran bir C programi.
   Yapi: ilk satir  static const char V[] = "<B'nin kacislanmis hali>";
         ardindan   B = govde dosyasi + asagidaki BASLAT metni.
   BASLAT, V'den ilk satiri ve B'yi yeniden kurar: kendi = "static ... = \"" + kacis(V) + "\";\n" + V. */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static const char *BASLAT =
    "\n/* ---- kleene tarafindan eklendi: kendi kaynagini kur, govde'yi cagir ---- */\n"
    "#include <stdlib.h>\n"
    "#include <string.h>\n"
    "static char *kendini_kur(void) {\n"
    "    size_t n = strlen(V), k = 0;\n"
    "    char *s = malloc(64 + 4 * n);\n"
    "    k += (size_t)sprintf(s, \"static const char V[] = \\\"\");\n"
    "    for (size_t i = 0; i < n; i++) {\n"
    "        char c = V[i];\n"
    "        if (c == '\\\\' || c == '\"') { s[k++] = '\\\\'; s[k++] = c; }\n"
    "        else if (c == '\\n') { s[k++] = '\\\\'; s[k++] = 'n'; }\n"
    "        else s[k++] = c;\n"
    "    }\n"
    "    k += (size_t)sprintf(s + k, \"\\\";\\n\");\n"
    "    memcpy(s + k, V, n + 1);\n"
    "    return s;\n"
    "}\n"
    "int main(int argc, char **argv) { return govde(kendini_kur(), argc, argv); }\n";

static void kacisla(const char *b) {
    for (; *b; b++) {
        if (*b == '\\' || *b == '"') { putchar('\\'); putchar(*b); }
        else if (*b == '\n') fputs("\\n", stdout);
        else putchar(*b);
    }
}

int main(int argc, char **argv) {
    if (argc != 2) { fprintf(stderr, "kullanim: kleene govde.c > program.c\n"); return 2; }
    FILE *f = fopen(argv[1], "rb");
    if (!f) { perror(argv[1]); return 1; }
    static char govde[1 << 20];
    size_t n = fread(govde, 1, sizeof govde - 1, f);
    fclose(f);
    govde[n] = 0;
    char *B = malloc(n + strlen(BASLAT) + 1);
    strcpy(B, govde); strcat(B, BASLAT);
    fputs("static const char V[] = \"", stdout);
    kacisla(B);
    fputs("\";\n", stdout);
    fputs(B, stdout);
    return 0;
}
```

Üretilen programın şekli:

```text
static const char V[] = "<B, kaçışlanmış>";     ← tarif (veri)
<B>                                               ← govde + kendini_kur + main (kod)
```

`B`, kullanıcının `govde`'si ile `kleene`'nin eklediği `kendini_kur` ve `main`'den oluşuyor. `kendini_kur`, programın metnini **iki parçadan** yeniden kuruyor: ilk satır (`static const char V[] = "` + `V`'nin kaçışlanmış hali + `";`) ve geri kalan her şey (`V`'nin kendisi). Bu, quine'daki "tarifi iki kez kullan" fikrinin aynısı; yalnızca `printf` hilesi yerine açık bir kaçışlama döngüsüyle.

`BASLAT`'ın neden bu kadar okunaksız olduğunu Ders 20.1'den biliyoruz: `kleene` seviye 1, `BASLAT` ise üretilen programın (seviye 0) içinde **çalışacak** ve bir başka dizgiyi (seviye −1, kendi tarifi) **kaçışlayacak** kod. Üç seviye tek bir dosyada; `'\\\\'` dört ters bölüyle tek bir ters bölüyü temsil ediyor.

### Teoremin üç uygulaması

**Quine.** `govde` kendi metnini yazdırıyor:

```c
/* yansit.c: govde. Kendi kaynagini oldugu gibi yazdir: bir quine. */
#include <stdio.h>
int govde(const char *kendi, int argc, char **argv) {
    (void)argc; (void)argv;
    fputs(kendi, stdout);
    return 0;
}
```

```text
$ ./kleene yansit.c > quine.c && cc -std=c11 -Wall -O2 -o quine quine.c
$ ./quine > quine2.c && diff quine.c quine2.c && echo "quine: AYNI"
quine: AYNI
```

**Kendini ölçen program.** `govde` kendi metninin boyunu, satır sayısını ve bir özetini (Ders 8'deki FNV-1a) hesaplıyor:

```c
/* olc.c: govde. Kendi kaynaginin boyunu, satir sayisini ve FNV-1a ozetini yazdir. */
#include <stdint.h>
#include <stdio.h>
int govde(const char *kendi, int argc, char **argv) {
    (void)argc; (void)argv;
    uint64_t h = 0xcbf29ce484222325ull; long bayt = 0, satir = 0;
    for (const char *p = kendi; *p; p++) { h = (h ^ (unsigned char)*p) * 0x100000001b3ull; bayt++; satir += *p == '\n'; }
    printf("%ld bayt, %ld satir, fnv1a %016llx\n", bayt, satir, (unsigned long long)h);
    return 0;
}
```

```text
$ ./kleene olc.c > olcen.c && cc -O2 -o olcen olcen.c
$ ./olcen
2398 bayt, 30 satir, fnv1a ef9dc38e1e296c76
$ ./fnv olcen.c
2398 bayt, 30 satir, fnv1a ef9dc38e1e296c76
```

Program, dosyasını açmadan, derlendiği kaynağın özetini biliyor; dışarıdan hesaplanan özetle aynı. Kendi metni üzerinde **herhangi bir** hesap yapabildiğini göstermek için özet bilerek seçildi: metnin tek bir baytı yanlış kurulsa özet tutmazdı.

**Her nesilde değişen program.** `govde` kendi metnini, içindeki bir sayıyı bir artırarak yazdırıyor:

```c
/* nesil.c: govde. Kendi kaynagini, nesil sayisi bir artmis olarak yazdir. */
#include <ctype.h>
#include <stdio.h>
#include <string.h>
#define NESIL 1
int govde(const char *kendi, int argc, char **argv) {
    (void)argc; (void)argv;
    const char *anahtar = "#define NESIL ";
    size_t k = strlen(anahtar);
    for (const char *p = kendi; *p; ) {
        if (!strncmp(p, anahtar, k) && isdigit((unsigned char)p[k])) {
            fputs(anahtar, stdout);
            printf("%d", NESIL + 1);
            p += k; while (isdigit((unsigned char)*p)) p++;
        } else putchar(*p++);
    }
    fprintf(stderr, "ben %d. nesilim\n", NESIL);
    return 0;
}
```

```text
$ ./kleene nesil.c > n1.c && cc -O2 -o n1 n1.c && ./n1 > n2.c
ben 1. nesilim
$ cc -O2 -o n2 n2.c && ./n2 > n3.c
ben 2. nesilim
$ cc -O2 -o n3 n3.c && ./n3 > n4.c
ben 3. nesilim
$ diff n1.c n2.c | cut -c1-60
1c1
< static const char V[] = "/* nesil.c: govde. Kendi kaynagini, n
---
> static const char V[] = "/* nesil.c: govde. Kendi kaynagini, n
6c6
< #define NESIL 1
---
> #define NESIL 2
```

İki nesil arasındaki fark iki satır: tarifteki `NESIL 1` ve koddaki `NESIL 1`. Değiştirme her ikisini birden yakalıyor, çünkü tarif kodun birebir kopyası; ikisi tutarlı kaldıkça her nesil bir sonrakini doğru üretiyor. Arama anahtarının kendisi (`"#define NESIL "`) bir rakamla devam etmediği için değişmiyor; bu küçük ayrıntıyı atlamak, ikinci nesilde bozulan bir program verirdi. Kendini değiştiren programlar, değişikliğin kendi değiştirme kodunu bozmamasına dikkat etmek zorunda: Ders 20.18'de kendi tanımını derleyen tezgâhın karşılaşacağı sorun bu.

## 3. Kendine referans neden önemli?

**Durma problemi.** Ders 14.11'de durma probleminin kararsızlığını köşegen yöntemiyle kanıtladık. Özyineleme teoremiyle kanıt bir satıra iniyor. Bir `durur(p, x)` karar programı olduğunu varsayalım ve teoremi şu *t*'ye uygulayalım:

```c
int govde(const char *kendi, int argc, char **argv) {
    if (durur(kendi, argv[1])) for (;;) ;   /* "durur" diyorsan dönerim */
    return 0;                                /* "durmaz" diyorsan dururum */
}
```

`kleene`'nin ürettiği *e*, kendi metnini `durur`'a soruyor ve cevabın tersini yapıyor; `durur` *e* hakkında yanılmak zorunda. Köşegen, "programlar listesinin *i*. elemanı" ile kuruluyordu; burada liste yok, program kendisine doğrudan başvuruyor. Rice teoremi (programların her önemsiz anlamsal özelliği kararsızdır) de aynı kalıpla kanıtlanıyor.

**Özyinelemenin kaynağı.** C'de bir fonksiyon kendi adını çağırabiliyor; bu bir dil özelliği. Ama Ders 17.3'teki saf λ-calculus'ta ad yok; özyineleme **Y birleştiricisiyle** elde ediliyordu:

$$
Y = \lambda f.\,(\lambda x.\, f\,(x\,x))\,(\lambda x.\, f\,(x\,x))
$$

Quine'la aynı yapı: `λx. f (x x)` bir **tarif**, kendine uygulanınca (`x x`) kendi kopyasını üretiyor; `Y f`, *f*'nin bir sabit noktası: *Y f* = *f* (*Y f*). Kleene'nin teoremi de bir sabit nokta teoremi: programlar üzerinde hesaplanabilir her *f* dönüşümü için ⟦*e*⟧ = ⟦*f*(*e*)⟧ olan bir *e* var (teoremin bu biçimi Rogers'ın). Faz 6'daki Knaster–Tarski sabit noktası (kafeslerde monoton fonksiyonlar) ve Faz 17'deki gösterimsel semantiğin özyinelemeli tanımları aynı ailenin üyeleri; buradaki sabit nokta ise **metin** düzeyinde.

**Bu fazda.** Kendine referans fazın üç yerinde yeniden çıkacak:

- **Ders 20.6:** Futamura'nın üçüncü projeksiyonu, özelleştiricinin **kendisine** uygulanması: ⟦mix⟧(mix, mix). Bir programın kendi metnini girdi olarak alması, quine'la aynı tür bir öz-uygulama.
- **Ders 20.18:** önyüklemede tezgâh kendi tanımını derliyor ve çıktı, onu üreten programla **aynı** oluyor; bir quine'ın derleyici boyutundaki hali. Sabit noktaya ulaşmak, "ikinci nesil = üçüncü nesil" testiyle sınanıyor; `nesil` programı bunun küçük modeli.
- **Ders 20.18'deki güven sorusu:** Ken Thompson'ın 1984 Turing ödülü konuşması "Reflections on Trusting Trust", kendi kaynağını bilen bir derleyicinin kendi arka kapısını kaynak kodda iz bırakmadan sonraki nesillere taşıyabileceğini gösteriyor. Tekniği tam olarak bu derstekiler: `nesil.c`'nin sayacı yerine bir arka kapı.

---

## Alıştırmalar

**1** – Quine'daki `printf(s,10,34,s,34,10)` çağrısında beş argüman var. Hangisi hangi `%c` ya da `%s`'e karşılık geliyor? `s`'nin içine `"` yerine `%c` ile `34` koymasaydık ne olurdu?

**2** – `kleene`'nin ürettiği programın ilk satırı `static const char V[] = ...`. `govde.c`'de `V` adında bir global tanımlansaydı ne olurdu? Bu sorunu Ders 18.9'daki hangi teknikle çözerdin?

**3** – `nesil.c`'yi, her nesilde bir öncekinin kaynağının **özetini** de taşıyacak şekilde değiştir (her nesil, atasının özetini bir sabit olarak içeriyor). Bir nesil zinciri boyunca bir "soy kaydı" böyle tutulabilir mi?

**4** – Bir programın kendi kaynağını bilmesi ile kendi **makine kodunu** bilmesi arasındaki fark ne? `olcen` derlendiği ikili dosyanın özetini hesaplayabilir mi?

<details>
<summary>Cevaplar</summary>

**1** – Biçim dizgisindeki deliklerin sırası: `%c` (başlıktan sonraki satır sonu, 10), `%c` (açılış tırnağı, 34), `%s` (`s`'nin kendisi), `%c` (kapanış tırnağı, 34), `%c` (sondaki satır sonu, 10). Tırnağı doğrudan yazsaydık dizgi içinde `\"` gerekirdi; o zaman `s` yazdırılırken `\"` değil `"` basılırdı ve çıktı kaynakla aynı olmazdı. Kaçışı bir seviye yukarıda doğru yazmak, `s`'nin iki rolünü (biçim ve veri) birbirinden farklılaştırırdı.

**2** – Çift tanım hatası: üretilen programda iki `V` olurdu. Çözüm, üreticinin kendi adlarını kullanıcının ad alanından ayırması: `V` yerine `kleene__V` gibi bir önek ya da ad çakışmasını denetleyip yeni bir ad seçmek (gensym). Hijyen sorunu her seviyede yeniden çıkar: `kendini_kur` ve `main` de aynı riski taşıyor.

**3** – Evet. `govde` çalışırken kendi metninin özetini hesaplar ve çıktısına `#define ATA 0x...` satırını bu özetle yazar (ve kendi `#define NESIL`'ini artırır). Her nesil, atasının özetini taşır; ama ataya ulaşmanın yolu yoktur, yalnızca iddia edilen özet vardır. Gerçek bir soy kaydı için özetlerin bir zincir oluşturması (her nesil atasının **tüm** zincirinin özetini taşır) gerekir: bir Merkle zinciri.

**4** – Kaynak metin, programın içine veri olarak konabilen sonlu bir dizgi ve teorem onun için geçerli. Makine kodu ise derleyicinin, bağlayıcının ve seçeneklerin bir sonucu; program onu kaynaktan bilemez (derleyiciyi kendi içinde çalıştırmadıkça). Çalışma anında kendi bellekteki kodunu okumak mümkün (Faz 10'daki `/proc/self/exe` ya da kod bölütünü okumak), ama bu "dosyayı okuma" hilesine denk; teoremin söylediği türden bir kendine referans değil.

</details>

---

## Kaynaklar

- Stephen C. Kleene, "On Notation for Ordinal Numbers", *Journal of Symbolic Logic* 3(4), 1938.
- Hartley Rogers Jr., *Theory of Recursive Functions and Effective Computability*, McGraw-Hill, 1967, §11.2.
- Michael Sipser, *Introduction to the Theory of Computation*, 3. baskı, 2012, §6.1 "The Recursion Theorem".
- Douglas R. Hofstadter, *Gödel, Escher, Bach: An Eternal Golden Braid*, Basic Books, 1979.
- Ken Thompson, "Reflections on Trusting Trust", *Communications of the ACM* 27(8), 1984.
- Neil D. Jones, *Computability and Complexity from a Programming Perspective*, MIT Press, 1997, Bölüm 14.

**Sıradaki ders:** Kod ve veri eşdeğerliği. Programların kendileriyle aynı veri yapısında tutulduğu bir dil (Lisp), C'de küçük bir Lisp ve onun içinde, kendi dilinde yazılmış bir yorumlayıcı: SICP'nin meta-dairesel değerlendiricisi.
