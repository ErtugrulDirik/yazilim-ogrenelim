---
title: "19.10 Program sentezi 1"
description: "Belirtimden program üretmek: niyet, arama uzayı ve arama tekniği üçlüsü; bir gramerle tanımlanan küçük bir ifade dili; girdi/çıktı örneklerinden en küçük ifadeyi bulan aşağıdan yukarı numaralandırma (boya göre program bankaları); gözlemsel eşdeğerlikle budama ve arama uzayını 2 ile 100 kat arasında küçültmesi, 8 düğümlü bir hedefte budamasız aramanın 16 milyonluk bankayı doldurması; |x|, işaret, 4'ün katına yuvarlama ve maksimum için sentezlenen programlar; aşırı uyum: dört örnekten çıkan ((y - 2) ? y : x) ve örnek eklendikçe doğru programa yakınsama; Occam yanlılığı; taşmasız ortalamanın küçük örneklerle yanlış genellenmesi; yukarıdan aşağı arama, FlashFill ve Sketch."
---

Ders 19.9'un süper optimizasyoncusu bir **belirtim** alıyordu: `isaret` fonksiyonunun C'de ve SMT-LIB'de tam tanımı. Gerçek hayatta tam bir belirtim çoğu zaman yok, ya da programın kendisi kadar uzun. Ama **örnekler** var: "3 ve 5 için 5, 9 ve 2 için 9, −4 ve −1 için −1". Bir insan bu üç örnekten `max(x, y)` istendiğini anlıyor. Bir program anlayabilir mi?

**Program sentezi** (program synthesis), bir niyetin ifadesinden onu karşılayan bir program bulmak. Gulwani, Polozov ve Singh'in kitabı (2017) her sentez aracını üç soruyla tarif ediyor:

| Boyut | Soru | Bu derste | Ders 19.11'de |
| --- | --- | --- | --- |
| **Niyet** | Kullanıcı ne istediğini nasıl söylüyor? | girdi/çıktı örnekleri | mantıksal bir belirtim (SMT) |
| **Arama uzayı** | Hangi programlar aday? | bir gramerin ürettiği ifadeler | aynı gramer, SyGuS biçiminde |
| **Arama tekniği** | Uzay nasıl geziliyor? | aşağıdan yukarı numaralandırma | karşı örnek güdümlü döngü (CEGIS) |

Ders 19.9 da bir sentezdi: niyet bir belirtim, arama uzayı komut dizileri, teknik kaba kuvvet. Bu ders arama uzayını bir **gramer** olarak tanımlıyor (Faz 14'ün bağlamdan bağımsız gramerleri) ve niyeti örneklere indiriyor.

---

## 1. Gramer

Adaylar, şu gramerin ürettiği ifadeler:

```text
E ::= x | y | z | 0 | 1 | 2
    | E + E | E - E | E * E | E & E | E | E | E ^ E
    | ~E | -E | E >> 1 | E << 1
    | E < E | (E ? E : E)
```

64 bitlik işaretli tamsayılar; `<` 0 ya da 1 döndürüyor, `? :` C'deki gibi. Bir ifadenin **boyu**, sözdizim ağacındaki düğüm sayısı: `(x < y) ? y : x` 6 düğüm (`?`, `<`, `x`, `y`, `y`, `x`). Sentezin hedefi örnekleri karşılayan **en küçük** ifade.

Gramer, arama uzayının tasarımı. Sabit olarak yalnızca 0, 1, 2 var; 7 gerekiyorsa `(2 << 1) + 2 + 1` gibi büyük bir ifadeyle kurulmalı. `>>` yalnızca 1 bit kaydırıyor. Döngü yok, dolayısıyla popcount gibi fonksiyonlar ancak açılmış biçimde (büyük) bulunabilir. Bir DSL tasarımcısının Faz 18'de verdiği kararların aynısı burada **sentezlenebilirliği** belirliyor: dil ne kadar küçük ve alana uygunsa, arama o kadar kısa.

## 2. Aşağıdan yukarı numaralandırma

En doğrudan yöntem, ifadeleri boyuna göre kurmak: 1 düğümlü ifadeler (yapraklar), sonra 2 düğümlüler (yapraklara tekli bir işlem), 3 düğümlüler (iki yaprağa bir ikili işlem ya da 2 düğümlülere tekli işlem), ... Boy *n*'deki ifadeler, daha küçük boylardaki ifadelerin birleşimleri: ikili bir işlem için çocukların boyları toplamı *n* − 1. Her boyun ifadeleri bir **bankada** tutuluyor; yeni ifadeler yalnızca bankalardaki eski ifadelerden kuruluyor.

Ders 19.9'daki gibi, her ifade kurulurken **örneklerdeki değerleri** hemen hesaplanıyor ve saklanıyor. Bir ifadenin değeri, çocuklarının saklanmış değerlerinden tek bir işlemle çıkıyor: ifadeyi yeniden değerlendirmek gerekmiyor. Hedef vektörle aynı değerleri veren ilk ifade, boy sırasıyla arandığı için **en küçük** çözüm.

```c
static i64 hesapla(int op, i64 a, i64 b, i64 c) {
    uint64_t ua = (uint64_t)a, ub = (uint64_t)b;
    switch (op) {
    case TOPLA: return (i64)(ua + ub);  case CIKAR: return (i64)(ua - ub);  case CARP: return (i64)(ua * ub);
    case VE: return a & b;  case VEYA: return a | b;  case XOR: return a ^ b;
    case DEGIL: return ~a;  case EKSI: return (i64)(0 - ua);  case SAG1: return a >> 1;  case SOL1: return (i64)(ua << 1);
    case KUCUK: return a < b;  case ITE: return a ? b : c;
    }
    return 0;
}

static int bulunan = -1;
static int ekle(int op, int a, int b, int c, int boy) {     /* 1: hedef bulundu */
    if (np == EP) { fprintf(stderr, "banka doldu\n"); exit(1); }
    i64 *v = deger(np);
    for (int i = 0; i < nornek; i++) {
        switch (op) {
        case X: case Y: case Z: v[i] = girdi[op - X][i]; break;
        case C0: v[i] = 0; break;  case C1: v[i] = 1; break;  case C2: v[i] = 2; break;
        default: v[i] = hesapla(op, deger(a)[i], b >= 0 ? deger(b)[i] : 0, c >= 0 ? deger(c)[i] : 0);
        }
    }
    uretilen++;
    if (oe && gorulmus(v)) { atilan++; return 0; }
    P[np] = (Prog){op, a, b, c, boy};
    if (oe) kaydet(np);
    np++;
    if (!memcmp(v, hedef, nornek * sizeof *v)) { bulunan = np - 1; return 1; }
    return 0;
}

    for (int boy = 1; boy <= en_cok_boy && !bitti; boy++) {
        boy_bas[boy] = np;
        if (boy == 1) {
            for (int op = X; op <= C2 && !bitti; op++) if (op >= C0 || op - X < ngirdi) bitti = ekle(op, -1, -1, -1, 1);
        } else {
            for (int op = TOPLA; op < NOP && !bitti; op++) {
                int n = arite(op);
                if (n == 1) {
                    for (int a = boy_bas[boy - 1]; a < boy_bas[boy] && !bitti; a++) bitti = ekle(op, a, -1, -1, boy);
                } else if (n == 2) {
                    for (int sa = 1; sa <= boy - 2 && !bitti; sa++) {
                        int sb = boy - 1 - sa;
                        if (degismeli(op) && sa > sb) break;
                        for (int a = boy_bas[sa]; a < boy_bas[sa + 1] && !bitti; a++)
                            for (int b = sa == sb && degismeli(op) ? a : boy_bas[sb]; b < boy_bas[sb + 1] && !bitti; b++)
                                bitti = ekle(op, a, b, -1, boy);
                    }
                } else {
                    for (int sa = 1; sa <= boy - 3 && !bitti; sa++)
                        for (int sb = 1; sa + sb <= boy - 2 && !bitti; sb++) {
                            int sc = boy - 1 - sa - sb;
                            for (int a = boy_bas[sa]; a < boy_bas[sa + 1] && !bitti; a++)
                                for (int b = boy_bas[sb]; b < boy_bas[sb + 1] && !bitti; b++)
                                    for (int c = boy_bas[sc]; c < boy_bas[sc + 1] && !bitti; c++)
                                        bitti = ekle(ITE, a, b, c, boy);
                        }
                }
            }
        }
        boy_bas[boy + 1] = np;
```

## 3. Gözlemsel eşdeğerlik

İki ifade **bütün örneklerde** aynı değerleri veriyorsa, sentezin bakış açısından ayırt edilemezler: hedefe hangisinin yer aldığı bir ifade uyuyorsa, ötekinin yer aldığı da uyar. Dolayısıyla bankada yalnızca **birini** (ilk bulunanı, yani küçüğünü) tutmak yeterli. Bu budama **gözlemsel eşdeğerlik** (observational equivalence; Udupa ve diğ., TRANSIT, PLDI 2013; Albarghouthi, Gulwani ve Kincaid, ESCHER, CAV 2013). Değer vektörlerinin bir hash kümesi (Ders 8.15) her yeni ifadeyi kontrol ediyor:

```c
/* gozlemsel esdegerlik: deger vektorlerinin hash kumesi */
#define HT (1 << 25)
static int *ht;
static unsigned vhash(const i64 *v) { uint64_t h = 1469598103934665603ull; for (int i = 0; i < nornek; i++) h = (h ^ (uint64_t)v[i]) * 1099511628211ull; return (unsigned)(h ^ h >> 29); }
static int gorulmus(const i64 *v) {
    for (unsigned i = vhash(v) & (HT - 1);; i = (i + 1) & (HT - 1)) {
        if (!ht[i]) return 0;
        if (!memcmp(deger(ht[i] - 1), v, nornek * sizeof *v)) return 1;
    }
}
static void kaydet(int p) { for (unsigned i = vhash(deger(p)) & (HT - 1);; i = (i + 1) & (HT - 1)) if (!ht[i]) { ht[i] = p + 1; return; } }
```

Etki çok büyük, çünkü küçük bir gramerde eşdeğer ifadeler bolca var: `x + y` ile `y + x`, `x - x` ile `0`, `~~x` ile `x`, `x & x` ile `x`, `-(-x)` ile `x`... Budama bu tekrarların bir sonraki boyda çoğalmasını önlüyor: her eşdeğerlik sınıfından **tek** temsilci kombinasyonlara giriyor. Ders 19.5'teki e-graph'ın sınıflarına benzer bir fikir, ama burada eşdeğerlik **ispatlanmış** değil, yalnızca örneklerde **gözlemlenmiş**.

| hedef | örnek | bulunan program | boy | budamalı üretilen | budamasız üretilen | oran |
| --- | --- | --- | --- | --- | --- | --- |
| x + x² | 6 | `(x + (x * x))` | 5 | 626 | 1 417 | 2,3 |
| maksimum | 6 | `((x < y) ? y : x)` | 6 | 39 385 | 242 556 | 6,2 |
| işaret | 7 | `((0 < x) - (x < 0))` | 7 | 22 690 | 303 609 | 13 |
| \|x\| | 7 | `((0 < x) ? x : -x)` | 7 | 60 320 | 1 429 378 | 24 |
| 4'ün katına yuvarla | 10 | `-(-x & -(2 << 1))` | 7 | 44 301 | 846 435 | 19 |
| (x² + y²) / 2 | 7 | `(((x * x) + (y * y)) >> 1)` | 8 | 997 594 (0,08 s) | > 16,7 milyon: banka doldu | > 17 |

Oran hedef büyüdükçe artıyor: her boyda birikerek çarpılıyor. Son satırda budamasız arama 8. boya bile ulaşamadan 16,7 milyon programlık bankayı doldurdu; budamalı arama aynı hedefi 0,08 saniyede buldu.

"4'ün katına yuvarla" satırı dikkat çekici. Faz 5'teki standart çözüm `(x + 3) & -4`; gramerde 3 sabiti olmadığı için bu 8 düğüm tutuyor. Sentezci 7 düğümlü bir alternatif buldu: `-(-x & -4)`. `-x`'i aşağı yuvarlamak, `x`'i yukarı yuvarlamanın negatifi; `-4` ise `-(2 << 1)`. Doğru mu? 10 örnekte doğru. Genel olarak da doğru (alıştırma 2), ama sentezci bunu **bilmiyor**.

## 4. Aşırı uyum

Örnekler eksik bir belirtim. Maksimum için dört örnekle başlayalım:

```text
$ ./sentez '3 5 -> 5' '9 2 -> 9' '-4 -1 -> -1' '7 7 -> 7'
  boy  1: bankada        5 program, uretilen          5, atilan          0, 0.00 s
  boy  2: bankada       12 program, uretilen         25, atilan          8, 0.00 s
  boy  3: bankada       60 program, uretilen        198, atilan        121, 0.00 s
  boy  4: bankada      265 program, uretilen       1103, atilan        761, 0.00 s
  boy  5: bankada     1323 program, uretilen       6441, atilan       4776, 0.00 s
  boy  6: bankada     6433 program, uretilen      35579, atilan      27481, 0.00 s
bulunan (boy 6): ((y - 2) ? y : x)
```

"`y` 2 değilse `y`, değilse `x`": dört örneğin dördünü de karşılıyor ve `(x < y) ? y : x` ile aynı boyda, ama ondan **önce** bulundu (`-` işlemi `<`'den önce deneniyor). Sentezci yanlış değil: verilen belirtimi karşılayan en küçük programı buldu. Belirtim eksikti. Bir örnek ekleyelim:

```text
$ ./sentez ... '2 -6 -> 2'
bulunan (boy 6): ((y & 1) ? y : x)
$ ./sentez ... '2 -6 -> 2' '-3 4 -> 4'
bulunan (boy 6): ((x < y) ? y : x)
```

Beşinci örnek `y = 2` hilesini çürüttü; sentezci "`y` tekse `y`" ile cevap verdi. Altıncı örnek onu da çürüttü ve doğru program çıktı. Daha fazla örnek eklemek sonucu değiştirmiyor. Mutlak değerde de aynı şey:

```text
$ ./sentez '3 -> 3' '-5 -> 5' '0 -> 0' '-1 -> 1' '100 -> 100'
bulunan (boy 7): (x ^ -((x < 0) << 1))
$ ./sentez '3 -> 3' '-5 -> 5' '0 -> 0' '-1 -> 1' '100 -> 100' '-100 -> 100'
bulunan (boy 7): ((0 < x) ? x : -x)
```

`x ^ -2` negatif tek sayıların bazıları için `|x|` veriyor (−1 → 1, −5 → 5), −100 için vermiyor (98).

Sentezcinin tercihi bir **yanlılık** (bias): örnekleri karşılayan programlardan en **küçüğünü** seçiyor. Bu, Occam'ın usturası: en basit açıklama. Çoğu zaman iyi bir tercih (doğru programlar genellikle küçük), ama "küçük" ile "doğru" aynı şey değil ve aynı boydaki adaylar arasında gramerin sırası karar veriyor. Makine öğrenmesindeki **aşırı uyum** (overfitting) burada tam karşılığını buluyor: model eğitim verisini ezberliyor, genellemiyor.

## 5. Sessiz hata: taşma

Asıl tehlikeli olan, örneklerin hiçbir zaman çürütmediği hatalar. Yukarı yuvarlanmış ortalama:

```text
$ ./sentez '3 5 -> 4' '9 2 -> 6' '0 0 -> 0' '1 2 -> 2' '7 7 -> 7' '100 1 -> 51' '-3 -6 -> -4' '-1 4 -> 2'
  boy  1: bankada        5 program, uretilen          5, atilan          0, 0.00 s
  boy  2: bankada       12 program, uretilen         25, atilan          8, 0.00 s
  boy  3: bankada       69 program, uretilen        198, atilan        112, 0.00 s
  boy  4: bankada      311 program, uretilen       1139, atilan        742, 0.00 s
  boy  5: bankada     1355 program, uretilen       4735, atilan       2983, 0.00 s
bulunan (boy 5): ((x - ~y) >> 1)
```

`x - ~y = x + y + 1`; sonuç `(x + y + 1) >> 1`. Sekiz örneğin sekizinde doğru ve bir insanın yazacağı ilk program da bu. Ama `x + y + 1` 64 bitte **taşabilir**: `x = y = 2⁶²` için `x + y + 1` işaretli aralığın dışına çıkıyor ve sonuç negatif. Ders 19.9'un süper optimizasyoncusu `ort_yukari` için taşmasız `(x | y) - ((x ^ y) >> 1)`'i bulmuştu, çünkü belirtimi 65 bitlik aritmetikle **tam** tanımlanmıştı. Örneklerde büyük sayılar olmadığı sürece hiçbir örnek tabanlı sentezci bu farkı göremez; büyük sayıları da kullanıcının düşünmesi gerekir. Ders 19.11'in cevabı: örnekleri kullanıcıdan değil, bir **doğrulayıcıdan** almak.

## 6. Diğer arama teknikleri

**Yukarıdan aşağı arama.** Gramerin başlangıç sembolünden başlayıp eksik ifadeleri (`E + ?`) adım adım tamamlamak. Kısmi bir ifade henüz değerlendirilemediği için gözlemsel eşdeğerlik kullanılamıyor, ama başka budamalar mümkün: örneğin çıktı tipinden ya da örneklerden **geriye doğru** çıkarım. `?` yerine ne gelirse gelsin `x * ?` çift bir girdi için çift çıktı veriyorsa ve hedef tekse, bu dal hemen kesilebilir. FlashFill (Gulwani, POPL 2011; Ders 20.19) bunu dizgiler için yapıyor: Excel'de birkaç örnekten metin dönüşümü sentezleyen özellik, bir yukarıdan aşağı arama ve örneklere göre ayrıştırılmış bir **sürüm uzayı** (version space algebra) kullanıyor.

**Olasılıksal yönlendirme.** Gramerin kurallarına olasılıklar verip (daha sık kullanılan kurallar daha olası) aramayı en olası ifadelerden başlatmak. Boy yerine olasılık sıralaması; son yıllarda bu olasılıklar bir sinir ağından geliyor (DeepCoder, Balog ve diğ., ICLR 2017).

**Taslak (sketch).** Kullanıcı programın iskeletini yazıyor, yalnızca **delikleri** sentezleniyor: `x * ?? + ??`. Armando Solar-Lezama'nın Sketch'i (2008) delikleri bir SAT/SMT problemi olarak çözüyor; arama tamamen çözücüye devrediliyor. Ders 19.11'in son bölümü bu yaklaşımı gösteriyor.

---

## Alıştırmalar

**1** – `sentez`'e `'5 -> 25' '3 -> 9' '-2 -> 4'` ver. Bulunan program nedir? `'0 -> 1'` eklersen ne olur? Neden?

**2** – `-(-x & -4)` ifadesinin her `x` için `x`'i 4'ün katına yukarı yuvarladığını ispatla. (İpucu: `-x & -4`, `-x`'i 4'ün katına **aşağı** yuvarlıyor.) Z3 ile de doğrula.

**3** – Gramere bir `E >> E` (değişken kaydırma) kuralı eklemek arama uzayını nasıl değiştirir? Hangi hedefler kısalır?

**4** – Gözlemsel eşdeğerlik, örnekler **yanlış** bir şey söylediğinde (ör. bir örnek yanlış yazılmışsa) ne olur? Sentezci bunu fark edebilir mi?

<details>
<summary>Cevaplar</summary>

**1** – `(x * x)`, boy 3. `'0 -> 1'` eklenince `x * x` artık uymuyor ve sentezci `(x ? (x * x) : 1)`'i buluyor (boy 6): "sıfır değilse kare, sıfırsa 1". Tek bir örnek programı iki katına büyüttü ve yapısını değiştirdi: bir **özel durum** eklendi. Kullanıcı için bu bir uyarı işareti olabilir: ya gerçekten özel bir durum var ya da örnek yanlış yazıldı.

**2** – İkiye tümleyende `-4 = ...11100`, `a & -4` `a`'nın son iki bitini siliyor: `a`'yı 4'ün katına aşağı yuvarlıyor, ⌊*a*/4⌋ · 4. *a* = −*x* için ⌊−*x*/4⌋ · 4 = −⌈*x*/4⌉ · 4, eksisi ⌈*x*/4⌉ · 4. SMT-LIB: `(assert (not (= (bvneg (bvand (bvneg x) #xfffffffffffffffc)) (bvand (bvadd x #x0000000000000003) #xfffffffffffffffc))))` sorgusuna Z3 `unsat` diyor. İki ifade 2⁶⁴ modunda **her** `x` için eşit (taşmalar dahil).

**3** – Her boyda ikili işlem sayısı birer artıyor; kombinasyon sayısı yaklaşık %10–15 büyüyor. `x << 2` (şu an `(x << 1) << 1`, 3 düğüm) değişmiyor, çünkü sabit 2 zaten var: `x << 2` da 3 düğüm. Kazanç, değişken miktarlı kaydırma gerektiren hedeflerde (`1 << x`, `x >> y`) ve büyük kaydırmalarda (`x >> 63` şu an çok büyük bir ifade; `2 << ...` ile 63 kurmak gerekiyor).

**4** – Sentezci yanlış örneği de karşılayan bir program arar ve büyük olasılıkla bulur: örnek sayısı az olduğu için her tutarsızlık bir koşulla "özel durum" olarak yamalanabilir (`(y - 2) ? y : x` gibi). Fark etmenin bir yolu boya bakmak: tek bir örneği çıkarınca çözüm çok küçülüyorsa, o örnek şüpheli. Gürültülü örneklerle sentez (noisy synthesis) ayrı bir araştırma alanı.

</details>

---

## Kaynaklar

- Sumit Gulwani, Oleksandr Polozov ve Rishabh Singh, *Program Synthesis*, Foundations and Trends in Programming Languages 4(1–2), 2017, Bölüm 1–4.
- Abhishek Udupa, Arun Raghavan, Jyotirmoy V. Deshmukh, Sela Mador-Haim, Milo M. K. Martin ve Rajeev Alur, "TRANSIT: Specifying Protocols with Concolic Snippets", *PLDI* 2013.
- Aws Albarghouthi, Sumit Gulwani ve Zachary Kincaid, "Recursive Program Synthesis", *CAV* 2013.
- Sumit Gulwani, "Automating String Processing in Spreadsheets Using Input-Output Examples", *POPL* 2011.
- Armando Solar-Lezama, *Program Synthesis by Sketching*, doktora tezi, UC Berkeley, 2008.
- Matej Balog, Alexander L. Gaunt, Marc Brockschmidt, Sebastian Nowozin ve Daniel Tarlow, "DeepCoder: Learning to Write Programs", *ICLR* 2017.

**Sıradaki ders:** Program sentezi 2. Karşı örnek güdümlü sentez (CEGIS): örnekleri bir SMT doğrulayıcısından almak; SyGuS biçimi; adayları numaralandırmak yerine sentezi tamamen çözücüye vermek.

---

## Ek: sentez'in tam kaynağı

<details>
<summary>sentez.c</summary>

```c
/* sentez.c: girdi/cikti orneklerinden en kucuk ifadeyi bulan asagidan yukari numaralandirma (Ders 19.10).
   kullanim: sentez [-oe0] [-boy N] 'x y -> z' 'x y -> z' ...    (1, 2 ya da 3 girdi: x, y, z)
   -oe0: gozlemsel esdegerlik budamasini kapat
   gramer: E ::= x | y | z | 0 | 1 | 2 | E + E | E - E | E * E | E & E | E | E | E ^ E
                 | ~E | -E | E >> 1 | E << 1 | E < E | (E ? E : E)       (64 bit isaretli) */
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

typedef int64_t i64;
enum { X, Y, Z, C0, C1, C2, TOPLA, CIKAR, CARP, VE, VEYA, XOR, DEGIL, EKSI, SAG1, SOL1, KUCUK, ITE, NOP };
static const char *ad[] = {"x", "y", "z", "0", "1", "2", "+", "-", "*", "&", "|", "^", "~", "-", ">> 1", "<< 1", "<", "?"};
static int arite(int op) { return op <= C2 ? 0 : op <= XOR || op == KUCUK ? 2 : op == ITE ? 3 : 1; }
static int degismeli(int op) { return op == TOPLA || op == CARP || op == VE || op == VEYA || op == XOR; }

#define EO 32                                    /* en cok ornek */
static int nornek, ngirdi;
static i64 girdi[3][EO], hedef[EO];

/* ---- program bankasi: her program bir kez, degerleri orneklerde ---- */
#define EP (1 << 24)
typedef struct { int op, a, b, c, boy; } Prog;
static Prog P[EP];
static i64 *degerler;                            /* program p'nin degerleri: degerler[p * nornek ...] */
#define deger(p) (degerler + (size_t)(p) * nornek)
static int np, boy_bas[32];
static int oe = 1;
static long uretilen, atilan;

/* gozlemsel esdegerlik: deger vektorlerinin hash kumesi */
#define HT (1 << 25)
static int *ht;
static unsigned vhash(const i64 *v) { uint64_t h = 1469598103934665603ull; for (int i = 0; i < nornek; i++) h = (h ^ (uint64_t)v[i]) * 1099511628211ull; return (unsigned)(h ^ h >> 29); }
static int gorulmus(const i64 *v) {
    for (unsigned i = vhash(v) & (HT - 1);; i = (i + 1) & (HT - 1)) {
        if (!ht[i]) return 0;
        if (!memcmp(deger(ht[i] - 1), v, nornek * sizeof *v)) return 1;
    }
}
static void kaydet(int p) { for (unsigned i = vhash(deger(p)) & (HT - 1);; i = (i + 1) & (HT - 1)) if (!ht[i]) { ht[i] = p + 1; return; } }

static i64 hesapla(int op, i64 a, i64 b, i64 c) {
    uint64_t ua = (uint64_t)a, ub = (uint64_t)b;
    switch (op) {
    case TOPLA: return (i64)(ua + ub);  case CIKAR: return (i64)(ua - ub);  case CARP: return (i64)(ua * ub);
    case VE: return a & b;  case VEYA: return a | b;  case XOR: return a ^ b;
    case DEGIL: return ~a;  case EKSI: return (i64)(0 - ua);  case SAG1: return a >> 1;  case SOL1: return (i64)(ua << 1);
    case KUCUK: return a < b;  case ITE: return a ? b : c;
    }
    return 0;
}
static int bulunan = -1;
static int ekle(int op, int a, int b, int c, int boy) {     /* 1: hedef bulundu */
    if (np == EP) { fprintf(stderr, "banka doldu\n"); exit(1); }
    i64 *v = deger(np);
    for (int i = 0; i < nornek; i++) {
        switch (op) {
        case X: case Y: case Z: v[i] = girdi[op - X][i]; break;
        case C0: v[i] = 0; break;  case C1: v[i] = 1; break;  case C2: v[i] = 2; break;
        default: v[i] = hesapla(op, deger(a)[i], b >= 0 ? deger(b)[i] : 0, c >= 0 ? deger(c)[i] : 0);
        }
    }
    uretilen++;
    if (oe && gorulmus(v)) { atilan++; return 0; }
    P[np] = (Prog){op, a, b, c, boy};
    if (oe) kaydet(np);
    np++;
    if (!memcmp(v, hedef, nornek * sizeof *v)) { bulunan = np - 1; return 1; }
    return 0;
}
static void yaz(int p) {
    Prog *q = &P[p];
    int n = arite(q->op);
    if (!n) { printf("%s", ad[q->op]); return; }
    if (q->op == ITE) { printf("("); yaz(q->a); printf(" ? "); yaz(q->b); printf(" : "); yaz(q->c); printf(")"); return; }
    if (n == 1) {
        if (q->op == SAG1 || q->op == SOL1) { printf("("); yaz(q->a); printf(" %s)", ad[q->op]); }
        else { printf("%s", ad[q->op]); yaz(q->a); }
        return;
    }
    printf("("); yaz(q->a); printf(" %s ", ad[q->op]); yaz(q->b); printf(")");
}

int main(int argc, char **argv) {
    int en_cok_boy = 13;
    ht = calloc(HT, sizeof *ht);
    for (int i = 1; i < argc; i++) {
        if (!strcmp(argv[i], "-oe0")) { oe = 0; continue; }
        if (!strcmp(argv[i], "-boy")) { en_cok_boy = atoi(argv[++i]); continue; }
        char *ok = strstr(argv[i], "->");
        if (!ok) { fprintf(stderr, "ornek 'x y -> z' bicminde olmali\n"); return 2; }
        char *q = argv[i]; int k = 0;
        while (q < ok) { char *son; i64 v = strtoll(q, &son, 0); if (son == q) break; girdi[k++][nornek] = v; q = son; }
        if (ngirdi && k != ngirdi) { fprintf(stderr, "ornekler ayni sayida girdi almali\n"); return 2; }
        ngirdi = k;
        hedef[nornek++] = strtoll(ok + 2, NULL, 0);
    }
    if (!nornek) { fprintf(stderr, "kullanim: sentez [-oe0] [-boy N] 'x y -> z' ...\n"); return 2; }
    degerler = malloc((size_t)EP * nornek * sizeof *degerler);
    struct timespec t0, t1; clock_gettime(CLOCK_MONOTONIC, &t0);
    int bitti = 0;
    for (int boy = 1; boy <= en_cok_boy && !bitti; boy++) {
        boy_bas[boy] = np;
        if (boy == 1) {
            for (int op = X; op <= C2 && !bitti; op++) if (op >= C0 || op - X < ngirdi) bitti = ekle(op, -1, -1, -1, 1);
        } else {
            for (int op = TOPLA; op < NOP && !bitti; op++) {
                int n = arite(op);
                if (n == 1) {
                    for (int a = boy_bas[boy - 1]; a < boy_bas[boy] && !bitti; a++) bitti = ekle(op, a, -1, -1, boy);
                } else if (n == 2) {
                    for (int sa = 1; sa <= boy - 2 && !bitti; sa++) {
                        int sb = boy - 1 - sa;
                        if (degismeli(op) && sa > sb) break;
                        for (int a = boy_bas[sa]; a < boy_bas[sa + 1] && !bitti; a++)
                            for (int b = sa == sb && degismeli(op) ? a : boy_bas[sb]; b < boy_bas[sb + 1] && !bitti; b++)
                                bitti = ekle(op, a, b, -1, boy);
                    }
                } else {
                    for (int sa = 1; sa <= boy - 3 && !bitti; sa++)
                        for (int sb = 1; sa + sb <= boy - 2 && !bitti; sb++) {
                            int sc = boy - 1 - sa - sb;
                            for (int a = boy_bas[sa]; a < boy_bas[sa + 1] && !bitti; a++)
                                for (int b = boy_bas[sb]; b < boy_bas[sb + 1] && !bitti; b++)
                                    for (int c = boy_bas[sc]; c < boy_bas[sc + 1] && !bitti; c++)
                                        bitti = ekle(ITE, a, b, c, boy);
                        }
                }
            }
        }
        boy_bas[boy + 1] = np;
        clock_gettime(CLOCK_MONOTONIC, &t1);
        double sn = t1.tv_sec - t0.tv_sec + (t1.tv_nsec - t0.tv_nsec) * 1e-9;
        printf("  boy %2d: bankada %8d program, uretilen %10ld, atilan %10ld, %.2f s\n", boy, boy_bas[boy + 1] - boy_bas[boy], uretilen, atilan, sn);
        if (sn > 100) { printf("  zaman siniri\n"); break; }
    }
    if (bulunan < 0) { printf("program bulunamadi\n"); return 1; }
    printf("bulunan (boy %d): ", P[bulunan].boy); yaz(bulunan); printf("\n");
    return 0;
}
```

</details>

