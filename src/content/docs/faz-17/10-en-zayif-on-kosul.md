---
title: "17.10 En zayıf ön koşul"
description: "Dijkstra'nın wp hesabı: bir son koşulu garanti eden en zayıf ön koşul ve Hoare üçlüleriyle ilişkisi; atama, sıra, koşul için wp kuralları; döngülerin wp'sinin hesaplanamaması ve değişmezlerle doğrulama koşulları; ifadelerin tanımlı olma koşulları (sıfıra bölme, kısa devre); programdan formül üreten bir VC üreteci, sadeleştirme ve SMT-LIB çıktısı; Z3 ile ispat ve karşı örnekler; zayıf bir değişmezin karşı örneği; ardışık if'lerde formül patlaması."
---

Ders 17.9'da bir ispat taslağını elle yazdık: her atamanın önündeki koşulu, sondaki koşuldan başlayıp atama aksiyomuyla geriye doğru hesapladık. Bu hesap tamamen mekanikti; yaratıcı kısım yalnızca döngü değişmezini bulmaktı. Edsger Dijkstra 1975'te bu mekanik kısmı bir **hesap** (calculus) olarak tanımladı: her komut, bir son koşulu bir ön koşula dönüştüren bir fonksiyon. Bu dersin aracı bu fonksiyonu C'de uyguluyor; çıktısı mantık formülleri ve formüller Z3'e ispatlatılıyor.

Araç bir **kod üreticisi**: Kucuk programını girdi olarak alıp başka bir dilde (birinci dereceden mantık, sonra SMT-LIB) bir program üretiyor. Doğruluğu da bu fazın konusu: üretilen formül geçerliyse, Ders 17.9'daki sağlamlık teoremine göre program sözleşmesine uyuyor.

---

## 1. En zayıf ön koşul

*S* ve *Q* verildiğinde, $\{P\}\ S\ \{Q\}$'yu geçerli yapan birçok *P* var: `false` her zaman çalışır (hiçbir durum onu sağlamıyor), daha güçlü ön koşullar daha az durumu kapsıyor. Bunların en **zayıfı**, yani en çok durumu kabul edeni:

$$
\mathrm{wp}(S, Q) = \text{"S çalıştırıldığında sonlanıp Q'yu sağlayacağı durumların kümesi"}
$$

Bir formül, sağladığı durumların kümesiyle özdeş düşünülürse "en zayıf" = "en büyük küme". Hoare üçlüleriyle ilişki tek satır:

$$
\{P\}\ S\ \{Q\} \text{ geçerli} \iff P \Rightarrow \mathrm{wp}(S, Q)
$$

Yani bir sözleşmeyi ispatlamak, wp'yi hesaplayıp tek bir mantık önermesini ispatlamaya indirgeniyor. (Dijkstra'nın wp'si tam doğruluk içindi, sonlanmayı da istiyor; sonlanmayı istemeyen kardeşi **wlp**, "weakest liberal precondition". Aşağıdaki döngü kuralı değişmez kullandığı için kısmi doğruluğu, yani wlp'yi ispatlıyor; adını kısaca wp bırakıyoruz.)

Kurallar, Hoare kurallarının geriye doğru okunuşu:

$$
\begin{aligned}
\mathrm{wp}(\texttt{skip}, Q) &= Q \\
\mathrm{wp}(x = e, Q) &= Q[x := e] \\
\mathrm{wp}(S_1; S_2, Q) &= \mathrm{wp}(S_1, \mathrm{wp}(S_2, Q)) \\
\mathrm{wp}(\texttt{if}\ (b)\ S_1\ \texttt{else}\ S_2, Q) &= (b \Rightarrow \mathrm{wp}(S_1, Q)) \wedge (\neg b \Rightarrow \mathrm{wp}(S_2, Q)) \\
\mathrm{wp}(\texttt{assert}\ e, Q) &= e \wedge Q
\end{aligned}
$$

Sıra kuralında Ders 17.9'daki "ara koşul *R*"yi bulmak gerekmiyor: *R* = wp(*S*₂, *Q*). Her şey sondan başa doğru, programın yapısı üzerinde bir özyineleme. Ders 17.8'deki gösterimsel semantikle benzerliğe dikkat: orada bir komutun anlamı durumları ileriye taşıyan bir fonksiyondu, burada koşulları geriye taşıyan bir fonksiyon (**yüklem dönüştürücü**, predicate transformer).

## 2. Döngüler ve doğrulama koşulları

`while`'ın wp'si de bir sabit nokta: $W = (b \Rightarrow \mathrm{wp}(S, W)) \wedge (\neg b \Rightarrow Q)$. Kleene yinelemesi $W_0 = \texttt{false}$, $W_{k+1} = \ldots$ "en fazla *k* turda bitip *Q*'yu sağlayan durumlar" anlamına geliyor ve genel olarak sonlu adımda durmuyor. Hesaplanabilir olması için kullanıcıdan bir değişmez *I* isteniyor ve döngünün yerine üç bağımsız önerme konuyor:

1. **Giriş:** döngüye girerken *I* doğru: wp(döngü, *Q*) = *I* alınıyor, böylece bu koşul döngüden önceki koda yayılıyor.
2. **Korunma:** $I \wedge b \Rightarrow \mathrm{wp}(S, I)$, bütün değişkenler üzerinde.
3. **Çıkış:** $I \wedge \neg b \Rightarrow Q$, bütün değişkenler üzerinde.

2 ve 3 döngünün nerede olduğundan bağımsız: hiçbir değişkenin değeri bilinmiyor, "her durum için" doğru olmalılar. Bunlara **doğrulama koşulları** (verification conditions, VC) deniyor; programın doğruluğu, VC'lerin hepsinin geçerli olmasına indirgeniyor.

## 3. İfadeler de hata verebilir

Kucuk'ta bir ifade takılabiliyor: `x / y` sıfıra bölme (Ders 17.6). Atama kuralını şöyle yazmak bunu gözden kaçırır:

$$
\mathrm{wp}(\texttt{ort = toplam / adet}, Q) = Q[\texttt{ort} := \texttt{toplam / adet}]
$$

Doğrusu, *e*'nin tanımlı olmasını da istemek: $\mathrm{wp}(x = e, Q) = \mathrm{tanimli}(e) \wedge Q[x := e]$, burada tanımlılık koşulu ifadenin yapısı üzerinde:

$$
\mathrm{tanimli}(e_1 / e_2) = \mathrm{tanimli}(e_1) \wedge \mathrm{tanimli}(e_2) \wedge e_2 \ne 0
\qquad
\mathrm{tanimli}(e_1 \mathbin{\&\&} e_2) = \mathrm{tanimli}(e_1) \wedge (e_1 \Rightarrow \mathrm{tanimli}(e_2))
$$

İkinci kural kısa devreyi yansıtıyor: `adet != 0 && toplam / adet > 100` güvenli, çünkü bölme yalnızca `adet != 0` doğruyken hesaplanıyor. Bu, Ders 17.6'daki E-Ve kurallarının mantıktaki gölgesi.

## 4. VC üreteci

```c
/* ---- yerine koyma: e[x := r]  (ifadelerde baglayici yok, yakalama olmaz) ---- */
static Ifade *yerine(Ifade *e, int x, Ifade *r) {
    switch (e->tur) {
    case I_DEG: return e->d == x ? r : e;
    case I_TEKLI: { Ifade *a = yerine(e->sol, x, r); return a == e->sol ? e : tekli(e->op, a); }
    case I_IKILI: {
        Ifade *a = yerine(e->sol, x, r), *b = yerine(e->sag, x, r);
        return a == e->sol && b == e->sag ? e : ikili(e->op, a, b);
    }
    default: return e;
    }
}
```

Kucuk'un ifadelerinde değişken bağlayan bir yapı (∀, λ) olmadığı için yerine koyma Ders 17.2'deki tuzağa düşmüyor; düz bir ağaç kopyası yeterli.

```c
/* ---- tanimli(e): e hesaplanirken sifira bolme olmaz (kisa devreye uygun) ---- */
static Ifade *tanimli(Ifade *e) {
    switch (e->tur) {
    case I_TEKLI: return tanimli(e->sol);
    case I_IKILI: break;
    default: return mantik(1);
    }
    Ifade *a = tanimli(e->sol), *b = tanimli(e->sag);
    switch (e->op) {
    case OP_VE: case OP_ISE: return ve(a, ise(e->sol, b));
    case OP_VEYA: return ve(a, ise(degil(e->sol), b));
    case '/': case '%': return ve(ve(a, b), ikili(OP_FARK, e->sag, sayi(0)));
    default: return ve(a, b);
    }
}
```

```c
/* ---- wp(S, Q) ve donguler icin yan kosullar ---- */
typedef struct { char ad[96]; Ifade *f; } VC;
static VC vcler[256];
static int vc_sayisi;
static void vc_ekle(const char *ad, int satir, Ifade *f) {
    f = sade(f);
    if (vc_sayisi == 256 || dogru(f)) return;            /* sadelesince 'true' kalan VC yazilmaz */
    snprintf(vcler[vc_sayisi].ad, sizeof vcler[0].ad, "%s (satir %d)", ad, satir);
    vcler[vc_sayisi++].f = f;
}

static Ifade *wp(const Komut *k, Ifade *Q) {
    switch (k->tur) {
    case K_ATLA: return Q;                                                /* wp(skip, Q) = Q */
    case K_ATAMA: return ve(tanimli(k->e), yerine(Q, k->d, k->e));        /* wp(x = e, Q) = Q[x := e] */
    case K_SIRA: return wp(k->k1, wp(k->k2, Q));                          /* wp(S1; S2, Q) = wp(S1, wp(S2, Q)) */
    case K_EGER:                                                          /* (b ==> wp(S1,Q)) && (!b ==> wp(S2,Q)) */
        return ve(tanimli(k->e), ve(ise(k->e, wp(k->k1, Q)), ise(degil(k->e), wp(k->k2, Q))));
    case K_DOGRULA: return ve(tanimli(k->e), ve(k->e, Q));
    case K_IKEN: {
        Ifade *I = k->degismez;
        if (!I) { printf("uyari: satir %d'deki dongunun degismezi yok, 'true' alindi\n", k->satir); I = mantik(1); }
        vc_ekle("degismez korunur", k->satir, ise(ve(I, k->e), wp(k->k1, I)));   /* {I && b} S {I} */
        vc_ekle("cikista son kosul", k->satir, ise(ve(I, degil(k->e)), Q));     /* I && !b ==> Q */
        vc_ekle("kosul tanimli", k->satir, ise(I, tanimli(k->e)));
        return I;                                                         /* girerken I dogru olmali */
    }
    }
    return Q;
}
```

`wp` Bölüm 1'deki tabloyu satır satır izliyor. Döngüde iki VC `vc_ekle` ile kenara konuyor (bir üçüncüsü, koşulun tanımlı olması, çoğu zaman `true`'ya sadeleşip atılıyor) ve döngünün yerine *I* dönüyor. Her formül, okunabilir kalması için hafif bir sadeleştiriciden geçiyor: `true && P` → `P`, `P ==> true` → `true`, sabit aritmetik katlanıyor (Faz 16'daki sabit katlamanın mantık formülleri için hali):

```c
/* ---- sadelestirme: true/false ile mantik, sabitlerle aritmetik ---- */
static int dogru(const Ifade *e) { return e->tur == I_MANTIK && e->n; }
static int yanlis(const Ifade *e) { return e->tur == I_MANTIK && !e->n; }
static Ifade *ve(Ifade *a, Ifade *b) {
    if (dogru(a)) return b;
    if (dogru(b) || yanlis(a)) return a;
    if (yanlis(b)) return b;
    return ikili(OP_VE, a, b);
}
static Ifade *ise(Ifade *a, Ifade *b) {
    if (dogru(a)) return b;
    if (yanlis(a) || dogru(b)) return mantik(1);
    return ikili(OP_ISE, a, b);
}
static Ifade *degil(Ifade *a) {
    if (a->tur == I_MANTIK) return mantik(!a->n);
    if (a->tur == I_TEKLI && a->op == '!') return a->sol;
    return tekli('!', a);
}
static Ifade *sade(Ifade *e) {
    if (e->tur == I_TEKLI) {
        Ifade *a = sade(e->sol);
        if (e->op == '!') return degil(a);
        if (a->tur == I_SAYI) return sayi(-a->n);
        return a == e->sol ? e : tekli(e->op, a);
    }
    if (e->tur != I_IKILI) return e;
    Ifade *a = sade(e->sol), *b = sade(e->sag);
    if (e->op == OP_VE) return ve(a, b);
    if (e->op == OP_ISE) return ise(a, b);
    if (e->op == OP_VEYA) {
        if (dogru(a) || dogru(b)) return mantik(1);
        if (yanlis(a)) return b;
        if (yanlis(b)) return a;
    }
    if ((a->tur == I_SAYI || a->tur == I_MANTIK) && (b->tur == I_SAYI || b->tur == I_MANTIK)) {
        Deger x = {a->tur == I_SAYI ? T_INT : T_BOOL, a->n}, y = {b->tur == I_SAYI ? T_INT : T_BOOL, b->n}, r;
        if (ikili_hesapla(e->op, x, y, &r) == 1) return r.tip == T_INT ? sayi(r.n) : mantik((int)r.n);
    }
    if (e->op == '+' && b->tur == I_SAYI && b->n == 0) return a;
    if (e->op == '+' && a->tur == I_SAYI && a->n == 0) return b;
    if (e->op == '-' && b->tur == I_SAYI && b->n == 0) return a;
    if (e->op == '*' && b->tur == I_SAYI && b->n == 1) return a;
    if (e->op == '*' && a->tur == I_SAYI && a->n == 1) return b;
    return a == e->sol && b == e->sag ? e : ikili(e->op, a, b);
}
```

Toplam programı:

```text
$ ./kucuk -vc ornek/toplam.k
VC1 on kosul ==> wp(govde, son kosul):
    n >= 0 ==> 0 <= n
VC2 degismez korunur (satir 6):
    0 <= i && i <= n && 2 * s == i * (i - 1) && i < n ==> 0 <= i + 1 && i + 1 <= n && 2 * (s + i) == (i + 1) * (i + 1 - 1)
VC3 cikista son kosul (satir 6):
    0 <= i && i <= n && 2 * s == i * (i - 1) && !(i < n) ==> 2 * s == n * (n - 1)
```

Üç VC, Ders 17.9'da elle bulduğumuz üç önermenin aynısı. VC1'de wp'nin döngü girişindeki değişmezde `i` ve `s` yerine `0` yazdı (`i = 0; s = 0;` atamalarından geriye doğru), sadeleştirici `0 <= 0`, `0 == 0 * (0 - 1)` gibi parçaları `true`'ya katlayıp attı; geriye `n >= 0 ==> 0 <= n` kaldı.

## 5. Z3'e sormak

Bir VC'nin geçerli olduğunu göstermek için **değilinin karşılanamaz** olduğunu göstermek yeterli: $\neg \mathrm{VC}$'yi doğru yapan bir değişken ataması yoksa VC her atamada doğru. Bu soru bir SMT (satisfiability modulo theories) çözücüsünün işi; Z3 tam sayı aritmetiği teorisinde bunu soruyor. Araç her VC'yi SMT-LIB diline çeviriyor:

```text
$ ./kucuk -smt ornek/toplam.k
(define-fun cdiv ((a Int) (b Int)) Int (ite (>= a 0) (div a b) (- (div (- a) b))))   ; C: sifira dogru
(define-fun cmod ((a Int) (b Int)) Int (- a (* b (cdiv a b))))
(declare-const n Int)
(declare-const i Int)
(declare-const s Int)

; VC1: on kosul ==> wp(govde, son kosul)
(push)
(assert (not (=> (>= n 0) (<= 0 n))))
(check-sat)
(pop)
; VC2: degismez korunur (satir 6)
(push)
(assert (not (=> (and (and (and (<= 0 i) (<= i n)) (= (* 2 s) (* i (- i 1)))) (< i n)) (and (and (<= 0 (+ i 1)) (<= (+ i 1) n)) (= (* 2 (+ s i)) (* (+ i 1) (- (+ i 1) 1)))))))
(check-sat)
(pop)
; VC3: cikista son kosul (satir 6)
(push)
(assert (not (=> (and (and (and (<= 0 i) (<= i n)) (= (* 2 s) (* i (- i 1)))) (not (< i n))) (= (* 2 s) (* n (- n 1))))))
(check-sat)
(pop)
```

İki ayrıntı: Kucuk'un `/` işleci C gibi sıfıra doğru kesiyor, SMT-LIB'in `div`'i ise Öklid bölmesi (kalan her zaman negatif olmayan); Ders 17.1'deki "aynı işleç, farklı anlam" sorunu burada gerçek. Çeviri, C'nin anlamını SMT-LIB'de tanımlayan bir `cdiv` fonksiyonu kullanıyor. İkincisi, Kucuk'un tam sayıları matematikteki gibi sınırsız kabul ediliyor (SMT `Int`); yorumlayıcının 64 bit taşma denetimi doğrulamada modellenmiyor. Gerçek bir C doğrulayıcısı (Frama-C, CBMC) taşmayı da bir tanımlılık koşulu olarak ekliyor.

`-z3` her VC'yi ayrı bir dosyaya yazıp `z3`'ü çağırıyor; cevap `unsat` ise VC geçerli, `sat` ise Z3'ün bulduğu atama bir karşı örnek:

```c
/* ---- SMT-LIB ciktisi ---- */
static void smt_yaz(FILE *o, const Ifade *e) {
    switch (e->tur) {
    case I_SAYI: if (e->n < 0) fprintf(o, "(- %lld)", -e->n); else fprintf(o, "%lld", e->n); return;
    case I_MANTIK: fputs(e->n ? "true" : "false", o); return;
    case I_DEG: fputs(P.ad[e->d], o); return;
    case I_TEKLI: fputs(e->op == '!' ? "(not " : "(- ", o); smt_yaz(o, e->sol); fputc(')', o); return;
    case I_IKILI: break;
    }
    const char *op;
    switch (e->op) {
    case '/': op = "cdiv"; break;  case '%': op = "cmod"; break;
    case OP_KE: op = "<="; break;  case OP_BE: op = ">="; break;
    case OP_ESIT: op = "="; break; case OP_VE: op = "and"; break;
    case OP_VEYA: op = "or"; break; case OP_ISE: op = "=>"; break;
    case OP_FARK: fputs("(not (= ", o); smt_yaz(o, e->sol); fputc(' ', o); smt_yaz(o, e->sag); fputs("))", o); return;
    default: op = op_adi(e->op);
    }
    fprintf(o, "(%s ", op); smt_yaz(o, e->sol); fputc(' ', o); smt_yaz(o, e->sag); fputc(')', o);
}
static void smt_bas(FILE *o) {
    fputs("(define-fun cdiv ((a Int) (b Int)) Int (ite (>= a 0) (div a b) (- (div (- a) b))))   ; C: sifira dogru\n", o);
    fputs("(define-fun cmod ((a Int) (b Int)) Int (- a (* b (cdiv a b))))\n", o);
    for (int i = 0; i < P.n; i++) fprintf(o, "(declare-const %s %s)\n", P.ad[i], P.tip[i] == T_BOOL ? "Bool" : "Int");
}

/* z3'un "sat ((x 3) (y (- 1)))" cevabini "x = 3, y = -1" bicimine cevirir */
static void model_yaz(const char *s) {
    const char *p = strchr(s, '(');
    if (!p) return;
    p++;
    int ilk = 1;
    while ((p = strchr(p, '('))) {
        p++;
        char ad[64], deg[64]; int n = 0;
        while (*p == ' ') p++;
        while (*p && *p != ' ' && n < 63) ad[n++] = *p++;
        ad[n] = 0;
        while (*p == ' ') p++;
        n = 0;
        if (*p == '(') {                                     /* (- 1) */
            p++;
            while (*p && *p != ')') { if (*p != ' ' && n < 63) deg[n++] = *p; p++; }
            p++;
        } else while (*p && *p != ')' && n < 63) deg[n++] = *p++;
        deg[n] = 0;
        while (*p && *p != ')') p++;
        if (*p) p++;
        printf("%s%s = %s", ilk ? "" : ", ", ad, deg);
        ilk = 0;
    }
}

static int z3_sor(const Ifade *vc) {
    char yol[256];
    const char *t = getenv("TMPDIR");
    snprintf(yol, sizeof yol, "%s/kucuk_vc_XXXXXX", t ? t : "/tmp");
    int fd = mkstemp(yol);
    FILE *o = fdopen(fd, "w");
    smt_bas(o);
    fputs("(assert (not ", o); smt_yaz(o, vc); fputs("))\n(check-sat)\n(get-value (", o);
    for (int i = 0; i < P.n; i++) fprintf(o, "%s ", P.ad[i]);
    fputs("))\n", o);
    fclose(o);
    char komut[300];
    snprintf(komut, sizeof komut, "z3 -T:10 %s 2>&1", yol);
    FILE *z = popen(komut, "r");
    char cevap[4096] = "", satir[1024];
    while (fgets(satir, sizeof satir, z)) if (strlen(cevap) + strlen(satir) < sizeof cevap) strcat(cevap, satir);
    pclose(z);
    unlink(yol);
    for (char *q = cevap; *q; q++) if (*q == '\n') *q = ' ';
    if (!strncmp(cevap, "unsat", 5)) { printf("gecerli\n"); return 1; }
    if (!strncmp(cevap, "sat", 3)) { printf("GECERSIZ, karsi ornek: "); model_yaz(cevap + 3); printf("\n"); return 0; }
    printf("bilinmiyor (%s)\n", cevap);
    return 0;
}

int vc_uret(int smt, int z3) {
    vc_sayisi = 0;
    Ifade *Q = P.son ? P.son : mantik(1);
    Ifade *on = P.on ? P.on : mantik(1);
    Ifade *ana = wp(P.govde, Q);
    VC giris = {"", sade(ise(on, ana))};
    snprintf(giris.ad, sizeof giris.ad, "on kosul ==> wp(govde, son kosul)");
    memmove(vcler + 1, vcler, vc_sayisi * sizeof vcler[0]);       /* ana VC en basa */
    vcler[0] = giris;
    vc_sayisi++;
    int gecerli = 0;
    if (smt) { smt_bas(stdout); printf("\n"); }
    for (int i = 0; i < vc_sayisi; i++) {
        if (smt) {
            printf("; VC%d: %s\n(push)\n(assert (not ", i + 1, vcler[i].ad);
            smt_yaz(stdout, vcler[i].f);
            printf("))\n(check-sat)\n(pop)\n");
            continue;
        }
        if (z3 == 2) printf("  VC%d %-36s ", i + 1, vcler[i].ad);   /* kisa: formulsuz */
        else {
            printf("VC%d %s:\n    ", i + 1, vcler[i].ad);
            ifade_yaz(stdout, vcler[i].f);
            printf("\n");
        }
        if (z3) { if (z3 != 2) printf("    z3: "); gecerli += z3_sor(vcler[i].f); }
    }
    if (z3) printf("%s%d/%d VC gecerli: program %s\n", z3 == 2 ? "  " : "", gecerli, vc_sayisi,
                   gecerli == vc_sayisi ? "sozlesmesine uyuyor" : "kanitlanamadi");
    return gecerli == vc_sayisi;
}
```

```text
$ ./kucuk -z3 ornek/toplam.k
VC1 on kosul ==> wp(govde, son kosul):
    n >= 0 ==> 0 <= n
    z3: gecerli
VC2 degismez korunur (satir 6):
    0 <= i && i <= n && 2 * s == i * (i - 1) && i < n ==> 0 <= i + 1 && i + 1 <= n && 2 * (s + i) == (i + 1) * (i + 1 - 1)
    z3: gecerli
VC3 cikista son kosul (satir 6):
    0 <= i && i <= n && 2 * s == i * (i - 1) && !(i < n) ==> 2 * s == n * (n - 1)
    z3: gecerli
3/3 VC gecerli: program sozlesmesine uyuyor
$ ./kucuk -z3 ornek/bolme.k
VC1 on kosul ==> wp(govde, son kosul):
    x >= 0 && y > 0 ==> x == 0 * y + x && x >= 0
    z3: gecerli
VC2 degismez korunur (satir 5):
    x == q * y + r && r >= 0 && r >= y ==> x == (q + 1) * y + (r - y) && r - y >= 0
    z3: gecerli
VC3 cikista son kosul (satir 5):
    x == q * y + r && r >= 0 && !(r >= y) ==> x == q * y + r && 0 <= r && r < y
    z3: gecerli
3/3 VC gecerli: program sozlesmesine uyuyor
```

İki program da ispatlandı: bütün `n >= 0` için, bütün `x >= 0, y > 0` için; Ders 17.9'daki taramanın denediği birkaç yüz girdi değil.

### Karşı örnekler

```text
$ ./kucuk -z3 ornek/yanlis.k
VC1 on kosul ==> wp(govde, son kosul):
    n >= 0 ==> 0 <= n
    z3: gecerli
VC2 degismez korunur (satir 6):
    0 <= i && i <= n && 2 * s == i * i && i < n ==> 0 <= i + 1 && i + 1 <= n && 2 * (s + i) == (i + 1) * (i + 1)
    z3: GECERSIZ, karsi ornek: n = 7, i = 0, s = 0
VC3 cikista son kosul (satir 6):
    0 <= i && i <= n && 2 * s == i * i && !(i < n) ==> 2 * s == n * (n - 1)
    z3: GECERSIZ, karsi ornek: n = 2, i = 2, s = 2
1/3 VC gecerli: program kanitlanamadi
```

Değişmez yanlış (`2 * s == i * i`). VC2'nin karşı örneği `i = 0, s = 0, n = 7`: değişmez doğru, ama bir turdan sonra `s = 0, i = 1` ve `0 == 1` yanlış. Ders 17.9'daki taramanın `n = 1`'de bulduğu hatanın aynısı.

```text
$ ./kucuk -z3 ornek/bolme_hatali.k
VC1 on kosul ==> wp(govde, son kosul):
    x >= 0 && y > 0 ==> x == 0 * y + x && x >= 0
    z3: gecerli
VC2 degismez korunur (satir 5):
    x == q * y + r && r >= 0 && r > y ==> x == (q + 1) * y + (r - y) && r - y >= 0
    z3: gecerli
VC3 cikista son kosul (satir 5):
    x == q * y + r && r >= 0 && !(r > y) ==> x == q * y + r && 0 <= r && r < y
    z3: GECERSIZ, karsi ornek: x = 6, y = 6, q = 0, r = 6
2/3 VC gecerli: program kanitlanamadi
```

`r > y` koşulu: VC3'ün karşı örneğinde `r == y` (6 = 6) ve döngü çıkmış ama `r < y` değil.

En ilginci, Ders 17.9'da taramanın **bulamadığı** zayıf değişmez:

```text
$ ./kucuk -z3 ornek/zayif.k
VC1 on kosul ==> wp(govde, son kosul):
    n >= 0 ==> 0 <= n
    z3: gecerli
VC2 degismez korunur (satir 6):
    0 <= i && i <= n && i < n ==> 0 <= i + 1 && i + 1 <= n
    z3: gecerli
VC3 cikista son kosul (satir 6):
    0 <= i && i <= n && !(i < n) ==> 2 * s == n * (n - 1)
    z3: GECERSIZ, karsi ornek: n = 0, i = 0, s = 4
2/3 VC gecerli: program kanitlanamadi
```

Karşı örnek `n = 0, i = 0, s = 4`: değişmezi (`0 <= i <= n`) sağlıyor, döngü koşulu yanlış, ama `2 * s == n * (n - 1)` değil. Program bu duruma hiç ulaşmıyor (`n = 0`'da `s` hep 0); ama VC "bütün değişmez-durumları için" konuştuğu için değişmezin `s` hakkında hiçbir şey söylememesi yetiyor. Bir VC'nin karşı örneği bir **program hatası** değil, ispattaki bir boşluk da olabilir; hangisi olduğunu karşı örneği programda çalıştırarak (`-tara` ya da `-denetle -g`) anlamak gerekiyor.

### Sıfıra bölme

```c
int toplam, adet, ort;
requires toplam >= 0;
ort = toplam / adet;
ensures ort >= 0;
```

```text
$ ./kucuk -z3 ornek/ortalama.k
VC1 on kosul ==> wp(govde, son kosul):
    toplam >= 0 ==> adet != 0 && toplam / adet >= 0
    z3: GECERSIZ, karsi ornek: toplam = 1, adet = -1, ort = 0
0/1 VC gecerli: program kanitlanamadi
```

VC'de `adet != 0` belirdi (tanımlılık koşulu). Z3'ün karşı örneği `adet = -1`: bölme tanımlı ama negatif bir ortalama çıkıyor, son koşul bozuluyor. `adet = 0` da bir karşı örnek olurdu; Z3 ilk bulduğunu veriyor.

```c
int toplam, adet, ort;
requires toplam >= 0 && adet >= 0;
if (adet != 0 && toplam / adet > 100) {
    ort = 100;
} else {
    ort = toplam / adet;
}
ensures ort >= 0 && ort <= 100;
```

```text
$ ./kucuk -z3 ornek/ortalama2.k
VC1 on kosul ==> wp(govde, son kosul):
    toplam >= 0 && adet >= 0 ==> (adet != 0 ==> adet != 0) && (!(adet != 0 && toplam / adet > 100) ==> adet != 0 && (toplam / adet >= 0 && toplam / adet <= 100))
    z3: GECERSIZ, karsi ornek: toplam = 1, adet = 0, ort = 0
0/1 VC gecerli: program kanitlanamadi
```

Koşuldaki bölme güvenli (VC'nin ilk parçası `adet != 0 ==> adet != 0`, kısa devre sayesinde), ama `else` kolu `adet == 0` iken de çalışıyor ve orada bölme var. Karşı örnek tam bu: `adet = 0`. Düzeltilmiş sürüm:

```c
int toplam, adet, ort;
requires toplam >= 0 && adet >= 0;
if (adet == 0) {
    ort = 0;
} else {
    ort = toplam / adet;
    if (ort > 100) {
        ort = 100;
    }
}
ensures ort >= 0 && ort <= 100;
```

```text
$ ./kucuk -z3 ornek/ortalama3.k
VC1 on kosul ==> wp(govde, son kosul):
    toplam >= 0 && adet >= 0 ==> !(adet == 0) ==> adet != 0 && (!(toplam / adet > 100) ==> toplam / adet >= 0 && toplam / adet <= 100)
    z3: gecerli
1/1 VC gecerli: program sozlesmesine uyuyor
```

## 6. Formül patlaması

wp'nin `if` kuralı son koşulu iki kola birden kopyalıyor. Art arda *k* tane `if` varsa son koşul $2^k$ kopyaya bölünüyor. `x`'i *k* kez koşullu artırıp azaltan bir programın ana VC'sinin uzunluğu (karakter):

| *k* | 1 | 2 | 3 | 4 | 6 | 8 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VC uzunluğu | 39 | 115 | 291 | 691 | 3571 | 17395 | 81907 |

Her yeni `if` uzunluğu küçük *k*'de 2,5–3, büyük *k*'de yaklaşık 2,2 katına çıkarıyor: üstel büyüme. Gerçek araçların çözümü Faz 16'daki SSA'nın aynı fikri: her ara değere bir ad vermek. Flanagan ve Saxe'nin (2001) yönteminde program önce **pasifleştiriliyor** (her atama `x1 = x0 + 1` gibi bir eşitliğe, her birleşme noktası bir φ benzeri eşitliğe dönüşüyor); VC boyutu programın boyutuyla doğrusal kalıyor. Boogie, Why3 ve Dafny bu yolu izliyor.

---

## Alıştırmalar

**1** – `wp(if (x > 0) { y = x; } else { y = 0 - x; }, y >= 0)`'ı elle hesapla ve sadeleştir. Sonuç neden `true`?

**2** – `assert` için wp kuralını `wp(assert e, Q) = e ==> Q` diye yazsaydık ne değişirdi?

**3** – `toplam.k`'nin değişmezindeki `0 <= i` parçasını silersen hangi VC bozulur? Önce düşün, sonra araçla dene.

**4** – Bölüm 6'daki patlamayı `if` yerine `x = x + 1; x = x * 2;` gibi ardışık atamalarla da elde edebilir misin? `wp(x = e, Q) = Q[x := e]` formülü nasıl büyür?

<details>
<summary>Cevaplar</summary>

**1** – $(x > 0 \Rightarrow x \ge 0) \wedge (\neg(x > 0) \Rightarrow -x \ge 0)$. İlk parça doğru; ikincisi $x \le 0 \Rightarrow -x \ge 0$, o da doğru. Sonuç `true`: her girdide sonra `y >= 0`.

**2** – `assert` artık bir **varsayım** (assume) olurdu: *e* yanlışsa wp doğru, yani program o yolda "her şeyi" sağlıyor sayılırdı. Doğrulama araçlarında ikisi de var: `assert e` ispat yükümlülüğü (*e* ∧ *Q*), `assume e` ispatlanmadan kabul edilen bir varsayım (*e* ⇒ *Q*). Yanlış yerde `assume` kullanmak bir doğrulayıcıyı her şeyi kabul eder hale getirir.

**3** – Hiçbiri: giriş `0 <= 0`, korunma ve çıkış `0 <= i`'yi kullanmıyor (`i <= n` ve `2 * s == i * (i - 1)` yeterli). Gereksiz bir değişmez parçası. `i <= n`'yi silersen ise çıkış VC'si bozulur: `i >= n`'den `i == n` çıkmaz.

**4** – Evet: her atama, *Q*'daki *x*'in her geçişinin yerine *e*'yi kopyalıyor. *e*'de *x* bir kez geçiyorsa (`x = x * 2`) formül her atamada yalnızca sabit miktarda büyür; birden fazla geçiyorsa katlanır. `x = x + x` art arda *k* kez yazılırsa $Q[x := x + x]$ her seferinde *x* geçişlerini ikiye katlar: $2^k$. Pasifleştirme bunu da önlüyor.

</details>

---

## Kaynaklar

- Edsger W. Dijkstra, "Guarded Commands, Nondeterminacy and Formal Derivation of Programs", *Communications of the ACM* 18(8), 1975.
- Edsger W. Dijkstra, *A Discipline of Programming*, Prentice Hall, 1976.
- Cormac Flanagan ve James B. Saxe, "Avoiding Exponential Explosion: Generating Compact Verification Conditions", *POPL* 2001.
- Leonardo de Moura ve Nikolaj Bjørner, "Z3: An Efficient SMT Solver", *TACAS* 2008.
- Clark Barrett, Pascal Fontaine ve Cesare Tinelli, *The SMT-LIB Standard: Version 2.6*, 2017.
- K. Rustan M. Leino, "Dafny: An Automatic Program Verifier for Functional Correctness", *LPAR* 2010.

**Sıradaki ders:** Basit tipli lambda calculus. Tip kuralları ve tip türetmeleri; ilerleme ve korunma teoremleri ve ispatları; iyi tipli 1000 rastgele terimde iki teoremi sınamak ve bozuk bir kuralı yakalamak.
