---
title: "17.8 Gösterimsel semantik"
description: "Bir programın anlamını matematiksel bir fonksiyon olarak vermek: ifadeler için değer fonksiyonu, komutlar için kısmi durum fonksiyonu; bileşimsellik; while'ın anlamını tanımlayan özyinelemeli denklem ve onu çözen fonksiyonel; kısmi fonksiyonların sıralaması, alt eleman ve zincirler; Kleene sabit nokta teoremi ve en küçük sabit nokta; sonlu bir durum uzayında yinelemelerin tablolarla hesaplanması; işlemsel semantikle karşılaştırma ve program denkliği."
---

İşlemsel semantik (Ders 17.6, 17.7) bir programın nasıl çalıştığını anlattı. Ama "iki program aynı mı?" sorusu orada zor: `x = 1; x = 2;` ile `x = 2;` farklı adım dizileri üretiyor, yine de her durumda aynı sonucu veriyorlar. **Gösterimsel semantik** (denotational semantics; Scott ve Strachey, 1970'ler) bu soruyu baştan çözüyor: bir programın anlamı, girdisini çıktısına eşleyen **matematiksel bir nesne**. İki program, anlamları eşitse eşit.

Zorluk döngülerde. Bir `while`'ın anlamını kendisi cinsinden yazmaktan kaçınamıyoruz; bu ders bu döngüsel tanımın neden anlamlı olduğunu ve nasıl hesaplandığını gösteriyor. Araçlar Faz 6'dan: kısmi sıralamalar, kafesler ve sabit noktalar. Faz 16'daki veri akışı analizi de bir sabit nokta yinelemesiydi; Ders 17.19'da ikisini aynı çerçevede birleştireceğiz.

---

## 1. Anlam fonksiyonları

Kucuk için üç anlam fonksiyonu tanımlanıyor; köşeli çift parantez "sözdiziminden anlama" demek:

$$
\mathcal{A}[\![e]\!] : \mathit{Durum} \to \mathbb{Z} \qquad \mathcal{B}[\![b]\!] : \mathit{Durum} \to \{\texttt{true}, \texttt{false}\} \qquad \mathcal{C}[\![S]\!] : \mathit{Durum} \rightharpoonup \mathit{Durum}
$$

$\mathcal{C}$'nin oku yarım ($\rightharpoonup$): **kısmi** bir fonksiyon. Program sonlanmıyorsa o durumda tanımsız.

$$
\begin{aligned}
\mathcal{A}[\![n]\!]\,\sigma &= n &
\mathcal{A}[\![x]\!]\,\sigma &= \sigma(x) &
\mathcal{A}[\![e_1 + e_2]\!]\,\sigma &= \mathcal{A}[\![e_1]\!]\,\sigma + \mathcal{A}[\![e_2]\!]\,\sigma
\end{aligned}
$$

$$
\begin{aligned}
\mathcal{C}[\![\texttt{skip}]\!] &= \mathrm{id} \\
\mathcal{C}[\![x = e]\!]\,\sigma &= \sigma[x \mapsto \mathcal{A}[\![e]\!]\,\sigma] \\
\mathcal{C}[\![S_1; S_2]\!] &= \mathcal{C}[\![S_2]\!] \circ \mathcal{C}[\![S_1]\!] \\
\mathcal{C}[\![\texttt{if}\ (b)\ S_1\ \texttt{else}\ S_2]\!] &= \mathrm{kosul}(\mathcal{B}[\![b]\!],\ \mathcal{C}[\![S_1]\!],\ \mathcal{C}[\![S_2]\!])
\end{aligned}
$$

Burada $\mathrm{kosul}(p, f, g)\,\sigma = f\,\sigma$ eğer $p\,\sigma$ doğruysa, $g\,\sigma$ değilse. Sıranın anlamı **fonksiyon bileşkesi**: iki komutu art arda çalıştırmak, anlamlarını bileştirmek.

Tanımlar **bileşimsel**: bir yapının anlamı yalnızca alt yapılarının anlamlarına bağlı, alt yapıların metnine değil. Bunun önemli bir sonucu var: iki alt programın anlamı eşitse, biri ötekinin yerine **herhangi bir bağlamda** konabilir. `x = 1; x = 2;`'nin anlamı $\sigma \mapsto \sigma[x \mapsto 1][x \mapsto 2] = \sigma[x \mapsto 2]$, yani `x = 2;`'nin anlamıyla aynı; dolayısıyla bir derleyici bu değişikliği hangi programın içinde yaparsa yapsın doğru. Faz 16'daki her optimizasyonun doğruluğu bu cümleyle ifade edilir.

## 2. While: döngüsel bir tanım

`while`'ın anlamı ne olmalı? Ders 17.6'daki S-Iken kuralı `while (b) S` ile `if (b) { S; while (b) S } else skip`'in aynı şey olduğunu söylüyordu. Anlamlara çevirince, $W = \mathcal{C}[\![\texttt{while}\ (b)\ S]\!]$ için:

$$
W = \mathrm{kosul}(\mathcal{B}[\![b]\!],\ W \circ \mathcal{C}[\![S]\!],\ \mathrm{id})
$$

*W* denklemin iki tarafında da var. Bu bir tanım değil, bir **denklem**: *W*'yi, sağ tarafı *W*'ye eşit yapan fonksiyon olarak arıyoruz. Sağ tarafı bir fonksiyonun fonksiyonu (bir **fonksiyonel**) olarak yazalım:

$$
F(g) = \mathrm{kosul}(\mathcal{B}[\![b]\!],\ g \circ \mathcal{C}[\![S]\!],\ \mathrm{id})
$$

Aradığımız $W = F(W)$: *F*'nin bir **sabit noktası**. Ders 17.3'te Y kombinatörüyle kurduğumuz `fact = F fact` denkleminin aynısı.

İki soru var: sabit nokta var mı, ve birden fazla varsa hangisi? İkincisi gerçek bir soru. `while (x != 3) { skip; }` için $F(g)\,\sigma = g(\sigma)$ eğer $\sigma(x) \ne 3$, yoksa σ. $x \ne 3$ olan durumlarda *g* ne olursa olsun $F(g) = g$; yani o durumlarda **her** fonksiyon bir sabit nokta. Biri "x'i 3 yap", biri "x'i 42 yap", biri "tanımsız". Doğru cevap tanımsız olanı: program bu durumlarda sonlanmıyor. Bu, **en az tanımlı** sabit nokta.

## 3. Sıralama ve Kleene teoremi

Kısmi fonksiyonları "ne kadar tanımlı" olduklarına göre sıralıyoruz: $f \sqsubseteq g$, *f*'nin tanımlı olduğu her yerde *g*'nin de tanımlı olması ve aynı değeri vermesi. Fonksiyonları grafikleri (girdi, çıktı) çiftleri kümesi olarak düşünürsek, $\sqsubseteq$ küme kapsaması. Faz 6'daki kısmi sıralama:

- En küçük eleman ⊥: hiçbir yerde tanımlı olmayan fonksiyon (boş grafik).
- Artan bir zincirin $f_0 \sqsubseteq f_1 \sqsubseteq \cdots$ en küçük üst sınırı var: grafiklerin birleşimi. (Zincirde her girdinin tanımlandığı değer tutarlı olduğu için birleşim yine bir fonksiyon.)

Bu iki özelliği taşıyan sıralamaya **tam kısmi sıralama** (complete partial order, CPO) deniyor. *F*'nin iki özelliği var:

- **Monoton:** $g \sqsubseteq h \Rightarrow F(g) \sqsubseteq F(h)$. Daha tanımlı bir "döngünün geri kalanı" daha tanımlı bir döngü veriyor.
- **Sürekli:** bir zincirin üst sınırını koruyor: $F(\bigsqcup g_i) = \bigsqcup F(g_i)$. Sezgisel olarak: *F*(*g*)'nin bir girdideki değeri, *g*'nin yalnızca sonlu bir parçasına bakıyor (döngü bir turda yalnızca bir sonraki durumu kullanıyor).

**Kleene sabit nokta teoremi.** CPO üzerinde sürekli bir *F*'nin en küçük sabit noktası var ve

$$
\mathrm{lfp}(F) = \bigsqcup_{k \ge 0} F^k(\bot)
$$

**İspat.** $\bot \sqsubseteq F(\bot)$ (⊥ her şeyin altında); monotonlukla tümevarım $F^k(\bot) \sqsubseteq F^{k+1}(\bot)$, yani bir zincir. Üst sınırı $W$ olsun. Süreklilikten $F(W) = \bigsqcup F^{k+1}(\bot) = W$: sabit nokta. Başka bir sabit nokta *h* için $\bot \sqsubseteq h$, monotonlukla $F^k(\bot) \sqsubseteq F^k(h) = h$; *W* de *h*'nin altında: en küçük. ∎

Yinelemelerin anlamı somut: $F^k(\bot)$, döngüyü **en fazla k − 1 tur** döndükten sonra biten durumlarda doğru sonucu veren, geri kalanında tanımsız fonksiyon. $F^1(\bot)$ yalnızca koşulun baştan yanlış olduğu durumlarda tanımlı (sıfır tur); $F^2(\bot)$ bir tura kadar; ... Hiç bitmeyen durumlar hiçbir sonlu *k*'de tanımlanmıyor ve üst sınırda da tanımsız kalıyor: tam istediğimiz.

Faz 16.4'teki veri akışı çerçevesiyle karşılaştır: orada da ⊥'dan (ya da ⊤'dan) başlayıp denklemi sağlayana kadar yineliyorduk; sonlanma, kafesin yüksekliği sonlu olduğu için garantiydi. Burada kafesin yüksekliği sonsuz (sonsuz durum uzayı) ve yineleme genel olarak sonlu adımda durmuyor; teorem yalnızca **limitin** varlığını söylüyor. Ders 17.19'daki soyut yorumlama bu limiti hesaplanabilir bir yaklaşımla değiştirecek.

## 4. Sonlu bir uzayda hesaplamak

Durum uzayı sonlu olursa her şey hesaplanabilir: her anlam bir tablo (her durum için çıktı durumu ya da "tanımsız"), Kleene yinelemesi tablolar üzerinde bir döngü ve bir noktadan sonra tablo değişmeyi bırakıyor. `kucuk -gosterim=A..B` her tam sayı değişkenini [*A*, *B*] aralığına sınırlayıp bunu yapıyor:

```c
/* gosterim.c: gosterimsel semantik (Ders 17.8). Bir komutun anlami durumdan duruma kismi bir fonksiyondur:
     [[x = e]] s = s[x := A[[e]] s]      [[S1; S2]] = [[S2]] o [[S1]]
     [[if b S1 S2]] s = B[[b]] s ? [[S1]] s : [[S2]] s
     [[while b S]] = lfp F,   F(g) s = B[[b]] s ? g([[S]] s) : s
   Sonlu bir durum uzayinda (her degisken [alt, ust] araliginda) her anlam bir tablo olarak hesaplanir;
   donguler icin Kleene yinelemesi: g0 = tanimsiz (alt eleman), g(k+1) = F(gk), sabit noktaya kadar. */
#include <stdlib.h>
#include <string.h>
#include "kucuk.h"

enum { ALT = -1, HATA = -2 };        /* ALT: tanimsiz (sonlanmiyor), HATA: aralik disi, sifira bolme, assert */
static long long alt_s, ust_s;
static int N, genislik[64];

static int boyut(int i) { return P.tip[i] == T_BOOL ? 2 : (int)(ust_s - alt_s + 1); }
static void coz(int no, Durum *s) {               /* tablo indeksi -> durum */
    for (int i = 0; i < P.n; i++) {
        int b = boyut(i);
        s->v[i].tip = P.tip[i] == T_BOOL ? T_BOOL : T_INT;
        s->v[i].n = (P.tip[i] == T_BOOL ? 0 : alt_s) + no % b;
        no /= b;
    }
}
static int kodla(const Durum *s) {                /* durum -> tablo indeksi (aralik disindaysa HATA) */
    int no = 0, carpan = 1;
    for (int i = 0; i < P.n; i++) {
        long long t = s->v[i].n - (P.tip[i] == T_BOOL ? 0 : alt_s);
        if (t < 0 || t >= boyut(i)) return HATA;
        no += (int)t * carpan;
        carpan *= boyut(i);
    }
    return no;
}
static int kosul(const Ifade *e, int no) {        /* 1 dogru, 0 yanlis, -1 hata */
    Durum s; Deger v;
    coz(no, &s);
    if (!ifade_hesapla(e, &s, &v) || v.tip != T_BOOL) return -1;
    return (int)v.n;
}
static int uygula(const int *f, int x) { return x < 0 ? x : f[x]; }   /* ALT ve HATA yayilir */

static int *anlam(const Komut *k) {
    int *f = malloc(N * sizeof *f);
    switch (k->tur) {
    case K_ATLA: for (int i = 0; i < N; i++) f[i] = i; break;
    case K_ATAMA:
        for (int i = 0; i < N; i++) {
            Durum s; Deger v;
            coz(i, &s);
            if (!ifade_hesapla(k->e, &s, &v)) { f[i] = HATA; continue; }
            s.v[k->d] = v;
            f[i] = kodla(&s);
        }
        break;
    case K_SIRA: {
        int *a = anlam(k->k1), *b = anlam(k->k2);
        for (int i = 0; i < N; i++) f[i] = uygula(b, a[i]);
        free(a); free(b);
        break;
    }
    case K_EGER: {
        int *a = anlam(k->k1), *b = anlam(k->k2);
        for (int i = 0; i < N; i++) { int c = kosul(k->e, i); f[i] = c < 0 ? HATA : c ? a[i] : b[i]; }
        free(a); free(b);
        break;
    }
    case K_DOGRULA:
        for (int i = 0; i < N; i++) f[i] = kosul(k->e, i) == 1 ? i : HATA;
        break;
    case K_IKEN: {
        int *govde = anlam(k->k1), *y = malloc(N * sizeof *y);
        for (int i = 0; i < N; i++) f[i] = ALT;                       /* g0: her yerde tanimsiz */
        printf("dongu (satir %d), Kleene yinelemesi:\n", k->satir);
        for (int tur = 1;; tur++) {
            int tanimli = 0, degisen = 0;
            for (int i = 0; i < N; i++) {                             /* y = F(f) */
                int c = kosul(k->e, i);
                y[i] = c < 0 ? HATA : c ? uygula(f, govde[i]) : i;
                tanimli += y[i] != ALT;
                degisen += y[i] != f[i];
            }
            printf("  F^%-3d(alt): %4d / %d durumda tanimli\n", tur, tanimli, N);
            memcpy(f, y, N * sizeof *f);
            if (!degisen) { printf("  F^%d = F^%d: en kucuk sabit nokta bulundu\n", tur, tur - 1); break; }
        }
        free(govde); free(y);
        break;
    }
    }
    return f;
}

void gosterim(long long alt, long long ust) {
    alt_s = alt; ust_s = ust;
    double n = 1;
    for (int i = 0; i < P.n; i++) n *= boyut(i);
    if (n > 4e6) { printf("durum uzayi cok buyuk (%.0f)\n", n); return; }
    N = (int)n;
    (void)genislik;
    printf("durum uzayi: %d degisken, %d durum\n", P.n, N);
    int *f = anlam(P.govde);
    int sonlanan = 0, alt_say = 0, hata = 0, uyusan = 0;
    for (int i = 0; i < N; i++) {
        if (f[i] == ALT) alt_say++; else if (f[i] == HATA) hata++; else sonlanan++;
        Durum s, t;                                                    /* islemsel semantikle karsilastir */
        coz(i, &s);
        int r = buyuk_calistir(&s, 0, 0, 100000);
        int beklenen = r == 2 ? ALT : r == 1 ? HATA : kodla(&s);
        if (beklenen == f[i]) uyusan++;
        else if (uyusan == i) {
            coz(i, &t);
            printf("  uyusmazlik: "); durum_yaz(stdout, &t); printf("\n");
        }
    }
    printf("[[program]]: %d durumda sonlaniyor, %d durumda tanimsiz (sonlanmiyor), %d durumda hata\n",
           sonlanan, alt_say, hata);
    printf("buyuk adim yorumlayicisiyla %d/%d durumda ayni sonuc\n", uyusan, N);
    int gosterilen = 0;
    for (int i = 0; i < N && gosterilen < 4; i++) {
        if (f[i] != ALT) continue;
        Durum s; coz(i, &s);
        printf("  ornek tanimsiz: "); durum_yaz(stdout, &s); printf("\n");
        gosterilen++;
    }
    free(f);
}
```

`anlam`, Bölüm 1'deki tanımların birebir kopyası: `K_SIRA` iki tabloyu bileştiriyor (`uygula(b, a[i])`), `K_EGER` koşula göre iki tablodan seçiyor. `K_IKEN`'de gövdenin tablosu bir kez hesaplanıp Kleene döngüsü dönüyor. Tanımsız (`ALT`) ve hata (`HATA`: aralık dışına çıkan bir değer, sıfıra bölme, yanlış `assert`) iki özel değer; bileşke ikisini de yayıyor.

Öklid'in çıkarmalı en büyük ortak bölen algoritması:

```c
# Oklid: cikarmayla en buyuk ortak bolen
int a, b;
while (a != b) {
    if (a > b) {
        a = a - b;
    } else {
        b = b - a;
    }
}
```

```text
$ ./kucuk -gosterim=0..8 ornek/obeb.k
durum uzayi: 2 degisken, 81 durum
dongu (satir 3), Kleene yinelemesi:
  F^1  (alt):    9 / 81 durumda tanimli
  F^2  (alt):   17 / 81 durumda tanimli
  F^3  (alt):   25 / 81 durumda tanimli
  F^4  (alt):   37 / 81 durumda tanimli
  F^5  (alt):   53 / 81 durumda tanimli
  F^6  (alt):   57 / 81 durumda tanimli
  F^7  (alt):   61 / 81 durumda tanimli
  F^8  (alt):   65 / 81 durumda tanimli
  F^9  (alt):   65 / 81 durumda tanimli
  F^9 = F^8: en kucuk sabit nokta bulundu
[[program]]: 65 durumda sonlaniyor, 16 durumda tanimsiz (sonlanmiyor), 0 durumda hata
buyuk adim yorumlayicisiyla 81/81 durumda ayni sonuc
  ornek tanimsiz: {a=1, b=0}
  ornek tanimsiz: {a=2, b=0}
  ornek tanimsiz: {a=3, b=0}
  ornek tanimsiz: {a=4, b=0}
```

81 durumun 9'u (`a == b`) sıfır turda bitiyor: $F^1(\bot)$. Her yineleme bir tur daha ekliyor; en uzun süren girdi 7 tur (`a = 8, b = 1` ya da tersi) olduğu için $F^8(\bot)$'da artış duruyor ve $F^9 = F^8$. Sonuçta 16 durum tanımsız kaldı: biri sıfır, öteki sıfırdan farklı olan girdiler (`a = 0, b = 3` için `b = b - 0` sonsuza dek). Bunlar programın gerçekten sonlanmadığı durumlar; en küçük sabit nokta onlara bir değer uydurmadı. Son satır, aynı 81 durumu Ders 17.7'deki büyük adım yorumlayıcısıyla (adım sınırıyla) çalıştırıp karşılaştırıyor: iki semantik her durumda aynı sonucu veriyor.

Birden çok sabit noktanın olduğu örnek:

```c
int x;
while (x != 3) {
    skip;
}
```

```text
$ ./kucuk -gosterim=0..5 ornek/bos.k
durum uzayi: 1 degisken, 6 durum
dongu (satir 2), Kleene yinelemesi:
  F^1  (alt):    1 / 6 durumda tanimli
  F^2  (alt):    1 / 6 durumda tanimli
  F^2 = F^1: en kucuk sabit nokta bulundu
[[program]]: 1 durumda sonlaniyor, 5 durumda tanimsiz (sonlanmiyor), 0 durumda hata
buyuk adim yorumlayicisiyla 6/6 durumda ayni sonuc
  ornek tanimsiz: {x=0}
  ornek tanimsiz: {x=1}
  ornek tanimsiz: {x=2}
  ornek tanimsiz: {x=4}
```

İkinci yineleme birinciyle aynı: döngü gövdesi hiçbir şey değiştirmediği için $F^2(\bot) = F^1(\bot)$. Yalnızca `x = 3`'te tanımlı.

### Sonlu yaklaşımın sınırı

Durum uzayını sınırlamak bir yaklaşım; bir ara değer aralığın dışına çıkınca gerçek programın ne yaptığını bilmiyoruz. Sınırlı aralıkta Collatz dizisi:

```c
# x cift ise ikiye boler, tek ise 3x+1 (sinirli aralikta Collatz)
int x, adim;
adim = 0;
while (x > 1) {
    if (x % 2 == 0) {
        x = x / 2;
    } else {
        x = 3 * x + 1;
    }
    adim = adim + 1;
}
```

```text
$ ./kucuk -gosterim=0..20 ornek/cift.k
durum uzayi: 2 degisken, 441 durum
dongu (satir 4), Kleene yinelemesi:
  F^1  (alt):  201 / 441 durumda tanimli
  F^2  (alt):  270 / 441 durumda tanimli
  F^3  (alt):  297 / 441 durumda tanimli
  F^4  (alt):  322 / 441 durumda tanimli
  F^5  (alt):  345 / 441 durumda tanimli
  F^6  (alt):  366 / 441 durumda tanimli
  F^7  (alt):  385 / 441 durumda tanimli
  F^8  (alt):  415 / 441 durumda tanimli
  F^9  (alt):  429 / 441 durumda tanimli
  F^10 (alt):  441 / 441 durumda tanimli
  F^11 (alt):  441 / 441 durumda tanimli
  F^11 = F^10: en kucuk sabit nokta bulundu
  uyusmazlik: {x=7, adim=0}
[[program]]: 252 durumda sonlaniyor, 0 durumda tanimsiz (sonlanmiyor), 189 durumda hata
buyuk adim yorumlayicisiyla 252/441 durumda ayni sonuc
```

189 durum "hata": `x = 7`'den başlayan dizi 22'ye çıkıyor ve aralığın dışına taşıyor. Gerçek program (büyük adım yorumlayıcısı 64 bit tam sayılarla çalışıyor) bu girdilerde sonlanıyor; iki semantik ancak aralığın içinde kalan 252 durumda karşılaştırılabiliyor. Sonsuz uzayda en küçük sabit noktayı hesaplamak genel olarak mümkün değil (durma problemi); gösterimsel semantik onu **tanımlıyor**, hesaplamıyor.

## 5. Neden işe yarıyor?

Gösterimsel semantiğin işlemsel semantiğe göre üstünlüğü, programlar hakkında **denklemlerle** akıl yürütmeye izin vermesi:

- **Döngü açma doğru:** `while (b) S` ile `if (b) { S; while (b) S }` aynı anlamda, çünkü $W = F(W)$. Faz 16.17'deki döngü açma dönüşümü bu eşitliğin bir uygulaması.
- **Döngüden değişmez kod çıkarmak doğru** (yeterli koşullarla): ispat, iki programın fonksiyonellerinin sabit noktalarının eşit olduğunu göstermekten geçiyor. Bunun için kullanılan ilke **sabit nokta tümevarımı**: bir özellik ⊥ için doğruysa ve *F* tarafından korunuyorsa, en küçük sabit nokta için de doğru.
- **Tam soyutluk.** İdeal bir semantikte iki program ancak hiçbir bağlam onları ayırt edemiyorsa aynı anlama sahip olmalı. Kucuk için bu doğru; daha zengin diller için (örneğin paralellik içeren ya da üst düzey fonksiyonlu diller) böyle bir semantik bulmak onlarca yıllık bir araştırma problemi oldu (PCF'nin tam soyut modeli, 1990'larda oyun semantiğiyle).

---

## Alıştırmalar

**1** – $\mathcal{C}[\![\texttt{if}\ (x > 0)\ \{ y = x; \}\ \texttt{else}\ \{ y = -x; \}]\!]$'ı bir fonksiyon olarak yaz. Bu program hangi tek atamayla aynı anlama sahip?

**2** – `while (x > 0) { x = x - 1; }` için *F*'yi yaz. $F^1(\bot)$, $F^2(\bot)$ ve $F^3(\bot)$ hangi durumlarda tanımlı, ne veriyor? En küçük sabit nokta nedir?

**3** – `while (x > 0) { x = x - 1; }` için en küçük olmayan bir sabit nokta bulabilir misin?

**4** – `-gosterim=0..8` ile `obeb.k` 9 yinelemede durdu. `-gosterim=0..15` ile kaç yineleme gerekir? Önce tahmin et.

<details>
<summary>Cevaplar</summary>

**1** – $\sigma \mapsto \sigma[y \mapsto |\sigma(x)|]$. Kucuk'ta mutlak değer işleci olmadığı için tek bir atama yazılamıyor; ama `y = x * x / x` gibi denemeler `x = 0`'da sıfıra bölme hatası veriyor. Anlamı aynı olan bir program bulmak, programların eşitliğini gösterimsel düzeyde kontrol etmek demek.

**2** – $F(g)\,\sigma = g(\sigma[x \mapsto \sigma(x) - 1])$ eğer $\sigma(x) > 0$, yoksa σ. $F^1(\bot)$: yalnızca $x \le 0$'da tanımlı, σ'yı veriyor. $F^2(\bot)$: ayrıca $x = 1$'de, $\sigma[x \mapsto 0]$. $F^3(\bot)$: $x \le 2$. Limit: $x \le 0$ ise σ, $x > 0$ ise $\sigma[x \mapsto 0]$; her yerde tanımlı.

**3** – Bulamazsın: en küçük sabit nokta her durumda tanımlı ve tanımlı noktalarda başka bir sabit noktanın aynı değeri vermesi gerekiyor (sıralamada üstünde olan aynı değerleri taşır). Her yerde tanımlı bir fonksiyonun üstünde başka fonksiyon yok; sabit nokta tek. Birden fazla sabit nokta ancak program bazı durumlarda sonlanmıyorsa (o durumlarda "keyfi değer" seçilebildiği için) ortaya çıkıyor.

**4** – En uzun süren girdi `a = 15, b = 1` (ya da tersi): 14 tur. $F^{15}(\bot)$ tümünü kapsar, $F^{16} = F^{15}$: 16 yineleme. Genel olarak `0..N` için *N* + 1.

</details>

---

## Kaynaklar

- Dana Scott ve Christopher Strachey, "Toward a Mathematical Semantics for Computer Languages", Oxford PRG-6, 1971.
- Hanne Riis Nielson ve Flemming Nielson, *Semantics with Applications: An Appetizer*, Springer, 2007, Bölüm 5 ("Denotational Semantics").
- Glynn Winskel, *The Formal Semantics of Programming Languages*, MIT Press, 1993, Bölüm 5 ve 8.
- B. A. Davey ve H. A. Priestley, *Introduction to Lattices and Order*, 2. baskı, Cambridge, 2002, Bölüm 8 (CPO'lar ve sabit nokta teoremleri).
- Samson Abramsky, Radha Jagadeesan ve Pasquale Malacaria, "Full Abstraction for PCF", *Information and Computation* 163(2), 2000.

**Sıradaki ders:** Hoare mantığı. Programın ne yaptığını değil ne sağladığını söylemek: {P} S {Q} üçlüleri, atama, sıra, koşul ve döngü kuralları, döngü değişmezleri; bir üçlüyü çalışma zamanında denetlemek ve küçük bir girdi aralığını tamamen taramak.
