---
title: "17.2 Lambda calculus 1"
description: "Yalnızca değişken, fonksiyon tanımlama ve uygulamadan oluşan dil: terimler ve yazım kuralları; serbest ve bağlı değişkenler; α-dönüşümü ve de Bruijn indisleri; β-indirgeme; yerine koymanın değişken yakalama tuzağı ve taze adlarla çözümü; normal biçim ve hiç durmayan Ω terimi; bütün bunların C'de bir yorumlayıcıyla adım adım izlenmesi."
---

1936'da Alonzo Church "hesaplanabilir fonksiyon" kavramını tanımlamak için bir gösterim önerdi. Gösterimde sayı yok, koşul yok, döngü yok, bellek yok; yalnızca fonksiyon tanımlamak ve fonksiyonu bir argümana uygulamak var. Aynı yıl Turing kendi makinesini tanımladı ve ikisinin aynı fonksiyon sınıfını hesapladığı kısa sürede gösterildi (Ders 14.7'deki Church–Turing tezi). Turing makinesi bilgisayar donanımının, lambda calculus ise programlama dillerinin atası oldu: Lisp, ML, Haskell, JavaScript'in kapanışları, C++'ın `[](int x) { ... }` ifadeleri, Python'un `lambda`'sı bu üç kurallı dilden geliyor.

Bu ders dili ve tek hesaplama kuralını, Ders 17.3 dilin içinde sayıları ve özyinelemeyi kurmayı, Ders 17.4 kuralın hangi sırayla uygulanacağını, Ders 17.5 değişkenleri tamamen ortadan kaldırmayı anlatıyor.

---

## 1. Terimler

$$
t ::= x \mid \lambda x.\, t \mid t\ t
$$

Bir **terim** ya bir değişkendir, ya bir **soyutlama** (abstraction) $\lambda x.\,t$: "*x*'i alıp *t*'yi veren fonksiyon", ya da bir **uygulama** (application) $t_1\ t_2$: "*t*₁ fonksiyonunu *t*₂ argümanına uygula". Ders 17.1'deki tümevarımsal tanımın en küçük örneği.

Yazım kuralları:

- Uygulama sola birleşir: $f\ a\ b = (f\ a)\ b$. Çok argümanlı fonksiyon yok; $f$ önce $a$'yı alıp bir fonksiyon döndürüyor, o da $b$'yi alıyor (currying, Ders 17.14'te tiplerin cebiriyle açıklanacak).
- Soyutlamanın gövdesi sağa olabildiğince uzanır: $\lambda x.\, x\ y = \lambda x.\,(x\ y)$.
- $\lambda x\, y.\, t$, $\lambda x.\,\lambda y.\, t$'nin kısaltması.

Yorumlayıcı `lc`'de `λ` yerine ters bölü de yazılabiliyor: `\x y. x`. C'deki temsil bir etiketli birleşim:

```c
/* ---- terim: degisken, soyutlama, uygulama ---- */
typedef enum { DEG, SOY, UYG } Tur;
typedef struct Terim {
    Tur tur;
    const char *ad;          /* DEG: degisken adi, SOY: bagli degisken */
    struct Terim *g, *a;     /* SOY: g = govde; UYG: g = fonksiyon, a = arguman */
} Terim;

static Terim *yeni(Tur tur, const char *ad, Terim *g, Terim *a) {
    Terim *t = malloc(sizeof *t);
    t->tur = tur; t->ad = ad; t->g = g; t->a = a;
    return t;
}
static Terim *deg(const char *ad) { return yeni(DEG, ad, NULL, NULL); }
static Terim *soy(const char *ad, Terim *g) { return yeni(SOY, ad, g, NULL); }
static Terim *uyg(Terim *f, Terim *a) { return yeni(UYG, NULL, f, a); }
static char *kopya(const char *s) { char *r = malloc(strlen(s) + 1); strcpy(r, s); return r; }
```

`SOY` düğümünde `ad` bağlanan değişken, `g` gövde; `UYG` düğümünde `g` fonksiyon, `a` argüman. Terimler hiç değiştirilmiyor: bir indirgeme yeni düğümler kuruyor, eski alt ağaçları paylaşıyor.

## 2. Serbest ve bağlı değişkenler

$\lambda x.\, t$, *t*'deki *x*'leri **bağlar**. Bağlanmamış değişkenler **serbesttir**:

$$
\mathrm{FV}(x) = \{x\} \qquad \mathrm{FV}(\lambda x.\, t) = \mathrm{FV}(t) \setminus \{x\} \qquad \mathrm{FV}(t_1\ t_2) = \mathrm{FV}(t_1) \cup \mathrm{FV}(t_2)
$$

$\lambda x.\, x\ y$'de *x* bağlı, *y* serbest. Aynı ad aynı terimde hem bağlı hem serbest olabilir: $(\lambda x.\, x)\ x$'te ilk *x* bağlı, sonuncusu serbest. C'deki bir fonksiyonun parametreleri bağlı, kullandığı global değişkenler serbest değişkenler gibi düşünülebilir.

Bağlı değişkenin adı önemli değil: $\lambda x.\, x$ ile $\lambda y.\, y$ aynı fonksiyon. Bağlı bir değişkeni (serbest değişkenlerle çakışmayan) başka bir adla değiştirmeye **α-dönüşümü** denir; birbirine α-dönüşümüyle dönüşen terimler **α-eşittir** ve bundan sonra aynı terim sayılır.

```c
/* ---- serbest degiskenler ve alfa-esitlik ---- */
static int serbest_mi(const char *x, const Terim *t) {
    switch (t->tur) {
    case DEG: return strcmp(t->ad, x) == 0;
    case SOY: return strcmp(t->ad, x) != 0 && serbest_mi(x, t->g);
    default:  return serbest_mi(x, t->g) || serbest_mi(x, t->a);
    }
}
typedef struct Bag { const char *a, *b; struct Bag *once; } Bag;   /* alfa: ayni derinlikte bagli ad ciftleri */
static int alfa_esit_(const Terim *s, const Terim *t, Bag *b) {
    if (s->tur != t->tur) return 0;
    switch (s->tur) {
    case DEG:
        for (; b; b = b->once) {
            int x = strcmp(b->a, s->ad) == 0, y = strcmp(b->b, t->ad) == 0;
            if (x || y) return x && y;          /* ikisi de ayni baglayiciya bagli olmali */
        }
        return strcmp(s->ad, t->ad) == 0;
    case SOY: { Bag yb = {s->ad, t->ad, b}; return alfa_esit_(s->g, t->g, &yb); }
    default:  return alfa_esit_(s->g, t->g, b) && alfa_esit_(s->a, t->a, b);
    }
}
static int alfa_esit(const Terim *s, const Terim *t) { return alfa_esit_(s, t, NULL); }
```

`alfa_esit` iki terimi aynı anda dolaşıp her bağlı değişken için "solda bu ad, sağda şu ad" eşleşmesini bir yığında tutuyor. Bir değişkene gelince en yakın bağlayıcıya bakıyor: ikisi aynı bağlayıcıya bağlıysa eşit, ikisi de serbestse ve adları aynıysa eşit.

Adların hiç önemli olmadığı bir gösterim de var: **de Bruijn indisleri**. Her bağlı değişkenin yerine "kaç λ yukarıda bağlandığı" yazılıyor:

```text
$ ./lc -db -e "\x y. x (\z. z y)"
> \x y. x (\z. z y)
  de Bruijn: \ \ 1 (\ 0 1)
```

`x` iki λ yukarıda (*y*'yi ve kendi λ'sını sayarak 0'dan: *y* 0, *x* 1), iç λ'nın içinde *z* 0, *y* artık 1. Bu gösterimde α-eşit terimler karakter karakter aynı; derleyiciler ve ispat asistanları (Lean dahil) içeride bu tür bir temsil kullanıyor. İnsanlar için okunaksız olduğu için örneklerde adlı gösterimle devam ediyoruz.

## 3. β-indirgeme

Tek hesaplama kuralı:

$$
(\lambda x.\, t)\ s \;\longrightarrow_\beta\; t[x := s]
$$

"Bir fonksiyon bir argümana uygulanmışsa, gövdedeki *x*'lerin yerine argümanı koy." Soldaki biçime **redeks** (reducible expression) denir. İndirgenecek redeks kalmayan terim **normal biçimdedir**.

```text
$ ./lc -iz -e "(\x. x x) (\y. y)"
> (\x. x x) (\y. y)
     0  (\x. x x) (\y. y)
     1  (\y. y) (\y. y)
     2  \y. y
-> \y. y
   normal: 2 beta adimi
```

Birinci adımda *x*'in iki geçişinin yerine `\y. y` kondu; ikinci adımda kimlik fonksiyonu kendisine uygulandı. Çok argümanlı bir örnek:

```text
$ ./lc -iz -e "(\f x. f (f x)) (\y. y) z"
> (\f x. f (f x)) (\y. y) z
     0  (\f x. f (f x)) (\y. y) z
     1  (\x. (\y. y) ((\y. y) x)) z
     2  (\y. y) ((\y. y) z)
     3  (\y. y) z
     4  z
-> z
   normal: 4 beta adimi
```

`\f x. f (f x)` "bir fonksiyonu iki kez uygula" demek; ona kimliği verip `z`'ye uygulayınca `z` çıkıyor. Ders 17.3'te bu terimin adı **2** olacak.

## 4. Yerine koymanın tuzağı

$t[x := s]$'yi "*t*'deki her *x*'in yerine *s* yaz" diye tanımlamak yanlış. İki sorun var:

1. **Bağlı *x*'ler değişmemeli.** $(\lambda x.\, x)[x := s]$ yine $\lambda x.\, x$; içteki *x* dıştaki *x* değil.
2. **Değişken yakalama.** $(\lambda y.\, x)[x := y]$'yi saf yerine koymayla yaparsak $\lambda y.\, y$ çıkar: serbest *y*, içerideki λ tarafından **yakalandı**. Sabit bir fonksiyon ("ne verirsen ver *y*'yi döndür") kimlik fonksiyonuna dönüştü.

İkinci sorunu bir örnekte görelim. `(\x y. x y) y` "*y*'yi alıp bir argümana uygulayan fonksiyon" olmalı:

```text
$ ./lc -naif -e "(\x y. x y) y"
> (\x y. x y) y
-> \y. y y
   normal: 1 beta adimi
$ ./lc -iz -e "(\x y. x y) y"
> (\x y. x y) y
     0  (\x y. x y) y
     1  \y1. y y1
-> \y1. y y1
   normal: 1 beta adimi, 1 alfa-donusumu
```

Saf yerine koyma `\y. y y` verdi: argümanı kendisine uygulayan, bambaşka bir fonksiyon. Doğru sonuç `\y1. y y1`: bağlı *y* önce taze bir ada (*y1*) α-dönüştürüldü, sonra yerine koyma yapıldı. Doğru tanım:

$$
\begin{aligned}
x[x := s] &= s \qquad\qquad y[x := s] = y \quad (y \neq x) \\
(t_1\ t_2)[x := s] &= t_1[x := s]\ \ t_2[x := s] \\
(\lambda x.\, t)[x := s] &= \lambda x.\, t \\
(\lambda y.\, t)[x := s] &= \lambda y.\, t[x := s] \qquad \text{eğer } y \notin \mathrm{FV}(s) \\
(\lambda y.\, t)[x := s] &= \lambda y'.\, t[y := y'][x := s] \qquad \text{eğer } y \in \mathrm{FV}(s),\ y' \text{ taze}
\end{aligned}
$$

C'de birebir:

```c
/* ---- yerine koyma: t[x := s], gerekirse bagli degiskeni yeniden adlandirarak ---- */
static int naif = 0;           /* 1: yakalamayi onleme (hatali yerine koyma) */
static long yeniden_ad = 0;    /* kac kez alfa-donusumu yapildi */
static const char *taze(const char *y, const Terim *s, const Terim *g) {
    char tampon[64];
    for (int i = 1;; i++) {
        snprintf(tampon, sizeof tampon, "%s%d", y, i);
        if (!serbest_mi(tampon, s) && !serbest_mi(tampon, g)) return kopya(tampon);
    }
}
static Terim *yerine_koy(Terim *t, const char *x, Terim *s) {
    switch (t->tur) {
    case DEG: return strcmp(t->ad, x) == 0 ? s : t;
    case UYG: {
        Terim *f = yerine_koy(t->g, x, s), *a = yerine_koy(t->a, x, s);
        return f == t->g && a == t->a ? t : uyg(f, a);
    }
    default:
        if (strcmp(t->ad, x) == 0 || !serbest_mi(x, t->g)) return t;   /* x burada bagli ya da hic yok */
        if (!naif && serbest_mi(t->ad, s)) {                          /* yakalama tehlikesi: \y. ... x ... ve y in FV(s) */
            const char *y2 = taze(t->ad, s, t->g);
            yeniden_ad++;
            return soy(y2, yerine_koy(yerine_koy(t->g, t->ad, deg(y2)), x, s));
        }
        return soy(t->ad, yerine_koy(t->g, x, s));
    }
}
```

İki küçük iyileştirme var: *x* gövdede hiç serbest geçmiyorsa terim olduğu gibi döndürülüyor (gereksiz kopya yok) ve hiçbir alt terim değişmediyse aynı düğüm paylaşılıyor. `taze`, *y*'nin sonuna 1, 2, ... ekleyip hem *s*'de hem gövdede serbest olmayan ilk adı seçiyor.

Bu tuzak yalnızca kuramsal değil. Dinamik kapsamlı eski Lisp'ler, C makroları ve kod üreten araçlar (Ders 18.9'daki "hijyen" sorunu) aynı hatayı yapıyor: bir makronun içindeki geçici değişken, makroya argüman olarak verilen aynı adlı değişkeni yakalıyor. Yakalamayı önlemenin iki yolu var: ya her bağlayıcıya taze bir ad vermek (bu yorumlayıcının ve Ders 18.9'daki `gensym`'in yaptığı) ya da adlardan tamamen kurtulmak (de Bruijn indisleri; Ders 17.5'teki kombinatörler).

## 5. Normal biçim ve sonsuz indirgeme

Her terimin normal biçimi yok:

$$
\Omega = (\lambda x.\, x\ x)\ (\lambda x.\, x\ x) \;\longrightarrow_\beta\; (\lambda x.\, x\ x)\ (\lambda x.\, x\ x) = \Omega
$$

```text
$ ./lc -iz -sinir=4 -e "(\x. x x) (\x. x x)"
> (\x. x x) (\x. x x)
     0  (\x. x x) (\x. x x)
     1  (\x. x x) (\x. x x)
     2  (\x. x x) (\x. x x)
     3  (\x. x x) (\x. x x)
-> 4 adim sonra sinir asildi (sonlanmiyor)
```

Ω kendisine indirgeniyor: tek bir adımlık sonsuz döngü. Lambda calculus Turing-tam olduğu için bu kaçınılmaz: bir terimin normal biçimi olup olmadığı durma problemi kadar karar verilemez (Ders 14.8). Yorumlayıcı bu yüzden bir adım sınırıyla çalışıyor.

Bir terimde birden fazla redeks olabilir; hangisinin önce indirgeneceği sonucu (normal biçim varsa) değiştirmiyor ama ona ulaşıp ulaşamayacağımızı değiştirebiliyor. `lc` varsayılan olarak **normal sıra** kullanıyor: her zaman en soldaki, en dıştaki redeks. Ders 17.4 bu seçimi ve Church–Rosser teoremini anlatıyor.

```c
/* ---- indirgeme stratejileri: bir adim, redeks yoksa NULL ---- */
typedef enum { NORMAL, UYGULAMALI, CBV, CBN } Strateji;
static Terim *beta(Terim *redeks) { return yerine_koy(redeks->g->g, redeks->g->ad, redeks->a); }
static int deger_mi(const Terim *t) { return t->tur != UYG || (t->g->tur != SOY && deger_mi(t->g) && deger_mi(t->a)); }

static Terim *adim(Terim *t, Strateji s) {
    Terim *r;
    switch (t->tur) {
    case DEG: return NULL;
    case SOY:                                     /* normal ve uygulamali lambda'nin icine girer, cbv/cbn girmez */
        if (s == CBV || s == CBN) return NULL;
        return (r = adim(t->g, s)) ? soy(t->ad, r) : NULL;
    default: break;
    }
    switch (s) {
    case NORMAL:                                  /* en soldaki en distaki redeks */
        if (t->g->tur == SOY) return beta(t);
        if ((r = adim(t->g, s))) return uyg(r, t->a);
        return (r = adim(t->a, s)) ? uyg(t->g, r) : NULL;
    case UYGULAMALI:                              /* en soldaki en icteki: once fonksiyon, sonra arguman, en son beta */
        if ((r = adim(t->g, s))) return uyg(r, t->a);
        if ((r = adim(t->a, s))) return uyg(t->g, r);
        return t->g->tur == SOY ? beta(t) : NULL;
    case CBV:                                     /* zayif: argumani deger olana kadar indirge, sonra beta */
        if (!deger_mi(t->g)) return (r = adim(t->g, s)) ? uyg(r, t->a) : NULL;
        if (!deger_mi(t->a)) return (r = adim(t->a, s)) ? uyg(t->g, r) : NULL;
        return t->g->tur == SOY ? beta(t) : NULL;
    case CBN:                                     /* zayif bas: argumana dokunmadan beta */
        if (t->g->tur == SOY) return beta(t);
        return (r = adim(t->g, s)) ? uyg(r, t->a) : NULL;
    }
    return NULL;
}
```

`adim` bir terimde bir redeks bulup indirgenmiş terimi döndürüyor, redeks yoksa `NULL`. Normal sıra kolunda önce terimin kendisinin redeks olup olmadığına bakılıyor; değilse önce fonksiyon tarafında, sonra argüman tarafında, en son lambda gövdesinde aranıyor. Sürücü `adim` `NULL` döndürene kadar döngüde çağırıyor.

---

## Alıştırmalar

**1** – $\lambda x.\,(\lambda y.\, x\ y\ z)\ (\lambda z.\, z\ w)$ teriminin serbest değişkenleri neler? Her değişken geçişini hangi λ'nın bağladığını işaretle.

**2** – Aşağıdakilerin hangileri α-eşit? (a) $\lambda x\, y.\, x\ y$ (b) $\lambda y\, x.\, y\ x$ (c) $\lambda x\, y.\, y\ x$ (d) $\lambda a\, b.\, a\ b$. De Bruijn gösterimleriyle kontrol et.

**3** – $(\lambda x\, y.\, y\ x)\ y\ z$'yi elle normal biçime indirge. Hangi adımda α-dönüşümü gerekir? `lc -iz` ile karşılaştır.

**4** – $(\lambda x.\, x\ x\ x)\ (\lambda x.\, x\ x\ x)$ normal biçime ulaşır mı? Her adımda terimin boyutu ne olur?

<details>
<summary>Cevaplar</summary>

**1** – *z* ve *w* serbest. İçteki $\lambda y$'nin gövdesindeki *x* dıştaki $\lambda x$'e, *y* $\lambda y$'ye bağlı; *z* orada hiçbir λ'ya bağlı değil (argümandaki $\lambda z$ yalnızca kendi gövdesini bağlıyor), yani serbest. Argümandaki *z* $\lambda z$'ye bağlı, *w* serbest.

**2** – (a), (b) ve (d) α-eşit: üçü de "ilk argümanı ikincisine uygula", de Bruijn gösterimi `\ \ 1 0`. (c) "ikinciyi birinciye uygula", gösterimi `\ \ 0 1`; farklı.

**3** – İlk adım $(\lambda y.\, y\ x)[x := y]$: bağlı *y*, argümandaki serbest *y* ile çakışıyor, *y1*'e dönüştürülmeli: $\lambda y_1.\, y_1\ y$. İkinci adım bunu *z*'ye uygulayıp $z\ y$ verir. Yorumlayıcı: `(\x y. y x) y z` → `(\y1. y1 y) z` → `z y`, 2 β adımı, 1 α-dönüşümü.

**4** – Ulaşmaz. İlk adımda gövdedeki üç *x*'in yerine argüman konuyor: $(\lambda x.\, x\, x\, x)\ (\lambda x.\, x\, x\, x)\ (\lambda x.\, x\, x\, x)$; her adımda bir kopya daha ekleniyor. Ω'dan farklı olarak terim büyüyerek ıraksıyor.

</details>

---

## Kaynaklar

- Alonzo Church, "An Unsolvable Problem of Elementary Number Theory", *American Journal of Mathematics* 58(2), 1936.
- Henk Barendregt, *The Lambda Calculus: Its Syntax and Semantics*, North-Holland, 1984, Bölüm 2.
- J. Roger Hindley ve Jonathan P. Seldin, *Lambda-Calculus and Combinators: An Introduction*, Cambridge, 2008, Bölüm 1.
- Benjamin C. Pierce, *Types and Programming Languages*, MIT Press, 2002, Bölüm 5 ("The Untyped Lambda-Calculus") ve Bölüm 6 ("Nameless Representation of Terms").
- N. G. de Bruijn, "Lambda Calculus Notation with Nameless Dummies", *Indagationes Mathematicae* 34, 1972.

**Sıradaki ders:** Lambda calculus 2. Sayı, mantık değeri ve çift olmayan bir dilde sayıları, `if`'i ve çiftleri fonksiyonlarla kodlamak; öncülü bulmanın zor yolu; Y kombinatörüyle adı olmayan fonksiyonlara özyineleme.
