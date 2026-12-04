---
title: "15.4 Lexer 2"
description: "Lexer'ın değer taşıyan token'ları: onluk, onaltılık ve sekizlik sayı sabitleri, Ders 3.17'deki strtol'un taşmayı yakalayan sürümü, ve C'nin bir sabite tür verme kuralı (2147483648 long, 0x80000000 unsigned): 20 sabitin hepsinde Clang'la aynı tür ve değer; karakter sabitleri ve '\\xff' == -1; dizgi sabitleri, kaçış dizileri ve yan yana dizgilerin birleşmesi; hatalı sabitler için Clang'la karşılaştırmalı mesajlar; ve #include'u atlayıp parametresiz #define'ları açan küçük bir ön işlemci, makroların öncelik tuzağı (IKI*3 == 4) ve yeniden tanım uyarısı."
---

Ders 15.3'teki lexer adları, anahtar sözcükleri ve işaretleri tanıyordu. Bu derste **değer** taşıyan token'lara geçiyoruz: sayılar, karakterler ve dizgiler. Bunlar lexer'ın en çok ayrıntı barındıran kısmı, çünkü burada lexer yalnızca bir sınır çizmiyor, bir de **hesap** yapıyor: `0x1F` karakterlerinden 31 sayısını, `'\n'`'den 10'u, `"a\tb"`'den üç baytlık bir diziyi çıkarıyor. Dersin sonunda, C'de lexer'dan önce çalışan ön işlemcinin küçük bir sürümünü de lexer'a ekleyeceğiz.

---

## 1. Sayı sabitleri

C'de bir tamsayı sabiti üç tabandan birinde yazılabiliyor: onluk (`255`), onaltılık (`0xFF`) ya da sekizlik (`0377`, başta sıfır). Ardından `u` (unsigned) ve `l` (long) sonekleri gelebiliyor. MiniC'nin sayı okuyucusu:

```c
/* ---- sayilar: kendi strtol'umuz (Ders 3.17), tasmayi yakalayarak ---- */
int64_t sayi_cevir(const char *s, int taban, bool *tasti) {
    uint64_t v = 0; *tasti = false;
    for (; *s; s++) {
        int r = hex_deger(*s);
        if (v > (UINT64_MAX - r) / taban) *tasti = true;
        v = v * taban + r;
    }
    return (int64_t)v;
}

static void sayi_oku(Token *t) {
    const char *bas = p;
    int taban = 10;
    const char *rakam_bas = p;
    if (p[0] == '0' && (p[1] == 'x' || p[1] == 'X')) { taban = 16; p += 2; rakam_bas = p; while (hex(*p)) p++; }
    else if (p[0] == '0') { taban = 8; while (rakam(*p)) p++; }
    else while (rakam(*p)) p++;
    int rakam_n = (int)(p - rakam_bas);
    const char *sonek = p;
    while (harf(*p) || rakam(*p)) p++;
    t->k = konum(bas);
    t->tur = T_SAYI;

    char tampon[64];
    if (rakam_n == 0 || rakam_n >= (int)sizeof tampon) { hata(t->k, "gecersiz sayi sabiti"); return; }
    memcpy(tampon, rakam_bas, rakam_n); tampon[rakam_n] = 0;
    if (taban == 8)
        for (int i = 0; i < rakam_n; i++)
            if (tampon[i] > '7') { hata(t->k, "sekizlik sabitte gecersiz rakam '%c'", tampon[i]); return; }
    bool u = false, l = false;
    for (const char *s = sonek; s < p; s++) {
        if ((*s == 'u' || *s == 'U') && !u) u = true;
        else if ((*s == 'l' || *s == 'L') && !l) l = true;
        else { hata(t->k, "gecersiz sayi soneki '%.*s'", (int)(p - sonek), sonek); return; }
    }
    bool tasti;
    uint64_t v = (uint64_t)sayi_cevir(tampon, taban, &tasti);
    t->deger = (int64_t)v;
    /* C'nin kurali: sabit, sigdigi ilk ture sahip olur (ondalik: int, long; digerleri: int, unsigned, long) */
    if (tasti) hata(t->k, "sabit 64 bite sigmiyor");
    else if (u && l) hata(t->k, "MiniC'de unsigned long yok");
    else if (u) { if (v > UINT32_MAX) hata(t->k, "sabit unsigned int'e sigmiyor"); t->sayi_turu = S_UNSIGNED; }
    else if (!l && v <= INT32_MAX) t->sayi_turu = S_INT;
    else if (!l && taban != 10 && v <= UINT32_MAX) t->sayi_turu = S_UNSIGNED;
    else if (v <= INT64_MAX) t->sayi_turu = S_LONG;
    else hata(t->k, "sabit hicbir MiniC tamsayi turune sigmiyor");
}
```

İki aşaması var. Önce **sınır**: rakamları, sonra sonek olabilecek bütün harf ve rakamları okuyor. `123abc`'nin tamamı tek bir (hatalı) token oluyor, `123` ve `abc` diye ikiye bölünmüyor. C standardı bunu "ön işleme sayısı" (pp-number) kuralıyla istiyor: `1abc` bir hata olmalı, `1` çarpı `abc` değil.

Sonra **değer**: `sayi_cevir`, Ders 3.17'deki `strtol`'umuzun bir sürümü. Önemli bir farkla: taşmayı **çarpmadan önce** denetliyor. `v * taban + r` işleminin taşacağını, `v > (UINT64_MAX - r) / taban` karşılaştırmasıyla, taşmaya yol açmadan anlıyor (Ders 3.8).

### Bir sabitin türü

C'de bir sabitin türü onun **değerine** ve **yazılışına** bağlı. Kural: sabit, aşağıdaki listede değerinin **sığdığı ilk** türü alır.

| yazılış | sonek yok | `u` | `l` |
|---|---|---|---|
| onluk | `int`, `long` | `unsigned`, `unsigned long` | `long` |
| onaltılık, sekizlik | `int`, `unsigned`, `long`, `unsigned long` | `unsigned`, `unsigned long` | `long`, `unsigned long` |

Onluk ve onaltılık arasındaki fark ilginç: `2147483648` (`INT_MAX + 1`) onluk yazıldığında `long`, ama aynı değer `0x80000000` olarak yazıldığında `unsigned`. Bunun nedeni tarihsel: onaltılık sabitler genellikle bit desenleri için kullanılıyor, ve `0xFFFFFFFF`'in `-1` değil `4294967295` olması isteniyor. MiniC'de `unsigned long` olmadığı için listeler orada kesiliyor; o türe düşecek bir sabit hata veriyor.

Kuralı doğru uyguladığımızı Clang'la karşılaştırarak sınayalım. MiniC'nin lexer'ının gördüğü:

```
$ cat ornekler/sabitler.c
0 2147483647 2147483648 0x7fffffff 0x80000000 0xffffffff 0x100000000
4294967295 4294967296 10u 10L 077 0777777777777 9223372036854775807
'a' '\n' '\xff' '\101' '\\' '\''
$ ./minic -tokenler ornekler/sabitler.c
  1:1   SAYI     0 (int)
  1:3   SAYI     2147483647 (int)
  1:14  SAYI     2147483648 (long)
  1:25  SAYI     2147483647 (int)
  1:36  SAYI     2147483648 (unsigned)
  1:47  SAYI     4294967295 (unsigned)
  1:58  SAYI     4294967296 (long)
  2:1   SAYI     4294967295 (long)
  2:12  SAYI     4294967296 (long)
  2:23  SAYI     10 (unsigned)
  2:27  SAYI     10 (long)
  2:31  SAYI     63 (int)
  2:35  SAYI     68719476735 (long)
  2:49  SAYI     9223372036854775807 (long)
  3:1   SAYI     97 (int)
  3:5   SAYI     10 (int)
  3:10  SAYI     -1 (int)
  3:17  SAYI     65 (int)
  3:24  SAYI     92 (int)
  3:29  SAYI     39 (int)
  4:1   <son>   
```

Clang'ın gördüğü, C11'in `_Generic` seçimiyle:

```c
/* clang_turleri.c: ayni sabitlerin Clang'daki turleri ve degerleri (_Generic ile). */
#include <stdio.h>
#define TUR(x) _Generic((x), int: "int", unsigned: "unsigned", long: "long", unsigned long: "unsigned long")
#define G(x) printf("%-22s %-14s %lld\n", #x, TUR(x), (long long)(x))
int main(void) {
    G(0); G(2147483647); G(2147483648); G(0x7fffffff); G(0x80000000); G(0xffffffff); G(0x100000000);
    G(4294967295); G(4294967296); G(10u); G(10L); G(077); G(0777777777777); G(9223372036854775807);
    G('a'); G('\n'); G('\xff'); G('\101'); G('\\'); G('\'');
}
```

```
$ clang -o clang_turleri clang_turleri.c && ./clang_turleri
0                      int            0
2147483647             int            2147483647
2147483648             long           2147483648
0x7fffffff             int            2147483647
0x80000000             unsigned       2147483648
0xffffffff             unsigned       4294967295
0x100000000            long           4294967296
4294967295             long           4294967295
4294967296             long           4294967296
10u                    unsigned       10
10L                    long           10
077                    int            63
0777777777777          long           68719476735
9223372036854775807    long           9223372036854775807
'a'                    int            97
'\n'                   int            10
'\xff'                 int            -1
'\101'                 int            65
'\\'                   int            92
'\''                   int            39
```

Yirmi sabitin yirmisinde tür ve değer aynı. Karakter sabitleri de dahil: C'de `'a'`'nın türü `char` değil `int` (C++'ta `char`). `'\xff'`'nin değeri ise `char`'ın işaretli olduğu platformlarda $-1$: bayt 255, ama işaretli bir `char` olarak okunuyor ve `int`'e işaret genişletilerek yükseliyor.

### Hatalı sabitler

```
$ ./minic ornekler/sabit_hatalari.c
ornekler/sabit_hatalari.c:1:9: hata: sekizlik sabitte gecersiz rakam '8'
    1 | int a = 08;
      |         ^~
ornekler/sabit_hatalari.c:2:9: hata: gecersiz sayi soneki 'abc'
    2 | int b = 1abc;
      |         ^~~~
ornekler/sabit_hatalari.c:3:9: hata: gecersiz sayi sabiti
    3 | int c = 0x;
      |         ^~
ornekler/sabit_hatalari.c:4:10: hata: sabit 64 bite sigmiyor
    4 | long d = 18446744073709551616;
      |          ^~~~~~~~~~~~~~~~~~~~
ornekler/sabit_hatalari.c:5:10: hata: bilinmeyen kacis dizisi '\q'
    5 | int e = '\q';
      |          ^~
ornekler/sabit_hatalari.c:6:9: hata: MiniC'de cok karakterli sabit yok
    6 | int f = 'ab';
      |         ^~~~
ornekler/sabit_hatalari.c:7:11: hata: kapanmamis dizgi
    7 | char *g = "kapanmamis;
      |           ^~~~~~~~~~~~
ornekler/sabit_hatalari.c:7:23: hata: ';' bekleniyordu (bildirimden sonra)
    7 | char *g = "kapanmamis;
      |                       ^
      |                       ;
```

Aynı dosyada Clang:

```
ornekler/sabit_hatalari.c:1:10: error: invalid digit '8' in octal constant
ornekler/sabit_hatalari.c:2:10: error: invalid digit 'a' in decimal constant
ornekler/sabit_hatalari.c:3:10: error: invalid suffix 'x' on integer constant
ornekler/sabit_hatalari.c:4:10: error: integer literal is too large to be represented in any integer type
ornekler/sabit_hatalari.c:5:10: warning: unknown escape sequence '\q' [-Wunknown-escape-sequence]
ornekler/sabit_hatalari.c:6:9: warning: multi-character character constant [-Wmultichar]
ornekler/sabit_hatalari.c:7:11: warning: missing terminating '"' character [-Winvalid-pp-token]
ornekler/sabit_hatalari.c:7:11: error: expected expression
ornekler/sabit_hatalari.c:8:29: error: expected ';' after top level declarator
3 warnings and 6 errors generated.
```

Bu karşılaştırma bir hatamızı da yakaladı: ilk sürümde `18446744073709551616` ($2^{64}$) taşıp 0'a sarıyor, ve lexer onu sessizce `int` türünde bir 0 olarak kabul ediyordu. Tür seçimi `tasti` bayrağına bakmadan önce yapılıyordu; yukarıdaki kodda taşma artık ilk denetlenen şey.

İki fark bilinçli: Clang `'\q'` ve `'ab'` için yalnızca **uyarı** veriyor (ikisi de C'de geçerli, değerleri uygulamaya bağlı), MiniC ise reddediyor. Kapanmamış dizgiden sonraki `';' bekleniyordu` hatası bir **yan etki**: dizgi satır sonunda kesildiği için `;` de dizginin içinde kaldı. Ders 15.10'da bu tür zincirleme hataları nasıl azaltacağımızı tartışacağız.

---

## 2. Karakter ve dizgi sabitleri

Kaçış dizileri, yazılamayan ya da özel anlamı olan karakterleri yazmanın yolu:

```c
/* ---- karakter ve dizgi sabitleri: kacis dizileri ---- */
static int kacis_oku(void) {                    /* p, '\\'den sonraki karakterde */
    const char *bas = p - 1;
    int c = *p++;
    switch (c) {
    case 'n': return '\n';  case 't': return '\t';  case 'r': return '\r';
    case '0': case '1': case '2': case '3': case '4': case '5': case '6': case '7': {
        int v = c - '0';
        for (int i = 0; i < 2 && *p >= '0' && *p <= '7'; i++) v = v * 8 + (*p++ - '0');
        if (v > 255) hata(konum(bas), "sekizlik kacis 255'ten buyuk");
        return v & 255;
    }
    case 'x': {
        if (!hex(*p)) { hata(konum(bas), "\\x'ten sonra onaltilik rakam yok"); return 0; }
        int v = 0;
        while (hex(*p)) v = v * 16 + hex_deger(*p++);
        if (v > 255) hata(konum(bas), "onaltilik kacis 255'ten buyuk");
        return v & 255;
    }
    case '\\': case '\'': case '"': case '?': return c;
    case 'a': return '\a';  case 'b': return '\b';  case 'f': return '\f';  case 'v': return '\v';
    default:
        hata(konum(bas), "bilinmeyen kacis dizisi '\\%c'", c);
        return c;
    }
}

static void karakter_oku(Token *t) {
    const char *bas = p++;
    int v = 0, n = 0;
    while (p < son && *p != '\'' && *p != '\n') {
        int c = *p++ == '\\' ? kacis_oku() : (unsigned char)p[-1];
        v = c; n++;
    }
    if (*p != '\'') { t->k = konum(bas); hata(t->k, "kapanmamis karakter sabiti"); }
    else p++;
    t->k = konum(bas);
    t->tur = T_SAYI;
    t->sayi_turu = S_INT;
    t->deger = (int8_t)v;                      /* char isaretli: '\xff' == -1 */
    if (n == 0) hata(t->k, "bos karakter sabiti");
    else if (n > 1) hata(t->k, "MiniC'de cok karakterli sabit yok");
}

static void dizgi_oku(Token *t) {
    const char *bas = p++;
    char *tampon = malloc(son - p + 1);
    int n = 0;
    while (p < son && *p != '"' && *p != '\n') tampon[n++] = *p++ == '\\' ? kacis_oku() : p[-1];
    if (*p != '"') { t->k = konum(bas); hata(t->k, "kapanmamis dizgi"); }
    else p++;
    t->k = konum(bas);
    t->tur = T_DIZGI;
    t->metin = arena_kopya(tampon, n);
    t->uzunluk = n;
    free(tampon);
}
```

Kaçış dizilerinin üç biçimi var: bir harf (`\n`, `\t`), en fazla üç sekizlik rakam (`\0`, `\101` == `'A'`), ve sınırsız sayıda onaltılık rakam (`\x41`). Sonuncusu bir tuzak: `"\x41BC"` iki değil **tek** bir kaçış dizisi (`\x41BC`), ve değeri bir bayta sığmadığı için hata. İstenen `A`, `B`, `C` ise `"\x41" "BC"` yazmak gerekiyor.

Bu son yazılış, C'nin bir kuralını kullanıyor: **yan yana dizgiler birleşir**. `"merhaba" " dunya"` tek bir dizgi. Bunu lexer'ın en sonunda, token dizisini oluştururken yapıyoruz:

```c
/* ---- butun kaynak ---- */
static Token *tokenler; static int n_, kap;
static void ekle(Token t) {
    if (n_ == kap) { kap = kap ? kap * 2 : 1024; tokenler = realloc(tokenler, kap * sizeof *tokenler); }
    tokenler[n_++] = t;
}

static void makro_ac(Token t, int derinlik) {
    Makro *m = t.tur == T_AD ? makro_bul(t.metin) : NULL;
    if (!m) { ekle(t); return; }
    if (derinlik > 16) { hata(t.k, "makro acilimi cok derin"); return; }
    for (int i = 0; i < m->n; i++) {
        Token u = m->govde[i];
        u.k = t.k;                             /* hata mesajlari kullanim yerini gostersin */
        makro_ac(u, derinlik + 1);
    }
}

static bool satir_basinda(void) {
    for (const char *s = satir_basi; s < p; s++) if (*s != ' ' && *s != '\t') return false;
    return true;
}

Token *tokenlere_ayir(int *n) {
    static bool kuruldu;
    if (!kuruldu) { anahtarlari_kur(); isaretleri_kur(); kuruldu = true; }
    n_ = 0;
    /* onceden tanimli makrolar: C'de <stdio.h> ve <stddef.h>'den gelirler */
    static const char *ON_TANIMLI = "#define EOF (-1)\n#define NULL ((void *)0)\n";
    p = satir_basi = ON_TANIMLI; son = p + strlen(p); satir = 1;
    while (p < son) { yonerge(); if (p < son && *p == '\n') p++; }
    p = satir_basi = kaynak.metin; son = kaynak.metin + kaynak.boy; satir = 1;
    Token t;
    for (;;) {
        bosluk_atla();
        if (p < son && *p == '#' && satir_basinda()) { yonerge(); continue; }
        if (!token_oku(&t)) break;
        /* yan yana dizgiler birlesir: "ab" "cd" == "abcd" */
        if (t.tur == T_DIZGI && n_ > 0 && tokenler[n_ - 1].tur == T_DIZGI) {
            Token *o = &tokenler[n_ - 1];
            char *m = arena_al(o->uzunluk + t.uzunluk + 1);
            memcpy(m, o->metin, o->uzunluk); memcpy(m + o->uzunluk, t.metin, t.uzunluk);
            o->metin = m; o->uzunluk += t.uzunluk;
            o->k.uzunluk = t.k.ofset + t.k.uzunluk - o->k.ofset;
            continue;
        }
        makro_ac(t, 0);
    }
    ekle(t);                                   /* T_SON */
    *n = n_;
    return tokenler;
}
```

Dizginin içeriği, kaçışları **çözülmüş** olarak saklanıyor: `"a\tb"` token'ının içeriği üç bayt (`a`, 9, `b`). Lexer'dan sonraki hiçbir aşama kaçış dizilerini bilmek zorunda değil. Dizginin sonuna `\0` eklemek ise semantik analizin işi (Ders 15.17): dizgi, `char[n+1]` tipinde bir dizi.

---

## 3. Ön işlemci

C'de lexer'dan önce bir aşama daha var: **ön işlemci** (preprocessor). `#include` bir dosyanın içeriğini olduğu yere koyuyor, `#define` bir adı bir token dizisiyle değiştiriyor, `#if` kodun bir kısmını koşullu olarak atlıyor. C'nin ön işlemcisi kendi başına küçük bir dil, ve Clang'da yaklaşık 30 000 satırlık bir modül.

MiniC'nin ön işlemcisi bunun en küçük işe yarar alt kümesi, ve lexer'ın içinde yaşıyor:

```c
/* ---- on islemci: #include atlanir, #define AD tokenlar ---- */
typedef struct { char *ad; Token *govde; int n; } Makro;
static Makro makrolar[256];
static int makro_n;

static Makro *makro_bul(const char *ad) {
    for (int i = makro_n - 1; i >= 0; i--) if (!strcmp(makrolar[i].ad, ad)) return &makrolar[i];
    return NULL;
}

static void yonerge(void) {                    /* p, satir basindaki '#' uzerinde */
    const char *bas = p++;
    while (*p == ' ' || *p == '\t') p++;
    const char *ad = p;
    while (harf(*p)) p++;
    int n = (int)(p - ad);
    const char *satir_sonu = p;
    while (satir_sonu < son && *satir_sonu != '\n') satir_sonu++;
    if (n == 7 && !memcmp(ad, "include", 7)) { p = satir_sonu; return; }
    if (n == 6 && !memcmp(ad, "define", 6)) {
        const char *eski_son = son;
        son = satir_sonu;
        Token adt;
        if (!token_oku(&adt) || adt.tur != T_AD) { hata(konum(bas), "#define'dan sonra bir ad bekleniyordu"); p = son; son = eski_son; return; }
        if (*p == '(') { hata(konum(bas), "MiniC'de parametreli makro yok"); p = son; son = eski_son; return; }
        Token govde[64], t; int n = 0;
        while (token_oku(&t) && n < 64) govde[n++] = t;
        son = eski_son;
        Makro *m = makro_bul(adt.metin);
        if (m) {                                /* yeniden tanim: eskisinin yerine gecer; farkliysa uyar */
            bool ayni = m->n == n;
            for (int j = 0; ayni && j < n; j++)
                ayni = govde[j].tur == m->govde[j].tur && govde[j].deger == m->govde[j].deger &&
                       (!govde[j].metin || !strcmp(govde[j].metin, m->govde[j].metin));
            if (!ayni) uyari(adt.k, "'%s' makrosu yeniden tanimlandi", adt.metin);
        } else {
            if (makro_n == 256) { hata(adt.k, "cok fazla makro"); return; }
            m = &makrolar[makro_n++];
            m->ad = adt.metin;
            m->govde = malloc(sizeof(Token) * 64);
        }
        memcpy(m->govde, govde, sizeof(Token) * n);
        m->n = n;
        return;
    }
    p = satir_sonu;
    Konum k = { satir, (int)(bas - satir_basi) + 1, (int)(bas - kaynak.metin), (int)(satir_sonu - bas) };
    hata(k, "MiniC bu on islemci yonergesini desteklemiyor");
}
```

- `#include` satırı **atlanıyor**. MiniC'nin bütün kütüphanesi yerleşik (`printf`, `malloc`...), ve programlar tek dosya. Bu sayede MiniC programları `#include <stdio.h>` yazıp Clang'la da derlenebiliyor.
- `#define AD token'lar`: satırın geri kalanı ayrı bir lexer çalıştırmasıyla token'lara ayrılıp saklanıyor. Kaynakta `AD` geçtiğinde, `makro_ac` onun yerine bu token'ları koyuyor. Token'lar **kullanıldığı yerin konumunu** alıyor, böylece bir makronun içindeki bir hata, makronun kullanıldığı satırda gösteriliyor.
- Makrolar **açılırken** içlerindeki makrolar da açılıyor (16 düzey derinliğe kadar). Bu, C'nin davranışı: `ALAN`'ın içindeki `BOYUT`, `ALAN`'ın kullanıldığı anda geçerli olan tanımla değiştiriliyor.
- `EOF` ve `NULL`, `<stdio.h>`'nin yerine önceden tanımlı.

```c
#include <stdio.h>
#define BOYUT 4
#define ALAN BOYUT * BOYUT
#define IKI 1 + 1
#define MESAJ "alan: "
int main(void) {
    printf(MESAJ "%d, IKI*3 = %d\n", ALAN, IKI*3);
#define BOYUT 10
    printf(MESAJ "%d\n", ALAN);
    if (getchar() == EOF) printf("girdi bos\n");
    return 0;
}
```

```
$ ./minic ornekler/onislemci.c < /dev/null
ornekler/onislemci.c:8:9: uyari: 'BOYUT' makrosu yeniden tanimlandi
    8 | #define BOYUT 10
      |         ^~~~~
alan: 16, IKI*3 = 4
alan: 100
girdi bos
$ clang -o onislemci ornekler/onislemci.c && ./onislemci < /dev/null
alan: 16, IKI*3 = 4
alan: 100
girdi bos
```

İki önemli ders:

- `IKI*3`, `1 + 1*3` olarak açılıyor, yani 4. Ön işlemci token'larla çalışıyor, ifadelerle değil: hiçbir parantez eklemiyor. C programcılarının makro gövdelerini parantez içine alma alışkanlığı (`#define IKI (1 + 1)`) bu yüzden.
- `BOYUT`'un yeniden tanımı, bir sonraki `ALAN` kullanımını değiştiriyor: `ALAN`'ın gövdesi tanımlandığı anda değil, **açıldığı** anda yorumlanıyor. Clang bu yeniden tanım için bir uyarı veriyor (`'BOYUT' macro redefined`), MiniC de. Gövdesi aynı bir yeniden tanım ise uyarısız kabul ediliyor, çünkü C bunu açıkça izin veriyor: iki başlık dosyası aynı sabiti tanımlayabilir.

Ön işlemcinin lexer'ın içinde olması C'nin gerçek yapısına uymuyor: C'de ön işlemci kendi token'larını ("pp-token") üretiyor, ve dizgi birleştirme ön işlemeden **sonra** yapılıyor. `#define MESAJ "alan: "` ile `MESAJ "%d"`'nin birleşmesi bu yüzden çalışıyor. MiniC'de de çalışıyor, çünkü makro açılımı (`makro_ac`) ile dizgi birleştirme aynı döngüde. Ama `#if`, parametreli makrolar ve `#` / `##` işleçleri eklenmek istenseydi, ön işlemciyi ayrı bir aşamaya taşımak gerekirdi.

---

## Alıştırmalar

**1** – `0x7fffffffffffffff`, `0x8000000000000000` ve `9223372036854775808`'in türleri C'de ne? MiniC hangisini kabul ediyor? Clang `9223372036854775808` için ne diyor?

**2** – `printf("%d %d\n", sizeof("ab\0cd"), sizeof("\x41" "BC"));` ne yazdırır? MiniC'de ve Clang'da dene. Sonra `"\x41BC"` dizgisini MiniC'nin lexer'ından geçir.

**3** – `-2147483648` bir sabit değil, `2147483648` sabitine uygulanan bir tekli eksi. Türü ne? `INT_MIN`'in `<limits.h>`'de neden `(-2147483647 - 1)` olarak tanımlandığını açıkla.

**4** – MiniC'nin ön işlemcisine **parametreli** makrolar ekle: `#define KARE(x) ((x) * (x))`. Hangi adımlar gerekiyor? `KARE(a++)` neden tehlikeli? (İpucu: argümanlar virgüllerle ayrılıyor, ama `KARE(f(1, 2))`'deki virgül bir ayırıcı değil.)

<details>
<summary>Cevaplar</summary>

**1** – `0x7fffffffffffffff`: `long` (`int`'e ve `unsigned`'a sığmıyor). `0x8000000000000000`: C'de `unsigned long`; MiniC'de bu tür olmadığı için "sabit hicbir MiniC tamsayi turune sigmiyor". `9223372036854775808`: onluk bir sabitin listesinde `unsigned long` yok (C99'dan beri), dolayısıyla hiçbir standart türe sığmıyor. Clang bunu yine de `unsigned long` olarak kabul edip "integer literal is too large to be represented in a signed integer type, interpreting as unsigned" uyarısı veriyor; MiniC reddediyor.

**2** – `"ab\0cd"` 5 bayt artı sondaki `\0`: `sizeof` 6. `"\x41" "BC"`: `A`, `B`, `C` artı `\0`: 4. İkisi de `6 4` yazdırıyor (`%d` yerine `%ld` kullanmak daha doğru, çünkü `sizeof`'un türü `long`). `"\x41BC"` ise lexer'da `onaltilik kacis 255'ten buyuk` hatası veriyor: `\x41BC` = 16828.

**3** – `2147483648` `int`'e sığmadığı için `long`, ve `-2147483648` da bir `long`. `INT_MIN`'in türü `int` olmalı; `(-2147483647 - 1)` iki `int` sabitinden `int` aritmetiğiyle `-2147483648`'i üretiyor. Fark ince ama gerçek: `sizeof(-2147483648)` 8, `sizeof(INT_MIN)` 4.

**4** – (a) `#define`'da adın hemen ardından (boşluksuz) `(` geliyorsa parametre adlarını oku. (b) Kullanımda, adın ardından `(` gelirse argümanları topla: parantez derinliğini sayarak, yalnızca derinlik 0'daki virgüllerde böl. (c) Gövdeyi kopyalarken her parametre adını argümanın token'larıyla değiştir, sonra sonucu yeniden tara. `KARE(a++)`, `((a++) * (a++))` olur: `a` iki kez artırılır, ve aynı ifadede iki kez değiştirildiği için davranış tanımsız. Makrolar fonksiyon değil, metin (token) değiştirme; bu yüzden C99 `inline` fonksiyonları, C++ ise `constexpr` ve şablonları önerir.

</details>

---

## Kaynaklar

- ISO/IEC 9899:2024, 6.4.4.1 ("Integer constants"), 6.4.4.4 ("Character constants"), 6.4.5 ("String literals"), 6.10 ("Preprocessing directives").
- Aho, Lam, Sethi ve Ullman, *Compilers* (2. baskı), Bölüm 3.
- Clang belgeleri, "Clang Preprocessor" ve `clang/lib/Lex/` (Lexer.cpp, Preprocessor.cpp, PPMacroExpansion.cpp).

**Sıradaki ders:** Hata konumu ve raporlama. Satır ve sütun takibi, Clang tarzı renkli hata mesajları ve altı çizili gösterim.
