---
title: "16.15 Döngü analizi"
description: "Programların zamanının çoğunu geçirdiği yer: CFG'de döngüleri bulmak. Geri kenar (hedefi kaynağına baskın olan kenar), doğal döngü ve gövdesinin geriye doğru aramayla bulunması, aynı başlığı paylaşan döngüler, iç içelik ağacı ve derinlik; indirgenebilir ve indirgenemez graflar, MiniC'de neden hep indirgenebilir olduğu; döngü optimizasyonlarının ön koşulu olan ön başlık bloğunun eklenmesi ve φ'lerin bölünmesi; hizli_sirala üzerinde örnek."
---

Programlar zamanlarının çoğunu döngülerde geçiriyor; bir döngünün gövdesinden silinen tek bir komut milyonlarca kez çalışmayan bir komut demek. Ama CFG'de "döngü" diye bir yapı yok: yalnızca bloklar ve kenarlar var. `while`, `for`, `do` ve (C'de) `goto` aynı biçimde atlamalara indi. Bu derste döngüleri CFG'den geri buluyor ve sonraki iki dersin optimizasyonlarına bir zemin hazırlıyoruz: her döngünün tek bir giriş noktası ve hemen önünde kod koyabileceğimiz bir **ön başlık** bloğu.

---

## 1. Geri kenarlar ve doğal döngüler

Ders 16.7'deki baskınlık burada işe yarıyor:

- **Geri kenar:** *n* → *h* kenarı, *h* *n*'ye baskınsa bir geri kenardır. *h*'ye **döngü başı** (header) denir.
- **Doğal döngü:** bir geri kenarın döngüsü, *h* ile *h*'den geçmeden *n*'ye ulaşabilen bütün bloklar.

Döngünün gövdesi *n*'den başlayıp öncüllere doğru, *h*'de durarak yapılan bir aramayla bulunuyor: *n*'ye ulaşan her yol ya döngünün içinden geliyor ya da *h*'den geçiyor (çünkü *h*, *n*'ye baskın).

```cpp
/* ---- 1. donguleri bulma ---- */
DonguBilgisi donguleri_bul(Fonksiyon &f, const Baskinlik &d) {
    DonguBilgisi db;
    std::map<Blok *, Dongu *> basliga_gore;
    for (auto &b : f.bloklar)
        for (Blok *s : b->son) {
            if (!d.baskin(s, b.get())) continue;     /* geri kenar: hedef kaynaga baskin */
            Dongu *L = basliga_gore[s];
            if (!L) {
                db.donguler.push_back(std::make_unique<Dongu>());
                L = basliga_gore[s] = db.donguler.back().get();
                L->baslik = s;
                L->govde.insert(s);
            }
            L->arka.push_back(b.get());
            std::vector<Blok *> yigin = {b.get()};   /* geriye dogru, baslikta durarak */
            while (!yigin.empty()) {
                Blok *x = yigin.back(); yigin.pop_back();
                if (!L->govde.insert(x).second) continue;
                for (Blok *o : x->onc) yigin.push_back(o);
            }
        }
    /* ic ice gecme: bir dongunun disi, onu iceren en kucuk dongu */
    std::sort(db.donguler.begin(), db.donguler.end(), [](auto &a, auto &b) { return a->govde.size() < b->govde.size(); });
    for (size_t i = 0; i < db.donguler.size(); i++)
        for (size_t j = i + 1; j < db.donguler.size(); j++)
            if (db.donguler[j]->govde.count(db.donguler[i]->baslik)) {
                db.donguler[i]->dis = db.donguler[j].get();
                db.donguler[j]->en_ic = false;
                break;
            }
    for (auto &L : db.donguler) {
        L->derinlik = 1;
        for (Dongu *x = L->dis; x; x = x->dis) L->derinlik++;
        Blok *tek = nullptr; int disaridan = 0;
        for (Blok *o : L->baslik->onc) if (!L->govde.count(o)) { tek = o; disaridan++; }
        if (disaridan == 1 && tek->son.size() == 1) L->onbaslik = tek;
    }
    /* indirgenemezlik: DFS'te yigindaki bir ataya donen ama geri kenar olmayan kenar */
    std::set<Blok *> yolda, gorulen;
    std::function<void(Blok *)> dfs = [&](Blok *b) {
        gorulen.insert(b); yolda.insert(b);
        for (Blok *s : b->son) {
            if (yolda.count(s) && !d.baskin(s, b)) db.indirgenemez++;
            else if (!gorulen.count(s)) dfs(s);
        }
        yolda.erase(b);
    };
    dfs(f.giris());
    return db;
}

static std::string bloklar_yaz(const std::set<Blok *> &s) {
    std::vector<int> v;
    for (Blok *b : s) v.push_back(b->no);
    std::sort(v.begin(), v.end());
    std::string r;
    for (int x : v) r += (r.empty() ? "B" : " B") + std::to_string(x);
    return r;
}

void dongu_yaz(Fonksiyon &f) {
    Baskinlik d = baskinlik(f);
    DonguBilgisi db = donguleri_bul(f, d);
    printf("donguler: %s\n", f.s->ad);
    for (auto it = db.donguler.rbegin(); it != db.donguler.rend(); ++it) {
        Dongu *L = it->get();
        std::set<Blok *> cikis;
        for (Blok *b : L->govde) for (Blok *s : b->son) if (!L->govde.count(s)) cikis.insert(s);
        std::string arka;
        for (Blok *a : L->arka) arka += " B" + std::to_string(a->no) + "->B" + std::to_string(L->baslik->no);
        printf("  %*sbaslik B%d, derinlik %d, govde {%s}\n", 2 * (L->derinlik - 1), "", L->baslik->no, L->derinlik, bloklar_yaz(L->govde).c_str());
        printf("  %*s  geri kenar:%s, cikis {%s}, onbaslik %s\n", 2 * (L->derinlik - 1), "", arka.c_str(),
               bloklar_yaz(cikis).c_str(), L->onbaslik ? ("B" + std::to_string(L->onbaslik->no)).c_str() : "yok");
    }
    if (db.indirgenemez) printf("  indirgenemez kenar sayisi: %d\n", db.indirgenemez);
}
```

Aynı başlığa giden birden çok geri kenar (`continue`'lar böyle kenarlar üretir) tek bir döngüde birleştiriliyor. Döngüler gövde büyüklüğüne göre sıralanınca **iç içelik** kolayca kuruluyor: bir döngünün dış döngüsü, başlığını içeren en küçük döngü. Bu sıra aynı zamanda optimizasyonların istediği sıra: önce en içtekiler.

Ders 16.2'deki `isaretci.c` testinin iki boyutlu dizi toplayan `topla`'sı:

```c
int topla(int m[][3], int n) { int s = 0; for (int i = 0; i < n; i++) for (int j = 0; j < 3; j++) s += m[i][j]; return s; }
```

```text
$ ./minic -analiz=dongu -f=topla testler/isaretci.c
donguler: topla
  baslik B1, derinlik 1, govde {B1 B2 B3 B4 B5}
    geri kenar: B5->B1, cikis {B6}, onbaslik B0
    baslik B3, derinlik 2, govde {B3 B4}
      geri kenar: B4->B3, cikis {B5}, onbaslik B2
```

Dış döngünün gövdesi beş blok, içinde iki bloklu iç döngü (derinlik 2). Her ikisinin de bir ön başlığı var; Bölüm 3'te ne olduğunu göreceğiz.

## 2. İndirgenebilirlik

Bir CFG **indirgenebilir** ise her döngünün tek bir girişi vardır: döngüye ancak başından girilebilir. Tanımı: geri kenarlar çıkarılınca graf döngüsüz kalıyorsa (DAG), graf indirgenebilir. İndirgenemez bir graf "ortasından girilen" bir döngü içerir:

```c
    if (c) goto icerde;
    while (x) {
        a();
    icerde:
        b();
    }
```

Burada `while`'ın başı `b()`'nin bloğuna baskın değil (oraya `goto` ile de gelinebiliyor), bu yüzden geri kenar tanımına uyan bir kenar yok; ama CFG'de bir döngü var. Kod derinlik öncelikli aramada yığındaki bir ataya dönen ama geri kenar olmayan kenarları sayarak indirgenemezliği yakalıyor (`indirgenemez` sayacı).

MiniC'de `goto` yok. Yapısal kontrol akışı (`if`, `while`, `for`, `do`, `switch`, `break`, `continue`, `return`) her zaman indirgenebilir graf üretiyor; `-analiz=dongu` hiçbir MiniC programında indirgenemez kenar raporlamıyor. Bu yüzden Ders 16.8'deki Braun yöntemi her zaman budanmış SSA'yla aynı sonucu verdi ve Ders 16.7'deki baskınlık algoritması iki turda bitti. Gerçek C programlarında indirgenemez graflar seyrek ama var (`goto` ile yazılmış durum makineleri, Duff'ın cihazı); derleyiciler ya düğüm çoğaltarak (node splitting) onları indirgenebilir hale getiriyor ya da o döngüleri optimize etmiyor.

## 3. Ön başlık

Döngü optimizasyonları (Ders 16.16) döngünün önüne kod koymak istiyor: bir kez hesaplanacak değişmezler, indüksiyon değişkenlerinin ilk değerleri. Bunun için ideal yer, döngü başına **dışarıdan gelen tek kenarın** kaynağı ve yalnızca döngüye giden bir blok: **ön başlık** (preheader). Döngü başının dışarıdan birden çok öncülü varsa ya da tek dış öncülün başka ardılları da varsa, ön başlık yok; ekliyoruz:

```cpp
/* ---- 2. onbaslik: dongunun disindan gelen butun kenarlar tek bir bloktan gelsin ---- */
int onbaslik(Fonksiyon &f) {
    int n = 0;
    for (bool degisti = true; degisti;) {
        degisti = false;
        Baskinlik d = baskinlik(f);
        DonguBilgisi db = donguleri_bul(f, d);
        for (auto &L : db.donguler) {
            if (L->onbaslik) continue;
            Blok *h = L->baslik, *p = f.yeni_blok();
            std::vector<Blok *> dis;
            for (Blok *o : h->onc) if (!L->govde.count(o)) dis.push_back(o);
            Komut a(Op::atla); a.b = {h};
            p->k.push_back(a);
            for (auto &k : h->k) {                   /* phi'lerin disaridan gelen girisleri onbaslikta birlesir */
                if (k.op != Op::phi) break;
                Komut yeni(Op::phi);
                yeni.tip = k.tip; yeni.k = k.k;
                for (size_t j = 0; j < k.b.size(); j++)
                    if (!L->govde.count(k.b[j])) { yeni.a.push_back(k.a[j]); yeni.b.push_back(k.b[j]); k.b.erase(k.b.begin() + j); k.a.erase(k.a.begin() + j); j--; }
                Isl v = yeni.a.empty() ? Isl::S(0) : yeni.a[0];
                if (yeni.a.size() > 1) {
                    yeni.h = f.yeni_yazmac(f.yz[k.h].ad + "'", k.tip);
                    p->k.insert(p->k.end() - 1, yeni);
                    v = Isl::Y(yeni.h);
                }
                k.a.push_back(v); k.b.push_back(p);
            }
            for (Blok *o : dis)
                for (auto &x : o->sonlandirici().b) if (x == h) x = p;
            kenarlari_yenile(f);
            n++; degisti = true;
            break;
        }
    }
    return n;
}
```

SSA'da bir incelik var: döngü başındaki φ'lerin dışarıdan gelen girişleri artık ön başlıktan gelmeli. Tek bir dış giriş varsa φ'nin o girişi yalnızca ön başlığa yönlendiriliyor; birden çok dış giriş varsa ön başlıkta onları birleştiren yeni bir φ oluşturuluyor ve döngü başındaki φ o yeni φ'yi kullanıyor.

Faz 15'in `ozyineleme.c` testindeki hızlı sıralama:

```c
void hizli_sirala(int *a, int sol, int sag) {
    if (sol >= sag) return;
    int pivot = a[(sol + sag) / 2], i = sol, j = sag;
    while (i <= j) {
        while (a[i] < pivot) i++;
        while (a[j] > pivot) j--;
        if (i <= j) { int t = a[i]; a[i] = a[j]; a[j] = t; i++; j--; }
    }
    hizli_sirala(a, sol, j); hizli_sirala(a, i, sag);
}
```

```text
$ ./minic -analiz=dongu -f=hizli_sirala testler/ozyineleme.c
donguler: hizli_sirala
  baslik B3, derinlik 1, govde {B3 B4 B5 B6 B7 B8 B9 B10}
    geri kenar: B10->B3, cikis {B11}, onbaslik B2
    baslik B6, derinlik 2, govde {B6 B7}
      geri kenar: B7->B6, cikis {B8}, onbaslik yok
    baslik B4, derinlik 2, govde {B4 B5}
      geri kenar: B5->B4, cikis {B6}, onbaslik yok
```

İki iç döngünün ön başlığı yok. İlk iç döngünün başı B4; dışarıdan tek öncülü B3, ama B3 dış döngünün koşulunu test ediyor ve iki ardılı var (B4 ve döngü sonrası). İkinci iç döngünün başı B6'ya ilk iç döngünün çıkışından (B4'ün `dal`'ından) geliniyor; B4'ün de iki ardılı var. `onbaslik` geçişinden sonra:

```text
$ ./minic -p=onbaslik -f=hizli_sirala testler/ozyineleme.c
fonk hizli_sirala(a, sol, sag)
B0:
    a = param 0
    sol = param 1
    sag = param 2
    t1 = be.i32 sol, sag
    dal t1, B1, B2
B1:                                ; onculler: B0
    don 0
B2:                                ; onculler: B0
    t2 = topla.i32 sol, sag
    t3 = bol.i32 t2, 2
    t4 = carp.i64 t3, 4
    t5 = topla.ptr a, t4
    pivot = yukle.i32 [t5]
    i = sol
    j = sag
    atla B3
B3:                                ; onculler: B2 B10
    t7 = ke.i32 i, j
    dal t7, B12, B11
B4:                                ; onculler: B5 B12
    t8 = carp.i64 i, 4
    t9 = topla.ptr a, t8
    t10 = yukle.i32 [t9]
    t11 = kucuk.i32 t10, pivot
    dal t11, B5, B13
B5:                                ; onculler: B4
    t12 = i
    i = topla.i32 t12, 1
    atla B4
B6:                                ; onculler: B7 B13
    t14 = carp.i64 j, 4
    t15 = topla.ptr a, t14
    t16 = yukle.i32 [t15]
    t17 = buyuk.i32 t16, pivot
    dal t17, B7, B8
B7:                                ; onculler: B6
    t18 = j
    j = cikar.i32 t18, 1
    atla B6
B8:                                ; onculler: B6
    t20 = ke.i32 i, j
    dal t20, B9, B10
B9:                                ; onculler: B8
   ...
$ ./minic -p=onbaslik -analiz=dongu -f=hizli_sirala testler/ozyineleme.c
donguler: hizli_sirala
  baslik B3, derinlik 1, govde {B3 B4 B5 B6 B7 B8 B9 B10 B12 B13}
    geri kenar: B10->B3, cikis {B11}, onbaslik B2
    baslik B6, derinlik 2, govde {B6 B7}
      geri kenar: B7->B6, cikis {B8}, onbaslik B13
    baslik B4, derinlik 2, govde {B4 B5}
      geri kenar: B5->B4, cikis {B13}, onbaslik B12
```

B3'ün `dal`'ı artık B12'ye gidiyor ve B12 yalnızca `atla B4` içeriyor; B4'ün `dal`'ı B13'e. İki yeni blok, iki ön başlık. Bunlar aynı zamanda Ders 16.9'daki kritik kenar bölmenin özel bir durumu: B3 → B4 kenarı kritikti (iki ardıllı bir bloktan iki öncüllü bir bloğa).

## 4. Döngü bilgisinin kullanıldığı yerler

- **LICM ve güç azaltma** (16.16): ön başlık, indüksiyon değişkenleri, döngü değişmezliği "tanımı döngü gövdesinin dışında" demek.
- **Döngü açma** (16.17): yalnızca en iç döngüler, tek geri kenarlı olanlar.
- **Yazmaç ataması:** döngü derinliği bir değerin belleğe dökülme maliyetinin tahmini; derin döngülerdeki değerler yazmaçta kalmaya öncelikli.
- **Ders 16.4'teki Kam–Ullman sınırı:** çözücünün tur sayısı döngü iç içeliğine bağlıydı.

LLVM'de bu bilgi `LoopInfo` analizinde; döngü geçişlerinin hemen hepsi, döngüyü önce "kanonik" biçime getiren `LoopSimplify` (ön başlık, tek geri kenar, ayrılmış çıkışlar) ve `LCSSA` (döngüde tanımlanıp dışarıda kullanılan her değer için çıkışta bir φ) geçişlerinden sonra çalışıyor.

---

## Alıştırmalar

**1** – `kontrol.c`'nin `main`'inde 7 döngü var (Ders 16.4). Kaynağa bakıp hangilerinin olduğunu bul. `for (;;)` ve `while (1)` döngülerinin geri kenarları nerede?

**2** – Bir döngüde birden çok `continue` varsa kaç geri kenar olur? `for` döngüsünde `continue` nereye atlıyor (Ders 16.2) ve bu geri kenar sayısını nasıl etkiliyor?

**3** – Bölüm 2'deki `goto`'lu örneğin CFG'sini çiz. Derinlik öncelikli aramada hangi kenar "yığındaki bir ataya dönüyor ama geri kenar değil"?

**4** – Ön başlık eklemek bir `do`-`while` döngüsünde gerekir mi? `kayip_kopya.c`'deki (Ders 16.9) döngüye bak.

<details>
<summary>Cevaplar</summary>

**1** – Satır 13'teki `for (i < 20)`, 20'deki `do ... while (i > 0)`, 22'deki `while (1)`, 24'teki `for (ay)`, 27'deki `for (j < 5)` (içinde `switch`), 47'deki `for (p, q)` ve 50'deki `for (;;)`. `-analiz=dongu` yedisini de buluyor; `do`-`while` tek bloklu bir döngü (B9 → B9). `for (;;)` ve `while (1)` koşulsuz: döngü başı hiçbir karşılaştırma yapmıyor, geri kenar gövdenin sonundan başa, çıkış yalnızca `break`'ten.

**2** – `for` döngüsünde `continue` adım etiketine (`L_adim`) atlıyor; adım bloğu tek bir yerden başa dönüyor: kaç `continue` olursa olsun tek geri kenar. `while` döngüsünde `continue` doğrudan başa atladığı için her `continue` ayrı bir geri kenar; aynı başlığı paylaştıkları için `donguleri_bul` onları tek döngüde birleştiriyor.

**3** – Bloklar: giriş (`if (c)`), `while` başı (W), `a()` (A), `b()` (B). Kenarlar: giriş → W, giriş → B, W → A, W → çıkış, A → B, B → W. Arama giriş → W → A → B → W yolunu izlerse B → W kenarı yığındaki W'ye dönüyor; ama W, B'ye baskın değil (B'ye girişten doğrudan geliniyor): geri kenar değil, indirgenemez.

**4** – `do`-`while`'da döngü başı gövdenin ilk bloğu; dışarıdan tek öncülü döngüden önceki blok. O blok yalnızca döngüye gidiyorsa (`kayip_kopya.c`'de B0: `atla B1`) zaten bir ön başlık. `-analiz=dongu` bunu "onbaslik B0" diye gösteriyor.

</details>

---

## Kaynaklar

- Aho, Lam, Sethi, Ullman, *Compilers*, 2. baskı, Bölüm 9.6 ("Loops in Flow Graphs").
- Cooper ve Torczon, *Engineering a Compiler*, 3. baskı, Bölüm 9.5 ("Advanced Topics": reducibility).
- Matthew S. Hecht ve Jeffrey D. Ullman, "Characterizations of Reducible Flow Graphs", *Journal of the ACM* 21(3), 1974.
- LLVM belgeleri, "LLVM Loop Terminology (and Canonical Forms)": `llvm.org/docs/LoopTerminology.html`.

**Sıradaki ders:** Döngü optimizasyonları. Döngüden bağımsız kodu dışarı almak (LICM), indüksiyon değişkenleri ve güç azaltma.
