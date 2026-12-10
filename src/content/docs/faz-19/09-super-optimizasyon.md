---
title: "19.9 Süper optimizasyon"
description: "Bir fonksiyonu hesaplayan en kısa komut dizisini kaba kuvvetle aramak: Massalin'in 1987 fikri; 15 komutluk bir AArch64 alt kümesinde SSA biçimli programlar; adayları 16 test vektörüyle milyonlarca/saniye eleyip yalnızca sağ kalanları Z3 ile ispatlamak; gözlemsel tekrar budamasının arama uzayını 2–5 kat küçültmesi; |x|, işaret, x == 0, x == y, taşmasız ortalama, en sağdaki bit hileleri ve 2'nin kuvveti testi için en kısa programlar; x == y aramasında Z3'ün altı karşı örneği test kümesine eklemesi; 2'nin kuvveti testinin 5 komutta 183 milyon aday arasından bulunması; Clang'ın bayrak ve csel kullanan çıktılarıyla karşılaştırma; aramanın üstel sınırı, GNU superopt, STOKE ve Souper."
---

Ders 19.4'teki kurallar bir insanın bildiği eşitliklerdi; Ders 19.6'daki e-graph o eşitliklerin bütün sonuçlarını keşfetti. İkisi de bilinen kuralların **ötesine** geçemiyor: `|x|`'in üç komutla hesaplanabildiğini kimse kural olarak yazmadıysa hiçbir motor onu bulamaz. **Süper optimizasyon** tam tersinden başlıyor: kural yok, yalnızca bir **belirtim** (fonksiyonun ne hesaplaması gerektiği) ve bir komut kümesi var. Önce bütün 1 komutluk programları dene, sonra bütün 2 komutluk programları, ... Belirtimi karşılayan ilk program, tanım gereği **en kısa** program.

Fikir Henry Massalin'in 1987 makalesinden ("Superoptimizer: A Look at the Smallest Program"). Massalin Motorola 68020 için bir işaret fonksiyonunu dört komutta buldu; o dizi taşıma bayrağının alışılmadık bir kullanımına dayanıyordu ve hiçbir derleyici yazarının aklına gelmemişti. "Süper" sıfatı buradan: derleyicinin "optimizasyonu" aslında yalnızca iyileştirme, süper optimizasyonun bulduğu ise gerçekten **en iyi** program (seçilen komut kümesi ve uzunluk ölçüsü içinde).

---

## 1. Arama uzayı

`super` aracının komut kümesi, AArch64'ün bayrak kullanmayan tamsayı komutlarından 15 tane:

```c
/* ---- komut kumesi ---- */
enum { ADD, SUB, AND, ORR, EOR, BIC, ORN, EON, NEG, MVN, LSL, LSR, ASR, ADDI, SUBI, NOP };
static const char *kad[] = {"add", "sub", "and", "orr", "eor", "bic", "orn", "eon", "neg", "mvn", "lsl", "lsr", "asr", "add", "sub"};
static const int kaydirma[] = {1, 56, 63};
#define NK (sizeof kaydirma / sizeof *kaydirma)
typedef struct { int op, a, b; } Komut;             /* b: ikinci yazmac ya da kaydirma/anlik indeksi */
static int degismeli(int op) { return op == ADD || op == AND || op == ORR || op == EOR; }
static u64 calistir(int op, u64 a, u64 b, int k) {
    switch (op) {
    case ADD: return a + b;  case SUB: return a - b;  case AND: return a & b;  case ORR: return a | b;
    case EOR: return a ^ b;  case BIC: return a & ~b;  case ORN: return a | ~b;  case EON: return a ^ ~b;
    case NEG: return -a;  case MVN: return ~a;
    case LSL: return a << kaydirma[k];  case LSR: return a >> kaydirma[k];  case ASR: return (u64)((i64)a >> kaydirma[k]);
    case ADDI: return a + 1;  case SUBI: return a - 1;
    }
    return 0;
}
```

Program **SSA biçiminde** (Ders 16.8): her komut yeni bir yazmaca yazıyor, kaynakları girdiler (`x0`, `x1`) ya da önceki komutların sonuçları; son komutun sonucu fonksiyonun çıktısı. *r* tane değer varken bir komut için seçenek sayısı kabaca 8*r*² (ikili işlemler) + 2*r* (tekli) + 9*r* (kaydırmalar ve ±1). Tek girdili bir fonksiyon için uzunluk *n*'deki program sayısı bu sayıların *r* = 1, 2, ..., *n* için çarpımı: dört komutta yaklaşık 10⁸, beş komutta 10¹⁰. Her ek komut uzayı birkaç yüz kat büyütüyor. Süper optimizasyonun bütün sanatı bu uzayı akıllıca gezmek.

## 2. İki aşamalı denetim

Her aday programı Z3'e sormak (Ders 19.8) çok pahalı: saniyede birkaç yüz sorgu, oysa yüz milyonlarca aday var. Massalin'in ikinci fikri, adayları önce **birkaç girdide** çalıştırıp belirtimle karşılaştırmak. Yanlış programların neredeyse hepsi ilk birkaç girdide yanlış sonuç veriyor; yalnızca bu elemeyi geçen az sayıdaki aday ispatlanıyor.

`super` 16 test vektörüyle başlıyor: 10 özel değer (0, 1, 2, 3, 0x80, 0xff, en büyük ve en küçük işaretli sayı, −1, −2) ve 6 rastgele değer. Arama, her yazmacın **16 testteki değerlerini** bir vektör olarak tutuyor; bir komut eklemek 16 işlem, bir adayı denetlemek bir `memcmp`. Saniyede on milyonlarca aday.

```c
/* ---- arama: yazmaclarin her testteki degerleri vektor olarak ---- */
#define EN_COK_UZ 6
static u64 V[2 + EN_COK_UZ][EN_COK_TEST];
static Komut prog[EN_COK_UZ];
static int nyaz, uzunluk;
static long aday, test_gecen, z3_cagri;
static int budama = 1;                              /* BUDAMASIZ=1 ortam degiskeniyle kapatilir */
static int dogrula(int n);
static int ara(int d) {
    int r = nyaz;
    if (d == uzunluk) return 0;
    for (int op = ADD; op < NOP; op++) {
        int ikili = op <= EON, kay = op >= LSL && op <= ASR;
        int nb = ikili ? r : kay ? (int)NK : 1;
        for (int a = 0; a < r; a++)
            for (int b = ikili && degismeli(op) ? a : 0; b < nb; b++) {
                u64 *v = V[r];
                int t, ayni = 0;
                for (t = 0; t < ntest; t++) v[t] = calistir(op, V[a][t], ikili ? V[b][t] : 0, b);
                for (int s = 0; s < r && !ayni && budama; s++) if (!memcmp(V[s], v, ntest * sizeof *v)) ayni = 1;   /* gozlemsel tekrar */
                if (ayni) continue;
                aday++;
                prog[d] = (Komut){op, a, b};
                if (d == uzunluk - 1) {                  /* son komut: hedefle karsilastir */
                    if (memcmp(v, beklenen, ntest * sizeof *v)) continue;
                    test_gecen++;
                    if (dogrula(d + 1)) return 1;
                    for (t = 0; t < ntest; t++) v[t] = calistir(op, V[a][t], ikili ? V[b][t] : 0, b);   /* yeni test eklendi */
                    continue;
                }
                nyaz++;
                if (ara(d + 1)) return 1;
                nyaz--;
            }
    }
    return 0;
}
```

Testleri geçen aday Z3'e gidiyor. Program SMT-LIB'e komut komut çevriliyor ve belirtimin SMT hali ile eşitliğin değili soruluyor (Ders 19.8'in kalıbı). `unsat` ise program **ispatlanmış** demek; `sat` ise Z3'ün bulduğu girdi bir **karşı örnek**: test kümesine ekleniyor ve arama kaldığı yerden devam ediyor.

```c
/* ---- Z3 ile dogrulama ---- */
static const char *yad(int i) { static char b[4][8]; static int k; k = (k + 1) & 3; if (i == 0) return "x"; if (i == 1 && H->arite == 2) return "y"; snprintf(b[k], 8, "r%d", i); return b[k]; }
static int ilk_yaz;
static int dogrula(int n) {
    FILE *o = fopen("aday.smt2", "w");
    fprintf(o, "(declare-const x (_ BitVec 64))\n(declare-const y (_ BitVec 64))\n");
    for (int i = 0; i < n; i++) {
        Komut *k = &prog[i]; const char *a = yad(k->a);
        fprintf(o, "(define-fun %s () (_ BitVec 64) ", yad(ilk_yaz + i));
        switch (k->op) {
        case ADD: fprintf(o, "(bvadd %s %s)", a, yad(k->b)); break;  case SUB: fprintf(o, "(bvsub %s %s)", a, yad(k->b)); break;
        case AND: fprintf(o, "(bvand %s %s)", a, yad(k->b)); break;  case ORR: fprintf(o, "(bvor %s %s)", a, yad(k->b)); break;
        case EOR: fprintf(o, "(bvxor %s %s)", a, yad(k->b)); break;  case BIC: fprintf(o, "(bvand %s (bvnot %s))", a, yad(k->b)); break;
        case ORN: fprintf(o, "(bvor %s (bvnot %s))", a, yad(k->b)); break;  case EON: fprintf(o, "(bvxor %s (bvnot %s))", a, yad(k->b)); break;
        case NEG: fprintf(o, "(bvneg %s)", a); break;  case MVN: fprintf(o, "(bvnot %s)", a); break;
        case LSL: fprintf(o, "(bvshl %s (_ bv%d 64))", a, kaydirma[k->b]); break;
        case LSR: fprintf(o, "(bvlshr %s (_ bv%d 64))", a, kaydirma[k->b]); break;
        case ASR: fprintf(o, "(bvashr %s (_ bv%d 64))", a, kaydirma[k->b]); break;
        case ADDI: fprintf(o, "(bvadd %s (_ bv1 64))", a); break;  case SUBI: fprintf(o, "(bvsub %s (_ bv1 64))", a); break;
        }
        fprintf(o, ")\n");
    }
    fprintf(o, "(assert (not (= %s %s)))\n(check-sat)\n(get-value (x y))\n", yad(ilk_yaz + n - 1), smt_tanim(H));
    fclose(o);
    z3_cagri++;
    FILE *z = popen("z3 -T:30 aday.smt2", "r");
    char s[256]; int sonuc = -1;
    if (fgets(s, sizeof s, z)) sonuc = !strncmp(s, "unsat", 5) ? 1 : !strncmp(s, "sat", 3) ? 0 : -1;
    u64 x = 0, y = 0;
    while (fgets(s, sizeof s, z)) {
        char *q = strstr(s, "#x");
        if (q && strstr(s, "(x ")) x = strtoull(q + 2, 0, 16);
        if (q && strstr(s, "(y ")) y = strtoull(q + 2, 0, 16);
    }
    pclose(z);
    if (sonuc == 0 && ntest < EN_COK_TEST) {             /* karsi ornek: test kumesine ekle */
        test_ekle(x, y);
        V[0][ntest - 1] = x; V[1][ntest - 1] = y;
        for (int i = 0; i < n; i++) {                    /* kalan yazmaclarin yeni testteki degerleri */
            Komut *k = &prog[i];
            V[ilk_yaz + i][ntest - 1] = calistir(k->op, V[k->a][ntest - 1], k->op <= EON ? V[k->b][ntest - 1] : 0, k->b);
        }
        for (int i = ilk_yaz + n; i < 2 + EN_COK_UZ; i++) V[i][ntest - 1] = 0;
        if (H->arite == 2) printf("    aday Z3'te yanlis: karsi ornek x = 0x%llx, y = 0x%llx; test kumesine eklendi (%d test)\n", (unsigned long long)x, (unsigned long long)y, ntest);
        else printf("    aday Z3'te yanlis: karsi ornek x = 0x%llx; test kumesine eklendi (%d test)\n", (unsigned long long)x, ntest);
    }
    return sonuc == 1;
}
static void yazdir(int n) {
```

Bu döngü, Ders 19.11'de **karşı örnek güdümlü sentez** (CEGIS) olarak genelleşecek: test kümesi küçük başlıyor ve yalnızca gerektiğinde, doğrulayıcının bulduğu girdilerle büyüyor.

## 3. Budama

Aynı değeri hesaplayan iki program aynı sonucu verir; birini aramak yeter. `super`'in iki budaması var.

**Değişmeli işlemler:** `add x, a, b` ile `add x, b, a` aynı; değişmeli işlemlerde ikinci kaynak birincisinden küçük olamıyor.

**Gözlemsel tekrar:** yeni komutun 16 testteki değer vektörü, var olan bir yazmacınkiyle **aynıysa** komut atlanıyor. `and x9, x0, x0` (`= x0`), `sub x9, x0, x0` (`= 0`, ama `eor x0, x0` ile aynı) gibi komutlar böylece eleniyor. Bu budama **güvenli değil**: 16 testte aynı olup başka bir girdide farklı olan iki değer de birleştiriliyor ve doğru bir program kaçırılabilir. Pratikte test vektörleri sınır durumlarını içerdiği için bu çok nadir ve aramanın sonunda bulunan her program yine de Z3 ile ispatlanıyor: budama yalnızca **en kısa** olma iddiasını zayıflatabilir, doğruluğu değil. Ders 19.10'da aynı fikir program sentezinin temel aracı olacak.

| hedef | uzunluk | budamasız aday | budamalı aday | oran |
| --- | --- | --- | --- | --- |
| `mutlak` | 3 | 98 528 | 51 987 | 1,9 |
| `isaret` | 4 | 7 511 555 | 1 598 613 | 4,7 |
| `ort_asagi` | 4 | 29 785 651 | 14 202 485 | 2,1 |

(Sayılar 1'den hedef uzunluğa kadar bütün uzunlukların toplamı; budamasız ve budamalı aramalar aynı programları buldu.)

## 4. Sonuçlar

```text
$ ./super mutlak
mutlak: isaretli |x|
  uzunluk 1: 19 aday, toplam 0 test gecen, 0 Z3 cagrisi
  uzunluk 2: 841 aday, toplam 0 test gecen, 0 Z3 cagrisi
  uzunluk 3: 51127 aday, toplam 1 test gecen, 1 Z3 cagrisi
  EN KISA PROGRAM (3 komut), Z3 ile ispatlandi, 0.05 s:
    asr x9, x0, #63
    add x10, x0, x9
    eor x0, x9, x10
```

Faz 5'in dalsız mutlak değeri: `t = x >> 63` (negatifse −1, değilse 0), `(x + t) ^ t`. 52 bin aday, testleri geçen **tek** aday, tek bir Z3 çağrısı. Bütün hedefler:

| hedef | belirtim | komut | aday | süre | bulunan program |
| --- | --- | --- | --- | --- | --- |
| `sagdaki_bir` | en sağdaki 1 biti | 2 | 233 | 0,01 s | `neg`, `and` |
| `sondaki_birler` | sondaki 1'leri sil | 2 | 771 | 0,01 s | `add #1`, `and` |
| `sagdaki_sifir` | en sağdaki 0'ın yerinde 1 | 2 | 778 | 0,01 s | `add #1`, `bic` |
| `bayt_isaret` | alt baytın işaret genişletmesi | 2 | 411 | 0,01 s | `lsl #56`, `asr #56` |
| `mutlak` | \|x\| | 3 | 51 987 | 0,05 s | `asr #63`, `add`, `eor` |
| `sifir_mi` | x == 0 | 3 | 60 692 | 0,02 s | `sub #1`, `bic`, `lsr #63` |
| `isaret` | −1, 0, 1 | 4 | 1 598 613 | 0,09 s | `neg`, `lsr #63`, `asr #63`, `orr` |
| `es_mi` | x == y | 4 | 10 662 183 | 0,57 s | `sub`, `sub #1`, `bic`, `lsr #63` |
| `ort_asagi` | ⌊(x + y) / 2⌋ | 4 | 14 202 485 | 0,57 s | `and`, `eor`, `lsr #1`, `add` |
| `ort_yukari` | ⌈(x + y) / 2⌉ | 4 | 16 283 335 | 0,67 s | `orr`, `eor`, `lsr #1`, `sub` |
| `ikinin_kuvveti_mi` | x 2'nin kuvveti mi | 5 | 190 501 684 | 9,99 s | `neg`, `and`, `add`, `bic`, `lsr #63` |

Hepsi Faz 5'ten tanıdık; fark, bu kez **en kısa** oldukları ispatlı (komut kümesi içinde, gözlemsel tekrar budamasının küçük çekincesiyle). `sifir_mi`'nin `(~x & (x − 1)) >> 63` biçimi ilginç: `x − 1`'in en üst biti ancak `x = 0` ya da `x` > 2⁶³ ise 1; `~x` ile maskelemek ikinci durumu eliyor. Belki en güzeli son satır:

```text
$ ./super ikinin_kuvveti_mi 5
ikinin_kuvveti_mi: x 2'nin kuvveti mi
  uzunluk 1: 19 aday, toplam 0 test gecen, 0 Z3 cagrisi
  uzunluk 2: 841 aday, toplam 0 test gecen, 0 Z3 cagrisi
  uzunluk 3: 62671 aday, toplam 0 test gecen, 0 Z3 cagrisi
  uzunluk 4: 7308266 aday, toplam 0 test gecen, 0 Z3 cagrisi
    aday Z3'te yanlis: karsi ornek x = 0x8200000000000000; test kumesine eklendi (17 test)
  uzunluk 5: 183129887 aday, toplam 2 test gecen, 2 Z3 cagrisi
  EN KISA PROGRAM (5 komut), Z3 ile ispatlandi, 9.99 s:
    neg x9, x0
    and x10, x0, x9
    add x11, x9, x10
    bic x12, x9, x11
    lsr x0, x12, #63
```

`x & −x` en sağdaki biti ayırıyor (`b`); `−x + b`, `x` 2'nin kuvvetiyse (yani `b = x`) 0, değilse `x`'in üst bitlerinden türeyen bir sayı; `−x & ~(−x + b)`'nin en üst biti ancak birinci durumda (ve `x ≠ 0`) 1. Bu programı Faz 5'te yazmamıştık; kimse kural olarak bilmiyordu. 4 komutta bir program olmadığı da **ispatlandı**: 7,3 milyon 4 komutluk adayın hiçbiri testleri geçmedi. Beş komutta 183 milyon aday 10 saniyede tarandı; testleri geçen ilk aday `0x8200000000000000` girdisinde yanlış çıktı (üst iki bit 1 olan sayılar özel test kümesinde yoktu), ikincisi ispatlandı.

**Karşı örnek döngüsü** en açık `es_mi`'de:

```text
$ ./super es_mi
es_mi: x == y ? 1 : 0
    aday Z3'te yanlis: karsi ornek x = 0x0, y = 0x0; test kumesine eklendi (17 test)
  uzunluk 1: 50 aday, toplam 1 test gecen, 1 Z3 cagrisi
  uzunluk 2: 4298 aday, toplam 1 test gecen, 1 Z3 cagrisi
    aday Z3'te yanlis: karsi ornek x = 0xffffffffffffffff, y = 0x0; test kumesine eklendi (18 test)
  uzunluk 3: 551895 aday, toplam 2 test gecen, 2 Z3 cagrisi
    aday Z3'te yanlis: karsi ornek x = 0x180000000003, y = 0x180000000003; test kumesine eklendi (19 test)
    aday Z3'te yanlis: karsi ornek x = 0x200000000000000, y = 0x200000000000000; test kumesine eklendi (20 test)
    aday Z3'te yanlis: karsi ornek x = 0x4000000000000000, y = 0xc000000000000000; test kumesine eklendi (21 test)
    aday Z3'te yanlis: karsi ornek x = 0x30209d1403c48000, y = 0x30209d1403c47fff; test kumesine eklendi (22 test)
  uzunluk 4: 10105940 aday, toplam 7 test gecen, 7 Z3 cagrisi
  EN KISA PROGRAM (4 komut), Z3 ile ispatlandi, 0.58 s:
    sub x9, x0, x1
    sub x10, x9, #1
    bic x11, x10, x9
    lsr x0, x11, #63
```

16 rastgele test `x == y` için çok zayıf: rastgele iki 64 bitlik sayının eşit olma ihtimali sıfır, dolayısıyla "her zaman 0 döndüren" bir program bütün testleri geçiyor. Z3 her seferinde zayıf noktayı buldu: önce `x = y = 0`, sonra birbirine eşit ya da tek bir bitte, bir birimde farklı sayı çiftleri. Altı karşı örnekten sonra kalan tek aday `sifir_mi(x − y)` oldu: doğru ve en kısa. Test kümesi kendiliğinden, **belirtimin zor yerlerine** doğru büyüdü.

## 5. Derleyiciyle karşılaştırma

Aynı fonksiyonlar C'de, `cc -O2`:

```text
_isaret:                         _sifir_mi:              _ikinin_kuvveti_mi:
	cmp	x0, #0                   	cmp	x0, #0          	sub	x8, x0, #1
	cset	w8, ne               	cset	w0, eq          	tst	x0, x8
	orr	x0, x8, x0, asr #63      	                        	cset	w8, eq
_mutlak:                         _ort_asagi:             	cmp	x0, #0
	cmp	x0, #0                   	eor	x8, x1, x0      	csel	x0, xzr, x8, eq
	cneg	x0, x0, mi           	and	x9, x1, x0
	                             	add	x0, x9, x8, lsr #1
```

Clang çoğu yerde **daha kısa**, çünkü komut kümesi daha zengin: koşul bayrakları (`cmp`, `tst`), koşullu seçme ve olumsuzlama (`cset`, `cneg`, `csel`) ve kaydırılmış ikinci kaynak (`orr ..., asr #63`, `add ..., lsr #1`). `super`'in komut kümesinde bunların hiçbiri yok. Süper optimizasyonun bulduğu program, **verilen komut kümesi içinde** en kısa; komut kümesini genişletmek arama uzayını büyütüyor ama daha kısa programlar mümkün oluyor. Alıştırma 1 tam bunu yapıyor. Öte yandan `ikinin_kuvveti_mi`'de Clang'ın 5 komutu (bayraklarla) ile bizim 5 komutumuz (bayraksız) aynı uzunlukta; ve `x && !(x & (x - 1))` yerine `__builtin_popcountll(x) == 1` yazınca Clang 4 komut üretiyor (`sub`, `eor`, `cmp`, `cset hi`): derleyici de kaynak kodun **biçimine** bağımlı, süper optimizasyoncu ise yalnızca **anlamına** bakıyor.

## 6. Sınır ve ötesi

Arama süresi her komutta yüzlerce kat artıyor: 4 komut saniyenin altında, 5 komut 10 saniye, 6 komut saatler, 7 komut yıllar. Kaba kuvvet süper optimizasyon bu yüzden yalnızca **kısa** diziler için: bir derleyicinin gözetleme deliği kuralları (Ders 16.11) için ideal, bütün bir fonksiyon için imkânsız. Bu sınırı aşan çalışmalar üç yön izledi:

- **GNU superopt** (Granlund ve Kenner, PLDI 1992): Massalin'in yöntemini GCC'nin hedefleri için uyguladı; bulduğu diziler (özellikle bayrak hileleri) GCC'nin makine tanımlarına eklendi. Aynı makale sabite bölmenin sihirli sayılarını da sistematik hale getirdi (Ders 19.20).
- **STOKE** (Schkufza, Sharma ve Aiken, ASPLOS 2013): kaba kuvvet yerine **stokastik** arama: Markov zinciri Monte Carlo ile programı rastgele değiştirip (komut ekle, sil, değiştir, yer değiştir) bir maliyet fonksiyonunu (testlerdeki hata + tahmini süre) azaltan değişiklikleri tercih ediyor. Uzun x86-64 dizilerinde `gcc -O3`'ü ve elle yazılmış kodu geçen sonuçlar buldu; doğruluğu yine bir doğrulayıcıyla ispatlıyor.
- **Souper** (Sasnauskas ve diğ., 2017): LLVM IR'den küçük parçalar çıkarıp her biri için daha ucuz bir eşdeğeri SMT ile **sentezliyor**. Bulduğu yüzlerce optimizasyon elle InstCombine kurallarına çevrildi: Ders 19.4'teki "eksik kural" sorununun otomatik avcısı.

Souper'ın yaklaşımı aramayı çözücüye devretmek: "şu kalıpta bir program var mı?" sorusunu doğrudan bir SMT sorgusu olarak sormak. Ders 19.10–19.11 bu yolu izliyor: program sentezi.

---

## Alıştırmalar

**1** – `super.c`'nin komut kümesine `orr x, a, b, asr #63` biçiminde kaydırılmış ikinci kaynaklı bir `ORR_ASR63` komutu ekle. `isaret` kaç komuta iner? Arama süresi nasıl değişir?

**2** – Gözlemsel tekrar budamasının doğru bir programı kaçırdığı bir durum kur. (İpucu: test vektörlerinin hepsinde aynı olan ama genelde farklı iki değer.)

**3** – `ort_asagi` için bulunan programla Clang'ınki aynı mı? Clang neden bir komut daha kısa?

**4** – Maliyet ölçüsü olarak komut sayısı yerine **gecikmeyi** kullansaydık (`mul` 3, diğerleri 1), aramayı nasıl değiştirmek gerekirdi?

<details>
<summary>Cevaplar</summary>

**1** – Clang'ın çıktısındaki `orr x0, x8, x0, asr #63` tam bu komut. Komut kümesinde `cset` olmadığı için 2 komuta inmez, ama `neg x9, x0` + `lsr x10, x9, #63` + `orr x0, x10, x0, asr #63`: 3 komut. Her yeni ikili komut, her uzunlukta seçenek sayısına *r*² ekliyor; arama süresi kabaca (eski seçenek sayısı + *r*²)^*n* / (eski)^*n* kat artıyor. Komut kümesi tasarımı, süper optimizasyonda arama uzayı tasarımı demek.

**2** – Test vektörlerinin hiçbirinde 32. bit 1 değilse, `x` ile `x & 0xFFFFFFFEFFFFFFFF` aynı vektöre sahip olur ve ikincisi budanır. Ama `x` yerine o değeri kullanan bir program (ör. belirtimin o biti zaten yok sayması durumunda) daha kısa olabilirdi. `super`'in özel değerleri (`0x7fff...`, `~0`, `~1`) bütün bitleri birden deneyerek bu riski azaltıyor ama sıfırlamıyor; tam güvenlik için budamayı kapatmak ya da budanan değerleri de Z3 ile karşılaştırmak gerekir.

**3** – Aynı fikir (`(x & y) + ((x ^ y) >> 1)`), ama Clang kaydırmayı `add x0, x9, x8, lsr #1` ile toplamanın **ikinci kaynağına** gömüyor; `super`'in komut kümesinde kaydırılmış kaynak yok. Ders 19.4'teki `ADDS` örtüsünün aynısı: komut seçici bu tür birleşik komutları biliyor, süper optimizasyoncunun da bilmesi için komut kümesine eklenmeli.

**4** – Yinelemeli derinleştirme "uzunluk" yerine "maliyet" üzerinden yapılmalı: önce maliyeti 1 olan programlar, sonra 2, ... (Ders 9'daki tek tip maliyetli arama, Dijkstra'nın programlar üzerindeki hali). Gecikme ölçüsünde ayrıca **kritik yol** önemli: bağımsız iki komut paralel çalışabildiği için toplam değil en uzun bağımlılık zinciri maliyet. Bu, maliyet hesabını program biter bitmez değil, her eklenen komutta güncellenen bir "en erken bitiş zamanı" olarak tutmayı gerektirir (Ders 19.15'teki zamanlama problemlerinin küçük bir hali).

</details>

---

## Kaynaklar

- Henry Massalin, "Superoptimizer: A Look at the Smallest Program", *ASPLOS* 1987.
- Torbjörn Granlund ve Richard Kenner, "Eliminating Branches Using a Superoptimizer and the GNU C Compiler", *PLDI* 1992.
- Sorav Bansal ve Alex Aiken, "Automatic Generation of Peephole Superoptimizers", *ASPLOS* 2006.
- Eric Schkufza, Rahul Sharma ve Alex Aiken, "Stochastic Superoptimization", *ASPLOS* 2013.
- Raimondas Sasnauskas, Yang Chen, Peter Collingbourne, Jeroen Ketema, Gratian Lup, Jubi Taneja ve John Regehr, "Souper: A Synthesizing Superoptimizer", arXiv:1711.04422, 2017.
- Henry S. Warren, *Hacker's Delight*, 2. baskı, 2013, Bölüm 2 ve 5.

**Sıradaki ders:** Program sentezi 1. Örneklerden program bulmak: gramer güdümlü numaralandırma, aşağıdan yukarı arama ve gözlemsel eşdeğerlikle budama.

---

## Ek: super'in tam kaynağı

<details>
<summary>super.c</summary>

```c
/* super.c: kucuk bir AArch64 alt kumesinde en kisa komut dizisini arar (Ders 19.9).
   kullanim: super hedef [en_cok_uzunluk]     hedefler: super liste
   Adaylar once test vektorleriyle elenir, gecenler Z3 ile ispatlanir; Z3 bir karsi ornek
   bulursa o girdi test kumesine eklenir ve arama surer. */
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

typedef uint64_t u64;
typedef int64_t i64;

/* ---- hedef fonksiyonlar: C anlami ve SMT-LIB anlami ---- */
typedef struct { const char *ad, *aciklama; int arite; u64 (*f)(u64, u64); const char *smt; } Hedef;
static u64 h_isaret(u64 x, u64 y) { (void)y; i64 s = (i64)x; return (u64)(s > 0 ? 1 : s < 0 ? -1 : 0); }
static u64 h_mutlak(u64 x, u64 y) { (void)y; i64 s = (i64)x; return (u64)(s < 0 ? -s : s); }
static u64 h_sifir_mi(u64 x, u64 y) { (void)y; return x == 0; }
static u64 h_sagdaki_bir(u64 x, u64 y) { (void)y; for (int i = 0; i < 64; i++) if (x >> i & 1) return 1ull << i; return 0; }
static u64 h_sagdaki_sifir(u64 x, u64 y) { (void)y; for (int i = 0; i < 64; i++) if (!(x >> i & 1)) return 1ull << i; return 0; }
static u64 h_sondaki_birler(u64 x, u64 y) { (void)y; int i = 0; while (i < 64 && (x >> i & 1)) i++; return i == 64 ? 0 : x & ~((1ull << i) - 1); }
static u64 h_ort_asagi(u64 x, u64 y) { return (u64)(((unsigned __int128)x + y) >> 1); }
static u64 h_ort_yukari(u64 x, u64 y) { return (u64)(((unsigned __int128)x + y + 1) >> 1); }
static u64 h_es_mi(u64 x, u64 y) { return x == y; }
static u64 h_bayt_isaret(u64 x, u64 y) { (void)y; return (u64)(i64)(int8_t)x; }
static u64 h_ikinin_kuvveti_mi(u64 x, u64 y) { (void)y; return x && !(x & (x - 1)); }
static Hedef hedefler[] = {
    {"isaret", "isaretli x'in isareti: -1, 0, 1", 1, h_isaret,
     "(ite (bvslt x (_ bv0 64)) (bvneg (_ bv1 64)) (ite (= x (_ bv0 64)) (_ bv0 64) (_ bv1 64)))"},
    {"mutlak", "isaretli |x|", 1, h_mutlak, "(ite (bvslt x (_ bv0 64)) (bvneg x) x)"},
    {"sifir_mi", "x == 0 ? 1 : 0", 1, h_sifir_mi, "(ite (= x (_ bv0 64)) (_ bv1 64) (_ bv0 64))"},
    {"sagdaki_bir", "en sagdaki 1 bitini yalniz birak", 1, h_sagdaki_bir, NULL},
    {"sagdaki_sifir", "en sagdaki 0 bitinin yerinde 1", 1, h_sagdaki_sifir, NULL},
    {"sondaki_birler", "sondaki 1'leri sifirla", 1, h_sondaki_birler, NULL},
    {"ort_asagi", "(x + y) / 2, tasmadan", 2, h_ort_asagi,
     "((_ extract 63 0) (bvlshr (bvadd ((_ zero_extend 1) x) ((_ zero_extend 1) y)) (_ bv1 65)))"},
    {"ort_yukari", "(x + y + 1) / 2, tasmadan", 2, h_ort_yukari,
     "((_ extract 63 0) (bvlshr (bvadd (bvadd ((_ zero_extend 1) x) ((_ zero_extend 1) y)) (_ bv1 65)) (_ bv1 65)))"},
    {"es_mi", "x == y ? 1 : 0", 2, h_es_mi, "(ite (= x y) (_ bv1 64) (_ bv0 64))"},
    {"bayt_isaret", "alt baytin isaret genisletmesi", 1, h_bayt_isaret, "((_ sign_extend 56) ((_ extract 7 0) x))"},
    {"ikinin_kuvveti_mi", "x 2'nin kuvveti mi", 1, h_ikinin_kuvveti_mi,
     "(ite (and (not (= x (_ bv0 64))) (= (bvand x (bvsub x (_ bv1 64))) (_ bv0 64))) (_ bv1 64) (_ bv0 64))"},
};
/* bit-ozyinelemeli tanimli hedeflerin SMT hali: Faz 5'in kapali bicimleri, karsilastirma icin */
static const char *smt_tanim(const Hedef *h) {
    if (h->smt) return h->smt;
    if (!strcmp(h->ad, "sagdaki_bir")) return "(bvand x (bvneg x))";
    if (!strcmp(h->ad, "sagdaki_sifir")) return "(bvand (bvnot x) (bvadd x (_ bv1 64)))";
    return "(bvand x (bvadd x (_ bv1 64)))";
}

/* ---- komut kumesi ---- */
enum { ADD, SUB, AND, ORR, EOR, BIC, ORN, EON, NEG, MVN, LSL, LSR, ASR, ADDI, SUBI, NOP };
static const char *kad[] = {"add", "sub", "and", "orr", "eor", "bic", "orn", "eon", "neg", "mvn", "lsl", "lsr", "asr", "add", "sub"};
static const int kaydirma[] = {1, 56, 63};
#define NK (sizeof kaydirma / sizeof *kaydirma)
typedef struct { int op, a, b; } Komut;             /* b: ikinci yazmac ya da kaydirma/anlik indeksi */
static int degismeli(int op) { return op == ADD || op == AND || op == ORR || op == EOR; }
static u64 calistir(int op, u64 a, u64 b, int k) {
    switch (op) {
    case ADD: return a + b;  case SUB: return a - b;  case AND: return a & b;  case ORR: return a | b;
    case EOR: return a ^ b;  case BIC: return a & ~b;  case ORN: return a | ~b;  case EON: return a ^ ~b;
    case NEG: return -a;  case MVN: return ~a;
    case LSL: return a << kaydirma[k];  case LSR: return a >> kaydirma[k];  case ASR: return (u64)((i64)a >> kaydirma[k]);
    case ADDI: return a + 1;  case SUBI: return a - 1;
    }
    return 0;
}

/* ---- test vektorleri ---- */
#define EN_COK_TEST 64
static u64 tx[EN_COK_TEST], ty[EN_COK_TEST], beklenen[EN_COK_TEST];
static int ntest;
static Hedef *H;
static void test_ekle(u64 x, u64 y) { tx[ntest] = x; ty[ntest] = y; beklenen[ntest] = H->f(x, y); ntest++; }

/* ---- arama: yazmaclarin her testteki degerleri vektor olarak ---- */
#define EN_COK_UZ 6
static u64 V[2 + EN_COK_UZ][EN_COK_TEST];
static Komut prog[EN_COK_UZ];
static int nyaz, uzunluk;
static long aday, test_gecen, z3_cagri;
static int budama = 1;                              /* BUDAMASIZ=1 ortam degiskeniyle kapatilir */
static int dogrula(int n);
static int ara(int d) {
    int r = nyaz;
    if (d == uzunluk) return 0;
    for (int op = ADD; op < NOP; op++) {
        int ikili = op <= EON, kay = op >= LSL && op <= ASR;
        int nb = ikili ? r : kay ? (int)NK : 1;
        for (int a = 0; a < r; a++)
            for (int b = ikili && degismeli(op) ? a : 0; b < nb; b++) {
                u64 *v = V[r];
                int t, ayni = 0;
                for (t = 0; t < ntest; t++) v[t] = calistir(op, V[a][t], ikili ? V[b][t] : 0, b);
                for (int s = 0; s < r && !ayni && budama; s++) if (!memcmp(V[s], v, ntest * sizeof *v)) ayni = 1;   /* gozlemsel tekrar */
                if (ayni) continue;
                aday++;
                prog[d] = (Komut){op, a, b};
                if (d == uzunluk - 1) {                  /* son komut: hedefle karsilastir */
                    if (memcmp(v, beklenen, ntest * sizeof *v)) continue;
                    test_gecen++;
                    if (dogrula(d + 1)) return 1;
                    for (t = 0; t < ntest; t++) v[t] = calistir(op, V[a][t], ikili ? V[b][t] : 0, b);   /* yeni test eklendi */
                    continue;
                }
                nyaz++;
                if (ara(d + 1)) return 1;
                nyaz--;
            }
    }
    return 0;
}

/* ---- Z3 ile dogrulama ---- */
static const char *yad(int i) { static char b[4][8]; static int k; k = (k + 1) & 3; if (i == 0) return "x"; if (i == 1 && H->arite == 2) return "y"; snprintf(b[k], 8, "r%d", i); return b[k]; }
static int ilk_yaz;
static int dogrula(int n) {
    FILE *o = fopen("aday.smt2", "w");
    fprintf(o, "(declare-const x (_ BitVec 64))\n(declare-const y (_ BitVec 64))\n");
    for (int i = 0; i < n; i++) {
        Komut *k = &prog[i]; const char *a = yad(k->a);
        fprintf(o, "(define-fun %s () (_ BitVec 64) ", yad(ilk_yaz + i));
        switch (k->op) {
        case ADD: fprintf(o, "(bvadd %s %s)", a, yad(k->b)); break;  case SUB: fprintf(o, "(bvsub %s %s)", a, yad(k->b)); break;
        case AND: fprintf(o, "(bvand %s %s)", a, yad(k->b)); break;  case ORR: fprintf(o, "(bvor %s %s)", a, yad(k->b)); break;
        case EOR: fprintf(o, "(bvxor %s %s)", a, yad(k->b)); break;  case BIC: fprintf(o, "(bvand %s (bvnot %s))", a, yad(k->b)); break;
        case ORN: fprintf(o, "(bvor %s (bvnot %s))", a, yad(k->b)); break;  case EON: fprintf(o, "(bvxor %s (bvnot %s))", a, yad(k->b)); break;
        case NEG: fprintf(o, "(bvneg %s)", a); break;  case MVN: fprintf(o, "(bvnot %s)", a); break;
        case LSL: fprintf(o, "(bvshl %s (_ bv%d 64))", a, kaydirma[k->b]); break;
        case LSR: fprintf(o, "(bvlshr %s (_ bv%d 64))", a, kaydirma[k->b]); break;
        case ASR: fprintf(o, "(bvashr %s (_ bv%d 64))", a, kaydirma[k->b]); break;
        case ADDI: fprintf(o, "(bvadd %s (_ bv1 64))", a); break;  case SUBI: fprintf(o, "(bvsub %s (_ bv1 64))", a); break;
        }
        fprintf(o, ")\n");
    }
    fprintf(o, "(assert (not (= %s %s)))\n(check-sat)\n(get-value (x y))\n", yad(ilk_yaz + n - 1), smt_tanim(H));
    fclose(o);
    z3_cagri++;
    FILE *z = popen("z3 -T:30 aday.smt2", "r");
    char s[256]; int sonuc = -1;
    if (fgets(s, sizeof s, z)) sonuc = !strncmp(s, "unsat", 5) ? 1 : !strncmp(s, "sat", 3) ? 0 : -1;
    u64 x = 0, y = 0;
    while (fgets(s, sizeof s, z)) {
        char *q = strstr(s, "#x");
        if (q && strstr(s, "(x ")) x = strtoull(q + 2, 0, 16);
        if (q && strstr(s, "(y ")) y = strtoull(q + 2, 0, 16);
    }
    pclose(z);
    if (sonuc == 0 && ntest < EN_COK_TEST) {             /* karsi ornek: test kumesine ekle */
        test_ekle(x, y);
        V[0][ntest - 1] = x; V[1][ntest - 1] = y;
        for (int i = 0; i < n; i++) {                    /* kalan yazmaclarin yeni testteki degerleri */
            Komut *k = &prog[i];
            V[ilk_yaz + i][ntest - 1] = calistir(k->op, V[k->a][ntest - 1], k->op <= EON ? V[k->b][ntest - 1] : 0, k->b);
        }
        for (int i = ilk_yaz + n; i < 2 + EN_COK_UZ; i++) V[i][ntest - 1] = 0;
        if (H->arite == 2) printf("    aday Z3'te yanlis: karsi ornek x = 0x%llx, y = 0x%llx; test kumesine eklendi (%d test)\n", (unsigned long long)x, (unsigned long long)y, ntest);
        else printf("    aday Z3'te yanlis: karsi ornek x = 0x%llx; test kumesine eklendi (%d test)\n", (unsigned long long)x, ntest);
    }
    return sonuc == 1;
}
static void yazdir(int n) {
    for (int i = 0; i < n; i++) {
        Komut *k = &prog[i];
        int h = ilk_yaz + i;
        printf("    %s ", kad[k->op]);
        if (i == n - 1) printf("x0"); else printf("x%d", 9 + h - ilk_yaz);
#define YZ(j) ((j) < ilk_yaz ? (j) : 9 + (j) - ilk_yaz)
        printf(", x%d", YZ(k->a));
        if (k->op <= EON) printf(", x%d", YZ(k->b));
        else if (k->op >= LSL && k->op <= ASR) printf(", #%d", kaydirma[k->b]);
        else if (k->op >= ADDI) printf(", #1");
        printf("\n");
    }
}

int main(int argc, char **argv) {
    if (argc < 2 || !strcmp(argv[1], "liste")) {
        for (unsigned i = 0; i < sizeof hedefler / sizeof *hedefler; i++) printf("  %-18s %s\n", hedefler[i].ad, hedefler[i].aciklama);
        return 0;
    }
    for (unsigned i = 0; i < sizeof hedefler / sizeof *hedefler; i++) if (!strcmp(hedefler[i].ad, argv[1])) H = &hedefler[i];
    if (!H) { fprintf(stderr, "bilinmeyen hedef\n"); return 2; }
    int en_cok = argc > 2 ? atoi(argv[2]) : 4;
    if (getenv("BUDAMASIZ")) budama = 0;
    u64 ozel[] = {0, 1, 2, 3, 0x80, 0xff, 0x7fffffffffffffffull, 0x8000000000000000ull, ~0ull, ~1ull};   /* ilk testler */
    u64 s = 0x9E3779B97F4A7C15ull;
    for (unsigned i = 0; i < sizeof ozel / sizeof *ozel; i++) { s ^= s << 13; s ^= s >> 7; s ^= s << 17; test_ekle(ozel[i], H->arite == 2 ? s : 0); }
    for (int i = 0; i < 6; i++) { s ^= s << 13; s ^= s >> 7; s ^= s << 17; u64 x = s; s ^= s << 13; s ^= s >> 7; s ^= s << 17; test_ekle(x, s); }
    ilk_yaz = H->arite;
    for (int t = 0; t < ntest; t++) { V[0][t] = tx[t]; V[1][t] = ty[t]; }
    printf("%s: %s\n", H->ad, H->aciklama);
    struct timespec c0, c1; clock_gettime(CLOCK_MONOTONIC, &c0);
    for (uzunluk = 1; uzunluk <= en_cok; uzunluk++) {
        nyaz = H->arite;
        long a0 = aday;
        int bulundu = ara(0);
        printf("  uzunluk %d: %ld aday, toplam %ld test gecen, %ld Z3 cagrisi\n", uzunluk, aday - a0, test_gecen, z3_cagri);
        if (bulundu) {
            clock_gettime(CLOCK_MONOTONIC, &c1);
            printf("  EN KISA PROGRAM (%d komut), Z3 ile ispatlandi, %.2f s:\n", uzunluk, c1.tv_sec - c0.tv_sec + (c1.tv_nsec - c0.tv_nsec) * 1e-9);
            yazdir(uzunluk);
            return 0;
        }
    }
    clock_gettime(CLOCK_MONOTONIC, &c1);
    printf("  %d komuta kadar program yok (%.2f s)\n", en_cok, c1.tv_sec - c0.tv_sec + (c1.tv_nsec - c0.tv_nsec) * 1e-9);
    return 1;
}
```

</details>

