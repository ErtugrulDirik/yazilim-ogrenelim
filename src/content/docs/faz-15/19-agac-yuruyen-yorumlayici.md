---
title: "15.19 Ağaç yürüyen yorumlayıcı"
description: "Tipli AST'yi doğrudan çalıştırmak: adres ve değer hesaplayan iki karşılıklı özyinelemeli fonksiyon ve deyimleri çalıştıran üçüncüsü; return, break ve continue'nun bir akış değeri olarak yukarı taşınması; 64 MB'lık düz bir bayt dizisinde global veri, çağrı yığını ve malloc alanı; her tamsayı tipinin int64_t içinde kanonik biçimde tutulması ve aritmetiğin tek tanımı; çağrı çerçevelerinin kurulması, struct'ın değerle geçirilmesi ve gizli dönüş parametresi; switch'in düşerek çalışması; sıfıra bölme, NULL ve yığın taşması için çalışma hataları ve Clang'ın aynı programlardaki davranışı; ve yorumlayıcının kendi C yığınının 1 GB'lık bir iş parçacığına taşınması."
---

Ders 15.13–15.18'de programın anlamını **denetledik**. Şimdi onu **çalıştırıyoruz**. Bir programı çalıştırmanın en doğrudan yolu, semantik analizin ürettiği tipli ağacı dolaşıp her düğümün anlamını o anda hesaplamak: bir **ağaç yürüyen yorumlayıcı** (tree-walking interpreter). Ders 14.10'daki Turing makinesi simülatörü ve Ders 15.14'teki küçük değerlendirici bu türdendi. Ruby'nin 1.9'a kadarki sürümleri, ilk JavaScript motorları, ve bugün de birçok yapılandırma dili ve kabuk böyle çalışıyor.

Bu yorumlayıcının MiniC derleyicisindeki iki rolü var. Birincisi bir **referans**: sanal makinenin (Ders 15.21) her zaman onunla aynı sonucu vermesi gerekiyor, ve test düzeni (Ders 15.2) bunu her testte denetliyor. İkincisi **anlamın tanımı**: bir MiniC ifadesinin ne yaptığını en kısa ve en açık söyleyen kod burası. Faz 17'de buna "tanımlayıcı yorumlayıcı" (definitional interpreter) diyeceğiz.

---

## 1. Bellek modeli

Yorumlayıcı, MiniC programının belleğini tek bir bayt dizisi olarak tutuyor:

```c
/* ---- bellek modeli (bellek.c) ----
   Yorumlayici ve sanal makine ayni duz bayt dizisini kullanir:
   [0, 4096): bos (NULL), [4096, ...): global veri ve dizgi sabitleri, sonra yigin, en ustte yigin (heap). */
enum { BELLEK_BOYU = 64 << 20, VERI_BASI = 4096 };
extern uint8_t *bellek;
extern int veri_sonu;                          /* global veri bolgesinin sonu */
int  veri_ayir(int boyut, int hiza);           /* global veri bolgesinde yer ayirir */
int64_t bellek_oku(int64_t adres, Tip *t);
void bellek_yaz(int64_t adres, Tip *t, int64_t deger);
int64_t donustur(int64_t deger, Tip *hedef);   /* tamsayiyi hedef tipin genisligine indirger */
/* Ikili islemlerin tek tanimi: yorumlayici, sanal makine ve sabit katlama hep bunu kullaniyor.
   x ve y, t tipinde "kanonik" degerler (int: 32 bitten isaret genisletilmis, unsigned: sifir genisletilmis). */
int64_t aritmetik(TokTur islec, int64_t x, int64_t y, Tip *t, bool *sifira_bolme);
void bellek_hata(const char *bicim, ...);
void adres_denetle(int64_t adres, int boy);

/* yerlesik fonksiyonlar */
enum { Y_PRINTF, Y_SCANF, Y_PUTCHAR, Y_GETCHAR, Y_MALLOC, Y_FREE, Y_EXIT, Y_SAYISI };
int64_t yerlesik_cagir(int no, int64_t *arg, int n);
```

```
0            4096                 veri_sonu              32 MB             64 MB
| NULL bölgesi | global veri, dizgiler | çağrı yığını  ->      | malloc alanı  ->  |
```

İşaretçiler, bu dizideki **konumlar**: bir `int *`'ın değeri, gösterdiği `int`'in dizideki indisi. `&x`, `x`'in konumu; `*p`, `p` konumundaki baytlar. Ders 4'teki işaretçi aritmetiği, Ders 7'deki yığın çerçeveleri ve Ders 4.28'deki ayırıcı bu dizinin üzerinde aynen çalışıyor. İlk 4096 bayt kullanılmıyor, böylece `NULL`'u (0) ya da `NULL`'a yakın bir adresi izlemek bir **çalışma hatası** veriyor, gerçek işletim sistemlerinin sanal belleğin ilk sayfasını eşlememesi gibi (Ders 7.27).

```c
/* ---- duz bellek ---- */
int veri_ayir(int boyut, int hiza) {
    if (!bellek) bellek = calloc(BELLEK_BOYU, 1);
    veri_sonu = (veri_sonu + hiza - 1) / hiza * hiza;
    int a = veri_sonu;
    veri_sonu += boyut;
    return a;
}

void bellek_hata(const char *bicim, ...) {
    va_list ap; va_start(ap, bicim);
    fflush(stdout);
    fprintf(stderr, "calisma hatasi: ");
    vfprintf(stderr, bicim, ap);
    fprintf(stderr, "\n");
    va_end(ap);
    exit(70);
}

void adres_denetle(int64_t adres, int boy) {
    if (adres < VERI_BASI || adres + boy > BELLEK_BOYU) {
        if (adres >= 0 && adres < VERI_BASI) bellek_hata("NULL isaretci izlendi (adres %lld)", (long long)adres);
        bellek_hata("gecersiz bellek erisimi (adres %lld)", (long long)adres);
    }
}
```

Değerler, tipleri ne olursa olsun bir `int64_t`'de tutuluyor. Ama her tipin bir **kanonik** biçimi var: bir `int` değeri 32 bitten işaret genişletilmiş, bir `unsigned` sıfır genişletilmiş, bir `char` 8 bitten işaret genişletilmiş.

```c
/* ---- kanonik degerler: her tamsayi tipi int64_t icinde kendi genisligine indirgenmis tutulur ---- */
int64_t donustur(int64_t v, Tip *t) {
    switch (t->tur) {
    case TP_CHAR: return (int8_t)v;
    case TP_INT: return (int32_t)v;
    case TP_UNSIGNED: return (uint32_t)v;
    default: return v;                         /* long ve isaretciler: 64 bit */
    }
}

int64_t bellek_oku(int64_t a, Tip *t) {
    adres_denetle(a, t->boyut);
    uint8_t *p = bellek + a;
    switch (t->tur) {
    case TP_CHAR: return (int8_t)*p;
    case TP_INT: { int32_t v; memcpy(&v, p, 4); return v; }
    case TP_UNSIGNED: { uint32_t v; memcpy(&v, p, 4); return v; }
    default: { int64_t v; memcpy(&v, p, 8); return v; }
    }
}

void bellek_yaz(int64_t a, Tip *t, int64_t v) {
    adres_denetle(a, t->boyut);
    uint8_t *p = bellek + a;
    switch (t->tur) {
    case TP_CHAR: *p = (uint8_t)v; break;
    case TP_INT: case TP_UNSIGNED: { uint32_t w = (uint32_t)v; memcpy(p, &w, 4); break; }
    default: memcpy(p, &v, 8);
    }
}
```

Bu sözleşme işleri çok kolaylaştırıyor: kanonik değerler `int64_t` olarak doğrudan karşılaştırılabiliyor ve bölünebiliyor (`unsigned` değerler hep pozitif olduğu için işaretli karşılaştırma doğru sonuç veriyor), ve aritmetikten sonra sonucu tipin genişliğine **indirmek** (`donustur`) C'nin sarma davranışını veriyor:

```c
/* ---- aritmetik ---- */
int64_t aritmetik(TokTur islec, int64_t x, int64_t y, Tip *t, bool *sifira_bolme) {
    uint64_t ux = (uint64_t)x, uy = (uint64_t)y;  /* sarmali toplama/carpma: tasma C'de tanimsiz, bizde sarar */
    int64_t r;
    *sifira_bolme = false;
    switch (islec) {
    case P_ARTI: r = (int64_t)(ux + uy); break;
    case P_EKSI: r = (int64_t)(ux - uy); break;
    case P_YILDIZ: r = (int64_t)(ux * uy); break;
    case P_BOLU: case P_YUZDE:
        if (y == 0) { *sifira_bolme = true; return 0; }
        if (x == INT64_MIN && y == -1) r = islec == P_BOLU ? x : 0;
        else r = islec == P_BOLU ? x / y : x % y;  /* kanonik unsigned degerler pozitif: bolme dogru */
        break;
    case P_VE: r = x & y; break;
    case P_VEYA: r = x | y; break;
    case P_SAPKA: r = x ^ y; break;
    case P_SOLKAY: r = (int64_t)(ux << (y & 63)); break;
    case P_SAGKAY: r = x >> (y & 63); break;   /* unsigned pozitif tutuldugu icin mantiksal kaydirma */
    case P_ESITESIT: return x == y;
    case P_ESITDEGIL: return x != y;
    case P_KUCUK: return t->tur == TP_ISARETCI ? ux < uy : x < y;
    case P_BUYUK: return t->tur == TP_ISARETCI ? ux > uy : x > y;
    case P_KE: return t->tur == TP_ISARETCI ? ux <= uy : x <= y;
    case P_BE: return t->tur == TP_ISARETCI ? ux >= uy : x >= y;
    default: return 0;
    }
    return donustur(r, t);
}
```

Toplama ve çarpma `uint64_t`'de yapılıyor, çünkü C'de **işaretli** taşma tanımsız: yorumlayıcının kendisi C'de yazıldığı için, MiniC programının taşmasını yorumlayıcının **kendi** tanımsız davranışına çevirmemeliyiz. Aynı nedenle `INT64_MIN / -1` ayrıca ele alınıyor. Bu fonksiyon, yorumlayıcının, sabit katlamanın (Ders 15.15) ve sanal makinenin anlamı paylaştığı tek yer.

---

## 2. Yorumlayıcı

```c
/* yorumla.c: tipli AST'yi dogrudan calistiran agac yuruyen yorumlayici (Ders 15.19). */
#include <pthread.h>
#include <stdio.h>
#include <string.h>
#include "minic.h"

/* ---- cagri yigini ---- */
static int64_t fp;                              /* gecerli cercevenin basi */
static int64_t sp;                              /* yiginin ilk bos adresi */
static int derinlik;                            /* yorumlayicinin kendi C yigini da sinirli */
enum { YIGIN_SONU = BELLEK_BOYU / 2, AZAMI_DERINLIK = 100000 };

/* ---- denetim akisi: return, break ve continue bir deyimden yukari dogru tasinir ---- */
typedef enum { NORMAL, DONUS, KIRIS, DEVAMIS } Akis;
static int64_t donus_degeri;

static int64_t deger(Dugum *d);
static Akis calistir(Dugum *d);

/* ---- lvalue'lar adrese, digerleri degere degerlendirilir ---- */
static int64_t adres(Dugum *d) {
    switch (d->tur) {
    case D_AD: return (d->sembol->yerel ? fp : 0) + d->sembol->ofset + d->deger;
    case D_ICERIK: return deger(d->a);
    case D_UYE: return deger(d->a) + d->uye->ofset;   /* struct degerli ifade: adresi */
    case D_DIZGI: return d->deger;
    default: return deger(d);                   /* struct donduren cagri, struct atamasi */
    }
}

static int64_t cagir(Sembol *f, int64_t *arg, int n, int64_t donus_yeri) {
    Dugum *g = f->govde;
    int64_t eski_fp = fp, eski_sp = sp;
    int64_t yeni = (sp + 15) & ~(int64_t)15;
    if (yeni + g->cerceve_boyu > YIGIN_SONU || derinlik == AZAMI_DERINLIK)
        bellek_hata("yigin tasmasi ('%s' cagrilirken, derinlik %d)", f->ad, derinlik);
    if (f->tip->taban->tur == TP_STRUCT) bellek_yaz(yeni, tip_long, donus_yeri);
    int j = 0;
    for (Param *p = f->tip->paramlar; p && j < n; p = p->sonraki, j++) {
        if (p->tip->tur == TP_STRUCT) memmove(bellek + yeni + p->ofset, bellek + arg[j], p->tip->boyut);
        else bellek_yaz(yeni + p->ofset, p->tip, arg[j]);
    }
    fp = yeni; sp = yeni + g->cerceve_boyu;
    donus_degeri = 0;
    derinlik++;
    calistir(g->a);
    derinlik--;
    int64_t v = donus_degeri;
    fp = eski_fp; sp = eski_sp;
    return v;
}

static int64_t deger(Dugum *d) {
    switch (d->tur) {
    case D_SAYI: return d->deger;
    case D_AD: case D_ICERIK: case D_UYE: case D_DIZGI: return adres(d);   /* struct ve diziler */
    case D_YUKLE: return bellek_oku(adres(d->a), d->tip);
    case D_CURUME: return adres(d->a);
    case D_ADRES: return adres(d->a);
    case D_DONUSUM: {
        int64_t v = deger(d->a);
        return d->tip->tur == TP_VOID ? 0 : donustur(v, d->tip);
    }
    case D_IKILI: {
        int64_t x = deger(d->a), y = deger(d->b);
        bool sb;
        int64_t r = aritmetik(d->islec, x, y, d->a->tip, &sb);
        if (sb) bellek_hata("sifira bolme (satir %d)", d->k.satir);
        return d->tip->tur == TP_ISARETCI ? r : donustur(r, d->tip);
    }
    case D_TEKLI: {
        int64_t v = deger(d->a);
        if (d->islec == P_UNLEM) return !v;
        return donustur(d->islec == P_EKSI ? (int64_t)(0 - (uint64_t)v) : ~v, d->tip);
    }
    case D_ATAMA: {
        int64_t a = adres(d->a);
        if (d->tip->tur == TP_STRUCT) {
            int64_t k = deger(d->b);
            adres_denetle(a, d->tip->boyut); adres_denetle(k, d->tip->boyut);
            memmove(bellek + a, bellek + k, d->tip->boyut);
            return a;
        }
        int64_t v = deger(d->b);
        bellek_yaz(a, d->tip, v);
        return v;
    }
    case D_BILESIK: {
        int64_t a = adres(d->a);
        int64_t eski = bellek_oku(a, d->tip), y = deger(d->b), yeni;
        if (d->islem_tipi->tur == TP_ISARETCI) yeni = d->islec == P_ARTI ? eski + y : eski - y;
        else {
            bool sb;
            yeni = aritmetik(d->islec, donustur(eski, d->islem_tipi), y, d->islem_tipi, &sb);
            if (sb) bellek_hata("sifira bolme (satir %d)", d->k.satir);
        }
        yeni = donustur(yeni, d->tip);
        bellek_yaz(a, d->tip, yeni);
        return yeni;
    }
    case D_ONEK: case D_SONEK: {
        int64_t a = adres(d->a);
        int64_t eski = bellek_oku(a, d->tip);
        int64_t adim = d->tip->tur == TP_ISARETCI ? d->tip->taban->boyut : 1;
        int64_t yeni = donustur(d->islec == P_ARTIARTI ? eski + adim : eski - adim, d->tip);
        bellek_yaz(a, d->tip, yeni);
        return d->tur == D_ONEK ? yeni : eski;
    }
    case D_MANTIK_VE: return deger(d->a) && deger(d->b);
    case D_MANTIK_VEYA: return deger(d->a) || deger(d->b);
    case D_KOSUL: return deger(d->a) ? deger(d->b) : deger(d->c);
    case D_VIRGUL: deger(d->a); return deger(d->b);
    case D_CAGRI: {
        int64_t arg[64]; int n = 0;
        for (Dugum *a = d->b; a; a = a->sonraki) arg[n++] = deger(a);
        if (d->sembol->tur == SM_YERLESIK) return yerlesik_cagir(d->sembol->no, arg, n);
        return cagir(d->sembol, arg, n, fp + d->gecici);
    }
    default:
        bellek_hata("yorumlayici: beklenmeyen dugum %s", DUGUM_ADLARI[d->tur]);
        return 0;
    }
}

/* ---- deyimler ---- */
static Akis calistir(Dugum *d) {
    switch (d->tur) {
    case D_BLOK:
        for (Dugum *x = d->a; x; x = x->sonraki) {
            Akis a = calistir(x);
            if (a != NORMAL) return a;
        }
        return NORMAL;
    case D_YEREL:
        if (d->ilk_deger) {
            if (d->ilk_deger->tur == D_BLOK) {     /* liste: once sifirla, sonra verilen ogeleri yaz */
                memset(bellek + fp + d->sembol->ofset, 0, d->tip->boyut);
                for (Dugum *x = d->ilk_deger->a; x; x = x->sonraki) deger(x);
            } else deger(d->ilk_deger);
        }
        return NORMAL;
    case D_IFADE_DEYIMI: deger(d->a); return NORMAL;
    case D_BOS: case D_DURUM: case D_VARSAYILAN: return NORMAL;
    case D_EGER:
        if (deger(d->a)) return calistir(d->b);
        return d->c ? calistir(d->c) : NORMAL;
    case D_IKEN:
        while (deger(d->a)) {
            Akis a = calistir(d->b);
            if (a == KIRIS) break;
            if (a == DONUS) return a;
        }
        return NORMAL;
    case D_YAP:
        do {
            Akis a = calistir(d->b);
            if (a == KIRIS) break;
            if (a == DONUS) return a;
        } while (deger(d->a));
        return NORMAL;
    case D_ICIN:
        if (d->a) calistir(d->a);
        for (; !d->b || deger(d->b); d->c ? deger(d->c) : 0) {
            Akis a = calistir(d->d);
            if (a == KIRIS) break;
            if (a == DONUS) return a;
        }
        return NORMAL;
    case D_DON:
        if (d->a) {
            int64_t v = deger(d->a);
            if (d->a->tip->tur == TP_STRUCT) {     /* gizli parametredeki adrese kopyala */
                int64_t hedef = bellek_oku(fp, tip_long);
                memmove(bellek + hedef, bellek + v, d->a->tip->boyut);
                v = hedef;
            }
            donus_degeri = v;
        }
        return DONUS;
    case D_KIR: return KIRIS;
    case D_DEVAM: return DEVAMIS;
    case D_SECIM: {
        int64_t v = deger(d->a);
        Dugum *bas = NULL;
        for (Dugum *x = d->b->a; x; x = x->sonraki)
            if ((x->tur == D_DURUM && x->deger == v) || (x->tur == D_VARSAYILAN && !bas)) {
                bas = x;
                if (x->tur == D_DURUM) break;
            }
        for (Dugum *x = bas; x; x = x->sonraki) {   /* eslesen etiketten itibaren duserek (fallthrough) */
            Akis a = calistir(x);
            if (a == KIRIS) break;
            if (a != NORMAL) return a;
        }
        return NORMAL;
    }
    default:
        bellek_hata("yorumlayici: beklenmeyen deyim %s", DUGUM_ADLARI[d->tur]);
        return NORMAL;
    }
}

/* Her yorumlanan cagri, yorumlayicinin kendi C yigininda yuzlerce bayt tutuyor (cagir, calistir, deger...).
   Varsayilan 8 MB'lik yigin derin ozyinelemede MiniC'nin kendi sinirindan once tasardi; bu yuzden yorumlayici,
   1 GB yiginli ayri bir is parcaciginda calisiyor. */
static int sonuc;
static void *calistir_is(void *x) {
    (void)x;
    sp = (veri_sonu + 15) & ~(int64_t)15;
    fp = sp;
    sonuc = (int)cagir(ana_fonksiyon, NULL, 0, 0);
    return NULL;
}

int yorumla(Dugum *program) {
    (void)program;
    pthread_attr_t a;
    pthread_attr_init(&a);
    pthread_attr_setstacksize(&a, (size_t)1 << 30);
    pthread_t t;
    if (pthread_create(&t, &a, calistir_is, NULL)) calistir_is(NULL);
    else pthread_join(t, NULL);
    return sonuc;
}
```

Yapının kalbi, Ders 15.16'da kurduğumuz ikilik: her ifade düğümü ya bir **adres** ya bir **değer** hesaplıyor.

- `adres(d)`: lvalue düğümleri için. `AD` → çerçeve başı + ofset (yerel) ya da veri bölgesindeki adres (global); `ICERIK` → işaretçinin değeri; `UYE` → struct'ın adresi + üyenin ofseti.
- `deger(d)`: her şey için. `YUKLE` → adresteki değeri oku; `CURUME` → adresin kendisi (dizi ilk elemanının adresine çürüyor); `IKILI` → iki değeri `aritmetik`'e ver.

İki fonksiyon birbirini çağırıyor (`adres(ICERIK)` işaretçinin `deger`'ini, `deger(YUKLE)` işleneninin `adres`'ini istiyor), ve ağacın yapısı hangisinin çağrılacağını belirliyor. Yorumlayıcıda hiçbir tip kuralı, hiçbir "bu bir lvalue mu?" sorusu yok: hepsi semantik analizde cevaplandı.

**Deyimler** bir değer üretmiyor, ama denetim akışını değiştirebiliyor. `calistir` bir **akış** değeri döndürüyor: `NORMAL`, `DONUS`, `KIRIS` (break), `DEVAMIS` (continue). Bir `return`, bir bloğun ortasında `DONUS` döndürüyor; blok kalan deyimleri atlayıp aynı değeri döndürüyor; dıştaki döngü de aynısını yapıyor; ve fonksiyon çağrısına kadar çıkılıyor. `break` ilk döngüde ya da `switch`'te duruyor. Bu, Ders 7'deki atlama komutlarının yapısal bir karşılığı. Başka bir yol C'nin `setjmp`/`longjmp`'si ya da C++'ın istisnaları olurdu; akış değeri daha basit ve daha hızlı.

**`switch`**, eşleşen `case` etiketini bloğun deyimleri arasında bulup **oradan itibaren** bloğun sonuna kadar çalışıyor. `break` gelene kadar sonraki `case`'lerin deyimleri de çalışıyor: C'nin düşme (fallthrough) kuralı, bir `for` döngüsünün başlangıç noktası olarak.

---

## 3. Çağrılar ve çerçeveler

`cagir`, Ders 7.11'deki yığın çerçevesinin yorumlayıcıdaki hali:

1. Yeni çerçeve, yığının ilk boş yerinden (16'ya hizalanmış) başlıyor. Boyutu, semantik analizin hesapladığı `cerceve_boyu`.
2. Argümanlar, parametrelerin çerçevedeki yerlerine yazılıyor. Skaler parametreler 8 baytlık yuvalarda; struct parametreler **kopyalanıyor** (C'de struct'lar değerle geçiyor).
3. `fp` ve `sp` yeni çerçeveye taşınıyor, gövde çalıştırılıyor, eski değerler geri yükleniyor.

Struct **döndürmek** bir incelik istiyor: döndürülen struct'ın, çağıranın görebileceği bir yerde durması gerekiyor. Semantik analiz, struct döndüren her çağrı için **çağıranın** çerçevesinde geçici bir yer ayırıyor (`gecici`), ve bu yerin adresi çağrılana **gizli bir ilk parametre** olarak veriliyor. `return m;` struct'ı bu adrese kopyalıyor. Ders 7.10'daki System V ABI büyük struct'ları tam olarak böyle döndürüyor: gizli parametrenin adı orada `%rdi`.

```c
#include <stdio.h>
struct Nokta { int x, y; };
struct Nokta orta(struct Nokta a, struct Nokta b) {
    struct Nokta m;
    m.x = (a.x + b.x) / 2;
    m.y = (a.y + b.y) / 2;
    return m;
}
int main(void) {
    struct Nokta p = {0, 0}, q = {10, 4};
    struct Nokta r = orta(p, q);
    printf("%d %d\n", r.x, r.y);
    return 0;
}
```

```
$ ./minic -tipli ornekler/cerceve.c | grep -E "FONKSIYON|YEREL|CAGRI"
FONKSIYON orta 'struct Nokta (struct Nokta, struct Nokta)' [cerceve 32 bayt]
  |-YEREL m 'struct Nokta' [cerceve+24]
FONKSIYON main 'int (void)' [cerceve 32 bayt]
  |-YEREL p 'struct Nokta' [cerceve+0]
  |-YEREL q 'struct Nokta' [cerceve+8]
  |-YEREL r 'struct Nokta' [cerceve+16]
  |   `-CAGRI orta 'struct Nokta'
  | `-CAGRI printf 'int'
$ ./minic -yorumla ornekler/cerceve.c
5 2
```

`orta`'nın 32 baytlık çerçevesi: gizli dönüş adresi (0–8), `a` (8–16), `b` (16–24), `m` (24–32). `main`'inkinde `p`, `q`, `r`, ve `orta` çağrısının dönüş değeri için 24'te bir geçici yer.

---

## 4. Çalışma hataları

```c
#include <stdio.h>
int derin(int n) { return derin(n + 1) + 1; }
int main(void) {
    int secim;
    scanf("%d", &secim);
    int *p = 0, s = secim - secim;
    if (secim == 1) printf("%d\n", 10 / s);
    if (secim == 2) printf("%d\n", *p);
    if (secim == 3) printf("%d\n", derin(0));
    return 0;
}
```

```
$ for i in 1 2 3; do echo $i | ./minic -yorumla ornekler/calisma_hatalari.c; done
calisma hatasi: sifira bolme (satir 7)
  (cikis kodu 70)
calisma hatasi: NULL isaretci izlendi (adres 0)
  (cikis kodu 70)
calisma hatasi: yigin tasmasi ('derin' cagrilirken, derinlik 100000)
  (cikis kodu 70)
$ for i in 1 2 3; do echo $i | ./calisma_hatalari; done      # clang ile derlenmis
0
  (cikis kodu 0)
  (cikis kodu 139)
  (cikis kodu 139)
```

Üç tanımsız davranış, iki farklı sonuç. Clang'ın derlediği program, sıfıra bölmede (bu ARM64 makinede) 0 yazıp devam ediyor; `NULL`'u izlemede ve sonsuz özyinelemede işletim sisteminin sinyaliyle ölüyor (çıkış kodu 139 = 128 + SIGSEGV). Yorumlayıcı her birini, satırıyla ya da fonksiyonun adıyla birlikte bir **çalışma hatası** olarak raporluyor. Bir yorumlayıcının en büyük avantajlarından biri bu: her bellek erişimini, her bölmeyi, her çağrıyı gözetleyebiliyor, ve bunun bedeli hız (Ders 15.21).

Yığın taşması iki ayrı sınırla korunuyor: MiniC'nin yığın bölgesi (32 MB) ve çağrı derinliği (100 000). İkincisi gerekli, çünkü yorumlayıcının **kendisi** de bir C programı ve kendi çağrı yığınını kullanıyor: her yorumlanan MiniC çağrısı, yorumlayıcıda `cagir`, `calistir` ve birkaç `deger` çağrısı demek, birlikte yüzlerce bayt. İlk sürümde bu yüzden 10 000 derinlikteki bir özyineleme, MiniC'nin hatayı raporlamasından önce yorumlayıcıyı çökertiyordu (macOS'ta ana iş parçacığının yığını 8 MB). Çözüm, yorumlayıcıyı 1 GB'lık yığını olan ayrı bir iş parçacığında çalıştırmak: rustc ve birçok derleyici, derin özyinelemeli ağaç gezintileri için aynısını yapıyor.

---

## Alıştırmalar

**1** – Yorumlayıcıya bir **adım sayacı** ekle: `deger` ve `calistir`'in her çağrısını say. `ornekler/fib.c` (`fib(35)`) için kaç düğüm değerlendiriliyor? Ders 15.21'deki bytecode komut sayısıyla (418 milyon) karşılaştır.

**2** – Başlatılmamış yerel değişkenleri okumayı yakalayan bir denetim ekle: her çerçeveyi "başlatılmadı" diye işaretlenmiş bir gölge bellekle izle (yazılan baytları işaretle, işaretsiz bir baytı okuyan `YUKLE`'de hata ver). Valgrind'in Memcheck aracı ve Clang'ın MemorySanitizer'ı bunu nasıl yapıyor?

**3** – `break` ve `continue`'yu akış değerleri yerine `setjmp`/`longjmp` ile uygula. Hangisi daha hızlı, hangisi daha okunaklı? `return` için de aynısını yapmak neden daha zor?

**4** – MiniC'nin belleğini 64 MB'lık tek bir dizi yerine, her nesne (yerel değişken, global, `malloc` bloğu) için ayrı bir dizi olarak tasarlasaydık (işaretçi = nesne kimliği + ofset), hangi hataları yakalayabilirdik? Hangi C programları çalışmaz hale gelirdi? (İpucu: Ders 15.17'deki işaretçi farkı ile struct ofseti ölçme hilesi.)

<details>
<summary>Cevaplar</summary>

**1** – `deger` ve `calistir`'in başına bir `adim_sayisi++` ekleyince `fib(35)` için 328 milyon düğüm değerlendirmesi çıkıyor; sanal makine aynı program için 418 milyon komut çalıştırıyor. İkisi aynı mertebede, çünkü bytecode komutlarının çoğu bir ağaç düğümüne karşılık geliyor (bytecode'da `POP` ve atlama gibi ağaçta karşılığı olmayan komutlar da var). Fark, birim başına maliyette: ağaç yorumlayıcısında her düğüm bir C fonksiyon çağrısı ve bir `switch` (1,3 s / 328 milyon ≈ 4 ns), sanal makinede bir dizi okuması ve bir dolaylı atlama (0,4 s / 418 milyon ≈ 1 ns).

**2** – `bellek` kadar büyük bir `baslatildi` bit dizisi; `bellek_yaz` yazdığı baytları işaretliyor, `memset` ve `memmove` da işaretleri kopyalıyor; yeni çerçeve kurulurken çerçevenin işaretleri temizleniyor; `bellek_oku` işaretsiz bir bayt görürse hata veriyor. Memcheck tam olarak böyle bir "gölge bellek" (shadow memory) tutuyor, her bayt için bir bit, ve programı bir sanal makinede çalıştırıp her erişimi izliyor (10–50 kat yavaşlama). MemorySanitizer ise aynı denetimi derleme sırasında programın içine ekliyor (yaklaşık 3 kat yavaşlama). Bir incelik: bir değeri okumak hata değil, okunan başlatılmamış değeri bir **karara** (dal, adres) kullanmak hata. İki araç da hatayı o ana kadar erteliyor.

**3** – `longjmp`, döngünün `setjmp` noktasına doğrudan atlıyor ve aradaki `calistir` çağrılarının akış değerlerini denetlemesi gerekmiyor; ama her döngü girişinde bir `setjmp` (yazmaçların kaydedilmesi) maliyetli, ve döngüler `break`'ten çok daha sık giriliyor. Akış değerleri çoğu durumda daha hızlı ve daha okunaklı. `return` için `longjmp`, fonksiyon çağrısının yaptığı temizliği (`fp`, `sp` ve `derinlik`'in geri yüklenmesi) atlamamak için `cagir`'deki `setjmp` noktasında yapılmalı; ve ara düzeylerde ayrılmış kaynaklar varsa (bir yorumlayıcının kendi yığınında ayırdığı tamponlar) bunlar sızıyor.

**4** – Dizi sınırlarının aşılması (bir nesnenin ofseti boyutunu aşınca), serbest bırakılmış belleğin kullanılması (nesne kimliği geçersizse) ve farklı nesnelere işaret eden işaretçilerin karşılaştırılması yakalanabilirdi. Ama C'nin "bir nesnenin baytları" görüşüne dayanan programlar çalışmaz: `(char *)&k.b - (char *)&k` aynı nesne içinde kaldığı için çalışır, ama iki ayrı yerel değişkenin adresleri arasındaki fark, `memcpy` ile bir struct'ı bir `char` dizisine kopyalayıp geri okumak gibi hileler ya da işaretçiyi bir tamsayıya çevirip geri almak anlamsızlaşır. CHERI mimarisi ve bazı güvenli C yorumlayıcıları (örneğin Cerberus'un yürütülebilir anlambilimi) bu "nesne + ofset" modelini kullanıyor.

</details>

---

## Kaynaklar

- Robert Nystrom, *Crafting Interpreters*, Bölüm 7–10 ("Evaluating Expressions", "Statements and State", "Control Flow", "Functions").
- John C. Reynolds, "Definitional Interpreters for Higher-Order Programming Languages", *Proceedings of the ACM Annual Conference*, 1972.
- Harold Abelson ve Gerald Jay Sussman, *Structure and Interpretation of Computer Programs* (2. baskı), Bölüm 4 ("Metalinguistic Abstraction").
- Nicholas Nethercote ve Julian Seward, "Valgrind: A Framework for Heavyweight Dynamic Binary Instrumentation", PLDI 2007.
- Kayvan Memarian ve diğerleri, "Exploring C Semantics and Pointer Provenance", POPL 2019 (Cerberus).

**Sıradaki ders:** Bytecode tasarımı. Yığın makinesi ve yazmaç makinesi, bir komut kümesi tasarlamak, ve tipli AST'den bytecode üretmek.
