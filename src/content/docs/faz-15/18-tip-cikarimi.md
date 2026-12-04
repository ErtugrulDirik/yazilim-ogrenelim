---
title: "15.18 Tip çıkarımı"
description: "Tipleri yazılmamış bir programın tiplerini bulmak: tip değişkenleri, kısıtlar ve birleştirme (unification), oluşma denetimi ve sonsuz tipler; Hindley–Milner algoritması ve let-çokbiçimliliği; küçük bir ML için C'de bir tip çıkarıcı (birleşim-bul ile bağlanan tip değişkenleri, seviyelerle genelleştirme): fun x -> x'in 'a -> 'a, bileşkenin ('a -> 'b) -> ('c -> 'a) -> 'c -> 'b, S birleştiricisinin tipleri; let ile bağlanan id'nin iki farklı tipte kullanılabilmesi ama bir parametrenin kullanılamaması; x x'in sonsuz tipi; fix ile özyinelemeli uzunluk ve map fonksiyonlarının en genel tipleri; ve C'nin auto'su ile HM'nin farkı."
---

MiniC'de her değişkenin tipi yazılıyor: `int x`, `char *s`. Tip denetleyicisi (Ders 15.15) bu bildirimlerden yola çıkıp her ifadenin tipini **aşağıdan yukarı** hesaplıyor. Ama birçok dilde tipler yazılmıyor: OCaml, Haskell, F#, Elm ve Rust'ın büyük kısmı, programcının hiç tip yazmadığı yerlerde tipleri **çıkarıyor**. `fun x -> x + 1` yazınca derleyici bunun `int -> int` olduğunu, `fun f -> fun g -> fun x -> f (g x)` yazınca bunun mümkün olan en genel tipini kendisi buluyor.

Bu dersin algoritması, Hindley (1969) ve Milner (1978) tarafından birbirinden bağımsız bulunan ve Damas ile Milner (1982) tarafından en genel tipi bulduğu kanıtlanan **Hindley–Milner** (HM). Bu fazın en kuramsal dersi, ve Faz 17'deki tip kuramının bir ön tadımı.

---

## 1. Kısıtlar ve birleştirme

Fikir, bilinmeyen tiplere **değişkenler** vermek ve programın yapısından bu değişkenler arasında **denklemler** çıkarmak:

`fun f -> fun x -> f (f x)`:

1. `f`'nin tipi bilinmiyor: `'a`. `x`'in tipi bilinmiyor: `'b`.
2. `f x` bir uygulama: `f` bir fonksiyon olmalı, argümanının tipi `x`'inki. Yani `'a = 'b -> 'c`, ve `f x`'in tipi `'c`.
3. `f (f x)`: `f`'nin argümanı `'c`, sonucu `'d`. Yani `'a = 'c -> 'd`.
4. İki denklemden: `'b -> 'c = 'c -> 'd`, dolayısıyla `'b = 'c` ve `'c = 'd`.
5. Sonuç: `f : 'b -> 'b`, `x : 'b`, bütün ifade `('b -> 'b) -> 'b -> 'b`.

Denklemleri çözen işlem **birleştirme** (unification), ve iki tipi "aynı yapmak" anlamına geliyor:

- İki taraftan biri bir **tip değişkeni** ise, değişkeni öteki tipe **bağla**.
- İki taraf da bir **kurucu** ise (`->`, `int`, `list`), kurucuları aynı olmalı. Öyleyse argümanlarını tek tek birleştir, değilse bir **tip hatası** var (`int` ile `bool` birleştirilemez).

Bir incelik: bir değişkeni, içinde **kendisi** geçen bir tipe bağlamak sonsuz bir tip yaratırdı. `'a = 'a -> 'b`'nin çözümü `(((... -> 'b) -> 'b) -> 'b)`. **Oluşma denetimi** (occurs check) bunu yakalıyor. `fun x -> x x` bu yüzden hiçbir tip almıyor: `x`'in tipi hem `'a` hem de `'a -> 'b`.

---

## 2. Let-çokbiçimliliği

`let id = fun x -> x in pair (id 1) (id true)`: `id` bir kez `int`'e, bir kez `bool`'a uygulanıyor. Her kullanımda `id`'nin tipi `'a -> 'a` ise, ilk kullanım `'a`'yı `int`'e bağlar ve ikincisi başarısız olur.

HM'nin anahtar fikri: `let` ile bağlanan bir adın tipi **genelleştiriliyor**. `id`'nin tipi `'a -> 'a` değil, $\forall a.\ a \to a$: "her `a` için". Bir **tip şeması**. Her kullanımda şema **örnekleniyor**: `'a` yerine taze bir değişken konuyor. İlk kullanımda `'x -> 'x` ve `'x = int`, ikincisinde `'y -> 'y` ve `'y = bool`. İki kullanım birbirini etkilemiyor.

Neden yalnızca `let`? Çünkü genelleştirme ancak tip **tamamen bilindiğinde** güvenli. `fun id -> pair (id 1) (id true)`'da `id` bir **parametre**: fonksiyon ona hangi argümanla çağrılacaksa o olacak, ve bunun çokbiçimli olacağının bir garantisi yok. HM parametreleri genelleştirmiyor, ve bu programı reddediyor. (Bunu kabul eden tip sistemleri, "rank-2" ve daha yüksek çokbiçimlilik, var, ama onlarda tip çıkarımı karar verilemez hale geliyor: Wells, 1999.)

Hangi değişkenler genelleştirilebilir? Ortamda (Ders 15.14'teki $\Gamma$) **serbest olmayanlar**. Değişkenin "dışarıdan" bir kısıtı olabilirse genelleştirilemez. Bunu verimli denetlemenin yolu **seviyeler** (Rémy, 1992): her tip değişkeni yaratıldığı `let`'in derinliğini taşıyor, ve bir `let`'in sonunda yalnızca o `let`'ten **daha derin** seviyedeki değişkenler genelleşiyor. Birleştirme, iki değişkenden daha sığ olanın seviyesini korumak için seviyeleri **düşürüyor**.

---

## 3. Bir tip çıkarıcı

Küçük bir ML: tamsayılar, `true`/`false`, değişkenler, `fun x -> e`, uygulama `f x`, `let x = e1 in e2`, `if`. Başlangıç ortamında birkaç hazır fonksiyon var: `add`, `eq`, çiftler (`pair`, `fst`, `snd`), listeler (`nil`, `cons`, `head`, `tail`, `isnil`), ve özyineleme için `fix` (Alıştırma 3).

```c
/* hm.c: kucuk bir ML icin Hindley–Milner tip cikarimi (Algoritma J): birlestirme, oluslama denetimi
   ve let-cokbicimliligi. Tip degiskenleri birlesim-bul (union-find) gibi "ornek" isaretcisiyle baglaniyor. */
#include <ctype.h>
#include <setjmp.h>
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ---- tipler ---- */
typedef struct Tip Tip;
struct Tip {
    bool degisken;
    Tip *ornek;            /* degisken baglandiysa: neye */
    int no, seviye;        /* degisken: numara ve let seviyesi (genellestirme icin) */
    const char *ad;        /* yapici: "int", "bool", "->", "*", "list" */
    Tip *arg[2]; int n;
};
static int sayac;
static Tip *yeni_degisken(int seviye) { Tip *t = calloc(1, sizeof *t); t->degisken = true; t->no = sayac++; t->seviye = seviye; return t; }
static Tip *yapici(const char *ad, Tip *a, Tip *b) { Tip *t = calloc(1, sizeof *t); t->ad = ad; t->arg[0] = a; t->arg[1] = b; t->n = (a != NULL) + (b != NULL); return t; }
static Tip *ok(Tip *a, Tip *b) { return yapici("->", a, b); }

static Tip *coz(Tip *t) {                      /* baglanmis degiskenlerin zincirini izle (yol sikistirmali) */
    if (t->degisken && t->ornek) return t->ornek = coz(t->ornek);
    return t;
}

/* ---- yazdirma: degiskenler 'a, 'b, ... ---- */
static int adlar[4096], ad_n;
static void tip_yaz_(Tip *t, char *s, bool sol) {
    t = coz(t);
    if (t->degisken) {
        int i; for (i = 0; i < ad_n && adlar[i] != t->no; i++) ;
        if (i == ad_n) adlar[ad_n++] = t->no;
        char b[8]; snprintf(b, sizeof b, "'%c", 'a' + i); strcat(s, b);
    } else if (!strcmp(t->ad, "->")) {
        if (sol) strcat(s, "(");
        tip_yaz_(t->arg[0], s, true); strcat(s, " -> "); tip_yaz_(t->arg[1], s, false);
        if (sol) strcat(s, ")");
    } else if (!strcmp(t->ad, "*")) {
        strcat(s, "("); tip_yaz_(t->arg[0], s, true); strcat(s, " * "); tip_yaz_(t->arg[1], s, true); strcat(s, ")");
    } else if (t->n == 1) { strcat(s, t->ad); strcat(s, " "); tip_yaz_(t->arg[0], s, true); }
    else strcat(s, t->ad);
}
static const char *tip_metni(Tip *t) { static char s[4][512]; static int i; i = (i + 1) % 4; s[i][0] = 0; ad_n = 0; tip_yaz_(t, s[i], false); return s[i]; }

/* ---- birlestirme ---- */
static jmp_buf hata_noktasi;
static char hata_mesaji[512];
static bool iz;

static bool olusuyor(Tip *v, Tip *t) {         /* oluslama denetimi: v, t'nin icinde mi? */
    t = coz(t);
    if (t == v) return true;
    if (t->degisken) { if (t->seviye > v->seviye) t->seviye = v->seviye; return false; }
    for (int i = 0; i < t->n; i++) if (olusuyor(v, t->arg[i])) return true;
    return false;
}

static void birlestir(Tip *a, Tip *b) {
    a = coz(a); b = coz(b);
    if (a == b) return;
    if (iz) {                                   /* iki tarafi ayni adlandirmayla yaz */
        char m[512] = ""; ad_n = 0;
        tip_yaz_(a, m, false); strcat(m, "  ~  "); tip_yaz_(b, m, false);
        printf("    birlestir %s\n", m);
    }
    if (b->degisken && !a->degisken) { Tip *x = a; a = b; b = x; }
    if (a->degisken) {
        if (olusuyor(a, b)) {
            snprintf(hata_mesaji, sizeof hata_mesaji, "sonsuz tip: %s, %s icinde geciyor", tip_metni(a), tip_metni(b));
            longjmp(hata_noktasi, 1);
        }
        a->ornek = b;
        return;
    }
    if (strcmp(a->ad, b->ad) || a->n != b->n) {
        char x[256], y[256]; strcpy(x, tip_metni(a)); strcpy(y, tip_metni(b));
        snprintf(hata_mesaji, sizeof hata_mesaji, "%s ile %s birlestirilemiyor", x, y);
        longjmp(hata_noktasi, 1);
    }
    for (int i = 0; i < a->n; i++) birlestir(a->arg[i], b->arg[i]);
}

/* ---- genellestirme ve ornekleme: let ile baglanan adlar cokbicimli ---- */
typedef struct { Tip *govde; int seviye; } Sema;       /* tip semasi: seviyesi > s olan degiskenler genel */
static Tip *ornekle_(Tip *t, int esik, int seviye, Tip **eski, Tip **yeni, int *n) {
    t = coz(t);
    if (t->degisken) {
        if (t->seviye <= esik) return t;        /* genel degil: oldugu gibi paylasilir */
        for (int i = 0; i < *n; i++) if (eski[i] == t) return yeni[i];
        eski[*n] = t; yeni[*n] = yeni_degisken(seviye); return yeni[(*n)++];
    }
    if (!t->n) return t;
    Tip *a = ornekle_(t->arg[0], esik, seviye, eski, yeni, n);
    Tip *b = t->n > 1 ? ornekle_(t->arg[1], esik, seviye, eski, yeni, n) : NULL;
    return yapici(t->ad, a, b);
}
/* semanin genel degiskenlerinin yerine, gecerli seviyede taze degiskenler koy */
static Tip *ornekle(Sema s, int seviye) { Tip *e[64], *y[64]; int n = 0; return ornekle_(s.govde, s.seviye, seviye, e, y, &n); }

/* ---- ifadeler ---- */
typedef enum { SAYI, DOGRULUK, AD, FONK, UYGULA, LET, EGER } IfTur;
typedef struct If { IfTur tur; char ad[16]; long deger; struct If *a, *b, *c; } If;

static const char *p;
static void bosluk(void) { while (isspace((unsigned char)*p)) p++; }
static bool anahtar(const char *k) {
    bosluk(); int n = strlen(k);
    if (!strncmp(p, k, n) && !isalnum((unsigned char)p[n]) && p[n] != '_') { p += n; return true; }
    return false;
}
static void bekle(const char *k) {
    bosluk(); int n = strlen(k);
    if (strncmp(p, k, n)) { snprintf(hata_mesaji, sizeof hata_mesaji, "'%s' bekleniyordu: %.10s", k, p); longjmp(hata_noktasi, 1); }
    p += n;
}
static If *dugum(IfTur t) { If *d = calloc(1, sizeof(If)); d->tur = t; return d; }
static void ad_oku(char *ad) { bosluk(); int n = 0; while (isalnum((unsigned char)*p) || *p == '_') ad[n++] = *p++; ad[n] = 0; }
static If *ifade(void);
static bool atom_baslar(void) {
    bosluk();
    if (*p == '(' || isdigit((unsigned char)*p)) return true;
    if (!isalpha((unsigned char)*p)) return false;
    const char *k[] = { "let", "in", "fun", "if", "then", "else", NULL };
    for (int i = 0; k[i]; i++) { int n = strlen(k[i]); if (!strncmp(p, k[i], n) && !isalnum((unsigned char)p[n])) return false; }
    return true;
}
static If *atom(void) {
    bosluk();
    If *d;
    if (*p == '(') { p++; d = ifade(); bekle(")"); return d; }
    if (isdigit((unsigned char)*p)) { d = dugum(SAYI); d->tur = SAYI; d->deger = strtol(p, (char **)&p, 10); return d; }
    d = dugum(AD); d->tur = AD; ad_oku(d->ad);
    if (!strcmp(d->ad, "true") || !strcmp(d->ad, "false")) d->tur = DOGRULUK;
    return d;
}
static If *ifade(void) {
    If *d;
    if (anahtar("fun")) { d = dugum(FONK); d->tur = FONK; ad_oku(d->ad); bekle("->"); d->a = ifade(); return d; }
    if (anahtar("let")) { d = dugum(LET); d->tur = LET; ad_oku(d->ad); bekle("="); d->a = ifade(); if (!anahtar("in")) bekle("in"); d->b = ifade(); return d; }
    if (anahtar("if")) { d = dugum(EGER); d->tur = EGER; d->a = ifade(); if (!anahtar("then")) bekle("then"); d->b = ifade(); if (!anahtar("else")) bekle("else"); d->c = ifade(); return d; }
    d = atom();
    while (atom_baslar()) { If *u = dugum(UYGULA); u->tur = UYGULA; u->a = d; u->b = atom(); d = u; }   /* f x y = (f x) y */
    return d;
}

/* ---- ortam: ad -> tip semasi (bagli liste; ic kapsam onde) ---- */
typedef struct Ortam { const char *ad; Sema s; struct Ortam *sonraki; } Ortam;
static Ortam *ekle(Ortam *o, const char *ad, Tip *t, int seviye) { Ortam *y = malloc(sizeof *y); y->ad = ad; y->s = (Sema){ t, seviye }; y->sonraki = o; return y; }

/* ---- Algoritma J ---- */
static Tip *cikar(Ortam *o, If *e, int seviye) {
    switch (e->tur) {
    case SAYI: return yapici("int", 0, 0);
    case DOGRULUK: return yapici("bool", 0, 0);
    case AD:
        for (; o; o = o->sonraki) if (!strcmp(o->ad, e->ad)) return ornekle(o->s, seviye);
        snprintf(hata_mesaji, sizeof hata_mesaji, "'%s' tanimsiz", e->ad);
        longjmp(hata_noktasi, 1);
    case FONK: {                                /* fun x -> e : 'a -> T, x : 'a (genellestirilmez) */
        Tip *a = yeni_degisken(seviye);
        Tip *g = cikar(ekle(o, e->ad, a, 1 << 30), e->a, seviye);
        return ok(a, g);
    }
    case UYGULA: {                              /* f x : 'r, f : Tx -> 'r */
        Tip *f = cikar(o, e->a, seviye), *x = cikar(o, e->b, seviye), *r = yeni_degisken(seviye);
        birlestir(f, ok(x, r));
        return r;
    }
    case LET: {                                 /* let x = e1 in e2: e1'in tipindeki serbest degiskenler genellesir */
        Tip *t1 = cikar(o, e->a, seviye + 1);
        return cikar(ekle(o, e->ad, t1, seviye), e->b, seviye);
    }
    case EGER: {
        birlestir(cikar(o, e->a, seviye), yapici("bool", 0, 0));
        Tip *a = cikar(o, e->b, seviye);
        birlestir(a, cikar(o, e->c, seviye));
        return a;
    }
    }
    return NULL;
}

/* ---- baslangic ortami ---- */
static Ortam *baslangic(void) {
    Ortam *o = NULL;
    Tip *I = yapici("int", 0, 0), *B = yapici("bool", 0, 0);
    o = ekle(o, "add", ok(I, ok(I, I)), 0);
    o = ekle(o, "mul", ok(I, ok(I, I)), 0);
    o = ekle(o, "eq", ok(I, ok(I, B)), 0);
    Tip *a = yeni_degisken(1), *b = yeni_degisken(1);   /* seviye 1 > 0: genel */
    o = ekle(o, "pair", ok(a, ok(b, yapici("*", a, b))), 0);
    o = ekle(o, "fst", ok(yapici("*", a, b), a), 0);
    o = ekle(o, "snd", ok(yapici("*", a, b), b), 0);
    Tip *L = yapici("list", a, 0);
    o = ekle(o, "nil", L, 0);
    o = ekle(o, "cons", ok(a, ok(L, L)), 0);
    o = ekle(o, "head", ok(L, a), 0);
    o = ekle(o, "tail", ok(L, L), 0);
    o = ekle(o, "isnil", ok(L, B), 0);
    o = ekle(o, "fix", ok(ok(a, a), a), 0);     /* ozyineleme: fix f = f (fix f) */
    return o;
}

static void dene(const char *kaynak) {
    static Ortam *o; if (!o) o = baslangic();
    p = kaynak;
    printf("%s\n", kaynak);
    if (setjmp(hata_noktasi)) { printf("  HATA: %s\n", hata_mesaji); return; }
    If *e = ifade();
    bosluk();
    if (*p) { snprintf(hata_mesaji, sizeof hata_mesaji, "fazla girdi: %s", p); longjmp(hata_noktasi, 1); }
    Tip *t = cikar(o, e, 1);
    printf("  : %s\n", tip_metni(t));
}

int main(int argc, char **argv) {
    if (argc > 1) { iz = true; dene(argv[1]); return 0; }
    dene("fun x -> x");
    dene("fun x -> fun y -> x");
    dene("fun f -> fun g -> fun x -> f (g x)");
    dene("fun f -> fun g -> fun x -> f x (g x)");
    dene("fun x -> add x 1");
    dene("let id = fun x -> x in pair (id 1) (id true)");
    dene("fun id -> pair (id 1) (id true)");
    dene("fun x -> x x");
    dene("add true 1");
    dene("fix (fun uzunluk -> fun l -> if isnil l then 0 else add 1 (uzunluk (tail l)))");
    dene("fix (fun map -> fun f -> fun l -> if isnil l then nil else cons (f (head l)) (map f (tail l)))");
    dene("let twice = fun f -> fun x -> f (f x) in pair (twice (add 1) 5) (twice (fun b -> if b then false else true))");
    dene("let k = fun x -> fun y -> x in let s = fun f -> fun g -> fun x -> f x (g x) in s k k");
}
```

Tip değişkenleri, Ders 8'deki **birleşim-bul** (union-find) yapısının bir biçimi: bir değişken bağlandığında `ornek` alanı bağlandığı tipi gösteriyor, ve `coz` zinciri sonuna kadar izliyor (yol sıkıştırmasıyla). Bu sayede bir yerine koyma (substitution) hiçbir zaman açıkça uygulanmıyor: bir değişkeni bağlamak, onun **bütün** görünüşlerini aynı anda değiştiriyor. Bu, Milner'ın "Algoritma J"si: Algoritma W'nin yerine koymaları açıkça birleştiren saf sürümünün, değişebilen işaretçilerle yazılmış verimli hali.

Seviyelerin bir tuzağı var, ve bu programın ilk sürümü ona düştü. `ornekle`, bir şemanın genel değişkenlerinin yerine taze değişkenler koyarken onları **şemanın** seviyesinde yaratıyordu, **o anki** seviyede değil. Sonuç: bir `let`'in içinde başka bir `let`'le bağlanmış bir fonksiyonu kullanınca, örneklenen değişkenler hiçbir zaman yeniden genelleşmiyordu. Aşağıdaki örneklerin hepsi doğru çıkıyordu; hatayı Alıştırma 4'teki iç içe `let`'ler ortaya çıkardı ("sonsuz tip" hatası veriyordu). Düzeltme tek satır: `ornekle_`'nin genellik eşiği şemanın seviyesi, ama taze değişkenlerin seviyesi kullanım yerinin seviyesi.

```
$ ./hm
fun x -> x
  : 'a -> 'a
fun x -> fun y -> x
  : 'a -> 'b -> 'a
fun f -> fun g -> fun x -> f (g x)
  : ('a -> 'b) -> ('c -> 'a) -> 'c -> 'b
fun f -> fun g -> fun x -> f x (g x)
  : ('a -> 'b -> 'c) -> ('a -> 'b) -> 'a -> 'c
fun x -> add x 1
  : int -> int
let id = fun x -> x in pair (id 1) (id true)
  : (int * bool)
fun id -> pair (id 1) (id true)
  HATA: int ile bool birlestirilemiyor
fun x -> x x
  HATA: sonsuz tip: 'a, 'a -> 'b icinde geciyor
add true 1
  HATA: int ile bool birlestirilemiyor
fix (fun uzunluk -> fun l -> if isnil l then 0 else add 1 (uzunluk (tail l)))
  : list 'a -> int
fix (fun map -> fun f -> fun l -> if isnil l then nil else cons (f (head l)) (map f (tail l)))
  : ('a -> 'b) -> list 'a -> list 'b
let twice = fun f -> fun x -> f (f x) in pair (twice (add 1) 5) (twice (fun b -> if b then false else true))
  : (int * (bool -> bool))
let k = fun x -> fun y -> x in let s = fun f -> fun g -> fun x -> f x (g x) in s k k
  : 'a -> 'a
```

Satır satır:

- `fun x -> x` (özdeşlik) ve `fun x -> fun y -> x` (K birleştiricisi) en genel tiplerini alıyor: hiçbir şey bilinmediği için her şey bir değişken.
- **Bileşke** `fun f -> fun g -> fun x -> f (g x)`: `('a -> 'b) -> ('c -> 'a) -> 'c -> 'b`. Tip, fonksiyonun ne yaptığını neredeyse anlatıyor. `g`'nin sonucu `f`'nin argümanı olmalı (`'a`), `x` `g`'nin argümanı (`'c`), sonuç `f`'ninki (`'b`).
- **S birleştiricisi** (`fun f -> fun g -> fun x -> f x (g x)`) ve `s k k`: S ve K'dan kurulan `s k k`'nin tipi `'a -> 'a`, özdeşliğinkiyle aynı (ve gerçekten de özdeşlik fonksiyonu).
- `let id = ... in pair (id 1) (id true)` kabul, `fun id -> pair (id 1) (id true)` red: let-çokbiçimliliği. Hata mesajı, `id 1`'den gelen `int` ile `id true`'dan gelen `bool`'un birleştirilemediğini söylüyor.
- `fun x -> x x`: oluşma denetimi.
- `fix` ile yazılan **uzunluk** fonksiyonu `list 'a -> int`: liste elemanlarının tipinden bağımsız, çünkü onlara hiç dokunmuyor. **map**: `('a -> 'b) -> list 'a -> list 'b`. Hiçbir tip yazılmadı.

Birleştirmenin adımlarını görmek için programa bir ifade vermek yetiyor:

```
$ ./hm "fun f -> fun x -> f (f x)"
fun f -> fun x -> f (f x)
    birlestir 'a  ~  'b -> 'c
    birlestir 'a -> 'b  ~  'b -> 'c
    birlestir 'a  ~  'b
    birlestir 'a  ~  'b
  : ('a -> 'a) -> 'a -> 'a
```

(Her satır kendi içinde adlandırıldığı için `'a` ve `'b` satırlar arasında farklı değişkenleri gösterebiliyor.) Bölüm 1'deki elle çözümün aynısı: `f`'nin bir fonksiyon olduğu, sonra iki uygulamanın tiplerinin eşitlenmesi.

---

## 4. C, C++ ve Rust'ta çıkarım

C23'ün `auto`'su ve C++11'in `auto`'su bir **yerel** çıkarım: `auto x = f(3);`'te `x`'in tipi, sağ tarafın tipinden (Ders 15.15'teki gibi aşağıdan yukarı) hesaplanıyor. Bilinmeyen bir şey yok, denklem çözülmüyor. HM ise **küresel**: bir değişkenin tipi, programın **ilerisindeki** kullanımlarından da etkilenebiliyor. `fun x -> add x 1`'de `x`'in `int` olduğu, tanımından değil kullanımından (`add`'e verilmesinden) öğreniliyor.

Rust ikisinin arasında: fonksiyon imzaları yazılmak zorunda, ama fonksiyon gövdelerinin içinde HM'ye benzer bir çıkarım çalışıyor. `let mut v = Vec::new(); v.push(1u8);`'de `v`'nin `Vec<u8>` olduğu ikinci satırdan öğreniliyor. Bu seçim, hata mesajlarını yerel tutuyor: HM'nin bilinen zayıflığı, bir tip hatasının, birleştirmenin başarısız olduğu yerde, yani hatanın **gerçek** nedeninden uzakta raporlanabilmesi.

HM, Faz 17'nin ve Faz 19'un da temellerinden biri: birleştirme, Ders 12'deki yeniden yazma sistemlerinde, Prolog'da ve SMT çözücülerinde aynı algoritma.

---

## Alıştırmalar

**1** – `fun f -> fun g -> fun x -> g (f x)`'in tipini önce elle bul, sonra `./hm` ile kontrol et. Bileşkeyle (`f (g x)`) karşılaştır.

**2** – `let twice = fun f -> fun x -> f (f x) in twice twice` ifadesinin tipi ne? Önce tahmin et, sonra `./hm` ile dene. Sonuç neden mümkün? (İpucu: `twice`'ın iki kullanımı farklı örnekler.)

**3** – `fix`'in tipi `('a -> 'a) -> 'a`. `fix (fun uzunluk -> fun l -> ...)` ifadesinde `'a`, `list 'b -> int` ile birleşiyor. `fix`'in yerine dile `let rec` eklemek için `cikar` fonksiyonunda `LET` durumunu nasıl değiştirirsin? (İpucu: `e1`'i analiz etmeden önce adı taze bir değişkenle ortama ekle.)

**4** – Hindley–Milner'ın en kötü durumda **üstel** zaman aldığı biliniyor (Mairson, 1990). Şu programın tipini yazdırmayı dene: `let p = fun x -> pair x x in let q = fun x -> p (p x) in let r = fun x -> q (q x) in r 1`. Her `let` tipin boyutunu nasıl değiştiriyor? Pratikte neden sorun olmuyor?

<details>
<summary>Cevaplar</summary>

**1** – `('a -> 'b) -> ('b -> 'c) -> 'a -> 'c`: önce `f`, sonra `g` uygulanıyor (bazı dillerde `>>` işleci). Bileşkeden farkı yalnızca `f` ile `g`'nin rollerinin değişmesi.

**2** – `('a -> 'a) -> 'a -> 'a`. `twice`'ın tipi $\forall a.\ (a \to a) \to a \to a$. Dıştaki `twice` örneğinde `a`, `('b -> 'b)` olarak örnekleniyor: argümanı bir `('b -> 'b) -> ('b -> 'b)` fonksiyonu, yani içteki `twice`'ın kendisi. Sonuç `('b -> 'b) -> 'b -> 'b`: bir fonksiyonu **dört** kez uygulayan bir fonksiyon. Let-çokbiçimliliği olmadan (iki kullanım aynı tipi paylaşsaydı) `a = (a -> a)` gerekirdi: oluşma denetimi hatası.

**3** – `let rec x = e1 in e2`: taze bir `'t` yarat (seviye + 1), ortama `x : 't`'yi **genelleştirmeden** ekle, `e1`'i bu ortamda analiz et ve sonucu `'t` ile birleştir, sonra `e2`'yi `x`'in **genelleştirilmiş** tipiyle analiz et. `e1`'in içindeki özyinelemeli kullanımlar `x`'i tek biçimli (monomorphic) görüyor: HM'de özyinelemeli bir fonksiyon kendi gövdesinde çokbiçimli kullanılamaz (Milner–Mycroft'un çokbiçimli özyinelemesi karar verilemez).

**4** – `p`'nin sonucu iki `int`'lik bir çift, `q = p ∘ p`'ninki dört `int`'lik iç içe bir çift, `r = q ∘ q`'nunki **on altı** `int`'lik: `./hm` bunu tek satırda yazdırıyor. Her `let`, bir öncekini iki kez uyguladığı için yapraktaki `int` sayısının **karesini** alıyor (2, 4, 16, 256...), yani `n` `let` ile tip boyutu $2^{2^{n-1}}$ mertebesinde büyüyor. Pratikte sorun olmamasının nedeni, gerçek programların bu tür tiplerin iç içe katlanmasını neredeyse hiç yapmaması; tip boyutları programın boyutuyla birlikte doğrusala yakın kalıyor. ML derleyicileri 40 yıldır bu "kuramsal olarak üstel, pratikte hızlı" algoritmayla çalışıyor.

</details>

---

## Kaynaklar

- J. Roger Hindley, "The Principal Type-Scheme of an Object in Combinatory Logic", *Transactions of the AMS*, 146, 1969.
- Robin Milner, "A Theory of Type Polymorphism in Programming", *JCSS*, 17(3), 1978.
- Luis Damas ve Robin Milner, "Principal Type-Schemes for Functional Programs", POPL 1982.
- Didier Rémy, "Extension of ML Type System with a Sorted Equational Theory on Types", INRIA, 1992 (seviyelerle genelleştirme).
- Oleg Kiselyov, "How OCaml type checker works -- or what polymorphism and garbage collection have in common", 2013 (okmij.org).
- Pierce, *Types and Programming Languages*, Bölüm 22 ("Type Reconstruction").
- Harry G. Mairson, "Deciding ML Typability is Complete for Deterministic Exponential Time", POPL 1990.

**Sıradaki ders:** Ağaç yürüyen yorumlayıcı. Tipli AST'yi doğrudan çalıştırmak: ortam, çağrı yığını ve MiniC'nin bellek modeli.
