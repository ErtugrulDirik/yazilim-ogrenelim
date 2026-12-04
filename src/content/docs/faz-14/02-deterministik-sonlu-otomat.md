---
title: "14.2 Deterministik sonlu otomat (DFA)"
description: "Sonlu belleğe sahip en basit hesaplama modeli: beşli (Q, Σ, δ, q0, F) tanımı, durum diyagramı ve geçiş tablosu, genişletilmiş geçiş fonksiyonu δ* ve bir DFA'nın tanıdığı dil; Ders 14.1'deki (a|ab)* dilinin üç durumlu DFA'sı; C23 tamsayı sabitlerini (ondalık, sekizlik, onaltılık, ikili ve u/l/ll ekleri, lL yasağı dahil) tanıyan 16 durumlu, 11 karakter sınıflı tablo tabanlı bir DFA, iz çıktısıyla 0x1Ful ve 0128; aynı dizgileri Clang'a da verip 1236 rastgele adayda sıfır uyuşmazlık; C23'ün rakam ayırıcısı ve wb eki; ölü durum, karakter sınıfları ve karakter başına bir tablo okumasıyla saniyede 500–700 MB."
---

Ders 14.1'de bir dilin, bir dizgi kümesi olduğunu ve temel sorunun **üyelik** olduğunu gördük: verilen bir $w$, $L$'de mi? Bu derste bu soruyu cevaplayan en basit makineyi kuruyoruz. Basit, çünkü **belleği yok**: yalnızca sonlu sayıda durumdan birinde bulunuyor ve girdiyi soldan sağa, bir kez, geri dönmeden okuyor. Bu kısıtlamaya rağmen bir derleyicinin lexer'ının (Faz 15) yaptığı işin tamamı bu makineyle yapılabiliyor: anahtar sözcükler, adlar, sayılar, string'ler, operatörler. Ve bunu, karakter başına tek bir tablo okumasıyla yapıyor.

---

## 1. Tanım

Bir **deterministik sonlu otomat** (DFA), beş bileşenli bir yapı: $M = (Q, \Sigma, \delta, q_0, F)$.

- $Q$: sonlu bir **durumlar** kümesi.
- $\Sigma$: girdi alfabesi (Ders 14.1).
- $\delta : Q \times \Sigma \to Q$: **geçiş fonksiyonu**. "$q$ durumundayken $a$ simgesini okursan $\delta(q, a)$ durumuna geç."
- $q_0 \in Q$: **başlangıç** durumu.
- $F \subseteq Q$: **kabul** durumları.

Makine $q_0$'dan başlıyor, girdinin her simgesi için $\delta$'yı bir kez uyguluyor, ve girdi bittiğinde bir kabul durumundaysa dizgiyi **kabul ediyor**. Bunu biçimsel olarak yazmak için $\delta$'yı dizgilere genişletiyoruz:

$$
\delta^*(q, \varepsilon) = q, \qquad \delta^*(q, wa) = \delta(\delta^*(q, w), a)
$$

ve $M$'nin tanıdığı dil

$$
L(M) = \{ w \in \Sigma^* : \delta^*(q_0, w) \in F \}.
$$

"Deterministik", her durum ve her simge için **tam olarak bir** sonraki durum olduğu anlamına geliyor: $\delta$ bir fonksiyon. Makinenin hiçbir anda bir seçimi yok, ve aynı girdi her zaman aynı durum dizisini üretiyor. (Ders 14.3'te bu şartı gevşeteceğiz.)

Bir DFA'nın tanıyabildiği dillere **düzenli diller** (regular languages) deniyor. Adın nereden geldiğini Ders 14.4'te göreceğiz.

### Bir örnek: $(a \mid ab)^*$

Ders 14.1'deki $A^*$, $A = \{a, ab\}$: hiç `bb` içermeyen ve `b` ile başlamayan dizgiler. Üç durumlu bir DFA:

```
   baslangic -> q0 (kabul)
   q0 --a--> q1 (kabul)        q1 --a--> q1
   q1 --b--> q0                q0 --b--> olu
   olu --a,b--> olu
```

| | a | b |
| --- | --- | --- |
| → \* $q_0$ | $q_1$ | $\bot$ |
| \* $q_1$ | $q_1$ | $q_0$ |
| $\bot$ | $\bot$ | $\bot$ |

(→ başlangıç, \* kabul durumu.) $q_0$: "temiz bir noktadayım", $q_1$: "az önce bir `a` okudum, bir `b` gelebilir", $\bot$: **ölü durum**, bir kez girildiğinde çıkılmayan ve kabul etmeyen bir tuzak. `abab`: $q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_0$, kabul. `abb`: $q_0 \to q_1 \to q_0 \xrightarrow{b} \bot$, red. Bütün durumları yazmak ve her durumdan her simge için bir ok çizmek, Ders 6.30'daki **yönlü graf**: durumlar düğümler, geçişler simgeyle etiketlenmiş kenarlar.

Makinenin "belleği", yalnızca hangi durumda olduğu: üç durum, yani $\log_2 3$ bit. Girdi ne kadar uzun olursa olsun, makine daha fazlasını hatırlayamıyor. Ders 14.6'da bu kısıtın sonuçlarını göreceğiz: bir DFA, örneğin okuduğu `a`'ların **sayısını** hatırlayamaz.

---

## 2. Tablo tabanlı DFA: C tamsayı sabitleri

Gerçek bir lexer görevi: C23'ün tamsayı sabitleri. Kurallar:

- **Ondalık**: `[1-9][0-9]*` (sıfırla başlamaz).
- **Sekizlik**: `0[0-7]*` (yalnızca `0` da sekizlik bir sabit!). `08` ve `0128` geçersiz.
- **Onaltılık**: `0x` ya da `0X`, ardından en az bir onaltılık rakam.
- **İkili** (C23): `0b` ya da `0B`, ardından en az bir `0`/`1`.
- **Ekler**: isteğe bağlı `u` (işaretsiz) ve isteğe bağlı `l` ya da `ll` (long, long long), her iki sırada (`ul`, `lu`, `ull`, `llu`). `u` büyük ya da küçük olabilir, ama `ll`'nin iki harfi **aynı** büyüklükte olmalı: `lL` geçersiz.

Bunu `if`'lerle yazmak mümkün, ama dağınık ve hata yapmaya açık. Bir DFA olarak yazınca, bütün kurallar tek bir **geçiş tablosunda**:

```c
/* tamsayi.c: C23 tamsayi sabitlerini taniyan tablo tabanli bir DFA.
   ondalik [1-9][0-9]*, sekizlik 0[0-7]*, onaltilik 0x[0-9a-f]+, ikili 0b[01]+, ardindan u, l, ll ekleri. */
#include <stdio.h>
#include <string.h>

/* karakter siniflari: 128 karakteri 11 sinifa indir */
enum { K_0, K_1, K_27, K_89, K_B, K_AF, K_X, K_U, K_l, K_L, K_DIGER, K_SAYI };
/* durumlar: 0 = olu (red) durum */
enum { OLU, BAS, SIFIR, SEKIZ, ONLUK, HEX_ON, HEX, IKI_ON, IKI,
       EK_U, EK_l, EK_L, EK_Ul, EK_UL, EK_ll, EK_SON, D_SAYI };
static const char *AD[D_SAYI] = { "OLU", "BAS", "SIFIR", "SEKIZ", "ONLUK", "HEX_ON", "HEX", "IKI_ON", "IKI",
                                  "EK_U", "EK_l", "EK_L", "EK_Ul", "EK_UL", "EK_ll", "EK_SON" };

static unsigned char sinif[128];
static unsigned char delta[D_SAYI][K_SAYI];        /* gecis tablosu: delta[durum][sinif] */
static unsigned char kabul[D_SAYI];

static void gec(int q, int k, int r) { delta[q][k] = (unsigned char)r; }
static void rakamlar(int q, int r, int en_buyuk) { /* 0..en_buyuk rakamlarindan r'ye */
    gec(q, K_0, r); gec(q, K_1, r);
    if (en_buyuk >= 7) gec(q, K_27, r);
    if (en_buyuk >= 9) gec(q, K_89, r);
}
static void ekler(int q) {                         /* bir sayi govdesinden sonra gelebilecek ekler */
    gec(q, K_U, EK_U); gec(q, K_l, EK_l); gec(q, K_L, EK_L);
}

static void kur(void) {
    for (int c = 0; c < 128; c++) sinif[c] = K_DIGER;
    sinif['0'] = K_0; sinif['1'] = K_1;
    for (int c = '2'; c <= '7'; c++) sinif[c] = K_27;
    sinif['8'] = sinif['9'] = K_89;
    for (const char *p = "acdefACDEF"; *p; p++) sinif[(int)*p] = K_AF;
    sinif['b'] = sinif['B'] = K_B;
    sinif['x'] = sinif['X'] = K_X;
    sinif['u'] = sinif['U'] = K_U;
    sinif['l'] = K_l; sinif['L'] = K_L;

    gec(BAS, K_0, SIFIR);
    gec(BAS, K_1, ONLUK); gec(BAS, K_27, ONLUK); gec(BAS, K_89, ONLUK);
    rakamlar(SIFIR, SEKIZ, 7); gec(SIFIR, K_X, HEX_ON); gec(SIFIR, K_B, IKI_ON); ekler(SIFIR);
    rakamlar(SEKIZ, SEKIZ, 7); ekler(SEKIZ);
    rakamlar(ONLUK, ONLUK, 9); ekler(ONLUK);
    rakamlar(HEX_ON, HEX, 9); gec(HEX_ON, K_AF, HEX); gec(HEX_ON, K_B, HEX);
    rakamlar(HEX, HEX, 9); gec(HEX, K_AF, HEX); gec(HEX, K_B, HEX); ekler(HEX);
    gec(IKI_ON, K_0, IKI); gec(IKI_ON, K_1, IKI);
    gec(IKI, K_0, IKI); gec(IKI, K_1, IKI); ekler(IKI);
    /* ekler: u, l, ll (ayni harf buyuklugu), ve u ile birlikte her iki sirada */
    gec(EK_U, K_l, EK_Ul); gec(EK_U, K_L, EK_UL);
    gec(EK_Ul, K_l, EK_SON); gec(EK_UL, K_L, EK_SON);
    gec(EK_l, K_l, EK_ll); gec(EK_l, K_U, EK_SON);
    gec(EK_L, K_L, EK_ll); gec(EK_L, K_U, EK_SON);
    gec(EK_ll, K_U, EK_SON);
    /* EK_ll'ye "lL" ile varilmasin: EK_l yalnizca 'l', EK_L yalnizca 'L' kabul ediyor */
    int kabul_eden[] = { SIFIR, SEKIZ, ONLUK, HEX, IKI, EK_U, EK_l, EK_L, EK_Ul, EK_UL, EK_ll, EK_SON };
    for (size_t i = 0; i < sizeof kabul_eden / sizeof *kabul_eden; i++) kabul[kabul_eden[i]] = 1;
}

/* DFA'yi calistir: her karakter icin bir tablo okumasi */
static int tani(const char *s, int iz) {
    int q = BAS;
    for (const unsigned char *p = (const unsigned char *)s; *p; p++) {
        int k = *p < 128 ? sinif[*p] : K_DIGER;
        int r = delta[q][k];
        if (iz) printf("  %-7s --%c--> %s\n", AD[q], *p, AD[r]);
        q = r;
        if (q == OLU) return 0;                    /* olu durumdan cikis yok: erken red */
    }
    return kabul[q];
}

int main(int argc, char **argv) {
    kur();
    if (argc > 1 && !strcmp(argv[1], "-t")) {         /* gecis tablosunu yazdir */
        const char *ks[] = { "0", "1", "2-7", "8-9", "bB", "a-f", "xX", "uU", "l", "L", "?" };
        printf("%-8s", "");
        for (int k = 0; k < K_SAYI; k++) printf("%-7s", ks[k]);
        printf("\n");
        for (int q = BAS; q < D_SAYI; q++) {
            printf("%s%-7s", kabul[q] ? "*" : " ", AD[q]);
            for (int k = 0; k < K_SAYI; k++) printf("%-7s", delta[q][k] ? AD[delta[q][k]] : ".");
            printf("\n");
        }
        return 0;
    }
    if (argc > 2 && !strcmp(argv[1], "-i")) { printf("%s: %s\n", argv[2], tani(argv[2], 1) ? "KABUL" : "RED"); return 0; }
    char satir[256];
    while (fgets(satir, sizeof satir, stdin)) {        /* her satir bir aday sabit */
        satir[strcspn(satir, "\n")] = '\0';
        printf("%s %s\n", tani(satir, 0) ? "KABUL" : "RED  ", satir);
    }
    return 0;
}
```

Üç tasarım kararı:

- **Karakter sınıfları.** 128 ASCII karakterinin her biri için ayrı bir sütun 128 sütunlu bir tablo demek. Ama geçişler açısından `2` ile `5` arasında hiçbir fark yok: ikisi de sekizlik ve ondalık rakam. Aynı davranan karakterleri bir **sınıfa** topluyoruz: 11 sınıf. Önce `sinif[c]` ile karakterin sınıfı, sonra `delta[q][sinif]` ile sonraki durum: iki dizi okuması. `b` ve `B`'nin ayrı bir sınıf olmasının nedeni, `0b` ikili önekinde özel, onaltılık sayılarda sıradan bir rakam olmaları.
- **Ölü durum 0.** C'nin sıfırla başlatılan static dizileri sayesinde, tabloda tanımlanmamış her geçiş kendiliğinden `OLU`'ya gidiyor. Bir DFA'nın $\delta$'sı **tam** bir fonksiyon olmalı (her durum ve her simge için bir değer), ve tanımlamadığımız her şeyi ölü duruma yönlendirmek bunu bedavaya sağlıyor. Ölü duruma girilince girdinin geri kalanını okumaya gerek yok: erken red.
- **Tablo, kodla kuruluyor.** `kur()`, tabloyu okunabilir `gec(durum, sinif, hedef)` çağrılarıyla dolduruyor. Gerçek lexer üreteçleri (Ders 15'te göreceğimiz `flex` ve `re2c`) tabloyu bir düzenli ifadeden **kendileri** üretiyor (Ders 14.3–14.5).

Tablonun kendisi:

```
$ ./tamsayi -t
        0      1      2-7    8-9    bB     a-f    xX     uU     l      L      ?      
 BAS    SIFIR  ONLUK  ONLUK  ONLUK  .      .      .      .      .      .      .      
*SIFIR  SEKIZ  SEKIZ  SEKIZ  .      IKI_ON .      HEX_ON EK_U   EK_l   EK_L   .      
*SEKIZ  SEKIZ  SEKIZ  SEKIZ  .      .      .      .      EK_U   EK_l   EK_L   .      
*ONLUK  ONLUK  ONLUK  ONLUK  ONLUK  .      .      .      EK_U   EK_l   EK_L   .      
 HEX_ON HEX    HEX    HEX    HEX    HEX    HEX    .      .      .      .      .      
*HEX    HEX    HEX    HEX    HEX    HEX    HEX    .      EK_U   EK_l   EK_L   .      
 IKI_ON IKI    IKI    .      .      .      .      .      .      .      .      .      
*IKI    IKI    IKI    .      .      .      .      .      EK_U   EK_l   EK_L   .      
*EK_U   .      .      .      .      .      .      .      .      EK_Ul  EK_UL  .      
*EK_l   .      .      .      .      .      .      .      EK_SON EK_ll  .      .      
*EK_L   .      .      .      .      .      .      .      EK_SON .      EK_ll  .      
*EK_Ul  .      .      .      .      .      .      .      .      EK_SON .      .      
*EK_UL  .      .      .      .      .      .      .      .      .      EK_SON .      
*EK_ll  .      .      .      .      .      .      .      EK_SON .      .      .      
*EK_SON .      .      .      .      .      .      .      .      .      .      .      
```

`*` kabul durumları. Satırlar, kuralların bire bir karşılığı: `SIFIR` satırında `8-9` sütunu boş (`08` geçersiz), `HEX_ON` (yalnızca `0x` okundu) kabul durumu **değil** (`0x` tek başına geçersiz), `EK_l` yalnızca `l`'ye, `EK_L` yalnızca `L`'ye `EK_ll` diyor (`lL` yasak).

İki dizgiyi izleyelim:

```
$ ./tamsayi -i 0x1Ful
  BAS     --0--> SIFIR
  SIFIR   --x--> HEX_ON
  HEX_ON  --1--> HEX
  HEX     --F--> HEX
  HEX     --u--> EK_U
  EK_U    --l--> EK_Ul
0x1Ful: KABUL
$ ./tamsayi -i 0128
  BAS     --0--> SIFIR
  SIFIR   --1--> SEKIZ
  SEKIZ   --2--> SEKIZ
  SEKIZ   --8--> OLU
0128: RED
```

`0128` üç karakter boyunca geçerli bir sekizlik sabit gibi görünüyor, ve `8`'de ölü duruma düşüyor. Clang da tam olarak bunu söylüyor: "invalid digit '8' in octal constant".

---

## 3. Clang'a karşı sınama

DFA'mız C standardını doğru mu kodluyor? Bir kâhinimiz var: bir C derleyicisi. Rastgele aday dizgiler üretip her birini hem DFA'ya hem de bir C23 dosyasındaki bir değişken başlatıcısı olarak Clang'a verelim, ve kararlarını karşılaştıralım:

```python
# karsilastir.py: rastgele aday dizgileri hem DFA'ya hem Clang'a (C23) ver, kararlari karsilastir
import random, re, subprocess, sys
random.seed(14)
abc = "0123789abfxXuUlL"
adaylar = sorted({"".join(random.choice(abc) for _ in range(random.randint(1, 6))) for _ in range(4000)})
adaylar = [a for a in adaylar if a[0].isdigit()][:3000]          # harfle baslayan bir ad olur, sabit degil
kaynak = "".join(f"unsigned long long v{i} = {a};\n" for i, a in enumerate(adaylar))
open("adaylar.c", "w").write(kaynak)
r = subprocess.run(["clang", "-std=c23", "-fsyntax-only", "-ferror-limit=0", "adaylar.c"], capture_output=True, text=True)
hatali = {int(m.group(1)) - 1 for m in re.finditer(r"adaylar\.c:(\d+):\d+: error", r.stderr)}
dfa = subprocess.run(["./tamsayi"], input="\n".join(adaylar) + "\n", capture_output=True, text=True).stdout.splitlines()
fark = 0
for i, (a, d) in enumerate(zip(adaylar, dfa)):
    clang_kabul, dfa_kabul = i not in hatali, d.startswith("KABUL")
    if clang_kabul != dfa_kabul:
        fark += 1
        if fark <= 5: print(f"  FARK: {a!r}  clang={'kabul' if clang_kabul else 'red'}  dfa={'kabul' if dfa_kabul else 'red'}")
print(f"{len(adaylar)} aday, clang {len(adaylar) - len(hatali)} kabul; {fark} uyusmazlik")
```

```
$ python3 karsilastir.py
1236 aday, clang 234 kabul; 0 uyusmazlik
```

Rakamla başlayan 1236 rastgele aday (harfle başlayan bir dizgi bir sabit değil, bir **ad**; o başka bir DFA'nın işi), ve iki karar mekanizması her birinde aynı cevabı verdi. Bütün adaylar tek bir dosyada, tek bir Clang çalıştırmasıyla denetleniyor: Clang her hatayı satır numarasıyla bildiriyor ve satır numarası adayın sırası. Ders 13.30'da gördüğümüz **diferansiyel sınama**, bir kez daha.

Rastgele sınama alfabesini `0123789abfxXuUlL` ile sınırladık. C23'ün iki yeniliği bu alfabenin dışında kalıyor, ve DFA'mız onları bilmiyor:

```
$ cat ozel.c
unsigned long long a = 1'000'000;
unsigned long long b = 0xFFuwb;
unsigned long long c = 0b1010;
unsigned long long d = 0lL;
$ clang -std=c23 -fsyntax-only ozel.c
ozel.c:4:25: error: invalid suffix 'lL' on integer constant
1 error generated.
$ printf "1'000'000\n0xFFuwb\n0b1010\n0lL\n" | ./tamsayi
RED   1'000'000
RED   0xFFuwb
KABUL 0b1010
RED   0lL
```

Clang `1'000'000` (C23'ün **rakam ayırıcısı**) ve `0xFFuwb` (`_BitInt` için **wb** eki) sabitlerini kabul ediyor, DFA'mız reddediyor. `lL` ise ikisi için de geçersiz. Alıştırma 1 ve 2 bu iki özelliği DFA'ya ekliyor. Bir dilin standardı değiştiğinde lexer'ın tablosu değişiyor, ve tablo tabanlı tasarım bu değişikliği birkaç `gec` satırına indiriyor.

---

## 4. Hız

Bir DFA karakter başına sabit miktarda iş yapıyor: bir sınıf okuması, bir tablo okuması, bir karşılaştırma. Girdinin uzunluğuyla **doğrusal** bir süre, ve sabit çok küçük:

```c
/* hiz.c: tablo DFA'sinin hizi -- 2 milyonluk bir sabit listesini tara */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#define main tamsayi_main
#include "tamsayi.c"
#undef main
int main(void) {
    kur();
    const char *ornek[] = { "42", "0x1Ful", "0755", "18446744073709551615u", "0b1011", "123456789LL", "0x", "09", "7lu" };
    size_t N = 1 << 21, bayt = 0;
    const char **liste = malloc(N * sizeof *liste);
    for (size_t i = 0; i < N; i++) { liste[i] = ornek[(i * 2654435761u) % 9]; bayt += strlen(liste[i]); }
    struct timespec a, b; long kabul_sayisi = 0;
    clock_gettime(CLOCK_MONOTONIC, &a);
    for (size_t i = 0; i < N; i++) kabul_sayisi += tani(liste[i], 0);
    clock_gettime(CLOCK_MONOTONIC, &b);
    double sn = (b.tv_sec - a.tv_sec) + (b.tv_nsec - a.tv_nsec) * 1e-9;
    printf("%zu sabit, %.1f MB, %ld kabul: %.1f ms, %.0f MB/s, karakter basina %.2f ns\n",
           N, bayt / 1e6, kabul_sayisi, sn * 1e3, bayt / 1e6 / sn, sn * 1e9 / bayt);
}
```

```
$ clang -std=c11 -O2 hiz.c -o hiz && ./hiz && ./hiz
2097152 sabit, 13.3 MB, 1631118 kabul: 26.6 ms, 499 MB/s, karakter basina 2.01 ns
2097152 sabit, 13.3 MB, 1631118 kabul: 18.5 ms, 716 MB/s, karakter basina 1.40 ns
```

(Apple M2; ilk çalıştırma soğuk önbellekle.) Karakter başına 1.4–2 ns, saniyede 500–700 MB. İki dizi okuması birbirine bağlı (sonraki durum, bir önceki okumanın sonucuna bağlı: Ders 11.2'deki gecikme zinciri), bu yüzden işlemci geçişleri paralel yürütemiyor ve hız, bellek erişiminin gecikmesiyle sınırlı. Tablo yalnızca 16 × 11 bayt: tamamen L1 önbelleğinde. Hızlı lexer'lar (`re2c`, Ders 15) tabloyu kod olarak, durum başına bir `switch` ile üretiyor ve dal tahminine güveniyor.

Doğrusal süre, bir DFA'nın en önemli özelliği: girdi ne olursa olsun, her karakter **bir kez** okunuyor ve hiçbir geri dönüş yok. Ders 14.4'te, geri izleme (backtracking) yapan düzenli ifade motorlarının bazı girdilerde üstel zamana düştüğünü ve DFA'nın bu sorunu nasıl hiç yaşamadığını göreceğiz.

---

## Alıştırmalar

**1** – DFA'ya C23'ün rakam ayırıcısını ekle: `'` iki rakam **arasında** gelebilir (`1'000`, `0x'FF` değil, `0xF'F` evet), ama başta, sonda, önekin hemen ardında ya da art arda iki kez (`1''0`) gelemez. Kaç yeni durum gerekiyor? `karsilastir.py`'nin alfabesine `'` ekleyip Clang'la yeniden karşılaştır.

**2** – `wb`/`WB` ve `uwb`/`wbu` eklerini (C23 `_BitInt`) ekle. `wl` neden geçersiz?

**3** – Ders 14.1'deki (a|ab)* DFA'sını C'de bir `switch` ile yaz (tablo yok) ve `dil.c`'nin ürettiği uzunluğu ≤ 6 olan bütün dizgilerde `A*` ile karşılaştır: DFA'nın kabul ettikleri tam olarak `A*`'nın elemanları mı?

**4** – $\Sigma = \{0, 1\}$ üzerinde, ikili sayı olarak okunduğunda **3'e bölünebilen** dizgileri tanıyan bir DFA tasarla. (İpucu: durumlar, şu ana kadar okunan sayının 3'e göre kalanı; $b$ rakamını okumak kalanı $r$'den $(2r + b) \bmod 3$'e götürüyor. Ders 6.18.) Kaç durum? 7'ye bölünebilme için?

**5** – Bir DFA'nın tanıdığı dilin **tümleyeni** ($\Sigma^* \setminus L$) de düzenli midir? Tamsayı DFA'sının tümleyenini tek satırlık bir değişiklikle elde et. Bunun çalışması için ölü durumun ve $\delta$'nın tam olmasının neden şart olduğunu açıkla.

<details>
<summary>Cevaplar</summary>

**1** – Her rakam türü için bir "ayırıcıdan hemen sonra" durumu yeterli: `ONLUK'`, `SEKIZ'`, `HEX'`, `IKI'` (bu durumlar kabul etmiyor ve yalnızca kendi rakam türüne geçiyor; ayırıcıdan sonra rakam gelince ilgili sayı durumuna dönülüyor). `SIFIR`'dan `'` ile `SEKIZ'`'e: `0'7` geçerli bir sekizlik. Önekten sonra (`HEX_ON`, `IKI_ON`) `'` ölü duruma gidiyor. Yaklaşık 4 yeni durum ve 1 yeni karakter sınıfı.

**2** – Gövde durumlarından `w`/`W`'ye, oradan aynı büyüklükte `b`'ye; `u` öncesinde ya da sonrasında. `w` ve `b` yeni karakter sınıfları gerektiriyor (`b` zaten var, ama onaltılık bağlamdan ayırmak için durum yeterli). `wl` geçersiz, çünkü `_BitInt` eki ile `long` eki aynı anda bir tipi belirleyemez: ekler tipin **tek** bir tanımını seçiyor.

**3** – `switch (q) { case 0: q = c == 'a' ? 1 : 2; break; case 1: q = c == 'a' ? 1 : 0; break; default: return 0; }` ve sonunda `return q != 2;`. $\{a, b\}^{\leq 6}$'nın 127 dizgisinden tam olarak `A*`'nın 33 dizgisini kabul etmeli.

**4** – 3 durum: $\{0, 1, 2\}$, başlangıç 0, kabul $\{0\}$, $\delta(r, b) = (2r + b) \bmod 3$. 7 için 7 durum. Genel olarak $k$'ya bölünebilme için $k$ durum yetiyor (bazen daha azı: $k = 4$ için yalnızca son iki bite bakmak yeterli, ve Ders 14.5'teki küçültme 4 durumu 3'e indiriyor).

**5** – Evet: $F$ yerine $Q \setminus F$. `kabul[q] = !kabul[q]` (ölü durum dahil). Bu ancak $\delta$ tamsa çalışıyor: makine her girdide bir durumda **bitmeli**. Tanımsız geçişte "durup reddeden" bir uygulamada (örneğin `tani`'deki erken `return 0`), tümleyen o dizgileri kabul etmesi gerekirken yine reddeder: ölü durumu da kabul durumu yapmak, ve erken çıkışı kaldırmak gerekiyor.

</details>

---

## Kaynaklar

- Michael Sipser, *Introduction to the Theory of Computation* (3. baskı), Bölüm 1.1 ("Finite Automata").
- Hopcroft, Motwani, Ullman, *Introduction to Automata Theory, Languages, and Computation* (3. baskı), Bölüm 2.2 ("Deterministic Finite Automata").
- Michael O. Rabin ve Dana Scott, "Finite Automata and Their Decision Problems", *IBM Journal of Research and Development*, 3(2), 1959.
- ISO/IEC 9899:2024 (C23), §6.4.4.1 ("Integer constants").
- Alfred V. Aho, Monica S. Lam, Ravi Sethi, Jeffrey D. Ullman, *Compilers: Principles, Techniques, and Tools* (2. baskı), Bölüm 3.6–3.8 (lexer'lar ve sonlu otomatlar).

**Sıradaki ders:** Deterministik olmayan otomat. Bir durumdan aynı simgeyle birden çok yere gitmek, ε-geçişleri, ve her NFA'nın bir DFA'ya çevrilebildiğini gösteren alt küme yapısı.
