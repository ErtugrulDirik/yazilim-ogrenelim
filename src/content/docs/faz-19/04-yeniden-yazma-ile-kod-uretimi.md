---
title: "19.4 Yeniden yazma ile kod üretimi"
description: "Yeniden yazmanın bir kod üreticisindeki iki işi: aynı dilde daha ucuz bir ifadeye geçmek (kural tabanlı optimizasyon) ve ifadeyi makine komutlarıyla örtmek (komut seçimi); Faz 5'in bit hilelerini koşullu kurallar olarak yazan 30 satırlık bir kural dosyası; değişmeli işlemler için kanonik sıra; AArch64'ün kaydırmalı toplama, madd, bic, orn, eon ve bitmask anlık değerlerini içeren 28 örtü ve en ucuz örtüyü dinamik programlamayla seçmek; çıktının gerçekten derlenip 10⁶ rastgele girdiyle sınanması; 15 ifadede saf seçicinin 47, kurallar ve örtülerle 25, Clang -O2'nin 27 komutu; Clang'ın (x ^ y) + ((x & y) << 1)'i x + y'ye indirememesi ve bizim eksik bir kural yüzünden bir komut kaybetmemiz."
---

Ders 19.2 ve 19.3 yeniden yazmayı soyut terimler üzerinde çalıştırdı. Bu ders onu bir kod üreticisine koyuyor. Bir derleyicinin arka ucunda yeniden yazma iki ayrı iş görüyor:

- **Optimizasyon:** bir ara temsil ifadesini aynı dilde daha ucuz bir ifadeye dönüştürmek. `x * 8 → x << 3`, `(x | y) - (x & y) → x ^ y`. LLVM'in InstCombine geçişi binlerce böyle kuraldan oluşuyor; GCC'nin kuralları `match.pd` adlı bir DSL'de yazılıyor ve `genmatch` aracı onlardan C kodu **üretiyor**.
- **Komut seçimi:** ara temsil ağacını hedef makinenin komutlarıyla **örtmek**. `x + (y << 3)` AArch64'te tek komut: `add x0, x0, x1, lsl #3`. LLVM'in seçicileri TableGen'de yazılmış desenlerden, Cranelift'inki ISLE adlı bir kural dilinden üretiliyor.

İkisi de aynı mekanizma: bir desen, bir eşleştirici, bir yerine koyma. Fark, sağ tarafın ne olduğunda: optimizasyonda yine bir ifade, komut seçiminde bir makine komutu.

---

## 1. Faz 5'in hileleri kural olarak

Faz 5 boyunca bir sürü özdeşlik ispatladık: 2'nin kuvvetiyle çarpma bir kaydırma (Ders 5.7), `(x | y) - (x & y) = x ^ y` (Ders 5.4), `~x + 1 = -x` (Ders 5.1). Her biri bir **eşitlik**; soldan sağa okununca bir yeniden yazma kuralı:

```text
# kurallar.txt: Faz 5'in bit hileleri ve cebirsel ozdeslikler, yeniden yazma kurallari olarak.
# A, B, C her alt ifadeye; K, M yalniz sabitlere uyar. "? kosul" sabitler uzerinde bir kosul.
# birim ve yutan ogeler
A + 0 -> A
A * 1 -> A
A * 0 -> 0
A & 0 -> 0
A | 0 -> A
A ^ 0 -> A
A - A -> 0
A ^ A -> 0
A & A -> A
A | A -> A
~~A -> A
-(-A) -> A
# sabitle carpma ve bolme (Ders 5.7, 5.14)
A * K -> A << log2(K) ? us2(K)
A * K -> A + (A << log2(K - 1)) ? us2a(K)
A * K -> (A << log2(K + 1)) - A ? us2e(K)
A / K -> A >> log2(K) ? us2(K)
A % K -> A & (K - 1) ? us2(K)
# aritmetik-mantik ozdeslikleri (Ders 5.4)
(A | B) - (A & B) -> A ^ B
(A & B) + (A | B) -> A + B
(A ^ B) + ((A & B) << 1) -> A + B
A - (A & B) -> A & ~B
(A | B) - B -> A & ~B
~A + 1 -> -A
~(A - 1) -> -A
~A | ~B -> ~(A & B)
~A & ~B -> ~(A | B)
A + A -> A << 1
(A << K) << M -> A << (K + M) ? (K + M) < 64
```

İki yenilik var. Birincisi, **sabit desen değişkenleri**: `K` ve `M` yalnızca sabitlere uyuyor; `A * K`, `x * 8`'e uyuyor, `x * y`'ye uymuyor. İkincisi, **koşullu kurallar**: `A * K -> A << log2(K) ? us2(K)` yalnızca `K` 2'nin kuvvetiyse uygulanıyor. Koşul ve sağ taraftaki `log2(K)` derleme anında, eşleşen sabit üzerinde hesaplanıyor. Biçimsel olarak bu bir **koşullu terim yeniden yazma sistemi**; konfluens ve sonlanma kuramı koşulsuz sistemlerinkine benziyor ama daha karmaşık (Baader–Nipkow, §4.4 notları).

`x * 9` için üç kural adaydı: `A * K → A << log2(K)` (9 2'nin kuvveti değil, koşul sağlanmıyor), `A * K → A + (A << log2(K - 1))` (9 = 8 + 1, uygulanır) ve `A * K → (A << log2(K + 1)) - A` (9 + 1 = 10, değil). İlk uygulanabilen kazanıyor; kuralların **sırası** bir karar. Bu kararın bedelini 6. bölümde göreceğiz.

## 2. Motor

İfadeler Ders 19.2'deki gibi hash-consing'li ağaçlar; ayrıştırıcı C'nin operatör önceliklerini izliyor. Ağaç kurulurken iki çocuğu da sabit olan her düğüm **katlanıyor** (`kur`): `log2(K - 1)` gibi sağ taraflar böylece tek bir sabite iniyor.

```c
/* sabit katlama: iki cocugu da sabitse hesapla */
static int kur(int op, int a, int b) {
    if (ikili_mi(op) && N[a].op == SAB && N[b].op == SAB) {
        uint64_t x = N[a].d, y = N[b].d;
        switch (op) {
        case TOPLA: return sabit(x + y);  case CIKAR: return sabit(x - y);  case CARP: return sabit(x * y);
        case BOL: if (y) return sabit(x / y); break;  case MOD: if (y) return sabit(x % y); break;
        case VE: return sabit(x & y);  case VEYA: return sabit(x | y);  case XOR: return sabit(x ^ y);
        case SOLA: if (y < 64) return sabit(x << y); break;  case SAGA: if (y < 64) return sabit(x >> y); break;
        }
    }
    if (op == DEGIL && N[a].op == SAB) return sabit(~N[a].d);
    if (op == EKSI && N[a].op == SAB) return sabit(-N[a].d);
    return dugum(op, a, b, 0, NULL);
}
```

Eşleştirme Ders 19.2'nin `eslestir`'i, `K` ve `M` için bir sabit denetimiyle. Yerleştirme yerleşik fonksiyonları (`log2`, `us2`, ...) eşleşen sabitler üzerinde hesaplıyor; koşul da aynı yolla bir sabite iniyor ve sıfırdan farklıysa kural uygulanıyor:

```c
static int yerlestir(int d) {
    if (N[d].op == DEG && desen_mi(N[d].ad)) return ikame[(int)N[d].ad[0]] - 1;
    if (N[d].op == DEG || N[d].op == SAB) return d;
    int a = yerlestir(N[d].a), b = N[d].b >= 0 ? yerlestir(N[d].b) : -1;
    if (N[d].op == CAGRI) {                               /* yerlesik fonksiyonlar sabitler uzerinde */
        uint64_t x = N[a].d;
        if (!strcmp(N[d].ad, "log2")) return sabit(63 - __builtin_clzll(x));
        if (!strcmp(N[d].ad, "us2")) return sabit(N[a].op == SAB && (x & (x - 1)) == 0 && x);   /* 2'nin kuvveti mi */
        if (!strcmp(N[d].ad, "us2a")) { uint64_t y = x - 1; return sabit(N[a].op == SAB && y && (y & (y - 1)) == 0); }  /* x = 2^k + 1 */
        if (!strcmp(N[d].ad, "us2e")) { uint64_t y = x + 1; return sabit(N[a].op == SAB && y && (y & (y - 1)) == 0); }  /* x = 2^k - 1 */
    }
    return kur(N[d].op, a, b);
}

static long uygulama[128];
static int sira(int e);
static int sadelestir(int e) {                            /* en icteki strateji, sabit noktaya kadar */
    if (N[e].op == DEG || N[e].op == SAB) return e;
    int a = sadelestir(N[e].a), b = N[e].b >= 0 ? sadelestir(N[e].b) : -1;
    e = sira(kur(N[e].op, a, b));
    for (int r = 0; r < nk; r++) {
        memset(ikame, 0, sizeof ikame);
        if (!eslestir(K[r].sol, e)) continue;
        if (K[r].kosul >= 0) { int k = yerlestir(K[r].kosul); if (N[k].op != SAB || !N[k].d) continue; }
        uygulama[r]++;
        return sadelestir(yerlestir(K[r].sag));
    }
    return e;
}
```

Ders 19.2'nin değişmelilik sorunu burada da var: `x - (x & y)` için yazılmış `A - (A & B)` kuralı, `x - (y & x)`'e uymaz. Çözüm Ders 12.12'deki gibi bir **kanonik sıra**: değişmeli bir işlemin argümanlarını sabit bir kurala göre dizmek. Burada sıra: önce değişkenler (ada göre), sonra diğer işlemler, sonra `~`, `*`, `<<` düğümleri, en sonda sabitler. Kuralların sol tarafları da aynı sıraya sokuluyor; böylece her kural tek bir biçimde yazılabiliyor:

```c
/* degismeli islemlerde sabiti ve ozel alt agaclari saga koy: kurallar ve ortuler tek yonde yazilabilsin */
static int sira(int e) {
    if (N[e].op == DEG || N[e].op == SAB) return e;
    int a = sira(N[e].a), b = N[e].b >= 0 ? sira(N[e].b) : -1;
    int op = N[e].op;
    if ((op == TOPLA || op == CARP || op == VE || op == VEYA || op == XOR) && b >= 0) {
        int sa = N[a].op == SAB ? 3 : N[a].op == DEGIL || N[a].op == CARP || N[a].op == SOLA ? 2 : N[a].op == DEG ? 0 : 1;
        int sb = N[b].op == SAB ? 3 : N[b].op == DEGIL || N[b].op == CARP || N[b].op == SOLA ? 2 : N[b].op == DEG ? 0 : 1;
        if (sa > sb || (sa == sb && sa == 0 && strcmp(N[a].ad, N[b].ad) > 0)) { int t = a; a = b; b = t; }
    }
    return kur(op, a, b);
}
```

Sabitlerin sağa, `~` ve `<<` düğümlerinin sağa yakın durması bilinçli: komut seçicideki örtüler (`bic x, a, b` = `a & ~b`, `add x, a, b, lsl #k` = `a + (b << k)`) özel alt ağacı **ikinci** argümanda bekliyor.

## 3. Komut seçimi: ağaç örtme

Bir komut, ara temsil ağacının bir **parçasını** hesaplıyor. `add x0, x1, x2, lsl #3` şu desene karşılık geliyor:

```text
      +
     / \
    a   <<
       /  \
      b    3
```

Komut seçimi, ağacı bu tür desenlerle (**örtüler**, tiles) üst üste binmeden kaplamak: her düğüm tam olarak bir örtünün **içinde**, her örtünün yaprakları ya ağacın yaprakları ya da başka bir örtünün kökü (o örtünün sonucu bir yazmaçta). Her örtünün bir maliyeti var; amaç toplam maliyeti en aza indirmek.

`secici`'nin 28 örtüsü AArch64'ün tamsayı komutlarının bir alt kümesi:

| Örtü | Desen | Komut | Maliyet |
| --- | --- | --- | --- |
| ADD, SUB, AND, ORR, EOR, LSL, LSR | `a op b` | `add x, a, b` ... | 1 |
| ADDI, SUBI | `a ± k`, 0 ≤ k < 4096 | `add x, a, #k` | 1 |
| ANDI, ORRI, EORI | `a op k`, k bir **bitmask anlık değeri** | `and x, a, #k` | 1 |
| LSLI, LSRI | `a << k`, `a >> k` | `lsl x, a, #k` | 1 |
| ADDS, SUBS | `a ± (b << k)` | `add x, a, b, lsl #k` | 1 |
| BIC, ORN, EON | `a & ~b`, `a \| ~b`, `a ^ ~b` | `bic x, a, b` ... | 1 |
| MVN, NEG | `~a`, `-a` | `mvn x, a` ... | 1 |
| MUL | `a * b` | `mul x, a, b` | 3 |
| MADD, MSUB | `a ± b * c` | `madd x, b, c, a` | 3 |
| UDIV | `a / b` | `udiv x, a, b` | 10 |
| UREM | `a % b` | `udiv` + `msub` | 13 |

Maliyetler kabaca gecikmeler (Apple M2'de `mul` 3 çevrim, 64 bit `udiv` 7–9). Sabitler `movz`/`movk` dizileriyle (16 bitlik parça başına bir komut) yazmaca konuyor.

**Bitmask anlık değerleri** AArch64'ün en tuhaf kodlamalarından biri: `and`, `orr`, `eor` 12 bitlik bir alana sığan, ama 64 bitlik **çok sayıda** sabiti ifade edebiliyor. Kural: 2, 4, 8, 16, 32 ya da 64 bitlik bir öğe tekrarlanıyor ve öğe, ardışık birlerin döndürülmüş hali. `0xff00ff00ff00ff00` (16 bitlik `0xff00` öğesinin tekrarı) geçerli; `0x1234` değil. Denetim, tanımın doğrudan çevirisi:

```c
static int mantiksal_anlik(uint64_t v) {                  /* AArch64 bitmask immediate mi? */
    if (v == 0 || v == ~0ull) return 0;
    for (int boy = 2; boy <= 64; boy *= 2) {             /* oge boyu: 2..64, desen her ogede ayni olmali */
        uint64_t m = boy == 64 ? ~0ull : (1ull << boy) - 1, o = v & m;
        int tekrar = 1;
        for (int i = boy; i < 64; i += boy) if (((v >> i) & m) != o) { tekrar = 0; break; }
        if (!tekrar) continue;
        for (int r = 0; r < boy; r++) {                  /* oge, donusturulmus ardisik birler olmali */
            uint64_t d = r ? ((o >> r) | (o << (boy - r))) & m : o;
            if (d && (d & (d + 1)) == 0) return 1;
        }
    }
    return 0;
}
```

En ucuz örtüyü bulmak bir **dinamik programlama** (Aho–Ganapathi–Tjiang, 1989): bir düğümü yazmaca koymanın en düşük maliyeti, ona uyan her örtü için "örtünün maliyeti + örtünün yapraklarındaki alt ağaçların en düşük maliyeti"nin en küçüğü. Hash-consing sayesinde her düğümün maliyeti bir kez hesaplanıp saklanıyor:

```c
static int ortu_dene(int e, int r, int *en, int *eni) {
    Dugum *d = &N[e]; int c = -1;
    int A = d->a, B = d->b;
    switch (r) {
    case R_ADD: if (d->op == TOPLA) c = 1 + sec(A) + sec(B); break;
    case R_ADDI: if (d->op == TOPLA && N[B].op == SAB && N[B].d < 4096) c = 1 + sec(A); break;
    case R_ADDS: if (d->op == TOPLA && N[B].op == SOLA && kaydir_anlik(N[B].b)) c = 1 + sec(A) + sec(N[B].a); break;
    case R_SUB: if (d->op == CIKAR) c = 1 + sec(A) + sec(B); break;
    case R_SUBI: if (d->op == CIKAR && N[B].op == SAB && N[B].d < 4096) c = 1 + sec(A); break;
    case R_SUBS: if (d->op == CIKAR && N[B].op == SOLA && kaydir_anlik(N[B].b)) c = 1 + sec(A) + sec(N[B].a); break;
    case R_MUL: if (d->op == CARP) c = 3 + sec(A) + sec(B); break;
    case R_MADD: if (d->op == TOPLA && N[B].op == CARP) c = 3 + sec(A) + sec(N[B].a) + sec(N[B].b); break;
    case R_MSUB: if (d->op == CIKAR && N[B].op == CARP) c = 3 + sec(A) + sec(N[B].a) + sec(N[B].b); break;
    case R_AND: if (d->op == VE) c = 1 + sec(A) + sec(B); break;
    case R_ANDI: if (d->op == VE && N[B].op == SAB && mantiksal_anlik(N[B].d)) c = 1 + sec(A); break;
    case R_ORR: if (d->op == VEYA) c = 1 + sec(A) + sec(B); break;
    case R_ORRI: if (d->op == VEYA && N[B].op == SAB && mantiksal_anlik(N[B].d)) c = 1 + sec(A); break;
    case R_EOR: if (d->op == XOR) c = 1 + sec(A) + sec(B); break;
    case R_EORI: if (d->op == XOR && N[B].op == SAB && mantiksal_anlik(N[B].d)) c = 1 + sec(A); break;
    case R_BIC: if (d->op == VE && N[B].op == DEGIL) c = 1 + sec(A) + sec(N[B].a); break;
    case R_ORN: if (d->op == VEYA && N[B].op == DEGIL) c = 1 + sec(A) + sec(N[B].a); break;
    case R_EON: if (d->op == XOR && N[B].op == DEGIL) c = 1 + sec(A) + sec(N[B].a); break;
    case R_MVN: if (d->op == DEGIL) c = 1 + sec(A); break;
    case R_NEG: if (d->op == EKSI) c = 1 + sec(A); break;
    case R_LSLI: if (d->op == SOLA && kaydir_anlik(B)) c = 1 + sec(A); break;
    case R_LSRI: if (d->op == SAGA && kaydir_anlik(B)) c = 1 + sec(A); break;
    case R_LSL: if (d->op == SOLA) c = 1 + sec(A) + sec(B); break;
    case R_LSR: if (d->op == SAGA) c = 1 + sec(A) + sec(B); break;
    case R_UDIV: if (d->op == BOL) c = 10 + sec(A) + sec(B); break;
    case R_UREM: if (d->op == MOD) c = 13 + sec(A) + sec(B); break;
    }
    if (saf_kip && (r == R_ADDS || r == R_SUBS || r == R_MADD || r == R_MSUB || r == R_BIC || r == R_ORN || r == R_EON)) c = -1;
    if (c >= 0 && c < *en) { *en = c; *eni = r; }
    return c;
}

static int sec(int e);
static int kaydir_anlik(int e) { return N[e].op == SAB && N[e].d < 64; }
static int ortu_dene(int e, int r, int *en, int *eni) {
    Dugum *d = &N[e]; int c = -1;
    int A = d->a, B = d->b;
    switch (r) {
    case R_ADD: if (d->op == TOPLA) c = 1 + sec(A) + sec(B); break;
    case R_ADDI: if (d->op == TOPLA && N[B].op == SAB && N[B].d < 4096) c = 1 + sec(A); break;
    case R_ADDS: if (d->op == TOPLA && N[B].op == SOLA && kaydir_anlik(N[B].b)) c = 1 + sec(A) + sec(N[B].a); break;
    case R_SUB: if (d->op == CIKAR) c = 1 + sec(A) + sec(B); break;
    case R_SUBI: if (d->op == CIKAR && N[B].op == SAB && N[B].d < 4096) c = 1 + sec(A); break;
    case R_SUBS: if (d->op == CIKAR && N[B].op == SOLA && kaydir_anlik(N[B].b)) c = 1 + sec(A) + sec(N[B].a); break;
    case R_MUL: if (d->op == CARP) c = 3 + sec(A) + sec(B); break;
    case R_MADD: if (d->op == TOPLA && N[B].op == CARP) c = 3 + sec(A) + sec(N[B].a) + sec(N[B].b); break;
    case R_MSUB: if (d->op == CIKAR && N[B].op == CARP) c = 3 + sec(A) + sec(N[B].a) + sec(N[B].b); break;
    case R_AND: if (d->op == VE) c = 1 + sec(A) + sec(B); break;
    case R_ANDI: if (d->op == VE && N[B].op == SAB && mantiksal_anlik(N[B].d)) c = 1 + sec(A); break;
    case R_ORR: if (d->op == VEYA) c = 1 + sec(A) + sec(B); break;
    case R_ORRI: if (d->op == VEYA && N[B].op == SAB && mantiksal_anlik(N[B].d)) c = 1 + sec(A); break;
    case R_EOR: if (d->op == XOR) c = 1 + sec(A) + sec(B); break;
    case R_EORI: if (d->op == XOR && N[B].op == SAB && mantiksal_anlik(N[B].d)) c = 1 + sec(A); break;
    case R_BIC: if (d->op == VE && N[B].op == DEGIL) c = 1 + sec(A) + sec(N[B].a); break;
    case R_ORN: if (d->op == VEYA && N[B].op == DEGIL) c = 1 + sec(A) + sec(N[B].a); break;
    case R_EON: if (d->op == XOR && N[B].op == DEGIL) c = 1 + sec(A) + sec(N[B].a); break;
    case R_MVN: if (d->op == DEGIL) c = 1 + sec(A); break;
    case R_NEG: if (d->op == EKSI) c = 1 + sec(A); break;
    case R_LSLI: if (d->op == SOLA && kaydir_anlik(B)) c = 1 + sec(A); break;
    case R_LSRI: if (d->op == SAGA && kaydir_anlik(B)) c = 1 + sec(A); break;
    case R_LSL: if (d->op == SOLA) c = 1 + sec(A) + sec(B); break;
    case R_LSR: if (d->op == SAGA) c = 1 + sec(A) + sec(B); break;
    case R_UDIV: if (d->op == BOL) c = 10 + sec(A) + sec(B); break;
    case R_UREM: if (d->op == MOD) c = 13 + sec(A) + sec(B); break;
    }
    if (saf_kip && (r == R_ADDS || r == R_SUBS || r == R_MADD || r == R_MSUB || r == R_BIC || r == R_ORN || r == R_EON)) c = -1;
    if (c >= 0 && c < *en) { *en = c; *eni = r; }
    return c;
}
```

Bu, Faz 9'daki dinamik programlamanın ağaç üzerindeki hali ve **en iyi** örtüyü veriyor. Daha basit bir alternatif olan **en büyük lokma** (maximal munch) kökten başlayıp her düğümde en büyük deseni açgözlü seçiyor; çoğu zaman yeterli, ama en iyiyi garanti etmiyor. Ders 20.12'de bu dinamik programlamayı yapan kodun kendisini bir makine tanımından **üreteceğiz** (BURG).

## 4. Kod üretimi

Seçilen örtüler sonradan-sıralı gezilerek komutlara dönüşüyor. Yazmaç ataması en basit haliyle: bir ağaçta her ara sonuç tam bir kez kullanılıyor, dolayısıyla geçici yazmaçlar bir **yığın** düzeninde (x9, x10, ...) alınıp çocuklar bitince geri veriliyor. Kökün sonucu doğrudan dönüş yazmacı `x0`'a yazılıyor:

```c
static int kok;                                            /* kokun sonucu dogrudan x0'a */
static int hedef(int e, int taban) { if (e == kok) return 0; sonraki_yazmac = taban; return yazmac(); }
static int uret(int e) {                                   /* sonucun bulundugu yazmac numarasi */
    Dugum *d = &N[e];
    int A = d->a, B = d->b, r = ss[e], taban = sonraki_yazmac;   /* cocuklarin gecici yazmaclari geri alinir */
    if (r == R_DEG) return d->ad[0] - 'x';                /* x, y, z -> x0, x1, x2 */
    if (r == R_SAB) {
        int h = hedef(e, taban); uint64_t v = d->d; int ilk = 1;
        for (int i = 0; i < 4; i++) {
            unsigned parca = v >> 16 * i & 0xFFFF;
            if (!parca && !(ilk && i == 3)) continue;
            komut(ilk ? "movz x%d, #%u, lsl #%d" : "movk x%d, #%u, lsl #%d", h, parca, 16 * i); ilk = 0;
        }
        return h;
    }
    int h, a, b, c;
    switch (r) {
#define IKI(ad) a = uret(A); b = uret(B); h = hedef(e, taban); komut(ad " x%d, x%d, x%d", h, a, b); break
    case R_ADD: IKI("add"); case R_SUB: IKI("sub"); case R_MUL: IKI("mul"); case R_AND: IKI("and");
    case R_ORR: IKI("orr"); case R_EOR: IKI("eor"); case R_LSL: IKI("lsl"); case R_LSR: IKI("lsr"); case R_UDIV: IKI("udiv");
#define ANLIK(ad) a = uret(A); h = hedef(e, taban); komut(ad " x%d, x%d, #%llu", h, a, (unsigned long long)N[B].d); break
    case R_ADDI: ANLIK("add"); case R_SUBI: ANLIK("sub"); case R_ANDI: ANLIK("and"); case R_ORRI: ANLIK("orr");
    case R_EORI: ANLIK("eor"); case R_LSLI: ANLIK("lsl"); case R_LSRI: ANLIK("lsr");
    case R_ADDS: a = uret(A); b = uret(N[B].a); h = hedef(e, taban); komut("add x%d, x%d, x%d, lsl #%llu", h, a, b, (unsigned long long)N[N[B].b].d); break;
    case R_SUBS: a = uret(A); b = uret(N[B].a); h = hedef(e, taban); komut("sub x%d, x%d, x%d, lsl #%llu", h, a, b, (unsigned long long)N[N[B].b].d); break;
    case R_MADD: a = uret(A); b = uret(N[B].a); c = uret(N[B].b); h = hedef(e, taban); komut("madd x%d, x%d, x%d, x%d", h, b, c, a); break;
    case R_MSUB: a = uret(A); b = uret(N[B].a); c = uret(N[B].b); h = hedef(e, taban); komut("msub x%d, x%d, x%d, x%d", h, b, c, a); break;
    case R_BIC: a = uret(A); b = uret(N[B].a); h = hedef(e, taban); komut("bic x%d, x%d, x%d", h, a, b); break;
    case R_ORN: a = uret(A); b = uret(N[B].a); h = hedef(e, taban); komut("orn x%d, x%d, x%d", h, a, b); break;
    case R_EON: a = uret(A); b = uret(N[B].a); h = hedef(e, taban); komut("eon x%d, x%d, x%d", h, a, b); break;
    case R_MVN: a = uret(A); h = hedef(e, taban); komut("mvn x%d, x%d", h, a); break;
    case R_NEG: a = uret(A); h = hedef(e, taban); komut("neg x%d, x%d", h, a); break;
    case R_UREM: a = uret(A); b = uret(B); c = yazmac(); h = hedef(e, taban);   /* bolum ayri yazmacta: a ezilmesin */
        komut("udiv x%d, x%d, x%d", c, a, b); komut("msub x%d, x%d, x%d, x%d", h, c, b, a); break;
    default: fprintf(stderr, "ortu yok\n"); exit(1);
    }
    return h;
}
```

`UREM`'de dikkat gereken bir ayrıntı: `udiv` ve `msub` aynı hedef yazmaca yazarsa ve hedef `x0` ise, `msub` girdisi olan `x` (o da `x0`) ezilmiş oluyor. Bölüm bu yüzden ayrı bir yazmaçta tutuluyor. Bu tür hatalar, aşağıdaki sınama olmadan fark edilmesi zor hatalar.

Üretici iki dosya yazıyor: `f.s` (AArch64 assembly, macOS çağrı kuralı: argümanlar `x0`, `x1`, `x2`'de) ve `ref.c` (ifadenin **orijinal**, yeniden yazılmamış C hali). Bir sınama sürücüsü ikisini 10⁶ rastgele girdide karşılaştırıyor; girdilerin dörtte biri küçük sayılar (`s >> (s & 63)`), böylece sınır durumları da deneniyor:

```c
#include <stdint.h>
#include <stdio.h>
uint64_t f(uint64_t, uint64_t, uint64_t);
uint64_t ref(uint64_t, uint64_t, uint64_t);
int main(void) {
    uint64_t s = 0x9E3779B97F4A7C15ull; long hata = 0;
    for (int i = 0; i < 1000000; i++) {
        uint64_t v[3];
        for (int k = 0; k < 3; k++) { s ^= s << 13; s ^= s >> 7; s ^= s << 17; v[k] = (i & 3) == 0 ? s >> (s & 63) : s; }
        if (f(v[0], v[1], v[2]) != ref(v[0], v[1], v[2])) { if (hata++ < 3) printf("  fark: x=%llx\n", (unsigned long long)v[0]); }
    }
    printf("  1000000 rastgele girdi, %ld fark\n", hata);
}
```

```text
$ ./secici kurallar.txt 'x - (x & y) + z * 3' && cc -O2 -o dene dene.c f.s ref.c && ./dene
girdi:  ((x - (x & y)) + (z * 3ull))
sonra:  ((x & ~(y)) + (z + (z << 1ull)))
  kural: A * K -> A + (A << log2(K - 1)) ? us2a(K)
  kural: A - (A & B) -> A & ~B
maliyet 3, 3 komut (ret haric):
    bic x9, x0, x1
    add x10, x2, x2, lsl #1
    add x0, x9, x10
  1000000 rastgele girdi, 0 fark
```

İki kural ifadeyi yeniden yazdı; seçici `x & ~y`'yi tek bir `bic`'e, `z + (z << 1)`'i tek bir kaydırmalı `add`'e örttü.

## 5. Sonuçlar

On beş ifade, dört seçici. **Saf**: kural yok, her işlem tek bir temel komut (kaydırmalı toplama, `madd`, `bic` gibi birleşik örtüler kapalı). **Örtü**: kural yok, bütün örtüler açık. **Kural + örtü**: ikisi birlikte. **Clang**: aynı ifadenin C halinin `cc -O2` çıktısı. Her sütundaki üretilmiş kod 10⁶ girdiyle sınandı; son sütun üç sınamadaki toplam fark sayısı.

| İfade | saf | örtü | kural + örtü | Clang -O2 | fark |
| --- | --- | --- | --- | --- | --- |
| `x * 9` | 2 | 2 | 1 | 1 | 0 |
| `x * 7` | 2 | 2 | 2 | 2 | 0 |
| `x * 1024 + y / 16` | 5 | 4 | 2 | 2 | 0 |
| `x % 64 + (y & ~z)` | 6 | 5 | 3 | 3 | 0 |
| `(x \| y) - (x & y)` | 3 | 3 | 1 | 1 | 0 |
| `(x & y) + (x \| y)` | 3 | 3 | 1 | 1 | 0 |
| `(x ^ y) + ((x & y) << 1)` | 4 | 3 | 1 | 3 | 0 |
| `x - (x & y)` | 2 | 2 | 1 | 1 | 0 |
| `~x + 1` | 2 | 2 | 1 | 1 | 0 |
| `~x & ~y` | 3 | 2 | 2 | 2 | 0 |
| `x + y * z` | 2 | 1 | 1 | 1 | 0 |
| `(x << 3) << 5` | 2 | 2 | 1 | 1 | 0 |
| `x * 0x1234567` | 3 | 3 | 3 | 3 | 0 |
| `(x & 0xff00ff00ff00ff00) \| (y & 0x00ff00ff00ff00ff)` | 3 | 3 | 3 | 3 | 0 |
| `(x \| y) - y + ~(z - 1)` | 5 | 5 | 3 | 2 | 0 |
| **toplam** | **47** | **42** | **25** | **27** | **0** |

(`ret` sayılmadı.) 45 × 10⁶ sınamada sıfır fark. Örtüler tek başına 5 komut kazandırıyor; asıl kazanç kurallardan geliyor (17 komut), çünkü kurallar **ağacın biçimini** değiştirip örtülerin uyabileceği hale getiriyor: `x * 9` bir `mul` örtüsüne uyuyor, `x + (x << 3)` ise tek bir kaydırmalı `add`'e.

## 6. Kim kazanıyor, neden?

**Biz kazanıyoruz:** `(x ^ y) + ((x & y) << 1)`. Bu, Faz 5'teki "toplamanın taşıma ile ifadesi" (`x + y = (x ^ y) + 2(x & y)`); Clang bunu tanımıyor:

```text
$ cc -O2 -S -o - ref.c
	eor	x8, x1, x0
	and	x9, x1, x0
	add	x0, x8, x9, lsl #1
```

Clang örtüleri bizimki kadar iyi kullanıyor (`add ..., lsl #1`), ama ifadenin `x + y` olduğunu bilmiyor; InstCombine'da bu kural yok. Bizim kural dosyamızda var, çünkü Faz 5'te ispatladık.

**Clang kazanıyor:** `(x | y) - y + ~(z - 1)`.

```text
$ ./secici kurallar.txt '(x | y) - y + ~(z - 1)'
sonra:  ((x & ~(y)) + -(z))
    bic x9, x0, x1
    neg x10, x2
    add x0, x9, x10
$ cc -O2 -S -o - ref.c
	bic	x8, x0, x1
	sub	x0, x8, x2
```

İki kuralımız doğru çalıştı ve `(x & ~y) + -z` verdi; ama `a + -b → a - b` kuralı dosyada yok. Kural tabanlı bir optimizer **kurallarının toplamından** ibaret: eksik bir kural, kaçırılmış bir optimizasyon. LLVM'in InstCombine'ı on beş yıldır kural ekleyerek büyüyor ve hâlâ eksik kurallar bulunuyor (Ders 19.9'daki Souper'ın işi tam olarak bu).

**Kimse kazanmıyor:** `x * 7`. `(x << 3) - x` iki komut (`lsl`, `sub`), `mul` ile sabit de iki komut (`mov`, `mul`). Kuralımız yine de `x * 7`'yi yeniden yazıyor, çünkü kural **maliyeti bilmiyor**: sol taraf eşleşince uygulanıyor. Burada zararsız (kaydırma ve çıkarma `mul`'den düşük gecikmeli), ama genel olarak tehlikeli: bir kural ifadeyi bir örtünün artık uyamayacağı biçime getirebilir. Örneğin `x + y * 7`, kuralsız seçicide `movz` + `madd`: 2 komut, maliyet 4. Kural `y * 7`'yi `(y << 3) - y`'ye çevirince `madd` örtüsü artık uyamıyor; `lsl`, `sub`, `add`: 3 komut, maliyet 3. Komut sayısına bakarsak kural zarar verdi, gecikme modelimize bakarsak yararlı oldu. Asıl sorun, kararın hiçbir ölçüye bakılmadan verilmesi: optimizasyon kuralları ile komut seçimi **birbirinden habersiz**.

Bu Faz 16'daki geçiş sırası probleminin bir başka yüzü: hangi kuralın, hangi sırayla uygulanacağı ve ne zaman uygulanmaması gerektiği yerel olarak bilinemiyor. İki ders sonra bu soruyu tamamen ortadan kaldıran bir yöntem göreceğiz: bütün kuralları **aynı anda** uygulayıp bütün eşdeğer ifadeleri tutmak ve en ucuzunu ancak sonda, maliyet modeline bakarak seçmek.

## 7. Kuralların doğruluğu

Her kural 64 bitlik tamsayılar (ℤ/2⁶⁴ℤ) üzerinde bir teorem. `A % K -> A & (K - 1) ? us2(K)` işaretsiz sayılarda doğru, işaretli sayılarda **yanlış** (`-7 % 8 = -7`, ama `-7 & 7 = 1`). `A / K -> A >> log2(K)` de öyle. Burada bütün değerler işaretsiz olduğu için sorun yok; ama bir derleyicinin kural tabanında bu tür ayrımlar sayısız. Lopes ve arkadaşlarının Alive aracı (PLDI 2015) InstCombine'ın 334 kuralını SMT ile denetleyip **8 hatalı kural** buldu. Burada her kuralı 10⁶ girdiyle **sınadık**; Ders 19.8'de Z3 ile her birini 2⁶⁴ girdinin tamamı için **ispatlayacağız**.

---

## Alıştırmalar

**1** – `kurallar.txt`'ye `A + -B -> A - B` kuralını ekle ve son ifadeyi yeniden dene. Kaç komut çıkıyor? Kural `sira`'nın koyduğu sıraya uyuyor mu?

**2** – `x + y * 7` için önce kuralsız (`-kuralsiz`), sonra kurallı üretim yap. Hangisi kaç komut? 6. bölümdeki iddiayı doğrula ve kural dosyasında bu durumu önleyecek bir değişiklik öner.

**3** – AArch64'te `0x00000000ffffffff`, `0x5555555555555555`, `0x0f0f0f0f0f0f0f0f`, `0x123` sabitlerinden hangileri bitmask anlık değeri? `mantiksal_anlik`'i elle izle.

**4** – İşaretli bölme için `A / K -> A >> log2(K)` neden yanlış? İşaretli 2'nin kuvvetine bölmenin doğru kural dizisini (Ders 16.11) yaz.

<details>
<summary>Cevaplar</summary>

**1** – `(x & ~y) + -z` artık `(x & ~y) - z`'ye iniyor; `bic` ve `sub`: 2 komut, Clang ile aynı, ve sınama yine 10⁶ girdide 0 fark veriyor. `sira` `+`'nın argümanlarını diziyor ve `EKSI` düğümü "diğer işlemler" sınıfında; `x & ~y` de öyle. Aynı sınıftaki iki düğümün sırası değişmediği için `(x & ~y) + -z` olduğu gibi kalıyor ve `A + -B` deseni uyuyor. Kanonik sıra bütün durumları kapsamıyorsa (ör. `-z + (x & ~y)`), kuralın iki yönlü yazılması ya da sıranın genişletilmesi gerekir.

**2** – Kuralsız: `movz x9, #7` ve `madd x0, x1, x9, x0`; 2 komut, maliyet 4. Kurallı: `lsl x9, x1, #3`, `sub x9, x9, x1`, `add x0, x0, x9`; 3 komut, maliyet 3. Hangisinin iyi olduğu ölçüye bağlı: kod boyutu için birincisi, gecikme için (seçicinin maliyet modelinde) ikincisi. Kural dosyasında yapılabilecek tek şey kuralı daraltmak (ör. yalnızca `K = 2^k ± 1` ve `k` küçükse), ama kural yine de bağlamı göremez. Asıl çözüm, kuralları bir maliyet modeliyle **birlikte** değerlendirmek: Ders 19.6.

**3** – `0x00000000ffffffff`: 64 bitlik öğe, 32 ardışık bir: geçerli. `0x5555555555555555`: 2 bitlik öğe `01`, tek bir bir: geçerli. `0x0f0f0f0f0f0f0f0f`: 8 bitlik öğe `00001111`: geçerli. `0x123`: hiçbir öğe boyunda tekrarlanmıyor (64 bitlik öğe olarak `100100011` ardışık değil): geçersiz; `movz` ile yazmaca konup `and` ile kullanılmalı.

**4** – `-7 / 2 = -3` (C'de sıfıra doğru yuvarlama), ama `-7 >> 1 = -4` (aritmetik kaydırma eksi sonsuza doğru yuvarlıyor). Doğru dizi negatif sayılara `2^k - 1` ekliyor: `(x + ((x >> 63) >>> (64 - k))) >> k` (`>>` aritmetik, `>>>` mantıksal kaydırma). AArch64'te Clang bunu `add` + `cmp` + `csel` + `asr` ya da `asr` + `add ..., lsr #` + `asr` olarak üretiyor (Ders 16.11).

</details>

---

## Kaynaklar

- Alfred V. Aho, Mahadevan Ganapathi ve Steven W. K. Tjiang, "Code Generation Using Tree Matching and Dynamic Programming", *ACM TOPLAS* 11(4), 1989.
- Christopher W. Fraser, David R. Hanson ve Todd A. Proebsting, "Engineering a Simple, Efficient Code-Generator Generator", *ACM LOPLAS* 1(3), 1992.
- Nuno P. Lopes, David Menendez, Santosh Nagarakatte ve John Regehr, "Provably Correct Peephole Optimizations with Alive", *PLDI* 2015.
- Henry S. Warren, *Hacker's Delight*, 2. baskı, 2013, Bölüm 2 ve 10.
- Arm Ltd., *Arm Architecture Reference Manual for A-profile Architecture*, "Logical (immediate)" ve "DecodeBitMasks".
- GCC Internals, "Match and Simplify" (`match.pd` ve `genmatch`).

**Sıradaki ders:** E-graph veri yapısı. Bir ifadenin bütün eşdeğer hallerini tek bir yapıda tutmak: denklik sınıfları, hash-consing ve Faz 8'deki union-find; kongrüans kapanışı.

---

## Ek: secici'nin tam kaynağı

<details>
<summary>secici.c</summary>

```c
/* secici.c: kural tabanli sadelestirme + agac ortme ile AArch64 komut secimi (Ders 19.4).
   kullanim: secici kurallar.txt 'ifade' [-kuralsiz] [-saf]
   ifade x, y, z degiskenleri (64 bit isaretsiz) uzerinde C sozdizimiyle: + - * / % & | ^ ~ << >>
   cikti: f.s (AArch64, macOS) ve ref.c (ayni ifadenin C hali) */
#include <ctype.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ---- dugumler: hash-consing'li ifade agaclari ---- */
enum { DEG, SAB, TOPLA, CIKAR, CARP, BOL, MOD, VE, VEYA, XOR, SOLA, SAGA, DEGIL, EKSI, CAGRI };
static const char *op_ad[] = {"", "", "+", "-", "*", "/", "%", "&", "|", "^", "<<", ">>", "~", "-", ""};
typedef struct { int op, a, b; uint64_t d; char ad[8]; } Dugum;   /* d: sabit; ad: degisken ya da fonksiyon */
static Dugum N[1 << 16];
static int nd;
static int dugum(int op, int a, int b, uint64_t d, const char *ad) {
    for (int i = 0; i < nd; i++)
        if (N[i].op == op && N[i].a == a && N[i].b == b && N[i].d == d && !strcmp(N[i].ad, ad ? ad : "")) return i;
    N[nd] = (Dugum){op, a, b, d, ""};
    if (ad) snprintf(N[nd].ad, sizeof N[nd].ad, "%s", ad);
    return nd++;
}
static int sabit(uint64_t d) { return dugum(SAB, -1, -1, d, NULL); }
static int ikili_mi(int op) { return op >= TOPLA && op <= SAGA; }

/* sabit katlama: iki cocugu da sabitse hesapla */
static int kur(int op, int a, int b) {
    if (ikili_mi(op) && N[a].op == SAB && N[b].op == SAB) {
        uint64_t x = N[a].d, y = N[b].d;
        switch (op) {
        case TOPLA: return sabit(x + y);  case CIKAR: return sabit(x - y);  case CARP: return sabit(x * y);
        case BOL: if (y) return sabit(x / y); break;  case MOD: if (y) return sabit(x % y); break;
        case VE: return sabit(x & y);  case VEYA: return sabit(x | y);  case XOR: return sabit(x ^ y);
        case SOLA: if (y < 64) return sabit(x << y); break;  case SAGA: if (y < 64) return sabit(x >> y); break;
        }
    }
    if (op == DEGIL && N[a].op == SAB) return sabit(~N[a].d);
    if (op == EKSI && N[a].op == SAB) return sabit(-N[a].d);
    return dugum(op, a, b, 0, NULL);
}

/* ---- ayristirici: C oncelikleri ---- */
static const char *p;
static void bos(void) { while (isspace((unsigned char)*p)) p++; }
static int ifade(void);
static int birincil(void) {
    bos();
    if (*p == '(') { p++; int e = ifade(); bos(); p++; return e; }
    if (*p == '~') { p++; return kur(DEGIL, birincil(), -1); }
    if (*p == '-') { p++; return kur(EKSI, birincil(), -1); }
    if (isdigit((unsigned char)*p)) return sabit(strtoull(p, (char **)&p, 0));
    char ad[8]; int n = 0;
    while (isalnum((unsigned char)*p) && n < 7) ad[n++] = *p++;
    ad[n] = 0;
    bos();
    if (*p == '(') { p++; int a = ifade(); bos(); p++; return dugum(CAGRI, a, -1, 0, ad); }   /* log2(K) gibi */
    return dugum(DEG, -1, -1, 0, ad);
}
static int carpimsal(void) {
    int e = birincil();
    for (;;) { bos(); int op = *p == '*' ? CARP : *p == '/' ? BOL : *p == '%' ? MOD : -1; if (op < 0) return e; p++; e = kur(op, e, birincil()); }
}
static int toplamsal(void) {
    int e = carpimsal();
    for (;;) { bos(); int op = *p == '+' ? TOPLA : *p == '-' ? CIKAR : -1; if (op < 0) return e; p++; e = kur(op, e, carpimsal()); }
}
static int kaydirma(void) {
    int e = toplamsal();
    for (;;) { bos(); int op = !strncmp(p, "<<", 2) ? SOLA : !strncmp(p, ">>", 2) ? SAGA : -1; if (op < 0) return e; p += 2; e = kur(op, e, toplamsal()); }
}
static int ve(void) { int e = kaydirma(); for (;;) { bos(); if (*p != '&' || p[1] == '&') return e; p++; e = kur(VE, e, kaydirma()); } }
static int xor(void) { int e = ve(); for (;;) { bos(); if (*p != '^') return e; p++; e = kur(XOR, e, ve()); } }
static int ifade(void) { int e = xor(); for (;;) { bos(); if (*p != '|' || p[1] == '|') return e; p++; e = kur(VEYA, e, xor()); } }

static void yaz_c(int e, FILE *o) {
    Dugum *d = &N[e];
    if (d->op == DEG) fprintf(o, "%s", d->ad);
    else if (d->op == SAB) fprintf(o, "%lluull", (unsigned long long)d->d);
    else if (d->op == DEGIL || d->op == EKSI) { fprintf(o, "%s(", op_ad[d->op]); yaz_c(d->a, o); fprintf(o, ")"); }
    else if (d->op == CAGRI) { fprintf(o, "%s(", d->ad); yaz_c(d->a, o); fprintf(o, ")"); }
    else { fprintf(o, "("); yaz_c(d->a, o); fprintf(o, " %s ", op_ad[d->op]); yaz_c(d->b, o); fprintf(o, ")"); }
}

/* ---- kurallar: "sol -> sag" ya da "sol -> sag ? kosul"; A, B, C her seye, K, M yalniz sabitlere uyar ---- */
typedef struct { int sol, sag, kosul; char metin[96]; } Kural;
static Kural K[128];
static int nk;
static int ikame[128];
static int desen_mi(const char *ad) { return ad[0] >= 'A' && ad[0] <= 'Z' && !ad[1]; }
static int eslestir(int d, int e) {
    if (N[d].op == DEG && desen_mi(N[d].ad)) {
        int v = N[d].ad[0];
        if ((v == 'K' || v == 'M') && N[e].op != SAB) return 0;
        if (ikame[v]) return ikame[v] - 1 == e;
        ikame[v] = e + 1; return 1;
    }
    if (N[d].op != N[e].op || N[d].d != N[e].d || strcmp(N[d].ad, N[e].ad)) return 0;
    if (N[d].a >= 0 && !eslestir(N[d].a, N[e].a)) return 0;
    if (N[d].b >= 0 && !eslestir(N[d].b, N[e].b)) return 0;
    return 1;
}
static int yerlestir(int d) {
    if (N[d].op == DEG && desen_mi(N[d].ad)) return ikame[(int)N[d].ad[0]] - 1;
    if (N[d].op == DEG || N[d].op == SAB) return d;
    int a = yerlestir(N[d].a), b = N[d].b >= 0 ? yerlestir(N[d].b) : -1;
    if (N[d].op == CAGRI) {                               /* yerlesik fonksiyonlar sabitler uzerinde */
        uint64_t x = N[a].d;
        if (!strcmp(N[d].ad, "log2")) return sabit(63 - __builtin_clzll(x));
        if (!strcmp(N[d].ad, "us2")) return sabit(N[a].op == SAB && (x & (x - 1)) == 0 && x);   /* 2'nin kuvveti mi */
        if (!strcmp(N[d].ad, "us2a")) { uint64_t y = x - 1; return sabit(N[a].op == SAB && y && (y & (y - 1)) == 0); }  /* x = 2^k + 1 */
        if (!strcmp(N[d].ad, "us2e")) { uint64_t y = x + 1; return sabit(N[a].op == SAB && y && (y & (y - 1)) == 0); }  /* x = 2^k - 1 */
    }
    return kur(N[d].op, a, b);
}
static long uygulama[128];
static int sira(int e);
static int sadelestir(int e) {                            /* en icteki strateji, sabit noktaya kadar */
    if (N[e].op == DEG || N[e].op == SAB) return e;
    int a = sadelestir(N[e].a), b = N[e].b >= 0 ? sadelestir(N[e].b) : -1;
    e = sira(kur(N[e].op, a, b));
    for (int r = 0; r < nk; r++) {
        memset(ikame, 0, sizeof ikame);
        if (!eslestir(K[r].sol, e)) continue;
        if (K[r].kosul >= 0) { int k = yerlestir(K[r].kosul); if (N[k].op != SAB || !N[k].d) continue; }
        uygulama[r]++;
        return sadelestir(yerlestir(K[r].sag));
    }
    return e;
}

/* ---- komut secimi: dinamik programlama ile agac ortme ---- */
static int mantiksal_anlik(uint64_t v) {                  /* AArch64 bitmask immediate mi? */
    if (v == 0 || v == ~0ull) return 0;
    for (int boy = 2; boy <= 64; boy *= 2) {             /* oge boyu: 2..64, desen her ogede ayni olmali */
        uint64_t m = boy == 64 ? ~0ull : (1ull << boy) - 1, o = v & m;
        int tekrar = 1;
        for (int i = boy; i < 64; i += boy) if (((v >> i) & m) != o) { tekrar = 0; break; }
        if (!tekrar) continue;
        for (int r = 0; r < boy; r++) {                  /* oge, donusturulmus ardisik birler olmali */
            uint64_t d = r ? ((o >> r) | (o << (boy - r))) & m : o;
            if (d && (d & (d + 1)) == 0) return 1;
        }
    }
    return 0;
}
static int ss[1 << 16];                                    /* secilen ortu */
static int maliyet[1 << 16];
enum { R_DEG, R_SAB, R_ADD, R_ADDI, R_ADDS, R_SUB, R_SUBI, R_SUBS, R_MUL, R_MADD, R_MSUB, R_AND, R_ANDI, R_ORR, R_ORRI,
       R_EOR, R_EORI, R_BIC, R_ORN, R_EON, R_MVN, R_NEG, R_LSLI, R_LSRI, R_LSL, R_LSR, R_UDIV, R_UREM, R_SAY };
static int saf_kip;                                        /* -saf: her islem tek bir temel komutla */
static int sabit_maliyet(uint64_t v) { int n = 0; for (int i = 0; i < 4; i++) n += (v >> 16 * i & 0xFFFF) != 0; return n ? n : 1; }
static int sec(int e);
static int kaydir_anlik(int e) { return N[e].op == SAB && N[e].d < 64; }
static int ortu_dene(int e, int r, int *en, int *eni) {
    Dugum *d = &N[e]; int c = -1;
    int A = d->a, B = d->b;
    switch (r) {
    case R_ADD: if (d->op == TOPLA) c = 1 + sec(A) + sec(B); break;
    case R_ADDI: if (d->op == TOPLA && N[B].op == SAB && N[B].d < 4096) c = 1 + sec(A); break;
    case R_ADDS: if (d->op == TOPLA && N[B].op == SOLA && kaydir_anlik(N[B].b)) c = 1 + sec(A) + sec(N[B].a); break;
    case R_SUB: if (d->op == CIKAR) c = 1 + sec(A) + sec(B); break;
    case R_SUBI: if (d->op == CIKAR && N[B].op == SAB && N[B].d < 4096) c = 1 + sec(A); break;
    case R_SUBS: if (d->op == CIKAR && N[B].op == SOLA && kaydir_anlik(N[B].b)) c = 1 + sec(A) + sec(N[B].a); break;
    case R_MUL: if (d->op == CARP) c = 3 + sec(A) + sec(B); break;
    case R_MADD: if (d->op == TOPLA && N[B].op == CARP) c = 3 + sec(A) + sec(N[B].a) + sec(N[B].b); break;
    case R_MSUB: if (d->op == CIKAR && N[B].op == CARP) c = 3 + sec(A) + sec(N[B].a) + sec(N[B].b); break;
    case R_AND: if (d->op == VE) c = 1 + sec(A) + sec(B); break;
    case R_ANDI: if (d->op == VE && N[B].op == SAB && mantiksal_anlik(N[B].d)) c = 1 + sec(A); break;
    case R_ORR: if (d->op == VEYA) c = 1 + sec(A) + sec(B); break;
    case R_ORRI: if (d->op == VEYA && N[B].op == SAB && mantiksal_anlik(N[B].d)) c = 1 + sec(A); break;
    case R_EOR: if (d->op == XOR) c = 1 + sec(A) + sec(B); break;
    case R_EORI: if (d->op == XOR && N[B].op == SAB && mantiksal_anlik(N[B].d)) c = 1 + sec(A); break;
    case R_BIC: if (d->op == VE && N[B].op == DEGIL) c = 1 + sec(A) + sec(N[B].a); break;
    case R_ORN: if (d->op == VEYA && N[B].op == DEGIL) c = 1 + sec(A) + sec(N[B].a); break;
    case R_EON: if (d->op == XOR && N[B].op == DEGIL) c = 1 + sec(A) + sec(N[B].a); break;
    case R_MVN: if (d->op == DEGIL) c = 1 + sec(A); break;
    case R_NEG: if (d->op == EKSI) c = 1 + sec(A); break;
    case R_LSLI: if (d->op == SOLA && kaydir_anlik(B)) c = 1 + sec(A); break;
    case R_LSRI: if (d->op == SAGA && kaydir_anlik(B)) c = 1 + sec(A); break;
    case R_LSL: if (d->op == SOLA) c = 1 + sec(A) + sec(B); break;
    case R_LSR: if (d->op == SAGA) c = 1 + sec(A) + sec(B); break;
    case R_UDIV: if (d->op == BOL) c = 10 + sec(A) + sec(B); break;
    case R_UREM: if (d->op == MOD) c = 13 + sec(A) + sec(B); break;
    }
    if (saf_kip && (r == R_ADDS || r == R_SUBS || r == R_MADD || r == R_MSUB || r == R_BIC || r == R_ORN || r == R_EON)) c = -1;
    if (c >= 0 && c < *en) { *en = c; *eni = r; }
    return c;
}
static int sec(int e) {                                    /* e'yi bir yazmaca koymanin en dusuk maliyeti */
    if (maliyet[e]) return maliyet[e] - 1;
    int en = 1 << 29, eni = -1;
    if (N[e].op == DEG) { en = 0; eni = R_DEG; }
    else if (N[e].op == SAB) { en = sabit_maliyet(N[e].d); eni = R_SAB; }
    else for (int r = R_ADD; r < R_SAY; r++) ortu_dene(e, r, &en, &eni);
    ss[e] = eni; maliyet[e] = en + 1;
    return en;
}

/* ---- kod uretimi: secilen ortuleri sonradan-sirali gez; yazmaclar yigin duzeninde ---- */
static FILE *cikti;
static int sonraki_yazmac = 9, komut_sayisi;
static void komut(const char *bicim, ...) __attribute__((format(printf, 1, 2)));
#include <stdarg.h>
static void komut(const char *bicim, ...) {
    va_list ap; va_start(ap, bicim);
    fprintf(cikti, "    "); vfprintf(cikti, bicim, ap); fprintf(cikti, "\n");
    va_end(ap); komut_sayisi++;
}
static int yazmac(void) { if (sonraki_yazmac > 17) { fprintf(stderr, "yazmac bitti\n"); exit(1); } return sonraki_yazmac++; }
static int kok;                                            /* kokun sonucu dogrudan x0'a */
static int hedef(int e, int taban) { if (e == kok) return 0; sonraki_yazmac = taban; return yazmac(); }
static int uret(int e) {                                   /* sonucun bulundugu yazmac numarasi */
    Dugum *d = &N[e];
    int A = d->a, B = d->b, r = ss[e], taban = sonraki_yazmac;   /* cocuklarin gecici yazmaclari geri alinir */
    if (r == R_DEG) return d->ad[0] - 'x';                /* x, y, z -> x0, x1, x2 */
    if (r == R_SAB) {
        int h = hedef(e, taban); uint64_t v = d->d; int ilk = 1;
        for (int i = 0; i < 4; i++) {
            unsigned parca = v >> 16 * i & 0xFFFF;
            if (!parca && !(ilk && i == 3)) continue;
            komut(ilk ? "movz x%d, #%u, lsl #%d" : "movk x%d, #%u, lsl #%d", h, parca, 16 * i); ilk = 0;
        }
        return h;
    }
    int h, a, b, c;
    switch (r) {
#define IKI(ad) a = uret(A); b = uret(B); h = hedef(e, taban); komut(ad " x%d, x%d, x%d", h, a, b); break
    case R_ADD: IKI("add"); case R_SUB: IKI("sub"); case R_MUL: IKI("mul"); case R_AND: IKI("and");
    case R_ORR: IKI("orr"); case R_EOR: IKI("eor"); case R_LSL: IKI("lsl"); case R_LSR: IKI("lsr"); case R_UDIV: IKI("udiv");
#define ANLIK(ad) a = uret(A); h = hedef(e, taban); komut(ad " x%d, x%d, #%llu", h, a, (unsigned long long)N[B].d); break
    case R_ADDI: ANLIK("add"); case R_SUBI: ANLIK("sub"); case R_ANDI: ANLIK("and"); case R_ORRI: ANLIK("orr");
    case R_EORI: ANLIK("eor"); case R_LSLI: ANLIK("lsl"); case R_LSRI: ANLIK("lsr");
    case R_ADDS: a = uret(A); b = uret(N[B].a); h = hedef(e, taban); komut("add x%d, x%d, x%d, lsl #%llu", h, a, b, (unsigned long long)N[N[B].b].d); break;
    case R_SUBS: a = uret(A); b = uret(N[B].a); h = hedef(e, taban); komut("sub x%d, x%d, x%d, lsl #%llu", h, a, b, (unsigned long long)N[N[B].b].d); break;
    case R_MADD: a = uret(A); b = uret(N[B].a); c = uret(N[B].b); h = hedef(e, taban); komut("madd x%d, x%d, x%d, x%d", h, b, c, a); break;
    case R_MSUB: a = uret(A); b = uret(N[B].a); c = uret(N[B].b); h = hedef(e, taban); komut("msub x%d, x%d, x%d, x%d", h, b, c, a); break;
    case R_BIC: a = uret(A); b = uret(N[B].a); h = hedef(e, taban); komut("bic x%d, x%d, x%d", h, a, b); break;
    case R_ORN: a = uret(A); b = uret(N[B].a); h = hedef(e, taban); komut("orn x%d, x%d, x%d", h, a, b); break;
    case R_EON: a = uret(A); b = uret(N[B].a); h = hedef(e, taban); komut("eon x%d, x%d, x%d", h, a, b); break;
    case R_MVN: a = uret(A); h = hedef(e, taban); komut("mvn x%d, x%d", h, a); break;
    case R_NEG: a = uret(A); h = hedef(e, taban); komut("neg x%d, x%d", h, a); break;
    case R_UREM: a = uret(A); b = uret(B); c = yazmac(); h = hedef(e, taban);   /* bolum ayri yazmacta: a ezilmesin */
        komut("udiv x%d, x%d, x%d", c, a, b); komut("msub x%d, x%d, x%d, x%d", h, c, b, a); break;
    default: fprintf(stderr, "ortu yok\n"); exit(1);
    }
    return h;
}

/* degismeli islemlerde sabiti ve ozel alt agaclari saga koy: kurallar ve ortuler tek yonde yazilabilsin */
static int sira(int e) {
    if (N[e].op == DEG || N[e].op == SAB) return e;
    int a = sira(N[e].a), b = N[e].b >= 0 ? sira(N[e].b) : -1;
    int op = N[e].op;
    if ((op == TOPLA || op == CARP || op == VE || op == VEYA || op == XOR) && b >= 0) {
        int sa = N[a].op == SAB ? 3 : N[a].op == DEGIL || N[a].op == CARP || N[a].op == SOLA ? 2 : N[a].op == DEG ? 0 : 1;
        int sb = N[b].op == SAB ? 3 : N[b].op == DEGIL || N[b].op == CARP || N[b].op == SOLA ? 2 : N[b].op == DEG ? 0 : 1;
        if (sa > sb || (sa == sb && sa == 0 && strcmp(N[a].ad, N[b].ad) > 0)) { int t = a; a = b; b = t; }
    }
    return kur(op, a, b);
}

int main(int argc, char **argv) {
    if (argc < 3) { fprintf(stderr, "kullanim: secici kurallar.txt 'ifade' [-kuralsiz] [-saf]\n"); return 2; }
    int kuralsiz = 0;
    for (int i = 3; i < argc; i++) { if (!strcmp(argv[i], "-kuralsiz")) kuralsiz = 1; if (!strcmp(argv[i], "-saf")) saf_kip = 1; }
    FILE *f = fopen(argv[1], "r");
    if (!f) { perror(argv[1]); return 1; }
    char satir[256];
    while (fgets(satir, sizeof satir, f)) {
        char *ok = strstr(satir, "->");
        if (satir[0] == '#' || !ok) continue;
        satir[strcspn(satir, "\n")] = 0;
        snprintf(K[nk].metin, sizeof K[nk].metin, "%s", satir);
        char *soru = strchr(ok, '?');
        *ok = 0; if (soru) *soru = 0;
        p = satir; K[nk].sol = sira(ifade());
        p = ok + 2; K[nk].sag = ifade();
        K[nk].kosul = -1;
        if (soru) { p = soru + 1; K[nk].kosul = ifade(); }
        nk++;
    }
    p = argv[2];
    int e0 = ifade(), e = sira(e0);
    if (!kuralsiz) e = sira(sadelestir(e));
    FILE *rc = fopen("ref.c", "w");
    fprintf(rc, "#include <stdint.h>\nuint64_t ref(uint64_t x, uint64_t y, uint64_t z) { (void)x; (void)y; (void)z; return ");
    yaz_c(e0, rc); fprintf(rc, "; }\n"); fclose(rc);
    printf("girdi:  "); yaz_c(e0, stdout); printf("\n");
    printf("sonra:  "); yaz_c(e, stdout); printf("\n");
    for (int r = 0; r < nk; r++) if (uygulama[r]) printf("  kural: %s\n", K[r].metin);
    int m = sec(e);
    cikti = fopen("f.s", "w");
    fprintf(cikti, "    .text\n    .globl _f\n    .p2align 2\n_f:\n");
    kok = e;
    int h = uret(e);
    if (h != 0) komut("mov x0, x%d", h);                   /* yalniz ifade bir degiskense */
    fprintf(cikti, "    ret\n"); fclose(cikti);
    printf("maliyet %d, %d komut (ret haric):\n", m, komut_sayisi);
    f = fopen("f.s", "r");
    while (fgets(satir, sizeof satir, f)) if (satir[0] == ' ' && satir[4] != '.' && strncmp(satir + 4, "ret", 3)) printf("%s", satir);
    fclose(f);
    return 0;
}
```

</details>

