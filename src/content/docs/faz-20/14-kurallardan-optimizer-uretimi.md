---
title: "20.14 Kurallardan optimizer üretimi"
description: "Ders 19.4'ün yeniden yazma kurallarını bir kural dilinde tutup onlardan C eşleştirici kodu üretmek: 47 kurallık bir dosya (sabit katlama, birim ve yutan öğeler, Faz 5'in bit hileleri, koşullu kurallar); aynı kuralları yorumlayan ve aynı kurallardan C üreten 246 satırlık kural aracı; desenlerin iç içe sınamalara, doğrusal olmayan desenlerin yapısal eşitlik denetimine, sağ taraftaki sabit alt ifadelerin hesaplamaya derlenmesi; 200 bin rastgele terimde üç yolun aynı normal formları vermesi ve 800 bin rastgele değerlendirmede sıfır anlam hatası; yorumlayıcı 0,97 s, kök işlemine göre dizinli yorumlayıcı 0,31 s, üretilen eşleştirici 0,13 s; GCC'nin match.pd'si ve Cranelift'in ISLE'ı."
---

Ders 19.2'den beri yeniden yazma kurallarını bir **veri** olarak tutuyoruz: `A * K -> A << log2(K) ? us2(K)` bir metin satırı, motor onu okuyup her terime sırayla deniyor. Bu esnek: bir kural eklemek bir satır. Ama her denemede motor, desenin ağacını dolaşıp her düğümde "bu bir değişken mi, sabit mi, işlem mi?" diye bakıyor; Ders 20.3'teki yorumlayıcı katının küçük bir örneği. Bu ders aynı kuralları bir eşleştirici **koduna** derliyor. Ders 20.12'de makine desenlerini derlemiştik; burada derlenen şey bir optimizer. Seviye tablosunda yine 2: optimizer üreten program.

---

## 1. Kural dosyası

```text
# kurallar.txt: Ders 19.4'un kurallari, sabit katlama ile. Sira onemli: ilk uyan kural uygulanir.
# A, B, C her alt terime; K, M yalnizca sabitlere uyar. "? kosul" sabitler uzerinde.
K + M -> K + M
K - M -> K - M
K * M -> K * M
K & M -> K & M
K | M -> K | M
K ^ M -> K ^ M
K << M -> K << M
K >> M -> K >> M
~K -> ~K
-K -> -K
A + 0 -> A
0 + A -> A
A - 0 -> A
A * 1 -> A
1 * A -> A
A * 0 -> 0
0 * A -> 0
A & 0 -> 0
0 & A -> 0
A | 0 -> A
0 | A -> A
A ^ 0 -> A
0 ^ A -> A
A << 0 -> A
A >> 0 -> A
A - A -> 0
A ^ A -> 0
A & A -> A
A | A -> A
~~A -> A
-(-A) -> A
A * K -> A << log2(K) ? us2(K)
A * K -> A + (A << log2(K - 1)) ? us2a(K)
A * K -> (A << log2(K + 1)) - A ? us2e(K)
K * A -> A * K
(A | B) - (A & B) -> A ^ B
(A & B) + (A | B) -> A + B
(A ^ B) + ((A & B) << 1) -> A + B
A - (A & B) -> A & ~B
(A | B) - B -> A & ~B
~A + 1 -> -A
~(A - 1) -> -A
~A | ~B -> ~(A & B)
~A & ~B -> ~(A | B)
A + A -> A << 1
(A << K) << M -> A << (K + M) ? K + M < 64
(A + K) + M -> A + (K + M)
```

Ders 19.4'ün dosyasına iki tür ekleme var. **Sabit katlama**: `K + M -> K + M` ilk bakışta bir hiçlik gibi duruyor, ama sağ taraftaki `K + M` **sabit bir alt ifade** (yalnızca sabitlerden oluşuyor) ve yeniden yazma sırasında hesaplanıp tek bir sayıya iniyor. Aynı kural `(A << K) << M -> A << (K + M)`'nin sağ tarafındaki `K + M`'yi de katlıyor. **Sıfır ve bir'in iki yanı**: `A + 0` ve `0 + A`; Ders 19.4'te kanonik sıralama yapıyorduk, burada her iki yönü ayrı kural olarak yazdık. Sıra önemli: ilk uyan kural uygulanıyor.

## 2. Yorumlamak

Kural aracı, kuralları C işlem öncelikleriyle ayrıştırıp desen ağaçlarına çeviriyor (Ders 15'teki öncelik tırmanmasının elle yazılmış hali). Yorumlayıcı, bir terime kuralları sırayla deniyor:

```c
static int eslestir(Desen *d, Terim *t, Terim **bag) {
    sinama_sayisi++;
    switch (d->tur) {
    case D_HER: if (bag[d->deg]) return esit(bag[d->deg], t); bag[d->deg] = t; return 1;
    case D_SABDEG: if (t->op != T_SAB) return 0; if (bag[d->deg]) return bag[d->deg]->k == t->k; bag[d->deg] = t; return 1;
    case D_SAYI: return t->op == T_SAB && t->k == d->k;
    default: return t->op == d->op && eslestir(d->a, t->a, bag) && (tekli(d->op) || eslestir(d->b, t->b, bag));
    }
}
```

`D_HER` (A, B, C) bir değişkeni bağlıyor; değişken ikinci kez görülürse (`A - A`), bağlı terimle **yapısal olarak** karşılaştırılıyor: doğrusal olmayan bir desen. `D_SABDEG` (K, M) yalnızca sabit terimlere uyuyor. Normalleştirme stratejisi en içten dışa: önce çocuklar, sonra kök; bir kural uygulanırsa sonuç yeniden normalleştiriliyor (Ders 19.2'deki gibi).

## 3. Derlemek

`kural -c`, her **kök işlemi** için bir fonksiyon üretiyor; içinde o işlemle başlayan kurallar, dosyadaki sırayla, her biri tek bir `if`:

```c
static Terim *dene_TOPLA(Terim *n) {
    Terim *A, *B, *C; uint64_t K, M; (void)A; (void)B; (void)C; (void)K; (void)M;
    /* K + M -> K + M */
    if (1 && n->a->op == T_SAB && ((K = n->a->k), 1) && n->b->op == T_SAB && ((M = n->b->k), 1))
        return sab((K + M));
    /* A + 0 -> A */
    if (1 && ((A = n->a), 1) && n->b->op == T_SAB && n->b->k == 0u)
        return A;
    ...
    /* (A ^ B) + ((A & B) << 1) -> A + B */
    if (1 && n->a->op == T_XOR && ((A = n->a->a), 1) && ((B = n->a->b), 1) && n->b->op == T_SOLA && n->b->a->op == T_VE && esit(A, n->b->a->a) && esit(B, n->b->a->b) && n->b->b->op == T_SAB && n->b->b->k == 1u)
        return terim(T_TOPLA, 0, A, B);
    ...
    return 0;
}
static Terim *uretilen_dene(Terim *n) {
    switch (n->op) {
    case T_TOPLA: return dene_TOPLA(n);
    ...
```

Derleme dört şey yapıyor:

- **Desen dolaşması koda dönüşüyor.** `(A ^ B) + ((A & B) << 1)`'in ağacı artık bir veri değil; `n->b->a->op == T_VE` gibi sabit yollara açılmış sınamalar. Yorumlayıcının `switch (d->tur)`'u ve özyinelemesi gitti.
- **Bağlama, C değişkenlerine.** `bag[5]` dizisi yerine `A`, `B`, `K` yerel değişkenleri; virgül işleci (`((A = n->a->a), 1)`) bağlamayı sınama zincirinin içine koyuyor.
- **Doğrusal olmama, `esit` çağrısına.** `A`'nın ikinci geçişi bir yapısal eşitlik sınaması.
- **Sağ taraf, ya bir terim kurucusuna ya da bir C ifadesine.** Sabit alt ifadeler (`K + M`, `log2_(K - 1)`) üretim anında değil, yeniden yazma anında ama **C'nin kendi aritmetiğiyle** hesaplanıyor: `sab((K + M))`. Yorumlayıcıda aynı iş `sabit_hesap`'ın özyinelemeli bir dolaşmasıydı.

Ders 20.4'ün gözlüğüyle: üretilen kod, yorumlayıcının (`yorumla_dene`) kural dosyasına **özelleştirilmiş** hali. `kural -c`'yi elle yazdık; ama `yorumla_dene` S0'da yazılsaydı `cogen` onu (kurallar statik, terim dinamik) bu koda çok benzeyen bir şeye çevirirdi. Kural dosyası statik, terim dinamik: bölümleme belli.

## 4. Ölçüm

200 000 rastgele terim (derinlik 8; değişkenler `x`, `y`, `z`, sabitler 0–64), üç yolla normalleştirildi. Anlamın korunduğunu görmek için her terim, normalleştirmeden önce ve sonra dört rastgele değişken atamasıyla hesaplandı:

```text
$ ./kural kurallar.txt -olc 200000 8
yorumlayici: 200000 terim, dugum 9779685 -> 7633542, 0.968 s, anlam hatasi 0, ozet b0c1589f6643795c
$ ./kural kurallar.txt -olc 200000 8 -dizin
yorumlayici: 200000 terim, dugum 9779685 -> 7633542, 0.310 s, anlam hatasi 0, ozet b0c1589f6643795c
$ ./kural kurallar.txt -c > eslestirici.c && cc -O2 -DURETILEN='"eslestirici.c"' -o kural_uretilen kural.c
$ ./kural_uretilen 200000 8
uretilen: 200000 terim, dugum 9779685 -> 7633542, 0.130 s, anlam hatasi 0, ozet b0c1589f6643795c
```

| Yol | süre (3 ölçümün aralığı) | göreli |
| --- | --- | --- |
| yorumlayıcı: her terime 47 kuralı sırayla dene | 0,965–0,978 s | 1× |
| yorumlayıcı, kök işlemine göre **dizinli** | 0,308–0,313 s | 3,1× |
| üretilen eşleştirici | 0,128–0,130 s | 7,5× |

Üç yol aynı düğüm sayısına (9 779 685 → 7 633 542, %22 küçülme) ve aynı özete ulaştı: aynı normal formlar. 800 000 değerlendirmede sıfır anlam hatası.

Kazancın iki parçası var ve ayırmak öğretici. **Dizinleme** (yalnızca kökü eşleşen kuralları denemek) tek başına 3 kat: bir `T_CARP` düğümüne `A + 0` gibi kuralları denemek, her biri ilk karşılaştırmada başarısız olsa bile, 47 kez bağlama dizisini sıfırlamak ve bir fonksiyon çağırmak demekti. Üretilen koddaki `switch (n->op)` bu dizinin derlenmiş hali. **Desenlerin derlenmesi**, kalan 2,4 katı veriyor: özyinelemeli `eslestir` yerine düz sınamalar. Ölçülen sürenin bir kısmı her iki tarafta da ortak (yeni terimler için bellek ayırmak, normalleştirme özyinelemesi); salt eşleştirme farkı daha büyük.

## 5. Bir adım ileri: ortak sınamalar

Üretilen kod hâlâ kuralları **sırayla** deniyor. `dene_TOPLA`'daki sekiz kuralın beşi `n->b->op == T_SAB` ile başlıyor; bir terim sabit değilse bu sınama beş kez başarısız oluyor. Kuralları bir **karar ağacına** derlemek (önce `n->b->op`'a göre bir `switch`, sonra her kolda yalnızca o kola uyan kurallar) bu tekrarı ortadan kaldırıyor. Algoritma, ML ve Haskell derleyicilerinin `match` ifadelerini derlerken kullandığı yöntem (Maranget, 2008): hangi alt terimin önce sınanacağını seçmek için sezgiler, kural sırasını korumak için dikkatli bir birleştirme. Alıştırma 2 bunu istiyor.

## 6. Gerçek dünyada

- **GCC `match.pd`**: GCC'nin orta katmanındaki sadeleştirmelerin büyük kısmı (on binden fazla satır) bu derstekine çok benzeyen bir kural dilinde: `(simplify (plus @0 integer_zerop) @0)`. `genmatch` adlı bir üreteç bu dosyayı bir **karar ağacına** derleyip `gimple-match.cc` ve `generic-match.cc` adlı C++ dosyalarını üretiyor; ikisi birlikte yüz binlerce satır. GCC'nin geliştiricileri kuralları yazıyor, eşleştiriciyi hiç elle yazmıyor.
- **Cranelift ISLE** (Fallin, 2022): komut seçimi ve sadeleştirme kuralları ISLE'da; derleyicisi kuralları bir karar ağacı (trie) olarak Rust'a çeviriyor. Kuralların doğruluğu ayrıca SMT ile sınanıyor (Crocus, VanHattum ve diğerleri, ASPLOS 2024).
- **LLVM InstCombine** ise ağırlıklı olarak elle yazılmış C++ (şablonlu bir `PatternMatch` iç DSL'iyle, Ders 18.20'deki ifade şablonlarının bir uygulaması); kurallarının doğruluğunu **Alive** ve **Alive2** (Lopes ve diğerleri, PLDI 2015 ve 2021) SMT ile denetliyor. Ders 19.23'teki çeviri doğrulamasının en başarılı endüstriyel örneği.

Üç örnek aynı dengeyi gösteriyor: kurallar bir dilde yazılınca hem **eşleştirici üretilebiliyor** hem **kurallar doğrulanabiliyor**. Elle yazılmış bir eşleştiricinin doğrulanması için önce ondan kuralları geri çıkarmak gerekiyor.

---

## Alıştırmalar

**1** – `-~-x`'in `x + 1` olduğunu gösteren bir kural ekle (`-~A -> A + 1`). Ölçümdeki düğüm sayısı değişir mi? Kuralın doğruluğunu Ders 19.8'deki gibi Z3 ile ispatla.

**2** – `uret`'i, aynı kök işlemli kuralları `n->a->op`'a göre bir iç `switch`'e bölecek şekilde değiştir. Kural sırası nasıl korunur? (İpucu: kökü değişken olan bir alt desen (A) her kolda geçerli; o kuralın her kola, doğru sırada kopyalanması gerekir.)

**3** – `A + A -> A << 1` doğrusal olmayan bir kural. `esit`'in maliyeti terimin boyuyla doğrusal; normalleştirme bu yüzden en kötü durumda ikinci dereceden olabilir mi? Hash-consing (Ders 19.5) bunu nasıl çözer?

**4** – Kural dosyasına `A + B -> B + A` (değişme) eklenirse ne olur? Normalleştirme sonlanır mı? Ders 19.3'teki sonlanma kuramı burada ne söylüyor ve Ders 19.6'daki e-graph bu kuralı nasıl kullanabiliyor?

<details>
<summary>Cevaplar</summary>

**1** – `-~A` = −(−A − 1) = A + 1 (ikiler tümleyeninde `~A = -A - 1`, Ders 5). Denedik ve beklentimiz tutmadı: düğüm sayısı azalmadı, 7 633 542'den 7 635 620'ye **arttı**. Kural boyutu küçültmüyor (`-~A` de `A + 1` de üç düğüm) ve bazı terimlerde, kural sırasında önce geldiği için, daha güçlü bir kuralın (örneğin `-(-A) -> A` ya da `~A + 1 -> -A`) önünü kesiyor. Bir kuralın doğru olması sistemi iyileştirdiği anlamına gelmiyor; kurallar arasındaki etkileşim (Ders 19.3'teki konfluens sorusu) burada ölçülebilir bir etki. Z3 ile: `(assert (not (= (bvneg (bvnot x)) (bvadd x #x0000000000000001))))` ve `unsat`.

**2** – Kural sırası, her kola, o kola uyabilecek kuralları **orijinal sıralarıyla** koyarak korunur. `n->a`'yı bir değişkenle (A) eşleyen kurallar her `n->a->op` değerine uyabileceği için her kola (ve `default`'a) kopyalanır. Bu kopyalama, karar ağacı derlemenin kod boyu bedeli; Maranget'nin algoritması hangi sütunun önce sınanacağını seçerek bu kopyaları en aza indirmeye çalışıyor.

**3** – Evet: her düğümde `esit`, iki alt terimin tamamını karşılaştırabilir; *n* düğümlü bir terimde iç içe eşit alt terimler toplam O(*n*²) iş yaratabilir. Hash-consing ile aynı yapıdaki her terim tek bir düğüm olarak tutulur ve `esit` bir işaretçi karşılaştırmasına iner (`x == y`); `terim()` kurucusu, yeni terim istendiğinde önce bir karma tablosunda arar. Bunun bedeli, terimlerin değişmez olması ve karma tablosunun bakımı.

**4** – Sonlanmaz: `x + y` → `y + x` → `x + y` → ... Ders 19.3'ün diliyle, kural bir terim sıralamasıyla **azalmıyor** (iki taraf aynı boyda ve simetrik); hiçbir indirgeme sıralaması onu yönlendiremez. Çözümler: değişmeyi kural olarak değil, **kanonik sıralama** olarak uygulamak (Ders 19.4: sabit hep sağda, değişkenler numaraya göre) ya da sıralı yeniden yazma (yalnızca sonuç bir sıralamada küçükse uygula). E-graph ise eşitliği **yönsüz** tutuyor: `x + y` ve `y + x` aynı sınıfa giriyor ve kural bir kez uygulandıktan sonra hiçbir şey eklemiyor (doygunluk); sonlanma sorunu ortadan kalkıyor.

</details>

---

## Kaynaklar

- Richard Biener ve diğerleri, "match.pd" ve "genmatch", GCC kaynak kodu (`gcc/match.pd`, `gcc/genmatch.cc`), 2014'ten bugüne; GCC Internals kılavuzu, "Match and Simplify".
- Chris Fallin, "Cranelift's Instruction Selector DSL, ISLE: Term-Rewriting Made Practical", Bytecode Alliance blogu, 2023.
- Luc Maranget, "Compiling Pattern Matching to Good Decision Trees", *ML Workshop* 2008.
- Nuno P. Lopes, David Menendez, Santosh Nagarakatte ve John Regehr, "Provably Correct Peephole Optimizations with Alive", *PLDI* 2015.
- Alexa VanHattum ve diğerleri, "Lightweight, Modular Verification for WebAssembly-to-Native Instruction Selection", *ASPLOS* 2024 (Crocus).
- Franz Baader ve Tobias Nipkow, *Term Rewriting and All That*, Cambridge University Press, 1998.

**Sıradaki ders:** Dil tezgâhları. Spoofax, JetBrains MPS ve Rascal: bir dilin gramerinden ve semantiğinden editör, ayrıştırıcı, denetleyici ve üreticiyi birlikte elde eden sistemler.

---

## Ek: kural.c ve terim.h

<details>
<summary>kural.c</summary>

```c
/* kural.c: yeniden yazma kurallarindan eslestirici ureten arac (Ders 20.14).
   kural kurallar.txt -c > eslestirici.c    C eslestiricisi uret (islem basina switch, desenler ic ice sinamalara derlenir)
   kural kurallar.txt -olc N D              ayni kurallari YORUMLAYARAK N rastgele terimi (derinlik D) normallestir
   Kural: SOL -> SAG [? KOSUL]. A B C her terime, K M yalnizca sabitlere uyar; sag taraftaki sabit alt ifadeler hesaplanir. */
#include <ctype.h>
#include <time.h>
#include "terim.h"

enum { D_HER, D_SABDEG, D_SAYI, D_ISLEM, D_FONK, D_KUCUK };
typedef struct Desen { int tur, op, deg; uint64_t k; char fonk[8]; struct Desen *a, *b; } Desen;
typedef struct { Desen *sol, *sag, *kosul; char metin[160]; } Kural;
static Kural R[128]; static int nR;

/* ---------------- ayristirma (C oncelikleri) ---------------- */
static const char *g;
static void bos(void) { while (*g == ' ' || *g == '\t') g++; }
static Desen *yeni(int tur) { Desen *d = calloc(1, sizeof *d); d->tur = tur; return d; }
static Desen *ikili(int op, Desen *a, Desen *b) { Desen *d = yeni(D_ISLEM); d->op = op; d->a = a; d->b = b; return d; }
static Desen *ifade(void);
static Desen *birincil(void) {
    bos();
    if (*g == '(') { g++; Desen *d = ifade(); bos(); g++; return d; }
    if (isdigit((unsigned char)*g)) { Desen *d = yeni(D_SAYI); d->k = strtoull(g, (char **)&g, 10); return d; }
    if (isupper((unsigned char)*g)) {
        Desen *d = yeni(*g == 'K' || *g == 'M' ? D_SABDEG : D_HER); d->deg = *g == 'K' ? 3 : *g == 'M' ? 4 : *g - 'A'; g++; return d;
    }
    Desen *d = yeni(D_FONK); int n = 0;                 /* log2(...), us2(...) */
    while (isalnum((unsigned char)*g)) d->fonk[n++] = *g++;
    bos(); g++; d->a = ifade(); bos(); g++; return d;
}
static Desen *tekli_d(void) {
    bos();
    if (*g == '~') { g++; Desen *d = yeni(D_ISLEM); d->op = T_DEGIL; d->a = tekli_d(); return d; }
    if (*g == '-') { g++; Desen *d = yeni(D_ISLEM); d->op = T_EKSI; d->a = tekli_d(); return d; }
    return birincil();
}
static Desen *carp(void) { Desen *d = tekli_d(); for (bos(); *g == '*'; bos()) { g++; d = ikili(T_CARP, d, tekli_d()); } return d; }
static Desen *topla(void) {
    Desen *d = carp();
    for (bos(); (*g == '+' || *g == '-') && g[1] != '>'; bos()) { int op = *g++ == '+' ? T_TOPLA : T_CIKAR; d = ikili(op, d, carp()); }
    return d;
}
static Desen *kaydir(void) {
    Desen *d = topla();
    for (bos(); (g[0] == '<' && g[1] == '<') || (g[0] == '>' && g[1] == '>'); bos()) { int op = *g == '<' ? T_SOLA : T_SAGA; g += 2; d = ikili(op, d, topla()); }
    return d;
}
static Desen *ve(void) { Desen *d = kaydir(); for (bos(); *g == '&'; bos()) { g++; d = ikili(T_VE, d, kaydir()); } return d; }
static Desen *xor(void) { Desen *d = ve(); for (bos(); *g == '^'; bos()) { g++; d = ikili(T_XOR, d, ve()); } return d; }
static Desen *ifade(void) { Desen *d = xor(); for (bos(); *g == '|'; bos()) { g++; d = ikili(T_VEYA, d, xor()); } return d; }
static Desen *kosul(void) {
    Desen *d = ifade(); bos();
    if (*g == '<') { g++; Desen *k = yeni(D_KUCUK); k->a = d; k->b = ifade(); return k; }
    return d;
}
static void oku(const char *yol) {
    FILE *f = fopen(yol, "r"); if (!f) { perror(yol); exit(1); }
    char s[256];
    while (fgets(s, sizeof s, f)) {
        char *p = s; while (isspace((unsigned char)*p)) p++;
        if (!*p || *p == '#') continue;
        p[strcspn(p, "\n")] = 0;
        Kural *r = &R[nR++]; snprintf(r->metin, sizeof r->metin, "%s", p);
        g = p; r->sol = ifade(); bos(); g += 2; r->sag = ifade(); bos();
        if (*g == '?') { g++; r->kosul = kosul(); }
    }
    fclose(f);
}

/* ---------------- yorumlayici ---------------- */
static uint64_t ikili_hesap(int op, uint64_t a, uint64_t b) {
    switch (op) {
    case T_TOPLA: return a + b; case T_CIKAR: return a - b; case T_CARP: return a * b;
    case T_VE: return a & b; case T_VEYA: return a | b; case T_XOR: return a ^ b;
    case T_SOLA: return a << (b & 63); case T_SAGA: return a >> (b & 63);
    case T_DEGIL: return ~a; default: return -a;
    }
}
static uint64_t sabit_hesap(Desen *d, Terim **bag) {
    switch (d->tur) {
    case D_SAYI: return d->k;
    case D_SABDEG: return bag[d->deg]->k;
    case D_FONK: { uint64_t x = sabit_hesap(d->a, bag);
        return !strcmp(d->fonk, "log2") ? log2_(x) : !strcmp(d->fonk, "us2") ? (uint64_t)us2(x) : !strcmp(d->fonk, "us2a") ? (uint64_t)us2a(x) : (uint64_t)us2e(x); }
    case D_KUCUK: return sabit_hesap(d->a, bag) < sabit_hesap(d->b, bag);
    default: return ikili_hesap(d->op, sabit_hesap(d->a, bag), tekli(d->op) ? 0 : sabit_hesap(d->b, bag));
    }
}
static int sabit_mi(Desen *d) {                       /* yalnizca sabitlerden olusuyor mu (hesaplanabilir) */
    if (d->tur == D_HER) return 0;
    if (d->tur != D_ISLEM) return 1;
    return sabit_mi(d->a) && (tekli(d->op) || sabit_mi(d->b));
}
static long sinama_sayisi;
static int eslestir(Desen *d, Terim *t, Terim **bag) {
    sinama_sayisi++;
    switch (d->tur) {
    case D_HER: if (bag[d->deg]) return esit(bag[d->deg], t); bag[d->deg] = t; return 1;
    case D_SABDEG: if (t->op != T_SAB) return 0; if (bag[d->deg]) return bag[d->deg]->k == t->k; bag[d->deg] = t; return 1;
    case D_SAYI: return t->op == T_SAB && t->k == d->k;
    default: return t->op == d->op && eslestir(d->a, t->a, bag) && (tekli(d->op) || eslestir(d->b, t->b, bag));
    }
}
static Terim *kur(Desen *d, Terim **bag) {
    if (d->tur == D_HER) return bag[d->deg];
    if (sabit_mi(d)) return sab(sabit_hesap(d, bag));
    return terim(d->op, 0, kur(d->a, bag), tekli(d->op) ? 0 : kur(d->b, bag));
}
static long uygulama_sayisi;
static int dizinli, dizin[T_SAYI][128], ndizin[T_SAYI];   /* -dizin: kurallari kok islemine gore onceden ayir */
static int kok_islemi(Desen *d);
static void dizin_kur(void) { for (int i = 0; i < nR; i++) { int op = kok_islemi(R[i].sol); if (op >= 0) dizin[op][ndizin[op]++] = i; } }
static Terim *yorumla_dene(Terim *t) {
    int n = dizinli ? ndizin[t->op] : nR;
    for (int j = 0; j < n; j++) {
        int i = dizinli ? dizin[t->op][j] : j;
        Terim *bag[5] = {0};
        if (!eslestir(R[i].sol, t, bag)) continue;
        if (R[i].kosul && !sabit_hesap(R[i].kosul, bag)) continue;
        uygulama_sayisi++;
        return kur(R[i].sag, bag);
    }
    return 0;
}
/* en icten disa (innermost) normallestirme; uretilen eslestirici de ayni stratejiyi kullanir */
#define NORMAL_TANIMI(ad, dene) \
static Terim *ad(Terim *t) { \
    if (t->op <= T_SAB) return t; \
    Terim *a = ad(t->a), *b = tekli(t->op) ? 0 : ad(t->b); \
    if (a != t->a || b != t->b) t = terim(t->op, 0, a, b); \
    Terim *r = dene(t); \
    return r ? ad(r) : t; \
}
NORMAL_TANIMI(normal_yorum, yorumla_dene)

/* ---------------- kod uretimi ---------------- */
static const char *const op_ad[] = {"T_DEG", "T_SAB", "T_TOPLA", "T_CIKAR", "T_CARP", "T_VE", "T_VEYA", "T_XOR", "T_SOLA", "T_SAGA", "T_DEGIL", "T_EKSI"};
static int bagli[5];
static void eslesme_c(Desen *d, const char *yol) {    /* desen -> C sinamalari ve baglamalar */
    char c[128];
    switch (d->tur) {
    case D_HER:
        if (bagli[d->deg]) printf(" && esit(%c, %s)", 'A' + d->deg, yol);
        else { printf(" && ((%c = %s), 1)", 'A' + d->deg, yol); bagli[d->deg] = 1; }
        return;
    case D_SABDEG:
        printf(" && %s->op == T_SAB", yol);
        if (bagli[d->deg]) printf(" && %s->k == %c", yol, d->deg == 3 ? 'K' : 'M');
        else { printf(" && ((%c = %s->k), 1)", d->deg == 3 ? 'K' : 'M', yol); bagli[d->deg] = 1; }
        return;
    case D_SAYI: printf(" && %s->op == T_SAB && %s->k == %lluu", yol, yol, (unsigned long long)d->k); return;
    default:
        printf(" && %s->op == %s", yol, op_ad[d->op]);
        snprintf(c, sizeof c, "%s->a", yol); eslesme_c(d->a, c);
        if (!tekli(d->op)) { snprintf(c, sizeof c, "%s->b", yol); eslesme_c(d->b, c); }
    }
}
static void sabit_c(Desen *d) {                       /* sabit alt ifade -> C ifadesi (uint64_t) */
    switch (d->tur) {
    case D_SAYI: printf("%lluu", (unsigned long long)d->k); return;
    case D_SABDEG: putchar(d->deg == 3 ? 'K' : 'M'); return;
    case D_FONK: printf("%s(", !strcmp(d->fonk, "log2") ? "log2_" : d->fonk); sabit_c(d->a); putchar(')'); return;
    case D_KUCUK: putchar('('); sabit_c(d->a); printf(" < "); sabit_c(d->b); putchar(')'); return;
    default:
        if (tekli(d->op)) { printf("(%s", d->op == T_DEGIL ? "~" : "-"); sabit_c(d->a); putchar(')'); return; }
        putchar('('); sabit_c(d->a); printf(" %s ", islem_metni[d->op]);
        if (d->op == T_SOLA || d->op == T_SAGA) { putchar('('); sabit_c(d->b); printf(" & 63)"); } else sabit_c(d->b);
        putchar(')');
    }
}
static void kur_c(Desen *d) {                         /* sag taraf -> terim kuran C ifadesi */
    if (d->tur == D_HER) { putchar('A' + d->deg); return; }
    if (sabit_mi(d)) { printf("sab("); sabit_c(d); putchar(')'); return; }
    printf("terim(%s, 0, ", op_ad[d->op]); kur_c(d->a); printf(", ");
    if (tekli(d->op)) printf("0"); else kur_c(d->b);
    putchar(')');
}
static int kok_islemi(Desen *d) { return d->tur == D_ISLEM ? d->op : d->tur == D_SABDEG || d->tur == D_SAYI ? T_SAB : -1; }
static void uret(const char *kaynak) {
    printf("/* kural tarafindan %s dosyasindan uretildi: %d kural */\n", kaynak, nR);
    for (int op = T_SAB; op < T_SAYI; op++) {
        int var = 0; for (int i = 0; i < nR; i++) if (kok_islemi(R[i].sol) == op) var = 1;
        if (!var || op == T_SAB) continue;
        printf("static Terim *dene_%s(Terim *n) {\n    Terim *A, *B, *C; uint64_t K, M; (void)A; (void)B; (void)C; (void)K; (void)M;\n", op_ad[op] + 2);
        for (int i = 0; i < nR; i++) {
            if (kok_islemi(R[i].sol) != op) continue;
            memset(bagli, 0, sizeof bagli);
            printf("    /* %s */\n    if (1", R[i].metin);
            eslesme_c(R[i].sol->a, "n->a");
            if (!tekli(op)) eslesme_c(R[i].sol->b, "n->b");
            if (R[i].kosul) { printf(" && "); sabit_c(R[i].kosul); }
            printf(")\n        return ");
            kur_c(R[i].sag);
            printf(";\n");
        }
        printf("    return 0;\n}\n");
    }
    printf("static Terim *uretilen_dene(Terim *n) {\n    switch (n->op) {\n");
    for (int op = T_TOPLA; op < T_SAYI; op++) {
        int var = 0; for (int i = 0; i < nR; i++) if (kok_islemi(R[i].sol) == op) var = 1;
        if (var) printf("    case %s: return dene_%s(n);\n", op_ad[op], op_ad[op] + 2);
    }
    printf("    }\n    return 0;\n}\n");
}

/* ---------------- olcum ---------------- */
static double simdi(void) { struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec + t.tv_nsec * 1e-9; }
#ifndef URETILEN
int main(int argc, char **argv) {
    if (argc < 3) { fprintf(stderr, "kullanim: kural kurallar.txt -c | -olc N D\n"); return 2; }
    oku(argv[1]);
    if (!strcmp(argv[2], "-c")) { uret(argv[1]); return 0; }
    int N = atoi(argv[3]), D = atoi(argv[4]);
    if (argc > 5 && !strcmp(argv[5], "-dizin")) { dizinli = 1; dizin_kur(); }
#define NORMAL normal_yorum
#define AD "yorumlayici"
#else
#include URETILEN
NORMAL_TANIMI(normal_uretilen, uretilen_dene)
int main(int argc, char **argv) {
    (void)argc; int N = atoi(argv[1]), D = atoi(argv[2]);
#define NORMAL normal_uretilen
#define AD "uretilen"
#endif
    Terim **t = malloc(sizeof *t * N);
    for (int i = 0; i < N; i++) t[i] = rastgele_terim(D);
    long once = 0, sonra = 0; uint64_t ozet = 0, hata = 0;
    for (int i = 0; i < N; i++) once += boyut(t[i]);
    double a = simdi();
    Terim **s = malloc(sizeof *s * N);
    for (int i = 0; i < N; i++) s[i] = NORMAL(t[i]);
    double b = simdi();
    for (int i = 0; i < N; i++) {
        sonra += boyut(s[i]);
        for (int j = 0; j < 4; j++) {                  /* anlam korunuyor mu: rastgele degiskenlerle */
            uint64_t v[3] = {rastgele(), rastgele() & 0xff, rastgele()};
            uint64_t x = hesapla(t[i], v), y = hesapla(s[i], v);
            if (x != y) hata++;
            ozet = ozet * 31 + y;
        }
    }
    printf("%s: %d terim, dugum %ld -> %ld, %.3f s, anlam hatasi %llu, ozet %016llx\n",
           AD, N, once, sonra, b - a, (unsigned long long)hata, (unsigned long long)ozet);
    if (N <= 8) for (int i = 0; i < N; i++) { yaz(stdout, t[i]); printf("  =>  "); yaz(stdout, s[i]); printf("\n"); }
    return 0;
}
```

</details>

<details>
<summary>terim.h</summary>

```c
/* terim.h: kural yorumlayicisinin ve uretilen eslestiricinin ortak terim gosterimi (Ders 20.14).
   Terimler 64 bitlik tamsayi ifadeleri: degiskenler (x, y, z), sabitler ve islemler. */
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
enum { T_DEG, T_SAB, T_TOPLA, T_CIKAR, T_CARP, T_VE, T_VEYA, T_XOR, T_SOLA, T_SAGA, T_DEGIL, T_EKSI, T_SAYI };
static const char *const islem_metni[] = {"", "", "+", "-", "*", "&", "|", "^", "<<", ">>", "~", "-"};
typedef struct Terim { int op; uint64_t k; struct Terim *a, *b; } Terim;   /* T_DEG: k degisken numarasi */
static long terim_sayisi;
static Terim *terim(int op, uint64_t k, Terim *a, Terim *b) {
    static Terim *blok; static int kalan;
    if (!kalan) { blok = malloc(sizeof(Terim) * 65536); kalan = 65536; }
    kalan--; terim_sayisi++;
    Terim *t = blok++; t->op = op; t->k = k; t->a = a; t->b = b; return t;
}
static Terim *sab(uint64_t k) { return terim(T_SAB, k, 0, 0); }
static int tekli(int op) { return op == T_DEGIL || op == T_EKSI; }
static int esit(Terim *x, Terim *y) {           /* yapisal esitlik (dogrusal olmayan desenler icin) */
    if (x == y) return 1;
    if (x->op != y->op || x->k != y->k) return 0;
    if (x->op <= T_SAB) return 1;
    return esit(x->a, y->a) && (tekli(x->op) || esit(x->b, y->b));
}
static uint64_t hesapla(Terim *t, const uint64_t *v) {
    switch (t->op) {
    case T_DEG: return v[t->k];
    case T_SAB: return t->k;
    case T_TOPLA: return hesapla(t->a, v) + hesapla(t->b, v);
    case T_CIKAR: return hesapla(t->a, v) - hesapla(t->b, v);
    case T_CARP: return hesapla(t->a, v) * hesapla(t->b, v);
    case T_VE: return hesapla(t->a, v) & hesapla(t->b, v);
    case T_VEYA: return hesapla(t->a, v) | hesapla(t->b, v);
    case T_XOR: return hesapla(t->a, v) ^ hesapla(t->b, v);
    case T_SOLA: return hesapla(t->a, v) << (hesapla(t->b, v) & 63);
    case T_SAGA: return hesapla(t->a, v) >> (hesapla(t->b, v) & 63);
    case T_DEGIL: return ~hesapla(t->a, v);
    default: return -hesapla(t->a, v);
    }
}
static int boyut(Terim *t) { return t->op <= T_SAB ? 1 : 1 + boyut(t->a) + (tekli(t->op) ? 0 : boyut(t->b)); }
static void yaz(FILE *o, Terim *t) {
    if (t->op == T_DEG) { fputc("xyzw"[t->k], o); return; }
    if (t->op == T_SAB) { fprintf(o, "%llu", (unsigned long long)t->k); return; }
    if (tekli(t->op)) { fputs(islem_metni[t->op], o); yaz(o, t->a); return; }
    fputc('(', o); yaz(o, t->a); fprintf(o, " %s ", islem_metni[t->op]); yaz(o, t->b); fputc(')', o);
}
/* kosullarda ve sag tarafta kullanilan sabit fonksiyonlari */
static int us2(uint64_t k) { return k && !(k & (k - 1)); }
static int us2a(uint64_t k) { return k > 2 && us2(k - 1); }
static int us2e(uint64_t k) { return k > 1 && us2(k + 1); }
static uint64_t log2_(uint64_t k) { uint64_t l = 0; while (k > 1) { k >>= 1; l++; } return l; }
/* rastgele ifadeler (yorumlayici ve uretilen eslestirici ayni dizilerle olculsun) */
static uint64_t tohum = 0x2545F4914F6CDD1DULL;
static uint64_t rastgele(void) { tohum ^= tohum << 13; tohum ^= tohum >> 7; tohum ^= tohum << 17; return tohum; }
static Terim *rastgele_terim(int derinlik) {
    static const uint64_t sabitler[] = {0, 1, 1, 2, 3, 4, 7, 8, 9, 15, 16, 17, 31, 64};
    uint64_t r = rastgele();
    if (derinlik == 0 || r % 7 == 0) return r % 3 ? terim(T_DEG, (r >> 8) % 3, 0, 0) : sab(sabitler[(r >> 8) % 14]);
    int op = T_TOPLA + (int)((r >> 16) % 10);
    if (op == T_SOLA || op == T_SAGA) return terim(op, 0, rastgele_terim(derinlik - 1), sab((r >> 24) % 5));
    if (tekli(op)) return terim(op, 0, rastgele_terim(derinlik - 1), 0);
    return terim(op, 0, rastgele_terim(derinlik - 1), rastgele_terim(derinlik - 1));
}
```

</details>
