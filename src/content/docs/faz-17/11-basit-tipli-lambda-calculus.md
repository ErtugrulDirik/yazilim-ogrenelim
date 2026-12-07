---
title: "17.11 Basit tipli lambda calculus"
description: "Lambda calculus'a tipler eklemek: tipler, bağlam ve tip yargısı; değişken, soyutlama, uygulama, let, if, çift kuralları; tip türetme ağaçları ve C'de tip denetleyicisi; küçük adım semantiği; ilerleme ve korunma teoremleri, kanonik biçimler ve yerine koyma önsavlarıyla ispatları; 5000 rastgele iyi tipli terimle iki teoremin sınanması ve hatalı bir kuralın korunma ihlaliyle yakalanması; güçlü normalleşme, Ω'nın tipsizliği ve let rec."
---

Ders 17.6'da Kucuk programlarının **takılabildiğini** gördük: `3 + true` gibi bir ifadeye hiçbir kural uygulanamıyordu. Ders 17.2–17.5'teki saf lambda calculus'ta da benzer bir sorun var: Church kodlamalarında `true` ile `0` aynı terim, `add true pair` gibi anlamsız bir ifade sessizce bir şeye indirgeniyor. **Tipler**, programı çalıştırmadan önce bu tür hataları dışlamanın yolu. Church 1940'ta lambda calculus'a tipler ekledi; amacı mantıktaki paradoksları (Russell'ın paradoksunun lambda karşılığı Ω'yu) engellemekti. Programlama dillerindeki tip sistemlerinin hepsi bu **basit tipli lambda calculus**tan (simply typed lambda calculus, STLC) türüyor.

Bu ders iki teoremi ispatlıyor ve sınıyor. Milner'in sloganıyla: **iyi tipli programlar takılmaz** (well-typed programs don't go wrong). Wright ve Felleisen'in 1994'teki ayrıştırmasıyla bu iki teorem: ilerleme ve korunma.

---

## 1. Tipler ve kurallar

Fun dilinin (Ders 17.7) tipli parçası:

$$
T ::= \texttt{int} \mid \texttt{bool} \mid T \to T \mid T * T
$$

$T_1 \to T_2$, *T*₁ alıp *T*₂ veren fonksiyonların tipi; ok sağa birleşir ($\texttt{int} \to \texttt{int} \to \texttt{int} = \texttt{int} \to (\texttt{int} \to \texttt{int})$, Ders 17.2'deki currying). STLC'de her fonksiyon parametresinin tipi yazılıyor: `fun (x : int) -> x + 1`. (Ders 17.12'de bu yazıları tip çıkarımıyla kaldıracağız.)

Bir **bağlam** Γ, değişkenlerden tiplere bir liste. **Tip yargısı** $\Gamma \vdash e : T$: "Γ'daki değişken tipleri altında *e*'nin tipi *T*'dir." Kurallar:

$$
\frac{x : T \in \Gamma}{\Gamma \vdash x : T}\ \textsc{T-Deg}
\qquad
\frac{\Gamma, x : T_1 \vdash e : T_2}{\Gamma \vdash \texttt{fun}\ (x : T_1) \to e : T_1 \to T_2}\ \textsc{T-Fun}
\qquad
\frac{\Gamma \vdash e_1 : T_1 \to T_2 \quad \Gamma \vdash e_2 : T_1}{\Gamma \vdash e_1\ e_2 : T_2}\ \textsc{T-Uyg}
$$

$$
\frac{\Gamma \vdash e_1 : \texttt{bool} \quad \Gamma \vdash e_2 : T \quad \Gamma \vdash e_3 : T}{\Gamma \vdash \texttt{if}\ e_1\ \texttt{then}\ e_2\ \texttt{else}\ e_3 : T}\ \textsc{T-Eger}
\qquad
\frac{\Gamma \vdash e_1 : T_1 \quad \Gamma \vdash e_2 : T_2}{\Gamma \vdash (e_1, e_2) : T_1 * T_2}\ \textsc{T-Cift}
\qquad
\frac{\Gamma \vdash e : T_1 * T_2}{\Gamma \vdash \texttt{fst}\ e : T_1}\ \textsc{T-Fst}
$$

Ayrıca sayılar `int`, `true`/`false` `bool`, `+ - *` iki `int`'ten `int`, `< =` iki `int`'ten `bool`; `let x = e1 in e2` için *e*₁'in tipiyle bağlam genişletiliyor. T-Fun'daki bağlam genişletmesi tip düzeyinde Ders 17.7'deki ortamın aynısı; ortam değerleri, bağlam tipleri tutuyor. T-Eger'in iki kolu aynı tipte olmalı: hangisinin çalışacağı bilinmeden sonucun tipi bilinmeli.

## 2. Denetleyici

Her kural bir `case`; öncüller özyinelemeli çağrılar, kuralın yan koşulları (`tip_esit`) birer `if`. Bir kural uygulanamıyorsa hata:

```c
/* ---- basit tipli lambda calculus: tip denetimi ve tip turetimi (Ders 17.11) ---- */
typedef struct Baglam { const char *ad; Tip *t; struct Baglam *once; } Baglam;
static Baglam *baglam_ekle(Baglam *g, const char *ad, Tip *t) { Baglam *r = malloc(sizeof *r); r->ad = ad; r->t = t; r->once = g; return r; }
static int tip_esit(Tip *a, Tip *b) {
    a = coz(a); b = coz(b);
    if (a->tur != b->tur) return 0;
    if (a->tur == TDEG) return a == b;
    if (a->tur == TINT || a->tur == TBOOL) return 1;
    return tip_esit(a->a, b->a) && tip_esit(a->b, b->b);
}
static char *tip_metni(Tip *t) { char *s; size_t n; FILE *o = open_memstream(&s, &n); tip_yaz(o, t); fclose(o); return s; }
static char *ifade_metni(const Ifade *e) { char *s; size_t n; FILE *o = open_memstream(&s, &n); yaz(o, e, 0); fclose(o); return s; }

static int turet = 0;
static char *turetim[4096]; static int turetim_sayisi;
static Tip *stlc(Baglam *g, const Ifade *e, int d) {
    int ben = turet && turetim_sayisi < 4096 ? turetim_sayisi++ : -1;
    const char *k = "";
    Tip *t = NULL, *a, *b;
    switch (e->tur) {
    case E_SAYI: t = tint; k = "T-SAYI"; break;
    case E_MANTIK: t = tbool; k = "T-MANTIK"; break;
    case E_DEG:                                                      /* x : T in G */
        for (Baglam *q = g; q; q = q->once) if (!strcmp(q->ad, e->ad)) { t = q->t; break; }
        if (!t) hata("baglanmamis degisken: %s", e->ad);
        k = "T-DEG"; break;
    case E_FUN:                                                      /* G, x:A |- e : B  =>  G |- fun (x:A) -> e : A -> B */
        if (!e->ek) hata("STLC: 'fun %s' parametresinin tipi yazilmali", e->ad);
        t = tip_yeni(TOK, e->ek, stlc(baglam_ekle(g, e->ad, e->ek), e->a, d + 1)); k = "T-FUN"; break;
    case E_UYG:                                                      /* G |- f : A -> B,  G |- a : A  =>  G |- f a : B */
        a = coz(stlc(g, e->a, d + 1)); b = stlc(g, e->b, d + 1);
        if (a->tur != TOK) hata("STLC: fonksiyon olmayan uygulandi: %s : %s", ifade_metni(e->a), tip_metni(a));
        if (!tip_esit(a->a, b)) hata("STLC: arguman tipi uymuyor: %s bekleniyordu, %s : %s", tip_metni(a->a), ifade_metni(e->b), tip_metni(b));
        t = a->b; k = "T-UYG"; break;
    case E_LET: t = stlc(baglam_ekle(g, e->ad, stlc(g, e->a, d + 1)), e->b, d + 1); k = "T-LET"; break;
    case E_LETREC: {
        if (!e->ek) hata("STLC: 'let rec %s' tipleri yazilmali", e->ad);
        Tip *ft = tip_yeni(TOK, e->ek, e->ek2);
        Baglam *g2 = baglam_ekle(g, e->ad, ft);
        b = stlc(baglam_ekle(g2, e->ad2, e->ek), e->a, d + 1);
        if (!tip_esit(b, e->ek2)) hata("STLC: %s govdesi %s, bildirilen %s", e->ad, tip_metni(b), tip_metni(e->ek2));
        t = stlc(g2, e->b, d + 1); k = "T-LETREC"; break;
    }
    case E_EGER:
        if (!tip_esit(stlc(g, e->a, d + 1), tbool)) hata("STLC: if kosulu bool degil: %s", ifade_metni(e->a));
        a = stlc(g, e->b, d + 1); b = stlc(g, e->c, d + 1);
        if (!tip_esit(a, b)) hata("STLC: if kollari farkli tipte: %s ve %s", tip_metni(a), tip_metni(b));
        t = a; k = "T-EGER"; break;
    case E_OP:
        a = stlc(g, e->a, d + 1); b = stlc(g, e->b, d + 1);
        if (!tip_esit(a, tint) || !tip_esit(b, tint)) hata("STLC: '%c' int ister: %s", e->op, ifade_metni(e));
        t = e->op == '<' || e->op == '=' ? tbool : tint; k = "T-OP"; break;
    case E_CIFT: t = tip_yeni(TCARPIM, stlc(g, e->a, d + 1), stlc(g, e->b, d + 1)); k = "T-CIFT"; break;
    case E_FST: case E_SND:
        a = coz(stlc(g, e->a, d + 1));
        if (a->tur != TCARPIM) hata("STLC: fst/snd cift ister");
        t = e->tur == E_FST ? a->a : a->b; k = e->tur == E_FST ? "T-FST" : "T-SND"; break;
    default: hata("STLC kipinde inl/inr/case yok: tip cikarimi (-tip) kullanin");
    }
    if (ben >= 0) {
        char *s; size_t n; FILE *o = open_memstream(&s, &n);
        for (int i = 0; i < d; i++) fputs("  ", o);
        fputs("|- ", o); yaz(o, e, 0); fputs(" : ", o); tip_yaz(o, t); fprintf(o, "   (%s)", k);
        fclose(o);
        turetim[ben] = s;
    }
    return t;
}
```

STLC'de her ifadenin tipi, alt ifadelerinin tiplerinden **tek** bir şekilde hesaplanıyor (sözdizimi yönlendirmeli, syntax-directed): her kurucu için tek bir kural var. Bu yüzden denetleyici geri izleme yapmadan, ağacı bir kez dolaşarak çalışıyor. `-turetim` kurulan türetme ağacını yazıyor; Ders 17.7'deki büyük adım ağaçları gibi, sonuç üstte, öncüller girintili altında:

```text
$ ./fun -turetim -e "let p = (1, true) in if snd p then fst p + 1 else 0"
|- let p = (1, true) in if snd p then fst p + 1 else 0 : int   (T-LET)
  |- (1, true) : int * bool   (T-CIFT)
    |- 1 : int   (T-SAYI)
    |- true : bool   (T-MANTIK)
  |- if snd p then fst p + 1 else 0 : int   (T-EGER)
    |- snd p : bool   (T-SND)
      |- p : int * bool   (T-DEG)
    |- fst p + 1 : int   (T-OP)
      |- fst p : int   (T-FST)
        |- p : int * bool   (T-DEG)
      |- 1 : int   (T-SAYI)
    |- 0 : int   (T-SAYI)
tip: int
```

Reddedilen programlar:

```text
$ ./fun -stlc -e "fun (x:int) -> x true"
hata: STLC: fonksiyon olmayan uygulandi: x : int
$ ./fun -stlc -e "fun (b:bool) -> if b then 1 else false"
hata: STLC: if kollari farkli tipte: int ve bool
$ ./fun -stlc -e "fst (1, 2) + true"
hata: STLC: '+' int ister: fst (1, 2) + true
$ ./fun -adim -e "fst (1, 2) + true"
takildi: 1 + true
```

Son program tip denetiminden geçemiyor ve tipsiz çalıştırılınca gerçekten takılıyor. İkinci program ise hiç takılmazdı (`b` doğruysa 1 döner, `false` kolu hiç çalışmaz) ama yine reddediliyor: tip sistemi **muhafazakâr**, "her çalıştırmada sorun yok" diyemediği programı reddediyor. Rice teoremine göre (Ders 14.9) takılmayan programları tam olarak tanıyan bir denetleyici olamaz; bir tip sistemi bu yüzden ya bazı doğru programları reddetmek ya da bazı hatalı programları kabul etmek zorunda. STLC birincisini seçiyor.

## 3. Küçük adım semantiği

İspatlar küçük adım semantiği üzerinde yapılıyor (Ders 17.7'deki nedenle: büyük adım takılmayı ıraksamadan ayıramıyor). Değerler: sayılar, `true`/`false`, fonksiyonlar ve değer çiftleri. Kurallar Ders 17.4'teki **değer ile çağrı**:

$$
(\texttt{fun}\ (x : T) \to e)\ v \;\to\; e[x := v]\ \ \textsc{E-Beta}
\qquad
\texttt{fst}\ (v_1, v_2) \;\to\; v_1\ \ \textsc{E-Fst}
\qquad
\texttt{let}\ x = v\ \texttt{in}\ e \;\to\; e[x := v]\ \ \textsc{E-Let}
$$

ve alt ifadeleri soldan sağa indiren bağlam kuralları. Programlar kapalı (serbest değişkensiz) olduğu için yerine konan *v* hep kapalı ve Ders 17.2'deki yakalama tuzağı ortaya çıkmıyor:

```c
/* ---- kucuk adim: yerine koyarak, deger ile cagri (kapali terimler: yakalama olmaz) ---- */
static int bozuk = 0;          /* 1: fst (v1, v2) -> v2 (hatali kural) */
static const char *kural;
static int deger_mi(const Ifade *e) {
    switch (e->tur) {
    case E_SAYI: case E_MANTIK: case E_FUN: return 1;
    case E_CIFT: return deger_mi(e->a) && deger_mi(e->b);
    case E_INL: case E_INR: return deger_mi(e->a);
    default: return 0;
    }
}
static Ifade *kopya(const Ifade *e) { Ifade *r = ifade(e->tur); *r = *e; return r; }
static Ifade *yerine(const Ifade *e, const char *x, const Ifade *v) {     /* e[x := v] */
    Ifade *r;
    switch (e->tur) {
    case E_SAYI: case E_MANTIK: return (Ifade *)e;
    case E_DEG: return !strcmp(e->ad, x) ? (Ifade *)v : (Ifade *)e;
    case E_FUN:
        if (!strcmp(e->ad, x)) return (Ifade *)e;                         /* x burada golgeleniyor */
        r = kopya(e); r->a = yerine(e->a, x, v); return r;
    case E_LET:
        r = kopya(e); r->a = yerine(e->a, x, v);
        if (strcmp(e->ad, x)) r->b = yerine(e->b, x, v);
        return r;
    case E_LETREC:
        if (!strcmp(e->ad, x)) return (Ifade *)e;
        r = kopya(e);
        if (strcmp(e->ad2, x)) r->a = yerine(e->a, x, v);
        r->b = yerine(e->b, x, v);
        return r;
    case E_CASE:
        r = kopya(e); r->a = yerine(e->a, x, v);
        if (strcmp(e->ad, x)) r->b = yerine(e->b, x, v);
        if (strcmp(e->ad2, x)) r->c = yerine(e->c, x, v);
        return r;
    default:
        r = kopya(e);
        if (e->a) r->a = yerine(e->a, x, v);
        if (e->b) r->b = yerine(e->b, x, v);
        if (e->c) r->c = yerine(e->c, x, v);
        return r;
    }
}
static Ifade *adim(const Ifade *e) {             /* bir adim; deger ya da takilmis ise NULL */
    Ifade *r, *y;
#define ALT(alan) do { if (!deger_mi(e->alan)) { if (!(y = adim(e->alan))) return NULL; r = kopya(e); r->alan = y; return r; } } while (0)
    switch (e->tur) {
    case E_UYG:
        ALT(a); ALT(b);
        if (e->a->tur != E_FUN) return NULL;
        kural = "E-BETA";                                                  /* (fun x -> e) v -> e[x := v] */
        return yerine(e->a->a, e->a->ad, e->b);
    case E_LET:
        ALT(a);
        kural = "E-LET";
        return yerine(e->b, e->ad, e->a);
    case E_LETREC: {                                                       /* f := fun x -> let rec f x = g in g */
        kural = "E-LETREC";
        Ifade *ic = kopya(e); ic->b = e->a;
        Ifade *f = ifade(E_FUN); f->ad = e->ad2; f->ek = e->ek; f->a = ic;
        return yerine(e->b, e->ad, f);
    }
    case E_EGER:
        ALT(a);
        if (e->a->tur != E_MANTIK) return NULL;
        kural = e->a->n ? "E-EGER-D" : "E-EGER-Y";
        return e->a->n ? e->b : e->c;
    case E_OP: {
        ALT(a); ALT(b);
        if (e->a->tur != E_SAYI || e->b->tur != E_SAYI) return NULL;
        Deger x = {V_SAYI, e->a->n, 0, 0, 0, 0}, z = {V_SAYI, e->b->n, 0, 0, 0, 0};
        DTur t; long long n = aritmetik(e->op, &x, &z, &t);
        r = ifade(t == V_SAYI ? E_SAYI : E_MANTIK); r->n = n;
        kural = "E-OP";
        return r;
    }
    case E_CIFT: ALT(a); ALT(b); return NULL;
    case E_FST: case E_SND:
        ALT(a);
        if (e->a->tur != E_CIFT) return NULL;
        kural = e->tur == E_FST ? "E-FST" : "E-SND";
        if (e->tur == E_FST) return bozuk ? e->a->b : e->a->a;   /* bozuk: fst ikinci bileseni verir */
        return e->a->b;
    case E_INL: case E_INR: ALT(a); return NULL;
    case E_CASE:
        ALT(a);
        if (e->a->tur == E_INL) { kural = "E-CASE-L"; return yerine(e->b, e->ad, e->a->a); }
        if (e->a->tur == E_INR) { kural = "E-CASE-R"; return yerine(e->c, e->ad2, e->a->a); }
        return NULL;
    default: return NULL;
    }
#undef ALT
}
```

```text
$ ./fun -adim -iz -e "(fun (f : int -> int) -> (f 1, f 2 < 5)) (fun (x : int) -> x * 3)"
     (fun (f : int -> int) -> (f 1, f 2 < 5)) (fun (x : int) -> x * 3)
E-BETA     ((fun (x : int) -> x * 3) 1, (fun (x : int) -> x * 3) 2 < 5)
E-BETA     (1 * 3, (fun (x : int) -> x * 3) 2 < 5)
E-OP       (3, (fun (x : int) -> x * 3) 2 < 5)
E-BETA     (3, 2 * 3 < 5)
E-OP       (3, 6 < 5)
E-OP       (3, false)
deger: (3, false)   (6 adim)
```

Her satırdaki terimin tipi aynı: `int * bool`. Bu bir tesadüf değil; korunma teoremi.

## 4. İlerleme ve korunma

**Teorem (ilerleme, progress).** $\vdash e : T$ (boş bağlamda) ise ya *e* bir değerdir ya da $e \to e'$ olan bir *e*' vardır.

**Teorem (korunma, preservation).** $\Gamma \vdash e : T$ ve $e \to e'$ ise $\Gamma \vdash e' : T$.

İkisi birlikte: iyi tipli bir terim ya değerdir ya bir adım atar (ilerleme), attığı adım yine iyi tipli bir terime gider (korunma), o da ya değerdir ya bir adım atar... Hiçbir zaman takılmaz. Tip güvenliği = ilerleme + korunma.

**İlerlemenin ispatı.** Tip türetmesi üzerine tümevarım. Önce bir önsav:

*Kanonik biçimler önsavı.* *v* bir değer ve $\vdash v : T_1 \to T_2$ ise *v* bir `fun`'dır; $\vdash v : \texttt{bool}$ ise `true` ya da `false`; $\vdash v : \texttt{int}$ ise bir sayı; $\vdash v : T_1 * T_2$ ise bir değer çifti. (İspat: değerlerin her biçimi için hangi tip kuralının uygulanabileceğine bakmak; örneğin bir sayı yalnızca `int` tipini alabiliyor.)

Şimdi T-Uyg durumu: $e = e_1\ e_2$, $\vdash e_1 : T_1 \to T_2$, $\vdash e_2 : T_1$. Tümevarım hipotezi *e*₁ için: değer değilse adım atıyor ve bağlam kuralıyla *e* de atıyor. Değerse *e*₂'ye bak: değer değilse adım atıyor. İkisi de değerse, kanonik biçimler önsavına göre *e*₁ bir `fun` ve E-Beta uygulanıyor. T-Eger, T-Fst, T-Op durumları aynı kalıpla: işlenenler değer olunca kanonik biçimler doğru biçimde olduklarını garanti ediyor (`if`'in koşulu gerçekten `true`/`false`, `fst`'nin argümanı gerçekten bir çift). T-Deg durumu boş bağlamda imkânsız. ∎

İlerleme teoreminin **boş bağlam** istediğine dikkat: `x + 1` iyi tipli (`x : int` bağlamında) ama adım atamıyor. Serbest değişkenli terimler "çalıştırılabilir" değil.

**Korunmanın ispatı.** Yine türetme üzerine tümevarım, adımın hangi kuralla atıldığına bakarak. Bağlam kuralları hipotezden geliyor. İlginç durum E-Beta: $(\texttt{fun}\ (x : T_1) \to e)\ v \to e[x := v]$. Tip türetmesinden $\Gamma, x : T_1 \vdash e : T_2$ ve $\Gamma \vdash v : T_1$. Gereken: $\Gamma \vdash e[x := v] : T_2$.

*Yerine koyma önsavı.* $\Gamma, x : S \vdash e : T$ ve $\Gamma \vdash v : S$ ise $\Gamma \vdash e[x := v] : T$. (İspat: *e*'nin türetmesi üzerine tümevarım; T-Deg durumunda *x*'in her geçişi, tipi *S* olan *v* ile değişiyor; T-Fun durumunda bağlamın sırası değiştirilebildiği için (değiş tokuş önsavı) hipotez uygulanabiliyor.)

Önsav E-Beta ve E-Let'i doğrudan kapatıyor. ∎

Teoremlerin ispatı aslında bir **tutarlılık denetimi**: tip kuralları ile hesaplama kuralları birbirine uyuyor mu? Uymayan bir çift kural yazmak çok kolay; yeni bir dil özelliği eklerken en sık yapılan hata bu. Java'nın tip sistemi 2016'da (Amin ve Tate), Scala'nınki aynı yıl bu tür bir uyumsuzlukla "çürük" (unsound) çıktı: iyi tipli bir program çalışma zamanında `ClassCastException` atıyordu.

## 5. Teoremleri sınamak

İspatı bir araçla (Coq, Lean, Agda) makineye denetletmek mümkün; burada daha ucuz bir şey yapıyoruz: teoremleri **rastgele programlarla** sınıyoruz. Üreteç bir tip seçiyor, sonra o tipte rastgele bir terim kuruyor (tip yönlendirmeli üretim: `int` istendiğinde sayı, toplama, uygulama, `if`, `let`, `fst`... arasından seçiyor, alt terimleri uygun tiplerde üretiyor). Her terimi değer olana kadar küçük adımlarla indiriyor ve her adımda iki teoremi denetliyor: değer olmayan terim adım atabiliyor mu, adımdan sonraki terimin tipi aynı mı?

```c
/* ---- rastgele iyi tipli terimler: ilerleme ve korunma testi (Ders 17.11) ---- */
static unsigned long long tohum = 88172645463325252ULL;
static unsigned rastgele(unsigned n) { tohum ^= tohum << 13; tohum ^= tohum >> 7; tohum ^= tohum << 17; return (unsigned)(tohum % n); }
static Tip *rastgele_tip(int d) {
    unsigned r = rastgele(d > 0 ? 6 : 2);
    if (r < 2) return r ? tint : tbool;
    if (r < 4) return tip_yeni(TOK, rastgele_tip(d - 1), rastgele_tip(d - 1));
    if (r == 4) return tip_yeni(TCARPIM, rastgele_tip(d - 1), rastgele_tip(d - 1));
    return tint;
}
static int ad_sayaci;
static Ifade *uret(Baglam *g, Tip *t, int d) {
    t = coz(t);
    Ifade *e;
    /* baglamda bu tipte degisken varsa bazen onu kullan */
    int uygun = 0;
    for (Baglam *q = g; q; q = q->once) uygun += tip_esit(q->t, t);
    if (uygun && rastgele(3) == 0) {
        int k = rastgele(uygun);
        for (Baglam *q = g; q; q = q->once) if (tip_esit(q->t, t) && k-- == 0) { e = ifade(E_DEG); e->ad = q->ad; return e; }
    }
    unsigned secim = d > 0 ? rastgele(6) : 0;
    if (secim == 1) {                                              /* uygulama: (A -> t) A */
        Tip *A = rastgele_tip(1);
        e = ifade(E_UYG); e->a = uret(g, tip_yeni(TOK, A, t), d - 1); e->b = uret(g, A, d - 1); return e;
    }
    if (secim == 2) {                                              /* if */
        e = ifade(E_EGER); e->a = uret(g, tbool, d - 1); e->b = uret(g, t, d - 1); e->c = uret(g, t, d - 1); return e;
    }
    if (secim == 3) {                                              /* let */
        char ad[16]; snprintf(ad, sizeof ad, "v%d", ad_sayaci++);
        Tip *A = rastgele_tip(1);
        e = ifade(E_LET); e->ad = strdup(ad); e->a = uret(g, A, d - 1); e->b = uret(baglam_ekle(g, e->ad, A), t, d - 1); return e;
    }
    if (secim == 4) {                                              /* fst / snd */
        Tip *B = rastgele_tip(1);
        int ilk = rastgele(2);
        e = ifade(ilk ? E_FST : E_SND);
        e->a = uret(g, ilk ? tip_yeni(TCARPIM, t, B) : tip_yeni(TCARPIM, B, t), d - 1);
        return e;
    }
    switch (t->tur) {                                              /* tipin kendi kurucusu */
    case TINT:
        if (secim == 5) { e = ifade(E_OP); e->op = "+-*"[rastgele(3)]; e->a = uret(g, tint, d - 1); e->b = uret(g, tint, d - 1); return e; }
        e = ifade(E_SAYI); e->n = rastgele(10); return e;
    case TBOOL:
        if (secim == 5) { e = ifade(E_OP); e->op = "<="[rastgele(2)]; e->a = uret(g, tint, d - 1); e->b = uret(g, tint, d - 1); return e; }
        e = ifade(E_MANTIK); e->n = rastgele(2); return e;
    case TOK: {
        char ad[16]; snprintf(ad, sizeof ad, "x%d", ad_sayaci++);
        e = ifade(E_FUN); e->ad = strdup(ad); e->ek = t->a; e->a = uret(baglam_ekle(g, e->ad, t->a), t->b, d > 0 ? d - 1 : 0);
        return e;
    }
    case TCARPIM: e = ifade(E_CIFT); e->a = uret(g, t->a, d > 0 ? d - 1 : 0); e->b = uret(g, t->b, d > 0 ? d - 1 : 0); return e;
    default: e = ifade(E_SAYI); return e;
    }
}
static void ilerleme_korunma(int n) {
    long adim_say = 0, ilerleme_ihlal = 0, korunma_ihlal = 0, en_uzun = 0, boyut_toplam = 0;
    int gosterilen = 0;
    char *en_kisa = NULL, *en_kisa_rapor = NULL;
    for (int i = 0; i < n; i++) {
        Tip *t = rastgele_tip(2);
        Ifade *e = uret(NULL, t, 5);
        if (setjmp(hata_kacis)) { printf("uretec hatasi: %s\n", hata_mesaji); return; }
        Tip *t0 = stlc(NULL, e, 0);
        boyut_toplam += strlen(ifade_metni(e));
        long k = 0;
        for (;;) {
            if (deger_mi(e)) break;
            Ifade *y = adim(e);
            if (!y) {                                              /* ilerleme: iyi tipli ve deger degil => adim atar */
                ilerleme_ihlal++;
                if (gosterilen++ < 2) { printf("ilerleme ihlali: %s : %s takildi\n", ifade_metni(e), tip_metni(t0)); }
                break;
            }
            k++;
            Tip *t1 = NULL;
            if (!setjmp(hata_kacis)) t1 = stlc(NULL, y, 0);
            if (!t1 || !tip_esit(t1, t0)) {                        /* korunma: tip adim boyunca ayni kalir */
                korunma_ihlal++;
                size_t uz = strlen(ifade_metni(e));
                if (!en_kisa || uz < strlen(en_kisa)) {           /* en kisa ornegi sakla */
                    char *s; size_t m; FILE *o = open_memstream(&s, &m);
                    fprintf(o, "korunma ihlali (%s):\n  %s : %s\n  -> %s : %s\n", kural, ifade_metni(e), tip_metni(t0),
                            ifade_metni(y), t1 ? tip_metni(t1) : "tipsiz");
                    fclose(o);
                    en_kisa = ifade_metni(e); en_kisa_rapor = s;
                }
                break;
            }
            e = y;
        }
        adim_say += k;
        if (k > en_uzun) en_uzun = k;
    }
    printf("%d rastgele iyi tipli terim (ortalama %ld karakter), toplam %ld adim (en uzun %ld)\n",
           n, boyut_toplam / n, adim_say, en_uzun);
    printf("ilerleme ihlali: %ld, korunma ihlali: %ld\n", ilerleme_ihlal, korunma_ihlal);
    if (en_kisa_rapor) printf("en kisa ornek, %s", en_kisa_rapor);
}
```

```text
$ ./fun -rastgele=1000
1000 rastgele iyi tipli terim (ortalama 403 karakter), toplam 9190 adim (en uzun 28)
ilerleme ihlali: 0, korunma ihlali: 0
$ ./fun -rastgele=5000
5000 rastgele iyi tipli terim (ortalama 419 karakter), toplam 46952 adim (en uzun 29)
ilerleme ihlali: 0, korunma ihlali: 0
```

Şimdi semantiğe bir hata sokalım: `-bozuk`, E-Fst kuralını `fst (v1, v2) → v2` yapıyor. Tip kuralı değişmedi, hesaplama kuralı değişti; ikisi artık birbirine uymuyor:

```text
$ ./fun -rastgele=1000 -bozuk
1000 rastgele iyi tipli terim (ortalama 403 karakter), toplam 5982 adim (en uzun 27)
ilerleme ihlali: 0, korunma ihlali: 488
en kisa ornek, korunma ihlali (E-FST):
  fst (true, 3) : bool
  -> 3 : int
```

Korunma ihlali bulundu ve en kısa örnek tam istediğimiz kadar açık: `bool` tipli `fst (true, 3)`, `int` tipli `3`'e indi. İlerleme ihlali yok; terimler takılmıyor, yalnızca yanlış tipe dönüşüyor (bir sonraki adımda bu `3`'ü `if`'in koşulu olarak kullanan bir terim takılırdı). Bu yöntemin adı **özellik tabanlı test** (property-based testing; QuickCheck, 2000); PLT Redex gibi araçlar dil tasarımcıları için tam bunu yapıyor. Ders 18.19'da kod üreticilerini aynı yolla sınayacağız.

## 6. Bedel: Turing-tamlığın kaybı

Ders 17.2'deki Ω'yu yazmaya çalışalım: `fun x -> x x`. *x*'e hangi tipi verebiliriz? *x* kendisine uygulandığına göre bir fonksiyon, $T_1 \to T_2$; argümanı da *x*, yani $T_1 = T_1 \to T_2$. Hiçbir sonlu tip bu denklemi sağlamıyor:

```text
$ ./fun -stlc -e "fun (x : int -> int) -> x x"
hata: STLC: arguman tipi uymuyor: int bekleniyordu, x : int -> int
```

Bu bir rastlantı değil: **Güçlü normalleşme teoremi** (Tait, 1967), STLC'de her iyi tipli terimin, hangi sırayla indirgenirse indirgensin, sonlu adımda normal biçime ulaştığını söylüyor. Ω, Y ve genel özyineleme yazılamıyor; STLC Turing-tam değil. Üreteçteki 5000 terimin hepsinin sonlanması da bunun sonucu (en uzunu birkaç on adım).

Gerçek diller bunu geri almak için özyinelemeyi dile ilkel olarak ekliyor. Fun'daki `let rec f (x : T1) : T2 = e1 in e2`, tipi bildirilmiş bir özyineleme:

$$
\frac{\Gamma, f : T_1 \to T_2, x : T_1 \vdash e_1 : T_2 \quad \Gamma, f : T_1 \to T_2 \vdash e_2 : T}{\Gamma \vdash \texttt{let rec}\ f\ (x : T_1) : T_2 = e_1\ \texttt{in}\ e_2 : T}
$$

```text
$ ./fun -stlc -e "let rec f (n:int) : int = if n < 1 then 1 else n * f (n - 1) in f 5"
tip: int
```

Bununla güçlü normalleşme kayboluyor (`let rec f (x:int) : int = f x in f 0` iyi tipli ama sonlanmıyor), ama ilerleme ve korunma hâlâ doğru: iyi tipli bir program ya bir değer üretiyor ya da sonsuza dek çalışıyor; takılmıyor. Ders 17.16'daki Lean bu seçimi tersine yapıyor: genel özyinelemeye izin vermiyor (her özyinelemeli fonksiyonun sonlandığı kanıtlanmalı), çünkü orada tipler önermeler ve sonlanmayan bir "ispat" her şeyi ispatlardı (Ders 17.15).

---

## Alıştırmalar

**1** – `fun (f : int -> bool) -> fun (x : int) -> if f x then x else 0` teriminin tipini ve türetme ağacını yaz. `-turetim` ile karşılaştır.

**2** – Kanonik biçimler önsavının `bool` kısmını ispatla. Fun'a `inl`/`inr` eklenseydi önsava ne eklenirdi?

**3** – T-Eger kuralını "iki kol farklı tipte olabilir, sonucun tipi then kolunun tipidir" diye değiştirsek hangi teorem bozulur? Bir karşı örnek ver.

**4** – `-bozuk` ilerleme ihlali üretmedi. İlerlemeyi bozan ama korunmayı bozmayan bir semantik hata öner.

<details>
<summary>Cevaplar</summary>

**1** – `(int -> bool) -> int -> int`. Kök T-Fun (*f*), altında T-Fun (*x*), altında T-Eger; koşul T-Uyg (`f : int -> bool`, `x : int`), kollar T-Deg ve T-Sayi.

**2** – $\vdash v : \texttt{bool}$ ve *v* bir değer. Değerin biçimleri: sayı (yalnızca `int` alabilir), `fun` (yalnızca ok tipi), çift (yalnızca çarpım tipi), `true`/`false` (`bool`). Geriye yalnızca `true` ve `false` kalıyor. `inl v`/`inr v` eklenince: $\vdash v : T_1 + T_2$ ise *v* ya `inl v'` ya `inr v'`; ve öteki tipler için bu iki biçimin imkânsız olduğu.

**3** – Korunma bozulur: `if false then 1 else true` tipi `int` olur, ama `true`'ya iner (tipi `bool`). Sonra `(if false then 1 else true) + 1` iyi tipli olur ve takılır: ilerleme de dolaylı olarak bozulur.

**4** – Örneğin E-Op'u `3 + 4`'ü indirgemeyecek şekilde değiştirmek (bir kuralı silmek): iyi tipli `3 + 4` değer değil ve adım atamıyor, ilerleme bozuluyor; atılan diğer adımlar tipi koruyor. Kural eksikliği ilerlemeyi, yanlış kural korunmayı bozar.

</details>

---

## Kaynaklar

- Alonzo Church, "A Formulation of the Simple Theory of Types", *Journal of Symbolic Logic* 5(2), 1940.
- Benjamin C. Pierce, *Types and Programming Languages*, MIT Press, 2002, Bölüm 8–9 ve 12 (güçlü normalleşme).
- Andrew K. Wright ve Matthias Felleisen, "A Syntactic Approach to Type Soundness", *Information and Computation* 115(1), 1994.
- William W. Tait, "Intensional Interpretations of Functionals of Finite Type I", *Journal of Symbolic Logic* 32(2), 1967.
- Nada Amin ve Ross Tate, "Java and Scala's Type Systems are Unsound", *OOPSLA* 2016.
- Koen Claessen ve John Hughes, "QuickCheck: A Lightweight Tool for Random Testing of Haskell Programs", *ICFP* 2000.

**Sıradaki ders:** Tip çıkarımı. Tipleri yazmadan bulmak: tip değişkenleri, birleştirme ve meydana çıkma denetimi; Hindley–Milner sistemi, let-çokbiçimliliği, genelleştirme ve örnekleme; Algoritma W ve birleştirmenin C'de union-find ile yazılışı.
