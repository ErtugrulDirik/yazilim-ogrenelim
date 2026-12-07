---
title: "17.19 Soyut yorumlama"
description: "Programı çalıştırmadan, değer kümeleri yerine onların yaklaşımlarıyla yorumlamak: Cousot çerçevesi; somut alan, soyut alan ve Galois bağlantısı; işaret ve aralık alanları; soyut işlemlerin sağlamlığı; koşullarla süzme; döngüler için sabit nokta, sonsuz artan zincirler, genişletme ve daraltma; Kucuk için aralık analizörü, dizi sınırı ve sıfıra bölme denetimi; ilişkisel olmayan alanın sınırları; Faz 16'daki veri akışı analizlerinin bu çerçevenin özel hali olması."
---

Bu fazda bir programın anlamını üç biçimde tanımladık: işlemsel (Ders 17.6–17.7), gösterimsel (Ders 17.8) ve aksiyomatik (Ders 17.9–17.10). Faz 16'da ise programları çalıştırmadan analiz ettik: canlılık, sabit yayılımı, aralıklar... O analizlerin her biri ayrı bir icat gibi görünüyordu, her birinin doğruluğu ayrı bir argümanla gösteriliyordu. Patrick ve Radhia Cousot 1977'de hepsini tek bir çerçevede birleştirdi: **soyut yorumlama**. Fikir şu: programı gösterimsel semantiğiyle, ama değerler yerine değerlerin **yaklaşımlarıyla** çalıştır. Analizin doğruluğu, yaklaşımın doğru seçilmesinden kendiliğinden geliyor.

Ders 17.8'in sonunda bir sorunla kalmıştık: en küçük sabit nokta tanımlı ama sonsuz bir durum uzayında hesaplanamıyor. Soyut yorumlama bu sorunun cevabı: hesaplanabilir bir **üst yaklaşım**.

---

## 1. Somut ve soyut

**Somut alan:** bir program noktasında programın olabileceği bütün durumların kümesi. Bir değişken için $\wp(\mathbb{Z})$, tam sayı kümeleri; kapsama ile sıralı bir kafes. **Toplayan semantik** (collecting semantics), her program noktası için bu kümeyi veriyor: "bu satıra gelindiğinde `x` hangi değerleri alabilir?" Doğru cevap, Ders 17.8'deki gibi bir sabit nokta ve genel olarak hesaplanamaz (Rice teoremi).

**Soyut alan:** kümelerin hesaplanabilir bir özeti. İki örnek:

**İşaret alanı:** $\{\bot, -, 0, +, \top\}$. `x` ∈ {−3, −1} ise soyut değeri −; {−1, 2} ise ⊤ (her şey olabilir).

```text
        ⊤
      ╱ │ ╲
     −  0  +
      ╲ │ ╱
        ⊥
```

**Aralık alanı:** $\{[a, b] \mid a \le b,\ a \in \mathbb{Z} \cup \{-\infty\},\ b \in \mathbb{Z} \cup \{+\infty\}\} \cup \{\bot\}$. `x` ∈ {−1, 2, 7} ise [−1, 7]. Kapsamayla sıralı; birleşim (⊔) en küçük kapsayan aralık, kesişim (⊓) ortak kısım.

İki alan iki fonksiyonla bağlanıyor:

$$
\alpha : \wp(\mathbb{Z}) \to \mathit{Aralik} \qquad \alpha(S) = [\min S, \max S]
$$

$$
\gamma : \mathit{Aralik} \to \wp(\mathbb{Z}) \qquad \gamma([a, b]) = \{x \mid a \le x \le b\}
$$

α (soyutlama) bir kümenin en iyi özetini, γ (somutlaştırma) bir özetin temsil ettiği bütün değerleri veriyor. İkisi bir **Galois bağlantısı** oluşturuyor:

$$
\alpha(S) \sqsubseteq A \iff S \subseteq \gamma(A)
$$

"*S*'nin özeti *A*'nın altında" ile "*S*, *A*'nın temsil ettiği kümenin içinde" aynı şey. Bundan iki sonuç çıkıyor: $S \subseteq \gamma(\alpha(S))$ (soyutlamak bilgi kaybettirebilir ama yanlış söylemez; {−1, 2, 7}'den [−1, 7]'ye geçince 0, 1, 3, ... de eklendi) ve α her kümenin **en kesin** özetini veriyor.

## 2. Soyut işlemler

Her somut işlem için bir soyut işlem gerekiyor. **Sağlamlık** koşulu: soyut işlemin sonucu, somut işlemin bütün olası sonuçlarını kapsamalı:

$$
\{x \oplus y \mid x \in \gamma(A),\ y \in \gamma(B)\} \subseteq \gamma(A \mathbin{\hat\oplus} B)
$$

Aralıklar için:

$$
[a, b] + [c, d] = [a + c,\ b + d] \qquad [a, b] - [c, d] = [a - d,\ b - c] \qquad [a, b] \times [c, d] = [\min P, \max P],\ P = \{ac, ad, bc, bd\}
$$

Bölmede bölen aralığı 0'ı içeriyorsa analiz bunu bir uyarı olarak raporluyor (Ders 17.10'daki tanımlılık koşulunun soyut hali). Sonsuz sınırlarla aritmetik doygun: $+\infty + 5 = +\infty$.

```c
/* ---- soyut islemler ---- */
static int sessiz;                        /* donguler yakinsarken uyari basma */
static Aralik soyut_hesapla(const Ifade *e, const ADurum *s);
static Aralik ikili_soyut(int op, Aralik a, Aralik b, int satir) {
    if (bos(a) || bos(b)) return aralik(1, 0);
    switch (op) {
    case '+': return aralik(topla_s(a.lo, b.lo), topla_s(a.hi, b.hi));
    case '-': return aralik(topla_s(a.lo, eksi_s(b.hi)), topla_s(a.hi, eksi_s(b.lo)));
    case '*': {
        long long k[4] = {carp_s(a.lo, b.lo), carp_s(a.lo, b.hi), carp_s(a.hi, b.lo), carp_s(a.hi, b.hi)};
        Aralik r = aralik(k[0], k[0]);
        for (int i = 1; i < 4; i++) r = birlesim(r, aralik(k[i], k[i]));
        return r;
    }
    case '/': case '%':
        if (b.lo <= 0 && 0 <= b.hi) {
            if (!sessiz) {
                printf("satir %d: sifira bolme %s (bolen ", satir, b.lo == 0 && b.hi == 0 ? "KESIN" : "olabilir");
                aralik_yaz(stdout, b); printf(")\n");
            }
            if (b.lo == 0 && b.hi == 0) return aralik(1, 0);
            if (b.lo == 0) b.lo = 1; else if (b.hi == 0) b.hi = -1;
            else return op == '/' ? UST : aralik(topla_s(eksi_s(en_cok(eksi_s(b.lo), b.hi)), 1), topla_s(en_cok(eksi_s(b.lo), b.hi), -1));
        }
        if (op == '%') {                   /* |a % b| < |b|, isaret a'nin isareti */
            long long m = topla_s(en_cok(eksi_s(b.lo), b.hi), -1);
            Aralik r = aralik(a.lo < 0 ? eksi_s(m) : 0, a.hi > 0 ? m : 0);
            return a.lo >= 0 ? kesisim(r, aralik(0, a.hi)) : r;
        }
        {   /* bolen sifir icermiyor: kose degerleri (sonsuz / sonlu = sonsuz) */
            long long k[4]; int n = 0;
            long long xs[2] = {a.lo, a.hi}, ys[2] = {b.lo, b.hi};
            for (int i = 0; i < 2; i++)
                for (int j = 0; j < 2; j++) {
                    long long x = xs[i], y = ys[j];
                    if (y == ARTI_SONSUZ || y == EKSI_SONSUZ) k[n++] = 0;
                    else if (x == ARTI_SONSUZ || x == EKSI_SONSUZ) k[n++] = ((x > 0) == (y > 0)) ? ARTI_SONSUZ : EKSI_SONSUZ;
                    else k[n++] = x / y;
                }
            Aralik r = aralik(k[0], k[0]);
            for (int i = 1; i < n; i++) r = birlesim(r, aralik(k[i], k[i]));
            return r;
        }
    }
    return UST;
}
/* mantik degerleri [0,0] yanlis, [1,1] dogru, [0,1] bilinmiyor */
static Aralik karsilastir(int op, Aralik a, Aralik b) {
    if (bos(a) || bos(b)) return aralik(1, 0);
    int kesin_d, kesin_y;
    switch (op) {
    case '<': kesin_d = a.hi < b.lo; kesin_y = a.lo >= b.hi; break;
    case OP_KE: kesin_d = a.hi <= b.lo; kesin_y = a.lo > b.hi; break;
    case '>': kesin_d = a.lo > b.hi; kesin_y = a.hi <= b.lo; break;
    case OP_BE: kesin_d = a.lo >= b.hi; kesin_y = a.hi < b.lo; break;
    case OP_ESIT: kesin_d = a.lo == a.hi && b.lo == b.hi && a.lo == b.lo; kesin_y = bos(kesisim(a, b)); break;
    default: kesin_d = bos(kesisim(a, b)); kesin_y = a.lo == a.hi && b.lo == b.hi && a.lo == b.lo; break;
    }
    return kesin_d ? aralik(1, 1) : kesin_y ? aralik(0, 0) : aralik(0, 1);
}
static Aralik soyut_hesapla(const Ifade *e, const ADurum *s) {
    switch (e->tur) {
    case I_SAYI: case I_MANTIK: return aralik(e->n, e->n);
    case I_DEG: return s->v[e->d];
    case I_TEKLI: {
        Aralik a = soyut_hesapla(e->sol, s);
        if (bos(a)) return a;
        return e->op == '!' ? aralik(1 - a.hi, 1 - a.lo) : aralik(eksi_s(a.hi), eksi_s(a.lo));
    }
    case I_IKILI: break;
    }
    Aralik a = soyut_hesapla(e->sol, s);
    switch (e->op) {
    case OP_VE: case OP_VEYA: case OP_ISE: {
        Aralik b = soyut_hesapla(e->sag, s);
        if (e->op == OP_ISE) a = aralik(1 - a.hi, 1 - a.lo);
        if (e->op == OP_VE) return aralik(en_az(a.lo, b.lo), en_az(a.hi, b.hi));
        return aralik(en_cok(a.lo, b.lo), en_cok(a.hi, b.hi));
    }
    case '<': case '>': case OP_KE: case OP_BE: case OP_ESIT: case OP_FARK:
        return karsilastir(e->op, a, soyut_hesapla(e->sag, s));
    default: return ikili_soyut(e->op, a, soyut_hesapla(e->sag, s), e->satir);
    }
}
```

Karşılaştırmalar soyut bir mantık değeri veriyor: kesin doğru [1, 1], kesin yanlış [0, 0], bilinmiyor [0, 1]. `[0, 5] < [10, 20]` kesin doğru; `[0, 15] < [10, 20]` bilinmiyor.

## 3. Koşullarla süzme

`if (x < 10)` dalına girerken bir bilgi kazanılıyor: dalın içinde `x < 10`. Soyut yorumlayıcı bunu durumu **süzerek** kullanıyor: `x` ∈ [0, +∞] iken `then` kolunda [0, 9], `else` kolunda [10, +∞]. `&&` ve `||` için kısa devre kuralları (Ders 17.6) süzmeye de yansıyor: `a && b` doğruysa ikisi de doğru, yanlışsa ya *a* yanlış ya da *a* doğru ve *b* yanlış (iki durumun birleşimi):

```c
/* ---- kosula gore suzme: s'den, kosulu 'deger' yapan durumlari birak ---- */
static int ters(int op) {
    switch (op) {
    case '<': return OP_BE; case OP_BE: return '<'; case '>': return OP_KE; case OP_KE: return '>';
    case OP_ESIT: return OP_FARK; default: return OP_ESIT;
    }
}
static int cevir(int op) {               /* a op b  ==  b cevir(op) a */
    switch (op) { case '<': return '>'; case '>': return '<'; case OP_KE: return OP_BE; case OP_BE: return OP_KE; default: return op; }
}
static ADurum suz_(ADurum s, const Ifade *e, int deger);
static void degisken_suz(ADurum *s, int d, int op, Aralik b) {
    Aralik *x = &s->v[d];
    switch (op) {
    case '<': x->hi = en_az(x->hi, topla_s(b.hi, -1)); break;
    case OP_KE: x->hi = en_az(x->hi, b.hi); break;
    case '>': x->lo = en_cok(x->lo, topla_s(b.lo, 1)); break;
    case OP_BE: x->lo = en_cok(x->lo, b.lo); break;
    case OP_ESIT: *x = kesisim(*x, b); break;
    case OP_FARK:
        if (b.lo == b.hi) { if (x->lo == b.lo) x->lo++; else if (x->hi == b.lo) x->hi--; }
        break;
    }
    if (bos(*x)) s->ulasilmaz = 1;
}
static ADurum suz(ADurum s, const Ifade *e, int deger) {
    if (s.ulasilmaz) return s;
    sessiz++;
    ADurum r = suz_(s, e, deger);
    sessiz--;
    return r;
}
static ADurum suz_(ADurum s, const Ifade *e, int deger) {
    if (s.ulasilmaz) return s;
    if (e->tur == I_TEKLI && e->op == '!') return suz_(s, e->sol, !deger);
    if (e->tur == I_IKILI && (e->op == OP_VE || e->op == OP_VEYA || e->op == OP_ISE)) {
        /* a && b:  dogru = a ve b dogru;   yanlis = a yanlis  |_|  a dogru ve b yanlis
           a || b:  yanlis = ikisi yanlis;   dogru = a dogru  |_|  a yanlis ve b dogru
           a ==> b  =  !a || b */
        int kisa = e->op == OP_VE ? 0 : e->op == OP_VEYA ? 1 : 0;   /* a'nin bu degeri sonucu tek basina belirler */
        int sonuc = e->op == OP_VE ? 0 : 1;                          /* ... ve o zaman sonuc budur */
        if (deger != sonuc) return suz_(suz_(s, e->sol, !kisa), e->sag, deger);
        ADurum a = suz_(s, e->sol, kisa);
        ADurum b = suz_(suz_(s, e->sol, !kisa), e->sag, deger);
        return adurum_birlesim(a, &b);
    }
    if (e->tur == I_IKILI && (e->op == '<' || e->op == '>' || e->op == OP_KE || e->op == OP_BE || e->op == OP_ESIT || e->op == OP_FARK)) {
        int op = deger ? e->op : ters(e->op);
        Aralik a = soyut_hesapla(e->sol, &s), b = soyut_hesapla(e->sag, &s);
        if (e->sol->tur == I_DEG) degisken_suz(&s, e->sol->d, op, b);
        if (!s.ulasilmaz && e->sag->tur == I_DEG) degisken_suz(&s, e->sag->d, cevir(op), a);
        if (s.ulasilmaz) return s;
    }
    if (e->tur == I_DEG && P.tip[e->d] == T_BOOL) { s.v[e->d] = kesisim(s.v[e->d], aralik(deger, deger)); if (bos(s.v[e->d])) s.ulasilmaz = 1; return s; }
    Aralik v = soyut_hesapla(e, &s);                        /* son care: kesin ters ise ulasilmaz */
    if (v.lo == v.hi && v.lo != deger) s.ulasilmaz = 1;
    return s;
}
```

## 4. Döngüler: genişletme ve daraltma

Bir döngünün başındaki soyut durum *X*, Ders 17.8'deki gibi bir denklemin çözümü:

$$
X = \mathit{giris} \sqcup \mathit{govde}(X \sqcap \mathit{kosul})
$$

Kleene yinelemesiyle (⊥'dan başlayıp) çözmeye çalışalım. `i = 0; while (i < 100) i = i + 1;`:

| tur | *X* (döngü başında `i`) |
| --- | --- |
| 1 | [0, 0] |
| 2 | [0, 1] |
| 3 | [0, 2] |
| ... | ... |
| 101 | [0, 100] |

101 turda duruyor (102. tur bir öncekinin aynısı). `i < n` gibi bilinmeyen bir sınırda ise hiç durmuyor: aralık alanının **sonsuz artan zincirleri** var ([0,0] ⊏ [0,1] ⊏ [0,2] ⊏ ⋯). Faz 16'daki veri akışı kafeslerinin yüksekliği sonluydu (Ders 16.4), burada değil.

Cousot'ların çözümü **genişletme** (widening) işleci ∇: birleşim yerine kullanılan, sınırı artmaya devam eden bileşeni hemen sonsuza atan bir işlem:

$$
[a, b] \mathbin{\nabla} [c, d] = [\,c < a\ ?\ -\infty : a,\ \ d > b\ ?\ +\infty : b\,]
$$

Genişletme sağlam (sonuç birleşimi kapsıyor) ve her artan zinciri sonlu adımda durduruyor (her sınır en fazla bir kez sonsuza atlayabilir). Bedeli kesinlik: `i` ∈ [0, 100] yerine [0, +∞]. Kaybın bir kısmı **daraltma** (narrowing) ile geri alınıyor: sabit noktaya ulaştıktan sonra denklemi bir kez daha uygulayıp yalnızca sonsuz sınırları iyileştiriyoruz. Döngü koşulu `i < 100` üst sınırı 99'a süzdüğü için bir tur sonra `i` [0, 100]'e iniyor.

```c
/* ---- birlesim ve genisletme ---- */
static ADurum adurum_birlesim(ADurum a, const ADurum *b) {
    if (b->ulasilmaz) return a;
    if (a.ulasilmaz) return *b;
    for (int i = 0; i < P.n; i++) a.v[i] = birlesim(a.v[i], b->v[i]);
    return a;
}
static ADurum genislet(const ADurum *x, const ADurum *y) {       /* x V y: artan sinir sonsuza atlar */
    if (x->ulasilmaz) return *y;
    if (y->ulasilmaz) return *x;
    ADurum r = *y;
    for (int i = 0; i < P.n; i++) {
        r.v[i].lo = y->v[i].lo < x->v[i].lo ? EKSI_SONSUZ : x->v[i].lo;
        r.v[i].hi = y->v[i].hi > x->v[i].hi ? ARTI_SONSUZ : x->v[i].hi;
    }
    return r;
}
static ADurum daralt(const ADurum *x, const ADurum *y) {         /* x A y: yalniz sonsuz sinirlari iyilestir */
    if (x->ulasilmaz || y->ulasilmaz) return *y;
    ADurum r = *x;
    for (int i = 0; i < P.n; i++) {
        if (x->v[i].lo == EKSI_SONSUZ) r.v[i].lo = y->v[i].lo;
        if (x->v[i].hi == ARTI_SONSUZ) r.v[i].hi = y->v[i].hi;
    }
    return r;
}
static int esit(const ADurum *a, const ADurum *b) {
    if (a->ulasilmaz || b->ulasilmaz) return a->ulasilmaz == b->ulasilmaz;
    for (int i = 0; i < P.n; i++) if (a->v[i].lo != b->v[i].lo || a->v[i].hi != b->v[i].hi) return 0;
    return 1;
}
```

```c
/* ---- komutlarin soyut anlami ---- */
static int genisletme_acik = 1, daraltma_sayisi = 1;
static void kontrol(const Ifade *e, const ADurum *s, const char *ne, int satir) {
    if (sessiz) return;
    Aralik v = s->ulasilmaz ? aralik(1, 1) : soyut_hesapla(e, s);
    printf("satir %d: %s ", satir, ne); ifade_yaz(stdout, e);
    printf(": %s\n", v.lo == 1 ? "kanitlandi" : v.hi == 0 ? "HER ZAMAN YANLIS" : "kanitlanamadi");
}
static ADurum analiz(const Komut *k, ADurum s) {
    if (s.ulasilmaz) return s;
    switch (k->tur) {
    case K_ATLA: return s;
    case K_ATAMA: { Aralik v = soyut_hesapla(k->e, &s); s.v[k->d] = v; if (bos(v)) s.ulasilmaz = 1; return s; }
    case K_SIRA: return analiz(k->k2, analiz(k->k1, s));
    case K_EGER: {
        soyut_hesapla(k->e, &s);
        ADurum a = analiz(k->k1, suz(s, k->e, 1)), b = analiz(k->k2, suz(s, k->e, 0));
        return adurum_birlesim(a, &b);
    }
    case K_DOGRULA: kontrol(k->e, &s, "assert", k->satir); return suz(s, k->e, 1);
    case K_IKEN: {
        ADurum X = s;
        int tur = 0;
        sessiz++;
        for (;;) {                                               /* X = s |_| govde(X ve kosul) */
            ADurum govde = analiz(k->k1, suz(X, k->e, 1));
            ADurum Y = adurum_birlesim(s, &govde);
            tur++;
            if ((genisletme_acik && tur > 2) || tur > 1000) Y = genislet(&X, &Y);   /* iki tur dogrudan, sonra genislet */
            if (esit(&X, &Y)) break;
            X = Y;
            if (tur == 1000 && sessiz == 1) printf("dongu (satir %d): 1000 turda yakinsamadi, genisletmeye geciliyor\n", k->satir);
        }
        ADurum genis = X;
        for (int i = 0; i < daraltma_sayisi; i++) {
            ADurum govde = analiz(k->k1, suz(X, k->e, 1));
            ADurum Y = adurum_birlesim(s, &govde);
            X = daralt(&X, &Y);
        }
        sessiz--;
        if (!sessiz) {
            printf("dongu (satir %d): %d tur", k->satir, tur);
            if (daraltma_sayisi && !esit(&genis, &X)) { printf(", genisletme sonrasi "); adurum_yaz(stdout, &genis); printf("\n   daraltma sonrasi"); }
            printf(", basinda "); adurum_yaz(stdout, &X); printf("\n");
            if (k->degismez) kontrol(k->degismez, &X, "degismez", k->satir);
            analiz(k->k1, suz(X, k->e, 1));                     /* govdeyi son haliyle bir kez daha: uyarilar */
        }
        return suz(X, k->e, 0);
    }
    }
    return s;
}

void aralik_analizi(int genisletme, int daraltma) {
    genisletme_acik = genisletme; daraltma_sayisi = daraltma;
    ADurum s; memset(&s, 0, sizeof s);
    for (int i = 0; i < P.n; i++) s.v[i] = P.tip[i] == T_BOOL ? aralik(0, 1) : UST;
    if (P.on) s = suz(s, P.on, 1);
    printf("giris: "); adurum_yaz(stdout, &s); printf("\n");
    s = analiz(P.govde, s);
    printf("cikis: "); adurum_yaz(stdout, &s); printf("\n");
    if (P.son) kontrol(P.son, &s, "ensures", P.son->satir);
}
```

Döngü kolunda: ilk iki tur sade birleşim (küçük sabit sınırlı döngüler tam bulunsun diye), sonra genişletme; sabit noktadan sonra bir daraltma turu; en son, döngünün gövdesi bulunan değişmezle bir kez daha analiz ediliyor ve uyarılar yalnızca bu son turda basılıyor (yakınsama sırasındaki ara durumlardan yanlış alarm çıkmasın diye).

## 5. Analizörü çalıştırmak

```c
int i, x, y, n;
requires n >= 1;
i = 0;
x = 0;
while (i < 100) {
    i = i + 1;
    x = x + 2;
}
assert i == 100;
assert x >= 0;
y = 1000 / i;
y = 1000 / (i - n);
while (x < n) {
    x = x + 1;
}
assert x >= n;
```

```text
$ ./kucuk -aralik ornek/aralik.k
giris: {i=[-inf, +inf], x=[-inf, +inf], y=[-inf, +inf], n=[1, +inf]}
dongu (satir 5): 4 tur, genisletme sonrasi {i=[0, +inf], x=[0, +inf], y=[-inf, +inf], n=[1, +inf]}
   daraltma sonrasi, basinda {i=[0, 100], x=[0, +inf], y=[-inf, +inf], n=[1, +inf]}
satir 9: assert i == 100: kanitlandi
satir 10: assert x >= 0: kanitlandi
satir 12: sifira bolme olabilir (bolen [-inf, 99])
dongu (satir 13): 1 tur, basinda {i=100, x=[0, +inf], y=[-inf, +inf], n=[1, +inf]}
satir 16: assert x >= n: kanitlanamadi
cikis: {i=100, x=[1, +inf], y=[-inf, +inf], n=[1, +inf]}
```

- İlk döngü 4 turda yakınsadı: genişletme `i`'yi ve `x`'i [0, +∞]'a attı, daraltma `i`'yi [0, 100]'e geri çekti. Çıkışta `i < 100` yanlış olduğu için `i` = 100: `assert i == 100` **kanıtlandı**. `x` [0, +∞]'da kaldı; `x >= 0` da kanıtlandı.
- `1000 / i` uyarı vermedi: `i` = 100, bölen 0'ı içermiyor. `1000 / (i - n)` uyarı verdi: `n` ∈ [1, +∞], `i - n` ∈ [−∞, 99], 0'ı içeriyor. Gerçekten `n = 100` girdisinde sıfıra bölme var.
- İkinci döngünün sonundaki `assert x >= n` kanıtlanamadı, oysa doğru (döngü `x < n` yanlış olunca çıkıyor). Çıkışta `x` ∈ [1, +∞], `n` ∈ [1, +∞]; iki aralık `x ≥ n`'yi söyleyemiyor çünkü aralık alanı her değişkeni **ayrı ayrı** izliyor. Bu alanın en önemli sınırı: **ilişkisel değil**.

Genişletme ve daraltmanın etkisi:

```text
$ ./kucuk -aralik -daraltma=0 ornek/aralik.k
giris: {i=[-inf, +inf], x=[-inf, +inf], y=[-inf, +inf], n=[1, +inf]}
dongu (satir 5): 4 tur, basinda {i=[0, +inf], x=[0, +inf], y=[-inf, +inf], n=[1, +inf]}
satir 9: assert i == 100: kanitlanamadi
satir 10: assert x >= 0: kanitlandi
satir 12: sifira bolme olabilir (bolen [-inf, 99])
dongu (satir 13): 1 tur, basinda {i=100, x=[0, +inf], y=[-inf, +inf], n=[1, +inf]}
satir 16: assert x >= n: kanitlanamadi
cikis: {i=100, x=[1, +inf], y=[-inf, +inf], n=[1, +inf]}
$ ./kucuk -aralik -genisletme=yok ornek/aralik.k
giris: {i=[-inf, +inf], x=[-inf, +inf], y=[-inf, +inf], n=[1, +inf]}
dongu (satir 5): 1000 turda yakinsamadi, genisletmeye geciliyor
dongu (satir 5): 1002 tur, basinda {i=[0, 100], x=[0, +inf], y=[-inf, +inf], n=[1, +inf]}
satir 9: assert i == 100: kanitlandi
satir 10: assert x >= 0: kanitlandi
satir 12: sifira bolme olabilir (bolen [-inf, 99])
dongu (satir 13): 1 tur, basinda {i=100, x=[0, +inf], y=[-inf, +inf], n=[1, +inf]}
satir 16: assert x >= n: kanitlanamadi
cikis: {i=100, x=[1, +inf], y=[-inf, +inf], n=[1, +inf]}
```

Daraltma olmadan `i` [0, +∞]'da kaldı ve `i == 100` kanıtlanamadı. Genişletme olmadan ilk döngü yakınsamadı: `i` 101 turda [0, 100]'e oturuyor ama `x` her turda 2 artıp sonsuza dek büyüyor (aralık alanı `x`'in `i`'ye bağlı olduğunu bilmiyor). 1000 turdan sonra araç sağlamlık için genişletmeye geçiyor; bu güvenlik ağı olmadan analiz sonlanmazdı.

### Dizi sınırları

Faz 4'ten beri en sık hata türü sınır dışı erişim. Bir dizide dolaşan iki dizin:

```c
# a[0..9] dizisinde dolasan bir dizin: her erisimden once sinir denetimi kanitlanabilir mi?
int i, j, t;
i = 0;
t = 0;
while (i < 10) {
    assert 0 <= i && i < 10;
    j = 9 - i;
    assert 0 <= j && j < 10;
    t = t + i;
    i = i + 1;
}
assert i == 10;
```

```text
$ ./kucuk -aralik ornek/dizi.k
giris: {i=[-inf, +inf], j=[-inf, +inf], t=[-inf, +inf]}
dongu (satir 5): 4 tur, genisletme sonrasi {i=[0, +inf], j=[-inf, +inf], t=[0, +inf]}
   daraltma sonrasi, basinda {i=[0, 10], j=[-inf, +inf], t=[0, +inf]}
satir 6: assert 0 <= i && i < 10: kanitlandi
satir 8: assert 0 <= j && j < 10: kanitlandi
satir 12: assert i == 10: kanitlandi
cikis: {i=10, j=[-inf, +inf], t=[0, +inf]}
```

Üç `assert`'in üçü de kanıtlandı: `a[i]` ve `a[9 - i]` hiçbir girdide sınır dışına çıkamaz. Derleyicilerin sınır denetimi eleme optimizasyonları (Java ve Rust'ın çalışma zamanı denetimlerini kaldıranlar dahil) tam bu analizi yapıyor. Astrée (Cousot'ların ekibi, 2003'ten beri), Airbus A340 ve A380'in uçuş kontrol yazılımında hiçbir çalışma zamanı hatası olmadığını bu alanlar ve çok daha zengin olanlarıyla ispatladı.

### İlişkisel olmayan alanın sınırı

```text
$ ./kucuk -aralik ornek/bolme.k
giris: {x=[0, +inf], y=[1, +inf], q=[-inf, +inf], r=[-inf, +inf]}
dongu (satir 5): 4 tur, basinda {x=[0, +inf], y=[1, +inf], q=[0, +inf], r=[-inf, +inf]}
satir 5: degismez x == q * y + r && r >= 0: kanitlanamadi
cikis: {x=[0, +inf], y=[1, +inf], q=[0, +inf], r=[-inf, +inf]}
satir 11: ensures x == q * y + r && 0 <= r && r < y: kanitlanamadi
```

Ders 17.10'da Z3 ile ispatladığımız bölme programının değişmezi `x == q * y + r && r >= 0` aralıklarla ifade bile edilemiyor; `r >= 0` bile kayboldu (`r - y`'nin alt sınırı, `y`'nin üst sınırı sonsuz olduğu için −∞). Bunun için ilişkisel alanlar var: **sekizgenler** (octagon; Miné, 2006) $\pm x \pm y \le c$ biçimindeki kısıtları, **çokyüzlüler** (polyhedra; Cousot ve Halbwachs, 1978) her doğrusal eşitsizliği izliyor. Kesinlik arttıkça maliyet de artıyor: aralıklar değişken başına O(1), sekizgenler O(*n*²) bellek ve O(*n*³) işlem, çokyüzlüler en kötü durumda üstel.

## 6. Faz 16, yeniden

Faz 16'daki analizlerin her biri bir soyut yorumlama:

| Faz 16 analizi | Soyut alan | Somut özellik |
| --- | --- | --- |
| Canlılık (16.5) | değişken kümeleri, ∪ | "bu değişken ileride okunabilir" (geri yönlü) |
| Sabit yayılımı / SCCP (16.12) | {⊤, sabitler, ⊥} her değişken için | "bu değişken her zaman bu sabit" |
| Erişen tanımlar (16.6) | tanım kümeleri | "bu tanım buraya ulaşabilir" |
| Takma ad analizi (16.20) | işaretçi başına nesne kümeleri | "bu işaretçi şunları gösterebilir" |

SCCP'nin üç seviyeli kafesi, aralık alanının `[c, c]` dışındaki her şeyi ⊤'a atan kaba bir hali; yüksekliği sonlu olduğu için genişletme gerekmiyordu. Ders 16.12'nin sonunda "aralıklarla daha fazla dal katlanabilir ama sonlanma için widening gerekir" demiştik; bu ders o cümlenin açılımı. Faz 16'daki "her analiz için ayrı doğruluk argümanı" yerine soyut yorumlamada tek bir teorem var: soyut işlemler sağlamsa ve sabit nokta (genişletmeyle) bir üst yaklaşımsa, analizin her söylediği bütün çalıştırmalar için doğru.

Ders 17.10 ile karşılaştırma da öğretici. wp/VC yaklaşımı **kesin** (Z3 bir şey ispatlarsa doğru, ispatlayamazsa karşı örnek veriyor) ama kullanıcıdan döngü değişmezi istiyor. Soyut yorumlama değişmezi **kendisi buluyor** (döngü başındaki soyut durum bir değişmez) ama yalnızca alanın ifade edebildiği kadarını. Gerçek araçlar ikisini birleştiriyor: soyut yorumlamayla bulunan değişmezler VC üretecine veriliyor (Frama-C'nin EVA ve WP eklentileri).

---

## Alıştırmalar

**1** – İşaret alanında çarpma ve toplama tablolarını yaz. `+` ile `−`'nin toplamı nedir? Bu alan `x = -3; y = x * x;` için `y` hakkında ne söyleyebilir?

**2** – `i = 0; while (i != 100) i = i + 2;` için aralık analizi döngü başında ne bulur? Daraltma `i`'yi sınırlayabilir mi? Neden?

**3** – Genişletmeyi "iki tur gecikmeli" yapmak yerine hemen ilk turda uygulasaydık `aralik.k`'deki sonuçlar değişir miydi?

**4** – `assert x >= n`'i (Bölüm 5) kanıtlamak için hangi ilişkisel kısıt gerekiyor? Sekizgenler bunu ifade edebilir mi?

<details>
<summary>Cevaplar</summary>

**1** – Çarpma: aynı işaretler +, farklı işaretler −, 0 ile her şey 0, ⊤ ile (0 hariç) ⊤. Toplama: + + + = +, − + − = −, + + − = ⊤, 0 + *a* = *a*. `y = x * x`, `x` = − olduğu için `y` = +: kesin pozitif. Aralık alanı burada daha kesin ([9, 9]).

**2** – Döngü başında genişletmeden sonra [0, +∞]. Koşul `i != 100` olduğu için süzme bir aralıktan yalnızca tam uçtaki 100'ü atabilir; üst sınırı sonsuz bir aralıktan hiçbir şey atamıyor. Daraltma da [0, +∞]'da kalıyor. Çıkışta ise `!(i != 100)` süzmesi `i`'yi tam 100'e indiriyor (araç `cikis: {i=100}` yazıyor): çıkış koşulu bir eşitlik olduğu için. Gerçekte `i` hep çift ve 100'e ulaşınca duruyor; bunu görmek için **uyum** (congruence) alanı (`i ≡ 0 mod 2`) ve ilişkisel bilgi gerekiyor.

**3** – `aralik.k`'de sonuçlar değişmiyor, yalnızca ilk döngü 4 yerine 2 turda yakınsıyor (kodda `tur > 2`'yi `tur > 0` yapıp denendi): zaten ilk iki turda kararlı bir sınır bulunmuyor ve daraltma sonradan `i`'yi düzeltiyor. Gecikme, `i = 0; while (i < 3) ...` gibi küçük döngülerde genişletmeye gerek kalmadan kesin sınırları bulmaya yarıyor; daraltmanın bulamadığı durumlarda (koşul süzmesi olmayan değişkenler) fark yaratıyor.

**4** – Döngü çıkışında `x - n >= 0`. Bu, sekizgenlerin `x - n ≥ 0` biçimindeki bir kısıtı: evet, ifade edebiliyorlar. Döngü başında `x - n ≤ 0` ya da `x ≤ n` gibi bir değişmez de gerekmiyor; çıkış süzmesi `x ≥ n`'yi doğrudan ekliyor.

</details>

---

## Kaynaklar

- Patrick Cousot ve Radhia Cousot, "Abstract Interpretation: A Unified Lattice Model for Static Analysis of Programs by Construction or Approximation of Fixpoints", *POPL* 1977.
- Patrick Cousot ve Nicolas Halbwachs, "Automatic Discovery of Linear Restraints Among Variables of a Program", *POPL* 1978.
- Xavier Rival ve Kwangkeun Yi, *Introduction to Static Analysis: An Abstract Interpretation Perspective*, MIT Press, 2020, Bölüm 3–5.
- Antoine Miné, "The Octagon Abstract Domain", *Higher-Order and Symbolic Computation* 19(1), 2006.
- Bruno Blanchet, Patrick Cousot, Radhia Cousot ve diğerleri, "A Static Analyzer for Large Safety-Critical Software", *PLDI* 2003 (Astrée).
- Flemming Nielson, Hanne Riis Nielson ve Chris Hankin, *Principles of Program Analysis*, Springer, 1999, Bölüm 4.

**Sıradaki ders:** Faz projesi. Kucuk için tip denetleyicisi, küçük adım yorumlayıcısı ve Hoare tabanlı doğrulama koşulu üretecini tek bir araçta birleştirmek; bir dizi programda üç aşamayı birlikte çalıştırmak; aracın tam kaynağı.
