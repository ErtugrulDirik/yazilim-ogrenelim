---
title: "15.15 Tip denetimi"
description: "MiniC'nin tip kuralları, Ders 15.14'ün notasyonuyla ve C koduyla: tamsayı yükseltme ve olağan aritmetik dönüşümler (Ders 3.5–3.6) yukselt ve ortak_tip fonksiyonlarında; ikili işleçlerin kuralları ve kaydırmanın istisnası; -1 < 1u'nun tipli ağacı ve işaretli/işaretsiz karşılaştırma uyarısı; sabit katlamanın tek bir aritmetik tanımını paylaşması; altı tip hatası ve 'hata tipi' ile zincirleme hataların susturulması, Clang'la birebir aynı altı hata; ve dönüşüm kurallarının 150 rastgele programla Clang'a karşı sınanması."
---

Ders 15.14'te bir tip sisteminin kurallarla nasıl tanımlandığını gördük. MiniC'nin tip sistemi o oyuncak dilden çok daha büyük, ama yapısı aynı: AST'nin her düğüm türü için bir kural, ve her kural alt ifadelerin tiplerinden düğümün tipini çıkarıyor. Bu derste ifadelerin tip kurallarını yazıyoruz. Odakta C'nin en sinsi kuralları var: Ders 3'te elle izlediğimiz **tamsayı yükseltme** ve **olağan aritmetik dönüşümler**. Bu kuralları bir kez, doğru olarak bir fonksiyona yazmak, Ders 3'te onları ezberlemekten çok daha öğretici.

---

## 1. Kurallar

MiniC'nin toplama kuralları, Ders 15.14'ün notasyonuyla:

$$\frac{\Gamma \vdash e_1 : T_1 \quad \Gamma \vdash e_2 : T_2 \quad T_1, T_2 \text{ tamsayı} \quad T = \text{ortak}(T_1, T_2)}{\Gamma \vdash e_1 + e_2 : T}$$

$$\frac{\Gamma \vdash e_1 : T * \quad \Gamma \vdash e_2 : I \quad I \text{ tamsayı}}{\Gamma \vdash e_1 + e_2 : T *}\ \text{(işaretçi aritmetiği)}$$

$\text{ortak}$, C'nin olağan aritmetik dönüşümleri. İkinci kural Ders 15.17'nin konusu. Karşılaştırmaların kuralı da benzer, ama sonuç tipi her zaman `int` (C'de `bool` yok, karşılaştırma 0 ya da 1 veriyor).

Kurallar tipleri **bulmakla** kalmıyor, **dönüşümleri** de belirliyor: `c + 1`'de `c` bir `char` ise, toplama `int` türünde yapılıyor ve `c` önce `int`'e çevriliyor. MiniC bu dönüşümleri ağaca `DONUSUM` düğümleri olarak ekliyor (Ders 15.16). Böylece semantik analizden sonra her işlecin iki işleneni **aynı tipte**, ve yorumlayıcı ile kod üretici dönüşüm kurallarını hiç bilmek zorunda kalmıyor.

---

## 2. Yükseltme ve olağan aritmetik dönüşümler

```c
/* ---- yardimcilar ---- */
static Dugum *yeni(DugumTur tur, Konum k, Tip *t, Dugum *a) {
    Dugum *d = dugum(tur, k);
    d->tip = t; d->a = a;
    return d;
}

static Dugum *sayi(int64_t v, Tip *t, Konum k) {
    Dugum *d = dugum(D_SAYI, k);
    d->deger = v; d->tip = t;
    return d;
}

static Dugum *donusum(Dugum *e, Tip *hedef) {   /* e'yi hedef tipe cevir: gerekmiyorsa dugum ekleme */
    if (ayni_tip(e->tip, hedef)) return e;
    if (e->tur == D_SAYI && tamsayi_mi(hedef)) { /* sabitleri hemen katla */
        Dugum *d = sayi(donustur(e->deger, hedef), hedef, e->k);
        return d;
    }
    return yeni(D_DONUSUM, e->k, hedef, e);
}

static bool sifir_sabiti(Dugum *e) { return e->tur == D_SAYI && e->deger == 0 && tamsayi_mi(e->tip); }
static bool lvalue_mi(Dugum *e) { return e->tur == D_AD || e->tur == D_ICERIK || e->tur == D_UYE || e->tur == D_DIZGI; }

/* Ders 3.5: tamsayi yukseltme. char -> int. */
static Dugum *yukselt(Dugum *e) { return e->tip->tur == TP_CHAR ? donusum(e, tip_int) : e; }

/* Ders 3.6: olagan aritmetik donusumler, MiniC'nin uc tipi icin:
   biri long ise long; degilse biri unsigned ise unsigned; degilse int. */
static Tip *ortak_tip(Tip *a, Tip *b) {
    if (a->tur == TP_LONG || b->tur == TP_LONG) return tip_long;
    if (a->tur == TP_UNSIGNED || b->tur == TP_UNSIGNED) return tip_unsigned;
    return tip_int;
}
```

Ders 3.5'teki **tamsayı yükseltme**: `int`'ten küçük her tip (`char`, `short`, `bool`...) aritmetikten önce `int`'e çevriliyor. MiniC'de bunun tek örneği `char`. Ders 3.6'daki **olağan aritmetik dönüşümler** C standardında bir sayfa tutuyor, ama MiniC'nin üç tamsayı tipi (yükseltmeden sonra `int`, `unsigned`, `long`) için üç satıra iniyor:

1. Biri `long` ise ikisi de `long`.
2. Değilse, biri `unsigned` ise ikisi de `unsigned`.
3. Değilse ikisi de `int`.

Birinci kuralın inceliği: `long` ile `unsigned` karşılaştırılırken sonuç `long`, çünkü 64 bitlik `long` 32 bitlik `unsigned`'ın her değerini tutabiliyor. `int` ile `unsigned`'da ise ortak bir tip yok, ve C `unsigned`'ı seçiyor: `-1`, 4 294 967 295 oluyor. `unsigned long` olsaydı, `long` ile `unsigned long` arasında da aynı tuzak olacaktı.

`donusum`, bir ifadenin tipini değiştirmek için bir `DONUSUM` düğümü ekliyor, ama iki durumda eklemiyor: tip zaten aynıysa, ve ifade bir **sabitse**. Sabit `200`'ü `char`'a çevirmek, çalışma sırasında bir dönüşüm değil, derleme sırasında `-56` sayısı.

---

## 3. İkili işleçler

```c
/* ---- ikili islecler ---- */
static Dugum *ikili(Dugum *d) {
    Dugum *a = deger(d->a), *b = deger(d->b);
    TokTur op = d->islec;
    Tip *ta = a->tip, *tb = b->tip;
    d->a = a; d->b = b;
    if (ta == tip_hata || tb == tip_hata) { d->tip = tip_hata; return d; }
    if (op == P_ARTI || op == P_EKSI) {
        if (ta->tur == TP_ISARETCI && tamsayi_mi(tb)) { d->b = olcekle(b, ta, d->k); d->tip = ta; return d; }
        if (op == P_ARTI && tamsayi_mi(ta) && tb->tur == TP_ISARETCI) { d->a = b; d->b = olcekle(a, tb, d->k); d->tip = tb; return d; }
        if (op == P_EKSI && ta->tur == TP_ISARETCI && tb->tur == TP_ISARETCI) {   /* p - q: eleman sayisi */
            if (!ayni_tip(ta, tb)) hata_aralikli(d->ik, a->k, b->k, "farkli tipteki isaretciler cikarilamaz ('%s' ve '%s')", tip_metni(ta), tip_metni(tb));
            d->tip = tip_long;
            int boy = ta->taban->boyut;
            if (boy == 1) return d;
            Dugum *bol = dugum(D_IKILI, d->k);
            bol->islec = P_BOLU; bol->a = d; bol->b = sayi(boy, tip_long, d->k); bol->tip = tip_long;
            return bol;
        }
    }
    bool karsilastirma = op == P_ESITESIT || op == P_ESITDEGIL || op == P_KUCUK || op == P_BUYUK || op == P_KE || op == P_BE;
    if (karsilastirma && (ta->tur == TP_ISARETCI || tb->tur == TP_ISARETCI)) {
        if (ta->tur == TP_ISARETCI && sifir_sabiti(b)) d->b = sayi(0, ta, b->k);
        else if (tb->tur == TP_ISARETCI && sifir_sabiti(a)) d->a = sayi(0, tb, a->k);
        else if (ta->tur != TP_ISARETCI || tb->tur != TP_ISARETCI)
            hata_aralikli(d->ik, a->k, b->k, "isaretci ile tamsayi karsilastirilamaz ('%s' ve '%s')", tip_metni(ta), tip_metni(tb));
        else if (!ayni_tip(ta, tb) && ta->taban->tur != TP_VOID && tb->taban->tur != TP_VOID)
            hata_aralikli(d->ik, a->k, b->k, "farkli tipteki isaretciler karsilastiriliyor ('%s' ve '%s')", tip_metni(ta), tip_metni(tb));
        d->tip = tip_int;
        return d;
    }
    if (!tamsayi_mi(ta) || !tamsayi_mi(tb)) {
        hata_aralikli(d->ik, a->k, b->k, "'%s' islecinin islenenleri gecersiz ('%s' ve '%s')", TOKEN_ADLARI[op], tip_metni(ta), tip_metni(tb));
        d->tip = tip_hata;
        return d;
    }
    if (op == P_SOLKAY || op == P_SAGKAY) {       /* kaydirmada sonuc, yukseltilmis sol islenenin tipi */
        d->a = yukselt(a); d->b = yukselt(b);
        d->tip = d->a->tip;
    } else {
        Tip *t = ortak_tip(ta, tb);
        if (karsilastirma && isaretli_mi(ta) != isaretli_mi(tb) && t->tur == TP_UNSIGNED &&
            !(a->tur == D_SAYI && a->deger >= 0) && !(b->tur == D_SAYI && b->deger >= 0))
            uyari(d->k, "isaretli ve isaretsiz tamsayilar karsilastiriliyor ('%s' ve '%s'); isaretli taraf unsigned'a donusur",
                  tip_metni(ta), tip_metni(tb));
        d->a = donusum(a, t); d->b = donusum(b, t);
        d->tip = karsilastirma ? tip_int : t;
    }
    /* iki taraf da sabitse katla */
    if (d->a->tur == D_SAYI && d->b->tur == D_SAYI) {
        bool sb;
        int64_t v = aritmetik(op, d->a->deger, d->b->deger, d->a->tip, &sb);
        if (sb) { uyari(d->k, "sifira bolme"); return d; }
        return sayi(v, d->tip, d->k);
    }
    return d;
}
```

Kuralların sırası önemli: önce işaretçili durumlar (toplama, çıkarma, karşılaştırma), sonra tamsayı durumları. İki istisna var:

- **Kaydırmalar** olağan aritmetik dönüşümleri **kullanmıyor**: sonucun tipi, yükseltilmiş **sol** işlenenin tipi. `1 << 40L`'nin tipi `int` (ve sonuç tanımsız, çünkü 40 ≥ 32), `1L << 40` ise `long`.
- **İşaretli/işaretsiz karşılaştırma** bir uyarı alıyor, ama yalnızca işaretli taraf bir **sabit değilse**: `u < 10` güvenli, `i < u` değil. Clang'ın `-Wsign-compare`'i (`-Wextra`'da) aynı ayrımı yapıyor.

Son kısım **sabit katlama**: iki işlenen de sabitse, işlemin sonucu derleme sırasında hesaplanıyor. Hesabı `aritmetik` fonksiyonu yapıyor, ve bu, yorumlayıcının ve sanal makinenin de kullandığı **aynı** fonksiyon (Ders 15.19). Derleyicilerin sık düştüğü bir hata, sabit katlamanın çalışma anındaki aritmetikten farklı davranması: örneğin derleyicinin kendisini derleyen makinenin `int`'i ile hedef makinenin `int`'inin farklı genişlikte olması. Tek bir tanım bunu önlüyor.

Bir örnek ve tipli ağacı:

```c
#include <stdio.h>
int main(void) {
    char c = 'a';
    unsigned u = 1;
    long l = -2;
    int i = -1;
    printf("%d %d %ld %d\n", c + 1, i < u, l * u, (char)(c + 200));
    return 0;
}
```

```
$ ./minic -tipli ornekler/donusum.c
ornekler/donusum.c:7:37: uyari: isaretli ve isaretsiz tamsayilar karsilastiriliyor ('int' ve 'unsigned int'); isaretli taraf unsigned'a donusur
    7 |     printf("%d %d %ld %d\n", c + 1, i < u, l * u, (char)(c + 200));
      |                                     ^~~~~
  | `-CAGRI printf 'int'
  |   |-CURUME 'char *'
  |   | `-DIZGI "%d %d %ld %d\n" 'char[14]'
  |   |-IKILI + 'int'
  |   | |-DONUSUM 'int'
  |   | | `-YUKLE 'char'
  |   | |   `-AD c 'char' -> 3:10 [cerceve+0]
  |   | `-SAYI 1 'int'
  |   |-IKILI < 'int'
  |   | |-DONUSUM 'unsigned int'
  |   | | `-YUKLE 'int'
  |   | |   `-AD i 'int' -> 6:9 [cerceve+16]
  |   | `-YUKLE 'unsigned int'
  |   |   `-AD u 'unsigned int' -> 4:14 [cerceve+4]
  |   |-IKILI * 'long'
  |   | |-YUKLE 'long'
  |   | | `-AD l 'long' -> 5:10 [cerceve+8]
  |   | `-DONUSUM 'long'
  |   |   `-YUKLE 'unsigned int'
  |   |     `-AD u 'unsigned int' -> 4:14 [cerceve+4]
  |   `-DONUSUM 'int'
  |     `-DONUSUM 'char'
  |       `-IKILI + 'int'
  |         |-DONUSUM 'int'
  |         | `-YUKLE 'char'
  |         |   `-AD c 'char' -> 3:10 [cerceve+0]
  |         `-SAYI 200 'int'
  `-DON
```

Dört argüman, dört kural:

- `c + 1`: `c` (`char`) `int`'e yükseltiliyor (`DONUSUM 'int'`), `1` zaten `int`.
- `i < u`: `i`, `unsigned`'a çevriliyor. `-1 < 1u` olarak bilinen tuzak: sonuç 0. Uyarı tam bu satır için.
- `l * u`: `u`, `long`'a çevriliyor (1. kural). Sonuç `-2`, `unsigned` aritmetikteki gibi dev bir sayı değil.
- `(char)(c + 200)`: toplama `int`'te (`97 + 200 = 297`), cast onu `char`'a indiriyor (`297 - 256 = 41`), sonra `printf`'in değişken argümanı olduğu için **varsayılan argüman yükseltmesi** onu yeniden `int`'e çeviriyor. En dıştaki `DONUSUM 'int'` bu.

```
$ ./minic ornekler/donusum.c
98 0 -2 41
$ clang -Wextra -o donusum ornekler/donusum.c && ./donusum
ornekler/donusum.c:7:39: warning: comparison of integers of different signs: 'int' and 'unsigned int' [-Wsign-compare]
1 warning generated.
98 0 -2 41
```

---

## 4. Tip hataları

```c
struct P { int x; };
int main(void) {
    struct P p;
    int *q = 0;
    int a = p + 1;
    int b = q * 2;
    int c = !p;
    if (p) a = 1;
    q = q + q;
    return ~q;
}
```

```
$ ./minic ornekler/tip_hatalari.c
ornekler/tip_hatalari.c:5:15: hata: '+' islecinin islenenleri gecersiz ('struct P' ve 'int')
ornekler/tip_hatalari.c:6:15: hata: '*' islecinin islenenleri gecersiz ('int *' ve 'int')
ornekler/tip_hatalari.c:7:13: hata: '!' skaler bir islenen ister, 'struct P' verildi
ornekler/tip_hatalari.c:8:9: hata: if kosulu skaler bir tip olmali, 'struct P' degil
ornekler/tip_hatalari.c:9:11: hata: '+' islecinin islenenleri gecersiz ('int *' ve 'int *')
ornekler/tip_hatalari.c:10:12: hata: '~' tamsayi bir islenen ister, 'int *' verildi
6 hata uretildi.
$ clang -fsyntax-only ornekler/tip_hatalari.c
ornekler/tip_hatalari.c:5:15: error: invalid operands to binary expression ('struct P' and 'int')
ornekler/tip_hatalari.c:6:15: error: invalid operands to binary expression ('int *' and 'int')
ornekler/tip_hatalari.c:7:13: error: invalid argument type 'struct P' to unary expression
ornekler/tip_hatalari.c:8:5: error: statement requires expression of scalar type ('struct P' invalid)
ornekler/tip_hatalari.c:9:11: error: invalid operands to binary expression ('int *' and 'int *')
ornekler/tip_hatalari.c:10:12: error: invalid argument type 'int *' to unary expression
6 errors generated.
```

İki derleyici de aynı altı satırda aynı altı hatayı buluyor. İlk sürümde MiniC yedi hata veriyordu: 9. satırdaki `q + q` hatasından sonra toplamanın tipi `int` sayılıyordu, ve onu `q`'ya atamak "tamsayıdan işaretçiye örtük dönüşüm yok" diye ikinci bir hata üretiyordu. Ders 15.10'da bahsettiğimiz **hata tipi** bunu çözüyor. Tipi belirlenemeyen bir ifade `tip_hata` alıyor, ve bu tipi gören her kural sessizce geçiyor:

```c
/* ---- atama donusumleri ---- */
/* Atama, arguman ve donus degerlerindeki donusum kurallari. */
static Dugum *atama_donusumu(Dugum *e, Tip *hedef, const char *baglam) {
    Tip *k = e->tip;
    if (k == tip_hata || hedef == tip_hata) return e;     /* hata zaten raporlandi */
    if (tamsayi_mi(hedef) && tamsayi_mi(k)) return donusum(e, hedef);
    if (hedef->tur == TP_ISARETCI && k->tur == TP_ISARETCI) {
        if (!ayni_tip(hedef, k) && hedef->taban->tur != TP_VOID && k->taban->tur != TP_VOID)
            hata(e->k, "%s: '%s' tipinden '%s' tipine uyumsuz isaretci donusumu", baglam, tip_metni(k), tip_metni(hedef));
        return donusum(e, hedef);
    }
    if (hedef->tur == TP_ISARETCI && sifir_sabiti(e)) return sayi(0, hedef, e->k);   /* NULL */
    if (hedef->tur == TP_STRUCT && ayni_tip(hedef, k)) return e;
    if (hedef->tur == TP_ISARETCI && tamsayi_mi(k))
        hata(e->k, "%s: tamsayidan isaretciye ('%s' -> '%s') ortuk donusum yok; bir cast kullan", baglam, tip_metni(k), tip_metni(hedef));
    else if (tamsayi_mi(hedef) && k->tur == TP_ISARETCI)
        hata(e->k, "%s: isaretciden tamsayiya ('%s' -> '%s') ortuk donusum yok; bir cast kullan", baglam, tip_metni(k), tip_metni(hedef));
    else
        hata(e->k, "%s: '%s' tipi '%s' tipine donusturulemez", baglam, tip_metni(k), tip_metni(hedef));
    return e;
}

static int64_t sabit_deger(Dugum *e, bool *ok);
```

`atama_donusumu`'nun ilk satırı bu kuralın bir örneği. Aynı fonksiyon, Ders 15.16'nın konusu olan atama dönüşümlerini de içeriyor: atamada, argüman aktarmada, ilklendirmede ve `return`'de aynı kurallar geçerli, ve hata mesajı hangisinde olduğunu (`baglam`) söylüyor.

---

## 5. Kuralları sınamak

Bir tip denetleyicisinin dönüşüm kurallarındaki bir hata (örneğin `ortak_tip`'te `long` ile `unsigned`'ın sırasını karıştırmak) bir derleme hatası vermiyor; programlar sessizce yanlış sonuç veriyor. Ders 15.2'deki rastgele program üreteci tam bu tür hatalar için: altı rastgele tipte değişken, dört tip arasında rastgele cast'ler, ve her işleç.

```
$ python3 fuzz.py 150
150 rastgele program, 0 fark
```

Her programda on iki ifade var, her ifadede onlarca dönüşüm. Bu derste yazdığımız her kural, bu sınamanın içinden Clang'a karşı geçiyor. Bir kuralı bozup (örneğin `ortak_tip`'teki iki `if`'in sırasını değiştirip) yeniden çalıştırmak, sınamanın gücünü görmenin en iyi yolu (Alıştırma 1).

---

## Alıştırmalar

**1** – `ortak_tip`'te `long` ve `unsigned` kurallarının sırasını değiştir (önce `unsigned`'a bak). `fuzz.py 50`'yi çalıştır. Kaç programda fark çıkıyor? Bir farkı küçült: farkı üreten en kısa ifadeyi bul.

**2** – MiniC'de `sizeof`'un tipi `long`, C'de `unsigned long`. `int n = 5; printf("%d\n", sizeof(int) - n < 0);` iki derleyicide ne yazdırıyor? Neden? Clang neden bir uyarı vermiyor? (İpucu: `-Wtautological-unsigned-zero-compare`.)

**3** – `char c = 200; printf("%d", c == 200);` MiniC'de ve Clang'da ne yazdırır? Hangi dönüşümler yapılıyor? Clang bunun için bir uyarı veriyor mu?

**4** – C'nin olağan aritmetik dönüşümleri `int`'ten küçük tipleri neden önce `int`'e yükseltiyor? `char` aritmetiğini doğrudan 8 bitte yapmak daha hızlı olmaz mıydı? (İpucu: Ders 7'deki işlemcilerin yazmaçlarını ve PDP-11'i düşün.)

<details>
<summary>Cevaplar</summary>

**1** – Sıra değişince `long` ile `unsigned` karıştığında ortak tip `unsigned` oluyor: `l * u` gibi bir ifadede `l`'nin yüksek 32 biti atılıyor ve negatif değerler dev pozitif sayılara dönüşüyor. Denediğimizde 50 rastgele programın 12'sinde Clang'la fark çıktı: bir `long` ile bir `unsigned`'ın aynı işlemde buluştuğu ve `long` tarafın 32 bite sığmadığı ya da negatif olduğu programlar. Küçültmek için: farkı veren programın satırlarını birer birer silip fark sürdükçe silmeye devam et, sonra kalan ifadenin alt ifadelerini sabitlerle değiştir. Sonunda `(long)-1 < 4000000000u` gibi tek bir karşılaştırma kalıyor. Bu işlemin otomatik hali C-Reduce (Regehr ve diğerleri, 2012).

**2** – MiniC 1, Clang 0 yazdırıyor. Clang'da `sizeof(int) - n` bir `unsigned long` (4 - 5 = $2^{64} - 1$), ve bir işaretsiz sayı hiçbir zaman 0'dan küçük değil. MiniC'de `long`: 4 - 5 = -1 < 0. Clang bu karşılaştırmanın her zaman yanlış olduğunu biliyor ama uyarısı (`-Wtautological-unsigned-zero-compare`) varsayılan olarak ve `-Wall`/`-Wextra`'da kapalı. MiniC'nin bu sapması bilinçli bir sadeleştirme (`unsigned long` yok), ve Ders 15.2'deki "her MiniC programı C'de aynı şeyi yapar" ilkesinin bilinen bir istisnası.

**3** – İkisi de 0 yazdırıyor. `c = 200`: `200` `char`'a sığmıyor, `-56` oluyor. `c == 200`: `c` `int`'e yükseltiliyor (`-56`), `200` zaten `int`, `-56 == 200` yanlış. Clang bir uyarı veriyor: `c = 200` için `-Wconstant-conversion` ("implicit conversion from 'int' to 'char' changes value from 200 to -56"), ve karşılaştırma için `-Wtautological-constant-out-of-range-compare` ("result of comparison of constant 200 with expression of type 'char' is always false").

**4** – Çoğu işlemcinin aritmetik komutları yazmacın tam genişliğinde (32 ya da 64 bit) çalışıyor; 8 bitlik bir toplama ayrı komutlar ya da sonradan maskeleme gerektiriyor, yani daha hızlı değil. C'nin tasarlandığı PDP-11'in yazmaçları 16 bitti ve `char` yazmaca yüklenirken zaten işaret genişletiliyordu. `int` "makinenin doğal genişliği" olarak tanımlandı, ve küçük tipleri ona yükseltmek, aritmetiğin her zaman makinenin doğal komutlarıyla yapılmasını sağladı. Ara sonuçların taşmaması da bir yan kazanç: `char a = 100, b = 100; int c = a + b;` 200 veriyor, -56 değil.

</details>

---

## Kaynaklar

- ISO/IEC 9899:2024, 6.3.1.1 ("Boolean, characters, and integers": yükseltme), 6.3.1.8 ("Usual arithmetic conversions"), 6.5 ("Expressions").
- Pierce, *Types and Programming Languages*, Bölüm 9 ("Simply Typed Lambda-Calculus").
- Robert C. Seacord, *Secure Coding in C and C++* (2. baskı), Bölüm 5 ("Integer Security").
- John Regehr ve diğerleri, "Test-Case Reduction for C Compiler Bugs", PLDI 2012 (C-Reduce).

**Sıradaki ders:** Örtük dönüşümleri AST'ye işlemek. Cast düğümleri, lvalue ve rvalue ayrımı, adres alma kuralları ve dizilerin işaretçiye çürümesi.
