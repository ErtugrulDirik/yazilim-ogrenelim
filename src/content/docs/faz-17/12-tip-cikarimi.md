---
title: "17.12 Tip çıkarımı derinlemesine"
description: "Tipleri yazmadan bulmak: tip değişkenleri ve kısıtlar; birleştirme, en genel birleştirici ve meydana çıkma denetimi; Hindley–Milner tip sistemi, tip şemaları, let ile genelleştirme ve kullanımda örnekleme; Milner'in W ve J algoritmaları; C'de union-find ve let düzeyleriyle birleştirme; adım adım çıkarım izleri; let-çokbiçimliliği ile lambda'ya bağlı değişkenlerin farkı; çift üstel büyüyen tipler ve paylaşım."
---

Ders 17.11'de her parametrenin tipini yazdık: `fun (f : int -> int) -> f 3`. Oysa çoğu zaman tip, kullanımdan belli: `f` bir argümana uygulanıyorsa bir fonksiyon, argümanı `3` ise `int` alıyor. ML (1973), Haskell, OCaml, Rust'ın yerel değişkenleri, C++'ın `auto`'su ve TypeScript tipleri bu çıkarımı yapıyor. ML ailesi bunun en güçlü halini kullanıyor: **Hindley–Milner** (HM) sistemi. Hindley 1969'da mantıkta, Milner 1978'de ML için aynı algoritmayı buldu; Damas 1982'de doğruluğunu ve tamlığını ispatladı.

HM'nin dikkat çekici özelliği şu: hiç tip yazılmamış bir programın, eğer bir tipi varsa, **en genel** tipini bulur ve bunu neredeyse doğrusal zamanda yapar. `fun x -> x` için `int -> int` ya da `bool -> bool` değil, ikisini de kapsayan `'a -> 'a`.

---

## 1. Tip değişkenleri ve kısıtlar

Bilinmeyen her tip için bir **tip değişkeni** koy, kullanımlardan **denklemler** topla, denklemleri çöz. `fun f -> fun x -> f (f x)` için:

- `f : t0`, `x : t1` (bilinmiyor)
- `f x` bir uygulama: `t0 = t1 -> t2` (`t2` sonucun tipi)
- `f (f x)`: `t0 = t2 -> t3`
- Bütün ifadenin tipi `t0 -> t1 -> t3`

Denklemleri çözmek: `t1 -> t2 = t2 -> t3` olduğundan `t1 = t2` ve `t2 = t3`. Hepsini yerine koyunca `(t3 -> t3) -> t3 -> t3`, ya da adları sadeleştirerek `('a -> 'a) -> 'a -> 'a`. Araç aynı adımları yazıyor:

```text
$ ./fun -tip -iz -e "fun f -> fun x -> f (f x)"
  fun f: f : t0
  fun x: x : t1
  birlestir  t0  =  t1 -> t2
    t0 := t1 -> t2
  birlestir  t1 -> t2  =  t2 -> t3
  birlestir  t1  =  t2
    t1 := t2
  birlestir  t2  =  t3
    t2 := t3
tip: ('a -> 'a) -> 'a -> 'a   (4 birlestirme, tip boyutu 7)
```

Tip denklemlerini çözme işinin adı **birleştirme** (unification; Robinson, 1965). İki tip ifadesini, tip değişkenlerine değer atayarak eşit yapmaya çalışıyor:

- İki değişken ya da bir değişken ve bir tip: değişkene tipi bağla.
- İki ok (ya da iki çarpım): sol tarafları birleştir, sağ tarafları birleştir.
- `int` ile `int`: tamam. `int` ile `bool`, `int` ile bir ok: hata.

Çözüm bir **yerine koyma** (tip değişkenlerinden tiplere); birleştirme en genel olanını (most general unifier, mgu) buluyor: başka her çözüm, mgu'dan bir yerine koymayla elde ediliyor.

Bir tuzak var: `t0 = t0 -> t1` gibi bir denklem. Değişkeni bağlarsak sonsuz bir tip çıkar: `((... -> t1) -> t1) -> t1`. Birleştirme bu yüzden bağlamadan önce değişkenin tipin içinde geçip geçmediğine bakıyor (**meydana çıkma denetimi**, occurs check). Ders 17.11'de elle tip yazmaya çalışırken takıldığımız Ω burada kendiliğinden yakalanıyor:

```text
$ ./fun -tip -e "fun x -> x x"
hata: sonsuz tip: t0 = t0 -> t1
```

(Prolog'un birleştirmesi hız için bu denetimi varsayılan olarak yapmıyor ve sonsuz terimler kurabiliyor.)

## 2. Birleştirme C'de

Yerine koymayı bir tablo olarak tutup her adımda bütün tiplere uygulamak pahalı. Bunun yerine her tip değişkeni bir **bağ** alanı taşıyor: bağlandığı tipi gösteren bir işaretçi. Bir değişkeni bağlamak tek bir atama; bir tipin "gerçek" halini bulmak bağ zincirini izlemek (`coz`). Bu, Faz 8'deki **union-find** veri yapısı: denk sınıflar, temsilciye giden işaretçiler ve yol kısaltma:

```c
/* ---- tipler: union-find ile birlestirilen tip degiskenleri ---- */
typedef enum { TINT, TBOOL, TOK, TCARPIM, TTOPLAM, TDEG } TipTur;
typedef struct Tip {
    TipTur tur;
    struct Tip *a, *b;          /* TOK: a -> b, TCARPIM: a * b, TTOPLAM: a + b */
    struct Tip *bag;            /* TDEG: birlestirildigi tip (yoksa NULL) */
    int no, duzey;              /* TDEG: numara, let duzeyi (GENEL: genellestirilmis) */
} Tip;
#define GENEL INT_MAX
static Tip *tip_yeni(TipTur t, Tip *a, Tip *b) { Tip *r = calloc(1, sizeof *r); r->tur = t; r->a = a; r->b = b; return r; }
static Tip T_INT_ = {TINT, 0, 0, 0, 0, 0}, T_BOOL_ = {TBOOL, 0, 0, 0, 0, 0};
static Tip *tint = &T_INT_, *tbool = &T_BOOL_;
static int tip_sayac;
static Tip *taze(int duzey) { Tip *t = tip_yeni(TDEG, 0, 0); t->no = tip_sayac++; t->duzey = duzey; return t; }
static Tip *coz(Tip *t) {                     /* bag zincirinin sonu (yol kisaltmali) */
    while (t->tur == TDEG && t->bag) {
        if (t->bag->tur == TDEG && t->bag->bag) t->bag = t->bag->bag;
        t = t->bag;
    }
    return t;
}

/* tip yazdirma: degiskenlere sirayla 'a, 'b, ... adlari */
static Tip *ad_verilen[64]; static int ad_sayisi;
static void tip_yaz_(FILE *o, Tip *t, int ust) {
    t = coz(t);
    switch (t->tur) {
    case TINT: fputs("int", o); return;
    case TBOOL: fputs("bool", o); return;
    case TDEG: {
        int i = 0;
        while (i < ad_sayisi && ad_verilen[i] != t) i++;
        if (i == ad_sayisi && ad_sayisi < 64) ad_verilen[ad_sayisi++] = t;
        if (i < 26) fprintf(o, "'%c", 'a' + i); else fprintf(o, "'t%d", i);
        return;
    }
    default: break;
    }
    int k = t->tur == TOK ? 1 : t->tur == TTOPLAM ? 2 : 3;        /* -> en gevsek, sonra +, sonra * */
    if (k < ust) fputc('(', o);
    tip_yaz_(o, t->a, k + 1);
    fputs(t->tur == TOK ? " -> " : t->tur == TTOPLAM ? " + " : " * ", o);
    tip_yaz_(o, t->b, t->tur == TOK ? k : k + 1);
    if (k < ust) fputc(')', o);
}
static void tip_yaz(FILE *o, Tip *t) { ad_sayisi = 0; tip_yaz_(o, t, 0); }
static int tip_boyut(Tip *t) { t = coz(t); return t->tur == TOK || t->tur == TCARPIM || t->tur == TTOPLAM ? 1 + tip_boyut(t->a) + tip_boyut(t->b) : 1; }
```

```c
/* ---- Hindley-Milner: birlestirme (Ders 17.12) ---- */
static int iz = 0;
static long birlestirme_sayisi;
static void tip_yaz_no(FILE *o, Tip *t, int ust) {         /* izlerde: degiskenler numarasiyla (t3) */
    t = coz(t);
    switch (t->tur) {
    case TINT: fputs("int", o); return;
    case TBOOL: fputs("bool", o); return;
    case TDEG: fprintf(o, "t%d", t->no); return;
    default: break;
    }
    int k = t->tur == TOK ? 1 : t->tur == TTOPLAM ? 2 : 3;
    if (k < ust) fputc('(', o);
    tip_yaz_no(o, t->a, k + 1);
    fputs(t->tur == TOK ? " -> " : t->tur == TTOPLAM ? " + " : " * ", o);
    tip_yaz_no(o, t->b, t->tur == TOK ? k : k + 1);
    if (k < ust) fputc(')', o);
}
static char *no_metni(Tip *t) { char *s; size_t n; FILE *o = open_memstream(&s, &n); tip_yaz_no(o, t, 0); fclose(o); return s; }

static int gecer_mi(Tip *v, Tip *t) {                         /* occurs check: v, t'nin icinde mi? */
    t = coz(t);
    if (t == v) return 1;
    if (t->tur == TDEG) { if (t->duzey > v->duzey) t->duzey = v->duzey; return 0; }   /* duzeyi indir */
    if (t->tur == TINT || t->tur == TBOOL) return 0;
    return gecer_mi(v, t->a) || gecer_mi(v, t->b);
}
static void birlestir(Tip *a, Tip *b) {
    a = coz(a); b = coz(b);
    if (a == b) return;
    birlestirme_sayisi++;
    if (iz) printf("  birlestir  %s  =  %s\n", no_metni(a), no_metni(b));
    if (a->tur != TDEG && b->tur == TDEG) { Tip *t = a; a = b; b = t; }
    if (a->tur == TDEG) {
        if (gecer_mi(a, b)) hata("sonsuz tip: t%d = %s", a->no, no_metni(b));
        if (iz) printf("    t%d := %s\n", a->no, no_metni(b));
        a->bag = b;
        return;
    }
    if (a->tur != b->tur || a->tur == TINT || a->tur == TBOOL) {
        if (a->tur == b->tur) return;
        hata("tip uyusmazligi: %s ile %s birlestirilemiyor", no_metni(a), no_metni(b));
    }
    birlestir(a->a, b->a);
    birlestir(a->b, b->b);
}
```

`gecer_mi` meydana çıkma denetimini yaparken bir şeyi daha yapıyor: karşılaştığı her değişkenin **düzeyini** indiriyor. Bunun nedeni Bölüm 4'te.

## 3. Çokbiçimlilik ve let

`fun x -> x` her tipte çalışıyor. Bunu bir kez yazıp iki farklı tipte kullanmak istiyoruz:

```text
$ ./fun -tip -iz -e "let id = fun x -> x in (id 1, id true)"
  fun x: x : t0
  let id : forall. t0 -> t0
  id : forall. t0 -> t0  ornegi  t1 -> t1
  birlestir  t1 -> t1  =  int -> t2
  birlestir  t1  =  int
    t1 := int
  birlestir  int  =  t2
    t2 := int
  id : forall. t0 -> t0  ornegi  t3 -> t3
  birlestir  t3 -> t3  =  bool -> t4
  birlestir  t3  =  bool
    t3 := bool
  birlestir  bool  =  t4
    t4 := bool
tip: int * bool   (6 birlestirme, tip boyutu 3)
```

`id`'in tipi tek bir tip değil, bir **tip şeması**: $\forall \alpha.\ \alpha \to \alpha$. Her kullanımda şema taze değişkenlerle **örnekleniyor** (`t1 -> t1` ve `t3 -> t3`); birinci kullanım `t1`'i `int`'e, ikincisi `t3`'ü `bool`'a bağlıyor, birbirlerini etkilemiyorlar.

Aynı programı `let` yerine bir fonksiyon parametresiyle yazalım:

```text
$ ./fun -tip -iz -e "(fun id -> (id 1, id true)) (fun x -> x)"
  fun id: id : t0
  birlestir  t0  =  int -> t1
    t0 := int -> t1
  birlestir  int -> t1  =  bool -> t2
  birlestir  int  =  bool
hata: tip uyusmazligi: int ile bool birlestirilemiyor
```

Reddedildi. `id` bir lambda parametresi; tipi tek bir değişken (`t0`), şema değil. İlk kullanım `t0`'ı `int -> t1`'e bağladı, ikinci kullanım `bool -> t2` istedi. HM'de **yalnızca let ile bağlanan değişkenler çokbiçimli**; fonksiyon parametreleri tek biçimli. Bunun nedeni: bir parametrenin çokbiçimli olabilmesi için fonksiyonun tipi $(\forall \alpha.\, \alpha \to \alpha) \to \texttt{int} * \texttt{bool}$ olmalı; ∀ bir okun **solunda**. Bu tür tiplere 2. dereceden (rank-2) tip deniyor ve onları çıkarmak karar verilemez (Wells, 1994). HM, ∀'ları yalnızca en dışta (let ile) izin vererek çıkarımı karar verilebilir tutuyor. Ders 17.13'te bu tipi Lean'de elle yazıp kullanacağız.

Kurallar:

$$
\frac{x : \sigma \in \Gamma \quad \tau = \text{örnek}(\sigma)}{\Gamma \vdash x : \tau}
\qquad
\frac{\Gamma \vdash e_1 : \tau_1 \quad \Gamma, x : \mathrm{gen}_\Gamma(\tau_1) \vdash e_2 : \tau}{\Gamma \vdash \texttt{let}\ x = e_1\ \texttt{in}\ e_2 : \tau}
$$

$\mathrm{gen}_\Gamma(\tau)$, τ'daki ve Γ'da **serbest olarak geçmeyen** her tip değişkenini ∀ ile bağlıyor. Γ'daki değişkenlerin genelleştirilmemesi şart: `fun y -> let f = fun x -> y in (f 1, f true)`'da `f`'in tipi `t1 -> t0` (`t0`, `y`'nin tipi); `t0`'ı genelleştirirsek `f 1`'in sonucu her tip olabilir sanılır, oysa `y`'nin tipi tek.

## 4. Algoritma W ve J

Milner'in **W** algoritması her alt ifade için bir (yerine koyma, tip) çifti döndürüyor ve yerine koymaları bileştiriyor:

```text
W(Γ, x)        = (∅, örnek(Γ(x)))
W(Γ, fun x→e)  = (S, S(β) → τ)               burada β taze, (S, τ) = W(Γ ∪ {x:β}, e)
W(Γ, e1 e2)    = (V∘S2∘S1, V(β))             (S1,τ1) = W(Γ, e1); (S2,τ2) = W(S1 Γ, e2);
                                             V = mgu(S2 τ1, τ2 → β), β taze
W(Γ, let x = e1 in e2) = (S2∘S1, τ2)         (S1,τ1) = W(Γ, e1);
                                             (S2,τ2) = W(S1 Γ ∪ {x : gen(S1 Γ, τ1)}, e2)
```

Aynı makalede Milner daha verimli bir sürümü de veriyor: **J**. J yerine koymaları döndürmek yerine tek bir global yerine koymayı yerinde güncelliyor; birleştirme tip değişkenlerine doğrudan yazıyor. Bu dersin kodu J; iki algoritma her ifadede aynı tipi (W'nin yerine koymasını sonuca uygulanmış haliyle) buluyor. W ispatlar için, J derleyiciler için.

Pratikte zor olan kısım genelleştirme: "Γ'da serbest olmayan değişkenler"i bulmak için bütün bağlamı taramak pahalı. OCaml'ın yöntemi (Rémy, 1992) her tip değişkenine bir **düzey** vermek: değişken, kaç `let`'in içinde oluşturulduysa o düzeyde. `let x = e1` için *e*₁ bir düzey içeride çıkarılıyor; çıkarım bittiğinde düzeyi hâlâ içeride olan değişkenler dış bağlamda görünmüyor demek, genelleştirilebilir. Birleştirme bir dış değişkeni bir tipe bağlarken o tipteki değişkenlerin düzeyini dış düzeye indiriyor (`gecer_mi`'deki indirim): artık dış bağlamdan erişilebilirler.

```c
/* ---- genellestirme ve ornekleme: duzey > let duzeyi olan degiskenler genel ---- */
static void genellestir(Tip *t, int duzey) {
    t = coz(t);
    if (t->tur == TDEG) { if (t->duzey > duzey) t->duzey = GENEL; return; }
    if (t->tur == TINT || t->tur == TBOOL) return;
    genellestir(t->a, duzey); genellestir(t->b, duzey);
}
typedef struct { Tip *eski, *yeni; } Esle;
static Tip *ornekle_(Tip *t, int duzey, Esle *m, int *n) {
    t = coz(t);
    if (t->tur == TDEG) {
        if (t->duzey != GENEL) return t;
        for (int i = 0; i < *n; i++) if (m[i].eski == t) return m[i].yeni;
        m[*n].eski = t; m[*n].yeni = taze(duzey);
        return m[(*n)++].yeni;
    }
    if (t->tur == TINT || t->tur == TBOOL) return t;
    Tip *a = ornekle_(t->a, duzey, m, n), *b = ornekle_(t->b, duzey, m, n);
    return a == t->a && b == t->b ? t : tip_yeni(t->tur, a, b);
}
static Tip *ornekle(Tip *t, int duzey) { Esle m[256]; int n = 0; return ornekle_(t, duzey, m, &n); }
static int genel_mi(Tip *t) {
    t = coz(t);
    if (t->tur == TDEG) return t->duzey == GENEL;
    if (t->tur == TINT || t->tur == TBOOL) return 0;
    return genel_mi(t->a) || genel_mi(t->b);
}
```

```c
/* ---- cikarim: G |- e : t  (Milner'in J algoritmasi; W ile ayni sonucu verir) ---- */
static Tip *cikar(Baglam *g, const Ifade *e, int duzey) {
    Tip *a, *b, *r;
    switch (e->tur) {
    case E_SAYI: return tint;
    case E_MANTIK: return tbool;
    case E_DEG:                                                       /* sema ornegi: her kullanimda taze degiskenler */
        for (Baglam *q = g; q; q = q->once)
            if (!strcmp(q->ad, e->ad)) {
                r = ornekle(q->t, duzey);
                if (iz && genel_mi(q->t)) printf("  %s : forall. %s  ornegi  %s\n", e->ad, no_metni(q->t), no_metni(r));
                return r;
            }
        hata("baglanmamis degisken: %s", e->ad);
        return NULL;
    case E_FUN:                                                       /* x : taze, govde */
        a = taze(duzey);
        if (iz) printf("  fun %s: %s : t%d\n", e->ad, e->ad, a->no);
        if (e->ek) birlestir(a, e->ek);
        return tip_yeni(TOK, a, cikar(baglam_ekle(g, e->ad, a), e->a, duzey));
    case E_UYG:                                                       /* f : a,  x : b,  a = b -> r */
        a = cikar(g, e->a, duzey);
        b = cikar(g, e->b, duzey);
        r = taze(duzey);
        birlestir(a, tip_yeni(TOK, b, r));
        return r;
    case E_LET:                                                       /* e1'in tipi genellestirilir */
        a = cikar(g, e->a, duzey + 1);
        genellestir(a, duzey);
        if (iz) printf("  let %s : forall. %s\n", e->ad, no_metni(a));
        return cikar(baglam_ekle(g, e->ad, a), e->b, duzey);
    case E_LETREC: {
        Tip *f = taze(duzey + 1), *x = taze(duzey + 1);
        if (e->ek) birlestir(x, e->ek);
        Baglam *g2 = baglam_ekle(g, e->ad, f);
        Tip *govde = cikar(baglam_ekle(g2, e->ad2, x), e->a, duzey + 1);
        if (e->ek2) birlestir(govde, e->ek2);
        birlestir(f, tip_yeni(TOK, x, govde));
        genellestir(f, duzey);
        if (iz) printf("  let rec %s : forall. %s\n", e->ad, no_metni(f));
        return cikar(baglam_ekle(g, e->ad, f), e->b, duzey);
    }
    case E_EGER:
        birlestir(cikar(g, e->a, duzey), tbool);
        a = cikar(g, e->b, duzey);
        birlestir(a, cikar(g, e->c, duzey));
        return a;
    case E_OP:
        birlestir(cikar(g, e->a, duzey), tint);
        birlestir(cikar(g, e->b, duzey), tint);
        return e->op == '<' || e->op == '=' ? tbool : tint;
    case E_CIFT: return tip_yeni(TCARPIM, cikar(g, e->a, duzey), cikar(g, e->b, duzey));
    case E_FST: case E_SND:
        a = taze(duzey); b = taze(duzey);
        birlestir(cikar(g, e->a, duzey), tip_yeni(TCARPIM, a, b));
        return e->tur == E_FST ? a : b;
    case E_INL: return tip_yeni(TTOPLAM, cikar(g, e->a, duzey), taze(duzey));
    case E_INR: return tip_yeni(TTOPLAM, taze(duzey), cikar(g, e->a, duzey));
    case E_CASE:                                                      /* e : a + b, iki kol ayni tipte */
        a = taze(duzey); b = taze(duzey);
        birlestir(cikar(g, e->a, duzey), tip_yeni(TTOPLAM, a, b));
        r = cikar(baglam_ekle(g, e->ad, a), e->b, duzey);
        birlestir(r, cikar(baglam_ekle(g, e->ad2, b), e->c, duzey));
        return r;
    }
    return NULL;
}
```

Birkaç çıkarım:

```text
$ ./fun -tip -e "fun f -> fun g -> fun x -> f (g x)"
tip: ('a -> 'b) -> ('c -> 'a) -> 'c -> 'b   (2 birlestirme, tip boyutu 11)
$ ./fun -tip -e "fun p -> (snd p, fst p)"
tip: 'a * 'b -> 'b * 'a   (4 birlestirme, tip boyutu 7)
$ ./fun -tip -e "fun f -> fun p -> (f (fst p), f (snd p))"
tip: ('a -> 'b) -> 'a * 'a -> 'b * 'b   (8 birlestirme, tip boyutu 11)
$ ./fun -tip -e "let rec tekrar f = fun n -> fun x -> if n < 1 then x else tekrar f (n - 1) (f x) in tekrar"
tip: ('a -> 'a) -> int -> 'a -> 'a   (10 birlestirme, tip boyutu 9)
$ ./fun -tip -e "if true then 1 else false"
hata: tip uyusmazligi: int ile bool birlestirilemiyor
```

Bileşkenin tipi `('a -> 'b) -> ('c -> 'a) -> 'c -> 'b`: tek bir satır kod, tipi bileşkenin matematiksel tanımını aynen söylüyor. Üçüncü örnekte `f` iki kez kullanıldığı için çiftin iki bileşeni aynı tipte olmalı (`'a * 'a`); bu yine lambda parametrelerinin tek biçimli olmasının sonucu. Tiplere bakarak fonksiyonun ne yaptığını tahmin etmek çoğu zaman mümkün (Ders 17.13'teki parametriklik).

## 5. Ne kadar hızlı?

HM çıkarımı uygulamada doğrusala yakın. Ama en kötü durum **üstel**: bir tipin yazılı boyutu programın boyutuyla çift üstel büyüyebiliyor (Mairson, 1990; Kfoury, Tiuryn ve Urzyczyn). Her `let` öncekinin tipini ikiye katlayan bir program:

```text
let p1 = fun x -> (x, x) in
let p2 = fun x -> p1 (p1 x) in
let p3 = fun x -> p2 (p2 x) in ...
```

```text
$ ./fun -tip -e "let p1 = fun x -> (x, x) in let p2 = fun x -> p1 (p1 x) in let p3 = fun x -> p2 (p2 x) in p3"
tip: 'a -> ((('a * 'a) * ('a * 'a)) * (('a * 'a) * ('a * 'a))) * ((('a * 'a) * ('a * 'a)) * (('a * 'a) * ('a * 'a)))   (12 birlestirme, tip boyutu 33)
```

| *k* (let sayısı) | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| `p`*k* tipinin yazılı boyutu | 5 | 9 | 33 | 513 | 131073 |
| birleştirme sayısı | 0 | 6 | 12 | 18 | 24 |

Yazılı boyut $2^{2^{k-1}+1} + 1$: 5, 9, 33, 513, 131073. Birleştirme sayısı ise yalnızca 6(*k* − 1). İkisi arasındaki uçurum **paylaşımdan** geliyor: union-find tipleri bir ağaç değil, bir DAG olarak tutuyor; `'a * 'a`'daki iki `'a` aynı düğüm, `p2`'nin tipindeki iki `p1` sonucu da öyle. Çıkarım DAG üzerinde doğrusal iş yapıyor; tipi ağaç olarak yazdırmak ise her paylaşılan düğümü yeniden açtığı için çift üstel. *k* = 6 için yazılı boyut 2³³'ün üzerinde ve yazdırma bitmiyor; çıkarımın kendisi bir an sürüyor. Faz 16.14'teki küresel değer numaralandırmanın da aynı fikre dayandığını hatırla: eşit alt ifadeleri bir kez temsil et.

Gerçek programlarda bu kadar derin iç içe `let` yazılmadığı için HM pratikte hızlı; ama bu örnek, ML derleyicilerinin neden tipleri her zaman paylaşımlı tuttuğunu açıklıyor.

---

## Alıştırmalar

**1** – `fun x -> fun y -> fun z -> x z (y z)` teriminin tipini elle çıkar. Hangi kombinatör (Ders 17.5)? `fun x -> fun y -> x`'inki?

**2** – `fun f -> (f 1, f 2)` kabul edilir mi? `fun f -> (f 1, f true)`? Neden?

**3** – `let f = fun x -> x in let g = f f in g 3` HM'de tiplenir mi? `(fun f -> let g = f f in g 3) (fun x -> x)`?

**4** – Birleştirmede meydana çıkma denetimini kapatsak `fun x -> x x` için ne olurdu? Sonra bu "tip" yazdırılmaya çalışılsa?

<details>
<summary>Cevaplar</summary>

**1** – `('a -> 'b -> 'c) -> ('a -> 'b) -> 'a -> 'c`: S kombinatörü. `fun x -> fun y -> x`: `'a -> 'b -> 'a`, K. Ders 17.15'te bu iki tip, önermeler mantığının iki aksiyomu olarak geri dönecek.

**2** – İlki kabul edilir: `f : int -> 'a`, sonuç `'a * 'a`; tip `(int -> 'a) -> 'a * 'a`. İkincisi reddedilir: `f` bir lambda parametresi, tek biçimli; `int` ile `bool` birleşemez.

**3** – İlki tiplenir: `f` let ile bağlı, şeması `∀a. a -> a`; `f f`'de iki ayrı örnek (`(b -> b) -> (b -> b)` ve `b -> b`), `g : ∀b. b -> b`, `g 3 : int`. İkincisi reddedilir: `f` bir parametre, `f f` meydana çıkma hatası verir (`t = t -> t'`).

**4** – `t0`, `t0 -> t1`'e bağlanır ve tip **döngüsel** bir graf olur; çıkarım `t0 -> t1` "tipini" döndürür. Yazdırma bağ zincirini izlerken sonsuza dek `((... -> t1) -> t1) -> t1` açar (yığın taşana kadar). OCaml'ın `-rectypes` seçeneği bu döngüsel tiplere bilerek izin veriyor ve yazdırırken `as` ile döngüyü adlandırıyor.

</details>

---

## Kaynaklar

- Robin Milner, "A Theory of Type Polymorphism in Programming", *Journal of Computer and System Sciences* 17(3), 1978.
- Luis Damas ve Robin Milner, "Principal Type-Schemes for Functional Programs", *POPL* 1982.
- J. Roger Hindley, "The Principal Type-Scheme of an Object in Combinatory Logic", *Transactions of the AMS* 146, 1969.
- J. A. Robinson, "A Machine-Oriented Logic Based on the Resolution Principle", *Journal of the ACM* 12(1), 1965.
- Didier Rémy, "Extension of ML Type System with a Sorted Equational Theory on Types", INRIA RR-1766, 1992 (düzeylerle genelleştirme).
- Harry G. Mairson, "Deciding ML Typability is Complete for Deterministic Exponential Time", *POPL* 1990.
- Benjamin C. Pierce, *Types and Programming Languages*, MIT Press, 2002, Bölüm 22 ("Type Reconstruction").
- Oleg Kiselyov, "How OCaml Type Checker Works — or What Polymorphism and Garbage Collection Have in Common", 2013 (çevrimiçi yazı).

**Sıradaki ders:** Çokbiçimlilik. Parametrik (System F ve Lean'de açık tip soyutlaması), ad-hoc (aşırı yükleme, kavramlar ve tip sınıfları) ve alt tipleme (kalıtım, varyans); C++ şablonlarının bunların neresinde durduğu.
