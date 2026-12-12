---
title: "20.18 Önyükleme (bootstrapping)"
description: "tez'i kendi diliyle tanımlamak: 44 satırlık tez.tez (10 kurallık gramer, 25 şablon, 7 kip) ayrıştırıcı üreten C'yi sözdizimine göre yönlendirilmiş şablonlarla yazıyor; tavuk-yumurta sorunu ve 80 satırlık elle yazılmış tez0; tez0 → tez1.c, tez1 → tez2.c, tez2 → tez3.c ve ilk denemede tez1.c = tez2.c = tez3.c sabit noktası; T diyagramlarıyla önyükleme; neden aynı çıktılar: aynı ağaç, aynı şablonlar; tanımı değiştirmek ve yeni sabit noktaya iki nesilde ulaşmak (n2 ≠ n3 = n4) ve bunun GCC'nin üç aşamalı önyüklemesiyle aynı olması; Kleene'nin sabit noktasıyla bağlantı; Thompson'ın güven sorusu ve çeşitli çift derleme."
---

Ders 20.11'de bir LR üretecinin kendi girdi biçimini kendi biçimiyle tanımlayıp ayrıştırabildiğini gördük; ama `lr`'nin kendisi elle yazılmıştı. Bu ders bir adım ileri gidiyor: `tez`'in **tamamını** (ayrıştırıcısını ve kod üreticisini) `tez`'in kendi dilinde, bir `.tez` dosyası olarak yazıyor ve `tez`'in o dosyadan kendisini üretmesini sağlıyor. Derleyici yazarlarının **önyükleme** (bootstrapping) dediği şey; adı, insanın kendi ayakkabı bağcığından çekerek kendini kaldırması saçmalığından.

---

## 1. tez, tez dilinde

Bir `.tez` dosyası bir dilin sözdizimini ve çevirisini tanımlıyor. `tez`'in kendi girdi dili de bir dil; sözdizimi Ders 20.16'da anlattığımız biçim, çevirisi ise "bir gramerden C ayrıştırıcısı ve şablon tablosu üret". O halde:

```text
# tez.tez: tez dilinin kendisi, tez dilinde (Ders 20.16-20.18).
# Gramer bolumu .tez dosyalarinin sozdizimini, sablonlar bolumu onlardan uretilecek C programini tanimlar.
dil tez
gramer
  Dil        = "dil" AD "gramer" Kural Kural* "sablonlar" Sablon* => dil ;
  Kural      = AD "=" Secenekler ";" => kural ;
  Secenekler = Secenek ("|" Secenek)* => secenekler ;
  Secenek    = Oge+ Yapici? => secenek ;
  Yapici     = "=>" AD => yapici ;
  Oge        = Birincil Nicel? => oge ;
  Nicel      = "*" => cok | "+" => bircok | "?" => belki ;
  Birincil   = "AD" => sinif_ad | "SAYI" => sinif_sayi | "METIN" => sinif_metin
             | AD => kural_cagrisi | METIN => lit | "(" Secenekler ")" => altgrup ;
  Sablon     = AD Kip? "=" METIN ";" => sablon ;
  Kip        = "@" AD => kip ;
sablonlar
  # ---- butun program: tablolar, kural fonksiyonlari, motor ----
  dil = "/* tez tarafindan uretildi: $1 dili. Elle duzenlemeyin; $1.tez dosyasini degistirin. */\n#include \"tez_motor.h\"\nstatic const char *const ozel_sozcukler[] = {\n$2@lit$3@lit    0\n};\n$2@ileri$3@ileri\nstatic Dugum *baslangic(void) { return $2@ad(); }\n$2$3\nstatic const Sablon sablonlar[] = {\n$4    {0, 0, 0}\n};\nstatic void tablolari_kur(void) { ozel = ozel_sozcukler; sablon_tablosu = sablonlar; }\n" ;
  lit @lit = "    $1,\n" ;
  kural @ileri = "static Dugum *k_$1(void);\n" ;
  kural @ad = "k_$1" ;
  # ---- her kural bir fonksiyon, her secenek geri izlemeli bir deneme ----
  kural = "static Dugum *k_$1(void) {\n    return $2;\n}\n" ;
  secenekler = "({ Dugum *s_ = 0;$1$2\n        s_; })" ;
  secenek = "\n        if (!s_) s_ = ({ int k_ = konum, sa_ = satir_su_an(), n_ = 0, kap_ = 0; Dugum **c_ = 0; ($1[ && ]) ? yap($2@yapici, c_, n_, sa_) : (konum = k_, (Dugum *)0); });" ;
  yapici @yapici = "\"$1\"" ;
  yok @yapici = "0" ;
  oge = "al($2@on$1$2@son, &c_, &n_, &kap_)" ;
  cok @on = "({ Dugum *l_ = dugum(\"liste\", \"\", satir_su_an()); for (;;) { int kk_ = konum; Dugum *e_ = " ;
  cok @son = "; if (!e_ || konum == kk_) { konum = kk_; break; } if (e_ != ATLA) ekle(l_, e_); } l_; })" ;
  bircok @on = "({ Dugum *l_ = dugum(\"liste\", \"\", satir_su_an()); int say_ = 0; for (;;) { int kk_ = konum; Dugum *e_ = " ;
  bircok @son = "; if (!e_ || konum == kk_) { konum = kk_; break; } say_++; if (e_ != ATLA) ekle(l_, e_); } say_ ? l_ : (Dugum *)0; })" ;
  belki @on = "({ int kk_ = konum; Dugum *e_ = " ;
  belki @son = "; e_ ? e_ : (konum = kk_, yok()); })" ;
  sinif_ad = "sinif(T_AD)" ;
  sinif_sayi = "sinif(T_SAYI)" ;
  sinif_metin = "sinif(T_METIN)" ;
  kural_cagrisi = "k_$1()" ;
  lit = "lit($1)" ;
  altgrup = "$1" ;
  # ---- sablon tablosu ----
  sablon = "    {\"$1\", $2@kipadi, $3},\n" ;
  kip @kipadi = "\"$1\"" ;
  yok @kipadi = "\"\"" ;
```

Gramer bölümü 10 kural: `.tez` dosyalarının sözdiziminin kendisi (Ders 20.16'daki tablonun her satırı bir kural). Şablonlar bölümü, Ders 20.16'da gösterdiğimiz C kodunu üretiyor:

- `kural` şablonu her kuralı bir fonksiyona, `secenekler` ve `secenek` şablonları seçenekleri geri izlemeli deyim ifadelerine çeviriyor.
- `oge` şablonu, nicelik çeviricisini (`cok`, `bircok`, `belki`) **iki kipte** kullanıyor: `$2@on` öğeden önce yazılacak kısmı (döngünün başı), `$2@son` sonra yazılacak kısmı (döngünün sonu) veriyor. Böylece `X*`, `X`'in çevirisini bir döngünün ortasına yerleştiriyor.
- `dil` şablonu bütün dosyayı kuruyor: `$2@lit$3@lit` gramerdeki tırnaklı sözcüklerin tablosu (yalnızca `lit` düğümlerinin `@lit` şablonu var, geri kalan her şey o kipte sessiz), `$2@ileri$3@ileri` fonksiyonların ön bildirimleri, `$2@ad` başlangıç kuralının adı, `$2$3` fonksiyonlar, `$4` şablon tablosu.

Yedi kip, tek bir ağacın yedi farklı gezintisi. Ders 20.17'nin "şablonlar yalnızca yazar, hesap yapmaz" ilkesi burada sınanıyor: bir ayrıştırıcı üreteci, hiç hesap yapmadan, yalnızca ağacın yapısını izleyerek yazılabildi. Bunu mümkün kılan, Ders 20.16'da ürettiğimiz C'nin **sözdizimine göre yönlendirilmiş** olması: FIRST kümeleri, tablolar, çakışma analizi yok; PEG'in sıralı seçimi ve geri izleme, analiz gerektirmeyen bir çeviri veriyor.

## 2. Tavuk ve yumurta

`tez.tez`'i C'ye çevirmek için bir `tez` gerekiyor; `tez`'i elde etmek için `tez.tez`'i C'ye çevirmek gerekiyor. Döngüyü kırmanın tek yolu, ilk `tez`'i **başka bir yoldan** elde etmek. Tarihte bu yol çoğu zaman bir başka dil: ilk C derleyicisi B ile, ilk Pascal derleyicisi elle çevrilmiş bir Pascal alt kümesiyle, Rust'ın ilk derleyicisi OCaml ile yazıldı.

Bizim başka yolumuz, 80 satırlık elle yazılmış bir program: **`tez0`**. İki işi var: `.tez` dosyalarını elle yazılmış özyinelemeli inişli bir ayrıştırıcıyla okumak (Ders 20.16'daki üretilen ayrıştırıcının kurduğu ağacın **aynısını** kurarak) ve şablonları bir başka `.tez` dosyasının şablonlar bölümünden alıp aynı motorla uygulamak. Kaynağı dersin sonunda; ağaç kuran fonksiyonlarından biri:

```c
static Dugum *secenek(void) {
    Dugum *l = liste(), *b;
    while ((b = birincil())) {
        int sa = b->satir; Dugum *n;
        if (bak("*")) { konum++; n = dugum("cok", "", sa); } else if (bak("+")) { konum++; n = dugum("bircok", "", sa); }
        else if (bak("?")) { konum++; n = dugum("belki", "", sa); } else n = yok();
        ekle(l, d2("oge", b, n));
    }
    Dugum *y = yok();
    if (bak("=>")) { konum++; y = d1("yapici", ad()); }
    return d2("secenek", l, y);
}
```

Gramerdeki `Secenek = Oge+ Yapici? => secenek` kuralının elle yazılmış hali: bir `liste` dolusu `oge` (her biri bir birincil ve bir nicelik ya da `yok`) ve bir `yapici` ya da `yok`.

## 3. Sabit nokta

```text
$ cc -O2 -o tez0 tez0.c
$ ./tez0 tez.tez tez.tez > tez1.c && cc -O2 -o tez1 tez1.c
$ ./tez1 tez.tez > tez2.c
$ cmp tez1.c tez2.c && echo "SABIT NOKTA: tez1.c == tez2.c"
SABIT NOKTA: tez1.c == tez2.c
$ cc -O2 -o tez2 tez2.c && ./tez2 tez.tez > tez3.c && cmp tez2.c tez3.c && echo "tez2.c == tez3.c"
tez2.c == tez3.c
```

İlk denemede. Üç program aynı 124 satırı yazdı:

- `tez0` (elle yazılmış), `tez.tez`'i okudu ve `tez.tez`'in şablonlarıyla `tez1.c`'yi yazdı.
- `tez1` (`tez1.c`'den derlenmiş; ayrıştırıcısı **üretilmiş**), `tez.tez`'i okudu ve kendi içine gömülü şablonlarla `tez2.c`'yi yazdı.
- `tez2` aynısını yaptı.

T diyagramlarıyla (Ders 20.1):

```text
       ┌───────────────┐             ┌───────────────┐             ┌───────────────┐
       │ tez  ──▶  C   │             │ tez  ──▶  C   │             │ tez  ──▶  C   │
       └───┐       ┌───┘             └───┐       ┌───┘             └───┐       ┌───┘
           │ tez0  │ (elle, C)           │ tez1  │ (tez.tez'den)       │ tez2  │ (tez.tez'den)
           └───────┘                     └───────┘                     └───────┘
  tez.tez ───────────▶ tez1.c   tez.tez ───────────▶ tez2.c   tez.tez ───────────▶ tez3.c
                         │                             ║                             ║
                         └──────────── aynı ───────────┴──────────── aynı ───────────┘
```

**Neden aynı?** Çıktı iki şeye bağlı: girdinin ağacı ve şablonlar. Şablonlar her üç durumda da `tez.tez`'in şablonlar bölümü (`tez0` onları dosyadan okuyup kaçışlarını çözüyor; `tez1` ve `tez2` onları C dizgisi olarak gömülü taşıyor ve kaçışları C derleyicisi çözmüş). Ağaç ise ya `tez0`'ın elle yazılmış ayrıştırıcısından ya da `tez.tez`'in gramerinden üretilmiş ayrıştırıcıdan geliyor; ikisi aynı ağacı kurduğu sürece çıktı aynı. Sabit nokta aslında bir **sınama**: elle yazılmış ayrıştırıcı ile üretilmiş ayrıştırıcının aynı ağacı kurduğunu, şablonların gömülmesinin kaçışları bozmadığını ve motorun her iki durumda aynı davrandığını tek bir `cmp` ile doğruluyor.

Artık `tez0`'a ihtiyaç yok. Bundan sonra `tez`'i değiştirmenin yolu `tez.tez`'i değiştirmek ve bir önceki `tez` ile yeniden üretmek; dağıtılan şey `tez1.c` (üretilmiş C) ve `tez.tez` (tanım). Bison'un dağıtımı tam olarak böyle: `parse-gram.y` (bison'un kendi gramer dosyasının bison grameri) ve ondan üretilmiş `parse-gram.c`; ikincisi, bison'u derlemek için bison gerekmesin diye depoda duruyor.

## 4. Tanımı değiştirmek

Önyüklenmiş bir aracı değiştirince ne olur? `tez.tez`'de iki değişiklik yapalım: bir düğüm adını (`altgrup` → `grupla`, hem gramerde hem şablonda) ve üretilen dosyanın başlık yorumunu (`surum 2`):

```text
$ ./tez1 tez.tez > n2.c && cc -O2 -o n2 n2.c      # eski tez, yeni tanım
$ ./n2 tez.tez > n3.c && cc -O2 -o n3 n3.c        # yeni tez, yeni tanım
$ ./n3 tez.tez > n4.c
n1 != n2
n2 != n3
n3 == n4
$ diff n2.c n3.c
1c1
< /* tez tarafindan uretildi: tez dili. Elle duzenlemeyin; tez.tez dosyasini degistirin. */
---
> /* tez tarafindan uretildi (tez dili, surum 2). Elle duzenlemeyin; tez.tez dosyasini degistirin. */
```

Yeni sabit noktaya **iki** nesilde ulaşıldı. Neden? `n2.c`'yi eski `tez1` üretti: `n2`'nin ayrıştırıcısı ve gömülü şablonları **yeni** tanımdan (düğüm adı `grupla`, başlık `surum 2`), ama `n2.c`'nin **kendi** başlık satırını eski `tez1`'in eski şablonu yazdı. `n3.c`'yi `n2` üretti ve onun şablonları yeni: başlık artık `surum 2`. `n3` ile `n4` arasında fark kalmadı. Bir değişikliğin yayılması: önce tanıma (kaynak), sonra o tanımdan derlenen araca, sonra o aracın ürettiği çıktıya.

Bu, GCC'nin `make bootstrap`'inin üç aşaması: **aşama 1**, GCC'yi sistemdeki herhangi bir C derleyicisiyle derliyor; **aşama 2**, GCC'yi aşama 1 ile; **aşama 3**, aşama 2 ile. Sonra aşama 2 ile aşama 3'ün nesne dosyaları karşılaştırılıyor (`make compare`). Aşama 2 de aşama 3 de **aynı** kaynaktan, aynı kaynaktan derlenmiş bir derleyiciyle derlendiği için aynı olmalı; fark, derleyicinin kendi kendisini yanlış derlediğinin işareti. Rust'ın `stage0`, `stage1`, `stage2`'si ve OCaml'ın depoda tuttuğu `boot/ocamlc` aynı fikrin başka biçimleri.

Bir uyarı: bazı değişiklikler iki **ayrı** adım gerektiriyor. `tez.tez`'e yeni bir sözdizimi (örneğin yeni bir nicelik) eklemek ve **aynı anda** bu sözdizimini `tez.tez`'in kendi gramerinde kullanmak mümkün değil: eski `tez1` yeni sözdizimini ayrıştıramaz. Önce özellik eski sözdizimiyle eklenir ve bir nesil üretilir; ancak ondan sonra tanım yeni özelliği kullanabilir. Derleyiciler dil özelliklerini kendi kaynaklarında hep bu yüzden bir sürüm gecikmeyle kullanıyor.

## 5. Sabit noktalar

Bu fazın üçüncü sabit noktası:

| Ders | Program | Sabit nokta |
| --- | --- | --- |
| 20.2 | `kleene`'nin ürettiği quine | ⟦*q*⟧() = *q* |
| 20.6 | `cogen` | ⟦cogen⟧(mix) = cogen |
| 20.18 | `tez1` | ⟦tez1⟧(tez.tez) = tez1.c |

Üçü de Kleene'nin özyineleme teoreminin örnekleri: bir program kendi tarifini (`kleene`'de `V` dizgisi, `cogen`'de işaretli `mix.s0`, burada `tez.tez`) girdi olarak alıp kendisini üretiyor. Farkları tarifin **düzeyinde**: quine'da tarif, programın metninin bir kopyası; `tez`'de tarif, programın **anlamının** daha üst seviyeli bir tanımı (bir gramer ve şablonlar). `tez1.c`'nin 124 satırı, `tez.tez`'in 44 satırının bir sonucu.

## 6. Güven

Önyükleme bir soru doğuruyor: `tez1.c`'ye neden güvenelim? `tez.tez`'i okuyup denetleyebiliriz; ama `tez1.c`'yi `tez0` üretti ve `tez0`'ın ne yaptığını yalnızca kaynağından biliyoruz. Ken Thompson'ın 1984'teki Turing konuşması ("Reflections on Trusting Trust") bu sorunun en ünlü hali: bir C derleyicisinin ikili dosyasına, (1) `login` programını derlerken bir arka kapı ekleyen ve (2) **C derleyicisinin kendisini** derlerken bu iki davranışı yeniden ekleyen bir kod konursa, kaynak koddan bütün izler silinse bile davranış her nesilde yeniden üretiliyor. Tekniği Ders 20.2'deki `nesil.c`'nin aynısı: kendi tarifini bilen ve onu çıktısına taşıyan bir program. Bu yüzden "kaynağı denetledik" demek, "ikili dosya kaynağa sadık" demek değil.

David A. Wheeler'ın (2005) önerdiği karşı yöntem **çeşitli çift derleme** (diverse double-compiling): derleyicinin kaynağını, bağımsız olarak elde edilmiş ve güvenilen **ikinci** bir derleyiciyle derle; elde edilen derleyiciyle kaynağı bir kez daha derle; sonucu, güvenmediğin ikili dosyayla bit bit karşılaştır. Bizim deneyimiz bunun küçük bir hali: `tez0` (elle yazılmış, `tez`'den bağımsız) ve `tez1` (üretilmiş) aynı kaynağı aynı çıktıya çevirdi. `tez0`'da bir truva atı olsaydı ve yalnızca `tez0`'da olsaydı, `tez1` ile `tez2` arasındaki karşılaştırma değil, ama `tez0`'ın çıktısıyla **başka bir bağımsız** önyüklemenin çıktısını karşılaştırmak onu ortaya çıkarırdı. Bugün tekrarlanabilir derlemeler (reproducible builds) ve GNU Guix'in 357 baytlık bir "tohum"dan bütün araç zincirini kuran **tam kaynaktan önyükleme** çalışması bu soruya verilen pratik cevaplar.

---

## Alıştırmalar

**1** – `tez0`'ın ağacı ile üretilmiş ayrıştırıcının ağacı **farklı** olsaydı sabit nokta testi ne gösterirdi? `tez0`'daki `secenek` fonksiyonunda `yok()` yerine `0` döndürülseydi hangi nesilde, nasıl bir hata görürdük?

**2** – `tez.tez`'e yeni bir nicelik ekle: `X % ","` ("virgülle ayrılmış bir ya da daha fazla X"). Gramer, şablonlar ve iki aşamalı önyükleme adımlarını yaz. Bu özelliği `tez.tez`'in kendi gramerinde (`Secenekler`'de) kullanmak hangi nesilde mümkün olur?

**3** – Önyüklemenin ilk adımında `tez0` yerine Ders 20.11'deki `lr` aracını kullanabilir miydik? Ne gerekirdi?

**4** – Wheeler'ın yöntemi bir truva atını hangi durumda **bulamaz**? (İpucu: güvenilen ikinci derleyicinin kendisi nereden geliyor?)

<details>
<summary>Cevaplar</summary>

**1** – `tez1.c` farklı çıkardı ve `tez1.c` ile `tez2.c` karşılaştırması başarısız olurdu; sabit nokta testi, iki ayrıştırıcının farkını tek bir `cmp` ile yakalıyor. `yok()` yerine `0` döndürülseydi, `tez0` `secenek`'in ikinci çocuğunu boş işaretçi olarak bırakırdı; şablon motoru `$2@yapici`'yi işlerken boş bir düğüme erişir ve `tez0` daha `tez1.c`'yi üretirken çökerdi. Hata birinci nesilde, `tez0`'da görünür.

**2** – Gramer: `Nicel = ... | "%" METIN => ayrili ;`. Şablonlar: `ayrili @on` bir liste ve ilk öğeyi deneyen bir döngünün başı; `ayrili @son` ayıracı (`lit($1)`) ve sonraki öğeyi deneyen kısım. Adımlar: (a) yeni gramer ve şablonlarla `tez1 tez.tez > n2.c` (eski `tez1` yeni sözdizimini **tanımıyor** ama `tez.tez` onu henüz kullanmıyor, sorun yok); (b) `n2` yeni sözdizimini tanıyan ilk `tez`. `Secenekler = Secenek % "|"` yazmak ancak bundan sonra, `n2` ile üretilen nesilde mümkün; ve o değişiklik ağacın şeklini de değiştirdiği için (`secenekler` artık bir liste), `secenekler` şablonunun aynı adımda uyarlanması gerekir. Bir sonraki nesilde yeni sabit nokta.

**3** – Evet, eğer `tez.tez`'in grameri LALR(1) olsaydı ve `lr`'ye ağaç kurma ve şablon uygulama yeteneği eklenseydi: `lr`'nin ürettiği ayrıştırıcı, `tez0`'ınkiyle aynı ağacı kurmalıydı. Bison'un önyüklemesi buna yakın: bison, bir önceki bison'un ürettiği ayrıştırıcıyla kendi gramer dosyasını okuyor. Önemli olan, ilk aracın **başka bir yoldan** elde edilmesi ve aynı ağacı kurması.

**4** – Güvenilen ikinci derleyicinin kendisi de aynı truva atını taşıyorsa (örneğin ikisi de aynı, zaten bozulmuş bir derleyiciyle derlenmişse). Yöntemin gücü, iki derleyicinin **bağımsız** olmasından geliyor: farklı soy, farklı derleyiciler, farklı kaynaklar. Tam kaynaktan önyükleme bu bağımsızlığın en uç hali: her şey, elle denetlenebilecek kadar küçük bir tohumdan.

</details>

---

## Kaynaklar

- Ken Thompson, "Reflections on Trusting Trust", *Communications of the ACM* 27(8), 1984.
- David A. Wheeler, "Countering Trusting Trust through Diverse Double-Compiling", *ACSAC* 2005.
- Niklaus Wirth, "The Design of a Pascal Compiler", *Software: Practice and Experience* 1(4), 1971 (önyüklemenin klasik bir anlatımı).
- GCC Installation Manual, "Building a native compiler: make bootstrap" (aşama 1–3 ve `make compare`).
- GNU Guix, "The Full-Source Bootstrap: Building from source all the way down", guix.gnu.org blogu, 2023.
- Harvey Bratman, "An Alternate Form of the 'UNCOL Diagram'", *Communications of the ACM* 4(3), 1961.

**Sıradaki ders:** Örneklerden üretici sentezi. Programcının yazdığı tanımlar yerine kullanıcının verdiği birkaç örnekten bir dönüştürücü öğrenmek: FlashFill yaklaşımı.

---

## Ek: tez0.c

<details>
<summary>tez0.c</summary>

```c
/* tez0.c: onyukleme icin elle yazilmis tez (Ders 20.18).
   tez0 girdi.tez sablon_kaynagi.tez
   .tez dosyalarini elle yazilmis bir ayristiriciyla okur (uretilen ayristiriciyla AYNI agaci kurar)
   ve sablonlari ikinci dosyanin sablonlar bolumunden alir. tez.tez'i kendisiyle isleyince tez1.c'yi uretir. */
#define TEZ_MAIN_YOK
#include "tez_motor.h"
static const char *const tez_ozel[] = {"dil", "gramer", "sablonlar", "=", ";", "|", "=>", "*", "+", "?",
                                       "AD", "SAYI", "METIN", "(", ")", "@", 0};
static Dugum *d1(const char *t, Dugum *a) { Dugum *d = dugum(t, "", a->satir); ekle(d, a); return d; }
static Dugum *d2(const char *t, Dugum *a, Dugum *b) { Dugum *d = d1(t, a); ekle(d, b); return d; }
static Dugum *liste(void) { return dugum("liste", "", satir_su_an()); }
static void bekle(const char *s) { if (!lit(s)) { fprintf(stderr, "satir %d: '%s' bekleniyordu\n", satir_su_an(), s); exit(1); } }
static Dugum *ad(void) { Dugum *d = sinif(T_AD); if (!d) { fprintf(stderr, "satir %d: ad bekleniyordu\n", satir_su_an()); exit(1); } return d; }
static int bak(const char *s) { return sz[konum].tur != T_SON && sz[konum].tur != T_METIN && !strcmp(sz[konum].metin, s); }
static Dugum *secenekler(void);
static Dugum *birincil(void) {
    int sa = satir_su_an();
    if (bak("AD")) { konum++; return dugum("sinif_ad", "", sa); }
    if (bak("SAYI")) { konum++; return dugum("sinif_sayi", "", sa); }
    if (bak("METIN")) { konum++; return dugum("sinif_metin", "", sa); }
    if (sz[konum].tur == T_AD) return d1("kural_cagrisi", ad());
    if (sz[konum].tur == T_METIN) return d1("lit", sinif(T_METIN));
    if (bak("(")) { konum++; Dugum *s = secenekler(); bekle(")"); return d1("altgrup", s); }
    return 0;
}
static Dugum *secenek(void) {
    Dugum *l = liste(), *b;
    while ((b = birincil())) {
        int sa = b->satir; Dugum *n;
        if (bak("*")) { konum++; n = dugum("cok", "", sa); } else if (bak("+")) { konum++; n = dugum("bircok", "", sa); }
        else if (bak("?")) { konum++; n = dugum("belki", "", sa); } else n = yok();
        ekle(l, d2("oge", b, n));
    }
    Dugum *y = yok();
    if (bak("=>")) { konum++; y = d1("yapici", ad()); }
    return d2("secenek", l, y);
}
static Dugum *secenekler(void) {
    Dugum *ilk = secenek(), *l = liste();
    while (bak("|")) { konum++; ekle(l, secenek()); }
    return d2("secenekler", ilk, l);
}
static Dugum *kural(void) { Dugum *a = ad(); bekle("="); Dugum *s = secenekler(); bekle(";"); return d2("kural", a, s); }
static Dugum *tez_dosyasi(const char *yol) {
    ozel = tez_ozel; sozcukle(dosya_oku(yol)); konum = 0;
    bekle("dil"); Dugum *a = ad(); bekle("gramer");
    Dugum *ilk = kural(), *kl = liste(), *sl = liste();
    while (!bak("sablonlar")) ekle(kl, kural());
    bekle("sablonlar");
    while (sz[konum].tur == T_AD) {
        Dugum *n = ad(), *k = yok();
        if (bak("@")) { konum++; k = d1("kip", ad()); }
        bekle("="); Dugum *m = sinif(T_METIN); bekle(";");
        Dugum *s = d2("sablon", n, k); ekle(s, m); ekle(sl, s);
    }
    if (sz[konum].tur != T_SON) { fprintf(stderr, "satir %d: fazlalik\n", satir_su_an()); exit(1); }
    Dugum *d = d2("dil", a, ilk); ekle(d, kl); ekle(d, sl); return d;
}
static char *kacis_coz(const char *m) {           /* "..." -> C'nin yapacagi gibi kacislari coz */
    char *o = malloc(strlen(m)), *p = o;
    for (m++; *m && *m != '"'; m++) {
        if (*m == '\\') { m++; *p++ = *m == 'n' ? '\n' : *m == 't' ? '\t' : *m; } else *p++ = *m;
    }
    *p = 0; return o;
}
static void tablolari_kur(void) {}
int main(int argc, char **argv) {
    if (argc < 3) { fprintf(stderr, "kullanim: tez0 girdi.tez sablon_kaynagi.tez\n"); return 2; }
    Dugum *s = tez_dosyasi(argv[2])->c[3];         /* sablonlar listesi */
    Sablon *t = calloc(s->n + 1, sizeof *t);
    for (int i = 0; i < s->n; i++) {
        Dugum *x = s->c[i];
        t[i].tur = x->c[0]->metin; t[i].kip = strcmp(x->c[1]->tur, "kip") ? "" : x->c[1]->c[0]->metin;
        t[i].metin = kacis_coz(x->c[2]->metin);
    }
    sablon_tablosu = t;
    Dugum *d = tez_dosyasi(argv[1]);
    cikti = stdout; isle(d, "");
    return 0;
}
```

</details>
