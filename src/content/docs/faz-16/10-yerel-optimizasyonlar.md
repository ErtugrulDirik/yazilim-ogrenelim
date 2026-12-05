---
title: "16.10 Yerel optimizasyonlar"
description: "Tek bir temel bloğun içinde yapılan üç optimizasyon: yorumlayıcıyla aynı aritmetik fonksiyonunu kullanan sabit katlama; Ders 12'deki yeniden yazma kurallarının bir tablo halinde cebirsel sadeleştirmeye dönüşmesi, SSA'da tanıma bakan kurallar ve tamsayı aritmetiğinin hangi kuralları geçersiz kıldığı; yerel değer numaralandırma (LVN): değer numaraları, değişmeli işlemler, yeniden tanımlanan yazmaçlar, bellek sürümleriyle yükleme ve saklama; geçişlerin sırasının sonucu nasıl değiştirdiği."
---

Analizler tamam; artık programı değiştirmeye başlıyoruz. Bu dersin üç optimizasyonu **yerel**: yalnızca bir temel bloğun içine bakıyorlar. Bir bloğun komutları her zaman sırayla ve birlikte çalıştığı için (Ders 16.3) hiçbir veri akışı analizi gerekmiyor: blok baştan sona bir kez dolaşılıyor. Hepsi aynı yöntemle çalışıyor: bir komutun sonucunun başka bir yoldan zaten bilindiğini görünce komutu `h = kopya değer`e çeviriyor. Kopyaların kullanımlara yayılması ve geride kalan ölü kopyaların silinmesi ayrı geçişlerin işi (Ders 16.9 ve 16.13).

Dersin örneği:

```c
#include <stdio.h>
int a[100];
int f(int x, int y) {
    int k = 4 * 25 + 1;
    int p = x * 1 + 0;
    int q = (x + y) * (x + y);
    int r = (y + x) - k;
    a[x] = q;
    int s = a[x] + a[x];
    int t = p - p;
    return q + r + s + t + (k - 101);
}
int main(void) { printf("%d\n", f(3, 4)); return 0; }
```

```text
$ ./minic -cfg -f=f ornekler/f16/yerel.c
fonk f(x, y)
B0:
    x = param 0
    y = param 1
    k = 101
    t1 = carp.i32 x, 1
    p = topla.i32 t1, 0
    t3 = topla.i32 x, y
    t4 = topla.i32 x, y
    q = carp.i32 t3, t4
    t6 = topla.i32 y, x
    r = cikar.i32 t6, k
    t8 = global @a
    t9 = carp.i64 x, 4
    t10 = topla.ptr t8, t9
    sakla.i32 [t10], q
    t11 = global @a
    t12 = carp.i64 x, 4
    t13 = topla.ptr t11, t12
    t14 = yukle.i32 [t13]
    t15 = global @a
    t16 = carp.i64 x, 4
    t17 = topla.ptr t15, t16
    t18 = yukle.i32 [t17]
    s = topla.i32 t14, t18
    t = cikar.i32 p, p
    t21 = topla.i32 q, r
    t22 = topla.i32 t21, s
    t23 = topla.i32 t22, t
    t24 = cikar.i32 k, 101
    t25 = topla.i32 t23, t24
    don t25
B1:
```

`k = 4 * 25 + 1` zaten `k = 101` olarak geldi: Faz 15'te ön yüz sabit ifadeleri katlıyordu. Ama `k - 101`, `x * 1 + 0`, `p - p`, iki kez hesaplanan `x + y` ve üç kez hesaplanan `&a[x]` duruyor.

---

## 1. Sabit katlama

Bütün işlenenleri sabit olan bir komutu derleme zamanında hesaplamak. Tek kural: sonuç, çalışma zamanında hesaplanacak olanla **bit bit aynı** olmalı. Ders 15.19'dan beri yorumlayıcı, sanal makine ve sabit katlama aynı `aritmetik()` fonksiyonunu kullanıyor; IR'ın katlaması da onu çağırıyor:

```cpp
/* ---- 1. sabit katlama: yorumlayicinin kullandigi aritmetik() ile, derleme zamaninda ---- */
bool katlanabilir_mi(Op o) {
    return ikili_mi(o) || o == Op::neg || o == Op::tumle || o == Op::degil || o == Op::donustur || o == Op::kopya;
}
bool katla(const Komut &k, const int64_t *x, int64_t &r) {
    Tip *t = c_tipi(k.tip);
    switch (k.op) {
    case Op::kopya: r = x[0]; return true;
    case Op::neg: r = donustur((int64_t)(0 - (uint64_t)x[0]), t); return true;
    case Op::tumle: r = donustur(~x[0], t); return true;
    case Op::degil: r = !x[0]; return true;
    case Op::donustur: r = donustur(x[0], t); return true;
    default: {
        if (!ikili_mi(k.op)) return false;
        bool sb;
        r = aritmetik(op_islec(k.op), x[0], x[1], t, &sb);
        return !sb;                              /* 1/0 katlanmaz: calisma zamaninda hata versin */
    }
    }
}

static void kopyaya_cevir(Komut &k, Isl v) {
    k.op = Op::kopya; k.a = {v}; k.b.clear(); k.f = nullptr;
}

int sabit_katla(Fonksiyon &f) {
    int n = 0;
    for (auto &b : f.bloklar)
        for (auto &k : b->k) {
            if (!katlanabilir_mi(k.op) || k.op == Op::kopya) continue;
            int64_t x[2]; bool hepsi = true;
            for (size_t j = 0; j < k.a.size(); j++) { hepsi &= k.a[j].sabit(); x[j] = k.a[j].s; }
            int64_t r;
            if (!hepsi || !katla(k, x, r)) continue;
            if (gecis_izi) fprintf(stderr, "  katla: %-30s -> %lld\n", komut_yaz(f, k).c_str(), (long long)r);
            kopyaya_cevir(k, Isl::S(r));
            n++;
        }
    return n;
}
```

`katla` sıfıra bölmeyi katlamıyor: `1 / 0` derleme zamanında bir hata değil, çalışma zamanında bir hata (C'de tanımsız davranış). Derleyicinin işi programın anlamını korumak; bölme hatasını derleme zamanına taşımak ya da sessizce bir değerle değiştirmek bu anlamı değiştirirdi. Clang bu durumda uyarı verip (`-Wdivision-by-zero`) komutu yerinde bırakıyor.

Katlamanın bir de gizli tehlikesi var: **çapraz derleme**. Derleyicinin çalıştığı makine ile programın çalışacağı makinenin aritmetiği farklı olabilir (bir 64 bitlik makinede 32 bitlik bir hedef için derlemek). Bu yüzden katlama, derleyicinin kendi `int`'ini değil, hedefin aritmetiğini taklit etmeli; bizim `aritmetik()`'imiz değerleri her zaman hedef tipin genişliğine (`donustur`) indiriyor.

## 2. Cebirsel sadeleştirme

Ders 12'de bir ifadeyi kurallarla yeniden yazan bir sistem kurmuştuk: *x* + 0 → *x*, *x* · 1 → *x*, ... Derleyicide aynı kurallar bir tabloda:

```cpp
/* ---- 2. cebirsel sadelestirme: Ders 12'deki yeniden yazma kurallari, bir tablo halinde ---- */
static int64_t hepsi_bir(IT t) { return t == IT::u32 ? 0xFFFFFFFFll : -1; }
static bool degerli(const Isl &i, int64_t v) { return i.sabit() && i.s == v; }
static bool degismeli(Op o) {
    return o == Op::topla || o == Op::carp || o == Op::ve || o == Op::veya || o == Op::xveya || o == Op::esit || o == Op::esitd;
}

struct Kural {
    const char *ad;
    std::function<bool(Fonksiyon &, Komut &, const std::map<int, Komut *> &)> uygula;
};

static const std::vector<Kural> &kurallar() {
    using T = std::map<int, Komut *>;
    static const std::vector<Kural> K = {
        {"x + 0 -> x", [](Fonksiyon &, Komut &k, const T &) {
             if (k.op != Op::topla || !degerli(k.a[1], 0)) return false;
             kopyaya_cevir(k, k.a[0]); return true; }},
        {"x - 0 -> x", [](Fonksiyon &, Komut &k, const T &) {
             if (k.op != Op::cikar || !degerli(k.a[1], 0)) return false;
             kopyaya_cevir(k, k.a[0]); return true; }},
        {"x * 1 -> x", [](Fonksiyon &, Komut &k, const T &) {
             if (k.op != Op::carp || !degerli(k.a[1], 1)) return false;
             kopyaya_cevir(k, k.a[0]); return true; }},
        {"x * 0 -> 0", [](Fonksiyon &, Komut &k, const T &) {
             if (k.op != Op::carp || !degerli(k.a[1], 0)) return false;
             kopyaya_cevir(k, Isl::S(0)); return true; }},
        {"x * -1 -> -x", [](Fonksiyon &, Komut &k, const T &) {
             if (k.op != Op::carp || !degerli(k.a[1], -1) || k.tip == IT::u32) return false;
             k.op = Op::neg; k.a.pop_back(); return true; }},
        {"x / 1 -> x", [](Fonksiyon &, Komut &k, const T &) {
             if (k.op != Op::bol || !degerli(k.a[1], 1)) return false;
             kopyaya_cevir(k, k.a[0]); return true; }},
        {"x % 1 -> 0", [](Fonksiyon &, Komut &k, const T &) {
             if (k.op != Op::mod || !degerli(k.a[1], 1)) return false;
             kopyaya_cevir(k, Isl::S(0)); return true; }},
        {"x & 0 -> 0", [](Fonksiyon &, Komut &k, const T &) {
             if (k.op != Op::ve || !degerli(k.a[1], 0)) return false;
             kopyaya_cevir(k, Isl::S(0)); return true; }},
        {"x & 11..1 -> x", [](Fonksiyon &, Komut &k, const T &) {
             if (k.op != Op::ve || !degerli(k.a[1], hepsi_bir(k.tip))) return false;
             kopyaya_cevir(k, k.a[0]); return true; }},
        {"x | 0, x ^ 0, x << 0, x >> 0 -> x", [](Fonksiyon &, Komut &k, const T &) {
             if ((k.op != Op::veya && k.op != Op::xveya && k.op != Op::sola && k.op != Op::saga) || !degerli(k.a[1], 0)) return false;
             kopyaya_cevir(k, k.a[0]); return true; }},
        {"x & x, x | x -> x", [](Fonksiyon &, Komut &k, const T &) {
             if ((k.op != Op::ve && k.op != Op::veya) || k.a[0].sabit() || !(k.a[0] == k.a[1])) return false;
             kopyaya_cevir(k, k.a[0]); return true; }},
        {"x - x, x ^ x -> 0", [](Fonksiyon &, Komut &k, const T &) {
             if ((k.op != Op::cikar && k.op != Op::xveya) || k.a[0].sabit() || !(k.a[0] == k.a[1])) return false;
             kopyaya_cevir(k, Isl::S(0)); return true; }},
        {"x == x, x <= x, x >= x -> 1", [](Fonksiyon &, Komut &k, const T &) {
             if ((k.op != Op::esit && k.op != Op::ke && k.op != Op::be) || k.a[0].sabit() || !(k.a[0] == k.a[1])) return false;
             kopyaya_cevir(k, Isl::S(1)); return true; }},
        {"x != x, x < x, x > x -> 0", [](Fonksiyon &, Komut &k, const T &) {
             if ((k.op != Op::esitd && k.op != Op::kucuk && k.op != Op::buyuk) || k.a[0].sabit() || !(k.a[0] == k.a[1])) return false;
             kopyaya_cevir(k, Isl::S(0)); return true; }},
    };
    return K;
}
/* tanima bakan kurallar: yalnizca SSA'da guvenli (x'in tanimi tek ve her yerde ayni) */
static const std::vector<Kural> &tanim_kurallari() {
    using T = std::map<int, Komut *>;
    static const std::vector<Kural> K = {
        {"-(-x) -> x, ~(~x) -> x", [](Fonksiyon &, Komut &k, const T &tanim) {
             if ((k.op != Op::neg && k.op != Op::tumle) || k.a[0].sabit() || !tanim.count(k.a[0].r)) return false;
             Komut *d = tanim.at(k.a[0].r);
             if (d->op != k.op || d->tip != k.tip) return false;
             kopyaya_cevir(k, d->a[0]); return true; }},
        {"!(a < b) -> a >= b", [](Fonksiyon &, Komut &k, const T &tanim) {
             if (k.op != Op::degil || k.a[0].sabit() || !tanim.count(k.a[0].r)) return false;
             Komut *d = tanim.at(k.a[0].r);
             if (!karsilastirma_mi(d->op)) return false;
             static const std::map<Op, Op> ters = {{Op::esit, Op::esitd}, {Op::esitd, Op::esit}, {Op::kucuk, Op::be},
                                                   {Op::be, Op::kucuk}, {Op::buyuk, Op::ke}, {Op::ke, Op::buyuk}};
             k.op = ters.at(d->op); k.tip = d->tip; k.a = d->a; return true; }},
        {"(x + c1) + c2 -> x + (c1 + c2)", [](Fonksiyon &, Komut &k, const T &tanim) {
             if ((k.op != Op::topla && k.op != Op::cikar) || !k.a[1].sabit() || k.a[0].sabit() || !tanim.count(k.a[0].r)) return false;
             Komut *d = tanim.at(k.a[0].r);
             if ((d->op != Op::topla && d->op != Op::cikar) || d->tip != k.tip || !d->a[1].sabit()) return false;
             int64_t c1 = d->op == Op::topla ? d->a[1].s : -d->a[1].s, c2 = k.op == Op::topla ? k.a[1].s : -k.a[1].s;
             k.op = Op::topla; k.a = {d->a[0], Isl::S((int64_t)((uint64_t)c1 + (uint64_t)c2))}; return true; }},
    };
    return K;
}

int cebir(Fonksiyon &f) {
    std::map<int, Komut *> tanim;
    if (f.ssa)
        for (auto &b : f.bloklar) for (auto &k : b->k) if (k.h >= 0) tanim[k.h] = &k;
    int n = 0;
    for (auto &b : f.bloklar)
        for (auto &k : b->k) {
            if (degismeli(k.op) && k.a[0].sabit() && !k.a[1].sabit()) std::swap(k.a[0], k.a[1]);   /* sabit saga */
            std::vector<const Kural *> uygun;
            for (auto &kr : kurallar()) uygun.push_back(&kr);
            if (f.ssa) for (auto &kr : tanim_kurallari()) uygun.push_back(&kr);
            for (const Kural *kp : uygun) {
                const Kural &kural = *kp;
                std::string once = gecis_izi ? komut_yaz(f, k) : "";
                if (!kural.uygula(f, k, tanim)) continue;
                if (gecis_izi) fprintf(stderr, "  %-32s %-28s => %s\n", kural.ad, once.c_str(), komut_yaz(f, k).c_str());
                n++;
                break;
            }
        }
    return n;
}
```

Birkaç noktası var:

- **Sabit sağa.** Değişmeli işlemlerde (`topla`, `carp`, `ve`...) sabit işlen sola gelmişse sağa alınıyor. Böylece her kural yalnızca `x op c` biçimini denemek zorunda; Ders 16.14'teki değer numaralandırma da `3 + x` ile `x + 3`'ü aynı görüyor.
- **Tamsayı cebiri gerçek sayılarınki değil.** `x * 0 → 0` ve `x - x → 0` tamsayılarda her zaman doğru. `(x + c1) + c2 → x + (c1 + c2)` de doğru, çünkü IR'daki toplama sarmalı (taşma 2⁶⁴ ya da 2³² modunda): birleşme özelliği modüler aritmetikte geçerli. Ama `x / 2 * 2 → x` yanlış (tamsayı bölme kalanı atar), `x * 2 / 2 → x` de yanlış (çarpma taşabilir). Kayan noktalı sayılarda ise `x + 0 → x` bile yanlış: `-0.0 + 0.0 = +0.0`. Clang bu yüzden kayan noktalı sadeleştirmelerin çoğunu ancak `-ffast-math` ile yapar.
- **Tanıma bakan kurallar.** `-(-x) → x` için `x`'in bir `neg`'in sonucu olduğunu bilmek gerekiyor; `!(a < b) → a >= b` için `degil`'in işleneninin bir karşılaştırma olduğunu. SSA'da her yazmacın tek tanımı olduğu için bu bilgi kesin; SSA olmayan kodda tanım ile kullanım arasında yazmaç yeniden tanımlanmış olabilir. İkinci tablo bu yüzden yalnızca SSA'da kullanılıyor.

## 3. Yerel değer numaralandırma

Ders 16.6'da kullanılabilir ifadelerin adlara takıldığını görmüştük: `topla a, t6` ile `topla a, t10` farklı ifadeler sayılıyordu, oysa `t6` ile `t10` aynı değerdi. **Değer numaralandırma** (value numbering) adlara değil değerlere bakıyor: her farklı değere bir numara veriyor ve bir ifadeyi işlemi ve işlenenlerinin **numaralarıyla** tanıyor.

1. Her işlenene bir değer numarası ver (ilk kez görülen bir yazmaç ya da sabit yeni bir numara alır).
2. Komutun anahtarı: (işlem, tip, işlenen numaraları). Değişmeli işlemlerde numaralar sıralanıyor.
3. Anahtar tabloda varsa, bu değer zaten hesaplanmış: komut, o değeri tutan yazmacın kopyasına dönüşüyor. Yoksa yeni bir numara alıp tabloya giriyor.

```cpp
/* ---- 3. yerel deger numaralandirma: her blokta, ayni degeri hesaplayan ikinci komutu bul ---- */
int lvn(Fonksiyon &f) {
    int degisen = 0;
    for (auto &bp : f.bloklar) {
        int sonraki = 0, bellek_surumu = 0;
        std::map<int, int> yazmac_dn;                 /* yazmac -> deger numarasi */
        std::map<int64_t, int> sabit_dn;
        std::map<int, int64_t> dn_sabit;              /* sabit olan deger numaralari */
        std::map<int, int> tutan;                     /* deger numarasi -> o degeri tutan yazmac */
        std::map<std::tuple<int, int, int, int, int64_t>, int> tablo;   /* (op, tip, dn1, dn2, ek) -> dn */
        auto dn = [&](const Isl &i) {
            if (i.sabit()) {
                if (!sabit_dn.count(i.s)) { sabit_dn[i.s] = sonraki; dn_sabit[sonraki++] = i.s; }
                return sabit_dn[i.s];
            }
            if (!yazmac_dn.count(i.r)) { yazmac_dn[i.r] = sonraki; tutan[sonraki++] = i.r; }
            return yazmac_dn[i.r];
        };
        auto tanimla = [&](int h, int d) {           /* h artik d'yi tutuyor; eski degerini tutmuyor */
            if (yazmac_dn.count(h) && tutan.count(yazmac_dn[h]) && tutan[yazmac_dn[h]] == h) tutan.erase(yazmac_dn[h]);
            yazmac_dn[h] = d;
            if (!tutan.count(d) && !dn_sabit.count(d)) tutan[d] = h;
        };
        for (auto &k : bp->k) {
            /* islenenler: sabit oldugu bilinenleri sabitle degistir */
            if (k.op != Op::phi)
                for (auto &i : k.a)
                    if (!i.sabit() && yazmac_dn.count(i.r) && dn_sabit.count(yazmac_dn[i.r])) i = Isl::S(dn_sabit[yazmac_dn[i.r]]);
            if (k.op == Op::sakla || k.op == Op::blokkopya || k.op == Op::sifirla || k.op == Op::cagir) {
                bellek_surumu++;                      /* bellek degisti: eski yuklemeler gecersiz */
                if (k.op == Op::sakla)               /* sakladigimiz degeri hemen geri yuklersek ayni deger */
                    tablo[{(int)Op::yukle, (int)k.tip, dn(k.a[0]), -1, bellek_surumu}] = dn(k.a[1]);
            }
            if (k.h < 0) continue;
            if (k.op == Op::kopya) { tanimla(k.h, dn(k.a[0])); continue; }
            bool hesap = katlanabilir_mi(k.op) || k.op == Op::yukle || k.op == Op::global || k.op == Op::cerceve;
            if (!hesap) { tanimla(k.h, sonraki++); continue; }
            /* sabit katlama */
            if (katlanabilir_mi(k.op)) {
                int64_t x[2]; bool hepsi = true;
                for (size_t j = 0; j < k.a.size(); j++) { hepsi &= k.a[j].sabit(); x[j] = k.a[j].s; }
                int64_t r;
                if (hepsi && katla(k, x, r)) { kopyaya_cevir(k, Isl::S(r)); degisen++; tanimla(k.h, dn(Isl::S(r))); continue; }
            }
            int d1 = k.a.size() > 0 ? dn(k.a[0]) : -1, d2 = k.a.size() > 1 ? dn(k.a[1]) : -1;
            if (degismeli(k.op) && d1 > d2) std::swap(d1, d2);
            int64_t ek = k.op == Op::yukle ? bellek_surumu : k.k;
            auto anahtar = std::make_tuple((int)k.op, (int)k.tip, d1, d2, ek);
            auto it = tablo.find(anahtar);
            if (it != tablo.end() && (dn_sabit.count(it->second) || tutan.count(it->second))) {
                Isl v = dn_sabit.count(it->second) ? Isl::S(dn_sabit[it->second]) : Isl::Y(tutan[it->second]);
                if (gecis_izi) fprintf(stderr, "  lvn B%d: %-30s -> %s\n", bp->no, komut_yaz(f, k).c_str(), isl_yaz(f, v).c_str());
                kopyaya_cevir(k, v);
                degisen++;
                tanimla(k.h, it->second);
            } else {
                int d = sonraki++;
                tablo[anahtar] = d;
                tanimla(k.h, d);
            }
        }
    }
    return degisen;
}
```

İki incelik:

- **Yeniden tanımlanan yazmaçlar.** SSA olmayan kodda `x = a + b; x = 5; y = a + b;` olabilir: üçüncü komut anahtarı tabloda bulur, ama değeri tutan `x` artık o değeri tutmuyor. `tutan` eşlemesi her değer numarası için onu **hâlâ** tutan bir yazmacı izliyor; bir yazmaç yeniden tanımlanınca eski değerinin tutucusu olmaktan çıkıyor. SSA'da bu sorun hiç yok.
- **Bellek.** İki `yukle [p]` aynı değeri okur mu? Aralarında bir `sakla` ya da bir çağrı yoksa evet. Her bellek yazımı bir **bellek sürümü** sayacını artırıyor ve yüklemelerin anahtarına sürüm de giriyor: araya yazım girmişse anahtar farklı. Bir `sakla [p], v`'den hemen sonra `yukle [p]`'nin değeri de `v`'dir; tabloya bu bilgi saklama sırasında ekleniyor (saklamadan yüklemeye iletim, store-to-load forwarding). Hangi saklamanın hangi yüklemeyi gerçekten etkileyebileceğini bilmek için takma ad analizi gerekir (Ders 16.20); burada her saklama her yüklemeyi geçersiz sayıyor.

## 4. Üçü birlikte

```text
$ ./minic -iz -p=ssa,lvn,cebir,kopya -f=f ornekler/f16/yerel.c
  f: 0 phi
  main: 0 phi
[ssa: 0 degisiklik]
  lvn B0: t4 = topla.i32 x.1, y.1        -> t3
  lvn B0: t6 = topla.i32 y.1, x.1        -> t3
  lvn B0: t11 = global @a                -> t8
  lvn B0: t12 = carp.i64 x.1, 4          -> t9
  lvn B0: t13 = topla.ptr t11, t12       -> t10
  lvn B0: t14 = yukle.i32 [t13]          -> q.1
  lvn B0: t15 = global @a                -> t8
  lvn B0: t16 = carp.i64 x.1, 4          -> t9
  lvn B0: t17 = topla.ptr t15, t16       -> t10
  lvn B0: t18 = yukle.i32 [t17]          -> q.1
[lvn: 11 degisiklik]
  x * 1 -> x                       t1 = carp.i32 x.1, 1         => t1 = x.1
  x + 0 -> x                       p.1 = topla.i32 t1, 0        => p.1 = t1
  x - x, x ^ x -> 0                t.1 = cikar.i32 p.1, p.1     => t.1 = 0
  x + 0 -> x                       t25 = topla.i32 t23, 0       => t25 = t23
[cebir: 4 degisiklik]
[kopya: 16 degisiklik]
    x.1 = param 0
    y.1 = param 1
    t3 = topla.i32 x.1, y.1
    q.1 = carp.i32 t3, t3
    r.1 = cikar.i32 t3, 101
    t8 = global @a
    t9 = carp.i64 x.1, 4
    t10 = topla.ptr t8, t9
    sakla.i32 [t10], q.1
    s.1 = topla.i32 q.1, q.1
    t21 = topla.i32 q.1, r.1
    t22 = topla.i32 t21, s.1
    t23 = topla.i32 t22, 0
    don t23
```

LVN'nin bulduğu on komut:

- `t4 = x + y` ve `t6 = y + x`, `t3`'le aynı: değişmeli işlemde numaralar sıralandığı için `y + x` de tanındı.
- Üç `&a[x]` hesabının ikisi (`global`, `carp`, `topla.ptr` üçlüleri) ilkinin aynısı.
- `t14 = a[x]` ve `t18 = a[x]`: `a[x] = q`'dan hemen sonra ve arada başka yazım yok: ikisi de `q.1`. Program `a[x]`'i hiç okumak zorunda değil.

On birinci değişiklik izde görünmüyor: `k - 101`, `k` sabit 101 olduğu için LVN içinde katlandı (`t24 = 0`).

Ardından cebir dört kural uyguladı: `x * 1`, `t1 + 0`, `p - p` ve `t23 + 0`. Kopya yayma ile ölü kod silme (Ders 16.13) birkaç tur dönünce fonksiyon şuna iniyor:

```text
$ ./minic -p=ssa,lvn,cebir,kopya,lvn,cebir,kopya,dce -f=f ornekler/f16/yerel.c
fonk f(x, y)
B0:
    x.1 = param 0
    y.1 = param 1
    t3 = topla.i32 x.1, y.1
    q.1 = carp.i32 t3, t3
    r.1 = cikar.i32 t3, 101
    t8 = global @a
    t9 = carp.i64 x.1, 4
    t10 = topla.ptr t8, t9
    sakla.i32 [t10], q.1
    s.1 = topla.i32 q.1, q.1
    t21 = topla.i32 q.1, r.1
    t22 = topla.i32 t21, s.1
    don t22
```

Otuz komuttan on üçe. Çalışma zamanında `a[x]` hiç okunmuyor; `a[x]`'e yazma ise duruyor, çünkü `a` global ve fonksiyondan sonra okunabilir.

## 5. Sıra önemli

Aynı geçişleri farklı sırada çalıştırınca farklı sonuçlar çıkıyor. Yukarıda `t23 + 0` ancak LVN `k - 101`'i 0'a çevirdikten sonra bir cebir kuralına uyuyor: cebir önce çalışsaydı `t23 + t24`'ü görür ve hiçbir şey yapamazdı. Tersine, cebirin `p - p → 0`'ı LVN'ye yeni bir sabit veriyor. Bu **geçiş sırası problemi** (phase ordering) derleyici tasarımının bilinen zorluklarından: her geçiş ötekine fırsat yaratıyor, ama bütün sıraları denemek mümkün değil. Pratik çözüm, ucuz geçişleri bir boru hattında birkaç kez tekrarlamak: LLVM 23'ün `-O2` boru hattında InstCombine (bizim cebirimizin büyük kardeşi) 9 kez geçiyor (`opt -passes='default<O2>' -print-pipeline-passes` ile görülebilir). Ders 16.22'deki boru hattı da `sccp` ve `gvn`'yi iki kez çalıştırıyor. Faz 19'da göreceğimiz eşitlik doygunluğu (equality saturation, `egg`) bu problemi başka bir yoldan, bütün yeniden yazmaları aynı anda bir e-grafta tutarak ele alıyor.

Kopyaları silmeden önce çalışan komut sayısı değişmiyor (her gereksiz komut yerine bir kopya var); asıl kazanç ancak kopya yayma ve ölü kod silmeyle görünür. Test programlarında:

```text
$ for t in testler/*.c; do ...; done   # ssa,kopya,cikis,birlestir ile ssa,lvn,cebir,kopya,dce,cikis,birlestir
testler/aritmetik.c         377      350
testler/bagli_liste.c      2245     2231
testler/dizgi.c             348      332
testler/isaretci.c          660      634
testler/kontrol.c           676      675
testler/ozyineleme.c     622850   585981
testler/struct.c            356      279
testler/vki.c              1356     1286
```

Kazanç `kontrol.c`'de tek bir komut, `struct.c`'de yüzde 22 (alan adresleri ve struct kopyaları aynı blokta tekrar tekrar hesaplanıyordu); hepsi aynı yönde. Yerel optimizasyonlar yalnızca bir bloğun içini görüyor. Bir sonraki büyük adım, aynı fikri bütün fonksiyona yaymak (Ders 16.14).

```text
$ EK_KIPLER="katla cebir lvn ssa,lvn,cebir,kopya,dce,cikis" ./test.sh
8 test gecti, 0 test kaldi
```

---

## Alıştırmalar

**1** – `cebir`'e `x * 2 → x + x` kuralını eklesek bir şey kazanır mıyız? Hangi makinede bu kural iyi, hangisinde kötü olabilir?

**2** – `x / 2 * 2 → x` kuralının yanlış olduğunu bir sayıyla göster. Hangi ek bilgiyle doğru olurdu?

**3** – LVN'de `sakla [p], 5; t = yukle [q]` için `t`'nin 5 olduğunu söyleyebilir miyiz? Hangi koşulda?

**4** – `yerel.c`'deki `a[x] = q; int s = a[x] + a[x];` satırlarında `a` global yerine bir parametre (`int *a`) olsaydı LVN aynı şeyi yapabilir miydi? Arada bir `printf` çağrısı olsaydı?

<details>
<summary>Cevaplar</summary>

**1** – Komut sayısı değişmez; çarpma ile toplamanın maliyeti farklıysa kazanç olur. Eski makinelerde çarpma pahalıydı. Bugünkü AArch64 ve x86-64'te tamsayı çarpması 3 çevrim gecikmeli, toplama 1; ama çarpmayı kaydırmaya (`x << 1`) çevirmek daha da iyi ve bu Ders 16.11'in gözetleme deliği kuralı. Bu tür hedefe bağlı tercihler yerel sadeleştirmede değil, maliyet modelini bilen geçişlerde yapılmalı.

**2** – *x* = 5: 5 / 2 = 2, 2 · 2 = 4 ≠ 5. *x*'in çift olduğu biliniyorsa (en düşük biti 0, örneğin `x = y << 1`'den geliyorsa) doğru olur; LLVM bu bilgiyi "known bits" analiziyle izler.

**3** – Ancak `p` ile `q`'nun aynı adresi gösterdiği **kesin** biliniyorsa. LVN'miz bunu yalnızca ikisi aynı değer numarasına sahipse biliyor. Farklı numaralı iki işaretçi aynı yeri gösterebilir de göstermeyebilir de; o zaman `t` bilinmiyor. Ama `sakla` bellek sürümünü artırdığı için `t`'yi daha önceki bir `yukle [q]`'yla da eşleyemiyoruz: güvenli tarafta kalıyoruz.

**4** – Parametre olsaydı da aynı: `t13`, `t10` ile aynı değer numarasını alır ve saklama ile yükleme aynı adresi kullanır. Araya bir `printf` girseydi hayır: her çağrı bellek sürümünü artırıyor, çünkü çağrılan fonksiyon `a`'nın gösterdiği yere yazabilir. `printf` aslında yazmaz (`%n` hariç), ama LVN'miz çağrılanı tanımıyor. Ders 16.20'deki takma ad analizi ve Ders 16.21'deki prosedürler arası bilgi bu tür sorulara daha iyi cevap veriyor.

</details>

---

## Kaynaklar

- Cooper ve Torczon, *Engineering a Compiler*, 3. baskı, Bölüm 8.4 ("Local Optimization"), özellikle 8.4.1 ("Local Value Numbering").
- John Cocke ve Jacob T. Schwartz, *Programming Languages and Their Compilers*, Courant Institute, 1970 (değer numaralandırmanın ilk tarifi).
- LLVM belgeleri, InstCombine geçişi: `llvm.org/docs/Passes.html#instcombine`.
- Max Willsey ve diğerleri, "egg: Fast and Extensible Equality Saturation", POPL 2021.

**Sıradaki ders:** Gözetleme deliği optimizasyonu. Ardışık komutlarda kalıp eşleme; Ders 5'teki bit hilelerinin (çarpma yerine kaydırma, sabite bölme yerine çarpma ve kaydırma) derleyici kuralı olarak eklenmesi.
