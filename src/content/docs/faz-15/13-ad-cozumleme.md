---
title: "15.13 Ad çözümleme"
description: "Semantik analizin ilk işi: her ad kullanımını doğru bildirimine bağlamak. Kapsam kuralları (blok, fonksiyon, for, dosya), bir adın kapsamının bildiriciden hemen sonra başlaması, ve gölgeleme; Ders 8.16'daki sembol tablosunun derleyicideki hali: tek bir kıyım tablosu, her kovada en yeni bildirimin önde olduğu zincirler ve her kapsamın sembollerini tutan bir yığın; -adlar ile 15 ad kullanımının hangi satırdaki bildirime bağlandığının izi, MiniC'de ve Clang'da aynı çıktı; tanımsız ve yeniden bildirilen adlar, kapsamı bitmiş bir değişkene erişim, ve Clang'ın -Wshadow uyarıları."
---

Ayrıştırıcı bir adı gördüğünde onun **ne olduğunu** bilmiyor: `x` bir global değişken mi, bir parametre mi, üç blok içerideki bir yerel mi? Aynı ad bir programda onlarca farklı şeyi gösterebilir. **Ad çözümleme**, her ad kullanımını ait olduğu bildirime bağlıyor, ve semantik analizin bundan sonraki her adımı (tip denetimi, adres hesaplama) bu bağa dayanıyor. Ders 14.12'de gördüğümüz gibi "bildir, sonra kullan" bağlamdan bağımsız bir kural değil: ayrıştırıcının değil, bir **sembol tablosunun** işi.

---

## 1. Kapsam kuralları

C'de (ve MiniC'de) bir bildirimin **kapsamı**, adın göründüğü program parçası:

- **Dosya kapsamı**: fonksiyonların dışındaki bildirimler. Bildirimden dosyanın sonuna kadar.
- **Blok kapsamı**: bir `{ }` içindeki bildirimler. Bildirimden bloğun sonuna kadar.
- **Fonksiyon parametreleri**: fonksiyon gövdesinin en dıştaki bloğuyla **aynı** kapsamda. `int f(int x) { int x; }` bu yüzden bir yeniden bildirim hatası.
- **`for` bildirimi**: `for (int i = 0; ...)`, döngünün etrafında görünmez bir blok açıyor. `i` döngüden sonra yok.

Bir adın kapsamı, bildiricisi **biter bitmez** başlıyor, ilklendiricisinden önce. `int x = x + 1;` C'de geçerli ve sağdaki `x`, sol taraftaki **yeni** `x` (henüz bir değeri olmadığı için tanımsız davranış). MiniC de bunu yapıyor: `yerel` önce sembolü bildiriyor, sonra ilklendiriciyi analiz ediyor.

İç içe kapsamlarda aynı ad yeniden bildirilebiliyor. İçteki bildirim dıştakini **gölgeliyor** (shadowing): içteki kapsamda ad içteki bildirimi gösteriyor, içteki kapsam bitince dıştaki geri geliyor.

```c
#include <stdio.h>
int x = 1;
int f(int x) { return x * 10; }
int main(void) {
    printf("%d\n", x);
    int x = 2;
    {
        int x = 3;
        printf("%d\n", x);
        for (int x = 4; x < 5; x++) printf("%d\n", x);
        printf("%d\n", x);
    }
    printf("%d %d\n", x, f(x));
    return 0;
}
```

Bu programda `x` adı beş farklı değişkeni gösteriyor: global `x` (2. satır), `f`'nin parametresi (3), `main`'in yereli (6), içteki bloğun yereli (8), `for`'un değişkeni (10).

---

## 2. Sembol tablosu

Ders 8.16'da kapsamları destekleyen bir sembol tablosu yazmıştık. Derleyicideki hali:

```c
/* ---- semantik analiz (sema.c) ---- */
typedef enum { SM_DEGISKEN, SM_FONKSIYON, SM_YERLESIK } SembolTur;
struct Sembol {
    char *ad;
    SembolTur tur;
    Tip *tip;
    Konum k;
    bool yerel;             /* yerel degisken ya da parametre: adres = cerceve + ofset */
    int ofset;              /* yerel: cerceve ofseti; global: veri bolgesindeki adres */
    int derinlik;           /* kapsam derinligi (0: global) */
    Dugum *govde;           /* fonksiyon: tanimi (yoksa NULL) */
    int no;                 /* fonksiyon numarasi / yerlesik numarasi */
    Sembol *golgeledigi;    /* ayni adin dis kapsamdaki sembolu */
    Sembol *kapsam_sonraki; /* ayni kapsamdaki bir sonraki sembol */
    Sembol *kova_sonraki;   /* kiyim tablosunda ayni kovadaki bir sonraki ad */
};
void anlamlandir(Dugum *program);
extern bool iz_adlar;                          /* -adlar: her ad kullaniminin hangi bildirime baglandigini yaz */
extern bool iz_yerlesim;                       /* -yerlesim: struct duzenlerini yaz */
extern Sembol *fonksiyonlar[1024];             /* numarasina gore tanimli fonksiyonlar */
extern int fonksiyon_sayisi;
extern Sembol *ana_fonksiyon;                  /* main */
```

```c
/* ---- sembol tablosu: kiyim tablosu + kapsam yigini (Ders 8.16) ---- */
enum { KOVA = 211, AZAMI_DERINLIK = 64 };
static Sembol *kovalar[KOVA];
static Sembol *kapsamlar[AZAMI_DERINLIK];      /* her kapsamda bildirilen semboller */
static int derinlik;

static unsigned kiyim(const char *s) { unsigned h = 2166136261u; while (*s) h = (h ^ (unsigned char)*s++) * 16777619u; return h % KOVA; }

static Sembol *ara(const char *ad) {            /* en icteki bildirim: ayni adlilarin en yenisi kovanin basinda */
    for (Sembol *s = kovalar[kiyim(ad)]; s; s = s->kova_sonraki)
        if (!strcmp(s->ad, ad)) return s;
    return NULL;
}

static void kapsam_ac(void) { kapsamlar[++derinlik] = NULL; }

static void kapsam_kapat(void) {               /* bu kapsamin sembollerini kovalardan cikar */
    for (Sembol *s = kapsamlar[derinlik]; s; s = s->kapsam_sonraki) {
        Sembol **p = &kovalar[kiyim(s->ad)];
        while (*p != s) p = &(*p)->kova_sonraki;
        *p = s->kova_sonraki;
    }
    derinlik--;
}

static Sembol *bildir(const char *ad, SembolTur tur, Tip *tip, Konum k) {
    Sembol *onceki = ara(ad);
    if (onceki && onceki->derinlik == derinlik) {
        hata(k, "'%s' ayni kapsamda yeniden bildiriliyor", ad);
        not_(onceki->k, "onceki bildirim burada");
    }
    Sembol *s = arena_al(sizeof *s);
    s->ad = (char *)ad; s->tur = tur; s->tip = tip; s->k = k; s->derinlik = derinlik;
    s->golgeledigi = onceki;
    unsigned h = kiyim(ad);
    s->kova_sonraki = kovalar[h]; kovalar[h] = s;
    s->kapsam_sonraki = kapsamlar[derinlik]; kapsamlar[derinlik] = s;
    return s;
}
```

İki yapı birlikte çalışıyor:

- **Tek bir kıyım tablosu**, programdaki **bütün** görünür adlar için. Her kova, aynı kovaya düşen adların bir zinciri, ve yeni bir bildirim zincirin **başına** ekleniyor. Böylece aynı adın birden fazla bildirimi varsa, `ara`'nın bulduğu ilk eşleşme **en içteki** (en son bildirilen) oluyor: gölgeleme kendiliğinden.
- **Bir kapsam yığını**: her kapsam, kendi içinde bildirilen sembollerin bir listesini tutuyor. Bir kapsam kapanınca (`kapsam_kapat`), o listedeki her sembol kıyım tablosundan çıkarılıyor. Gölgelediği dıştaki bildirim yeniden zincirin en önündeki eşleşme oluyor.

Alternatif tasarım, her kapsam için ayrı bir tablo ve aramada içten dışa tabloları tek tek denemek. Bizim tasarımda arama her zaman **tek** bir kıyım: derin iç içe kapsamlarda bile bir ad kullanımı $O(1)$. Bedeli kapsam kapatmada: her sembolü zincirinden ayırmak. Ama her sembol bir kez bildirilip bir kez çıkarıldığı için toplam iş sembol sayısıyla doğrusal.

`bildir` iki şeyi denetliyor. Aynı ad **aynı derinlikte** zaten varsa bu bir yeniden bildirim hatası; farklı derinlikteyse bir gölgeleme ve geçerli. `golgeledigi` alanı gölgelenen sembolü tutuyor, ve isteğe bağlı bir uyarı için kullanılabiliyor (Alıştırma 2).

Semantik analiz kapsamları ağacın yapısına göre açıp kapatıyor: her `BLOK` bir kapsam, her `ICIN` bir kapsam, her fonksiyon tanımı parametreler için bir kapsam (gövdenin en dış bloğu bu kapsamı **paylaşıyor**, kendi kapsamını açmıyor).

---

## 3. İz

`-adlar` bayrağı, her ad kullanımının bağlandığı bildirimi yazıyor:

```
$ ./minic -adlar ornekler/kapsam.c
3:23 'x' -> 3:11'deki bildirim (yerel, kapsam derinligi 1)
5:5 'printf' -> yerlesik
5:20 'x' -> 2:5'deki bildirim (global, kapsam derinligi 0)
9:9 'printf' -> yerlesik
9:24 'x' -> 8:13'deki bildirim (yerel, kapsam derinligi 2)
10:25 'x' -> 10:18'deki bildirim (yerel, kapsam derinligi 3)
10:32 'x' -> 10:18'deki bildirim (yerel, kapsam derinligi 3)
10:37 'printf' -> yerlesik
10:52 'x' -> 10:18'deki bildirim (yerel, kapsam derinligi 3)
11:9 'printf' -> yerlesik
11:24 'x' -> 8:13'deki bildirim (yerel, kapsam derinligi 2)
13:5 'printf' -> yerlesik
13:23 'x' -> 6:9'deki bildirim (yerel, kapsam derinligi 1)
13:26 'f' -> 3:5'deki bildirim (fonksiyon, kapsam derinligi 0)
13:28 'x' -> 6:9'deki bildirim (yerel, kapsam derinligi 1)
```

Her satır bir ad kullanımı: kullanımın satır:sütunu, adın bağlandığı bildirimin satır:sütunu, ve o bildirimin türü ve kapsam derinliği. 5. satırdaki `x` global `x`'e bağlanıyor, çünkü `main`'in kendi `x`'i henüz bildirilmedi (6. satırda). 11. satırdaki `x`, `for`'un değişkeni değil içteki bloğun `x`'i: `for`'un kapsamı 10. satırın sonunda kapandı. 13. satırdaki iki `x`, `main`'in yereline dönüyor.

Programın çıktısı, iki derleyicide aynı:

```
$ ./minic ornekler/kapsam.c
1
3
4
3
2 20
$ clang -o kapsam ornekler/kapsam.c && ./kapsam
1
3
4
3
2 20
```

Gölgeleme geçerli ama çoğu zaman bir hatanın işareti, ve Clang bunun için bir uyarı sunuyor (varsayılan olarak kapalı):

```
$ clang -fsyntax-only -Wshadow-all ornekler/kapsam.c
ornekler/kapsam.c:3:11: warning: declaration shadows a variable in the global scope [-Wshadow]
ornekler/kapsam.c:6:9: warning: declaration shadows a variable in the global scope [-Wshadow]
ornekler/kapsam.c:8:13: warning: declaration shadows a local variable [-Wshadow]
ornekler/kapsam.c:10:18: warning: declaration shadows a local variable [-Wshadow]
4 warnings generated.
```

---

## 4. Hatalar

```c
int main(void) {
    { int y = 1; }
    y = 2;
    int z = z + 1;
    return 0;
}
```

```
$ ./minic ornekler/kapsam_hata.c
ornekler/kapsam_hata.c:3:5: hata: 'y' bildirilmeden kullanildi
    3 |     y = 2;
      |     ^
1 hata uretildi.
$ clang -fsyntax-only -Wall ornekler/kapsam_hata.c
ornekler/kapsam_hata.c:2:11: warning: unused variable 'y' [-Wunused-variable]
ornekler/kapsam_hata.c:3:5: error: use of undeclared identifier 'y'
1 warning and 1 error generated.
```

`y`'nin kapsamı 2. satırdaki bloğun sonunda bitti; 3. satırda `y` diye bir ad yok. (Bellekte ise `y`'nin yeri büyük olasılıkla hâlâ duruyor. Kapsam derleme zamanına ait bir kavram, **ömür** ise çalışma zamanına ait. Bir değişkenin adresini alıp kapsamı dışında kullanmak C'nin en tehlikeli hatalarından biri, ve Ders 14.11'in sınırına çarptığı için hiçbir derleyici onu her zaman yakalayamıyor.) `int z = z + 1;` iki derleyicide de derleniyor. Clang'ın `-Wall` ile bir uyarı vermemesinin nedeni, aynı dosyada bir hata olduğu için akış analizine hiç geçmemesi; `y = 2;` satırını silersen `variable 'z' is uninitialized when used within its own initialization` uyarısını görürsün.

Bir ad türü daha var: **struct üyeleri**. `p.x`'teki `x` sembol tablosunda aranmıyor, `p`'nin tipinin üye listesinde aranıyor (Ders 15.17). Bu yüzden bir struct'ın `x` adlı üyesi ile bir `x` değişkeni çakışmıyor. C'de dört ayrı **ad alanı** var: etiketler (`goto` için), struct/union/enum etiketleri, her struct'ın kendi üyeleri, ve geri kalan her şey (değişkenler, fonksiyonlar, `typedef`'ler, `enum` sabitleri). `struct P P;` bu yüzden geçerli.

---

## Alıştırmalar

**1** – MiniC'de `int f(int x) { int x = 1; return x; }` ne hata veriyor? Neden `{ int x = 1; }` gibi iç içe bir blokta aynı bildirim geçerli? Clang'ın mesajıyla karşılaştır.

**2** – MiniC'ye bir `-Wgolge` bayrağı ekle: bir bildirim dıştaki bir değişkeni gölgelediğinde uyarı versin, ve gölgelenen bildirimin yerini bir `not:` ile göstersin. `bildir` fonksiyonunda zaten elinde ne var?

**3** – Kullanılmayan yerel değişkenler için bir uyarı ekle (Clang'ın `-Wunused-variable`'ı). Sembolde bir `kullanildi` bayrağı tut ve kapsam kapanırken denetle. Bir parametrenin kullanılmaması da uyarı gerektirir mi?

**4** – Bazı dillerde (Python, JavaScript'in `var`'ı) bir değişkenin kapsamı bütün fonksiyon, blok değil. JavaScript'te `var` ile bildirilen bir değişkeni bildiriminden **önce** kullanmak hata değil (`undefined` verir, "hoisting"). Bu kuralı MiniC'nin sembol tablosuyla nasıl uygulardın? Neden bunun için semantik analizin bir fonksiyon üzerinden **iki geçiş** yapması gerekiyor?

<details>
<summary>Cevaplar</summary>

**1** – `'x' ayni kapsamda yeniden bildiriliyor`, ardından `not: onceki bildirim burada` (parametre). Parametreler ve gövdenin en dış bloğu aynı kapsamda (derinlik 1). İç içe bir blok derinlik 2'de yeni bir kapsam açıyor, orada aynı ad parametreyi gölgeliyor. Clang aynı durumda "redefinition of 'x'" diyor ve önceki bildirimi bir notla gösteriyor.

**2** – `bildir` aradığı adın bir önceki bildirimini (`onceki`) zaten buluyor; `onceki && onceki->derinlik < derinlik && onceki->tur == SM_DEGISKEN` ise `uyari(k, "'%s' dis kapsamdaki bir degiskeni golgeliyor", ad)` ve `not_(onceki->k, "golgelenen bildirim burada")`. Fonksiyonları gölgelemek (bir yerel değişkene `printf` adını vermek) ayrı bir uyarı olabilir.

**3** – `ad_izi` ile aynı yerde (`D_AD` çözümlendiğinde) `s->kullanildi = true`. `kapsam_kapat`'ta her yerel sembol için bayrak hâlâ yanlışsa uyar. Parametreler için Clang `-Wunused-parameter`'ı ayrı tutuyor ve `-Wall`'a koymuyor: bir arayüze uyan (örneğin bir geri çağırma fonksiyonu) her fonksiyon, bütün parametrelerini kullanmak zorunda değil. C'de bunu susturmanın deyimi `(void)x;`, ve MiniC bunu destekliyor.

**4** – Fonksiyonun gövdesine girmeden önce bütün `var` bildirimlerini bulup fonksiyon kapsamına eklemek: bir ön geçiş. Sonra gövdeyi normal biçimde analiz etmek. Ön geçiş gerekiyor, çünkü bir kullanımı çözerken o adın **daha sonra** bildirilip bildirilmeyeceğini bilmek gerekiyor; tek geçişli analiz yalnızca o ana kadar görülenleri biliyor. C'nin "önce bildir" kuralı tek geçişli derleyiciler için tasarlanmıştı (1970'lerin bellek sınırları). Fonksiyonların prototip gerektirmesi de aynı nedenden.

</details>

---

## Kaynaklar

- Aho, Lam, Sethi ve Ullman, *Compilers* (2. baskı), Bölüm 2.7 ("Symbol Tables") ve 6.1.
- ISO/IEC 9899:2024, 6.2.1 ("Scopes of identifiers") ve 6.2.3 ("Name spaces of identifiers").
- Robert Nystrom, *Crafting Interpreters*, Bölüm 11 ("Resolving and Binding") ve 22 ("Local Variables").
- Keith D. Cooper ve Linda Torczon, *Engineering a Compiler* (2. baskı), Bölüm 5.5 ("Symbol Tables").

**Sıradaki ders:** Tip sistemleri kuramı. Tip yargıları, çıkarım kuralları notasyonu, ve tip güvenliği: ilerleme ve korunma.
