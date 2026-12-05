---
title: "16.20 Takma ad (alias) analizi"
description: "İki işaretçinin aynı belleği gösterip gösteremeyeceği sorusu ve optimizasyonları nasıl kilitlediği; soyut nesneler; tip tabanlı takma ad analizi ve C'nin katı takma ad kuralı; işaretçi analizini kısıtlarla tarif etmek; Andersen'in kapsama kısıtları ve iş listesi çözücüsü; Steensgaard'ın birleştir-bul ile eşitlik kısıtları; bütün program üzerinde iki analizin karşılaştırılması ve bağlama duyarsızlığın bedeli; Clang'da restrict ve -fno-strict-aliasing'in ürettiği koda etkisi."
---

Bu fazın birçok yerinde aynı engelle karşılaştık. LVN her saklamadan sonra bütün yüklemeleri unutuyordu (Ders 16.10), LICM hiçbir yüklemeyi döngüden çıkaramıyordu (Ders 16.16), vektörleştirici çalışma zamanında dizilerin örtüşüp örtüşmediğini denetlemek zorundaydı (Ders 16.19). Hepsinin sebebi tek: `sakla [p]` ile `yukle [q]` aynı yere mi erişiyor, bilmiyoruz. Bu soruya **takma ad analizi** (alias analysis) ya da **işaretçi analizi** (points-to analysis) cevap veriyor. Bu derste iki klasik işaretçi analizini bütün bir MiniC programı üzerinde yazıyoruz.

---

## 1. Soru

İki erişim için üç cevap var: **kesin takma ad** (must alias: her zaman aynı yer), **takma ad değil** (no alias: asla aynı yer değil) ve **olabilir** (may alias). Optimizasyonların çoğu "takma ad değil" cevabına ihtiyaç duyuyor: `*p = 1; x = *q;`'da `*q`'yu saklamadan önceye taşımak, iki erişimin asla aynı yeri göstermediğini bilmeyi gerektiriyor. Analiz bilmiyorsa "olabilir" demek zorunda; Ders 14.11'deki doğru yönde yanılma: "olabilir" her zaman güvenli, ama bir optimizasyonu engelliyor.

İşaretçi analizi her işaretçi için gösterebileceği **soyut nesnelerin** kümesini (points-to set) hesaplıyor. Bizim soyut nesnelerimiz:

- çerçevedeki her yuva (bir fonksiyonun `cerceve +ofset`'i),
- her global değişken (ve her dizgi sabiti),
- her `malloc` **çağrı yeri**: aynı satırdaki `malloc` bin kez çağrılsa da tek bir soyut nesne.

İki erişimin gösterebileceği kümeler kesişmiyorsa takma ad değiller.

## 2. Tipler

En ucuz bilgi tiplerden geliyor. C'nin **katı takma ad kuralı** (C11 6.5p7): bir nesneye yalnızca kendi tipinden (ya da `char` gibi birkaç istisnadan) bir lvalue ile erişilebilir. `int *p` ve `long *q` aynı nesneyi gösteremez; gösterirse program tanımsız davranıyor. Derleyici buna dayanarak **tip tabanlı takma ad analizi** (TBAA) yapıyor:

```c
/* restrict.c: takma ad bilgisinin uretilen koda etkisi (Ders 16.20). */
void ekle(int *a, int *b, int *c) {
    *a += *c;
    *b += *c;
}
void ekle_r(int *restrict a, int *restrict b, int *restrict c) {
    *a += *c;
    *b += *c;
}
int tip(int *p, long *q) {
    *p = 1;
    *q = 2;
    return *p;
}
```

```text
$ clang -O2 -S -o - restrict.c                          (tip)
_tip:                                   ; @tip
	mov	w8, #1                          ; =0x1
	str	w8, [x0]
	mov	w8, #2                          ; =0x2
	str	x8, [x1]
	mov	w0, #1                          ; =0x1
	ret
$ clang -O2 -fno-strict-aliasing -S -o - restrict.c     (tip)
_tip:                                   ; @tip
	mov	w8, #1                          ; =0x1
	str	w8, [x0]
	mov	w8, #2                          ; =0x2
	str	x8, [x1]
	ldr	w0, [x0]
	ret
```

Katı kuralla `*q = 2`'nin `*p`'yi değiştiremeyeceği biliniyor: `return *p` doğrudan `mov w0, #1`. `-fno-strict-aliasing` ile (Linux çekirdeği gibi tip dönüşümlerine dayanan kodlar bunu kullanıyor) Clang `*p`'yi bellekten yeniden okuyor (`ldr w0, [x0]`). MiniC IR'ında tipler yalnızca genişlik bildiği için (Ders 16.1) TBAA yok.

## 3. Kısıtlar

İşaretçi analizi programı dört tür **kısıta** çeviriyor (*pts*(*p*): *p*'nin gösterebildikleri):

| Komut | Kısıt |
| --- | --- |
| `p = &o` (`cerceve`, `global`, `malloc`) | *o* ∈ *pts*(*p*) |
| `p = q` (kopya, φ, `p = q + i`) | *pts*(*q*) ⊆ *pts*(*p*) |
| `p = *q` (`yukle`) | her *o* ∈ *pts*(*q*) için *pts*(*o*) ⊆ *pts*(*p*) |
| `*p = q` (`sakla`) | her *o* ∈ *pts*(*p*) için *pts*(*q*) ⊆ *pts*(*o*) |

İşaretçi aritmetiği (`p + i`) bir kopya gibi: işaretçi aynı nesnenin içinde kalıyor (alan duyarsız: `a[3]` ile `a[5]` aynı soyut nesne). Fonksiyon çağrıları argümanlardan parametrelere ve dönüş değerlerinden çağrının sonucuna kopyalar ekliyor: analiz **bütün program** üzerinde. Bir fonksiyonun bütün çağrıları tek bir parametre kümesinde buluşuyor: analiz **bağlama duyarsız**.

```cpp
/* ---- kisitlari_topla: IR'dan adres, kopya, yukleme ve saklama kisitlari ---- */
struct Kisitlar {
    std::vector<std::string> ad;                    /* dugumler: yazmaclar ve nesneler */
    std::map<std::pair<int, int>, int> yazmac;      /* (fonksiyon no, yazmac) -> dugum */
    std::map<std::string, int> nesne;
    std::vector<std::pair<int, int>> adres, kopya, yukle, sakla;   /* h = &o, h = a, h = *a, *a = v */
    int dugum(const std::string &s) { ad.push_back(s); return (int)ad.size() - 1; }
};

static Kisitlar kisitlari_topla(Program &p) {
    Kisitlar K;
    auto Y = [&](Fonksiyon &f, int r) {
        auto a = std::make_pair(f.s->no, r);
        if (!K.yazmac.count(a)) K.yazmac[a] = K.dugum(std::string(f.s->ad) + ":" + f.yazmac_adi(r));
        return K.yazmac[a];
    };
    auto N = [&](const std::string &s) {
        if (!K.nesne.count(s)) K.nesne[s] = K.dugum(s);
        return K.nesne[s];
    };
    std::map<int, std::vector<int>> param_dugum, donus_dugum;   /* fonksiyon -> parametreler, dondurulenler */
    for (auto &fp : p.fonk) {
        if (!fp) continue;
        Fonksiyon &f = *fp;
        for (auto &b : f.bloklar)
            for (auto &k : b->k) {
                if (k.op == Op::param) { auto &v = param_dugum[f.s->no]; if ((int)v.size() <= k.k) v.resize(k.k + 1, -1); v[k.k] = Y(f, k.h); }
                if (k.op == Op::don && !k.a[0].sabit()) donus_dugum[f.s->no].push_back(Y(f, k.a[0].r));
            }
    }
    for (auto &fp : p.fonk) {
        if (!fp) continue;
        Fonksiyon &f = *fp;
        for (auto &b : f.bloklar)
            for (auto &k : b->k) {
                switch (k.op) {
                case Op::cerceve: K.adres.push_back({Y(f, k.h), N(std::string(f.s->ad) + ".cerceve+" + std::to_string(k.k))}); break;
                case Op::global: {
                    std::string ad = k.ad;
                    if (ad[0] != '"') ad = ad.substr(0, ad.find('+'));   /* alan duyarsiz: global[3] = global */
                    K.adres.push_back({Y(f, k.h), N("@" + ad)});
                    break;
                }
                case Op::yukle: K.yukle.push_back({Y(f, k.h), Y(f, k.a[0].r)}); break;
                case Op::sakla:
                    if (!k.a[1].sabit() && !k.a[0].sabit()) K.sakla.push_back({Y(f, k.a[0].r), Y(f, k.a[1].r)});
                    break;
                case Op::blokkopya: {                /* *a = *b: ara bir dugumle */
                    if (k.a[0].sabit() || k.a[1].sabit()) break;
                    int t = K.dugum("blokkopya");
                    K.yukle.push_back({t, Y(f, k.a[1].r)});
                    K.sakla.push_back({Y(f, k.a[0].r), t});
                    break;
                }
                case Op::cagir:
                    if (k.f->tur == SM_YERLESIK) {
                        if (!strcmp(k.f->ad, "malloc") && k.h >= 0)
                            K.adres.push_back({Y(f, k.h), N("malloc@" + std::string(f.s->ad) + ":B" + std::to_string(b->no))});
                        break;
                    }
                    for (size_t j = 0; j < k.a.size(); j++) {
                        auto &v = param_dugum[k.f->no];
                        if (!k.a[j].sabit() && j < v.size() && v[j] >= 0) K.kopya.push_back({v[j], Y(f, k.a[j].r)});
                    }
                    if (k.h >= 0) for (int d : donus_dugum[k.f->no]) K.kopya.push_back({Y(f, k.h), d});
                    break;
                default:
                    if (k.h < 0 || karsilastirma_mi(k.op) || k.op == Op::param) break;
                    for (int u : kullanimlar(k)) K.kopya.push_back({Y(f, k.h), Y(f, u)});   /* kopya, phi, p + i, donustur */
                }
            }
    }
    return K;
}
```

## 4. Andersen

Andersen'in (1994) analizi kapsama kısıtlarını (⊆) doğrudan çözüyor. Kopya kısıtları bir graf: *q* → *p* kenarı "*q*'nun kümesi *p*'ye akar". Yükleme ve saklama kısıtları ise kümeler büyüdükçe **yeni kenarlar** ekliyor: *q*'nun kümesine yeni bir *o* girince, `p = *q` için *o* → *p* kenarı. Bir iş listesi değişen düğümleri işliyor (Ders 16.4'ün iş listesinin bir başka hali):

```cpp
/* ---- Andersen: is listesiyle kapsama kisitlari ---- */
static std::vector<std::set<int>> andersen(const Kisitlar &K) {
    int n = (int)K.ad.size();
    std::vector<std::set<int>> pts(n), kenar(n);    /* kenar a -> h: pts(h) >= pts(a) */
    std::vector<std::vector<int>> yukleyen(n), saklayan(n);   /* a uzerinden yukleme/saklama yapan kisitlar */
    for (auto [h, o] : K.adres) pts[h].insert(o);
    for (auto [h, a] : K.kopya) kenar[a].insert(h);
    for (size_t j = 0; j < K.yukle.size(); j++) yukleyen[K.yukle[j].second].push_back((int)j);
    for (size_t j = 0; j < K.sakla.size(); j++) saklayan[K.sakla[j].first].push_back((int)j);
    std::vector<int> is;
    for (int v = 0; v < n; v++) if (!pts[v].empty()) is.push_back(v);
    auto ekle_kenar = [&](int a, int h) { if (kenar[a].insert(h).second && !pts[a].empty()) is.push_back(a); };
    while (!is.empty()) {
        int v = is.back(); is.pop_back();
        for (int o : std::set<int>(pts[v])) {       /* h = *v ve *v = w, v'nin gosterdigi her o icin */
            for (int j : yukleyen[v]) ekle_kenar(o, K.yukle[j].first);
            for (int j : saklayan[v]) ekle_kenar(K.sakla[j].second, o);
        }
        for (int h : kenar[v]) {
            size_t once = pts[h].size();
            pts[h].insert(pts[v].begin(), pts[v].end());
            if (pts[h].size() != once) is.push_back(h);
        }
    }
    return pts;
}
```

En kötü durumda *O*(*n*³). Pratikte büyük programlarda yavaş; döngü (çevrim) birleştirme ve fark yayılımı gibi tekniklerle milyon satırlık programlara ölçekleniyor (Hardekopf ve Lin 2007).

## 5. Steensgaard

Steensgaard (1996) kapsamayı **eşitlikle** değiştiriyor: `p = q` "*p* ve *q* aynı şeyleri gösterir" demek. Böylece her düğümün tek bir "gösterdiği sınıf" var ve kısıtlar sınıfları **birleştiriyor**. Birleştir-bul (union-find, Ders 9) ile neredeyse doğrusal zaman:

```cpp
/* ---- Steensgaard: her dugumun tek bir "gosterdigi" sinifi; atamalar siniflari birlestirir ---- */
static std::vector<std::set<int>> steensgaard(const Kisitlar &K) {
    int n = (int)K.ad.size();
    std::vector<int> ata(n), gosterir(n, -1);
    for (int i = 0; i < n; i++) ata[i] = i;
    std::function<int(int)> bul = [&](int x) { return ata[x] == x ? x : ata[x] = bul(ata[x]); };
    std::function<void(int, int)> birlestir = [&](int a, int b) {
        a = bul(a); b = bul(b);
        if (a == b) return;
        ata[b] = a;
        int ga = gosterir[a], gb = gosterir[b];
        if (ga < 0) gosterir[a] = gb;
        else if (gb >= 0) birlestir(ga, gb);       /* ayni sinif, ayni gosterilen */
    };
    auto hedef = [&](int x) {                       /* x'in gosterdigi sinif (yoksa yeni bos bir sinif) */
        x = bul(x);
        if (gosterir[x] < 0) { ata.push_back((int)ata.size()); gosterir.push_back(-1); gosterir[x] = (int)ata.size() - 1; }
        return bul(gosterir[x]);
    };
    for (auto [h, o] : K.adres) birlestir(hedef(h), o);
    for (auto [h, a] : K.kopya) birlestir(hedef(h), hedef(a));
    for (auto [h, a] : K.yukle) birlestir(hedef(h), hedef(hedef(a)));
    for (auto [a, v] : K.sakla) birlestir(hedef(hedef(a)), hedef(v));
    std::vector<std::set<int>> pts(n);
    for (int v = 0; v < n; v++) {
        int g = gosterir[bul(v)];
        if (g < 0) continue;
        for (auto &[s, o] : K.nesne) if (bul(o) == bul(g)) pts[v].insert(o);
    }
    return pts;
}

void takma_yaz(Program &p) {
    Kisitlar K = kisitlari_topla(p);
    auto A = andersen(K), S = steensgaard(K);
    printf("kisitlar: %zu adres, %zu kopya, %zu yukleme, %zu saklama; %zu soyut nesne\n",
           K.adres.size(), K.kopya.size(), K.yukle.size(), K.sakla.size(), K.nesne.size());
    auto yaz = [&](const std::set<int> &s) {
        std::string r = "{";
        for (int o : s) r += (r.size() > 1 ? ", " : "") + K.ad[o];
        return r + "}";
    };
    /* bellek erisimlerinin adresleri ve ikili takma ad sorgulari */
    for (auto &fp : p.fonk) {
        if (!fp) continue;
        Fonksiyon &f = *fp;
        std::vector<std::pair<int, bool>> erisim;   /* (adres dugumu, yazma mi) */
        std::set<int> yazilan;
        for (auto &b : f.bloklar)
            for (auto &k : b->k)
                if ((k.op == Op::yukle || k.op == Op::sakla) && !k.a[0].sabit()) {
                    int v = K.yazmac[{f.s->no, k.a[0].r}];
                    erisim.push_back({v, k.op == Op::sakla});
                    if (yazilan.insert(v).second)
                        printf("  %-22s Andersen %-34s Steensgaard %s\n", K.ad[v].c_str(), yaz(A[v]).c_str(), yaz(S[v]).c_str());
                }
        int cift = 0, a_ortak = 0, s_ortak = 0;
        for (size_t i = 0; i < erisim.size(); i++)
            for (size_t j = i + 1; j < erisim.size(); j++) {
                if (!erisim[i].second && !erisim[j].second) continue;   /* iki okuma birbirini etkilemez */
                cift++;
                auto kesisir = [](const std::set<int> &x, const std::set<int> &y) {
                    for (int o : x) if (y.count(o)) return true;
                    return false;
                };
                a_ortak += kesisir(A[erisim[i].first], A[erisim[j].first]);
                s_ortak += kesisir(S[erisim[i].first], S[erisim[j].first]);
            }
        if (cift) printf("  %s: %d erisim cifti (en az biri yazma); takma ad olabilir: Andersen %d, Steensgaard %d\n",
                         f.s->ad, cift, a_ortak, s_ortak);
    }
}
```

Bedeli kesinlik: bir kez birleştirilen iki sınıf bir daha ayrılmıyor. `p = &a; p = &b; q = &a;` Andersen'de *pts*(*q*) = {a}; Steensgaard'da *p*'nin sınıfı {a, b} ve *q* de aynı sınıfı gösterdiği için {a, b}.

## 6. Karşılaştırma

```c
#include <stdio.h>
#include <stdlib.h>
int sayac;
int a[4], b[4];
void yaz(int *p, int *q) {
    *p = 1;
    *q = 2;
    sayac = *p + *q;
}
int *sec(int *x, int *y, int k) { if (k) return x; return y; }
int main(void) {
    int *h = malloc(16);
    int *r = sec(a, b, 1);
    yaz(a, h);
    yaz(r, b);
    int *s = sec(h, h, 0);
    s[1] = 5;
    b[2] = a[2] + 1;
    printf("%d %d %d %d\n", sayac, a[0], b[0], h[1]);
    return 0;
}
```

```text
$ ./minic -analiz=takma ornekler/f16/takma.c
kisitlar: 12 adres, 21 kopya, 7 yukleme, 2 saklama; 5 soyut nesne
  yaz:p                  Andersen {malloc@main:B0, @a, @b}           Steensgaard {malloc@main:B0, @a, @b}
  yaz:q                  Andersen {malloc@main:B0, @b}               Steensgaard {malloc@main:B0, @a, @b}
  yaz:t1                 Andersen {@sayac}                           Steensgaard {@sayac}
  yaz: 9 erisim cifti (en az biri yazma); takma ad olabilir: Andersen 5, Steensgaard 5
  main:t8                Andersen {malloc@main:B0, @a, @b}           Steensgaard {malloc@main:B0, @a, @b}
  main:t12               Andersen {@a}                               Steensgaard {malloc@main:B0, @a, @b}
  main:t10               Andersen {@b}                               Steensgaard {malloc@main:B0, @a, @b}
  main:t16               Andersen {@sayac}                           Steensgaard {@sayac}
  main:t19               Andersen {@a}                               Steensgaard {malloc@main:B0, @a, @b}
  main:t22               Andersen {@b}                               Steensgaard {malloc@main:B0, @a, @b}
  main:t24               Andersen {malloc@main:B0}                   Steensgaard {malloc@main:B0, @a, @b}
  main: 11 erisim cifti (en az biri yazma); takma ad olabilir: Andersen 6, Steensgaard 9
```

Her satırda bir bellek erişiminin adres yazmacı ve iki analizin cevabı:

- **`yaz:p`** üç nesneyi gösterebiliyor: `@a` (birinci çağrı), `@b` ve `malloc` (ikinci çağrıdaki `r`, `sec`'in dönüş değeri). `sec` bağlama duyarsız analiz edildiği için dönüş değeri iki çağrının argümanlarını birleştiriyor: `sec(a, b, 1)` ile `sec(h, h, 0)`. Gerçekte birinci çağrı yalnızca `a` döndürüyor. Bağlama duyarlı bir analiz her çağrı yerini ayrı tutardı, ama maliyeti çağrı zincirleriyle üstel büyür.
- **`main:t12`** (`a[2]`'nin okunması) Andersen'de yalnızca `@a`, Steensgaard'da üç nesne. `main:t10` (`b[2]`'nin yazılması) için de öyle. Andersen bu ikisinin takma ad olmadığını kanıtlıyor; Steensgaard kanıtlayamıyor, çünkü `yaz`'ın `p` ve `q` parametreleri üzerinden `a`, `b` ve `malloc` nesnelerinin sınıfları birleşmişti.
- **Sayılar.** `main`'deki en az biri yazma olan 11 erişim çiftinden Andersen 6'sını, Steensgaard 9'unu "takma ad olabilir" sayıyor. Andersen'in fazladan "bağımsız" dediği her çift, bir LVN'nin unutmak zorunda olmadığı bir yükleme ya da LICM'in taşıyabileceği bir hesap.

## 7. restrict

Programcı bu bilgiyi doğrudan verebilir. C99'un `restrict` niteleyicisi bir işaretçinin, kapsamı boyunca gösterdiği nesneye **erişen tek yol** olduğunu söylüyor. Bölüm 2'deki dosyanın iki fonksiyonu:

```text
$ clang -O2 -S -o - restrict.c                    (ekle ve ekle_r)
_ekle:                                  ; @ekle
	ldr	w8, [x2]
	ldr	w9, [x0]
	add	w8, w9, w8
	str	w8, [x0]
	ldr	w8, [x2]
	ldr	w9, [x1]
	add	w8, w9, w8
	str	w8, [x1]
	ret
_ekle_r:                                ; @ekle_r
	ldr	w8, [x2]
	ldr	w9, [x0]
	add	w9, w9, w8
	str	w9, [x0]
	ldr	w9, [x1]
	add	w8, w9, w8
	str	w8, [x1]
	ret
```

`ekle`'de `*c` iki kez yükleniyor (`ldr w8, [x2]` iki kez): `*a += *c` saklaması `c`'nin gösterdiğini değiştirmiş olabilir (`a == c` ise). `restrict` ile Clang `*c`'yi bir kez yükleyip yazmaçta tutuyor: sekiz komut yerine yedi. Ders 16.19'daki vektörleştirmede `restrict`, çalışma zamanındaki örtüşme denetimini tamamen kaldırıyor. Bir söz olduğu unutulmamalı: `restrict` yanlışsa (iki `restrict` işaretçi aynı yeri gösteriyorsa) davranış tanımsız ve derleyicinin ürettiği kod sessizce yanlış sonuç verir. Fortran'ın dizilerinin varsayılan olarak takma adsız olması, onun sayısal hesapta C'den uzun süre hızlı kalmasının en bilinen sebeplerinden biri.

---

## Alıştırmalar

**1** – `takma.c`'de `int *s = sec(h, h, 0);` satırını `int *s = h;` yapınca `yaz:p`'nin kümesi değişir mi? Neden?

**2** – Steensgaard'ın birleştirmesini elle izle: `p = &a; q = &b; r = p; r = q;` için sonunda *pts*(*p*) nedir? Andersen'de?

**3** – Alan duyarsızlığın bedelini bir örnekle göster: `struct { int *x, *y; } s; s.x = &a; s.y = &b; *s.x = 1; t = *s.y;` için iki analiz `*s.x` ile `*s.y`'nin takma ad olmadığını kanıtlayabilir mi?

**4** – LVN'ye (Ders 16.10) Andersen'in sonucunu nasıl bağlarsın? `sakla [p]` bellek sürümünü artırmak yerine ne yapmalı?

<details>
<summary>Cevaplar</summary>

**1** – Andersen'de değişir: `yaz`'ın `p` parametresi hâlâ `a` (birinci çağrı) ve `r`'den (ikinci çağrı) besleniyor ve `r = sec(a, b, 1)`'in dönüş değeri `sec`'in iki parametresini birleştiriyor (`a`, `b`); ama `malloc` nesnesi artık `sec`'e hiç girmediği için `p`'nin kümesinden çıkıyor: {`@a`, `@b`}. Steensgaard'da değişmez: `yaz(a, h)` çağrısı `p` ile `q`'yu ayrı tutuyor ama `yaz(r, b)` ile `a`, `b` ve `malloc` sınıfları yine birleşiyor. `main`'de `s` artık doğrudan `h`; `s[1] = 5`'in adresi yalnızca `malloc`.

**2** – Steensgaard: `r = p` → *r*'nin sınıfı = *p*'ninki = {a}; `r = q` → *q*'nunkiyle birleşir: {a, b}. *p* aynı sınıfı gösterdiği için *pts*(*p*) = {a, b}. Andersen: *pts*(*p*) = {a}, *pts*(*r*) = {a, b}: kapsama yönlü, *r*'ye akan *p*'ye geri akmıyor.

**3** – Hayır. Alan duyarsız analizde `s` tek bir nesne; `s.x` ve `s.y`'ye saklanan iki işaretçi aynı nesnenin içeriğine katılıyor: *pts*(s) = {a, b}. `*s.x` ve `*s.y` ikisi de {a, b} gösterir: "olabilir". Alan duyarlı bir analiz `s.x` ve `s.y`'yi ayrı nesneler sayar; bizim IR'ımızda bu, `cerceve +ofset` ile alan ofsetinin birlikte izlenmesi demek.

**4** – Bellek sürümünü tek bir sayaç yerine her soyut nesne için ayrı tutmak: `sakla [p]` yalnızca *pts*(*p*)'deki nesnelerin sürümlerini artırır; bir `yukle [q]`'nun anahtarı *pts*(*q*)'daki nesnelerin sürümlerini içerir. Kümeler kesişmiyorsa saklama yüklemeyi geçersiz kılmaz. Çağrılar için de çağrılan fonksiyonun yazdığı nesneleri bilmek gerekir (prosedürler arası "mod" analizi, Ders 16.21).

</details>

---

## Kaynaklar

- Lars Ole Andersen, *Program Analysis and Specialization for the C Programming Language*, doktora tezi, DIKU, Kopenhag Üniversitesi, 1994.
- Bjarne Steensgaard, "Points-to Analysis in Almost Linear Time", POPL 1996.
- Ben Hardekopf ve Calvin Lin, "The Ant and the Grasshopper: Fast and Accurate Pointer Analysis for Millions of Lines of Code", PLDI 2007.
- Michael Hind, "Pointer Analysis: Haven't We Solved This Problem Yet?", PASTE 2001.
- ISO/IEC 9899:2011 (C11), 6.5p7 (katı takma ad kuralı) ve 6.7.3.1 (`restrict`).

**Sıradaki ders:** Prosedürler arası optimizasyon. Çağrı grafı, satır içi açma ve sezgileri, fonksiyon klonlama ve bağlama zamanı optimizasyonu.
