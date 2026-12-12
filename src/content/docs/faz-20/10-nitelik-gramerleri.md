---
title: "20.10 Nitelik gramerleri"
description: "Bir gramerin kurallarına anlam hesaplayan denklemler eklemek: Knuth'un 1968 makalesi ve ikili sayı örneği; sentezlenmiş (aşağıdan yukarı) ve miras (yukarıdan aşağı) nitelikler; 272 satırlık nitelik aracı: tanım denetimi, L-nitelikli olma denetimi, Knuth'un dairesellik testi (her ara sembol için IO çizgeleri ve sabit nokta) ve talep güdümlü bir C değerlendiricisi üretimi; '1101.01' = 13,25 ve yalnızca gereken 24 niteliğin hesaplanması; ikili sayı gramerinin tek geçişle değerlendirilemeyişi; dairesel bir gramerin hem analizde hem çalışma anında yakalanması; let ifadeleri için tip denetiminin bir nitelik gramerinden üretilmesi."
---

Faz 15'te sözdizimi için bir tanım dilimiz vardı (gramer) ve ayrıştırıcıyı ondan üretebiliyorduk (Ders 18.15). Anlam için ise yoktu: semantik analizi (tip denetimi, ad çözümleme, sabit katlama) AST'yi dolaşan elle yazılmış C fonksiyonlarıyla yaptık. Bu dersin konusu, anlam için de bir tanım dili: **nitelik gramerleri** (attribute grammars). Knuth 1968'de, sözdizimini tanımlayan gramerin her kuralına, o kuralın anlamını hesaplayan **denklemler** eklemeyi önerdi. Denklemlerden bir değerlendirici üretmek, Ders 20.16'daki dil tezgâhının ikinci ayağı olacak: gramer ayrıştırıcıyı, nitelikler semantik analizi veriyor.

---

## 1. Knuth'un örneği

Knuth'un makalesindeki ilk örnek, ikili sayıların değeri: `1101.01` = 8 + 4 + 1 + 1/4 = 13,25. Gramer:

```text
N → L | L . L          sayı: tam kısım, isteğe bağlı kesir
L → L B | B            basamak listesi
B → 0 | 1              basamak
```

Bir basamağın değeri **konumuna** bağlı: `1101`'deki en soldaki 1, 2³ değerinde. Konum bilgisi yukarıdan, listenin neresinde olduğumuzdan geliyor; değer bilgisi aşağıdan, basamaklardan yukarı toplanıyor. Knuth bu iki yönü iki tür nitelikle ayırdı:

- **Sentezlenmiş** (synthesized) nitelik: çocuklardan ana düğüme akar. `B.deger`, `L.deger`, `L.uzunluk`.
- **Miras** (inherited) nitelik: ana düğümden ve kardeşlerden çocuğa akar. `B.olcek`, `L.olcek`: bu basamağın 2'nin kaçıncı kuvvetiyle çarpılacağı.

Her kural, sol tarafının sentezlenmiş ve sağ tarafının miras niteliklerini tanımlayan denklemlerle geliyor:

```text
# ikili.ng: Knuth'un (1968) ikili sayi ornegi. "1101.01" = 13.25
%{
static double us2(int k) { double r = 1; if (k >= 0) while (k--) r *= 2; else while (k++) r /= 2; return r; }
%}
nitelikler
  N: sentez double deger
  L: sentez double deger; sentez int uzunluk; miras int olcek
  B: sentez double deger; miras int olcek
kurallar
  n_tam   N -> L     : L.olcek = 0; N.deger = L.deger
  n_kesir N -> L L   : L1.olcek = 0; L2.olcek = -L2.uzunluk; N.deger = L1.deger + L2.deger
  l_tek   L -> B     : B.olcek = L.olcek; L.deger = B.deger; L.uzunluk = 1
  l_cok   L -> L B   : L2.olcek = L1.olcek + 1; B.olcek = L1.olcek; L1.deger = L2.deger + B.deger; L1.uzunluk = L2.uzunluk + 1
  b_sifir B ->       : B.deger = 0
  b_bir   B ->       : B.deger = us2(B.olcek)
```

Aynı sembol bir kuralda birden çok kez geçince numaralanıyor (`L1 -> L2 B`'de `L1` ana düğüm, `L2` çocuk). `%{ ... %}` arası, denklemlerin kullandığı yardımcı C kodu (yacc'tan tanıdık bir gelenek). Denklemlerin sağ tarafı C ifadeleri; tek fark, `X.a` biçimindeki nitelik başvuruları.

Okuyalım. Tam kısmın ölçeği 0 (`n_kesir`'de `L1.olcek = 0`); bir listede soldaki alt listenin ölçeği bir fazla (`L2.olcek = L1.olcek + 1`), çünkü sağına bir basamak daha eklendi; bir basamağın değeri 2^ölçek. Kesir kısmının ölçeği ise **uzunluğuna** bağlı: `01`'in ilk basamağı 2⁻² değil 2⁻¹ olmalı, dolayısıyla `L2.olcek = -L2.uzunluk`. Bir listenin uzunluğu sentezlenmiş bir nitelik (aşağıdan hesaplanıyor); ölçeği miras (yukarıdan veriliyor) ve kesir kısmında ölçek uzunluğa **bağlı**. Bu tek denklem, bu grameri ilginç yapıyor.

## 2. Değerlendirme sırası

Denklemler bir sıra söylemiyor; yalnızca bağımlılıklar söylüyor. Bir ağaç üzerinde her nitelik örneği bir düğüm, her denklem bağımlılık okları: ağacın **bağımlılık çizgesi**. Çizge döngüsüzse bir topolojik sırayla (Ders 8) bütün nitelikler hesaplanabilir. Ama çizge her ağaç için farklı; bir değerlendirici **üretmek**, sırayı ağaç görülmeden, gramerden çıkarmak demek. Üç soru var:

**1. Tanımlar eksiksiz mi?** Her kural, sol tarafının her sentezlenmiş ve sağ tarafının her miras niteliğini tam bir kez tanımlamalı. Basit bir sayım.

**2. Tek bir soldan sağa geçiş yeter mi?** Bir gramer **L-nitelikli** ise (her miras nitelik yalnızca ana düğümün miras niteliklerine ve **soldaki** kardeşlerin sentezlenmiş niteliklerine bağlıysa) ağacı bir kez, derinlik öncelikli ve soldan sağa dolaşmak yeter; nitelikler ayrıştırma sırasında bile hesaplanabilir. Yacc'ın `$$` ve `$1` değerleri yalnızca sentezlenmiş nitelikler; bison'un ara eylemleri sınırlı bir L-nitelikliliği taklit ediyor.

**3. Hiçbir ağaçta döngü yok mu?** Knuth 1968'de bunun için bir test verdi (ve 1971'de bir düzeltme yayımladı). Fikir: bir ara sembolün alt ağacı, üst taraf açısından tek bir şeyle özetlenebilir: o sembolün **miras** niteliklerinden **sentezlenmiş** niteliklerine giden bağımlılıklar (IO çizgesi). Farklı alt ağaçlar farklı IO çizgeleri verebilir, dolayısıyla her sembol için olası IO çizgelerinin bir **kümesi** hesaplanıyor: her kural için, çocukların olası IO çizgelerinin her birleşimi kuralın yerel bağımlılıklarına ekleniyor, döngü aranıyor ve sonuç sol tarafa izdüşürülüyor. Kümeler büyümez olunca (sabit nokta) test bitiyor. En kötü durumda üstel (Jazayeri, Ogden ve Rounds 1975'te bunun kaçınılmaz olduğunu gösterdi), ama pratikte gramerler küçük.

```c
static void kural_cizgesi(int k, int *secim) {
    ...
    for (int i = 0; i < r->nd; i++) {                  /* yerel bagimliliklar: bag -> hedef */
        Denklem *d = &r->d[i];
        for (int b = 0; b < d->nbag; b++) g[ilk[d->bag[b][0]] + d->bag[b][1]][ilk[d->hedef_occ] + d->hedef_nit] = 1;
    }
    for (int o = 1; o < r->nocc; o++) {                /* cocuklarin IO cizgeleri */
        IO *c = &io[r->occ[o]][secim[o]];
        for (int a = 0; a < 16; a++) for (int b = 0; b < 16; b++) if (c->m[a] >> b & 1) g[ilk[o] + a][ilk[o] + b] = 1;
    }
    for (int m = 0; m < n; m++) for (int i = 0; i < n; i++) if (g[i][m]) for (int j = 0; j < n; j++) if (g[m][j]) g[i][j] = 1;   /* Warshall */
    for (int i = 0; i < n; i++) if (g[i][i] && !dongu_bulundu) { ... }       /* dongu */
    ...                                                /* sol tarafa izdusum: miras -> sentez */
}
```

Geçişli kapanış Faz 8'deki Warshall algoritması; sabit nokta, Ders 20.5'teki BTA'nınkiyle aynı şema (kümeler yalnızca büyüyor, sonlu).

```text
$ ./nitelik ikili.ng
3 sembol, 6 nitelik, 6 kural
L-nitelikli: hayir
  n_kesir: L2.olcek, L2.uzunluk'e bagli
Knuth dairesellik testi: dairesel degil (4 tur)
  N: 1 IO cizgesi {}
  L: 2 IO cizgesi {} {olcek->deger}
  B: 2 IO cizgesi {} {olcek->deger}
```

Gramer dairesel değil ama L-nitelikli de değil: kesir listesinin ölçeği, **kendi** uzunluğuna bağlı. Tek geçişte, listeye girerken ölçeği bilmek gerekiyor; ama ölçek ancak liste bitince (uzunluk bilinince) belli. Değerlendirici ya listeyi iki kez gezmeli (önce uzunluk, sonra değer) ya da nitelikleri sırasız, ihtiyaç anında hesaplamalı. `L`'nin iki IO çizgesi de anlamlı: `{}` (tek basamak `0` gibi, değeri ölçeğe bağlı olmayan bir alt ağaç) ve `{olcek->deger}`.

## 3. Talep güdümlü değerlendirici

Statik bir ziyaret sırası hesaplamak mümkün (Kastens'in **sıralı nitelik gramerleri**, 1980: her sembol için miras ve sentezlenmiş niteliklerin dönüşümlü "ziyaretler" halinde hesaplandığı bir plan), ama daha basit ve her dairesel olmayan gramerde çalışan bir yol var: her niteliği bir **fonksiyon** yapmak ve ihtiyaç duyulduğunda çağırmak. Sonuç düğümde saklanıyor (Ders 20.4'teki bellek gibi), bir bayrak da hesaplanmakta olan niteliği işaretliyor: aynı nitelik kendi hesabı sırasında yeniden istenirse bir döngü var. `nitelik -uret`, her nitelik için böyle bir fonksiyon yazıyor. Miras bir niteliğin denklemi, **ana düğümün** kuralında duruyor; fonksiyon ana düğümün kuralına ve düğümün kaçıncı çocuk olduğuna bakıyor:

```c
static int L_olcek(Dugum *d) {
    if (d->L_olcek_d == 2) return d->L_olcek;
    if (d->L_olcek_d == 1) dongu_hatasi("L.olcek", d);
    d->L_olcek_d = 1; hesap_sayisi++;
    int v;
    switch (d->ust->kural) {
    case K_n_tam:
        if (d->sira == 0) { v = 0; break; }
        goto yok;
    case K_n_kesir:
        if (d->sira == 0) { v = 0; break; }
        if (d->sira == 1) { v = -L_uzunluk(d->ust->cocuk[1]); break; }
        goto yok;
    case K_l_cok:
        if (d->sira == 0) { v = L_olcek(d->ust) + 1; break; }
        goto yok;
    default: goto yok;
    }
    d->L_olcek = v; d->L_olcek_d = 2;
    return v;
yok:
    fprintf(stderr, "L.olcek tanimsiz\n"); exit(1);
}
```

Denklemin metni (`-L2.uzunluk`), nitelik başvuruları fonksiyon çağrılarına (`-L_uzunluk(d->ust->cocuk[1])`) çevrilerek kopyalanıyor. Bu, Ders 18.7'nin şablon tabanlı üretimi; denklemler C ifadesi olduğu için C derleyicisi onları tip denetiminden geçiriyor.

Ağacı kuran küçük bir sürücüyle (ayrıştırıcıyı Ders 20.16'da üreteceğiz):

```text
$ ./ikili_test 1101.01 1010 0.1 1.111 11111111.00000001
1101.01 = 13.25  (24 nitelik hesaplandi)
1010 = 10  (15 nitelik hesaplandi)
0.1 = 0.5  (8 nitelik hesaplandi)
1.111 = 1.875  (20 nitelik hesaplandi)
11111111.00000001 = 255.0039062  (59 nitelik hesaplandi)
```

`1101.01`'in ağacında 6 basamak, 6 liste düğümü ve bir kök var; nitelik örneklerinin hepsi değil, yalnızca `N.deger`'in **ihtiyaç duyduğu** 24'ü hesaplandı. `0` basamaklarının ölçeği hiç sorulmadı (`B.deger = 0` ölçeğe bakmıyor), tam kısmın uzunluğu da (yalnızca kesir kısmının uzunluğu gerekiyor). Talep güdümlü değerlendirme tembel değerlendirmenin (Ders 17.4) bir hali; düğümde saklamak, aynı niteliğin iki kez hesaplanmamasını sağlıyor.

## 4. Döngü

Bilerek dairesel bir gramer:

```text
nitelikler
  S: sentez int s
  A: sentez int s; miras int m
kurallar
  s_kok S -> A : A.m = A.s; S.s = A.s
  a_yap A ->   : A.s = A.m + 1
```

```text
$ ./nitelik dongu.ng
Knuth dairesellik testi: DAIRESEL (3 tur)
  dongu, s_kok kuralinda olusabiliyor
  S: 1 IO cizgesi {}
  A: 1 IO cizgesi {m->s}
$ ./dongu_test
dongu: A.s, kural a_yap
```

Test, `A`'nın IO çizgesinde `m → s` bağımlılığını buluyor; `s_kok`'un kendi denklemi `s → m` ekliyor: döngü. Analiz bunu gramerden, hiçbir ağaç kurmadan söylüyor; üretilen değerlendirici de aynı döngüye çalışma anında "hesaplanıyor" bayrağıyla takılıyor. İkisi aynı hatanın iki yüzü: statik analiz **her** ağaç için, dinamik denetim **bu** ağaç için.

## 5. Bir semantik analizci, tanımdan

Nitelik gramerlerinin asıl kullanımı derleyicilerin semantik analizi. `let` ifadeleri için bir tip denetleyicisi: **ortam** (görünür değişkenler ve tipleri) miras bir nitelik, yukarıdan aşağı ve `let`'in gövdesine genişleyerek akıyor; **tip** sentezlenmiş, aşağıdan yukarı:

```text
# tip.ng: let ifadeleri icin tip denetimi. Ortam miras, tip sentez.
%{
typedef const char *Metin;
typedef struct Ortam { Metin ad, tip; const struct Ortam *ust; } Ortam;
typedef const Ortam *OrtamP;
static OrtamP ekle(OrtamP o, Metin ad, Metin tip) { Ortam *y = malloc(sizeof *y); y->ad = ad; y->tip = tip; y->ust = o; return y; }
static Metin bul(OrtamP o, Metin ad) { for (; o; o = o->ust) if (!strcmp(o->ad, ad)) return o->tip; return "TANIMSIZ"; }
static Metin ikisi(Metin a, Metin b, Metin istenen, Metin sonuc) { return !strcmp(a, istenen) && !strcmp(b, istenen) ? sonuc : "HATA"; }
static Metin ayni(Metin k, Metin a, Metin b) { return !strcmp(k, "bool") && !strcmp(a, b) ? a : "HATA"; }
%}
nitelikler
  P: sentez Metin tip
  E: sentez Metin tip; miras OrtamP ortam
kurallar
  p_kok    P -> E       : E.ortam = 0; P.tip = E.tip
  e_sayi   E ->         : E.tip = "int"
  e_dogru  E ->         : E.tip = "bool"
  e_ad     E ->         : E.tip = bul(E.ortam, $metin)
  e_topla  E -> E E     : E2.ortam = E1.ortam; E3.ortam = E1.ortam; E1.tip = ikisi(E2.tip, E3.tip, "int", "int")
  e_kucuk  E -> E E     : E2.ortam = E1.ortam; E3.ortam = E1.ortam; E1.tip = ikisi(E2.tip, E3.tip, "int", "bool")
  e_eger   E -> E E E   : E2.ortam = E1.ortam; E3.ortam = E1.ortam; E4.ortam = E1.ortam; E1.tip = ayni(E2.tip, E3.tip, E4.tip)
  e_let    E -> E E     : E2.ortam = E1.ortam; E3.ortam = ekle(E1.ortam, $metin, E2.tip); E1.tip = E3.tip
```

`$metin`, düğümün sözcüğü (değişken adı). `e_let`'te ilk çocuk tanımlanan değerin ifadesi, ikincisi gövde; gövdenin ortamı, ilk çocuğun tipiyle genişletilmiş ortam: `E3.ortam = ekle(E1.ortam, $metin, E2.tip)`. Bu, Faz 17'deki tip kurallarının (Ders 17.11) neredeyse birebir yazımı: `Γ ⊢ e₁ : τ₁` ve `Γ, x:τ₁ ⊢ e₂ : τ₂` ise `Γ ⊢ let x = e₁ in e₂ : τ₂`. Γ miras nitelik, τ sentezlenmiş nitelik.

```text
$ ./nitelik tip.ng
2 sembol, 3 nitelik, 8 kural
L-nitelikli: evet (tek soldan saga gecis yeter)
Knuth dairesellik testi: dairesel degil (3 tur)
  P: 1 IO cizgesi {}
  E: 2 IO cizgesi {} {ortam->tip}
$ ./tip_test
let x = 3 in let b = x < 10 in if b then x + 1 else 0   : int  (21 nitelik)
let x = 3 in if x then 1 else 2                         : HATA  (10 nitelik)
let x = 3 in x + y                                      : HATA  (10 nitelik)
```

Bu gramer L-nitelikli: ortam soldan sağa akıyor (`let`'in gövdesi, tanımın tipini soldaki kardeşten alıyor). Böyle gramerler ayrıştırıcının içinde, tek geçişte değerlendirilebiliyor; Pascal'dan beri tek geçişli derleyicilerin "her ad kullanılmadan önce bildirilmeli" kuralı bu yüzden.

## 6. Nerede kullanılıyor?

Nitelik gramerleri 1970'ler ve 80'lerde derleyici üreticisi araştırmalarının merkezindeydi (GAG, Kastens 1982; Cornell Synthesizer Generator, Reps ve Teitelbaum 1984, artımlı değerlendirmeyle yapısal editörler). Sonra sahne genel amaçlı dillere döndü; ama fikir yaşıyor:

- **JastAdd** (Hedin ve Ekman, 2007): Java'da **referans nitelik gramerleri**; niteliklerin değeri başka bir AST düğümü olabiliyor (bir adın bildirimi). Bütün bir Java derleyicisi (ExtendJ) böyle yazılmış.
- **Silver** (Van Wyk ve diğerleri, Minnesota): genişletilebilir dil uzantıları için; iki bağımsız uzantının birlikte kullanılabileceğini modüler olarak denetleyebiliyor.
- **Spoofax'ın Statix**'i ve **Rust analyzer**'ın Salsa çerçevesi: "her sorgu bir fonksiyon, sonuç bellekte, bağımlılıklar kaydediliyor" tasarımı, bu dersteki talep güdümlü değerlendiricinin artımlı hali. Bir dosya değiştiğinde yalnızca etkilenen nitelikler yeniden hesaplanıyor; Ders 20.15'te dil tezgâhlarının editör hizmetlerinin temeli olarak tekrar göreceğiz.

---

## Alıştırmalar

**1** – `ikili.ng`'yi kesir kısmının ölçeğini uzunluğa bağlamadan yazmanın bir yolunu bul: ölçek yerine kesir kısmındaki basamakları **sağdan sola** değerlendir. Yeni gramer L-nitelikli mi?

**2** – `tip.ng`'ye `e_esit E -> E E` (eşitlik: iki taraf aynı tipte, sonuç `bool`) ekle. Kaç denklem gerekiyor? Test `E`'nin IO çizgelerini değiştirir mi?

**3** – Talep güdümlü değerlendirici `1101.01` için 24 nitelik hesapladı. Ağaçtaki nitelik örneklerinin toplamı kaç? Hangileri hesaplanmadı ve neden?

**4** – Knuth'un testinin üstel olmasının nedenini, bir sembolün olası IO çizgesi sayısına bir üst sınır vererek açıkla. *k* miras ve *m* sentezlenmiş niteliği olan bir sembolün en fazla kaç IO çizgesi olabilir?

<details>
<summary>Cevaplar</summary>

**1** – Kesir listesi için ayrı bir sembol tanımla: `K -> B K | B` (sağ özyinelemeli), `K.deger` sentezlenmiş: `K1.deger = (B.deger + K2.deger) / 2` ve tek basamak için `K.deger = B.deger / 2` (`B.deger` 0 ya da 1, ölçeksiz). Ölçek niteliği tamamen kalkıyor; gramer yalnızca sentezlenmiş niteliklerle **S-nitelikli** (L-nitelikli olmanın en kısıtlı hali) ve yacc'ın `$$` değerleriyle tek geçişte hesaplanabilir. Knuth'un makalesindeki asıl ders bu: aynı anlam farklı gramerlerle farklı değerlendirme kolaylığında yazılabiliyor.

**2** – Üç denklem: iki çocuğun ortamı (`E2.ortam = E1.ortam`, `E3.ortam = E1.ortam`) ve tip (`E1.tip = esit_tipi(E2.tip, E3.tip)`; aynıysa "bool", değilse "HATA"). IO çizgeleri değişmez: `ortam -> tip` bağımlılığı zaten var ve yeni kural ona yeni bir yol eklemiyor.

**3** – Ağaçta 6 `B` (her birinde `deger`, `olcek`), 6 `L` (`deger`, `uzunluk`, `olcek`) ve bir `N` (`deger`): 12 + 18 + 1 = 31 örnek. Bayrakları ağaç gezilerek sayınca: `N.deger` 1/1, `L.deger` 6/6, `L.uzunluk` 2/6, `L.olcek` 5/6, `B.deger` 6/6, `B.olcek` 4/6; toplam 24. Hesaplanmayan 7 örnek: tam kısmın 4 liste düğümündeki `uzunluk` (yalnızca kesir listesinin uzunluğu kullanılıyor), iki `0` basamağının `olcek`'i (`B.deger = 0` ona bakmıyor) ve kesir listesinin alttaki düğümünün `olcek`'i (o düğümün tek basamağı `0`, ölçeği soran kimse yok). Talep güdümlü değerlendiricinin yaptığı, yalnızca kök nitelikten **ulaşılabilen** örnekleri hesaplamak.

**4** – Bir IO çizgesi, *k* × *m* olası miras→sentez okunun bir alt kümesi: en fazla 2^(*km*) farklı çizge. Bir kural *n* çocuklu ise test, çocukların çizgelerinin her birleşimini deniyor: (2^(*km*))^*n*. Pratikte bir sembolün çizge kümesi küçük kalıyor (bu derste en fazla 2), ama en kötü durum üstel ve Jazayeri–Ogden–Rounds dairesellik probleminin kendisinin üstel zaman gerektirdiğini gösterdi.

</details>

---

## Kaynaklar

- Donald E. Knuth, "Semantics of Context-Free Languages", *Mathematical Systems Theory* 2(2), 1968; düzeltme: 5(1), 1971.
- Jukka Paakki, "Attribute Grammar Paradigms—A High-Level Methodology in Language Implementation", *ACM Computing Surveys* 27(2), 1995.
- Uwe Kastens, "Ordered Attributed Grammars", *Acta Informatica* 13, 1980.
- Mehdi Jazayeri, William F. Ogden ve William C. Rounds, "The Intrinsically Exponential Complexity of the Circularity Problem for Attribute Grammars", *Communications of the ACM* 18(12), 1975.
- Görel Hedin, "Reference Attributed Grammars", *Informatica* 24(3), 2000; Torbjörn Ekman ve Görel Hedin, "The JastAdd Extensible Java Compiler", *OOPSLA* 2007.
- Eric Van Wyk ve diğerleri, "Silver: An Extensible Attribute Grammar System", *Science of Computer Programming* 75, 2010.

**Sıradaki ders:** Parser üreticilerinin kuramı. Girdisi gramer, çıktısı ayrıştırıcı olan bir üretecin tasarımı: LALR(1) tablolarını hesaplayıp C kodu üreten bir araç ve onun kendisinin bir kod üreticisi olması.

---

## Ek: nitelik.c'nin tam kaynağı

<details>
<summary>nitelik.c</summary>

```c
/* nitelik.c: nitelik gramerinden degerlendirici ureten arac (Ders 20.10).
   nitelik dosya.ng            denetimler + C degerlendiricisi (stdout)
   Denetimler: her nitelik bir kez tanimli mi; yerel bagimlilik dongusu; L-nitelikli mi;
   Knuth'un dairesellik testi (her ara sembol icin olasi IO cizgeleri, sabit nokta).
   Uretilen degerlendirici talep guduml: her nitelik bir fonksiyon, sonuc dugumde saklanir. */
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define AZ 64
typedef struct { char ad[32], tip[32]; int miras; } Nitelik;
typedef struct { char ad[32]; Nitelik n[16]; int nn; } Sembol;
typedef struct { int hedef_occ, hedef_nit; char ifade[512]; int bag[32][2], nbag; } Denklem;   /* bag: (occ, nit) */
typedef struct { char ad[32]; int occ[9], nocc; char occ_ad[9][16]; Denklem d[24]; int nd; } Kural;   /* occ[0] = sol taraf */
static Sembol S[AZ]; static int nS;
static Kural K[AZ]; static int nK;
static char onsoz[8192];
static int hata_sayisi;

static int sembol_bul(const char *a) { for (int i = 0; i < nS; i++) if (!strcmp(S[i].ad, a)) return i; return -1; }
static int nit_bul(int s, const char *a) { for (int i = 0; i < S[s].nn; i++) if (!strcmp(S[s].n[i].ad, a)) return i; return -1; }
static void hata(const char *m, const char *a) { fprintf(stderr, "hata: %s: %s\n", m, a); hata_sayisi++; }

/* ---------------- okuma ---------------- */
static char *kirp(char *s) { while (isspace((unsigned char)*s)) s++; char *e = s + strlen(s); while (e > s && isspace((unsigned char)e[-1])) *--e = 0; return s; }
static void nitelik_satiri(char *s) {                 /* "L: sentez double deger; miras int olcek" */
    char *iki = strchr(s, ':'); *iki = 0;
    Sembol *x = &S[nS++]; snprintf(x->ad, sizeof x->ad, "%s", kirp(s));
    for (char *p = strtok(iki + 1, ";"); p; p = strtok(NULL, ";")) {
        char tur[16]; Nitelik *n = &x->n[x->nn++];
        sscanf(p, "%15s %31s %31s", tur, n->tip, n->ad);
        n->miras = !strcmp(tur, "miras");
    }
}
static int occ_coz(Kural *k, const char *ad) {         /* "L2" ya da "B" -> occ indeksi */
    for (int i = 0; i < k->nocc; i++) if (!strcmp(k->occ_ad[i], ad)) return i;
    return -1;
}
static void kural_satiri(char *s) {                    /* "l_cok L -> L B : L2.olcek = L1.olcek + 1; ..." */
    Kural *k = &K[nK++];
    char *iki = strchr(s, ':'); *iki = 0;
    char sol[32], ok[8]; int n = 0;
    sscanf(s, "%31s %31s %7s%n", k->ad, sol, ok, &n);
    char *sag = s + n; char *sembol[9]; int ns = 0;
    sembol[ns++] = sol;
    for (char *p = strtok(sag, " \t"); p; p = strtok(NULL, " \t")) sembol[ns++] = p;
    k->nocc = ns;
    for (int i = 0; i < ns; i++) {
        k->occ[i] = sembol_bul(sembol[i]);
        if (k->occ[i] < 0) { hata("bilinmeyen sembol", sembol[i]); return; }
        int ayni = 0, kacinci = 0;
        for (int j = 0; j < ns; j++) if (!strcmp(sembol[j], sembol[i])) { ayni++; if (j <= i) kacinci++; }
        if (ayni > 1) snprintf(k->occ_ad[i], 16, "%s%d", sembol[i], kacinci); else snprintf(k->occ_ad[i], 16, "%s", sembol[i]);
    }
    for (char *p = strtok(iki + 1, ";"); p; p = strtok(NULL, ";")) {
        char *e = strchr(p, '='); if (!e) continue;
        *e = 0; char hedef[64]; snprintf(hedef, sizeof hedef, "%s", kirp(p));
        Denklem *d = &k->d[k->nd++];
        snprintf(d->ifade, sizeof d->ifade, "%s", kirp(e + 1));
        char *nok = strchr(hedef, '.'); *nok = 0;
        d->hedef_occ = occ_coz(k, hedef);
        if (d->hedef_occ < 0) { hata("bilinmeyen gecis", hedef); continue; }
        d->hedef_nit = nit_bul(k->occ[d->hedef_occ], nok + 1);
        if (d->hedef_nit < 0) { hata("bilinmeyen nitelik", nok + 1); continue; }
        for (const char *q = d->ifade; *q; ) {           /* ifadedeki X.a baglarini topla */
            if (isalpha((unsigned char)*q) && (q == d->ifade || !isalnum((unsigned char)q[-1]))) {
                char ad[32]; int m = 0; while (isalnum((unsigned char)*q) && m < 31) ad[m++] = *q++; ad[m] = 0;
                if (*q == '.' && isalpha((unsigned char)q[1])) {
                    q++; char na[32]; m = 0; while ((isalnum((unsigned char)*q) || *q == '_') && m < 31) na[m++] = *q++; na[m] = 0;
                    int o = occ_coz(k, ad);
                    if (o < 0) { hata("bilinmeyen gecis", ad); continue; }
                    int a = nit_bul(k->occ[o], na);
                    if (a < 0) { hata("bilinmeyen nitelik", na); continue; }
                    d->bag[d->nbag][0] = o; d->bag[d->nbag][1] = a; d->nbag++;
                }
            } else q++;
        }
    }
}
static void oku(const char *yol) {
    FILE *f = fopen(yol, "r"); if (!f) { perror(yol); exit(1); }
    char satir[2048]; int bolum = 0, onsozde = 0;
    while (fgets(satir, sizeof satir, f)) {
        if (onsozde) { if (!strncmp(satir, "%}", 2)) onsozde = 0; else strcat(onsoz, satir); continue; }
        if (!strncmp(satir, "%{", 2)) { onsozde = 1; continue; }
        char *s = kirp(satir);
        if (!*s || *s == '#') continue;
        if (!strcmp(s, "nitelikler")) { bolum = 1; continue; }
        if (!strcmp(s, "kurallar")) { bolum = 2; continue; }
        if (bolum == 1) nitelik_satiri(s); else if (bolum == 2) kural_satiri(s);
    }
    fclose(f);
}

/* ---------------- denetimler ---------------- */
/* her kural: sol tarafin sentez, sag tarafin miras niteliklerini tam bir kez tanimlamali */
static void tanim_denetimi(void) {
    for (int k = 0; k < nK; k++)
        for (int o = 0; o < K[k].nocc; o++) {
            Sembol *x = &S[K[k].occ[o]];
            for (int a = 0; a < x->nn; a++) {
                int gerek = (o == 0) != x->n[a].miras, kac = 0;
                for (int i = 0; i < K[k].nd; i++) if (K[k].d[i].hedef_occ == o && K[k].d[i].hedef_nit == a) kac++;
                char b[128]; snprintf(b, sizeof b, "%s kuralinda %s.%s", K[k].ad, K[k].occ_ad[o], x->n[a].ad);
                if (gerek && kac == 0) hata("tanimsiz nitelik", b);
                if (kac > 1) hata("birden cok tanim", b);
                if (!gerek && kac) hata("bu nitelik burada tanimlanamaz", b);
            }
        }
}
/* L-nitelikli mi: bir cocugun miras niteligi yalnizca sol tarafin miraslarina ve soldaki kardeslerin sentezlerine bagli olmali */
static int l_nitelikli(int yaz) {
    int tamam = 1;
    for (int k = 0; k < nK; k++)
        for (int i = 0; i < K[k].nd; i++) {
            Denklem *d = &K[k].d[i];
            if (d->hedef_occ == 0) continue;
            for (int b = 0; b < d->nbag; b++) {
                int o = d->bag[b][0], a = d->bag[b][1], miras = S[K[k].occ[o]].n[a].miras;
                if ((o == 0 && miras) || (o > 0 && o < d->hedef_occ && !miras)) continue;
                tamam = 0;
                if (yaz) printf("  %s: %s.%s, %s.%s'e bagli\n", K[k].ad, K[k].occ_ad[d->hedef_occ], S[K[k].occ[d->hedef_occ]].n[d->hedef_nit].ad,
                                K[k].occ_ad[o], S[K[k].occ[o]].n[a].ad);
            }
        }
    return tamam;
}
/* Knuth'un dairesellik testi. IO cizgesi: bir ara sembolun miras -> sentez bagimliliklari (16x16 bit matrisi).
   Her sembol icin olasi IO cizgelerinin kumesi; her kural ve cocuklarinin her secim birlesimi icin
   yerel cizge + cocuklarin IO cizgeleri kurulur, dongu aranir, sol tarafa izdusumu eklenir. Sabit nokta. */
typedef struct { unsigned short m[16]; } IO;
static IO io[AZ][256]; static int nio[AZ];
static int io_var(int s, IO *g) { for (int i = 0; i < nio[s]; i++) if (!memcmp(&io[s][i], g, sizeof *g)) return 1; return 0; }
static int dongu_bulundu; static char dongu_kural[64];
static void kural_cizgesi(int k, int *secim) {
    Kural *r = &K[k];
    int n = 0, ilk[9];                                  /* dugum: (occ, nitelik) -> numara */
    for (int o = 0; o < r->nocc; o++) { ilk[o] = n; n += S[r->occ[o]].nn; }
    static unsigned char g[160][160]; memset(g, 0, sizeof g);
    for (int i = 0; i < r->nd; i++) {                  /* yerel bagimliliklar: bag -> hedef */
        Denklem *d = &r->d[i];
        for (int b = 0; b < d->nbag; b++) g[ilk[d->bag[b][0]] + d->bag[b][1]][ilk[d->hedef_occ] + d->hedef_nit] = 1;
    }
    for (int o = 1; o < r->nocc; o++) {                /* cocuklarin IO cizgeleri */
        IO *c = &io[r->occ[o]][secim[o]];
        for (int a = 0; a < 16; a++) for (int b = 0; b < 16; b++) if (c->m[a] >> b & 1) g[ilk[o] + a][ilk[o] + b] = 1;
    }
    for (int m = 0; m < n; m++) for (int i = 0; i < n; i++) if (g[i][m]) for (int j = 0; j < n; j++) if (g[m][j]) g[i][j] = 1;   /* Warshall */
    for (int i = 0; i < n; i++) if (g[i][i] && !dongu_bulundu) { dongu_bulundu = 1; snprintf(dongu_kural, sizeof dongu_kural, "%s", r->ad); }
    IO yeni; memset(&yeni, 0, sizeof yeni);           /* sol tarafa izdusum: miras -> sentez */
    Sembol *x = &S[r->occ[0]];
    for (int a = 0; a < x->nn; a++) for (int b = 0; b < x->nn; b++)
        if (x->n[a].miras && !x->n[b].miras && g[a][b]) yeni.m[a] |= 1 << b;
    if (!io_var(r->occ[0], &yeni)) { io[r->occ[0]][nio[r->occ[0]]++] = yeni; }
}
static int dairesellik_testi(int *tur) {
    memset(nio, 0, sizeof nio); dongu_bulundu = 0; *tur = 0;
    int degisti = 1;
    while (degisti) {
        degisti = 0; (*tur)++;
        int once[AZ]; memcpy(once, nio, sizeof once);
        for (int k = 0; k < nK; k++) {
            int secim[9] = {0}, hazir = 1;
            for (int o = 1; o < K[k].nocc; o++) if (!nio[K[k].occ[o]]) hazir = 0;
            if (!hazir) continue;
            for (;;) {                                  /* cocuklarin IO cizgelerinin butun secimleri */
                kural_cizgesi(k, secim);
                int o = 1;
                for (; o < K[k].nocc; o++) { if (++secim[o] < nio[K[k].occ[o]]) break; secim[o] = 0; }
                if (o >= K[k].nocc) break;
            }
        }
        for (int s = 0; s < nS; s++) if (nio[s] != once[s]) degisti = 1;
    }
    return !dongu_bulundu;
}

/* ---------------- kod uretimi: talep guduml degerlendirici ---------------- */
static void ifade_yaz(Kural *r, Denklem *d, const char *dugum) {   /* X.a -> X_a(dugumun ilgili cocugu) */
    const char *q = d->ifade;
    while (*q) {
        if (isalpha((unsigned char)*q) && (q == d->ifade || !isalnum((unsigned char)q[-1]))) {
            const char *bas = q; char ad[32]; int m = 0;
            while (isalnum((unsigned char)*q) && m < 31) ad[m++] = *q++; ad[m] = 0;
            int o = occ_coz(r, ad);
            if (o >= 0 && *q == '.' && isalpha((unsigned char)q[1])) {
                q++; char na[32]; m = 0; while ((isalnum((unsigned char)*q) || *q == '_') && m < 31) na[m++] = *q++; na[m] = 0;
                if (o == 0) printf("%s_%s(%s)", S[r->occ[0]].ad, na, dugum);
                else printf("%s_%s(%s->cocuk[%d])", S[r->occ[o]].ad, na, dugum, o - 1);
            } else printf("%.*s", (int)(q - bas), bas);
        } else if (*q == '$') { printf("%s->metin", dugum); q += 6; }   /* $metin */
        else putchar(*q++);
    }
}
static void uret(const char *kaynak) {
    printf("/* nitelik tarafindan %s dosyasindan uretildi: talep guduml degerlendirici */\n", kaynak);
    printf("#include <stdio.h>\n#include <stdlib.h>\n#include <string.h>\n%s\n", onsoz);
    printf("enum {");
    for (int k = 0; k < nK; k++) printf("%s K_%s", k ? "," : "", K[k].ad);
    printf(" };\nstatic const char *const kural_adi[] = {");
    for (int k = 0; k < nK; k++) printf("%s\"%s\"", k ? ", " : "", K[k].ad);
    printf("};\ntypedef struct Dugum {\n    int kural, sira;              /* sira: ustun kacinci cocugu */\n");
    printf("    struct Dugum *ust, *cocuk[8];\n    const char *metin;\n");
    for (int s = 0; s < nS; s++) for (int a = 0; a < S[s].nn; a++)
        printf("    %s %s_%s; char %s_%s_d;   /* 0 yok, 1 hesaplaniyor, 2 hazir */\n", S[s].n[a].tip, S[s].ad, S[s].n[a].ad, S[s].ad, S[s].n[a].ad);
    printf("} Dugum;\n");
    printf("static long hesap_sayisi;\n");
    printf("static Dugum *dugum(int kural, const char *metin, Dugum *a, Dugum *b, Dugum *c) {\n");
    printf("    Dugum *d = calloc(1, sizeof *d); Dugum *cs[3] = {a, b, c};\n");
    printf("    d->kural = kural; d->metin = metin;\n");
    printf("    for (int i = 0; i < 3 && cs[i]; i++) { d->cocuk[i] = cs[i]; cs[i]->ust = d; cs[i]->sira = i; }\n    return d;\n}\n");
    printf("static void dongu_hatasi(const char *n, Dugum *d) { fprintf(stderr, \"dongu: %%s, kural %%s\\n\", n, kural_adi[d->kural]); exit(1); }\n");
    for (int s = 0; s < nS; s++) for (int a = 0; a < S[s].nn; a++) printf("static %s %s_%s(Dugum *d);\n", S[s].n[a].tip, S[s].ad, S[s].n[a].ad);
    for (int s = 0; s < nS; s++)
        for (int a = 0; a < S[s].nn; a++) {
            Nitelik *n = &S[s].n[a];
            printf("static %s %s_%s(Dugum *d) {\n", n->tip, S[s].ad, n->ad);
            printf("    if (d->%s_%s_d == 2) return d->%s_%s;\n", S[s].ad, n->ad, S[s].ad, n->ad);
            printf("    if (d->%s_%s_d == 1) dongu_hatasi(\"%s.%s\", d);\n", S[s].ad, n->ad, S[s].ad, n->ad);
            printf("    d->%s_%s_d = 1; hesap_sayisi++;\n", S[s].ad, n->ad);
            const char *u = n->miras ? "d->ust" : "d";
            printf("    %s v;\n    switch (%s->kural) {\n", n->tip, u);
            for (int k = 0; k < nK; k++) {
                int acik = 0;                             /* bu kuralda (s, a)'yi tanimlayan denklemler */
                for (int i = 0; i < K[k].nd; i++) {
                    Denklem *e = &K[k].d[i];
                    if (K[k].occ[e->hedef_occ] != s || e->hedef_nit != a) continue;
                    if (!acik) { printf("    case K_%s:\n", K[k].ad); acik = 1; }
                    if (!n->miras) { printf("        v = "); ifade_yaz(&K[k], e, "d"); printf(";\n"); }
                    else { printf("        if (d->sira == %d) { v = ", e->hedef_occ - 1); ifade_yaz(&K[k], e, "d->ust"); printf("; break; }\n"); }
                }
                if (acik) printf(n->miras ? "        goto yok;\n" : "        break;\n");
            }
            printf("    default: goto yok;\n    }\n");
            printf("    d->%s_%s = v; d->%s_%s_d = 2;\n    return v;\n", S[s].ad, n->ad, S[s].ad, n->ad);
            printf("yok:\n    fprintf(stderr, \"%s.%s tanimsiz\\n\"); exit(1);\n}\n", S[s].ad, n->ad);
        }
}

int main(int argc, char **argv) {
    if (argc < 2) { fprintf(stderr, "kullanim: nitelik dosya.ng [-uret]\n"); return 2; }
    oku(argv[1]);
    tanim_denetimi();
    if (hata_sayisi) return 1;
    int uretim = argc > 2 && !strcmp(argv[2], "-uret");
    FILE *rapor = uretim ? stderr : stdout;
    int ns = 0; for (int s = 0; s < nS; s++) ns += S[s].nn;
    fprintf(rapor, "%d sembol, %d nitelik, %d kural\n", nS, ns, nK);
    if (!uretim) {
        int l = l_nitelikli(0);
        printf("L-nitelikli: %s\n", l ? "evet (tek soldan saga gecis yeter)" : "hayir");
        if (!l) l_nitelikli(1);
        int tur, iyi = dairesellik_testi(&tur);
        printf("Knuth dairesellik testi: %s (%d tur)\n", iyi ? "dairesel degil" : "DAIRESEL", tur);
        if (!iyi) printf("  dongu, %s kuralinda olusabiliyor\n", dongu_kural);
        for (int s = 0; s < nS; s++) {
            printf("  %s: %d IO cizgesi", S[s].ad, nio[s]);
            for (int i = 0; i < nio[s]; i++) {
                printf(" {");
                int ilk = 1;
                for (int a = 0; a < S[s].nn; a++) for (int b = 0; b < S[s].nn; b++)
                    if (io[s][i].m[a] >> b & 1) { printf("%s%s->%s", ilk ? "" : ", ", S[s].n[a].ad, S[s].n[b].ad); ilk = 0; }
                printf("}");
            }
            printf("\n");
        }
        return 0;
    }
    uret(argv[1]);
    return 0;
}
```

</details>
