---
title: "20.9 C++'ta aşamalar"
description: "Şablon metaprogramlama ve constexpr'i derleme zamanının ayrı bir aşaması olarak okumak: şablon argümanı ve constexpr = statik, fonksiyon argümanı = dinamik, if constexpr = statik if, şablon örneklemesi = belleğe alınmış özelleştirme; x^13'ün şablonla 5 çarpmaya inmesi; C++20 dizgi şablon argümanlarıyla derleme zamanında ayrıştırılıp derlenen bir ifade dili, aynı constexpr ayrıştırıcının çalışma zamanında yorumlayıcıyı beslemesi ve Clang'ın polinomu Horner biçiminde iki madd'e indirmesi (yorumlayıcı 34–36 ns, derlenmiş 1,6 ns); derleme zamanı aşamasının sınırları: 1 048 576 adım, 1024 örnekleme derinliği, taşmanın hata olması ve Eratosthenes eleğinin derleme zamanında yaklaşık 500 kat yavaş çalışması."
---

Ders 20.8'de aşamaları C'nin tip sistemiyle ayırdık: `int64_t` bugün, `KodI` yarın. "Yarın" orada gerçek bir gelecekti: kod bir dosyaya yazılıp derleyiciye gönderiliyor, `dlopen` ile geri geliyordu. C++'ın kendisinde böyle bir gelecek zaten var: **derleme zamanı** ile **çalışma zamanı**. Şablonlar ve `constexpr`, derleme zamanında çalışan bir dil; Ders 18.20'deki ifade şablonları (expression templates) bunu bir DSL tekniği olarak kullanmıştı. Bu ders aynı araçları bu fazın gözlüğüyle okuyor: C++ derleyicisi, şablonları işaretli program olarak alan **çevrimdışı bir özelleştirici**.

---

## 1. İki seviyeli program olarak C++

Ders 20.5'teki işaretler C++'ta zaten var:

| Ders 20.5 | C++ | Bilindiği an |
| --- | --- | --- |
| statik parametre | şablon argümanı, `constexpr` değişken | derleme zamanı |
| dinamik parametre | sıradan fonksiyon argümanı | çalışma zamanı |
| `sif` | `if constexpr` | derleme zamanı |
| `dif` | `if` | çalışma zamanı |
| `ozel f (s ...)` | `f<s ...>(...)`: bir örnekleme | — |
| bellek: (f, statik değerler) → f-k | derleyicinin örnekleme tablosu: `f<13>` bir kez üretilir | — |
| `lift` | bir `constexpr` değeri çalışma zamanı ifadesinde kullanmak | — |

Son iki satır önemli. `us_t<13>` yazıldığında derleyici `us_t`'yi `N = 13` için **özelleştiriyor** ve sonucu bir tabloya koyuyor; program başka bir yerde yine `us_t<13>` isterse tablodaki kopyayı kullanıyor. Bu, Ders 20.4'teki `bellek`'in kendisi. Şablon örneklemesi bir kısmi değerlendirme; şablon metaprogramlama, bu değerlendiriciyi programlamak.

```cpp
// us.cpp: C++'ta asamalar (Ders 20.9). N derleme zamaninda, x calisma zamaninda.
#include <cstdint>
// 1) sablon ozyinelemesi: her N icin ayri bir fonksiyon (ozellestirme = ornekleme)
template <unsigned N> int64_t us_t(int64_t x) {
    if constexpr (N == 0) return 1;
    else if constexpr (N % 2 == 0) { int64_t y = us_t<N / 2>(x); return y * y; }
    else return x * us_t<N - 1>(x);
}
// 2) constexpr: ayni fonksiyon hem derleme zamaninda hem calisma zamaninda calisabilir
constexpr int64_t us_c(int64_t x, unsigned n) {
    int64_t r = 1;
    while (n) { if (n & 1) r *= x; x *= x; n >>= 1; }
    return r;
}
int64_t on_uc(int64_t x) { return us_t<13>(x); }
int64_t genel(int64_t x, unsigned n) { return us_c(x, n); }
int64_t sabit() { return us_c(3, 13); }                 // derleyici hesaplayabilir
constexpr int64_t S = us_c(3, 13);                      // derleyici hesaplamak ZORUNDA
static_assert(S == 1594323);
consteval int64_t mutlaka(int64_t x, unsigned n) { return us_c(x, n); }   // yalnizca derleme zamaninda
int64_t sabit2() { return mutlaka(3, 13); }
```

```text
$ c++ -std=c++20 -O2 -S -o - us.cpp
__Z5on_ucx:
	mul	x8, x0, x0
	mul	x8, x8, x0
	mul	x8, x8, x8
	mul	x9, x8, x0
	mul	x0, x9, x8
	ret
__Z5genelxj:
	cbz	w1, LBB1_4
	...
LBB1_2:
	tst	w1, #0x1
	csinc	x9, x8, xzr, ne
	mul	x0, x9, x0
	mul	x8, x8, x8
	cmp	w1, #1
	lsr	w1, w1, #1
	b.hi	LBB1_2
	ret
__Z5sabitv:
	mov	w0, #21459                      ; =0x53d3
	movk	w0, #24, lsl #16
	ret
```

Ders 20.4'teki üç artık program, bu kez C++ derleyicisinden:

- `on_uc`: `N` statik, `x` dinamik; özyineleme ve `if constexpr`'ler gitti, düz çarpmalar kaldı. Şablonun ikili yöntemi 6 çarpma yazıyordu (Ders 20.8'deki gibi); Clang ortak alt ifadeleri birleştirip yeniden ilişkilendirince 5'e indi: *x*², *x*³, *x*⁶, *x*⁷ ve *x*¹³ = *x*⁶ · *x*⁷. Bu, Ders 19.1'deki **en kısa toplama zinciri** (1, 2, 3, 6, 7, 13); Clang onu aramadan, yeniden ilişkilendirme kurallarıyla buldu.
- `genel`: ikisi de dinamik; döngü olduğu gibi kaldı.
- `sabit`: ikisi de statik; 1 594 323 = 0x1853D3 iki komutla yazmaca yükleniyor.

`constexpr`'in ayrıntısı bir seçim: `us_c` iki aşamada da çalışabilen **tek** bir fonksiyon. `sabit()`'te derleyici onu derleme zamanında hesaplamayı **seçti** (optimizasyon); `constexpr int64_t S` ve `consteval` fonksiyonlar derleme zamanını **zorunlu** kılıyor. Ders 20.5'in diliyle: `constexpr` bir fonksiyonun bölümlemesini çağrı yerine bırakıyor, `consteval` onu "her şey statik" diye sabitliyor.

## 2. Derleme zamanında çalışan bir derleyici

Ders 20.8'deki hesap makinesi dilini C++20 ile **derleme zamanında** derleyelim. İki C++20 özelliği gerekiyor: dizgiler şablon argümanı olabiliyor (yapısal tipler) ve `constexpr` fonksiyonlar döngü, yerel değişken, dizi içeren sıradan kodlar olabiliyor:

```cpp
// ifade.cpp: derleme zamaninda calisan bir ifade derleyicisi (Ders 20.9).
// Ayni constexpr ayristirici hem derleme zamaninda (sablonlara) hem calisma zamaninda (yorumlayiciya) calisir.
#include <cstdint>
#include <cstdio>
#include <cstdlib>
#include <ctime>

template <unsigned N> struct Metin {                       // C++20: dizgi, sablon argumani olabilir
    char s[N];
    constexpr Metin(const char (&a)[N]) { for (unsigned i = 0; i < N; i++) s[i] = a[i]; }
};
struct Dugum { char tur; int64_t n; int a, b, c, d; };     // 'n' sayi, 'x', '+', '-', '*', '?'
struct Agac { Dugum d[64]; int sayi = 0, kok = 0; };

struct Ayristirici {                                         // ozyinelemeli inis; constexpr
    const char *g; Agac t;
    constexpr int yeni(char tur) { t.d[t.sayi] = Dugum{tur, 0, 0, 0, 0, 0}; return t.sayi++; }
    constexpr void bos() { while (*g == ' ') g++; }
    constexpr int birincil() {
        bos();
        if (*g == '(') { g++; int e = toplam(); bos(); g++; return e; }
        if (*g == 'x') { g++; return yeni('x'); }
        int e = yeni('n'); int64_t v = 0;
        while (*g >= '0' && *g <= '9') v = v * 10 + (*g++ - '0');
        t.d[e].n = v; return e;
    }
    constexpr int carpim() {
        int e = birincil();
        for (bos(); *g == '*'; bos()) { g++; int y = yeni('*'); t.d[y].a = e; t.d[y].b = birincil(); e = y; }
        return e;
    }
    constexpr int toplam() {
        int e = carpim();
        for (bos(); *g == '+' || *g == '-'; bos()) { int y = yeni(*g++); t.d[y].a = e; t.d[y].b = carpim(); e = y; }
        bos();
        if (*g == '<') {
            g++; int y = yeni('?'); t.d[y].a = e; t.d[y].b = carpim(); bos(); g++;
            t.d[y].c = toplam(); bos(); g++; t.d[y].d = toplam(); return y;
        }
        return e;
    }
};
constexpr Agac ayristir(const char *s) { Ayristirici p{s, {}}; p.t.kok = p.toplam(); return p.t; }

// ---- calisma zamani: yorumlayici ----
int64_t yorumla(const Agac &t, int i, int64_t x) {
    const Dugum &d = t.d[i];
    switch (d.tur) {
    case 'n': return d.n;
    case 'x': return x;
    case '+': return (int64_t)((uint64_t)yorumla(t, d.a, x) + (uint64_t)yorumla(t, d.b, x));
    case '-': return (int64_t)((uint64_t)yorumla(t, d.a, x) - (uint64_t)yorumla(t, d.b, x));
    case '*': return (int64_t)((uint64_t)yorumla(t, d.a, x) * (uint64_t)yorumla(t, d.b, x));
    default:  return yorumla(t, d.a, x) < yorumla(t, d.b, x) ? yorumla(t, d.c, x) : yorumla(t, d.d, x);
    }
}
// ---- derleme zamani: asamali yorumlayici. agac ve dugum numarasi statik, x dinamik ----
template <Metin M> constexpr Agac A = ayristir(M.s);
template <Metin M, int I> int64_t kod(int64_t x) {
    constexpr Dugum d = A<M>.d[I];
    if constexpr (d.tur == 'n') return d.n;
    else if constexpr (d.tur == 'x') return x;
    else if constexpr (d.tur == '+') return (int64_t)((uint64_t)kod<M, d.a>(x) + (uint64_t)kod<M, d.b>(x));
    else if constexpr (d.tur == '-') return (int64_t)((uint64_t)kod<M, d.a>(x) - (uint64_t)kod<M, d.b>(x));
    else if constexpr (d.tur == '*') return (int64_t)((uint64_t)kod<M, d.a>(x) * (uint64_t)kod<M, d.b>(x));
    else return kod<M, d.a>(x) < kod<M, d.b>(x) ? kod<M, d.c>(x) : kod<M, d.d>(x);
}
template <Metin M> int64_t derle(int64_t x) { return kod<M, A<M>.kok>(x); }

#define IFADE "x*x*x - 2*x*x + 3*x - 4"
int64_t polinom(int64_t x) { return derle<IFADE>(x); }
static_assert(A<IFADE>.sayi == 17);                         // derleme zamaninda 17 dugum

static double simdi() { timespec t; clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec + t.tv_nsec * 1e-9; }
int main(int argc, char **argv) {
    const char *s = argc > 1 ? argv[1] : IFADE;              // calisma zamaninda ayni ayristirici
    Agac t = ayristir(s);
    long N = 10000000; volatile int64_t s1 = 0, s2 = 0;
    double a = simdi();
    for (long i = 0; i < N; i++) s1 += yorumla(t, t.kok, i);
    double b = simdi();
    for (long i = 0; i < N; i++) s2 += polinom(i);
    double c = simdi();
    printf("%d dugum; yorumlayici %.2f ns, derleme zamaninda derlenmis %.2f ns, toplamlar %s\n",
           t.sayi, (b - a) / N * 1e9, (c - b) / N * 1e9, s1 == s2 ? "ayni" : "FARKLI");
    return 0;
}
```

Üç parça:

- **`ayristir`**: Ders 20.8'deki özyinelemeli inişli ayrıştırıcının `constexpr` hali; ağacı sabit boyutlu bir dizide kuruyor (C++20'de derleme zamanında `new` mümkün ama ayrılan bellek derleme zamanını terk edemiyor; dizi bu kısıtı aşmanın en kolay yolu).
- **`A<M>`**: dizgi `M` için ağaç, **derleme zamanında** kuruluyor. `static_assert(A<IFADE>.sayi == 17)` bunu kanıtlıyor: derleyici ifadeyi ayrıştırdı ve 17 düğüm saydı. (İlk denemede 14 yazmıştık; derleyici "expression evaluates to '17 == 14'" diyerek düzeltti.)
- **`kod<M, I>`**: Ders 20.8'deki `kodla`'nın şablon hali. Ağaç ve düğüm numarası statik (şablon argümanları), `x` dinamik. `if constexpr` dalları seçiyor; her `kod<M, I>` örneklemesi, ağacın bir düğümünün derlenmiş hali. Ders 20.6'nın diliyle bu, ağaç yorumlayıcısının üretici uzantısı ve onu çalıştıran şey C++ derleyicisinin kendisi.

`ayristir` **iki kez** kullanılıyor: derleme zamanında `A<M>` için, çalışma zamanında `main`'de komut satırından gelen dizgi için. Aynı kaynak kodu, iki aşamada.

```text
$ time c++ -std=c++20 -O2 -Wall -Wextra -o ifade ifade.cpp
c++ ... 0.07s user 0.03s system 129% cpu 0.077 total
$ ./ifade
17 dugum; yorumlayici 36.00 ns, derleme zamaninda derlenmis 1.55 ns, toplamlar ayni
$ c++ -std=c++20 -O2 -S -o - ifade.cpp
__Z7polinomx:
	sub	x8, x0, #2
	mov	x9, #3                          ; =0x3
	madd	x8, x8, x0, x9
	mov	x9, #-4                         ; =0xfffffffffffffffc
	madd	x0, x8, x0, x9
	ret
```

*x*³ − 2*x*² + 3*x* − 4 = ((*x* − 2) · *x* + 3) · *x* − 4: Clang, şablonun ürettiği ifade ağacını Horner biçimine (Ders 6) çevirip iki `madd` (çarp-topla) komutuna indirdi. Ders 20.8'de aynı sonuç için 340–370 ms `run` ödemiştik; burada "run" C++ derleyicisinin bir parçası ve programın kendi derleme süresi 77 ms. Bedeli de belli: ifade programı derlerken bilinmeli. Çalışma anında gelen bir ifade için yine yorumlayıcı (36 ns) ya da Ders 20.8'in yolu gerekiyor.

## 3. Derleme zamanı aşamasının sınırları

Derleme zamanı bir aşama, ama sıradan bir çalışma ortamı değil. Clang'ın onu nasıl yürüttüğü ölçülebilir:

```cpp
// sinir.cpp: derleme zamani asamasinin sinirlari (Ders 20.9)
#include <cstdint>
constexpr int64_t topla(int64_t n) { int64_t s = 0; for (int64_t i = 0; i < n; i++) s += i; return s; }
static_assert(topla(N) == N * (N - 1) / 2);
template <int K> struct Fakt { static constexpr int64_t d = K * Fakt<K - 1>::d; };
template <> struct Fakt<0> { static constexpr int64_t d = 1; };
static_assert(Fakt<D>::d != 0);
```

```text
$ c++ -std=c++20 -fsyntax-only -DN=2000000LL -DD=10 sinir.cpp
sinir.cpp:4:15: error: static assertion expression is not an integral constant expression
sinir.cpp:3:85: note: constexpr evaluation hit maximum step limit; possible infinite loop?
$ c++ -std=c++20 -fsyntax-only -DN=10 -DD=21 sinir.cpp
sinir.cpp:5:63: note: value 51090942171709440000 is outside the range of representable values of type 'int64_t' (aka 'long long')
$ c++ -std=c++20 -fsyntax-only -DN=10 -DD=1100 sinir.cpp
sinir.cpp:5:65: fatal error: recursive template instantiation exceeded maximum depth of 1024
```

| Sınır | Clang'ın varsayılanı | Değiştirmek | Ders 20.4–20.5'teki karşılığı |
| --- | --- | --- | --- |
| `constexpr` değerlendirme adımı | 1 048 576 | `-fconstexpr-steps=` | `kd`'nin açılım derinliği sınırı |
| özyinelemeli örnekleme derinliği | 1024 | `-ftemplate-depth=` | özelleştirme sınırı (2000 kayıt) |
| tanımsız davranış | hata | — | — |

İlk iki sınır, Ders 20.4–20.5'teki sonlanma sorununun C++ hali: derleyici, programcının yazdığı derleme zamanı hesabının biteceğini bilemiyor ve bir sayaçla kendini koruyor. "possible infinite loop?" notu tam olarak `kd`'nin "sonsuz acilim?" uyarısı. Üçüncüsü bir **özellik**: `Fakt<21>` 2⁶³'ü aşıyor ve çalışma zamanında bu tanımsız davranış olurdu (Ders 3.x); sabit ifadelerde tanımsız davranış yasak, derleyici onu hata olarak bildiriyor. Derleme zamanı aşaması, çalışma zamanından **daha sıkı** denetlenen bir C++.

Ve yavaş. Aynı Eratosthenes eleği, bir kez `constexpr` bir değişkenin kurucusunda (derleme zamanı), bir kez `new` ile (çalışma zamanı):

| *M* | derleme süresi (`-O2`, boş program 0,07 s) | çalışma süresi |
| --- | --- | --- |
| 10⁴ | 0,06 s | 0,041 ms |
| 10⁵ | 0,27 s | 0,404 ms |
| 10⁶ | 2,37 s | 4,45 ms |

Asal sayısı her satırda aynı (1229, 9592, 78 498). Derleme zamanında 10⁶ için fazladan yaklaşık 2,3 saniye, çalışma zamanında 4,5 milisaniye: yaklaşık **500 kat**. Clang'ın sabit değerlendiricisi (`ExprConstant.cpp`) bir **ağaç yorumlayıcısı**: C++'ın AST'sini Ders 20.3'teki değerlendirici gibi dolaşıyor. Derleme zamanı aşaması, yorumlanan bir aşama; Ders 20.3'teki kulenin her katında ödenen yük burada da ödeniyor. Clang ekibi bu yüzden sabit ifadeler için bir bytecode yorumlayıcısı geliştiriyor (`-fexperimental-new-constant-interpreter`); Faz 15'teki ağaç yorumlayıcısından bytecode VM'e geçişin aynısı.

Bir ayrıntı: elek ilk denemede çalışma zamanında 0,000 ms ölçüldü. Sebep, `static Elek<M> e;` yazmamızdı: `constexpr` kurucusu olan bir `static` nesne için C++ **sabit başlatma** yapmak zorunda, yani derleyici hesabı sessizce derleme zamanına taşıdı. Bir değerin hangi aşamada hesaplandığı C++'ta her zaman açık değil; `constinit` ve `consteval` bu belirsizliği gidermek için C++20'de eklendi.

## 4. Kısa bir tarih

- **1994**: Erwin Unruh, C++ standart komitesinin bir toplantısında **derlenmeyen** bir program dağıttı: derleyicinin hata mesajları, asal sayıları listeliyordu. Şablonların, tasarlayanların niyetinden bağımsız olarak, derleme zamanında çalışan bir hesaplama dili olduğunun ilk gösterimi.
- **1995**: Todd Veldhuizen, "Using C++ Template Metaprograms": şablonlarla döngü açma ve ifade şablonları; Blitz++ kütüphanesi. Ders 18.20'deki Eigen bu çizginin ürünü.
- **2003**: Veldhuizen, şablonların Turing-tam olduğunu gösterdi; dolayısıyla bir C++ derleyicisinin bir programı derleyip derleyemeyeceği genelde **kararsız**.
- **2011–2020**: `constexpr` (C++11, tek `return` ifadesi), döngü ve yerel değişkenler (C++14), `if constexpr` (C++17), `consteval`, `constinit`, derleme zamanında `new` ve sanal fonksiyonlar (C++20). Şablon metaprogramlamanın işlevsel dili yerine sıradan C++ derleme zamanına taşındı.
- **2025**: Statik yansıma (P2996) C++26 için kabul edildi: derleme zamanında bir tipin üyelerini dolaşmak ve yeni bildirimler üretmek. Ders 20.3'teki homoikonikliğin C++'a gelişi: program, derleme zamanında kendi yapısını bir veri olarak görebilecek.

---

## Alıştırmalar

**1** – `us_t`'yi ikili yöntem yerine tanımdan (`x * us_t<N - 1>(x)`) yaz ve `N` = 13 için Clang'ın kaç `mul` ürettiğini say. Clang yine 5'e iniyor mu? 64 için?

**2** – `ifade.cpp`'deki `kod<M, I>`'nin kaç örneklemesi oluşuyor? `x*x + x*x` gibi aynı alt ifadeyi iki kez içeren bir ifade için örneklemeler paylaşılır mı? Neden?

**3** – `constexpr` bir fonksiyonu derleme zamanında çalıştırınca `printf` çağrısı yapamıyorsun. Neden? Ders 20.4'te S0'ın neden yan etkisiz seçildiğini hatırla.

**4** – Elek tablosundaki 500 kat, Ders 20.3'teki kulenin bir katının katsayısıyla (150–200) aynı mertebede. Bu tesadüf mü?

<details>
<summary>Cevaplar</summary>

**1** – Tanımdan yazınca şablon 13 çarpmalık düz bir zincir üretir, ama Clang'ın yeniden ilişkilendirmesi onu yine **5** `mul`'a indiriyor; 64 için 6 (altı kare alma: en iyisi), 15 için 6. 15'te en kısa toplama zinciri 5 çarpma (Ders 19.1: 1 2 4 5 10 15); Clang ikili yöntemin sonucunda kalıyor. Ders şu: kısmi değerlendirmeden sonra gelen sıradan bir optimize edici, artık programın kalitesini belirgin biçimde değiştirebiliyor, ama arama yapmıyor. Faz 16'daki optimizasyonlar kod üreticilerinin çıktısını temizlemenin ucuz bir yolu; en iyiyi bulmak hâlâ Faz 19'un işi.

**2** – Her farklı (`M`, `I`) çifti için bir örnekleme: ağacın her düğümü bir kez, yani 17. `x*x + x*x`'te iki `x*x` ağaçta **farklı** düğüm numaralarına sahip (ayrıştırıcı her seferinde yeni düğüm açıyor), dolayısıyla paylaşılmaz. Paylaşmak için ayrıştırıcının aynı alt ağaçları birleştirmesi (hash-consing, Ders 19.5) gerekir; o zaman aynı `I` iki yerden istenir ve derleyicinin örnekleme tablosu (bellek) onu bir kez üretir.

**3** – Derleme zamanında yapılan bir yan etki **ne zaman** olacak? Derleyici bir sabit ifadeyi kaç kez değerlendirdiğini, hangi sırayla değerlendirdiğini ya da hiç değerlendirip değerlendirmediğini söz vermiyor; bir yan etki bu kararları gözlenebilir yapardı. S0'da da aynı gerekçe: kısmi değerlendirici bir hesabı öne alabildiği, erteleyebildiği ya da kopyalayabildiği için hesapların yan etkisiz olması gerekiyordu.

**4** – Tesadüf değil, ikisi de yorumlama yükü: bir ağaç yorumlayıcısı her düğümde türüne bakıyor, ortamda değişken arıyor, değerleri genel bir gösterimde (Clang'da `APValue`) tutuyor. Yorumlanan dile ve yorumlayıcının tasarımına göre katsayı 10 ile 1000 arasında değişir; bu iki örnek o aralığın ortasında.

</details>

---

## Kaynaklar

- Todd L. Veldhuizen, "Using C++ Template Metaprograms", *C++ Report* 7(4), 1995.
- Todd L. Veldhuizen, "C++ Templates are Turing Complete", Indiana University teknik raporu, 2003.
- Erwin Unruh, "Primzahlen" (1994); David Vandevoorde, Nicolai M. Josuttis ve Douglas Gregor, *C++ Templates: The Complete Guide*, 2. baskı, 2017, Bölüm 23.
- Bjarne Stroustrup, *A Tour of C++*, 3. baskı, 2022, Bölüm 1.6 ve 7.
- Wyatt Childers ve diğerleri, "Reflection for C++26", P2996R13, 2025.

**Sıradaki ders:** Nitelik gramerleri. Gramerin kurallarına anlam hesaplayan denklemler eklemek, sentezlenmiş ve miras nitelikler, değerlendirme sırasının gramerden çıkarılması ve semantik analizcinin bir tanımdan üretilmesi.
