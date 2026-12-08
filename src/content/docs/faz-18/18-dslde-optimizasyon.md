---
title: "18.18 DSL'de optimizasyon"
description: "Faz 16'nın tekniklerini bir DSL'in ara temsiline uygulamak: sabit katlama, IEEE 754'te gerçekten doğru olan cebirsel sadeleştirmeler (x·1 evet, x+0 hayır), hash-consing ile ortak alt ifade, ölü kod ve döngü dışına taşıma; gereksiz hesap dolu bir çekirdekte 14 işlemden 7'ye; Clang -O0 ile %20, -O2 ile sıfır kazanç; C derleyicisinin zaten yaptığını yinelemek yerine yalnızca DSL'in bildiklerini optimize etmek."
---

Bir DSL'den C üretiyorsak, C derleyicisi Faz 16'daki bütün optimizasyonları (sabit katlama, ortak alt ifade, ölü kod, döngüden değişmeyen kodu çıkarmak) zaten yapıyor. O halde DSL'de optimizasyon yapmanın anlamı ne? Bu ders soruyu bir ölçümle cevaplıyor ve cevap öğretici: DSL düzeyinde **C derleyicisinin de yapabildiği** optimizasyonlar çoğu zaman gereksiz; DSL düzeyinde yapılmaya değer olanlar, C derleyicisinin **bilemediği** şeylere dayananlar.

---

## 1. Gereksiz hesap dolu bir çekirdek

Ders 18.16'daki `cekirdek` aracının ara temsili bir DAG; düğümler kurulurken dört optimizasyon uygulanıyor. Bilerek kötü yazılmış bir çekirdek:

```text
# fazla.ck: bilerek gereksiz hesap iceren bir cekirdek (Ders 18.18)
cekirdek fazla(n; float a; float b; float x[n]; out float y[n]; out float s) {
    olcek = (a * 2 + b * 0.5) * 1;       # x'e bagli degil: dongu disina
    k = 3 * 4 - 2;                        # sabit: 10
    u = x * olcek;
    v = x * olcek;                        # u ile ayni: ortak alt ifade
    kullanilmayan = kok(x) / 7;           # hicbir ciktida yok: olu kod
    y = (u + v) * k - 0;
    s = toplam(u * x);
}
```

Optimizasyonlar kapalı (`-O0`) ara temsil:

```text
$ cekirdek ir fazla.ck -O0
  %0   = skaler  a      (dongu disi)
  %1   = sabit   2      (dongu disi)
  %2   = carp    %0, %1      (dongu disi)
  %3   = skaler  b      (dongu disi)
  %4   = sabit   0.5      (dongu disi)
  %5   = carp    %3, %4      (dongu disi)
  %6   = topla   %2, %5      (dongu disi)
  %7   = sabit   1      (dongu disi)
  %8   = carp    %6, %7      (dongu disi)
  %9   = sabit   3      (dongu disi)
  %10  = sabit   4      (dongu disi)
  %11  = carp    %9, %10      (dongu disi)
  %12  = sabit   2      (dongu disi)
  %13  = cikar   %11, %12      (dongu disi)
  %14  = yukle   x
  %15  = carp    %14, %8
  %16  = yukle   x
  %17  = carp    %16, %8
  %18  = yukle   x
  %19  = kok     %18
  %20  = sabit   7      (dongu disi)
  %21  = bol     %19, %20
  %22  = topla   %15, %17
  %23  = carp    %22, %13
  %24  = sabit   0      (dongu disi)
  %25  = cikar   %23, %24
  %26  = yukle   x
  %27  = carp    %15, %26
  y <- %25
  s += toplam %27
28 dugum, 14 aritmetik islem (8 eleman basina); katlanan 0, sadelesen 0, paylasilan 0
```

Açık:

```text
$ cekirdek ir fazla.ck
  %0   = skaler  a      (dongu disi)
  %1   = sabit   2      (dongu disi)
  %2   = carp    %0, %1      (dongu disi)
  %3   = skaler  b      (dongu disi)
  %4   = sabit   0.5      (dongu disi)
  %5   = carp    %3, %4      (dongu disi)
  %6   = topla   %2, %5      (dongu disi)
  %11  = sabit   10      (dongu disi)
  %12  = yukle   x
  %13  = carp    %12, %6
  %17  = topla   %13, %13
  %18  = carp    %17, %11
  %20  = carp    %13, %12
  y <- %18
  s += toplam %20
21 dugum, 7 aritmetik islem (4 eleman basina); katlanan 2, sadelesen 2, paylasilan 5
```

28 düğümden 21'e (yazılanlar), 14 aritmetik işlemden 7'ye; eleman başına (döngü içinde) 8 işlemden 4'e indi. Dört optimizasyonun her biri bir satırda görünüyor:

- **Sabit katlama:** `3 * 4 - 2` derleme zamanında `10` oldu (`katlanan 2`: önce `12`, sonra `10`).
- **Cebirsel sadeleştirme:** `(...) * 1` ve `... - 0` kayboldu (`sadelesen 2`).
- **Ortak alt ifade:** `u = x * olcek` ile `v = x * olcek` aynı düğüm (`%13`); `u + v` artık `%13 + %13`. `x`'in bütün yüklemeleri tek bir düğümde (`%12`); sayaç `paylasilan 5`.
- **Ölü kod:** `kullanilmayan = kok(x) / 7` hiçbir çıktıya ulaşmadığı için yazılmadı (`-O0`'daki `%18`–`%21`).
- **Döngü dışına taşıma:** `olcek` hesabı `x`'e bağlı olmadığı için "döngü dışı" (Ders 18.16'daki `degisken` bayrağı).

## 2. Uygulama: düğüm kurarken

Bütün optimizasyonlar tek bir yerde, yeni bir düğüm istenirken:

```c
/* ---- ara temsil ---- */
typedef enum { D_SABIT, D_SKALER, D_YUKLE, D_TOPLA, D_CIKAR, D_CARP, D_BOL, D_EN_AZ, D_EN_COK, D_KOK, D_MUTLAK, D_EKSI } DTur;
static const char *dad[] = {"sabit", "skaler", "yukle", "topla", "cikar", "carp", "bol", "en_az", "en_cok", "kok", "mutlak", "eksi"};
typedef struct { DTur tur; int a, b; float f; int param; int degisken; } Dugum;   /* degisken: elemana gore degisir mi */
static Dugum d[4096]; static int nd;
static int opt = 1;                     /* 0: hash-consing ve sadelestirme kapali */
static int katlanan, sadelesen, paylasilan;

static int dugum(DTur t, int a, int b, float f, int param) {
    Dugum y = {t, a, b, f, param, 0};
    y.degisken = t == D_YUKLE || (a >= 0 && d[a].degisken) || (b >= 0 && d[b].degisken);
    if (opt) {
        /* sabit katlama: iki islenen de sabitse derleme zamaninda hesapla */
        int ikili = t >= D_TOPLA && t <= D_EN_COK, tekli = t >= D_KOK;
        if ((ikili && d[a].tur == D_SABIT && d[b].tur == D_SABIT) || (tekli && d[a].tur == D_SABIT)) {
            float x = d[a].f, z = ikili ? d[b].f : 0, r = 0;
            switch (t) {
            case D_TOPLA: r = x + z; break; case D_CIKAR: r = x - z; break; case D_CARP: r = x * z; break;
            case D_BOL: r = x / z; break; case D_EN_AZ: r = fminf(x, z); break; case D_EN_COK: r = fmaxf(x, z); break;
            case D_KOK: r = sqrtf(x); break; case D_MUTLAK: r = fabsf(x); break; case D_EKSI: r = -x; break;
            default: break;
            }
            katlanan++;
            return dugum(D_SABIT, -1, -1, r, 0);
        }
        /* cebirsel sadelestirme: yalniz IEEE 754'te her zaman dogru olanlar */
        if ((t == D_CARP || t == D_BOL) && d[b].tur == D_SABIT && d[b].f == 1.0f) { sadelesen++; return a; }
        if (t == D_CARP && d[a].tur == D_SABIT && d[a].f == 1.0f) { sadelesen++; return b; }
        if ((t == D_TOPLA || t == D_CIKAR) && d[b].tur == D_SABIT && d[b].f == 0.0f && !signbit(d[b].f)) {
            if (t == D_CIKAR) { sadelesen++; return a; }   /* x - 0 = x her zaman; x + 0, x = -0 icin degil */
        }
        if (t == D_EKSI && d[a].tur == D_EKSI) { sadelesen++; return d[a].a; }
        /* ortak alt ifade: ayni islem ve islenenler -> ayni dugum (deger numaralandirma, Ders 16.10) */
        for (int i = 0; i < nd; i++)
            if (d[i].tur == t && d[i].a == a && d[i].b == b && d[i].param == param && (t != D_SABIT || d[i].f == f)) {
                paylasilan++;
                return i;
            }
    }
    d[nd] = y;
    return nd++;
}
```

Bu, Faz 16'daki ayrı geçişlerin (Ders 16.10'daki LVN, 16.11'deki gözetleme deliği) **yapım sırasında** uygulanan hali; "akıllı kurucu" (smart constructor) deniyor. DAG düğümleri değişmez olduğu ve her düğüm işlenenlerinden sonra kurulduğu için tek bir geçiş yeterli. Ölü kod ise ayrı: çıktılardan başlayıp ulaşılan düğümleri işaretleyen bir dolaşma (`isaretle`; Faz 16.13'teki ADCE'nin en basit hali).

### IEEE 754 ve "bariz" sadeleştirmeler

Kod `x * 1 → x` ve `x - 0 → x` yapıyor, ama `x + 0 → x` **yapmıyor**. Neden? Kayan noktada (Faz 3) iki sıfır var: `+0` ve `−0`. `−0 + 0 = +0` (yuvarlama kuralı), dolayısıyla `x + 0`, `x = −0` için `x`'e eşit değil. `x - 0` ise her `x` için `x` (`−0 − 0 = −0`). Benzer şekilde `x * 0 → 0` yanlış (`x` sonsuz ya da NaN ise sonuç NaN, `x` negatifse `−0`) ve `x - x → 0` yanlış (`x` sonsuz ya da NaN ise NaN). C derleyicileri de bu yüzden bu dönüşümleri yalnızca `-ffast-math` ile yapıyor. Bir DSL burada bir seçim yapabilir: anlamını "gerçek sayılar" diye tanımlayıp bu dönüşümlere izin vermek (Ders 18.16'daki toplama sırası serbestliği gibi) ya da IEEE'yi aynen korumak. `cekirdek` korumayı seçti: DSL düzeyinde optimize edilmiş ve edilmemiş üretimler her girdide bit bit aynı sonucu vermeli.

## 3. Ölçüm: kim kazanıyor?

Optimize edilmiş ve edilmemiş üretimi C derleyicisinin iki düzeyinde ölçelim:

```text
$ ./opt_olc.sh
clang -O0, DSL optimizasyonsuz: 4.597 ns eleman basina
clang -O0, DSL optimize: 3.538 ns eleman basina
clang -O2, DSL optimizasyonsuz: 0.836 ns eleman basina
clang -O2, DSL optimize: 0.836 ns eleman basina
```

- **Clang `-O0`** (C derleyicisi optimize etmiyor): DSL optimizasyonu yaklaşık %20 kazandırıyor. Yorumlanan bir DSL, bir JIT ya da optimizasyon yapmayan basit bir arka uç bu durumda.
- **Clang `-O2`**: hiçbir fark yok. Clang, optimize edilmemiş üretimdeki ortak alt ifadeyi, sabitleri, `* 1`'i ve ölü `sqrtf`'i (yan etkisiz bir matematik fonksiyonu) kendisi buldu ve kaldırdı.

Bu sonuç, bir kod üreticisi yazarken zaman harcanacak yeri gösteriyor. Hedef C ve C derleyicisi `-O2` ile çalışıyorsa, Faz 16'nın yerel optimizasyonlarını DSL'de tekrarlamak gereksiz; üretilen kodu **açık ve basit** tutmak (C derleyicisinin analiz edebileceği biçimde: `restrict`, `const`, düz döngüler) daha önemli. DSL düzeyinde optimizasyon şu durumlarda değerli:

1. **Arka uç zayıfsa:** bir yorumlayıcı (Ders 18.5), bir JIT, ya da optimizasyonu kısıtlı bir hedef (bazı GPU sürücüleri, gömülü derleyiciler).
2. **DSL, C derleyicisinin bilmediği bir şeyi biliyorsa.** Ders 18.16'daki indirgemeler: toplamın sırasının serbest olduğu DSL'in anlamında, C kodunda değil; dört biriktirici 4 kat kazandırdı ve hiçbir C derleyicisi bunu `-ffast-math` olmadan yapamazdı. `restrict` da böyle: DSL vektörlerin örtüşmediğini biliyor, C derleyicisi bilemezdi.
3. **Optimizasyon, C kodunun ölçeğinin üstündeyse.** İki çekirdeği tek bir döngüde birleştirmek (iki ayrı C fonksiyonu arasında C derleyicisi bunu yapmaz), bir durum makinesinde eşdeğer durumları birleştirmek (Ders 18.12'deki DFA küçültmesinin durum makinelerindeki karşılığı), Ders 18.17'deki birim dönüşümlerini tek bir sabite katlamak, bir SQL sorgusu için birleştirme sırası seçmek (Ders 18.1). Bunlar DSL'in **kavramları** üzerinde; C koduna inildiğinde bu kavramlar kaybolmuş oluyor.

Halide'in "algoritma ile çizelgeyi ayırma" fikri (Ders 18.16) ve TensorFlow'un XLA'sı, PyTorch'un çekirdek birleştirmesi bu üçüncü türün büyük örnekleri: optimizasyonun büyük kısmı ara temsil düzeyinde, C/LLVM'e inmeden önce yapılıyor.

## 4. Optimizasyonun doğruluğu

Her optimizasyon anlamı korumalı (Ders 17.18'de Lean'de ispatladığımız gibi). `cekirdek`'in dönüşümleri üretilen kodu değiştirdiği için Ders 18.19'daki fark testinin konusu: optimize edilmiş ve edilmemiş üretimin bütün girdilerde **bit bit aynı** sonucu vermesi. IEEE'ye sadık kalmanın bir faydası bu: sonuçlar bit düzeyinde karşılaştırılabiliyor. Toplama sırasını değiştiren dönüşümlerde (NEON indirgemeleri) ise karşılaştırma bir **tolerans** gerektiriyor ve o toleransın ne olması gerektiği ayrı bir sayısal analiz sorusu (Ders 18.16'daki `-10.4199` ile `-10.42`).

---

## Alıştırmalar

**1** – `fazla.ck`'ye `w = u * 0;` ve `y = y_eski + w` gibi bir satır eklesek optimize edici `w`'yi sıfıra katlar mı? Katlamalı mı?

**2** – Hash-consing (`dugum`'un son döngüsü) O(*n*) arama yapıyor ve bütün çekirdek O(*n*²). Bunu nasıl O(*n*)'e indirirsin?

**3** – Bir durum makinesinde iki durum "her olayda aynı hedefe ve aynı eylemlerle gidiyorsa" birleştirilebilir mi? Giriş ve çıkış eylemleri ve değişkenler bu birleştirmeyi nasıl zorlaştırır?

**4** – `opt_olc.sh`'deki Clang `-O0` ölçümünde DSL'in optimize ettiği yedi işlemin kaldırılması neden iki kat değil yalnızca %20 kazandırıyor?

<details>
<summary>Cevaplar</summary>

**1** – Katlamaz (`x * 0 → 0` kuralı bilerek yok) ve katlamamalı: `u` sonsuz ya da NaN olabilir, o zaman `w` NaN olur ve `y`'ye yayılır. IEEE'yi koruyan bir DSL için doğru davranış. DSL "sonlu gerçek sayılar" anlamını seçseydi katlayabilirdi.

**2** – Düğümleri (tür, a, b, değer, parametre) anahtarlı bir karma tablosunda tutmak (Faz 8): her istek O(1) ortalama. Faz 16'daki GVN'in yaptığı da buydu.

**3** – Olaylar ve hedefler açısından aynı iki durum, DFA küçültmesindeki gibi birleştirilebilir (Moore'un bölme algoritması: önce aynı "imza", sonra geçişlerin sınıflarına göre bölme). Ama bir durumun `giris`/`cikis` eylemleri de imzanın parçası olmalı; ayrıca koşullar değişkenlere bakıyorsa geçişlerin "aynı olması" koşul ifadelerinin eşitliğine bağlı (sözdizimsel eşitlik kolay, anlamsal eşitlik bir SMT sorusu).

**4** – `-O0`'da sürenin büyük kısmı işlemlerin kendisi değil: her değişken her işlemde bellekten okunup belleğe yazılıyor (`-O0`'da yazmaç ataması yok), döngü sayacı ve dizi indisleri de her turda bellekte. Kaldırılan işlemler toplam işin yalnızca bir kısmı (Amdahl yasası, Faz 11).

</details>

---

## Kaynaklar

- Keith D. Cooper ve Linda Torczon, *Engineering a Compiler*, 3. baskı, Morgan Kaufmann, 2022, Bölüm 8–10 (yerel ve küresel optimizasyonlar).
- Jonathan Ragan-Kelley ve diğerleri, "Halide", *PLDI* 2013 (algoritma ve çizelge ayrılığı).
- IEEE 754-2019, *IEEE Standard for Floating-Point Arithmetic*, §6.3 (sıfırın işareti).
- Andrew W. Appel, "Hash-Consing Garbage Collection", Princeton CS-TR-412-93, 1993.
- Chris Lattner ve diğerleri, "MLIR: Scaling Compiler Infrastructure for Domain Specific Computation", *CGO* 2021.

**Sıradaki ders:** Kod üreticiyi test etmek. Altın dosyalar, referans yorumlayıcıya karşı fark testi, kapsam yönlendirmeli senaryo üretimi, mutasyon testi ve üretilen kodu sanitizer'larla çalıştırmak.
