---
title: "13.12 Çoklu ve sanal kalıtım"
description: "İki temelden türeyen bir Dugme: ikinci temelin nesnenin 16. baytında durduğu ve Dugme*'dan Kaydedilebilir*'a dönüşümün adresi 16 artırdığı; nullptr'ın korunması için add/cmp/csel; iki vptr ve 11 girişlik birleşik tablo, offset_to_top (-16); ikinci tablodaki girişlerin this'i 16 geri alan 'non-virtual thunk'lara gittiği (sub x0, x0, #16; b ...) ve -O2'de Clang'ın thunk'a fonksiyonun gövdesini kopyaladığı; elmas problemi: Akim'ın iki kopyası, belirsizlik hataları; virtual kalıtımla tek kopya, kuruluşu en türetilmiş sınıfın yaptığı, vbase_offset ve vcall_offset girişleri; sanal temeldeki bir alana erişimin bir bellek okumasından dörde çıkması."
---

Ders 13.9'dan beri her sınıfın tek bir temeli vardı, ve bu sayede temel parça hep nesnenin **başında**, 0. bayttaydı. Bir `Circle *`'ı `Shape *`'a çevirmek hiçbir komut gerektirmiyordu. C++ bir sınıfın **birden çok** temelden türemesine izin veriyor. O zaman temellerden yalnızca biri başta olabilir. Diğerleri nerede, ve onlara giden pointer'lar nasıl hesaplanıyor?

---

## 1. İki temel

```cpp
// coklu.cpp: iki temelden turemek ve pointer ayarlamasi
#include <cstdio>

struct Cizilebilir {
    virtual ~Cizilebilir() = default;
    virtual void ciz() const = 0;
    int katman = 1;
};
struct Kaydedilebilir {
    virtual ~Kaydedilebilir() = default;
    virtual void kaydet() const = 0;
    int surum = 7;
};
struct Dugme : Cizilebilir, Kaydedilebilir {
    int genislik = 80;
    void ciz() const override    { std::printf("  ciz:    this=%p\n", (const void *)this); }
    void kaydet() const override { std::printf("  kaydet: this=%p\n", (const void *)this); }
};

int main() {
    Dugme d;
    Cizilebilir *c = &d;
    Kaydedilebilir *k = &d;                     // ikinci temel: adres degisir
    std::printf("&d = %p\nc  = %p\nk  = %p (fark %td)\n", (void *)&d, (void *)c, (void *)k,
                (char *)k - (char *)&d);
    c->ciz();
    k->kaydet();                                // this, Dugme'nin basina geri ayarlanmali
    Dugme *geri = static_cast<Dugme *>(k);      // asagi donusum: -16
    std::printf("static_cast<Dugme*>(k) = %p, k == &d: %d\n", (void *)geri, k == &d);
    Kaydedilebilir *bos = static_cast<Dugme *>(nullptr);
    std::printf("bos = %p\n", (void *)bos);
    std::printf("sizeof(Dugme) = %zu\n", sizeof(Dugme));
}
```

```
$ clang++ -std=c++20 -Wall -O2 coklu.cpp -o coklu && ./coklu
&d = 0x16ef3a070
c  = 0x16ef3a070
k  = 0x16ef3a080 (fark 16)
  ciz:    this=0x16ef3a070
  kaydet: this=0x16ef3a070
static_cast<Dugme*>(k) = 0x16ef3a070, k == &d: 1
bos = 0x0
sizeof(Dugme) = 32
```

Arayüz anlamında bu çok doğal: bir düğme hem çizilebilir hem kaydedilebilir bir şey, ve her iki arayüzü bekleyen koda verilebilmeli. Ama çıktıdaki üçüncü satır yeni: **`k`, `&d` ile aynı adres değil**. 16 bayt ileride. Ve `k == &d` yine de doğru.

```
$ clang++ -std=c++20 -Xclang -fdump-record-layouts -fsyntax-only coklu.cpp
         0 | struct Dugme
         0 |   struct Cizilebilir (primary base)
         0 |     (Cizilebilir vtable pointer)
         8 |     int katman
        16 |   struct Kaydedilebilir (base)
        16 |     (Kaydedilebilir vtable pointer)
        24 |     int surum
        28 |   int genislik
           | [sizeof=32, dsize=32, align=8,
           |  nvsize=32, nvalign=8]
```

İki temel, bildirim sırasıyla art arda yerleşiyor. İlki (**birincil temel**, primary base) 0. baytta, ikincisi 16. baytta. Her biri **kendi vptr'sini** taşıyor: Dugme nesnesinin içinde iki vptr var. Bir `Kaydedilebilir *`, Kaydedilebilir'in vptr'sini ve `surum`'unu 0. ve 8. baytlarında görmeyi bekliyor, yani Dugme'nin **16. baytını** göstermeli. Ders 13.2'deki `ALT_TIP` (container_of) makrosunun sıfır olmayan bir uzaklıkla çalıştığı durum bu.

### Pointer ayarlaması

```cpp
void kullan(long, long, long);
struct A { virtual ~A(); virtual void f() const = 0; long a; };
struct B { virtual ~B(); virtual void g() const = 0; long b; };
struct D : A, B { void f() const override; void g() const override; long d; };
void D::g() const { kullan(a, b, d); kullan(d, b, a); }
B *yukari(D *p) { return p; }
D *asagi(B *p) { return static_cast<D *>(p); }
```

```
$ clang++ -std=c++20 -O2 -S thunk.cpp -o -
__Z6yukariP1D:
	add	x8, x0, #16         ; x8 = p + 16
	cmp	x0, #0
	csel	x0, xzr, x8, eq     ; p == nullptr ise nullptr, degilse p + 16
	ret
__Z5asagiP1B:
	sub	x8, x0, #16         ; x8 = p - 16
	cmp	x0, #0
	csel	x0, xzr, x8, eq
	ret
```

İkinci temele dönüşüm artık bir **toplama**. `nullptr`'ın özel olarak korunması gerekiyor: boş pointer'a 16 eklemek boş olmayan bir pointer üretirdi (`0x10`), ve `if (k)` yanlış sonuç verirdi. Çıktıdaki `bos = 0x0` satırı bu korumanın sonucu. `k == &d` karşılaştırmasında da derleyici önce `&d`'yi `Kaydedilebilir *`'a çeviriyor (+16), sonra karşılaştırıyor. Referanslar boş olamadığı için referans dönüşümlerinde `cmp`/`csel` yok, yalnızca `add`.

Bu, bir önceki derslerde söylediğimiz "yukarı dönüşüm ücretsiz" kuralının sınırı: yalnızca birincil temel için ücretsiz. Ve bir sonuç: `(Kaydedilebilir *)(void *)&d` gibi `void *` üzerinden dolaşan bir dönüşüm, toplamayı **atlıyor** ve yanlış adres veriyor. C'deki alışkanlıkla `void *` kullanmanın C++'ta tehlikeli olduğu yerlerden biri (Ders 13.13'teki `reinterpret_cast`).

---

## 2. İki tablo ve thunk'lar

Çıktıda bir şey daha var: `k->kaydet()` çağrısında `this` = `0x16ef3a070`, yani `k` değil `&d`. `Dugme::kaydet`, bir Dugme'nin üye fonksiyonu ve `this`'in **Dugme'nin başını** göstermesini bekliyor (`genislik`'i 28. baytta arayacak). Ama çağıran, elinde yalnızca `k`'yi (Dugme + 16) tutuyor ve onun bir Dugme olduğunu bilmiyor. `this`'i kim geri ayarlıyor?

```
$ clang++ -std=c++20 -Xclang -fdump-vtable-layouts -c coklu.cpp -o /dev/null
Vtable for 'Dugme' (11 entries).
   0 | offset_to_top (0)
   1 | Dugme RTTI
       -- (Cizilebilir, 0) vtable address --
       -- (Dugme, 0) vtable address --
   2 | Dugme::~Dugme() [complete]
   3 | Dugme::~Dugme() [deleting]
   4 | void Dugme::ciz() const
   5 | void Dugme::kaydet() const
   6 | offset_to_top (-16)
   7 | Dugme RTTI
       -- (Kaydedilebilir, 16) vtable address --
   8 | Dugme::~Dugme() [complete]
       [this adjustment: -16 non-virtual] method: Kaydedilebilir::~Kaydedilebilir()
   9 | Dugme::~Dugme() [deleting]
       [this adjustment: -16 non-virtual] method: Kaydedilebilir::~Kaydedilebilir()
  10 | void Dugme::kaydet() const
       [this adjustment: -16 non-virtual] method: void Kaydedilebilir::kaydet() const
```

Dugme'nin "tablosu" aslında art arda iki tablo (bir **vtable grubu**):

- **Birincil tablo** (0–5): Cizilebilir'in vptr'si buraya bakıyor. Dugme'nin bütün sanal fonksiyonları burada, `kaydet` dahil (Dugme'nin kendi tipiyle yapılan çağrılar için).
- **İkincil tablo** (6–10): Kaydedilebilir'in vptr'si (16. baytta) buraya bakıyor. `offset_to_top (-16)`: "bu alt nesne, tam nesnenin başından 16 bayt ileride". Ve girişlerin yanında bir not: **`this adjustment: -16`**.

İkincil tablodaki `kaydet` girişi `Dugme::kaydet`'i **doğrudan** göstermiyor. Küçük bir ara fonksiyonu gösteriyor: **thunk**.

```
$ clang++ -std=c++20 -Os -S thunk.cpp -o -
__ZThn16_NK1D1gEv:
	sub	x0, x0, #16         ; this -= 16: B parcasindan D'nin basina
	b	__ZNK1D1gEv         ; asil fonksiyona atla (donus adresine dokunmadan)
```

```
$ nm thunk.o | grep Th | c++filt
0000000000000030 T non-virtual thunk to D::g() const
```

Bozulmuş ad bile işi söylüyor: `_ZThn16_` = "thunk, sanal olmayan uzaklık 16". `k->kaydet()` çağrısı, Ders 13.10'daki sanal çağrıdan farklı değil (`ldr x8, [x0]; ldr x1, [x8, #...]; br x1`). Çağıran hiçbir ayarlama bilmiyor. Ayarlama tablonun içinde saklı: thunk iki komut, ve maliyeti bir fazladan atlama.

`-O2`'de Clang bir adım daha ileri gidiyor: atlamak yerine fonksiyonun **gövdesini** thunk'a kopyalıyor ve bütün uzaklıkları 16 kaydırıyor:

```
$ clang++ -std=c++20 -O2 -S thunk.cpp -o -
__ZNK1D1gEv:
	...
	ldr	x0, [x0, #8]        ; a: D'nin 8. bayti
	ldp	x1, x2, [x19, #24]  ; b ve d
	bl	__Z6kullanlll
	...
__ZThn16_NK1D1gEv:
	...
	ldur	x0, [x0, #-8]       ; a: B parcasinin 8 bayt gerisi
	ldp	x1, x2, [x19, #8]
	bl	__Z6kullanlll
	...
```

Aynı fonksiyonun iki kopyası, biri `this`'i D'nin başında, diğeri B parçasında bekliyor. Fazladan atlama yok, bedeli kod boyutu.

Yıkıcılar da thunk'la çağrılıyor (8 ve 9). `delete k;` (k bir `Kaydedilebilir *`), ikincil tablonun deleting yıkıcısına gidiyor, o `this`'i 16 geri alıp Dugme'nin yıkıcısını çağırıyor ve **Dugme'nin başını** `operator delete`'e veriyor. 16 bayt ilerideki adresi serbest bırakmaya çalışsaydı, Ders 13.5'teki `new[]`/`delete` uyumsuzluğundaki gibi "hiç ayrılmamış adres" hatası olurdu.

---

## 3. Elmas problemi

Çoklu kalıtım, iki temelin **ortak bir temeli** olunca zorlaşıyor. Standart kütüphanenin `std::iostream`'i tam olarak bu: `std::istream` ve `std::ostream`'den türüyor, ikisi de `std::ios_base`'den. Küçük bir modelle:

```cpp
// elmas.cpp: elmas kalitim, once sanal olmadan sonra sanal temelle
#include <cstdio>

#ifdef SANAL
#define V virtual
#else
#define V
#endif

struct Akim {
    int hata = 0;
    explicit Akim(const char *kim) { std::printf("  Akim(%s)\n", kim); }
    virtual ~Akim() = default;
};
struct Girdi  : V Akim { Girdi()  : Akim("Girdi")  { std::printf("  Girdi\n"); }  int okunan = 0; };
struct Cikti  : V Akim { Cikti()  : Akim("Cikti")  { std::printf("  Cikti\n"); }  int yazilan = 0; };
struct GirdiCikti : Girdi, Cikti {
#ifdef SANAL
    GirdiCikti() : Akim("GirdiCikti") { std::printf("  GirdiCikti\n"); }
#else
    GirdiCikti() { std::printf("  GirdiCikti\n"); }
#endif
};

int main() {
    std::printf("kurulus:\n");
    GirdiCikti gc;
    gc.Girdi::hata = 5;
    std::printf("Girdi::hata = %d, Cikti::hata = %d\n", gc.Girdi::hata, gc.Cikti::hata);
    std::printf("&Girdi::Akim = %p, &Cikti::Akim = %p\n",
                (void *)static_cast<Akim *>(static_cast<Girdi *>(&gc)),
                (void *)static_cast<Akim *>(static_cast<Cikti *>(&gc)));
    std::printf("sizeof: Akim %zu, Girdi %zu, Cikti %zu, GirdiCikti %zu\n",
                sizeof(Akim), sizeof(Girdi), sizeof(Cikti), sizeof(GirdiCikti));
}
```

Önce `virtual` olmadan:

```
$ clang++ -std=c++20 -O2 elmas.cpp -o e1 && ./e1
kurulus:
  Akim(Girdi)
  Girdi
  Akim(Cikti)
  Cikti
  GirdiCikti
Girdi::hata = 5, Cikti::hata = 0
&Girdi::Akim = 0x16b27e060, &Cikti::Akim = 0x16b27e070
sizeof: Akim 16, Girdi 16, Cikti 16, GirdiCikti 32
```

Bir `GirdiCikti`'nin içinde **iki** Akim var: biri Girdi'nin, biri Cikti'nin. İki kez kuruldu, iki farklı adreste, ve iki ayrı `hata` alanı. Bir akımın hata durumu tek olmalı: girdi tarafında oluşan bir hatayı çıktı tarafı görmüyor. "Elmas" adı, sınıf diyagramının şeklinden geliyor (Akim tepede, GirdiCikti dipte), ama bellekte elmas yok: iki ayrı kol.

İki kopya bir de **belirsizlik** yaratıyor:

```cpp
int f(GirdiCikti &g){ return g.hata; }
Akim *h(GirdiCikti *g){ return g; }
```

```
$ clang++ -std=c++20 -c belirsiz.cpp
belirsiz.cpp:2:32: error: non-static member 'hata' found in multiple base-class subobjects of type 'Akim':
belirsiz.cpp:3:32: error: ambiguous conversion from derived class 'GirdiCikti' to base class 'Akim':
```

Hangi `hata`? Hangi Akim? Programda `gc.Girdi::hata` diye nitelemek zorunda kalmamızın nedeni buydu.

### `virtual` kalıtım

`struct Girdi : virtual Akim` diyerek "Akim'ı, benimle aynı en türetilmiş nesnenin içindeki **diğer herkesle paylaşırım**" diyoruz:

```
$ clang++ -std=c++20 -O2 -DSANAL elmas.cpp -o e2 && ./e2
kurulus:
  Akim(GirdiCikti)
  Girdi
  Cikti
  GirdiCikti
Girdi::hata = 5, Cikti::hata = 5
&Girdi::Akim = 0x16d25a080, &Cikti::Akim = 0x16d25a080
sizeof: Akim 16, Girdi 32, Cikti 32, GirdiCikti 48
```

Tek bir Akim, tek bir adres, tek bir `hata`. Kuruluşa bakın: Akim **bir kez** ve **GirdiCikti tarafından** kuruldu (`Akim(GirdiCikti)`). Girdi ve Cikti'nin başlatma listelerindeki `Akim("Girdi")` ve `Akim("Cikti")` **yok sayıldı**. Kural: sanal temeli her zaman **en türetilmiş** sınıf kuruyor, ve o da diğer bütün temellerden **önce**. Mantıklı: Girdi ve Cikti ikisi de "Akim'ı ben kurarım" diyemez, ikisinden biri seçilmeli, ve paylaşılan şeyi ancak her şeyi gören en alttaki sınıf bilebilir. Bunun sonucu, sanal temelin kurucu argümanlarını **her** en türetilmiş sınıfın vermesi gerekiyor: GirdiCikti'den türeyen bir sınıf da `Akim(...)`'ı kendisi çağırmalı.

Ders 13.9'da bahsettiğimiz `C1` (tam nesne) ve `C2` (temel nesne) kurucuları burada ayrışıyor: `Girdi::Girdi` bir `C1` olarak çağrılınca (tek başına bir `Girdi g;`) Akim'ı kuruyor, `C2` olarak çağrılınca (GirdiCikti'nin içinde) kurmuyor.

### Sanal temel nerede?

```
$ clang++ -std=c++20 -DSANAL -Xclang -fdump-record-layouts -fsyntax-only elmas.cpp
         0 | struct GirdiCikti
         0 |   struct Girdi (primary base)
         0 |     (Girdi vtable pointer)
         8 |     int okunan
        16 |   struct Cikti (base)
        16 |     (Cikti vtable pointer)
        24 |     int yazilan
        32 |   struct Akim (virtual base)
        32 |     (Akim vtable pointer)
        40 |     int hata
           | [sizeof=48, dsize=44, align=8,
           |  nvsize=28, nvalign=8]
```

Akim artık en sonda, 32. baytta. Ve sorun şu: **Girdi'ye göre** Akim'ın uzaklığı sabit değil. Tek başına bir Girdi nesnesinde Akim, Girdi'nin hemen arkasında (16. bayt). Bir GirdiCikti'nin içindeki Girdi parçası için 32. bayt. Bir `Girdi *` alan fonksiyon, gösterdiği Girdi'nin hangi nesnenin içinde olduğunu bilmiyor. Uzaklık **çalışma anında** öğrenilmeli, ve yeri tablo:

```
$ clang++ -std=c++20 -DSANAL -Xclang -fdump-vtable-layouts -c elmas.cpp -o /dev/null
Vtable for 'GirdiCikti' (15 entries).
   0 | vbase_offset (32)
   1 | offset_to_top (0)
   2 | GirdiCikti RTTI
       -- (Girdi, 0) vtable address --
       -- (GirdiCikti, 0) vtable address --
   3 | GirdiCikti::~GirdiCikti() [complete]
   4 | GirdiCikti::~GirdiCikti() [deleting]
   5 | vbase_offset (16)
   6 | offset_to_top (-16)
   7 | GirdiCikti RTTI
       -- (Cikti, 16) vtable address --
   8 | GirdiCikti::~GirdiCikti() [complete]
       [this adjustment: -16 non-virtual] method: Cikti::~Cikti()
   9 | GirdiCikti::~GirdiCikti() [deleting]
       [this adjustment: -16 non-virtual] method: Cikti::~Cikti()
  10 | vcall_offset (-32)
  11 | offset_to_top (-32)
  12 | GirdiCikti RTTI
       -- (Akim, 32) vtable address --
  13 | GirdiCikti::~GirdiCikti() [complete]
       [this adjustment: 0 non-virtual, -24 vcall offset offset] method: Akim::~Akim()
  14 | GirdiCikti::~GirdiCikti() [deleting]
       [this adjustment: 0 non-virtual, -24 vcall offset offset] method: Akim::~Akim()
```

Üç tablo, ve iki yeni giriş türü:

- **`vbase_offset`**: "buradan sanal temele kaç bayt". Girdi'nin tablosunda 32, Cikti'ninkinde 16 (Cikti 16. baytta, Akim 32'de). Tek başına bir Girdi'nin tablosunda bu sayı 16 olurdu. Aynı kod, farklı tablolardan farklı sayılar okuyarak her durumda doğru adresi buluyor.
- **`vcall_offset`**: sanal temelin tablosundaki thunk'lar için. Akim'ın yıkıcısını ezen fonksiyonun `this`'i ne kadar geri alacağı da sabit değil, ve tablodan okunuyor ("virtual thunk").

Sanal temeldeki bir alana erişimin maliyeti:

```cpp
struct Akim { virtual ~Akim(); int hata; };
struct Girdi1 : Akim         { int okunan; };
struct Girdi2 : virtual Akim { int okunan; };
int oku1(const Girdi1 *g) { return g->hata; }
int oku2(const Girdi2 *g) { return g->hata; }
```

```
$ clang++ -std=c++20 -O2 -S vbase.cpp -o -
__Z4oku1PK6Girdi1:
	ldr	w0, [x0, #8]        ; hata: sabit uzaklik
	ret
__Z4oku2PK6Girdi2:
	ldr	x8, [x0]            ; vptr
	ldur	x8, [x8, #-24]      ; vptr[-3] = vbase_offset
	add	x8, x0, x8          ; sanal temelin adresi
	ldr	w0, [x8, #8]        ; hata
	ret
```

Bir okuma yerine dört işlem, üçü birbirine bağlı (her biri bir öncekinin sonucunu bekliyor). Sanal kalıtım bedava değil: nesneler büyüyor (Girdi 16'dan 32'ye), kurucular karmaşıklaşıyor (C1/C2 ayrımı), ve sanal temele her erişim tablodan geçiyor.

---

## 4. Ne zaman kullanılmalı

- **Arayüzlerden çoklu kalıtım iyi.** Dugme gibi, verisi olmayan (ya da az olan) birkaç saf soyut sınıftan türemek Java'nın "bir sınıf, birden çok arayüz" modelinin aynısı. Maliyeti nesne başına arayüz başına bir vptr, ve ikincil arayüzler üzerinden çağrılarda bir thunk.
- **Sanal kalıtım nadiren gerekiyor.** Gerçekten paylaşılması gereken, durumu olan bir ortak temel olduğunda (iostream'deki hata bayrakları ve biçim ayarları gibi). Çoğu tasarımda ortak temeli bir **üye** olarak tutmak ya da arayüzleri durumsuz yapmak elmastan kurtarıyor.
- **Derleyici kodunda** çoklu kalıtım az görülür. LLVM ve Clang'ın büyük sınıf hiyerarşileri (AST düğümleri, IR değerleri) tek kalıtımlı ve sanal fonksiyonları bile çoğu yerde kullanmıyor: tipi bir etiket alanında tutup Ders 13.13'teki `isa<>`/`dyn_cast<>` ile ayırt ediyorlar. Nedeni bu derste gördüğümüz maliyetler, ve nesnelerin milyonlarca olması.

---

## Alıştırmalar

**1** – `Dugme`'nin temellerinin sırasını değiştir (`struct Dugme : Kaydedilebilir, Cizilebilir`). Hangi dönüşüm artık ücretsiz, hangisi +16? `-fdump-vtable-layouts` çıktısında thunk'lar hangi tabloya geçti?

**2** – `Dugme *d = new Dugme; Kaydedilebilir *k = d; delete k;` çalışıyor mu? ASan ne der? `Kaydedilebilir`'in yıkıcısı sanal olmasaydı ne olurdu? (Ders 13.11 ile birleştir: iki ayrı hata.)

**3** – `void *v = &d; Kaydedilebilir *k = static_cast<Kaydedilebilir *>(v); k->kaydet();` ne yapar? `k`'nin değerini yazdır. Doğru dönüşüm hangi ara tipten geçmeli?

**4** – Elmasta, GirdiCikti'den türeyen bir `Dosya : GirdiCikti` yaz ve kurucusunda `Akim(...)`'ı çağırma. Akim'ın varsayılan kurucusu yoksa hata ne der? Varsa, GirdiCikti'nin başlatma listesindeki `Akim("GirdiCikti")` çağrılır mı?

**5** – Bir `Girdi *` üzerinden `hata`'ya erişim dört işlem sürüyordu. Bir `GirdiCikti *` üzerinden (`gc->hata`) kaç işlem? Neden? `-S` ile doğrula.

<details>
<summary>Cevaplar</summary>

**1** – `Kaydedilebilir` birincil temel olur (0. bayt) ve `Kaydedilebilir *`'a dönüşüm ücretsizleşir; `Cizilebilir *`'a dönüşüm +16 olur. Birincil tablo Kaydedilebilir'in vptr'sinin baktığı tablo olur; `this adjustment: -16` notları ve thunk'lar `ciz` ile yıkıcıların ikincil (Cizilebilir) tablosundaki girişlerine geçer.

**2** – Çalışıyor: ikincil tablonun deleting yıkıcısı bir thunk, `this`'i 16 geri alıp Dugme'nin yıkıcısını ve doğru adresle `operator delete`'i çağırıyor. Yıkıcı sanal olmasaydı: hem Dugme'nin yıkıcısı çağrılmazdı (Ders 13.11), hem de `operator delete`'e `k`'nin kendisi (Dugme + 16) verilirdi ve ASan "attempting free on address which was not malloc()-ed" derdi.

**3** – `void *`'dan `static_cast` ayarlama yapamıyor: derleyici `v`'nin bir Dugme'yi gösterdiğini bilmiyor. `k == v` olur, yani Cizilebilir parçasının adresi, ve `k->kaydet()` Cizilebilir'in vptr'sini Kaydedilebilir'inki sanıp tablosunun yanlış girişini çağırır: tanımsız davranış. Bu düzende o girişte `Dugme::ciz` var: denediğimizde `k` ile `&d` aynı adresi verdi ve `k->kaydet()` satırı `ciz: this=...` yazdırdı. Doğrusu: `static_cast<Kaydedilebilir *>(static_cast<Dugme *>(v))`: `void *`'a hangi tipten çevirdiysen, ondan geri çevir.

**4** – Varsayılan kurucusu yoksa: "constructor for 'Dosya' must explicitly initialize the base class 'Akim' which does not have a default constructor". Sanal temeli artık Dosya kuruyor. Varsa: Akim, Dosya'nın kurucusu tarafından varsayılan kurucusuyla kurulur, ve GirdiCikti'nin listesindeki `Akim("GirdiCikti")` **yok sayılır** (GirdiCikti, C2 olarak çağrıldığı için).

**5** – Yine dört işlem (`ldr`, `ldur [x8, #-24]`, `add`, `ldr`). İlk bakışta derleyici uzaklığı bilmeli gibi görünüyor, ama bir `GirdiCikti *`, GirdiCikti'den **türemiş** bir nesnenin içindeki GirdiCikti parçasını da gösterebilir, ve orada sanal temel başka bir uzaklıkta olabilir. `struct GirdiCikti final` yapınca bu olasılık kalkıyor ve derleyici sabit uzaklığı kullanıyor: tek bir `ldr w0, [x0, #40]` (32. bayttaki Akim'ın 8. baytı). İki sürümü aynı dosyada `-S` ile derleyince fark açıkça görülüyor.

</details>

---

## Kaynaklar

- Stanley B. Lippman, *Inside the C++ Object Model*, Bölüm 3.4 (çoklu ve sanal kalıtımda veri yerleşimi) ve 4.2 (çoklu kalıtımda sanal fonksiyonlar ve thunk'lar).
- "Itanium C++ ABI", §2.5.2 (vtable grupları), §2.6 (`vbase_offset`, `vcall_offset`), §5.1.4 (thunk adlandırması: `Th`, `Tv`).
- Bjarne Stroustrup, *The Design and Evolution of C++*, Bölüm 12 ("Multiple Inheritance").
- Scott Meyers, *Effective C++* (3. baskı), Madde 40 ("Use multiple inheritance judiciously").
- Nathan Sidwell ve diğerleri, "C++ ABI for IA-64: Code and Implementation Examples" (vtable ve VTT örnekleri).

**Sıradaki ders:** RTTI ve dönüşümler. Dört C++ dönüşümü (`static_cast`, `dynamic_cast`, `reinterpret_cast`, `const_cast`), tablonun RTTI girişini kullanan `dynamic_cast`'in maliyeti, ve LLVM'in onun yerine kullandığı `isa<>`/`dyn_cast<>`.
