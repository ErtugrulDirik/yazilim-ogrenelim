---
title: "15.9 Deyimlerin ve bildirimlerin ayrıştırılması"
description: "Ayrıştırıcının ifadeler dışındaki yarısı: her deyim türünün bir anahtar sözcükle başladığı bir switch; if/else ve sallanan else'in kendiliğinden en yakın if'e bağlanması; while, do-while, for ve for'un bildirim kısmının kendi bloğu; switch, case ve break; yerel bildirimler ve ilklendirici listeleri; tip belirteçleri ve struct tanımları; C'nin içten dışa okunan bildirici sözdizimi: int *a[3], int (*b)[3], int (*f)(int) ve char *(*g[2])(void) Clang'ın gözünden, MiniC'nin bildirici fonksiyonu, dizi boyutlarının tersten bağlanması ve parantezli bildiricilerin neden dışarıda bırakıldığı."
---

Ders 15.7'de ifadeleri ayrıştırdık. Bir programın geri kalanı **deyimler** (bir şey yapan yapılar: `if`, `while`, `return`) ve **bildirimler** (bir adı bir tiple tanıtan yapılar: `int x;`, `struct P { ... };`, fonksiyonlar). Deyimler, Ders 15.6'nın yöntemine en iyi uyan kısım: her biri farklı bir anahtar sözcükle başlıyor, ve ayrıştırıcı ileri bakışa göre bir `switch` ile doğru kurala gidiyor. Bildirimler ise C'nin en tuhaf sözdizimine sahip kısmı, ve ayrıştırıcının en ince fonksiyonu onlar için.

---

## 1. Deyimler

```c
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
```

Her `case`, Ders 15.2'deki gramerin bir alternatifi. Ders 15.6'daki çeviri kuralları burada birebir görülüyor:

- `while ( E ) S` → `ilerle()`, `kosul("while")` (`(`, ifade, `)`), `deyim()`.
- `if ( E ) S [ else S ]` → isteğe bağlı kısım bir `if (kabul(K_ELSE))`.
- `{ { yerel_bildirim | deyim } }` → `blok`'taki `while` döngüsü; her öğenin bir bildirim mi deyim mi olduğuna ilk token karar veriyor (bir tip anahtar sözcüğü mü?).
- Hiçbir anahtar sözcükle başlamayan her şey bir **ifade deyimi**: `x = 1;`, `f();`, hatta `3;`.

### Sallanan else

`if (a) if (b) x; else y;`'deki `else` hangi `if`'e ait? Ders 14.8'de gördüğümüz gibi gramer belirsiz, Ders 15.6'da LL(1) tablosunda bunun bir çakışma olarak ortaya çıktığını gördük. Özyinelemeli inişte çakışma kendiliğinden çözülüyor: içteki `if`'i ayrıştıran `deyim` çağrısı, kendi `then` kısmını bitirdikten sonra `if (kabul(K_ELSE))`'e geliyor ve `else`'i **hemen alıyor**. Dıştaki `if`'e hiç fırsat kalmıyor. Sonuç C'nin kuralı: `else` en yakın `if`'e bağlanır.

```c
int main(void) {
    int n = 10, t = 0;
    for (int i = 0; i < n; i++)
        if (i % 2) if (i % 3) t += i; else t -= i;
    do n--; while (n > 5);
    switch (t) { case 0: t = 1; break; default: t = -t; }
    return t;
}
```

```
$ ./minic -agac ornekler/deyimler.c
FONKSIYON main 'int (void)'
`-BLOK
  |-YEREL n 'int'
  | `-SAYI 10
  |-YEREL t 'int'
  | `-SAYI 0
  |-ICIN
  | |-BLOK
  | | `-YEREL i 'int'
  | |   `-SAYI 0
  | |-IKILI <
  | | |-AD i
  | | `-AD n
  | |-SONEK ++
  | | `-AD i
  | `-EGER
  |   |-IKILI %
  |   | |-AD i
  |   | `-SAYI 2
  |   `-EGER
  |     |-IKILI %
  |     | |-AD i
  |     | `-SAYI 3
  |     |-IFADE
  |     | `-BILESIK +
  |     |   |-AD t
  |     |   `-AD i
  |     `-IFADE
  |       `-BILESIK -
  |         |-AD t
  |         `-AD i
  |-YAP
  | |-IKILI >
  | | |-AD n
  | | `-SAYI 5
  | `-IFADE
  |   `-SONEK --
  |     `-AD n
  |-SECIM
  | |-AD t
  | `-BLOK
  |   |-DURUM
  |   | `-SAYI 0
  |   |-IFADE
  |   | `-ATAMA
  |   |   |-AD t
  |   |   `-SAYI 1
  |   |-KIR
  |   |-VARSAYILAN
  |   `-IFADE
  |     `-ATAMA
  |       |-AD t
  |       `-TEKLI -
  |         `-AD t
  `-DON
    `-AD t
```

4\. satırdaki `else`, ağaçta içteki `EGER`'in üçüncü çocuğu. (Girintiye bakılırsa yazar başka bir şey mi kastetmişti? Ders 14.8'deki Clang uyarısı `-Wdangling-else` tam bu durum için.) Program, MiniC'de ve Clang'da aynı çıkış kodunu veriyor:

```
$ ./minic ornekler/deyimler.c; echo $?
255
$ clang -o deyimler ornekler/deyimler.c && ./deyimler; echo $?
255
```

### for

`for (int i = 0; ...)`, C99'un getirdiği bir biçim: başlangıç kısmı bir bildirim olabilir, ve `i` yalnızca döngünün içinde görünür. Ayrıştırıcı bu bildirimi ayrı bir `BLOK` düğümüne koyuyor (ağaçtaki `ICIN`'in ilk çocuğu). Kapsamı açıp kapatmak semantik analizin işi (Ders 15.13). Üç kısmın her biri boş olabilir; `for (;;)` sonsuz bir döngü.

### switch

`case` ve `default`, ayrıştırıcı için **bağımsız deyimler**: `case 0:` bir etiket, ardından gelen deyimler ona bağlı değil. Ağaçta `SECIM`'in bloğu düz bir liste: `DURUM`, `IFADE`, `KIR`, `VARSAYILAN`, `IFADE`. Bu, C'nin "düşerek devam etme" (fallthrough) kuralını doğrudan yansıtıyor: bir `case`'e atlandıktan sonra, `break` gelene kadar sonraki `case`'lerin deyimleri de çalışıyor. `case`'in bir `switch`'in içinde olup olmadığını, değerinin sabit olup olmadığını ve iki kez yazılmadığını denetlemek semantik analizin işi.

---

## 2. Tip belirteçleri

Bir bildirim iki parçadan oluşuyor: bir **tip belirteci** (`int`, `unsigned`, `struct P`) ve virgülle ayrılmış **bildiriciler** (`x`, `*p`, `a[10]`). `int x, *p, a[10];` üç farklı tipte üç değişken bildiriyor: `int`, `int *` ve `int[10]`.

```c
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
```

Tip belirteci aynı zamanda bir **struct tanımı** da olabiliyor: `struct P { int x, y; } p;` hem `struct P`'yi tanımlıyor hem de `p`'yi bildiriyor. Ayrıştırıcı struct etiketlerini kendi küçük tablosunda tutuyor (`etiketler`), çünkü `struct P *sonraki;` gibi bir üye, `P`'nin tanımı henüz bitmeden ona işaret edebilmeli: `struct_bul` bir etiketi ilk gördüğünde **tamamlanmamış** bir tip yaratıyor, tanım gelince aynı tipi dolduruyor. Bu, bağlı listelerin ve ağaçların kendilerine işaret edebilmesinin yolu (Ders 8). Struct'ın bellekteki yerleşimi ise semantik analizde hesaplanıyor (Ders 15.17).

Dizi boyutları **sabit ifadeler**: `int a[N * 2]`. Ayrıştırıcı bu ifadeyi ayrıştırıp hemen değerlendiriyor:

```c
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
```

Bu, semantik analizden önce yapılan küçük bir semantik iş: tipin boyutunu ayrıştırırken bilmemiz gerekiyor. C'de `sizeof` ve `enum` sabitleri de sabit ifadelere girebildiği için Clang bunu semantik analizle iç içe yapıyor.

---

## 3. Bildiriciler: C'nin içten dışa sözdizimi

C'nin bildirim sözdiziminin arkasındaki fikir, Dennis Ritchie'nin deyişiyle "bildirim kullanımı taklit eder" (declaration mirrors use): `int *p` "`*p` bir `int`'tir" demek, `int a[3]` "`a[i]` bir `int`'tir", `int f(void)` "`f()` bir `int`'tir". Bildirici, bir **ifadeye** benziyor, ve ifadedeki öncelikler geçerli: sonek `[]` ve `()`, önek `*`'dan güçlü.

Bu yüzden `int *a[3]`, "`*a[i]` bir `int`'tir", yani `a`, işaretçilerden oluşan bir dizi. "Bir diziye işaretçi" isteniyorsa önceliği parantezle değiştirmek gerekiyor: `int (*b)[3]`, "`(*b)[i]` bir `int`'tir". Fonksiyon işaretçileri de aynı yoldan: `int (*f)(int)`, "`(*f)(x)` bir `int`'tir". Clang'ın bu bildirimlerden çıkardığı tipler:

```c
int *a[3];
int (*b)[3];
int (*f)(int);
char *(*g[2])(void);
```

```
$ clang -fsyntax-only -Xclang -ast-dump ornekler/bildiriciler.c | grep VarDecl
a 'int *[3]' external-linkage
b 'int (*)[3]' external-linkage
f 'int (*)(int)' external-linkage
g 'char *(*[2])(void)' external-linkage
```

Son satır, C'nin sözdiziminin ne kadar ileri gidebileceğinin bir örneği: `g`, "`void` alıp `char *` döndüren fonksiyonları gösteren 2 işaretçiden oluşan bir dizi". Bunu okumanın yolu **içten dışa**: addan başla, sağdakileri (`[2]`) oku, sonra soldakileri (`*`), sonra bir dış parantez düzeyine çık ve tekrarla. `cdecl` adlı bir araç, C bildirimlerini İngilizceye çeviriyor; bu tuhaflığın bir aracı gerektirecek kadar yaygın olduğunun kanıtı. Go ve Rust bu sözdizimini terk edip tipleri soldan sağa yazıyor: Go'da `g [2]*func() *byte`.

MiniC'nin bildirici fonksiyonu parantezli biçimi desteklemiyor:

```c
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
```

İki nokta önemli. Birincisi, dizi boyutlarının sırası: `int m[2][3]`, "2 elemanlı, her elemanı 3 elemanlı bir dizi". Boyutlar soldan sağa okunuyor, ama tip **sağdan sola** kuruluyor: önce `int[3]`, sonra onun 2 elemanlı dizisi. `boyutlar` dizisinin tersten dolaşılmasının nedeni bu. İkincisi, dizi tipindeki bir parametre bir işaretçiye dönüştürülüyor: `int a[]` parametresi aslında `int *a`. C'de dizi değerle geçirilemiyor; bu kural ayrıştırıcıda uygulanıyor, çünkü parametrenin tipi bildiriminden itibaren işaretçi.

```
$ ./minic ornekler/bildiriciler.c
ornekler/bildiriciler.c:2:5: hata: MiniC'de parantezli bildirici (orn. 'int (*p)[3]') yok
    2 | int (*b)[3];
      |     ^
ornekler/bildiriciler.c:3:5: hata: MiniC'de parantezli bildirici (orn. 'int (*p)[3]') yok
    3 | int (*f)(int);
      |     ^
ornekler/bildiriciler.c:4:7: hata: MiniC'de parantezli bildirici (orn. 'int (*p)[3]') yok
    4 | char *(*g[2])(void);
      |       ^
```

Parantezli bildiriciler neden yok? Ayrıştırmaları zor değil: bildirici bir `(` ile başlıyorsa içini özyinelemeli olarak ayrıştır, sonra dışarıdaki sonekleri uygula. Zor olan **tipi doğru sırayla kurmak**: `int (*b)[3]`'te dıştaki `[3]` içteki `*`'dan **önce** uygulanmalı (tip, `int[3]`'e işaretçi). Bu, bir tipin içine "deliği olan" bir tip yerleştirmeyi gerektiriyor (Alıştırma 3). MiniC'de işlev göstericileri olmadığı için parantezli bildiricilerin tek kullanımı dizilere işaretçiler olurdu; bunların yerine `int m[][3]` parametresi kullanılabiliyor. Sözdiziminin bu kısmını dışarıda bırakmak, MiniC'yi büyük bir karmaşıklıktan kurtarıyor.

---

## 4. Üst düzey

```c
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

Bir üst düzey bildirim bir tip belirteciyle başlıyor; ilk bildiricinin bir fonksiyon olduğu ve ardından `{` geldiği anlaşılırsa bir **fonksiyon tanımı**, `;` gelirse bir **prototip**, değilse bir ya da birkaç **global değişken**. C bunlara aynı başlangıcı veriyor (`int f(void)` ile `int f;` ilk iki token'da aynı), ve ayrımı bildiriciden sonra yapmak gerekiyor: yine bir LL(1) uyumsuzluğu, ama ayrıştırıcının elinde zaten bir bildirici olduğu için zararsız.

---

## Alıştırmalar

**1** – `else if` C'de ayrı bir yapı değil. `if (a) x; else if (b) y; else z;`'nin ağacı nasıl görünüyor? `-agac` ile kontrol et. Bazı diller (Python'un `elif`'i, Ada'nın `elsif`'i) neden ayrı bir anahtar sözcük kullanıyor?

**2** – MiniC'ye `goto` ve etiketleri ekle: `etiket: deyim` ve `goto etiket;`. Ayrıştırıcıda bir etiketi bir ifade deyiminden nasıl ayırt edersin? (İpucu: `x:` ile `x = 1;` ilk token'da aynı; iki token'a bak.) Semantik analizde neyi denetlemen gerekir?

**3** – Parantezli bildiricileri MiniC'ye eklemek için bir algoritma tasarla. İpucu: `bildirici`'nin, taban tipi doğrudan almak yerine, "taban tipten son tipi kuran bir fonksiyon" döndürdüğünü düşün. `int (*b)[3]` için içteki bildirici `*b`, "T'ye işaretçi"; dıştaki `[3]` taban tipi `int[3]` yapıyor; sonuç `int[3]`'e işaretçi.

**4** – Ders 15.6'da `for`'un başlangıç kısmında bir bildirim mi ifade mi olduğunu ilk token'a bakarak ayırdık. C++'ta bu neden yetmiyor? `for (T * x; ...)` ve `for (a * b; ...)` örneklerini düşün.

<details>
<summary>Cevaplar</summary>

**1** – Ağaç, ikinci `if`'i birincinin `else` çocuğu olarak gösteriyor: `EGER(a, x, EGER(b, y, z))`. Uzun bir `else if` zinciri bu yüzden ağaçta sağa doğru giderek derinleşen bir yapı, ve özyinelemeli ayrıştırıcı her `else if` için bir düzey daha iniyor. Python'da girinti yapıyı belirlediği için `else:` altına iç içe bir `if` yazmak bir girinti düzeyi daha gerektirirdi; `elif` bunu önlüyor. Ada ve Modula-2 gibi `end if` ile kapanan dillerde de her `else if` ayrı bir `end if` isterdi.

**2** – `T_AD` ardından `:` geliyorsa (`sonraki()->tur == P_IKINOKTA`) bir etiket: LL(2). (`?:` bir ifadenin ortasında olduğu için bir deyimin başında karışmıyor.) Semantik analizde: her `goto`'nun hedefi aynı fonksiyonda tanımlı olmalı, bir etiket iki kez tanımlanmamalı. Etiketler değişkenlerden ayrı bir ad alanında ve fonksiyon kapsamında (blok kapsamında değil): `goto` bir bloğun içine de atlayabilir. Kod üretimde ileriye atlayan `goto`'lar için Ders 15.20'deki yama listeleri gerekiyor.

**3** – `bildirici`, taban tipi almak yerine bir "yer tutucu" tip (delik) ile çalışsın: önce `*`'ları say, sonra `(` görürsen içteki bildiriciyi özyinelemeli ayrıştır (o, deliğin yerine konacak tipi kuran bir zincir döndürür), sonra dıştaki sonekleri (`[3]`, `(int)`) taban tipe uygula, en son içteki zinciri bu tipin **üzerine** kur. `int (*b)[3]`: taban `int`, dış sonek `[3]` → `int[3]`; içteki `*b` → `int[3]`'e işaretçi. Bu, C standardının "bildiriciler içten dışa" kuralının (6.7.6) bir uygulaması; Clang'ın `DeclaratorChunk` listesi tam olarak bu zinciri tutuyor.

**4** – C++'ta (ve `typedef`'li C'de) bir tip, bir anahtar sözcükle değil bir **adla** başlayabiliyor. `T * x;` `T` bir tip adıysa `x`'i `T *` olarak bildiriyor, bir değişkense bir çarpma. İlk token bir ad, ve ayrıştırıcı onun bir tip olup olmadığını ancak sembol tablosuna bakarak bilebiliyor (Ders 14.12'deki "lexer hilesi"). C++ bunu daha da zorlaştırıyor: bir şablon parametresine bağlı bir adın tip olup olmadığı şablon örneklenene kadar bilinmiyor, bu yüzden C++ programcıları `typename T::deger_tipi` yazmak zorunda kalıyor.

</details>

---

## Kaynaklar

- Aho, Lam, Sethi ve Ullman, *Compilers* (2. baskı), Bölüm 2.4 ve 4.4.
- Dennis M. Ritchie, "The Development of the C Language", *HOPL-II*, 1993 (bildirim sözdiziminin kökeni).
- Peter van der Linden, *Expert C Programming: Deep C Secrets*, Prentice Hall, 1994, Bölüm 3 ("Unscrambling Declarations in C").
- ISO/IEC 9899:2024, 6.7.6 ("Declarators") ve 6.8 ("Statements and blocks").
- Rob Pike, "Go's Declaration Syntax", The Go Blog, 2010.

**Sıradaki ders:** Hata kurtarma. Panik modu, senkronizasyon token'ları, ve birden fazla hatayı tek seferde raporlamak.
