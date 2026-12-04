---
title: "15.20 Bytecode tasarımı"
description: "Ağacı düz bir komut dizisine çevirmek: yığın makinesi ve yazmaç makinesi, komutların ve işlenenlerinin kodlanması; MiniC'nin 45 komutluk bir X-makrosuyla tanımlanan komut kümesi; tipli AST'den bytecode üreten derleyici: adres ve değer için iki fonksiyon, ileriye atlamalar için yama listeleri, kısa devre && ve ||, break ve continue, switch için bir atlama tablosu; fib'in 38 kelimelik bytecode'u ve CPython'un aynı fonksiyon için ürettiği bytecode'la karşılaştırılması; ve döngü, switch, continue ve kısa devre içeren bir fonksiyonun bytecode'unun satır satır okunması."
---

Ders 15.19'daki yorumlayıcı, programı her çalıştırdığında ağacı **yeniden** dolaşıyor: her düğümde bir `switch`, her alt düğüm için bir fonksiyon çağrısı, her `AD` düğümünde sembolün yerel mi global mi olduğuna bir bakış. Bu kararların hepsi aslında programın **yapısına** bağlı, verisine değil, ve bir kez verilip saklanabilir. Bytecode tam olarak bu: ağacın bir kez dolaşılıp, çalıştırılması kolay, **düz bir komut dizisine** çevrilmesi. CPython, Lua, Ruby (YARV), JVM, .NET ve WebAssembly bu yaklaşımı kullanıyor.

Bu derste MiniC için bir komut kümesi tasarlayıp, tipli ağacı ona çeviren derleyiciyi yazıyoruz. Bir sonraki derste bu komutları çalıştıran sanal makineyi yazacağız.

---

## 1. Yığın makinesi mi, yazmaç makinesi mi?

`a = b + c * d`'yi çalıştırmanın iki yolu var.

**Yığın makinesi**: komutlar işlenenlerini örtük bir yığından alıyor ve sonucu yığına koyuyor.

```
YUKLE b; YUKLE c; YUKLE d; CARP; TOPLA; YAZ a
```

**Yazmaç makinesi**: komutlar işlenenlerini ve hedeflerini açıkça adlandırıyor (sanal "yazmaçlar", genellikle yerel değişken yuvaları).

```
CARP t, c, d; TOPLA a, b, t
```

Yazmaç makinesi **daha az** komut çalıştırıyor (burada 6 yerine 2), ama her komut **daha büyük** (üç işlenen). Lua 5.0, yığın makinesinden yazmaç makinesine geçince komut sayısının yaklaşık yarıya indiğini ve yorumlayıcının belirgin biçimde hızlandığını raporladı (Ierusalimschy ve diğerleri, 2005). Yığın makinesinin avantajı **derleyicinin** basitliği: ağaç, sonek sırayla (önce çocuklar, sonra düğüm) dolaşılıp her düğüm için bir komut yazılıyor, ve hiçbir yazmaç ayırma kararı gerekmiyor. JVM, CPython, .NET ve WebAssembly yığın makinesi; Lua, Dalvik (Android) ve LuaJIT yazmaç makinesi.

MiniC bir yığın makinesi kullanıyor: derleyicisi en kısa olanı, ve Faz 16'da yazmaçlara zaten döneceğiz (IR'ın sanal yazmaçları).

---

## 2. Komut kümesi

```c
/* bytecode.h: MiniC sanal makinesinin komut kumesi. Kod, int64_t'lerden olusan bir dizi:
   her komut bir islem kodu ve (varsa) islenenleri. */
#ifndef BYTECODE_H
#define BYTECODE_H
#include "minic.h"

#define KOMUTLAR(X) \
    X(SABIT, 1)       /* v: v'yi yigina it */ \
    X(YEREL_ADR, 1)   /* o: fp + o */ \
    X(OKU1, 0) X(OKU4, 0) X(OKU4U, 0) X(OKU8, 0)      /* adres -> deger (char, int, unsigned, 8 bayt) */ \
    X(YAZ1, 0) X(YAZ4, 0) X(YAZ8, 0)                   /* adres deger -> deger */ \
    X(KOPYALA, 1)     /* n: hedef kaynak -> hedef (struct atamasi) */ \
    X(SIFIRLA, 2)     /* o n: cercevede [fp+o, fp+o+n) sifirla */ \
    X(TOPLA, 0) X(CIKAR, 0) X(CARP, 0) X(BOL, 0) X(MOD, 0) \
    X(VE, 0) X(VEYA, 0) X(XOR, 0) X(SOLKAY, 0) X(SAGKAY, 0) \
    X(ESIT, 0) X(ESITDEGIL, 0) X(KUCUK, 0) X(KE, 0) X(BUYUK, 0) X(BE, 0) \
    X(NEG, 0) X(TERS, 0) X(DEGIL, 0) \
    X(KES1, 0) X(KES4, 0) X(KES4U, 0)                 /* char, int, unsigned genisligine indir */ \
    X(ONEK, 2) X(SONEK, 2)                             /* t adim: adres -> yeni / eski deger */ \
    X(ATLA, 1) X(ATLA_SIFIRSA, 1) X(ATLA_DEGILSE, 1)   /* h: hedef komut indisi */ \
    X(SECIM, -1)      /* n varsayilan (deger hedef)*n */ \
    X(DUP, 0) X(POP, 0) \
    X(CAGIR, 2)       /* f n: n argumanla f fonksiyonunu cagir */ \
    X(YERLESIK, 2)    /* y n: yerlesik fonksiyon */ \
    X(DON, 0)         /* deger -> cagirana don */ \
    X(DON_STRUCT, 1)  /* n: kaynak -> gizli parametredeki adrese n bayt kopyala, adresi dondur */

#define ENUM(ad, n) OP_##ad,
typedef enum { KOMUTLAR(ENUM) OP_SAYISI } Islem;
#undef ENUM

struct Kod {
    int64_t *k; int n, kap;
    int fonk_bas[1024];                        /* her fonksiyonun ilk komutu */
};

extern const char *KOMUT_ADLARI[OP_SAYISI];
extern const int KOMUT_ISLENEN[OP_SAYISI];
#endif
```

Komutlar bir **X-makrosu** ile tanımlanıyor: `KOMUTLAR(X)` makrosu, her komut için `X(ad, islenen_sayisi)` yazıyor. Aynı liste, farklı `X` tanımlarıyla üç kez açılıyor: bir kez `enum` için (`OP_SABIT, OP_YEREL_ADR, ...`), bir kez komut adları dizisi için (döküm), bir kez işlenen sayıları dizisi için. Bir komut eklemek için tek bir satır, ve üç liste hiçbir zaman birbirinden kopmuyor. Ders 15.21'de bu makro dördüncü bir kez açılacak: sanal makinenin atlama tablosu için.

Kod bir `int64_t` dizisi: her komut bir kelime, işlenenleri ardından gelen kelimeler. Bu çok savurgan: CPython'un komutları 2 bayt, JVM'inkiler çoğunlukla 1–3 bayt. Ama sanal makinenin işlenenleri okuması bir dizi indisi kadar basit, ve sabitler, adresler ve atlama hedefleri ayrı bir tabloya gerek kalmadan doğrudan kodun içinde.

Komutlar dört grupta:

- **Adres ve bellek**: `YEREL_ADR` (çerçeve başı + ofset), `OKU1/4/4U/8` (adresteki değeri oku, tipin genişliğine göre işaret ya da sıfır genişleterek), `YAZ1/4/8`, struct'lar için `KOPYALA`.
- **Aritmetik ve karşılaştırma**: `TOPLA`, `CARP`, `KUCUK`... İşlenenleri ve sonuçları 64 bit. Ardından gerekiyorsa bir **indirme** komutu: `KES4` (sonucu `int`'e sar), `KES4U`, `KES1`. Ders 15.19'daki kanonik değer sözleşmesinin bytecode'daki hali.
- **Denetim**: `ATLA`, `ATLA_SIFIRSA`, `ATLA_DEGILSE`, `SECIM` (bir atlama tablosu), `CAGIR`, `YERLESIK`, `DON`.
- **Yığın**: `DUP`, `POP`.

---

## 3. Ağaçtan komutlara

```c
/* ---- komut yazma ---- */
static int yaz(int64_t w) {
    if (kod->n == kod->kap) { kod->kap = kod->kap ? kod->kap * 2 : 4096; kod->k = realloc(kod->k, kod->kap * sizeof *kod->k); }
    kod->k[kod->n] = w;
    return kod->n++;
}
static void op0(Islem o) { yaz(o); }
static void op1(Islem o, int64_t a) { yaz(o); yaz(a); }
static void op2(Islem o, int64_t a, int64_t b) { yaz(o); yaz(a); yaz(b); }
static int atla(Islem o) { yaz(o); return yaz(-1); }   /* hedefi sonra yamanacak yerin indisi */
static void yama(int yer) { kod->k[yer] = kod->n; }     /* "simdiki yer"e atla */
```

```c
/* ---- ifadeler ---- */
static void adres(Dugum *d) {
    switch (d->tur) {
    case D_AD:
        if (d->sembol->yerel) op1(OP_YEREL_ADR, d->sembol->ofset + d->deger);
        else op1(OP_SABIT, d->sembol->ofset + d->deger);
        break;
    case D_ICERIK: deger(d->a); break;
    case D_UYE:
        deger(d->a);
        if (d->uye->ofset) { op1(OP_SABIT, d->uye->ofset); op0(OP_TOPLA); }
        break;
    case D_DIZGI: op1(OP_SABIT, d->deger); break;
    default: deger(d);
    }
}

static bool zaten_kanonik(Tip *kaynak, Tip *hedef) {   /* bu donusum hicbir sey yapmiyor mu? */
    if (hedef->tur == TP_LONG || hedef->tur == TP_ISARETCI) return true;   /* isaret/sifir genisletme zaten yapilmis */
    if (hedef->tur == TP_INT) return kaynak->tur == TP_CHAR || kaynak->tur == TP_INT;
    if (hedef->tur == TP_UNSIGNED) return kaynak->tur == TP_UNSIGNED;
    return kaynak->tur == TP_CHAR;
}

static void deger(Dugum *d) {
    switch (d->tur) {
    case D_SAYI: op1(OP_SABIT, d->deger); break;
    case D_AD: case D_ICERIK: case D_UYE: case D_DIZGI: adres(d); break;
    case D_YUKLE: adres(d->a); oku(d->tip); break;
    case D_CURUME: case D_ADRES: adres(d->a); break;
    case D_DONUSUM:
        deger(d->a);
        if (d->tip->tur == TP_VOID) { op0(OP_POP); op1(OP_SABIT, 0); }
        else if (!zaten_kanonik(d->a->tip, d->tip)) kes(d->tip);
        break;
    case D_IKILI:
        deger(d->a); deger(d->b);
        op0(islem(d->islec));
        if (islem(d->islec) < OP_ESIT) kes(d->tip);
        break;
    case D_TEKLI:
        deger(d->a);
        if (d->islec == P_UNLEM) op0(OP_DEGIL);
        else { op0(d->islec == P_EKSI ? OP_NEG : OP_TERS); kes(d->tip); }
        break;
    case D_ATAMA:
        adres(d->a); deger(d->b);
        if (d->tip->tur == TP_STRUCT) op1(OP_KOPYALA, d->tip->boyut); else yaz_(d->tip);
        break;
    case D_BILESIK:
        adres(d->a); op0(OP_DUP); oku(d->tip);
        if (d->islem_tipi->tur == TP_ISARETCI) { deger(d->b); op0(d->islec == P_ARTI ? OP_TOPLA : OP_CIKAR); }
        else {
            if (!zaten_kanonik(d->tip, d->islem_tipi)) kes(d->islem_tipi);
            deger(d->b);
            op0(islem(d->islec));
            kes(d->islem_tipi);
            if (!zaten_kanonik(d->islem_tipi, d->tip)) kes(d->tip);
        }
        yaz_(d->tip);
        break;
    case D_ONEK: case D_SONEK: {
        int64_t adim = d->tip->tur == TP_ISARETCI ? d->tip->taban->boyut : 1;
        adres(d->a);
        op2(d->tur == D_ONEK ? OP_ONEK : OP_SONEK, tip_kodu(d->tip), d->islec == P_ARTIARTI ? adim : -adim);
        break;
    }
    case D_MANTIK_VE: case D_MANTIK_VEYA: {     /* kisa devre */
        Islem kisa = d->tur == D_MANTIK_VE ? OP_ATLA_SIFIRSA : OP_ATLA_DEGILSE;
        deger(d->a); int j1 = atla(kisa);
        deger(d->b); int j2 = atla(kisa);
        op1(OP_SABIT, d->tur == D_MANTIK_VE); int j3 = atla(OP_ATLA);
        yama(j1); yama(j2);
        op1(OP_SABIT, d->tur != D_MANTIK_VE);
        yama(j3);
        break;
    }
    case D_KOSUL: {
        deger(d->a); int j1 = atla(OP_ATLA_SIFIRSA);
        deger(d->b); int j2 = atla(OP_ATLA);
        yama(j1); deger(d->c); yama(j2);
        break;
    }
    case D_VIRGUL: deger(d->a); op0(OP_POP); deger(d->b); break;
    case D_CAGRI: {
        int n = 0;
        if (d->tip->tur == TP_STRUCT) { op1(OP_YEREL_ADR, d->gecici); n++; }   /* gizli ilk arguman */
        for (Dugum *a = d->b; a; a = a->sonraki) { deger(a); n++; }
        if (d->sembol->tur == SM_YERLESIK) op2(OP_YERLESIK, d->sembol->no, n);
        else op2(OP_CAGIR, d->sembol->no, n);
        break;
    }
    default:
        fprintf(stderr, "bytecode: beklenmeyen dugum %s\n", DUGUM_ADLARI[d->tur]);
        exit(1);
    }
}
```

Kod üretici, yorumlayıcının **yapısını** koruyor: aynı `adres`/`deger` ikiliği, aynı `case`'ler. Fark, her `case`'in bir değer **hesaplamak** yerine o değeri hesaplayacak komutları **yazması**. `IKILI` düğümü için yorumlayıcı "iki değeri hesapla, topla" diyordu; kod üretici "iki değeri hesaplayan komutları yaz, sonra `TOPLA` yaz" diyor. Bu, derleyicinin bir yorumlayıcının **kısmi değerlendirilmesi** (partial evaluation) olduğu fikrinin somut bir örneği: Faz 20'de Futamura izdüşümleriyle bu fikri sonuna kadar götüreceğiz.

`zaten_kanonik`, gereksiz indirmeleri atlıyor: `char`'dan `int`'e bir dönüşüm, kanonik değer zaten işaret genişletilmiş olduğu için hiçbir şey yapmıyor.

### İleriye atlamalar ve yama listeleri

`if (k) A else B` derlenirken, `k`'yi hesaplayan komutlardan sonra "sıfırsa `B`'nin başına atla" komutu yazılmalı, ama `B`'nin nerede başlayacağı henüz bilinmiyor (`A` derlenmedi). Çözüm **geri yama** (backpatching): atlama komutu hedef yerine `-1` ile yazılıyor, işlenenin konumu saklanıyor (`atla` fonksiyonu bunu döndürüyor), ve hedef belli olunca `yama` o konuma doğru değeri yazıyor. Ders 7.17'deki bağlayıcının (linker) adres düzeltmeleri, aynı fikrin bir dosyalar arası hali.

`break` ve `continue` aynı fikrin listeli hali: bir döngünün içinde kaç `break` olacağı bilinmiyor, bu yüzden her döngü, kendi `break` atlamalarının konumlarını bir listede topluyor ve döngü bitince hepsini yamıyor:

```c
/* ---- break/continue hedefleri: yama listeleri ---- */
typedef struct Dongu { int kir[256], kn, devam[256], dn; struct Dongu *dis; bool secim; } Dongu;
static Dongu *dongu;
```

```c
/* ---- deyimler ---- */
static void deyim(Dugum *d);

static void dongu_ac(Dongu *g, bool secim_mi) { memset(g, 0, sizeof *g); g->dis = dongu; g->secim = secim_mi; dongu = g; }
static void dongu_kapat(int devam_hedefi) {
    for (int j = 0; j < dongu->kn; j++) yama(dongu->kir[j]);
    for (int j = 0; j < dongu->dn; j++) kod->k[dongu->devam[j]] = devam_hedefi;
    dongu = dongu->dis;
}

static void deyim(Dugum *d) {
    switch (d->tur) {
    case D_BLOK: for (Dugum *x = d->a; x; x = x->sonraki) deyim(x); break;
    case D_YEREL:
        if (!d->ilk_deger) break;
        if (d->ilk_deger->tur == D_BLOK) {
            op2(OP_SIFIRLA, d->sembol->ofset, d->tip->boyut);
            for (Dugum *x = d->ilk_deger->a; x; x = x->sonraki) { deger(x); op0(OP_POP); }
        } else { deger(d->ilk_deger); op0(OP_POP); }
        break;
    case D_IFADE_DEYIMI: deger(d->a); op0(OP_POP); break;
    case D_BOS: case D_VARSAYILAN: break;
    case D_EGER: {
        deger(d->a); int j1 = atla(OP_ATLA_SIFIRSA);
        deyim(d->b);
        if (d->c) { int j2 = atla(OP_ATLA); yama(j1); deyim(d->c); yama(j2); }
        else yama(j1);
        break;
    }
    case D_IKEN: {
        Dongu g; dongu_ac(&g, false);
        int bas = kod->n;
        deger(d->a); int cik = atla(OP_ATLA_SIFIRSA);
        deyim(d->b);
        op1(OP_ATLA, bas);
        yama(cik);
        dongu_kapat(bas);
        break;
    }
    case D_YAP: {
        Dongu g; dongu_ac(&g, false);
        int bas = kod->n;
        deyim(d->b);
        int kosul = kod->n;
        deger(d->a); op1(OP_ATLA_DEGILSE, bas);
        dongu_kapat(kosul);
        break;
    }
    case D_ICIN: {
        if (d->a) deyim(d->a);
        Dongu g; dongu_ac(&g, false);
        int bas = kod->n, cik = -1;
        if (d->b) { deger(d->b); cik = atla(OP_ATLA_SIFIRSA); }
        deyim(d->d);
        int adim = kod->n;
        if (d->c) { deger(d->c); op0(OP_POP); }
        op1(OP_ATLA, bas);
        if (cik >= 0) yama(cik);
        dongu_kapat(adim);
        break;
    }
    case D_DON:
        if (!d->a) op1(OP_SABIT, 0);
        else deger(d->a);
        if (d->a && d->a->tip->tur == TP_STRUCT) op1(OP_DON_STRUCT, d->a->tip->boyut);
        else op0(OP_DON);
        break;
    case D_KIR: dongu->kir[dongu->kn++] = atla(OP_ATLA); break;
    case D_DEVAM: {
        Dongu *g = dongu;
        while (g->secim) g = g->dis;            /* switch icindeki continue, dongunun */
        g->devam[g->dn++] = atla(OP_ATLA);
        break;
    }
    case D_SECIM: {
        int n = 0;
        for (Dugum *x = d->b->a; x; x = x->sonraki) n += x->tur == D_DURUM;
        deger(d->a);
        op0(OP_SECIM); yaz(n);
        SecimTablo t = { kod->n, 0 }, *onceki = secim;
        yaz(-1);                                 /* varsayilan hedef */
        for (int j = 0; j < n; j++) { yaz(0); yaz(-1); }
        secim = &t;
        Dongu g; dongu_ac(&g, true);
        for (Dugum *x = d->b->a; x; x = x->sonraki) {
            if (x->tur == D_DURUM) { kod->k[t.tablo + 1 + 2 * t.n] = x->deger; kod->k[t.tablo + 2 + 2 * t.n] = kod->n; t.n++; }
            else if (x->tur == D_VARSAYILAN) kod->k[t.tablo] = kod->n;
            deyim(x);
        }
        if (kod->k[t.tablo] < 0) kod->k[t.tablo] = kod->n;   /* default yoksa: switch'in sonu */
        dongu_kapat(-1);
        secim = onceki;
        break;
    }
    case D_DURUM: break;
    default:
        fprintf(stderr, "bytecode: beklenmeyen deyim %s\n", DUGUM_ADLARI[d->tur]);
        exit(1);
    }
}

Kod *bytecode_uret(Dugum *program) {
    kod = calloc(1, sizeof *kod);
    for (int j = 0; j < fonksiyon_sayisi; j++) {
        Sembol *f = fonksiyonlar[j];
        kod->fonk_bas[j] = kod->n;
        if (!f->govde) continue;
        deyim(f->govde->a);
        op1(OP_SABIT, 0); op0(OP_DON);          /* sondan dusen fonksiyon 0 dondurur */
    }
    (void)program;
    return kod;
}
```

`continue` bir `switch`'in içindeyse `switch`'i değil, onu saran **döngüyü** hedeflemeli: `dongu->secim` bayrağı bunun için. Bir `for` döngüsünde `continue`'nun hedefi döngünün başı değil, **adım** kısmı (`i++`); `dongu_kapat`'ın parametresi bu farkı taşıyor.

### Kısa devre

`a && b`, `b`'yi ancak `a` doğruysa hesaplamalı. Bytecode'da bu, bir atlama: `a`'yı hesapla, sıfırsa "yanlış" etiketine atla, `b`'yi hesapla, sıfırsa yine oraya atla, değilse `1`'i koy ve sona atla; "yanlış" etiketinde `0`'ı koy. `&&` ve `||` bu yüzden aritmetik işleçler değil, **denetim akışı**: Ders 7'de gördüğümüz gibi derleyiciler onları dallara çeviriyor.

### switch: bir atlama tablosu

`SECIM` komutunun işlenenleri bir tablo: durum sayısı, varsayılan hedef, ve her durum için (değer, hedef) çifti. Sanal makine değeri tabloda arıyor ve bulduğu hedefe atlıyor; bulamazsa varsayılana. Tablo, `switch`'in gövdesi derlenirken dolduruluyor: her `case` etiketine gelindiğinde o anki konum tabloya yazılıyor. `case`'ler arasında hiçbir atlama yok, bu yüzden düşme (fallthrough) kendiliğinden: bir `case`'in kodu bittiğinde bir sonrakinin kodu başlıyor. Gerçek derleyiciler `case` değerleri yoğunsa tabloyu değerle **indisleniyor** (doğrudan bir dizi, $O(1)$), seyrekse ikili aramayla ya da bir karar ağacıyla derliyor (Ders 7.9).

---

## 4. Okumak

```
$ ./minic -bc=fib ornekler/fib.c
fib:  (cerceve 16 bayt)
     0  YEREL_ADR    0
     2  OKU4
     3  SABIT        2
     5  KUCUK
     6  ATLA_SIFIRSA 12
     8  YEREL_ADR    0
    10  OKU4
    11  DON
    12  YEREL_ADR    0
    14  OKU4
    15  SABIT        1
    17  CIKAR
    18  KES4
    19  CAGIR        0 1    ; fib
    22  YEREL_ADR    0
    24  OKU4
    25  SABIT        2
    27  CIKAR
    28  KES4
    29  CAGIR        0 1    ; fib
    32  TOPLA
    33  KES4
    34  DON
    35  SABIT        0
    37  DON
```

`fib`, 38 kelimelik bir kod. `n < 2` dört komut (`n`'nin adresi, oku, 2, karşılaştır), ardından bir dal. `fib(n - 1)`: argümanı hesapla (`KES4` ile `int`'e sar), `CAGIR 0 1` (0 numaralı fonksiyon, 1 argüman). İki çağrının sonuçları yığında, `TOPLA` onları birleştiriyor. Sondaki `SABIT 0; DON`, fonksiyonun sonundan düşülürse diye; burada ulaşılamaz.

Aynı fonksiyonun Python'daki hali ve CPython 3.14'ün ürettiği bytecode:

```
$ python3 -c "import dis; dis.dis(fib)"
  1           RESUME                   0

  2           LOAD_FAST_BORROW         0 (n)
              LOAD_SMALL_INT           2
              COMPARE_OP              18 (bool(<))
              POP_JUMP_IF_FALSE        3 (to L1)
              NOT_TAKEN

  3           LOAD_FAST_BORROW         0 (n)
              RETURN_VALUE

  4   L1:     LOAD_GLOBAL              1 (fib + NULL)
              LOAD_FAST_BORROW         0 (n)
              LOAD_SMALL_INT           1
              BINARY_OP               10 (-)
              CALL                     1
              LOAD_GLOBAL              1 (fib + NULL)
              LOAD_FAST_BORROW         0 (n)
              LOAD_SMALL_INT           2
              BINARY_OP               10 (-)
              CALL                     1
              BINARY_OP                0 (+)
              RETURN_VALUE
```

Yapı neredeyse aynı: yükle, karşılaştır, koşullu atla, döndür; iki çağrı ve bir toplama. Farklar Python'un doğasından geliyor: `fib` bir global (her çağrıda bir sözlükte aranıyor, `LOAD_GLOBAL`), `COMPARE_OP` ve `BINARY_OP` tipleri **çalışırken** inceliyor (MiniC'nin `KUCUK`'u iki tamsayı olduğunu biliyor), ve tamsayılar sınırsız olduğu için `KES4` gibi bir sarma yok.

Daha karmaşık bir fonksiyon:

```c
int sinif(int n) {
    int t = 0;
    while (n > 0 && t < 100) {
        switch (n % 3) {
        case 0: t += n; break;
        case 1: t -= 1; continue;
        default: t++;
        }
        n--;
    }
    return t;
}
int main(void) { return sinif(10); }
```

```
$ ./minic -bc=sinif ornekler/bc_ornek.c
sinif:  (cerceve 16 bayt)
     0  YEREL_ADR    8
     2  SABIT        0
     4  YAZ4
     5  POP
     6  YEREL_ADR    0
     8  OKU4
     9  SABIT        0
    11  BUYUK
    12  ATLA_SIFIRSA 26
    14  YEREL_ADR    8
    16  OKU4
    17  SABIT        100
    19  KUCUK
    20  ATLA_SIFIRSA 26
    22  SABIT        1
    24  ATLA         28
    26  SABIT        0
    28  ATLA_SIFIRSA 83
    30  YEREL_ADR    0
    32  OKU4
    33  SABIT        3
    35  MOD
    36  KES4
    37  SECIM         2 durum, varsayilan -> 69, 0 -> 44, 1 -> 57
    44  YEREL_ADR    8
    46  DUP
    47  OKU4
    48  YEREL_ADR    0
    50  OKU4
    51  TOPLA
    52  KES4
    53  YAZ4
    54  POP
    55  ATLA         75
    57  YEREL_ADR    8
    59  DUP
    60  OKU4
    61  SABIT        1
    63  CIKAR
    64  KES4
    65  YAZ4
    66  POP
    67  ATLA         6
    69  YEREL_ADR    8
    71  SONEK        4 1
    74  POP
    75  YEREL_ADR    0
    77  SONEK        4 -1
    80  POP
    81  ATLA         6
    83  YEREL_ADR    8
    85  OKU4
    86  DON
    87  SABIT        0
    89  DON
```

- 6–28: döngü koşulu, kısa devreli `&&`. İki `ATLA_SIFIRSA` aynı "yanlış" etiketine (26) gidiyor; 22–24 "doğru" (1), 26 "yanlış" (0). 28'deki `ATLA_SIFIRSA 83`, döngüden çıkış.
- 37: `SECIM` tablosu: `0 -> 44`, `1 -> 57`, varsayılan `-> 69`.
- 44–55: `case 0`: `t += n` (`DUP` ile `t`'nin adresi iki kez kullanılıyor), sonra `break`: `switch`'in sonuna (75) atlama.
- 57–67: `case 1`: `t -= 1`, sonra `continue`: döngünün başına (6) atlama, `n--`'yi atlayarak.
- 69–74: `default`: `t++` (`SONEK 4 1`: 4 baytlık `int`, adım 1).
- 75–81: `n--` ve döngünün başına dönüş.

```
$ ./minic ornekler/bc_ornek.c; echo $?
255
$ clang -o bc_ornek ornekler/bc_ornek.c && ./bc_ornek; echo $?
255
```

---

## Alıştırmalar

**1** – `ATLA_SIFIRSA X` ile biten ve hemen ardından `X`'te bir `ATLA Y` bulunan zincirler (atlamaya atlama) bytecode'da var mı? `bc_ornek.c`'deki `&&` dizisinde, 28'deki `ATLA_SIFIRSA`'nın aslında 12 ve 20'deki atlamaların doğrudan 83'e gitmesiyle gereksiz kılınabileceğini göster. Bu optimizasyonu (bir "gözetleme deliği" optimizasyonu, Ders 16.11) kod üreticiye nasıl eklersin?

**2** – Komutları `int64_t` yerine 1 baytlık işlem kodları ve değişken uzunluklu işlenenlerle kodla (küçük sabitler için 1 bayt, büyükler için 8). `fib`'in kodu kaç bayt olur? Sanal makinenin işlenen okuması nasıl değişir?

**3** – `a = b + c * d` için MiniC'nin bytecode'unu `-bc` ile al ve komutları say. Aynı ifade için üç adresli bir yazmaç makinesi kodu yaz. Hangi durumlarda yazmaç makinesi daha **fazla** bayt kullanır?

**4** – `-bc` çıktısındaki `SABIT 0; DON` çifti, `return` ile biten her fonksiyonda ölü kod. Bunu kaldırmak için kod üreticinin neyi bilmesi gerekir? Ders 15.13'teki `hep_doner` fonksiyonu burada kullanılabilir mi?

<details>
<summary>Cevaplar</summary>

**1** – 12 ve 20'deki `ATLA_SIFIRSA 26`, 26'da `SABIT 0` buluyor, ardından 28'de `ATLA_SIFIRSA 83`: sıfırı yığına koyup hemen sıfır olduğu için atlamak. Bir `&&`'nin **değeri** değil yalnızca **dalı** gerekiyorsa (bir `if`'in ya da `while`'ın koşulunda) doğrudan dallanan kod üretmek daha iyi: `kosul_dal(d, yanlis_hedef)` gibi bir fonksiyon, `&&` için iki işlenenini de aynı yanlış hedefe dallandırır, 0/1 değeri hiç üretilmez. Dragon Book buna "short-circuit code for boolean expressions" diyor. Gözetleme deliği yaklaşımı ise üretilmiş kod üzerinde "`SABIT 0` + `ATLA_SIFIRSA X`" desenini "`ATLA X`" ile değiştirmek.

**2** – `fib`'in 38 kelimesinde 25 komut ve 13 işlenen var (çoğu küçük: 0, 1, 2, 12). 1 baytlık işlem kodları ve 1 baytlık küçük işlenenlerle yaklaşık 38 bayt, `int64_t` kelimelerle 304 bayt. Sanal makine işlenenleri `pc[1]` yerine `pc` üzerinden bayt bayt okur ve `pc`'yi komutun gerçek uzunluğu kadar ilerletir; hizalanmamış okumalar ve uzunluk çözümü dağıtımı biraz yavaşlatır, ama kod önbelleğe daha iyi sığar.

**3** – MiniC (yerel değişkenlerle): `YEREL_ADR a`, `YEREL_ADR b`, `OKU4`, `YEREL_ADR c`, `OKU4`, `YEREL_ADR d`, `OKU4`, `CARP`, `KES4`, `TOPLA`, `KES4`, `YAZ4`, `POP`: 13 komut. Yazmaç makinesi: `CARP t, c, d; TOPLA a, b, t`: 2 komut. Her yazmaç komutu üç işlenen taşıdığı için, bir yığın komutunun yalnızca bir işlem kodu olduğu durumlarda (sık `DUP`, `POP`, `TOPLA`) yazmaç kodu bayt olarak daha uzun olabiliyor. Lua'nın raporuna göre yazmaç kodu toplamda daha az **komut** çalıştırıyor ama tipik olarak daha fazla bayt.

**4** – Fonksiyonun gövdesinin her yolunun bir `return` ile bittiğini bilmesi gerekiyor: `hep_doner` tam olarak bunu (sağduyulu olarak) söylüyor. `hep_doner` doğru dönerse son `SABIT 0; DON` atlanabilir. Sağduyulu olduğu için (emin olmadığında "hayır" dediği için) bazı ölü `DON`'ları bırakır ama hiçbir zaman gerekli birini silmez: Ders 14.11'deki doğru yönde yanılma.

</details>

---

## Kaynaklar

- Roberto Ierusalimschy, Luiz Henrique de Figueiredo ve Waldemar Celes, "The Implementation of Lua 5.0", *Journal of Universal Computer Science*, 11(7), 2005.
- Robert Nystrom, *Crafting Interpreters*, Bölüm 14 ("Chunks of Bytecode") ve 23 ("Jumping Back and Forth").
- Tim Lindholm ve diğerleri, *The Java Virtual Machine Specification*, Bölüm 3 ("Compiling for the Java Virtual Machine").
- Yunhe Shi, David Gregg, Andrew Beatty ve M. Anton Ertl, "Virtual Machine Showdown: Stack Versus Registers", VEE 2005.
- Python belgeleri, `dis` modülü.

**Sıradaki ders:** Sanal makine. Bytecode'u çalıştıran döngü, `switch` ile ve hesaplanmış `goto` ile dağıtım, ve yorumlayıcı, sanal makine ve Clang'ın derlediği kodun hız karşılaştırması.
