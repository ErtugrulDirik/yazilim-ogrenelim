---
title: "13.2 C'de kalıtım ve çok biçimlilik"
description: "Kalıtımı struct gömme ile, çok biçimliliği elle yazılmış bir fonksiyon pointer tablosu (vtable) ile kurmak: Shape → Circle/Rect → Square hiyerarşisi; her nesnenin ilk alanı olan vptr; ilk üye kuralı sayesinde güvenli yukarı dönüşüm, offsetof ile aşağı dönüşüm (container_of); türetilmiş tipin temel fonksiyonları miras alıp birini ezmesi ve 'super' çağrısı; bellek düzeninin offsetof ile ölçülmesi; sanal çağrının arm64'te üç, x86-64'te iki komuta inmesi; switch ile karşılaştırma ve ifade problemi."
---

Ders 13.1'de tek bir tipin nesnesini kurduk. OOP'nin ikinci yarısı **birden çok tipi aynı arayüz arkasında** kullanabilmek: bir şekil listesi gez, her birinin alanını sor, ve hangisinin daire hangisinin dikdörtgen olduğunu **bilmeden** doğru cevabı al. Buna **çok biçimlilik** (polymorphism) deniyor. Onu mümkün kılan yapı da **kalıtım** (inheritance): türetilmiş tip, temel tipin bütün durumunu ve arayüzünü içeriyor, üstüne kendininkini ekliyor.

C'de ikisi için de dil desteği yok. Ama iki kural yeterli: **struct gömme** ve **fonksiyon pointer'ları** (Ders 4.11). Bu derste yazacağımız kod, Ders 13.10'da C++ derleyicisinin `virtual` için ürettiği kodla neredeyse aynı çıkacak.

---

## 1. Temel tip ve tablosu

```c
/* sekil.h: temel "sinif" Shape ve onun sanal fonksiyon tablosu */
#ifndef SEKIL_H
#define SEKIL_H
#include <stddef.h>

typedef struct Shape Shape;

typedef struct {
    const char *ad;                          /* tip adi: basit bir RTTI */
    double (*alan)(const Shape *);
    double (*cevre)(const Shape *);
    void   (*yaz)(const Shape *);
    void   (*sil)(Shape *);                  /* sanal yikici */
} ShapeVtable;

struct Shape {
    const ShapeVtable *vt;                   /* her nesnenin ilk alani: vptr */
    double x, y;                             /* butun sekillerin ortak durumu */
};

/* "sanal cagri": nesnenin tablosundan fonksiyonu al ve cagir */
static inline double shape_alan(const Shape *s)  { return s->vt->alan(s); }
static inline double shape_cevre(const Shape *s) { return s->vt->cevre(s); }
static inline void   shape_yaz(const Shape *s)   { s->vt->yaz(s); }
static inline void   shape_sil(Shape *s)         { if (s) s->vt->sil(s); }

void shape_baslat(Shape *s, const ShapeVtable *vt, double x, double y);
void shape_yaz_temel(const Shape *s);        /* turetilmisler "super" olarak cagirabilir */

/* turetilmis tipler */
typedef struct { Shape temel; double r; } Circle;
typedef struct { Shape temel; double w, h; } Rect;
typedef struct { Rect temel; } Square;      /* Rect'ten turuyor */

Shape *circle_yeni(double x, double y, double r);
Shape *rect_yeni(double x, double y, double w, double h);
Shape *square_yeni(double x, double y, double a);

/* icteki uyeden disaridaki struct'a: container_of */
#define ALT_TIP(ptr, tip, uye) ((tip *)((char *)(ptr) - offsetof(tip, uye)))
#endif
```

Üç parça var:

- **`ShapeVtable`**: bir tipin davranışı. Her fonksiyon pointer'ı bir **sanal fonksiyon**. Tablo **tip başına bir tane** ve `const`: bütün daireler aynı tabloyu paylaşıyor.
- **`vt` alanı**: her nesnenin ilk alanı, nesnenin kendi tipinin tablosunu gösteriyor. C++'ta adı **vptr**.
- **`shape_alan` ve arkadaşları**: arayüz. "Bu nesnenin tablosundaki `alan`'ı bul ve nesneyle çağır." Çağıran tipi hiç bilmiyor.

Türetilmiş tipler temeli **ilk üye** olarak gömüyor: `Circle`'ın başında tam bir `Shape` var. C standardı (C11 §6.7.2.1/15) şunu garanti ediyor: bir struct'ın adresi, ilk üyesinin adresiyle aynı ve bir pointer ikisi arasında dönüştürülebilir. Bu kural kalıtımın bütün mekanizması.

---

## 2. Türetilmiş tipler

```c
#include <stdio.h>
#include <stdlib.h>
#include "sekil.h"

void shape_baslat(Shape *s, const ShapeVtable *vt, double x, double y) {
    s->vt = vt; s->x = x; s->y = y;
}
void shape_yaz_temel(const Shape *s) {
    printf("%s @ (%g, %g)", s->vt->ad, s->x, s->y);
}

/* ---- Circle ---- */
static double c_alan(const Shape *s)  { const Circle *c = (const Circle *)s; return 3.14159265358979 * c->r * c->r; }
static double c_cevre(const Shape *s) { const Circle *c = (const Circle *)s; return 2 * 3.14159265358979 * c->r; }
static void   c_yaz(const Shape *s)   { shape_yaz_temel(s); printf(" r=%g", ((const Circle *)s)->r); }
static void   c_sil(Shape *s)         { free(s); }
static const ShapeVtable CIRCLE_VT = { "Circle", c_alan, c_cevre, c_yaz, c_sil };

Shape *circle_yeni(double x, double y, double r) {
    Circle *c = malloc(sizeof *c);
    if (!c) return NULL;
    shape_baslat(&c->temel, &CIRCLE_VT, x, y);   /* once temel kurulur */
    c->r = r;                                    /* sonra kendi alanlari */
    return &c->temel;                            /* yukari donusum: Circle* -> Shape* */
}

/* ---- Rect ---- */
static double r_alan(const Shape *s)  { const Rect *r = (const Rect *)s; return r->w * r->h; }
static double r_cevre(const Shape *s) { const Rect *r = (const Rect *)s; return 2 * (r->w + r->h); }
static void   r_yaz(const Shape *s)   { const Rect *r = (const Rect *)s; shape_yaz_temel(s); printf(" %gx%g", r->w, r->h); }
static void   r_sil(Shape *s)         { free(s); }
static const ShapeVtable RECT_VT = { "Rect", r_alan, r_cevre, r_yaz, r_sil };

static void rect_baslat(Rect *r, const ShapeVtable *vt, double x, double y, double w, double h) {
    shape_baslat(&r->temel, vt, x, y);
    r->w = w; r->h = h;
}
Shape *rect_yeni(double x, double y, double w, double h) {
    Rect *r = malloc(sizeof *r);
    if (!r) return NULL;
    rect_baslat(r, &RECT_VT, x, y, w, h);
    return &r->temel;
}

/* ---- Square: Rect'in alan/cevre/sil'ini miras aliyor, yaz'i eziyor ---- */
static void sq_yaz(const Shape *s) { shape_yaz_temel(s); printf(" a=%g", ((const Rect *)s)->w); }
static const ShapeVtable SQUARE_VT = { "Square", r_alan, r_cevre, sq_yaz, r_sil };

Shape *square_yeni(double x, double y, double a) {
    Square *q = malloc(sizeof *q);
    if (!q) return NULL;
    rect_baslat(&q->temel, &SQUARE_VT, x, y, a, a);
    return &q->temel.temel;
}
```

Dikkat edilecek yerler:

- **Kurulum sırası.** `circle_yeni` önce temeli (`shape_baslat`), sonra kendi alanını kuruyor. C++'ta da sıra bu: temel sınıfın kurucusu, türetilmişinkinden önce çalışıyor (Ders 13.9).
- **`rect_baslat` tabloyu parametre alıyor.** `Square`, Rect'in başlatıcısını kullanıyor ama **kendi** tablosunu veriyor. Rect'in kurucusu tabloyu sabit `&RECT_VT` olarak yazsaydı, `Square` bir `Rect` gibi davranırdı.
- **Miras ve ezme.** `SQUARE_VT`'de `alan`, `cevre` ve `sil` Rect'inkiler (**miras**), `yaz` yeni (**ezme**, override). Bir kare için ayrı alan formülü yazmamız gerekmiyor.
- **"super" çağrısı.** `c_yaz` ve `sq_yaz`, temelin `shape_yaz_temel`'ini **doğrudan** çağırıyor, tablodan geçmeden. C++'ta `Shape::yaz()` diye yazılan nitelikli çağrı da sanal değil, doğrudan bir çağrı.
- **Aşağı dönüşüm.** `c_alan` aldığı `Shape *`'ı `Circle *`'a çeviriyor. Bu ancak `s` gerçekten bir daireyse doğru, ama bu fonksiyon yalnızca `CIRCLE_VT` üzerinden çağrılabildiği için öyle. Tablo tipi garanti ediyor.

---

## 3. Kullanım

```c
#include <stdio.h>
#include <stddef.h>
#include "sekil.h"

static double toplam_alan(Shape *const *s, int n) {   /* hicbir turetilmis tipi bilmiyor */
    double t = 0;
    for (int i = 0; i < n; i++) t += shape_alan(s[i]);
    return t;
}

int main(void) {
    Shape *s[] = { circle_yeni(0, 0, 1), rect_yeni(2, 0, 3, 4), square_yeni(-1, 5, 2) };
    int n = 3;
    for (int i = 0; i < n; i++) {
        shape_yaz(s[i]);
        printf("  alan=%.4f cevre=%.4f\n", shape_alan(s[i]), shape_cevre(s[i]));
    }
    printf("toplam alan = %.4f\n", toplam_alan(s, n));

    printf("\nbellek duzeni:\n");
    printf("  Shape : %2zu bayt  vt@%zu x@%zu y@%zu\n", sizeof(Shape), offsetof(Shape, vt), offsetof(Shape, x), offsetof(Shape, y));
    printf("  Circle: %2zu bayt  temel@%zu r@%zu\n", sizeof(Circle), offsetof(Circle, temel), offsetof(Circle, r));
    printf("  Rect  : %2zu bayt  temel@%zu w@%zu h@%zu\n", sizeof(Rect), offsetof(Rect, temel), offsetof(Rect, w), offsetof(Rect, h));
    printf("  Square: %2zu bayt\n", sizeof(Square));

    Circle *c = ALT_TIP(s[0], Circle, temel);     /* asagi donusum */
    printf("\ns[0] = %p, Circle* = %p, r = %g\n", (void *)s[0], (void *)c, c->r);
    printf("s[1]->vt = %p, s[2]->vt = %p, s[1]->vt->alan == s[2]->vt->alan: %d\n",
           (void *)s[1]->vt, (void *)s[2]->vt, s[1]->vt->alan == s[2]->vt->alan);

    for (int i = 0; i < n; i++) shape_sil(s[i]);
    return 0;
}
```

```
$ clang -std=c11 -Wall -Wextra -O2 sekil.c demo.c -o demo && ./demo
Circle @ (0, 0) r=1  alan=3.1416 cevre=6.2832
Rect @ (2, 0) 3x4  alan=12.0000 cevre=14.0000
Square @ (-1, 5) a=2  alan=4.0000 cevre=8.0000
toplam alan = 19.1416

bellek duzeni:
  Shape : 24 bayt  vt@0 x@8 y@16
  Circle: 32 bayt  temel@0 r@24
  Rect  : 40 bayt  temel@0 w@24 h@32
  Square: 40 bayt

s[0] = 0x937000980, Circle* = 0x937000980, r = 1
s[1]->vt = 0x100f14028, s[2]->vt = 0x100f14050, s[1]->vt->alan == s[2]->vt->alan: 1
```

`toplam_alan` üç tipten hiçbirini bilmiyor, ve yarın bir `Triangle` eklesek **yeniden derlenmesi bile gerekmez**. Çok biçimliliğin kazancı bu: yeni bir tip, eski kodu değiştirmeden sisteme giriyor.

Bellek düzeni, kalıtımın ne demek olduğunu gösteriyor:

```
Circle (32 bayt)          Rect (40 bayt)             Square (40 bayt)
+--------+ 0              +--------+ 0               +--------+ 0
| vt     | --> CIRCLE_VT  | vt     | --> RECT_VT     | vt     | --> SQUARE_VT
| x      | 8              | x      | 8               | x      | 8
| y      | 16             | y      | 16              | y      | 16
+--------+                +--------+                 +--------+
| r      | 24             | w      | 24              | w      | 24
+--------+                | h      | 32              | h      | 32
                          +--------+                 +--------+
```

Her türetilmiş nesnenin **ilk 24 baytı tam bir `Shape`**. Bir `Shape *` ile bakan kod, nesnenin geri kalanından habersiz o 24 baytı okuyor. `Square`, `Rect`'e hiç alan eklemediği için onunla aynı boyutta. İki tipi ayıran tek şey `vt`'nin gösterdiği tablo.

`ALT_TIP` (Linux çekirdeğindeki adıyla `container_of`), temel ilk üye olmasa da çalışıyor: üyenin adresinden onun struct içindeki konumunu (`offsetof`) çıkarıp dıştaki struct'ın başına dönüyor. Burada `temel` 0. baytta olduğu için iki adres aynı çıktı. Ders 8.23'teki intrusive listelerin bağlantı düğümü, struct'ın ortasında da olabiliyordu. Ders 13.12'de çoklu kalıtımda C++'ın tam olarak bu hesabı **sıfırdan farklı** bir uzaklıkla yaptığını göreceğiz.

Son satır mirası gösteriyor: Rect ve Square'in tabloları farklı adreslerde, ama `alan` girişleri **aynı fonksiyonu** gösteriyor.

---

## 4. Sanal çağrının maliyeti

`shape_alan`, bir pointer takibinden ibaret. Derleyici ne üretiyor?

```c
#include "sekil.h"
double bir_alan(const Shape *s) { return shape_alan(s); }
```

```
$ clang -std=c11 -O2 -S cagri.c -o -                          # arm64
_bir_alan:
	ldr	x8, [x0]            ; x8 = s->vt
	ldr	x1, [x8, #8]        ; x1 = vt->alan   (tablonun 8. baytı: ad'dan sonra)
	br	x1                  ; oraya atla

$ clang -std=c11 -O2 --target=x86_64-linux-gnu -S cagri.c -o -   # x86-64
bir_alan:
	movq	(%rdi), %rax                # rax = s->vt
	jmpq	*8(%rax)                    # TAILCALL: vt->alan'a atla
```

İki bellek okuması ve **dolaylı** bir atlama. Sanal çağrının bütün maliyeti bu, artı iki gizli bedel:

1. **Satır içine alma yok.** Derleyici hangi fonksiyonun çağrılacağını bilmediği için `c_alan`'ın gövdesini çağrı yerine koyamıyor. `r * r` gibi küçük bir hesap için bu, asıl işten pahalı bir çağrı demek.
2. **Dal tahmini.** Dolaylı atlamanın hedefini işlemci tahmin etmek zorunda (Ders 7.22). Hedef her seferinde değişiyorsa tahmin tutmuyor.

Aynı işi tablo yerine bir etiket ve `switch` ile yapan sürümle karşılaştıralım:

```c
/* olcum.c: vtable cagrisi ile switch'i karsilastir. Ayni veri, iki temsil. */
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include "sekil.h"

typedef enum { DAIRE, DIKDORTGEN } Tur;
typedef struct { Tur t; double a, b; } Etiketli;           /* etiketli birlesim benzeri */

static double e_alan(const Etiketli *e) {
    switch (e->t) {
    case DAIRE:      return 3.14159265358979 * e->a * e->a;
    case DIKDORTGEN: return e->a * e->b;
    }
    return 0;
}
static double sn(void) { struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec + t.tv_nsec * 1e-9; }

int main(int argc, char **argv) {
    int N = 1 << 20, TUR = 50;
    int karisik = argc > 1;                    /* arguman varsa tipler rastgele sirada */
    Shape **s = malloc(N * sizeof *s);
    Etiketli *e = malloc(N * sizeof *e);
    srand(1);
    for (int i = 0; i < N; i++) {
        int daire = karisik ? rand() % 2 : i < N / 2;
        s[i] = daire ? circle_yeni(0, 0, 1 + i % 7) : rect_yeni(0, 0, 1 + i % 5, 2);
        e[i] = daire ? (Etiketli){ DAIRE, 1 + i % 7, 0 } : (Etiketli){ DIKDORTGEN, 1 + i % 5, 2 };
    }
    double t0 = sn(), a = 0;
    for (int k = 0; k < TUR; k++) for (int i = 0; i < N; i++) a += shape_alan(s[i]);
    double t1 = sn(), b = 0;
    for (int k = 0; k < TUR; k++) for (int i = 0; i < N; i++) b += e_alan(&e[i]);
    double t2 = sn();
    printf("%s: vtable %.2f ns/nesne, switch %.2f ns/nesne (toplamlar esit: %d)\n",
           karisik ? "karisik sira" : "sirali     ",
           (t1 - t0) * 1e9 / ((double)N * TUR), (t2 - t1) * 1e9 / ((double)N * TUR), a == b);
    return 0;
}
```

```
$ clang -std=c11 -O2 sekil.c olcum.c -o olcum && ./olcum && ./olcum x
sirali     : vtable 1.16 ns/nesne, switch 0.90 ns/nesne (toplamlar esit: 1)
karisik sira: vtable 4.61 ns/nesne, switch 3.10 ns/nesne (toplamlar esit: 1)
```

(Apple M2.) İki gözlem:

- **Tipler sıralıyken** (önce bütün daireler, sonra bütün dikdörtgenler) dal tahmini neredeyse hep tutuyor ve iki yöntem de 1 ns civarında.
- **Karışık sırada** ikisi de 3–4 kat yavaşlıyor: hedef rastgele değiştiği için tahminlerin yaklaşık yarısı tutmuyor. Dolaylı atlama da koşullu dal da aynı sorunu yaşıyor.

Bu ölçüm iki şeyi birden karşılaştırıyor ve dürüst olmak için ayırmak lazım: `switch` sürümü nesneleri **bitişik bir dizide** tutuyor, vtable sürümü ise her nesneyi ayrı `malloc` ile heap'e dağıtıyor ve bir pointer dizisinden okuyor. Farkın bir kısmı çağrı biçiminden değil, bu bellek düzeninden geliyor (Ders 11.16). Alıştırma 3 ikisini ayırıyor.

---

## 5. Hangisi: tablo mu, switch mi?

İki temsil, iki farklı yönde genişlemeyi kolaylaştırıyor:

| | yeni **tip** eklemek | yeni **işlem** eklemek |
| --- | --- | --- |
| vtable | kolay: yeni bir tablo ve fonksiyonlar, eski kod değişmez | zor: her tipin tablosuna yeni bir giriş |
| switch | zor: her `switch`'e yeni bir `case` | kolay: yeni bir fonksiyon, içinde bir `switch` |

Buna **ifade problemi** (expression problem, Wadler 1998) deniyor: iki yönde birden kolay genişleme, ikisinden birinde de tip güvenliğini kaybetmeden, sıradan araçlarla mümkün değil.

Bir derleyicide bu seçim her yerde karşına çıkacak. AST düğüm tipleri (sayı, değişken, toplama, çağrı...) neredeyse hiç değişmiyor, ama düğümler üzerindeki işlemler (yazdırma, tip denetimi, sabit katlama, kod üretme...) sürekli artıyor. Bu yüzden derleyiciler çoğunlukla ikinci satırı seçiyor. Ders 12.11'deki ifade ağacımız da `switch (e->t)` ile çalışıyordu. Ders 13.17'deki **Visitor** kalıbı, nesne yönelimli bir dilde "yeni işlem eklemeyi kolay" tarafa geçmenin yolu. Ders 13.26'daki `std::variant` da aynı tarafın modern C++ hali.

---

## Alıştırmalar

**1** – `Triangle` ekle (üç köşe; alan için Heron ya da çapraz çarpım). `demo.c`'deki `toplam_alan`'a dokunmadan çalıştığını göster. Hangi dosyalar yeniden derlenmek zorunda?

**2** – Tabloya `Shape *(*kopya)(const Shape *)` ekle ("sanal kurucu"). Square'in kopyası neden Rect'in `kopya`'sını miras alamaz? Bu, C++'ta neden "sanal kurucu" olmadığını ve `clone()` kalıbının neden var olduğunu nasıl açıklıyor?

**3** – Ölçümdeki iki etkiyi ayır: `Circle` ve `Rect` nesnelerini tek bir `malloc` ile ayrılan bitişik bir havuzdan al (Ders 8.21'deki arena), ve `Etiketli` sürümünü de bir pointer dizisinden okut. Dört ölçümü tabloya dök: hangi etki daha büyük?

**4** – Tabloyu nesnenin **içine** koy: `struct Shape { double (*alan)(const Shape *); ... }`. Nesne başına bellek ne olur? Hangi durumda bu daha hızlı olabilir? (İpucu: kaç bellek okuması?)

**5** – `c_alan` içindeki `(const Circle *)s` dönüşümü, birisi `CIRCLE_VT`'yi bir `Rect` nesnesine yazarsa ne yapar? Bu hatayı çalışma anında yakalayan bir `shape_gercekten_mi(const Shape *, const ShapeVtable *)` yaz. Square bir Rect midir? Yalnız tablo adresini karşılaştıran sürüm buna ne cevap verir?

<details>
<summary>Cevaplar</summary>

**1** – `sekil.h`'ye `Triangle` tipi ve `triangle_yeni` bildirimi, `sekil.c`'ye fonksiyonlar ve tablo. `demo.c` yalnızca `triangle_yeni`'yi çağırmak için değişiyor. `toplam_alan` başka bir dosyada olsaydı ne değişir ne yeniden derlenirdi: o dosyanın ihtiyaç duyduğu tek şey `Shape` ve `ShapeVtable`'ın düzeni.

**2** – `kopya`, **yeni** bir nesne ayırmak zorunda, ve kaç bayt ayıracağını ve hangi tabloyu koyacağını yalnızca nesnenin gerçek tipi biliyor. Rect'in `kopya`'sı `sizeof(Rect)` ayırıp `RECT_VT` koyar: bir kareyi kopyalayınca bir dikdörtgen elde edersin (Ders 13.9'daki "dilimleme" sorununun bir benzeri). Bu yüzden her somut tipin kendi `kopya`'sını yazması gerekiyor. C++'ta kurucular sanal olamaz, çünkü kurucu çağrılırken nesnenin tipi **henüz belli olan** şeydir: sen seçiyorsun. Var olan bir nesneden onun tipinde yenisini üretmek için sanal bir `clone()` metodu yazılıyor.

**3** – Ölçüm senin. Beklenti: bitişik havuz vtable sürümünü belirgin biçimde hızlandırır (önbellek ve önceden getirme), pointer dizisi de switch sürümünü yavaşlatır. Karışık sıradaki büyük yavaşlamanın çoğu ise ikisinde de dal tahmininden geliyor.

**4** – Her nesne, tablo yerine bütün fonksiyon pointer'larını taşır: dört fonksiyon için +32 bayt (`vt` alanının 8 baytı yerine). Kazanç bir bellek okuması: `s->alan` doğrudan nesnede. Nesne zaten önbellekteyse bir okuma tasarrufu, ama nesneler büyüdüğü için önbelleğe daha az sığıyor. Az nesneli, tek ya da iki fonksiyonlu durumlarda (Ders 4.11'deki `qsort`'un karşılaştırıcısı gibi geri çağırmalar) bu biçim yaygın.

**5** – Tanımsız davranış: `c_alan` bir dikdörtgenin 24. baytını (`w`) yarıçap olarak okur ve sessizce yanlış sonuç verir. `shape_gercekten_mi(s, vt)` için tabloya bir `const ShapeVtable *ust` alanı ekle (Square'inki `&RECT_VT`, Rect'inki `NULL`) ve `s->vt`'den yukarı doğru zinciri yürü. Square bir Rect'tir; yalnız `s->vt == &RECT_VT` diye bakan sürüm "hayır" der. Ders 13.13'teki `dynamic_cast` bu zinciri C++ için yürüyor.

</details>

---

## Kaynaklar

- Axel-Tobias Schreiner, *Object-Oriented Programming with ANSI-C*, Bölüm 4–6 (kalıtım, sınıf tanımlayıcıları, sanal fonksiyonlar).
- Stanley B. Lippman, *Inside the C++ Object Model*, Bölüm 1 ("Object Lessons": C struct'tan C++ nesnesine).
- ISO/IEC 9899:2011 (C11), §6.7.2.1/15 (struct'ın ilk üyesi ve adres eşitliği), §7.19 (`offsetof`).
- Linux çekirdeği, `include/linux/container_of.h` ve `include/linux/fs.h`'deki `struct file_operations` (gerçek hayattan bir vtable).
- Philip Wadler, "The Expression Problem", Java-genericity e-posta listesi, 12 Kasım 1998.

**Sıradaki ders:** C'den C++'a. `g++` ve `clang++`'ın C'den farkları, referanslar, `nullptr`, isim alanları, fonksiyon aşırı yükleme ve bunu mümkün kılan isim bozma (name mangling).
