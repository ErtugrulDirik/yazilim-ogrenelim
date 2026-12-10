---
title: "19.1 Türetilmiş kod fikri"
description: "Elle yazılmış kod ile matematiksel bir tanımdan türetilen kodun farkı: x^n için tanımdan (14 çarpma), kuraldan (ikili yöntem, 6 çarpma) ve aramadan (en kısa toplama zinciri, 5 çarpma) üç ayrı C fonksiyonu üreten küçük bir araç; Clang'ın aynı döngü için 8 çarpma üretmesi; 191, 379 ve 607'nin ikili yöntemde neden kaybettiği ve aramanın bedeli; türetmenin üç aracı (kural, arama, çözücü); FFTW, SPIRAL, Halide, ATLAS ve diğer gerçek üreticilerin haritası; türetilmiş kodun doğruluğunun nereden geldiği."
---

Faz 18'de yazdığımız üreticilerin hepsi bir **çeviri** yapıyordu: bir insan durum makinesini, mesaj biçimini ya da düzenli ifadeyi DSL'de yazıyordu, üretici onu C'ye çeviriyordu. Çıktının her satırı girdideki bir şeye karşılık geliyordu ve en iyi çıktıyı bulmak hâlâ insanın işiydi: hangi durumların birleşeceğine, hangi tablonun sıkıştırılacağına aracın yazarı karar veriyordu.

Bu fazda kodu bir insan yazmıyor; bir **matematiksel tanımdan** bir kural sistemi, bir arama ya da bir çözücü **türetiyor**. Girdi "ne hesaplanacağını" söylüyor (bir DFT, bir matris çarpımı, `x/7`, `sin x`), çıktı ise o hesabın, insanın elle bulamayacağı kadar çok seçenek arasından seçilmiş bir uygulaması. Faz 6 (cebir, kafesler, tamsayı lineer cebiri), Faz 12 (cebirsel hesaplama) ve Faz 17 (semantik) burada birleşiyor.

---

## 1. Bir tanım, üç türetme

En küçük örnekle başlayalım: `x^n`'i hesaplayan bir C fonksiyonu, `n` derleme zamanında biliniyor. Tanım belli:

$$
x^n = \underbrace{x \cdot x \cdots x}_{n \text{ tane}}
$$

Soru, bu tanımı **en az çarpmayla** hesaplayan bir dizi bulmak. Her ara sonuç daha önceki iki ara sonucun çarpımı olabildiği için, bu bir **toplama zinciri** problemi: üsler 1'den başlayıp her adımda önceki iki üssün toplamı olan bir dizi, `n`'de bitmeli (Knuth, *TAOCP* Cilt 2, §4.6.3). `x^15` için:

```text
saf     1 2 3 4 5 6 7 8 9 10 11 12 13 14 15    14 carpma
ikili   1 2 3 6 7 14 15                         6 carpma
en kisa 1 2 4 5 10 15                           5 carpma
```

Üç satır üç farklı **türetme aracından** geliyor:

- **Tanımdan:** `x^n = x · x^(n-1)`. Doğru ama `n − 1` çarpma.
- **Kurallardan:** `x^(2k) = (x^k)²` ve `x^(2k+1) = x · x^(2k)`. İki yeniden yazma kuralı; `n`'nin bitlerini soldan sağa okuyarak her bitte bir kare ve bit 1 ise bir çarpma. Yaklaşık `log₂ n + popcount(n)` çarpma (Faz 5'in popcount'u burada bir **maliyet** formülü).
- **Aramadan:** bütün toplama zincirleri arasında en kısasını bulmak. Kural yok; yalnızca "geçerli bir zincir nedir" tanımı ve bir arama.

`us` aracı üçünü de uyguluyor ve her biri için C kodu üretiyor:

```c
/* us.c: x^n icin carpma dizisini uc yoldan turetir ve C kodu uretir (Ders 19.1).
   kullanim: us tablo | us c n {saf|ikili|zincir} */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* bir toplama zinciri: 1 = a0 < a1 < ... < ar = n, her ai = aj + ak (j, k < i) */
static int zincir[64], uzunluk;

static int saf(int n) {                       /* tanimdan: x^n = x * x^(n-1) */
    uzunluk = 0; zincir[0] = 1;
    for (int i = 2; i <= n; i++) zincir[++uzunluk] = i;
    return uzunluk;
}
static int ikili(int n) {                     /* kurallardan: x^2k = (x^k)^2, x^(2k+1) = x * x^2k */
    int bit = 31; while (!(n >> bit & 1)) bit--;
    uzunluk = 0; zincir[0] = 1; int a = 1;
    for (bit--; bit >= 0; bit--) {
        a *= 2; zincir[++uzunluk] = a;
        if (n >> bit & 1) { a += 1; zincir[++uzunluk] = a; }
    }
    return uzunluk;
}
/* aramadan: en kisa toplama zinciri, yinelemeli derinlestirme */
static long dugum;
static int ara(int i, int sinir, int n) {
    dugum++;
    if (zincir[i] == n) { uzunluk = i; return 1; }
    if (i == sinir) return 0;
    if ((long)zincir[i] << (sinir - i) < n) return 0;   /* her adimda en fazla ikiye katlanir */
    for (int j = i; j >= 0; j--)                          /* buyuk toplamlar once */
        for (int k = j; k >= 0; k--) {
            int t = zincir[j] + zincir[k];
            if (t <= zincir[i]) break;                    /* artan zincir */
            if (t > n) continue;
            zincir[i + 1] = t;
            if (ara(i + 1, sinir, n)) return 1;
        }
    return 0;
}
static int en_kisa(int n) {
    zincir[0] = 1; dugum = 0;
    for (int s = 0;; s++) if (ara(0, s, n)) return uzunluk;
}

static void c_uret(int n, const char *yol) {
    printf("/* x^%d: %s yoldan turetildi, %d carpma */\n", n, yol, uzunluk);
    printf("unsigned long us%d_%s(unsigned long x) {\n", n, yol);
    printf("    unsigned long t1 = x;\n");
    for (int i = 1; i <= uzunluk; i++) {
        int a = -1, b = -1;
        for (int j = 0; j < i && a < 0; j++)
            for (int k = j; k < i; k++)
                if (zincir[j] + zincir[k] == zincir[i]) { a = zincir[j]; b = zincir[k]; break; }
        printf("    unsigned long t%d = t%d * t%d;\n", zincir[i], a, b);
    }
    printf("    return t%d;\n}\n", n);
}

int main(int argc, char **argv) {
    if (argc > 1 && !strcmp(argv[1], "tablo")) {
        int ornek[] = {15, 23, 27, 31, 63, 71, 127, 191, 379, 607, 1000};
        printf("| n | saf | ikili | en kisa | arama dugumu |\n| --- | --- | --- | --- | --- |\n");
        for (unsigned i = 0; i < sizeof ornek / sizeof *ornek; i++) {
            int n = ornek[i];
            int a = saf(n), b = ikili(n), c = en_kisa(n);
            printf("| %d | %d | %d | %d | %ld |\n", n, a, b, c, dugum);
        }
        return 0;
    }
    if (argc == 4 && !strcmp(argv[1], "c")) {
        int n = atoi(argv[2]);
        if (!strcmp(argv[3], "saf")) saf(n); else if (!strcmp(argv[3], "ikili")) ikili(n); else en_kisa(n);
        c_uret(n, argv[3]);
        return 0;
    }
    fprintf(stderr, "kullanim: us tablo | us c n {saf|ikili|zincir}\n");
    return 2;
}
```

Arama, Faz 9'daki geri izlemenin yinelemeli derinleştirmeli hali: önce 0 adımlık zincirleri, sonra 1, 2, ... adımlıkları deniyor; ilk bulunan zincir en kısa. Tek budama kuralı basit bir matematik gerçeği: her adımda üs en fazla ikiye katlanabilir, dolayısıyla `zincir[i] · 2^(kalan adım) < n` ise bu daldan `n`'ye ulaşılamaz.

Üretilen kod:

```text
$ ./us c 15 ikili
/* x^15: ikili yoldan turetildi, 6 carpma */
unsigned long us15_ikili(unsigned long x) {
    unsigned long t1 = x;
    unsigned long t2 = t1 * t1;
    unsigned long t3 = t1 * t2;
    unsigned long t6 = t3 * t3;
    unsigned long t7 = t1 * t6;
    unsigned long t14 = t7 * t7;
    unsigned long t15 = t1 * t14;
    return t15;
}
$ ./us c 15 zincir
/* x^15: zincir yoldan turetildi, 5 carpma */
unsigned long us15_zincir(unsigned long x) {
    unsigned long t1 = x;
    unsigned long t2 = t1 * t1;
    unsigned long t4 = t2 * t2;
    unsigned long t5 = t1 * t4;
    unsigned long t10 = t5 * t5;
    unsigned long t15 = t5 * t10;
    return t15;
}
```

Değişken adları üssü taşıyor (`t10 = x^10`); okuyan biri her satırın doğruluğunu bir toplama ile denetleyebiliyor. Üretilen fonksiyonları saf bir döngüye karşı bir milyon rastgele 64 bitlik `x` ile sınadık (taşma, `unsigned long`'da 2⁶⁴ modunda tanımlı ve her iki tarafta aynı):

```text
$ cc -O2 -o dene dene.c && ./dene
1000000 rastgele x, 0 hata
```

## 2. Derleyici ne yapıyor?

Aynı hesabı bir döngü olarak yazıp Clang'a verelim:

```c
unsigned long us15_dongu(unsigned long x) { unsigned long r = 1; for (int i = 0; i < 15; i++) r *= x; return r; }
```

```text
$ cc -O2 -S -o - p.c | grep -E "mul|ret"
	mul	x8, x0, x0
	mul	x9, x8, x0
	mul	x9, x8, x9
	mul	x9, x8, x9
	mul	x9, x8, x9
	mul	x9, x8, x9
	mul	x9, x8, x9
	mul	x0, x8, x9
	ret
```

8 çarpma: Clang döngüyü tamamen açtı, `x²`'yi bir kez hesaplayıp yedi kez kullandı (`x · (x²)⁷`), ama toplama zinciri aramadı. Bu bir eksiklik değil, bir **tasarım kararı**: genel amaçlı bir derleyici her ifadede pahalı bir arama yapamaz. Faz 16'daki optimizasyonların hepsi yerel, hızlı ve sezgisel kurallardı. Türetilmiş kod üreten araçlar ise **tek bir problem ailesine** odaklandıkları için çok daha pahalı aramalar ve çözücüler kullanabiliyor.

## 3. Aramanın bedeli

```text
$ ./us tablo
```

| n | saf | ikili | en kısa | arama düğümü |
| --- | --- | --- | --- | --- |
| 15 | 14 | 6 | 5 | 59 |
| 23 | 22 | 7 | 6 | 363 |
| 27 | 26 | 7 | 6 | 116 |
| 31 | 30 | 8 | 7 | 808 |
| 63 | 62 | 10 | 8 | 1 851 |
| 71 | 70 | 9 | 9 | 16 362 |
| 127 | 126 | 12 | 10 | 89 953 |
| 191 | 190 | 13 | 11 | 851 245 |
| 379 | 378 | 14 | 12 | 1 869 532 |
| 607 | 606 | 15 | 13 | 10 047 011 |
| 1000 | 999 | 14 | 12 | 25 264 |

Üç şey görülüyor.

**Kural, tanımdan katlarca iyi.** `n − 1` yerine yaklaşık `log₂ n`. İkili yöntem iki bin yıldan eski (Knuth'un aktardığına göre Hint matematiğinde Pingala'nın *Chandah-sûtra*'sında, MÖ 200'den önce) ve çoğu yerde yeterli; Faz 6'daki modüler üs alma da bunu kullanıyordu.

**Arama, kuraldan biraz iyi.** 71'de kural zaten en iyi; 63, 127, 191, 379, 607'de arama iki çarpma kazanıyor. Tablodaki 71, 127, 191, 379, 607 rastgele değil: sırasıyla 9, 10, 11, 12 ve 13 çarpma gerektiren **en küçük** sayılar (OEIS A003064). Bu sayılar, "kural her zaman yeterli mi?" sorusunun cevabı: değil.

**Aramanın bedeli üstel.** 607 için on milyon düğüm. Toplama zinciri bulmak için polinom zamanlı bir algoritma bilinmiyor (bir genellemesinin NP-tam olduğu gösterildi; Downey–Leong–Sethi, 1981). Bu fazın bütün araçlarında aynı denge var: kurallar hızlı ama en iyiyi kaçırabilir, arama en iyiyi bulur ama ancak küçük problemlerde biter. Gerçek sistemler ikisini birleştiriyor: kurallarla arama uzayını tanımlayıp onu akıllıca budamak.

## 4. Türetmenin üç aracı

Bu faz boyunca kodu üç yoldan türeteceğiz:

| Araç | Ne yapar | Bu fazdaki dersler |
| --- | --- | --- |
| **Kural** | Bir ifadeyi eşdeğer bir ifadeye dönüştüren eşitlikler; sırayla ya da hepsi birden uygulanır | 19.2–19.6 (yeniden yazma, e-graph), 19.16–19.17 (FFT formülleri) |
| **Arama** | Geçerli programlar uzayında bir amaç fonksiyonunu en iyileyen programı bulma | 19.9–19.11 (süper optimizasyon, sentez), 19.19 (otomatik ayarlama) |
| **Çözücü ve hesap** | Problemi mantık, doğrusal programlama ya da sayısal analiz problemine çevirip genel bir çözücüye verme | 19.7–19.8 (SAT/SMT), 19.12–19.15 (polihedral, ILP), 19.20–19.22 (sihirli sayılar, Remez, AD) |

Üçü sık sık birlikte kullanılıyor. Bir süper optimizasyoncu programları **arar**, adayları bir SMT **çözücüsüyle** doğrular; bir e-graph motoru **kuralları** uygulayıp en iyi programı bir **maliyet fonksiyonuyla** (gerekirse ILP ile) seçer.

## 5. Gerçek üreticilerin haritası

Bu fazın en önemli dört kaynağı, türetilmiş kodun gerçek dünyada en çok kullanılan dört örneği:

| Sistem | Yıl | Girdi | Türetme | Çıktı | Ders |
| --- | --- | --- | --- | --- | --- |
| **FFTW** (Frigo–Johnson, MIT) | 1997 | DFT'nin tanımı, boyut `n` | Cooley–Tukey ve diğer ayrışımlar, sembolik DAG sadeleştirme | düz kodlu C "codelet"ler; çalışma anında ölçerek seçilen bir plan | 19.16 |
| **SPIRAL** (Püschel ve diğ., CMU) | 2005 | bir dönüşüm (DFT, WHT, DCT, ...) | Kronecker çarpımı formüllerini yeniden yazma, arama | SIMD ve çok çekirdekli C | 19.17 |
| **Halide** (Ragan-Kelley ve diğ., MIT/Adobe) | 2013 | görüntü işleme hattının algoritması | ayrı yazılan bir **zamanlama** (tiling, vektörleştirme) ve otomatik zamanlayıcılar | C, LLVM, GPU kodu | 19.18 |
| **ATLAS** (Whaley–Dongarra) | 1998 | BLAS işlemleri | parametreli çekirdek üretimi + **ampirik ölçüm** | makineye ayarlanmış BLAS | 19.19 |

Harita bunlarla bitmiyor; serinin daha önce gördüğü araçlarda da türetilmiş kod var:

| Sistem | Türetilen şey | Ders |
| --- | --- | --- |
| GCC ve LLVM | sabite bölmenin sihirli sayısı (Granlund–Montgomery, 1994) | 5.14, 16.11, 19.20 |
| LLVM InstCombine + **Alive** | kural tabanlı sadeleştirme; kuralların SMT ile ispatı | 19.4, 19.8, 19.23 |
| **Souper** (Google) | LLVM IR için süper optimizasyon, SMT ile | 19.9 |
| **egg**, Cranelift'in ISLE'ı | e-graph ve eşitlik doygunluğuyla optimizasyon | 19.5–19.6 |
| GCC Graphite, LLVM Polly, **isl** | polihedral döngü dönüşümleri | 19.12–19.14 |
| CORE-MATH, CR-LIBM, Sollya | kanıtlı hata sınırlı `sin`, `exp` polinomları | 19.21 |
| JAX, PyTorch, Tapenade | otomatik türev kodu | 19.22 |
| TVM, Triton | Halide fikrinin derin öğrenme çekirdeklerine uygulanması | 19.18–19.19 |

Bu tablodaki her satır aynı kalıbı izliyor: dar bir alan, o alanın matematiği (FFT'nin cebiri, tamsayı polihedronları, minimax yaklaşımı, zincir kuralı) ve bu matematiğin üzerinde çalışan bir üretici.

## 6. Doğruluk nereden geliyor?

Elle yazılmış kodun doğruluğu yazanın dikkatine ve teste bağlı. Türetilmiş kodun doğruluğu üç yerden gelebilir:

**Yapı gereği doğru (correct by construction).** Her türetme adımı bir eşitlik: `x^(2k) = (x^k)²` doğruysa, onu kaç kez uygularsak uygulayalım sonuç `x^n`'e eşit. Kuralların kendisini bir kez ispatlamak yeterli; türetilen milyonlarca program otomatik olarak doğru. Faz 17'deki semantik burada bir araç: bir kuralın doğru olduğunu söylemek, iki tarafın **aynı anlamı** taşıdığını söylemek.

**Sonradan doğrulanmış.** Arama, kural kullanmıyor; bulduğu her aday ayrıca doğrulanmalı. Süper optimizasyon ve sentezde (19.9–19.11) adaylar önce rastgele girdilerle elenecek, sağ kalanlar bir SMT çözücüsüyle **ispatlanacak**. Ders 19.23 bu fikri genelleştiriyor: üreticinin kendisine güvenmeden, ürettiği **her çıktıyı** kaynağıyla karşılaştırmak (çeviri doğrulaması).

**Sınanmış.** Yukarıdaki bir milyon rastgele girdi bir ispat değil; ama Faz 18.19'daki fark testinin gösterdiği gibi, üreticideki hataların çoğunu yakalıyor. Bu fazda üç yolu da kullanacağız; tercih edilen her zaman ilk ikisi.

`us`'te ilk ikisi var. İkili yöntem iki kuraldan türetiliyor: yapı gereği doğru. Arama ise yalnızca **geçerli** zincirleri üretiyor (her eleman iki öncekinin toplamı) ve geçerli her zincir `x^n`'i hesaplıyor: üretilen programın biçimi doğruluğunu taşıyor. Bu fazın en güçlü fikri bu: arama uzayını **yalnızca doğru programlardan** oluşacak şekilde tanımlamak.

## 7. Fazın yolu

| Bölüm | Dersler | Soru |
| --- | --- | --- |
| Kurallar | 19.2–19.6 | Eşitliklerden program nasıl türetilir, hangi sırayla uygulanır, sıranın önemi nasıl ortadan kalkar? |
| Çözücüler | 19.7–19.8 | Bir mantık formülünün sağlanabilirliğine nasıl karar verilir; bit hileleri nasıl ispatlanır? |
| Arama | 19.9–19.11 | En kısa program nasıl bulunur; örneklerden ve belirtimden program nasıl sentezlenir? |
| Döngüler | 19.12–19.15 | Döngü yuvası bir tamsayı noktaları kümesi olarak nasıl dönüştürülür; zamanlama bir ILP olarak nasıl çözülür? |
| Dönüşümler | 19.16–19.19 | FFT ve doğrusal dönüşümler cebirden nasıl kodlanır; algoritma ile zamanlama nasıl ayrılır ve ayarlanır? |
| Hesap yapan üreticiler | 19.20–19.22 | Sihirli sayılar, polinom yaklaşımları, türev kodu nasıl hesaplanır? |
| Güven | 19.23 | Üretilen kodun doğruluğu nasıl ispatlanır? |
| Proje | 19.24 | Hepsi birlikte: matematiksel tanımdan optimize edilmiş, ayarlanmış SIMD koduna |

---

## Alıştırmalar

**1** – İkili yöntemi sağdan sola da uygulayabiliriz: `x, x², x⁴, x⁸, ...` dizisini hesaplayıp `n`'nin 1 olan bitlerine karşılık gelenleri çarpmak. `x^15` için kaç çarpma yapar? Soldan sağa yöntemle farkı ne?

**2** – `ikili(n)`'nin çarpma sayısını `n`'nin ikili gösterimi cinsinden bir formülle yaz ve tablodaki 1000 satırıyla sına.

**3** – `ara` fonksiyonundaki budama satırını kaldırırsan sonuç değişir mi? Neyi değişir?

**4** – `x^n` yerine `n` tane matrisin çarpımını (`A^n`, `A` 4×4) hesaplayan bir fonksiyon ürettiğimizi düşün. Toplama zinciri burada neden daha da önemli? Bir çarpmanın maliyeti kaç skaler çarpma?

<details>
<summary>Cevaplar</summary>

**1** – Kareler `x², x⁴, x⁸` için 3 çarpma, 1 olan dört biti birleştirmek için 3 çarpma: toplam 6, soldan sağa yöntemle aynı. Fark, ara sonuçların sayısında: sağdan sola yöntem kareleri ve birikimi ayrı tuttuğu için iki değişken kullanıyor, soldan sağa yöntem tek değişkenle yürüyor ama `x` ile çarpma her zaman **aynı** sayıyla (taban) yapılıyor; bu, tabanın sabit olduğu durumlarda (ör. modüler üs almada önceden hesaplanmış tablolarla) avantaj.

**2** – `⌊log₂ n⌋ + popcount(n) − 1`: en yüksek bitten sonraki her bit bir kare, her 1 biti (en yüksek bit hariç) bir çarpma. 1000 = `1111101000₂`: `⌊log₂ 1000⌋ = 9`, popcount 6, toplam 9 + 6 − 1 = 14. Tablodaki ikili sütun 14.

**3** – Sonuç değişmez: budama yalnızca `n`'ye ulaşamayacağı **kanıtlanmış** dalları kesiyor. Değişen, arama süresi. Budama olmadan 191 için düğüm sayısı katlarca artar; 607 pratikte bitmez. Budama kuralının **doğru** olması (hiçbir çözümü kesmemesi) en iyiliği korumanın koşulu; yanlış bir budama, arama aracının sessizce daha kötü bir sonuç vermesine yol açar.

**4** – 4×4 matris çarpımı 64 skaler çarpma ve 48 toplama; her tasarruf edilen çarpma 64 skaler çarpma kazandırıyor. Matris çarpımı değişmeli değil, ama `A^a · A^b = A^(a+b)` hâlâ doğru (aynı matrisin kuvvetleri değişmeli): toplama zinciri aynen kullanılabiliyor. Doğrusal özyinelemeli bağıntıların (Faz 6) `O(log n)` hesaplanması tam bu fikir.

</details>

---

## Kaynaklar

- Donald E. Knuth, *The Art of Computer Programming*, Cilt 2: *Seminumerical Algorithms*, 3. baskı, 1997, §4.6.3 "Evaluation of Powers".
- Peter Downey, Benton Leong ve Ravi Sethi, "Computing Sequences with Addition Chains", *SIAM Journal on Computing* 10(3), 1981.
- Matteo Frigo ve Steven G. Johnson, "The Design and Implementation of FFTW3", *Proceedings of the IEEE* 93(2), 2005.
- Markus Püschel ve diğerleri, "SPIRAL: Code Generation for DSP Transforms", *Proceedings of the IEEE* 93(2), 2005.
- Jonathan Ragan-Kelley ve diğerleri, "Halide: A Language and Compiler for Optimizing Parallelism, Locality, and Recomputation in Image Processing Pipelines", *PLDI* 2013.
- R. Clint Whaley ve Jack J. Dongarra, "Automatically Tuned Linear Algebra Software", *SC* 1998.
- OEIS A003064: "Smallest number with addition chain of length n".

**Sıradaki ders:** Terim yeniden yazma sistemleri. Kural, indirgeme, normal form; Faz 12'deki sadeleştiricinin biçimsel hali ve C'de genel bir yeniden yazma motoru.
