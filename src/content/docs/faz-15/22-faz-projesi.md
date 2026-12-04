---
title: "15.22 Faz projesi: MiniC ön yüzü ve sanal makinesi"
description: "Fazın bitiş projesi: Ders 2.13'teki beş dosyalık sağlık hesaplayıcısının, tek satırına dokunulmadan MiniC'de derlenip kendi sanal makinemizde çalıştırılması; aynı girdiyle ağaç yorumlayıcısının, sanal makinenin ve Clang'ın birebir aynı çıktıyı vermesi ve girdinin bir sorunun ortasında kapanması; programın derleyicinin her aşamasından geçişinin sayıları (981 token, 512 düğüm, 605 komut, 2 ms); derleyicinin modül modül boyutu; fazın son test ve fark testi sonuçları; Faz 15'in özeti ve Faz 16'ya köprü."
---

Faz 2'nin sonunda, yalnızca `int` kullanarak bir sağlık hesaplayıcısı yazmıştık: menülü, hatalı girişe dayanıklı, beş dosyalı. O program o zamandan beri Clang ile derleniyordu. Bu derste onu **kendi derleyicimizle** derleyip **kendi sanal makinemizde** çalıştırıyoruz. Faz 15'in bütün aşamaları, lexer'dan sanal makineye, gerçek bir program üzerinde birlikte çalışacak.

---

## 1. Program

Ders 2.13'ün beş dosyası (`io.h`, `io.c`, `health.h`, `health.c`, `main.c`), tek dosyada art arda. Kodun kendisine dokunulmadı: yalnızca başlık korumaları (`#ifndef IO_H`...) ve kendi başlıklarımızı içeren `#include "..."` satırları çıkarıldı, çünkü MiniC tek dosyalı programları derliyor.

<details>
<summary>testler/vki.c (204 satır)</summary>

```c
/* vki.c: Ders 2.13'teki saglik hesaplayicisi, bes dosya tek dosyada birlestirilmis.
   Kodun kendisine dokunulmadi: yalnizca baslik korumalari ve #include "..." satirlari cikarildi. */
#include <stdio.h>

/* ---- io.h ---- */
#define READ_OK 1
#define READ_INVALID 0
#define READ_EOF -1

struct ReadResult {
    int status;
    int value;
};

void print_fixed2(int value_x100);
struct ReadResult read_int(void);

/* ---- health.h ---- */
#define MALE 1
#define FEMALE 2

int bmi_x100(int weight_kg, int height_cm);
int ideal_weight(int height_cm, int sex);
int daily_calories(int weight_kg, int height_cm, int age, int sex, int activity);

/* ---- io.c ---- */

void print_fixed2(int value_x100) {
    printf("%d,%02d", value_x100 / 100, value_x100 % 100);
}

static void skip_line(void) {
    int c = getchar();
    while (c != '\n' && c != EOF) {
        c = getchar();
    }
}

struct ReadResult read_int(void) {
    struct ReadResult result = {READ_INVALID, 0};
    int value;
    int count = scanf("%9d", &value);
    if (count == EOF) {
        result.status = READ_EOF;
        return result;
    }
    if (count == 0) {
        skip_line();
        return result;
    }
    int c = getchar();
    while (c == ' ' || c == '\t') {
        c = getchar();
    }
    if (c != '\n' && c != EOF) {
        skip_line();
        return result;
    }
    result.status = READ_OK;
    result.value = value;
    return result;
}

/* ---- health.c ---- */
int bmi_x100(int weight_kg, int height_cm) {
    return weight_kg * 1000000 / (height_cm * height_cm);
}

int ideal_weight(int height_cm, int sex) {
    int base = height_cm - 100;
    if (sex == MALE) {
        return base * 90 / 100;
    }
    return base * 85 / 100;
}

int daily_calories(int weight_kg, int height_cm, int age, int sex, int activity) {
    int bmr_x100 = 1000 * weight_kg + 625 * height_cm - 500 * age;
    if (sex == MALE) {
        bmr_x100 += 500;
    } else {
        bmr_x100 -= 16100;
    }
    int factor_x1000;
    switch (activity) {
        case 1: factor_x1000 = 1200; break;
        case 2: factor_x1000 = 1375; break;
        case 3: factor_x1000 = 1550; break;
        case 4: factor_x1000 = 1725; break;
        default: factor_x1000 = 1900; break;
    }
    return bmr_x100 / 100 * factor_x1000 / 1000;
}

/* ---- main.c ---- */

static int ask(int min, int max) {
    while (1) {
        struct ReadResult r = read_int();
        if (r.status == READ_EOF) {
            return -1;
        }
        if (r.status == READ_OK && r.value >= min && r.value <= max) {
            return r.value;
        }
        printf("Lütfen %d ile %d arasında bir sayı gir: ", min, max);
    }
}

static int show_bmi(void) {
    printf("Boyun (cm): ");
    int height = ask(100, 250);
    if (height < 0) {
        return 0;
    }
    printf("Kilon (kg): ");
    int weight = ask(20, 300);
    if (weight < 0) {
        return 0;
    }

    int bmi = bmi_x100(weight, height);
    printf("Vücut kitle indeksin: ");
    print_fixed2(bmi);
    if (bmi < 1850) {
        printf(" (zayıf)\n");
    } else if (bmi < 2500) {
        printf(" (normal)\n");
    } else if (bmi < 3000) {
        printf(" (fazla kilolu)\n");
    } else {
        printf(" (obez)\n");
    }
    return 1;
}

static int show_ideal_weight(void) {
    printf("Boyun (cm): ");
    int height = ask(100, 250);
    if (height < 0) {
        return 0;
    }
    printf("Cinsiyetin (1: erkek, 2: kadın): ");
    int sex = ask(MALE, FEMALE);
    if (sex < 0) {
        return 0;
    }

    printf("İdeal kilon: yaklaşık %d kg\n", ideal_weight(height, sex));
    return 1;
}

static int show_calories(void) {
    printf("Kilon (kg): ");
    int weight = ask(20, 300);
    if (weight < 0) {
        return 0;
    }
    printf("Boyun (cm): ");
    int height = ask(100, 250);
    if (height < 0) {
        return 0;
    }
    printf("Yaşın: ");
    int age = ask(10, 100);
    if (age < 0) {
        return 0;
    }
    printf("Cinsiyetin (1: erkek, 2: kadın): ");
    int sex = ask(MALE, FEMALE);
    if (sex < 0) {
        return 0;
    }
    printf("Hareket düzeyin (1: çok az, 2: az, 3: orta, 4: yüksek, 5: çok yüksek): ");
    int activity = ask(1, 5);
    if (activity < 0) {
        return 0;
    }

    printf("Günlük kalori ihtiyacın: yaklaşık %d kcal\n", daily_calories(weight, height, age, sex, activity));
    return 1;
}

int main(void) {
    printf("=== Sağlık Hesaplayıcı ===\n");
    int running = 1;
    while (running) {
        printf("\n1) Vücut kitle indeksi\n");
        printf("2) İdeal kilo\n");
        printf("3) Günlük kalori ihtiyacı\n");
        printf("0) Çıkış\n");
        printf("Seçimin: ");

        switch (ask(0, 3)) {
            case 1: running = show_bmi(); break;
            case 2: running = show_ideal_weight(); break;
            case 3: running = show_calories(); break;
            default: running = 0; break;
        }
    }
    printf("Görüşmek üzere!\n");
    return 0;
}
```

</details>

Bu program, MiniC'nin desteklemesi gereken her şeyi içeriyor: `#define` sabitleri (Ders 15.4), bir struct'ı değerle döndüren bir fonksiyon (`read_int`, Ders 15.19), `static` fonksiyonlar, `switch` ve `default`, `scanf`'in dönüş değeri ve `EOF` (önceden tanımlı makro), `%02d` biçimi, ve UTF-8 Türkçe karakterli dizgiler.

---

## 2. Çalıştırmak

Bir oturumun girdisi:

```
$ cat testler/vki.girdi
1
175
70
2
abc
175
1
3
70
175
30
1
3
1
300
250
150
0
```

Önce vücut kitle indeksi (175 cm, 70 kg), sonra ideal kilo ama bir geçersiz giriş (`abc`) ile, sonra kalori ihtiyacı, sonra yine vücut kitle indeksi ama aralık dışı bir boyla (300), ve çıkış.

```
$ ./minic testler/vki.c < testler/vki.girdi
=== Sağlık Hesaplayıcı ===

1) Vücut kitle indeksi
2) İdeal kilo
3) Günlük kalori ihtiyacı
0) Çıkış
Seçimin: Boyun (cm): Kilon (kg): Vücut kitle indeksin: 22,85 (normal)

1) Vücut kitle indeksi
2) İdeal kilo
3) Günlük kalori ihtiyacı
0) Çıkış
Seçimin: Boyun (cm): Lütfen 100 ile 250 arasında bir sayı gir: Cinsiyetin (1: erkek, 2: kadın): İdeal kilon: yaklaşık 67 kg

1) Vücut kitle indeksi
2) İdeal kilo
3) Günlük kalori ihtiyacı
0) Çıkış
Seçimin: Kilon (kg): Boyun (cm): Yaşın: Cinsiyetin (1: erkek, 2: kadın): Hareket düzeyin (1: çok az, 2: az, 3: orta, 4: yüksek, 5: çok yüksek): Günlük kalori ihtiyacın: yaklaşık 2554 kcal

1) Vücut kitle indeksi
2) İdeal kilo
3) Günlük kalori ihtiyacı
0) Çıkış
Seçimin: Boyun (cm): Lütfen 100 ile 250 arasında bir sayı gir: Kilon (kg): Vücut kitle indeksin: 24,00 (normal)

1) Vücut kitle indeksi
2) İdeal kilo
3) Günlük kalori ihtiyacı
0) Çıkış
Seçimin: Görüşmek üzere!
```

Ders 2.13'teki değerler: 22,85, 67 kg, 2554 kcal. Aynı girdi, üç farklı çalıştırma yolu:

```
$ ./minic testler/vki.c < testler/vki.girdi > v1
$ clang -o vki testler/vki.c && ./vki < testler/vki.girdi > v2
$ ./minic -yorumla testler/vki.c < testler/vki.girdi > v3
$ diff v1 v2 && echo "sanal makine == clang: ayni"; diff v1 v3 && echo "sanal makine == agac yorumlayicisi: ayni"
sanal makine == clang: ayni
sanal makine == agac yorumlayicisi: ayni
```

Ders 2.13'ün en ince gereksinimi, girdinin bir sorunun **ortasında** kapanmasına dayanıklılıktı (Ctrl+D). Girdi, boy sorusuna cevap verildikten sonra bitiyor:

```
$ printf '1\n175\n' | ./minic testler/vki.c
=== Sağlık Hesaplayıcı ===

1) Vücut kitle indeksi
2) İdeal kilo
3) Günlük kalori ihtiyacı
0) Çıkış
Seçimin: Boyun (cm): Kilon (kg): Görüşmek üzere!
```

`scanf`, MiniC'nin yerleşik sürümünde de `EOF`'u (-1) döndürüyor, `read_int` bunu `READ_EOF` olarak bildiriyor, `ask` -1 döndürüyor, `show_bmi` 0 döndürüyor, ve `main`'in döngüsü bitiyor. Faz 2'de Clang için yazdığımız hata yolu, hiç değişmeden MiniC'de de çalışıyor.

---

## 3. Aşamalar, sayılarla

| aşama | çıktı | `vki.c` için |
|---|---|---|
| kaynak | | 204 satır, 4996 bayt |
| lexer (15.3–15.4) | token'lar | 981 token (dosya sonu dahil) |
| parser (15.6–15.10) | AST | 512 düğüm |
| semantik analiz (15.13–15.17) | tipli AST | 620 düğüm (eklenen `YUKLE`, `DONUSUM`, `CURUME`'lerle) |
| kod üretici (15.20) | bytecode | 605 komut |

Tipli ağaç ayrıştırıcınınkinden yaklaşık %20 büyük: Ders 15.16'da C'nin örtük işlemlerini açık düğümlere çevirmenin bedeli. Bütün derleme (dosyayı okumak, dört aşama, bytecode'u yazdırmak):

```
$ ./minic -bc testler/vki.c > /dev/null       # 10 kez calistirilip en kisa sure
en kisa 10 calistirma: 2.3 ms
```

Birkaç milisaniye. Aynı dosyayı yalnızca ayrıştırıp denetlemek (`clang -fsyntax-only`) Clang'da yaklaşık 30 ms sürüyor; Clang'ın ön yüzü çok daha büyük bir dili (bütün C, `<stdio.h>`'nin binlerce satırı) ve çok daha fazla denetimi işliyor.

---

## 4. Derleyici

Fazın sonunda MiniC derleyicisi:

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

| modül | satır | dersler |
|---|---|---|
| `lexer.c` | 346 | 15.3, 15.4 |
| `hata.c` | 122 | 15.5 |
| `parser.c` | 640 | 15.6–15.10 |
| `ast.c` | 102 | 15.8 |
| `tip.c`, `sema.c` | 886 | 15.13–15.17 |
| `bellek.c`, `yorumla.c` | 401 | 15.19 |
| `bytecode.c`, `bytecode.h`, `vm.c`, `vm_govde.h` | 512 | 15.20, 15.21 |

Bir C alt kümesi için tam bir ön yüz, bir ağaç yorumlayıcısı ve hesaplanmış `goto`'lu bir sanal makine, sürücü (`main.c`) ve ortak başlık (`minic.h`) dahil 3 300 satırın altında. Karşılaştırma için: Clang'ın ön yüzü (`clang/lib/Lex`, `Parse`, `Sema`, `AST`) yaklaşık 1 milyon satır C++.

Ve son kez test düzeni:

```
$ ./test.sh
8 test gecti, 0 test kaldi
$ python3 fuzz.py 150
150 rastgele program, 0 fark
```

---

## 5. Faz 15'in özeti

| ders | kavram | MiniC'de | ölçtüğümüz |
|---|---|---|---|
| 15.1 | derleyicinin aşamaları | `main.c`: her aşama bir bayrak | |
| 15.2 | dil tanımı, test düzeni | EBNF, `test.sh`, `fuzz.py` | Clang'a karşı 0 fark |
| 15.3 | lexer: DFA, trie, kıyım | `lexer.c` | saniyede 30 milyondan fazla token |
| 15.4 | sabitler, kaçışlar, ön işlemci | `sayi_oku`, `#define` | 20 sabitin türü Clang'la aynı |
| 15.5 | hata mesajları | `hata.c` | Clang'ınkiyle aynı biçim |
| 15.6 | özyinelemeli iniş, LL(1) | `ll1.c`, `inis.c` | |
| 15.7 | Pratt ayrıştırıcısı | `ifade_bp` | |
| 15.8 | AST tasarımı | `ast.c`, arena | 176 B'lık düğüm |
| 15.9 | deyimler, bildiriciler | `deyim`, `bildirici` | |
| 15.10 | hata kurtarma | panik modu | 200 bozulmanın 155'inde tek hata |
| 15.11 | LR kuramı | `lr.c` | Dragon Book'un tabloları |
| 15.12 | ayrıştırıcı üreteçleri | flex/bison, ANTLR | elle yazılan en hızlısı |
| 15.13 | ad çözümleme | sembol tablosu | |
| 15.14 | tip kuramı | `tipler.c` | 59 439 terimde 0 ihlal |
| 15.15 | tip denetimi | yükseltme, dönüşümler | |
| 15.16 | örtük dönüşümler | `YUKLE`, `CURUME`, `DONUSUM` | Clang'ın `ImplicitCastExpr`'leriyle aynı |
| 15.17 | bileşik tipler, yerleşim | `struct_yerlesim` | 320 struct'ta Clang'la aynı |
| 15.18 | tip çıkarımı | `hm.c` | |
| 15.19 | ağaç yorumlayıcısı | `yorumla.c` | |
| 15.20 | bytecode | `bytecode.c` | |
| 15.21 | sanal makine | `vm.c` | komut başına ~1 ns |
| 15.22 | faz projesi | `vki.c` | Ders 2.13 değişmeden çalışıyor |

Faz 16'da ön yüzün ürettiği tipli ağacı bir **ara temsile** (üç adresli kod, temel bloklar, SSA) çevirip üzerinde **optimizasyonlar** yapacağız: sabit yayılımı, ölü kod silme, döngü dönüşümleri. Ders 15.21'deki `KES4`'lerin ve `YEREL_ADR` + `OKU4` çiftlerinin çoğu orada ortadan kalkacak. MiniC'nin bu fazdaki ön yüzü, Faz 16'nın, ve Faz 18'deki DSL derleyicilerinin girişi olarak kalacak.

---

## 6. Tam kaynak

Derslerde derleyicinin her dosyası parça parça gösterildi. Bütün dosyalar, bu fazın sonundaki halleriyle, aşağıda. Bir klasöre koyup `make` ile derlenebilir; `make hata-ayikla` aynı derleyiciyi AddressSanitizer ve UndefinedBehaviorSanitizer ile derliyor (Ders 2.12). Test programları `testler/` klasöründe (Ders 15.2); `vki.c` yukarıda, bölüm 1'de.

<details>
<summary>Makefile</summary>

```makefile
# Makefile: MiniC derleyicisi. "make" hizli surumu, "make hata-ayikla" sanitizer'li surumu derler.
KAYNAKLAR = main.c hata.c lexer.c tip.c ast.c parser.c sema.c bellek.c yorumla.c bytecode.c vm.c
BASLIKLAR = minic.h bytecode.h vm_govde.h

minic: $(KAYNAKLAR) $(BASLIKLAR)
	clang -std=gnu11 -O2 -Wall -Wextra -o $@ $(KAYNAKLAR)

hata-ayikla: $(KAYNAKLAR) $(BASLIKLAR)
	clang -std=gnu11 -g -Wall -Wextra -fsanitize=address,undefined -o minic $(KAYNAKLAR)

test: minic
	./test.sh

.PHONY: hata-ayikla test
```

</details>

<details>
<summary>minic.h</summary>

```c
/* minic.h: MiniC derleyicisinin ortak tanimlari. */
#ifndef MINIC_H
#define MINIC_H
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

/* ---- konum ---- */
typedef struct { int satir, sutun, ofset, uzunluk; } Konum;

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

/* ---- kaynak ve hatalar (hata.c) ---- */
typedef struct { const char *ad; const char *metin; int boy; } Kaynak;
extern Kaynak kaynak;
extern int hata_sayisi, uyari_sayisi;
extern bool renkli;
void hata(Konum k, const char *bicim, ...);
void hata_aralikli(Konum imlec, Konum a, Konum b, const char *bicim, ...);
void hata_duzeltmeli(Konum k, const char *ekle, const char *bicim, ...);
void uyari(Konum k, const char *bicim, ...);
void not_(Konum k, const char *bicim, ...);
void *arena_al(size_t boy);                    /* hic serbest birakilmayan bellek */
char *arena_kopya(const char *s, int n);

/* ---- lexer (lexer.c) ---- */
Token *tokenlere_ayir(int *n);                 /* kaynak'i okur; sonda T_SON */
int64_t sayi_cevir(const char *s, int taban, bool *tasti);

/* ---- tipler (tip.c) ---- */
typedef enum { TP_VOID, TP_CHAR, TP_INT, TP_UNSIGNED, TP_LONG, TP_ISARETCI, TP_DIZI, TP_STRUCT, TP_FONK } TipTur;
typedef struct Tip Tip;
typedef struct Uye { char *ad; Tip *tip; int ofset; Konum k; struct Uye *sonraki; } Uye;
typedef struct Param { char *ad; Tip *tip; Konum k; int ofset; struct Param *sonraki; } Param;  /* ofset: cercevedeki yeri */
struct Tip {
    TipTur tur;
    int boyut, hiza;
    Tip *taban;             /* isaretci ve dizi: gosterilen/eleman tipi; fonk: donus tipi */
    int uzunluk;            /* dizi: eleman sayisi (-1: bilinmiyor) */
    char *ad;               /* struct etiketi */
    Uye *uyeler;            /* struct */
    bool tam;               /* struct govdesi goruldu mu */
    Param *paramlar;        /* fonk */
    int param_sayisi;
    bool degisken_arg;      /* printf gibi ... */
};
extern Tip *tip_void, *tip_char, *tip_int, *tip_unsigned, *tip_long;
extern Tip *tip_hata;                          /* tipi belirlenemeyen ifadeler: sonraki denetimler susar */
Tip *isaretci(Tip *taban);
Tip *dizi(Tip *eleman, int n);
bool tamsayi_mi(Tip *t);
bool skaler_mi(Tip *t);                         /* tamsayi ya da isaretci */
bool isaretli_mi(Tip *t);
int  derece(Tip *t);                            /* tamsayi donusum derecesi */
bool ayni_tip(Tip *a, Tip *b);
void tip_yaz(Tip *t, char *tampon, int boy);   /* "int *[3]" gibi */
const char *tip_metni(Tip *t);                  /* dongusel tampon kullanir */

/* ---- AST (ast.c) ---- */
typedef enum {
    /* ifadeler */
    D_SAYI, D_DIZGI, D_AD, D_IKILI, D_TEKLI, D_ADRES, D_ICERIK, D_ATAMA, D_BILESIK,
    D_ONEK, D_SONEK, D_MANTIK_VE, D_MANTIK_VEYA, D_KOSUL, D_CAGRI, D_INDIS, D_UYE, D_OK,
    D_SIZEOF_TIP, D_SIZEOF_IFADE, D_CAST,
    D_YUKLE, D_DONUSUM, D_CURUME,              /* yalnizca semantik analizin ekledikleri */
    D_VIRGUL,
    /* deyimler */
    D_BLOK, D_IFADE_DEYIMI, D_EGER, D_IKEN, D_YAP, D_ICIN, D_DON, D_KIR, D_DEVAM,
    D_SECIM, D_DURUM, D_VARSAYILAN, D_BOS, D_YEREL,
    /* ust duzey */
    D_FONKSIYON, D_GLOBAL, D_STRUCT_TANIMI,
    D_TUR_SAYISI
} DugumTur;

typedef struct Sembol Sembol;
typedef struct Dugum Dugum;
struct Dugum {
    DugumTur tur;
    Konum k;
    Tip *tip;               /* ifadeler: semantik analizden sonra; bildirimler: bildirilen tip */
    TokTur islec;           /* D_IKILI, D_TEKLI, D_BILESIK, D_ONEK, D_SONEK */
    Konum ik;               /* ikili islecler: islecin kendi konumu (hata mesajlarinda imlec) */
    Dugum *a, *b, *c, *d;   /* cocuklar */
    Dugum *sonraki;         /* listeler: deyimler, argumanlar, ust duzey */
    int64_t deger;          /* D_SAYI; D_DIZGI: veri bolgesindeki adres */
    char *ad;               /* D_AD, D_UYE, D_OK, D_CAGRI, bildirimler */
    char *metin; int uzunluk;  /* D_DIZGI */
    Sembol *sembol;         /* D_AD ve bildirimler: semantik analizden sonra */
    Uye *uye;               /* D_UYE */
    Param *paramlar;        /* D_FONKSIYON */
    Dugum *ilk_deger;       /* D_YEREL, D_GLOBAL: ilklendirici (D_BLOK ise { ... } listesi) */
    int cerceve_boyu;       /* D_FONKSIYON: semantik analizden sonra */
    int gecici;             /* D_CAGRI: struct donduren cagrinin gecici yeri (cerceve ofseti) */
    Tip *islem_tipi;        /* D_BILESIK: islemin yapildigi tip; D_ONEK/D_SONEK: adim (isaretcide eleman boyu) */
};
Dugum *dugum(DugumTur tur, Konum k);
extern const char *DUGUM_ADLARI[D_TUR_SAYISI];
void agac_yaz(Dugum *d, bool tipli);           /* ust duzey listesini agac olarak yazar */

/* ---- parser (parser.c) ---- */
Dugum *ayristir(Token *t, int n);              /* ust duzey bildirimlerin listesi */
extern bool iz_pratt;                          /* -pratt: ifade ayristirmanin izini yaz */

/* ---- semantik analiz (sema.c) ---- */
typedef enum { SM_DEGISKEN, SM_FONKSIYON, SM_YERLESIK } SembolTur;
struct Sembol {
    char *ad;
    SembolTur tur;
    Tip *tip;
    Konum k;
    bool yerel;             /* yerel degisken ya da parametre: adres = cerceve + ofset */
    int ofset;              /* yerel: cerceve ofseti; global: veri bolgesindeki adres */
    int derinlik;           /* kapsam derinligi (0: global) */
    Dugum *govde;           /* fonksiyon: tanimi (yoksa NULL) */
    int no;                 /* fonksiyon numarasi / yerlesik numarasi */
    Sembol *golgeledigi;    /* ayni adin dis kapsamdaki sembolu */
    Sembol *kapsam_sonraki; /* ayni kapsamdaki bir sonraki sembol */
    Sembol *kova_sonraki;   /* kiyim tablosunda ayni kovadaki bir sonraki ad */
};
void anlamlandir(Dugum *program);
extern bool iz_adlar;                          /* -adlar: her ad kullaniminin hangi bildirime baglandigini yaz */
extern bool iz_yerlesim;                       /* -yerlesim: struct duzenlerini yaz */
extern Sembol *fonksiyonlar[1024];             /* numarasina gore tanimli fonksiyonlar */
extern int fonksiyon_sayisi;
extern Sembol *ana_fonksiyon;                  /* main */

/* ---- bellek modeli (bellek.c) ----
   Yorumlayici ve sanal makine ayni duz bayt dizisini kullanir:
   [0, 4096): bos (NULL), [4096, ...): global veri ve dizgi sabitleri, sonra yigin, en ustte yigin (heap). */
enum { BELLEK_BOYU = 64 << 20, VERI_BASI = 4096 };
extern uint8_t *bellek;
extern int veri_sonu;                          /* global veri bolgesinin sonu */
int  veri_ayir(int boyut, int hiza);           /* global veri bolgesinde yer ayirir */
int64_t bellek_oku(int64_t adres, Tip *t);
void bellek_yaz(int64_t adres, Tip *t, int64_t deger);
int64_t donustur(int64_t deger, Tip *hedef);   /* tamsayiyi hedef tipin genisligine indirger */
/* Ikili islemlerin tek tanimi: yorumlayici, sanal makine ve sabit katlama hep bunu kullaniyor.
   x ve y, t tipinde "kanonik" degerler (int: 32 bitten isaret genisletilmis, unsigned: sifir genisletilmis). */
int64_t aritmetik(TokTur islec, int64_t x, int64_t y, Tip *t, bool *sifira_bolme);
void bellek_hata(const char *bicim, ...);
void adres_denetle(int64_t adres, int boy);

/* yerlesik fonksiyonlar */
enum { Y_PRINTF, Y_SCANF, Y_PUTCHAR, Y_GETCHAR, Y_MALLOC, Y_FREE, Y_EXIT, Y_SAYISI };
int64_t yerlesik_cagir(int no, int64_t *arg, int n);

/* ---- yorumlayici, bytecode, VM ---- */
int yorumla(Dugum *program);                   /* main'in donus degeri */
typedef struct Kod Kod;
Kod *bytecode_uret(Dugum *program);
void bytecode_yaz(Kod *kod, const char *yalniz);
int vm_calistir(Kod *kod);
#endif
```

</details>

<details>
<summary>main.c</summary>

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

</details>

<details>
<summary>hata.c</summary>

```c
/* hata.c: clang tarzi hata mesajlari ve arena. */
#include <stdarg.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "minic.h"

Kaynak kaynak;
int hata_sayisi, uyari_sayisi;
bool renkli;

/* ---- renkler ---- */
#define KALIN   (renkli ? "\033[1m" : "")
#define KIRMIZI (renkli ? "\033[1;31m" : "")
#define MOR     (renkli ? "\033[1;35m" : "")
#define CAMGOBEGI (renkli ? "\033[1;36m" : "")
#define YESIL   (renkli ? "\033[1;32m" : "")
#define SIFIRLA (renkli ? "\033[0m" : "")

/* ---- kaynak satirini ve altini cizmeyi yazmak ----
   imlec: '^' konacak yer; araliklar: '~' ile altlari cizilecek kaynak parcalari (ayni satirdaysa);
   duzeltme: imlecin altina yazilacak oneri (orn. eksik ';'). */
static void satiri_goster(Konum imlec, const Konum *araliklar, int n, const char *duzeltme) {
    const char *bas = kaynak.metin + imlec.ofset;
    while (bas > kaynak.metin && bas[-1] != '\n') bas--;
    const char *son = kaynak.metin + imlec.ofset;
    while (*son && *son != '\n') son++;
    int sb = (int)(bas - kaynak.metin), boy = (int)(son - bas);
    fprintf(stderr, "%5d | %.*s\n", imlec.satir, boy, bas);
    /* alt satir: her kaynak baytina karsilik bir isaret; sekmeler aynen kalir ki hizalama bozulmasin */
    char alt[1024];
    int m = boy + 1 < (int)sizeof alt ? boy + 1 : (int)sizeof alt - 1;
    for (int i = 0; i < m; i++) alt[i] = i < boy && bas[i] == '\t' ? '\t' : ' ';
    for (int j = 0; j < n; j++)
        for (int i = araliklar[j].ofset - sb; i < araliklar[j].ofset - sb + araliklar[j].uzunluk; i++)
            if (i >= 0 && i < m) alt[i] = '~';
    int ik = imlec.ofset - sb;
    for (int i = ik + 1; i < ik + imlec.uzunluk && i < m; i++) alt[i] = '~';
    if (ik >= 0 && ik < m) alt[ik] = '^';
    int sonu = m;
    while (sonu > 0 && (alt[sonu - 1] == ' ' || alt[sonu - 1] == '\t')) sonu--;
    fprintf(stderr, "      | ");
    for (int i = 0; i < sonu; i++) {
        bool isaret = alt[i] == '^' || alt[i] == '~';
        if (isaret) fprintf(stderr, "%s%c%s", YESIL, alt[i], SIFIRLA); else fputc(alt[i], stderr);
    }
    fputc('\n', stderr);
    if (duzeltme) {
        fprintf(stderr, "      | ");
        for (int i = 0; i < ik && i < m; i++) fputc(alt[i] == '\t' ? '\t' : ' ', stderr);
        fprintf(stderr, "%s%s%s\n", YESIL, duzeltme, SIFIRLA);
    }
}

static void mesaj(Konum k, const Konum *araliklar, int n, const char *duzeltme,
                  const char *tur, const char *renk, const char *bicim, va_list ap) {
    fprintf(stderr, "%s%s:%d:%d: %s%s:%s %s", KALIN, kaynak.ad, k.satir, k.sutun, renk, tur, SIFIRLA, KALIN);
    vfprintf(stderr, bicim, ap);
    fprintf(stderr, "%s\n", SIFIRLA);
    satiri_goster(k, araliklar, n, duzeltme);
}

static void hata_sayaci(void) {
    if (++hata_sayisi >= 20) { fprintf(stderr, "cok fazla hata, duruluyor\n"); exit(1); }
}

void hata(Konum k, const char *bicim, ...) {
    va_list ap; va_start(ap, bicim);
    mesaj(k, NULL, 0, NULL, "hata", KIRMIZI, bicim, ap);
    va_end(ap);
    hata_sayaci();
}

/* ikili bir islecin hatasi: imlec islecte, iki islenenin alti cizili */
void hata_aralikli(Konum imlec, Konum a, Konum b, const char *bicim, ...) {
    Konum r[2] = { a, b };
    va_list ap; va_start(ap, bicim);
    mesaj(imlec, r, 2, NULL, "hata", KIRMIZI, bicim, ap);
    va_end(ap);
    hata_sayaci();
}

/* eksik bir token: imlecin altina eklenmesi gereken metni yaz */
void hata_duzeltmeli(Konum k, const char *ekle, const char *bicim, ...) {
    va_list ap; va_start(ap, bicim);
    mesaj(k, NULL, 0, ekle, "hata", KIRMIZI, bicim, ap);
    va_end(ap);
    hata_sayaci();
}

void uyari(Konum k, const char *bicim, ...) {
    va_list ap; va_start(ap, bicim);
    mesaj(k, NULL, 0, NULL, "uyari", MOR, bicim, ap);
    va_end(ap);
    uyari_sayisi++;
}

void not_(Konum k, const char *bicim, ...) {
    va_list ap; va_start(ap, bicim);
    mesaj(k, NULL, 0, NULL, "not", CAMGOBEGI, bicim, ap);
    va_end(ap);
}

/* ---- arena (Ders 4.28): derleyici bellegi hic serbest birakmiyor ---- */
void *arena_al(size_t boy) {
    static char *blok; static size_t kalan;
    boy = (boy + 15) & ~(size_t)15;
    if (boy > kalan) {
        size_t n = boy > (1 << 20) ? boy : (1 << 20);
        blok = malloc(n); kalan = n;
        if (!blok) { perror("malloc"); exit(1); }
    }
    void *p = blok; blok += boy; kalan -= boy;
    memset(p, 0, boy);
    return p;
}

char *arena_kopya(const char *s, int n) {
    char *p = arena_al(n + 1);
    memcpy(p, s, n); p[n] = 0;
    return p;
}
```

</details>

<details>
<summary>lexer.c</summary>

```c
/* lexer.c: MiniC kaynagini token dizisine ceviren elle yazilmis lexer. */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "minic.h"

const char *TOKEN_ADLARI[T_TUR_SAYISI] = {
    "<son>", "AD", "SAYI", "DIZGI",
    "break", "case", "char", "continue", "default", "do", "else", "for", "if", "int",
    "long", "return", "sizeof", "static", "struct", "switch", "unsigned", "void", "while",
    "(", ")", "[", "]", "{", "}", ";", ",", ".", "->", "?", ":",
    "+", "-", "*", "/", "%", "&", "|", "^", "~", "!",
    "<", ">", "<=", ">=", "==", "!=", "&&", "||", "<<", ">>", "++", "--",
    "=", "+=", "-=", "*=", "/=", "%=", "&=", "|=", "^=", "<<=", ">>=",
};

/* ---- karakter siniflari ---- */
static bool harf(int c)  { return (c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z') || c == '_'; }
static bool rakam(int c) { return c >= '0' && c <= '9'; }
static bool hex(int c)   { return rakam(c) || (c >= 'a' && c <= 'f') || (c >= 'A' && c <= 'F'); }
static int  hex_deger(int c) { return rakam(c) ? c - '0' : (c | 0x20) - 'a' + 10; }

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

/* ---- tarayici durumu ---- */
static const char *p, *son;                    /* okunan yer ve bu taramanin sonu */
static int satir;
static const char *satir_basi;

static Konum konum(const char *bas) {
    return (Konum){ satir, (int)(bas - satir_basi) + 1, (int)(bas - kaynak.metin), (int)(p - bas) };
}

static void yeni_satir(void) { satir++; satir_basi = p; }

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

</details>

<details>
<summary>tip.c</summary>

```c
/* tip.c: MiniC tiplerinin temsili. Tipler bir graf: isaretci ve dizi bir taban tipi gosteriyor. */
#include <stdio.h>
#include <string.h>
#include "minic.h"

static Tip t_void = { .tur = TP_VOID, .boyut = 1, .hiza = 1 }, t_char = { .tur = TP_CHAR, .boyut = 1, .hiza = 1 },
           t_int = { .tur = TP_INT, .boyut = 4, .hiza = 4 }, t_unsigned = { .tur = TP_UNSIGNED, .boyut = 4, .hiza = 4 },
           t_long = { .tur = TP_LONG, .boyut = 8, .hiza = 8 }, t_hata = { .tur = TP_INT, .boyut = 4, .hiza = 4 };
Tip *tip_hata = &t_hata;
Tip *tip_void = &t_void, *tip_char = &t_char, *tip_int = &t_int, *tip_unsigned = &t_unsigned, *tip_long = &t_long;

Tip *isaretci(Tip *taban) {
    Tip *t = arena_al(sizeof *t);
    t->tur = TP_ISARETCI; t->boyut = t->hiza = 8; t->taban = taban;
    return t;
}

Tip *dizi(Tip *eleman, int n) {
    Tip *t = arena_al(sizeof *t);
    t->tur = TP_DIZI; t->taban = eleman; t->uzunluk = n;
    t->boyut = n < 0 ? 0 : eleman->boyut * n; t->hiza = eleman->hiza;
    return t;
}

bool tamsayi_mi(Tip *t) { return t->tur == TP_CHAR || t->tur == TP_INT || t->tur == TP_UNSIGNED || t->tur == TP_LONG; }
bool skaler_mi(Tip *t)  { return tamsayi_mi(t) || t->tur == TP_ISARETCI; }
bool isaretli_mi(Tip *t) { return t->tur != TP_UNSIGNED && t->tur != TP_ISARETCI; }

/* Ders 3.5: char < int = unsigned < long */
int derece(Tip *t) {
    switch (t->tur) { case TP_CHAR: return 1; case TP_INT: case TP_UNSIGNED: return 2; case TP_LONG: return 3; default: return 0; }
}

bool ayni_tip(Tip *a, Tip *b) {
    if (a == b) return true;
    if (a->tur != b->tur) return false;
    switch (a->tur) {
    case TP_ISARETCI: return ayni_tip(a->taban, b->taban);
    case TP_DIZI: return a->uzunluk == b->uzunluk && ayni_tip(a->taban, b->taban);
    case TP_STRUCT: return a == b;
    case TP_FONK: {
        if (!ayni_tip(a->taban, b->taban) || a->param_sayisi != b->param_sayisi || a->degisken_arg != b->degisken_arg) return false;
        for (Param *x = a->paramlar, *y = b->paramlar; x; x = x->sonraki, y = y->sonraki)
            if (!ayni_tip(x->tip, y->tip)) return false;
        return true;
    }
    default: return true;
    }
}

/* tipin okunabilir yazilisi: "int *", "char[4]", "int (int, char *)" */
static void yaz(Tip *t, char *b, int boy) {
    char ic[256];
    switch (t->tur) {
    case TP_VOID: snprintf(b, boy, "void"); break;
    case TP_CHAR: snprintf(b, boy, "char"); break;
    case TP_INT: snprintf(b, boy, "int"); break;
    case TP_UNSIGNED: snprintf(b, boy, "unsigned int"); break;
    case TP_LONG: snprintf(b, boy, "long"); break;
    case TP_STRUCT: snprintf(b, boy, "struct %s", t->ad); break;
    case TP_ISARETCI:
        yaz(t->taban, ic, sizeof ic);
        snprintf(b, boy, t->taban->tur == TP_ISARETCI ? "%s*" : "%s *", ic);
        break;
    case TP_DIZI:
        yaz(t->taban, ic, sizeof ic);
        if (t->uzunluk < 0) snprintf(b, boy, "%s[]", ic); else snprintf(b, boy, "%s[%d]", ic, t->uzunluk);
        break;
    case TP_FONK: {
        yaz(t->taban, ic, sizeof ic);
        int n = snprintf(b, boy, "%s (", ic);
        for (Param *p = t->paramlar; p && n < boy; p = p->sonraki) {
            yaz(p->tip, ic, sizeof ic);
            n += snprintf(b + n, boy - n, "%s%s", ic, p->sonraki || t->degisken_arg ? ", " : "");
        }
        if (n < boy) snprintf(b + n, boy - n, t->degisken_arg ? "...)" : t->paramlar ? ")" : "void)");
        break;
    }
    }
}

void tip_yaz(Tip *t, char *tampon, int boy) { yaz(t, tampon, boy); }

const char *tip_metni(Tip *t) {
    static char tampon[8][256];
    static int i;
    i = (i + 1) % 8;
    yaz(t, tampon[i], sizeof tampon[i]);
    return tampon[i];
}
```

</details>

<details>
<summary>ast.c</summary>

```c
/* ast.c: soyut sozdizimi agaci dugumleri ve agac yazdirma. */
#include <stdio.h>
#include <string.h>
#include "minic.h"

const char *DUGUM_ADLARI[D_TUR_SAYISI] = {
    "SAYI", "DIZGI", "AD", "IKILI", "TEKLI", "ADRES", "ICERIK", "ATAMA", "BILESIK",
    "ONEK", "SONEK", "VE", "VEYA", "KOSUL", "CAGRI", "INDIS", "UYE", "OK",
    "SIZEOF_TIP", "SIZEOF", "CAST",
    "YUKLE", "DONUSUM", "CURUME",
    "VIRGUL",
    "BLOK", "IFADE", "EGER", "IKEN", "YAP", "ICIN", "DON", "KIR", "DEVAM",
    "SECIM", "DURUM", "VARSAYILAN", "BOS", "YEREL",
    "FONKSIYON", "GLOBAL", "STRUCT",
};

/* ---- dugumler arenadan ayriliyor (Ders 8.21): tek tek serbest birakilmiyor ---- */
Dugum *dugum(DugumTur tur, Konum k) {
    Dugum *d = arena_al(sizeof *d);
    d->tur = tur;
    d->k = k;
    return d;
}

/* ---- her dugum turunun cocuklari ---- */
static int cocuklar(Dugum *d, Dugum **c) {
    int n = 0;
    switch (d->tur) {
    case D_BLOK:
        for (Dugum *x = d->a; x; x = x->sonraki) c[n++] = x;
        break;
    case D_CAGRI:
        for (Dugum *x = d->b; x; x = x->sonraki) c[n++] = x;
        break;
    case D_FONKSIYON:
        if (d->a) c[n++] = d->a;
        break;
    case D_YEREL: case D_GLOBAL:
        if (d->ilk_deger) c[n++] = d->ilk_deger;
        break;
    default:
        if (d->a) c[n++] = d->a;
        if (d->b) c[n++] = d->b;
        if (d->c) c[n++] = d->c;
        if (d->d) c[n++] = d->d;
    }
    return n;
}

static bool ifade_mi(Dugum *d) { return d->tur < D_BLOK; }

static void etiket(Dugum *d, bool tipli) {
    printf("%s", DUGUM_ADLARI[d->tur]);
    switch (d->tur) {
    case D_SAYI: printf(" %lld", (long long)d->deger); break;
    case D_DIZGI: {
        printf(" \"");
        for (int i = 0; i < d->uzunluk; i++) {
            int ch = (unsigned char)d->metin[i];
            if (ch == '\n') printf("\\n"); else if (ch == '"' || ch == '\\') printf("\\%c", ch);
            else if (ch < 32 || ch > 126) printf("\\x%02x", ch); else putchar(ch);
        }
        printf("\"");
        break;
    }
    case D_IKILI: case D_TEKLI: case D_BILESIK: case D_ONEK: case D_SONEK:
        printf(" %s", TOKEN_ADLARI[d->islec]); break;
    case D_AD: printf(" %s", d->ad); if (d->deger) printf(" +%lld", (long long)d->deger); break;
    case D_UYE: case D_OK: case D_CAGRI: printf(" %s", d->ad); break;
    case D_FONKSIYON: case D_GLOBAL: case D_YEREL: case D_STRUCT_TANIMI: printf(" %s", d->ad); break;
    case D_SIZEOF_TIP: case D_CAST: printf(" (%s)", tip_metni(d->tip)); break;
    case D_DURUM: if (!d->a) printf(" %lld", (long long)d->deger); break;
    default: break;
    }
    if (d->tur == D_FONKSIYON || d->tur == D_GLOBAL || d->tur == D_YEREL || d->tur == D_STRUCT_TANIMI)
        printf(" '%s'", tip_metni(d->tip));
    else if (tipli && ifade_mi(d) && d->tip && d->tur != D_CAST && d->tur != D_SIZEOF_TIP)
        printf(" '%s'", tip_metni(d->tip));
    if (tipli && d->sembol && d->tur == D_AD)
        printf(" -> %d:%d", d->sembol->k.satir, d->sembol->k.sutun);
    if (tipli && (d->tur == D_YEREL || (d->tur == D_AD && d->sembol && d->sembol->tur == SM_DEGISKEN)) && d->sembol)
        printf(d->sembol->yerel ? " [cerceve+%d]" : " [veri %d]", d->sembol->ofset);
    if (tipli && d->tur == D_FONKSIYON && d->a) printf(" [cerceve %d bayt]", d->cerceve_boyu);
    printf("\n");
}

static void yaz(Dugum *d, const char *girinti, bool tipli) {
    etiket(d, tipli);
    Dugum *c[256];
    int n = cocuklar(d, c);
    for (int i = 0; i < n; i++) {
        bool son = i == n - 1;
        printf("%s%s", girinti, son ? "`-" : "|-");
        char yeni[512];
        snprintf(yeni, sizeof yeni, "%s%s", girinti, son ? "  " : "| ");
        yaz(c[i], yeni, tipli);
    }
}

void agac_yaz(Dugum *program, bool tipli) {
    for (Dugum *d = program; d; d = d->sonraki) yaz(d, "", tipli);
}
```

</details>

<details>
<summary>parser.c</summary>

```c
/* parser.c: MiniC icin ozyinelemeli inis ayristiricisi; ifadeler icin Pratt ayristiricisi. */
#include <stdarg.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "minic.h"

/* ---- token akisi ---- */
static Token *tk;
static int i;
static bool panik;                             /* bir sozdizim hatasindan sonra senkronize olana kadar */
bool iz_pratt;
static int iz_derinlik;

static Token *bak(void)   { return &tk[i]; }
static Token *sonraki(void) { return tk[i].tur == T_SON ? &tk[i] : &tk[i + 1]; }
static Token *ilerle(void) { Token *t = &tk[i]; if (t->tur != T_SON) i++; return t; }
static bool kabul(TokTur t) { if (tk[i].tur == t) { i++; return true; } return false; }

static const char *metni(Token *t) {            /* hata mesajlari icin tokenin kaynaktaki yazilisi */
    static char m[4][64]; static int j;
    if (t->tur == T_SON) return "dosya sonu";
    j = (j + 1) % 4;
    snprintf(m[j], sizeof m[j], "%.*s", t->k.uzunluk < 60 ? t->k.uzunluk : 60, kaynak.metin + t->k.ofset);
    return m[j];
}

static Konum kapsa(Konum a, Konum b) {          /* a'nin basindan b'nin sonuna */
    Konum k = a;
    if (b.ofset + b.uzunluk > a.ofset) k.uzunluk = b.ofset + b.uzunluk - a.ofset;
    return k;
}

static Konum onceki_son(void) {                 /* bir onceki tokenin hemen sonu */
    if (i == 0) return tk[0].k;
    Konum k = tk[i - 1].k;
    k.sutun += k.uzunluk; k.ofset += k.uzunluk; k.uzunluk = 1;
    return k;
}

/* ---- hatalar ve panik modu (Ders 15.10) ---- */
static void sozdizim_hatasi(Konum k, const char *bicim, ...) {
    if (panik) return;                          /* ayni hatanin yan etkilerini raporlama */
    panik = true;
    char m[256];
    va_list ap; va_start(ap, bicim); vsnprintf(m, sizeof m, bicim, ap); va_end(ap);
    hata(k, "%s", m);
}

static bool bekle(TokTur t, const char *nerede) {
    if (kabul(t)) return true;
    /* ; ) ] eksikse clang gibi bir onceki tokenin sonunu goster */
    if (t == P_NOKTALI || t == P_SAGPAR || t == P_SAGKOSE) {
        if (!panik) {                           /* clang gibi: eksik token'i nereye koyacagini da goster */
            panik = true;
            hata_duzeltmeli(onceki_son(), TOKEN_ADLARI[t], "'%s' bekleniyordu (%s)", TOKEN_ADLARI[t], nerede);
        }
        return false;
    }
    sozdizim_hatasi(bak()->k, "'%s' bekleniyordu (%s)", TOKEN_ADLARI[t], nerede);
    return false;
}

/* kapanmayan bir parantez icin: acildigi yeri de goster */
static void kapat(TokTur t, Konum acilis, const char *nerede) {
    int once = hata_sayisi;
    bekle(t, nerede);
    if (hata_sayisi > once) not_(acilis, "eslesmesi gereken '%s' burada", TOKEN_ADLARI[t - 1]);
}

static bool deyim_baslar(TokTur t) {
    switch (t) {
    case K_IF: case K_WHILE: case K_DO: case K_FOR: case K_RETURN: case K_BREAK: case K_CONTINUE:
    case K_SWITCH: case K_CASE: case K_DEFAULT: case K_INT: case K_CHAR: case K_LONG:
    case K_UNSIGNED: case K_VOID: case K_STRUCT: case P_SOLSUSLU:
        return true;
    default: return false;
    }
}

/* Senkronizasyon: ';'yi yutarak ya da '}' veya yeni bir deyimin basinda durarak toparlan. */
static void senkronize(int baslangic) {
    if (!panik) return;
    int derinlik = 0;                           /* atlanan parantezlerin icindeyken durma */
    while (bak()->tur != T_SON) {
        TokTur t = bak()->tur;
        if (derinlik == 0) {
            if (kabul(P_NOKTALI)) break;
            if (t == P_SAGSUSLU) { if (i == baslangic) i++; break; }
            if (i > baslangic && deyim_baslar(t) && t != P_SOLSUSLU) break;
        }
        if (t == P_SOLPAR || t == P_SOLKOSE || t == P_SOLSUSLU) derinlik++;
        else if ((t == P_SAGPAR || t == P_SAGKOSE || t == P_SAGSUSLU) && derinlik > 0) derinlik--;
        i++;
    }
    panik = false;
}

/* ---- tipler ---- */
typedef struct Etiket { char *ad; Tip *tip; struct Etiket *sonraki; } Etiket;
static Etiket *etiketler;                      /* struct etiketleri (MiniC'de hepsi global) */

static Tip *struct_bul(char *ad, Konum k) {
    for (Etiket *e = etiketler; e; e = e->sonraki) if (!strcmp(e->ad, ad)) return e->tip;
    Etiket *e = arena_al(sizeof *e);
    e->ad = ad;
    e->tip = arena_al(sizeof(Tip));
    e->tip->tur = TP_STRUCT; e->tip->ad = ad; e->tip->hiza = 1;
    e->sonraki = etiketler; etiketler = e;
    (void)k;
    return e->tip;
}

static bool tip_baslar(TokTur t) {
    return t == K_INT || t == K_CHAR || t == K_LONG || t == K_UNSIGNED || t == K_VOID || t == K_STRUCT;
}

static Dugum *ifade(void);
static Dugum *atama_ifadesi(void);
enum { B_DEGISKEN, B_UST, B_PARAM };          /* bildirici nerede: fonksiyon yalnizca ust duzeyde, adsizlik yalnizca parametrede */
static Tip *bildirici(Tip *taban, char **ad, Konum *k, int mod, Param **paramlar, bool *fonk);
static Dugum *struct_govdesi;                  /* son okunan struct tanimi (ust duzeyde raporlanir) */

static int64_t sabit_degerlendir(Dugum *d, bool *ok);

/* tip_belirteci := void | char | int | long [long] [int] | unsigned [int] | struct AD [ { uyeler } ] */
static Tip *tip_belirteci(void) {
    Token *t = ilerle();
    switch (t->tur) {
    case K_VOID: return tip_void;
    case K_CHAR: return tip_char;
    case K_INT: return tip_int;
    case K_LONG: kabul(K_LONG); kabul(K_INT); return tip_long;
    case K_UNSIGNED:
        if (bak()->tur == K_CHAR || bak()->tur == K_LONG) {
            sozdizim_hatasi(bak()->k, "MiniC'de 'unsigned %s' yok", TOKEN_ADLARI[bak()->tur]);
            ilerle();
        }
        kabul(K_INT);
        return tip_unsigned;
    case K_STRUCT: {
        Token *ad = bak();
        if (!bekle(T_AD, "'struct'tan sonra")) return tip_int;
        Tip *st = struct_bul(ad->metin, ad->k);
        if (kabul(P_SOLSUSLU)) {
            if (st->tam) hata(ad->k, "'struct %s' yeniden tanimlaniyor", ad->metin);
            Uye *ilk = NULL, **son = &ilk;
            while (bak()->tur != P_SAGSUSLU && bak()->tur != T_SON) {
                int bas = i;
                if (!tip_baslar(bak()->tur)) { sozdizim_hatasi(bak()->k, "bir uye bildirimi bekleniyordu"); senkronize(bas); continue; }
                Tip *taban = tip_belirteci();
                do {
                    Uye *u = arena_al(sizeof *u);
                    bool fonk;
                    u->tip = bildirici(taban, &u->ad, &u->k, B_DEGISKEN, NULL, &fonk);
                    *son = u; son = &u->sonraki;
                } while (kabul(P_VIRGUL));
                bekle(P_NOKTALI, "uye bildiriminden sonra");
                senkronize(bas);
            }
            bekle(P_SAGSUSLU, "struct govdesinin sonunda");
            st->uyeler = ilk;
            st->tam = true;
            Dugum *d = dugum(D_STRUCT_TANIMI, ad->k);
            d->ad = ad->metin; d->tip = st;
            struct_govdesi = d;
        }
        return st;
    }
    default:
        i--;
        sozdizim_hatasi(t->k, "bir tip bekleniyordu, '%s' geldi", metni(t));
        ilerle();
        return tip_int;
    }
}

/* ---- sabit ifadeler ---- */
/* Dizi boyutu gibi yerlerde: yalnizca sabitlerden ve islemlerden olusan bir ifade. */
static int64_t sabit_degerlendir(Dugum *d, bool *ok) {
    bool a_ok = true, b_ok = true;
    switch (d->tur) {
    case D_SAYI: return d->deger;
    case D_TEKLI: {
        int64_t v = sabit_degerlendir(d->a, ok);
        return d->islec == P_EKSI ? -v : d->islec == P_TILDE ? ~v : d->islec == P_UNLEM ? !v : v;
    }
    case D_IKILI: {
        int64_t x = sabit_degerlendir(d->a, &a_ok), y = sabit_degerlendir(d->b, &b_ok);
        if (!a_ok || !b_ok) { *ok = false; return 0; }
        switch (d->islec) {
        case P_ARTI: return x + y; case P_EKSI: return x - y; case P_YILDIZ: return x * y;
        case P_BOLU: if (y) return x / y; break;
        case P_YUZDE: if (y) return x % y; break;
        case P_SOLKAY: return x << y; case P_SAGKAY: return x >> y;
        default: break;
        }
        break;
    }
    default: break;
    }
    *ok = false;
    return 0;
}

/* ---- bildiriciler ---- */
/* bildirici := {'*'} AD { '[' sabit ']' }  |  {'*'} AD '(' parametreler ')'
   C'de bildirici bir ifadeye benzer: "int *a[3]" a'nin 3 elemanli bir isaretci dizisi oldugunu soyler. */
static Tip *bildirici(Tip *taban, char **ad, Konum *k, int mod, Param **paramlar, bool *fonk) {
    Tip *t = taban;
    *fonk = false;
    while (kabul(P_YILDIZ)) t = isaretci(t);
    if (bak()->tur == P_SOLPAR) {
        sozdizim_hatasi(bak()->k, "MiniC'de parantezli bildirici (orn. 'int (*p)[3]') yok");
        *ad = "?"; *k = bak()->k;
        return t;
    }
    Token *a = bak();
    if (a->tur != T_AD) {
        if (mod == B_PARAM) { *ad = NULL; *k = a->k; }   /* prototipte adsiz parametre: int f(int, char *) */
        else { sozdizim_hatasi(a->k, "bir ad bekleniyordu, '%s' geldi", metni(a)); *ad = "?"; *k = a->k; }
    } else { ilerle(); *ad = a->metin; *k = a->k; }

    if (bak()->tur == P_SOLPAR && mod != B_UST) {
        sozdizim_hatasi(bak()->k, "MiniC'de fonksiyonlar yalnizca ust duzeyde bildirilebilir");
        return t;
    }
    if (bak()->tur == P_SOLPAR) {               /* fonksiyon */
        ilerle();
        *fonk = true;
        Tip *ft = arena_al(sizeof *ft);
        ft->tur = TP_FONK; ft->taban = t; ft->boyut = ft->hiza = 1;
        Param *ilk = NULL, **son = &ilk;
        if (bak()->tur == K_VOID && sonraki()->tur == P_SAGPAR) ilerle();
        else if (bak()->tur != P_SAGPAR) {
            do {
                Param *p = arena_al(sizeof *p);
                Tip *pt = tip_belirteci();
                bool f2;
                p->tip = bildirici(pt, &p->ad, &p->k, B_PARAM, NULL, &f2);
                if (p->tip->tur == TP_DIZI) p->tip = isaretci(p->tip->taban);   /* dizi parametre isaretciye doner */
                *son = p; son = &p->sonraki;
                ft->param_sayisi++;
            } while (kabul(P_VIRGUL));
        }
        bekle(P_SAGPAR, "parametre listesinin sonunda");
        ft->paramlar = ilk;
        if (paramlar) *paramlar = ilk;
        return ft;
    }
    /* dizi boyutlari: a[2][3], 2 elemanli, her elemani 3 elemanli bir dizi */
    int boyutlar[8], n = 0;
    while (kabul(P_SOLKOSE)) {
        if (bak()->tur == P_SAGKOSE) { boyutlar[n++] = -1; ilerle(); continue; }
        Dugum *e = atama_ifadesi();
        bool ok = true;
        int64_t v = sabit_degerlendir(e, &ok);
        if (!ok) { hata(e->k, "dizi boyutu bir tamsayi sabiti olmali"); v = 1; }
        else if (v <= 0) { hata(e->k, "dizi boyutu pozitif olmali"); v = 1; }
        if (n < 8) boyutlar[n++] = (int)v;
        bekle(P_SAGKOSE, "dizi boyutundan sonra");
    }
    for (int j = n - 1; j >= 0; j--) t = dizi(t, boyutlar[j]);
    return t;
}

/* ---- ifadeler: Pratt ayristiricisi (Ders 15.7) ---- */
/* Ikili islecler icin (sol, sag) baglama gucleri. Sol birlesmeli: sag = sol + 1; sag birlesmeli: sag = sol. */
static bool ikili_guc(TokTur t, int *sol, int *sag) {
    int g;
    switch (t) {
    case P_VIRGUL: g = 1; break;
    case P_ESIT: case P_ARTIESIT: case P_EKSIESIT: case P_CARPESIT: case P_BOLESIT: case P_YUZDEESIT:
    case P_VEESIT: case P_VEYAESIT: case P_SAPKAESIT: case P_SOLKAYESIT: case P_SAGKAYESIT:
        *sol = 2; *sag = 2; return true;       /* sag birlesmeli */
    case P_SORU: *sol = 3; *sag = 3; return true;
    case P_VEYAVEYA: g = 4; break;
    case P_VEVE: g = 5; break;
    case P_VEYA: g = 6; break;
    case P_SAPKA: g = 7; break;
    case P_VE: g = 8; break;
    case P_ESITESIT: case P_ESITDEGIL: g = 9; break;
    case P_KUCUK: case P_BUYUK: case P_KE: case P_BE: g = 10; break;
    case P_SOLKAY: case P_SAGKAY: g = 11; break;
    case P_ARTI: case P_EKSI: g = 12; break;
    case P_YILDIZ: case P_BOLU: case P_YUZDE: g = 13; break;
    default: return false;
    }
    *sol = g; *sag = g + 1;
    return true;
}
enum { ONEK_GUC = 14, SONEK_GUC = 15 };

static void iz(const char *bicim, ...) {
    if (!iz_pratt) return;
    va_list ap; va_start(ap, bicim);
    printf("%*s", iz_derinlik * 2 - 2, "");
    vprintf(bicim, ap);
    printf("\n");
    va_end(ap);
}

static Dugum *ifade_bp(int min_guc);

static Dugum *birincil(void) {
    Token *t = ilerle();
    Dugum *d;
    switch (t->tur) {
    case T_SAYI:
        d = dugum(D_SAYI, t->k); d->deger = t->deger;
        d->tip = t->sayi_turu == S_INT ? tip_int : t->sayi_turu == S_UNSIGNED ? tip_unsigned : tip_long;
        iz("birincil: SAYI %.*s", t->k.uzunluk, kaynak.metin + t->k.ofset);
        return d;
    case T_DIZGI:
        d = dugum(D_DIZGI, t->k); d->metin = t->metin; d->uzunluk = t->uzunluk;
        return d;
    case T_AD:
        d = dugum(D_AD, t->k); d->ad = t->metin;
        iz("birincil: AD %s", t->metin);
        return d;
    case P_SOLPAR: {
        d = ifade();
        kapat(P_SAGPAR, t->k, "parantezli ifadenin sonunda");
        return d;
    }
    default:
        i--;
        sozdizim_hatasi(t->k, "bir ifade bekleniyordu, '%s' geldi", metni(t));
        d = dugum(D_SAYI, t->k); d->tip = tip_int;
        return d;
    }
}

static Tip *tip_adi(void) {                    /* cast ve sizeof icin: tip_belirteci {'*'} */
    Tip *t = tip_belirteci();
    while (kabul(P_YILDIZ)) t = isaretci(t);
    return t;
}

static Dugum *onek(void) {
    Token *t = bak();
    Dugum *d;
    switch (t->tur) {
    case P_EKSI: case P_ARTI: case P_UNLEM: case P_TILDE:
        ilerle();
        iz("onek: '%s', isleneni min %d ile oku", TOKEN_ADLARI[t->tur], ONEK_GUC);
        d = dugum(D_TEKLI, t->k); d->islec = t->tur; d->a = ifade_bp(ONEK_GUC);
        d->k = kapsa(t->k, d->a->k);
        return d;
    case P_YILDIZ: case P_VE:
        ilerle();
        iz("onek: '%s', isleneni min %d ile oku", TOKEN_ADLARI[t->tur], ONEK_GUC);
        d = dugum(t->tur == P_YILDIZ ? D_ICERIK : D_ADRES, t->k); d->a = ifade_bp(ONEK_GUC);
        d->k = kapsa(t->k, d->a->k);
        return d;
    case P_ARTIARTI: case P_EKSIEKSI:
        ilerle();
        iz("onek: '%s', isleneni min %d ile oku", TOKEN_ADLARI[t->tur], ONEK_GUC);
        d = dugum(D_ONEK, t->k); d->islec = t->tur; d->a = ifade_bp(ONEK_GUC);
        d->k = kapsa(t->k, d->a->k);
        return d;
    case K_SIZEOF:
        ilerle();
        if (bak()->tur == P_SOLPAR && tip_baslar(sonraki()->tur)) {
            ilerle();
            d = dugum(D_SIZEOF_TIP, t->k); d->tip = tip_adi();
            bekle(P_SAGPAR, "sizeof'taki tipten sonra");
        } else {
            d = dugum(D_SIZEOF_IFADE, t->k); d->a = ifade_bp(ONEK_GUC);
        }
        d->k = kapsa(t->k, tk[i - 1].k);
        return d;
    case P_SOLPAR:
        if (tip_baslar(sonraki()->tur)) {      /* (tip) ifade */
            ilerle();
            d = dugum(D_CAST, t->k); d->tip = tip_adi();
            bekle(P_SAGPAR, "cast'teki tipten sonra");
            d->a = ifade_bp(ONEK_GUC);
            d->k = kapsa(t->k, d->a->k);
            return d;
        }
        return birincil();
    default:
        return birincil();
    }
}

static Dugum *ifade_bp(int min_guc) {
    iz_derinlik++;
    iz("ifade_bp(min %d)", min_guc);
    Dugum *sol = onek();
    for (;;) {
        Token *t = bak();
        /* sonek islecler: hepsinden siki baglar */
        if (t->tur == P_SOLKOSE || t->tur == P_SOLPAR || t->tur == P_NOKTA || t->tur == P_OK ||
            t->tur == P_ARTIARTI || t->tur == P_EKSIEKSI) {
            if (SONEK_GUC < min_guc) break;
            ilerle();
            Dugum *d;
            if (t->tur == P_SOLKOSE) {
                d = dugum(D_INDIS, sol->k); d->a = sol; d->b = ifade();
                bekle(P_SAGKOSE, "indisten sonra");
            } else if (t->tur == P_SOLPAR) {
                d = dugum(D_CAGRI, sol->k);
                if (sol->tur != D_AD) hata(sol->k, "MiniC'de yalnizca adiyla fonksiyon cagrilabilir");
                d->ad = sol->ad;
                Dugum *ilk = NULL, **son = &ilk;
                if (bak()->tur != P_SAGPAR)
                    do { Dugum *a = ifade_bp(2); *son = a; son = &a->sonraki; } while (kabul(P_VIRGUL));
                kapat(P_SAGPAR, t->k, "arguman listesinin sonunda");
                d->b = ilk;
            } else if (t->tur == P_NOKTA || t->tur == P_OK) {
                d = dugum(t->tur == P_NOKTA ? D_UYE : D_OK, sol->k); d->a = sol;
                Token *u = bak();
                if (bekle(T_AD, t->tur == P_NOKTA ? "'.'dan sonra" : "'->'dan sonra")) d->ad = u->metin;
                else d->ad = "?";
            } else {
                d = dugum(D_SONEK, sol->k); d->islec = t->tur; d->a = sol;
            }
            d->k = kapsa(sol->k, tk[i - 1].k);
            iz("sonek: '%s'", metni(t));
            sol = d;
            continue;
        }
        int sg, sa;
        if (!ikili_guc(t->tur, &sg, &sa)) { iz("dur: '%s' ikili islec degil", metni(t)); break; }
        if (sg < min_guc) { iz("dur: '%s' sol guc %d < min %d", TOKEN_ADLARI[t->tur], sg, min_guc); break; }
        iz("ikili: '%s' sol guc %d >= min %d, sag tarafi min %d ile oku", TOKEN_ADLARI[t->tur], sg, min_guc, sa);
        ilerle();
        Dugum *d;
        if (t->tur == P_SORU) {
            d = dugum(D_KOSUL, sol->k); d->ik = t->k; d->a = sol; d->b = ifade();
            bekle(P_IKINOKTA, "'?' ifadesinde");
            d->c = ifade_bp(sa);
            d->k = kapsa(sol->k, d->c->k);
        } else {
            Dugum *sag = ifade_bp(sa);
            DugumTur tur = t->tur == P_ESIT ? D_ATAMA : t->tur == P_VEVE ? D_MANTIK_VE :
                           t->tur == P_VEYAVEYA ? D_MANTIK_VEYA : t->tur == P_VIRGUL ? D_VIRGUL :
                           (t->tur >= P_ARTIESIT && t->tur <= P_SAGKAYESIT) ? D_BILESIK : D_IKILI;
            d = dugum(tur, t->k); d->a = sol; d->b = sag; d->ik = t->k;
            static const TokTur bilesik[] = { P_ARTI, P_EKSI, P_YILDIZ, P_BOLU, P_YUZDE, P_VE, P_VEYA, P_SAPKA, P_SOLKAY, P_SAGKAY };
            d->islec = tur == D_BILESIK ? bilesik[t->tur - P_ARTIESIT] : t->tur;   /* a += b: islec + */
            d->k = kapsa(sol->k, sag->k);
        }
        sol = d;
    }
    iz_derinlik--;
    return sol;
}

static Dugum *ifade(void) { return ifade_bp(0); }
static Dugum *atama_ifadesi(void) { return ifade_bp(2); }

/* ---- ilklendiriciler: ifade ya da { ilklendirici, ... } ---- */
static Dugum *ilklendirici(void) {
    if (bak()->tur != P_SOLSUSLU) return atama_ifadesi();
    Token *t = ilerle();
    Dugum *d = dugum(D_BLOK, t->k);
    Dugum **son = &d->a;
    while (bak()->tur != P_SAGSUSLU && bak()->tur != T_SON) {
        Dugum *e = ilklendirici();
        *son = e; son = &e->sonraki;
        if (!kabul(P_VIRGUL)) break;
    }
    bekle(P_SAGSUSLU, "ilklendirici listesinin sonunda");
    return d;
}

/* ---- deyimler (Ders 15.9) ---- */
static Dugum *deyim(void);

/* yerel bildirim: tip bildirici [= ilk] {, bildirici [= ilk]} ; -> D_YEREL listesi */
static Dugum *yerel_bildirim(void) {
    Tip *taban = tip_belirteci();
    if (struct_govdesi) { hata(struct_govdesi->k, "MiniC'de struct'lar yalnizca ust duzeyde tanimlanabilir"); struct_govdesi = NULL; }
    if (kabul(P_NOKTALI)) return NULL;
    Dugum *ilk = NULL, **son = &ilk;
    do {
        Dugum *d = dugum(D_YEREL, bak()->k);
        bool fonk;
        d->tip = bildirici(taban, &d->ad, &d->k, B_DEGISKEN, NULL, &fonk);
        if (kabul(P_ESIT)) d->ilk_deger = ilklendirici();
        *son = d; son = &d->sonraki;
    } while (kabul(P_VIRGUL));
    bekle(P_NOKTALI, "bildirimden sonra");
    return ilk;
}

static Dugum *blok(void) {
    Token *t = ilerle();                        /* '{' */
    Dugum *b = dugum(D_BLOK, t->k);
    Dugum **son = &b->a;
    while (bak()->tur != P_SAGSUSLU && bak()->tur != T_SON) {
        int bas = i;
        Dugum *d = tip_baslar(bak()->tur) ? yerel_bildirim() : deyim();
        senkronize(bas);
        if (d) { *son = d; while (*son) son = &(*son)->sonraki; }
    }
    kapat(P_SAGSUSLU, t->k, "blogun sonunda");
    return b;
}

static Dugum *kosul(const char *ne) {
    char m[64]; snprintf(m, sizeof m, "'%s'den sonra", ne);
    bekle(P_SOLPAR, m);
    Dugum *e = ifade();
    bekle(P_SAGPAR, "kosuldan sonra");
    return e;
}

static Dugum *deyim(void) {
    Token *t = bak();
    Dugum *d;
    switch (t->tur) {
    case P_SOLSUSLU: return blok();
    case P_NOKTALI: ilerle(); return dugum(D_BOS, t->k);
    case K_IF:
        ilerle();
        d = dugum(D_EGER, t->k);
        d->a = kosul("if");
        d->b = deyim();
        if (kabul(K_ELSE)) d->c = deyim();       /* sallanan else: en yakin if'e (Ders 14.8) */
        return d;
    case K_WHILE:
        ilerle();
        d = dugum(D_IKEN, t->k);
        d->a = kosul("while");
        d->b = deyim();
        return d;
    case K_DO:
        ilerle();
        d = dugum(D_YAP, t->k);
        d->b = deyim();
        bekle(K_WHILE, "do govdesinden sonra");
        d->a = kosul("while");
        bekle(P_NOKTALI, "do-while'dan sonra");
        return d;
    case K_FOR: {
        ilerle();
        d = dugum(D_ICIN, t->k);
        bekle(P_SOLPAR, "'for'dan sonra");
        if (tip_baslar(bak()->tur)) {           /* for (int i = 0; ...): bildirim kendi kapsaminda */
            Dugum *b = dugum(D_BLOK, bak()->k);
            b->a = yerel_bildirim();
            d->a = b;
        } else {
            if (bak()->tur != P_NOKTALI) { d->a = dugum(D_IFADE_DEYIMI, bak()->k); d->a->a = ifade(); }
            bekle(P_NOKTALI, "for'un ilk kismindan sonra");
        }
        if (bak()->tur != P_NOKTALI) d->b = ifade();
        bekle(P_NOKTALI, "for kosulundan sonra");
        if (bak()->tur != P_SAGPAR) d->c = ifade();
        bekle(P_SAGPAR, "for basligindan sonra");
        d->d = deyim();
        return d;
    }
    case K_RETURN:
        ilerle();
        d = dugum(D_DON, t->k);
        if (bak()->tur != P_NOKTALI) d->a = ifade();
        bekle(P_NOKTALI, "return'den sonra");
        return d;
    case K_BREAK: case K_CONTINUE:
        ilerle();
        d = dugum(t->tur == K_BREAK ? D_KIR : D_DEVAM, t->k);
        bekle(P_NOKTALI, t->tur == K_BREAK ? "break'ten sonra" : "continue'dan sonra");
        return d;
    case K_SWITCH:
        ilerle();
        d = dugum(D_SECIM, t->k);
        d->a = kosul("switch");
        d->b = deyim();
        return d;
    case K_CASE:
        ilerle();
        d = dugum(D_DURUM, t->k);
        d->a = ifade_bp(3);
        bekle(P_IKINOKTA, "case degerinden sonra");
        return d;
    case K_DEFAULT:
        ilerle();
        d = dugum(D_VARSAYILAN, t->k);
        bekle(P_IKINOKTA, "default'tan sonra");
        return d;
    case K_STATIC:
        sozdizim_hatasi(t->k, "MiniC'de yerel static degisken yok");
        ilerle();
        return NULL;
    case K_ELSE:
        sozdizim_hatasi(t->k, "'else' bir 'if' olmadan geldi");
        ilerle();
        return NULL;
    default:
        d = dugum(D_IFADE_DEYIMI, t->k);
        d->a = ifade();
        bekle(P_NOKTALI, "ifadeden sonra");
        return d;
    }
}

/* ---- ust duzey ---- */
static Dugum *dis_bildirim(void) {
    struct_govdesi = NULL;
    kabul(K_STATIC);                            /* tek dosyali MiniC'de static'in etkisi yok */
    Tip *taban = tip_belirteci();
    Dugum *govde_tanimi = struct_govdesi;
    if (kabul(P_NOKTALI)) return govde_tanimi;  /* struct P { ... }; */
    Dugum *ilk = govde_tanimi, **son = govde_tanimi ? &govde_tanimi->sonraki : &ilk;
    do {
        Konum k; char *ad; Param *paramlar = NULL; bool fonk;
        Tip *t = bildirici(taban, &ad, &k, B_UST, &paramlar, &fonk);
        Dugum *d;
        if (fonk) {
            d = dugum(D_FONKSIYON, k);
            d->ad = ad; d->tip = t; d->paramlar = paramlar;
            if (bak()->tur == P_SOLSUSLU) { d->a = blok(); *son = d; return ilk; }
        } else {
            d = dugum(D_GLOBAL, k);
            d->ad = ad; d->tip = t;
            if (kabul(P_ESIT)) d->ilk_deger = ilklendirici();
        }
        *son = d; son = &d->sonraki;
    } while (kabul(P_VIRGUL));
    bekle(P_NOKTALI, "bildirimden sonra");
    return ilk;
}

Dugum *ayristir(Token *t, int n) {
    (void)n;
    tk = t; i = 0;
    Dugum *ilk = NULL, **son = &ilk;
    while (bak()->tur != T_SON) {
        int bas = i;
        Dugum *d = dis_bildirim();
        senkronize(bas);
        if (d) { *son = d; while (*son) son = &(*son)->sonraki; }
    }
    return ilk;
}
```

</details>

<details>
<summary>sema.c</summary>

```c
/* sema.c: MiniC'nin semantik analizi. Adlari bildirimlerine baglar, her ifadenin tipini bulur,
   ortuk donusumleri agaca dugum olarak ekler ve her degiskene bir adres verir. */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "minic.h"

bool iz_adlar, iz_yerlesim;
Sembol *fonksiyonlar[1024];
int fonksiyon_sayisi;
Sembol *ana_fonksiyon;

/* ---- sembol tablosu: kiyim tablosu + kapsam yigini (Ders 8.16) ---- */
enum { KOVA = 211, AZAMI_DERINLIK = 64 };
static Sembol *kovalar[KOVA];
static Sembol *kapsamlar[AZAMI_DERINLIK];      /* her kapsamda bildirilen semboller */
static int derinlik;

static unsigned kiyim(const char *s) { unsigned h = 2166136261u; while (*s) h = (h ^ (unsigned char)*s++) * 16777619u; return h % KOVA; }

static Sembol *ara(const char *ad) {            /* en icteki bildirim: ayni adlilarin en yenisi kovanin basinda */
    for (Sembol *s = kovalar[kiyim(ad)]; s; s = s->kova_sonraki)
        if (!strcmp(s->ad, ad)) return s;
    return NULL;
}

static void kapsam_ac(void) { kapsamlar[++derinlik] = NULL; }

static void kapsam_kapat(void) {               /* bu kapsamin sembollerini kovalardan cikar */
    for (Sembol *s = kapsamlar[derinlik]; s; s = s->kapsam_sonraki) {
        Sembol **p = &kovalar[kiyim(s->ad)];
        while (*p != s) p = &(*p)->kova_sonraki;
        *p = s->kova_sonraki;
    }
    derinlik--;
}

static Sembol *bildir(const char *ad, SembolTur tur, Tip *tip, Konum k) {
    Sembol *onceki = ara(ad);
    if (onceki && onceki->derinlik == derinlik) {
        hata(k, "'%s' ayni kapsamda yeniden bildiriliyor", ad);
        not_(onceki->k, "onceki bildirim burada");
    }
    Sembol *s = arena_al(sizeof *s);
    s->ad = (char *)ad; s->tur = tur; s->tip = tip; s->k = k; s->derinlik = derinlik;
    s->golgeledigi = onceki;
    unsigned h = kiyim(ad);
    s->kova_sonraki = kovalar[h]; kovalar[h] = s;
    s->kapsam_sonraki = kapsamlar[derinlik]; kapsamlar[derinlik] = s;
    return s;
}

/* ---- analiz durumu ---- */
static Sembol *gecerli_fonk;
static int cerceve;                             /* gecerli fonksiyonun cercevesinde bir sonraki bos ofset */
static int cerceve_azami;
static int dongu_derinligi, secim_derinligi;
typedef struct { int64_t degerler[512]; int n; bool varsayilan; Tip *tip; } Secim;
static Secim *gecerli_secim;

static int hizala(int x, int h) { return (x + h - 1) / h * h; }

static int yerel_ayir(Tip *t) {
    cerceve = hizala(cerceve, t->hiza);
    int o = cerceve;
    cerceve += t->boyut;
    if (cerceve > cerceve_azami) cerceve_azami = cerceve;
    return o;
}

static Tip *tip_boyutlarini_guncelle(Tip *t) {  /* struct'in boyutu sonradan hesaplandiysa dizi boyutlarini tazele */
    if (t->tur != TP_DIZI) return t;
    return dizi(tip_boyutlarini_guncelle(t->taban), t->uzunluk);
}

/* ---- struct yerlesimi (Ders 15.17, Ders 4.26) ---- */
static void struct_yerlesim(Tip *st, Konum k) {
    int ofset = 0, hiza = 1;
    for (Uye *u = st->uyeler; u; u = u->sonraki) {
        for (Uye *v = st->uyeler; v != u; v = v->sonraki)
            if (!strcmp(v->ad, u->ad)) hata(u->k, "'%s' uyesi iki kez bildirildi", u->ad);
        Tip *t = u->tip;
        while (t->tur == TP_DIZI) t = t->taban;
        if (u->tip->tur == TP_VOID || (t->tur == TP_STRUCT && !t->tam) || (t == st)) {
            hata(u->k, "'%s' uyesinin tipi '%s' tamamlanmamis", u->ad, tip_metni(u->tip));
            u->tip = tip_int;
        }
        if (u->tip->tur == TP_DIZI && u->tip->uzunluk < 0) { hata(u->k, "uye dizinin boyutu belirtilmeli"); u->tip = dizi(u->tip->taban, 1); }
        u->tip = tip_boyutlarini_guncelle(u->tip);
        ofset = hizala(ofset, u->tip->hiza);
        u->ofset = ofset;
        ofset += u->tip->boyut;
        if (u->tip->hiza > hiza) hiza = u->tip->hiza;
    }
    st->hiza = hiza;
    st->boyut = hizala(ofset, hiza);
    if (st->boyut == 0) hata(k, "bos struct MiniC'de yok");
    if (iz_yerlesim) {
        printf("struct %s: boyut %d, hiza %d\n", st->ad, st->boyut, st->hiza);
        int son = 0;
        for (Uye *u = st->uyeler; u; u = u->sonraki) {
            if (u->ofset > son) printf("  %4d  (%d bayt dolgu)\n", son, u->ofset - son);
            printf("  %4d  %-10s %-12s %d bayt\n", u->ofset, u->ad, tip_metni(u->tip), u->tip->boyut);
            son = u->ofset + u->tip->boyut;
        }
        if (st->boyut > son) printf("  %4d  (%d bayt dolgu)\n", son, st->boyut - son);
    }
}

/* ---- yardimcilar ---- */
static Dugum *yeni(DugumTur tur, Konum k, Tip *t, Dugum *a) {
    Dugum *d = dugum(tur, k);
    d->tip = t; d->a = a;
    return d;
}

static Dugum *sayi(int64_t v, Tip *t, Konum k) {
    Dugum *d = dugum(D_SAYI, k);
    d->deger = v; d->tip = t;
    return d;
}

static Dugum *donusum(Dugum *e, Tip *hedef) {   /* e'yi hedef tipe cevir: gerekmiyorsa dugum ekleme */
    if (ayni_tip(e->tip, hedef)) return e;
    if (e->tur == D_SAYI && tamsayi_mi(hedef)) { /* sabitleri hemen katla */
        Dugum *d = sayi(donustur(e->deger, hedef), hedef, e->k);
        return d;
    }
    return yeni(D_DONUSUM, e->k, hedef, e);
}

static bool sifir_sabiti(Dugum *e) { return e->tur == D_SAYI && e->deger == 0 && tamsayi_mi(e->tip); }
static bool lvalue_mi(Dugum *e) { return e->tur == D_AD || e->tur == D_ICERIK || e->tur == D_UYE || e->tur == D_DIZGI; }

/* Ders 3.5: tamsayi yukseltme. char -> int. */
static Dugum *yukselt(Dugum *e) { return e->tip->tur == TP_CHAR ? donusum(e, tip_int) : e; }

/* Ders 3.6: olagan aritmetik donusumler, MiniC'nin uc tipi icin:
   biri long ise long; degilse biri unsigned ise unsigned; degilse int. */
static Tip *ortak_tip(Tip *a, Tip *b) {
    if (a->tur == TP_LONG || b->tur == TP_LONG) return tip_long;
    if (a->tur == TP_UNSIGNED || b->tur == TP_UNSIGNED) return tip_unsigned;
    return tip_int;
}

/* ---- ifadeler ---- */
static Dugum *ifade(Dugum *d);                   /* tipi bulur; lvalue'lari oldugu gibi birakir */
static Dugum *deger(Dugum *d);                   /* ifade + lvalue'dan degere donusum */

/* ---- lvalue'dan degere ---- */
/* lvalue -> deger: skalerler yuklenir, diziler ilk elemanin adresine "curur", struct'lar adres olarak kalir */
static Dugum *degere(Dugum *e) {
    if (!lvalue_mi(e)) return e;
    if (e->tip->tur == TP_DIZI) return yeni(D_CURUME, e->k, isaretci(e->tip->taban), e);
    if (e->tip->tur == TP_STRUCT) return e;
    return yeni(D_YUKLE, e->k, e->tip, e);
}

static Dugum *deger(Dugum *d) { return degere(ifade(d)); }

static Dugum *skaler_deger(Dugum *d, const char *baglam) {
    Dugum *e = deger(d);
    if (!skaler_mi(e->tip)) { hata(e->k, "%s skaler bir tip olmali, '%s' degil", baglam, tip_metni(e->tip)); e->tip = tip_hata; }
    return e;
}

/* ---- atama donusumleri ---- */
/* Atama, arguman ve donus degerlerindeki donusum kurallari. */
static Dugum *atama_donusumu(Dugum *e, Tip *hedef, const char *baglam) {
    Tip *k = e->tip;
    if (k == tip_hata || hedef == tip_hata) return e;     /* hata zaten raporlandi */
    if (tamsayi_mi(hedef) && tamsayi_mi(k)) return donusum(e, hedef);
    if (hedef->tur == TP_ISARETCI && k->tur == TP_ISARETCI) {
        if (!ayni_tip(hedef, k) && hedef->taban->tur != TP_VOID && k->taban->tur != TP_VOID)
            hata(e->k, "%s: '%s' tipinden '%s' tipine uyumsuz isaretci donusumu", baglam, tip_metni(k), tip_metni(hedef));
        return donusum(e, hedef);
    }
    if (hedef->tur == TP_ISARETCI && sifir_sabiti(e)) return sayi(0, hedef, e->k);   /* NULL */
    if (hedef->tur == TP_STRUCT && ayni_tip(hedef, k)) return e;
    if (hedef->tur == TP_ISARETCI && tamsayi_mi(k))
        hata(e->k, "%s: tamsayidan isaretciye ('%s' -> '%s') ortuk donusum yok; bir cast kullan", baglam, tip_metni(k), tip_metni(hedef));
    else if (tamsayi_mi(hedef) && k->tur == TP_ISARETCI)
        hata(e->k, "%s: isaretciden tamsayiya ('%s' -> '%s') ortuk donusum yok; bir cast kullan", baglam, tip_metni(k), tip_metni(hedef));
    else
        hata(e->k, "%s: '%s' tipi '%s' tipine donusturulemez", baglam, tip_metni(k), tip_metni(hedef));
    return e;
}

static int64_t sabit_deger(Dugum *e, bool *ok);

/* ---- ad izi ---- */
static void ad_izi(Dugum *d, Sembol *s) {
    if (!iz_adlar) return;
    const char *tur = s->tur == SM_YERLESIK ? "yerlesik" : s->tur == SM_FONKSIYON ? "fonksiyon" : s->derinlik == 0 ? "global" : "yerel";
    printf("%d:%d '%s' -> ", d->k.satir, d->k.sutun, d->ad);
    if (s->tur == SM_YERLESIK) printf("%s\n", tur);
    else printf("%d:%d'deki bildirim (%s, kapsam derinligi %d)\n", s->k.satir, s->k.sutun, tur, s->derinlik);
}

/* ---- isaretci aritmetigi ---- */
/* p + n: n'yi eleman boyuyla carp (Ders 4.x'teki isaretci aritmetigi derleyicinin isi) */
static Dugum *olcekle(Dugum *n, Tip *isaretci_tipi, Konum k) {
    int boy = isaretci_tipi->taban->boyut;
    if (isaretci_tipi->taban->tur == TP_VOID || (isaretci_tipi->taban->tur == TP_STRUCT && !isaretci_tipi->taban->tam))
        hata(k, "'%s' uzerinde isaretci aritmetigi yapilamaz", tip_metni(isaretci_tipi));
    n = donusum(n, tip_long);
    if (boy == 1) return n;
    if (n->tur == D_SAYI) return sayi(n->deger * boy, tip_long, n->k);
    Dugum *m = dugum(D_IKILI, n->k);
    m->islec = P_YILDIZ; m->a = n; m->b = sayi(boy, tip_long, n->k); m->tip = tip_long;
    return m;
}

/* ---- ikili islecler ---- */
static Dugum *ikili(Dugum *d) {
    Dugum *a = deger(d->a), *b = deger(d->b);
    TokTur op = d->islec;
    Tip *ta = a->tip, *tb = b->tip;
    d->a = a; d->b = b;
    if (ta == tip_hata || tb == tip_hata) { d->tip = tip_hata; return d; }
    if (op == P_ARTI || op == P_EKSI) {
        if (ta->tur == TP_ISARETCI && tamsayi_mi(tb)) { d->b = olcekle(b, ta, d->k); d->tip = ta; return d; }
        if (op == P_ARTI && tamsayi_mi(ta) && tb->tur == TP_ISARETCI) { d->a = b; d->b = olcekle(a, tb, d->k); d->tip = tb; return d; }
        if (op == P_EKSI && ta->tur == TP_ISARETCI && tb->tur == TP_ISARETCI) {   /* p - q: eleman sayisi */
            if (!ayni_tip(ta, tb)) hata_aralikli(d->ik, a->k, b->k, "farkli tipteki isaretciler cikarilamaz ('%s' ve '%s')", tip_metni(ta), tip_metni(tb));
            d->tip = tip_long;
            int boy = ta->taban->boyut;
            if (boy == 1) return d;
            Dugum *bol = dugum(D_IKILI, d->k);
            bol->islec = P_BOLU; bol->a = d; bol->b = sayi(boy, tip_long, d->k); bol->tip = tip_long;
            return bol;
        }
    }
    bool karsilastirma = op == P_ESITESIT || op == P_ESITDEGIL || op == P_KUCUK || op == P_BUYUK || op == P_KE || op == P_BE;
    if (karsilastirma && (ta->tur == TP_ISARETCI || tb->tur == TP_ISARETCI)) {
        if (ta->tur == TP_ISARETCI && sifir_sabiti(b)) d->b = sayi(0, ta, b->k);
        else if (tb->tur == TP_ISARETCI && sifir_sabiti(a)) d->a = sayi(0, tb, a->k);
        else if (ta->tur != TP_ISARETCI || tb->tur != TP_ISARETCI)
            hata_aralikli(d->ik, a->k, b->k, "isaretci ile tamsayi karsilastirilamaz ('%s' ve '%s')", tip_metni(ta), tip_metni(tb));
        else if (!ayni_tip(ta, tb) && ta->taban->tur != TP_VOID && tb->taban->tur != TP_VOID)
            hata_aralikli(d->ik, a->k, b->k, "farkli tipteki isaretciler karsilastiriliyor ('%s' ve '%s')", tip_metni(ta), tip_metni(tb));
        d->tip = tip_int;
        return d;
    }
    if (!tamsayi_mi(ta) || !tamsayi_mi(tb)) {
        hata_aralikli(d->ik, a->k, b->k, "'%s' islecinin islenenleri gecersiz ('%s' ve '%s')", TOKEN_ADLARI[op], tip_metni(ta), tip_metni(tb));
        d->tip = tip_hata;
        return d;
    }
    if (op == P_SOLKAY || op == P_SAGKAY) {       /* kaydirmada sonuc, yukseltilmis sol islenenin tipi */
        d->a = yukselt(a); d->b = yukselt(b);
        d->tip = d->a->tip;
    } else {
        Tip *t = ortak_tip(ta, tb);
        if (karsilastirma && isaretli_mi(ta) != isaretli_mi(tb) && t->tur == TP_UNSIGNED &&
            !(a->tur == D_SAYI && a->deger >= 0) && !(b->tur == D_SAYI && b->deger >= 0))
            uyari(d->k, "isaretli ve isaretsiz tamsayilar karsilastiriliyor ('%s' ve '%s'); isaretli taraf unsigned'a donusur",
                  tip_metni(ta), tip_metni(tb));
        d->a = donusum(a, t); d->b = donusum(b, t);
        d->tip = karsilastirma ? tip_int : t;
    }
    /* iki taraf da sabitse katla */
    if (d->a->tur == D_SAYI && d->b->tur == D_SAYI) {
        bool sb;
        int64_t v = aritmetik(op, d->a->deger, d->b->deger, d->a->tip, &sb);
        if (sb) { uyari(d->k, "sifira bolme"); return d; }
        return sayi(v, d->tip, d->k);
    }
    return d;
}

/* ---- cagrilar ---- */
static Dugum *cagrilar[4096];
static int cagri_n;

static Dugum *cagri(Dugum *d) {
    Sembol *s = ara(d->ad);
    if (!s) { hata(d->k, "'%s' fonksiyonu bildirilmeden cagrildi", d->ad); d->tip = tip_int; return d; }
    ad_izi(d, s);
    if (s->tur == SM_DEGISKEN) { hata(d->k, "'%s' bir fonksiyon degil", d->ad); d->tip = tip_int; return d; }
    d->sembol = s;
    if (s->tur == SM_FONKSIYON && cagri_n < 4096) cagrilar[cagri_n++] = d;
    Tip *ft = s->tip;
    d->tip = ft->taban;
    int n = 0;
    Param *p = ft->paramlar;
    for (Dugum **a = &d->b; *a; a = &(*a)->sonraki, n++) {
        Dugum *son = (*a)->sonraki;
        Dugum *e = deger(*a);
        char baglam[96];
        snprintf(baglam, sizeof baglam, "'%s' cagrisinin %d. argumani", d->ad, n + 1);
        if (p) {
            int once = hata_sayisi;
            e = atama_donusumu(e, p->tip, baglam);
            if (hata_sayisi > once && s->tur == SM_FONKSIYON && p->ad) not_(p->k, "'%s' parametresine aktariliyor", p->ad);
            p = p->sonraki;
        }
        else if (ft->degisken_arg) {               /* ... : varsayilan arguman yukseltmeleri */
            if (e->tip->tur == TP_STRUCT) hata(e->k, "%s: struct degisken argumanli bir fonksiyona verilemez", baglam);
            e = yukselt(e);
        }
        e->sonraki = son;
        *a = e;
    }
    if (n < ft->param_sayisi || (n > ft->param_sayisi && !ft->degisken_arg)) {
        hata(d->k, "'%s' %d arguman bekliyor, %d verildi", d->ad, ft->param_sayisi, n);
        if (s->tur == SM_FONKSIYON) not_(s->k, "'%s' burada bildirildi", d->ad);
    }
    if (d->tip->tur == TP_STRUCT) d->gecici = yerel_ayir(d->tip);   /* donen struct'in yeri cagiranin cercevesinde */
    return d;
}

/* ---- ifade analizi ---- */
static Dugum *ifade(Dugum *d) {
    switch (d->tur) {
    case D_SAYI: return d;
    case D_DIZGI: {
        d->tip = dizi(tip_char, d->uzunluk + 1);
        d->deger = veri_ayir(d->uzunluk + 1, 1);
        memcpy(bellek + d->deger, d->metin, d->uzunluk);
        return d;
    }
    case D_AD: {
        Sembol *s = ara(d->ad);
        if (!s) {
            hata(d->k, "'%s' bildirilmeden kullanildi", d->ad);
            /* ayni ad icin yeni hata uretmemek icin onu int olarak bildir (clang da benzerini yapar) */
            s = bildir(d->ad, SM_DEGISKEN, tip_int, d->k);
        }
        ad_izi(d, s);
        if (s->tur != SM_DEGISKEN) { hata(d->k, "'%s' bir fonksiyon; MiniC'de fonksiyonlar yalnizca cagrilabilir", d->ad); return sayi(0, tip_int, d->k); }
        d->sembol = s; d->tip = s->tip;
        return d;
    }
    case D_IKILI: return ikili(d);
    case D_TEKLI: {
        Dugum *a = deger(d->a);
        if (d->islec == P_UNLEM) {
            if (!skaler_mi(a->tip) && a->tip != tip_hata) hata(d->k, "'!' skaler bir islenen ister, '%s' verildi", tip_metni(a->tip));
            d->a = a; d->tip = tip_int;
            if (a->tur == D_SAYI) return sayi(!a->deger, tip_int, d->k);
            return d;
        }
        if (a->tip == tip_hata) { d->tip = tip_hata; return d; }
        if (!tamsayi_mi(a->tip)) { hata(d->k, "'%s' tamsayi bir islenen ister, '%s' verildi", TOKEN_ADLARI[d->islec], tip_metni(a->tip)); d->tip = tip_hata; return d; }
        a = yukselt(a);
        if (d->islec == P_ARTI) return a;
        d->a = a; d->tip = a->tip;
        if (a->tur == D_SAYI) {
            int64_t v = d->islec == P_EKSI ? -(uint64_t)a->deger : ~a->deger;
            return sayi(donustur(v, a->tip), a->tip, d->k);
        }
        return d;
    }
    case D_ADRES: {
        Dugum *a = ifade(d->a);
        if (!lvalue_mi(a)) { hata(d->k, "'&' yalnizca bir lvalue'ya uygulanabilir"); d->tip = isaretci(a->tip); d->a = a; return d; }
        d->a = a; d->tip = isaretci(a->tip);
        return d;
    }
    case D_ICERIK: {
        Dugum *a = deger(d->a);
        d->a = a;
        if (a->tip->tur != TP_ISARETCI) { hata(d->k, "'*' bir isaretci ister, '%s' verildi", tip_metni(a->tip)); d->tip = tip_int; return d; }
        if (a->tip->taban->tur == TP_VOID) { hata(d->k, "'void *' izlenemez"); d->tip = tip_int; return d; }
        d->tip = a->tip->taban;
        return d;
    }
    case D_INDIS: {                               /* a[i] == *(a + i) */
        Dugum *top = dugum(D_IKILI, d->k);
        top->islec = P_ARTI; top->a = d->a; top->b = d->b;
        Dugum *ic = dugum(D_ICERIK, d->k);
        ic->a = top;
        return ifade(ic);
    }
    case D_OK: {                                  /* p->x == (*p).x */
        Dugum *ic = dugum(D_ICERIK, d->a->k);
        ic->a = d->a;
        d->tur = D_UYE; d->a = ic;
        return ifade(d);
    }
    case D_UYE: {
        Dugum *a = ifade(d->a);
        d->a = a;
        if (a->tip->tur != TP_STRUCT) { hata(d->k, "'.%s' bir struct ister, '%s' verildi", d->ad, tip_metni(a->tip)); d->tip = tip_int; return d; }
        if (!a->tip->tam) { hata(d->k, "'%s' tamamlanmamis bir tip", tip_metni(a->tip)); d->tip = tip_int; return d; }
        for (Uye *u = a->tip->uyeler; u; u = u->sonraki)
            if (!strcmp(u->ad, d->ad)) { d->uye = u; d->tip = u->tip; return d; }
        hata(d->k, "'%s' icinde '%s' adli uye yok", tip_metni(a->tip), d->ad);
        d->tip = tip_int;
        return d;
    }
    case D_ATAMA: {
        Dugum *a = ifade(d->a);
        Dugum *b = deger(d->b);
        d->a = a; d->b = b; d->tip = a->tip;
        Konum bos = { 0 };
        if (!lvalue_mi(a) || a->tur == D_DIZGI) { hata_aralikli(d->ik, a->k, bos, "atamanin sol tarafi degistirilebilir bir lvalue degil"); return d; }
        if (a->tip->tur == TP_DIZI) { hata_aralikli(d->ik, a->k, bos, "bir diziye ('%s') atama yapilamaz", tip_metni(a->tip)); return d; }
        d->b = atama_donusumu(b, a->tip, "atama");
        return d;
    }
    case D_BILESIK: {                             /* a op= b */
        Dugum *a = ifade(d->a);
        Dugum *b = deger(d->b);
        d->a = a; d->tip = a->tip;
        if (!lvalue_mi(a) || a->tip->tur == TP_DIZI) { hata(a->k, "bilesik atamanin sol tarafi degistirilebilir bir lvalue degil"); return d; }
        if (a->tip->tur == TP_ISARETCI && (d->islec == P_ARTI || d->islec == P_EKSI) && tamsayi_mi(b->tip)) {
            d->b = olcekle(b, a->tip, d->k);
            d->islem_tipi = a->tip;
            return d;
        }
        if (!tamsayi_mi(a->tip) || !tamsayi_mi(b->tip)) {
            hata_aralikli(d->ik, a->k, b->k, "'%s=' islecinin islenenleri gecersiz ('%s' ve '%s')", TOKEN_ADLARI[d->islec], tip_metni(a->tip), tip_metni(b->tip));
            return d;
        }
        Tip *t = (d->islec == P_SOLKAY || d->islec == P_SAGKAY) ? (a->tip->tur == TP_CHAR ? tip_int : a->tip) : ortak_tip(a->tip, b->tip);
        d->islem_tipi = t;
        d->b = (d->islec == P_SOLKAY || d->islec == P_SAGKAY) ? yukselt(b) : donusum(b, t);
        return d;
    }
    case D_ONEK: case D_SONEK: {
        Dugum *a = ifade(d->a);
        d->a = a; d->tip = a->tip;
        if (!lvalue_mi(a) || !skaler_mi(a->tip)) { hata(d->k, "'%s' degistirilebilir skaler bir lvalue ister", TOKEN_ADLARI[d->islec]); return d; }
        d->islem_tipi = a->tip;
        if (a->tip->tur == TP_ISARETCI) olcekle(sayi(1, tip_int, d->k), a->tip, d->k);   /* void * denetimi */
        return d;
    }
    case D_MANTIK_VE: case D_MANTIK_VEYA:
        d->a = skaler_deger(d->a, d->tur == D_MANTIK_VE ? "'&&' islenenleri" : "'||' islenenleri");
        d->b = skaler_deger(d->b, d->tur == D_MANTIK_VE ? "'&&' islenenleri" : "'||' islenenleri");
        d->tip = tip_int;
        return d;
    case D_KOSUL: {
        d->a = skaler_deger(d->a, "'?:' kosulu");
        Dugum *b = deger(d->b), *c = deger(d->c);
        if (tamsayi_mi(b->tip) && tamsayi_mi(c->tip)) {
            Tip *t = ortak_tip(b->tip, c->tip);
            d->b = donusum(b, t); d->c = donusum(c, t); d->tip = t;
        } else if (b->tip->tur == TP_ISARETCI && sifir_sabiti(c)) { d->b = b; d->c = sayi(0, b->tip, c->k); d->tip = b->tip; }
        else if (c->tip->tur == TP_ISARETCI && sifir_sabiti(b)) { d->c = c; d->b = sayi(0, c->tip, b->k); d->tip = c->tip; }
        else if (ayni_tip(b->tip, c->tip)) { d->b = b; d->c = c; d->tip = b->tip; }
        else { hata(d->k, "'?:' dallarinin tipleri uyusmuyor ('%s' ve '%s')", tip_metni(b->tip), tip_metni(c->tip)); d->b = b; d->c = c; d->tip = b->tip; }
        return d;
    }
    case D_CAGRI: return cagri(d);
    case D_SIZEOF_TIP: case D_SIZEOF_IFADE: {
        Tip *t;
        if (d->tur == D_SIZEOF_TIP) t = d->tip;
        else { Dugum *a = ifade(d->a); t = a->tip; }  /* sizeof'un islenenine curume uygulanmaz */
        if (t->tur == TP_VOID || t->tur == TP_FONK || (t->tur == TP_STRUCT && !t->tam) || (t->tur == TP_DIZI && t->uzunluk < 0))
            hata(d->k, "tamamlanmamis '%s' tipine sizeof uygulanamaz", tip_metni(t));
        return sayi(t->boyut, tip_long, d->k);
    }
    case D_CAST: {
        Dugum *a = deger(d->a);
        Tip *h = d->tip;
        if (h->tur == TP_VOID) return yeni(D_DONUSUM, d->k, tip_void, a);   /* (void)x; */
        if (!skaler_mi(h) || !skaler_mi(a->tip)) {
            hata(d->k, "'%s' tipinden '%s' tipine cast yapilamaz", tip_metni(a->tip), tip_metni(h));
            return a;
        }
        Dugum *r = donusum(a, h);
        if (r->tur == D_SAYI) r->k = d->k;
        return r;
    }
    case D_VIRGUL:
        d->a = deger(d->a); d->b = deger(d->b); d->tip = d->b->tip;
        return d;
    default:
        hata(d->k, "beklenmeyen ifade dugumu %s", DUGUM_ADLARI[d->tur]);
        d->tip = tip_int;
        return d;
    }
}

/* ---- sabit ifadeler: case etiketleri ve global ilklendiriciler ---- */
static int64_t sabit_deger(Dugum *e, bool *ok) {
    if (e->tur == D_SAYI) return e->deger;
    if (e->tur == D_DONUSUM && tamsayi_mi(e->tip)) return donustur(sabit_deger(e->a, ok), e->tip);
    *ok = false;
    return 0;
}

/* ---- ilklendiriciler ---- */
/* { 1, 2, 3 } listesini, nesnenin icindeki (ofset, tip, ifade) atamalarina acar. Hedef: D_AD (deger alani = ofset). */
static void ilklendir(Sembol *s, Tip *t, int ofset, Dugum *ilk, Dugum ***son, bool global);

static void skaler_ilklendir(Sembol *s, Tip *t, int ofset, Dugum *e, Dugum ***son, bool global) {
    if (e->tur == D_BLOK) {                       /* int x = { 5 }; */
        if (!e->a) { hata(e->k, "bos skaler ilklendirici"); return; }
        if (e->a->sonraki) uyari(e->a->sonraki->k, "skaler ilklendiricide fazla oge");
        e = e->a;
    }
    Dugum *v = atama_donusumu(deger(e), t, "ilklendirme");
    if (global) {
        bool ok = true;
        int64_t x = sabit_deger(v, &ok);
        if (v->tur == D_CURUME && v->a->tur == D_DIZGI) x = v->a->deger, ok = true;   /* char *p = "abc"; */
        if (!ok) { hata(e->k, "global degiskenin ilk degeri bir sabit olmali"); return; }
        bellek_yaz(s->ofset + ofset, t, x);
        return;
    }
    Dugum *hedef = dugum(D_AD, e->k);
    hedef->ad = s->ad; hedef->sembol = s; hedef->tip = t; hedef->deger = ofset;
    Dugum *at = dugum(D_ATAMA, e->k);
    at->a = hedef; at->b = v; at->tip = t;
    **son = at; *son = &at->sonraki;
}

static void ilklendir(Sembol *s, Tip *t, int ofset, Dugum *ilk, Dugum ***son, bool global) {
    if (t->tur == TP_DIZI) {
        if (t->taban->tur == TP_CHAR && (ilk->tur == D_DIZGI || (ilk->tur == D_BLOK && ilk->a && ilk->a->tur == D_DIZGI && !ilk->a->sonraki))) {
            Dugum *dz = ilk->tur == D_DIZGI ? ilk : ilk->a;   /* char s[] = "abc"; */
            if (dz->uzunluk > t->uzunluk) uyari(dz->k, "dizgi diziye sigmiyor (%d > %d)", dz->uzunluk, t->uzunluk);
            for (int j = 0; j < t->uzunluk && j <= dz->uzunluk; j++) {
                int c = j < dz->uzunluk ? (signed char)dz->metin[j] : 0;
                if (c == 0 && !global) continue;      /* sifirlar zaten yazildi */
                skaler_ilklendir(s, tip_char, ofset + j, sayi(c, tip_int, dz->k), son, global);
            }
            return;
        }
        if (ilk->tur != D_BLOK) { hata(ilk->k, "dizi bir { ... } listesiyle ilklendirilmeli"); return; }
        int j = 0;
        for (Dugum *e = ilk->a; e; e = e->sonraki, j++) {
            if (j >= t->uzunluk) { uyari(e->k, "dizi ilklendiricisinde fazla oge"); break; }
            ilklendir(s, t->taban, ofset + j * t->taban->boyut, e, son, global);
        }
        return;
    }
    if (t->tur == TP_STRUCT) {
        if (ilk->tur != D_BLOK) {                 /* struct P q = p; */
            if (global) { hata(ilk->k, "global struct bir { ... } listesiyle ilklendirilmeli"); return; }
            skaler_ilklendir(s, t, ofset, ilk, son, global);
            return;
        }
        Uye *u = t->uyeler;
        for (Dugum *e = ilk->a; e; e = e->sonraki, u = u->sonraki) {
            if (!u) { uyari(e->k, "struct ilklendiricisinde fazla oge"); break; }
            ilklendir(s, u->tip, ofset + u->ofset, e, son, global);
        }
        return;
    }
    skaler_ilklendir(s, t, ofset, ilk, son, global);
}

static Tip *boyutu_tamamla(Tip *t, Dugum *ilk) {  /* int a[] = {1,2,3}; char s[] = "abc"; */
    if (t->tur != TP_DIZI || t->uzunluk >= 0 || !ilk) return t;
    int n = 0;
    if (ilk->tur == D_DIZGI) n = ilk->uzunluk + 1;
    else if (ilk->tur == D_BLOK && ilk->a && ilk->a->tur == D_DIZGI && t->taban->tur == TP_CHAR) n = ilk->a->uzunluk + 1;
    else if (ilk->tur == D_BLOK) for (Dugum *e = ilk->a; e; e = e->sonraki) n++;
    return dizi(t->taban, n);
}

static bool nesne_tipi_tamam(Tip *t, Konum k, const char *ad) {
    Tip *e = t;
    while (e->tur == TP_DIZI) {
        if (e->uzunluk < 0) { hata(k, "'%s' dizisinin boyutu bilinmiyor", ad); return false; }
        e = e->taban;
    }
    if (e->tur == TP_VOID) { hata(k, "'%s' void tipinde olamaz", ad); return false; }
    if (e->tur == TP_STRUCT && !e->tam) { hata(k, "'%s' tamamlanmamis '%s' tipinde", ad, tip_metni(e)); return false; }
    return true;
}


/* ---- deyimler ---- */
static void deyim(Dugum *d);

static void yerel(Dugum *d) {
    d->tip = boyutu_tamamla(tip_boyutlarini_guncelle(d->tip), d->ilk_deger);
    bool tamam = nesne_tipi_tamam(d->tip, d->k, d->ad);
    Sembol *s = bildir(d->ad, SM_DEGISKEN, d->tip, d->k);
    s->yerel = true;
    s->ofset = tamam ? yerel_ayir(d->tip) : 0;
    d->sembol = s;
    if (!d->ilk_deger || !tamam) return;
    /* ilklendiriciyi atamalara ac; bir liste ise once nesne sifirlanir (D_YEREL'in kendisi yapar) */
    Dugum *ilk = NULL, **son = &ilk;
    bool liste = d->ilk_deger->tur == D_BLOK || (d->tip->tur == TP_DIZI && d->ilk_deger->tur == D_DIZGI);
    ilklendir(s, d->tip, 0, d->ilk_deger, &son, false);
    if (liste) { Dugum *b = dugum(D_BLOK, d->ilk_deger->k); b->a = ilk; d->ilk_deger = b; }
    else d->ilk_deger = ilk;
}

static void blok(Dugum *b, bool yeni_kapsam) {
    if (yeni_kapsam) kapsam_ac();
    for (Dugum *d = b->a; d; d = d->sonraki) deyim(d);
    if (yeni_kapsam) kapsam_kapat();
}

static void deyim(Dugum *d) {
    switch (d->tur) {
    case D_BLOK: blok(d, true); break;
    case D_YEREL: yerel(d); break;
    case D_BOS: break;
    case D_IFADE_DEYIMI: d->a = deger(d->a); break;
    case D_EGER:
        d->a = skaler_deger(d->a, "if kosulu");
        deyim(d->b);
        if (d->c) deyim(d->c);
        break;
    case D_IKEN: case D_YAP:
        d->a = skaler_deger(d->a, "dongu kosulu");
        dongu_derinligi++; deyim(d->b); dongu_derinligi--;
        break;
    case D_ICIN:
        kapsam_ac();                              /* for (int i ...): i yalnizca dongude gorunur */
        if (d->a) { if (d->a->tur == D_BLOK) blok(d->a, false); else deyim(d->a); }
        if (d->b) d->b = skaler_deger(d->b, "for kosulu");
        if (d->c) d->c = deger(d->c);
        dongu_derinligi++; deyim(d->d); dongu_derinligi--;
        kapsam_kapat();
        break;
    case D_DON: {
        Tip *dt = gecerli_fonk->tip->taban;
        if (!d->a) { if (dt->tur != TP_VOID) hata(d->k, "'%s' bir deger dondurmeli", gecerli_fonk->ad); break; }
        Dugum *e = deger(d->a);
        if (dt->tur == TP_VOID) { hata(d->k, "void fonksiyon '%s' bir deger donduremez", gecerli_fonk->ad); break; }
        d->a = atama_donusumu(e, dt, "return");
        break;
    }
    case D_KIR:
        if (!dongu_derinligi && !secim_derinligi) hata(d->k, "'break' bir dongu ya da switch disinda");
        break;
    case D_DEVAM:
        if (!dongu_derinligi) hata(d->k, "'continue' bir dongu disinda");
        break;
    case D_SECIM: {
        Dugum *e = deger(d->a);
        if (!tamsayi_mi(e->tip)) hata(e->k, "switch ifadesi tamsayi olmali, '%s' degil", tip_metni(e->tip));
        d->a = yukselt(e);
        Secim *onceki = gecerli_secim, s = { .tip = d->a->tip };
        gecerli_secim = &s;
        int eski_dongu = dongu_derinligi;
        secim_derinligi++;
        if (d->b->tur != D_BLOK) hata(d->b->k, "MiniC'de switch govdesi bir blok olmali");
        else {
            /* case etiketleri yalnizca switch blogunun kendi deyimleri olabilir (Duff'in aygiti yok) */
            deyim(d->b);
        }
        secim_derinligi--;
        dongu_derinligi = eski_dongu;
        gecerli_secim = onceki;
        break;
    }
    case D_DURUM: {
        if (!gecerli_secim) { hata(d->k, "'case' bir switch disinda"); break; }
        Dugum *e = deger(d->a);
        bool ok = tamsayi_mi(e->tip);
        int64_t v = donustur(sabit_deger(e, &ok), gecerli_secim->tip);
        if (!ok) { hata(e->k, "case degeri bir tamsayi sabiti olmali"); break; }
        for (int j = 0; j < gecerli_secim->n; j++)
            if (gecerli_secim->degerler[j] == v) hata(d->k, "'case %lld' iki kez", (long long)v);
        if (gecerli_secim->n < 512) gecerli_secim->degerler[gecerli_secim->n++] = v;
        d->deger = v; d->a = NULL;
        break;
    }
    case D_VARSAYILAN:
        if (!gecerli_secim) { hata(d->k, "'default' bir switch disinda"); break; }
        if (gecerli_secim->varsayilan) hata(d->k, "ikinci 'default'");
        gecerli_secim->varsayilan = true;
        break;
    default:
        hata(d->k, "beklenmeyen deyim %s", DUGUM_ADLARI[d->tur]);
    }
}

/* Bu deyimin icinde, onu iceren switch'ten cikan bir break var mi? (ic dongu ve switch'lere girmeden) */
static bool kir_var(Dugum *d) {
    if (!d) return false;
    switch (d->tur) {
    case D_KIR: return true;
    case D_BLOK: for (Dugum *x = d->a; x; x = x->sonraki) if (kir_var(x)) return true; return false;
    case D_EGER: return kir_var(d->b) || kir_var(d->c);
    default: return false;
    }
}

/* Her yol bir return'e varir mi? (yaklasik ve sagduyulu: emin degilse "hayir") */
static bool hep_doner(Dugum *d) {
    if (!d) return false;
    switch (d->tur) {
    case D_DON: return true;
    case D_BLOK: for (Dugum *x = d->a; x; x = x->sonraki) if (hep_doner(x)) return true; return false;
    case D_EGER: return d->c && hep_doner(d->b) && hep_doner(d->c);
    case D_IKEN: return d->a->tur == D_SAYI && d->a->deger != 0;   /* while (1): ancak return ile cikilir (break'i saymiyoruz) */
    case D_ICIN: return !d->b;
    case D_SECIM: {                               /* default var, hic break yok ve son deyim donuyor */
        bool varsayilan = false;
        Dugum *son = NULL;
        for (Dugum *x = d->b->a; x; x = x->sonraki) { if (x->tur == D_VARSAYILAN) varsayilan = true; if (kir_var(x)) return false; son = x; }
        return varsayilan && hep_doner(son);
    }
    default: return false;
    }
}

/* ---- ust duzey ---- */
static void yerlesikleri_tanit(void) {
    static const struct { const char *ad; int no; } Y[] = {
        {"printf", Y_PRINTF}, {"scanf", Y_SCANF}, {"putchar", Y_PUTCHAR}, {"getchar", Y_GETCHAR},
        {"malloc", Y_MALLOC}, {"free", Y_FREE}, {"exit", Y_EXIT},
    };
    Tip *cp = isaretci(tip_char), *vp = isaretci(tip_void);
    for (int j = 0; j < Y_SAYISI; j++) {
        Tip *t = arena_al(sizeof *t);
        t->tur = TP_FONK; t->taban = tip_int;
        Param *p = arena_al(sizeof *p);
        switch (Y[j].no) {
        case Y_PRINTF: case Y_SCANF: p->tip = cp; t->degisken_arg = true; break;
        case Y_PUTCHAR: case Y_EXIT: p->tip = tip_int; break;
        case Y_MALLOC: p->tip = tip_long; t->taban = vp; break;
        case Y_FREE: p->tip = vp; t->taban = tip_void; break;
        default: p = NULL;
        }
        if (Y[j].no == Y_EXIT) t->taban = tip_void;
        t->paramlar = p; t->param_sayisi = p ? 1 : 0;
        Sembol *s = bildir(Y[j].ad, SM_YERLESIK, t, (Konum){0});
        s->no = Y[j].no;
    }
}

static void fonksiyon(Dugum *d) {
    Tip *ft = d->tip;
    if (ft->taban->tur == TP_DIZI) hata(d->k, "fonksiyon dizi donduremez");
    for (Param *p = ft->paramlar; p; p = p->sonraki) p->tip = tip_boyutlarini_guncelle(p->tip);
    Sembol *s = ara(d->ad);
    if (s && s->tur == SM_YERLESIK) { hata(d->k, "'%s' yerlesik bir fonksiyonun adi", d->ad); return; }
    if (s && s->tur == SM_FONKSIYON) {
        if (!ayni_tip(s->tip, ft)) {
            hata(d->k, "'%s' icin celisen tipler ('%s' ve '%s')", d->ad, tip_metni(ft), tip_metni(s->tip));
            not_(s->k, "onceki bildirim burada");
        }
        if (d->a && s->govde) { hata(d->k, "'%s' yeniden tanimlaniyor", d->ad); not_(s->k, "onceki tanim burada"); return; }
    } else if (s) { hata(d->k, "'%s' baska bir sey olarak bildirilmis", d->ad); return; }
    else {
        s = bildir(d->ad, SM_FONKSIYON, ft, d->k);
        s->no = fonksiyon_sayisi;
        fonksiyonlar[fonksiyon_sayisi++] = s;
    }
    d->sembol = s;
    if (!strcmp(d->ad, "main")) ana_fonksiyon = s;
    if (!d->a) return;
    s->govde = d; s->k = d->k; s->tip = ft;

    gecerli_fonk = s;
    cerceve = cerceve_azami = 0;
    kapsam_ac();
    if (ft->taban->tur == TP_STRUCT) yerel_ayir(tip_long);   /* gizli parametre: donus yerinin adresi */
    for (Param *p = ft->paramlar; p; p = p->sonraki) {
        if (!p->ad) { hata(p->k, "fonksiyon tanimindaki parametrenin adi olmali"); continue; }
        if (p->tip->tur == TP_VOID) { hata(p->k, "parametre void olamaz"); continue; }
        Sembol *ps = bildir(p->ad, SM_DEGISKEN, p->tip, p->k);
        ps->yerel = true;
        ps->ofset = p->ofset = yerel_ayir(p->tip->tur == TP_STRUCT ? p->tip : tip_long);   /* skaler parametreler 8 baytlik yuvalarda */
    }
    blok(d->a, false);                            /* govde, parametrelerle ayni kapsamda */
    kapsam_kapat();
    d->cerceve_boyu = hizala(cerceve_azami, 16);
    if (ft->taban->tur != TP_VOID && strcmp(d->ad, "main") && !hep_doner(d->a)) {
        Konum k = d->k;
        uyari(k, "'%s' her yolda bir deger dondurmuyor olabilir", d->ad);
    }
    gecerli_fonk = NULL;
}

static void global(Dugum *d) {
    d->tip = boyutu_tamamla(tip_boyutlarini_guncelle(d->tip), d->ilk_deger);
    if (!nesne_tipi_tamam(d->tip, d->k, d->ad)) return;
    Sembol *s = bildir(d->ad, SM_DEGISKEN, d->tip, d->k);
    s->ofset = veri_ayir(d->tip->boyut, d->tip->hiza);
    d->sembol = s;
    if (d->ilk_deger) {
        Dugum *bos = NULL, **son = &bos;           /* global ilklendirici dugum uretmez, bellege yazar */
        ilklendir(s, d->tip, 0, d->ilk_deger, &son, true);
    }
}

void anlamlandir(Dugum *program) {
    veri_ayir(0, 1);
    yerlesikleri_tanit();
    for (Dugum *d = program; d; d = d->sonraki) {
        switch (d->tur) {
        case D_STRUCT_TANIMI: struct_yerlesim(d->tip, d->k); break;
        case D_FONKSIYON: fonksiyon(d); break;
        case D_GLOBAL: global(d); break;
        default: break;
        }
    }
    for (int j = 0; j < cagri_n; j++)              /* bagliyicinin (Ders 7.17) "undefined symbol" hatasi */
        if (!cagrilar[j]->sembol->govde) hata(cagrilar[j]->k, "'%s' bildirildi ama hic tanimlanmadi", cagrilar[j]->ad);
    if (!ana_fonksiyon || !ana_fonksiyon->govde) hata((Konum){1, 1, 0, 1}, "'main' fonksiyonu tanimlanmamis");
}
```

</details>

<details>
<summary>bellek.c</summary>

```c
/* bellek.c: yorumlayicinin ve sanal makinenin ortak bellek modeli, aritmetigi ve yerlesik fonksiyonlari. */
#include <stdarg.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "minic.h"

uint8_t *bellek;
int veri_sonu = VERI_BASI;

/* ---- duz bellek ---- */
int veri_ayir(int boyut, int hiza) {
    if (!bellek) bellek = calloc(BELLEK_BOYU, 1);
    veri_sonu = (veri_sonu + hiza - 1) / hiza * hiza;
    int a = veri_sonu;
    veri_sonu += boyut;
    return a;
}

void bellek_hata(const char *bicim, ...) {
    va_list ap; va_start(ap, bicim);
    fflush(stdout);
    fprintf(stderr, "calisma hatasi: ");
    vfprintf(stderr, bicim, ap);
    fprintf(stderr, "\n");
    va_end(ap);
    exit(70);
}

void adres_denetle(int64_t adres, int boy) {
    if (adres < VERI_BASI || adres + boy > BELLEK_BOYU) {
        if (adres >= 0 && adres < VERI_BASI) bellek_hata("NULL isaretci izlendi (adres %lld)", (long long)adres);
        bellek_hata("gecersiz bellek erisimi (adres %lld)", (long long)adres);
    }
}

/* ---- kanonik degerler: her tamsayi tipi int64_t icinde kendi genisligine indirgenmis tutulur ---- */
int64_t donustur(int64_t v, Tip *t) {
    switch (t->tur) {
    case TP_CHAR: return (int8_t)v;
    case TP_INT: return (int32_t)v;
    case TP_UNSIGNED: return (uint32_t)v;
    default: return v;                         /* long ve isaretciler: 64 bit */
    }
}

int64_t bellek_oku(int64_t a, Tip *t) {
    adres_denetle(a, t->boyut);
    uint8_t *p = bellek + a;
    switch (t->tur) {
    case TP_CHAR: return (int8_t)*p;
    case TP_INT: { int32_t v; memcpy(&v, p, 4); return v; }
    case TP_UNSIGNED: { uint32_t v; memcpy(&v, p, 4); return v; }
    default: { int64_t v; memcpy(&v, p, 8); return v; }
    }
}

void bellek_yaz(int64_t a, Tip *t, int64_t v) {
    adres_denetle(a, t->boyut);
    uint8_t *p = bellek + a;
    switch (t->tur) {
    case TP_CHAR: *p = (uint8_t)v; break;
    case TP_INT: case TP_UNSIGNED: { uint32_t w = (uint32_t)v; memcpy(p, &w, 4); break; }
    default: memcpy(p, &v, 8);
    }
}

/* ---- aritmetik ---- */
int64_t aritmetik(TokTur islec, int64_t x, int64_t y, Tip *t, bool *sifira_bolme) {
    uint64_t ux = (uint64_t)x, uy = (uint64_t)y;  /* sarmali toplama/carpma: tasma C'de tanimsiz, bizde sarar */
    int64_t r;
    *sifira_bolme = false;
    switch (islec) {
    case P_ARTI: r = (int64_t)(ux + uy); break;
    case P_EKSI: r = (int64_t)(ux - uy); break;
    case P_YILDIZ: r = (int64_t)(ux * uy); break;
    case P_BOLU: case P_YUZDE:
        if (y == 0) { *sifira_bolme = true; return 0; }
        if (x == INT64_MIN && y == -1) r = islec == P_BOLU ? x : 0;
        else r = islec == P_BOLU ? x / y : x % y;  /* kanonik unsigned degerler pozitif: bolme dogru */
        break;
    case P_VE: r = x & y; break;
    case P_VEYA: r = x | y; break;
    case P_SAPKA: r = x ^ y; break;
    case P_SOLKAY: r = (int64_t)(ux << (y & 63)); break;
    case P_SAGKAY: r = x >> (y & 63); break;   /* unsigned pozitif tutuldugu icin mantiksal kaydirma */
    case P_ESITESIT: return x == y;
    case P_ESITDEGIL: return x != y;
    case P_KUCUK: return t->tur == TP_ISARETCI ? ux < uy : x < y;
    case P_BUYUK: return t->tur == TP_ISARETCI ? ux > uy : x > y;
    case P_KE: return t->tur == TP_ISARETCI ? ux <= uy : x <= y;
    case P_BE: return t->tur == TP_ISARETCI ? ux >= uy : x >= y;
    default: return 0;
    }
    return donustur(r, t);
}

/* ---- yerlesik fonksiyonlar ---- */
static int64_t yigin_ust = BELLEK_BOYU / 2;    /* malloc bu adresten yukari ayirir */

static const char *dizgi(int64_t a) {
    adres_denetle(a, 1);
    for (int64_t i = a; ; i++) { adres_denetle(i, 1); if (!bellek[i]) break; }
    return (const char *)bellek + a;
}

static int64_t printf_(int64_t *arg, int n) {
    const char *f = dizgi(arg[0]);
    int ai = 1, yazilan = 0;
    char bicim[32], tampon[512];
    for (; *f; f++) {
        if (*f != '%') { putchar(*f); yazilan++; continue; }
        const char *bas = f++;
        if (*f == '%') { putchar('%'); yazilan++; continue; }
        while (*f == '-' || *f == '0' || *f == '+' || *f == ' ') f++;
        while (*f >= '0' && *f <= '9') f++;
        bool uzun = false;
        if (*f == 'l') { uzun = true; f++; }
        int m = (int)(f - bas);
        memcpy(bicim, bas, m);
        if (ai >= n) bellek_hata("printf: '%c' icin arguman yok", *f);
        int64_t v = arg[ai++];
        switch (*f) {
        case 'd': case 'i': case 'u': case 'x': case 'X':
            if (uzun) { bicim[m - 1] = 0; strcat(bicim, "ll"); m = (int)strlen(bicim); bicim[m++] = *f; bicim[m] = 0;
                        snprintf(tampon, sizeof tampon, bicim, (long long)v); }
            else { bicim[m] = *f; bicim[m + 1] = 0; snprintf(tampon, sizeof tampon, bicim, (int)v); }
            break;
        case 'c': bicim[m] = 'c'; bicim[m + 1] = 0; snprintf(tampon, sizeof tampon, bicim, (int)v); break;
        case 's': bicim[m] = 's'; bicim[m + 1] = 0; snprintf(tampon, sizeof tampon, bicim, dizgi(v)); break;
        default: bellek_hata("printf: desteklenmeyen bicim '%%%c'", *f);
        }
        fputs(tampon, stdout);
        yazilan += (int)strlen(tampon);
    }
    return yazilan;
}

static int64_t scanf_(int64_t *arg, int n) {
    const char *f = dizgi(arg[0]);
    int ai = 1, okunan = 0;
    for (; *f; f++) {
        if (*f == ' ') continue;
        if (*f != '%') bellek_hata("scanf: MiniC yalnizca %%d okuyabiliyor");
        f++;
        int genislik = 0;
        while (*f >= '0' && *f <= '9') genislik = genislik * 10 + (*f++ - '0');
        if (*f != 'd') bellek_hata("scanf: MiniC yalnizca %%d okuyabiliyor");
        char bicim[16];
        if (genislik) snprintf(bicim, sizeof bicim, "%%%dd", genislik); else strcpy(bicim, "%d");
        int v, r = scanf(bicim, &v);
        if (r == EOF) return okunan ? okunan : -1;
        if (r == 0) return okunan;
        if (ai >= n) bellek_hata("scanf: arguman eksik");
        bellek_yaz(arg[ai++], tip_int, v);
        okunan++;
    }
    return okunan;
}

int64_t yerlesik_cagir(int no, int64_t *arg, int n) {
    switch (no) {
    case Y_PRINTF: return printf_(arg, n);
    case Y_SCANF: fflush(stdout); return scanf_(arg, n);
    case Y_PUTCHAR: return putchar((int)arg[0]);
    case Y_GETCHAR: fflush(stdout); return getchar();
    case Y_MALLOC: {
        int64_t a = (yigin_ust + 15) & ~(int64_t)15;
        if (arg[0] < 0 || a + arg[0] > BELLEK_BOYU) return 0;
        yigin_ust = a + arg[0];
        return a;
    }
    case Y_FREE: return 0;                     /* bump ayirici: serbest birakma yok */
    case Y_EXIT: fflush(stdout); exit((int)arg[0]);
    }
    return 0;
}
```

</details>

<details>
<summary>yorumla.c</summary>

```c
/* yorumla.c: tipli AST'yi dogrudan calistiran agac yuruyen yorumlayici (Ders 15.19). */
#include <pthread.h>
#include <stdio.h>
#include <string.h>
#include "minic.h"

/* ---- cagri yigini ---- */
static int64_t fp;                              /* gecerli cercevenin basi */
static int64_t sp;                              /* yiginin ilk bos adresi */
static int derinlik;                            /* yorumlayicinin kendi C yigini da sinirli */
enum { YIGIN_SONU = BELLEK_BOYU / 2, AZAMI_DERINLIK = 100000 };

/* ---- denetim akisi: return, break ve continue bir deyimden yukari dogru tasinir ---- */
typedef enum { NORMAL, DONUS, KIRIS, DEVAMIS } Akis;
static int64_t donus_degeri;

static int64_t deger(Dugum *d);
static Akis calistir(Dugum *d);

/* ---- lvalue'lar adrese, digerleri degere degerlendirilir ---- */
static int64_t adres(Dugum *d) {
    switch (d->tur) {
    case D_AD: return (d->sembol->yerel ? fp : 0) + d->sembol->ofset + d->deger;
    case D_ICERIK: return deger(d->a);
    case D_UYE: return deger(d->a) + d->uye->ofset;   /* struct degerli ifade: adresi */
    case D_DIZGI: return d->deger;
    default: return deger(d);                   /* struct donduren cagri, struct atamasi */
    }
}

static int64_t cagir(Sembol *f, int64_t *arg, int n, int64_t donus_yeri) {
    Dugum *g = f->govde;
    int64_t eski_fp = fp, eski_sp = sp;
    int64_t yeni = (sp + 15) & ~(int64_t)15;
    if (yeni + g->cerceve_boyu > YIGIN_SONU || derinlik == AZAMI_DERINLIK)
        bellek_hata("yigin tasmasi ('%s' cagrilirken, derinlik %d)", f->ad, derinlik);
    if (f->tip->taban->tur == TP_STRUCT) bellek_yaz(yeni, tip_long, donus_yeri);
    int j = 0;
    for (Param *p = f->tip->paramlar; p && j < n; p = p->sonraki, j++) {
        if (p->tip->tur == TP_STRUCT) memmove(bellek + yeni + p->ofset, bellek + arg[j], p->tip->boyut);
        else bellek_yaz(yeni + p->ofset, p->tip, arg[j]);
    }
    fp = yeni; sp = yeni + g->cerceve_boyu;
    donus_degeri = 0;
    derinlik++;
    calistir(g->a);
    derinlik--;
    int64_t v = donus_degeri;
    fp = eski_fp; sp = eski_sp;
    return v;
}

static int64_t deger(Dugum *d) {
    switch (d->tur) {
    case D_SAYI: return d->deger;
    case D_AD: case D_ICERIK: case D_UYE: case D_DIZGI: return adres(d);   /* struct ve diziler */
    case D_YUKLE: return bellek_oku(adres(d->a), d->tip);
    case D_CURUME: return adres(d->a);
    case D_ADRES: return adres(d->a);
    case D_DONUSUM: {
        int64_t v = deger(d->a);
        return d->tip->tur == TP_VOID ? 0 : donustur(v, d->tip);
    }
    case D_IKILI: {
        int64_t x = deger(d->a), y = deger(d->b);
        bool sb;
        int64_t r = aritmetik(d->islec, x, y, d->a->tip, &sb);
        if (sb) bellek_hata("sifira bolme (satir %d)", d->k.satir);
        return d->tip->tur == TP_ISARETCI ? r : donustur(r, d->tip);
    }
    case D_TEKLI: {
        int64_t v = deger(d->a);
        if (d->islec == P_UNLEM) return !v;
        return donustur(d->islec == P_EKSI ? (int64_t)(0 - (uint64_t)v) : ~v, d->tip);
    }
    case D_ATAMA: {
        int64_t a = adres(d->a);
        if (d->tip->tur == TP_STRUCT) {
            int64_t k = deger(d->b);
            adres_denetle(a, d->tip->boyut); adres_denetle(k, d->tip->boyut);
            memmove(bellek + a, bellek + k, d->tip->boyut);
            return a;
        }
        int64_t v = deger(d->b);
        bellek_yaz(a, d->tip, v);
        return v;
    }
    case D_BILESIK: {
        int64_t a = adres(d->a);
        int64_t eski = bellek_oku(a, d->tip), y = deger(d->b), yeni;
        if (d->islem_tipi->tur == TP_ISARETCI) yeni = d->islec == P_ARTI ? eski + y : eski - y;
        else {
            bool sb;
            yeni = aritmetik(d->islec, donustur(eski, d->islem_tipi), y, d->islem_tipi, &sb);
            if (sb) bellek_hata("sifira bolme (satir %d)", d->k.satir);
        }
        yeni = donustur(yeni, d->tip);
        bellek_yaz(a, d->tip, yeni);
        return yeni;
    }
    case D_ONEK: case D_SONEK: {
        int64_t a = adres(d->a);
        int64_t eski = bellek_oku(a, d->tip);
        int64_t adim = d->tip->tur == TP_ISARETCI ? d->tip->taban->boyut : 1;
        int64_t yeni = donustur(d->islec == P_ARTIARTI ? eski + adim : eski - adim, d->tip);
        bellek_yaz(a, d->tip, yeni);
        return d->tur == D_ONEK ? yeni : eski;
    }
    case D_MANTIK_VE: return deger(d->a) && deger(d->b);
    case D_MANTIK_VEYA: return deger(d->a) || deger(d->b);
    case D_KOSUL: return deger(d->a) ? deger(d->b) : deger(d->c);
    case D_VIRGUL: deger(d->a); return deger(d->b);
    case D_CAGRI: {
        int64_t arg[64]; int n = 0;
        for (Dugum *a = d->b; a; a = a->sonraki) arg[n++] = deger(a);
        if (d->sembol->tur == SM_YERLESIK) return yerlesik_cagir(d->sembol->no, arg, n);
        return cagir(d->sembol, arg, n, fp + d->gecici);
    }
    default:
        bellek_hata("yorumlayici: beklenmeyen dugum %s", DUGUM_ADLARI[d->tur]);
        return 0;
    }
}

/* ---- deyimler ---- */
static Akis calistir(Dugum *d) {
    switch (d->tur) {
    case D_BLOK:
        for (Dugum *x = d->a; x; x = x->sonraki) {
            Akis a = calistir(x);
            if (a != NORMAL) return a;
        }
        return NORMAL;
    case D_YEREL:
        if (d->ilk_deger) {
            if (d->ilk_deger->tur == D_BLOK) {     /* liste: once sifirla, sonra verilen ogeleri yaz */
                memset(bellek + fp + d->sembol->ofset, 0, d->tip->boyut);
                for (Dugum *x = d->ilk_deger->a; x; x = x->sonraki) deger(x);
            } else deger(d->ilk_deger);
        }
        return NORMAL;
    case D_IFADE_DEYIMI: deger(d->a); return NORMAL;
    case D_BOS: case D_DURUM: case D_VARSAYILAN: return NORMAL;
    case D_EGER:
        if (deger(d->a)) return calistir(d->b);
        return d->c ? calistir(d->c) : NORMAL;
    case D_IKEN:
        while (deger(d->a)) {
            Akis a = calistir(d->b);
            if (a == KIRIS) break;
            if (a == DONUS) return a;
        }
        return NORMAL;
    case D_YAP:
        do {
            Akis a = calistir(d->b);
            if (a == KIRIS) break;
            if (a == DONUS) return a;
        } while (deger(d->a));
        return NORMAL;
    case D_ICIN:
        if (d->a) calistir(d->a);
        for (; !d->b || deger(d->b); d->c ? deger(d->c) : 0) {
            Akis a = calistir(d->d);
            if (a == KIRIS) break;
            if (a == DONUS) return a;
        }
        return NORMAL;
    case D_DON:
        if (d->a) {
            int64_t v = deger(d->a);
            if (d->a->tip->tur == TP_STRUCT) {     /* gizli parametredeki adrese kopyala */
                int64_t hedef = bellek_oku(fp, tip_long);
                memmove(bellek + hedef, bellek + v, d->a->tip->boyut);
                v = hedef;
            }
            donus_degeri = v;
        }
        return DONUS;
    case D_KIR: return KIRIS;
    case D_DEVAM: return DEVAMIS;
    case D_SECIM: {
        int64_t v = deger(d->a);
        Dugum *bas = NULL;
        for (Dugum *x = d->b->a; x; x = x->sonraki)
            if ((x->tur == D_DURUM && x->deger == v) || (x->tur == D_VARSAYILAN && !bas)) {
                bas = x;
                if (x->tur == D_DURUM) break;
            }
        for (Dugum *x = bas; x; x = x->sonraki) {   /* eslesen etiketten itibaren duserek (fallthrough) */
            Akis a = calistir(x);
            if (a == KIRIS) break;
            if (a != NORMAL) return a;
        }
        return NORMAL;
    }
    default:
        bellek_hata("yorumlayici: beklenmeyen deyim %s", DUGUM_ADLARI[d->tur]);
        return NORMAL;
    }
}

/* Her yorumlanan cagri, yorumlayicinin kendi C yigininda yuzlerce bayt tutuyor (cagir, calistir, deger...).
   Varsayilan 8 MB'lik yigin derin ozyinelemede MiniC'nin kendi sinirindan once tasardi; bu yuzden yorumlayici,
   1 GB yiginli ayri bir is parcaciginda calisiyor. */
static int sonuc;
static void *calistir_is(void *x) {
    (void)x;
    sp = (veri_sonu + 15) & ~(int64_t)15;
    fp = sp;
    sonuc = (int)cagir(ana_fonksiyon, NULL, 0, 0);
    return NULL;
}

int yorumla(Dugum *program) {
    (void)program;
    pthread_attr_t a;
    pthread_attr_init(&a);
    pthread_attr_setstacksize(&a, (size_t)1 << 30);
    pthread_t t;
    if (pthread_create(&t, &a, calistir_is, NULL)) calistir_is(NULL);
    else pthread_join(t, NULL);
    return sonuc;
}
```

</details>

<details>
<summary>bytecode.h</summary>

```c
/* bytecode.h: MiniC sanal makinesinin komut kumesi. Kod, int64_t'lerden olusan bir dizi:
   her komut bir islem kodu ve (varsa) islenenleri. */
#ifndef BYTECODE_H
#define BYTECODE_H
#include "minic.h"

#define KOMUTLAR(X) \
    X(SABIT, 1)       /* v: v'yi yigina it */ \
    X(YEREL_ADR, 1)   /* o: fp + o */ \
    X(OKU1, 0) X(OKU4, 0) X(OKU4U, 0) X(OKU8, 0)      /* adres -> deger (char, int, unsigned, 8 bayt) */ \
    X(YAZ1, 0) X(YAZ4, 0) X(YAZ8, 0)                   /* adres deger -> deger */ \
    X(KOPYALA, 1)     /* n: hedef kaynak -> hedef (struct atamasi) */ \
    X(SIFIRLA, 2)     /* o n: cercevede [fp+o, fp+o+n) sifirla */ \
    X(TOPLA, 0) X(CIKAR, 0) X(CARP, 0) X(BOL, 0) X(MOD, 0) \
    X(VE, 0) X(VEYA, 0) X(XOR, 0) X(SOLKAY, 0) X(SAGKAY, 0) \
    X(ESIT, 0) X(ESITDEGIL, 0) X(KUCUK, 0) X(KE, 0) X(BUYUK, 0) X(BE, 0) \
    X(NEG, 0) X(TERS, 0) X(DEGIL, 0) \
    X(KES1, 0) X(KES4, 0) X(KES4U, 0)                 /* char, int, unsigned genisligine indir */ \
    X(ONEK, 2) X(SONEK, 2)                             /* t adim: adres -> yeni / eski deger */ \
    X(ATLA, 1) X(ATLA_SIFIRSA, 1) X(ATLA_DEGILSE, 1)   /* h: hedef komut indisi */ \
    X(SECIM, -1)      /* n varsayilan (deger hedef)*n */ \
    X(DUP, 0) X(POP, 0) \
    X(CAGIR, 2)       /* f n: n argumanla f fonksiyonunu cagir */ \
    X(YERLESIK, 2)    /* y n: yerlesik fonksiyon */ \
    X(DON, 0)         /* deger -> cagirana don */ \
    X(DON_STRUCT, 1)  /* n: kaynak -> gizli parametredeki adrese n bayt kopyala, adresi dondur */

#define ENUM(ad, n) OP_##ad,
typedef enum { KOMUTLAR(ENUM) OP_SAYISI } Islem;
#undef ENUM

struct Kod {
    int64_t *k; int n, kap;
    int fonk_bas[1024];                        /* her fonksiyonun ilk komutu */
};

extern const char *KOMUT_ADLARI[OP_SAYISI];
extern const int KOMUT_ISLENEN[OP_SAYISI];
#endif
```

</details>

<details>
<summary>bytecode.c</summary>

```c
/* bytecode.c: tipli AST'den yigin makinesi bytecode'u ureten derleyici (Ders 15.20). */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "bytecode.h"

#define AD(ad, n) #ad,
const char *KOMUT_ADLARI[OP_SAYISI] = { KOMUTLAR(AD) };
#undef AD
#define ISL(ad, n) n,
const int KOMUT_ISLENEN[OP_SAYISI] = { KOMUTLAR(ISL) };
#undef ISL

static Kod *kod;

/* ---- komut yazma ---- */
static int yaz(int64_t w) {
    if (kod->n == kod->kap) { kod->kap = kod->kap ? kod->kap * 2 : 4096; kod->k = realloc(kod->k, kod->kap * sizeof *kod->k); }
    kod->k[kod->n] = w;
    return kod->n++;
}
static void op0(Islem o) { yaz(o); }
static void op1(Islem o, int64_t a) { yaz(o); yaz(a); }
static void op2(Islem o, int64_t a, int64_t b) { yaz(o); yaz(a); yaz(b); }
static int atla(Islem o) { yaz(o); return yaz(-1); }   /* hedefi sonra yamanacak yerin indisi */
static void yama(int yer) { kod->k[yer] = kod->n; }     /* "simdiki yer"e atla */

/* ---- break/continue hedefleri: yama listeleri ---- */
typedef struct Dongu { int kir[256], kn, devam[256], dn; struct Dongu *dis; bool secim; } Dongu;
static Dongu *dongu;

/* ---- switch: SECIM tablosunun yeri ---- */
typedef struct { int tablo, n; } SecimTablo;
static SecimTablo *secim;

static int tip_kodu(Tip *t) {
    switch (t->tur) { case TP_CHAR: return 1; case TP_INT: return 4; case TP_UNSIGNED: return 5; default: return 8; }
}
static void oku(Tip *t) {
    switch (t->tur) { case TP_CHAR: op0(OP_OKU1); break; case TP_INT: op0(OP_OKU4); break; case TP_UNSIGNED: op0(OP_OKU4U); break; default: op0(OP_OKU8); }
}
static void yaz_(Tip *t) {
    switch (t->tur) { case TP_CHAR: op0(OP_YAZ1); break; case TP_INT: case TP_UNSIGNED: op0(OP_YAZ4); break; default: op0(OP_YAZ8); }
}
static void kes(Tip *t) {                       /* sonucu t'nin genisligine indir (sarma) */
    switch (t->tur) { case TP_CHAR: op0(OP_KES1); break; case TP_INT: op0(OP_KES4); break; case TP_UNSIGNED: op0(OP_KES4U); break; default: break; }
}
static Islem islem(TokTur t) {
    switch (t) {
    case P_ARTI: return OP_TOPLA; case P_EKSI: return OP_CIKAR; case P_YILDIZ: return OP_CARP;
    case P_BOLU: return OP_BOL; case P_YUZDE: return OP_MOD; case P_VE: return OP_VE; case P_VEYA: return OP_VEYA;
    case P_SAPKA: return OP_XOR; case P_SOLKAY: return OP_SOLKAY; case P_SAGKAY: return OP_SAGKAY;
    case P_ESITESIT: return OP_ESIT; case P_ESITDEGIL: return OP_ESITDEGIL; case P_KUCUK: return OP_KUCUK;
    case P_KE: return OP_KE; case P_BUYUK: return OP_BUYUK; case P_BE: return OP_BE;
    default: return OP_SAYISI;
    }
}

static void deger(Dugum *d);

/* ---- ifadeler ---- */
static void adres(Dugum *d) {
    switch (d->tur) {
    case D_AD:
        if (d->sembol->yerel) op1(OP_YEREL_ADR, d->sembol->ofset + d->deger);
        else op1(OP_SABIT, d->sembol->ofset + d->deger);
        break;
    case D_ICERIK: deger(d->a); break;
    case D_UYE:
        deger(d->a);
        if (d->uye->ofset) { op1(OP_SABIT, d->uye->ofset); op0(OP_TOPLA); }
        break;
    case D_DIZGI: op1(OP_SABIT, d->deger); break;
    default: deger(d);
    }
}

static bool zaten_kanonik(Tip *kaynak, Tip *hedef) {   /* bu donusum hicbir sey yapmiyor mu? */
    if (hedef->tur == TP_LONG || hedef->tur == TP_ISARETCI) return true;   /* isaret/sifir genisletme zaten yapilmis */
    if (hedef->tur == TP_INT) return kaynak->tur == TP_CHAR || kaynak->tur == TP_INT;
    if (hedef->tur == TP_UNSIGNED) return kaynak->tur == TP_UNSIGNED;
    return kaynak->tur == TP_CHAR;
}

static void deger(Dugum *d) {
    switch (d->tur) {
    case D_SAYI: op1(OP_SABIT, d->deger); break;
    case D_AD: case D_ICERIK: case D_UYE: case D_DIZGI: adres(d); break;
    case D_YUKLE: adres(d->a); oku(d->tip); break;
    case D_CURUME: case D_ADRES: adres(d->a); break;
    case D_DONUSUM:
        deger(d->a);
        if (d->tip->tur == TP_VOID) { op0(OP_POP); op1(OP_SABIT, 0); }
        else if (!zaten_kanonik(d->a->tip, d->tip)) kes(d->tip);
        break;
    case D_IKILI:
        deger(d->a); deger(d->b);
        op0(islem(d->islec));
        if (islem(d->islec) < OP_ESIT) kes(d->tip);
        break;
    case D_TEKLI:
        deger(d->a);
        if (d->islec == P_UNLEM) op0(OP_DEGIL);
        else { op0(d->islec == P_EKSI ? OP_NEG : OP_TERS); kes(d->tip); }
        break;
    case D_ATAMA:
        adres(d->a); deger(d->b);
        if (d->tip->tur == TP_STRUCT) op1(OP_KOPYALA, d->tip->boyut); else yaz_(d->tip);
        break;
    case D_BILESIK:
        adres(d->a); op0(OP_DUP); oku(d->tip);
        if (d->islem_tipi->tur == TP_ISARETCI) { deger(d->b); op0(d->islec == P_ARTI ? OP_TOPLA : OP_CIKAR); }
        else {
            if (!zaten_kanonik(d->tip, d->islem_tipi)) kes(d->islem_tipi);
            deger(d->b);
            op0(islem(d->islec));
            kes(d->islem_tipi);
            if (!zaten_kanonik(d->islem_tipi, d->tip)) kes(d->tip);
        }
        yaz_(d->tip);
        break;
    case D_ONEK: case D_SONEK: {
        int64_t adim = d->tip->tur == TP_ISARETCI ? d->tip->taban->boyut : 1;
        adres(d->a);
        op2(d->tur == D_ONEK ? OP_ONEK : OP_SONEK, tip_kodu(d->tip), d->islec == P_ARTIARTI ? adim : -adim);
        break;
    }
    case D_MANTIK_VE: case D_MANTIK_VEYA: {     /* kisa devre */
        Islem kisa = d->tur == D_MANTIK_VE ? OP_ATLA_SIFIRSA : OP_ATLA_DEGILSE;
        deger(d->a); int j1 = atla(kisa);
        deger(d->b); int j2 = atla(kisa);
        op1(OP_SABIT, d->tur == D_MANTIK_VE); int j3 = atla(OP_ATLA);
        yama(j1); yama(j2);
        op1(OP_SABIT, d->tur != D_MANTIK_VE);
        yama(j3);
        break;
    }
    case D_KOSUL: {
        deger(d->a); int j1 = atla(OP_ATLA_SIFIRSA);
        deger(d->b); int j2 = atla(OP_ATLA);
        yama(j1); deger(d->c); yama(j2);
        break;
    }
    case D_VIRGUL: deger(d->a); op0(OP_POP); deger(d->b); break;
    case D_CAGRI: {
        int n = 0;
        if (d->tip->tur == TP_STRUCT) { op1(OP_YEREL_ADR, d->gecici); n++; }   /* gizli ilk arguman */
        for (Dugum *a = d->b; a; a = a->sonraki) { deger(a); n++; }
        if (d->sembol->tur == SM_YERLESIK) op2(OP_YERLESIK, d->sembol->no, n);
        else op2(OP_CAGIR, d->sembol->no, n);
        break;
    }
    default:
        fprintf(stderr, "bytecode: beklenmeyen dugum %s\n", DUGUM_ADLARI[d->tur]);
        exit(1);
    }
}

/* ---- deyimler ---- */
static void deyim(Dugum *d);

static void dongu_ac(Dongu *g, bool secim_mi) { memset(g, 0, sizeof *g); g->dis = dongu; g->secim = secim_mi; dongu = g; }
static void dongu_kapat(int devam_hedefi) {
    for (int j = 0; j < dongu->kn; j++) yama(dongu->kir[j]);
    for (int j = 0; j < dongu->dn; j++) kod->k[dongu->devam[j]] = devam_hedefi;
    dongu = dongu->dis;
}

static void deyim(Dugum *d) {
    switch (d->tur) {
    case D_BLOK: for (Dugum *x = d->a; x; x = x->sonraki) deyim(x); break;
    case D_YEREL:
        if (!d->ilk_deger) break;
        if (d->ilk_deger->tur == D_BLOK) {
            op2(OP_SIFIRLA, d->sembol->ofset, d->tip->boyut);
            for (Dugum *x = d->ilk_deger->a; x; x = x->sonraki) { deger(x); op0(OP_POP); }
        } else { deger(d->ilk_deger); op0(OP_POP); }
        break;
    case D_IFADE_DEYIMI: deger(d->a); op0(OP_POP); break;
    case D_BOS: case D_VARSAYILAN: break;
    case D_EGER: {
        deger(d->a); int j1 = atla(OP_ATLA_SIFIRSA);
        deyim(d->b);
        if (d->c) { int j2 = atla(OP_ATLA); yama(j1); deyim(d->c); yama(j2); }
        else yama(j1);
        break;
    }
    case D_IKEN: {
        Dongu g; dongu_ac(&g, false);
        int bas = kod->n;
        deger(d->a); int cik = atla(OP_ATLA_SIFIRSA);
        deyim(d->b);
        op1(OP_ATLA, bas);
        yama(cik);
        dongu_kapat(bas);
        break;
    }
    case D_YAP: {
        Dongu g; dongu_ac(&g, false);
        int bas = kod->n;
        deyim(d->b);
        int kosul = kod->n;
        deger(d->a); op1(OP_ATLA_DEGILSE, bas);
        dongu_kapat(kosul);
        break;
    }
    case D_ICIN: {
        if (d->a) deyim(d->a);
        Dongu g; dongu_ac(&g, false);
        int bas = kod->n, cik = -1;
        if (d->b) { deger(d->b); cik = atla(OP_ATLA_SIFIRSA); }
        deyim(d->d);
        int adim = kod->n;
        if (d->c) { deger(d->c); op0(OP_POP); }
        op1(OP_ATLA, bas);
        if (cik >= 0) yama(cik);
        dongu_kapat(adim);
        break;
    }
    case D_DON:
        if (!d->a) op1(OP_SABIT, 0);
        else deger(d->a);
        if (d->a && d->a->tip->tur == TP_STRUCT) op1(OP_DON_STRUCT, d->a->tip->boyut);
        else op0(OP_DON);
        break;
    case D_KIR: dongu->kir[dongu->kn++] = atla(OP_ATLA); break;
    case D_DEVAM: {
        Dongu *g = dongu;
        while (g->secim) g = g->dis;            /* switch icindeki continue, dongunun */
        g->devam[g->dn++] = atla(OP_ATLA);
        break;
    }
    case D_SECIM: {
        int n = 0;
        for (Dugum *x = d->b->a; x; x = x->sonraki) n += x->tur == D_DURUM;
        deger(d->a);
        op0(OP_SECIM); yaz(n);
        SecimTablo t = { kod->n, 0 }, *onceki = secim;
        yaz(-1);                                 /* varsayilan hedef */
        for (int j = 0; j < n; j++) { yaz(0); yaz(-1); }
        secim = &t;
        Dongu g; dongu_ac(&g, true);
        for (Dugum *x = d->b->a; x; x = x->sonraki) {
            if (x->tur == D_DURUM) { kod->k[t.tablo + 1 + 2 * t.n] = x->deger; kod->k[t.tablo + 2 + 2 * t.n] = kod->n; t.n++; }
            else if (x->tur == D_VARSAYILAN) kod->k[t.tablo] = kod->n;
            deyim(x);
        }
        if (kod->k[t.tablo] < 0) kod->k[t.tablo] = kod->n;   /* default yoksa: switch'in sonu */
        dongu_kapat(-1);
        secim = onceki;
        break;
    }
    case D_DURUM: break;
    default:
        fprintf(stderr, "bytecode: beklenmeyen deyim %s\n", DUGUM_ADLARI[d->tur]);
        exit(1);
    }
}

Kod *bytecode_uret(Dugum *program) {
    kod = calloc(1, sizeof *kod);
    for (int j = 0; j < fonksiyon_sayisi; j++) {
        Sembol *f = fonksiyonlar[j];
        kod->fonk_bas[j] = kod->n;
        if (!f->govde) continue;
        deyim(f->govde->a);
        op1(OP_SABIT, 0); op0(OP_DON);          /* sondan dusen fonksiyon 0 dondurur */
    }
    (void)program;
    return kod;
}

/* ---- okunabilir dokum ---- */
void bytecode_yaz(Kod *k, const char *yalniz) {
    for (int j = 0; j < fonksiyon_sayisi; j++) {
        Sembol *f = fonksiyonlar[j];
        if (!f->govde || (yalniz && strcmp(yalniz, f->ad))) continue;
        int son = j + 1 < fonksiyon_sayisi ? k->fonk_bas[j + 1] : k->n;
        printf("%s:  (cerceve %d bayt)\n", f->ad, f->govde->cerceve_boyu);
        for (int pc = k->fonk_bas[j]; pc < son; ) {
            Islem o = (Islem)k->k[pc];
            printf("%6d  %s", pc, KOMUT_ADLARI[o]);
            if (KOMUT_ISLENEN[o]) printf("%*s", 12 - (int)strlen(KOMUT_ADLARI[o]), "");
            if (o == OP_SECIM) {
                int n = (int)k->k[pc + 1];
                printf("  %d durum, varsayilan -> %lld", n, (long long)k->k[pc + 2]);
                for (int i = 0; i < n; i++) printf(", %lld -> %lld", (long long)k->k[pc + 3 + 2 * i], (long long)k->k[pc + 4 + 2 * i]);
                printf("\n");
                pc += 3 + 2 * n;
                continue;
            }
            for (int i = 1; i <= KOMUT_ISLENEN[o]; i++) printf(" %lld", (long long)k->k[pc + i]);
            if (o == OP_CAGIR) printf("    ; %s", fonksiyonlar[k->k[pc + 1]]->ad);
            if (o == OP_YERLESIK) { static const char *Y[] = {"printf", "scanf", "putchar", "getchar", "malloc", "free", "exit"}; printf("    ; %s", Y[k->k[pc + 1]]); }
            printf("\n");
            pc += 1 + KOMUT_ISLENEN[o];
        }
    }
}
```

</details>

<details>
<summary>vm.c</summary>

```c
/* vm.c: MiniC bytecode'unu calistiran yigin makinesi (Ders 15.21). */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "bytecode.h"

enum { YIGIN_SONU = BELLEK_BOYU / 2, DEGER_YIGINI = 1 << 16, CAGRI_DERINLIGI = 100000 };
typedef struct { const int64_t *pc; int64_t fp, msp; } Cerceve;
static Cerceve cagrilar[CAGRI_DERINLIGI];
static int64_t deger_yigini[DEGER_YIGINI];

#ifdef SAYAC                                     /* -DSAYAC: calisan komutlari turlerine gore say */
long long komut_sayisi, tur_sayisi[OP_SAYISI];
#define SAY komut_sayisi++, tur_sayisi[*pc]++,
#else
#define SAY
#endif
#define ADRES(a, n) do { if ((a) < VERI_BASI || (a) + (n) > BELLEK_BOYU) adres_denetle((a), (n)); } while (0)

/* ---- 1. switch ile dagitim: her komuttan sonra dongunun basina, tek bir dolayli atlama ---- */
static int vm_switch(Kod *kodu) {
    const int64_t *k = kodu->k, *pc;
    int64_t *st = deger_yigini, fp, msp;
    int cn = 0;
#define DAGIT     switch ((Islem)*pc)
#define KOMUT(ad) case OP_##ad:
#define SONRAKI   SAY 0; continue
#define BILINMEYEN default: bellek_hata("bilinmeyen komut %lld", (long long)*pc);
    msp = (veri_sonu + 15) & ~(int64_t)15;
    fp = msp;
    cagrilar[cn++] = (Cerceve){ NULL, fp, msp };
    msp += ana_fonksiyon->govde->cerceve_boyu;
    pc = k + kodu->fonk_bas[ana_fonksiyon->no];
#include "vm_govde.h"
#undef DAGIT
#undef KOMUT
#undef SONRAKI
#undef BILINMEYEN
}

/* ---- 2. hesaplanmis goto: her komutun sonunda bir sonrakinin etiketine dogrudan atlama ---- */
static int vm_goto(Kod *kodu) {
#define ETIKET(ad, n) &&E_##ad,
    static void *etiketler[] = { KOMUTLAR(ETIKET) };
#undef ETIKET
    const int64_t *k = kodu->k, *pc;
    int64_t *st = deger_yigini, fp, msp;
    int cn = 0;
#define DAGIT     goto *etiketler[*pc];
#define KOMUT(ad) E_##ad:
#define SONRAKI   SAY 0; goto *etiketler[*pc]
#define BILINMEYEN
    msp = (veri_sonu + 15) & ~(int64_t)15;
    fp = msp;
    cagrilar[cn++] = (Cerceve){ NULL, fp, msp };
    msp += ana_fonksiyon->govde->cerceve_boyu;
    pc = k + kodu->fonk_bas[ana_fonksiyon->no];
#include "vm_govde.h"
#undef DAGIT
#undef KOMUT
#undef SONRAKI
#undef BILINMEYEN
}

int vm_calistir(Kod *kod) {
    const char *d = getenv("MINIC_DAGITIM");
    int r = d && !strcmp(d, "switch") ? vm_switch(kod) : vm_goto(kod);
#ifdef SAYAC
    fflush(stdout);
    fprintf(stderr, "%lld komut calisti\n", komut_sayisi);
    for (int s = 0; s < 6; s++) {                /* en sik alti komut */
        int en = 0;
        for (int o = 0; o < OP_SAYISI; o++) if (tur_sayisi[o] > tur_sayisi[en]) en = o;
        fprintf(stderr, "  %-12s %5.1f%%\n", KOMUT_ADLARI[en], 100.0 * tur_sayisi[en] / komut_sayisi);
        tur_sayisi[en] = -1;
    }
#endif
    return r;
}
```

</details>

<details>
<summary>vm_govde.h</summary>

```c
/* vm_govde.h: sanal makinenin komut dongusu. vm.c bunu iki kez iceriyor:
   bir kez switch ile, bir kez hesaplanmis goto (computed goto) ile dagitim yapacak sekilde. */
{
    for (;;) {
        DAGIT {
        KOMUT(SABIT)     *++st = pc[1]; pc += 2; SONRAKI;
        KOMUT(YEREL_ADR) *++st = fp + pc[1]; pc += 2; SONRAKI;
        KOMUT(OKU1)      { ADRES(st[0], 1); st[0] = (int8_t)bellek[st[0]]; pc++; SONRAKI; }
        KOMUT(OKU4)      { ADRES(st[0], 4); int32_t v; memcpy(&v, bellek + st[0], 4); st[0] = v; pc++; SONRAKI; }
        KOMUT(OKU4U)     { ADRES(st[0], 4); uint32_t v; memcpy(&v, bellek + st[0], 4); st[0] = v; pc++; SONRAKI; }
        KOMUT(OKU8)      { ADRES(st[0], 8); int64_t v; memcpy(&v, bellek + st[0], 8); st[0] = v; pc++; SONRAKI; }
        KOMUT(YAZ1)      { ADRES(st[-1], 1); bellek[st[-1]] = (uint8_t)st[0]; st[-1] = st[0]; st--; pc++; SONRAKI; }
        KOMUT(YAZ4)      { ADRES(st[-1], 4); uint32_t v = (uint32_t)st[0]; memcpy(bellek + st[-1], &v, 4); st[-1] = st[0]; st--; pc++; SONRAKI; }
        KOMUT(YAZ8)      { ADRES(st[-1], 8); memcpy(bellek + st[-1], &st[0], 8); st[-1] = st[0]; st--; pc++; SONRAKI; }
        KOMUT(KOPYALA)   { ADRES(st[-1], pc[1]); ADRES(st[0], pc[1]); memmove(bellek + st[-1], bellek + st[0], pc[1]); st--; pc += 2; SONRAKI; }
        KOMUT(SIFIRLA)   memset(bellek + fp + pc[1], 0, pc[2]); pc += 3; SONRAKI;
        KOMUT(TOPLA)     st[-1] = (int64_t)((uint64_t)st[-1] + (uint64_t)st[0]); st--; pc++; SONRAKI;
        KOMUT(CIKAR)     st[-1] = (int64_t)((uint64_t)st[-1] - (uint64_t)st[0]); st--; pc++; SONRAKI;
        KOMUT(CARP)      st[-1] = (int64_t)((uint64_t)st[-1] * (uint64_t)st[0]); st--; pc++; SONRAKI;
        KOMUT(BOL)       if (!st[0]) bellek_hata("sifira bolme"); st[-1] = st[-1] == INT64_MIN && st[0] == -1 ? INT64_MIN : st[-1] / st[0]; st--; pc++; SONRAKI;
        KOMUT(MOD)       if (!st[0]) bellek_hata("sifira bolme"); st[-1] = st[0] == -1 ? 0 : st[-1] % st[0]; st--; pc++; SONRAKI;
        KOMUT(VE)        st[-1] &= st[0]; st--; pc++; SONRAKI;
        KOMUT(VEYA)      st[-1] |= st[0]; st--; pc++; SONRAKI;
        KOMUT(XOR)       st[-1] ^= st[0]; st--; pc++; SONRAKI;
        KOMUT(SOLKAY)    st[-1] = (int64_t)((uint64_t)st[-1] << (st[0] & 63)); st--; pc++; SONRAKI;
        KOMUT(SAGKAY)    st[-1] >>= (st[0] & 63); st--; pc++; SONRAKI;
        KOMUT(ESIT)      st[-1] = st[-1] == st[0]; st--; pc++; SONRAKI;
        KOMUT(ESITDEGIL) st[-1] = st[-1] != st[0]; st--; pc++; SONRAKI;
        KOMUT(KUCUK)     st[-1] = st[-1] < st[0]; st--; pc++; SONRAKI;
        KOMUT(KE)        st[-1] = st[-1] <= st[0]; st--; pc++; SONRAKI;
        KOMUT(BUYUK)     st[-1] = st[-1] > st[0]; st--; pc++; SONRAKI;
        KOMUT(BE)        st[-1] = st[-1] >= st[0]; st--; pc++; SONRAKI;
        KOMUT(NEG)       st[0] = (int64_t)(0 - (uint64_t)st[0]); pc++; SONRAKI;
        KOMUT(TERS)      st[0] = ~st[0]; pc++; SONRAKI;
        KOMUT(DEGIL)     st[0] = !st[0]; pc++; SONRAKI;
        KOMUT(KES1)      st[0] = (int8_t)st[0]; pc++; SONRAKI;
        KOMUT(KES4)      st[0] = (int32_t)st[0]; pc++; SONRAKI;
        KOMUT(KES4U)     st[0] = (uint32_t)st[0]; pc++; SONRAKI;
        KOMUT(ONEK) KOMUT(SONEK) {
            Tip *t = pc[1] == 1 ? tip_char : pc[1] == 4 ? tip_int : pc[1] == 5 ? tip_unsigned : tip_long;
            int64_t eski = bellek_oku(st[0], t), yeni = donustur(eski + pc[2], t);
            bellek_yaz(st[0], t, yeni);
            st[0] = pc[0] == OP_ONEK ? yeni : eski;
            pc += 3; SONRAKI;
        }
        KOMUT(ATLA)         pc = k + pc[1]; SONRAKI;
        KOMUT(ATLA_SIFIRSA) pc = *st-- ? pc + 2 : k + pc[1]; SONRAKI;
        KOMUT(ATLA_DEGILSE) pc = *st-- ? k + pc[1] : pc + 2; SONRAKI;
        KOMUT(SECIM) {
            int64_t v = *st--, n = pc[1], h = pc[2];
            for (int64_t i = 0; i < n; i++) if (pc[3 + 2 * i] == v) { h = pc[4 + 2 * i]; break; }
            pc = k + h; SONRAKI;
        }
        KOMUT(DUP)  st[1] = st[0]; st++; pc++; SONRAKI;
        KOMUT(POP)  st--; pc++; SONRAKI;
        KOMUT(CAGIR) {
            Sembol *f = fonksiyonlar[pc[1]];
            int n = (int)pc[2];
            int64_t yeni = (msp + 15) & ~(int64_t)15;
            if (yeni + f->govde->cerceve_boyu > YIGIN_SONU || cn == CAGRI_DERINLIGI) bellek_hata("yigin tasmasi ('%s' cagrilirken, derinlik %d)", f->ad, cn);
            int64_t *arg = st - n + 1;
            int j = 0;
            if (f->tip->taban->tur == TP_STRUCT) memcpy(bellek + yeni, &arg[j++], 8);
            for (Param *p = f->tip->paramlar; p; p = p->sonraki, j++) {
                if (p->tip->tur == TP_STRUCT) memmove(bellek + yeni + p->ofset, bellek + arg[j], p->tip->boyut);
                else bellek_yaz(yeni + p->ofset, p->tip, arg[j]);
            }
            st -= n;
            cagrilar[cn++] = (Cerceve){ pc + 3, fp, msp };
            fp = yeni; msp = yeni + f->govde->cerceve_boyu;
            pc = k + kodu->fonk_bas[pc[1]];
            SONRAKI;
        }
        KOMUT(YERLESIK) {
            int n = (int)pc[2];
            int64_t v = yerlesik_cagir((int)pc[1], st - n + 1, n);
            st -= n; *++st = v;
            pc += 3; SONRAKI;
        }
        KOMUT(DON_STRUCT) {
            int64_t hedef; memcpy(&hedef, bellek + fp, 8);
            memmove(bellek + hedef, bellek + st[0], pc[1]);
            st[0] = hedef;
        }
        /* duserek DON'a */
        KOMUT(DON) {
            Cerceve c = cagrilar[--cn];
            if (!c.pc) return (int)st[0];
            pc = c.pc; fp = c.fp; msp = c.msp;
            SONRAKI;
        }
        BILINMEYEN
        }
    }
}
```

</details>

<details>
<summary>test.sh</summary>

```bash
#!/bin/bash
# test.sh: her test programini clang ile ve MiniC'nin uc calisma bicimiyle calistirip ciktilari karsilastirir.
cd "$(dirname "$0")"
gecen=0; kalan=0
for t in testler/*.c; do
    girdi=/dev/null; [ -f "${t%.c}.girdi" ] && girdi="${t%.c}.girdi"
    clang -std=c11 -w -o gecici/yerel "$t" || { echo "$t: clang derleyemedi"; continue; }
    beklenen=$(gecici/yerel < "$girdi"; echo "cikis $?")
    hepsi=1
    for kip in -yorumla switch goto; do
        case $kip in
            -yorumla) sonuc=$(./minic -yorumla "$t" < "$girdi" 2>&1; echo "cikis $?") ;;
            switch) sonuc=$(MINIC_DAGITIM=switch ./minic "$t" < "$girdi" 2>&1; echo "cikis $?") ;;
            goto) sonuc=$(./minic "$t" < "$girdi" 2>&1; echo "cikis $?") ;;
        esac
        if [ "$sonuc" != "$beklenen" ]; then
            hepsi=0
            echo "FARK: $t ($kip)"
            diff <(echo "$beklenen") <(echo "$sonuc") | head -10
        fi
    done
    if [ $hepsi = 1 ]; then gecen=$((gecen+1)); else kalan=$((kalan+1)); fi
done
echo "$gecen test gecti, $kalan test kaldi"
```

</details>

<details>
<summary>fuzz.py</summary>

```python
# fuzz.py: rastgele tamsayi ifadeleri ureten fark testi. Her programi clang (-O0) ve MiniC calistirir.
# Tanimsiz davranistan kacinmak icin: bolende |1, kaydirmada &31. Isaretli tasma clang -O0'da da sarar.
import random, subprocess, sys
TIPLER = ["char", "int", "unsigned", "long"]
def ifade(d, degiskenler):
    if d == 0 or random.random() < 0.25:
        if random.random() < 0.5: return random.choice(degiskenler)
        return random.choice(["0", "1", "-1", "7", "255", "-128", "65535", "100000", "2147483647", "4000000000u", "3000000000L", "'a'"])
    r = random.random()
    a, b = ifade(d - 1, degiskenler), ifade(d - 1, degiskenler)
    if r < 0.55:
        op = random.choice(["+", "-", "*", "&", "|", "^", "<", ">", "<=", ">=", "==", "!="])
        return f"({a} {op} {b})"
    if r < 0.65: return f"({a} {random.choice(['/', '%'])} (({b}) | 1))"
    if r < 0.72: return f"({a} {random.choice(['<<', '>>'])} (({b}) & 15))"
    if r < 0.85: return f"(({random.choice(TIPLER)})({a}))"
    if r < 0.92: return f"({random.choice(['-', '~', '!'])} {a})"
    return f"({a} ? {b} : {ifade(d - 1, degiskenler)})"
def program(tohum):
    random.seed(tohum)
    satirlar = ["#include <stdio.h>", "int main(void) {"]
    degiskenler = []
    for i in range(6):
        t = random.choice(TIPLER); ad = f"v{i}"
        satirlar.append(f"    {t} {ad} = {random.choice(['3', '-5', '200', '-70000', '4000000000u', '123456789012L', '0'])};")
        degiskenler.append(ad)
    for i in range(12):
        hedef = random.choice(degiskenler)
        op = random.choice(["=", "+=", "-=", "^=", "*="])
        satirlar.append(f"    {hedef} {op} {ifade(3, degiskenler)};")
        satirlar.append(f'    printf("%ld\\n", (long){hedef});')
    satirlar.append("    return 0;\n}")
    return "\n".join(satirlar)
n = int(sys.argv[1]) if len(sys.argv) > 1 else 200
fark = 0
for t in range(n):
    open("gecici/fz.c", "w").write(program(t))
    subprocess.run(["clang", "-std=c11", "-O0", "-w", "-o", "gecici/fz", "gecici/fz.c"], check=True)
    yerel = subprocess.run(["gecici/fz"], capture_output=True, text=True).stdout
    for kip in (["./minic", "-yorumla"], ["./minic"]):
        m = subprocess.run(kip + ["gecici/fz.c"], capture_output=True, text=True)
        if m.stdout != yerel:
            fark += 1
            print(f"tohum {t} {' '.join(kip)}: fark"); print(m.stderr[:500])
            break
print(f"{n} rastgele program, {fark} fark")
```

</details>

<details>
<summary>testler/aritmetik.c</summary>

```c
#include <stdio.h>
/* Tamsayi donusumleri ve olagan aritmetik donusumler. Isaretli tasmadan (tanimsiz) kaciniyoruz. */
int main(void) {
    int a = -7, b = 2;
    unsigned u = 4000000000u;
    long l = 3000000000L;
    char c = 'A';
    printf("%d %d %d %d\n", a / b, a % b, -a / b, a % -b);
    printf("%u %u %u\n", u + u, u * 3u, 0u - 1u);
    printf("%d\n", -1 < 1u);                 /* -1, unsigned'a donusur: 0 */
    printf("%d\n", -1 < 1L);                 /* long'da karsilastirma: 1 */
    printf("%ld %ld\n", l * 3, l + u);
    printf("%d %d %d\n", c + 1, (char)(c + 200), (unsigned)(char)200 > 1000);
    printf("%d %d\n", 1 << 30, -16 >> 2);
    printf("%u %x\n", u >> 3, 0xdeadbeef);
    char d = 300;                            /* 300 mod 256 = 44 */
    int e = 3000000000u;                     /* uygulama tanimli: sarar */
    printf("%d %d\n", d, e);
    printf("%d %d %d\n", 7 & 3, 7 | 8, 7 ^ 2);
    printf("%d %d %d\n", !5, ~5, -(-5));
    unsigned char_sayisi = sizeof(char) + sizeof(int) + sizeof(long) + sizeof(int *);
    printf("%u\n", char_sayisi);
    int x = 10;
    x += 5; x -= 3; x *= 4; x /= 5; x %= 7; x <<= 3; x >>= 1; x &= 0x1f; x |= 64; x ^= 3;
    printf("%d\n", x);
    c = 'z'; c += 10;                         /* char += int: int'te hesaplanir, char'a indirilir */
    printf("%d\n", c);
    u = 5; u -= 10;
    printf("%u\n", u);
    long m = 1; for (int i = 0; i < 62; i++) m *= 2;
    printf("%ld %ld\n", m, m / 3 * -1);
    return 0;
}
```

</details>

<details>
<summary>testler/isaretci.c</summary>

```c
#include <stdio.h>
int uzunluk(char *s) { int n = 0; while (*s++) n++; return n; }
void kopyala(char *h, char *k) { while ((*h++ = *k++)) ; }
int karsilastir(char *a, char *b) { while (*a && *a == *b) { a++; b++; } return *a - *b; }
void ters_cevir(int *a, int n) {
    int *b = a + n - 1;
    while (a < b) { int t = *a; *a = *b; *b = t; a++; b--; }
}
int topla(int m[][3], int n) { int s = 0; for (int i = 0; i < n; i++) for (int j = 0; j < 3; j++) s += m[i][j]; return s; }
int main(void) {
    int a[10];
    for (int i = 0; i < 10; i++) a[i] = i * i;
    ters_cevir(a, 10);
    for (int i = 0; i < 10; i++) printf("%d ", a[i]);
    printf("\n");
    int *p = &a[2], *q = a + 7;
    printf("%ld %d %d\n", q - p, *p, p[3]);
    printf("%d\n", *(a + 4) == a[4] && 4[a] == a[4]);
    char t[32];
    kopyala(t, "merhaba");
    printf("%s %d %d %d\n", t, uzunluk(t), karsilastir(t, "merhabb") < 0, karsilastir("abc", "abc"));
    int m[2][3] = {{1, 2, 3}, {4, 5, 6}};
    printf("%d %d %ld %ld\n", m[1][2], topla(m, 2), sizeof m, sizeof m[0]);
    int **pp; int *r = &a[0]; pp = &r; **pp = 99;
    printf("%d\n", a[0]);
    char *s = t + 3;
    s[0] = 'X';
    printf("%s %c\n", t, *--s);
    void *v = a; int *w = v;
    printf("%d\n", w[9]);
    printf("%d\n", p != 0 && (void *)0 == 0);
    return 0;
}
```

</details>

<details>
<summary>testler/struct.c</summary>

```c
#include <stdio.h>
struct Nokta { int x, y; };
struct Dikdortgen { struct Nokta sol_ust, sag_alt; char ad[5]; };
struct Karisik { char a; long b; char c; int d; char e; };
struct Nokta topla(struct Nokta p, struct Nokta q) { struct Nokta r; r.x = p.x + q.x; r.y = p.y + q.y; return r; }
int alan(struct Dikdortgen *d) { return (d->sag_alt.x - d->sol_ust.x) * (d->sag_alt.y - d->sol_ust.y); }
void tasi(struct Nokta *p, int dx) { p->x += dx; (*p).y -= dx; }
struct Nokta sifir(void) { struct Nokta s = {0, 0}; return s; }
int main(void) {
    struct Nokta a = {1, 2}, b = {10, 20};
    struct Nokta c = topla(a, b);
    printf("%d %d\n", c.x, c.y);
    c = topla(c, topla(a, a));
    printf("%d %d\n", c.x, c.y);
    struct Dikdortgen d = {{0, 0}, {4, 3}, "kutu"};
    printf("%d %s %d\n", alan(&d), d.ad, d.sag_alt.y);
    tasi(&d.sag_alt, 2);
    printf("%d %d %d\n", d.sag_alt.x, d.sag_alt.y, alan(&d));
    struct Nokta dizi[3] = {{1, 1}, {2, 4}, {3, 9}};
    int s = 0;
    for (int i = 0; i < 3; i++) s += dizi[i].x * dizi[i].y;
    printf("%d\n", s);
    struct Nokta *p = dizi;
    p++;
    printf("%d %d\n", p->y, (p + 1)->y);
    printf("%ld %ld %ld\n", sizeof(struct Nokta), sizeof(struct Dikdortgen), sizeof(struct Karisik));
    struct Karisik k;
    printf("%ld %ld %ld %ld\n", (long)((char *)&k.b - (char *)&k), (long)((char *)&k.c - (char *)&k),
           (long)((char *)&k.d - (char *)&k), (long)((char *)&k.e - (char *)&k));
    struct Nokta e = b;
    e.x = 99;
    printf("%d %d\n", b.x, e.x);
    printf("%d\n", sifir().y + topla(a, b).x);
    return 0;
}
```

</details>

<details>
<summary>testler/kontrol.c</summary>

```c
#include <stdio.h>
int sayac;
int yan_etki(int v) { sayac++; return v; }
int gun_sayisi(int ay) {
    switch (ay) {
    case 2: return 28;
    case 4: case 6: case 9: case 11: return 30;
    default: return 31;
    }
}
int main(void) {
    int t = 0;
    for (int i = 0; i < 20; i++) {
        if (i % 3 == 0) continue;
        if (i > 15) break;
        t += i;
    }
    printf("%d\n", t);
    int n = 0, i = 10;
    do { n += i; i -= 3; } while (i > 0);
    printf("%d %d\n", n, i);
    while (1) { if (++n > 30) break; }
    printf("%d\n", n);
    for (int ay = 1; ay <= 12; ay++) printf("%d ", gun_sayisi(ay));
    printf("\n");
    int k = 0;
    for (int j = 0; j < 5; j++) {
        switch (j) {
        case 0: k += 1;
        case 1: k += 10; break;
        case 3: continue;
        default: k += 100;
        }
        k += 1000;
    }
    printf("%d\n", k);
    sayac = 0;
    int r = yan_etki(0) && yan_etki(1);
    int r2 = yan_etki(1) || yan_etki(0);
    int r3 = yan_etki(2) && yan_etki(3);
    printf("%d %d %d %d\n", r, r2, r3, sayac);
    int m = 5;
    printf("%d %d\n", m > 3 ? m * 2 : -m, m < 3 ? 1 : m == 5 ? 2 : 3);
    int a = 1, b = 2;
    if (a) if (b == 3) printf("ic\n"); else printf("sallanan else en yakin if'e\n");
    int carpim = 1;
    for (int p = 1, q = 10; p < q; p++, q--) carpim *= q - p;
    printf("%d\n", carpim);
    int y = 0;
    for (;;) { y++; if (y == 7) break; }
    printf("%d\n", y);
    return 3;
}
```

</details>

<details>
<summary>testler/ozyineleme.c</summary>

```c
#include <stdio.h>
int fib(int n) { return n < 2 ? n : fib(n - 1) + fib(n - 2); }
int ack(int m, int n) { if (m == 0) return n + 1; if (n == 0) return ack(m - 1, 1); return ack(m - 1, ack(m, n - 1)); }
int hamle;
void hanoi(int n, int a, int b, int c) { if (n == 0) return; hanoi(n - 1, a, c, b); hamle++; hanoi(n - 1, c, b, a); }
void hizli_sirala(int *a, int sol, int sag) {
    if (sol >= sag) return;
    int pivot = a[(sol + sag) / 2], i = sol, j = sag;
    while (i <= j) {
        while (a[i] < pivot) i++;
        while (a[j] > pivot) j--;
        if (i <= j) { int t = a[i]; a[i] = a[j]; a[j] = t; i++; j--; }
    }
    hizli_sirala(a, sol, j); hizli_sirala(a, i, sag);
}
int sutun[16], kosegen1[32], kosegen2[32];
int vezir(int r, int n) {
    if (r == n) return 1;
    int say = 0;
    for (int c = 0; c < n; c++) {
        if (sutun[c] || kosegen1[r + c] || kosegen2[r - c + n]) continue;
        sutun[c] = kosegen1[r + c] = kosegen2[r - c + n] = 1;
        say += vezir(r + 1, n);
        sutun[c] = kosegen1[r + c] = kosegen2[r - c + n] = 0;
    }
    return say;
}
int main(void) {
    printf("%d %d\n", fib(20), ack(2, 3));
    hanoi(10, 1, 2, 3);
    printf("%d\n", hamle);
    int a[200];
    unsigned x = 12345;
    for (int i = 0; i < 200; i++) { x = x * 1103515245u + 12345u; a[i] = (int)(x >> 16) % 1000; }
    hizli_sirala(a, 0, 199);
    int sirali = 1;
    for (int i = 1; i < 200; i++) if (a[i - 1] > a[i]) sirali = 0;
    printf("%d %d %d %d\n", sirali, a[0], a[100], a[199]);
    for (int n = 1; n <= 8; n++) printf("%d ", vezir(0, n));
    printf("\n");
    return 0;
}
```

</details>

<details>
<summary>testler/bagli_liste.c</summary>

```c
#include <stdio.h>
#include <stdlib.h>
struct Dugum { int deger; struct Dugum *sonraki; };
struct Dugum *ekle(struct Dugum *bas, int v) {
    struct Dugum *d = malloc(sizeof(struct Dugum));
    d->deger = v; d->sonraki = bas;
    return d;
}
struct Dugum *ters(struct Dugum *bas) {
    struct Dugum *onceki = 0;
    while (bas) { struct Dugum *s = bas->sonraki; bas->sonraki = onceki; onceki = bas; bas = s; }
    return onceki;
}
struct Dugum *sirali_ekle(struct Dugum *bas, struct Dugum *d) {
    if (!bas || d->deger < bas->deger) { d->sonraki = bas; return d; }
    struct Dugum *p = bas;
    while (p->sonraki && p->sonraki->deger <= d->deger) p = p->sonraki;
    d->sonraki = p->sonraki; p->sonraki = d;
    return bas;
}
void yaz(struct Dugum *p) { for (; p; p = p->sonraki) printf("%d ", p->deger); printf("\n"); }
int main(void) {
    struct Dugum *l = 0;
    for (int i = 1; i <= 8; i++) l = ekle(l, (i * 37) % 11);
    yaz(l);
    l = ters(l);
    yaz(l);
    struct Dugum *s = 0;
    while (l) { struct Dugum *n = l->sonraki; s = sirali_ekle(s, l); l = n; }
    yaz(s);
    int *dizi = malloc(100 * sizeof(int));
    for (int i = 0; i < 100; i++) dizi[i] = i;
    long t = 0;
    for (int i = 0; i < 100; i++) t += dizi[i];
    printf("%ld\n", t);
    free(dizi);
    return 0;
}
```

</details>

<details>
<summary>testler/dizgi.c</summary>

```c
#include <stdio.h>
char selam[] = "merhaba\tdunya\n";
char *isaret = "isaretci";
int sayilar[5] = {1, 2, 3};
struct Kayit { char ad[8]; int yas; } kisi = {"ali", 30};
int main(void) {
    printf("%s", selam);
    printf("[%5d] [%-5d] [%05d] [%x] [%X] [%c%c] [%ld]\n", 42, 42, 42, 255, 255, 'o', 'k', 1234567890123L);
    printf("%s %d %c\n", isaret, (int)sizeof selam, isaret[3]);
    printf("%d %d %d\n", sayilar[2], sayilar[3], sayilar[4]);
    printf("%s %d\n", kisi.ad, kisi.yas);
    printf("\x41\102\\\"%%\n");
    char buyuk[16];
    char *k = "Kucuk Harfler";
    int i = 0;
    for (; k[i]; i++) buyuk[i] = k[i] >= 'a' && k[i] <= 'z' ? k[i] - 'a' + 'A' : k[i];
    buyuk[i] = 0;
    printf("%s\n", buyuk);
    for (char c = 'a'; c <= 'e'; c++) putchar(c);
    putchar('\n');
    printf("%d %d\n", 'a', '\n');
    printf("%s\n", "bitisik" " dizgiler" " birlesir");
    return 0;
}
```

</details>

<details>
<summary>testler/vki.girdi</summary>

```text
1
175
70
2
abc
175
1
3
70
175
30
1
3
1
300
250
150
0
```

</details>

---

## Alıştırmalar

**1** – Ders 2.13'ün alıştırmalarından birini (örneğin "hedef kilo") önce `vki.c`'ye ekle, sonra MiniC'de derleyip `test.sh`'ye yeni bir girdi dosyasıyla ekle. Değişikliğin MiniC'nin desteklemediği bir özelliğe ihtiyaç duyup duymadığına bak.

**2** – MiniC'ye `enum` ekle: `enum Renk { KIRMIZI, YESIL = 5, MAVI };`. Lexer, parser, sembol tablosu, tip denetimi, yorumlayıcı ve kod üreticiden hangilerinin değişmesi gerekiyor? Ders 2.13'ün `#define READ_OK 1` sabitlerini `enum` ile yeniden yaz.

**3** – Ders 4 ya da Ders 8'den bir programı (örneğin kendi `strlen`, `strcpy` ve bir bağlı liste ya da ikili ağaç) MiniC'de derlemeyi dene. Hangi özellikler eksik çıkıyor? En sık hangisi?

**4** – `test.sh`'ye, her testi bir de MiniC'nin **kendi** `-bc` çıktısının boyutunu ve çalışan komut sayısını kaydeden bir "performans testi" ekle. Faz 16'da yapacağın her optimizasyonun bu sayıları nasıl değiştirdiğini görmek için neden yararlı?

<details>
<summary>Cevaplar</summary>

**1** – Hedef kilo, `bmi_x100`'ü kilo için tersine çeviren bir hesap: `kilo = 2499 * boy * boy / 1000000`. Yalnızca `int` aritmetiği ve bir `printf`; MiniC'nin hiçbir eksik özelliğine ihtiyaç duymuyor. Yeni girdi dosyası `testler/vki.girdi`'nin yanına ikinci bir test programı ya da girdi olarak eklenebilir; `test.sh` her `.c` dosyası için aynı adlı `.girdi` dosyasını kullanıyor.

**2** – Lexer: `enum` anahtar sözcüğü (`TOKEN_ADLARI`'na bir satır). Parser: `tip_belirteci`'nde `enum Ad { ... }` (adlar ve isteğe bağlı sabit değerler). Sembol tablosu: her sabit, `SM_SABIT` gibi yeni bir sembol türü ve bir değer. Tip denetimi: `enum` tipi `int` sayılıyor; bir sabit kullanımı `D_AD` yerine doğrudan `D_SAYI`'ya çevriliyor (sabit katlama). Yorumlayıcı ve kod üretici **değişmiyor**, çünkü semantik analizden sonra ortada hiç `enum` kalmıyor. Bu, iyi bir ön yüz tasarımının işareti: yeni bir dil özelliği, olabildiğince erken bir aşamada var olan kavramlara indirgeniyor.

**3** – En sık eksikler büyük olasılıkla `const` (Ders 4'ün `strlen(const char *s)` gibi imzaları), `typedef` (Ders 8'deki `typedef struct Dugum Dugum;`), `size_t` ve standart kütüphane fonksiyonları (`strlen`, `memcpy`), ve işlev göstericileri (Ders 8'deki karşılaştırma fonksiyonu alan sıralamalar). Her biri, Ders 15.1'in 4. alıştırmasındaki "hangi aşamayı değiştirir" sorusunun bir örneği.

**4** – Bir optimizasyonun **doğru** olduğunu test düzeni (çıktıların değişmemesi) söylüyor; **işe yaradığını** ise ancak sayılar. Komut sayısı, süreden daha kararlı bir ölçü (makinenin yükünden, ısınmadan, önbellekten etkilenmiyor), ve bir optimizasyonun beklenmedik bir yerde kodu **büyüttüğünü** de gösteriyor. LLVM'in test düzeninde (`llvm-test-suite`) ve birçok derleyici projesinde, her değişiklikte derleme süresi, kod boyutu ve çalışma süresinin bu şekilde izlenmesi standart.

</details>

---

## Kaynaklar

- Robert Nystrom, *Crafting Interpreters*, Genever Benning, 2021.
- Aho, Lam, Sethi ve Ullman, *Compilers: Principles, Techniques, and Tools* (2. baskı), Bölüm 2–6.
- Benjamin C. Pierce, *Types and Programming Languages*, Bölüm 1–11.
- Rui Ueyama, *chibicc: A Small C Compiler* (github.com/rui314/chibicc): küçük, adım adım büyüyen ve kendi kendini derleyen bir C derleyicisi.
- Fabrice Bellard, *TCC: Tiny C Compiler* (bellard.org/tcc).

**Sıradaki faz:** Orta katman: IR, SSA ve optimizasyon. Ara temsil tasarımı, üç adresli kod, temel bloklar ve kontrol akış grafı, veri akışı analizi, SSA, ve MiniC derleyicisine bir optimizasyon katmanı.
