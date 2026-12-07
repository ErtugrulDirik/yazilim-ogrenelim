---
title: "17.4 Değerlendirme stratejileri"
description: "Bir terimde birden fazla redeks varken hangisini seçmeli: normal sıra ve uygulamalı sıra; zayıf indirgeme ile değer ile çağrı ve ad ile çağrı; paylaşımla ihtiyaç ile çağrı; aynı terimlerde beş stratejinin adım sayıları; ortamlı bir makineyle üç çağrı biçiminin C'de yazılışı; standartlaştırma teoremi, Church–Rosser teoremi ve normal biçimin tekliği; C makrolarının ad ile, fonksiyonların değer ile çağrı olması."
---

Ders 17.2'de β-indirgemeyi tanımladık ama bir terimde birden fazla redeks olduğunda hangisinin seçileceğini söylemedik. $(\lambda x.\, x\ x)\ ((\lambda y.\, y)\ z)$'de iki redeks var: dıştaki uygulama ve argümandaki $(\lambda y.\, y)\ z$. Hangisini önce indirgediğimiz üç şeyi etkiliyor: kaç adım süreceğini, sonuca hiç ulaşıp ulaşamayacağımızı ve (yan etkili dillerde) yan etkilerin sırasını. Bir programlama dilinin "değerlendirme stratejisi" bu seçimin adı. C, Java, Python **değer ile**, Haskell **ihtiyaç ile**, Algol 60 **ad ile** çağırıyor; bu ders hepsini aynı yorumlayıcıda yan yana çalıştırıyor.

---

## 1. Beş strateji

| Strateji | Hangi redeks | λ'nın içine girer mi | Nerede |
| --- | --- | --- | --- |
| Normal sıra | en soldaki en dıştaki | evet | matematik; normal biçimi bulmanın güvenli yolu |
| Uygulamalı sıra | en soldaki en içteki | evet | argümanları önce tamamen indirger |
| Değer ile çağrı (CBV) | argüman değer olunca dıştaki | hayır | C, Java, Python, JavaScript, OCaml |
| Ad ile çağrı (CBN) | dıştaki, argümana dokunmadan | hayır | Algol 60, C makroları, `&&`'nin sağ tarafı |
| İhtiyaç ile çağrı | CBN + her argüman en fazla bir kez | hayır | Haskell, Lean'in `Thunk`'ı, Scala'nın `lazy val`'i |

"λ'nın içine girmemek" (zayıf indirgeme) programlama dillerinin ortak özelliği: bir fonksiyonun gövdesi çağrılana kadar çalışmıyor. C'de `int f(int x) { return 1 / 0; }` tanımlamak program başlarken çökmeye yol açmıyor. Değer ile çağrıda **değer** bir λ'dır (sayılar, çiftler kodlamada zaten λ); argüman bir değere indirgenmeden β uygulanmıyor.

Ders 17.2'deki `adim` fonksiyonunun dört kolu ilk dört stratejiyi birebir yazıyor (normal, uygulamalı, `CBV`, `CBN`). Fark bir argümanın **kopyalanmasında** görünüyor:

```text
$ ./lc -s=cbv -iz -e "(\x. x x) ((\y. y) (\z. z))"
> (\x. x x) ((\y. y) (\z. z))
     0  (\x. x x) ((\y. y) (\z. z))
     1  (\x. x x) (\z. z)
     2  (\z. z) (\z. z)
     3  \z. z
-> \z. z
   cbv: 3 beta adimi
$ ./lc -s=cbn -iz -e "(\x. x x) ((\y. y) (\z. z))"
> (\x. x x) ((\y. y) (\z. z))
     0  (\x. x x) ((\y. y) (\z. z))
     1  (\y. y) (\z. z) ((\y. y) (\z. z))
     2  (\z. z) ((\y. y) (\z. z))
     3  (\y. y) (\z. z)
     4  \z. z
-> \z. z
   cbn: 4 beta adimi
```

Değer ile çağrı argümanı bir kez indirgedi, sonra kopyaladı. Ad ile çağrı argümanı indirgemeden iki yere kopyaladı ve aynı indirgemeyi (`(\y. y) (\z. z)` → `\z. z`) iki kez yaptı. Kullanılmayan bir argümanda tersi oluyor: değer ile çağrı boşuna çalışıyor, ad ile çağrı hiç dokunmuyor. En uç hali, argüman hiç bitmeyen bir hesapsa:

```text
$ ./lc -s=uygulamali -sinir=1000 church.lc -e "true id omega"
> true id omega
-> 1000 adim sonra sinir asildi (sonlanmiyor)
$ ./lc -s=normal church.lc -e "true id omega"
> true id omega
-> \x. x   [= id]
   normal: 2 beta adimi
```

`true id omega` = `id`; Ω hiç kullanılmıyor. Uygulamalı sıra Ω'yu önce indirgemeye çalışıp sonsuza dek takılıyor.

## 2. Ortamlı bir makine

Yerine koyarak indirgemek adımları göstermek için iyi ama gerçek yorumlayıcılar böyle çalışmıyor: her β'da terimin bir kopyası kuruluyor. Bunun yerine Ders 17.7'de ayrıntılı göreceğimiz **ortamlı değerlendirme** kullanılıyor: bir değişkenin değeri bir ortamda (değişken → değer listesi) tutuluyor, fonksiyonlar gövde + ortam çifti (kapanış) oluyor. Üç çağrı biçimi bu makinede tek bir farkla ayrılıyor: argümanın ne zaman hesaplandığı.

Bir argüman, hesaplanmamış bir **thunk** olarak saklanıyor: terim + ortamı. Değer ile çağrıda thunk kurulur kurulmaz zorlanıyor; ad ile çağrıda her kullanımda yeniden zorlanıyor; ihtiyaç ile çağrıda ilk kullanımda zorlanıp sonucu saklanıyor:

```c
/* ---- ortamli makine: deger/ad/ihtiyac ile cagri, okuma ile normal bicim (NbE) ---- */
typedef enum { M_DEGER, M_AD, M_IHTIYAC } Makine;
typedef struct Deger Deger;
typedef struct Ortam Ortam;
typedef struct Thunk { Terim *t; Ortam *o; Deger *v; } Thunk;          /* henuz hesaplanmamis arguman */
struct Ortam { const char *ad; Thunk *th; Ortam *once; };
struct Deger {
    int kapanis;                     /* 1: kapanis (\x. govde, ortam), 0: notr (bas x a1 ... an) */
    const char *ad; Terim *govde; Ortam *o;
    Thunk **arg; int n;
};
static Makine makine;
static long beta_sayisi, zorlama_sayisi, sinir = 100000;
static jmp_buf kacis;

static Deger *degerlendir(Terim *t, Ortam *o);
static Deger *zorla(Thunk *th) {
    if (th->v) return th->v;                          /* ihtiyac: daha once hesaplandi, paylas */
    zorlama_sayisi++;
    Deger *v = degerlendir(th->t, th->o);
    if (makine != M_AD) th->v = v;                    /* ad ile cagrida sonuc saklanmaz, her seferinde yeniden */
    return v;
}
static Thunk *thunk(Terim *t, Ortam *o) {
    Thunk *th = calloc(1, sizeof *th);
    th->t = t; th->o = o;
    if (makine == M_DEGER) zorla(th);                 /* deger ile cagri: arguman hemen hesaplanir */
    return th;
}
static Deger *uygula(Deger *f, Thunk *a) {
    if (f->kapanis) {
        if (++beta_sayisi > sinir) longjmp(kacis, 1);
        Ortam *o = malloc(sizeof *o);
        o->ad = f->ad; o->th = a; o->once = f->o;
        return degerlendir(f->govde, o);
    }
    Deger *v = malloc(sizeof *v);                     /* notr: argumani biriktir */
    *v = *f;
    v->arg = malloc((f->n + 1) * sizeof *v->arg);
    memcpy(v->arg, f->arg, f->n * sizeof *v->arg);
    v->arg[v->n++] = a;
    return v;
}
static Deger *degerlendir(Terim *t, Ortam *o) {
    switch (t->tur) {
    case DEG:
        for (; o; o = o->once) if (!strcmp(o->ad, t->ad)) return zorla(o->th);
        { Deger *v = calloc(1, sizeof *v); v->ad = t->ad; return v; }   /* serbest degisken: notr */
    case SOY: { Deger *v = calloc(1, sizeof *v); v->kapanis = 1; v->ad = t->ad; v->govde = t->g; v->o = o; return v; }
    default: {
        Deger *f = degerlendir(t->g, o);
        return uygula(f, thunk(t->a, o));
    }
    }
}
/* okuma: kapanisi taze bir degiskene uygulayip govdesini okur */
static const char *kullanilan[4096];
static int kullanilan_sayisi;
static const char *okuma_adi(const char *ad) {
    char tampon[64];
    snprintf(tampon, sizeof tampon, "%s", ad);
    for (int k = 1;; k++) {
        int var = 0;
        for (int i = 0; i < kullanilan_sayisi; i++) if (!strcmp(kullanilan[i], tampon)) var = 1;
        if (!var) return kopya(tampon);
        snprintf(tampon, sizeof tampon, "%s%d", ad, k);
    }
}
static Terim *oku(Deger *v) {
    if (v->kapanis) {
        const char *z = okuma_adi(v->ad);
        kullanilan[kullanilan_sayisi++] = z;
        Deger *n = calloc(1, sizeof *n); n->ad = z;
        Thunk *th = calloc(1, sizeof *th); th->v = n;
        Terim *g = oku(uygula(v, th));
        kullanilan_sayisi--;
        return soy(z, g);
    }
    Terim *t = deg(v->ad);
    for (int i = 0; i < v->n; i++) t = uyg(t, oku(zorla(v->arg[i])));
    return t;
}
static void serbestleri_ekle(const Terim *t, const Terim *kok) {
    if (t->tur == DEG) { if (serbest_mi(t->ad, kok)) kullanilan[kullanilan_sayisi++] = t->ad; return; }
    serbestleri_ekle(t->g, kok);
    if (t->tur == UYG) serbestleri_ekle(t->a, kok);
}
```

Üç strateji arasındaki farkın tamamı iki satır: `thunk`'taki `if (makine == M_DEGER) zorla(th);` ve `zorla`'daki `if (makine != M_AD) th->v = v;`. Makine zayıf değerlendiriyor (sonuç bir kapanış olabilir); `oku` (readback) bir kapanışı taze bir değişkene uygulayıp gövdesini okuyarak normal biçimi çıkarıyor. Bu tekniğin adı **değerlendirmeyle normalleştirme** (normalization by evaluation, NbE); Lean'in tip denetleyicisi iki terimin eşitliğine bakarken benzer bir yol izliyor.

Aynı terimler, beş strateji. "β" sütunları yerine koyma kipinde β adımlarını, makine kipinde kapanış uygulamalarını sayıyor (okuma sırasındaki uygulamalar dahil); ıraksayan durumlar 100 000 adım sınırına takılanlar:

| Terim | normal | uygulamalı | değer ile | ad ile | ihtiyaç ile |
| --- | --- | --- | --- | --- | --- |
| `true id omega` | 2 | ıraksar | ıraksar | 3 | 3 |
| `(\x. 0) (mul 3 3)` | 1 | 10 | 5 | 3 | 3 |
| `(\x. add x x) (mul 3 3)` | 25 | 16 | 21 | 27 | 21 |
| `sub 5 2` | 106 | 109 | 146 | 108 | 108 |
| `fact 3` (Y ile) | 1525 | ıraksar | ıraksar | 1527 | 179 |
| `fact 4` (Y ile) | 10384 | ıraksar | ıraksar | 10386 | 386 |

Okunacak üç şey:

- **Ad ile çağrı normal sırayla neredeyse aynı** (1525'e karşı 1527): ikisi de argümanları kopyalıyor; fark yalnızca makinenin okuma adımlarından. Ad ile çağrının normal biçime kadar sürdürülmesi zaten normal sıranın tanımı.
- **İhtiyaç ile çağrı her zaman ad ile çağrı kadar ya da daha az**: aynı thunk'ı yalnızca bir kez hesaplıyor. `fact 4`'te `n` ve `pred n` gibi argümanlar defalarca kullanıldığı için fark yaklaşık 27 kat.
- **Değer ile çağrı bazen en iyisi, bazen hiç bitmiyor.** `sub 5 2`'de ad ile çağrıdan bile pahalı: `pred`'in içindeki çiftin iki bileşenini de her adımda gereksiz yere hesaplıyor. Y ile tanımlanan `fact`'te ise Ders 17.3'te gördüğümüz gibi ıraksıyor.

İhtiyaç ile çağrı kâğıt üzerinde her bakımdan en iyisi gibi görünüyor ama bedeli başka yerde: her argüman için bir thunk ayırmak, zorlarken bir dallanma, ve en önemlisi yan etkilerin ne zaman olacağının öngörülememesi. Haskell bu yüzden yan etkileri tipe hapsediyor (Ders 17.18'deki monad).

## 3. Church–Rosser ve standartlaştırma

Stratejiler farklı yollardan gidiyor; aynı yere varıyorlar mı? İki teorem cevap veriyor.

**Church–Rosser teoremi (birleşme, confluence).** Bir *t* terimi iki farklı yoldan $t \to^* a$ ve $t \to^* b$ indirgeniyorsa, $a \to^* c$ ve $b \to^* c$ olan bir *c* vardır.

```text
          t
        ↙   ↘
       a     b
        ↘   ↙
          c
```

Sonuç: **normal biçim, varsa, tektir** (α-eşitliğe kadar). İki farklı normal biçime ulaşsaydık, ikisi de daha fazla indirgenemediği için *c* ikisine birden eşit olurdu. Yukarıdaki tabloda sonlanan her hücre gerçekten aynı terimi verdi:

```text
$ ./lc -s=uygulamali church.lc -e "sub 5 2"
> sub 5 2
-> \f x. f (f (f x))   [= 3]
   uygulamali: 109 beta adimi, 5 alfa-donusumu
$ ./lc -m=ihtiyac church.lc -e "sub 5 2"
> sub 5 2
-> \f x. f (f (f x))   [= 3]
   ihtiyac ile cagri: 108 beta, 85 arguman hesabi
```

Teoremin ispatı göründüğünden zor: tek adımlık β birleşmiyor. *t*'de bir argüman kopyalanınca, öteki yolda o argümanın içindeki bir redeks artık iki yerde duruyor ve bir adımda kapatılamıyor. Tait ve Martin-Löf'ün çözümü **paralel indirgeme** tanımlamak: aynı anda istenen kadar redeksi birden indiren bir ilişki ($\Rightarrow$). Bu ilişki **elmas özelliğine** sahip: $t \Rightarrow a$ ve $t \Rightarrow b$ ise $a \Rightarrow c$ ve $b \Rightarrow c$ olan bir *c* var (her iki taraftaki redeksler kapatılarak). Paralel indirgemenin tekrarı β'nın tekrarıyla aynı ilişki olduğu için elmas $\to^*$'a taşınıyor. Takahashi'nin sürümü daha da kısa: her terim için "bütün redeksleri bir kerede indir" diye tanımlanan $t^*$ terimi, *t*'den paralel olarak ulaşılan her terimin paralel olarak ulaşabildiği ortak nokta.

**Standartlaştırma teoremi.** Bir terimin normal biçimi varsa, normal sıra onu bulur. Normal sıra bu yüzden "güvenli" strateji: hiçbir zaman gereksiz yere ıraksamıyor. Değer ile çağrının ıraksadığı her durum (`true id omega`, Y ile `fact`) normal biçimi olan, ama yanlış sırayla gidildiğinde bulunamayan bir terim.

Ders 17.11'deki **basit tipli** lambda calculus'ta daha güçlü bir şey doğru: her terim normal biçime ulaşır, hangi strateji seçilirse seçilsin (güçlü normalleşme). Ω ve Y'nin tipi olmadığı için tipli dilde yazılamıyorlar; bedeli de Turing-tamlığın kaybı.

## 4. C'de ad ile çağrı: makrolar

C fonksiyonları değer ile çağırıyor: argüman, fonksiyona girmeden önce bir kez hesaplanıyor. Ön işlemci makroları ise argümanın **metnini** gövdeye kopyalıyor: ad ile çağrının ta kendisi.

```c
/* makro.c: C makrosu ad ile cagri gibi davranir, fonksiyon deger ile (Ders 17.4). */
#include <stdio.h>
static int cagri = 0;
static int pahali(void) { cagri++; return 7; }
#define KARE_M(x) ((x) * (x))                  /* argumanin metni iki yere kopyalanir */
static inline int kare_f(int x) { return x * x; }   /* arguman bir kez hesaplanir */
#define SIFIR_M(x) 0
int main(void) {
    int a = KARE_M(pahali());
    printf("makro:    %d, pahali() %d kez cagrildi\n", a, cagri);
    cagri = 0;
    int b = kare_f(pahali());
    printf("fonksiyon: %d, pahali() %d kez cagrildi\n", b, cagri);
    cagri = 0;
    int c = SIFIR_M(pahali());
    printf("kullanilmayan arguman (makro): %d, pahali() %d kez cagrildi\n", c, cagri);
    return 0;
}
```

```text
$ ./makro
makro:    49, pahali() 2 kez cagrildi
fonksiyon: 49, pahali() 1 kez cagrildi
kullanilmayan arguman (makro): 0, pahali() 0 kez cagrildi
```

Makro `pahali()`'yı iki kez çağırdı, fonksiyon bir kez; argümanını kullanmayan makro hiç çağırmadı. Yan etkisi olan bir argümanda (`KARE_M(i++)`) bu, Ders 17.1'deki tanımsız davranışa dönüşüyor. Makronun gövdesindeki adların çağıranın değişkenlerini yakalaması da Ders 17.2'deki yakalama sorunu; makrolar ad ile çağrının iki tuzağını da taşıyor.

C'de ad ile çağrının bilerek kullanıldığı yerler de var: `a && b`, `a || b` ve `c ? x : y`'de sağ taraf ancak gerekirse hesaplanıyor. Bu yüzden `p != NULL && p->x > 0` güvenli; `&&` bir fonksiyon olsaydı `p->x` her zaman hesaplanırdı.

---

## Alıştırmalar

**1** – `(\x y. y) ((\z. z z) (\z. z z)) (\w. w)` terimi hangi stratejilerde sonlanır? Önce düşün, sonra `lc` ile beşini de dene.

**2** – Değer ile çağrının ihtiyaç ile çağrıdan **daha az** adım attığı bir terim kurabilir misin? Ya ad ile çağrının ihtiyaç ile çağrıdan daha az adım attığı?

**3** – Church–Rosser teoremi Ω için ne söyler? Normal biçimi olmayan bir terimde iki farklı yolun "birleşmesi" ne demektir?

**4** – `#define MAX(a, b) ((a) > (b) ? (a) : (b))` makrosu `MAX(i++, j)` çağrısında `i`'yi kaç kez artırabilir? Aynı işi değer ile çağrıyla yapan bir `static inline` fonksiyon yaz.

<details>
<summary>Cevaplar</summary>

**1** – Normal sıra, ad ile ve ihtiyaç ile çağrı sonlanır (`\w. w`): ilk argüman hiç kullanılmıyor. Uygulamalı sıra ve değer ile çağrı Ω'yu hesaplamaya çalışıp takılır.

**2** – Bu makinede kuramazsın: ihtiyaç ile çağrı her argümanı en fazla bir kez, yalnızca gerekirse hesaplıyor, değer ile çağrı her argümanı tam bir kez hesaplıyor; yani ihtiyaç ile çağrının yaptığı iş değer ile çağrınınkinin bir alt kümesi. Gerçek makinede ise thunk kurmanın ve kontrol etmenin maliyeti yüzünden değer ile çağrı pratikte sık sık daha hızlı. Ad ile çağrı da ihtiyaç ile çağrıdan daha az β atamaz (aynı yolu izliyor, yalnızca tekrar ediyor); argümanlarını en fazla bir kez kullanan terimlerde ikisi eşit.

**3** – Ω'dan çıkan tek yol Ω → Ω → ...; iki "yol" aynı, birleşme önemsiz biçimde sağlanıyor. Teorem normal biçimin varlığını iddia etmiyor; yalnızca "iki indirgeme dizisi her zaman yeniden buluşabilir" diyor. Normal biçimi olmayan bir terimde bu, hiçbir yolun ötekinden "daha ileri" bir sonuca kilitlenmediği anlamına geliyor.

**4** – `i++` metni iki yerde geçiyor: karşılaştırmada her zaman, sonuçta yalnızca `i++` büyükse. Yani bir ya da iki kez (ve ikinci okuma sıralama noktasından sonra olduğu için tanımsız değil ama şaşırtıcı). `static inline int max_i(int a, int b) { return a > b ? a : b; }` argümanları bir kez hesaplar.

</details>

---

## Kaynaklar

- Gordon D. Plotkin, "Call-by-Name, Call-by-Value and the λ-Calculus", *Theoretical Computer Science* 1(2), 1975.
- Masako Takahashi, "Parallel Reductions in λ-Calculus", *Information and Computation* 118(1), 1995.
- Henk Barendregt, *The Lambda Calculus: Its Syntax and Semantics*, North-Holland, 1984, Bölüm 3 (Church–Rosser) ve 13.2 (standartlaştırma).
- Zena M. Ariola, Matthias Felleisen, John Maraist, Martin Odersky ve Philip Wadler, "A Call-by-Need Lambda Calculus", *POPL* 1995.
- Andreas Abel, "Normalization by Evaluation: Dependent Types and Impredicativity", habilitasyon tezi, 2013, Bölüm 1.
- Peter Naur (ed.), "Revised Report on the Algorithmic Language ALGOL 60", 1963, §4.7.3 (ad ile çağrı).

**Sıradaki ders:** Kombinatör mantığı. Değişkenleri tamamen ortadan kaldırmak: S, K ve I; lambda terimlerini kombinatörlere çeviren parantez soyutlaması, çevirinin boyut patlaması ve Turner'ın B, C iyileştirmesi. İlk "kod üretici" örneğimiz.
