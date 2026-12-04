---
title: "14.3 Deterministik olmayan otomat (NFA)"
description: "Determinizm şartını gevşetmek: bir durumdan aynı simgeyle birden çok duruma gitmek, hiç gidememek ve hiç simge okumadan ε-geçişi yapmak; NFA'nın 'en az bir yol kabul ediyorsa kabul' anlamı ve 'doğru tahmini yapan makine' sezgisi; 64 bitlik bit kümeleriyle C'de ε-kapanış, küme simülasyonu ve alt küme yapısı (Rabin–Scott 1959); (a|ab)* için ε-geçişli üç durumlu bir NFA'dan dört durumlu DFA; 'sondan n. simge a' dilinde NFA'nın n+1, DFA'nın tam 2^n duruma ulaşması (n = 10'da 1024) ve her n için 32767 dizgide üç tanıyıcının birebir uyuşması; NFA ile DFA'nın aynı dilleri tanıdığı ama boyut farkının üstel olabildiği."
---

Ders 14.2'deki DFA'da her durum ve her simge için **tam olarak bir** sonraki durum vardı. Bu derste bu şartı kaldırıyoruz. Elde edeceğimiz makine, kâğıt üzerinde tasarlaması çok daha kolay, ve Ders 14.4'te bir düzenli ifadeyi makineye çevirmenin doğal ara adımı olacak. Sonra da onun **her zaman** bir DFA'ya çevrilebildiğini göreceğiz: sonlu otomatların gücünü artırmıyor, yalnızca anlatımını kolaylaştırıyor. Ama bir bedelle.

---

## 1. Tanım

Bir **deterministik olmayan sonlu otomat** (NFA) da beşli bir yapı, $N = (Q, \Sigma, \delta, q_0, F)$, tek fark geçiş fonksiyonunda:

$$
\delta : Q \times (\Sigma \cup \{\varepsilon\}) \to \mathcal{P}(Q)
$$

$\delta(q, a)$ artık bir durum değil, durumlar **kümesi** ($\mathcal{P}(Q)$, $Q$'nun kuvvet kümesi, Ders 6.5). Üç yeni şey mümkün:

- **Birden çok seçenek.** $\delta(q, a) = \{q_1, q_2\}$: $q$'dan $a$ ile iki farklı yere gidilebiliyor.
- **Hiç seçenek yok.** $\delta(q, a) = \emptyset$: bu yol burada **ölüyor**. (DFA'da bunun için açıkça bir ölü durum yazmak gerekiyordu.)
- **ε-geçişleri.** $\delta(q, \varepsilon)$: hiçbir simge okumadan geçilebilen durumlar. Makine, "kendiliğinden" bir durumdan diğerine atlayabiliyor.

Bir NFA bir dizgiyi, **başlangıçtan bir kabul durumuna giden en az bir yol** varsa kabul ediyor: yoldaki simgeler (ε'lar atlanarak) dizgiyi oluşturmalı. Yolların bazıları ölse, bazıları kabul etmeyen bir durumda bitse de, tek bir başarılı yol yetiyor.

Bunu düşünmenin iki yolu var:

- **Tahmin eden makine.** NFA, her seçim noktasında **doğru** seçeneği sihirli bir biçimde tahmin ediyor. Kabul eden bir yol varsa onu buluyor.
- **Paralel makine.** NFA, her seçim noktasında kendini **kopyalıyor** ve her kopya bir seçeneği izliyor. Herhangi bir kopya kabul durumunda biterse makine kabul ediyor. Bir anda var olan kopyaların durumları bir **küme**.

İkinci bakış, NFA'yı bir bilgisayarda çalıştırmanın yolunu veriyor.

### Bir örnek: sondan üçüncü simge

$\Sigma = \{a, b\}$ üzerinde, **sondan üçüncü** simgesi `a` olan dizgiler: `abb`, `baaa`, `aab`... Bir NFA için çok kolay:

```
   q0 --a,b--> q0        (bekle: dizginin basi)
   q0 --a-->   q1        (tahmin: bu a, sondan ucuncu)
   q1 --a,b--> q2 --a,b--> q3 (kabul)
```

$q_0$, her `a`'da "bu sondan üçüncü olabilir" diye **tahmin** edip $q_1$'e dallanıyor, ya da beklemeye devam ediyor. Tahmin doğruysa tam iki simge sonra dizgi bitiyor ve $q_3$'te kabul. Yanlışsa (`a`'dan sonra iki değil üç simge varsa) $q_3$'ten sonra gelen simge için hiçbir geçiş yok ve o kopya ölüyor. 4 durum, ve tasarımı "dili tarif etmek" kadar doğrudan.

Aynı dil için bir DFA tasarlamayı dene: makine, okuduğu **son üç simgeyi** hatırlamak zorunda (hangisinin sondan üçüncü olacağını bilemiyor), ve bunun için $2^3 = 8$ durum gerekiyor. Birazdan bunu ölçeceğiz.

---

## 2. NFA'yı çalıştırmak: küme simülasyonu

Paralel bakışı doğrudan koda çevirelim. Bir anda var olan kopyaların durumları bir küme; en fazla 64 durumlu NFA'lar için bu küme **64 bitlik bir sayı** (Ders 5.20'deki bit kümesi): $q$. bit, "bir kopya $q$ durumunda".

```c
/* nfa.h: en fazla 64 durumlu NFA, durum kumeleri 64 bitlik bit kumesi (Ders 5.20) */
#ifndef NFA_H
#define NFA_H
#include <stdint.h>

#define AZ_DURUM 64
#define AZ_SIMGE 2                         /* alfabe: 'a' = 0, 'b' = 1 */
typedef uint64_t Kume;

typedef struct {
    int n;                                  /* durum sayisi */
    int bas;
    Kume kabul;
    Kume gec[AZ_DURUM][AZ_SIMGE];           /* gec[q][a]: q'dan a ile gidilebilen durumlar KUMESI */
    Kume eps[AZ_DURUM];                     /* eps[q]: q'dan bir ε-gecisiyle gidilebilenler */
} NFA;

Kume eps_kapanis(const NFA *m, Kume S);                 /* S'den yalnizca ε ile ulasilabilen her sey */
Kume adim(const NFA *m, Kume S, int simge);             /* S'den simgeyle, sonra ε-kapanis */
int  nfa_tani(const NFA *m, const char *w);             /* kume simulasyonu */

#define AZ_DFA 4096
typedef struct { int n; Kume kume[AZ_DFA]; int gec[AZ_DFA][AZ_SIMGE]; uint8_t kabul[AZ_DFA]; } DFA;
void alt_kume(const NFA *m, DFA *d);                    /* NFA -> DFA, yalnizca ulasilabilen durumlar */
int  dfa_tani(const DFA *d, const char *w);
#endif
```

```c
/* nfa.c: ε-kapanis, kume simulasyonu ve alt kume yapisi */
#include <stdio.h>
#include <stdlib.h>
#include "nfa.h"

Kume eps_kapanis(const NFA *m, Kume S) {
    Kume onceki;
    do {                                    /* sabit noktaya kadar: S = S ∪ eps(S) */
        onceki = S;
        for (int q = 0; q < m->n; q++)
            if (S >> q & 1) S |= m->eps[q];
    } while (S != onceki);
    return S;
}

Kume adim(const NFA *m, Kume S, int a) {
    Kume T = 0;
    for (int q = 0; q < m->n; q++)
        if (S >> q & 1) T |= m->gec[q][a];
    return eps_kapanis(m, T);
}

int nfa_tani(const NFA *m, const char *w) {
    Kume S = eps_kapanis(m, (Kume)1 << m->bas);
    for (; *w; w++) S = adim(m, S, *w - 'a');
    return (S & m->kabul) != 0;             /* kumede EN AZ BIR kabul durumu varsa kabul */
}

void alt_kume(const NFA *m, DFA *d) {
    d->n = 0;
    d->kume[d->n++] = eps_kapanis(m, (Kume)1 << m->bas);   /* DFA'nin baslangic durumu */
    for (int i = 0; i < d->n; i++) {                        /* is listesi: yeni bulunan kumeler sona eklenir */
        d->kabul[i] = (d->kume[i] & m->kabul) != 0;
        for (int a = 0; a < AZ_SIMGE; a++) {
            Kume T = adim(m, d->kume[i], a);
            int j = 0;
            while (j < d->n && d->kume[j] != T) j++;        /* bu kume daha once goruldu mu? */
            if (j == d->n) {
                if (d->n == AZ_DFA) { fprintf(stderr, "DFA cok buyuk\n"); exit(1); }
                d->kume[d->n++] = T;
            }
            d->gec[i][a] = j;
        }
    }
}

int dfa_tani(const DFA *d, const char *w) {
    int q = 0;
    for (; *w; w++) q = d->gec[q][*w - 'a'];
    return d->kabul[q];
}
```

- **ε-kapanış.** Bir durum kümesinden yalnızca ε-geçişleriyle ulaşılabilen **her şey**. ε-geçişleri zincirlenebildiği için (q1 ε→ q0 ε→ ...) bir kez değil, **sabit noktaya kadar** (Ders 9.21) uygulanıyor: küme büyümeyi bırakınca dur. Her adım bir `|` (birleşim), ve küme en fazla 64 elemanlı olduğu için döngü en fazla 64 tur sürüyor.
- **Adım.** Kümedeki her durumdan simgeyle gidilebilen durumların birleşimi, ardından ε-kapanış.
- **Kabul.** Girdi bittiğinde kümede **en az bir** kabul durumu varsa: `(S & m->kabul) != 0`. Tanımdaki "en az bir yol"un tek satırlık hali.

Küme simülasyonunun maliyeti, karakter başına $O(|Q|)$ (kümedeki her durum için bir OR), DFA'nın $O(1)$'ine karşı. Ama hiçbir zaman **üstel** değil: kopyaların sayısı ne kadar artarsa artsın, aynı durumdaki iki kopya aynı geleceğe sahip ve tek bir bit olarak birleşiyor. Ken Thompson'ın 1968'deki düzenli ifade motoru (Ders 14.4) tam olarak bu fikir.

---

## 3. Alt küme yapısı: NFA → DFA

Küme simülasyonuna dikkatle bakınca bir şey görülüyor: simülasyonun her anı bir durum **kümesi**, ve bir sonraki küme yalnızca şimdiki kümeye ve okunan simgeye bağlı. Yani simülasyonun kendisi bir DFA: durumları NFA durumlarının **kümeleri**, geçişi `adim`. $|Q|$ durumlu bir NFA için en fazla $2^{|Q|}$ olası küme var, sonlu bir sayı. Bu DFA'yı önceden, bütün olası kümeleri hesaplayarak kurmak, **alt küme yapısı** (subset construction; Rabin ve Scott, 1959).

`alt_kume` fonksiyonu yalnızca başlangıçtan **ulaşılabilen** kümeleri üretiyor: başlangıç kümesinden başlıyor, her yeni küme için her simgeyle `adim` uyguluyor ve daha önce görülmemiş bir küme çıkarsa listeye ekliyor. Ders 9.14'teki genişlik öncelikli arama, durumları kümeler olan bir graf üzerinde.

### ε-geçişli bir örnek

Ders 14.2'deki $(a \mid ab)^*$ dili, ε-geçişleriyle çok doğal bir NFA'ya sahip: "bir `a` oku, sonra isteğe bağlı bir `b` oku, sonra başa dön":

```c
/* epsilon.c: (a|ab)* icin ε-gecisli bir NFA ve ondan uretilen DFA */
#include <stdio.h>
#include <string.h>
#include "nfa.h"

int main(void) {
    static NFA m; static DFA d;
    /* q0 --a--> q1, q1 --ε--> q0, q1 --b--> q2, q2 --ε--> q0; kabul: q0 */
    m.n = 3; m.bas = 0; m.kabul = 1;
    m.gec[0][0] = 1 << 1;
    m.gec[1][1] = 1 << 2;
    m.eps[1] = 1 << 0;
    m.eps[2] = 1 << 0;
    printf("ε-kapanis({q1}) = %llx (q0 ve q1)\n", (unsigned long long)eps_kapanis(&m, 1 << 1));
    alt_kume(&m, &d);
    printf("DFA %d durum:\n", d.n);
    for (int i = 0; i < d.n; i++) {
        printf("  D%d = {", i);
        for (int q = 0, ilk = 1; q < m.n; q++) if (d.kume[i] >> q & 1) { printf("%sq%d", ilk ? "" : ",", q); ilk = 0; }
        printf("}%s  a->D%d  b->D%d\n", d.kabul[i] ? " *" : "  ", d.gec[i][0], d.gec[i][1]);
    }
    const char *ornek[] = { "", "a", "ab", "aab", "abab", "abb", "b", "ba", "aaba" };
    for (int i = 0; i < 9; i++)
        printf("  %-5s NFA %s  DFA %s\n", *ornek[i] ? ornek[i] : "ε", nfa_tani(&m, ornek[i]) ? "kabul" : "red  ", dfa_tani(&d, ornek[i]) ? "kabul" : "red");
}
```

```
$ clang -std=c11 -Wall -Wextra -O2 nfa.c epsilon.c -o epsilon && ./epsilon
ε-kapanis({q1}) = 3 (q0 ve q1)
DFA 4 durum:
  D0 = {q0} *  a->D1  b->D2
  D1 = {q0,q1} *  a->D1  b->D3
  D2 = {}    a->D2  b->D2
  D3 = {q0,q2} *  a->D1  b->D2
  ε    NFA kabul  DFA kabul
  a     NFA kabul  DFA kabul
  ab    NFA kabul  DFA kabul
  aab   NFA kabul  DFA kabul
  abab  NFA kabul  DFA kabul
  abb   NFA red    DFA red
  b     NFA red    DFA red
  ba    NFA red    DFA red
  aaba  NFA kabul  DFA kabul
```

Alt küme yapısı dört durumlu bir DFA üretti: $\{q_0\}$, $\{q_0, q_1\}$, $\{q_0, q_2\}$ ve boş küme. **Boş küme**, Ders 14.2'deki ölü durumun ta kendisi: bütün kopyalar ölmüş, ve hiçbir simge onları geri getiremez. NFA'da hiç yazmadığımız ölü durum, yapının doğal bir sonucu olarak ortaya çıktı.

Ders 14.2'de aynı dil için 3 durumlu bir DFA yazmıştık. Burada 4 var: $D_0 = \{q_0\}$ ve $D_3 = \{q_0, q_2\}$ aynı davranıyor (ikisi de kabul ediyor, ikisi de `a` ile $D_1$'e, `b` ile ölü duruma gidiyor). Alt küme yapısı **doğru** ama her zaman **en küçük** DFA'yı üretmiyor. Bu fazlalığı Ders 14.5'te bulup birleştireceğiz.

---

## 4. Üstel patlama

Şimdi "sondan $n$. simge `a`" dilini her $n$ için NFA olarak kurup DFA'ya çevirelim, ve üç tanıyıcıyı (NFA simülasyonu, üretilen DFA ve dilin tanımı) uzunluğu 14'e kadar **bütün** dizgilerde karşılaştıralım:

```c
/* sondan.c: "sondan n. simge a" dili -- NFA'da n+1 durum, DFA'da 2^n durum */
#include <stdio.h>
#include <string.h>
#include "nfa.h"

static void sondan_nfa(NFA *m, int n) {     /* q0 --a,b--> q0, q0 --a--> q1 --a,b--> q2 ... qn */
    memset(m, 0, sizeof *m);
    m->n = n + 1; m->bas = 0; m->kabul = (Kume)1 << n;
    m->gec[0][0] = 1 | 2; m->gec[0][1] = 1;  /* q0: a ile {q0, q1}'e "tahmin", b ile q0'da kal */
    for (int i = 1; i < n; i++) m->gec[i][0] = m->gec[i][1] = (Kume)1 << (i + 1);
}

static void kume_yaz(Kume S, int n) {
    printf("{");
    int ilk = 1;
    for (int q = 0; q < n; q++) if (S >> q & 1) { printf("%sq%d", ilk ? "" : ",", q); ilk = 0; }
    printf("}");
}

int main(void) {
    static NFA m; static DFA d;
    sondan_nfa(&m, 3);
    alt_kume(&m, &d);
    printf("n = 3: NFA %d durum, DFA %d durum\n", m.n, d.n);
    for (int i = 0; i < d.n; i++) {
        printf("  D%d = ", i); kume_yaz(d.kume[i], m.n);
        printf("%s  a->D%d  b->D%d\n", d.kabul[i] ? " *" : "  ", d.gec[i][0], d.gec[i][1]);
    }
    printf("\n  n   NFA   DFA   uzunluk <= 14 dizgide uyusma\n");
    for (int n = 1; n <= 10; n++) {
        sondan_nfa(&m, n); alt_kume(&m, &d);
        long dizgi = 0, uyusan = 0; char w[16];
        for (int u = 0; u <= 14; u++)                        /* {a,b}^u'nun butun dizgileri */
            for (long b = 0; b < (1L << u); b++) {
                for (int i = 0; i < u; i++) w[i] = (b >> (u - 1 - i) & 1) ? 'b' : 'a';
                w[u] = '\0';
                int beklenen = u >= n && w[u - n] == 'a';
                dizgi++;
                uyusan += nfa_tani(&m, w) == beklenen && dfa_tani(&d, w) == beklenen;
            }
        printf("%3d %5d %5d   %ld / %ld\n", n, m.n, d.n, uyusan, dizgi);
    }
}
```

```
$ clang -std=c11 -Wall -Wextra -O2 nfa.c sondan.c -o sondan && ./sondan
n = 3: NFA 4 durum, DFA 8 durum
  D0 = {q0}    a->D1  b->D0
  D1 = {q0,q1}    a->D2  b->D3
  D2 = {q0,q1,q2}    a->D4  b->D5
  D3 = {q0,q2}    a->D6  b->D7
  D4 = {q0,q1,q2,q3} *  a->D4  b->D5
  D5 = {q0,q2,q3} *  a->D6  b->D7
  D6 = {q0,q1,q3} *  a->D2  b->D3
  D7 = {q0,q3} *  a->D1  b->D0

  n   NFA   DFA   uzunluk <= 14 dizgide uyusma
  1     2     2   32767 / 32767
  2     3     4   32767 / 32767
  3     4     8   32767 / 32767
  4     5    16   32767 / 32767
  5     6    32   32767 / 32767
  6     7    64   32767 / 32767
  7     8   128   32767 / 32767
  8     9   256   32767 / 32767
  9    10   512   32767 / 32767
 10    11  1024   32767 / 32767
```

Üç gözlem:

- **$n = 3$'ün DFA'sı tam 8 durum**, ve her durum $q_0$'ı içeriyor (NFA $q_0$'da her zaman bekleyen bir kopya bırakıyor). Kümelerin geri kalanı, son üç simgeden hangilerinin `a` olduğunu kodluyor: $D_6 = \{q_0, q_1, q_3\}$, "son okunan `a`, ondan önceki `b`, ondan önceki `a`" demek, yani son üç simge `aba`. DFA, beklediğimiz gibi son üç simgeyi hatırlıyor.
- **NFA $n + 1$ durum, DFA $2^n$ durum.** $n = 10$'da 11'e karşı 1024. Ve bu DFA'ların hiçbiri küçültülemiyor (Alıştırma 3): her biri, o dil için **mümkün olan en küçük** DFA. Bu, NFA'nın DFA'ya göre **üstel olarak daha kısa** olabildiğinin kanıtı.
- **Her $n$ için 32 767 dizginin hepsinde uyuşma** ($2^0 + 2^1 + \cdots + 2^{14} = 2^{15} - 1$). NFA simülasyonu, alt küme yapısıyla üretilen DFA, ve dilin doğrudan tanımı ($w[u - n] = a$) aynı cevabı veriyor.

### Gücü aynı, maliyeti farklı

Sonuç, fazın ilk büyük teoremi:

> Her NFA için aynı dili tanıyan bir DFA vardır (alt küme yapısı). Dolayısıyla NFA'ların tanıdığı diller, tam olarak düzenli dillerdir.

Deterministik olmamak sonlu otomatlara **güç** katmıyor, yalnızca **kısalık** katıyor, ve bu kısalığın bedeli bazen üstel. Pratikte bu bir ödünleşme:

| | NFA simülasyonu | alt küme yapısıyla DFA |
| --- | --- | --- |
| kurulum | yok (NFA doğrudan) | en kötü $2^{\vert Q \vert}$ durum |
| karakter başına iş | $O(\vert Q \vert)$ | $O(1)$, bir tablo okuması |
| bellek | $O(\vert Q \vert)$ | en kötü $O(2^{\vert Q \vert} \cdot \vert \Sigma \vert)$ |

Bir lexer üreteci (Faz 15'teki `flex`), DFA'yı **bir kez**, derleme anında üretip sonsuz kez çalıştırdığı için ikinci sütunu seçiyor: lexer'ların düzenli ifadeleri pratikte nadiren patlıyor. `grep` gibi bir aracın ise her arama için yeni bir ifadesi var ve çoğu zaman metnin yalnızca bir kez taranması gerekiyor: o yüzden DFA'yı **tembel** (lazy) kuruyor: bir küme, ancak simülasyon sırasında ilk kez karşılaşıldığında hesaplanıp önbelleğe alınıyor (Alıştırma 5). RE2 ve Rust'ın `regex`'i bu yolla, hem doğrusal süreyi hem de makul belleği garanti ediyor.

---

## Alıştırmalar

**1** – Sondan üçüncü simge örneğinde DFA'nın $D_5 = \{q_0, q_2, q_3\}$ durumu, son üç simgenin hangileri olduğunu söylüyor? Her durum için bunu yazıp hiçbir iki durumun aynı son-üç-simge bilgisini taşımadığını göster.

**2** – $\Sigma = \{a, b\}$ üzerinde `abab` alt dizgisini **içeren** dizgileri tanıyan bir NFA yaz (5 durum; $q_0$ ve $q_4$'te her simgeyle kendi kendine döngü). Alt küme yapısı kaç durumlu bir DFA veriyor? Ders 9.9'daki KMP algoritmasının "hata fonksiyonu" ile bu DFA arasındaki ilişki ne?

**3** – "Sondan $n$. simge `a`" için $2^n$ durumdan daha küçük bir DFA olmadığını kanıtla. (İpucu: $u \neq v$ uzunluğu $n$ olan iki dizgi, $i$. konumda farklı olsun; $u$'ya ve $v$'ye $b^{i-1}$ eklenirse biri kabul edilir diğeri edilmez. Dolayısıyla $u$ ve $v$'yi okuduktan sonra DFA farklı durumlarda olmalı: Ders 14.5'teki Myhill–Nerode teoremi.)

**4** – NFA'nın **tümleyenini** almak için kabul ve kabul etmeyen durumları yer değiştirmek neden **yanlış**? "Sondan üçüncü simge `a`" NFA'sıyla bir karşı örnek bul. Doğru yol ne?

**5** – `nfa_tani`'yi **tembel** bir DFA'ya çevir: her kümeyi ilk kez karşılaşıldığında `DFA` yapısına ekle ve geçişi orada önbelleğe al; ikinci kez aynı kümeden aynı simgeyle geçerken `adim`'i çağırma. `n = 20` için (DFA'nın tamamı 1M durum) uzunluğu 1000 olan rastgele bir dizgiyi tanıyınca kaç küme oluşturuluyor?

<details>
<summary>Cevaplar</summary>

**1** – Bir küme, $q_k$'yi içeriyorsa "$k$ simge önce `a` okundu" demek ($q_1$ son simge, $q_2$ bir önceki, $q_3$ iki önceki). $D_5 = \{q_0, q_2, q_3\}$: son simge `b`, ondan önceki `a`, ondan önceki `a`: son üç simge `aab`. 8 durum, son üç simgenin 8 olası değerine birebir karşılık geliyor (başlangıçta henüz okunmamış simgeler `b` gibi davranıyor).

**2** – Alt küme yapısı **8** durumlu bir DFA veriyor (denediğimizde). İlk 5'i `abab`'ın şu ana kadar eşleşen en uzun önekine karşılık geliyor: 0, 1, 2, 3 ve 4 harf. Fazladan 3 durum, $q_4$'e (kabul) ulaşıldıktan **sonra** ortaya çıkıyor: $q_4$ kendi üzerinde döndüğü için kümede kalıyor, ama yanında hâlâ önek durumları taşınıyor ($\{q_0, q_1, q_4\}$, $\{q_0, q_2, q_4\}$...). Bunların hepsi kabul ediyor ve kabulden hiç çıkmıyor: Ders 14.5'teki küçültme onları tek bir duruma indirip 5 durumlu DFA'yı veriyor. Kabulden önceki 5 durum ve aralarındaki geçişler, tam olarak Ders 9.9'daki KMP algoritmasının "hata fonksiyonu": bir uyuşmazlıkta, eşleşen önekin en uzun uygun sonekine dönmek. KMP bu DFA'yı tabloyu kurmadan, hata fonksiyonuyla simüle ediyor.

**3** – İpucundaki gibi: $u_i = a$, $v_i = b$ olsun (diğer konumları ne olursa olsun). $u b^{i-1}$'in sondan $n$. simgesi $u_i = a$ (çünkü $n - i + 1 + i - 1 = n$), kabul; $v b^{i-1}$'inki $b$, red. DFA, $u$ ve $v$'den sonra aynı durumda olsaydı, aynı ek ($b^{i-1}$) ile aynı yere giderdi ve ikisini birden ya kabul ya red ederdi. Dolayısıyla $\{a, b\}^n$'nin $2^n$ dizgisinin her biri farklı bir duruma götürüyor.

**4** – NFA'da kabul, **en az bir** yolun kabul etmesi; tümleyen ise **hiçbir** yolun kabul etmemesi demek. Durumları yer değiştirmek "en az bir yol kabul **etmiyor**" dilini verir. Sondan üçüncü örneğinde `aaa` hem orijinalde (bir yol $q_3$'te bitiyor) hem de durumları değiştirilmiş NFA'da (başka bir yol $q_0$'da bitiyor) kabul edilir. Doğrusu: önce alt küme yapısıyla DFA'ya çevir, sonra DFA'nın kabul durumlarını tümle (Ders 14.2, Alıştırma 5).

**5** – Önbellekli `adim`: `int sonraki = gec[i][a]; if (sonraki < 0) { T = adim(...); ...; gec[i][a] = j; }`. Uzunluğu 1000 olan bir dizgi en fazla 1001 farklı kümeye uğrayabilir, dolayısıyla en fazla 1001 küme (pratikte rastgele bir dizgide bu sayıya yakın, çünkü her yeni son-20-simge penceresi yeni bir küme). Tam DFA'nın 1M durumunun binde biri.

</details>

---

## Kaynaklar

- Michael O. Rabin ve Dana Scott, "Finite Automata and Their Decision Problems", *IBM Journal of Research and Development*, 3(2), 1959 (NFA'nın tanımı ve alt küme yapısı; ikisi 1976 Turing Ödülü'nü bu makale için aldı).
- Michael Sipser, *Introduction to the Theory of Computation* (3. baskı), Bölüm 1.2 ("Nondeterminism").
- Hopcroft, Motwani, Ullman, *Introduction to Automata Theory, Languages, and Computation* (3. baskı), Bölüm 2.3–2.5 (NFA, ε-NFA, alt küme yapısı ve kötü durum örneği).
- Ken Thompson, "Regular Expression Search Algorithm", *Communications of the ACM*, 11(6), 1968.
- Russ Cox, "Regular Expression Matching Can Be Simple And Fast", 2007, ve "Regular Expression Matching: the Virtual Machine Approach", 2009 (swtch.com/~rsc/regexp).

**Sıradaki ders:** Düzenli ifadeler. Thompson yapısıyla bir düzenli ifadeyi NFA'ya çevirmek, kendi mini regex motorumuzu C'de yazmak, ve geri izleyen motorların neden üstel zamana düşebildiği.
