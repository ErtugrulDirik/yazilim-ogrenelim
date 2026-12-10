---
title: "19.19 Otomatik ayarlama"
description: "Üreticinin seçemediği parametreleri ölçerek seçmek: ATLAS'ın ampirik yaklaşımı; NEON FMA'lı MR × NR yazmaç bloğu, k-açma, üç düzeyli önbellek döşemesi ve B paketlemesi olan parametreli bir matris çarpımı üreticisi; 51 mikro çekirdek ve 3 672 yapılandırmanın tamamının ölçülmesi; en iyi ile en kötü arasında 7 kat fark; aynı noktaların iki taramada 0,56 ile 4,21 kat arasında farklı ölçülmesi, verimlilik çekirdekleri, ısınma ve finalistleri yeniden ölçmenin gereği; rastgele aramanın 30 ölçümde en iyinin %13 altında kalması, ATLAS tarzı eksen eksen aramanın başlangıca bağlı olarak 53–79 ölçümde en iyiyi bulması ya da kaçırması; yazmaç yoğunluğuna dayalı bir modelin en iyinin %26 altında kalması ve 12 × 8 ile 8 × 12'nin aynı modelde 2 kat farklı çıkması; 6 × 12 çekirdeğin yeniden ölçümde 95 GFLOP/s'e ulaşması."
---

Bu fazın her bölümü, üreticinin karar veremediği bir yerde durdu. Ders 19.14'ün polihedral modeli hangi döşemelerin **yasal** olduğunu söyledi ama hangi boyun hızlı olduğunu söyleyemedi. Ders 19.17'de aynı işlem sayısındaki WHT ağaçları 27 kat farklı süre verdi. Ders 19.18'de en iyi Halide zamanlaması görüntü önbelleğe sığınca değişti. Bu kararlar makineye bağlı: önbellek boyları, yollu yapı, ön getiricinin davranışı, yazmaç sayısı, komut gecikmeleri, hatta çekirdeğin o anki sıcaklığı. Bunları bir modele koymak zor; **ölçmek** kolay.

**Otomatik ayarlama** (autotuning) bir üreticiyi bir arama döngüsüne koyuyor: parametreleri seç, kodu üret, derle, gerçek makinede çalıştır, süreyi ölç, tekrarla, en iyisini sakla. Fikir PHiPAC (Bilmes, Asanović, Chin ve Demmel, 1997) ve ATLAS ile (Whaley ve Dongarra, SC 1998) yerleşti; FFTW'nin planlayıcısı (Ders 19.16) ve SPIRAL'in araması (Ders 19.17) da aynı fikir. Bu ders bir matris çarpımı çekirdeği için bunu sıfırdan yapıyor.

---

## 1. Parametreli bir üretici

Ders 11.19'da bir matris çarpımını elle 300 kat hızlandırmıştık: döngü sırası, bloklama, yazmaçlarda tutulan bir mikro çekirdek, paketleme. Her adımda bir **sayı** seçmiştik: blok boyu, mikro çekirdeğin satır ve sütun sayısı. Burada o sayılar bir üreticinin parametreleri:

| parametre | anlamı | değerler |
| --- | --- | --- |
| MR × NR | yazmaçlarda tutulan `C` bloğu (NR 4'ün katı: NEON vektörleri) | MR ∈ {2, 4, 6, 8, 12}, NR ∈ {4, 8, 12, 16} |
| U | iç *k* döngüsünün açılma sayısı | 1, 2, 4 |
| KC | *k* yönünde önbellek bloğu | 64, 128, 256 |
| MC | *i* yönünde önbellek bloğu | 48, 96, 192, 384 |
| NC | *j* yönünde önbellek bloğu | 192, 384, 768 |
| paket | `B`'nin KC × NC panelini bitişik belleğe kopyalamak | evet, hayır |

Mikro çekirdek derleme anında üretiliyor (MR, NR ve U koda gömülü: her yazmaç ayrı bir değişken); önbellek blokları çalışma anı parametreleri. 32 NEON yazmacı sınırı (MR · NR / 4 birikeç + NR / 4 `B` vektörü + 1 yayın) bazı birleşimleri eliyor; geriye 51 mikro çekirdek ve toplam 3 672 yapılandırma kalıyor.

```c
/* cekirdek.c: parametreli matris carpimi mikro cekirdegi ureticisi (Ders 19.19).
   kullanim: cekirdek MR NR U > k.c
   C[MR x NR] blogu yazmaclarda tutulur; her k adiminda B'nin NR ogesi NR/4 vektor, A'nin MR ogesi yayinlanir;
   k dongusu U kez acilir. Uretilen fonksiyon: mikro(KC, A, lda, B, ldb, C, ldc) */
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char **argv) {
    if (argc != 4) { fprintf(stderr, "kullanim: cekirdek MR NR U\n"); return 2; }
    int MR = atoi(argv[1]), NR = atoi(argv[2]), U = atoi(argv[3]), V = NR / 4;
    int yazmac = MR * V + V + 1;
    if (NR % 4 || yazmac > 32) { fprintf(stderr, "gecersiz: %d yazmac (en cok 32)\n", yazmac); return 1; }
    printf("/* mikro cekirdek MR=%d NR=%d U=%d: %d birikec + %d B vektoru + 1 yayin = %d NEON yazmaci */\n", MR, NR, U, MR * V, V, yazmac);
    printf("#include <arm_neon.h>\nenum { MR = %d, NR = %d };\n", MR, NR);
    printf("static inline void mikro(int KC, const float *restrict A, int lda, const float *restrict B, int ldb, float *restrict C, int ldc) {\n");
    for (int i = 0; i < MR; i++) for (int v = 0; v < V; v++) printf("    float32x4_t c%d_%d = vld1q_f32(C + %d * ldc + %d);\n", i, v, i, 4 * v);
    printf("    int k = 0;\n    for (; k + %d <= KC; k += %d) {\n", U, U);
    for (int u = 0; u < U; u++) {
        printf("        {\n");                          /* her acilmis adim kendi kapsaminda */
        for (int v = 0; v < V; v++) printf("        float32x4_t b%d = vld1q_f32(B + (k + %d) * ldb + %d);\n", v, u, 4 * v);
        for (int i = 0; i < MR; i++) {
            printf("        { float32x4_t a = vdupq_n_f32(A[%d * lda + k + %d]);", i, u);
            for (int v = 0; v < V; v++) printf(" c%d_%d = vfmaq_f32(c%d_%d, a, b%d);", i, v, i, v, v);
            printf(" }\n");
        }
        printf("        }\n");
    }
    printf("    }\n    for (; k < KC; k++) {\n");
    for (int v = 0; v < V; v++) printf("        float32x4_t b%d = vld1q_f32(B + k * ldb + %d);\n", v, 4 * v);
    for (int i = 0; i < MR; i++) { printf("        { float32x4_t a = vdupq_n_f32(A[%d * lda + k]);", i); for (int v = 0; v < V; v++) printf(" c%d_%d = vfmaq_f32(c%d_%d, a, b%d);", i, v, i, v, v); printf(" }\n"); }
    printf("    }\n");
    for (int i = 0; i < MR; i++) for (int v = 0; v < V; v++) printf("    vst1q_f32(C + %d * ldc + %d, c%d_%d);\n", i, 4 * v, i, v);
    printf("}\n");
    return 0;
}
```

```text
$ ./cekirdek 6 12 2 | head -1
/* mikro cekirdek MR=6 NR=12 U=2: 18 birikec + 3 B vektoru + 1 yayin = 22 NEON yazmaci */
```

Ölçüm programı mikro çekirdeği dışarıdaki döngülere (GotoBLAS'ın beş döngülü yapısı, Ders 11.19) yerleştiriyor, her önbellek parametresi birleşimini beşer kez çalıştırıp en iyisini alıyor ve sonucu bir referansla karşılaştırıyor:

```c
/* C += A B, N x N; jc / kc / ic onbellek bloklari, jr / ir mikro bloklar; paket: B'nin KC x NC paneli bitisik */
static void carp(int N, const float *A, const float *B, float *C, int KC, int MC, int NC, int paket, float *P) {
    for (int jc = 0; jc < N; jc += NC)
        for (int kc = 0; kc < N; kc += KC) {
            int kb = kc + KC < N ? KC : N - kc, nb = jc + NC < N ? NC : N - jc;
            const float *Bp = B + (long)kc * N + jc; int ldb = N;
            if (paket) {                                  /* B panelini mikro sutun serileri halinde paketle */
                for (int jr = 0; jr < nb; jr += NR)
                    for (int k = 0; k < kb; k++) memcpy(P + (long)jr * kb + k * NR, B + (long)(kc + k) * N + jc + jr, NR * sizeof(float));
            }
            for (int ic = 0; ic < N; ic += MC) {
                int mb = ic + MC < N ? MC : N - ic;
                for (int jr = 0; jr < nb; jr += NR)
                    for (int ir = 0; ir < mb; ir += MR) {
                        const float *b = paket ? P + (long)jr * kb : Bp + jr;
                        mikro(kb, A + (long)(ic + ir) * N + kc, N, b, paket ? NR : ldb, C + (long)(ic + ir) * N + jc + jr, N);
                    }
            }
        }
}
```

`tara.sh` 51 çekirdeği üretip derliyor ve her birini 72 önbellek yapılandırmasıyla, *N* = 768'de ölçüyor. Toplam yaklaşık altı dakika. 3 672 yapılandırmanın hepsi doğru sonuç verdi.

## 2. Uzay

| MR × NR | en iyi GFLOP/s |
| --- | --- |
| 6 × 12 | 82,5 |
| 4 × 16 | 81,2 |
| 12 × 8 | 75,5 |
| 8 × 8 | 70,7 |
| 6 × 16 | 65,3 |
| 4 × 12 | 65,0 |
| 6 × 8 | 62,4 |
| 8 × 12 | 59,0 |
| 12 × 4 | 52,6 |
| 4 × 8 | 50,0 |
| 2 × 16 | 47,2 |
| 4 × 4 | 34,1 |
| 2 × 4 | 24,6 |

(Her mikro çekirdek boyu için U ve önbellek parametrelerinin en iyisi.) Bütün uzayda en iyi 82,5, ortalama 43,2, en kötü 12,2 GFLOP/s: 7 kat fark. En iyi tek yapılandırma 6 × 12, U = 2, KC = 64, MC = 48, NC = 768, paketli.

Uzayın en ilginç özelliği **düzensizliği**. 12 × 8 ile 8 × 12 aynı sayıda birikeç (24) ve aynı aritmetik yoğunluk taşıyor ama 75,5 ve 59,0. 8 × 12'nin her *k* adımında üç `B` vektörü yüklenip sekiz yayınla çarpılıyor; 12 × 8'de iki vektör ve on iki yayın; hangisinin iyi olduğu, yükleme birimlerinin ve FMA birimlerinin sayısına, yazmaç yeniden adlandırmanın sınırlarına, derleyicinin zamanlamasına bağlı. U = 2 ortalamada en iyi, ama 8 × 12'de U = 2, U = 1'den kötü (yazmaç baskısı ve taşmalar). KC = 64 ortalamada en iyi, ama her çekirdekte değil. Bu uzay "bir parametreyi artırınca hız artar" gibi tek yönlü bir yapıya sahip değil.

## 3. Ölçüm gürültüsü

Bu ders yazılırken tarama iki kez yapıldı. İlkinde en iyi 78,2, en kötü 6,0 GFLOP/s çıktı. En kötü yapılandırmayı ayrıca ölçünce 25,4; en iyisini ayrıca ölçünce 92–95. Aynı 3 672 noktanın iki taramadaki değerlerinin oranı ortalama 1,03 ama **0,56 ile 4,21** arasında. Üç sebep:

- **Heterojen çekirdekler.** M2'nin dört performans ve dört verimlilik çekirdeği var; verimlilik çekirdekleri 3–4 kat yavaş. macOS bir süreci istediği çekirdeğe koyuyor; ilk taramada bazı ölçümler verimlilik çekirdeğine düştü (6,0'a karşı 25,4 tam bu oran). İkinci taramada ölçüm süreci kendini en yüksek hizmet kalitesi sınıfına (`QOS_CLASS_USER_INTERACTIVE`) koydu ve ölçümler beşer kez tekrarlandı.
- **Isınma.** Altı dakika boyunca tek çekirdekte FMA yükü çip sıcaklığını ve saat hızını değiştiriyor: taramadaki 82,5'lik nokta, soğuk bir çalıştırmada 94–95.
- **Arka plan işleri.** İşletim sisteminin, editörün, indeksleyicinin aynı çekirdekleri paylaşması.

Bu yüzden ciddi her ayarlayıcı, aramanın sonunda **finalistleri yeniden ölçüyor**:

| yapılandırma | taramada | yeniden (3 kez) | *N* = 1536 |
| --- | --- | --- | --- |
| 6 × 12, U2, 64/48/768, paket | 82,5 | 94,3 / 94,8 / 94,1 | 82,9 |
| 4 × 16, U2, 64/48/768, paket | 81,2 | 92,6 / 93,1 / 92,2 | 78,7 |
| 4 × 16, U2, 64/96/768 | 79,8 | 89,4 / 90,1 / 88,6 | 69,8 |
| 6 × 12, U2, 64/48/192, paket | 79,8 | 93,9 / 94,5 / 91,8 | 78,8 |
| 6 × 12, U2, 128/48/768, paket | 79,7 | 95,2 / 95,0 / 94,8 | 79,9 |
| 6 × 12, U2, 64/48/384, paket | 79,5 | 93,8 / 86,9 / 93,2 | 83,8 |
| 6 × 12, U2, 64/48/768 | 79,0 | 90,5 / 91,3 / 90,6 | 72,8 |
| 4 × 16, U2, 64/96/192, paket | 78,9 | 84,2 / 87,1 / 80,7 | 72,8 |

Sıralama büyük ölçüde korunuyor (6 × 12 ve paketleme hep önde), ama ilk sıradaki ile beşinci arasındaki fark gürültünün içinde. Yeniden ölçümde 6 × 12 çekirdek 95 GFLOP/s'e çıkıyor: Ders 11.19'da elle, `A` ve `B`'nin ikisini de paketleyerek ulaştığımız 97,5'e çok yakın, ve buradaki üretici yalnızca `B`'yi paketliyor. *N* = 1536'da en iyi yapılandırma değişiyor (NC = 384): ayarlanmış parametreler problem boyuna da bağlı. ATLAS bu yüzden kurulduğu makinede, tipik boylarda ayarlıyor; FFTW'nin planları her boy için ayrı saklanıyor.

## 4. Arama stratejileri

3 672 noktanın hepsini ölçmek altı dakika sürdü. Uzay büyüdükçe (daha çok parametre, daha çok değer) bu imkânsızlaşıyor. Ölçülmüş tablo üzerinde, gerçekte ölçmeden, arama stratejilerini karşılaştıralım (`strateji.c`):

```c
/* eksen eksen arama (ATLAS tarzi): her parametreyi digerleri sabitken en iyiye getir; iyilesme durana kadar */
static void eksen(const int *bas, const char *ad) {
    int q[7]; memcpy(q, bas, sizeof q);
    long say = 0; double en = deger(q, &say);
    int iyilesti = 1, tur = 0;
    while (iyilesti) {
        iyilesti = 0; tur++;
        for (int ek = 0; ek < 6; ek++) {                  /* eksenler: (MR,NR) birlikte, U, KC, MC, NC, paket */
            int en_q[7]; memcpy(en_q, q, sizeof q);
            for (int i = 0; i < n; i++) {
                const int *p = T[i].p; int uyar = 1;
                for (int j = 0; j < 7; j++) {
                    int serbest = ek == 0 ? (j == 0 || j == 1) : j == ek + 1;
                    if (!serbest && p[j] != q[j]) { uyar = 0; break; }
                }
                if (!uyar || esit(p, q)) continue;
                say++;
                if (T[i].g > en) { en = T[i].g; memcpy(en_q, p, sizeof en_q); iyilesti = 1; }
            }
            memcpy(q, en_q, sizeof q);
        }
    }
    printf("  %-34s %5ld olcum, %d tur -> %.2f GFLOP/s  (%dx%d U%d KC=%d MC=%d NC=%d paket=%d)\n", ad, say, tur, en, q[0], q[1], q[2], q[3], q[4], q[5], q[6]);
}
```

```text
$ ./strateji
tablo: 3672 yapilandirma, en iyi 82.54, ortalama 43.23, en kotu 12.23 GFLOP/s
rastgele arama (1000 deneme ortalamasi):
    10 olcum: ortalama en iyi 66.55 GFLOP/s, en iyinin %5'i icinde: %4
    30 olcum: ortalama en iyi 71.85 GFLOP/s, en iyinin %5'i icinde: %10
   100 olcum: ortalama en iyi 76.02 GFLOP/s, en iyinin %5'i icinde: %28
   300 olcum: ortalama en iyi 78.55 GFLOP/s, en iyinin %5'i icinde: %62
  1000 olcum: ortalama en iyi 80.46 GFLOP/s, en iyinin %5'i icinde: %96
eksen eksen arama:
  baslangic 4x8 U1 128/96/384/0         53 olcum, 2 tur -> 74.58 GFLOP/s  (12x8 U1 KC=64 MC=48 NC=192 paket=1)
  baslangic 2x4 U1 64/48/192/0          53 olcum, 2 tur -> 74.58 GFLOP/s  (12x8 U1 KC=64 MC=48 NC=192 paket=1)
  baslangic 12x4 U4 256/384/768/1       79 olcum, 3 tur -> 82.54 GFLOP/s  (6x12 U2 KC=64 MC=48 NC=768 paket=1)
model guduml secim (Yotov ve dig. 2005 tarzi):
  12x8 (yogunluk 4.80), U2, KC=256, MC=384, NC=768, paket: 60.92 GFLOP/s
  8x12 (yogunluk 4.80), U2, KC=256, MC=384, NC=768, paket: 33.67 GFLOP/s
  6x16 (yogunluk 4.36), U2, KC=256, MC=384, NC=768, paket: 43.80 GFLOP/s
```

**Rastgele arama** şaşırtıcı derecede iyi: 30 ölçümde (uzayın %0,8'i) ortalama 71,9, en iyinin %13 altında; 300 ölçümde %5'e yaklaşıyor. Bergstra ve Bengio'nun (2012) hiperparametre araması için gösterdiği gibi, iyi bölgeler uzayda yeterince geniş olduğunda rastgele örnekleme ızgaradan verimli.

**Eksen eksen arama** (ATLAS'ın yaptığı: önce mikro çekirdek, sonra açma, sonra önbellek blokları; her birini diğerleri sabitken en iyiye getir, iyileşme durana kadar tekrarla) 53–79 ölçümde bitiyor, ama sonuç **başlangıca bağlı**: iki başlangıçtan 74,6'ya (12 × 8, yerel bir en iyi), birinden gerçek en iyiye (82,5) ulaştı. Parametreler bağımsız olsaydı tek bir tur yeterdi; burada mikro çekirdeğin en iyi açması önbellek bloklarına, onlar da çekirdeğe bağlı.

**Model güdümlü seçim**: Yotov, Li, Ren ve diğerleri ("Is Search Really Necessary to Generate High-Performance BLAS?", *Proceedings of the IEEE* 2005), ATLAS'ın parametrelerini aramadan, makinenin önbellek ve yazmaç bilgisinden hesaplayan bir model kurup çoğu makinede aramaya yakın sonuç aldı. Buradaki basit model (yazmaç sınırı altında MR · NR / (MR + NR) aritmetik yoğunluğunu en büyük yap; KC'yi A ve B mikro panelleri L1'in yarısına sığacak en büyük değer seç; MC, NC en büyük; paketle) 12 × 8'i seçti ve 60,9 GFLOP/s'te, en iyinin %26 altında kaldı. Aynı yoğunluktaki 8 × 12 ise 33,7: model ikisini ayırt edemiyor, makine 2 kat ayırt ediyor. Modeller arama uzayını **budamak** için çok değerli (iyi bir başlangıç, kötü bölgeleri dışlamak), ama son yüzdeleri genellikle ölçüm buluyor.

Pratikte stratejiler birleşiyor: bir model ya da bilinen iyi bir nokta başlangıç oluyor, ardından yerel arama ya da rastgele örnekleme, en sonda finalistlerin yeniden ölçümü. Halide'in ve TVM'in otomatik zamanlayıcıları (Ders 19.18) bu döngüye bir de **öğrenilen** maliyet modeli ekliyor: ölçülmüş noktalarla eğitilen bir model, henüz ölçülmemiş adayları sıralayıp yalnızca en umut verici olanların derlenip çalıştırılmasını sağlıyor.

## 5. Ayarlamanın yeri

| Sistem | Ne ayarlanıyor | Nasıl |
| --- | --- | --- |
| **ATLAS** (1998) | BLAS çekirdeklerinin blok boyları, açma, gecikme gizleme | kurulum sırasında eksen eksen ampirik arama, saatler |
| **FFTW** planlayıcısı | DFT'nin codelet'lere bölünüşü | çalışma anında ölçerek dinamik programlama (`FFTW_MEASURE`, `FFTW_PATIENT`) |
| **SPIRAL** | kural ağaçları | dinamik programlama ve evrimsel arama |
| **OpenTuner** (Ansel ve diğ., 2014) | genel amaçlı | çok kollu haydut (multi-armed bandit) ile birden fazla arama tekniğini karıştırmak |
| **Halide** / **TVM** | zamanlamalar | ağaç araması + öğrenilen maliyet modeli |
| **CUTLASS**, **Triton** | GPU çekirdeklerinin döşeme boyları | çekirdek başlatılırken ölçüm (`autotune` dekoratörü) |

Otomatik ayarlama bu fazın "arama" aracının en pratik hali: arama uzayı ne süper optimizasyondaki gibi komut dizileri ne sentezdeki gibi programlar, yalnızca bir avuç sayı. Ama makinenin karmaşıklığı, o birkaç sayının değerini hiçbir modelin tam söyleyemeyeceği kadar büyük.

---

## Alıştırmalar

**1** – `cekirdek 12 8 2` ile `cekirdek 8 12 2`'nin ürettiği kodları karşılaştır. Her *k* adımında kaç yükleme, kaç yayın (`vdupq_n_f32`) ve kaç FMA var? `cc -O3 -S` ile ürettiği assembly'de yazmaç taşması (`str`/`ldr` ile yığına) var mı?

**2** – Rastgele aramada 30 ölçümle %10, 100 ölçümle %28 olasılıkla en iyinin %5'ine girildi. Uzayda en iyinin %5'i içinde kaç yapılandırma var? (İpucu: *k* ölçümde en az birinin bu kümeden olma olasılığı 1 − (1 − *q*)ᵏ.)

**3** – Gürültülü ölçümlerle en iyi yapılandırmayı seçmenin istatistiksel bir yolunu öner. Kaç tekrar, hangi özet (en küçük, ortanca, ortalama)?

**4** – `A`'yı da paketlemek (MR × KC'lik mikro paneller halinde) neden yardımcı olur? Üreticiye bir parametre olarak eklersen arama uzayı nasıl değişir?

<details>
<summary>Cevaplar</summary>

**1** – 12 × 8: her *k* adımında 2 `B` yüklemesi, 12 yayın (her biri `A`'dan bir skaler yükleme + `dup`), 24 FMA. 8 × 12: 3 `B` yüklemesi, 8 yayın, 24 FMA. Kâğıt üstünde ikincisi daha az yükleme yapıyor. Ama U = 2'de 24 birikeç, açılmış iki adımın 6 `B` vektörü ve yayınlar 32 yazmacı aşıyor. Assembly'de yığına `q` yazmacı yazan ve okuyan komutları sayınca:

```text
12 8 2: yigin q-yazmac erisimi 12
8 12 2: yigin q-yazmac erisimi 110
6 12 2: yigin q-yazmac erisimi 10
8 12 1: yigin q-yazmac erisimi 11
```

10–12'lik taban, fonksiyon girişinde saklanması gereken yazmaçlar; 8 × 12, U = 2'deki 110, iç döngüdeki **taşmalar**. Aynı "yoğunluk", çok farklı bir mikro mimari davranış; U = 1'de taşma yok ve 8 × 12 59'a çıkıyor.

**2** – 1 − (1 − *q*)³⁰ = 0,10 ⇒ *q* ≈ 0,0035; 1 − (1 − *q*)¹⁰⁰ = 0,28 ⇒ *q* ≈ 0,0033. Uzayın yaklaşık %0,34'ü, yani 3 672'de 12–13 yapılandırma en iyinin %5'i içinde. Rastgele aramanın verimi tamamen bu orana bağlı: iyi bölge küçüldükçe gereken ölçüm sayısı ters orantılı büyüyor.

**3** – Her finalisti birkaç bağımsız süreçte (farklı zamanlarda, çekirdek ataması rastgelelensin diye) ölç; her sürecin içinde birkaç tekrarın **en küçüğünü** al (gürültü hep süreyi artırır, azaltmaz: en küçük, gerçeğe en yakın), süreçler arasında **ortancayı** kullan. İki yapılandırmanın farkı, tekrarların yayılımından (ör. çeyrekler arası aralık) küçükse eşit kabul et ve daha basit olanı seç. Ders 22.8'in deney tasarımı bölümü bunu ayrıntılı ele alıyor.

**4** – Paketlenmemiş `A`'da mikro çekirdek MR farklı satırdan, `lda` = *N* adımla okuyor: her satır ayrı bir önbellek satırı ve büyük *N*'de TLB kaçırmaları. Paketlenince MR × KC'lik panel bitişik; her *k* adımında MR ardışık float. Bu bir ikili parametre daha, uzay iki katına çıkar (7 344); ama paketli `A` ile bazı MC değerleri anlamsızlaşır (MC, paketleme tamponunun boyunu belirler). Gerçek ayarlayıcılar parametreler arasındaki bu tür kısıtları (geçersiz birleşimleri) baştan eleyerek uzayı küçültüyor.

</details>

---

## Kaynaklar

- R. Clint Whaley ve Jack J. Dongarra, "Automatically Tuned Linear Algebra Software", *SC* 1998.
- R. Clint Whaley, Antoine Petitet ve Jack J. Dongarra, "Automated Empirical Optimizations of Software and the ATLAS Project", *Parallel Computing* 27(1–2), 2001.
- Jeff Bilmes, Krste Asanović, Chee-Whye Chin ve James Demmel, "Optimizing Matrix Multiply using PHiPAC", *ICS* 1997.
- Kamen Yotov, Xiaoming Li, Gang Ren, María Jesús Garzarán, David Padua, Keshav Pingali ve Paul Stodghill, "Is Search Really Necessary to Generate High-Performance BLAS?", *Proceedings of the IEEE* 93(2), 2005.
- Kazushige Goto ve Robert A. van de Geijn, "Anatomy of High-Performance Matrix Multiplication", *ACM TOMS* 34(3), 2008.
- James Bergstra ve Yoshua Bengio, "Random Search for Hyper-Parameter Optimization", *JMLR* 13, 2012.
- Jason Ansel ve diğerleri, "OpenTuner: An Extensible Framework for Program Autotuning", *PACT* 2014.

**Sıradaki ders:** Hesap yapan üretici. Ders 5.14'ün sabite bölme sihirli sayılarını her bölen için bir teoremden hesaplayan ve gerekçesini çıktıya yazan araç.

---

## Ek: olcum.c ve strateji.c

<details>
<summary>olcum.c</summary>

```c
/* olcum.c: bir mikro cekirdegi (k.c) butun onbellek parametreleriyle olcer (Ders 19.19).
   cikti satiri: MR NR U KC MC NC paket GFLOP/s dogru_mu */
#include <math.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <pthread.h>
#include "k.c"
static double simdi(void) { struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec + t.tv_nsec * 1e-9; }
static int U_;
/* C += A B, N x N; jc / kc / ic onbellek bloklari, jr / ir mikro bloklar; paket: B'nin KC x NC paneli bitisik */
static void carp(int N, const float *A, const float *B, float *C, int KC, int MC, int NC, int paket, float *P) {
    for (int jc = 0; jc < N; jc += NC)
        for (int kc = 0; kc < N; kc += KC) {
            int kb = kc + KC < N ? KC : N - kc, nb = jc + NC < N ? NC : N - jc;
            const float *Bp = B + (long)kc * N + jc; int ldb = N;
            if (paket) {                                  /* B panelini mikro sutun serileri halinde paketle */
                for (int jr = 0; jr < nb; jr += NR)
                    for (int k = 0; k < kb; k++) memcpy(P + (long)jr * kb + k * NR, B + (long)(kc + k) * N + jc + jr, NR * sizeof(float));
            }
            for (int ic = 0; ic < N; ic += MC) {
                int mb = ic + MC < N ? MC : N - ic;
                for (int jr = 0; jr < nb; jr += NR)
                    for (int ir = 0; ir < mb; ir += MR) {
                        const float *b = paket ? P + (long)jr * kb : Bp + jr;
                        mikro(kb, A + (long)(ic + ir) * N + kc, N, b, paket ? NR : ldb, C + (long)(ic + ir) * N + jc + jr, N);
                    }
            }
        }
}
int main(int argc, char **argv) {
    /* macOS: olcumu performans cekirdeklerine yonlendir (verimlilik cekirdekleri 3-4 kat yavas) */
    pthread_set_qos_class_self_np(QOS_CLASS_USER_INTERACTIVE, 0);
    int N = argc > 1 ? atoi(argv[1]) : 512;
    U_ = argc > 2 ? atoi(argv[2]) : 0;
    const char *tek = argc > 3 ? argv[3] : NULL;          /* "KC MC NC paket": yalniz bu yapilandirma */
    float *A = aligned_alloc(64, sizeof(float) * N * N), *B = aligned_alloc(64, sizeof(float) * N * N);
    float *C = aligned_alloc(64, sizeof(float) * N * N), *R = aligned_alloc(64, sizeof(float) * N * N);
    float *P = aligned_alloc(64, sizeof(float) * N * 1024 + 64);
    for (long i = 0; i < (long)N * N; i++) { A[i] = (float)((i * 7) % 13) / 13; B[i] = (float)((i * 5) % 11) / 11; }
    memset(R, 0, sizeof(float) * N * N);                   /* referans: ikj */
    for (int i = 0; i < N; i++) for (int k = 0; k < N; k++) { float a = A[(long)i * N + k]; for (int j = 0; j < N; j++) R[(long)i * N + j] += a * B[(long)k * N + j]; }
    int KCs[] = {64, 128, 256, 512}, MCs[] = {48, 96, 192, 384}, NCs[] = {192, 384, 768}, kas[4], mas[4], nas[3];
    int nk = 4, nm = 4, nn = 3, np = 2;
    if (tek) { sscanf(tek, "%d %d %d %d", &kas[0], &mas[0], &nas[0], &np); nk = nm = nn = 1; np = np ? 2 : 1; }
    for (int a = 0; a < nk; a++) for (int b = 0; b < nm; b++) for (int c = 0; c < nn; c++) for (int pk = (tek ? np - 1 : 0); pk < np; pk++) {
        int KC = tek ? kas[0] : KCs[a], MC = tek ? mas[0] : MCs[b], NC = tek ? nas[0] : NCs[c];
        if (MC % MR || NC % NR || N % MC || N % NC || N % KC) continue;
        double en = 1e9; int dogru = 1;
        for (int t = 0; t < 5; t++) {
            memset(C, 0, sizeof(float) * N * N);
            double s0 = simdi(); carp(N, A, B, C, KC, MC, NC, pk, P); double s1 = simdi();
            if (s1 - s0 < en) en = s1 - s0;
            if (!t) for (long i = 0; i < (long)N * N; i++) if (fabsf(C[i] - R[i]) > 1e-3f * fabsf(R[i]) + 1e-3f) { dogru = 0; break; }
        }
        printf("%d %d %d %d %d %d %d %.2f %d\n", MR, NR, U_, KC, MC, NC, pk, 2.0 * N * N * N / en * 1e-9, dogru);
    }
    return 0;
}
```

</details>

<details>
<summary>strateji.c</summary>

```c
/* strateji.c: olculmus tablo uzerinde arama stratejilerini karsilastirir (Ders 19.19).
   her satir: MR NR U KC MC NC paket GFLOP/s dogru */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
typedef struct { int p[7]; double g; } Nokta;
static Nokta T[8192]; static int n;
static int esit(const int *a, const int *b) { return !memcmp(a, b, 7 * sizeof *a); }
static double deger(const int *q, long *sayac) {        /* tabloda varsa olculmus deger; yoksa -1 */
    for (int i = 0; i < n; i++) if (esit(T[i].p, q)) { (*sayac)++; return T[i].g; }
    return -1;
}
static unsigned long long s = 88172645463325252ull;
static unsigned r(unsigned m) { s ^= s << 13; s ^= s >> 7; s ^= s << 17; return (unsigned)(s % m); }
/* eksen eksen arama (ATLAS tarzi): her parametreyi digerleri sabitken en iyiye getir; iyilesme durana kadar */
static void eksen(const int *bas, const char *ad) {
    int q[7]; memcpy(q, bas, sizeof q);
    long say = 0; double en = deger(q, &say);
    int iyilesti = 1, tur = 0;
    while (iyilesti) {
        iyilesti = 0; tur++;
        for (int ek = 0; ek < 6; ek++) {                  /* eksenler: (MR,NR) birlikte, U, KC, MC, NC, paket */
            int en_q[7]; memcpy(en_q, q, sizeof q);
            for (int i = 0; i < n; i++) {
                const int *p = T[i].p; int uyar = 1;
                for (int j = 0; j < 7; j++) {
                    int serbest = ek == 0 ? (j == 0 || j == 1) : j == ek + 1;
                    if (!serbest && p[j] != q[j]) { uyar = 0; break; }
                }
                if (!uyar || esit(p, q)) continue;
                say++;
                if (T[i].g > en) { en = T[i].g; memcpy(en_q, p, sizeof en_q); iyilesti = 1; }
            }
            memcpy(q, en_q, sizeof q);
        }
    }
    printf("  %-34s %5ld olcum, %d tur -> %.2f GFLOP/s  (%dx%d U%d KC=%d MC=%d NC=%d paket=%d)\n", ad, say, tur, en, q[0], q[1], q[2], q[3], q[4], q[5], q[6]);
}
int main(void) {
    FILE *f = fopen("tablo.txt", "r");
    Nokta x;
    while (fscanf(f, "%d %d %d %d %d %d %d %lf %*d", &x.p[0], &x.p[1], &x.p[2], &x.p[3], &x.p[4], &x.p[5], &x.p[6], &x.g) == 8) T[n++] = x;
    fclose(f);
    int eniyi = 0; double ort = 0;
    for (int i = 0; i < n; i++) { if (T[i].g > T[eniyi].g) eniyi = i; ort += T[i].g; }
    printf("tablo: %d yapilandirma, en iyi %.2f, ortalama %.2f, en kotu ", n, T[eniyi].g, ort / n);
    double kotu = 1e9; for (int i = 0; i < n; i++) if (T[i].g < kotu) kotu = T[i].g; printf("%.2f GFLOP/s\n", kotu);
    printf("rastgele arama (1000 deneme ortalamasi):\n");
    int butce[] = {10, 30, 100, 300, 1000};
    for (int b = 0; b < 5; b++) {
        double top = 0; int yakin = 0;
        for (int d = 0; d < 1000; d++) {
            double en = 0;
            for (int k = 0; k < butce[b]; k++) { double g = T[r(n)].g; if (g > en) en = g; }
            top += en; yakin += en >= 0.95 * T[eniyi].g;
        }
        printf("  %4d olcum: ortalama en iyi %.2f GFLOP/s, en iyinin %%5'i icinde: %%%.0f\n", butce[b], top / 1000, yakin / 10.0);
    }
    printf("eksen eksen arama:\n");
    int v1[7] = {4, 8, 1, 128, 96, 384, 0}, v2[7] = {2, 4, 1, 64, 48, 192, 0}, v3[7] = {12, 4, 4, 256, 384, 768, 1};
    eksen(v1, "baslangic 4x8 U1 128/96/384/0");
    eksen(v2, "baslangic 2x4 U1 64/48/192/0");
    eksen(v3, "baslangic 12x4 U4 256/384/768/1");
    /* model: yazmac siniri altinda MR*NR/(MR+NR) en buyuk; KC: A ve B mikro panelleri L1'in yarisina; MC, NC en buyuk; paketle */
    printf("model guduml secim (Yotov ve dig. 2005 tarzi):\n");
    int ms[][2] = {{12, 8}, {8, 12}, {6, 16}};
    for (int m = 0; m < 3; m++) {
        int MR = ms[m][0], NR = ms[m][1], KC = 64;
        while (KC * 2 * (MR + NR) * 4 <= 64 * 1024 && KC * 2 <= 256) KC *= 2;
        int q[7] = {MR, NR, 2, KC, 384, 768, 1};
        long say = 0;
        double g = deger(q, &say);
        printf("  %dx%d (yogunluk %.2f), U2, KC=%d, MC=384, NC=768, paket: %.2f GFLOP/s\n", MR, NR, (double)MR * NR / (MR + NR), KC, g);
    }
    return 0;
}
```

</details>

