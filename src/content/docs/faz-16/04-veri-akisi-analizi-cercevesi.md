---
title: "16.4 Veri akışı analizi çerçevesi"
description: "Programın her noktasında 'burada ne doğru?' sorusunu cevaplayan genel yöntem: değerlerin bir kafes oluşturması, blokların aktarım fonksiyonları, birleşen yollar için buluşma işleci, ileri ve geri analizler; denklem sisteminin en büyük sabit noktası ve neden var olduğu (Faz 6'daki Knaster–Tarski); sonlanma ve Kam–Ullman'ın d + 2 sınırı; MOP ile MFP farkı ve dağılma özelliği; bit kümeleriyle tek bir çözücü ve ziyaret sırasının etkisinin ölçülmesi."
---

Bir derleyicinin optimizasyon yapabilmesi için programın her noktasında bazı şeyleri **kesin** bilmesi gerekir: "bu noktadan sonra `x` bir daha okunuyor mu?", "`a + b` burada zaten hesaplanmış mı?", "`x`'in buradaki değeri hangi atamadan gelmiş olabilir?" Bu soruların hepsinin cevabı program noktalarına bağlı bir bilgi ve hepsi aynı yöntemle hesaplanıyor: **veri akışı analizi**. Gary Kildall 1973'te bu soruların ortak bir matematiksel yapısı olduğunu gösterdi; bu derste o yapıyı ve onu çözen tek bir çözücüyü yazıyoruz. Sonraki iki derste (canlılık, erişen tanımlar, kullanılabilir ifadeler) bu çözücüye yalnızca problemleri tarif edeceğiz.

---

## 1. Program noktaları ve denklemler

Her bloğun bir **girişi** (IN) ve bir **çıkışı** (OUT) var. Bir analiz her noktaya bir değer atar; bu fazdaki analizlerin hepsinde değer bir **küme** (canlı değişkenler, erişen tanımlar, kullanılabilir ifadeler). İki tür denklem var:

**Aktarım (transfer).** Bir bloğun çıkışındaki bilgi, girişindeki bilgiden bloğun komutlarına bakarak hesaplanır. Bu fazdaki bütün analizlerin aktarımı aynı biçimde: blok bazı öğeleri **üretir** (gen), bazılarını **öldürür** (kill):

$$\text{OUT}[B] = \text{gen}[B] \cup (\text{IN}[B] - \text{kill}[B])$$

**Buluşma (meet).** Birden çok öncülü olan bir bloğun girişi, öncüllerin çıkışlarının birleşimidir. "Birleşim" iki türlü olabilir:

- **∪ (bir yolda):** "bu noktaya **bir** yoldan gelinirse doğru olan". Erişen tanımlar: `x = 1` tanımı bir öncülden bile geliyorsa buraya erişebilir.
- **∩ (her yolda):** "bu noktaya **her** yoldan gelinirse doğru olan". Kullanılabilir ifadeler: `a + b` ancak her öncülde hesaplanmışsa burada kullanılabilir.

$$\text{IN}[B] = \bigsqcup_{P \in \text{önc}(B)} \text{OUT}[P]$$

**Yön.** Bazı sorular geleceğe bakar: "`x` bundan **sonra** okunuyor mu?" (canlılık). O zaman bilgi ardıllardan öncüllere, geriye akar; denklemlerde IN ile OUT, öncül ile ardıl yer değiştirir:

$$\text{IN}[B] = \text{gen}[B] \cup (\text{OUT}[B] - \text{kill}[B]), \qquad \text{OUT}[B] = \bigcup_{S \in \text{ard}(B)} \text{IN}[S]$$

Dört analiz dört köşeye düşer:

| | ∪ (bir yolda) | ∩ (her yolda) |
| --- | --- | --- |
| **ileri** | erişen tanımlar (16.6) | kullanılabilir ifadeler (16.6), baskınlık (16.7) |
| **geri** | canlılık (16.5) | çok kullanılan (very busy) ifadeler |

## 2. Kafes ve sabit nokta

Döngülü bir programda bu denklemler birbirine bağlı: döngü başının girişi gövdenin çıkışına, gövdenin girişi döngü başının çıkışına bağlı. Bir denklem sistemi; çözümü var mı, tek mi, nasıl bulunur?

Ders 6'da kısmi sıraları ve kafesleri görmüştük. Bir analizin değerleri bir **kafes** oluşturur: *U* evren (bütün değişkenler, bütün tanımlar...) ise *U*'nun altkümeleri ⊆ sırasıyla bir kafes; iki elemanın en küçük üst sınırı ∪, en büyük alt sınırı ∩. Sonlu bir kafesin bir **tepesi** (⊤) ve bir **dibi** (⊥) var.

Bloğun aktarım fonksiyonu *f*(*x*) = gen ∪ (*x* − kill) **monoton**: *x* ⊆ *y* ise *f*(*x*) ⊆ *f*(*y*). Buluşma da monoton. Bütün denklemleri birlikte tek bir fonksiyon olarak düşünelim: *F*, her bloğa bir küme atayan bir vektörü yeni bir vektöre götürüyor. Vektörler de (bileşen bileşen sıralamayla) bir kafes ve *F* monoton. Ders 6'daki **Knaster–Tarski teoremi**: tam bir kafeste monoton bir fonksiyonun sabit noktaları da bir kafes oluşturur; en küçük ve en büyük sabit nokta vardır. Denklemlerin çözümü *F*'nin bir sabit noktası.

Hangisini istiyoruz? Güvenli olanı. ∪ analizlerinde boş kümeden başlayıp *F*'yi tekrar tekrar uygulamak en küçük sabit noktaya, yani "gerçekten bir yoldan gelebilecek olanların" en küçük güvenli tahminine çıkar (Kleene yinelemesi: ⊥, *F*(⊥), *F*(*F*(⊥)), ...). ∩ analizlerinde tam kümeden başlayıp en büyük sabit noktaya ineriz. İki durumda da başlangıç, **buluşmanın etkisiz elemanı**: ∪ için ∅, ∩ için *U*.

**Sonlanma.** Her adımda bir bloğun değeri ya değişmez ya da kafeste bir adım tek yöne gider (∪'da büyür, ∩'da küçülür). Kafesin yüksekliği *h* ise (bit kümelerinde *h* = |*U*|), *N* bloklu bir fonksiyonda en fazla *N · h* değişiklik olabilir; bu bir üst sınır. Pratikte çok daha hızlı: Kam ve Ullman (1976), bit kümesi analizleri gibi "hızlı" çerçevelerde blokları ters sonsırada dolaşan bir çözümün en fazla *d* + 2 turda bittiğini gösterdi; *d*, bir yoldaki geri kenar sayısının en büyüğü (kabaca döngü iç içeliği).

## 3. MOP ve MFP

Bir noktada "doğru olan"ın ideal tanımı yollarla verilir: girişten o noktaya giden **her yol** için o yolun aktarım fonksiyonlarını sırayla uygula, sonuçları buluştur. Buna **meet over all paths** (MOP) denir. Döngülü bir programda sonsuz yol var; MOP doğrudan hesaplanamaz. Denklemlerin sabit noktası (MFP, maximal fixed point) ise hesaplanabilir. İkisinin ilişkisi:

- Aktarım fonksiyonları buluşmaya **dağılıyorsa**, *f*(*x* ⊓ *y*) = *f*(*x*) ⊓ *f*(*y*), MFP = MOP (Kildall 1973, Kam ve Ullman 1977).
- Yalnızca monotonsa, MFP MOP'tan daha **sağduyulu**: belki daha az bilgi verir, ama asla yanlış bilgi vermez.

gen/kill biçimindeki her fonksiyon dağılır: gen ∪ ((*x* ∪ *y*) − kill) = (gen ∪ (*x* − kill)) ∪ (gen ∪ (*y* − kill)). Bu derste ve sonraki iki derste çözdüğümüz analizler bu yüzden MOP'u tam olarak veriyor. Ders 16.12'deki sabit yayılımı ise dağılmaz: `if (c) { a = 1; b = 2; } else { a = 2; b = 1; } x = a + b;` için her yolda `x = 3`, ama birleşim noktasında `a` ve `b` "sabit değil" olur ve MFP `x`'i sabit bulamaz.

## 4. Bit kümeleri

Bütün değerler bir evrenin altkümeleri olduğu için, onları bit dizileriyle temsil etmek en hızlısı: ∪ bir `|`, ∩ bir `&`, fark bir `& ~`. 64 öğeyi tek bir makine işlemiyle birleştiriyoruz.

```cpp
/* ---- bit kumesi ---- */
struct Kume {
    std::vector<uint64_t> w;
    int n = 0;
    Kume(int n_ = 0, bool dolu = false) : w((n_ + 63) / 64, dolu ? ~0ull : 0), n(n_) {
        if (dolu && n % 64) w.back() = (1ull << (n % 64)) - 1;
    }
    void ekle(int i) { w[i >> 6] |= 1ull << (i & 63); }
    void sil(int i) { w[i >> 6] &= ~(1ull << (i & 63)); }
    bool var(int i) const { return w[i >> 6] >> (i & 63) & 1; }
    bool operator==(const Kume &o) const { return w == o.w; }
    Kume &operator|=(const Kume &o) { for (size_t j = 0; j < w.size(); j++) w[j] |= o.w[j]; return *this; }
    Kume &operator&=(const Kume &o) { for (size_t j = 0; j < w.size(); j++) w[j] &= o.w[j]; return *this; }
    Kume &operator-=(const Kume &o) { for (size_t j = 0; j < w.size(); j++) w[j] &= ~o.w[j]; return *this; }
    int say() const { int c = 0; for (auto x : w) c += __builtin_popcountll(x); return c; }
    template <class F> void her(F f) const {
        for (size_t j = 0; j < w.size(); j++)
            for (uint64_t x = w[j]; x; x &= x - 1) f((int)(j * 64 + __builtin_ctzll(x)));
    }
};
```

## 5. Problem ve çözücü

Bir analiz kendini bir `Problem` olarak tarif ediyor: yön, buluşma, evrenin büyüklüğü, her bloğun gen ve kill kümeleri ve sınır değeri (ileri analizde girişin IN'i, geri analizde çıkışların OUT'u):

```cpp
/* ---- problem ve cozum ---- */
struct Problem {
    bool ileri;                        /* ileri: IN'den OUT'a; geri: OUT'tan IN'e */
    bool kesisim;                      /* bulusma: kesisim (her yolda) ya da birlesim (bir yolda) */
    int n;                             /* evrenin buyuklugu */
    std::vector<Kume> gen, kill;       /* Blok::sira ile indisli */
    std::vector<Kume> ek;              /* bulusmanin sonucuna eklenen (geri: phi kullanimlari) */
    Kume sinir;                        /* ileri: girisin IN'i; geri: cikislarin OUT'u */
};
struct Cozum {
    std::vector<Kume> in, out;
    int tur = 0, ziyaret = 0;          /* tur: tam gecis sayisi (sirali), ziyaret: blok hesaplama sayisi */
};
/* sirali: bloklari her turda ayni sirada dolas, degisiklik kalmayinca dur.
   fifo: degisen blogun etkiledikleri bir kuyrugun sonuna.
   oncelikli: is listesinden her zaman verilen sirada en once gelen blok alinir. */
enum class Strateji { sirali, fifo, oncelikli };
Cozum coz(const std::vector<Blok *> &bloklar, const Problem &p, Strateji s,
          const std::function<void(int, const Cozum &)> &iz = nullptr);
```

`ek`, geri analizlerde buluşmanın sonucuna eklenen ayrı bir küme. Yalnızca SSA'daki φ-fonksiyonları için gerekiyor: bir φ'nin işleneni bloğun içinde değil, ilgili öncülün **sonunda** okunuyor (Ders 16.5 ve 16.8).

Çözücü:

```cpp
/* ---- 1. cozucu ---- */
Cozum coz(const std::vector<Blok *> &B, const Problem &p, Strateji strateji,
          const std::function<void(int, const Cozum &)> &iz) {
    Cozum c;
    c.in.assign(B.size(), Kume(p.n, p.kesisim));    /* baslangic: kesisimde tepe (hepsi), birlesimde dip (bos) */
    c.out = c.in;
    Blok *giris = nullptr;
    for (Blok *b : B) if (b->sira == 0) giris = b;
    auto hesapla = [&](Blok *b) {                    /* blogu yeniden hesapla; degisti mi? */
        int i = b->sira;
        const std::vector<Blok *> &komsu = p.ileri ? b->onc : b->son;
        Kume x(p.n, p.kesisim);
        bool sinirda = p.ileri ? b == giris : b->son.empty();
        if (sinirda) { if (p.kesisim) x &= p.sinir; else x |= p.sinir; }
        for (Blok *k : komsu) {
            const Kume &v = p.ileri ? c.out[k->sira] : c.in[k->sira];
            if (p.kesisim) x &= v; else x |= v;
        }
        if (!p.ek.empty()) x |= p.ek[i];
        Kume y = x;
        y -= p.kill[i];
        y |= p.gen[i];
        Kume &giren = p.ileri ? c.in[i] : c.out[i], &cikan = p.ileri ? c.out[i] : c.in[i];
        giren = x;
        bool degisti = !(y == cikan);
        cikan = y;
        c.ziyaret++;
        return degisti;
    };
    if (strateji == Strateji::sirali) {
        for (bool degisti = true; degisti;) {
            degisti = false;
            for (Blok *b : B) degisti |= hesapla(b);
            c.tur++;
            if (iz) iz(c.tur, c);
        }
        return c;
    }
    std::vector<int> yer(B.size());                 /* blogun verilen siradaki yeri */
    for (size_t j = 0; j < B.size(); j++) yer[B[j]->sira] = (int)j;
    std::deque<int> kuyruk;                         /* fifo */
    std::set<int> oncelik;                          /* oncelikli: en kucuk yer once */
    std::vector<bool> listede(B.size(), true);
    for (size_t j = 0; j < B.size(); j++) { kuyruk.push_back((int)j); oncelik.insert((int)j); }
    while (strateji == Strateji::fifo ? !kuyruk.empty() : !oncelik.empty()) {
        int j;
        if (strateji == Strateji::fifo) { j = kuyruk.front(); kuyruk.pop_front(); }
        else { j = *oncelik.begin(); oncelik.erase(oncelik.begin()); }
        Blok *b = B[j];
        listede[b->sira] = false;
        if (!hesapla(b)) continue;
        for (Blok *k : p.ileri ? b->son : b->onc)   /* degisen blogun etkiledikleri */
            if (!listede[k->sira]) {
                listede[k->sira] = true;
                kuyruk.push_back(yer[k->sira]); oncelik.insert(yer[k->sira]);
            }
    }
    return c;
}

std::string kume_yaz(const Fonksiyon &f, const Kume &k) {
    std::string s = "{";
    k.her([&](int r) { s += (s.size() > 1 ? ", " : "") + f.yazmac_adi(r); });
    return s + "}";
}
```

`hesapla` bir bloğun denklemini bir kez uygular: komşuların değerlerini buluşturur, aktarımı uygular, değişip değişmediğini söyler. Üç strateji var:

- **Sıralı (round-robin):** bütün blokları verilen sırada dolaş; hiçbiri değişmediyse dur. Son tur hep "değişiklik yok"u doğrulamak için.
- **FIFO iş listesi:** başta bütün bloklar listede. Değişen bir bloğun etkilediği bloklar (ileri analizde ardılları) listenin sonuna eklenir.
- **Öncelikli iş listesi:** listede her zaman verilen sırada en önce gelen blok alınır.

## 6. Sıranın etkisi

Hangi sırada dolaştığımız sonucu değiştirmez (sabit nokta tek) ama işi değiştirir. İleri bir analizde bir bloğu öncüllerinden önce hesaplarsak, öncüllerin henüz boş olan değerlerini kullanır ve sonra yeniden hesaplanmak zorunda kalır. İyi sıra ileri analizler için ters sonsıra (Ders 16.3), geri analizler için onun tersi, yani sonsıra. `-analiz=sira` iki analizi (canlılık ve erişen tanımlar, Ders 16.5–16.6) iyi sırada, kötü sırada (tam tersinde) ve iki iş listesiyle çözüp kaç blok hesabı yapıldığını sayıyor:

```text
$ ./minic -analiz=sira -f=hizli_sirala testler/ozyineleme.c
hizli_sirala: 12 blok
                         canlilik (geri)          erisen tanimlar (ileri)
  sirali, iyi sira        4 tur,  48 hesap          4 tur,  48 hesap
  sirali, kotu sira       6 tur,  72 hesap          8 tur,  96 hesap
  is listesi, fifo                27 hesap                  36 hesap
  is listesi, oncelikli           26 hesap                  39 hesap
$ ./minic -analiz=sira -f=read_int testler/vki.c
read_int: 12 blok
                         canlilik (geri)          erisen tanimlar (ileri)
  sirali, iyi sira        2 tur,  24 hesap          3 tur,  36 hesap
  sirali, kotu sira       2 tur,  24 hesap          9 tur, 108 hesap
  is listesi, fifo                13 hesap                  20 hesap
  is listesi, oncelikli           13 hesap                  19 hesap
$ ./minic -analiz=sira -f=main testler/kontrol.c
main: 63 blok
                         canlilik (geri)          erisen tanimlar (ileri)
  sirali, iyi sira        3 tur, 189 hesap          3 tur, 189 hesap
  sirali, kotu sira       6 tur, 378 hesap         31 tur, 1953 hesap
  is listesi, fifo                78 hesap                 251 hesap
  is listesi, oncelikli           78 hesap                 239 hesap
```

Ölçümün söyledikleri:

- **Kötü sıra pahalı.** `kontrol.c`'nin 63 bloklu `main`'inde erişen tanımlar iyi sırada 3 turda, ters sırada 31 turda bitiyor: on kat iş. Ters sırada her tur bilgiyi yalnızca bir blok ileri taşıyor.
- **Kam–Ullman sınırı tutuyor.** İyi sırada tur sayıları 2–4. `main`'in 7 döngüsünün hiçbiri iç içe değil (*d* = 1): 3 tur. `read_int`'in tek döngüsü var: 2 ve 3 tur. `hizli_sirala`'da dıştaki döngünün içinde iki iç döngü var (*d* = 2): 4 tur. Ders 16.15'te bu döngüleri `-analiz=dongu` ile göreceğiz.
- **İş listesi her zaman kazanmıyor.** İş listesi değişmeyen blokları yeniden hesaplamıyor, ama `main`'in erişen tanımlarında iki iş listesi de (251 ve 239 hesap) sıralı çözümden (189) fazla iş yapıyor. Sebep: bir döngünün başı değişince, gövdenin blokları listeye yeniden giriyor ve döngü içinde yeni bilgi yayıldıkça aynı bloklar birkaç kez hesaplanıyor; sıralı çözümde ise ikinci tur bütün döngüleri birlikte, tek geçişte düzeltiyor. Küçük fonksiyonlarda iş listesi yarı yarıya daha az iş yapıyor.

Kitaplar iş listesini daha verimli diye anlatır ve çoğu zaman öyledir; bu ölçüm, "daha az iş" iddiasının ölçülmesi gereken bir iddia olduğunu gösteriyor. Bu fazdaki analizler öncelikli iş listesini kullanıyor; `-iz` seçeneğiyle izlenen canlılık analizi ise turları göstermek için sıralı çözümü.

## 7. Aynı çerçevede baskınlık

Çerçevenin genelliğini görmek için Ders 9'daki baskınlık tanımına bakalım: *a*, *b*'ye baskın (dominates) ise girişten *b*'ye giden her yol *a*'dan geçer. Bunu bir ileri, ∩ analizi olarak yazabiliriz: evren bloklar, her blok kendini üretir, hiçbir şeyi öldürmez:

$$\text{Dom}(B) = \{B\} \cup \bigcap_{P \in \text{önc}(B)} \text{Dom}(P), \qquad \text{Dom}(\text{giriş}) = \{\text{giriş}\}$$

Ders 16.7'de baskınlık ağacını daha hızlı bir algoritmayla hesaplayıp sonucu bu çözücüyle karşılaştıracağız. Problem tarifi dört satır:

```cpp
    Problem p{true, true, n, {}, {}, {}, Kume(n)};
    p.gen.assign(n, Kume(n)); p.kill = p.gen;
    for (Blok *b : sira) p.gen[b->sira].ekle(b->sira);
    Cozum c = coz(sira, p, Strateji::sirali);
```

---

## Alıştırmalar

**1** – "Çok kullanılan ifadeler" (very busy expressions): bir ifade, bir noktadan çıkan her yolda, işlenenleri değişmeden önce hesaplanıyorsa o noktada çok kullanılandır. Bu analiz için yönü, buluşmayı, gen ve kill'i yaz. Hangi optimizasyonda işe yarar?

**2** – ∩ analizlerinde iç blokların başlangıç değeri neden ∅ değil de *U*? Kullanılabilir ifadeleri ∅'dan başlatırsak bir döngünün içinde ne olur?

**3** – Bölüm 3'teki `x = a + b` örneğinde MOP'un `x = 3` bulduğunu, MFP'nin bulamadığını denklemlerle göster.

**4** – Kam–Ullman sınırında *d* neden "iç içe döngü sayısı" değil de "bir yoldaki geri kenar sayısı"? İç içe olmayan ama arka arkaya gelen iki döngü kaç tur gerektirir?

<details>
<summary>Cevaplar</summary>

**1** – Geri yönlü, ∩. gen[B]: B'de, işlenenleri B'de daha önce tanımlanmadan hesaplanan ifadeler; kill[B]: işlenenlerinden biri B'de tanımlanan ifadeler. Çıkışlarda sınır ∅, iç bloklarda başlangıç *U*. Kod kaldırmada (code hoisting) işe yarar: bir dallanmanın iki kolunda da hesaplanan bir ifade dallanmadan önceye taşınabilir; kod kısalır.

**2** – Döngü başının bir öncülü geri kenar. ∅'dan başlarsak döngü başının ilk hesabında geri kenarın değeri ∅ olur, ∩ de ∅ verir; döngünün içinde hiçbir ifade kullanılabilir görünmez ve bu bir sabit noktadır (∅ ∩ ... = ∅ kendi kendini doğrular). Ama en büyük sabit nokta değil: döngüye girmeden önce hesaplanıp döngüde hiç değişmeyen bir ifade aslında kullanılabilir. *U*'dan başlamak bu bilgiyi korur.

**3** – Yol 1: a = 1, b = 2 → x = 3. Yol 2: a = 2, b = 1 → x = 3. MOP iki yolun sonucunu buluşturur: 3 ⊓ 3 = 3. MFP önce birleşme noktasında a ve b'yi buluşturur: a = 1 ⊓ 2 = "sabit değil", b de öyle; sonra x = a + b'ye uygular: "sabit değil". Fark, aktarım fonksiyonunun (*x* = *a* + *b*) buluşmaya dağılmamasından.

**4** – Bilgi her turda RPO boyunca bir kez akar; yalnızca geri kenarlar bilgiyi "geriye" taşır ve her geri kenar bir tur daha gerektirir. Arka arkaya iki döngüde bir yol ikisinin de geri kenarından geçebilir ama aynı anda değil: önce birinci döngünün içinde dolanır, çıkar, sonra ikincisine girer. İkinci tur iki döngüyü de birlikte düzeltir; *d* = 1, sınır 3 tur.

</details>

---

## Kaynaklar

- Gary A. Kildall, "A Unified Approach to Global Program Optimization", POPL 1973.
- John B. Kam ve Jeffrey D. Ullman, "Global Data Flow Analysis and Iterative Algorithms", *Journal of the ACM* 23(1), 1976; "Monotone Data Flow Analysis Frameworks", *Acta Informatica* 7, 1977.
- Flemming Nielson, Hanne Riis Nielson ve Chris Hankin, *Principles of Program Analysis*, Bölüm 2.
- Cooper ve Torczon, *Engineering a Compiler*, 3. baskı, Bölüm 9.2.
- Aho, Lam, Sethi, Ullman, *Compilers*, 2. baskı, Bölüm 9.2–9.3.

**Sıradaki ders:** Canlılık analizi. Use ve def kümeleri, geri yönlü çözüm, iterasyonların iz tablosu, komut düzeyinde canlılık ve ilk değeri verilmemiş değişkenleri bulmak.
