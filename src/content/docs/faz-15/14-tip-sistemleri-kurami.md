---
title: "15.14 Tip sistemleri kuramı"
description: "Bir tip denetleyicisinin matematiksel tanımı: tip yargıları (Γ ⊢ e : T), çıkarım kuralları ve kesir çizgisi notasyonu, türetme ağaçları; Pierce'in tipli aritmetik ifadeler dili, yedi tip kuralı ve küçük adımlı değerlendirme kuralları; tip güvenliği = ilerleme + korunma ve kanıtlarının yapısı; kuralları birebir C'ye çeviren bir denetleyici ve değerlendirici: derinliği en fazla 2 olan 59 439 terimin hepsinde 1624 iyi tipli terimin hiçbiri takılmıyor ve tipini değiştirmiyor, kötü tipli 57 815 terimin 45 369'u takılıyor, 12 446'sı ise yine de bir değere ulaşıyor; tip sistemlerinin neden sağlam ama tutucu olduğu, ve C'nin neden tip güvenli olmadığı."
---

Ders 15.13'te her adı bildirimine bağladık. Sıradaki adım her ifadenin **tipini** bulmak ve tiplerin uyuşmadığı yerleri reddetmek. Bunu yazmadan önce, bir tip sisteminin **ne olduğunu** kesin olarak tanımlamak istiyoruz. Programlama dilleri kuramı bunun için küçük, kâğıt üstünde okunabilen bir notasyon geliştirdi; bu notasyon dil standartlarında, makalelerde ve Faz 17'de sıkça karşımıza çıkacak. Bu derste onu öğrenip, bir oyuncak dil üzerinde kuralları birebir C'ye çeviriyoruz, ve bir tip sisteminin en önemli özelliğini, **tip güvenliğini**, bütün küçük programlar üzerinde sınıyoruz.

---

## 1. Yargılar ve kurallar

Bir **tip yargısı**:

$$\Gamma \vdash e : T$$

"$\Gamma$ ortamında $e$ ifadesinin tipi $T$'dir" diye okunuyor. $\Gamma$ (gama), değişkenlerin tiplerini tutan **tip ortamı**: Ders 15.13'teki sembol tablosunun matematiksel hali. Değişkeni olmayan bir dilde $\Gamma$ boş, ve yargı kısaca $\vdash e : T$.

Bir **çıkarım kuralı**, yargılardan yargı çıkarıyor. Kesir çizgisinin üstü **öncüller** (premises), altı **sonuç** (conclusion):

$$\frac{\Gamma \vdash e_1 : \texttt{int} \qquad \Gamma \vdash e_2 : \texttt{int}}{\Gamma \vdash e_1 + e_2 : \texttt{int}}\ \text{(T-Topla)}$$

"$e_1$ ve $e_2$'nin tipi `int` ise, $e_1 + e_2$'nin tipi de `int`'tir." Öncülü olmayan kurallar **aksiyom**: $\vdash 0 : \texttt{int}$. Değişken kuralı ortama bakıyor:

$$\frac{x : T \in \Gamma}{\Gamma \vdash x : T}\ \text{(T-Değişken)}$$

Bir yargının kanıtı bir **türetme ağacı**: kökte yargının kendisi, her düğümde bir kural, yapraklarda aksiyomlar. Bir ifadenin tipi, ancak ve ancak ona bir türetme ağacı kurulabiliyorsa vardır. Tip **denetleyicisi**, bu ağacı aşağıdan yukarı kuran program.

Bu notasyonun gücü **kompozisyonel** olması: bir ifadenin tipi, yalnızca alt ifadelerinin tiplerine ve hangi kuralın uygulandığına bağlı. Ders 15.8'deki AST'nin her düğüm türü için bir kural; tip denetleyicisi, ağacın her düğümünde o düğümün kuralını uygulayan özyinelemeli bir fonksiyon.

---

## 2. Bir oyuncak dil

Pierce'in *Types and Programming Languages* kitabının 8. bölümündeki dil: iki tip (`Bool`, `Nat`), ve yedi terim biçimi.

$$t ::= \texttt{true} \mid \texttt{false} \mid \texttt{if}\ t\ \texttt{then}\ t\ \texttt{else}\ t \mid 0 \mid \texttt{succ}\ t \mid \texttt{pred}\ t \mid \texttt{iszero}\ t$$

**Tip kuralları:**

$$\vdash \texttt{true} : \texttt{Bool} \qquad \vdash \texttt{false} : \texttt{Bool} \qquad \vdash 0 : \texttt{Nat}$$

$$\frac{\vdash t_1 : \texttt{Bool} \quad \vdash t_2 : T \quad \vdash t_3 : T}{\vdash \texttt{if}\ t_1\ \texttt{then}\ t_2\ \texttt{else}\ t_3 : T}\ \text{(T-If)}$$

$$\frac{\vdash t : \texttt{Nat}}{\vdash \texttt{succ}\ t : \texttt{Nat}} \qquad \frac{\vdash t : \texttt{Nat}}{\vdash \texttt{pred}\ t : \texttt{Nat}} \qquad \frac{\vdash t : \texttt{Nat}}{\vdash \texttt{iszero}\ t : \texttt{Bool}}$$

**T-If**'teki $T$ bir **tip değişkeni**: iki dalın tipi aynı olmalı, ama ne olduğu önemli değil.

**Değerlendirme kuralları** ise ifadenin nasıl **çalıştığını** tanımlıyor. Bunlar da çıkarım kuralları, ama yargı türü farklı: $t \to t'$, "$t$ bir adımda $t'$'ye dönüşür" (küçük adımlı işlemsel anlambilim, Faz 17).

$$\texttt{if true then}\ t_2\ \texttt{else}\ t_3 \to t_2 \qquad \texttt{pred}\ (\texttt{succ}\ n) \to n \qquad \texttt{iszero}\ 0 \to \texttt{true}$$

$$\frac{t_1 \to t_1'}{\texttt{if}\ t_1\ \texttt{then}\ t_2\ \texttt{else}\ t_3 \to \texttt{if}\ t_1'\ \texttt{then}\ t_2\ \texttt{else}\ t_3}\ \text{(E-If)}$$

**Değerler**, adım atmayan ve **sonuç** sayılan terimler: `true`, `false`, ve sayısal değerler (`0`, `succ 0`, `succ (succ 0)`, ...). Bir terim değer değilse ama hiçbir kural uygulanmıyorsa **takılmış** (stuck) demektir: `succ true`, `if 0 then true else false`. Takılmış bir terim, bir çalışma hatasının matematiksel modeli: "tanımsız davranış".

---

## 3. Kurallardan programa

```c
/* tipler.c: Pierce'in (TAPL, Bolum 8) tipli aritmetik ifadeler dili. Tip yargilari, cikarim kurallari,
   kucuk adimli degerlendirme, ve tip guvenliginin (ilerleme + korunma) butun kucuk terimler uzerinde denetimi. */
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ---- terimler ---- */
typedef enum { DOGRU, YANLIS, EGER, SIFIR, ARDIL, ONCEKI, SIFIR_MI } Tur;
typedef struct Terim { Tur tur; struct Terim *a, *b, *c; } Terim;
typedef enum { HATALI, BOOL, NAT } Tip;
static const char *TIP_ADI[] = { "(tipsiz)", "Bool", "Nat" };

static Terim *t(Tur tur, Terim *a, Terim *b, Terim *c) {
    Terim *x = malloc(sizeof *x);
    *x = (Terim){ tur, a, b, c };
    return x;
}

static void yaz(Terim *x, char *s) {           /* s'nin sonuna ekler */
    switch (x->tur) {
    case DOGRU: strcat(s, "true"); break;
    case YANLIS: strcat(s, "false"); break;
    case SIFIR: strcat(s, "0"); break;
    case EGER: strcat(s, "if "); yaz(x->a, s); strcat(s, " then "); yaz(x->b, s); strcat(s, " else "); yaz(x->c, s); break;
    case ARDIL: case ONCEKI: case SIFIR_MI:
        strcat(s, x->tur == ARDIL ? "succ " : x->tur == ONCEKI ? "pred " : "iszero ");
        if (x->a->tur == EGER || x->a->tur >= ARDIL) { strcat(s, "("); yaz(x->a, s); strcat(s, ")"); } else yaz(x->a, s);
        break;
    }
}
static const char *metin(Terim *x) { static char s[8][512]; static int i; i = (i + 1) % 8; s[i][0] = 0; yaz(x, s[i]); return s[i]; }

/* ---- tip denetimi: her cikarim kurali bir durum ----
     T-True: ⊢ true : Bool      T-Zero: ⊢ 0 : Nat
     T-If:   ⊢ t1 : Bool   ⊢ t2 : T   ⊢ t3 : T   /   ⊢ if t1 then t2 else t3 : T
     T-Succ: ⊢ t : Nat / ⊢ succ t : Nat     T-Pred: ⊢ t : Nat / ⊢ pred t : Nat
     T-IsZero: ⊢ t : Nat / ⊢ iszero t : Bool */
static Tip tip(Terim *x) {
    switch (x->tur) {
    case DOGRU: case YANLIS: return BOOL;
    case SIFIR: return NAT;
    case EGER: {
        Tip k = tip(x->a), a = tip(x->b), b = tip(x->c);
        return k == BOOL && a != HATALI && a == b ? a : HATALI;
    }
    case ARDIL: case ONCEKI: return tip(x->a) == NAT ? NAT : HATALI;
    case SIFIR_MI: return tip(x->a) == NAT ? BOOL : HATALI;
    }
    return HATALI;
}

/* tip turetmesini agac olarak yaz (en ustte sonuc, altinda oncullleri) */
static void turetme(Terim *x, int d) {
    static const char *KURAL[] = { "T-True", "T-False", "T-If", "T-Zero", "T-Succ", "T-Pred", "T-IsZero" };
    printf("%*s⊢ %s : %s   (%s)\n", d * 4, "", metin(x), TIP_ADI[tip(x)], KURAL[x->tur]);
    if (x->a) turetme(x->a, d + 1);
    if (x->b) turetme(x->b, d + 1);
    if (x->c) turetme(x->c, d + 1);
}

/* ---- degerler ve kucuk adimli degerlendirme (E-IfTrue, E-Succ, E-PredZero, ...) ---- */
static bool sayisal(Terim *x) { return x->tur == SIFIR || (x->tur == ARDIL && sayisal(x->a)); }
static bool deger_mi(Terim *x) { return x->tur == DOGRU || x->tur == YANLIS || sayisal(x); }

static Terim *adim(Terim *x) {                  /* bir adim; adim atilamiyorsa NULL */
    Terim *y;
    switch (x->tur) {
    case EGER:
        if (x->a->tur == DOGRU) return x->b;                       /* E-IfTrue */
        if (x->a->tur == YANLIS) return x->c;                      /* E-IfFalse */
        return (y = adim(x->a)) ? t(EGER, y, x->b, x->c) : NULL;   /* E-If */
    case ARDIL: return (y = adim(x->a)) ? t(ARDIL, y, NULL, NULL) : NULL;
    case ONCEKI:
        if (x->a->tur == SIFIR) return x->a;                       /* E-PredZero */
        if (x->a->tur == ARDIL && sayisal(x->a->a)) return x->a->a; /* E-PredSucc */
        return (y = adim(x->a)) ? t(ONCEKI, y, NULL, NULL) : NULL;
    case SIFIR_MI:
        if (x->a->tur == SIFIR) return t(DOGRU, NULL, NULL, NULL);
        if (x->a->tur == ARDIL && sayisal(x->a->a)) return t(YANLIS, NULL, NULL, NULL);
        return (y = adim(x->a)) ? t(SIFIR_MI, y, NULL, NULL) : NULL;
    default: return NULL;                                          /* degerler adim atmaz */
    }
}

static Terim *degerlendir(Terim *x, bool iz) {
    if (iz) printf("    %s\n", metin(x));
    for (Terim *y; (y = adim(x)); x = y) if (iz) printf("--> %s\n", metin(y));
    return x;
}

/* ---- derinligi en fazla d olan butun terimler ---- */
static Terim **terimler[4]; static int sayi[4];
static void uret(int d) {
    int kap = 1 << 22, n = 0;
    Terim **l = malloc(sizeof(Terim *) * kap);
    l[n++] = t(DOGRU, 0, 0, 0); l[n++] = t(YANLIS, 0, 0, 0); l[n++] = t(SIFIR, 0, 0, 0);
    if (d > 0) {
        Terim **o = terimler[d - 1]; int on = sayi[d - 1];
        for (int i = 0; i < on; i++) { l[n++] = t(ARDIL, o[i], 0, 0); l[n++] = t(ONCEKI, o[i], 0, 0); l[n++] = t(SIFIR_MI, o[i], 0, 0); }
        for (int i = 0; i < on; i++) for (int j = 0; j < on; j++) for (int k = 0; k < on && n < kap; k++) l[n++] = t(EGER, o[i], o[j], o[k]);
    }
    terimler[d] = l; sayi[d] = n;
}

int main(void) {
    Terim *z = t(SIFIR, 0, 0, 0), *dg = t(DOGRU, 0, 0, 0);
    Terim *ornek = t(EGER, t(SIFIR_MI, t(ONCEKI, t(ARDIL, z, 0, 0), 0, 0), 0, 0), t(ARDIL, z, 0, 0), z);
    printf("Turetme:\n");
    turetme(ornek, 0);
    printf("\nDegerlendirme:\n");
    degerlendir(ornek, true);
    Terim *kotu = t(ARDIL, t(EGER, dg, dg, z), 0, 0);
    printf("\n%s : %s\n", metin(kotu), TIP_ADI[tip(kotu)]);
    Terim *s = degerlendir(kotu, true);
    printf("takildi: %s bir deger degil ama adim atamiyor\n\n", metin(s));

    for (int d = 0; d <= 2; d++) uret(d);
    int iyi = 0, ilerleme = 0, korunma = 0, takilan_kotu = 0, kotu_say = 0;
    for (int i = 0; i < sayi[2]; i++) {
        Terim *x = terimler[2][i];
        Tip T = tip(x);
        if (T == HATALI) {
            kotu_say++;
            Terim *son = degerlendir(x, false);
            if (!deger_mi(son)) takilan_kotu++;
            continue;
        }
        iyi++;
        /* ilerleme: iyi tipli bir terim ya bir degerdir ya da bir adim atabilir */
        Terim *y = adim(x);
        if (!deger_mi(x) && !y) ilerleme++;
        /* korunma: x : T ve x --> y ise y : T */
        if (y && tip(y) != T) korunma++;
        /* butun degerlendirme boyunca ikisi de gecerli kalmali */
        for (Terim *u = y; u; u = adim(u)) { if (tip(u) != T) korunma++; if (!deger_mi(u) && !adim(u)) ilerleme++; }
    }
    printf("derinligi <= 2 olan %d terim: %d iyi tipli, %d kotu tipli\n", sayi[2], iyi, kotu_say);
    printf("iyi tiplilerde ilerleme ihlali: %d, korunma ihlali: %d\n", ilerleme, korunma);
    printf("kotu tiplilerden takilip kalan: %d (geri kalan %d tanesi yine de bir degere ulasiyor)\n", takilan_kotu, kotu_say - takilan_kotu);
}
```

`tip` fonksiyonu tip kurallarının, `adim` fonksiyonu değerlendirme kurallarının birebir çevirisi. Her `case` bir kural; öncüller özyinelemeli çağrılar, sonuç dönüş değeri. Çıktının ilk kısmı, bir terim için kurulan türetme ağacı (kök en üstte, öncüller girintili) ve değerlendirmenin adımları:

```
$ ./tipler
Turetme:
⊢ if iszero (pred (succ 0)) then succ 0 else 0 : Nat   (T-If)
    ⊢ iszero (pred (succ 0)) : Bool   (T-IsZero)
        ⊢ pred (succ 0) : Nat   (T-Pred)
            ⊢ succ 0 : Nat   (T-Succ)
                ⊢ 0 : Nat   (T-Zero)
    ⊢ succ 0 : Nat   (T-Succ)
        ⊢ 0 : Nat   (T-Zero)
    ⊢ 0 : Nat   (T-Zero)

Degerlendirme:
    if iszero (pred (succ 0)) then succ 0 else 0
--> if iszero 0 then succ 0 else 0
--> if true then succ 0 else 0
--> succ 0

succ (if true then true else 0) : (tipsiz)
    succ (if true then true else 0)
--> succ true
takildi: succ true bir deger degil ama adim atamiyor

derinligi <= 2 olan 59439 terim: 1624 iyi tipli, 57815 kotu tipli
iyi tiplilerde ilerleme ihlali: 0, korunma ihlali: 0
kotu tiplilerden takilip kalan: 45369 (geri kalan 12446 tanesi yine de bir degere ulasiyor)
```

`succ (if true then true else 0)` tip denetiminden geçmiyor: `T-If`, iki dalın tipinin aynı olmasını istiyor. Denetimi atlayıp çalıştırınca iki adımda `succ true`'ya varıyor ve **takılıyor**: `succ`'un argümanı bir sayı olmalıydı. Tip denetiminin amacı tam olarak bunu önlemek.

---

## 4. Tip güvenliği

Bir tip sistemi **güvenli** (sound) ise, iyi tipli bir program asla takılmaz. Robin Milner'ın sloganıyla: "iyi tiplenmiş programlar yanlış gidemez" (well-typed programs cannot go wrong). Bu özellik genellikle iki teoreme ayrılıyor (Wright ve Felleisen, 1994):

- **İlerleme** (progress): iyi tipli bir terim ya bir değerdir ya da bir adım atabilir. Yani takılmış değildir.
- **Korunma** (preservation): $\vdash t : T$ ve $t \to t'$ ise $\vdash t' : T$. Bir adım, tipi korur.

İkisi birlikte, tümevarımla, iyi tipli bir terimin **bütün** değerlendirme boyunca hiç takılmayacağını söylüyor: her adımda hâlâ iyi tipli (korunma), dolayısıyla hâlâ ya değer ya da ilerleyebilir (ilerleme).

İki teoremin kanıtı da türetme ağacının yapısı üzerinde tümevarımla yapılıyor: her tip kuralı için bir durum. Örneğin ilerlemenin `T-If` durumu: $\vdash t_1 : \texttt{Bool}$. Tümevarım varsayımına göre $t_1$ ya bir değerdir ya da adım atabilir. Değerse, `Bool` tipinde olduğu için `true` ya da `false`'tur ("kanonik biçimler" önsavı), ve `E-IfTrue` ya da `E-IfFalse` uygulanır. Adım atabiliyorsa, `E-If` uygulanır. Her iki durumda `if` adım atabilir.

Kâğıt üstündeki bu kanıtın yerine, programın son kısmı teoremleri **sınıyor**: derinliği en fazla 2 olan bütün terimleri (59 439 tane) üretip, her iyi tipli terimi sonuna kadar değerlendiriyor ve her adımda iki özelliği denetliyor:

- 1624 iyi tipli terimde **0** ilerleme ihlali, **0** korunma ihlali.
- 57 815 kötü tipli terimin 45 369'u değerlendirilirken takılıyor.

Bir sınama bir kanıt değil (Ders 14.11), ama bir kuraldaki yazım hatası, örneğin `T-If`'teki "iki dal aynı tipte" koşulunu unutmak, bu sınamada hemen binlerce ihlal olarak görünür. Faz 17'de aynı teoremleri Lean ile **kanıtlayacağız**.

### Sağlam ama tutucu

Sayıların son satırı ilginç: 12 446 kötü tipli terim, takılmadan bir **değere** ulaşıyor. `if true then 0 else false` bunlardan biri: `0`'a değerlendiriliyor, hiçbir şey yanlış gitmiyor, ama tip denetleyicisi onu reddediyor, çünkü iki dalın tipi farklı. Tip denetleyicisi programı çalıştırmadan karar veriyor ve hangi dalın alınacağını bilmiyor.

Bu, Ders 14.11'deki Rice teoreminin bir başka yüzü: "bu program takılır mı?" karar verilemez bir soru, dolayısıyla her tip sistemi ya bazı kötü programları **kabul eder** (sağlam değildir) ya da bazı iyi programları **reddeder** (tutucudur). Güvenli tip sistemleri ikincisini seçiyor. Tip sistemi tasarımının bir sanat olmasının nedeni bu: kuralları, gerçekte doğru çalışan programların olabildiğince azını reddedecek şekilde **zenginleştirmek** (çok biçimlilik, Ders 15.18; alt tipler; bağımlı tipler).

### C tip güvenli mi?

Hayır. C'nin tip sistemi programları sınıflandırıyor ve birçok hatayı yakalıyor, ama ilerleme teoremi C için geçerli değil: iyi tipli bir C programı tanımsız davranışa (C'deki "takılma") düşebilir. `int a[3]; a[5] = 1;` iyi tipli. `int *p = (int *)12345; *p = 0;` bir cast ile iyi tipli. Başlatılmamış bir değişkeni okumak, serbest bırakılmış belleği kullanmak, işaretli taşma: hepsi iyi tipli. Java, Rust (güvenli alt kümesi), Haskell ve OCaml güvenli dillerin örnekleri. Onların tip sistemleri, C'nin çalışma anında bırakıp gittiği sorunları ya derleme anında reddediyor (Rust'ın ödünç denetleyicisi) ya da çalışma anında **tanımlı** bir hataya çeviriyor (Java'nın `ArrayIndexOutOfBoundsException`'ı).

MiniC'nin tip sistemi, C'ninki gibi, güvenli değil. Ders 15.15'te kurallarını yazarken amacımız güvenlik değil, **C ile aynı** programları kabul edip aynı anlamı vermek olacak.

---

## Alıştırmalar

**1** – `if iszero 0 then succ 0 else pred 0` için türetme ağacını elle çiz, sonra `tipler.c`'deki `ornek` terimini bununla değiştirip programın çıktısıyla karşılaştır.

**2** – `T-If` kuralını "iki dalın tipi aynı olmalı" koşulu olmadan yaz (`tip()`'teki `a == b` denetimini kaldır, sonuç olarak `then` dalının tipini döndür). Program kaç korunma ihlali buluyor? Bir örneğini bul ve neden ihlal olduğunu açıkla.

**3** – Dile değişkenler ve `let x = t1 in t2` ekle. Tip kuralı:
$$\frac{\Gamma \vdash t_1 : T_1 \qquad \Gamma, x : T_1 \vdash t_2 : T_2}{\Gamma \vdash \texttt{let}\ x = t_1\ \texttt{in}\ t_2 : T_2}$$
$\Gamma, x : T_1$ ne anlama geliyor? Bu kuralın Ders 15.13'teki sembol tablosundaki karşılığı ne?

**4** – Bir tip sisteminin "sağlam" olması ile "tam" (complete: doğru çalışan her programı kabul eden) olmasının ikisini birden neden sağlayamayacağını Ders 14.11'deki Rice teoremine dayanarak açıkla. Python gibi dinamik tipli diller bu ikilemin neresinde?

<details>
<summary>Cevaplar</summary>

**1** – Kök: $\vdash \texttt{if iszero 0 then succ 0 else pred 0} : \texttt{Nat}$ (T-If). Üç öncül: $\vdash \texttt{iszero 0} : \texttt{Bool}$ (T-IsZero, altında T-Zero), $\vdash \texttt{succ 0} : \texttt{Nat}$ (T-Succ, altında T-Zero), $\vdash \texttt{pred 0} : \texttt{Nat}$ (T-Pred, altında T-Zero). Değerlendirme: `iszero 0` → `true`, sonra `E-IfTrue` ile `succ 0`.

**2** – Koşulsuz T-If, `if true then 0 else false`'a `Nat` diyor, ama `if false then 0 else false` da `Nat` oluyor ve bir adımda `false`'a (tipi `Bool`) dönüşüyor: tip değişti, korunma ihlali. Program, "iyi tipli" sayılan terim sayısını 1624'ten 14 070'e çıkarıyor, ve bunlarda 10 590 korunma ve 4038 ilerleme ihlali buluyor. İlerleme ihlalleri iç içe kullanımlarda ortaya çıkıyor: `succ (if false then 0 else false)` "iyi tipli" sayılıyor ama `succ false`'a varıp takılıyor.

**3** – $\Gamma, x : T_1$, "$\Gamma$'ya $x : T_1$ bağlamasını eklenmiş hali; $\Gamma$'da zaten bir $x$ varsa yenisi onu gölgeler". Bu tam olarak Ders 15.13'teki `kapsam_ac` ve `bildir`: $t_2$'yi analiz etmeden önce yeni bir kapsam açılıp $x$ bildiriliyor, $t_2$ bittikten sonra kapsam kapanıyor ($\Gamma$ eski haline dönüyor).

**4** – "Bu program takılır mı?" bir programın davranışıyla ilgili önemsiz olmayan bir özellik, dolayısıyla Rice teoremine göre karar verilemez. Hem sağlam hem tam bir tip denetleyicisi, her programda duran bir karar verici olarak tam olarak bu soruyu cevaplardı. Dinamik tipli diller derleme anında hiçbir programı reddetmiyor (bu anlamda "tam"), ve tip hatalarını çalışma anında **tanımlı** bir hataya (`TypeError`) çeviriyor. Bu güvenli, çünkü hiçbir program tanımsız davranışa düşmüyor. Ama hatayı ancak o satır çalışınca buluyor, belki programın ilk testinde, belki üç yıl sonra.

</details>

---

## Kaynaklar

- Benjamin C. Pierce, *Types and Programming Languages*, MIT Press, 2002, Bölüm 1–11 (özellikle 8: "Typed Arithmetic Expressions").
- Robin Milner, "A Theory of Type Polymorphism in Programming", *Journal of Computer and System Sciences*, 17(3), 1978.
- Andrew K. Wright ve Matthias Felleisen, "A Syntactic Approach to Type Soundness", *Information and Computation*, 115(1), 1994.
- Robert Harper, *Practical Foundations for Programming Languages* (2. baskı), Cambridge, 2016, Bölüm 4–5.
- Luca Cardelli, "Type Systems", *CRC Handbook of Computer Science and Engineering*, 1997.

**Sıradaki ders:** Tip denetimi. MiniC'nin tip kuralları, ve Ders 3'teki tamsayı yükseltme ile olağan aritmetik dönüşüm kurallarının denetleyiciye kodlanması.
