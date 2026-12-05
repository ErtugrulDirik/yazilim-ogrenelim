---
title: "16.7 Baskınlar ve baskınlık sınırı"
description: "Ders 9'daki baskınlık (dominance) kavramının derleyicideki yeri: anlık baskın ve baskınlık ağacı; Cooper, Harvey ve Kennedy'nin ters sonsırada iki parmakla kesişen basit algoritması; sonucun Ders 16.4'teki veri akışı çözücüsüyle bu fazın bütün test ve örnek fonksiyonlarında karşılaştırılması; birleşme noktalarından yukarı tırmanarak baskınlık sınırının hesaplanması; sanal bir çıkışla sonra-baskınlık ve ters baskınlık sınırı."
---

Ders 9'da graf algoritmaları arasında baskınlığı görmüştük: bir CFG'de *a*, *b*'ye **baskın**dır (dominates) ⟺ girişten *b*'ye giden her yol *a*'dan geçer. Bu tanım derleyicinin neredeyse her yerinde karşımıza çıkıyor: SSA'da her kullanım tanımı tarafından baskınlanmalı, bir döngünün başı gövdesine baskındır, bir hesap ancak kullanımlarına baskın bir yere taşınabilir. Bu derste baskınlık ağacını hızlı bir algoritmayla hesaplıyor, sonra SSA'nın φ-fonksiyonlarını nereye koyacağını söyleyen **baskınlık sınırı**nı tanımlıyoruz.

---

## 1. Tanımlar

- Her blok kendine baskındır. *a* ≠ *b* ve *a*, *b*'ye baskınsa *a*, *b*'ye **kesin baskın**dır.
- *b*'nin **anlık baskını** (immediate dominator, idom), *b*'nin kesin baskınları arasında *b*'ye en yakın olanı. Giriş dışında her bloğun tek bir anlık baskını var.
- Her bloğu anlık baskınına bağlayınca bir **ağaç** çıkar: **baskınlık ağacı**. *a*, *b*'ye baskın ⟺ *a*, ağaçta *b*'nin atasıdır.

Ders 16.6'daki `enbuyuk_fark`'ın CFG'si:

![enbuyuk_fark'ın kontrol akış grafı: B0 giriş, B1 döngü testi, B2'de a[i] < enk testi, B3'te enk güncellemesi, B4'te a[i] > enb testi, B5'te enb güncellemesi, B6'da i++, B7 dönüş](../../../assets/faz-16/enbuyuk-cfg.svg)

B6'ya üç yoldan geliniyor (B3, B4, B5); üçünün ortak atası B2: B2, B6'nın anlık baskını. B5'e yalnızca B4'ten geliniyor: anlık baskını B4.

## 2. Cooper–Harvey–Kennedy algoritması

Ders 16.4'te baskınlığı bir veri akışı problemi olarak yazmıştık: Dom(B) = {B} ∪ ∩ Dom(öncül). Doğru, ama her bloğun bütün baskınlarını bir küme olarak tutuyor: *N* bloklu bir fonksiyonda *N*² bit. Baskınlık ağacı ise *N* sayıyla (her bloğun idom'u) aynı bilgiyi taşıyor. Cooper, Harvey ve Kennedy (2001) aynı denklemi **doğrudan ağaç üzerinde** çözüyor:

- Kümelerin kesişimi yerine ağaçta **en yakın ortak ata**: Dom(*p*) ∩ Dom(*q*), ağaçta *p* ve *q*'nun ortak atalarının kümesi; en yakını bize yetiyor.
- En yakın ortak atayı bulmak için ters sonsıra numaraları: bir blok, ağaçta atasından her zaman daha büyük RPO numarasına sahip. İki "parmak", hangisi daha derindeyse (numarası büyükse) o yukarı çıkarak buluşana kadar ilerliyor.

```cpp
/* dominator.cpp: Cooper-Harvey-Kennedy algoritmasi ile baskinlik agaci ve baskinlik siniri (Ders 16.7).
   Ders 9'daki tanimin (her yol a'dan geciyor) veri akisi bicimiyle de hesaplanip karsilastiriliyor. */
#include <cstdio>
#include <algorithm>
#include <functional>
#include "dominator.h"
#include "veriakisi.h"

bool Baskinlik::baskin(Blok *a, Blok *b) const {
    if (!no.count(a) || !no.count(b)) return false;   /* giristen ulasilamayan blok */
    int x = no.at(a), y = no.at(b);
    while (true) {
        if (x == y) return true;
        if (idom[y] == y) return false;          /* koke ulastik */
        y = idom[y];
    }
}
std::vector<Blok *> Baskinlik::cocuklari(Blok *b) const {
    std::vector<Blok *> r;
    for (int c : cocuk[no.at(b)]) r.push_back(dugum[c]);
    return r;
}
std::vector<Blok *> Baskinlik::siniri(Blok *b) const {
    std::vector<Blok *> r;
    for (int c : sinir[no.at(b)]) r.push_back(dugum[c]);
    return r;
}

Baskinlik baskinlik(Fonksiyon &f, bool ters) {
    /* graf: dugumler tamsayi; ters ise kenarlar ters cevrilir ve kok sanal cikis olur */
    std::vector<Blok *> bloklar;
    for (auto &b : f.bloklar) bloklar.push_back(b.get());
    int N = (int)bloklar.size(), kok = ters ? N : 0;
    std::map<Blok *, int> idx;
    for (int i = 0; i < N; i++) idx[bloklar[i]] = i;
    std::vector<std::vector<int>> ardil(N + ters), oncul(N + ters);
    auto kenar = [&](int a, int b) { ardil[a].push_back(b); oncul[b].push_back(a); };
    for (int i = 0; i < N; i++)
        for (Blok *s : bloklar[i]->son) ters ? kenar(idx[s], i) : kenar(i, idx[s]);
    if (ters) for (int i = 0; i < N; i++) if (bloklar[i]->son.empty()) kenar(kok, i);

    /* ters sonsira */
    std::vector<int> sonsira, ziyaret(N + ters, 0);
    std::function<void(int)> dolas = [&](int v) {
        ziyaret[v] = 1;
        for (int s : ardil[v]) if (!ziyaret[s]) dolas(s);
        sonsira.push_back(v);
    };
    dolas(kok);
    if (ters)                                    /* cikisa hic ulasmayan (sonsuz donguler): sanal cikisa bagla */
        for (int i = N - 1; i >= 0; i--) if (!ziyaret[i]) { kenar(kok, i); dolas(i); }
    std::vector<int> rpo(sonsira.rbegin(), sonsira.rend()), sira(N + ters, -1);
    if (ters) { rpo.clear(); sonsira.clear(); std::fill(ziyaret.begin(), ziyaret.end(), 0); dolas(kok); rpo.assign(sonsira.rbegin(), sonsira.rend()); }
    for (size_t j = 0; j < rpo.size(); j++) sira[rpo[j]] = (int)j;

    /* Cooper, Harvey, Kennedy: "A Simple, Fast Dominance Algorithm" (2001) */
    std::vector<int> idom(N + ters, -1);
    idom[kok] = kok;
    auto kesis = [&](int a, int b) {             /* agacta iki dugumun en yakin ortak atasi */
        while (a != b) {
            while (sira[a] > sira[b]) a = idom[a];
            while (sira[b] > sira[a]) b = idom[b];
        }
        return a;
    };
    Baskinlik d;
    for (bool degisti = true; degisti; d.tur++) {
        degisti = false;
        for (int v : rpo) {
            if (v == kok) continue;
            int yeni = -1;
            for (int p : oncul[v]) {
                if (idom[p] < 0) continue;       /* henuz islenmemis oncul */
                yeni = yeni < 0 ? p : kesis(p, yeni);
            }
            if (idom[v] != yeni) { idom[v] = yeni; degisti = true; }
        }
    }

    /* sonucu ters sonsira numaralariyla kaydet */
    for (int v : rpo) { d.dugum.push_back(v == N ? nullptr : bloklar[v]); }
    for (size_t j = 0; j < rpo.size(); j++) d.no[d.dugum[j]] = (int)j;
    d.idom.resize(rpo.size()); d.cocuk.resize(rpo.size()); d.sinir.resize(rpo.size());
    for (size_t j = 0; j < rpo.size(); j++) {
        d.idom[j] = sira[idom[rpo[j]]];
        if (d.idom[j] != (int)j) d.cocuk[d.idom[j]].push_back((int)j);
    }
    /* baskinlik siniri: birlesme noktasindan, her onculden anlik baskina kadar yukari tirman */
    for (int v : rpo) {
        if (oncul[v].size() < 2) continue;
        for (int p : oncul[v]) {
            if (sira[p] < 0) continue;
            for (int r = p; r != idom[v]; r = idom[r]) {
                auto &s = d.sinir[sira[r]];
                if (std::find(s.begin(), s.end(), sira[v]) == s.end()) s.push_back(sira[v]);
            }
        }
    }
    return d;
}

static std::string ad(Blok *b) { return b ? "B" + std::to_string(b->no) : "cikis"; }

static void agac_yaz(const Baskinlik &d, int v, int girinti) {
    printf("  %*s%s\n", 2 * girinti, "", ad(d.dugum[v]).c_str());
    for (int c : d.cocuk[v]) agac_yaz(d, c, girinti + 1);
}

static void yaz(Fonksiyon &f, const Baskinlik &d, const char *baslik, const char *sinir_adi) {
    printf("%s: %s (%d tur)\n", baslik, f.s->ad, d.tur);
    agac_yaz(d, 0, 0);
    for (size_t j = 0; j < d.dugum.size(); j++) {
        if (!d.dugum[j]) continue;
        std::string s;
        for (int x : d.sinir[j]) s += (s.empty() ? "" : ", ") + ad(d.dugum[x]);
        printf("  %-5s anlik = %-6s %s = {%s}\n", ad(d.dugum[j]).c_str(), j ? ad(d.dugum[d.idom[j]]).c_str() : "-", sinir_adi, s.c_str());
    }
}

void dom_yaz(Fonksiyon &f) {
    Baskinlik d = baskinlik(f);
    yaz(f, d, "baskinlik agaci", "DF");
    /* denetim: Dom(n) = {n} U kesisim(Dom(p)), Ders 16.4'teki cozucuyle */
    auto sira = ters_sonsira(f);
    int n = (int)sira.size();
    Problem p{true, true, n, {}, {}, {}, Kume(n)};
    p.gen.assign(n, Kume(n)); p.kill = p.gen;
    for (Blok *b : sira) p.gen[b->sira].ekle(b->sira);
    Cozum c = coz(sira, p, Strateji::sirali);
    bool ayni = true;
    for (Blok *b : sira)
        for (Blok *a : sira) ayni &= c.out[b->sira].var(a->sira) == d.baskin(a, b);
    printf("  veri akisi cozumuyle (%d tur) karsilastirma: %s\n", c.tur, ayni ? "ayni" : "FARKLI");
}

void postdom_yaz(Fonksiyon &f) { yaz(f, baskinlik(f, true), "sonra-baskinlik agaci", "ters DF"); }
```

`baskinlik()` önce grafı tamsayılarla kuruyor; `ters = true` ise kenarları ters çevirip kökü sanal bir çıkış yapıyor (Bölüm 5). Ana döngü Dom denklemini RPO'da, değişiklik kalmayana kadar uyguluyor; `idom[p] < 0` olan öncüller (henüz işlenmemiş, yani geri kenarın kaynakları) ilk turda atlanıyor. Yazarların ölçümünde bu algoritma, asimptotik olarak daha iyi olan Lengauer–Tarjan algoritmasından (Ders 9) birkaç bin bloğa kadar daha hızlı; çünkü iç döngüsü birkaç dizi erişimi, sabit çarpanı çok küçük.

```text
$ ./minic -analiz=dom -f=enbuyuk_fark ornekler/f16/enbuyuk.c
baskinlik agaci: enbuyuk_fark (2 tur)
  B0
    B1
      B7
      B2
        B4
          B5
        B3
        B6
  B0    anlik = -      DF = {}
  B1    anlik = B0     DF = {B1}
  B7    anlik = B1     DF = {}
  B2    anlik = B1     DF = {B1}
  B4    anlik = B2     DF = {B6}
  B5    anlik = B4     DF = {B6}
  B3    anlik = B2     DF = {B6}
  B6    anlik = B2     DF = {B1}
  veri akisi cozumuyle (2 tur) karsilastirma: ayni
```

İki tur: birinci turda bütün idom'lar bulundu, ikinci tur değişiklik olmadığını doğruladı. Son satır sonucu Ders 16.4'ün çözücüsüyle (küme denklemleriyle) karşılaştırıyor: her blok çifti için "*a*, *b*'ye baskın mı" sorusunun iki cevabı aynı. Bütün test programlarında ve bu fazın örneklerinde:

```text
$ for f in testler/*.c ornekler/f16/*.c; do ./minic -analiz=dom $f; done | grep -c ayni
81
$ for f in testler/*.c ornekler/f16/*.c; do ./minic -analiz=dom $f; done | grep -c FARKLI
0
$ for f in testler/*.c; do ./minic -analiz=dom $f; done | grep "baskinlik agaci" | sed 's/.*(//' | sort | uniq -c
   8 1 tur)
  30 2 tur)
```

Test programlarındaki fonksiyonların hepsi bir ya da iki turda bitiyor. MiniC'de `goto` olmadığı için her CFG indirgenebilir (Ders 16.15); indirgenemez graflarda daha fazla tur gerekebilir.

## 3. Baskınlık sınırı

*a*'nın **baskınlık sınırı** DF(*a*): *a*'nın baskınlığının bittiği yerler. Kesin tanım: *b* ∈ DF(*a*) ⟺ *a*, *b*'nin bir öncülüne baskın ama *b*'ye kesin baskın değil.

Sezgi: *a*'da tanımlanan bir değer, *a*'nın baskın olduğu bloklara başka hiçbir tanımla yarışmadan ulaşır. Sınırdaki bir *b*'ye ise bir yoldan *a*'nın değeri, başka bir yoldan başka bir değer gelebilir. **Değerlerin birleştiği yerler** tam olarak baskınlık sınırları; Ders 16.8'de φ-fonksiyonlarını oraya koyacağız.

Hesap, birleşme noktalarından yukarı tırmanarak yapılıyor (yine Cooper–Harvey–Kennedy): birden çok öncülü olan her *b* için, her öncülden başlayıp *b*'nin anlık baskınına varana kadar ağaçta yukarı çık; yoldaki her bloğun sınırına *b*'yi ekle. Yukarıdaki kodun son döngüsü bu.

`enbuyuk_fark` çıktısında:

- DF(B3) = DF(B4) = DF(B5) = {B6}: üçü de B6'nın bir öncülüne baskın, ama B6'ya değil. `enk` ve `enb`'nin bu bloklardaki atamaları B6'da birleşiyor.
- DF(B2) = DF(B6) = DF(B1) = {B1}: döngünün geri kenarı. B6 → B1 kenarında B6, B1'in öncülü; B2 ve B6, B6'ya baskın ama B1'e kesin baskın değil. Döngüde değişen her değişken için döngü başında bir φ gerekecek.
- B1'in sınırında kendisi var: bir döngü başı kendi baskınlık sınırındadır.
- DF(B0) = DF(B7) = ∅.

## 4. Baskınlığın kullanıldığı yerler

- **SSA** (16.8): φ'ler yinelenmiş baskınlık sınırına konuyor; yeniden adlandırma baskınlık ağacında derinlik öncelikli dolaşıyor.
- **Doğrulayıcı** (16.1): SSA'da her kullanımın tanımı tarafından baskınlanması kuralı bu ağaçla denetleniyor.
- **GVN** (16.14): baskın bir blokta hesaplanmış bir değer, baskınlanan her blokta yeniden kullanılabilir.
- **Döngüler** (16.15): *n* → *h* kenarında *h*, *n*'ye baskınsa bu bir **geri kenar**, *h* bir döngü başı.

## 5. Sonra-baskınlık

Aynı soruyu tersinden sorabiliriz: *a*, *b*'nin **sonra-baskını**dır (post-dominates) ⟺ *b*'den çıkışa giden her yol *a*'dan geçer. Bu, kenarları ters çevrilmiş grafta baskınlık. Bir fonksiyonun birden çok `don`'u olabildiği için hepsini bağlayan sanal bir çıkış ekliyoruz. Çıkışa hiç ulaşamayan bloklar (sonsuz döngüler) da sanal çıkışa bağlanıyor; yoksa ağaçta yer alamazlar.

```text
$ ./minic -analiz=postdom -f=enbuyuk_fark ornekler/f16/enbuyuk.c
sonra-baskinlik agaci: enbuyuk_fark (2 tur)
  cikis
    B7
      B1
        B6
          B5
          B4
          B3
          B2
        B0
  B7    anlik = cikis  ters DF = {}
  B1    anlik = B7     ters DF = {B1}
  B6    anlik = B1     ters DF = {B1}
  B5    anlik = B6     ters DF = {B4}
  B4    anlik = B6     ters DF = {B2}
  B3    anlik = B6     ters DF = {B2}
  B2    anlik = B6     ters DF = {B1}
  B0    anlik = B1     ters DF = {}
```

B6, B2'nin sonra-baskını: B2'deki karşılaştırma ne çıkarsa çıksın, sonunda B6'ya gelinecek. **Ters baskınlık sınırı** RDF(*b*) ise *b*'nin çalışıp çalışmayacağına **karar veren** dallanmalar: RDF(B3) = {B2}, yani B3 ancak B2'deki `a[i] < enk` testi doğruysa çalışıyor. Bu ilişkinin adı **kontrol bağımlılığı**: B3, B2'ye kontrol bağımlı. Ders 16.13'teki agresif ölü kod eliminasyonu bir dallanmanın gerekli olup olmadığına buna bakarak karar verecek.

---

## Alıştırmalar

**1** – `toplam`'ın (Ders 16.3) baskınlık ağacını ve baskınlık sınırlarını elle hesapla, sonra `-analiz=dom` ile karşılaştır.

**2** – Bir bloğun anlık baskını her zaman öncüllerinden biri mi? `enbuyuk_fark`'ta bir karşı örnek göster.

**3** – Cooper–Harvey–Kennedy'nin `kesis` fonksiyonunda iki parmağı RPO numarasına göre yukarı çıkarmak neden doğru? Bir bloğun ağaçtaki atasının RPO numarasının daha küçük olduğunu göster.

**4** – `while (1) { if (x) y++; }` (çıkışı olmayan bir döngü) için sonra-baskınlık ağacında `y++`'nın bloğunun anlık sonra-baskını ne olur? Sanal çıkışa bağlantı olmasaydı ne olurdu?

<details>
<summary>Cevaplar</summary>

**1** – Ağaç: B0 → B1, B1 → B2 ve B1 → B3. DF(B2) = {B1} (B2 → B1 geri kenarı), DF(B1) = {B1}, DF(B0) = DF(B3) = ∅.

**2** – Hayır. B6'nın öncülleri B3, B4, B5; anlık baskını B2 ve B2 öncüllerinden biri değil. Anlık baskın, bütün öncüllerin ağaçtaki en yakın ortak atası.

**3** – Ağaçta *d*, *b*'nin atası ise *d*, *b*'ye baskın: girişten *b*'ye her yol *d*'den geçiyor. Derinlik öncelikli aramada *b*'ye ilk ulaşılan yol da *d*'den geçer, yani *d* aramada *b*'den önce açılır ve *b* bittikten sonra biter. Sonsırada *d* *b*'den sonra, ters sonsırada önce gelir: RPO(*d*) < RPO(*b*). Bu yüzden numarası büyük olan parmağı yukarı çıkarmak onu hiçbir zaman ortak atanın üstüne taşımaz.

**4** – Döngüden çıkış yok, hiçbir blok gerçek bir çıkışa ulaşamıyor; hepsi sanal çıkışa bağlanıyor. `y++` bloğunun anlık sonra-baskını döngü başı olur (her yol oraya döner). Bağlantı olmasaydı ters grafta sanal çıkıştan bu bloklara hiç ulaşılamaz ve ağaçta yer almazlardı; ölü kod eliminasyonu onları "hiç çalışmayan" sanabilirdi.

</details>

---

## Kaynaklar

- Keith D. Cooper, Timothy J. Harvey ve Ken Kennedy, "A Simple, Fast Dominance Algorithm", *Software Practice and Experience*, 2001.
- Thomas Lengauer ve Robert E. Tarjan, "A Fast Algorithm for Finding Dominators in a Flowgraph", *ACM TOPLAS* 1(1), 1979.
- Ron Cytron ve diğerleri, "Efficiently Computing Static Single Assignment Form and the Control Dependence Graph", *ACM TOPLAS* 13(4), 1991.
- Cooper ve Torczon, *Engineering a Compiler*, 3. baskı, Bölüm 9.2.1 ve 9.3.2.

**Sıradaki ders:** SSA'ya dönüştürme. φ-fonksiyonları, Cytron algoritmasıyla φ yerleştirme ve yeniden adlandırma, minimal, yarı budanmış ve budanmış SSA; Braun ve arkadaşlarının baskınlık sınırı gerektirmeyen yöntemi.
