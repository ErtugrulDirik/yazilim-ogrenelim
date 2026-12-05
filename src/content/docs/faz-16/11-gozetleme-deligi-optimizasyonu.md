---
title: "16.11 Gözetleme deliği optimizasyonu (peephole)"
description: "Küçük bir pencereden ardışık komutlara bakıp bilinen kalıpları daha ucuz eşdeğerleriyle değiştirmek: çarpma yerine kaydırma, işaretsiz bölme ve kalan yerine kaydırma ve maske, işaretli 2'nin kuvvetine bölmede negatif sayıların düzeltilmesi, sabite bölmenin sihirli sayıyla çarpma ve kaydırmaya çevrilmesi ve formülün hem ispatı hem bütün 2³² değer üzerinde denenmesi; Clang'ın AArch64 için ürettiği kodla karşılaştırma; saklamadan sonra yükleme ve atlamaya atlama kalıpları."
---

Ders 16.10'un optimizasyonları programın **anlamına** bakıyordu: bu değer zaten biliniyor mu? Gözetleme deliği (peephole) optimizasyonu ise **biçimine** bakıyor: bu komutlar bilinen pahalı bir kalıp mı, daha ucuz bir eşdeğeri var mı? William McKeeman 1965'te bu fikri derleyicinin ürettiği koda küçük bir "pencereden" bakıp kalıpları değiştiren bir geçiş olarak tarif etti. Kuralların çoğu Ders 5'te elle yaptığımız bit hileleri; burada onları derleyicinin kendiliğinden uyguladığı kurallara çeviriyoruz.

---

## 1. Kurallar

```cpp
/* gozetleme.cpp: gozetleme deligi (peephole) optimizasyonu (Ders 16.11). Komutlara kucuk bir
   pencereden bakar ve bilinen kaliplari daha ucuz esdegerleriyle degistirir. Kurallarin cogu
   Ders 5'teki bit hileleri: carpma yerine kaydirma, bolme yerine carpma ve kaydirma. */
#include <cstdio>
#include "gecis.h"
#include "opt.h"

static int iki_kuvveti(int64_t v) {             /* v = 2^k ise k, degilse -1 */
    if (v <= 0 || (v & (v - 1))) return -1;
    return __builtin_ctzll((uint64_t)v);
}
static int genislik(IT t) { return t == IT::i8 ? 8 : t == IT::i32 || t == IT::u32 ? 32 : 64; }

/* ---- komutu bir dizi komutla degistirmek icin kucuk bir yardimci ---- */
struct Yazici {
    Fonksiyon &f;
    std::vector<Komut> &cikti;
    Isl yap(Op op, IT tip, Isl a, Isl b, int h = -1) {
        Komut k(op); k.tip = tip; k.a = {a, b};
        k.h = h >= 0 ? h : f.yeni_yazmac("g" + std::to_string(f.yz.size()), tip);
        cikti.push_back(k);
        return Isl::Y(k.h);
    }
};

/* x / d ve x % d (d sabit) icin uretilecek kod; false: kural uygulanmiyor */
static bool bolme(Fonksiyon &f, const Komut &k, std::vector<Komut> &cikti) {
    if ((k.op != Op::bol && k.op != Op::mod) || !k.a[1].sabit() || k.a[0].sabit()) return false;
    int64_t d = k.a[1].s;
    int p = iki_kuvveti(d);
    Yazici y{f, cikti};
    Isl x = k.a[0];
    if (k.tip == IT::u32 || k.tip == IT::ptr) {  /* isaretsiz: dogrudan kaydirma ve maske */
        if (p < 0) return false;
        if (k.op == Op::bol) y.yap(Op::saga, k.tip, x, Isl::S(p), k.h);
        else y.yap(Op::ve, k.tip, x, Isl::S(d - 1), k.h);
        return true;
    }
    if (k.tip != IT::i32 && k.tip != IT::i64) return false;
    int W = genislik(k.tip);
    if (p >= 1) {                                 /* isaretli 2^p: negatifler sifira dogru yuvarlanmali */
        Isl isaret = y.yap(Op::saga, k.tip, x, Isl::S(W - 1));          /* 0 ya da -1 */
        Isl duzelt = y.yap(Op::ve, k.tip, isaret, Isl::S(d - 1));        /* 0 ya da 2^p - 1 */
        Isl t = y.yap(Op::topla, k.tip, x, duzelt);
        if (k.op == Op::bol) y.yap(Op::saga, k.tip, t, Isl::S(p), k.h);
        else y.yap(Op::cikar, k.tip, x, y.yap(Op::ve, k.tip, t, Isl::S(-d)), k.h);
        return true;
    }
    if (k.tip != IT::i32 || d < 3) return false;  /* sihirli sayi: yalnizca 32 bit (64 bitlik carpim sigsin) */
    int l = 0;
    while (((int64_t)1 << l) < d) l++;
    int N = 31 + l;
    int64_t M = (int64_t)(((__int128)1 << N) / d) + 1;
    Isl t1 = y.yap(Op::carp, IT::i64, x, Isl::S(M));     /* i32 deger, i64 olarak da gecerli */
    Isl t2 = y.yap(Op::saga, IT::i64, t1, Isl::S(N));
    Isl negatif = y.yap(Op::kucuk, IT::i32, x, Isl::S(0));
    if (k.op == Op::bol) y.yap(Op::topla, IT::i32, t2, negatif, k.h);
    else {
        Isl q = y.yap(Op::topla, IT::i32, t2, negatif);
        y.yap(Op::cikar, IT::i32, x, y.yap(Op::carp, IT::i32, q, Isl::S(d)), k.h);
    }
    return true;
}

int gozetleme(Fonksiyon &f) {
    int n = 0;
    bool cfg_degisti = false;
    for (auto &b : f.bloklar) {
        std::vector<Komut> cikti;
        for (size_t j = 0; j < b->k.size(); j++) {
            Komut k = b->k[j];
            std::string once = gecis_izi ? komut_yaz(f, k) : "";
            size_t bas = cikti.size();
            const char *kural = nullptr;
            int p;
            /* 1. carpma: x * 2^p -> x << p */
            if (k.op == Op::carp && k.a[1].sabit() && (p = iki_kuvveti(k.a[1].s)) >= 1) {
                k.op = Op::sola; k.a[1] = Isl::S(p);
                cikti.push_back(k); kural = "x * 2^p -> x << p";
            }
            /* 2. sabite bolme */
            else if (bolme(f, k, cikti)) kural = k.op == Op::bol ? "x / c -> kaydirma, carpma" : "x % c -> kaydirma, carpma";
            /* 3. pencere: sakla [a], v ardindan yukle [a] -> v */
            else if (k.op == Op::yukle && !cikti.empty() && cikti.back().op == Op::sakla &&
                     cikti.back().a[0] == k.a[0] && cikti.back().tip == k.tip) {
                Komut c(Op::kopya); c.h = k.h; c.a = {cikti.back().a[1]};
                cikti.push_back(c); kural = "sakla [a], v; yukle [a] -> v";
            }
            /* 4. atlamaya atlama: hedef blok yalnizca baska bir yere atliyorsa dogrudan oraya */
            else if (k.op == Op::atla || k.op == Op::dal) {
                for (auto &h : k.b) {
                    Blok *t = h;
                    if (t->k.size() == 1 && t->k[0].op == Op::atla && t != b.get() && t->k[0].b[0] != t &&
                        t->k[0].b[0]->k[0].op != Op::phi && (t->k[0].b[0] != h)) {
                        h = t->k[0].b[0];
                        kural = "atla B -> B: atla C  =>  atla C";
                        cfg_degisti = true;
                    }
                }
                if (k.op == Op::dal && k.b[0] == k.b[1]) { k.op = Op::atla; k.a.clear(); k.b.pop_back(); }
                cikti.push_back(k);
            } else cikti.push_back(k);
            if (!kural) continue;
            n++;
            if (gecis_izi) {
                fprintf(stderr, "  %-30s %s\n", kural, once.c_str());
                for (size_t i = bas; i < cikti.size(); i++) fprintf(stderr, "  %-30s   => %s\n", "", komut_yaz(f, cikti[i]).c_str());
            }
        }
        b->k = cikti;
    }
    if (cfg_degisti) { kenarlari_yenile(f); ulasilmazlari_sil(f); }
    return n;
}
```

Geçiş her bloğu baştan sona dolaşıp yeni bir komut listesi kuruyor; bir kural bir komutu sıfır ya da daha fazla komutla değiştirebiliyor. Kurallar:

1. **Çarpma → kaydırma.** `x * 2^p` → `x << p`. Her tamsayı tipinde doğru: sola kaydırma 2'nin kuvvetiyle çarpmanın tanımı ve iki işlem de aynı biçimde taşıyor (sarıyor).
2. **İşaretsiz bölme ve kalan.** `x / 2^p` → `x >> p`, `x % 2^p` → `x & (2^p − 1)`. `u32` ve `ptr` için.
3. **İşaretli bölme ve kalan, 2'nin kuvveti.** C'de bölme sıfıra doğru yuvarlar: −9 / 8 = −1. Aritmetik sağa kaydırma ise aşağı yuvarlar: −9 >> 3 = −2. Düzeltme: negatif sayılara kaydırmadan önce 2^p − 1 eklemek. "Negatifse 2^p − 1, değilse 0" değeri dallanmadan hesaplanıyor: `x >> 31` işaret bitini her bite yayar (0 ya da −1), `& (2^p − 1)` onu düzeltme miktarına çevirir. Ders 5'teki dallanmasız mutlak değer hilesiyle aynı fikir.
4. **İşaretli bölme ve kalan, başka sabitler.** Sihirli sayı (Bölüm 2).
5. **Pencere: saklamadan sonra yükleme.** `sakla [a], v` hemen ardından `yukle [a]` → `v`. Ders 16.10'daki LVN bunu daha genel yapıyor; klasik gözetleme deliği yalnızca ardışık iki komuta bakar.
6. **Atlamaya atlama.** Hedef blok yalnızca bir `atla C` içeriyorsa doğrudan `C`'ye atla. Hedefte φ varsa kural uygulanmıyor: `C`'nin φ'leri `B`'den gelen değeri bekliyor.

## 2. Sabite bölme

Tamsayı bölmesi işlemcilerin en yavaş işlemlerinden biri: güncel çekirdeklerde bir bölme, bir çarpmanın birkaç katı gecikmeye sahip ve çoğu zaman ardışık düzene (pipeline) tam olarak girmiyor. Bölen bir sabitse bölme bir çarpma ve kaydırmaya çevrilebilir: Granlund ve Montgomery (1994).

Fikir: *x* / *d* ≈ *x* · (2^*N* / *d*) / 2^*N*. *M* = ⌊2^*N* / *d*⌋ + 1 sabitini derleme zamanında hesaplarsak, bölme bir çarpmaya ve *N* bitlik bir sağa kaydırmaya dönüşür. Kaydırma aşağı yuvarlar; negatif *x* için sonuca 1 eklemek sıfıra doğru yuvarlamayı sağlar.

**Neden doğru.** *l* = ⌈log₂ *d*⌉ ve *N* = 31 + *l* seçelim. *M* · *d* = 2^*N* + *e* yazalım; *M*'nin tanımından 0 < *e* ≤ *d*, ve *d* 2'nin kuvveti olmadığı için *e* < *d*. O zaman

$$\frac{x M}{2^N} = \frac{x}{d} + \frac{x e}{d \, 2^N}.$$

0 ≤ *x* < 2³¹ için hata terimi 0 ile 2³¹ · *e* / (*d* · 2^*N*) < 2³¹⁻ᴺ = 2⁻ˡ ≤ 1/*d* arasında. *x*/*d*'nin kesirli kısmı en fazla (*d* − 1)/*d* olduğu için, 1/*d*'den küçük bir hata ekleyince bir sonraki tamsayıya ulaşılmıyor: ⌊*x M* / 2^*N*⌋ = ⌊*x* / *d*⌋. Negatif *x* için hata terimi negatif ve mutlak değeri yine 1/*d*'den küçük; ⌊·⌋ bir aşağı, +1 sıfıra doğru yuvarlamaya geri getiriyor (*x*, *d*'ye tam bölünüyorsa hata terimi sonucu bir alttaki tamsayıya düşürür ve +1 onu düzeltir). *M* < 2³² olduğu için *x* · *M* 64 bite sığıyor; IR'da `int` değerleri zaten işaret genişletilmiş 64 bit tutulduğu için (Ders 16.2) çarpma doğrudan `carp.i64` olabiliyor.

**Deneyerek doğrulama.** Bir ispat güzel, ama derleyici kurallarında ispatın atladığı bir uç durumu kaçırmak çok kolay (−2³¹ gibi). 32 bit küçük bir uzay: her bölen için bütün 2³² değeri denemek mümkün.

```c
/* sihirli.c: x / d'yi carpma ve kaydirmayla hesaplayan formulu butun 32 bitlik x'ler icin dener. */
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

/* l = ceil(log2 d), N = 31 + l, M = floor(2^N / d) + 1 (M < 2^32 oldugu icin x * M 64 bite sigar) */
static void sihirli(int32_t d, int64_t *M, int *N) {
    int l = 0;
    while (((int64_t)1 << l) < d) l++;
    *N = 31 + l;
    *M = (int64_t)(((__int128)1 << *N) / d) + 1;
}

int main(int argc, char **argv) {
    for (int j = 1; j < argc; j++) {
        int32_t d = (int32_t)strtol(argv[j], NULL, 10);
        int64_t M; int N;
        sihirli(d, &M, &N);
        long long hata = 0;
        for (int64_t x = INT32_MIN; x <= INT32_MAX; x++) {
            int64_t q = ((x * M) >> N) + (x < 0);      /* derleyicinin urettigi kod */
            hata += q != (int32_t)x / d;
        }
        printf("d = %-10d M = %-11lld N = %d   hatali x sayisi: %lld\n", d, (long long)M, N, hata);
    }
    return 0;
}
```

```text
$ clang -O2 -o sihirli sihirli.c && ./sihirli 3 7 10 641 2147483647
d = 3          M = 2863311531  N = 33   hatali x sayisi: 0
d = 7          M = 2454267027  N = 34   hatali x sayisi: 0
d = 10         M = 3435973837  N = 35   hatali x sayisi: 0
d = 641        M = 3430613504  N = 41   hatali x sayisi: 0
d = 2147483647 M = 2147483650  N = 62   hatali x sayisi: 0
```

Beş bölen × 4.294.967.296 değer, hiç hata yok. 2147483647 (2³¹ − 1) en zor durum: *N* = 62, çarpım 63 bite kadar çıkıyor.

## 3. Çıktı

```c
#include <stdio.h>
int bol7(int x) { return x / 7; }
int kalan10(int x) { return x % 10; }
int bol8(int x) { return x / 8; }
unsigned ubol8(unsigned x) { return x / 8 + x % 8; }
long carp8(long x) { return x * 8; }
int main(void) {
    int t = 0;
    for (int x = -1000; x <= 1000; x++) t += bol7(x) + kalan10(x) + bol8(x) + (int)ubol8((unsigned)x) + (int)carp8(x);
    printf("%d %d %d %d\n", t, bol7(-2147483647 - 1), kalan10(-2147483647 - 1), bol8(-9));
    return 0;
}
```

```text
$ ./minic -iz -p=gozetleme ornekler/f16/bolme.c
  x / c -> kaydirma, carpma      t1 = bol.i32 x, 7
                                   => g2 = carp.i64 x, 2454267027
                                   => g3 = saga.i64 g2, 34
                                   => g4 = kucuk.i32 x, 0
                                   => t1 = topla.i32 g3, g4
  x % c -> kaydirma, carpma      t1 = mod.i32 x, 10
                                   => g2 = carp.i64 x, 3435973837
                                   => g3 = saga.i64 g2, 35
                                   => g4 = kucuk.i32 x, 0
                                   => g5 = topla.i32 g3, g4
                                   => g6 = carp.i32 g5, 10
                                   => t1 = cikar.i32 x, g6
  x / c -> kaydirma, carpma      t1 = bol.i32 x, 8
                                   => g2 = saga.i32 x, 31
                                   => g3 = ve.i32 g2, 7
                                   => g4 = topla.i32 x, g3
                                   => t1 = saga.i32 g4, 3
  x / c -> kaydirma, carpma      t1 = bol.u32 x, 8
                                   => t1 = saga.u32 x, 3
  x % c -> kaydirma, carpma      t2 = mod.u32 x, 8
                                   => t2 = ve.u32 x, 7
  x * 2^p -> x << p              t1 = carp.i64 x, 8
                                   => t1 = sola.i64 x, 3
[gozetleme: 6 degisiklik]
```

`x / 7` dört komuta dönüştü: `carp.i64 x, 2454267027`, `saga.i64 ..., 34`, `kucuk.i32 x, 0` ve `topla`. `x % 10` iki komut daha: bölümü 10'la çarpıp `x`'ten çıkarmak. Komut sayısı arttı, ama her biri bir bölmeden çok daha ucuz.

Sonuçlar, 2001 farklı `x` ve uç değerlerde Clang'la aynı:

```text
$ clang -o bolme ornekler/f16/bolme.c && ./bolme
6125 -306783378 -8 -1
$ ./minic -calistir -p=gozetleme ornekler/f16/bolme.c
6125 -306783378 -8 -1
```

## 4. Clang ne yapıyor

```c
int bol7(int x) { return x / 7; }
int bol8(int x) { return x / 8; }
unsigned ubol7(unsigned x) { return x / 7; }
```

```text
$ clang -O2 -S -o - bolme_asm.c          (AArch64)
_bol7:                                  ; @bol7
	mov	w8, #9363                       ; =0x2493
	movk	w8, #37449, lsl #16
	smull	x8, w0, w8
	add	x8, x0, x8, lsr #32
	asr	w9, w8, #2
	add	w0, w9, w8, lsr #31
	ret
_bol8:                                  ; @bol8
	add	w8, w0, #7
	cmp	w0, #0
	csel	w8, w8, w0, mi
	asr	w0, w8, #3
	ret
_ubol7:                                 ; @ubol7
	mov	w8, w0
	mov	x9, #2684354560                 ; =0xa0000000
	movk	x9, #18724, lsl #32
	movk	x9, #9362, lsl #48
	umulh	x0, x8, x9
	ret
```

- **`bol7`.** Sihirli sayı `#37449 << 16 | #9363` = 0x92492493 = 2.454.267.027: bizim *M*'mizin **aynısı**. `smull` 32×32 → 64 bitlik işaretli çarpma. *M* 2³¹'den büyük olduğu için 32 bitlik işaretli bir sayı olarak negatif görünüyor; Clang bunu `add x8, x0, x8, lsr #32` ile (çarpımın üst yarısına *x*'i ekleyerek) düzeltiyor. Sonra 2 bit kaydırma (toplam 32 + 2 = 34, bizim *N*'imiz) ve `add w0, w9, w8, lsr #31`: negatifse işaret bitini, yani 1'i eklemek. Aynı formül, makinenin 32 bitlik çarpmasına uyarlanmış hali.
- **`bol8`.** Bizim dört komutluk düzeltmemiz yerine `cmp` ve `csel` (koşullu seçme): negatifse `x + 7`, değilse `x`, sonra `asr`. Hedef makinenin dallanmasız seçme komutu varsa bit hilesinden daha kısa.
- **`ubol7`.** İşaretsiz bölmede 64 bitlik bir sihirli sayı ve `umulh` (64×64 çarpımın üst 64 biti): tek bir çarpma. Bizim IR'ımızda "üst yarı" işlemi olmadığı için işaretsiz sabite bölmeyi yapmıyoruz; `umulh` gibi bir komut ekleyen bir arka yüz bunu kolayca yapabilir.

Ders çıkarılacak nokta: gözetleme deliği kuralları **hedefe bağlı**. Hangi kalıbın daha ucuz olduğunu makinenin komut kümesi ve gecikmeleri belirliyor. LLVM bu yüzden aynı kuralları iki yerde uyguluyor: hedeften bağımsız olanları IR'da (InstCombine), hedefe bağlı olanları seçilmiş makine komutları üzerinde (DAGCombiner ve "peephole-opt" geçişi).

## 5. Sınama

```text
$ EK_KIPLER="gozetleme ssa,lvn,cebir,gozetleme,kopya,cikis" ./test.sh
8 test gecti, 0 test kaldi
$ python3 fuzz.py 100 dalli "-calistir -p=gozetleme"
100 rastgele program, 0 fark
```

Rastgele programlar sabite bölmeyi özellikle iyi sınıyor: Faz 15'teki üreteç bölenleri `(ifade | 1)` biçiminde yazıyor ve ifade sabitse ön yüz onu katlıyor; `x / 100001`, `x % 65535` gibi bölmeler bu yüzden sık çıkıyor.

---

## Alıştırmalar

**1** – `x * 6`'yı iki kaydırma ve bir toplamaya çeviren bir kural yaz (`(x << 2) + (x << 1)`). Bu kural her sabit için genelleşir mi? Ne zaman çarpmadan daha pahalı olur?

**2** – İşaretli `x % 8`'in sonucu −9 için ne olmalı? Bölüm 1'deki kural 4 komutla bunu doğru hesaplıyor mu? Elle izle.

**3** – `sihirli.c`'de *N* = 31 + *l* yerine *N* = 30 + *l* seçsek ne olur? Programı değiştirip *d* = 7 ile dene.

**4** – Atlamaya atlama kuralı hedefte φ varken neden uygulanmıyor? φ'yi güncelleyerek uygulamak mümkün mü?

<details>
<summary>Cevaplar</summary>

**1** – Her sabit, ikili gösterimindeki 1 bitleri kadar kaydırma ve toplamaya açılabilir (ya da `x * 7 = (x << 3) − x` gibi çıkarmalarla daha kısa). Çok sayıda 1 biti olan sabitlerde komut sayısı 3 gecikmeli tek bir çarpmayı geçer. Derleyiciler bu yüzden yalnızca 2–3 komutluk açılımları seçer.

**2** – C'de −9 % 8 = −1 (bölüm −1, −1 · 8 + (−1) = −9). Kural: `isaret = -9 >> 31 = -1`, `duzelt = -1 & 7 = 7`, `t = -9 + 7 = -2`, `t & -8 = -8`, sonuç `-9 - (-8) = -1`. Doğru.

**3** – *d* = 7 için *l* = 3, *N* = 33, *M* = ⌊2³³/7⌋ + 1 = 1.227.133.514 ve *e* = *M* · 7 − 2³³ = 6. Hata sınırı 2³¹ · 6 / (7 · 2³³) ≈ 0,21; bu 1/7 ≈ 0,14'ten büyük, bazı *x*'lerde sonuç bir sonraki tamsayıya taşar. Değiştirilmiş program 204.522.252 hatalı *x* buluyor. İspatın "2⁻ˡ ≤ 1/*d*" adımı gerçekten gerekli.

**4** – φ'ler bloğa hangi öncülden gelindiğine bakıyor. `B: atla C`'yi atlayıp `A`'dan doğrudan `C`'ye gidersek, `C`'nin φ'lerinde `B` girişi artık hiç kullanılmaz, `A` için bir giriş yoktur. Güncellemek mümkün: `C`'nin her φ'sinde `B`'nin değerini `A` için de ekle (B'de φ yoksa değer aynı). Ama `A` zaten `C`'nin öncülüyse (`A`'nın iki kenarı da `C`'ye gidiyorsa) bir φ'ye aynı öncülden iki farklı değer gelebilir. Ders 16.13'teki CFG sadeleştirmesi bu koşulları denetleyerek boş blokları siliyor.

</details>

---

## Kaynaklar

- William M. McKeeman, "Peephole Optimization", *Communications of the ACM* 8(7), 1965.
- Torbjörn Granlund ve Peter L. Montgomery, "Division by Invariant Integers using Multiplication", PLDI 1994.
- Henry S. Warren, *Hacker's Delight*, 2. baskı, Bölüm 10 ("Integer Division by Constants").
- Jack W. Davidson ve Christopher W. Fraser, "The Design and Application of a Retargetable Peephole Optimizer", *ACM TOPLAS* 2(2), 1980.
- Arm, *Arm Architecture Reference Manual for A-profile*, SMULL, UMULH, CSEL komutları.

**Sıradaki ders:** Seyrek koşullu sabit yayılımı (SCCP). Üç seviyeli kafes ve Wegman–Zadeck algoritması: sabitleri hiç çalışmayacak dalları da hesaba katarak yaymak.
