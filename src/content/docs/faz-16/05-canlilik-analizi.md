---
title: "16.5 Canlılık analizi (liveness)"
description: "Bir değişkenin bir noktada canlı olması: o noktadan çıkan bir yolda yeniden tanımlanmadan okunması. Use ve def kümeleri, geri yönlü ve birleşimli denklemler, toplam fonksiyonu üzerinde turların iz tablosu, φ-fonksiyonlarının kenar kullanımları, komut düzeyinde canlılık ve aynı anda canlı yazmaç sayısı, girişte canlı olan değişkenlerle 'ilk değeri verilmemiş' uyarısı ve Clang'ın uyarılarıyla karşılaştırma; canlılığın kullanıldığı yerler."
---

Ders 16.4'ün çerçevesine ilk gerçek problemi veriyoruz. Bir değişken bir noktada **canlı** (live) ise o noktadaki değeri ileride okunabilir; **ölü** ise o değeri tutan yazmaç başka bir şey için kullanılabilir, o değeri hesaplayan komut gereksiz olabilir. Canlılık, derleyicinin en çok kullandığı analizlerden biri: yazmaç atamasının, ölü kod eliminasyonunun, budanmış SSA'nın ve ilk değeri verilmemiş değişken uyarısının temeli.

---

## 1. Tanım ve denklemler

*x*, *p* noktasında canlıdır ⟺ *p*'den başlayan ve *x*'i yeniden tanımlamadan okuyan bir yol vardır.

"Bir yol vardır": ∪. "Başlayan yol": geleceğe bakıyoruz, bilgi geriye akar. Her blok için iki küme:

- **use[B]:** B'de, B içinde tanımlanmadan **önce** okunan değişkenler. Bunlar B'nin girişinde kesinlikle canlı.
- **def[B]:** B'de tanımlanan değişkenler. B'nin çıkışında canlı olsalar bile, girişteki değerleri B'den geçerken ezilir.

$$\text{IN}[B] = \text{use}[B] \cup (\text{OUT}[B] - \text{def}[B]), \qquad \text{OUT}[B] = \bigcup_{S \in \text{ard}(B)} \text{IN}[S]$$

Çıkış bloklarının OUT'u ∅: fonksiyondan çıktıktan sonra hiçbir yazmaç okunmuyor (dönüş değeri `don`'un kendisinde okunuyor). Ders 16.4'ün diliyle: gen = use, kill = def, geri yön, ∪.

```cpp
/* ---- 2. canlilik: geri yonlu, birlesim ---- */
static Problem canlilik_problemi(Fonksiyon &f, const std::vector<Blok *> &sira) {
    int n = (int)f.yz.size();
    Problem p{false, false, n, {}, {}, {}, Kume(n)};
    p.gen.assign(sira.size(), Kume(n)); p.kill = p.gen; p.ek = p.gen;
    for (Blok *b : sira) {
        Kume &use = p.gen[b->sira], &def = p.kill[b->sira];
        for (auto &k : b->k) {
            if (k.op == Op::phi) {                   /* phi kullanimi, ilgili oncul kenarinin sonunda */
                for (size_t j = 0; j < k.a.size(); j++) if (!k.a[j].sabit()) p.ek[k.b[j]->sira].ekle(k.a[j].r);
            } else for (int u : kullanimlar(k)) if (!def.var(u)) use.ekle(u);
            if (k.h >= 0) def.ekle(k.h);
        }
    }
    return p;
}

Canlilik canlilik(Fonksiyon &f) {
    Canlilik c;
    c.sira = ters_sonsira(f);
    c.p = canlilik_problemi(f, c.sira);
    std::vector<Blok *> geri(c.sira.rbegin(), c.sira.rend());   /* geri problem: sonsira */
    c.c = coz(geri, c.p, Strateji::oncelikli);
    return c;
}
```

`canlilik_problemi` blokları bir kez baştan sona dolaşıp use ve def'i kuruyor: bir komutun okuduğu bir yazmaç bloğun daha önceki bir komutunda tanımlanmadıysa use'a giriyor. φ-fonksiyonları ayrı: `x3 = phi [x1, B0], [x2, B2]`'de `x1`, B0'ın **sonunda** okunuyor; bu bloğun girişinde değil. Bu kullanımlar problemin `ek` kümesine, ilgili öncülün çıkışına ekleniyor. Bu fark SSA'dan çıkarken (Ders 16.9) önemli olacak.

## 2. İz tablosu

Ders 16.1'deki `toplam` fonksiyonu için. Bloklar Ders 16.3'teki gibi: B0 ilklendirme, B1 döngü testi, B2 gövde, B3 dönüş.

```text
$ ./minic -analiz=canli -iz -f=toplam ornekler/f16/toplam.c
canlilik: toplam
  B0   use = {}                       def = {n, s, i}
  B1   use = {n, i}                   def = {t1}
  B3   use = {s}                      def = {}
  B2   use = {s, i}                   def = {s, i}
  -- tur 1 --
  B2   OUT = {}                         IN = {s, i}
  B3   OUT = {}                         IN = {s}
  B1   OUT = {s, i}                     IN = {n, s, i}
  B0   OUT = {n, s, i}                  IN = {}
  -- tur 2 --
  B2   OUT = {n, s, i}                  IN = {n, s, i}
  B3   OUT = {}                         IN = {s}
  B1   OUT = {n, s, i}                  IN = {n, s, i}
  B0   OUT = {n, s, i}                  IN = {}
  -- tur 3 --
  B2   OUT = {n, s, i}                  IN = {n, s, i}
  B3   OUT = {}                         IN = {s}
  B1   OUT = {n, s, i}                  IN = {n, s, i}
  B0   OUT = {n, s, i}                  IN = {}
  sirali cozum: 3 tur (12 blok hesabi), oncelikli is listesi: 6 blok hesabi
```

Geri analiz olduğu için bloklar sonsırada dolaşılıyor: B2, B3, B1, B0. Turları izleyelim:

- **Tur 1.** B2'nin ardılı B1 henüz hesaplanmadı (IN[B1] = ∅), bu yüzden OUT[B2] = ∅ ve IN[B2] = use[B2] = {s, i}. B3 dönüş bloğu: IN = {s}. B1'in ardılları B2 ve B3: OUT[B1] = {s, i}, IN[B1] = {n, i} ∪ ({s, i} − {t1}) = {n, s, i}. B0: OUT[B0] = {n, s, i}, IN[B0] = ∅ çünkü B0 üçünü de tanımlıyor.
- **Tur 2.** Artık IN[B1] = {n, s, i} biliniyor; geri kenar üzerinden B2'ye ulaşıyor: OUT[B2] = {n, s, i}. `n` döngünün her turunda okunuyor, gövdede tanımlanmıyor: gövde boyunca canlı. Başka değişiklik yok.
- **Tur 3.** Hiçbir şey değişmiyor; çözüm bulundu.

Sonuç tam beklendiği gibi: döngünün içinde `n`, `s` ve `i` her yerde canlı; döngüden çıkınca yalnızca `s`. `t1` hiçbir bloğun sınırında canlı değil: B1'in içinde tanımlanıp hemen okunuyor. Fonksiyonun girişinde (IN[B0]) hiçbir şey canlı değil: her değişken okunmadan önce tanımlanıyor.

## 3. Komut düzeyinde canlılık

Blokların sınırındaki bilgiden her komutun arasındaki bilgi tek bir geri geçişle çıkıyor: bloğun çıkışından başla, her komutta önce tanımladığını çıkar, sonra okuduklarını ekle.

```cpp
/* ---- komut duzeyinde canlilik: blogun cikisindan geriye ---- */
std::vector<Kume> komut_canliligi(Fonksiyon &, Blok *b, const Kume &cikis) {
    std::vector<Kume> r(b->k.size());
    Kume canli = cikis;
    for (int j = (int)b->k.size() - 1; j >= 0; j--) {
        r[j] = canli;
        Komut &k = b->k[j];
        if (k.h >= 0) canli.sil(k.h);
        if (k.op != Op::phi) for (int u : kullanimlar(k)) canli.ekle(u);
    }
    return r;
}
```

Ders 16.3'teki `enbuyuk_fark` fonksiyonu için, her komuttan **sonra** canlı yazmaçlar:

```text
$ ./minic -analiz=canli-komut -f=enbuyuk_fark ornekler/f16/enbuyuk.c
fonk enbuyuk_fark
B0:                                          canli: {}
    a = param 0                              {a}
    n = param 1                              {a, n}
    t1 = topla.ptr a, 0                      {a, n, t1}
    enk = yukle.i32 [t1]                     {a, n, enk}
    t3 = topla.ptr a, 0                      {a, n, enk, t3}
    enb = yukle.i32 [t3]                     {a, n, enk, enb}
    i = 1                                    {a, n, enk, enb, i}
    atla B1                                  {a, n, enk, enb, i}
B1:                                          canli: {a, n, enk, enb, i}
    t5 = kucuk.i32 i, n                      {a, n, enk, enb, i, t5}
    dal t5, B2, B7                           {a, n, enk, enb, i}
B2:                                          canli: {a, n, enk, enb, i}
    t6 = carp.i64 i, 4                       {a, n, enk, enb, i, t6}
    t7 = topla.ptr a, t6                     {a, n, enk, enb, i, t7}
    t8 = yukle.i32 [t7]                      {a, n, enk, enb, i, t8}
    t9 = kucuk.i32 t8, enk                   {a, n, enk, enb, i, t9}
    dal t9, B3, B4                           {a, n, enk, enb, i}
B3:                                          canli: {a, n, enb, i}
    t10 = carp.i64 i, 4                      {a, n, enb, i, t10}
    t11 = topla.ptr a, t10                   {a, n, enb, i, t11}
    enk = yukle.i32 [t11]                    {a, n, enk, enb, i}
    atla B6                                  {a, n, enk, enb, i}
B4:                                          canli: {a, n, enk, enb, i}
    t13 = carp.i64 i, 4                      {a, n, enk, enb, i, t13}
    t14 = topla.ptr a, t13                   {a, n, enk, enb, i, t14}
    t15 = yukle.i32 [t14]                    {a, n, enk, enb, i, t15}
    t16 = buyuk.i32 t15, enb                 {a, n, enk, enb, i, t16}
    dal t16, B5, B6                          {a, n, enk, enb, i}
B5:                                          canli: {a, n, enk, i}
    t17 = carp.i64 i, 4                      {a, n, enk, i, t17}
    t18 = topla.ptr a, t17                   {a, n, enk, i, t18}
    enb = yukle.i32 [t18]                    {a, n, enk, enb, i}
    atla B6                                  {a, n, enk, enb, i}
B6:                                          canli: {a, n, enk, enb, i}
    t20 = i                                  {a, n, enk, enb, t20}
    i = topla.i32 t20, 1                     {a, n, enk, enb, i}
    atla B1                                  {a, n, enk, enb, i}
B7:                                          canli: {enk, enb}
    t22 = cikar.i32 enb, enk                 {t22}
    don t22                                  {}
ayni anda en cok 6 canli yazmac
```

En yüksek sayı **yazmaç baskısı** (register pressure): bu fonksiyon hiçbir noktada 6'dan fazla değeri aynı anda tutmuyor. Bir hedef makinede bu kadar yazmaç varsa hiçbir değerin belleğe dökülmesi (spill) gerekmiyor. AArch64'te 31 genel yazmaç var; Ders 7'deki RISC-V'de de öyle. Yazmaç ataması (Faz 17'den sonra arka yüzde) tam olarak bu bilgiyle çalışır: aynı anda canlı iki değer aynı yazmaçta olamaz. Ders 16.9'daki kopya birleştirme bu kuralı ilk kez kullanacak.

## 4. İlk değeri verilmemiş değişkenler

Fonksiyonun **girişinde** canlı olan bir değişken, bir yolda tanımlanmadan okunuyor demektir. Parametreler `param` komutuyla girişte tanımlandığı için girişte hiçbir zaman canlı değil; girişte canlı bir yerel değişken ise ancak ilk değeri verilmeden kullanılabilir:

```cpp
/* ---- ilk degeri verilmemis degiskenler ---- */
void ilksiz_yaz(Fonksiyon &f) {                    /* girisde canli olan degisken: bir yolda ilk degersiz okunur */
    Canlilik c = canlilik(f);
    c.c.in[f.giris()->sira].her([&](int r) {
        if (f.yz[r].degisken)
            printf("%s: uyari: '%s' ilk deger verilmeden kullanilabilir\n", f.s->ad, f.yazmac_adi(r).c_str());
    });
}
```

```c
#include <stdio.h>
int isaret(int x) {
    int s;
    if (x > 0) s = 1;
    else if (x < 0) s = -1;
    return s;
}
int en_buyuk(int *a, int n) {
    int m;
    for (int i = 0; i < n; i++)
        if (i == 0 || a[i] > m) m = a[i];
    return m;
}
int main(void) {
    int a[3] = {4, 9, 2};
    printf("%d %d %d\n", isaret(5), isaret(-3), en_buyuk(a, 3));
    return 0;
}
```

```text
$ ./minic -analiz=ilksiz ornekler/f16/ilksiz.c
isaret: uyari: 's' ilk deger verilmeden kullanilabilir
en_buyuk: uyari: 'm' ilk deger verilmeden kullanilabilir
```

`isaret`'te gerçek bir hata var: `x == 0` iken `s` hiç atanmıyor. `en_buyuk`'taki uyarı ise yanlış alarm: `m`, `i == 0 || a[i] > m` ifadesinde yalnızca `i != 0` iken okunuyor ve o zamana kadar `i == 0` turunda atanmış oluyor. Canlılık bunu bilemez: hangi yolların gerçekten çalışabildiğini değil, CFG'deki **bütün** yolları düşünüyor. `i`'nin ilk turda 0 olduğu, `||`'nın sağ tarafına ilk turda hiç gidilmediği, bir değer bilgisi. Ders 14.11'deki Rice teoremi bu tür soruların genel olarak kararsız olduğunu söylüyordu; her statik analiz bir tarafa doğru yanılmak zorunda. Bu analiz "gereksiz uyar" tarafına yanılıyor; hiçbir gerçek hatayı kaçırmıyor (bütün yolları düşündüğü için).

Clang aynı iki durumu iki ayrı uyarıyla ayırıyor:

```text
$ clang -Wall -Wconditional-uninitialized -c ornekler/f16/ilksiz.c
ilksiz.c:5:14: warning: variable 's' is used uninitialized whenever 'if' condition is false [-Wsometimes-uninitialized]
ilksiz.c:3:10: note: initialize the variable 's' to silence this warning
ilksiz.c:11:30: warning: variable 'm' may be uninitialized when used here [-Wconditional-uninitialized]
ilksiz.c:9:10: note: initialize the variable 'm' to silence this warning
2 warnings generated.
```

`-Wsometimes-uninitialized` (`-Wall` ile açık) yalnızca kesin bir yol bulduğunda uyarıyor: "`if`'in koşulu yanlış olduğunda". `en_buyuk` için uyarı ancak `-Wconditional-uninitialized` ile geliyor ve `-Wall`'a dahil değil, çünkü yanlış alarm oranı yüksek. Clang'ın analizi bizimkinden daha zengin bir bilgiyle çalışıyor (her dalı hangi koşulun seçtiğini biliyor), ama aynı ikilemle karşı karşıya: ya bazı hataları kaçırmak ya bazı doğru programlarda uyarmak.

## 5. Canlılığın kullanıldığı yerler

Bu fazın geri kalanında canlılığa dört kez döneceğiz:

- **Budanmış SSA** (Ders 16.8): bir birleşme noktasında yalnızca orada canlı olan değişkenler için φ-fonksiyonu koymak.
- **Kopya birleştirme** (Ders 16.9): `x = y` kopyasını silmek için `x` ve `y`'nin hiçbir yerde aynı anda canlı olmadığını göstermek.
- **Ölü kod** (Ders 16.13): tanımladığı değer hiçbir yerde canlı olmayan bir komut gereksizdir. SSA'da bu "hiç kullanımı yok"a indirgeniyor.
- **Yazmaç ataması** (arka yüz): canlılık aralıkları ve girişim (interference) grafı.

---

## Alıştırmalar

**1** – `toplam`'da döngüden sonra `return s + n;` olsaydı IN ve OUT kümelerinden hangileri değişirdi?

**2** – use[B] tanımında "tanımlanmadan **önce** okunan" kısmı neden önemli? `x = x + 1` tek komutluk bir blokta `x` use'da mı, def'te mi, ikisinde mi?

**3** – `ilksiz` analizini `en_buyuk` için yanlış alarm vermeyecek şekilde düzeltmek isteyelim. Programı nasıl yazarsak analiz uyarmaz? Clang'ın `-Wconditional-uninitialized` uyarısı da kaybolur mu?

**4** – Komut düzeyinde canlılıkta "önce tanımladığını çıkar, sonra okuduklarını ekle" sırası neden önemli? `x = x + 1` için ters sırada ne olurdu?

<details>
<summary>Cevaplar</summary>

**1** – use[B3] = {s, n} olur. IN[B3] = {s, n}, OUT[B1] zaten {n, s, i} içeriyordu; başka hiçbir küme değişmez. `n` döngüden sonra da canlı kalır.

**2** – `x = x + 1`'de önce `x` okunuyor, sonra tanımlanıyor: `x` hem use'da hem def'te. Girişteki değeri okunduğu için girişte canlı; çıkıştaki değeri ise bu blokta yeni tanımlandığı için girişteki canlılığı çıkışınkinden bağımsız. "Önce" kısmı olmasaydı `y = 1; z = y` bloğunda `y` use'a girerdi ve girişte yanlışlıkla canlı görünürdü.

**3** – `int m = a[0];` ile ilk değeri ver ve döngüyü `i = 1`'den başlat (ya da koşulu `a[i] > m` yap). O zaman `m` her yolda okunmadan önce tanımlanır; girişte canlı değildir. Clang'ın uyarısı da kaybolur, çünkü bu kez CFG'de ilk değersiz bir yol hiç yok.

**4** – Geriye doğru gidiyoruz: komuttan **sonraki** kümeden komuttan **önceki** kümeyi hesaplıyoruz. `x = x + 1`'den önce `x` canlı olmalı (okunuyor). Önce tanımı çıkarıp sonra okumayı eklersek `x` önceki kümede kalır: doğru. Ters sırada önce `x`'i ekleyip sonra tanım yüzünden çıkarırdık ve `x`'in okunduğu halde canlı olmadığını söylerdik.

</details>

---

## Kaynaklar

- Aho, Lam, Sethi, Ullman, *Compilers*, 2. baskı, Bölüm 9.2.5 ("Live-Variable Analysis").
- Cooper ve Torczon, *Engineering a Compiler*, 3. baskı, Bölüm 8.6.1 ve 9.2.2.
- Andrew W. Appel, *Modern Compiler Implementation in C*, Bölüm 10 ("Liveness Analysis").
- Clang belgeleri, `-Wsometimes-uninitialized` ve `-Wconditional-uninitialized` uyarıları.

**Sıradaki ders:** Erişen tanımlar ve kullanılabilir ifadeler. İleri yönlü iki analiz; kullanım-tanım ve tanım-kullanım zincirleri.
