---
title: "17.7 İşlemsel semantik: büyük adım"
description: "Bir komutu başlangıç durumundan bitiş durumuna tek bir ilişkiyle bağlamak: Kucuk için büyük adım (doğal) semantik kuralları ve türetme ağaçları; küçük ve büyük adımın denkliği ve 127 girdide sınanması; ıraksama ile takılmanın büyük adımda ayırt edilememesi; fonksiyonlu bir dilde (Fun) ortam modeli, kapanışlar, let rec; statik ve dinamik kapsam ve yukarı fonksiyon argümanı (funarg) sorunu."
---

Ders 17.6'daki küçük adım semantiği her hesaplama adımını ayrı yazıyordu: `skip`'leri atmak, döngüyü `if`'e açmak, bir değişkeni okumak birer adımdı. Çoğu zaman bu ayrıntı gereksiz: bir komut için sorduğumuz tek şey "bu durumda başlarsa hangi durumda biter?". **Büyük adım** semantiği (Kahn'ın "natural semantics"i, 1987) tam bunu tanımlıyor:

$$
\langle S, \sigma \rangle \Downarrow \sigma'
$$

"*S*, σ'da başlarsa σ''de biter." Ara yapılandırmalar yok. Kurallar ağaç yorumlayıcısının (Faz 15'teki `yorumla.c`) matematiksel hali; Faz 15'te farkında olmadan büyük adım semantiği yazmıştık.

---

## 1. Kucuk için kurallar

İfadeler için $\langle e, \sigma \rangle \Downarrow v$ (ifade bir değere hesaplanır):

$$
\langle n, \sigma \rangle \Downarrow n
\qquad
\frac{}{\langle x, \sigma \rangle \Downarrow \sigma(x)}
\qquad
\frac{\langle e_1, \sigma \rangle \Downarrow v_1 \quad \langle e_2, \sigma \rangle \Downarrow v_2}{\langle e_1 \oplus e_2, \sigma \rangle \Downarrow v_1 \mathbin{\hat\oplus} v_2}
\qquad
\frac{\langle e_1, \sigma \rangle \Downarrow \texttt{false}}{\langle e_1 \mathbin{\&\&} e_2, \sigma \rangle \Downarrow \texttt{false}}
$$

Komutlar:

$$
\langle \texttt{skip}, \sigma \rangle \Downarrow \sigma\ \ \textsc{B-Atla}
\qquad
\frac{\langle e, \sigma \rangle \Downarrow v}{\langle x = e, \sigma \rangle \Downarrow \sigma[x \mapsto v]}\ \textsc{B-Atama}
\qquad
\frac{\langle S_1, \sigma \rangle \Downarrow \sigma' \quad \langle S_2, \sigma' \rangle \Downarrow \sigma''}{\langle S_1; S_2, \sigma \rangle \Downarrow \sigma''}\ \textsc{B-Sira}
$$

$$
\frac{\langle b, \sigma \rangle \Downarrow \texttt{true} \quad \langle S_1, \sigma \rangle \Downarrow \sigma'}{\langle \texttt{if}\ (b)\ S_1\ \texttt{else}\ S_2, \sigma \rangle \Downarrow \sigma'}\ \textsc{B-Eger-D}
\qquad
(\textsc{B-Eger-Y} \text{ simetrik})
$$

$$
\frac{\langle b, \sigma \rangle \Downarrow \texttt{true} \quad \langle S, \sigma \rangle \Downarrow \sigma' \quad \langle \texttt{while}\ (b)\ S, \sigma' \rangle \Downarrow \sigma''}{\langle \texttt{while}\ (b)\ S, \sigma \rangle \Downarrow \sigma''}\ \textsc{B-Iken-D}
\qquad
\frac{\langle b, \sigma \rangle \Downarrow \texttt{false}}{\langle \texttt{while}\ (b)\ S, \sigma \rangle \Downarrow \sigma}\ \textsc{B-Iken-Y}
$$

B-Sira küçük adımdaki iki kuralın (S-Sira, S-Sira-Atla) yerini tek başına alıyor: "önce *S*₁'i bitir, çıkan durumda *S*₂'yi bitir". B-Iken-D'nin üçüncü öncülü yine `while`'ın kendisi; ama bu sefer bir sonraki durumda. Küçük adımdaki gibi bir açılım yok, döngünün bir turu ve "geri kalanı" iki öncül.

## 2. Türetme ağaçları

$\langle S, \sigma \rangle \Downarrow \sigma'$ bir **yargı**; doğru olduğunu göstermek için kurallardan bir ağaç kurmak gerekiyor. Ağacın kökü yargının kendisi, yaprakları aksiyomlar (B-Atla, B-Iken-Y, öncülü olmayan ifade kuralları). Yorumlayıcı bu ağacı kurarken yazabiliyor; her satır bir yargı, girinti ağaçtaki derinlik, öncüller sonucun altında:

```text
$ ./kucuk -turetim -g n=1 ornek/toplam.k
⟨S1; S2, {n=1}⟩ ⇓ {n=1, i=1, s=0}   (B-SIRA)
  ⟨i = 0, {n=1}⟩ ⇓ {n=1, i=0}   (B-ATAMA; 0 ⇓ 0)
  ⟨S1; S2, {n=1, i=0}⟩ ⇓ {n=1, i=1, s=0}   (B-SIRA)
    ⟨s = 0, {n=1, i=0}⟩ ⇓ {n=1, i=0, s=0}   (B-ATAMA; 0 ⇓ 0)
    ⟨while (i < n) {..}, {n=1, i=0, s=0}⟩ ⇓ {n=1, i=1, s=0}   (B-IKEN-D)
      ⟨S1; S2, {n=1, i=0, s=0}⟩ ⇓ {n=1, i=1, s=0}   (B-SIRA)
        ⟨s = s + i, {n=1, i=0, s=0}⟩ ⇓ {n=1, i=0, s=0}   (B-ATAMA; s + i ⇓ 0)
        ⟨i = i + 1, {n=1, i=0, s=0}⟩ ⇓ {n=1, i=1, s=0}   (B-ATAMA; i + 1 ⇓ 1)
      ⟨while (i < n) {..}, {n=1, i=1, s=0}⟩ ⇓ {n=1, i=1, s=0}   (B-IKEN-Y)
son durum {n=1, i=1, s=0}
```

(`S1; S2`, bir sıra komutunun kısaltması; ifade yargıları her atamanın yanına sığdırıldı.) `n = 1` için ağaçta 9 yargı var; küçük adım aynı programı 23 adımda çalıştırıyordu. Ağacın şekli programın şeklini izliyor: B-Iken-D'nin altında gövde (B-Sira) ve döngünün geri kalanı (yine bir `while` yargısı) kardeş; döngü her turda ağacı bir kat derinleştiriyor. `n = 2` için:

```text
$ ./kucuk -turetim -g n=2 ornek/toplam.k
⟨S1; S2, {n=2}⟩ ⇓ {n=2, i=2, s=1}   (B-SIRA)
  ⟨i = 0, {n=2}⟩ ⇓ {n=2, i=0}   (B-ATAMA; 0 ⇓ 0)
  ⟨S1; S2, {n=2, i=0}⟩ ⇓ {n=2, i=2, s=1}   (B-SIRA)
    ⟨s = 0, {n=2, i=0}⟩ ⇓ {n=2, i=0, s=0}   (B-ATAMA; 0 ⇓ 0)
    ⟨while (i < n) {..}, {n=2, i=0, s=0}⟩ ⇓ {n=2, i=2, s=1}   (B-IKEN-D)
      ⟨S1; S2, {n=2, i=0, s=0}⟩ ⇓ {n=2, i=1, s=0}   (B-SIRA)
        ⟨s = s + i, {n=2, i=0, s=0}⟩ ⇓ {n=2, i=0, s=0}   (B-ATAMA; s + i ⇓ 0)
        ⟨i = i + 1, {n=2, i=0, s=0}⟩ ⇓ {n=2, i=1, s=0}   (B-ATAMA; i + 1 ⇓ 1)
      ⟨while (i < n) {..}, {n=2, i=1, s=0}⟩ ⇓ {n=2, i=2, s=1}   (B-IKEN-D)
        ⟨S1; S2, {n=2, i=1, s=0}⟩ ⇓ {n=2, i=2, s=1}   (B-SIRA)
          ⟨s = s + i, {n=2, i=1, s=0}⟩ ⇓ {n=2, i=1, s=1}   (B-ATAMA; s + i ⇓ 1)
          ⟨i = i + 1, {n=2, i=1, s=1}⟩ ⇓ {n=2, i=2, s=1}   (B-ATAMA; i + 1 ⇓ 2)
        ⟨while (i < n) {..}, {n=2, i=2, s=1}⟩ ⇓ {n=2, i=2, s=1}   (B-IKEN-Y)
son durum {n=2, i=2, s=1}
```

Kod, kuralların birebir çevirisi; her `case` bir kural, öncüller özyinelemeli çağrılar:

```c
/* ---- komut: <S, s> asagi s'  (1 tamam, 0 hata, -1 adim siniri) ---- */
static long yakit;
static int calistir(const Komut *k, Durum *s, int d) {
    Deger v;
    Durum once;
    if (turet) once = *s;
    int ben = turet ? satir_ayir() : 0;
    char not[128] = "";
    const char *kural = "";
    if (--yakit < 0) return -1;
    switch (k->tur) {
    case K_ATLA: kural = "B-ATLA"; break;
    case K_ATAMA:
        if (!ifade_hesapla(k->e, s, &v)) { hata_satiri = k->satir; return 0; }
        s->v[k->d] = v;
        kural = "B-ATAMA";
        if (turet) {
            char *buf; size_t n; FILE *o = open_memstream(&buf, &n);
            ifade_yaz(o, k->e); fputs(" " ASAGI " ", o);
            if (v.tip == T_BOOL) fputs(v.n ? "true" : "false", o); else fprintf(o, "%lld", v.n);
            fclose(o); snprintf(not, sizeof not, "%s", buf); free(buf);
        }
        break;
    case K_SIRA: {
        int r = calistir(k->k1, s, d + 1);
        if (r <= 0) return r;
        if ((r = calistir(k->k2, s, d + 1)) <= 0) return r;
        kural = "B-SIRA";
        break;
    }
    case K_EGER: {
        if (!ifade_hesapla(k->e, s, &v)) { hata_satiri = k->satir; return 0; }
        if (v.tip != T_BOOL) { neden = "kosul mantik degil"; hata_satiri = k->satir; return 0; }
        int r = calistir(v.n ? k->k1 : k->k2, s, d + 1);
        if (r <= 0) return r;
        kural = v.n ? "B-EGER-D" : "B-EGER-Y";
        break;
    }
    case K_IKEN:
        if (denetim && k->degismez && !kosul_dogru(k->degismez, s, "dongu degismezi bozuldu", k->satir)) return 0;
        if (!ifade_hesapla(k->e, s, &v)) { hata_satiri = k->satir; return 0; }
        if (v.tip != T_BOOL) { neden = "kosul mantik degil"; hata_satiri = k->satir; return 0; }
        if (v.n && !turet) {             /* agac yazilmiyorsa ayni kural dongu olarak: yigin derinlesmez */
            for (;;) {
                int r = calistir(k->k1, s, d + 1);
                if (r <= 0) return r;
                if (--yakit < 0) return -1;
                if (denetim && k->degismez && !kosul_dogru(k->degismez, s, "dongu degismezi bozuldu", k->satir)) return 0;
                if (!ifade_hesapla(k->e, s, &v)) { hata_satiri = k->satir; return 0; }
                if (v.tip != T_BOOL) { neden = "kosul mantik degil"; hata_satiri = k->satir; return 0; }
                if (!v.n) break;
            }
            kural = "B-IKEN-D";
        } else if (v.n) {                /* B-IKEN-D: govde, sonra ayni dongu yeni durumda */
            int r = calistir(k->k1, s, d + 1);
            if (r <= 0) return r;
            if ((r = calistir(k, s, d + 1)) <= 0) return r;
            kural = "B-IKEN-D";
        } else kural = "B-IKEN-Y";
        break;
    case K_DOGRULA:
        if (!kosul_dogru(k->e, s, "assert yanlis", k->satir)) return 0;
        kural = "B-DOGRULA";
        break;
    }
    if (turet) satir_doldur(ben, d, k, &once, s, kural, not[0] ? not : NULL);
    return 1;
}

int buyuk_calistir(Durum *s, int turetim, int denetle, long sinir) {
    turet = turetim; denetim = denetle; yakit = sinir; satir_sayisi = 0;
    if (denetim && P.on && !kosul_dogru(P.on, s, "on kosul saglanmiyor", 0)) return 3;
    int r = calistir(P.govde, s, 0);
    if (r == 1 && denetim && P.son && !kosul_dogru(P.son, s, "son kosul bozuldu", 0)) r = 0;
    if (turet) {
        for (int i = 0; i < satir_sayisi && i < 4096; i++) if (satirlar[i]) { printf("%s\n", satirlar[i]); free(satirlar[i]); }
    }
    return r == 1 ? 0 : r == 0 ? 1 : 2;
}
const char *buyuk_neden(void) { return neden; }
int buyuk_satir(void) { return hata_satiri; }
```

Türetme ağacı yazılmadığında B-Iken-D döngüyle uygulanıyor (yığını derinleştirmemek için): özyinelemenin kuyruk çağrısı olduğu yerlerde aynı kural bir `for` olarak yazılabiliyor. Ağaç yazılırken ise kural birebir özyineleme olarak çalışıyor. Bu, Faz 16'daki kuyruk çağrısı optimizasyonunun semantik düzeydeki karşılığı.

## 3. İki semantik aynı şeyi mi söylüyor?

**Teorem.** Her *S*, σ, σ' için: $\langle S, \sigma \rangle \Downarrow \sigma'$ ancak ve ancak $\langle S, \sigma \rangle \to^* \langle \texttt{skip}, \sigma' \rangle$.

**İspatın taslağı.** (⇒) Büyük adım türetmesi üzerine tümevarım. B-Sira için: hipotezden $\langle S_1, \sigma \rangle \to^* \langle \texttt{skip}, \sigma' \rangle$; S-Sira'yı bu dizinin her adımına uygulayınca $\langle S_1; S_2, \sigma \rangle \to^* \langle \texttt{skip}; S_2, \sigma' \rangle$, sonra S-Sira-Atla ve *S*₂'nin dizisi. B-Iken-D için: S-Iken ile açılıp B-Eger-D ve B-Sira'nın durumuna dönüşüyor. (⇐) Küçük adım dizisinin uzunluğu üzerine tümevarım; anahtar önsav: $\langle S_1; S_2, \sigma \rangle \to^k \langle \texttt{skip}, \sigma'' \rangle$ ise dizi, *S*₁'in bittiği bir σ' noktasından ikiye bölünebilir. Tam ispat Nielson ve Nielson'un 2.4. bölümünde.

Teoremi kanıtlamak yerine burada sınıyoruz: aynı programı iki yorumlayıcıyla birçok girdide çalıştırıp son durumları karşılaştıran bir betik:

```text
$ python3 denklik.py ornek/obeb.k a b 0 8
81 girdi: 65 ayni son durum, 16 ikisinde de sonuc yok, 0 fark
$ python3 denklik.py ornek/toplam.k n -5 40
46 girdi: 46 ayni son durum, 0 ikisinde de sonuc yok, 0 fark
```

Öklid programı (Ders 17.8'de ayrıntılı) 16 girdide sonlanmıyor (`a` ya da `b` sıfır, ötekisi değil); bu girdilerde iki yorumlayıcı da adım sınırına takılıyor. Teoremin söylediği de bu: biri sonuç veriyorsa öteki aynı sonucu veriyor, biri vermiyorsa öteki de vermiyor.

### Büyük adımın kör noktası

Büyük adım semantiğinde "sonuç yok" iki farklı şey olabilir: program sonsuza dek çalışıyor (türetme ağacı sonsuz olurdu) ya da takılıyor (bir öncül sağlanamıyor: tanımsız değişken, sıfıra bölme). İkisinde de $\langle S, \sigma \rangle \Downarrow \sigma'$ olan bir σ' yok; semantik ikisini ayırt edemiyor. Küçük adımda ise ayrımı görmek kolay: ya sonsuz bir dizi var ya da sonlu bir dizi takılmış bir yapılandırmada bitiyor. Ders 17.11'deki "iyi tipli programlar takılmaz" teoremi bu yüzden küçük adımla ifade ediliyor. Büyük adımda bunu söylemek için ya kurallara açık bir `hata` sonucu eklemek ya da ıraksamayı ayrı, **ortümevarımsal** (coinductive) bir ilişkiyle tanımlamak gerekiyor (Leroy ve Grall, 2009; CompCert derleyicisinin doğruluk ispatı bu yolu kullanıyor).

## 4. Ortam ve kapanışlar: Fun dili

Kucuk'ta fonksiyon yok. Fonksiyonlar gelince yeni bir soru doğuyor: bir fonksiyonun gövdesindeki serbest değişkenler **hangi** değeri alır? Bunu bir dil üzerinde görmek için bu fazın ikinci dilini kullanıyoruz: **Fun**, ML'e benzeyen küçük bir dil (aracı `fun`; Ders 17.11–17.15'te tipleri eklenecek):

```text
e ::= n | true | false | x | fun x -> e | e e | let x = e in e | let rec f x = e in e
    | if e then e else e | e + e | e - e | e * e | e < e | e = e
    | (e, e) | fst e | snd e | inl e | inr e | case e of inl x -> e | inr y -> e
```

Ders 17.2'deki yerine koyma yerine burada bir **ortam** (environment) kullanıyoruz: değişken adlarından değerlere bir liste, ρ. Yargı $\rho \vdash e \Downarrow v$: "ρ ortamında *e*, *v*'ye hesaplanır". Fonksiyonun değeri bir **kapanış**: gövde ile tanımlandığı andaki ortamın çifti.

$$
\rho \vdash x \Downarrow \rho(x)
\qquad
\rho \vdash \texttt{fun}\ x \to e \Downarrow \langle \texttt{fun}\ x \to e,\ \rho \rangle
$$

$$
\frac{\rho \vdash e_1 \Downarrow \langle \texttt{fun}\ x \to e,\ \rho' \rangle \quad \rho \vdash e_2 \Downarrow v_2 \quad \rho'[x \mapsto v_2] \vdash e \Downarrow v}{\rho \vdash e_1\ e_2 \Downarrow v}
\qquad
\frac{\rho \vdash e_1 \Downarrow v_1 \quad \rho[x \mapsto v_1] \vdash e_2 \Downarrow v}{\rho \vdash \texttt{let}\ x = e_1\ \texttt{in}\ e_2 \Downarrow v}
$$

Uygulama kuralındaki kritik ayrıntı: gövde $\rho'$'da, yani **kapanışın** ortamında hesaplanıyor; çağıranın ortamı ρ hiç kullanılmıyor. Kod:

```c
/* ---- buyuk adim: ortam ve kapanislar (Ders 17.7) ---- */
typedef enum { V_SAYI, V_MANTIK, V_KAPANIS, V_CIFT, V_INL, V_INR } DTur;
typedef struct Ortam Ortam;
typedef struct Deger {
    DTur tur;
    long long n;
    const Ifade *f;            /* V_KAPANIS: E_FUN ya da E_LETREC dugumu */
    Ortam *o;                  /* V_KAPANIS: tanimlandigi ortam */
    struct Deger *a, *b;
} Deger;
struct Ortam { const char *ad; Deger *v; Ortam *once; };
static int dinamik = 0;        /* 1: govde cagiranin ortaminda hesaplanir */
static long kapanis_sayisi, uygulama_sayisi;

static Deger *deger(DTur t) { Deger *v = calloc(1, sizeof *v); v->tur = t; return v; }
static Ortam *genislet(Ortam *o, const char *ad, Deger *v) { Ortam *r = malloc(sizeof *r); r->ad = ad; r->v = v; r->once = o; return r; }
static Deger *bul(Ortam *o, const char *ad) {
    for (; o; o = o->once) if (!strcmp(o->ad, ad)) return o->v;
    hata("baglanmamis degisken: %s", ad);
    return NULL;
}

static Deger *hesapla(const Ifade *e, Ortam *o);
static Deger *uygula(Deger *f, Deger *a, Ortam *cagiran) {
    if (f->tur != V_KAPANIS) hata("fonksiyon olmayan bir deger uygulandi");
    uygulama_sayisi++;
    const Ifade *fn = f->f;
    Ortam *taban = dinamik ? cagiran : f->o;               /* statik: kapanisin ortami; dinamik: cagiranin */
    if (fn->tur == E_FUN) return hesapla(fn->a, genislet(taban, fn->ad, a));
    /* let rec f x = govde: kapanis kendi adini da baglar */
    return hesapla(fn->a, genislet(genislet(taban, fn->ad, f), fn->ad2, a));
}
static long long aritmetik(int op, Deger *a, Deger *b, DTur *t) {
    if (a->tur != V_SAYI || b->tur != V_SAYI) hata("'%c' iki tamsayi ister", op);
    *t = op == '<' || op == '=' ? V_MANTIK : V_SAYI;
    switch (op) {
    case '+': return a->n + b->n;
    case '-': return a->n - b->n;
    case '*': return a->n * b->n;
    case '<': return a->n < b->n;
    default: return a->n == b->n;
    }
}
static Deger *hesapla(const Ifade *e, Ortam *o) {
    Deger *v, *a, *b;
    switch (e->tur) {
    case E_SAYI: v = deger(V_SAYI); v->n = e->n; return v;                    /* n asagi n */
    case E_MANTIK: v = deger(V_MANTIK); v->n = e->n; return v;
    case E_DEG: return bul(o, e->ad);                                         /* o(x) */
    case E_FUN: v = deger(V_KAPANIS); v->f = e; v->o = o; kapanis_sayisi++; return v;   /* <fun, o> */
    case E_UYG: a = hesapla(e->a, o); b = hesapla(e->b, o); return uygula(a, b, o);
    case E_LET: return hesapla(e->b, genislet(o, e->ad, hesapla(e->a, o)));
    case E_LETREC:
        v = deger(V_KAPANIS); v->f = e; v->o = o; kapanis_sayisi++;
        return hesapla(e->b, genislet(o, e->ad, v));
    case E_EGER:
        a = hesapla(e->a, o);
        if (a->tur != V_MANTIK) hata("if kosulu mantik degil");
        return hesapla(a->n ? e->b : e->c, o);
    case E_OP: {
        a = hesapla(e->a, o); b = hesapla(e->b, o);
        DTur t; long long n = aritmetik(e->op, a, b, &t);
        v = deger(t); v->n = n; return v;
    }
    case E_CIFT: v = deger(V_CIFT); v->a = hesapla(e->a, o); v->b = hesapla(e->b, o); return v;
    case E_FST: case E_SND:
        a = hesapla(e->a, o);
        if (a->tur != V_CIFT) hata("fst/snd cift ister");
        return e->tur == E_FST ? a->a : a->b;
    case E_INL: case E_INR: v = deger(e->tur == E_INL ? V_INL : V_INR); v->a = hesapla(e->a, o); return v;
    case E_CASE:
        a = hesapla(e->a, o);
        if (a->tur == V_INL) return hesapla(e->b, genislet(o, e->ad, a->a));
        if (a->tur == V_INR) return hesapla(e->c, genislet(o, e->ad2, a->a));
        hata("case inl/inr ister");
    }
    return NULL;
}

/* kapanis yazarken yalniz govdede serbest gecen degiskenlerin degerleri */
static int serbest(const Ifade *e, const char *x) {
    switch (e->tur) {
    case E_DEG: return !strcmp(e->ad, x);
    case E_SAYI: case E_MANTIK: return 0;
    case E_FUN: return strcmp(e->ad, x) && serbest(e->a, x);
    case E_LET: return serbest(e->a, x) || (strcmp(e->ad, x) && serbest(e->b, x));
    case E_LETREC: return strcmp(e->ad, x) && ((strcmp(e->ad2, x) && serbest(e->a, x)) || serbest(e->b, x));
    case E_CASE: return serbest(e->a, x) || (strcmp(e->ad, x) && serbest(e->b, x)) || (strcmp(e->ad2, x) && serbest(e->c, x));
    default: return (e->a && serbest(e->a, x)) || (e->b && serbest(e->b, x)) || (e->c && serbest(e->c, x));
    }
}
static void deger_yaz(FILE *o, const Deger *v, int derinlik) {
    switch (v->tur) {
    case V_SAYI: fprintf(o, "%lld", v->n); return;
    case V_MANTIK: fputs(v->n ? "true" : "false", o); return;
    case V_CIFT: fputc('(', o); deger_yaz(o, v->a, derinlik); fputs(", ", o); deger_yaz(o, v->b, derinlik); fputc(')', o); return;
    case V_INL: case V_INR: fputs(v->tur == V_INL ? "inl " : "inr ", o); deger_yaz(o, v->a, derinlik); return;
    case V_KAPANIS: {
        const Ifade *f = v->f;
        fputs("<kapanis ", o);
        if (f->tur == E_FUN) yaz(o, f, 0); else { fprintf(o, "%s = fun %s -> ", f->ad, f->ad2); yaz(o, f->a, 0); }
        if (derinlik > 2) { fputs(" | ...>", o); return; }
        int ilk = 1;
        const Ifade *govde = f->tur == E_FUN ? f : f->a;
        for (Ortam *e = v->o; e; e = e->once) {
            int gizli = 0;                                  /* daha yakin ayni adli baglama golgelenmis mi */
            for (Ortam *q = v->o; q != e; q = q->once) if (!strcmp(q->ad, e->ad)) gizli = 1;
            if (gizli || !serbest(govde, e->ad) || (f->tur == E_LETREC && (!strcmp(e->ad, f->ad) || !strcmp(e->ad, f->ad2)))) continue;
            fprintf(o, "%s%s=", ilk ? " | " : ", ", e->ad);
            deger_yaz(o, e->v, derinlik + 1);
            ilk = 0;
        }
        fputc('>', o);
        return;
    }
    }
}
```

`let rec f x = e1 in e2`, kendi adını da bağlayan bir kapanış kuruyor: `uygula` bir `E_LETREC` kapanışını çağırırken ortama önce *f*'nin kendisini, sonra *x*'i ekliyor. Ders 17.3'teki Y kombinatörüne gerek kalmadı; özyineleme dilin içinde.

```text
$ ./fun ornek/fakt.fun
deger: 3628800   (1 kapanis, 11 uygulama)
```

Kapanışlar değer olarak dönebiliyor; her biri kendi ortamını taşıyor:

```text
(* her cagri kendi n'sini hatirlayan yeni bir fonksiyon dondurur *)
let toplayici = fun n -> fun x -> x + n in
let bes_ekle = toplayici 5 in
let on_ekle = toplayici 10 in
(bes_ekle 1, on_ekle 1)
```

```text
$ ./fun ornek/toplayici.fun
deger: (6, 11)   (3 kapanis, 4 uygulama)
```

`toplayici 5` ve `toplayici 10` aynı gövdeye sahip iki farklı kapanış; biri `n = 5`, öteki `n = 10` taşıyor. Bir kapanışı yazdırınca gövdesi ve yakaladığı değişkenler görünüyor:

```text
let bilesk = fun f -> fun g -> fun x -> f (g x) in
let iki_kat = fun x -> x * 2 in
let bir_ekle = fun x -> x + 1 in
bilesk iki_kat bir_ekle
```

```text
$ ./fun ornek/bilesk.fun
deger: <kapanis fun x -> f (g x) | g=<kapanis fun x -> x + 1>, f=<kapanis fun x -> x * 2>>   (5 kapanis, 2 uygulama)
```

C'de bunun karşılığı Faz 13'te gördüğümüz lambda nesneleri (yakalanan değişkenler yapının alanları) ya da C'de elle yazılan "fonksiyon işaretçisi + `void *` bağlam" çifti (`qsort_r`, sinyal işleyicileri). Faz 20'de Fun benzeri bir dili C'ye derlerken kapanışları tam bu çiftlere çevireceğiz (kapanış dönüşümü).

## 5. Statik ve dinamik kapsam

Kapanışın ortamı yerine çağıranın ortamını kullansaydık ne olurdu? Bu **dinamik kapsam**: bir değişken, programın metninde değil, çalışma anındaki çağrı zincirinde en yakın bağlamaya bakılarak bulunuyor. Eski Lisp'ler, Emacs Lisp (varsayılan olarak 2012'ye kadar), Bash'in `local` değişkenleri, Perl'ün `local`'i böyle çalışıyor. `fun`'da tek satırlık bir fark (`uygula`'daki `taban`):

```text
(* f tanimlandiginda x = 1; cagrildiginda x = 100 *)
let x = 1 in
let f = fun y -> x + y in
let x = 100 in
f 10
```

```text
$ ./fun ornek/kapsam.fun
deger: 11   (1 kapanis, 1 uygulama)
$ ./fun -dinamik ornek/kapsam.fun
deger: 110   (1 kapanis, 1 uygulama, dinamik kapsam)
```

Statik kapsamda `f`'nin içindeki `x`, `f` tanımlanırken görünen `x` (1). Dinamik kapsamda çağrı anındaki `x` (100). Dinamik kapsamın iki sorunu:

**Fonksiyonların anlamı çağrıldıkları yere bağlı.** Bir fonksiyonu yazan kişi, gövdedeki adların ne anlama geleceğini bilemiyor:

```text
(* dinamik kapsamda fonksiyonun icindeki n, cagiranin n'si olur *)
let n = 2 in
let carp = fun x -> x * n in
let uygula = fun n -> carp 10 in
uygula 7
```

```text
$ ./fun ornek/dinamik_tuzak.fun
deger: 20   (2 kapanis, 2 uygulama)
$ ./fun -dinamik ornek/dinamik_tuzak.fun
deger: 70   (2 kapanis, 2 uygulama, dinamik kapsam)
```

`uygula`'nın parametresinin adı tesadüfen `n`; dinamik kapsamda `carp` bu `n`'yi görüyor. Ders 17.2'deki değişken yakalamanın çalışma zamanındaki hali; bir parametrenin adını değiştirmek (α-dönüşümü) programın anlamını değiştiriyor.

**Yukarı fonksiyon argümanı (upward funarg) sorunu.** Dönen bir fonksiyon, onu oluşturan çağrı bittikten sonra çağrılıyor; o çağrının değişkenleri artık yok:

```text
$ ./fun -dinamik ornek/toplayici.fun
hata: baglanmamis degisken: n
```

`bes_ekle 1` çağrılırken `n`'yi bağlayan çağrı (`toplayici 5`) çoktan bitmiş. Statik kapsamda kapanış `n`'yi kendisiyle taşıdığı için sorun yok. Bedeli: kapanışın ortamı, onu oluşturan fonksiyon döndükten sonra da yaşamalı, yani yığında değil yığın belleğinde (heap) tutulmalı. C bu yüzden iç içe fonksiyonlara izin vermiyor (GCC'nin uzantısı izin veriyor ama dönen bir iç fonksiyon tanımsız davranış); C++ lambdaları yakalamayı programcıya bırakıyor (`[=]` kopyalar, `[&]` referansla yakalar ve Faz 13'te gördüğümüz sarkan referans hatasına açık).

---

## Alıştırmalar

**1** – `x = 3; if (x > 2) { y = x * 2; } else { y = 0; }` için türetme ağacını elle çiz. Kaç düğümü olur?

**2** – Büyük adım semantiğine `repeat S until b` (önce *S*, sonra *b* doğru olana kadar tekrar) için kurallar yaz.

**3** – Fun'da `let x = 1 in let f = fun y -> x in let x = 2 in let g = fun y -> x in (f 0, g 0)` statik ve dinamik kapsamda ne verir?

**4** – Ortamla yorumlama ile Ders 17.2'deki yerine koyarak indirgeme aynı sonucu verir mi? Kapanış, yerine koymanın neyini "ertelemiş" oluyor?

<details>
<summary>Cevaplar</summary>

**1** – Kök B-Sira (`x = 3; if ...`); altında B-Atama (`x = 3`) ve B-Eger-D (koşul öncülü `x > 2 ⇓ true`), onun altında B-Atama (`y = x * 2`, `x * 2 ⇓ 6`). Komut yargıları olarak 4 düğüm; ifade yargıları da sayılırsa koşul için 3 (`x ⇓ 3`, `2 ⇓ 2`, `x > 2 ⇓ true`), iki atama için 1 + 3.

**2** – $\dfrac{\langle S, \sigma\rangle \Downarrow \sigma' \quad \langle b, \sigma'\rangle \Downarrow \texttt{true}}{\langle \texttt{repeat}\ S\ \texttt{until}\ b, \sigma\rangle \Downarrow \sigma'}$ ve $\dfrac{\langle S, \sigma\rangle \Downarrow \sigma' \quad \langle b, \sigma'\rangle \Downarrow \texttt{false} \quad \langle \texttt{repeat}\ S\ \texttt{until}\ b, \sigma'\rangle \Downarrow \sigma''}{\langle \texttt{repeat}\ S\ \texttt{until}\ b, \sigma\rangle \Downarrow \sigma''}$.

**3** – Statik: `(1, 2)`; `f` tanımlandığında `x = 1`, `g` tanımlandığında `x = 2`. Dinamik: `(2, 2)`; ikisi de çağrıldıkları yerdeki `x`'i (2) görüyor.

**4** – Kapalı terimlerde aynı sonucu verir (Plotkin 1975). Yerine koyma, argümanı gövdenin her yerine hemen yazıyordu; ortam bunu ertelemiş oluyor: "*x*'in yerine *v* koyulacak" bilgisi ortamda bekliyor ve ancak *x* okunduğunda kullanılıyor. Kapanış, gövde ile henüz uygulanmamış yerine koymaların listesinin (ρ) çifti. Bu "açık yerine koyma" (explicit substitution) fikri Ders 17.4'teki makinenin ve gerçek yorumlayıcıların temeli.

</details>

---

## Kaynaklar

- Gilles Kahn, "Natural Semantics", *STACS 87*, LNCS 247, Springer, 1987.
- Hanne Riis Nielson ve Flemming Nielson, *Semantics with Applications: An Appetizer*, Springer, 2007, Bölüm 2.1 ve 2.4 (büyük ve küçük adımın denkliği).
- Peter J. Landin, "The Mechanical Evaluation of Expressions", *The Computer Journal* 6(4), 1964 (kapanış ve SECD makinesi).
- Joel Moses, "The Function of FUNCTION in LISP", MIT AI Memo 199, 1970 (funarg sorunu).
- Xavier Leroy ve Hervé Grall, "Coinductive Big-Step Operational Semantics", *Information and Computation* 207(2), 2009.
- Harold Abelson ve Gerald Jay Sussman, *Structure and Interpretation of Computer Programs*, 2. baskı, MIT Press, 1996, §3.2 ("The Environment Model of Evaluation") ve §4.1.

**Sıradaki ders:** Gösterimsel semantik. Programı bir matematiksel fonksiyona eşlemek; bileşimsellik; `while`'ın anlamını bir fonksiyonelin en küçük sabit noktası olarak tanımlamak (Faz 6'daki kafesler) ve sonlu bir durum uzayında Kleene yinelemesini hesaplamak.
