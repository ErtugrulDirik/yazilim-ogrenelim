---
title: "13.19 Şablonlar (template) 1"
description: "Ders 8.23'teki makro ve void* genelliğinin dildeki hali: en_buyuk<T> fonksiyon şablonu ve tip çıkarımı, Yigin<T, N> sınıf şablonu ve tip olmayan parametre; derleyicinin her T için ayrı bir fonksiyon ürettiği örnekleme ve nm'de görünen bozulmuş adlar (_Z8en_buyukIiERKT_S2_S2_), yalnızca kullanılan üye fonksiyonların örneklenmesi; ördek tiplemesi: operator< olmayan bir tipte hatanın şablonun içinden gelmesi ve tip çıkarımı çatışması; tanımın başlıkta olması gerektiği, aksi halde bağlayıcı hatası, ve açık örnekleme; kod şişmesi ölçümü: 50 tip için std::sort 239 KB ve 2.6 s, qsort 11.6 KB ve 0.6 s."
---

Ders 8.23'te C'de "genel" (generic) veri yapıları yazmanın üç yolunu denedik: `void *` (her eleman bir pointer, karşılaştırma bir geri çağırma), makrolar (her tip için kodu önişlemciyle kopyala), ve `_Generic` (derleme anında tipe göre seçim). Birincisi yavaş ve tip güvensizdi, ikincisi hızlı ama hata mesajları okunmaz ve hata ayıklanamazdı. C++'ın **şablonları** (templates) ikincisinin dil tarafından desteklenen, tip denetimli hali: derleyici, ihtiyaç duyulan her tip için kodu **kendisi kopyalıyor**.

Bu ve sonraki iki derste şablonları işleyeceğiz. Bu fazın girişinde dendiği gibi şablon metaprogramlama başlı başına bir **kod üretme** biçimi: Faz 18–20'deki kod üreticilerinin C++ içindeki atası.

---

## 1. Fonksiyon ve sınıf şablonları

```cpp
// sablon.cpp: fonksiyon ve sinif sablonlari
#include <cstdio>
#include <cstring>
#include <string>
#include <stdexcept>

template <class T>
const T &en_buyuk(const T &a, const T &b) { return a < b ? b : a; }

template <class T, size_t N>                     // tip parametresi ve tip olmayan parametre
class Yigin {
public:
    void it(const T &x) { if (n_ == N) throw std::length_error("yigin dolu"); v_[n_++] = x; }
    T cek() { if (n_ == 0) throw std::length_error("yigin bos"); return v_[--n_]; }
    bool bos() const { return n_ == 0; }
    static constexpr size_t kapasite = N;
private:
    T v_[N];
    size_t n_ = 0;
};

int main() {
    std::printf("en_buyuk(3, 7) = %d\n", en_buyuk(3, 7));                 // T = int, cikarildi
    std::printf("en_buyuk(2.5, 1.5) = %g\n", en_buyuk(2.5, 1.5));         // T = double
    std::string a = "elma", b = "armut";
    std::printf("en_buyuk(elma, armut) = %s\n", en_buyuk(a, b).c_str());   // T = std::string
    std::printf("en_buyuk<double>(3, 2.5) = %g\n", en_buyuk<double>(3, 2.5)); // acikca

    Yigin<int, 4> yi;
    for (int i = 1; i <= 4; i++) yi.it(i * i);
    std::printf("Yigin<int, 4>: sizeof %zu, kapasite %zu, cekilenler:", sizeof yi, decltype(yi)::kapasite);
    while (!yi.bos()) std::printf(" %d", yi.cek());
    Yigin<std::string, 2> ys;
    ys.it("bir"); ys.it("iki");
    try { ys.it("uc"); } catch (const std::exception &h) { std::printf("\nYigin<string, 2>: %s, sizeof %zu\n", h.what(), sizeof ys); }
}
```

```
$ clang++ -std=c++20 -Wall -O0 sablon.cpp -o s && ./s
en_buyuk(3, 7) = 7
en_buyuk(2.5, 1.5) = 2.5
en_buyuk(elma, armut) = elma
en_buyuk<double>(3, 2.5) = 3
Yigin<int, 4>: sizeof 24, kapasite 4, cekilenler: 16 9 4 1
Yigin<string, 2>: yigin dolu, sizeof 56
```

- **`template <class T>`** bir **şablon parametresi** bildiriyor. `T` henüz bir tip değil, bir yer tutucu. (`class` yerine `typename` da yazılabiliyor, aynı anlamda.)
- **Tip çıkarımı.** `en_buyuk(3, 7)` çağrısında derleyici argümanlara bakıp `T = int` olduğunu **çıkarıyor** (template argument deduction). `en_buyuk<double>(3, 2.5)` ise `T`'yi açıkça veriyor: `3` bir `double`'a dönüştürülüyor.
- **Tip olmayan parametre.** `size_t N`, derleme anında bilinen bir **değer**. `Yigin<int, 4>`'ün dizisi tam 4 elemanlı ve yığında, `malloc` yok: `sizeof` = 4 × 4 + 8 (sayaç) = 24. `Yigin<std::string, 2>` = 2 × 24 + 8 = 56. `std::array<T, N>` tam olarak böyle bir şablon.
- **`Yigin<int, 4>` bir tip, `Yigin` değil.** `Yigin` bir şablon: tip üreten bir "fonksiyon". `Yigin<int, 4>` ile `Yigin<int, 5>` birbiriyle hiçbir ilişkisi olmayan iki ayrı tip.

---

## 2. Örnekleme: derleyici kod üretiyor

`en_buyuk`'u yazdığımızda derleyici hiçbir makine kodu üretmiyor: bir şablon tek başına derlenemez, `T`'nin ne olduğu bilinmiyor. Kod, şablonu **somut bir tiple kullandığımızda** üretiliyor. Buna **örnekleme** (instantiation) deniyor. Nesne dosyasına bakalım:

```
$ clang++ -std=c++20 -O0 -c sablon.cpp -o s.o && nm s.o | ... | c++filt
__Z8en_buyukIiERKT_S2_S2_       int const& en_buyuk<int>(int const&, int const&)
__Z8en_buyukIdERKT_S2_S2_       double const& en_buyuk<double>(double const&, double const&)
__Z8en_buyukINSt3__112basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEEERKT_S9_S9_
                                std::__1::basic_string<...> const& en_buyuk<std::__1::basic_string<...>>(...)
__ZN5YiginIiLm4EE2itERKi        Yigin<int, 4ul>::it(int const&)
__ZN5YiginIiLm4EE3cekEv         Yigin<int, 4ul>::cek()
__ZNK5YiginIiLm4EE3bosEv        Yigin<int, 4ul>::bos() const
__ZN5YiginIiLm4EEC1Ev           Yigin<int, 4ul>::Yigin()
__ZN5YiginINSt3__112basic_stringI...ELm2EE2itERKS6_
                                Yigin<std::__1::basic_string<...>, 2ul>::it(...)
__ZN5YiginINSt3__112basic_stringI...ELm2EEC1Ev / D1Ev
                                Yigin<std::__1::basic_string<...>, 2ul>::Yigin() / ~Yigin()
```

**Üç** ayrı `en_buyuk` fonksiyonu var: `int`, `double` ve `std::string` için. Her biri, `T`'nin yerine o tip yazılarak derlenmiş, tamamen bağımsız bir fonksiyon. Ders 8.23'teki makroların yaptığı metin kopyalamanın aynısı, ama tip denetimiyle ve hata ayıklayıcının görebileceği adlarla.

Bozulmuş adlara Ders 13.3'ün kurallarıyla bakalım: `_Z8en_buyuk` `I i E` ad, ardından `I...E` arasında **şablon argümanları**: `i` = `int`. `Yigin` `I i Lm4E E`: argümanlar `int` ve `L m 4 E` = "`unsigned long` tipinde 4 değerli sabit". `std::string` argüman olarak girince ad, `basic_string<char, char_traits<char>, allocator<char>>`'ın tamamını taşıyor ve 80 karakteri aşıyor. Büyük şablon kütüphanelerinde bozulmuş adların kilobaytlarca olması alışılmadık değil.

**Yalnızca kullanılanlar örnekleniyor.** `Yigin<std::string, 2>` için `it`, kurucu ve yıkıcı var, ama `cek` ve `bos` **yok**: programda o tip için hiç çağrılmadılar. Bir sınıf şablonunun üye fonksiyonları, yalnızca kullanıldıklarında örnekleniyor. Bu, şablonlarda bir özellik olarak kullanılıyor: `std::vector<T>`'nin `operator==`'ü `T`'nin `==`'si olmasını gerektiriyor, ama `==`'siz bir tiple de vektör kurabiliyorsun, yeter ki `v1 == v2` yazma.

### Ördek tiplemesi ve hata mesajları

`en_buyuk`, `T` hakkında hiçbir şey söylemiyor. Yalnızca gövdesinde `a < b` yazıyor. Şablon, `<` operatörü olan **her** tiple çalışıyor: "ördek gibi yürüyorsa ve ördek gibi ötüyorsa, ördektir" (duck typing). Ama derleme zamanında. Peki `<`'si olmayan bir tip?

```cpp
#include <string>
template <class T> const T &en_buyuk(const T &a, const T &b) { return a < b ? b : a; }
struct Nokta { double x, y; };
int f(){ Nokta p{1,2}, q{3,4}; en_buyuk(p, q); return en_buyuk(3, 2.5); }
```

```
$ clang++ -std=c++20 -c hata.cpp
hata.cpp:4:55: error: no matching function for call to 'en_buyuk'
hata.cpp:2:29: note: candidate template ignored: deduced conflicting types for parameter 'T' ('int' vs. 'double')
hata.cpp:2:73: error: invalid operands to binary expression ('const Nokta' and 'const Nokta')
hata.cpp:4:32: note: in instantiation of function template specialization 'en_buyuk<Nokta>' requested here
```

İki tür hata:

- **Çıkarım çatışması.** `en_buyuk(3, 2.5)`: ilk argüman `T = int`, ikincisi `T = double` diyor. Şablon çıkarımı **dönüşüm yapmıyor** (Ders 13.3'teki aşırı yüklemenin aksine): ya tam eşleşme, ya hiç.
- **Örnekleme hatası.** `en_buyuk(p, q)` çağrısı sorunsuz çıkarılıyor (`T = Nokta`). Hata **şablonun gövdesinden**, 2. satırdaki `a < b`'den geliyor, ve not satırı, bu gövdenin `en_buyuk<Nokta>` örneklenirken derlendiğini söylüyor. Kullanıcı kendi kodunda hata yapmış (Nokta'ya `<` tanımlamamış), ama derleyici ona kütüphanenin içini gösteriyor. Burada iki satır; `std::sort`'a karşılaştırılamaz bir tip verince bu zincir onlarca satır olabiliyor, ve her satırda bir önceki kısımdaki gibi yüz karakterlik tip adları. C++ şablon hata mesajlarının kötü şöhreti buradan. Ders 13.21'deki **concepts**, şablonun gereksinimlerini imzaya yazarak hatayı çağrı yerine taşıyor.

---

## 3. Şablonlar başlık dosyasında

Ders 2.11'den beri bildirimleri başlığa, tanımları `.cpp`'ye koyuyoruz. Bir şablonla bunu yapalım:

```cpp
// kare.hpp
template <class T> T kare(T x);
// kare.cpp
#include "kare.hpp"
template <class T> T kare(T x) { return x * x; }
// kmain.cpp
#include <cstdio>
#include "kare.hpp"
int main() { std::printf("%d %g\n", kare(7), kare(1.5)); }
```

```
$ clang++ -std=c++20 kare.cpp kmain.cpp -o k
Undefined symbols for architecture arm64:
  "double kare<double>(double)", referenced from:
      _main in kmain-4fe804.o
  "int kare<int>(int)", referenced from:
      _main in kmain-4fe804.o
ld: symbol(s) not found for architecture arm64
```

`kmain.cpp` derlenirken derleyici `kare<int>`'e ihtiyaç duyuyor ama gövdeyi görmüyor; "başka bir yerde örneklenmiştir" diyerek bir sembol referansı bırakıyor. `kare.cpp` derlenirken ise gövde var ama hiç kimse onu bir tiple **kullanmıyor**: hiçbir şey örneklenmiyor. İki dosya, birbirinin bilgisi olmadan derlendiği için (Ders 2.11, ayrı derleme) kimse `kare<int>`'i üretmiyor.

İki çözüm:

- **Tanımı başlığa koy.** Standart kütüphanenin neredeyse tamamı böyle: `<vector>`, `<algorithm>`, `<string>` binlerce satırlık şablon kodu, ve her `#include` ile her `.cpp` dosyasında yeniden derleniyor (Ders 13.28'de bunun derleme süresine maliyeti).
- **Açık örnekleme** (explicit instantiation). `.cpp` dosyasına hangi tipler için örnekleneceğini yaz:

```cpp
template int kare<int>(int);
template double kare<double>(double);
```

```
$ clang++ -std=c++20 kare.cpp kmain.cpp -o k && ./k
49 2.25
$ nm kare.o | c++filt | grep kare
000000000000001c T double kare<double>(double)
0000000000000000 T int kare<int>(int)
```

Bedeli: şablon yalnızca listelenen tiplerle kullanılabilir. Bir kütüphane, desteklediği tipler kısıtlı olduğunda (örneğin yalnızca `float` ve `double`) bu yolu seçip derleme süresinden kazanıyor. `extern template` bildirimi de ters yönden aynı işi yapıyor: "bu örneklemeyi burada üretme, başka bir dosyada var".

Aynı şablon birden çok `.cpp` dosyasında aynı tiple örneklenirse (her dosya `<vector>`'ü içerip `std::vector<int>` kullanıyorsa), her nesne dosyasında bir kopya oluyor. Bağlayıcı bunları **zayıf semboller** (weak symbols) olarak işaretleyip birini tutuyor ve gerisini atıyor (Ders 13.28, tek tanım kuralı).

---

## 4. Kod şişmesi

Her farklı tip, şablon kodunun **bir kopyası** demek. Ölçelim: N farklı struct tipi için birer `std::vector<T>` ve onu sıralayan bir fonksiyon, bir de aynı işi `qsort` ile yapan C tarzı sürüm. Programları bir Python betiği üretiyor:

```python
# uret.py: N farkli tip icin std::sort ornekleyen (sablon) ya da tek bir qsort kullanan (void*) program uret
import sys
n, tur = int(sys.argv[1]), sys.argv[2]
print("#include <algorithm>\n#include <vector>\n#include <cstdlib>\n#include <cstdio>")
for i in range(n):
    print(f"struct T{i} {{ int k; double pay[{i % 4}]; }};")
    if tur == "sablon":
        print(f"__attribute__((noinline)) void sirala{i}(std::vector<T{i}> &v) {{ std::sort(v.begin(), v.end(), [](const T{i} &a, const T{i} &b) {{ return a.k < b.k; }}); }}")
    else:
        print(f"static int kars{i}(const void *a, const void *b) {{ return ((const T{i} *)a)->k - ((const T{i} *)b)->k; }}")
        print(f"__attribute__((noinline)) void sirala{i}(std::vector<T{i}> &v) {{ std::qsort(v.data(), v.size(), sizeof(T{i}), kars{i}); }}")
print("int main() { long t = 0;")
for i in range(n):
    print(f"  {{ std::vector<T{i}> v(100); for (int j = 0; j < 100; j++) v[j].k = (j * 37) % 100; sirala{i}(v); t += v[0].k; }}")
print('  std::printf("%ld\\n", t); }')
```

```
$ for n in 1 10 50; do for t in sablon qsort; do
>   python3 uret.py $n $t > g.cpp
>   clang++ -std=c++20 -O2 g.cpp -o g          # suresi once/sonra date ile olculdu
>   size -m g | grep __text
> done; done
   N      tur  __text (bayt)    derleme (s)
   1   sablon           3840           0.27
   1    qsort            292           0.24
  10   sablon          46880           0.67
  10    qsort           2408           0.29
  50   sablon         239072           2.58
  50    qsort          11572           0.58
```

| | 50 tip için kod | tip başına | derleme süresi |
| --- | --- | --- | --- |
| `std::sort` (şablon) | 239 KB | ~4.7 KB | 2.6 s |
| `qsort` (`void *`) | 11.6 KB | ~0.2 KB | 0.6 s |

Her yeni tip, `std::sort`'un bütün makinesinin (introsort, ekleme sıralaması, yığın sıralaması, bölümleme) yeni bir kopyası. `qsort` sürümünde ise tek bir `qsort` kütüphanede duruyor, ve her tip için yalnızca küçük bir karşılaştırma fonksiyonu var. Ders 13.18'deki ölçüm bu ödünleşmenin öbür yüzüydü: şablon sürümü karşılaştırmayı satır içine alıp %40 daha hızlı sıralıyordu.

Buna **kod şişmesi** (code bloat) deniyor ve gerçek bir sorun: büyük C++ programlarının ikili dosyalarının büyük kısmı şablon örneklemeleri, ve büyük kod talimat önbelleğine (Ders 7.25) sığmayınca hız kazancının bir kısmı geri gidiyor. Hafifletme yolları:

- **Ortak kodu şablonun dışına çıkar.** Tipe bağlı olmayan iş (bellek ayırma, bayt kopyalama) şablon olmayan bir temel sınıfa ya da yardımcı fonksiyona gidebilir. Bu, `void *` tasarımıyla şablonu birleştirmek: dışarıda tip güvenli bir şablon arayüzü, içeride tek bir `void *` uygulaması ("thin template" ya da "type erasure" deyimi). LLVM'in `SmallVector<T, N>`'i büyük kısmını `SmallVectorBase` adlı şablonsuz bir temelde tutuyor.
- **Aynı kodu katlamak.** Farklı tipler için üretilen kod bazen bayt bayt aynı çıkıyor (`std::vector<int *>` ile `std::vector<char *>`). Bağlayıcının "aynı kod katlama" (identical code folding, ICF) seçeneği bunları birleştirebiliyor.
- **Açık örnekleme ve `extern template`** derleme süresini (her dosyada yeniden örneklemeyi) düşürüyor, ama kod boyutunu değil.

---

## Alıştırmalar

**1** – `en_buyuk`'u iki farklı tip parametresiyle yaz (`template <class A, class B> auto en_buyuk(const A &a, const B &b)`). `en_buyuk(3, 2.5)` artık ne döndürüyor, hangi tipte? Dönüş tipi neden `const T &` olamaz?

**2** – Ders 13.8'deki `BigInt` ile `en_buyuk(BigInt(5), BigInt(3))` çalışıyor mu? Hangi operatöre ihtiyaç var? Dönüş değeri bir referans: `auto &r = en_buyuk(BigInt(5), BigInt(3));` satırından sonra `r`'yi kullanmak neden tehlikeli?

**3** – `Yigin<T, N>`'yi `std::vector<T>` tabanlı, sınırsız bir sürümle değiştir ve `N` parametresini kaldır. `Yigin<int>` ile `Yigin<long>` için örneklenen kod, `nm` ile kaç fonksiyon? `-O2` ile derleyince bunların bir kısmı neden kayboluyor?

**4** – `uret.py`'yi `std::sort` yerine `std::stable_sort` ile çalıştır. Tip başına kod büyüklüğü değişiyor mu? Aynı 50 tip için `T{i}`'lerin hepsini aynı yap (`pay[0]`): `-Wl,-icf=all` (Linux'ta lld) ya da macOS'ta bağlayıcının desteklediği bir seçenekle kodun ne kadarı katlanıyor?

**5** – Bir şablonun içinde `T::deger` yazdığında derleyici bunun bir tip mi yoksa bir değer mi olduğunu bilemiyor (`T` henüz bilinmiyor). `typename T::deger_tipi x;` neden gerekli? (İpucu: "iki aşamalı arama" ve "bağımlı adlar".)

<details>
<summary>Cevaplar</summary>

**1** – `return a < b ? b : a;` ifadesinin tipi, iki dalın ortak tipi: `int` ile `double` için `double` (Ders 3'teki olağan aritmetik dönüşümler). `en_buyuk(3, 2.5)` = 3.0, tipi `double`. Referans döndüremez, çünkü sonuç ne `a` ne `b`: dönüştürülmüş geçici bir değer, ve ona referans döndürmek fonksiyon bitince sarkan bir referans olur. `auto` değerle döndürüyor.

**2** – Çalışıyor: `en_buyuk` yalnızca `operator<` istiyor, `BigInt`'te `<=>` var ve `<`'yi veriyor. Tehlike: argümanlar iki **geçici** `BigInt`, ve `en_buyuk` onlardan birine referans döndürüyor. Geçiciler satırın sonunda yıkılıyor ve `r` yıkılmış bir nesneyi gösteriyor (ASan: stack-use-after-scope). `std::max` da aynı tuzağa sahip; bu yüzden `const auto r = std::max(...)` (değerle) yazmak güvenli.

**3** – Her `T` için `it`, `cek`, `bos`, kurucu, yıkıcı, ve `std::vector<T>`'nin kullanılan üyeleri (`push_back`, yeniden yerleştirme yolu, `back`, `pop_back`...). `-O2`'de küçük üye fonksiyonların neredeyse hepsi çağrıldıkları yere satır içine alınıyor ve ayrı sembol olarak kalmıyor; geriye büyük ve soğuk yollar (yeniden yerleştirme gibi) kalıyor.

**4** – Ölçüm senin. `stable_sort` birleştirme sıralaması ve geçici bir tampon kullanıyor, kodu daha büyük. Bütün tipler aynı düzende olduğunda üretilen sıralama kodları genelde bayt bayt aynı ve ICF onları tek bir kopyaya indirebiliyor; tipler farklı boyutta olduğunda (adım uzunluğu farklı) katlanamıyor.

**5** – Bir şablon iki aşamada derleniyor: tanımlandığında (şablona bağlı olmayan adlar o anda aranıyor ve sözdizimi denetleniyor) ve örneklendiğinde (`T`'ye bağlı adlar o anda çözülüyor). Birinci aşamada `T::deger_tipi * x;` "bir değerle x'in çarpımı" mı yoksa "bir pointer bildirimi" mi, derleyici bilemiyor ve kural gereği **değer** varsayıyor. `typename T::deger_tipi` "bu bir tiptir" diyor. Benzer şekilde, bağımlı bir şablon üyesi için `t.template f<int>()` yazmak gerekiyor.

</details>

---

## Kaynaklar

- David Vandevoorde, Nicolai M. Josuttis, Douglas Gregor, *C++ Templates: The Complete Guide* (2. baskı), Bölüm 1–2 (fonksiyon ve sınıf şablonları), 9 ("Using Templates in Practice": başlıklar, açık örnekleme), 14 (örnekleme).
- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 7 ("Templates").
- Scott Meyers, *Effective C++* (3. baskı), Madde 44 ("Factor parameter-independent code out of templates": kod şişmesi).
- Chandler Carruth, "High Performance Code 201: Hybrid Data Structures", CppCon 2016 (LLVM'in `SmallVector`'ı ve şablonsuz temeller).
- "Itanium C++ ABI", §5.1.5 (şablon argümanlarının bozulmuş adlardaki kodlanması: `I...E`, `L...E`).

**Sıradaki ders:** Şablonlar 2. Kısmi özelleştirme, SFINAE, ve LLVM'in geçişlerinde ve ziyaretçilerinde sanal fonksiyon olmadan çok biçimlilik sağlayan CRTP.
