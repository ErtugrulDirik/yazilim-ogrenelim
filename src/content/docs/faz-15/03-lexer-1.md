---
title: "15.3 Lexer 1"
description: "Derleyicinin ilk aşaması: karakter akışını token'lara ayırmak. Token tipleri ve bir token'ın taşıdığı bilgi (tür, konum, değer); lexer'ı bir DFA olarak düşünmek ve en uzun eşleşme kuralı (a+++b neden a++ + b); karakter sınıfları; 45 işaretin 46 düğümlü bir trie'de, yani bir DFA'da tanınması; 19 anahtar sözcüğün açık adresli bir kıyım tablosunda bulunması; boşlukları ve yorumları atlamak; ve MiniC lexer'ının hızı: 29 MB'lık bir dosyada saniyede 30 milyondan fazla token."
---

Bir derleyici kaynak dosyayı bir **karakter** dizisi olarak alıyor: `i`, `n`, `t`, boşluk, `m`, `a`, `i`, `n`, `(`... Parser'ın ise **sözcüklere** ihtiyacı var: "`int` anahtar sözcüğü", "`main` adı", "sol parantez". Karakterleri sözcüklere ayıran aşamaya **lexer** (sözcük çözümleyici, tarayıcı ya da tokenizer) deniyor, ve ürettiği sözcüklere **token**.

Bu ayrım, Ders 14.12'deki merdivenin en alt basamağı. Token'ların yapısı **düzenli**: bir ad "bir harf ya da alt çizgi, ardından harfler, rakamlar ve alt çizgiler", yani `[A-Za-z_][A-Za-z0-9_]*`. Düzenli dilleri bir DFA tanıyor (Ders 14.2), ve DFA'lar hızlı: her karaktere bir kez bakıyorlar. Programın yapısı (parantezlerin dengesi, ifadelerin iç içeliği) ise düzenli değil; onu parser'a bırakıyoruz. İki işi ayırmak her ikisini de basitleştiriyor: parser artık boşluklarla, yorumlarla ya da `<<=`'in üç karakter olmasıyla uğraşmıyor.

---

## 1. Token'lar

MiniC'nin token türleri:

```c
/* ---- token turleri ---- */
typedef enum {
    T_SON, T_AD, T_SAYI, T_DIZGI,
    /* anahtar sozcukler (alfabetik; lexer.c'deki ANAHTARLAR ile ayni sira) */
    K_BREAK, K_CASE, K_CHAR, K_CONTINUE, K_DEFAULT, K_DO, K_ELSE, K_FOR, K_IF, K_INT,
    K_LONG, K_RETURN, K_SIZEOF, K_STATIC, K_STRUCT, K_SWITCH, K_UNSIGNED, K_VOID, K_WHILE,
    /* isaretler */
    P_SOLPAR, P_SAGPAR, P_SOLKOSE, P_SAGKOSE, P_SOLSUSLU, P_SAGSUSLU,
    P_NOKTALI, P_VIRGUL, P_NOKTA, P_OK, P_SORU, P_IKINOKTA,
    P_ARTI, P_EKSI, P_YILDIZ, P_BOLU, P_YUZDE, P_VE, P_VEYA, P_SAPKA, P_TILDE, P_UNLEM,
    P_KUCUK, P_BUYUK, P_KE, P_BE, P_ESITESIT, P_ESITDEGIL, P_VEVE, P_VEYAVEYA,
    P_SOLKAY, P_SAGKAY, P_ARTIARTI, P_EKSIEKSI,
    P_ESIT, P_ARTIESIT, P_EKSIESIT, P_CARPESIT, P_BOLESIT, P_YUZDEESIT,
    P_VEESIT, P_VEYAESIT, P_SAPKAESIT, P_SOLKAYESIT, P_SAGKAYESIT,
    T_TUR_SAYISI
} TokTur;

typedef enum { S_INT, S_UNSIGNED, S_LONG } SayiTuru;   /* bir sayi sabitinin C turu */

typedef struct {
    TokTur tur;
    Konum k;
    int64_t deger;          /* T_SAYI */
    SayiTuru sayi_turu;
    char *metin;            /* T_AD: ad; T_DIZGI: kacislari cozulmus icerik */
    int uzunluk;            /* T_DIZGI: icerigin bayt sayisi (sondaki 0 haric) */
} Token;

extern const char *TOKEN_ADLARI[T_TUR_SAYISI];
```

Dört grup var:

- **Adlar** (`T_AD`): değişken, fonksiyon ve struct adları. Token adın kendisini taşıyor.
- **Sabitler**: sayılar ve karakter sabitleri (`T_SAYI`, değeriyle ve C türüyle birlikte), ve dizgiler (`T_DIZGI`, kaçış dizileri çözülmüş içeriğiyle). Bunları Ders 15.4'te göreceğiz.
- **Anahtar sözcükler**: `int`, `while`, `return`... Her biri ayrı bir tür. Adlara benziyorlar ama ayrılmış sözcükler: `int int;` yazılamaz.
- **İşaretler** (punctuators): `(`, `->`, `<<=`... Her biri ayrı bir tür.

Her token bir **konum** taşıyor: satır, sütun, kaynaktaki bayt konumu ve uzunluk. Lexer'dan sonra karakterler unutuluyor; bir hata mesajının "nerede" sorusunu cevaplayabilmesi için bu bilgiyi her aşamaya taşımamız gerekiyor (Ders 15.5).

İşaret ve anahtar sözcüklerin her birine **ayrı bir tür** vermek, parser'ı basitleştiriyor: `if (t->tur == P_SOLPAR)` bir tamsayı karşılaştırması, dizgi karşılaştırmasından hızlı ve yazım hatasına kapalı. `TOKEN_ADLARI` dizisi her türün yazılışını tutuyor, hem hata mesajları hem de aşağıdaki trie için.

---

## 2. Lexer bir DFA'dır

Bir sonraki token'ı bulmak için lexer, bulunduğu yerden başlayıp bir DFA çalıştırıyor:

| ilk karakter | durum | ne zamana kadar okur | token |
|---|---|---|---|
| harf ya da `_` | ad | harf, rakam ya da `_` geldikçe | anahtar sözcük ya da `T_AD` |
| rakam | sayı | rakam, harf geldikçe (Ders 15.4) | `T_SAYI` |
| `'` | karakter | kapanan `'`'ya kadar | `T_SAYI` |
| `"` | dizgi | kapanan `"`'ya kadar | `T_DIZGI` |
| `+ - < = ...` | işaret | trie'de gidilebildikçe | işaretin türü |
| boşluk, `/*`, `//` | | atlanır | |

Burada önemli bir kural devreye giriyor: **en uzun eşleşme** (maximal munch). DFA, bir kabul durumuna ulaştığında hemen durmuyor; gidebildiği **en uzak** kabul durumuna kadar devam ediyor. `<` bir token, `<<` de, `<<=` de: lexer `<<=`'yi tek token olarak alıyor. Bu kuralın iki ünlü sonucu var:

```c
int main(void) {
    int a = 1, b = 2, *p = &a;
    a = a+++b;          /* a++ + b */
    b <<= a-->b;        /* b <<= (a--) > b */
    return *p/ *p;      /* bolme ve yorum */
}
```

```
$ ./minic -tokenler ornekler/sozcukler.c
  2:24  AD       p
  2:26  =       
  2:28  &       
  2:29  AD       a
  2:30  ;       
  3:5   AD       a
  3:7   =       
  3:9   AD       a
  3:10  ++      
  3:12  +       
  3:13  AD       b
  3:14  ;       
  4:5   AD       b
  4:7   <<=     
  4:11  AD       a
  4:12  --      
  4:14  >       
  4:15  AD       b
  4:16  ;       
  5:5   return  
  5:12  *       
  5:13  AD       p
  5:14  /       
  5:16  *       
  5:17  AD       p
  5:18  ;       
  6:1   }       
  7:1   <son>   
```

- `a+++b`: lexer önce `++`'yı alıyor (en uzun), sonra `+`. Sonuç `a++ + b`. `a + ++b` değil, çünkü lexer parser'ın ne isteyeceğini bilmiyor. `a+++++b` ise `a ++ ++ + b` olarak bölünüyor ve geçersiz bir ifade oluyor, `a++ + ++b` olarak okunabilecekken.
- `a-->b`: `--` ve `>`. Bazen "`-->` işleci" diye şaka konusu olan `while (x --> 0)` deyimi bu.
- `*p/ *p`: `/` ile `*` arasındaki boşluk önemli. `*p/*p` yazılsaydı, `/*` bir yorumun başlangıcı olurdu, ve programın geri kalanı yorumun içinde kalırdı.

C++ bu kuralla ünlü bir kez çatıştı: C++03'te `vector<vector<int>>` yazılamıyordu, çünkü lexer `>>`'yı kaydırma işleci olarak alıyordu; `> >` yazmak gerekiyordu. C++11 bu özel durum için kuralı değiştirdi.

---

## 3. Karakter sınıfları ve adlar

```c
/* ---- karakter siniflari ---- */
static bool harf(int c)  { return (c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z') || c == '_'; }
static bool rakam(int c) { return c >= '0' && c <= '9'; }
static bool hex(int c)   { return rakam(c) || (c >= 'a' && c <= 'f') || (c >= 'A' && c <= 'F'); }
static int  hex_deger(int c) { return rakam(c) ? c - '0' : (c | 0x20) - 'a' + 10; }
```

`ctype.h`'deki `isalpha` yerine kendi fonksiyonlarımızı yazıyoruz, çünkü `isalpha` **yerel ayara** (locale) bağlı: bazı ayarlarda `é` de bir harf. C'nin bir adının hangi karakterlerden oluşabileceği ise sabit.

Bir ad okunduktan sonra, onun bir anahtar sözcük olup olmadığına bakılıyor. Bunun için 19 anahtar sözcüğü bir **kıyım tablosuna** (Ders 8.13–8.15) koyuyoruz:

```c
/* ---- anahtar sozcukler: acik adresli kiyim tablosu (Ders 8.15) ---- */
enum { KT_BOY = 64 };
static TokTur anahtar_tablo[KT_BOY];           /* 0 (T_SON): bos kova */

static unsigned kiyim(const char *s, int n) {  /* FNV-1a (Ders 8.13) */
    unsigned h = 2166136261u;
    for (int i = 0; i < n; i++) h = (h ^ (unsigned char)s[i]) * 16777619u;
    return h;
}

static void anahtarlari_kur(void) {
    for (TokTur t = K_BREAK; t <= K_WHILE; t++) {
        const char *s = TOKEN_ADLARI[t];
        unsigned i = kiyim(s, strlen(s)) % KT_BOY;
        while (anahtar_tablo[i]) i = (i + 1) % KT_BOY;
        anahtar_tablo[i] = t;
    }
}

static TokTur anahtar_mi(const char *s, int n) {
    for (unsigned i = kiyim(s, n) % KT_BOY; anahtar_tablo[i]; i = (i + 1) % KT_BOY) {
        const char *a = TOKEN_ADLARI[anahtar_tablo[i]];
        if ((int)strlen(a) == n && !memcmp(a, s, n)) return anahtar_tablo[i];
    }
    return T_AD;
}
```

64 kovalık bir tabloda 19 sözcük var. FNV-1a kıyımıyla iki çakışma oluyor (`case` ile `switch`, ve `default` ile `int` aynı kovaya düşüyor); açık adreslemeyle ikinci sözcük bir sonraki boş kovaya yerleşiyor. Bir adın anahtar sözcük **olmadığını** anlamak, genellikle tek bir boş kovaya bakmak demek.

Daha hızlısı da mümkün: anahtar sözcük kümesi sabit olduğu için hiç çakışmayan bir **kusursuz kıyım** (perfect hash) fonksiyonu bulunabilir. GNU `gperf` aracı bunu yapıyor, ve GCC'nin anahtar sözcük tablosu `gperf` ile üretilmiş.

---

## 4. İşaretler: bir trie

İşaretler için farklı bir yapı kullanıyoruz. 45 işaretin hepsini bir **trie**'ye (önek ağacı) koyuyoruz. Her düğüm "şimdiye kadar okunan önek", her kenar bir karakter:

```
kök ─ '<' ─ [<] ─ '<' ─ [<<] ─ '=' ─ [<<=]
          └─ '=' ─ [<=]
```

Bir trie, kabul durumları işaretli bir DFA'nın ta kendisi. Lexer trie'de gidebildiği kadar gidiyor ve gördüğü **son** kabul durumunu hatırlıyor: en uzun eşleşme kuralı tam olarak bu.

```c
/* ---- isaretler: bir trie, yani isaretleri taniyan DFA ---- */
typedef struct { short cocuk[128]; TokTur kabul; } TrieDugum;
static TrieDugum trie[64];
static int trie_n = 1;                         /* 0: kok */

static void isaretleri_kur(void) {
    for (TokTur t = P_SOLPAR; t <= P_SAGKAYESIT; t++) {
        int d = 0;
        for (const char *s = TOKEN_ADLARI[t]; *s; s++) {
            if (!trie[d].cocuk[(int)*s]) trie[d].cocuk[(int)*s] = trie_n++;
            d = trie[d].cocuk[(int)*s];
        }
        trie[d].kabul = t;
    }
}

/* En uzun eslesme: trie'de gidebildigin kadar git, en son kabul edileni hatirla. */
static TokTur isaret_tani(const char *p, int *boy) {
    int d = 0, n = 0; TokTur son = T_SON; *boy = 0;
    while (p[n] > 0 && trie[d].cocuk[(int)p[n]]) {
        d = trie[d].cocuk[(int)p[n++]];
        if (trie[d].kabul) { son = trie[d].kabul; *boy = n; }
    }
    return son;
}
```

45 işaret 46 düğümlük bir trie oluşturuyor (her işaretin bütün önekleri de bir işaret ya da bir işaretin öneki). Trie'nin güzel bir özelliği: yeni bir işaret eklemek için (örneğin C++'ın `::`'si ya da `<=>`'si) yalnızca `TOKEN_ADLARI`'na bir satır eklemek yetiyor; tanıyıcı kod değişmiyor.

`isaret_tani`'nın bir inceliği var: hiçbir kabul durumundan geçmeden takılan bir yol. MiniC'de bunun örneği yok, ama C'de `...` var ve `..` bir token değil. `a..b` girdisi trie'de iki nokta ilerleyip üçüncüyü bulamaz; son kabul durumu tek nokta olduğu için lexer `.` döndürür ve ikinci noktadan yeniden başlar.

---

## 5. Boşluklar, yorumlar ve tek bir token

```c
/* ---- tarayici durumu ---- */
static const char *p, *son;                    /* okunan yer ve bu taramanin sonu */
static int satir;
static const char *satir_basi;

static Konum konum(const char *bas) {
    return (Konum){ satir, (int)(bas - satir_basi) + 1, (int)(bas - kaynak.metin), (int)(p - bas) };
}

static void yeni_satir(void) { satir++; satir_basi = p; }
```

```c
/* ---- bosluk ve yorumlar ---- */
static void bosluk_atla(void) {
    for (;;) {
        if (p >= son) return;
        if (*p == '\n') { p++; yeni_satir(); }
        else if (*p == ' ' || *p == '\t' || *p == '\r') p++;
        else if (p[0] == '/' && p[1] == '/') { while (p < son && *p != '\n') p++; }
        else if (p[0] == '/' && p[1] == '*') {
            const char *bas = p; int s0 = satir; const char *sb0 = satir_basi;
            p += 2;
            while (p < son && !(p[0] == '*' && p[1] == '/')) { if (*p++ == '\n') yeni_satir(); }
            if (p >= son) {
                Konum k = { s0, (int)(bas - sb0) + 1, (int)(bas - kaynak.metin), 2 };
                hata(k, "kapanmamis yorum");
                return;
            }
            p += 2;
        } else return;
    }
}
```

Satır ve sütun numaralarını burada takip ediyoruz: her `\n`'de satır bir artıyor, ve satırın başlangıcını hatırlıyoruz. Bir token'ın sütunu, başlangıcının satır başına uzaklığı. Kapanmamış bir `/*` yorumu, yorumun **başladığı** yerde bildiriliyor, dosyanın sonunda değil: hatayı düzeltecek kişinin bakması gereken yer orası.

Bütün parçaları birleştiren fonksiyon:

```c
/* ---- tek bir token ---- */
static bool token_oku(Token *t) {               /* son'a gelindiyse false */
    bosluk_atla();
    memset(t, 0, sizeof *t);
    if (p >= son) { t->k = konum(p); t->tur = T_SON; return false; }
    const char *bas = p;
    if (harf(*p)) {
        while (harf(*p) || rakam(*p)) p++;
        t->k = konum(bas);
        t->tur = anahtar_mi(bas, (int)(p - bas));
        if (t->tur == T_AD) t->metin = arena_kopya(bas, (int)(p - bas));
    } else if (rakam(*p)) sayi_oku(t);
    else if (*p == '\'') karakter_oku(t);
    else if (*p == '"') dizgi_oku(t);
    else {
        int boy;
        TokTur tur = isaret_tani(p, &boy);
        if (tur == T_SON) {
            p++;
            t->k = konum(bas);
            hata(t->k, "beklenmeyen karakter '%c'", *bas >= 32 && *bas < 127 ? *bas : '?');
            return token_oku(t);
        }
        p += boy;
        t->k = konum(bas);
        t->tur = tur;
    }
    return true;
}
```

Tanınmayan bir karakter (`@`, `$`, `` ` ``) bir hata, ama lexer durmuyor: karakteri atlayıp bir sonraki token'a geçiyor. Böylece bir dosyadaki birden fazla hata tek seferde raporlanabiliyor (Ders 15.10).

---

## 6. Ne kadar hızlı

Bir derleyicinin zamanının ne kadarı lexer'da geçiyor? Ölçmek için bütün test programlarını 2000 kez art arda koyup tek bir büyük dosya oluşturup tokenlere ayırıyoruz:

```c
/* hiz.c: MiniC lexer'inin hizi. Butun test programlarini bir dosyada 2000 kez art arda koyup tokenlere ayirir
   (bes kez; en kisa sure). */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include "../minic/minic.h"

int main(void) {
    const char *dosyalar[] = { "testler/aritmetik.c", "testler/isaretci.c", "testler/struct.c", "testler/kontrol.c",
                               "testler/ozyineleme.c", "testler/bagli_liste.c", "testler/dizgi.c", "testler/vki.c" };
    static char tek[1 << 16]; int tn = 0;
    for (int i = 0; i < 8; i++) {
        FILE *f = fopen(dosyalar[i], "rb");
        tn += fread(tek + tn, 1, sizeof tek - tn, f);
        fclose(f);
    }
    int tekrar = 2000;
    char *m = malloc((size_t)tn * tekrar + 1);
    for (int i = 0; i < tekrar; i++) memcpy(m + (size_t)i * tn, tek, tn);
    m[(size_t)tn * tekrar] = 0;
    kaynak = (Kaynak){ "buyuk.c", m, tn * tekrar };
    int n;
    double s = 1e9;
    for (int tur = 0; tur < 5; tur++) {         /* bes tur, en kisasi: ilk tur onbellegi ve bellegi isitiyor */
        clock_t t = clock();
        tokenlere_ayir(&n);
        double d = (double)(clock() - t) / CLOCKS_PER_SEC;
        if (d < s) s = d;
    }
    printf("%.1f MB, %d token, %.3f s: %.0f MB/s, %.1f milyon token/s\n",
           tn * tekrar / 1e6, n, s, tn * tekrar / 1e6 / s, n / 1e6 / s);
}
```

```
$ clang -O2 -o hiz hiz.c lexer.c hata.c && ./hiz
29.2 MB, 8416001 token, 0.230 s: 127 MB/s, 36.6 milyon token/s
```

Saniyede 30 milyondan fazla token, ya da 100 MB'tan fazla kaynak kod. Ders 14.2'deki tamsayı sabiti DFA'sı saniyede 500 MB'tan fazlasını tanıyordu; buradaki fark, her token için bir yapı doldurmak, her adı arenaya kopyalamak ve dizi büyüdükçe `realloc` yapmaktan geliyor. Yine de bir derleyici için lexer nadiren darboğaz: 30 MB'lık bir C dosyası, ayrıştırılması, denetlenmesi ve derlenmesi çok daha uzun sürecek bir dosya.

Bu ölçüm bir hatayı da ortaya çıkardı: art arda konan dosyalarda Ders 2.13'ün `#define`'ları 2000 kez yeniden tanımlanıyordu ve 256 girişlik makro tablosu taşıyordu. Bir makronun yeniden tanımı, eskisinin yerine geçmeli; düzeltilmiş kod Ders 15.4'te.

---

## Alıştırmalar

**1** – `x = a+++++b;` satırını `./minic -tokenler` ile tokenlere ayır. Clang bu satırda ne diyor? Lexer'ın parser'dan "geri bildirim" alabilseydi bu satırı geçerli bir ifade olarak okuyabileceğini göster. Neden bunu yapmıyoruz?

**2** – Anahtar sözcük tablosunu bir trie ile değiştir (işaretler için kullandığımızın aynısı, ama harflerle). Kaç düğüm gerekir? Kıyım tablosuyla karşılaştır: hangisi daha az bellek kullanır, hangisi bir adın anahtar sözcük **olmadığını** daha hızlı anlar?

**3** – C++'ın uzay gemisi işlecini (`<=>`) MiniC'nin lexer'ına ekle: `TOKEN_ADLARI`'na ve `TokTur`'a bir satır. Başka bir şeyi değiştirmen gerekiyor mu? `a<=>b` ve `a<= >b` nasıl bölünüyor?

**4** – `bosluk_atla`, `/* a /* b */ c */` girdisinde ne yapıyor? C yorumları neden iç içe olamaz? İç içe yorumlara izin vermek (Rust ve Swift bunu yapıyor) lexer'ı düzenli olmaktan çıkarır mı?

<details>
<summary>Cevaplar</summary>

**1** – Token'lar: `x = a ++ ++ + b ;`. Clang "expression is not assignable", MiniC "'++' degistirilebilir skaler bir lvalue ister" diyor: `a++` bir değer, ikinci `++` onu artıramaz. `a++ + ++b` geçerli bir okuma olurdu, ama lexer bunu bilemez: hangi bölünmenin doğru olduğunu ancak parser söyleyebilir. Lexer'ın parser'a danışması, iki aşamanın ayrılmasının bütün faydasını yok eder: lexer artık bir DFA olmaz, ve geri izlemeye (backtracking) ihtiyaç duyar. C standardı bu yüzden kuralı açıkça koyuyor: "bir sonraki token, bir token oluşturabilecek en uzun karakter dizisidir" (C23 6.4p4).

**2** – 19 sözcüğün bütün önekleri: `b, br, bre, brea, break, c, ca, cas, case, ch, cha, char, co, con, ...`. Ortak önekler (`c`, `co`, `con`, `cont`... `char`/`case`/`continue`; `s` için `sizeof`, `static`, `struct`, `switch`) düğümleri paylaşıyor; yine de kökle birlikte 86 düğüm çıkıyor (önekleri bir kümeye ekleyip saymak yeter). 128 girişlik çocuk dizileriyle bu, 64 kovalık kıyım tablosundan çok daha fazla bellek demek. Hız açısından trie, anahtar sözcük olmayan bir adı çoğu zaman ilk bir iki harfte reddediyor (`x` ile başlayan hiçbir anahtar sözcük yok); kıyım tablosu ise önce adın **tamamının** kıyımını hesaplıyor. Ama ad zaten okunmuş olduğu için bu fark pratikte küçük.

**3** – Yeni bir `P_UZAYGEMISI` türü ve `"<=>"` yazılışı yeterli: trie kurulurken `<`, `<=` ve `<=>` düğümleri oluşuyor. (`TokTur`'da işaretlerin sırası `TOKEN_ADLARI` ile aynı olmalı, ve `isaretleri_kur` döngüsü son işarete kadar gitmeli.) `a<=>b`: `a`, `<=>`, `b`. `a<= >b`: `a`, `<=`, `>`, `b`. Boşluk, en uzun eşleşmeyi böler.

**4** – İlk `*/`'da yorum bitiyor; ` c */` program olarak okunuyor ve `c` bir ad, `*` ve `/` işaretler oluyor. C yorumları iç içe olamaz, çünkü lexer yalnızca "yorumun içindeyim" bilgisini tutuyor, kaç düzey içeride olduğunu değil. İç içe yorumlar dengeli parantezlerle aynı yapıda (`/*` açılış, `*/` kapanış), dolayısıyla Ders 14.6'ya göre düzenli değiller: bir DFA onları tanıyamaz. Rust'ın lexer'ı bunun için bir **sayaç** tutuyor. Bir sayaç DFA'nın ötesinde bir bellek, ama tam bir yığına da gerek yok: Ders 14.12'deki Python girintisi örneği gibi, lexer'ın merdivenden yarım basamak yukarı çıktığı bir yer.

</details>

---

## Kaynaklar

- Aho, Lam, Sethi ve Ullman, *Compilers* (2. baskı), Bölüm 3 ("Lexical Analysis").
- Robert Nystrom, *Crafting Interpreters*, Bölüm 4 ("Scanning") ve 16 ("Scanning on Demand").
- ISO/IEC 9899:2024, 6.4 ("Lexical elements").
- Douglas C. Schmidt, "GPERF: A Perfect Hash Function Generator", *C++ Report*, 1990.

**Sıradaki ders:** Lexer 2. Sayı sabitleri ve türleri, kendi `strtol`'umuz, karakter ve dizgi sabitlerindeki kaçış dizileri, ve küçük bir ön işlemci.
