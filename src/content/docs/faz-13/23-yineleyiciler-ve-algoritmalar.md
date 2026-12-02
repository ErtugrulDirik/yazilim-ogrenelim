---
title: "13.23 Yineleyiciler ve algoritmalar"
description: "Konteynerler ile algoritmaları birbirinden ayıran yineleyiciler: girdi, ileri, çift yönlü, rastgele erişimli ve bitişik kategorilerin C++20 concepts ile sınanması; std::distance'in vector'de 41 ns, list'te 1.6 ms sürmesi; tek geçişlik istream_iterator; <algorithm> ile döngü yazmadan toplam, sayma, nth_element ile ortanca, sort+unique+erase, partition, transform ve remove_if; bir lambdanın derleyicinin ürettiği bir sınıf olduğu: elle yazılmış eşdeğeriyle aynı boyut (16 bayt), main::$_2 tip adı, değerle ve referansla yakalama, mutable, fonksiyon pointer'ına dönüşüm, std::function'ın 32 bayt ve büyük yakalamada heap ayırması; lambdanın satır içine alınıp döngünün cinc'e inmesi; emplace_back'in arkasındaki mükemmel iletim (std::forward) ve kopya sayılarının 2'den 0'a inmesi."
---

Ders 13.22'nin dört konteyneri bambaşka iç yapılara sahip: bitişik bir dizi, bağlı düğümler, bir ağaç, bir hash tablosu. Ama aynı `std::find`, `std::count` ya da `std::accumulate` hepsinde çalışıyor. Bunu mümkün kılan **yineleyiciler** (iterators): konteynerleri algoritmalardan ayıran ve Stepanov'un STL tasarımının merkezinde duran soyutlama. $M$ konteyner ve $N$ algoritma için $M \times N$ uygulama yerine $M + N$: her konteyner yineleyicilerini, her algoritma yineleyiciler üzerindeki işini bir kez yazıyor.

Ders 13.18'de bir ağaç için kendi yineleyicimizi yazdık ve range-for'u çalıştırdık. Bu ders yineleyicilerin **türlerini**, algoritma kütüphanesini ve algoritmalara davranış vermenin standart yolu olan **lambdaları** işliyor.

---

## 1. Yineleyici kategorileri

Her yineleyici aynı işlemleri desteklemiyor. Bir bağlı listede `it + 1000` yazamazsın: bin düğüm atlamak, bin kez `++` demek. Yineleyiciler, destekledikleri işlemlere göre iç içe **kategorilere** ayrılıyor, ve C++20'de her biri bir concept:

| kategori | işlemler | örnek |
| --- | --- | --- |
| girdi (input) | `*it` oku, `++it`, tek geçiş | `istream_iterator` |
| ileri (forward) | + çok geçiş (kopyası aynı yerden tekrar okuyabilir) | `forward_list`, `unordered_map` |
| çift yönlü (bidirectional) | + `--it` | `list`, `map`, `set` |
| rastgele erişimli (random access) | + `it + n`, `it2 - it1`, `it[n]`, `<` | `deque` |
| bitişik (contiguous) | + elemanlar bellekte yan yana (`&*it + 1 == &*(it + 1)`) | `vector`, `array`, `string`, pointer |

```cpp
// kategori.cpp: yineleyici kategorileri ve std::distance'in maliyeti
#include <chrono>
#include <cstdio>
#include <forward_list>
#include <iterator>
#include <list>
#include <sstream>
#include <vector>

template <class It> const char *kategori() {
    if constexpr (std::contiguous_iterator<It>)    return "bitisik (contiguous)";
    else if constexpr (std::random_access_iterator<It>) return "rastgele erisimli";
    else if constexpr (std::bidirectional_iterator<It>) return "cift yonlu";
    else if constexpr (std::forward_iterator<It>)  return "ileri";
    else if constexpr (std::input_iterator<It>)    return "girdi";
    else return "?";
}

int main() {
    std::printf("vector<int>::iterator        %s\n", kategori<std::vector<int>::iterator>());
    std::printf("int*                         %s\n", kategori<int *>());
    std::printf("list<int>::iterator          %s\n", kategori<std::list<int>::iterator>());
    std::printf("forward_list<int>::iterator  %s\n", kategori<std::forward_list<int>::iterator>());
    std::printf("istream_iterator<int>        %s\n", kategori<std::istream_iterator<int>>());

    const int N = 1000000;
    std::vector<int> v(N); std::list<int> l(N);
    auto t0 = std::chrono::steady_clock::now();
    auto dv = std::distance(v.begin(), v.end());            // son - bas: tek cikarma
    auto t1 = std::chrono::steady_clock::now();
    auto dl = std::distance(l.begin(), l.end());            // bir milyon ++
    auto t2 = std::chrono::steady_clock::now();
    std::printf("distance: vector %td (%.0f ns), list %td (%.0f ns)\n", dv,
                std::chrono::duration<double, std::nano>(t1 - t0).count(), dl,
                std::chrono::duration<double, std::nano>(t2 - t1).count());

    std::istringstream g("3 1 4 1 5 9 2 6");                // tek gecislik: okununca gider
    std::vector<int> okunan(std::istream_iterator<int>(g), std::istream_iterator<int>{});
    std::printf("istream'den okunan %zu sayi, son %d\n", okunan.size(), okunan.back());
}
```

```
$ clang++ -std=c++20 -Wall -O2 kategori.cpp -o kt && ./kt
vector<int>::iterator        bitisik (contiguous)
int*                         bitisik (contiguous)
list<int>::iterator          cift yonlu
forward_list<int>::iterator  ileri
istream_iterator<int>        girdi
distance: vector 1000000 (41 ns), list 1000000 (1605292 ns)
istream'den okunan 8 sayi, son 6
```

- **Pointer bir yineleyici.** `int *` en güçlü kategoride. Aslında bütün yineleyici arayüzü, pointer'ın arayüzünün (`*`, `++`, `+`, `-`, `==`) genellemesi olarak tasarlandı: bir C dizisi üzerinde STL algoritmaları doğrudan çalışıyor. `vector<int>::iterator` da `-O2`'de bir pointer'dan ibaret.
- **Algoritmalar kategoriye göre farklı kod seçiyor.** `std::distance`, rastgele erişimli yineleyiciler için `son - bas` (bir çıkarma, 41 ns'in çoğu zaman ölçümünün kendisi), diğerleri için adım adım sayım: bir milyon düğümlük liste için 1.6 ms. Ders 13.20'deki SFINAE ve `if constexpr` tam olarak bu tür seçimler için. `std::sort` ise rastgele erişim **istiyor** ve listeyle derlenmiyor (Ders 13.21'deki hata mesajı); liste kendi `l.sort()`'unu (birleştirme sıralaması) sunuyor.
- **Girdi yineleyicisi tek geçişlik.** `istream_iterator` her `++`'da akımdan bir sayı okuyor, ve okunan geri gelmiyor. "Bitiş" yineleyicisi `istream_iterator<int>{}`, akım bitince ona eşitleniyor. Bir yineleyici çiftiyle `vector`'ün kurucusu sekiz sayıyı tek satırda okudu.

Yineleyici aralıkları her zaman **yarı açık**: `[bas, son)`. `son` son elemanın bir ötesini gösteriyor ve hiç okunmuyor. Boş aralık `bas == son`. C'deki `for (i = 0; i < n; i++)` döngüsünün ve Ders 4.6'daki "dizinin bir ötesi" pointer'ının aynı fikri.

---

## 2. Algoritmalar

`<algorithm>` ve `<numeric>` başlıkları yüzden fazla algoritma sunuyor. Hepsi bir yineleyici aralığı alıyor ve çoğu bir davranış (karşılaştırma, koşul, dönüşüm) parametresi:

```cpp
// algoritma.cpp: dongu yazmadan -- <algorithm> ve <numeric>
#include <algorithm>
#include <cstdio>
#include <numeric>
#include <string>
#include <vector>

static void yaz(const char *ad, const std::vector<int> &v) {
    std::printf("%-26s", ad);
    for (int x : v) std::printf(" %d", x);
    std::printf("\n");
}

int main() {
    std::vector<int> v{5, 3, 8, 3, 9, 1, 5, 7, 3, 2};
    yaz("baslangic", v);
    std::printf("%-26s %d\n", "toplam (accumulate)", std::accumulate(v.begin(), v.end(), 0));
    std::printf("%-26s %td\n", "3 sayisi (count)", std::count(v.begin(), v.end(), 3));
    auto [en_k, en_b] = std::minmax_element(v.begin(), v.end());
    std::printf("%-26s %d..%d\n", "en kucuk..en buyuk", *en_k, *en_b);

    std::vector<int> k = v;
    std::nth_element(k.begin(), k.begin() + k.size() / 2, k.end());       // ortanca, O(n)
    std::printf("%-26s %d\n", "ortanca (nth_element)", k[k.size() / 2]);

    std::sort(k.begin(), k.end());
    k.erase(std::unique(k.begin(), k.end()), k.end());                     // sil-sil deyimi
    yaz("sirali ve tekil", k);

    std::vector<int> c = v;
    auto orta = std::partition(c.begin(), c.end(), [](int x) { return x % 2 == 0; });
    std::printf("%-26s %td cift, sonra tek:", "partition (once ciftler)", orta - c.begin());
    for (int x : c) std::printf(" %d", x);
    std::printf("\n");

    std::vector<int> kare(v.size());
    std::transform(v.begin(), v.end(), kare.begin(), [](int x) { return x * x; });
    yaz("transform (kare)", kare);

    int esik = 4;
    v.erase(std::remove_if(v.begin(), v.end(), [esik](int x) { return x < esik; }), v.end());
    yaz("remove_if (< 4 olanlar)", v);

    std::vector<std::string> kelime{"derleyici", "ayristirici", "lexer", "ast", "ir"};
    std::sort(kelime.begin(), kelime.end(), [](const std::string &a, const std::string &b) {
        return a.size() != b.size() ? a.size() < b.size() : a < b; });
    std::printf("%-26s", "uzunluga gore");
    for (auto &s : kelime) std::printf(" %s", s.c_str());
    std::printf("\n");
}
```

```
$ clang++ -std=c++20 -Wall -O2 algoritma.cpp -o al && ./al
baslangic                  5 3 8 3 9 1 5 7 3 2
toplam (accumulate)        46
3 sayisi (count)           3
en kucuk..en buyuk         1..9
ortanca (nth_element)      5
sirali ve tekil            1 2 3 5 7 8 9
partition (once ciftler)   2 cift, sonra tek: 2 8 3 3 9 1 5 7 3 5
transform (kare)           25 9 64 9 81 1 25 49 9 4
remove_if (< 4 olanlar)    5 8 9 5 7
uzunluga gore              ir ast lexer derleyici ayristirici
```

Birkaç incelik:

- **`nth_element`**, Ders 9.8'deki hızlı seçim (quickselect) algoritması: k'ıncı elemanı, sıralanmış olsaydı olacağı yere $O(n)$ ortalama sürede koyuyor. Ortanca için bütün diziyi sıralamaya ($O(n \log n)$) gerek yok.
- **`unique` ve `remove_if` hiçbir şeyi silmiyor.** Bir algoritma yalnızca yineleyicileri görüyor, konteyneri değil: eleman sayısını değiştiremez. `remove_if` tutulacak elemanları başa toplayıp "yeni son"u döndürüyor; geride kalan elemanları gerçekten silmek konteynerin `erase`'inin işi. Bu iki adıma "sil-sil deyimi" (erase-remove idiom) deniyor. C++20'nin `std::erase_if(v, kosul)`'u ikisini tek çağrıda yapıyor.
- **`partition`** elemanları koşula göre iki gruba ayırıyor ve sınırı döndürüyor, ama grupların içindeki sırayı korumuyor (çıktıda ciftler `2 8`, tekler karışık). Sırayı korumak için `stable_partition`. Ders 9.5'teki hızlı sıralamanın bölümleme adımı.
- **Son `sort`'taki lambda** iki ölçütlü bir karşılaştırma: önce uzunluk, eşitse alfabetik. Bir karşılaştırıcı **katı zayıf sıralama** (strict weak ordering) tanımlamalı: `a < a` yanlış olmalı, ve "karşılaştırılamazlık" geçişli olmalı. `<=` ile yazılmış bir karşılaştırıcı (`a.size() <= b.size()`) `std::sort`'u tanımsız davranışa, pratikte dizinin dışına taşmaya götürüyor.

Çıktıdaki her satır, Faz 9'da elle yazdığımız bir döngünün yerini tutuyor. Adlandırılmış bir algoritma kullanmak **niyeti** söylüyor: `std::count_if` "say" diyor, bir `for` döngüsünün ne yaptığını anlamak için içini okumak gerekiyor.

C++20'nin **ranges**'i (`std::ranges::sort(v)`, Ders 13.21) aynı algoritmaları yineleyici çifti yerine bütün bir aralık alan ve concept'lerle kısıtlanmış biçimde sunuyor, ve `std::views::filter`, `std::views::transform` gibi tembel (lazy) görünümlerle zincirlenebiliyor.

---

## 3. Lambdalar ve kapanışlar

Yukarıdaki algoritmalara davranışı **lambdalarla** verdik: `[](int x) { return x % 2 == 0; }`. Lambda, bir fonksiyonu kullanıldığı yerde, adsız tanımlamanın yolu. Ama makine düzeyinde ne?

```cpp
// kapanis.cpp: bir lambda, derleyicinin urettigi bir sinif
#include <cstdio>
#include <cstdlib>
#include <functional>
#include <new>
#include <string>
#include <typeinfo>

static int yeni_sayisi = 0;
void *operator new(size_t n) { yeni_sayisi++; if (void *p = std::malloc(n)) return p; throw std::bad_alloc(); }
void operator delete(void *p) noexcept { std::free(p); }
void operator delete(void *p, size_t) noexcept { std::free(p); }

// derleyicinin [esik, &sayac](int x) { ... } icin urettiginin elle yazilmis hali
class ElleKapanis {
public:
    ElleKapanis(int esik, int &sayac) : esik_(esik), sayac_(sayac) {}
    bool operator()(int x) const { if (x > esik_) { ++sayac_; return true; } return false; }
private:
    int esik_;          // degerle yakalanan: kopya
    int &sayac_;        // referansla yakalanan: referans (yani bir pointer)
};

int main() {
    int esik = 10, sayac = 0;
    auto lam = [esik, &sayac](int x) { if (x > esik) { ++sayac; return true; } return false; };
    ElleKapanis elle(esik, sayac);
    for (int x : {5, 12, 30, 7}) { lam(x); elle(x); }
    std::printf("sayac = %d (iki kapanis da ayni sayaci artirdi)\n", sayac);
    std::printf("sizeof: lambda %zu, ElleKapanis %zu, yakalamasiz lambda %zu\n",
                sizeof lam, sizeof elle, sizeof([](int x) { return x; }));
    std::printf("tip adi: %s\n", typeid(lam).name());

    esik = 100;                                     // lambda kendi kopyasini tutuyor
    std::printf("esik=100 sonrasi lam(50) = %d\n", lam(50));

    auto kesir = [n = 0]() mutable { return ++n; };   // mutable: kopyalarini degistirebilir
    std::printf("mutable: %d %d %d\n", kesir(), kesir(), kesir());

    int (*fp)(int) = [](int x) { return x * 2; };     // yakalamasiz lambda -> fonksiyon pointer'i
    std::printf("fonksiyon pointer'i: %d\n", fp(21));

    yeni_sayisi = 0;
    std::function<int(int)> f1 = [](int x) { return x + 1; };
    int kucuk = yeni_sayisi;
    std::string buyuk_veri(100, 'x');
    long a = 1, b = 2, c = 3;
    std::function<int(int)> f2 = [buyuk_veri, a, b, c](int x) { return x + (int)buyuk_veri.size() + int(a + b + c); };
    std::printf("std::function: sizeof %zu; yakalamasiz %d new, buyuk yakalamali %d new (string dahil); f2(0) = %d\n",
                sizeof f1, kucuk, yeni_sayisi - kucuk, f2(0));
}
```

```
$ clang++ -std=c++20 -Wall -O2 kapanis.cpp -o kp && ./kp
sayac = 4 (iki kapanis da ayni sayaci artirdi)
sizeof: lambda 16, ElleKapanis 16, yakalamasiz lambda 1
tip adi: Z4mainE3$_2
esik=100 sonrasi lam(50) = 1
mutable: 1 2 3
fonksiyon pointer'i: 42
std::function: sizeof 32; yakalamasiz 0 new, buyuk yakalamali 3 new (string dahil); f2(0) = 106
$ echo 'Z4mainE3$_2' | c++filt -t
main::$_2
```

Bir lambda ifadesi, derleyiciye şunu yaptırıyor:

1. **Adsız bir sınıf** tanımla (adı `main::$_2`: `main` içindeki üçüncü lambda; her lambdanın tipi benzersiz ve yazılamaz, `auto` bu yüzden gerekli).
2. Her **yakalanan değişken** için bir üye: `[esik]` değerle, bir `int` kopyası; `[&sayac]` referansla, bir `int &` (makine düzeyinde bir pointer, Ders 13.3).
3. Gövdeyi o sınıfın **`operator() const`**'u yap.
4. Lambda ifadesinin değeri, bu sınıftan bir nesne: **kapanış** (closure).

`ElleKapanis` bunun elle yazılmış hali, ve iki nesne birebir aynı davranıyor ve aynı boyutta (16 bayt: 4 baytlık `int`, dolgu, 8 baytlık referans). Çıkarımlar:

- **Değerle yakalama, yakalama anının kopyası.** `esik = 100` yaptıktan sonra `lam(50)` hâlâ 10 ile karşılaştırıyor ve 1 döndürüyor. Referansla yakalama ise orijinali görüyor (`sayac` iki kapanıştan da arttı). Ve Ders 13.18'deki sarkan gözlemcinin nedeni de bu: referansla yakalanan bir yerel, kapanıştan önce ölürse kapanış sarkan bir referans tutar.
- **`operator()` varsayılan olarak `const`.** Değerle yakalanan bir üyeyi değiştirmek için `mutable`. `[n = 0]`, C++14'ün başlatmalı yakalaması: kapanışa yeni bir üye ekliyor.
- **Yakalamasız lambda boş bir sınıf** (`sizeof` = 1, Ders 13.9'daki boş tipler) ve sıradan bir fonksiyon pointer'ına dönüşebiliyor: durumu olmadığı için `this`'e de ihtiyacı yok. `qsort` gibi C API'lerine geri çağırma vermenin modern yolu.

### Lambda neden hızlı

Her lambdanın kendi tipi olduğu için, bir lambdayı alan şablon (`std::sort`, `std::count_if`) her lambda için ayrı örnekleniyor ve `operator()` **tam olarak biliniyor**:

```cpp
int say(const int *v, int n, int esik) {
    int k = 0;
    auto buyuk = [esik](int x) { return x > esik; };
    for (int i = 0; i < n; i++) k += buyuk(v[i]);
    return k;
}
```

```
$ clang++ -std=c++20 -O1 -S lambda_asm.cpp -o -
__Z3sayPKiii:
	cmp	w1, #1
	b.lt	LBB0_4
	mov	w8, #0
	mov	w9, w1
LBB0_2:
	ldr	w10, [x0], #4           ; x = *v++
	cmp	w10, w2                 ; x > esik ?
	cinc	w8, w8, gt              ; k += (x > esik)
	subs	x9, x9, #1
	b.ne	LBB0_2
	mov	x0, x8
	ret
```

Kapanış nesnesi bile kaybolmuş: `esik` doğrudan `w2` yazmacında, ve `x > esik` dalsız bir `cinc`'e (koşullu artırma, Ders 7.22) dönüşmüş. Lambda, satır içine alınan bir fonksiyon nesnesi olarak **sıfır maliyetli**. Ders 13.18'deki ölçümde lambda'nın sanal fonksiyondan ve fonksiyon pointer'ından hızlı olmasının nedeni buydu.

### `std::function`: tip silme

Peki farklı tiplerdeki lambdaları **aynı** değişkende tutmak istersek (Ders 13.16'daki fabrika tablosu, Ders 13.18'deki gözlemci listesi)? Her lambdanın tipi farklı. `std::function<int(int)>`, "`int` alıp `int` döndüren **herhangi bir** çağrılabilir şeyi" tutan bir sarmalayıcı: tipi **siliyor** (type erasure). İçeride, Ders 13.10'un sanal fonksiyonlarına benzer bir mekanizma (bir fonksiyon pointer'ları tablosu) ve saklanan nesne için bir alan.

- `sizeof(std::function) = 32` (libc++): küçük kapanışlar için içinde bir tampon (**küçük nesne optimizasyonu**, Ders 13.25'teki SSO'nun kardeşi). Yakalamasız lambda için **sıfır** `new`.
- Büyük bir kapanış (bir `std::string` ve üç `long`, 48 bayt) tampona sığmıyor: heap'e kopyalanıyor. 3 `new`: `buyuk_veri`'nin kendisi, lambdanın yakaladığı kopyası, ve `std::function`'ın kapanışı heap'e koyması.
- Her çağrı dolaylı ve satır içine alınamıyor (Ders 13.18: 81 ms).

Kural: bir lambdayı **hemen** bir algoritmaya veriyorsan şablon parametresi (`auto`) kullan; **saklaman** gerekiyorsa `std::function`.

---

## 4. `emplace_back`'in sırrı: mükemmel iletim

Ders 13.7'de `emplace_back("yerinde")`'nin nesneyi doğrudan vektörün belleğinde kurduğunu gördük. `emplace_back` aldığı argümanları, ne olduklarını bilmeden, `T`'nin kurucusuna nasıl **olduğu gibi** veriyor? lvalue ise kopyalanmalı, rvalue ise taşınmalı:

```cpp
// iletim.cpp: emplace_back'in sirri -- degisken sayida argumani "oldugu gibi" iletmek
#include <cstdio>
#include <memory>
#include <string>
#include <utility>

struct Iz {
    static inline int kopya = 0, tasima = 0;
    std::string s;
    Iz(std::string x, int) : s(std::move(x)) {}
    Iz(const Iz &o) : s(o.s) { ++kopya; }
    Iz(Iz &&o) noexcept : s(std::move(o.s)) { ++tasima; }
};
struct Kutu { Iz ic; template <class... A> explicit Kutu(A &&...a) : ic(std::forward<A>(a)...) {} };

template <class T, class... A>
std::unique_ptr<T> yap_iletmeden(A... a) { return std::unique_ptr<T>(new T(a...)); }                 // degerle: kopyalar

template <class T, class... A>
std::unique_ptr<T> yap(A &&...a) { return std::unique_ptr<T>(new T(std::forward<A>(a)...)); }       // make_unique gibi

int main() {
    Iz i("merhaba", 0);
    auto sifirla = [] { Iz::kopya = Iz::tasima = 0; };
    sifirla(); auto a = yap_iletmeden<Kutu>(i);            std::printf("iletmeden, lvalue:  kopya %d tasima %d\n", Iz::kopya, Iz::tasima);
    sifirla(); auto b = yap<Kutu>(i);                      std::printf("forward, lvalue:    kopya %d tasima %d\n", Iz::kopya, Iz::tasima);
    sifirla(); auto c = yap_iletmeden<Kutu>(Iz("gecici", 0)); std::printf("iletmeden, rvalue:  kopya %d tasima %d\n", Iz::kopya, Iz::tasima);
    sifirla(); auto d = yap<Kutu>(Iz("gecici", 0));        std::printf("forward, rvalue:    kopya %d tasima %d\n", Iz::kopya, Iz::tasima);
    sifirla(); auto e = yap<Kutu>(std::string("yerinde"), 0); std::printf("forward, kurucu argumanlari: kopya %d tasima %d (%s)\n", Iz::kopya, Iz::tasima, e->ic.s.c_str());
}
```

```
$ clang++ -std=c++20 -Wall -O2 iletim.cpp -o il && ./il
iletmeden, lvalue:  kopya 2 tasima 0
forward, lvalue:    kopya 1 tasima 0
iletmeden, rvalue:  kopya 1 tasima 0
forward, rvalue:    kopya 0 tasima 1
forward, kurucu argumanlari: kopya 0 tasima 0 (yerinde)
```

Üç parça:

- **Değişken sayıda şablon parametresi** (`class... A`, "parametre paketi"): sıfır ya da daha fazla tip. `a...`, paketi virgülle ayrılmış argümanlara **açıyor**. C'deki `...` ve `va_list`'in (Ders 13.1, Alıştırma 1) tip güvenli, derleme anındaki hali.
- **İletme referansı** (forwarding reference): `A &&a`, `A` çıkarılan bir şablon parametresi olduğunda Ders 13.7'deki rvalue referansı **değil**. Özel bir çıkarım kuralı var: lvalue verilirse `A = Iz &` ve `A &&` "referans çöküşü" (reference collapsing) ile `Iz &`; rvalue verilirse `A = Iz` ve `A &&` = `Iz &&`. Yani `A`, argümanın değer kategorisini **hatırlıyor**.
- **`std::forward<A>(a)`**: `A` bir lvalue referansıysa `a`'yı lvalue, değilse rvalue olarak geçiriyor. Ders 13.7'deki "adı olan her şey lvalue" kuralını, argüman orijinalde rvalue idiyse geri alıyor. `std::move` koşulsuz bir dönüşüm, `std::forward` **koşullu**.

Sayılar: iletmeden sürüm lvalue'yu iki kez kopyalıyor (parametreye, sonra kurucuya) ve bir rvalue'yu bile kopyalıyor (parametrenin adı var). `forward`'lı sürüm lvalue'yu bir kez kopyalıyor (kaçınılmaz), rvalue'yu taşıyor, ve kurucu argümanları verilirse (`std::string("yerinde"), 0`) `Iz` doğrudan son yerinde kuruluyor: sıfır kopya, sıfır taşıma. `std::make_unique`, `std::make_shared` ve `emplace_back` tam olarak bu `yap` fonksiyonu.

---

## Alıştırmalar

**1** – Ders 13.18'deki `Klasor::iterator`'a C++20'nin `std::forward_iterator` concept'ini sağlatmak için ne eklemek gerekiyor? (`value_type`, `difference_type`, sonek `++`, varsayılan kurucu.) `static_assert(std::forward_iterator<Klasor::iterator>)` ile doğrula, sonra `std::count_if(kok->begin(), kok->end(), ...)` ile ".cpp" ile biten dosyaları say.

**2** – `std::accumulate(v.begin(), v.end(), 0)` ile `std::accumulate(v.begin(), v.end(), 0.0)` farklı sonuç verebilir mi? `v` bir `vector<double>` ise birincisi ne yapar? (İpucu: başlangıç değerinin tipi.)

**3** – Bir lambdanın **kendini** çağırması (özyineleme) neden doğrudan mümkün değil? C++23'ün "explicit object parameter"ı (`[](this auto self, int n)`) ya da `std::function` ile Fibonacci'yi lambda olarak yaz.

**4** – `[=]` (her şeyi değerle) bir üye fonksiyonun içinde kullanılınca `this`'i de yakalıyor (C++20'de kullanımdan kaldırıldı). Bunun nasıl sarkan bir referansa yol açabileceğini, bir nesnenin bir üye fonksiyonundan döndürülen bir lambdayla göster. `[*this]` ne yapıyor?

**5** – `yap`'ı `std::forward` yerine `std::move` ile yaz. Hangi satırın sonucu değişiyor ve neden bu bir hata?

<details>
<summary>Cevaplar</summary>

**1** – `using value_type = Oge; using difference_type = std::ptrdiff_t;`, `iterator() = default;`, `iterator operator++(int) { auto k = *this; ++*this; return k; }`, ve `operator*`'ın `const Oge &` döndürmesi (zaten öyle). Bir de karşılaştırmanın gerçekten "aynı konum" demesi gerekiyor: ileri yineleyiciler çok geçişli olmalı ve iki kopyanın eşitliği anlamlı olmalı. Bizim `==`'miz yalnızca "ikisi de bitti mi" diye baktığı için kurallara tam uymuyor; yığının tepesini de karşılaştırmak gerekir.

**2** – `accumulate`'in ara toplamının tipi başlangıç değerinin tipi. `vector<double>` ile `0` verirsen her adımda toplam bir `int`'e kesilir: `{0.5, 0.5, 0.5}` için sonuç 0. Klasik bir hata; `0.0` ya da `T{}` yazmak gerekiyor. C++17'nin `std::reduce`'u da aynı kurala uyuyor.

**3** – Lambdanın tipi, kendi gövdesi derlenirken henüz tam değil ve kapanış nesnesinin bir adı yok: gövdenin içinden kendine başvuramaz. C++23: `auto fib = [](this auto self, int n) -> long { return n < 2 ? n : self(n - 1) + self(n - 2); };`. C++23 öncesi: `std::function<long(int)> fib = [&fib](int n) { ... fib(n - 1) ... };` (std::function'ın dolaylılığıyla), ya da kendini parametre olarak alan bir lambda: `auto fib = [](auto &self, int n) -> long { ... self(self, n - 1) ... }; fib(fib, 40);`.

**4** – `struct Sayac { int n = 0; auto artirici() { return [=] { return ++n; }; } };` → lambda `this`'i (bir pointer) yakalıyor, `n`'yi değil. `Sayac` yerel bir nesneyse ve fonksiyon lambdayı döndürüyorsa, nesne ölünce lambda sarkan bir `this` tutar. `[*this]` (C++17) nesnenin **kopyasını** yakalıyor: lambda kendi `Sayac`'ına sahip.

**5** – `forward, lvalue` satırı "kopya 0 tasima 1" olur: `std::move` lvalue'yu da koşulsuz rvalue yapıyor ve `i`'nin içi **taşınıp boşaltılıyor**. Çağıran `i`'yi hâlâ kullanacağını düşünüyor ama `i.s` artık boş: `yap`'ın kullanıcıya hiç söylemediği bir yan etki. `std::forward` yalnızca çağıranın zaten vazgeçtiği (rvalue olarak verdiği) şeyleri taşıyor.

</details>

---

## Kaynaklar

- Alexander Stepanov ve Meng Lee, "The Standard Template Library", HP Laboratories Technical Report 95-11, 1995.
- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 13 ("Algorithms"), 14 ("Ranges") ve 7.3.3 (lambda).
- Scott Meyers, *Effective Modern C++*, Bölüm 6 (Madde 31–34: lambda ve yakalama) ve Madde 24–28 (evrensel referanslar, `std::forward`).
- Sean Parent, "C++ Seasoning", GoingNative 2013 ("no raw loops": döngüler yerine algoritmalar).
- cppinsights.io (Andreas Fertig): lambdaların ve range-for'un derleyicinin gözünden yeniden yazılmış hallerini gösteren araç.

**Sıradaki ders:** Akıllı pointer'lar. `unique_ptr`, `shared_ptr` ve `weak_ptr` ile sahipliği tiplere yazmak, ve referans sayımlı bir `shared_ptr`'ı sıfırdan yazmak.
