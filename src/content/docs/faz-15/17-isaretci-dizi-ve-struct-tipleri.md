---
title: "15.17 İşaretçi, dizi ve struct tipleri"
description: "Bileşik tiplerin derleyicideki temsili: temel tiplerden ve kurucu düğümlerden oluşan bir tip grafı, struct'ların kendilerine işaret ettiği döngüler ve tamamlanmamış tipler; tip eşitliği ve tipin yazılışı; dizi-işaretçi çürümesi ve işaretçi aritmetiğinin eleman boyuyla ölçeklenmesi (p + 3, struct Dugum için 72 bayt); Ders 4.26'daki hizalama ve dolgu kurallarıyla struct yerleşimi: aynı beş üyenin bir sıralamada 32, diğerinde 16 bayt tutması; -yerlesim çıktısının Clang'ın -fdump-record-layouts çıktısıyla karşılaştırılması, ve 320 rastgele struct'ta boyut ve ofsetlerin Clang'la birebir aynı çıkması."
---

`int`, `char` ve `long` tek bir sayıyla (boyutlarıyla) tarif edilebiliyordu. Bileşik tipler ise **yapı**: `int *` "bir `int`'i gösteren", `int[3]` "üç `int`'ten oluşan", `struct Dugum` "bir `int` ve iki `struct Dugum *`'dan oluşan". Bu derste derleyicinin bu yapıyı nasıl temsil ettiğini, bileşik tiplerin boyutlarını ve bellek yerleşimini nasıl hesapladığını, ve işaretçi aritmetiğinin, Ders 4'te elle yaptığımız hesabı nasıl otomatik yaptığını görüyoruz.

---

## 1. Tip grafı

```c
/* ---- tipler (tip.c) ---- */
typedef enum { TP_VOID, TP_CHAR, TP_INT, TP_UNSIGNED, TP_LONG, TP_ISARETCI, TP_DIZI, TP_STRUCT, TP_FONK } TipTur;
typedef struct Tip Tip;
typedef struct Uye { char *ad; Tip *tip; int ofset; Konum k; struct Uye *sonraki; } Uye;
typedef struct Param { char *ad; Tip *tip; Konum k; int ofset; struct Param *sonraki; } Param;  /* ofset: cercevedeki yeri */
struct Tip {
    TipTur tur;
    int boyut, hiza;
    Tip *taban;             /* isaretci ve dizi: gosterilen/eleman tipi; fonk: donus tipi */
    int uzunluk;            /* dizi: eleman sayisi (-1: bilinmiyor) */
    char *ad;               /* struct etiketi */
    Uye *uyeler;            /* struct */
    bool tam;               /* struct govdesi goruldu mu */
    Param *paramlar;        /* fonk */
    int param_sayisi;
    bool degisken_arg;      /* printf gibi ... */
};
extern Tip *tip_void, *tip_char, *tip_int, *tip_unsigned, *tip_long;
extern Tip *tip_hata;                          /* tipi belirlenemeyen ifadeler: sonraki denetimler susar */
Tip *isaretci(Tip *taban);
Tip *dizi(Tip *eleman, int n);
bool tamsayi_mi(Tip *t);
bool skaler_mi(Tip *t);                         /* tamsayi ya da isaretci */
bool isaretli_mi(Tip *t);
int  derece(Tip *t);                            /* tamsayi donusum derecesi */
bool ayni_tip(Tip *a, Tip *b);
void tip_yaz(Tip *t, char *tampon, int boy);   /* "int *[3]" gibi */
const char *tip_metni(Tip *t);                  /* dongusel tampon kullanir */
```

Bir tip, bir **düğüm**: türü (`TP_ISARETCI`, `TP_DIZI`...) ve türüne göre alanları. Bileşik tipler başka tiplere **işaret ediyor**: `int *[3]`, "üç elemanlı bir dizi" düğümü, onun `taban`'ı "işaretçi" düğümü, onun `taban`'ı `int`. Temel tipler (`int`, `char`...) birer tane: her `int` aynı düğümü gösteriyor, ve `ayni_tip`'in ilk denetimi (`a == b`) çoğu zaman yetiyor.

```c
/* tip.c: MiniC tiplerinin temsili. Tipler bir graf: isaretci ve dizi bir taban tipi gosteriyor. */
#include <stdio.h>
#include <string.h>
#include "minic.h"

static Tip t_void = { .tur = TP_VOID, .boyut = 1, .hiza = 1 }, t_char = { .tur = TP_CHAR, .boyut = 1, .hiza = 1 },
           t_int = { .tur = TP_INT, .boyut = 4, .hiza = 4 }, t_unsigned = { .tur = TP_UNSIGNED, .boyut = 4, .hiza = 4 },
           t_long = { .tur = TP_LONG, .boyut = 8, .hiza = 8 }, t_hata = { .tur = TP_INT, .boyut = 4, .hiza = 4 };
Tip *tip_hata = &t_hata;
Tip *tip_void = &t_void, *tip_char = &t_char, *tip_int = &t_int, *tip_unsigned = &t_unsigned, *tip_long = &t_long;

Tip *isaretci(Tip *taban) {
    Tip *t = arena_al(sizeof *t);
    t->tur = TP_ISARETCI; t->boyut = t->hiza = 8; t->taban = taban;
    return t;
}

Tip *dizi(Tip *eleman, int n) {
    Tip *t = arena_al(sizeof *t);
    t->tur = TP_DIZI; t->taban = eleman; t->uzunluk = n;
    t->boyut = n < 0 ? 0 : eleman->boyut * n; t->hiza = eleman->hiza;
    return t;
}

bool tamsayi_mi(Tip *t) { return t->tur == TP_CHAR || t->tur == TP_INT || t->tur == TP_UNSIGNED || t->tur == TP_LONG; }
bool skaler_mi(Tip *t)  { return tamsayi_mi(t) || t->tur == TP_ISARETCI; }
bool isaretli_mi(Tip *t) { return t->tur != TP_UNSIGNED && t->tur != TP_ISARETCI; }

/* Ders 3.5: char < int = unsigned < long */
int derece(Tip *t) {
    switch (t->tur) { case TP_CHAR: return 1; case TP_INT: case TP_UNSIGNED: return 2; case TP_LONG: return 3; default: return 0; }
}

bool ayni_tip(Tip *a, Tip *b) {
    if (a == b) return true;
    if (a->tur != b->tur) return false;
    switch (a->tur) {
    case TP_ISARETCI: return ayni_tip(a->taban, b->taban);
    case TP_DIZI: return a->uzunluk == b->uzunluk && ayni_tip(a->taban, b->taban);
    case TP_STRUCT: return a == b;
    case TP_FONK: {
        if (!ayni_tip(a->taban, b->taban) || a->param_sayisi != b->param_sayisi || a->degisken_arg != b->degisken_arg) return false;
        for (Param *x = a->paramlar, *y = b->paramlar; x; x = x->sonraki, y = y->sonraki)
            if (!ayni_tip(x->tip, y->tip)) return false;
        return true;
    }
    default: return true;
    }
}

/* tipin okunabilir yazilisi: "int *", "char[4]", "int (int, char *)" */
static void yaz(Tip *t, char *b, int boy) {
    char ic[256];
    switch (t->tur) {
    case TP_VOID: snprintf(b, boy, "void"); break;
    case TP_CHAR: snprintf(b, boy, "char"); break;
    case TP_INT: snprintf(b, boy, "int"); break;
    case TP_UNSIGNED: snprintf(b, boy, "unsigned int"); break;
    case TP_LONG: snprintf(b, boy, "long"); break;
    case TP_STRUCT: snprintf(b, boy, "struct %s", t->ad); break;
    case TP_ISARETCI:
        yaz(t->taban, ic, sizeof ic);
        snprintf(b, boy, t->taban->tur == TP_ISARETCI ? "%s*" : "%s *", ic);
        break;
    case TP_DIZI:
        yaz(t->taban, ic, sizeof ic);
        if (t->uzunluk < 0) snprintf(b, boy, "%s[]", ic); else snprintf(b, boy, "%s[%d]", ic, t->uzunluk);
        break;
    case TP_FONK: {
        yaz(t->taban, ic, sizeof ic);
        int n = snprintf(b, boy, "%s (", ic);
        for (Param *p = t->paramlar; p && n < boy; p = p->sonraki) {
            yaz(p->tip, ic, sizeof ic);
            n += snprintf(b + n, boy - n, "%s%s", ic, p->sonraki || t->degisken_arg ? ", " : "");
        }
        if (n < boy) snprintf(b + n, boy - n, t->degisken_arg ? "...)" : t->paramlar ? ")" : "void)");
        break;
    }
    }
}

void tip_yaz(Tip *t, char *tampon, int boy) { yaz(t, tampon, boy); }

const char *tip_metni(Tip *t) {
    static char tampon[8][256];
    static int i;
    i = (i + 1) % 8;
    yaz(t, tampon[i], sizeof tampon[i]);
    return tampon[i];
}
```

Struct'lar bu yapıya **döngüler** ekliyor. `struct Dugum { int deger; struct Dugum *sol, *sag; }`'da `sol` üyesinin tipi, `struct Dugum`'u gösteren bir işaretçi, yani tip düğümü kendisine geri işaret ediyor. Bu yüzden bir ağaç değil, bir **graf**: Ders 8'in grafları gibi, ve onlar gibi, üzerinde dolaşan bir fonksiyon (örneğin `ayni_tip`) sonsuz döngüye girmemeli. MiniC'de bu kolay: iki struct tipi ancak **aynı düğümse** aynı (C'nin "adla eşitlik" kuralı, name equivalence), bu yüzden `ayni_tip` bir struct'a geldiğinde içine girmiyor.

Döngünün kurulması ayrıştırıcıda oluyor (Ders 15.9): `struct Dugum *sol` okunurken `struct Dugum` henüz bitmemiş, ve `struct_bul` onun için **tamamlanmamış** bir düğüm döndürüyor. İşaretçinin boyutu tabanından bağımsız (8 bayt) olduğu için bu sorun değil; tanım bitince aynı düğüm doldurulup `tam` işaretleniyor. Tamamlanmamış bir struct'ın **kendisi** ise bir üye olamaz (boyutu bilinmiyor): `struct A { struct A a; };` sonsuz büyüklükte bir struct olurdu.

---

## 2. Struct yerleşimi

Bir struct'ın bellekteki yerleşimi, Ders 4.26'daki iki kuralla belirleniyor:

1. Her üye, kendi **hizasının** (alignment) katı olan bir ofsette başlıyor. `char` 1'in, `int` 4'ün, `long` ve işaretçiler 8'in katında. Arada kalan baytlar **dolgu** (padding).
2. Struct'ın hizası, üyelerinin en büyük hizası; boyutu, bu hizanın bir katına yuvarlanıyor. Böylece bir struct dizisinin her elemanı da doğru hizada başlıyor.

```c
/* ---- struct yerlesimi (Ders 15.17, Ders 4.26) ---- */
static void struct_yerlesim(Tip *st, Konum k) {
    int ofset = 0, hiza = 1;
    for (Uye *u = st->uyeler; u; u = u->sonraki) {
        for (Uye *v = st->uyeler; v != u; v = v->sonraki)
            if (!strcmp(v->ad, u->ad)) hata(u->k, "'%s' uyesi iki kez bildirildi", u->ad);
        Tip *t = u->tip;
        while (t->tur == TP_DIZI) t = t->taban;
        if (u->tip->tur == TP_VOID || (t->tur == TP_STRUCT && !t->tam) || (t == st)) {
            hata(u->k, "'%s' uyesinin tipi '%s' tamamlanmamis", u->ad, tip_metni(u->tip));
            u->tip = tip_int;
        }
        if (u->tip->tur == TP_DIZI && u->tip->uzunluk < 0) { hata(u->k, "uye dizinin boyutu belirtilmeli"); u->tip = dizi(u->tip->taban, 1); }
        u->tip = tip_boyutlarini_guncelle(u->tip);
        ofset = hizala(ofset, u->tip->hiza);
        u->ofset = ofset;
        ofset += u->tip->boyut;
        if (u->tip->hiza > hiza) hiza = u->tip->hiza;
    }
    st->hiza = hiza;
    st->boyut = hizala(ofset, hiza);
    if (st->boyut == 0) hata(k, "bos struct MiniC'de yok");
    if (iz_yerlesim) {
        printf("struct %s: boyut %d, hiza %d\n", st->ad, st->boyut, st->hiza);
        int son = 0;
        for (Uye *u = st->uyeler; u; u = u->sonraki) {
            if (u->ofset > son) printf("  %4d  (%d bayt dolgu)\n", son, u->ofset - son);
            printf("  %4d  %-10s %-12s %d bayt\n", u->ofset, u->ad, tip_metni(u->tip), u->tip->boyut);
            son = u->ofset + u->tip->boyut;
        }
        if (st->boyut > son) printf("  %4d  (%d bayt dolgu)\n", son, st->boyut - son);
    }
}
```

Aynı beş üye, iki farklı sırada:

```c
struct Karisik { char a; long b; char c; int d; char e; };
struct Sirali { long b; int d; char a; char c; char e; };
struct Dugum { int deger; struct Dugum *sol, *sag; };
struct Kutu { struct Karisik k[2]; char son; };
int main(void) {
    struct Dugum d;
    struct Dugum *p = &d;
    long fark = (char *)(p + 3) - (char *)p;
    return fark + sizeof(struct Kutu);
}
```

```
$ ./minic -yerlesim ornekler/yerlesim.c
struct Karisik: boyut 32, hiza 8
     0  a          char         1 bayt
     1  (7 bayt dolgu)
     8  b          long         8 bayt
    16  c          char         1 bayt
    17  (3 bayt dolgu)
    20  d          int          4 bayt
    24  e          char         1 bayt
    25  (7 bayt dolgu)
struct Sirali: boyut 16, hiza 8
     0  b          long         8 bayt
     8  d          int          4 bayt
    12  a          char         1 bayt
    13  c          char         1 bayt
    14  e          char         1 bayt
    15  (1 bayt dolgu)
struct Dugum: boyut 24, hiza 8
     0  deger      int          4 bayt
     4  (4 bayt dolgu)
     8  sol        struct Dugum * 8 bayt
    16  sag        struct Dugum * 8 bayt
struct Kutu: boyut 72, hiza 8
     0  k          struct Karisik[2] 64 bayt
    64  son        char         1 bayt
    65  (7 bayt dolgu)
```

`Karisik`, 15 baytlık veriyi 32 baytta tutuyor: 17 bayt dolgu. Üyeleri büyükten küçüğe sıralayan `Sirali` aynı veriyi 16 baytta tutuyor. C derleyicisi üyelerin sırasını **değiştiremez** (standart, üyelerin bildirildikleri sırayla artan adreslerde olmasını istiyor), bu yüzden bu optimizasyon programcının işi. Rust ise varsayılan olarak üyeleri yeniden sıralıyor (`#[repr(C)]` yazılmadıkça).

Clang'ın kendi hesabı, gizli bir bayrakla görülebiliyor:

```
$ clang -cc1 -fdump-record-layouts -fsyntax-only ornekler/yerlesim.c
         0 | struct Karisik
         0 |   char a
         8 |   long b
        16 |   char c
        20 |   int d
        24 |   char e
           | [sizeof=32, align=8]
         0 |   struct Karisik[2] k
        64 |   char son
           | [sizeof=72, align=8]
```

Aynı ofsetler, aynı boyut ve hiza. Tek bir örnek bir kanıt değil, bu yüzden Ders 15.2'nin yöntemini bir kez daha kullanıyoruz: rastgele struct'lar (temel tipler, işaretçiler, diziler, ve daha önce tanımlanmış struct'lar üye olarak), hem MiniC hem Clang ile derlenip her struct'ın `sizeof`'u ve her üyesinin ofseti yazdırılıyor. Ofset, `offsetof` yerine işaretçi farkıyla ölçülüyor, çünkü MiniC'de `offsetof` yok:

```python
# yerlesim_fuzz.py: rastgele struct'lar uretip boyutlarini ve uye ofsetlerini MiniC ve Clang'da karsilastirir.
import random, subprocess, sys
random.seed(17)
TEMEL = ["char", "int", "unsigned", "long", "char *", "int *"]
def program(n_struct):
    satirlar = ["#include <stdio.h>"]
    yazdir = []
    for s in range(n_struct):
        uyeler = []
        for u in range(random.randint(1, 6)):
            t = random.choice(TEMEL + ([f"struct S{random.randrange(s)}"] if s else []))
            dizi = f"[{random.randint(1, 5)}]" if random.random() < 0.3 else ""
            uyeler.append((t, f"u{u}", dizi))
        satirlar.append(f"struct S{s} {{ " + " ".join(f"{t} {a}{d};" for t, a, d in uyeler) + " };")
        yazdir.append((s, uyeler))
    satirlar.append("int main(void) {")
    for s, uyeler in yazdir:
        satirlar.append(f"    struct S{s} s{s};")
        ofs = ", ".join(f"(long)((char *)&s{s}.{a} - (char *)&s{s})" for _, a, _ in uyeler)
        satirlar.append(f'    printf("S{s} %ld:' + " %ld" * len(uyeler) + f'\\n", (long)sizeof(struct S{s}), {ofs});')
    satirlar.append("    return 0;\n}")
    return "\n".join(satirlar)
n = int(sys.argv[1]) if len(sys.argv) > 1 else 40
toplam = fark = 0
for p in range(n):
    open("gecici/yf.c", "w").write(program(8))
    subprocess.run(["clang", "-w", "-o", "gecici/yf", "gecici/yf.c"], check=True)
    c = subprocess.run(["gecici/yf"], capture_output=True, text=True).stdout.splitlines()
    m = subprocess.run(["./minic", "gecici/yf.c"], capture_output=True, text=True).stdout.splitlines()
    toplam += len(c)
    for a, b in zip(c, m):
        if a != b: fark += 1; print("FARK:", a, "|", b)
    if len(c) != len(m): fark += 1; print("satir sayisi farkli")
print(f"{toplam} rastgele struct, {fark} fark")
```

```
$ python3 yerlesim_fuzz.py 40
320 rastgele struct, 0 fark
```

---

## 3. Diziler ve işaretçi aritmetiği

Bir dizinin boyutu, eleman boyutu çarpı eleman sayısı. Elemanın kendisi bir struct olabildiği için bu hesap struct'ın yerleşimi bilindikten **sonra** yapılmalı: ayrıştırıcı `struct Karisik k[2]`'yi okurken `Karisik`'in boyutunu henüz bilmiyordu (yerleşim semantik analizde hesaplanıyor). `tip_boyutlarini_guncelle` bu yüzden dizilerin boyutlarını semantik analizde yeniden hesaplıyor: `Kutu`'nun `k` üyesi 2 × 32 = 64 bayt.

İşaretçi aritmetiği, C'nin dizilerle işaretçileri birbirine bağlayan kuralı: `p + n`, `p`'nin gösterdiği yerden **n eleman** ötesi, n bayt değil. Derleyici bunu bir çarpmaya çeviriyor:

```c
/* ---- isaretci aritmetigi ---- */
/* p + n: n'yi eleman boyuyla carp (Ders 4.x'teki isaretci aritmetigi derleyicinin isi) */
static Dugum *olcekle(Dugum *n, Tip *isaretci_tipi, Konum k) {
    int boy = isaretci_tipi->taban->boyut;
    if (isaretci_tipi->taban->tur == TP_VOID || (isaretci_tipi->taban->tur == TP_STRUCT && !isaretci_tipi->taban->tam))
        hata(k, "'%s' uzerinde isaretci aritmetigi yapilamaz", tip_metni(isaretci_tipi));
    n = donusum(n, tip_long);
    if (boy == 1) return n;
    if (n->tur == D_SAYI) return sayi(n->deger * boy, tip_long, n->k);
    Dugum *m = dugum(D_IKILI, n->k);
    m->islec = P_YILDIZ; m->a = n; m->b = sayi(boy, tip_long, n->k); m->tip = tip_long;
    return m;
}
```

`yerlesim.c`'deki `(char *)(p + 3) - (char *)p`'nin tipli ağacı:

```
$ ./minic -tipli ornekler/yerlesim.c
  |-YEREL fark 'long' [cerceve+32]
  | `-ATAMA 'long'
  |   |-AD fark 'long' -> 8:10 [cerceve+32]
  |   `-IKILI - 'long'
  |     |-DONUSUM 'char *'
  |     | `-IKILI + 'struct Dugum *'
  |     |   |-YUKLE 'struct Dugum *'
  |     |   | `-AD p 'struct Dugum *' -> 7:19 [cerceve+24]
  |     |   `-SAYI 72 'long'
  |     `-DONUSUM 'char *'
  |       `-YUKLE 'struct Dugum *'
  |         `-AD p 'struct Dugum *' -> 7:19 [cerceve+24]
  `-DON
```

`p + 3`'teki `3`, `struct Dugum`'un boyutuyla (24) çarpılıp `SAYI 72` olmuş: sabit olduğu için çarpma derleme sırasında yapıldı. İki işaretçi `char *`'a çevrildiğinde fark bayt cinsinden: 72. İki işaretçinin farkı ise ters yönde bir **bölme**: `q - p`, bayt farkının eleman boyutuna bölümü. Ders 15.15'teki `ikili` fonksiyonunun işaretçili durumları bunu yapıyor.

```
$ ./minic ornekler/yerlesim.c; echo $?
144
$ clang -o yerlesim ornekler/yerlesim.c && ./yerlesim; echo $?
144
```

72 + 72 (`sizeof(struct Kutu)`) = 144.

İşaretçi aritmetiği yalnızca boyutu bilinen tiplerde geçerli: `void *` üzerinde (GCC'nin bir uzantısı bunu 1 baytlık sayar) ya da tamamlanmamış bir struct'ın işaretçisinde aritmetik bir hata. `olcekle` bunu denetliyor.

---

## Alıştırmalar

**1** – `struct A { char c; struct { long x; char y; } ic; char d; }` gibi iç içe bir struct'ın yerleşimini elle hesapla (MiniC'de iç struct'ı ayrı tanımlaman gerekiyor). Toplam dolgu kaç bayt? Üyeleri yeniden sıralayarak en az kaça indirebilirsin?

**2** – C11'in `_Alignas` belirteci bir üyenin hizasını artırmaya izin veriyor (`_Alignas(16) char tampon[3];`). Bunu MiniC'ye eklemek için `Uye` yapısına ve `struct_yerlesim`'e ne eklenmeli? Bir önbellek satırı (64 bayt) hizası neden istenir? (Ders 11'deki yanlış paylaşım.)

**3** – `#pragma pack(1)` ile Clang dolgusuz yerleşim üretiyor. `struct Karisik` bu durumda kaç bayt? Hizalanmamış bir `long` okumak x86-64'te ve ARM64'te ne olur? Ağ protokollerinin başlık struct'ları neden genellikle "packed" tanımlanır?

**4** – `int (*p)[3]` (Ders 15.9'da MiniC'nin desteklemediği bildirici) için `p + 1` kaç bayt ilerler? MiniC'de bunun yerine `int m[][3]` parametresi kullanılıyor. İkisinin tipi aynı mı?

<details>
<summary>Cevaplar</summary>

**1** – İç struct: `x` 0'da, `y` 8'de, boyut 16 (7 bayt dolgu), hiza 8. Dış struct: `c` 0'da, 7 bayt dolgu, `ic` 8'de (16 bayt), `d` 24'te, 7 bayt sonda: toplam 32 bayt, dolgu 7 + 7 + 7 = 21 bayt (iç dolgu dahil). İç struct'ın kendi dolgusu değiştirilemez (16 bayt kalır); dış struct'ta `ic`'yi başa, `c` ve `d`'yi sona koymak 16 + 1 + 1 = 18'i 24'e yuvarlar: 24 bayt. `-yerlesim` ile doğrulayabilirsin.

**2** – `Uye`'ye bir `hiza_istegi` alanı; ayrıştırıcıda `_Alignas(n)` okunup buraya yazılır; `struct_yerlesim`'de üyenin hizası `max(tipin hizası, istek)`. Struct'ın hizası da bu yeni hizadan etkilenir. 64 bayt hizası, iki iş parçacığının sık yazdığı iki değişkenin aynı önbellek satırına düşmesini (yanlış paylaşım, false sharing) önlüyor: her yazma diğer çekirdeğin önbelleğindeki satırı geçersiz kılıyor ve performans çöküyor.

**3** – 1 + 8 + 1 + 4 + 1 = 15 bayt. x86-64 hizalanmamış erişimi donanımda destekliyor (biraz yavaş, özellikle önbellek satırı sınırını geçerse). ARM64 de normal yükleme komutlarında destekliyor, ama bazı komutlar (atomikler, bazı SIMD yüklemeleri) hizalama istiyor ve hata veriyor; eski ARM'larda ve bazı gömülü işlemcilerde hizalanmamış erişim bir istisna. Ağ protokollerinin başlıkları bayt bayt tanımlı bir **kablo biçimi**; derleyicinin dolgusu bu biçimi bozar, bu yüzden packed struct'lar ya da elle bayt okuma kullanılıyor.

**4** – `p`, bir `int[3]`'e işaretçi: `p + 1`, 12 bayt ilerler. `int m[][3]` parametresi, Ders 15.9'daki "dizi parametre işaretçiye dönüşür" kuralıyla tam olarak `int (*m)[3]` oluyor: aynı tip. MiniC bu tipi **parametrelerde** üretebiliyor, ama ona ad veren bir bildirici yazdıramıyor.

</details>

---

## Kaynaklar

- ISO/IEC 9899:2024, 6.2.5 ("Types"), 6.2.8 ("Alignment of objects"), 6.5.6 ("Additive operators"), 6.7.3.2 ("Structure and union specifiers").
- *System V Application Binary Interface, AMD64 Architecture Processor Supplement*, Bölüm 3.1.2 ("Data Representation").
- Eric S. Raymond, "The Lost Art of Structure Packing" (catb.org/esr/structure-packing).
- Pierce, *Types and Programming Languages*, Bölüm 11 ("Simple Extensions": kayıtlar) ve 21 ("Metatheory of Recursive Types").

**Sıradaki ders:** Tip çıkarımı. Birleştirme (unification) ve Hindley–Milner algoritması: tipleri yazılmamış bir programın tiplerini bulmak.
