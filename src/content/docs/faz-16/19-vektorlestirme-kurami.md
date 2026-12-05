---
title: "16.19 Vektörleştirme kuramı"
description: "Bir komutun birden çok veri üzerinde çalışması: döngü vektörleştirmede ardışık turların bir vektör komutuna birleştirilmesi, koşulları (bağımlılık uzaklığı, ardışık erişim, takma ad) ve kalan turlar; MiniC IR'ından 'a[i] = ifade' döngülerini tanıyıp ARM NEON intrinsic'leriyle C kodu üreten küçük bir vektörleştirici, çalışma zamanı örtüşme denetimi ve reddettiği döngülerin gerekçeleri; skaler, MiniC'nin ürettiği ve Clang'ın vektörleştirdiği kodun ölçümü; döngüsüz kodda SLP vektörleştirme ve Clang'ın dört alanlık bir struct işlemini tek bir shadd komutuna çevirmesi."
---

Ders 11'de NEON intrinsic'leriyle elle vektör kodu yazmış ve dört `int`'i tek komutla toplamanın neredeyse dört kat hız getirdiğini görmüştük. Bu derste o kodu **derleyicinin** yazmasını sağlıyoruz. Önce kuramı: bir döngü ne zaman vektörleştirilebilir? Sonra MiniC'ye küçük bir vektörleştirici ekliyor, ürettiği kodu ölçüp Clang'ınkiyle karşılaştırıyoruz.

---

## 1. Döngü vektörleştirme

AArch64'ün 128 bitlik NEON yazmaçları dört 32 bitlik tamsayı tutuyor. `for (i = 0; i < n; i++) a[i] = b[i] + c[i]`'yi dörderli adımlarla yazarsak:

```c
for (i = 0; i + 4 <= n; i += 4)
    vst1q_s32(a + i, vaddq_s32(vld1q_s32(b + i), vld1q_s32(c + i)));
for (; i < n; i++) a[i] = b[i] + c[i];      /* kalan 0-3 tur */
```

Dört turu birlikte çalıştırmak, turların sırasını değiştirmek demek: *i* + 1'inci turun okumaları *i*'inci turun yazmasından önce yapılıyor. Ders 16.18'deki dil ile, bu dönüşüm ancak şu koşullarda geçerli:

1. **Bağımlılık.** Uzaklığı vektör genişliğinden (*VF* = 4) küçük, ileri yönlü bir **akış** bağımlılığı olmamalı. `a[i] = a[i-1] + 1` (uzaklık 1) vektörleştirilemez; `a[i] = a[i+1] + 1` (karşı bağımlılık) vektörleştirilebilir (Ders 16.18, Bölüm 7).
2. **Ardışık erişim.** `a[i]`, `b[i]`: ardışık bellekten tek bir `ld1`/`st1` ile. `a[2*i]` gibi adımlı ya da `a[idx[i]]` gibi dolaylı erişimler ya özel komutlar (karıştırma, toplama/dağıtma) gerektiriyor ya da kârsız.
3. **Takma ad.** `a`, `b` ve `c` işaretçiyse aynı belleği gösterebilirler. `a == b + 1` ise `a[i] = b[i] + ...` aslında `b[i+1] = b[i] + ...`, bir önek hesabı: uzaklık 1 akış bağımlılığı. Derleyici bunu derleme zamanında bilemiyorsa (Ders 16.20) **çalışma zamanında** denetler: dizilerin aralıkları örtüşmüyorsa vektör döngü, örtüşüyorsa skaler döngü.
4. **Gövde.** Her işlemin bir vektör karşılığı olmalı; dallanma varsa ya maskeyle (her iki kolu da hesaplayıp seçerek) ya hiç vektörleştirilmez.
5. **Kârlılık.** Kısa döngülerde, adımlı erişimlerde ya da pahalı karıştırmalarda vektör kod skalerden yavaş olabilir. Derleyiciler bir **maliyet modeli** ile karar veriyor.

## 2. MiniC'nin vektörleştiricisi

Bu koşulların hepsini genel olarak ele almak büyük bir iş (LLVM'in `LoopVectorize`'ı on binlerce satır). Bizimki en basit ama gerçek bir durumu ele alıyor: en iç, tek bloklu gövdesi olan, `i` 1'er artan, `i < n` ile biten döngülerde **tek bir** `a[i] = ifade` saklaması; ifade `b[i]` biçimli okumalardan, sabitlerden, parametrelerden ve `+ - * & | ^ << >>` işlemlerinden oluşuyor. Döngüyü SSA'daki IR'dan tanıyor ve vektör kodu C olarak, NEON intrinsic'leriyle üretiyor:

```cpp
/* vektor.cpp: kucuk bir dongu vektorlestirici (Ders 16.19). SSA'daki en ic donguler arasinda
   "a[i] = ifade(b[i], c[i], degismezler)" bicimindekileri bulur ve ARM NEON intrinsic'leriyle C kodu
   uretir: dortlu adimlarla vektor govde, ortusme denetimi ve kalanlar icin skaler dongu.
   Ders 11'de elle yazdigimiz intrinsic kodunu bu kez derleyici yaziyor. */
#include <cstdio>
#include <map>
#include <set>
#include "dongu.h"
#include "gecis.h"
#include "opt.h"

namespace {
struct Uretici {
    Fonksiyon &f;
    explicit Uretici(Fonksiyon &f_) : f(f_) {}
    std::map<int, Komut *> tanim;
    std::map<int, std::string> param_adi;           /* param yazmaci -> C'deki adi */
    int iv = -1;
    std::set<std::string> okunan;                    /* okunan diziler */
    std::string neden;                               /* vektorlestirilemiyorsa */
    std::vector<std::string> vsatir;                 /* vektor govdenin satirlari */
    std::map<int, std::string> vad;                  /* yazmac -> vektor degiskeni */
    int sayac = 0;

    /* adres = taban + i * 4 ise tabanin adini dondur */
    std::string dizi(Isl adr) {
        if (adr.sabit() || !tanim.count(adr.r)) return "";
        Komut *t = tanim[adr.r];
        if (t->op != Op::topla || t->tip != IT::ptr || t->a[0].sabit() || !param_adi.count(t->a[0].r) || t->a[1].sabit()) return "";
        Komut *c = tanim.count(t->a[1].r) ? tanim[t->a[1].r] : nullptr;
        if (!c || !(((c->op == Op::carp && c->a[1].s == 4) || (c->op == Op::sola && c->a[1].s == 2)) && c->a[1].sabit()) ||
            c->a[0].sabit() || c->a[0].r != iv) return "";
        return param_adi[t->a[0].r];
    }
    /* ifadeyi hem skaler C ifadesi hem vektor kodu olarak kur */
    std::string skaler(Isl x) {
        if (x.sabit()) return std::to_string(x.s);
        if (param_adi.count(x.r)) return param_adi[x.r];
        Komut *k = tanim[x.r];
        if (k->op == Op::yukle) return dizi(k->a[0]) + "[i]";
        static const std::map<Op, const char *> C = {{Op::topla, "+"}, {Op::cikar, "-"}, {Op::carp, "*"}, {Op::ve, "&"},
                                                     {Op::veya, "|"}, {Op::xveya, "^"}, {Op::sola, "<<"}, {Op::saga, ">>"}};
        return "(" + skaler(k->a[0]) + " " + C.at(k->op) + " " + skaler(k->a[1]) + ")";
    }
    std::string vektor(Isl x) {
        if (!x.sabit() && vad.count(x.r)) return vad[x.r];
        std::string ad = "v" + std::to_string(++sayac), satir;
        if (x.sabit() || param_adi.count(x.r)) satir = "vdupq_n_s32(" + skaler(x) + ")";   /* her seride ayni deger */
        else {
            Komut *k = tanim[x.r];
            if (k->op == Op::yukle) satir = "vld1q_s32(" + dizi(k->a[0]) + " + i)";
            else if (k->op == Op::sola || k->op == Op::saga)
                satir = std::string(k->op == Op::sola ? "vshlq_n_s32(" : "vshrq_n_s32(") + vektor(k->a[0]) + ", " + std::to_string(k->a[1].s) + ")";
            else {
                static const std::map<Op, const char *> V = {{Op::topla, "vaddq_s32"}, {Op::cikar, "vsubq_s32"}, {Op::carp, "vmulq_s32"},
                                                             {Op::ve, "vandq_s32"}, {Op::veya, "vorrq_s32"}, {Op::xveya, "veorq_s32"}};
                std::string a = vektor(k->a[0]), b = vektor(k->a[1]);
                satir = std::string(V.at(k->op)) + "(" + a + ", " + b + ")";
            }
        }
        vsatir.push_back("int32x4_t " + ad + " = " + satir + ";");
        if (!x.sabit()) vad[x.r] = ad;
        return ad;
    }
    /* ifade agaci vektorlestirilebilir mi? */
    bool uygun(Isl x, std::set<Blok *> &govde, std::map<int, Blok *> &blogu) {
        if (x.sabit()) return true;
        if (param_adi.count(x.r)) return true;       /* degismez parametre */
        if (!tanim.count(x.r) || !govde.count(blogu[x.r])) { neden = "dongu disinda tanimli parametre olmayan deger"; return false; }
        Komut *k = tanim[x.r];
        if (k->op == Op::yukle) {
            if (k->tip != IT::i32 || dizi(k->a[0]).empty()) { neden = "a[i] bicimli olmayan okuma, dongu tasimali bagimlilik olabilir"; return false; }
            okunan.insert(dizi(k->a[0]));
            return true;
        }
        if (k->tip != IT::i32) { neden = "int disi islem: " + komut_yaz(f, *k); return false; }
        if (k->op == Op::sola || k->op == Op::saga) {
            if (!k->a[1].sabit()) { neden = "degisken miktarda kaydirma"; return false; }
            return uygun(k->a[0], govde, blogu);
        }
        if (k->op != Op::topla && k->op != Op::cikar && k->op != Op::carp && k->op != Op::ve && k->op != Op::veya && k->op != Op::xveya) {
            neden = "vektor karsiligi olmayan islem: " + komut_yaz(f, *k);
            return false;
        }
        return uygun(k->a[0], govde, blogu) && uygun(k->a[1], govde, blogu);
    }
};
}

void vektor_yaz(Fonksiyon &f) {
    if (!f.ssa) { fprintf(stderr, "vektor: once -p=ssa,kopya\n"); return; }
    Baskinlik d = baskinlik(f);
    DonguBilgisi db = donguleri_bul(f, d);
    for (auto &L : db.donguler) {
        Uretici u{f};
        std::map<int, Blok *> blogu;
        for (auto &b : f.bloklar) for (auto &k : b->k) if (k.h >= 0) { u.tanim[k.h] = &k; blogu[k.h] = b.get(); }
        std::vector<std::string> param_adlari;
        for (Param *p = f.s->tip->paramlar; p; p = p->sonraki) param_adlari.push_back(p->ad);
        for (auto &b : f.bloklar) for (auto &k : b->k) if (k.op == Op::param) u.param_adi[k.h] = param_adlari[k.k];
        printf("%s: B%d'deki dongu: ", f.s->ad, L->baslik->no);
        /* 1. bicim: baslik + tek govde blogu, i = phi(0, i + 1), cikis i < n */
        Blok *h = L->baslik;
        if (!L->en_ic || L->govde.size() != 2 || L->arka.size() != 1) { printf("vektorlestirilemez (tek bloklu en ic dongu degil)\n"); continue; }
        Blok *g = L->arka[0];
        Komut &s = h->sonlandirici();
        Komut *kos = s.op == Op::dal && !s.a[0].sabit() ? u.tanim[s.a[0].r] : nullptr;
        if (!kos || kos->op != Op::kucuk || kos->a[0].sabit() || s.b[0] != g) { printf("vektorlestirilemez (cikis testi i < n degil)\n"); continue; }
        u.iv = kos->a[0].r;
        Komut *phi = u.tanim[u.iv], *art = nullptr;
        if (phi->op != Op::phi) { printf("vektorlestirilemez (sayac bir phi degil)\n"); continue; }
        Isl bas; bool tek_bas = phi->a.size() == 2;
        for (size_t j = 0; j < phi->a.size(); j++) {
            if (phi->b[j] == g) { if (!phi->a[j].sabit()) art = u.tanim[phi->a[j].r]; }
            else bas = phi->a[j];
        }
        tek_bas &= bas.sabit() || u.param_adi.count(bas.r);
        if (!tek_bas || !art || art->op != Op::topla || !(art->a[1] == Isl::S(1))) { printf("vektorlestirilemez (sayac 1'er artmiyor)\n"); continue; }
        std::string n = u.skaler(kos->a[1]);
        /* 2. govde: tek saklama, a[i] = ifade */
        Komut *sakla = nullptr; bool baska = false;
        for (auto &k : g->k) {
            if (k.op == Op::sakla) { baska |= sakla != nullptr; sakla = &k; }
            else if (k.op == Op::cagir || k.op == Op::blokkopya || k.op == Op::sifirla) baska = true;
        }
        if (!sakla || baska || sakla->tip != IT::i32 || u.dizi(sakla->a[0]).empty()) { printf("vektorlestirilemez (govde tek bir a[i] = ... saklamasi degil)\n"); continue; }
        if (!u.uygun(sakla->a[1], L->govde, blogu)) { printf("vektorlestirilemez (%s)\n", u.neden.c_str()); continue; }
        std::string hedef = u.dizi(sakla->a[0]);
        /* 3. bagimlilik: hedef dizi baska bir diziyle ortusurse vektor govde yanlis olur: calisma zamaninda denetle */
        std::vector<std::string> denetim;
        for (auto &o : u.okunan)
            if (o != hedef) denetim.push_back("(" + hedef + " + " + n + " <= " + o + " || " + o + " + " + n + " <= " + hedef + ")");
        std::string v = u.vektor(sakla->a[1]);
        printf("vektorlestirildi\n");
        printf("void %s_vek(", f.s->ad);
        for (Param *p = f.s->tip->paramlar; p; p = p->sonraki) {
            std::string t = tip_metni(p->tip);
            printf("%s%s%s%s", p == f.s->tip->paramlar ? "" : ", ", t.c_str(), t.back() == '*' ? "" : " ", p->ad);
        }
        printf(") {\n    int i = %s;\n", u.skaler(bas).c_str());
        std::string kosul;
        for (auto &x : denetim) kosul += (kosul.empty() ? "" : " && ") + x;
        std::string ic = "    ";
        if (!kosul.empty()) { printf("    if (%s) {   /* diziler ortusmuyor */\n", kosul.c_str()); ic = "        "; }
        printf("%sfor (; i + 4 <= %s; i += 4) {\n", ic.c_str(), n.c_str());
        for (auto &x : u.vsatir) printf("%s    %s\n", ic.c_str(), x.c_str());
        printf("%s    vst1q_s32(%s + i, %s);\n%s}\n", ic.c_str(), hedef.c_str(), v.c_str(), ic.c_str());
        if (!kosul.empty()) printf("    }\n");
        printf("    for (; i < %s; i++) %s[i] = %s;   /* kalanlar (ve ortusme): skaler */\n}\n", n.c_str(), hedef.c_str(), u.skaler(sakla->a[1]).c_str());
    }
}
```

Tanıma Ders 16.15'in döngü analizini ve Ders 16.16'nın IV fikrini kullanıyor: sayaç bir φ, artırması `topla i, 1`, adresler `taban + i * 4` (ya da Ders 16.11'den sonra `i << 2`). İfade ağacı iki kez dolaşılıyor: bir kez skaler C ifadesi olarak (kalan turlar için), bir kez vektör kodu olarak. Değişmez bir değer (parametre ya da sabit) `vdupq_n_s32` ile dört şeride çoğaltılıyor. Hedef dizinin okunan her diziyle örtüşmediği çalışma zamanında denetleniyor.

```c
#include <stdio.h>
void topla(int *a, int *b, int *c, int n) {
    for (int i = 0; i < n; i++) a[i] = b[i] + c[i];
}
void karisik(int *a, int *b, int k, int n) {
    for (int i = 0; i < n; i++) a[i] = (b[i] * k + a[i]) ^ (b[i] << 2);
}
void onek(int *a, int n) {
    for (int i = 1; i < n; i++) a[i] = a[i - 1] + a[i];
}
int toplam(int *a, int n) {
    int s = 0;
    for (int i = 0; i < n; i++) s = s + a[i];
    return s;
}
int main(void) {
    int a[10], b[10], c[10];
    for (int i = 0; i < 10; i++) { b[i] = i; c[i] = 10 * i; a[i] = 1; }
    topla(a, b, c, 10);
    karisik(a, b, 3, 10);
    onek(a, 10);
    printf("%d\n", toplam(a, 10));
    return 0;
}
```

```text
$ ./minic -p=ssa,kopya,lvn,kopya -analiz=vektor ornekler/f16/vektor.c
topla: B1'deki dongu: vektorlestirildi
void topla_vek(int *a, int *b, int *c, int n) {
    int i = 0;
    if ((a + n <= b || b + n <= a) && (a + n <= c || c + n <= a)) {   /* diziler ortusmuyor */
        for (; i + 4 <= n; i += 4) {
            int32x4_t v2 = vld1q_s32(b + i);
            int32x4_t v3 = vld1q_s32(c + i);
            int32x4_t v1 = vaddq_s32(v2, v3);
            vst1q_s32(a + i, v1);
        }
    }
    for (; i < n; i++) a[i] = (b[i] + c[i]);   /* kalanlar (ve ortusme): skaler */
}
karisik: B1'deki dongu: vektorlestirildi
void karisik_vek(int *a, int *b, int k, int n) {
    int i = 0;
    if ((a + n <= b || b + n <= a)) {   /* diziler ortusmuyor */
        for (; i + 4 <= n; i += 4) {
            int32x4_t v4 = vld1q_s32(b + i);
            int32x4_t v5 = vdupq_n_s32(k);
            int32x4_t v3 = vmulq_s32(v4, v5);
            int32x4_t v6 = vld1q_s32(a + i);
            int32x4_t v2 = vaddq_s32(v3, v6);
            int32x4_t v7 = vshlq_n_s32(v4, 2);
            int32x4_t v1 = veorq_s32(v2, v7);
            vst1q_s32(a + i, v1);
        }
    }
    for (; i < n; i++) a[i] = (((b[i] * k) + a[i]) ^ (b[i] << 2));   /* kalanlar (ve ortusme): skaler */
}
onek: B1'deki dongu: vektorlestirilemez (a[i] bicimli olmayan okuma, dongu tasimali bagimlilik olabilir)
toplam: B1'deki dongu: vektorlestirilemez (govde tek bir a[i] = ... saklamasi degil)
main: B1'deki dongu: vektorlestirilemez (govde tek bir a[i] = ... saklamasi degil)
```

`topla` ve `karisik` vektörleştirildi. `karisik`'te `b[i]` iki kez okunuyor (`b[i] * k` ve `b[i] << 2`); boru hattındaki `lvn` iki okumayı birleştirdi ve vektör kodda `v4` iki yerde kullanılıyor. `a[i]`'nin hem okunup hem yazılması sorun değil: aynı turun okuması ve yazması, uzaklık 0. Reddedilenler:

- **`onek`**: `a[i - 1]` okuması `a[i]` biçimli değil; bu Ders 16.18'deki uzaklık 1 akış bağımlılığı. Vektörleştiricimiz bağımlılık testi yapmıyor, yalnızca kanıtlayabildiği tek biçimi kabul ediyor ve bu yüzden sağduyulu.
- **`toplam`**: saklama yok, bir **indirgeme** (reduction): `s = s + a[i]`. İndirgemeler de vektörleştirilebilir: dört kısmi toplam tutulur, döngü sonunda toplanır. Ama toplamanın birleşme özelliği gerekiyor (sıra değişiyor); tamsayılarda doğru, kayan noktalı sayılarda değil, Clang bunu ancak `-ffast-math` ile yapıyor.
- **`main`**: ilklendirme döngüsünün gövdesinde üç saklama var.

## 3. Ölçüm

`karisik`'in skaler hali ile MiniC'nin ürettiği `karisik_vek`, 1000 elemanlı diziler üzerinde bir milyon kez:

```c
/* olc.c: MiniC'nin urettigi vektor kodu, skaler kod ve Clang'in kendi vektorlestirmesi (Ders 16.19). */
#include <arm_neon.h>
#include <stdio.h>
#include <time.h>

void karisik(int *a, int *b, int k, int n) {          /* ornekler/f16/vektor.c'deki fonksiyon */
    for (int i = 0; i < n; i++) a[i] = (b[i] * k + a[i]) ^ (b[i] << 2);
}
#include "uretilen.inc"                                 /* karisik_vek: minic -analiz=vektor ciktisi */

enum { N = 1000, TEKRAR = 1000000 };
int a[N + 8], b[N + 8];

static double simdi(void) { struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec + t.tv_nsec * 1e-9; }
static void olc(const char *ad, void (*f)(int *, int *, int, int)) {
    double en = 1e9;
    long toplam = 0;
    for (int r = 0; r < 5; r++) {
        for (int i = 0; i < N; i++) { a[i] = i; b[i] = 3 * i + 1; }
        double t = simdi();
        for (int j = 0; j < TEKRAR; j++) f(a, b, j & 7, N);
        t = simdi() - t;
        if (t < en) en = t;
        toplam = 0;
        for (int i = 0; i < N; i++) toplam += a[i];
    }
    printf("  %-10s %7.1f ms   (eleman basina %.2f ns, sonuc %ld)\n", ad, en * 1e3, en * 1e9 / ((double)N * TEKRAR), toplam);
}
int main(void) {
    olc("skaler", karisik);
    olc("MiniC", karisik_vek);
    /* ortusen diziler: b, a'nin bir eleman ilerisi. Vektor govde yanlis olurdu; denetim skalere dusmeli. */
    int x[20], y[20];
    for (int i = 0; i < 20; i++) x[i] = y[i] = i;
    karisik(x, x + 1, 3, 16);
    karisik_vek(y, y + 1, 3, 16);
    int ayni = 1;
    for (int i = 0; i < 20; i++) ayni &= x[i] == y[i];
    printf("  ortusen dizilerde sonuc ayni: %s\n", ayni ? "evet" : "hayir");
    return 0;
}
```

`uretilen.inc` yukarıdaki çıktının `karisik_vek` kısmı:

```text
$ ./minic -p=ssa,kopya,lvn,kopya -analiz=vektor -f=karisik ornekler/f16/vektor.c | sed 1d > uretilen.inc
(uretilen.inc yazildi)
$ clang -O2 -fno-vectorize -fno-slp-vectorize -o olc_skaler olc.c && ./olc_skaler
  skaler       446.6 ms   (eleman basina 0.45 ns, sonuc 175888375340)
  MiniC         92.4 ms   (eleman basina 0.09 ns, sonuc 175888375340)
  ortusen dizilerde sonuc ayni: evet
```

Clang'ın kendi vektörleştiricisi kapalıyken skaler döngü eleman başına 0,4 ns civarında, MiniC'nin ürettiği vektör kod 0,09 ns: dört kattan fazla hız. Örtüşen dizilerle (`b = a + 1`) yapılan son denetim, çalışma zamanı denetiminin skaler döngüye düşüp doğru sonucu verdiğini gösteriyor.

Clang'ın vektörleştiricisi açıkken:

```text
$ clang -O2 -Rpass=loop-vectorize -o olc_clang olc.c && ./olc_clang
olc.c:7:5: remark: vectorized loop (vectorization width: 4, interleaved count: 4) [-Rpass=loop-vectorize]
uretilen.inc:15:5: remark: vectorized loop (vectorization width: 4, interleaved count: 4) [-Rpass=loop-vectorize]
  skaler        60.2 ms   (eleman basina 0.06 ns, sonuc 175888375340)
  MiniC         92.4 ms   (eleman basina 0.09 ns, sonuc 175888375340)
  ortusen dizilerde sonuc ayni: evet
```

Bu derlemede "skaler" satırı artık Clang'ın kendi vektörleştirdiği `karisik`: eleman başına 0,06 ns, bizimkinden yüzde 30-35 kadar hızlı. Clang `karisik`'i 4 genişliğinde vektörleştirip **4 kez iç içe geçiriyor** (interleave count 4): her turda 16 eleman, dört bağımsız vektör zinciri. Bu, Ders 16.17'deki açmanın vektör kodla birleşimi: işlemcinin aynı anda birden çok vektör komutu çalıştırabilmesinden yararlanıyor. Bizim kodumuz turda yalnızca bir vektör işliyor ve aradaki fark bundan geliyor. (Clang bizim ürettiğimiz döngünün kalan kısmını da yeniden vektörleştirdi: `uretilen.inc`'e ait not.)

## 4. SLP vektörleştirme

Döngü olmadan da vektör paralelliği var: yan yana duran, aynı biçimli skaler işlemler. Larsen ve Amarasinghe'nin (2000) **süper kelime düzeyinde paralellik** (superword level parallelism, SLP) vektörleştiricisi bitişik bellek adreslerine yapılan saklamalardan başlayıp ifade ağaçlarını yukarı doğru eşleştiriyor; ağaçların her düzeyi aynı işlemse bir vektör işlemine birleşiyor:

```c
/* slp.c: dongu olmadan, yan yana duran ayni bicimli islemler (Ders 16.19). */
struct renk { int r, g, b, a; };
void karistir(struct renk *x, const struct renk *y, const struct renk *z) {
    x->r = (y->r + z->r) >> 1;
    x->g = (y->g + z->g) >> 1;
    x->b = (y->b + z->b) >> 1;
    x->a = (y->a + z->a) >> 1;
}
```

```text
$ clang -O2 -Rpass=slp-vectorizer -S -o - slp.c
slp.c:4:10: remark: Stores SLP vectorized with cost -15 and with tree size 6 [-Rpass=slp-vectorizer]
_karistir:                              ; @karistir
	ldr	q0, [x1]
	ldr	q1, [x2]
	shadd.4s	v0, v1, v0
	str	q0, [x0]
	ret
```

Dört satırlık C kodu dört komuta indi: iki 128 bitlik yükleme, bir `shadd.4s` ve bir saklama. `shadd` ("signed halving add") dört şeritte aynı anda (*x* + *y*) >> 1 hesaplıyor; ara toplamı taşırmadan, çünkü toplamı bir bit geniş tutuyor. C'de `y->r + z->r` taşarsa davranış tanımsız; derleyici taşmadığını varsayabildiği için daha geniş bir toplamla aynı sonucu veren bu komutu seçebiliyor (Ders 16.16'daki işaretli taşma özgürlüğünün bir başka kullanımı). Maliyet modeli dönüşümü −15 maliyetle, yani kârlı buldu.

## 5. Ne kadar otomatik

Derleyicinin vektörleştirmesi kırılgan. Bir işaretçinin örtüşüp örtüşmeyeceği bilinmiyorsa her çağrıda denetim, bir dallanma gövdede varsa maskeleme, bir fonksiyon çağrısı varsa hiç vektörleştirme. Ders 11'de elle intrinsic yazmamızın sebebi buydu: derleyici her zaman başaramıyor. Bu fazın gösterdiği ise derleyicinin neye ihtiyaç duyduğu: bağımlılık bilgisi (Ders 16.18), takma ad bilgisi (Ders 16.20), indüksiyon değişkenleri (Ders 16.16). C'nin `restrict` anahtar sözcüğü bu bilgiyi programcının vermesini sağlıyor; Faz 18 ve 19'da göreceğimiz alana özgü diller ve Halide ise bu bilgiyi baştan dilin kendisine koyuyor.

---

## Alıştırmalar

**1** – `uretilen.inc`'deki örtüşme denetimini silip `karisik_vek(y, y + 1, 3, 16)` çağrısını yeniden dene. Sonuç neden farklı? Hangi elemanlar yanlış?

**2** – Vektörleştiricimize `toplam` gibi indirgemeleri ekle: dört kısmi toplam tutan bir `int32x4_t`, döngü sonunda `vaddvq_s32` ile yatay toplam. `int` toplamada sıranın değişmesi neden sorun değil?

**3** – `karisik`'teki `k` her çağrıda farklı. `vdupq_n_s32(k)` döngünün içinde duruyor; derleyici (ya da sen) onu nereye taşımalı? Hangi derste gördüğümüz optimizasyon bu?

**4** – `slp.c`'deki struct'ı `{ int r, g, b; }` (üç alan) yapınca Clang ne yapıyor? `-Rpass=slp-vectorizer` ve `-Rpass-missed=slp-vectorizer` ile dene.

<details>
<summary>Cevaplar</summary>

**1** – Denetimi silinmiş kodla (`if (1)`) iki örtüşme denendiğinde: `b = a + 1` (`karisik_vek(y, y + 1, ...)`) için sonuç skalerle **aynı**: bu bir karşı bağımlılık, her turda okunan `b[i] = a[i+1]` henüz yazılmamış ve vektör kod da onu yazmadan önce okuyor. `b = a − 1` (`karisik_vek(y + 1, y, ...)`) için ise 16 elemanın 14'ü yanlış (`y[3]`'ten `y[16]`'ya): bu uzaklık 1 akış bağımlılığı. Skaler kodda *i*'inci tur, (*i*−1)'inci turun yeni yazdığı değeri okuyor; vektör kod dört elemanı birlikte, hepsinin eski değeriyle okuyor. (`y[2]`'nin doğru çıkması tesadüf: `a[0]`'ın yeni değeri eskisine eşit.) Denetimin `b = a + 1` durumunda da skalere düşmesi gereksiz ama zararsız; daha akıllı bir denetim örtüşmenin **yönüne** bakardı.

**2** – IR'daki tamsayı toplaması sarmalı (2³² modunda) ve modüler toplama birleşmeli ve değişmeli: kısmi toplamların hangi sırada toplandığı sonucu değiştirmez. (C'de işaretli taşma tanımsız ama taşmayan her sıralama aynı sonucu verir.) Kayan noktalı toplamada sıra yuvarlama hatalarını değiştirir.

**3** – Döngünün önüne: döngüde değişmez. Bu Ders 16.16'daki LICM. Clang bunu kendi kodunda yapıyor; bizim ürettiğimiz C kodunu derlerken de yapacaktır, ama üretici `vdup`'ı doğrudan döngüden önce yazabilirdi.

**4** – Clang 23 üç alanı ikiye bölüyor: `r` ve `g` 64 bitlik `d` yazmaçlarında `shadd.2s` ile birlikte, `b` skaler `add` ve kaydırmayla. Maliyet modeli bunu −5 maliyetle kârlı buluyor (dört alanlıda −15'ti). Struct'lara bir dolgu alanı eklemek (dördüncü bir `int`) tek bir 128 bitlik işlem sağlıyor; grafik kodunda RGBA'nın yaygın olmasının bir sebebi bu.

</details>

---

## Kaynaklar

- Samuel Larsen ve Saman Amarasinghe, "Exploiting Superword Level Parallelism with Multimedia Instruction Sets", PLDI 2000.
- Dorit Nuzman, Ira Rosen ve Ayal Zaks, "Auto-Vectorization of Interleaved Data for SIMD", PLDI 2006.
- Allen ve Kennedy, *Optimizing Compilers for Modern Architectures*, Bölüm 5 ("Enhancing Fine-Grained Parallelism").
- LLVM belgeleri, "Auto-Vectorization in LLVM": `llvm.org/docs/Vectorizers.html`.
- Arm, *Neon Intrinsics Reference*, `vld1q_s32`, `vaddq_s32`, `vdupq_n_s32`, `vshlq_n_s32`, `veorq_s32`.

**Sıradaki ders:** Takma ad analizi. İki işaretçinin aynı yeri gösterip gösteremeyeceği: tip tabanlı analiz, Andersen ve Steensgaard işaretçi analizleri, `restrict`.
