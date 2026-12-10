---
title: "19.6 Eşitlik doygunluğu"
description: "Bütün yeniden yazma kurallarını aynı anda uygulayıp hiçbir şeyi silmemek: e-eşleştirme (bir desenin bir e-sınıfa bütün uyma yolları, geri izlemeyle), eşleştir–uygula–yeniden kur döngüsü ve doygunluk; maliyet fonksiyonuyla en iyi terimi sabit nokta yinelemesiyle çıkarmak ve DAG maliyetinin neden NP-zor olduğu; C'de 390 satırlık mini motor; (a * 2) / 2'nin Ders 19.4'teki kurallarla, sıra sorunu olmadan a'ya inmesi; halka aksiyomlarıyla x*3 + x*5 + y*8 - y*8'in x << 3'e inmesi ve 7 turda 153 bin e-düğüme patlaması; (x + y)² − (x² + 2xy + y²) = 0'ın ispatı; birleşmeli-değişmeli kuralların 10 terimde 57 012 e-düğüm ve 1,76·10¹⁰ terimle doygunluğa ulaşması; egg, Herbie, Cranelift."
---

Ders 19.5 bir veri yapısı kurdu: bir ifadenin eşdeğer hallerini paylaşarak tutan e-graph. Eşitlikleri biz veriyorduk (`a * 2 = a << 1`). Bu derste onları **kurallar** üretiyor: her kural, e-graph'ta sol tarafına uyan her yerde sağ tarafı ekleyip ikisini birleştiriyor. Hiçbir şey silinmediği için kuralların sırası önemsizleşiyor; bütün kurallar, bütün yerlerde, aynı anda uygulanıyor. Hiçbir kural yeni bir şey ekleyemediğinde e-graph **doymuş** oluyor: kuralların başlangıç ifadesinden türetebileceği her eşdeğer ifade orada. Sonra en iyi ifade, bir maliyet fonksiyonuyla **seçiliyor**.

Bu yaklaşımın adı **eşitlik doygunluğu** (equality saturation; Tate, Stepp, Tatlock ve Lerner, POPL 2009). Yeniden yazma ile optimizasyonun arasındaki ilişkiyi tersine çeviriyor: önce bütün seçenekleri üret, sonra seç. Faz 16'daki geçiş sırası problemi böylece ortadan kalkıyor; yerine başka bir problem geliyor: seçeneklerin sayısı.

---

## 1. E-eşleştirme

Yıkıcı yeniden yazmada (Ders 19.2) bir desen bir **terime** uyuyordu; tek bir yol vardı. E-graph'ta bir desen bir **e-sınıfa** uyuyor ve birçok yoldan uyabiliyor: `A * B` deseni, `s2` sınıfındaki her `*` e-düğümüne, o e-düğümün çocuk sınıflarındaki her seçenekle uyar. Doğrusal olmayan desenlerde (`A + -A`) iki geçişin **aynı sınıfa** bağlanması gerekiyor; e-graph'ta bu bir sınıf kimliği karşılaştırması.

E-eşleştirme bir geri izleme (Faz 9): eşleştirilecek (desen, sınıf) çiftlerini bir hedef yığınında tut; en üstteki hedef bir desen değişkeniyse onu bağla (ya da daha önceki bağlamayla karşılaştır); bir işlemse sınıfın o işlemi taşıyan **her** e-düğümünü dene ve çocuk hedeflerini yığına ekle. Yığın boşalınca bir eşleşme bulunmuş oluyor.

```c
/* ---- e-eslestirme: desenin bir e-sinifa butun uyma yollari (geri izleme) ---- */
typedef struct { int sol, sag, kosul; char metin[96]; } Kural;
static Kural K[256];
static int nk;
typedef struct { int kural, sinif, ik[26]; } Eslesme;
static Eslesme *E; static long ne, ekap;
static int hq[256], hs[256], nh, simdiki_kural, simdiki_kok;
static void ara(void) {
    if (!nh) {                                    /* butun hedefler saglandi: bir eslesme */
        if (ne == ekap) { ekap = ekap ? 2 * ekap : 1 << 16; E = realloc(E, ekap * sizeof *E); }
        E[ne].kural = simdiki_kural; E[ne].sinif = simdiki_kok;
        for (int i = 0; i < 26; i++) E[ne].ik[i] = ik['A' + i];
        ne++;
        return;
    }
    int q = hq[--nh], s0 = hs[nh], s = bul(s0);
    Desen *d = &P[q];
    if (desen_mi(d)) {
        int v = d->ad[0];
        if ((v == 'K' || v == 'M') && !sabit_var[s]) ;
        else if (ik[v]) { if (bul(ik[v] - 1) == s) ara(); }
        else { ik[v] = s + 1; ara(); ik[v] = 0; }
        hq[nh] = q; hs[nh++] = s0;                /* hedefi geri koy: cagirana gore yigin degismemis olmali */
        return;
    }
    for (int i = uye_bas[s]; i < uye_bas[s + 1]; i++) {
        EDugum *x = &D[uye[i]];
        if (x->op != d->op || x->d != d->d || strcmp(x->ad, d->ad)) continue;
        int eski = nh;
        if (d->a >= 0) { hq[nh] = d->a; hs[nh++] = x->a; }
        if (d->b >= 0) { hq[nh] = d->b; hs[nh++] = x->b; }
        ara();
        nh = eski;
    }
    hq[nh] = q; hs[nh++] = s0;
}
```

Bu fonksiyonun ilk sürümünde bir hata vardı: bir hedef yığından alındıktan sonra, çocuk hedefleri **aynı** yığın konumuna yazılıyor ve geri dönüşte alınan hedef yerine çocuğu geri konuyordu. Sonuç, bazı eşleşmelerin yanlış sınıflarla kurulmasıydı; Ders 19.5'teki sabit analizi `0 = 16` çelişkisiyle durdu. Satırın sonundaki "hedefi geri koy" bu hatanın onarımı. E-graph'larda bir eşleştirici hatası sessiz kalmıyor, ama nereden geldiğini bulmak zor: yanlış bir birleşme kongrüansla yayılıyor ve çelişki ondan çok sonra, çok uzakta görünüyor.

Burada her kural her sınıfta baştan aranıyor. Gerçek motorlar desenleri bir **soyut makineye** derliyor (de Moura ve Bjørner'in Z3 için e-eşleştirme kodu, 2007) ya da e-eşleştirmeyi bir veritabanı sorgusu olarak görüp ilişkisel birleştirme (join) algoritmalarıyla çalıştırıyor (Zhang ve diğ., "Relational E-matching", POPL 2022). İkincisi, Ders 18'deki "kural bir sorgudur" fikrinin bir başka hali.

## 2. Döngü

```text
yeniden_kur()
her tur:
    eşleşmeler = { (kural, sınıf, σ) : kuralın sol tarafı σ ile sınıfa uyuyor }
    her eşleşme için:
        koşul varsa ve sağlanmıyorsa atla
        birlestir(sınıf, ekle(sağ taraf σ))
    yeniden_kur()
    e-düğüm ve e-sınıf sayısı değişmediyse: DOYGUN, dur
    sınır aşıldıysa: dur
```

Önce **bütün** eşleşmeler toplanıyor, sonra hepsi uygulanıyor. Bir kuralın sonucunu aynı turda başka bir kuralın görmesi gerekmiyor; bu, sonucu kural sırasından bağımsız kılıyor. Kongrüans her turun sonunda bir kez onarılıyor (egg'in ertelenmiş yeniden kurulumu, Ders 19.5).

```c
    for (tur = 1; tur <= en_cok_tur; tur++) {
        ne = 0;                                   /* once butun eslesmeleri topla ... */
        for (int r = 0; r < nk; r++)
            for (int s = 0; s < nd; s++) {
                if (ebeveyn[s] != s || uye_bas[s + 1] == uye_bas[s]) continue;
                simdiki_kural = r; simdiki_kok = s;
                memset(ik, 0, sizeof ik);
                hq[0] = K[r].sol; hs[0] = s; nh = 1;
                ara();
            }
        int once_d, once_s; sayim(&once_d, &once_s);
        for (long i = 0; i < ne; i++) {           /* ... sonra hepsini birden uygula */
            memset(ik, 0, sizeof ik);
            for (int k = 0; k < 26; k++) ik['A' + k] = E[i].ik[k];
            Kural *r = &K[E[i].kural];
            if (r->kosul >= 0) { int c = yerlestir(r->kosul); if (!sabit_var[c] || !sabit_d[c]) continue; }
            birlestir(E[i].sinif, yerlestir(r->sag));
            if (nd > dugum_siniri) break;
        }
        yeniden_kur();
        sayim(&dn, &sn);
        if (iz) { cikar(); printf("  tur %2d: %6ld eslesme, %7d e-dugum, %6d e-sinif, en iyi maliyet %d\n", tur, ne, dn, sn, maliyet[bul(kok)]); }
        if (dn == once_d && sn == once_s) { printf("doygunluk: %d. turda yeni bir sey eklenmedi\n", tur); break; }
        if (nd > dugum_siniri) { printf("dugum siniri asildi (%d)\n", dugum_siniri); break; }
    }
    if (tur > en_cok_tur) printf("tur siniri (%d) doldu\n", en_cok_tur);
```

Kural dosyası Ders 19.4'ün biçiminde; tek fark `<->`: iki yönlü kural, iki ayrı kural olarak ekleniyor. Yıkıcı yeniden yazmada iki yönlü bir kural sonsuz döngüydü (Ders 19.2'nin değişmelilik örneği); e-graph'ta değil: `a + b` ve `b + a` aynı sınıfta bir kez durduktan sonra kural yeni bir şey eklemiyor.

## 3. Çıkarım

Doymuş bir e-graph, kökün bütün eşdeğer hallerini tutuyor; hangisi en iyisi? Her e-düğümün bir maliyeti var (burada Ders 19.4'teki kabaca gecikmeler: çarpma 3, bölme 10, diğer işlemler 1, sabit 1, değişken 0) ve bir terimin maliyeti düğümlerinin toplamı. Her sınıfın en ucuz terimi bir sabit nokta yinelemesiyle bulunuyor: bir e-düğümün maliyeti, kendi maliyeti artı çocuk sınıflarının **şu anki** en düşük maliyetleri; bir sınıfın maliyeti üye e-düğümlerinin en küçüğü. Faz 9'daki Bellman–Ford'un ağaç biçimli hali; döngüler sorun değil, çünkü bir döngüyü dolaşmak maliyeti hep artırıyor.

```c
/* ---- maliyetle cikarim: her sinif icin en ucuz dugum (sabit noktaya kadar) ---- */
static int dugum_maliyeti(int op) { return op == DEG ? 0 : op == SAB ? 1 : op == CARP ? 3 : op == BOL || op == MOD ? 10 : 1; }
static int *en_iyi, *maliyet;
static void cikar(void) {
    free(en_iyi); free(maliyet);
    en_iyi = malloc(nd * sizeof *en_iyi); maliyet = malloc(nd * sizeof *maliyet);
    for (int s = 0; s < nd; s++) { maliyet[s] = 1 << 29; en_iyi[s] = -1; }
    for (int degisti = 1; degisti;) {
        degisti = 0;
        for (int n = 0; n < nd; n++) {
            EDugum *x = &D[n];
            if (!x->canli) continue;
            long c = dugum_maliyeti(x->op);
            if (x->a >= 0) c += maliyet[bul(x->a)];
            if (x->b >= 0) c += maliyet[bul(x->b)];
            int s = bul(x->sinif);
            if (c < maliyet[s]) { maliyet[s] = (int)c; en_iyi[s] = n; degisti = 1; }
        }
    }
}
```

Bu **ağaç maliyeti**: bir alt terim iki yerde kullanılıyorsa iki kez sayılıyor. Gerçek kodda ortak alt ifadeler bir kez hesaplanıyor (Faz 16'daki GVN), dolayısıyla doğru maliyet **DAG maliyeti**. DAG maliyetiyle en iyi terimi seçmek NP-zor (küme örtme problemi buna indirgeniyor); egg'in çevresindeki çalışmalar onu tamsayı doğrusal programlamayla (Ders 19.15) çözüyor. Ağaç maliyeti açgözlü ve hızlı, çoğu durumda yeterli.

## 4. Sonuçlar

**Sıra problemi yok.** Ders 19.5'in başındaki dört kural, Ders 19.4'teki yıkıcı motorda `(a << 1) / 2`'de takılıyordu. Aynı dosya:

```text
$ ./egraf doygun tek.txt '(a * 2) / 2' -iz
girdi:  ((a * 2) / 2)   (maliyet 15)
  tur  1:      2 eslesme,       8 e-dugum,      5 e-sinif, en iyi maliyet 4
  tur  2:      4 eslesme,       8 e-dugum,      4 e-sinif, en iyi maliyet 0
  tur  3:      4 eslesme,       8 e-dugum,      4 e-sinif, en iyi maliyet 0
doygunluk: 3. turda yeni bir sey eklenmedi
e-graph: 8 e-dugum, 4 e-sinif, kok inf terim temsil ediyor; 0.000 s
cikti:  a   (maliyet 0)
```

İlk turda iki kural birden uygulandı: `a * 2 → a << 1` ve `(a * 2) / 2 → a * (2 / 2)`. İkincisinde `2 / 2` analizle `1` oldu, `a * 1 → a` kökü `a`'nın sınıfına birleştirdi. Üçüncü turda yeni bir şey çıkmadı: doygunluk. Kök "sonsuz terim" temsil ediyor, çünkü `a`'nın sınıfında `s * 1` e-düğümü var (`a = a * 1 = (a * 1) * 1 = ...`). Çıkarım bu sonsuz kümeden maliyeti 0 olan `a`'yı seçti.

**Kural kümesi büyüyünce.** Halka aksiyomları (değişmelilik, birleşmelilik, dağılma), birkaç birim kuralı ve kaydırma:

```text
# cebir.txt: halka aksiyomlari, kaydirma ve birkac bit ozdesligi (iki yonlu kurallar <->)
A + B -> B + A
A * B -> B * A
(A + B) + C <-> A + (B + C)
(A * B) * C <-> A * (B * C)
A * (B + C) <-> A * B + A * C
A + 0 -> A
A * 1 -> A
A * 0 -> 0
A - B <-> A + -B
A + -A -> 0
-(A * B) <-> -A * B
A * K -> A << log2(K) ? us2(K)
A + A <-> A * 2
```

```text
$ ./egraf doygun cebir.txt 'x * 3 + x * 5 + y * 8 - y * 8' -iz -tur 8
girdi:  ((((x * 3) + (x * 5)) + (y * 8)) - (y * 8))   (maliyet 19)
  tur  1:     11 eslesme,      25 e-dugum,     15 e-sinif, en iyi maliyet 10
  tur  2:     35 eslesme,      49 e-dugum,     24 e-sinif, en iyi maliyet 8
  tur  3:    102 eslesme,     106 e-dugum,     41 e-sinif, en iyi maliyet 4
  tur  4:    331 eslesme,     261 e-dugum,     86 e-sinif, en iyi maliyet 2
  tur  5:   2236 eslesme,    1124 e-dugum,    228 e-sinif, en iyi maliyet 2
  tur  6:  31089 eslesme,    7428 e-dugum,   1739 e-sinif, en iyi maliyet 2
  tur  7: 623052 eslesme,  153294 e-dugum,  48037 e-sinif, en iyi maliyet 2
dugum siniri asildi (200000)
e-graph: 153294 e-dugum, 48037 e-sinif, kok 1e+300 terim temsil ediyor; 0.088 s
cikti:  (x << 3)   (maliyet 2)
```

Sonuç doğru ve en iyi: `x · 3 + x · 5 = x · (3 + 5) = x · 8 = x << 3`, `y · 8 − y · 8 = 0`. Hiçbir kural bunu tek başına yapmıyor; dağılmanın **ters** yönü (`A * B + A * C → A * (B + C)`), sabit analizi (`3 + 5 = 8`), kaydırma kuralı, `A - B ↔ A + -B` ve `A + -A → 0` birlikte çalıştı. Yıkıcı bir motorda bu kurallar hangi sırayla uygulanırdı? Dağılmanın iki yönü birlikte bir sonsuz döngü olurdu.

Bedeli izde: e-düğüm sayısı her turda katlanıyor. En iyi maliyet 4. turda bulunmuştu; sonraki üç tur yalnızca büyüdü ve 7. turda 200 000'lik sınır aşıldı. Bu kural kümesi hiçbir zaman doymayacak: değişmelilik, birleşmelilik ve dağılma birlikte sonsuz sayıda farklı terim üretiyor (`x * (3 + 5)`, `x * (5 + 3)`, `x * 3 + x * 5`, `(x * 3 + x * 2) + x * 3`, ...). Pratikte eşitlik doygunluğu bir tur, e-düğüm ya da zaman sınırıyla durduruluyor ve o ana kadarki en iyi terim çıkarılıyor.

**Eşitlik ispatı.** Bir ifade sıfıra iniyorsa iki tarafının eşit olduğunu ispatlamış oluyoruz:

```text
$ ./egraf doygun cebir.txt '(x + y) * (x + y) - (x * x + 2 * x * y + y * y)' -iz -tur 8 -sinir 400000
girdi:  (((x + y) * (x + y)) - (((x * x) + ((2 * x) * y)) + (y * y)))   (maliyet 21)
  tur  1:     12 eslesme,      26 e-dugum,     17 e-sinif, en iyi maliyet 21
  tur  2:     40 eslesme,      49 e-dugum,     24 e-sinif, en iyi maliyet 15
  tur  3:     92 eslesme,      71 e-dugum,     26 e-sinif, en iyi maliyet 15
  tur  4:    170 eslesme,     121 e-dugum,     43 e-sinif, en iyi maliyet 11
  tur  5:    378 eslesme,     169 e-dugum,     41 e-sinif, en iyi maliyet 1
  tur  6:    658 eslesme,     177 e-dugum,     35 e-sinif, en iyi maliyet 1
  tur  7:    752 eslesme,     281 e-dugum,     85 e-sinif, en iyi maliyet 1
  tur  8:   1364 eslesme,     543 e-dugum,     66 e-sinif, en iyi maliyet 1
tur siniri (8) doldu
e-graph: 543 e-dugum, 66 e-sinif, kok inf terim temsil ediyor; 0.002 s
cikti:  0   (maliyet 1)
$ ./egraf doygun cebir.txt '(x + 1) * (x - 1) - (x * x - 1)' -tur 8 -sinir 400000 | tail -1
cikti:  0   (maliyet 1)
```

(*x* + *y*)² = *x*² + 2*xy* + *y*² ve (*x* + 1)(*x* − 1) = *x*² − 1: beşinci ve yedinci turlarda kök `0`'ın sınıfına birleşti. İlkinde e-sınıf sayısı bazı turlarda **azalıyor** (85'ten 66'ya): kanıtlanan eşitlikler sınıfları birleştiriyor. E-graph, yalnızca daha çok ifade eklenen bir yapı değil; kanıtlar biriktikçe çöken bir yapı. Burada önemli bir asimetri var: kök `0`'a indiyse eşitlik **kesin** (her adım bir aksiyom). İnmediyse, eşitliğin yanlış olduğu anlamına gelmiyor; belki sınır erken geldi. Eşitlik doygunluğu bir yarı karar prosedürü.

## 5. Patlama

Patlamanın en saf hali, yalnızca değişmelilik ve birleşmelilik (`ac.txt`):

```text
A + B -> B + A
(A + B) + C <-> A + (B + C)
```

| terim sayısı | tur | e-sınıf | e-düğüm | temsil edilen terim | süre |
| --- | --- | --- | --- | --- | --- |
| 4 | 5 | 15 | 54 | 120 | < 1 ms |
| 6 | 6 | 63 | 608 | 30 240 | 2 ms |
| 8 | 7 | 255 | 6 058 | 17 297 280 | 22 ms |
| 10 | 8 | 1 023 | 57 012 | 1,76 · 10¹⁰ | 388 ms |

Bu kez doygunluk var (sonlu sayıda yeniden düzenleme), ama e-düğüm sayısı 3ⁿ gibi büyüyor (Ders 19.5'teki formül). Her ek terim, işi yaklaşık 3 kat artırıyor; 15 terimli bir toplam pratikte doyurulamaz. Gerçek bir optimizer'da `a + b + c + ...` zincirleri her yerde. Çözümler:

- **Kural zamanlaması:** çok eşleşme üreten kuralları bir süre beklet (egg'in "backoff" zamanlayıcısı). Değişmelilik ve birleşmelilik ilk turlarda uygulanıp sonra yavaşlatılıyor.
- **Sınırlar:** tur, e-düğüm, zaman. En iyi terim genellikle ilk turlarda bulunuyor (yukarıda 4. tur).
- **AC'yi kural olarak değil, temsil olarak tutmak:** toplamı bir çoklu küme olarak saklamak (Ders 19.3'teki modulo tamamlamanın e-graph karşılığı).
- **Döngüsüz e-graph'lar:** Cranelift'in "aegraph"ı (2023) yalnızca **ileri** yönlü kuralları kabul ediyor ve e-graph'ı döngüsüz tutuyor; eşitlik doygunluğunun gücünün bir kısmından vazgeçip derleme hızında üretim derleyicisi kalitesine ulaşıyor.

## 6. Gerçek dünyada

| Sistem | Ne yapıyor |
| --- | --- |
| **egg** (Rust kütüphanesi, 2021) | genel amaçlı e-graph ve eşitlik doygunluğu; bu dersin motorunun büyük kardeşi |
| **Herbie** (Panchekha ve diğ., PLDI 2015) | kayan noktalı ifadeleri **doğruluk** için yeniden yazıyor; maliyet = yuvarlama hatası |
| **Cranelift** (Wasmtime'ın derleyicisi) | orta uç optimizasyonları aegraph üzerinde, kurallar ISLE DSL'inde |
| **Ruler** (Nandi ve diğ., OOPSLA 2021) | yeniden yazma kurallarının **kendisini** sentezliyor (Ders 19.10–19.11'in konusu) |
| **Tensat**, **Glenside** | derin öğrenme hesap grafiklerini e-graph ile optimize ediyor |
| **Z3**, **CVC5** | SMT çözücülerinin kalbindeki kongrüans kapanışı ve nicelik örneklemesi için e-eşleştirme (Ders 19.8) |

Bu ders, Faz 19'un "kural" bölümünü kapatıyor. Kurallar ile başladık (19.2), ne zaman güvenilir olduklarını sorduk (19.3), onları kod üretmekte kullandık (19.4) ve sıralarının önemini e-graph ile ortadan kaldırdık (19.5–19.6). Bir sorun kaldı: kuralların kendilerinin **doğru** olup olmadığı. Ders 19.7–19.8 bunun aracını kuruyor: mantık formüllerinin sağlanabilirliğine karar veren çözücüler.

---

## Alıştırmalar

**1** – `ac.txt`'ye `A * B -> B * A` ve `(A * B) * C <-> A * (B * C)` ekle ve `a*b + c*d + e*f`'yi doyur. Kaç e-sınıf ve e-düğüm çıkıyor? Doygunluğa kaç turda ulaşılıyor?

**2** – `dugum_maliyeti`'nde çarpmanın maliyetini 1 yaparsan `x * 3 + x * 5 + y * 8 - y * 8` için hangi çıktı gelir? Neden?

**3** – Ağaç maliyetinin DAG maliyetinden farklı bir terim seçtiği bir örnek kur: iki alternatiften biri büyük ama paylaşılan bir alt ifade kullansın.

**4** – Eşitlik doygunluğu bir eşitliğin yanlış olduğunu neden gösteremez? `(x + y) * (x + y) - (x * x + y * y)` için ne olur?

<details>
<summary>Cevaplar</summary>

**1** – 4. turda doygunluk; 13 e-sınıf, 24 e-düğüm, kök 96 terim temsil ediyor. Sınıflar: 6 yaprak, 3 çarpım sınıfı (`{a*b, b*a}` gibi, ikişer e-düğüm), 3 ikili toplam ve tüm toplam (3 terimli AC toplamının 4 sınıfı, 12 `+` e-düğümü). 96 = 12 (toplamın sıralama ve parantezlemeleri) × 2³ (her çarpımın iki sırası). Önemli olan, çarpımın değişmeliliğinin toplamın patlamasını **çarpmaması**: iç sınıflar bir kez kuruluyor ve dış toplam onlara yalnızca sınıf kimliği olarak bakıyor. Terim sayısı çarpılıyor, e-düğüm sayısı toplanıyor.

**2** – `cikti:  (x * 8)   (maliyet 2)`. Çarpma 1 olunca `x * 8` ile `x << 3` aynı maliyette (ikisi de işlem 1 + sabit 1 + değişken 0 = 2). Çıkarım eşit maliyetlerde ilk bulduğunu tutuyor; hangisinin seçileceği e-düğümlerin sırasına bağlı. Maliyet fonksiyonu, "en iyi"nin **tanımı**: makineyi yanlış modelleyen bir maliyet, doğru ama kötü kod seçtirir.

**3** – Örneğin `(a * b) + (a * b) * c` ile `(a * b) * (1 + c)`. Ağaç maliyetinde ilki `a * b`'yi iki kez sayar; DAG maliyetinde `a * b` bir kez hesaplanır ve ilki ikinciden ucuz ya da eşit olabilir. Açgözlü ağaç çıkarımı paylaşımı göremez; ILP çıkarımı her e-düğüm için "seçildi mi" değişkeniyle paylaşımı doğru sayar (Ders 19.15).

**4** – Doygunluk ancak **kanıtlananı** ekliyor. Kök `0`'a inmiyorsa iki ihtimal var: eşitlik yanlış ya da kurallar yetmedi/sınır erken geldi. `(x + y)² − (x² + y²)` = 2*xy*, sıfır değil; motor 8 turda `x * (y + y)` (maliyet 4) çıkarıyor, yani farkın 2*xy* olduğunu buluyor, ama "sıfır değil" diyemez: başka bir kural dizisi belki onu da sıfıra indirebilirdi. Eşitsizliği göstermek için bir **karşı örnek** gerekiyor (`x = y = 1`); karşı örnek bulmak çözücülerin işi: Ders 19.8.

</details>

---

## Kaynaklar

- Ross Tate, Michael Stepp, Zachary Tatlock ve Sorin Lerner, "Equality Saturation: A New Approach to Optimization", *POPL* 2009.
- Max Willsey ve diğerleri, "egg: Fast and Extensible Equality Saturation", *POPL* 2021.
- Yihong Zhang, Yisu Remy Wang, Max Willsey ve Zachary Tatlock, "Relational E-Matching", *POPL* 2022.
- Leonardo de Moura ve Nikolaj Bjørner, "Efficient E-Matching for SMT Solvers", *CADE* 2007.
- Pavel Panchekha, Alex Sanchez-Stern, James R. Wilcox ve Zachary Tatlock, "Automatically Improving Accuracy for Floating Point Expressions", *PLDI* 2015.
- Chandrakana Nandi ve diğerleri, "Rewrite Rule Inference Using Equality Saturation", *OOPSLA* 2021.
- Chris Fallin, "ægraphs: Acyclic E-graphs for Efficient Optimization in a Production Compiler", EGRAPHS Workshop, 2023.

**Sıradaki ders:** SAT çözücü sıfırdan. DPLL, birim yayılımı, iki gözcü literal, çatışma analizi ve öğrenilmiş cümlecikler (CDCL); güvercin yuvası ve rastgele 3-SAT üzerinde ölçüm.

---

## Ek: egraf'ın tam kaynağı

<details>
<summary>egraf.c</summary>

```c
/* egraf.c: kucuk bir e-graph motoru ve esitlik doygunlugu (Ders 19.5-19.6).
   kullanim: egraf goster 'ifade' ['sol = sag' ...]    e-graph'i kur, esitlikleri birlestir, yazdir
             egraf doygun kurallar.txt 'ifade' [-iz]   kurallari doygunluga kadar uygula, en ucuzunu cikar
   ifade: x, y, ... degiskenleri, sabitler, + - * / % & | ^ << >> ~ ve f(...) gibi yorumlanmamis fonksiyonlar */
#include <ctype.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

enum { DEG, SAB, TOPLA, CIKAR, CARP, BOL, MOD, VE, VEYA, XOR, SOLA, SAGA, DEGIL, EKSI, FONK };
static const char *op_ad[] = {"", "", "+", "-", "*", "/", "%", "&", "|", "^", "<<", ">>", "~", "-", ""};

/* ---- e-dugumler ve e-siniflar ---- */
#define EN_COK (1 << 20)
typedef struct { int op, a, b; uint64_t d; char ad[8]; int sinif, canli; } EDugum;
static EDugum D[EN_COK];
static int nd;
static int ebeveyn[EN_COK], boy[EN_COK];         /* union-find: e-sinif kimlikleri (Ders 8.18) */
static int sabit_var[EN_COK]; static uint64_t sabit_d[EN_COK];   /* e-sinif analizi: sinifin sabit degeri */
static int bul(int s) { if (s < 0) return s; while (ebeveyn[s] != s) { ebeveyn[s] = ebeveyn[ebeveyn[s]]; s = ebeveyn[s]; } return s; }

/* hash-cons: (op, bul(a), bul(b), d, ad) -> dugum */
#define HT (1 << 21)
static int ht[HT];
static unsigned anahtar(int op, int a, int b, uint64_t d, const char *ad) {
    unsigned h = op * 0x9E3779B1u ^ (unsigned)a * 0x85EBCA77u ^ (unsigned)b * 0xC2B2AE3Du ^ (unsigned)(d * 0x27D4EB2F165667C5ull >> 32);
    for (; *ad; ad++) h = h * 31 + (unsigned char)*ad;
    return h & (HT - 1);
}
static int ayni(EDugum *n, int op, int a, int b, uint64_t d, const char *ad) {
    return n->op == op && bul(n->a) == a && bul(n->b) == b && n->d == d && !strcmp(n->ad, ad);
}
static int ht_bul(int op, int a, int b, uint64_t d, const char *ad) {
    for (unsigned i = anahtar(op, a, b, d, ad);; i = (i + 1) & (HT - 1)) {
        if (!ht[i]) return -1;
        if (ayni(&D[ht[i] - 1], op, a, b, d, ad)) return ht[i] - 1;
    }
}
static void ht_koy(int n) {
    EDugum *x = &D[n];
    for (unsigned i = anahtar(x->op, bul(x->a), bul(x->b), x->d, x->ad);; i = (i + 1) & (HT - 1))
        if (!ht[i]) { ht[i] = n + 1; return; }
}

static int kirli;                                 /* birlestirme oldu, yeniden kurulum gerekiyor */
static int birlestir(int a, int b) {
    a = bul(a); b = bul(b);
    if (a == b) return 0;
    if (boy[a] < boy[b]) { int t = a; a = b; b = t; }
    ebeveyn[b] = a; boy[a] += boy[b];
    if (sabit_var[a] && sabit_var[b] && sabit_d[a] != sabit_d[b]) { fprintf(stderr, "celiski: %llu = %llu\n", (unsigned long long)sabit_d[a], (unsigned long long)sabit_d[b]); abort(); }
    if (sabit_var[b] && !sabit_var[a]) { sabit_var[a] = 1; sabit_d[a] = sabit_d[b]; }
    kirli = 1;
    return 1;
}
static int katla(int op, uint64_t x, uint64_t y, uint64_t *r) {
    switch (op) {
    case TOPLA: *r = x + y; return 1;  case CIKAR: *r = x - y; return 1;  case CARP: *r = x * y; return 1;
    case BOL: if (!y) return 0; *r = x / y; return 1;  case MOD: if (!y) return 0; *r = x % y; return 1;
    case VE: *r = x & y; return 1;  case VEYA: *r = x | y; return 1;  case XOR: *r = x ^ y; return 1;
    case SOLA: if (y > 63) return 0; *r = x << y; return 1;  case SAGA: if (y > 63) return 0; *r = x >> y; return 1;
    case DEGIL: *r = ~x; return 1;  case EKSI: *r = -x; return 1;
    }
    return 0;
}
static int ekle(int op, int a, int b, uint64_t d, const char *ad) {
    if (a >= 0) a = bul(a);
    if (b >= 0) b = bul(b);
    if (!ad) ad = "";
    int n = ht_bul(op, a, b, d, ad);
    if (n >= 0) return bul(D[n].sinif);
    if (nd == EN_COK) { fprintf(stderr, "e-graph doldu\n"); exit(1); }
    n = nd++;
    D[n] = (EDugum){op, a, b, d, "", n, 1};
    snprintf(D[n].ad, sizeof D[n].ad, "%s", ad);
    ebeveyn[n] = n; boy[n] = 1;
    sabit_var[n] = op == SAB; sabit_d[n] = d;
    ht_koy(n);
    uint64_t r;                                   /* sabit katlama, analiz uzerinden */
    if (op != SAB && op != DEG && op != FONK && sabit_var[a] && (b < 0 || sabit_var[b]) &&
        katla(op, sabit_d[a], b >= 0 ? sabit_d[b] : 0, &r))
        birlestir(n, ekle(SAB, -1, -1, r, NULL));
    return bul(n);
}

/* ---- yeniden kurulum: kongruans kapanisi ---- */
static int *uye, *uye_bas;                        /* sinif -> uye dugumler (sayarak siralama) */
static void yeniden_kur(void) {
    int degisti = 1;
    while (degisti) {
        degisti = 0;
        memset(ht, 0, sizeof ht);
        int n0 = nd;
        for (int n = 0; n < n0; n++) {
            EDugum *x = &D[n];
            if (!x->canli) continue;
            if (x->a >= 0) x->a = bul(x->a);
            if (x->b >= 0) x->b = bul(x->b);
            int m = ht_bul(x->op, x->a, x->b, x->d, x->ad);
            if (m >= 0) {                         /* ayni cocuklu iki dugum: siniflari ayni olmali */
                if (birlestir(D[m].sinif, x->sinif)) degisti = 1;
                x->canli = 0;
                continue;
            }
            ht_koy(n);
            uint64_t r;
            int s = bul(x->sinif);
            if (!sabit_var[s] && x->op != SAB && x->op != DEG && x->op != FONK && sabit_var[bul(x->a)] &&
                (x->b < 0 || sabit_var[bul(x->b)]) && katla(x->op, sabit_d[bul(x->a)], x->b >= 0 ? sabit_d[bul(x->b)] : 0, &r)) {
                birlestir(s, ekle(SAB, -1, -1, r, NULL)); degisti = 1;
            }
        }
    }
    kirli = 0;
    free(uye); free(uye_bas);
    uye = malloc(nd * sizeof *uye); uye_bas = calloc(nd + 1, sizeof *uye_bas);
    for (int n = 0; n < nd; n++) if (D[n].canli) uye_bas[bul(D[n].sinif) + 1]++;
    for (int s = 0; s < nd; s++) uye_bas[s + 1] += uye_bas[s];
    int *k = malloc(nd * sizeof *k);
    memcpy(k, uye_bas, nd * sizeof *k);
    for (int n = 0; n < nd; n++) if (D[n].canli) uye[k[bul(D[n].sinif)]++] = n;
    free(k);
}
static void sayim(int *dugum, int *sinif) {
    *dugum = *sinif = 0;
    for (int n = 0; n < nd; n++) { *dugum += D[n].canli; *sinif += ebeveyn[n] == n && uye_bas[n + 1] > uye_bas[n]; }
}

/* ---- ayristirici: ifadeler hem e-graph'a hem desen agaclarina ---- */
typedef struct { int op, a, b; uint64_t d; char ad[8]; } Desen;
static Desen P[4096];
static int np;
static const char *p;
static void bos(void) { while (isspace((unsigned char)*p)) p++; }
static int pd(int op, int a, int b, uint64_t d, const char *ad) {
    P[np] = (Desen){op, a, b, d, ""};
    if (ad) snprintf(P[np].ad, sizeof P[np].ad, "%s", ad);
    return np++;
}
static int ifade(void);
static int birincil(void) {
    bos();
    if (*p == '(') { p++; int e = ifade(); bos(); p++; return e; }
    if (*p == '~') { p++; return pd(DEGIL, birincil(), -1, 0, NULL); }
    if (*p == '-') { p++; return pd(EKSI, birincil(), -1, 0, NULL); }
    if (isdigit((unsigned char)*p)) return pd(SAB, -1, -1, strtoull(p, (char **)&p, 0), NULL);
    char ad[8]; int n = 0;
    while ((isalnum((unsigned char)*p) || *p == '_') && n < 7) ad[n++] = *p++;
    ad[n] = 0;
    bos();
    if (*p == '(') {
        p++; int a = ifade(), b = -1; bos();
        if (*p == ',') { p++; b = ifade(); bos(); }
        p++;
        return pd(FONK, a, b, 0, ad);
    }
    return pd(DEG, -1, -1, 0, ad);
}
static int carpimsal(void) {
    int e = birincil();
    for (;;) { bos(); int op = *p == '*' ? CARP : *p == '/' ? BOL : *p == '%' ? MOD : -1; if (op < 0) return e; p++; e = pd(op, e, birincil(), 0, NULL); }
}
static int toplamsal(void) {
    int e = carpimsal();
    for (;;) { bos(); int op = *p == '+' ? TOPLA : *p == '-' && p[1] != '>' ? CIKAR : -1; if (op < 0) return e; p++; e = pd(op, e, carpimsal(), 0, NULL); }
}
static int kaydirma(void) {
    int e = toplamsal();
    for (;;) { bos(); int op = !strncmp(p, "<<", 2) ? SOLA : !strncmp(p, ">>", 2) ? SAGA : -1; if (op < 0) return e; p += 2; e = pd(op, e, toplamsal(), 0, NULL); }
}
static int ve(void) { int e = kaydirma(); for (;;) { bos(); if (*p != '&') return e; p++; e = pd(VE, e, kaydirma(), 0, NULL); } }
static int xor(void) { int e = ve(); for (;;) { bos(); if (*p != '^') return e; p++; e = pd(XOR, e, ve(), 0, NULL); } }
static int ifade(void) { int e = xor(); for (;;) { bos(); if (*p != '|') return e; p++; e = pd(VEYA, e, xor(), 0, NULL); } }

/* desen agacini e-graph'a ekle; desen degiskenleri (tek buyuk harf) ikameden */
static int ik[128];                               /* desen degiskeni -> e-sinif + 1 */
static int desen_mi(const Desen *d) { return d->op == DEG && isupper((unsigned char)d->ad[0]) && !d->ad[1]; }
static int yerlestir(int q) {
    Desen *d = &P[q];
    if (desen_mi(d)) return bul(ik[(int)d->ad[0]] - 1);
    if (d->op == DEG || d->op == SAB) return ekle(d->op, -1, -1, d->d, d->ad);
    int a = yerlestir(d->a), b = d->b >= 0 ? yerlestir(d->b) : -1;
    if (d->op == FONK && sabit_var[a]) {          /* yerlesik fonksiyonlar sabitler uzerinde */
        uint64_t x = sabit_d[a];
        if (!strcmp(d->ad, "log2") && x) return ekle(SAB, -1, -1, 63 - __builtin_clzll(x), NULL);
        if (!strcmp(d->ad, "us2")) return ekle(SAB, -1, -1, x && !(x & (x - 1)), NULL);
    }
    return ekle(d->op, a, b, 0, d->op == FONK ? d->ad : NULL);
}

/* ---- yazdirma ---- */
static void sinif_yaz(int s) { printf("s%d", bul(s)); }
static void dugum_yaz(int n) {
    EDugum *x = &D[n];
    if (x->op == DEG) printf("%s", x->ad);
    else if (x->op == SAB) printf("%llu", (unsigned long long)x->d);
    else if (x->op == FONK) { printf("%s(", x->ad); sinif_yaz(x->a); if (x->b >= 0) { printf(", "); sinif_yaz(x->b); } printf(")"); }
    else if (x->op == DEGIL || x->op == EKSI) { printf("%s", op_ad[x->op]); sinif_yaz(x->a); }
    else { sinif_yaz(x->a); printf(" %s ", op_ad[x->op]); sinif_yaz(x->b); }
}
static void graf_yaz(void) {
    for (int s = 0; s < nd; s++) {
        if (ebeveyn[s] != s || uye_bas[s + 1] == uye_bas[s]) continue;
        printf("  s%-3d { ", s);
        for (int i = uye_bas[s]; i < uye_bas[s + 1]; i++) { if (i > uye_bas[s]) printf(", "); dugum_yaz(uye[i]); }
        printf(" }\n");
    }
}
/* bir sinifin temsil ettigi terim sayisi (donguluyse sonsuz) */
static double terim_sayisi(int kok) {
    double *t = calloc(nd, sizeof *t);
    int tur = 0, degisti = 1;
    for (; degisti && tur <= nd; tur++) {
        degisti = 0;
        for (int s = 0; s < nd; s++) {
            if (ebeveyn[s] != s) continue;
            double top = 0;
            for (int i = uye_bas[s]; i < uye_bas[s + 1]; i++) {
                EDugum *x = &D[uye[i]];
                double c = 1;
                if (x->a >= 0) c *= t[bul(x->a)];
                if (x->b >= 0) c *= t[bul(x->b)];
                top += c;
            }
            if (top > 1e300) top = 1e300;
            if (top != t[s]) { t[s] = top; degisti = 1; }
        }
    }
    double r = degisti || t[bul(kok)] >= 1e300 ? 1.0 / 0.0 : t[bul(kok)];
    free(t);
    return r;
}

/* ---- e-eslestirme: desenin bir e-sinifa butun uyma yollari (geri izleme) ---- */
typedef struct { int sol, sag, kosul; char metin[96]; } Kural;
static Kural K[256];
static int nk;
typedef struct { int kural, sinif, ik[26]; } Eslesme;
static Eslesme *E; static long ne, ekap;
static int hq[256], hs[256], nh, simdiki_kural, simdiki_kok;
static void ara(void) {
    if (!nh) {                                    /* butun hedefler saglandi: bir eslesme */
        if (ne == ekap) { ekap = ekap ? 2 * ekap : 1 << 16; E = realloc(E, ekap * sizeof *E); }
        E[ne].kural = simdiki_kural; E[ne].sinif = simdiki_kok;
        for (int i = 0; i < 26; i++) E[ne].ik[i] = ik['A' + i];
        ne++;
        return;
    }
    int q = hq[--nh], s0 = hs[nh], s = bul(s0);
    Desen *d = &P[q];
    if (desen_mi(d)) {
        int v = d->ad[0];
        if ((v == 'K' || v == 'M') && !sabit_var[s]) ;
        else if (ik[v]) { if (bul(ik[v] - 1) == s) ara(); }
        else { ik[v] = s + 1; ara(); ik[v] = 0; }
        hq[nh] = q; hs[nh++] = s0;                /* hedefi geri koy: cagirana gore yigin degismemis olmali */
        return;
    }
    for (int i = uye_bas[s]; i < uye_bas[s + 1]; i++) {
        EDugum *x = &D[uye[i]];
        if (x->op != d->op || x->d != d->d || strcmp(x->ad, d->ad)) continue;
        int eski = nh;
        if (d->a >= 0) { hq[nh] = d->a; hs[nh++] = x->a; }
        if (d->b >= 0) { hq[nh] = d->b; hs[nh++] = x->b; }
        ara();
        nh = eski;
    }
    hq[nh] = q; hs[nh++] = s0;
}

/* ---- maliyetle cikarim: her sinif icin en ucuz dugum (sabit noktaya kadar) ---- */
static int dugum_maliyeti(int op) { return op == DEG ? 0 : op == SAB ? 1 : op == CARP ? 3 : op == BOL || op == MOD ? 10 : 1; }
static int *en_iyi, *maliyet;
static void cikar(void) {
    free(en_iyi); free(maliyet);
    en_iyi = malloc(nd * sizeof *en_iyi); maliyet = malloc(nd * sizeof *maliyet);
    for (int s = 0; s < nd; s++) { maliyet[s] = 1 << 29; en_iyi[s] = -1; }
    for (int degisti = 1; degisti;) {
        degisti = 0;
        for (int n = 0; n < nd; n++) {
            EDugum *x = &D[n];
            if (!x->canli) continue;
            long c = dugum_maliyeti(x->op);
            if (x->a >= 0) c += maliyet[bul(x->a)];
            if (x->b >= 0) c += maliyet[bul(x->b)];
            int s = bul(x->sinif);
            if (c < maliyet[s]) { maliyet[s] = (int)c; en_iyi[s] = n; degisti = 1; }
        }
    }
}
static void terim_yaz(int s) {
    EDugum *x = &D[en_iyi[bul(s)]];
    if (x->op == DEG) printf("%s", x->ad);
    else if (x->op == SAB) printf("%llu", (unsigned long long)x->d);
    else if (x->op == FONK) { printf("%s(", x->ad); terim_yaz(x->a); if (x->b >= 0) { printf(", "); terim_yaz(x->b); } printf(")"); }
    else if (x->op == DEGIL || x->op == EKSI) { printf("%s", op_ad[x->op]); terim_yaz(x->a); }
    else { printf("("); terim_yaz(x->a); printf(" %s ", op_ad[x->op]); terim_yaz(x->b); printf(")"); }
}

static double simdi(void) { struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec + t.tv_nsec * 1e-9; }

int main(int argc, char **argv) {
    setvbuf(stdout, NULL, _IOLBF, 0);
    if (argc >= 3 && !strcmp(argv[1], "goster")) {
        p = argv[2];
        int kok = yerlestir(ifade());
        for (int i = 3; i < argc; i++) {          /* "sol = sag": iki tarafi ekle ve birlestir */
            char *esit = strchr(argv[i], '=');
            *esit = 0;
            p = argv[i]; int a = yerlestir(ifade());
            p = esit + 1; int b = yerlestir(ifade());
            birlestir(a, b);
        }
        yeniden_kur();
        graf_yaz();
        int dn, sn; sayim(&dn, &sn);
        printf("%d e-dugum, %d e-sinif; kok s%d, temsil edilen terim sayisi %g\n", dn, sn, bul(kok), terim_sayisi(kok));
        return 0;
    }
    if (argc < 4 || strcmp(argv[1], "doygun")) {
        fprintf(stderr, "kullanim: egraf goster 'ifade' ['sol = sag' ...] | egraf doygun kurallar.txt 'ifade' [-iz] [-tur N] [-sinir N]\n");
        return 2;
    }
    int iz = 0, en_cok_tur = 30, dugum_siniri = 200000;
    for (int i = 4; i < argc; i++) {
        if (!strcmp(argv[i], "-iz")) iz = 1;
        else if (!strcmp(argv[i], "-tur")) en_cok_tur = atoi(argv[++i]);
        else if (!strcmp(argv[i], "-sinir")) dugum_siniri = atoi(argv[++i]);
    }
    FILE *f = fopen(argv[2], "r");
    if (!f) { perror(argv[2]); return 1; }
    char satir[256];
    while (fgets(satir, sizeof satir, f)) {      /* "sol -> sag [? kosul]" ya da "sol <-> sag" */
        char *ok = strstr(satir, "->");
        if (satir[0] == '#' || !ok) continue;
        satir[strcspn(satir, "\n")] = 0;
        int iki_yon = ok > satir && ok[-1] == '<';
        char *soru = strchr(ok, '?');
        snprintf(K[nk].metin, sizeof K[nk].metin, "%s", satir);
        if (iki_yon) ok[-1] = 0;
        *ok = 0; if (soru) *soru = 0;
        p = satir; K[nk].sol = ifade();
        p = ok + 2; K[nk].sag = ifade();
        K[nk].kosul = -1;
        if (soru) { p = soru + 1; K[nk].kosul = ifade(); }
        nk++;
        if (iki_yon) { K[nk] = K[nk - 1]; K[nk].sol = K[nk - 1].sag; K[nk].sag = K[nk - 1].sol; nk++; }
    }
    p = argv[3];
    int kok = yerlestir(ifade());
    yeniden_kur();
    cikar();
    printf("girdi:  "); terim_yaz(kok); printf("   (maliyet %d)\n", maliyet[bul(kok)]);
    double t0 = simdi();
    int dn, sn, tur;
    for (tur = 1; tur <= en_cok_tur; tur++) {
        ne = 0;                                   /* once butun eslesmeleri topla ... */
        for (int r = 0; r < nk; r++)
            for (int s = 0; s < nd; s++) {
                if (ebeveyn[s] != s || uye_bas[s + 1] == uye_bas[s]) continue;
                simdiki_kural = r; simdiki_kok = s;
                memset(ik, 0, sizeof ik);
                hq[0] = K[r].sol; hs[0] = s; nh = 1;
                ara();
            }
        int once_d, once_s; sayim(&once_d, &once_s);
        for (long i = 0; i < ne; i++) {           /* ... sonra hepsini birden uygula */
            memset(ik, 0, sizeof ik);
            for (int k = 0; k < 26; k++) ik['A' + k] = E[i].ik[k];
            Kural *r = &K[E[i].kural];
            if (r->kosul >= 0) { int c = yerlestir(r->kosul); if (!sabit_var[c] || !sabit_d[c]) continue; }
            birlestir(E[i].sinif, yerlestir(r->sag));
            if (nd > dugum_siniri) break;
        }
        yeniden_kur();
        sayim(&dn, &sn);
        if (iz) { cikar(); printf("  tur %2d: %6ld eslesme, %7d e-dugum, %6d e-sinif, en iyi maliyet %d\n", tur, ne, dn, sn, maliyet[bul(kok)]); }
        if (dn == once_d && sn == once_s) { printf("doygunluk: %d. turda yeni bir sey eklenmedi\n", tur); break; }
        if (nd > dugum_siniri) { printf("dugum siniri asildi (%d)\n", dugum_siniri); break; }
    }
    if (tur > en_cok_tur) printf("tur siniri (%d) doldu\n", en_cok_tur);
    double t1 = simdi();
    cikar();
    sayim(&dn, &sn);
    printf("e-graph: %d e-dugum, %d e-sinif, kok %g terim temsil ediyor; %.3f s\n", dn, sn, terim_sayisi(kok), t1 - t0);
    printf("cikti:  "); terim_yaz(kok); printf("   (maliyet %d)\n", maliyet[bul(kok)]);
    return 0;
}
```

</details>

