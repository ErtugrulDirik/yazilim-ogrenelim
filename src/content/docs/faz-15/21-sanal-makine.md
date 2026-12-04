---
title: "15.21 Sanal makine"
description: "Bytecode'u çalıştıran döngü: komut işaretçisi, değer yığını, çağrı yığını ve MiniC belleği; aynı komut gövdesinin bir kez switch ile, bir kez GCC/Clang'ın hesaplanmış goto'suyla dağıtılacak şekilde derlenmesi; iki dağıtımın neden farklı hızda olduğu: dal tahmini ve dolaylı atlamalar; ölçümler: fib(35) ağaç yorumlayıcısında yaklaşık 1,3 s, switch ile 0,8 s, hesaplanmış goto ile 0,4 s, Clang -O0 ile 0,05 s ve -O2 ile 0,03 s; 418 milyon komut, komut başına yaklaşık 1 ns; en sık çalışan komutların profili ve YEREL_ADR + OKU4 çiftinin payı; ve bir yorumlayıcıdan sonraki adımlar: süper komutlar, yazmaç makinesi, JIT."
---

Ders 15.20'de MiniC programlarını düz bir komut dizisine çevirdik. Bu dersin programı, o diziyi çalıştıran **sanal makine**: bir döngü, her turda bir komutu okuyup gerektiğini yapıyor. Ders 7.30'da RISC-V için bir emülatör yazmıştık; bu, aynı fikrin kendi tasarladığımız komut kümesi için hali. Bir dil gerçekleştirmesinin en sık çalışan kodu bu döngü, ve birkaç satırlık bir değişiklik programları iki kat hızlandırabiliyor. Dersin ikinci yarısı bu farkı ölçmek.

---

## 1. Makinenin durumu

```c
/* vm.c: MiniC bytecode'unu calistiran yigin makinesi (Ders 15.21). */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "bytecode.h"

enum { YIGIN_SONU = BELLEK_BOYU / 2, DEGER_YIGINI = 1 << 16, CAGRI_DERINLIGI = 100000 };
typedef struct { const int64_t *pc; int64_t fp, msp; } Cerceve;
static Cerceve cagrilar[CAGRI_DERINLIGI];
static int64_t deger_yigini[DEGER_YIGINI];

#ifdef SAYAC                                     /* -DSAYAC: calisan komutlari turlerine gore say */
long long komut_sayisi, tur_sayisi[OP_SAYISI];
#define SAY komut_sayisi++, tur_sayisi[*pc]++,
#else
#define SAY
#endif
#define ADRES(a, n) do { if ((a) < VERI_BASI || (a) + (n) > BELLEK_BOYU) adres_denetle((a), (n)); } while (0)

/* ---- 1. switch ile dagitim: her komuttan sonra dongunun basina, tek bir dolayli atlama ---- */
static int vm_switch(Kod *kodu) {
    const int64_t *k = kodu->k, *pc;
    int64_t *st = deger_yigini, fp, msp;
    int cn = 0;
#define DAGIT     switch ((Islem)*pc)
#define KOMUT(ad) case OP_##ad:
#define SONRAKI   SAY 0; continue
#define BILINMEYEN default: bellek_hata("bilinmeyen komut %lld", (long long)*pc);
    msp = (veri_sonu + 15) & ~(int64_t)15;
    fp = msp;
    cagrilar[cn++] = (Cerceve){ NULL, fp, msp };
    msp += ana_fonksiyon->govde->cerceve_boyu;
    pc = k + kodu->fonk_bas[ana_fonksiyon->no];
#include "vm_govde.h"
#undef DAGIT
#undef KOMUT
#undef SONRAKI
#undef BILINMEYEN
}

/* ---- 2. hesaplanmis goto: her komutun sonunda bir sonrakinin etiketine dogrudan atlama ---- */
static int vm_goto(Kod *kodu) {
#define ETIKET(ad, n) &&E_##ad,
    static void *etiketler[] = { KOMUTLAR(ETIKET) };
#undef ETIKET
    const int64_t *k = kodu->k, *pc;
    int64_t *st = deger_yigini, fp, msp;
    int cn = 0;
#define DAGIT     goto *etiketler[*pc];
#define KOMUT(ad) E_##ad:
#define SONRAKI   SAY 0; goto *etiketler[*pc]
#define BILINMEYEN
    msp = (veri_sonu + 15) & ~(int64_t)15;
    fp = msp;
    cagrilar[cn++] = (Cerceve){ NULL, fp, msp };
    msp += ana_fonksiyon->govde->cerceve_boyu;
    pc = k + kodu->fonk_bas[ana_fonksiyon->no];
#include "vm_govde.h"
#undef DAGIT
#undef KOMUT
#undef SONRAKI
#undef BILINMEYEN
}

int vm_calistir(Kod *kod) {
    const char *d = getenv("MINIC_DAGITIM");
    int r = d && !strcmp(d, "switch") ? vm_switch(kod) : vm_goto(kod);
#ifdef SAYAC
    fflush(stdout);
    fprintf(stderr, "%lld komut calisti\n", komut_sayisi);
    for (int s = 0; s < 6; s++) {                /* en sik alti komut */
        int en = 0;
        for (int o = 0; o < OP_SAYISI; o++) if (tur_sayisi[o] > tur_sayisi[en]) en = o;
        fprintf(stderr, "  %-12s %5.1f%%\n", KOMUT_ADLARI[en], 100.0 * tur_sayisi[en] / komut_sayisi);
        tur_sayisi[en] = -1;
    }
#endif
    return r;
}
```

Sanal makinenin durumu beş şey:

- **`pc`**: bir sonraki komutun adresi (komut işaretçisi).
- **`st`**: **değer yığınının** tepesi. Komutların işlenenleri ve sonuçları burada. MiniC'nin belleğinden ayrı bir C dizisi, çünkü en sık erişilen veri bu ve doğrudan bir C işaretçisiyle erişmek en hızlısı.
- **`fp`** ve **`msp`**: MiniC belleğindeki çağrı yığınının çerçeve başı ve ilk boş yeri (Ders 15.19'daki `fp` ve `sp`).
- **`cagrilar`**: dönüş bilgileri (dönülecek `pc`, eski `fp` ve `msp`). Ders 7.11'deki gerçek yığında bunlar MiniC'nin yerel değişkenleriyle aynı yığında dururdu; ayrı tutmak, bir MiniC programının dönüş adresini ezmesini (Ders 7.14'teki tampon taşması saldırısı) imkânsız kılıyor.

`pc`, `st`, `fp` ve `msp` yerel değişkenler: derleyici onları **gerçek işlemci yazmaçlarında** tutabilsin diye. Bir yorumlayıcının hızının yarısı, en sık kullanılan durumun yazmaçlarda kalmasına bağlı.

---

## 2. Komutlar

```c
/* vm_govde.h: sanal makinenin komut dongusu. vm.c bunu iki kez iceriyor:
   bir kez switch ile, bir kez hesaplanmis goto (computed goto) ile dagitim yapacak sekilde. */
{
    for (;;) {
        DAGIT {
        KOMUT(SABIT)     *++st = pc[1]; pc += 2; SONRAKI;
        KOMUT(YEREL_ADR) *++st = fp + pc[1]; pc += 2; SONRAKI;
        KOMUT(OKU1)      { ADRES(st[0], 1); st[0] = (int8_t)bellek[st[0]]; pc++; SONRAKI; }
        KOMUT(OKU4)      { ADRES(st[0], 4); int32_t v; memcpy(&v, bellek + st[0], 4); st[0] = v; pc++; SONRAKI; }
        KOMUT(OKU4U)     { ADRES(st[0], 4); uint32_t v; memcpy(&v, bellek + st[0], 4); st[0] = v; pc++; SONRAKI; }
        KOMUT(OKU8)      { ADRES(st[0], 8); int64_t v; memcpy(&v, bellek + st[0], 8); st[0] = v; pc++; SONRAKI; }
        KOMUT(YAZ1)      { ADRES(st[-1], 1); bellek[st[-1]] = (uint8_t)st[0]; st[-1] = st[0]; st--; pc++; SONRAKI; }
        KOMUT(YAZ4)      { ADRES(st[-1], 4); uint32_t v = (uint32_t)st[0]; memcpy(bellek + st[-1], &v, 4); st[-1] = st[0]; st--; pc++; SONRAKI; }
        KOMUT(YAZ8)      { ADRES(st[-1], 8); memcpy(bellek + st[-1], &st[0], 8); st[-1] = st[0]; st--; pc++; SONRAKI; }
        KOMUT(KOPYALA)   { ADRES(st[-1], pc[1]); ADRES(st[0], pc[1]); memmove(bellek + st[-1], bellek + st[0], pc[1]); st--; pc += 2; SONRAKI; }
        KOMUT(SIFIRLA)   memset(bellek + fp + pc[1], 0, pc[2]); pc += 3; SONRAKI;
        KOMUT(TOPLA)     st[-1] = (int64_t)((uint64_t)st[-1] + (uint64_t)st[0]); st--; pc++; SONRAKI;
        KOMUT(CIKAR)     st[-1] = (int64_t)((uint64_t)st[-1] - (uint64_t)st[0]); st--; pc++; SONRAKI;
        KOMUT(CARP)      st[-1] = (int64_t)((uint64_t)st[-1] * (uint64_t)st[0]); st--; pc++; SONRAKI;
        KOMUT(BOL)       if (!st[0]) bellek_hata("sifira bolme"); st[-1] = st[-1] == INT64_MIN && st[0] == -1 ? INT64_MIN : st[-1] / st[0]; st--; pc++; SONRAKI;
        KOMUT(MOD)       if (!st[0]) bellek_hata("sifira bolme"); st[-1] = st[0] == -1 ? 0 : st[-1] % st[0]; st--; pc++; SONRAKI;
        KOMUT(VE)        st[-1] &= st[0]; st--; pc++; SONRAKI;
        KOMUT(VEYA)      st[-1] |= st[0]; st--; pc++; SONRAKI;
        KOMUT(XOR)       st[-1] ^= st[0]; st--; pc++; SONRAKI;
        KOMUT(SOLKAY)    st[-1] = (int64_t)((uint64_t)st[-1] << (st[0] & 63)); st--; pc++; SONRAKI;
        KOMUT(SAGKAY)    st[-1] >>= (st[0] & 63); st--; pc++; SONRAKI;
        KOMUT(ESIT)      st[-1] = st[-1] == st[0]; st--; pc++; SONRAKI;
        KOMUT(ESITDEGIL) st[-1] = st[-1] != st[0]; st--; pc++; SONRAKI;
        KOMUT(KUCUK)     st[-1] = st[-1] < st[0]; st--; pc++; SONRAKI;
        KOMUT(KE)        st[-1] = st[-1] <= st[0]; st--; pc++; SONRAKI;
        KOMUT(BUYUK)     st[-1] = st[-1] > st[0]; st--; pc++; SONRAKI;
        KOMUT(BE)        st[-1] = st[-1] >= st[0]; st--; pc++; SONRAKI;
        KOMUT(NEG)       st[0] = (int64_t)(0 - (uint64_t)st[0]); pc++; SONRAKI;
        KOMUT(TERS)      st[0] = ~st[0]; pc++; SONRAKI;
        KOMUT(DEGIL)     st[0] = !st[0]; pc++; SONRAKI;
        KOMUT(KES1)      st[0] = (int8_t)st[0]; pc++; SONRAKI;
        KOMUT(KES4)      st[0] = (int32_t)st[0]; pc++; SONRAKI;
        KOMUT(KES4U)     st[0] = (uint32_t)st[0]; pc++; SONRAKI;
        KOMUT(ONEK) KOMUT(SONEK) {
            Tip *t = pc[1] == 1 ? tip_char : pc[1] == 4 ? tip_int : pc[1] == 5 ? tip_unsigned : tip_long;
            int64_t eski = bellek_oku(st[0], t), yeni = donustur(eski + pc[2], t);
            bellek_yaz(st[0], t, yeni);
            st[0] = pc[0] == OP_ONEK ? yeni : eski;
            pc += 3; SONRAKI;
        }
        KOMUT(ATLA)         pc = k + pc[1]; SONRAKI;
        KOMUT(ATLA_SIFIRSA) pc = *st-- ? pc + 2 : k + pc[1]; SONRAKI;
        KOMUT(ATLA_DEGILSE) pc = *st-- ? k + pc[1] : pc + 2; SONRAKI;
        KOMUT(SECIM) {
            int64_t v = *st--, n = pc[1], h = pc[2];
            for (int64_t i = 0; i < n; i++) if (pc[3 + 2 * i] == v) { h = pc[4 + 2 * i]; break; }
            pc = k + h; SONRAKI;
        }
        KOMUT(DUP)  st[1] = st[0]; st++; pc++; SONRAKI;
        KOMUT(POP)  st--; pc++; SONRAKI;
        KOMUT(CAGIR) {
            Sembol *f = fonksiyonlar[pc[1]];
            int n = (int)pc[2];
            int64_t yeni = (msp + 15) & ~(int64_t)15;
            if (yeni + f->govde->cerceve_boyu > YIGIN_SONU || cn == CAGRI_DERINLIGI) bellek_hata("yigin tasmasi ('%s' cagrilirken, derinlik %d)", f->ad, cn);
            int64_t *arg = st - n + 1;
            int j = 0;
            if (f->tip->taban->tur == TP_STRUCT) memcpy(bellek + yeni, &arg[j++], 8);
            for (Param *p = f->tip->paramlar; p; p = p->sonraki, j++) {
                if (p->tip->tur == TP_STRUCT) memmove(bellek + yeni + p->ofset, bellek + arg[j], p->tip->boyut);
                else bellek_yaz(yeni + p->ofset, p->tip, arg[j]);
            }
            st -= n;
            cagrilar[cn++] = (Cerceve){ pc + 3, fp, msp };
            fp = yeni; msp = yeni + f->govde->cerceve_boyu;
            pc = k + kodu->fonk_bas[pc[1]];
            SONRAKI;
        }
        KOMUT(YERLESIK) {
            int n = (int)pc[2];
            int64_t v = yerlesik_cagir((int)pc[1], st - n + 1, n);
            st -= n; *++st = v;
            pc += 3; SONRAKI;
        }
        KOMUT(DON_STRUCT) {
            int64_t hedef; memcpy(&hedef, bellek + fp, 8);
            memmove(bellek + hedef, bellek + st[0], pc[1]);
            st[0] = hedef;
        }
        /* duserek DON'a */
        KOMUT(DON) {
            Cerceve c = cagrilar[--cn];
            if (!c.pc) return (int)st[0];
            pc = c.pc; fp = c.fp; msp = c.msp;
            SONRAKI;
        }
        BILINMEYEN
        }
    }
}
```

Her komut birkaç satır C, ve Ders 15.19'daki yorumlayıcıyla aynı anlamı taşıyor: `OKU4` bir adresten 4 bayt okuyup işaretli genişletiyor, `TOPLA` iki değeri `uint64_t` olarak topluyor, `KES4` sonucu `int`'e sarıyor. Yorumlayıcıda `aritmetik` fonksiyonuna devredilen işlemler, burada tek tek açılmış. Hız için bir fonksiyon çağrısı ve bir `switch` daha atlanıyor. İkisinin aynı sonucu verdiğini test düzeni denetliyor (Ders 15.2).

`ADRES` makrosu her bellek erişiminden önce sınırları denetliyor, ama yalnızca tek bir karşılaştırmayla; ayrıntılı mesaj için ancak bir sorun varsa `adres_denetle` çağrılıyor. Sık yolu ucuz, nadir yolu ayrıntılı tutmak, bir yorumlayıcının genel ilkesi.

---

## 3. Dağıtım: switch ve hesaplanmış goto

Bir komutu bitirip bir sonrakine geçmeye **dağıtım** (dispatch) deniyor, ve iki yolu var.

**`switch`** ile: `for (;;) switch (*pc) { case OP_SABIT: ...; continue; ... }`. Derleyici `switch`'i bir **atlama tablosuna** çeviriyor: işlem kodunu sınırlara karşı denetle, tablodan adresi oku, oraya dolaylı atla. Her komutun sonunda döngünün başına, oradan tek bir dolaylı atlamaya.

**Hesaplanmış `goto`** ile (GCC ve Clang'ın bir uzantısı, standart C değil): her komutun etiketinin adresi (`&&E_SABIT`) bir dizide; her komutun **sonunda** bir sonraki komutun etiketine doğrudan atlanıyor: `goto *etiketler[*pc]`. Döngü yok, sınır denetimi yok, ve her komutun **kendi** dolaylı atlaması var.

`vm_govde.h`, bu iki biçimi aynı kaynaktan üretmek için yazıldı: `DAGIT`, `KOMUT` ve `SONRAKI` makroları `vm_switch`'te `switch`, `case` ve `continue`, `vm_goto`'da hesaplanmış `goto`, etiket ve `goto` olarak tanımlanıp dosya iki kez `#include` ediliyor. Komutların gövdeleri tek bir yerde. `MINIC_DAGITIM=switch` ortam değişkeni hangisinin çalışacağını seçiyor.

İki biçimin hız farkı neden? Modern işlemciler dolaylı atlamaların hedefini **tahmin ediyor** (Ders 7.22), ve tahmin her atlama **komutunun adresine** göre tutuluyor. `switch` ile bütün komutlar tek bir atlama noktasından geçiyor, ve o noktanın hedefi her seferinde farklı (`SABIT`'ten sonra `KUCUK`, `KUCUK`'tan sonra `ATLA_SIFIRSA`...). Hesaplanmış `goto` ile her komutun kendi atlama noktası var, ve "`YEREL_ADR`'den sonra hangi komut geliyor?" sorusunun cevabı çok daha düzenli (çoğu zaman `OKU4`). Ertl ve Gregg (2003), bu tekniğin, "threaded code" olarak bilinen fikrin, yorumlayıcıları önemli ölçüde hızlandırdığını gösterdi. CPython, Ruby ve Lua'nın yorumlayıcıları derleyici izin verdiğinde hesaplanmış `goto` kullanıyor.

---

## 4. Ölçümler

İki program: Ders 15.1'deki `fib(35)` (özyinelemeli çağrılar ağırlıklı) ve iki milyona kadar asal sayıları beş kez bulan bir Eratosthenes eleği (döngüler ve dizi erişimleri ağırlıklı).

```c
#include <stdio.h>
int fib(int n) { if (n < 2) return n; return fib(n - 1) + fib(n - 2); }
int main(void) { printf("%d\n", fib(35)); return 0; }
```

```c
#include <stdio.h>
char bilesik[2000001];
int main(void) {
    int n = 2000000, say = 0;
    for (int tur = 0; tur < 5; tur++) {
        say = 0;
        for (int i = 0; i <= n; i++) bilesik[i] = 0;
        for (int i = 2; i <= n; i++) {
            if (bilesik[i]) continue;
            say++;
            for (int j = i + i; j <= n; j += i) bilesik[j] = 1;
        }
    }
    printf("%d\n", say);
    return 0;
}
```

Her biri beş yoldan çalıştırılıyor (ağaç yorumlayıcısı, `switch`'li ve hesaplanmış `goto`'lu sanal makine, Clang `-O0` ve `-O2`), her biri beş kez, en kısa süre alınıyor. Komut sayıları, sanal makinenin `-DSAYAC` ile derlenmiş bir sürümünden:

```python
# olc.py: ayni programi agac yorumlayicisi, iki sanal makine ve Clang ile calistirip en kisa sureleri karsilastirir.
import os, subprocess, time
def en_kisa(komut, env=None, n=5):
    en = None
    for _ in range(n):
        t = time.perf_counter(); subprocess.run(komut, env=env, capture_output=True, check=True)
        s = time.perf_counter() - t
        en = s if en is None or s < en else en
    return en
sw = dict(os.environ, MINIC_DAGITIM="switch")
print(f"{'program':8} {'agac':>7} {'switch':>7} {'goto':>7} {'-O0':>7} {'-O2':>7}   komut sayisi   ns/komut (goto)")
for p in ["fib", "elek"]:
    for o in ["O0", "O2"]:
        subprocess.run(["clang", f"-{o}", "-w", "-o", f"gecici/{p}_{o}", f"ornekler/{p}.c"], check=True)
    k = int(subprocess.run(["gecici/minic_sayac", f"ornekler/{p}.c"], capture_output=True, text=True).stderr.split()[0])
    s = [en_kisa(["./minic", "-yorumla", f"ornekler/{p}.c"]), en_kisa(["./minic", f"ornekler/{p}.c"], sw),
         en_kisa(["./minic", f"ornekler/{p}.c"]), en_kisa([f"gecici/{p}_O0"]), en_kisa([f"gecici/{p}_O2"])]
    print(f"{p:8} " + " ".join(f"{x:6.3f}s" for x in s) + f"   {k:>12,}   {s[2] / k * 1e9:.2f}")
```

```
$ python3 olc.py
program     agac  switch    goto     -O0     -O2   komut sayisi   ns/komut (goto)
fib       1.320s  0.809s  0.403s  0.049s  0.027s    418,049,842   0.96
elek      2.286s  1.688s  0.784s  0.057s  0.023s   1,003,544,198   0.78
```

Sürelerin hepsi derlemeyi de içeriyor, ama MiniC'nin derlemesi bu programlar için bir milisaniyenin altında. Okuması:

- **Bytecode, ağaç yorumlayıcısından 1,4–1,7 kat hızlı** (`switch` ile), ve **hesaplanmış `goto` bunu bir kez daha ikiye katlıyor**. Ağaçtan hesaplanmış `goto`'lu sanal makineye toplam kazanç 3 kat civarında.
- Sanal makine komut başına **1 nanosaniyenin altında** çalışıyor: 3 GHz'lik bir işlemcide 2–3 saat döngüsü. Bir komutun kendi işi (bir toplama, bir bellek okuması) bunun küçük bir kısmı; geri kalanı dağıtım.
- Clang'ın `-O0`'da ürettiği makine kodu, en hızlı sanal makineden **8–14 kat**, `-O2` ise **15–35 kat** hızlı. Her bytecode komutu birkaç makine komutuna denk geliyor, ama aradaki dağıtım maliyeti ve değer yığınının bellekte durması ortadan kalkıyor.

Bu oranlar, ölçülen her yorumlayıcı ailesinde benzer: yorumlanan bir dil, derlenen bir dilden genellikle 10–50 kat yavaş. Python'un C eklentileri, JavaScript'in JIT derleyicileri ve WebAssembly'nin varlık nedeni bu aralık.

### Profil

Hangi komutlar en sık çalışıyor?

```
$ ./minic_sayac ornekler/fib.c
9227465
418049842 komut calisti
  YEREL_ADR     17.9%
  OKU4          17.9%
  SABIT         14.3%
  KES4          10.7%
  DON            7.1%
  KUCUK          7.1%
$ ./minic_sayac ornekler/elek.c
148933
1003544198 komut calisti
  YEREL_ADR     22.5%
  OKU4          20.4%
  POP            8.8%
  SABIT          8.6%
  TOPLA          7.7%
  ATLA_SIFIRSA   5.9%
```

`YEREL_ADR` ve `OKU4`, iki programda birlikte komutların %36'sı ile %43'ü. Bunlar hemen her zaman yan yana: "bir yerel değişkenin değerini oku" MiniC'nin bytecode'unda iki komut. İki komutu tek bir **süper komuta** (`YEREL_OKU4 o`) birleştirmek, dağıtımların yaklaşık beşte birini ortadan kaldırıyor (Alıştırma 1). `KES4` de fib'de %10.7: her `int` aritmetiğinin ardından gelen sarma. Faz 16'nın optimizasyonları bunların çoğunu derleme sırasında kaldırabilir (iki `int`'in toplamının sarılması, sonucun yalnızca bir karşılaştırmada kullanıldığı yerde gereksiz).

---

## 5. Sonraki adımlar

Bir yorumlayıcıyı hızlandırmanın bilinen yolları, kabaca artan karmaşıklık sırasıyla:

1. **Süper komutlar**: sık görülen komut dizilerini tek komuta birleştirmek. Profil, hangilerinin birleştirileceğini söylüyor.
2. **Yazmaç makinesi** (Ders 15.20): komut sayısını yarıya indiriyor, değer yığınına erişimleri azaltıyor.
3. **Satır içi önbellekler** ve **tip uzmanlaşması**: dinamik dillerde (Python, JavaScript) bir işlecin tipini her seferinde incelemek yerine son görülen tipi komutun içine kaydetmek. CPython 3.11'in "uzmanlaşan yorumlayıcısı" (PEP 659) bunu yapıyor.
4. **JIT derleme** (Ders 10.8): sık çalışan fonksiyonları çalışırken makine koduna çevirmek. LuaJIT, V8, HotSpot. Kazanç, Clang'la aradaki 10–30 katın büyük kısmı.

Faz 16'dan itibaren 4. yolun önkoşullarını kuracağız: bir ara temsil, optimizasyonlar, ve Faz 18'de kod üretimi.

---

## Alıştırmalar

**1** – `YEREL_OKU4 o` süper komutunu ekle: kod üretici `deger(YUKLE(AD yerel int))` gördüğünde `YEREL_ADR o; OKU4` yerine bu tek komutu yazsın. `olc.py` ile fib ve elek'teki hız değişimini ölç. Profil, komutların ne kadarının bu çifte gittiğini söylüyordu; kazanç bu orana mı yakın?

**2** – Sanal makineyi `-O0` ile derle ve `olc.py`'yi yeniden çalıştır. `switch` ile hesaplanmış `goto` arasındaki fark ne oluyor? Neden? (İpucu: `-O0`'da yerel değişkenler yazmaçlarda değil yığında.)

**3** – `vm_goto`'da her komutun sonundaki `goto *etiketler[*pc]`, bir dizi okuması gerektiriyor. Bytecode'u yüklerken her işlem kodunu doğrudan etiket adresiyle değiştirirsek (`*pc` bir `void *` olur), dağıtım `goto **pc` olur. Bu "doğrudan iş parçacıklı kod" (direct threading) neden daha hızlı? Bytecode artık neden dosyaya kaydedilemez?

**4** – `switch` dağıtımında Clang, işlem kodunun sınırlar içinde olduğunu denetleyen bir karşılaştırma ekliyor (`BILINMEYEN` durumu için). Bu denetim neden gerekli? `__builtin_unreachable()` ile kaldırmak güvenli mi?

<details>
<summary>Cevaplar</summary>

**1** – `bytecode.h`'ye `X(YEREL_OKU4, 1)`, `vm_govde.h`'ye `KOMUT(YEREL_OKU4) { int64_t a = fp + pc[1]; ADRES(a, 4); int32_t v; memcpy(&v, bellek + a, 4); *++st = v; pc += 2; SONRAKI; }`, ve `bytecode.c`'nin `D_YUKLE` durumunda, işlenen bir yerel `int` ise bu komutu yazan bir özel durum. Denediğimizde çalışan komut sayısı fib'de 418 milyondan 343 milyona, elekte 1 004 milyondan 827 milyona indi (ikisinde de %18), ve sekiz testin çıktısı değişmedi. Süre ise yalnızca %6 (fib) ve %9 (elek) kısaldı: kaldırılan dağıtımlar en ucuzlarıydı (`YEREL_ADR`'den `OKU4`'e geçiş, tahmin edilmesi en kolay atlama), ve bir komutun kendi işi ortadan kalkmadı, yalnızca birleşti. Profil "ne kadar dağıtım kazanılır" sorusunu cevaplıyor, "ne kadar süre" sorusunu ise ancak ölçüm.

**2** – `-O0`'da her şey yavaşlıyor (`pc`, `st`, `fp` her komutta bellekten okunup yazılıyor), ve iki dağıtım arasındaki oran küçülüyor: dağıtım maliyeti, komut gövdelerinin artan maliyeti yanında daha az önemli. Yorumlayıcıların neredeyse her zaman optimizasyonla derlenmesinin nedeni bu: bir yorumlayıcının iç döngüsü, derleyicinin yazmaç ayırıcısına (Faz 16) en çok borçlu olan kod.

**3** – `goto **pc` bir bellek okuması daha az (işlem kodundan etiket adresine çeviri yok). Ama bytecode artık **bu süreçteki** etiket adreslerini içeriyor: başka bir çalıştırmada, adres alanı rastgeleleştirmesi (ASLR) yüzünden aynı etiketler farklı adreslerde olacak. Doğrudan iş parçacıklı kod bu yüzden yalnızca bellekte üretilip kullanılıyor; dosyaya ise işlem kodları kaydedilip yüklemede çevriliyor. Gforth gibi bazı Forth sistemleri bu tekniği kullanıyor.

**4** – Bozuk ya da kötü niyetle hazırlanmış bir bytecode dosyası, tabloda olmayan bir işlem kodu içerebilir; denetim olmadan atlama tablosunun dışından bir adres okunup oraya atlanır: rastgele kod çalıştırma. Bytecode yalnızca kendi derleyicimizden geliyorsa ve hiçbir zaman dışarıdan yüklenmiyorsa `__builtin_unreachable()` güvenli ve birkaç komut kazandırıyor. Dışarıdan yüklenebiliyorsa (JVM'in `.class` dosyaları, WebAssembly modülleri), bytecode'u çalıştırmadan önce **doğrulamak** gerekiyor; JVM'in bytecode doğrulayıcısı tam olarak bunun için var.

</details>

---

## Kaynaklar

- M. Anton Ertl ve David Gregg, "The Structure and Performance of Efficient Interpreters", *Journal of Instruction-Level Parallelism*, 5, 2003.
- James R. Bell, "Threaded Code", *Communications of the ACM*, 16(6), 1973.
- Robert Nystrom, *Crafting Interpreters*, Bölüm 15 ("A Virtual Machine") ve 30 ("Optimization").
- Mark Shannon, "PEP 659 – Specializing Adaptive Interpreter", 2021.
- Kevin Casey, M. Anton Ertl ve David Gregg, "Optimizing Indirect Branch Prediction Accuracy in Virtual Machine Interpreters", *ACM TOPLAS*, 29(6), 2007.

**Sıradaki ders:** Faz projesi. Ders 2.13'teki sağlık hesaplayıcısını MiniC'de derleyip kendi sanal makinemizde çalıştırmak, ve fazın özeti.
