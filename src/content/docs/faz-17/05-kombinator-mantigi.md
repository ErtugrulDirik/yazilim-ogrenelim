---
title: "17.5 Kombinatör mantığı"
description: "Değişkeni olmayan bir hesaplama dili: S, K ve I kombinatörleri ve indirgeme kuralları; I'nın S ve K'dan elde edilmesi; lambda terimlerini kombinatörlere çeviren parantez soyutlaması algoritması; naif çevirinin boyut patlaması, K ve η kısayolları ve Turner'ın B, C kombinatörleri; üç düzeyin boyut ve adım ölçümleri; değişken yakalamanın tamamen ortadan kalkması ve kombinatör tabanlı makineler."
---

Ders 17.2'deki bütün zorluk değişkenlerden geliyordu: serbest ve bağlı ayrımı, α-dönüşümü, yakalamayı önleyen yerine koyma. Moses Schönfinkel 1924'te, Church'ten bile önce, değişkenleri tamamen ortadan kaldıran bir gösterim önerdi; Haskell Curry bunu "kombinatör mantığı" adıyla geliştirdi. Fikir şu: değişken bağlamak yerine, argümanları belirli kalıplarla dağıtan birkaç sabit fonksiyon (kombinatör) kullan. Her lambda terimi bunlarla yazılabiliyor.

Bu dersteki çeviri algoritması, serinin ilk gerçek **kod üreticisi**: bir dildeki (lambda) programı alıp başka bir dilde (SKI) anlamı aynı olan bir program üretiyor. Ders 17.1'deki cümle burada ilk kez somutlaşıyor: çevirinin doğruluğu "her terim için ikisinin aynı normal biçime ulaşması" demek.

---

## 1. S, K ve I

Üç kombinatör ve kuralları (sol taraf, en az o kadar argümanla uygulanmış bir kombinatör):

$$
I\ x \to x \qquad K\ x\ y \to x \qquad S\ x\ y\ z \to x\ z\ (y\ z)
$$

- **I** (identity): kimlik.
- **K** (Konstanz): sabit fonksiyon; ikinci argümanı atar. Ders 17.3'teki `true` ile aynı.
- **S** (Verschmelzung, "kaynaştırma"): üçüncü argümanı ilk ikisine **dağıtır**, sonra birinciyi ikinciye uygular.

Lambda ile yazılınca $I = \lambda x.\,x$, $K = \lambda x\,y.\,x$, $S = \lambda x\,y\,z.\,x\,z\,(y\,z)$. Ama kombinatör mantığında λ yok: S, K, I ilkel sabitler, terimler yalnızca bunların ve serbest değişkenlerin uygulamaları. Yerine koyma yok, α-dönüşümü yok, yakalama yok; bir adım, ağacın solundaki kombinatöre ve argümanlarına bakıp bir kalıbı başka bir kalıpla değiştirmekten ibaret.

I aslında gereksiz: $S\ K\ K\ x \to K\ x\ (K\ x) \to x$. Yani **S ve K tek başına Turing-tam.** (Tek bir kombinatörle bile yetinmek mümkün: Iota ve Jot dilleri.)

Yorumlayıcıda bir adım, Ders 16'daki gözetleme deliği optimizasyonuna benziyor: uygulama zincirinin "omurgasını" (spine) aşağı inip baştaki kombinatörü ve argümanlarını buluyor, yeterli argüman varsa kuralı uyguluyor, yoksa argümanlarda soldan sağa aramaya devam ediyor:

```c
/* ---- kombinator mantigi: parantez soyutlamasi ve SKI indirgeme ---- */
static int ski_duzey = 2;            /* 0: yalniz S K I, 1: + K ve eta kisayolu, 2: + B ve C (Turner) */
static int kombinator_mu(const Terim *t, const char *c) { return t->tur == DEG && !strcmp(t->ad, c) && t->g == (Terim *)1; }
static Terim *komb(const char *c) { Terim *t = deg(c); t->g = (Terim *)1; return t; }   /* g=1: kombinator isareti */
static int serbest_ski(const char *x, const Terim *t) {
    if (t->tur == DEG) return t->g != (Terim *)1 && !strcmp(t->ad, x);
    return serbest_ski(x, t->g) || serbest_ski(x, t->a);
}
static Terim *soyutla(const char *x, Terim *m) {          /* [x] m: m'de lambda yok */
    if (m->tur == DEG && m->g != (Terim *)1 && !strcmp(m->ad, x)) return komb("I");
    if (ski_duzey >= 1 && !serbest_ski(x, m)) return uyg(komb("K"), m);
    if (m->tur == DEG) return uyg(komb("K"), m);
    if (ski_duzey >= 1 && m->a->tur == DEG && !strcmp(m->a->ad, x) && m->a->g != (Terim *)1 && !serbest_ski(x, m->g))
        return m->g;                                        /* eta: [x](M x) = M */
    if (ski_duzey >= 2 && !serbest_ski(x, m->g)) return uyg(uyg(komb("B"), m->g), soyutla(x, m->a));
    if (ski_duzey >= 2 && !serbest_ski(x, m->a)) return uyg(uyg(komb("C"), soyutla(x, m->g)), m->a);
    return uyg(uyg(komb("S"), soyutla(x, m->g)), soyutla(x, m->a));
}
static Terim *ski_cevir(Terim *t) {
    switch (t->tur) {
    case DEG: return t;
    case UYG: return uyg(ski_cevir(t->g), ski_cevir(t->a));
    default:  return soyutla(t->ad, ski_cevir(t->g));
    }
}
static Terim *ski_adim(Terim *t) {                       /* normal sira: once bastaki kombinator */
    Terim *omurga[256]; int n = 0;
    Terim *b = t;
    while (b->tur == UYG && n < 256) { omurga[n++] = b; b = b->g; }
    /* omurga[n-1] = (b a1), omurga[n-2] = (b a1 a2), ...; argumanlar ai = omurga[n-i]->a */
#define A(i) (omurga[n - (i)]->a)
    Terim *r = NULL; int k = 0;
    if (kombinator_mu(b, "I") && n >= 1) { r = A(1); k = 1; }
    else if (kombinator_mu(b, "K") && n >= 2) { r = A(1); k = 2; }
    else if (kombinator_mu(b, "S") && n >= 3) { r = uyg(uyg(A(1), A(3)), uyg(A(2), A(3))); k = 3; }
    else if (kombinator_mu(b, "B") && n >= 3) { r = uyg(A(1), uyg(A(2), A(3))); k = 3; }
    else if (kombinator_mu(b, "C") && n >= 3) { r = uyg(uyg(A(1), A(3)), A(2)); k = 3; }
    if (r) {                                                /* kalan argumanlari geri ekle */
        for (int i = k + 1; i <= n; i++) r = uyg(r, A(i));
        return r;
    }
    for (int i = 1; i <= n; i++) {                          /* bas takildi: argumanlari soldan saga */
        Terim *y = ski_adim(A(i));
        if (y) {
            Terim *s = b;
            for (int j = 1; j <= n; j++) s = uyg(s, j == i ? y : A(j));
            return s;
        }
    }
#undef A
    return NULL;
}
```

Kombinatörler serbest değişkenlerden ayrılmak için düğümün `g` alanına bir işaret koyarak kuruluyor (`komb`); böylece kullanıcının `S` adlı bir değişkeni kombinatörle karışmıyor.

## 2. Parantez soyutlaması

Bir lambda terimini kombinatörlere çevirmek için tek bir işlem yeterli: $[x]\,M$, "*M*'de *x*'i soyutla", yani $([x]\,M)\ N \to^* M[x := N]$ olan, **içinde x geçmeyen** bir kombinatör terimi kur. Çeviri sonra yapısal:

$$
T[x] = x \qquad T[M\ N] = T[M]\ T[N] \qquad T[\lambda x.\, M] = [x]\, T[M]
$$

İçten dışa çalışıyor: önce gövde çevrilip λ'sız hale getiriliyor, sonra en içteki λ soyutlanıyor. $[x]$ için üç kural:

$$
[x]\, x = I \qquad [x]\, M = K\ M \quad (x \notin \mathrm{FV}(M)) \qquad [x]\,(M\ N) = S\ ([x]\,M)\ ([x]\,N)
$$

Neden doğru? Son kural için: $S\ ([x]M)\ ([x]N)\ a \to ([x]M)\ a\ (([x]N)\ a) \to^* M[x:=a]\ N[x:=a] = (M\ N)[x := a]$. S'nin ne işe yaradığı burada görünüyor: argümanı uygulamanın iki tarafına dağıtmak. Değişkenin "gideceği yerin" bilgisi artık yapının şeklinde.

Bir örnek, `(\x y. x) a b`. Önce $[y]\,x = K\ x$, sonra $[x]\,(K\ x) = S\ ([x]K)\ ([x]x) = S\ (K\ K)\ I$:

```text
$ ./lc -ski=0 -iz -e "(\x y. x) a b"
> (\x y. x) a b
  SKI (11 dugum): S (K K) I a b
     1  K K a (I a) b
     2  K (I a) b
     3  I a
     4  a
-> a   (4 kombinator adimi)
```

`-ski=0` yalnızca bu üç kuralı kullanıyor (ikinci kural yalnızca *M* bir değişken ya da sabitken). `S (K K) I` bir lambda terimi değil, "K'yi argümanın önüne koy" diyen bir kalıp; dört adımda doğru sonucu verdi.

## 3. Boyut patlaması ve iyileştirmeler

Naif çeviri büyük terimler üretiyor: her $[x]$ her uygulama düğümünde bir S ekliyor, iç içe *n* λ için terim boyutu kabaca karesel (en kötü durumda üstel) büyüyor. Üç iyileştirme:

1. **K kısayolu:** *x* *M*'de hiç geçmiyorsa, *M* ne kadar büyük olursa olsun $[x]M = K\ M$. Naif çeviri bunu yalnızca değişkenlerde yapıyor, büyük bir *M*'yi gereksiz yere S'lerle dolaşıyordu.
2. **η kısayolu:** $[x]\,(M\ x) = M$ (*x* *M*'de yoksa). $\lambda x.\, M\ x$ zaten *M* ile aynı fonksiyon (η-eşitliği).
3. **B ve C** (Turner, 1979): S'nin argümanı iki tarafa dağıttığını hatırla. *x* yalnızca bir tarafta geçiyorsa öteki tarafa dağıtmak boşuna:

$$
B\ f\ g\ x \to f\ (g\ x) \qquad C\ f\ g\ x \to f\ x\ g
$$

$$
[x]\,(M\ N) = B\ M\ ([x]N) \quad (x \notin \mathrm{FV}(M)) \qquad [x]\,(M\ N) = C\ ([x]M)\ N \quad (x \notin \mathrm{FV}(N))
$$

B, fonksiyon bileşkesi ($f \circ g$; Ders 17.17'nin ana kavramı), C argüman takası. `soyutla` bunları sırayla deniyor; `ski_duzey` hangi kuralların açık olduğunu belirliyor:

| Terim | düzey 0 (S, K, I) | düzey 1 (+ K, η) | düzey 2 (+ B, C) |
| --- | --- | --- | --- |
| `\x. x` | 1 | 1 | 1 |
| `\x y. x` (`true`) | 7 | 1 | 1 |
| `\x y. y x` | 19 | 9 | 3 |
| `2` | 35 | 11 | 5 |
| `mul` | 109 | 7 | 1 |
| `add` | 631 | 21 | 7 |
| `Y` | 65 | 37 | 21 |
| `pred` | 3115 | 137 | 63 |

(Düğüm sayısı: her kombinatör, değişken ve uygulama bir düğüm.) `add` naif çeviride 631 düğüm, Turner'ın kurallarıyla 7. `mul = \m n f. m (n f)` düzey 2'de tek bir B: çarpma gerçekten bileşke. Kısa çeviriler:

```text
$ ./lc -ski church.lc -e "\x y. y x" -e "2" -e "Y"
> \x y. y x
  SKI (3 dugum): C I
-> C I   (0 kombinator adimi)
> 2
  SKI (5 dugum): S B I
-> S B I   (0 kombinator adimi)
> Y
  SKI (21 dugum): S (C B (S I I)) (C B (S I I))
-> S (C B (S I I)) (C B (S I I))   (0 kombinator adimi)
```

`2 = S B I`: "*f*'yi al, *f* ile *f*'nin bileşkesini döndür" ($S\ B\ I\ f \to B\ f\ (I\ f) \to B\ f\ f = f \circ f$). Y'nin içinde $S\,I\,I$ = `\x. x x` görünüyor: kendini kopyalama.

Adım sayısı da düşüyor. `add 2 3`'ü iki serbest değişkene uygulayıp normal biçime indirgemek:

| | düzey 0 | düzey 1 | düzey 2 |
| --- | --- | --- | --- |
| `add 2 3 f x` boyut | 723 | 59 | 27 |
| kombinatör adımı | 456 | 28 | 12 |

```text
$ ./lc -ski church.lc -e "add 2 3 f x"
> add 2 3 f x
  SKI (27 dugum): B S (B B) (S B I) (S B (S B I)) f x
-> f (f (f (f (f x))))   (12 kombinator adimi)
```

Lambda tarafındaki 6 β adımıyla karşılaştırınca 12 kombinatör adımı fena değil; ama düzey 0'daki 456 adım, naif bir kod üreticisinin doğru ama kullanışsız kod üretebileceğini gösteriyor. Faz 16'daki optimizasyonlarla aynı ders: doğruluk ilk şart, verimlilik ayrı bir iş.

## 4. Değişkensiz hesaplamanın faydası

Kombinatörlerde Ω da var, aynı şekilde ıraksıyor:

```text
$ ./lc -ski -sinir=6 -iz -e "(\x. x x) (\x. x x)"
> (\x. x x) (\x. x x)
  SKI (11 dugum): S I I (S I I)
     1  I (S I I) (I (S I I))
     2  S I I (I (S I I))
     3  I (I (S I I)) (I (I (S I I)))
     4  I (S I I) (I (I (S I I)))
     5  S I I (I (I (S I I)))
     6  I (I (I (S I I))) (I (I (I (S I I))))
-> I (I (I (S I I))) (I (I (I (S I I))))   (6 kombinator adimi)
```

(6 adım sınırında durduruldu; çeviri `S I I (S I I)` kendisine dönüp duruyor.) Kombinatör mantığı lambda calculus kadar güçlü, ama hesaplama kuralları **yerel**: bir adım ağacın küçük bir parçasını değiştiriyor, ortam yok, ad yok. Bu üç yerde işe yaradı:

- **Grafik indirgeme makineleri.** David Turner'ın SASL ve Miranda dilleri (Haskell'in öncülleri) programları B, C, S, K kombinatörlerine derleyip paylaşımlı bir grafikte indirgiyordu; paylaşım Ders 17.4'teki ihtiyaç ile çağrıyı kendiliğinden veriyor. 1980'lerde bu kombinatörleri doğrudan donanımda çalıştıran makineler (SKIM) de yapıldı.
- **Süper kombinatörler ve lambda kaldırma.** Modern fonksiyonel derleyiciler (GHC dahil) sabit S/K yerine programdan türetilen büyük kombinatörler kullanıyor: her iç fonksiyon, serbest değişkenleri parametre olarak alan üst düzey bir fonksiyona dönüştürülüyor (lambda lifting). C'ye çevirirken iç içe fonksiyonları düzleştirmenin yolu bu (Ders 20'de tekrar).
- **Mantık.** Curry, K ve S'nin tiplerinin önermeler mantığının iki aksiyomu olduğunu fark etti (Ders 17.15'teki Curry–Howard eşlemesinin başlangıcı): $K : p \to q \to p$, $S : (p \to q \to r) \to (p \to q) \to p \to r$. Parantez soyutlaması algoritması da mantıktaki **çıkarım teoreminin** ispatı.

---

## Alıştırmalar

**1** – $S\ K\ S\ x$ neye indirgenir? $S\ K\ y$ hangi *y* için kimlik gibi davranır?

**2** – $[x]\,(f\ (g\ x))$'i düzey 0 ve düzey 2 kurallarıyla elle hesapla. Düzey 2 sonucunu B'nin tanımıyla karşılaştır.

**3** – `-ski=1`'de η kuralını kapatırsak `\x y. y x`'in çevirisi ne olur? η kısayolunun doğruluğu neden değerlendirme stratejisine bağlı olabilir?

**4** – Parantez soyutlamasının çıktısında *x* geçmediğini tümevarımla göster. Hangi kural tümevarımın taban durumu?

<details>
<summary>Cevaplar</summary>

**1** – $S\ K\ S\ x \to K\ x\ (S\ x) \to x$; yani $S\ K\ S$ da bir kimlik. Genel olarak $S\ K\ y\ x \to K\ x\ (y\ x) \to x$ her *y* için: $S\ K\ y$, *y* ne olursa olsun kimlik (normal sırada; *y x* hiç hesaplanmıyor).

**2** – Düzey 0: $S\ ([x]f)\ ([x](g\ x)) = S\ (K\ f)\ (S\ (K\ g)\ I)$. Düzey 2: *f*'de *x* yok, B kuralı: $B\ f\ ([x](g\ x))$; $[x](g\ x) = g$ (η). Sonuç $B\ f\ g$: tam olarak $f \circ g$, B'nin tanımı.

**3** – η olmadan $[x](y\ x)$ = $S\ (K\ y)\ I$, sonra bunun $[y]$'si: $S\ (S\ (K\ S)\ (S\ (K\ K)\ I))\ (K\ I)$ gibi daha uzun bir terim. η, $\lambda x.\, M\ x$ ile *M*'nin her argümanda aynı davrandığını söylüyor; ama *M*'nin hesaplanması ıraksıyorsa (değer ile çağrıda *M* = Ω gibi) $\lambda x.\, \Omega\ x$ bir değer, Ω değil. Ders 17.3'teki Z kombinatörü tam bu farktan yararlanıyordu.

**4** – Terimin yapısı üzerine tümevarım. Taban: $[x]\,x = I$ ve $[x]\,M = K\ M$ (*x* *M*'de yok); ikisinde de *x* geçmiyor. Adım: $[x](M\ N) = S\ ([x]M)\ ([x]N)$; tümevarım hipoteziyle $[x]M$ ve $[x]N$'de *x* yok, S de bir sabit. B, C ve η kuralları *x*'in geçmediği parçaları olduğu gibi bırakıyor, gerisi yine hipotezden.

</details>

---

## Kaynaklar

- Moses Schönfinkel, "Über die Bausteine der mathematischen Logik", *Mathematische Annalen* 92, 1924.
- Haskell B. Curry ve Robert Feys, *Combinatory Logic*, Cilt 1, North-Holland, 1958.
- David A. Turner, "A New Implementation Technique for Applicative Languages", *Software: Practice and Experience* 9(1), 1979.
- J. Roger Hindley ve Jonathan P. Seldin, *Lambda-Calculus and Combinators: An Introduction*, Cambridge, 2008, Bölüm 2–3.
- Simon L. Peyton Jones, *The Implementation of Functional Programming Languages*, Prentice Hall, 1987, Bölüm 16 (SK kombinatörleri) ve 13 (süper kombinatörler).

**Sıradaki ders:** İşlemsel semantik, küçük adım. Kucuk dili için geçiş kuralları: ifadeler, atama, sıra, if ve while; kuralları birebir C fonksiyonlarına çevirmek ve programın her adımda hangi kuralın uygulandığını izlemek; takılan programlar.
