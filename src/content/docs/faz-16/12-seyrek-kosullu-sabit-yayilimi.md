---
title: "16.12 Seyrek koşullu sabit yayılımı (SCCP)"
description: "Sabit yayılımını bütün fonksiyona yaymak: her yazmacın değeri ÜST, bir sabit ya da ALT olan üç seviyeli bir kafeste; Wegman ve Zadeck'in algoritmasında iki iş listesi (CFG kenarları ve SSA kenarları), değerlerin yalnızca aşağı inmesi ve kenarların yalnızca çalışabilir olması; hiç çalışmayacak bir dalın değerini birleşmeye katmamanın kazandırdığı ve koşulsuz yayılımın bulamadığı sabitler; iyimser başlangıcın döngülerdeki etkisi; sabit dalların atlamaya, ulaşılamayan blokların silinmeye dönüşmesi."
---

Sabit yayılımı, sabit olduğu kanıtlanan değerleri kullanımlarına taşıyıp sabit katlamayla birleştiriyor: `x = 3; y = x + 1;` → `y = 4`. Ders 16.10'daki LVN bunu bir bloğun içinde yapıyordu. Bütün fonksiyonda yapmak için iki zorluk var: döngüler (bir değer bir sonraki turda değişebilir) ve dallar (bir yol hiç çalışmayabilir). Wegman ve Zadeck'in 1991'deki **seyrek koşullu sabit yayılımı** (sparse conditional constant propagation, SCCP) ikisini birlikte çözüyor ve SSA'nın neden bu kadar sevildiğinin en iyi örneklerinden biri.

---

## 1. Kafes

Her yazmacın değeri üç seviyeli bir kafeste:

```text
              ÜST            henüz bilinmiyor (iyimser: belki sabit)
   ... -2  -1  0  1  2 ...   kesin bu sabit
              ALT            sabit değil
```

Buluşma (iki yoldan gelen bilginin birleşmesi): ÜST ⊓ *c* = *c*, *c* ⊓ *c* = *c*, *c*₁ ⊓ *c*₂ = ALT (*c*₁ ≠ *c*₂), ALT ⊓ her şey = ALT. Yüksekliği 3: bir yazmacın değeri en fazla iki kez değişebilir (ÜST → sabit → ALT). Ders 16.4'teki sonlanma argümanı buradan geliyor.

Başlangıçta her değer ÜST. Bu **iyimser** bir başlangıç: "aksi kanıtlanana kadar sabit olabilir". Kötümser bir başlangıç (her şey ALT, sabit olduğu kanıtlanınca yükselt) döngülerde hiçbir şey bulamazdı: döngü başındaki `x = phi(1, x')`, `x'` henüz ALT iken ALT olurdu.

## 2. Algoritma

İki iş listesi var:

- **CFG listesi:** çalışabilir olduğu yeni anlaşılan kenarlar. Başta yalnızca girişe giden sanal kenar.
- **SSA listesi:** değeri yeni değişen yazmaçlar. Değişince onları kullanan komutlar yeniden değerlenir (SSA'da kullanımlar tanımdan doğrudan bulunuyor: "seyrek").

Bir komutun değerlenmesi:

- **φ:** yalnızca **çalışabilir** kenarlardan gelen işlenenler buluşturulur. Hiç çalışmayacak bir öncülün değeri hesaba katılmıyor: "koşullu".
- **Aritmetik:** bir işlenen ALT ise ALT, biri ÜST ise bekle (sonuç ÜST kalır), hepsi sabitse Ders 16.10'daki `katla` ile hesapla.
- **`param`, `yukle`, `cagir`:** ALT. Bellekteki değerler ve çağrıların sonuçları izlenmiyor.
- **`dal`:** koşul sabitse yalnızca o kenar, ALT ise iki kenar çalışabilir olur; ÜST ise hiçbiri (henüz).

```cpp
/* sccp.cpp: seyrek kosullu sabit yayilimi (Wegman ve Zadeck 1991; Ders 16.12).
   Her yazmacin degeri uc seviyeli bir kafeste: UST (henuz bilinmiyor) > sabit c > ALT (sabit degil).
   Degerler yalnizca asagi iner; kenarlar yalnizca "calisabilir" olur. Iki is listesi: CFG kenarlari
   ve SSA kenarlari (bir tanimdan kullanimlarina). */
#include <cstdio>
#include <map>
#include <set>
#include "gecis.h"
#include "opt.h"

enum class Seviye { ust, sabit, alt };
struct Deger { Seviye s = Seviye::ust; int64_t v = 0; };

static const char *deger_yaz(const Deger &d) {
    static char t[8][32]; static int i;
    char *s = t[i++ % 8];
    if (d.s == Seviye::ust) return "UST";
    if (d.s == Seviye::alt) return "ALT";
    snprintf(s, 32, "%lld", (long long)d.v);
    return s;
}
static Deger bulus(Deger a, Deger b) {          /* kafeste en buyuk alt sinir */
    if (a.s == Seviye::ust) return b;
    if (b.s == Seviye::ust) return a;
    if (a.s == Seviye::alt || b.s == Seviye::alt || a.v != b.v) return {Seviye::alt, 0};
    return a;
}

static int sccp_genel(Fonksiyon &f, bool kosullu) {
    if (!f.ssa) { fprintf(stderr, "sccp: once SSA gerekli\n"); return 0; }
    std::vector<Deger> d(f.yz.size());
    std::map<int, std::vector<std::pair<Blok *, int>>> kullanan;
    for (auto &b : f.bloklar)
        for (int j = 0; j < (int)b->k.size(); j++)
            for (int u : kullanimlar(b->k[j])) kullanan[u].push_back({b.get(), j});
    std::set<std::pair<Blok *, Blok *>> calisir;     /* calisabilir kenarlar */
    std::set<Blok *> ziyaret;
    std::vector<std::pair<Blok *, Blok *>> akis_listesi = {{nullptr, f.giris()}};
    std::vector<int> ssa_listesi;

    auto islenen = [&](const Isl &i) { return i.sabit() ? Deger{Seviye::sabit, i.s} : d[i.r]; };
    auto indir = [&](int r, Deger yeni) {           /* yalnizca asagi */
        if (yeni.s == d[r].s && yeni.v == d[r].v) return;
        if (gecis_izi) fprintf(stderr, "  %-8s %s -> %s\n", f.yazmac_adi(r).c_str(), deger_yaz(d[r]), deger_yaz(yeni));
        d[r] = yeni;
        ssa_listesi.push_back(r);
    };
    auto kenar = [&](Blok *a, Blok *b) { if (!calisir.count({a, b})) akis_listesi.push_back({a, b}); };
    auto degerlendir = [&](Blok *b, Komut &k) {
        if (k.op == Op::phi) {
            Deger x;
            for (size_t j = 0; j < k.a.size(); j++)
                if (!kosullu || calisir.count({k.b[j], b})) x = bulus(x, islenen(k.a[j]));
            indir(k.h, x);
        } else if (k.op == Op::dal) {
            Deger c = islenen(k.a[0]);
            if (!kosullu || c.s == Seviye::alt) { kenar(b, k.b[0]); kenar(b, k.b[1]); }
            else if (c.s == Seviye::sabit) kenar(b, c.v ? k.b[0] : k.b[1]);
        } else if (k.op == Op::atla) kenar(b, k.b[0]);
        else if (k.h >= 0) {
            if (k.op == Op::global) { indir(k.h, {Seviye::sabit, k.k}); return; }
            if (!katlanabilir_mi(k.op)) { indir(k.h, {Seviye::alt, 0}); return; }
            int64_t x[2]; bool ust = false, alt = false;
            for (size_t j = 0; j < k.a.size(); j++) {
                Deger v = islenen(k.a[j]);
                ust |= v.s == Seviye::ust; alt |= v.s == Seviye::alt; x[j] = v.v;
            }
            int64_t r;
            if (alt) indir(k.h, {Seviye::alt, 0});
            else if (ust) return;                    /* bir islenen bilinmiyor: bekle */
            else if (katla(k, x, r)) indir(k.h, {Seviye::sabit, r});
            else indir(k.h, {Seviye::alt, 0});       /* sifira bolme: sabit degil */
        }
    };

    if (!kosullu)                                    /* kosulsuz: butun bloklar ve kenarlar bastan calisabilir */
        for (auto &b : f.bloklar) {
            for (Blok *s : b->son) calisir.insert({b.get(), s});
            akis_listesi.push_back({nullptr, b.get()});
        }
    while (!akis_listesi.empty() || !ssa_listesi.empty()) {
        while (!akis_listesi.empty()) {
            auto [a, b] = akis_listesi.back(); akis_listesi.pop_back();
            if (a && calisir.count({a, b}) && kosullu) continue;
            if (a) calisir.insert({a, b});
            bool ilk = ziyaret.insert(b).second;
            for (auto &k : b->k) {
                if (k.op == Op::phi) degerlendir(b, k);
                else if (ilk) degerlendir(b, k);
            }
        }
        while (!ssa_listesi.empty()) {
            int r = ssa_listesi.back(); ssa_listesi.pop_back();
            for (auto [b, j] : kullanan[r]) if (ziyaret.count(b)) degerlendir(b, b->k[j]);
        }
    }

    /* yeniden yazma: sabitleri kullanimlara koy, sabit dallari atlamaya cevir */
    int n = 0;
    for (auto &b : f.bloklar) {
        if (!ziyaret.count(b.get())) continue;
        for (auto &k : b->k) {
            for (auto &i : k.a) if (!i.sabit() && d[i.r].s == Seviye::sabit) i = Isl::S(d[i.r].v);
            if (k.h >= 0 && d[k.h].s == Seviye::sabit && k.op != Op::kopya && !yan_etkili_mi(k.op)) {
                k.op = Op::kopya; k.a = {Isl::S(d[k.h].v)}; k.b.clear();
                n++;
            }
        }
        Komut &s = b->sonlandirici();
        if (s.op == Op::dal && s.a[0].sabit()) {
            Blok *giden = s.a[0].s ? s.b[0] : s.b[1], *gitmeyen = s.a[0].s ? s.b[1] : s.b[0];
            phi_kenar_sil(gitmeyen, b.get());
            s.op = Op::atla; s.a.clear(); s.b = {giden};
            n++;
        }
    }
    phileri_basa_al(f);
    kenarlari_yenile(f);
    int silinen = ulasilmazlari_sil(f);
    if (gecis_izi) fprintf(stderr, "  %s: %d sabit/dal, %d blok silindi\n", f.s->ad, n, silinen);
    return n + silinen;
}

int sccp(Fonksiyon &f) { return sccp_genel(f, true); }
int sabit_yay_kosulsuz(Fonksiyon &f) { return sccp_genel(f, false); }
```

Değerler yalnızca aşağı iniyor (`indir`), kenarlar yalnızca çalışabilir oluyor; her komut en fazla birkaç kez değerleniyor ve algoritma doğrusal zamanda bitiyor. Bittiğinde sabit olan her yazmacın kullanımlarına sabit yazılıyor, sabit koşullu `dal`'lar `atla`'ya dönüyor (bırakılan ardılın φ'lerinden bu bloğun girişi siliniyor), hiç ziyaret edilmeyen bloklar siliniyor.

## 3. Koşullu olmanın farkı

```c
#include <stdio.h>
int f(int n) {
    int x = 1, y = 7;
    while (n > 0) {
        if (x != 1) y = y + 1;
        x = 2 - x * x;
        n = n - 1;
    }
    return x + y;
}
int main(void) { printf("%d %d\n", f(0), f(5)); return 0; }
```

`x` her turda `2 - x * x`, yani 2 − 1 = 1: hep 1. `x != 1` hiç doğru olmuyor, `y = y + 1` hiç çalışmıyor; `f` her zaman 8 döndürüyor. SSA'da:

```text
$ ./minic -p=ssa,kopya -f=f ornekler/f16/sccp.c
fonk f(n)
B0:
    n.1 = param 0
    atla B1
B1:                                ; onculler: B0 B4
    y.2 = phi [7, B0], [y.4, B4]
    x.2 = phi [1, B0], [x.3, B4]
    n.2 = phi [n.1, B0], [n.3, B4]
    t1 = buyuk.i32 n.2, 0
    dal t1, B2, B5
B2:                                ; onculler: B1
    t2 = esitd.i32 x.2, 1
    dal t2, B3, B4
B3:                                ; onculler: B2
    y.3 = topla.i32 y.2, 1
    atla B4
B4:                                ; onculler: B2 B3
    y.4 = phi [y.2, B2], [y.3, B3]
    t4 = carp.i32 x.2, x.2
    x.3 = cikar.i32 2, t4
    n.3 = cikar.i32 n.2, 1
    atla B1
B5:                                ; onculler: B1
    t7 = topla.i32 x.2, y.2
    don t7
```

**Koşulsuz** yayılım (bütün kenarlar baştan çalışabilir; `-p=sabit-yay`) `x`'in 1 olduğunu buluyor: `x.2 = phi(1, x.3)`, iyimser başlangıçla `x.3` ÜST iken `x.2 = 1`, sonra `t4 = 1`, `x.3 = 1`, `phi(1, 1) = 1`. Ama `y`'yi bulamıyor: B3'ü çalışabilir saydığı için `y.3 = y.2 + 1 = 8` ve `y.4 = phi(7, 8)` = ALT.

```text
$ ./minic -p=ssa,kopya,sabit-yay,dce -f=f ornekler/f16/sccp.c
fonk f(n)
B0:
    n.1 = param 0
    atla B1
B1:                                ; onculler: B0 B4
    y.2 = phi [7, B0], [y.4, B4]
    n.2 = phi [n.1, B0], [n.3, B4]
    t1 = buyuk.i32 n.2, 0
    dal t1, B2, B5
B2:                                ; onculler: B1
    atla B4
B4:                                ; onculler: B2
    y.4 = phi [y.2, B2]
    n.3 = cikar.i32 n.2, 1
    atla B1
B5:                                ; onculler: B1
    t7 = topla.i32 1, y.2
    don t7
```

`t2 = x.2 != 1`'in 0 olduğu bulunup dal atlamaya çevrildi ve B3 silindi, ama iş işten geçmiş: `y.2`'nin değerlendirmesi B3'ün katkısıyla yapılmıştı. Kalan IR'da `y.4 = phi [y.2, B2]` ve `y.2 = phi [7, B0], [y.4, B4]` döngüsü duruyor.

**SCCP** ise B3'e giden kenarı hiç çalışabilir yapmıyor, çünkü `t2` 0 olduğu için `dal t2, B3, B4` yalnızca B4'e gidiyor. `y.4 = phi [y.2, B2], [y.3, B3]` buluşmasında B3 kenarı çalışmadığı için `y.3` hiç katılmıyor: `y.4 = y.2 = 7`.

```text
$ ./minic -iz -p=ssa,kopya,sccp -f=f ornekler/f16/sccp.c
[kopya: 2 degisiklik]
  n.1      UST -> ALT
  y.2      UST -> 7
  x.2      UST -> 1
  n.2      UST -> ALT
  t1       UST -> ALT
  t7       UST -> 8
  t2       UST -> 0
  y.4      UST -> 7
  t4       UST -> 1
  x.3      UST -> 1
  n.3      UST -> ALT
  f: 8 sabit/dal, 1 blok silindi
```

İz, her yazmacın kafesteki inişini gösteriyor. `y.3` hiç listede yok: B3 hiç ziyaret edilmedi. `t7 = x.2 + y.2` 8 bulundu: fonksiyonun sonucu derleme zamanında belli.

```text
$ ./minic -p=ssa,kopya,sccp,dce -f=f ornekler/f16/sccp.c
fonk f(n)
B0:
    n.1 = param 0
    atla B1
B1:                                ; onculler: B0 B4
    n.2 = phi [n.1, B0], [n.3, B4]
    t1 = buyuk.i32 n.2, 0
    dal t1, B2, B5
B2:                                ; onculler: B1
    atla B4
B4:                                ; onculler: B2
    n.3 = cikar.i32 n.2, 1
    atla B1
B5:                                ; onculler: B1
    don 8
```

Döngü hâlâ duruyor: `n` sabit değil ve döngü `n` kez dönüyor, sonuç ise döngüden bağımsız 8. Bu artık ölü bir döngü; Ders 16.13'teki agresif ölü kod eliminasyonu onu tamamen siliyor ve fonksiyon tek komuta iniyor:

```text
$ ./minic -p=ssa,kopya,sccp,adce,cfg-sade -f=f ornekler/f16/sccp.c
fonk f(n)
B0:
    don 8
```

Neden SCCP iki ayrı geçişten (önce sabit yayılımı, sonra ulaşılamayan kodu silme, tekrar) daha güçlü? Çünkü iki bilgi birbirine bağlı: `x`'in sabit olduğunu bilmek bir dalın hiç çalışmayacağını gösteriyor, bir dalın hiç çalışmayacağını bilmek `y`'nin sabit olduğunu. Ayrı geçişler bunu ancak sırayla, birkaç turda ve her zaman değil bulabiliyor; buradaki gibi bir döngü içindeki karşılıklı bağımlılığı ise hiç bulamıyor, çünkü her biri ötekinin sonucunu beklerken ALT'a düşüyor. Wegman ve Zadeck bunu "birlikte çözülen iki problem birbirinden ayrı çözülen iki problemden daha fazla bilgi verir" diye özetliyor.

## 4. Sınırlar

- **Bellek ve çağrılar.** `yukle` ve `cagir` her zaman ALT. `int a[1] = {5}; return a[0] + 1;` SCCP için sabit değil; Ders 16.10'daki LVN'nin saklamadan yüklemeye iletimi bunu yakalıyor, ya da Ders 16.20'deki takma ad analizi bellek konumlarını izleyebiliyor. LLVM'in SCCP'si global sabitleri ve fonksiyon argümanlarını da izleyen prosedürler arası bir sürüme (IPSCCP) sahip.
- **Aralıklar.** "Sabit" yerine "0 ile 100 arasında" bilgisi daha fazla dal katlayabilir (`if (i < 1000)` döngü içinde hep doğru). Bu, kafesi aralıklarla değiştirmek demek; yüksekliği artık sonsuz ve sonlanma için "widening" gerekiyor. Faz 17'deki soyut yorumlama (Cousot) bu genellemenin kuramı.

## 5. Sınama

```text
$ EK_KIPLER="ssa,sccp,dce ssa,sabit-yay,dce ssa,sccp,adce,cfg-sade,cikis" ./test.sh
8 test gecti, 0 test kaldi
$ python3 fuzz.py 100 dalli "-calistir -p=ssa,sccp,adce,cfg-sade,cikis"
100 rastgele program, 0 fark
```

---

## Alıştırmalar

**1** – `int f(int c) { int a, b; if (c) { a = 1; b = 2; } else { a = 2; b = 1; } return a + b; }` için SCCP sonucu ne olur? Ders 16.4'teki MOP/MFP farkıyla ilişkilendir.

**2** – `sccp.c`'de `x = 2 - x * x` yerine `x = 3 - x` yazsaydık (`x` 1, 2, 1, 2... diye değişir) SCCP ne bulurdu?

**3** – SCCP'yi kötümser başlatsaydık (her değer ALT'tan başlayıp yukarı çıksın) `sccp.c`'de ne bulunurdu?

**4** – SCCP'nin sonunda bir yazmaç ÜST kalabilir mi? Kalırsa ne anlama gelir?

<details>
<summary>Cevaplar</summary>

**1** – İki dal da çalışabilir (`c` bir parametre: ALT). Birleşme bloğunda `a = phi(1, 2) = ALT`, `b = phi(2, 1) = ALT`, `a + b` ALT. Her yolda sonuç 3 olsa da SCCP bulamıyor: MFP, MOP'tan zayıf, çünkü toplama buluşmaya dağılmıyor. Bunu bulmak için iki φ'nin ilişkisini birlikte izleyen yola duyarlı bir analiz ya da birleşme bloğunu iki kola çoğaltıp her kolda ayrı katlayan bir dönüşüm gerekir.

**2** – `x.2 = phi(1, x.3)`: önce 1, `x.3 = 3 − 1 = 2`, sonra `phi(1, 2) = ALT`. `x != 1` artık ALT, iki dal da çalışabilir, `y` da ALT. Fonksiyonun sonucu turlara bağlı; doğru olarak hiçbir şey bulunmuyor.

**3** – Döngü başındaki `x.2 = phi(1, x.3)`, `x.3` ALT'tan başladığı için ALT olur ve hiç yükselemez; `x`, `t2`, `y` hepsi ALT kalır. Kötümser başlangıç döngülerde neredeyse hiçbir şey bulmaz; iyimserlik bu yüzden şart.

**4** – Evet: ÜST kalan bir yazmaç ya hiç ziyaret edilmeyen (ulaşılamayan) bir blokta tanımlıdır ya da yalnızca ÜST kalan değerlerden hesaplanıyordur (örneğin tanımsız bir değişkenden). Böyle bir değer hiçbir çalışabilir yolda kullanılmıyor demektir; programın davranışını etkilemeden herhangi bir sabitle değiştirilebilir. LLVM bunu `undef`/`poison` kavramlarıyla ele alıyor.

</details>

---

## Kaynaklar

- Mark N. Wegman ve F. Kenneth Zadeck, "Constant Propagation with Conditional Branches", *ACM TOPLAS* 13(2), 1991.
- Cooper ve Torczon, *Engineering a Compiler*, 3. baskı, Bölüm 10.7.1 ("Sparse Conditional Constant Propagation").
- Rastello ve Bouchez Tichadou (ed.), *SSA-based Compiler Design*, Bölüm 8.
- LLVM belgeleri, `sccp` ve `ipsccp` geçişleri.

**Sıradaki ders:** Ölü kod eliminasyonu. Kullanılmayan tanımları silmek, kontrol bağımlılığıyla agresif ölü kod eliminasyonu, ulaşılamayan blokları ve CFG'yi sadeleştirmek.
