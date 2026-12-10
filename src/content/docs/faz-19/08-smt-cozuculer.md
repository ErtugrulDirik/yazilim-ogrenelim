---
title: "19.8 SMT çözücüler"
description: "SAT'ın üzerine teoriler: SMT-LIB dili, DPLL(T) mimarisi, eşitlik ve yorumlanmamış fonksiyonlar (Ders 19.5'in kongrüans kapanışı), doğrusal aritmetik ve bit-vektörler; bit-vektör eşitliklerini Tseitin dönüşümüyle devreye çevirip Ders 19.7'nin çözücüsüne veren 250 satırlık bir C aracı; 8 bitte (x + y) >> 1 ortalamasının x = 192, y = 64 ile taşması; çarpmanın değişmeliliğinin bit düzeyinde 12 bitte bile çözülemezken Z3'ün kelime düzeyinde anında ispatlaması; Ders 19.4'ün 28 kuralının 64 bitte Z3 ile denetlenmesi ve (A << K) << M kuralında gizli kalmış gerçek bir hatanın bulunması; zaman aşımına uğrayan bir kuralın 64 örneğe bölünerek 1,8 saniyede ispatı; işaretli kalanın karşı örneği; sabite bölmenin sihirli sayısında SMT'nin 2³² girdiyi tek tek denemeye kaybettiği yer."
---

Ders 19.7'nin çözücüsü yalnızca Boole değişkenleri biliyor. Oysa ispatlamak istediğimiz şeyler 64 bitlik tamsayılar hakkında: `A % K = A & (K - 1)`, `(x | y) - (x & y) = x ^ y`. **SMT** (satisfiability modulo theories) bu boşluğu dolduruyor: bir SAT çözücünün üzerine tamsayıların, bit-vektörlerin, dizilerin, yorumlanmamış fonksiyonların **teorilerini** ekleyen çözücüler. Z3 (Microsoft Research, de Moura ve Bjørner, 2008) ve CVC5 en yaygın olanları. Faz 17'de Z3'ü doğrulama koşullarını ispatlamak için bir kara kutu olarak kullanmıştık (Ders 17.10). Bu ders kutunun içine bakıyor ve onu bu fazın asıl işi için kullanıyor: kod üreticilerinin kurallarını **ispatlamak**.

---

## 1. Dil

SMT-LIB 2, çözücülerin ortak girdi dili (Barrett, Fontaine ve Tinelli). Lisp sözdizimi; her değişkenin bir **sıralaması** (sort) var: `Bool`, `Int`, `(_ BitVec 64)`. Bir eşitliğin **her** girdi için doğru olduğunu göstermek için değilini yazıp sağlanamaz olduğunu soruyoruz:

```lisp
(declare-const x (_ BitVec 64))
(declare-const y (_ BitVec 64))
(assert (not (= (bvsub (bvor x y) (bvand x y)) (bvxor x y))))
(check-sat)
```

`unsat` cevabı, "bu eşitliği bozan hiçbir 64 bitlik `x`, `y` yok" demek: 2¹²⁸ girdinin tamamı için bir ispat. `sat` cevabı bir karşı örnekle geliyor (`get-model`). Bit-vektör işlemleri C'nin işaretsiz aritmetiğiyle aynı: `bvadd` 2⁶⁴ modunda toplama, `bvshl` sola kaydırma (miktar ≥ 64 ise sonuç 0), `bvudiv` işaretsiz bölme, `bvsrem` işaretli kalan.

## 2. DPLL(T)

SMT çözücülerin baskın mimarisi **DPLL(T)** (Nieuwenhuis, Oliveras ve Tinelli, 2006). Formülün Boole iskeleti bir SAT çözücüye veriliyor: her **teori atomu** (`x < y + 1`, `f(a) = b`) bir Boole değişkeniyle değiştiriliyor. SAT çözücü bir atama bulunca, doğru sayılan atomların **birlikte** tutarlı olup olmadığı bir **teori çözücüsüne** soruluyor. Tutarsızsa teori çözücü bir **açıklama** (tutarsız bir alt küme) döndürüyor ve bu, SAT çözücüye öğrenilen bir cümlecik olarak ekleniyor (Ders 19.7'nin CDCL'i). Böylece her teori çözücüsü yalnızca **atom kümelerinin tutarlılığına** karar vermek zorunda: Boole yapı SAT çözücünün işi.

Teori çözücüleri bu fazın önceki ve sonraki derslerinden tanıdık:

| Teori | Teori çözücüsü | Ders |
| --- | --- | --- |
| Eşitlik ve yorumlanmamış fonksiyonlar (EUF) | kongrüans kapanışı (e-graph) | 19.5 |
| Doğrusal reel aritmetik (LRA) | simpleks | 19.15 |
| Doğrusal tamsayı aritmetiği (LIA) | simpleks + dal-sınır + kesme düzlemleri | 19.15 |
| Bit-vektörler (BV) | önce kelime düzeyinde sadeleştirme, sonra bit-blasting ile SAT | bu ders |
| Diziler | okuma-yazma aksiyomlarının örneklenmesi | 17.10 |
| Nicelikli formüller | e-eşleştirme ile örnekleme | 19.6 |

## 3. Bit-blasting

Bit-vektör teorisinin en doğrudan çözümü, her 64 bitlik değişkeni 64 Boole değişkenine, her işlemi bir **devreye** çevirmek: toplama bir dalgalı elde toplayıcısı, çarpma bir kaydır-topla dizisi, değişken kaydırma bir namlu kaydırıcı (Faz 7'de kapılardan kurduğumuz devrelerin aynısı). Devre de **Tseitin dönüşümüyle** (1968) CNF'ye iniyor: her kapının çıktısı yeni bir değişken; *c* = *a* ∧ *b* üç cümlecikle ifade ediliyor: (¬*c* ∨ *a*), (¬*c* ∨ *b*), (*c* ∨ ¬*a* ∨ ¬*b*). Tseitin dönüşümü formülü üstel değil **doğrusal** boyda tutuyor; sonuç orijinal formülle eşdeğer değil ama **eşsağlanabilir**.

`bv` aracı bunu yapıyor. Kapılar sabitleri katlıyor (`a ∧ 0 = 0`, `a ⊕ a = 0`), böylece sabitlerle kurulan devreler küçülüyor:

```c
/* ---- bit-blasting: her deger W tane literal; Tseitin ile CNF ---- */
static int W, nv = 1;                                    /* degisken 1: sabit DOGRU */
#define D 1
#define Y (-1)
static FILE *cnf; static long ncum;
static void cum(int a, int b, int c) { if (c) fprintf(cnf, "%d %d %d 0\n", a, b, c); else if (b) fprintf(cnf, "%d %d 0\n", a, b); else fprintf(cnf, "%d 0\n", a); ncum++; }
static int yeni(void) { return ++nv; }
static int VEk(int a, int b) {                           /* c <-> a & b, sabitler katlanir */
    if (a == Y || b == Y || a == -b) return Y;
    if (a == D) return b;
    if (b == D || a == b) return a;
    int c = yeni(); cum(-c, a, 0); cum(-c, b, 0); cum(c, -a, -b); return c;
}
static int VEYAk(int a, int b) { return -VEk(-a, -b); }
static int XORk(int a, int b) {
    if (a == Y) return b;
    if (b == Y) return a;
    if (a == D) return -b;
    if (b == D) return -a;
    if (a == b) return Y;
    if (a == -b) return D;
    int c = yeni(); cum(-c, a, b); cum(-c, -a, -b); cum(c, -a, b); cum(c, a, -b); return c;
}
static int SECk(int s, int a, int b) { return VEYAk(VEk(s, a), VEk(-s, b)); }   /* s ? a : b */
static void topla_k(const int *a, const int *b, int elde, int *s) {           /* dalgali elde toplayici */

    for (int i = 0; i < W; i++) {
        int t = XORk(a[i], b[i]);
        s[i] = XORk(t, elde);
        elde = VEYAk(VEk(a[i], b[i]), VEk(elde, t));
    }
}
```

İki ifadenin eşitliği bir **gönye** (miter) devresiyle soruluyor: iki devrenin çıktı bitleri karşılıklı XOR'lanıyor ve "en az bir XOR 1" cümleciği ekleniyor. Bu CNF sağlanamazsa iki ifade **her** girdide eşit. Sağlanabilirse model bir karşı örnek. CNF, Ders 19.7'nin `sat`'ına veriliyor:

```text
$ ./bv sat 8 'x + y' '(x ^ y) + ((x & y) << 1)'
    CDCL: 110 degisken, 324 cumlecik; 571 karar, 279 catisma, 279 ogrenilen (ort. 6.4 literal), 0 silinen; 0.001 s
  esit: 8 bitte karsi ornek yok (UNSAT)
$ ./bv sat 16 'x * 3' '(x << 1) + x'
    CDCL: 176 degisken, 551 cumlecik; 535 karar, 312 catisma, 312 ogrenilen (ort. 8.2 literal), 0 silinen; 0.001 s
  esit: 16 bitte karsi ornek yok (UNSAT)
$ ./bv sat 8 '(x + y) >> 1' '(x & y) + ((x ^ y) >> 1)'
    CDCL: 111 degisken, 327 cumlecik; 42 karar, 0 catisma, 0 ogrenilen (ort. 0.0 literal), 0 silinen; 0.000 s
FARKLI, karsi ornek: x = 192 y = 64
```

Üçüncüsü Faz 5'in klasiği: iki sayının ortalaması. Sağdaki ifade taşmadan ortalama alıyor; soldaki `x + y`'de taşıyor: 192 + 64 = 256, 8 bitte 0, yarısı 0; doğru cevap 128. Çözücü bunu 42 kararda, hiç çatışmasız buldu. 2007'de Java'nın ikili aramasında bulunan meşhur hata (`(low + high) / 2`) tam olarak bu.

## 4. Bit-blasting'in duvarı: çarpma

Aynı yöntemle çarpmanın değişmeliliğini soralım:

| bit | CNF değişken | CNF cümlecik | bizim CDCL | Z3, aynı CNF | Z3, kelime düzeyi |
| --- | --- | --- | --- | --- | --- |
| 4 | 75 | 221 | 150 çatışma, < 1 ms | 0,01 s | < 0,01 s |
| 6 | 181 | 561 | 2 123 çatışma, 0,013 s | 0,02 s | < 0,01 s |
| 8 | 335 | 1 061 | 44 213 çatışma, 0,49 s | 0,60 s | < 0,01 s |
| 10 | 537 | 1 721 | 704 537 çatışma, 20,5 s | 15,9 s | < 0,01 s |
| 12 | | | 60 saniyede bitmedi | 60 saniyede bitmedi | 0,02 s |

`x * y = y * x` her ilkokul öğrencisinin bildiği bir şey, ama iki çarpma devresinin eşdeğerliğini bit düzeyinde ispatlamak CDCL için çok zor: her iki bitte süre 20–40 kat artıyor ve 12 bitte bile duvar. Çarpma devrelerinin eşdeğerliği, donanım doğrulamasında bilinen en zor problemlerden biri (çözünürlük ispatlarının üstel olduğuna dair sonuçlar var). Z3'ün kendi SAT motoru aynı CNF'de bizimkinden çok daha hızlı değil.

Ama aynı soru Z3'e SMT-LIB olarak, **kelime düzeyinde** verilince 0,02 saniyede bitiyor. Sebep: Z3 bit-blasting'den önce formülü sadeleştiriyor ve değişmeli işlemlerin argümanlarını kanonik bir sıraya diziyor (Ders 19.2 ve 19.4'teki kanonik sıra). `(bvmul x y)` ile `(bvmul y x)` aynı terime iniyor, eşitlik `true` oluyor ve SAT çözücüye hiç gidilmiyor. SMT'nin gücü bu: teorinin **yapısını** bilmek. Bit-blasting son çare.

## 5. Ders 19.4'ün kuralları

Şimdi asıl iş. Ders 19.4'teki 28 kuralın her birini 64 bitte Z3'e soralım. `bv kurallar` kural dosyasını okuyor ve her kural için bir SMT-LIB sorgusu üretiyor: desen değişkenleri `A`, `B`, `K`, `M` serbest 64 bitlik değişkenler; koşul bir varsayım; sonuç "sol ≠ sağ sağlanabilir mi?". `log2(K)` gibi yerleşik fonksiyonlar taze bir `L` değişkeni ve `K = 1 << L` varsayımıyla ifade ediliyor:

```c
/* ---- SMT-LIB 2 ---- */
static const char *smt_op[] = {"", "", "bvadd", "bvsub", "bvmul", "bvudiv", "bvurem", "bvand", "bvor", "bvxor", "bvshl", "bvlshr", "bvnot", "bvneg"};
static char ekstra[4096];                                /* log2, us2 icin taze degiskenler ve kosullari */
static int ntaze;
static void smt(int e, FILE *o) {
    Dugum *d = &N[e];
    if (d->op == DEG) { fprintf(o, "%s", d->ad); return; }
    if (d->op == SAB) { fprintf(o, "(_ bv%llu %d)", (unsigned long long)d->d, W); return; }
    if (d->op == FONK) {                                 /* log2(e): e = 1 << L olan taze L; us2(e): e 2'nin kuvveti mi */
        char *b; size_t n; FILE *m = open_memstream(&b, &n);
        int ilk = !strcmp(d->ad, "us2a") || !strcmp(d->ad, "us2e");
        fprintf(m, "%s", ilk ? (!strcmp(d->ad, "us2a") ? "(bvsub " : "(bvadd ") : "");
        smt(d->a, m);
        if (ilk) fprintf(m, " (_ bv1 %d))", W);
        fclose(m);
        int L = ntaze++;
        snprintf(ekstra + strlen(ekstra), sizeof ekstra - strlen(ekstra),
                 "(declare-const L%d (_ BitVec %d))\n(assert (bvult L%d (_ bv%d %d)))\n", L, W, L, W, W);
        if (!strcmp(d->ad, "log2")) {
            snprintf(ekstra + strlen(ekstra), sizeof ekstra - strlen(ekstra), "(assert (= %s (bvshl (_ bv1 %d) L%d)))\n", b, W, L);
            fprintf(o, "L%d", L);
        } else fprintf(o, "(ite (= %s (bvshl (_ bv1 %d) L%d)) (_ bv1 %d) (_ bv0 %d))", b, W, L, W, W);
        free(b);
        return;
    }
    fprintf(o, "(%s ", smt_op[d->op]); smt(d->a, o);
    if (d->b >= 0) { fprintf(o, " "); smt(d->b, o); }
    fprintf(o, ")");
}
static void degiskenler(int e, FILE *o, char seen[][16], int *ns) {
```

Örneğin `A * K -> A << log2(K) ? us2(K)` kuralı şu sorguya dönüşüyor (biçimlendirildi):

```lisp
(declare-const A (_ BitVec 64))
(declare-const K (_ BitVec 64))
(declare-const L0 (_ BitVec 64))
(assert (bvult L0 (_ bv64 64)))
(assert (= K (bvshl (_ bv1 64) L0)))                 ; log2(K) = L0 olsun diye
(declare-const L1 (_ BitVec 64))
(assert (bvult L1 (_ bv64 64)))
(assert (not (= (ite (= K (bvshl (_ bv1 64) L1)) (_ bv1 64) (_ bv0 64)) (_ bv0 64))))   ; us2(K)
(assert (not (= (bvmul A K) (bvshl A L0))))
(check-sat)
```

```text
$ ./bv kurallar ../04/kurallar.txt
  dogru    A + 0 -> A
  dogru    A * 1 -> A
  dogru    A * 0 -> 0
  dogru    A & 0 -> 0
  dogru    A | 0 -> A
  dogru    A ^ 0 -> A
  dogru    A - A -> 0
  dogru    A ^ A -> 0
  dogru    A & A -> A
  dogru    A | A -> A
  dogru    ~~A -> A
  dogru    -(-A) -> A
  dogru    A * K -> A << log2(K) ? us2(K)
  dogru    A * K -> A + (A << log2(K - 1)) ? us2a(K)
  timeout  A * K -> (A << log2(K + 1)) - A ? us2e(K)
           karsi ornek:
  dogru    A / K -> A >> log2(K) ? us2(K)
  dogru    A % K -> A & (K - 1) ? us2(K)
  dogru    (A | B) - (A & B) -> A ^ B
  dogru    (A & B) + (A | B) -> A + B
  dogru    (A ^ B) + ((A & B) << 1) -> A + B
  dogru    A - (A & B) -> A & ~B
  dogru    (A | B) - B -> A & ~B
  dogru    ~A + 1 -> -A
  dogru    ~(A - 1) -> -A
  dogru    ~A | ~B -> ~(A & B)
  dogru    ~A & ~B -> ~(A | B)
  dogru    A + A -> A << 1
  YANLIS   (A << K) << M -> A << (K + M) ? (K + M) < 64
           karsi ornek: A=2094093724312435157 K=72057628397666306 M=18374686445311885312
28 kural, 26 dogru, 2 yanlis ya da bilinmiyor
```

26 kural, 2¹²⁸'e varan girdi uzaylarının tamamında ispatlandı. Ders 19.4'teki 10⁶ rastgele girdilik sınamanın veremeyeceği bir güvence.

**Bir kural yanlış.** Son kural, `(A << K) << M -> A << (K + M) ? (K + M) < 64`, kaydırma miktarları toplamı 64'ü geçmiyorsa iki kaydırmayı birleştiriyor. Z3'ün karşı örneğinde `K + M` 2⁶⁴ modunda taşıp küçük bir sayı oluyor; ama asıl sorun daha basit. Kuralın koşulu `(K + M) < 64` ve Ders 19.4'ün ayrıştırıcısında `<` işlemi **yok**: ayrıştırıcı `(K + M)`'yi okuyup durdu, `< 64` sessizce yok sayıldı ve koşul "`K + M` sıfır değilse" oldu. `bv` aynı ayrıştırıcıyı kullandığı için aynı koşulu gördü ve kuralın o haliyle yanlış olduğunu gösterdi. Hata gerçek mi? Ders 19.4'ün aracında:

```text
$ secici kurallar.txt '(x << 40) << 30' && cc -O2 -o dene dene.c f.s ref.c && ./dene
girdi:  ((x << 40ull) << 30ull)
sonra:  (x << 70ull)
  kural: (A << K) << M -> A << (K + M) ? (K + M) < 64
maliyet 2, 2 komut (ret haric):
    movz x9, #70, lsl #0
    lsl x0, x0, x9
  fark: x=6e0db
  fark: x=305f050c368dcc74
  fark: x=9ad2e144d6e8f2cf
  1000000 rastgele girdi, 996101 fark
```

`(x << 40) << 30` her zaman 0 (bütün bitler dışarı kayıyor). Kural onu `x << 70`'e çevirdi; AArch64'ün yazmaçla kaydırması miktarın yalnızca alt 6 bitini kullanıyor (70 mod 64 = 6), dolayısıyla üretilen kod `x << 6` hesaplıyor. Ders 19.4'ün tablosundaki on beş ifadenin hiçbiri bu kuralı 64'ü aşan miktarlarla tetiklemediği için hata görünmedi; rastgele **girdiler** üretmek, rastgele **ifadeler** üretmediği sürece bu tür hataları bulamıyor. Doğrulayıcı ise kuralın kendisine bakıyor: bütün `A`, `K`, `M` için.

Bu, Alive'ın (Ders 19.4'ün 7. bölümü) LLVM'de yaptığının küçük bir örneği: kurallar bir DSL'de yazılıyor, her biri SMT ile ispatlanıyor ve hatalı kurallar derleyiciye girmeden yakalanıyor. Ders 19.23'te aynı fikri kurallara değil, üretilen **her çıktıya** uygulayacağız.

**Bir kural zaman aşımına uğradı.** `A * K -> (A << log2(K + 1)) - A ? us2e(K)` 20 saniyede (110 saniyeye çıkarınca da) ispatlanamadı. Kural doğru: `K = 2^L − 1` ise `A · K = A · 2^L − A`. Ama sorgu `A` ile **sembolik** `K`'nın çarpımını içeriyor; yukarıdaki tablo bunun ne kadar zor olduğunu gösterdi. Bir hemen hemen her zaman işe yarayan çözüm: sembolik değişkeni **örneklemek**. `L` yalnızca 64 değer alabiliyor; her değer için ayrı bir sorgu:

```text
$ for L in $(seq 0 63); do K=$(( (1 << L) - 1 )); ./bv smt 64 "A * $K" "(A << $L) - A" > t.smt2; z3 t.smt2; done
64 sorgudan 64 unsat     (toplam 1,8 s)
```

Her sorguda çarpım bir **sabitle**: Z3 onu kaydırmalar ve toplamalar olarak sadeleştirip anında ispatlıyor. 64 sorgu 1,8 saniye. (Bash'in aritmetiği 63 bitte taşıyor; asıl betik sabitleri Python ile hesaplıyor.)

## 6. Karşı örnek üreteci olarak SMT

Ders 19.4'ün 4. alıştırması `A % K -> A & (K - 1)`'in işaretli sayılarda yanlış olduğunu söylüyordu. Z3:

```lisp
; isaretli.smt2: A % 8 -> A & 7 isaretli sayilarda dogru mu? (C'de % sifira dogru yuvarlar: bvsrem)
(declare-const a (_ BitVec 64))
(assert (not (= (bvsrem a #x0000000000000008) (bvand a #x0000000000000007))))
(check-sat)
(get-value (a (bvsrem a #x0000000000000008) (bvand a #x0000000000000007)))
```

```text
$ z3 isaretli.smt2
sat
((a #x8000000000000003)
 ((bvsrem a #x0000000000000008) #xfffffffffffffffb)
 ((bvand a #x0000000000000007) #x0000000000000003))
```

`a` = −2⁶³ + 3, en küçük 64 bitlik sayının biraz üstü: `a % 8 = −5`, `a & 7 = 3`. 0,02 saniye. Bir karşı örnek bulmak, ispat bulmaktan genellikle çok daha kolay: çözücünün tek bir modele rastlaması yetiyor.

Ders 5.14'ün "zor böleni" 7: 32 bitlik `x / 7` için sihirli sayı 33 bitlik `0x124924925`, kaydırma 35. 64 bitlik çarpım `x · M` taşabilir (`x` < 2³², `M` < 2³³, çarpım < 2⁶⁵); düzeltmesiz sürüm yanlış olmalı:

```lisp
; bol7.smt2: x / 7 icin 33 bitlik sihirli sayi 0x124924925 ve 35 bit kaydirma (Ders 5.14).
(declare-const x (_ BitVec 32))
(define-fun x64 () (_ BitVec 64) ((_ zero_extend 32) x))
(define-fun saf () (_ BitVec 32) ((_ extract 31 0) (bvlshr (bvmul x64 #x0000000124924925) (_ bv35 64))))
(assert (not (= (bvudiv x #x00000007) saf)))
(check-sat)
(get-value (x (bvudiv x #x00000007) saf))
```

```text
$ z3 bol7.smt2
sat
((x #xffff0fd6)
 ((bvudiv x #x00000007) #x249226d5)
 (saf #x049226d5))
```

0,05 saniyede bir karşı örnek: `x = 0xffff0fd6` için çarpım 2⁶⁴'ü aşıyor ve en üst bit kayboluyor (`0x249226d5` yerine `0x049226d5`). Ders 5.14'teki "ek düzeltme" tam bu biti kurtarıyor.

## 7. SMT'nin kaybettiği yer

Peki doğru sihirli sayıları **ispatlayabilir** miyiz? `x / 3 = (x · 0xAAAAAAAB) >> 33`, 32 bitlik `x` için:

```lisp
; bol3.smt2: 32 bitlik isaretsiz x icin x / 3 = (x * 0xAAAAAAAB) >> 33 (Ders 5.14), 64 bitlik carpimla
(declare-const x (_ BitVec 32))
(define-fun x64 () (_ BitVec 64) ((_ zero_extend 32) x))
(define-fun sihirli () (_ BitVec 32) ((_ extract 31 0) (bvlshr (bvmul x64 #x00000000AAAAAAAB) (_ bv33 64))))
(assert (not (= (bvudiv x #x00000003) sihirli)))
(check-sat)
```

```text
$ time z3 bol3.smt2
^C
real	9m44s
```

Z3 dokuz dakikadan fazla çalıştı ve sonuç vermedi; durdurduk. Sorun yine çarpma: `x64 · 0xAAAAAAAB` 32 bitlik sembolik bir değerle bir sabitin 64 bitlik çarpımı (sabit, kaydırmalar ve toplamalar olarak açılsa bile 16 toplayıcılık bir devre) ve üstüne bir bölme devresi.

Bölmeyi tanımıyla değiştirmek (`q = x / 3` ancak ve ancak `3q ≤ x < 3q + 3`) de yetmedi: 100 saniyede sonuç yok. Oysa 2³² girdinin **hepsini** denemek:

```c
/* kaba.c: x / 3 sihirli sayisini 2^32 girdinin hepsinde dener */
#include <stdint.h>
#include <stdio.h>
int main(void) {
    uint64_t hata = 0; volatile uint64_t uc = 3; uint64_t d = uc;   /* derleyici x / 3 icin kendi sihirli sayisini kullanmasin */
    for (uint64_t x = 0; x < (1ull << 32); x++) hata += x / d != (x * 0xAAAAAAABull) >> 33;
    printf("2^32 girdi, %llu hata\n", (unsigned long long)hata);
}
```

```text
$ cc -O2 -o kaba kaba.c && time ./kaba
2^32 girdi, 0 hata
real 3.45
```

3,5 saniye. 32 bitte kaba kuvvet de bir ispat (sonlu bir uzayın tamamı) ve çarpma içeren sorularda SMT'den hızlı. 64 bitte ise ikisi de yetmiyor: 2⁶⁴ girdi 1 700 yıl sürer, SMT de çarpma devresinde boğuluyor. O zaman tek yol **matematik**: Granlund–Montgomery teoremi, sihirli sayının her `x` için doğru sonuç verdiğini bir eşitsizlikle ispatlıyor ve bir üretici bu eşitsizliği her bölen için **hesaplayıp** denetleyebiliyor. Ders 19.20'nin konusu bu: ispatı üreticinin içine koymak.

Ders 19.8'in dersi üç katmanlı bir doğrulama stratejisi: kelime düzeyinde sadeleşebilen kurallar için SMT (anında); çarpma içeren ama küçük girdi uzaylı sorular için örnekleme ya da kaba kuvvet; büyük ve aritmetik ağırlıklı sorular için elle (ya da Lean ile, Faz 22) ispatlanmış bir teorem.

---

## Alıştırmalar

**1** – `./bv sat 8 'x - y' 'x + ~y + 1'` ve `./bv sat 8 '-x' '~(x - 1)'` eşitliklerini ispatla. Kaç çatışma gerekiyor?

**2** – "`K + M` < 64" demek yetmez: `K + M` 2⁶⁴ modunda taşarsa küçük görünür. `K`, `M` ve `K + M`'nin üçünün de 64'ten küçük olması gerekiyor; üçünü VEYA'layıp 6 bit sağa kaydırınca sonuç ancak o zaman 0. Mevcut işlemlerle "0 ise 1, değilse 0": `1 >> X` (`X ≥ 1` ise 0).

```text
$ ./bv kurallar k2.txt
  dogru    (A << K) << M -> A << (K + M) ? 1 >> ((K | M | (K + M)) >> 6)
1 kural, 1 dogru, 0 yanlis ya da bilinmiyor
```

Daha iyi çözüm, ayrıştırıcıya karşılaştırma işlemlerini eklemek ve tanımadığı bir şeyi gördüğünde **hata vermek**; asıl ders, bir DSL'in sözdizimi hatasını sessizce yutmamasının önemi (Ders 18.10).

**3** – `./bv smt 64 'x * y' 'y * x'` çıktısını Z3'e `(set-option :produce-proofs true)` ile ver. Z3 ispatı nasıl buluyor?

**4** – İşaretli bir ortalama `(x + y) / 2`'nin taşmadan nasıl hesaplanacağını Faz 5'ten hatırla ve SMT-LIB ile 64 bitte doğrula (`bvsdiv` kullan; C'nin bölmesi sıfıra doğru yuvarlar).

<details>
<summary>Cevaplar</summary>

**1** – İkisi de doğru: `x - y = x + ~y + 1` 114 değişken, 337 cümlecik, 169 çatışma; `-x = ~(x - 1)` 51 değişken, 148 cümlecik, 43 çatışma. İkisi de toplayıcı içeriyor ama değişken çarpımı içermiyor; bu tür eşitlikler 64 bitte bile bit düzeyinde kolay çözülüyor.

**2** – `(A << K) << M` kuralını doğru hale getir. Ayrıştırıcıya `<` eklemeden, koşulu yalnızca mevcut işlemlerle yazabilir misin? (İpucu: `(K + M) >> 6`.) Düzeltilmiş kuralı `bv kurallar` ile ispatla.

**3** – `./bv smt 64 'x * y' 'y * x'` çıktısını Z3'e `(set-option :produce-proofs true)` ile ver. Z3 ispatı nasıl buluyor?

**4** – Faz 5'in taşmasız ortalaması `t = (x & y) + ((x ^ y) >> 1)` (aritmetik kaydırma, `bvashr`) eksi sonsuza doğru yuvarlıyor; C'nin `(x + y) / 2`'si sıfıra doğru. Doğru değeri 65 bitte tanımlayıp karşılaştıralım:

```lisp
(declare-const x (_ BitVec 64))
(declare-const y (_ BitVec 64))
(define-fun dogru () (_ BitVec 64) ((_ extract 63 0) (bvsdiv (bvadd ((_ sign_extend 1) x) ((_ sign_extend 1) y)) (_ bv2 65))))
(define-fun t () (_ BitVec 64) (bvadd (bvand x y) (bvashr (bvxor x y) (_ bv1 64))))
(define-fun aday () (_ BitVec 64) (bvadd t (bvand (bvlshr t (_ bv63 64)) (bvand (bvxor x y) (_ bv1 64)))))
(push)
(assert (not (= dogru t)))
(check-sat)
(get-value (x y dogru t))
(pop)
(assert (not (= dogru aday)))
(check-sat)
```

```text
sat
((x #x3e1810142d872028)
 (y #xc1e7efebd278dfd7)
 (dogru #x0000000000000000)
 (t #xffffffffffffffff))
unsat
```

İlk sorgu bir karşı örnek veriyor: `x + y = −1` (negatif ve tek), `t = −1`, C'nin cevabı 0. Düzeltilmiş aday (`t` negatifse ve `x + y` tekse 1 ekle) `unsat`: 64 bitin tamamında doğru. İki sorgu 0,33 saniye.

</details>

---

## Kaynaklar

- Daniel Kroening ve Ofer Strichman, *Decision Procedures: An Algorithmic Point of View*, 2. baskı, Springer, 2016, Bölüm 3 (DPLL(T)), 4 (EUF), 6 (bit-vektörler).
- Leonardo de Moura ve Nikolaj Bjørner, "Z3: An Efficient SMT Solver", *TACAS* 2008.
- Robert Nieuwenhuis, Albert Oliveras ve Cesare Tinelli, "Solving SAT and SAT Modulo Theories: From an Abstract Davis–Putnam–Logemann–Loveland Procedure to DPLL(T)", *Journal of the ACM* 53(6), 2006.
- G. S. Tseitin, "On the Complexity of Derivation in Propositional Calculus", 1968 (İngilizce çevirisi *Automation of Reasoning 2*, Springer, 1983).
- Clark Barrett, Pascal Fontaine ve Cesare Tinelli, *The SMT-LIB Standard: Version 2.6*, 2017.
- Joshua Bloch, "Extra, Extra – Read All About It: Nearly All Binary Searches and Mergesorts are Broken", Google Research Blog, 2006.
- Nuno P. Lopes ve diğerleri, "Provably Correct Peephole Optimizations with Alive", *PLDI* 2015.

**Sıradaki ders:** Süper optimizasyon. Verilen bir fonksiyonu hesaplayan en kısa komut dizisini aramak: Massalin'in kaba kuvvet araması, rastgele sınama ile eleme ve SMT ile doğrulama; STOKE ve Souper.

---

## Ek: bv'nin tam kaynağı

<details>
<summary>bv.c</summary>

```c
/* bv.c: bit-vektor esitliklerini ispatlar (Ders 19.8).
   bv sat W 'sol' 'sag'      : W bitlik devreye cevir (bit-blasting, Tseitin), Ders 19.7'nin sat'i ile coz
   bv smt W 'sol' 'sag'      : ayni sorunun SMT-LIB 2 hali
   bv kurallar dosya         : Ders 19.4 kural dosyasindaki her kurali 64 bitte Z3 ile denetle
   ifade: degiskenler, sabitler, + - * / % & | ^ ~ << >> (isaretsiz, C anlami; tasma 2^W modunda) */
#include <ctype.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ---- ifade agaci ---- */
enum { DEG, SAB, TOPLA, CIKAR, CARP, BOL, MOD, VE, VEYA, XOR, SOLA, SAGA, DEGIL, EKSI, FONK };
typedef struct { int op, a, b; uint64_t d; char ad[16]; } Dugum;
static Dugum N[1 << 14];
static int nd;
static int dugum(int op, int a, int b, uint64_t d, const char *ad) {
    N[nd] = (Dugum){op, a, b, d, ""};
    if (ad) snprintf(N[nd].ad, sizeof N[nd].ad, "%s", ad);
    return nd++;
}
static const char *p;
static void bos(void) { while (isspace((unsigned char)*p)) p++; }
static int ifade(void);
static int birincil(void) {
    bos();
    if (*p == '(') { p++; int e = ifade(); bos(); p++; return e; }
    if (*p == '~') { p++; return dugum(DEGIL, birincil(), -1, 0, NULL); }
    if (*p == '-') { p++; return dugum(EKSI, birincil(), -1, 0, NULL); }
    if (isdigit((unsigned char)*p)) return dugum(SAB, -1, -1, strtoull(p, (char **)&p, 0), NULL);
    char ad[16]; int n = 0;
    while ((isalnum((unsigned char)*p) || *p == '_') && n < 15) ad[n++] = *p++;
    ad[n] = 0; bos();
    if (*p == '(') { p++; int a = ifade(); bos(); p++; return dugum(FONK, a, -1, 0, ad); }
    return dugum(DEG, -1, -1, 0, ad);
}
static int carpimsal(void) { int e = birincil(); for (;;) { bos(); int op = *p == '*' ? CARP : *p == '/' ? BOL : *p == '%' ? MOD : -1; if (op < 0) return e; p++; e = dugum(op, e, birincil(), 0, NULL); } }
static int toplamsal(void) { int e = carpimsal(); for (;;) { bos(); int op = *p == '+' ? TOPLA : *p == '-' && p[1] != '>' ? CIKAR : -1; if (op < 0) return e; p++; e = dugum(op, e, carpimsal(), 0, NULL); } }
static int kaydirma(void) { int e = toplamsal(); for (;;) { bos(); int op = !strncmp(p, "<<", 2) ? SOLA : !strncmp(p, ">>", 2) ? SAGA : -1; if (op < 0) return e; p += 2; e = dugum(op, e, toplamsal(), 0, NULL); } }
static int ve(void) { int e = kaydirma(); for (;;) { bos(); if (*p != '&') return e; p++; e = dugum(VE, e, kaydirma(), 0, NULL); } }
static int xor(void) { int e = ve(); for (;;) { bos(); if (*p != '^') return e; p++; e = dugum(XOR, e, ve(), 0, NULL); } }
static int ifade(void) { int e = xor(); for (;;) { bos(); if (*p != '|') return e; p++; e = dugum(VEYA, e, xor(), 0, NULL); } }

/* ---- bit-blasting: her deger W tane literal; Tseitin ile CNF ---- */
static int W, nv = 1;                                    /* degisken 1: sabit DOGRU */
#define D 1
#define Y (-1)
static FILE *cnf; static long ncum;
static void cum(int a, int b, int c) { if (c) fprintf(cnf, "%d %d %d 0\n", a, b, c); else if (b) fprintf(cnf, "%d %d 0\n", a, b); else fprintf(cnf, "%d 0\n", a); ncum++; }
static int yeni(void) { return ++nv; }
static int VEk(int a, int b) {                           /* c <-> a & b, sabitler katlanir */
    if (a == Y || b == Y || a == -b) return Y;
    if (a == D) return b;
    if (b == D || a == b) return a;
    int c = yeni(); cum(-c, a, 0); cum(-c, b, 0); cum(c, -a, -b); return c;
}
static int VEYAk(int a, int b) { return -VEk(-a, -b); }
static int XORk(int a, int b) {
    if (a == Y) return b;
    if (b == Y) return a;
    if (a == D) return -b;
    if (b == D) return -a;
    if (a == b) return Y;
    if (a == -b) return D;
    int c = yeni(); cum(-c, a, b); cum(-c, -a, -b); cum(c, -a, b); cum(c, a, -b); return c;
}
static int SECk(int s, int a, int b) { return VEYAk(VEk(s, a), VEk(-s, b)); }   /* s ? a : b */
static void topla_k(const int *a, const int *b, int elde, int *s) {           /* dalgali elde toplayici */
    for (int i = 0; i < W; i++) {
        int t = XORk(a[i], b[i]);
        s[i] = XORk(t, elde);
        elde = VEYAk(VEk(a[i], b[i]), VEk(elde, t));
    }
}
typedef struct { int b[64]; } Vek;
typedef struct { char ad[16]; Vek v; } Degisken;
static Degisken dg[32]; static int ndg;
static Vek blast(int e) {
    Dugum *d = &N[e]; Vek r, a, b;
    switch (d->op) {
    case DEG:
        for (int i = 0; i < ndg; i++) if (!strcmp(dg[i].ad, d->ad)) return dg[i].v;
        snprintf(dg[ndg].ad, sizeof dg[ndg].ad, "%s", d->ad);
        for (int i = 0; i < W; i++) dg[ndg].v.b[i] = yeni();
        return dg[ndg++].v;
    case SAB: for (int i = 0; i < W; i++) r.b[i] = d->d >> i & 1 ? D : Y; return r;
    case DEGIL: a = blast(d->a); for (int i = 0; i < W; i++) r.b[i] = -a.b[i]; return r;
    case EKSI: a = blast(d->a); for (int i = 0; i < W; i++) { a.b[i] = -a.b[i]; b.b[i] = Y; } topla_k(a.b, b.b, D, r.b); return r;
    }
    a = blast(d->a); b = blast(d->b);
    switch (d->op) {
    case VE: for (int i = 0; i < W; i++) r.b[i] = VEk(a.b[i], b.b[i]); return r;
    case VEYA: for (int i = 0; i < W; i++) r.b[i] = VEYAk(a.b[i], b.b[i]); return r;
    case XOR: for (int i = 0; i < W; i++) r.b[i] = XORk(a.b[i], b.b[i]); return r;
    case TOPLA: topla_k(a.b, b.b, Y, r.b); return r;
    case CIKAR: for (int i = 0; i < W; i++) b.b[i] = -b.b[i]; topla_k(a.b, b.b, D, r.b); return r;   /* a + ~b + 1 */
    case CARP:                                                                                         /* kaydir-topla dizisi */
        for (int i = 0; i < W; i++) r.b[i] = Y;
        for (int j = 0; j < W; j++) {
            int k[64], t[64];
            for (int i = 0; i < W; i++) k[i] = i < j ? Y : VEk(a.b[i - j], b.b[j]);
            topla_k(r.b, k, Y, t);
            memcpy(r.b, t, sizeof t);
        }
        return r;
    case SOLA: case SAGA: {                                                                            /* namlu kaydirici */
        r = a;
        for (int k = 0; (1 << k) < W; k++) {
            Vek t;
            for (int i = 0; i < W; i++) {
                int j = d->op == SOLA ? i - (1 << k) : i + (1 << k);
                t.b[i] = SECk(b.b[k], j >= 0 && j < W ? r.b[j] : Y, r.b[i]);
            }
            r = t;
        }
        int buyuk = Y;                                       /* kaydirma miktari >= W ise sonuc 0 */
        for (int k = 0; k < W; k++) if ((1 << k) >= W) buyuk = VEYAk(buyuk, b.b[k]);
        for (int i = 0; i < W; i++) r.b[i] = VEk(r.b[i], -buyuk);
        return r;
    }
    }
    fprintf(stderr, "bit-blasting: desteklenmeyen islem\n"); exit(2);
}

/* ---- SMT-LIB 2 ---- */
static const char *smt_op[] = {"", "", "bvadd", "bvsub", "bvmul", "bvudiv", "bvurem", "bvand", "bvor", "bvxor", "bvshl", "bvlshr", "bvnot", "bvneg"};
static char ekstra[4096];                                /* log2, us2 icin taze degiskenler ve kosullari */
static int ntaze;
static void smt(int e, FILE *o) {
    Dugum *d = &N[e];
    if (d->op == DEG) { fprintf(o, "%s", d->ad); return; }
    if (d->op == SAB) { fprintf(o, "(_ bv%llu %d)", (unsigned long long)d->d, W); return; }
    if (d->op == FONK) {                                 /* log2(e): e = 1 << L olan taze L; us2(e): e 2'nin kuvveti mi */
        char *b; size_t n; FILE *m = open_memstream(&b, &n);
        int ilk = !strcmp(d->ad, "us2a") || !strcmp(d->ad, "us2e");
        fprintf(m, "%s", ilk ? (!strcmp(d->ad, "us2a") ? "(bvsub " : "(bvadd ") : "");
        smt(d->a, m);
        if (ilk) fprintf(m, " (_ bv1 %d))", W);
        fclose(m);
        int L = ntaze++;
        snprintf(ekstra + strlen(ekstra), sizeof ekstra - strlen(ekstra),
                 "(declare-const L%d (_ BitVec %d))\n(assert (bvult L%d (_ bv%d %d)))\n", L, W, L, W, W);
        if (!strcmp(d->ad, "log2")) {
            snprintf(ekstra + strlen(ekstra), sizeof ekstra - strlen(ekstra), "(assert (= %s (bvshl (_ bv1 %d) L%d)))\n", b, W, L);
            fprintf(o, "L%d", L);
        } else fprintf(o, "(ite (= %s (bvshl (_ bv1 %d) L%d)) (_ bv1 %d) (_ bv0 %d))", b, W, L, W, W);
        free(b);
        return;
    }
    fprintf(o, "(%s ", smt_op[d->op]); smt(d->a, o);
    if (d->b >= 0) { fprintf(o, " "); smt(d->b, o); }
    fprintf(o, ")");
}
static void degiskenler(int e, FILE *o, char seen[][16], int *ns) {
    if (e < 0) return;
    if (N[e].op == DEG) {
        for (int i = 0; i < *ns; i++) if (!strcmp(seen[i], N[e].ad)) return;
        strcpy(seen[(*ns)++], N[e].ad);
        fprintf(o, "(declare-const %s (_ BitVec %d))\n", N[e].ad, W);
        return;
    }
    degiskenler(N[e].a, o, seen, ns); degiskenler(N[e].b, o, seen, ns);
}
static void smt_sorgu(int sol, int sag, int kosul, FILE *o) {
    char seen[32][16]; int ns = 0; char *g; size_t gn;
    ekstra[0] = 0; ntaze = 0;
    degiskenler(sol, o, seen, &ns); degiskenler(sag, o, seen, &ns); degiskenler(kosul, o, seen, &ns);
    FILE *m = open_memstream(&g, &gn);
    if (kosul >= 0) { fprintf(m, "(assert (not (= "); smt(kosul, m); fprintf(m, " (_ bv0 %d))))\n", W); }
    fprintf(m, "(assert (not (= "); smt(sol, m); fprintf(m, " "); smt(sag, m); fprintf(m, ")))\n");
    fclose(m);
    fprintf(o, "%s%s(check-sat)\n(get-model)\n", ekstra, g);
    free(g);
}

int main(int argc, char **argv) {
    if (argc == 5 && (!strcmp(argv[1], "sat") || !strcmp(argv[1], "smt"))) {
        W = atoi(argv[2]);
        p = argv[3]; int sol = ifade();
        p = argv[4]; int sag = ifade();
        if (!strcmp(argv[1], "smt")) { smt_sorgu(sol, sag, -1, stdout); return 0; }
        char *govde; size_t gn; cnf = open_memstream(&govde, &gn);
        cum(D, 0, 0);
        Vek a = blast(sol), b = blast(sag);
        int fark[64], nf = 0;                            /* gonye (miter): en az bir bit farkli olmali */
        for (int i = 0; i < W; i++) { int x = XORk(a.b[i], b.b[i]); if (x != Y) fark[nf++] = x; }
        if (nf == 0) { printf("devre duzeyinde ayni: esit\n"); return 0; }
        for (int i = 0; i < nf; i++) fprintf(cnf, "%d ", fark[i]);
        fprintf(cnf, "0\n"); ncum++;
        fclose(cnf);
        FILE *f = fopen("bv.cnf", "w");
        fprintf(f, "p cnf %d %ld\n%s", nv, ncum, govde); fclose(f);
        FILE *c = popen("MODEL=1 ../07/sat bv.cnf", "r");
        char satir[1 << 16]; static signed char model[1 << 22];
        int sonuc = -1;
        while (fgets(satir, sizeof satir, c)) {
            if (!strncmp(satir, "s ", 2)) sonuc = !strncmp(satir, "s SAT", 5);
            else if (satir[0] == 'c') printf("  %s", satir + 2);
            else if (satir[0] == 'v') { char *q = satir + 1; for (;;) { long l = strtol(q, &q, 10); if (!l) break; model[labs(l)] = l > 0; } }
        }
        pclose(c);
        if (!sonuc) { printf("esit: %d bitte karsi ornek yok (UNSAT)\n", W); return 0; }
        printf("FARKLI, karsi ornek:");
        for (int i = 0; i < ndg; i++) {
            uint64_t v = 0;
            for (int k = 0; k < W; k++) { int l = dg[i].v.b[k]; int bit = l == D ? 1 : l == Y ? 0 : l > 0 ? model[l] : !model[-l]; v |= (uint64_t)bit << k; }
            printf(" %s = %llu", dg[i].ad, (unsigned long long)v);
        }
        printf("\n");
        return 1;
    }
    if (argc == 3 && !strcmp(argv[1], "kurallar")) {
        W = 64;
        FILE *f = fopen(argv[2], "r");
        if (!f) { perror(argv[2]); return 2; }
        char satir[256]; int n = 0, kotu = 0;
        while (fgets(satir, sizeof satir, f)) {
            char *ok = strstr(satir, "->");
            if (satir[0] == '#' || !ok) continue;
            satir[strcspn(satir, "\n")] = 0;
            char metin[256]; snprintf(metin, sizeof metin, "%s", satir);
            char *soru = strchr(ok, '?');
            *ok = 0; if (soru) *soru = 0;
            nd = 0;
            p = satir; int sol = ifade();
            p = ok + 2; int sag = ifade();
            int kosul = -1;
            if (soru) { p = soru + 1; kosul = ifade(); }
            FILE *o = fopen("kural.smt2", "w");
            smt_sorgu(sol, sag, kosul, o); fclose(o);
            FILE *z = popen("z3 -T:20 kural.smt2", "r");
            char cevap[4096] = "", s2[512];
            if (fgets(cevap, sizeof cevap, z)) cevap[strcspn(cevap, "\n")] = 0;
            char model[4096] = "";
            while (fgets(s2, sizeof s2, z)) {                /* modeldeki desen degiskenlerini topla */
                char ad[32]; unsigned long long v;
                if (sscanf(s2, " (define-fun %31s () (_ BitVec 64)", ad) == 1 && fgets(s2, sizeof s2, z) && sscanf(s2, " #x%llx", &v) == 1 && ad[0] != 'L')
                    snprintf(model + strlen(model), sizeof model - strlen(model), " %s=%llu", ad, v);
            }
            pclose(z);
            n++;
            int dogru = !strcmp(cevap, "unsat");
            kotu += !dogru;
            printf("  %-8s %s%s%s\n", dogru ? "dogru" : !strcmp(cevap, "sat") ? "YANLIS" : cevap, metin, dogru ? "" : "\n           karsi ornek:", dogru ? "" : model);
        }
        printf("%d kural, %d dogru, %d yanlis ya da bilinmiyor\n", n, n - kotu, kotu);
        return 0;
    }
    fprintf(stderr, "kullanim: bv sat|smt W 'sol' 'sag' | bv kurallar dosya\n");
    return 2;
}
```

</details>

