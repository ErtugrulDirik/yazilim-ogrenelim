---
title: "19.2 Terim yeniden yazma sistemleri"
description: "Faz 12'deki sadeleştiricinin biçimsel hali: imza, terim, konum, ikame, kural ve indirgeme bağıntısı; redeks ve normal form; kural dosyasını okuyup herhangi bir terimi normal forma indiren 170 satırlık genel bir C motoru (hash-consing, eşleştirme, yerleştirme); Peano aritmetiğinde 2·3'ün 11 adımlık izi; en içteki ve en dıştaki stratejilerin farkı (ilk(0, dongu) birinde 1 adımda biter, ötekinde hiç bitmez; carp(0, fib(20)) 1 adıma karşı 91 992 adım); hash-consing ile normal form önbelleğinin fib(20)'yi 91 991 adımdan 10 984'e indirmesi; mantık sadeleştirmesi, değişmeliliğin neden kural olarak yazılamadığı ve konfluens olmayan bir sistemin iki ayrı normal formu."
---

Ders 12.12'de bir sadeleştirici yazdık: `A + 0 -> A`, `A - A -> 0` gibi kurallar, desen eşleştirme, aşağıdan yukarı uygulama, sabit noktaya kadar tekrar. O ders bir araç yazıyordu; bu ders aynı fikrin **kuramını** kuruyor. Kuram önemli, çünkü bu fazın sonraki beş dersi şu sorulara cevap arıyor: kurallar bir gün durur mu (sonlanma)? Kuralları farklı sırada uygulamak farklı sonuç verir mi (konfluens)? İyi bir kural kümesi otomatik olarak üretilebilir mi (Knuth–Bendix)? Kuralların sırası hiç önemsiz hale getirilebilir mi (e-graph)? Bu soruları sorabilmek için önce neyin konuşulduğunu kesin tanımlamak gerekiyor.

---

## 1. Tanımlar

**İmza.** Her birinin bir **arite**si (argüman sayısı) olan fonksiyon sembolleri kümesi: Σ = { `0`/0, `s`/1, `topla`/2, `carp`/2 }. Aritesi 0 olan semboller sabit.

**Terim.** Σ'nın sembolleri ve bir değişken kümesi V'den kurulan ağaçlar: her değişken bir terim; `f` aritesi *n* olan bir sembol ve *t₁*, ..., *tₙ* terim ise `f(t₁, ..., tₙ)` bir terim. Faz 12'deki ifade ağacı tam olarak buydu.

**Konum.** Bir terimin içindeki bir alt terimin adresi, kökten başlayan argüman numaraları dizisi. `topla(s(X), Y)`'de ε (boş dizi) bütün terim, `1` → `s(X)`, `1.1` → `X`, `2` → `Y`. *t*'nin *p* konumundaki alt terimi *t*|ₚ, onun yerine *u* konmuş hali *t*[*u*]ₚ.

**İkame.** Değişkenlerden terimlere bir eşleme, σ = {`X` ↦ `0`, `Y` ↦ `s(0)`}. *t*σ, *t*'deki her değişkenin yerine σ'daki karşılığını koymak.

**Kural.** *l* → *r* biçiminde bir terim çifti; iki koşulla: *l* bir değişken değil ve *r*'deki her değişken *l*'de de geçiyor (yoksa sağ taraf "yoktan" terim üretir).

**İndirgeme.** Bir terim yeniden yazma sistemi (TRS) *R*, bir kural kümesi. *s* →_R *t* ancak ve ancak bir *l* → *r* ∈ *R*, bir *p* konumu ve bir σ ikamesi için

$$
s|_p = l\sigma \quad \text{ve} \quad t = s[r\sigma]_p.
$$

Yani: *s*'nin bir yerinde kuralın sol tarafının bir örneği var; orayı sağ tarafın aynı ikameyle kurulmuş örneğiyle değiştir. *s*|ₚ = *l*σ olan alt terime **redeks** (reducible expression) deniyor. →* bu bağıntının yansımalı-geçişli kapanışı (sıfır ya da daha fazla adım; Ders 6.6). Hiç redeksi olmayan terim **normal form**da.

Bu tanımların her birinin C'de bir karşılığı var: terim bir yapı, konum bir özyineleme, ikame bir dizi, indirgeme iki fonksiyon (`eslestir` ve `yerlestir`).

## 2. Motor

`yaz` aracı bir kural dosyasını okuyup verilen terimi normal forma indiriyor. Sözdizimi Baader–Nipkow'unki gibi önek biçiminde: `ad(arguman, ...)`, büyük harfle başlayan adlar değişken, her kural `sol -> sag.` biçiminde. Kolaylık olsun diye bir sayı, `s(...s(0)...)` yerine geçiyor.

```c
/* yaz.c: genel bir terim yeniden yazma motoru (Ders 19.2).
   kullanim: yaz kurallar.kural 'terim' [-ic | -dis] [-iz] [-bellek]
   -ic: en soldaki en icteki redeks (varsayilan), -dis: en soldaki en distaki,
   -iz: her adimi yaz, -bellek: hash-consing ile normal form onbellegi (yalniz -ic) */
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ---- semboller: buyuk harfle baslayan ad degisken ---- */
#define EN_COK_SEMBOL 256
static char *sad[EN_COK_SEMBOL];
static int nsembol;
static int sembol(const char *s, int n) {
    for (int i = 0; i < nsembol; i++) if ((int)strlen(sad[i]) == n && !strncmp(sad[i], s, n)) return i;
    sad[nsembol] = strndup(s, n);
    return nsembol++;
}
static int degisken_mi(int s) { return isupper((unsigned char)sad[s][0]); }

/* ---- terimler: hash-consing, her terim bir kez var; ayni terim = ayni numara ---- */
#define EN_COK_TERIM (1 << 22)
typedef struct { int f, n, a[3]; } Terim;
static Terim T[EN_COK_TERIM];
static int nterim, tablo[1 << 23];
static int terim(int f, int n, const int *a) {
    unsigned h = (unsigned)f * 2654435761u;
    for (int i = 0; i < n; i++) h = (h ^ (unsigned)a[i]) * 0x9E3779B1u;
    for (unsigned i = h & ((1 << 23) - 1);; i = (i + 1) & ((1 << 23) - 1)) {
        int t = tablo[i] - 1;
        if (t < 0) break;
        if (T[t].f == f && T[t].n == n && !memcmp(T[t].a, a, n * sizeof *a)) return t;
    }
    if (nterim == EN_COK_TERIM) { fprintf(stderr, "terim tablosu doldu\n"); exit(1); }
    T[nterim].f = f; T[nterim].n = n; memcpy(T[nterim].a, a, n * sizeof *a);
    for (unsigned i = h & ((1 << 23) - 1);; i = (i + 1) & ((1 << 23) - 1))
        if (!tablo[i]) { tablo[i] = nterim + 1; break; }
    return nterim++;
}
```

Terimler **hash-consing** ile tutuluyor: bir terim kurulmadan önce aynı sembol ve aynı argümanlarla kurulmuş bir terim var mı diye bir hash tablosuna (Ders 8.15'teki açık adresleme) bakılıyor; varsa onun numarası dönüyor. Sonuç: iki terim ancak ve ancak numaraları aynıysa eşit. Terim eşitliği, ağaçları dolaşmak yerine tek bir tamsayı karşılaştırması. Bu fikir Ders 19.5'teki e-graph'ın temeli olacak.

```c
/* ---- ayristirici: terim := ad | sayi | ad '(' terim {',' terim} ')' ; sayi n = s(...s(0)) ---- */
static const char *p;
static void bosluk(void) { for (;;) { while (isspace((unsigned char)*p)) p++; if (*p != '#') return; while (*p && *p != '\n') p++; } }
static int ayristir(void) {
    bosluk();
    if (isdigit((unsigned char)*p)) {
        int n = (int)strtol(p, (char **)&p, 10), t = terim(sembol("0", 1), 0, NULL), s = sembol("s", 1);
        while (n--) t = terim(s, 1, &t);
        return t;
    }
    const char *b = p;
    while (isalnum((unsigned char)*p) || *p == '_') p++;
    if (p == b) { fprintf(stderr, "terim bekleniyordu: %.20s\n", p); exit(1); }
    int f = sembol(b, (int)(p - b)), a[3], n = 0;
    bosluk();
    if (*p == '(') {
        p++;
        do { if (n == 3) { fprintf(stderr, "en fazla 3 arguman\n"); exit(1); } a[n++] = ayristir(); bosluk(); } while (*p == ',' && p++);
        if (*p++ != ')') { fprintf(stderr, "')' eksik\n"); exit(1); }
    }
    return terim(f, n, a);
}

/* ---- yazdirma: s^n(0) sayi olarak ---- */
static void yazdir(int t, FILE *o) {
    int n = 0, u = t;
    while (!strcmp(sad[T[u].f], "s") && T[u].n == 1) { u = T[u].a[0]; n++; }
    if (!strcmp(sad[T[u].f], "0") && T[u].n == 0) { fprintf(o, "%d", n); return; }
    fputs(sad[T[t].f], o);
    if (!T[t].n) return;
    fputc('(', o);
    for (int i = 0; i < T[t].n; i++) { if (i) fputs(", ", o); yazdir(T[t].a[i], o); }
    fputc(')', o);
}
```

Tanımların kalbi iki fonksiyon. `eslestir(l, t)`, *t* = *l*σ olan bir σ arıyor ve bulursa `ikame` dizisine yazıyor; `yerlestir(r)`, *r*σ'yı kuruyor:

```c
/* ---- kurallar, eslestirme, yerine koyma ---- */
typedef struct { int sol, sag; } Kural;
static Kural K[512];
static int nkural;
static int ikame[EN_COK_SEMBOL];               /* degisken sembolu -> terim + 1 */
static int eslestir(int desen, int t) {
    if (degisken_mi(T[desen].f)) {
        int v = T[desen].f;
        if (ikame[v]) return ikame[v] - 1 == t;  /* dogrusal olmayan desen: ayni terim olmali */
        ikame[v] = t + 1; return 1;
    }
    if (T[desen].f != T[t].f || T[desen].n != T[t].n) return 0;
    for (int i = 0; i < T[t].n; i++) if (!eslestir(T[desen].a[i], T[t].a[i])) return 0;
    return 1;
}
static int yerlestir(int t) {
    if (degisken_mi(T[t].f)) return ikame[T[t].f] - 1;
    int a[3];
    for (int i = 0; i < T[t].n; i++) a[i] = yerlestir(T[t].a[i]);
    return terim(T[t].f, T[t].n, a);
}
static long adim, sinir = 2000000;
static int iz;
static int kokte_yaz(int t) {                  /* ilk eslesen kurali kokte uygula; yoksa -1 */
    for (int r = 0; r < nkural; r++) {
        memset(ikame, 0, sizeof ikame);
        if (eslestir(K[r].sol, t)) {
            if (++adim > sinir) { printf("%ld adimda durduruldu (sonlanmiyor olabilir)\n", sinir); exit(0); }
            return yerlestir(K[r].sag);
        }
    }
    return -1;
}
```

`ve(X, X) -> X` gibi bir kuralda `X` iki kez geçiyor (**doğrusal olmayan** desen); ikinci geçişte eşleşen terimin ilkiyle **aynı** olması gerekiyor. Hash-consing sayesinde bu denetim `ikame[v] - 1 == t`, tek bir karşılaştırma.

Son parça, **hangi** redeksin seçileceği: bir **strateji**.

```c
/* en soldaki en icteki: once argumanlar normal forma, sonra kok */
static int *nf;                                /* -bellek: terim -> normal form + 1 */
static char normal[EN_COK_TERIM];              /* normal oldugu bilinen terimler: her zaman gecerli */
static int ic(int t) {
    if (normal[t]) return t;
    if (nf && nf[t]) return nf[t] - 1;
    int u = t;
    for (;;) {                                 /* kok yeniden yazildikca dongu; ozyineleme yalniz argumanlara */
        int a[3];
        for (int i = 0; i < T[u].n; i++) a[i] = ic(T[u].a[i]);
        if (T[u].n) u = terim(T[u].f, T[u].n, a);
        int v = kokte_yaz(u);
        if (v < 0) break;
        if (iz) { printf("  "); yazdir(u, stdout); printf("  ->  "); yazdir(v, stdout); printf("\n"); }
        u = v;
    }
    normal[u] = 1;
    if (nf) nf[t] = u + 1;
    return u;
}
/* en soldaki en distaki: tek adim; once kok, sonra soldan saga argumanlar */
static int dis_adim(int t) {
    int v = kokte_yaz(t);
    if (v >= 0) return v;
    for (int i = 0; i < T[t].n; i++) {
        int u = dis_adim(T[t].a[i]);
        if (u >= 0) { int a[3]; memcpy(a, T[t].a, sizeof a); a[i] = u; return terim(T[t].f, T[t].n, a); }
    }
    return -1;
}

int main(int argc, char **argv) {
    if (argc < 3) { fprintf(stderr, "kullanim: yaz kurallar.kural 'terim' [-ic|-dis] [-iz] [-bellek]\n"); return 2; }
    int dis = 0, bellek = 0;
    for (int i = 3; i < argc; i++) {
        if (!strcmp(argv[i], "-dis")) dis = 1; else if (!strcmp(argv[i], "-iz")) iz = 1;
        else if (!strcmp(argv[i], "-bellek")) bellek = 1;
    }
    FILE *f = fopen(argv[1], "r");
    if (!f) { perror(argv[1]); return 1; }
    static char metin[1 << 16];
    metin[fread(metin, 1, sizeof metin - 1, f)] = 0;
    fclose(f);
    for (p = metin; bosluk(), *p;) {           /* kural := terim '->' terim '.' */
        K[nkural].sol = ayristir(); bosluk();
        if (p[0] != '-' || p[1] != '>') { fprintf(stderr, "'->' bekleniyordu\n"); return 1; }
        p += 2;
        K[nkural].sag = ayristir(); bosluk();
        if (*p++ != '.') { fprintf(stderr, "'.' eksik\n"); return 1; }
        nkural++;
    }
    p = argv[2];
    int t = ayristir(), r;
    if (bellek) nf = calloc(EN_COK_TERIM, sizeof *nf);
    if (dis) {
        r = t;
        for (int u; (u = dis_adim(r)) >= 0; r = u)
            if (iz) { printf("  "); yazdir(u, stdout); printf("\n"); }
    } else r = ic(t);
    yazdir(t, stdout); printf("  ->*  "); yazdir(r, stdout);
    printf("   (%ld adim, %d farkli terim)\n", adim, nterim);
    return 0;
}
```

**En içteki** strateji önce argümanları normal forma indiriyor, sonra köke bakıyor: Faz 17'deki değerle çağırmanın (call-by-value, Ders 17.4) terim yeniden yazmadaki karşılığı. **En dıştaki** strateji her adımda kökten başlayıp bulduğu ilk redeksi yeniden yazıyor: adla çağırmanın karşılığı. `normal` dizisi bir kez normal forma inmiş terimleri işaretliyor; aynı terim bir daha görülünce dolaşılmıyor. Bu yalnızca bir hızlandırma, adım sayısını değiştirmiyor.

## 3. Peano aritmetiği

Doğal sayılar `0` ve ardıl `s` ile; toplama ve çarpma ilkokuldan bildiğimiz özyinelemeli tanımlar:

```text
# peano.kural: dogal sayilar 0 ve s(X) ile; toplama, carpma, fibonacci
topla(0, Y) -> Y.
topla(s(X), Y) -> s(topla(X, Y)).
carp(0, Y) -> 0.
carp(s(X), Y) -> topla(Y, carp(X, Y)).
fib(0) -> 0.
fib(s(0)) -> 1.
fib(s(s(X))) -> topla(fib(s(X)), fib(X)).
```

```text
$ ./yaz peano.kural 'carp(2, 3)' -iz
  carp(2, 3)  ->  topla(3, carp(1, 3))
  carp(1, 3)  ->  topla(3, carp(0, 3))
  carp(0, 3)  ->  0
  topla(3, 0)  ->  s(topla(2, 0))
  topla(2, 0)  ->  s(topla(1, 0))
  topla(1, 0)  ->  s(topla(0, 0))
  topla(0, 0)  ->  0
  topla(3, 3)  ->  s(topla(2, 3))
  topla(2, 3)  ->  s(topla(1, 3))
  topla(1, 3)  ->  s(topla(0, 3))
  topla(0, 3)  ->  3
carp(2, 3)  ->*  6   (11 adim, 44 farkli terim)
```

Her satır bir indirgeme adımı; solda redeks, sağda onun yerine konan terim. Burada "hesaplama" diye ayrı bir kavram yok: `2 · 3 = 6` olduğu, yalnızca eşitlikleri soldan sağa uygulayarak çıktı. Bu fazın bütün üreticileri aynı fikrin genişletilmiş hali: bir **eşitlik** kümesi ve onları uygulayan bir motor.

Bu sistemin iki önemli özelliği var. Her terim sonlu adımda normal forma iniyor (**sonlanma**) ve hangi redeksi önce seçersek seçelim aynı normal forma ulaşıyoruz (**konfluens**). İkisi birlikte, her terimin **tek** bir normal formu olduğunu söylüyor; bu yüzden `carp(2, 3)`'ün "değeri" anlamlı. Bir sonraki ders bu iki özelliğin nasıl ispatlandığını gösteriyor. Şimdilik ikisi de yoksa ne olduğuna bakalım.

## 4. Strateji

```text
# tembel.kural: ilk argumani dondurur; dongu kendine yazilir
ilk(X, Y) -> X.
dongu -> dongu.
```

```text
$ ./yaz tembel.kural 'ilk(0, dongu)' -dis
ilk(0, dongu)  ->*  0   (1 adim, 6 farkli terim)
$ ./yaz tembel.kural 'ilk(0, dongu)'
2000000 adimda durduruldu (sonlanmiyor olabilir)
```

Sistem sonlanmıyor (`dongu -> dongu` sonsuza kadar uygulanabilir), ama `ilk(0, dongu)`'nun bir normal formu var: `0`. En dıştaki strateji onu tek adımda buluyor, çünkü `ilk` hiç kullanmayacağı ikinci argümanına dokunmuyor. En içteki strateji önce `dongu`'yu normal forma indirmeye çalışıyor ve hiç bitirmiyor. Ders 17.4'teki sonuç burada aynen geçerli: bir normal form varsa en soldaki en dıştaki strateji onu bulur (ortogonal sistemlerde; O'Donnell, 1977), en içteki bulamayabilir.

Sonlanan sistemlerde bile stratejinin maliyeti çok farklı olabiliyor:

```text
$ ./yaz peano.kural 'carp(0, fib(20))'
carp(0, fib(20))  ->*  0   (91992 adim, 28730 farkli terim)
$ ./yaz peano.kural 'carp(0, fib(20))' -dis
carp(0, fib(20))  ->*  0   (1 adim, 41 farkli terim)
$ ./yaz peano.kural 'carp(10, 10)'
carp(10, 10)  ->*  100   (121 adim, 350 farkli terim)
$ ./yaz peano.kural 'carp(10, 10)' -dis
carp(10, 10)  ->*  100   (121 adim, 6290 farkli terim)
```

`carp(0, Y) -> 0` ikinci argümanı atıyor; en içteki strateji onu 91 991 adımda boşuna hesaplıyor. Öte yandan `carp(10, 10)`'da adım sayısı aynı ama en dıştaki strateji 18 kat daha çok terim kuruyor: `carp(s(X), Y) -> topla(Y, carp(X, Y))` sağ tarafında `Y`'yi kopyalıyor ve henüz değerlendirilmemiş `Y`'ler terimin içinde birikiyor. Bu, adla çağırmanın bilinen sorunu; çözümü, kopyaları **paylaşmak** (call-by-need). Hash-consing'li terimlerde paylaşım kendiliğinden var: aynı alt terim bellekte bir kez duruyor.

## 5. Paylaşımın ödülü: önbellek

Hash-consing bir adım daha atmamızı sağlıyor. Aynı terim her zaman aynı numarayı taşıdığına göre, bir terimin normal formunu bir kez hesaplayıp **numarasıyla** saklayabiliriz (`-bellek`). Sonlanan ve konfluent bir sistemde bu her zaman güvenli: bir terimin tek bir normal formu var.

```text
$ ./yaz peano.kural 'fib(20)'
fib(20)  ->*  6765   (91991 adim, 28728 farkli terim)
$ ./yaz peano.kural 'fib(20)' -bellek
fib(20)  ->*  6765   (10984 adim, 28728 farkli terim)
```

| terim | önbelleksiz | önbellekli |
| --- | --- | --- |
| `fib(10)` | 500 | 107 |
| `fib(15)` | 6 929 | 1 015 |
| `fib(20)` | 91 991 | 10 984 |

Önbelleksiz sürümde `fib(k)` alt terimi defalarca normal forma indiriliyor: adım sayısı her 5'te yaklaşık 13 kat (φ⁵ ≈ 11 ile Peano toplamasının bedeli). Önbellekli sürümde her `fib(k)` bir kez hesaplanıyor; kalan adımların neredeyse hepsi toplamaların kendisi (10 984 ≈ fib(21) = 10 946). Faz 9'daki dinamik programlama, burada hiçbir ek kod yazmadan, yalnızca terimleri **paylaşarak** ortaya çıktı.

## 6. Faz 12'nin sadeleştiricisi, yeniden

Ders 12.12'deki sadeleştiricinin mantık kısmı:

```text
# mantik.kural: Faz 12 sadelestiricisinin mantik parcasi, terim yeniden yazma olarak
ve(dogru, X) -> X.
ve(X, dogru) -> X.
ve(yanlis, X) -> yanlis.
ve(X, yanlis) -> yanlis.
ve(X, X) -> X.
veya(dogru, X) -> dogru.
veya(X, dogru) -> dogru.
veya(yanlis, X) -> X.
veya(X, yanlis) -> X.
veya(X, X) -> X.
degil(dogru) -> yanlis.
degil(yanlis) -> dogru.
degil(degil(X)) -> X.
degil(ve(X, Y)) -> veya(degil(X), degil(Y)).
degil(veya(X, Y)) -> ve(degil(X), degil(Y)).
```

```text
$ ./yaz mantik.kural 'degil(ve(a, veya(degil(b), yanlis)))' -iz
  veya(degil(b), yanlis)  ->  degil(b)
  degil(ve(a, degil(b)))  ->  veya(degil(a), degil(degil(b)))
  degil(degil(b))  ->  b
degil(ve(a, veya(degil(b), yanlis)))  ->*  veya(degil(a), b)   (3 adim, 37 farkli terim)
$ ./yaz mantik.kural 've(veya(p, q), degil(degil(veya(q, p))))'
ve(veya(p, q), degil(degil(veya(q, p))))  ->*  ve(veya(p, q), veya(q, p))   (4 adim, 40 farkli terim)
```

İkinci sonuç yarım kaldı: `veya(p, q)` ile `veya(q, p)` aynı şey, `ve(X, X) -> X` uygulanmalıydı. Sistem bunu göremiyor, çünkü iki terim **sözdizimsel olarak** farklı. Çözüm olarak akla gelen ilk kural işe yaramıyor:

```text
$ cat degis.kural
topla(X, Y) -> topla(Y, X).
$ ./yaz degis.kural 'topla(a, b)'
2000000 adimda durduruldu (sonlanmiyor olabilir)
```

Değişmelilik bir **yönsüz** eşitlik; onu bir yöne çevirmek sonsuz döngü üretiyor (`topla(a, b) → topla(b, a) → topla(a, b) → ...`). Ders 12.12'nin çözümü bir **kanonik sıra** idi: değişmeli işlemlerin argümanlarını sabit bir sıraya dizmek ve kuralları da o sırayla yazmak. Ders 19.3 bu çözümü genelleştiriyor (sıralı yeniden yazma ve tamamlama), Ders 19.5–19.6 ise sorunu kökünden kaldırıyor: e-graph'ta eşitlikler yönsüz tutuluyor.

## 7. Konfluens olmayınca

```text
# ikili.kural: konfluens olmayan bir sistem
f(a) -> b.
a -> c.
```

```text
$ ./yaz ikili.kural 'f(a)' -dis
f(a)  ->*  b   (1 adim, 4 farkli terim)
$ ./yaz ikili.kural 'f(a)'
f(a)  ->*  f(c)   (1 adim, 5 farkli terim)
```

Aynı terim, iki strateji, iki farklı normal form: `b` ve `f(c)`. İki kural `f(a)` teriminde **çakışıyor**: biri kökte, öteki `a` alt teriminde uygulanabiliyor ve biri uygulanınca öteki artık uygulanamıyor. Bir kod üreticisi açısından bu, çıktının **kuralların uygulanma sırasına** bağlı olması demek. Faz 16'daki "geçiş sırası problemi" (phase ordering, Ders 16.10'un son bölümü) bunun derleyicideki karşılığıydı. Ders 19.3'te bu çakışmaların (**kritik çiftler**) nasıl bulunduğunu ve kurallar eklenerek nasıl giderildiğini göreceğiz.

---

## Alıştırmalar

**1** – `peano.kural`'a üs almayı ekle: `us(X, 0) -> 1.` ve `us(X, s(Y)) -> carp(X, us(X, Y)).` `us(2, 10)`'u iki stratejiyle normal forma indir; adım ve terim sayılarını karşılaştır.

**2** – `carp(s(X), Y) -> topla(Y, carp(X, Y))` yerine `carp(s(X), Y) -> topla(carp(X, Y), Y)` yazsaydık `carp(10, 10)` kaç adım sürerdi? Neden?

**3** – `-bellek` seçeneği konfluent olmayan bir sistemde neden yanlış sonuç verebilir? `ikili.kural` üzerinde bir örnek kur.

**4** – Liste işlemleri için kurallar yaz: boş liste `bos`, eleman ekleme `ekle(X, L)`, birleştirme `birlestir(L, M)` ve ters çevirme `ters(L)`. `ters` için `birlestir`'i kullanan saf tanım ile bir biriktirici (`ters2(L, A)`) kullanan tanımın adım sayılarını 20 elemanlı bir listede karşılaştır.

<details>
<summary>Cevaplar</summary>

**1** – En içteki strateji: `us(2, 10) ->* 1024   (2107 adim, 4200 farkli terim)`. En dıştaki strateji aynı terimde `terim tablosu doldu` hatasıyla duruyor: dört milyondan fazla terim kuruyor. Sebep `carp(s(X), Y) -> topla(Y, carp(X, Y))`'nin `Y`'yi kopyalaması; burada `Y` henüz değerlendirilmemiş bir `us(2, k)` terimi ve her kopya kendi başına açılıp yeni terimler üretiyor. `carp(10, 10)`'daki 350'ye karşı 6 290 farkının üstel büyümüş hali: adla çağırma, paylaşım (call-by-need) olmadan iş tekrarlıyor.

**2** – `topla(carp(X, Y), Y)` ilk argümanı üzerinden özyineleniyor; `topla` ise ilk argümanını tüketiyor. `carp(k, 10)`'un değeri `10k` olduğu için her `topla` yaklaşık `10k` adım sürer: 10 · (0 + 1 + ... + 9) = 450 toplama adımına çarpma ve `topla(0, Y)` adımları eklenince `yaz` 471 adım sayıyor. Orijinal tanımda `topla(Y, ...)` her seferinde yalnızca `Y = 10` adım sürüyordu: 121 adım. Aynı fonksiyon, argüman sırası yüzünden 4 kat yavaş.

**3** – Önbellek, bir terimin normal formunun **tek** olduğunu varsayıyor ve bir kez bulunanı terimin geçtiği **her yerde** kullanıyor. Konfluent olmayan bir sistemde hangi normal formun bulunacağı stratejiye bağlı; önbellek bunu kalıcı kılıyor. `ikili.kural`'a `g(X, Y) -> h(X, Y).` ekleyip `g(a, f(a))`'yı dene: `-bellek` ile `h(c, f(c))`, `-dis` ile `h(c, b)`. Önbellekli sürümde `a ↦ c` bir kez kaydedildi ve `f(a)`'nın içindeki `a` da aynı numaralı terim olduğu için `c` oldu; `f(a) -> b`'nin uygulanma şansı kalmadı. Konfluent bir sistemde iki sonuç aynı olurdu.

**4** – Saf tanım (`birlestir(bos, M) -> M.`, `birlestir(ekle(X, L), M) -> ekle(X, birlestir(L, M)).` ile): `ters(bos) -> bos.`, `ters(ekle(X, L)) -> birlestir(ters(L), ekle(X, bos)).` Her `birlestir` sol listenin uzunluğu kadar adım sürdüğü için toplam O(n²): 20 eleman için 20 · 21 / 2 = 210 `birlestir` adımı + 21 `ters` adımı; `yaz` 231 adım sayıyor. Biriktiricili tanım: `ters2(bos, A) -> A.`, `ters2(ekle(X, L), A) -> ters2(L, ekle(X, A)).` `yaz` 21 adım sayıyor. Aynı fonksiyonun iki tanımı arasında asimptotik fark: bir kural kümesini başka bir kural kümesine "optimize etmek", bu fazın asıl konusu.

</details>

---

## Kaynaklar

- Franz Baader ve Tobias Nipkow, *Term Rewriting and All That*, Cambridge University Press, 1998, Bölüm 2–4.
- Nachum Dershowitz ve Jean-Pierre Jouannaud, "Rewrite Systems", *Handbook of Theoretical Computer Science*, Cilt B, 1990.
- Michael J. O'Donnell, *Computing in Systems Described by Equations*, LNCS 58, Springer, 1977.
- Jean-Christophe Filliâtre ve Sylvain Conchon, "Type-Safe Modular Hash-Consing", *ML Workshop* 2006.
- Terese, *Term Rewriting Systems*, Cambridge University Press, 2003.

**Sıradaki ders:** Sonlanma ve konfluens. Terim sıralamaları (LPO), birleştirme, kritik çiftler ve grup aksiyomlarından on kurallı tam bir sistem çıkaran Knuth–Bendix tamamlama algoritması.
