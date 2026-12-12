---
title: "20.19 Örneklerden üretici sentezi"
description: "Tanım yerine örnek: kullanıcının verdiği birkaç girdi–çıktı çiftinden bir dizgi dönüştürücüsü sentezlemek (programming by example, FlashFill); dizgi dönüştürme DSL'i: birleştirme, sabit ve alt dizgi, mutlak ve sözcük sınıflarıyla tanımlı konumlar; her örnek için çıktı konumları üzerinde bir sürüm uzayı çizgesi ve örnekler arasında kesişim; 202 satırlık ornek aracı ve ürettiği C fonksiyonu; adlardan baş harf, tarih biçimi, e-posta alanı, dosya yolu; tek örnekle yanlış genelleme ('.12.' sabiti, orta adın kalması) ve ikinci örnekle düzelmesi; DSL'in ifade edemedikleri; Ders 19.11'deki CEGIS'le bağlantı: kullanıcı, doğrulayıcı."
---

Bu fazın bütün üreticileri bir **tanımdan** çalıştı: bir gramer, bir makine tanımı, kurallar, şablonlar. Tanımı yazmak bir programcının işi. Ama bir dönüştürücüye en çok ihtiyaç duyanların çoğu programcı değil: bir tablodaki 5000 adı "A. Lovelace" biçimine çevirmek isteyen bir ofis çalışanı ne düzenli ifade ne de şablon yazmak istiyor. İstediği şey, bir iki örnek göstermek ve gerisinin kendiliğinden yapılması. Bu ders, örneklerden bir **dönüştürücü programı** sentezleyen ve onu C'ye çeviren bir araç yazıyor: Gulwani'nin 2011'deki **FlashFill**'inin (Excel 2013'ten beri "Hızlı Doldurma") küçük bir hali. Ders 19.10–19.11'deki program sentezinin, bu fazın üreticileriyle buluştuğu yer.

---

## 1. Dil

Sentezin ilk kararı, aranacak programların dili. Çok güçlü bir dil (bütün C) aramayı imkânsız kılar ve birkaç örneğe uyan sonsuz program olur; çok zayıf bir dil işe yarayan dönüştürmeleri ifade edemez. FlashFill'in seçimi, metin dönüştürmeleri için kurulmuş küçük bir DSL. Bizimki onun bir alt kümesi:

```text
program := Birlestir(atom, ..., atom)
atom    := Sabit("metin") | Alt(konum, konum)
konum   := Mutlak(k)                      k. karakterden önce (k < 0: sondan sayarak)
         | Konum(r1, r2, c)               solunda r1 ile biten, sağında r2 ile başlayan c. yer (c < 0: sondan)
r       := Sayi | Buyuk | Kucuk | Harf | AlfaSayi | Bosluk | '.' | ',' | '-' | '@' | '/' | Basla | Son | _
```

Çıktı, sabit metinlerin ve girdinin alt dizgilerinin art arda eklenmesi. Bir alt dizginin sınırları **konum ifadeleriyle** veriliyor ve asıl güç burada: `Konum(Bosluk, Harf, 1)` "ilk boşluktan sonra bir harfin başladığı yer", girdinin uzunluğu değişse de aynı anlamı taşıyor. Sözcük sınıfları maksimal diziler: `Sayi`, `2026-12-11`'de `2026`, `12` ve `11`'e uyuyor; `_` (boş) her yere.

## 2. Sürüm uzayı

Bir örnek ("Ada Lovelace" → "A. Lovelace") verildiğinde, ona uyan **bütün** programların kümesini temsil etmek istiyoruz. Bu küme büyük ama yapılı: çıktının her `[i, j)` parçası, birçok farklı atomla üretilebilir. Çıktıdaki her konum bir düğüm, her `[i, j)` parçası için bir kenar ve kenarın üzerinde o parçayı üretebilen atomların kümesi:

```text
   "A. Lovelace"
    0  1  2  3 ...                                                          11
    ●──●──●──●─────────────────────────────────────────────────────────────●
    │A │. │  │L o v e l a c e
    └─ kenar [0,1): Sabit("A"), Alt(Mutlak(0), Mutlak(1)), Alt(Konum(Basla, Buyuk, 1), Konum(Buyuk, Kucuk, 1)), ...
```

Girdi "Ada Lovelace"te "A" bir kez geçiyor (0. konumda); bu geçişin başını ve sonunu veren konum ifadelerinin her birleşimi bir `Alt` atomu. Konum 0, `Mutlak(0)`, `Mutlak(-13)`, `Konum(Basla, Buyuk, 1)`, `Konum(_, Harf, 1)`, ... ile ifade edilebiliyor; konum 1, `Mutlak(1)`, `Konum(Buyuk, Kucuk, 1)`, ... ile. Çizgedeki her yol, örneğe uyan bir program. Bu yapıya Mitchell'in (1982) terimiyle bir **sürüm uzayı** (version space) deniyor: bütün tutarlı hipotezlerin, açıkça listelenmeden, sıkıştırılmış temsili.

İki örnek verilince ikisine birden uyan programlar, iki çizgenin **kesişimi**: düğümler (*i*₁, *i*₂) çiftleri, kenarlar iki örnekte de aynı atomla üretilebilen parçalar. `Sabit` için iki parçanın aynı metin olması, `Alt` için iki örnekte de doğru konumu veren **ortak** konum ifadeleri gerekiyor:

```c
/* iki ornekte (x1, k1) ve (x2, k2) konumlarini birlikte veren en iyi ifade; yoksa tur = -1 */
static Konum ortak(const char **x, const int *k, int ne) {
    static Konum a[1024], b[1024];
    int na = konumlar(x[0], k[0], a);
    Konum en = {-1, 0, 0, 0}; int enp = 1 << 30;
    for (int i = 0; i < na; i++) {
        int hepsi = 1;
        for (int e = 1; e < ne && hepsi; e++) hepsi = konum_hesapla(x[e], a[i]) == k[e];
        if (hepsi && konum_puani(a[i]) < enp) { en = a[i]; enp = konum_puani(a[i]); }
    }
    ...
```

Birinci örnekteki konumu veren her ifade öteki örneklerde hesaplanıyor; hepsinde doğru konumu veren ifadeler kesişimde kalıyor. FlashFill bu kesişimi kümeleri sembolik tutarak yapıyor; biz, küçük girdiler için, birinci örneğin ifadelerini listeleyip sınıyoruz.

## 3. Sıralama

Kesişim çizgesinde hâlâ birçok yol var: hangisini seçmeli? Örneklere uyan programların hepsi örneklerde doğru; fark, **görülmemiş** girdilerde. Seçim bir **önyargı** (inductive bias), ve FlashFill'in başarısının büyük kısmı bu önyargının iyi ayarlanmasından geliyor (Singh ve Gulwani, 2015). Bizimki birkaç kural, `konum_puani` ve kenar maliyetinde:

- Uzun bir `Sabit` pahalı (karakter başına 20): girdiden kopyalanabilen şeyi sabit yazmak, genellemeyi öldürüyor.
- `Mutlak` konumlar pahalı: "3. karakter" bir sonraki girdide anlamını yitiriyor; sözcük sınıfları ise yapıyı yakalıyor.
- `_` (boş) sınıf ve büyük sıra numaraları cezalı: `Konum(Bosluk, Harf, 1)`, `Konum(_, Harf, 2)`'den iyi.

Çizge döngüsüz (kenarlar hep ileri), dolayısıyla en ucuz yol, düğümleri sırayla işleyen bir dinamik programlama: Faz 9'daki DAG'da en kısa yol.

## 4. Sonuçlar

```text
$ ./ornek "Ada Lovelace" "A. Lovelace" -- "Grace Hopper" "Alan Turing" "Edsger Dijkstra"
1 ornek, 66 kenar, maliyet 70
Birlestir(Alt(Konum(Basla, Buyuk, 1), Konum(Buyuk, Kucuk, 1)), Sabit("."), Alt(Konum(Kucuk, Bosluk, 1), Konum(Kucuk, Son, 1)))
  Grace Hopper             -> G. Hopper
  Alan Turing              -> A. Turing
  Edsger Dijkstra          -> E. Dijkstra
```

Tek bir örnekten, insanın yazacağına benzer bir program: ilk büyük harf, bir nokta ve **ilk sözcüğün bittiği yerden** sona kadar (boşluk dahil, ". Lovelace" böyle oluşuyor). Üç yeni girdide doğru. Ama:

```text
$ ./ornek "Ada Lovelace" "A. Lovelace" -- "Donald E. Knuth"
  Donald E. Knuth          -> D. E. Knuth
```

Program "ilk sözcükten sonrası"nı alıyor; tek örnekte bu, "son sözcük" ile ayırt edilemezdi. İkinci bir örnek gösterelim:

```text
$ ./ornek "Ada Lovelace" "A. Lovelace" "Donald E. Knuth" "D. Knuth" -- "Alan Turing" "Grace Brewster Hopper" "Edsger Dijkstra"
2 ornek, 51 kenar, maliyet 74
Birlestir(Alt(Konum(Basla, Buyuk, 1), Konum(Buyuk, Kucuk, 1)), Sabit("."), Alt(Konum(_, Bosluk, -1), Konum(Kucuk, Son, 1)))
  Alan Turing              -> A. Turing
  Grace Brewster Hopper    -> G. Hopper
  Edsger Dijkstra          -> E. Dijkstra
```

Kesişim, "ilk boşluk" ifadesini eledi (Knuth örneğinde yanlış konumu veriyor); geriye "**son** boşluk" (`Konum(_, Bosluk, -1)`, sondan birinci) kaldı. Hiç görülmemiş üç adlı bir girdi doğru çevrildi.

Tarihler, tek örnekle daha ilginç bir hata yapıyor:

```text
$ ./ornek "2026-12-11" "11.12.2026" -- "1984-03-07" "1971-05-02"
1 ornek, 55 kenar, maliyet 131
Birlestir(Alt(Konum('-', Sayi, -1), Konum(Sayi, Son, 1)), Sabit(".12."), Alt(Konum(Basla, Sayi, 1), Konum(Sayi, '-', 1)))
  1984-03-07               -> 07.12.1984
  1971-05-02               -> 02.12.1971
$ ./ornek "2026-12-11" "11.12.2026" "1984-03-07" "07.03.1984" -- "1971-05-02" "2000-01-31"
2 ornek, 18 kenar, maliyet 132
Birlestir(Alt(Konum('-', Sayi, -1), Konum(Sayi, Son, 1)), Sabit("."), Alt(Konum('-', Sayi, 1), Konum(Sayi, '-', -1)), Sabit("."), Alt(Konum(Basla, Sayi, 1), Konum(Sayi, '-', 1)))
  1971-05-02               -> 02.05.1971
  2000-01-31               -> 31.01.2000
```

Tek örnekte ay "12", bir **sabit** olarak öğrenildi: `Sabit(".12.")`'nin maliyeti (110), ayın bir alt dizgi olarak alınıp iki nokta eklenmesinden biraz düşük çıktı. Program örnekte doğru, ama ayı hiç girdiden okumuyor. İkinci örnekte ay farklı (03); `Sabit(".12.")` kesişimden düşüyor ve doğru program kalıyor. Kenar sayısının 55'ten 18'e inmesi, kesişimin uzayı ne kadar daralttığını gösteriyor.

Başka örnekler:

```text
$ ./ornek "ada@lovelace.org" "lovelace" -- "alan@turing.ac.uk" "grace@navy.mil"
Birlestir(Alt(Konum('@', Kucuk, 1), Konum(Kucuk, '.', 1)))
  alan@turing.ac.uk        -> turing
  grace@navy.mil           -> navy
$ ./ornek "src/faz-20/ornek.c" "ornek" "lib/x.h" "x" -- "a/b/c/dosya.txt" "tek.md"
Birlestir(Alt(Konum('/', Kucuk, -1), Konum(Kucuk, '.', 1)))
  a/b/c/dosya.txt          -> dosya
  tek.md                   -> (uygulanamadi)
$ ./ornek "ada@lovelace.org" "Ada (lovelace.org)" -- "x@y.com"
Birlestir(Sabit("Ada ("), Alt(Konum('@', Kucuk, 1), Konum(Kucuk, Son, 1)), Sabit(")"))
  x@y.com                  -> Ada (y.com)
```

Son iki örnek DSL'in sınırlarını gösteriyor. Klasörsüz bir dosya adında `/` yok; program uygulanamıyor. FlashFill bunu **koşullu** programlarla çözüyor (`Switch`: girdinin biçimine göre farklı programlar; her biçim için bir örnek). "Ada"nın baş harfini büyütmek DSL'de yok (büyük-küçük harf dönüşümü bir atom değil); sentezleyici, ifade edemediğini sabit olarak yazıyor. Bir sentezleyici, dilinin dışındaki bir dönüşümü hiçbir örnek sayısıyla öğrenemez.

## 5. Program bir üretici

Sentezlenen program bir veri; onu çalıştırmanın en hızlı yolu, Ders 20.4'ten beri bildiğimiz gibi, onu **koda** çevirmek:

```text
$ ./ornek "Ada Lovelace" "A. Lovelace" "Donald E. Knuth" "D. Knuth" -c > bas_harf.c
```

```c
/* ornek tarafindan uretildi: "Ada Lovelace" -> "A. Lovelace", "Donald E. Knuth" -> "D. Knuth" */
#include "ornek_rt.h"
int donustur(const char *x, char *o) {
    int a, b; o[0] = 0;
    a = konum(x, 1, 11, 1, 1); b = konum(x, 1, 1, 2, 1);   /* Konum(Basla, Buyuk, 1) .. Konum(Buyuk, Kucuk, 1) */
    if (a < 0 || b < a) return 0;
    strncat(o, x + a, b - a);
    strcat(o, ".");
    a = konum(x, 1, 13, 5, -1); b = konum(x, 1, 2, 12, 1);   /* Konum(_, Bosluk, -1) .. Konum(Kucuk, Son, 1) */
    if (a < 0 || b < a) return 0;
    strncat(o, x + a, b - a);
    return 1;
}
```

```text
$ cc -O2 -o dene dene.c && ./dene "Alan Turing" "Grace Brewster Hopper" "Barbara Liskov"
Alan Turing -> A. Turing
Grace Brewster Hopper -> G. Hopper
Barbara Liskov -> B. Liskov
```

Zincir, bu fazın diliyle: kullanıcı iki örnek verdi (seviye 2'nin girdisi), `ornek` bir dönüştürücü sentezledi ve onun C kodunu yazdı (seviye 1), dönüştürücü yeni girdileri çeviriyor (seviye 0). Ders 20.1'deki `aile`'nin girdisi bir imzaydı; burada girdi **örnekler** ve programın kendisi aranarak bulunuyor.

## 6. Kullanıcı, doğrulayıcı

Ders 19.11'deki CEGIS döngüsü: sentezleyici bir aday önerir, doğrulayıcı bir karşı örnek bulur, sentezleyici yeni örneği de hesaba katar. FlashFill'de doğrulayıcı **kullanıcı**: Excel, sentezlenen programı sütunun geri kalanına uygular; kullanıcı yanlış bir satır görürse onu düzeltir ve bu düzeltme yeni bir örnek olur. Bu dersteki tarih örneği bu döngünün iki turu: "07.12.1984" yanlıştı, "07.03.1984" örneği eklendi, program düzeldi. Gulwani'nin ekibi bu turları azaltmak için iki şey yapıyor: sıralama işlevini binlerce gerçek görevden **öğrenmek** ve kullanıcıya, çıktısından en az emin olunan satırları önce göstermek (iki iyi program farklı sonuç veriyorsa o satır belirsiz).

Bu fikrin genelleştirilmiş hali Microsoft'un **PROSE** çerçevesi (Polozov ve Gulwani, OOPSLA 2015, "FlashMeta"): bir DSL'in gramerinden ve her işlecin "ters anlamından" (çıktıdan girdiye nasıl gidilir), o DSL için örneklerden sentezleyen bir aracı **üretiyor**. Sentezleyici üreten bir sistem: bu fazın başlığının sentez dünyasındaki karşılığı.

---

## Alıştırmalar

**1** – "ada lovelace" → "Ada Lovelace" dönüşümü bu DSL'de ifade edilebilir mi? DSL'e hangi atomu eklemelisin ve sürüm uzayına nasıl girer?

**2** – Tarih örneğinde tek örnekle `Sabit(".12.")` seçildi. Maliyet ayarıyla bunu önlemek mümkün mü? Hangi ayar, başka bir örnekte zarar verir?

**3** – `konumlar` fonksiyonu bir konum için kaç ifade üretebilir? 30 karakterlik bir girdi ve 15 karakterlik bir çıktı için kesişimsiz çizgenin kenar sayısının üst sınırı ne? FlashFill neden ifadeleri tek tek listelemiyor?

**4** – Koşullu programları (`Switch`) eklemek için örnekleri gruplara ayırmak gerekir. Hangi örneklerin aynı programla açıklanabileceğini nasıl bulursun? Grup sayısını küçük tutmak neden önemli?

<details>
<summary>Cevaplar</summary>

**1** – Hayır: çıktıdaki "A", girdide yok (girdide "a" var) ve bir `Sabit("A")` yeni adlarda yanlış olur. DSL'e `BuyukHarf(atom)` gibi bir dönüşüm atomu eklenmeli; sürüm uzayında `[i, j)` kenarı için, girdide büyük harfe çevrilince `cikti[i:j]`'ye eşit olan alt dizgiler de aranır. FlashFill'in ardılları (FlashFill++ ve Excel'in sonraki sürümleri) büyük-küçük harf, sayı biçimlendirme ve tarih ayrıştırma gibi "anlamsal" atomlar ekliyor.

**2** – `Sabit`'in karakter başı maliyetini artırmak (ör. 20 yerine 40) ayı alt dizgi olarak seçtirir. Ama gerçekten sabit olan parçaları (bir ülke kodu, bir birim adı) da alt dizgi olarak aramaya zorlar; girdide tesadüfen aynı karakterler varsa (örneğin "12" başka bir yerde geçiyorsa) yanlış bir alt dizgi seçilir. Sıralama bir denge ve tek bir ağırlık her görevde doğru olamaz; FlashFill'in sıralamayı veriden öğrenmesinin nedeni bu.

**3** – Her (*r*₁, *r*₂) çifti en fazla iki ifade (baştan ve sondan sıra), artı iki `Mutlak`: 14 × 14 × 2 + 2 = 394. Çıktının her [*i*, *j*) parçası (15 · 16 / 2 = 120) için girdideki her geçişin başı ve sonu için bu kadar ifade: kenar başına yüz binlerce `Alt` atomu. FlashFill bunları listelemiyor, **kümeler** olarak tutuyor: bir konumun ifadeleri (r₁ kümesi, r₂ kümesi, sıra) üçlüleri; kesişim kümelerin kesişimiyle yapılıyor. Bu, uzayın üstel büyüklüğüne rağmen polinom zamanda çalışmayı sağlıyor.

**4** – Açgözlü bir yaklaşım: bütün örnekleri tek programla açıklamayı dene; olmuyorsa, birlikte açıklanabilen en büyük örnek kümesini bul (kesişimi boş olmayan), kalanlara özyinelemeyle devam et. Her grup için ayrıca **ayırt edici** bir koşul (hangi girdilerin bu gruba girdiği: "girdide `/` var mı?") sentezlemek gerekir. Grup sayısı küçük tutulmalı, çünkü her grup daha az örnekle öğreniliyor ve aşırı uyum (her örneğe ayrı bir sabit program) riski artıyor: "en basit açıklama" önyargısı koşullu programlarda da geçerli.

</details>

---

## Kaynaklar

- Sumit Gulwani, "Automating String Processing in Spreadsheets Using Input-Output Examples", *POPL* 2011 (FlashFill).
- Rishabh Singh ve Sumit Gulwani, "Predicting a Correct Program in Programming by Example", *CAV* 2015.
- Oleksandr Polozov ve Sumit Gulwani, "FlashMeta: A Framework for Inductive Program Synthesis", *OOPSLA* 2015.
- Tessa Lau, Steven A. Wolfman, Pedro Domingos ve Daniel S. Weld, "Programming by Demonstration Using Version Space Algebra", *Machine Learning* 53, 2003.
- Tom M. Mitchell, "Generalization as Search", *Artificial Intelligence* 18(2), 1982.
- Sumit Gulwani, Oleksandr Polozov ve Rishabh Singh, *Program Synthesis*, Foundations and Trends in Programming Languages 4(1–2), 2017, Bölüm 7.

**Sıradaki ders:** Üreticilerin doğruluğu. Üretilmiş üreticileri sınamak: Ders 20.4–20.7'deki özelleştiriciyi rastgele programlarla, mix denklemine karşı sınamak; bilerek eklenen hataları yakalamak; doğrulanmış derleyicilere (CompCert, CakeML) bakış.

---

## Ek: ornek.c

<details>
<summary>ornek.c</summary>

```c
/* ornek.c: orneklerden dizgi donusturucu sentezi, FlashFill'in kucuk bir hali (Ders 20.19).
   ornek "girdi1" "cikti1" ["girdi2" "cikti2"] [-c] [-- denenecek girdiler...]
   Dil: program = Birlestir(atom ...); atom = Sabit("...") | Alt(p1, p2)
        konum p = Mutlak(k) (k < 0: sondan) | Konum(r1, r2, c): soldaki r1 ile biten ve sagdaki r2 ile baslayan c. yer
   Her ornek icin cikti konumlari uzerinde bir cizge (surum uzayi) kurulur; iki ornegin cizgelerinin carpimi
   uzerinde en ucuz yol aranir. Konum ifadelerinin kumeleri sembolik olarak kesistirilir. */
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ---------------- sozcuk siniflari ---------------- */
enum { S_SAYI, S_BUYUK, S_KUCUK, S_HARF, S_ALFA, S_BOSLUK, S_NOKTA, S_VIRGUL, S_TIRE, S_AT, S_BOLU, S_BASLA, S_SON, S_BOS, NS };
static const char *const sinif_adi[] = {"Sayi", "Buyuk", "Kucuk", "Harf", "AlfaSayi", "Bosluk", "'.'", "','", "'-'", "'@'", "'/'", "Basla", "Son", "_"};
static int uyar(int s, char c) {
    switch (s) {
    case S_SAYI: return isdigit((unsigned char)c);
    case S_BUYUK: return isupper((unsigned char)c);
    case S_KUCUK: return islower((unsigned char)c);
    case S_HARF: return isalpha((unsigned char)c);
    case S_ALFA: return isalnum((unsigned char)c);
    case S_BOSLUK: return c == ' ' || c == '\t';
    case S_NOKTA: return c == '.'; case S_VIRGUL: return c == ','; case S_TIRE: return c == '-';
    case S_AT: return c == '@'; case S_BOLU: return c == '/';
    }
    return 0;
}
/* k konumunda biten (once) / baslayan (sonra) en uzun s eslesmesi var mi: tek karakterlikler hariç diziler maksimal */
static int biter(const char *x, int k, int s) {
    int n = (int)strlen(x);
    if (s == S_BOS) return 1;
    if (s == S_BASLA) return k == 0;
    if (s == S_SON) return k == n;
    if (k == 0 || !uyar(s, x[k - 1])) return 0;
    if (s >= S_NOKTA) return 1;
    return k == n || !uyar(s, x[k]);          /* maksimal dizinin sonu */
}
static int baslar(const char *x, int k, int s) {
    int n = (int)strlen(x);
    if (s == S_BOS) return 1;
    if (s == S_BASLA) return k == 0;
    if (s == S_SON) return k == n;
    if (k == n || !uyar(s, x[k])) return 0;
    if (s >= S_NOKTA) return 1;
    return k == 0 || !uyar(s, x[k - 1]);       /* maksimal dizinin basi */
}
/* ---------------- konum ifadeleri ---------------- */
typedef struct { int tur, a, b, c; } Konum;   /* tur 0: Mutlak(a); tur 1: Konum(a, b, c) */
static int konum_hesapla(const char *x, Konum p) {
    int n = (int)strlen(x);
    if (p.tur == 0) return p.a >= 0 ? (p.a <= n ? p.a : -1) : (n + 1 + p.a >= 0 ? n + 1 + p.a : -1);
    int say = 0, top = 0;
    for (int k = 0; k <= n; k++) if (biter(x, k, p.a) && baslar(x, k, p.b)) top++;
    int hedef = p.c > 0 ? p.c : top + 1 + p.c;
    for (int k = 0; k <= n; k++) if (biter(x, k, p.a) && baslar(x, k, p.b) && ++say == hedef) return k;
    return -1;
}
/* x'te k konumunu veren butun ifadeler */
static int konumlar(const char *x, int k, Konum *o) {
    int n = (int)strlen(x), m = 0;
    o[m++] = (Konum){0, k, 0, 0};
    o[m++] = (Konum){0, k - n - 1, 0, 0};
    for (int a = 0; a < NS; a++) for (int b = 0; b < NS; b++) {
        if (!biter(x, k, a) || !baslar(x, k, b) || (a == S_BOS && b == S_BOS)) continue;
        int top = 0, sira = 0;
        for (int j = 0; j <= n; j++) if (biter(x, j, a) && baslar(x, j, b)) { top++; if (j == k) sira = top; }
        o[m++] = (Konum){1, a, b, sira};
        o[m++] = (Konum){1, a, b, sira - top - 1};
    }
    return m;
}
static int konum_puani(Konum p) {               /* kucuk iyi: soz. sinifli, kucuk sira, mutlaktan once */
    if (p.tur == 0) return 40 + (p.a < 0 ? -p.a : p.a);
    int c = p.c < 0 ? -p.c : p.c;
    return (p.a == S_BOS) * 3 + (p.b == S_BOS) * 3 + (c - 1) * 4 + (p.c < 0) + (p.a == S_HARF || p.a == S_ALFA) + (p.b == S_HARF || p.b == S_ALFA);
}
static void konum_yaz(FILE *o, Konum p) {
    if (p.tur == 0) fprintf(o, "Mutlak(%d)", p.a);
    else fprintf(o, "Konum(%s, %s, %d)", sinif_adi[p.a], sinif_adi[p.b], p.c);
}
/* iki ornekte (x1, k1) ve (x2, k2) konumlarini birlikte veren en iyi ifade; yoksa tur = -1 */
static Konum ortak(const char **x, const int *k, int ne) {
    static Konum a[1024], b[1024];
    int na = konumlar(x[0], k[0], a);
    Konum en = {-1, 0, 0, 0}; int enp = 1 << 30;
    for (int i = 0; i < na; i++) {
        int hepsi = 1;
        for (int e = 1; e < ne && hepsi; e++) hepsi = konum_hesapla(x[e], a[i]) == k[e];
        if (hepsi && konum_puani(a[i]) < enp) { en = a[i]; enp = konum_puani(a[i]); }
    }
    (void)b;
    return en;
}
/* ---------------- surum uzayi: cikti konumlari ciftleri uzerinde en ucuz yol ---------------- */
#define MX 48
typedef struct { int tur; char sabit[MX]; Konum p1, p2; } Atom;   /* tur 0 sabit, 1 alt dizgi */
static const char *G[3], *C[3]; static int ne;
static int maliyet[MX][MX][MX], onceki[MX][MX][MX][3]; static Atom atom[MX][MX][MX];
static long kenar_sayisi;
/* (i) -> (j) kenari: butun orneklerde cikti[i:j] ayni atomla uretilebiliyor mu; en iyi atomu bul */
static int kenar(const int *i, const int *j, Atom *a) {
    int L0 = j[0] - i[0];
    char s0[MX]; memcpy(s0, C[0] + i[0], L0); s0[L0] = 0;
    int en = 1 << 30;
    int ayni = 1;                                  /* Sabit: butun orneklerde ayni metin */
    for (int e = 1; e < ne; e++) if (j[e] - i[e] != L0 || strncmp(C[e] + i[e], s0, L0)) ayni = 0;
    if (ayni) { a->tur = 0; strcpy(a->sabit, s0); en = 30 + 20 * L0; }
    /* Alt dizgi: her ornekte girdide cikti[i:j]'nin bir gecisi; gecislerin her secimi icin ortak konum ifadeleri */
    int occ[3][MX], nocc[3] = {0};
    for (int e = 0; e < ne; e++) {
        int L = j[e] - i[e], n = (int)strlen(G[e]);
        for (int k = 0; k + L <= n; k++) if (!strncmp(G[e] + k, C[e] + i[e], L)) occ[e][nocc[e]++] = k;
        if (!nocc[e]) return en < (1 << 30) ? en : -1;
    }
    int sec[3] = {0};
    for (;;) {
        int k1[3], k2[3];
        for (int e = 0; e < ne; e++) { k1[e] = occ[e][sec[e]]; k2[e] = k1[e] + j[e] - i[e]; }
        Konum p1 = ortak(G, k1, ne), p2 = ortak(G, k2, ne);
        if (p1.tur >= 0 && p2.tur >= 0) {
            int m = 10 + konum_puani(p1) + konum_puani(p2);
            if (m < en) { en = m; a->tur = 1; a->p1 = p1; a->p2 = p2; }
        }
        int e = 0; for (; e < ne; e++) { if (++sec[e] < nocc[e]) break; sec[e] = 0; }
        if (e == ne) break;
    }
    return en < (1 << 30) ? en : -1;
}
static int sentezle(void) {
    int n[3] = {0}; for (int e = 0; e < ne; e++) n[e] = (int)strlen(C[e]);
    for (int a = 0; a <= n[0]; a++) for (int b = 0; b <= (ne > 1 ? n[1] : 0); b++) for (int c = 0; c <= (ne > 2 ? n[2] : 0); c++) maliyet[a][b][c] = 1 << 30;
    maliyet[0][0][0] = 0;
    /* dugumleri sozluk sirasiyla isle: kenarlar yalnizca ileri gidiyor (DAG) */
    for (int a = 0; a <= n[0]; a++) for (int b = 0; b <= (ne > 1 ? n[1] : 0); b++) for (int c = 0; c <= (ne > 2 ? n[2] : 0); c++) {
        if (maliyet[a][b][c] == 1 << 30) continue;
        int i[3] = {a, b, c};
        for (int x = a + 1; x <= n[0]; x++) for (int y = (ne > 1 ? b + 1 : 0); y <= (ne > 1 ? n[1] : 0); y++) for (int z = (ne > 2 ? c + 1 : 0); z <= (ne > 2 ? n[2] : 0); z++) {
            int j[3] = {x, y, z}; Atom at; memset(&at, 0, sizeof at);
            int m = kenar(i, j, &at);
            if (m < 0) continue;
            kenar_sayisi++;
            if (maliyet[a][b][c] + m < maliyet[x][y][z]) {
                maliyet[x][y][z] = maliyet[a][b][c] + m; atom[x][y][z] = at;
                onceki[x][y][z][0] = a; onceki[x][y][z][1] = b; onceki[x][y][z][2] = c;
            }
        }
    }
    return maliyet[n[0]][ne > 1 ? n[1] : 0][ne > 2 ? n[2] : 0] < (1 << 30);
}
static Atom prog[MX]; static int nprog;
static void geri_izle(void) {
    int a = (int)strlen(C[0]), b = ne > 1 ? (int)strlen(C[1]) : 0, c = ne > 2 ? (int)strlen(C[2]) : 0;
    nprog = 0;
    while (a || b || c) { prog[nprog++] = atom[a][b][c]; int x = onceki[a][b][c][0], y = onceki[a][b][c][1], z = onceki[a][b][c][2]; a = x; b = y; c = z; }
    for (int i = 0; i < nprog / 2; i++) { Atom t = prog[i]; prog[i] = prog[nprog - 1 - i]; prog[nprog - 1 - i] = t; }
}
static void program_yaz(void) {
    printf("Birlestir(");
    for (int i = 0; i < nprog; i++) {
        if (i) printf(", ");
        if (prog[i].tur == 0) printf("Sabit(\"%s\")", prog[i].sabit);
        else { printf("Alt("); konum_yaz(stdout, prog[i].p1); printf(", "); konum_yaz(stdout, prog[i].p2); printf(")"); }
    }
    printf(")\n");
}
static int uygula(const char *x, char *o) {      /* programi bir girdiye uygula; basarisizsa 0 */
    o[0] = 0;
    for (int i = 0; i < nprog; i++) {
        if (prog[i].tur == 0) { strcat(o, prog[i].sabit); continue; }
        int a = konum_hesapla(x, prog[i].p1), b = konum_hesapla(x, prog[i].p2);
        if (a < 0 || b < a) return 0;
        strncat(o, x + a, b - a);
    }
    return 1;
}
static void c_uret(void) {
    printf("/* ornek tarafindan uretildi: ");
    for (int e = 0; e < ne; e++) printf("\"%s\" -> \"%s\"%s", G[e], C[e], e + 1 < ne ? ", " : " */\n");
    printf("#include \"ornek_rt.h\"\nint donustur(const char *x, char *o) {\n    int a, b; o[0] = 0;\n");
    for (int i = 0; i < nprog; i++) {
        if (prog[i].tur == 0) { printf("    strcat(o, \"%s\");\n", prog[i].sabit); continue; }
        Konum p = prog[i].p1, q = prog[i].p2;
        printf("    a = konum(x, %d, %d, %d, %d); b = konum(x, %d, %d, %d, %d);   /* ", p.tur, p.a, p.b, p.c, q.tur, q.a, q.b, q.c);
        konum_yaz(stdout, p); printf(" .. "); konum_yaz(stdout, q); printf(" */\n");
        printf("    if (a < 0 || b < a) return 0;\n    strncat(o, x + a, b - a);\n");
    }
    printf("    return 1;\n}\n");
}
int main(int argc, char **argv) {
    int c = 0, i = 1;
    for (; i + 1 < argc && strcmp(argv[i], "--") && strcmp(argv[i], "-c"); i += 2) { G[ne] = argv[i]; C[ne] = argv[i + 1]; ne++; }
    if (i < argc && !strcmp(argv[i], "-c")) { c = 1; i++; }
    if (!sentezle()) { printf("tutarli program yok\n"); return 1; }
    geri_izle();
    if (c) { c_uret(); return 0; }
    printf("%d ornek, %ld kenar, maliyet %d\n", ne, kenar_sayisi,
           maliyet[strlen(C[0])][ne > 1 ? strlen(C[1]) : 0][ne > 2 ? strlen(C[2]) : 0]);
    program_yaz();
    if (i < argc && !strcmp(argv[i], "--")) i++;
    for (; i < argc; i++) { char o[256]; printf("  %-24s -> %s\n", argv[i], uygula(argv[i], o) ? o : "(uygulanamadi)"); }
    return 0;
}
```

</details>
