---
title: "20.21 Katmanlar arası hata ayıklama"
description: "Bir hata hangi katmanda: DSL programında mı, dil tanımının şablonlarında mı, tezgâhın kendisinde mi? Üç katmana bilerek konmuş üç hata ve her birinin belirtisi; #line ile LLDB'nin bir hesap programında DSL satırlarında durup değişkenleri göstermesi; iki arka ucun farklı sonuç vermesiyle (228,125'e karşı 22,72) hatanın şablon katmanına daraltılması; tez motoruna eklenen köken (provenance) kipi: üretilen her parçanın hangi şablondan ve kaynağın hangi satırından geldiğini yorum olarak yazmak; meta katmandaki bir hatanın ağaçta 'grup' düğümleri olarak görünmesi ve önyükleme sabit noktasının onu hemen yakalaması; belirti → katman tablosu; köken izleme, kaynak haritaları ve derleyicilerin ara döküm seçenekleri."
---

Ders 18.10'da üretilen kodda hata ayıklamanın tek bir katmanı vardı: DSL programı ve ondan üretilen C. `#line` ile C derleyicisinin ve LLDB'nin DSL satırlarını göstermesini sağladık. Bu fazın araçlarında katman sayısı arttı. Ders 20.17'nin zincirinde bir yanlış sonucun dört olası kaynağı var: DSL programı (`vki.hsp`), dilin tanımı (`hesap.tez`), tezgâhın kendi tanımı (`tez.tez`) ve ortak motor (`tez_motor.h`). Belirti hep en alttaki katmanda görünüyor: bir sayı yanlış çıkıyor. Bu ders, belirtiden kaynağa giden yolu kurallara bağlıyor ve bunun için tezgâha bir araç ekliyor: **köken** (provenance) bilgisi.

---

## 1. Katmanlar

```text
seviye 2   tez.tez ──(tez0/tez1)──▶ tez          tezgâhın kendisi: gramerden ayrıştırıcı, şablondan tablo
seviye 1   hesap.tez ──tez──▶ hesap               dil tanımı: hesap dilinin ayrıştırıcısı ve şablonları
seviye 0   vki.hsp ──hesap──▶ vki.c ──cc──▶ vki   program: VKİ hesabı
```

Bir hata her seviyede olabilir ve her seviyenin hatası alttaki **bütün** çıktıları etkiler: `hesap.tez`'deki bir hata her hesap programını, `tez.tez`'deki bir hata her dili. Aşağıdaki üç deney her seviyeye bir hata koyuyor.

## 2. Seviye 0: programdaki hata

```text
$ cat vki_hata.hsp
olsun kilo = 72;
olsun boy = 1.78;
olsun vki = kilo / boy * boy;
yaz "VKI" vki;
$ ./hesap vki_hata.hsp > vki_hata.c && cc -g -O0 -o vki_hata vki_hata.c && ./vki_hata
VKI 72
```

Parantez unutulmuş: `kilo / boy * boy` = (72 / 1,78) · 1,78 = 72. Hata programda; ama programcı bunu, DSL'i kullanan biri gibi **DSL düzeyinde** bulabilmeli. `hesap`'ın şablonları her deyimden önce `#line` yazdığı için (Ders 20.17), LLDB üretilen C'yi değil `.hsp` dosyasını gösteriyor:

```text
$ lldb -b -o "b vki_hata.hsp:3" -o run -o "frame variable" -o next -o "p v_vki" -o "p v_kilo / (v_boy * v_boy)" ./vki_hata
(lldb) b vki_hata.hsp:3
Breakpoint 1: where = vki_hata`main + 60 at vki_hata.hsp:3:20, address = 0x000000010000049c
(lldb) run
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 1.1
       frame #0: 0x000000010000049c vki_hata`main at vki_hata.hsp:3:20
   1   	olsun kilo = 72;
   2   	olsun boy = 1.78;
-> 3   	olsun vki = kilo / boy * boy;
    	                   ^
   4   	yaz "VKI" vki;
(lldb) frame variable
(double) v_kilo = 72
(double) v_boy = 1.78
(double) v_vki = NaN
(lldb) next
(lldb) p v_vki
(double) 72
(lldb) p v_kilo / (v_boy * v_boy)
(double) 22.724403484408533
```

Kesme noktası bir DSL satırına konuldu, kaynak penceresi DSL dosyası, adım adım ilerleme DSL deyimleri üzerinde. Değişkenler `v_` önekiyle görünüyor (üretilen C'nin adları; Ders 18.10'daki gibi bir LLDB biçimlendiricisi bunu da gizleyebilir). Doğru formülü LLDB'de denemek, hatanın programda olduğunu doğruluyor.

**Kural:** İki arka uç aynı yanlış sonucu veriyorsa, hata büyük olasılıkla programda.

## 3. Seviye 1: şablondaki hata

`hesap.tez`'de bir yazım hatası:

```text
  bolu     = " * $1" ;
```

```text
$ ./tez hesap_b.tez > hesap_b.c && cc -O2 -o hesap_b hesap_b.c
$ ./hesap_b vki.hsp > v.c && cc -o v v.c && ./v
VKI 228.125
ideal kilo (VKI 22) 69.7048
$ ./hesap_py vki.hsp > v.py && python3 v.py
VKI 22.724403484408533
ideal kilo (VKI 22) 69.7048
```

Program doğru (Ders 20.17'de 22,7244 veriyordu) ama C arka ucu 228,125, Python arka ucu 22,72 diyor. İki arka uç aynı ağaçtan, farklı şablonlarla çalışıyor; **farklı** sonuçlar, hatayı şablonlara (seviye 1) daraltıyor. Ders 20.17'deki iki arka uç burada bir hata ayıklama aracına dönüştü: fark testi (Ders 18.19), hangi katmana bakılacağını söylüyor.

Hangi şablon? Üretilen C'de `v_kilo * (v_boy * v_boy)` görülüyor ama bu ifadenin hangi parçasının hangi şablondan geldiği metinden anlaşılmıyor. Motora küçük bir ekleme: `TEZ_KOKEN` ortam değişkeni varsa, her şablon uygulamasının önüne bir yorum yazılıyor: düğüm türü, kip, kaynak dosya ve satır:

```c
static int koken = -1;                             /* TEZ_KOKEN ortam degiskeni: her sablonun kokenini yorum olarak yaz */
static void isle(Dugum *d, const char *kip) {
    const Sablon *s = sablon_bul(d->tur, kip);
    if (koken < 0) koken = getenv("TEZ_KOKEN") != NULL;
    if (s && koken && d->satir) fprintf(cikti, "/*[%s%s%s %s:%d]*/", d->tur, *kip ? "@" : "", kip, girdi_adi, d->satir);
    if (s) { sablonu_uygula(s->metin, d, kip); return; }
    ...
```

```text
$ TEZ_KOKEN=1 ./hesap_b vki.hsp | grep "double v_vki"
    double v_vki = /*[degisken vki.hsp:4]*/v_kilo/*[bolu vki.hsp:4]*/ * /*[parantez vki.hsp:4]*/(/*[degisken vki.hsp:4]*/v_boy/*[carpi vki.hsp:4]*/ * /*[degisken vki.hsp:4]*/v_boy);
```

`/*[bolu vki.hsp:4]*/ *`: kaynağın 4. satırındaki bir **bölme** düğümü, `bolu` şablonuyla bir `*` üretmiş. Hata `hesap.tez`'deki `bolu` satırında. Köken yorumu, iki koordinatı birlikte veriyor: **hangi kural** (şablon) ve **hangi girdi** (DSL satırı). `#line` yalnızca ikincisini veriyordu.

**Kural:** Arka uçlar farklı sonuç veriyorsa ya da üretilen kodun bir parçası yanlışsa, hata şablonlarda; köken yorumu hangi şablon olduğunu söyler.

## 4. Seviye 2: tezgâhtaki hata

Şimdi hatayı tezgâhın kendi tanımına koyalım. `tez.tez`'in `secenek` şablonunda, kurulan düğümün adını veren `$2@yapici` yerine `0`:

```text
  secenek = "... ? yap(0, c_, n_, sa_) : ..." ;
```

Düzgün çalışan `tez1` bu tanımı işleyip `tezb`'yi üretiyor; `tezb` ile hesap dilinin derleyicisi yeniden üretiliyor:

```text
$ ./tez1 tez_b.tez > tezb.c && cc -O2 -o tezb tezb.c
$ ./tezb hesap.tez > hesap_m.c && cc -O2 -o hesap_m hesap_m.c
$ ./hesap_m vki.hsp
kilo72boy1.78vkikiloboyboy"VKI"vki"ideal kilo (VKI 22)"22boyboy
$ ./hesap_m vki.hsp -agac
(liste
  (grup
    kilo
    (grup
      (grup 72 liste)
      liste))
  ...
```

Belirti bambaşka: çıktı C değil, sözcüklerin art arda dizilmesi. Ağaç ipucunu veriyor: `tanim`, `ifade`, `carpim` gibi düğüm adlarının hiçbiri yok, her şey `grup`. Hesap dilinin şablonları düğüm adlarına bağlı olduğu için hiçbiri uygulanmıyor ve motor varsayılan kuralla sözcükleri yazıyor (Ders 20.17). Gramer (`hesap.tez`) doğru olduğuna göre, gramerden üretilen **ayrıştırıcı** yanlış: hata, ayrıştırıcıyı üreten katmanda. Köken kipi bunu da gösteriyor; bu kez tezgâhın kendisini köken kipinde çalıştırarak:

```text
$ TEZ_KOKEN=1 ./tezb hesap.tez | grep -A 2 "k_Deyim(void) {"
/*[kural hesap.tez:5]*/static Dugum *k_Deyim(void) {
    return /*[secenekler hesap.tez:5]*/({ Dugum *s_ = 0;/*[secenek hesap.tez:5]*/
        if (!s_) s_ = ({ int k_ = konum, ... ) ? yap(0, c_, n_, sa_) : (konum = k_, (Dugum *)0); });
```

`yap(0, ...)` metni, `hesap.tez`'in 5. satırındaki kuralın bir `secenek` düğümü için `secenek` şablonundan çıkmış. `secenek` hesap dilinin değil `tez` dilinin bir düğüm türü; şablonu `tez.tez`'de. Köken yorumları, hangi seviyenin şablonundan geldiklerini düğüm türüyle söylüyor: `tanim`, `bolu` gibi türler seviye 1'in, `kural`, `secenek` gibi türler seviye 2'nin.

Bu hatanın bir de **kendiliğinden** yakalandığı bir yer var: önyükleme sabit noktası (Ders 20.18).

```text
$ ./tezb tez.tez > tezb2.c && cc -O2 -o tezb2 tezb2.c && ./tezb2 tez.tez > tezb3.c
$ cmp tezb2.c tezb3.c
tezb2.c tezb3.c differ: char 1, line 1
$ head -c 100 tezb3.c
tezDil"dil""gramer"KuralKural"sablonlar"SablondilKural"="Secenekler";"kuralSeceneklerSecenek"|"...
```

Bozuk şablonlarla üretilen `tezb2`'nin ayrıştırıcısı da bozuk; `tez.tez`'i okuyunca hesap dilindekiyle aynı belirtiyi veriyor ve sabit nokta en ilk karakterde kırılıyor. Tezgâhın şablonlarındaki bir hata, tezgâhın **kendisini** de etkilediği için önyükleme testi, meta katmanın en ucuz ve en güçlü testi: bir dil tanımı bile yazmadan, tezgâhın kendi kendini üretebildiğini sınamak.

**Kural:** Bütün diller birden bozulduysa ya da önyükleme sabit noktası kırıldıysa, hata tezgâhta. Ağaçta beklenen düğüm adlarının olmaması, ayrıştırıcı üreticisine işaret ediyor.

## 5. Belirti → katman

| Belirti | Olası katman | İlk bakılacak araç |
| --- | --- | --- |
| Sonuç yanlış, iki arka uç **aynı** yanlışı veriyor | program (seviye 0) | `#line` + LLDB, DSL satırında kesme noktası |
| Arka uçlar **farklı** sonuç veriyor | dil tanımının şablonları (seviye 1) | fark testi, `TEZ_KOKEN` |
| C derleyicisi hata veriyor, `#line` DSL satırını gösteriyor | program ya da şablon | hata DSL'de yazılabilir bir şey mi? (ör. tanımsız ad) yoksa üretilen C mi bozuk? |
| Geçerli bir program reddediliyor ya da ağaç yanlış (`-agac`) | dilin grameri (seviye 1) ya da tezgâh (seviye 2) | `-agac`; gramerdeki kural doğruysa tezgâh |
| Bütün diller bozuk, önyükleme sabit noktası kırık | tezgâh (seviye 2) | `cmp tez1.c tez2.c`, `TEZ_KOKEN` |
| Yalnızca tek bir girdide çöküş | herhangi biri | girdiyi küçült (aşağıda) |

Son satır ayrı bir teknik istiyor: hatayı tetikleyen girdiyi **küçültmek**. Zeller'in **delta debugging**'i (2002), başarısız bir girdiden parçalar silip hâlâ başarısız olan en küçük girdiyi buluyor; John Regehr'in **C-Reduce**'u, Csmith'in bulduğu binlerce satırlık programları birkaç satıra indirmek için bunu C'ye uyguluyor. Ders 20.20'deki rastgele sınayıcıların bulduğu her hata, bir küçültücüyle birlikte gelmeli: 70 satırlık rastgele bir programdan çok, onu tetikleyen 3 satırlık özü anlamak kolay.

## 6. Gerçek dünyada köken

- **Köken izleme** (origin tracking; van Deursen, Klint ve Tip, 1993): bir yeniden yazma ya da çeviri sırasında her çıktı parçasının, onu üreten kurala ve girdideki konuma bağlantısını otomatik olarak tutmak. ASF+SDF'te ortaya çıktı; Spoofax'ın Stratego'su ve Rascal bugün kullanıyor (bir editör hatası tıklanınca DSL kaynağına gitmek).
- **Kaynak haritaları** (source maps): TypeScript, Babel ve küçültücüler, üretilen JavaScript'in her konumunu kaynak dosyadaki konuma bağlayan bir yan dosya yazıyor; tarayıcının hata ayıklayıcısı kaynağı gösteriyor. `#line`'ın web karşılığı; bir yan dosya olduğu için üretilen kodu kirletmiyor (bizim `TEZ_KOKEN` yorumlarının aksine).
- **DWARF**: C derleyicisinin `-g` ile yazdığı hata ayıklama bilgisi, `#line`'ın gösterdiği dosyayı kaydediyor; LLDB'nin `.hsp` dosyasını göstermesi bu yüzden.
- **Ara dökümler**: GCC'nin `-fdump-tree-all`'ı ve LLVM'in `-print-after-all`'ı, bir derleyicinin her geçişinden sonraki ara temsili yazıyor; bir yanlış derlemenin **hangi geçişte** ortaya çıktığını bulmak için. Katmanlar arası hata ayıklamanın bir derleyicinin içindeki hali. LLVM'in `opt-bisect-limit`'i ve `bugpoint`'i, hatalı geçişi ve hatayı tetikleyen en küçük girdiyi otomatik olarak arıyor.

---

## Alıştırmalar

**1** – `TEZ_KOKEN` yorumları Python arka ucunun çıktısını bozar (Python'da `/* */` yorum değil). Köken bilgisini, hedef dilden bağımsız olarak, ayrı bir **kaynak haritası** dosyasına nasıl yazarsın? Haritada hangi bilgiler olmalı?

**2** – Bölüm 4'teki hatanın `tezb`'nin **kendi** ayrıştırıcısını neden bozmadığını açıkla: `tezb`, `tez.tez`'i nasıl doğru okuyabildi de `tezb2` okuyamadı?

**3** – `vki_hata.hsp`'yi `hesap_py` ile de çalıştır. Python çıktısı ne olur? Bu, Bölüm 5'teki ilk kuralı nasıl destekler?

**4** – Ders 20.20'deki rastgele sınayıcının bulduğu hata için bir küçültücü tasarla: rastgele bir S0 programından hangi parçaları silebilirsin ki program hâlâ geçerli kalsın ve hata hâlâ görünsün?

<details>
<summary>Cevaplar</summary>

**1** – Motor, çıktıya yazdığı her parçanın **çıktıdaki** konumunu (satır, sütun) sayar ve köken yorumu yerine bir yan dosyaya "çıktı satır:sütun → şablon adı, kaynak dosya:satır" kaydı yazar. Haritada en az: çıktı konum aralığı, kaynak dosya, kaynak satır (ve sütun), parçayı üreten şablonun türü ve kipi; çok katmanlı zincirler için şablonun **kendisinin** hangi `.tez` dosyasının hangi satırında tanımlandığı. Kaynak haritası biçimi (Source Map v3) bu bilgileri sıkıştırılmış olarak tutuyor; hata ayıklayıcılar onu okuyup kaynağı gösteriyor.

**2** – `tezb`'nin ayrıştırıcısını bozuk şablonlar **üretmedi**: `tezb.c`'yi düzgün çalışan `tez1` üretti, `tez1`'in kendi gömülü şablonları doğruydu. `tezb`'nin içinde yalnızca **gömülü şablon tablosu** bozuk; `tezb`'nin ayrıştırıcısı sağlam. Bozuk şablonlar ilk kez `tezb`'nin **ürettiği** programlarda (hesap_m ve tezb2) etkili oluyor. Ders 20.18'deki "değişiklik iki nesilde yayılır" gözleminin bir hata için hali: hatanın etkisi bir nesil gecikiyor ve önyükleme testi bu yüzden iki nesil çalıştırılmalı.

**3** – Python çıktısı da 72 (çünkü `kilo / boy * boy` Python'da da soldan sağa hesaplanıyor). İki bağımsız arka uç aynı "yanlış" sonucu verdiği için hata ikisinde ortak olan şeyde, yani programda ya da ortak ön yüzde (gramer, ağaç). Ağaç `-agac` ile kontrol edilince doğru (bölme, sonra çarpma) çıkıyor; geriye program kalıyor.

**4** – Silinebilecek parçalar: bir fonksiyonun tamamı (başka bir fonksiyon ona çağrı yapmıyorsa), bir `if`'in bir kolu (yerine öteki kolu koyarak), bir işlemin bir argümanı (işlemi argümanlardan biriyle değiştirerek), bir çağrının tamamı (yerine bir sabit). Her adımdan sonra program yeniden yazdırılıp sınayıcıyla denenir: hata hâlâ görünüyorsa küçültme kabul edilir. Ağaç üzerinde çalışan bu tür küçültücülere "hiyerarşik delta debugging" (Misherghi ve Su, 2006) deniyor; dilin gramerini bildikleri için her zaman geçerli programlar üretiyorlar.

</details>

---

## Kaynaklar

- Arie van Deursen, Paul Klint ve Frank Tip, "Origin Tracking", *Journal of Symbolic Computation* 15(5–6), 1993.
- Andreas Zeller ve Ralf Hildebrandt, "Simplifying and Isolating Failure-Inducing Input", *IEEE Transactions on Software Engineering* 28(2), 2002.
- John Regehr ve diğerleri, "Test-Case Reduction for C Compiler Bugs", *PLDI* 2012 (C-Reduce).
- Ghassan Misherghi ve Zhendong Su, "HDD: Hierarchical Delta Debugging", *ICSE* 2006.
- *Source Map Revision 3 Proposal*, 2011 (kaynak haritası biçimi).
- DWARF Debugging Information Format Committee, *DWARF Debugging Information Format, Version 5*, 2017.

**Sıradaki ders:** Faz projesi. Kendini üretebilen mini dil tezgâhı: ikinci bir dili (durum makinesi) sıfırdan tanımlamak, tezgâhın kendi kendini üretmesini ve bütün dilleri bir sınama paketiyle birlikte korumak.
