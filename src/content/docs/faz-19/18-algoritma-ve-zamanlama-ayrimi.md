---
title: "19.18 Algoritma ile zamanlamanın ayrılması"
description: "Halide'in fikri: bir görüntü işleme hattının ne hesapladığını (algoritma) nasıl hesapladığından (zamanlama: hesap sırası, depolama yeri, paralellik) ayırmak; iki aşamalı 3×3 bulanıklaştırmayı bir dosyada, zamanlamayı ayrı bir dizgide yazan ve C, NEON ve Grand Central Dispatch kodu üreten 190 satırlık bir üretici; çağrı grafiğinde aralık aritmetiğiyle sınır çıkarımı; kök, satır içi ve dösede hesaplama; 35 çalıştırmanın hepsinin bağımsız bir referansla bit bit aynı sonuç vermesi; 4096 × 4096 görüntüde 2,5 ms ile 19,4 ms arasında değişen süreler: M2'de dar döşemelerin tam genişlikteki şeritlerden 3,5 kat yavaş olması, elle yazılmış NEON kodunun derleyicinin otomatik vektörleştirmesine kaybetmesi ve önbelleğe sığan 1024 × 1024 görüntüde kazananın değişmesi; yerellik, paralellik ve fazladan hesap arasındaki üçlü denge."
---

Ders 19.14 polihedral modelin bir sınırını gösterdi: hangi dönüşümlerin **yasal** olduğunu kesin söylüyor, ama hangisinin **hızlı** olduğunu söyleyemiyor. Ders 19.17 aynı sonuca SPIRAL'den ulaştı: aynı işlem sayısındaki WHT ağaçları arasında 27 kat süre farkı. İki durumda da "ne hesaplanacağı" belliydi ve sorun "nasıl" sorusundaydı. Ragan-Kelley, Barnes, Adams, Paris, Durand ve Amarasinghe'nin **Halide**'i (SIGGRAPH 2012, PLDI 2013) bu iki soruyu iki ayrı **dilde** yazdırıyor. Algoritma bir kez, saf fonksiyonlarla yazılıyor; zamanlama ayrı bir dizi komutla. Zamanlamayı değiştirmek algoritmanın anlamını **hiçbir zaman** değiştirmiyor, yalnızca hızını.

Halide bugün Adobe Photoshop'ta, Google Pixel kameralarının HDR+ hattında, YouTube'un video işleme sunucularında kullanılıyor. Bu ders onun çekirdeğini küçük bir C üreticisi olarak kuruyor.

---

## 1. Algoritma

Halide makalesinin açılış örneği, iki aşamalı 3 × 3 kutu bulanıklaştırma:

```text
# bulanik.hl: 3x3 kutu bulaniklastirma, iki asama (Halide makalesinin ornegi)
fonk bx = (in(-1, 0) + in(0, 0) + in(1, 0)) / 3
fonk by = (bx(0, -1) + bx(0, 0) + bx(0, 1)) / 3
```

Her fonksiyon bütün (*x*, *y*) noktalarında tanımlı ve **saf**: yan etkisi yok, yalnızca başka fonksiyonları (göreli kaydırmalarla) çağırıyor. `bx` yatay, `by` dikey üç noktanın ortalaması. Algoritma hiçbir şey söylemiyor: `bx` bir dizide mi tutulacak, `by`'nin her noktası için yeniden mi hesaplanacak, görüntü hangi sırayla dolaşılacak, kaç çekirdek kullanılacak.

Elle yazılmış C'de bu kararlar algoritmayla iç içe geçiyor. Halide makalesi, aynı bulanıklaştırmanın Intel'in elle optimize ettiği sürümünü (vektör komutları, döşeme, paralellik, kenar payı hesabı) gösteriyor: onlarca satır, ve bir başka zamanlamayı denemek her şeyi yeniden yazmak demek.

## 2. Zamanlama

Bu dersin üreticisinin zamanlama dili Halide'in komutlarının küçük bir alt kümesi:

| komut | Halide'deki karşılığı | anlamı |
| --- | --- | --- |
| `bx: kok` | `bx.compute_root()` | `bx`'i gereken bütün bölgede, `by` başlamadan önce hesapla; bir ara dizide tut |
| `bx: satir` | (varsayılan) inline | `bx`'i hiç saklama; `by`'nin ifadesine göm, her kullanımda yeniden hesapla |
| `bx: dosede` | `bx.compute_at(by, xo)` | `by`'nin her döşemesi için, o döşemenin gerektirdiği kadar `bx` hesapla |
| `by: dose G Y` | `by.tile(x, y, xo, yo, xi, yi, G, Y)` | çıktıyı G × Y'lik döşemeler halinde dolaş |
| `by: vektor` | `by.vectorize(xi, 4)` | iç döngüyü 4'lük NEON vektörleriyle |
| `by: paralel` | `by.parallel(yo)` | döşeme satırlarını çekirdeklere dağıt |

Bu üç eksen (hesap sırası, depolama yeri, paralellik) Halide'in zamanlama uzayı. Uçlarında iki tanıdık program var: `bx: kok` **genişlik öncelikli** (her aşama bütün görüntüyü bitirip bir sonrakine geçiyor; en az hesap, en kötü yerellik), `bx: satir` **tam birleştirme** (hiç ara dizi yok, en iyi yerellik, ama `bx` her noktada üç kez hesaplanıyor). `dosede` ikisinin arası: döşeme küçükse yerellik iyi, kenar payı (döşemenin dışında kalan ama gereken `bx` satırları) yüzünden biraz fazladan hesap.

## 3. Sınır çıkarımı

`bx`'i bir döşemede hesaplamak için hangi bölgede hesaplanması gerektiğini bilmek gerekiyor. `by`'nin (*x*, *y*) noktası `bx`'in (*x*, *y* − 1), (*x*, *y*), (*x*, *y* + 1) noktalarını istiyor; `bx`'in (*x*, *y*) noktası da `in`'in (*x* − 1, *y*), ..., (*x* + 1, *y*) noktalarını. Çağrı grafiği boyunca kaydırmaları toplayıp her üretici için en küçük ve en büyük kaydırmayı tutmak, ciktinin bir noktası için gereken **göreli bölgeyi** veriyor. Bu Halide'in **sınır çıkarımı** (bounds inference), Ders 17.19'daki soyut yorumlamanın aralık alanında bir uygulaması:

```c
/* ---- sinir cikarimi: bir fonksiyonun ciktisi icin her ureticiden gereken kenar payi ---- */
typedef struct { int x0, x1, y0, y1; } Pay;              /* goreli: [x + x0, x + x1] x [y + y0, y + y1] */
static Pay ayak[EF];                                     /* ciktinin bir noktasi icin f'den gereken bolge */
static void ayak_izi(int e, int dx, int dy, int (*kac)[4]) {   /* e'nin cagrilari, (dx, dy) kaydirmasiyla */
    Ifade *x = &I[e];
    if (x->op == SAYI) return;
    if (x->op == CAGRI) {
        int f = x->fonk, X = dx + x->dx, Y = dy + x->dy;
        if (X < kac[f][0]) kac[f][0] = X; if (X > kac[f][1]) kac[f][1] = X;
        if (Y < kac[f][2]) kac[f][2] = Y; if (Y > kac[f][3]) kac[f][3] = Y;
        if (f > 0) ayak_izi(F[f].kok, X, Y, kac);        /* gecisli: f'nin kendi cagrilari */
        return;
    }
    ayak_izi(x->a, dx, dy, kac); ayak_izi(x->b, dx, dy, kac);
}
```

```text
$ ./halide bulanik.hl 'bx: kok' | head -3
/* halide.c ile uretildi. Algoritma: bulanik.hl; zamanlama: bx: kok
   sinir cikarimi: ciktinin (x, y) noktasi in'den [x-1, x+1] x [y-1, y+1] istiyor
   sinir cikarimi: ciktinin (x, y) noktasi bx'den [x+0, x+0] x [y-1, y+1] istiyor
```

Bir *G* × *Y* döşeme için `bx` (*G*) × (*Y* + 2)'lik bir bölgede gerekli; kenar payı yukarıda ve aşağıda birer satır. Halide'in gerçek sınır çıkarımı aralıkları sembolik ifadeler olarak tutuyor (`min(x, W − 1)` gibi kenar koşulları, değişken kaydırmalar, veri bağımlı indisler için yaklaşık aralıklar).

## 4. Kod üretimi

Üretici her fonksiyon için, zamanlamasına göre üç şeyden birini yapıyor:

- **kök**: `boru` fonksiyonunun başında, gereken bütün bölge için bir tampon ayırıp bir döngüyle dolduruyor;
- **satır içi**: tampon yok; tüketicinin ifadesinde her çağrıyı, fonksiyonun ifadesinin kaydırılmış bir kopyasıyla değiştiriyor;
- **dösede**: her döşemenin başında, döşeme + kenar payı boyunda bir tampon ayırıp dolduruyor.

```c
/* e ifadesini (x + dx, y + dy) noktasinda yaz; satir ici fonksiyonlar acilir, digerleri tampondan okunur */
static void ifade_yaz(int e, int dx, int dy, int v) {
    Ifade *x = &I[e];
    switch (x->op) {
    case SAYI: if (v) fprintf(o, "vdupq_n_f32((float)%.17g)", x->c); else fprintf(o, "(float)%.17g", x->c); return;
    case CAGRI: {
        int f = x->fonk, X = dx + x->dx, Y = dy + x->dy;
        if (f > 0 && F[f].kip == 1) { fprintf(o, "("); ifade_yaz(F[f].kok, X, Y, v); fprintf(o, ")"); return; }
        if (v) fprintf(o, "vld1q_f32(&%s_t[(y + %d - %s_y0) * %s_g + (x + %d - %s_x0)])", F[f].ad, Y, F[f].ad, F[f].ad, X, F[f].ad);
        else fprintf(o, "%s_t[(y + %d - %s_y0) * %s_g + (x + %d - %s_x0)]", F[f].ad, Y, F[f].ad, F[f].ad, X, F[f].ad);
        return;
    }
    }
    static const char *vs[] = {"", "", "vaddq_f32", "vsubq_f32", "vmulq_f32", "vdivq_f32"}, *ss = "  +-*/";
    if (v) { fprintf(o, "%s(", vs[x->op]); ifade_yaz(x->a, dx, dy, v); fprintf(o, ", "); ifade_yaz(x->b, dx, dy, v); fprintf(o, ")"); }
    else { fprintf(o, "("); ifade_yaz(x->a, dx, dy, v); fprintf(o, " %c ", ss[x->op]); ifade_yaz(x->b, dx, dy, v); fprintf(o, ")"); }
}

/* f'yi [X0, X1) x [Y0, Y1) bolgesinde f_t tamponuna hesaplayan dongu */
static void hesap_dongusu(int f, const char *X0, const char *X1, const char *Y0, const char *Y1, int v, const char *girinti) {
    fprintf(o, "%sfor (int y = %s; y < %s; y++) {\n", girinti, Y0, Y1);
    if (v) {
        fprintf(o, "%s    int x = %s;\n", girinti, X0);
        fprintf(o, "%s    for (; x + 4 <= %s; x += 4) vst1q_f32(&%s_t[(y - %s_y0) * %s_g + (x - %s_x0)], ", girinti, X1, F[f].ad, F[f].ad, F[f].ad, F[f].ad);
        ifade_yaz(F[f].kok, 0, 0, 1); fprintf(o, ");\n");
        fprintf(o, "%s    for (; x < %s; x++) %s_t[(y - %s_y0) * %s_g + (x - %s_x0)] = ", girinti, X1, F[f].ad, F[f].ad, F[f].ad, F[f].ad);
    } else fprintf(o, "%s    for (int x = %s; x < %s; x++) %s_t[(y - %s_y0) * %s_g + (x - %s_x0)] = ", girinti, X0, X1, F[f].ad, F[f].ad, F[f].ad, F[f].ad);
    ifade_yaz(F[f].kok, 0, 0, 0); fprintf(o, ";\n%s}\n", girinti);
}
```

Vektör kipinde her işlem bir NEON çağrısına dönüşüyor (`vaddq_f32`, `vdivq_f32`); 4'e bölünmeyen artık noktalar skaler bir döngüyle. Paralel kipte döşeme satırları macOS'un Grand Central Dispatch'iyle (`dispatch_apply_f`) çekirdeklere dağıtılıyor: sistemin iş parçacığı havuzu, yük dengeleme ve çekirdek sayısı GCD'nin işi. `bx: dosede; by: dose 256 32 vektor paralel` zamanlamasının ürettiği döşeme gövdesi:

```c
static void dose_hesapla(const Baglam *b, int tx0, int tx1, int ty0, int ty1) {
    const float *in_t = b->in; const int in_x0 = 0, in_y0 = 0, in_g = b->in_g;
    (void)in_x0; (void)in_y0;
    /* bx: dosede (compute_at), kenar payiyla */
    const int bx_x0 = tx0 + 0, bx_y0 = ty0 + -1, bx_g = (tx1 + 0) - (tx0 + 0);
    float *bx_t = malloc(sizeof(float) * bx_g * ((ty1 + 1) - (ty0 + -1)));
    for (int y = ty0 + -1; y < ty1 + 1; y++) {
        int x = tx0 + 0;
        for (; x + 4 <= tx1 + 0; x += 4) vst1q_f32(&bx_t[(y - bx_y0) * bx_g + (x - bx_x0)], vdivq_f32(vaddq_f32(vaddq_f32(vld1q_f32(&in_t[(y + 0 - in_y0) * in_g + (x + -1 - in_x0)]), vld1q_f32(&in_t[(y + 0 - in_y0) * in_g + (x + 0 - in_x0)])), vld1q_f32(&in_t[(y + 0 - in_y0) * in_g + (x + 1 - in_x0)])), vdupq_n_f32((float)3)));
        for (; x < tx1 + 0; x++) bx_t[(y - bx_y0) * bx_g + (x - bx_x0)] = (((in_t[(y + 0 - in_y0) * in_g + (x + -1 - in_x0)] + in_t[(y + 0 - in_y0) * in_g + (x + 0 - in_x0)]) + in_t[(y + 0 - in_y0) * in_g + (x + 1 - in_x0)]) / (float)3);
    }
    float *by_t = b->out; const int by_x0 = 0, by_y0 = 0, by_g = b->G;
    for (int y = ty0; y < ty1; y++) {
        int x = tx0;
        for (; x + 4 <= tx1; x += 4) vst1q_f32(&by_t[(y - by_y0) * by_g + (x - by_x0)], vdivq_f32(vaddq_f32(vaddq_f32(vld1q_f32(&bx_t[(y + -1 - bx_y0) * bx_g + (x + 0 - bx_x0)]), vld1q_f32(&bx_t[(y + 0 - bx_y0) * bx_g + (x + 0 - bx_x0)])), vld1q_f32(&bx_t[(y + 1 - bx_y0) * bx_g + (x + 0 - bx_x0)])), vdupq_n_f32((float)3)));
        for (; x < tx1; x++) by_t[(y - by_y0) * by_g + (x - by_x0)] = (((bx_t[(y + -1 - bx_y0) * bx_g + (x + 0 - bx_x0)] + bx_t[(y + 0 - bx_y0) * bx_g + (x + 0 - bx_x0)]) + bx_t[(y + 1 - bx_y0) * bx_g + (x + 0 - bx_x0)]) / (float)3);
    }
    free(bx_t);
}
```

Algoritmada iki satır olan bulanıklaştırma, bu zamanlamayla elle yazılması sıkıcı ve hataya açık bir koda dönüştü: kenar payı (`ty0 + -1`, `ty1 + 1`), tampon kökeni ve adımı (`bx_x0`, `bx_y0`, `bx_g`), vektör ve artık döngüleri.

## 5. Doğruluk

Her zamanlama aynı fonksiyonu hesaplamalı. Sürücü programı, bulanıklaştırmayı üreticiden **bağımsız**, elle yazılmış iki iç içe döngüyle hesaplıyor ve üretilen `boru`'nun çıktısını `memcmp` ile karşılaştırıyor. Kayan nokta sonuçlarının bit bit aynı olması bekleniyor: her zamanlama her çıktı noktasını aynı işlemlerle, aynı sırayla (`((a + b) + c) / 3`) hesaplıyor; satır içi zamanlama `bx`'i yeniden hesaplasa da aynı değeri buluyor. (`-ffp-contract=off`, derleyicinin çarpma ile toplamayı FMA'da birleştirip yuvarlamayı değiştirmesini engelliyor.)

```c
int main(void) {
    int ig = G + 2 * P;
    float *ib = malloc(sizeof(float) * ig * (Y + 2 * P)), *in = ib + P * ig + P;
    float *out = malloc(sizeof(float) * G * Y), *ref = malloc(sizeof(float) * G * Y), *bx = malloc(sizeof(float) * G * (Y + 2));
    unsigned s = 1;
    for (long i = 0; i < (long)ig * (Y + 2 * P); i++) { s = s * 1103515245u + 12345u; ib[i] = (float)(s >> 16 & 0xFFF) / 64; }
    for (int y = -1; y <= Y; y++) for (int x = 0; x < G; x++) {
        const float *r = in + (long)y * ig;
        bx[(long)(y + 1) * G + x] = ((r[x - 1] + r[x]) + r[x + 1]) / (float)3;
    }
    for (int y = 0; y < Y; y++) for (int x = 0; x < G; x++)
        ref[(long)y * G + x] = ((bx[(long)y * G + x] + bx[(long)(y + 1) * G + x]) + bx[(long)(y + 2) * G + x]) / (float)3;
    double en = 1e9;
    for (int t = 0; t < 7; t++) { double a = simdi(); boru(in, ig, out, G, Y); double b = simdi(); if (b - a < en) en = b - a; }
    printf("%6.1f ms  %s\n", en * 1e3, memcmp(out, ref, sizeof(float) * G * Y) ? "REFERANSTAN FARKLI" : "referansla bit bit ayni");
    return 0;
}
```

Bu derste yapılan 35 çalıştırmanın (üç görüntü boyunda, 4096², 4000² ve 1024²) hepsi `referansla bit bit ayni` verdi. Halide'in temel vaadi bu: zamanlama **anlamı koruyan** bir dönüşüm, yalnızca bir performans düğmesi.

## 6. Ölçüm

4096 × 4096 float görüntü (64 MB; M2'nin 16 MB'lık L2'sine sığmıyor), Apple M2 (4 performans + 4 verimlilik çekirdeği), `cc -O3`, yedi çalıştırmanın en iyisi:

| zamanlama | süre |
| --- | --- |
| `bx: kok` | 5,3 ms |
| `bx: satir` | 6,2 ms |
| `bx: kok; by: vektor` | 6,0 ms |
| `bx: dosede; by: dose 256 32` | 16,7 ms |
| `bx: dosede; by: dose 256 32 vektor` | 19,4 ms |
| `bx: dosede; by: dose 4096 8` | 5,0 ms |
| `bx: dosede; by: dose 4096 64` | 4,2 ms |
| `bx: dosede; by: dose 4096 8 vektor` | 8,7 ms |
| `bx: kok; by: vektor paralel` | 5,9 ms |
| `bx: dosede; by: dose 64 64 vektor paralel` | 5,4 ms |
| `bx: dosede; by: dose 256 32 vektor paralel` | 5,7 ms |
| `bx: satir; by: dose 256 32 vektor paralel` | 4,0 ms |
| `bx: dosede; by: dose 1024 8 vektor paralel` | 4,6 ms |
| `bx: satir; by: paralel` | 2,9 ms |
| `bx: satir; by: dose 4096 8 paralel` | 2,6 ms |
| `bx: dosede; by: dose 4096 8 paralel` | **2,5 ms** |

Aynı algoritma, aynı sonuç, 2,5 ile 19,4 ms arasında, 8 kat fark. Halide makalesinin bulgusunu (döşeme + vektörleştirme + paralellik en iyisi) bekliyorduk; tablo daha karmaşık bir hikâye anlatıyor.

**Dar döşemeler yavaş.** 256 × 32 döşemelerle tek çekirdekte 16,7 ms; aynı `dosede` hesabı tam satır genişliğinde şeritlerle (4096 × 8) 5,0 ms. Fark ne `malloc`'tan (döşeme tamponunu iş parçacığına özgü statik bir diziyle değiştirmek 16,7'yi ancak 14,8'e indirdi) ne de 2'nin kuvveti adımlardan (4000 × 4000 görüntüde de 15,2'ye karşı 4,0 ms). M2'nin donanım ön getiricisi uzun ardışık akışları çok iyi izliyor; 256 float'lık (1 KB) satır parçaları ise her satırda yeni bir akış başlatıyor ve gecikmeyi gizleyemiyor. Bu makinede yerelliğin bedeli, erişim desenini kırmak.

**Elle yazılmış vektörleştirme kaybediyor.** `vektor` komutu her zamanlamada süreyi **artırdı** (5,0 → 8,7 ms). Sebep, Clang'ın skaler döngüleri zaten vektörleştirmesi: derleyicinin raporu (`-Rpass=loop-vectorize`) "vectorization width: 4, interleaved count: 4" diyor, yani dört vektörü aynı anda işliyor ve bağımlılık zincirlerini örtüşüyor. Üreticimizin NEON kodu tek bir vektörle ilerliyor. Halide'in kendi `vectorize` komutu LLVM'e geniş vektör türleri veriyor ve LLVM'in zamanlayıcısı onları örtüşüyor; bir zamanlama komutunun değeri, **arka ucun** onu ne kadar iyi işlediğine bağlı.

**Paralellik kazanıyor.** En iyi zamanlama `dosede` + tam genişlikte 8 satırlık şeritler + paralel: 2,5 ms. 64 MB okuyup 64 MB yazan bir işlem için bu 51 GB/s; M2'nin bellek bant genişliğine (yaklaşık 100 GB/s) yakın bir oran. Burada `dosede` ile `satir` hemen hemen aynı (2,5 ve 2,6 ms): görüntü bellekten geldiği için `bx`'i üç kez hesaplamak bellek trafiğinin gölgesinde kalıyor.

Görüntüyü 1024 × 1024'e (her dizi 4 MB, hepsi L2'ye sığıyor) küçültünce kazanan değişiyor:

| zamanlama | 1024 × 1024 |
| --- | --- |
| `bx: kok` | 0,235 ms |
| `bx: satir` | 0,349 ms |
| `bx: dosede; by: dose 256 32` | 0,542 ms |
| `bx: dosede; by: dose 1024 8` | 0,313 ms |
| `bx: kok; by: paralel` | 0,338 ms |
| `bx: dosede; by: dose 256 32 paralel` | 0,193 ms |
| `bx: dosede; by: dose 1024 8 paralel` | 0,195 ms |
| `bx: satir; by: dose 1024 8 paralel` | **0,120 ms** |

Veri önbellekte olunca darboğaz hesap oluyor ve bu kez `satir` (fazladan hesap ama sıfır ara bellek) `dosede`'yi rahatça geçiyor. `bx: kok; by: paralel` ise kötü: `bx` tek çekirdekte hesaplanıyor (yalnızca `by` paralel), paralel kazancın yarısı kayboluyor.

İki tablo Halide makalesinin ana tezini doğruluyor: **en iyi zamanlama makineye ve girdiye bağlı**, ve onu bulmak için zamanlamaları kolayca denemek gerekiyor. Bu derste onlarca zamanlama denemek, her biri için tek satırlık bir dizgi yazmak demekti; elle yazılmış C ile her biri ayrı bir programdı.

## 7. Halide'in geri kalanı

- **Kayan pencere** (`store_root` + `compute_at`): `bx`'i her satır için hesaplayıp yalnızca son üç satırı bir halka tamponda tutmak; satır içi kadar az bellek, kök kadar az hesap. Halide bunu, depolama yerini (`store_at`) hesap yerinden (`compute_at`) ayırarak ifade ediyor ve aradaki hesap tekrarını kendisi siliyor.
- **İndirgemeler ve `rfactor`**: histogram, toplam gibi işlemler için güncelleme tanımları; `rfactor`, bir indirgemeyi Ders 19.13'ün sonundaki gibi birleşmelilikten yararlanarak paralel kısmi indirgemelere bölüyor.
- **GPU, DSP ve hızlandırıcı arka uçları**: aynı algoritma, `gpu_tile` gibi zamanlama komutlarıyla CUDA, OpenCL, Metal ya da Hexagon DSP koduna.
- **Otomatik zamanlayıcılar**: Mullapudi ve diğ. (2016) sezgisel bir maliyet modeli, Adams ve diğ. (SIGGRAPH 2019) gerçek ölçümlerle **eğitilmiş** bir sinir ağı maliyet modeliyle ağaç araması. TVM (Chen ve diğ., 2018) aynı fikri derin öğrenme çekirdeklerine taşıdı (AutoTVM, Ansor). Zamanlama aramanın konusu, Ders 19.19.

---

## Alıştırmalar

**1** – Üreticiye bir üçüncü aşama ekle: `fonk kenar = by(1, 0) - by(-1, 0)` (yatay türev). Sınır çıkarımı `in` için hangi bölgeyi bulur? `bx` ve `by` için?

**2** – `bx: satir` zamanlamasında `by`'nin her noktası için kaç toplama ve bölme yapılıyor? `bx: kok`'ta? 4096 × 4096'da bu farkın neden süreye yansımadığını açıkla.

**3** – Kayan pencere zamanlamasını elle yaz: `bx`'i üç satırlık bir halka tamponda tutup `by`'yi satır satır hesaplayan C döngüsü. Kaç satır `bx` hesaplanır, kaç satırlık bellek kullanılır?

**4** – Döşeme boyu seçimini nasıl otomatikleştirirdin? Arama uzayı kaç noktadan oluşur ve her noktayı ölçmek ne kadar sürer?

<details>
<summary>Cevaplar</summary>

**1** – `kenar`'ın (*x*, *y*) noktası `by`'den [*x* − 1, *x* + 1] × [*y*, *y*], `bx`'ten [*x* − 1, *x* + 1] × [*y* − 1, *y* + 1], `in`'den [*x* − 2, *x* + 2] × [*y* − 1, *y* + 1] istiyor: kaydırmalar çağrı zinciri boyunca toplanıyor. `dosede` bir `by` için döşemenin iki yanında birer sütun, `bx` için ayrıca üstte ve altta birer satır kenar payı demek.

**2** – Satır içinde: `by`'nin her noktası 3 `bx` × (2 toplama + 1 bölme) + 2 toplama + 1 bölme = 8 toplama, 4 bölme. Kökte: 2 toplama + 1 bölme (`by`) artı `bx`'in kendi hesabı (nokta başına 2 toplama + 1 bölme, bir kez): 4 toplama, 2 bölme. Satır içi iki kat hesap yapıyor ama 64 MB'lık `bx` dizisini yazıp okumuyor. 4096 × 4096'da iş bellek sınırlı: işlemciler veri beklerken fazladan hesap bedava.

**3** – `bx`'in satırlarını 0..2 indisli bir halka tamponda tut; *y*. çıktı satırından önce `bx`'in *y* + 1. satırını hesaplayıp tamponun (*y* + 1) mod 3 konumuna yaz, sonra `by`'nin *y*. satırını (*y* − 1) mod 3, *y* mod 3, (*y* + 1) mod 3 satırlarından hesapla. Başta `bx`'in −1. ve 0. satırları da hesaplanmalı. Toplam *Y* + 2 satır `bx` (kökle aynı, fazladan hesap yok), bellek yalnızca 3 satır (satır içi kadar az). Satır içinde paralellik zorlaşıyor: her şerit kendi halka tamponunu ve kendi başlangıç satırlarını hesaplamalı (şerit başına 2 satır fazladan hesap).

**4** – Döşeme genişliği {64, 128, ..., 4096} (7 seçenek), yüksekliği {1, 2, 4, ..., 64} (7), `bx` için {kök, satır içi, dösede} (3), vektör ve paralel (2 × 2): 7 · 7 · 3 · 4 = 588 nokta. Her nokta bir derleme (yaklaşık 0,1 s) ve birkaç çalıştırma (birkaç ms): bütün uzay bir dakikanın altında. Gerçek hatlarda onlarca aşama ve aşama başına onlarca seçenekle uzay astronomik; o zaman rastgele arama, genetik algoritmalar ya da öğrenilmiş maliyet modelleriyle budama gerekiyor (Ders 19.19).

</details>

---

## Kaynaklar

- Jonathan Ragan-Kelley, Connelly Barnes, Andrew Adams, Sylvain Paris, Frédo Durand ve Saman Amarasinghe, "Halide: A Language and Compiler for Optimizing Parallelism, Locality, and Recomputation in Image Processing Pipelines", *PLDI* 2013.
- Jonathan Ragan-Kelley, Andrew Adams, Sylvain Paris, Marc Levoy, Saman Amarasinghe ve Frédo Durand, "Decoupling Algorithms from Schedules for Easy Optimization of Image Processing Pipelines", *ACM Transactions on Graphics* 31(4), 2012.
- Ravi Teja Mullapudi, Andrew Adams, Dillon Sharlet, Jonathan Ragan-Kelley ve Kayvon Fatahalian, "Automatically Scheduling Halide Image Processing Pipelines", *ACM Transactions on Graphics* 35(4), 2016.
- Andrew Adams ve diğerleri, "Learning to Optimize Halide with Tree Search and Random Programs", *ACM Transactions on Graphics* 38(4), 2019.
- Tianqi Chen ve diğerleri, "TVM: An Automated End-to-End Optimizing Compiler for Deep Learning", *OSDI* 2018.
- Samuel W. Hasinoff ve diğerleri, "Burst Photography for High Dynamic Range and Low-Light Imaging on Mobile Cameras", *ACM Transactions on Graphics* 35(6), 2016 (HDR+ hattı).

**Sıradaki ders:** Otomatik ayarlama. Arama uzayları, ATLAS'ın ampirik ölçüm yaklaşımı ve maliyet modelleri; parametreli bir matris çarpımı çekirdeği üreticisini ölçerek ayarlamak.

---

## Ek: halide'in tam kaynağı

<details>
<summary>halide.c</summary>

```c
/* halide.c: algoritma ile zamanlamayi ayiran kucuk bir Halide tarzi uretici (Ders 19.18).
   kullanim: halide boru.hl 'zamanlama' > uretilen.c
   boru.hl:  fonk bx = (in(-1, 0) + in(0, 0) + in(1, 0)) / 3      (cagrilar goreli kaydirmalarla)
             fonk by = (bx(0, -1) + bx(0, 0) + bx(0, 1)) / 3      (son fonksiyon cikti)
   zamanlama: her fonksiyon icin  ad: kok | satir | dosede ; cikti icin  ad: [dose G Y] [vektor] [paralel]
              kok: tum gereken bolgeyi once hesapla (compute_root)
              satir: tuketicinin ifadesine gom (inline)
              dosede: ciktinin her dosesi icin, dose + kenar payi kadar hesapla (compute_at) */
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ---- algoritma: fonksiyonlar ve ifadeleri ---- */
enum { SAYI, CAGRI, TOPLA, CIKAR, CARP, BOL };
typedef struct { int op, a, b, fonk, dx, dy; double c; } Ifade;
static Ifade I[1024];
static int ni;
#define EF 16
typedef struct { char ad[16]; int kok; int kip; } Fonk;  /* kip: 0 kok, 1 satir, 2 dosede */
static Fonk F[EF];
static int nf;                                           /* F[0] = in (girdi) */
static int dose_g, dose_y, vektor, paralel;
static int bul(const char *s, int n) { for (int i = 0; i < nf; i++) if ((int)strlen(F[i].ad) == n && !strncmp(F[i].ad, s, n)) return i; return -1; }
static const char *p;
static void bos(void) { while (isspace((unsigned char)*p)) p++; }
static int yeni(Ifade e) { I[ni] = e; return ni++; }
static int toplamsal(void);
static int birincil(void) {
    bos();
    if (*p == '(') { p++; int e = toplamsal(); bos(); p++; return e; }
    if (isdigit((unsigned char)*p) || *p == '.') return yeni((Ifade){SAYI, -1, -1, 0, 0, 0, strtod(p, (char **)&p)});
    const char *b = p; while (isalnum((unsigned char)*p) || *p == '_') p++;
    int f = bul(b, (int)(p - b));
    if (f < 0) { fprintf(stderr, "bilinmeyen fonksiyon %.*s\n", (int)(p - b), b); exit(1); }
    bos(); p++;                                          /* ( */
    int dx = (int)strtol(p, (char **)&p, 10); bos(); p++;   /* , */
    int dy = (int)strtol(p, (char **)&p, 10); bos(); p++;   /* ) */
    return yeni((Ifade){CAGRI, -1, -1, f, dx, dy, 0});
}
static int carpimsal(void) { int e = birincil(); for (;;) { bos(); if (*p != '*' && *p != '/') return e; int op = *p++ == '*' ? CARP : BOL; e = yeni((Ifade){op, e, birincil(), 0, 0, 0, 0}); } }
static int toplamsal(void) { int e = carpimsal(); for (;;) { bos(); if (*p != '+' && *p != '-') return e; int op = *p++ == '+' ? TOPLA : CIKAR; e = yeni((Ifade){op, e, carpimsal(), 0, 0, 0, 0}); } }

/* ---- sinir cikarimi: bir fonksiyonun ciktisi icin her ureticiden gereken kenar payi ---- */
typedef struct { int x0, x1, y0, y1; } Pay;              /* goreli: [x + x0, x + x1] x [y + y0, y + y1] */
static Pay ayak[EF];                                     /* ciktinin bir noktasi icin f'den gereken bolge */
static void ayak_izi(int e, int dx, int dy, int (*kac)[4]) {   /* e'nin cagrilari, (dx, dy) kaydirmasiyla */
    Ifade *x = &I[e];
    if (x->op == SAYI) return;
    if (x->op == CAGRI) {
        int f = x->fonk, X = dx + x->dx, Y = dy + x->dy;
        if (X < kac[f][0]) kac[f][0] = X; if (X > kac[f][1]) kac[f][1] = X;
        if (Y < kac[f][2]) kac[f][2] = Y; if (Y > kac[f][3]) kac[f][3] = Y;
        if (f > 0) ayak_izi(F[f].kok, X, Y, kac);        /* gecisli: f'nin kendi cagrilari */
        return;
    }
    ayak_izi(x->a, dx, dy, kac); ayak_izi(x->b, dx, dy, kac);
}

/* ---- kod uretimi ---- */
static FILE *o;
static const char *vektor_mu_str;
/* e ifadesini (x + dx, y + dy) noktasinda yaz; satir ici fonksiyonlar acilir, digerleri tampondan okunur */
static void ifade_yaz(int e, int dx, int dy, int v) {
    Ifade *x = &I[e];
    switch (x->op) {
    case SAYI: if (v) fprintf(o, "vdupq_n_f32((float)%.17g)", x->c); else fprintf(o, "(float)%.17g", x->c); return;
    case CAGRI: {
        int f = x->fonk, X = dx + x->dx, Y = dy + x->dy;
        if (f > 0 && F[f].kip == 1) { fprintf(o, "("); ifade_yaz(F[f].kok, X, Y, v); fprintf(o, ")"); return; }
        if (v) fprintf(o, "vld1q_f32(&%s_t[(y + %d - %s_y0) * %s_g + (x + %d - %s_x0)])", F[f].ad, Y, F[f].ad, F[f].ad, X, F[f].ad);
        else fprintf(o, "%s_t[(y + %d - %s_y0) * %s_g + (x + %d - %s_x0)]", F[f].ad, Y, F[f].ad, F[f].ad, X, F[f].ad);
        return;
    }
    }
    static const char *vs[] = {"", "", "vaddq_f32", "vsubq_f32", "vmulq_f32", "vdivq_f32"}, *ss = "  +-*/";
    if (v) { fprintf(o, "%s(", vs[x->op]); ifade_yaz(x->a, dx, dy, v); fprintf(o, ", "); ifade_yaz(x->b, dx, dy, v); fprintf(o, ")"); }
    else { fprintf(o, "("); ifade_yaz(x->a, dx, dy, v); fprintf(o, " %c ", ss[x->op]); ifade_yaz(x->b, dx, dy, v); fprintf(o, ")"); }
}
/* f'yi [X0, X1) x [Y0, Y1) bolgesinde f_t tamponuna hesaplayan dongu */
static void hesap_dongusu(int f, const char *X0, const char *X1, const char *Y0, const char *Y1, int v, const char *girinti) {
    fprintf(o, "%sfor (int y = %s; y < %s; y++) {\n", girinti, Y0, Y1);
    if (v) {
        fprintf(o, "%s    int x = %s;\n", girinti, X0);
        fprintf(o, "%s    for (; x + 4 <= %s; x += 4) vst1q_f32(&%s_t[(y - %s_y0) * %s_g + (x - %s_x0)], ", girinti, X1, F[f].ad, F[f].ad, F[f].ad, F[f].ad);
        ifade_yaz(F[f].kok, 0, 0, 1); fprintf(o, ");\n");
        fprintf(o, "%s    for (; x < %s; x++) %s_t[(y - %s_y0) * %s_g + (x - %s_x0)] = ", girinti, X1, F[f].ad, F[f].ad, F[f].ad, F[f].ad);
    } else fprintf(o, "%s    for (int x = %s; x < %s; x++) %s_t[(y - %s_y0) * %s_g + (x - %s_x0)] = ", girinti, X0, X1, F[f].ad, F[f].ad, F[f].ad, F[f].ad);
    ifade_yaz(F[f].kok, 0, 0, 0); fprintf(o, ";\n%s}\n", girinti);
}
static void tampon_ac(int f, const char *x0, const char *x1, const char *y0, const char *y1, const char *girinti) {
    fprintf(o, "%sconst int %s_x0 = %s, %s_y0 = %s, %s_g = (%s) - (%s);\n", girinti, F[f].ad, x0, F[f].ad, y0, F[f].ad, x1, x0);
    fprintf(o, "%sfloat *%s_t = malloc(sizeof(float) * %s_g * ((%s) - (%s)));\n", girinti, F[f].ad, F[f].ad, y1, y0);
}

int main(int argc, char **argv) {
    if (argc < 3) { fprintf(stderr, "kullanim: halide boru.hl 'zamanlama'\n"); return 2; }
    strcpy(F[nf++].ad, "in");
    FILE *g = fopen(argv[1], "r");
    if (!g) { perror(argv[1]); return 1; }
    char satir[1024];
    while (fgets(satir, sizeof satir, g)) {
        satir[strcspn(satir, "#\n")] = 0;
        p = satir; bos();
        if (strncmp(p, "fonk", 4)) continue;
        p += 4; bos();
        const char *b = p; while (isalnum((unsigned char)*p) || *p == '_') p++;
        Fonk *fn = &F[nf]; snprintf(fn->ad, sizeof fn->ad, "%.*s", (int)(p - b), b);
        bos(); p++;                                      /* = */
        fn->kok = toplamsal(); nf++;
    }
    fclose(g);
    int cikti = nf - 1;
    /* zamanlama: "bx: dosede; by: dose 256 32 vektor paralel" */
    char *z = strdup(argv[2]);
    for (char *parca = strtok(z, ";"); parca; parca = strtok(NULL, ";")) {
        char ad[16]; int n = 0;
        while (isspace((unsigned char)*parca)) parca++;
        while (*parca && *parca != ':' && n < 15) ad[n++] = *parca++;
        ad[n] = 0; while (n && isspace((unsigned char)ad[n - 1])) ad[--n] = 0;
        int f = bul(ad, n);
        if (f < 1) { fprintf(stderr, "zamanlamada bilinmeyen fonksiyon %s\n", ad); return 1; }
        if (*parca == ':') parca++;
        char *k;
        if (strstr(parca, "kok")) F[f].kip = 0;
        if (strstr(parca, "satir")) F[f].kip = 1;
        if (strstr(parca, "dosede")) F[f].kip = 2;
        if ((k = strstr(parca, "dose ")) && f == cikti) sscanf(k + 5, "%d %d", &dose_g, &dose_y);
        if (strstr(parca, "vektor") && f == cikti) vektor = 1;
        if (strstr(parca, "paralel") && f == cikti) paralel = 1;
    }
    /* sinir cikarimi: ciktinin bir noktasi icin her fonksiyondan gereken goreli bolge */
    int kac[EF][4];
    for (int f = 0; f < nf; f++) { kac[f][0] = kac[f][2] = 1 << 20; kac[f][1] = kac[f][3] = -(1 << 20); }
    kac[cikti][0] = kac[cikti][1] = kac[cikti][2] = kac[cikti][3] = 0;
    ayak_izi(F[cikti].kok, 0, 0, kac);
    for (int f = 0; f < nf; f++) ayak[f] = (Pay){kac[f][0], kac[f][1], kac[f][2], kac[f][3]};
    o = stdout;
    vektor_mu_str = vektor ? "1" : "0";
    printf("/* halide.c ile uretildi. Algoritma: %s; zamanlama: %s\n", argv[1], argv[2]);
    for (int f = 0; f < nf; f++) if (f != cikti && ayak[f].x0 <= ayak[f].x1)
        printf("   sinir cikarimi: ciktinin (x, y) noktasi %s'den [x%+d, x%+d] x [y%+d, y%+d] istiyor\n", F[f].ad, ayak[f].x0, ayak[f].x1, ayak[f].y0, ayak[f].y1);
    printf("*/\n#include <stdlib.h>\n#include <arm_neon.h>\n#include <dispatch/dispatch.h>\n");
    printf("typedef struct { const float *in; int in_g; float *out; int G, Y; } Baglam;\n");
    /* tek bir dose (ya da dosesiz tum goruntu) icin govde */
    printf("static void dose_hesapla(const Baglam *b, int tx0, int tx1, int ty0, int ty1) {\n");
    printf("    const float *in_t = b->in; const int in_x0 = 0, in_y0 = 0, in_g = b->in_g;\n");
    printf("    (void)in_x0; (void)in_y0;\n");
    for (int f = 1; f < cikti; f++) {                    /* dosede hesaplanan ureticiler: dose + kenar payi */
        if (F[f].kip != 2) continue;
        char x0[64], x1[64], y0[64], y1[64];
        snprintf(x0, sizeof x0, "tx0 + %d", ayak[f].x0); snprintf(x1, sizeof x1, "tx1 + %d", ayak[f].x1);   /* dose [tx0, tx1) */
        snprintf(y0, sizeof y0, "ty0 + %d", ayak[f].y0); snprintf(y1, sizeof y1, "ty1 + %d", ayak[f].y1);
        fprintf(o, "    /* %s: dosede (compute_at), kenar payiyla */\n", F[f].ad);
        tampon_ac(f, x0, x1, y0, y1, "    ");
        hesap_dongusu(f, x0, x1, y0, y1, vektor, "    ");
    }
    for (int f = 1; f < cikti; f++) if (F[f].kip == 0)  /* kok ureticiler disarida hesaplandi */
        fprintf(o, "    extern float *%s_kt; extern int %s_kx0, %s_ky0, %s_kg;\n    const float *%s_t = %s_kt; const int %s_x0 = %s_kx0, %s_y0 = %s_ky0, %s_g = %s_kg;\n",
                F[f].ad, F[f].ad, F[f].ad, F[f].ad, F[f].ad, F[f].ad, F[f].ad, F[f].ad, F[f].ad, F[f].ad, F[f].ad, F[f].ad);
    fprintf(o, "    float *%s_t = b->out; const int %s_x0 = 0, %s_y0 = 0, %s_g = b->G;\n", F[cikti].ad, F[cikti].ad, F[cikti].ad, F[cikti].ad);
    hesap_dongusu(cikti, "tx0", "tx1", "ty0", "ty1", vektor, "    ");
    for (int f = 1; f < cikti; f++) if (F[f].kip == 2) fprintf(o, "    free(%s_t);\n", F[f].ad);
    printf("}\n");
    for (int f = 1; f < cikti; f++) if (F[f].kip == 0) printf("float *%s_kt; int %s_kx0, %s_ky0, %s_kg;\n", F[f].ad, F[f].ad, F[f].ad, F[f].ad);
    printf("static void satir_dose(void *bv, size_t i) {\n    const Baglam *b = bv;\n");
    if (dose_g) {
        printf("    int ty0 = (int)i * %d, ty1 = ty0 + %d < b->Y ? ty0 + %d : b->Y;\n", dose_y, dose_y, dose_y);
        printf("    for (int tx0 = 0; tx0 < b->G; tx0 += %d) dose_hesapla(b, tx0, tx0 + %d < b->G ? tx0 + %d : b->G, ty0, ty1);\n", dose_g, dose_g, dose_g);
    } else printf("    dose_hesapla(b, 0, b->G, (int)i, (int)i + 1);\n");
    printf("}\n");
    /* boru: kok ureticileri once, sonra dose satirlari (paralel ya da sirali) */
    printf("void boru(const float *in, int in_g, float *out, int G, int Y) {\n    Baglam b = {in, in_g, out, G, Y};\n");
    for (int f = 1; f < cikti; f++) {
        if (F[f].kip != 0) continue;
        char x0[64], x1[64], y0[64], y1[64];
        snprintf(x0, sizeof x0, "%d", ayak[f].x0); snprintf(x1, sizeof x1, "G + %d", ayak[f].x1);
        snprintf(y0, sizeof y0, "%d", ayak[f].y0); snprintf(y1, sizeof y1, "Y + %d", ayak[f].y1);
        fprintf(o, "    /* %s: kok (compute_root), butun gereken bolge */\n", F[f].ad);
        fprintf(o, "    { const float *in_t = in; const int in_x0 = 0, in_y0 = 0; (void)in_x0; (void)in_y0;\n");
        tampon_ac(f, x0, x1, y0, y1, "      ");
        hesap_dongusu(f, x0, x1, y0, y1, vektor, "      ");
        fprintf(o, "      %s_kt = %s_t; %s_kx0 = %s_x0; %s_ky0 = %s_y0; %s_kg = %s_g; }\n", F[f].ad, F[f].ad, F[f].ad, F[f].ad, F[f].ad, F[f].ad, F[f].ad, F[f].ad);
    }
    const char *nsatir = dose_g ? "(Y + %d - 1) / %d" : "Y";
    printf("    size_t n = "); printf(nsatir, dose_y, dose_y); printf(";\n");
    if (paralel) printf("    dispatch_apply_f(n, dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_HIGH, 0), &b, satir_dose);\n");
    else printf("    for (size_t i = 0; i < n; i++) satir_dose(&b, i);\n");
    for (int f = 1; f < cikti; f++) if (F[f].kip == 0) printf("    free(%s_kt);\n", F[f].ad);
    printf("}\n");
    return 0;
}
```

</details>

<details>
<summary>surucu.c</summary>

```c
/* surucu.c: uretilen boru()'yu bagimsiz yazilmis bir referansla karsilastirir ve olcer */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
void boru(const float *in, int in_g, float *out, int G, int Y);
enum { G = 4096, Y = 4096, P = 8 };
static double simdi(void) { struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec + t.tv_nsec * 1e-9; }
int main(void) {
    int ig = G + 2 * P;
    float *ib = malloc(sizeof(float) * ig * (Y + 2 * P)), *in = ib + P * ig + P;
    float *out = malloc(sizeof(float) * G * Y), *ref = malloc(sizeof(float) * G * Y), *bx = malloc(sizeof(float) * G * (Y + 2));
    unsigned s = 1;
    for (long i = 0; i < (long)ig * (Y + 2 * P); i++) { s = s * 1103515245u + 12345u; ib[i] = (float)(s >> 16 & 0xFFF) / 64; }
    for (int y = -1; y <= Y; y++) for (int x = 0; x < G; x++) {
        const float *r = in + (long)y * ig;
        bx[(long)(y + 1) * G + x] = ((r[x - 1] + r[x]) + r[x + 1]) / (float)3;
    }
    for (int y = 0; y < Y; y++) for (int x = 0; x < G; x++)
        ref[(long)y * G + x] = ((bx[(long)y * G + x] + bx[(long)(y + 1) * G + x]) + bx[(long)(y + 2) * G + x]) / (float)3;
    double en = 1e9;
    for (int t = 0; t < 7; t++) { double a = simdi(); boru(in, ig, out, G, Y); double b = simdi(); if (b - a < en) en = b - a; }
    printf("%6.1f ms  %s\n", en * 1e3, memcmp(out, ref, sizeof(float) * G * Y) ? "REFERANSTAN FARKLI" : "referansla bit bit ayni");
    return 0;
}
```

</details>

