---
title: "19.23 Üretilen kodun doğruluğu"
description: "Bir üreticiye güvenmenin iki yolu: üreticinin kendisini ispatlamak (doğrulanmış derleyici, CompCert) ya da ürettiği her çıktıyı kaynağıyla karşılaştırmak (çeviri doğrulaması, Pnueli 1998); AArch64 çıktısını sembolik olarak yürütüp SMT terimine çeviren ve kaynak ifadeyle 64 bitte karşılaştıran 200 satırlık bir doğrulayıcı; Ders 19.4'ün on altı çıktısında on beşinin ispatlanması ve kaydırma kuralı hatasının hiçbir sınama yapılmadan yakalanması; Ders 19.6'nın e-graph çıktılarının doğrulanması ve egg makalesinin (a * 2) / 2 → a örneğinin bit-vektörlerde a = 2⁶³ ile yanlış olması; Ders 19.20'nin sihirli sayılarının sertifikalarını teoremden bağımsız olarak denetlemek ve 10⁶ bölen için sertifikanın saniyenin altında, kaba kuvvetin yıllar sürmesi; Alive2, CompCert'in doğrulanmış yazmaç atayıcısı ve çeviri doğrulamasının sınırları."
---

Bu fazın her üreticisi bir "doğruluk" bölümüyle bitti: Ders 19.4'te 10⁶ rastgele girdi, 19.14'te bit bit karşılaştırma, 19.16'da uzun çift duyarlıkla referans, 19.20'de 2³² girdinin hepsi. Hepsi **sınama**: üreticiyi bazı girdilerle çalıştırıp çıktısını bazı girdilerle denemek. Sınama bir hata bulduğunda kesin; bulmadığında ise yalnızca bir güven. Ders 19.8 bu güvenin ne kadar yanıltıcı olabileceğini gösterdi: 19.4'ün kural dosyasındaki kaydırma hatası on beş ifadenin hiçbirinde tetiklenmemişti.

Bu ders, üretilen kodun doğruluğunu **ispatlamanın** iki yolunu karşılaştırıyor ve ikincisini, fazın üreticilerine uyguluyor.

---

## 1. İki yol

**Üreticiyi doğrulamak.** Üreticinin (derleyicinin) kendisi için bir teorem: her geçerli girdi programı için üretilen program aynı anlama sahip. Bir kez ispatlandı mı, üretilen her çıktı doğru. **CompCert** (Leroy, 2006'dan beri) bunu bir C derleyicisi için Coq'ta yaptı: optimizasyonlar, yazmaç ataması, komut seçimi dahil. Yang, Chen, Eide ve Regehr'in Csmith ile yaptığı kapsamlı rastgele sınamada (PLDI 2011) GCC ve LLVM'de yüzlerce hata bulunurken CompCert'in **doğrulanmış** kısımlarında hiç hata bulunamadı. Bedeli büyük: on yıllarca insan emeği ve ispat, derleyicinin her değişikliğinde yeniden.

**Çıktıyı doğrulamak.** Üreticiye hiç dokunma; her çalıştırmada, ürettiği **o** çıktının kaynağıyla eşdeğer olduğunu ayrıca ispatla. Pnueli, Siegel ve Singerman (TACAS 1998) bu fikre **çeviri doğrulaması** (translation validation) adını verdi. Üretici istediği kadar karmaşık, hızlı, sezgisel olabilir; doğrulayıcı ise küçük ve basit: yalnızca iki programın anlamını karşılaştırıyor. Bir çeviri doğrulanamazsa üretici o çıktı için reddedilebilir ya da daha güvenli bir yola düşebilir.

İkinci yolun gücü Ders 19.9–19.11'den tanıdık: süper optimizasyoncu ve CEGIS de her adayı ayrıca ispatlıyordu. Burada aynı fikri, kural tabanlı ve hesap yapan üreticilerin **son** çıktısına uyguluyoruz.

## 2. Sembolik yürütme

Ders 19.4'ün `secici`'si bir ifadeden AArch64 assembly'si üretiyor. Doğrulamak için assembly'nin **anlamı** gerekiyor: komutları sırayla okuyup her yazmacın değerini, girdilerin (`x0`, `x1`, `x2` başlangıçta `x`, `y`, `z`) bir SMT-LIB terimi olarak tutmak. Bu **sembolik yürütme**: değerler sayı değil, formül.

```c
/* ---- AArch64 alt kumesinin sembolik yurutulmesi: her yazmac bir SMT terimi ---- */
static char *yz[32];                                     /* x0..x30 */
static char *bicim(const char *f, ...) __attribute__((format(printf, 1, 2)));
#include <stdarg.h>
static char *bicim(const char *f, ...) { va_list a; va_start(a, f); char *s; vasprintf(&s, f, a); va_end(a); return s; }
static int yazmac(const char *s) { if (s[0] != 'x') { fprintf(stderr, "yazmac bekleniyordu: %s\n", s); exit(2); } return atoi(s + 1); }
static char *kaynak(char *s) {                           /* "x3" ya da "#12" */
    if (s[0] == '#') return bicim("(_ bv%llu 64)", strtoull(s + 1, 0, 0));
    return yz[yazmac(s)];
}
```

Komutların anlamı Arm mimari kılavuzundan, Ders 19.8'in bit-vektör işlemleriyle: `add x9, x0, x1, lsl #3` → `(bvadd x (bvshl y 3))`, `bic` → `(bvand a (bvnot b))`, `madd x9, a, b, c` → `(bvadd c (bvmul a b))`. Bir satır özellikle önemli: **yazmaçla kaydırma**. C'de `x << 70` tanımsız; SMT-LIB'de `bvshl` 64 ve üstü miktarlarda 0 veriyor; AArch64'ün `lsl x0, x0, x9` komutu ise miktarın yalnızca **alt 6 bitini** kullanıyor (70 mod 64 = 6). Doğrulayıcı bu son anlamı yazmalı, yoksa makinenin gerçekte ne yaptığını değil, bizim ne yapmasını beklediğimizi doğrular.

Kaynak ifade Ders 19.8'in ayrıştırıcısıyla aynı SMT terimine çevriliyor; ikisinin eşitliğinin değili Z3'e soruluyor:

```c
int main(int argc, char **argv) {
    if (argc == 4 && !strcmp(argv[1], "asm")) {
        char *a = asm_yurut(argv[2]);
        p = argv[3]; int e = ifade(); ekstra[0] = 0;
        degisken_topla(e);
        int r = z3_sor(smt_dizgi(e), a, 1);
        printf("%s: %s\n", argv[3], r == 1 ? "DOGRULANDI (uretilen kod her 64 bitlik girdide kaynagin anlamini hesapliyor)" : r == 0 ? "HATALI CEVIRI" : "bilinmiyor (zaman asimi)");
        return r == 1 ? 0 : 1;
    }
    if (argc == 4 && !strcmp(argv[1], "ifade")) {
        p = argv[2]; int a = ifade(); p = argv[3]; int b = ifade(); ekstra[0] = 0;
        degisken_topla(a); degisken_topla(b);
        int r = z3_sor(smt_dizgi(a), smt_dizgi(b), 0);
        printf("%s  ==  %s : %s\n", argv[2], argv[3], r == 1 ? "DOGRULANDI" : r == 0 ? "ESIT DEGIL" : "bilinmiyor");
        return r == 1 ? 0 : 1;
    }
    if (argc == 6 && !strcmp(argv[1], "bolen")) {       /* sertifika: 128 bitlik tamsayilarla, uretecten bagimsiz */
        int Wb = atoi(argv[2]); unsigned __int128 d = strtoull(argv[3], 0, 0), m = 0; int pp = atoi(argv[5]);
        for (const char *c = argv[4]; *c; c++) m = m * 10 + (unsigned)(*c - '0');
        unsigned __int128 iki = (unsigned __int128)1 << pp;
        int tavan = m * d >= iki && (m - 1) * d < iki;   /* m = tavan(2^p / d) */
        int sinir = m * d - iki <= ((unsigned __int128)1 << (pp - Wb));
        printf("d = %s, W = %d: m = tavan(2^%d/d) %s; e = m d - 2^p <= 2^(p-W) %s -> %s\n", argv[3], Wb, pp, tavan ? "evet" : "HAYIR", sinir ? "evet" : "HAYIR",
               tavan && sinir ? "sertifika gecerli: her x < 2^W icin taban(x m / 2^p) = taban(x / d)" : "SERTIFIKA GECERSIZ");
        return !(tavan && sinir);
    }
    if (argc == 3 && !strcmp(argv[1], "bolen_akis")) {   /* standart girdiden "d m p" satirlari */
        int Wb = atoi(argv[2]); long n = 0, kotu = 0; char ds[64], ms[64]; int pp;
        while (scanf("%63s %63s %d", ds, ms, &pp) == 3) {
            unsigned __int128 d = 0, m = 0;
            for (const char *c = ds; *c; c++) d = d * 10 + (unsigned)(*c - '0');
            for (const char *c = ms; *c; c++) m = m * 10 + (unsigned)(*c - '0');
            unsigned __int128 iki = (unsigned __int128)1 << pp;
            int iyi = m * d >= iki && (m - 1) * d < iki && m * d - iki <= ((unsigned __int128)1 << (pp - Wb));
            n++; kotu += !iyi;
            if (!iyi && kotu <= 3) printf("  GECERSIZ: d = %s, m = %s, p = %d\n", ds, ms, pp);
        }
        printf("%ld sertifika denetlendi, %ld gecersiz\n", n, kotu);
        return kotu != 0;
    }
    fprintf(stderr, "kullanim: dogrula asm f.s 'ifade' | ifade 'sol' 'sag' | bolen W d m p | bolen_akis W\n");
    return 2;
}
```

## 3. Ders 19.4'ün çıktıları

Ders 19.4'ün tablosundaki on beş ifade, kaydırma hatasını tetikleyen `(x << 40) << 30` ve bir bölme örneği:

```text
$ for e in ...; do secici kurallar.txt "$e" > /dev/null && ./dogrula asm f.s "$e"; done
x * 9: DOGRULANDI (uretilen kod her 64 bitlik girdide kaynagin anlamini hesapliyor)
x * 7: DOGRULANDI (...)
x * 1024 + y / 16: DOGRULANDI
x % 64 + (y & ~z): DOGRULANDI
(x | y) - (x & y): DOGRULANDI
(x & y) + (x | y): DOGRULANDI
(x ^ y) + ((x & y) << 1): DOGRULANDI
x - (x & y): DOGRULANDI
~x + 1: DOGRULANDI
~x & ~y: DOGRULANDI
x + y * z: DOGRULANDI
(x << 3) << 5: DOGRULANDI
x * 0x1234567: DOGRULANDI
(x & 0xff00ff00ff00ff00) | (y & 0x00ff00ff00ff00ff): DOGRULANDI
(x | y) - y + ~(z - 1): DOGRULANDI
  karsi ornek: x = 0x03ffffffffffffff y = 0x0000000000000000 z = 0x0000000000000000
(x << 40) << 30: HATALI CEVIRI
x % 10: DOGRULANDI
```

(Tekrar eden açıklamalar kısaltıldı.) On altı çeviri 2¹⁹² girdinin (*x*, *y*, *z*) tamamında ispatlandı; Ders 19.4'teki 10⁶'lık rastgele sınamanın verdiği güvenden çok daha güçlü bir sonuç. On yedincisi reddedildi ve karşı örnek somut: *x* = 0x03ff...ff için kaynak `(x << 40) << 30` = 0, üretilen kod `x << 6` = 0xffff...c0. Bu kez hatayı bulmak için ne kural dosyasına ne üreticinin koduna baktık: yalnızca **çıktıya**. Ders 19.8 kuralı ispatlamaya çalışarak bulmuştu; burada kuralın hangisi olduğunu bilmeden, onun ürettiği tek bir çeviriden bulduk.

Doğrulayıcının kendisi de sınanmalı (alıştırma 4). En basit yol **mutasyon**: doğru bir çıktıyı bilerek bozmak ve doğrulayıcının reddettiğini görmek:

```text
$ sed 's/add x0, x0, x0, lsl #3/add x0, x0, x0, lsl #2/' f.s > m1.s && ./dogrula asm m1.s 'x * 9'
  karsi ornek: x = 0x2000000000000000 y = 0x0000000000000000 z = 0x0000000000000000
x * 9: HATALI CEVIRI
$ sed 's/add x0, x0, x1/sub x0, x0, x1/' f.s > m2.s && ./dogrula asm m2.s '(x ^ y) + ((x & y) << 1)'
  karsi ornek: x = 0x00000000000000fe y = 0x0000000100000003 z = 0x0000000000000000
(x ^ y) + ((x & y) << 1): HATALI CEVIRI
```

`x * 9`'u `x + (x << 2)` = 5*x*'e çeviren mutasyon ve `x + y`'yi `x - y` yapan mutasyon, ikisi de bir karşı örnekle reddedildi.

## 4. Ders 19.6'nın çıktıları

E-graph motoru kuralların bütün sonuçlarını aynı anda tutuyordu; çıkarılan terim kuralların bir zinciriyle kaynağa bağlı. Kurallar doğruysa sonuç doğru. Peki kurallar doğru mu? Ders 19.5'in açılış örneği egg makalesinden alınmıştı ve "taşma olmadıkça" diye bir not düşmüştük:

```text
$ ./dogrula ifade '(a * 2) / 2' 'a'
  karsi ornek: a = 0x8000000000000000
(a * 2) / 2  ==  a : ESIT DEGIL
$ ./dogrula ifade 'x * 3 + x * 5 + y * 8 - y * 8' 'x << 3'
x * 3 + x * 5 + y * 8 - y * 8  ==  x << 3 : DOGRULANDI
$ ./dogrula ifade '(x + y) * (x + y) - (x * x + 2 * x * y + y * y)' '0'
(x + y) * (x + y) - (x * x + 2 * x * y + y * y)  ==  0 : DOGRULANDI
$ ./dogrula ifade '(x + 1) * (x - 1) - (x * x - 1)' '0'
(x + 1) * (x - 1) - (x * x - 1)  ==  0 : DOGRULANDI
```

`(a * 2) / 2 → a` 64 bitlik işaretsiz tamsayılarda **yanlış**: *a* = 2⁶³ için *a* · 2 taşıp 0 oluyor, 0 / 2 = 0 ≠ *a*. Yanlış olan kural `(A * B) / C -> A * (B / C)`: matematikte (gerçel sayılarda, tamsayılarda) doğru, ama 2⁶⁴ modunda değil. egg makalesi bu örneği gerçel aritmetik varsayımıyla veriyor ve orada doğru; kural, **hangi cebirde** geçerli olduğu söylenmeden kullanılırsa yanlış kod üretir. Diğer üç çıktı (halka aksiyomlarından türetilenler) 2⁶⁴ modunda da doğru: ℤ/2⁶⁴ℤ bir değişmeli halka (Ders 6.23) ve halka aksiyomları orada geçerli. Bölme ise bir halka işlemi değil.

Çeviri doğrulaması burada kuralları tek tek ispatlamaktan (Ders 19.8) daha az iş: yalnızca girdiyle çıktıyı karşılaştırıyoruz; aradaki yüz binlerce e-düğüm, kaç kural uygulandığı önemli değil.

## 5. Sertifika denetimi: Ders 19.20'nin sihirli sayıları

Ders 19.8'de çarpma içeren 32 bitlik bir eşitliği Z3'e ispatlatamamıştık. Sabite bölmede doğrulama başka bir biçim alıyor: üretici çıktısıyla birlikte bir **sertifika** veriyor (*p*, *m*, *e*) ve doğrulayıcı, Ders 19.20'nin teoremine dayanarak yalnızca sertifikayı denetliyor: *m* gerçekten ⌈2ᵖ / *d*⌉ mi, *m d* − 2ᵖ ≤ 2^(*p*−*W*) mi? İki 128 bitlik çarpma ve iki karşılaştırma, üreticinin kodundan bağımsız yazılmış:

```c
    if (argc == 6 && !strcmp(argv[1], "bolen")) {       /* sertifika: 128 bitlik tamsayilarla, uretecten bagimsiz */
        int Wb = atoi(argv[2]); unsigned __int128 d = strtoull(argv[3], 0, 0), m = 0; int pp = atoi(argv[5]);
        for (const char *c = argv[4]; *c; c++) m = m * 10 + (unsigned)(*c - '0');
        unsigned __int128 iki = (unsigned __int128)1 << pp;
        int tavan = m * d >= iki && (m - 1) * d < iki;   /* m = tavan(2^p / d) */
        int sinir = m * d - iki <= ((unsigned __int128)1 << (pp - Wb));
        printf("d = %s, W = %d: m = tavan(2^%d/d) %s; e = m d - 2^p <= 2^(p-W) %s -> %s\n", argv[3], Wb, pp, tavan ? "evet" : "HAYIR", sinir ? "evet" : "HAYIR",
               tavan && sinir ? "sertifika gecerli: her x < 2^W icin taban(x m / 2^p) = taban(x / d)" : "SERTIFIKA GECERSIZ");
        return !(tavan && sinir);
    }
```

```text
$ ./dogrula bolen 64 7 21081993227096630419 67
d = 7, W = 64: m = tavan(2^67/d) evet; e = m d - 2^p <= 2^(p-W) evet -> sertifika gecerli: her x < 2^W icin taban(x m / 2^p) = taban(x / d)
$ ./dogrula bolen 32 7 4908534052 35
d = 7, W = 32: m = tavan(2^35/d) HAYIR; e = m d - 2^p <= 2^(p-W) HAYIR -> SERTIFIKA GECERSIZ
$ ./dogrula bolen 32 7 4908534053 34
d = 7, W = 32: m = tavan(2^34/d) HAYIR; e = m d - 2^p <= 2^(p-W) HAYIR -> SERTIFIKA GECERSIZ
```

Doğru sertifika kabul, bir birim küçük *m* ve bir eksik *p* reddediliyor. Ölçek farkı çarpıcı. Ders 19.20 her 32 bitlik böleni 2³² girdiyle yaklaşık 3 saniyede sınamıştı; 10⁶ bölen için bu 35 gün, 64 bit için hiç bitmez. Sertifika denetimi:

```text
$ time (bolen sertifika 32 2 1000000 | ./dogrula bolen_akis 32)
999980 sertifika denetlendi, 0 gecersiz
        0.87 real
$ time (bolen sertifika 64 2 1000000 | ./dogrula bolen_akis 64)
999980 sertifika denetlendi, 0 gecersiz
        0.70 real
$ bolen sertifika 32 2 20 | awk '{ if ($1 == 7) $2 = $2 - 1; print }' | ./dogrula bolen_akis 32
  GECERSIZ: d = 7, m = 4908534052, p = 35
15 sertifika denetlendi, 1 gecersiz
```

(2'nin kuvvetleri kaydırma olduğu için sertifika üretilmiyor: 10⁶ − 1 bölenin 20'si.) Bir milyon bölenin hem 32 hem 64 bitlik sihirli sayıları bir saniyenin altında, her biri **bütün** girdiler için ispatlı. Değiştirilmiş tek bir sertifika yakalanıyor.

Bu üç katmanlı bir güven zinciri: teoremin ispatı (bir kez, kâğıtta ya da Lean'de, Faz 22), denetleyicinin doğruluğu (on satır, gözle okunabilir) ve her çıktının sertifikasının denetlenmesi (mikrosaniyeler). Üreticinin kendisi (bölümleri, döngüleri, Hacker's Delight'ın işaretli algoritması) güvenilen tabanın **dışında** kalıyor.

## 6. Gerçek dünyada

| Sistem | Ne doğruluyor | Nasıl |
| --- | --- | --- |
| **Alive2** (Lopes ve diğ., PLDI 2021) | LLVM'in her optimizasyon geçişinin girdi ve çıktı IR'ı | SMT ile; tanımsız davranış ve `poison` değerleri modellenmiş; LLVM'de 90'dan fazla hata buldu |
| **CompCert** | yazmaç atamasını ve bazı optimizasyonları | kendisi doğrulanmış bir **denetleyici**, sezgisel (doğrulanmamış) bir atayıcının çıktısını her derlemede kontrol ediyor (Rideau ve Leroy, 2010) |
| **Necula'nın doğrulayıcısı** (PLDI 2000) | GCC'nin optimizasyonlarını | simülasyon bağıntısı arayan sembolik yürütme |
| **CakeML** | bütün derleyici | üreticinin kendisi ispatlı (birinci yol) |
| **Vellvm**, **CertiKOS**, **seL4** | IR, işletim sistemi çekirdekleri | birinci yol |

Çeviri doğrulamasının sınırları da var. Döngüler: iki döngülü programın eşdeğerliği genel olarak karar verilemez (Ders 14.9); doğrulayıcılar ya döngüleri sınırlı sayıda açıyor (sınırlı model denetimi; o zaman yalnızca küçük girdiler için ispat) ya da iki programın döngüleri arasında bir **simülasyon bağıntısı** (değişmez) bulmaya çalışıyor. Ders 19.14'ün döngü dönüşümlerini bu derste doğrulamadık; onları `sina.sh` ile sınadık, polihedral modelin kendisi ise (Fourier–Motzkin, yasallık koşulları) üreticinin içine gömülmüş bir ispattı. Kayan nokta: Ders 19.16'nın FFT codelet'leri gerçel sayılarda DFT'ye eşit ama `double`'da değil; onları "DFT'nin yuvarlama hatası içinde" diye doğrulamak, hata sınırlarını da ispatlamayı gerektiriyor (Ders 19.21'in konusu). Ve doğrulayıcının kendi anlam modeli: AArch64'ün kaydırma kuralını yanlış modellesek 19.4'ün hatasını bulamazdık. Doğrulayıcı ancak modeli kadar güvenilir.

---

## Alıştırmalar

**1** – `dogrula asm`'a `udiv` ve `msub` desteği var. `secici kurallar.txt 'x % 10'` çıktısını doğrula. AArch64'te sıfıra bölmenin sonucu nedir ve doğrulayıcı onu nasıl modelliyor?

**2** – Ders 19.6'nın `cebir.txt` kurallarına `A / A -> 1` ekleyip `(x + 1) / (x + 1)`'i doyur. Çıktıyı doğrula. Hangi girdi kuralı çürütüyor?

**3** – Ders 19.4'ün düzeltilmiş kaydırma kuralıyla (Ders 19.8, alıştırma 2) `(x << 40) << 30`'u yeniden üret ve doğrula. Ne üretiliyor?

**4** – Bir doğrulayıcının **kendisinin** hatalı olduğunu nasıl anlarsın? Doğrulayıcıyı sınamanın bir yolunu öner.

<details>
<summary>Cevaplar</summary>

**1** – `x % 10` için `secici` `udiv` + `msub` üretiyor (bölen `movz` ile yazmaçta). Doğrulayıcı `udiv`'i `(ite (= b 0) 0 (bvudiv a b))` olarak modelliyor: AArch64'te sıfıra bölme tuzak üretmez, 0 döndürür. SMT-LIB'in `bvudiv`'i ise sıfıra bölmede tüm bitleri 1 olan değeri döndürüyor; modelin bu farkı bilmesi gerekiyor. Bölen sabit (10) olduğu için bu durum burada ortaya çıkmıyor ve doğrulama başarılı olmalı.

**2** – `A / A -> 1` ℤ/2⁶⁴ℤ'de **0 dışındaki** her *A* için doğru; *A* = 0'da `0 / 0` C'de tanımsız, SMT-LIB'de tüm bitler 1, AArch64'te 0. `(x + 1) / (x + 1)` için karşı örnek *x* = 2⁶⁴ − 1 (x + 1 = 0). Kuralın bir koşula ihtiyacı var: `? A != 0`, ama bu genellikle derleme anında bilinemez; derleyiciler bu yüzden bu kuralı uygulamıyor.

**3** – Düzeltilmiş kuralın koşulu `K + M < 64` değil, uygulanmıyor; `secici` iki ayrı `lsl` üretiyor (`lsl x9, x0, #40`, `lsl x0, x9, #30`) ve doğrulayıcı onu ispatlıyor. Daha iyi bir kural, `K + M >= 64` durumunda ifadeyi doğrudan `0`'a çevirmek olurdu: `(A << K) << M -> 0 ? (K + M) >> 6`.

**4** – Doğrulayıcıya bilerek **yanlış** çıktılar vermek (mutasyon sınaması): üretilen assembly'de bir komutu değiştirip (`add` yerine `sub`, bir kaydırma miktarını bir artırıp) doğrulayıcının her seferinde `HATALI CEVIRI` dediğini görmek. Hiç "hatalı" demeyen bir doğrulayıcı, büyük olasılıkla her şeye "doğru" diyordur. Ek olarak, doğrulayıcının anlam modelini (komutların SMT karşılıklarını) gerçek donanımda rastgele girdilerle sınamak: `lsl x0, x0, x9`'u bir C sürücüsünden çağırıp sonucu modelin öngördüğüyle karşılaştırmak. Bu, Ders 19.4'teki fark sınamasının doğrulayıcının kendisine uygulanması.

</details>

---

## Kaynaklar

- Amir Pnueli, Michael Siegel ve Eli Singerman, "Translation Validation", *TACAS* 1998.
- George C. Necula, "Translation Validation for an Optimizing Compiler", *PLDI* 2000.
- Xavier Leroy, "Formal Verification of a Realistic Compiler", *Communications of the ACM* 52(7), 2009.
- Silvain Rideau ve Xavier Leroy, "Validating Register Allocation and Spilling", *Compiler Construction* 2010.
- Nuno P. Lopes, Juneyoung Lee, Chung-Kil Hur, Zhengyang Liu ve John Regehr, "Alive2: Bounded Translation Validation for LLVM", *PLDI* 2021.
- Xuejun Yang, Yang Chen, Eric Eide ve John Regehr, "Finding and Understanding Bugs in C Compilers", *PLDI* 2011.
- Ramana Kumar, Magnus O. Myreen, Michael Norrish ve Scott Owens, "CakeML: A Verified Implementation of ML", *POPL* 2014.

**Sıradaki ders:** Faz projesi. Matris ve sinyal işleme için bir DSL: matematiksel tanımdan e-graph ile sadeleştirilmiş, otomatik ayarlanmış, doğrulanmış SIMD C kodu üreten bir araç.

---

## Ek: dogrula'nın tam kaynağı

<details>
<summary>dogrula.c</summary>

```c
/* dogrula.c: uretilen kodu kaynagiyla SMT uzerinden karsilastiran ceviri dogrulayicisi (Ders 19.23).
   dogrula asm f.s 'ifade'       AArch64 cikti (Ders 19.4'un secici'si) ile kaynak ifade 64 bitte esit mi
   dogrula ifade 'sol' 'sag'     iki ifade 64 bitte esit mi (Ders 19.6'nin egraf'i: girdi ve cikti)
   dogrula bolen W d m p         sabite bolme sertifikasi: m = tavan(2^p / d) ve m d - 2^p <= 2^(p - W) mi (Ders 19.20)
   dogrula bolen_akis W          ayni denetim, standart girdiden "d m p" satirlari icin */
#include <ctype.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ---- ifade agaci ---- */
enum { DEG, SAB, TOPLA, CIKAR, CARP, BOL, MOD, VE, VEYA, XOR, SOLA, SAGA, DEGIL, EKSI, FONK };
typedef struct { int op, a, b; uint64_t d; char ad[16]; } Dugum;
static Dugum N[1 << 14];
static int nd;
static int dugum(int op, int a, int b, uint64_t d, const char *ad) {
    N[nd] = (Dugum){op, a, b, d, ""};
    if (ad) snprintf(N[nd].ad, sizeof N[nd].ad, "%s", ad);
    return nd++;
}
static const char *p;
static void bos(void) { while (isspace((unsigned char)*p)) p++; }
static int ifade(void);
static int birincil(void) {
    bos();
    if (*p == '(') { p++; int e = ifade(); bos(); p++; return e; }
    if (*p == '~') { p++; return dugum(DEGIL, birincil(), -1, 0, NULL); }
    if (*p == '-') { p++; return dugum(EKSI, birincil(), -1, 0, NULL); }
    if (isdigit((unsigned char)*p)) return dugum(SAB, -1, -1, strtoull(p, (char **)&p, 0), NULL);
    char ad[16]; int n = 0;
    while ((isalnum((unsigned char)*p) || *p == '_') && n < 15) ad[n++] = *p++;
    ad[n] = 0; bos();
    if (*p == '(') { p++; int a = ifade(); bos(); p++; return dugum(FONK, a, -1, 0, ad); }
    return dugum(DEG, -1, -1, 0, ad);
}
static int carpimsal(void) { int e = birincil(); for (;;) { bos(); int op = *p == '*' ? CARP : *p == '/' ? BOL : *p == '%' ? MOD : -1; if (op < 0) return e; p++; e = dugum(op, e, birincil(), 0, NULL); } }
static int toplamsal(void) { int e = carpimsal(); for (;;) { bos(); int op = *p == '+' ? TOPLA : *p == '-' && p[1] != '>' ? CIKAR : -1; if (op < 0) return e; p++; e = dugum(op, e, carpimsal(), 0, NULL); } }
static int kaydirma(void) { int e = toplamsal(); for (;;) { bos(); int op = !strncmp(p, "<<", 2) ? SOLA : !strncmp(p, ">>", 2) ? SAGA : -1; if (op < 0) return e; p += 2; e = dugum(op, e, toplamsal(), 0, NULL); } }
static int ve(void) { int e = kaydirma(); for (;;) { bos(); if (*p != '&') return e; p++; e = dugum(VE, e, kaydirma(), 0, NULL); } }
static int xor(void) { int e = ve(); for (;;) { bos(); if (*p != '^') return e; p++; e = dugum(XOR, e, ve(), 0, NULL); } }
static int ifade(void) { int e = xor(); for (;;) { bos(); if (*p != '|') return e; p++; e = dugum(VEYA, e, xor(), 0, NULL); } }

static int W = 64;
/* ---- SMT-LIB 2 ---- */
static const char *smt_op[] = {"", "", "bvadd", "bvsub", "bvmul", "bvudiv", "bvurem", "bvand", "bvor", "bvxor", "bvshl", "bvlshr", "bvnot", "bvneg"};
static char ekstra[4096];                                /* log2, us2 icin taze degiskenler ve kosullari */
static int ntaze;
static void smt(int e, FILE *o) {
    Dugum *d = &N[e];
    if (d->op == DEG) { fprintf(o, "%s", d->ad); return; }
    if (d->op == SAB) { fprintf(o, "(_ bv%llu %d)", (unsigned long long)d->d, W); return; }
    if (d->op == FONK) {                                 /* log2(e): e = 1 << L olan taze L; us2(e): e 2'nin kuvveti mi */
        char *b; size_t n; FILE *m = open_memstream(&b, &n);
        int ilk = !strcmp(d->ad, "us2a") || !strcmp(d->ad, "us2e");
        fprintf(m, "%s", ilk ? (!strcmp(d->ad, "us2a") ? "(bvsub " : "(bvadd ") : "");
        smt(d->a, m);
        if (ilk) fprintf(m, " (_ bv1 %d))", W);
        fclose(m);
        int L = ntaze++;
        snprintf(ekstra + strlen(ekstra), sizeof ekstra - strlen(ekstra),
                 "(declare-const L%d (_ BitVec %d))\n(assert (bvult L%d (_ bv%d %d)))\n", L, W, L, W, W);
        if (!strcmp(d->ad, "log2")) {
            snprintf(ekstra + strlen(ekstra), sizeof ekstra - strlen(ekstra), "(assert (= %s (bvshl (_ bv1 %d) L%d)))\n", b, W, L);
            fprintf(o, "L%d", L);
        } else fprintf(o, "(ite (= %s (bvshl (_ bv1 %d) L%d)) (_ bv1 %d) (_ bv0 %d))", b, W, L, W, W);
        free(b);
        return;
    }
    fprintf(o, "(%s ", smt_op[d->op]); smt(d->a, o);
    if (d->b >= 0) { fprintf(o, " "); smt(d->b, o); }
    fprintf(o, ")");
}

/* ---- AArch64 alt kumesinin sembolik yurutulmesi: her yazmac bir SMT terimi ---- */
static char *yz[32];                                     /* x0..x30 */
static char *bicim(const char *f, ...) __attribute__((format(printf, 1, 2)));
#include <stdarg.h>
static char *bicim(const char *f, ...) { va_list a; va_start(a, f); char *s; vasprintf(&s, f, a); va_end(a); return s; }
static int yazmac(const char *s) { if (s[0] != 'x') { fprintf(stderr, "yazmac bekleniyordu: %s\n", s); exit(2); } return atoi(s + 1); }
static char *kaynak(char *s) {                           /* "x3" ya da "#12" */
    if (s[0] == '#') return bicim("(_ bv%llu 64)", strtoull(s + 1, 0, 0));
    return yz[yazmac(s)];
}
static char *kaydirmali(char *r, char *ek) {             /* x5, lsl #3 */
    char *t = kaynak(r);
    if (ek && !strncmp(ek, "lsl", 3)) return bicim("(bvshl %s (_ bv%d 64))", t, atoi(strchr(ek, '#') + 1));
    if (ek && !strncmp(ek, "lsr", 3)) return bicim("(bvlshr %s (_ bv%d 64))", t, atoi(strchr(ek, '#') + 1));
    return t;
}
static char *asm_yurut(const char *dosya) {
    FILE *f = fopen(dosya, "r"); if (!f) { perror(dosya); exit(1); }
    yz[0] = "x"; yz[1] = "y"; yz[2] = "z";
    for (int i = 3; i < 32; i++) yz[i] = "tanimsiz";
    char satir[256];
    while (fgets(satir, sizeof satir, f)) {
        char *p = satir; while (isspace((unsigned char)*p)) p++;
        if (!*p || *p == '.' || *p == '_' ) continue;
        char op[16], *arg[5] = {0}; int na = 0;
        sscanf(p, "%15s", op);
        if (!strcmp(op, "ret")) break;
        char *q = p + strlen(op);
        for (char *t = strtok(q, ",\n"); t && na < 5; t = strtok(NULL, ",\n")) { while (isspace((unsigned char)*t)) t++; arg[na++] = t; }
        int d = yazmac(arg[0]);
        char *sonuc;
        if (!strcmp(op, "movz") || !strcmp(op, "movk")) {   /* movz xd, #imm, lsl #s */
            unsigned long long v = strtoull(arg[1] + 1, 0, 0); int s = arg[2] ? atoi(strchr(arg[2], '#') + 1) : 0;
            if (!strcmp(op, "movz")) sonuc = bicim("(_ bv%llu 64)", v << s);
            else sonuc = bicim("(bvor (bvand %s (_ bv%llu 64)) (_ bv%llu 64))", yz[d], ~(0xFFFFull << s), v << s);
        }
        else if (!strcmp(op, "mov")) sonuc = kaynak(arg[1]);
        else if (!strcmp(op, "mvn")) sonuc = bicim("(bvnot %s)", kaynak(arg[1]));
        else if (!strcmp(op, "neg")) sonuc = bicim("(bvneg %s)", kaynak(arg[1]));
        else if (!strcmp(op, "madd") || !strcmp(op, "msub"))
            sonuc = bicim("(%s %s (bvmul %s %s))", op[1] == 'a' ? "bvadd" : "bvsub", kaynak(arg[3]), kaynak(arg[1]), kaynak(arg[2]));
        else if (!strcmp(op, "lsl") || !strcmp(op, "lsr")) {
            /* AArch64: yazmacla kaydirmada miktarin yalniz alt 6 biti kullanilir */
            char *m = arg[2][0] == '#' ? kaynak(arg[2]) : bicim("(bvand %s (_ bv63 64))", kaynak(arg[2]));
            sonuc = bicim("(%s %s %s)", op[2] == 'l' ? "bvshl" : "bvlshr", kaynak(arg[1]), m);
        }
        else if (!strcmp(op, "udiv")) sonuc = bicim("(ite (= %s (_ bv0 64)) (_ bv0 64) (bvudiv %s %s))", kaynak(arg[2]), kaynak(arg[1]), kaynak(arg[2]));
        else {
            char *a = kaynak(arg[1]), *b = kaydirmali(arg[2], arg[3]);
            const char *f2 = !strcmp(op, "add") ? "bvadd" : !strcmp(op, "sub") ? "bvsub" : !strcmp(op, "mul") ? "bvmul" : !strcmp(op, "and") ? "bvand" :
                             !strcmp(op, "orr") ? "bvor" : !strcmp(op, "eor") ? "bvxor" : NULL;
            if (f2) sonuc = bicim("(%s %s %s)", f2, a, b);
            else if (!strcmp(op, "bic")) sonuc = bicim("(bvand %s (bvnot %s))", a, b);
            else if (!strcmp(op, "orn")) sonuc = bicim("(bvor %s (bvnot %s))", a, b);
            else if (!strcmp(op, "eon")) sonuc = bicim("(bvxor %s (bvnot %s))", a, b);
            else { fprintf(stderr, "bilinmeyen komut %s\n", op); exit(2); }
        }
        yz[d] = sonuc;
    }
    fclose(f);
    return yz[0];
}
/* C anlami: x << n, n >= 64 tanimsiz; SMT'de bvshl 0 verir. Kaynak ifadenin anlami olarak SMT'ninkini aliyoruz. */
static char dad[16][16]; static int ndad;
static void degisken_topla(int e) {                      /* ifadedeki degisken adlari; asm icin x, y, z hep var */
    if (e < 0) return;
    if (N[e].op == DEG) { for (int i = 0; i < ndad; i++) if (!strcmp(dad[i], N[e].ad)) return; strcpy(dad[ndad++], N[e].ad); return; }
    degisken_topla(N[e].a); degisken_topla(N[e].b);
}
static int z3_sor(const char *sol, const char *sag, int asm_kip) {
    FILE *o = fopen("sorgu.smt2", "w");
    if (asm_kip) for (const char *v = "xyz"; *v; v++) { int var = 0; for (int i = 0; i < ndad; i++) if (dad[i][0] == *v && !dad[i][1]) var = 1; if (!var) { dad[ndad][0] = *v; dad[ndad][1] = 0; ndad++; } }
    for (int i = 0; i < ndad; i++) fprintf(o, "(declare-const %s (_ BitVec 64))\n", dad[i]);
    fprintf(o, "%s(assert (not (= %s %s)))\n(check-sat)\n(get-value (", ekstra, sol, sag);
    for (int i = 0; i < ndad; i++) fprintf(o, "%s ", dad[i]);
    fprintf(o, "))\n");
    fclose(o);
    FILE *z = popen("z3 -T:60 sorgu.smt2", "r");
    char s[512]; int r = -1;
    if (fgets(s, sizeof s, z)) r = !strncmp(s, "unsat", 5) ? 1 : !strncmp(s, "sat", 3) ? 0 : -1;
    if (r == 0) {                                        /* modeldeki degerler: ((x #x...) (y #x...)) */
        printf("  karsi ornek:");
        while (fgets(s, sizeof s, z)) {
            char *q = strstr(s, "#x"), *ad = s;
            if (!q) continue;
            while (*ad == '(' || *ad == ' ') ad++;
            ad[strcspn(ad, " ")] = 0;
            printf(" %s = 0x%.16s", ad, q + 2);
        }
        printf("\n");
    }
    pclose(z);
    return r;
}
static char *smt_dizgi(int e) { char *b; size_t n; FILE *m = open_memstream(&b, &n); smt(e, m); fclose(m); return b; }
int main(int argc, char **argv) {
    if (argc == 4 && !strcmp(argv[1], "asm")) {
        char *a = asm_yurut(argv[2]);
        p = argv[3]; int e = ifade(); ekstra[0] = 0;
        degisken_topla(e);
        int r = z3_sor(smt_dizgi(e), a, 1);
        printf("%s: %s\n", argv[3], r == 1 ? "DOGRULANDI (uretilen kod her 64 bitlik girdide kaynagin anlamini hesapliyor)" : r == 0 ? "HATALI CEVIRI" : "bilinmiyor (zaman asimi)");
        return r == 1 ? 0 : 1;
    }
    if (argc == 4 && !strcmp(argv[1], "ifade")) {
        p = argv[2]; int a = ifade(); p = argv[3]; int b = ifade(); ekstra[0] = 0;
        degisken_topla(a); degisken_topla(b);
        int r = z3_sor(smt_dizgi(a), smt_dizgi(b), 0);
        printf("%s  ==  %s : %s\n", argv[2], argv[3], r == 1 ? "DOGRULANDI" : r == 0 ? "ESIT DEGIL" : "bilinmiyor");
        return r == 1 ? 0 : 1;
    }
    if (argc == 6 && !strcmp(argv[1], "bolen")) {       /* sertifika: 128 bitlik tamsayilarla, uretecten bagimsiz */
        int Wb = atoi(argv[2]); unsigned __int128 d = strtoull(argv[3], 0, 0), m = 0; int pp = atoi(argv[5]);
        for (const char *c = argv[4]; *c; c++) m = m * 10 + (unsigned)(*c - '0');
        unsigned __int128 iki = (unsigned __int128)1 << pp;
        int tavan = m * d >= iki && (m - 1) * d < iki;   /* m = tavan(2^p / d) */
        int sinir = m * d - iki <= ((unsigned __int128)1 << (pp - Wb));
        printf("d = %s, W = %d: m = tavan(2^%d/d) %s; e = m d - 2^p <= 2^(p-W) %s -> %s\n", argv[3], Wb, pp, tavan ? "evet" : "HAYIR", sinir ? "evet" : "HAYIR",
               tavan && sinir ? "sertifika gecerli: her x < 2^W icin taban(x m / 2^p) = taban(x / d)" : "SERTIFIKA GECERSIZ");
        return !(tavan && sinir);
    }
    if (argc == 3 && !strcmp(argv[1], "bolen_akis")) {   /* standart girdiden "d m p" satirlari */
        int Wb = atoi(argv[2]); long n = 0, kotu = 0; char ds[64], ms[64]; int pp;
        while (scanf("%63s %63s %d", ds, ms, &pp) == 3) {
            unsigned __int128 d = 0, m = 0;
            for (const char *c = ds; *c; c++) d = d * 10 + (unsigned)(*c - '0');
            for (const char *c = ms; *c; c++) m = m * 10 + (unsigned)(*c - '0');
            unsigned __int128 iki = (unsigned __int128)1 << pp;
            int iyi = m * d >= iki && (m - 1) * d < iki && m * d - iki <= ((unsigned __int128)1 << (pp - Wb));
            n++; kotu += !iyi;
            if (!iyi && kotu <= 3) printf("  GECERSIZ: d = %s, m = %s, p = %d\n", ds, ms, pp);
        }
        printf("%ld sertifika denetlendi, %ld gecersiz\n", n, kotu);
        return kotu != 0;
    }
    fprintf(stderr, "kullanim: dogrula asm f.s 'ifade' | ifade 'sol' 'sag' | bolen W d m p | bolen_akis W\n");
    return 2;
}
```

</details>

