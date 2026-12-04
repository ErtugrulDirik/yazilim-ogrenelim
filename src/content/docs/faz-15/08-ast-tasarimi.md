---
title: "15.8 AST tasarımı"
description: "Ayrıştırıcının çıktısı: somut ayrıştırma ağacından soyut sözdizimi ağacına (AST) geçiş ve atılan bilgiler; MiniC'nin 42 düğüm türü ve 176 baytlık tek bir 'şişman' düğüm yapısı; aynı ağacın etiketli birlik (tagged union) ile 40 baytlık temsili ve Clang'ın sınıf hiyerarşisi; üç tasarımın karşılaştırması; düğümlerin bir arenadan ayrılması (Ders 4.28, 8.21) ve neden hiçbirinin serbest bırakılmadığı; ağacı yazdırmak ve MiniC'nin ağacını Clang'ın -ast-dump çıktısıyla karşılaştırmak."
---

Ayrıştırıcı bir program parçasını tanıdığında bir şey **üretmeli**. Ders 15.6'nın ayrıştırıcıları yalnızca "kabul" ya da "hata" diyordu; bir derleyicinin ayrıştırıcısı ise sonraki aşamaların üzerinde çalışacağı bir **veri yapısı** kuruyor: soyut sözdizimi ağacı (abstract syntax tree, AST). Bu yapının tasarımı, derleyicinin geri kalanının nasıl yazılacağını belirliyor: semantik analiz, yorumlayıcı ve kod üretici, bu dersteki yapının üzerinde gezen fonksiyonlar.

---

## 1. Somut ağaçtan soyut ağaca

Ders 14.7'de bir dizginin **ayrıştırma ağacını** (parse tree, somut sözdizimi ağacı) kurmuştuk: gramerin her türetme adımı bir düğüm, her token bir yaprak. `kare(x)` gibi basit bir ifadenin bile ayrıştırma ağacı, Ders 15.2'deki gramere göre on üç ifade katmanının her birinden geçiyor: `ifade` → `atama_ifadesi` → `kosul_ifadesi` → ... → `sonek` → `birincil`. Parantezler, virgüller ve noktalı virgüller de birer yaprak.

AST, bu ağacın **anlamla ilgili** kısmı:

- **Tek çocuklu zincirler** yok: `x`, on üç katmanın sonundaki bir `birincil` değil, doğrudan bir `AD` düğümü.
- **Noktalama** yok: parantezler ağacın şeklinde (`(a + b) * c`'de `+` düğümü `*`'nın çocuğu), noktalı virgüller ve süslü parantezler deyim listelerinin sınırlarında.
- **Anahtar sözcükler** düğüm türüne dönüşüyor: `while (k) s`, `IKEN` türünde, iki çocuklu bir düğüm.

Ayrıştırma ağacı gramere sadık; AST, **dile** sadık. Aynı dil için farklı gramerler (sol özyinelemeli ya da değil, katmanlı ya da Pratt) aynı AST'yi üretebilir: Ders 15.7'deki Pratt ayrıştırıcısının ağacı, katmanlı gramerinkiyle aynı.

---

## 2. MiniC'nin düğümleri

```c
/* ---- AST (ast.c) ---- */
typedef enum {
    /* ifadeler */
    D_SAYI, D_DIZGI, D_AD, D_IKILI, D_TEKLI, D_ADRES, D_ICERIK, D_ATAMA, D_BILESIK,
    D_ONEK, D_SONEK, D_MANTIK_VE, D_MANTIK_VEYA, D_KOSUL, D_CAGRI, D_INDIS, D_UYE, D_OK,
    D_SIZEOF_TIP, D_SIZEOF_IFADE, D_CAST,
    D_YUKLE, D_DONUSUM, D_CURUME,              /* yalnizca semantik analizin ekledikleri */
    D_VIRGUL,
    /* deyimler */
    D_BLOK, D_IFADE_DEYIMI, D_EGER, D_IKEN, D_YAP, D_ICIN, D_DON, D_KIR, D_DEVAM,
    D_SECIM, D_DURUM, D_VARSAYILAN, D_BOS, D_YEREL,
    /* ust duzey */
    D_FONKSIYON, D_GLOBAL, D_STRUCT_TANIMI,
    D_TUR_SAYISI
} DugumTur;

typedef struct Sembol Sembol;
typedef struct Dugum Dugum;
struct Dugum {
    DugumTur tur;
    Konum k;
    Tip *tip;               /* ifadeler: semantik analizden sonra; bildirimler: bildirilen tip */
    TokTur islec;           /* D_IKILI, D_TEKLI, D_BILESIK, D_ONEK, D_SONEK */
    Konum ik;               /* ikili islecler: islecin kendi konumu (hata mesajlarinda imlec) */
    Dugum *a, *b, *c, *d;   /* cocuklar */
    Dugum *sonraki;         /* listeler: deyimler, argumanlar, ust duzey */
    int64_t deger;          /* D_SAYI; D_DIZGI: veri bolgesindeki adres */
    char *ad;               /* D_AD, D_UYE, D_OK, D_CAGRI, bildirimler */
    char *metin; int uzunluk;  /* D_DIZGI */
    Sembol *sembol;         /* D_AD ve bildirimler: semantik analizden sonra */
    Uye *uye;               /* D_UYE */
    Param *paramlar;        /* D_FONKSIYON */
    Dugum *ilk_deger;       /* D_YEREL, D_GLOBAL: ilklendirici (D_BLOK ise { ... } listesi) */
    int cerceve_boyu;       /* D_FONKSIYON: semantik analizden sonra */
    int gecici;             /* D_CAGRI: struct donduren cagrinin gecici yeri (cerceve ofseti) */
    Tip *islem_tipi;        /* D_BILESIK: islemin yapildigi tip; D_ONEK/D_SONEK: adim (isaretcide eleman boyu) */
};
Dugum *dugum(DugumTur tur, Konum k);
extern const char *DUGUM_ADLARI[D_TUR_SAYISI];
void agac_yaz(Dugum *d, bool tipli);           /* ust duzey listesini agac olarak yazar */
```

Düğüm türleri üç grupta: **ifadeler** (bir değer hesaplayanlar), **deyimler** (bir şey yapanlar) ve **üst düzey** bildirimler. `YUKLE`, `DONUSUM` ve `CURUME` ayrıştırıcının hiç üretmediği türler: onları semantik analiz, C'nin örtük işlemlerini görünür kılmak için ekliyor (Ders 15.16).

Her türün alanları nasıl kullandığı:

| tür | `a` | `b` | `c` | `d` | diğer |
|---|---|---|---|---|---|
| `SAYI` | | | | | `deger` |
| `AD` | | | | | `ad`, `sembol` |
| `IKILI`, `ATAMA`, `BILESIK` | sol | sağ | | | `islec`, `ik` |
| `CAGRI` | | argüman listesi | | | `ad`, `sembol` |
| `KOSUL` (`?:`) | koşul | doğruysa | yanlışsa | | |
| `EGER` | koşul | `then` | `else` | | |
| `ICIN` | başlangıç | koşul | adım | gövde | |
| `BLOK` | deyim listesi | | | | |
| `YEREL`, `GLOBAL` | | | | | `ad`, `tip`, `ilk_deger`, `sembol` |
| `FONKSIYON` | gövde | | | | `ad`, `tip`, `paramlar`, `cerceve_boyu` |

Bu tasarıma **şişman düğüm** (fat node) diyelim: bütün türler aynı struct'ı kullanıyor, ve her tür alanların bir kısmını boş bırakıyor. Listeler, `sonraki` alanıyla bağlı listeler: bir bloğun deyimleri, bir çağrının argümanları, programın bildirimleri.

---

## 3. Üç tasarım

Şişman düğüm, kodu yazmayı kolaylaştırıyor: her düğüm aynı tipte, her fonksiyon `Dugum *` alıp `Dugum *` döndürüyor, ve semantik analiz bir düğümün türünü yerinde değiştirebiliyor (Ders 15.15'te `p->x`, `(*p).x`'e dönüşüyor). Bedeli bellek ve tip güvenliği:

```
$ ./boyut
sizeof(Dugum) = 176 bayt, sizeof(Konum) = 16 bayt
```

176 bayt, ve bir `SAYI` düğümü bunun 8 baytını kullanıyor. Ders 2.13'ün programı (5 KB kaynak) 512 düğüm, yani 90 KB. Daha önemlisi, derleyici bir `IKILI` düğümünün `c` alanının boş olduğunu bilemiyor: yanlış bir alana erişmek derleme hatası değil, çalışma hatası.

**Etiketli birlik** (tagged union), her türe yalnızca kendi alanlarını veriyor:

```c
/* etiketli.c: ayni ifade AST'si iki bicimde. (1) MiniC'deki gibi "sisman" tek bir struct,
   (2) etiketli birlik (tagged union): her dugum turu yalnizca kendi alanlarini tasiyor. */
#include <stdio.h>
#include <stdint.h>
#include <stdlib.h>

/* ---- 1. etiketli birlik ---- */
typedef enum { E_SAYI, E_AD, E_IKILI, E_TEKLI, E_CAGRI } ETur;
typedef struct Ifade Ifade;
struct Ifade {
    ETur tur;
    int satir, sutun;
    union {
        int64_t sayi;                                       /* E_SAYI */
        const char *ad;                                     /* E_AD */
        struct { char islec; Ifade *sol, *sag; } ikili;     /* E_IKILI */
        struct { char islec; Ifade *islenen; } tekli;       /* E_TEKLI */
        struct { const char *ad; Ifade **arg; int n; } cagri; /* E_CAGRI */
    };
};

static Ifade *yeni(ETur t) { Ifade *e = calloc(1, sizeof *e); e->tur = t; return e; }

/* her islem bir switch: derleyici, unutulan bir turu -Wswitch ile yakalar */
static int64_t degerlendir(const Ifade *e) {
    switch (e->tur) {
    case E_SAYI: return e->sayi;
    case E_AD: return 0;
    case E_TEKLI: return e->tekli.islec == '-' ? -degerlendir(e->tekli.islenen) : !degerlendir(e->tekli.islenen);
    case E_IKILI: {
        int64_t a = degerlendir(e->ikili.sol), b = degerlendir(e->ikili.sag);
        switch (e->ikili.islec) { case '+': return a + b; case '-': return a - b; case '*': return a * b; default: return a / b; }
    }
    case E_CAGRI: return e->cagri.n;
    }
    return 0;
}

static void yaz(const Ifade *e) {
    switch (e->tur) {
    case E_SAYI: printf("%lld", (long long)e->sayi); break;
    case E_AD: printf("%s", e->ad); break;
    case E_TEKLI: printf("(%c", e->tekli.islec); yaz(e->tekli.islenen); printf(")"); break;
    case E_IKILI: printf("("); yaz(e->ikili.sol); printf(" %c ", e->ikili.islec); yaz(e->ikili.sag); printf(")"); break;
    case E_CAGRI: printf("%s(...)", e->cagri.ad); break;
    }
}

int main(void) {
    /* 1 + 2 * -3 */
    Ifade *bir = yeni(E_SAYI), *iki = yeni(E_SAYI), *uc = yeni(E_SAYI), *eksi = yeni(E_TEKLI), *carp = yeni(E_IKILI), *topla = yeni(E_IKILI);
    bir->sayi = 1; iki->sayi = 2; uc->sayi = 3;
    eksi->tekli.islec = '-'; eksi->tekli.islenen = uc;
    carp->ikili.islec = '*'; carp->ikili.sol = iki; carp->ikili.sag = eksi;
    topla->ikili.islec = '+'; topla->ikili.sol = bir; topla->ikili.sag = carp;
    yaz(topla); printf(" = %lld\n", (long long)degerlendir(topla));
    printf("sizeof(Ifade) = %zu bayt (en buyuk uye: cagri, %zu bayt)\n", sizeof(Ifade), sizeof(((Ifade *)0)->cagri));
}
```

```
$ ./etiketli
(1 + (2 * (-3))) = -5
sizeof(Ifade) = 40 bayt (en buyuk uye: cagri, 24 bayt)
```

Bir `union`, üyelerinin **en büyüğü** kadar yer kaplıyor (Ders 4), artı tür etiketi ve konum: 40 bayt. Her işlem bir `switch`, ve Clang'ın `-Wswitch` uyarısı unutulan bir türü yakalıyor. Hâlâ tam güvenli değil: `E_SAYI` türündeki bir düğümün `ikili.sol` alanını okumak derlenir. Rust'ın `enum`'ları, Haskell'in ve OCaml'ın cebirsel veri tipleri bu güvenliği dilin kendisine koyuyor: bir varyantın alanlarına ancak `match` ile o varyant olduğunu kanıtladıktan sonra erişilebiliyor. Derleyici yazmak için ML ailesi dillerinin bu kadar sevilmesinin nedenlerinden biri bu.

**Sınıf hiyerarşisi** (Clang'ın seçimi): her düğüm türü ortak bir taban sınıftan türeyen ayrı bir sınıf (`Stmt` → `Expr` → `BinaryOperator`), ve her sınıf yalnızca kendi alanlarını taşıyor. Ders 13'te C++'ta gördüğümüz tasarım. Clang, sanal fonksiyonların maliyetinden kaçınmak için çok biçimliliği `StmtClass` etiketi üzerinden bir `switch` ile yapıyor: aslında bir etiketli birliğin nesne yönelimli kılığı.

| | şişman düğüm (MiniC) | etiketli birlik | sınıf hiyerarşisi (Clang) |
|---|---|---|---|
| düğüm boyutu | en büyük türün toplamı (176 B) | en büyük türün kendisi (40 B) | her türün kendisi |
| yeni bir tür eklemek | bir enum değeri | bir enum değeri ve bir struct | bir sınıf |
| yanlış alana erişim | sessizce çalışır | sessizce çalışır | derleme hatası |
| düğümü yerinde başka türe çevirmek | kolay | kolay | imkânsız (yenisini kur) |

Bu fazdaki derleyici için okunabilirlik ve değiştirilebilirlik bellekten önemli; şişman düğüm bu yüzden. Faz 16'nın ara temsilinde, milyonlarca komutun dolaşılacağı yerde, sıkı bir temsil seçeceğiz.

---

## 4. Arena

Her düğüm, Ders 4.28'deki **arena**dan ayrılıyor:

```c
/* ---- arena (Ders 4.28): derleyici bellegi hic serbest birakmiyor ---- */
void *arena_al(size_t boy) {
    static char *blok; static size_t kalan;
    boy = (boy + 15) & ~(size_t)15;
    if (boy > kalan) {
        size_t n = boy > (1 << 20) ? boy : (1 << 20);
        blok = malloc(n); kalan = n;
        if (!blok) { perror("malloc"); exit(1); }
    }
    void *p = blok; blok += boy; kalan -= boy;
    memset(p, 0, boy);
    return p;
}

char *arena_kopya(const char *s, int n) {
    char *p = arena_al(n + 1);
    memcpy(p, s, n); p[n] = 0;
    return p;
}
```

```c
/* ---- dugumler arenadan ayriliyor (Ders 8.21): tek tek serbest birakilmiyor ---- */
Dugum *dugum(DugumTur tur, Konum k) {
    Dugum *d = arena_al(sizeof *d);
    d->tur = tur;
    d->k = k;
    return d;
}
```

Arena, büyük bloklar (1 MB) alıp onları sırayla dilimliyor: bir ayırma, bir işaretçiyi ilerletmek kadar ucuz. Hiçbir düğüm tek başına serbest bırakılmıyor; derleyici bittiğinde işletim sistemi bütün belleği geri alıyor.

Bu bir tembellik değil, bir tasarım kararı. AST'nin düğümleri, ayrıştırmadan derlemenin sonuna kadar yaşıyor; aynı **ömre** sahip nesneler için tek tek `free` çağırmak hem yavaş hem de hata kaynağı (Ders 4.27'deki çift serbest bırakma, serbest bırakılmış belleği kullanma). Ders 8.21'de gördüğümüz gibi arena, ardışık ayrılan düğümleri bellekte yan yana koyduğu için önbellek dostu. Clang da AST'sini bir arenada (`ASTContext`'in `BumpPtrAllocator`'ı) tutuyor, ve derleme bittiğinde AST'yi hiç yıkmadan çıkıyor (`-disable-free`, varsayılan).

Arena, AST'yle aynı ömre sahip başka şeyler için de kullanılıyor: adlar (`arena_kopya`), dizgi sabitleri, tipler (`isaretci`, `dizi`), semboller.

---

## 5. Ağacı yazdırmak

```c
/* ---- her dugum turunun cocuklari ---- */
static int cocuklar(Dugum *d, Dugum **c) {
    int n = 0;
    switch (d->tur) {
    case D_BLOK:
        for (Dugum *x = d->a; x; x = x->sonraki) c[n++] = x;
        break;
    case D_CAGRI:
        for (Dugum *x = d->b; x; x = x->sonraki) c[n++] = x;
        break;
    case D_FONKSIYON:
        if (d->a) c[n++] = d->a;
        break;
    case D_YEREL: case D_GLOBAL:
        if (d->ilk_deger) c[n++] = d->ilk_deger;
        break;
    default:
        if (d->a) c[n++] = d->a;
        if (d->b) c[n++] = d->b;
        if (d->c) c[n++] = d->c;
        if (d->d) c[n++] = d->d;
    }
    return n;
}

static bool ifade_mi(Dugum *d) { return d->tur < D_BLOK; }

static void etiket(Dugum *d, bool tipli) {
    printf("%s", DUGUM_ADLARI[d->tur]);
    switch (d->tur) {
    case D_SAYI: printf(" %lld", (long long)d->deger); break;
    case D_DIZGI: {
        printf(" \"");
        for (int i = 0; i < d->uzunluk; i++) {
            int ch = (unsigned char)d->metin[i];
            if (ch == '\n') printf("\\n"); else if (ch == '"' || ch == '\\') printf("\\%c", ch);
            else if (ch < 32 || ch > 126) printf("\\x%02x", ch); else putchar(ch);
        }
        printf("\"");
        break;
    }
    case D_IKILI: case D_TEKLI: case D_BILESIK: case D_ONEK: case D_SONEK:
        printf(" %s", TOKEN_ADLARI[d->islec]); break;
    case D_AD: printf(" %s", d->ad); if (d->deger) printf(" +%lld", (long long)d->deger); break;
    case D_UYE: case D_OK: case D_CAGRI: printf(" %s", d->ad); break;
    case D_FONKSIYON: case D_GLOBAL: case D_YEREL: case D_STRUCT_TANIMI: printf(" %s", d->ad); break;
    case D_SIZEOF_TIP: case D_CAST: printf(" (%s)", tip_metni(d->tip)); break;
    case D_DURUM: if (!d->a) printf(" %lld", (long long)d->deger); break;
    default: break;
    }
    if (d->tur == D_FONKSIYON || d->tur == D_GLOBAL || d->tur == D_YEREL || d->tur == D_STRUCT_TANIMI)
        printf(" '%s'", tip_metni(d->tip));
    else if (tipli && ifade_mi(d) && d->tip && d->tur != D_CAST && d->tur != D_SIZEOF_TIP)
        printf(" '%s'", tip_metni(d->tip));
    if (tipli && d->sembol && d->tur == D_AD)
        printf(" -> %d:%d", d->sembol->k.satir, d->sembol->k.sutun);
    if (tipli && (d->tur == D_YEREL || (d->tur == D_AD && d->sembol && d->sembol->tur == SM_DEGISKEN)) && d->sembol)
        printf(d->sembol->yerel ? " [cerceve+%d]" : " [veri %d]", d->sembol->ofset);
    if (tipli && d->tur == D_FONKSIYON && d->a) printf(" [cerceve %d bayt]", d->cerceve_boyu);
    printf("\n");
}

static void yaz(Dugum *d, const char *girinti, bool tipli) {
    etiket(d, tipli);
    Dugum *c[256];
    int n = cocuklar(d, c);
    for (int i = 0; i < n; i++) {
        bool son = i == n - 1;
        printf("%s%s", girinti, son ? "`-" : "|-");
        char yeni[512];
        snprintf(yeni, sizeof yeni, "%s%s", girinti, son ? "  " : "| ");
        yaz(c[i], yeni, tipli);
    }
}

void agac_yaz(Dugum *program, bool tipli) {
    for (Dugum *d = program; d; d = d->sonraki) yaz(d, "", tipli);
}
```

`cocuklar` her türün hangi alanlarının çocuk olduğunu söylüyor, `yaz` ise ağacı Ders 14.7'deki gibi kutu çizgileriyle dolaşıyor. Girinti dizgisi her düzeyde iki karakter uzuyor: son çocuksa boşluk, değilse `|`.

MiniC ve Clang aynı fonksiyonun ağacını şöyle görüyor:

```
$ ./minic -agac ornekler/kare.c
FONKSIYON kare 'int (int)'
`-BLOK
  `-DON
    `-IKILI *
      |-AD x
      `-AD x
```

```
$ clang -fsyntax-only -Xclang -ast-dump -Xclang -ast-dump-filter -Xclang kare ornekler/kare.c
Dumping kare:
FunctionDecl used kare 'int (int)' external-linkage
|-ParmVarDecl used x 'int'
`-CompoundStmt
  `-ReturnStmt
    `-BinaryOperator 'int' '*'
      |-ImplicitCastExpr 'int' <LValueToRValue>
      | `-DeclRefExpr 'int' lvalue ParmVar 'x' 'int'
      `-ImplicitCastExpr 'int' <LValueToRValue>
        `-DeclRefExpr 'int' lvalue ParmVar 'x' 'int'
```

(Adresler ve kaynak aralıkları çıkarıldı.) Yapı aynı: fonksiyon, parametre, blok (`CompoundStmt`), `return`, çarpma. İki fark var. Clang'ın ağacı **tipli**: her ifadenin tipi (`'int'`) ve değer kategorisi (`lvalue`) yazılı, çünkü Clang ayrıştırma ile semantik analizi aynı anda yapıyor. Ve Clang, `x`'in değerini okumayı ayrı bir düğüm olarak gösteriyor: `ImplicitCastExpr <LValueToRValue>`. MiniC'nin ayrıştırıcısının ağacında bu ikisi yok; semantik analizden sonraki ağaçta (`-tipli`) ikisi de var, `YUKLE` düğümü Clang'ın `LValueToRValue`'su (Ders 15.16).

---

## Alıştırmalar

**1** – `ICIN` düğümünün dört çocuğundan biri boş olabiliyor (`for (;;)`), ve `cocuklar` boş olanları atlıyor. Bu, `-agac` çıktısında hangi çocuğun başlangıç, hangisinin koşul olduğunu belirsizleştiriyor. `yaz`'ı her çocuğun önüne bir rol etiketi (`baslangic:`, `kosul:`, `adim:`, `govde:`) yazacak şekilde değiştir.

**2** – `Dugum`'un alanlarını yeniden düzenleyerek (Ders 4.26'daki dolgu kurallarıyla) boyutunu küçültebilir misin? `islec` (4 bayt), `tur` (4 bayt), `cerceve_boyu` ve `gecici` (4'er bayt) nerede duruyor? `offsetof` ile ölç.

**3** – `ast.c`'ye bir **S-ifadesi** yazıcısı ekle: `(+ 1 (* 2 3))`. Bu biçimin bir avantajı var: Lisp okuyucusu tarafından geri okunabiliyor. Bir AST'nin metin olarak kaydedilip geri okunabilmesi derleyici testlerinde nasıl kullanılabilir?

**4** – Clang'da bir AST üzerinde gezmek için `RecursiveASTVisitor` şablonu var: her düğüm türü için bir `VisitXxx` metodu yazıyorsun, gezinti kodunu şablon yazıyor. MiniC'de semantik analiz, yorumlayıcı ve kod üretici kendi gezintilerini ayrı ayrı yazıyor. Ortak bir "ziyaretçi" yapısı (Ders 13'teki Visitor tasarım kalıbı) hangi tekrarları ortadan kaldırırdı? Hangi durumlarda işe yaramazdı?

<details>
<summary>Cevaplar</summary>

**1** – `cocuklar`'ın yanına bir `const char *rol[]` dizisi doldur: `D_ICIN` için dört rol, `D_EGER` için `kosul`, `then`, `else`, diğerleri için `NULL`. Boş çocukları atlamak yerine `(yok)` yazmak da bir seçenek. Clang da bazı düğümlerde böyle `<<<NULL>>>` yazıyor.

**2** – `offsetof` ile ölçünce üç boşluk görünüyor: `k` 4–20'de, `tip` ise 24'te (4 bayt dolgu); `ik` 36–52'de, `a` 56'da (4 bayt); `uzunluk` 120–124'te, `sembol` 128'de (4 bayt). Toplam 12 bayt dolgu. 4 baytlık hizalı alanların hepsini (`tur`, `islec`, `uzunluk`, `cerceve_boyu`, `gecici` ve iki `Konum`, toplam 52 bayt) başa toplayınca tek bir 4 baytlık dolgu kalıyor (52 → 56), ardından 14 tane 8 baytlık alan: 56 + 112 = 168 bayt. Kazanç yalnızca 8 bayt; asıl tasarruf alanların çoğunun bir türe özel olmasından (bölüm 3) geliyor.

**3** – `(` + tür adı + alanlar + çocuklar + `)`. Testlerde: ayrıştırıcının çıktısını bir dosyaya "altın" (golden) çıktı olarak kaydedip her değişiklikten sonra karşılaştırmak; ya da elle yazılmış bir S-ifadesinden bir ağaç kurup semantik analizi, ayrıştırıcıdan bağımsız olarak sınamak.

**4** – Ortak gezinti, "her çocuğu ziyaret et" kodunu (şu an `cocuklar`, sema'daki her `case`, yorumlayıcının `deger`/`calistir` ikilisi) tek bir yere toplardı. Ama MiniC'nin gezintilerinin çoğu **sırayı** ve **bağlamı** kendisi yönetiyor: semantik analiz bir `for`'da önce bir kapsam açıyor, sonra çocukları belli bir sırayla ziyaret ediyor; yorumlayıcı `&&`'nin sağ tarafını koşullu olarak ziyaret ediyor. Böyle gezintilerde genel bir ziyaretçinin katkısı az, ve onu kısa devreleri ve kapsamları hesaba katacak şekilde genişletmek kodu karmaşıklaştırıyor. Ziyaretçi, "her `AD` düğümünü bul" gibi bağlamsız gezintilerde parlıyor.

</details>

---

## Kaynaklar

- Aho, Lam, Sethi ve Ullman, *Compilers* (2. baskı), Bölüm 2.5 ve 5.3 ("Syntax-Directed Translation", sözdizimi ağaçları).
- Robert Nystrom, *Crafting Interpreters*, Bölüm 5 ("Representing Code").
- Clang belgeleri, "Introduction to the Clang AST" (clang.llvm.org/docs/IntroductionToTheClangAST.html).
- Andrew W. Appel, *Modern Compiler Implementation in ML*, Cambridge, 1998, Bölüm 4 ("Abstract Syntax").

**Sıradaki ders:** Deyimlerin ve bildirimlerin ayrıştırılması. `if`, `while`, `for`, `return`, değişken ve fonksiyon bildirimleri, ve C'nin bildirim sözdiziminin zorluğu.
