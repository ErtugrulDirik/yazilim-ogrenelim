---
title: "20.12 Kod üretici üreticisi: BURG"
description: "Ders 19.4'te elle yazdığımız ağaç örten dinamik programlamayı bir makine tanımından üretmek: desen, maliyet, koşul ve şablon satırlarından oluşan 28 satırlık bir AArch64 tanımı; 174 satırlık iburg tarzı bir üreteç ve ürettiği etiketleyici (aşağıdan yukarı en ucuz örtü), indirgeyici (yukarıdan aşağı assembly) ve en büyük lokma karşılaştırıcısı; 16 ifadede dinamik programlamanın 51, en büyük lokmanın 55 maliyetli örtüsü; üretilen assembly'nin bu makinede derlenip 16 ifade × 10⁶ rastgele girdide C karşılığıyla hatasız sınanması; Clang'la karşılaştırıp iki satır ekleyerek 33 komutu 31'e indirmek ve kalan farkın cebirden gelmesi."
---

Ders 19.4'te komut seçimini bir ağaç örtme problemi olarak yazdık: her makine komutu, ara temsil ağacının bir **parçasını** (bir deseni) hesaplıyor; en ucuz örtüyü dinamik programlamayla bulduk. O derste her desen, C'de elle yazılmış bir `case` idi: `R_MADD: if (d->op == TOPLA && N[B].op == CARP) c = 3 + sec(A) + sec(N[B].a) + sec(N[B].b)`. Yeni bir komut eklemek, eşleştirme kodunu, maliyet hesabını ve yazdırma kodunu üç ayrı yerde değiştirmek demekti. Bu ders o kodu bir **makine tanımından** üretiyor: Fraser, Hanson ve Proebsting'in 1992'deki **iburg**'ünün küçük bir hali. Seviye tablosunda bir derleyicinin arka ucunu üreten program: seviye 2.

---

## 1. Makine tanımı

```text
# aarch64.burg: AArch64 tamsayi komutlarinin bir alt kumesi (Ders 19.4'teki ortulerin cogu)
%isle YAPRAK SAB ADD SUB MUL AND ORR EOR NOT NEG LSL LSR
reg:   YAPRAK                      0  ""
reg:   SAB                         1  ? k >= 0 && k < 65536 "mov %r, #%0"
reg:   SAB                         2  ? k >= 0 && k < 4294967296L "mov %r, #%H00\n\tmovk %r, #%H01, lsl #16"
reg:   ADD(reg, reg)               1  "add %r, %0, %1"
reg:   ADD(reg, SAB)               1  ? k >= 0 && k < 4096 "add %r, %0, #%1"
reg:   ADD(reg, LSL(reg, SAB))     1  ? k > 0 && k < 64 "add %r, %0, %1, lsl #%2"
reg:   SUB(reg, reg)               1  "sub %r, %0, %1"
reg:   SUB(reg, SAB)               1  ? k >= 0 && k < 4096 "sub %r, %0, #%1"
reg:   SUB(reg, LSL(reg, SAB))     1  ? k > 0 && k < 64 "sub %r, %0, %1, lsl #%2"
reg:   MUL(reg, reg)               3  "mul %r, %0, %1"
reg:   MUL(reg, SAB)               1  ? us2(k) "lsl %r, %0, #%L1"
reg:   ADD(reg, MUL(reg, reg))     3  "madd %r, %1, %2, %0"
reg:   ADD(MUL(reg, reg), reg)     3  "madd %r, %0, %1, %2"
reg:   SUB(reg, MUL(reg, reg))     3  "msub %r, %1, %2, %0"
reg:   AND(reg, reg)               1  "and %r, %0, %1"
reg:   AND(reg, NOT(reg))          1  "bic %r, %0, %1"
reg:   ORR(reg, reg)               1  "orr %r, %0, %1"
reg:   ORR(reg, NOT(reg))          1  "orn %r, %0, %1"
reg:   EOR(reg, reg)               1  "eor %r, %0, %1"
reg:   EOR(reg, NOT(reg))          1  "eon %r, %0, %1"
reg:   NOT(reg)                    1  "mvn %r, %0"
reg:   NEG(reg)                    1  "neg %r, %0"
reg:   LSL(reg, SAB)               1  ? k > 0 && k < 64 "lsl %r, %0, #%1"
reg:   LSR(reg, SAB)               1  ? k > 0 && k < 64 "lsr %r, %0, #%1"
reg:   LSL(reg, reg)               1  "lsl %r, %0, %1"
reg:   LSR(reg, reg)               1  "lsr %r, %0, %1"
```

Her satır bir **örtü** (tile): sol tarafta ürettiği şey (`reg`, bir yazmaçtaki değer), sonra kapladığı ağaç **deseni**, maliyeti, isteğe bağlı bir **koşul** (`?` ile; desendeki sabit `k` üzerinde bir C ifadesi) ve assembly **şablonu**. Şablonda `%r` sonucun yazmacı, `%0`, `%1`, ... desenin yapraklarındaki değerler (yazmaçlar ya da sabitler) soldan sağa; `%L1` 1. yaprağın log₂'si, `%H00` 0. yaprağın 0. on altı bitlik parçası. `YAPRAK` bir girdi (fonksiyonun `x0`–`x3` argümanları), `SAB` bir sabit.

Ders 19.4'teki tablonun neredeyse tamamı burada, ama artık **veri**: `madd`'i eklemek, `reg: ADD(reg, MUL(reg, reg)) 3 "madd %r, %1, %2, %0"` satırını yazmak. Değişmeli işlemin iki biçimi (`a + b·c` ve `b·c + a`) iki ayrı satır; Ders 19.4'teki kanonik sıralamanın yerini tutuyor.

## 2. Üretilen etiketleyici

`burg`, her desen için ağacı **aşağıdan yukarı** gezerken bir düğümde o desenin uyup uymadığını ve maliyetini hesaplayan bir `if` üretiyor. Ders 19.4'teki dinamik programlama: bir düğümün `reg` maliyeti, uyan her desen için "desenin maliyeti + yapraklarındaki alt ağaçların `reg` maliyeti"nin en küçüğü. `madd` deseni için üretilen kod:

```c
    if (n->op == O_ADD && n->c[0]->m[0] < SONSUZ && n->c[1]->op == O_MUL && n->c[1]->c[0]->m[0] < SONSUZ && n->c[1]->c[1]->m[0] < SONSUZ) {
        c = 3 + n->c[0]->m[0] + n->c[1]->c[0]->m[0] + n->c[1]->c[1]->m[0];
        if (c < n->m[H_reg]) { n->m[H_reg] = c; n->kural[H_reg] = 11; }
    }
```

Desen `ADD(reg, MUL(reg, reg))`, doğrudan iç içe `->c[i]` erişimlerine ve `op` karşılaştırmalarına **derlendi**. Ders 18.12'de düzenli ifadeyi bir C fonksiyonuna derlemiştik; burada ağaç desenlerini derliyoruz. Koşullu desenler bir GNU deyim ifadesiyle sabiti `k`'ye bağlıyor: `({ long k = n->c[1]->k; (void)k; us2(k); })`.

Her düğümde her hedef için en ucuz kural `kural[]`'da saklanıyor. Etiketleme bittiğinde, **yukarıdan aşağı** bir indirgeme seçilen kuralları izleyip şablonları dolduruyor:

```c
    case 11:   /* reg: madd %r, %1, %2, %0 */
        y[0] = n->c[0]; yh[0] = 0; indirge(y[0], 0);
        y[1] = n->c[1]->c[0]; yh[1] = 0; indirge(y[1], 0);
        y[2] = n->c[1]->c[1]; yh[2] = 0; indirge(y[2], 0);
        n->yazmac = sonraki_yazmac++; if (n->yazmac > 17) { fprintf(stderr, "yazmac kalmadi\n"); exit(1); }
        sablon("madd %r, %1, %2, %0", n->yazmac, y, yh, 3);
        break;
```

Yazmaç ataması bilerek ilkel: her sonuç `x9`'dan başlayarak yeni bir yazmaç alıyor (Ders 16'daki gerçek yazmaç atayıcısı ayrı bir aşama). Üretilen dosyanın tamamı 394 satır; `burg.c` 174 satır.

İki işin ayrılması (etiketleme ve indirgeme) Aho, Ganapathi ve Tjiang'ın (1989) **twig** sisteminden geliyor. Bu ders, dinamik programlamayı **derleme sırasında** (her ağaç için) yapan iburg yolunu izledi. Fraser, Henry ve Proebsting'in **BURG**'ü (1992) bir adım daha ileri gidiyor: olası bütün maliyet durumlarını **üretim sırasında** sonlu bir otomata çeviriyor (BURS kuramı, Pelegrí-Llopart ve Graham 1988); etiketleme her düğümde tek bir tablo okumasına iniyor. Ders 20.5'teki çevrimiçi/çevrimdışı ayrımının bir başka yüzü: kararı ağacı gördükten sonra mı, önceden mi veriyorsun?

## 3. En ucuz örtü ve en büyük lokma

Dinamik programlamanın getirisini görmek için üreteç bir de karşılaştırma kodu yazıyor: kökten başlayıp her düğümde **en büyük** uyan deseni seçen açgözlü seçici (maximal munch). 16 ifadede (`a`–`d` girdi yazmaçları):

```text
$ ./burg aarch64.burg > secici.c && cc -o dene dene.c && ./dene "(ADD a (MUL b c))" ...
```

| # | ifade | en ucuz örtü | en büyük lokma | komut |
| --- | --- | --- | --- | --- |
| 1 | `(ADD a (MUL b c))` | 3 | 3 | 1 |
| 2 | `(ADD a (LSL b 3))` | 1 | 1 | 1 |
| 3 | `(SUB a (MUL b c))` | 3 | 3 | 1 |
| 4 | `(ADD (MUL a b) (MUL c d))` | 6 | 6 | 2 |
| 5 | `(ADD a 5)` | 1 | 1 | 1 |
| 6 | `(ADD a 70000)` | 3 | 3 | 3 |
| 7 | `(AND a (NOT b))` | 1 | 1 | 1 |
| 8 | `(ADD a (MUL b 8))` | 2 | 4 | 2 |
| 9 | `(ADD (ADD a (LSL b 2)) (MUL c (SUB d 1)))` | 5 | 5 | 3 |
| 10 | `(SUB (MUL a b) (MUL c d))` | 6 | 6 | 2 |
| 11 | `(EOR a (NOT (ORR b c)))` | 2 | 2 | 2 |
| 12 | `(ADD (LSL a 4) (LSL b 4))` | 2 | 2 | 2 |
| 13 | `(ADD (MUL a 16) (MUL (ADD b 1) c))` | 5 | 5 | 3 |
| 14 | `(NEG (SUB a (MUL b 4)))` | 3 | 5 | 3 |
| 15 | `(ADD a (ADD b (ADD c (ADD d 4095))))` | 4 | 4 | 4 |
| 16 | `(ADD (MUL a 4) (MUL b c))` | 4 | 4 | 2 |

Toplam maliyet 51'e 55. Fark iki satırda ve ikisi de aynı tuzak: `(ADD a (MUL b 8))`'de en büyük lokma kökte en büyük deseni, `madd`'i (iki düğüm) seçiyor; ardından 8'i bir yazmaca yüklemek gerekiyor: `mov` + `madd`, maliyet 4. Dinamik programlama, `MUL(b, 8)`'in `lsl` ile 1 maliyetinde yapılabildiğini görüp daha küçük iki deseni tercih ediyor: `lsl` + `add`, maliyet 2. En büyük lokma, bir desenin büyüklüğünü maliyetiyle karıştırıyor; çoğu zaman yeterli (16'nın 14'ünde aynı), ama en iyiyi garanti etmiyor (Ders 19.4'teki gözlem).

## 4. Sınama

Seçicinin ürettiği assembly'yi bu makinede (Apple M2, AArch64) gerçekten derleyip çalıştıralım. `dene`, her ifade için bir fonksiyon (`_f1` ... `_f16`; girdiler `x0`–`x3`, sonuç `x0`) ve aynı ifadenin C karşılığını (`r1` ... `r16`, `uint64_t` aritmetiği) yazıyor; küçük bir program ikisini 10⁶ rastgele girdiyle karşılaştırıyor (girdilerin dörtte biri küçük sayılar):

```text
$ cat fonk.s
	.globl _f1
	.p2align 2
_f1:
	madd x9, x1, x2, x0
	mov x0, x9
	ret
...
$ cc -O2 -o sina sina.c fonk.s ref.c && ./sina
1000000 girdi x 16 ifade, 0 hata
```

16 milyon karşılaştırmada sıfır hata. Bu, Ders 18.19'daki fark testinin bir arka uca uygulanması: üretecin kendisini değil, **ürettiği** her şablonun anlamını sınıyor. Bir şablon yanlış yazılsaydı (ör. `madd`'in argüman sırası: `madd d, n, m, a` = *a* + *n* · *m*), hangi ifadede olduğu ilk hatada görünürdü.

## 5. Clang'a karşı, ve bir satırın gücü

Aynı 16 ifadeyi Clang `-O2`'ye verelim (her fonksiyondaki komutlar, `ret` hariç):

| # | 1–5 | 6 | 7 | 8 | 9–12 | 13 | 14 | 15–16 | toplam |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `burg` | 1, 1, 1, 2, 1 | 3 | 1 | 2 | 3, 2, 2, 2 | 3 | 3 | 4, 2 | 33 |
| Clang | 1, 1, 1, 2, 1 | 2 | 1 | 1 | 3, 2, 2, 2 | 2 | 2 | 4, 2 | 29 |

Clang dört ifadede daha iyi. İkisi (8 ve 14) bir **örtü eksikliği**: Clang, `b · 8`'i doğrudan kaydırmalı toplamanın içine katlıyor (`add x0, x0, x1, lsl #3`). Bizim tanımımızda bu desen yok; ama eklemek iki satır:

```text
reg:   ADD(reg, MUL(reg, SAB))     1  ? us2(k) "add %r, %0, %1, lsl #%L2"
reg:   SUB(reg, MUL(reg, SAB))     1  ? us2(k) "sub %r, %0, %1, lsl #%L2"
```

```text
$ ./burg aarch64_ek.burg > secici.c && ./dene ...
| 8 | `(ADD a (MUL b 8))` | 1 | 1 | 1 |
| 14 | `(NEG (SUB a (MUL b 4)))` | 2 | 2 | 2 |
$ ./sina
1000000 girdi x 16 ifade, 0 hata
```

33 komut 31'e indi; seçici yeniden üretildi, yeniden sınandı. Elle yazılmış bir seçicide aynı değişiklik eşleştirme, maliyet ve yazdırma kodunda üç yeri değiştirmek ve diğer desenlerle etkileşimini düşünmek demekti. Burada etkileşimi dinamik programlama kendisi çözüyor: yeni desen yalnızca daha ucuz olduğu yerde seçiliyor.

Kalan iki fark bambaşka türden. 6'da (`a + 70000`) Clang `add x8, x0, #17, lsl #12` ve `add x0, x8, #368` yazıyor: 70000 = 17 · 4096 + 368. Bu da bir örtü (12 bit sola kaydırılmış anlık değer), eklenebilir. 13'te ise Clang `(b + 1) · c`'yi `b · c + c`'ye **dağıtıyor** ve `madd x8, x2, x1, x2` ile tek komutta hesaplıyor. Bu bir örtü değil, bir **yeniden yazma**: ağacın şekli değişiyor. Ağaç örtme, ağacı olduğu gibi kaplıyor; ağacın eşdeğer başka biçimlerini aramak Ders 19.4–19.6'nın (kurallar, e-graph) işi. Gerçek derleyicilerde ikisi ardışık: önce cebirsel sadeleştirme (LLVM'de InstCombine), sonra komut seçimi.

## 6. Gerçek dünyada

- **LLVM**: her hedefin `.td` dosyalarındaki desenler (`def : Pat<(add GPR64:$a, (mul GPR64:$b, GPR64:$c)), (MADDXrrr ...)>`) `llvm-tblgen` ile bir **eşleştirici tablosuna** derleniyor; `SelectionDAGISel` bu tabloyu yorumlayan bir sürücü. AArch64 için tablo on binlerce girdi. Ders 20.11'deki "tablo + genel sürücü" kalıbının komut seçimindeki hali.
- **GCC**: `.md` makine tanım dosyaları, `genrecog` gibi üreteçlerle C koduna (`insn-recog.c`) derleniyor; RTL desenlerinin eşleştiricisi bu derstekine benzer biçimde iç içe sınamalar.
- **Cranelift** (Rust'ta yazılmış JIT arka ucu): komut seçimi **ISLE** adlı bir kural dilinde yazılıyor ve Rust koduna derleniyor (Fallin, 2022); Ders 20.14'ün konusu olan "kurallardan eşleştirici üretme"nin bugünkü üretim örneği.
- **lcc** (Fraser ve Hanson'ın ders kitabı derleyicisi): arka uçları iburg tanımlarıyla yazılmış; bu dersin doğrudan atası.

---

## Alıştırmalar

**1** – 12 bit sola kaydırılmış anlık değer örtüsünü ekle (`add %r, %0, #k>>12, lsl #12`). Şablon dilinde neye ihtiyacın var? 70000 gibi iki parçalı bir sabiti iki örtüyle nasıl ifade edersin?

**2** – Yazmaç sayısı sınırını (x9–x17) aşan bir ifade yaz. Sethi–Ullman numaralandırması (Faz 16) kullanılsaydı aynı ifade için kaç yazmaç yeterdi?

**3** – Rastgele ifadeler üreten bir betikle en büyük lokmanın en ucuz örtüden **daha kötü** olduğu ifadeleri ara: `aarch64.burg` ile ve `aarch64_ek.burg` ile. Tanım zenginleşince kayıp artar mı azalır mı?

**4** – BURG'ün üretim zamanında hesapladığı "durumlar", bir düğümdeki **göreli** maliyet vektörleri (her hedef için en ucuzdan farkı). Göreli maliyetler neden sonlu sayıda farklı değer alır, mutlak maliyetler neden almaz?

<details>
<summary>Cevaplar</summary>

**1** – Şablon dilinde sabiti kaydıran bir biçim (örneğin `%S1`: 1. yaprağın 12 bit sağa kaydırılmışı) ve koşul: `? (k & 0xfff) == 0 && k < (1L << 24)`. 70000 gibi iki parçalı bir sabit tek bir `SAB` düğümü olduğu için iki örtüyle kaplanamaz; ya önce ağacı yeniden yazmak gerekir (`a + 70000` → `(a + 69632) + 368`, yine Ders 19.4'teki türden bir kural) ya da üç yapraklı özel bir desen (`ADD(reg, SAB)` için iki `add`'lik bir şablon, koşulu "üst ve alt parçalar ayrı ayrı 12 bite sığıyor").

**2** – Örneğin on girdili, her biri bir öncekine eklenen dengeli bir ağaç: her ara sonuç yeni bir yazmaç aldığı için dokuzu aşar. Sethi–Ullman, her alt ağacın kaç yazmaç gerektirdiğini hesaplayıp önce **daha çok** yazmaç isteyen alt ağacı değerlendirerek dengeli bir ikili ağacı log₂(yaprak) + 1 yazmaçla hesaplar; zincir biçimli bir ağaç (15. ifade gibi) 2 yazmaçla. Yazmaç ataması ve komut seçimi ayrı problemler; bu derste birini tanımdan ürettik, diğerini ihmal ettik.

**3** – Derinliği en fazla 3 olan rastgele ifadelerle denedik (sabitler 1, 2, 4, 8, 16, 5, 100, 5000, 70000; ilk 125 ifade, sonrası 9 yazmaç sınırını aştı). Taban tanımda en büyük lokma 125 ifadenin yalnızca 1'inde kaybetti (`(ORR (NEG (NEG 100)) (ADD (SUB a a) (MUL b 16)))`: 7'ye karşı 9, yine `MUL(b, 16)`'yı `madd`'in içine alıp 16'yı yazmaca yüklemek); toplam maliyet 722'ye 724. Ek tanımda (iki satır daha) hiçbirinde kaybetmedi: 721'e 721. Bu örnekte tanım zenginleşince kayıp **azaldı**, çünkü eklenen desenler en büyük lokmanın seçtiği büyük deseni aynı zamanda en ucuz yaptı. Genel bir yasa değil: yaprakları pahalı büyük desenler eklemek kaybı artırabilir. Ders, kaybın gerçek tanımlarda küçük olduğu ve dinamik programlamanın bedelinin de küçük olduğu: ikisi arasındaki seçimi çoğu derleyici en iyisini garanti eden tarafta yapıyor.

**4** – Mutlak maliyetler ağacın boyuyla sınırsız büyüyor. Ama bir düğümde bir hedefin en ucuz maliyetinden **farkı**, tanımdaki en pahalı zincirin maliyetiyle sınırlı: bir hedef, başka bir hedeften bir zincir kuralıyla en fazla sabit bir maliyetle elde edilebiliyor. Sınırlı aralıkta tamsayı vektörlerinin sayısı sonlu; BURG bu vektörleri durumlar olarak numaralandırıp her (işlem, çocuk durumları) için sonuç durumunu önceden hesaplıyor. Bazı tanımlarda (maliyetleri kurala göre çok değişen ve döngülü zincirler içerenler) durum sayısı çok büyüyebiliyor; iburg'ün dinamik yolu bu yüzden hâlâ yaygın.

</details>

---

## Kaynaklar

- Christopher W. Fraser, David R. Hanson ve Todd A. Proebsting, "Engineering a Simple, Efficient Code-Generator Generator", *ACM Letters on Programming Languages and Systems* 1(3), 1992 (iburg).
- Christopher W. Fraser, Robert R. Henry ve Todd A. Proebsting, "BURG—Fast Optimal Instruction Selection and Tree Parsing", *SIGPLAN Notices* 27(4), 1992.
- Alfred V. Aho, Mahadevan Ganapathi ve Steven W. K. Tjiang, "Code Generation Using Tree Matching and Dynamic Programming", *ACM TOPLAS* 11(4), 1989.
- Eduardo Pelegrí-Llopart ve Susan L. Graham, "Optimal Code Generation for Expression Trees: An Application of BURS Theory", *POPL* 1988.
- R. Steven Glanville ve Susan L. Graham, "A New Method for Compiler Code Generation", *POPL* 1978.
- Christopher W. Fraser ve David R. Hanson, *A Retargetable C Compiler: Design and Implementation*, Addison-Wesley, 1995.

**Sıradaki ders:** Makine tanım dilleri. Bir komut kümesini bir kez, bildirimsel olarak tanımlayıp ondan assembler, disassembler ve emülatör üretmek; Faz 7'deki RISC-V emülatörüyle karşılaştırma.

---

## Ek: burg.c'nin tam kaynağı

<details>
<summary>burg.c</summary>

```c
/* burg.c: agac deseni ve maliyetlerinden komut secici ureten arac (Ders 20.12), iburg tarzi.
   burg makine.burg > secici.c
   Girdi satirlari:
     %isle AD ...                        islemler (ilk harf buyuk); SAB ve YAPRAK yaprak islemlerdir
     hedef: desen  maliyet  [? kosul]  "sablon"
   Desen: ISLEM(alt, alt) | ISLEM | hedefsembol. Kosul: sabit k uzerinde bir C ifadesi.
   Sablon: %r sonucun yazmaci, %0 %1 ... desenin yapraklarindaki hedeflerin yazmaci ya da sabiti.
   Uretilen: etiketle() (asagidan yukari dinamik programlama, zincir kurallariyla),
             indirge() (en ucuz ortuyu yukaridan asagi secip assembly yazar),
             ac_gozlu() (karsilastirma icin: en buyuk lokma). */
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct Desen { int islem; int hedef; struct Desen *c[2]; int n; } Desen;   /* islem >= 0 ya da hedef >= 0 */
typedef struct { int hedef; Desen *d; int maliyet; char kosul[128], sablon[128]; int yaprak_say, boy; } Kural;
static char islem_ad[64][16]; static int nislem;
static char hedef_ad[32][16]; static int nhedef;
static Kural R[256]; static int nR;

static int islem_bul(const char *a) { for (int i = 0; i < nislem; i++) if (!strcmp(islem_ad[i], a)) return i; return -1; }
static int hedef_bul(const char *a) {
    for (int i = 0; i < nhedef; i++) if (!strcmp(hedef_ad[i], a)) return i;
    snprintf(hedef_ad[nhedef], 16, "%s", a); return nhedef++;
}
static const char *g;
static void bos(void) { while (*g == ' ' || *g == '\t') g++; }
static Desen *desen_oku(void) {
    bos();
    char a[16]; int n = 0; while (isalnum((unsigned char)*g) || *g == '_') a[n++] = *g++; a[n] = 0;
    Desen *d = calloc(1, sizeof *d); d->islem = d->hedef = -1;
    if (isupper((unsigned char)a[0])) {
        d->islem = islem_bul(a);
        if (d->islem < 0) { fprintf(stderr, "bilinmeyen islem %s\n", a); exit(1); }
        bos();
        if (*g == '(') { g++; d->c[d->n++] = desen_oku(); bos(); if (*g == ',') { g++; d->c[d->n++] = desen_oku(); bos(); } g++; }
    } else d->hedef = hedef_bul(a);
    return d;
}
static int yaprak_say(Desen *d) { if (d->hedef >= 0) return 1; int n = 0; for (int i = 0; i < d->n; i++) n += yaprak_say(d->c[i]); return n + (d->n == 0); }
static int boy(Desen *d) { if (d->hedef >= 0) return 0; int n = 1; for (int i = 0; i < d->n; i++) n += boy(d->c[i]); return n; }
static void oku(const char *yol) {
    FILE *f = fopen(yol, "r"); if (!f) { perror(yol); exit(1); }
    char s[512];
    while (fgets(s, sizeof s, f)) {
        char *p = s; while (isspace((unsigned char)*p)) p++;
        if (!*p || *p == '#') continue;
        if (!strncmp(p, "%isle", 5)) { for (char *t = strtok(p + 5, " \t\n"); t; t = strtok(NULL, " \t\n")) snprintf(islem_ad[nislem++], 16, "%s", t); continue; }
        Kural *k = &R[nR++];
        char *iki = strchr(p, ':'); *iki = 0;
        char h[16]; sscanf(p, "%15s", h); k->hedef = hedef_bul(h);
        g = iki + 1; k->d = desen_oku();
        k->maliyet = (int)strtol(g, (char **)&g, 10);
        bos();
        if (*g == '?') { g++; const char *q = strchr(g, '"'); snprintf(k->kosul, sizeof k->kosul, "%.*s", (int)(q - g), g); g = q; }
        const char *q1 = strchr(g, '"'), *q2 = strrchr(g, '"');
        snprintf(k->sablon, sizeof k->sablon, "%.*s", (int)(q2 - q1 - 1), q1 + 1);
        k->yaprak_say = yaprak_say(k->d); k->boy = boy(k->d);
    }
    fclose(f);
}

/* ---------------- uretim ---------------- */
/* desenin dugum n'ye uyup uymadigini ve maliyetini hesaplayan C ifadesi; yapraklarin yolunu topla */
static char yol[16][64]; static int nyol, yhedef[16];
static void eslesme(FILE *o, Desen *d, const char *n, int *ilk) {
    if (d->hedef >= 0) {                              /* hedef yaprak: o alt agac bu hedefe indirgenebilmeli */
        fprintf(o, "%s%s->m[%d] < SONSUZ", *ilk ? "" : " && ", n, d->hedef); *ilk = 0;
        snprintf(yol[nyol], 64, "%s", n); yhedef[nyol++] = d->hedef; return;
    }
    fprintf(o, "%s%s->op == O_%s", *ilk ? "" : " && ", n, islem_ad[d->islem]); *ilk = 0;
    if (d->n == 0) { snprintf(yol[nyol], 64, "%s", n); yhedef[nyol++] = -1; }   /* islem yapragi (SAB, YAPRAK) */
    for (int i = 0; i < d->n; i++) { char c[64]; snprintf(c, 64, "%s->c[%d]", n, i); eslesme(o, d->c[i], c, ilk); }
}
static void yollar(Kural *k) { nyol = 0; char tmp[4096]; FILE *o = fmemopen(tmp, sizeof tmp, "w"); int ilk = 1; eslesme(o, k->d, "n", &ilk); fclose(o); }
static void kosul_yaz(FILE *o, Kural *k) {          /* kosuldaki k, desendeki (tek) SAB yapraginin sabiti */
    if (!k->kosul[0]) return;
    const char *sab = NULL;
    for (int i = 0; i < nyol; i++) if (yhedef[i] < 0) sab = yol[i];
    fprintf(o, " && ({ long k = %s->k; (void)k; %s; })", sab ? sab : "n", k->kosul);
}
static void uret(const char *kaynak) {
    printf("/* burg tarafindan %s dosyasindan uretildi: %d islem, %d hedef, %d kural */\n", kaynak, nislem, nhedef, nR);
    printf("#include <ctype.h>\n#include <stdio.h>\n#include <stdlib.h>\n#define SONSUZ 1000000\n");
    printf("enum {"); for (int i = 0; i < nislem; i++) printf("%s O_%s", i ? "," : "", islem_ad[i]); printf(" };\n");
    printf("enum {"); for (int i = 0; i < nhedef; i++) printf("%s H_%s", i ? "," : "", hedef_ad[i]); printf(", HEDEF_SAYISI };\n");
    printf("static const char *const islem_adi[] = {"); for (int i = 0; i < nislem; i++) printf("%s\"%s\"", i ? ", " : "", islem_ad[i]); printf("};\n");
    printf("typedef struct Agac { int op; long k; struct Agac *c[2]; int m[HEDEF_SAYISI], kural[HEDEF_SAYISI]; int yazmac; } Agac;\n");
    printf("static int us2(long k) { return k > 0 && !(k & (k - 1)); }\n");
    printf("static int log2_(long k) { int l = 0; while ((1L << l) < k) l++; return l; }\n");
    /* etiketle */
    printf("/* asagidan yukari: her dugum, her hedef icin en ucuz kural ve maliyeti */\n");
    printf("static void etiketle(Agac *n) {\n    for (int i = 0; i < 2; i++) if (n->c[i]) etiketle(n->c[i]);\n");
    printf("    n->yazmac = -1;\n    for (int h = 0; h < HEDEF_SAYISI; h++) { n->m[h] = SONSUZ; n->kural[h] = -1; }\n    int c;\n");
    for (int i = 0; i < nR; i++) {
        Kural *k = &R[i];
        if (k->d->hedef >= 0) continue;                 /* zincir kurallari asagida */
        printf("    if (");
        nyol = 0; int ilk = 1; eslesme(stdout, k->d, "n", &ilk); kosul_yaz(stdout, k);
        printf(") {   /* %d: %s */\n        c = %d", i, k->sablon, k->maliyet);
        for (int y = 0; y < nyol; y++) if (yhedef[y] >= 0) printf(" + %s->m[%d]", yol[y], yhedef[y]);
        printf(";\n        if (c < n->m[H_%s]) { n->m[H_%s] = c; n->kural[H_%s] = %d; }\n    }\n", hedef_ad[k->hedef], hedef_ad[k->hedef], hedef_ad[k->hedef], i);
    }
    printf("    for (int degisti = 1; degisti; ) {          /* zincir kurallari: hedef -> hedef */\n        degisti = 0;\n");
    for (int i = 0; i < nR; i++) {
        Kural *k = &R[i]; if (k->d->hedef < 0) continue;
        printf("        c = %d + n->m[H_%s];   /* %d: %s */\n", k->maliyet, hedef_ad[k->d->hedef], i, k->sablon);
        printf("        if (c < n->m[H_%s]) { n->m[H_%s] = c; n->kural[H_%s] = %d; degisti = 1; }\n", hedef_ad[k->hedef], hedef_ad[k->hedef], hedef_ad[k->hedef], i);
    }
    printf("    }\n}\n");
    /* indirge: secilen kurali uygula, sablonu yaz */
    printf("static int sonraki_yazmac = 9;\nstatic FILE *cikti;\n");
    printf("static void sablon(const char *s, int r, Agac **y, int *yh, int ny) {\n");
    printf("    fputs(\"\\t\", cikti);\n");
    printf("    for (; *s; s++) {\n");
    printf("        if (*s == '%%' && s[1] == 'r') { fprintf(cikti, \"x%%d\", r); s++; }\n");
    printf("        else if (*s == '%%' && isdigit((unsigned char)s[1])) { int i = *++s - '0'; if (yh[i] < 0 || y[i]->yazmac < 0) fprintf(cikti, \"%%ld\", y[i]->k); else fprintf(cikti, \"x%%d\", y[i]->yazmac); }\n");
    printf("        else if (*s == '%%' && s[1] == 'L') { int i = *(s += 2) - '0'; fprintf(cikti, \"%%d\", log2_(y[i]->k)); }\n");
    printf("        else if (*s == '%%' && s[1] == 'H') { int i = *(s += 2) - '0', p = *++s - '0'; fprintf(cikti, \"%%ld\", (y[i]->k >> (16 * p)) & 0xffff); }\n");
    printf("        else fputc(*s, cikti);\n    }\n    fputc('\\n', cikti);\n}\n");
    printf("static void indirge(Agac *n, int h);\n");
    printf("static void indirge(Agac *n, int h) {\n    int k = n->kural[h];\n    Agac *y[8]; int yh[8];\n    switch (k) {\n");
    for (int i = 0; i < nR; i++) {
        Kural *k = &R[i];
        printf("    case %d:   /* %s: %s */\n", i, hedef_ad[k->hedef], k->sablon);
        if (k->d->hedef >= 0) printf("        indirge(n, H_%s); y[0] = n; yh[0] = H_%s;\n", hedef_ad[k->d->hedef], hedef_ad[k->d->hedef]);
        else {
            yollar(k);
            for (int y = 0; y < nyol; y++) {
                printf("        y[%d] = %s; yh[%d] = %d;", y, yol[y], y, yhedef[y]);
                if (yhedef[y] >= 0) printf(" indirge(y[%d], %d);", y, yhedef[y]);
                printf("\n");
            }
        }
        if (k->d->islem >= 0 && !strcmp(islem_ad[k->d->islem], "YAPRAK")) printf("        n->yazmac = (int)n->k;                       /* girdi yazmaci x0..x7 */\n");
        if (strstr(k->sablon, "%r")) printf("        n->yazmac = sonraki_yazmac++; if (n->yazmac > 17) { fprintf(stderr, \"yazmac kalmadi\\n\"); exit(1); }\n");
        else if (k->d->hedef >= 0) printf("        n->yazmac = y[0]->yazmac;\n");
        if (k->sablon[0]) printf("        sablon(\"%s\", n->yazmac, y, yh, %d);\n", k->sablon, k->d->hedef >= 0 ? 1 : nyol);
        printf("        break;\n");
    }
    printf("    default: fprintf(stderr, \"ortu yok: %%s\\n\", islem_adi[n->op]); exit(1);\n    }\n}\n");
    /* en buyuk lokma: kokten baslayip uyan en buyuk deseni secen acgozlu secici (karsilastirma icin) */
    printf("/* en buyuk lokma: her dugumde uyan en buyuk deseni sec (esitse ucuz olani); alt agaclari ayni yolla */\n");
    printf("static int kural_boyu[] = {"); for (int i = 0; i < nR; i++) printf("%s%d", i ? "," : "", R[i].boy); printf("};\n");
    printf("static int kural_maliyeti[] = {"); for (int i = 0; i < nR; i++) printf("%s%d", i ? "," : "", R[i].maliyet); printf("};\n");
    printf("static int kural_hedefi[] = {"); for (int i = 0; i < nR; i++) printf("%s%d", i ? "," : "", R[i].hedef); printf("};\n");
    printf("enum { KURAL_SAYISI = %d };\n", nR);
    printf("static int uyar(int r, Agac *n) {\n    switch (r) {\n");
    for (int i = 0; i < nR; i++) {
        Kural *k = &R[i];
        printf("    case %d: return ", i);
        if (k->d->hedef >= 0) printf("n->m[%d] < SONSUZ", k->d->hedef);
        else { nyol = 0; int ilk = 1; eslesme(stdout, k->d, "n", &ilk); kosul_yaz(stdout, k); }
        printf(";\n");
    }
    printf("    }\n    return 0;\n}\n");
    printf("static int yapraklar(int r, Agac *n, Agac **y, int *yh) {\n    switch (r) {\n");
    for (int i = 0; i < nR; i++) {
        Kural *k = &R[i];
        printf("    case %d:", i);
        if (k->d->hedef >= 0) printf(" y[0] = n; yh[0] = %d; return 1;\n", k->d->hedef);
        else { yollar(k); for (int y = 0; y < nyol; y++) printf(" y[%d] = %s; yh[%d] = %d;", y, yol[y], y, yhedef[y]); printf(" return %d;\n", nyol); }
    }
    printf("    }\n    return 0;\n}\n");
}

int main(int argc, char **argv) {
    if (argc < 2) { fprintf(stderr, "kullanim: burg makine.burg > secici.c\n"); return 2; }
    oku(argv[1]);
    uret(argv[1]);
    fprintf(stderr, "%d islem, %d hedef, %d kural\n", nislem, nhedef, nR);
    return 0;
}
```

</details>
