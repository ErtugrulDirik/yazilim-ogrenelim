---
title: "14.4 Düzenli ifadeler"
description: "Düzenli ifadelerin özyinelemeli tanımı (∅, ε, a, birleşim, ardışıklık, yıldız) ve anlamı; Kleene teoremi: düzenli ifadeler, NFA'lar ve DFA'lar aynı dilleri tanımlıyor; Thompson yapısı ile her işlem için küçük bir NFA parçası ve yamalar listesiyle birleştirme; 150 satırlık bir C regex motoru (karakter, '.', '|', '*', '+', '?', parantez), özyinelemeli inişli ayrıştırıcı ve Pike/Thompson küme simülasyonu; 400 rastgele desen × 127 dizgide Python'un re.fullmatch'iyle 50800 kararda sıfır uyuşmazlık; aynı NFA üzerinde geri izleyen bir eşleyicinin (a?)^n a^n deseninde üstel patlaması: n = 28'de 4.5 milyar adım ve 5.5 saniye, Python'un re modülü 7.8 saniye, Thompson simülasyonu 0.002 ms."
---

Ders 14.2'de bir DFA'yı geçiş tablosuyla, Ders 14.3'te bir NFA'yı geçiş kümeleriyle tanımladık. İkisi de bir dili **makine** olarak anlatıyor. İnsanlar dilleri genellikle başka türlü anlatıyor: "bir harf, ardından harfler ya da rakamlar" ya da `[a-zA-Z_][a-zA-Z0-9_]*`. Bu ders, dilleri **cebirsel ifadelerle** anlatmanın yolunu, ve bir ifadeyi otomatik olarak bir makineye çevirmeyi işliyor. Sonunda kendi düzenli ifade motorumuzu yazacak ve onu, bazı girdilerde dünyanın en yaygın motorlarından milyonlarca kat hızlı bulacağız.

---

## 1. Tanım

$\Sigma$ üzerindeki **düzenli ifadeler** (regular expressions) özyinelemeli olarak tanımlanıyor (Ders 6.4'teki yapısal tümevarım). Her ifade $R$, bir dil $L(R)$ belirtiyor:

| ifade | dil |
| --- | --- |
| $\emptyset$ | $\emptyset$ (boş dil) |
| $\varepsilon$ | $\{\varepsilon\}$ |
| $a$ ($a \in \Sigma$) | $\{a\}$ |
| $R_1 \mid R_2$ | $L(R_1) \cup L(R_2)$ |
| $R_1 R_2$ | $L(R_1) L(R_2)$ (ardışıklık, Ders 14.1) |
| $R^*$ | $L(R)^*$ (Kleene yıldızı) |

Hepsi bu. Altı kural, ve Ders 14.1'in üç dil işlemi: birleşim, ardışıklık, yıldız. Pratikte kullanılan diğer bütün gösterimler bunların kısaltması:

- $R^+ = RR^*$, $R? = R \mid \varepsilon$
- `.` = alfabenin her harfinin birleşimi
- `[0-9]` = $0 \mid 1 \mid \cdots \mid 9$, `[^"]` = `"` dışındaki her harfin birleşimi
- `R{2,4}` = $RR \mid RRR \mid RRRR$

Öncelik: yıldız ardışıklıktan, ardışıklık birleşimden güçlü. `ab*|c` = $(a(b^*)) \mid c$. Ders 13.30'daki aritmetik ifade öncelikleriyle (üs, çarpma, toplama) birebir aynı yapı.

Örnekler:

- `(a|ab)*`: Ders 14.1–14.3'ün dili.
- `-?(0|[1-9][0-9]*)`: bir JSON tamsayısı.
- `[a-zA-Z_][a-zA-Z0-9_]*`: bir C tanımlayıcısı.
- `"([^"\\]|\\.)*"`: bir C string sabiti: tırnak, sonra kaçış dizisi olmayan karakterler ya da ters bölüyle kaçırılmış herhangi bir karakter, sonra tırnak.
- `(0|1)*1(0|1)(0|1)`: Ders 14.3'teki "sondan üçüncü simge" dili (orada `a`/`b` ile).

### Kleene teoremi

> Bir dil bir düzenli ifadeyle tanımlanabilir **ancak ve ancak** bir DFA (ya da NFA) tarafından tanınabilir. (Kleene, 1956)

Bu yüzden DFA'ların tanıdığı dillere "düzenli" diller deniyor. Teoremin iki yönü var:

- **İfade → NFA**: bu dersin konusu (Thompson yapısı).
- **DFA → ifade**: durumları birer birer eleyip geçişleri düzenli ifadelerle etiketlemek (durum eleme). Bu yön pratikte daha az önemli, ve ürettiği ifadeler genelde çok uzun (Alıştırma 5).

Ders 14.3'teki alt küme yapısıyla birlikte, bir lexer üretecinin bütün yolu hazır: **düzenli ifade → NFA → DFA → (küçültülmüş DFA, Ders 14.5) → tablo**.

---

## 2. Thompson yapısı

Ken Thompson'ın 1968'de QED metin düzenleyicisi için bulduğu yöntem: tanımdaki her kural için küçük bir NFA **parçası**, ve parçaları birleştirmenin yolu. Her parçanın tek bir giriş durumu ve henüz bir yere bağlanmamış **açık çıkışları** var:

```
karakter a:        --> (a) -->                         (acik cikis: a'nin oku)

ardisiklik e1e2:   --> [e1] --> [e2] -->               (e1'in acik cikislari e2'nin girisine)

birlesim e1|e2:         +--> [e1] -->
                   --> (B)                             (B: iki ε-cikisli bir BOL durumu)
                        +--> [e2] -->

yildiz e*:              +--> [e] --+
                   --> (B) <-------+                   (e'nin acik cikislari B'ye geri doner)
                        +-->

arti e+:           --> [e] --> (B) -->                  (e en az bir kez)
                        ^------+

soru e?:                +--> [e] -->
                   --> (B)
                        +----------->
```

Her kural en fazla bir yeni durum ekliyor, dolayısıyla $n$ karakterlik bir ifadeden en fazla yaklaşık $2n$ durumlu bir NFA çıkıyor: ifadenin boyutuyla **doğrusal**. ε-geçişleri yalnızca `BOL` (bölünme) durumlarından çıkıyor, ve her durumun en fazla iki çıkışı var.

---

## 3. Mini regex motoru

Russ Cox'un Thompson motorunu anlatan makalesindeki tasarımı izleyen, ama ifadeyi önce sonek gösterime çevirmek yerine doğrudan özyinelemeli inişle ayrıştıran bir uygulama:

```c
/* regex.c: Thompson yapisi ile regex -> NFA, ve NFA'yi kume simulasyonuyla calistiran mini bir regex motoru.
   Desteklenen: karakterler, '.', birlesim '|', ardisiklik, '*', '+', '?', parantez. Esleme: butun dizgi (tam). */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

enum { KARAKTER, HERHANGI, BOL, ESLESME };            /* BOL: iki ε-cikisli durum */
typedef struct Durum { int tur, c; struct Durum *cikis, *cikis2; int son_liste; } Durum;

static Durum *havuz; static int durum_sayisi, kapasite;
static Durum *durum(int tur, int c, Durum *a, Durum *b) {
    if (durum_sayisi == kapasite) { fprintf(stderr, "cok fazla durum\n"); exit(1); }
    Durum *s = &havuz[durum_sayisi++];
    *s = (Durum){ tur, c, a, b, -1 };
    return s;
}

/* Parca: baslangic durumu ve henuz baglanmamis cikis isaretcileri listesi ("yamalar") */
typedef struct Yama { Durum **yer; struct Yama *sonraki; } Yama;
typedef struct { Durum *bas; Yama *acik; } Parca;
static Yama *yama(Durum **yer) { Yama *y = malloc(sizeof *y); y->yer = yer; y->sonraki = NULL; return y; }
static Yama *ekle(Yama *a, Yama *b) { if (!a) return b; Yama *p = a; while (p->sonraki) p = p->sonraki; p->sonraki = b; return a; }
static void bagla(Yama *y, Durum *s) { while (y) { Yama *n = y->sonraki; *y->yer = s; free(y); y = n; } }

/* ozyinelemeli inis:  birlesim := ardisik ('|' ardisik)*
                       ardisik  := tekrar*
                       tekrar   := atom ('*' | '+' | '?')*
                       atom     := karakter | '.' | '(' birlesim ')'                 */
static const char *p;
static Parca birlesim(void);
static Parca atom(void) {
    if (*p == '(') {
        p++;
        Parca f = birlesim();
        if (*p != ')') { fprintf(stderr, "')' bekleniyordu\n"); exit(1); }
        p++;
        return f;
    }
    Durum *s = *p == '.' ? durum(HERHANGI, 0, NULL, NULL) : durum(KARAKTER, (unsigned char)*p, NULL, NULL);
    p++;
    return (Parca){ s, yama(&s->cikis) };
}
static Parca tekrar(void) {
    Parca e = atom();
    while (*p == '*' || *p == '+' || *p == '?') {
        char op = *p++;
        Durum *s = durum(BOL, 0, e.bas, NULL);              /* s: e'ye gir ya da gecip git */
        if (op == '*') { bagla(e.acik, s); e = (Parca){ s, yama(&s->cikis2) }; }
        else if (op == '+') { bagla(e.acik, s); e = (Parca){ e.bas, yama(&s->cikis2) }; }
        else { e = (Parca){ s, ekle(e.acik, yama(&s->cikis2)) }; }
    }
    return e;
}
static int atom_basi(char c) { return c && c != '|' && c != ')' && c != '*' && c != '+' && c != '?'; }
static Parca ardisik(void) {
    if (!atom_basi(*p)) { Durum *s = durum(BOL, 0, NULL, NULL); return (Parca){ s, ekle(yama(&s->cikis), yama(&s->cikis2)) }; }  /* bos: ε */
    Parca e = tekrar();
    while (atom_basi(*p)) { Parca f = tekrar(); bagla(e.acik, f.bas); e.acik = f.acik; }
    return e;
}
static Parca birlesim(void) {
    Parca e = ardisik();
    while (*p == '|') {
        p++;
        Parca f = ardisik();
        Durum *s = durum(BOL, 0, e.bas, f.bas);
        e = (Parca){ s, ekle(e.acik, f.acik) };
    }
    return e;
}
Durum *derle(const char *re) {
    kapasite = 4 * (int)strlen(re) + 4; durum_sayisi = 0;
    havuz = malloc(kapasite * sizeof *havuz);
    p = re;
    Parca e = birlesim();
    if (*p) { fprintf(stderr, "beklenmeyen '%c'\n", *p); exit(1); }
    bagla(e.acik, durum(ESLESME, 0, NULL, NULL));
    return e.bas;
}

/* ---- Thompson simulasyonu: durum kumesi, karakter basina O(durum sayisi) ---- */
typedef struct { Durum **d; int n; } Liste;
static int liste_no;
static void ekle_kapanis(Liste *l, Durum *s) {             /* ε-kapanis: BOL durumlarini izle */
    if (!s || s->son_liste == liste_no) return;            /* ayni durum bu listede zaten var */
    s->son_liste = liste_no;
    if (s->tur == BOL) { ekle_kapanis(l, s->cikis); ekle_kapanis(l, s->cikis2); return; }
    l->d[l->n++] = s;
}
int thompson(Durum *bas, const char *w) {
    static Durum *a[4096], *b[4096];
    Liste su = { a, 0 }, sonraki = { b, 0 };
    liste_no++; ekle_kapanis(&su, bas);
    for (; *w; w++) {
        liste_no++; sonraki.n = 0;
        for (int i = 0; i < su.n; i++) {
            Durum *s = su.d[i];
            if ((s->tur == KARAKTER && s->c == (unsigned char)*w) || s->tur == HERHANGI) ekle_kapanis(&sonraki, s->cikis);
        }
        Liste t = su; su = sonraki; sonraki = t;
    }
    for (int i = 0; i < su.n; i++) if (su.d[i]->tur == ESLESME) return 1;
    return 0;
}

/* ---- geri izleyen esleyici: ayni NFA, her secimde once birini dene, olmazsa digerine don ---- */
long adim_sayisi;
int geri_izle(Durum *s, const char *w) {
    adim_sayisi++;
    switch (s->tur) {
    case ESLESME:  return *w == '\0';
    case KARAKTER: return *w && s->c == (unsigned char)*w && geri_izle(s->cikis, w + 1);
    case HERHANGI: return *w && geri_izle(s->cikis, w + 1);
    default:       return geri_izle(s->cikis, w) || (s->cikis2 && geri_izle(s->cikis2, w));
    }
}
int durum_say(void) { return durum_sayisi; }

#ifndef KUTUPHANE
int main(int argc, char **argv) {                          /* ./regex 'desen' < dizgiler: her satir icin 1/0 */
    if (argc < 2) { fprintf(stderr, "kullanim: regex desen\n"); return 1; }
    Durum *bas = derle(argv[1]);
    char satir[4096];
    while (fgets(satir, sizeof satir, stdin)) { satir[strcspn(satir, "\n")] = '\0'; printf("%d\n", thompson(bas, satir)); }
    return 0;
}
#endif
```

Üç bölüm:

**Ayrıştırıcı ve yapı.** Dört fonksiyon, dört öncelik düzeyi: `birlesim`, `ardisik`, `tekrar`, `atom`. Ders 13.30'daki ayrıştırıcının aynı biçimi, ama ağaç yerine doğrudan NFA parçaları döndürüyor. Bir `Parca`, giriş durumu ve **yamalar** listesi: henüz bağlanmamış `cikis` alanlarının adresleri. `bagla(yamalar, s)`, bu adreslerin hepsine `s` yazıyor. Ardışıklık, birinci parçanın yamalarını ikincinin girişine bağlamak; yıldız, parçanın yamalarını kendi önündeki `BOL` durumuna bağlamak (döngü). Ağaç yok, ara temsil yok: ifade okunurken NFA kuruluyor.

**Thompson simülasyonu.** Ders 14.3'teki küme simülasyonunun aynısı, bit kümesi yerine bir durum listesiyle (durum sayısı 64'ü aşabildiği için). Her durumun `son_liste` alanı, onun hangi listeye eklendiğini tutuyor: aynı durum aynı listeye iki kez girmiyor. Bu tek satır, simülasyonun karakter başına $O(m)$ ($m$ durum sayısı) sürmesini, yani toplamda $O(nm)$ olmasını garanti ediyor. ε-kapanış, `BOL` durumlarını özyinelemeyle izleyerek.

**Geri izleme.** Aynı NFA üzerinde başka bir arama stratejisi: bir `BOL` durumunda önce birinci çıkışı dene, başarısız olursa geri dön ve ikincisini dene. Bölüm 5'te karşılaştıracağız.

```
$ printf "\na\nab\nabab\nabb\nb\naaba\n" | ./regex '(a|ab)*'
1 1 1 1 0 0 1 
```

Ders 14.2 ve 14.3'teki DFA'ların ve NFA'ların kararlarıyla aynı: ε, `a`, `ab`, `abab`, `aaba` kabul; `abb`, `b` red. Ders 14.2'deki tamsayı DFA'sının yaptığı işi de (eklerini atarak) tek bir ifadeyle yapabiliyoruz:

```
$ printf "0x1F\n0755\n42\n08\n0x\n" | ./regex '0x(0|1|...|F)+|0(0|1|...|7)*|(1|...|9)(0|...|9)*'
1 1 1 0 0 
```

(Karakter sınıfları, `[0-9]`, motorumuzda yok: Alıştırma 1.)

---

## 4. Python'a karşı sınama

Motorun doğruluğunu bir kâhine karşı sınayalım: rastgele düzenli ifadeler üretip, $\{a, b\}$ üzerindeki uzunluğu en fazla 6 olan 127 dizginin her birini hem bizim motorumuza hem de Python'un `re.fullmatch`'ine verelim:

```python
# sina.py: rastgele duzenli ifadeleri ve dizgileri hem bizim motorumuza hem Python'un re.fullmatch'ine ver
import itertools, random, re, subprocess
random.seed(4)
def rastgele(d):
    k = random.randrange(7) if d > 0 else random.randrange(3)
    if k == 0: return random.choice("ab")
    if k == 1: return "."
    if k == 2: return random.choice("ab")
    if k == 3: return rastgele(d - 1) + rastgele(d - 1)
    if k == 4: return "(" + rastgele(d - 1) + "|" + rastgele(d - 1) + ")"
    return "(" + rastgele(d - 1) + ")" + random.choice("*+?")
dizgiler = ["".join(p) for n in range(7) for p in itertools.product("ab", repeat=n)]   # 127 dizgi
desen_sayisi = karar = fark = 0
for _ in range(400):
    r = rastgele(4)
    bizim = subprocess.run(["./regex", r], input="\n".join(dizgiler) + "\n", capture_output=True, text=True).stdout.split()
    py = ["1" if re.fullmatch(r, w) else "0" for w in dizgiler]
    desen_sayisi += 1; karar += len(dizgiler)
    for w, x, y in zip(dizgiler, bizim, py):
        if x != y:
            fark += 1
            if fark <= 3: print(f"  FARK: /{r}/ {w!r}: bizim {x}, python {y}")
print(f"{desen_sayisi} desen x {len(dizgiler)} dizgi = {karar} karar, {fark} uyusmazlik")
```

```
$ python3 sina.py
400 desen x 127 dizgi = 50800 karar, 0 uyusmazlik
```

İç içe yıldızlar, boş dizgiyi kabul eden alt ifadeler (`(a?)*`), birleşimler ve `.` içeren 400 desende, 50 800 kararın hepsi aynı. (Python'un `re`'si **ilk** eşleşmeyi bulan bir motor; `fullmatch`, bütün dizginin eşleşip eşleşmediğini sorduğu için ikisinin anlamı burada aynı.)

---

## 5. Geri izleme ve üstel zaman

Peki iki motor aynı cevabı veriyorsa, fark ne? Thompson'ın 1968'deki yaklaşımı Unix'in ilk araçlarına (`ed`, `grep`) girdi. Ama daha sonra yazılan pek çok motor (Perl, Python, Java, JavaScript, PCRE, ve Ruby'nin motorları) başka bir yolu seçti: **geri izleme** (backtracking). Bir seçim noktasında bir dalı dene, başarısız olursan geri dön ve diğerini dene. Ders 9'daki geri izlemeli aramanın aynısı, ve geri başvurular (`(a+)\1`) gibi düzenli olmayan özellikleri eklemeyi kolaylaştırıyor.

Sorun, seçim noktaları iç içe geçtiğinde denenecek yolların sayısının **üstel** büyümesi. Russ Cox'un klasik örneği: `a?a?...a?aa...a` ($n$ kez `a?`, ardından $n$ kez `a`) deseni ve $a^n$ dizgisi. Eşleşme var (bütün `a?`'lar boş), ama geri izleyen bir motor her `a?` için önce "bir `a` al" seçeneğini deniyor, ve doğru kombinasyonu bulmadan önce $2^n$ kombinasyonun büyük kısmını geziyor.

```c
/* patoloji.c: (a?)^n a^n deseni ve a^n dizgisi -- Thompson simulasyonu ile geri izleme */
#include <stdio.h>
#include <string.h>
#include <time.h>
#define KUTUPHANE
#include "regex.c"

static double ms(struct timespec a, struct timespec b) { return (b.tv_sec - a.tv_sec) * 1e3 + (b.tv_nsec - a.tv_nsec) * 1e-6; }

int main(void) {
    printf("  n  durum   thompson (ms)   geri izleme (ms)     geri izleme adimi\n");
    for (int n = 4; n <= 28; n += 4) {
        char re[512] = "", w[64];
        for (int i = 0; i < n; i++) strcat(re, "a?");
        for (int i = 0; i < n; i++) strcat(re, "a");
        memset(w, 'a', n); w[n] = '\0';
        Durum *bas = derle(re);
        struct timespec t0, t1, t2;
        clock_gettime(CLOCK_MONOTONIC, &t0);
        int x = thompson(bas, w);
        clock_gettime(CLOCK_MONOTONIC, &t1);
        adim_sayisi = 0;
        int y = geri_izle(bas, w);
        clock_gettime(CLOCK_MONOTONIC, &t2);
        printf("%3d %6d %12.3f %18.3f %20ld   %s\n", n, durum_say(), ms(t0, t1), ms(t1, t2), adim_sayisi, x == y && x ? "ikisi de kabul" : "?");
    }
}
```

```
$ clang -std=c11 -Wall -O2 patoloji.c -o patoloji && ./patoloji
  n  durum   thompson (ms)   geri izleme (ms)     geri izleme adimi
  4     13        0.004              0.001                   78   ikisi de kabul
  8     25        0.001              0.007                 1790   ikisi de kabul
 12     37        0.002              0.125                36862   ikisi de kabul
 16     49        0.003              2.459               720894   ikisi de kabul
 20     61        0.005             33.381             13631486   ikisi de kabul
 24     73        0.003            302.407            251658238   ikisi de kabul
 28     85        0.002           5500.212           4563402750   ikisi de kabul
```

```python
# py_patoloji.py: ayni desen Python'un geri izleyen re motorunda
import re, time
for n in range(4, 29, 4):
    desen, w = "a?" * n + "a" * n, "a" * n
    t0 = time.perf_counter(); m = re.fullmatch(desen, w); t = (time.perf_counter() - t0) * 1000
    print(f"{n:3d}  python re: {t:10.3f} ms  {'kabul' if m else 'red'}")
```

```
$ python3 py_patoloji.py
  4  python re:      0.044 ms  kabul
  8  python re:      0.044 ms  kabul
 12  python re:      0.127 ms  kabul
 16  python re:      1.543 ms  kabul
 20  python re:     24.613 ms  kabul
 24  python re:    442.095 ms  kabul
 28  python re:   7752.370 ms  kabul
```

(Apple M2.) Aynı NFA, aynı girdi:

- **Thompson simülasyonu**: her $n$ için birkaç **mikrosaniye**. NFA'nın $\approx 3n$ durumu ve dizginin $n$ karakteri: $O(n^2)$ iş, $n = 28$ için birkaç bin adım.
- **Geri izleme**: her 4 adımda yaklaşık 20 kat, yani her `a?` ile ikiye katlanıyor. $n = 28$'de **4.5 milyar** adım ve 5.5 saniye. $n = 40$ için saatler sürer.
- **Python'un `re` modülü** de geri izleyen bir motor, ve aynı eğriyi izliyor: $n = 28$'de 7.8 saniye. Thompson simülasyonunun yaklaşık **dört milyon katı**.

Bu bir merak değil, bir güvenlik açığı sınıfı: **ReDoS** (regular expression denial of service). Bir web sunucusu kullanıcının girdisini geri izleyen bir motorla, kötü tasarlanmış bir desene karşı denetliyorsa (`(a+)+$` gibi, Alıştırma 4), kötü niyetli birkaç düzine karakter sunucuyu dakikalarca meşgul edebiliyor. 2016'da Stack Overflow ve 2019'da Cloudflare, tam olarak bu yüzden kesinti yaşadı.

Çözüm Ders 14.3'te hazırdı: **ya DFA'ya çevir ya da NFA'yı küme simülasyonuyla çalıştır**. İkisinde de her karakter bir kez okunuyor ve süre girdinin uzunluğuyla doğrusal. Google'ın RE2'si, Rust'ın `regex`'i ve Go'nun `regexp`'i bu yolu izliyor ve doğrusal süreyi **garanti ediyor**. Bedeli, geri başvurular gibi düzenli olmayan özelliklerden vazgeçmek: o özellikler, Ders 14.6'da göreceğimiz gibi, hiçbir sonlu otomatın tanıyamayacağı dilleri tanımlayabiliyor.

Bir lexer üreteci (Faz 15'te `flex`, `re2c`), ifadelerini **derleme anında** bir DFA'ya çeviriyor ve geri izleme hiç yapmıyor: lexer'ların her zaman doğrusal zamanda çalışmasının nedeni bu.

---

## Alıştırmalar

**1** – Motora karakter sınıfları ekle: `[abc]`, `[a-z]`, `[^0-9]`. Yeni bir durum türü (`SINIF`, 256 bitlik bir küme) yeterli mi, yoksa sınıfı birleşimlere açmak mı daha iyi? İki yolun NFA boyutunu `[a-zA-Z0-9_]` için karşılaştır.

**2** – Motorun "tam eşleşme" yerine "herhangi bir yerde eşleşme" (`grep` gibi) yapmasını sağla. (İpucu: ifadenin başına `.*` eklemek bir yol; simülasyonda her adımda başlangıç durumunu yeniden listeye eklemek, daha ucuz bir yol.) Satır başı `^` ve sonu `$` desteği nasıl eklenir?

**3** – Thompson simülasyonunu Ders 14.3'teki gibi **tembel bir DFA**'ya çevir: her durum listesini (sıralanmış bir dizi olarak) bir anahtar yapıp sonraki listeyi önbelleğe al. `(a|b)*a(a|b){20}` gibi bir desende kaç DFA durumu oluşuyor, kaç tanesi gerçekten ziyaret ediliyor?

**4** – `(a+)+b` desenini `aaaa...a` (sonunda `b` yok) dizgisine karşı Python'da dene. Neden üstel? Aynı dili tanıyan ve geri izlemede patlamayan bir desen yaz. Bizim Thompson motorumuz ikisinde de neden aynı hızda?

**5** – Ders 14.2'deki (a|ab)* DFA'sından **durum eleme** ile bir düzenli ifade çıkar: önce yeni bir başlangıç ve tek bir kabul durumu ekle, sonra durumları birer birer ele; elenen $q$ durumu için her $p \to q \to r$ yolunu $R_{pq} R_{qq}^* R_{qr}$ etiketli bir $p \to r$ kenarına dönüştür. Sonuç `(a|ab)*`'a benziyor mu?

<details>
<summary>Cevaplar</summary>

**1** – Tek bir `SINIF` durumu (bir `uint64_t[4]` bit kümesiyle) karakter başına sabit iş ve sınıf başına **bir** durum demek. Birleşime açmak `[a-zA-Z0-9_]` için 63 karakter durumu ve 62 `BOL` durumu ekliyor: NFA 60 kattan büyük. Gerçek motorlar sınıf durumlarını kullanıyor. DFA'ya çevirirken de sınıflar Ders 14.2'deki **karakter sınıfları** tablosuna dönüşüyor.

**2** – Her adımda `ekle_kapanis(&sonraki, bas)` çağırmak (`liste_no` artırıldıktan sonra), "bir eşleşme bu konumda başlayabilir" demek, ve bir `ESLESME` durumu herhangi bir adımda listeye girerse eşleşme bulunmuş oluyor. `^`: yalnızca ilk adımda başlangıcı ekle. `$`: yalnızca girdi bittiğinde `ESLESME`'yi say. Bu, `grep`'in ve RE2'nin "kayan başlangıç" (unanchored) aramasının yapılışı.

**3** – Tam DFA $2^{21}$ duruma ulaşabilir (Ders 14.3'teki "sondan $n$." dilinin bir varyantı), ama uzunluğu $L$ olan bir dizgide en fazla $L + 1$ farklı liste oluşuyor. Tembel DFA yalnızca gerçekten karşılaşılan kümeleri tutuyor. RE2, önbellek belirli bir boyutu aşınca onu temizleyip yeniden başlıyor ve bu yüzden belleği sınırlı tutabiliyor.

**4** – `(a+)+`, $a^n$ dizgisini $2^{n-1}$ farklı biçimde gruplara bölebiliyor (her iki `a` arası "aynı grupta mı, yeni grup mu" seçimi), ve sonda `b` olmadığı için motor hepsini deneyip başarısız oluyor. Aynı dil: `a+b`. Thompson motoru için iki desen de küçük birer NFA, ve simülasyon her durumu her adımda en fazla bir kez listeye koyduğu için grupların kaç farklı biçimde bölünebildiği hiç önemli değil: "kaç yol var" sorusunu değil, "hangi durumlara ulaşılabilir" sorusunu soruyor.

**5** – Başlangıç $s$ ve kabul $f$ ekle: $s \xrightarrow{\varepsilon} q_0$, $q_0 \xrightarrow{\varepsilon} f$, $q_1 \xrightarrow{\varepsilon} f$. $q_1$'i ele: $q_0 \to q_1$ (`a`), $q_1 \to q_1$ (`a`), $q_1 \to q_0$ (`b`), $q_1 \to f$ (ε) yolları $q_0 \to q_0$: `aa*b` ve $q_0 \to f$: `aa*` kenarlarını veriyor. $q_0$'ı ele: $s \to f$: `(aa*b)*(ε|aa*)`. Bu, `(a|ab)*` ile aynı dil (her ikisi de "`bb` yok, `b` ile başlamıyor"), ama çok farklı görünüyor. Durum eleme sırası sonucu değiştiriyor, ve en kısa düzenli ifadeyi bulmak genel olarak zor bir problem.

</details>

---

## Kaynaklar

- Stephen C. Kleene, "Representation of Events in Nerve Nets and Finite Automata", *Automata Studies*, Princeton, 1956.
- Ken Thompson, "Programming Techniques: Regular Expression Search Algorithm", *Communications of the ACM*, 11(6), 1968.
- Russ Cox, "Regular Expression Matching Can Be Simple And Fast (but is slow in Java, Perl, PHP, Python, Ruby, ...)", 2007 (swtch.com/~rsc/regexp/regexp1.html): bu dersteki motorun ve patolojik örneğin kaynağı.
- Michael Sipser, *Introduction to the Theory of Computation* (3. baskı), Bölüm 1.3 ("Regular Expressions"), Lemma 1.55 ve 1.60.
- James C. Davis ve diğerleri, "The Impact of Regular Expression Denial of Service (ReDoS) in Practice", ESEC/FSE 2018; ve Cloudflare'in 2 Temmuz 2019 kesinti raporu.

**Sıradaki ders:** DFA küçültme. Alt küme yapısının ürettiği fazla durumları bulup birleştirmek, Hopcroft algoritması, ve Faz 6'daki denklik bağıntılarıyla bağlantısı.
