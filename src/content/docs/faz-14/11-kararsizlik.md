---
title: "14.11 Kararsızlık"
description: "Hiçbir programın çözemediği bir soru: durma probleminin tanımı ve köşegen kanıtı; dört 'durur_mu' adayını (hep evet, hep hayır, 1000 ve 1001 adım dene) kendi tersini yapan programla yanıltan bir C programı; tanınabilir ama karar verilemez diller ve HALT'ın tümleyeni; Goldbach (10⁸'e kadar) ve Collatz (10⁷'ye kadar) aramaları ve meşgul kunduzun hesaplanamazlığı; indirgeme, 'merhaba yazar mı?' dönüşümü ve Rice teoremi; üç cevaplı, sağlam bir durma çözümleyicisi: 3 durumlu 16 777 216 makinenin 975 120'si için 'bilmiyorum', adım sınırını 100'den 10 000'e çıkarmak bunu değiştirmiyor, yeni bir kanıt kuralı 589 484'e indiriyor; Clang'ın uyarılarında yanlış alarm ve kaçırma örnekleri, ve statik analizin neden hep yaklaşık olduğu."
---

Ders 14.10'un sonunda Turing makinesinin bilinen her hesaplama modeli kadar güçlü olduğunu gördük. Bu dersin konusu, bu gücün **sınırı**: tam olarak tanımlanmış, cevabı her girdi için ya "evet" ya "hayır" olan, ama **hiçbir** programın doğru cevaplayamadığı sorular. İlki ve en ünlüsü Turing'in 1936 makalesinde: bir program verilen bir girdide durur mu?

Bu soyut bir merak değil. Bir derleyicinin "bu değişken atanmadan kullanılabilir mi?", "bu kod hiç çalışır mı?", "bu işaretçi NULL olabilir mi?" sorularının hepsi, bu dersin sonunda göreceğimiz gibi, durma probleminin kılık değiştirmiş halleri. Bu yüzden her statik analiz aracı ya bazı hataları **kaçırıyor**, ya bazı doğru programlar için **yanlış alarm** veriyor, ya da bazen "**bilmiyorum**" diyor. Üçünden birini seçmek zorunda.

---

## 1. Durma problemi

Ders 14.10'daki ayrımı hatırlayalım: bir dil, her girdide **duran** ve doğru cevabı veren bir makine varsa **karar verilebilir**; dildeki her dizgiyi kabul eden (ama dışındakilerde sonsuza kadar çalışabilen) bir makine varsa **tanınabilir**. Durma problemi bir dil olarak:

$$\text{HALT} = \{ \langle M, w \rangle : M \text{ bir Turing makinesi ve } M,\ w \text{ üzerinde durur} \}$$

$\langle M, w \rangle$, makinenin ve girdinin bir dizgi olarak kodlanması: Ders 14.10'daki `BB5` sabiti gibi bir metin, artı girdi.

HALT **tanınabilir**: Ders 14.10'daki simülatör (bir evrensel makine) $M$'yi $w$ üzerinde çalıştırır, durursa kabul eder. $M$ durmuyorsa simülatör de durmaz, ki bu bir tanıyıcı için sorun değil. Soru, her girdide **duran** bir makinenin olup olmadığı: "$M$ durmayacak" cevabını da sonlu zamanda verebilen bir `durur_mu`.

> **Teorem** (Turing, 1936). HALT karar verilebilir değildir.

### Köşegen kanıtı

Varsayalım ki her $\langle M, w \rangle$ için duran ve doğru cevap veren bir $H$ makinesi var:

$$H(\langle M, w \rangle) = \begin{cases} \text{evet} & M,\ w \text{ üzerinde durursa} \\ \text{hayır} & \text{durmazsa} \end{cases}$$

$H$'yi kullanan yeni bir makine $D$ kuralım. $D$'nin girdisi bir makinenin tanımı $\langle M \rangle$:

1. $H$'ye $\langle M, \langle M \rangle \rangle$'yi sor: "$M$, **kendi tanımı** üzerinde durur mu?"
2. $H$ "evet" derse sonsuz döngüye gir. "Hayır" derse dur.

$D$ de bir makine, yani bir tanımı var: $\langle D \rangle$. $D$'yi kendi tanımı üzerinde çalıştıralım:

- $D(\langle D \rangle)$ durursa: o zaman $H(\langle D, \langle D \rangle \rangle)$ "evet" demiş olmalı, ve $D$ adım 2'de **sonsuz döngüye** girmiş olmalı. Çelişki.
- $D(\langle D \rangle)$ durmazsa: o zaman $H$ "hayır" demiş olmalı, ve $D$ adım 2'de **durmuş** olmalı. Çelişki.

İki durum da imkânsız, dolayısıyla $H$ yok. $\blacksquare$

Bu, Ders 14.1'in 5. alıştırmasındaki Cantor köşegeninin ta kendisi. Bütün makineleri satırlara, bütün makine tanımlarını sütunlara yazalım; $(i, j)$ hücresinde "$M_i$, $\langle M_j \rangle$ üzerinde durur mu?" olsun:

|  | $\langle M_1 \rangle$ | $\langle M_2 \rangle$ | $\langle M_3 \rangle$ | $\langle M_4 \rangle$ | $\cdots$ |
|---|---|---|---|---|---|
| $M_1$ | **durur** | durmaz | durur | durur | |
| $M_2$ | durmaz | **durmaz** | durur | durmaz | |
| $M_3$ | durur | durur | **durur** | durmaz | |
| $M_4$ | durmaz | durur | durmaz | **durmaz** | |
| $\vdots$ | | | | | $\ddots$ |
| $D$ | durmaz | durur | durmaz | durur | ? |

$D$'nin satırı köşegenin **tersi**: $D$, her $M_i$'den $\langle M_i \rangle$ sütununda ayrılıyor. Dolayısıyla $D$ listedeki hiçbir makine olamaz. Ama $H$ varsa $D$ bir makine, ve her makine listede. Listede olmayan bir makine çelişkisi, $H$'nin var olduğu varsayımından geliyor.

Kanıtın kullandığı tek şey, programların **kendi tanımlarını veri olarak alabilmesi**. Ders 14.10'da Turing makinelerini evrensel yapan özellik, onları sınırlayan özellikle aynı.

### Kanıtı çalıştırmak

Kanıt "her $H$ yanılır" diyor. Bunu somut adaylarla görebiliriz. Aşağıdaki programda dört `durur_mu` adayı var: hiç düşünmeden "evet" diyen, hiç düşünmeden "hayır" diyen, ve programı belirli sayıda adım çalıştırıp "o sürede bittiyse durur" diyen iki aday. Programlar her adımda `adim()` çağırıyor; bir denemenin bütçesi bitince `longjmp` ile denemenin başına dönülüyor. (`ters` kendi içinde de bir deneme başlattığı için denemeler iç içe giriyor; içteki deneme dıştakinin kalan bütçesini paylaşıyor.)

`ters` programı kanıttaki $D$: adaya "ben kendi tanımım üzerinde durur muyum?" diye soruyor ve tersini yapıyor. C'de bir fonksiyonun "tanımı" olarak adresini kullanıyoruz.

```c
/* kosegen.c: "durur_mu" icin dort aday, ve her birini yanilan "ters" programi.
   Programlar her adimda adim() cagiriyor; bir deneme butcesi bitince longjmp ile disari cikiliyor. */
#include <setjmp.h>
#include <stdio.h>

typedef void (*Program)(void *girdi);
typedef int (*Karar)(Program p, void *girdi);    /* 1: durur, 0: durmaz */

static jmp_buf *cikis;               /* en icteki denemenin cikis noktasi */
static long butce = -1;              /* -1: hicbir denemenin icinde degiliz */
static jmp_buf gozlem_cikis;
static long gozlem;                  /* deneme disindaki adimlar (gozlemci icin) */
enum { GOZLEM_SINIRI = 100000000 };

static void adim(void) {
    if (butce >= 0) { if (butce-- == 0) longjmp(*cikis, 1); }
    else if (++gozlem > GOZLEM_SINIRI) longjmp(gozlem_cikis, 1);
}

/* Aday 1 ve 2: hicbir sey denemeden cevap verenler. */
static int hep_evet(Program p, void *g)  { (void)p; (void)g; return 1; }
static int hep_hayir(Program p, void *g) { (void)p; (void)g; return 0; }

/* Aday 3 ve 4: programi en fazla N adim calistir; o surede biterse "durur" de.
   Ic ice denemeler distakinin butcesini paylasir (icteki daha fazla zaman alamaz). */
static int dene(Program p, void *g, long n) {
    jmp_buf j, *eski = cikis;
    long dis = butce;
    if (butce < 0 || butce > n) butce = n;
    int sonuc;
    if (setjmp(j) == 0) { cikis = &j; p(g); sonuc = 1; }
    else sonuc = 0;
    cikis = eski;
    butce = dis < 0 ? -1 : (butce < 0 ? 0 : butce);
    return sonuc;
}
static int dene_1000(Program p, void *g) { return dene(p, g, 1000); }
static int dene_1001(Program p, void *g) { return dene(p, g, 1001); }

/* Kosegen: adaya kendisi hakkinda soru sor, ve tersini yap. */
static Karar aday;
static int derinlik, en_derin;
static void ters(void *girdi) {
    if (++derinlik > en_derin) en_derin = derinlik;
    adim();
    Program p = (Program)girdi;
    if (aday(p, girdi)) for (;;) adim();     /* "durur" dediysen: sonsuza kadar don */
    derinlik--;                              /* "durmaz" dediysen: hemen dur */
}

/* Gercekte ne oluyor: deneme disinda 10^8 adim calistir. */
static int gozle(Program p, void *g) {
    gozlem = 0; derinlik = 0;
    if (setjmp(gozlem_cikis) == 0) { p(g); return 1; }
    return 0;
}

int main(void) {
    struct { const char *ad; Karar k; } adaylar[] = {
        {"hep_evet", hep_evet}, {"hep_hayir", hep_hayir},
        {"dene_1000", dene_1000}, {"dene_1001", dene_1001},
    };
    printf("%-10s  %-12s  %-26s  %s\n", "aday", "ters(ters)?", "ters(ters) gercekte", "ic ice deneme");
    for (int i = 0; i < 4; i++) {
        aday = adaylar[i].k;
        derinlik = en_derin = 0;
        int karar = aday(ters, (void *)ters);
        int d = en_derin;
        int gercek = gozle(ters, (void *)ters);
        printf("%-10s  %-12s  %-26s  %-4d  %s\n", adaylar[i].ad, karar ? "durur" : "durmaz",
               gercek ? "durdu" : "10^8 adimda durmadi", d,
               karar == gercek ? "dogru" : "YANLIS");
    }
}
```

```
$ clang -std=c23 -O2 -Wall -Wextra -o kosegen kosegen.c && ./kosegen
aday        ters(ters)?   ters(ters) gercekte         ic ice deneme
hep_evet    durur         10^8 adimda durmadi         0     YANLIS
hep_hayir   durmaz        durdu                       0     YANLIS
dene_1000   durmaz        durdu                       1001  YANLIS
dene_1001   durur         10^8 adimda durmadi         1002  YANLIS
```

Dört aday da, kendi `ters`'i hakkında yanılıyor. İlk ikisi şaşırtıcı değil. Son ikisi daha öğretici: 1000 adım deneyen adayın bütçesi iç içe 1001 `ters` çağrısından sonra tükeniyor ve aday "durmaz" diyor, oysa `ters` bu cevabı alınca hemen duruyor. Bütçeyi 1 artırınca iç içe denemelerin sayısının tek-çiftliği değişiyor, cevap "durur"a dönüyor, ve `ters` bu sefer sonsuz döngüye giriyor. Adım sınırı ne olursa olsun, `ters` adayın cevabını okuyup tersini yaptığı için aday yanılmaya **mahkûm**. Daha akıllı bir aday yazmak işe yaramaz: aday ne kadar akıllı olursa olsun, ona karşı yazılan `ters` onu yanıltır.

(Gözlem sütunundaki "$10^8$ adımda durmadı" kendi başına bir kanıt değil; ama burada `ters`'in kaynak kodunu okuyarak `for (;;) adim();` döngüsüne girdiğini görüyoruz.)

---

## 2. Tanınabilir ama karar verilemez

HALT tanınabilir ama karar verilemez. Tümleyeni $\overline{\text{HALT}}$ (durmayan makine-girdi çiftleri) ise **tanınabilir bile değil**. Nedeni basit bir gözlem:

> **Teorem.** Bir dil karar verilebilirdir ancak ve ancak hem kendisi hem tümleyeni tanınabilirse.

Bir yönü açık: karar vericinin cevabını ters çevirirsen tümleyenin karar vericisi. Öbür yönde, $L$ için tanıyıcı $T_1$ ve $\overline{L}$ için tanıyıcı $T_2$ varsa, ikisini **dönüşümlü** birer adım çalıştır. Her $w$ ya $L$'de ya $\overline{L}$'de, dolayısıyla ikisinden biri sonlu adımda kabul eder; hangisinin kabul ettiğine bakıp cevap ver. HALT tanınabilir ve karar verilemez olduğuna göre, $\overline{\text{HALT}}$ tanınabilir olamaz.

Bir programcı için anlamı: "bu program durur" iddiasının bir **kanıtı** var (programı çalıştır ve dur). "Bu program durmaz" iddiasının ise genel olarak böyle bir mekanik kanıtı yok: her seferinde yeni bir akıl yürütme gerekiyor.

### Neden önemli: açık problemler

Bir `durur_mu` olsaydı matematiğin çözülmemiş birçok problemi bir öğleden sonra çözülürdü. Goldbach sanısı (1742): 2'den büyük her çift sayı iki asalın toplamıdır. Şu döngü bir karşı örnek **bulursa** duruyor:

```c
for (n = 4; ; n += 2) if (iki_asalin_toplami_degil(n)) return n;
```

Bu döngü durur mu? Cevabı bilen, Goldbach sanısının doğru olup olmadığını biliyor. Collatz sanısı (1937) da benzer: $n$ tekse $3n + 1$, çiftse $n / 2$; her $n$'den 1'e varılır mı? Collatz döngüsünün her $n$ için durup durmadığını kimse bilmiyor. İkisini de sınırlı olarak çalıştırabiliriz:

```c
/* acik.c: durup durmadiklarini kimsenin bilmedigi iki kisa program, sinirli olarak calistirildi. */
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

/* Goldbach: 4'ten buyuk her cift sayi iki asalin toplami mi? Bu dongu bir karsi ornek bulursa durur. */
static long goldbach_ara(long sinir, long *en_kotu, long *en_kotu_p) {
    char *bilesik = calloc(sinir + 1, 1);
    for (long i = 2; i * i <= sinir; i++)
        if (!bilesik[i]) for (long j = i * i; j <= sinir; j += i) bilesik[j] = 1;
    *en_kotu = *en_kotu_p = 0;
    for (long n = 4; n <= sinir; n += 2) {
        long p = 2;
        while (p <= n / 2 && (bilesik[p] || bilesik[n - p])) p++;
        if (p > n / 2) { free(bilesik); return n; }          /* karsi ornek: DUR */
        if (p > *en_kotu_p) { *en_kotu_p = p; *en_kotu = n; }
    }
    free(bilesik);
    return 0;
}

/* Collatz: n tekse 3n+1, ciftse n/2; her n icin 1'e varilir mi? */
static long collatz_adim(unsigned long n) {
    long a = 0;
    while (n != 1) { n = (n & 1) ? 3 * n + 1 : n / 2; a++; }
    return a;
}

int main(void) {
    clock_t t = clock();
    long kotu, kotu_p, k = goldbach_ara(100000000, &kotu, &kotu_p);
    printf("Goldbach, 10^8'e kadar: %s; en buyuk 'en kucuk asal' %ld (n = %ld = %ld + %ld), %.1f s\n",
           k ? "KARSI ORNEK" : "karsi ornek yok", kotu_p, kotu, kotu_p, kotu - kotu_p,
           (double)(clock() - t) / CLOCKS_PER_SEC);
    t = clock();
    long en = 0; unsigned long en_n = 0;
    for (unsigned long n = 1; n <= 10000000; n++) {
        long a = collatz_adim(n);
        if (a > en) { en = a; en_n = n; }
    }
    printf("Collatz, 10^7'ye kadar: hepsi 1'e vardi; en uzunu n = %lu, %ld adim, %.1f s\n",
           en_n, en, (double)(clock() - t) / CLOCKS_PER_SEC);
}
```

```
$ clang -std=c23 -O2 -o acik acik.c && ./acik
Goldbach, 10^8'e kadar: karsi ornek yok; en buyuk 'en kucuk asal' 1093 (n = 60119912 = 1093 + 60118819), 1.2 s
Collatz, 10^7'ye kadar: hepsi 1'e vardi; en uzunu n = 8400511, 685 adim, 1.5 s
```

$10^8$'e kadar her çift sayının bir Goldbach ayrışımı var, ve en kötü durumda bile en küçük asal 1093 (60 119 912 için). Collatz'da $10^7$'nin altındaki en uzun yol 8 400 511'den başlıyor ve 685 adım sürüyor. Bu sayılar daha büyük sınırlarla (Goldbach için $4 \cdot 10^{18}$, Collatz için $2^{68}$'e kadar) bilgisayarla doğrulandı, ama iki sanı da kanıtlanmadı. Hiçbir sonlu arama, "durmaz" demeye yetmiyor.

### Meşgul kunduz hesaplanamaz

Ders 14.10'da BB(5) = 47 176 870'i gördük. $n \mapsto \text{BB}(n)$ fonksiyonu **hesaplanamaz**: onu hesaplayan bir program olsaydı, $n$ durumlu bir makinenin boş şeritte durup durmadığına şöyle karar verirdik: makineyi BB($n$) adım çalıştır; o sürede durmadıysa hiç durmayacak (çünkü BB($n$), duran $n$ durumlu makinelerin **en uzun** çalışma süresi). Bu, boş şeritte durma problemini çözer, ki o da karar verilemez (Alıştırma 2'deki indirgemeyle). Daha güçlüsü: BB, **her** hesaplanabilir fonksiyondan eninde sonunda daha hızlı büyüyor. BB(6)'nın $10 \uparrow\uparrow 15$'ten büyük olduğu biliniyor; ve matematiğin standart aksiyomları (ZFC küme kuramı) tutarlıysa durmayan, ama bunun ZFC içinde kanıtlanamadığı makineler kuruldu: Yedidia ve Aaronson'un 2016'daki makinesi 7918 durumluydu, sonraki çalışmalar bunu 748'e indirdi. Dolayısıyla BB(748)'in değeri, matematiğin standart aksiyomlarıyla **kanıtlanamaz**.

---

## 3. İndirgeme ve Rice teoremi

Durma problemi bir kez karar verilemez olarak kanıtlanınca, başka problemler için yeni bir köşegen kurmak gerekmiyor. **İndirgeme** yetiyor: "$B$'yi çözen bir program olsaydı, onu kullanarak HALT'ı çözerdim" göstermek, $B$'nin de karar verilemez olduğunu kanıtlıyor.

Örnek bir soru: "Bu program bir noktada `merhaba` yazar mı?" Hiçbir şey yazmayan bir $P$ programını ve bir $w$ girdisini alıp şu programı **üreten** bir dönüşüm düşünelim:

```c
int main(void) {
    P(w);                 /* P, w uzerinde durursa... */
    printf("merhaba\n");  /* ...bu satira gelinir */
}
```

Ürettiğimiz program `merhaba` yazar ancak ve ancak $P(w)$ durursa. "Merhaba yazar mı?" sorusuna karar veren bir analizcimiz olsaydı, onu bu dönüştürülmüş programa uygulayarak durma problemini çözerdik. Dönüşümün kendisi tamamen mekanik, bir metin işleme:

```python
# indirge.py: durma sorusunu "merhaba yazar mi?" sorusuna ceviren donusum.
# P'nin hicbir sey yazmadigini varsayiyoruz. P(w) durursa M merhaba yazar; durmazsa M hicbir sey yazmaz.
import subprocess, sys

def indirge(govde: str, girdi: str) -> str:
    return f"""#include <stdio.h>
static void P(const char *w) {{ {govde} }}
int main(void) {{
    P("{girdi}");                   /* once P'yi calistir (P hicbir sey yazmiyor) */
    printf("merhaba\\n");
}}
"""

ORNEKLER = {
    "collatz(27)": ('unsigned long n = 27; while (n != 1) n = n % 2 ? 3 * n + 1 : n / 2; (void)w;', ""),
    "sonsuz":      ('for (volatile int i = 0; ; i++) {} (void)w;', ""),
}
for ad, (govde, girdi) in ORNEKLER.items():
    open("M.c", "w").write(indirge(govde, girdi))
    subprocess.run(["clang", "-std=c23", "-O0", "-w", "-o", "M", "M.c"], check=True)
    try:
        r = subprocess.run(["./M"], capture_output=True, text=True, timeout=2)
        cikti = (r.stdout + r.stderr).strip()
    except subprocess.TimeoutExpired:
        cikti = "(2 saniyede hicbir sey yazmadi)"
    print(f"{ad:12} -> {cikti}")
```

```
$ python3 indirge.py
collatz(27)  -> merhaba
sonsuz       -> (2 saniyede hicbir sey yazmadi)
```

Dikkat: dönüşüm programı **çalıştırmıyor**, yalnızca yeni bir program **yazıyor**. Burada onları çalıştırmamızın tek nedeni dönüşümün doğru olduğunu görmek. İndirgemenin bütün gücü bu: soruyu çözmeden, bir sorudan ötekine geçen bir **program** yazmak.

Aynı hile neredeyse her soruya uygulanıyor. "Bu fonksiyon hiç 0 döndürür mü?", "Bu satır hiç çalışır mı?", "Bu iki program aynı şeyi mi hesaplıyor?", "Bu program hiç NULL bir işaretçiyi izler mi?": hepsinde, sorunun cevabını $P(w)$'nin durmasına bağlayan bir dönüşüm yazmak kolay. Henry Gordon Rice bunu 1953'te tek bir teoremde topladı:

> **Rice teoremi.** Programların tanıdığı diller (yani programların **davranışları**) hakkındaki her **önemsiz olmayan** özellik karar verilemezdir.

İki kelime açıklama istiyor:

- **Davranış** (anlamsal özellik): yalnızca programın girdi-çıktı ilişkisine bağlı olan bir özellik. "Bu program `merhaba` yazar mı?" anlamsal; "Bu programın kaynak kodunda `printf` geçiyor mu?" ya da "Bu program 100 satırdan kısa mı?" **sözdizimsel**, ve sözdizimsel özelliklere kolayca karar veriliyor.
- **Önemsiz olmayan**: bazı programların özelliği taşıyıp bazılarının taşımaması. "Her program bir şey hesaplar" önemsiz bir özellik.

Kanıt, merhaba örneğinin genellemesi: özelliği taşımayan boş dilli bir program ve özelliği taşıyan bir $Q$ seç; "$P(w)$'yi çalıştır, sonra $Q$ gibi davran" programını üret. Ürettiğin program özelliği taşır ancak ve ancak $P(w)$ durursa.

Bu fazın önceki derslerinde karar verilebilir olan sorularla karşılaştırınca tablo şöyle:

| soru | DFA (Ders 14.5) | CFG (Ders 14.8–14.9) | Turing makinesi |
|---|---|---|---|
| $w \in L$? | evet, $O(n)$ | evet, CYK $O(n^3)$ | **hayır** (durma problemi) |
| $L = \emptyset$? | evet (ulaşılabilirlik) | evet | **hayır** (Rice) |
| $L_1 = L_2$? | evet (küçültme, çarpım) | **hayır** | **hayır** (Rice) |
| belirsiz mi? | (anlamsız) | **hayır** (Ders 14.8) | |

Makinenin gücü arttıkça, onun hakkında sorulabilecek soruların daha azı cevaplanabiliyor. Düzenli dillerde neredeyse her şey karar verilebilir; bağlamdan bağımsız dillerde üyelik ve boşluk hâlâ karar verilebilir ama denklik ve belirsizlik değil; Turing makinelerinde ise davranışla ilgili hiçbir şey karar verilebilir değil.

---

## 4. Statik analiz neden hep yaklaşık

Rice teoremi, programları çalıştırmadan inceleyen her aracın (derleyici uyarıları, tip denetleyicileri, linter'lar, statik analizciler) önüne bir duvar koyuyor. Ama teorem yalnızca **her** program için **doğru** cevap veren bir aracın olmadığını söylüyor. Bir aracın kaçış yolu, soruyu biraz değiştirmek:

- **Üç cevap**: "evet", "hayır", "bilmiyorum". Bir araç ilk iki cevabı verdiğinde her zaman doğruysa, buna **sağlam** (sound) diyoruz. Sağlam ve hep yararlı bir araç var olamaz, ama sağlam ve **çoğu zaman** yararlı bir araç var olabilir.
- **İki cevap, tek yönlü hata**: "bilmiyorum"u ya "hata olabilir" (yanlış alarm, false positive) ya da "sorun yok" (kaçırma, false negative) cevabına katmak.

### Üç cevaplı bir durma çözümleyicisi

Ders 14.10'un sonundaki alıştırmayı genişletelim: $n$ durumlu, 2 simgeli **bütün** Turing makinelerini boş şeritte inceleyen, ve her makine için **kanıtlı** bir cevap ya da "bilmiyorum" veren bir program. Kanıt kuralları:

- **Durur**: makineyi $S$ adım çalıştır; durursa kanıt bu çalıştırmanın kendisi.
- **Döngü**: makine **aynı yapılandırmaya** (durum, kafa konumu, şeridin tamamı) geri dönerse, oradan sonra aynı adımları sonsuza kadar tekrarlar. Brent'in yöntemiyle: 2'nin kuvveti olan adımlarda yapılandırmanın bir kopyasını al, sonraki her adımda kopyayla karşılaştır.
- **Kaçış**: kafa daha önce hiç gidilmemiş bir hücredeyse, o yöndeki bütün hücreler boş. Bu durumdan boş okudukça hep aynı yöne giden ve durmayan bir durum döngüsü varsa makine o yöne sonsuza kadar gider.
- **Kayan döngü** (isteğe bağlı): makine aynı yapılandırmaya, ama şeritte **kaydırılmış** olarak dönerse (kafaya göre bütün şerit aynıysa), kaydırılmış haliyle sonsuza kadar tekrarlar.

Dört kural da sağlam: bir makineye "durmaz" diyorlarsa, makine gerçekten durmuyor. Hiçbiri bir makineye yanlış cevap vermiyor; yalnızca bazılarına cevap veremiyorlar.

```c
/* kararlayici.c: n durumlu, 2 simgeli butun Turing makinelerini bos seritte calistirip
   uc cevapli bir durma analizi yapar: DURUR, DURMAZ (kanitli), BILMIYORUM. */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

enum { DURUR, DONGU, KACIS, KAYAN, BILMIYORUM };
static const char *ADLAR[] = {"DURUR", "DURMAZ (dongu)", "DURMAZ (kacis)", "DURMAZ (kayan)", "BILMIYORUM"};

typedef struct { unsigned char yaz, yon, sonraki; } Gecis;  /* yon 0: sol, 1: sag; sonraki == n: dur */

static int n, S;                     /* durum sayisi, adim siniri */
static int kayan_ac;                 /* 3. arguman "kayan": kaydirilmis donguleri de ara */
static unsigned char *serit, *kopya;

/* Kafa ziyaret edilmemis bolgedeyse (o yondeki her hucre bos), q'dan baslayip
   bos okudukca hep disari giden ve durmayan bir durum dongusu var mi? */
static int kacis_var(const Gecis *g, int q, int disari) {
    unsigned gorulen = 0;
    for (;;) {
        if (gorulen >> q & 1) return 1;
        gorulen |= 1u << q;
        Gecis t = g[q * 2 + 0];
        if (t.sonraki == n || t.yon != disari) return 0;
        q = t.sonraki;
    }
}

static int analiz(const Gecis *g, long *adim_out, int *bir_out) {
    int B = 2 * S + 3, kafa = S + 1, lo = kafa, hi = kafa, q = 0;
    memset(serit, 0, B);
    int kq = -1, kkafa = 0, klo = 0, khi = 0;        /* Brent: 2'nin kuvvetlerinde alinan kopya */
    for (long t = 0; t < S; t++) {
        if ((t & (t - 1)) == 0) {
            kq = q; kkafa = kafa; klo = lo; khi = hi;
            memcpy(kopya + lo, serit + lo, hi - lo + 1);
        }
        Gecis x = g[q * 2 + serit[kafa]];
        if (x.sonraki == n) {
            *adim_out = t + 1;
            serit[kafa] = x.yaz;
            int b = 0; for (int i = lo; i <= hi; i++) b += serit[i];
            *bir_out = b;
            return DURUR;
        }
        serit[kafa] = x.yaz;
        kafa += x.yon ? 1 : -1;
        q = x.sonraki;
        if (kafa < lo) { lo = kafa; if (kacis_var(g, q, 0)) return KACIS; }
        if (kafa > hi) { hi = kafa; if (kacis_var(g, q, 1)) return KACIS; }
        if (q == kq && kafa == kkafa) {                /* ayni yapilandirmaya donduk mu? */
            int a = lo < klo ? lo : klo, b = hi > khi ? hi : khi, ayni = 1;
            for (int i = a; i <= b && ayni; i++) {
                int eski = (i >= klo && i <= khi) ? kopya[i] : 0;
                ayni = serit[i] == eski;
            }
            if (ayni) return DONGU;
        }
        if (kayan_ac && q == kq && kafa != kkafa) {     /* kafaya gore ayni yapilandirma mi? */
            int a = lo - kafa < klo - kkafa ? lo - kafa : klo - kkafa;
            int b = hi - kafa > khi - kkafa ? hi - kafa : khi - kkafa, ayni = 1;
            for (int d = a; d <= b && ayni; d++) {
                int i = kafa + d, j = kkafa + d;
                int simdi = (i >= lo && i <= hi) ? serit[i] : 0;
                int eski = (j >= klo && j <= khi) ? kopya[j] : 0;
                ayni = simdi == eski;
            }
            if (ayni) return KAYAN;
        }
    }
    return BILMIYORUM;
}

int main(int argc, char **argv) {
    n = argc > 1 ? atoi(argv[1]) : 2;
    S = argc > 2 ? atoi(argv[2]) : 1000;
    kayan_ac = argc > 3;
    serit = malloc(2 * S + 3); kopya = malloc(2 * S + 3);
    int secenek = 4 * (n + 1), girdi = 2 * n;
    long toplam = 1; for (int i = 0; i < girdi; i++) toplam *= secenek;
    long say[5] = {0}, en_adim = 0; int en_bir = 0; long ornek = -1;
    Gecis g[16];
    clock_t c = clock();
    for (long m = 0; m < toplam; m++) {
        long k = m;
        for (int i = 0; i < girdi; i++) {
            int s = k % secenek; k /= secenek;
            g[i] = (Gecis){ s & 1, s >> 1 & 1, s >> 2 };
        }
        long a; int b;
        int r = analiz(g, &a, &b);
        say[r]++;
        if (r == DURUR) { if (a > en_adim) en_adim = a; if (b > en_bir) en_bir = b; }
        if (r == BILMIYORUM && ornek < 0) ornek = m;
    }
    printf("%d durum, %ld makine, adim siniri %d (%.1f s)\n", n, toplam, S,
           (double)(clock() - c) / CLOCKS_PER_SEC);
    for (int r = 0; r < 5; r++) printf("  %-15s %9ld\n", ADLAR[r], say[r]);
    printf("  duranlarin en uzunu %ld adim, en cok %d tane 1\n", en_adim, en_bir);
    if (ornek >= 0) {
        printf("  ilk BILMIYORUM makinesi:");
        long k = ornek;
        for (int i = 0; i < girdi; i++) {
            int s = k % secenek; k /= secenek;
            if (s >> 2 == n) printf(" %c%d:dur", 'A' + i / 2, i % 2);
            else printf(" %c%d:%d%c%c", 'A' + i / 2, i % 2, s & 1, s >> 1 & 1 ? 'R' : 'L', 'A' + (s >> 2));
        }
        printf("\n");
    }
}
```

```
$ clang -std=c23 -O2 -o kararlayici kararlayici.c
$ ./kararlayici 2 1000
2 durum, 20736 makine, adim siniri 1000 (0.0 s)
  DURUR                9784
  DURMAZ (dongu)        430
  DURMAZ (kacis)       9950
  DURMAZ (kayan)          0
  BILMIYORUM            572
  duranlarin en uzunu 6 adim, en cok 4 tane 1
  ilk BILMIYORUM makinesi: A0:1RB A1:0LA B0:0LA B1:0LA
$ ./kararlayici 3 100
3 durum, 16777216 makine, adim siniri 100 (0.8 s)
  DURUR             7571840
  DURMAZ (dongu)     533060
  DURMAZ (kacis)    7697196
  DURMAZ (kayan)          0
  BILMIYORUM         975120
  duranlarin en uzunu 21 adim, en cok 6 tane 1
  ilk BILMIYORUM makinesi: A0:1RB A1:0LA B0:0LA B1:0LA C0:0LA C1:0LA
```

İki doğrulama: 2 durumlu duranların en uzunu 6 adım ve 4 bir yazıyor, 3 durumlu duranların en uzunu 21 adım ve 6 bir yazıyor. Bunlar bilinen BB(2) = 6, BB(3) = 21 değerleri (ve Σ(2) = 4, Σ(3) = 6). Ama dikkat: bu sayılar **bu programın çıktısıyla** BB(3)'ün kanıtı değil, çünkü 975 120 makine için "bilmiyorum" dedik. Onlardan biri 22. adımda durabilirdi.

Peki daha uzun çalıştırmak "bilmiyorum"ları azaltır mı?

```
$ ./kararlayici 3 1000
3 durum, 16777216 makine, adim siniri 1000 (5.8 s)
  DURUR             7571840
  DURMAZ (dongu)     533060
  DURMAZ (kacis)    7697196
  DURMAZ (kayan)          0
  BILMIYORUM         975120
$ ./kararlayici 3 10000
3 durum, 16777216 makine, adim siniri 10000 (56.2 s)
  DURUR             7571840
  DURMAZ (dongu)     533060
  DURMAZ (kacis)    7697196
  DURMAZ (kayan)          0
  BILMIYORUM         975120
```

Hiç değişmiyor. 100 adımdan sonra duran hiçbir makine yok, ve döngüye girenler zaten ilk 100 adımda yakalanmış. Geri kalanların **hiçbiri** ne duruyor ne de kurallarımızın tanıdığı bir döngüye giriyor. Bilmiyorum dediğimiz ilk iki durumlu makineye bakalım (Ders 14.10'un simülatörüyle; simülatör boş hücreleri kırptığı için şeridin kayması izde görünmüyor):

```c
/* iz.c: kararlayicinin "BILMIYORUM" dedigi iki makinenin ilk adimlari (Ders 14.10'un simulatoruyle). */
#include <stdio.h>
#include "../10/tm.h"
int main(void) {
    TM m; Serit s; long adim;
    tm_kur(&m, "kayan", "A _ 1 R B  A 1 _ L A  B _ _ L A  B 1 _ L A", "A", "H", "-");
    printf("--- A0:1RB A1:0LA B0:0LA B1:0LA\n");
    tm_calistir(&m, "", 7, &adim, &s, 1);
    tm_kur(&m, "izli", "A _ 1 R B  A 1 1 R A  B _ _ L A  B 1 _ L A", "A", "H", "-");
    printf("--- A0:1RB A1:1RA B0:0LA B1:0LA\n");
    tm_calistir(&m, "", 10, &adim, &s, 1);
}
```

```
$ clang -std=c23 -O2 -o iz iz.c ../10/tm.c && ./iz
--- A0:1RB A1:0LA B0:0LA B1:0LA
     0  A    [_]
     1  B    1[_]
     2  A    [1]
     3  A    [_]
     4  B    1[_]
     5  A    [1]
     6  A    [_]
--- A0:1RB A1:1RA B0:0LA B1:0LA
     0  A    [_]
     1  B    1[_]
     2  A    [1]
     3  A    1[_]
     4  B    11[_]
     5  A    1[1]
     6  A    11[_]
     7  B    111[_]
     8  A    11[1]
     9  A    111[_]
```

İlk makine 3 adımda bir başladığı yapılandırmaya dönüyor: şerit bomboş, durum `A`, ama kafa bir hücre **solda**. Yapılandırma aynı değil, kaydırılmış. "Daha uzun çalıştır" bunu hiçbir zaman göremez; yeni bir **kanıt kuralı** gerekiyor. Kayan döngü kuralını açınca:

```
$ ./kararlayici 2 1000 kayan
2 durum, 20736 makine, adim siniri 1000 (0.0 s)
  DURUR                9784
  DURMAZ (dongu)        430
  DURMAZ (kacis)       9662
  DURMAZ (kayan)        530
  BILMIYORUM            330
  duranlarin en uzunu 6 adim, en cok 4 tane 1
  ilk BILMIYORUM makinesi: A0:1RB A1:1RA B0:0LA B1:0LA
$ ./kararlayici 3 1000 kayan
3 durum, 16777216 makine, adim siniri 1000 (12.8 s)
  DURUR             7571840
  DURMAZ (dongu)     533060
  DURMAZ (kacis)    7388796
  DURMAZ (kayan)     694036
  BILMIYORUM         589484
  duranlarin en uzunu 21 adim, en cok 6 tane 1
  ilk BILMIYORUM makinesi: A0:1RB A1:1RA B0:0LA B1:0LA C0:0LA C1:0LA
```

"Bilmiyorum"lar 572'den 330'a, 975 120'den 589 484'e indi. Kalanların ilki ikinci iz: şeride 1'lerden bir **iz** bırakarak sağa kayıyor, dolayısıyla şeridin tamamı hiçbir zaman aynı olmuyor. Bunun için de bir kural yazılabilir (Alıştırma 4), ve sonra da kalanlar için bir kural daha... Rice teoremi bu sürecin **hiç bitmeyeceğini** söylüyor: kaç kural eklenirse eklensin, bir durum sayısında kurallarımızın kapsamadığı makineler olacak. bbchallenge projesi BB(5) için tam bunu yaptı: 88 milyon makineyi bir düzine kadar kararlayıcıyla eledi, ve geri kalan birkaç düzine makinenin her birini elle kanıtladı. BB(6) için ise, kararlayıcıların bilmiyorum dediği makineler arasında Collatz benzeri problemlere denk olanlar bulundu.

### Gerçek bir derleyici

Clang'ın iki ayrı analizi var, ve ikisi farklı yönlerde yanılıyor. Aşağıdaki dosyada dört fonksiyon var: ilk ikisi doğru, son ikisi atanmamış bir değişkeni döndürüyor.

```c
/* uyari.c: derleyicinin statik analizi iki yonde de yaniliyor. */
#include <stdio.h>

/* 1. Yanlis alarm: iki kosul birlikte her durumu kapsiyor, ama derleyici bunu bilmiyor. */
int isaret(int x) {
    if (x > 0) return 1;
    if (x <= 0) return 0;
}

/* 2. Yanlis alarm: x her yolda atanmis (n ya cift ya tek). */
int tek_cift(int n) {
    int x;
    if (n % 2 == 0) x = 10;
    if (n % 2 != 0) x = 20;
    return x;
}

/* 3. Kacirma: hic atanmamis bir degisken bir fonksiyon uzerinden okunuyor. */
static void dokunma(int *p) { (void)p; }
int kacirilan(void) {
    int x;
    dokunma(&x);
    return x;
}

/* 4. Kacirma: ayni hata, ama fonksiyonun govdesi baska bir dosyada (uyari_dis.c). */
void dokunma_dis(int *p);
int kacirilan_dis(void) {
    int x;
    dokunma_dis(&x);
    return x;
}

int main(void) {
    printf("%d %d %d %d\n", isaret(-3), tek_cift(7), kacirilan(), kacirilan_dis());
}
```

```c
/* uyari_dis.c */
void dokunma_dis(int *p) { (void)p; }
```

Derleyici uyarıları (hızlı, her fonksiyonun kontrol akış grafiği üzerinde, **yol duyarsız**):

```
$ clang -std=c23 -Wall -Wextra -Wconditional-uninitialized -c uyari.c
uyari.c:8:1: warning: non-void function does not return a value in all control paths [-Wreturn-type]
    8 | }
      | ^
uyari.c:15:12: warning: variable 'x' may be uninitialized when used here [-Wconditional-uninitialized]
   15 |     return x;
      |            ^
uyari.c:12:10: note: initialize the variable 'x' to silence this warning
   12 |     int x;
      |          ^
      |           = 0
2 warnings generated.
```

İki uyarı da **yanlış alarm**: `isaret`'te iki koşul bütün tamsayıları kapsıyor, `tek_cift`'te `x` her yolda atanıyor. Derleyici kontrol akış grafiğinde "ilk `if` yanlış, ikincisi de yanlış" yolunu görüyor, ve iki koşulun birbirinin tersi olduğunu bilmiyor. Buna karşılık asıl hataları (`kacirilan` ve `kacirilan_dis`) **kaçırıyor**: adresi bir fonksiyona verilen değişkeni "atanmış olabilir" sayıyor. (`-Wconditional-uninitialized` `-Wall`'a dahil değil, tam olarak yanlış alarmları çok olduğu için.)

Clang'ın statik analizcisi (yavaş, **yol duyarlı**: her yolu sembolik olarak izliyor ve çelişkili yolları eliyor):

```
$ clang -std=c23 --analyze uyari.c
uyari.c:23:5: warning: Undefined or garbage value returned to caller [core.uninitialized.UndefReturn]
   23 |     return x;
      |     ^~~~~~~~
1 warning generated.
```

Yanlış alarmların ikisi de gitti, ve `kacirilan`'daki hata bulundu: analizci `dokunma`'nın gövdesine girip hiçbir şey yazmadığını gördü. Ama `kacirilan_dis`'teki **aynı** hata kaçtı, çünkü `dokunma_dis`'in gövdesi başka bir dosyada. Hatalar gerçek:

```
$ clang -std=c23 -O0 -w uyari.c uyari_dis.c -o uyari && ./uyari
0 20 0 0
$ clang -std=c23 -O2 -w uyari.c uyari_dis.c -o uyari && ./uyari
0 20 -16 1
```

`-O0`'da yığındaki eski değer tesadüfen 0, `-O2`'de ise anlamsız değerler. Ders 2.12'deki tanımsız davranış tam olarak bu: aynı kod, iki optimizasyon seviyesinde iki farklı sonuç.

### Hangi yönde yanılmalı?

Her analiz aracı bir seçim yapıyor:

| araç | "sorun yok" dediğinde | "sorun var" dediğinde | bedeli |
|---|---|---|---|
| tip denetleyicisi (C++, Rust, Haskell) | **hep doğru** (sağlam) | bazen yanlış | doğru programları reddediyor (`static_cast`, `unsafe`) |
| Rust'ın ödünç denetleyicisi | hep doğru | bazen yanlış | doğru bazı programları yeniden yazdırıyor |
| derleyici uyarıları, linter'lar | bazen yanlış | bazen yanlış | iki yönde de yanılıyor, ama hızlı |
| testler, fuzzing (Ders 14.2, 14.4) | bazen yanlış | **hep doğru** (gerçek bir çalıştırma) | yalnızca denenen girdiler |
| kanıt asistanları (Coq, Lean) | hep doğru | (kanıt bulamazsa "bilmiyorum") | kanıtı insan yazıyor |

Tip sistemlerinin "iyi tiplenmiş programlar yanlış gitmez" sloganı, sağlamlığın tanımı. Bedeli, aslında doğru çalışacak bazı programları reddetmek: `isaret`'in aynısını Java'da yazarsan, derleyici "missing return statement" hatasıyla reddeder, çünkü Java'nın "her yolda dönüyor mu?" kuralı koşulların içine bakmıyor. Derleyici yazarken (Faz 15–16) en sık vereceğimiz karar bu: bir optimizasyon ya da bir uyarı için "emin olmadığımda ne yapayım?" Optimizasyonda cevap her zaman **güvenli tarafa** yanılmak: Ders 16.12'de bir değişkenin sabit olduğunu kanıtlayamazsak sabit yayılımı yapmıyoruz, Ders 16.20'de iki işaretçinin aynı yeri göstermediğini kanıtlayamazsak "gösterebilir" sayıyoruz. Yanlış kod üretmektense yavaş kod üretmek.

Faz 16'nın veri akışı analizleri ve bu sağlam yaklaşımların genel çerçevesi **soyut yorumlama** (abstract interpretation, Cousot ve Cousot, 1977): programı gerçek değerler yerine "pozitif / negatif / sıfır", "[0, 10] aralığında" gibi **soyut** değerler üzerinde çalıştırmak. Soyut değerlerin kümesi sonlu (ya da sonlu yükseklikte) seçildiği için analiz her zaman duruyor, ve soyutlama dikkatle kurulursa sonuçları sağlam. Ders 17.19'da aralık alanıyla bir tane kuracağız. Bedeli, `tek_cift`'teki gibi kesinlik kaybı. Rice teoremi bu kaybın **sıfıra indirilemeyeceğini** söylüyor.

---

## Alıştırmalar

**1** – Köşegen kanıtındaki $D$, $H$'ye $\langle M, \langle M \rangle \rangle$ sorusunu soruyor. $D$'yi "$H$ evet derse **dur**, hayır derse sonsuz döngüye gir" diye değiştirirsek kanıt neden çalışmaz?

**2** – $\text{HALT}_\varepsilon = \{ \langle M \rangle : M \text{ boş şeritte durur} \}$ dilinin karar verilemez olduğunu, HALT'tan bir indirgemeyle göster. (İpucu: $\langle M, w \rangle$'den, önce şeride $w$'yi yazan sonra $M$ gibi davranan bir $M_w$ makinesi üret.) Bu, meşgul kunduz bölümündeki argümanı neden tamamlıyor?

**3** – Aşağıdaki sorulardan hangileri karar verilebilir? Gerekçelendir. (a) Bir C programının kaynak kodunda `goto` geçiyor mu? (b) Bir C programı (sınırsız bellekle) bir girdide `goto` satırını hiç çalıştırır mı? (c) Bir Turing makinesi boş şeritte 1000 adımdan fazla çalışır mı? (d) Bir Turing makinesinin tanıdığı dil düzenli mi?

**4** – `kararlayici`'ya **izli kayan döngü** kuralı ekle: kafa aynı durumda iki kez yeni bir sağ rekora ($t_1$'de $p_1$, $t_2$'de $p_2$) ulaşmışsa, ve $t_1$'den $t_2$'ye kadar kafanın gittiği en sol hücre $m$ ise, $t_1$'deki $[m, p_1]$ şerit parçası $t_2$'deki $[m + d, p_2]$ parçasına ($d = p_2 - p_1$) eşitse makine durmaz. Kuralın neden sağlam olduğunu açıkla, ve kaç "bilmiyorum" kaldığını ölç.

**5** – "Bu program sınırsız bellek kullanır mı?" sorusu karar verilemez (Rice). Ama "Bu program **en fazla 1 MB** bellekle çalışırken durur mu?" karar verilebilir. Neden? Ders 14.10'un 5. alıştırmasıyla bağlantısını kur. Bu karar algoritmasının pratikte neden işe yaramadığını açıkla.

<details>
<summary>Cevaplar</summary>

**1** – Değiştirilmiş $D'$, $H$'nin cevabını **izliyor**, tersini yapmıyor. $D'(\langle D' \rangle)$ durursa $H$ "evet" demiştir ve tutarlı; durmazsa $H$ "hayır" demiştir ve yine tutarlı. İki durumda da çelişki yok, dolayısıyla $H$ hakkında bir şey kanıtlanmıyor. Köşegen kanıtının özü **tersine çevirme**: Cantor'da da köşegendeki rakamı değiştiriyoruz, aynı bırakmıyoruz.

**2** – $\langle M, w \rangle$'den $M_w$'yi üreten dönüşüm mekanik: $|w|$ yeni durumla $w$'nin harflerini sırayla yaz, başa dön, sonra $M$'nin başlangıç durumuna geç. $M_w$ boş şeritte durur ancak ve ancak $M$, $w$ üzerinde durur. $\text{HALT}_\varepsilon$'ye karar verilebilseydi HALT'a da verilirdi. Meşgul kunduz argümanı tam olarak $\text{HALT}_\varepsilon$'yi kullanıyordu: BB hesaplanabilseydi, $n$ durumlu bir makineyi BB($n$) adım çalıştırıp $\text{HALT}_\varepsilon$'ye karar verirdik.

**3** – (a) Karar verilebilir: sözdizimsel bir özellik, kaynakta bir arama (yorum ve dizgi sabitlerini atlamak için bir lexer yeterli, Ders 14.2). (b) Karar verilemez: `goto` satırının önüne "$P(w)$'yi çalıştır" koyan bir dönüşüm, durma problemini bu soruya indirger. (c) Karar verilebilir: makineyi 1001 adım çalıştır ve bak. Soru sonsuz bir davranış hakkında değil, sonlu bir ön ek hakkında. (d) Karar verilemez: Rice teoremi, "dil düzenli" önemsiz olmayan bir anlamsal özellik (boş dil düzenli, $\{a^nb^n\}$ değil).

**4** – Sağlamlık: $t_1$'den $t_2$'ye kadar makine yalnızca $[m, p_2]$ hücrelerini okuyor, ve bu sürede okuduğu her şey $t_1$'deki $[m, p_1]$ parçası ile $p_1$'in sağındaki boş hücreler. $t_2$'de $[m + d, p_2]$ aynı içeriğe sahip, ve $p_2$'nin sağı yine boş. Dolayısıyla $t_2$'den sonra makine aynı hareketleri $d$ kaydırılmış olarak yapar, $t_3 = t_2 + (t_2 - t_1)$'de aynı koşul yeniden sağlanır, ve tümevarımla hiç durmaz. Sol rekorlar için simetrik. Uyguladığımızda, 1000 adım sınırıyla "bilmiyorum"lar 2 durumda 330'dan **16**'ya, 3 durumda 589 484'ten **20 720**'ye indi (3 durumda 1.1 saniye), ve 10 000 adımla da aynı kaldı. Duran makine sayıları (9784 ve 7 571 840) üç sürümde de aynı: yeni kural hiçbir duran makineyi "durmaz" diye işaretlemedi. Kalan 16'nın ilki `A0:1LB A1:0RB B0:1RA B1:0LA`: iki yöne de büyüyen bir zikzak (bbchallenge'ın terimiyle bir "bouncer"), ve onun için başka bir kural gerekiyor.

**5** – 1 MB bellekle bir programın olası yapılandırmalarının sayısı sonlu (en fazla $2^{8 \cdot 2^{20}}$ kere yazmaç ve program sayacı durumu). Program bu kadar adımda durmadıysa bir yapılandırmayı tekrarlamıştır, ve deterministik olduğu için sonsuza kadar döngüdedir. Bu, Ders 14.10'un 5. alıştırmasındaki "sonlu bellekli bir bilgisayar bir DFA'dır" bakışı, ve DFA'lar için her şey karar verilebilir. Ama adım sınırı $2^{8388608}$ civarında: evrendeki atomların sayısının (yaklaşık $10^{80} \approx 2^{266}$) çok ötesinde. Karar verilebilir olmak, bir cevabın pratikte hesaplanabileceği anlamına gelmiyor. Bu ayrım bir sonraki fazın konusu: karmaşıklık.

</details>

---

## Kaynaklar

- Alan M. Turing, "On Computable Numbers, with an Application to the Entscheidungsproblem", *Proceedings of the London Mathematical Society*, 2(42), 1936.
- H. G. Rice, "Classes of Recursively Enumerable Sets and Their Decision Problems", *Transactions of the American Mathematical Society*, 74(2), 1953.
- Michael Sipser, *Introduction to the Theory of Computation* (3. baskı), Bölüm 4 ("Decidability") ve 5 ("Reducibility").
- Patrick Cousot ve Radhia Cousot, "Abstract Interpretation: A Unified Lattice Model for Static Analysis of Programs", POPL 1977.
- Adam Yedidia ve Scott Aaronson, "A Relatively Small Turing Machine Whose Behavior Is Independent of Set Theory", *Complex Systems*, 25(4), 2016.
- The bbchallenge Collaboration, "Determination of the fifth Busy Beaver value", 2024.
- Clang Static Analyzer belgeleri: clang-analyzer.llvm.org.

**Sıradaki ders:** Chomsky hiyerarşisi ve özet. Bu fazdaki dört makine ve dört gramer türünü tek bir merdivende toplayıp, bir derleyicinin her aşamasının bu merdivenin hangi basamağında çalıştığını göreceğiz.
