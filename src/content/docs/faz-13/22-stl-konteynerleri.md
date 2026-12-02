---
title: "13.22 STL konteynerleri"
description: "Standart kütüphanenin dört temel konteynerinin içine bakmak: her ayırmayı sayan bir allocator ile vector'ün 1, 2, 4, 8... diye büyümesi ve eleman başına 5.2 bayt (reserve ile 4.0), list'in 24, map'in 40, unordered_map'in 32.2 bayt harcaması ve düğüm düzenlerinin bu sayılardan çıkarılması; malloc'un 24'ü 32'ye, 40'ı 48'e yuvarlaması; 1M rastgele anahtarda ekleme, arama ve gezinme: sıralı vector 47 ms arama, map 290–360 ms, unordered_map 24–33 ms, Ders 8.15'teki açık adreslemeli tablo 5.5 ms; list gezinmesinin düğümler dağılınca vector'den 45 kat yavaşlaması; hangi konteyner ne zaman."
---

Faz 8'in bütün veri yapılarını C'de sıfırdan yazdık: dinamik dizi (4.24), bağlı listeler (8.2–8.3), kırmızı-siyah ağaç (8.10), hash tabloları (8.14–8.15). C++'ın standart kütüphanesi (STL, adını Alexander Stepanov'un *Standard Template Library*'sinden alıyor) bunların hepsini şablon olarak sunuyor. Bu derste onları kara kutu olarak kullanmak yerine **içlerine** bakacağız: bellekte nasıl duruyorlar, ne kadar yer kaplıyorlar ve Faz 8'deki yapılarımızla karşılaştırınca ne kadar hızlılar.

Kullandığımız uygulama libc++ (LLVM'in standart kütüphanesi, macOS'un varsayılanı). libstdc++ (GCC) ve MSVC STL'in ayrıntıları farklı, ama standardın karmaşıklık garantileri hepsini aynı veri yapılarına zorluyor.

---

## 1. İçeriyi saymak

Her STL konteyneri belleğini bir **allocator** üzerinden alıyor: varsayılan `std::allocator<T>`, `new`'i çağırıyor. Kendi allocator'ımızı verirsek konteynerin her ayırmasını görebiliriz:

```cpp
// ic_yapi.cpp: konteynerlerin icini sayan bir allocator ile gormek
#include <cstdio>
#include <cstdlib>
#include <list>
#include <map>
#include <unordered_map>
#include <vector>

static size_t ayrilan_bayt = 0, ayirma_sayisi = 0;

template <class T> struct SayanAllocator {                // her ayirmayi sayan allocator
    using value_type = T;
    SayanAllocator() = default;
    template <class U> SayanAllocator(const SayanAllocator<U> &) {}
    T *allocate(size_t n) { ayrilan_bayt += n * sizeof(T); ayirma_sayisi++; return static_cast<T *>(std::malloc(n * sizeof(T))); }
    void deallocate(T *p, size_t n) { ayrilan_bayt -= n * sizeof(T); std::free(p); }
    template <class U> bool operator==(const SayanAllocator<U> &) const { return true; }
};

int main() {
    const int N = 100000;
    std::printf("sizeof: vector %zu, list %zu, map %zu, unordered_map %zu\n",
                sizeof(std::vector<int>), sizeof(std::list<int>), sizeof(std::map<int, int>), sizeof(std::unordered_map<int, int>));

    std::printf("\nvector<int> buyurken kapasite: ");
    std::vector<int> v; size_t onceki = (size_t)-1;
    for (int i = 0; i < 200; i++) { v.push_back(i); if (v.capacity() != onceki) { std::printf("%zu ", v.capacity()); onceki = v.capacity(); } }
    std::printf("\n\n%-24s %10s %10s %12s\n", "100000 int (anahtar)", "ayirma", "bayt", "bayt/eleman");
    auto yaz = [&](const char *ad) { std::printf("%-24s %10zu %10zu %12.1f\n", ad, ayirma_sayisi, ayrilan_bayt, (double)ayrilan_bayt / N); };
    {
        ayrilan_bayt = ayirma_sayisi = 0;
        std::vector<int, SayanAllocator<int>> a; for (int i = 0; i < N; i++) a.push_back(i);
        yaz("vector");
    }
    {
        ayrilan_bayt = ayirma_sayisi = 0;
        std::vector<int, SayanAllocator<int>> a; a.reserve(N); for (int i = 0; i < N; i++) a.push_back(i);
        yaz("vector + reserve");
    }
    {
        ayrilan_bayt = ayirma_sayisi = 0;
        std::list<int, SayanAllocator<int>> a; for (int i = 0; i < N; i++) a.push_back(i);
        yaz("list");
    }
    {
        ayrilan_bayt = ayirma_sayisi = 0;
        std::map<int, int, std::less<int>, SayanAllocator<std::pair<const int, int>>> a; for (int i = 0; i < N; i++) a[i] = i;
        yaz("map<int,int>");
    }
    {
        ayrilan_bayt = ayirma_sayisi = 0;
        std::unordered_map<int, int, std::hash<int>, std::equal_to<int>, SayanAllocator<std::pair<const int, int>>> a;
        for (int i = 0; i < N; i++) a[i] = i;
        yaz("unordered_map<int,int>");
        std::printf("  kova sayisi %zu, doluluk %.2f, en fazla doluluk %.2f\n", a.bucket_count(), a.load_factor(), a.max_load_factor());
    }
}
```

```
$ clang++ -std=c++20 -O2 ic_yapi.cpp -o iy && ./iy
sizeof: vector 24, list 24, map 24, unordered_map 40

vector<int> buyurken kapasite: 1 2 4 8 16 32 64 128 256 

100000 int (anahtar)         ayirma       bayt  bayt/eleman
vector                           18     524288          5.2
vector + reserve                  1     400000          4.0
list                         100000    2400000         24.0
map<int,int>                 100000    4000000         40.0
unordered_map<int,int>       100016    3223016         32.2
  kova sayisi 102877, doluluk 0.97, en fazla doluluk 1.00
```

Allocator tip bilgisini (`value_type`) sağlıyor, konteyner onu kendi iç düğüm tipine `rebind` ediyor: `std::list<int, SayanAllocator<int>>` aslında `SayanAllocator<__list_node<int>>` ile düğüm ayırıyor. Bu yüzden bayt sayıları **düğümlerin** boyutunu veriyor. Her satırı tek tek okuyalım.

### `vector`: üç pointer ve ikiye katlama

`sizeof(vector) = 24`: başlangıç, son ve kapasite sonu, üç pointer. Ders 4.24'teki dinamik dizimiz `veri, uzunluk, kapasite`'ydi: aynı bilgi.

Kapasite **ikiye katlanarak** büyüyor (libc++; libstdc++ da 2, MSVC 1.5). 100 000 eleman için 18 ayırma: $\lceil \log_2 100000 \rceil + 1 = 18$. Son tampon $2^{17} = 131072$ elemanlık: eleman başına 5.2 bayt, %31 boş yer. Bu boşluk, Ders 4.24'te gösterdiğimiz **amortize sabit zamanlı** eklemenin bedeli: her eleman ortalama en fazla iki kez kopyalanıyor (ya da Ders 13.7'den beri taşınıyor). `reserve` boşluğu ve yeniden yerleştirmeyi kaldırıyor: tek ayırma, tam 4 bayt.

### `list`: 24 baytlık düğümler

Her eleman ayrı bir ayırma, ve her düğüm `{onceki, sonraki, deger}`: 8 + 8 + 4, hizalamayla 24 bayt (Ders 4.26). 4 baytlık bir `int` için **6 kat** yer. `sizeof(list) = 24` ise bir nöbetçi düğüm (`onceki`, `sonraki`) ve bir boyut sayacı: Ders 8.3'teki dairesel çift yönlü listenin nöbetçili hali.

### `map`: kırmızı-siyah ağaç, 40 baytlık düğümler

`std::map` sıralı bir ilişkili dizi ve standart, `find`/`insert`/`erase` için $O(\log n)$ en kötü durum garantisi istiyor: pratikte her uygulama **kırmızı-siyah ağaç** (Ders 8.10). Düğüm: `{sol, sag, ebeveyn, renk}` + `pair<const int, int>`: üç pointer 24 bayt, renk 1 baytlık bir `bool` (24. bayt), 3 bayt dolgu, çift 28. baytta başlayıp 36'da bitiyor, ve düğüm 8'in katına yuvarlanınca 40 bayt (Ders 4.26). 8 baytlık veri için 32 baytlık yapı. `ebeveyn` pointer'ı, yineleyicinin `++`'sının ağacı yığın olmadan gezebilmesi için (bir sonraki düğüm ya sağ alt ağacın en solu ya da ilk "soldan gelinen" ata).

### `unordered_map`: zincirleme ve bir kova dizisi

`std::unordered_map`, Ders 8.14'teki **zincirlemeli** hash tablosu. Standart, bir elemanın adresinin yeniden hash'leme sırasında **değişmemesini** istiyor (pointer ve referans kararlılığı), bu da açık adreslemeyi dışlıyor ve her elemanı ayrı bir düğüme zorluyor. Düğüm: `{sonraki, hash, pair}` = 8 + 8 + 8 = 24 bayt. Buna kova dizisi ekleniyor: 102 877 kova × 8 bayt ≈ 823 KB. Toplam 32.2 bayt/eleman. 16 fazladan ayırma, kova dizisinin büyürken yeniden ayrılması. Kova sayısı bir **asal** (102877), ve doluluk oranı en fazla 1.0: ortalama her kovada bir eleman. libc++ kova sayısını ikinin kuvvetlerinden değil asallardan seçiyor, ki zayıf hash fonksiyonları (bir `int`'in hash'i kendisi!) modüloda iyi dağılsın.

### `malloc`'un payı

Bu sayılar konteynerin **istediği** bayt. `malloc` küçük blokları boyut sınıflarına yuvarlıyor:

```
$ ./ib
malloc_good_size(24) = 32
malloc_good_size(40) = 48
```

macOS'ta 24 baytlık her liste düğümü aslında 32, 40 baytlık her map düğümü 48 bayt tüketiyor. Bir `map<int, int>`'in 100 000 elemanı için 4.8 MB, aynı veri sıralı bir dizide 800 KB.

---

## 2. Hız

1M rastgele anahtar: ekle, karıştırılmış sırayla hepsini ara, hepsini gez. Karşılaştırmaya Ders 8.15'teki açık adreslemeli tablonun küçük bir C++ sürümünü de ekliyoruz:

```cpp
// hiz.cpp: 1M rastgele anahtar -- ekleme, arama, gezinme
#include <algorithm>
#include <chrono>
#include <cstdint>
#include <cstdio>
#include <list>
#include <map>
#include <random>
#include <unordered_map>
#include <vector>

// Ders 8.15'teki acik adresleme, dogrusal yoklama: kucuk ve sablonlu
class AcikTablo {
public:
    explicit AcikTablo(size_t n) { size_t k = 1; while (k < 2 * n) k <<= 1; a_.assign(k, {BOS, 0}); m_ = k - 1; }
    void ekle(uint32_t anahtar, uint32_t deger) {
        size_t i = karistir(anahtar) & m_;
        while (a_[i].k != BOS && a_[i].k != anahtar) i = (i + 1) & m_;
        a_[i] = {anahtar, deger};
    }
    const uint32_t *bul(uint32_t anahtar) const {
        for (size_t i = karistir(anahtar) & m_; a_[i].k != BOS; i = (i + 1) & m_)
            if (a_[i].k == anahtar) return &a_[i].d;
        return nullptr;
    }
private:
    static constexpr uint32_t BOS = 0xFFFFFFFFu;
    static size_t karistir(uint32_t x) { return (uint64_t)x * 0x9E3779B97F4A7C15ull >> 32; }   // Fibonacci hash (Ders 8.13)
    struct Giris { uint32_t k, d; };
    std::vector<Giris> a_;
    size_t m_;
};

static double ms(std::chrono::steady_clock::time_point t0) {
    return std::chrono::duration<double, std::milli>(std::chrono::steady_clock::now() - t0).count();
}

int main() {
    const int N = 1000000;
    std::mt19937 r(42);
    std::vector<uint32_t> anahtar(N);
    for (auto &k : anahtar) k = r() & 0x7FFFFFFF;
    std::vector<uint32_t> sorgu = anahtar; std::shuffle(sorgu.begin(), sorgu.end(), r);
    volatile uint64_t t = 0;
    std::printf("%-22s %10s %10s %10s\n", "1M rastgele anahtar", "ekle (ms)", "bul (ms)", "gez (ms)");

    { auto t0 = std::chrono::steady_clock::now();
      std::vector<std::pair<uint32_t, uint32_t>> v; v.reserve(N);
      for (auto k : anahtar) v.push_back({k, k}); std::sort(v.begin(), v.end());
      double e = ms(t0); t0 = std::chrono::steady_clock::now();
      for (auto k : sorgu) t += std::lower_bound(v.begin(), v.end(), std::pair<uint32_t, uint32_t>{k, 0})->second;
      double b = ms(t0); t0 = std::chrono::steady_clock::now();
      for (auto &p : v) t += p.second;
      std::printf("%-22s %10.1f %10.1f %10.2f\n", "sirali vector", e, b, ms(t0)); }

    { auto t0 = std::chrono::steady_clock::now();
      std::map<uint32_t, uint32_t> m; for (auto k : anahtar) m[k] = k;
      double e = ms(t0); t0 = std::chrono::steady_clock::now();
      for (auto k : sorgu) t += m.find(k)->second;
      double b = ms(t0); t0 = std::chrono::steady_clock::now();
      for (auto &p : m) t += p.second;
      std::printf("%-22s %10.1f %10.1f %10.2f\n", "map (kirmizi-siyah)", e, b, ms(t0)); }

    { auto t0 = std::chrono::steady_clock::now();
      std::unordered_map<uint32_t, uint32_t> m; m.reserve(N); for (auto k : anahtar) m[k] = k;
      double e = ms(t0); t0 = std::chrono::steady_clock::now();
      for (auto k : sorgu) t += m.find(k)->second;
      double b = ms(t0); t0 = std::chrono::steady_clock::now();
      for (auto &p : m) t += p.second;
      std::printf("%-22s %10.1f %10.1f %10.2f\n", "unordered_map", e, b, ms(t0)); }

    { auto t0 = std::chrono::steady_clock::now();
      AcikTablo h(N); for (auto k : anahtar) h.ekle(k, k);
      double e = ms(t0); t0 = std::chrono::steady_clock::now();
      for (auto k : sorgu) t += *h.bul(k);
      std::printf("%-22s %10.1f %10.1f %10s\n", "acik adresleme (8.15)", e, ms(t0), "-"); }

    { std::list<uint32_t> l(anahtar.begin(), anahtar.end());
      auto t0 = std::chrono::steady_clock::now();
      for (auto x : l) t += x;
      double gl = ms(t0); t0 = std::chrono::steady_clock::now();
      for (auto x : anahtar) t += x;
      double gv = ms(t0);
      l.sort();                                    // dugumler yeniden baglanir: bellekte daginik sira
      t0 = std::chrono::steady_clock::now();
      for (auto x : l) t += x;
      std::printf("gezinme: vector %.2f ms, list (ardisik ayrilmis) %.2f ms, list (siralanmis, daginik) %.2f ms\n", gv, gl, ms(t0)); }
}
```

```
$ clang++ -std=c++20 -O2 hiz.cpp -o hiz && ./hiz
1M rastgele anahtar     ekle (ms)   bul (ms)   gez (ms)
sirali vector                71.9       46.6       0.88
map (kirmizi-siyah)         243.5      287.7      56.51
unordered_map                61.3       24.1       8.08
acik adresleme (8.15)         9.3        5.4          -
gezinme: vector 1.01 ms, list (ardisik ayrilmis) 3.50 ms, list (siralanmis, daginik) 46.16 ms
```

(Apple M2. Birkaç çalıştırmada `map` satırı 240–405 ms ekleme ve 290–360 ms arama arasında oynadı; diğerleri ±%20 içinde.)

Büyük-O tablosu bu sayıları açıklamıyor: map'in araması $O(\log n)$, sıralı vektörünki de. Ama map **6 kat** yavaş. Fark bellek erişiminde:

- **Sıralı vector**: ikili arama $\log_2 10^6 \approx 20$ adım, ve her adım bitişik bir dizide. İlk birkaç adımın elemanları (dizinin ortası, çeyrekleri) her aramada aynı olduğu için önbellekte kalıyor.
- **map**: yine ~20 adım, ama her adım bir **pointer takibi** ve her düğüm heap'in rastgele bir yerinde. 1M düğüm × 48 bayt = 48 MB, son seviye önbelleğe (Ders 7.25) sığmıyor: adımların çoğu bir önbellek ıskalaması, ve bir sonraki adresi okumadan bir sonraki adımı başlatamazsın (Ders 11.2'deki gecikme zinciri).
- **unordered_map**: ortalama bir kova erişimi ve bir düğüm takibi: iki ıskalama. map'ten 10 kat hızlı.
- **Açık adresleme**: anahtar ve değer **dizinin içinde**, düğüm yok, pointer yok. Bir hash ve genelde tek bir önbellek satırı. `unordered_map`'ten **4–6 kat** hızlı ve eklemesi 7 kat hızlı (ayırma yok: tablo baştan bir kez ayrıldı). Standart kütüphanenin pointer kararlılığı garantisinin bedeli bu fark. Google'ın `absl::flat_hash_map`'i ve Facebook'un `F14`'ü, standart arayüzü koruyup bu garantiden vazgeçerek açık adresleme kullanıyor.
- **Gezinme**: vektör 1 ms, aynı 1M eleman rastgele bağlanmış bir listede **46 ms**. Liste ardışık ayrıldığında (düğümler bellekte sırayla dizildiğinde) yalnızca 3.5 kat yavaştı: donanımın önceden getiricisi (prefetcher) ardışık adresleri tahmin edebildi. `l.sort()` düğümleri **taşımıyor**, yalnızca bağlantılarını yeniden kuruyor: liste sıralı ama düğümler bellekte rastgele sırada, ve her `++` bir ıskalama. map'in gezinmesi de aynı nedenle yavaş (56 ms).

Ders 11'in büyük dersi STL için de geçerli: **bitişik bellek** neredeyse her zaman kazanıyor.

---

## 3. Hangisi ne zaman

| ihtiyaç | seçim | neden |
| --- | --- | --- |
| varsayılan, "bir dizi eleman" | `vector` | bitişik, en hızlı gezinme, en az bellek |
| sabit boyut, derleme anında belli | `array` | yığında, ayırma yok (Ders 13.19'daki `Yigin<T, N>`) |
| anahtarla arama, sıra önemsiz | `unordered_map` ya da düz (flat) bir hash tablosu | ortalama $O(1)$ |
| anahtarla arama + sıralı gezinme, aralık sorguları | `map` ya da **sıralı vector** | sıralı vector, ekleme seyrekse map'ten çok daha hızlı |
| iki uçtan ekleme/çıkarma | `deque` | parçalı dizi, uçlarda $O(1)$ |
| ortadan sık ekleme/çıkarma, **ve** elemanların adresleri değişmemeli | `list` | tek gerçek avantajı: yineleyici ve pointer kararlılığı, $O(1)$ `splice` |
| öncelik kuyruğu | `priority_queue` | bir `vector` üzerinde ikili yığın (Ders 8.12) |

Bjarne Stroustrup'un sıkça alıntılanan bir deneyi: rastgele konumlara ekleme ve silme yapan bir programda, eleman sayısı yüz binlere çıksa bile `vector` `list`'ten hızlı kalıyor, çünkü ekleme konumunu **bulmak** için listeyi gezmek, vektörün elemanları kaydırmasından pahalı. `list`'in kuramsal $O(1)$ eklemesi, gezinmenin önbellek maliyetinin arkasında kayboluyor.

Bir de **yineleyici geçersizleşmesi** (iterator invalidation): Ders 13.1'deki eski iç pointer sorununun STL hali. `vector`'e eklemek, yeniden yerleştirme olursa **bütün** yineleyicileri ve pointer'ları geçersiz kılıyor. `unordered_map`'e eklemek yeniden hash'lemede yineleyicileri geçersiz kılıyor, ama elemanlara pointer'ları değil (düğümler yerinde). `map` ve `list`'te ekleme hiçbir şeyi geçersiz kılmıyor. Her konteynerin kuralları standartta tek tek yazılı, ve bu kuralları çiğnemek, Ders 13.1'deki ASan çıktısının aynısını üretiyor.

---

## Alıştırmalar

**1** – `SayanAllocator` ile `std::deque<int>` ve `std::set<int>`'e 100 000 eleman ekle. Kaç ayırma, kaç bayt? `deque`'in iç yapısı (bloklardan oluşan bir dizi ve blokları gösteren bir "harita") hakkında bu sayılar ne söylüyor?

**2** – `hiz.cpp`'de `map` yerine Ders 8.21'deki arena fikriyle düğümleri bitişik bir havuzdan ayıran bir allocator ver. Arama süresi değişiyor mu? Neden kısmen?

**3** – `AcikTablo`'nun doluluk oranı 0.5. 0.9'a çıkarınca (tablo boyutunu `n / 0.9`'a göre seç, ikinin kuvveti şartını gevşet) arama süresi ne oluyor? Ders 8.15'teki yoklama uzunluğu formülüyle karşılaştır.

**4** – `std::unordered_map<std::string, int>`'e 1M kelime ekle ve ara. `std::hash<std::string>` hangi algoritma (libc++'ta)? Aynı ölçümü kendi FNV-1a hash'inle (Ders 8.13) yap.

**5** – `std::vector<bool>` bir özelleştirme (Ders 13.20): elemanları **bit** olarak saklıyor. `sizeof(v[0])` nedir, `auto &r = v[0];` neden derlenmiyor? Bu özelleştirme neden standardın en çok eleştirilen kararlarından biri?

<details>
<summary>Cevaplar</summary>

**1** – Denediğimizde: `deque<int>` 106 ayırma, 402 432 bayt (4.0 bayt/eleman); `set<int>` 100 000 ayırma, 3 200 000 bayt (32.0 bayt/eleman). libc++'ta `deque<int>` 4096 baytlık bloklar (1024 `int`) kullanıyor: 98 blok, ve geri kalan 8 ayırma blokları gösteren haritanın büyürken yeniden ayrılması. Eleman başına neredeyse tam 4 bayt: vektörün ikiye katlama boşluğu yok, çünkü bloklar hiç taşınmıyor. `set<int>` map'le aynı ağaç, ama değer 4 baytlık tek bir `int`: 24 + 1 + 3 dolgu + 4 = 32 bayt.

**2** – Düğümler bitişik bir havuzda ve ekleme sırasıyla dizili olunca bellek ayak izi küçülüyor (malloc yuvarlaması yok) ve ekleme hızlanıyor (malloc çağrısı yok). Arama da biraz hızlanıyor, ama anahtarlar **rastgele** olduğu için ağaçta komşu düğümler havuzda komşu değil: pointer takibi zinciri ve ıskalamalar sürüyor. Asıl kazanç için düğümleri ağaç sırasıyla yerleştirmek (van Emde Boas düzeni, ya da B-ağacı, Ders 8.11) gerekiyor.

**3** – Doğrusal yoklamada başarılı arama için beklenen yoklama sayısı $\frac{1}{2}(1 + \frac{1}{1 - \alpha})$: $\alpha = 0.5$ için 1.5, $\alpha = 0.9$ için 5.5. Bulunamayan anahtar için $\frac{1}{2}(1 + \frac{1}{(1-\alpha)^2})$: 2.5'ten 50.5'e. Ölçülen süre artıyor ama 3–4 kattan az, çünkü ardışık yoklamalar çoğunlukla aynı önbellek satırında.

**4** – libc++, `std::hash<std::string>` için MurmurHash2 ya da CityHash türevi bir algoritma kullanıyor (`__murmur2_or_cityhash`). FNV-1a bayt bayt çalıştığı için uzun string'lerde daha yavaş, kısa kelimelerde benzer olmalı. Ölçüm senin.

**5** – `v[0]` bir `bool &` değil, `std::vector<bool>::reference` adlı bir **vekil** (proxy) nesne döndürüyor (bit, bir `bool &` ile gösterilemez). `sizeof(v[0])` bu vekilin boyutu (8 ya da 16 bayt). `auto &r = v[0];` bir geçiciye const olmayan referans bağlamaya çalıştığı için derlenmiyor. Eleştiri: `vector<bool>` bir `vector` gibi davranmıyor (elemanların adresi alınamıyor, `bool *` ile genel kod yazılamıyor), ve gerçek bir bit kümesi isteyen zaten `std::bitset` ya da Ders 5.20'deki bitset'i kullanabilirdi.

</details>

---

## Kaynaklar

- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 12 ("Containers") ve 15.6 (konteyner seçimi).
- Scott Meyers, *Effective STL*, Madde 1 ("Choose your containers with care"), 14 (`reserve`), 23 ("Consider replacing associative containers with sorted vectors").
- Matt Austern, "Why you shouldn't use set (and what you should use instead)", *C++ Report*, 2000.
- Matt Kulukundis, "Designing a Fast, Efficient, Cache-friendly Hash Table, Step by Step", CppCon 2017 (`absl::flat_hash_map`, SwissTable).
- libc++ kaynak kodu: `include/__vector/vector.h`, `include/__tree`, `include/__hash_table`; ve ISO/IEC 14882:2020 §24 (konteyner gereksinimleri ve geçersizleşme kuralları).

**Sıradaki ders:** Yineleyiciler ve algoritmalar. Yineleyici kategorileri, `<algorithm>`'in yüz kadar fonksiyonu, lambda ifadeleri ve bir lambdanın aslında derleyicinin ürettiği bir sınıf olduğunu gösteren kapanışlar.
