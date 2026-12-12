---
title: "20.22 Faz projesi"
description: "Kendini üretebilen mini dil tezgâhı: 173 satırlık motor, 44 satırlık kendi tanımı ve yalnızca önyükleme için 80 satırlık elle yazılmış tohum; Faz 18'in durum makinesi dilinin 46 satırlık bir tanımla yeniden yazılması ve turnikenin derlenmesi; sembol tablosu olmayan şablonlarda değişken ile parametreyi ayırmanın bir hilesi; aynı gramerden ikinci arka uç olarak Graphviz diyagramı ve bunun için motora eklenen üst bağlam deliği; tezgâh yolu ile Ders 20.7'deki Futamura yolunun 300 rastgele olay dizisinde aynı sonucu vermesi; sekiz denetimli sınama paketi ve onun bulduğu iki hata; Faz 18'deki elle yazılmış prot'la karşılaştırma; Faz 20'nin özeti."
---

Bu fazın son projesi, fazın tezini tek bir sistemde topluyor: bir dil tanımından o dilin araçlarını üreten **ve kendi tanımını da aynı yolla derleyen** bir tezgâh. Ders 20.16–20.18'de `tez`'i kurduk ve önyükledik; bu derste onu gerçek bir işe koşuyoruz: Faz 18'in durum makinesi dilini sıfırdan, yalnızca bir tanım yazarak yeniden elde etmek. Sonra tezgâhın tamamını, yaptığı her iddiayı sınayan bir paketle koruma altına alıyoruz.

---

## 1. Sistem

| Parça | Satır | Ne |
| --- | --- | --- |
| `tez_motor.h` | 173 | elle yazılmış: sözcük çözümleyici, PEG yardımcıları, şablon motoru, köken kipi |
| `tez.tez` | 44 | tezgâhın **kendi** tanımı: `.tez` dosyalarının grameri ve C üreten şablonlar |
| `tez0.c` | 80 | elle yazılmış tohum; yalnızca ilk önyükleme için |
| `tez1.c` | 124 | `tez.tez`'den **üretilmiş** tezgâh; dağıtılan sürüm |
| `hesap.tez`, `hesap_py.tez` | 22, 20 | hesap dili: C ve Python arka uçları (Ders 20.17) |
| `makine.tez`, `makine_dot.tez` | 46, 35 | durum makinesi dili: C ve Graphviz arka uçları (bu ders) |
| `sina.sh` | 32 | sekiz denetimli sınama paketi |

Tezgâhın elle yazılmış kısmı motor (173 satır) ve tohum (80 satır; tohum ilk önyüklemeden sonra atılabilir). Geri kalan her şey tanım ya da tanımdan üretilmiş.

## 2. İkinci dil: durum makinesi

Faz 18'in `prot` dilinin, Ders 20.7'de S0 verisi olarak yazdığımız anlamıyla aynı, küçültülmüş bir hali:

```text
# turnike.mk: Ders 18.4'ten beri kullandigimiz turnike, makine dilinde
makine Turnike
olaylar jeton(deger) gec ariza onar ;
degiskenler bakiye gecen ;
durum Kilitli
  jeton(deger) eger bakiye + deger >= 50 -> Acik { bakiye = bakiye + deger - 50; yaz "kapi acildi"; }
  jeton(deger) -> Kilitli { bakiye = bakiye + deger; }
  gec -> Kilitli { yaz "alarm: jetonsuz gecis"; }
  ariza -> Bozuk
durum Acik
  gec -> Kilitli { gecen = gecen + 1; }
  jeton(deger) -> Acik { bakiye = bakiye + deger; }
  ariza -> Bozuk
durum Bozuk
  onar -> Kilitli
```

Dilin tanımı:

```text
# makine.tez: Faz 18'deki durum makinesi DSL'inin tez ile yeniden tanimi (Ders 20.22)
dil makine
gramer
  Makine    = "makine" AD Olaylar Degiskenler Durum+ => makine ;
  Olaylar   = "olaylar" Olay+ ";" => olaylar ;
  Olay      = AD "(" AD ")" => olay_p | AD => olay ;
  Degiskenler = "degiskenler" AD* ";" => degiskenler ;
  Durum     = "durum" AD Gecis* => durum ;
  Gecis     = AD Parametre? Kosul? "->" AD Eylemler? => gecis ;
  Parametre = "(" AD ")" => parametre ;
  Kosul     = "eger" Karsi => kosul ;
  Eylemler  = "{" Eylem* "}" => eylemler ;
  Eylem     = AD "=" Ifade ";" => ata | "yaz" METIN ";" => yaz ;
  Karsi     = Ifade KarsiOp Ifade => karsi ;
  KarsiOp   = ">=" => buyukesit | "<=" => kucukesit | "==" => esit | "<" => kucuk | ">" => buyuk ;
  Ifade     = Terim EkKisim* => ifade ;
  EkKisim   = "+" Terim => arti | "-" Terim => eksi ;
  Terim     = SAYI => sayi | AD => ad | "(" Ifade ")" => parantez ;
sablonlar
  makine = "/* makine derleyicisi tarafindan uretildi: $1 */\n#include <stdio.h>\n#include <string.h>\nenum {$4@durum_enum D_SAYISI };\nstatic const char *const durum_adi[] = {$4@durum_ad 0};\nenum {$2 O_SAYISI };\nstatic const char *const olay_adi[] = {$2@ad 0};\ntypedef struct { int durum; long _yok$3@alan; } $1;\n$3@makro\nstatic int $1_adim($1 *m, int o, long p) {\n    (void)p;\n    switch (m->durum) {\n$4    }\n    return 0;\n}\n" ;
  olay = " O_$1," ;
  olay_p = " O_$1," ;
  olay @ad = " \"$1\"," ;
  olay_p @ad = " \"$1\"," ;
  AD @alan = ", $$" ;
  AD @makro = "#define v_$$ (m->$$)\n" ;
  durum @durum_enum = " D_$1," ;
  durum @durum_ad = " \"$1\"," ;
  durum = "    case D_$1:\n$2        return 0;\n" ;
  gecis = "#line $# \"$<\"\n        if (o == O_$1) {$2 if ($3@kosul) {$5 m->durum = D_$4; return 1; } }\n" ;
  parametre = " long v_$1 = p; (void)v_$1;" ;
  kosul @kosul = "$1" ;
  yok @kosul = "1" ;
  eylemler = "$1" ;
  ata = " v_$1 = $2;" ;
  yaz = " printf(\"%s\\n\", $1);" ;
  karsi = "$1 $2 $3" ;
  buyukesit = ">=" ;
  kucukesit = "<=" ;
  esit = "==" ;
  kucuk = "<" ;
  buyuk = ">" ;
  arti = " + $1" ;
  eksi = " - $1" ;
  ad = "v_$1" ;
  parantez = "($1)" ;
```

Gramer 15 kural, şablonlar 27 tanım. Üretilen derleyiciyle turnikenin C'si:

```text
$ ./tez makine.tez > makine.c && cc -O2 -o makine makine.c
$ ./makine turnike.mk > turnike.c
```

```c
typedef struct { int durum; long _yok, bakiye, gecen; } Turnike;
#define v_bakiye (m->bakiye)
#define v_gecen (m->gecen)

static int Turnike_adim(Turnike *m, int o, long p) {
    (void)p;
    switch (m->durum) {
    case D_Kilitli:
#line 6 "turnike.mk"
        if (o == O_jeton) { long v_deger = p; (void)v_deger; if (v_bakiye + v_deger >= 50) { v_bakiye = v_bakiye + v_deger - 50; printf("%s\n", "kapi acildi"); m->durum = D_Acik; return 1; } }
#line 7 "turnike.mk"
        if (o == O_jeton) { long v_deger = p; (void)v_deger; if (1) { v_bakiye = v_bakiye + v_deger; m->durum = D_Kilitli; return 1; } }
#line 8 "turnike.mk"
        if (o == O_gec) { if (1) { printf("%s\n", "alarm: jetonsuz gecis"); m->durum = D_Kilitli; return 1; } }
        ...
```

Ders 18.6'daki `switch`'li üretimin aynı yapısı: durum başına bir `case`, geçiş başına bir sınama, ilk uyan geçiş uygulanıyor. Her geçişin önünde, DSL satırına dönen bir `#line` (Ders 20.21).

```text
$ echo '(jeton 20) (jeton 30) (gec) (gec) (jeton 60) (ariza) (gec) (onar) (jeton 5)' | ./surucu
kapi acildi
alarm: jetonsuz gecis
kapi acildi
(Kilitli 8 15 1)
```

Ders 20.7'de S0 yorumlayıcısının ve Futamura projeksiyonuyla derlenen kodun verdiği sonucun aynısı.

### Sembol tablosu olmadan

Bu tanımı yazarken Ders 20.17'deki sınırla karşılaştık: şablonlar bir adın **ne** olduğunu bilmiyor. `bakiye + deger` ifadesinde `bakiye` makinenin bir değişkeni (`m->bakiye`), `deger` olayın parametresi (yerel bir değişken); ama ifade şablonu (`ad = "v_$1"`) ikisini aynı biçimde yazmak zorunda. Çözüm, farkı **C'ye** bırakmak: her makine değişkeni için bir makro (`#define v_bakiye (m->bakiye)`, `AD @makro` şablonundan), her parametre için bir yerel (`long v_deger = p;`, `parametre` şablonundan). İfadeler hep `v_` önekiyle yazılıyor ve C'nin ad çözümlemesi gerisini yapıyor. Bir hile; ama öğretici bir hile: anlamsal analizi yapamayan bir üretici, onu yapabilen bir **hedef dile** devredebiliyor. Yanlış bir adı (tanımsız bir değişkeni) yine C derleyicisi, `#line` sayesinde DSL satırında bildiriyor.

## 3. Aynı gramer, ikinci arka uç: diyagram

Faz 18'in `prot`'u bir makineden C'nin yanında bir de Graphviz diyagramı üretiyordu (Ders 18.22). Aynı grameri başka şablonlarla kullanalım:

```text
# makine_dot.tez: ayni gramer, Graphviz arka ucu. Faz 18'deki durum makinesi DSL'inin tez ile yeniden tanimi (Ders 20.22)
dil makine_dot
gramer
  Makine    = "makine" AD Olaylar Degiskenler Durum+ => makine ;
  Olaylar   = "olaylar" Olay+ ";" => olaylar ;
  Olay      = AD "(" AD ")" => olay_p | AD => olay ;
  Degiskenler = "degiskenler" AD* ";" => degiskenler ;
  Durum     = "durum" AD Gecis* => durum ;
  Gecis     = AD Parametre? Kosul? "->" AD Eylemler? => gecis ;
  Parametre = "(" AD ")" => parametre ;
  Kosul     = "eger" Karsi => kosul ;
  Eylemler  = "{" Eylem* "}" => eylemler ;
  Eylem     = AD "=" Ifade ";" => ata | "yaz" METIN ";" => yaz ;
  Karsi     = Ifade KarsiOp Ifade => karsi ;
  KarsiOp   = ">=" => buyukesit | "<=" => kucukesit | "==" => esit | "<" => kucuk | ">" => buyuk ;
  Ifade     = Terim EkKisim* => ifade ;
  EkKisim   = "+" Terim => arti | "-" Terim => eksi ;
  Terim     = SAYI => sayi | AD => ad | "(" Ifade ")" => parantez ;
sablonlar
  makine = "// makine_dot tarafindan uretildi\ndigraph $1 {\n  rankdir=LR;\n  node [shape=box, style=rounded, fontname=Helvetica];\n  edge [fontname=Helvetica, fontsize=10];\n$4}\n" ;
  durum = "  $1;\n  $1 $2[\n  $1 ]\n" ;
  gecis = "-> $4 [label=\"$1$3@etiket$5@etiket\"];" ;
  kosul @etiket = " [$1]" ;
  eylemler @etiket = " /$1@etiket" ;
  ata @etiket = " $1 = $2;" ;
  yaz @etiket = " yaz;" ;
  karsi = "$1 $2 $3" ;
  buyukesit = ">=" ;
  kucukesit = "<=" ;
  esit = "==" ;
  kucuk = "<" ;
  buyuk = ">" ;
  arti = " + $1" ;
  eksi = " - $1" ;
  parantez = "($1)" ;
```

Bir kenar, kaynak durumun adını ve hedef durumun adını birlikte bilmeli: `Kilitli -> Acik`. Ama `gecis` şablonu yalnızca kendi çocuklarını görüyor; kaynak durumun adı **üst** düğümde (`durum`). Ders 20.10'un diliyle bu bir **miras** nitelik ve Ders 20.17'deki şablonlar yalnızca sentezlenmiş bilgiyi (çocuklardan yukarı) taşıyabiliyordu. Motora küçük bir ekleme bu boşluğun bir kısmını kapatıyor: bir listenin ayıracı (`$2[...]`) artık **üst düğümün** deliklerini içerebiliyor. `durum = "  $1;\n  $1 $2[\n  $1 ]\n"`, her geçişin önüne durumun adını koyuyor:

```c
            char *ay = alt_dizgi(b, n);
            for (int j = 0; j < c->n; j++) { if (j) sablonu_uygula(ay, d, kip); isle(c->c[j], kk); }
```

Motor değişti; o halde tezgâhın kendisi de yeniden önyüklenmeli. Sabit nokta korundu (`tez1.c = tez2.c`) ve hesap dilinin derleyicisi karakteri karakterine aynı kaldı: değişiklik, ayıracında `$` olmayan şablonları etkilemiyor.

```text
$ ./tez makine_dot.tez > makine_dot.c && cc -O2 -o makine_dot makine_dot.c
$ ./makine_dot turnike.mk > turnike.dot && dot -Tsvg turnike.dot -o turnike.svg
```

![Turnike makinesinin, tez ile tanımlanmış makine_dot arka ucuyla üretilen durum diyagramı](../../../assets/faz-20/turnike-tez.svg)

Etiketler, geçişin olayını, koşulunu (köşeli parantezde) ve eylemlerini (`/`'dan sonra) gösteriyor. Aynı `.mk` dosyası artık hem çalışan koda hem belgeye dönüşüyor: Ders 20.13'teki "tanım tek yerde" ilkesinin bir dil için hali.

## 4. İki yol, bir anlam

Turnikenin anlamını bu fazda iki **bağımsız** yoldan elde ettik:

- **Futamura yolu** (Ders 20.7): S0'da bir yorumlayıcı (`makine.s0`), `cogen` ile ondan türetilen derleyici.
- **Tezgâh yolu** (bu ders): bir gramer ve şablonlar (`makine.tez`), `tez` ile ondan üretilen derleyici.

İki yolun hiçbir ortak parçası yok: farklı diller (S0 ve C), farklı üreticiler (kısmi değerlendirme ve şablonlar), farklı anlam tanımları (bir yorumlayıcı ve bir çeviri). Aynı sonucu vermeleri, her ikisinin de doğru olmasının en güçlü kanıtı (Ders 20.20'deki fark testi; Wheeler'ın çeşitli çift derlemesinin bir anlam düzeyindeki hali):

```text
$ python3 fark.py 300
300 rastgele olay dizisi, 0 fark
```

Her dizide 0–60 rastgele olay (`jeton` −5 ile 60 arası parametreyle); 300 dizide son durum, geçiş sayısı ve iki değişkenin değeri iki yolda aynı.

## 5. Sınama paketi

Tezgâhın her iddiası bir denetim:

```text
#!/bin/sh
# sina.sh: tezgahin butun sinamalari (Ders 20.22). Her satir bir denetim; ilk basarisizlikta durur.
set -e
# not: "a && b" zincirinde basarisizlik set -e ile durdurmaz; her denetim kendi hatasini bildirmeli
CC="cc -std=gnu11 -O2 -w"
ok() { echo "  tamam  $1"; }
hata() { echo "  HATA   $1"; exit 1; }
# 1. onyukleme: elle yazilmis tez0 -> tez1 -> tez2 -> tez3, sabit nokta
$CC -o tez0 tez0.c
./tez0 tez.tez tez.tez > tez1.c && $CC -o tez1 tez1.c
./tez1 tez.tez > tez2.c && $CC -o tez2 tez2.c
./tez2 tez.tez > tez3.c
cmp -s tez1.c tez2.c && cmp -s tez2.c tez3.c && ok "onyukleme: tez1.c = tez2.c = tez3.c" || hata "onyukleme: tez1.c = tez2.c = tez3.c"
cp tez2 tez
# 2. hesap dili: iki arka uc, altin degerler
./tez hesap.tez > hesap.c && $CC -o hesap hesap.c
./tez hesap_py.tez > hesap_py.c && $CC -o hesap_py hesap_py.c
./hesap vki.hsp > vki.c && cc -O2 -Wall -o vki vki.c
[ "$(./vki | head -1)" = "VKI 22.7244" ] && ok "hesap -> C: VKI 22.7244" || hata "hesap -> C: VKI 22.7244"
[ "$(./hesap_py vki.hsp | python3 | head -1)" = "VKI 22.724403484408533" ] && ok "hesap -> Python: VKI 22.724403484408533" || hata "hesap -> Python: VKI 22.724403484408533"
# 3. makine dili: altin deger ve Ders 20.7'deki Futamura yoluyla fark testi
./tez makine.tez > makine.c && $CC -o makine makine.c
./makine turnike.mk > turnike.c && cc -O2 -Wall -o surucu surucu.c
[ "$(echo '(jeton 20) (jeton 30) (gec) (gec) (jeton 60) (ariza) (gec) (onar) (jeton 5)' | ./surucu -sessiz 2>&1)" = "(Kilitli 8 15 1)" ] && ok "makine -> C: (Kilitli 8 15 1)" || hata "makine -> C: (Kilitli 8 15 1)"
python3 fark.py 300 | grep -q "300 rastgele olay dizisi, 0 fark" && ok "makine: tez yolu ile mix yolu 300 rastgele dizide ayni" || hata "makine: tez yolu ile mix yolu 300 rastgele dizide ayni"
# 4. diyagram arka ucu: Graphviz kabul ediyor mu
./tez makine_dot.tez > makine_dot.c && $CC -o makine_dot makine_dot.c
./makine_dot turnike.mk | dot -Tsvg > /dev/null && ok "makine -> Graphviz: gecerli" || hata "makine -> Graphviz: gecerli"
# 5. koken kipi: uretilen C hala derleniyor
TEZ_KOKEN=1 ./hesap vki.hsp > vki_koken.c && cc -O2 -Wall -o vki_koken vki_koken.c && [ "$(./vki_koken | head -1)" = "VKI 22.7244" ] && ok "koken kipi: derlenir, ayni sonuc" || hata "koken kipi: derlenir, ayni sonuc"
TEZ_KOKEN=1 ./tez hesap.tez > hesap_koken.c && $CC -o hesap_koken hesap_koken.c && ok "koken kipinde uretilen derleyici derlenir" || hata "koken kipinde uretilen derleyici derlenir"
echo "butun sinamalar gecti"
```

```text
$ ./sina.sh
  tamam  onyukleme: tez1.c = tez2.c = tez3.c
  tamam  hesap -> C: VKI 22.7244
  tamam  hesap -> Python: VKI 22.724403484408533
  tamam  makine -> C: (Kilitli 8 15 1)
  tamam  makine: tez yolu ile mix yolu 300 rastgele dizide ayni
  tamam  makine -> Graphviz: gecerli
  tamam  koken kipi: derlenir, ayni sonuc
  tamam  koken kipinde uretilen derleyici derlenir
butun sinamalar gecti
```

Altı saniye. Paket ilk çalıştırıldığında iki hata buldu; ikisi de bu fazın derslerine birer not ekliyor.

**Köken yorumları bir yorumun içinde.** Hesap dilinin `program` şablonu, değişken adlarını bir C **blok yorumunun** içine yazıyordu: `/* ...; degiskenler: kilo boy vki */`. Köken kipinde (Ders 20.21) her şablon uygulamasının önüne bir `/*[...]*/` yorumu konuyor; blok yorumların iç içe olamaması yüzünden ilk köken yorumunun `*/`'si dıştaki yorumu kapattı ve geri kalan adlar C kodu sanıldı: `error: unknown type name 'kilo'`. Düzeltme, şablonu satır yorumuna (`//`) çevirmek. Köken bilgisini **metnin içine** gömmenin bir bedeli; Ders 20.21'de kaynak haritalarının (ayrı bir dosya) neden tercih edildiğini söylemiştik.

**Sınayıcının kendi hatası.** Paketin ilk sürümünde her denetim `komut && ok "..."` biçimindeydi ve betik `set -e` ile çalışıyordu. Kabuğun kuralına göre `&&` zincirinin içindeki bir başarısızlık `set -e`'yi tetiklemiyor: köken denetimi başarısız oldu, "tamam" satırı yazılmadı, ama betik devam edip "butun sinamalar gecti" dedi. Bir sınayıcının **başarısızlığı sessizce yutması**, hiç sınamamaktan daha tehlikeli. Her denetim artık `|| hata "..."` ile kendi başarısızlığını bildiriyor ve betiği durduruyor. Ders 20.20'deki "sınayıcıyı sınamak" sorusu burada kendi kendine cevaplandı: bir denetimin gerçekten başarısız olabildiğini görmeden ona güvenmemek.

## 6. Faz 18'e karşı

Faz 18'in projesi `prot`, aynı durum makinesi dilini (ve daha fazlasını: tip denetimi, test üretimi, belge) **elle** yazılmış on C dosyasıyla uyguluyordu: sözcük çözümleyici, ayrıştırıcı, denetleyici, yorumlayıcı ve üç üretici, toplam bin satırı aşkın. Bu dersteki durum makinesi derleyicisinin kaynağı 46 satırlık bir tanım; diyagram arka ucu 35 satır.

Karşılaştırma haksız, ve haksızlığın nerede olduğunu söylemek önemli. `prot` tipleri denetliyor, tanımsız adları kendisi bildiriyor, hata mesajları DSL kullanıcısı için yazılmış, yorumlayıcı ve üretici aynı anlamı taşıdığı bir test üreticisiyle sınanıyor. `makine.tez` bunların çoğunu yapmıyor ya da (tanımsız adlar gibi) C derleyicisine bırakıyor. Tezgâh yaklaşımının kazancı, **sözdizimi ve doğrudan çeviri** kısmının neredeyse bedava hale gelmesi; anlamsal analiz hâlâ iş istiyor ve gerçek tezgâhlar onun için ayrı meta-diller sunuyor (Ders 20.15: Statix, nitelik gramerleri). Fazın kuramsal tarafı da aynı şeyi söylüyordu: Ders 20.7'de otomatik türetilen derleyici, elle yazılmış üreticinin kontrol akışını buldu ama veri gösterimini bulamadı. Üretici üreten üreticiler işin **mekanik** kısmını ortadan kaldırıyor; alanın gerektirdiği kararlar (bir değişkenin nerede tutulacağı, hangi hatanın nasıl bildirileceği) hâlâ bir insanın.

## 7. Faz 20'nin özeti

| Bölüm | Dersler | Araç | Öne çıkan sonuç |
| --- | --- | --- | --- |
| Seviyeler | 20.1–20.3 | `aile`, `kleene`, Lisp | üretici üreten bir üretici; kendi özetini bilen program; yorumlayıcı kulesinin her katı 150–200× |
| Kısmi değerlendirme | 20.4–20.5 | `kd` | çevrimiçi ve çevrimdışı özelleştirici, BTA, genelleştirme, kopyalama kuralı |
| Futamura | 20.6–20.7 | `mix.s0`, `cogen` | üç projeksiyon gerçekten çalıştı; cogen(mix) = cogen; turnike yorumlayıcıdan 2,4× hızlı |
| Aşamalar | 20.8–20.9 | `asama.h`, C++20 | tipli kod değerleri; derleme zamanında çalışan ifade derleyicisi |
| Tanımdan üretici | 20.10–20.14 | `nitelik`, `lr`, `burg`, `isa`, `kural` | Knuth'un testi; LALR = bison; DP ile 51'e 55; LLVM ile bayt bayt aynı; 7,5× hızlı eşleştirici |
| Tezgâh | 20.15–20.18 | `vurgu`, `tez` | bir tanımdan derleyici; ilk denemede önyükleme sabit noktası |
| Örnek ve güven | 20.19–20.21 | `ornek`, `sina.py`, köken | örneklerden sentez; rastgele sınamanın bulduğu gerçek hata; katman katman hata bulma |
| Proje | 20.22 | `tez`, `makine.tez` | ikinci dil, ikinci arka uç, iki bağımsız yolun aynı anlamı |

Fazın tek cümlelik dersi, Ders 20.1'de söylediğimizin ölçülmüş hali: bir kod üreticisi de bir program, dolayısıyla o da üretilebilir. Bunu üç yoldan yaptık: bir yorumlayıcıyı **özelleştirerek** (Futamura), bir tanımı **derleyerek** (tezgâh) ve örnekleri **genelleyerek** (sentez). Üçünde de aynı soru belirleyiciydi: hangi bilgi ne zaman biliniyor? Ders 20.1'deki `aile.c`'nin `%` işaretlerinin kime ait olduğu, Ders 20.5'teki bölümleme, Ders 20.8'deki `KodI` tipi, Ders 20.9'daki şablon argümanı ve Ders 20.18'deki "bir değişiklik iki nesilde yayılır" gözlemi aynı sorunun farklı cevapları.

Faz 21 bu araçları birleştiren bitirme projeleriyle seriyi kapatıyor; Ders 21.3 (Futamura ile derleyici) ve 21.4 (tezgâhın ikinci bir DSL'i sıfırdan üretmesi), bu fazın iki ana hattının daha büyük ölçekli halleri.

---

## Alıştırmalar

**1** – `makine.tez`'e durumların giriş ve çıkış eylemlerini ekle (`durum Acik giris { yaz "acik"; }`). Bir geçişte hangi sırayla çalışmalılar (Ders 18.5)? Şablonlarda, bir geçişin **hedef** durumunun giriş eylemine nasıl erişirsin? Bu, şablonların hangi sınırına çarpıyor?

**2** – `sina.sh`'ye bir verim denetimi ekle: tezgâh yolu ile Ders 20.7'nin Futamura yolundan elde edilen turnike kodunu 10⁶ olayla ölç ve olay başına süreyi karşılaştır. Hangisinin daha hızlı olmasını beklersin, neden?

**3** – `tez.tez`'e bir `ithal` yapısı ekleyerek `makine.tez` ile `makine_dot.tez`'in grameri ortak bir dosyada tutulabilir mi? Önyükleme açısından hangi adımları izlemen gerekir?

**4** – Ders 20.6'daki `cogen`'e `makine.s0` yerine `tez`'in kendisini (S0'da yazılmış bir şablon motoru olsaydı) verseydik ne elde ederdik? Bu fazın iki ana hattı (Futamura ve tezgâh) nerede birleşiyor?

<details>
<summary>Cevaplar</summary>

**1** – Ders 18.5'teki sıra: kaynağın çıkış eylemleri, geçişin eylemleri, hedefin giriş eylemleri. Çıkış eylemleri kolay: `durum` şablonu her geçişin önüne kendi çıkış eylemlerini koyabilir (bu derste eklediğimiz üst bağlam deliğiyle). Hedefin giriş eylemleri ise ağacın **başka bir yerinde** (hedef durumun düğümünde); şablonlar bir düğümün yalnızca çocuklarını ve (ayıraçlar yoluyla) üst düğümünü görüyor, adla başka bir düğümü bulamıyor. Bu, referans nitelik gramerlerinin (Ders 20.10, JastAdd) çözdüğü sorun; şablonlarla yapılabilecek bir geçici çözüm, giriş eylemlerini her durum için bir C fonksiyonu olarak üretip (`static void giris_Acik(...)`) geçişte o fonksiyonu adıyla çağırmak: ad çözümlemesini yine C'ye bırakmak.

**2** – Tezgâh yolu daha hızlı olmalı: değişkenler `struct` alanlarında yerinde güncelleniyor, olaylar tamsayı, olay listesi yok. Futamura yolunun kodu her atamada `cons` ile yeni bir liste kuruyor ve olayları sembol olarak karşılaştırıyor (Ders 20.7'deki 5–7 ns'in nedeni). Tezgâh yolu, Ders 20.7'de "elle yazılmış üreticinin üstünlüğü" dediğimiz veri gösterimi kararlarını şablon yazarı olarak bizim verdiğimiz bir yol; Ders 18.6'daki 3,8 ns'e yakın bir sonuç beklenir.

**3** – Evet: `Dil = "dil" AD ("ithal" METIN)? "gramer" ...` ve motorda, ithal edilen dosyanın gramer kurallarını okuyup ağaca eklemek. Ama `tez.tez`'in grameri değişiyor, dolayısıyla Ders 20.18'deki iki aşamalı yol: önce özelliği, `tez.tez`'in kendisi kullanmadan ekle ve bir nesil üret; sonra ortak dosyayı oluştur; son olarak sabit noktayı yeniden doğrula. Motor değişikliği (dosya okumak) `tez0`'ı da etkiler; tohumun yeni özelliği bilmesi gerekmiyor, çünkü `tez.tez`'in kendisi `ithal` kullanmıyor.

**4** – `tez` S0'da yazılmış olsaydı (bir `.tez` dosyası ve bir dil programı alıp çıktı veren bir yorumlayıcı), `cogen` ona uygulanınca `.tez` dosyası alıp **o dilin derleyicisini** veren bir program üretirdi: `tez`'in bu fazda elle yazdığımız üretici kısmının otomatik türetilmiş hali. Şablon motoru (`isle`) dil tanımı statik, program dinamik olan bir yorumlayıcı; `cogen` onu bir derleyici üreticisine çevirir. İki hat tam burada birleşiyor: bir tezgâh, bir "dil tanımı yorumlayıcısının" üretici uzantısı. Bu fazda tezgâhı elle (şablonlarla) kurduk, ama kuramsal olarak Futamura'nın üçüncü projeksiyonunun bir örneği.

</details>

---

## Kaynaklar

- Neil D. Jones, Carsten K. Gomard ve Peter Sestoft, *Partial Evaluation and Automatic Program Generation*, Prentice Hall, 1993.
- Lennart C. L. Kats ve Eelco Visser, "The Spoofax Language Workbench", *OOPSLA* 2010.
- Sebastian Erdweg ve diğerleri, "The State of the Art in Language Workbenches", *SLE* 2013.
- Bryan Ford, "Parsing Expression Grammars", *POPL* 2004.
- Terence Parr, "Enforcing Strict Model-View Separation in Template Engines", *WWW* 2004.
- Ken Thompson, "Reflections on Trusting Trust", *Communications of the ACM* 27(8), 1984.
- Martin Fowler, *Domain-Specific Languages*, Addison-Wesley, 2010.

**Sıradaki faz:** Faz 21, bitirme projeleri. Bitten meta-üreticiye kadar her katmanı kapsayan projelerle serinin kapanışı.

---

## Ek: kaynaklar

<details>
<summary>surucu.c ve fark.py</summary>

```c
/* surucu.c: uretilen Turnike makinesini olay dizisiyle calistirir: "(jeton 20) (gec) ..." stdin'den */
#include <ctype.h>
#include <stdlib.h>
#include "turnike.c"
int main(int argc, char **argv) {
    Turnike m = {0}; int n = 0, c;
    if (argc > 1 && !strcmp(argv[1], "-sessiz")) freopen("/dev/null", "w", stdout);
    while ((c = getchar()) != EOF) {
        if (c != '(') continue;
        char ad[16]; int k = 0; long p = 0;
        while ((c = getchar()) != EOF && isalpha(c) && k < 15) ad[k++] = (char)c;
        ad[k] = 0;
        if (c == ' ') scanf("%ld", &p);
        int o = 0; while (olay_adi[o] && strcmp(olay_adi[o], ad)) o++;
        n += Turnike_adim(&m, o, p);
    }
    fprintf(stderr, "(%s %d %ld %ld)\n", durum_adi[m.durum], n, m.bakiye, m.gecen);
    return 0;
}
```

```python
# fark.py: ayni turnikeyi iki bagimsiz yoldan calistirip karsilastirir (Ders 20.22)
#   yol 1: tez ile tanimlanmis makine dili -> uretilen C (surucu)
#   yol 2: Ders 20.7'deki S0 yorumlayicisi makine.s0, turnike verisiyle (kd calistir)
import random, subprocess, sys
r = random.Random(int(sys.argv[2]) if len(sys.argv) > 2 else 1)
N = int(sys.argv[1]); fark = 0
mk = open('../04/turnike.mk').read()
for t in range(N):
    olaylar = []
    for _ in range(r.randint(0, 60)):
        o = r.choice(['jeton', 'gec', 'ariza', 'onar'])
        olaylar.append(f"(jeton {r.randint(-5, 60)})" if o == 'jeton' else f"({o})")
    s = ' '.join(olaylar)
    a = subprocess.run(['./surucu', '-sessiz'], input=s, capture_output=True, text=True).stderr.strip()
    b = subprocess.run(['../04/kd', 'calistir', '../04/makine.s0', 'calistir', mk, f"({s})"], capture_output=True, text=True).stdout.strip()
    if a != b:
        fark += 1
        if fark == 1: print("FARK:", s, a, b)
print(f"{N} rastgele olay dizisi, {fark} fark")
```

</details>
