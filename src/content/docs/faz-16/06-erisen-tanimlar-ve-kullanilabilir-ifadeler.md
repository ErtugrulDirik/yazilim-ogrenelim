---
title: "16.6 Erişen tanımlar ve kullanılabilir ifadeler"
description: "Ders 16.4'ün çerçevesinde iki ileri analiz: bir atamanın bir noktaya ulaşıp ulaşamayacağı (erişen tanımlar, birleşimli) ve bir ifadenin bir noktada zaten hesaplanmış olup olmadığı (kullanılabilir ifadeler, kesişimli). Tanım numaralama, gen ve kill kümelerinin kurulması, kullanım-tanım ve tanım-kullanım zincirleri, enbuyuk_fark üzerinde dört gereksiz hesabın bulunması ve adlara dayalı eşitliğin sınırı."
---

Canlılık geleceğe bakıyordu: "bu değer ileride okunacak mı?" Bu dersin iki analizi geçmişe bakıyor: "bu noktaya hangi atamalar ulaşmış olabilir?" ve "bu ifade buraya gelmeden önce zaten hesaplanmış mı?" İkisi de ileri yönlü; biri "bir yolda" (∪), öteki "her yolda" (∩) sorusunu soruyor. Sabit yayılımın, ortak alt ifade eliminasyonunun ve döngü değişmezlerinin klasik (SSA öncesi) biçimleri bu iki analizin üzerine kuruluydu.

---

## 1. Erişen tanımlar

Bir **tanım**, bir yazmaca değer atayan bir komut. *d* tanımı *p* noktasına **erişir** ⟺ *d*'den *p*'ye, *d*'nin tanımladığı değişkeni yeniden tanımlamayan bir yol vardır.

Evren artık değişkenler değil, **tanımlar**: her biri ayrı numaralı. Bir blok için:

- **gen[B]:** B'de tanımlanan ve B'nin sonuna kadar ezilmeyen tanımlar (her değişkenin B'deki **son** tanımı).
- **kill[B]:** B'de tanımlanan değişkenlerin programdaki **bütün** tanımları. B'den geçen bir yol bunları ezer.

$$\text{OUT}[B] = \text{gen}[B] \cup (\text{IN}[B] - \text{kill}[B]), \qquad \text{IN}[B] = \bigcup_{P \in \text{önc}(B)} \text{OUT}[P]$$

```cpp
/* ---- 3. erisen tanimlar: ileri, birlesim ---- */
struct Tanim { Blok *b; int j; int r; };
struct Erisen { std::vector<Blok *> sira; std::vector<Tanim> t; std::vector<Kume> yazmacin; Problem p; Cozum c; };

static Erisen erisen(Fonksiyon &f) {
    Erisen e;
    e.sira = ters_sonsira(f);
    for (Blok *b : e.sira)
        for (int j = 0; j < (int)b->k.size(); j++) if (b->k[j].h >= 0) e.t.push_back({b, j, b->k[j].h});
    int n = (int)e.t.size();
    e.yazmacin.assign(f.yz.size(), Kume(n));
    for (int d = 0; d < n; d++) e.yazmacin[e.t[d].r].ekle(d);
    e.p = Problem{true, false, n, {}, {}, {}, Kume(n)};
    e.p.gen.assign(e.sira.size(), Kume(n)); e.p.kill = e.p.gen;
    for (int d = 0; d < n; d++) {                    /* tanimlar blok icinde sirali: son tanim kazanir */
        int i = e.t[d].b->sira;
        e.p.gen[i] -= e.yazmacin[e.t[d].r];
        e.p.gen[i].ekle(d);
        e.p.kill[i] |= e.yazmacin[e.t[d].r];
    }
    e.c = coz(e.sira, e.p, Strateji::oncelikli);
    return e;
}

static std::string tanim_kumesi(const Kume &k) {
    std::string s = "{";
    k.her([&](int d) { s += (s.size() > 1 ? ", d" : "d") + std::to_string(d); });
    return s + "}";
}

void erisen_yaz(Fonksiyon &f) {
    Erisen e = erisen(f);
    printf("erisen tanimlar: %s\n", f.s->ad);
    for (size_t d = 0; d < e.t.size(); d++)
        printf("  d%-3zu B%-3d %s\n", d, e.t[d].b->no, komut_yaz(f, e.t[d].b->k[e.t[d].j]).c_str());
    for (Blok *b : e.sira)
        printf("  B%-3d IN = %s\n", b->no, tanim_kumesi(e.c.in[b->sira]).c_str());
}

void kullanim_tanim_yaz(Fonksiyon &f) {             /* kullanim-tanim (ud) ve tanim-kullanim (du) zincirleri */
    Erisen e = erisen(f);
    std::map<std::pair<Blok *, int>, int> tanim_no;
    for (size_t d = 0; d < e.t.size(); d++) tanim_no[{e.t[d].b, e.t[d].j}] = (int)d;
    std::vector<std::vector<std::string>> du(e.t.size());
    printf("kullanim-tanim zincirleri: %s\n", f.s->ad);
    for (Blok *b : e.sira) {
        Kume erisen_ = e.c.in[b->sira];
        for (int j = 0; j < (int)b->k.size(); j++) {
            Komut &k = b->k[j];
            std::string satir;
            for (int u : kullanimlar(k)) {
                Kume x = erisen_;
                x &= e.yazmacin[u];
                satir += "  " + f.yazmac_adi(u) + " <- " + tanim_kumesi(x);
                x.her([&](int d) { du[d].push_back("B" + std::to_string(b->no) + ":" + std::to_string(j)); });
            }
            if (!satir.empty()) printf("  B%d:%-2d %-34s%s\n", b->no, j, komut_yaz(f, k).c_str(), satir.c_str());
            if (k.h >= 0) { erisen_ -= e.yazmacin[k.h]; erisen_.ekle(tanim_no[{b, j}]); }
        }
    }
    printf("tanim-kullanim zincirleri:\n");
    for (size_t d = 0; d < e.t.size(); d++) {
        printf("  d%-3zu %-6s ->", d, f.yazmac_adi(e.t[d].r).c_str());
        if (du[d].empty()) printf(" (hic kullanilmiyor)");
        for (auto &s : du[d]) printf(" %s", s.c_str());
        printf("\n");
    }
}
```

`yazmacin[r]`, *r*'nin bütün tanımlarının kümesi. Blok içinde tanımları sırayla işlerken her yeni tanım aynı yazmacın önceki tanımlarını gen'den çıkarıp kendini ekliyor; kill'e ise yazmacın bütün tanımları giriyor.

```text
$ ./minic -analiz=erisen -f=toplam ornekler/f16/toplam.c
erisen tanimlar: toplam
  d0   B0   n = param 0
  d1   B0   s = 0
  d2   B0   i = 1
  d3   B1   t1 = ke.i32 i, n
  d4   B2   s = topla.i32 s, i
  d5   B2   i = topla.i32 i, 1
  B0   IN = {}
  B1   IN = {d0, d1, d2, d3, d4, d5}
  B3   IN = {d0, d1, d2, d3, d4, d5}
  B2   IN = {d0, d1, d2, d3, d4, d5}
```

B1'in girişine (döngü testi) altı tanımın hepsi erişiyor: `s`'nin iki tanımı (`d1` ilk değer, `d4` döngü içindeki toplama) ve `i`'nin iki tanımı (`d2`, `d5`). İlk turda B0'dan, sonraki turlarda B2'den gelinir; erişen tanımlar "bir yolda" sorusu olduğu için ikisi birlikte.

## 2. Kullanım-tanım ve tanım-kullanım zincirleri

Erişen tanımlardan her **kullanım** için, o kullanımın değerini sağlayabilecek tanımlar okunur: **kullanım-tanım zinciri** (use-def, ud). Tersi, her tanım için onu okuyabilecek kullanımlar: **tanım-kullanım zinciri** (def-use, du). Blok içinde tanımları sırayla işleyerek erişen kümeyi komut düzeyine indiriyoruz:

```text
$ ./minic -analiz=ud -f=toplam ornekler/f16/toplam.c
kullanim-tanim zincirleri: toplam
  B1:0  t1 = ke.i32 i, n                    i <- {d2, d5}  n <- {d0}
  B1:1  dal t1, B2, B3                      t1 <- {d3}
  B3:0  don s                               s <- {d1, d4}
  B2:0  s = topla.i32 s, i                  s <- {d1, d4}  i <- {d2, d5}
  B2:1  i = topla.i32 i, 1                  i <- {d2, d5}
tanim-kullanim zincirleri:
  d0   n      -> B1:0
  d1   s      -> B3:0 B2:0
  d2   i      -> B1:0 B2:0 B2:1
  d3   t1     -> B1:1
  d4   s      -> B3:0 B2:0
  d5   i      -> B1:0 B2:0 B2:1
```

Bu zincirler klasik optimizasyonların hepsinin dayanağı:

- **Sabit yayılımı.** Bir kullanımın ud zincirinde tek bir tanım varsa ve o tanım bir sabitse (`i <- {d2}`, `d2: i = 1`), kullanımın yerine sabit yazılabilir. `toplam`'da hiçbir kullanım tek tanımlı değil: her biri döngünün iki yolundan besleniyor.
- **Ölü kod.** du zinciri boş bir tanım hiçbir yerde okunmuyor.
- **Döngü değişmezleri.** Bir döngüdeki bir hesabın bütün işlenenlerinin ud zincirleri döngünün dışındaki tanımlara gidiyorsa, hesap döngü boyunca aynı değeri üretir.

Ders 16.8'deki SSA biçimi bu zincirleri yapısının içine gömüyor: her yazmacın tek bir tanımı olduğu için ud zinciri her zaman tek elemanlı ve yazmacın adından okunuyor. SSA'nın bu kadar yaygınlaşmasının bir sebebi, ud/du zincirlerinin bellekte kapladığı yerin (her kullanım × her erişen tanım) büyük programlarda kare biçiminde büyümesi.

## 3. Kullanılabilir ifadeler

`a + b` ifadesi *p* noktasında **kullanılabilir** ⟺ girişten *p*'ye giden **her** yolda `a + b` hesaplanmış ve o hesaptan sonra ne `a` ne `b` yeniden tanımlanmış.

Evren ifadeler: komutların sağ tarafları (`topla.i32 s, i` gibi). Bir blok:

- `a + b`'yi hesaplıyorsa ve sonrasında `a`'yı ya da `b`'yi tanımlamıyorsa **üretir** (gen).
- `a`'yı ya da `b`'yi tanımlıyorsa onları kullanan **bütün** ifadeleri **öldürür** (kill).

$$\text{OUT}[B] = \text{gen}[B] \cup (\text{IN}[B] - \text{kill}[B]), \qquad \text{IN}[B] = \bigcap_{P \in \text{önc}(B)} \text{OUT}[P]$$

"Her yolda": ∩. Girişin IN'i ∅ (fonksiyon başlarken hiçbir şey hesaplanmamış), iç blokların başlangıç değeri evrenin tamamı (Ders 16.4, alıştırma 2).

```cpp
/* ---- 4. kullanilabilir ifadeler: ileri, kesisim ---- */
static bool ifade_mi(const Komut &k) {
    return ikili_mi(k.op) || k.op == Op::neg || k.op == Op::tumle || k.op == Op::degil || k.op == Op::donustur;
}
static std::string ifade_anahtari(const Fonksiyon &f, const Komut &k) {
    std::string s = std::string(OP_ADLARI[(int)k.op]) + "." + it_adi(k.tip) + " " + isl_yaz(f, k.a[0]);
    if (k.a.size() > 1) s += ", " + isl_yaz(f, k.a[1]);
    return s;
}

void kullanilabilir_yaz(Fonksiyon &f) {
    auto sira = ters_sonsira(f);
    std::map<std::string, int> no;
    std::vector<std::string> ifadeler;
    for (Blok *b : sira)
        for (auto &k : b->k)
            if (ifade_mi(k) && !no.count(ifade_anahtari(f, k))) { no[ifade_anahtari(f, k)] = (int)ifadeler.size(); ifadeler.push_back(ifade_anahtari(f, k)); }
    int n = (int)ifadeler.size();
    std::vector<Kume> kullanan(f.yz.size(), Kume(n));   /* yazmac -> onu okuyan ifadeler */
    for (Blok *b : sira)
        for (auto &k : b->k)
            if (ifade_mi(k)) for (int u : kullanimlar(k)) kullanan[u].ekle(no[ifade_anahtari(f, k)]);
    Problem p{true, true, n, {}, {}, {}, Kume(n)};
    p.gen.assign(sira.size(), Kume(n)); p.kill = p.gen;
    for (Blok *b : sira)
        for (auto &k : b->k) {
            if (ifade_mi(k)) p.gen[b->sira].ekle(no[ifade_anahtari(f, k)]);
            if (k.h >= 0) { p.gen[b->sira] -= kullanan[k.h]; p.kill[b->sira] |= kullanan[k.h]; }
        }
    Cozum c = coz(sira, p, Strateji::oncelikli);
    printf("kullanilabilir ifadeler: %s\n", f.s->ad);
    for (int e = 0; e < n; e++) printf("  e%-3d %s\n", e, ifadeler[e].c_str());
    for (Blok *b : sira) {
        std::string s;
        c.in[b->sira].her([&](int e) { s += (s.empty() ? "e" : ", e") + std::to_string(e); });
        printf("  B%-3d IN = {%s}\n", b->no, s.c_str());
    }
    for (Blok *b : sira) {                          /* blogun girisinde zaten hesaplanmis olan hesaplar */
        Kume x = c.in[b->sira];
        for (auto &k : b->k) {
            if (ifade_mi(k) && x.var(no[ifade_anahtari(f, k)]))
                printf("  B%d: '%s' gereksiz: deger zaten hesaplanmis\n", b->no, komut_yaz(f, k).c_str());
            if (ifade_mi(k)) x.ekle(no[ifade_anahtari(f, k)]);
            if (k.h >= 0) x -= kullanan[k.h];
        }
    }
}
```

Ders 16.3'teki `enbuyuk_fark` üzerinde:

```text
$ ./minic -analiz=kullanilabilir -f=enbuyuk_fark ornekler/f16/enbuyuk.c
kullanilabilir ifadeler: enbuyuk_fark
  e0   topla.ptr a, 0
  e1   kucuk.i32 i, n
  e2   cikar.i32 enb, enk
  e3   carp.i64 i, 4
  e4   topla.ptr a, t6
  e5   kucuk.i32 t8, enk
  e6   topla.ptr a, t13
  e7   buyuk.i32 t15, enb
  e8   topla.ptr a, t17
  e9   topla.ptr a, t10
  e10  topla.i32 t20, 1
  B0   IN = {}
  B1   IN = {e0}
  B7   IN = {e0, e1}
  B2   IN = {e0, e1}
  B4   IN = {e0, e1, e3, e4, e5}
  B5   IN = {e0, e1, e3, e4, e5, e6, e7}
  B3   IN = {e0, e1, e3, e4, e5}
  B6   IN = {e0, e1, e3, e4}
  B0: 't3 = topla.ptr a, 0' gereksiz: deger zaten hesaplanmis
  B4: 't13 = carp.i64 i, 4' gereksiz: deger zaten hesaplanmis
  B5: 't17 = carp.i64 i, 4' gereksiz: deger zaten hesaplanmis
  B3: 't10 = carp.i64 i, 4' gereksiz: deger zaten hesaplanmis
```

Dört gereksiz hesap bulundu. `t3 = topla.ptr a, 0`, aynı bloğun `t1`'iyle aynı: `a[0]`'ın adresi iki kez hesaplanıyor (`enk = a[0], enb = a[0]`). Asıl ilginç olanlar `carp.i64 i, 4`: B2'de `a[i] < enk` için hesaplanıyor, sonra B3'te (`enk = a[i]`), B4'te (`a[i] > enb`) ve B5'te (`enb = a[i]`) yeniden. B2 bu üç bloğa giden her yolun üstünde ve arada `i` değişmiyor: `i * 4` üçünde de kullanılabilir.

Döngünün başına (B1) `carp.i64 i, 4` erişmiyor: B1'e B0'dan da geliniyor ve B0'da hiç hesaplanmadı. B6'da (döngünün sonu) erişiyor ama B6 `i`'yi tanımladığı için B6'nın çıkışında ölüyor; geri kenarla B1'e ulaşan bilgi ∩'da zaten kaybolurdu.

## 4. Adların sınırı

Çıktıdaki ifade listesine bir daha bakalım: `e4 topla.ptr a, t6`, `e6 topla.ptr a, t13`, `e8 topla.ptr a, t17`, `e9 topla.ptr a, t10`. Dördü de `a + i*4`, yani `&a[i]`, ama analiz onları **dört farklı ifade** sayıyor, çünkü ikinci işlenenlerinin adları farklı. `t6`, `t10`, `t13` ve `t17` aynı değeri tutuyor; bunu bilmek için önce `t10 = carp i, 4`'ün gereksiz olduğunu görüp `t10` yerine `t6` yazmak, sonra analizi yeniden çalıştırmak gerekir. Klasik derleyiciler bu yüzden ortak alt ifade eliminasyonunu bir sabit noktaya kadar tekrarlıyordu.

Kullanılabilir ifadeler **sözdizimsel** eşitliğe bakıyor: aynı işlem, aynı adlar. Ders 16.10'daki değer numaralandırma ise **anlamsal** eşitliğe bakıyor: aynı işlem, aynı **değerler**. `t6` ile `t10` aynı değere aynı numarayı alır ve `topla.ptr a, t6` ile `topla.ptr a, t10` tek geçişte aynı ifade olarak tanınır. Ders 16.14'te bunu bütün fonksiyona yayacağız.

---

## Alıştırmalar

**1** – `toplam`'da `int s = 0, i = 1;` satırı `int s = 0, i = 1, k = 5;` olsaydı ve döngüde `s = s + k` yazsaydık, `k`'nin kullanımının ud zinciri ne olurdu? Sabit yayılımı ne yapabilirdi?

**2** – Kullanılabilir ifadeleri ∪ ile (bir yolda) tanımlasak ne olurdu? B3'te "gereksiz" sayılan bir hesabı silmek neden yanlış olabilirdi?

**3** – `x = a + b; a = x;` bloğunda `a + b` gen'de mi? `x = a + b; y = a + b;` bloğunda ikinci hesap blok içinde nasıl bulunur?

**4** – Erişen tanımların evreni tanımlar, canlılığınki değişkenler. 100 değişkenli, her değişkenin ortalama 5 kez atandığı bir fonksiyonda bit kümeleri kaç bit olur?

<details>
<summary>Cevaplar</summary>

**1** – `k`'nin yalnızca bir tanımı var (`k = 5`, B0'da) ve döngüde yeniden tanımlanmıyor; ud zinciri tek elemanlı ve o tanım bir sabit. `s = s + k` yerine `s = s + 5` yazılabilir; `k = 5` sonra ölü kod olur.

**2** – ∪ ile "bir yolda hesaplanmış" olurdu. Bir birleşme noktasına iki yoldan gelinip yalnızca birinde `a + b` hesaplanmışsa, diğer yoldan gelindiğinde değer hiç hesaplanmamıştır; hesabı silip "önceki değeri" kullanmak o yolda tanımsız bir yazmacı okumak olur. Silmenin güvenli olması için her yolda hesaplanmış olmalı: ∩. (Bir yolda hesaplanmış olmak "kısmi fazlalık"tır; Ders 16.14'teki PRE onu ele alıyor.)

**3** – `x = a + b; a = x;`: `a + b` hesaplandıktan sonra `a` tanımlanıyor; ifade ölür, gen'de değil. `x = a + b; y = a + b;`: blok içinde erişen küme komut komut ilerletilir; ikinci hesapta `a + b` zaten kümede olduğu için gereksizdir (çıktıdaki B0'ın `t3`'ü böyle bulundu). Daha iyisi, blok içinde değer numaralandırma (Ders 16.10).

**4** – Canlılık: 100 bit (iki 64 bitlik kelime). Erişen tanımlar: 500 bit (sekiz kelime). Blok sayısı *N* ise erişen tanımlar 5 kat daha fazla bellek ve iş ister; ud zincirleri ise her kullanım için ayrı bir küme gerektirir. SSA'nın tercih edilmesinin bir sebebi bu.

</details>

---

## Kaynaklar

- Aho, Lam, Sethi, Ullman, *Compilers*, 2. baskı, Bölüm 9.2.4 ("Reaching Definitions") ve 9.2.6 ("Available Expressions").
- Cooper ve Torczon, *Engineering a Compiler*, 3. baskı, Bölüm 9.2.
- Steven Muchnick, *Advanced Compiler Design and Implementation*, Bölüm 8.

**Sıradaki ders:** Baskınlar ve baskınlık sınırı. Ders 9'daki baskınlık ağacının derleyicideki kullanımı, Cooper–Harvey–Kennedy algoritması ve SSA'nın temeli olan baskınlık sınırı.
