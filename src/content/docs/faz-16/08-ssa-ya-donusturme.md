---
title: "16.8 SSA'ya dönüştürme"
description: "Statik tek atama (SSA) biçimi: her yazmacın tek bir tanımı ve birleşme noktalarında φ-fonksiyonları. Cytron ve arkadaşlarının algoritması: φ'leri yinelenmiş baskınlık sınırına yerleştirmek ve baskınlık ağacında yığınlarla yeniden adlandırmak; minimal, yarı budanmış ve budanmış SSA ve test programlarındaki φ sayıları; Braun ve arkadaşlarının baskınlık sınırı gerektirmeyen yöntemi, mühürlenmemiş bloklar ve önemsiz φ'lerin silinmesi; iki yöntemin bütün testlerde aynı sayıda φ üretmesi."
---

Ders 16.6'da kullanım-tanım zincirlerinin optimizasyonların temeli olduğunu, ama bellekte kare biçiminde büyüdüğünü gördük. **Statik tek atama** (static single assignment, SSA) biçimi bu bilgiyi IR'ın kendisine gömüyor: programdaki her yazmaç **tek bir yerde** tanımlanıyor. Bir değişken birden çok kez atanıyorsa her atama yeni bir **sürüm** üretiyor (`x.1`, `x.2`, ...). Böylece bir kullanımın hangi tanımdan geldiği yazmacın adından okunuyor; ud zinciri her zaman tek elemanlı. Bugünkü derleyicilerin neredeyse hepsi (LLVM, GCC'nin GIMPLE'ı, HotSpot, V8, Go) optimizasyonlarını SSA üzerinde yapıyor. Bu derste programı SSA'ya iki farklı algoritmayla çeviriyoruz.

---

## 1. φ-fonksiyonları

Düz kodda sürümler kolay: `x = 1; x = x + 1;` → `x.1 = 1; x.2 = x.1 + 1`. Zorluk birleşme noktalarında. `if (c) x = 1; else x = 2; y = x;`'de `y`'nin okuduğu `x`, hangi yoldan gelindiğine bağlı olarak `x.1` ya da `x.2`. SSA bunu bir **φ-fonksiyonu** ile çözer:

```text
x.3 = phi [x.1, B_dogru], [x.2, B_yanlis]
y.1 = x.3
```

φ, bloğa hangi öncülden gelindiyse o öncüle karşılık gelen değeri seçer. Gerçek bir makine komutu değil; bir bloğun başındaki bütün φ'ler aynı anda, bloğa girerken değerlenir (Ders 16.2'deki IR yorumlayıcısı onları böyle çalıştırıyor). Ders 16.9'da φ'leri gerçek kopyalara çevireceğiz.

## 2. Cytron algoritması: φ'leri yerleştirmek

Bir `x` değişkeni için φ nereye gerekir? Ders 16.7'nin cevabı: `x`'in bir tanımının bulunduğu bloğun **baskınlık sınırına**. Orası `x`'in o tanımının başka tanımlarla buluşabildiği ilk yer. Ama koyduğumuz φ da yeni bir `x` tanımı; o da kendi baskınlık sınırında bir φ gerektirir. Bu yüzden **yinelenmiş baskınlık sınırı** (DF⁺): tanım bloklarından başla, sınıra φ koy, φ koyduğun bloğu da tanım blokları arasına ekle, değişiklik kalmayana kadar sürdür.

```cpp
/* ---- 1. Cytron: phi yerlestirme ---- */
int ssa_cytron(Fonksiyon &f, SsaCesidi cesit) {
    degiskenleri_isaretle(f);
    int V = (int)f.yz.size();
    std::vector<std::set<Blok *>> tanim_yeri(V);
    std::vector<bool> kuresel(V, false);         /* yari budanmis: bir blokta tanimindan once okunanlar */
    for (auto &b : f.bloklar) {
        std::set<int> tanimli;
        for (auto &k : b->k) {
            for (int u : kullanimlar(k)) if (!tanimli.count(u)) kuresel[u] = true;
            if (k.h >= 0) { tanimli.insert(k.h); tanim_yeri[k.h].insert(b.get()); }
        }
    }
    Baskinlik d = baskinlik(f);
    Canlilik c;
    if (cesit == SsaCesidi::budanmis) c = canlilik(f);
    int eklenen = 0;
    for (int v = 0; v < V; v++) {
        if (!f.yz[v].degisken) continue;         /* gecici degerler zaten tek tanimli */
        if (cesit == SsaCesidi::yari && !kuresel[v]) continue;
        std::set<Blok *> phi_var;
        std::vector<Blok *> is(tanim_yeri[v].begin(), tanim_yeri[v].end());
        while (!is.empty()) {
            Blok *x = is.back(); is.pop_back();
            for (Blok *y : d.siniri(x)) {
                if (phi_var.count(y)) continue;
                if (cesit == SsaCesidi::budanmis && !c.c.in[y->sira].var(v)) continue;   /* y'de olu: phi gereksiz */
                phi_var.insert(y);
                Komut phi(Op::phi);
                phi.h = v; phi.k = v; phi.tip = f.yz[v].tip;
                for (Blok *o : y->onc) { phi.a.push_back(Isl::Y(v)); phi.b.push_back(o); }
                y->k.insert(y->k.begin(), phi);
                eklenen++;
                if (!tanim_yeri[v].count(y)) is.push_back(y);
            }
        }
    }
```

Üç çeşit var:

- **Minimal SSA** (Cytron 1991): DF⁺'daki her bloğa, değişken orada kullanılsın ya da kullanılmasın, bir φ. "Minimal" adı sözdizimsel: aynı tanımları birleştirmek için gereken en az φ, ama bazıları **ölü**.
- **Yarı budanmış SSA** (Briggs ve diğerleri 1998): yalnızca "küresel" değişkenler için φ: en az bir blokta, o blokta tanımlanmadan **önce** okunan değişkenler. Bir bloğun içinde doğup ölen geçiciler hiç φ almıyor. Hesabı çok ucuz (bir geçiş).
- **Budanmış SSA** (Choi, Cytron, Ferrante 1991): bir φ ancak değişken o bloğun girişinde **canlı**ysa (Ders 16.5). Ölü φ hiç yok, ama canlılık analizi gerekiyor.

## 3. Cytron algoritması: yeniden adlandırma

φ'ler yerleşince her tanım yeni bir sürüm alıyor ve her kullanım, kendisine ulaşan sürümün adını alıyor. "Ulaşan sürüm": baskınlık ağacında en yakın atadaki tanım. Bu yüzden baskınlık ağacını derinlik öncelikli dolaşıyoruz ve her değişken için bir **yığın** tutuyoruz:

1. Bloğa girince her tanım (φ'ler dahil) yeni bir sürüm oluşturur ve yığına itilir.
2. Her kullanım yığının tepesindeki sürümü alır.
3. Bloğun CFG'deki ardıllarının φ'lerinde, bu bloktan gelen işlenen yığının tepesiyle doldurulur.
4. Baskınlık ağacındaki çocuklar dolaşılır.
5. Bloktan çıkarken bu bloğun ittikleri yığından atılır.

Yığın boşsa değişken o yolda hiç tanımlanmamış demektir; Ders 16.2'deki IR yorumlayıcısıyla tutarlı olarak 0 sabiti kullanılıyor (`yigin[v].empty() ? Isl::S(0)`). Geçici değerler (`t5` gibi) zaten bir kez tanımlandığı için yeniden adlandırılmıyor; yalnızca `degisken` olarak işaretli yazmaçlar sürüm alıyor. Döngü açmanın (Ders 16.17) kopyaladığı geçiciler birden çok kez tanımlanabildiği için, birden çok tanımı olan her yazmaç baştan değişken sayılıyor (`degiskenleri_isaretle`).

Sonuç, Ders 16.7'deki `enbuyuk_fark` için:

```text
$ ./minic -p=ssa -f=enbuyuk_fark ornekler/f16/enbuyuk.c
fonk enbuyuk_fark(a, n)
B0:
    a.1 = param 0
    n.1 = param 1
    t1 = topla.ptr a.1, 0
    enk.1 = yukle.i32 [t1]
    t3 = topla.ptr a.1, 0
    enb.1 = yukle.i32 [t3]
    i.1 = 1
    atla B1
B1:                                ; onculler: B0 B6
    i.2 = phi [i.1, B0], [i.3, B6]
    enb.2 = phi [enb.1, B0], [enb.4, B6]
    enk.2 = phi [enk.1, B0], [enk.4, B6]
    t5 = kucuk.i32 i.2, n.1
    dal t5, B2, B7
B2:                                ; onculler: B1
    t6 = carp.i64 i.2, 4
    t7 = topla.ptr a.1, t6
    t8 = yukle.i32 [t7]
    t9 = kucuk.i32 t8, enk.2
    dal t9, B3, B4
B3:                                ; onculler: B2
    t10 = carp.i64 i.2, 4
    t11 = topla.ptr a.1, t10
    enk.3 = yukle.i32 [t11]
    atla B6
B4:                                ; onculler: B2
    t13 = carp.i64 i.2, 4
    t14 = topla.ptr a.1, t13
    t15 = yukle.i32 [t14]
    t16 = buyuk.i32 t15, enb.2
    dal t16, B5, B6
B5:                                ; onculler: B4
    t17 = carp.i64 i.2, 4
    t18 = topla.ptr a.1, t17
    enb.3 = yukle.i32 [t18]
    atla B6
B6:                                ; onculler: B3 B4 B5
    enb.4 = phi [enb.2, B3], [enb.2, B4], [enb.3, B5]
    enk.4 = phi [enk.3, B3], [enk.2, B4], [enk.2, B5]
    t20 = i.2
    i.3 = topla.i32 t20, 1
    atla B1
B7:                                ; onculler: B1
    t22 = cikar.i32 enb.2, enk.2
    don t22
```

Ders 16.7'nin baskınlık sınırlarıyla karşılaştıralım. `enk` ve `enb` B3 ve B5'te tanımlanıyor; DF(B3) = DF(B5) = {B6}: B6'da `enk.4` ve `enb.4` için φ. Bu φ'ler yeni tanımlar; DF(B6) = {B1}: B1'de `enk.2`, `enb.2` için φ. `i` B6'da tanımlanıyor: B1'de `i.2` için φ. Beş φ. `t20 = i.2; i.3 = topla t20, 1` ikilisi, Ders 16.2'deki son ek `++` kopyasının SSA'daki hali; Ders 16.9'daki kopya yayma onu tek komuta indirecek.

## 4. Üç çeşidin farkı

Faz 15'in bağlı liste testindeki `ters`:

```c
struct Dugum *ters(struct Dugum *bas) {
    struct Dugum *onceki = 0;
    while (bas) { struct Dugum *s = bas->sonraki; bas->sonraki = onceki; onceki = bas; bas = s; }
    return onceki;
}
```

```text
$ ./minic -p=ssa-minimal -f=ters testler/bagli_liste.c
fonk ters(bas)
B0:
    bas.1 = param 0
    onceki.1 = 0
    atla B1
B1:                                ; onculler: B0 B2
    s.1 = phi [0, B0], [s.2, B2]
    onceki.2 = phi [onceki.1, B0], [onceki.3, B2]
    bas.2 = phi [bas.1, B0], [bas.3, B2]
    dal bas.2, B2, B3
B2:                                ; onculler: B1
    t1 = topla.ptr bas.2, 8
    s.2 = yukle.ptr [t1]
    t3 = topla.ptr bas.2, 8
    sakla.ptr [t3], onceki.2
    onceki.3 = bas.2
    bas.3 = s.2
    atla B1
B3:                                ; onculler: B1
    don onceki.2
```

`s.1 = phi [0, B0], [s.2, B2]` ölü: `s` döngü gövdesinin içinde bildiriliyor, her turda okunmadan önce yeniden atanıyor ve B1'de hiç okunmuyor. Minimal SSA, `s`'nin B2'deki tanımının baskınlık sınırı B1 olduğu için oraya yine de bir φ koyuyor. Budanmış SSA `s`'nin B1'in girişinde canlı olmadığını görüp koymuyor; yarı budanmış SSA ise `s`'nin her blokta okunmadan önce tanımlandığını görüp hiç aday saymıyor.

Test programlarının bütün fonksiyonlarında dört yöntemin φ sayıları (`-analiz=phi` her yöntemi IR'ın ayrı bir kopyasında çalıştırıp sonucu doğruluyor):

```text
$ for f in testler/*.c; do ./minic -analiz=phi $f; done
  main              4 blok  minimal   2  yari budanmis   2  budanmis   2  Braun   2
  ekle              1 blok  minimal   0  yari budanmis   0  budanmis   0  Braun   0
  ters              4 blok  minimal   3  yari budanmis   2  budanmis   2  Braun   2
  sirali_ekle       8 blok  minimal   1  yari budanmis   1  budanmis   1  Braun   1
  yaz               4 blok  minimal   1  yari budanmis   1  budanmis   1  Braun   1
  main             13 blok  minimal   8  yari budanmis   7  budanmis   7  Braun   7
  main             11 blok  minimal   4  yari budanmis   4  budanmis   3  Braun   3
  uzunluk           4 blok  minimal   2  yari budanmis   2  budanmis   2  Braun   2
  kopyala           4 blok  minimal   2  yari budanmis   2  budanmis   2  Braun   2
  karsilastir       5 blok  minimal   2  yari budanmis   2  budanmis   2  Braun   2
  ters_cevir        4 blok  minimal   3  yari budanmis   2  budanmis   2  Braun   2
  topla             7 blok  minimal   5  yari budanmis   5  budanmis   4  Braun   4
  main             15 blok  minimal   4  yari budanmis   4  budanmis   4  Braun   4
  yan_etki          1 blok  minimal   0  yari budanmis   0  budanmis   0  Braun   0
  gun_sayisi        9 blok  minimal   0  yari budanmis   0  budanmis   0  Braun   0
  main             63 blok  minimal  23  yari budanmis  23  budanmis  22  Braun  22
  fib               4 blok  minimal   1  yari budanmis   1  budanmis   1  Braun   1
  ack               5 blok  minimal   0  yari budanmis   0  budanmis   0  Braun   0
  hanoi             3 blok  minimal   0  yari budanmis   0  budanmis   0  Braun   0
  hizli_sirala     12 blok  minimal   8  yari budanmis   6  budanmis   6  Braun   6
  vezir            11 blok  minimal   3  yari budanmis   3  budanmis   3  Braun   3
  main             12 blok  minimal   6  yari budanmis   6  budanmis   6  Braun   6
  topla             1 blok  minimal   0  yari budanmis   0  budanmis   0  Braun   0
  alan              1 blok  minimal   0  yari budanmis   0  budanmis   0  Braun   0
  tasi              1 blok  minimal   0  yari budanmis   0  budanmis   0  Braun   0
  sifir             1 blok  minimal   0  yari budanmis   0  budanmis   0  Braun   0
  main              4 blok  minimal   2  yari budanmis   2  budanmis   2  Braun   2
  print_fixed2      1 blok  minimal   0  yari budanmis   0  budanmis   0  Braun   0
  read_int         12 blok  minimal   1  yari budanmis   1  budanmis   1  Braun   1
  bmi_x100          1 blok  minimal   0  yari budanmis   0  budanmis   0  Braun   0
  ideal_weight      3 blok  minimal   0  yari budanmis   0  budanmis   0  Braun   0
  daily_calories   14 blok  minimal   2  yari budanmis   2  budanmis   2  Braun   2
  skip_line         5 blok  minimal   1  yari budanmis   1  budanmis   1  Braun   1
  ask               9 blok  minimal   0  yari budanmis   0  budanmis   0  Braun   0
  show_bmi         12 blok  minimal   0  yari budanmis   0  budanmis   0  Braun   0
  show_ideal_weight    5 blok  minimal   0  yari budanmis   0  budanmis   0  Braun   0
  show_calories    11 blok  minimal   0  yari budanmis   0  budanmis   0  Braun   0
  main             12 blok  minimal   2  yari budanmis   2  budanmis   2  Braun   2
```

Farklar küçük: MiniC'de değişkenler çoğu zaman kullanıldıkları kapsamda bildiriliyor ve ölü φ'ler azalıyor. `kontrol.c`'nin `main`'inde minimal SSA 23, budanmış 22 φ üretiyor; `ozyineleme.c`'nin `hizli_sirala`'sında 8'e karşı 6. Büyük, eski tarz C kodunda (bütün değişkenler fonksiyonun başında bildirilmiş) fark çok daha büyük olur: Briggs ve arkadaşlarının ölçümünde minimal SSA'daki φ'lerin önemli bir kısmı ölüydü.

## 5. Braun algoritması

Cytron algoritması baskınlık ağacına, baskınlık sınırına ve budanmış hali için canlılığa ihtiyaç duyuyor. Braun, Buchwald, Hack, Leißa, Mallon ve Zwinkau (2013) çok daha basit bir yöntem önerdi: blokları bir kez dolaşırken, bir değişken okunduğunda onun **o anki tanımını** geriye doğru, öncüllerde arayarak bul.

- `oku(x, B)`: B'de `x` yazıldıysa son yazılan değer. Yoksa: B'nin tek öncülü varsa oradan oku. Birden çok öncülü varsa B'ye bir φ koy, öncüllerden okuyup φ'nin işlenenlerini doldur.
- Bir döngünün başında geri kenarın öncülü henüz işlenmemiş olabilir. Bunun için bloklar **mühürlenir**: bir bloğun bütün öncülleri işlendiyse blok mühürlü. Mühürlenmemiş bir blokta okunan değişken için işlenensiz bir φ bırakılıyor; blok mühürlenince eksik φ'lerin işlenenleri dolduruluyor.
- **Önemsiz φ**: bütün işlenenleri aynı değer (ya da φ'nin kendisi) olan bir φ gereksiz; o değerle değiştirilip siliniyor. Bu, φ'yi kullanan başka φ'leri de önemsiz yapabilir; onlar da denetleniyor.

```cpp
/* ---- 2. Braun: bloklari ters sonsirada doldur; bir blogun butun onculleri dolunca blok "muhurlenir" ---- */
int ssa_braun(Fonksiyon &f) {
    degiskenleri_isaretle(f);
    struct Phi { Blok *b; int v, r; std::vector<Isl> isl; std::vector<Blok *> nereden; std::vector<int> kullanan; bool silindi = false; Isl yerine; };
    std::vector<Phi> phiq;
    std::map<int, int> phi_no;                   /* phi yazmaci -> phiq indisi */
    std::map<std::pair<int, Blok *>, Isl> guncel;   /* (degisken, blok) -> o blogun sonundaki deger */
    std::set<Blok *> muhurlu, dolu;
    std::map<Blok *, std::vector<std::pair<int, int>>> eksik;   /* muhurlenmemis bloktaki eksik phi'ler */
    int V = (int)f.yz.size();
    std::vector<int> sayac(V, 0);

    std::function<Isl(Isl)> coz_ = [&](Isl i) {  /* silinmis phi'lerin yerine gecen degerleri izle */
        while (!i.sabit() && phi_no.count(i.r) && phiq[phi_no[i.r]].silindi) i = phiq[phi_no[i.r]].yerine;
        return i;
    };
    auto yeni_phi = [&](Blok *b, int v) {
        int r;
        yeni_surum_adi(f, v, sayac, r);
        phi_no[r] = (int)phiq.size();
        phiq.push_back({b, v, r, {}, {}, {}, false, {}});
        return r;
    };
    std::function<Isl(int, Blok *)> oku;
    std::function<Isl(int)> onemsiz_mi = [&](int p) -> Isl {   /* tryRemoveTrivialPhi */
        Isl ayni; bool var = false;
        for (Isl i : phiq[p].isl) {
            i = coz_(i);
            if ((var && i == ayni) || (!i.sabit() && i.r == phiq[p].r)) continue;
            if (var) return Isl::Y(phiq[p].r);   /* iki farkli deger birlesiyor: gercek phi */
            ayni = i; var = true;
        }
        if (!var) ayni = Isl::S(0);              /* hic tanim yok: tanimsiz */
        phiq[p].silindi = true; phiq[p].yerine = ayni;
        if (!ayni.sabit() && phi_no.count(ayni.r))   /* bu phi'yi kullananlar artik yerine geceni kullaniyor */
            for (int k : phiq[p].kullanan) phiq[phi_no[ayni.r]].kullanan.push_back(k);
        for (int k : std::vector<int>(phiq[p].kullanan))
            if (k != p && !phiq[k].silindi) onemsiz_mi(k);
        return ayni;
    };
    auto islenen_ekle = [&](int p) {
        for (Blok *o : phiq[p].b->onc) {
            Isl i = oku(phiq[p].v, o);
            phiq[p].isl.push_back(i); phiq[p].nereden.push_back(o);
            i = coz_(i);
            if (!i.sabit() && phi_no.count(i.r)) phiq[phi_no[i.r]].kullanan.push_back(p);
        }
        return onemsiz_mi(p);
    };
    oku = [&](int v, Blok *b) -> Isl {
        auto it = guncel.find({v, b});
        if (it != guncel.end()) return coz_(it->second);
        Isl deger;
        if (!muhurlu.count(b)) {                 /* onculler henuz bilinmiyor: bos bir phi birak */
            int r = yeni_phi(b, v);
            eksik[b].push_back({v, phi_no[r]});
            deger = Isl::Y(r);
        } else if (b->onc.size() == 1) deger = oku(v, b->onc[0]);
        else if (b->onc.empty()) deger = Isl::S(0);
        else {
            int r = yeni_phi(b, v);
            guncel[{v, b}] = Isl::Y(r);          /* donguleri kirmak icin once yaz */
            deger = islenen_ekle(phi_no[r]);
        }
        guncel[{v, b}] = deger;
        return deger;
    };
    auto muhurle = [&](Blok *b) {
        muhurlu.insert(b);
        for (auto [v, p] : eksik[b]) islenen_ekle(p);
        eksik.erase(b);
    };

    auto sira = ters_sonsira(f);
    muhurle(f.giris());
    for (Blok *b : sira) {
        for (auto &k : b->k) {
            for (auto &i : k.a) if (!i.sabit() && f.yz[i.r].degisken) i = oku(i.r, b);
            if (k.h >= 0 && k.h < V && f.yz[k.h].degisken) {
                int v = k.h;
                yeni_surum_adi(f, v, sayac, k.h);
                guncel[{v, b}] = Isl::Y(k.h);
            }
        }
        dolu.insert(b);
        for (Blok *s : sira) {
            if (muhurlu.count(s)) continue;
            bool hepsi = true;
            for (Blok *o : s->onc) hepsi &= dolu.count(o) > 0;
            if (hepsi) muhurle(s);
        }
    }
    /* phi'leri bloklara yerlestir ve butun islenenleri son hallerine cevir */
    int eklenen = 0;
    std::map<Blok *, std::vector<Komut>> philer;
    for (auto &p : phiq) {
        if (p.silindi) continue;
        Komut k(Op::phi);
        k.h = p.r; k.k = p.v; k.tip = f.yz[p.v].tip;
        for (size_t j = 0; j < p.isl.size(); j++) { k.a.push_back(p.isl[j]); k.b.push_back(p.nereden[j]); }
        philer[p.b].push_back(k);
        eklenen++;
    }
    for (auto &b : f.bloklar) {
        auto &v = philer[b.get()];
        b->k.insert(b->k.begin(), v.begin(), v.end());
        for (auto &k : b->k) for (auto &i : k.a) i = coz_(i);
    }
    for (int v = 0; v < V; v++) if (f.yz[v].degisken) f.yz[v].degisken = false;
    f.ssa = true;
    if (gecis_izi) fprintf(stderr, "  %s: %d phi (%zu olusturuldu, %d onemsiz cikti)\n", f.s->ad, eklenen, phiq.size(), (int)phiq.size() - eklenen);
    return eklenen;
}

int ssa_gecisi(Fonksiyon &f) { return ssa_cytron(f, SsaCesidi::budanmis); }
int ssa_minimal(Fonksiyon &f) { return ssa_cytron(f, SsaCesidi::minimal); }
int ssa_yari(Fonksiyon &f) { return ssa_cytron(f, SsaCesidi::yari); }
```

Silinen φ'lerin yerine geçen değerler `coz_` ile tembelce izleniyor: bir φ silindiğinde onu kullananları hemen değiştirmek yerine bir "yerine" bağlantısı bırakılıyor, en sonda bütün işlenenler son hallerine çevriliyor. Makale bunun yerine her φ'nin kullanıcı listesini tutup hemen değiştirmeyi öneriyor; iki yol aynı sonuca götürüyor.

```text
$ ./minic -iz -p=ssa-braun ornekler/f16/enbuyuk.c
  enbuyuk_fark: 5 phi (10 olusturuldu, 5 onemsiz cikti)
  main: 0 phi (0 olusturuldu, 0 onemsiz cikti)
[ssa-braun: 5 degisiklik]
```

Braun yöntemi `enbuyuk_fark` için 10 φ oluşturdu, 5'i önemsiz çıkıp silindi, kalan 5 Cytron'un budanmış SSA'sıyla aynı. Makalenin teoremi: indirgenebilir bir CFG'de önemsiz φ'leri silmek budanmış ve minimal SSA verir. MiniC'nin CFG'leri hep indirgenebilir (Ders 16.15) ve yukarıdaki tabloda Braun sütunu her fonksiyonda budanmış sütunla aynı. Sürüm numaralarında boşluklar olabiliyor (silinen φ'ler de bir numara almıştı).

Braun yönteminin asıl avantajı, SSA'yı doğrudan AST'den, IR üretilirken kurabilmesi: önce SSA olmayan bir IR üretip sonra dönüştürmeye gerek kalmıyor. LLVM'in MLIR'ı, Go derleyicisi ve birçok JIT derleyici bu yöntemi ya da bir türevini kullanıyor; Clang ise önce `alloca`/`load`/`store` üretip `mem2reg` ile Cytron'a yakın bir yolla dönüştürüyor.

## 6. Doğrulama

Her SSA geçişinden sonra Ders 16.1'deki doğrulayıcı iki SSA kuralını denetliyor: her yazmaç tek bir kez tanımlanıyor ve her kullanım tanımı tarafından baskınlanıyor (φ işlenenleri için: tanım, işlenenin geldiği öncül bloğa baskın). SSA'daki IR'ı doğrudan çalıştırabildiğimiz için anlamı da sınıyoruz: dört yöntemle SSA'ya geçilmiş IR, sekiz testin hepsinde Clang'la aynı çıktıyı veriyor:

```text
$ EK_KIPLER="ssa ssa-minimal ssa-yari ssa-braun" ./test.sh
8 test gecti, 0 test kaldi
```

---

## Alıştırmalar

**1** – `int f(int c) { int x = 0; if (c) x = 1; return x; }` için SSA'yı elle yaz. φ nerede? Sonra `-p=ssa` ile karşılaştır.

**2** – Minimal SSA'nın ölü φ'leri programın anlamını bozar mı? Neden yine de istenmez?

**3** – Cytron'un yeniden adlandırmasında baskınlık ağacı yerine CFG'de derinlik öncelikli dolaşsak ne bozulurdu? `enbuyuk_fark`'ta B6'nın `enk` için okuyacağı sürümü düşün.

**4** – Braun yönteminde bir bloğu mühürlemeden önce `oku` neden işlenensiz bir φ bırakıyor? Mühürlemeyi beklemeden öncüllere bakmak neden yanlış olurdu?

<details>
<summary>Cevaplar</summary>

**1** – `x.1 = 0` B0'da, `x.2 = 1` `if`'in gövdesinde; birleşme bloğunda `x.3 = phi [x.1, B0], [x.2, B1]` ve `don x.3`. MiniC'de `x.1 = 0` yerine φ'ye doğrudan 0 sabiti girebilir (Ders 16.9'daki kopya yayma).

**2** – Bozmaz: ölü bir φ'nin değeri hiç okunmaz. Ama yer kaplar, analizlerin işini artırır ve Ders 16.9'da gereksiz kopyalara dönüşür. Ayrıca ölü bir φ, ölü olmayan bir değeri "canlı tutar" görünür ve yazmaç ataması gibi işlerde girişim yaratır. Ölü kod eliminasyonu onları sonradan silebilir; budanmış SSA hiç üretmez.

**3** – CFG'de derinlik öncelikli dolaşmada B3'ü işleyip ittiğimiz `enk.3` sürümünü B3'ten çıkarken atardık; sorun yok. Ama B4 → B5 → B6 sırasında B6'ya ilk ulaşıldığında yığının tepesinde B4'ün yolundaki son tanım olurdu ve B6'nın φ olmayan kullanımları o yola özgü bir sürümü okurdu. Baskınlık ağacında ise B6, B2'nin çocuğu: B6'ya girerken yığında yalnızca B6'ya baskın blokların tanımları (ve B6'nın kendi φ'leri) var; bu da tam olarak B6'ya her yoldan ulaşan sürümler.

**4** – Mühürlenmemiş bir bloğun bütün öncülleri henüz bilinmiyor: döngü başında geri kenarın kaynağı (gövdenin sonu) daha işlenmedi ve orada `x`'in hangi sürümünün olacağı bilinmiyor. Şimdiden öncüllere bakıp bir değer seçmek, gövdede `x` değiştiğinde yanlış olurdu. İşlenensiz φ bir yer tutucu: değeri "bu bloğa gelen `x`" diye adlandırıyor, mühürlenince gerçek işlenenleriyle dolduruluyor; gerekmediği anlaşılırsa önemsiz φ olarak siliniyor.

</details>

---

## Kaynaklar

- Ron Cytron, Jeanne Ferrante, Barry Rosen, Mark Wegman ve Kenneth Zadeck, "Efficiently Computing Static Single Assignment Form and the Control Dependence Graph", *ACM TOPLAS* 13(4), 1991.
- Matthias Braun, Sebastian Buchwald, Sebastian Hack, Roland Leißa, Christoph Mallon ve Andreas Zwinkau, "Simple and Efficient Construction of Static Single Assignment Form", CC 2013.
- Preston Briggs, Keith Cooper, Timothy Harvey ve L. Taylor Simpson, "Practical Improvements to the Construction and Destruction of Static Single Assignment Form", *Software Practice and Experience* 28(8), 1998.
- Fabrice Rastello ve Florent Bouchez Tichadou (ed.), *SSA-based Compiler Design*, Springer 2022, Bölüm 3.
- Cooper ve Torczon, *Engineering a Compiler*, 3. baskı, Bölüm 9.3.

**Sıradaki ders:** SSA'dan çıkış. φ'leri kopyalara çevirmek, saf yöntemin bozulduğu "kayıp kopya" ve "takas" problemleri, kritik kenar bölme, paralel kopyalar ve kopya birleştirme.
