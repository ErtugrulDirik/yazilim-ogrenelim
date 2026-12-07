---
title: "17.6 İşlemsel semantik: küçük adım"
description: "Bir programın anlamını bir soyut makinenin adımlarıyla tanımlamak: yapılandırma ve durum; Kucuk dilinin ifade ve komut kuralları (çıkarım kuralı gösterimi, bağlam kuralları, kısa devre, while'ın açılımı); kuralları birebir C fonksiyonlarına çevirmek; her adımda uygulanan kural zincirinin izi; çok adımlı ilişki, sonlanma ve takılma; belirlenimcilik teoremi ve ispatı."
---

Ders 17.1'de anlam tanımlamanın üç yolunu saydık. İlki, en somut olanı: programın **nasıl çalıştığını** anlatmak. Faz 15'te MiniC için bir ağaç yorumlayıcısı yazmıştık; o da bir anlam tanımıydı, ama C ile yazılmış, C'nin kendi anlamına (ve Clang'ın davranışına) dayanan bir tanım. İşlemsel semantik aynı şeyi matematikle yapıyor: hangi durumda hangi adımın atılacağını küçük, birbirinden bağımsız kurallarla yazıyor. Kurallar o kadar küçük ki her birini bir C `if`'ine çevirmek mekanik bir iş; bu ders tam bunu yapıyor.

**Küçük adım** (small-step, Plotkin'in "structural operational semantics"i, 1981) programın her bir hesaplama adımını ayrı ayrı tanımlıyor. Ders 17.7'deki **büyük adım** ise bir komutu başlangıç durumundan bitiş durumuna tek bir sıçrayışla ilişkilendiriyor.

---

## 1. Yapılandırma ve durum

Bir **durum** σ, değişkenlerden değerlere kısmi bir fonksiyon: $\sigma = \{x \mapsto 2, y \mapsto 7\}$. $\sigma[x \mapsto v]$, *x*'i *v*'ye eşleyen, geri kalanı σ ile aynı olan durum. Değerler tam sayılar ve `true`/`false`.

Bir **yapılandırma** (configuration) ⟨*S*, σ⟩: "daha çalıştırılacak komut" ve "o anki durum". Program `skip`'e indirgendiğinde bitmiş oluyor. Ders 17.2'deki β-indirgemeyle karşılaştır: orada terim kendisi değişiyordu; burada komut da değişiyor (yapılacak iş azalıyor), durum da (bellek güncelleniyor).

Kurallar iki ilişki tanımlıyor:

- $\langle e, \sigma \rangle \to e'$: ifade bir adımda indirgeniyor (ifadeler durumu değiştirmiyor).
- $\langle S, \sigma \rangle \to \langle S', \sigma' \rangle$: komut bir adım ilerliyor.

## 2. Kurallar

Kurallar **çıkarım kuralı** biçiminde yazılıyor: çizginin üstündekiler öncüller, altındaki sonuç. "Öncüllerin hepsi doğruysa sonuç doğrudur." Öncülü olmayan kurallar aksiyom.

**İfadeler.** *v* bir değer (sayı ya da `true`/`false`), ⊕ katı bir işleç (`+ - * / % < <= == ...`):

$$
\frac{\sigma(x) = v}{\langle x, \sigma \rangle \to v}\ \textsc{E-Deg}
\qquad
\frac{\langle e_1, \sigma \rangle \to e_1'}{\langle e_1 \oplus e_2, \sigma \rangle \to e_1' \oplus e_2}\ \textsc{E-Sol}
\qquad
\frac{\langle e_2, \sigma \rangle \to e_2'}{\langle v_1 \oplus e_2, \sigma \rangle \to v_1 \oplus e_2'}\ \textsc{E-Sag}
$$

$$
\frac{v = v_1 \mathbin{\hat\oplus} v_2}{\langle v_1 \oplus v_2, \sigma \rangle \to v}\ \textsc{E-Op}
\qquad
\langle \texttt{true} \mathbin{\&\&} e, \sigma \rangle \to e\ \ \textsc{E-Ve-D}
\qquad
\langle \texttt{false} \mathbin{\&\&} e, \sigma \rangle \to \texttt{false}\ \ \textsc{E-Ve-Y}
$$

E-Sol ve E-Sag birer **bağlam kuralı**: kendileri hesap yapmıyor, yalnızca "indirgenecek yeri" gösteriyor. E-Sag'ın solunda $v_1$ (bir değer) yazması, sol işlenenin önce tamamen hesaplanmasını zorunlu kılıyor: Ders 17.1'de C'de belirtilmemiş olan sıra burada **soldan sağa** diye sabitlendi. $\hat\oplus$, ⊕'nın matematikteki karşılığı (`ikili_hesapla`); $v_2 = 0$ iken `/` için tanımlı değil. `&&` için E-Sag kuralı **yok**: sağ taraf yalnızca E-Ve-D ile, sol `true` olunca ortaya çıkıyor. Kısa devre böyle tanımlanıyor; `||` ve `==>` aynı kalıpla.

**Komutlar:**

$$
\frac{\langle e, \sigma \rangle \to e'}{\langle x = e, \sigma \rangle \to \langle x = e', \sigma \rangle}\ \textsc{S-Atama-E}
\qquad
\langle x = v, \sigma \rangle \to \langle \texttt{skip}, \sigma[x \mapsto v] \rangle\ \ \textsc{S-Atama}
$$

$$
\frac{\langle S_1, \sigma \rangle \to \langle S_1', \sigma' \rangle}{\langle S_1; S_2, \sigma \rangle \to \langle S_1'; S_2, \sigma' \rangle}\ \textsc{S-Sira}
\qquad
\langle \texttt{skip}; S_2, \sigma \rangle \to \langle S_2, \sigma \rangle\ \ \textsc{S-Sira-Atla}
$$

$$
\langle \texttt{if}\ (\texttt{true})\ S_1\ \texttt{else}\ S_2, \sigma \rangle \to \langle S_1, \sigma \rangle\ \textsc{S-Eger-D}
\qquad
\langle \texttt{if}\ (\texttt{false})\ S_1\ \texttt{else}\ S_2, \sigma \rangle \to \langle S_2, \sigma \rangle\ \textsc{S-Eger-Y}
$$

$$
\langle \texttt{while}\ (b)\ S, \sigma \rangle \to \langle \texttt{if}\ (b)\ \{ S;\ \texttt{while}\ (b)\ S \}\ \texttt{else}\ \texttt{skip}, \sigma \rangle\ \ \textsc{S-Iken}
$$

(S-Eger-E: koşulu bir adım indiren bağlam kuralı.) Son kural dikkat çekici: `while`'ın anlamı **kendisi cinsinden** tanımlanıyor. Döngü bir kez açılıyor; koşul doğruysa gövde ve ardından aynı döngü, yanlışsa `skip`. Bu tanım "iyi tanımlı" çünkü sağ taraftaki `while` başka bir yapılandırmada (gövde çalıştıktan sonraki durumda) ortaya çıkıyor; kural kendini sonsuz kez açmıyor, her uygulamada yalnızca bir kez açılıyor. Ders 17.8'de aynı denklemi bir sabit nokta olarak çözeceğiz.

## 3. Kurallardan C'ye

Her kural bir `if`/`case` oluyor. Kuralın sol tarafındaki kalıp (`x = v`, `skip; S2`, `true && e`) koşul, sağ taraf dönüş değeri, öncül özyinelemeli bir çağrı:

```c
/* ---- ifade kurallari: e, s -> e' ---- */
static Ifade *ifade_adim(Ifade *e, const Durum *s) {
    Ifade *r;
    switch (e->tur) {
    case I_SAYI: case I_MANTIK: return NULL;                       /* deger: kural yok */
    case I_DEG:                                                    /* E-DEG: x -> s(x) */
        if (s->v[e->d].tip == T_YOK) { takilma = "tanimsiz degisken"; return NULL; }
        kural_ekle("E-DEG");
        return ifade_of(s->v[e->d]);
    case I_TEKLI:
        if (!deger_mi(e->sol)) {                                   /* E-TEKLI: e -> e'  =>  op e -> op e' */
            kural_ekle("E-TEKLI");
            return (r = ifade_adim(e->sol, s)) ? tekli(e->op, r) : NULL;
        }
        if (e->op == OP_EKSI && e->sol->tur == I_SAYI) { kural_ekle("E-EKSI"); return sayi(-e->sol->n); }
        if (e->op == '!' && e->sol->tur == I_MANTIK) { kural_ekle("E-DEGIL"); return mantik(!e->sol->n); }
        takilma = "tekli islecin tipi uymuyor";
        return NULL;
    case I_IKILI: break;
    }
    if (!deger_mi(e->sol)) {                                       /* E-SOL */
        kural_ekle("E-SOL");
        return (r = ifade_adim(e->sol, s)) ? ikili(e->op, r, e->sag) : NULL;
    }
    int op = e->op;
    if ((op == OP_VE || op == OP_VEYA || op == OP_ISE) && e->sol->tur == I_MANTIK) {   /* kisa devre */
        int b = (int)e->sol->n;
        if (op == OP_VE)   { kural_ekle(b ? "E-VE-D" : "E-VE-Y");     return b ? e->sag : mantik(0); }
        if (op == OP_VEYA) { kural_ekle(b ? "E-VEYA-D" : "E-VEYA-Y"); return b ? mantik(1) : e->sag; }
        kural_ekle(b ? "E-ISE-D" : "E-ISE-Y");
        return b ? e->sag : mantik(1);
    }
    if (!deger_mi(e->sag)) {                                       /* E-SAG: sol deger olduktan sonra */
        kural_ekle("E-SAG");
        return (r = ifade_adim(e->sag, s)) ? ikili(op, e->sol, r) : NULL;
    }
    Deger v;                                                       /* E-OP: v1 op v2 -> v */
    int k = ikili_hesapla(op, deger(e->sol), deger(e->sag), &v);
    if (k <= 0) { takilma = k == 0 ? "islecin tipi uymuyor" : k == -1 ? "sifira bolme" : "tasma"; return NULL; }
    kural_ekle("E-OP");
    return ifade_of(v);
}
```

```c
/* ---- komut kurallari: <S, s> -> <S', s'> ---- */
static Komut *komut_adim(Komut *k, Durum *s) {
    Komut *r; Ifade *e;
    switch (k->tur) {
    case K_ATLA: return NULL;
    case K_ATAMA:
        if (!deger_mi(k->e)) {                                     /* S-ATAMA-E */
            kural_ekle("S-ATAMA-E");
            if (!(e = ifade_adim(k->e, s))) return NULL;
            r = komut(K_ATAMA); r->d = k->d; r->e = e;
            return r;
        }
        kural_ekle("S-ATAMA");                                     /* <x = v, s> -> <skip, s[x := v]> */
        s->v[k->d] = deger(k->e);
        return komut(K_ATLA);
    case K_SIRA:
        if (k->k1->tur == K_ATLA) { kural_ekle("S-SIRA-ATLA"); return k->k2; }   /* <skip; S, s> -> <S, s> */
        kural_ekle("S-SIRA");                                      /* S1 -> S1'  =>  S1; S2 -> S1'; S2 */
        if (!(r = komut_adim(k->k1, s))) return NULL;
        { Komut *y = komut(K_SIRA); y->k1 = r; y->k2 = k->k2; return y; }
    case K_EGER:
        if (!deger_mi(k->e)) {
            kural_ekle("S-EGER-E");
            if (!(e = ifade_adim(k->e, s))) return NULL;
            r = komut(K_EGER); *r = *k; r->e = e;
            return r;
        }
        if (k->e->tur != I_MANTIK) { takilma = "kosul mantik degil"; return NULL; }
        kural_ekle(k->e->n ? "S-EGER-D" : "S-EGER-Y");
        return k->e->n ? k->k1 : k->k2;
    case K_IKEN: {                                                 /* while b S -> if b { S; while b S } else skip */
        kural_ekle("S-IKEN");
        Komut *sira = komut(K_SIRA); sira->k1 = k->k1; sira->k2 = k;
        r = komut(K_EGER); r->e = k->e; r->k1 = sira; r->k2 = komut(K_ATLA);
        return r;
    }
    case K_DOGRULA:
        if (!deger_mi(k->e)) {
            kural_ekle("S-DOGRULA-E");
            if (!(e = ifade_adim(k->e, s))) return NULL;
            r = komut(K_DOGRULA); r->e = e;
            return r;
        }
        if (k->e->tur == I_MANTIK && k->e->n) { kural_ekle("S-DOGRULA"); return komut(K_ATLA); }
        takilma = "assert yanlis";
        return NULL;
    }
    return NULL;
}
```

Birkaç gözlem:

- Fonksiyon her zaman **tek bir** kuralı uyguluyor ve uyguladığı kuralın adını `kural` dizisine ekliyor. Bağlam kurallarında (E-Sol, S-Sira) ad önce ekleniyor, sonra öncül için özyineleme yapılıyor; böylece iz "dıştan içe" bir kural zinciri oluyor.
- Hiçbir kural uymazsa `NULL` dönüyor ve `takilma` nedeni yazıyor. Bu, kuralların **eksik** bıraktığı her yer: tanımsız değişken, `3 + true`, sıfıra bölme, yanlış bir `assert`.
- Kurallar yeni ağaçlar kuruyor; eski ağaçlar değişmiyor (S-Iken mevcut döngüyü, gövdeyi ve koşulu yeni bir `if`'in içinde paylaşıyor).

Sürücü, `skip`'e ulaşana ya da takılana kadar `komut_adim`'ı çağırıyor:

```c
/* ---- surucu: skip'e ya da takilmaya kadar adim at; 0 bitti, 1 takildi, 2 sinir ---- */
int kucuk_adim_calistir(Durum *s, int iz, long sinir) {
    Komut *k = P.govde;
    long n = 0;
    if (iz) { printf("%4d %-34s ", 0, ""); durum_yaz(stdout, s); printf("  "); komut_yaz(stdout, k, -1); printf("\n"); }
    while (k->tur != K_ATLA) {
        kural[0] = 0; takilma = NULL;
        Komut *y = komut_adim(k, s);
        if (!y) {
            printf("takildi (%s), %ld adimdan sonra: ", takilma ? takilma : "?", n);
            komut_yaz(stdout, k, -1); printf("\n");
            return 1;
        }
        k = y;
        if (++n >= sinir) { printf("%ld adimda bitmedi\n", n); return 2; }
        if (iz) { printf("%4ld %-34s ", n, kural); durum_yaz(stdout, s); printf("  "); komut_yaz(stdout, k, -1); printf("\n"); }
    }
    printf("bitti: %ld adim, son durum ", n);
    durum_yaz(stdout, s);
    printf("\n");
    return 0;
}
```

## 4. Adım adım

```c
int x, y;
x = 2;
y = x * 3 + 1;
if (y > 5 && x != 0) {
    x = y;
}
```

```text
$ ./kucuk -adim -iz ornek/adim.k
   0                                    {}  x = 2; y = x * 3 + 1; if (y > 5 && x != 0) { x = y; } else { skip; }
   1 S-SIRA > S-ATAMA                   {x=2}  skip; y = x * 3 + 1; if (y > 5 && x != 0) { x = y; } else { skip; }
   2 S-SIRA-ATLA                        {x=2}  y = x * 3 + 1; if (y > 5 && x != 0) { x = y; } else { skip; }
   3 S-SIRA > S-ATAMA-E > E-SOL > E-SOL > E-DEG {x=2}  y = 2 * 3 + 1; if (y > 5 && x != 0) { x = y; } else { skip; }
   4 S-SIRA > S-ATAMA-E > E-SOL > E-OP  {x=2}  y = 6 + 1; if (y > 5 && x != 0) { x = y; } else { skip; }
   5 S-SIRA > S-ATAMA-E > E-OP          {x=2}  y = 7; if (y > 5 && x != 0) { x = y; } else { skip; }
   6 S-SIRA > S-ATAMA                   {x=2, y=7}  skip; if (y > 5 && x != 0) { x = y; } else { skip; }
   7 S-SIRA-ATLA                        {x=2, y=7}  if (y > 5 && x != 0) { x = y; } else { skip; }
   8 S-EGER-E > E-SOL > E-SOL > E-DEG   {x=2, y=7}  if (7 > 5 && x != 0) { x = y; } else { skip; }
   9 S-EGER-E > E-SOL > E-OP            {x=2, y=7}  if (true && x != 0) { x = y; } else { skip; }
  10 S-EGER-E > E-VE-D                  {x=2, y=7}  if (x != 0) { x = y; } else { skip; }
  11 S-EGER-E > E-SOL > E-DEG           {x=2, y=7}  if (2 != 0) { x = y; } else { skip; }
  12 S-EGER-E > E-OP                    {x=2, y=7}  if (true) { x = y; } else { skip; }
  13 S-EGER-D                           {x=2, y=7}  x = y;
  14 S-ATAMA-E > E-DEG                  {x=2, y=7}  x = 7;
  15 S-ATAMA                            {x=7, y=7}  skip;
bitti: 15 adim, son durum {x=7, y=7}
```

Her satırda: adım numarası, kural zinciri, adımdan **sonraki** durum ve komut. Okunacaklar:

- **3. adım:** `S-SIRA > S-ATAMA-E > E-SOL > E-SOL > E-DEG`. Bir kuralın uygulanması için bir **türetme ağacı** gerekiyor: `x`'in değerini okuyan aksiyom (E-Deg), iki bağlam kuralıyla `x * 3 + 1`'in en solundaki işlenene, S-Atama-E ile atamanın sağına, S-Sira ile programın ilk komutuna taşındı. Ağaç burada tek bir dal olduğu için zincir olarak yazılabiliyor.
- **10. adım:** `E-VE-D`. `y > 5` doğru çıkınca `&&` ortadan kalktı, yerini sağ tarafa bıraktı.
- **2., 7. adımlar:** `S-SIRA-ATLA` hiçbir hesap yapmıyor, yalnızca bitmiş komutu atıyor. Küçük adım semantiğinin "boş" adımları; Ders 17.7'deki büyük adımda bunlar kaybolacak.

Döngü için, Ders 17.9'dan beri kullanacağımız toplam programı (`n` = 1):

```text
$ ./kucuk -adim -iz -g n=1 ornek/toplam.k
   0                                    {n=1}  i = 0; s = 0; while (i < n) { s = s + i; i = i + 1; }
   1 S-SIRA > S-ATAMA                   {n=1, i=0}  skip; s = 0; while (i < n) { s = s + i; i = i + 1; }
   2 S-SIRA-ATLA                        {n=1, i=0}  s = 0; while (i < n) { s = s + i; i = i + 1; }
   3 S-SIRA > S-ATAMA                   {n=1, i=0, s=0}  skip; while (i < n) { s = s + i; i = i + 1; }
   4 S-SIRA-ATLA                        {n=1, i=0, s=0}  while (i < n) { s = s + i; i = i + 1; }
   5 S-IKEN                             {n=1, i=0, s=0}  if (i < n) { s = s + i; i = i + 1; while (i < n) { s = s + i; i = i + 1; } } else { skip; }
   6 S-EGER-E > E-SOL > E-DEG           {n=1, i=0, s=0}  if (0 < n) { s = s + i; i = i + 1; while (i < n) { s = s + i; i = i + 1; } } else { skip; }
   7 S-EGER-E > E-SAG > E-DEG           {n=1, i=0, s=0}  if (0 < 1) { s = s + i; i = i + 1; while (i < n) { s = s + i; i = i + 1; } } else { skip; }
   8 S-EGER-E > E-OP                    {n=1, i=0, s=0}  if (true) { s = s + i; i = i + 1; while (i < n) { s = s + i; i = i + 1; } } else { skip; }
   9 S-EGER-D                           {n=1, i=0, s=0}  s = s + i; i = i + 1; while (i < n) { s = s + i; i = i + 1; }
  10 S-SIRA > S-SIRA > S-ATAMA-E > E-SOL > E-DEG {n=1, i=0, s=0}  s = 0 + i; i = i + 1; while (i < n) { s = s + i; i = i + 1; }
  11 S-SIRA > S-SIRA > S-ATAMA-E > E-SAG > E-DEG {n=1, i=0, s=0}  s = 0 + 0; i = i + 1; while (i < n) { s = s + i; i = i + 1; }
  12 S-SIRA > S-SIRA > S-ATAMA-E > E-OP {n=1, i=0, s=0}  s = 0; i = i + 1; while (i < n) { s = s + i; i = i + 1; }
  13 S-SIRA > S-SIRA > S-ATAMA          {n=1, i=0, s=0}  skip; i = i + 1; while (i < n) { s = s + i; i = i + 1; }
  14 S-SIRA > S-SIRA-ATLA               {n=1, i=0, s=0}  i = i + 1; while (i < n) { s = s + i; i = i + 1; }
  15 S-SIRA > S-ATAMA-E > E-SOL > E-DEG {n=1, i=0, s=0}  i = 0 + 1; while (i < n) { s = s + i; i = i + 1; }
  16 S-SIRA > S-ATAMA-E > E-OP          {n=1, i=0, s=0}  i = 1; while (i < n) { s = s + i; i = i + 1; }
  17 S-SIRA > S-ATAMA                   {n=1, i=1, s=0}  skip; while (i < n) { s = s + i; i = i + 1; }
  18 S-SIRA-ATLA                        {n=1, i=1, s=0}  while (i < n) { s = s + i; i = i + 1; }
  19 S-IKEN                             {n=1, i=1, s=0}  if (i < n) { s = s + i; i = i + 1; while (i < n) { s = s + i; i = i + 1; } } else { skip; }
  20 S-EGER-E > E-SOL > E-DEG           {n=1, i=1, s=0}  if (1 < n) { s = s + i; i = i + 1; while (i < n) { s = s + i; i = i + 1; } } else { skip; }
  21 S-EGER-E > E-SAG > E-DEG           {n=1, i=1, s=0}  if (1 < 1) { s = s + i; i = i + 1; while (i < n) { s = s + i; i = i + 1; } } else { skip; }
  22 S-EGER-E > E-OP                    {n=1, i=1, s=0}  if (false) { s = s + i; i = i + 1; while (i < n) { s = s + i; i = i + 1; } } else { skip; }
  23 S-EGER-Y                           {n=1, i=1, s=0}  skip;
bitti: 23 adim, son durum {n=1, i=1, s=0}
```

5. adımdaki `S-IKEN` döngüyü bir `if`'e açtı; 18. adımda gövde bittiğinde aynı `while` yeniden ortaya çıktı ve 19. adımda tekrar açıldı. Adım sayısı *n* ile doğrusal:

| `n` | 0 | 1 | 2 | 3 | 10 | 100 |
| --- | --- | --- | --- | --- | --- | --- |
| adım | 9 | 23 | 37 | 51 | 149 | 1409 |

Her tur 14 adım: döngünün açılması 1, koşul ve dal seçimi 4, `s = s + i` 5, `i = i + 1` 4 (ikisinde de sondaki S-Sira-Atla dahil). Baştaki iki atama 4, son koşul denetimi 5 adım: toplam 14*n* + 9.

## 5. Çok adım, sonlanma, takılma

$\to^*$, $\to$'nun sıfır ya da daha fazla tekrarı. Bir program üç şekilde davranabilir:

1. **Sonlanır:** $\langle S, \sigma \rangle \to^* \langle \texttt{skip}, \sigma' \rangle$. σ' programın çıktısı.
2. **Iraksar:** sonsuz bir $\langle S, \sigma \rangle \to \langle S_1, \sigma_1 \rangle \to \cdots$ dizisi var.
3. **Takılır:** $\langle S, \sigma \rangle \to^* \langle S', \sigma' \rangle$, $S' \ne \texttt{skip}$ ve hiçbir kural uygulanamıyor.

```c
int x;
x = 0;
while (x < 1) {
    x = x - 1;
}
```

```text
$ ./kucuk -adim -sinir=1000 ornek/sonsuz.k
1000 adimda bitmedi
$ ./kucuk -adim ornek/bolsifir.k
takildi (sifira bolme), 3 adimdan sonra: x = 10 / 0;
$ ./kucuk -adim ornek/toplam.k
takildi (tanimsiz degisken), 6 adimdan sonra: if (0 < n) { s = s + i; i = i + 1; while (i < n) { s = s + i; i = i + 1; } } else { skip; }
```

Son örnekte `n`'ye değer verilmedi; E-Deg'in öncülü ($\sigma(n) = v$) sağlanamadığı için program takıldı. Takılma, semantiğin "bu programa anlam vermiyorum" demesi. C bu durumların çoğunda "tanımsız davranış" diyor; bir tip sistemi (Ders 17.11 ve 17.20) bazı takılmaları programı çalıştırmadan önce dışlıyor. `x = 3 + true` gibi bir program tip denetiminden geçemiyor; geçen programlar bu nedenle takılamıyor ("iyi tipli programlar takılmaz", Milner). Sıfıra bölme ve tanımsız değişken tip sisteminin yakalayamadığı takılmalar; Ders 17.10'daki doğrulama koşulları sıfıra bölmeyi, Faz 16'daki canlılık analizi ilk değeri verilmemiş değişkeni yakalıyor.

## 6. Belirlenimcilik

**Teorem.** Kucuk'un küçük adım semantiği belirlenimcidir: $\langle S, \sigma \rangle \to \langle S_1, \sigma_1 \rangle$ ve $\langle S, \sigma \rangle \to \langle S_2, \sigma_2 \rangle$ ise $S_1 = S_2$ ve $\sigma_1 = \sigma_2$.

**İspat** (ifadeler için önce aynı önerme, sonra komutlar). İlk adımın türetmesi üzerine tümevarım. Her kural, sonuçtaki yapılandırmanın **biçimine** göre seçiliyor ve kuralların sol tarafları birbirini dışlıyor:

- Atama: ifade bir değer değilse yalnızca S-Atama-E, değerse yalnızca S-Atama uygulanabilir (değerler adım atmıyor: değerler için ifade kuralı yok).
- Sıra: $S_1 = \texttt{skip}$ ise yalnızca S-Sira-Atla (`skip` adım atmadığı için S-Sira'nın öncülü sağlanamaz); değilse yalnızca S-Sira, ve tümevarım hipotezinden öncülün sonucu tek.
- İfadelerde E-Sol yalnızca sol değer değilken, E-Sag yalnızca sol değerken; E-Op yalnızca ikisi de değerken. `&&` için E-Ve-D/Y yalnızca sol değerken ve E-Sag `&&`'de yok.
- `if` ve `while` aynı şekilde.

Her durumda en fazla bir kural uygulanıyor ve öncülünün sonucu (hipotezden) tek; dolayısıyla sonuç da tek. ∎

Kodda bu teorem kendini şöyle gösteriyor: `komut_adim` hiçbir yerde iki kural arasında seçim yapmıyor, her `case` bir koşulla tek bir dala gidiyor. Ders 17.4'teki lambda calculus belirlenimci **değildi** (bir terimde birden fazla redeks); orada sonucun yine de tek olması için Church–Rosser teoremi gerekiyordu. Burada kurallar baştan bir strateji seçtiği için gerek yok.

Küçük adım semantiğinin asıl gücü eşzamanlılıkta ortaya çıkıyor: iki iş parçacığının adımlarının araya girmesi (interleaving), iki programdan birinin bir adım atmasıyla doğrudan tanımlanabiliyor. Ders 17.7'deki büyük adım semantiği bunu ifade edemiyor; buna karşılık ondan çok daha kısa.

---

## Alıştırmalar

**1** – `x = 1; x = x + x * x;` programının küçük adım izini elle yaz. Kaç adım sürer? `kucuk -adim -iz` ile karşılaştır.

**2** – `||` için kısa devreli kuralları yaz. `false || e` ve `true || e` için hangi kurallar gerekir?

**3** – E-Sag kuralının öncülündeki $v_1$'i $e_1$ ile değiştirirsek (iki işlenenden herhangi biri önce indirgenebilsin) belirlenimcilik bozulur mu? Sonucun tekliği bozulur mu?

**4** – `do { S } while (b);` komutunu Kucuk'a eklemek için tek bir kural yaz (yeni bir yapılandırma biçimi icat etmeden).

<details>
<summary>Cevaplar</summary>

**1** – Atama (S-Sira > S-Atama), S-Sira-Atla, sonra `x + x * x`: E-Sol > E-Deg (`1 + x * x`), E-Sag > E-Sol > E-Deg (`1 + 1 * x`), E-Sag > E-Sag > E-Deg (`1 + 1 * 1`), E-Sag > E-Op (`1 + 1`), E-Op (`2`), S-Atama. Toplam 8 adım; araç aynı sayıyı verir.

**2** – $\langle \texttt{true} \mathbin{||} e, \sigma\rangle \to \texttt{true}$ ve $\langle \texttt{false} \mathbin{||} e, \sigma\rangle \to e$, artı sol işlenen için E-Sol. `||` için E-Sag olmamalı.

**3** – Belirlenimcilik bozulur: `x + y`'de hem E-Sol hem (yeni) E-Sag uygulanabilir. Kucuk'ta ifadeler yan etkisiz olduğu için sonuç değişmez (ifadeler için Church–Rosser benzeri bir birleşme doğru); C'de `f() + g()` gibi yan etkili ifadelerde ise sonuç da değişebilirdi. C standardının sırayı "belirtilmemiş" bırakması semantiği belirlenimci olmayan bir kural kümesiyle tanımlamak demek.

**4** – $\langle \texttt{do}\ S\ \texttt{while}\ (b), \sigma \rangle \to \langle S;\ \texttt{while}\ (b)\ S, \sigma \rangle$. Gövde bir kez koşulsuz çalışıyor, sonra sıradan bir `while`.

</details>

---

## Kaynaklar

- Gordon D. Plotkin, "A Structural Approach to Operational Semantics", Aarhus Üniversitesi teknik raporu DAIMI FN-19, 1981 (yeniden basım: *Journal of Logic and Algebraic Programming* 60–61, 2004).
- Hanne Riis Nielson ve Flemming Nielson, *Semantics with Applications: An Appetizer*, Springer, 2007, Bölüm 2.2 ("Structural Operational Semantics").
- Glynn Winskel, *The Formal Semantics of Programming Languages*, MIT Press, 1993, Bölüm 2.
- Benjamin C. Pierce, *Types and Programming Languages*, MIT Press, 2002, Bölüm 3 ("Untyped Arithmetic Expressions").
- Robin Milner, "A Theory of Type Polymorphism in Programming", *Journal of Computer and System Sciences* 17, 1978 ("well-typed programs cannot go wrong").

**Sıradaki ders:** İşlemsel semantik, büyük adım. Bir komutu bitiş durumuyla tek adımda ilişkilendiren kurallar ve türetme ağaçları; küçük ve büyük adımın denkliği; Fun dilinde ortam modeli, kapanışlar ve statik ile dinamik kapsam.
