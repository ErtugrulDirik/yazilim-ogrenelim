---
title: "15.16 Örtük dönüşümleri AST'ye işleme"
description: "C'nin görünmeyen işlemlerini ağaçta görünür kılmak: bir değişkenin değerini okumak (YUKLE), dizinin ilk elemanının adresine çürümesi (CURUME) ve tamsayı dönüşümleri (DONUSUM); lvalue ve rvalue ayrımı, ve semantik analizden sonra her düğümün ya bir adres ya bir değer hesapladığı bir ağaç; a[i]'nin *(a + i)'ye, p->x'in (*p).x'e indirgenmesi; adres alma ve atama kuralları; yedi satırlık bir programda MiniC'nin 6 YUKLE, 2 CURUME ve 4 dönüşümü ile Clang'ın 6 LValueToRValue, 2 ArrayToPointerDecay ve 4 IntegralCast'i; ve dört lvalue hatası, Clang'la aynı satır ve sütunlarda."
---

`x = y;` satırında `x` ve `y` aynı türden şeyler gibi görünüyor: ikisi de bir değişken adı. Ama yaptıkları iş farklı. `y`'nin **değeri** okunuyor; `x`'in ise **yeri** (adresi) gerekiyor, ki oraya yazılabilsin. C'de bir ifadenin bu iki rolüne **rvalue** ve **lvalue** deniyor: atamanın sağında (right) ve solunda (left) durabilenler. Programcı bu ayrımı hiç yazmıyor; derleyici ise her ad kullanımında hangisinin kastedildiğini bilmek zorunda.

Bu derste semantik analizin ikinci büyük işini yapıyoruz: C'nin **örtük** işlemlerini (değer okuma, dizi çürümesi, tip dönüşümleri) ağaca **açık düğümler** olarak eklemek. Sonuç, yorumlayıcının ve kod üreticinin hiçbir C kuralını bilmeden, yalnızca düğüm türlerine bakarak çalışabileceği bir ağaç.

---

## 1. Lvalue ve rvalue

Bir **lvalue**, bellekte bir yeri gösteren ifade. MiniC'de dört tane var:

| lvalue | gösterdiği yer |
|---|---|
| `x` (bir değişken) | `x`'in adresi |
| `*p` | `p`'nin değeri |
| `s.x` | `s`'nin adresi + `x`'in ofseti |
| `"abc"` (bir dizgi sabiti) | dizginin veri bölgesindeki adresi |

`a[i]` ve `p->x` bu listede yok, çünkü onlar başka biçimlerin kısaltması (bölüm 3). Geri kalan her şey (`x + 1`, `f()`, `3`, `&x`) bir **rvalue**: bir değer, ama bir yer değil.

Bir lvalue, bir değerin beklendiği yerde kullanıldığında **lvalue'dan rvalue'ya dönüşüm** uygulanıyor: o yerdeki değer okunuyor. MiniC'nin ağacında bu bir `YUKLE` düğümü. Ama her lvalue okunmuyor:

```c
/* ---- lvalue'dan degere ---- */
/* lvalue -> deger: skalerler yuklenir, diziler ilk elemanin adresine "curur", struct'lar adres olarak kalir */
static Dugum *degere(Dugum *e) {
    if (!lvalue_mi(e)) return e;
    if (e->tip->tur == TP_DIZI) return yeni(D_CURUME, e->k, isaretci(e->tip->taban), e);
    if (e->tip->tur == TP_STRUCT) return e;
    return yeni(D_YUKLE, e->k, e->tip, e);
}

static Dugum *deger(Dugum *d) { return degere(ifade(d)); }

static Dugum *skaler_deger(Dugum *d, const char *baglam) {
    Dugum *e = deger(d);
    if (!skaler_mi(e->tip)) { hata(e->k, "%s skaler bir tip olmali, '%s' degil", baglam, tip_metni(e->tip)); e->tip = tip_hata; }
    return e;
}
```

- **Skaler** bir lvalue (tamsayı ya da işaretçi) `YUKLE` ile okunuyor.
- Bir **dizi** okunmuyor, **çürüyor** (decay): ilk elemanının adresine dönüşüyor (`CURUME`). C'de bir dizinin değeri yok; dizinin adı, bir değerin beklendiği her yerde ilk elemanı gösteren bir işaretçi. Ders 4'ün en kafa karıştırıcı kuralı, derleyicide tek bir `if`.
- Bir **struct** olduğu gibi kalıyor. MiniC'de bir struct'ın "değeri", onun adresi. Struct atama ve struct'ı değerle geçirme, bu adresten bir kopyalama (Ders 15.19).

Bu dönüşümlerin **uygulanmadığı** yerler de önemli: atamanın sol tarafı, `&`'nin işleneni, `++`'nın işleneni ve `sizeof`'un işleneni. `ifade()` bir ifadeyi lvalue olarak bırakıyor, `deger()` onu dönüştürüyor. Her kural hangisini çağıracağını seçerek, işleneninin hangi rolde olduğunu söylüyor.

---

## 2. Dönüşümlerin kuralları

```c
/* ---- ifade analizi ---- */
static Dugum *ifade(Dugum *d) {
    switch (d->tur) {
    case D_SAYI: return d;
    case D_DIZGI: {
        d->tip = dizi(tip_char, d->uzunluk + 1);
        d->deger = veri_ayir(d->uzunluk + 1, 1);
        memcpy(bellek + d->deger, d->metin, d->uzunluk);
        return d;
    }
    case D_AD: {
        Sembol *s = ara(d->ad);
        if (!s) {
            hata(d->k, "'%s' bildirilmeden kullanildi", d->ad);
            /* ayni ad icin yeni hata uretmemek icin onu int olarak bildir (clang da benzerini yapar) */
            s = bildir(d->ad, SM_DEGISKEN, tip_int, d->k);
        }
        ad_izi(d, s);
        if (s->tur != SM_DEGISKEN) { hata(d->k, "'%s' bir fonksiyon; MiniC'de fonksiyonlar yalnizca cagrilabilir", d->ad); return sayi(0, tip_int, d->k); }
        d->sembol = s; d->tip = s->tip;
        return d;
    }
    case D_IKILI: return ikili(d);
    case D_TEKLI: {
        Dugum *a = deger(d->a);
        if (d->islec == P_UNLEM) {
            if (!skaler_mi(a->tip) && a->tip != tip_hata) hata(d->k, "'!' skaler bir islenen ister, '%s' verildi", tip_metni(a->tip));
            d->a = a; d->tip = tip_int;
            if (a->tur == D_SAYI) return sayi(!a->deger, tip_int, d->k);
            return d;
        }
        if (a->tip == tip_hata) { d->tip = tip_hata; return d; }
        if (!tamsayi_mi(a->tip)) { hata(d->k, "'%s' tamsayi bir islenen ister, '%s' verildi", TOKEN_ADLARI[d->islec], tip_metni(a->tip)); d->tip = tip_hata; return d; }
        a = yukselt(a);
        if (d->islec == P_ARTI) return a;
        d->a = a; d->tip = a->tip;
        if (a->tur == D_SAYI) {
            int64_t v = d->islec == P_EKSI ? -(uint64_t)a->deger : ~a->deger;
            return sayi(donustur(v, a->tip), a->tip, d->k);
        }
        return d;
    }
    case D_ADRES: {
        Dugum *a = ifade(d->a);
        if (!lvalue_mi(a)) { hata(d->k, "'&' yalnizca bir lvalue'ya uygulanabilir"); d->tip = isaretci(a->tip); d->a = a; return d; }
        d->a = a; d->tip = isaretci(a->tip);
        return d;
    }
    case D_ICERIK: {
        Dugum *a = deger(d->a);
        d->a = a;
        if (a->tip->tur != TP_ISARETCI) { hata(d->k, "'*' bir isaretci ister, '%s' verildi", tip_metni(a->tip)); d->tip = tip_int; return d; }
        if (a->tip->taban->tur == TP_VOID) { hata(d->k, "'void *' izlenemez"); d->tip = tip_int; return d; }
        d->tip = a->tip->taban;
        return d;
    }
    case D_INDIS: {                               /* a[i] == *(a + i) */
        Dugum *top = dugum(D_IKILI, d->k);
        top->islec = P_ARTI; top->a = d->a; top->b = d->b;
        Dugum *ic = dugum(D_ICERIK, d->k);
        ic->a = top;
        return ifade(ic);
    }
    case D_OK: {                                  /* p->x == (*p).x */
        Dugum *ic = dugum(D_ICERIK, d->a->k);
        ic->a = d->a;
        d->tur = D_UYE; d->a = ic;
        return ifade(d);
    }
    case D_UYE: {
        Dugum *a = ifade(d->a);
        d->a = a;
        if (a->tip->tur != TP_STRUCT) { hata(d->k, "'.%s' bir struct ister, '%s' verildi", d->ad, tip_metni(a->tip)); d->tip = tip_int; return d; }
        if (!a->tip->tam) { hata(d->k, "'%s' tamamlanmamis bir tip", tip_metni(a->tip)); d->tip = tip_int; return d; }
        for (Uye *u = a->tip->uyeler; u; u = u->sonraki)
            if (!strcmp(u->ad, d->ad)) { d->uye = u; d->tip = u->tip; return d; }
        hata(d->k, "'%s' icinde '%s' adli uye yok", tip_metni(a->tip), d->ad);
        d->tip = tip_int;
        return d;
    }
    case D_ATAMA: {
        Dugum *a = ifade(d->a);
        Dugum *b = deger(d->b);
        d->a = a; d->b = b; d->tip = a->tip;
        Konum bos = { 0 };
        if (!lvalue_mi(a) || a->tur == D_DIZGI) { hata_aralikli(d->ik, a->k, bos, "atamanin sol tarafi degistirilebilir bir lvalue degil"); return d; }
        if (a->tip->tur == TP_DIZI) { hata_aralikli(d->ik, a->k, bos, "bir diziye ('%s') atama yapilamaz", tip_metni(a->tip)); return d; }
        d->b = atama_donusumu(b, a->tip, "atama");
        return d;
    }
    case D_BILESIK: {                             /* a op= b */
        Dugum *a = ifade(d->a);
        Dugum *b = deger(d->b);
        d->a = a; d->tip = a->tip;
        if (!lvalue_mi(a) || a->tip->tur == TP_DIZI) { hata(a->k, "bilesik atamanin sol tarafi degistirilebilir bir lvalue degil"); return d; }
        if (a->tip->tur == TP_ISARETCI && (d->islec == P_ARTI || d->islec == P_EKSI) && tamsayi_mi(b->tip)) {
            d->b = olcekle(b, a->tip, d->k);
            d->islem_tipi = a->tip;
            return d;
        }
        if (!tamsayi_mi(a->tip) || !tamsayi_mi(b->tip)) {
            hata_aralikli(d->ik, a->k, b->k, "'%s=' islecinin islenenleri gecersiz ('%s' ve '%s')", TOKEN_ADLARI[d->islec], tip_metni(a->tip), tip_metni(b->tip));
            return d;
        }
        Tip *t = (d->islec == P_SOLKAY || d->islec == P_SAGKAY) ? (a->tip->tur == TP_CHAR ? tip_int : a->tip) : ortak_tip(a->tip, b->tip);
        d->islem_tipi = t;
        d->b = (d->islec == P_SOLKAY || d->islec == P_SAGKAY) ? yukselt(b) : donusum(b, t);
        return d;
    }
    case D_ONEK: case D_SONEK: {
        Dugum *a = ifade(d->a);
        d->a = a; d->tip = a->tip;
        if (!lvalue_mi(a) || !skaler_mi(a->tip)) { hata(d->k, "'%s' degistirilebilir skaler bir lvalue ister", TOKEN_ADLARI[d->islec]); return d; }
        d->islem_tipi = a->tip;
        if (a->tip->tur == TP_ISARETCI) olcekle(sayi(1, tip_int, d->k), a->tip, d->k);   /* void * denetimi */
        return d;
    }
    case D_MANTIK_VE: case D_MANTIK_VEYA:
        d->a = skaler_deger(d->a, d->tur == D_MANTIK_VE ? "'&&' islenenleri" : "'||' islenenleri");
        d->b = skaler_deger(d->b, d->tur == D_MANTIK_VE ? "'&&' islenenleri" : "'||' islenenleri");
        d->tip = tip_int;
        return d;
    case D_KOSUL: {
        d->a = skaler_deger(d->a, "'?:' kosulu");
        Dugum *b = deger(d->b), *c = deger(d->c);
        if (tamsayi_mi(b->tip) && tamsayi_mi(c->tip)) {
            Tip *t = ortak_tip(b->tip, c->tip);
            d->b = donusum(b, t); d->c = donusum(c, t); d->tip = t;
        } else if (b->tip->tur == TP_ISARETCI && sifir_sabiti(c)) { d->b = b; d->c = sayi(0, b->tip, c->k); d->tip = b->tip; }
        else if (c->tip->tur == TP_ISARETCI && sifir_sabiti(b)) { d->c = c; d->b = sayi(0, c->tip, b->k); d->tip = c->tip; }
        else if (ayni_tip(b->tip, c->tip)) { d->b = b; d->c = c; d->tip = b->tip; }
        else { hata(d->k, "'?:' dallarinin tipleri uyusmuyor ('%s' ve '%s')", tip_metni(b->tip), tip_metni(c->tip)); d->b = b; d->c = c; d->tip = b->tip; }
        return d;
    }
    case D_CAGRI: return cagri(d);
    case D_SIZEOF_TIP: case D_SIZEOF_IFADE: {
        Tip *t;
        if (d->tur == D_SIZEOF_TIP) t = d->tip;
        else { Dugum *a = ifade(d->a); t = a->tip; }  /* sizeof'un islenenine curume uygulanmaz */
        if (t->tur == TP_VOID || t->tur == TP_FONK || (t->tur == TP_STRUCT && !t->tam) || (t->tur == TP_DIZI && t->uzunluk < 0))
            hata(d->k, "tamamlanmamis '%s' tipine sizeof uygulanamaz", tip_metni(t));
        return sayi(t->boyut, tip_long, d->k);
    }
    case D_CAST: {
        Dugum *a = deger(d->a);
        Tip *h = d->tip;
        if (h->tur == TP_VOID) return yeni(D_DONUSUM, d->k, tip_void, a);   /* (void)x; */
        if (!skaler_mi(h) || !skaler_mi(a->tip)) {
            hata(d->k, "'%s' tipinden '%s' tipine cast yapilamaz", tip_metni(a->tip), tip_metni(h));
            return a;
        }
        Dugum *r = donusum(a, h);
        if (r->tur == D_SAYI) r->k = d->k;
        return r;
    }
    case D_VIRGUL:
        d->a = deger(d->a); d->b = deger(d->b); d->tip = d->b->tip;
        return d;
    default:
        hata(d->k, "beklenmeyen ifade dugumu %s", DUGUM_ADLARI[d->tur]);
        d->tip = tip_int;
        return d;
    }
}
```

Birkaç önemli `case`:

- **`D_AD`**: adı sembol tablosunda bulup (Ders 15.13) düğümün tipini sembolün tipi yapıyor. Düğüm bir lvalue olarak kalıyor; onu okuyup okumamak, onu kullanan kuralın kararı.
- **`D_ADRES`** (`&e`): `e`'yi `ifade()` ile (dönüştürmeden) analiz ediyor ve bir lvalue olmasını şart koşuyor. `&(x + 1)` bu yüzden bir hata: `x + 1`'in bir yeri yok.
- **`D_ICERIK`** (`*e`): `e`'yi `deger()` ile analiz ediyor (bir işaretçi **değeri** gerekiyor) ve sonuç bir lvalue: `*p = 5` geçerli.
- **`D_ATAMA`**: sol taraf `ifade()`, sağ taraf `deger()`, ve sağ taraf sol tarafın tipine `atama_donusumu` ile çevriliyor (Ders 15.15).
- **`D_CAST`**: kendine ait bir düğüm türü olarak kalmıyor, bir `DONUSUM`'a dönüşüyor. Açık cast ile örtük dönüşüm, analizden sonra aynı şey.

---

## 3. Kısaltmaları açmak

İki işleç, semantik analizde başka işleçlere indirgeniyor:

- `a[i]` → `*(a + i)`. C standardı `[]`'yi tam olarak böyle **tanımlıyor**. `a` bir diziyse `CURUME` ile işaretçiye dönüşüyor, `+` Ders 15.17'deki işaretçi aritmetiği, `*` bir lvalue. Toplama değişmeli olduğu için `4[a]`, `a[4]` ile aynı şey (Ders 15.2'deki `isaretci.c` testi bunu sınıyor).
- `p->x` → `(*p).x`.

Bu indirgemeler ağacı küçültmüyor ama **düğüm türü sayısını** azaltıyor: yorumlayıcı ve kod üretici `INDIS` ve `OK` düğümlerini hiç görmüyor. Faz 16'da IR'a inerken bu tür indirgemelerin ("lowering") onlarcasını yapacağız.

---

## 4. Bir örnek, iki derleyici

```c
int main(void) {
    int a[4] = {1, 2, 3, 4};
    int *p = a;
    char c = 'x';
    long t = a[1] + *p;
    p[2] = c;
    return t;
}
```

```
$ ./minic -tipli ornekler/ortuk.c
  |-YEREL p 'int *' [cerceve+16]
  | `-ATAMA 'int *'
  |   |-AD p 'int *' -> 3:10 [cerceve+16]
  |   `-CURUME 'int *'
  |     `-AD a 'int[4]' -> 2:9 [cerceve+0]
  |-YEREL c 'char' [cerceve+24]
  | `-ATAMA 'char'
  |   |-AD c 'char' -> 4:10 [cerceve+24]
  |   `-SAYI 120 'char'
  |-YEREL t 'long' [cerceve+32]
  | `-ATAMA 'long'
  |   |-AD t 'long' -> 5:10 [cerceve+32]
  |   `-DONUSUM 'long'
  |     `-IKILI + 'int'
  |       |-YUKLE 'int'
  |       | `-ICERIK 'int'
  |       |   `-IKILI + 'int *'
  |       |     |-CURUME 'int *'
  |       |     | `-AD a 'int[4]' -> 2:9 [cerceve+0]
  |       |     `-SAYI 4 'long'
  |       `-YUKLE 'int'
  |         `-ICERIK 'int'
  |           `-YUKLE 'int *'
  |             `-AD p 'int *' -> 3:10 [cerceve+16]
  |-IFADE
  | `-ATAMA 'int'
  |   |-ICERIK 'int'
  |   | `-IKILI + 'int *'
  |   |   |-YUKLE 'int *'
  |   |   | `-AD p 'int *' -> 3:10 [cerceve+16]
  |   |   `-SAYI 8 'long'
  |   `-DONUSUM 'int'
  |     `-YUKLE 'char'
  |       `-AD c 'char' -> 4:10 [cerceve+24]
  `-DON
    `-DONUSUM 'int'
      `-YUKLE 'long'
        `-AD t 'long' -> 5:10 [cerceve+32]
```

Ağaçta artık her düğümün rolü açık. Bir düğüm ya bir **adres** hesaplıyor (`AD`, `ICERIK`), ya bir **değer** (`YUKLE`, `IKILI`, `SAYI`, `CURUME`, `DONUSUM`). Ders 15.19'da yorumlayıcının iki fonksiyonu tam olarak bu ikiliğe karşılık gelecek: `adres()` ve `deger()`.

- `int *p = a`: `a` dizisi `CURUME` ile `int *` oldu. İlklendirme bir `ATAMA`'ya açıldı (Ders 15.2'de bahsedilen ilklendirici açılımı).
- `char c = 'x'`: `'x'`'in tipi `int`, ama sabit olduğu için dönüşüm derleme sırasında yapıldı: `SAYI 120 'char'`.
- `a[1] + *p`: `a[1]`, `*(a + 1)` oldu, ve indis 4 bayta ölçeklendi (`SAYI 4 'long'`, Ders 15.17). İki `YUKLE` iki değeri okuyor. `*p`'de iki `YUKLE` var: biri `p`'nin değerini (bir adres), diğeri o adresteki `int`'i okuyor.
- `p[2] = c`: sol taraf `*(p + 2)`, bir lvalue, ve `YUKLE` **yok**: oraya yazılacak. Sağ taraf `char`'dan `int`'e çevriliyor.
- `return t`: `long`'dan fonksiyonun dönüş tipi `int`'e.

Clang'ın ağacında aynı işlemler `ImplicitCastExpr` düğümleri olarak duruyor, her birinin türü köşeli parantez içinde:

```
$ clang -fsyntax-only -Xclang -ast-dump ornekler/ortuk.c | grep ImplicitCastExpr | grep -o "<[A-Za-z]*>" | sort | uniq -c
   2 <ArrayToPointerDecay>
   4 <IntegralCast>
   6 <LValueToRValue>
```

MiniC'nin ağacındaki 6 `YUKLE`, 2 `CURUME` ve 3 `DONUSUM`'u say. Clang'ın 6 `LValueToRValue`'su, 2 `ArrayToPointerDecay`'i ve 4 `IntegralCast`'i. Tek fark, `'x'`'in `char`'a dönüşümü: Clang onu bir düğüm olarak tutuyor, MiniC katlayıp `SAYI 120 'char'` yapıyor. İki derleyici, C standardının "burada örtük bir dönüşüm var" dediği her yerde aynı kararı vermiş.

---

## 5. Lvalue hataları

```c
int main(void) {
    int a[3], b[3], x = 1;
    int *p = &(x + 1);
    a = b;
    x + 1 = 2;
    &x = p;
    return 0;
}
```

```
$ ./minic ornekler/lvalue_hata.c
ornekler/lvalue_hata.c:3:14: hata: '&' yalnizca bir lvalue'ya uygulanabilir
    3 |     int *p = &(x + 1);
      |              ^~~~~~~
ornekler/lvalue_hata.c:4:7: hata: bir diziye ('int[3]') atama yapilamaz
    4 |     a = b;
      |     ~ ^
ornekler/lvalue_hata.c:5:11: hata: atamanin sol tarafi degistirilebilir bir lvalue degil
    5 |     x + 1 = 2;
      |     ~~~~~ ^
ornekler/lvalue_hata.c:6:8: hata: atamanin sol tarafi degistirilebilir bir lvalue degil
    6 |     &x = p;
      |     ~~ ^
4 hata uretildi.
$ clang -fsyntax-only ornekler/lvalue_hata.c
ornekler/lvalue_hata.c:3:14: error: cannot take the address of an rvalue of type 'int'
ornekler/lvalue_hata.c:4:7: error: array type 'int[3]' is not assignable
ornekler/lvalue_hata.c:5:11: error: expression is not assignable
ornekler/lvalue_hata.c:6:8: error: expression is not assignable
4 errors generated.
```

Dört hata, iki derleyicide aynı satır ve sütunlarda. `a = b` özel bir durum: `a` bir lvalue, ama dizi türünde, ve C dizilere atamayı yasaklıyor (dizi değerle kopyalanamaz; struct'lar ise kopyalanabilir, bu yüzden dizileri bir struct'ın içine koymak C'de bilinen bir hile). İlk sürümde MiniC bu satır için iki hata veriyordu: "diziye atama yapılamaz", ve ardından sağ taraftaki `b`'nin (çürüyüp `int *` olmuş) `int[3]`'e dönüştürülemeyeceği. İkincisi birincinin yan etkisi; artık atama, sol tarafı reddettiğinde sağ tarafı denetlemiyor. İmleç de Clang'daki gibi `=`'nin üzerinde, sol taraf `~` ile çizili.

---

## Alıştırmalar

**1** – `int x; int *p = &x; *&x = 5; &*p;` ifadelerinin her birinin lvalue mu rvalue mu olduğunu söyle, sonra `-tipli` ile kontrol et. `&*p` neden `p` ile aynı değere sahip, ama `&*p = 0` neden geçersiz?

**2** – `sizeof(a)` (a bir `int[4]`) MiniC'de 16 veriyor, ama `sizeof(a + 0)` 8 veriyor. Neden? `ifade()` ve `deger()` arasındaki seçim bunu nasıl belirliyor?

**3** – C'de bir fonksiyonun adı da çürüyor: bir değerin beklendiği yerde fonksiyona bir işaretçiye dönüşüyor (`FunctionToPointerDecay`). MiniC'ye işlev göstericileri eklesek, `degere` fonksiyonuna ne eklememiz gerekir? Yorumlayıcıda bir fonksiyon işaretçisinin değeri ne olurdu?

**4** – `char s[] = "abc"; s[0] = 'x';` geçerli, `char *t = "abc"; t[0] = 'x';` derleniyor ama tanımsız davranış. İki satırın tipli ağaçlarını karşılaştır. Fark ağaçta görünüyor mu? Clang bu satırlar için bir şey diyor mu?

<details>
<summary>Cevaplar</summary>

**1** – `x`: lvalue. `&x`: rvalue (bir adres değeri). `*&x`: lvalue (`*` her zaman bir lvalue üretiyor), bu yüzden `*&x = 5` geçerli ve `x = 5` ile aynı. `&*p`: rvalue; `*p` bir lvalue, `&` onun adresini alıyor, yani `p`'nin değeri. Ama `&`'nin sonucu her zaman bir rvalue, atanamaz. C standardı `&*p`'yi ayrıca "hiçbir şey yapmaz, `p` bir NULL olsa bile" diye tanımlıyor.

**2** – `sizeof` işlenenini `ifade()` ile analiz ediyor (dönüştürmeden): `a`'nın tipi `int[4]`, boyutu 16. `a + 0`'da `+` işlenenlerini `deger()` ile analiz ediyor, `a` `int *`'a çürüyor, toplamanın tipi `int *`, boyutu 8. C'de dizinin çürümediği üç bağlam var: `sizeof`, `&` ve bir diziyi ilklendiren dizgi sabiti.

**3** – `if (e->tip->tur == TP_FONK) return yeni(D_CURUME, e->k, isaretci(e->tip), e);`, yani fonksiyon tipinden fonksiyona işaretçi tipine. Yorumlayıcıda işaretçinin değeri fonksiyonun **numarası** olabilir (sembolün `no` alanı); dolaylı bir çağrı bu numarayla `fonksiyonlar[]` dizisinden fonksiyonu bulur. Sanal makinede de aynı: `CAGIR` komutu fonksiyon numarasını derleme anında bilmek yerine yığından alır.

**4** – İlkinde `s` bir `char[4]` **yerel dizi**: ilklendirici, dizgiyi dizinin içine kopyalayan dört atamaya açılıyor, ve `s[0] = 'x'` o yerel diziye yazıyor. İkincisinde `t` bir işaretçi ve dizgi sabitinin **kendisini** gösteriyor (`CURUME` ← `DIZGI`); `t[0] = 'x'` sabitin içine yazıyor. Ağaçta fark açıkça görülüyor: ilkinde `ATAMA`'lar, ikincisinde `CURUME DIZGI`. C dizgi sabitlerini değiştirmeyi tanımsız sayıyor (Clang onları salt okunur bir bölüme koyuyor; bu makinede yazma, programı bir bellek erişim hatasıyla, SIGBUS ile sonlandırıyor); C'de dizgi sabitinin tipi tarihsel nedenlerle `const char[]` değil `char[]`, bu yüzden Clang varsayılan olarak bir şey demiyor. MiniC'de dizgiler yazılabilir bir veri bölgesinde, ve yazma sessizce başarılı oluyor: tanımsız davranışın bir başka geçerli sonucu.

</details>

---

## Kaynaklar

- ISO/IEC 9899:2024, 6.3.2.1 ("Lvalues, arrays, and function designators") ve 6.5.2.1 ("Array subscripting").
- Clang belgeleri, "The AST", `CastKind` listesi (`clang/include/clang/AST/OperationKinds.def`).
- Christopher Strachey, "Fundamental Concepts in Programming Languages", 1967 (L-value ve R-value terimlerinin kaynağı).
- Peter van der Linden, *Expert C Programming*, Bölüm 4 ("The Shocking Truth: C Arrays and Pointers Are NOT the Same!").

**Sıradaki ders:** İşaretçi, dizi ve struct tipleri. Tip grafı, dizi-işaretçi çürümesi, işaretçi aritmetiğinin ölçeklenmesi, ve struct yerleşiminin hesaplanıp Clang'la karşılaştırılması.
