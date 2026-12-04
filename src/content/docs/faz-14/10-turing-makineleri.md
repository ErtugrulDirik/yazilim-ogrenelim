---
title: "14.10 Turing makineleri"
description: "Yığın yerine iki yöne de okunup yazılabilen sonsuz bir şerit: Turing makinesinin tanımı, yapılandırmalar, kabul/red/hiç durmama ve karar veren ile tanıyan makine ayrımı; kuralları metin olarak okuyan, şeridi iki yöne büyüten bir C simülatörü; ikili artırma ve adım adım iz; hiçbir PDA'nın tanıyamadığı aⁿbⁿcⁿ dilini işaretleyerek tanıyan bir makine ve O(n²) adım (n = 256'da 262 913); meşgul kunduzlar: 4 durumlu şampiyonun 107 adım ve 13 bir, 5 durumlu şampiyonun 47 176 870 adım ve 4098 bir (0.15 saniyede); çok şeritli ve deterministik olmayan makinelerin denkliği, evrensel Turing makinesi olarak simülatörün kendisi, ve Church–Turing tezi."
---

Ders 14.2'den bu yana makinelerimize adım adım bellek ekledik: DFA'nın yalnızca durumu vardı, PDA'ya bir yığın ekledik. Ders 14.6'nın tablosunda bir PDA'nın bile tanıyamadığı diller kalmıştı: $\{ww\}$, $\{a^n b^n c^n\}$, asal uzunluklar. Bu dersin makinesi, belleğe konan son kısıtlamayı da kaldırıyor: yığının "yalnızca tepeden" kuralını. Ortaya çıkan model şaşırtıcı derecede basit, ve bilinen **her** hesaplama modeli kadar güçlü: Alan Turing'in 1936'da, henüz hiçbir bilgisayar yokken, "hesaplanabilir" sözcüğünü tanımlamak için kurduğu makine.

---

## 1. Tanım

Bir Turing makinesi (TM), iki yöne de sonsuz bir **şerit** üzerinde çalışıyor. Şerit hücrelere bölünmüş, her hücrede bir simge (başlangıçta girdi, geri kalanı **boş** simgesi `_`). Bir **kafa** bir hücrenin üzerinde duruyor, onu okuyabiliyor, üzerine yazabiliyor ve bir adım sola ya da sağa gidebiliyor.

Biçimsel olarak $M = (Q, \Sigma, \Gamma, \delta, q_0, q_{\text{kabul}}, q_{\text{red}})$:

- $Q$: durumlar; $\Sigma$: girdi alfabesi; $\Gamma \supseteq \Sigma \cup \{\_\}$: şerit alfabesi.
- $\delta : Q \times \Gamma \to Q \times \Gamma \times \{L, R\}$: "$q$ durumunda $X$ okuyorsan, $Y$ yaz, sola ya da sağa git, $r$ durumuna geç".
- $q_0$ başlangıç, $q_{\text{kabul}}$ ve $q_{\text{red}}$ iki **durma** durumu.

Bir PDA'dan farkları:

- Bellek **istenen yerden** okunup yazılabiliyor (yığının yalnızca tepesi yerine). Kafa girdinin üzerinde geri dönebiliyor, ve girdinin kendisini **değiştirebiliyor**.
- Makine girdi bitince durmuyor: yalnızca bir durma durumuna girince duruyor. Ve hiç girmeyebilir.

Üçüncü madde çok önemli. Bir DFA ya da bir PDA her girdide bir noktada durup bir karar veriyordu. Bir Turing makinesinin her girdide üç olası sonucu var: **kabul**, **red**, ya da **hiç durmama** (sonsuz döngü). Bu yüzden iki kavram ayrılıyor:

- Her girdide duran bir makine bir **karar verici** (decider). Bir dilin bir karar vericisi varsa dil **karar verilebilir** (decidable).
- Dildeki dizgilerde kabul edip, dilde olmayanlarda reddeden **ya da sonsuza kadar çalışan** bir makine bir **tanıyıcı** (recognizer). Böyle bir makinesi olan dil **tanınabilir** (Turing-recognizable).

Ders 14.11'deki kararsızlığın bütün hikâyesi, bu iki kavram arasındaki boşlukta geçiyor.

---

## 2. Bir simülatör

Bir Turing makinesini çalıştırmak kolay: şeridi bir dizi, kafayı bir indis, durumu bir tamsayı olarak tut, ve kurallar tablosuna bak. Kuralları C kodu olarak değil, **metin** olarak alalım: bir makine, `"durum okunan yazilan yon yeni_durum"` beşlilerinden oluşan bir dizgi.

```c
/* tm.h: tek seritli Turing makinesi. Kurallar metin olarak: "durum okunan yazilan yon yeni_durum". */
#ifndef TM_H
#define TM_H
typedef struct { int q; char oku, yaz; int yon; int r; } Kural;     /* yon: -1 sol, +1 sag */
typedef struct {
    const char *ad;
    char durum_ad[32][16]; int durum_n;
    Kural k[128]; int kn;
    int bas, kabul, red;                     /* kabul/red: durma durumlari (-1: yok) */
    int tablo[32][256];                      /* (durum, simge) -> kural indisi, -1: tanimsiz = dur */
} TM;
typedef struct { char *s; long boy, kafa, sol_kaydir; } Serit;

void tm_kur(TM *m, const char *ad, const char *kurallar, const char *bas, const char *kabul, const char *red);
/* calistir: sonuc 1 kabul, 0 red/tanimsiz gecis, -1 adim siniri; adim sayisini ve serit icerigini dondurur */
int  tm_calistir(const TM *m, const char *girdi, long sinir, long *adim, Serit *serit, int iz);
void serit_yaz(const Serit *s, char *cikti, int azami);
#endif
```

```c
/* tm.c: Turing makinesi simulatoru. Serit iki yone de buyuyen bir dizi; bos hucre '_'. */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "tm.h"

static int durum_no(TM *m, const char *ad) {
    for (int i = 0; i < m->durum_n; i++) if (!strcmp(m->durum_ad[i], ad)) return i;
    snprintf(m->durum_ad[m->durum_n], 16, "%s", ad);
    return m->durum_n++;
}

void tm_kur(TM *m, const char *ad, const char *kurallar, const char *bas, const char *kabul, const char *red) {
    memset(m, 0, sizeof *m); m->ad = ad;
    memset(m->tablo, -1, sizeof m->tablo);
    m->bas = durum_no(m, bas);
    m->kabul = kabul ? durum_no(m, kabul) : -1;
    m->red = red ? durum_no(m, red) : -1;
    const char *p = kurallar;
    char q[16], r[16], oku, yaz, yon; int n;
    while (sscanf(p, " %15s %c %c %c %15s%n", q, &oku, &yaz, &yon, r, &n) == 5) {
        Kural k = { durum_no(m, q), oku, yaz, yon == 'R' ? 1 : -1, durum_no(m, r) };
        m->tablo[k.q][(unsigned char)k.oku] = m->kn;
        m->k[m->kn++] = k;
        p += n;
    }
}

static void buyut(Serit *s, long yeni_kafa) {           /* kafa seridin disina ciktiysa seridi genislet */
    if (yeni_kafa >= 0 && yeni_kafa < s->boy) return;
    long ek = s->boy, yeni_boy = s->boy * 2;
    char *t = malloc(yeni_boy);
    memset(t, '_', yeni_boy);
    if (yeni_kafa < 0) { memcpy(t + ek, s->s, s->boy); s->kafa += ek; s->sol_kaydir += ek; }
    else memcpy(t, s->s, s->boy);
    free(s->s); s->s = t; s->boy = yeni_boy;
}

int tm_calistir(const TM *m, const char *girdi, long sinir, long *adim, Serit *s, int iz) {
    long n = (long)strlen(girdi);
    s->boy = n + 16; s->s = malloc(s->boy); memset(s->s, '_', s->boy);
    memcpy(s->s + 8, girdi, n); s->kafa = 8; s->sol_kaydir = 8;
    int q = m->bas;
    for (*adim = 0; ; (*adim)++) {
        if (q == m->kabul) return 1;
        if (q == m->red) return 0;
        if (*adim >= sinir) return -1;
        int ki = m->tablo[q][(unsigned char)s->s[s->kafa]];
        if (ki < 0) return m->kabul < 0 ? 1 : 0;        /* kabul durumu tanimli degilse: durmak = bitti */
        const Kural *k = &m->k[ki];
        if (iz) {
            char t[256]; serit_yaz(s, t, 60);
            printf("  %4ld  %-4s %s\n", *adim, m->durum_ad[q], t);
        }
        s->s[s->kafa] = k->yaz;
        buyut(s, s->kafa + k->yon);
        s->kafa += k->yon;
        q = k->r;
    }
}

void serit_yaz(const Serit *s, char *c, int azami) {   /* bos olmayan kismi, kafa [ ] icinde */
    long a = 0, b = s->boy - 1;
    while (a < s->kafa && s->s[a] == '_') a++;
    while (b > s->kafa && s->s[b] == '_') b--;
    int u = 0;
    for (long i = a; i <= b && u < azami; i++) {
        if (i == s->kafa) c[u++] = '[';
        c[u++] = s->s[i];
        if (i == s->kafa) c[u++] = ']';
    }
    c[u] = 0;
}
```

Şerit, kafa sınırın dışına çıktıkça iki katına büyüyen bir dizi (Ders 4.24): sola taşınca eski içerik yeni dizinin sağ yarısına kopyalanıyor ve kafanın indisi kaydırılıyor. Kurallar, Ders 14.2'deki DFA tablosu gibi bir `tablo[durum][simge]` dizisine yerleştiriliyor: her adımda bir tablo okuması. Tanımsız bir geçiş, makinenin durması demek.

---

## 3. Üç makine

```c
/* makineler.c: birkac Turing makinesi */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "tm.h"

/* 1. ikili sayiyi bir artir: en saga git, sondan basa 1'leri 0 yap, ilk 0'i (ya da bosu) 1 yap */
static const char *ARTIR =
    "sag 0 0 R sag   sag 1 1 R sag   sag _ _ L elde "
    "elde 1 0 L elde elde 0 1 L bitti elde _ 1 L bitti "
    "bitti 0 0 L bitti bitti 1 1 L bitti bitti _ _ R son";

/* 2. a^n b^n c^n: her turda bir a, bir b, bir c isaretle (A, B, C); hepsi isaretlenince kabul.
      Ders 14.6/14.8'deki gibi baglamdan bagimsiz DEGIL, yani hicbir PDA taniyamaz. */
static const char *ABC =
    "q0 a A R q1   q0 B B R q4   q0 _ _ R kabul "
    "q1 a a R q1   q1 B B R q1   q1 b B R q2 "
    "q2 b b R q2   q2 C C R q2   q2 c C L q3 "
    "q3 a a L q3   q3 b b L q3   q3 B B L q3   q3 C C L q3   q3 A A R q0 "
    "q4 B B R q4   q4 C C R q4   q4 _ _ R kabul";

/* 3. mesgul kunduz: bos seritte baslayip duran, en cok 1 yazan makineler */
static const char *BB4 =
    "A _ 1 R B  A 1 1 L B  B _ 1 L A  B 1 _ L C  C _ 1 R H  C 1 1 L D  D _ 1 R D  D 1 _ R A";
static const char *BB5 =   /* Marxen-Buntrock 1989; BB(5) = 47 176 870 (2024'te kanitlandi) */
    "A _ 1 R B  A 1 1 L C  B _ 1 R C  B 1 1 R B  C _ 1 R D  C 1 _ L E  D _ 1 L A  D 1 1 L D  E _ 1 R H  E 1 _ L A";

static long birler(const Serit *s) { long n = 0; for (long i = 0; i < s->boy; i++) n += s->s[i] == '1'; return n; }

int main(void) {
    TM *m = malloc(sizeof *m); Serit s; long adim; char t[256];

    tm_kur(m, "artir", ARTIR, "sag", "son", NULL);
    printf("ikili artirma, 1011 + 1:\n");
    tm_calistir(m, "1011", 1000, &adim, &s, 1);
    serit_yaz(&s, t, 200); printf("  sonuc %s, %ld adim\n", t, adim); free(s.s);
    const char *sayilar[] = { "0", "111", "1001111", "11111111" };
    for (int i = 0; i < 4; i++) { tm_calistir(m, sayilar[i], 1000, &adim, &s, 0); serit_yaz(&s, t, 200); printf("  %-9s + 1 -> %s (%ld adim)\n", sayilar[i], t, adim); free(s.s); }

    tm_kur(m, "abc", ABC, "q0", "kabul", NULL);
    printf("\na^n b^n c^n:\n");
    const char *g[] = { "", "abc", "aabbcc", "aaabbbccc", "aabbc", "abcabc", "aabcbc", "aaaabbbbcccc" };
    for (int i = 0; i < 8; i++) {
        int k = tm_calistir(m, g[i], 100000, &adim, &s, 0);
        printf("  %-13s %-5s %4ld adim\n", *g[i] ? g[i] : "ε", k == 1 ? "kabul" : "red", adim); free(s.s);
    }
    printf("  adim sayisi n'nin karesiyle buyuyor:");
    for (int n = 8; n <= 256; n *= 2) {
        char *w = malloc(3 * n + 1); memset(w, 'a', n); memset(w + n, 'b', n); memset(w + 2 * n, 'c', n); w[3 * n] = 0;
        tm_calistir(m, w, 100000000, &adim, &s, 0); printf("  n=%d: %ld", n, adim); free(s.s); free(w);
    }
    printf("\n");

    tm_kur(m, "bb4", BB4, "A", "H", NULL);
    tm_calistir(m, "", 1000000, &adim, &s, 0);
    printf("\nmesgul kunduz, 4 durum: %ld adimda durdu, seritte %ld tane 1\n", adim, birler(&s)); free(s.s);
    tm_kur(m, "bb5", BB5, "A", "H", NULL);
    int k = tm_calistir(m, "", 100000000, &adim, &s, 0);
    printf("mesgul kunduz, 5 durum: %s, %ld adim, seritte %ld tane 1, serit %ld hucre\n", k == 1 ? "durdu" : "durmadi", adim, birler(&s), s.boy);
    free(s.s); free(m);
}
```

```
$ clang -std=c11 -Wall -Wextra -O2 tm.c makineler.c -o makineler && ./makineler
ikili artirma, 1011 + 1:
     0  sag  [1]011
     1  sag  1[0]11
     2  sag  10[1]1
     3  sag  101[1]
     4  sag  1011[_]
     5  elde 101[1]
     6  elde 10[1]0
     7  elde 1[0]00
     8  bitti [1]100
     9  bitti [_]1100
  sonuc [1]100, 10 adim
  0         + 1 -> [1] (4 adim)
  111       + 1 -> [1]000 (9 adim)
  1001111   + 1 -> [1]010000 (16 adim)
  11111111  + 1 -> [1]00000000 (19 adim)

a^n b^n c^n:
  ε            kabul    1 adim
  abc           kabul    8 adim
  aabbcc        kabul   23 adim
  aaabbbccc     kabul   46 adim
  aabbc         red     13 adim
  abcabc        red      7 adim
  aabcbc        red      9 adim
  aaaabbbbcccc  kabul   77 adim
  adim sayisi n'nin karesiyle buyuyor:  n=8: 281  n=16: 1073  n=32: 4193  n=64: 16577  n=128: 65921  n=256: 262913

mesgul kunduz, 4 durum: 107 adimda durdu, seritte 13 tane 1
mesgul kunduz, 5 durum: durdu, 47176870 adim, seritte 4098 tane 1, serit 32768 hucre
```

**İkili artırma.** Bir Turing makinesi bir **fonksiyon** da hesaplayabiliyor: girdi şeritte, çıktı makine durduğunda şeritte kalan. İz, Ders 0'daki elle toplama algoritmasının ta kendisi: en sağa git (`sag`), sondan başa doğru elde ile 1'leri 0 yap (`elde`), ilk 0'ı 1'e çevir ve başa dön (`bitti`). `11111111 + 1`, şeridin **solunda** yeni bir hücre açılmasını gerektirdi: sonuç girdiden bir hane uzun, ve şerit sola doğru büyüdü.

**$a^n b^n c^n$.** Bir PDA'nın tanıyamadığı dil (Ders 14.6'nın tablosu): tek bir yığın, iki sayıyı birden karşılaştıramıyor. Turing makinesinin yöntemi çok mekanik: en soldaki işaretlenmemiş `a`'yı `A` yap, sağa gidip ilk işaretlenmemiş `b`'yi `B`, ilk `c`'yi `C` yap, başa dön ve tekrarla. `a`'lar bitince, geriye yalnızca işaretli `B`'ler ve `C`'ler kaldıysa kabul. Her turda kafa şeridin bir ucundan diğerine gidip dönüyor, ve $n$ tur var: $O(n^2)$ adım. Ölçüm tam olarak bunu gösteriyor: $n$ iki katına çıkınca adım sayısı ~4 katı (281, 1073, 4193, ... 262 913). Tek şeritli makinelerde böyle "ileri geri gidip işaretleme" algoritmaları tipik: kafa bir anda yalnızca bir yeri görebiliyor.

**Meşgul kunduzlar.** Boş bir şeritte başlayan, $n$ durumlu ve iki simgeli makineler arasında **sonunda duranlardan** en uzun çalışanı (ya da en çok 1 yazanı): Tibor Radó'nun 1962'de tanımladığı "busy beaver" fonksiyonu. 4 durumlu şampiyon 107 adımda 13 tane 1 yazıp duruyor. 5 durumlu şampiyon (Heiner Marxen ve Jürgen Buntrock, 1989) **47 176 870** adımda 4098 tane 1 yazıp duruyor: on kurallık bir makine, 47 milyon adım. Simülatörümüz bunu 0.15 saniyede çalıştırıyor.

5 durumlu bir makinenin bundan **daha uzun çalışıp sonunda duramayacağı**, 2024'te kanıtlandı: bbchallenge topluluğu 5 durumlu bütün makineleri (yaklaşık 88 milyon farklı makine) tek tek inceleyip ya durduklarını gösterdi ya da **hiç durmayacaklarını** ayrı ayrı kanıtladı, ve kanıt Coq ile biçimsel olarak doğrulandı. 6 durum için şampiyonun adım sayısı en az $10 \uparrow\uparrow 15$ (on'un kendi üssü olarak 15 kez yazılmış bir kule): fiziksel evrende yazılamayacak bir sayı. Meşgul kunduz fonksiyonu **hesaplanamaz**: herhangi bir hesaplanabilir fonksiyondan daha hızlı büyüyor. Neden böyle olduğunu Ders 14.11'de göreceğiz: onu hesaplayabilseydik, durma problemini çözebilirdik.

---

## 4. Ne kadar güçlü?

Turing makinesi çok ilkel görünüyor: tek bir şerit, tek bir kafa, bir adımda bir hücre. Daha güçlü görünen her değişikliğin onun gücüne **hiçbir şey** katmadığı kanıtlanmış:

| değişiklik | neden aynı güç |
| --- | --- |
| birden çok şerit | $k$ şeridi tek şeritte aralıklı hücrelerle tut; her adım $O(t)$ adımla taklit edilir: süre en fazla karesel artar |
| deterministik olmama | bütün hesaplama ağacını genişlik öncelikli gez (Ders 14.3'teki gibi, ama artık üstel zamanla) |
| iki boyutlu şerit, rastgele erişimli bellek | adresleri şeride yaz, adresi bulmak için şeridi tara |
| tek yönlü sonsuz şerit, yalnızca iki simge ($0, 1$) | kodlama |

Ve tersine: Turing makinesi, gerçek bir bilgisayarın yaptığı her şeyi yapabiliyor. Bunun en doğrudan kanıtı, yukarıdaki simülatörün kendisi: bir C programı, **herhangi bir** Turing makinesini (bir metin olarak) okuyup çalıştırabiliyor. Ters yönde, Turing makineleri de herhangi bir Turing makinesini çalıştırabiliyor:

> **Evrensel Turing makinesi** (Turing, 1936): girdisi bir makinenin tanımı $\langle M \rangle$ ve bir dizgi $w$ olan, ve $M$'nin $w$ üzerindeki çalışmasını **taklit eden** tek bir Turing makinesi $U$ vardır.

Bu, "program da veridir" fikrinin doğum yeri: von Neumann mimarisinin (Ders 7), yorumlayıcıların, derleyicilerin ve Ders 10.8'deki JIT'in kuramsal temeli. `tm_calistir`, bir evrensel makinenin C'deki hali: `ARTIR` ve `BB5` sabitleri programlar, `tm_calistir` onları çalıştıran makine. Faz 17–20'de derleyicileri, yorumlayıcıları ve kod üreticilerini yazarken yaptığımız şey de bu: bir programın tanımını veri olarak almak.

Ders 14.1'in bir sonucunu da burada yeniden okuyabiliriz: her Turing makinesi sonlu bir metinle (`BB5` gibi) tanımlanıyor, yani makineler, dizgiler gibi **sayılabilir**. Diller ise sayılamaz. Dolayısıyla **çoğu dil hiçbir Turing makinesi tarafından tanınamaz**.

### Church–Turing tezi

1936'da birbirinden bağımsız üç kişi, "algoritma" kavramını üç farklı biçimde tanımladı: Alonzo Church λ-hesabıyla (Faz 17), Kurt Gödel ve Jacques Herbrand özyinelemeli fonksiyonlarla, Alan Turing makinesiyle. Üçünün **tam olarak aynı** fonksiyon sınıfını tanımladığı kanıtlandı. O günden bu yana önerilen her makul hesaplama modeli (Post sistemleri, kayıt makineleri, hücresel otomatlar, bugünkü programlama dillerinin hepsi) de aynı sınıfa çıktı.

> **Church–Turing tezi**: sezgisel olarak "bir algoritmayla hesaplanabilen" her fonksiyon, bir Turing makinesi tarafından hesaplanabilir.

Bu bir teorem değil, bir **tez**: "sezgisel algoritma" biçimsel olarak tanımlanmadığı için kanıtlanamaz. Ama bütün kuramsal bilgisayar bilimi onun üzerine kurulu, ve doksan yıldır hiçbir karşı örnek bulunamadı. Kuantum bilgisayarlar bile tezin kapsamında: hesaplayabildikleri fonksiyonlar aynı, yalnızca bazılarını (iddiaya göre) çok daha **hızlı** hesaplıyorlar.

Tezin bir programcı için anlamı: C, Python, Haskell, bir Excel tablosu, ya da bir Turing makinesi arasında **neyin** hesaplanabileceği açısından hiçbir fark yok. Bir dil bu güce sahipse **Turing-tam** (Turing-complete) deniyor, ve şaşırtıcı derecede az şey yetiyor: C++'ın şablonları (Ders 13.20), CSS ile HTML'in bir bileşimi, Conway'in Hayat Oyunu, x86'nın yalnızca `mov` komutu Turing-tam. Bir derleyicinin bir dili çözümlemesinin neden zor olduğu da buradan geliyor: Turing-tam bir dilin programları hakkındaki ilginç soruların çoğu, Ders 14.11'de göreceğimiz gibi, **hiçbir** algoritma tarafından cevaplanamıyor.

---

## Alıştırmalar

**1** – İki ikili sayıyı toplayan bir Turing makinesi yaz: girdi `1011+110`, çıktı `10001`. (İpucu: sağdaki sayıdan 1 çıkar, soldakine 1 ekle, sağdaki 0 olana kadar tekrarla. Artırma makinesini alt yordam olarak kullan.) Kaç adım sürüyor? Okul toplamasıyla karşılaştır.

**2** – $\{ww : w \in \{a, b\}^*\}$ için bir makine yaz. (İpucu: önce ortayı bul: iki uçtan dönüşümlü olarak işaretleyerek. Sonra ilk yarının her harfini ikinci yarının karşılık gelen harfiyle karşılaştır.) Adım sayısının $O(n^2)$ olduğunu ölç.

**3** – Simülatöre bir **iki şeritli** makine desteği ekle (her kural iki okunan, iki yazılan simge ve iki yön). $a^nb^nc^n$'yi iki şeritle $O(n)$ adımda tanı. Tek şeritli makinenin $O(n^2)$'si ile karşılaştır: şerit sayısı karmaşıklığı neden değiştiriyor ama gücü değiştirmiyor?

**4** – 2 durumlu, 2 simgeli bütün makineleri (her durum ve simge için $2 \times 2 \times 3$ seçenek: yazılan simge, yön, sonraki durum ya da dur) üret ve her birini boş şeritte 1000 adım çalıştır. Duranların en uzun çalışanı kaç adım? (BB(2) = 6.) Durmayanların gerçekten hiç durmayacağını nasıl bilebilirsin?

**5** – Simülatörün kendisi bir C programı, ve bir C programı (yeterli bellekle) bir Turing makinesi kadar güçlü. Ama gerçek bir bilgisayarın belleği sonlu: 16 GB bellekli bir bilgisayar aslında bir **DFA** değil midir? Kaç durumlu? Bu bakış neden yararsız?

<details>
<summary>Cevaplar</summary>

**1** – Tekrarlı artırma ile $m + k$ toplamı, sağdaki $k$ sayısının **değeri** kadar tur sürüyor, her tur şeridin uzunluğu kadar adım: $O(k \cdot \log m)$, yani girdinin uzunluğunda **üstel**. Okul toplaması (her basamak çiftini bir kez işlemek), tek şeritte ileri geri gidip gelerek $O(n^2)$ adımda yapılabilir. Bir algoritmanın Turing makinesiyle yazılabilmesi, iyi yazıldığı anlamına gelmiyor.

**2** – Ortayı bulmak: en soldaki ve en sağdaki işaretlenmemiş harfleri dönüşümlü işaretle (küçük harfi büyüğe çevirerek); işaretler buluşunca orta bulundu (uzunluk tekse red). Sonra ilk yarının her harfini sırayla ikinci yarının karşılık gelen harfiyle karşılaştır. İki aşama da $O(n^2)$.

**3** – İkinci şerit bir sayaç ya da kopyalama alanı: `a`'ları ikinci şeride kopyala, sonra `b`'lerde ikinci şeritte sola, `c`'lerde sağa git. Her harf bir kez okunuyor: $O(n)$. Güç değişmiyor (iki şerit tek şeritte taklit edilebiliyor), ama taklit her adımı $O(n)$ adımla yapıyor: $O(n) \to O(n^2)$. Şerit sayısı karmaşıklığı polinom bir çarpanla değiştiriyor, hesaplanabilirliği değil. Karmaşıklık kuramının "P" sınıfı bu yüzden makine modelinden bağımsız: polinom çarpanlar polinom kalıyor.

**4** – $(2 \cdot 2 \cdot 3)^4 = 20736$ makine (bazıları simetrik olarak aynı). Duranların en uzunu 6 adım: BB(2) = 6, ve 4 tane 1 yazıyor. 1000 adımda durmayanların hiç durmayacağını genel olarak **bilemezsin** (Ders 14.11); ama 2 durumlu makineler için her birini elle ya da basit desenlerle (döngüye giren yapılandırma, hep sağa giden kafa) inceleyip kanıtlamak mümkün. bbchallenge'ın 5 durum için yaptığı tam olarak bu, ama 88 milyon makine için ve otomatik "kararlayıcılarla".

**5** – Evet: bellek ve yazmaçların bütün içeriği bir durum, yani yaklaşık $2^{16 \cdot 8 \cdot 2^{30}} = 2^{137438953472}$ durumlu bir DFA. Ama bu bakış hiçbir şey açıklamıyor: o kadar durumlu bir DFA'nın analizi imkânsız, ve programlar belleğin "sınırsız" olduğunu varsayarak yazılıyor (bellek bitince başka bir disk, başka bir makine eklenebiliyor). Bir programın **davranışı** hakkında düşünmenin doğru modeli Turing makinesi; ve Ders 14.6'daki gibi "sonlu bellekle şu yapılamaz" sonuçları, gerçek bilgisayarlar için de anlamlı sınırlar veriyor (yığın taşması, Ders 13.24, Alıştırma 1).

</details>

---

## Kaynaklar

- Alan M. Turing, "On Computable Numbers, with an Application to the Entscheidungsproblem", *Proceedings of the London Mathematical Society*, 2(42), 1936.
- Michael Sipser, *Introduction to the Theory of Computation* (3. baskı), Bölüm 3 ("The Church–Turing Thesis").
- Tibor Radó, "On Non-Computable Functions", *Bell System Technical Journal*, 41(3), 1962 (meşgul kunduz).
- The bbchallenge Collaboration, "Determination of the fifth Busy Beaver value", 2024 (bbchallenge.org; Coq ile doğrulanmış kanıt).
- Charles Petzold, *The Annotated Turing*, Wiley, 2008 (Turing'in makalesinin satır satır açıklaması).

**Sıradaki ders:** Kararsızlık. Durma probleminin hiçbir program tarafından çözülemeyeceğinin kanıtı, Rice teoremi, ve bir derleyicinin statik analizinin neden her zaman yaklaşık olmak zorunda olduğu.
