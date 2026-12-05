---
title: "16.21 Prosedürler arası optimizasyon"
description: "Fonksiyon sınırlarının ötesine bakmak: çağrı grafı ve Tarjan algoritmasıyla özyinelemeli bileşenler; satır içi açma (inlining): çağrıyı bölmek, çağrılanın bloklarını ve yazmaçlarını kopyalamak, parametreleri ve dönüşleri kopyalara, çerçeveyi çağıranın çerçevesine taşımak; boy, çağrı yeri sayısı ve özyineleme sezgileri; Ders 2.13'ün sağlık hesaplayıcısında on açma ve çalışan komut sayılarına etkisi; fonksiyon klonlama ve özelleştirme; Clang'da ayrı derleme ile bağlama zamanı optimizasyonu (LTO) arasındaki fark."
---

Bu fazın bütün geçişleri bir fonksiyonun içinde çalıştı. Bir `cagir` komutu onların gözünde kara bir kutu: belleğin tamamını değiştirebilir (Ders 16.10), değeri bilinmez (Ders 16.12), bir döngünün içinde LICM'i durdurur (Ders 16.16). Gerçek programlar ise küçük fonksiyonlarla dolu: Ders 2.13'te sağlık hesaplayıcısını tam da okunaklı olsun diye on bir fonksiyona bölmüştük. **Prosedürler arası** (interprocedural) optimizasyon bu sınırları aşmanın yolları. En etkilisi, çağrıyı ortadan kaldırıp çağrılanın gövdesini çağıranın içine koymak: **satır içi açma** (inlining).

---

## 1. Çağrı grafı

Düğümler fonksiyonlar, kenarlar çağrılar. Bir fonksiyonu açarken önce onun çağırdıklarının açılmış olması iyi: o zaman açılan gövde zaten olabildiğince düzdür. Bu "aşağıdan yukarı" sıra çağrı grafının **ters topolojik sırası**. Özyineleme grafı döngülü yapıyor; Ders 9'daki Tarjan algoritması grafı **güçlü bağlı bileşenlere** ayırıyor ve bileşenleri tam bu sırada (önce çağrılanlar) veriyor. Aynı bileşendeki fonksiyonlar birbirini (dolaylı olarak) çağırıyor: özyinelemeliler.

```cpp
/* ---- cagri grafi ve guclu bagli bilesenler (Tarjan, Ders 9) ---- */
struct CagriGrafi {
    std::map<int, std::vector<int>> cagirdiklari;   /* fonksiyon no -> cagirdiklari (tekrarli: cagri yeri basina) */
    std::vector<int> bilesen;                         /* fonksiyon no -> bilesen no; numaralar tersten topolojik */
    std::vector<bool> ozyinelemeli;
};

static CagriGrafi cagri_grafi(Program &p) {
    CagriGrafi g;
    int N = (int)p.fonk.size();
    for (auto &f : p.fonk) {
        if (!f) continue;
        for (auto &b : f->bloklar)
            for (auto &k : b->k)
                if (k.op == Op::cagir && k.f->tur != SM_YERLESIK) g.cagirdiklari[f->s->no].push_back(k.f->no);
    }
    g.bilesen.assign(N, -1); g.ozyinelemeli.assign(N, false);
    std::vector<int> sira(N, -1), dusuk(N, 0), yigin;
    std::vector<bool> yiginda(N, false);
    int sayac = 0, bn = 0;
    std::function<void(int)> tarjan = [&](int v) {
        sira[v] = dusuk[v] = sayac++;
        yigin.push_back(v); yiginda[v] = true;
        for (int w : g.cagirdiklari[v]) {
            if (sira[w] < 0) { tarjan(w); dusuk[v] = std::min(dusuk[v], dusuk[w]); }
            else if (yiginda[w]) dusuk[v] = std::min(dusuk[v], sira[w]);
        }
        if (dusuk[v] == sira[v]) {                  /* v bir bilesenin koku */
            std::vector<int> uye;
            int w;
            do { w = yigin.back(); yigin.pop_back(); yiginda[w] = false; g.bilesen[w] = bn; uye.push_back(w); } while (w != v);
            bool kendini = false;
            for (int x : g.cagirdiklari[v]) kendini |= x == v;
            for (int x : uye) g.ozyinelemeli[x] = uye.size() > 1 || kendini;
            bn++;
        }
    };
    for (int v = 0; v < N; v++) if (p.fonk[v] && sira[v] < 0) tarjan(v);
    return g;
}

void cagri_yaz(Program &p) {
    CagriGrafi g = cagri_grafi(p);
    std::map<int, std::vector<int>> bilesenler;
    for (size_t v = 0; v < p.fonk.size(); v++) if (p.fonk[v]) bilesenler[g.bilesen[v]].push_back((int)v);
    printf("cagri grafi (bilesenler tersten topolojik sirada: once cagrilanlar):\n");
    for (auto &[b, uye] : bilesenler) {
        for (int v : uye) {
            std::map<int, int> say;
            for (int w : g.cagirdiklari[v]) say[w]++;
            printf("  [%d] %-14s %4d komut%s ->", b, p.fonk[v]->s->ad, komut_sayisi(*p.fonk[v]), g.ozyinelemeli[v] ? ", ozyinelemeli" : "");
            for (auto [w, n] : say) printf(" %s%s", fonksiyonlar[w]->ad, n > 1 ? ("(" + std::to_string(n) + ")").c_str() : "");
            printf("\n");
        }
    }
}
```

```text
$ ./minic -analiz=cagri testler/vki.c
cagri grafi (bilesenler tersten topolojik sirada: once cagrilanlar):
  [0] print_fixed2      6 komut ->
  [1] skip_line         9 komut ->
  [2] read_int         52 komut -> skip_line(2)
  [3] bmi_x100          6 komut ->
  [4] ideal_weight     11 komut ->
  [5] daily_calories   39 komut ->
  [6] ask              34 komut -> read_int
  [7] show_bmi         35 komut -> print_fixed2 bmi_x100 ask(2)
  [8] show_ideal_weight   16 komut -> ideal_weight ask(2)
  [9] show_calories    34 komut -> daily_calories ask(5)
  [10] main             35 komut -> ask show_bmi show_ideal_weight show_calories
$ ./minic -analiz=cagri testler/ozyineleme.c
cagri grafi (bilesenler tersten topolojik sirada: once cagrilanlar):
  [0] fib              12 komut, ozyinelemeli -> fib(2)
  [1] ack              16 komut, ozyinelemeli -> ack(3)
  [2] hanoi            16 komut, ozyinelemeli -> hanoi(2)
  [3] hizli_sirala     55 komut, ozyinelemeli -> hizli_sirala(2)
  [4] vezir            67 komut, ozyinelemeli -> vezir
  [5] main             73 komut -> fib ack hanoi hizli_sirala vezir
```

`vki.c`'de hiç özyineleme yok: her fonksiyon kendi bileşeni. `ozyineleme.c`'de beş özyinelemeli fonksiyon var, `main` dışında hepsi; `fib(2)` notu `fib`'in kendini iki yerden çağırdığını söylüyor.

## 2. Satır içi açma

SSA'ya geçmeden önce, Ders 16.3'teki CFG üzerinde:

```cpp
/* ---- satir ici acma: SSA'ya girmeden once, cagrilanin bloklarini cagirana kopyala ---- */
static int ESIK = 30;                              /* bu kadar komuttan kucukler ya da tek yerden cagrilanlar */

static void cagriyi_ac(Fonksiyon &F, Blok *b, size_t j, Fonksiyon &G) {
    Komut cagri = b->k[j];
    /* 1. b'yi cagrinin oldugu yerden bol: devam blogu cagridan sonrakileri alir */
    Blok *devam = F.yeni_blok();
    devam->k.assign(b->k.begin() + j + 1, b->k.end());
    b->k.resize(j);
    /* 2. cagrilanin yazmaclari ve bloklari icin yeni kopyalar */
    std::vector<int> yz(G.yz.size());
    for (size_t r = 0; r < G.yz.size(); r++)
        yz[r] = F.yeni_yazmac(std::string(G.s->ad) + "." + G.yz[r].ad, G.yz[r].tip, G.yz[r].degisken);
    std::map<Blok *, Blok *> bl;
    for (auto &gb : G.bloklar) bl[gb.get()] = F.yeni_blok();
    int taban = (F.cerceve_boyu + 15) & ~15;        /* cagrilanin cercevesi cagiraninkinin ustune */
    if (G.cerceve_boyu) F.cerceve_boyu = taban + G.cerceve_boyu;
    for (auto &gb : G.bloklar) {
        Blok *y = bl[gb.get()];
        for (Komut k : gb->k) {
            for (auto &i : k.a) if (!i.sabit()) i.r = yz[i.r];
            if (k.h >= 0) k.h = yz[k.h];
            for (auto &x : k.b) x = bl[x];
            if (k.op == Op::param) { k.op = Op::kopya; k.a = {cagri.a[k.k]}; }
            if (k.op == Op::cerceve) k.k += taban;
            if (k.op == Op::don) {                  /* donus degeri cagrinin hedefine, sonra devam */
                if (cagri.h >= 0) { Komut c(Op::kopya); c.h = cagri.h; c.a = k.a; y->k.push_back(c); }
                k = Komut(Op::atla); k.b = {devam};
            }
            y->k.push_back(k);
        }
    }
    Komut a(Op::atla); a.b = {bl[G.giris()]};
    b->k.push_back(a);
    kenarlari_yenile(F);
}

int satir_ici(Program &p) {
    for (auto &f : p.fonk) if (f && f->ssa) { fprintf(stderr, "satir-ici: SSA'dan once calismali\n"); return 0; }
    CagriGrafi g = cagri_grafi(p);
    std::map<int, int> cagri_yeri;
    for (auto &[v, ws] : g.cagirdiklari) for (int w : ws) cagri_yeri[w]++;
    /* asagidan yukari: once yapraklar acilir, boylece bir fonksiyon kendi cagrilari acilmis haliyle kopyalanir */
    std::vector<int> sira;
    for (size_t v = 0; v < p.fonk.size(); v++) if (p.fonk[v]) sira.push_back((int)v);
    std::sort(sira.begin(), sira.end(), [&](int a, int b) { return g.bilesen[a] < g.bilesen[b]; });
    int n = 0;
    for (int v : sira) {
        Fonksiyon &F = *p.fonk[v];
        for (size_t bi = 0; bi < F.bloklar.size(); bi++) {
            Blok *b = F.bloklar[bi].get();
            for (size_t j = 0; j < b->k.size(); j++) {
                Komut &k = b->k[j];
                if (k.op != Op::cagir || k.f->tur == SM_YERLESIK || !p.fonk[k.f->no]) continue;
                Fonksiyon &G = *p.fonk[k.f->no];
                if (g.ozyinelemeli[G.s->no] || &G == &F) continue;
                int boy = komut_sayisi(G);
                if (boy > ESIK && cagri_yeri[G.s->no] > 1) continue;
                if (komut_sayisi(F) > 2000) continue;
                if (gecis_izi) fprintf(stderr, "  %s icinde %s acildi (%d komut, %d cagri yeri)\n", F.s->ad, G.s->ad, boy, cagri_yeri[G.s->no]);
                cagriyi_ac(F, b, j, G);
                n++;
                break;                               /* b bolundu; devam blogu sirasi gelince taranacak */
            }
        }
    }
    for (auto &f : p.fonk) if (f) ulasilmazlari_sil(*f);   /* hic donmeyen cagrilanin devam blogu */
    return n;
}
```

Bir çağrıyı açmak:

1. **Bloğu böl.** Çağrının bulunduğu blok ikiye ayrılıyor; çağrıdan sonraki komutlar yeni bir "devam" bloğuna gidiyor.
2. **Kopyala.** Çağrılanın her yazmacı çağıranda yeni bir yazmaç oluyor (`bmi_x100.t1` gibi, adı nereden geldiğini söylüyor), her bloğu yeni bir blok.
3. **Parametreler.** `x = param i` komutları `x = kopya argüman_i` oluyor. Yerel değişkenleri bellekte duran bir çağrılanın çerçevesi, çağıranın çerçevesinin üstüne yerleşiyor: `cerceve k` → `cerceve taban + k`.
4. **Dönüşler.** Her `don v`, `sonuç = kopya v` ve devam bloğuna `atla` oluyor. Çağrılan birden çok yerden dönebilir; hepsi aynı devam bloğunda buluşuyor (SSA'da orada bir φ oluşacak).

Kopyalar hemen ardından Ders 16.9'daki kopya yaymayla ve SCCP ile kayboluyor. Asıl kazanç da orada: bir sabit argüman çağrılanın içine akıyor, çağrılanın içindeki dallar katlanıyor, çağıranın değer numaralandırması çağrılanın hesaplarını görüyor.

## 3. Sezgiler

Her çağrıyı açmak mümkün değil (özyineleme sonsuz açılırdı) ve iyi de değil (kod büyür, önbelleğe sığmaz). Bizim sezgilerimiz:

- **Özyinelemeli** fonksiyonlar açılmıyor (Tarjan'ın bileşenlerinden).
- 30 komuttan **küçük** olanlar her yerde açılıyor: çağrının kendi maliyeti (argümanları hazırlamak, atlamak, dönmek, yazmaçları korumak) gövdeye yakın.
- **Tek yerden** çağrılan fonksiyonlar boyutlarına bakılmadan açılıyor: kopya yok, açıldıktan sonra orijinal fonksiyon (dışarıdan çağrılmıyorsa) silinebilir.
- Çağıran 2000 komutu aştıysa durmak: derleme süresi ve kod boyutu sınırı.

Gerçek derleyicilerin sezgileri çok daha ayrıntılı: LLVM her çağrı için bir **maliyet** hesaplıyor (gövdenin komut maliyetleri, açılınca katlanacak sabit argümanlar için indirimler, sıcak/soğuk çağrı yerleri) ve bir eşikle karşılaştırıyor (`-O2`'de 225, `-O3`'te 250 civarı "maliyet birimi"). Profil bilgisiyle (PGO) sıcak çağrılar daha cömertçe açılıyor.

```text
$ ./minic -iz -p=satir-ici testler/vki.c
  read_int icinde skip_line acildi (9 komut, 2 cagri yeri)
  read_int icinde skip_line acildi (9 komut, 2 cagri yeri)
  ask icinde read_int acildi (70 komut, 1 cagri yeri)
  show_bmi icinde bmi_x100 acildi (6 komut, 1 cagri yeri)
  show_bmi icinde print_fixed2 acildi (6 komut, 1 cagri yeri)
  show_ideal_weight icinde ideal_weight acildi (11 komut, 1 cagri yeri)
  show_calories icinde daily_calories acildi (39 komut, 1 cagri yeri)
  main icinde show_bmi acildi (48 komut, 1 cagri yeri)
  main icinde show_ideal_weight acildi (29 komut, 1 cagri yeri)
  main icinde show_calories acildi (74 komut, 1 cagri yeri)
[satir-ici: 10 degisiklik]
```

Aşağıdan yukarı sırayı görüyoruz: önce `read_int`'in içinde `skip_line` (küçük, iki çağrı yeri), sonra `ask`'in içinde artık 70 komutluk `read_int` (tek çağrı yeri), en sonda `main`'in içinde `show_*` fonksiyonları, her biri kendi açılmış çağrılarıyla. `ask` beş yerden çağrılıyor ve 34 komut: açılmadı. `show_bmi`'nin `bmi_x100` ve `print_fixed2` açıldıktan sonraki parçası:

```text
$ ./minic -p=satir-ici -f=show_bmi testler/vki.c
B13:                               ; onculler: B14
    t10 = global @"Vücut kitle ind..."
    t11 = cagir printf(t10)
    atla B16
B14:                               ; onculler: B4
    bmi_x100.weight_kg = weight
    bmi_x100.height_cm = height
    bmi_x100.t1 = carp.i32 bmi_x100.weight_kg, 1000000
    bmi_x100.t2 = carp.i32 bmi_x100.height_cm, bmi_x100.height_cm
    bmi_x100.t3 = bol.i32 bmi_x100.t1, bmi_x100.t2
    bmi = bmi_x100.t3
    atla B13
B15:                               ; onculler: B16
    t12 = kucuk.i32 bmi, 1850
    dal t12, B5, B6
B16:                               ; onculler: B13
    print_fixed2.value_x100 = bmi
    print_fixed2.t1 = global @"%d,%02d"
    print_fixed2.t2 = bol.i32 print_fixed2.value_x100, 100
    print_fixed2.t3 = mod.i32 print_fixed2.value_x100, 100
    print_fixed2.t4 = cagir printf(print_fixed2.t1, print_fixed2.t2, print_fixed2.t3)
    atla B15
```

## 4. Ölçüm

Ders 16.22'nin boru hattı (`-p=O`), satır içi açmalı ve açmasız, test programlarında çalışan IR komutları ve çağrılar:

```text
$ for t in testler/*.c; do ...; done        # açmasız: komut, çağrı | açmalı: komut, çağrı
testler/aritmetik.c    334 16          | 334 16 
testler/bagli_liste.c  2011 58         | 1946 38 
testler/dizgi.c        266 15          | 266 15 
testler/isaretci.c     560 25          | 543 19 
testler/kontrol.c      672 38          | 634 22 
testler/ozyineleme.c   472836 27197    | 472836 27197 
testler/struct.c       263 18          | 224 10 
testler/vki.c          1080 132        | 1005 103 
```

Çağrılar `vki.c`'de 132'den 103'e, `kontrol.c`'de 38'den 22'ye, `struct.c`'de 18'den 10'a indi. Geri kalan çağrıların çoğu `printf` ve `scanf` gibi yerleşikler; `ozyineleme.c`'deki 27.197 çağrı özyinelemeli fonksiyonların, değişmedi. Açılacak çağrısı olan testlerde komut sayıları yüzde 3 ile 15 arasında azaldı (`aritmetik.c` ve `dizgi.c`'de açılan bir şey yok): çağrının kendi komutları (`cagir`, `param`'lar, `don`) ve çağrı sınırında kaybolan optimizasyonlar. IR yorumlayıcımızda bir `cagir` tek bir komut sayılıyor; gerçek bir makinede bir çağrı, argümanları yazmaçlara koymak, dönüş adresini saklamak, çağrılanın yazmaçları korumak için yığına yazması ve geri yüklemesiyle çok daha pahalı.

## 5. Klonlama

Açmanın kod büyütmeden alınabilecek bir kısmı **klonlama**: bir fonksiyon bazı çağrı yerlerinden hep aynı sabit argümanla çağrılıyorsa, o argüman yerine yazılmış özel bir kopya üretilir (`ask(100, 250)` için `ask.100.250`). Kopyada SCCP sabit argümanı içeri yayar, dallar katlanır; diğer çağrılar orijinali kullanmaya devam eder. LLVM'in `-O3`'teki fonksiyon özelleştirme geçişi (function specialization) ve IPSCCP'nin argüman yayılımı bunu yapıyor; ürettiği kopyalar `.specialized.1` gibi adlarla görünüyor. Açma her çağrı yeri için bir kopya, klonlama her farklı argüman deseni için bir kopya üretiyor.

## 6. Bağlama zamanı optimizasyonu

C'nin ayrı derleme modeli (Ders 2.13) prosedürler arası optimizasyonun önünde bir duvar: derleyici bir `.c` dosyasını derlerken öteki dosyalardaki fonksiyonların gövdesini görmüyor. Bağlama zamanı optimizasyonu (link-time optimization, LTO) bu duvarı kaldırıyor: her `.c` makine kodu yerine **IR** olarak (LLVM bitcode) derleniyor ve bağlayıcı bütün IR'ı birleştirip orta katmanı bir kez daha, bütün program üzerinde çalıştırıyor.

```c
/* kare.c: ayri bir derleme biriminde kucuk bir fonksiyon (Ders 16.21). */
int kare(int x) { return x * x; }
```

```c
/* ana.c: kare'yi baska bir dosyadan cagiran dongu (Ders 16.21). */
#include <stdio.h>
int kare(int x);
int main(void) {
    long t = 0;
    for (int i = 0; i < 100000000; i++) t += kare(i & 1023);
    printf("%ld\n", t);
    return 0;
}
```

```text
$ clang -O2 -c kare.c && clang -O2 -c ana.c && clang -O2 kare.o ana.o -o ayri
$ clang -O2 -flto -c kare.c -o kare_lto.o && clang -O2 -flto -c ana.c -o ana_lto.o
$ clang -O2 -flto kare_lto.o ana_lto.o -o lto
$ file kare_lto.o
kare_lto.o: LLVM bitcode, wrapper
$ objdump -d ayri | ... | grep -c "bl.*_kare"     (main içindeki kare çağrıları)
1
$ objdump -d lto | ... | grep -c "bl.*_kare"
0
```

Ayrı derlemede `main`'in döngüsü her turda `kare`'yi çağırıyor; LTO ile `kare` açıldı ve döngüde hiç çağrı yok. Açıldıktan sonra döngü vektörleştirilebildi (Ders 16.19), çünkü artık çağrı içermiyor. Süreler (5 çalıştırmanın en iyisi):

```text
ayri: 0.08 s
lto: 0.01 s
```

LTO'nun bedeli derleme süresi ve bellek: bütün program tek bir modül olarak optimize ediliyor. **ThinLTO** (Clang'da `-flto=thin`) bunu her modül için bir özet çıkarıp yalnızca gerekli fonksiyonları modüller arasında içe aktararak paralel ve artımlı hale getiriyor; Chrome, Firefox ve Linux çekirdeği bu şekilde derleniyor.

---

## Alıştırmalar

**1** – `ESIK`'i 30'dan 100'e çıkar. `vki.c`'de hangi ek çağrılar açılır? Çalışan komut sayısı ne olur?

**2** – Satır içi açmayı SSA'ya geçtikten sonra yapsaydık, çağrılanın `don`'larını devam bloğunda nasıl birleştirmek gerekirdi?

**3** – `fib`'i bir düzey açmak (kendi içine bir kez) mümkün mü? Neyi kazandırır, neye mal olur? `hizli_sirala` için?

**4** – `ana.c`'de `kare` yerine `static inline int kare(int x)` bir başlık dosyasında olsaydı LTO gerekir miydi?

<details>
<summary>Cevaplar</summary>

**1** – `ask` (34 komut, beş çağrı yeri) eşiğin altına girer ve beş yerde açılır; kod büyür ama `ask(100, 250)` gibi sabit sınırlar her açılan kopyanın içinde katlanır. Sayıyı `-sayac -p=O` ile ölç; `ask`'in döngüsü girdiye bağlı olduğu için çağrı sayısı azalır, komut sayısı biraz düşer.

**2** – Her `don v` devam bloğuna giden bir `atla` olur; devam bloğunda, çağrının sonucu için bir φ gerekir: `sonuc = phi [v1, B_don1], [v2, B_don2], ...`. Çağrılanın tek `don`'u varsa φ yerine doğrudan o değer. SSA dışında açıp sonra SSA'ya geçmek (bizim yaptığımız) bu φ'yi Ders 16.8'in algoritmasına bırakıyor; Ders 16.17'deki döngü açmayla aynı strateji.

**3** – Mümkün: `fib`'in içindeki iki `fib(n-1)` ve `fib(n-2)` çağrısından birini bir kez açmak, özyinelemenin her düzeyinde bir çağrıyı ortadan kaldırır ve çağrı sayısını yaklaşık yarıya indirir; kod iki katına çıkar. Derleyiciler özyinelemeli fonksiyonları genellikle açmaz, ama kuyruk özyinelemesini döngüye çevirir (tail call elimination). `hizli_sirala`'nın ikinci çağrısı kuyruk çağrısı: bir döngüye dönüşebilir.

**4** – Gerekmezdi: `static inline` gövde her `.c` dosyasına başlıkla birlikte giriyor, derleyici onu ayrı derlemede de görüyor ve açabiliyor. C'nin başlık dosyalarında küçük `static inline` fonksiyonlar yazma alışkanlığı, LTO'dan önce prosedürler arası açmanın tek yoluydu. Bedeli: fonksiyon her dosyada ayrı derleniyor.

</details>

---

## Kaynaklar

- Cooper ve Torczon, *Engineering a Compiler*, 3. baskı, Bölüm 8.7 ("Interprocedural Optimization").
- Robert Tarjan, "Depth-First Search and Linear Graph Algorithms", *SIAM Journal on Computing* 1(2), 1972.
- Teresa Johnson, Mehdi Amini ve Xinliang David Li, "ThinLTO: Scalable and Incremental LTO", CGO 2017.
- LLVM belgeleri, `inline` ve `function-specialization` geçişleri; "LLVM Link Time Optimization: Design and Implementation": `llvm.org/docs/LinkTimeOptimization.html`.

**Sıradaki ders:** Faz projesi. MiniC derleyicisine bütün bu geçişlerden oluşan bir boru hattı; optimizasyon öncesi ve sonrası IR, test programlarındaki kazançlar ve fazın kodunun tamamı.
