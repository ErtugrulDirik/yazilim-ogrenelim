---
title: "18.13 Vaka 3: ikili biçim DSL'i"
description: "Paket yapılarını bir DSL ile tanımlayıp ayrıştırıcı ve seri hale getirici C kodu üretmek: alan tipleri, sabit alanlar, sabit ve değişken uzunluklu diziler; tel biçimi ile bellek düzeninin farkı: bayt sırası ve hizalama boşlukları; bayt bayt okuyan yardımcıların tek bir ldr+rev'e derlenmesi; her alan öncesi uzunluk denetimi, sınır ve sabit denetimleri, hata kodları; yapıyı memcpy ile göndermenin tuzakları; 4000 rastgele gidiş-dönüş testi."
---

İki program arasında veri alışverişi (bir ağ protokolü, bir dosya biçimi, bir sensörün yolladığı paket) bir **tel biçimi** (wire format) gerektiriyor: hangi baytın neyi temsil ettiği, sayıların hangi sırayla yazıldığı, uzunlukların nerede tutulduğu. Bu biçimi elle kodlamak hataya açık ve sıkıcı: her alan için bir okuma, bir yazma, bir uzunluk denetimi, bir bayt sırası dönüşümü. Faz 3'te bayt sırasını ve Faz 4'te yapı hizalamasını tek tek gördük; bu vaka o kuralları bir üreticinin içine **bir kez** koyuyor ve her mesaj için doğru kodu ondan üretiyor. Protocol Buffers, Cap'n Proto, ASN.1 derleyicileri ve Kaitai Struct bu ailenin büyük örnekleri.

---

## 1. Mesaj tanımları

Protokol DSL'inin ikinci bildirim türü `mesaj`. Ders 18.22'deki oturum protokolünün mesajları:

```text
# oturum.prot: bir sunucunun oturum protokolu. Ayni tanimdan: mesaj kodlayici/cozucu,
# oturum durum makinesi, testler ve belge uretilir (Ders 18.22).
sira buyuk;

mesaj Merhaba = 1 {
    u32 sihir = 0x50524F54;      # "PROT"
    u8  surum;
    u16 istemci;
}
mesaj Giris = 2 {
    u16 kullanici;
    u32 parola;                  # parolanin ozeti
}
mesaj Veri = 3 {
    u16 sira_no;
    u8  uzunluk;
    u8  icerik[uzunluk <= 64];
}
mesaj Kapat = 4 {
    u8 neden;
}
```

Tel biçiminin kuralları (dilin anlamı, Ders 18.5'in mesajlar için karşılığı):

1. Her mesaj 1 baytlık bir **kodla** başlıyor; alıcı mesajın türünü buradan anlıyor.
2. Alanlar **yazıldıkları sırayla**, aralarında hiçbir boşluk olmadan art arda geliyor.
3. Çok baytlı sayılar dosyanın başındaki `sira` bildirimine göre: `buyuk` (ağ sırası, en anlamlı bayt önce; Faz 3) ya da `kucuk`.
4. `u8 ad[8]` sabit 8 eleman; `u8 icerik[uzunluk <= 64]` eleman sayısı **önceki** bir alanda (`uzunluk`), en fazla 64.
5. `= deger` yazılan alanlar her zaman o değeri taşıyor; çözücü farklı bir değerle karşılaşırsa mesajı reddediyor (sihirli sayılar, sürüm numaraları).

Denetleyici (Ders 18.4) bu kurallara uymayan tanımları reddediyor: uzunluk alanının daha önce tanımlanmış, işaretsiz ve tek bir sayı olması; üst sınırın makul olması; sabitin tipe sığması; mesaj kodlarının farklı olması.

## 2. Üretilen kod

Başlık her mesaj için bir yapı ve iki fonksiyon bildiriyor:

```c
/* ---- mesajlar (tel bicimi: 1 bayt kod, sonra alanlar, buyuk uclu (ag sirasi)) ---- */
enum { PROT_KISA = -1, PROT_SABIT = -2, PROT_UZUN = -3, PROT_KOD = -4 };   /* hata kodlari */
#define Merhaba_KOD 1
typedef struct {
    uint32_t sihir;   /* sabit */
    uint8_t surum;
    uint16_t istemci;
} Merhaba;
int Merhaba_coz(const uint8_t *b, size_t n, Merhaba *m);        /* okunan bayt ya da < 0 */
int Merhaba_yaz(const Merhaba *m, uint8_t *b, size_t n);        /* yazilan bayt ya da < 0 */
#define Giris_KOD 2
typedef struct {
    uint16_t kullanici;
    uint32_t parola;
} Giris;
int Giris_coz(const uint8_t *b, size_t n, Giris *m);        /* okunan bayt ya da < 0 */
int Giris_yaz(const Giris *m, uint8_t *b, size_t n);        /* yazilan bayt ya da < 0 */
#define Veri_KOD 3
typedef struct {
    uint16_t sira_no;
    uint8_t uzunluk;
    uint8_t icerik[64];   /* gecerli eleman sayisi: uzunluk */
} Veri;
int Veri_coz(const uint8_t *b, size_t n, Veri *m);        /* okunan bayt ya da < 0 */
int Veri_yaz(const Veri *m, uint8_t *b, size_t n);        /* yazilan bayt ya da < 0 */
#define Kapat_KOD 4
typedef struct {
    uint8_t neden;
} Kapat;
int Kapat_coz(const uint8_t *b, size_t n, Kapat *m);        /* okunan bayt ya da < 0 */
int Kapat_yaz(const Kapat *m, uint8_t *b, size_t n);        /* yazilan bayt ya da < 0 */
typedef struct {
    uint8_t kod;
    union {
        Merhaba Merhaba;
        Giris Giris;
        Veri Veri;
        Kapat Kapat;
    } u;
} Paket;
int paket_coz(const uint8_t *b, size_t n, Paket *pk);    /* ilk bayttaki koda gore */
```

Çözücü (alıcı tarafı) her alanı okumadan önce kalan bayt sayısını denetliyor:

```c
int Veri_coz(const uint8_t *b, size_t n, Veri *m) {
    size_t i = 0;
    if (n < 1) return PROT_KISA;
    if (b[i++] != Veri_KOD) return PROT_KOD;
    if (n - i < 2) return PROT_KISA;
    m->sira_no = (uint16_t)prot_oku16b(b + i); i += 2;
    if (n - i < 1) return PROT_KISA;
    m->uzunluk = (uint8_t)prot_oku8b(b + i); i += 1;
    if (m->uzunluk > 64) return PROT_UZUN;
    if ((n - i) / 1 < (size_t)m->uzunluk) return PROT_KISA;
    for (size_t k = 0; k < (size_t)m->uzunluk; k++, i += 1) m->icerik[k] = (uint8_t)prot_oku8b(b + i);
    return (int)i;
}
```

```c
int Merhaba_coz(const uint8_t *b, size_t n, Merhaba *m) {
    size_t i = 0;
    if (n < 1) return PROT_KISA;
    if (b[i++] != Merhaba_KOD) return PROT_KOD;
    if (n - i < 4) return PROT_KISA;
    m->sihir = (uint32_t)prot_oku32b(b + i); i += 4;
    if (m->sihir != (uint32_t)1347571540) return PROT_SABIT;
    if (n - i < 1) return PROT_KISA;
    m->surum = (uint8_t)prot_oku8b(b + i); i += 1;
    if (n - i < 2) return PROT_KISA;
    m->istemci = (uint16_t)prot_oku16b(b + i); i += 2;
    return (int)i;
}
```

Denetimlerin hepsi ağdan gelen veriye **güvenmemek** için. Kısa bir paket (`PROT_KISA`), sınırı aşan bir uzunluk alanı (`PROT_UZUN`: `icerik` dizisi 64 elemanlı, 200 diyen bir paket belleğin ötesine yazardı; Heartbleed açığı tam bu türden bir hataydı) ya da yanlış bir sihirli sayı (`PROT_SABIT`) bir hata koduyla reddediliyor. Uzunluk karşılaştırmaları `n - i < 4` biçiminde: `i + 4 > n` yazmak, çok büyük bir `i`'de taşabilirdi; `i ≤ n` her zaman doğru olduğu için `n - i` taşmıyor. `(n - i) / 2 < uzunluk` da, `uzunluk * 2` çarpımının taşmasını önlemek için bölmeyle yazılmış.

Bunlar elle yazılan kodda unutulması kolay ayrıntılar; üretici bunları **bir kez** doğru yazıyor ve her mesaja uyguluyor. Üreticinin ilgili kısmı:

```c
/* ---- mesajlar: yapi, kodlayici, cozucu ---- */
static void mesaj_baslik(Yazici *h) {
    if (!D->nmesaj) return;
    yaz(h, "/* ---- mesajlar (tel bicimi: 1 bayt kod, sonra alanlar, %s) ---- */", D->buyuk_uclu ? "buyuk uclu (ag sirasi)" : "kucuk uclu");
    yaz(h, "enum { PROT_KISA = -1, PROT_SABIT = -2, PROT_UZUN = -3, PROT_KOD = -4 };   /* hata kodlari */");
    for (int i = 0; i < D->nmesaj; i++) {
        const Mesaj *ms = &D->mesaj[i];
        yaz(h, "#define %s_KOD %d", ms->ad, ms->kod);
        yaz(h, "typedef struct {");
        for (int j = 0; j < ms->nalan; j++) {
            const Alan *a = &ms->alan[j];
            if (a->dizi > 0) yaz(h, "    %s %s[%d];", ctip(a->tip), a->ad, a->dizi);
            else if (a->dizi < 0) yaz(h, "    %s %s[%d];   /* gecerli eleman sayisi: %s */", ctip(a->tip), a->ad, a->en_cok, a->uzunluk_ad);
            else yaz(h, "    %s %s;%s", ctip(a->tip), a->ad, a->sabit_var ? "   /* sabit */" : "");
        }
        yaz(h, "} %s;", ms->ad);
        yaz(h, "int %s_coz(const uint8_t *b, size_t n, %s *m);        /* okunan bayt ya da < 0 */", ms->ad, ms->ad);
        yaz(h, "int %s_yaz(const %s *m, uint8_t *b, size_t n);        /* yazilan bayt ya da < 0 */", ms->ad, ms->ad);
    }
    yaz(h, "typedef struct {");
    yaz(h, "    uint8_t kod;");
    yaz(h, "    union {");
    for (int i = 0; i < D->nmesaj; i++) yaz(h, "        %s %s;", D->mesaj[i].ad, D->mesaj[i].ad);
    yaz(h, "    } u;");
    yaz(h, "} Paket;");
    yaz(h, "int paket_coz(const uint8_t *b, size_t n, Paket *pk);    /* ilk bayttaki koda gore */");
    yaz(h, "");
}

static void mesaj_c(Yazici *c) {
    const char *uc = D->buyuk_uclu ? "b" : "k";
    for (int i = 0; i < D->nmesaj; i++) {
        const Mesaj *ms = &D->mesaj[i];
        /* cozucu */
        yaz(c, "int %s_coz(const uint8_t *b, size_t n, %s *m) {", ms->ad, ms->ad);
        c->girinti++;
        yaz(c, "size_t i = 0;");
        yaz(c, "if (n < 1) return PROT_KISA;");
        yaz(c, "if (b[i++] != %s_KOD) return PROT_KOD;", ms->ad);
        for (int j = 0; j < ms->nalan; j++) {
            const Alan *a = &ms->alan[j];
            int bt = alan_boyutu(a->tip);
            if (a->dizi == 0) {
                yaz(c, "if (n - i < %d) return PROT_KISA;", bt);
                yaz(c, "m->%s = (%s)prot_oku%d%s(b + i); i += %d;", a->ad, ctip(a->tip), bt * 8, uc, bt);
                if (a->sabit_var) yaz(c, "if (m->%s != (%s)%lld) return PROT_SABIT;", a->ad, ctip(a->tip), a->sabit);
            } else {
                char *say = a->dizi > 0 ? ad("%d", a->dizi) : ad("m->%s", a->uzunluk_ad);
                if (a->dizi < 0) yaz(c, "if (%s > %d) return PROT_UZUN;", say, a->en_cok);
                yaz(c, "if ((n - i) / %d < (size_t)%s) return PROT_KISA;", bt, say);
                yaz(c, "for (size_t k = 0; k < (size_t)%s; k++, i += %d) m->%s[k] = (%s)prot_oku%d%s(b + i);", say, bt, a->ad, ctip(a->tip), bt * 8, uc);
            }
        }
        yaz(c, "return (int)i;");
        c->girinti--;
        yaz(c, "}");
        /* kodlayici */
        yaz(c, "int %s_yaz(const %s *m, uint8_t *b, size_t n) {", ms->ad, ms->ad);
        c->girinti++;
        yaz(c, "size_t i = 0;");
        yaz(c, "if (n < 1) return PROT_KISA;");
        yaz(c, "b[i++] = %s_KOD;", ms->ad);
        for (int j = 0; j < ms->nalan; j++) {
            const Alan *a = &ms->alan[j];
            int bt = alan_boyutu(a->tip);
            if (a->dizi == 0) {
                yaz(c, "if (n - i < %d) return PROT_KISA;", bt);
                if (a->sabit_var) yaz(c, "prot_yaz%d%s(b + i, (uint%d_t)%lld); i += %d;", bt * 8, uc, bt * 8, a->sabit, bt);
                else yaz(c, "prot_yaz%d%s(b + i, (uint%d_t)m->%s); i += %d;", bt * 8, uc, bt * 8, a->ad, bt);
            } else {
                char *say = a->dizi > 0 ? ad("%d", a->dizi) : ad("m->%s", a->uzunluk_ad);
                if (a->dizi < 0) yaz(c, "if (%s > %d) return PROT_UZUN;", say, a->en_cok);
                yaz(c, "if ((n - i) / %d < (size_t)%s) return PROT_KISA;", bt, say);
                yaz(c, "for (size_t k = 0; k < (size_t)%s; k++, i += %d) prot_yaz%d%s(b + i, (uint%d_t)m->%s[k]);", say, bt, bt * 8, uc, bt * 8, a->ad);
            }
        }
        yaz(c, "return (int)i;");
        c->girinti--;
        yaz(c, "}");
        yaz(c, "");
    }
    yaz(c, "int paket_coz(const uint8_t *b, size_t n, Paket *pk) {");
    yaz(c, "    if (n < 1) return PROT_KISA;");
    yaz(c, "    pk->kod = b[0];");
    yaz(c, "    switch (b[0]) {");
    for (int i = 0; i < D->nmesaj; i++)
        yaz(c, "    case %s_KOD: return %s_coz(b, n, &pk->u.%s);", D->mesaj[i].ad, D->mesaj[i].ad, D->mesaj[i].ad);
    yaz(c, "    default: return PROT_KOD;");
    yaz(c, "    }");
    yaz(c, "}");
    yaz(c, "");
}

/* bir paketi, mesaj olaylari olan makineye ver: alanlar parametre olur */
static void makine_mesaj(Yazici *c, const Makine *m) {
    int var = 0;
    for (int i = 0; i < m->nolay; i++) var |= m->olay[i].mesaj >= 0;
    if (!var) return;
    yaz(c, "int %s_mesaj(%s *m, const Paket *pk) {", m->ad, m->ad);
    c->girinti++;
    yaz(c, "int64_t p[16];");
    yaz(c, "switch (pk->kod) {");
    for (int i = 0; i < m->nolay; i++) {
        const Olay *o = &m->olay[i];
        if (o->mesaj < 0) continue;
        const Mesaj *ms = &D->mesaj[o->mesaj];
        yaz(c, "case %s_KOD:", ms->ad);
        for (int k = 0; k < o->nparam; k++) yaz(c, "    p[%d] = (int64_t)pk->u.%s.%s;", k, ms->ad, o->param[k]);
        yaz(c, "    return %s_adim(m, %s, p);", m->ad, olay_adi(m, i));
    }
    yaz(c, "default: return 0;");
    yaz(c, "}");
    c->girinti--;
    yaz(c, "}");
    yaz(c, "");
}
```

## 3. Bayt sırası

Üretilen kod bayt sırası için `htonl`/`ntohl` ya da makinenin kendi sırasını varsayan dönüşümler kullanmıyor; her sayıyı **bayt bayt** okuyup kaydırarak birleştiriyor:

```c
static inline uint32_t prot_oku32b(const uint8_t *p) { return (uint32_t)p[0] << 24 | (uint32_t)p[1] << 16 | (uint32_t)p[2] << 8 | (uint32_t)p[3] << 0; }
static inline void prot_yaz32b(uint8_t *p, uint32_t x) { p[0] = (uint8_t)(x >> 24); p[1] = (uint8_t)(x >> 16); p[2] = (uint8_t)(x >> 8); p[3] = (uint8_t)(x >> 0); }
```

Bu yazım iki şeyi garanti ediyor: kod makinenin bayt sırasından bağımsız (büyük uçlu bir makinede de aynı sonucu verir) ve **hizalanmamış** erişim yapmıyor (`b + i` her adreste olabilir; Faz 4'te gördüğümüz gibi bazı işlemciler hizalanmamış `uint32_t` okumasında hata veriyor ve C standardı onu tanımsız sayıyor). Bedeli? Derleyiciye bakalım:

```text
$ clang -O2 -S oku32.c
_oku32:                                 ; @oku32
	ldr	w8, [x0]
	rev	w0, w8
_yaz32:                                 ; @yaz32
	rev	w8, w1
	str	w8, [x0]
```

Dört bayt okuması, üç kaydırma ve üç VEYA, tek bir 32 bitlik yükleme (`ldr`) ve bir bayt ters çevirme (`rev`) komutuna dönüştü. Derleyici kalıbı tanıyor ve ARM64'ün hizalanmamış yüklemeye izin verdiğini biliyor. Taşınabilir ve doğru yazmanın çalışma zamanı maliyeti sıfır.

## 4. Tel biçimi ve bellek düzeni

Bir yapıyı `memcpy` (ya da `write(fd, &m, sizeof m)`) ile göndermek çekici bir kısayol. Neden olmaz:

```c
/* tel.c: uretilen kodlayicinin cikardigi baytlar ile yapiyi oldugu gibi kopyalamanin farki (Ders 18.13) */
#include <stddef.h>
#include <stdio.h>
#include <string.h>
#include "oturum.h"

static void dok(const char *baslik, const uint8_t *b, int n) {
    printf("%-26s %2d bayt:", baslik, n);
    for (int i = 0; i < n; i++) printf(" %02x", b[i]);
    printf("\n");
}
int main(void) {
    Merhaba m = {0x50524F54, 1, 7};
    uint8_t tel[64], bellek[sizeof m];
    int n = Merhaba_yaz(&m, tel, sizeof tel);
    dok("Merhaba_yaz (tel bicimi)", tel, n);
    memcpy(bellek, &m, sizeof m);
    dok("memcpy(yapi) (bellek)", bellek, (int)sizeof m);
    printf("sizeof(Merhaba) = %zu; offsetof: sihir %zu, surum %zu, istemci %zu\n", sizeof(Merhaba),
           offsetof(Merhaba, sihir), offsetof(Merhaba, surum), offsetof(Merhaba, istemci));
    Veri v = {.sira_no = 258, .uzunluk = 3, .icerik = {'a', 'b', 'c'}};
    n = Veri_yaz(&v, tel, sizeof tel);
    dok("Veri_yaz", tel, n);
    Veri w;
    printf("Veri_coz(tam) = %d, Veri_coz(ilk 5 bayt) = %d\n", Veri_coz(tel, (size_t)n, &w), Veri_coz(tel, 5, &w));
    tel[3] = 200;                                   /* uzunluk alanini ust sinirin ustune cikar */
    printf("uzunluk 200 iken Veri_coz = %d (PROT_UZUN = %d)\n", Veri_coz(tel, sizeof tel, &w), PROT_UZUN);
    tel[0] = Merhaba_KOD; tel[1] = 0;               /* sihirli sayiyi boz */
    Paket pk;
    printf("bozuk sihir: paket_coz = %d (PROT_SABIT = %d)\n", paket_coz(tel, 8, &pk), PROT_SABIT);
    return 0;
}
```

```text
$ ./tel
Merhaba_yaz (tel bicimi)    8 bayt: 01 50 52 4f 54 01 00 07
memcpy(yapi) (bellek)       8 bayt: 54 4f 52 50 01 00 07 00
sizeof(Merhaba) = 8; offsetof: sihir 0, surum 4, istemci 6
Veri_yaz                    7 bayt: 03 01 02 03 61 62 63
Veri_coz(tam) = 7, Veri_coz(ilk 5 bayt) = -1
uzunluk 200 iken Veri_coz = -3 (PROT_UZUN = -3)
bozuk sihir: paket_coz = -2 (PROT_SABIT = -2)
```

İlk iki satırı yan yana okuyalım:

- Kodlayıcının çıktısı `01 50 52 4f 54 01 00 07`: kod (`01`), sihirli sayı büyük uçlu (`50 52 4f 54`, ASCII "PROT"), sürüm (`01`), istemci büyük uçlu (`00 07`).
- Yapının bellekteki hali `54 4f 52 50 01 00 07 00`: sihirli sayı **küçük uçlu** (ARM64 küçük uçlu), sürümden sonra bir **hizalama boşluğu** (`00`, offsetof `istemci` = 6), istemci de küçük uçlu.

Aynı 8 bayt, iki farklı anlam. `memcpy` ile gönderen ve alan iki makine aynı mimaride ve aynı derleyiciyle derlenmişse "çalışır"; ama boşluk baytlarının içeriği tanımsız (bellek sızdırabilir), farklı bir mimaride ya da farklı bir derleyici seçeneğinde (`#pragma pack`) bozulur. Tel biçimi bir **sözleşme**, bellek düzeni bir **uygulama ayrıntısı**; ikisini ayırmak bu üreticinin varlık nedeni.

`Veri` mesajında değişken uzunluklu dizi: 7 bayt (kod, sıra numarası, uzunluk, üç bayt içerik); yapının kendisi ise 64 baytlık bir dizi taşıyor. Tel biçimi yalnızca gerçekten kullanılan baytları içeriyor.

Son üç satır çözücünün savunmasını gösteriyor: 5 baytlık bir önek `PROT_KISA` (-1), 200 diyen uzunluk `PROT_UZUN` (-3), bozuk sihirli sayı `PROT_SABIT` (-2) ile reddedildi.

## 5. Testler

Bir kodlayıcı ve çözücü çiftinin en temel özelliği **gidiş-dönüş**: `coz(yaz(m)) == m`. Ders 18.19'da ayrıntılandıracağımız test üreticisi her mesaj için 1000 rastgele değerle bunu, ayrıca her kısa önekin reddedildiğini ve bozuk sabit alanın yakalandığını sınayan bir C programı üretiyor:

```text
$ prot test oturum.prot oturum && cc oturum_test.c oturum.c && ./a.out
Merhaba      1000 gidis-donus: tamam
Giris        1000 gidis-donus: tamam
Veri         1000 gidis-donus: tamam
Kapat        1000 gidis-donus: tamam
Oturum       20 senaryo x 50 olay, referans yorumlayiciyla: ayni
tum testler gecti
```

---

## Alıştırmalar

**1** – `sira kucuk;` yazıldığında `prot_oku32k`'nın gövdesi nasıl olur? ARM64'te hangi komutlara derlenir?

**2** – Bir alanın değeri başka alanlardan hesaplanan bir sağlama toplamı (checksum) olsun (`u8 toplam = sum(onceki_alanlar) % 256`). DSL'e ve üreticiye ne eklemek gerekir? Çözücüde denetim nereye konur?

**3** – `Veri_coz`'daki `(n - i) / 1 < (size_t)m->uzunluk` denetimi `n - i < m->uzunluk` olarak sadeleştirilebilir mi? `u32` elemanlı bir dizi için `(n - i) / 4 < uzunluk` ile `n - i < 4 * uzunluk` neden farklı?

**4** – Protocol Buffers alanları sabit bir sırayla değil, her alanın önüne bir **etiket** (alan numarası ve tipi) koyarak yazıyor. Bu, bu fazın tel biçimine göre hangi sorunu çözüyor, bedeli ne?

<details>
<summary>Cevaplar</summary>

**1** – `(uint32_t)p[0] << 0 | (uint32_t)p[1] << 8 | (uint32_t)p[2] << 16 | (uint32_t)p[3] << 24`. Küçük uçlu bir makinede bu, makinenin kendi sırası; derleyici tek bir `ldr`'ye çevirir, `rev` gerekmez.

**2** – DSL'e "hesaplanan alan" kavramı (bir ifadeyle); üreticide kodlayıcı alanı **yazarken** değeri hesaplamalı (kullanıcının verdiği değer yok sayılır), çözücü bütün alanları okuduktan sonra yeniden hesaplayıp karşılaştırmalı ve uyuşmazlıkta yeni bir hata kodu (`PROT_SAGLAMA`) döndürmeli. Sağlama toplamı hangi baytları kapsıyorsa çözücünün onları okumuş olması gerektiği için denetim en sona konur.

**3** – Eleman 1 bayt olduğunda evet. `u32` dizisinde `4 * uzunluk`, `uzunluk` büyük bir değer olursa (`u32` uzunluk alanında 2³⁰'dan büyük) 32 bitlik bir aritmetikte taşabilirdi ve denetim yanlışlıkla geçerdi; bölmeli yazım hiç taşmıyor. Üretici her eleman boyutu için aynı güvenli biçimi kullanıyor.

**4** – Biçimin **evrimini**: yeni bir alan eklemek eski okuyucuları bozmuyor (tanımadıkları etiketi atlıyorlar), alanlar isteğe bağlı olabiliyor ve sıra değişebiliyor. Bedeli her alan için fazladan bir etiket baytı ve değişken uzunluklu sayı kodlaması (varint) yüzünden daha yavaş kodlama/çözme; ayrıca konumlar sabit olmadığı için tek bir alana doğrudan erişilemiyor (Cap'n Proto bunun tersini seçiyor).

</details>

---

## Kaynaklar

- Kenton Varda, "Protocol Buffers: Google's Data Interchange Format", 2008, ve Protocol Buffers "Encoding" belgesi (çevrimiçi).
- ITU-T X.690, *ASN.1 Encoding Rules: BER, CER, DER*, 2021.
- Kaitai Struct belgeleri (ikili biçimler için bildirimsel bir DSL).
- Rob Pike, "The Byte Order Fallacy", 2012 (çevrimiçi yazı).
- Zakir Durumeric ve diğerleri, "The Matter of Heartbleed", *IMC* 2014.
- Danny Cohen, "On Holy Wars and a Plea for Peace", IEN 137, 1980 (büyük uçlu ve küçük uçlu).

**Sıradaki ders:** Vaka 4: lexer üreticisi. Kendi küçük flex'imiz: sözcük tanımlarından tablo tabanlı bir C sözcük çözümleyicisi; en uzun eşleşme kuralı; flex ile aynı sözcük dizisini üretip üretmediğinin ve hızının karşılaştırılması.
