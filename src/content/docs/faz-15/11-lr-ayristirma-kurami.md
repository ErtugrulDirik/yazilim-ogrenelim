---
title: "15.11 LR ayrıştırma kuramı"
description: "Aşağıdan yukarı ayrıştırma: kaydır ve indirge, tutamaçlar ve sağdan türetmenin tersten kurulması; LR(0) öğeleri, kapanış ve geçiş işlemleri, ve öğe kümelerinin kanonik topluluğu; ifade grameri için 12 durumu elle ve programla kurmak; SLR tablosu, FOLLOW kümeleriyle indirgemeler ve id + id * id'nin 14 adımlık izi; kaydırma/indirgeme ve indirgeme/indirgeme çakışmaları; SLR'nin çözemediği atama grameri, LR(1) öğeleri ve ileri bakışlar, 14 LR(1) durumunun çekirdeklerine göre 10 LALR durumuna birleştirilmesi; belirsiz bir ifade gramerinin 4 çakışması ve önceliklerle çözülmesi."
---

Ders 15.6'daki LL ayrıştırıcıları **yukarıdan aşağı** çalışıyordu: başlangıç simgesinden başlayıp, girdiyi okuyarak hangi kuralın uygulanacağını **önceden** tahmin ediyordu. Bu derste tersini yapan bir aileye bakıyoruz: **aşağıdan yukarı** ayrıştırıcılar, girdinin token'larından başlayıp onları kurallarla birleştirerek başlangıç simgesine ulaşıyor. Karar, bir kuralın sağ tarafının **tamamı** görüldükten sonra veriliyor, ve bu, LR ayrıştırıcılarını LL'den daha güçlü kılıyor: sol özyinelemeli gramerler, örneğin, LR için hiçbir sorun değil.

LR ayrıştırıcıları elle yazılmıyor; tabloları bir program üretiyor. Bison, Yacc ve Menhir bu tür üreteçler (Ders 15.12). Bu derste o programın küçük bir sürümünü yazıyoruz, ve tabloları üretmenin üç yolunu karşılaştırıyoruz: SLR, LR(1) ve LALR(1).

---

## 1. Kaydır ve indirge

Bir aşağıdan yukarı ayrıştırıcının iki eylemi var:

- **Kaydır** (shift): bir sonraki token'ı yığına koy.
- **İndirge** (reduce): yığının tepesindeki simgeler bir kuralın sağ tarafıysa, onları çıkar ve kuralın sol tarafını koy.

`id + id * id`'yi `E → E + T | T`, `T → T * F | F`, `F → ( E ) | id` gramerine göre ayrıştırmak:

| yığın | girdi | eylem |
|---|---|---|
| | `id + id * id` | kaydır |
| `id` | `+ id * id` | indirge `F → id` |
| `F` | `+ id * id` | indirge `T → F` |
| `T` | `+ id * id` | indirge `E → T` |
| `E` | `+ id * id` | kaydır |
| `E +` | `id * id` | kaydır, indirge `F → id`, indirge `T → F` |
| `E + T` | `* id` | **kaydır** (indirgeme değil!) |
| `E + T *` | `id` | kaydır, indirge `F → id` |
| `E + T * F` | | indirge `T → T * F` |
| `E + T` | | indirge `E → E + T` |
| `E` | | kabul |

Okunan indirgeme dizisini tersten okursak, `E`'den girdiye giden **en sağ türetmeyi** buluyoruz. LR'nin adı buradan: girdiyi soldan sağa okuyor (**L**), en sağ türetmeyi (**R**ightmost) tersten kuruyor.

Algoritmanın bütün zorluğu, kalın yazılı satırda: yığında `E + T` varken `E → E + T` ile indirgemek de mümkün, ama doğru eylem `*`'yı kaydırmak. Yığının tepesindeki, indirgenmesi **doğru** olan sağ tarafa **tutamaç** (handle) deniyor. Bir LR ayrıştırıcısı, tutamacı bulmak için yığının içeriğini bir **DFA** ile tanıyor. Yığındaki simge dizilerinin (uygun önekler, viable prefixes) kümesi düzenli bir dil, dolayısıyla bir DFA tanıyabiliyor (Ders 14.2). Bu, Faz 14'ün en şaşırtıcı sonuçlarından biri.

---

## 2. LR(0) öğeleri

DFA'nın durumları **öğe kümeleri**. Bir **LR(0) öğesi**, sağ tarafında bir nokta olan bir kural: `E → E . + T` "bir `E` gördüm, şimdi bir `+` ve bir `T` bekliyorum" demek. Bir durum, ayrıştırıcının o anda "olabileceği" bütün yerlerin kümesi.

İki işlem:

- **Kapanış**: `A → α . B β` öğesi kümedeyse, her `B → γ` kuralı için `B → . γ` de kümeye eklenir. (`B` bekliyorsak, `B`'nin bir sağ tarafının başındayız.) Ders 14.3'teki ε-kapanışın karşılığı.
- **Geçiş**: `goto(I, X)`, `I`'daki `A → α . X β` öğelerinin noktası `X`'in ötesine kaydırılmış hallerinin kapanışı. Ders 14.3'teki alt küme yapısının bir adımı.

Gramere bir başlangıç kuralı ekleniyor: `S' → E`. İlk durum `{S' → . E}`'nin kapanışı. Elle:

- `S' → . E`, `E`'yi bekliyor: `E → . E + T` ve `E → . T` eklenir.
- `E → . T`, `T`'yi bekliyor: `T → . T * F` ve `T → . F`.
- `T → . F`, `F`'yi bekliyor: `F → . ( E )` ve `F → . id`.

Bu, programın çıktısındaki **durum 0**. `goto(0, E)`, noktası `E`'den önce olan iki öğeyi ilerletiyor: `{S' → E ., E → E . + T}` (durum 1). `goto(0, id)` = `{F → id .}` (durum 5). Bütün durumlar ve geçişler bulunana kadar bu sürüyor; sonuç, 12 durumlu bir DFA.

```c
/* lr.c: bir gramerin LR(0) durumlarini kurar; SLR ve LALR(1) tablolarini uretir, cakismalari raporlar
   ve bir girdiyi tabloyla adim adim ayristirir. */
#include <stdbool.h>
#include <stdio.h>
#include <string.h>

enum { AZ = 64, AZ_KURAL = 64, AZ_OGE = 256, AZ_DURUM = 128 };
static char simge[AZ][16]; static int sn;      /* 0: ε, 1: $ */
static bool degisken[AZ];
static int sol[AZ_KURAL], sag[AZ_KURAL][8], uzun[AZ_KURAL], kn;
static bool first[AZ][AZ], follow[AZ][AZ];

static int bul(const char *s) {
    for (int i = 0; i < sn; i++) if (!strcmp(simge[i], s)) return i;
    strcpy(simge[sn], s);
    return sn++;
}

/* ---- gramer okuma ve FIRST/FOLLOW (Ders 15.6'daki ll1.c'nin aynisi) ---- */
static void gramer_oku(const char *metin) {
    sn = kn = 0; memset(degisken, 0, sizeof degisken);
    bul("ε"); bul("$");
    int S_ = bul("S'"); degisken[S_] = true;
    sol[kn] = S_; uzun[kn] = 1; kn++;            /* 0. kural: S' -> S (genisletilmis gramer) */
    char kopya[2048]; strcpy(kopya, metin);
    bool ilk = true;
    for (char *satir = strtok(kopya, "\n"); satir; satir = strtok(NULL, "\n")) {
        char A_ad[16]; sscanf(satir, "%15s", A_ad);
        int A = bul(A_ad); degisken[A] = true;
        if (ilk) { sag[0][0] = A; ilk = false; }
        char *p = strstr(satir, "->") + 2;
        for (;;) {
            sol[kn] = A; uzun[kn] = 0;
            char t[16]; int n;
            while (sscanf(p, "%15s%n", t, &n) == 1 && strcmp(t, "|")) { if (strcmp(t, "ε")) sag[kn][uzun[kn]++] = bul(t); p += n; }
            kn++;
            if (sscanf(p, "%15s%n", t, &n) == 1) p += n; else break;
        }
    }
}

static bool dizi_first(const int *x, int n, bool *s) {
    for (int i = 0; i < n; i++) {
        for (int a = 1; a < sn; a++) if (first[x[i]][a]) s[a] = true;
        if (!first[x[i]][0]) return false;
    }
    return true;
}

static void kumeler(void) {
    memset(first, 0, sizeof first); memset(follow, 0, sizeof follow);
    for (int a = 0; a < sn; a++) if (!degisken[a]) first[a][a] = true;
    for (bool d = true; d; ) {
        d = false;
        for (int r = 0; r < kn; r++) {
            bool s[AZ] = {0}; bool e = dizi_first(sag[r], uzun[r], s);
            for (int a = 1; a < sn; a++) if (s[a] && !first[sol[r]][a]) first[sol[r]][a] = d = true;
            if (e && !first[sol[r]][0]) first[sol[r]][0] = d = true;
        }
    }
    follow[2][1] = true;                        /* S' simgesinin ardinda $ */
    for (bool d = true; d; ) {
        d = false;
        for (int r = 0; r < kn; r++)
            for (int i = 0; i < uzun[r]; i++) {
                int B = sag[r][i]; if (!degisken[B]) continue;
                bool s[AZ] = {0};
                if (dizi_first(sag[r] + i + 1, uzun[r] - i - 1, s)) for (int a = 1; a < sn; a++) if (follow[sol[r]][a]) s[a] = true;
                for (int a = 1; a < sn; a++) if (s[a] && !follow[B][a]) follow[B][a] = d = true;
            }
    }
}

/* ---- LR(1) ogeleri: [A -> α . β, a]. LR(0) icin ileri bakis hep 0 ---- */
typedef struct { int kural, nokta, ileri; } Oge;
typedef struct { Oge o[AZ_OGE]; int n; } Kume;
static Kume durumlar[AZ_DURUM]; static int dn;
static int gecis[AZ_DURUM][AZ];

static bool var_mi(Kume *k, Oge o) {
    for (int i = 0; i < k->n; i++) if (!memcmp(&k->o[i], &o, sizeof o)) return true;
    return false;
}

/* kapanis: [A -> α . B β, a] varsa her B -> γ ve her b ∈ FIRST(βa) icin [B -> . γ, b] ekle */
static void kapanis(Kume *k, bool lr1) {
    for (int i = 0; i < k->n; i++) {
        Oge o = k->o[i];
        if (o.nokta == uzun[o.kural]) continue;
        int B = sag[o.kural][o.nokta];
        if (!degisken[B]) continue;
        bool s[AZ] = {0};
        if (lr1) { if (dizi_first(sag[o.kural] + o.nokta + 1, uzun[o.kural] - o.nokta - 1, s)) s[o.ileri] = true; }
        else s[0] = true;
        for (int r = 0; r < kn; r++) {
            if (sol[r] != B) continue;
            for (int a = 0; a < sn; a++) {
                if (!s[a]) continue;
                Oge y = { r, 0, a };
                if (!var_mi(k, y)) k->o[k->n++] = y;
            }
        }
    }
}

static bool ayni_kume(Kume *a, Kume *b) {
    if (a->n != b->n) return false;
    for (int i = 0; i < a->n; i++) if (!var_mi(b, a->o[i])) return false;
    return true;
}

static void topluluk(bool lr1) {             /* durumlarin kanonik toplulugu */
    dn = 0;
    memset(gecis, -1, sizeof gecis);
    durumlar[0].n = 0;
    durumlar[0].o[durumlar[0].n++] = (Oge){ 0, 0, lr1 ? 1 : 0 };
    kapanis(&durumlar[0], lr1);
    dn = 1;
    for (int d = 0; d < dn; d++)
        for (int X = 2; X < sn; X++) {
            Kume y = { .n = 0 };
            for (int i = 0; i < durumlar[d].n; i++) {
                Oge o = durumlar[d].o[i];
                if (o.nokta < uzun[o.kural] && sag[o.kural][o.nokta] == X) y.o[y.n++] = (Oge){ o.kural, o.nokta + 1, o.ileri };
            }
            if (!y.n) continue;
            kapanis(&y, lr1);
            int h = -1;
            for (int e = 0; e < dn; e++) if (ayni_kume(&durumlar[e], &y)) { h = e; break; }
            if (h < 0) { h = dn; durumlar[dn++] = y; }
            gecis[d][X] = h;
        }
}

static void oge_yaz(Oge o, bool ileri) {
    printf("%s ->", simge[sol[o.kural]]);
    for (int i = 0; i <= uzun[o.kural]; i++) {
        if (i == o.nokta) printf(" .");
        if (i < uzun[o.kural]) printf(" %s", simge[sag[o.kural][i]]);
    }
    if (ileri) printf(", %s", simge[o.ileri]);
}

/* ---- tablo: eylem[d][a] = kaydir h (h+1 > 0), indirge r (-(r+1)), kabul (AZ_KURAL*2) ---- */
enum { KABUL = 1000 };
static int eylem[AZ_DURUM][AZ], git[AZ_DURUM][AZ];
static int cakisma_say;

static void eylem_koy(int d, int a, int v, bool yaz) {
    int *h = &eylem[d][a];
    if (*h == 0 || *h == v) { *h = v; return; }
    cakisma_say++;
    if (yaz) {
        const char *tur = (*h > 0 && *h != KABUL) || (v > 0 && v != KABUL) ? "kaydir/indirge" : "indirge/indirge";
        printf("  CAKISMA durum %d, '%s' (%s): ", d, simge[a], tur);
        for (int k = 0; k < 2; k++) {
            int x = k ? v : *h;
            if (x > 0 && x != KABUL) printf("kaydir %d", x - 1);
            else if (x < 0) { printf("indirge "); oge_yaz((Oge){ -x - 1, uzun[-x - 1], 0 }, false); }
            printf(k ? "\n" : "  ile  ");
        }
    }
    if (v > 0) *h = v;                          /* bison gibi: kaydirmayi sec */
}

/* yontem: 0 = SLR (indirgeme FOLLOW'da), 1 = LALR(1) (LR(1) durumlarini cekirdeklerine gore birlestir),
   2 = kanonik LR(1) (her ogenin kendi ileri bakisi) */
static void tablo_kur(int yontem, bool yaz) {
    memset(eylem, 0, sizeof eylem); cakisma_say = 0;
    static bool lalr_ileri[AZ_DURUM][AZ_KURAL][AZ];
    memset(lalr_ileri, 0, sizeof lalr_ileri);
    if (yontem == 1) {                          /* once LR(1) toplulugunu kur, ileri bakislari LR(0) durumlarina tasi */
        topluluk(true);
        static Kume lr1[AZ_DURUM]; int lr1_n = dn;
        memcpy(lr1, durumlar, sizeof(Kume) * dn);
        topluluk(false);
        for (int e = 0; e < lr1_n; e++) {
            /* cekirdegi (ileri bakissiz ogeler) ayni olan LR(0) durumu */
            Kume c = { .n = 0 };
            for (int i = 0; i < lr1[e].n; i++) { Oge o = lr1[e].o[i]; o.ileri = 0; if (!var_mi(&c, o)) c.o[c.n++] = o; }
            for (int d = 0; d < dn; d++) if (ayni_kume(&durumlar[d], &c)) {
                for (int i = 0; i < lr1[e].n; i++) { Oge o = lr1[e].o[i]; if (o.nokta == uzun[o.kural]) lalr_ileri[d][o.kural][o.ileri] = true; }
                break;
            }
        }
    } else topluluk(yontem == 2);
    for (int d = 0; d < dn; d++) {
        for (int X = 2; X < sn; X++) {
            git[d][X] = gecis[d][X];
            if (gecis[d][X] >= 0 && !degisken[X]) eylem_koy(d, X, gecis[d][X] + 1, yaz);
        }
        for (int i = 0; i < durumlar[d].n; i++) {
            Oge o = durumlar[d].o[i];
            if (o.nokta != uzun[o.kural]) continue;
            if (o.kural == 0) { if (yontem != 2 || o.ileri == 1) eylem_koy(d, 1, KABUL, yaz); continue; }
            for (int a = 1; a < sn; a++) {
                if (degisken[a]) continue;
                bool b = yontem == 0 ? follow[sol[o.kural]][a] : yontem == 1 ? lalr_ileri[d][o.kural][a] : o.ileri == a;
                if (b) eylem_koy(d, a, -(o.kural + 1), yaz);
            }
        }
    }
}

static void durumlari_yaz(void) {
    for (int d = 0; d < dn; d++) {
        printf("  durum %d:", d);
        for (int i = 0; i < durumlar[d].n; i++) { printf(i ? " | " : " "); oge_yaz(durumlar[d].o[i], false); }
        printf("\n");
    }
}

static void tablo_yaz(void) {
    printf("  %5s", "");
    for (int a = 1; a < sn; a++) if (!degisken[a]) printf(" %5s", simge[a]);
    for (int A = 2; A < sn; A++) if (degisken[A] && A != 2) printf(" %5s", simge[A]);
    printf("\n");
    for (int d = 0; d < dn; d++) {
        printf("  %5d", d);
        for (int a = 1; a < sn; a++) {
            if (degisken[a]) continue;
            int v = eylem[d][a]; char h[16] = "";
            if (v == KABUL) strcpy(h, "kabul"); else if (v > 0) snprintf(h, sizeof h, "k%d", v - 1); else if (v < 0) snprintf(h, sizeof h, "i%d", -v - 1);
            printf(" %5s", h);
        }
        for (int A = 2; A < sn; A++) if (degisken[A] && A != 2) { if (git[d][A] >= 0) printf(" %5d", git[d][A]); else printf(" %5s", ""); }
        printf("\n");
    }
}

/* ---- tabloyla ayristirma: yigin durumlari tutar ---- */
static void ayristir(const char *girdi) {
    int g[64], gn = 0; char kopya[256]; strcpy(kopya, girdi);
    for (char *t = strtok(kopya, " "); t; t = strtok(NULL, " ")) g[gn++] = bul(t);
    g[gn++] = 1;
    int yigin[64], yn = 0, i = 0;
    yigin[yn++] = 0;
    printf("  %-22s %-22s %s\n", "yigin", "girdi", "eylem");
    for (int adim = 0; adim < 100; adim++) {
        char y[128] = "", gi[128] = "";
        for (int j = 0; j < yn; j++) { char b[8]; snprintf(b, sizeof b, "%d ", yigin[j]); strcat(y, b); }
        for (int j = i; j < gn; j++) { strcat(gi, simge[g[j]]); strcat(gi, " "); }
        printf("  %-22s %-22s ", y, gi);
        int v = eylem[yigin[yn - 1]][g[i]];
        if (v == KABUL) { printf("kabul\n"); return; }
        if (v > 0) { printf("kaydir, durum %d\n", v - 1); yigin[yn++] = v - 1; i++; }
        else if (v < 0) {
            int r = -v - 1;
            yn -= uzun[r];
            yigin[yn] = git[yigin[yn - 1]][sol[r]]; yn++;
            printf("indirge "); oge_yaz((Oge){ r, uzun[r], 0 }, false); printf("\n");
        } else { printf("HATA\n"); return; }
    }
}

static void incele(const char *ad, const char *gramer, bool ayrintili, const char *girdi) {
    gramer_oku(gramer); kumeler();
    printf("== %s\n", ad);
    tablo_kur(0, false);
    int slr = cakisma_say;
    printf("  LR(0) durum sayisi: %d\n", dn);
    if (ayrintili) { durumlari_yaz(); }
    printf("  SLR: %d cakisma\n", slr);
    if (slr) tablo_kur(0, true);
    tablo_kur(2, false);
    printf("  kanonik LR(1): %d durum, %d cakisma\n", dn, cakisma_say);
    tablo_kur(1, false);
    printf("  LALR(1): %d cakisma\n", cakisma_say);
    if (cakisma_say) tablo_kur(1, true);
    if (ayrintili) { tablo_kur(0, false); tablo_yaz(); }
    if (girdi) { printf("  '%s' ayristirmasi:\n", girdi); ayristir(girdi); }
    printf("\n");
}

int main(void) {
    incele("ifade grameri",
           "E -> E + T | T\nT -> T * F | F\nF -> ( E ) | id\n", true, "id + id * id");
    incele("atama grameri (SLR degil, LALR(1))",
           "S -> L = R | R\nL -> * R | id\nR -> L\n", false, "* id = id");
    incele("belirsiz ifade grameri",
           "E -> E + E | E * E | id\n", false, NULL);
}
```

---

## 3. SLR tablosu

DFA'dan bir **eylem tablosu** kuruluyor:

- Durum `d`'de `A → α . a β` öğesi varsa ve `a` bir uç simgeyse: `eylem[d, a]` = **kaydır**, `goto(d, a)` durumuna git (`k5`).
- `A → α .` öğesi varsa (nokta sonda, sağ taraf tamam): `A`'nın ardından gelebilecek her `a` için `eylem[d, a]` = **indirge** `A → α` (`i2`: 2 numaralı kural). Hangi `a`'ların bunu tetikleyeceğine **SLR** (Simple LR) FOLLOW(A) ile karar veriyor (Ders 15.6).
- `S' → E .` varsa: `eylem[d, $]` = **kabul**.

Değişkenler için ayrı bir **git** tablosu: indirgeme sonrasında yığına konan değişkenle hangi duruma geçileceği.

```
$ ./lr
== ifade grameri
  LR(0) durum sayisi: 12
  durum 0: S' -> . E | E -> . E + T | E -> . T | T -> . T * F | T -> . F | F -> . ( E ) | F -> . id
  durum 1: S' -> E . | E -> E . + T
  durum 2: E -> T . | T -> T . * F
  durum 3: T -> F .
  durum 4: F -> ( . E ) | E -> . E + T | E -> . T | T -> . T * F | T -> . F | F -> . ( E ) | F -> . id
  durum 5: F -> id .
  durum 6: E -> E + . T | T -> . T * F | T -> . F | F -> . ( E ) | F -> . id
  durum 7: T -> T * . F | F -> . ( E ) | F -> . id
  durum 8: F -> ( E . ) | E -> E . + T
  durum 9: E -> E + T . | T -> T . * F
  durum 10: T -> T * F .
  durum 11: F -> ( E ) .
  SLR: 0 cakisma
  kanonik LR(1): 22 durum, 0 cakisma
  LALR(1): 0 cakisma
            $     +     *     (     )    id     E     T     F
      0                      k4          k5     1     2     3
      1 kabul    k6                                          
      2    i2    i2    k7          i2                        
      3    i4    i4    i4          i4                        
      4                      k4          k5     8     2     3
      5    i6    i6    i6          i6                        
      6                      k4          k5           9     3
      7                      k4          k5                10
      8          k6               k11                        
      9    i1    i1    k7          i1                        
     10    i3    i3    i3          i3                        
     11    i5    i5    i5          i5                        
  'id + id * id' ayristirmasi:
  yigin                  girdi                  eylem
  0                      id + id * id $         kaydir, durum 5
  0 5                    + id * id $            indirge F -> id .
  0 3                    + id * id $            indirge T -> F .
  0 2                    + id * id $            indirge E -> T .
  0 1                    + id * id $            kaydir, durum 6
  0 1 6                  id * id $              kaydir, durum 5
  0 1 6 5                * id $                 indirge F -> id .
  0 1 6 3                * id $                 indirge T -> F .
  0 1 6 9                * id $                 kaydir, durum 7
  0 1 6 9 7              id $                   kaydir, durum 5
  0 1 6 9 7 5            $                      indirge F -> id .
  0 1 6 9 7 10           $                      indirge T -> T * F .
  0 1 6 9                $                      indirge E -> E + T .
  0 1                    $                      kabul
```

Tablonun satırları, Dragon Book'un 4.37 numaralı şekliyle aynı (kurallar: 1 `E → E + T`, 2 `E → T`, 3 `T → T * F`, 4 `T → F`, 5 `F → ( E )`, 6 `F → id`). Durum 9'un satırı, 1. bölümdeki zor kararı çözüyor: `E → E + T .` ve `T → T . * F` aynı durumda; `*` görülürse kaydır (`k7`), `+`, `)` ya da `$` görülürse indirge (`i1`). `*` FOLLOW(E)'de değil, bu yüzden çakışma yok.

İz, ayrıştırıcının yığınında simgeleri değil **durumları** tutuyor: her durum, kendisine kadar okunan simgeleri özetliyor. İndirgemede sağ tarafın uzunluğu kadar durum çıkarılıyor, ve açığa çıkan durumdan `git` tablosuyla yeni duruma geçiliyor.

---

## 4. Çakışmalar ve LALR(1)

Bir tablo hücresine iki eylem düşerse gramer o yöntem için uygun değil. İki tür çakışma var:

- **Kaydırma/indirgeme**: bir durumda hem bir öğe tamamlanmış hem de bir token kaydırılabiliyor. Sallanan else ve belirsiz ifade gramerleri bunun klasik örnekleri.
- **İndirgeme/indirgeme**: bir durumda iki farklı öğe tamamlanmış ve ikisi de aynı token'da indirgenmek istiyor.

SLR'nin zayıflığı, FOLLOW'un **kaba** bir yaklaşım olması: `A`'nın gramerin **herhangi** bir yerinde ardından gelebilecek token'lar. Bir durumda ise `A`'nın ardından bunların yalnızca bir kısmı gelebilir. Dragon Book'un klasik örneği, C'nin atama ifadelerinin bir modeli:

```
S → L = R | R       L → * R | id       R → L
```

```
$ ./lr
== atama grameri (SLR degil, LALR(1))
  LR(0) durum sayisi: 10
  SLR: 1 cakisma
  CAKISMA durum 2, '=' (kaydir/indirge): kaydir 6  ile  indirge R -> L .
  kanonik LR(1): 14 durum, 0 cakisma
  LALR(1): 0 cakisma
  '* id = id' ayristirmasi:
  yigin                  girdi                  eylem
  0                      * id = id $            kaydir, durum 4
  0 4                    id = id $              kaydir, durum 5
  0 4 5                  = id $                 indirge L -> id .
  0 4 7                  = id $                 indirge R -> L .
  0 4 8                  = id $                 indirge L -> * R .
  0 2                    = id $                 kaydir, durum 6
  0 2 6                  id $                   kaydir, durum 5
  0 2 6 5                $                      indirge L -> id .
  0 2 6 7                $                      indirge R -> L .
  0 2 6 9                $                      indirge S -> L = R .
  0 1                    $                      kabul
```

Durum 2'de `S → L . = R` ve `R → L .` var. FOLLOW(R) `=` içeriyor (çünkü `S → L = R` ve `L → * R` ile `R`, bir `L`'nin sonunda, yani `=`'nin önünde olabilir), dolayısıyla SLR `=` görünce hem kaydırmak hem de `R → L` ile indirgemek istiyor. Ama **bu durumda** `L`, bir atamanın sol tarafı: ardından gelen `=` kaydırılmalı. `R → L` indirgemesi yalnızca `$`'ın önünde doğru.

Çözüm, öğelerin ileri bakışı kendileri taşıması: bir **LR(1) öğesi** `[A → α . β, a]`, "`A`'yı tamamladığımda ardından `a` gelecek" demek. Kapanış artık ileri bakışları da hesaplıyor: `[A → α . B β, a]`'dan `[B → . γ, b]` ekleniyor, her `b ∈ FIRST(βa)` için. İndirgeme yalnızca öğenin kendi ileri bakışında yapılıyor. Kanonik LR(1) ayrıştırıcısı bu gramerde çakışmasız, ama 14 durumu var.

**LALR(1)** (Look-Ahead LR), ikisinin arasında bir yol: LR(1) durumlarından **çekirdeği** (ileri bakışsız öğeleri) aynı olanları birleştiriyor ve ileri bakışlarını birleştiriyor. Sonuç, LR(0) ile aynı sayıda durum (burada 10), ama durum başına ileri bakışlarla. Atama grameri LALR(1)'de de çakışmasız. Bison ve Yacc'ın varsayılanı LALR(1); C'nin, Java'nın ve SQL'in gramerleri bu sınıfa sığıyor, tabloları kanonik LR(1)'inkinden çok daha küçük.

LALR'nin bedeli: birleştirme, LR(1)'de olmayan **indirgeme/indirgeme** çakışmaları yaratabiliyor (iki durumun ileri bakışları birleşince, ayrı ayrı çakışmayan iki indirgeme aynı token'a düşebiliyor). Pratik gramerlerde nadir, ama Bison'un `%define lr.type canonical-lr` seçeneği tam da bunun için var.

---

## 5. Belirsiz gramerler ve öncelik

```
$ ./lr
== belirsiz ifade grameri
  LR(0) durum sayisi: 7
  SLR: 4 cakisma
  CAKISMA durum 5, '+' (kaydir/indirge): kaydir 3  ile  indirge E -> E + E .
  CAKISMA durum 5, '*' (kaydir/indirge): kaydir 4  ile  indirge E -> E + E .
  CAKISMA durum 6, '+' (kaydir/indirge): kaydir 3  ile  indirge E -> E * E .
  CAKISMA durum 6, '*' (kaydir/indirge): kaydir 4  ile  indirge E -> E * E .
  kanonik LR(1): 7 durum, 4 cakisma
  LALR(1): 4 cakisma
  CAKISMA durum 5, '+' (kaydir/indirge): kaydir 3  ile  indirge E -> E + E .
  CAKISMA durum 5, '*' (kaydir/indirge): kaydir 4  ile  indirge E -> E + E .
  CAKISMA durum 6, '+' (kaydir/indirge): kaydir 3  ile  indirge E -> E * E .
  CAKISMA durum 6, '*' (kaydir/indirge): kaydir 4  ile  indirge E -> E * E .
```

`E → E + E | E * E | id` belirsiz (Ders 14.8), ve **hiçbir** LR yöntemi onu çakışmasız ayrıştıramaz. Dört çakışmanın hepsi aynı soruyu soruyor: yığında `E + E` (ya da `E * E`) varken bir işleç geldiğinde, önce indirgemek mi (soldaki işlemi bitirmek), yoksa kaydırmak mı (yeni işleci içeriye almak)?

Bu, tam olarak öncelik ve birleşme sorusu:

| durum | girdi | doğru eylem | neden |
|---|---|---|---|
| `E + E .` | `*` | kaydır | `*`, `+`'dan güçlü |
| `E + E .` | `+` | indirge | `+` sol birleşmeli |
| `E * E .` | `+` | indirge | `*`, `+`'dan güçlü |
| `E * E .` | `*` | indirge | `*` sol birleşmeli |

Bison bu yüzden gramerin yanına öncelik bildirimleri kabul ediyor (`%left '+' '-'`, `%left '*' '/'`), ve kaydırma/indirgeme çakışmalarını bu bildirimlere göre çözüyor. Sonuç, Ders 14.8'deki katmanlı gramerden daha küçük bir tablo ve tek zincirli indirgemelerin (`E → T`, `T → F`) olmadığı daha hızlı bir ayrıştırıcı. Ders 15.7'deki Pratt ayrıştırıcısının bağlama güçleri ile Bison'un `%left`'leri aynı bilginin iki farklı yazılışı. Ders 15.12'de bunu Bison'la deneyeceğiz.

---

## Alıştırmalar

**1** – `lr.c`'ye sallanan else grameri `S → if E S | if E S else S | x`, `E → k` ver. Kaç LR(0) durumu var, hangi durumda ve hangi token'da çakışma çıkıyor? `eylem_koy`, Bison gibi kaydırmayı seçiyor: bu, else'i hangi `if`'e bağlıyor?

**2** – Ders 15.6'daki sol özyineleme kaldırılmış gramer (`E → T E'`, ...) LR(1) mi? SLR mi? `lr.c` ile dene. Her LL(1) gramer LR(1) midir?

**3** – `S → a A d | b B d | a B e | b A e`, `A → c`, `B → c` gramerini `lr.c` ile incele. Kanonik LR(1)'de çakışma var mı? LALR(1)'de? Hangi durumlar birleştiriliyor, ve neden bir indirgeme/indirgeme çakışması doğuyor?

**4** – Bir LR(1) ayrıştırıcının yığını ne kadar derinleşebilir? `( ( ( ... id ... ) ) )` ve `id + id + ... + id` girdileri için yığın derinliğini girdinin uzunluğu cinsinden yaz. Sol özyinelemenin LR'de, sağ özyinelemenin LL'de neden "iyi" olduğunu açıkla.

<details>
<summary>Cevaplar</summary>

**1** – 9 LR(0) durumu var. `S → if E S .` ve `S → if E S . else S` aynı durumda (durum 6): `else` görüldüğünde kaydırma/indirgeme çakışması. FOLLOW(S) `else`'i içerdiği için SLR'de, ve LR(1) ileri bakışları da `else`'i içerdiği için kanonik LR(1)'de (15 durum) ve LALR(1)'de de aynı tek çakışma çıkıyor: belirsizlik gramerin kendisinde. Kaydırmayı seçmek, `else`'i yığındaki **en içteki** (en son okunan) `if`'e bağlıyor: C'nin kuralı. Yacc ve Bison bu çakışmayı uyarıyla raporlayıp kaydırarak çözüyor; C gramerinde bu yüzden her zaman "1 shift/reduce conflict" görülür (ya da `%expect 1` ile susturulur).

**2** – Evet, ikisi de: `lr.c` bu gramer için 25 LR(0) durumunda SLR'de, 48 kanonik LR(1) durumunda ve LALR(1)'de 0 çakışma buluyor. Her LL(1) gramer LR(1)'dir (LR(1), LL(1)'in kesin bir üst kümesi): LR, bir kuralın sağ tarafının tamamını gördükten sonra karar veriyor, LL ise ilk token'ında. Ama her LL(1) gramer SLR ya da LALR(1) değildir; bu, ders kitaplarında karşı örnekleri olan ince bir sonuç.

**3** – `lr.c`'ye göre kanonik LR(1) (14 durum) çakışmasız, LALR(1) ise durum 6'da `d` ve `e` için iki indirgeme/indirgeme çakışması veriyor. Nedeni: `a c` okunduktan sonraki durumda `[A → c ., d]` ve `[B → c ., e]` var; `b c`'den sonrakinde `[A → c ., e]` ve `[B → c ., d]`. İki durumun çekirdeği aynı (`A → c .`, `B → c .`), LALR onları birleştiriyor, ve birleşik durumda `A → c` ve `B → c`'nin ikisi de hem `d`'de hem `e`'de indirgenmek istiyor: iki indirgeme/indirgeme çakışması. Bu gramer LR(1) ama LALR(1) değil.

**4** – `((( ... )))`'de her açık parantez bir durum olarak yığında kalıyor: derinlik $O(n)$. `id + id + ... + id`'de sol özyinelemeli `E → E + T` sayesinde her `+ id`'den sonra `E + T` hemen `E`'ye indirgeniyor: derinlik $O(1)$ (en fazla 4–5 durum). Sağ özyinelemeli bir gramer (`E → T + E`) ise LR'de bütün toplamayı yığında tutar ($O(n)$), çünkü indirgeme ancak en sağdaki terim görülünce başlar. LL'de durum tersi: sol özyineleme sonsuz döngü, sağ özyineleme doğal. Bu yüzden LR gramerleri sol özyinelemeyle, LL gramerleri sağ özyineleme ya da EBNF tekrarıyla yazılır.

</details>

---

## Kaynaklar

- Donald E. Knuth, "On the Translation of Languages from Left to Right", *Information and Control*, 8(6), 1965 (LR ayrıştırmanın ilk tanımı).
- Frank DeRemer, "Simple LR(k) Grammars", *Communications of the ACM*, 14(7), 1971 (SLR); "Practical Translators for LR(k) Languages", doktora tezi, MIT, 1969 (LALR).
- Aho, Lam, Sethi ve Ullman, *Compilers* (2. baskı), Bölüm 4.5–4.8.
- Dick Grune ve Ceriel J. H. Jacobs, *Parsing Techniques: A Practical Guide* (2. baskı), Springer, 2008, Bölüm 9.
- GNU Bison kılavuzu, "The Bison Parser Algorithm" ve "LR Table Construction".

**Sıradaki ders:** Ayrıştırıcı üreteçleri. Aynı dili flex/bison ve ANTLR ile yazmak, elle yazılmış ayrıştırıcıyla karşılaştırmak, ve Clang ile GCC'nin neden elle yazılmış ayrıştırıcı kullandığı.
