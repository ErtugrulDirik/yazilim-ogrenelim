---
title: "16.17 Döngü dönüşümleri"
description: "Döngünün yapısını değiştiren dönüşümler: SSA dışındaki IR'da döngü açma (her kopyanın kendi çıkış testiyle), sabit sayıda dönen döngülerin SCCP ve ölü kod silmeyle tamamen açılması; birleştirme ve ayırma, değiştirme (interchange) ve döşeme (tiling): Faz 11'de elle yaptığımız bellek erişimi optimizasyonlarının ölçümleri ve LLVM'in döngü değiştirme geçişinin hangi döngüyü dönüştürüp hangisini reddettiği; dönüşümlerin geçerliliğinin bağımlılıklara bağlı olması."
---

Ders 16.16'nın optimizasyonları döngünün **içindeki** komutları değiştirdi; döngünün kendisi aynı kaldı. Bu dersin dönüşümleri döngünün **yapısını** değiştiriyor: gövdeyi çoğaltmak, iki döngüyü birleştirmek, iç içe iki döngünün sırasını değiştirmek, bir döngüyü bloklara bölmek. Faz 11'de bunların çoğunu elle yapmış ve önbellek etkilerini ölçmüştük. Burada aynı dönüşümleri derleyicinin gözünden görüyoruz: ne zaman yapılabilir, ne zaman kazandırır.

---

## 1. Döngü açma

Döngü açma (unrolling) gövdeyi *k* kez kopyalar; her tur *k* eski tura denk gelir. Kazançlar: daha az atlama ve döngü sayacı güncellemesi, kopyalar arasında yeni optimizasyon fırsatları (değer numaralandırma, komut zamanlaması) ve vektörleştirme için hazırlık (Ders 16.19). Bedeli kod büyüklüğü.

Döngü sayısı *k*'nın katı değilse geriye kalan turlar ayrı bir "kalan döngüsü"nde yapılır. Daha basit ve her zaman doğru bir yol var: her kopya **kendi çıkış testini** korusun. O zaman *k*'nın katı olmayan tur sayıları da kendiliğinden doğru: döngü herhangi bir kopyanın testinden çıkabilir.

Bunu SSA dışındaki IR'da yapıyoruz. SSA'da kopyalanan her tanımın yeni bir ad alması, döngüden çıkışlarda yeni φ'ler kurulması gerekirdi; SSA dışında yazmaçlar sıradan değişkenler ve blokları **olduğu gibi** kopyalamak yeterli. Sonra yeniden SSA'ya geçmek (Ders 16.8) gerekli φ'leri kendiliğinden kuruyor. Bu, SSA kurulumunu ucuz bir algoritma haline getirmenin bir başka faydası: bazı dönüşümleri SSA dışında yapıp yeniden kurmak daha kolay.

```cpp
/* ---- 5. dongu acma (Ders 16.17): SSA olmayan IR'da, en ic donguleri k kez kopyala ---- */
static int ac_genel(Fonksiyon &f, int kat, std::function<int(Dongu &)> kat_sec) {
    if (f.ssa) { fprintf(stderr, "dongu acma: SSA'dan cikmis IR bekleniyor\n"); return 0; }
    Baskinlik d = baskinlik(f);
    DonguBilgisi db = donguleri_bul(f, d);
    int n = 0;
    for (auto &L : db.donguler) {
        if (!L->en_ic || L->arka.size() != 1) continue;
        int k = kat_sec ? kat_sec(*L) : kat;
        if (k < 2) continue;
        Blok *h = L->baslik, *arka = L->arka[0];
        std::vector<Blok *> govde;
        for (auto &b : f.bloklar) if (L->govde.count(b.get())) govde.push_back(b.get());
        std::vector<std::map<Blok *, Blok *>> kopya(k);
        for (Blok *b : govde) kopya[0][b] = b;
        for (int c = 1; c < k; c++)
            for (Blok *b : govde) { Blok *y = f.yeni_blok(); y->k = b->k; kopya[c][b] = y; }
        for (int c = 0; c < k; c++)
            for (Blok *b : govde) {
                Komut &s = kopya[c][b]->sonlandirici();
                for (auto &x : s.b) {
                    if (b == arka && x == h) x = kopya[(c + 1) % k][h];   /* geri kenar: sonraki kopyanin basligina */
                    else if (L->govde.count(x)) x = kopya[c][x];
                }
            }
        kenarlari_yenile(f);
        n++;
    }
    return n;
}
int dongu_ac(Fonksiyon &f) { return ac_genel(f, 4, nullptr); }

/* tam acma: sabit sayida donen kucuk donguler. Donus sayisini SSA'daki bir kopyadan ogren. */
int tam_ac(Fonksiyon &f) {
    auto g = kopyala(f);
    bool iz = gecis_izi;
    gecis_izi = false;                               /* kopyadaki gecisler sessiz */
    ssa_gecisi(*g);
    kopya_yay(*g);                                   /* i.3 = t + 1, t = i.2 -> i.3 = i.2 + 1 */
    gecis_izi = iz;
    Baskinlik d = baskinlik(*g);
    DonguBilgisi db = donguleri_bul(*g, d);
    std::map<int, int> donus;                        /* baslik blok no -> donus sayisi */
    for (auto &L : db.donguler) {
        if (L->arka.size() != 1) continue;
        Blok *h = L->baslik;
        Komut &s = h->sonlandirici();
        if (s.op != Op::dal || s.a[0].sabit()) continue;
        Komut *kos = nullptr;
        for (auto &k : h->k) if (k.h == s.a[0].r) kos = &k;
        if (!kos || kos->op != Op::kucuk || !kos->a[1].sabit() || kos->a[0].sabit() || L->govde.count(s.b[1])) continue;
        for (auto &k : h->k) {
            if (k.op != Op::phi || k.h != kos->a[0].r || k.a.size() != 2) continue;
            int ic = k.b[0] == L->arka[0] ? 0 : 1;
            Isl bas = k.a[1 - ic], son = k.a[ic];
            Komut *art = nullptr;
            for (auto &b : g->bloklar) for (auto &x : b->k) if (!son.sabit() && x.h == son.r) art = &x;
            if (!bas.sabit() || !art || art->op != Op::topla || !art->a[1].sabit() || art->a[1].s <= 0 ||
                art->a[0].sabit() || art->a[0].r != k.h) continue;
            int64_t t = (kos->a[1].s - bas.s + art->a[1].s - 1) / art->a[1].s;
            if (t >= 0 && t <= 16) donus[h->no] = (int)t;
        }
    }
    return ac_genel(f, 0, [&](Dongu &L) {
        if (!donus.count(L.baslik->no)) return 0;
        if (gecis_izi) fprintf(stderr, "  B%d: %d kez donuyor, %d kopya\n", L.baslik->no, donus[L.baslik->no], donus[L.baslik->no] + 1);
        return donus[L.baslik->no] + 1;              /* son kopyadaki test donguden cikar */
    });
}
```

```c
#include <stdio.h>
int toplam4(int *a) {
    int s = 0;
    for (int i = 0; i < 4; i++) s = s + a[i];
    return s;
}
int nokta(int *a, int *b, int n) {
    int s = 0;
    for (int i = 0; i < n; i++) s = s + a[i] * b[i];
    return s;
}
int main(void) {
    int a[1000], b[1000];
    for (int i = 0; i < 1000; i++) { a[i] = i % 7; b[i] = i % 5; }
    printf("%d %d\n", toplam4(a), nokta(a, b, 1000));
    return 0;
}
```

```text
$ ./minic -p=ac4 -f=nokta ornekler/f16/ac.c
fonk nokta(a, b, n)
B0:
    a = param 0
    b = param 1
    n = param 2
    s = 0
    i = 0
    atla B1
B1:                                ; onculler: B0 B10
    t1 = kucuk.i32 i, n
    dal t1, B2, B3
B2:                                ; onculler: B1
    t2 = carp.i64 i, 4
    t3 = topla.ptr a, t2
    t4 = yukle.i32 [t3]
    t5 = carp.i64 i, 4
    t6 = topla.ptr b, t5
    t7 = yukle.i32 [t6]
    t8 = carp.i32 t4, t7
    s = topla.i32 s, t8
    t10 = i
    i = topla.i32 t10, 1
    atla B5
B3:                                ; onculler: B1 B5 B7 B9
    don s
B5:                                ; onculler: B2
    t1 = kucuk.i32 i, n
    dal t1, B6, B3
B6:                                ; onculler: B5
    t2 = carp.i64 i, 4
    t3 = topla.ptr a, t2
    t4 = yukle.i32 [t3]
    t5 = carp.i64 i, 4
    t6 = topla.ptr b, t5
    t7 = yukle.i32 [t6]
    t8 = carp.i32 t4, t7
    s = topla.i32 s, t8
    t10 = i
    i = topla.i32 t10, 1
    atla B7
B7:                                ; onculler: B6
    t1 = kucuk.i32 i, n
    dal t1, B8, B3
B8:                                ; onculler: B7
    t2 = carp.i64 i, 4
   ...
```

Orijinal gövde B2, ardından üç kopya (B5–B6, B7–B8, B9–B10); her kopyanın başında `i < n` testi ve çıkış B3'e. Son kopyanın sonu orijinal başlığa (B1) dönüyor. Ardından SSA, SCCP, GVN ve CFG sadeleştirme:

```text
$ ./minic -sayac -p=ssa,kopya,sccp,cebir,gvn,kopya,adce,cfg-sade,cikis,birlestir ornekler/f16/ac.c
calisan IR komutu: 24058
  atla       2007
  dal        2007
$ ./minic -sayac -p=ac4,ssa,kopya,sccp,cebir,gvn,kopya,adce,cfg-sade,cikis,birlestir ornekler/f16/ac.c
calisan IR komutu: 21057
  atla       506
  dal        2007
```

`dal` sayısı aynı: her tur hâlâ test ediliyor. Ama kopyalar arasındaki atlamalar CFG sadeleştirmesinde blok birleştirmeyle kayboldu: `atla` sayısı dörtte bire indi. Gerçek bir kazanç için testlerin de gitmesi gerekir: tur sayısının *k*'nın katı olduğu biliniyorsa ara testler silinebilir, bilinmiyorsa önce `n / 4` tur testsiz açılmış gövde, sonra `n % 4` turluk kalan döngüsü. LLVM'in `loop-unroll` geçişi ikisini de yapıyor; ikincisinin adı "çalışma zamanı açma" (runtime unrolling).

## 2. Tamamen açma

Tur sayısı derleme zamanında biliniyor ve küçükse döngü tamamen ortadan kalkabilir. `tam-ac`, SSA'daki bir kopyada döngünün `i = phi(bas, i + adim)`, `i < N` biçiminde olup olmadığına bakıyor; öyleyse tur sayısını hesaplayıp döngüyü tur sayısı + 1 kez açıyor. Son kopyadaki test her zaman yanlış çıkacak; ardından SCCP (Ders 16.12) her kopyadaki `i`'yi sabit buluyor, testleri katlıyor, geri kenarı hiç çalışmaz bırakıyor:

```text
$ ./minic -iz -p=tam-ac -f=toplam4 ornekler/f16/ac.c
  B1: 4 kez donuyor, 5 kopya
$ ./minic -p=tam-ac,ssa,kopya,sccp,cebir,gvn,kopya,adce,cfg-sade -f=toplam4 ornekler/f16/ac.c
fonk toplam4(a)
B0:
    a.1 = param 0
    t4.1 = yukle.i32 [a.1]
    t3.2 = topla.ptr a.1, 4
    t4.2 = yukle.i32 [t3.2]
    s.4 = topla.i32 t4.1, t4.2
    t3.3 = topla.ptr a.1, 8
    t4.3 = yukle.i32 [t3.3]
    s.5 = topla.i32 s.4, t4.3
    t3.4 = topla.ptr a.1, 12
    t4.4 = yukle.i32 [t3.4]
    s.6 = topla.i32 s.5, t4.4
    don s.6
```

Döngü yok: dört yükleme, üç toplama. SCCP her kopyada `i`'yi 0, 1, 2, 3, 4 bulup adres hesaplarını `a + 0`, `a + 4`, ... sabitlerine katladı. Bu, ayrı ayrı basit iki dönüşümün (her zaman doğru olan kopyalama ve her zaman doğru olan sabit yayılımı) birleşiminden çıkan bir sonuç; "tamamen açma" diye ayrı bir algoritmaya gerek kalmadı.

## 3. Birleştirme ve ayırma

**Birleştirme** (fusion) aynı aralıkta dönen iki döngüyü tek döngüde toplar; **ayırma** (fission, distribution) tersini yapar. Birleştirme bir dizinin iki geçişte okunması yerine bir geçişte okunmasını sağlar: veri önbellekteyken. Ayırma ise büyük bir gövdeyi vektörleştirilebilir ve vektörleştirilemez parçalara bölmek ya da önbelleğe sığmayan çok sayıda diziyi ayrı döngülere dağıtmak için kullanılır.

Ölçüm (`donusum.c`, her sürüm 5 kez çalıştırılıp en iyisi, Clang `-O2`, Apple M2):

```c
/* donusum.c: dongu donusumlerinin olculmesi (Ders 16.17). Her surum 5 kez olculur, en iyisi yazilir.
   Diziler static degil: derleyici sonuclarin okunmadigini kanitlayip donguleri silemesin. */
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

enum { N = 512, M = 4096, U = 1 << 24, B = 32 };
double A[N][N], Bm[N][N], C[N][N];
float T[M][M], S[M][M];
float x[U], y[U], z[U];

static double simdi(void) { struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec + t.tv_nsec * 1e-9; }

/* ---- degistirme (interchange): ijk'de Bm sutun sutun okunuyor, ikj'de satir satir ---- */
static void carp_ijk(void) {
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++) {
            double s = 0;
            for (int k = 0; k < N; k++) s += A[i][k] * Bm[k][j];
            C[i][j] = s;
        }
}
static void carp_ikj(void) {
    for (int i = 0; i < N; i++) for (int j = 0; j < N; j++) C[i][j] = 0;
    for (int i = 0; i < N; i++)
        for (int k = 0; k < N; k++) {
            double a = A[i][k];
            for (int j = 0; j < N; j++) C[i][j] += a * Bm[k][j];
        }
}
/* ---- doseme (tiling): devrik alma; biri hep satir, oteki hep sutun gezer ---- */
static void devrik(void) {
    for (int i = 0; i < M; i++) for (int j = 0; j < M; j++) T[j][i] = S[i][j];
}
static void devrik_doseli(void) {
    for (int ii = 0; ii < M; ii += B)
        for (int jj = 0; jj < M; jj += B)
            for (int i = ii; i < ii + B; i++)
                for (int j = jj; j < jj + B; j++) T[j][i] = S[i][j];
}
/* ---- birlestirme (fusion): iki gecis yerine bir gecis ---- */
static void ayri(void) {
    for (int i = 0; i < U; i++) y[i] = x[i] * 2.0f + 1.0f;
    for (int i = 0; i < U; i++) z[i] = y[i] * y[i] - x[i];
}
static void birlesik(void) {
    for (int i = 0; i < U; i++) {
        float t = x[i] * 2.0f + 1.0f;
        y[i] = t;
        z[i] = t * t - x[i];
    }
}

static void olc(const char *ad, void (*f)(void)) {
    double en = 1e9;
    for (int r = 0; r < 5; r++) { double t = simdi(); f(); t = simdi() - t; if (t < en) en = t; }
    printf("  %-16s %8.1f ms\n", ad, en * 1e3);
}

int main(void) {
    for (int i = 0; i < N; i++) for (int j = 0; j < N; j++) { A[i][j] = (i + j) % 7; Bm[i][j] = (i * j) % 5; }
    for (int i = 0; i < M; i++) for (int j = 0; j < M; j++) S[i][j] = (float)(i ^ j);
    for (int i = 0; i < U; i++) x[i] = (float)(i % 1000);
    olc("carpim ijk", carp_ijk);   double c1 = C[17][23];
    olc("carpim ikj", carp_ikj);   printf("  (ayni sonuc: %s)\n", c1 == C[17][23] ? "evet" : "hayir");
    olc("devrik", devrik);
    olc("devrik doseli", devrik_doseli);
    olc("iki dongu", ayri);
    olc("birlesik", birlesik);
    return 0;
}
```

```text
$ clang -O2 -o donusum donusum.c && ./donusum
  carpim ijk          139.9 ms
  carpim ikj           19.4 ms
  (ayni sonuc: evet)
  devrik               93.4 ms
  devrik doseli        65.9 ms
  iki dongu             4.8 ms
  birlesik              2.7 ms
```

Birleştirilmiş sürüm, 16 milyonluk üç `float` dizisi (her biri 64 MB) üzerinde belirgin biçimde hızlı: ayrı sürümde `x` iki kez okunuyor, `y` bir kez yazılıp bir kez daha okunuyor, hepsi bellekten; birleşik sürümde `y[i]` hesaplandığı anda yazmaçta ve yalnızca bir kez yazılıyor. Dizilerin hiçbiri önbelleğe sığmıyor; döngü bellek bant genişliğiyle sınırlı ve birleştirme bellek trafiğini azaltıyor.

Birleştirmenin geçerli olması için, ikinci döngünün *i*'inci turunun birinci döngünün yalnızca *i*'inci (ya da daha önceki) turunun sonuçlarını kullanması gerekir. `z[i] = y[i+1]` olsaydı birleşik döngü `y[i+1]`'i henüz hesaplanmadan okurdu: bağımlılık yönü tersine dönerdi (Ders 16.18).

## 4. Değiştirme

İç içe iki döngünün sırasını değiştirmek (interchange). Faz 11'de matris çarpımında `ijk` sırasının `B`'yi sütun sütun okuduğunu, `ikj`'nin satır satır okuduğunu ve bunun önbellek davranışını tamamen değiştirdiğini görmüştük. Aynı ölçümün sonucu yukarıda: 512 × 512 `double` matrislerde `ikj` yaklaşık yedi kat hızlı.

Bunu derleyici kendisi yapabilir mi? LLVM'in bir döngü değiştirme geçişi var ama 23. sürümde `-O2`'de kapalı. Açıkça çalıştırınca:

```c
/* degistir.c: LLVM'in dongu degistirme gecisinin tanidigi bicim (Ders 16.17). */
enum { N = 512 };
double A[N][N], B[N][N], C[N][N];
void carp(void) {
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            for (int k = 0; k < N; k++) C[i][j] += A[i][k] * B[k][j];
}
void sutun_topla(void) {
    for (int j = 0; j < N; j++)
        for (int i = 0; i < N; i++) C[i][j] += A[i][j];
}
```

```text
$ clang -O1 -g -S -emit-llvm -Xclang -disable-llvm-passes -o deg.ll degistir.c
$ opt -passes='default<O1>,loop-interchange' -pass-remarks=loop-interchange -pass-remarks-missed=loop-interchange -disable-output deg.ll
degistir.c:7:13: Only inner loops with induction or reduction PHI nodes can be interchanged currently.
degistir.c:7:13: Only inner loops with induction or reduction PHI nodes can be interchanged currently.
degistir.c:11:9: Loop interchanged with enclosing loop.
degistir.c:7:13: Only inner loops with induction or reduction PHI nodes can be interchanged currently.
degistir.c:7:13: Only inner loops with induction or reduction PHI nodes can be interchanged currently.
degistir.c:10:5: Insufficient information to calculate the cost of loop for interchange.
```

`sutun_topla` (satır 11, sütun sütun gezen döngü) değiştirildi. Matris çarpımı (satır 7) reddedildi: "iç döngüde yalnızca indüksiyon ya da indirgeme φ'leri olabilir". `-O1` boru hattı `C[i][j] += ...` toplamını iç döngü boyunca bir yazmaçta tutacak biçime getirdi (Ders 16.10'daki LVN'nin ve LICM'in yaptığı türden bir dönüşüm), bu da döngüyü değiştirilemez bir biçime soktu. Bir geçişin ürettiği kod, bir sonrakinin tanıdığı biçimden çıkabiliyor: Ders 16.10'daki geçiş sırası problemi yine. Polly (LLVM'in çokyüzlü model tabanlı döngü optimize edicisi) ve GCC'nin Graphite'ı bu tür dönüşümleri bağımlılıkların tam matematiksel modeliyle (Faz 19) yapıyor.

## 5. Döşeme

Döşeme (tiling, blocking) bir döngü yuvasını, her biri önbelleğe sığan küçük bloklara böler. Devrik alma (`T[j][i] = S[i][j]`) iyi bir örnek: hangi sırada gezilirse gezilsin dizilerden biri sütun sütun okunuyor ya da yazılıyor. 32 × 32'lik bloklar halinde gezince bir bloğun iki dizideki parçası da önbellekte kalıyor. Ölçümde 4096 × 4096 `float` matrislerde yüzde 30 civarı kazanç. Faz 11'deki matris çarpımında döşemenin etkisi daha büyüktü, çünkü her eleman *N* kez yeniden kullanılıyordu; devrik almada her eleman bir kez okunup bir kez yazılıyor ve kazanç yalnızca önbellek satırlarının tam kullanılmasından geliyor.

Döşeme aslında iki dönüşümün bileşimi: bir döngüyü ikiye bölmek (strip-mining: `for i` → `for ii` adım *B*, `for i` *ii*'den *ii + B*'ye) ve sonra döngü değiştirme. Geçerliliği de değiştirmenin geçerliliğine bağlı.

## 6. Ne zaman geçerli

Her dönüşüm turların **çalışma sırasını** değiştiriyor. Açma sırayı korur (yalnızca turları gruplar); birleştirme, değiştirme ve döşeme değiştirir. Sıra değişikliği, iki tur aynı bellek konumuna erişiyorsa ve en az biri yazıyorsa programın anlamını değiştirebilir. Bir dönüşümün geçerli olması için her **bağımlılığın** yönünün korunması gerekiyor: *i*'inci turda yazılan bir değeri *j*'inci tur okuyorsa, dönüşümden sonra da önce yazılmalı. Bu soruyu sistematik olarak cevaplamak bir sonraki dersin konusu.

---

## Alıştırmalar

**1** – `ac4`'ün ürettiği kodda, bir kopyanın sonundaki `atla` bir sonraki kopyanın başlığına gidiyor ve başlığın tek öncülü o. CFG sadeleştirmesi bu iki bloğu birleştiriyor. Birleştirmeden sonra her turda kaç `atla` kalıyor?

**2** – `tam-ac` tur sayısı + 1 kopya kullanıyor. Tam tur sayısı kadar kopya kullansaydık SCCP döngüyü kaldırabilir miydi?

**3** – `for (i = 0; i < n; i++) a[i] = a[i] + 1; for (i = 0; i < n; i++) b[i] = a[i] * 2;` döngüleri birleştirilebilir mi? `b[i] = a[i + 1] * 2` olsaydı?

**4** – `donusum.c`'de `B = 32` yerine 8 ve 256 ile dene. Hangisi daha hızlı? Neden?

<details>
<summary>Cevaplar</summary>

**1** – Dört kopyalık döngüde her kopyanın başlık bloğu (test) bir önceki kopyanın gövdesiyle birleşiyor; yalnızca son kopyadan orijinal başlığa dönen geri atlama kalıyor: dört eski tur için bir `atla`. Ölçüm (2007'den 506'ya) bunu doğruluyor: 4 turda bir `atla` ve döngülerin dışındaki birkaç atlama.

**2** – Kaldıramazdı. Dört kopya için `i` 0, 1, 2, 3 olur; dördüncü kopyanın sonu geri kenarla başa döner ve başlıkta `i = phi(0, 4)` olur: SCCP'de ALT. Döngü bir kez daha test edilmek zorunda. Beşinci kopya `i = 4`'ü test edip çıkıyor; geri kenar hiç çalışmaz ve `i` her yerde sabit kalır.

**3** – İlk durumda evet: ikinci döngünün *i*'inci turu yalnızca `a[i]`'yi okuyor ve onu birinci döngünün *i*'inci turu yazıyor; birleşik döngüde aynı turda önce yazılıp sonra okunur. İkinci durumda hayır: `a[i + 1]`, birleşik döngünün *i*'inci turunda henüz artırılmamış; orijinalde ise ikinci döngü başlarken bütün `a` artırılmış. Bağımlılığın yönü tersine dönüyor.

**4** – Makineye bağlı; ölç. Çok küçük bloklar (8) her blokta döngü yükünü artırıyor ve önbellek satırının (Apple M serisinde 128 bayt = 32 `float`) bir kısmını kullanıyor; çok büyük bloklar (256) iki dizinin bloklarının (2 × 256 × 256 × 4 bayt = 512 KB) L1 önbelleğe sığmamasına yol açıyor. Arada bir yerde en iyisi var; otomatik ayar (autotuning) bu yüzden döşeme boyutlarını ölçerek seçiyor (Faz 19'da Halide).

</details>

---

## Kaynaklar

- Randy Allen ve Ken Kennedy, *Optimizing Compilers for Modern Architectures*, Morgan Kaufmann, 2001, Bölüm 6 ve 8–9.
- Michael Wolfe, *High Performance Compilers for Parallel Computing*, Addison-Wesley, 1996.
- Monica S. Lam, Edward E. Rothberg ve Michael E. Wolf, "The Cache Performance and Optimizations of Blocked Algorithms", ASPLOS 1991.
- Aho, Lam, Sethi, Ullman, *Compilers*, 2. baskı, Bölüm 11 ("Optimizing for Parallelism and Locality").
- LLVM belgeleri, `loop-unroll` ve `loop-interchange` geçişleri.

**Sıradaki ders:** Bağımlılık analizi. Bağımlılık türleri, uzaklık ve yön vektörleri, GCD ve Banerjee testleri.
