---
title: "16.22 Faz projesi: SSA tabanlı orta katman"
description: "Fazın bitiş projesi: MiniC derleyicisinin yeni orta katmanı ve bütün geçişlerden kurulan standart boru hattı (-p=O): satır içi açma, SSA, SCCP, GVN, cebir, LICM, güç azaltma, agresif ölü kod, CFG sadeleştirme, gözetleme deliği, SSA'dan çıkış ve kopya birleştirme; iç içe bir döngünün optimizasyon öncesi ve sonrası IR'ı; test programlarında çalışan komut sayılarındaki azalma; testler ve rastgele programlarla sınama; faz boyunca doğrulayıcının ve rastgele programların yakaladığı hatalar; orta katmanın boyutu; Faz 16'nın özeti ve Faz 17'ye köprü; derleyicinin tam kaynağı."
---

Faz 16 boyunca MiniC'ye bir ara temsil, onu çalıştıran bir yorumlayıcı, bir veri akışı çerçevesi, SSA ve yirmiye yakın geçiş ekledik. Her geçişi ayrı ayrı sınadık. Bu derste hepsini tek bir boru hattında birleştiriyor, Faz 15'in test programlarında ne kazandırdığını ölçüyor ve fazı özetliyoruz. Dersin sonunda derleyicinin bütün kaynağı var: Faz 15.22'deki gibi, yalnızca bu dersten derleyiciyi yeniden kurmak mümkün.

---

## 1. Boru hattı

`-p=O`, Ders 16.1'deki sürücünün bir kısaltması:

```cpp
/* ---- gecisler: her ders buraya bir satir ekliyor ---- */
static const Gecis GECISLER[] = {
    {"ssa", ssa_gecisi, nullptr, "SSA'ya gecis: Cytron, budanmis"},                         /* 16.8 */
    {"ssa-minimal", ssa_minimal, nullptr, "SSA'ya gecis: Cytron, minimal"},
    {"ssa-yari", ssa_yari, nullptr, "SSA'ya gecis: Cytron, yari budanmis"},
    {"ssa-braun", ssa_braun, nullptr, "SSA'ya gecis: Braun ve digerleri"},
    {"kopya", kopya_yay, nullptr, "SSA'da kopya yayma"},                                     /* 16.9 */
    {"cikis-saf", ssa_cikis_saf, nullptr, "SSA'dan cikis: onculde kopya (saf)"},
    {"cikis", ssa_cikis, nullptr, "SSA'dan cikis: kritik kenar + paralel kopya"},
    {"birlestir", kopya_birlestir, nullptr, "kopya birlestirme: cakismayan yazmaclari tek yazmac yap"},
    {"katla", sabit_katla, nullptr, "sabit katlama"},                                       /* 16.10 */
    {"cebir", cebir, nullptr, "cebirsel sadelestirme"},
    {"lvn", lvn, nullptr, "yerel deger numaralandirma"},
    {"gozetleme", gozetleme, nullptr, "gozetleme deligi: carpma/bolme yerine kaydirma, atlama zincirleri"},   /* 16.11 */
    {"sccp", sccp, nullptr, "seyrek kosullu sabit yayilimi"},                               /* 16.12 */
    {"sabit-yay", sabit_yay_kosulsuz, nullptr, "kosulsuz sabit yayilimi (butun kenarlar calisabilir)"},
    {"dce", dce, nullptr, "olu kod: kullanilmayan tanimlar"},                              /* 16.13 */
    {"adce", adce, nullptr, "agresif olu kod: kontrol bagimliligiyla"},
    {"cfg-sade", cfg_sade, nullptr, "CFG sadelestirme"},
    {"gvn", gvn, nullptr, "baskinlik agacinda deger numaralandirma"},                      /* 16.14 */
    {"onbaslik", onbaslik, nullptr, "her donguye bir onbaslik blogu"},                      /* 16.15 */
    {"licm", licm, nullptr, "dongu degismezlerini disari alma"},                           /* 16.16 */
    {"guc-azalt", guc_azalt, nullptr, "induksiyon degiskenleriyle guc azaltma"},
    {"ac4", dongu_ac, nullptr, "en ic donguleri 4 kez acma (SSA disinda)"},               /* 16.17 */
    {"tam-ac", tam_ac, nullptr, "sabit sayida donen kucuk donguleri tamamen acma (SSA disinda)"},
    {"satir-ici", nullptr, satir_ici, "kucuk ve tek yerden cagrilan fonksiyonlari satir ici acma"},   /* 16.21 */
    {nullptr, nullptr, nullptr, nullptr},
};
static const Analiz ANALIZLER[] = {
    {"canli", canli_yaz, nullptr, "canlilik: bloklarin use/def ve IN/OUT kumeleri (-iz: turlar)"},   /* 16.5 */
    {"canli-komut", canli_komut_yaz, nullptr, "her komuttan sonra canli yazmaclar"},
    {"ilksiz", ilksiz_yaz, nullptr, "ilk degeri verilmeden kullanilabilecek degiskenler"},
    {"sira", sira_karsilastir, nullptr, "ziyaret sirasinin cozucuye etkisi"},                        /* 16.4 */
    {"erisen", erisen_yaz, nullptr, "erisen tanimlar"},                                              /* 16.6 */
    {"ud", kullanim_tanim_yaz, nullptr, "kullanim-tanim ve tanim-kullanim zincirleri"},
    {"kullanilabilir", kullanilabilir_yaz, nullptr, "kullanilabilir ifadeler"},
    {"dom", dom_yaz, nullptr, "baskinlik agaci ve baskinlik siniri"},                               /* 16.7 */
    {"phi", phi_karsilastir, nullptr, "SSA cesitlerinin phi sayilari"},
    {"dongu", dongu_yaz, nullptr, "dogal donguler, ic ice gecme, onbasliklar"},
    {"postdom", postdom_yaz, nullptr, "sonra-baskinlik agaci ve ters baskinlik siniri"},
    {"vektor", vektor_yaz, nullptr, "a[i] = ifade donguleri icin NEON'lu C kodu (once -p=ssa,kopya)"},   /* 16.19 */
    {"takma", nullptr, takma_yaz, "Andersen ve Steensgaard isaretci analizi (butun program)"},   /* 16.20 */
    {"cagri", nullptr, cagri_yaz, "cagri grafi ve ozyinelemeli bilesenler"},                         /* 16.21 */
    {nullptr, nullptr, nullptr, nullptr},
};
```

```text
$ ./minic -p=liste | tail -1
  O              standart sira (Ders 16.22)
```

Sıra (sürücünün `O` açılımı): `satir-ici, ssa, kopya, sccp, gvn, cebir, licm, guc-azalt, kopya, cebir, sccp, gvn, adce, cfg-sade, gozetleme, dce, cikis, birlestir, cfg-sade`. Sıranın gerekçeleri, fazın derslerinden:

1. **`satir-ici`** önce ve SSA'dan önce (Ders 16.21): sonraki her geçiş açılmış gövdeleri görsün; SSA, açılan `don`'ların φ'lerini kendisi kursun.
2. **`ssa`, `kopya`** (16.8, 16.9): bütün optimizasyonlar SSA'da; indirgemenin bıraktığı son ek kopyaları hemen yayılıyor, yoksa güç azaltma IV'leri tanımıyor (16.17'de `tam-ac`'ın bu yüzden ilk denemede başarısız olduğunu gördük).
3. **`sccp`, `gvn`, `cebir`** (16.12, 16.14, 16.10): sabitler, fazlalıklar, cebirsel kimlikler. GVN, güç azaltmadan önce çalışmalı: aynı adresin iki hesabı iki ayrı IV'ye dönüşmesin (16.16).
4. **`licm`, `guc-azalt`** (16.16), ardından yeniden `kopya` ve `cebir`: güç azaltmanın ön başlığa koyduğu `0 + m` gibi başlangıç değerleri sadeleşsin.
5. **`sccp`, `gvn`** ikinci kez: önceki geçişlerin açtığı yeni fırsatlar (geçiş sırası problemi, 16.10).
6. **`adce`, `cfg-sade`** (16.13): döngüsel ölü IV'ler, gereksiz dallar, boş bloklar.
7. **`gozetleme`** (16.11) sonlara doğru: bölmeleri çarpmalara açmak, önceki geçişlerin anlamaya çalıştığı yapıyı bozmasın (`x / 7`'yi tanıyan bir sabit katlama, dört komutluk sihirli çarpım dizisini tanımaz).
8. **`dce`, `cikis`, `birlestir`, `cfg-sade`** (16.13, 16.9): son temizlik, SSA'dan çıkış, kopyaların birleştirilmesi ve çıkışın böldüğü kenarlardan kalan boş blokların silinmesi.

## 2. Öncesi ve sonrası

Faz 15'in `isaretci.c` testindeki iki boyutlu dizi toplamı, iç içe iki döngü:

```c
int topla(int m[][3], int n) { int s = 0; for (int i = 0; i < n; i++) for (int j = 0; j < 3; j++) s += m[i][j]; return s; }
```

İndirgemeden hemen sonra:

```text
$ ./minic -cfg -f=topla testler/isaretci.c
fonk topla(m, n)
B0:
    m = param 0
    n = param 1
    s = 0
    i = 0
    atla B1
B1:                                ; onculler: B0 B5
    t1 = kucuk.i32 i, n
    dal t1, B2, B6
B2:                                ; onculler: B1
    j = 0
    atla B3
B3:                                ; onculler: B2 B4
    t2 = kucuk.i32 j, 3
    dal t2, B4, B5
B4:                                ; onculler: B3
    t3 = carp.i64 i, 12
    t4 = topla.ptr m, t3
    t5 = carp.i64 j, 4
    t6 = topla.ptr t4, t5
    t7 = yukle.i32 [t6]
    s = topla.i32 s, t7
    t9 = j
    j = topla.i32 t9, 1
    atla B3
B5:                                ; onculler: B3
    t11 = i
    i = topla.i32 t11, 1
    atla B1
B6:                                ; onculler: B1
    don s
B7:
    don 0
```

Boru hattından sonra:

```text
$ ./minic -p=O -f=topla testler/isaretci.c
fonk topla(m, n)
B0:
    on31' = param 0
    n.1 = param 1
    i.2 = 0
    s.2 = 0
    atla B1
B1:                                ; onculler: B0 B5
    t1 = kucuk.i32 i.2, n.1
    dal t1, B8, B6
B3:                                ; onculler: B4 B8
    t2 = kucuk.i32 j.2, 3
    dal t2, B4, B5
B4:                                ; onculler: B3
    t7 = yukle.i32 [t6']
    s.2 = topla.i32 s.2, t7
    j.2 = topla.i32 j.2, 1
    t6' = topla.ptr t6', 4
    atla B3
B5:                                ; onculler: B3
    i.2 = topla.i32 i.2, 1
    on31' = topla.ptr on31', 12
    atla B1
B6:                                ; onculler: B1
    don s.2
B8:                                ; onculler: B1
    t6' = on31'
    j.2 = 0
    atla B3
```

İç döngünün gövdesi (B4) on komuttan beşe indi: bir yükleme, iki toplama, işaretçi artırma ve geri atlama. `m[i][j]`'nin adres hesabı (`i * 12`, `+ m`, `j * 4`, `+`) iki işaretçi IV'ye dönüştü: dış döngüde 12'şer artan `on31'` (satırın başı) ve iç döngüde 4'er artan `t6'`. Son ek `++`'ların kopyaları gitti, `s`, `i` ve `j`'nin SSA sürümleri birleştirilip tek yazmaçta toplandı. Dış döngünün işaretçi IV'si birleştirmeden sonra doğrudan `param 0`'ın yazmacına oturdu: `m` başka hiçbir yerde kullanılmıyordu. Ders 16.16'daki Clang çıktısıyla karşılaştırınca eksik olanlar LFTR (`i` ve `j` yalnızca döngü testleri için yaşıyor) ve art-indeksli adresleme (bir arka yüz işi).

## 3. Ölçüm

Faz 15'in sekiz test programında, `vki.c` için Ders 2.13'ün girdi dosyasıyla, çalışan IR komutu sayıları:

```text
$ for t in testler/*.c; do ...; done           # optimizasyonsuz, -p=O, azalma
testler/aritmetik.c          450       334   %25.8
testler/bagli_liste.c       2453      1946   %20.7
testler/dizgi.c              366       266   %27.3
testler/isaretci.c           727       543   %25.3
testler/kontrol.c            729       634   %13.0
testler/ozyineleme.c      655566    472836   %27.9
testler/struct.c             360       224   %37.8
testler/vki.c               1356      1005   %25.9
```

Her programda daha az komut: `kontrol.c`'de yüzde 13, ötekilerde yüzde 20 ile 38 arası. En büyük kazanç `struct.c`'de (struct alanlarının adres hesapları ve kopyaları). `kontrol.c` en az kazananı: kodunun çoğu kısa döngüler, `switch` karşılaştırma zincirleri ve `printf` çağrıları; boru hattının sabite bölmeyi (`i % 3`) birkaç komutluk çarpma dizisine açması da IR komut sayısını artırıyor (Alıştırma 1). `ozyineleme.c`'nin yarım milyonluk sayısının çoğu `fib`, `ack` ve `hanoi`'nin özyinelemeli çağrıları: bu fonksiyonlar zaten birkaç komut ve satır içi açılamıyor. `vki.c`'nin sayıları girdi okuma döngülerinden.

Bu sayılar IR komutları. Gerçek bir makinede kazanç dağılımı farklı: bir çarpmayı toplamaya çevirmek (güç azaltma) ya da bir bölmeyi çarpma ve kaydırmaya (gözetleme deliği) bizim sayacımızda tek komut kazandırıyor ya da kaybettiriyor, işlemcide ise birkaç çevrim kazandırıyor. Ters yönde, bizim sayacımızda bedava olan her `yukle` ve `sakla` işlemcide bir önbellek erişimi. IR komut sayısı tekrarlanabilir ve makineden bağımsız bir ölçü; makinedeki gerçek hız için bir arka yüz (komut seçimi, yazmaç ataması, komut zamanlaması) gerekiyor.

## 4. Sınama

Faz 15'in test programları, Clang'ın çıktısına karşı, MiniC'nin bütün çalışma biçimleriyle: ağaç yorumlayıcısı, iki sanal makine, IR yorumlayıcısı ve bu fazın boru hatları:

```text
$ EK_KIPLER="O ssa,kopya,cikis,birlestir tam-ac,O ac4,O" ./test.sh
8 test gecti, 0 test kaldi
```

Rastgele programlar (Ders 16.2'deki `fuzz.py`'nin dallı ve döngülü kipi), aynı boru hatlarıyla:

```text
$ python3 fuzz.py 300 dalli "-calistir -p=O" "-calistir -p=tam-ac,O,ac4,ssa,lvn,cebir,dce,cikis,birlestir"
300 rastgele program, 0 fark
```

İkinci boru hattı kasıtlı olarak tuhaf: önce döngüleri tamamen açıyor, bütün `O`'yu çalıştırıyor, SSA'dan çıktıktan sonra kalan döngüleri dört kez açıp yeniden SSA'ya giriyor ve bir tur daha optimize ediyor. Gerçek bir derleyici bunu yapmaz; ama her geçişin yalnızca kendi alıştığı biçimdeki IR'la değil, başka geçişlerin bıraktığı her biçimle doğru çalıştığını sınıyor.

## 5. Yakalanan hatalar

Fazın kodu yazılırken aşağıdaki hatalar çıktı; her biri bir yöntemin işe yaradığı yer:

| Hata | Nasıl yakalandı | Ders |
| --- | --- | --- |
| C++'ta `void *` dönüşümleri ve enum artırma (23 derleme hatası) | derleyici | 16.1 |
| İşlem adı `xor`, C++'ın ayrılmış bir sözcüğü (`^`'nin yazılışı) | derleyici | 16.1 |
| İşaretçi farkı (`p - q`): işlenenler `ptr`, sonuç `i64`; indirgeme "tip uyuşmazlığı" ile duruyordu | test (`isaretci.c`) | 16.2 |
| SCCP'nin kopyaya çevirdiği φ'ler, kalan φ'lerin önünde kalıyordu | doğrulayıcı ("phi bloğun başında değil") | 16.12 |
| Döngü açmanın kopyaladığı geçiciler birden çok kez tanımlı; SSA onları yeniden adlandırmıyordu | doğrulayıcı ("t58 4 kez tanımlanmış") | 16.17 |
| Güç azaltma kendi ürettiği artırmalardan yeni IV'ler türetip hiç bitmiyordu | test (zaman aşımı) | 16.16 |
| Ölü bir φ, ölü bir dalın silinmesini engelliyordu | çıktıyı okumak | 16.13 |
| CFG sadeleştirmesi ulaşılamaz bir bloğu geride bırakıyordu | rastgele program (tohum 1) | 16.13 |
| Tamamen açma, son ek kopyası yüzünden IV'yi tanımıyordu | çıktıyı okumak | 16.17 |
| SCCP aynı turda φ'leri kopyaya çevirip dalları katlarken, kopyaların arkasında kalan φ'lerden katlanan dalın girişi silinmiyordu | rastgele program (300 programlık bu sınamada tohum 91 ve 122) + doğrulayıcı | 16.12 |

Doğrulayıcı (Ders 16.1) bu hataların dördünü, bozuk IR bir sonraki geçişe ulaşmadan yakaladı; rastgele programlar sekiz testin hiçbirinin üretmediği iki durumu buldu. Sonuncusu bu dersin kendisi yazılırken çıktı: 300 programlık sınamanın ilk çalıştırmasında ikinci boru hattı iki programda "φ işlenen sayısı öncül sayısına eşit değil" hatası verdi. SCCP, sabit bulduğu φ'leri kopyaya çevirip phi'leri ancak en sonda yeniden sıralıyordu; arada katlanan bir dal, `phi_kenar_sil`'in ilk φ olmayan komutta durması yüzünden, öne düşen bir kopyanın arkasındaki φ'lere hiç ulaşamıyordu. Düzeltme tek satır (`break` yerine `continue`); 100 ve 200 programlık önceki sınamalar bu durumu üretmemişti. Bölüm 4'teki sonuçlar düzeltmeden sonraki. Ders 15.22'deki gözlem burada da geçerli: derleyici hatalarını en çok bulan şey, derleyicinin kendi tutarlılık denetimleri ve fark testleri. LLVM'de bu ikisinin karşılıkları `-verify-each` ve Csmith gibi rastgele program üreteçleri; Yang ve arkadaşlarının (2011) Csmith ile GCC ve LLVM'de bulduğu yüzlerce hatanın büyük kısmı tam da orta katmandaydı.

## 6. Boyut

```text
$ wc -l *.cpp *.h
     19 ssa.h
     23 dongu.h
     26 dominator.h
     26 gecis.h
     39 bytecode.h
     41 opt.h
     65 veriakisi.h
     79 vm.cpp
     83 gvn.cpp
     90 tip.cpp
     92 main.cpp
     95 vm_govde.h
    102 ast.cpp
    106 ir_yorumla.cpp
    114 gozetleme.cpp
    122 hata.cpp
    125 sccp.cpp
    132 cfg.cpp
    134 ir.h
    135 prosedur.cpp
    136 dominator.cpp
    151 vektor.cpp
    159 gecis.cpp
    160 dce.cpp
    168 ssa_cikis.cpp
    177 bellek.cpp
    182 minic.h
    185 takma.cpp
    224 ssa.cpp
    224 yorumla.cpp
    239 yerel_opt.cpp
    269 ir.cpp
    294 veriakisi.cpp
    299 bytecode.cpp
    322 dongu.cpp
    346 lexer.cpp
    358 indir.cpp
    640 parser.cpp
    798 sema.cpp
   6979 total
```

Orta katman (`ir.*`, `indir`, `cfg`, `ir_yorumla`, `gecis.*`, `veriakisi.*`, `dominator.*`, `ssa*`, `opt.h`, `yerel_opt`, `gozetleme`, `sccp`, `dce`, `gvn`, `dongu.*`, `takma`, `prosedur`, `vektor`) ön yüzden biraz daha büyük. Her geçiş birkaç yüz satır: algoritmaların hepsi kitaplardaki tariflerine yakın kalacak kadar kısa. LLVM'in orta katmanı (`lib/Transforms` ve `lib/Analysis`) bir milyon satırın üzerinde; farkın çoğu bizim yapmadığımız şeyler: kayan noktalı sayılar, istisnalar, atomik işlemler, yüzlerce hedefin maliyet modelleri ve yüzlerce özel durum.

## 7. Faz 16'nın özeti

- **IR.** Kaynak dilden ve makineden bağımsız, sınırsız yazmaçlı üç adresli kod; bloklar ve kontrol akış grafı; her geçişten sonra çalışan bir doğrulayıcı ve bir yorumlayıcı.
- **Analizler.** Kafesler üzerinde sabit nokta olarak veri akışı (canlılık, erişen tanımlar, kullanılabilir ifadeler), baskınlık ve sınırı, döngüler, bağımlılıklar, işaretçiler, çağrı grafı.
- **SSA.** Her değerin tek tanımı; φ-fonksiyonları; iki kurulum algoritması ve doğru bir çıkış.
- **Optimizasyonlar.** Yerel ve global değer numaralandırma, sabit yayılımı, ölü kod, döngü değişmezleri, güç azaltma, döngü dönüşümleri, gözetleme deliği, satır içi açma, vektörleştirme.
- **Yöntem.** Bir optimizasyon programın anlamını korumalı; bu iddia her geçiş için testlerle, rastgele programlarla ve Clang'la karşılaştırarak sınandı.

Son madde bir sonraki fazın sorusu: "programın anlamı" tam olarak ne? Bu fazda anlamı bir yorumlayıcının yaptığı şey olarak tanımladık ve optimizasyonları çalıştırarak sınadık. **Faz 17** anlamı matematiksel olarak tanımlıyor: işlemsel, gösterimsel ve aksiyomatik semantik, tip kuramı ve bir dönüşümün doğruluğunu sınamak yerine **ispatlamak**. Ders 16.12'deki kafes ve sabit nokta orada Cousot'nun soyut yorumlamasına, Ders 16.4'teki "her analiz bir yöne yanılmak zorunda" orada kesin bir teoreme dönüşecek.

---

## Alıştırmalar

**1** – Boru hattından `gozetleme`'yi çıkar ve `bolme.c` (Ders 16.11) ile `kontrol.c`'de çalışan komut sayısına bak. Neden artıyor ya da azalıyor? Gerçek bir makinede hangisi daha hızlı olurdu?

**2** – `O`'nun sırasında `gvn`'yi `licm` ve `guc-azalt`'tan sonraya taşı. `topla`'nın sonucu nasıl değişir?

**3** – LFTR'yi (Ders 16.16, Alıştırma 3) bir geçiş olarak yaz ve `O`'ya ekle. `topla`'nın iç döngüsünde `j` silinebiliyor mu?

**4** – `fuzz.py`'ye `while` döngüleri, `break` ve `continue` ekle. Yeni bir hata bulabiliyor musun?

<details>
<summary>Cevaplar</summary>

**1** – `bolme.c`'de `gozetleme` olmadan sayı **azalır**: her sabite bölme bir `bol` komutu olarak kalır, dört–altı komutluk çarpma dizisine açılmaz. Gerçek bir makinede ise açılmış hali daha hızlı (bölme bir çarpmanın birkaç katı sürüyor, Ders 16.11). IR komut sayısının maliyet modeli olmadığının bir örneği. `kontrol.c`'de `i % 3` gibi işlemler aynı biçimde etkilenir.

**2** – Güç azaltma GVN'den önce çalışırsa `topla`'da iki ayrı `j * 4` ya da `m + ...` hesabı kalabilir ve her biri ayrı bir IV'ye dönüşür; iki işaretçi aynı değeri tutsa da farklı φ'ler olarak kalır. Ders 16.14'teki iyimser olmayan GVN onları birleştiremez (Alıştırma 4).

**3** – İç döngünün testi `j < 3`, `t6' < satir_basi + 12` olur (`satir_basi` dış döngünün o turdaki `on31'`'i). `j` artık yalnızca kendi artırmasıyla kullanılıyor: agresif DCE onu siler. Gövde dört komuta iner. Dış döngüde de `i < n` testi `on31' < m + n * 12` ile değiştirilebilir; ön başlığa bir çarpma ve bir toplama eklenir.

**4** – Sonucu deneyerek gör; hata bulursan önce testi küçült (hangi geçiş? `-p` listesini ikiye bölerek), sonra doğrulayıcının neden yakalamadığını düşün: yakalamalı mıydı?

</details>

---

## Kaynaklar

- Cooper ve Torczon, *Engineering a Compiler*, 3. baskı, Bölüm 8–10.
- Rastello ve Bouchez Tichadou (ed.), *SSA-based Compiler Design*, Springer 2022.
- Muchnick, *Advanced Compiler Design and Implementation*, Bölüm 21 ("Case Studies of Compilers and Future Trends").
- Xuejun Yang, Yang Chen, Eric Eide ve John Regehr, "Finding and Understanding Bugs in C Compilers", PLDI 2011.
- LLVM belgeleri, "LLVM's Analysis and Transform Passes": `llvm.org/docs/Passes.html`.

**Sıradaki faz:** Faz 17, programlama dili semantiği ve tip kuramı.

---

## Ek: Derleyicinin tam kaynağı

Aşağıdaki dosyalar MiniC derleyicisinin Faz 16 sonundaki halinin tamamı. Bir klasöre konup `make` ile derlendiğinde `./test.sh` sekiz testin hepsini geçiyor. Ön yüz Faz 15.22'deki C kaynağının C++'a taşınmış hali (Ders 16.1); `testler/` klasörü Faz 15'inkiyle aynı.

### Yapı ve sınama

<details>
<summary>Makefile</summary>

```makefile
# Makefile: MiniC derleyicisi (C++). "make" hizli surumu, "make hata-ayikla" sanitizer'li surumu derler.
ON_YUZ = main.cpp hata.cpp lexer.cpp tip.cpp ast.cpp parser.cpp sema.cpp bellek.cpp yorumla.cpp bytecode.cpp vm.cpp
ORTA = ir.cpp indir.cpp cfg.cpp ir_yorumla.cpp gecis.cpp veriakisi.cpp dominator.cpp ssa.cpp ssa_cikis.cpp yerel_opt.cpp gozetleme.cpp sccp.cpp dce.cpp gvn.cpp dongu.cpp takma.cpp prosedur.cpp vektor.cpp
KAYNAKLAR = $(ON_YUZ) $(ORTA)
BASLIKLAR = minic.h bytecode.h vm_govde.h ir.h gecis.h veriakisi.h dominator.h ssa.h opt.h dongu.h
BAYRAKLAR = -std=c++20 -Wall -Wextra

minic: $(KAYNAKLAR) $(BASLIKLAR)
	clang++ $(BAYRAKLAR) -O2 -o $@ $(KAYNAKLAR)

hata-ayikla: $(KAYNAKLAR) $(BASLIKLAR)
	clang++ $(BAYRAKLAR) -g -fsanitize=address,undefined -o minic $(KAYNAKLAR)

test: minic
	./test.sh

.PHONY: hata-ayikla test
```

</details>

<details>
<summary>test.sh</summary>

```bash
#!/bin/bash
# test.sh: her test programini clang ile ve MiniC'nin dort calisma bicimiyle calistirip ciktilari karsilastirir.
# EK_KIPLER="ssa ssa,sccp" gibi: IR'i bu gecislerden gecirip bir de oyle calistirir.
cd "$(dirname "$0")"
gecen=0; kalan=0
for t in testler/*.c; do
    girdi=/dev/null; [ -f "${t%.c}.girdi" ] && girdi="${t%.c}.girdi"
    clang -std=c11 -w -o gecici/yerel "$t" || { echo "$t: clang derleyemedi"; continue; }
    beklenen=$(gecici/yerel < "$girdi"; echo "cikis $?")
    hepsi=1
    for kip in -yorumla switch goto ir $EK_KIPLER; do
        case $kip in
            -yorumla) sonuc=$(./minic -yorumla "$t" < "$girdi" 2>&1; echo "cikis $?") ;;
            switch) sonuc=$(MINIC_DAGITIM=switch ./minic "$t" < "$girdi" 2>&1; echo "cikis $?") ;;
            goto) sonuc=$(./minic "$t" < "$girdi" 2>&1; echo "cikis $?") ;;
            ir) sonuc=$(./minic -calistir "$t" < "$girdi" 2>&1; echo "cikis $?") ;;
            *) sonuc=$(./minic -calistir -p=$kip "$t" < "$girdi" 2>&1; echo "cikis $?") ;;   # -p= gecis listesi
        esac
        if [ "$sonuc" != "$beklenen" ]; then
            hepsi=0
            echo "FARK: $t ($kip)"
            diff <(echo "$beklenen") <(echo "$sonuc") | head -10
        fi
    done
    if [ $hepsi = 1 ]; then gecen=$((gecen+1)); else kalan=$((kalan+1)); fi
done
echo "$gecen test gecti, $kalan test kaldi"
```

</details>

<details>
<summary>fuzz.py</summary>

```python
# fuzz.py: rastgele tamsayi ifadeleri ureten fark testi. Her programi clang (-O0) ve MiniC calistirir.
# "dalli": if/else ve for donguleri de uretir (Ders 16.22).
# Tanimsiz davranistan kacinmak icin: bolende |1, kaydirmada &31. Isaretli tasma clang -O0'da da sarar.
import random, subprocess, sys
TIPLER = ["char", "int", "unsigned", "long"]
def ifade(d, degiskenler):
    if d == 0 or random.random() < 0.25:
        if random.random() < 0.5: return random.choice(degiskenler)
        return random.choice(["0", "1", "-1", "7", "255", "-128", "65535", "100000", "2147483647", "4000000000u", "3000000000L", "'a'"])
    r = random.random()
    a, b = ifade(d - 1, degiskenler), ifade(d - 1, degiskenler)
    if r < 0.55:
        op = random.choice(["+", "-", "*", "&", "|", "^", "<", ">", "<=", ">=", "==", "!="])
        return f"({a} {op} {b})"
    if r < 0.65: return f"({a} {random.choice(['/', '%'])} (({b}) | 1))"
    if r < 0.72: return f"({a} {random.choice(['<<', '>>'])} (({b}) & 15))"
    if r < 0.85: return f"(({random.choice(TIPLER)})({a}))"
    if r < 0.92: return f"({random.choice(['-', '~', '!'])} {a})"
    return f"({a} ? {b} : {ifade(d - 1, degiskenler)})"
def deyimler(n, girinti, degiskenler, derinlik):
    # Faz 16: optimizasyonlari sinamak icin dallar ve sinirli donguler de uret
    s = []
    for _ in range(n):
        r = random.random()
        if derinlik < 2 and r < 0.15:
            s.append(f"{girinti}if ({ifade(2, degiskenler)}) {{")
            s += deyimler(2, girinti + "    ", degiskenler, derinlik + 1)
            s.append(f"{girinti}}} else {{")
            s += deyimler(2, girinti + "    ", degiskenler, derinlik + 1)
            s.append(f"{girinti}}}")
        elif derinlik < 2 and r < 0.25:
            i = f"i{derinlik}"
            s.append(f"{girinti}for (int {i} = 0; {i} < {random.randint(0, 6)}; {i}++) {{")
            s += deyimler(2, girinti + "    ", degiskenler + [i], derinlik + 1)
            s.append(f"{girinti}}}")
        else:
            hedef = random.choice([d for d in degiskenler if d[0] == "v"])
            op = random.choice(["=", "+=", "-=", "^=", "*="])
            s.append(f"{girinti}{hedef} {op} {ifade(3, degiskenler)};")
            s.append(f'{girinti}printf("%ld\\n", (long){hedef});')
    return s
def program(tohum):
    random.seed(tohum)
    satirlar = ["#include <stdio.h>", "int main(void) {"]
    degiskenler = []
    for i in range(6):
        t = random.choice(TIPLER); ad = f"v{i}"
        satirlar.append(f"    {t} {ad} = {random.choice(['3', '-5', '200', '-70000', '4000000000u', '123456789012L', '0'])};")
        degiskenler.append(ad)
    satirlar += deyimler(12, "    ", degiskenler, 0) if DALLI else deyimler(12, "    ", degiskenler, 2)
    satirlar.append("    return 0;\n}")
    return "\n".join(satirlar)
# kullanim: python3 fuzz.py [n] [dalli] ["-calistir -p=ssa" ...]: ek kipler MiniC'ye verilecek bayraklar
n = int(sys.argv[1]) if len(sys.argv) > 1 else 200
DALLI = len(sys.argv) > 2 and sys.argv[2] == "dalli"
EK = [k.split() for k in sys.argv[3:]]
fark = 0
for t in range(n):
    open("gecici/fz.c", "w").write(program(t))
    subprocess.run(["clang", "-std=c11", "-O0", "-w", "-o", "gecici/fz", "gecici/fz.c"], check=True)
    yerel = subprocess.run(["gecici/fz"], capture_output=True, text=True).stdout
    for kip in [["./minic", "-yorumla"], ["./minic"]] + [["./minic"] + e for e in EK]:
        m = subprocess.run(kip + ["gecici/fz.c"], capture_output=True, text=True)
        if m.stdout != yerel:
            fark += 1
            print(f"tohum {t} {' '.join(kip)}: fark"); print(m.stderr[:500])
            break
print(f"{n} rastgele program, {fark} fark")
```

</details>

### Başlıklar

<details>
<summary>minic.h</summary>

```cpp
/* minic.h: MiniC derleyicisinin ortak tanimlari. */
#ifndef MINIC_H
#define MINIC_H
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

/* ---- konum ---- */
typedef struct { int satir, sutun, ofset, uzunluk; } Konum;

/* ---- token turleri ---- */
typedef enum {
    T_SON, T_AD, T_SAYI, T_DIZGI,
    /* anahtar sozcukler (alfabetik; lexer.c'deki ANAHTARLAR ile ayni sira) */
    K_BREAK, K_CASE, K_CHAR, K_CONTINUE, K_DEFAULT, K_DO, K_ELSE, K_FOR, K_IF, K_INT,
    K_LONG, K_RETURN, K_SIZEOF, K_STATIC, K_STRUCT, K_SWITCH, K_UNSIGNED, K_VOID, K_WHILE,
    /* isaretler */
    P_SOLPAR, P_SAGPAR, P_SOLKOSE, P_SAGKOSE, P_SOLSUSLU, P_SAGSUSLU,
    P_NOKTALI, P_VIRGUL, P_NOKTA, P_OK, P_SORU, P_IKINOKTA,
    P_ARTI, P_EKSI, P_YILDIZ, P_BOLU, P_YUZDE, P_VE, P_VEYA, P_SAPKA, P_TILDE, P_UNLEM,
    P_KUCUK, P_BUYUK, P_KE, P_BE, P_ESITESIT, P_ESITDEGIL, P_VEVE, P_VEYAVEYA,
    P_SOLKAY, P_SAGKAY, P_ARTIARTI, P_EKSIEKSI,
    P_ESIT, P_ARTIESIT, P_EKSIESIT, P_CARPESIT, P_BOLESIT, P_YUZDEESIT,
    P_VEESIT, P_VEYAESIT, P_SAPKAESIT, P_SOLKAYESIT, P_SAGKAYESIT,
    T_TUR_SAYISI
} TokTur;

typedef enum { S_INT, S_UNSIGNED, S_LONG } SayiTuru;   /* bir sayi sabitinin C turu */

typedef struct {
    TokTur tur;
    Konum k;
    int64_t deger;          /* T_SAYI */
    SayiTuru sayi_turu;
    char *metin;            /* T_AD: ad; T_DIZGI: kacislari cozulmus icerik */
    int uzunluk;            /* T_DIZGI: icerigin bayt sayisi (sondaki 0 haric) */
} Token;

extern const char *TOKEN_ADLARI[T_TUR_SAYISI];

/* ---- kaynak ve hatalar (hata.c) ---- */
typedef struct { const char *ad; const char *metin; int boy; } Kaynak;
extern Kaynak kaynak;
extern int hata_sayisi, uyari_sayisi;
extern bool renkli;
void hata(Konum k, const char *bicim, ...);
void hata_aralikli(Konum imlec, Konum a, Konum b, const char *bicim, ...);
void hata_duzeltmeli(Konum k, const char *ekle, const char *bicim, ...);
void uyari(Konum k, const char *bicim, ...);
void not_(Konum k, const char *bicim, ...);
void *arena_al(size_t boy);                    /* hic serbest birakilmayan bellek */
char *arena_kopya(const char *s, int n);
template <class T> T *yeni() { return static_cast<T *>(arena_al(sizeof(T))); }   /* sifirlanmis bir T */

/* ---- lexer (lexer.c) ---- */
Token *tokenlere_ayir(int *n);                 /* kaynak'i okur; sonda T_SON */
int64_t sayi_cevir(const char *s, int taban, bool *tasti);

/* ---- tipler (tip.c) ---- */
typedef enum { TP_VOID, TP_CHAR, TP_INT, TP_UNSIGNED, TP_LONG, TP_ISARETCI, TP_DIZI, TP_STRUCT, TP_FONK } TipTur;
typedef struct Tip Tip;
typedef struct Uye { char *ad; Tip *tip; int ofset; Konum k; struct Uye *sonraki; } Uye;
typedef struct Param { char *ad; Tip *tip; Konum k; int ofset; struct Param *sonraki; struct Sembol *sembol; } Param;  /* ofset: cercevedeki yeri */
struct Tip {
    TipTur tur;
    int boyut, hiza;
    Tip *taban;             /* isaretci ve dizi: gosterilen/eleman tipi; fonk: donus tipi */
    int uzunluk;            /* dizi: eleman sayisi (-1: bilinmiyor) */
    char *ad;               /* struct etiketi */
    Uye *uyeler;            /* struct */
    bool tam;               /* struct govdesi goruldu mu */
    Param *paramlar;        /* fonk */
    int param_sayisi;
    bool degisken_arg;      /* printf gibi ... */
};
extern Tip *tip_void, *tip_char, *tip_int, *tip_unsigned, *tip_long;
extern Tip *tip_hata;                          /* tipi belirlenemeyen ifadeler: sonraki denetimler susar */
Tip *isaretci(Tip *taban);
Tip *dizi(Tip *eleman, int n);
bool tamsayi_mi(Tip *t);
bool skaler_mi(Tip *t);                         /* tamsayi ya da isaretci */
bool isaretli_mi(Tip *t);
int  derece(Tip *t);                            /* tamsayi donusum derecesi */
bool ayni_tip(Tip *a, Tip *b);
void tip_yaz(Tip *t, char *tampon, int boy);   /* "int *[3]" gibi */
const char *tip_metni(Tip *t);                  /* dongusel tampon kullanir */

/* ---- AST (ast.c) ---- */
typedef enum {
    /* ifadeler */
    D_SAYI, D_DIZGI, D_AD, D_IKILI, D_TEKLI, D_ADRES, D_ICERIK, D_ATAMA, D_BILESIK,
    D_ONEK, D_SONEK, D_MANTIK_VE, D_MANTIK_VEYA, D_KOSUL, D_CAGRI, D_INDIS, D_UYE, D_OK,
    D_SIZEOF_TIP, D_SIZEOF_IFADE, D_CAST,
    D_YUKLE, D_DONUSUM, D_CURUME,              /* yalnizca semantik analizin ekledikleri */
    D_VIRGUL,
    /* deyimler */
    D_BLOK, D_IFADE_DEYIMI, D_EGER, D_IKEN, D_YAP, D_ICIN, D_DON, D_KIR, D_DEVAM,
    D_SECIM, D_DURUM, D_VARSAYILAN, D_BOS, D_YEREL,
    /* ust duzey */
    D_FONKSIYON, D_GLOBAL, D_STRUCT_TANIMI,
    D_TUR_SAYISI
} DugumTur;

typedef struct Sembol Sembol;
typedef struct Dugum Dugum;
struct Dugum {
    DugumTur tur;
    Konum k;
    Tip *tip;               /* ifadeler: semantik analizden sonra; bildirimler: bildirilen tip */
    TokTur islec;           /* D_IKILI, D_TEKLI, D_BILESIK, D_ONEK, D_SONEK */
    Konum ik;               /* ikili islecler: islecin kendi konumu (hata mesajlarinda imlec) */
    Dugum *a, *b, *c, *d;   /* cocuklar */
    Dugum *sonraki;         /* listeler: deyimler, argumanlar, ust duzey */
    int64_t deger;          /* D_SAYI; D_DIZGI: veri bolgesindeki adres */
    char *ad;               /* D_AD, D_UYE, D_OK, D_CAGRI, bildirimler */
    char *metin; int uzunluk;  /* D_DIZGI */
    Sembol *sembol;         /* D_AD ve bildirimler: semantik analizden sonra */
    Uye *uye;               /* D_UYE */
    Param *paramlar;        /* D_FONKSIYON */
    Dugum *ilk_deger;       /* D_YEREL, D_GLOBAL: ilklendirici (D_BLOK ise { ... } listesi) */
    int cerceve_boyu;       /* D_FONKSIYON: semantik analizden sonra */
    int gecici;             /* D_CAGRI: struct donduren cagrinin gecici yeri (cerceve ofseti) */
    Tip *islem_tipi;        /* D_BILESIK: islemin yapildigi tip; D_ONEK/D_SONEK: adim (isaretcide eleman boyu) */
};
Dugum *dugum(DugumTur tur, Konum k);
extern const char *DUGUM_ADLARI[D_TUR_SAYISI];
void agac_yaz(Dugum *d, bool tipli);           /* ust duzey listesini agac olarak yazar */

/* ---- parser (parser.c) ---- */
Dugum *ayristir(Token *t, int n);              /* ust duzey bildirimlerin listesi */
extern bool iz_pratt;                          /* -pratt: ifade ayristirmanin izini yaz */

/* ---- semantik analiz (sema.c) ---- */
typedef enum { SM_DEGISKEN, SM_FONKSIYON, SM_YERLESIK } SembolTur;
struct Sembol {
    char *ad;
    SembolTur tur;
    Tip *tip;
    Konum k;
    bool yerel;             /* yerel degisken ya da parametre: adres = cerceve + ofset */
    int ofset;              /* yerel: cerceve ofseti; global: veri bolgesindeki adres */
    int derinlik;           /* kapsam derinligi (0: global) */
    Dugum *govde;           /* fonksiyon: tanimi (yoksa NULL) */
    int no;                 /* fonksiyon numarasi / yerlesik numarasi */
    Sembol *golgeledigi;    /* ayni adin dis kapsamdaki sembolu */
    Sembol *kapsam_sonraki; /* ayni kapsamdaki bir sonraki sembol */
    Sembol *kova_sonraki;   /* kiyim tablosunda ayni kovadaki bir sonraki ad */
};
void anlamlandir(Dugum *program);
extern bool iz_adlar;                          /* -adlar: her ad kullaniminin hangi bildirime baglandigini yaz */
extern bool iz_yerlesim;                       /* -yerlesim: struct duzenlerini yaz */
extern Sembol *fonksiyonlar[1024];             /* numarasina gore tanimli fonksiyonlar */
extern int fonksiyon_sayisi;
extern Sembol *ana_fonksiyon;                  /* main */

/* ---- bellek modeli (bellek.c) ----
   Yorumlayici ve sanal makine ayni duz bayt dizisini kullanir:
   [0, 4096): bos (NULL), [4096, ...): global veri ve dizgi sabitleri, sonra yigin, en ustte yigin (heap). */
enum { BELLEK_BOYU = 64 << 20, VERI_BASI = 4096 };
extern uint8_t *bellek;
extern int veri_sonu;                          /* global veri bolgesinin sonu */
int  veri_ayir(int boyut, int hiza);           /* global veri bolgesinde yer ayirir */
int64_t bellek_oku(int64_t adres, Tip *t);
void bellek_yaz(int64_t adres, Tip *t, int64_t deger);
int64_t donustur(int64_t deger, Tip *hedef);   /* tamsayiyi hedef tipin genisligine indirger */
/* Ikili islemlerin tek tanimi: yorumlayici, sanal makine ve sabit katlama hep bunu kullaniyor.
   x ve y, t tipinde "kanonik" degerler (int: 32 bitten isaret genisletilmis, unsigned: sifir genisletilmis). */
int64_t aritmetik(TokTur islec, int64_t x, int64_t y, Tip *t, bool *sifira_bolme);
void bellek_hata(const char *bicim, ...);
void adres_denetle(int64_t adres, int boy);

/* yerlesik fonksiyonlar */
enum { Y_PRINTF, Y_SCANF, Y_PUTCHAR, Y_GETCHAR, Y_MALLOC, Y_FREE, Y_EXIT, Y_SAYISI };
int64_t yerlesik_cagir(int no, int64_t *arg, int n);

/* ---- yorumlayici, bytecode, VM ---- */
int yorumla(Dugum *program);                   /* main'in donus degeri */
typedef struct Kod Kod;
Kod *bytecode_uret(Dugum *program);
void bytecode_yaz(Kod *kod, const char *yalniz);
int vm_calistir(Kod *kod);
#endif
```

</details>

<details>
<summary>bytecode.h</summary>

```cpp
/* bytecode.h: MiniC sanal makinesinin komut kumesi. Kod, int64_t'lerden olusan bir dizi:
   her komut bir islem kodu ve (varsa) islenenleri. */
#ifndef BYTECODE_H
#define BYTECODE_H
#include "minic.h"

#define KOMUTLAR(X) \
    X(SABIT, 1)       /* v: v'yi yigina it */ \
    X(YEREL_ADR, 1)   /* o: fp + o */ \
    X(OKU1, 0) X(OKU4, 0) X(OKU4U, 0) X(OKU8, 0)      /* adres -> deger (char, int, unsigned, 8 bayt) */ \
    X(YAZ1, 0) X(YAZ4, 0) X(YAZ8, 0)                   /* adres deger -> deger */ \
    X(KOPYALA, 1)     /* n: hedef kaynak -> hedef (struct atamasi) */ \
    X(SIFIRLA, 2)     /* o n: cercevede [fp+o, fp+o+n) sifirla */ \
    X(TOPLA, 0) X(CIKAR, 0) X(CARP, 0) X(BOL, 0) X(MOD, 0) \
    X(VE, 0) X(VEYA, 0) X(XOR, 0) X(SOLKAY, 0) X(SAGKAY, 0) \
    X(ESIT, 0) X(ESITDEGIL, 0) X(KUCUK, 0) X(KE, 0) X(BUYUK, 0) X(BE, 0) \
    X(NEG, 0) X(TERS, 0) X(DEGIL, 0) \
    X(KES1, 0) X(KES4, 0) X(KES4U, 0)                 /* char, int, unsigned genisligine indir */ \
    X(ONEK, 2) X(SONEK, 2)                             /* t adim: adres -> yeni / eski deger */ \
    X(ATLA, 1) X(ATLA_SIFIRSA, 1) X(ATLA_DEGILSE, 1)   /* h: hedef komut indisi */ \
    X(SECIM, -1)      /* n varsayilan (deger hedef)*n */ \
    X(DUP, 0) X(POP, 0) \
    X(CAGIR, 2)       /* f n: n argumanla f fonksiyonunu cagir */ \
    X(YERLESIK, 2)    /* y n: yerlesik fonksiyon */ \
    X(DON, 0)         /* deger -> cagirana don */ \
    X(DON_STRUCT, 1)  /* n: kaynak -> gizli parametredeki adrese n bayt kopyala, adresi dondur */

#define ENUM(ad, n) OP_##ad,
typedef enum { KOMUTLAR(ENUM) OP_SAYISI } Islem;
#undef ENUM

struct Kod {
    int64_t *k; int n, kap;
    int fonk_bas[1024];                        /* her fonksiyonun ilk komutu */
};

extern const char *KOMUT_ADLARI[OP_SAYISI];
extern const int KOMUT_ISLENEN[OP_SAYISI];
#endif
```

</details>

<details>
<summary>vm_govde.h</summary>

```cpp
/* vm_govde.h: sanal makinenin komut dongusu. vm.c bunu iki kez iceriyor:
   bir kez switch ile, bir kez hesaplanmis goto (computed goto) ile dagitim yapacak sekilde. */
{
    for (;;) {
        DAGIT {
        KOMUT(SABIT)     *++st = pc[1]; pc += 2; SONRAKI;
        KOMUT(YEREL_ADR) *++st = fp + pc[1]; pc += 2; SONRAKI;
        KOMUT(OKU1)      { ADRES(st[0], 1); st[0] = (int8_t)bellek[st[0]]; pc++; SONRAKI; }
        KOMUT(OKU4)      { ADRES(st[0], 4); int32_t v; memcpy(&v, bellek + st[0], 4); st[0] = v; pc++; SONRAKI; }
        KOMUT(OKU4U)     { ADRES(st[0], 4); uint32_t v; memcpy(&v, bellek + st[0], 4); st[0] = v; pc++; SONRAKI; }
        KOMUT(OKU8)      { ADRES(st[0], 8); int64_t v; memcpy(&v, bellek + st[0], 8); st[0] = v; pc++; SONRAKI; }
        KOMUT(YAZ1)      { ADRES(st[-1], 1); bellek[st[-1]] = (uint8_t)st[0]; st[-1] = st[0]; st--; pc++; SONRAKI; }
        KOMUT(YAZ4)      { ADRES(st[-1], 4); uint32_t v = (uint32_t)st[0]; memcpy(bellek + st[-1], &v, 4); st[-1] = st[0]; st--; pc++; SONRAKI; }
        KOMUT(YAZ8)      { ADRES(st[-1], 8); memcpy(bellek + st[-1], &st[0], 8); st[-1] = st[0]; st--; pc++; SONRAKI; }
        KOMUT(KOPYALA)   { ADRES(st[-1], pc[1]); ADRES(st[0], pc[1]); memmove(bellek + st[-1], bellek + st[0], pc[1]); st--; pc += 2; SONRAKI; }
        KOMUT(SIFIRLA)   memset(bellek + fp + pc[1], 0, pc[2]); pc += 3; SONRAKI;
        KOMUT(TOPLA)     st[-1] = (int64_t)((uint64_t)st[-1] + (uint64_t)st[0]); st--; pc++; SONRAKI;
        KOMUT(CIKAR)     st[-1] = (int64_t)((uint64_t)st[-1] - (uint64_t)st[0]); st--; pc++; SONRAKI;
        KOMUT(CARP)      st[-1] = (int64_t)((uint64_t)st[-1] * (uint64_t)st[0]); st--; pc++; SONRAKI;
        KOMUT(BOL)       if (!st[0]) bellek_hata("sifira bolme"); st[-1] = st[-1] == INT64_MIN && st[0] == -1 ? INT64_MIN : st[-1] / st[0]; st--; pc++; SONRAKI;
        KOMUT(MOD)       if (!st[0]) bellek_hata("sifira bolme"); st[-1] = st[0] == -1 ? 0 : st[-1] % st[0]; st--; pc++; SONRAKI;
        KOMUT(VE)        st[-1] &= st[0]; st--; pc++; SONRAKI;
        KOMUT(VEYA)      st[-1] |= st[0]; st--; pc++; SONRAKI;
        KOMUT(XOR)       st[-1] ^= st[0]; st--; pc++; SONRAKI;
        KOMUT(SOLKAY)    st[-1] = (int64_t)((uint64_t)st[-1] << (st[0] & 63)); st--; pc++; SONRAKI;
        KOMUT(SAGKAY)    st[-1] >>= (st[0] & 63); st--; pc++; SONRAKI;
        KOMUT(ESIT)      st[-1] = st[-1] == st[0]; st--; pc++; SONRAKI;
        KOMUT(ESITDEGIL) st[-1] = st[-1] != st[0]; st--; pc++; SONRAKI;
        KOMUT(KUCUK)     st[-1] = st[-1] < st[0]; st--; pc++; SONRAKI;
        KOMUT(KE)        st[-1] = st[-1] <= st[0]; st--; pc++; SONRAKI;
        KOMUT(BUYUK)     st[-1] = st[-1] > st[0]; st--; pc++; SONRAKI;
        KOMUT(BE)        st[-1] = st[-1] >= st[0]; st--; pc++; SONRAKI;
        KOMUT(NEG)       st[0] = (int64_t)(0 - (uint64_t)st[0]); pc++; SONRAKI;
        KOMUT(TERS)      st[0] = ~st[0]; pc++; SONRAKI;
        KOMUT(DEGIL)     st[0] = !st[0]; pc++; SONRAKI;
        KOMUT(KES1)      st[0] = (int8_t)st[0]; pc++; SONRAKI;
        KOMUT(KES4)      st[0] = (int32_t)st[0]; pc++; SONRAKI;
        KOMUT(KES4U)     st[0] = (uint32_t)st[0]; pc++; SONRAKI;
        KOMUT(ONEK) KOMUT(SONEK) {
            Tip *t = pc[1] == 1 ? tip_char : pc[1] == 4 ? tip_int : pc[1] == 5 ? tip_unsigned : tip_long;
            int64_t eski = bellek_oku(st[0], t), yeni = donustur(eski + pc[2], t);
            bellek_yaz(st[0], t, yeni);
            st[0] = pc[0] == OP_ONEK ? yeni : eski;
            pc += 3; SONRAKI;
        }
        KOMUT(ATLA)         pc = k + pc[1]; SONRAKI;
        KOMUT(ATLA_SIFIRSA) pc = *st-- ? pc + 2 : k + pc[1]; SONRAKI;
        KOMUT(ATLA_DEGILSE) pc = *st-- ? k + pc[1] : pc + 2; SONRAKI;
        KOMUT(SECIM) {
            int64_t v = *st--, n = pc[1], h = pc[2];
            for (int64_t i = 0; i < n; i++) if (pc[3 + 2 * i] == v) { h = pc[4 + 2 * i]; break; }
            pc = k + h; SONRAKI;
        }
        KOMUT(DUP)  st[1] = st[0]; st++; pc++; SONRAKI;
        KOMUT(POP)  st--; pc++; SONRAKI;
        KOMUT(CAGIR) {
            Sembol *f = fonksiyonlar[pc[1]];
            int n = (int)pc[2];
            int64_t yeni = (msp + 15) & ~(int64_t)15;
            if (yeni + f->govde->cerceve_boyu > YIGIN_SONU || cn == CAGRI_DERINLIGI) bellek_hata("yigin tasmasi ('%s' cagrilirken, derinlik %d)", f->ad, cn);
            int64_t *arg = st - n + 1;
            int j = 0;
            if (f->tip->taban->tur == TP_STRUCT) memcpy(bellek + yeni, &arg[j++], 8);
            for (Param *p = f->tip->paramlar; p; p = p->sonraki, j++) {
                if (p->tip->tur == TP_STRUCT) memmove(bellek + yeni + p->ofset, bellek + arg[j], p->tip->boyut);
                else bellek_yaz(yeni + p->ofset, p->tip, arg[j]);
            }
            st -= n;
            cagrilar[cn++] = (Cerceve){ pc + 3, fp, msp };
            fp = yeni; msp = yeni + f->govde->cerceve_boyu;
            pc = k + kodu->fonk_bas[pc[1]];
            SONRAKI;
        }
        KOMUT(YERLESIK) {
            int n = (int)pc[2];
            int64_t v = yerlesik_cagir((int)pc[1], st - n + 1, n);
            st -= n; *++st = v;
            pc += 3; SONRAKI;
        }
        KOMUT(DON_STRUCT) {
            int64_t hedef; memcpy(&hedef, bellek + fp, 8);
            memmove(bellek + hedef, bellek + st[0], pc[1]);
            st[0] = hedef;
        }
        /* duserek DON'a */
        KOMUT(DON) {
            Cerceve c = cagrilar[--cn];
            if (!c.pc) return (int)st[0];
            pc = c.pc; fp = c.fp; msp = c.msp;
            SONRAKI;
        }
        BILINMEYEN
        }
    }
}
```

</details>

<details>
<summary>ir.h</summary>

```cpp
/* ir.h: MiniC'nin ara temsili (Ders 16.1). Uc adresli kod: her komut en fazla bir yazmac tanimlar,
   islenenleri yazmac ya da sabittir. Komutlar once dogrusal bir listede (etiketler ve atlamalarla),
   sonra temel bloklarda ve kontrol akis grafinda (Ders 16.3) yasar. */
#ifndef IR_H
#define IR_H
#include <cstdint>
#include <memory>
#include <string>
#include <vector>
#include "minic.h"

/* ---- deger tipleri: IR yalnizca genislik ve isaret bilir; struct ve diziler adresleriyle temsil edilir ---- */
enum class IT : uint8_t { yok, i8, i32, u32, i64, ptr };
IT ir_tipi(Tip *t);
Tip *c_tipi(IT t);                     /* aritmetik() ve bellek_oku() icin C tipi */
const char *it_adi(IT t);

/* ---- islemler ---- */
#define IR_ISLEMLER(X) \
    X(kopya)      /* h = a */ \
    X(param)      /* h = k'inci arguman */ \
    X(global)     /* h = global degiskenin adresi (k, ad) */ \
    X(cerceve)    /* h = fp + k: bellekteki yerel degiskenin adresi */ \
    X(topla) X(cikar) X(carp) X(bol) X(mod) X(ve) X(veya) X(xveya) X(sola) X(saga) \
    X(esit) X(esitd) X(kucuk) X(ke) X(buyuk) X(be)      /* karsilastirmalar: sonuc i32 0/1 */ \
    X(neg) X(tumle) X(degil) \
    X(donustur)   /* h = a'yi tip genisligine indir/genislet */ \
    X(yukle)      /* h = [a] */ \
    X(sakla)      /* [a] = b */ \
    X(blokkopya)  /* [a] = [b], k bayt (struct atamasi) */ \
    X(sifirla)    /* [a] = 0, k bayt */ \
    X(cagir)      /* h = f(a...) */ \
    X(phi)        /* h = phi(a[i] <- b[i]) */ \
    X(etiket)     /* dogrusal kodda: L(k) */ \
    X(atla)       /* atla L */ \
    X(dal)        /* dal a, L1, L2: a sifir degilse L1 */ \
    X(don)        /* don a */

#define IR_ENUM(ad) ad,
enum class Op : uint8_t { IR_ISLEMLER(IR_ENUM) sayisi };
#undef IR_ENUM
extern const char *OP_ADLARI[];
bool ikili_mi(Op o);                   /* topla..be */
bool karsilastirma_mi(Op o);
bool sonlandirici_mi(Op o);            /* atla, dal, don */
bool yan_etkili_mi(Op o);              /* silinemeyen: sakla, blokkopya, sifirla, cagir, sonlandiricilar */
bool tuzakli_mi(Op o);                 /* calisma hatasi verebilen: bol, mod (sifira bolme), yukle */
Op islem_op(TokTur t);                 /* P_ARTI -> topla ... */
TokTur op_islec(Op o);

/* ---- islenen: yazmac ya da sabit ---- */
struct Isl {
    int r = -1;                        /* yazmac numarasi; -1 ise sabit */
    int64_t s = 0;
    bool sabit() const { return r < 0; }
    static Isl Y(int r) { Isl i; i.r = r; return i; }
    static Isl S(int64_t v) { Isl i; i.s = v; return i; }
    bool operator==(const Isl &o) const { return r == o.r && (r >= 0 || s == o.s); }
};

struct Blok;
struct Komut {
    Op op;
    explicit Komut(Op o = Op::kopya) : op(o) {}
    IT tip = IT::yok;                  /* ikili/tekli: islem tipi; yukle/sakla: bellekteki tip; donustur: hedef tip */
    int h = -1;                        /* tanimlanan yazmac (-1: yok) */
    std::vector<Isl> a;                /* islenenler */
    int64_t k = 0;                     /* sabit, param no, cerceve ofseti, global adres, bayt sayisi, etiket no */
    Sembol *f = nullptr;               /* cagir: fonksiyon ya da yerlesik */
    const char *ad = nullptr;          /* global: degiskenin adi */
    int et[2] = {-1, -1};              /* dogrusal kod: atla/dal hedef etiketleri */
    std::vector<Blok *> b;             /* CFG: atla 1, dal 2 hedef; phi: her islenenin geldigi blok */
};

struct Blok {
    int no;                            /* fonksiyon icinde benzersiz, yazdirilan ad: B<no> */
    std::vector<Komut> k;              /* phi'ler basta, sonlandirici sonda */
    std::vector<Blok *> onc, son;      /* oncul ve ardil bloklar */
    int sira = -1;                     /* analizlerin kullandigi gecici sira numarasi */
    Komut &sonlandirici() { return k.back(); }
};

struct Yazmac {
    std::string ad;
    IT tip;
    bool degisken;                     /* kaynak koddaki bir degisken (birden cok kez atanabilir) */
    int kaynak = -1;                   /* SSA'da: hangi degiskenin surumu */
};

struct Fonksiyon {
    Sembol *s;
    std::vector<Yazmac> yz;
    std::vector<Komut> dogrusal;       /* indirgemenin ciktisi (Ders 16.2) */
    std::vector<std::unique_ptr<Blok>> bloklar;   /* bloklar[0] giris blogu (Ders 16.3) */
    int cerceve_boyu = 0;              /* bellekte kalan yereller icin */
    int sonraki_blok = 0;
    bool ssa = false;

    int yeni_yazmac(const std::string &ad, IT tip, bool degisken = false);
    Blok *yeni_blok();
    Blok *giris() { return bloklar[0].get(); }
    std::string yazmac_adi(int r) const;
};

struct Program { std::vector<std::unique_ptr<Fonksiyon>> fonk; };   /* Sembol::no sirasiyla; govdesizler bos */

/* ---- ir.cpp ---- */
std::string isl_yaz(const Fonksiyon &f, const Isl &i);
std::string komut_yaz(const Fonksiyon &f, const Komut &k);
void dogrusal_yaz(const Fonksiyon &f);
void fonksiyon_yaz(const Fonksiyon &f);
void program_yaz(const Program &p, const char *yalniz);
bool dogrula(Fonksiyon &f, bool ssa_kurali);   /* yapisal tutarlilik; SSA'da tek tanim ve baskinlik */
std::unique_ptr<Fonksiyon> kopyala(const Fonksiyon &f);   /* derin kopya (karsilastirmalar icin) */
int phi_sayisi(const Fonksiyon &f);
void phileri_basa_al(Fonksiyon &f);           /* kopyaya donusen phi'ler, kalan phi'lerin ardina */
int komut_sayisi(const Fonksiyon &f);
std::vector<int> kullanimlar(const Komut &k);  /* okunan yazmaclar */

/* ---- indir.cpp (Ders 16.2) ---- */
Program ir_uret();

/* ---- cfg.cpp (Ders 16.3) ---- */
void cfg_kur(Fonksiyon &f, bool iz);
int ulasilmazlari_sil(Fonksiyon &f);
void kenarlari_yenile(Fonksiyon &f);           /* sonlandiricilardan onc/son listelerini yeniden kur */
void dot_yaz(const Fonksiyon &f, FILE *out);
std::vector<Blok *> ters_sonsira(Fonksiyon &f);   /* reverse postorder; Blok::sira'yi da doldurur */

/* ---- ir_yorumla.cpp ---- */
struct IrSayac { long long komut = 0, op[(int)Op::sayisi] = {}; };
extern IrSayac ir_sayac;
int ir_calistir(Program &p);
#endif
```

</details>

<details>
<summary>gecis.h</summary>

```cpp
/* gecis.h: orta katmanin surucusu: gecisler ve analizler adlariyla cagrilir (Ders 16.1). */
#ifndef GECIS_H
#define GECIS_H
#include <string>
#include <vector>
#include "ir.h"

struct IrSecenek {
    bool etkin = false, ir = false, cfg = false, cfg_iz = false, dot = false, calistir = false, sayac = false, iz = false;
    std::vector<std::string> gecisler, analizler;
    const char *f = nullptr;                   /* yalnizca bu fonksiyon */
};
bool ir_secenegi(const char *arg, IrSecenek &s);
int orta_katman(IrSecenek &s);

/* Bir gecis bir fonksiyonu (ya da butun programi) donusturur ve kac degisiklik yaptigini dondurur. */
struct Gecis {
    const char *ad;
    int (*fonk)(Fonksiyon &);
    int (*program)(Program &);
    const char *aciklama;
};
/* Bir analiz yalnizca sonucunu yazar. */
struct Analiz { const char *ad; void (*fonk)(Fonksiyon &); void (*program)(Program &); const char *aciklama; };
extern bool gecis_izi;                         /* -iz: gecisler ne yaptiklarini anlatsin */
#endif
```

</details>

<details>
<summary>veriakisi.h</summary>

```cpp
/* veriakisi.h: veri akisi analizi cercevesi (Ders 16.4). Degerler bit kumeleri; kafes, kumelerin
   altkume sirasina gore kafesi; bulusma birlesim ya da kesisim; aktarim f(x) = gen U (x - kill). */
#ifndef VERIAKISI_H
#define VERIAKISI_H
#include <cstdint>
#include <functional>
#include <string>
#include <vector>
#include "ir.h"

/* ---- bit kumesi ---- */
struct Kume {
    std::vector<uint64_t> w;
    int n = 0;
    Kume(int n_ = 0, bool dolu = false) : w((n_ + 63) / 64, dolu ? ~0ull : 0), n(n_) {
        if (dolu && n % 64) w.back() = (1ull << (n % 64)) - 1;
    }
    void ekle(int i) { w[i >> 6] |= 1ull << (i & 63); }
    void sil(int i) { w[i >> 6] &= ~(1ull << (i & 63)); }
    bool var(int i) const { return w[i >> 6] >> (i & 63) & 1; }
    bool operator==(const Kume &o) const { return w == o.w; }
    Kume &operator|=(const Kume &o) { for (size_t j = 0; j < w.size(); j++) w[j] |= o.w[j]; return *this; }
    Kume &operator&=(const Kume &o) { for (size_t j = 0; j < w.size(); j++) w[j] &= o.w[j]; return *this; }
    Kume &operator-=(const Kume &o) { for (size_t j = 0; j < w.size(); j++) w[j] &= ~o.w[j]; return *this; }
    int say() const { int c = 0; for (auto x : w) c += __builtin_popcountll(x); return c; }
    template <class F> void her(F f) const {
        for (size_t j = 0; j < w.size(); j++)
            for (uint64_t x = w[j]; x; x &= x - 1) f((int)(j * 64 + __builtin_ctzll(x)));
    }
};

/* ---- problem ve cozum ---- */
struct Problem {
    bool ileri;                        /* ileri: IN'den OUT'a; geri: OUT'tan IN'e */
    bool kesisim;                      /* bulusma: kesisim (her yolda) ya da birlesim (bir yolda) */
    int n;                             /* evrenin buyuklugu */
    std::vector<Kume> gen, kill;       /* Blok::sira ile indisli */
    std::vector<Kume> ek;              /* bulusmanin sonucuna eklenen (geri: phi kullanimlari) */
    Kume sinir;                        /* ileri: girisin IN'i; geri: cikislarin OUT'u */
};
struct Cozum {
    std::vector<Kume> in, out;
    int tur = 0, ziyaret = 0;          /* tur: tam gecis sayisi (sirali), ziyaret: blok hesaplama sayisi */
};
/* sirali: bloklari her turda ayni sirada dolas, degisiklik kalmayinca dur.
   fifo: degisen blogun etkiledikleri bir kuyrugun sonuna.
   oncelikli: is listesinden her zaman verilen sirada en once gelen blok alinir. */
enum class Strateji { sirali, fifo, oncelikli };
Cozum coz(const std::vector<Blok *> &bloklar, const Problem &p, Strateji s,
          const std::function<void(int, const Cozum &)> &iz = nullptr);

/* ---- analizler (Ders 16.5, 16.6) ---- */
struct Canlilik { std::vector<Blok *> sira; Problem p; Cozum c; };
Canlilik canlilik(Fonksiyon &f);
std::vector<Kume> komut_canliligi(Fonksiyon &f, Blok *b, const Kume &cikis);   /* her komuttan SONRA canli olanlar */
std::string kume_yaz(const Fonksiyon &f, const Kume &k);

void canli_yaz(Fonksiyon &f);
void canli_komut_yaz(Fonksiyon &f);
void ilksiz_yaz(Fonksiyon &f);
void erisen_yaz(Fonksiyon &f);
void kullanim_tanim_yaz(Fonksiyon &f);
void kullanilabilir_yaz(Fonksiyon &f);
void sira_karsilastir(Fonksiyon &f);
#endif
```

</details>

<details>
<summary>dominator.h</summary>

```cpp
/* dominator.h: baskinlik (dominator) agaci ve baskinlik siniri (Ders 16.7). */
#ifndef DOMINATOR_H
#define DOMINATOR_H
#include <map>
#include <vector>
#include "ir.h"

struct Baskinlik {
    std::vector<Blok *> dugum;         /* ters sonsira; ters baskinlikta sonda sanal cikis (nullptr) */
    std::map<Blok *, int> no;
    std::vector<int> idom;             /* anlik baskin (kok kendisi) */
    std::vector<std::vector<int>> cocuk, sinir;
    int tur = 0;

    Blok *anlik(Blok *b) const { int i = idom[no.at(b)]; return dugum[i]; }
    bool baskin(Blok *a, Blok *b) const;   /* a, b'ye baskin mi (her blok kendine baskin) */
    std::vector<Blok *> cocuklari(Blok *b) const;
    std::vector<Blok *> siniri(Blok *b) const;
    bool icinde(Blok *b) const { return no.count(b); }
};
/* ters = true: ardil bloklar uzerinden, sanal bir cikistan geriye: sonra-baskinlik (post-dominance). */
Baskinlik baskinlik(Fonksiyon &f, bool ters = false);

void dom_yaz(Fonksiyon &f);
void postdom_yaz(Fonksiyon &f);
#endif
```

</details>

<details>
<summary>ssa.h</summary>

```cpp
/* ssa.h: SSA'ya giris (Ders 16.8) ve SSA'dan cikis (Ders 16.9). */
#ifndef SSA_H
#define SSA_H
#include "ir.h"

enum class SsaCesidi { minimal, yari, budanmis };
int ssa_cytron(Fonksiyon &f, SsaCesidi cesit);
int ssa_braun(Fonksiyon &f);
int ssa_gecisi(Fonksiyon &f);
int ssa_minimal(Fonksiyon &f);
int ssa_yari(Fonksiyon &f);
void phi_karsilastir(Fonksiyon &f);

int kopya_yay(Fonksiyon &f);                   /* SSA'da x = y kopyalarini kullanimlara yay */
int ssa_cikis_saf(Fonksiyon &f);               /* phi -> onculde kopya (yanlis olabilir) */
int ssa_cikis(Fonksiyon &f);                   /* kritik kenar bolme + paralel kopyalar */
int kritik_kenar_bol(Fonksiyon &f);
int kopya_birlestir(Fonksiyon &f);            /* girisim olmayan kopyalari yok et */
#endif
```

</details>

<details>
<summary>opt.h</summary>

```cpp
/* opt.h: optimizasyon gecisleri (Ders 16.10 - 16.21). */
#ifndef OPT_H
#define OPT_H
#include "ir.h"

/* 16.10 yerel optimizasyonlar */
bool katlanabilir_mi(Op o);
bool katla(const Komut &k, const int64_t *x, int64_t &sonuc);   /* islenenler sabitse sonucu hesapla */
int sabit_katla(Fonksiyon &f);
int cebir(Fonksiyon &f);
int lvn(Fonksiyon &f);
/* 16.11 gozetleme deligi */
int gozetleme(Fonksiyon &f);
/* 16.12 SCCP */
int sccp(Fonksiyon &f);
int sabit_yay_kosulsuz(Fonksiyon &f);
/* 16.13 olu kod */
int dce(Fonksiyon &f);
int adce(Fonksiyon &f);
int cfg_sade(Fonksiyon &f);
/* 16.14 GVN */
int gvn(Fonksiyon &f);
/* 16.15 - 16.17 donguler */
int onbaslik(Fonksiyon &f);
int licm(Fonksiyon &f);
int guc_azalt(Fonksiyon &f);
int dongu_ac(Fonksiyon &f);
int tam_ac(Fonksiyon &f);
void dongu_yaz(Fonksiyon &f);
/* 16.19 vektorlestirme */
void vektor_yaz(Fonksiyon &f);
/* 16.20 takma ad */
void takma_yaz(Program &p);
/* 16.21 prosedurler arasi */
int satir_ici(Program &p);
void cagri_yaz(Program &p);

/* yardimcilar */
void phi_kenar_sil(Blok *hedef, Blok *kaynak);    /* hedef'in phi'lerinden kaynak'tan gelen girisi sil */
bool saf_mi(const Komut &k);                      /* silinebilir ve tasinabilir: yan etkisiz, tuzaksiz */
#endif
```

</details>

<details>
<summary>dongu.h</summary>

```cpp
/* dongu.h: dogal donguler (Ders 16.15). */
#ifndef DONGU_H
#define DONGU_H
#include <memory>
#include <set>
#include <vector>
#include "dominator.h"

struct Dongu {
    Blok *baslik;
    std::set<Blok *> govde;            /* baslik dahil */
    std::vector<Blok *> arka;          /* geri kenarin kaynaklari (latch) */
    Dongu *dis = nullptr;
    int derinlik = 1;
    Blok *onbaslik = nullptr;          /* baslige disaridan gelen tek oncul (tek ardilli) */
    bool en_ic = true;
};
struct DonguBilgisi {
    std::vector<std::unique_ptr<Dongu>> donguler;   /* en icten disa dogru */
    int indirgenemez = 0;                            /* geri kenar olmayan geri donus kenarlari */
};
DonguBilgisi donguleri_bul(Fonksiyon &f, const Baskinlik &d);
#endif
```

</details>

### Ön yüz (Faz 15'ten, C++'a taşınmış)

<details>
<summary>main.cpp</summary>

```cpp
/* main.cpp: MiniC surucusu. Her asamanin ciktisi bir bayrakla gorulebilir. */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include "minic.h"
#include "ir.h"
#include "gecis.h"

static void kullanim(void) {
    fprintf(stderr,
        "kullanim: minic [kip] dosya.c\n"
        "  -tokenler   lexer'in urettigi tokenler\n"
        "  -pratt      ifade ayristirmanin izi\n"
        "  -agac       ayristiricinin urettigi AST\n"
        "  -adlar      her adin hangi bildirime baglandigi\n"
        "  -yerlesim   struct duzenleri\n"
        "  -tipli      semantik analizden sonraki AST\n"
        "  -yorumla    agac yuruyen yorumlayiciyla calistir\n"
        "  -bc         bytecode'u yaz\n"
        "  (kipsiz)    bytecode'a derle ve sanal makinede calistir\n"
        "orta katman (Faz 16):\n"
        "  -ir         dogrusal uc adresli kod\n"
        "  -cfg        temel bloklar ve kontrol akis grafi (-cfg-iz: liderlerle)\n"
        "  -p=a,b,..   CFG uzerinde sirayla calisacak gecisler (-p=liste: hepsi)\n"
        "  -analiz=x   bir analizin sonucunu yaz (-analiz=liste: hepsi)\n"
        "  -dot        CFG'yi Graphviz biciminde yaz\n"
        "  -calistir   IR'i IR yorumlayicisinda calistir (-sayac: calisan komutlari say)\n"
        "  -f=ad       yalnizca bu fonksiyonu yaz\n");
    exit(2);
}

static char *dosya_oku(const char *ad, int *boy) {
    FILE *f = fopen(ad, "rb");
    if (!f) { perror(ad); exit(2); }
    fseek(f, 0, SEEK_END); long n = ftell(f); fseek(f, 0, SEEK_SET);
    char *m = (char *)malloc(n + 1);
    if (fread(m, 1, n, f) != (size_t)n) { perror(ad); exit(2); }
    m[n] = 0; fclose(f);
    *boy = (int)n;
    return m;
}

int main(int argc, char **argv) {
    const char *kip = "", *ad = NULL;
    IrSecenek ir;
    for (int j = 1; j < argc; j++) {
        if (!strcmp(argv[j], "-renkli")) renkli = true;
        else if (ir_secenegi(argv[j], ir)) continue;
        else if (argv[j][0] == '-') kip = argv[j];
        else ad = argv[j];
    }
    if (!ad) kullanim();
    if (!renkli) renkli = isatty(2) && getenv("TERM") && strcmp(getenv("TERM"), "dumb");
    int boy;
    kaynak = Kaynak{ ad, dosya_oku(ad, &boy), boy };

    int n;
    Token *t = tokenlere_ayir(&n);
    if (!strcmp(kip, "-tokenler")) {
        for (int j = 0; j < n; j++) {
            printf("%3d:%-3d %-8s", t[j].k.satir, t[j].k.sutun, TOKEN_ADLARI[t[j].tur]);
            if (t[j].tur == T_AD) printf(" %s", t[j].metin);
            if (t[j].tur == T_SAYI) printf(" %lld (%s)", (long long)t[j].deger,
                                           t[j].sayi_turu == S_INT ? "int" : t[j].sayi_turu == S_UNSIGNED ? "unsigned" : "long");
            if (t[j].tur == T_DIZGI) printf(" %d bayt", t[j].uzunluk);
            printf("\n");
        }
        return hata_sayisi != 0;
    }
    iz_pratt = !strcmp(kip, "-pratt");
    Dugum *program = ayristir(t, n);
    if (!strcmp(kip, "-agac")) { agac_yaz(program, false); return hata_sayisi != 0; }
    if (iz_pratt || hata_sayisi) return hata_sayisi != 0;

    iz_adlar = !strcmp(kip, "-adlar");
    iz_yerlesim = !strcmp(kip, "-yerlesim");
    anlamlandir(program);
    if (!strcmp(kip, "-tipli")) agac_yaz(program, true);
    if (hata_sayisi) {
        fprintf(stderr, "%d hata uretildi.\n", hata_sayisi);
        return 1;
    }
    if (!strcmp(kip, "-tipli") || iz_adlar || iz_yerlesim) return 0;
    if (ir.etkin) return orta_katman(ir);
    if (!strcmp(kip, "-yorumla")) { int r = yorumla(program); fflush(stdout); return r; }
    Kod *kod = bytecode_uret(program);
    if (!strncmp(kip, "-bc", 3)) { bytecode_yaz(kod, kip[3] == '=' ? kip + 4 : NULL); return 0; }
    int r = vm_calistir(kod);
    fflush(stdout);
    return r;
}
```

</details>

<details>
<summary>hata.cpp</summary>

```cpp
/* hata.cpp: clang tarzi hata mesajlari ve arena. */
#include <stdarg.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "minic.h"

Kaynak kaynak;
int hata_sayisi, uyari_sayisi;
bool renkli;

/* ---- renkler ---- */
#define KALIN   (renkli ? "\033[1m" : "")
#define KIRMIZI (renkli ? "\033[1;31m" : "")
#define MOR     (renkli ? "\033[1;35m" : "")
#define CAMGOBEGI (renkli ? "\033[1;36m" : "")
#define YESIL   (renkli ? "\033[1;32m" : "")
#define SIFIRLA (renkli ? "\033[0m" : "")

/* ---- kaynak satirini ve altini cizmeyi yazmak ----
   imlec: '^' konacak yer; araliklar: '~' ile altlari cizilecek kaynak parcalari (ayni satirdaysa);
   duzeltme: imlecin altina yazilacak oneri (orn. eksik ';'). */
static void satiri_goster(Konum imlec, const Konum *araliklar, int n, const char *duzeltme) {
    const char *bas = kaynak.metin + imlec.ofset;
    while (bas > kaynak.metin && bas[-1] != '\n') bas--;
    const char *son = kaynak.metin + imlec.ofset;
    while (*son && *son != '\n') son++;
    int sb = (int)(bas - kaynak.metin), boy = (int)(son - bas);
    fprintf(stderr, "%5d | %.*s\n", imlec.satir, boy, bas);
    /* alt satir: her kaynak baytina karsilik bir isaret; sekmeler aynen kalir ki hizalama bozulmasin */
    char alt[1024];
    int m = boy + 1 < (int)sizeof alt ? boy + 1 : (int)sizeof alt - 1;
    for (int i = 0; i < m; i++) alt[i] = i < boy && bas[i] == '\t' ? '\t' : ' ';
    for (int j = 0; j < n; j++)
        for (int i = araliklar[j].ofset - sb; i < araliklar[j].ofset - sb + araliklar[j].uzunluk; i++)
            if (i >= 0 && i < m) alt[i] = '~';
    int ik = imlec.ofset - sb;
    for (int i = ik + 1; i < ik + imlec.uzunluk && i < m; i++) alt[i] = '~';
    if (ik >= 0 && ik < m) alt[ik] = '^';
    int sonu = m;
    while (sonu > 0 && (alt[sonu - 1] == ' ' || alt[sonu - 1] == '\t')) sonu--;
    fprintf(stderr, "      | ");
    for (int i = 0; i < sonu; i++) {
        bool isaret = alt[i] == '^' || alt[i] == '~';
        if (isaret) fprintf(stderr, "%s%c%s", YESIL, alt[i], SIFIRLA); else fputc(alt[i], stderr);
    }
    fputc('\n', stderr);
    if (duzeltme) {
        fprintf(stderr, "      | ");
        for (int i = 0; i < ik && i < m; i++) fputc(alt[i] == '\t' ? '\t' : ' ', stderr);
        fprintf(stderr, "%s%s%s\n", YESIL, duzeltme, SIFIRLA);
    }
}

static void mesaj(Konum k, const Konum *araliklar, int n, const char *duzeltme,
                  const char *tur, const char *renk, const char *bicim, va_list ap) {
    fprintf(stderr, "%s%s:%d:%d: %s%s:%s %s", KALIN, kaynak.ad, k.satir, k.sutun, renk, tur, SIFIRLA, KALIN);
    vfprintf(stderr, bicim, ap);
    fprintf(stderr, "%s\n", SIFIRLA);
    satiri_goster(k, araliklar, n, duzeltme);
}

static void hata_sayaci(void) {
    if (++hata_sayisi >= 20) { fprintf(stderr, "cok fazla hata, duruluyor\n"); exit(1); }
}

void hata(Konum k, const char *bicim, ...) {
    va_list ap; va_start(ap, bicim);
    mesaj(k, NULL, 0, NULL, "hata", KIRMIZI, bicim, ap);
    va_end(ap);
    hata_sayaci();
}

/* ikili bir islecin hatasi: imlec islecte, iki islenenin alti cizili */
void hata_aralikli(Konum imlec, Konum a, Konum b, const char *bicim, ...) {
    Konum r[2] = { a, b };
    va_list ap; va_start(ap, bicim);
    mesaj(imlec, r, 2, NULL, "hata", KIRMIZI, bicim, ap);
    va_end(ap);
    hata_sayaci();
}

/* eksik bir token: imlecin altina eklenmesi gereken metni yaz */
void hata_duzeltmeli(Konum k, const char *ekle, const char *bicim, ...) {
    va_list ap; va_start(ap, bicim);
    mesaj(k, NULL, 0, ekle, "hata", KIRMIZI, bicim, ap);
    va_end(ap);
    hata_sayaci();
}

void uyari(Konum k, const char *bicim, ...) {
    va_list ap; va_start(ap, bicim);
    mesaj(k, NULL, 0, NULL, "uyari", MOR, bicim, ap);
    va_end(ap);
    uyari_sayisi++;
}

void not_(Konum k, const char *bicim, ...) {
    va_list ap; va_start(ap, bicim);
    mesaj(k, NULL, 0, NULL, "not", CAMGOBEGI, bicim, ap);
    va_end(ap);
}

/* ---- arena (Ders 4.28): derleyici bellegi hic serbest birakmiyor ---- */
void *arena_al(size_t boy) {
    static char *blok; static size_t kalan;
    boy = (boy + 15) & ~(size_t)15;
    if (boy > kalan) {
        size_t n = boy > (1 << 20) ? boy : (1 << 20);
        blok = (char *)malloc(n); kalan = n;
        if (!blok) { perror("malloc"); exit(1); }
    }
    void *p = blok; blok += boy; kalan -= boy;
    memset(p, 0, boy);
    return p;
}

char *arena_kopya(const char *s, int n) {
    char *p = (char *)arena_al(n + 1);
    memcpy(p, s, n); p[n] = 0;
    return p;
}
```

</details>

<details>
<summary>lexer.cpp</summary>

```cpp
/* lexer.cpp: MiniC kaynagini token dizisine ceviren elle yazilmis lexer. */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "minic.h"

const char *TOKEN_ADLARI[T_TUR_SAYISI] = {
    "<son>", "AD", "SAYI", "DIZGI",
    "break", "case", "char", "continue", "default", "do", "else", "for", "if", "int",
    "long", "return", "sizeof", "static", "struct", "switch", "unsigned", "void", "while",
    "(", ")", "[", "]", "{", "}", ";", ",", ".", "->", "?", ":",
    "+", "-", "*", "/", "%", "&", "|", "^", "~", "!",
    "<", ">", "<=", ">=", "==", "!=", "&&", "||", "<<", ">>", "++", "--",
    "=", "+=", "-=", "*=", "/=", "%=", "&=", "|=", "^=", "<<=", ">>=",
};

/* ---- karakter siniflari ---- */
static bool harf(int c)  { return (c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z') || c == '_'; }
static bool rakam(int c) { return c >= '0' && c <= '9'; }
static bool hex(int c)   { return rakam(c) || (c >= 'a' && c <= 'f') || (c >= 'A' && c <= 'F'); }
static int  hex_deger(int c) { return rakam(c) ? c - '0' : (c | 0x20) - 'a' + 10; }

/* ---- anahtar sozcukler: acik adresli kiyim tablosu (Ders 8.15) ---- */
enum { KT_BOY = 64 };
static TokTur anahtar_tablo[KT_BOY];           /* 0 (T_SON): bos kova */

static unsigned kiyim(const char *s, int n) {  /* FNV-1a (Ders 8.13) */
    unsigned h = 2166136261u;
    for (int i = 0; i < n; i++) h = (h ^ (unsigned char)s[i]) * 16777619u;
    return h;
}

static void anahtarlari_kur(void) {
    for (TokTur t = K_BREAK; t <= K_WHILE; t = (TokTur)(t + 1)) {
        const char *s = TOKEN_ADLARI[t];
        unsigned i = kiyim(s, strlen(s)) % KT_BOY;
        while (anahtar_tablo[i]) i = (i + 1) % KT_BOY;
        anahtar_tablo[i] = t;
    }
}

static TokTur anahtar_mi(const char *s, int n) {
    for (unsigned i = kiyim(s, n) % KT_BOY; anahtar_tablo[i]; i = (i + 1) % KT_BOY) {
        const char *a = TOKEN_ADLARI[anahtar_tablo[i]];
        if ((int)strlen(a) == n && !memcmp(a, s, n)) return anahtar_tablo[i];
    }
    return T_AD;
}

/* ---- isaretler: bir trie, yani isaretleri taniyan DFA ---- */
typedef struct { short cocuk[128]; TokTur kabul; } TrieDugum;
static TrieDugum trie[64];
static int trie_n = 1;                         /* 0: kok */

static void isaretleri_kur(void) {
    for (TokTur t = P_SOLPAR; t <= P_SAGKAYESIT; t = (TokTur)(t + 1)) {
        int d = 0;
        for (const char *s = TOKEN_ADLARI[t]; *s; s++) {
            if (!trie[d].cocuk[(int)*s]) trie[d].cocuk[(int)*s] = trie_n++;
            d = trie[d].cocuk[(int)*s];
        }
        trie[d].kabul = t;
    }
}

/* En uzun eslesme: trie'de gidebildigin kadar git, en son kabul edileni hatirla. */
static TokTur isaret_tani(const char *p, int *boy) {
    int d = 0, n = 0; TokTur son = T_SON; *boy = 0;
    while (p[n] > 0 && trie[d].cocuk[(int)p[n]]) {
        d = trie[d].cocuk[(int)p[n++]];
        if (trie[d].kabul) { son = trie[d].kabul; *boy = n; }
    }
    return son;
}

/* ---- tarayici durumu ---- */
static const char *p, *son;                    /* okunan yer ve bu taramanin sonu */
static int satir;
static const char *satir_basi;

static Konum konum(const char *bas) {
    return Konum{ satir, (int)(bas - satir_basi) + 1, (int)(bas - kaynak.metin), (int)(p - bas) };
}

static void yeni_satir(void) { satir++; satir_basi = p; }

/* ---- bosluk ve yorumlar ---- */
static void bosluk_atla(void) {
    for (;;) {
        if (p >= son) return;
        if (*p == '\n') { p++; yeni_satir(); }
        else if (*p == ' ' || *p == '\t' || *p == '\r') p++;
        else if (p[0] == '/' && p[1] == '/') { while (p < son && *p != '\n') p++; }
        else if (p[0] == '/' && p[1] == '*') {
            const char *bas = p; int s0 = satir; const char *sb0 = satir_basi;
            p += 2;
            while (p < son && !(p[0] == '*' && p[1] == '/')) { if (*p++ == '\n') yeni_satir(); }
            if (p >= son) {
                Konum k = { s0, (int)(bas - sb0) + 1, (int)(bas - kaynak.metin), 2 };
                hata(k, "kapanmamis yorum");
                return;
            }
            p += 2;
        } else return;
    }
}

/* ---- sayilar: kendi strtol'umuz (Ders 3.17), tasmayi yakalayarak ---- */
int64_t sayi_cevir(const char *s, int taban, bool *tasti) {
    uint64_t v = 0; *tasti = false;
    for (; *s; s++) {
        int r = hex_deger(*s);
        if (v > (UINT64_MAX - r) / taban) *tasti = true;
        v = v * taban + r;
    }
    return (int64_t)v;
}

static void sayi_oku(Token *t) {
    const char *bas = p;
    int taban = 10;
    const char *rakam_bas = p;
    if (p[0] == '0' && (p[1] == 'x' || p[1] == 'X')) { taban = 16; p += 2; rakam_bas = p; while (hex(*p)) p++; }
    else if (p[0] == '0') { taban = 8; while (rakam(*p)) p++; }
    else while (rakam(*p)) p++;
    int rakam_n = (int)(p - rakam_bas);
    const char *sonek = p;
    while (harf(*p) || rakam(*p)) p++;
    t->k = konum(bas);
    t->tur = T_SAYI;

    char tampon[64];
    if (rakam_n == 0 || rakam_n >= (int)sizeof tampon) { hata(t->k, "gecersiz sayi sabiti"); return; }
    memcpy(tampon, rakam_bas, rakam_n); tampon[rakam_n] = 0;
    if (taban == 8)
        for (int i = 0; i < rakam_n; i++)
            if (tampon[i] > '7') { hata(t->k, "sekizlik sabitte gecersiz rakam '%c'", tampon[i]); return; }
    bool u = false, l = false;
    for (const char *s = sonek; s < p; s++) {
        if ((*s == 'u' || *s == 'U') && !u) u = true;
        else if ((*s == 'l' || *s == 'L') && !l) l = true;
        else { hata(t->k, "gecersiz sayi soneki '%.*s'", (int)(p - sonek), sonek); return; }
    }
    bool tasti;
    uint64_t v = (uint64_t)sayi_cevir(tampon, taban, &tasti);
    t->deger = (int64_t)v;
    /* C'nin kurali: sabit, sigdigi ilk ture sahip olur (ondalik: int, long; digerleri: int, unsigned, long) */
    if (tasti) hata(t->k, "sabit 64 bite sigmiyor");
    else if (u && l) hata(t->k, "MiniC'de unsigned long yok");
    else if (u) { if (v > UINT32_MAX) hata(t->k, "sabit unsigned int'e sigmiyor"); t->sayi_turu = S_UNSIGNED; }
    else if (!l && v <= INT32_MAX) t->sayi_turu = S_INT;
    else if (!l && taban != 10 && v <= UINT32_MAX) t->sayi_turu = S_UNSIGNED;
    else if (v <= INT64_MAX) t->sayi_turu = S_LONG;
    else hata(t->k, "sabit hicbir MiniC tamsayi turune sigmiyor");
}

/* ---- karakter ve dizgi sabitleri: kacis dizileri ---- */
static int kacis_oku(void) {                    /* p, '\\'den sonraki karakterde */
    const char *bas = p - 1;
    int c = *p++;
    switch (c) {
    case 'n': return '\n';  case 't': return '\t';  case 'r': return '\r';
    case '0': case '1': case '2': case '3': case '4': case '5': case '6': case '7': {
        int v = c - '0';
        for (int i = 0; i < 2 && *p >= '0' && *p <= '7'; i++) v = v * 8 + (*p++ - '0');
        if (v > 255) hata(konum(bas), "sekizlik kacis 255'ten buyuk");
        return v & 255;
    }
    case 'x': {
        if (!hex(*p)) { hata(konum(bas), "\\x'ten sonra onaltilik rakam yok"); return 0; }
        int v = 0;
        while (hex(*p)) v = v * 16 + hex_deger(*p++);
        if (v > 255) hata(konum(bas), "onaltilik kacis 255'ten buyuk");
        return v & 255;
    }
    case '\\': case '\'': case '"': case '?': return c;
    case 'a': return '\a';  case 'b': return '\b';  case 'f': return '\f';  case 'v': return '\v';
    default:
        hata(konum(bas), "bilinmeyen kacis dizisi '\\%c'", c);
        return c;
    }
}

static void karakter_oku(Token *t) {
    const char *bas = p++;
    int v = 0, n = 0;
    while (p < son && *p != '\'' && *p != '\n') {
        int c = *p++ == '\\' ? kacis_oku() : (unsigned char)p[-1];
        v = c; n++;
    }
    if (*p != '\'') { t->k = konum(bas); hata(t->k, "kapanmamis karakter sabiti"); }
    else p++;
    t->k = konum(bas);
    t->tur = T_SAYI;
    t->sayi_turu = S_INT;
    t->deger = (int8_t)v;                      /* char isaretli: '\xff' == -1 */
    if (n == 0) hata(t->k, "bos karakter sabiti");
    else if (n > 1) hata(t->k, "MiniC'de cok karakterli sabit yok");
}

static void dizgi_oku(Token *t) {
    const char *bas = p++;
    char *tampon = (char *)malloc(son - p + 1);
    int n = 0;
    while (p < son && *p != '"' && *p != '\n') tampon[n++] = *p++ == '\\' ? kacis_oku() : p[-1];
    if (*p != '"') { t->k = konum(bas); hata(t->k, "kapanmamis dizgi"); }
    else p++;
    t->k = konum(bas);
    t->tur = T_DIZGI;
    t->metin = arena_kopya(tampon, n);
    t->uzunluk = n;
    free(tampon);
}

/* ---- tek bir token ---- */
static bool token_oku(Token *t) {               /* son'a gelindiyse false */
    bosluk_atla();
    memset(t, 0, sizeof *t);
    if (p >= son) { t->k = konum(p); t->tur = T_SON; return false; }
    const char *bas = p;
    if (harf(*p)) {
        while (harf(*p) || rakam(*p)) p++;
        t->k = konum(bas);
        t->tur = anahtar_mi(bas, (int)(p - bas));
        if (t->tur == T_AD) t->metin = arena_kopya(bas, (int)(p - bas));
    } else if (rakam(*p)) sayi_oku(t);
    else if (*p == '\'') karakter_oku(t);
    else if (*p == '"') dizgi_oku(t);
    else {
        int boy;
        TokTur tur = isaret_tani(p, &boy);
        if (tur == T_SON) {
            p++;
            t->k = konum(bas);
            hata(t->k, "beklenmeyen karakter '%c'", *bas >= 32 && *bas < 127 ? *bas : '?');
            return token_oku(t);
        }
        p += boy;
        t->k = konum(bas);
        t->tur = tur;
    }
    return true;
}

/* ---- on islemci: #include atlanir, #define AD tokenlar ---- */
typedef struct { char *ad; Token *govde; int n; } Makro;
static Makro makrolar[256];
static int makro_n;

static Makro *makro_bul(const char *ad) {
    for (int i = makro_n - 1; i >= 0; i--) if (!strcmp(makrolar[i].ad, ad)) return &makrolar[i];
    return NULL;
}

static void yonerge(void) {                    /* p, satir basindaki '#' uzerinde */
    const char *bas = p++;
    while (*p == ' ' || *p == '\t') p++;
    const char *ad = p;
    while (harf(*p)) p++;
    int n = (int)(p - ad);
    const char *satir_sonu = p;
    while (satir_sonu < son && *satir_sonu != '\n') satir_sonu++;
    if (n == 7 && !memcmp(ad, "include", 7)) { p = satir_sonu; return; }
    if (n == 6 && !memcmp(ad, "define", 6)) {
        const char *eski_son = son;
        son = satir_sonu;
        Token adt;
        if (!token_oku(&adt) || adt.tur != T_AD) { hata(konum(bas), "#define'dan sonra bir ad bekleniyordu"); p = son; son = eski_son; return; }
        if (*p == '(') { hata(konum(bas), "MiniC'de parametreli makro yok"); p = son; son = eski_son; return; }
        Token govde[64], t; int n = 0;
        while (token_oku(&t) && n < 64) govde[n++] = t;
        son = eski_son;
        Makro *m = makro_bul(adt.metin);
        if (m) {                                /* yeniden tanim: eskisinin yerine gecer; farkliysa uyar */
            bool ayni = m->n == n;
            for (int j = 0; ayni && j < n; j++)
                ayni = govde[j].tur == m->govde[j].tur && govde[j].deger == m->govde[j].deger &&
                       (!govde[j].metin || !strcmp(govde[j].metin, m->govde[j].metin));
            if (!ayni) uyari(adt.k, "'%s' makrosu yeniden tanimlandi", adt.metin);
        } else {
            if (makro_n == 256) { hata(adt.k, "cok fazla makro"); return; }
            m = &makrolar[makro_n++];
            m->ad = adt.metin;
            m->govde = (Token *)malloc(sizeof(Token) * 64);
        }
        memcpy(m->govde, govde, sizeof(Token) * n);
        m->n = n;
        return;
    }
    p = satir_sonu;
    Konum k = { satir, (int)(bas - satir_basi) + 1, (int)(bas - kaynak.metin), (int)(satir_sonu - bas) };
    hata(k, "MiniC bu on islemci yonergesini desteklemiyor");
}

/* ---- butun kaynak ---- */
static Token *tokenler; static int n_, kap;
static void ekle(Token t) {
    if (n_ == kap) { kap = kap ? kap * 2 : 1024; tokenler = (Token *)realloc(tokenler, kap * sizeof *tokenler); }
    tokenler[n_++] = t;
}

static void makro_ac(Token t, int derinlik) {
    Makro *m = t.tur == T_AD ? makro_bul(t.metin) : NULL;
    if (!m) { ekle(t); return; }
    if (derinlik > 16) { hata(t.k, "makro acilimi cok derin"); return; }
    for (int i = 0; i < m->n; i++) {
        Token u = m->govde[i];
        u.k = t.k;                             /* hata mesajlari kullanim yerini gostersin */
        makro_ac(u, derinlik + 1);
    }
}

static bool satir_basinda(void) {
    for (const char *s = satir_basi; s < p; s++) if (*s != ' ' && *s != '\t') return false;
    return true;
}

Token *tokenlere_ayir(int *n) {
    static bool kuruldu;
    if (!kuruldu) { anahtarlari_kur(); isaretleri_kur(); kuruldu = true; }
    n_ = 0;
    /* onceden tanimli makrolar: C'de <stdio.h> ve <stddef.h>'den gelirler */
    static const char *ON_TANIMLI = "#define EOF (-1)\n#define NULL ((void *)0)\n";
    p = satir_basi = ON_TANIMLI; son = p + strlen(p); satir = 1;
    while (p < son) { yonerge(); if (p < son && *p == '\n') p++; }
    p = satir_basi = kaynak.metin; son = kaynak.metin + kaynak.boy; satir = 1;
    Token t;
    for (;;) {
        bosluk_atla();
        if (p < son && *p == '#' && satir_basinda()) { yonerge(); continue; }
        if (!token_oku(&t)) break;
        /* yan yana dizgiler birlesir: "ab" "cd" == "abcd" */
        if (t.tur == T_DIZGI && n_ > 0 && tokenler[n_ - 1].tur == T_DIZGI) {
            Token *o = &tokenler[n_ - 1];
            char *m = (char *)arena_al(o->uzunluk + t.uzunluk + 1);
            memcpy(m, o->metin, o->uzunluk); memcpy(m + o->uzunluk, t.metin, t.uzunluk);
            o->metin = m; o->uzunluk += t.uzunluk;
            o->k.uzunluk = t.k.ofset + t.k.uzunluk - o->k.ofset;
            continue;
        }
        makro_ac(t, 0);
    }
    ekle(t);                                   /* T_SON */
    *n = n_;
    return tokenler;
}
```

</details>

<details>
<summary>tip.cpp</summary>

```cpp
/* tip.cpp: MiniC tiplerinin temsili. Tipler bir graf: isaretci ve dizi bir taban tipi gosteriyor. */
#include <stdio.h>
#include <string.h>
#include "minic.h"

static Tip temel(TipTur tur, int boyut) { Tip t = {}; t.tur = tur; t.boyut = t.hiza = boyut; return t; }
static Tip t_void = temel(TP_VOID, 1), t_char = temel(TP_CHAR, 1), t_int = temel(TP_INT, 4),
           t_unsigned = temel(TP_UNSIGNED, 4), t_long = temel(TP_LONG, 8), t_hata = temel(TP_INT, 4);
Tip *tip_hata = &t_hata;
Tip *tip_void = &t_void, *tip_char = &t_char, *tip_int = &t_int, *tip_unsigned = &t_unsigned, *tip_long = &t_long;

Tip *isaretci(Tip *taban) {
    Tip *t = yeni<Tip>();
    t->tur = TP_ISARETCI; t->boyut = t->hiza = 8; t->taban = taban;
    return t;
}

Tip *dizi(Tip *eleman, int n) {
    Tip *t = yeni<Tip>();
    t->tur = TP_DIZI; t->taban = eleman; t->uzunluk = n;
    t->boyut = n < 0 ? 0 : eleman->boyut * n; t->hiza = eleman->hiza;
    return t;
}

bool tamsayi_mi(Tip *t) { return t->tur == TP_CHAR || t->tur == TP_INT || t->tur == TP_UNSIGNED || t->tur == TP_LONG; }
bool skaler_mi(Tip *t)  { return tamsayi_mi(t) || t->tur == TP_ISARETCI; }
bool isaretli_mi(Tip *t) { return t->tur != TP_UNSIGNED && t->tur != TP_ISARETCI; }

/* Ders 3.5: char < int = unsigned < long */
int derece(Tip *t) {
    switch (t->tur) { case TP_CHAR: return 1; case TP_INT: case TP_UNSIGNED: return 2; case TP_LONG: return 3; default: return 0; }
}

bool ayni_tip(Tip *a, Tip *b) {
    if (a == b) return true;
    if (a->tur != b->tur) return false;
    switch (a->tur) {
    case TP_ISARETCI: return ayni_tip(a->taban, b->taban);
    case TP_DIZI: return a->uzunluk == b->uzunluk && ayni_tip(a->taban, b->taban);
    case TP_STRUCT: return a == b;
    case TP_FONK: {
        if (!ayni_tip(a->taban, b->taban) || a->param_sayisi != b->param_sayisi || a->degisken_arg != b->degisken_arg) return false;
        for (Param *x = a->paramlar, *y = b->paramlar; x; x = x->sonraki, y = y->sonraki)
            if (!ayni_tip(x->tip, y->tip)) return false;
        return true;
    }
    default: return true;
    }
}

/* tipin okunabilir yazilisi: "int *", "char[4]", "int (int, char *)" */
static void yaz(Tip *t, char *b, int boy) {
    char ic[256];
    switch (t->tur) {
    case TP_VOID: snprintf(b, boy, "void"); break;
    case TP_CHAR: snprintf(b, boy, "char"); break;
    case TP_INT: snprintf(b, boy, "int"); break;
    case TP_UNSIGNED: snprintf(b, boy, "unsigned int"); break;
    case TP_LONG: snprintf(b, boy, "long"); break;
    case TP_STRUCT: snprintf(b, boy, "struct %s", t->ad); break;
    case TP_ISARETCI:
        yaz(t->taban, ic, sizeof ic);
        snprintf(b, boy, t->taban->tur == TP_ISARETCI ? "%s*" : "%s *", ic);
        break;
    case TP_DIZI:
        yaz(t->taban, ic, sizeof ic);
        if (t->uzunluk < 0) snprintf(b, boy, "%s[]", ic); else snprintf(b, boy, "%s[%d]", ic, t->uzunluk);
        break;
    case TP_FONK: {
        yaz(t->taban, ic, sizeof ic);
        int n = snprintf(b, boy, "%s (", ic);
        for (Param *p = t->paramlar; p && n < boy; p = p->sonraki) {
            yaz(p->tip, ic, sizeof ic);
            n += snprintf(b + n, boy - n, "%s%s", ic, p->sonraki || t->degisken_arg ? ", " : "");
        }
        if (n < boy) snprintf(b + n, boy - n, t->degisken_arg ? "...)" : t->paramlar ? ")" : "void)");
        break;
    }
    }
}

void tip_yaz(Tip *t, char *tampon, int boy) { yaz(t, tampon, boy); }

const char *tip_metni(Tip *t) {
    static char tampon[8][256];
    static int i;
    i = (i + 1) % 8;
    yaz(t, tampon[i], sizeof tampon[i]);
    return tampon[i];
}
```

</details>

<details>
<summary>ast.cpp</summary>

```cpp
/* ast.cpp: soyut sozdizimi agaci dugumleri ve agac yazdirma. */
#include <stdio.h>
#include <string.h>
#include "minic.h"

const char *DUGUM_ADLARI[D_TUR_SAYISI] = {
    "SAYI", "DIZGI", "AD", "IKILI", "TEKLI", "ADRES", "ICERIK", "ATAMA", "BILESIK",
    "ONEK", "SONEK", "VE", "VEYA", "KOSUL", "CAGRI", "INDIS", "UYE", "OK",
    "SIZEOF_TIP", "SIZEOF", "CAST",
    "YUKLE", "DONUSUM", "CURUME",
    "VIRGUL",
    "BLOK", "IFADE", "EGER", "IKEN", "YAP", "ICIN", "DON", "KIR", "DEVAM",
    "SECIM", "DURUM", "VARSAYILAN", "BOS", "YEREL",
    "FONKSIYON", "GLOBAL", "STRUCT",
};

/* ---- dugumler arenadan ayriliyor (Ders 8.21): tek tek serbest birakilmiyor ---- */
Dugum *dugum(DugumTur tur, Konum k) {
    Dugum *d = yeni<Dugum>();
    d->tur = tur;
    d->k = k;
    return d;
}

/* ---- her dugum turunun cocuklari ---- */
static int cocuklar(Dugum *d, Dugum **c) {
    int n = 0;
    switch (d->tur) {
    case D_BLOK:
        for (Dugum *x = d->a; x; x = x->sonraki) c[n++] = x;
        break;
    case D_CAGRI:
        for (Dugum *x = d->b; x; x = x->sonraki) c[n++] = x;
        break;
    case D_FONKSIYON:
        if (d->a) c[n++] = d->a;
        break;
    case D_YEREL: case D_GLOBAL:
        if (d->ilk_deger) c[n++] = d->ilk_deger;
        break;
    default:
        if (d->a) c[n++] = d->a;
        if (d->b) c[n++] = d->b;
        if (d->c) c[n++] = d->c;
        if (d->d) c[n++] = d->d;
    }
    return n;
}

static bool ifade_mi(Dugum *d) { return d->tur < D_BLOK; }

static void etiket(Dugum *d, bool tipli) {
    printf("%s", DUGUM_ADLARI[d->tur]);
    switch (d->tur) {
    case D_SAYI: printf(" %lld", (long long)d->deger); break;
    case D_DIZGI: {
        printf(" \"");
        for (int i = 0; i < d->uzunluk; i++) {
            int ch = (unsigned char)d->metin[i];
            if (ch == '\n') printf("\\n"); else if (ch == '"' || ch == '\\') printf("\\%c", ch);
            else if (ch < 32 || ch > 126) printf("\\x%02x", ch); else putchar(ch);
        }
        printf("\"");
        break;
    }
    case D_IKILI: case D_TEKLI: case D_BILESIK: case D_ONEK: case D_SONEK:
        printf(" %s", TOKEN_ADLARI[d->islec]); break;
    case D_AD: printf(" %s", d->ad); if (d->deger) printf(" +%lld", (long long)d->deger); break;
    case D_UYE: case D_OK: case D_CAGRI: printf(" %s", d->ad); break;
    case D_FONKSIYON: case D_GLOBAL: case D_YEREL: case D_STRUCT_TANIMI: printf(" %s", d->ad); break;
    case D_SIZEOF_TIP: case D_CAST: printf(" (%s)", tip_metni(d->tip)); break;
    case D_DURUM: if (!d->a) printf(" %lld", (long long)d->deger); break;
    default: break;
    }
    if (d->tur == D_FONKSIYON || d->tur == D_GLOBAL || d->tur == D_YEREL || d->tur == D_STRUCT_TANIMI)
        printf(" '%s'", tip_metni(d->tip));
    else if (tipli && ifade_mi(d) && d->tip && d->tur != D_CAST && d->tur != D_SIZEOF_TIP)
        printf(" '%s'", tip_metni(d->tip));
    if (tipli && d->sembol && d->tur == D_AD)
        printf(" -> %d:%d", d->sembol->k.satir, d->sembol->k.sutun);
    if (tipli && (d->tur == D_YEREL || (d->tur == D_AD && d->sembol && d->sembol->tur == SM_DEGISKEN)) && d->sembol)
        printf(d->sembol->yerel ? " [cerceve+%d]" : " [veri %d]", d->sembol->ofset);
    if (tipli && d->tur == D_FONKSIYON && d->a) printf(" [cerceve %d bayt]", d->cerceve_boyu);
    printf("\n");
}

static void yaz(Dugum *d, const char *girinti, bool tipli) {
    etiket(d, tipli);
    Dugum *c[256];
    int n = cocuklar(d, c);
    for (int i = 0; i < n; i++) {
        bool son = i == n - 1;
        printf("%s%s", girinti, son ? "`-" : "|-");
        char yeni[512];
        snprintf(yeni, sizeof yeni, "%s%s", girinti, son ? "  " : "| ");
        yaz(c[i], yeni, tipli);
    }
}

void agac_yaz(Dugum *program, bool tipli) {
    for (Dugum *d = program; d; d = d->sonraki) yaz(d, "", tipli);
}
```

</details>

<details>
<summary>parser.cpp</summary>

```cpp
/* parser.cpp: MiniC icin ozyinelemeli inis ayristiricisi; ifadeler icin Pratt ayristiricisi. */
#include <stdarg.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "minic.h"

/* ---- token akisi ---- */
static Token *tk;
static int i;
static bool panik;                             /* bir sozdizim hatasindan sonra senkronize olana kadar */
bool iz_pratt;
static int iz_derinlik;

static Token *bak(void)   { return &tk[i]; }
static Token *sonraki(void) { return tk[i].tur == T_SON ? &tk[i] : &tk[i + 1]; }
static Token *ilerle(void) { Token *t = &tk[i]; if (t->tur != T_SON) i++; return t; }
static bool kabul(TokTur t) { if (tk[i].tur == t) { i++; return true; } return false; }

static const char *metni(Token *t) {            /* hata mesajlari icin tokenin kaynaktaki yazilisi */
    static char m[4][64]; static int j;
    if (t->tur == T_SON) return "dosya sonu";
    j = (j + 1) % 4;
    snprintf(m[j], sizeof m[j], "%.*s", t->k.uzunluk < 60 ? t->k.uzunluk : 60, kaynak.metin + t->k.ofset);
    return m[j];
}

static Konum kapsa(Konum a, Konum b) {          /* a'nin basindan b'nin sonuna */
    Konum k = a;
    if (b.ofset + b.uzunluk > a.ofset) k.uzunluk = b.ofset + b.uzunluk - a.ofset;
    return k;
}

static Konum onceki_son(void) {                 /* bir onceki tokenin hemen sonu */
    if (i == 0) return tk[0].k;
    Konum k = tk[i - 1].k;
    k.sutun += k.uzunluk; k.ofset += k.uzunluk; k.uzunluk = 1;
    return k;
}

/* ---- hatalar ve panik modu (Ders 15.10) ---- */
static void sozdizim_hatasi(Konum k, const char *bicim, ...) {
    if (panik) return;                          /* ayni hatanin yan etkilerini raporlama */
    panik = true;
    char m[256];
    va_list ap; va_start(ap, bicim); vsnprintf(m, sizeof m, bicim, ap); va_end(ap);
    hata(k, "%s", m);
}

static bool bekle(TokTur t, const char *nerede) {
    if (kabul(t)) return true;
    /* ; ) ] eksikse clang gibi bir onceki tokenin sonunu goster */
    if (t == P_NOKTALI || t == P_SAGPAR || t == P_SAGKOSE) {
        if (!panik) {                           /* clang gibi: eksik token'i nereye koyacagini da goster */
            panik = true;
            hata_duzeltmeli(onceki_son(), TOKEN_ADLARI[t], "'%s' bekleniyordu (%s)", TOKEN_ADLARI[t], nerede);
        }
        return false;
    }
    sozdizim_hatasi(bak()->k, "'%s' bekleniyordu (%s)", TOKEN_ADLARI[t], nerede);
    return false;
}

/* kapanmayan bir parantez icin: acildigi yeri de goster */
static void kapat(TokTur t, Konum acilis, const char *nerede) {
    int once = hata_sayisi;
    bekle(t, nerede);
    if (hata_sayisi > once) not_(acilis, "eslesmesi gereken '%s' burada", TOKEN_ADLARI[t - 1]);
}

static bool deyim_baslar(TokTur t) {
    switch (t) {
    case K_IF: case K_WHILE: case K_DO: case K_FOR: case K_RETURN: case K_BREAK: case K_CONTINUE:
    case K_SWITCH: case K_CASE: case K_DEFAULT: case K_INT: case K_CHAR: case K_LONG:
    case K_UNSIGNED: case K_VOID: case K_STRUCT: case P_SOLSUSLU:
        return true;
    default: return false;
    }
}

/* Senkronizasyon: ';'yi yutarak ya da '}' veya yeni bir deyimin basinda durarak toparlan. */
static void senkronize(int baslangic) {
    if (!panik) return;
    int derinlik = 0;                           /* atlanan parantezlerin icindeyken durma */
    while (bak()->tur != T_SON) {
        TokTur t = bak()->tur;
        if (derinlik == 0) {
            if (kabul(P_NOKTALI)) break;
            if (t == P_SAGSUSLU) { if (i == baslangic) i++; break; }
            if (i > baslangic && deyim_baslar(t) && t != P_SOLSUSLU) break;
        }
        if (t == P_SOLPAR || t == P_SOLKOSE || t == P_SOLSUSLU) derinlik++;
        else if ((t == P_SAGPAR || t == P_SAGKOSE || t == P_SAGSUSLU) && derinlik > 0) derinlik--;
        i++;
    }
    panik = false;
}

/* ---- tipler ---- */
typedef struct Etiket { char *ad; Tip *tip; struct Etiket *sonraki; } Etiket;
static Etiket *etiketler;                      /* struct etiketleri (MiniC'de hepsi global) */

static Tip *struct_bul(char *ad, Konum k) {
    for (Etiket *e = etiketler; e; e = e->sonraki) if (!strcmp(e->ad, ad)) return e->tip;
    Etiket *e = yeni<Etiket>();
    e->ad = ad;
    e->tip = yeni<Tip>();
    e->tip->tur = TP_STRUCT; e->tip->ad = ad; e->tip->hiza = 1;
    e->sonraki = etiketler; etiketler = e;
    (void)k;
    return e->tip;
}

static bool tip_baslar(TokTur t) {
    return t == K_INT || t == K_CHAR || t == K_LONG || t == K_UNSIGNED || t == K_VOID || t == K_STRUCT;
}

static Dugum *ifade(void);
static Dugum *atama_ifadesi(void);
enum { B_DEGISKEN, B_UST, B_PARAM };          /* bildirici nerede: fonksiyon yalnizca ust duzeyde, adsizlik yalnizca parametrede */
static Tip *bildirici(Tip *taban, char **ad, Konum *k, int mod, Param **paramlar, bool *fonk);
static Dugum *struct_govdesi;                  /* son okunan struct tanimi (ust duzeyde raporlanir) */

static int64_t sabit_degerlendir(Dugum *d, bool *ok);

/* tip_belirteci := void | char | int | long [long] [int] | unsigned [int] | struct AD [ { uyeler } ] */
static Tip *tip_belirteci(void) {
    Token *t = ilerle();
    switch (t->tur) {
    case K_VOID: return tip_void;
    case K_CHAR: return tip_char;
    case K_INT: return tip_int;
    case K_LONG: kabul(K_LONG); kabul(K_INT); return tip_long;
    case K_UNSIGNED:
        if (bak()->tur == K_CHAR || bak()->tur == K_LONG) {
            sozdizim_hatasi(bak()->k, "MiniC'de 'unsigned %s' yok", TOKEN_ADLARI[bak()->tur]);
            ilerle();
        }
        kabul(K_INT);
        return tip_unsigned;
    case K_STRUCT: {
        Token *ad = bak();
        if (!bekle(T_AD, "'struct'tan sonra")) return tip_int;
        Tip *st = struct_bul(ad->metin, ad->k);
        if (kabul(P_SOLSUSLU)) {
            if (st->tam) hata(ad->k, "'struct %s' yeniden tanimlaniyor", ad->metin);
            Uye *ilk = NULL, **son = &ilk;
            while (bak()->tur != P_SAGSUSLU && bak()->tur != T_SON) {
                int bas = i;
                if (!tip_baslar(bak()->tur)) { sozdizim_hatasi(bak()->k, "bir uye bildirimi bekleniyordu"); senkronize(bas); continue; }
                Tip *taban = tip_belirteci();
                do {
                    Uye *u = yeni<Uye>();
                    bool fonk;
                    u->tip = bildirici(taban, &u->ad, &u->k, B_DEGISKEN, NULL, &fonk);
                    *son = u; son = &u->sonraki;
                } while (kabul(P_VIRGUL));
                bekle(P_NOKTALI, "uye bildiriminden sonra");
                senkronize(bas);
            }
            bekle(P_SAGSUSLU, "struct govdesinin sonunda");
            st->uyeler = ilk;
            st->tam = true;
            Dugum *d = dugum(D_STRUCT_TANIMI, ad->k);
            d->ad = ad->metin; d->tip = st;
            struct_govdesi = d;
        }
        return st;
    }
    default:
        i--;
        sozdizim_hatasi(t->k, "bir tip bekleniyordu, '%s' geldi", metni(t));
        ilerle();
        return tip_int;
    }
}

/* ---- sabit ifadeler ---- */
/* Dizi boyutu gibi yerlerde: yalnizca sabitlerden ve islemlerden olusan bir ifade. */
static int64_t sabit_degerlendir(Dugum *d, bool *ok) {
    bool a_ok = true, b_ok = true;
    switch (d->tur) {
    case D_SAYI: return d->deger;
    case D_TEKLI: {
        int64_t v = sabit_degerlendir(d->a, ok);
        return d->islec == P_EKSI ? -v : d->islec == P_TILDE ? ~v : d->islec == P_UNLEM ? !v : v;
    }
    case D_IKILI: {
        int64_t x = sabit_degerlendir(d->a, &a_ok), y = sabit_degerlendir(d->b, &b_ok);
        if (!a_ok || !b_ok) { *ok = false; return 0; }
        switch (d->islec) {
        case P_ARTI: return x + y; case P_EKSI: return x - y; case P_YILDIZ: return x * y;
        case P_BOLU: if (y) return x / y; break;
        case P_YUZDE: if (y) return x % y; break;
        case P_SOLKAY: return x << y; case P_SAGKAY: return x >> y;
        default: break;
        }
        break;
    }
    default: break;
    }
    *ok = false;
    return 0;
}

/* ---- bildiriciler ---- */
/* bildirici := {'*'} AD { '[' sabit ']' }  |  {'*'} AD '(' parametreler ')'
   C'de bildirici bir ifadeye benzer: "int *a[3]" a'nin 3 elemanli bir isaretci dizisi oldugunu soyler. */
static Tip *bildirici(Tip *taban, char **ad, Konum *k, int mod, Param **paramlar, bool *fonk) {
    Tip *t = taban;
    *fonk = false;
    while (kabul(P_YILDIZ)) t = isaretci(t);
    if (bak()->tur == P_SOLPAR) {
        sozdizim_hatasi(bak()->k, "MiniC'de parantezli bildirici (orn. 'int (*p)[3]') yok");
        *ad = (char *)"?"; *k = bak()->k;
        return t;
    }
    Token *a = bak();
    if (a->tur != T_AD) {
        if (mod == B_PARAM) { *ad = NULL; *k = a->k; }   /* prototipte adsiz parametre: int f(int, char *) */
        else { sozdizim_hatasi(a->k, "bir ad bekleniyordu, '%s' geldi", metni(a)); *ad = (char *)"?"; *k = a->k; }
    } else { ilerle(); *ad = a->metin; *k = a->k; }

    if (bak()->tur == P_SOLPAR && mod != B_UST) {
        sozdizim_hatasi(bak()->k, "MiniC'de fonksiyonlar yalnizca ust duzeyde bildirilebilir");
        return t;
    }
    if (bak()->tur == P_SOLPAR) {               /* fonksiyon */
        ilerle();
        *fonk = true;
        Tip *ft = yeni<Tip>();
        ft->tur = TP_FONK; ft->taban = t; ft->boyut = ft->hiza = 1;
        Param *ilk = NULL, **son = &ilk;
        if (bak()->tur == K_VOID && sonraki()->tur == P_SAGPAR) ilerle();
        else if (bak()->tur != P_SAGPAR) {
            do {
                Param *p = yeni<Param>();
                Tip *pt = tip_belirteci();
                bool f2;
                p->tip = bildirici(pt, &p->ad, &p->k, B_PARAM, NULL, &f2);
                if (p->tip->tur == TP_DIZI) p->tip = isaretci(p->tip->taban);   /* dizi parametre isaretciye doner */
                *son = p; son = &p->sonraki;
                ft->param_sayisi++;
            } while (kabul(P_VIRGUL));
        }
        bekle(P_SAGPAR, "parametre listesinin sonunda");
        ft->paramlar = ilk;
        if (paramlar) *paramlar = ilk;
        return ft;
    }
    /* dizi boyutlari: a[2][3], 2 elemanli, her elemani 3 elemanli bir dizi */
    int boyutlar[8], n = 0;
    while (kabul(P_SOLKOSE)) {
        if (bak()->tur == P_SAGKOSE) { boyutlar[n++] = -1; ilerle(); continue; }
        Dugum *e = atama_ifadesi();
        bool ok = true;
        int64_t v = sabit_degerlendir(e, &ok);
        if (!ok) { hata(e->k, "dizi boyutu bir tamsayi sabiti olmali"); v = 1; }
        else if (v <= 0) { hata(e->k, "dizi boyutu pozitif olmali"); v = 1; }
        if (n < 8) boyutlar[n++] = (int)v;
        bekle(P_SAGKOSE, "dizi boyutundan sonra");
    }
    for (int j = n - 1; j >= 0; j--) t = dizi(t, boyutlar[j]);
    return t;
}

/* ---- ifadeler: Pratt ayristiricisi (Ders 15.7) ---- */
/* Ikili islecler icin (sol, sag) baglama gucleri. Sol birlesmeli: sag = sol + 1; sag birlesmeli: sag = sol. */
static bool ikili_guc(TokTur t, int *sol, int *sag) {
    int g;
    switch (t) {
    case P_VIRGUL: g = 1; break;
    case P_ESIT: case P_ARTIESIT: case P_EKSIESIT: case P_CARPESIT: case P_BOLESIT: case P_YUZDEESIT:
    case P_VEESIT: case P_VEYAESIT: case P_SAPKAESIT: case P_SOLKAYESIT: case P_SAGKAYESIT:
        *sol = 2; *sag = 2; return true;       /* sag birlesmeli */
    case P_SORU: *sol = 3; *sag = 3; return true;
    case P_VEYAVEYA: g = 4; break;
    case P_VEVE: g = 5; break;
    case P_VEYA: g = 6; break;
    case P_SAPKA: g = 7; break;
    case P_VE: g = 8; break;
    case P_ESITESIT: case P_ESITDEGIL: g = 9; break;
    case P_KUCUK: case P_BUYUK: case P_KE: case P_BE: g = 10; break;
    case P_SOLKAY: case P_SAGKAY: g = 11; break;
    case P_ARTI: case P_EKSI: g = 12; break;
    case P_YILDIZ: case P_BOLU: case P_YUZDE: g = 13; break;
    default: return false;
    }
    *sol = g; *sag = g + 1;
    return true;
}
enum { ONEK_GUC = 14, SONEK_GUC = 15 };

static void iz(const char *bicim, ...) {
    if (!iz_pratt) return;
    va_list ap; va_start(ap, bicim);
    printf("%*s", iz_derinlik * 2 - 2, "");
    vprintf(bicim, ap);
    printf("\n");
    va_end(ap);
}

static Dugum *ifade_bp(int min_guc);

static Dugum *birincil(void) {
    Token *t = ilerle();
    Dugum *d;
    switch (t->tur) {
    case T_SAYI:
        d = dugum(D_SAYI, t->k); d->deger = t->deger;
        d->tip = t->sayi_turu == S_INT ? tip_int : t->sayi_turu == S_UNSIGNED ? tip_unsigned : tip_long;
        iz("birincil: SAYI %.*s", t->k.uzunluk, kaynak.metin + t->k.ofset);
        return d;
    case T_DIZGI:
        d = dugum(D_DIZGI, t->k); d->metin = t->metin; d->uzunluk = t->uzunluk;
        return d;
    case T_AD:
        d = dugum(D_AD, t->k); d->ad = t->metin;
        iz("birincil: AD %s", t->metin);
        return d;
    case P_SOLPAR: {
        d = ifade();
        kapat(P_SAGPAR, t->k, "parantezli ifadenin sonunda");
        return d;
    }
    default:
        i--;
        sozdizim_hatasi(t->k, "bir ifade bekleniyordu, '%s' geldi", metni(t));
        d = dugum(D_SAYI, t->k); d->tip = tip_int;
        return d;
    }
}

static Tip *tip_adi(void) {                    /* cast ve sizeof icin: tip_belirteci {'*'} */
    Tip *t = tip_belirteci();
    while (kabul(P_YILDIZ)) t = isaretci(t);
    return t;
}

static Dugum *onek(void) {
    Token *t = bak();
    Dugum *d;
    switch (t->tur) {
    case P_EKSI: case P_ARTI: case P_UNLEM: case P_TILDE:
        ilerle();
        iz("onek: '%s', isleneni min %d ile oku", TOKEN_ADLARI[t->tur], ONEK_GUC);
        d = dugum(D_TEKLI, t->k); d->islec = t->tur; d->a = ifade_bp(ONEK_GUC);
        d->k = kapsa(t->k, d->a->k);
        return d;
    case P_YILDIZ: case P_VE:
        ilerle();
        iz("onek: '%s', isleneni min %d ile oku", TOKEN_ADLARI[t->tur], ONEK_GUC);
        d = dugum(t->tur == P_YILDIZ ? D_ICERIK : D_ADRES, t->k); d->a = ifade_bp(ONEK_GUC);
        d->k = kapsa(t->k, d->a->k);
        return d;
    case P_ARTIARTI: case P_EKSIEKSI:
        ilerle();
        iz("onek: '%s', isleneni min %d ile oku", TOKEN_ADLARI[t->tur], ONEK_GUC);
        d = dugum(D_ONEK, t->k); d->islec = t->tur; d->a = ifade_bp(ONEK_GUC);
        d->k = kapsa(t->k, d->a->k);
        return d;
    case K_SIZEOF:
        ilerle();
        if (bak()->tur == P_SOLPAR && tip_baslar(sonraki()->tur)) {
            ilerle();
            d = dugum(D_SIZEOF_TIP, t->k); d->tip = tip_adi();
            bekle(P_SAGPAR, "sizeof'taki tipten sonra");
        } else {
            d = dugum(D_SIZEOF_IFADE, t->k); d->a = ifade_bp(ONEK_GUC);
        }
        d->k = kapsa(t->k, tk[i - 1].k);
        return d;
    case P_SOLPAR:
        if (tip_baslar(sonraki()->tur)) {      /* (tip) ifade */
            ilerle();
            d = dugum(D_CAST, t->k); d->tip = tip_adi();
            bekle(P_SAGPAR, "cast'teki tipten sonra");
            d->a = ifade_bp(ONEK_GUC);
            d->k = kapsa(t->k, d->a->k);
            return d;
        }
        return birincil();
    default:
        return birincil();
    }
}

static Dugum *ifade_bp(int min_guc) {
    iz_derinlik++;
    iz("ifade_bp(min %d)", min_guc);
    Dugum *sol = onek();
    for (;;) {
        Token *t = bak();
        /* sonek islecler: hepsinden siki baglar */
        if (t->tur == P_SOLKOSE || t->tur == P_SOLPAR || t->tur == P_NOKTA || t->tur == P_OK ||
            t->tur == P_ARTIARTI || t->tur == P_EKSIEKSI) {
            if (SONEK_GUC < min_guc) break;
            ilerle();
            Dugum *d;
            if (t->tur == P_SOLKOSE) {
                d = dugum(D_INDIS, sol->k); d->a = sol; d->b = ifade();
                bekle(P_SAGKOSE, "indisten sonra");
            } else if (t->tur == P_SOLPAR) {
                d = dugum(D_CAGRI, sol->k);
                if (sol->tur != D_AD) hata(sol->k, "MiniC'de yalnizca adiyla fonksiyon cagrilabilir");
                d->ad = sol->ad;
                Dugum *ilk = NULL, **son = &ilk;
                if (bak()->tur != P_SAGPAR)
                    do { Dugum *a = ifade_bp(2); *son = a; son = &a->sonraki; } while (kabul(P_VIRGUL));
                kapat(P_SAGPAR, t->k, "arguman listesinin sonunda");
                d->b = ilk;
            } else if (t->tur == P_NOKTA || t->tur == P_OK) {
                d = dugum(t->tur == P_NOKTA ? D_UYE : D_OK, sol->k); d->a = sol;
                Token *u = bak();
                if (bekle(T_AD, t->tur == P_NOKTA ? "'.'dan sonra" : "'->'dan sonra")) d->ad = u->metin;
                else d->ad = (char *)"?";
            } else {
                d = dugum(D_SONEK, sol->k); d->islec = t->tur; d->a = sol;
            }
            d->k = kapsa(sol->k, tk[i - 1].k);
            iz("sonek: '%s'", metni(t));
            sol = d;
            continue;
        }
        int sg, sa;
        if (!ikili_guc(t->tur, &sg, &sa)) { iz("dur: '%s' ikili islec degil", metni(t)); break; }
        if (sg < min_guc) { iz("dur: '%s' sol guc %d < min %d", TOKEN_ADLARI[t->tur], sg, min_guc); break; }
        iz("ikili: '%s' sol guc %d >= min %d, sag tarafi min %d ile oku", TOKEN_ADLARI[t->tur], sg, min_guc, sa);
        ilerle();
        Dugum *d;
        if (t->tur == P_SORU) {
            d = dugum(D_KOSUL, sol->k); d->ik = t->k; d->a = sol; d->b = ifade();
            bekle(P_IKINOKTA, "'?' ifadesinde");
            d->c = ifade_bp(sa);
            d->k = kapsa(sol->k, d->c->k);
        } else {
            Dugum *sag = ifade_bp(sa);
            DugumTur tur = t->tur == P_ESIT ? D_ATAMA : t->tur == P_VEVE ? D_MANTIK_VE :
                           t->tur == P_VEYAVEYA ? D_MANTIK_VEYA : t->tur == P_VIRGUL ? D_VIRGUL :
                           (t->tur >= P_ARTIESIT && t->tur <= P_SAGKAYESIT) ? D_BILESIK : D_IKILI;
            d = dugum(tur, t->k); d->a = sol; d->b = sag; d->ik = t->k;
            static const TokTur bilesik[] = { P_ARTI, P_EKSI, P_YILDIZ, P_BOLU, P_YUZDE, P_VE, P_VEYA, P_SAPKA, P_SOLKAY, P_SAGKAY };
            d->islec = tur == D_BILESIK ? bilesik[t->tur - P_ARTIESIT] : t->tur;   /* a += b: islec + */
            d->k = kapsa(sol->k, sag->k);
        }
        sol = d;
    }
    iz_derinlik--;
    return sol;
}

static Dugum *ifade(void) { return ifade_bp(0); }
static Dugum *atama_ifadesi(void) { return ifade_bp(2); }

/* ---- ilklendiriciler: ifade ya da { ilklendirici, ... } ---- */
static Dugum *ilklendirici(void) {
    if (bak()->tur != P_SOLSUSLU) return atama_ifadesi();
    Token *t = ilerle();
    Dugum *d = dugum(D_BLOK, t->k);
    Dugum **son = &d->a;
    while (bak()->tur != P_SAGSUSLU && bak()->tur != T_SON) {
        Dugum *e = ilklendirici();
        *son = e; son = &e->sonraki;
        if (!kabul(P_VIRGUL)) break;
    }
    bekle(P_SAGSUSLU, "ilklendirici listesinin sonunda");
    return d;
}

/* ---- deyimler (Ders 15.9) ---- */
static Dugum *deyim(void);

/* yerel bildirim: tip bildirici [= ilk] {, bildirici [= ilk]} ; -> D_YEREL listesi */
static Dugum *yerel_bildirim(void) {
    Tip *taban = tip_belirteci();
    if (struct_govdesi) { hata(struct_govdesi->k, "MiniC'de struct'lar yalnizca ust duzeyde tanimlanabilir"); struct_govdesi = NULL; }
    if (kabul(P_NOKTALI)) return NULL;
    Dugum *ilk = NULL, **son = &ilk;
    do {
        Dugum *d = dugum(D_YEREL, bak()->k);
        bool fonk;
        d->tip = bildirici(taban, &d->ad, &d->k, B_DEGISKEN, NULL, &fonk);
        if (kabul(P_ESIT)) d->ilk_deger = ilklendirici();
        *son = d; son = &d->sonraki;
    } while (kabul(P_VIRGUL));
    bekle(P_NOKTALI, "bildirimden sonra");
    return ilk;
}

static Dugum *blok(void) {
    Token *t = ilerle();                        /* '{' */
    Dugum *b = dugum(D_BLOK, t->k);
    Dugum **son = &b->a;
    while (bak()->tur != P_SAGSUSLU && bak()->tur != T_SON) {
        int bas = i;
        Dugum *d = tip_baslar(bak()->tur) ? yerel_bildirim() : deyim();
        senkronize(bas);
        if (d) { *son = d; while (*son) son = &(*son)->sonraki; }
    }
    kapat(P_SAGSUSLU, t->k, "blogun sonunda");
    return b;
}

static Dugum *kosul(const char *ne) {
    char m[64]; snprintf(m, sizeof m, "'%s'den sonra", ne);
    bekle(P_SOLPAR, m);
    Dugum *e = ifade();
    bekle(P_SAGPAR, "kosuldan sonra");
    return e;
}

static Dugum *deyim(void) {
    Token *t = bak();
    Dugum *d;
    switch (t->tur) {
    case P_SOLSUSLU: return blok();
    case P_NOKTALI: ilerle(); return dugum(D_BOS, t->k);
    case K_IF:
        ilerle();
        d = dugum(D_EGER, t->k);
        d->a = kosul("if");
        d->b = deyim();
        if (kabul(K_ELSE)) d->c = deyim();       /* sallanan else: en yakin if'e (Ders 14.8) */
        return d;
    case K_WHILE:
        ilerle();
        d = dugum(D_IKEN, t->k);
        d->a = kosul("while");
        d->b = deyim();
        return d;
    case K_DO:
        ilerle();
        d = dugum(D_YAP, t->k);
        d->b = deyim();
        bekle(K_WHILE, "do govdesinden sonra");
        d->a = kosul("while");
        bekle(P_NOKTALI, "do-while'dan sonra");
        return d;
    case K_FOR: {
        ilerle();
        d = dugum(D_ICIN, t->k);
        bekle(P_SOLPAR, "'for'dan sonra");
        if (tip_baslar(bak()->tur)) {           /* for (int i = 0; ...): bildirim kendi kapsaminda */
            Dugum *b = dugum(D_BLOK, bak()->k);
            b->a = yerel_bildirim();
            d->a = b;
        } else {
            if (bak()->tur != P_NOKTALI) { d->a = dugum(D_IFADE_DEYIMI, bak()->k); d->a->a = ifade(); }
            bekle(P_NOKTALI, "for'un ilk kismindan sonra");
        }
        if (bak()->tur != P_NOKTALI) d->b = ifade();
        bekle(P_NOKTALI, "for kosulundan sonra");
        if (bak()->tur != P_SAGPAR) d->c = ifade();
        bekle(P_SAGPAR, "for basligindan sonra");
        d->d = deyim();
        return d;
    }
    case K_RETURN:
        ilerle();
        d = dugum(D_DON, t->k);
        if (bak()->tur != P_NOKTALI) d->a = ifade();
        bekle(P_NOKTALI, "return'den sonra");
        return d;
    case K_BREAK: case K_CONTINUE:
        ilerle();
        d = dugum(t->tur == K_BREAK ? D_KIR : D_DEVAM, t->k);
        bekle(P_NOKTALI, t->tur == K_BREAK ? "break'ten sonra" : "continue'dan sonra");
        return d;
    case K_SWITCH:
        ilerle();
        d = dugum(D_SECIM, t->k);
        d->a = kosul("switch");
        d->b = deyim();
        return d;
    case K_CASE:
        ilerle();
        d = dugum(D_DURUM, t->k);
        d->a = ifade_bp(3);
        bekle(P_IKINOKTA, "case degerinden sonra");
        return d;
    case K_DEFAULT:
        ilerle();
        d = dugum(D_VARSAYILAN, t->k);
        bekle(P_IKINOKTA, "default'tan sonra");
        return d;
    case K_STATIC:
        sozdizim_hatasi(t->k, "MiniC'de yerel static degisken yok");
        ilerle();
        return NULL;
    case K_ELSE:
        sozdizim_hatasi(t->k, "'else' bir 'if' olmadan geldi");
        ilerle();
        return NULL;
    default:
        d = dugum(D_IFADE_DEYIMI, t->k);
        d->a = ifade();
        bekle(P_NOKTALI, "ifadeden sonra");
        return d;
    }
}

/* ---- ust duzey ---- */
static Dugum *dis_bildirim(void) {
    struct_govdesi = NULL;
    kabul(K_STATIC);                            /* tek dosyali MiniC'de static'in etkisi yok */
    Tip *taban = tip_belirteci();
    Dugum *govde_tanimi = struct_govdesi;
    if (kabul(P_NOKTALI)) return govde_tanimi;  /* struct P { ... }; */
    Dugum *ilk = govde_tanimi, **son = govde_tanimi ? &govde_tanimi->sonraki : &ilk;
    do {
        Konum k; char *ad; Param *paramlar = NULL; bool fonk;
        Tip *t = bildirici(taban, &ad, &k, B_UST, &paramlar, &fonk);
        Dugum *d;
        if (fonk) {
            d = dugum(D_FONKSIYON, k);
            d->ad = ad; d->tip = t; d->paramlar = paramlar;
            if (bak()->tur == P_SOLSUSLU) { d->a = blok(); *son = d; return ilk; }
        } else {
            d = dugum(D_GLOBAL, k);
            d->ad = ad; d->tip = t;
            if (kabul(P_ESIT)) d->ilk_deger = ilklendirici();
        }
        *son = d; son = &d->sonraki;
    } while (kabul(P_VIRGUL));
    bekle(P_NOKTALI, "bildirimden sonra");
    return ilk;
}

Dugum *ayristir(Token *t, int n) {
    (void)n;
    tk = t; i = 0;
    Dugum *ilk = NULL, **son = &ilk;
    while (bak()->tur != T_SON) {
        int bas = i;
        Dugum *d = dis_bildirim();
        senkronize(bas);
        if (d) { *son = d; while (*son) son = &(*son)->sonraki; }
    }
    return ilk;
}
```

</details>

<details>
<summary>sema.cpp</summary>

```cpp
/* sema.cpp: MiniC'nin semantik analizi. Adlari bildirimlerine baglar, her ifadenin tipini bulur,
   ortuk donusumleri agaca dugum olarak ekler ve her degiskene bir adres verir. */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "minic.h"

bool iz_adlar, iz_yerlesim;
Sembol *fonksiyonlar[1024];
int fonksiyon_sayisi;
Sembol *ana_fonksiyon;

/* ---- sembol tablosu: kiyim tablosu + kapsam yigini (Ders 8.16) ---- */
enum { KOVA = 211, AZAMI_DERINLIK = 64 };
static Sembol *kovalar[KOVA];
static Sembol *kapsamlar[AZAMI_DERINLIK];      /* her kapsamda bildirilen semboller */
static int derinlik;

static unsigned kiyim(const char *s) { unsigned h = 2166136261u; while (*s) h = (h ^ (unsigned char)*s++) * 16777619u; return h % KOVA; }

static Sembol *ara(const char *ad) {            /* en icteki bildirim: ayni adlilarin en yenisi kovanin basinda */
    for (Sembol *s = kovalar[kiyim(ad)]; s; s = s->kova_sonraki)
        if (!strcmp(s->ad, ad)) return s;
    return NULL;
}

static void kapsam_ac(void) { kapsamlar[++derinlik] = NULL; }

static void kapsam_kapat(void) {               /* bu kapsamin sembollerini kovalardan cikar */
    for (Sembol *s = kapsamlar[derinlik]; s; s = s->kapsam_sonraki) {
        Sembol **p = &kovalar[kiyim(s->ad)];
        while (*p != s) p = &(*p)->kova_sonraki;
        *p = s->kova_sonraki;
    }
    derinlik--;
}

static Sembol *bildir(const char *ad, SembolTur tur, Tip *tip, Konum k) {
    Sembol *onceki = ara(ad);
    if (onceki && onceki->derinlik == derinlik) {
        hata(k, "'%s' ayni kapsamda yeniden bildiriliyor", ad);
        not_(onceki->k, "onceki bildirim burada");
    }
    Sembol *s = yeni<Sembol>();
    s->ad = (char *)ad; s->tur = tur; s->tip = tip; s->k = k; s->derinlik = derinlik;
    s->golgeledigi = onceki;
    unsigned h = kiyim(ad);
    s->kova_sonraki = kovalar[h]; kovalar[h] = s;
    s->kapsam_sonraki = kapsamlar[derinlik]; kapsamlar[derinlik] = s;
    return s;
}

/* ---- analiz durumu ---- */
static Sembol *gecerli_fonk;
static int cerceve;                             /* gecerli fonksiyonun cercevesinde bir sonraki bos ofset */
static int cerceve_azami;
static int dongu_derinligi, secim_derinligi;
typedef struct { int64_t degerler[512]; int n; bool varsayilan; Tip *tip; } Secim;
static Secim *gecerli_secim;

static int hizala(int x, int h) { return (x + h - 1) / h * h; }

static int yerel_ayir(Tip *t) {
    cerceve = hizala(cerceve, t->hiza);
    int o = cerceve;
    cerceve += t->boyut;
    if (cerceve > cerceve_azami) cerceve_azami = cerceve;
    return o;
}

static Tip *tip_boyutlarini_guncelle(Tip *t) {  /* struct'in boyutu sonradan hesaplandiysa dizi boyutlarini tazele */
    if (t->tur != TP_DIZI) return t;
    return dizi(tip_boyutlarini_guncelle(t->taban), t->uzunluk);
}

/* ---- struct yerlesimi (Ders 15.17, Ders 4.26) ---- */
static void struct_yerlesim(Tip *st, Konum k) {
    int ofset = 0, hiza = 1;
    for (Uye *u = st->uyeler; u; u = u->sonraki) {
        for (Uye *v = st->uyeler; v != u; v = v->sonraki)
            if (!strcmp(v->ad, u->ad)) hata(u->k, "'%s' uyesi iki kez bildirildi", u->ad);
        Tip *t = u->tip;
        while (t->tur == TP_DIZI) t = t->taban;
        if (u->tip->tur == TP_VOID || (t->tur == TP_STRUCT && !t->tam) || (t == st)) {
            hata(u->k, "'%s' uyesinin tipi '%s' tamamlanmamis", u->ad, tip_metni(u->tip));
            u->tip = tip_int;
        }
        if (u->tip->tur == TP_DIZI && u->tip->uzunluk < 0) { hata(u->k, "uye dizinin boyutu belirtilmeli"); u->tip = dizi(u->tip->taban, 1); }
        u->tip = tip_boyutlarini_guncelle(u->tip);
        ofset = hizala(ofset, u->tip->hiza);
        u->ofset = ofset;
        ofset += u->tip->boyut;
        if (u->tip->hiza > hiza) hiza = u->tip->hiza;
    }
    st->hiza = hiza;
    st->boyut = hizala(ofset, hiza);
    if (st->boyut == 0) hata(k, "bos struct MiniC'de yok");
    if (iz_yerlesim) {
        printf("struct %s: boyut %d, hiza %d\n", st->ad, st->boyut, st->hiza);
        int son = 0;
        for (Uye *u = st->uyeler; u; u = u->sonraki) {
            if (u->ofset > son) printf("  %4d  (%d bayt dolgu)\n", son, u->ofset - son);
            printf("  %4d  %-10s %-12s %d bayt\n", u->ofset, u->ad, tip_metni(u->tip), u->tip->boyut);
            son = u->ofset + u->tip->boyut;
        }
        if (st->boyut > son) printf("  %4d  (%d bayt dolgu)\n", son, st->boyut - son);
    }
}

/* ---- yardimcilar ---- */
static Dugum *yeni(DugumTur tur, Konum k, Tip *t, Dugum *a) {
    Dugum *d = dugum(tur, k);
    d->tip = t; d->a = a;
    return d;
}

static Dugum *sayi(int64_t v, Tip *t, Konum k) {
    Dugum *d = dugum(D_SAYI, k);
    d->deger = v; d->tip = t;
    return d;
}

static Dugum *donusum(Dugum *e, Tip *hedef) {   /* e'yi hedef tipe cevir: gerekmiyorsa dugum ekleme */
    if (ayni_tip(e->tip, hedef)) return e;
    if (e->tur == D_SAYI && tamsayi_mi(hedef)) { /* sabitleri hemen katla */
        Dugum *d = sayi(donustur(e->deger, hedef), hedef, e->k);
        return d;
    }
    return yeni(D_DONUSUM, e->k, hedef, e);
}

static bool sifir_sabiti(Dugum *e) { return e->tur == D_SAYI && e->deger == 0 && tamsayi_mi(e->tip); }
static bool lvalue_mi(Dugum *e) { return e->tur == D_AD || e->tur == D_ICERIK || e->tur == D_UYE || e->tur == D_DIZGI; }

/* Ders 3.5: tamsayi yukseltme. char -> int. */
static Dugum *yukselt(Dugum *e) { return e->tip->tur == TP_CHAR ? donusum(e, tip_int) : e; }

/* Ders 3.6: olagan aritmetik donusumler, MiniC'nin uc tipi icin:
   biri long ise long; degilse biri unsigned ise unsigned; degilse int. */
static Tip *ortak_tip(Tip *a, Tip *b) {
    if (a->tur == TP_LONG || b->tur == TP_LONG) return tip_long;
    if (a->tur == TP_UNSIGNED || b->tur == TP_UNSIGNED) return tip_unsigned;
    return tip_int;
}

/* ---- ifadeler ---- */
static Dugum *ifade(Dugum *d);                   /* tipi bulur; lvalue'lari oldugu gibi birakir */
static Dugum *deger(Dugum *d);                   /* ifade + lvalue'dan degere donusum */

/* ---- lvalue'dan degere ---- */
/* lvalue -> deger: skalerler yuklenir, diziler ilk elemanin adresine "curur", struct'lar adres olarak kalir */
static Dugum *degere(Dugum *e) {
    if (!lvalue_mi(e)) return e;
    if (e->tip->tur == TP_DIZI) return yeni(D_CURUME, e->k, isaretci(e->tip->taban), e);
    if (e->tip->tur == TP_STRUCT) return e;
    return yeni(D_YUKLE, e->k, e->tip, e);
}

static Dugum *deger(Dugum *d) { return degere(ifade(d)); }

static Dugum *skaler_deger(Dugum *d, const char *baglam) {
    Dugum *e = deger(d);
    if (!skaler_mi(e->tip)) { hata(e->k, "%s skaler bir tip olmali, '%s' degil", baglam, tip_metni(e->tip)); e->tip = tip_hata; }
    return e;
}

/* ---- atama donusumleri ---- */
/* Atama, arguman ve donus degerlerindeki donusum kurallari. */
static Dugum *atama_donusumu(Dugum *e, Tip *hedef, const char *baglam) {
    Tip *k = e->tip;
    if (k == tip_hata || hedef == tip_hata) return e;     /* hata zaten raporlandi */
    if (tamsayi_mi(hedef) && tamsayi_mi(k)) return donusum(e, hedef);
    if (hedef->tur == TP_ISARETCI && k->tur == TP_ISARETCI) {
        if (!ayni_tip(hedef, k) && hedef->taban->tur != TP_VOID && k->taban->tur != TP_VOID)
            hata(e->k, "%s: '%s' tipinden '%s' tipine uyumsuz isaretci donusumu", baglam, tip_metni(k), tip_metni(hedef));
        return donusum(e, hedef);
    }
    if (hedef->tur == TP_ISARETCI && sifir_sabiti(e)) return sayi(0, hedef, e->k);   /* NULL */
    if (hedef->tur == TP_STRUCT && ayni_tip(hedef, k)) return e;
    if (hedef->tur == TP_ISARETCI && tamsayi_mi(k))
        hata(e->k, "%s: tamsayidan isaretciye ('%s' -> '%s') ortuk donusum yok; bir cast kullan", baglam, tip_metni(k), tip_metni(hedef));
    else if (tamsayi_mi(hedef) && k->tur == TP_ISARETCI)
        hata(e->k, "%s: isaretciden tamsayiya ('%s' -> '%s') ortuk donusum yok; bir cast kullan", baglam, tip_metni(k), tip_metni(hedef));
    else
        hata(e->k, "%s: '%s' tipi '%s' tipine donusturulemez", baglam, tip_metni(k), tip_metni(hedef));
    return e;
}

static int64_t sabit_deger(Dugum *e, bool *ok);

/* ---- ad izi ---- */
static void ad_izi(Dugum *d, Sembol *s) {
    if (!iz_adlar) return;
    const char *tur = s->tur == SM_YERLESIK ? "yerlesik" : s->tur == SM_FONKSIYON ? "fonksiyon" : s->derinlik == 0 ? "global" : "yerel";
    printf("%d:%d '%s' -> ", d->k.satir, d->k.sutun, d->ad);
    if (s->tur == SM_YERLESIK) printf("%s\n", tur);
    else printf("%d:%d'deki bildirim (%s, kapsam derinligi %d)\n", s->k.satir, s->k.sutun, tur, s->derinlik);
}

/* ---- isaretci aritmetigi ---- */
/* p + n: n'yi eleman boyuyla carp (Ders 4.x'teki isaretci aritmetigi derleyicinin isi) */
static Dugum *olcekle(Dugum *n, Tip *isaretci_tipi, Konum k) {
    int boy = isaretci_tipi->taban->boyut;
    if (isaretci_tipi->taban->tur == TP_VOID || (isaretci_tipi->taban->tur == TP_STRUCT && !isaretci_tipi->taban->tam))
        hata(k, "'%s' uzerinde isaretci aritmetigi yapilamaz", tip_metni(isaretci_tipi));
    n = donusum(n, tip_long);
    if (boy == 1) return n;
    if (n->tur == D_SAYI) return sayi(n->deger * boy, tip_long, n->k);
    Dugum *m = dugum(D_IKILI, n->k);
    m->islec = P_YILDIZ; m->a = n; m->b = sayi(boy, tip_long, n->k); m->tip = tip_long;
    return m;
}

/* ---- ikili islecler ---- */
static Dugum *ikili(Dugum *d) {
    Dugum *a = deger(d->a), *b = deger(d->b);
    TokTur op = d->islec;
    Tip *ta = a->tip, *tb = b->tip;
    d->a = a; d->b = b;
    if (ta == tip_hata || tb == tip_hata) { d->tip = tip_hata; return d; }
    if (op == P_ARTI || op == P_EKSI) {
        if (ta->tur == TP_ISARETCI && tamsayi_mi(tb)) { d->b = olcekle(b, ta, d->k); d->tip = ta; return d; }
        if (op == P_ARTI && tamsayi_mi(ta) && tb->tur == TP_ISARETCI) { d->a = b; d->b = olcekle(a, tb, d->k); d->tip = tb; return d; }
        if (op == P_EKSI && ta->tur == TP_ISARETCI && tb->tur == TP_ISARETCI) {   /* p - q: eleman sayisi */
            if (!ayni_tip(ta, tb)) hata_aralikli(d->ik, a->k, b->k, "farkli tipteki isaretciler cikarilamaz ('%s' ve '%s')", tip_metni(ta), tip_metni(tb));
            d->tip = tip_long;
            int boy = ta->taban->boyut;
            if (boy == 1) return d;
            Dugum *bol = dugum(D_IKILI, d->k);
            bol->islec = P_BOLU; bol->a = d; bol->b = sayi(boy, tip_long, d->k); bol->tip = tip_long;
            return bol;
        }
    }
    bool karsilastirma = op == P_ESITESIT || op == P_ESITDEGIL || op == P_KUCUK || op == P_BUYUK || op == P_KE || op == P_BE;
    if (karsilastirma && (ta->tur == TP_ISARETCI || tb->tur == TP_ISARETCI)) {
        if (ta->tur == TP_ISARETCI && sifir_sabiti(b)) d->b = sayi(0, ta, b->k);
        else if (tb->tur == TP_ISARETCI && sifir_sabiti(a)) d->a = sayi(0, tb, a->k);
        else if (ta->tur != TP_ISARETCI || tb->tur != TP_ISARETCI)
            hata_aralikli(d->ik, a->k, b->k, "isaretci ile tamsayi karsilastirilamaz ('%s' ve '%s')", tip_metni(ta), tip_metni(tb));
        else if (!ayni_tip(ta, tb) && ta->taban->tur != TP_VOID && tb->taban->tur != TP_VOID)
            hata_aralikli(d->ik, a->k, b->k, "farkli tipteki isaretciler karsilastiriliyor ('%s' ve '%s')", tip_metni(ta), tip_metni(tb));
        d->tip = tip_int;
        return d;
    }
    if (!tamsayi_mi(ta) || !tamsayi_mi(tb)) {
        hata_aralikli(d->ik, a->k, b->k, "'%s' islecinin islenenleri gecersiz ('%s' ve '%s')", TOKEN_ADLARI[op], tip_metni(ta), tip_metni(tb));
        d->tip = tip_hata;
        return d;
    }
    if (op == P_SOLKAY || op == P_SAGKAY) {       /* kaydirmada sonuc, yukseltilmis sol islenenin tipi */
        d->a = yukselt(a); d->b = yukselt(b);
        d->tip = d->a->tip;
    } else {
        Tip *t = ortak_tip(ta, tb);
        if (karsilastirma && isaretli_mi(ta) != isaretli_mi(tb) && t->tur == TP_UNSIGNED &&
            !(a->tur == D_SAYI && a->deger >= 0) && !(b->tur == D_SAYI && b->deger >= 0))
            uyari(d->k, "isaretli ve isaretsiz tamsayilar karsilastiriliyor ('%s' ve '%s'); isaretli taraf unsigned'a donusur",
                  tip_metni(ta), tip_metni(tb));
        d->a = donusum(a, t); d->b = donusum(b, t);
        d->tip = karsilastirma ? tip_int : t;
    }
    /* iki taraf da sabitse katla */
    if (d->a->tur == D_SAYI && d->b->tur == D_SAYI) {
        bool sb;
        int64_t v = aritmetik(op, d->a->deger, d->b->deger, d->a->tip, &sb);
        if (sb) { uyari(d->k, "sifira bolme"); return d; }
        return sayi(v, d->tip, d->k);
    }
    return d;
}

/* ---- cagrilar ---- */
static Dugum *cagrilar[4096];
static int cagri_n;

static Dugum *cagri(Dugum *d) {
    Sembol *s = ara(d->ad);
    if (!s) { hata(d->k, "'%s' fonksiyonu bildirilmeden cagrildi", d->ad); d->tip = tip_int; return d; }
    ad_izi(d, s);
    if (s->tur == SM_DEGISKEN) { hata(d->k, "'%s' bir fonksiyon degil", d->ad); d->tip = tip_int; return d; }
    d->sembol = s;
    if (s->tur == SM_FONKSIYON && cagri_n < 4096) cagrilar[cagri_n++] = d;
    Tip *ft = s->tip;
    d->tip = ft->taban;
    int n = 0;
    Param *p = ft->paramlar;
    for (Dugum **a = &d->b; *a; a = &(*a)->sonraki, n++) {
        Dugum *son = (*a)->sonraki;
        Dugum *e = deger(*a);
        char baglam[96];
        snprintf(baglam, sizeof baglam, "'%s' cagrisinin %d. argumani", d->ad, n + 1);
        if (p) {
            int once = hata_sayisi;
            e = atama_donusumu(e, p->tip, baglam);
            if (hata_sayisi > once && s->tur == SM_FONKSIYON && p->ad) not_(p->k, "'%s' parametresine aktariliyor", p->ad);
            p = p->sonraki;
        }
        else if (ft->degisken_arg) {               /* ... : varsayilan arguman yukseltmeleri */
            if (e->tip->tur == TP_STRUCT) hata(e->k, "%s: struct degisken argumanli bir fonksiyona verilemez", baglam);
            e = yukselt(e);
        }
        e->sonraki = son;
        *a = e;
    }
    if (n < ft->param_sayisi || (n > ft->param_sayisi && !ft->degisken_arg)) {
        hata(d->k, "'%s' %d arguman bekliyor, %d verildi", d->ad, ft->param_sayisi, n);
        if (s->tur == SM_FONKSIYON) not_(s->k, "'%s' burada bildirildi", d->ad);
    }
    if (d->tip->tur == TP_STRUCT) d->gecici = yerel_ayir(d->tip);   /* donen struct'in yeri cagiranin cercevesinde */
    return d;
}

/* ---- ifade analizi ---- */
static Dugum *ifade(Dugum *d) {
    switch (d->tur) {
    case D_SAYI: return d;
    case D_DIZGI: {
        d->tip = dizi(tip_char, d->uzunluk + 1);
        d->deger = veri_ayir(d->uzunluk + 1, 1);
        memcpy(bellek + d->deger, d->metin, d->uzunluk);
        return d;
    }
    case D_AD: {
        Sembol *s = ara(d->ad);
        if (!s) {
            hata(d->k, "'%s' bildirilmeden kullanildi", d->ad);
            /* ayni ad icin yeni hata uretmemek icin onu int olarak bildir (clang da benzerini yapar) */
            s = bildir(d->ad, SM_DEGISKEN, tip_int, d->k);
        }
        ad_izi(d, s);
        if (s->tur != SM_DEGISKEN) { hata(d->k, "'%s' bir fonksiyon; MiniC'de fonksiyonlar yalnizca cagrilabilir", d->ad); return sayi(0, tip_int, d->k); }
        d->sembol = s; d->tip = s->tip;
        return d;
    }
    case D_IKILI: return ikili(d);
    case D_TEKLI: {
        Dugum *a = deger(d->a);
        if (d->islec == P_UNLEM) {
            if (!skaler_mi(a->tip) && a->tip != tip_hata) hata(d->k, "'!' skaler bir islenen ister, '%s' verildi", tip_metni(a->tip));
            d->a = a; d->tip = tip_int;
            if (a->tur == D_SAYI) return sayi(!a->deger, tip_int, d->k);
            return d;
        }
        if (a->tip == tip_hata) { d->tip = tip_hata; return d; }
        if (!tamsayi_mi(a->tip)) { hata(d->k, "'%s' tamsayi bir islenen ister, '%s' verildi", TOKEN_ADLARI[d->islec], tip_metni(a->tip)); d->tip = tip_hata; return d; }
        a = yukselt(a);
        if (d->islec == P_ARTI) return a;
        d->a = a; d->tip = a->tip;
        if (a->tur == D_SAYI) {
            int64_t v = d->islec == P_EKSI ? -(uint64_t)a->deger : ~a->deger;
            return sayi(donustur(v, a->tip), a->tip, d->k);
        }
        return d;
    }
    case D_ADRES: {
        Dugum *a = ifade(d->a);
        if (!lvalue_mi(a)) { hata(d->k, "'&' yalnizca bir lvalue'ya uygulanabilir"); d->tip = isaretci(a->tip); d->a = a; return d; }
        d->a = a; d->tip = isaretci(a->tip);
        return d;
    }
    case D_ICERIK: {
        Dugum *a = deger(d->a);
        d->a = a;
        if (a->tip->tur != TP_ISARETCI) { hata(d->k, "'*' bir isaretci ister, '%s' verildi", tip_metni(a->tip)); d->tip = tip_int; return d; }
        if (a->tip->taban->tur == TP_VOID) { hata(d->k, "'void *' izlenemez"); d->tip = tip_int; return d; }
        d->tip = a->tip->taban;
        return d;
    }
    case D_INDIS: {                               /* a[i] == *(a + i) */
        Dugum *top = dugum(D_IKILI, d->k);
        top->islec = P_ARTI; top->a = d->a; top->b = d->b;
        Dugum *ic = dugum(D_ICERIK, d->k);
        ic->a = top;
        return ifade(ic);
    }
    case D_OK: {                                  /* p->x == (*p).x */
        Dugum *ic = dugum(D_ICERIK, d->a->k);
        ic->a = d->a;
        d->tur = D_UYE; d->a = ic;
        return ifade(d);
    }
    case D_UYE: {
        Dugum *a = ifade(d->a);
        d->a = a;
        if (a->tip->tur != TP_STRUCT) { hata(d->k, "'.%s' bir struct ister, '%s' verildi", d->ad, tip_metni(a->tip)); d->tip = tip_int; return d; }
        if (!a->tip->tam) { hata(d->k, "'%s' tamamlanmamis bir tip", tip_metni(a->tip)); d->tip = tip_int; return d; }
        for (Uye *u = a->tip->uyeler; u; u = u->sonraki)
            if (!strcmp(u->ad, d->ad)) { d->uye = u; d->tip = u->tip; return d; }
        hata(d->k, "'%s' icinde '%s' adli uye yok", tip_metni(a->tip), d->ad);
        d->tip = tip_int;
        return d;
    }
    case D_ATAMA: {
        Dugum *a = ifade(d->a);
        Dugum *b = deger(d->b);
        d->a = a; d->b = b; d->tip = a->tip;
        Konum bos = {};
        if (!lvalue_mi(a) || a->tur == D_DIZGI) { hata_aralikli(d->ik, a->k, bos, "atamanin sol tarafi degistirilebilir bir lvalue degil"); return d; }
        if (a->tip->tur == TP_DIZI) { hata_aralikli(d->ik, a->k, bos, "bir diziye ('%s') atama yapilamaz", tip_metni(a->tip)); return d; }
        d->b = atama_donusumu(b, a->tip, "atama");
        return d;
    }
    case D_BILESIK: {                             /* a op= b */
        Dugum *a = ifade(d->a);
        Dugum *b = deger(d->b);
        d->a = a; d->tip = a->tip;
        if (!lvalue_mi(a) || a->tip->tur == TP_DIZI) { hata(a->k, "bilesik atamanin sol tarafi degistirilebilir bir lvalue degil"); return d; }
        if (a->tip->tur == TP_ISARETCI && (d->islec == P_ARTI || d->islec == P_EKSI) && tamsayi_mi(b->tip)) {
            d->b = olcekle(b, a->tip, d->k);
            d->islem_tipi = a->tip;
            return d;
        }
        if (!tamsayi_mi(a->tip) || !tamsayi_mi(b->tip)) {
            hata_aralikli(d->ik, a->k, b->k, "'%s=' islecinin islenenleri gecersiz ('%s' ve '%s')", TOKEN_ADLARI[d->islec], tip_metni(a->tip), tip_metni(b->tip));
            return d;
        }
        Tip *t = (d->islec == P_SOLKAY || d->islec == P_SAGKAY) ? (a->tip->tur == TP_CHAR ? tip_int : a->tip) : ortak_tip(a->tip, b->tip);
        d->islem_tipi = t;
        d->b = (d->islec == P_SOLKAY || d->islec == P_SAGKAY) ? yukselt(b) : donusum(b, t);
        return d;
    }
    case D_ONEK: case D_SONEK: {
        Dugum *a = ifade(d->a);
        d->a = a; d->tip = a->tip;
        if (!lvalue_mi(a) || !skaler_mi(a->tip)) { hata(d->k, "'%s' degistirilebilir skaler bir lvalue ister", TOKEN_ADLARI[d->islec]); return d; }
        d->islem_tipi = a->tip;
        if (a->tip->tur == TP_ISARETCI) olcekle(sayi(1, tip_int, d->k), a->tip, d->k);   /* void * denetimi */
        return d;
    }
    case D_MANTIK_VE: case D_MANTIK_VEYA:
        d->a = skaler_deger(d->a, d->tur == D_MANTIK_VE ? "'&&' islenenleri" : "'||' islenenleri");
        d->b = skaler_deger(d->b, d->tur == D_MANTIK_VE ? "'&&' islenenleri" : "'||' islenenleri");
        d->tip = tip_int;
        return d;
    case D_KOSUL: {
        d->a = skaler_deger(d->a, "'?:' kosulu");
        Dugum *b = deger(d->b), *c = deger(d->c);
        if (tamsayi_mi(b->tip) && tamsayi_mi(c->tip)) {
            Tip *t = ortak_tip(b->tip, c->tip);
            d->b = donusum(b, t); d->c = donusum(c, t); d->tip = t;
        } else if (b->tip->tur == TP_ISARETCI && sifir_sabiti(c)) { d->b = b; d->c = sayi(0, b->tip, c->k); d->tip = b->tip; }
        else if (c->tip->tur == TP_ISARETCI && sifir_sabiti(b)) { d->c = c; d->b = sayi(0, c->tip, b->k); d->tip = c->tip; }
        else if (ayni_tip(b->tip, c->tip)) { d->b = b; d->c = c; d->tip = b->tip; }
        else { hata(d->k, "'?:' dallarinin tipleri uyusmuyor ('%s' ve '%s')", tip_metni(b->tip), tip_metni(c->tip)); d->b = b; d->c = c; d->tip = b->tip; }
        return d;
    }
    case D_CAGRI: return cagri(d);
    case D_SIZEOF_TIP: case D_SIZEOF_IFADE: {
        Tip *t;
        if (d->tur == D_SIZEOF_TIP) t = d->tip;
        else { Dugum *a = ifade(d->a); t = a->tip; }  /* sizeof'un islenenine curume uygulanmaz */
        if (t->tur == TP_VOID || t->tur == TP_FONK || (t->tur == TP_STRUCT && !t->tam) || (t->tur == TP_DIZI && t->uzunluk < 0))
            hata(d->k, "tamamlanmamis '%s' tipine sizeof uygulanamaz", tip_metni(t));
        return sayi(t->boyut, tip_long, d->k);
    }
    case D_CAST: {
        Dugum *a = deger(d->a);
        Tip *h = d->tip;
        if (h->tur == TP_VOID) return yeni(D_DONUSUM, d->k, tip_void, a);   /* (void)x; */
        if (!skaler_mi(h) || !skaler_mi(a->tip)) {
            hata(d->k, "'%s' tipinden '%s' tipine cast yapilamaz", tip_metni(a->tip), tip_metni(h));
            return a;
        }
        Dugum *r = donusum(a, h);
        if (r->tur == D_SAYI) r->k = d->k;
        return r;
    }
    case D_VIRGUL:
        d->a = deger(d->a); d->b = deger(d->b); d->tip = d->b->tip;
        return d;
    default:
        hata(d->k, "beklenmeyen ifade dugumu %s", DUGUM_ADLARI[d->tur]);
        d->tip = tip_int;
        return d;
    }
}

/* ---- sabit ifadeler: case etiketleri ve global ilklendiriciler ---- */
static int64_t sabit_deger(Dugum *e, bool *ok) {
    if (e->tur == D_SAYI) return e->deger;
    if (e->tur == D_DONUSUM && tamsayi_mi(e->tip)) return donustur(sabit_deger(e->a, ok), e->tip);
    *ok = false;
    return 0;
}

/* ---- ilklendiriciler ---- */
/* { 1, 2, 3 } listesini, nesnenin icindeki (ofset, tip, ifade) atamalarina acar. Hedef: D_AD (deger alani = ofset). */
static void ilklendir(Sembol *s, Tip *t, int ofset, Dugum *ilk, Dugum ***son, bool global);

static void skaler_ilklendir(Sembol *s, Tip *t, int ofset, Dugum *e, Dugum ***son, bool global) {
    if (e->tur == D_BLOK) {                       /* int x = { 5 }; */
        if (!e->a) { hata(e->k, "bos skaler ilklendirici"); return; }
        if (e->a->sonraki) uyari(e->a->sonraki->k, "skaler ilklendiricide fazla oge");
        e = e->a;
    }
    Dugum *v = atama_donusumu(deger(e), t, "ilklendirme");
    if (global) {
        bool ok = true;
        int64_t x = sabit_deger(v, &ok);
        if (v->tur == D_CURUME && v->a->tur == D_DIZGI) x = v->a->deger, ok = true;   /* char *p = "abc"; */
        if (!ok) { hata(e->k, "global degiskenin ilk degeri bir sabit olmali"); return; }
        bellek_yaz(s->ofset + ofset, t, x);
        return;
    }
    Dugum *hedef = dugum(D_AD, e->k);
    hedef->ad = s->ad; hedef->sembol = s; hedef->tip = t; hedef->deger = ofset;
    Dugum *at = dugum(D_ATAMA, e->k);
    at->a = hedef; at->b = v; at->tip = t;
    **son = at; *son = &at->sonraki;
}

static void ilklendir(Sembol *s, Tip *t, int ofset, Dugum *ilk, Dugum ***son, bool global) {
    if (t->tur == TP_DIZI) {
        if (t->taban->tur == TP_CHAR && (ilk->tur == D_DIZGI || (ilk->tur == D_BLOK && ilk->a && ilk->a->tur == D_DIZGI && !ilk->a->sonraki))) {
            Dugum *dz = ilk->tur == D_DIZGI ? ilk : ilk->a;   /* char s[] = "abc"; */
            if (dz->uzunluk > t->uzunluk) uyari(dz->k, "dizgi diziye sigmiyor (%d > %d)", dz->uzunluk, t->uzunluk);
            for (int j = 0; j < t->uzunluk && j <= dz->uzunluk; j++) {
                int c = j < dz->uzunluk ? (signed char)dz->metin[j] : 0;
                if (c == 0 && !global) continue;      /* sifirlar zaten yazildi */
                skaler_ilklendir(s, tip_char, ofset + j, sayi(c, tip_int, dz->k), son, global);
            }
            return;
        }
        if (ilk->tur != D_BLOK) { hata(ilk->k, "dizi bir { ... } listesiyle ilklendirilmeli"); return; }
        int j = 0;
        for (Dugum *e = ilk->a; e; e = e->sonraki, j++) {
            if (j >= t->uzunluk) { uyari(e->k, "dizi ilklendiricisinde fazla oge"); break; }
            ilklendir(s, t->taban, ofset + j * t->taban->boyut, e, son, global);
        }
        return;
    }
    if (t->tur == TP_STRUCT) {
        if (ilk->tur != D_BLOK) {                 /* struct P q = p; */
            if (global) { hata(ilk->k, "global struct bir { ... } listesiyle ilklendirilmeli"); return; }
            skaler_ilklendir(s, t, ofset, ilk, son, global);
            return;
        }
        Uye *u = t->uyeler;
        for (Dugum *e = ilk->a; e; e = e->sonraki, u = u->sonraki) {
            if (!u) { uyari(e->k, "struct ilklendiricisinde fazla oge"); break; }
            ilklendir(s, u->tip, ofset + u->ofset, e, son, global);
        }
        return;
    }
    skaler_ilklendir(s, t, ofset, ilk, son, global);
}

static Tip *boyutu_tamamla(Tip *t, Dugum *ilk) {  /* int a[] = {1,2,3}; char s[] = "abc"; */
    if (t->tur != TP_DIZI || t->uzunluk >= 0 || !ilk) return t;
    int n = 0;
    if (ilk->tur == D_DIZGI) n = ilk->uzunluk + 1;
    else if (ilk->tur == D_BLOK && ilk->a && ilk->a->tur == D_DIZGI && t->taban->tur == TP_CHAR) n = ilk->a->uzunluk + 1;
    else if (ilk->tur == D_BLOK) for (Dugum *e = ilk->a; e; e = e->sonraki) n++;
    return dizi(t->taban, n);
}

static bool nesne_tipi_tamam(Tip *t, Konum k, const char *ad) {
    Tip *e = t;
    while (e->tur == TP_DIZI) {
        if (e->uzunluk < 0) { hata(k, "'%s' dizisinin boyutu bilinmiyor", ad); return false; }
        e = e->taban;
    }
    if (e->tur == TP_VOID) { hata(k, "'%s' void tipinde olamaz", ad); return false; }
    if (e->tur == TP_STRUCT && !e->tam) { hata(k, "'%s' tamamlanmamis '%s' tipinde", ad, tip_metni(e)); return false; }
    return true;
}


/* ---- deyimler ---- */
static void deyim(Dugum *d);

static void yerel(Dugum *d) {
    d->tip = boyutu_tamamla(tip_boyutlarini_guncelle(d->tip), d->ilk_deger);
    bool tamam = nesne_tipi_tamam(d->tip, d->k, d->ad);
    Sembol *s = bildir(d->ad, SM_DEGISKEN, d->tip, d->k);
    s->yerel = true;
    s->ofset = tamam ? yerel_ayir(d->tip) : 0;
    d->sembol = s;
    if (!d->ilk_deger || !tamam) return;
    /* ilklendiriciyi atamalara ac; bir liste ise once nesne sifirlanir (D_YEREL'in kendisi yapar) */
    Dugum *ilk = NULL, **son = &ilk;
    bool liste = d->ilk_deger->tur == D_BLOK || (d->tip->tur == TP_DIZI && d->ilk_deger->tur == D_DIZGI);
    ilklendir(s, d->tip, 0, d->ilk_deger, &son, false);
    if (liste) { Dugum *b = dugum(D_BLOK, d->ilk_deger->k); b->a = ilk; d->ilk_deger = b; }
    else d->ilk_deger = ilk;
}

static void blok(Dugum *b, bool yeni_kapsam) {
    if (yeni_kapsam) kapsam_ac();
    for (Dugum *d = b->a; d; d = d->sonraki) deyim(d);
    if (yeni_kapsam) kapsam_kapat();
}

static void deyim(Dugum *d) {
    switch (d->tur) {
    case D_BLOK: blok(d, true); break;
    case D_YEREL: yerel(d); break;
    case D_BOS: break;
    case D_IFADE_DEYIMI: d->a = deger(d->a); break;
    case D_EGER:
        d->a = skaler_deger(d->a, "if kosulu");
        deyim(d->b);
        if (d->c) deyim(d->c);
        break;
    case D_IKEN: case D_YAP:
        d->a = skaler_deger(d->a, "dongu kosulu");
        dongu_derinligi++; deyim(d->b); dongu_derinligi--;
        break;
    case D_ICIN:
        kapsam_ac();                              /* for (int i ...): i yalnizca dongude gorunur */
        if (d->a) { if (d->a->tur == D_BLOK) blok(d->a, false); else deyim(d->a); }
        if (d->b) d->b = skaler_deger(d->b, "for kosulu");
        if (d->c) d->c = deger(d->c);
        dongu_derinligi++; deyim(d->d); dongu_derinligi--;
        kapsam_kapat();
        break;
    case D_DON: {
        Tip *dt = gecerli_fonk->tip->taban;
        if (!d->a) { if (dt->tur != TP_VOID) hata(d->k, "'%s' bir deger dondurmeli", gecerli_fonk->ad); break; }
        Dugum *e = deger(d->a);
        if (dt->tur == TP_VOID) { hata(d->k, "void fonksiyon '%s' bir deger donduremez", gecerli_fonk->ad); break; }
        d->a = atama_donusumu(e, dt, "return");
        break;
    }
    case D_KIR:
        if (!dongu_derinligi && !secim_derinligi) hata(d->k, "'break' bir dongu ya da switch disinda");
        break;
    case D_DEVAM:
        if (!dongu_derinligi) hata(d->k, "'continue' bir dongu disinda");
        break;
    case D_SECIM: {
        Dugum *e = deger(d->a);
        if (!tamsayi_mi(e->tip)) hata(e->k, "switch ifadesi tamsayi olmali, '%s' degil", tip_metni(e->tip));
        d->a = yukselt(e);
        Secim *onceki = gecerli_secim, s = {};
        s.tip = d->a->tip;
        gecerli_secim = &s;
        int eski_dongu = dongu_derinligi;
        secim_derinligi++;
        if (d->b->tur != D_BLOK) hata(d->b->k, "MiniC'de switch govdesi bir blok olmali");
        else {
            /* case etiketleri yalnizca switch blogunun kendi deyimleri olabilir (Duff'in aygiti yok) */
            deyim(d->b);
        }
        secim_derinligi--;
        dongu_derinligi = eski_dongu;
        gecerli_secim = onceki;
        break;
    }
    case D_DURUM: {
        if (!gecerli_secim) { hata(d->k, "'case' bir switch disinda"); break; }
        Dugum *e = deger(d->a);
        bool ok = tamsayi_mi(e->tip);
        int64_t v = donustur(sabit_deger(e, &ok), gecerli_secim->tip);
        if (!ok) { hata(e->k, "case degeri bir tamsayi sabiti olmali"); break; }
        for (int j = 0; j < gecerli_secim->n; j++)
            if (gecerli_secim->degerler[j] == v) hata(d->k, "'case %lld' iki kez", (long long)v);
        if (gecerli_secim->n < 512) gecerli_secim->degerler[gecerli_secim->n++] = v;
        d->deger = v; d->a = NULL;
        break;
    }
    case D_VARSAYILAN:
        if (!gecerli_secim) { hata(d->k, "'default' bir switch disinda"); break; }
        if (gecerli_secim->varsayilan) hata(d->k, "ikinci 'default'");
        gecerli_secim->varsayilan = true;
        break;
    default:
        hata(d->k, "beklenmeyen deyim %s", DUGUM_ADLARI[d->tur]);
    }
}

/* Bu deyimin icinde, onu iceren switch'ten cikan bir break var mi? (ic dongu ve switch'lere girmeden) */
static bool kir_var(Dugum *d) {
    if (!d) return false;
    switch (d->tur) {
    case D_KIR: return true;
    case D_BLOK: for (Dugum *x = d->a; x; x = x->sonraki) if (kir_var(x)) return true; return false;
    case D_EGER: return kir_var(d->b) || kir_var(d->c);
    default: return false;
    }
}

/* Her yol bir return'e varir mi? (yaklasik ve sagduyulu: emin degilse "hayir") */
static bool hep_doner(Dugum *d) {
    if (!d) return false;
    switch (d->tur) {
    case D_DON: return true;
    case D_BLOK: for (Dugum *x = d->a; x; x = x->sonraki) if (hep_doner(x)) return true; return false;
    case D_EGER: return d->c && hep_doner(d->b) && hep_doner(d->c);
    case D_IKEN: return d->a->tur == D_SAYI && d->a->deger != 0;   /* while (1): ancak return ile cikilir (break'i saymiyoruz) */
    case D_ICIN: return !d->b;
    case D_SECIM: {                               /* default var, hic break yok ve son deyim donuyor */
        bool varsayilan = false;
        Dugum *son = NULL;
        for (Dugum *x = d->b->a; x; x = x->sonraki) { if (x->tur == D_VARSAYILAN) varsayilan = true; if (kir_var(x)) return false; son = x; }
        return varsayilan && hep_doner(son);
    }
    default: return false;
    }
}

/* ---- ust duzey ---- */
static void yerlesikleri_tanit(void) {
    static const struct { const char *ad; int no; } Y[] = {
        {"printf", Y_PRINTF}, {"scanf", Y_SCANF}, {"putchar", Y_PUTCHAR}, {"getchar", Y_GETCHAR},
        {"malloc", Y_MALLOC}, {"free", Y_FREE}, {"exit", Y_EXIT},
    };
    Tip *cp = isaretci(tip_char), *vp = isaretci(tip_void);
    for (int j = 0; j < Y_SAYISI; j++) {
        Tip *t = yeni<Tip>();
        t->tur = TP_FONK; t->taban = tip_int;
        Param *p = yeni<Param>();
        switch (Y[j].no) {
        case Y_PRINTF: case Y_SCANF: p->tip = cp; t->degisken_arg = true; break;
        case Y_PUTCHAR: case Y_EXIT: p->tip = tip_int; break;
        case Y_MALLOC: p->tip = tip_long; t->taban = vp; break;
        case Y_FREE: p->tip = vp; t->taban = tip_void; break;
        default: p = NULL;
        }
        if (Y[j].no == Y_EXIT) t->taban = tip_void;
        t->paramlar = p; t->param_sayisi = p ? 1 : 0;
        Sembol *s = bildir(Y[j].ad, SM_YERLESIK, t, Konum{});
        s->no = Y[j].no;
    }
}

static void fonksiyon(Dugum *d) {
    Tip *ft = d->tip;
    if (ft->taban->tur == TP_DIZI) hata(d->k, "fonksiyon dizi donduremez");
    for (Param *p = ft->paramlar; p; p = p->sonraki) p->tip = tip_boyutlarini_guncelle(p->tip);
    Sembol *s = ara(d->ad);
    if (s && s->tur == SM_YERLESIK) { hata(d->k, "'%s' yerlesik bir fonksiyonun adi", d->ad); return; }
    if (s && s->tur == SM_FONKSIYON) {
        if (!ayni_tip(s->tip, ft)) {
            hata(d->k, "'%s' icin celisen tipler ('%s' ve '%s')", d->ad, tip_metni(ft), tip_metni(s->tip));
            not_(s->k, "onceki bildirim burada");
        }
        if (d->a && s->govde) { hata(d->k, "'%s' yeniden tanimlaniyor", d->ad); not_(s->k, "onceki tanim burada"); return; }
    } else if (s) { hata(d->k, "'%s' baska bir sey olarak bildirilmis", d->ad); return; }
    else {
        s = bildir(d->ad, SM_FONKSIYON, ft, d->k);
        s->no = fonksiyon_sayisi;
        fonksiyonlar[fonksiyon_sayisi++] = s;
    }
    d->sembol = s;
    if (!strcmp(d->ad, "main")) ana_fonksiyon = s;
    if (!d->a) return;
    s->govde = d; s->k = d->k; s->tip = ft;

    gecerli_fonk = s;
    cerceve = cerceve_azami = 0;
    kapsam_ac();
    if (ft->taban->tur == TP_STRUCT) yerel_ayir(tip_long);   /* gizli parametre: donus yerinin adresi */
    for (Param *p = ft->paramlar; p; p = p->sonraki) {
        if (!p->ad) { hata(p->k, "fonksiyon tanimindaki parametrenin adi olmali"); continue; }
        if (p->tip->tur == TP_VOID) { hata(p->k, "parametre void olamaz"); continue; }
        Sembol *ps = bildir(p->ad, SM_DEGISKEN, p->tip, p->k);
        ps->yerel = true;
        ps->ofset = p->ofset = yerel_ayir(p->tip->tur == TP_STRUCT ? p->tip : tip_long);   /* skaler parametreler 8 baytlik yuvalarda */
        p->sembol = ps;
    }
    blok(d->a, false);                            /* govde, parametrelerle ayni kapsamda */
    kapsam_kapat();
    d->cerceve_boyu = hizala(cerceve_azami, 16);
    if (ft->taban->tur != TP_VOID && strcmp(d->ad, "main") && !hep_doner(d->a)) {
        Konum k = d->k;
        uyari(k, "'%s' her yolda bir deger dondurmuyor olabilir", d->ad);
    }
    gecerli_fonk = NULL;
}

static void global(Dugum *d) {
    d->tip = boyutu_tamamla(tip_boyutlarini_guncelle(d->tip), d->ilk_deger);
    if (!nesne_tipi_tamam(d->tip, d->k, d->ad)) return;
    Sembol *s = bildir(d->ad, SM_DEGISKEN, d->tip, d->k);
    s->ofset = veri_ayir(d->tip->boyut, d->tip->hiza);
    d->sembol = s;
    if (d->ilk_deger) {
        Dugum *bos = NULL, **son = &bos;           /* global ilklendirici dugum uretmez, bellege yazar */
        ilklendir(s, d->tip, 0, d->ilk_deger, &son, true);
    }
}

void anlamlandir(Dugum *program) {
    veri_ayir(0, 1);
    yerlesikleri_tanit();
    for (Dugum *d = program; d; d = d->sonraki) {
        switch (d->tur) {
        case D_STRUCT_TANIMI: struct_yerlesim(d->tip, d->k); break;
        case D_FONKSIYON: fonksiyon(d); break;
        case D_GLOBAL: global(d); break;
        default: break;
        }
    }
    for (int j = 0; j < cagri_n; j++)              /* bagliyicinin (Ders 7.17) "undefined symbol" hatasi */
        if (!cagrilar[j]->sembol->govde) hata(cagrilar[j]->k, "'%s' bildirildi ama hic tanimlanmadi", cagrilar[j]->ad);
    if (!ana_fonksiyon || !ana_fonksiyon->govde) hata(Konum{1, 1, 0, 1}, "'main' fonksiyonu tanimlanmamis");
}
```

</details>

<details>
<summary>bellek.cpp</summary>

```cpp
/* bellek.cpp: yorumlayicinin ve sanal makinenin ortak bellek modeli, aritmetigi ve yerlesik fonksiyonlari. */
#include <stdarg.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "minic.h"

uint8_t *bellek;
int veri_sonu = VERI_BASI;

/* ---- duz bellek ---- */
int veri_ayir(int boyut, int hiza) {
    if (!bellek) bellek = (uint8_t *)calloc(BELLEK_BOYU, 1);
    veri_sonu = (veri_sonu + hiza - 1) / hiza * hiza;
    int a = veri_sonu;
    veri_sonu += boyut;
    return a;
}

void bellek_hata(const char *bicim, ...) {
    va_list ap; va_start(ap, bicim);
    fflush(stdout);
    fprintf(stderr, "calisma hatasi: ");
    vfprintf(stderr, bicim, ap);
    fprintf(stderr, "\n");
    va_end(ap);
    exit(70);
}

void adres_denetle(int64_t adres, int boy) {
    if (adres < VERI_BASI || adres + boy > BELLEK_BOYU) {
        if (adres >= 0 && adres < VERI_BASI) bellek_hata("NULL isaretci izlendi (adres %lld)", (long long)adres);
        bellek_hata("gecersiz bellek erisimi (adres %lld)", (long long)adres);
    }
}

/* ---- kanonik degerler: her tamsayi tipi int64_t icinde kendi genisligine indirgenmis tutulur ---- */
int64_t donustur(int64_t v, Tip *t) {
    switch (t->tur) {
    case TP_CHAR: return (int8_t)v;
    case TP_INT: return (int32_t)v;
    case TP_UNSIGNED: return (uint32_t)v;
    default: return v;                         /* long ve isaretciler: 64 bit */
    }
}

int64_t bellek_oku(int64_t a, Tip *t) {
    adres_denetle(a, t->boyut);
    uint8_t *p = bellek + a;
    switch (t->tur) {
    case TP_CHAR: return (int8_t)*p;
    case TP_INT: { int32_t v; memcpy(&v, p, 4); return v; }
    case TP_UNSIGNED: { uint32_t v; memcpy(&v, p, 4); return v; }
    default: { int64_t v; memcpy(&v, p, 8); return v; }
    }
}

void bellek_yaz(int64_t a, Tip *t, int64_t v) {
    adres_denetle(a, t->boyut);
    uint8_t *p = bellek + a;
    switch (t->tur) {
    case TP_CHAR: *p = (uint8_t)v; break;
    case TP_INT: case TP_UNSIGNED: { uint32_t w = (uint32_t)v; memcpy(p, &w, 4); break; }
    default: memcpy(p, &v, 8);
    }
}

/* ---- aritmetik ---- */
int64_t aritmetik(TokTur islec, int64_t x, int64_t y, Tip *t, bool *sifira_bolme) {
    uint64_t ux = (uint64_t)x, uy = (uint64_t)y;  /* sarmali toplama/carpma: tasma C'de tanimsiz, bizde sarar */
    int64_t r;
    *sifira_bolme = false;
    switch (islec) {
    case P_ARTI: r = (int64_t)(ux + uy); break;
    case P_EKSI: r = (int64_t)(ux - uy); break;
    case P_YILDIZ: r = (int64_t)(ux * uy); break;
    case P_BOLU: case P_YUZDE:
        if (y == 0) { *sifira_bolme = true; return 0; }
        if (x == INT64_MIN && y == -1) r = islec == P_BOLU ? x : 0;
        else r = islec == P_BOLU ? x / y : x % y;  /* kanonik unsigned degerler pozitif: bolme dogru */
        break;
    case P_VE: r = x & y; break;
    case P_VEYA: r = x | y; break;
    case P_SAPKA: r = x ^ y; break;
    case P_SOLKAY: r = (int64_t)(ux << (y & 63)); break;
    case P_SAGKAY: r = x >> (y & 63); break;   /* unsigned pozitif tutuldugu icin mantiksal kaydirma */
    case P_ESITESIT: return x == y;
    case P_ESITDEGIL: return x != y;
    case P_KUCUK: return t->tur == TP_ISARETCI ? ux < uy : x < y;
    case P_BUYUK: return t->tur == TP_ISARETCI ? ux > uy : x > y;
    case P_KE: return t->tur == TP_ISARETCI ? ux <= uy : x <= y;
    case P_BE: return t->tur == TP_ISARETCI ? ux >= uy : x >= y;
    default: return 0;
    }
    return donustur(r, t);
}

/* ---- yerlesik fonksiyonlar ---- */
static int64_t yigin_ust = BELLEK_BOYU / 2;    /* malloc bu adresten yukari ayirir */

static const char *dizgi(int64_t a) {
    adres_denetle(a, 1);
    for (int64_t i = a; ; i++) { adres_denetle(i, 1); if (!bellek[i]) break; }
    return (const char *)bellek + a;
}

static int64_t printf_(int64_t *arg, int n) {
    const char *f = dizgi(arg[0]);
    int ai = 1, yazilan = 0;
    char bicim[32], tampon[512];
    for (; *f; f++) {
        if (*f != '%') { putchar(*f); yazilan++; continue; }
        const char *bas = f++;
        if (*f == '%') { putchar('%'); yazilan++; continue; }
        while (*f == '-' || *f == '0' || *f == '+' || *f == ' ') f++;
        while (*f >= '0' && *f <= '9') f++;
        bool uzun = false;
        if (*f == 'l') { uzun = true; f++; }
        int m = (int)(f - bas);
        memcpy(bicim, bas, m);
        if (ai >= n) bellek_hata("printf: '%c' icin arguman yok", *f);
        int64_t v = arg[ai++];
        switch (*f) {
        case 'd': case 'i': case 'u': case 'x': case 'X':
            if (uzun) { bicim[m - 1] = 0; strcat(bicim, "ll"); m = (int)strlen(bicim); bicim[m++] = *f; bicim[m] = 0;
                        snprintf(tampon, sizeof tampon, bicim, (long long)v); }
            else { bicim[m] = *f; bicim[m + 1] = 0; snprintf(tampon, sizeof tampon, bicim, (int)v); }
            break;
        case 'c': bicim[m] = 'c'; bicim[m + 1] = 0; snprintf(tampon, sizeof tampon, bicim, (int)v); break;
        case 's': bicim[m] = 's'; bicim[m + 1] = 0; snprintf(tampon, sizeof tampon, bicim, dizgi(v)); break;
        default: bellek_hata("printf: desteklenmeyen bicim '%%%c'", *f);
        }
        fputs(tampon, stdout);
        yazilan += (int)strlen(tampon);
    }
    return yazilan;
}

static int64_t scanf_(int64_t *arg, int n) {
    const char *f = dizgi(arg[0]);
    int ai = 1, okunan = 0;
    for (; *f; f++) {
        if (*f == ' ') continue;
        if (*f != '%') bellek_hata("scanf: MiniC yalnizca %%d okuyabiliyor");
        f++;
        int genislik = 0;
        while (*f >= '0' && *f <= '9') genislik = genislik * 10 + (*f++ - '0');
        if (*f != 'd') bellek_hata("scanf: MiniC yalnizca %%d okuyabiliyor");
        char bicim[16];
        if (genislik) snprintf(bicim, sizeof bicim, "%%%dd", genislik); else strcpy(bicim, "%d");
        int v, r = scanf(bicim, &v);
        if (r == EOF) return okunan ? okunan : -1;
        if (r == 0) return okunan;
        if (ai >= n) bellek_hata("scanf: arguman eksik");
        bellek_yaz(arg[ai++], tip_int, v);
        okunan++;
    }
    return okunan;
}

int64_t yerlesik_cagir(int no, int64_t *arg, int n) {
    switch (no) {
    case Y_PRINTF: return printf_(arg, n);
    case Y_SCANF: fflush(stdout); return scanf_(arg, n);
    case Y_PUTCHAR: return putchar((int)arg[0]);
    case Y_GETCHAR: fflush(stdout); return getchar();
    case Y_MALLOC: {
        int64_t a = (yigin_ust + 15) & ~(int64_t)15;
        if (arg[0] < 0 || a + arg[0] > BELLEK_BOYU) return 0;
        yigin_ust = a + arg[0];
        return a;
    }
    case Y_FREE: return 0;                     /* bump ayirici: serbest birakma yok */
    case Y_EXIT: fflush(stdout); exit((int)arg[0]);
    }
    return 0;
}
```

</details>

<details>
<summary>yorumla.cpp</summary>

```cpp
/* yorumla.cpp: tipli AST'yi dogrudan calistiran agac yuruyen yorumlayici (Ders 15.19). */
#include <pthread.h>
#include <stdio.h>
#include <string.h>
#include "minic.h"

/* ---- cagri yigini ---- */
static int64_t fp;                              /* gecerli cercevenin basi */
static int64_t sp;                              /* yiginin ilk bos adresi */
static int derinlik;                            /* yorumlayicinin kendi C yigini da sinirli */
enum { YIGIN_SONU = BELLEK_BOYU / 2, AZAMI_DERINLIK = 100000 };

/* ---- denetim akisi: return, break ve continue bir deyimden yukari dogru tasinir ---- */
typedef enum { NORMAL, DONUS, KIRIS, DEVAMIS } Akis;
static int64_t donus_degeri;

static int64_t deger(Dugum *d);
static Akis calistir(Dugum *d);

/* ---- lvalue'lar adrese, digerleri degere degerlendirilir ---- */
static int64_t adres(Dugum *d) {
    switch (d->tur) {
    case D_AD: return (d->sembol->yerel ? fp : 0) + d->sembol->ofset + d->deger;
    case D_ICERIK: return deger(d->a);
    case D_UYE: return deger(d->a) + d->uye->ofset;   /* struct degerli ifade: adresi */
    case D_DIZGI: return d->deger;
    default: return deger(d);                   /* struct donduren cagri, struct atamasi */
    }
}

static int64_t cagir(Sembol *f, int64_t *arg, int n, int64_t donus_yeri) {
    Dugum *g = f->govde;
    int64_t eski_fp = fp, eski_sp = sp;
    int64_t yeni = (sp + 15) & ~(int64_t)15;
    if (yeni + g->cerceve_boyu > YIGIN_SONU || derinlik == AZAMI_DERINLIK)
        bellek_hata("yigin tasmasi ('%s' cagrilirken, derinlik %d)", f->ad, derinlik);
    if (f->tip->taban->tur == TP_STRUCT) bellek_yaz(yeni, tip_long, donus_yeri);
    int j = 0;
    for (Param *p = f->tip->paramlar; p && j < n; p = p->sonraki, j++) {
        if (p->tip->tur == TP_STRUCT) memmove(bellek + yeni + p->ofset, bellek + arg[j], p->tip->boyut);
        else bellek_yaz(yeni + p->ofset, p->tip, arg[j]);
    }
    fp = yeni; sp = yeni + g->cerceve_boyu;
    donus_degeri = 0;
    derinlik++;
    calistir(g->a);
    derinlik--;
    int64_t v = donus_degeri;
    fp = eski_fp; sp = eski_sp;
    return v;
}

static int64_t deger(Dugum *d) {
    switch (d->tur) {
    case D_SAYI: return d->deger;
    case D_AD: case D_ICERIK: case D_UYE: case D_DIZGI: return adres(d);   /* struct ve diziler */
    case D_YUKLE: return bellek_oku(adres(d->a), d->tip);
    case D_CURUME: return adres(d->a);
    case D_ADRES: return adres(d->a);
    case D_DONUSUM: {
        int64_t v = deger(d->a);
        return d->tip->tur == TP_VOID ? 0 : donustur(v, d->tip);
    }
    case D_IKILI: {
        int64_t x = deger(d->a), y = deger(d->b);
        bool sb;
        int64_t r = aritmetik(d->islec, x, y, d->a->tip, &sb);
        if (sb) bellek_hata("sifira bolme (satir %d)", d->k.satir);
        return d->tip->tur == TP_ISARETCI ? r : donustur(r, d->tip);
    }
    case D_TEKLI: {
        int64_t v = deger(d->a);
        if (d->islec == P_UNLEM) return !v;
        return donustur(d->islec == P_EKSI ? (int64_t)(0 - (uint64_t)v) : ~v, d->tip);
    }
    case D_ATAMA: {
        int64_t a = adres(d->a);
        if (d->tip->tur == TP_STRUCT) {
            int64_t k = deger(d->b);
            adres_denetle(a, d->tip->boyut); adres_denetle(k, d->tip->boyut);
            memmove(bellek + a, bellek + k, d->tip->boyut);
            return a;
        }
        int64_t v = deger(d->b);
        bellek_yaz(a, d->tip, v);
        return v;
    }
    case D_BILESIK: {
        int64_t a = adres(d->a);
        int64_t eski = bellek_oku(a, d->tip), y = deger(d->b), yeni;
        if (d->islem_tipi->tur == TP_ISARETCI) yeni = d->islec == P_ARTI ? eski + y : eski - y;
        else {
            bool sb;
            yeni = aritmetik(d->islec, donustur(eski, d->islem_tipi), y, d->islem_tipi, &sb);
            if (sb) bellek_hata("sifira bolme (satir %d)", d->k.satir);
        }
        yeni = donustur(yeni, d->tip);
        bellek_yaz(a, d->tip, yeni);
        return yeni;
    }
    case D_ONEK: case D_SONEK: {
        int64_t a = adres(d->a);
        int64_t eski = bellek_oku(a, d->tip);
        int64_t adim = d->tip->tur == TP_ISARETCI ? d->tip->taban->boyut : 1;
        int64_t yeni = donustur(d->islec == P_ARTIARTI ? eski + adim : eski - adim, d->tip);
        bellek_yaz(a, d->tip, yeni);
        return d->tur == D_ONEK ? yeni : eski;
    }
    case D_MANTIK_VE: return deger(d->a) && deger(d->b);
    case D_MANTIK_VEYA: return deger(d->a) || deger(d->b);
    case D_KOSUL: return deger(d->a) ? deger(d->b) : deger(d->c);
    case D_VIRGUL: deger(d->a); return deger(d->b);
    case D_CAGRI: {
        int64_t arg[64]; int n = 0;
        for (Dugum *a = d->b; a; a = a->sonraki) arg[n++] = deger(a);
        if (d->sembol->tur == SM_YERLESIK) return yerlesik_cagir(d->sembol->no, arg, n);
        return cagir(d->sembol, arg, n, fp + d->gecici);
    }
    default:
        bellek_hata("yorumlayici: beklenmeyen dugum %s", DUGUM_ADLARI[d->tur]);
        return 0;
    }
}

/* ---- deyimler ---- */
static Akis calistir(Dugum *d) {
    switch (d->tur) {
    case D_BLOK:
        for (Dugum *x = d->a; x; x = x->sonraki) {
            Akis a = calistir(x);
            if (a != NORMAL) return a;
        }
        return NORMAL;
    case D_YEREL:
        if (d->ilk_deger) {
            if (d->ilk_deger->tur == D_BLOK) {     /* liste: once sifirla, sonra verilen ogeleri yaz */
                memset(bellek + fp + d->sembol->ofset, 0, d->tip->boyut);
                for (Dugum *x = d->ilk_deger->a; x; x = x->sonraki) deger(x);
            } else deger(d->ilk_deger);
        }
        return NORMAL;
    case D_IFADE_DEYIMI: deger(d->a); return NORMAL;
    case D_BOS: case D_DURUM: case D_VARSAYILAN: return NORMAL;
    case D_EGER:
        if (deger(d->a)) return calistir(d->b);
        return d->c ? calistir(d->c) : NORMAL;
    case D_IKEN:
        while (deger(d->a)) {
            Akis a = calistir(d->b);
            if (a == KIRIS) break;
            if (a == DONUS) return a;
        }
        return NORMAL;
    case D_YAP:
        do {
            Akis a = calistir(d->b);
            if (a == KIRIS) break;
            if (a == DONUS) return a;
        } while (deger(d->a));
        return NORMAL;
    case D_ICIN:
        if (d->a) calistir(d->a);
        for (; !d->b || deger(d->b); d->c ? deger(d->c) : 0) {
            Akis a = calistir(d->d);
            if (a == KIRIS) break;
            if (a == DONUS) return a;
        }
        return NORMAL;
    case D_DON:
        if (d->a) {
            int64_t v = deger(d->a);
            if (d->a->tip->tur == TP_STRUCT) {     /* gizli parametredeki adrese kopyala */
                int64_t hedef = bellek_oku(fp, tip_long);
                memmove(bellek + hedef, bellek + v, d->a->tip->boyut);
                v = hedef;
            }
            donus_degeri = v;
        }
        return DONUS;
    case D_KIR: return KIRIS;
    case D_DEVAM: return DEVAMIS;
    case D_SECIM: {
        int64_t v = deger(d->a);
        Dugum *bas = NULL;
        for (Dugum *x = d->b->a; x; x = x->sonraki)
            if ((x->tur == D_DURUM && x->deger == v) || (x->tur == D_VARSAYILAN && !bas)) {
                bas = x;
                if (x->tur == D_DURUM) break;
            }
        for (Dugum *x = bas; x; x = x->sonraki) {   /* eslesen etiketten itibaren duserek (fallthrough) */
            Akis a = calistir(x);
            if (a == KIRIS) break;
            if (a != NORMAL) return a;
        }
        return NORMAL;
    }
    default:
        bellek_hata("yorumlayici: beklenmeyen deyim %s", DUGUM_ADLARI[d->tur]);
        return NORMAL;
    }
}

/* Her yorumlanan cagri, yorumlayicinin kendi C yigininda yuzlerce bayt tutuyor (cagir, calistir, deger...).
   Varsayilan 8 MB'lik yigin derin ozyinelemede MiniC'nin kendi sinirindan once tasardi; bu yuzden yorumlayici,
   1 GB yiginli ayri bir is parcaciginda calisiyor. */
static int sonuc;
static void *calistir_is(void *x) {
    (void)x;
    sp = (veri_sonu + 15) & ~(int64_t)15;
    fp = sp;
    sonuc = (int)cagir(ana_fonksiyon, NULL, 0, 0);
    return NULL;
}

int yorumla(Dugum *program) {
    (void)program;
    pthread_attr_t a;
    pthread_attr_init(&a);
    pthread_attr_setstacksize(&a, (size_t)1 << 30);
    pthread_t t;
    if (pthread_create(&t, &a, calistir_is, NULL)) calistir_is(NULL);
    else pthread_join(t, NULL);
    return sonuc;
}
```

</details>

<details>
<summary>bytecode.cpp</summary>

```cpp
/* bytecode.cpp: tipli AST'den yigin makinesi bytecode'u ureten derleyici (Ders 15.20). */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "bytecode.h"

#define AD(ad, n) #ad,
const char *KOMUT_ADLARI[OP_SAYISI] = { KOMUTLAR(AD) };
#undef AD
#define ISL(ad, n) n,
const int KOMUT_ISLENEN[OP_SAYISI] = { KOMUTLAR(ISL) };
#undef ISL

static Kod *kod;

/* ---- komut yazma ---- */
static int yaz(int64_t w) {
    if (kod->n == kod->kap) { kod->kap = kod->kap ? kod->kap * 2 : 4096; kod->k = (int64_t *)realloc(kod->k, kod->kap * sizeof *kod->k); }
    kod->k[kod->n] = w;
    return kod->n++;
}
static void op0(Islem o) { yaz(o); }
static void op1(Islem o, int64_t a) { yaz(o); yaz(a); }
static void op2(Islem o, int64_t a, int64_t b) { yaz(o); yaz(a); yaz(b); }
static int atla(Islem o) { yaz(o); return yaz(-1); }   /* hedefi sonra yamanacak yerin indisi */
static void yama(int yer) { kod->k[yer] = kod->n; }     /* "simdiki yer"e atla */

/* ---- break/continue hedefleri: yama listeleri ---- */
typedef struct Dongu { int kir[256], kn, devam[256], dn; struct Dongu *dis; bool secim; } Dongu;
static Dongu *dongu;

/* ---- switch: SECIM tablosunun yeri ---- */
typedef struct { int tablo, n; } SecimTablo;
static SecimTablo *secim;

static int tip_kodu(Tip *t) {
    switch (t->tur) { case TP_CHAR: return 1; case TP_INT: return 4; case TP_UNSIGNED: return 5; default: return 8; }
}
static void oku(Tip *t) {
    switch (t->tur) { case TP_CHAR: op0(OP_OKU1); break; case TP_INT: op0(OP_OKU4); break; case TP_UNSIGNED: op0(OP_OKU4U); break; default: op0(OP_OKU8); }
}
static void yaz_(Tip *t) {
    switch (t->tur) { case TP_CHAR: op0(OP_YAZ1); break; case TP_INT: case TP_UNSIGNED: op0(OP_YAZ4); break; default: op0(OP_YAZ8); }
}
static void kes(Tip *t) {                       /* sonucu t'nin genisligine indir (sarma) */
    switch (t->tur) { case TP_CHAR: op0(OP_KES1); break; case TP_INT: op0(OP_KES4); break; case TP_UNSIGNED: op0(OP_KES4U); break; default: break; }
}
static Islem islem(TokTur t) {
    switch (t) {
    case P_ARTI: return OP_TOPLA; case P_EKSI: return OP_CIKAR; case P_YILDIZ: return OP_CARP;
    case P_BOLU: return OP_BOL; case P_YUZDE: return OP_MOD; case P_VE: return OP_VE; case P_VEYA: return OP_VEYA;
    case P_SAPKA: return OP_XOR; case P_SOLKAY: return OP_SOLKAY; case P_SAGKAY: return OP_SAGKAY;
    case P_ESITESIT: return OP_ESIT; case P_ESITDEGIL: return OP_ESITDEGIL; case P_KUCUK: return OP_KUCUK;
    case P_KE: return OP_KE; case P_BUYUK: return OP_BUYUK; case P_BE: return OP_BE;
    default: return OP_SAYISI;
    }
}

static void deger(Dugum *d);

/* ---- ifadeler ---- */
static void adres(Dugum *d) {
    switch (d->tur) {
    case D_AD:
        if (d->sembol->yerel) op1(OP_YEREL_ADR, d->sembol->ofset + d->deger);
        else op1(OP_SABIT, d->sembol->ofset + d->deger);
        break;
    case D_ICERIK: deger(d->a); break;
    case D_UYE:
        deger(d->a);
        if (d->uye->ofset) { op1(OP_SABIT, d->uye->ofset); op0(OP_TOPLA); }
        break;
    case D_DIZGI: op1(OP_SABIT, d->deger); break;
    default: deger(d);
    }
}

static bool zaten_kanonik(Tip *kaynak, Tip *hedef) {   /* bu donusum hicbir sey yapmiyor mu? */
    if (hedef->tur == TP_LONG || hedef->tur == TP_ISARETCI) return true;   /* isaret/sifir genisletme zaten yapilmis */
    if (hedef->tur == TP_INT) return kaynak->tur == TP_CHAR || kaynak->tur == TP_INT;
    if (hedef->tur == TP_UNSIGNED) return kaynak->tur == TP_UNSIGNED;
    return kaynak->tur == TP_CHAR;
}

static void deger(Dugum *d) {
    switch (d->tur) {
    case D_SAYI: op1(OP_SABIT, d->deger); break;
    case D_AD: case D_ICERIK: case D_UYE: case D_DIZGI: adres(d); break;
    case D_YUKLE: adres(d->a); oku(d->tip); break;
    case D_CURUME: case D_ADRES: adres(d->a); break;
    case D_DONUSUM:
        deger(d->a);
        if (d->tip->tur == TP_VOID) { op0(OP_POP); op1(OP_SABIT, 0); }
        else if (!zaten_kanonik(d->a->tip, d->tip)) kes(d->tip);
        break;
    case D_IKILI:
        deger(d->a); deger(d->b);
        op0(islem(d->islec));
        if (islem(d->islec) < OP_ESIT) kes(d->tip);
        break;
    case D_TEKLI:
        deger(d->a);
        if (d->islec == P_UNLEM) op0(OP_DEGIL);
        else { op0(d->islec == P_EKSI ? OP_NEG : OP_TERS); kes(d->tip); }
        break;
    case D_ATAMA:
        adres(d->a); deger(d->b);
        if (d->tip->tur == TP_STRUCT) op1(OP_KOPYALA, d->tip->boyut); else yaz_(d->tip);
        break;
    case D_BILESIK:
        adres(d->a); op0(OP_DUP); oku(d->tip);
        if (d->islem_tipi->tur == TP_ISARETCI) { deger(d->b); op0(d->islec == P_ARTI ? OP_TOPLA : OP_CIKAR); }
        else {
            if (!zaten_kanonik(d->tip, d->islem_tipi)) kes(d->islem_tipi);
            deger(d->b);
            op0(islem(d->islec));
            kes(d->islem_tipi);
            if (!zaten_kanonik(d->islem_tipi, d->tip)) kes(d->tip);
        }
        yaz_(d->tip);
        break;
    case D_ONEK: case D_SONEK: {
        int64_t adim = d->tip->tur == TP_ISARETCI ? d->tip->taban->boyut : 1;
        adres(d->a);
        op2(d->tur == D_ONEK ? OP_ONEK : OP_SONEK, tip_kodu(d->tip), d->islec == P_ARTIARTI ? adim : -adim);
        break;
    }
    case D_MANTIK_VE: case D_MANTIK_VEYA: {     /* kisa devre */
        Islem kisa = d->tur == D_MANTIK_VE ? OP_ATLA_SIFIRSA : OP_ATLA_DEGILSE;
        deger(d->a); int j1 = atla(kisa);
        deger(d->b); int j2 = atla(kisa);
        op1(OP_SABIT, d->tur == D_MANTIK_VE); int j3 = atla(OP_ATLA);
        yama(j1); yama(j2);
        op1(OP_SABIT, d->tur != D_MANTIK_VE);
        yama(j3);
        break;
    }
    case D_KOSUL: {
        deger(d->a); int j1 = atla(OP_ATLA_SIFIRSA);
        deger(d->b); int j2 = atla(OP_ATLA);
        yama(j1); deger(d->c); yama(j2);
        break;
    }
    case D_VIRGUL: deger(d->a); op0(OP_POP); deger(d->b); break;
    case D_CAGRI: {
        int n = 0;
        if (d->tip->tur == TP_STRUCT) { op1(OP_YEREL_ADR, d->gecici); n++; }   /* gizli ilk arguman */
        for (Dugum *a = d->b; a; a = a->sonraki) { deger(a); n++; }
        if (d->sembol->tur == SM_YERLESIK) op2(OP_YERLESIK, d->sembol->no, n);
        else op2(OP_CAGIR, d->sembol->no, n);
        break;
    }
    default:
        fprintf(stderr, "bytecode: beklenmeyen dugum %s\n", DUGUM_ADLARI[d->tur]);
        exit(1);
    }
}

/* ---- deyimler ---- */
static void deyim(Dugum *d);

static void dongu_ac(Dongu *g, bool secim_mi) { memset(g, 0, sizeof *g); g->dis = dongu; g->secim = secim_mi; dongu = g; }
static void dongu_kapat(int devam_hedefi) {
    for (int j = 0; j < dongu->kn; j++) yama(dongu->kir[j]);
    for (int j = 0; j < dongu->dn; j++) kod->k[dongu->devam[j]] = devam_hedefi;
    dongu = dongu->dis;
}

static void deyim(Dugum *d) {
    switch (d->tur) {
    case D_BLOK: for (Dugum *x = d->a; x; x = x->sonraki) deyim(x); break;
    case D_YEREL:
        if (!d->ilk_deger) break;
        if (d->ilk_deger->tur == D_BLOK) {
            op2(OP_SIFIRLA, d->sembol->ofset, d->tip->boyut);
            for (Dugum *x = d->ilk_deger->a; x; x = x->sonraki) { deger(x); op0(OP_POP); }
        } else { deger(d->ilk_deger); op0(OP_POP); }
        break;
    case D_IFADE_DEYIMI: deger(d->a); op0(OP_POP); break;
    case D_BOS: case D_VARSAYILAN: break;
    case D_EGER: {
        deger(d->a); int j1 = atla(OP_ATLA_SIFIRSA);
        deyim(d->b);
        if (d->c) { int j2 = atla(OP_ATLA); yama(j1); deyim(d->c); yama(j2); }
        else yama(j1);
        break;
    }
    case D_IKEN: {
        Dongu g; dongu_ac(&g, false);
        int bas = kod->n;
        deger(d->a); int cik = atla(OP_ATLA_SIFIRSA);
        deyim(d->b);
        op1(OP_ATLA, bas);
        yama(cik);
        dongu_kapat(bas);
        break;
    }
    case D_YAP: {
        Dongu g; dongu_ac(&g, false);
        int bas = kod->n;
        deyim(d->b);
        int kosul = kod->n;
        deger(d->a); op1(OP_ATLA_DEGILSE, bas);
        dongu_kapat(kosul);
        break;
    }
    case D_ICIN: {
        if (d->a) deyim(d->a);
        Dongu g; dongu_ac(&g, false);
        int bas = kod->n, cik = -1;
        if (d->b) { deger(d->b); cik = atla(OP_ATLA_SIFIRSA); }
        deyim(d->d);
        int adim = kod->n;
        if (d->c) { deger(d->c); op0(OP_POP); }
        op1(OP_ATLA, bas);
        if (cik >= 0) yama(cik);
        dongu_kapat(adim);
        break;
    }
    case D_DON:
        if (!d->a) op1(OP_SABIT, 0);
        else deger(d->a);
        if (d->a && d->a->tip->tur == TP_STRUCT) op1(OP_DON_STRUCT, d->a->tip->boyut);
        else op0(OP_DON);
        break;
    case D_KIR: dongu->kir[dongu->kn++] = atla(OP_ATLA); break;
    case D_DEVAM: {
        Dongu *g = dongu;
        while (g->secim) g = g->dis;            /* switch icindeki continue, dongunun */
        g->devam[g->dn++] = atla(OP_ATLA);
        break;
    }
    case D_SECIM: {
        int n = 0;
        for (Dugum *x = d->b->a; x; x = x->sonraki) n += x->tur == D_DURUM;
        deger(d->a);
        op0(OP_SECIM); yaz(n);
        SecimTablo t = { kod->n, 0 }, *onceki = secim;
        yaz(-1);                                 /* varsayilan hedef */
        for (int j = 0; j < n; j++) { yaz(0); yaz(-1); }
        secim = &t;
        Dongu g; dongu_ac(&g, true);
        for (Dugum *x = d->b->a; x; x = x->sonraki) {
            if (x->tur == D_DURUM) { kod->k[t.tablo + 1 + 2 * t.n] = x->deger; kod->k[t.tablo + 2 + 2 * t.n] = kod->n; t.n++; }
            else if (x->tur == D_VARSAYILAN) kod->k[t.tablo] = kod->n;
            deyim(x);
        }
        if (kod->k[t.tablo] < 0) kod->k[t.tablo] = kod->n;   /* default yoksa: switch'in sonu */
        dongu_kapat(-1);
        secim = onceki;
        break;
    }
    case D_DURUM: break;
    default:
        fprintf(stderr, "bytecode: beklenmeyen deyim %s\n", DUGUM_ADLARI[d->tur]);
        exit(1);
    }
}

Kod *bytecode_uret(Dugum *program) {
    kod = yeni<Kod>();
    for (int j = 0; j < fonksiyon_sayisi; j++) {
        Sembol *f = fonksiyonlar[j];
        kod->fonk_bas[j] = kod->n;
        if (!f->govde) continue;
        deyim(f->govde->a);
        op1(OP_SABIT, 0); op0(OP_DON);          /* sondan dusen fonksiyon 0 dondurur */
    }
    (void)program;
    return kod;
}

/* ---- okunabilir dokum ---- */
void bytecode_yaz(Kod *k, const char *yalniz) {
    for (int j = 0; j < fonksiyon_sayisi; j++) {
        Sembol *f = fonksiyonlar[j];
        if (!f->govde || (yalniz && strcmp(yalniz, f->ad))) continue;
        int son = j + 1 < fonksiyon_sayisi ? k->fonk_bas[j + 1] : k->n;
        printf("%s:  (cerceve %d bayt)\n", f->ad, f->govde->cerceve_boyu);
        for (int pc = k->fonk_bas[j]; pc < son; ) {
            Islem o = (Islem)k->k[pc];
            printf("%6d  %s", pc, KOMUT_ADLARI[o]);
            if (KOMUT_ISLENEN[o]) printf("%*s", 12 - (int)strlen(KOMUT_ADLARI[o]), "");
            if (o == OP_SECIM) {
                int n = (int)k->k[pc + 1];
                printf("  %d durum, varsayilan -> %lld", n, (long long)k->k[pc + 2]);
                for (int i = 0; i < n; i++) printf(", %lld -> %lld", (long long)k->k[pc + 3 + 2 * i], (long long)k->k[pc + 4 + 2 * i]);
                printf("\n");
                pc += 3 + 2 * n;
                continue;
            }
            for (int i = 1; i <= KOMUT_ISLENEN[o]; i++) printf(" %lld", (long long)k->k[pc + i]);
            if (o == OP_CAGIR) printf("    ; %s", fonksiyonlar[k->k[pc + 1]]->ad);
            if (o == OP_YERLESIK) { static const char *Y[] = {"printf", "scanf", "putchar", "getchar", "malloc", "free", "exit"}; printf("    ; %s", Y[k->k[pc + 1]]); }
            printf("\n");
            pc += 1 + KOMUT_ISLENEN[o];
        }
    }
}
```

</details>

<details>
<summary>vm.cpp</summary>

```cpp
/* vm.cpp: MiniC bytecode'unu calistiran yigin makinesi (Ders 15.21). */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "bytecode.h"

enum { YIGIN_SONU = BELLEK_BOYU / 2, DEGER_YIGINI = 1 << 16, CAGRI_DERINLIGI = 100000 };
typedef struct { const int64_t *pc; int64_t fp, msp; } Cerceve;
static Cerceve cagrilar[CAGRI_DERINLIGI];
static int64_t deger_yigini[DEGER_YIGINI];

#ifdef SAYAC                                     /* -DSAYAC: calisan komutlari turlerine gore say */
long long komut_sayisi, tur_sayisi[OP_SAYISI];
#define SAY komut_sayisi++, tur_sayisi[*pc]++,
#else
#define SAY
#endif
#define ADRES(a, n) do { if ((a) < VERI_BASI || (a) + (n) > BELLEK_BOYU) adres_denetle((a), (n)); } while (0)

/* ---- 1. switch ile dagitim: her komuttan sonra dongunun basina, tek bir dolayli atlama ---- */
static int vm_switch(Kod *kodu) {
    const int64_t *k = kodu->k, *pc;
    int64_t *st = deger_yigini, fp, msp;
    int cn = 0;
#define DAGIT     switch ((Islem)*pc)
#define KOMUT(ad) case OP_##ad:
#define SONRAKI   SAY 0; continue
#define BILINMEYEN default: bellek_hata("bilinmeyen komut %lld", (long long)*pc);
    msp = (veri_sonu + 15) & ~(int64_t)15;
    fp = msp;
    cagrilar[cn++] = Cerceve{ NULL, fp, msp };
    msp += ana_fonksiyon->govde->cerceve_boyu;
    pc = k + kodu->fonk_bas[ana_fonksiyon->no];
#include "vm_govde.h"
#undef DAGIT
#undef KOMUT
#undef SONRAKI
#undef BILINMEYEN
}

/* ---- 2. hesaplanmis goto: her komutun sonunda bir sonrakinin etiketine dogrudan atlama ---- */
static int vm_goto(Kod *kodu) {
#define ETIKET(ad, n) &&E_##ad,
    static void *etiketler[] = { KOMUTLAR(ETIKET) };
#undef ETIKET
    const int64_t *k = kodu->k, *pc;
    int64_t *st = deger_yigini, fp, msp;
    int cn = 0;
#define DAGIT     goto *etiketler[*pc];
#define KOMUT(ad) E_##ad:
#define SONRAKI   SAY 0; goto *etiketler[*pc]
#define BILINMEYEN
    msp = (veri_sonu + 15) & ~(int64_t)15;
    fp = msp;
    cagrilar[cn++] = Cerceve{ NULL, fp, msp };
    msp += ana_fonksiyon->govde->cerceve_boyu;
    pc = k + kodu->fonk_bas[ana_fonksiyon->no];
#include "vm_govde.h"
#undef DAGIT
#undef KOMUT
#undef SONRAKI
#undef BILINMEYEN
}

int vm_calistir(Kod *kod) {
    const char *d = getenv("MINIC_DAGITIM");
    int r = d && !strcmp(d, "switch") ? vm_switch(kod) : vm_goto(kod);
#ifdef SAYAC
    fflush(stdout);
    fprintf(stderr, "%lld komut calisti\n", komut_sayisi);
    for (int s = 0; s < 6; s++) {                /* en sik alti komut */
        int en = 0;
        for (int o = 0; o < OP_SAYISI; o++) if (tur_sayisi[o] > tur_sayisi[en]) en = o;
        fprintf(stderr, "  %-12s %5.1f%%\n", KOMUT_ADLARI[en], 100.0 * tur_sayisi[en] / komut_sayisi);
        tur_sayisi[en] = -1;
    }
#endif
    return r;
}
```

</details>

### Orta katman (Faz 16)

<details>
<summary>ir.cpp</summary>

```cpp
/* ir.cpp: IR'in ortak yardimcilari: tipler, yazdirma ve dogrulama (Ders 16.1). */
#include <algorithm>
#include <cstdio>
#include <map>
#include <set>
#include "ir.h"
#include "dominator.h"

#define IR_AD(ad) #ad,
const char *OP_ADLARI[] = { IR_ISLEMLER(IR_AD) };
#undef IR_AD

/* ---- tipler ---- */
IT ir_tipi(Tip *t) {
    switch (t->tur) {
    case TP_VOID: return IT::yok;
    case TP_CHAR: return IT::i8;
    case TP_INT: return IT::i32;
    case TP_UNSIGNED: return IT::u32;
    case TP_LONG: return IT::i64;
    default: return IT::ptr;                    /* isaretci, dizi ve struct: adres */
    }
}
Tip *c_tipi(IT t) {
    static Tip *ptr = isaretci(tip_void);
    switch (t) {
    case IT::i8: return tip_char;
    case IT::i32: return tip_int;
    case IT::u32: return tip_unsigned;
    case IT::i64: return tip_long;
    default: return ptr;
    }
}
const char *it_adi(IT t) {
    static const char *A[] = {"", "i8", "i32", "u32", "i64", "ptr"};
    return A[(int)t];
}

bool ikili_mi(Op o) { return o >= Op::topla && o <= Op::be; }
bool karsilastirma_mi(Op o) { return o >= Op::esit && o <= Op::be; }
bool sonlandirici_mi(Op o) { return o == Op::atla || o == Op::dal || o == Op::don; }
bool yan_etkili_mi(Op o) {
    return o == Op::sakla || o == Op::blokkopya || o == Op::sifirla || o == Op::cagir || sonlandirici_mi(o);
}
bool tuzakli_mi(Op o) { return o == Op::bol || o == Op::mod || o == Op::yukle; }

Op islem_op(TokTur t) {
    switch (t) {
    case P_ARTI: return Op::topla; case P_EKSI: return Op::cikar; case P_YILDIZ: return Op::carp;
    case P_BOLU: return Op::bol; case P_YUZDE: return Op::mod; case P_VE: return Op::ve;
    case P_VEYA: return Op::veya; case P_SAPKA: return Op::xveya; case P_SOLKAY: return Op::sola;
    case P_SAGKAY: return Op::saga; case P_ESITESIT: return Op::esit; case P_ESITDEGIL: return Op::esitd;
    case P_KUCUK: return Op::kucuk; case P_KE: return Op::ke; case P_BUYUK: return Op::buyuk;
    case P_BE: return Op::be;
    default: return Op::sayisi;
    }
}
TokTur op_islec(Op o) {
    static const TokTur T[] = {P_ARTI, P_EKSI, P_YILDIZ, P_BOLU, P_YUZDE, P_VE, P_VEYA, P_SAPKA, P_SOLKAY,
                               P_SAGKAY, P_ESITESIT, P_ESITDEGIL, P_KUCUK, P_KE, P_BUYUK, P_BE};
    return T[(int)o - (int)Op::topla];
}

/* ---- fonksiyon ---- */
int Fonksiyon::yeni_yazmac(const std::string &ad, IT tip, bool degisken) {
    yz.push_back({ad, tip, degisken});
    return (int)yz.size() - 1;
}
Blok *Fonksiyon::yeni_blok() {
    bloklar.push_back(std::make_unique<Blok>());
    bloklar.back()->no = sonraki_blok++;
    return bloklar.back().get();
}
std::string Fonksiyon::yazmac_adi(int r) const { return yz[r].ad; }

/* ---- yazdirma ---- */
std::string isl_yaz(const Fonksiyon &f, const Isl &i) {
    return i.sabit() ? std::to_string(i.s) : f.yazmac_adi(i.r);
}
static std::string hedef_yaz(const Komut &k, int j) {
    if (!k.b.empty()) return "B" + std::to_string(k.b[j]->no);
    return "L" + std::to_string(k.et[j]);
}

std::string komut_yaz(const Fonksiyon &f, const Komut &k) {
    std::string s;
    auto I = [&](int j) { return isl_yaz(f, k.a[j]); };
    if (k.h >= 0) s = f.yazmac_adi(k.h) + " = ";
    std::string op = OP_ADLARI[(int)k.op];
    switch (k.op) {
    case Op::kopya: s += I(0); break;
    case Op::param: s += "param " + std::to_string(k.k); break;
    case Op::global: s += "global @" + std::string(k.ad); break;
    case Op::cerceve: s += "cerceve " + std::to_string(k.k); break;
    case Op::yukle: s += "yukle." + std::string(it_adi(k.tip)) + " [" + I(0) + "]"; break;
    case Op::sakla: s += "sakla." + std::string(it_adi(k.tip)) + " [" + I(0) + "], " + I(1); break;
    case Op::blokkopya: s += "blokkopya [" + I(0) + "], [" + I(1) + "], " + std::to_string(k.k); break;
    case Op::sifirla: s += "sifirla [" + I(0) + "], " + std::to_string(k.k); break;
    case Op::cagir: {
        s += "cagir " + std::string(k.f->ad) + "(";
        for (size_t j = 0; j < k.a.size(); j++) s += (j ? ", " : "") + I((int)j);
        s += ")";
        break;
    }
    case Op::phi: {
        s += "phi ";
        for (size_t j = 0; j < k.a.size(); j++)
            s += (j ? ", [" : "[") + I((int)j) + ", B" + std::to_string(k.b[j]->no) + "]";
        break;
    }
    case Op::etiket: s = "L" + std::to_string(k.k) + ":"; break;
    case Op::atla: s += "atla " + hedef_yaz(k, 0); break;
    case Op::dal: s += "dal " + I(0) + ", " + hedef_yaz(k, 0) + ", " + hedef_yaz(k, 1); break;
    case Op::don: s += "don" + (k.a.empty() ? std::string() : " " + I(0)); break;
    default:
        s += op + "." + it_adi(k.tip) + " " + I(0);
        if (k.a.size() > 1) s += ", " + I(1);
    }
    return s;
}

static void baslik_yaz(const Fonksiyon &f) {
    printf("fonk %s(", f.s->ad);
    int j = 0;
    for (Param *p = f.s->tip->paramlar; p; p = p->sonraki) printf("%s%s", j++ ? ", " : "", p->ad);
    printf(")");
    if (f.cerceve_boyu) printf("  [cerceve %d bayt]", f.cerceve_boyu);
    printf("\n");
}

void dogrusal_yaz(const Fonksiyon &f) {
    baslik_yaz(f);
    for (auto &k : f.dogrusal) {
        if (k.op == Op::etiket) printf("%s\n", komut_yaz(f, k).c_str());
        else printf("    %s\n", komut_yaz(f, k).c_str());
    }
}

void fonksiyon_yaz(const Fonksiyon &f) {
    baslik_yaz(f);
    for (auto &b : f.bloklar) {
        printf("B%d:", b->no);
        if (!b->onc.empty()) {
            printf("%*s; onculler:", b->no < 10 ? 32 : 31, "");
            for (Blok *o : b->onc) printf(" B%d", o->no);
        }
        printf("\n");
        for (auto &k : b->k) printf("    %s\n", komut_yaz(f, k).c_str());
    }
}

void program_yaz(const Program &p, const char *yalniz) {
    bool ilk = true;
    for (auto &f : p.fonk) {
        if (!f || (yalniz && strcmp(yalniz, f->s->ad))) continue;
        if (!ilk) printf("\n");
        ilk = false;
        if (f->bloklar.empty()) dogrusal_yaz(*f); else fonksiyon_yaz(*f);
    }
}

std::vector<int> kullanimlar(const Komut &k) {
    std::vector<int> r;
    for (auto &i : k.a) if (!i.sabit()) r.push_back(i.r);
    return r;
}

/* ---- dogrulama: her gecisten sonra IR'in tutarli oldugunu denetler ---- */
bool dogrula(Fonksiyon &f, bool ssa_kurali) {
    bool tamam = true;
    auto hata_ = [&](Blok *b, const char *m) {
        fprintf(stderr, "IR dogrulama (%s, B%d): %s\n", f.s->ad, b ? b->no : -1, m);
        tamam = false;
    };
    std::set<Blok *> var;
    for (auto &b : f.bloklar) var.insert(b.get());
    std::vector<int> tanim(f.yz.size(), 0);
    for (auto &bp : f.bloklar) {
        Blok *b = bp.get();
        if (b->k.empty() || !sonlandirici_mi(b->k.back().op)) { hata_(b, "sonlandiricisi yok"); continue; }
        bool phi_bolumu = true;
        for (size_t j = 0; j < b->k.size(); j++) {
            Komut &k = b->k[j];
            if (k.op != Op::phi) phi_bolumu = false;
            else if (!phi_bolumu) hata_(b, "phi blogun basinda degil");
            if (sonlandirici_mi(k.op) && j + 1 != b->k.size()) hata_(b, "sonlandirici blogun ortasinda");
            if (k.op == Op::phi) {
                if (k.a.size() != b->onc.size() || k.b.size() != b->onc.size()) hata_(b, "phi islenen sayisi oncul sayisina esit degil");
                for (Blok *o : k.b) {
                    bool bulundu = false;
                    for (Blok *x : b->onc) bulundu |= x == o;
                    if (!bulundu) hata_(b, "phi'deki blok bir oncul degil");
                }
            }
            for (auto &i : k.a) if (!i.sabit() && (i.r < 0 || i.r >= (int)f.yz.size())) hata_(b, "gecersiz yazmac");
            if (k.h >= 0) tanim[k.h]++;
        }
        std::vector<Blok *> beklenen = b->k.back().op == Op::don ? std::vector<Blok *>{} : b->k.back().b;
        if (beklenen != b->son) hata_(b, "ardil listesi sonlandiriciyla uyusmuyor");
        for (Blok *s : b->son) {
            if (!var.count(s)) { hata_(b, "ardil fonksiyonda degil"); continue; }
            int n = 0, m = 0;
            for (Blok *o : s->onc) n += o == b;
            for (Blok *x : b->son) m += x == s;
            if (n != m) hata_(b, "ardilin oncul listesinde bu blok yok");
        }
    }
    if (!ssa_kurali || !tamam) return tamam;
    for (size_t r = 0; r < tanim.size(); r++)
        if (tanim[r] > 1) {
            fprintf(stderr, "IR dogrulama (%s): %s %d kez tanimlanmis\n", f.s->ad, f.yz[r].ad.c_str(), tanim[r]);
            tamam = false;
        }
    /* SSA: her kullanim tanimi tarafindan baskinlanir (phi kullanimi: ilgili oncul blogun sonunda) */
    Baskinlik d = baskinlik(f);
    std::vector<std::pair<Blok *, int>> yer(f.yz.size(), {nullptr, -1});
    for (auto &b : f.bloklar)
        for (int j = 0; j < (int)b->k.size(); j++) if (b->k[j].h >= 0) yer[b->k[j].h] = {b.get(), j};
    for (auto &b : f.bloklar)
        for (int j = 0; j < (int)b->k.size(); j++) {
            Komut &k = b->k[j];
            for (size_t i = 0; i < k.a.size(); i++) {
                if (k.a[i].sabit()) continue;
                auto [tb, tj] = yer[k.a[i].r];
                bool iyi;
                if (!tb) iyi = false;
                else if (k.op == Op::phi) iyi = d.baskin(tb, k.b[i]);
                else iyi = tb == b.get() ? tj < j : d.baskin(tb, b.get());
                if (!iyi) {
                    fprintf(stderr, "IR dogrulama (%s, B%d): '%s' tanimi kullanimina baskin degil\n", f.s->ad, b->no, f.yz[k.a[i].r].ad.c_str());
                    tamam = false;
                }
            }
        }
    return tamam;
}

std::unique_ptr<Fonksiyon> kopyala(const Fonksiyon &f) {
    auto g = std::make_unique<Fonksiyon>();
    g->s = f.s; g->yz = f.yz; g->dogrusal = f.dogrusal; g->cerceve_boyu = f.cerceve_boyu;
    g->sonraki_blok = f.sonraki_blok; g->ssa = f.ssa;
    std::map<const Blok *, Blok *> es;
    for (auto &b : f.bloklar) {
        g->bloklar.push_back(std::make_unique<Blok>(*b));
        es[b.get()] = g->bloklar.back().get();
    }
    for (auto &b : g->bloklar) {
        for (auto &x : b->onc) x = es[x];
        for (auto &x : b->son) x = es[x];
        for (auto &k : b->k) for (auto &x : k.b) x = es[x];
    }
    return g;
}

void phileri_basa_al(Fonksiyon &f) {
    for (auto &b : f.bloklar)
        std::stable_partition(b->k.begin(), b->k.end(), [](const Komut &k) { return k.op == Op::phi; });
}

int phi_sayisi(const Fonksiyon &f) {
    int n = 0;
    for (auto &b : f.bloklar) for (auto &k : b->k) n += k.op == Op::phi;
    return n;
}
int komut_sayisi(const Fonksiyon &f) {
    int n = 0;
    for (auto &b : f.bloklar) n += (int)b->k.size();
    return n;
}
```

</details>

<details>
<summary>indir.cpp</summary>

```cpp
/* indir.cpp: tipli AST'den dogrusal uc adresli koda (Ders 16.2). */
#include <cstdio>
#include <cstdlib>
#include <cstring>
#include <map>
#include <set>
#include "ir.h"

static Fonksiyon *F;
static std::map<Sembol *, int> yazmaci;        /* yazmaca yukseltilen yereller */
static int etiket_sayisi, gecici_sayisi;

/* ---- komut uretimi ---- */
static Komut &ekle(Komut k) { F->dogrusal.push_back(k); return F->dogrusal.back(); }
static int gecici(IT t, bool degisken = false) { return F->yeni_yazmac("t" + std::to_string(++gecici_sayisi), t, degisken); }
static int yeni_etiket() { return etiket_sayisi++; }
static void etiket(int L) { Komut k{Op::etiket}; k.k = L; ekle(k); }
static void atla(int L) { Komut k{Op::atla}; k.et[0] = L; ekle(k); }
static void dal(Isl c, int L1, int L2) {
    if (c.sabit()) { atla(c.s ? L1 : L2); return; }
    Komut k{Op::dal}; k.a = {c}; k.et[0] = L1; k.et[1] = L2; ekle(k);
}
static Isl uret(Op op, IT tip, std::vector<Isl> a, IT sonuc) {   /* h = op.tip a... */
    Komut k{op}; k.tip = tip; k.a = a; k.h = gecici(sonuc);
    return Isl::Y(ekle(k).h);
}
static Isl cerceve(int64_t o) { Komut k{Op::cerceve}; k.k = o; k.h = gecici(IT::ptr); return Isl::Y(ekle(k).h); }
static Isl global(int64_t adres, const char *ad) { Komut k{Op::global}; k.k = adres; k.ad = ad; k.h = gecici(IT::ptr); return Isl::Y(ekle(k).h); }
static Isl ptr_topla(Isl p, int64_t n) { return n ? uret(Op::topla, IT::ptr, {p, Isl::S(n)}, IT::ptr) : p; }
static void kopya(int h, Isl v) {
    if (!v.sabit() && !F->dogrusal.empty() && F->dogrusal.back().h == v.r && !F->yz[v.r].degisken) {
        F->dogrusal.back().h = h;              /* "t5 = a + b; x = t5" yerine "x = a + b" */
        return;
    }
    Komut k{Op::kopya}; k.a = {v}; k.h = h; ekle(k);
}

/* ---- yer: bir lvalue ya bir yazmac ya da bir bellek adresi ---- */
struct Yer { int r = -1; Isl adr; IT tip; };
static Isl deger(Dugum *d);
static Isl adres(Dugum *d);

static Yer yer(Dugum *d) {
    Yer y; y.tip = ir_tipi(d->tip);
    if (d->tur == D_AD && yazmaci.count(d->sembol)) y.r = yazmaci[d->sembol];
    else y.adr = adres(d);
    return y;
}
static Isl oku(const Yer &y) { return y.r >= 0 ? Isl::Y(y.r) : uret(Op::yukle, y.tip, {y.adr}, y.tip); }
static void yaz(const Yer &y, Isl v) {
    if (y.r >= 0) { kopya(y.r, v); return; }
    Komut k{Op::sakla}; k.tip = y.tip; k.a = {y.adr, v}; ekle(k);
}

static Isl adres(Dugum *d) {
    switch (d->tur) {
    case D_AD: {
        Sembol *s = d->sembol;
        if (s->yerel) return cerceve(s->ofset + d->deger);
        const char *ad = s->ad;
        if (d->deger) { char t[256]; snprintf(t, sizeof t, "%s+%lld", s->ad, (long long)d->deger); ad = arena_kopya(t, (int)strlen(t)); }
        return global(s->ofset + d->deger, ad);
    }
    case D_ICERIK: return deger(d->a);
    case D_UYE: return ptr_topla(deger(d->a), d->uye->ofset);
    case D_DIZGI: {                             /* adi, icerigi: @"%d\n" */
        std::string m = "\"";
        for (int j = 0; j < d->uzunluk && j < 16; j++) {
            char c = d->metin[j];
            if (c == '\n') m += "\\n"; else if (c == '"' || c == '\\') { m += '\\'; m += c; } else m += c;
        }
        m += d->uzunluk > 16 ? "...\"" : "\"";
        return global(d->deger, arena_kopya(m.c_str(), (int)m.size()));
    }
    default: return deger(d);                   /* struct donduren cagri, struct atamasi */
    }
}

static bool zaten_kanonik(Tip *kaynak, Tip *hedef) {   /* bytecode.cpp'dekiyle ayni */
    if (hedef->tur == TP_LONG || hedef->tur == TP_ISARETCI) return true;
    if (hedef->tur == TP_INT) return kaynak->tur == TP_CHAR || kaynak->tur == TP_INT;
    if (hedef->tur == TP_UNSIGNED) return kaynak->tur == TP_UNSIGNED;
    return kaynak->tur == TP_CHAR;
}
static Isl donustur_(Isl v, Tip *kaynak, Tip *hedef) {
    if (zaten_kanonik(kaynak, hedef)) return v;
    if (v.sabit()) return Isl::S(donustur(v.s, hedef));
    return uret(Op::donustur, ir_tipi(hedef), {v}, ir_tipi(hedef));
}

/* ---- kosullar: deger uretmeden dallanan kod (Dragon Book 6.6) ---- */
static void kosul(Dugum *d, int dogru, int yanlis) {
    if (d->tur == D_MANTIK_VE) {
        int L = yeni_etiket();
        kosul(d->a, L, yanlis); etiket(L); kosul(d->b, dogru, yanlis);
    } else if (d->tur == D_MANTIK_VEYA) {
        int L = yeni_etiket();
        kosul(d->a, dogru, L); etiket(L); kosul(d->b, dogru, yanlis);
    } else if (d->tur == D_TEKLI && d->islec == P_UNLEM) {
        kosul(d->a, yanlis, dogru);
    } else dal(deger(d), dogru, yanlis);
}

/* ---- ifadeler ---- */
static Isl deger(Dugum *d) {
    switch (d->tur) {
    case D_SAYI: return Isl::S(d->deger);
    case D_AD: case D_ICERIK: case D_UYE: case D_DIZGI: return adres(d);   /* struct ve diziler: adres */
    case D_YUKLE: return oku(yer(d->a));
    case D_CURUME: case D_ADRES: return adres(d->a);
    case D_DONUSUM: {
        Isl v = deger(d->a);
        return d->tip->tur == TP_VOID ? Isl::S(0) : donustur_(v, d->a->tip, d->tip);
    }
    case D_IKILI: {
        Isl x = deger(d->a), y = deger(d->b);
        Op op = islem_op(d->islec);
        IT t = ir_tipi(d->a->tip);
        IT sonuc = karsilastirma_mi(op) ? IT::i32 : ir_tipi(d->tip);   /* p - q: ptr islenenler, i64 sonuc */
        if (sonuc != t && !karsilastirma_mi(op) && !(t == IT::ptr && sonuc == IT::i64)) { fprintf(stderr, "indir: tip uyusmazligi\n"); exit(1); }
        return uret(op, t, {x, y}, sonuc);
    }
    case D_TEKLI: {
        Isl v = deger(d->a);
        if (d->islec == P_UNLEM) return uret(Op::degil, ir_tipi(d->a->tip), {v}, IT::i32);
        return uret(d->islec == P_EKSI ? Op::neg : Op::tumle, ir_tipi(d->tip), {v}, ir_tipi(d->tip));
    }
    case D_ATAMA: {
        Yer y = yer(d->a);
        if (d->tip->tur == TP_STRUCT) {
            Isl k = deger(d->b);
            Komut c{Op::blokkopya}; c.a = {y.adr, k}; c.k = d->tip->boyut; ekle(c);
            return y.adr;
        }
        Isl v = deger(d->b);
        yaz(y, v);
        return y.r >= 0 ? Isl::Y(y.r) : v;
    }
    case D_BILESIK: {                           /* a op= b: yorumla.cpp'deki sirayla */
        Yer y = yer(d->a);
        Isl eski = oku(y), b = deger(d->b), yeni;
        if (d->islem_tipi->tur == TP_ISARETCI)
            yeni = uret(d->islec == P_ARTI ? Op::topla : Op::cikar, IT::ptr, {eski, b}, IT::ptr);
        else {
            IT t = ir_tipi(d->islem_tipi);
            yeni = uret(islem_op(d->islec), t, {donustur_(eski, d->tip, d->islem_tipi), b}, t);
            yeni = donustur_(yeni, d->islem_tipi, d->tip);
        }
        yaz(y, yeni);
        return y.r >= 0 ? Isl::Y(y.r) : yeni;
    }
    case D_ONEK: case D_SONEK: {
        Yer y = yer(d->a);
        Isl eski = oku(y);
        if (d->tur == D_SONEK && y.r >= 0) {     /* eski deger, degisken degismeden once saklanmali */
            int t = gecici(y.tip);
            Komut k{Op::kopya}; k.a = {eski}; k.h = t; ekle(k);
            eski = Isl::Y(t);
        }
        int64_t adim = d->tip->tur == TP_ISARETCI ? d->tip->taban->boyut : 1;
        Isl yeni = uret(d->islec == P_ARTIARTI ? Op::topla : Op::cikar, y.tip, {eski, Isl::S(adim)}, y.tip);
        yaz(y, yeni);
        if (d->tur == D_ONEK) return y.r >= 0 ? Isl::Y(y.r) : yeni;
        return eski;
    }
    case D_MANTIK_VE: case D_MANTIK_VEYA: {     /* deger gereken yerde: 1 ya da 0'i bir degiskene yaz */
        int t = gecici(IT::i32, true), L1 = yeni_etiket(), L2 = yeni_etiket(), L3 = yeni_etiket();
        kosul(d, L1, L2);
        etiket(L1); kopya(t, Isl::S(1)); atla(L3);
        etiket(L2); kopya(t, Isl::S(0));
        etiket(L3);
        return Isl::Y(t);
    }
    case D_KOSUL: {
        int L1 = yeni_etiket(), L2 = yeni_etiket(), L3 = yeni_etiket();
        bool bos = d->tip->tur == TP_VOID;
        int t = bos ? -1 : gecici(ir_tipi(d->tip), true);
        kosul(d->a, L1, L2);
        etiket(L1); { Isl v = deger(d->b); if (!bos) kopya(t, v); } atla(L3);
        etiket(L2); { Isl v = deger(d->c); if (!bos) kopya(t, v); }
        etiket(L3);
        return bos ? Isl::S(0) : Isl::Y(t);
    }
    case D_VIRGUL: deger(d->a); return deger(d->b);
    case D_CAGRI: {
        Komut k{Op::cagir}; k.f = d->sembol;
        if (d->tip->tur == TP_STRUCT) k.a.push_back(cerceve(d->gecici));   /* gizli ilk arguman: donus yeri */
        for (Dugum *a = d->b; a; a = a->sonraki) k.a.push_back(deger(a));
        bool bos = d->tip->tur == TP_VOID;
        if (!bos) k.h = gecici(ir_tipi(d->tip));
        ekle(k);
        return bos ? Isl::S(0) : Isl::Y(k.h);
    }
    default:
        fprintf(stderr, "indir: beklenmeyen dugum %s\n", DUGUM_ADLARI[d->tur]);
        exit(1);
    }
}

/* ---- deyimler ---- */
struct Hedefler { int kir, devam; };
static std::vector<Hedefler> donguler;        /* break ve continue'nun gidecegi etiketler */
static std::map<Dugum *, int> durum_etiketi;  /* case ve default dugumlerinin etiketleri */

static void deyim(Dugum *d) {
    switch (d->tur) {
    case D_BLOK: for (Dugum *x = d->a; x; x = x->sonraki) deyim(x); break;
    case D_YEREL:
        if (!d->ilk_deger) break;
        if (d->ilk_deger->tur == D_BLOK) {
            Komut k{Op::sifirla}; k.a = {cerceve(d->sembol->ofset)}; k.k = d->tip->boyut; ekle(k);
            for (Dugum *x = d->ilk_deger->a; x; x = x->sonraki) deger(x);
        } else deger(d->ilk_deger);
        break;
    case D_IFADE_DEYIMI: deger(d->a); break;
    case D_BOS: break;
    case D_EGER: {
        int L1 = yeni_etiket(), L2 = yeni_etiket(), L3 = d->c ? yeni_etiket() : L2;
        kosul(d->a, L1, L2);
        etiket(L1); deyim(d->b);
        if (d->c) { atla(L3); etiket(L2); deyim(d->c); }
        etiket(L3);
        break;
    }
    case D_IKEN: {
        int bas = yeni_etiket(), govde = yeni_etiket(), son = yeni_etiket();
        etiket(bas); kosul(d->a, govde, son);
        etiket(govde);
        donguler.push_back({son, bas}); deyim(d->b); donguler.pop_back();
        atla(bas);
        etiket(son);
        break;
    }
    case D_YAP: {
        int govde = yeni_etiket(), kos = yeni_etiket(), son = yeni_etiket();
        etiket(govde);
        donguler.push_back({son, kos}); deyim(d->b); donguler.pop_back();
        etiket(kos); kosul(d->a, govde, son);
        etiket(son);
        break;
    }
    case D_ICIN: {
        if (d->a) deyim(d->a);
        int bas = yeni_etiket(), govde = yeni_etiket(), adim = yeni_etiket(), son = yeni_etiket();
        etiket(bas);
        if (d->b) kosul(d->b, govde, son);
        etiket(govde);
        donguler.push_back({son, adim}); deyim(d->d); donguler.pop_back();
        etiket(adim);
        if (d->c) deger(d->c);
        atla(bas);
        etiket(son);
        break;
    }
    case D_DON: {
        Komut k{Op::don};
        if (d->a) {
            Isl v = deger(d->a);
            if (d->a->tip->tur == TP_STRUCT) {   /* gizli parametredeki adrese kopyala */
                Isl h = uret(Op::param, IT::ptr, {}, IT::ptr);
                F->dogrusal.back().k = 0;
                Komut c{Op::blokkopya}; c.a = {h, v}; c.k = d->a->tip->boyut; ekle(c);
                v = h;
            }
            k.a = {v};
        } else k.a = {Isl::S(0)};
        ekle(k);
        break;
    }
    case D_KIR: atla(donguler.back().kir); break;
    case D_DEVAM: {
        for (int j = (int)donguler.size() - 1; j >= 0; j--)   /* switch icindeki continue, dongunun */
            if (donguler[j].devam >= 0) { atla(donguler[j].devam); break; }
        break;
    }
    case D_SECIM: {                             /* karsilastirma zinciri, sonra govde */
        Isl v = deger(d->a);
        IT t = ir_tipi(d->a->tip);
        int son = yeni_etiket(), varsayilan = son;
        for (Dugum *x = d->b->a; x; x = x->sonraki) {
            if (x->tur == D_DURUM) {
                int L = durum_etiketi[x] = yeni_etiket(), sonraki = yeni_etiket();
                dal(uret(Op::esit, t, {v, Isl::S(x->deger)}, IT::i32), L, sonraki);
                etiket(sonraki);
            } else if (x->tur == D_VARSAYILAN) varsayilan = durum_etiketi[x] = yeni_etiket();
        }
        atla(varsayilan);
        donguler.push_back({son, -1});
        for (Dugum *x = d->b->a; x; x = x->sonraki) deyim(x);
        donguler.pop_back();
        etiket(son);
        break;
    }
    case D_DURUM: case D_VARSAYILAN: etiket(durum_etiketi[d]); break;
    default:
        fprintf(stderr, "indir: beklenmeyen deyim %s\n", DUGUM_ADLARI[d->tur]);
        exit(1);
    }
}

/* ---- yazmaca yukseltme: adresi hic alinmayan skaler yereller bellekte durmak zorunda degil ---- */
static void adresi_alinanlar(Dugum *d, std::set<Sembol *> &s) {
    for (; d; d = d->sonraki) {
        if (d->tur == D_ADRES && d->a->tur == D_AD) s.insert(d->a->sembol);
        for (Dugum *c : {d->a, d->b, d->c, d->d, d->ilk_deger}) if (c) adresi_alinanlar(c, s);
    }
}
static void yerelleri_topla(Dugum *d, std::vector<Sembol *> &v) {
    for (; d; d = d->sonraki) {
        if (d->tur == D_YEREL) v.push_back(d->sembol);
        if (d->tur != D_YEREL) for (Dugum *c : {d->a, d->b, d->c, d->d}) if (c) yerelleri_topla(c, v);
    }
}

static std::unique_ptr<Fonksiyon> fonksiyon_indir(Sembol *s) {
    auto f = std::make_unique<Fonksiyon>();
    F = f.get(); f->s = s;
    f->cerceve_boyu = s->govde->cerceve_boyu;
    yazmaci.clear(); durum_etiketi.clear();
    etiket_sayisi = gecici_sayisi = 0;
    std::set<Sembol *> alinan;
    adresi_alinanlar(s->govde->a, alinan);
    std::map<std::string, int> adlar;
    auto yukselt = [&](Sembol *x) {
        if (!skaler_mi(x->tip) || alinan.count(x)) return false;
        int n = ++adlar[x->ad];
        yazmaci[x] = f->yeni_yazmac(n == 1 ? x->ad : std::string(x->ad) + "_" + std::to_string(n), ir_tipi(x->tip), true);
        return true;
    };
    int no = s->tip->taban->tur == TP_STRUCT;   /* gizli parametre 0'inci arguman */
    for (Param *p = s->tip->paramlar; p; p = p->sonraki, no++) {
        if (yukselt(p->sembol)) { Komut k{Op::param}; k.k = no; k.tip = ir_tipi(p->tip); k.h = yazmaci[p->sembol]; ekle(k); continue; }
        Isl a = uret(Op::param, ir_tipi(p->tip), {}, ir_tipi(p->tip));   /* bellekte kalan parametre */
        F->dogrusal.back().k = no;
        Isl yer_ = cerceve(p->ofset);
        if (p->tip->tur == TP_STRUCT) { Komut c{Op::blokkopya}; c.a = {yer_, a}; c.k = p->tip->boyut; ekle(c); }
        else { Komut c{Op::sakla}; c.tip = ir_tipi(p->tip); c.a = {yer_, a}; ekle(c); }
    }
    std::vector<Sembol *> yereller;
    yerelleri_topla(s->govde->a, yereller);
    for (Sembol *x : yereller) yukselt(x);
    deyim(s->govde->a);
    bool bellek_var = false;
    for (auto &k : f->dogrusal) bellek_var |= k.op == Op::cerceve;
    if (!bellek_var) f->cerceve_boyu = 0;   /* butun yereller yazmaclarda */
    Komut son{Op::don}; son.a = {Isl::S(0)};   /* sondan dusen fonksiyon 0 dondurur */
    ekle(son);
    return f;
}

Program ir_uret() {
    Program p;
    for (int j = 0; j < fonksiyon_sayisi; j++) {
        Sembol *s = fonksiyonlar[j];
        p.fonk.push_back(s->govde ? fonksiyon_indir(s) : nullptr);
    }
    return p;
}
```

</details>

<details>
<summary>cfg.cpp</summary>

```cpp
/* cfg.cpp: dogrusal koddan temel bloklar ve kontrol akis grafi (Ders 16.3). */
#include <cstdio>
#include <functional>
#include <map>
#include <set>
#include "ir.h"

/* ---- liderler ve bloklar ---- */
void cfg_kur(Fonksiyon &f, bool iz) {
    /* etiketleri ayikla: her etiket, ardindan gelen ilk gercek komutun indisine baglanir */
    std::vector<Komut> R;
    std::map<int, int> etiket_yeri;
    for (auto &k : f.dogrusal) {
        if (k.op == Op::etiket) etiket_yeri[(int)k.k] = (int)R.size();
        else R.push_back(k);
    }
    std::set<int> hedef_alinan;
    for (auto &k : R)
        for (int j = 0; j < 2; j++) if (k.et[j] >= 0) hedef_alinan.insert(etiket_yeri.at(k.et[j]));

    /* Dragon Book 8.4.1: (1) ilk komut, (2) bir atlamanin hedefi, (3) bir atlamadan hemen sonraki komut */
    std::vector<int> lider;
    for (int j = 0; j < (int)R.size(); j++) {
        const char *neden = nullptr;
        if (j == 0) neden = "ilk komut";
        else if (hedef_alinan.count(j)) neden = "bir atlamanin hedefi";
        else if (sonlandirici_mi(R[j - 1].op)) neden = "bir atlama ya da donusun ardindan";
        if (!neden) continue;
        lider.push_back(j);
        if (iz) printf("  lider %3d: %-34s %s\n", j, neden, komut_yaz(f, R[j]).c_str());
    }

    f.bloklar.clear(); f.sonraki_blok = 0;
    std::map<int, Blok *> blogu;                 /* lider indisi -> blok */
    for (int l : lider) blogu[l] = f.yeni_blok();
    for (size_t i = 0; i < lider.size(); i++) {
        Blok *b = blogu[lider[i]];
        int son = i + 1 < lider.size() ? lider[i + 1] : (int)R.size();
        for (int j = lider[i]; j < son; j++) b->k.push_back(R[j]);
    }
    /* atlama hedeflerini bloklara cevir; asagi dusen bloklara acik bir "atla" ekle */
    for (size_t i = 0; i < lider.size(); i++) {
        Blok *b = blogu[lider[i]];
        if (b->k.empty() || !sonlandirici_mi(b->k.back().op)) {
            Komut a{Op::atla};
            a.b = {blogu[lider[i + 1]]};
            b->k.push_back(a);
        }
        Komut &s = b->k.back();
        if (s.op == Op::atla && s.b.empty()) s.b = {blogu.at(etiket_yeri.at(s.et[0]))};
        if (s.op == Op::dal) {
            s.b = {blogu.at(etiket_yeri.at(s.et[0])), blogu.at(etiket_yeri.at(s.et[1]))};
            if (s.b[0] == s.b[1]) { s.op = Op::atla; s.a.clear(); s.b.pop_back(); }   /* iki hedef ayni */
        }
        s.et[0] = s.et[1] = -1;
    }
    kenarlari_yenile(f);
}

void kenarlari_yenile(Fonksiyon &f) {
    for (auto &b : f.bloklar) { b->onc.clear(); b->son.clear(); }
    for (auto &b : f.bloklar) {
        Komut &s = b->sonlandirici();
        if (s.op == Op::don) continue;
        for (Blok *x : s.b) { b->son.push_back(x); x->onc.push_back(b.get()); }
    }
}

/* ---- giristen ulasilamayan bloklari sil ---- */
int ulasilmazlari_sil(Fonksiyon &f) {
    kenarlari_yenile(f);                         /* kenarlar sonlandiricilardan: guncel olsun */
    std::set<Blok *> ulasilan;
    std::vector<Blok *> yigin = {f.giris()};
    while (!yigin.empty()) {
        Blok *b = yigin.back(); yigin.pop_back();
        if (!ulasilan.insert(b).second) continue;
        for (Blok *s : b->son) yigin.push_back(s);
    }
    int silinen = 0;
    for (auto &b : f.bloklar) {
        if (ulasilan.count(b.get())) continue;
        silinen++;
        for (Blok *s : b->son) {                 /* ardillarin phi'lerinden bu blogu cikar */
            for (auto &k : s->k) {
                if (k.op != Op::phi) continue;
                for (size_t j = 0; j < k.b.size(); j++)
                    if (k.b[j] == b.get()) { k.b.erase(k.b.begin() + j); k.a.erase(k.a.begin() + j); j--; }
            }
        }
    }
    std::erase_if(f.bloklar, [&](auto &b) { return !ulasilan.count(b.get()); });
    kenarlari_yenile(f);
    return silinen;
}

/* ---- ters sonsira (reverse postorder): ileri analizlerin dogal ziyaret sirasi ---- */
std::vector<Blok *> ters_sonsira(Fonksiyon &f) {
    std::vector<Blok *> sonsira;
    std::set<Blok *> gorulen;
    std::function<void(Blok *)> dolas = [&](Blok *b) {
        gorulen.insert(b);
        for (Blok *s : b->son) if (!gorulen.count(s)) dolas(s);
        sonsira.push_back(b);
    };
    dolas(f.giris());
    std::vector<Blok *> r(sonsira.rbegin(), sonsira.rend());
    for (auto &b : f.bloklar) b->sira = -1;
    for (size_t j = 0; j < r.size(); j++) r[j]->sira = (int)j;
    return r;
}

/* ---- Graphviz ---- */
void dot_yaz(const Fonksiyon &f, FILE *out) {
    fprintf(out, "digraph \"%s\" {\n  node [shape=box fontname=\"Menlo\" fontsize=10];\n  edge [fontname=\"Menlo\" fontsize=9];\n", f.s->ad);
    for (auto &b : f.bloklar) {
        fprintf(out, "  B%d [label=\"B%d:\\l", b->no, b->no);
        for (auto &k : b->k) {
            std::string s = komut_yaz(f, k);
            for (char c : s) { if (c == '"' || c == '\\') fputc('\\', out); fputc(c, out); }
            fprintf(out, "\\l");
        }
        fprintf(out, "\"];\n");
    }
    for (auto &b : f.bloklar) {
        const Komut &s = b->k.back();
        if (s.op == Op::dal) {
            fprintf(out, "  B%d -> B%d [label=\" 1\"];\n", b->no, s.b[0]->no);
            fprintf(out, "  B%d -> B%d [label=\" 0\" style=dashed];\n", b->no, s.b[1]->no);
        } else if (s.op == Op::atla) fprintf(out, "  B%d -> B%d;\n", b->no, s.b[0]->no);
    }
    fprintf(out, "}\n");
}
```

</details>

<details>
<summary>ir_yorumla.cpp</summary>

```cpp
/* ir_yorumla.cpp: CFG bicimindeki IR'i calistiran yorumlayici. Her optimizasyonun programin
   anlamini degistirmedigini sinamak ve calisan komutlari saymak icin (Ders 16.2 ve sonrasi). */
#include <pthread.h>
#include <cstdio>
#include <cstring>
#include "ir.h"

IrSayac ir_sayac;
static Program *P;
static int64_t fp, sp;
static int derinlik;
enum { YIGIN_SONU = BELLEK_BOYU / 2, AZAMI_DERINLIK = 100000 };

static int64_t calistir(Fonksiyon &f, const int64_t *arg) {
    std::vector<int64_t> r(f.yz.size(), 0);     /* tanimsiz yazmaclar 0 okunur */
    int64_t eski_fp = fp, eski_sp = sp;
    fp = (sp + 15) & ~(int64_t)15;
    if (fp + f.cerceve_boyu > YIGIN_SONU || derinlik == AZAMI_DERINLIK)
        bellek_hata("yigin tasmasi ('%s' cagrilirken, derinlik %d)", f.s->ad, derinlik);
    sp = fp + f.cerceve_boyu;
    derinlik++;
    Blok *b = f.giris(), *onceki = nullptr;
    std::vector<int64_t> phi_degeri;
    auto V = [&](const Isl &i) { return i.sabit() ? i.s : r[i.r]; };
    for (;;) {
        /* phi'ler blogun girisinde, hepsi ayni anda: once tum degerleri oku, sonra yaz */
        size_t j = 0;
        phi_degeri.clear();
        for (; j < b->k.size() && b->k[j].op == Op::phi; j++) {
            Komut &k = b->k[j];
            size_t i = 0;
            while (k.b[i] != onceki) i++;
            phi_degeri.push_back(V(k.a[i]));
        }
        for (size_t i = 0; i < phi_degeri.size(); i++) r[b->k[i].h] = phi_degeri[i];
        ir_sayac.komut += j; ir_sayac.op[(int)Op::phi] += j;
        for (; j < b->k.size(); j++) {
            Komut &k = b->k[j];
            ir_sayac.komut++; ir_sayac.op[(int)k.op]++;
            switch (k.op) {
            case Op::kopya: r[k.h] = V(k.a[0]); break;
            case Op::param: r[k.h] = arg[k.k]; break;
            case Op::global: r[k.h] = k.k; break;
            case Op::cerceve: r[k.h] = fp + k.k; break;
            case Op::topla: case Op::cikar: case Op::carp: case Op::bol: case Op::mod: case Op::ve: case Op::veya:
            case Op::xveya: case Op::sola: case Op::saga: case Op::esit: case Op::esitd: case Op::kucuk: case Op::ke:
            case Op::buyuk: case Op::be: {
                bool sb;
                r[k.h] = aritmetik(op_islec(k.op), V(k.a[0]), V(k.a[1]), c_tipi(k.tip), &sb);
                if (sb) bellek_hata("sifira bolme ('%s' icinde)", f.s->ad);
                break;
            }
            case Op::neg: r[k.h] = donustur((int64_t)(0 - (uint64_t)V(k.a[0])), c_tipi(k.tip)); break;
            case Op::tumle: r[k.h] = donustur(~V(k.a[0]), c_tipi(k.tip)); break;
            case Op::degil: r[k.h] = !V(k.a[0]); break;
            case Op::donustur: r[k.h] = donustur(V(k.a[0]), c_tipi(k.tip)); break;
            case Op::yukle: r[k.h] = bellek_oku(V(k.a[0]), c_tipi(k.tip)); break;
            case Op::sakla: bellek_yaz(V(k.a[0]), c_tipi(k.tip), V(k.a[1])); break;
            case Op::blokkopya: {
                int64_t h = V(k.a[0]), s = V(k.a[1]);
                adres_denetle(h, (int)k.k); adres_denetle(s, (int)k.k);
                memmove(bellek + h, bellek + s, k.k);
                break;
            }
            case Op::sifirla: adres_denetle(V(k.a[0]), (int)k.k); memset(bellek + V(k.a[0]), 0, k.k); break;
            case Op::cagir: {
                int64_t a[64];
                for (size_t i = 0; i < k.a.size(); i++) a[i] = V(k.a[i]);
                int64_t v = k.f->tur == SM_YERLESIK ? yerlesik_cagir(k.f->no, a, (int)k.a.size())
                                                     : calistir(*P->fonk[k.f->no], a);
                if (k.h >= 0) r[k.h] = v;
                break;
            }
            case Op::atla: onceki = b; b = k.b[0]; goto sonraki_blok;
            case Op::dal: onceki = b; b = V(k.a[0]) ? k.b[0] : k.b[1]; goto sonraki_blok;
            case Op::don: {
                int64_t v = k.a.empty() ? 0 : V(k.a[0]);
                fp = eski_fp; sp = eski_sp; derinlik--;
                return v;
            }
            default: bellek_hata("IR yorumlayici: beklenmeyen komut %s", OP_ADLARI[(int)k.op]);
            }
        }
        bellek_hata("IR yorumlayici: B%d sonlandiricisiz bitti", b->no);
    sonraki_blok:;
    }
}

static int sonuc;
static void *is(void *) {
    sp = (veri_sonu + 15) & ~(int64_t)15;
    fp = sp;
    sonuc = (int)calistir(*P->fonk[ana_fonksiyon->no], nullptr);
    return nullptr;
}

int ir_calistir(Program &p) {
    P = &p;
    pthread_attr_t a;
    pthread_attr_init(&a);
    pthread_attr_setstacksize(&a, (size_t)1 << 30);
    pthread_t t;
    if (pthread_create(&t, &a, is, nullptr)) is(nullptr);
    else pthread_join(t, nullptr);
    return sonuc;
}
```

</details>

<details>
<summary>gecis.cpp</summary>

```cpp
/* gecis.cpp: orta katmanin surucusu (Ders 16.1). Gecisler ve analizler bu tablolara eklenir. */
#include <cstdio>
#include <cstdlib>
#include <cstring>
#include <sstream>
#include "gecis.h"
#include "veriakisi.h"
#include "dominator.h"
#include "ssa.h"
#include "opt.h"

bool gecis_izi;

/* ---- gecisler: her ders buraya bir satir ekliyor ---- */
static const Gecis GECISLER[] = {
    {"ssa", ssa_gecisi, nullptr, "SSA'ya gecis: Cytron, budanmis"},                         /* 16.8 */
    {"ssa-minimal", ssa_minimal, nullptr, "SSA'ya gecis: Cytron, minimal"},
    {"ssa-yari", ssa_yari, nullptr, "SSA'ya gecis: Cytron, yari budanmis"},
    {"ssa-braun", ssa_braun, nullptr, "SSA'ya gecis: Braun ve digerleri"},
    {"kopya", kopya_yay, nullptr, "SSA'da kopya yayma"},                                     /* 16.9 */
    {"cikis-saf", ssa_cikis_saf, nullptr, "SSA'dan cikis: onculde kopya (saf)"},
    {"cikis", ssa_cikis, nullptr, "SSA'dan cikis: kritik kenar + paralel kopya"},
    {"birlestir", kopya_birlestir, nullptr, "kopya birlestirme: cakismayan yazmaclari tek yazmac yap"},
    {"katla", sabit_katla, nullptr, "sabit katlama"},                                       /* 16.10 */
    {"cebir", cebir, nullptr, "cebirsel sadelestirme"},
    {"lvn", lvn, nullptr, "yerel deger numaralandirma"},
    {"gozetleme", gozetleme, nullptr, "gozetleme deligi: carpma/bolme yerine kaydirma, atlama zincirleri"},   /* 16.11 */
    {"sccp", sccp, nullptr, "seyrek kosullu sabit yayilimi"},                               /* 16.12 */
    {"sabit-yay", sabit_yay_kosulsuz, nullptr, "kosulsuz sabit yayilimi (butun kenarlar calisabilir)"},
    {"dce", dce, nullptr, "olu kod: kullanilmayan tanimlar"},                              /* 16.13 */
    {"adce", adce, nullptr, "agresif olu kod: kontrol bagimliligiyla"},
    {"cfg-sade", cfg_sade, nullptr, "CFG sadelestirme"},
    {"gvn", gvn, nullptr, "baskinlik agacinda deger numaralandirma"},                      /* 16.14 */
    {"onbaslik", onbaslik, nullptr, "her donguye bir onbaslik blogu"},                      /* 16.15 */
    {"licm", licm, nullptr, "dongu degismezlerini disari alma"},                           /* 16.16 */
    {"guc-azalt", guc_azalt, nullptr, "induksiyon degiskenleriyle guc azaltma"},
    {"ac4", dongu_ac, nullptr, "en ic donguleri 4 kez acma (SSA disinda)"},               /* 16.17 */
    {"tam-ac", tam_ac, nullptr, "sabit sayida donen kucuk donguleri tamamen acma (SSA disinda)"},
    {"satir-ici", nullptr, satir_ici, "kucuk ve tek yerden cagrilan fonksiyonlari satir ici acma"},   /* 16.21 */
    {nullptr, nullptr, nullptr, nullptr},
};
static const Analiz ANALIZLER[] = {
    {"canli", canli_yaz, nullptr, "canlilik: bloklarin use/def ve IN/OUT kumeleri (-iz: turlar)"},   /* 16.5 */
    {"canli-komut", canli_komut_yaz, nullptr, "her komuttan sonra canli yazmaclar"},
    {"ilksiz", ilksiz_yaz, nullptr, "ilk degeri verilmeden kullanilabilecek degiskenler"},
    {"sira", sira_karsilastir, nullptr, "ziyaret sirasinin cozucuye etkisi"},                        /* 16.4 */
    {"erisen", erisen_yaz, nullptr, "erisen tanimlar"},                                              /* 16.6 */
    {"ud", kullanim_tanim_yaz, nullptr, "kullanim-tanim ve tanim-kullanim zincirleri"},
    {"kullanilabilir", kullanilabilir_yaz, nullptr, "kullanilabilir ifadeler"},
    {"dom", dom_yaz, nullptr, "baskinlik agaci ve baskinlik siniri"},                               /* 16.7 */
    {"phi", phi_karsilastir, nullptr, "SSA cesitlerinin phi sayilari"},
    {"dongu", dongu_yaz, nullptr, "dogal donguler, ic ice gecme, onbasliklar"},
    {"postdom", postdom_yaz, nullptr, "sonra-baskinlik agaci ve ters baskinlik siniri"},
    {"vektor", vektor_yaz, nullptr, "a[i] = ifade donguleri icin NEON'lu C kodu (once -p=ssa,kopya)"},   /* 16.19 */
    {"takma", nullptr, takma_yaz, "Andersen ve Steensgaard isaretci analizi (butun program)"},   /* 16.20 */
    {"cagri", nullptr, cagri_yaz, "cagri grafi ve ozyinelemeli bilesenler"},                         /* 16.21 */
    {nullptr, nullptr, nullptr, nullptr},
};

/* ---- secenekler ve surucu ---- */
static std::vector<std::string> bol(const char *s) {
    std::vector<std::string> r;
    std::stringstream ss(s);
    for (std::string x; std::getline(ss, x, ',');) if (!x.empty()) r.push_back(x);
    return r;
}

bool ir_secenegi(const char *a, IrSecenek &s) {
    if (!strcmp(a, "-ir")) s.ir = true;
    else if (!strcmp(a, "-cfg")) s.cfg = true;
    else if (!strcmp(a, "-cfg-iz")) s.cfg = s.cfg_iz = true;
    else if (!strcmp(a, "-dot")) s.dot = true;
    else if (!strcmp(a, "-calistir")) s.calistir = true;
    else if (!strcmp(a, "-sayac")) s.calistir = s.sayac = true;
    else if (!strcmp(a, "-iz")) s.iz = true;
    else if (!strcmp(a, "-p=liste")) {             /* dosya gerekmez */
        for (const Gecis *g = GECISLER; g->ad; g++) printf("  %-14s %s\n", g->ad, g->aciklama);
        printf("  %-14s standart sira (Ders 16.22)\n", "O");
        exit(0);
    } else if (!strcmp(a, "-analiz=liste")) {
        for (const Analiz *x = ANALIZLER; x->ad; x++) printf("  %-14s %s\n", x->ad, x->aciklama);
        exit(0);
    }
    else if (!strncmp(a, "-p=", 3)) { auto v = bol(a + 3); s.gecisler.insert(s.gecisler.end(), v.begin(), v.end()); }
    else if (!strncmp(a, "-analiz=", 8)) { auto v = bol(a + 8); s.analizler.insert(s.analizler.end(), v.begin(), v.end()); }
    else if (!strncmp(a, "-f=", 3)) s.f = a + 3;
    else return false;
    s.etkin = true;
    return true;
}

static bool secili(const IrSecenek &s, const Fonksiyon &f) { return !s.f || !strcmp(s.f, f.s->ad); }

int orta_katman(IrSecenek &s) {
    gecis_izi = s.iz;
    Program p = ir_uret();
    if (s.ir) { program_yaz(p, s.f); return 0; }

    for (auto &f : p.fonk) {
        if (!f) continue;
        bool iz = s.cfg_iz && secili(s, *f);
        if (iz) printf("%s:\n", f->s->ad);
        cfg_kur(*f, iz);
        if (s.cfg && secili(s, *f)) {
            if (iz) printf("\n");
            fonksiyon_yaz(*f);
        }
        int n = ulasilmazlari_sil(*f);
        if (s.cfg && secili(s, *f)) printf("(%d ulasilamaz blok silindi)\n\n", n);
        if (!dogrula(*f, false)) return 3;
    }
    if (s.cfg) return 0;

    std::vector<std::string> gecisler;              /* "O": Ders 16.22'nin standart sirasi */
    for (auto &ad : s.gecisler) {
        if (ad != "O") { gecisler.push_back(ad); continue; }
        for (const char *x : {"satir-ici", "ssa", "kopya", "sccp", "gvn", "cebir", "licm", "guc-azalt", "kopya", "cebir",
                              "sccp", "gvn", "adce", "cfg-sade", "gozetleme", "dce", "cikis", "birlestir", "cfg-sade"})
            gecisler.push_back(x);
    }
    for (auto &ad : gecisler) {
        const Gecis *g = GECISLER;
        while (g->ad && ad != g->ad) g++;
        if (!g->ad) { fprintf(stderr, "bilinmeyen gecis '%s' (-p=liste)\n", ad.c_str()); return 2; }
        int degisiklik = 0;
        if (g->program) degisiklik = g->program(p);
        else for (auto &f : p.fonk) if (f) degisiklik += g->fonk(*f);
        for (auto &f : p.fonk)
            if (f && !dogrula(*f, f->ssa)) {
                fprintf(stderr, "'%s' gecisinden sonra IR bozuk\n", g->ad);
                if (s.iz) fonksiyon_yaz(*f);         /* hata ayiklamak icin bozuk IR */
                return 3;
            }
        if (s.iz) fprintf(stderr, "[%s: %d degisiklik]\n", g->ad, degisiklik);
    }
    for (auto &ad : s.analizler) {
        const Analiz *a = ANALIZLER;
        while (a->ad && ad != a->ad) a++;
        if (!a->ad) { fprintf(stderr, "bilinmeyen analiz '%s' (-analiz=liste)\n", ad.c_str()); return 2; }
        if (a->program) a->program(p);
        else for (auto &f : p.fonk) if (f && secili(s, *f)) a->fonk(*f);
    }
    if (s.dot) {
        for (auto &f : p.fonk) if (f && secili(s, *f)) dot_yaz(*f, stdout);
        return 0;
    }
    if (!s.calistir) {
        if (s.analizler.empty()) program_yaz(p, s.f);
        return 0;
    }
    int r = ir_calistir(p);
    fflush(stdout);
    if (s.sayac) {
        fprintf(stderr, "calisan IR komutu: %lld\n", ir_sayac.komut);
        for (int o = 0; o < (int)Op::sayisi; o++)
            if (ir_sayac.op[o]) fprintf(stderr, "  %-10s %lld\n", OP_ADLARI[o], ir_sayac.op[o]);
    }
    return r;
}
```

</details>

<details>
<summary>veriakisi.cpp</summary>

```cpp
/* veriakisi.cpp: genel cozucu (Ders 16.4), canlilik (16.5), erisen tanimlar ve kullanilabilir ifadeler (16.6). */
#include <cstdio>
#include <deque>
#include <map>
#include <set>
#include "gecis.h"
#include "veriakisi.h"

/* ---- 1. cozucu ---- */
Cozum coz(const std::vector<Blok *> &B, const Problem &p, Strateji strateji,
          const std::function<void(int, const Cozum &)> &iz) {
    Cozum c;
    c.in.assign(B.size(), Kume(p.n, p.kesisim));    /* baslangic: kesisimde tepe (hepsi), birlesimde dip (bos) */
    c.out = c.in;
    Blok *giris = nullptr;
    for (Blok *b : B) if (b->sira == 0) giris = b;
    auto hesapla = [&](Blok *b) {                    /* blogu yeniden hesapla; degisti mi? */
        int i = b->sira;
        const std::vector<Blok *> &komsu = p.ileri ? b->onc : b->son;
        Kume x(p.n, p.kesisim);
        bool sinirda = p.ileri ? b == giris : b->son.empty();
        if (sinirda) { if (p.kesisim) x &= p.sinir; else x |= p.sinir; }
        for (Blok *k : komsu) {
            const Kume &v = p.ileri ? c.out[k->sira] : c.in[k->sira];
            if (p.kesisim) x &= v; else x |= v;
        }
        if (!p.ek.empty()) x |= p.ek[i];
        Kume y = x;
        y -= p.kill[i];
        y |= p.gen[i];
        Kume &giren = p.ileri ? c.in[i] : c.out[i], &cikan = p.ileri ? c.out[i] : c.in[i];
        giren = x;
        bool degisti = !(y == cikan);
        cikan = y;
        c.ziyaret++;
        return degisti;
    };
    if (strateji == Strateji::sirali) {
        for (bool degisti = true; degisti;) {
            degisti = false;
            for (Blok *b : B) degisti |= hesapla(b);
            c.tur++;
            if (iz) iz(c.tur, c);
        }
        return c;
    }
    std::vector<int> yer(B.size());                 /* blogun verilen siradaki yeri */
    for (size_t j = 0; j < B.size(); j++) yer[B[j]->sira] = (int)j;
    std::deque<int> kuyruk;                         /* fifo */
    std::set<int> oncelik;                          /* oncelikli: en kucuk yer once */
    std::vector<bool> listede(B.size(), true);
    for (size_t j = 0; j < B.size(); j++) { kuyruk.push_back((int)j); oncelik.insert((int)j); }
    while (strateji == Strateji::fifo ? !kuyruk.empty() : !oncelik.empty()) {
        int j;
        if (strateji == Strateji::fifo) { j = kuyruk.front(); kuyruk.pop_front(); }
        else { j = *oncelik.begin(); oncelik.erase(oncelik.begin()); }
        Blok *b = B[j];
        listede[b->sira] = false;
        if (!hesapla(b)) continue;
        for (Blok *k : p.ileri ? b->son : b->onc)   /* degisen blogun etkiledikleri */
            if (!listede[k->sira]) {
                listede[k->sira] = true;
                kuyruk.push_back(yer[k->sira]); oncelik.insert(yer[k->sira]);
            }
    }
    return c;
}

std::string kume_yaz(const Fonksiyon &f, const Kume &k) {
    std::string s = "{";
    k.her([&](int r) { s += (s.size() > 1 ? ", " : "") + f.yazmac_adi(r); });
    return s + "}";
}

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

/* ---- canlilik ciktilari ---- */
void canli_yaz(Fonksiyon &f) {
    auto sira = ters_sonsira(f);
    Problem p = canlilik_problemi(f, sira);
    std::vector<Blok *> geri(sira.rbegin(), sira.rend());
    printf("canlilik: %s\n", f.s->ad);
    for (Blok *b : sira)
        printf("  B%-3d use = %-24s def = %s\n", b->no, kume_yaz(f, p.gen[b->sira]).c_str(), kume_yaz(f, p.kill[b->sira]).c_str());
    auto iz = [&](int tur, const Cozum &c) {
        if (!gecis_izi) return;
        printf("  -- tur %d --\n", tur);
        for (Blok *b : geri)
            printf("  B%-3d OUT = %-26s IN = %s\n", b->no, kume_yaz(f, c.out[b->sira]).c_str(), kume_yaz(f, c.in[b->sira]).c_str());
    };
    Cozum c = coz(geri, p, Strateji::sirali, iz);
    if (!gecis_izi)
        for (Blok *b : sira)
            printf("  B%-3d IN = %-26s OUT = %s\n", b->no, kume_yaz(f, c.in[b->sira]).c_str(), kume_yaz(f, c.out[b->sira]).c_str());
    Cozum w = coz(geri, p, Strateji::oncelikli);
    printf("  sirali cozum: %d tur (%d blok hesabi), oncelikli is listesi: %d blok hesabi\n", c.tur, c.ziyaret, w.ziyaret);
}

void canli_komut_yaz(Fonksiyon &f) {               /* her komuttan sonra canli yazmaclar ve en yuksek sayi */
    Canlilik c = canlilik(f);
    int azami = 0;
    printf("fonk %s\n", f.s->ad);
    for (auto &b : f.bloklar) {
        printf("B%d:%*s canli: %s\n", b->no, b->no < 10 ? 41 : 40, "", kume_yaz(f, c.c.in[b->sira]).c_str());
        auto r = komut_canliligi(f, b.get(), c.c.out[b->sira]);
        for (size_t j = 0; j < b->k.size(); j++) {
            printf("    %-40s %s\n", komut_yaz(f, b->k[j]).c_str(), kume_yaz(f, r[j]).c_str());
            azami = std::max(azami, r[j].say());
        }
    }
    printf("ayni anda en cok %d canli yazmac\n", azami);
}

/* ---- ilk degeri verilmemis degiskenler ---- */
void ilksiz_yaz(Fonksiyon &f) {                    /* girisde canli olan degisken: bir yolda ilk degersiz okunur */
    Canlilik c = canlilik(f);
    c.c.in[f.giris()->sira].her([&](int r) {
        if (f.yz[r].degisken)
            printf("%s: uyari: '%s' ilk deger verilmeden kullanilabilir\n", f.s->ad, f.yazmac_adi(r).c_str());
    });
}

/* ---- 3. erisen tanimlar: ileri, birlesim ---- */
struct Tanim { Blok *b; int j; int r; };
struct Erisen { std::vector<Blok *> sira; std::vector<Tanim> t; std::vector<Kume> yazmacin; Problem p; Cozum c; };

static Erisen erisen(Fonksiyon &f) {
    Erisen e;
    e.sira = ters_sonsira(f);
    for (Blok *b : e.sira)
        for (int j = 0; j < (int)b->k.size(); j++) if (b->k[j].h >= 0) e.t.push_back({b, j, b->k[j].h});
    int n = (int)e.t.size();
    e.yazmacin.assign(f.yz.size(), Kume(n));
    for (int d = 0; d < n; d++) e.yazmacin[e.t[d].r].ekle(d);
    e.p = Problem{true, false, n, {}, {}, {}, Kume(n)};
    e.p.gen.assign(e.sira.size(), Kume(n)); e.p.kill = e.p.gen;
    for (int d = 0; d < n; d++) {                    /* tanimlar blok icinde sirali: son tanim kazanir */
        int i = e.t[d].b->sira;
        e.p.gen[i] -= e.yazmacin[e.t[d].r];
        e.p.gen[i].ekle(d);
        e.p.kill[i] |= e.yazmacin[e.t[d].r];
    }
    e.c = coz(e.sira, e.p, Strateji::oncelikli);
    return e;
}

static std::string tanim_kumesi(const Kume &k) {
    std::string s = "{";
    k.her([&](int d) { s += (s.size() > 1 ? ", d" : "d") + std::to_string(d); });
    return s + "}";
}

void erisen_yaz(Fonksiyon &f) {
    Erisen e = erisen(f);
    printf("erisen tanimlar: %s\n", f.s->ad);
    for (size_t d = 0; d < e.t.size(); d++)
        printf("  d%-3zu B%-3d %s\n", d, e.t[d].b->no, komut_yaz(f, e.t[d].b->k[e.t[d].j]).c_str());
    for (Blok *b : e.sira)
        printf("  B%-3d IN = %s\n", b->no, tanim_kumesi(e.c.in[b->sira]).c_str());
}

void kullanim_tanim_yaz(Fonksiyon &f) {             /* kullanim-tanim (ud) ve tanim-kullanim (du) zincirleri */
    Erisen e = erisen(f);
    std::map<std::pair<Blok *, int>, int> tanim_no;
    for (size_t d = 0; d < e.t.size(); d++) tanim_no[{e.t[d].b, e.t[d].j}] = (int)d;
    std::vector<std::vector<std::string>> du(e.t.size());
    printf("kullanim-tanim zincirleri: %s\n", f.s->ad);
    for (Blok *b : e.sira) {
        Kume erisen_ = e.c.in[b->sira];
        for (int j = 0; j < (int)b->k.size(); j++) {
            Komut &k = b->k[j];
            std::string satir;
            for (int u : kullanimlar(k)) {
                Kume x = erisen_;
                x &= e.yazmacin[u];
                satir += "  " + f.yazmac_adi(u) + " <- " + tanim_kumesi(x);
                x.her([&](int d) { du[d].push_back("B" + std::to_string(b->no) + ":" + std::to_string(j)); });
            }
            if (!satir.empty()) printf("  B%d:%-2d %-34s%s\n", b->no, j, komut_yaz(f, k).c_str(), satir.c_str());
            if (k.h >= 0) { erisen_ -= e.yazmacin[k.h]; erisen_.ekle(tanim_no[{b, j}]); }
        }
    }
    printf("tanim-kullanim zincirleri:\n");
    for (size_t d = 0; d < e.t.size(); d++) {
        printf("  d%-3zu %-6s ->", d, f.yazmac_adi(e.t[d].r).c_str());
        if (du[d].empty()) printf(" (hic kullanilmiyor)");
        for (auto &s : du[d]) printf(" %s", s.c_str());
        printf("\n");
    }
}

/* ---- 4. kullanilabilir ifadeler: ileri, kesisim ---- */
static bool ifade_mi(const Komut &k) {
    return ikili_mi(k.op) || k.op == Op::neg || k.op == Op::tumle || k.op == Op::degil || k.op == Op::donustur;
}
static std::string ifade_anahtari(const Fonksiyon &f, const Komut &k) {
    std::string s = std::string(OP_ADLARI[(int)k.op]) + "." + it_adi(k.tip) + " " + isl_yaz(f, k.a[0]);
    if (k.a.size() > 1) s += ", " + isl_yaz(f, k.a[1]);
    return s;
}

void kullanilabilir_yaz(Fonksiyon &f) {
    auto sira = ters_sonsira(f);
    std::map<std::string, int> no;
    std::vector<std::string> ifadeler;
    for (Blok *b : sira)
        for (auto &k : b->k)
            if (ifade_mi(k) && !no.count(ifade_anahtari(f, k))) { no[ifade_anahtari(f, k)] = (int)ifadeler.size(); ifadeler.push_back(ifade_anahtari(f, k)); }
    int n = (int)ifadeler.size();
    std::vector<Kume> kullanan(f.yz.size(), Kume(n));   /* yazmac -> onu okuyan ifadeler */
    for (Blok *b : sira)
        for (auto &k : b->k)
            if (ifade_mi(k)) for (int u : kullanimlar(k)) kullanan[u].ekle(no[ifade_anahtari(f, k)]);
    Problem p{true, true, n, {}, {}, {}, Kume(n)};
    p.gen.assign(sira.size(), Kume(n)); p.kill = p.gen;
    for (Blok *b : sira)
        for (auto &k : b->k) {
            if (ifade_mi(k)) p.gen[b->sira].ekle(no[ifade_anahtari(f, k)]);
            if (k.h >= 0) { p.gen[b->sira] -= kullanan[k.h]; p.kill[b->sira] |= kullanan[k.h]; }
        }
    Cozum c = coz(sira, p, Strateji::oncelikli);
    printf("kullanilabilir ifadeler: %s\n", f.s->ad);
    for (int e = 0; e < n; e++) printf("  e%-3d %s\n", e, ifadeler[e].c_str());
    for (Blok *b : sira) {
        std::string s;
        c.in[b->sira].her([&](int e) { s += (s.empty() ? "e" : ", e") + std::to_string(e); });
        printf("  B%-3d IN = {%s}\n", b->no, s.c_str());
    }
    for (Blok *b : sira) {                          /* blogun girisinde zaten hesaplanmis olan hesaplar */
        Kume x = c.in[b->sira];
        for (auto &k : b->k) {
            if (ifade_mi(k) && x.var(no[ifade_anahtari(f, k)]))
                printf("  B%d: '%s' gereksiz: deger zaten hesaplanmis\n", b->no, komut_yaz(f, k).c_str());
            if (ifade_mi(k)) x.ekle(no[ifade_anahtari(f, k)]);
            if (k.h >= 0) x -= kullanan[k.h];
        }
    }
}

/* ---- 5. ziyaret sirasinin etkisi ---- */
void sira_karsilastir(Fonksiyon &f) {
    auto rpo = ters_sonsira(f);
    std::vector<Blok *> po(rpo.rbegin(), rpo.rend());
    Problem canli = canlilik_problemi(f, rpo);
    Erisen e = erisen(f);
    printf("%s: %zu blok\n", f.s->ad, rpo.size());
    printf("  %-22s %-24s %s\n", "", "canlilik (geri)", "erisen tanimlar (ileri)");
    auto satir = [&](const char *ad, const std::vector<Blok *> &s1, const std::vector<Blok *> &s2, Strateji st) {
        Cozum a = coz(s1, canli, st), b = coz(s2, e.p, st);
        if (st == Strateji::sirali) printf("  %-22s %2d tur, %3d hesap         %2d tur, %3d hesap\n", ad, a.tur, a.ziyaret, b.tur, b.ziyaret);
        else printf("  %-22s         %3d hesap                 %3d hesap\n", ad, a.ziyaret, b.ziyaret);
    };
    satir("sirali, iyi sira", po, rpo, Strateji::sirali);
    satir("sirali, kotu sira", rpo, po, Strateji::sirali);
    satir("is listesi, fifo", po, rpo, Strateji::fifo);
    satir("is listesi, oncelikli", po, rpo, Strateji::oncelikli);
}
```

</details>

<details>
<summary>dominator.cpp</summary>

```cpp
/* dominator.cpp: Cooper-Harvey-Kennedy algoritmasi ile baskinlik agaci ve baskinlik siniri (Ders 16.7).
   Ders 9'daki tanimin (her yol a'dan geciyor) veri akisi bicimiyle de hesaplanip karsilastiriliyor. */
#include <cstdio>
#include <algorithm>
#include <functional>
#include "dominator.h"
#include "veriakisi.h"

bool Baskinlik::baskin(Blok *a, Blok *b) const {
    if (!no.count(a) || !no.count(b)) return false;   /* giristen ulasilamayan blok */
    int x = no.at(a), y = no.at(b);
    while (true) {
        if (x == y) return true;
        if (idom[y] == y) return false;          /* koke ulastik */
        y = idom[y];
    }
}
std::vector<Blok *> Baskinlik::cocuklari(Blok *b) const {
    std::vector<Blok *> r;
    for (int c : cocuk[no.at(b)]) r.push_back(dugum[c]);
    return r;
}
std::vector<Blok *> Baskinlik::siniri(Blok *b) const {
    std::vector<Blok *> r;
    for (int c : sinir[no.at(b)]) r.push_back(dugum[c]);
    return r;
}

Baskinlik baskinlik(Fonksiyon &f, bool ters) {
    /* graf: dugumler tamsayi; ters ise kenarlar ters cevrilir ve kok sanal cikis olur */
    std::vector<Blok *> bloklar;
    for (auto &b : f.bloklar) bloklar.push_back(b.get());
    int N = (int)bloklar.size(), kok = ters ? N : 0;
    std::map<Blok *, int> idx;
    for (int i = 0; i < N; i++) idx[bloklar[i]] = i;
    std::vector<std::vector<int>> ardil(N + ters), oncul(N + ters);
    auto kenar = [&](int a, int b) { ardil[a].push_back(b); oncul[b].push_back(a); };
    for (int i = 0; i < N; i++)
        for (Blok *s : bloklar[i]->son) ters ? kenar(idx[s], i) : kenar(i, idx[s]);
    if (ters) for (int i = 0; i < N; i++) if (bloklar[i]->son.empty()) kenar(kok, i);

    /* ters sonsira */
    std::vector<int> sonsira, ziyaret(N + ters, 0);
    std::function<void(int)> dolas = [&](int v) {
        ziyaret[v] = 1;
        for (int s : ardil[v]) if (!ziyaret[s]) dolas(s);
        sonsira.push_back(v);
    };
    dolas(kok);
    if (ters)                                    /* cikisa hic ulasmayan (sonsuz donguler): sanal cikisa bagla */
        for (int i = N - 1; i >= 0; i--) if (!ziyaret[i]) { kenar(kok, i); dolas(i); }
    std::vector<int> rpo(sonsira.rbegin(), sonsira.rend()), sira(N + ters, -1);
    if (ters) { rpo.clear(); sonsira.clear(); std::fill(ziyaret.begin(), ziyaret.end(), 0); dolas(kok); rpo.assign(sonsira.rbegin(), sonsira.rend()); }
    for (size_t j = 0; j < rpo.size(); j++) sira[rpo[j]] = (int)j;

    /* Cooper, Harvey, Kennedy: "A Simple, Fast Dominance Algorithm" (2001) */
    std::vector<int> idom(N + ters, -1);
    idom[kok] = kok;
    auto kesis = [&](int a, int b) {             /* agacta iki dugumun en yakin ortak atasi */
        while (a != b) {
            while (sira[a] > sira[b]) a = idom[a];
            while (sira[b] > sira[a]) b = idom[b];
        }
        return a;
    };
    Baskinlik d;
    for (bool degisti = true; degisti; d.tur++) {
        degisti = false;
        for (int v : rpo) {
            if (v == kok) continue;
            int yeni = -1;
            for (int p : oncul[v]) {
                if (idom[p] < 0) continue;       /* henuz islenmemis oncul */
                yeni = yeni < 0 ? p : kesis(p, yeni);
            }
            if (idom[v] != yeni) { idom[v] = yeni; degisti = true; }
        }
    }

    /* sonucu ters sonsira numaralariyla kaydet */
    for (int v : rpo) { d.dugum.push_back(v == N ? nullptr : bloklar[v]); }
    for (size_t j = 0; j < rpo.size(); j++) d.no[d.dugum[j]] = (int)j;
    d.idom.resize(rpo.size()); d.cocuk.resize(rpo.size()); d.sinir.resize(rpo.size());
    for (size_t j = 0; j < rpo.size(); j++) {
        d.idom[j] = sira[idom[rpo[j]]];
        if (d.idom[j] != (int)j) d.cocuk[d.idom[j]].push_back((int)j);
    }
    /* baskinlik siniri: birlesme noktasindan, her onculden anlik baskina kadar yukari tirman */
    for (int v : rpo) {
        if (oncul[v].size() < 2) continue;
        for (int p : oncul[v]) {
            if (sira[p] < 0) continue;
            for (int r = p; r != idom[v]; r = idom[r]) {
                auto &s = d.sinir[sira[r]];
                if (std::find(s.begin(), s.end(), sira[v]) == s.end()) s.push_back(sira[v]);
            }
        }
    }
    return d;
}

static std::string ad(Blok *b) { return b ? "B" + std::to_string(b->no) : "cikis"; }

static void agac_yaz(const Baskinlik &d, int v, int girinti) {
    printf("  %*s%s\n", 2 * girinti, "", ad(d.dugum[v]).c_str());
    for (int c : d.cocuk[v]) agac_yaz(d, c, girinti + 1);
}

static void yaz(Fonksiyon &f, const Baskinlik &d, const char *baslik, const char *sinir_adi) {
    printf("%s: %s (%d tur)\n", baslik, f.s->ad, d.tur);
    agac_yaz(d, 0, 0);
    for (size_t j = 0; j < d.dugum.size(); j++) {
        if (!d.dugum[j]) continue;
        std::string s;
        for (int x : d.sinir[j]) s += (s.empty() ? "" : ", ") + ad(d.dugum[x]);
        printf("  %-5s anlik = %-6s %s = {%s}\n", ad(d.dugum[j]).c_str(), j ? ad(d.dugum[d.idom[j]]).c_str() : "-", sinir_adi, s.c_str());
    }
}

void dom_yaz(Fonksiyon &f) {
    Baskinlik d = baskinlik(f);
    yaz(f, d, "baskinlik agaci", "DF");
    /* denetim: Dom(n) = {n} U kesisim(Dom(p)), Ders 16.4'teki cozucuyle */
    auto sira = ters_sonsira(f);
    int n = (int)sira.size();
    Problem p{true, true, n, {}, {}, {}, Kume(n)};
    p.gen.assign(n, Kume(n)); p.kill = p.gen;
    for (Blok *b : sira) p.gen[b->sira].ekle(b->sira);
    Cozum c = coz(sira, p, Strateji::sirali);
    bool ayni = true;
    for (Blok *b : sira)
        for (Blok *a : sira) ayni &= c.out[b->sira].var(a->sira) == d.baskin(a, b);
    printf("  veri akisi cozumuyle (%d tur) karsilastirma: %s\n", c.tur, ayni ? "ayni" : "FARKLI");
}

void postdom_yaz(Fonksiyon &f) { yaz(f, baskinlik(f, true), "sonra-baskinlik agaci", "ters DF"); }
```

</details>

<details>
<summary>ssa.cpp</summary>

```cpp
/* ssa.cpp: SSA bicimine donusturme (Ders 16.8).
   1) Cytron ve digerleri (1991): phi'leri yinelenmis baskinlik sinirina yerlestir, sonra baskinlik
      agacini dolasarak yeniden adlandir. Uc cesit: minimal, yari budanmis, budanmis.
   2) Braun ve digerleri (2013): baskinlik sinirina gerek duymadan, bloklari bir kez dolasirken. */
#include <cstdio>
#include <functional>
#include <map>
#include <set>
#include "dominator.h"
#include "gecis.h"
#include "ssa.h"
#include "veriakisi.h"

/* birden cok kez tanimlanan her yazmac bir degiskendir (ornegin dongu acmanin kopyaladigi gecici degerler) */
static void degiskenleri_isaretle(Fonksiyon &f) {
    std::vector<int> tanim(f.yz.size(), 0);
    for (auto &b : f.bloklar) for (auto &k : b->k) if (k.h >= 0) tanim[k.h]++;
    for (size_t r = 0; r < tanim.size(); r++) if (tanim[r] > 1) f.yz[r].degisken = true;
}

static void yeni_surum_adi(Fonksiyon &f, int v, std::vector<int> &sayac, int &h) {
    h = f.yeni_yazmac(f.yz[v].ad + "." + std::to_string(++sayac[v]), f.yz[v].tip);
    f.yz[h].kaynak = v;
}

/* ---- 1. Cytron: phi yerlestirme ---- */
int ssa_cytron(Fonksiyon &f, SsaCesidi cesit) {
    degiskenleri_isaretle(f);
    int V = (int)f.yz.size();
    std::vector<std::set<Blok *>> tanim_yeri(V);
    std::vector<bool> kuresel(V, false);         /* yari budanmis: bir blokta tanimindan once okunanlar */
    for (auto &b : f.bloklar) {
        std::set<int> tanimli;
        for (auto &k : b->k) {
            for (int u : kullanimlar(k)) if (!tanimli.count(u)) kuresel[u] = true;
            if (k.h >= 0) { tanimli.insert(k.h); tanim_yeri[k.h].insert(b.get()); }
        }
    }
    Baskinlik d = baskinlik(f);
    Canlilik c;
    if (cesit == SsaCesidi::budanmis) c = canlilik(f);
    int eklenen = 0;
    for (int v = 0; v < V; v++) {
        if (!f.yz[v].degisken) continue;         /* gecici degerler zaten tek tanimli */
        if (cesit == SsaCesidi::yari && !kuresel[v]) continue;
        std::set<Blok *> phi_var;
        std::vector<Blok *> is(tanim_yeri[v].begin(), tanim_yeri[v].end());
        while (!is.empty()) {
            Blok *x = is.back(); is.pop_back();
            for (Blok *y : d.siniri(x)) {
                if (phi_var.count(y)) continue;
                if (cesit == SsaCesidi::budanmis && !c.c.in[y->sira].var(v)) continue;   /* y'de olu: phi gereksiz */
                phi_var.insert(y);
                Komut phi(Op::phi);
                phi.h = v; phi.k = v; phi.tip = f.yz[v].tip;
                for (Blok *o : y->onc) { phi.a.push_back(Isl::Y(v)); phi.b.push_back(o); }
                y->k.insert(y->k.begin(), phi);
                eklenen++;
                if (!tanim_yeri[v].count(y)) is.push_back(y);
            }
        }
    }

    /* ---- yeniden adlandirma: baskinlik agacinda derinlik oncelikli ---- */
    std::vector<std::vector<int>> yigin(V);
    std::vector<int> sayac(V, 0);
    auto ust = [&](int v) { return yigin[v].empty() ? Isl::S(0) : Isl::Y(yigin[v].back()); };   /* tanimsiz: 0 */
    std::function<void(Blok *)> adlandir = [&](Blok *b) {
        std::vector<int> itilen;
        for (auto &k : b->k) {
            if (k.op != Op::phi)
                for (auto &i : k.a) if (!i.sabit() && f.yz[i.r].degisken) i = ust(i.r);
            if (k.h >= 0 && k.h < V && f.yz[k.h].degisken) {
                int v = k.h;
                yeni_surum_adi(f, v, sayac, k.h);
                yigin[v].push_back(k.h);
                itilen.push_back(v);
            }
        }
        for (Blok *s : b->son)
            for (auto &k : s->k) {
                if (k.op != Op::phi) break;
                for (size_t j = 0; j < k.b.size(); j++) if (k.b[j] == b) k.a[j] = ust((int)k.k);
            }
        for (Blok *c : d.cocuklari(b)) adlandir(c);
        for (int v : itilen) yigin[v].pop_back();
    };
    adlandir(f.giris());
    for (int v = 0; v < V; v++) if (f.yz[v].degisken) f.yz[v].degisken = false;
    f.ssa = true;
    if (gecis_izi) fprintf(stderr, "  %s: %d phi\n", f.s->ad, eklenen);
    return eklenen;
}

/* ---- 2. Braun: bloklari ters sonsirada doldur; bir blogun butun onculleri dolunca blok "muhurlenir" ---- */
int ssa_braun(Fonksiyon &f) {
    degiskenleri_isaretle(f);
    struct Phi { Blok *b; int v, r; std::vector<Isl> isl; std::vector<Blok *> nereden; std::vector<int> kullanan; bool silindi = false; Isl yerine; };
    std::vector<Phi> phiq;
    std::map<int, int> phi_no;                   /* phi yazmaci -> phiq indisi */
    std::map<std::pair<int, Blok *>, Isl> guncel;   /* (degisken, blok) -> o blogun sonundaki deger */
    std::set<Blok *> muhurlu, dolu;
    std::map<Blok *, std::vector<std::pair<int, int>>> eksik;   /* muhurlenmemis bloktaki eksik phi'ler */
    int V = (int)f.yz.size();
    std::vector<int> sayac(V, 0);

    std::function<Isl(Isl)> coz_ = [&](Isl i) {  /* silinmis phi'lerin yerine gecen degerleri izle */
        while (!i.sabit() && phi_no.count(i.r) && phiq[phi_no[i.r]].silindi) i = phiq[phi_no[i.r]].yerine;
        return i;
    };
    auto yeni_phi = [&](Blok *b, int v) {
        int r;
        yeni_surum_adi(f, v, sayac, r);
        phi_no[r] = (int)phiq.size();
        phiq.push_back({b, v, r, {}, {}, {}, false, {}});
        return r;
    };
    std::function<Isl(int, Blok *)> oku;
    std::function<Isl(int)> onemsiz_mi = [&](int p) -> Isl {   /* tryRemoveTrivialPhi */
        Isl ayni; bool var = false;
        for (Isl i : phiq[p].isl) {
            i = coz_(i);
            if ((var && i == ayni) || (!i.sabit() && i.r == phiq[p].r)) continue;
            if (var) return Isl::Y(phiq[p].r);   /* iki farkli deger birlesiyor: gercek phi */
            ayni = i; var = true;
        }
        if (!var) ayni = Isl::S(0);              /* hic tanim yok: tanimsiz */
        phiq[p].silindi = true; phiq[p].yerine = ayni;
        if (!ayni.sabit() && phi_no.count(ayni.r))   /* bu phi'yi kullananlar artik yerine geceni kullaniyor */
            for (int k : phiq[p].kullanan) phiq[phi_no[ayni.r]].kullanan.push_back(k);
        for (int k : std::vector<int>(phiq[p].kullanan))
            if (k != p && !phiq[k].silindi) onemsiz_mi(k);
        return ayni;
    };
    auto islenen_ekle = [&](int p) {
        for (Blok *o : phiq[p].b->onc) {
            Isl i = oku(phiq[p].v, o);
            phiq[p].isl.push_back(i); phiq[p].nereden.push_back(o);
            i = coz_(i);
            if (!i.sabit() && phi_no.count(i.r)) phiq[phi_no[i.r]].kullanan.push_back(p);
        }
        return onemsiz_mi(p);
    };
    oku = [&](int v, Blok *b) -> Isl {
        auto it = guncel.find({v, b});
        if (it != guncel.end()) return coz_(it->second);
        Isl deger;
        if (!muhurlu.count(b)) {                 /* onculler henuz bilinmiyor: bos bir phi birak */
            int r = yeni_phi(b, v);
            eksik[b].push_back({v, phi_no[r]});
            deger = Isl::Y(r);
        } else if (b->onc.size() == 1) deger = oku(v, b->onc[0]);
        else if (b->onc.empty()) deger = Isl::S(0);
        else {
            int r = yeni_phi(b, v);
            guncel[{v, b}] = Isl::Y(r);          /* donguleri kirmak icin once yaz */
            deger = islenen_ekle(phi_no[r]);
        }
        guncel[{v, b}] = deger;
        return deger;
    };
    auto muhurle = [&](Blok *b) {
        muhurlu.insert(b);
        for (auto [v, p] : eksik[b]) islenen_ekle(p);
        eksik.erase(b);
    };

    auto sira = ters_sonsira(f);
    muhurle(f.giris());
    for (Blok *b : sira) {
        for (auto &k : b->k) {
            for (auto &i : k.a) if (!i.sabit() && f.yz[i.r].degisken) i = oku(i.r, b);
            if (k.h >= 0 && k.h < V && f.yz[k.h].degisken) {
                int v = k.h;
                yeni_surum_adi(f, v, sayac, k.h);
                guncel[{v, b}] = Isl::Y(k.h);
            }
        }
        dolu.insert(b);
        for (Blok *s : sira) {
            if (muhurlu.count(s)) continue;
            bool hepsi = true;
            for (Blok *o : s->onc) hepsi &= dolu.count(o) > 0;
            if (hepsi) muhurle(s);
        }
    }
    /* phi'leri bloklara yerlestir ve butun islenenleri son hallerine cevir */
    int eklenen = 0;
    std::map<Blok *, std::vector<Komut>> philer;
    for (auto &p : phiq) {
        if (p.silindi) continue;
        Komut k(Op::phi);
        k.h = p.r; k.k = p.v; k.tip = f.yz[p.v].tip;
        for (size_t j = 0; j < p.isl.size(); j++) { k.a.push_back(p.isl[j]); k.b.push_back(p.nereden[j]); }
        philer[p.b].push_back(k);
        eklenen++;
    }
    for (auto &b : f.bloklar) {
        auto &v = philer[b.get()];
        b->k.insert(b->k.begin(), v.begin(), v.end());
        for (auto &k : b->k) for (auto &i : k.a) i = coz_(i);
    }
    for (int v = 0; v < V; v++) if (f.yz[v].degisken) f.yz[v].degisken = false;
    f.ssa = true;
    if (gecis_izi) fprintf(stderr, "  %s: %d phi (%zu olusturuldu, %d onemsiz cikti)\n", f.s->ad, eklenen, phiq.size(), (int)phiq.size() - eklenen);
    return eklenen;
}

int ssa_gecisi(Fonksiyon &f) { return ssa_cytron(f, SsaCesidi::budanmis); }
int ssa_minimal(Fonksiyon &f) { return ssa_cytron(f, SsaCesidi::minimal); }
int ssa_yari(Fonksiyon &f) { return ssa_cytron(f, SsaCesidi::yari); }

/* ---- phi sayilarinin karsilastirmasi ---- */
void phi_karsilastir(Fonksiyon &f) {
    int n[4];
    for (int c = 0; c < 4; c++) {
        auto g = kopyala(f);
        if (c < 3) ssa_cytron(*g, (SsaCesidi)c); else ssa_braun(*g);
        if (!dogrula(*g, true)) printf("  !! dogrulama basarisiz\n");
        n[c] = phi_sayisi(*g);
    }
    printf("  %-14s %4zu blok  minimal %3d  yari budanmis %3d  budanmis %3d  Braun %3d\n",
           f.s->ad, f.bloklar.size(), n[0], n[1], n[2], n[3]);
}
```

</details>

<details>
<summary>ssa_cikis.cpp</summary>

```cpp
/* ssa_cikis.cpp: SSA'dan cikis (Ders 16.9). Phi'ler gercek makinede yok: her phi, onculun sonuna
   konan kopyalara donusur. Saf yontem kopya yaymadan sonra yanlis sonuc verebilir (kayip kopya ve
   takas problemleri); dogru yontem kritik kenarlari boler ve her kenarin kopyalarini paralel kopya
   olarak siraya dizer (Briggs ve digerleri 1998; Boissinot ve digerleri 2009). */
#include <cstdio>
#include <functional>
#include <map>
#include <set>
#include "gecis.h"
#include "ssa.h"
#include "veriakisi.h"

/* ---- SSA'da kopya yayma: x = a ise x'in her kullanimi a olur ---- */
int kopya_yay(Fonksiyon &f) {
    std::map<int, Isl> yerine;
    for (auto &b : f.bloklar)
        for (auto &k : b->k)
            if (k.op == Op::kopya) yerine[k.h] = k.a[0];
    auto coz_ = [&](Isl i) {
        for (int adim = 0; !i.sabit() && yerine.count(i.r) && adim < 1000; adim++) i = yerine[i.r];
        return i;
    };
    for (auto &b : f.bloklar) {
        for (auto &k : b->k) for (auto &i : k.a) i = coz_(i);
        std::erase_if(b->k, [](const Komut &k) { return k.op == Op::kopya; });
    }
    return (int)yerine.size();
}

static void sonlandiricidan_once(Blok *b, const Komut &k) { b->k.insert(b->k.end() - 1, k); }

/* ---- saf cikis: her phi icin her oncule bir kopya ---- */
int ssa_cikis_saf(Fonksiyon &f) {
    int n = 0;
    for (auto &b : f.bloklar) {
        for (auto &k : b->k) {
            if (k.op != Op::phi) break;
            for (size_t j = 0; j < k.a.size(); j++) {
                Komut c(Op::kopya); c.h = k.h; c.a = {k.a[j]};
                sonlandiricidan_once(k.b[j], c);
                n++;
            }
        }
        std::erase_if(b->k, [](const Komut &k) { return k.op == Op::phi; });
    }
    f.ssa = false;
    return n;
}

/* ---- kritik kenar: birden cok ardili olan bir bloktan phi'li bir bloga ---- */
int kritik_kenar_bol(Fonksiyon &f) {
    int n = 0;
    size_t sayi = f.bloklar.size();
    for (size_t i = 0; i < sayi; i++) {
        Blok *p = f.bloklar[i].get();
        if (p->son.size() < 2) continue;
        Komut &s = p->sonlandirici();
        for (auto &hedef : s.b) {
            Blok *h = hedef;
            if (h->k.empty() || h->k[0].op != Op::phi) continue;
            Blok *ara = f.yeni_blok();           /* p -> ara -> h */
            Komut a(Op::atla); a.b = {h};
            ara->k.push_back(a);
            hedef = ara;
            for (auto &k : h->k) {
                if (k.op != Op::phi) break;
                for (auto &x : k.b) if (x == p) { x = ara; break; }
            }
            n++;
        }
    }
    kenarlari_yenile(f);
    return n;
}

/* ---- paralel kopyayi siraya dizme: d1,d2,... = s1,s2,... ayni anda ---- */
static int paralel_kopya(Fonksiyon &f, Blok *b, std::vector<std::pair<int, Isl>> bekleyen) {
    int yazilan = 0;
    std::erase_if(bekleyen, [](auto &c) { return !c.second.sabit() && c.first == c.second.r; });
    while (!bekleyen.empty()) {
        bool ilerledi = false;
        for (size_t j = 0; j < bekleyen.size(); j++) {
            int d = bekleyen[j].first;
            bool kaynak_mi = false;              /* d'yi baska bir bekleyen kopya hala okuyor mu? */
            for (auto &c : bekleyen) kaynak_mi |= !c.second.sabit() && c.second.r == d;
            if (kaynak_mi) continue;
            Komut k(Op::kopya); k.h = d; k.a = {bekleyen[j].second};
            sonlandiricidan_once(b, k);
            yazilan++;
            bekleyen.erase(bekleyen.begin() + j);
            ilerledi = true;
            break;
        }
        if (ilerledi) continue;
        /* kalanlarin hepsi bir dongude (ornegin takas a,b = b,a): birini gecici bir yazmaca kurtar */
        int d = bekleyen[0].first;
        int t = f.yeni_yazmac(f.yz[d].ad + "'", f.yz[d].tip);
        Komut k(Op::kopya); k.h = t; k.a = {Isl::Y(d)};
        sonlandiricidan_once(b, k);
        yazilan++;
        for (auto &c : bekleyen) if (!c.second.sabit() && c.second.r == d) c.second = Isl::Y(t);
    }
    return yazilan;
}

int ssa_cikis(Fonksiyon &f) {
    int bolunen = kritik_kenar_bol(f), n = 0;
    for (auto &bp : f.bloklar) {
        Blok *b = bp.get();
        if (b->k.empty() || b->k[0].op != Op::phi) continue;
        for (Blok *p : std::vector<Blok *>(b->onc)) {
            std::vector<std::pair<int, Isl>> kopyalar;
            for (auto &k : b->k) {
                if (k.op != Op::phi) break;
                for (size_t j = 0; j < k.b.size(); j++) if (k.b[j] == p) kopyalar.push_back({k.h, k.a[j]});
            }
            n += paralel_kopya(f, p, kopyalar);
        }
        std::erase_if(b->k, [](const Komut &k) { return k.op == Op::phi; });
    }
    f.ssa = false;
    if (gecis_izi) fprintf(stderr, "  %s: %d kritik kenar bolundu, %d kopya\n", f.s->ad, bolunen, n);
    return n;
}

/* ---- kopya birlestirme (coalescing): "x = y" kopyasinda x ve y hicbir yerde ayni anda canli degilse
   ikisi tek bir yazmac olabilir ve kopya kaybolur (Chaitin 1982; Ders 16.5'teki canlilik ile). ---- */
int kopya_birlestir(Fonksiyon &f) {
    if (f.ssa) { fprintf(stderr, "birlestir: SSA'dan cikmis IR bekleniyor\n"); return 0; }
    int n = 0;
    for (bool degisti = true; degisti;) {
        degisti = false;
        /* girisim (interference) grafi: bir tanim noktasinda canli olan her yazmac tanimlananla cakisir */
        Canlilik c = canlilik(f);
        std::vector<std::set<int>> cakisir(f.yz.size());
        for (auto &b : f.bloklar) {
            auto sonra = komut_canliligi(f, b.get(), c.c.out[b->sira]);
            for (size_t j = 0; j < b->k.size(); j++) {
                Komut &k = b->k[j];
                if (k.h < 0) continue;
                sonra[j].her([&](int r) {
                    if (r == k.h || (k.op == Op::kopya && !k.a[0].sabit() && k.a[0].r == r)) return;   /* x = y: x ile y cakismaz */
                    cakisir[k.h].insert(r); cakisir[r].insert(k.h);
                });
            }
        }
        std::vector<int> temsil(f.yz.size());
        for (size_t r = 0; r < temsil.size(); r++) temsil[r] = (int)r;
        std::function<int(int)> bul = [&](int r) { return temsil[r] == r ? r : temsil[r] = bul(temsil[r]); };
        for (auto &b : f.bloklar)
            for (auto &k : b->k) {
                if (k.op != Op::kopya || k.a[0].sabit()) continue;
                int x = bul(k.h), y = bul(k.a[0].r);
                if (x == y || cakisir[x].count(y)) continue;
                temsil[y] = x;                       /* y'nin butun gecisimleri artik x'in */
                for (int z : cakisir[y]) { cakisir[x].insert(z); cakisir[z].insert(x); }
                n++; degisti = true;
            }
        for (auto &b : f.bloklar) {
            for (auto &k : b->k) {
                for (auto &i : k.a) if (!i.sabit()) i.r = bul(i.r);
                if (k.h >= 0) k.h = bul(k.h);
            }
            std::erase_if(b->k, [](const Komut &k) { return k.op == Op::kopya && !k.a[0].sabit() && k.a[0].r == k.h; });
        }
    }
    return n;
}
```

</details>

<details>
<summary>yerel_opt.cpp</summary>

```cpp
/* yerel_opt.cpp: yerel optimizasyonlar (Ders 16.10): sabit katlama, cebirsel sadelestirme ve
   yerel deger numaralandirma (LVN). Hepsi bir komutu "h = kopya deger"e cevirerek calisir;
   kopyalari kullanimlara yaymak ayri bir isin (kopya gecisi ya da LVN'nin kendisi). */
#include <cstdio>
#include <functional>
#include <map>
#include <tuple>
#include "gecis.h"
#include "opt.h"

/* ---- ortak yardimcilar ---- */
bool saf_mi(const Komut &k) {
    if (k.op == Op::bol || k.op == Op::mod) return k.a[1].sabit() && k.a[1].s != 0;   /* sifira bolme tuzagi */
    return ikili_mi(k.op) || k.op == Op::neg || k.op == Op::tumle || k.op == Op::degil || k.op == Op::donustur ||
           k.op == Op::kopya || k.op == Op::global || k.op == Op::cerceve;
}

void phi_kenar_sil(Blok *hedef, Blok *kaynak) {
    for (auto &k : hedef->k) {                   /* bastan sona: SCCP kopyaya cevirdigi phi'leri sonda yeniden siralar */
        if (k.op != Op::phi) continue;
        for (size_t j = 0; j < k.b.size(); j++)
            if (k.b[j] == kaynak) { k.b.erase(k.b.begin() + j); k.a.erase(k.a.begin() + j); break; }
    }
}

/* ---- 1. sabit katlama: yorumlayicinin kullandigi aritmetik() ile, derleme zamaninda ---- */
bool katlanabilir_mi(Op o) {
    return ikili_mi(o) || o == Op::neg || o == Op::tumle || o == Op::degil || o == Op::donustur || o == Op::kopya;
}
bool katla(const Komut &k, const int64_t *x, int64_t &r) {
    Tip *t = c_tipi(k.tip);
    switch (k.op) {
    case Op::kopya: r = x[0]; return true;
    case Op::neg: r = donustur((int64_t)(0 - (uint64_t)x[0]), t); return true;
    case Op::tumle: r = donustur(~x[0], t); return true;
    case Op::degil: r = !x[0]; return true;
    case Op::donustur: r = donustur(x[0], t); return true;
    default: {
        if (!ikili_mi(k.op)) return false;
        bool sb;
        r = aritmetik(op_islec(k.op), x[0], x[1], t, &sb);
        return !sb;                              /* 1/0 katlanmaz: calisma zamaninda hata versin */
    }
    }
}

static void kopyaya_cevir(Komut &k, Isl v) {
    k.op = Op::kopya; k.a = {v}; k.b.clear(); k.f = nullptr;
}

int sabit_katla(Fonksiyon &f) {
    int n = 0;
    for (auto &b : f.bloklar)
        for (auto &k : b->k) {
            if (!katlanabilir_mi(k.op) || k.op == Op::kopya) continue;
            int64_t x[2]; bool hepsi = true;
            for (size_t j = 0; j < k.a.size(); j++) { hepsi &= k.a[j].sabit(); x[j] = k.a[j].s; }
            int64_t r;
            if (!hepsi || !katla(k, x, r)) continue;
            if (gecis_izi) fprintf(stderr, "  katla: %-30s -> %lld\n", komut_yaz(f, k).c_str(), (long long)r);
            kopyaya_cevir(k, Isl::S(r));
            n++;
        }
    return n;
}

/* ---- 2. cebirsel sadelestirme: Ders 12'deki yeniden yazma kurallari, bir tablo halinde ---- */
static int64_t hepsi_bir(IT t) { return t == IT::u32 ? 0xFFFFFFFFll : -1; }
static bool degerli(const Isl &i, int64_t v) { return i.sabit() && i.s == v; }
static bool degismeli(Op o) {
    return o == Op::topla || o == Op::carp || o == Op::ve || o == Op::veya || o == Op::xveya || o == Op::esit || o == Op::esitd;
}

struct Kural {
    const char *ad;
    std::function<bool(Fonksiyon &, Komut &, const std::map<int, Komut *> &)> uygula;
};

static const std::vector<Kural> &kurallar() {
    using T = std::map<int, Komut *>;
    static const std::vector<Kural> K = {
        {"x + 0 -> x", [](Fonksiyon &, Komut &k, const T &) {
             if (k.op != Op::topla || !degerli(k.a[1], 0)) return false;
             kopyaya_cevir(k, k.a[0]); return true; }},
        {"x - 0 -> x", [](Fonksiyon &, Komut &k, const T &) {
             if (k.op != Op::cikar || !degerli(k.a[1], 0)) return false;
             kopyaya_cevir(k, k.a[0]); return true; }},
        {"x * 1 -> x", [](Fonksiyon &, Komut &k, const T &) {
             if (k.op != Op::carp || !degerli(k.a[1], 1)) return false;
             kopyaya_cevir(k, k.a[0]); return true; }},
        {"x * 0 -> 0", [](Fonksiyon &, Komut &k, const T &) {
             if (k.op != Op::carp || !degerli(k.a[1], 0)) return false;
             kopyaya_cevir(k, Isl::S(0)); return true; }},
        {"x * -1 -> -x", [](Fonksiyon &, Komut &k, const T &) {
             if (k.op != Op::carp || !degerli(k.a[1], -1) || k.tip == IT::u32) return false;
             k.op = Op::neg; k.a.pop_back(); return true; }},
        {"x / 1 -> x", [](Fonksiyon &, Komut &k, const T &) {
             if (k.op != Op::bol || !degerli(k.a[1], 1)) return false;
             kopyaya_cevir(k, k.a[0]); return true; }},
        {"x % 1 -> 0", [](Fonksiyon &, Komut &k, const T &) {
             if (k.op != Op::mod || !degerli(k.a[1], 1)) return false;
             kopyaya_cevir(k, Isl::S(0)); return true; }},
        {"x & 0 -> 0", [](Fonksiyon &, Komut &k, const T &) {
             if (k.op != Op::ve || !degerli(k.a[1], 0)) return false;
             kopyaya_cevir(k, Isl::S(0)); return true; }},
        {"x & 11..1 -> x", [](Fonksiyon &, Komut &k, const T &) {
             if (k.op != Op::ve || !degerli(k.a[1], hepsi_bir(k.tip))) return false;
             kopyaya_cevir(k, k.a[0]); return true; }},
        {"x | 0, x ^ 0, x << 0, x >> 0 -> x", [](Fonksiyon &, Komut &k, const T &) {
             if ((k.op != Op::veya && k.op != Op::xveya && k.op != Op::sola && k.op != Op::saga) || !degerli(k.a[1], 0)) return false;
             kopyaya_cevir(k, k.a[0]); return true; }},
        {"x & x, x | x -> x", [](Fonksiyon &, Komut &k, const T &) {
             if ((k.op != Op::ve && k.op != Op::veya) || k.a[0].sabit() || !(k.a[0] == k.a[1])) return false;
             kopyaya_cevir(k, k.a[0]); return true; }},
        {"x - x, x ^ x -> 0", [](Fonksiyon &, Komut &k, const T &) {
             if ((k.op != Op::cikar && k.op != Op::xveya) || k.a[0].sabit() || !(k.a[0] == k.a[1])) return false;
             kopyaya_cevir(k, Isl::S(0)); return true; }},
        {"x == x, x <= x, x >= x -> 1", [](Fonksiyon &, Komut &k, const T &) {
             if ((k.op != Op::esit && k.op != Op::ke && k.op != Op::be) || k.a[0].sabit() || !(k.a[0] == k.a[1])) return false;
             kopyaya_cevir(k, Isl::S(1)); return true; }},
        {"x != x, x < x, x > x -> 0", [](Fonksiyon &, Komut &k, const T &) {
             if ((k.op != Op::esitd && k.op != Op::kucuk && k.op != Op::buyuk) || k.a[0].sabit() || !(k.a[0] == k.a[1])) return false;
             kopyaya_cevir(k, Isl::S(0)); return true; }},
    };
    return K;
}
/* tanima bakan kurallar: yalnizca SSA'da guvenli (x'in tanimi tek ve her yerde ayni) */
static const std::vector<Kural> &tanim_kurallari() {
    using T = std::map<int, Komut *>;
    static const std::vector<Kural> K = {
        {"-(-x) -> x, ~(~x) -> x", [](Fonksiyon &, Komut &k, const T &tanim) {
             if ((k.op != Op::neg && k.op != Op::tumle) || k.a[0].sabit() || !tanim.count(k.a[0].r)) return false;
             Komut *d = tanim.at(k.a[0].r);
             if (d->op != k.op || d->tip != k.tip) return false;
             kopyaya_cevir(k, d->a[0]); return true; }},
        {"!(a < b) -> a >= b", [](Fonksiyon &, Komut &k, const T &tanim) {
             if (k.op != Op::degil || k.a[0].sabit() || !tanim.count(k.a[0].r)) return false;
             Komut *d = tanim.at(k.a[0].r);
             if (!karsilastirma_mi(d->op)) return false;
             static const std::map<Op, Op> ters = {{Op::esit, Op::esitd}, {Op::esitd, Op::esit}, {Op::kucuk, Op::be},
                                                   {Op::be, Op::kucuk}, {Op::buyuk, Op::ke}, {Op::ke, Op::buyuk}};
             k.op = ters.at(d->op); k.tip = d->tip; k.a = d->a; return true; }},
        {"(x + c1) + c2 -> x + (c1 + c2)", [](Fonksiyon &, Komut &k, const T &tanim) {
             if ((k.op != Op::topla && k.op != Op::cikar) || !k.a[1].sabit() || k.a[0].sabit() || !tanim.count(k.a[0].r)) return false;
             Komut *d = tanim.at(k.a[0].r);
             if ((d->op != Op::topla && d->op != Op::cikar) || d->tip != k.tip || !d->a[1].sabit()) return false;
             int64_t c1 = d->op == Op::topla ? d->a[1].s : -d->a[1].s, c2 = k.op == Op::topla ? k.a[1].s : -k.a[1].s;
             k.op = Op::topla; k.a = {d->a[0], Isl::S((int64_t)((uint64_t)c1 + (uint64_t)c2))}; return true; }},
    };
    return K;
}

int cebir(Fonksiyon &f) {
    std::map<int, Komut *> tanim;
    if (f.ssa)
        for (auto &b : f.bloklar) for (auto &k : b->k) if (k.h >= 0) tanim[k.h] = &k;
    int n = 0;
    for (auto &b : f.bloklar)
        for (auto &k : b->k) {
            if (degismeli(k.op) && k.a[0].sabit() && !k.a[1].sabit()) std::swap(k.a[0], k.a[1]);   /* sabit saga */
            std::vector<const Kural *> uygun;
            for (auto &kr : kurallar()) uygun.push_back(&kr);
            if (f.ssa) for (auto &kr : tanim_kurallari()) uygun.push_back(&kr);
            for (const Kural *kp : uygun) {
                const Kural &kural = *kp;
                std::string once = gecis_izi ? komut_yaz(f, k) : "";
                if (!kural.uygula(f, k, tanim)) continue;
                if (gecis_izi) fprintf(stderr, "  %-32s %-28s => %s\n", kural.ad, once.c_str(), komut_yaz(f, k).c_str());
                n++;
                break;
            }
        }
    return n;
}

/* ---- 3. yerel deger numaralandirma: her blokta, ayni degeri hesaplayan ikinci komutu bul ---- */
int lvn(Fonksiyon &f) {
    int degisen = 0;
    for (auto &bp : f.bloklar) {
        int sonraki = 0, bellek_surumu = 0;
        std::map<int, int> yazmac_dn;                 /* yazmac -> deger numarasi */
        std::map<int64_t, int> sabit_dn;
        std::map<int, int64_t> dn_sabit;              /* sabit olan deger numaralari */
        std::map<int, int> tutan;                     /* deger numarasi -> o degeri tutan yazmac */
        std::map<std::tuple<int, int, int, int, int64_t>, int> tablo;   /* (op, tip, dn1, dn2, ek) -> dn */
        auto dn = [&](const Isl &i) {
            if (i.sabit()) {
                if (!sabit_dn.count(i.s)) { sabit_dn[i.s] = sonraki; dn_sabit[sonraki++] = i.s; }
                return sabit_dn[i.s];
            }
            if (!yazmac_dn.count(i.r)) { yazmac_dn[i.r] = sonraki; tutan[sonraki++] = i.r; }
            return yazmac_dn[i.r];
        };
        auto tanimla = [&](int h, int d) {           /* h artik d'yi tutuyor; eski degerini tutmuyor */
            if (yazmac_dn.count(h) && tutan.count(yazmac_dn[h]) && tutan[yazmac_dn[h]] == h) tutan.erase(yazmac_dn[h]);
            yazmac_dn[h] = d;
            if (!tutan.count(d) && !dn_sabit.count(d)) tutan[d] = h;
        };
        for (auto &k : bp->k) {
            /* islenenler: sabit oldugu bilinenleri sabitle degistir */
            if (k.op != Op::phi)
                for (auto &i : k.a)
                    if (!i.sabit() && yazmac_dn.count(i.r) && dn_sabit.count(yazmac_dn[i.r])) i = Isl::S(dn_sabit[yazmac_dn[i.r]]);
            if (k.op == Op::sakla || k.op == Op::blokkopya || k.op == Op::sifirla || k.op == Op::cagir) {
                bellek_surumu++;                      /* bellek degisti: eski yuklemeler gecersiz */
                if (k.op == Op::sakla)               /* sakladigimiz degeri hemen geri yuklersek ayni deger */
                    tablo[{(int)Op::yukle, (int)k.tip, dn(k.a[0]), -1, bellek_surumu}] = dn(k.a[1]);
            }
            if (k.h < 0) continue;
            if (k.op == Op::kopya) { tanimla(k.h, dn(k.a[0])); continue; }
            bool hesap = katlanabilir_mi(k.op) || k.op == Op::yukle || k.op == Op::global || k.op == Op::cerceve;
            if (!hesap) { tanimla(k.h, sonraki++); continue; }
            /* sabit katlama */
            if (katlanabilir_mi(k.op)) {
                int64_t x[2]; bool hepsi = true;
                for (size_t j = 0; j < k.a.size(); j++) { hepsi &= k.a[j].sabit(); x[j] = k.a[j].s; }
                int64_t r;
                if (hepsi && katla(k, x, r)) { kopyaya_cevir(k, Isl::S(r)); degisen++; tanimla(k.h, dn(Isl::S(r))); continue; }
            }
            int d1 = k.a.size() > 0 ? dn(k.a[0]) : -1, d2 = k.a.size() > 1 ? dn(k.a[1]) : -1;
            if (degismeli(k.op) && d1 > d2) std::swap(d1, d2);
            int64_t ek = k.op == Op::yukle ? bellek_surumu : k.k;
            auto anahtar = std::make_tuple((int)k.op, (int)k.tip, d1, d2, ek);
            auto it = tablo.find(anahtar);
            if (it != tablo.end() && (dn_sabit.count(it->second) || tutan.count(it->second))) {
                Isl v = dn_sabit.count(it->second) ? Isl::S(dn_sabit[it->second]) : Isl::Y(tutan[it->second]);
                if (gecis_izi) fprintf(stderr, "  lvn B%d: %-30s -> %s\n", bp->no, komut_yaz(f, k).c_str(), isl_yaz(f, v).c_str());
                kopyaya_cevir(k, v);
                degisen++;
                tanimla(k.h, it->second);
            } else {
                int d = sonraki++;
                tablo[anahtar] = d;
                tanimla(k.h, d);
            }
        }
    }
    return degisen;
}
```

</details>

<details>
<summary>gozetleme.cpp</summary>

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

</details>

<details>
<summary>sccp.cpp</summary>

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

</details>

<details>
<summary>dce.cpp</summary>

```cpp
/* dce.cpp: olu kod eliminasyonu ve CFG sadelestirme (Ders 16.13).
   dce: sonucu hic okunmayan yan etkisiz komutlari siler (tekrar tekrar).
   adce: tersinden calisir: yalnizca "gerekli" olduklari kanitlananlari tutar (Cytron ve digerleri
         1991; Cooper ve Torczon, Bolum 10.2). Bir dal, ancak ona kontrol bagimli canli bir komut
         varsa canlidir; kontrol bagimliligi sonra-baskinlik sinirindan gelir.
   cfg_sade: bos bloklari, gereksiz dallari ve tek kenarla bagli blok ciftlerini temizler. */
#include <cstdio>
#include <map>
#include <set>
#include "dominator.h"
#include "gecis.h"
#include "opt.h"

/* ---- 1. basit olu kod: kullanimi olmayan tanimlar ---- */
int dce(Fonksiyon &f) {
    int silinen = 0;
    for (bool degisti = true; degisti;) {
        degisti = false;
        std::vector<int> kullanim(f.yz.size(), 0);
        for (auto &b : f.bloklar) for (auto &k : b->k) for (int u : kullanimlar(k)) kullanim[u]++;
        for (auto &b : f.bloklar) {
            size_t once = b->k.size();
            std::erase_if(b->k, [&](const Komut &k) {
                return k.h >= 0 && !kullanim[k.h] && !yan_etkili_mi(k.op);
            });
            silinen += (int)(once - b->k.size());
            degisti |= once != b->k.size();
        }
    }
    return silinen;
}

/* ---- 2. agresif olu kod (SSA): isaretle ve supur ---- */
int adce(Fonksiyon &f) {
    if (!f.ssa) { fprintf(stderr, "adce: once SSA gerekli\n"); return 0; }
    Baskinlik pd = baskinlik(f, true);
    std::map<int, std::pair<Blok *, Komut *>> tanim;
    for (auto &b : f.bloklar) for (auto &k : b->k) if (k.h >= 0) tanim[k.h] = {b.get(), &k};
    std::set<const Komut *> canli;
    std::set<Blok *> canli_blok;
    std::vector<std::pair<Blok *, Komut *>> is;
    auto isaretle = [&](Blok *b, Komut *k) {
        if (canli.insert(k).second) { is.push_back({b, k}); canli_blok.insert(b); }
    };
    for (auto &b : f.bloklar)                       /* kritik komutlar: disari gorunen etkiler */
        for (auto &k : b->k)
            if (k.op == Op::sakla || k.op == Op::blokkopya || k.op == Op::sifirla || k.op == Op::cagir || k.op == Op::don)
                isaretle(b.get(), &k);
    for (;;) {
        while (!is.empty()) {
            auto [b, k] = is.back(); is.pop_back();
            for (int u : kullanimlar(*k))            /* islenenlerin tanimlari */
                if (tanim.count(u)) isaretle(tanim[u].first, tanim[u].second);
            if (k->op == Op::phi)                    /* degerin geldigi kenarlar */
                for (Blok *o : k->b) isaretle(o, &o->sonlandirici());
            for (Blok *c : pd.siniri(b))             /* bu bloga karar veren dallar */
                if (c) isaretle(c, &c->sonlandirici());
        }
        /* canli olmayan bir dal, en yakin canli sonra-baskinina atlayacak. O blokta canli bir phi varsa ya da
           yoksa (sonsuz dongu), dali canli say ve isaretlemeye devam et. */
        bool ek = false;
        for (auto &b : f.bloklar) {
            Komut &s = b->sonlandirici();
            if (s.op != Op::dal || canli.count(&s)) continue;
            Blok *t = pd.anlik(b.get());
            while (t && !canli_blok.count(t)) t = pd.anlik(t);
            bool canli_phi = false;               /* canli olmayan phi'ler zaten silinecek */
            if (t) for (auto &k : t->k) canli_phi |= k.op == Op::phi && canli.count(&k);
            if (!t || canli_phi) { isaretle(b.get(), &s); ek = true; }
        }
        if (!ek) break;
    }
    /* supur */
    int silinen = 0;
    for (auto &b : f.bloklar) {
        Komut &s = b->sonlandirici();
        if (s.op == Op::dal && !canli.count(&s)) {
            Blok *t = pd.anlik(b.get());
            while (!canli_blok.count(t)) t = pd.anlik(t);
            for (Blok *eski : s.b) if (eski != t) phi_kenar_sil(eski, b.get());
            s.op = Op::atla; s.a.clear(); s.b = {t};
            canli.insert(&s);
            silinen++;
        }
        size_t once = b->k.size();
        std::erase_if(b->k, [&](const Komut &k) { return !sonlandirici_mi(k.op) && !canli.count(&k); });
        silinen += (int)(once - b->k.size());
    }
    kenarlari_yenile(f);
    ulasilmazlari_sil(f);
    return silinen;
}

/* ---- 3. CFG sadelestirme (Cooper ve Torczon'un "Clean" algoritmasi) ---- */
static void hedef_degistir(Blok *b, Blok *eski, Blok *yeni) {
    Komut &s = b->sonlandirici();
    for (auto &h : s.b) if (h == eski) h = yeni;
    if (s.op == Op::dal && s.b[0] == s.b[1]) { s.op = Op::atla; s.a.clear(); s.b.pop_back(); }
}

int cfg_sade(Fonksiyon &f) {
    int n = 0;
    for (bool degisti = true; degisti;) {
        degisti = false;
        auto sira = ters_sonsira(f);
        for (auto it = sira.rbegin(); it != sira.rend() && !degisti; ++it) {   /* sonsira */
            Blok *b = *it;
            Komut &s = b->sonlandirici();
            /* a. sabit kosullu dal -> atlama */
            if (s.op == Op::dal && s.a[0].sabit()) {
                Blok *giden = s.a[0].s ? s.b[0] : s.b[1], *gitmeyen = s.a[0].s ? s.b[1] : s.b[0];
                phi_kenar_sil(gitmeyen, b);
                s.op = Op::atla; s.a.clear(); s.b = {giden};
                degisti = true; break;
            }
            if (s.op != Op::atla) continue;
            Blok *t = s.b[0];
            /* b. bos blok: yalnizca "atla t" iceren b'nin onculleri dogrudan t'ye gitsin */
            if (b->k.size() == 1 && b != f.giris() && t != b) {
                bool uygun = !b->onc.empty();
                for (Blok *p : b->onc) {
                    for (Blok *x : p->son) uygun &= x != t;   /* p zaten t'ye gidiyorsa phi bozulur */
                    uygun &= p != b;
                }
                if (uygun) {
                    for (auto &k : t->k) {              /* t'nin phi'lerinde b'nin girisi her oncul icin */
                        if (k.op != Op::phi) break;
                        size_t j = 0;
                        while (k.b[j] != b) j++;
                        Isl v = k.a[j];
                        k.a.erase(k.a.begin() + j); k.b.erase(k.b.begin() + j);
                        for (Blok *p : b->onc) { k.a.push_back(v); k.b.push_back(p); }
                    }
                    for (Blok *p : std::vector<Blok *>(b->onc)) hedef_degistir(p, b, t);
                    kenarlari_yenile(f);
                    degisti = true; break;
                }
            }
            /* c. birlestirme: b'nin tek ardili t, t'nin tek onculu b */
            if (t != b && t != f.giris() && t->onc.size() == 1) {
                b->k.pop_back();
                for (auto &k : t->k) {
                    if (k.op == Op::phi) { k.op = Op::kopya; k.b.clear(); }   /* tek girisli phi bir kopya */
                    b->k.push_back(k);
                }
                for (Blok *x : t->son)
                    for (auto &k : x->k) {
                        if (k.op != Op::phi) break;
                        for (auto &o : k.b) if (o == t) o = b;
                    }
                Komut bos(Op::don); bos.a = {Isl::S(0)};
                t->k = {bos};                        /* t artik ulasilamaz; silinecek */
                kenarlari_yenile(f);
                degisti = true; break;
            }
        }
        if (degisti) { n++; ulasilmazlari_sil(f); }
    }
    return n;
}
```

</details>

<details>
<summary>gvn.cpp</summary>

```cpp
/* gvn.cpp: baskinlik agacina dayali deger numaralandirma (Briggs, Cooper ve Simpson 1997; Ders 16.14).
   LVN'nin tablosu bir blokla sinirliydi; burada tablo baskinlik agacinda iner: bir blok, kendisine
   baskin olan her blogun hesapladiklarini gorur. SSA sayesinde bir yazmacin degeri hic degismez,
   bu yuzden "hala ayni degeri tutuyor mu" sorusu kalkar. */
#include <cstdio>
#include <functional>
#include <map>
#include <tuple>
#include "dominator.h"
#include "gecis.h"
#include "opt.h"

int gvn(Fonksiyon &f) {
    if (!f.ssa) { fprintf(stderr, "gvn: once SSA gerekli\n"); return 0; }
    Baskinlik d = baskinlik(f);
    using Anahtar = std::tuple<int, int, int64_t, int64_t, int64_t, int64_t>;   /* op, tip, sabit mi, isl1, isl2, k */
    std::map<Anahtar, Isl> tablo;
    std::map<std::string, Isl> phi_tablo;           /* "blok: islenen@oncul, ..." -> phi */
    std::vector<Isl> temsil(f.yz.size());
    for (size_t r = 0; r < temsil.size(); r++) temsil[r] = Isl::Y((int)r);
    auto T = [&](Isl i) { return i.sabit() ? i : temsil[i.r]; };
    auto anahtar = [](const Komut &k, Isl a, Isl b) {
        auto kod = [](Isl i) { return std::make_pair<int64_t, int64_t>(i.sabit() ? 1 : 0, i.sabit() ? i.s : i.r); };
        auto [s1, v1] = kod(a);
        auto [s2, v2] = kod(b);
        if ((k.op == Op::topla || k.op == Op::carp || k.op == Op::ve || k.op == Op::veya || k.op == Op::xveya ||
             k.op == Op::esit || k.op == Op::esitd) && std::make_pair(s1, v1) > std::make_pair(s2, v2)) {
            std::swap(s1, s2); std::swap(v1, v2);
        }
        return Anahtar{(int)k.op, (int)k.tip, s1 * 2 + s2, v1, v2, k.k};
    };
    int n = 0;
    auto degistir = [&](Blok *b, Komut &k, Isl v, const char *neden) {
        if (gecis_izi) fprintf(stderr, "  B%-3d %-34s -> %-8s (%s)\n", b->no, komut_yaz(f, k).c_str(), isl_yaz(f, v).c_str(), neden);
        temsil[k.h] = v;
        k.op = Op::kopya; k.a = {v}; k.b.clear();
        n++;
    };
    std::function<void(Blok *)> dolas = [&](Blok *b) {
        std::vector<Anahtar> eklenen;
        std::vector<std::string> eklenen_phi;
        for (auto &k : b->k) {
            if (k.op == Op::phi) {
                bool hepsi_ayni = true;
                for (auto &i : k.a) hepsi_ayni &= T(i) == T(k.a[0]) || (!T(i).sabit() && T(i).r == k.h);
                if (hepsi_ayni && !(!T(k.a[0]).sabit() && T(k.a[0]).r == k.h)) { degistir(b, k, T(k.a[0]), "anlamsiz phi"); continue; }
                /* ayni bloktaki ayni islenenli phi: anahtar blok no + islenenler */
                std::string s = std::to_string(b->no) + ":";
                for (size_t j = 0; j < k.a.size(); j++) s += isl_yaz(f, T(k.a[j])) + "@" + std::to_string(k.b[j]->no) + ",";
                auto it = phi_tablo.find(s);
                if (it != phi_tablo.end()) { degistir(b, k, it->second, "ayni phi"); continue; }
                phi_tablo[s] = Isl::Y(k.h); eklenen_phi.push_back(s);
                continue;
            }
            for (auto &i : k.a) i = T(i);
            if (k.h < 0) continue;
            if (k.op == Op::kopya) { temsil[k.h] = k.a[0]; continue; }
            if (!katlanabilir_mi(k.op) && k.op != Op::global && k.op != Op::cerceve) continue;
            if (katlanabilir_mi(k.op)) {
                int64_t x[2]; bool hepsi = true; int64_t r;
                for (size_t j = 0; j < k.a.size(); j++) { hepsi &= k.a[j].sabit(); x[j] = k.a[j].s; }
                if (hepsi && katla(k, x, r)) { degistir(b, k, Isl::S(r), "sabit"); continue; }
            }
            Anahtar a = anahtar(k, k.a.size() > 0 ? k.a[0] : Isl::S(0), k.a.size() > 1 ? k.a[1] : Isl::S(0));
            auto it = tablo.find(a);
            if (it != tablo.end()) { degistir(b, k, it->second, "baskin blokta hesaplanmis"); continue; }
            tablo[a] = Isl::Y(k.h); eklenen.push_back(a);
        }
        for (Blok *s : b->son)                       /* ardillarin phi'lerinde bu bloktan gelen islenen */
            for (auto &k : s->k) {
                if (k.op != Op::phi) break;
                for (size_t j = 0; j < k.b.size(); j++) if (k.b[j] == b) k.a[j] = T(k.a[j]);
            }
        for (Blok *c : d.cocuklari(b)) dolas(c);
        for (auto &a : eklenen) tablo.erase(a);      /* kapsami kapat */
        for (auto &a : eklenen_phi) phi_tablo.erase(a);
    };
    dolas(f.giris());
    /* geriye kalan butun kullanimlar temsilcilere */
    for (auto &b : f.bloklar) for (auto &k : b->k) for (auto &i : k.a) i = T(i);
    phileri_basa_al(f);
    return n;
}
```

</details>

<details>
<summary>dongu.cpp</summary>

```cpp
/* dongu.cpp: dongu analizi (Ders 16.15) ve dongu optimizasyonlari (Ders 16.16, 16.17).
   Dogal dongu: bir geri kenar n -> h (h, n'ye baskin) ve h'ye n'den, h'den gecmeden ulasan bloklar. */
#include <algorithm>
#include <cstdio>
#include <functional>
#include <map>
#include <set>
#include "dongu.h"
#include "gecis.h"
#include "opt.h"
#include "ssa.h"

/* ---- 1. donguleri bulma ---- */
DonguBilgisi donguleri_bul(Fonksiyon &f, const Baskinlik &d) {
    DonguBilgisi db;
    std::map<Blok *, Dongu *> basliga_gore;
    for (auto &b : f.bloklar)
        for (Blok *s : b->son) {
            if (!d.baskin(s, b.get())) continue;     /* geri kenar: hedef kaynaga baskin */
            Dongu *L = basliga_gore[s];
            if (!L) {
                db.donguler.push_back(std::make_unique<Dongu>());
                L = basliga_gore[s] = db.donguler.back().get();
                L->baslik = s;
                L->govde.insert(s);
            }
            L->arka.push_back(b.get());
            std::vector<Blok *> yigin = {b.get()};   /* geriye dogru, baslikta durarak */
            while (!yigin.empty()) {
                Blok *x = yigin.back(); yigin.pop_back();
                if (!L->govde.insert(x).second) continue;
                for (Blok *o : x->onc) yigin.push_back(o);
            }
        }
    /* ic ice gecme: bir dongunun disi, onu iceren en kucuk dongu */
    std::sort(db.donguler.begin(), db.donguler.end(), [](auto &a, auto &b) { return a->govde.size() < b->govde.size(); });
    for (size_t i = 0; i < db.donguler.size(); i++)
        for (size_t j = i + 1; j < db.donguler.size(); j++)
            if (db.donguler[j]->govde.count(db.donguler[i]->baslik)) {
                db.donguler[i]->dis = db.donguler[j].get();
                db.donguler[j]->en_ic = false;
                break;
            }
    for (auto &L : db.donguler) {
        L->derinlik = 1;
        for (Dongu *x = L->dis; x; x = x->dis) L->derinlik++;
        Blok *tek = nullptr; int disaridan = 0;
        for (Blok *o : L->baslik->onc) if (!L->govde.count(o)) { tek = o; disaridan++; }
        if (disaridan == 1 && tek->son.size() == 1) L->onbaslik = tek;
    }
    /* indirgenemezlik: DFS'te yigindaki bir ataya donen ama geri kenar olmayan kenar */
    std::set<Blok *> yolda, gorulen;
    std::function<void(Blok *)> dfs = [&](Blok *b) {
        gorulen.insert(b); yolda.insert(b);
        for (Blok *s : b->son) {
            if (yolda.count(s) && !d.baskin(s, b)) db.indirgenemez++;
            else if (!gorulen.count(s)) dfs(s);
        }
        yolda.erase(b);
    };
    dfs(f.giris());
    return db;
}

static std::string bloklar_yaz(const std::set<Blok *> &s) {
    std::vector<int> v;
    for (Blok *b : s) v.push_back(b->no);
    std::sort(v.begin(), v.end());
    std::string r;
    for (int x : v) r += (r.empty() ? "B" : " B") + std::to_string(x);
    return r;
}

void dongu_yaz(Fonksiyon &f) {
    Baskinlik d = baskinlik(f);
    DonguBilgisi db = donguleri_bul(f, d);
    printf("donguler: %s\n", f.s->ad);
    for (auto it = db.donguler.rbegin(); it != db.donguler.rend(); ++it) {
        Dongu *L = it->get();
        std::set<Blok *> cikis;
        for (Blok *b : L->govde) for (Blok *s : b->son) if (!L->govde.count(s)) cikis.insert(s);
        std::string arka;
        for (Blok *a : L->arka) arka += " B" + std::to_string(a->no) + "->B" + std::to_string(L->baslik->no);
        printf("  %*sbaslik B%d, derinlik %d, govde {%s}\n", 2 * (L->derinlik - 1), "", L->baslik->no, L->derinlik, bloklar_yaz(L->govde).c_str());
        printf("  %*s  geri kenar:%s, cikis {%s}, onbaslik %s\n", 2 * (L->derinlik - 1), "", arka.c_str(),
               bloklar_yaz(cikis).c_str(), L->onbaslik ? ("B" + std::to_string(L->onbaslik->no)).c_str() : "yok");
    }
    if (db.indirgenemez) printf("  indirgenemez kenar sayisi: %d\n", db.indirgenemez);
}

/* ---- 2. onbaslik: dongunun disindan gelen butun kenarlar tek bir bloktan gelsin ---- */
int onbaslik(Fonksiyon &f) {
    int n = 0;
    for (bool degisti = true; degisti;) {
        degisti = false;
        Baskinlik d = baskinlik(f);
        DonguBilgisi db = donguleri_bul(f, d);
        for (auto &L : db.donguler) {
            if (L->onbaslik) continue;
            Blok *h = L->baslik, *p = f.yeni_blok();
            std::vector<Blok *> dis;
            for (Blok *o : h->onc) if (!L->govde.count(o)) dis.push_back(o);
            Komut a(Op::atla); a.b = {h};
            p->k.push_back(a);
            for (auto &k : h->k) {                   /* phi'lerin disaridan gelen girisleri onbaslikta birlesir */
                if (k.op != Op::phi) break;
                Komut yeni(Op::phi);
                yeni.tip = k.tip; yeni.k = k.k;
                for (size_t j = 0; j < k.b.size(); j++)
                    if (!L->govde.count(k.b[j])) { yeni.a.push_back(k.a[j]); yeni.b.push_back(k.b[j]); k.b.erase(k.b.begin() + j); k.a.erase(k.a.begin() + j); j--; }
                Isl v = yeni.a.empty() ? Isl::S(0) : yeni.a[0];
                if (yeni.a.size() > 1) {
                    yeni.h = f.yeni_yazmac(f.yz[k.h].ad + "'", k.tip);
                    p->k.insert(p->k.end() - 1, yeni);
                    v = Isl::Y(yeni.h);
                }
                k.a.push_back(v); k.b.push_back(p);
            }
            for (Blok *o : dis)
                for (auto &x : o->sonlandirici().b) if (x == h) x = p;
            kenarlari_yenile(f);
            n++; degisti = true;
            break;
        }
    }
    return n;
}

/* ---- 3. dongu degismezlerini disari alma (LICM) ---- */
int licm(Fonksiyon &f) {
    if (!f.ssa) { fprintf(stderr, "licm: once SSA gerekli\n"); return 0; }
    onbaslik(f);
    Baskinlik d = baskinlik(f);
    DonguBilgisi db = donguleri_bul(f, d);
    int n = 0;
    for (auto &L : db.donguler) {                    /* en icten disa: ic dongunun tasidigi, dis dongude yeniden aday */
        std::map<int, Blok *> tanim_blogu;
        for (auto &b : f.bloklar) for (auto &k : b->k) if (k.h >= 0) tanim_blogu[k.h] = b.get();
        auto sira = ters_sonsira(f);
        std::set<int> degismez;
        std::vector<Komut> tasinan;
        for (bool degisti = true; degisti;) {
            degisti = false;
            for (Blok *b : sira) {
                if (!L->govde.count(b)) continue;
                for (auto &k : b->k) {
                    if (k.h < 0 || degismez.count(k.h) || !saf_mi(k)) continue;
                    bool hepsi = true;
                    for (int u : kullanimlar(k))
                        hepsi &= !L->govde.count(tanim_blogu[u]) || degismez.count(u);
                    if (!hepsi) continue;
                    degismez.insert(k.h);
                    tasinan.push_back(k);
                    if (gecis_izi) fprintf(stderr, "  B%d -> B%d: %s\n", b->no, L->onbaslik->no, komut_yaz(f, k).c_str());
                    degisti = true;
                }
            }
        }
        for (auto &b : f.bloklar)
            if (L->govde.count(b.get())) std::erase_if(b->k, [&](const Komut &k) { return k.h >= 0 && degismez.count(k.h); });
        for (auto &k : tasinan) L->onbaslik->k.insert(L->onbaslik->k.end() - 1, k);
        n += (int)tasinan.size();
    }
    return n;
}

/* ---- 4. induksiyon degiskenleri ve guc azaltma ---- */
struct IV { Isl bas; int64_t adim; IT tip; };   /* her turda adim kadar artan, ilk degeri bas */

int guc_azalt(Fonksiyon &f) {
    if (!f.ssa) { fprintf(stderr, "guc-azalt: once SSA gerekli\n"); return 0; }
    onbaslik(f);
    Baskinlik d = baskinlik(f);
    DonguBilgisi db = donguleri_bul(f, d);
    int n = 0;
    for (auto &L : db.donguler) {
        if (L->arka.size() != 1) continue;
        Blok *h = L->baslik, *arka = L->arka[0], *on = L->onbaslik;
        std::map<int, Komut *> tanim;
        std::map<int, Blok *> tanim_blogu;
        for (auto &b : f.bloklar) for (auto &k : b->k) if (k.h >= 0) { tanim[k.h] = &k; tanim_blogu[k.h] = b.get(); }
        auto degismez = [&](Isl i) { return i.sabit() || !L->govde.count(tanim_blogu[i.r]); };
        /* temel IV: i = phi(bas, i + c), isaretli tipte (isaretli tasma tanimsiz: sarmayi dusunmemize gerek yok) */
        std::map<int, IV> iv;
        std::set<int> artirma;                       /* IV'lerin kendi artirmalari: yeniden aday degiller */
        for (auto &k : h->k) {
            if (k.op != Op::phi || k.a.size() != 2 || (k.tip != IT::i32 && k.tip != IT::i64)) continue;
            int ic = k.b[0] == arka ? 0 : 1;
            Isl sonraki = k.a[ic], bas = k.a[1 - ic];
            if (sonraki.sabit() || !tanim.count(sonraki.r)) continue;
            Komut *t = tanim[sonraki.r];
            if ((t->op != Op::topla && t->op != Op::cikar) || t->a[0].sabit() || t->a[0].r != k.h || !t->a[1].sabit()) continue;
            iv[k.h] = {bas, t->op == Op::topla ? t->a[1].s : -t->a[1].s, k.tip};
            artirma.insert(sonraki.r);
            if (gecis_izi) fprintf(stderr, "  temel IV %s: bas %s, adim %lld\n", f.yazmac_adi(k.h).c_str(), isl_yaz(f, bas).c_str(), (long long)iv[k.h].adim);
        }
        /* turetilmis IV: j = i * c, j = i << c, j = x + i (x degismez). Her biri yeni bir phi'ye donusur. */
        auto on_komut = [&](Op op, IT tip, Isl a, Isl b) -> Isl {   /* onbaslikta hesapla (sabitse katla) */
            Komut k(op); k.tip = tip; k.a = {a, b};
            int64_t x[2] = {a.s, b.s}, r;
            if (a.sabit() && b.sabit() && katla(k, x, r)) return Isl::S(r);
            k.h = f.yeni_yazmac("on" + std::to_string(f.yz.size()), tip);
            on->k.insert(on->k.end() - 1, k);
            return Isl::Y(k.h);
        };
        for (bool degisti = true; degisti;) {
            degisti = false;
            for (Blok *b : std::vector<Blok *>(L->govde.begin(), L->govde.end())) {
                for (auto &k : b->k) {
                    if (k.h < 0 || iv.count(k.h) || artirma.count(k.h)) continue;
                    IV yeni; bool oldu = false;
                    if ((k.op == Op::carp || k.op == Op::sola) && !k.a[0].sabit() && iv.count(k.a[0].r) && k.a[1].sabit()) {
                        IV &i = iv[k.a[0].r];
                        int64_t c = k.op == Op::carp ? k.a[1].s : (int64_t)1 << k.a[1].s;
                        yeni = {on_komut(Op::carp, k.tip, i.bas, Isl::S(c)), i.adim * c, k.tip};
                        oldu = true;
                    } else if (k.op == Op::topla) {
                        for (int s = 0; s < 2 && !oldu; s++) {
                            Isl a = k.a[s], x = k.a[1 - s];
                            if (a.sabit() || !iv.count(a.r) || !degismez(x)) continue;
                            if (x.sabit() && k.tip != IT::ptr) continue;   /* i + c: kazanc yok */
                            IV &i = iv[a.r];
                            yeni = {on_komut(Op::topla, k.tip, i.bas, x), i.adim, k.tip};
                            oldu = true;
                        }
                    }
                    if (!oldu) continue;
                    /* yeni phi: j = phi(bas, j + adim); artirma arka blogun sonunda. Once k'yi degistir:
                       phi ve artirma eklenince blok vektorleri yer degistirebilir. */
                    int eski = k.h;
                    std::string metin = gecis_izi ? komut_yaz(f, k) : "";
                    int j = f.yeni_yazmac(f.yazmac_adi(eski) + "'", k.tip), jn = f.yeni_yazmac(f.yazmac_adi(eski) + "''", k.tip);
                    IT tip = k.tip;
                    k.op = Op::kopya; k.a = {Isl::Y(j)};
                    Komut phi(Op::phi); phi.h = j; phi.tip = tip;
                    for (Blok *o : h->onc) { phi.a.push_back(o == arka ? Isl::Y(jn) : yeni.bas); phi.b.push_back(o); }
                    h->k.insert(h->k.begin(), phi);
                    Komut art(Op::topla); art.h = jn; art.tip = tip; art.a = {Isl::Y(j), Isl::S(yeni.adim)};
                    arka->k.insert(arka->k.end() - 1, art);
                    if (gecis_izi) fprintf(stderr, "  guc azaltma: %-28s -> %s = phi(%s, %s + %lld)\n", metin.c_str(),
                                           f.yazmac_adi(j).c_str(), isl_yaz(f, yeni.bas).c_str(), f.yazmac_adi(j).c_str(), (long long)yeni.adim);
                    iv[eski] = yeni; iv[j] = yeni;
                    artirma.insert(jn);
                    n++; degisti = true;
                    goto yeniden;                    /* bloklarin komut listeleri degisti */
                }
            }
        yeniden:;
        }
    }
    return n;
}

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

</details>

<details>
<summary>takma.cpp</summary>

```cpp
/* takma.cpp: isaretci (takma ad) analizi (Ders 16.20). Butun program icin, baglam ve akisa duyarsiz:
   Andersen (1994): kapsama kisitlari, her atama pts(h) >= pts(a).
   Steensgaard (1996): esitlik kisitlari, birlestir-bul ile; neredeyse dogrusal zamanda ama daha kaba.
   Soyut nesneler: cercevedeki her yuva, her global, her malloc cagrisi (cagri yeri basina bir nesne). */
#include <cstdio>
#include <functional>
#include <map>
#include <set>
#include "gecis.h"
#include "opt.h"

/* ---- kisitlari_topla: IR'dan adres, kopya, yukleme ve saklama kisitlari ---- */
struct Kisitlar {
    std::vector<std::string> ad;                    /* dugumler: yazmaclar ve nesneler */
    std::map<std::pair<int, int>, int> yazmac;      /* (fonksiyon no, yazmac) -> dugum */
    std::map<std::string, int> nesne;
    std::vector<std::pair<int, int>> adres, kopya, yukle, sakla;   /* h = &o, h = a, h = *a, *a = v */
    int dugum(const std::string &s) { ad.push_back(s); return (int)ad.size() - 1; }
};

static Kisitlar kisitlari_topla(Program &p) {
    Kisitlar K;
    auto Y = [&](Fonksiyon &f, int r) {
        auto a = std::make_pair(f.s->no, r);
        if (!K.yazmac.count(a)) K.yazmac[a] = K.dugum(std::string(f.s->ad) + ":" + f.yazmac_adi(r));
        return K.yazmac[a];
    };
    auto N = [&](const std::string &s) {
        if (!K.nesne.count(s)) K.nesne[s] = K.dugum(s);
        return K.nesne[s];
    };
    std::map<int, std::vector<int>> param_dugum, donus_dugum;   /* fonksiyon -> parametreler, dondurulenler */
    for (auto &fp : p.fonk) {
        if (!fp) continue;
        Fonksiyon &f = *fp;
        for (auto &b : f.bloklar)
            for (auto &k : b->k) {
                if (k.op == Op::param) { auto &v = param_dugum[f.s->no]; if ((int)v.size() <= k.k) v.resize(k.k + 1, -1); v[k.k] = Y(f, k.h); }
                if (k.op == Op::don && !k.a[0].sabit()) donus_dugum[f.s->no].push_back(Y(f, k.a[0].r));
            }
    }
    for (auto &fp : p.fonk) {
        if (!fp) continue;
        Fonksiyon &f = *fp;
        for (auto &b : f.bloklar)
            for (auto &k : b->k) {
                switch (k.op) {
                case Op::cerceve: K.adres.push_back({Y(f, k.h), N(std::string(f.s->ad) + ".cerceve+" + std::to_string(k.k))}); break;
                case Op::global: {
                    std::string ad = k.ad;
                    if (ad[0] != '"') ad = ad.substr(0, ad.find('+'));   /* alan duyarsiz: global[3] = global */
                    K.adres.push_back({Y(f, k.h), N("@" + ad)});
                    break;
                }
                case Op::yukle: K.yukle.push_back({Y(f, k.h), Y(f, k.a[0].r)}); break;
                case Op::sakla:
                    if (!k.a[1].sabit() && !k.a[0].sabit()) K.sakla.push_back({Y(f, k.a[0].r), Y(f, k.a[1].r)});
                    break;
                case Op::blokkopya: {                /* *a = *b: ara bir dugumle */
                    if (k.a[0].sabit() || k.a[1].sabit()) break;
                    int t = K.dugum("blokkopya");
                    K.yukle.push_back({t, Y(f, k.a[1].r)});
                    K.sakla.push_back({Y(f, k.a[0].r), t});
                    break;
                }
                case Op::cagir:
                    if (k.f->tur == SM_YERLESIK) {
                        if (!strcmp(k.f->ad, "malloc") && k.h >= 0)
                            K.adres.push_back({Y(f, k.h), N("malloc@" + std::string(f.s->ad) + ":B" + std::to_string(b->no))});
                        break;
                    }
                    for (size_t j = 0; j < k.a.size(); j++) {
                        auto &v = param_dugum[k.f->no];
                        if (!k.a[j].sabit() && j < v.size() && v[j] >= 0) K.kopya.push_back({v[j], Y(f, k.a[j].r)});
                    }
                    if (k.h >= 0) for (int d : donus_dugum[k.f->no]) K.kopya.push_back({Y(f, k.h), d});
                    break;
                default:
                    if (k.h < 0 || karsilastirma_mi(k.op) || k.op == Op::param) break;
                    for (int u : kullanimlar(k)) K.kopya.push_back({Y(f, k.h), Y(f, u)});   /* kopya, phi, p + i, donustur */
                }
            }
    }
    return K;
}

/* ---- Andersen: is listesiyle kapsama kisitlari ---- */
static std::vector<std::set<int>> andersen(const Kisitlar &K) {
    int n = (int)K.ad.size();
    std::vector<std::set<int>> pts(n), kenar(n);    /* kenar a -> h: pts(h) >= pts(a) */
    std::vector<std::vector<int>> yukleyen(n), saklayan(n);   /* a uzerinden yukleme/saklama yapan kisitlar */
    for (auto [h, o] : K.adres) pts[h].insert(o);
    for (auto [h, a] : K.kopya) kenar[a].insert(h);
    for (size_t j = 0; j < K.yukle.size(); j++) yukleyen[K.yukle[j].second].push_back((int)j);
    for (size_t j = 0; j < K.sakla.size(); j++) saklayan[K.sakla[j].first].push_back((int)j);
    std::vector<int> is;
    for (int v = 0; v < n; v++) if (!pts[v].empty()) is.push_back(v);
    auto ekle_kenar = [&](int a, int h) { if (kenar[a].insert(h).second && !pts[a].empty()) is.push_back(a); };
    while (!is.empty()) {
        int v = is.back(); is.pop_back();
        for (int o : std::set<int>(pts[v])) {       /* h = *v ve *v = w, v'nin gosterdigi her o icin */
            for (int j : yukleyen[v]) ekle_kenar(o, K.yukle[j].first);
            for (int j : saklayan[v]) ekle_kenar(K.sakla[j].second, o);
        }
        for (int h : kenar[v]) {
            size_t once = pts[h].size();
            pts[h].insert(pts[v].begin(), pts[v].end());
            if (pts[h].size() != once) is.push_back(h);
        }
    }
    return pts;
}

/* ---- Steensgaard: her dugumun tek bir "gosterdigi" sinifi; atamalar siniflari birlestirir ---- */
static std::vector<std::set<int>> steensgaard(const Kisitlar &K) {
    int n = (int)K.ad.size();
    std::vector<int> ata(n), gosterir(n, -1);
    for (int i = 0; i < n; i++) ata[i] = i;
    std::function<int(int)> bul = [&](int x) { return ata[x] == x ? x : ata[x] = bul(ata[x]); };
    std::function<void(int, int)> birlestir = [&](int a, int b) {
        a = bul(a); b = bul(b);
        if (a == b) return;
        ata[b] = a;
        int ga = gosterir[a], gb = gosterir[b];
        if (ga < 0) gosterir[a] = gb;
        else if (gb >= 0) birlestir(ga, gb);       /* ayni sinif, ayni gosterilen */
    };
    auto hedef = [&](int x) {                       /* x'in gosterdigi sinif (yoksa yeni bos bir sinif) */
        x = bul(x);
        if (gosterir[x] < 0) { ata.push_back((int)ata.size()); gosterir.push_back(-1); gosterir[x] = (int)ata.size() - 1; }
        return bul(gosterir[x]);
    };
    for (auto [h, o] : K.adres) birlestir(hedef(h), o);
    for (auto [h, a] : K.kopya) birlestir(hedef(h), hedef(a));
    for (auto [h, a] : K.yukle) birlestir(hedef(h), hedef(hedef(a)));
    for (auto [a, v] : K.sakla) birlestir(hedef(hedef(a)), hedef(v));
    std::vector<std::set<int>> pts(n);
    for (int v = 0; v < n; v++) {
        int g = gosterir[bul(v)];
        if (g < 0) continue;
        for (auto &[s, o] : K.nesne) if (bul(o) == bul(g)) pts[v].insert(o);
    }
    return pts;
}

void takma_yaz(Program &p) {
    Kisitlar K = kisitlari_topla(p);
    auto A = andersen(K), S = steensgaard(K);
    printf("kisitlar: %zu adres, %zu kopya, %zu yukleme, %zu saklama; %zu soyut nesne\n",
           K.adres.size(), K.kopya.size(), K.yukle.size(), K.sakla.size(), K.nesne.size());
    auto yaz = [&](const std::set<int> &s) {
        std::string r = "{";
        for (int o : s) r += (r.size() > 1 ? ", " : "") + K.ad[o];
        return r + "}";
    };
    /* bellek erisimlerinin adresleri ve ikili takma ad sorgulari */
    for (auto &fp : p.fonk) {
        if (!fp) continue;
        Fonksiyon &f = *fp;
        std::vector<std::pair<int, bool>> erisim;   /* (adres dugumu, yazma mi) */
        std::set<int> yazilan;
        for (auto &b : f.bloklar)
            for (auto &k : b->k)
                if ((k.op == Op::yukle || k.op == Op::sakla) && !k.a[0].sabit()) {
                    int v = K.yazmac[{f.s->no, k.a[0].r}];
                    erisim.push_back({v, k.op == Op::sakla});
                    if (yazilan.insert(v).second)
                        printf("  %-22s Andersen %-34s Steensgaard %s\n", K.ad[v].c_str(), yaz(A[v]).c_str(), yaz(S[v]).c_str());
                }
        int cift = 0, a_ortak = 0, s_ortak = 0;
        for (size_t i = 0; i < erisim.size(); i++)
            for (size_t j = i + 1; j < erisim.size(); j++) {
                if (!erisim[i].second && !erisim[j].second) continue;   /* iki okuma birbirini etkilemez */
                cift++;
                auto kesisir = [](const std::set<int> &x, const std::set<int> &y) {
                    for (int o : x) if (y.count(o)) return true;
                    return false;
                };
                a_ortak += kesisir(A[erisim[i].first], A[erisim[j].first]);
                s_ortak += kesisir(S[erisim[i].first], S[erisim[j].first]);
            }
        if (cift) printf("  %s: %d erisim cifti (en az biri yazma); takma ad olabilir: Andersen %d, Steensgaard %d\n",
                         f.s->ad, cift, a_ortak, s_ortak);
    }
}
```

</details>

<details>
<summary>prosedur.cpp</summary>

```cpp
/* prosedur.cpp: prosedurler arasi: cagri grafi ve satir ici acma (inlining) (Ders 16.21). */
#include <cstdio>
#include <algorithm>
#include <functional>
#include <map>
#include <set>
#include "gecis.h"
#include "opt.h"

/* ---- cagri grafi ve guclu bagli bilesenler (Tarjan, Ders 9) ---- */
struct CagriGrafi {
    std::map<int, std::vector<int>> cagirdiklari;   /* fonksiyon no -> cagirdiklari (tekrarli: cagri yeri basina) */
    std::vector<int> bilesen;                         /* fonksiyon no -> bilesen no; numaralar tersten topolojik */
    std::vector<bool> ozyinelemeli;
};

static CagriGrafi cagri_grafi(Program &p) {
    CagriGrafi g;
    int N = (int)p.fonk.size();
    for (auto &f : p.fonk) {
        if (!f) continue;
        for (auto &b : f->bloklar)
            for (auto &k : b->k)
                if (k.op == Op::cagir && k.f->tur != SM_YERLESIK) g.cagirdiklari[f->s->no].push_back(k.f->no);
    }
    g.bilesen.assign(N, -1); g.ozyinelemeli.assign(N, false);
    std::vector<int> sira(N, -1), dusuk(N, 0), yigin;
    std::vector<bool> yiginda(N, false);
    int sayac = 0, bn = 0;
    std::function<void(int)> tarjan = [&](int v) {
        sira[v] = dusuk[v] = sayac++;
        yigin.push_back(v); yiginda[v] = true;
        for (int w : g.cagirdiklari[v]) {
            if (sira[w] < 0) { tarjan(w); dusuk[v] = std::min(dusuk[v], dusuk[w]); }
            else if (yiginda[w]) dusuk[v] = std::min(dusuk[v], sira[w]);
        }
        if (dusuk[v] == sira[v]) {                  /* v bir bilesenin koku */
            std::vector<int> uye;
            int w;
            do { w = yigin.back(); yigin.pop_back(); yiginda[w] = false; g.bilesen[w] = bn; uye.push_back(w); } while (w != v);
            bool kendini = false;
            for (int x : g.cagirdiklari[v]) kendini |= x == v;
            for (int x : uye) g.ozyinelemeli[x] = uye.size() > 1 || kendini;
            bn++;
        }
    };
    for (int v = 0; v < N; v++) if (p.fonk[v] && sira[v] < 0) tarjan(v);
    return g;
}

void cagri_yaz(Program &p) {
    CagriGrafi g = cagri_grafi(p);
    std::map<int, std::vector<int>> bilesenler;
    for (size_t v = 0; v < p.fonk.size(); v++) if (p.fonk[v]) bilesenler[g.bilesen[v]].push_back((int)v);
    printf("cagri grafi (bilesenler tersten topolojik sirada: once cagrilanlar):\n");
    for (auto &[b, uye] : bilesenler) {
        for (int v : uye) {
            std::map<int, int> say;
            for (int w : g.cagirdiklari[v]) say[w]++;
            printf("  [%d] %-14s %4d komut%s ->", b, p.fonk[v]->s->ad, komut_sayisi(*p.fonk[v]), g.ozyinelemeli[v] ? ", ozyinelemeli" : "");
            for (auto [w, n] : say) printf(" %s%s", fonksiyonlar[w]->ad, n > 1 ? ("(" + std::to_string(n) + ")").c_str() : "");
            printf("\n");
        }
    }
}

/* ---- satir ici acma: SSA'ya girmeden once, cagrilanin bloklarini cagirana kopyala ---- */
static int ESIK = 30;                              /* bu kadar komuttan kucukler ya da tek yerden cagrilanlar */

static void cagriyi_ac(Fonksiyon &F, Blok *b, size_t j, Fonksiyon &G) {
    Komut cagri = b->k[j];
    /* 1. b'yi cagrinin oldugu yerden bol: devam blogu cagridan sonrakileri alir */
    Blok *devam = F.yeni_blok();
    devam->k.assign(b->k.begin() + j + 1, b->k.end());
    b->k.resize(j);
    /* 2. cagrilanin yazmaclari ve bloklari icin yeni kopyalar */
    std::vector<int> yz(G.yz.size());
    for (size_t r = 0; r < G.yz.size(); r++)
        yz[r] = F.yeni_yazmac(std::string(G.s->ad) + "." + G.yz[r].ad, G.yz[r].tip, G.yz[r].degisken);
    std::map<Blok *, Blok *> bl;
    for (auto &gb : G.bloklar) bl[gb.get()] = F.yeni_blok();
    int taban = (F.cerceve_boyu + 15) & ~15;        /* cagrilanin cercevesi cagiraninkinin ustune */
    if (G.cerceve_boyu) F.cerceve_boyu = taban + G.cerceve_boyu;
    for (auto &gb : G.bloklar) {
        Blok *y = bl[gb.get()];
        for (Komut k : gb->k) {
            for (auto &i : k.a) if (!i.sabit()) i.r = yz[i.r];
            if (k.h >= 0) k.h = yz[k.h];
            for (auto &x : k.b) x = bl[x];
            if (k.op == Op::param) { k.op = Op::kopya; k.a = {cagri.a[k.k]}; }
            if (k.op == Op::cerceve) k.k += taban;
            if (k.op == Op::don) {                  /* donus degeri cagrinin hedefine, sonra devam */
                if (cagri.h >= 0) { Komut c(Op::kopya); c.h = cagri.h; c.a = k.a; y->k.push_back(c); }
                k = Komut(Op::atla); k.b = {devam};
            }
            y->k.push_back(k);
        }
    }
    Komut a(Op::atla); a.b = {bl[G.giris()]};
    b->k.push_back(a);
    kenarlari_yenile(F);
}

int satir_ici(Program &p) {
    for (auto &f : p.fonk) if (f && f->ssa) { fprintf(stderr, "satir-ici: SSA'dan once calismali\n"); return 0; }
    CagriGrafi g = cagri_grafi(p);
    std::map<int, int> cagri_yeri;
    for (auto &[v, ws] : g.cagirdiklari) for (int w : ws) cagri_yeri[w]++;
    /* asagidan yukari: once yapraklar acilir, boylece bir fonksiyon kendi cagrilari acilmis haliyle kopyalanir */
    std::vector<int> sira;
    for (size_t v = 0; v < p.fonk.size(); v++) if (p.fonk[v]) sira.push_back((int)v);
    std::sort(sira.begin(), sira.end(), [&](int a, int b) { return g.bilesen[a] < g.bilesen[b]; });
    int n = 0;
    for (int v : sira) {
        Fonksiyon &F = *p.fonk[v];
        for (size_t bi = 0; bi < F.bloklar.size(); bi++) {
            Blok *b = F.bloklar[bi].get();
            for (size_t j = 0; j < b->k.size(); j++) {
                Komut &k = b->k[j];
                if (k.op != Op::cagir || k.f->tur == SM_YERLESIK || !p.fonk[k.f->no]) continue;
                Fonksiyon &G = *p.fonk[k.f->no];
                if (g.ozyinelemeli[G.s->no] || &G == &F) continue;
                int boy = komut_sayisi(G);
                if (boy > ESIK && cagri_yeri[G.s->no] > 1) continue;
                if (komut_sayisi(F) > 2000) continue;
                if (gecis_izi) fprintf(stderr, "  %s icinde %s acildi (%d komut, %d cagri yeri)\n", F.s->ad, G.s->ad, boy, cagri_yeri[G.s->no]);
                cagriyi_ac(F, b, j, G);
                n++;
                break;                               /* b bolundu; devam blogu sirasi gelince taranacak */
            }
        }
    }
    for (auto &f : p.fonk) if (f) ulasilmazlari_sil(*f);   /* hic donmeyen cagrilanin devam blogu */
    return n;
}
```

</details>

<details>
<summary>vektor.cpp</summary>

```cpp
/* vektor.cpp: kucuk bir dongu vektorlestirici (Ders 16.19). SSA'daki en ic donguler arasinda
   "a[i] = ifade(b[i], c[i], degismezler)" bicimindekileri bulur ve ARM NEON intrinsic'leriyle C kodu
   uretir: dortlu adimlarla vektor govde, ortusme denetimi ve kalanlar icin skaler dongu.
   Ders 11'de elle yazdigimiz intrinsic kodunu bu kez derleyici yaziyor. */
#include <cstdio>
#include <map>
#include <set>
#include "dongu.h"
#include "gecis.h"
#include "opt.h"

namespace {
struct Uretici {
    Fonksiyon &f;
    explicit Uretici(Fonksiyon &f_) : f(f_) {}
    std::map<int, Komut *> tanim;
    std::map<int, std::string> param_adi;           /* param yazmaci -> C'deki adi */
    int iv = -1;
    std::set<std::string> okunan;                    /* okunan diziler */
    std::string neden;                               /* vektorlestirilemiyorsa */
    std::vector<std::string> vsatir;                 /* vektor govdenin satirlari */
    std::map<int, std::string> vad;                  /* yazmac -> vektor degiskeni */
    int sayac = 0;

    /* adres = taban + i * 4 ise tabanin adini dondur */
    std::string dizi(Isl adr) {
        if (adr.sabit() || !tanim.count(adr.r)) return "";
        Komut *t = tanim[adr.r];
        if (t->op != Op::topla || t->tip != IT::ptr || t->a[0].sabit() || !param_adi.count(t->a[0].r) || t->a[1].sabit()) return "";
        Komut *c = tanim.count(t->a[1].r) ? tanim[t->a[1].r] : nullptr;
        if (!c || !(((c->op == Op::carp && c->a[1].s == 4) || (c->op == Op::sola && c->a[1].s == 2)) && c->a[1].sabit()) ||
            c->a[0].sabit() || c->a[0].r != iv) return "";
        return param_adi[t->a[0].r];
    }
    /* ifadeyi hem skaler C ifadesi hem vektor kodu olarak kur */
    std::string skaler(Isl x) {
        if (x.sabit()) return std::to_string(x.s);
        if (param_adi.count(x.r)) return param_adi[x.r];
        Komut *k = tanim[x.r];
        if (k->op == Op::yukle) return dizi(k->a[0]) + "[i]";
        static const std::map<Op, const char *> C = {{Op::topla, "+"}, {Op::cikar, "-"}, {Op::carp, "*"}, {Op::ve, "&"},
                                                     {Op::veya, "|"}, {Op::xveya, "^"}, {Op::sola, "<<"}, {Op::saga, ">>"}};
        return "(" + skaler(k->a[0]) + " " + C.at(k->op) + " " + skaler(k->a[1]) + ")";
    }
    std::string vektor(Isl x) {
        if (!x.sabit() && vad.count(x.r)) return vad[x.r];
        std::string ad = "v" + std::to_string(++sayac), satir;
        if (x.sabit() || param_adi.count(x.r)) satir = "vdupq_n_s32(" + skaler(x) + ")";   /* her seride ayni deger */
        else {
            Komut *k = tanim[x.r];
            if (k->op == Op::yukle) satir = "vld1q_s32(" + dizi(k->a[0]) + " + i)";
            else if (k->op == Op::sola || k->op == Op::saga)
                satir = std::string(k->op == Op::sola ? "vshlq_n_s32(" : "vshrq_n_s32(") + vektor(k->a[0]) + ", " + std::to_string(k->a[1].s) + ")";
            else {
                static const std::map<Op, const char *> V = {{Op::topla, "vaddq_s32"}, {Op::cikar, "vsubq_s32"}, {Op::carp, "vmulq_s32"},
                                                             {Op::ve, "vandq_s32"}, {Op::veya, "vorrq_s32"}, {Op::xveya, "veorq_s32"}};
                std::string a = vektor(k->a[0]), b = vektor(k->a[1]);
                satir = std::string(V.at(k->op)) + "(" + a + ", " + b + ")";
            }
        }
        vsatir.push_back("int32x4_t " + ad + " = " + satir + ";");
        if (!x.sabit()) vad[x.r] = ad;
        return ad;
    }
    /* ifade agaci vektorlestirilebilir mi? */
    bool uygun(Isl x, std::set<Blok *> &govde, std::map<int, Blok *> &blogu) {
        if (x.sabit()) return true;
        if (param_adi.count(x.r)) return true;       /* degismez parametre */
        if (!tanim.count(x.r) || !govde.count(blogu[x.r])) { neden = "dongu disinda tanimli parametre olmayan deger"; return false; }
        Komut *k = tanim[x.r];
        if (k->op == Op::yukle) {
            if (k->tip != IT::i32 || dizi(k->a[0]).empty()) { neden = "a[i] bicimli olmayan okuma, dongu tasimali bagimlilik olabilir"; return false; }
            okunan.insert(dizi(k->a[0]));
            return true;
        }
        if (k->tip != IT::i32) { neden = "int disi islem: " + komut_yaz(f, *k); return false; }
        if (k->op == Op::sola || k->op == Op::saga) {
            if (!k->a[1].sabit()) { neden = "degisken miktarda kaydirma"; return false; }
            return uygun(k->a[0], govde, blogu);
        }
        if (k->op != Op::topla && k->op != Op::cikar && k->op != Op::carp && k->op != Op::ve && k->op != Op::veya && k->op != Op::xveya) {
            neden = "vektor karsiligi olmayan islem: " + komut_yaz(f, *k);
            return false;
        }
        return uygun(k->a[0], govde, blogu) && uygun(k->a[1], govde, blogu);
    }
};
}

void vektor_yaz(Fonksiyon &f) {
    if (!f.ssa) { fprintf(stderr, "vektor: once -p=ssa,kopya\n"); return; }
    Baskinlik d = baskinlik(f);
    DonguBilgisi db = donguleri_bul(f, d);
    for (auto &L : db.donguler) {
        Uretici u{f};
        std::map<int, Blok *> blogu;
        for (auto &b : f.bloklar) for (auto &k : b->k) if (k.h >= 0) { u.tanim[k.h] = &k; blogu[k.h] = b.get(); }
        std::vector<std::string> param_adlari;
        for (Param *p = f.s->tip->paramlar; p; p = p->sonraki) param_adlari.push_back(p->ad);
        for (auto &b : f.bloklar) for (auto &k : b->k) if (k.op == Op::param) u.param_adi[k.h] = param_adlari[k.k];
        printf("%s: B%d'deki dongu: ", f.s->ad, L->baslik->no);
        /* 1. bicim: baslik + tek govde blogu, i = phi(0, i + 1), cikis i < n */
        Blok *h = L->baslik;
        if (!L->en_ic || L->govde.size() != 2 || L->arka.size() != 1) { printf("vektorlestirilemez (tek bloklu en ic dongu degil)\n"); continue; }
        Blok *g = L->arka[0];
        Komut &s = h->sonlandirici();
        Komut *kos = s.op == Op::dal && !s.a[0].sabit() ? u.tanim[s.a[0].r] : nullptr;
        if (!kos || kos->op != Op::kucuk || kos->a[0].sabit() || s.b[0] != g) { printf("vektorlestirilemez (cikis testi i < n degil)\n"); continue; }
        u.iv = kos->a[0].r;
        Komut *phi = u.tanim[u.iv], *art = nullptr;
        if (phi->op != Op::phi) { printf("vektorlestirilemez (sayac bir phi degil)\n"); continue; }
        Isl bas; bool tek_bas = phi->a.size() == 2;
        for (size_t j = 0; j < phi->a.size(); j++) {
            if (phi->b[j] == g) { if (!phi->a[j].sabit()) art = u.tanim[phi->a[j].r]; }
            else bas = phi->a[j];
        }
        tek_bas &= bas.sabit() || u.param_adi.count(bas.r);
        if (!tek_bas || !art || art->op != Op::topla || !(art->a[1] == Isl::S(1))) { printf("vektorlestirilemez (sayac 1'er artmiyor)\n"); continue; }
        std::string n = u.skaler(kos->a[1]);
        /* 2. govde: tek saklama, a[i] = ifade */
        Komut *sakla = nullptr; bool baska = false;
        for (auto &k : g->k) {
            if (k.op == Op::sakla) { baska |= sakla != nullptr; sakla = &k; }
            else if (k.op == Op::cagir || k.op == Op::blokkopya || k.op == Op::sifirla) baska = true;
        }
        if (!sakla || baska || sakla->tip != IT::i32 || u.dizi(sakla->a[0]).empty()) { printf("vektorlestirilemez (govde tek bir a[i] = ... saklamasi degil)\n"); continue; }
        if (!u.uygun(sakla->a[1], L->govde, blogu)) { printf("vektorlestirilemez (%s)\n", u.neden.c_str()); continue; }
        std::string hedef = u.dizi(sakla->a[0]);
        /* 3. bagimlilik: hedef dizi baska bir diziyle ortusurse vektor govde yanlis olur: calisma zamaninda denetle */
        std::vector<std::string> denetim;
        for (auto &o : u.okunan)
            if (o != hedef) denetim.push_back("(" + hedef + " + " + n + " <= " + o + " || " + o + " + " + n + " <= " + hedef + ")");
        std::string v = u.vektor(sakla->a[1]);
        printf("vektorlestirildi\n");
        printf("void %s_vek(", f.s->ad);
        for (Param *p = f.s->tip->paramlar; p; p = p->sonraki) {
            std::string t = tip_metni(p->tip);
            printf("%s%s%s%s", p == f.s->tip->paramlar ? "" : ", ", t.c_str(), t.back() == '*' ? "" : " ", p->ad);
        }
        printf(") {\n    int i = %s;\n", u.skaler(bas).c_str());
        std::string kosul;
        for (auto &x : denetim) kosul += (kosul.empty() ? "" : " && ") + x;
        std::string ic = "    ";
        if (!kosul.empty()) { printf("    if (%s) {   /* diziler ortusmuyor */\n", kosul.c_str()); ic = "        "; }
        printf("%sfor (; i + 4 <= %s; i += 4) {\n", ic.c_str(), n.c_str());
        for (auto &x : u.vsatir) printf("%s    %s\n", ic.c_str(), x.c_str());
        printf("%s    vst1q_s32(%s + i, %s);\n%s}\n", ic.c_str(), hedef.c_str(), v.c_str(), ic.c_str());
        if (!kosul.empty()) printf("    }\n");
        printf("    for (; i < %s; i++) %s[i] = %s;   /* kalanlar (ve ortusme): skaler */\n}\n", n.c_str(), hedef.c_str(), u.skaler(sakla->a[1]).c_str());
    }
}
```

</details>

### Test programları

<details>
<summary>testler/aritmetik.c</summary>

```c
#include <stdio.h>
/* Tamsayi donusumleri ve olagan aritmetik donusumler. Isaretli tasmadan (tanimsiz) kaciniyoruz. */
int main(void) {
    int a = -7, b = 2;
    unsigned u = 4000000000u;
    long l = 3000000000L;
    char c = 'A';
    printf("%d %d %d %d\n", a / b, a % b, -a / b, a % -b);
    printf("%u %u %u\n", u + u, u * 3u, 0u - 1u);
    printf("%d\n", -1 < 1u);                 /* -1, unsigned'a donusur: 0 */
    printf("%d\n", -1 < 1L);                 /* long'da karsilastirma: 1 */
    printf("%ld %ld\n", l * 3, l + u);
    printf("%d %d %d\n", c + 1, (char)(c + 200), (unsigned)(char)200 > 1000);
    printf("%d %d\n", 1 << 30, -16 >> 2);
    printf("%u %x\n", u >> 3, 0xdeadbeef);
    char d = 300;                            /* 300 mod 256 = 44 */
    int e = 3000000000u;                     /* uygulama tanimli: sarar */
    printf("%d %d\n", d, e);
    printf("%d %d %d\n", 7 & 3, 7 | 8, 7 ^ 2);
    printf("%d %d %d\n", !5, ~5, -(-5));
    unsigned char_sayisi = sizeof(char) + sizeof(int) + sizeof(long) + sizeof(int *);
    printf("%u\n", char_sayisi);
    int x = 10;
    x += 5; x -= 3; x *= 4; x /= 5; x %= 7; x <<= 3; x >>= 1; x &= 0x1f; x |= 64; x ^= 3;
    printf("%d\n", x);
    c = 'z'; c += 10;                         /* char += int: int'te hesaplanir, char'a indirilir */
    printf("%d\n", c);
    u = 5; u -= 10;
    printf("%u\n", u);
    long m = 1; for (int i = 0; i < 62; i++) m *= 2;
    printf("%ld %ld\n", m, m / 3 * -1);
    return 0;
}
```

</details>

<details>
<summary>testler/bagli_liste.c</summary>

```c
#include <stdio.h>
#include <stdlib.h>
struct Dugum { int deger; struct Dugum *sonraki; };
struct Dugum *ekle(struct Dugum *bas, int v) {
    struct Dugum *d = malloc(sizeof(struct Dugum));
    d->deger = v; d->sonraki = bas;
    return d;
}
struct Dugum *ters(struct Dugum *bas) {
    struct Dugum *onceki = 0;
    while (bas) { struct Dugum *s = bas->sonraki; bas->sonraki = onceki; onceki = bas; bas = s; }
    return onceki;
}
struct Dugum *sirali_ekle(struct Dugum *bas, struct Dugum *d) {
    if (!bas || d->deger < bas->deger) { d->sonraki = bas; return d; }
    struct Dugum *p = bas;
    while (p->sonraki && p->sonraki->deger <= d->deger) p = p->sonraki;
    d->sonraki = p->sonraki; p->sonraki = d;
    return bas;
}
void yaz(struct Dugum *p) { for (; p; p = p->sonraki) printf("%d ", p->deger); printf("\n"); }
int main(void) {
    struct Dugum *l = 0;
    for (int i = 1; i <= 8; i++) l = ekle(l, (i * 37) % 11);
    yaz(l);
    l = ters(l);
    yaz(l);
    struct Dugum *s = 0;
    while (l) { struct Dugum *n = l->sonraki; s = sirali_ekle(s, l); l = n; }
    yaz(s);
    int *dizi = malloc(100 * sizeof(int));
    for (int i = 0; i < 100; i++) dizi[i] = i;
    long t = 0;
    for (int i = 0; i < 100; i++) t += dizi[i];
    printf("%ld\n", t);
    free(dizi);
    return 0;
}
```

</details>

<details>
<summary>testler/dizgi.c</summary>

```c
#include <stdio.h>
char selam[] = "merhaba\tdunya\n";
char *isaret = "isaretci";
int sayilar[5] = {1, 2, 3};
struct Kayit { char ad[8]; int yas; } kisi = {"ali", 30};
int main(void) {
    printf("%s", selam);
    printf("[%5d] [%-5d] [%05d] [%x] [%X] [%c%c] [%ld]\n", 42, 42, 42, 255, 255, 'o', 'k', 1234567890123L);
    printf("%s %d %c\n", isaret, (int)sizeof selam, isaret[3]);
    printf("%d %d %d\n", sayilar[2], sayilar[3], sayilar[4]);
    printf("%s %d\n", kisi.ad, kisi.yas);
    printf("\x41\102\\\"%%\n");
    char buyuk[16];
    char *k = "Kucuk Harfler";
    int i = 0;
    for (; k[i]; i++) buyuk[i] = k[i] >= 'a' && k[i] <= 'z' ? k[i] - 'a' + 'A' : k[i];
    buyuk[i] = 0;
    printf("%s\n", buyuk);
    for (char c = 'a'; c <= 'e'; c++) putchar(c);
    putchar('\n');
    printf("%d %d\n", 'a', '\n');
    printf("%s\n", "bitisik" " dizgiler" " birlesir");
    return 0;
}
```

</details>

<details>
<summary>testler/isaretci.c</summary>

```c
#include <stdio.h>
int uzunluk(char *s) { int n = 0; while (*s++) n++; return n; }
void kopyala(char *h, char *k) { while ((*h++ = *k++)) ; }
int karsilastir(char *a, char *b) { while (*a && *a == *b) { a++; b++; } return *a - *b; }
void ters_cevir(int *a, int n) {
    int *b = a + n - 1;
    while (a < b) { int t = *a; *a = *b; *b = t; a++; b--; }
}
int topla(int m[][3], int n) { int s = 0; for (int i = 0; i < n; i++) for (int j = 0; j < 3; j++) s += m[i][j]; return s; }
int main(void) {
    int a[10];
    for (int i = 0; i < 10; i++) a[i] = i * i;
    ters_cevir(a, 10);
    for (int i = 0; i < 10; i++) printf("%d ", a[i]);
    printf("\n");
    int *p = &a[2], *q = a + 7;
    printf("%ld %d %d\n", q - p, *p, p[3]);
    printf("%d\n", *(a + 4) == a[4] && 4[a] == a[4]);
    char t[32];
    kopyala(t, "merhaba");
    printf("%s %d %d %d\n", t, uzunluk(t), karsilastir(t, "merhabb") < 0, karsilastir("abc", "abc"));
    int m[2][3] = {{1, 2, 3}, {4, 5, 6}};
    printf("%d %d %ld %ld\n", m[1][2], topla(m, 2), sizeof m, sizeof m[0]);
    int **pp; int *r = &a[0]; pp = &r; **pp = 99;
    printf("%d\n", a[0]);
    char *s = t + 3;
    s[0] = 'X';
    printf("%s %c\n", t, *--s);
    void *v = a; int *w = v;
    printf("%d\n", w[9]);
    printf("%d\n", p != 0 && (void *)0 == 0);
    return 0;
}
```

</details>

<details>
<summary>testler/kontrol.c</summary>

```c
#include <stdio.h>
int sayac;
int yan_etki(int v) { sayac++; return v; }
int gun_sayisi(int ay) {
    switch (ay) {
    case 2: return 28;
    case 4: case 6: case 9: case 11: return 30;
    default: return 31;
    }
}
int main(void) {
    int t = 0;
    for (int i = 0; i < 20; i++) {
        if (i % 3 == 0) continue;
        if (i > 15) break;
        t += i;
    }
    printf("%d\n", t);
    int n = 0, i = 10;
    do { n += i; i -= 3; } while (i > 0);
    printf("%d %d\n", n, i);
    while (1) { if (++n > 30) break; }
    printf("%d\n", n);
    for (int ay = 1; ay <= 12; ay++) printf("%d ", gun_sayisi(ay));
    printf("\n");
    int k = 0;
    for (int j = 0; j < 5; j++) {
        switch (j) {
        case 0: k += 1;
        case 1: k += 10; break;
        case 3: continue;
        default: k += 100;
        }
        k += 1000;
    }
    printf("%d\n", k);
    sayac = 0;
    int r = yan_etki(0) && yan_etki(1);
    int r2 = yan_etki(1) || yan_etki(0);
    int r3 = yan_etki(2) && yan_etki(3);
    printf("%d %d %d %d\n", r, r2, r3, sayac);
    int m = 5;
    printf("%d %d\n", m > 3 ? m * 2 : -m, m < 3 ? 1 : m == 5 ? 2 : 3);
    int a = 1, b = 2;
    if (a) if (b == 3) printf("ic\n"); else printf("sallanan else en yakin if'e\n");
    int carpim = 1;
    for (int p = 1, q = 10; p < q; p++, q--) carpim *= q - p;
    printf("%d\n", carpim);
    int y = 0;
    for (;;) { y++; if (y == 7) break; }
    printf("%d\n", y);
    return 3;
}
```

</details>

<details>
<summary>testler/ozyineleme.c</summary>

```c
#include <stdio.h>
int fib(int n) { return n < 2 ? n : fib(n - 1) + fib(n - 2); }
int ack(int m, int n) { if (m == 0) return n + 1; if (n == 0) return ack(m - 1, 1); return ack(m - 1, ack(m, n - 1)); }
int hamle;
void hanoi(int n, int a, int b, int c) { if (n == 0) return; hanoi(n - 1, a, c, b); hamle++; hanoi(n - 1, c, b, a); }
void hizli_sirala(int *a, int sol, int sag) {
    if (sol >= sag) return;
    int pivot = a[(sol + sag) / 2], i = sol, j = sag;
    while (i <= j) {
        while (a[i] < pivot) i++;
        while (a[j] > pivot) j--;
        if (i <= j) { int t = a[i]; a[i] = a[j]; a[j] = t; i++; j--; }
    }
    hizli_sirala(a, sol, j); hizli_sirala(a, i, sag);
}
int sutun[16], kosegen1[32], kosegen2[32];
int vezir(int r, int n) {
    if (r == n) return 1;
    int say = 0;
    for (int c = 0; c < n; c++) {
        if (sutun[c] || kosegen1[r + c] || kosegen2[r - c + n]) continue;
        sutun[c] = kosegen1[r + c] = kosegen2[r - c + n] = 1;
        say += vezir(r + 1, n);
        sutun[c] = kosegen1[r + c] = kosegen2[r - c + n] = 0;
    }
    return say;
}
int main(void) {
    printf("%d %d\n", fib(20), ack(2, 3));
    hanoi(10, 1, 2, 3);
    printf("%d\n", hamle);
    int a[200];
    unsigned x = 12345;
    for (int i = 0; i < 200; i++) { x = x * 1103515245u + 12345u; a[i] = (int)(x >> 16) % 1000; }
    hizli_sirala(a, 0, 199);
    int sirali = 1;
    for (int i = 1; i < 200; i++) if (a[i - 1] > a[i]) sirali = 0;
    printf("%d %d %d %d\n", sirali, a[0], a[100], a[199]);
    for (int n = 1; n <= 8; n++) printf("%d ", vezir(0, n));
    printf("\n");
    return 0;
}
```

</details>

<details>
<summary>testler/struct.c</summary>

```c
#include <stdio.h>
struct Nokta { int x, y; };
struct Dikdortgen { struct Nokta sol_ust, sag_alt; char ad[5]; };
struct Karisik { char a; long b; char c; int d; char e; };
struct Nokta topla(struct Nokta p, struct Nokta q) { struct Nokta r; r.x = p.x + q.x; r.y = p.y + q.y; return r; }
int alan(struct Dikdortgen *d) { return (d->sag_alt.x - d->sol_ust.x) * (d->sag_alt.y - d->sol_ust.y); }
void tasi(struct Nokta *p, int dx) { p->x += dx; (*p).y -= dx; }
struct Nokta sifir(void) { struct Nokta s = {0, 0}; return s; }
int main(void) {
    struct Nokta a = {1, 2}, b = {10, 20};
    struct Nokta c = topla(a, b);
    printf("%d %d\n", c.x, c.y);
    c = topla(c, topla(a, a));
    printf("%d %d\n", c.x, c.y);
    struct Dikdortgen d = {{0, 0}, {4, 3}, "kutu"};
    printf("%d %s %d\n", alan(&d), d.ad, d.sag_alt.y);
    tasi(&d.sag_alt, 2);
    printf("%d %d %d\n", d.sag_alt.x, d.sag_alt.y, alan(&d));
    struct Nokta dizi[3] = {{1, 1}, {2, 4}, {3, 9}};
    int s = 0;
    for (int i = 0; i < 3; i++) s += dizi[i].x * dizi[i].y;
    printf("%d\n", s);
    struct Nokta *p = dizi;
    p++;
    printf("%d %d\n", p->y, (p + 1)->y);
    printf("%ld %ld %ld\n", sizeof(struct Nokta), sizeof(struct Dikdortgen), sizeof(struct Karisik));
    struct Karisik k;
    printf("%ld %ld %ld %ld\n", (long)((char *)&k.b - (char *)&k), (long)((char *)&k.c - (char *)&k),
           (long)((char *)&k.d - (char *)&k), (long)((char *)&k.e - (char *)&k));
    struct Nokta e = b;
    e.x = 99;
    printf("%d %d\n", b.x, e.x);
    printf("%d\n", sifir().y + topla(a, b).x);
    return 0;
}
```

</details>

<details>
<summary>testler/vki.c</summary>

```c
/* vki.c: Ders 2.13'teki saglik hesaplayicisi, bes dosya tek dosyada birlestirilmis.
   Kodun kendisine dokunulmadi: yalnizca baslik korumalari ve #include "..." satirlari cikarildi. */
#include <stdio.h>

/* ---- io.h ---- */
#define READ_OK 1
#define READ_INVALID 0
#define READ_EOF -1

struct ReadResult {
    int status;
    int value;
};

void print_fixed2(int value_x100);
struct ReadResult read_int(void);

/* ---- health.h ---- */
#define MALE 1
#define FEMALE 2

int bmi_x100(int weight_kg, int height_cm);
int ideal_weight(int height_cm, int sex);
int daily_calories(int weight_kg, int height_cm, int age, int sex, int activity);

/* ---- io.c ---- */

void print_fixed2(int value_x100) {
    printf("%d,%02d", value_x100 / 100, value_x100 % 100);
}

static void skip_line(void) {
    int c = getchar();
    while (c != '\n' && c != EOF) {
        c = getchar();
    }
}

struct ReadResult read_int(void) {
    struct ReadResult result = {READ_INVALID, 0};
    int value;
    int count = scanf("%9d", &value);
    if (count == EOF) {
        result.status = READ_EOF;
        return result;
    }
    if (count == 0) {
        skip_line();
        return result;
    }
    int c = getchar();
    while (c == ' ' || c == '\t') {
        c = getchar();
    }
    if (c != '\n' && c != EOF) {
        skip_line();
        return result;
    }
    result.status = READ_OK;
    result.value = value;
    return result;
}

/* ---- health.c ---- */
int bmi_x100(int weight_kg, int height_cm) {
    return weight_kg * 1000000 / (height_cm * height_cm);
}

int ideal_weight(int height_cm, int sex) {
    int base = height_cm - 100;
    if (sex == MALE) {
        return base * 90 / 100;
    }
    return base * 85 / 100;
}

int daily_calories(int weight_kg, int height_cm, int age, int sex, int activity) {
    int bmr_x100 = 1000 * weight_kg + 625 * height_cm - 500 * age;
    if (sex == MALE) {
        bmr_x100 += 500;
    } else {
        bmr_x100 -= 16100;
    }
    int factor_x1000;
    switch (activity) {
        case 1: factor_x1000 = 1200; break;
        case 2: factor_x1000 = 1375; break;
        case 3: factor_x1000 = 1550; break;
        case 4: factor_x1000 = 1725; break;
        default: factor_x1000 = 1900; break;
    }
    return bmr_x100 / 100 * factor_x1000 / 1000;
}

/* ---- main.c ---- */

static int ask(int min, int max) {
    while (1) {
        struct ReadResult r = read_int();
        if (r.status == READ_EOF) {
            return -1;
        }
        if (r.status == READ_OK && r.value >= min && r.value <= max) {
            return r.value;
        }
        printf("Lütfen %d ile %d arasında bir sayı gir: ", min, max);
    }
}

static int show_bmi(void) {
    printf("Boyun (cm): ");
    int height = ask(100, 250);
    if (height < 0) {
        return 0;
    }
    printf("Kilon (kg): ");
    int weight = ask(20, 300);
    if (weight < 0) {
        return 0;
    }

    int bmi = bmi_x100(weight, height);
    printf("Vücut kitle indeksin: ");
    print_fixed2(bmi);
    if (bmi < 1850) {
        printf(" (zayıf)\n");
    } else if (bmi < 2500) {
        printf(" (normal)\n");
    } else if (bmi < 3000) {
        printf(" (fazla kilolu)\n");
    } else {
        printf(" (obez)\n");
    }
    return 1;
}

static int show_ideal_weight(void) {
    printf("Boyun (cm): ");
    int height = ask(100, 250);
    if (height < 0) {
        return 0;
    }
    printf("Cinsiyetin (1: erkek, 2: kadın): ");
    int sex = ask(MALE, FEMALE);
    if (sex < 0) {
        return 0;
    }

    printf("İdeal kilon: yaklaşık %d kg\n", ideal_weight(height, sex));
    return 1;
}

static int show_calories(void) {
    printf("Kilon (kg): ");
    int weight = ask(20, 300);
    if (weight < 0) {
        return 0;
    }
    printf("Boyun (cm): ");
    int height = ask(100, 250);
    if (height < 0) {
        return 0;
    }
    printf("Yaşın: ");
    int age = ask(10, 100);
    if (age < 0) {
        return 0;
    }
    printf("Cinsiyetin (1: erkek, 2: kadın): ");
    int sex = ask(MALE, FEMALE);
    if (sex < 0) {
        return 0;
    }
    printf("Hareket düzeyin (1: çok az, 2: az, 3: orta, 4: yüksek, 5: çok yüksek): ");
    int activity = ask(1, 5);
    if (activity < 0) {
        return 0;
    }

    printf("Günlük kalori ihtiyacın: yaklaşık %d kcal\n", daily_calories(weight, height, age, sex, activity));
    return 1;
}

int main(void) {
    printf("=== Sağlık Hesaplayıcı ===\n");
    int running = 1;
    while (running) {
        printf("\n1) Vücut kitle indeksi\n");
        printf("2) İdeal kilo\n");
        printf("3) Günlük kalori ihtiyacı\n");
        printf("0) Çıkış\n");
        printf("Seçimin: ");

        switch (ask(0, 3)) {
            case 1: running = show_bmi(); break;
            case 2: running = show_ideal_weight(); break;
            case 3: running = show_calories(); break;
            default: running = 0; break;
        }
    }
    printf("Görüşmek üzere!\n");
    return 0;
}
```

</details>

<details>
<summary>testler/vki.girdi</summary>

```text
1
175
70
2
abc
175
1
3
70
175
30
1
3
1
300
250
150
0
```

</details>

