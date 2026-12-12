---
title: "20.16 Kendi dil tezgâhımız 1"
description: "tez: bir gramer ve ağaç kurma tanımından sözcük çözümleyici, ayrıştırıcı ve AST üreten meta-üretici. Tanım dili: kurallar, sıralı seçenekler, *, +, ?, gruplar ve '=> yapıcı' ile düğüm adları; PEG anlamı (ilk uyan seçenek, geri izleme) ve ağaç kurma kuralları; 173 satırlık ortak motor (AD, SAYI, METIN sınıfları ve gramerdeki tırnaklı sözcükler; geri izlemeli ayrıştırma yardımcıları; en uzak hata noktası); her kuralın bir C fonksiyonuna, her seçeneğin bir GNU deyim ifadesine derlenmesi; 12 satırlık hesap gramerinden 70 satırlık bir ön yüz ve VKİ programının ağacı; anlaşılır hata mesajları."
---

Ders 20.15'te bir tezgâhın ne yaptığını gördük; bu ders ve sonraki iki ders bir tane yazıyor: **`tez`**. Bu derste yalnızca tanımın ilk yarısıyla (sözdizimi) ilgileniyoruz: bir dilin gramerinden, o dilin programlarını okuyup bir ağaç kuran bir C programı üretmek. Ders 18.14'te bir sözcük çözümleyici üreteci, Ders 18.15 ve 20.11'de ayrıştırıcı üreteçleri yazmıştık; buradaki fark, ürettiğimiz şeyin **ağacı da** kurması ve bir sonraki derste aynı tanıma bir kod üreticisinin eklenecek olması.

---

## 1. Tanım dili

Bir `.tez` dosyası üç bölümden oluşuyor: dilin adı, gramer ve şablonlar (Ders 20.17). Bu dersin örneği, tanımlar ve yazdırma içeren küçük bir hesap dili:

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
```

Her kural, `|` ile ayrılmış **seçeneklerden** oluşuyor; her seçenek bir **öğe** dizisi:

| Öğe | Anlamı |
| --- | --- |
| `"olsun"`, `";"` | tırnaklı sözcük: girdide aynen bulunmalı; ağaca girmez |
| `AD`, `SAYI`, `METIN` | sözcük sınıfları: ad, sayı (`72`, `1.78`), tırnaklı dizgi |
| `Ifade` | başka bir kural |
| `X*`, `X+`, `X?` | sıfır ya da daha fazla, bir ya da daha fazla, isteğe bağlı |
| `( ... )` | gruplama |
| `=> tanim` | bu seçenek başarılı olursa kurulacak düğümün adı |

**Ağaç kurma kuralı** tek cümle: bir seçeneğin düğümünün çocukları, dizideki tırnaksız öğelerin değerleri, sırayla. `"olsun" AD "=" Ifade ";" => tanim`, iki çocuklu bir `tanim` düğümü kuruyor: ad ve ifade. `*` ve `+` bir `liste` düğümü, `?` ya öğenin kendisini ya da boş bir `yok` düğümü veriyor. `=>` yoksa: tek çocuk varsa o çocuk olduğu gibi yukarı geçiyor (`"(" Ifade ")"` gibi), birden çoksa bir `grup` düğümü kuruluyor. Ayrı bir AST tanımına (Faz 15'teki `struct`'lar, Ders 18.8'deki düğüm tipleri) gerek kalmıyor: ağacın şekli gramerden çıkıyor. Spoofax'ın SDF3'ündeki yapıcılar (`Add.Exp = Exp "+" Exp`) ve Xtext'in atamaları aynı fikrin daha zengin halleri.

**Seçenekler sıralı.** `tez` Ford'un (2004) **PEG** (parsing expression grammar) anlamını kullanıyor: seçenekler soldan sağa deneniyor ve **ilk başarılı olan** kazanıyor; bir seçenek yarıda başarısız olursa girdi konumu seçeneğin başına geri alınıyor (geri izleme). `*` ve `+` açgözlü: olabildiğince çok tekrar ediyor. Bu anlamın iki sonucu var. Birincisi, belirsizlik yok: Ders 20.11'deki sarkan `else` çakışması PEG'de ortaya çıkmıyor, çünkü sıralı seçim her zaman bir karar veriyor (programcının istediği karar olup olmadığı ayrı bir soru). İkincisi, sol özyineleme yasak: `Ifade = Ifade "+" Carpim` sonsuz bir özyinelemeye girer. Bu yüzden ifadeler, sol özyinelemesiz biçimde yazıldı: `Ifade = Carpim EkKisim*`, Ders 18.15'teki LL(1) dönüşümünün aynısı.

**Anahtar sözcükler ayrılmış değil.** `olsun`, bir `AD` sözcüğü olarak okunuyor; bir yerde `"olsun"` bekleniyorsa eşleşiyor, `AD` bekleniyorsa ad olarak da kabul edilebiliyor. Hangisinin seçileceğine seçeneklerin sırası karar veriyor. Bu esneklik, Ders 20.18'deki önyüklemede işe yarayacak: `tez`'in kendi tanımında `dil` hem bir anahtar sözcük hem bir düğüm adı.

## 2. Motor

Üretilen her programın ortak kısmı elle yazılmış bir başlıkta: `tez_motor.h` (173 satır, tamamı dersin sonunda). Üç parçası var.

**Sözcük çözümleyici.** Boşlukları ve `#` yorumlarını atlıyor; `"..."` bir METIN, rakamla başlayan bir SAYI, harfle başlayan bir AD. Geri kalan karakterler için gramerdeki tırnaklı sözcüklerin (üretilen programın verdiği `ozel` tablosu) en uzun eşleşeni aranıyor: `=>` ile `=` birlikteyse `=>` kazanıyor (Ders 20.15'teki `==` dersini unutmadık). METIN sözcükleri tırnaklar ve kaçışlarla birlikte, **olduğu gibi** saklanıyor; bunun nedenini bir sonraki derste göreceğiz.

**Ayrıştırma yardımcıları.** Bütün girdi önce bir sözcük dizisine çevriliyor; ayrıştırıcının durumu tek bir tamsayı (`konum`), dolayısıyla geri izleme `konum = k_` atamasından ibaret. `lit("=")` tırnaklı bir sözcüğü, `sinif(T_AD)` bir sınıfı bekliyor; ikisi de başarısızlıkta `NULL` döndürüyor ve hata bildirimi için o ana kadar ulaşılan **en uzak** konumu ve orada beklenen şeyi kaydediyor (`kaydet_uzak`). PEG ayrıştırıcılarının standart hata bildirme yöntemi bu: geri izleme yüzünden hatanın "gerçek" yeri, ayrıştırıcının en çok ilerleyebildiği yer.

```c
static Dugum *lit(const char *s) {                  /* tirnakli sozcuk: anahtar sozcuk ya da noktalama */
    if (sz[konum].tur != T_SON && !strcmp(sz[konum].metin, s) && (sz[konum].tur == T_OZEL || sz[konum].tur == T_AD)) { konum++; return ATLA; }
    kaydet_uzak(s); return 0;
}
static int al(Dugum *e, Dugum ***c, int *n, int *kap) {   /* dizideki bir ogeyi cocuklara ekle (tirnaklilar haric) */
    if (!e) return 0;
    if (e == ATLA) return 1;
    ...
    (*c)[(*n)++] = e; return 1;
}
static Dugum *yap(const char *tur, Dugum **c, int n, int satir) {   /* tur yoksa: tek cocuk aynen, cok cocuk "grup" */
    if (!tur && n == 1) return c[0];
    ...
}
```

`lit` başarıda özel bir `ATLA` işaretçisi döndürüyor; `al` onu "başarılı ama çocuk değil" olarak tanıyor. Tırnaklı sözcüklerin ağaca girmemesi kuralı bu iki satırda.

**Şablon motoru.** Bir sonraki dersin konusu.

## 3. Üretilen ayrıştırıcı

`tez` her kuralı bir C fonksiyonuna, her seçeneği bir **ifadeye** derliyor. Seçeneklerin denenmesi, geri izlemesi ve düğüm kurulması bir zincir halinde:

```c
static Dugum *k_Deyim(void) {
    return ({ Dugum *s_ = 0;
        if (!s_) s_ = ({ int k_ = konum, sa_ = satir_su_an(), n_ = 0, kap_ = 0; Dugum **c_ = 0; (al(lit("olsun"), &c_, &n_, &kap_) && al(sinif(T_AD), &c_, &n_, &kap_) && al(lit("="), &c_, &n_, &kap_) && al(k_Ifade(), &c_, &n_, &kap_) && al(lit(";"), &c_, &n_, &kap_)) ? yap("tanim", c_, n_, sa_) : (konum = k_, (Dugum *)0); });
        if (!s_) s_ = ({ int k_ = konum, sa_ = satir_su_an(), n_ = 0, kap_ = 0; Dugum **c_ = 0; (al(lit("yaz"), &c_, &n_, &kap_) && al(sinif(T_METIN), &c_, &n_, &kap_) && al(k_Ifade(), &c_, &n_, &kap_) && al(lit(";"), &c_, &n_, &kap_)) ? yap("yaz", c_, n_, sa_) : (konum = k_, (Dugum *)0); });
        s_; });
}
```

Her seçenek bir **GNU deyim ifadesi** (`({ ... })`, Ders 20.4'teki `let` gibi): kendi yerel değişkenleriyle (başlangıç konumu `k_`, çocuk dizisi `c_`) bir blok ve son ifadesinin değeri. Öğeler `&&` ile bağlı; biri başarısız olursa kısa devre geri kalanını atlıyor ve `?:` konumu geri alıyor. İç içe gruplar iç içe deyim ifadelerine dönüşüyor; aynı adlı değişkenler (`c_`, `k_`) iç blokta dıştakini gölgeliyor ve bu bilerek: her blok yalnızca kendi değişkenlerini görüyor, ad çakışması (Ders 18.9) sözcüksel kapsamla çözülüyor. Tekrar (`*`) bir döngüyü ifade olarak saran bir başka deyim ifadesi:

```c
static Dugum *k_Ifade(void) {
    return ({ Dugum *s_ = 0;
        if (!s_) s_ = ({ int k_ = konum, sa_ = satir_su_an(), n_ = 0, kap_ = 0; Dugum **c_ = 0; (al(k_Carpim(), &c_, &n_, &kap_) && al(({ Dugum *l_ = dugum("liste", "", satir_su_an()); for (;;) { int kk_ = konum; Dugum *e_ = k_EkKisim(); if (!e_ || konum == kk_) { konum = kk_; break; } if (e_ != ATLA) ekle(l_, e_); } l_; }), &c_, &n_, &kap_)) ? yap("ifade", c_, n_, sa_) : (konum = k_, (Dugum *)0); });
        s_; });
}
```

`konum == kk_` sınaması, hiçbir şey tüketmeden başarılı olan bir öğenin (`X?*` gibi) sonsuz döngüye girmesini önlüyor.

Neden bu biçim? Okunabilirlik için değil (okunabilir olduğu söylenemez), **sözdizimine göre yönlendirilmiş** olduğu için: her gramer yapısı, alt yapılarının çevirisini birleştiren sabit bir kalıba dönüşüyor. Bir sonraki derste bu çevirinin kendisini şablonlarla yazacağız ve Ders 20.18'de `tez`'in kendi gramerine uygulayacağız; çevirinin bağlamdan bağımsız olması bu yüzden şart.

## 4. Çalıştırmak

```text
$ ./tez hesap.tez > hesap_on.c && cc -O2 -o hesap_on hesap_on.c
$ cat vki.hsp
# vki.hsp: serinin ilk gunundeki VKI programi, hesap dilinde
olsun kilo = 72;
olsun boy = 1.78;
olsun vki = kilo / (boy * boy);
yaz "VKI" vki;
yaz "ideal kilo (VKI 22)" 22 * boy * boy;
$ ./hesap_on vki.hsp -agac
(program
  (liste
    (tanim
      kilo
      (ifade
        (carpim
          (sayi 72)
          liste)
        liste))
    ...
    (tanim
      vki
      (ifade
        (carpim
          (degisken kilo)
          (liste
            (bolu
              (parantez
                (ifade
                  (carpim
                    (degisken boy)
                    (liste
                      (carpi
                        (degisken boy))))
                  liste)))))
        liste))
    ...
```

`kilo / (boy * boy)`, bir `carpim` (ilk öğe `kilo` ve bir `bolu` listesi) olarak kuruldu; parantez kendi düğümünü aldı (`=> parantez`), çünkü bir sonraki derste üretilen kodda parantezlerin korunması gerekiyor. Boş listeler (`liste`) ve sözcükler (`kilo`, `72`) yaprak olarak görünüyor. Ağaç kuran kodu hiç yazmadık; 12 satırlık gramerden 70 satırlık bir C dosyası üretildi (motor hariç).

Hatalı girdiler:

```text
$ printf 'olsun x = 3 +;\n' > hata.hsp && ./hesap_on hata.hsp
hata.hsp:1: ';' beklenmiyordu (beklenen: SAYI)
$ printf 'olsun x = 3;\nyaz x;\n' > hata2.hsp && ./hesap_on hata2.hsp
hata2.hsp:2: 'x' beklenmiyordu (beklenen: METIN)
```

İlk hata mesajı PEG'in en uzak nokta yönteminin iyi bir örneği: `+`'dan sonra bir `Carpim` aranıyor, onun ilk seçeneği bir SAYI bekliyor; `;` bulunuyor. "Beklenen" listesi yalnızca en uzak noktadaki **ilk** beklentiyi söylüyor (SAYI; oysa AD ya da `(` de olabilirdi); bütün beklentileri toplamak bir alıştırma.

---

## Alıştırmalar

**1** – `hesap_gramer.tez`'e karşılaştırma ifadeleri (`<`, `>`, `==`) ekle. `==` ile `=`'nin sözcük çözümleyicide nasıl ayrıldığını açıkla. `Ifade`'nin önceliğini nasıl düzenlersin?

**2** – PEG'de `Birincil = AD => degisken | AD "(" Ifade ")" => cagri ;` yazılırsa ne olur? Fonksiyon çağrıları neden hiç tanınmaz? Düzeltmenin iki yolunu söyle.

**3** – Hata bildirimini, en uzak noktada beklenen **bütün** sözcükleri listeleyecek şekilde değiştir (`beklenen: SAYI, AD, '('`). `kaydet_uzak` neyi farklı yapmalı?

**4** – Geri izleme, kötü yazılmış bir gramerde üstel süre alabilir. Hangi gramer kalıbı buna yol açar? Ford'un **packrat** ayrıştırması (her kural ve konum için sonucu bellekte tutmak) süreyi doğrusala nasıl indirir ve bunun bellek bedeli ne?

<details>
<summary>Cevaplar</summary>

**1** – Örneğin `Ifade = Toplam (Karsi Toplam)? => karsilastir ;` ve `Karsi = "<" => kucuk | ">" => buyuk | "==" => esit ;` (eski `Ifade`, `Toplam` adını alır). Sözcük çözümleyici noktalama için en uzun tırnaklı sözcüğü seçtiği için `==`, `=`'den önce eşleşiyor; `olsun x = 3` içindeki tek `=` ise `==`'ye uymadığı için `=` olarak kalıyor. Öncelik, kuralların iç içeliğiyle (karşılaştırma toplamadan, toplama çarpmadan dışta) ifade ediliyor: Ders 15'teki öncelik basamakları.

**2** – İlk seçenek `AD` olduğu için her ad, `degisken` olarak hemen kabul edilir; PEG ilk başarılı seçenekte durduğu için ikinci seçenek hiç denenmez. `f(3)` girdisinde `f` bir değişken olur ve `(` beklenmeyen bir sözcük olarak bir üst seviyede hataya yol açar. Düzeltmeler: daha uzun seçeneği öne almak (`AD "(" Ifade ")" => cagri | AD => degisken`), ya da ortak öneki çarpanlarına ayırmak (`AD Argumanlar? => ad_ya_da_cagri`). PEG'de seçeneklerin sırası anlamın bir parçası; bağlamdan bağımsız gramerlerdeki gibi değişme özelliği yok.

**3** – `beklenen`'i tek bir dizgi yerine bir küme yap: `konum > en_uzak` ise kümeyi boşalt ve yeni beklentiyi ekle; `konum == en_uzak` ise yalnızca ekle. Hata anında kümenin bütün elemanlarını yaz. Bu, Ders 20.11'deki LR durumunun beklenen sözcüklerini tablodan listelemenin PEG'deki karşılığı.

**4** – Ortak bir öneki paylaşan ve her biri geç başarısız olan seçenekler: `A = B "x" | B "y" | B "z"` ve `B`'nin kendisi de aynı yapıda ise, her seviyede `B` üç kez yeniden ayrıştırılır; iç içe *k* seviyede 3^*k*. Packrat ayrıştırması, (kural, konum) çifti için sonucu (başarı, yeni konum, düğüm) bir tabloda saklar; aynı çift ikinci kez istenince tablo okunur. Her çift en fazla bir kez hesaplandığı için süre O(kural sayısı × girdi uzunluğu). Bedel, aynı boyutta bir tablo: büyük girdilerde bellek, girdinin kendisinin onlarca katı olabilir; bu yüzden çoğu PEG aracı belleğe almayı seçici yapıyor. Ders 20.4'teki bellek ve Ders 20.10'daki talep güdümlü değerlendirme ile aynı fikir.

</details>

---

## Kaynaklar

- Bryan Ford, "Parsing Expression Grammars: A Recognition-Based Syntactic Foundation", *POPL* 2004.
- Bryan Ford, "Packrat Parsing: Simple, Powerful, Lazy, Linear Time", *ICFP* 2002.
- Terence Parr, *The Definitive ANTLR 4 Reference*, Pragmatic Bookshelf, 2013 (ağaç kurma ve hata bildirimi).
- Lennart C. L. Kats, Eelco Visser ve Guido Wachsmuth, "Pure and Declarative Syntax Definition: Paradise Lost and Regained", *Onward!* 2010 (SDF'de yapıcılar).
- Roberto Ierusalimschy, "A Text Pattern-Matching Tool Based on Parsing Expression Grammars", *Software: Practice and Experience* 39(3), 2009 (LPeg).

**Sıradaki ders:** Kendi dil tezgâhımız 2. Aynı tanıma şablonlar eklemek: ağaçtan kod üreten katman ve onunla bir tanımdan iki ayrı derleyici (C ve Python).

---

## Ek: tez_motor.h'nin tam kaynağı

<details>
<summary>tez_motor.h</summary>

```c
/* tez_motor.h: tez'in urettigi her programin ortak motoru (Ders 20.16-20.18).
   Elle yazildi ve uretilen programlara oldugu gibi eklenir. Uc parca:
   1. sozcuk cozumleyici: AD, SAYI, METIN siniflari ve gramerdeki tirnakli sozcukler
   2. ayristirici yardimcilari: geri izlemeli (PEG) ozyinelemeli inis icin
   3. sablon motoru: AST'yi dugum turune gore sablonlarla metne cevirir
   Uretilen program bunlarin yanina yalnizca kural fonksiyonlarini ve sablon tablosunu koyar. */
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ---------------- dugumler ---------------- */
typedef struct Dugum { const char *tur, *metin; int satir, n, kap; struct Dugum **c; } Dugum;
static Dugum *dugum(const char *tur, const char *metin, int satir) {
    Dugum *d = calloc(1, sizeof *d); d->tur = tur; d->metin = metin; d->satir = satir; return d;
}
static void ekle(Dugum *d, Dugum *c) {
    if (d->n == d->kap) { d->kap = d->kap ? 2 * d->kap : 4; d->c = realloc(d->c, sizeof *d->c * d->kap); }
    d->c[d->n++] = c;
}
static Dugum ATLA_D = {"atla", "", 0, 0, 0, 0}, *const ATLA = &ATLA_D;   /* tirnakli sozcuk: cocuk olmaz */
static Dugum *yok(void) { return dugum("yok", "", 0); }

/* ---------------- sozcuk cozumleyici ---------------- */
enum { T_SON, T_AD, T_SAYI, T_METIN, T_OZEL };
typedef struct { int tur; const char *metin; int satir; } Sozcuk;
static Sozcuk *sz; static int nsz, konum, en_uzak;
static const char *beklenen;
static const char *const *ozel;                  /* gramerdeki tirnakli sozcukler (uretilen program verir) */
static char *alt_dizgi(const char *s, int n) { char *m = malloc(n + 1); memcpy(m, s, n); m[n] = 0; return m; }
static void sozcukle(const char *g) {
    int kap = 1024, satir = 1; sz = malloc(sizeof *sz * kap); nsz = 0;
    for (;;) {
        while (*g && (isspace((unsigned char)*g) || *g == '#')) {
            if (*g == '#') { while (*g && *g != '\n') g++; continue; }
            if (*g == '\n') satir++;
            g++;
        }
        if (nsz + 1 >= kap) { kap *= 2; sz = realloc(sz, sizeof *sz * kap); }
        Sozcuk *s = &sz[nsz++]; s->satir = satir;
        if (!*g) { s->tur = T_SON; s->metin = "dosya sonu"; return; }
        const char *b = g;
        if (*g == '"') {                               /* METIN: tirnaklar ve kacislar oldugu gibi saklanir */
            for (g++; *g && *g != '"'; g++) { if (*g == '\\' && g[1]) g++; if (*g == '\n') satir++; }
            g++; s->tur = T_METIN; s->metin = alt_dizgi(b, (int)(g - b)); continue;
        }
        if (isdigit((unsigned char)*g)) {
            while (isdigit((unsigned char)*g)) g++;
            if (*g == '.' && isdigit((unsigned char)g[1])) { g++; while (isdigit((unsigned char)*g)) g++; }
            s->tur = T_SAYI; s->metin = alt_dizgi(b, (int)(g - b)); continue;
        }
        if (isalpha((unsigned char)*g) || *g == '_') {
            while (isalnum((unsigned char)*g) || *g == '_') g++;
            s->tur = T_AD; s->metin = alt_dizgi(b, (int)(g - b)); continue;   /* anahtar sozcukler de AD */
        }
        int en = 0;                                     /* noktalama: en uzun ozel sozcuk */
        for (int i = 0; ozel[i]; i++) {
            const char *o = ozel[i]; int n = (int)strlen(o);
            if (!isalpha((unsigned char)o[0]) && n > en && !strncmp(g, o, n)) en = n;
        }
        if (!en) { fprintf(stderr, "satir %d: tanimsiz karakter '%c'\n", satir, *g); exit(1); }
        s->tur = T_OZEL; s->metin = alt_dizgi(g, en); g += en;
    }
}
/* ---------------- ayristirici yardimcilari ---------------- */
static void kaydet_uzak(const char *b) { if (konum > en_uzak || (konum == en_uzak && !beklenen)) { en_uzak = konum; beklenen = b; } }
static Dugum *lit(const char *s) {                  /* tirnakli sozcuk: anahtar sozcuk ya da noktalama */
    if (sz[konum].tur != T_SON && !strcmp(sz[konum].metin, s) && (sz[konum].tur == T_OZEL || sz[konum].tur == T_AD)) { konum++; return ATLA; }
    kaydet_uzak(s); return 0;
}
static Dugum *sinif(int t) {                        /* AD, SAYI, METIN: dugumu sozcugun kendisi */
    static const char *const ad[] = {"", "AD", "SAYI", "METIN"};
    if (sz[konum].tur == t) {                        /* anahtar sozcukler ayrilmis degil: PEG sirasi karar verir */
        Dugum *d = dugum(ad[t], sz[konum].metin, sz[konum].satir); konum++; return d;
    }
    kaydet_uzak(ad[t]); return 0;
}
static int al(Dugum *e, Dugum ***c, int *n, int *kap) {   /* dizideki bir ogeyi cocuklara ekle (tirnaklilar haric) */
    if (!e) return 0;
    if (e == ATLA) return 1;
    if (*n == *kap) { *kap = *kap ? 2 * *kap : 8; *c = realloc(*c, sizeof **c * *kap); }
    (*c)[(*n)++] = e; return 1;
}
static Dugum *yap(const char *tur, Dugum **c, int n, int satir) {   /* tur yoksa: tek cocuk aynen, cok cocuk "grup" */
    if (!tur && n == 1) return c[0];
    Dugum *d = dugum(tur ? tur : "grup", "", satir);
    for (int i = 0; i < n; i++) ekle(d, c[i]);
    return d;
}
static int satir_su_an(void) { return sz[konum].satir; }

/* ---------------- sablon motoru ---------------- */
typedef struct { const char *tur, *kip, *metin; } Sablon;
static const Sablon *sablon_tablosu;              /* uretilen program verir */
static void tablolari_kur(void);                   /* uretilen programda: ozel ve sablon_tablosu'nu baglar */
static FILE *cikti;
static const char *girdi_adi = "";
static const Sablon *sablon_bul(const char *tur, const char *kip) {
    for (int i = 0; sablon_tablosu[i].tur; i++)
        if (!strcmp(sablon_tablosu[i].tur, tur) && !strcmp(sablon_tablosu[i].kip, kip)) return &sablon_tablosu[i];
    return 0;
}
static void isle(Dugum *d, const char *kip);
static void sablonu_uygula(const char *s, Dugum *d, const char *kip) {
    while (*s) {
        if (*s != '$') { fputc(*s++, cikti); continue; }
        s++;
        if (*s == '$') { s++; fputs(d->metin, cikti); continue; }            /* $$: sozcugun metni */
        if (*s == '#') { s++; fprintf(cikti, "%d", d->satir); continue; }  /* $#: satir numarasi */
        if (*s == '<') { s++; fputs(girdi_adi, cikti); continue; }           /* $<: girdi dosyasinin adi */
        if (*s == '*') { s++; for (int i = 0; i < d->n; i++) isle(d->c[i], kip); continue; }
        if (!isdigit((unsigned char)*s)) { fputc('$', cikti); continue; }
        int i = 0; while (isdigit((unsigned char)*s)) i = i * 10 + (*s++ - '0');
        char k[32]; const char *kk = "";                  /* $1 varsayilan kipte; $1@kip o kipte */
        if (*s == '@') { int m = 0; s++; while (isalnum((unsigned char)*s) || *s == '_') k[m++] = *s++; k[m] = 0; kk = k; }
        if (i < 1 || i > d->n) { fprintf(stderr, "sablon: %s dugumunun %d. cocugu yok\n", d->tur, i); exit(1); }
        Dugum *c = d->c[i - 1];
        if (*s == '[') {                                  /* $1[ayirac]: listenin ogelerini ayiracla birlestir */
            const char *b = ++s; while (*s && *s != ']') s++;   /* ayiracin icindeki delikler ust dugumun */
            int n = (int)(s - b); if (*s) s++;
            char *ay = alt_dizgi(b, n);
            for (int j = 0; j < c->n; j++) { if (j) sablonu_uygula(ay, d, kip); isle(c->c[j], kk); }
        } else isle(c, kk);
    }
}
static int koken = -1;                             /* TEZ_KOKEN ortam degiskeni: her sablonun kokenini yorum olarak yaz */
static void isle(Dugum *d, const char *kip) {
    const Sablon *s = sablon_bul(d->tur, kip);
    if (koken < 0) koken = getenv("TEZ_KOKEN") != NULL;
    if (s && koken && d->satir) fprintf(cikti, "/*[%s%s%s %s:%d]*/", d->tur, *kip ? "@" : "", kip, girdi_adi, d->satir);
    if (s) { sablonu_uygula(s->metin, d, kip); return; }
    if (d->n == 0) { if (!*kip && strcmp(d->tur, "yok")) fputs(d->metin, cikti); return; }   /* sozcuk: metni */
    for (int i = 0; i < d->n; i++) isle(d->c[i], kip);                    /* sablon yok: cocuklar sirayla */
}
static void agac_yaz(Dugum *d, int girinti) {       /* S-ifadesi; yapraklari ayni satirda */
    if (!d->n) { fprintf(cikti, "%s", *d->metin ? d->metin : d->tur); return; }
    int duz = 1; for (int i = 0; i < d->n; i++) if (d->c[i]->n) duz = 0;
    fprintf(cikti, "(%s", d->tur);
    for (int i = 0; i < d->n; i++) {
        if (duz) fputc(' ', cikti); else fprintf(cikti, "\n%*s", girinti + 2, "");
        agac_yaz(d->c[i], girinti + 2);
    }
    fputc(')', cikti);
}
static char *dosya_oku(const char *yol) {
    FILE *f = fopen(yol, "rb"); if (!f) { perror(yol); exit(1); }
    fseek(f, 0, SEEK_END); long n = ftell(f); fseek(f, 0, SEEK_SET);
    char *m = malloc(n + 1); n = (long)fread(m, 1, n, f); m[n] = 0; fclose(f); return m;
}
/* girdiyi ayristir; basarisizsa en uzak noktadaki beklentiyi bildir */
static Dugum *baslangic(void);
static Dugum *ayristir(const char *yol) {
    girdi_adi = yol; sozcukle(dosya_oku(yol));
    konum = 0; en_uzak = 0; beklenen = 0;
    Dugum *d = baslangic();
    if (!d || sz[konum].tur != T_SON) {
        if (d && konum >= en_uzak) { en_uzak = konum; beklenen = "dosya sonu"; }
        fprintf(stderr, "%s:%d: '%s' beklenmiyordu", yol, sz[en_uzak].satir, sz[en_uzak].metin);
        if (beklenen) fprintf(stderr, " (beklenen: %s)", beklenen);
        fputc('\n', stderr); exit(1);
    }
    return d;
}
#ifndef TEZ_MAIN_YOK
int main(int argc, char **argv) {
    if (argc < 2) { fprintf(stderr, "kullanim: %s girdi [-agac]\n", argv[0]); return 2; }
    cikti = stdout; tablolari_kur();
    Dugum *d = ayristir(argv[1]);
    if (argc > 2 && !strcmp(argv[2], "-agac")) { agac_yaz(d, 0); fputc('\n', cikti); return 0; }
    isle(d, "");
    return 0;
}
#endif
```

</details>
