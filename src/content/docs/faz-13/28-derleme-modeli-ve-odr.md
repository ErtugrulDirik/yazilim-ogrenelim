---
title: "13.28 Derleme modeli ve ODR"
description: "C'den kalan metin tabanlı derleme modelinin C++'taki bedeli: boş bir dosya 8 satır ve 27 ms, tek bir <iostream> 35675 satır ve 146 ms, dokuz standart başlık birden 74812 satır ve 266 ms; şablonların başlıkta olmak zorunda olmasının bunu nasıl büyüttüğü; tek tanım kuralı: inline fonksiyonların ve şablon örneklemelerinin 'weak external' sembol olması, aynı adlı iki farklı inline fonksiyonun -O0'da sessizce birleşip -O2'de ayrışması ve iki farklı Ayar struct'ının çöp okuması, hiçbir derleyici ya da bağlayıcı uyarısı olmadan; önceden derlenmiş başlıkla 323 ms'den 101 ms'ye; C++20 modülleri: export module, global modül parçası, export edilmeyen adların gerçekten gizli olması, --precompile ile .pcm üretmek."
---

Ders 2.11'de bir C programını birden çok dosyaya böldük ve **ayrı derleme** modelini gördük: her `.c` dosyası, `#include` ettiği başlıklarla birlikte bir **çeviri birimi** (translation unit) oluyor, birbirinden habersiz derleniyor, ve bağlayıcı (Ders 7.16) nesne dosyalarını sembol adlarıyla birleştiriyor. C++ bu modeli 1985'te C'den olduğu gibi devraldı. Bu fazın her dersinde onun bir sonucunu gördük: isim bozma (13.3), sınıf içi fonksiyonların `inline` olması (13.4), şablonların başlıkta olma zorunluluğu (13.19). Bu ders modelin iki büyük bedelini ölçüyor, **derleme süresi** ve **tek tanım kuralı**, ve C++20'nin cevabına bakıyor: modüller.

---

## 1. Bir `#include`'un bedeli

`#include` bir metin işlemi: önişlemci, başlık dosyasının içeriğini olduğu yere **yapıştırıyor**. Bir C++ başlığı başka başlıkları da içerdiği için, tek bir satır on binlerce satıra dönüşebiliyor. Her standart başlığı tek başına içeren bir dosyanın, önişlemeden sonraki satır sayısını ve yalnızca sözdizimi denetiminin (`-fsyntax-only`, kod üretimi yok) süresini ölçelim:

```python
# olc_baslik.py: her basligi tek basina iceren bir dosyanin onislenmis satir sayisini ve -fsyntax-only suresini olc
import subprocess, time, sys
basliklar = ["", "cstdio", "vector", "string", "map", "iostream", "algorithm", "regex", "ranges"]
def olc(dosya):
    en = 1e9
    for _ in range(5):
        t0 = time.perf_counter(); subprocess.run(["clang++", "-std=c++20", "-fsyntax-only", dosya], check=True)
        en = min(en, time.perf_counter() - t0)
    return en * 1000
print(f"{'baslik':<12} {'satir':>8} {'sure (ms)':>10}")
for b in basliklar + ["HEPSI"]:
    if b == "HEPSI":
        govde = "".join(f"#include <{x}>\n" for x in basliklar if x) ; ad = "9 baslik"
    else:
        govde = f"#include <{b}>\n" if b else ""; ad = f"<{b}>" if b else "(hicbiri)"
    open("i.cpp", "w").write(govde + "int main() {}\n")
    satir = subprocess.run(["clang++", "-std=c++20", "-E", "i.cpp"], capture_output=True, text=True).stdout.count("\n")
    print(f"{ad:<12} {satir:>8} {olc('i.cpp'):>10.0f}")
```

```
$ python3 olc_baslik.py
baslik          satir  sure (ms)
(hicbiri)           8         27
<cstdio>          739         33
<vector>        24408         98
<string>        21488        101
<map>           23457         93
<iostream>      35675        146
<algorithm>     34731        120
<regex>         43418        169
<ranges>        29123        118
9 baslik        74812        266
```

(Apple M2, Clang 23, libc++.) `<cstdio>`, C'nin `<stdio.h>`'ı, 739 satır. `<vector>` tek başına **24 408** satır, `<iostream>` 35 675. Ve bu yalnızca ayrıştırma: hiçbir şablon örneklenmedi, hiçbir makine kodu üretilmedi. Dokuz başlığı birlikte içeren bir dosya, tek satırlık bir `main` için çeyrek saniye harcıyor. (Başlıklar ortak alt başlıkları paylaştığı ve her biri `#pragma once` ya da bir koruma makrosuyla bir kez açıldığı için, dokuzun toplamı tek tek toplamlarından az.)

Neden C'den bu kadar kötü? Ders 13.19'daki kural: **şablonların tanımları başlıkta olmak zorunda**. `std::vector`'ün bütün kodu (büyüme, ekleme, silme, karşılaştırma, yineleyiciler...) her `#include <vector>` ile yeniden ayrıştırılıyor. Ve bu, programdaki **her** `.cpp` dosyası için tekrarlanıyor: 1000 dosyalı bir projede her biri `<vector>`'ü içeriyorsa, aynı 24 000 satır 1000 kez okunuyor, ayrıştırılıyor ve anlamsal olarak denetleniyor. Örnekleme (Ders 13.19) bunun üstüne ekleniyor: `std::vector<int>`'i kullanan her dosya onu yeniden örnekliyor, ve bağlayıcı sonunda kopyaların biri hariç hepsini atıyor.

Büyük C++ projelerinin derleme süreleri bu yüzden dakikalarla ve saatlerle ölçülüyor. LLVM'in tamamını sıfırdan derlemek, güçlü bir makinede bile onlarca dakika.

### Hafifletmeler

- **Gereksiz `#include`'lardan kaçın.** Bir başlık bir tipi yalnızca pointer ya da referans olarak kullanıyorsa, onu içermek yerine **ön bildirim** (forward declaration) yeterli: `class Dugum;` (Ders 13.1'deki opak tip). `<iosfwd>` (Ders 13.8'deki `bigint.hpp`) `<iostream>`'in ağır kısmını çekmeden akım tiplerini bildiriyor.
- **Pimpl** (Ders 13.4, Alıştırma 1): sınıfın özel üyelerini bir `.cpp` dosyasındaki ayrı bir yapıya taşıyıp başlıkta yalnızca bir pointer tutmak. Kullanıcılar uygulamanın başlıklarını hiç görmüyor.
- **Önceden derlenmiş başlıklar** (PCH, precompiled headers). Sık kullanılan başlıkları bir kez ayrıştırıp derleyicinin iç temsilini diske yazmak:

```
$ cat ortak.hpp
#include <algorithm>
#include <cstdio>
#include <iostream>
#include <map>
#include <ranges>
#include <regex>
#include <string>
#include <vector>
$ clang++ -std=c++20 -x c++-header ortak.hpp -o ortak.hpp.pch       # 17.7 MB
$ (kullan.cpp'yi 5 kez derle, en iyisi)
8 baslikli kullan.cpp: normal 323 ms, onceden derlenmis baslikla (PCH) 101 ms
```

Aynı dosya, aynı sonuç, üçte bir süre. Bedeli: PCH dosyası 17.7 MB, derleyici sürümüne ve seçeneklere bağlı, ve bütün çeviri birimlerinin aynı ön ek başlıkları aynı sırayla içermesi gerekiyor. Ders 13.29'daki CMake bunu `target_precompile_headers` ile yönetebiliyor.

---

## 2. Tek tanım kuralı (ODR)

Ayrı derleme modelinin ikinci bedeli daha sinsi. Bir başlıktaki bir sınıf ya da `inline` fonksiyon, onu içeren **her** çeviri biriminde tanımlanmış oluyor. Bunun izinli olması için C++ bir kural koyuyor:

> **Tek tanım kuralı** (one definition rule, ODR): Bir programda her fonksiyonun ve değişkenin tek bir tanımı olmalı. Sınıflar, `inline` fonksiyonlar, şablonlar ve `inline` değişkenler birden çok çeviri biriminde tanımlanabilir, **ama her tanım bayt bayt aynı** (aynı token dizisi, aynı anlam) olmak zorunda.

Kuralın ikinci yarısını derleyici denetleyemiyor: her çeviri birimini ayrı derliyor ve diğerlerini görmüyor. Bağlayıcı da denetlemiyor. Bakalım:

```cpp
// odr_a.cpp
#include <cstdio>
inline int surum() { return 1; }              // a.cpp'nin "surum"u
struct Ayar { int seviye; int bayrak; };     // a.cpp'nin Ayar'i: 8 bayt
void b_yazdir(const Ayar &a);                // b.cpp'de tanimli
void a_yazdir() { std::printf("a.cpp: surum() = %d\n", surum()); }
int main() {
    a_yazdir();
    void b_surum(); b_surum();
    Ayar a{3, 1};
    b_yazdir(a);
}
```

```cpp
// odr_b.cpp
#include <cstdio>
inline int surum() { return 2; }              // AYNI ad, farkli govde: ODR ihlali
struct Ayar { int seviye; long bayrak; };    // AYNI ad, farkli duzen: ODR ihlali (16 bayt)
void b_surum() { std::printf("b.cpp: surum() = %d\n", surum()); }
void b_yazdir(const Ayar &a) { std::printf("b.cpp: seviye %d, bayrak %ld\n", a.seviye, a.bayrak); }
```

```
$ clang++ -std=c++20 -O0 odr_a.cpp odr_b.cpp -o odr && ./odr
a.cpp: surum() = 1
b.cpp: surum() = 1
b.cpp: seviye 3, bayrak 6095726336
$ clang++ -std=c++20 -O2 odr_a.cpp odr_b.cpp -o odr && ./odr
a.cpp: surum() = 1
b.cpp: surum() = 2
b.cpp: seviye 3, bayrak 6102542080
```

**Hiçbir uyarı, hiçbir hata.** Ve iki derleme seçeneği iki farklı program üretti:

- **`-O0`**: `b.cpp`'deki `surum()` çağrısı **1** döndürdü, yani `a.cpp`'nin fonksiyonunu çağırdı. Nesne dosyalarına bakınca nedeni görülüyor:

```
$ nm -m odr_a.o | grep surum
0000000000000034 (__TEXT,__text) weak external __Z5surumv
```

`inline` bir fonksiyon (ve her şablon örneklemesi) bir **zayıf sembol** (weak external) olarak yayımlanıyor: "bu sembolün birden çok tanımı olabilir, birini seç ve gerisini at". İki nesne dosyasında da `__Z5surumv` var (Ders 13.3: aynı ad, aynı imza, aynı bozulmuş ad), bağlayıcı karşılaştığı ilkini tuttu ve diğerini attı. ODR, "hepsi aynı" dediği için hangisini seçtiği önemsiz olmalıydı.

- **`-O2`**: `surum()` her iki dosyada da çağrıldığı yere **satır içine alındı**, ve her dosya kendi gövdesini kullandı. Bağlayıcının seçimi artık hiçbir şeyi etkilemiyor.

Aynı kaynak, optimizasyon düzeyine göre farklı davranan bir program: ODR ihlali tanımsız davranış, ve tanımsız davranışın tipik belirtisi bu.

`Ayar` ihlali daha da kötü. `a.cpp` 8 baytlık bir `Ayar` kurdu (`int`, `int`), `b.cpp` aynı adresi 16 baytlık (`int`, dolgu, `long`) olarak okudu: `bayrak`, `a.cpp`'nin yığınında `Ayar`'ın 8. baytından başlayan rastgele 8 bayt. İki dosya da kendi içinde doğru, bağlayıcı yalnızca fonksiyon adlarına bakıyor (`b_yazdir(Ayar const&)`'in bozulmuş adında struct'ın **adı** var, düzeni yok), ve program sessizce çöp yazıyor.

Gerçek hayatta bu hatalar nasıl oluyor? Neredeyse hiç kimse bilerek iki farklı `Ayar` yazmıyor. Ama:

- Bir başlığın içeriği bir **makroya** bağlıysa (`#ifdef HATA_AYIKLA` ile sınıfa ek bir alan) ve iki dosya farklı makrolarla derleniyorsa.
- Bir kütüphanenin başlığı güncellendi ama eski başlıkla derlenmiş bir `.o` ya da `.a` hâlâ bağlanıyorsa.
- İki ayrı kütüphane, isim alanı kullanmadan aynı adlı yardımcı bir sınıf tanımlıyorsa (Ders 13.3: isim alanlarının asıl nedeni).

Savunmalar: her şeyi bir isim alanına koy, dosyaya özgü yardımcıları **adsız bir isim alanına** (`namespace { ... }`, C'deki dosya düzeyi `static`'in C++ hali) koy ki dışarıya hiç sembol vermesinler, ve sınıfların düzenini makrolara bağlama. GCC'nin `-Wodr` uyarısı, bağlama zamanı optimizasyonuyla (`-flto`) birlikte bazı ihlalleri yakalayabiliyor; çalışma anında ASan'ın `detect_odr_violation` seçeneği küresel değişkenlerdeki boyut farklarını buluyor.

---

## 3. C++20 modülleri

Bütün bu sorunların kökü aynı: `#include` bir **metin** yapıştırması, ve her çeviri birimi her şeyi baştan okuyor. Modüller (C++20), başlık dosyalarının yerine **derlenmiş arayüzler** koyuyor:

```cpp
// kesir.cppm: bir C++20 modulu -- arayuz birimi
module;
#include <cstdio>                                  // global modul parcasi: eski basliklar
export module kesir;

long ebob(long a, long b) { while (b) { long t = a % b; a = b; b = t; } return a < 0 ? -a : a; }   // export edilmedi: disaridan gorunmez

export class Kesir {
public:
    Kesir(long p, long q) : p_(p / ebob(p, q)), q_(q / ebob(p, q)) {}
    Kesir operator+(const Kesir &o) const { return {p_ * o.q_ + o.p_ * q_, q_ * o.q_}; }
    void yaz() const { std::printf("%ld/%ld\n", p_, q_); }
private:
    long p_, q_;
};
```

```cpp
import kesir;                                      // #include yok: derlenmis arayuz okunuyor
int main() {
    Kesir a(1, 6), b(1, 3);
    (a + b).yaz();
}
```

```
$ clang++ -std=c++20 --precompile kesir.cppm -o kesir.pcm      # arayuzu derle: 134 KB
$ clang++ -std=c++20 -c kesir.pcm -o kesir.o                   # uygulamanin makine kodu
$ clang++ -std=c++20 -fmodule-file=kesir=kesir.pcm ana.cpp kesir.o -o ana && ./ana
1/2
```

- **`export module kesir;`** bir modül arayüzü bildiriyor. `export` ile işaretlenen adlar (`Kesir`) modülü `import` edenlere görünüyor; işaretlenmeyenler (`ebob`) modülün **içinde** kalıyor:

```
$ clang++ -std=c++20 -fmodule-file=kesir=kesir.pcm -c gizli.cpp      # long f() { return ebob(12, 18); }
gizli.cpp:2:19: error: use of undeclared identifier 'ebob'
```

Başlık dosyalarında "gizli" bir yardımcı fonksiyon yoktu: başlıktaki her şey, içeren herkese görünüyordu (ya da bir `detail` isim alanı adıyla "dokunma" diye rica ediliyordu). Modüllerde kapsülleme, sınıfların `private`'ı gibi, derleyici tarafından uygulanıyor.

- **Global modül parçası** (`module;` ile `export module` arasındaki kısım), henüz modül olmayan eski başlıkları içermenin yolu. Oradaki `<cstdio>` modülün kullanıcılarına sızmıyor: `ana.cpp` `printf`'i görmüyor.
- **`.pcm` dosyası** (Clang'ın "precompiled module"ü), modülün ayrıştırılmış ve anlamsal olarak denetlenmiş halinin ikili gösterimi: PCH'nin modül başına, birleştirilebilir hali. `import` eden her çeviri birimi metni yeniden ayrıştırmak yerine bunu okuyor.
- **Makrolar sızmıyor.** Bir modülün içinde tanımlanan `#define`'lar `import` edene geçmiyor, ve `import` edenin makroları modülün içini etkilemiyor. ODR bölümündeki "makroya bağlı sınıf düzeni" hatası modüllerde mümkün değil: modül bir kez, tek bir makro kümesiyle derleniyor.

Standart kütüphanenin kendisi de C++23'ten beri bir modül olarak sunuluyor: `import std;` tek satırda bütün standart kütüphaneyi, metin ayrıştırmadan getiriyor (libc++'ta `std.cppm`'in önce bir kez derlenmesi gerekiyor). Ders 13.1'den beri yazdığımız `#include <cstdio>` satırlarının yerini alması amaçlanan şey bu.

Bedelleri de var: modüller derleme **sırasını** belirliyor (`ana.cpp`, `kesir.pcm` derlenmeden derlenemez), dolayısıyla derleme sisteminin modül bağımlılıklarını kaynak koddan okuyup bir grafa dökmesi gerekiyor; araç desteği (CMake 3.28+, Ninja, IDE'ler) 2020'lerin ortasına kadar olgunlaşmadı. Büyük kod tabanlarının modüllere geçişi yavaş ilerliyor. Ama yön belli: C++'ın 1985'ten beri taşıdığı C metin modelinin yerini, derleyicinin anladığı arayüzler alıyor.

---

## Alıştırmalar

**1** – Ders 13.8'deki `bigint.hpp`'de `<iosfwd>` yerine `<iostream>` kullanılsaydı, `bigint.hpp`'yi içeren bir dosyanın önişlenmiş satır sayısı ne olurdu? `olc_baslik.py`'yi değiştirerek ölç. `bigint.hpp`'deki `<string>` ve `<vector>`'ün de ön bildirimle değiştirilebileceği bir tasarım (pimpl) düşün.

**2** – ODR örneğini, `surum`'ları `inline` yerine `static` yap. Ne değişiyor? `nm -m` ile sembollere bak. Aynısını adsız bir isim alanıyla (`namespace { inline int surum() ... }`) yap.

**3** – `Ayar` ihlalini ASan ile çalıştır. Yakalanıyor mu? Neden? (İpucu: `a`, `a.cpp`'nin yığınında 8 baytlık bir nesne; `b.cpp` 16 bayt okuyor.)

**4** – `kesir` modülüne bir `export Kesir operator*(Kesir, Kesir)` ekle ve modülü yeniden derlemeden `ana.cpp`'yi yeniden derlemeyi dene. Ne oluyor? Başlık dosyalı bir dünyada aynı değişiklik hangi dosyaların yeniden derlenmesini gerektirirdi?

**5** – Bir şablonu bir modülden export et (`export template <class T> T kare(T x) { return x * x; }`). Ders 13.19'daki "şablon tanımı başlıkta olmalı" sorunu modüllerde nasıl çözülüyor? `.pcm` dosyası şablonun neyini tutuyor?

<details>
<summary>Cevaplar</summary>

**1** – Ölçüm senin; `<iostream>` tek başına 35 000 satırdan fazla getiriyor, `<iosfwd>` birkaç yüz. Pimpl ile `bigint.hpp` yalnızca `class BigInt { struct Ic; std::unique_ptr<Ic> ic_; ... };` ve `<memory>` (ya da ham pointer ile hiçbir başlık) içerebilir; `std::vector<uint32_t>` yalnızca `bigint.cpp`'de. Bedeli her işlemde bir dolaylılık ve her `BigInt` için bir heap ayırması: küçük sayılar için pahalı.

**2** – `static` ile her dosyanın kendi `surum`'u var: `nm -m` sembolü "non-external" (yerel) gösteriyor, bağlayıcı onları birleştirmiyor ve iki dosya her optimizasyon düzeyinde kendi sürümünü çağırıyor (1 ve 2). Adsız isim alanı aynı etkiyi C++'ın yoluyla veriyor (iç bağlantı, internal linkage), ve sınıflar için de çalışıyor: `namespace { struct Ayar { ... }; }` her dosyada ayrı bir tip, ODR ihlali yok.

**3** – Bu örnekte yakalanıyor: denediğimizde ASan `stack-buffer-overflow ... in b_yazdir(Ayar const&) odr_b.cpp:6` dedi. `a`, `main`'in yığın çerçevesinde 8 baytlık bir nesne, ASan etrafına kırmızı bölgeler (redzone) koyuyor, ve `b.cpp`'nin `bayrak`'ı okuması (8. bayttan 16. bayta) tam o bölgeye düşüyor. Ama bu bir şans: ihlal tersine olsaydı (büyük `Ayar`'ı kuran taraf küçük `Ayar` olarak okusaydı) okuma nesnenin içinde kalır ve hiçbir araç bir şey demezdi. Ayrıca `surum()` ihlalini ASan hiç görmüyor: o tamamen geçerli bellek erişimleriyle yanlış fonksiyonu çağırıyor. ODR ihlalleri için güvenilir bir araç yok; "araç sustu" demek "hata yok" demek değil.

**4** – `ana.cpp`, eski `.pcm`'i okuyor ve yeni fonksiyonu görmüyor: `a * b` derlenmez. `.pcm`'in yeniden üretilmesi gerekiyor; Clang `.pcm` ile kaynağın uyuşmadığını fark ederse hata da verebilir. Başlıklı dünyada `kesir.hpp`'ye bir bildirim eklemek, onu (dolaylı olarak bile) içeren **her** dosyanın yeniden derlenmesini gerektirir; modülde de `import kesir` eden dosyalar yeniden derleniyor, ama her biri metni değil derlenmiş arayüzü okuduğu için çok daha hızlı.

**5** – Şablonun tanımı modül arayüzünde ve `.pcm`, şablonun ayrıştırılmış ve denetlenmiş **AST'sini** (soyut sözdizimi ağacı) tutuyor, makine kodu değil. `import` eden her çeviri birimi `kare<int>`'i bu AST'den örnekliyor: metni yeniden ayrıştırmadan. Şablonlar yine "başlıkta" (arayüzde), ama bunun maliyeti her seferinde 24 000 satır metin okumak değil, ikili bir ağacı yüklemek.

</details>

---

## Kaynaklar

- John Lakos, *Large-Scale C++ Software Design*, 1996, ve *Large-Scale C++, Volume I: Process and Architecture*, 2019 (fiziksel tasarım, bağımlılıklar, derleme süresi).
- ISO/IEC 14882:2020, §6.3 ("One-definition rule") ve §10 ("Modules").
- Richard Smith, "Merging Modules", WG21 P1103 (C++20 modüllerinin birleştirilmiş tasarımı).
- Clang belgeleri, "Standard C++ Modules" (`--precompile`, `-fmodule-file`, `import std`).
- Chandler Carruth, "C++ Modules and Large-Scale Development", C++Now 2012; ve Ders 7.16'nın kaynakları (zayıf semboller, bağlayıcı).

**Sıradaki ders:** CMake ve test. Faz boyunca elle yazdığımız derleme komutlarını bir CMake projesine çevirmek, GoogleTest ile birim sınamaları, ve temizleyicilerle (sanitizer) derlenen bir sınama yapılandırması.
