---
title: "17.14 Cebirsel veri tipleri"
description: "Veriyi iki işlemle kurmak: çarpım tipleri (struct, çift) ve toplam tipleri (etiketli birleşim, variant); C'de etiketli birleşim ve switch ile desen eşleme, derleyicinin eksik durum uyarısı; Lean'de eksik desenin reddedilmesi; Fun'da inl/inr/case ve tip çıkarımı; tiplerin cebiri: eleman sayıları, toplama, çarpma, üs, dağılma ve curry eşyapıları ve kaba kuvvetle sınanmaları; özyinelemeli tipler, liste ve ağaç denklemleri, Catalan sayıları."
---

Faz 4'te `struct` ile, Faz 8'de ağaçlar ve listelerle veri yapıları kurduk; Faz 15'teki AST'de "bir düğüm ya bir sayı, ya bir ikili işlem, ya bir değişkendir" yapısını bir `enum` etiket ve bir `union` ile yazdık. Bu ders o kalıbın kuramını veriyor: bütün bu yapılar iki işlemle kuruluyor, **çarpım** ve **toplam**, ve bu işlemler sayıların toplama ve çarpmasıyla aynı yasalara uyuyor. Adındaki "cebir" buradan.

---

## 1. Çarpım ve toplam

**Çarpım tipi** $A \times B$ (Fun'da `A * B`): bir *A* **ve** bir *B*. C'de `struct { A a; B b; }`, C++'ta `std::pair<A, B>`, Fun'da `(a, b)`. İçinden `fst` ve `snd` ile parça alınıyor.

**Toplam tipi** $A + B$: bir *A* **ya da** bir *B*, ve hangisi olduğu bilinir. C'de `enum` etiket + `union`, C++'ta `std::variant<A, B>`, Rust'ta `enum`, Fun'da `inl a` ya da `inr b`. İçine `case` (desen eşleme) ile bakılıyor:

$$
\frac{\Gamma \vdash e : A}{\Gamma \vdash \texttt{inl}\ e : A + B}
\qquad
\frac{\Gamma \vdash e : A + B \quad \Gamma, x : A \vdash e_1 : C \quad \Gamma, y : B \vdash e_2 : C}{\Gamma \vdash \texttt{case}\ e\ \texttt{of inl}\ x \to e_1 \mid \texttt{inr}\ y \to e_2 : C}
$$

`case`'in iki kolu aynı tipte olmalı (T-Eger'in genellemesi; `bool` aslında $1 + 1$, `if` de onun `case`'i).

```text
$ ./fun -tip -e "fun s -> case s of inl x -> x + 1 | inr b -> if b then 1 else 0"
tip: int + bool -> int   (3 birlestirme, tip boyutu 5)
$ ./fun -e "let f = fun s -> case s of inl x -> x + 1 | inr b -> if b then 1 else 0 in (f (inl 41), f (inr true))"
deger: (42, 1)   (1 kapanis, 2 uygulama)
```

İki temel tip daha: **birim** 1 (tek elemanlı; C'de `void` dönüşün, C++'ta `std::monostate`'in yaptığı; Fun'da yok) ve **boş tip** 0 (hiç elemanı yok; C++'ta karşılığı yok, Lean'de `Empty`, Rust'ta `!`). Hepsi birlikte:

| Cebir | Tip | C | C++ |
| --- | --- | --- | --- |
| 0 | boş | yok | yok |
| 1 | birim | `void` (dönüşte) | `std::monostate` |
| *A* + *B* | toplam | etiketli `union` | `std::variant<A, B>` |
| *A* × *B* | çarpım | `struct` | `std::pair<A, B>` |
| *B*^*A* | fonksiyon *A* → *B* | fonksiyon işaretçisi (+ bağlam) | `std::function<B(A)>` |
| 1 + *A* | seçimlik | `A *` (NULL = 1) | `std::optional<A>` |

## 2. C'de toplam tipi

```c
/* adt.c: C'de toplam tipi = etiketli birlesim (tagged union), desen esleme = switch (Ders 17.14). */
#include <stdio.h>
#include <stdlib.h>

/* ---- Ifade = Sayi int | Topla Ifade Ifade | Carp Ifade Ifade | Eksi Ifade ---- */
typedef enum { SAYI, TOPLA, CARP, EKSI } Etiket;
typedef struct Ifade {
    Etiket etiket;                     /* hangi kurucu */
    union {                            /* her kurucunun alanlari (carpim tipleri) ayni bellegi paylasir */
        int sayi;
        struct { struct Ifade *sol, *sag; } ikili;
        struct Ifade *ic;
    };
} Ifade;

static Ifade *yeni(Etiket e) { Ifade *r = malloc(sizeof *r); r->etiket = e; return r; }
static Ifade *sayi(int n) { Ifade *r = yeni(SAYI); r->sayi = n; return r; }
static Ifade *ikili(Etiket e, Ifade *a, Ifade *b) { Ifade *r = yeni(e); r->ikili.sol = a; r->ikili.sag = b; return r; }
static Ifade *eksi(Ifade *a) { Ifade *r = yeni(EKSI); r->ic = a; return r; }

static int degerlendir(const Ifade *e) {
    switch (e->etiket) {              /* desen esleme: her kurucu icin bir kol */
    case SAYI: return e->sayi;
    case TOPLA: return degerlendir(e->ikili.sol) + degerlendir(e->ikili.sag);
    case CARP: return degerlendir(e->ikili.sol) * degerlendir(e->ikili.sag);
#ifndef EKSIK
    case EKSI: return -degerlendir(e->ic);
#endif
    }
    return 0;
}

int main(void) {
    Ifade *e = ikili(TOPLA, sayi(2), ikili(CARP, sayi(3), eksi(sayi(4))));
    printf("2 + 3 * -4 = %d\n", degerlendir(e));
    printf("sizeof(Ifade) = %zu: etiket %zu + en buyuk kol %zu (+ hizalama)\n",
           sizeof(Ifade), sizeof(Etiket), sizeof(((Ifade *)0)->ikili));
    return 0;
}
```

```text
$ ./adt
2 + 3 * -4 = -10
sizeof(Ifade) = 24: etiket 4 + en buyuk kol 16 (+ hizalama)
```

`union` bütün kolları aynı belleğe koyuyor; boyutu en büyük kol kadar. Etiket hangi kolun geçerli olduğunu söylüyor ve `switch` her etiket için bir kol: desen eşleme. C bunun güvenliğini **programcıya** bırakıyor: `e->etiket == SAYI` iken `e->ikili.sol`'u okumak tanımsız davranış ve derleyici bunu engellemiyor. Toplam tipi olan dillerde bir kolun alanlarına yalnızca o kolun deseni içinden erişilebiliyor; yanlış kolu okumak yazılamıyor.

Bir şeyi C bile yapıyor: `switch` bir `enum` üzerindeyse eksik etiketleri uyarıyor. `EKSI` kolunu kaldıralım:

```text
$ clang -Wall -DEKSIK -o adt_eksik adt.c
adt.c:22:13: warning: enumeration value 'EKSI' not handled in switch [-Wswitch]
   22 |     switch (e->etiket) {              /* desen esleme: her kurucu icin bir kol */
      |             ^~~~~~~~~
```

Lean'de aynı hata bir **hata**, program derlenmiyor:

```text
/- Desen.lean: cebirsel veri tipi ve eksik desen eslemenin reddedilmesi (Ders 17.14). -/
inductive Ifade where
  | sayi  : Int → Ifade
  | topla : Ifade → Ifade → Ifade
  | carp  : Ifade → Ifade → Ifade
  | eksi  : Ifade → Ifade

def deger : Ifade → Int
  | .sayi n    => n
  | .topla a b => deger a + deger b
  | .carp a b  => deger a * deger b

#eval deger (.topla (.sayi 2) (.carp (.sayi 3) (.sayi 4)))
```

```text
$ lean Desen.lean
Desen.lean:9:2: error: Missing cases:
(Ifade.eksi _)
```

Ders 17.11'deki ilerleme teoreminin bir parçası buydu: kanonik biçimler önsavı "bir toplam tipinin değeri kurucularından biridir" diyordu, ilerleme de her kurucu için bir kol olmasına dayanıyordu. Eksik desen, iyi tipli bir programın takılabileceği bir boşluk; bu yüzden ML ailesi uyarıyor, Lean ve Rust reddediyor.

## 3. Tiplerin cebiri

Sonlu bir tipin eleman sayısını $|A|$ ile gösterelim. Kurucuların tanımından:

$$
|0| = 0 \qquad |1| = 1 \qquad |A + B| = |A| + |B| \qquad |A \times B| = |A| \cdot |B| \qquad |A \to B| = |B|^{|A|}
$$

Son eşitlik: *A*'nın her elemanı için *B*'den bağımsız bir seçim yapılıyor. `bool → Uc` için iki girdi, her biri üç seçenek: 3² = 9 fonksiyon. Bu sayımları C++'ta derleme zamanında yapan ve kaba kuvvetle kontrol eden bir program:

```cpp
// cebir.cpp: tiplerin cebiri (Ders 17.14). Sonlu tiplerin eleman sayilari toplam, carpim ve uste uyar.
#include <array>
#include <cstdio>
#include <functional>
#include <optional>
#include <set>
#include <utility>
#include <variant>
#include <vector>

// ---- eleman sayisi: |0|=0, |1|=1, |A+B|=|A|+|B|, |A*B|=|A|*|B|, |A->B|=|B|^|A|
enum class Uc { a, b, c };                    // 3 elemanli tip
template <typename T> struct Sayi;
template <> struct Sayi<std::monostate> { static constexpr long n = 1; };    // birim tipi: 1
template <> struct Sayi<bool> { static constexpr long n = 2; };
template <> struct Sayi<Uc> { static constexpr long n = 3; };
template <typename A, typename B> struct Sayi<std::pair<A, B>> { static constexpr long n = Sayi<A>::n * Sayi<B>::n; };
template <typename A, typename B> struct Sayi<std::variant<A, B>> { static constexpr long n = Sayi<A>::n + Sayi<B>::n; };
template <typename A> struct Sayi<std::optional<A>> { static constexpr long n = 1 + Sayi<A>::n; };
template <typename A, typename B> struct Fonk {};                            // A -> B
template <typename A, typename B> struct Sayi<Fonk<A, B>> {
    static constexpr long n = [] { long r = 1; for (long i = 0; i < Sayi<A>::n; i++) r *= Sayi<B>::n; return r; }();
};

// ---- tum elemanlari listele (kaba kuvvetle saymak icin)
template <typename T> std::vector<T> hepsi();
template <> std::vector<bool> hepsi() { return {false, true}; }
template <> std::vector<Uc> hepsi() { return {Uc::a, Uc::b, Uc::c}; }
template <> std::vector<std::monostate> hepsi() { return {std::monostate{}}; }

// ---- esyapi (izomorfizma): A * (B + C) ~ A * B + A * C, gidis-donus kimlik olmali
using Sol = std::pair<bool, std::variant<Uc, std::monostate>>;
using Sag = std::variant<std::pair<bool, Uc>, std::pair<bool, std::monostate>>;
Sag dagit(const Sol &x) {
    if (x.second.index() == 0) return std::pair{x.first, std::get<0>(x.second)};
    return std::pair{x.first, std::get<1>(x.second)};
}
Sol topla_geri(const Sag &y) {
    if (y.index() == 0) { auto [a, b] = std::get<0>(y); return {a, b}; }
    auto [a, c] = std::get<1>(y);
    return {a, c};
}

int main() {
    printf("|bool| = %ld, |Uc| = %ld, |bool * Uc| = %ld, |bool + Uc| = %ld\n", Sayi<bool>::n, Sayi<Uc>::n,
           Sayi<std::pair<bool, Uc>>::n, Sayi<std::variant<bool, Uc>>::n);
    printf("|optional<bool>| = %ld = 1 + 2\n", Sayi<std::optional<bool>>::n);
    printf("|bool -> Uc| = %ld = 3^2, |Uc -> bool| = %ld = 2^3\n", Sayi<Fonk<bool, Uc>>::n, Sayi<Fonk<Uc, bool>>::n);
    printf("|Sol| = %ld, |Sag| = %ld\n", Sayi<Sol>::n, Sayi<Sag>::n);

    // bool -> Uc fonksiyonlarini kaba kuvvetle say: her fonksiyon bir (f(false), f(true)) cifti
    std::set<std::pair<int, int>> fonksiyonlar;
    for (Uc x : hepsi<Uc>()) for (Uc y : hepsi<Uc>()) fonksiyonlar.insert({(int)x, (int)y});
    printf("kaba kuvvet: %zu farkli bool -> Uc fonksiyonu\n", fonksiyonlar.size());

    // dagilma esyapisi: her eleman icin gidis-donus
    int dogru = 0, toplam = 0;
    for (bool a : hepsi<bool>()) {
        for (Uc b : hepsi<Uc>()) { Sol x{a, b}; toplam++; dogru += topla_geri(dagit(x)) == x; }
        Sol x{a, std::monostate{}}; toplam++; dogru += topla_geri(dagit(x)) == x;
    }
    printf("A * (B + C) -> A * B + A * C -> geri: %d/%d eleman ayni\n", dogru, toplam);

    // curry: (A * B -> C) ~ (A -> B -> C)
    std::function<int(bool, Uc)> f = [](bool a, Uc b) { return (a ? 10 : 0) + (int)b; };
    auto curried = [f](bool a) { return [f, a](Uc b) { return f(a, b); }; };
    int esit = 0;
    for (bool a : hepsi<bool>()) for (Uc b : hepsi<Uc>()) esit += f(a, b) == curried(a)(b);
    printf("curry: %d/6 girdide ayni\n", esit);
}
```

```text
$ clang++ -std=c++20 -O2 -o cebir cebir.cpp && ./cebir
|bool| = 2, |Uc| = 3, |bool * Uc| = 6, |bool + Uc| = 5
|optional<bool>| = 3 = 1 + 2
|bool -> Uc| = 9 = 3^2, |Uc -> bool| = 8 = 2^3
|Sol| = 8, |Sag| = 8
kaba kuvvet: 9 farkli bool -> Uc fonksiyonu
A * (B + C) -> A * B + A * C -> geri: 8/8 eleman ayni
curry: 6/6 girdide ayni
```

Sayılardaki her özdeşlik tiplerde bir **eşyapı** (isomorphism) olarak geçerli: iki tip arasında, gidiş-dönüşü kimlik olan bir çift fonksiyon. Eleman sayılarının eşitliği eşyapının varlığını söylüyor (sonlu tiplerde); ama faydalı olan, eşyapının kendisini yazabilmek:

- **Değişme:** $A \times B \cong B \times A$ (`swap`), $A + B \cong B + A$.
- **Birim:** $1 \times A \cong A$, $0 + A \cong A$. $0 \times A \cong 0$: boş tiple çift kurulamaz.
- **Dağılma:** $A \times (B + C) \cong A \times B + A \times C$. `cebir.cpp`'deki `dagit` ve `topla_geri`; 8 elemanın hepsinde gidiş-dönüş kimlik.
- **Üs kuralları:** $C^{A \times B} = (C^B)^A$ (curry: iki argümanlı fonksiyon ↔ fonksiyon döndüren fonksiyon; Ders 17.2'den beri kullandığımız), $C^{A + B} = C^A \times C^B$ (toplam üzerinde bir fonksiyon = her kol için bir fonksiyon: `case`), $(B \times C)^A = B^A \times C^A$.

Dağılma eşyapısını Fun'da yazınca HM kendi kendine doğru tipi buluyor:

```text
$ ./fun -tip -e "fun p -> case fst p of inl a -> inl (a, snd p) | inr b -> inr (b, snd p)"
tip: ('a + 'b) * 'c -> 'a * 'c + 'b * 'c   (11 birlestirme, tip boyutu 13)
$ ./fun -tip -e "fun s -> case s of inl p -> (inl (fst p), snd p) | inr q -> (inr (fst q), snd q)"
tip: 'a * 'b + 'c * 'b -> ('a + 'c) * 'b   (14 birlestirme, tip boyutu 13)
```

$(a + b) \cdot c \to a c + b c$ ve geri: tipler cebirdeki eşitliği harfiyen yazıyor. Faz 6'daki halka aksiyomlarının hepsi (değişme, birleşme, birim, dağılma) tipler arasında eşyapı olarak sağlanıyor; çıkarma ve bölme hariç (tipler doğal sayılar gibi, bir **yarı halka**: "eksi bir tip" yok).

Pratik faydası: bir veri yapısını yeniden düzenlemek bir eşyapı uygulamak. `struct { bool var; int deger; }` ($2 \times \texttt{int}$) ile `std::optional<int>` ($1 + \texttt{int}$) farklı: ilki `var == false` iken anlamsız bir `deger` taşıyabiliyor ($2 \cdot n \ne 1 + n$). Cebir, "geçersiz durumları temsil edilemez yap" ilkesinin hesabını veriyor: tipin eleman sayısı, programın anlamlı durum sayısına eşit olmalı.

## 4. Özyinelemeli tipler

Bir liste ya boş ya da bir eleman ve bir liste: $L = 1 + A \times L$. Bu bir denklem; çözmeye çalışalım:

$$
L = 1 + A L \;\Rightarrow\; L - AL = 1 \;\Rightarrow\; L = \frac{1}{1 - A} = 1 + A + A^2 + A^3 + \cdots
$$

Çıkarma ve bölme tiplerde yok ama sonuç anlamlı: bir liste ya boş (1), ya bir elemanlı (*A*), ya iki elemanlı ($A^2$), ... Bu bir **üreteç fonksiyonu** (Faz 6); $A^n$'in katsayısı *n* uzunluktaki listelerin "şekil" sayısı (1).

İkili ağaç: $T = 1 + T \times T$ (boş ya da iki alt ağaçlı bir düğüm; değerleri saymıyoruz, yalnızca şekli). Üreteç fonksiyonuyla $T(x) = 1 + x\,T(x)^2$; *n* iç düğümlü ağaç sayısı: kök bir düğüm, sol alt ağaçta *i*, sağda *n* − 1 − *i* düğüm:

```c
/* agac_say.c: T = 1 + T * T (bos ya da iki alt agacli dugum). n dugumlu agac sayisi:
   T(x) = 1 + x T(x)^2 denkleminin seri acilimi, Catalan sayilari (Faz 6). */
#include <stdio.h>
int main(void) {
    long long t[16] = {1};                       /* t[n]: n ic dugumlu ikili agac sayisi */
    for (int n = 1; n < 16; n++)
        for (int i = 0; i < n; i++) t[n] += t[i] * t[n - 1 - i];   /* kok + sol (i dugum) + sag (n-1-i) */
    for (int n = 0; n < 16; n++) printf("%lld ", t[n]);
    printf("\n");
    /* liste L = 1 + A * L:  L = 1 / (1 - A) = 1 + A + A^2 + ...: |A| = 2 icin n uzunlukta 2^n liste */
    return 0;
}
```

```text
$ ./agac_say
1 1 2 5 14 42 132 429 1430 4862 16796 58786 208012 742900 2674440 9694845 
```

Catalan sayıları: $\frac{1}{n+1}\binom{2n}{n}$, üreteç fonksiyonu $\frac{1 - \sqrt{1 - 4x}}{2x}$; ikinci dereceden denklem $x T^2 - T + 1 = 0$'ın çözümü. Faz 8'de *n* anahtarlı ikili arama ağacı şekillerini, Faz 15'te belirsiz bir gramerdeki ayrıştırma ağaçlarını sayarken karşılaştığımız dizi.

Bu yaklaşım daha da ileri gidiyor: bir tipin "türevi", o tipteki bir **delik** (bir elemanın çıkarılıp yerinin işaretlendiği yapı) oluyor. $\frac{d}{dA}(A^3) = 3A^2$: üç elemanlı bir demette bir delik açmanın üç yolu, geriye iki eleman kalıyor. Listenin türevi $\frac{1}{(1-A)^2} = L \times L$: delikten öncesi ve sonrası, iki liste. Bu, Huet'nin **fermuar** (zipper) veri yapısı; metin editörlerinde imlecin olduğu yeri verimli düzenlemek için kullanılıyor (McBride, 2001).

---

## Alıştırmalar

**1** – `std::variant<bool, std::optional<bool>>` ve `std::pair<bool, bool>` kaç elemanlı? Aralarında bir eşyapı yaz.

**2** – $C^{A+B} \cong C^A \times C^B$ eşyapısını Fun'da yaz (iki yönde). HM hangi tipleri buluyor?

**3** – `struct Dugum { int tur; int deger; struct Dugum *sol, *sag; }` ile Ders 17.1'deki ifade ağacını temsil eden bir program, tür `SAYI` iken `sol` ve `sag`'ı ne yapmalı? Cebirsel olarak bu yapı ifade ağacından neden "büyük"?

**4** – Rose ağacı (her düğümün bir değeri ve bir alt ağaç **listesi** var): $R = A \times L(R)$. Bunu $L(X) = \frac{1}{1-X}$ ile çözmeye çalış. *A* = 1 için *n* düğümlü rose ağacı sayısı hangi diziyi verir?

<details>
<summary>Cevaplar</summary>

**1** – İlki $2 + (1 + 2) = 5$, ikincisi $2 \cdot 2 = 4$: eşyapı yok, eleman sayıları farklı. (Sonlu tiplerde eleman sayısı eşit değilse eşyapı olamaz.)

**2** – `fun f -> (fun a -> f (inl a), fun b -> f (inr b))` : `('a + 'b -> 'c) -> ('a -> 'c) * ('b -> 'c)`. Geri: `fun p -> fun s -> case s of inl a -> fst p a | inr b -> snd p b` : `('a -> 'b) * ('c -> 'b) -> 'a + 'c -> 'b`.

**3** – Kullanılmayan alanlara bir değer (NULL) koymak zorunda ve tip bunu zorlamıyor. Cebirsel olarak bu yapı $\texttt{int} \times \texttt{int} \times P \times P$ (her alan her zaman var), ifade ağacı ise $\texttt{int} + E \times E + \cdots$; çarpım, toplamdan büyük olduğu için anlamsız durumlar (`tur == SAYI` ve `sol != NULL`) temsil edilebiliyor.

**4** – $R = \frac{A}{1 - R}$, yani $R - R^2 = A$, $R^2 - R + A = 0$: ikili ağaçla aynı denklem (*A* yerine *x*). *n* düğümlü rose ağacı sayısı da Catalan: $C_{n-1}$ (1, 1, 2, 5, 14, ...). İkili ağaçlarla rose ağaçları arasında bilinen bir eşleme var ("sol çocuk, sağ kardeş" gösterimi, Knuth 2.3.2).

</details>

---

## Kaynaklar

- Benjamin C. Pierce, *Types and Programming Languages*, MIT Press, 2002, Bölüm 11 (toplam, çarpım, varyant) ve 20 (özyinelemeli tipler).
- Rod Burstall, David MacQueen ve Donald Sannella, "HOPE: An Experimental Applicative Language", *LISP Conference* 1980 (cebirsel veri tipleri ve desen eşleme).
- Gérard Huet, "The Zipper", *Journal of Functional Programming* 7(5), 1997.
- Conor McBride, "The Derivative of a Regular Type is its Type of One-Hole Contexts", 2001 (taslak makale).
- Ronald L. Graham, Donald E. Knuth ve Oren Patashnik, *Concrete Mathematics*, 2. baskı, 1994, §7.5 (Catalan sayıları ve üreteç fonksiyonları).
- Yaron Minsky, "Effective ML", 2010 (konuşma; "make illegal states unrepresentable").

**Sıradaki ders:** Curry–Howard eşlemesi. Tipler önerme, programlar ispat: ve = çarpım, veya = toplam, ise = fonksiyon, yanlış = boş tip; HM'nin bulduğu tiplerin totoloji olması; Lean'de ispatları program olarak yazmak ve yapıcı mantığın sınırı.
