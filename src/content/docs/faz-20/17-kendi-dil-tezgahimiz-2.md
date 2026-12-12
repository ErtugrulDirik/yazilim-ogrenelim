---
title: "20.17 Kendi dil tezgâhımız 2"
description: "Tanımın ikinci yarısı: şablonlar. Düğüm türüne göre seçilen metin şablonları ve delikleri ($1, $1[ayıraç], $1@kip, $$, $#, $<); şablonu olmayan düğümlerin ve sözcüklerin varsayılan davranışı; kiplerle aynı ağacı birden çok kez farklı amaçla gezmek; on satırlık şablonla hesap dilinin C derleyicisi ve VKİ programının çevrilip çalıştırılması; #line ile C derleyicisinin hatayı DSL dosyasının satırında bildirmesi; aynı gramere başka şablonlar yazarak ikinci bir arka uç (Python) ve iki derleyicinin aynı sonucu vermesi; seviyeler: tez, hesap derleyicisi, üretilen C, program; şablonların sınırları ve nitelik gramerleriyle karşılaştırma."
---

Ders 20.16'da `tez`, bir gramerden ağaç kuran bir ön yüz üretti. Bir derleyiciden eksik kalan, ağaçtan kod üreten kısım. Faz 18'de bu kısmı her DSL için elle yazdık: `prot`'un `ifade_c` katlaması, `makine_tablo`'su, Ders 18.8'deki AST tabanlı üretim. Bu derste o kısmı da tanımın bir parçası yapıyoruz: **şablonlar**. Bir `.tez` dosyası artık bir dilin hem sözdizimini hem de çevirisini tanımlıyor ve `tez`, ondan o dilin **derleyicisini** üretiyor. Ders 20.1'in seviye tablosunda `tez` seviye 2'de: derleyici üreten program.

---

## 1. Şablonlar

Bir şablon, bir düğüm türüne bağlı bir metin; içindeki **delikler** düğümün çocuklarıyla dolduruluyor:

| Delik | Anlamı |
| --- | --- |
| `$1` ... `$9` | *i*. çocuğun çevirisi |
| `$1[, ]` | *i*. çocuk bir liste; elemanlarının çevirileri `, ` ile birleştirilmiş |
| `$1@kip` | *i*. çocuğun çevirisi, `kip` adlı kipte (aşağıda) |
| `$$` | düğüm bir sözcükse metni |
| `$#` | düğümün kaynak dosyadaki satır numarası |
| `$<` | girdi dosyasının adı |
| `$*` | bütün çocukların çevirileri, sırayla |

Bir düğümün çevirisi şöyle bulunuyor: türü için bir şablon varsa o uygulanıyor; yoksa çocuklarının çevirileri art arda yazılıyor; çocuğu yoksa (bir sözcükse) metni. Bu varsayılan kural sayesinde yalnızca "ilginç" düğümler için şablon yazmak gerekiyor: `ifade`, `carpim`, `sayi` gibi düğümler kendiliğinden çocuklarını birleştiriyor.

Şablonlar düz metin: bir şablonun içinde hesap, koşul ya da döngü yok. Bu, Parr'ın **StringTemplate**'inin (2004) "model ile görünümün kesin ayrılması" ilkesi: bütün kararlar ağaçta (yani gramerde) verilmiş olmalı, şablon yalnızca yazmalı. Ders 18.7'deki şablon tuzaklarının (girinti, kaçış) çoğu, şablonların ağacın yapısını izlemesiyle ortadan kalkıyor.

## 2. Hesap dilinin derleyicisi

Ders 20.16'daki gramere on şablon:

```text
# hesap.tez: tanimlar ve yazdirma iceren kucuk bir hesap dili (Ders 20.16-20.17)
dil hesap
gramer
  Program   = Deyim* => program ;
  Deyim     = "olsun" AD "=" Ifade ";" => tanim
            | "yaz" METIN Ifade ";" => yaz ;
  Ifade     = Carpim EkKisim* => ifade ;
  EkKisim   = "+" Carpim => arti | "-" Carpim => eksi ;
  Carpim    = Birincil CarpKisim* => carpim ;
  CarpKisim = "*" Birincil => carpi | "/" Birincil => bolu ;
  Birincil  = SAYI => sayi | AD => degisken | "(" Ifade ")" => parantez ;
sablonlar
  program  = "// hesap derleyicisi tarafindan uretildi; degiskenler:$1@adlar\n#include <stdio.h>\nint main(void) {\n$1    return 0;\n}\n" ;
  tanim @adlar = " $1" ;
  tanim    = "#line $# \"$<\"\n    double v_$1 = $2;\n" ;
  yaz      = "#line $# \"$<\"\n    printf(\"%s %g\\n\", $1, $2);\n" ;
  arti     = " + $1" ;
  eksi     = " - $1" ;
  carpi    = " * $1" ;
  bolu     = " / $1" ;
  degisken = "v_$1" ;
  parantez = "($1)" ;
```

Ağaçtaki her düğüm türü ya burada bir şablonla ya da varsayılan kuralla çevriliyor. `ifade` ve `carpim` şablonsuz: çocuklarını birleştiriyorlar; `arti` ve `bolu` birer işleç ve sağ işlenen ekliyor. `kilo / (boy * boy)`'un ağacı (`carpim (degisken kilo) (liste (bolu (parantez ...)))`) böylece `v_kilo / (v_boy * v_boy)` oluyor. C'nin işleç önceliği gramerinkiyle aynı olduğu için ek parantez gerekmiyor; gramerdeki açık parantezler `parantez` düğümüyle korunuyor.

```text
$ ./tez hesap.tez > hesap.c && cc -O2 -o hesap hesap.c
$ ./hesap vki.hsp > vki.c
$ cat vki.c
// hesap derleyicisi tarafindan uretildi; degiskenler: kilo boy vki
#include <stdio.h>
int main(void) {
#line 2 "vki.hsp"
    double v_kilo = 72;
#line 3 "vki.hsp"
    double v_boy = 1.78;
#line 4 "vki.hsp"
    double v_vki = v_kilo / (v_boy * v_boy);
#line 5 "vki.hsp"
    printf("%s %g\n", "VKI", v_vki);
#line 6 "vki.hsp"
    printf("%s %g\n", "ideal kilo (VKI 22)", 22 * v_boy * v_boy);
    return 0;
}
$ cc -O2 -Wall -o vki vki.c && ./vki
VKI 22.7244
ideal kilo (VKI 22) 69.7048
```

Serinin ilk gününden beri yanımızda olan VKİ programı, bu kez bir tanımdan **üretilmiş bir derleyiciyle** derlendi. Zincirin seviyeleri:

```text
hesap.tez ──tez──▶ hesap.c ──cc──▶ hesap ──(vki.hsp)──▶ vki.c ──cc──▶ vki ──▶ "VKI 22.7244"
seviye 2 girdisi                   seviye 1                         seviye 0
```

Ders 20.1'deki `aile` → `esik` → `vki_kategori` zincirinin aynısı, ama bu kez hiçbir seviyede `printf` ile metin birleştirmedik: `aile.c`'deki ters bölü patlaması yerine şablonlarda tek seviyelik kaçışlar var.

**Kaçışlar neden tek seviye?** `yaz` şablonundaki `printf(\"%s %g\\n\", ...)`, bir METIN sözcüğü. Motor METIN'leri **tırnak ve kaçışlarıyla birlikte** saklıyor (Ders 20.16) ve üretilen `hesap.c`, şablonları kaynak metinleriyle aynen bir C dizgisi olarak gömüyor:

```c
static const Sablon sablonlar[] = {
    {"program", "", "// hesap derleyicisi tarafindan uretildi; degiskenler:$1@adlar\n#include <stdio.h>\nint main(void) {\n$1    return 0;\n}\n"},
    {"tanim", "adlar", " $1"},
    {"tanim", "", "#line $# \"$<\"\n    double v_$1 = $2;\n"},
    {"yaz", "", "#line $# \"$<\"\n    printf(\"%s %g\\n\", $1, $2);\n"},
    ...
```

`.tez` dosyasındaki dizgi kaçışları C'ninkilerle aynı olduğu için kaynak metin olduğu gibi geçerli bir C dizgisi; çözme işini C derleyicisi yapıyor. Aynı ilke `yaz`'ın ilk çocuğu için de geçerli: `vki.hsp`'deki `"VKI"` sözcüğü tırnaklarıyla birlikte `printf`'in argümanı oluyor. Bir seviyenin dizgi sözdizimini bir sonraki seviyenin dizgi sözdizimiyle **aynı** seçmek, Ders 20.1'deki 2^*k* − 1 ters bölü sorununu yapısal olarak ortadan kaldırıyor.

## 3. Kipler

`program` şablonunun ilk satırı, programdaki bütün değişkenlerin adlarını bir yorum olarak yazıyor. Bunun için ağacın **ikinci** bir gezintisi gerekiyor: aynı `tanim` düğümleri bir kez bildirim olarak (`double v_kilo = 72;`), bir kez yalnızca adlarıyla çevriliyor. `$1@adlar`, birinci çocuğu (deyim listesi) `adlar` **kipinde** çeviriyor; o kipte `tanim`'in şablonu `" $1"`, geri kalan düğümlerin şablonu yok. Şablonu olmayan bir düğüm kipte de çocuklarını geziyor; ama sözcükler yalnızca varsayılan kipte yazılıyor, dolayısıyla `yaz` deyimleri bu gezintide hiçbir şey üretmiyor.

Kipler, bir ağacı birden çok geçişle işlemenin en basit yolu: Ders 20.10'daki nitelik gramerlerinde bir düğümün birden çok niteliği vardı; burada bir düğümün birden çok **çevirisi** var. Bir derleyicide tipik kullanımlar: önce bütün fonksiyonların ön bildirimleri, sonra tanımları (C'de ileri bildirim); önce bir sözcük tablosu, sonra kod. Ders 20.18'de `tez`'in kendi tanımı yedi kip kullanacak.

## 4. Hatalar DSL'in satırında

`tanim` ve `yaz` şablonları her deyimden önce bir `#line` yönergesi yazıyor (Ders 18.10): `$#` düğümün kaynak satırı, `$<` girdi dosyasının adı. Bir yazım hatasıyla:

```text
$ cat yanlis.hsp
olsun kilo = 72;
olsun boy = 1.78;
yaz "VKI" kilo / (boy * boyy);
$ ./hesap yanlis.hsp > yanlis.c && cc -O2 -o yanlis yanlis.c
yanlis.hsp:3:48: error: use of undeclared identifier 'v_boyy'; did you mean 'v_boy'?
    3 |     printf("%s %g\n", "VKI", v_kilo / (v_boy * v_boyy));
      |                                                ^~~~~~~~
      |                                                v_boy
```

Tanımsız değişkeni `hesap` derleyicisi fark etmiyor (şablonlar yalnızca yazıyor); C derleyicisi fark ediyor ve `#line` sayesinde hatayı `vki.hsp`'nin değil `yanlis.hsp`'nin 3. satırında bildiriyor. Sütun numarası üretilen C'ye ait; ama satır doğru ve hatta düzeltme önerisi (`v_boy`) DSL kullanıcısı için anlamlı. Katmanlar arası hata bulma Ders 20.21'in konusu.

## 5. İkinci bir arka uç

Gramer aynı kalırken şablonları değiştirmek başka bir dile derleyen başka bir derleyici veriyor. Aynı gramer, Python şablonlarıyla:

```text
sablonlar
  program  = "# hesap derleyicisi tarafindan uretildi (Python)\n$1" ;
  tanim    = "$1 = $2\n" ;
  yaz      = "print($1, $2)\n" ;
  arti     = " + $1" ;
  eksi     = " - $1" ;
  carpi    = " * $1" ;
  bolu     = " / $1" ;
  parantez = "($1)" ;
```

```text
$ ./tez hesap_py.tez > hesap_py.c && cc -O2 -o hesap_py hesap_py.c
$ ./hesap_py vki.hsp > vki.py && cat vki.py
# hesap derleyicisi tarafindan uretildi (Python)
kilo = 72
boy = 1.78
vki = kilo / (boy * boy)
print("VKI", vki)
print("ideal kilo (VKI 22)", 22 * boy * boy)
$ python3 vki.py
VKI 22.724403484408533
ideal kilo (VKI 22) 69.7048
```

İki derleyici, aynı programdan aynı sonucu (C'nin `%g`'si altı anlamlı basamak yazıyor) veren iki program üretti. Python şablonunda `degisken` yok: ad olduğu gibi yazılıyor (varsayılan kural). Bu, Ders 18.1'deki "bir ön yüz, birden çok arka uç" mimarisinin tanım düzeyindeki hali; LLVM'in bir IR'den birçok makineye derlemesinin küçük bir modeli. İki arka ucun tutarlılığını sınamak, Ders 18.19'daki fark testinin işi: aynı DSL programını iki yoldan çalıştırıp çıktıları karşılaştırmak.

## 6. Sınırlar

Şablonlar **sözdizimine göre yönlendirilmiş** bir çeviri: her düğümün çevirisi yalnızca çocuklarının çevirisine bağlı. Bu yaklaşımın yapamadıkları:

- **Semantik denetim.** Tanımsız değişken, tip uyuşmazlığı: şablonlar bunları göremiyor. Ders 20.10'daki nitelik gramerleri tam bu boşluğu dolduruyor (ortam miras, tip sentezlenmiş); gerçek tezgâhlarda Spoofax'ın Statix'i, JastAdd'in referans nitelik gramerleri.
- **Bağlama bağlı kararlar.** Gereksiz parantezleri kaldırmak ya da aynı alt ifadeyi bir kez hesaplamak, düğümün **konumunu** (üst işleçle önceliği) ya da başka düğümleri bilmeyi gerektiriyor.
- **Dönüşüm.** Ağacı başka bir ağaca çevirmek (sabit katlama, Ders 20.14'teki kurallar) ve sonra yazdırmak: Spoofax'ın Stratego'su, Rascal'ın desen eşleştirmesi.

`tez` bu dersin sonunda yine de tam bir zincir sunuyor: bir dil tanımından ayrıştırıcı, ağaç ve çeviri. Bir sonraki derste bu zinciri kendisine uygulayacağız: `tez`'in kendisi de bir gramer ve şablonlarla tanımlanabilir mi?

---

## Alıştırmalar

**1** – Hesap diline `eger Ifade ise Deyim* son` biçiminde bir koşul deyimi ekle; C ve Python şablonlarını yaz. Python'da girinti gerekiyor: şablonlarla nasıl sağlarsın? (İpucu: bir kip ya da girintiyi bir ön ek olarak taşıyan şablonlar.)

**2** – Bir `$1[ayıraç]` deliği ile bir `$1` deliği aynı liste için nasıl farklı sonuç verir? `Program` için `$1[\n]` yazılsaydı ne değişirdi?

**3** – C arka ucu her değişkene `v_` öneki ekliyor, Python arka ucu eklemiyor. Bir hesap programı `olsun print = 3;` içerirse iki çıktı ne olur? Önekin Ders 18.9'daki hangi soruna karşı olduğunu açıkla.

**4** – Tanımsız değişkenleri hesap derleyicisinin kendisinde yakalamak için şablonlarla hiçbir şey yapamaz mıyız? Kiplerle, "tanımlanan adlar" ve "kullanılan adlar" listelerini üreten bir yan çıktı yazmak bir başlangıç olabilir mi?

<details>
<summary>Cevaplar</summary>

**1** – Gramer: `Deyim = ... | "eger" Ifade "ise" Deyim* "son" => kosul ;`. C: `kosul = "    if ($1) {\n$2    }\n" ;` (iç deyimler zaten kendi girintisiyle yazılıyor; iç içe koşullarda girinti artmaz, ama C için bu önemsiz). Python'da girinti anlamlı. Şablon motoru girinti tutmadığı için bir yol, iç deyimleri ayrı bir kipte, önlerine dört boşluk ekleyerek yazmak: `kosul = "if $1:\n$2@ic" ;` ve `tanim @ic = "    $1 = $2\n"`. İç içe koşullar için her seviyeye bir kip gerekir; bu, motora bir "girinti" deliği (`$>`) eklemenin daha iyi bir çözüm olduğunu gösteriyor.

**2** – `$1` listenin elemanlarını aralarında hiçbir şey olmadan birleştirir (varsayılan kural); `$1[\n]` aralarına bir satır sonu koyar. `Program`'ın deyimleri zaten satır sonuyla biten şablonlara sahip olduğu için `$1[\n]` her deyimin arasına fazladan boş satır ekler.

**3** – C çıktısı `double v_print = 3;` olur ve çalışır. Python çıktısı `print = 3` olur: bu, Python'un yerleşik `print` fonksiyonunu **gölgeler** ve sonraki `print(...)` satırları `TypeError` verir. DSL'in ad uzayı ile hedef dilin ad uzayı çakışıyor; Ders 18.9'daki hijyen sorunu. Önek (ya da ayrılmış adların denetimi) üretilen kodu hedef dilin kendi adlarından koruyor.

**4** – Kısmen: iki kip, tanımlanan adları ve kullanılan adları (örneğin `degisken @kullanilan = "$1 "`) ayrı listeler halinde yazabilir; ama listeleri **karşılaştırmak** bir hesap ve şablonlar hesap yapmıyor. Bu yan çıktıyı okuyup karşılaştıran ikinci bir küçük program gerekir. Daha doğru yol, karşılaştırmayı bir nitelik olarak ifade etmek (Ders 20.10'daki `bul(E.ortam, $metin)`); tezgâhlar bu yüzden sözdizimi, statik anlam ve üretim için ayrı meta-diller sunuyor.

</details>

---

## Kaynaklar

- Terence Parr, "Enforcing Strict Model-View Separation in Template Engines", *WWW* 2004 (StringTemplate).
- Eelco Visser, "Program Transformation with Stratego/XT", *Domain-Specific Program Generation*, LNCS 3016, 2004.
- Markus Voelter ve diğerleri, *DSL Engineering*, 2013, Bölüm 11 (kod üretimi).
- Alfred V. Aho, Monica S. Lam, Ravi Sethi ve Jeffrey D. Ullman, *Compilers: Principles, Techniques, and Tools*, 2. baskı, 2006, Bölüm 5 (sözdizimine göre yönlendirilmiş çeviri).

**Sıradaki ders:** Önyükleme. `tez`'in kendi gramerini ve kendi şablonlarını bir `.tez` dosyasına yazmak ve `tez`'in kendi kendini üretmesi: ikinci nesil = üçüncü nesil.
