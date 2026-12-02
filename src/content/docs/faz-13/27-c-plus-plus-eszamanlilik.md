---
title: "13.27 C++ eşzamanlılık"
description: "Faz 10'da POSIX ile elle yaptığımızın C++'taki karşılıkları: std::thread'in altında pthread_create, yıkılınca kendiliğinden join eden jthread; dört iş parçacığının bir sayacı artırmasında veri yarışının 8M yerine 2M vermesi ve ThreadSanitizer'ın satırı göstermesi, lock_guard'lı mutex 136–189 ms, relaxed atomic 62–65 ms, yerel toplayıp sonunda birleştirmek 0.7 ms; condition_variable ile Ders 10.11'deki sınırlı kuyruğun şablon hali, kapatma ve optional ile bitiş, 3 tüketiciyle 200000'e kadar 17984 asal (Python ile aynı); async ve future ile paralel harmonik toplam; promise; RAII'nin kilitlere ve iş parçacıklarına uygulanması."
---

Faz 10'da iş parçacıklarını (10.9), yarış durumlarını ve kilitleri (10.10), koşul değişkenlerini ve semaforları (10.11), atomik işlemleri (10.12) ve bellek modelini (10.13) POSIX'in C arayüzüyle işledik: `pthread_create`, `pthread_mutex_lock`, `pthread_cond_wait`, `<stdatomic.h>`. C++11 bunların hepsini standart kütüphaneye taşıdı, ve bu fazın iki büyük fikri, RAII ve şablonlar, eşzamanlı kodun en sık hatalarını (bırakılmayan kilit, unutulan `join`, `void *` argümanlar) ortadan kaldırıyor. Kavramlar Faz 10'dakiyle aynı, ve aşağıda aynı tuzaklara düştüğümüzde sonuçların da aynı olduğunu göreceğiz.

| Faz 10 (POSIX, C) | C++ |
| --- | --- |
| `pthread_create(&t, NULL, f, arg)` + `pthread_join` | `std::thread t(f, args...)` + `t.join()`, ya da `std::jthread` |
| `pthread_mutex_lock` / `unlock` | `std::mutex` + `std::lock_guard` / `std::scoped_lock` |
| `pthread_cond_wait` | `std::condition_variable::wait(kilit, kosul)` |
| `_Atomic long`, `atomic_fetch_add` | `std::atomic<long>`, `fetch_add` |
| `memory_order_*` (Ders 10.13) | aynı adlar, `std::memory_order_*` |
| elle iş parçacığı + sonuç değişkeni | `std::async`, `std::future`, `std::promise` |

---

## 1. Dört iş parçacığı, bir sayaç

Ders 10.10'un ilk deneyi: birkaç iş parçacığı aynı sayacı artırıyor.

```cpp
// sayac.cpp: dort is parcacigi, bir sayac -- yaris, mutex, atomic, yerel toplam
#include <atomic>
#include <chrono>
#include <cstdio>
#include <mutex>
#include <thread>
#include <vector>

constexpr int IP = 4, N = 2000000;

template <class F> static double calistir(F is) {
    auto t0 = std::chrono::steady_clock::now();
    {
        std::vector<std::jthread> ipler;                      // jthread: yikilinca kendiliginden join
        for (int k = 0; k < IP; k++) ipler.emplace_back(is, k);
    }                                                          // burada dordu de bitti
    return std::chrono::duration<double, std::milli>(std::chrono::steady_clock::now() - t0).count();
}

int main() {
    std::printf("donanim is parcacigi: %u\n", std::thread::hardware_concurrency());

    long yarisli = 0;
    double t0 = calistir([&](int) { for (int i = 0; i < N; i++) { yarisli++; asm volatile("" ::: "memory"); } });   // veri yarisi; engel: derleyici donguyu tek toplamaya indirmesin
    std::printf("yarisli    : %9ld / %d  %7.1f ms\n", yarisli, IP * N, t0);

    long korunan = 0; std::mutex m;
    double t1 = calistir([&](int) { for (int i = 0; i < N; i++) { std::lock_guard<std::mutex> k(m); korunan++; } });
    std::printf("mutex      : %9ld / %d  %7.1f ms\n", korunan, IP * N, t1);

    std::atomic<long> atomik{0};
    double t2 = calistir([&](int) { for (int i = 0; i < N; i++) atomik.fetch_add(1, std::memory_order_relaxed); });
    std::printf("atomic     : %9ld / %d  %7.1f ms\n", atomik.load(), IP * N, t2);

    std::atomic<long> toplam{0};
    double t3 = calistir([&](int) { long yerel = 0; for (int i = 0; i < N; i++) { yerel++; asm volatile("" ::: "memory"); } toplam += yerel; });
    std::printf("yerel+topla: %9ld / %d  %7.1f ms\n", toplam.load(), IP * N, t3);
}
```

```
$ clang++ -std=c++20 -O1 sayac.cpp -o sayac && ./sayac && ./sayac | sed -n 2,5p
donanim is parcacigi: 8
yarisli    :   2375795 / 8000000     13.7 ms
mutex      :   8000000 / 8000000    189.2 ms
atomic     :   8000000 / 8000000     65.0 ms
yerel+topla:   8000000 / 8000000      0.7 ms
yarisli    :   2009011 / 8000000      4.3 ms
mutex      :   8000000 / 8000000    136.3 ms
atomic     :   8000000 / 8000000     62.3 ms
yerel+topla:   8000000 / 8000000      0.7 ms
```

(Apple M2, 4 performans + 4 verimlilik çekirdeği.)

**`std::thread` ve `std::jthread`.** `ipler.emplace_back(is, k)` bir iş parçacığı başlatıyor: ilk argüman çalıştırılacak şey (burada bir lambda), gerisi ona verilecek argümanlar. Ders 10.9'daki `void *` argüman paketleme ve geri dönüşüm yok: argümanlar Ders 13.23'teki gibi tip güvenli iletiliyor. Altında Faz 10'daki sistem çağrısı duruyor:

```
$ nm -u sayac | grep -i pthread
_pthread_create
_pthread_self
_pthread_setspecific
```

`std::thread`'in tuhaf bir kuralı var: yıkıcısı çalıştığında iş parçacığı hâlâ `join` edilmemişse (ya da `detach` edilmemişse) program `std::terminate` ile sonlanıyor. Unutulan `join` sessiz bir sızıntı değil, bir çökme. C++20'nin `std::jthread`'i ("joining thread") bunu RAII'ye çeviriyor: yıkıcısı `join` çağırıyor. `calistir`'daki iç blok bittiğinde vektör yıkılıyor ve dört iş parçacığının da bittiği garanti. Ders 13.5'teki `Dosya`'nın iş parçacığı hali.

**Veri yarışı.** `yarisli++` üç adım (oku, artır, yaz), ve dört iş parçacığı birbirinin yazmalarını eziyor (Ders 10.10): 8 milyon yerine 2 milyon civarı, her çalıştırmada farklı. C++ bellek modelinde (Ders 10.13) bir veri yarışı **tanımsız davranış**: `asm volatile` engelini koymasaydık derleyici, tek iş parçacıklı bir döngü varsayıp döngüyü `yarisli += N`'ye indiriyor ve yarış hiç görünmüyordu (ilk denememizde sonuç tam 8 000 000 çıktı). Yarışın "çalışıyor gibi görünmesi" daha da tehlikeli. ThreadSanitizer, yarışı her seferinde yakalıyor:

```
$ clang++ -std=c++20 -O1 -g -fsanitize=thread sayac.cpp -o sayac_t && ./sayac_t
WARNING: ThreadSanitizer: data race (pid=35782)
  Write of size 8 at 0x00016f185f88 by thread T2:
    #0 main::$_0::operator()(int) const sayac.cpp:24 (sayac_t:arm64+0x1000014ac)
  Previous write of size 8 at 0x00016f185f88 by thread T1:
    #0 main::$_0::operator()(int) const sayac.cpp:24 (sayac_t:arm64+0x1000014ac)
SUMMARY: ThreadSanitizer: data race sayac.cpp:24 in main::$_0::operator()(int) const
```

`main::$_0` birinci lambda (Ders 13.23'teki kapanış adlandırması), ve iki iş parçacığı aynı 8 baytı korumasız yazıyor.

**`std::mutex` ve `std::lock_guard`.** `lock_guard`'ın kurucusu `m.lock()`, yıkıcısı `m.unlock()` çağırıyor: kapsamı bittiği anda, istisna ile çıkılsa bile kilit bırakılıyor (Ders 13.14). Ders 10.10'daki "bir `return` yolunda `unlock`'u unutmak = kilitlenme" hatası artık yazılamıyor. İki kilidi birden almak için `std::scoped_lock k(m1, m2);`, ve o, Ders 10.10'daki kilitlenme (deadlock) kaçınma algoritmasıyla iki kilidi her zaman aynı sırada alıyor. Sonuç doğru, ama bu en yavaş yol: dört çekirdek aynı kilidi sürekli birbirinden alıyor ve her geçiş, kilidin önbellek satırının bir çekirdekten diğerine taşınması.

**`std::atomic`.** `fetch_add(1, relaxed)` tek bir `ldadd` komutu (Ders 13.24). Mutex'ten 2–3 kat hızlı, ama yine de sayacın önbellek satırı dört çekirdek arasında gidip geliyor ve her artırma onu beklemek demek.

**Yerel topla, sonra birleştir.** Her iş parçacığı kendi `yerel` değişkenini artırıyor (paylaşılan hiçbir şey yok) ve **bir kez**, sonunda, ortak toplama ekliyor. **0.7 ms**: atomiğin 90 katı hızlı. Eşzamanlı programlamanın en önemli performans kuralı: paylaşılan değişken **kilitlerden ve atomiklerden** de pahalı, paylaşmamak her zaman en hızlısı. Bölüm 3'teki `async` örneği de bu biçimde.

---

## 2. Koşul değişkeni: sınırlı kuyruk

Ders 10.11'deki üretici-tüketici sınırlı tamponu, şablon, RAII ve `optional` ile:

```cpp
// kuyruk.cpp: condition_variable ile uretici-tuketici, future ile paralel toplam
#include <condition_variable>
#include <cstdio>
#include <future>
#include <mutex>
#include <numeric>
#include <optional>
#include <queue>
#include <thread>
#include <vector>

template <class T> class Kuyruk {                     // Ders 10.11'deki sinirli tampon, C++ ile
public:
    explicit Kuyruk(size_t kap) : kap_(kap) {}
    void koy(T x) {
        std::unique_lock<std::mutex> k(m_);
        dolu_degil_.wait(k, [&] { return q_.size() < kap_; });   // kosul gercek olana kadar uyu
        q_.push(std::move(x));
        bos_degil_.notify_one();
    }
    std::optional<T> al() {                           // kapandiysa ve bossa: nullopt
        std::unique_lock<std::mutex> k(m_);
        bos_degil_.wait(k, [&] { return !q_.empty() || kapali_; });
        if (q_.empty()) return std::nullopt;
        T x = std::move(q_.front()); q_.pop();
        dolu_degil_.notify_one();
        return x;
    }
    void kapat() { { std::lock_guard<std::mutex> k(m_); kapali_ = true; } bos_degil_.notify_all(); }
private:
    std::mutex m_;
    std::condition_variable bos_degil_, dolu_degil_;
    std::queue<T> q_;
    size_t kap_;
    bool kapali_ = false;
};

static bool asal(long n) { if (n < 2) return false; for (long d = 2; d * d <= n; d++) if (n % d == 0) return false; return true; }

int main() {
    Kuyruk<long> q(64);
    std::vector<long> sayim(3, 0);
    std::vector<std::jthread> tuketiciler;
    for (int t = 0; t < 3; t++)
        tuketiciler.emplace_back([&q, &sayim, t] { while (auto x = q.al()) sayim[t] += asal(*x); });   // her biri kendi hucresine
    for (long n = 1; n <= 200000; n++) q.koy(n);
    q.kapat();
    tuketiciler.clear();                               // join
    std::printf("asal sayisi (3 tuketici): %ld + %ld + %ld = %ld\n", sayim[0], sayim[1], sayim[2], sayim[0] + sayim[1] + sayim[2]);

    std::vector<double> v(8000000);
    std::iota(v.begin(), v.end(), 1.0);
    auto parca = [&](size_t bas, size_t son) { double t = 0; for (size_t i = bas; i < son; i++) t += 1.0 / v[i]; return t; };
    std::vector<std::future<double>> sonuclar;
    size_t P = 4, adim = v.size() / P;
    for (size_t k = 0; k < P; k++)
        sonuclar.push_back(std::async(std::launch::async, parca, k * adim, (k + 1) * adim));   // her biri bir is parcacigi
    double h = 0;
    for (auto &f : sonuclar) h += f.get();             // get: sonuc hazir olana kadar bekle
    std::printf("H(8e6) = %.10f (4 future), tek is parcacigi %.10f\n", h, parca(0, v.size()));

    std::promise<int> soz;                             // promise: bir is parcacigi deger koyar, digeri bekler
    std::future<int> gelecek = soz.get_future();
    std::jthread j([&soz] { std::this_thread::sleep_for(std::chrono::milliseconds(20)); soz.set_value(42); });
    std::printf("promise'ten gelen: %d\n", gelecek.get());
}
```

```
$ clang++ -std=c++20 -Wall -O2 kuyruk.cpp -o ky && ./ky
asal sayisi (3 tuketici): 6183 + 5851 + 5950 = 17984
H(8e6) = 16.4721678270 (4 future), tek is parcacigi 16.4721678270
promise'ten gelen: 42
$ clang++ -std=c++20 -O1 -g -fsanitize=thread kuyruk.cpp -o ky_t && ./ky_t > /dev/null && echo "TSan: temiz"
TSan: temiz
$ python3 -c "import math; print(sum(1 for n in range(2,200001) if all(n%d for d in range(2,int(math.isqrt(n))+1))))"
17984
```

- **`wait(kilit, kosul)`**, Ders 10.11'deki `while (!kosul) pthread_cond_wait(...)` döngüsünün kendisi. Koşul değişkenleri **sahte uyanma** (spurious wakeup) yapabildiği için koşulu her uyanışta yeniden denetlemek gerekiyordu; yüklemli (predicate) `wait` bunu bizim yerimize yapıyor. `std::unique_lock`, `lock_guard`'ın bir kardeşi: `wait` sırasında kilidi bırakıp uyanınca yeniden alabilmek için `wait`'e verilebiliyor.
- **Kapatma.** Faz 10'da tüketicilere "iş bitti" demek için genelde özel bir değer (`-1` ya da `NULL`) kuyruğa koyuyorduk. `al()`, kuyruk kapalıysa ve boşsa `std::nullopt` döndürüyor (Ders 13.26), ve `while (auto x = q.al())` döngüsü kendiliğinden bitiyor. `kapat`, kilidi bıraktıktan **sonra** `notify_all` yapıyor: uyanan tüketicilerin hemen kilitte tekrar beklememesi için.
- **Sonuç doğru.** Üç tüketici işi rastgele paylaştı (6183, 5851, 5950), ama toplam Python'la aynı: 200 000'e kadar 17 984 asal. TSan hiçbir yarış bulmadı.

Bir performans notu: `sayim` vektörünün üç elemanı yan yana, aynı 64 baytlık önbellek satırında. Her tüketici yalnızca kendi hücresine yazıyor (yarış yok), ama donanım satırı çekirdekler arasında taşıyor: Ders 11.17'deki **yanlış paylaşım** (false sharing). Burada asal testi pahalı olduğu için fark etmiyor; sık yazılan sayaçlarda `alignas(64)` ile hücreleri ayırmak gerekiyor (Alıştırma 3).

---

## 3. `async`, `future`, `promise`

Bir işi başka bir iş parçacığında çalıştırıp **sonucunu** almak, Faz 10'da elle yapılıyordu: iş parçacığına bir sonuç değişkeninin adresini ver, `join` et, sonra değişkeni oku. C++ bunu bir değere çeviriyor:

- **`std::async(std::launch::async, f, args...)`** `f(args...)`'i yeni bir iş parçacığında başlatıyor ve hemen bir **`std::future<T>`** döndürüyor: "ileride bir `T` olacak". `f.get()` sonuç hazır olana kadar bekliyor ve onu döndürüyor; `f` bir istisna fırlattıysa, `get()` o istisnayı **çağıranın** iş parçacığında yeniden fırlatıyor (Ders 13.14'teki istisnalar iş parçacığı sınırını geçemezdi). Harmonik toplam, bölüm 1'deki "yerel topla, sonra birleştir" ilkesiyle: her `future` kendi parçasını topluyor, ana iş parçacığı dört sonucu topluyor.
- **`std::promise<T>`** bir `future`'ın diğer ucu: bir iş parçacığı `set_value` ile değeri koyuyor, diğeri `get` ile bekliyor. Tek kullanımlık bir kanal. `async` aslında içinde bir `promise` tutan bir iş parçacığı.

Sonuçların bayt bayt eşit çıkması bir şans: kayan nokta toplaması birleşmeli olmadığı için (Ders 13.20'deki `-ffast-math` tartışması) parçalara bölünmüş bir toplam genel olarak son basamaklarda farklı çıkabilir. Paralel bir hesabın sonucunu sınarken tam eşitlik yerine bir tolerans kullanmak gerekiyor.

C++'ın eşzamanlılık kütüphanesi bunlarla bitmiyor: C++17'nin paralel algoritmaları (`std::reduce(std::execution::par, ...)`), C++20'nin `std::latch`, `std::barrier`, `std::counting_semaphore`'u (Ders 10.11'deki semafor) ve `std::stop_token`'ı (bir `jthread`'e "dur" demek), C++26'nın `std::execution`'ı (gönderici/alıcı modeli). Ama hepsinin altında bu derste gördüğümüz parçalar ve Faz 10'daki sistem çağrıları var.

---

## Alıştırmalar

**1** – `sayac.cpp`'deki mutex sürümünü, her iş parçacığı 1000 artırmada bir kilit alıp yerel sayacını ekleyecek şekilde değiştir. Süre ne oluyor? Bu, "yerel topla, sonra birleştir" ile mutex'in bir karışımı: kilit tutma süresi ve kilit alma sıklığı arasındaki ödünleşmeyi tartış.

**2** – `std::atomic<long>`'un `fetch_add`'ini `memory_order_relaxed` yerine varsayılanla (`seq_cst`) yap. arm64'te üretilen komut değişiyor mu (`ldadd` mı `ldaddal` mı)? Süre değişiyor mu? Bir sayaç için `relaxed` neden yeterli?

**3** – `kuyruk.cpp`'deki `sayim`'i, tüketiciler her asal testinden sonra değil her sayı için (asal olsun olmasın) artıracak şekilde değiştir, ve `asal`'ı çok ucuz bir işle (`x % 2`) değiştir. Yanlış paylaşımın etkisini ölç: `struct alignas(64) Hucre { long n; };` ile ve onsuz.

**4** – `Kuyruk`'ta `koy` ve `al`'ın `notify_one` çağrılarını kilit **tutulurken** yapıyoruz. Kilidi bıraktıktan sonra çağırmak doğru mu? Hangi durumda bir bildirimin kaybolması mümkün olurdu? (İpucu: Ders 10.11'deki kayıp uyanma sorunu.)

**5** – `std::async`'i `std::launch::deferred` ile çağır. Ne değişiyor? `get()` çağrılmazsa iş hiç çalışıyor mu? `std::async`'in döndürdüğü `future`'ı bir değişkene atamazsan (`std::async(std::launch::async, f);` tek başına bir satır) ne olur, neden bu bir tuzak?

<details>
<summary>Cevaplar</summary>

**1** – Ölçüm senin. Kilit 4M kez yerine 8000 kez alınıyor; süre mutex sürümünün yüzde birine, yerel toplam sürümüne yaklaşır. Genel ilke: paylaşılan duruma dokunma sıklığını azalt (toplu güncelle). Bedeli: ortak sayaç anlık olarak doğru değil, yalnızca sonunda doğru.

**2** – `seq_cst` ile arm64'te `ldaddal` (edinim + bırakım anlamlı), `relaxed` ile `ldadd`. M2'de fark küçük ya da ölçülemez olabilir; x86-64'te ikisi de `lock xadd` (x86'nın bellek modeli zaten güçlü). Bir sayaç için `relaxed` yeterli, çünkü sayacın değeri başka hiçbir verinin görünürlüğünü korumuyor: yalnızca artırmaların **kaybolmaması** gerekiyor, ve atomiklik bunu sıralamadan bağımsız garanti ediyor. `join`, sonunda bütün artırmaların görünür olmasını zaten sağlıyor.

**3** – Ölçüm senin. Hizalanmamış sayaçlar aynı satırda olduğu için her artırma diğer çekirdeklerin kopyasını geçersiz kılıyor; `alignas(64)` ile her sayaç kendi satırında ve süre birkaç kat düşmeli. C++17'nin `std::hardware_destructive_interference_size` sabiti bu hizalamanın taşınabilir adı (Apple M2'de önbellek satırı aslında 128 bayt; ölç).

**4** – Kilidi bıraktıktan sonra bildirim yapmak da doğru, ve genelde daha verimli (uyanan iş parçacığı kilidi hemen alabiliyor). Bildirim kaybolmaz, çünkü bekleyen taraf koşulu **kilit altında** denetliyor ve koşulu değiştiren taraf da değişikliği kilit altında yapıyor: koşul değiştikten sonra gelen her `wait` onu doğru görür. Kayıp uyanma, koşulun kilit **dışında** değiştirildiği ya da bekleyenin koşulu denetlemeden `wait`'e girdiği durumda olur. Yüklemli `wait` ikincisini imkânsız kılıyor.

**5** – `deferred`, iş parçacığı **başlatmıyor**: iş, `get()` ya da `wait()` çağrıldığında, **çağıranın** iş parçacığında çalışıyor (tembel değerlendirme). `get()` hiç çağrılmazsa iş hiç çalışmıyor. Tuzak: `async`'in döndürdüğü `future` geçici olarak hemen yıkılıyor, ve `async` ile oluşturulmuş bir `future`'ın yıkıcısı işin **bitmesini bekliyor**. Tek başına bir `std::async(...)` satırı, bu yüzden paralel değil, tamamen **senkron** çalışıyor.

</details>

---

## Kaynaklar

- Anthony Williams, *C++ Concurrency in Action* (2. baskı), 2019, Bölüm 2–4 (iş parçacıkları, paylaşılan veri, eşzamanlama) ve 5 (bellek modeli ve atomikler).
- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 18 ("Concurrency").
- Hans-J. Boehm ve Sarita V. Adve, "Foundations of the C++ Concurrency Memory Model", PLDI 2008.
- Herb Sutter, "Eliminate False Sharing", *Dr. Dobb's Journal*, 2009.
- Clang belgeleri, "ThreadSanitizer"; Konstantin Serebryany ve Timur Iskhodzhanov, "ThreadSanitizer: data race detection in practice", WBIA 2009.

**Sıradaki ders:** Derleme modeli ve ODR. Bir `#include`'un derleme süresine maliyeti, tek tanım kuralı ve onu çiğneyince sessizce yanlış çalışan programlar, ve C++20 modülleri.
