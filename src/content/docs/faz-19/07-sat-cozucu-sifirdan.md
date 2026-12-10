---
title: "19.7 SAT çözücü sıfırdan"
description: "Önermeler mantığının sağlanabilirlik problemi ve neden bütün bir fazın motoru olduğu: CNF ve DIMACS biçimi; DPLL (karar, birim yayılımı, kronolojik geri izleme); iki gözcü literal ile yayılım; çatışma analizi, ilk tekil çıkarım noktası (1-UIP) ve öğrenilen cümlecikler; kronolojik olmayan geri dönüş, VSIDS, faz saklama, Luby yeniden başlatmaları ve LBD ile cümlecik silme; C'de 290 satırlık bir CDCL çözücü; 300 rastgele formülde Z3 ile tam uyum; rastgele 3-SAT'ta n = 150'de DPLL'in 27,8 milyon çatışmasına karşı CDCL'in 22 bini; 4,26 oranındaki faz geçişi; güvercin yuvası formüllerinde öğrenmenin işe yaramaması ve çözünürlüğün üstel alt sınırı."
---

Ders 19.6'nın son sorusu şuydu: bir yeniden yazma kuralının doğru olduğunu nasıl **ispatlarız**? `A % K -> A & (K - 1)` 2⁶⁴ farklı `A` için doğru mu? Rastgele sınama (Ders 19.4) yanlış kuralları çoğu zaman yakalıyor ama hiçbir zaman "doğru" diyemiyor. 64 bitlik bir eşitliğin doğru olduğunu ispatlamak, onun **değilinin** hiçbir girdiyle sağlanamadığını göstermek demek. Bit düzeyine inince bu, önermeler mantığının en temel problemi: **sağlanabilirlik** (satisfiability, SAT).

SAT, Cook–Levin teoremiyle (1971) NP-tam olduğu gösterilen ilk problem (Ders 9.22): genel olarak polinom zamanlı bir algoritma bilinmiyor ve büyük olasılıkla yok. Buna rağmen bugünün SAT çözücüleri milyonlarca değişkenli endüstriyel formülleri dakikalar içinde çözüyor. Bu ders o çözücülerin çekirdeğini, CDCL algoritmasını sıfırdan yazıyor. Fazın geri kalanında (SMT, süper optimizasyon, sentez, çeviri doğrulaması) hep onun üzerinde duracağız.

---

## 1. Problem

Bir **literal** bir değişken ya da değilidir: *x*, ¬*x*. Bir **cümlecik** (clause) literallerin "veya"sıdır: (*x* ∨ ¬*y* ∨ *z*). Bir **CNF formülü** cümleciklerin "ve"sidir. Soru: formülü doğru yapan bir atama (**model**) var mı? Ders 6.1'deki her formül, Tseitin dönüşümüyle (Ders 19.8) aynı boyda eşsağlanabilir bir CNF'ye çevrilebiliyor; bu yüzden çözücüler yalnızca CNF ile uğraşıyor.

Çözücülerin ortak girdi biçimi **DIMACS**: değişkenler 1, 2, 3, ... sayıları; ¬*x* eksi işaretiyle; her cümlecik `0` ile bitiyor:

```text
p cnf 3 4
1 2 0
-1 2 0
-2 3 0
-3 -1 0
```

(*x₁* ∨ *x₂*) ∧ (¬*x₁* ∨ *x₂*) ∧ (¬*x₂* ∨ *x₃*) ∧ (¬*x₃* ∨ ¬*x₁*): *x₁* = 0, *x₂* = 1, *x₃* = 1 bir model.

```text
$ printf 'p cnf 3 4\n1 2 0\n-1 2 0\n-2 3 0\n-3 -1 0\n' | MODEL=1 ./sat -
s SATISFIABLE
c CDCL: 3 degisken, 4 cumlecik; 1 karar, 0 catisma, 0 ogrenilen (ort. 0.0 literal), 0 silinen; 0.000 s
v -1 2 3 0
```

Kaba kuvvet 2ⁿ atamayı dener. 100 değişkende 10³⁰. Bütün iş, bu uzayı akıllıca **budamak**.

## 2. DPLL

Davis, Putnam, Logemann ve Loveland'ın (1962) algoritması üç fikirden oluşuyor:

**Karar.** Atanmamış bir değişken seç, bir değer ver.

**Birim yayılımı.** Bir cümleciğin biri dışındaki bütün literalleri yanlışsa, kalan literal doğru **olmak zorunda**. (¬*x₁* ∨ *x₂*)'de *x₁* = 1 ise *x₂* = 1. Bu zorunlu atama başka cümlecikleri birim yapabilir; zincir bitene kadar sürüyor. Bir cümleciğin **bütün** literalleri yanlışsa bir **çatışma** var.

**Geri izleme.** Çatışmada son kararı ters çevir; o da çatışırsa bir önceki karara dön. Faz 9'daki geri izlemenin aynısı.

Birim yayılımı en çok zaman alan kısım (bir çözücü zamanının %80–90'ını yayılımda geçiriyor). Saf yolu, her atamadan sonra bütün cümlecikleri taramak; çok yavaş. **İki gözcü literal** (Moskewicz ve diğ., Chaff, 2001) bunu çözüyor: her cümlecik yalnızca iki literalini **izliyor**. Bir cümlecik ancak izlenen iki literalden biri yanlış olunca birim ya da çatışmalı olabilir; o zamana kadar ona hiç bakılmıyor. Gözcülerden biri yanlış olunca cümlecikte yanlış olmayan başka bir literal aranıyor; bulunursa gözcü oraya taşınıyor, bulunmazsa cümlecik birim (öteki gözcü zorunlu) ya da çatışmalı. Geri izlemede gözcülere **dokunmak gerekmiyor**: bir değişkenin atamasını kaldırmak hiçbir gözcüyü geçersiz kılmıyor. Bu, geri izlemeyi bedavaya getiriyor.

```c
/* literal l = 2v + isaret (isaret 1: degil); degil(l) = l ^ 1 */
static int nv, nc;
static int *lit;  static long nlit, kaplit;             /* butun cumleciklerin literalleri art arda */
static long *bas; static int *boy, *lbd; static int ncum, kapcum, nasil;  /* cumlecik i: lit[bas[i] .. bas[i]+boy[i]) */
static signed char *deger;                               /* -1 atanmamis, 0 yanlis, 1 dogru */
static int *duzey, *neden, *iz, niz, *duzey_bas, nduzey, kuyruk;
static signed char *son_faz;
static int **gozcu, *ngoz, *kapgoz;                      /* gozcu[l]: l'yi izleyen cumlecikler */
static long karar, yayilim, catisma, ogrenilen_literal;
static int dpll_kip;

static int lit_deger(int l) { int d = deger[l >> 1]; return d < 0 ? -1 : d ^ (l & 1); }
static void gozcu_ekle(int l, int c) {
    if (ngoz[l] == kapgoz[l]) { kapgoz[l] = kapgoz[l] ? 2 * kapgoz[l] : 4; gozcu[l] = realloc(gozcu[l], kapgoz[l] * sizeof(int)); }
    gozcu[l][ngoz[l]++] = c;
}
static int cumlecik_ekle(const int *l, int n) {
    if (ncum == kapcum) { kapcum = kapcum ? 2 * kapcum : 1024; bas = realloc(bas, kapcum * sizeof *bas); boy = realloc(boy, kapcum * sizeof *boy); lbd = realloc(lbd, kapcum * sizeof *lbd); }
    while (nlit + n > kaplit) { kaplit = kaplit ? 2 * kaplit : 1 << 16; lit = realloc(lit, kaplit * sizeof *lit); }
    bas[ncum] = nlit; boy[ncum] = n; lbd[ncum] = 0;
    memcpy(lit + nlit, l, n * sizeof *l); nlit += n;
    if (n >= 2) { gozcu_ekle(l[0], ncum); gozcu_ekle(l[1], ncum); }
    return ncum++;
}
static void ata(int l, int sebep) {

    int v = l >> 1;
    deger[v] = !(l & 1); duzey[v] = nduzey; neden[v] = sebep;
    iz[niz++] = l;
}

/* ---- birim yayilimi: iki gozcu literal ---- */
static int yay(void) {                                   /* catisan cumlecik ya da -1 */
    while (kuyruk < niz) {
        int p = iz[kuyruk++], yanlis = p ^ 1;           /* p dogru oldu: degil(p)'yi izleyenlere bak */
        int *g = gozcu[yanlis], n = ngoz[yanlis], j = 0;
        yayilim++;
        for (int i = 0; i < n; i++) {
            int c = g[i];
            int *l = lit + bas[c];
            if (l[0] == yanlis) { l[0] = l[1]; l[1] = yanlis; }     /* yanlis olan gozcu l[1]'de olsun */
            if (lit_deger(l[0]) == 1) { g[j++] = c; continue; }      /* zaten dogru */
            int k = 2;
            for (; k < boy[c]; k++) if (lit_deger(l[k]) != 0) break;
            if (k < boy[c]) {                                         /* yeni gozcu bulundu */
                l[1] = l[k]; l[k] = yanlis;
                gozcu_ekle(l[1], c);
                g = gozcu[yanlis];                                    /* realloc olmus olabilir: ayni liste degil, guvenli */
                continue;
            }
            g[j++] = c;
            if (lit_deger(l[0]) == 0) {                              /* catisma: kalanlari koru ve don */
                for (i++; i < n; i++) g[j++] = g[i];
                ngoz[yanlis] = j;
                return c;
            }
            ata(l[0], c);                                             /* birim */
        }
        ngoz[yanlis] = j;
    }
    return -1;
}
```

Literaller `2v + işaret` olarak kodlanıyor; değil almak `l ^ 1`, bir literalin değeri `deger[v] ^ işaret`. Her literal için onu izleyen cümleciklerin bir listesi var; `p` doğru olduğunda yalnızca `¬p`'yi izleyenlere bakılıyor. **İz** (trail), atamaların sırayla tutulduğu dizi; her karar yeni bir **düzey** açıyor ve `duzey_bas` her düzeyin izdeki başlangıcını tutuyor.

## 3. Öğrenmek: CDCL

DPLL bir çatışmada yalnızca "son karar yanlıştı" sonucunu çıkarıyor. Oysa çatışmanın **nedeni** çoğu zaman çok daha eski ve küçük bir karar kümesi: belki 3. ve 17. düzeylerdeki iki karar birlikte imkânsız, aradaki 14 karar ilgisiz. DPLL bu ilgisiz kararların bütün kombinasyonlarını tek tek deneyip aynı çatışmayı tekrar tekrar bulacak.

**Çatışma güdümlü cümlecik öğrenme** (conflict-driven clause learning, CDCL; Marques-Silva ve Sakallah, GRASP, 1996) çatışmayı **analiz ediyor**. Yayılımla atanan her değişkenin bir **nedeni** var: onu birim yapan cümlecik. Çatışan cümlecikten başlayıp nedenler geriye doğru izlenince, çatışmayı doğuran atamaların bir **çıkarım grafiği** elde ediliyor. Bu grafikte bir kesim, "bu atamalar birlikte olamaz" diyen yeni bir cümlecik veriyor. Hangi kesim? Standart seçim **ilk tekil çıkarım noktası** (first unique implication point, 1-UIP): son düzeyde çatışmaya giden her yolun üzerinden geçtiği, çatışmaya en yakın atama. Analiz, son düzeydeki literalleri tek tek nedenleriyle **çözümleyerek** (resolution, Ders 6.1) o düzeyde tek bir literal kalana kadar ilerliyor:

```c
/* ---- catisma analizi: ilk tekil cikarim noktasi (1-UIP) ---- */
static int *ogrenilen, nogr, son_lbd;
static char *gordu;
static int analiz(int c, int *geri_duzey) {
    int sayac = 0, p = -1, i = niz - 1;
    nogr = 1;                                            /* ogrenilen[0]: UIP'nin degili, sonra konacak */
    do {
        int *l = lit + bas[c];
        for (int k = p < 0 ? 0 : 1; k < boy[c]; k++) {   /* neden cumleciginde l[0] = p, atla */
            int q = l[k], v = q >> 1;
            if (gordu[v] || duzey[v] == 0) continue;
            gordu[v] = 1; canlandir(v);
            if (duzey[v] == nduzey) sayac++;
            else ogrenilen[nogr++] = q;
        }
        while (!gordu[iz[i] >> 1]) i--;                  /* izde geriye: isaretli son atama */
        p = iz[i--];
        gordu[p >> 1] = 0;
        c = neden[p >> 1];
        if (c >= 0) {                                    /* neden cumleciginde p ilk literal olsun */
            int *l = lit + bas[c];
            for (int k = 0; k < boy[c]; k++) if (l[k] == p) { l[k] = l[0]; l[0] = p; break; }
        }
    } while (--sayac > 0);
    ogrenilen[0] = p ^ 1;
    int en = 0, ei = 1;                                  /* geri donus duzeyi: kalanlarin en yuksegi */
    for (int k = 1; k < nogr; k++) { gordu[ogrenilen[k] >> 1] = 0; if (duzey[ogrenilen[k] >> 1] > en) { en = duzey[ogrenilen[k] >> 1]; ei = k; } }
    if (nogr > 1) { int t = ogrenilen[1]; ogrenilen[1] = ogrenilen[ei]; ogrenilen[ei] = t; }   /* ikinci gozcu */
    *geri_duzey = en;
    artis *= 1 / 0.95;                                   /* VSIDS sonumlemesi */
    static int *damga, sayi;                            /* LBD: ogrenilen cumlecikteki farkli karar duzeyi sayisi */
    if (!damga) damga = calloc(nv + 2, sizeof *damga);
    sayi++; son_lbd = 0;
    for (int k = 0; k < nogr; k++) { int d = duzey[ogrenilen[k] >> 1]; if (damga[d] != sayi) { damga[d] = sayi; son_lbd++; } }
    return nogr;
}
```

Öğrenilen cümlecik iki şey sağlıyor. Birincisi **budama**: aynı çatışma bir daha hiç oluşmuyor, çünkü cümlecik onu yayılımla önlüyor. İkincisi **kronolojik olmayan geri dönüş** (backjumping): öğrenilen cümleciğin UIP dışındaki literallerinin en yüksek düzeyine dönülüyor; aradaki bütün düzeyler (bütün o ilgisiz kararlar) tek adımda atılıyor. Bu düzeyde öğrenilen cümlecik birim oluyor ve UIP'nin değili hemen yayılıyor.

Öğrenilen her cümlecik orijinal cümleciklerden çözünürlükle türetilmiş bir **teorem**; formüle eklemek modelleri değiştirmiyor. Çözücü "saglanamaz" dediğinde, öğrenilen cümleciklerin dizisi boş cümleciğe giden bir çözünürlük ispatı. Modern çözücüler bu ispatı DRAT biçiminde dışarı yazıyor ve bağımsız bir denetleyici (`drat-trim`) doğruluyor: SAT yarışmalarında "saglanamaz" cevabı ispatsız kabul edilmiyor.

## 4. Sezgiler

CDCL'in iskeleti bu kadar; gerçek çözücülerin hızı birkaç sezgiden geliyor:

**VSIDS** (Chaff, 2001): her değişkenin bir **etkinliği** var. Çatışma analizinde görülen değişkenlerin etkinliği artıyor; her çatışmadan sonra bütün etkinlikler biraz azalıyor (burada eşdeğer olarak artış miktarı 1/0,95 ile çarpılıyor). Karar her zaman en etkin atanmamış değişkene veriliyor. Sonuç: çözücü **son çatışmaların** etrafında yoğunlaşıyor. Etkinlikler bir ikili yığında (Ders 8.12) tutuluyor:

```c
/* ---- VSIDS: etkinligi en yuksek degisken, ikili yigin (Ders 8.12) ---- */
static double *etkinlik, artis = 1;
static int *yigin, nyigin, *yer;
static int ustun(int a, int b) { return etkinlik[a] > etkinlik[b]; }
static void yukari(int i) {
    int v = yigin[i];
    while (i > 0 && ustun(v, yigin[(i - 1) / 2])) { yigin[i] = yigin[(i - 1) / 2]; yer[yigin[i]] = i; i = (i - 1) / 2; }
    yigin[i] = v; yer[v] = i;
}
static void asagi(int i) {
    int v = yigin[i];
    for (;;) {
        int c = 2 * i + 1;
        if (c >= nyigin) break;
        if (c + 1 < nyigin && ustun(yigin[c + 1], yigin[c])) c++;
        if (!ustun(yigin[c], v)) break;
        yigin[i] = yigin[c]; yer[yigin[i]] = i; i = c;
    }
    yigin[i] = v; yer[v] = i;
}
static void yigina_koy(int v) { if (yer[v] >= 0) return; yigin[nyigin] = v; yer[v] = nyigin; yukari(nyigin++); }
static int yigindan_al(void) { int v = yigin[0]; yer[v] = -1; if (--nyigin) { yigin[0] = yigin[nyigin]; asagi(0); } return v; }
static void canlandir(int v) {

    if ((etkinlik[v] += artis) > 1e100) { for (int i = 0; i < nv; i++) etkinlik[i] *= 1e-100; artis *= 1e-100; }
    if (yer[v] >= 0) yukari(yer[v]);
}
```

**Faz saklama** (Pipatsrisawat ve Darwiche, 2007): bir değişkene karar verirken, geri izlemede kaybettiği **son** değeri ver. Çözücünün bulduğu kısmi çözümler geri dönüşlerde kaybolmuyor.

**Yeniden başlatma:** belirli sayıda çatışmadan sonra bütün kararları geri al (öğrenilen cümlecikler ve etkinlikler kalıyor). Kötü bir erken kararın içinde sıkışıp kalmayı önlüyor. Aralıklar **Luby dizisiyle** (1, 1, 2, 1, 1, 2, 4, 1, 1, 2, ...; Luby–Sinclair–Zuckerman, 1993) 100 ile çarpılarak seçiliyor.

**Cümlecik silme:** öğrenilen cümlecikler sınırsız biriktirilirse yayılım yavaşlıyor. Glucose çözücüsünün ölçüsü **LBD** (literal block distance; Audemard ve Simon, 2009): bir cümleciğin literallerinin kaç farklı karar düzeyine dağıldığı. LBD'si küçük cümlecikler ("yapıştırıcı" cümlecikler) çok değerli; yeniden başlatmalarda LBD'si 2'den büyük olanların kötü yarısı siliniyor. Silme 0. düzeyde yapıldığı için aynı anda formül de sadeleşiyor: 0. düzeyde doğru olan cümlecikler atılıyor, yanlış literaller cümleciklerden çıkarılıyor.

```c
/* ---- arama ---- */
static int *ters_cevrildi;                               /* DPLL: duzeyin karari ters cevrildi mi */
static int coz(void) {
    if (yay() >= 0) return 0;
    long sinir = 100, bu_tur = 0, db_siniri = 2000 + nasil / 3; int tur = 0;
    for (;;) {
        int c = yay();
        if (c >= 0) {
            catisma++; bu_tur++;
            if (nduzey == 0) return 0;
            if (dpll_kip) {                              /* kronolojik geri izleme: ters cevrilmemis son karar */
                int d = nduzey;
                while (d > 0 && ters_cevrildi[d]) d--;
                if (d == 0) return 0;
                int l = iz[duzey_bas[d - 1]];            /* d. duzeyin karar literali */
                geri_al(d - 1);
                duzey_bas[nduzey++] = niz; ters_cevrildi[nduzey] = 1;
                ata(l ^ 1, -1);
                continue;
            }
            int gd, n = analiz(c, &gd);
            geri_al(gd);
            ogrenilen_literal += n;
            if (n == 1) ata(ogrenilen[0], -1);
            else { int yeni = cumlecik_ekle(ogrenilen, n); lbd[yeni] = son_lbd; ata(ogrenilen[0], yeni); }
            continue;
        }
        if (!dpll_kip && bu_tur >= sinir) {              /* yeniden baslat (Luby) */
            geri_al(0); bu_tur = 0; sinir = (long)(100 * luby(++tur));
            if (ncum - nasil > db_siniri) { if (!azalt()) return 0; db_siniri += db_siniri / 10; }
            continue;
        }
        int v = -1;                                      /* karar */
        if (dpll_kip) { for (int i = 0; i < nv; i++) if (deger[i] < 0) { v = i; break; } }
        else while (nyigin) { int u = yigindan_al(); if (deger[u] < 0) { v = u; break; } }
        if (v < 0) return 1;                             /* her degisken atandi: model */
        karar++;
        duzey_bas[nduzey++] = niz; ters_cevrildi[nduzey] = 0;
        ata(2 * v + (dpll_kip ? 0 : !son_faz[v]), -1);
    }
}
```

DPLL kipi aynı yayılım altyapısını kullanıyor; farkları: öğrenme yok, geri izleme kronolojik, karar en küçük numaralı atanmamış değişkene, yeniden başlatma yok. Böylece aradaki fark yalnızca **öğrenmenin** etkisi.

## 5. Doğruluk

Bir SAT çözücünün iki cevabı var ve ikisinin de denetlenmesi gerekiyor. "Saglanabilir" cevabı kolay denetleniyor: çözücü, modeli orijinal cümleciklere karşı kendisi sınıyor ve tutmazsa `HATA` yazıyor. "Saglanamaz" cevabını burada ispat üretmeden bağımsız bir çözücüyle karşılaştırıyoruz: 100 değişkenli, 426 cümlecikli 300 rastgele formülde hem CDCL hem DPLL kipinin cevabı Z3'ünkiyle aynı mı?

```text
$ for t in $(seq 1 300); do ./uret rastgele 100 426 $t > r.cnf; ...; done
uyusan 300, uyusmayan 0
```

300'de 300 (formüllerin yaklaşık yarısı saglanabilir, yarısı saglanamaz). Sınama formülleri `uret` aracından geliyor:

```c
/* uret.c: DIMACS bicimde sinama formulleri uretir (Ders 19.7).
   uret guvercin n        : n+1 guvercin, n yuva (sağlanamaz)
   uret rastgele n m tohum: n degisken, m rastgele 3-cumlecik
   uret vezir n           : n vezir problemi */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
static unsigned long long s;
static unsigned r(unsigned n) { s ^= s << 13; s ^= s >> 7; s ^= s << 17; return (unsigned)(s % n); }
int main(int argc, char **argv) {
    if (argc >= 3 && !strcmp(argv[1], "guvercin")) {
        int n = atoi(argv[2]), g = n + 1;
#define P(i, j) ((i) * n + (j) + 1)
        printf("p cnf %d %d\n", g * n, g + n * g * (g - 1) / 2);
        for (int i = 0; i < g; i++) { for (int j = 0; j < n; j++) printf("%d ", P(i, j)); printf("0\n"); }   /* her guvercin bir yuvada */
        for (int j = 0; j < n; j++)                                                                          /* bir yuvada en fazla bir guvercin */
            for (int i = 0; i < g; i++) for (int k = i + 1; k < g; k++) printf("-%d -%d 0\n", P(i, j), P(k, j));
    } else if (argc >= 5 && !strcmp(argv[1], "rastgele")) {
        int n = atoi(argv[2]), m = atoi(argv[3]); s = strtoull(argv[4], 0, 10) * 2654435761ull + 1;
        printf("p cnf %d %d\n", n, m);
        for (int c = 0; c < m; c++) {
            int v[3];
            for (int k = 0; k < 3; k++) { again: v[k] = r(n) + 1; for (int j = 0; j < k; j++) if (v[j] == v[k]) goto again; }
            for (int k = 0; k < 3; k++) printf("%d ", r(2) ? v[k] : -v[k]);
            printf("0\n");
        }
    } else if (argc >= 3 && !strcmp(argv[1], "vezir")) {
        int n = atoi(argv[2]);
#define V(i, j) ((i) * n + (j) + 1)
        int m = 0;
        char *b = NULL; size_t bl = 0; FILE *o = open_memstream(&b, &bl);
        for (int i = 0; i < n; i++) { for (int j = 0; j < n; j++) fprintf(o, "%d ", V(i, j)); fprintf(o, "0\n"); m++; }   /* her satirda bir vezir */
        for (int i = 0; i < n; i++) for (int j = 0; j < n; j++)
            for (int k = 0; k < n; k++) for (int l = 0; l < n; l++) {
                if (V(k, l) <= V(i, j)) continue;
                if (i == k || j == l || i - j == k - l || i + j == k + l) { fprintf(o, "-%d -%d 0\n", V(i, j), V(k, l)); m++; }
            }
        fclose(o);
        printf("p cnf %d %d\n%s", n * n, m, b);
    } else { fprintf(stderr, "kullanim: uret guvercin n | rastgele n m tohum | vezir n\n"); return 2; }
    return 0;
}
```

## 6. Rastgele 3-SAT

*n* değişken üzerinde rastgele seçilmiş 3 literallik *m* cümlecik. *m* / *n* oranı küçükse formül neredeyse kesin saglanabilir (az kısıt), büyükse neredeyse kesin saglanamaz. Arada keskin bir **faz geçişi** var ve en zor formüller tam orada: 4,26 civarında (Mitchell, Selman ve Levesque, 1992; Kirkpatrick–Selman, 1994). *n* = 100'de 50'şer formülle:

```text
$ ./faz.sh
```

| *m* / *n* | saglanabilir | CDCL çatışma (ortanca) |
| --- | --- | --- |
| 3,00 | %100 | 3 |
| 3,50 | %100 | 15 |
| 4,00 | %94 | 136 |
| 4,25 | %66 | 325 |
| 4,50 | %32 | 333 |
| 5,00 | %0 | 255 |
| 5,50 | %0 | 212 |
| 6,00 | %0 | 151 |
| 7,00 | %0 | 101 |

Faz geçişi tablonun ortasında: 4,0'dan 4,5'e geçerken saglanabilir formüllerin oranı hızla düşüyor, çatışma sayısı bu bölgede tepe yapıyor. Az kısıtlı formüller kolay (bir model hemen bulunuyor), çok kısıtlı formüller kolay (çelişki hızlı çıkıyor), sınırdaki formüller zor. Bu, NP-tam problemlerin "ortalama" zorluğunun ne kadar yanıltıcı olabileceğinin klasik örneği.

Zorluğun tepesinde, oran 4,26, *n* büyürken, her satırda 10 formül:

| *n* | *m* | saglanabilir | DPLL çatışma | DPLL süre | CDCL çatışma | CDCL süre |
| --- | --- | --- | --- | --- | --- | --- |
| 50 | 213 | 4/10 | 2 753 | < 1 ms | 463 | < 1 ms |
| 100 | 426 | 5/10 | 481 624 | 0,32 s | 2 865 | 0,007 s |
| 150 | 639 | 6/10 | 27 835 750 | 18,4 s | 22 226 | 0,095 s |
| 200 | 852 | 5/10 | — | — | 182 304 | 1,42 s |
| 250 | 1 065 | 5/10 | — | — | 1 084 014 | 15,7 s |

(Süreler 10 formülün toplamı. *n* = 200'de DPLL tek bir formülü 100 saniyede bitiremedi; aynı formülü CDCL 42 024 çatışmada, 0,36 saniyede çözdü.)

DPLL'in çatışma sayısı her 50 değişkende 58–175 kat artıyor; *n* = 150'de 27,8 milyon çatışma, 18 saniye. CDCL aynı formülleri 22 bin çatışmada, 0,1 saniyede çözüyor: 1 250 kat daha az çatışma. CDCL de üstel büyüyor (her 50 değişkende 6–8 kat), ama üssün tabanı çok daha küçük. Rastgele 3-SAT, CDCL için **en kötü** girdilerden biri: yapısız formüllerde öğrenilecek ortak bir neden az. Endüstriyel formüllerde (donanım doğrulama, planlama, Ders 19.8'deki bit-vektör problemleri) yapı çok daha zengin ve CDCL milyonlarca değişkene ölçekleniyor.

## 7. Öğrenmenin sınırı: güvercin yuvası

*n* + 1 güvercin *n* yuvaya, her yuvada en fazla bir güvercin olacak şekilde konamaz (Ders 6.15). Değişken *p*ᵢⱼ: *i*. güvercin *j*. yuvada. Her güvercin için bir "en az bir yuvada" cümleciği, her yuva ve her güvercin çifti için bir "ikisi birden değil" cümleciği:

| yuva *n* | değişken | cümlecik | DPLL çatışma | DPLL süre | CDCL çatışma | CDCL süre | Z3 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 6 | 42 | 133 | 3 246 | < 1 ms | 803 | 0,003 s | |
| 7 | 56 | 204 | 32 781 | 0,003 s | 3 439 | 0,022 s | |
| 8 | 72 | 297 | 378 344 | 0,043 s | 41 560 | 0,49 s | 0,13 s |
| 9 | 90 | 415 | 4 912 515 | 0,63 s | 229 314 | 7,1 s | 1,2 s |
| 10 | 110 | 561 | 70 872 610 | 10,1 s | > 50 s | > 50 s | 4,7 s |

Hepsi saglanamaz ve ikisi de üstel büyüyor (her yuvada çatışma sayısı DPLL'de 11–15, CDCL'de 4–12 kat). CDCL yine 4–21 kat **daha az** çatışmayla çalışıyor, ama bu kez **süre** olarak DPLL kazanıyor ve fark büyüyor. Sebep teorik: Haken (1985) güvercin yuvası formüllerinin her **çözünürlük ispatının** üstel boyda olduğunu gösterdi. CDCL'in öğrendiği her cümlecik bir çözünürlük adımı; dolayısıyla CDCL, hangi sezgiyi kullanırsa kullansın, üstel sayıda cümlecik öğrenmek zorunda. Öğrenme burada yalnızca **bedel**: her çatışmada uzun bir cümlecik (ortalama 35 literal) kurmak, VSIDS'i güncellemek, cümlecikleri silmek. DPLL hiç öğrenmediği için çatışma başına çok daha ucuz. Z3 aynı formüllerde *n* = 8'de 0,13, 9'da 1,2, 10'da 4,7 saniye harcıyor: bizim CDCL'den çok daha iyi mühendislik, ama o da çözünürlük tabanlı ve her yuvada süresi 4–9 kat artıyor.

Bu sonuç, CDCL'in bir "her şeyi çözen" makine olmadığını hatırlatıyor. Güvercin yuvası *sayma* gerektiriyor ve çözünürlük sayamıyor. Daha güçlü ispat sistemleri (kesme düzlemleri, Ders 19.15'teki tamsayı programlamanın temeli) bu formülleri polinom boyda ispatlayabiliyor; bazı SAT çözücüleri bu yüzden simetri kırma ya da sözde-Boole (pseudo-Boolean) akıl yürütme ekliyor.

---

## Alıştırmalar

**1** – `uret vezir n` ile 8, 16, 32 vezir problemlerini çöz. Kaç karar ve çatışma gerekiyor? `MODEL=1` ile bulunan yerleşimi bir satranç tahtası olarak çiz.

**2** – `analiz`'de 1-UIP yerine "bütün kararlar" kesimini kullansaydık (öğrenilen cümlecik yalnızca karar literallerinden oluşsaydı) ne kaybederdik?

**3** – DPLL kipinde karar sırası en küçük numaralı değişken. Güvercin yuvası formülünde bu sıranın anlamı ne? Neden CDCL'in VSIDS'inden iyi çalışıyor olabilir?

**4** – Bir Sudoku'yu CNF'ye çevirmek için kaç değişken ve hangi tür cümlecikler gerekir? Boş bir Sudoku tahtası için cümlecik sayısını hesapla.

<details>
<summary>Cevaplar</summary>

**1** – Vezir problemleri saglanabilir ve CDCL için kolay:

| *n* | değişken | cümlecik | CDCL karar / çatışma | DPLL karar / çatışma |
| --- | --- | --- | --- | --- |
| 8 | 64 | 736 | 47 / 20 | 26 / 24 |
| 16 | 256 | 6 336 | 283 / 114 | 1 842 / 1 833 |
| 32 | 1 024 | 52 608 | 922 / 114 | 11 461 565 / 11 461 548 (17,5 s) |
| 64 | 4 096 | 428 800 | 2 755 / 135 | 30 saniyede bitmedi |

DPLL'in statik sırası (satır satır, soldan sağa) erken satırlardaki kötü bir seçimi çok geç fark ediyor; CDCL çatışmanın nedenini öğrenip doğrudan o satıra dönüyor. `MODEL=1` çıktısında pozitif literaller *k* = *n* · *i* + *j* + 1 biçiminde; *i* = (*k* − 1) / *n*, *j* = (*k* − 1) % *n* ile satır ve sütunu çöz.

**2** – Kararlardan oluşan cümlecik de geçerli bir öğrenilen cümlecik (o kararların birlikte çatışmaya yol açtığını söylüyor), ama çok daha **zayıf**: yalnızca o tam karar kombinasyonunu yasaklıyor. 1-UIP cümleciği, kararlardan bağımsız bir **nedeni** yakalıyor; başka kararlarla aynı ara atamalara ulaşıldığında da etkili. Ayrıca 1-UIP cümleciği kronolojik olmayan geri dönüşü garanti ediyor: son düzeyde tek literal içerdiği için geri dönüş noktasında birim oluyor. Deneysel olarak 1-UIP en iyi kesim (Zhang ve diğ., ICCAD 2001).

**3** – *p*ᵢⱼ = *i* · *n* + *j* + 1 sırası, güvercinleri **birer birer** yerleştirmek demek: önce 1. güvercinin yuvası, sonra 2.'ninki... Bu, problemin doğal geri izleme sırası ve çatışmalar hemen ortaya çıkıyor ((*n* + 1). güvercinde). VSIDS ise çatışmalarda görülen değişkenleri öne çekiyor; simetrik bir problemde bu, aynı alt problemin simetrik kopyalarını farklı sıralarla yeniden keşfetmeye yol açabiliyor. Her iki durumda da çatışma sayısı üstel.

**4** – 9 × 9 × 9 = 729 değişken (*x*ᵣ꜀ᵥ: *r*. satır *c*. sütunda *v* var). Her hücrede en az bir değer: 81 cümlecik (9 literal). Her hücrede en fazla bir değer: 81 × 36 = 2 916 ikili cümlecik. Her satırda, sütunda ve kutuda her değer en az bir kez: 3 × 81 = 243 cümlecik; en fazla bir kez: 3 × 81 × 36 = 8 748 cümlecik. Toplam 11 988 cümlecik; verilen her rakam bir birim cümlecik ekliyor. Birim yayılımı tek başına kolay Sudoku'ların çoğunu çözüyor.

</details>

---

## Kaynaklar

- Martin Davis, George Logemann ve Donald Loveland, "A Machine Program for Theorem-Proving", *Communications of the ACM* 5(7), 1962.
- João P. Marques-Silva ve Karem A. Sakallah, "GRASP: A Search Algorithm for Propositional Satisfiability", *IEEE Transactions on Computers* 48(5), 1999.
- Matthew W. Moskewicz, Conor F. Madigan, Ying Zhao, Lintao Zhang ve Sharad Malik, "Chaff: Engineering an Efficient SAT Solver", *DAC* 2001.
- Niklas Eén ve Niklas Sörensson, "An Extensible SAT-solver" (MiniSat), *SAT* 2003.
- Gilles Audemard ve Laurent Simon, "Predicting Learnt Clauses Quality in Modern SAT Solvers" (Glucose), *IJCAI* 2009.
- Armin Haken, "The Intractability of Resolution", *Theoretical Computer Science* 39, 1985.
- Armin Biere, Marijn Heule, Hans van Maaren ve Toby Walsh (ed.), *Handbook of Satisfiability*, 2. baskı, IOS Press, 2021.
- Donald E. Knuth, *The Art of Computer Programming*, Cilt 4, Kısım 6: *Satisfiability*, 2015.

**Sıradaki ders:** SMT çözücüler. Teori çözücüleri, bit-vektörlerin SAT'a indirgenmesi (bit-blasting) ve Z3 ile Faz 5 bit hilelerinin 2⁶⁴ girdinin tamamı için ispatı.

---

## Ek: sat'ın tam kaynağı

<details>
<summary>sat.c</summary>

```c
/* sat.c: DIMACS CNF okuyan bir SAT cozucu: DPLL ya da CDCL (Ders 19.7).
   kullanim: sat [-dpll] dosya.cnf      (dosya yerine - : standart girdi) */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

/* literal l = 2v + isaret (isaret 1: degil); degil(l) = l ^ 1 */
static int nv, nc;
static int *lit;  static long nlit, kaplit;             /* butun cumleciklerin literalleri art arda */
static long *bas; static int *boy, *lbd; static int ncum, kapcum, nasil;  /* cumlecik i: lit[bas[i] .. bas[i]+boy[i]) */
static signed char *deger;                               /* -1 atanmamis, 0 yanlis, 1 dogru */
static int *duzey, *neden, *iz, niz, *duzey_bas, nduzey, kuyruk;
static signed char *son_faz;
static int **gozcu, *ngoz, *kapgoz;                      /* gozcu[l]: l'yi izleyen cumlecikler */
static long karar, yayilim, catisma, ogrenilen_literal;
static int dpll_kip;

static int lit_deger(int l) { int d = deger[l >> 1]; return d < 0 ? -1 : d ^ (l & 1); }
static void gozcu_ekle(int l, int c) {
    if (ngoz[l] == kapgoz[l]) { kapgoz[l] = kapgoz[l] ? 2 * kapgoz[l] : 4; gozcu[l] = realloc(gozcu[l], kapgoz[l] * sizeof(int)); }
    gozcu[l][ngoz[l]++] = c;
}
static int cumlecik_ekle(const int *l, int n) {
    if (ncum == kapcum) { kapcum = kapcum ? 2 * kapcum : 1024; bas = realloc(bas, kapcum * sizeof *bas); boy = realloc(boy, kapcum * sizeof *boy); lbd = realloc(lbd, kapcum * sizeof *lbd); }
    while (nlit + n > kaplit) { kaplit = kaplit ? 2 * kaplit : 1 << 16; lit = realloc(lit, kaplit * sizeof *lit); }
    bas[ncum] = nlit; boy[ncum] = n; lbd[ncum] = 0;
    memcpy(lit + nlit, l, n * sizeof *l); nlit += n;
    if (n >= 2) { gozcu_ekle(l[0], ncum); gozcu_ekle(l[1], ncum); }
    return ncum++;
}
static void ata(int l, int sebep) {
    int v = l >> 1;
    deger[v] = !(l & 1); duzey[v] = nduzey; neden[v] = sebep;
    iz[niz++] = l;
}

/* ---- VSIDS: etkinligi en yuksek degisken, ikili yigin (Ders 8.12) ---- */
static double *etkinlik, artis = 1;
static int *yigin, nyigin, *yer;
static int ustun(int a, int b) { return etkinlik[a] > etkinlik[b]; }
static void yukari(int i) {
    int v = yigin[i];
    while (i > 0 && ustun(v, yigin[(i - 1) / 2])) { yigin[i] = yigin[(i - 1) / 2]; yer[yigin[i]] = i; i = (i - 1) / 2; }
    yigin[i] = v; yer[v] = i;
}
static void asagi(int i) {
    int v = yigin[i];
    for (;;) {
        int c = 2 * i + 1;
        if (c >= nyigin) break;
        if (c + 1 < nyigin && ustun(yigin[c + 1], yigin[c])) c++;
        if (!ustun(yigin[c], v)) break;
        yigin[i] = yigin[c]; yer[yigin[i]] = i; i = c;
    }
    yigin[i] = v; yer[v] = i;
}
static void yigina_koy(int v) { if (yer[v] >= 0) return; yigin[nyigin] = v; yer[v] = nyigin; yukari(nyigin++); }
static int yigindan_al(void) { int v = yigin[0]; yer[v] = -1; if (--nyigin) { yigin[0] = yigin[nyigin]; asagi(0); } return v; }
static void canlandir(int v) {
    if ((etkinlik[v] += artis) > 1e100) { for (int i = 0; i < nv; i++) etkinlik[i] *= 1e-100; artis *= 1e-100; }
    if (yer[v] >= 0) yukari(yer[v]);
}

/* ---- birim yayilimi: iki gozcu literal ---- */
static int yay(void) {                                   /* catisan cumlecik ya da -1 */
    while (kuyruk < niz) {
        int p = iz[kuyruk++], yanlis = p ^ 1;           /* p dogru oldu: degil(p)'yi izleyenlere bak */
        int *g = gozcu[yanlis], n = ngoz[yanlis], j = 0;
        yayilim++;
        for (int i = 0; i < n; i++) {
            int c = g[i];
            int *l = lit + bas[c];
            if (l[0] == yanlis) { l[0] = l[1]; l[1] = yanlis; }     /* yanlis olan gozcu l[1]'de olsun */
            if (lit_deger(l[0]) == 1) { g[j++] = c; continue; }      /* zaten dogru */
            int k = 2;
            for (; k < boy[c]; k++) if (lit_deger(l[k]) != 0) break;
            if (k < boy[c]) {                                         /* yeni gozcu bulundu */
                l[1] = l[k]; l[k] = yanlis;
                gozcu_ekle(l[1], c);
                g = gozcu[yanlis];                                    /* realloc olmus olabilir: ayni liste degil, guvenli */
                continue;
            }
            g[j++] = c;
            if (lit_deger(l[0]) == 0) {                              /* catisma: kalanlari koru ve don */
                for (i++; i < n; i++) g[j++] = g[i];
                ngoz[yanlis] = j;
                return c;
            }
            ata(l[0], c);                                             /* birim */
        }
        ngoz[yanlis] = j;
    }
    return -1;
}

static void geri_al(int d) {
    if (nduzey <= d) return;
    for (int i = niz - 1; i >= duzey_bas[d]; i--) {
        int v = iz[i] >> 1;
        son_faz[v] = deger[v];
        deger[v] = -1;
        yigina_koy(v);
    }
    niz = kuyruk = duzey_bas[d];
    nduzey = d;
}

/* ---- catisma analizi: ilk tekil cikarim noktasi (1-UIP) ---- */
static int *ogrenilen, nogr, son_lbd;
static char *gordu;
static int analiz(int c, int *geri_duzey) {
    int sayac = 0, p = -1, i = niz - 1;
    nogr = 1;                                            /* ogrenilen[0]: UIP'nin degili, sonra konacak */
    do {
        int *l = lit + bas[c];
        for (int k = p < 0 ? 0 : 1; k < boy[c]; k++) {   /* neden cumleciginde l[0] = p, atla */
            int q = l[k], v = q >> 1;
            if (gordu[v] || duzey[v] == 0) continue;
            gordu[v] = 1; canlandir(v);
            if (duzey[v] == nduzey) sayac++;
            else ogrenilen[nogr++] = q;
        }
        while (!gordu[iz[i] >> 1]) i--;                  /* izde geriye: isaretli son atama */
        p = iz[i--];
        gordu[p >> 1] = 0;
        c = neden[p >> 1];
        if (c >= 0) {                                    /* neden cumleciginde p ilk literal olsun */
            int *l = lit + bas[c];
            for (int k = 0; k < boy[c]; k++) if (l[k] == p) { l[k] = l[0]; l[0] = p; break; }
        }
    } while (--sayac > 0);
    ogrenilen[0] = p ^ 1;
    int en = 0, ei = 1;                                  /* geri donus duzeyi: kalanlarin en yuksegi */
    for (int k = 1; k < nogr; k++) { gordu[ogrenilen[k] >> 1] = 0; if (duzey[ogrenilen[k] >> 1] > en) { en = duzey[ogrenilen[k] >> 1]; ei = k; } }
    if (nogr > 1) { int t = ogrenilen[1]; ogrenilen[1] = ogrenilen[ei]; ogrenilen[ei] = t; }   /* ikinci gozcu */
    *geri_duzey = en;
    artis *= 1 / 0.95;                                   /* VSIDS sonumlemesi */
    static int *damga, sayi;                            /* LBD: ogrenilen cumlecikteki farkli karar duzeyi sayisi */
    if (!damga) damga = calloc(nv + 2, sizeof *damga);
    sayi++; son_lbd = 0;
    for (int k = 0; k < nogr; k++) { int d = duzey[ogrenilen[k] >> 1]; if (damga[d] != sayi) { damga[d] = sayi; son_lbd++; } }
    return nogr;
}

/* ---- ogrenilen cumlecik veritabanini kucult (yalniz 0. duzeyde) ----
   0. duzeydeki atamalar kalici: dogru olan cumlecikleri sil, yanlis literalleri cumleciklerden at.
   Ogrenilenlerin LBD'si 2'den buyuk olanlarinin kotu yarisini sil. Gozcu listelerini bastan kur. */
static long silinen;
static int lbd_kiyas(const void *a, const void *b) {
    int x = *(const int *)a, y = *(const int *)b;
    return lbd[x] != lbd[y] ? lbd[x] - lbd[y] : boy[x] - boy[y];
}
static int azalt(void) {                                 /* 0: bos cumlecik (saglanamaz) */
    int nogr_c = ncum - nasil, *sira = malloc((nogr_c + 1) * sizeof *sira);
    char *sil = calloc(ncum, 1);
    for (int c = nasil; c < ncum; c++) sira[c - nasil] = c;
    qsort(sira, nogr_c, sizeof *sira, lbd_kiyas);
    for (int i = nogr_c / 2; i < nogr_c; i++) if (lbd[sira[i]] > 2) { sil[sira[i]] = 1; silinen++; }
    free(sira);
    long yaz = 0; int yeni_n = 0, yeni_asil = 0;
    for (int v = 0; v < 2 * nv; v++) ngoz[v] = 0;
    for (int c = 0; c < ncum; c++) {
        if (sil[c]) continue;
        int *l = lit + bas[c], m = 0, dogru = 0;
        long b0 = yaz;
        for (int k = 0; k < boy[c]; k++) { int d = lit_deger(l[k]); if (d == 1) { dogru = 1; break; } if (d < 0) lit[yaz + m++] = l[k]; }
        if (dogru) continue;
        if (m == 0) { free(sil); return 0; }
        if (m == 1) { ata(lit[yaz], -1); continue; }
        bas[yeni_n] = b0; boy[yeni_n] = m; lbd[yeni_n] = lbd[c];
        gozcu_ekle(lit[yaz], yeni_n); gozcu_ekle(lit[yaz + 1], yeni_n);
        yaz += m;
        if (c < nasil) yeni_asil++;
        yeni_n++;
    }
    for (int i = 0; i < niz; i++) neden[iz[i] >> 1] = -1;
    ncum = yeni_n; nasil = yeni_asil; nlit = yaz;
    free(sil);
    return 1;
}

/* Luby dizisi: 1 1 2 1 1 2 4 1 1 2 1 1 2 4 8 ... */
static double luby(int i) {
    int k = 1;
    while ((1 << k) - 1 < i + 1) k++;
    while ((1 << k) - 1 != i + 1) { i -= (1 << (k - 1)) - 1; k = 1; while ((1 << k) - 1 < i + 1) k++; }
    return 1 << (k - 1);
}

/* ---- arama ---- */
static int *ters_cevrildi;                               /* DPLL: duzeyin karari ters cevrildi mi */
static int coz(void) {
    if (yay() >= 0) return 0;
    long sinir = 100, bu_tur = 0, db_siniri = 2000 + nasil / 3; int tur = 0;
    for (;;) {
        int c = yay();
        if (c >= 0) {
            catisma++; bu_tur++;
            if (nduzey == 0) return 0;
            if (dpll_kip) {                              /* kronolojik geri izleme: ters cevrilmemis son karar */
                int d = nduzey;
                while (d > 0 && ters_cevrildi[d]) d--;
                if (d == 0) return 0;
                int l = iz[duzey_bas[d - 1]];            /* d. duzeyin karar literali */
                geri_al(d - 1);
                duzey_bas[nduzey++] = niz; ters_cevrildi[nduzey] = 1;
                ata(l ^ 1, -1);
                continue;
            }
            int gd, n = analiz(c, &gd);
            geri_al(gd);
            ogrenilen_literal += n;
            if (n == 1) ata(ogrenilen[0], -1);
            else { int yeni = cumlecik_ekle(ogrenilen, n); lbd[yeni] = son_lbd; ata(ogrenilen[0], yeni); }
            continue;
        }
        if (!dpll_kip && bu_tur >= sinir) {              /* yeniden baslat (Luby) */
            geri_al(0); bu_tur = 0; sinir = (long)(100 * luby(++tur));
            if (ncum - nasil > db_siniri) { if (!azalt()) return 0; db_siniri += db_siniri / 10; }
            continue;
        }
        int v = -1;                                      /* karar */
        if (dpll_kip) { for (int i = 0; i < nv; i++) if (deger[i] < 0) { v = i; break; } }
        else while (nyigin) { int u = yigindan_al(); if (deger[u] < 0) { v = u; break; } }
        if (v < 0) return 1;                             /* her degisken atandi: model */
        karar++;
        duzey_bas[nduzey++] = niz; ters_cevrildi[nduzey] = 0;
        ata(2 * v + (dpll_kip ? 0 : !son_faz[v]), -1);
    }
}

int main(int argc, char **argv) {
    const char *ad = NULL;
    for (int i = 1; i < argc; i++) { if (!strcmp(argv[i], "-dpll")) dpll_kip = 1; else ad = argv[i]; }
    FILE *f = !ad || !strcmp(ad, "-") ? stdin : fopen(ad, "r");
    if (!f) { perror(ad); return 2; }
    int ch;
    while ((ch = fgetc(f)) == 'c') while ((ch = fgetc(f)) != '\n' && ch != EOF) ;
    ungetc(ch, f);
    if (fscanf(f, " p cnf %d %d", &nv, &nc) != 2) { fprintf(stderr, "p cnf satiri yok\n"); return 2; }
    deger = malloc(nv); memset(deger, -1, nv);
    son_faz = calloc(nv, 1); gordu = calloc(nv, 1);
    duzey = calloc(nv, sizeof(int)); neden = calloc(nv, sizeof(int)); iz = calloc(nv, sizeof(int));
    duzey_bas = calloc(nv + 1, sizeof(int)); ters_cevrildi = calloc(nv + 2, sizeof(int));
    gozcu = calloc(2 * nv, sizeof *gozcu); ngoz = calloc(2 * nv, sizeof(int)); kapgoz = calloc(2 * nv, sizeof(int));
    etkinlik = calloc(nv, sizeof(double)); yigin = malloc(nv * sizeof(int)); yer = malloc(nv * sizeof(int));
    ogrenilen = malloc((nv + 1) * sizeof(int));
    for (int i = 0; i < nv; i++) { yer[i] = -1; yigina_koy(i); }
    int *tampon = malloc((nv + 1) * sizeof(int)), n = 0, x, bos = 0;
    while (fscanf(f, "%d", &x) == 1) {
        if (x) { tampon[n++] = 2 * (abs(x) - 1) + (x < 0); continue; }
        int m = 0;                                       /* tekrar eden literalleri at; l ve degil(l) ise cumlecik hep dogru */
        int dogru = 0;
        for (int i = 0; i < n; i++) {
            int t = 0;
            for (int j = 0; j < m; j++) { if (tampon[j] == tampon[i]) t = 1; if (tampon[j] == (tampon[i] ^ 1)) dogru = 1; }
            if (!t) tampon[m++] = tampon[i];
        }
        n = 0;
        if (dogru) continue;
        if (m == 0) bos = 1;
        else if (m == 1) { int d = lit_deger(tampon[0]); if (d == 0) bos = 1; else if (d < 0) ata(tampon[0], -1); }
        else cumlecik_ekle(tampon, m);
    }
    nasil = ncum;
    long asil_nlit = nlit; int asil_n = ncum; int *asil_lit = malloc(nlit * sizeof *asil_lit); long *asil_bas = malloc(ncum * sizeof *asil_bas); int *asil_boy = malloc(ncum * sizeof *asil_boy);
    memcpy(asil_lit, lit, nlit * sizeof *lit); memcpy(asil_bas, bas, ncum * sizeof *bas); memcpy(asil_boy, boy, ncum * sizeof *boy); (void)asil_nlit;
    long ogrenilen_toplam;
    clock_t t0 = clock();
    int sonuc = bos ? 0 : coz();
    double sn = (double)(clock() - t0) / CLOCKS_PER_SEC;
    if (sonuc) {                                         /* modeli orijinal cumleciklere karsi denetle */
        for (int c = 0; c < asil_n; c++) {
            int ok = 0;
            for (int k = 0; k < asil_boy[c]; k++) if (lit_deger(asil_lit[asil_bas[c] + k]) == 1) ok = 1;
            if (!ok) { printf("HATA: model cumlecik %d'yi saglamiyor\n", c); return 3; }
        }
    }
    printf("s %s\n", sonuc ? "SATISFIABLE" : "UNSATISFIABLE");
    ogrenilen_toplam = dpll_kip ? 0 : catisma;
    printf("c %s: %d degisken, %d cumlecik; %ld karar, %ld catisma, %ld ogrenilen (ort. %.1f literal), %ld silinen; %.3f s\n",
           dpll_kip ? "DPLL" : "CDCL", nv, asil_n, karar, catisma, ogrenilen_toplam,
           ogrenilen_toplam ? (double)ogrenilen_literal / ogrenilen_toplam : 0.0, silinen, sn);
    if (sonuc && getenv("MODEL")) { printf("v"); for (int i = 0; i < nv; i++) printf(" %d", deger[i] ? i + 1 : -(i + 1)); printf(" 0\n"); }
    return sonuc ? 10 : 20;
}
```

</details>

