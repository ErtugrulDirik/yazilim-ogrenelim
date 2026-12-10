---
title: "19.5 E-graph veri yapısı"
description: "Yıkıcı yeniden yazmanın sorunu: bir kural uygulanınca eski terim kayboluyor ve (a * 2) / 2'nin a << 1 adımından sonra a'ya inemiyor olması; bir ifadenin bütün eşdeğer hallerini tek bir yapıda tutan e-graph: çocukları e-sınıf olan e-düğümler, Faz 8'deki union-find ile e-sınıf kimlikleri, Ders 19.2'deki hash-consing ile e-düğüm tekilliği; kongrüans değişmezi ve onu yeniden kurulumla onaran kongrüans kapanışı; C'de 150 satırlık bir çekirdek; f(f(f(a))) = a ve f⁵(a) = a'dan f(a) = a'nın çıkması; sabit katlamayı e-sınıf analizi olarak eklemek; döngülü e-graph'ların sonsuz terim temsil etmesi ve sekiz terimli bir toplamın 255 e-sınıf ve 6 058 e-düğümde 17 297 280 terimi tutması."
---

Ders 19.4'ün son bölümü bir sorunla bitti: kurallar **yıkıcı**. Bir kural uygulanınca eski terim kayboluyor; uygulanmasının iyi bir fikir olup olmadığı ancak sonradan anlaşılıyor. En küçük örnek, egg makalesinin (Willsey ve diğ., POPL 2021) açılış örneği:

```text
$ cat tek.txt
A * 2 -> A << 1
(A * B) / C -> A * (B / C)
A / A -> 1
A * 1 -> A
$ secici tek.txt '(a * 2) / 2'
girdi:  ((a * 2ull) / 2ull)
sonra:  ((a << 1ull) / 2ull)
  kural: A * 2 -> A << 1
```

`(a * 2) / 2`, `a`'ya eşit (işaretsiz tamsayılarda taşma olmadıkça; burada konu kuralların **sırası**; bu eşitliğin 64 bitlik tamsayılarda tam olarak ne zaman bozulduğunu Ders 19.23'te göreceğiz). Kurallar bunu göstermeye yetiyor: `(a * 2) / 2 → a * (2 / 2) → a * 1 → a`. Ama en içteki strateji önce `a * 2`'yi gördü, onu kaydırmaya çevirdi ve `(a << 1) / 2` için hiçbir kural kalmadı. Kural sırasını değiştirmek bu örneği düzeltir, başka bir örneği bozar. Faz 16'nın geçiş sırası problemi, Ders 19.4'ün `x + y * 7`'si ve burası aynı hastalık.

Çözüm fikri basit: **hiçbir şeyi silme**. Bir kural `a * 2 = a << 1` dediğinde, iki ifadeyi de tut ve **eşit** olduklarını kaydet. Sonra `(a * 2) / 2`'ye bakan kural, `a * 2`'nin hâlâ orada olduğunu görür. Bu fikrin veri yapısı **e-graph** (equality graph): Nelson ve Oppen'in (1980) kongrüans kapanışından doğdu, SMT çözücülerinde (Ders 19.8) kırk yıldır kullanılıyor ve egg ile birlikte kod üreticilerinin merkezine taşındı.

---

## 1. Yapı

Bir e-graph iki tür nesneden oluşuyor:

- **E-sınıf** (e-class): birbirine eşit olduğu bilinen ifadelerin kümesi. Ders 6.6'daki bir **denklik sınıfı**.
- **E-düğüm** (e-node): bir işlem ve argümanları; ama argümanlar ifadeler değil, **e-sınıflar**. `s0 * s1`, "`s0` sınıfındaki **herhangi** bir ifade çarpı `s1` sınıfındaki **herhangi** bir ifade" demek.

`(a * 2) / 2`'nin e-graph'ı, `a * 2 = a << 1` ve `a << 1 = a + a` eşitlikleri eklendikten sonra:

```text
$ ./egraf goster '(a * 2) / 2' 'a * 2 = a << 1' 'a << 1 = a + a'
  s0   { a }
  s1   { 2 }
  s2   { s0 * s1, s0 << s4, s0 + s0 }
  s3   { s2 / s1 }
  s4   { 1 }
7 e-dugum, 5 e-sinif; kok s3, temsil edilen terim sayisi 3
```

`s2` sınıfı üç ifadeyi birden tutuyor: `a * 2`, `a << 1` ve `a + a`. Kök `s3`'teki tek e-düğüm `s2 / s1` ise **üç** terimi birden temsil ediyor: `(a * 2) / 2`, `(a << 1) / 2`, `(a + a) / 2`. Bu, e-graph'ın gücünün kaynağı: bir e-düğüm, çocuk sınıflarındaki seçeneklerin **çarpımı** kadar terimi temsil ediyor. Birazdan bu sayının milyonlara, hatta sonsuza çıktığını göreceğiz.

Bir terim, kökten başlayıp her e-sınıfta bir e-düğüm seçerek elde ediliyor. Bu ders yapının kendisini kuruyor; Ders 19.6 kuralları otomatik uygulayıp en iyi terimi **seçiyor**.

## 2. İki parça: union-find ve hash-consing

E-graph iki tanıdık veri yapısının birleşimi.

**Union-find** (Ders 8.18) e-sınıf kimliklerini tutuyor. İki sınıfı birleştirmek bir `birlestir`, bir sınıfın güncel (kanonik) kimliğini bulmak bir `bul`. Yol kısaltma ve boyuta göre birleştirme sayesinde ikisi de neredeyse sabit zamanlı (ters Ackermann).

**Hash-consing** (Ders 19.2) aynı e-düğümün iki kez kurulmasını engelliyor. Anahtar, e-düğümün işlemi ve çocuklarının **kanonik** sınıf kimlikleri: `bul(a)`, `bul(b)`.

```c
/* ---- e-dugumler ve e-siniflar ---- */
#define EN_COK (1 << 20)
typedef struct { int op, a, b; uint64_t d; char ad[8]; int sinif, canli; } EDugum;
static EDugum D[EN_COK];
static int nd;
static int ebeveyn[EN_COK], boy[EN_COK];         /* union-find: e-sinif kimlikleri (Ders 8.18) */
static int sabit_var[EN_COK]; static uint64_t sabit_d[EN_COK];   /* e-sinif analizi: sinifin sabit degeri */
static int bul(int s) { if (s < 0) return s; while (ebeveyn[s] != s) { ebeveyn[s] = ebeveyn[ebeveyn[s]]; s = ebeveyn[s]; } return s; }

/* hash-cons: (op, bul(a), bul(b), d, ad) -> dugum */
#define HT (1 << 21)
static int ht[HT];
static unsigned anahtar(int op, int a, int b, uint64_t d, const char *ad) {
    unsigned h = op * 0x9E3779B1u ^ (unsigned)a * 0x85EBCA77u ^ (unsigned)b * 0xC2B2AE3Du ^ (unsigned)(d * 0x27D4EB2F165667C5ull >> 32);
    for (; *ad; ad++) h = h * 31 + (unsigned char)*ad;
    return h & (HT - 1);
}
static int ayni(EDugum *n, int op, int a, int b, uint64_t d, const char *ad) {
    return n->op == op && bul(n->a) == a && bul(n->b) == b && n->d == d && !strcmp(n->ad, ad);
}
static int ht_bul(int op, int a, int b, uint64_t d, const char *ad) {
    for (unsigned i = anahtar(op, a, b, d, ad);; i = (i + 1) & (HT - 1)) {
        if (!ht[i]) return -1;
        if (ayni(&D[ht[i] - 1], op, a, b, d, ad)) return ht[i] - 1;
    }
}
static void ht_koy(int n) {

    EDugum *x = &D[n];
    for (unsigned i = anahtar(x->op, bul(x->a), bul(x->b), x->d, x->ad);; i = (i + 1) & (HT - 1))
        if (!ht[i]) { ht[i] = n + 1; return; }
}
```

`ekle` önce aynı e-düğümün var olup olmadığına bakıyor; varsa onun sınıfını döndürüyor, yoksa yeni bir e-düğüm ve onu tek başına içeren yeni bir e-sınıf kuruyor. Sınıf kimliği olarak e-düğümün numarası kullanılıyor; böylece union-find dizileri e-düğüm dizisiyle aynı boyda.

```c
static int kirli;                                 /* birlestirme oldu, yeniden kurulum gerekiyor */
static int birlestir(int a, int b) {
    a = bul(a); b = bul(b);
    if (a == b) return 0;
    if (boy[a] < boy[b]) { int t = a; a = b; b = t; }
    ebeveyn[b] = a; boy[a] += boy[b];
    if (sabit_var[a] && sabit_var[b] && sabit_d[a] != sabit_d[b]) { fprintf(stderr, "celiski: %llu = %llu\n", (unsigned long long)sabit_d[a], (unsigned long long)sabit_d[b]); abort(); }
    if (sabit_var[b] && !sabit_var[a]) { sabit_var[a] = 1; sabit_d[a] = sabit_d[b]; }
    kirli = 1;
    return 1;
}

static int ekle(int op, int a, int b, uint64_t d, const char *ad) {
    if (a >= 0) a = bul(a);
    if (b >= 0) b = bul(b);
    if (!ad) ad = "";
    int n = ht_bul(op, a, b, d, ad);
    if (n >= 0) return bul(D[n].sinif);
    if (nd == EN_COK) { fprintf(stderr, "e-graph doldu\n"); exit(1); }
    n = nd++;
    D[n] = (EDugum){op, a, b, d, "", n, 1};
    snprintf(D[n].ad, sizeof D[n].ad, "%s", ad);
    ebeveyn[n] = n; boy[n] = 1;
    sabit_var[n] = op == SAB; sabit_d[n] = d;
    ht_koy(n);
    uint64_t r;                                   /* sabit katlama, analiz uzerinden */
    if (op != SAB && op != DEG && op != FONK && sabit_var[a] && (b < 0 || sabit_var[b]) &&
        katla(op, sabit_d[a], b >= 0 ? sabit_d[b] : 0, &r))
        birlestir(n, ekle(SAB, -1, -1, r, NULL));
    return bul(n);
}
```

(`sabit_var` ve `katla` 5. bölümde.)

## 3. Kongrüans

E-graph'ın tutması gereken iki değişmez (invariant) var:

1. **Hash-cons değişmezi:** aynı işlem ve aynı kanonik çocuklara sahip iki e-düğüm yok.
2. **Kongrüans değişmezi:** *a* ≡ *a′* ve *b* ≡ *b′* ise *f*(*a*, *b*) ≡ *f*(*a′*, *b′*). Eşit şeylere aynı işlemi uygulamak eşit sonuçlar verir.

İkincisi eşitliğin tanımından geliyor (Ders 6.6'da bir bağıntının işlemlerle uyumlu olması, Ders 6.23'te halka kongrüansları). Önemli olan, `birlestir`'in onu **bozabilmesi**. `(a * 4) + (b * 4)` ifadesini ekleyip sonra `a = b` dediğimizi düşünelim. `a * 4` ve `b * 4` iki ayrı e-düğüm, iki ayrı sınıfta. `a` ile `b`'nin sınıfları birleşince bu iki e-düğümün kanonik anahtarı aynı oluyor (`s0 * s1`); kongrüans, sınıflarının da birleşmesini gerektiriyor. O birleşme de üst katlarda yeni eşitlikler doğurabilir. Bu zinciri izleyen işlem **kongrüans kapanışı** (congruence closure).

Burada en basit haliyle yapılıyor: bütün e-düğümleri kanonik anahtarlarıyla hash tablosuna yeniden yerleştir; iki e-düğüm aynı anahtara düşerse sınıflarını birleştir ve ikinciyi sil; hiçbir birleşme olmayana kadar tekrarla:

```c
/* ---- yeniden kurulum: kongruans kapanisi ---- */
static int *uye, *uye_bas;                        /* sinif -> uye dugumler (sayarak siralama) */
static void yeniden_kur(void) {
    int degisti = 1;
    while (degisti) {
        degisti = 0;
        memset(ht, 0, sizeof ht);
        int n0 = nd;
        for (int n = 0; n < n0; n++) {
            EDugum *x = &D[n];
            if (!x->canli) continue;
            if (x->a >= 0) x->a = bul(x->a);
            if (x->b >= 0) x->b = bul(x->b);
            int m = ht_bul(x->op, x->a, x->b, x->d, x->ad);
            if (m >= 0) {                         /* ayni cocuklu iki dugum: siniflari ayni olmali */
                if (birlestir(D[m].sinif, x->sinif)) degisti = 1;
                x->canli = 0;
                continue;
            }
            ht_koy(n);
            uint64_t r;
            int s = bul(x->sinif);
            if (!sabit_var[s] && x->op != SAB && x->op != DEG && x->op != FONK && sabit_var[bul(x->a)] &&
                (x->b < 0 || sabit_var[bul(x->b)]) && katla(x->op, sabit_d[bul(x->a)], x->b >= 0 ? sabit_d[bul(x->b)] : 0, &r)) {
                birlestir(s, ekle(SAB, -1, -1, r, NULL)); degisti = 1;
            }
        }
    }
    kirli = 0;
```

Her tur bütün e-düğümleri gezdiği için bu O(*n*) bir tur; birleşmeler zincirlendikçe tur sayısı artıyor. Downey, Sethi ve Tarjan'ın (1980) algoritması her sınıf için onu kullanan e-düğümlerin listesini (**ebeveyn listesi**) tutup yalnızca etkilenen e-düğümlere bakıyor ve O(*n* log *n*)'de bitiyor. egg'in katkılarından biri, yeniden kurulumu her birleşmeden sonra değil, bir grup birleşmenin **sonunda** yapmak (deferred rebuilding): kurallar yüzlerce birleşme ürettiğinde kongrüans bir kez onarılıyor. Burada da öyle: `birlestir` yalnızca `kirli` bayrağını kaldırıyor; onarım ancak `yeniden_kur` çağrılınca yapılıyor. Yeniden kurulum aynı zamanda her sınıfın üye e-düğümlerini bir dizi halinde topluyor (Ders 9.7'deki sayarak sıralama); Ders 19.6'nın eşleştiricisi sınıfları bu listeler üzerinden geziyor.

```text
$ ./egraf goster '(a * 4) + (b * 4)' 'a = b'
  s0   { a, b }
  s1   { 4 }
  s2   { s0 * s1 }
  s5   { s2 + s2 }
5 e-dugum, 4 e-sinif; kok s5, temsil edilen terim sayisi 4
```

Yalnızca `a = b` dedik; `a * 4` ile `b * 4` kongrüansla tek bir e-düğüme indi, toplam `s2 + s2` oldu. Dört terim: `a * 4 + a * 4`, `a * 4 + b * 4`, `b * 4 + a * 4`, `b * 4 + b * 4`.

Kongrüans kapanışının klasik sınavı, Nelson–Oppen'in örneği:

```text
$ ./egraf goster 'f(a)' 'f(f(f(a))) = a' 'f(f(f(f(f(a))))) = a'
  s3   { a, f(s3) }
2 e-dugum, 1 e-sinif; kok s3, temsil edilen terim sayisi inf
```

`f` yorumlanmamış bir fonksiyon: hakkında eşitlik dışında hiçbir şey bilinmiyor. f³(a) = a ve f⁵(a) = a'dan f(a) = a çıkıyor: f⁵(a) = f²(f³(a)) = f²(a) = a, sonra f³(a) = f(f²(a)) = f(a) = a. Kongrüans kapanışı bu ispatı hiç "düşünmeden" buldu: altı e-düğüm iki kongrüans turunda tek bir sınıfa çöktü. Sonuçta `s3` sınıfı `a` ve `f(s3)` e-düğümlerini tutuyor, yani **kendisini** içeriyor: `a`, `f(a)`, `f(f(a))`, ... sonsuz sayıda terimin hepsi bu sınıfta. Sonlu bir yapı, sonsuz sayıda eşit terimi tutuyor. SMT çözücüleri yorumlanmamış fonksiyonlar teorisine (EUF) tam olarak bu algoritmayla karar veriyor (Ders 19.8).

## 4. Kaç terim?

`terim_sayisi`, bir sınıfın temsil ettiği terim sayısını sabit nokta yinelemesiyle hesaplıyor: bir e-düğüm çocuk sınıflarının terim sayılarının çarpımı kadar, bir sınıf üye e-düğümlerinin toplamı kadar terim temsil ediyor. Döngülü bir e-graph'ta yineleme durmuyor ve sonuç sonsuz.

```c
/* bir sinifin temsil ettigi terim sayisi (donguluyse sonsuz) */
static double terim_sayisi(int kok) {
    double *t = calloc(nd, sizeof *t);
    int tur = 0, degisti = 1;
    for (; degisti && tur <= nd; tur++) {
        degisti = 0;
        for (int s = 0; s < nd; s++) {
            if (ebeveyn[s] != s) continue;
            double top = 0;
            for (int i = uye_bas[s]; i < uye_bas[s + 1]; i++) {
                EDugum *x = &D[uye[i]];
                double c = 1;
                if (x->a >= 0) c *= t[bul(x->a)];
                if (x->b >= 0) c *= t[bul(x->b)];
                top += c;
            }
            if (top > 1e300) top = 1e300;
            if (top != t[s]) { t[s] = top; degisti = 1; }
        }
    }
    double r = degisti || t[bul(kok)] >= 1e300 ? 1.0 / 0.0 : t[bul(kok)];
    free(t);
    return r;
}
```

Bu sayının ne kadar hızlı büyüdüğünü görmek için Ders 19.6'dan bir ön sonuç: *n* terimli bir toplama değişmelilik ve birleşmelilik kurallarının **bütün** sonuçları eklendiğinde:

| *n* | e-sınıf | e-düğüm | temsil edilen terim |
| --- | --- | --- | --- |
| 2 | 3 | 4 | 2 |
| 3 | 7 | 15 | 12 |
| 4 | 15 | 54 | 120 |
| 5 | 31 | 185 | 1 680 |
| 6 | 63 | 608 | 30 240 |
| 7 | 127 | 1 939 | 665 280 |
| 8 | 255 | 6 058 | 17 297 280 |

Sınıf sayısı tam olarak 2ⁿ − 1: terimlerin boş olmayan her alt kümesinin toplamı bir sınıf (`a + c + d` sınıfı, o üç terimin bütün sıralama ve parantezlemelerini tutuyor). E-düğüm sayısı 3ⁿ − 2ⁿ⁺¹ + 1 + *n*: her alt küme, iki boş olmayan parçaya bölünme yolu kadar `+` e-düğümü taşıyor. Temsil edilen terim sayısı (2*n* − 2)! / (*n* − 1)!: *n* etiketli yapraklı ikili ağaçların sayısı (Ders 6.16'daki Catalan sayılarının *n*! ile çarpımı). Sekiz terimde 17 milyon terim, altı bin e-düğümde. Faz 12'deki gibi her terimi ayrı tutsaydık bu imkânsızdı; e-graph ortak alt terimleri **sınıf düzeyinde** paylaşarak üstel bir sıkıştırma yapıyor.

Üstel sıkıştırma da yine üstel: 3ⁿ büyüyor. Birleşmeli-değişmeli işlemler e-graph'ların bilinen zayıf noktası; Ders 19.6'da bu patlamanın bedelini göreceğiz.

## 5. E-sınıf analizi

`(3 + 5) * x`'in e-graph'ı:

```text
$ ./egraf goster '(3 + 5) * x'
  s0   { 3 }
  s1   { 5 }
  s2   { s0 + s1, 8 }
  s4   { x }
  s5   { s2 * s4 }
6 e-dugum, 5 e-sinif; kok s5, temsil edilen terim sayisi 2
```

`3 + 5` ile `8` aynı sınıfta, ama kimse `3 + 5 = 8` dememişti. Sabit katlama bir kural olarak yazılamazdı: `K + M -> ...` için sağ tarafta toplamı hesaplayan bir işlem gerekirdi ve her sabit çifti için ayrı bir kural olurdu. Bunun yerine her e-sınıf bir **analiz değeri** taşıyor: sınıfın sabit bir değeri olup olmadığı (`sabit_var`, `sabit_d`). Bir e-düğüm eklenirken çocuklarının sınıflarının sabit değerleri varsa sonuç hesaplanıp bir sabit e-düğümüyle birleştiriliyor; iki sınıf birleşirken analiz değerleri de birleşiyor.

egg bu fikri genelleştiriyor (**e-class analysis**): her sınıfın bir kafes (Ders 6.8) değeri var, e-düğüm eklenince çocukların değerlerinden bir değer hesaplanıyor (`make`), birleşmede iki değer kafesin birleşim işlemiyle birleşiyor (`merge`), değer değişince sınıfa yeni e-düğümler eklenebiliyor (`modify`). Sabit katlama, aralık analizi (Ders 17.19'daki soyut yorumlama), tip bilgisi, "bu ifade sıfır olabilir mi" bilgisi hep bu çerçevede yazılabiliyor. Faz 17'deki soyut yorumlamanın e-graph üzerindeki hali.

Bir güvenlik ağı da var: iki sınıf birleşirken ikisinin de sabit değeri varsa ve değerler farklıysa, e-graph bir **çelişki** içeriyor demektir; bu ancak yanlış bir kuralın uygulanmasıyla olabilir. `birlestir` bu durumda programı durduruyor. Bu ders yazılırken bir eşleştirici hatası `0 = 16` çelişkisini doğurdu ve bu denetim sayesinde hemen bulundu.

---

## Alıştırmalar

**1** – `./egraf goster 'f(a, b)' 'a = c' 'b = d'` ile `f(c, d)`'nin aynı sınıfa düştüğünü göstermek için ne eklemelisin? Neden?

**2** – `(x + y) * (x + z)` ifadesini ekleyip `y = z` dersen kaç e-sınıf kalır? `x + y` ve `x + z` neden birleşir?

**3** – 4. bölümdeki tabloda *n* = 3 için 15 e-düğümü tek tek say: üç yaprak ve 12 `+` e-düğümü hangileri?

**4** – `goster` kipinde `a = 2` ve `b = 3` eşitliklerini verip `a + b`'yi eklersen ne olur? Peki `a = 2` ve `a = 3` dersen?

<details>
<summary>Cevaplar</summary>

**1** – `f(c, d)`'yi de **eklemek** gerekiyor: `./egraf goster 'f(a, b)' 'a = c' 'b = d' 'f(c, d) = f(c, d)'`. E-graph yalnızca içine eklenmiş terimler hakkında konuşuyor; `f(c, d)` hiç eklenmediyse temsil edilmiyor. Eklenince kanonik anahtarı `f(bul(c), bul(d)) = f(bul(a), bul(b))` olduğu için hash-cons onu mevcut e-düğüme götürüyor.

**2** – `x`, `{y, z}`, `x + y` (artık `x + z` ile aynı e-düğüm) ve çarpım: 4 e-sınıf. `y` ile `z` aynı sınıfa girince `x + y` ve `x + z`'nin kanonik anahtarları aynı oluyor ve yeniden kurulum onları kongrüansla birleştiriyor. Çarpım da `s2 * s2` oluyor (yukarıdaki `(a * 4) + (b * 4)` örneğinin benzeri).

**3** – Yapraklar `a`, `b`, `c`. İki elemanlı alt kümeler `{a, b}`, `{a, c}`, `{b, c}`: her biri iki e-düğüm (`a + b`, `b + a`, ...), toplam 6. Üç elemanlı küme `{a, b, c}`: üç şekilde bir eleman ve bir çift olarak bölünüyor, her bölünme iki sırayla: 6 e-düğüm (`s_a + s_bc`, `s_bc + s_a`, ...). 3 + 6 + 6 = 15.

**4** – İlk durumda `a` sınıfı `{a, 2}`, `b` sınıfı `{b, 3}` olur; `a + b` eklenince analiz iki çocuğun da sabit olduğunu görüp `5`'i ekler ve aynı sınıfa koyar. İkinci durumda `2` ve `3` aynı sınıfa düşmeye çalışır: `birlestir` `celiski: 2 = 3` yazıp durur. Bir e-graph'ta çelişki, eklenen eşitliklerin tutarsız olduğunun ispatı: SMT çözücülerinin "unsat" cevabının e-graph tarafındaki hali.

</details>

---

## Kaynaklar

- Max Willsey, Chandrakana Nandi, Yisu Remy Wang, Oliver Flatt, Zachary Tatlock ve Pavel Panchekha, "egg: Fast and Extensible Equality Saturation", *POPL* 2021.
- Greg Nelson ve Derek C. Oppen, "Fast Decision Procedures Based on Congruence Closure", *Journal of the ACM* 27(2), 1980.
- Peter J. Downey, Ravi Sethi ve Robert Endre Tarjan, "Variations on the Common Subexpression Problem", *Journal of the ACM* 27(4), 1980.
- Robert Nieuwenhuis ve Albert Oliveras, "Fast Congruence Closure and Extensions", *Information and Computation* 205(4), 2007.
- Charles Gregory Nelson, *Techniques for Program Verification*, doktora tezi, Stanford, 1980 (e-graph adının kaynağı).

**Sıradaki ders:** Eşitlik doygunluğu. Bütün kuralları aynı anda uygulamak (e-eşleştirme), doygunluğa kadar tekrarlamak ve maliyet fonksiyonuyla en iyi programı çıkarmak; `(a * 2) / 2`'nin sırasız olarak `a`'ya inmesi ve doygunluğun bedeli.

