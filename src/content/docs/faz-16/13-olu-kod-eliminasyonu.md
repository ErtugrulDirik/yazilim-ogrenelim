---
title: "16.13 Ölü kod eliminasyonu"
description: "Sonucu hiç kullanılmayan komutları silmek: kullanım sayılarıyla basit ölü kod eliminasyonu ve döngüsel ölü değerlerde neden yetersiz kaldığı; işaretle ve süpür biçiminde agresif ölü kod eliminasyonu, kritik komutlar, sonra-baskınlık sınırından gelen kontrol bağımlılığı, gereksiz dalların en yakın canlı sonra-baskına yönlendirilmesi; ölü döngülerin silinmesi ve C11'in sonlanma varsayımı; Cooper ve Torczon'un CFG sadeleştirmesi: sabit dallar, boş bloklar ve blok birleştirme; rastgele programların bulduğu bir hata."
---

Optimizasyonların çoğu bir komutu daha ucuz bir şeyle değiştiriyor ve arkasında kullanılmayan komutlar bırakıyor: LVN'nin ürettiği kopyalar (Ders 16.10), SCCP'nin sabitlediği değerlerin tanımları (Ders 16.12), güç azaltmanın yerini aldığı indüksiyon değişkenleri (Ders 16.16). **Ölü kod eliminasyonu** (dead code elimination, DCE) bunları temizleyen geçiş. "Ölü" iki anlamda kullanılıyor: sonucu hiç kullanılmayan komutlar ve hiç çalışmayan (ulaşılamayan) kod. Bu derste ikisini de ve ardından CFG'nin kendisini sadeleştiriyoruz.

---

## 1. Basit ölü kod

Bir komut yan etkisizse (bellek yazmıyor, çağrı yapmıyor, bir dal ya da dönüş değil) ve tanımladığı yazmaç hiçbir yerde okunmuyorsa silinebilir. Silmek başka komutları da ölü yapabilir; değişiklik kalmayana kadar tekrarlanıyor:

```cpp
/* ---- 1. basit olu kod: kullanimi olmayan tanimlar ---- */
int dce(Fonksiyon &f) {
    int silinen = 0;
    for (bool degisti = true; degisti;) {
        degisti = false;
        std::vector<int> kullanim(f.yz.size(), 0);
        for (auto &b : f.bloklar) for (auto &k : b->k) for (int u : kullanimlar(k)) kullanim[u]++;
        for (auto &b : f.bloklar) {
            size_t once = b->k.size();
            std::erase_if(b->k, [&](const Komut &k) {
                return k.h >= 0 && !kullanim[k.h] && !yan_etkili_mi(k.op);
            });
            silinen += (int)(once - b->k.size());
            degisti |= once != b->k.size();
        }
    }
    return silinen;
}
```

SSA'da "hiçbir yerde okunmuyor" tam olarak "canlı değil" demek (Ders 16.5): tanım tek, kullanım sayısı sıfırsa değer hiçbir yolda okunmuyor. SSA olmayan kodda ise bir yazmacın bir tanımı ölü, başka bir tanımı canlı olabilir; bu basit sürüm o durumda yalnızca hiç okunmayan yazmaçları siliyor.

`yukle`, `bol` ve `mod` silinebilir sayılıyor, oysa üçü de çalışma zamanında hata verebilir (geçersiz adres, sıfıra bölme). C'de bunlar tanımsız davranış: derleyici programın bunları yapmadığını varsayabilir. Clang da kullanılmayan bir `x / y`'yi siliyor. Bizim IR yorumlayıcımızda bu, optimize edilmemiş programın "çalışma hatası" verip optimize edilmişin vermemesi demek; ama yalnızca zaten tanımsız davranan programlar için.

**Sınırı.** Basit DCE döngüsel ölü değerleri silemiyor:

```c
#include <stdio.h>
int g;
int f(int n, int k) {
    int s = 0, t = 0;
    for (int i = 0; i < n; i++) {
        s = s + i;
        if (k > 0) t = t + i * k;
    }
    g = s;
    return 0;
}
int main(void) { printf("%d %d\n", f(10, 3), g); return 0; }
```

`t` hesaplanıyor ama hiç kullanılmıyor. SSA'da:

```text
$ ./minic -p=ssa,kopya,dce -f=f ornekler/f16/olu.c
fonk f(n, k)
B0:
    n.1 = param 0
    k.1 = param 1
    atla B1
B1:                                ; onculler: B0 B4
    i.2 = phi [0, B0], [i.3, B4]
    t.2 = phi [0, B0], [t.4, B4]
    s.2 = phi [0, B0], [s.3, B4]
    t1 = kucuk.i32 i.2, n.1
    dal t1, B2, B5
B2:                                ; onculler: B1
    s.3 = topla.i32 s.2, i.2
    t3 = buyuk.i32 k.1, 0
    dal t3, B3, B4
B3:                                ; onculler: B2
    t4 = carp.i32 i.2, k.1
    t.3 = topla.i32 t.2, t4
    atla B4
B4:                                ; onculler: B2 B3
    t.4 = phi [t.2, B2], [t.3, B3]
    i.3 = topla.i32 i.2, 1
    atla B1
B5:                                ; onculler: B1
    t8 = global @g
    sakla.i32 [t8], s.2
    don 0
```

`t.2 = phi [0, B0], [t.4, B4]`, `t.4 = phi [t.2, B2], [t.3, B3]`, `t.3 = topla t.2, t4`: her biri ötekini kullanıyor. Hiçbirinin kullanım sayısı sıfır değil, ama hepsi birlikte ölü: döngünün dışına hiç çıkmıyorlar. Kullanım saymak bunu göremiyor.

## 2. Agresif ölü kod

Cytron ve arkadaşlarının (1991) çözümü yönü tersine çevirmek: "ölü olduğu kanıtlananı sil" yerine "**canlı olduğu kanıtlananı tut**". Bir çöp toplayıcının işaretle ve süpür (mark and sweep) yaptığı gibi:

1. **Kritik komutlar** canlıdır: dışarıdan görünen etkileri olanlar. `sakla`, `blokkopya`, `sifirla`, `cagir`, `don`.
2. Canlı bir komutun işlenenlerinin **tanımları** canlıdır.
3. Canlı bir komutun bloğunun çalışıp çalışmayacağına **karar veren dallar** canlıdır. Bunlar Ders 16.7'deki ters baskınlık sınırındaki blokların sonlandırıcıları: kontrol bağımlılığı.
4. Canlı bir φ'nin değerinin geldiği kenarlar canlıdır: öncül blokların sonlandırıcıları.
5. İşaretlenmeyen her şey ölü: silinir. İşaretlenmeyen bir `dal` ise, hangi kola gidilirse gidilsin hiçbir canlı komutu etkilemiyor demek; **en yakın canlı sonra-baskına** giden bir `atla`ya çevrilir.

```cpp
/* ---- 2. agresif olu kod (SSA): isaretle ve supur ---- */
int adce(Fonksiyon &f) {
    if (!f.ssa) { fprintf(stderr, "adce: once SSA gerekli\n"); return 0; }
    Baskinlik pd = baskinlik(f, true);
    std::map<int, std::pair<Blok *, Komut *>> tanim;
    for (auto &b : f.bloklar) for (auto &k : b->k) if (k.h >= 0) tanim[k.h] = {b.get(), &k};
    std::set<const Komut *> canli;
    std::set<Blok *> canli_blok;
    std::vector<std::pair<Blok *, Komut *>> is;
    auto isaretle = [&](Blok *b, Komut *k) {
        if (canli.insert(k).second) { is.push_back({b, k}); canli_blok.insert(b); }
    };
    for (auto &b : f.bloklar)                       /* kritik komutlar: disari gorunen etkiler */
        for (auto &k : b->k)
            if (k.op == Op::sakla || k.op == Op::blokkopya || k.op == Op::sifirla || k.op == Op::cagir || k.op == Op::don)
                isaretle(b.get(), &k);
    for (;;) {
        while (!is.empty()) {
            auto [b, k] = is.back(); is.pop_back();
            for (int u : kullanimlar(*k))            /* islenenlerin tanimlari */
                if (tanim.count(u)) isaretle(tanim[u].first, tanim[u].second);
            if (k->op == Op::phi)                    /* degerin geldigi kenarlar */
                for (Blok *o : k->b) isaretle(o, &o->sonlandirici());
            for (Blok *c : pd.siniri(b))             /* bu bloga karar veren dallar */
                if (c) isaretle(c, &c->sonlandirici());
        }
        /* canli olmayan bir dal, en yakin canli sonra-baskinina atlayacak. O blokta canli bir phi varsa ya da
           yoksa (sonsuz dongu), dali canli say ve isaretlemeye devam et. */
        bool ek = false;
        for (auto &b : f.bloklar) {
            Komut &s = b->sonlandirici();
            if (s.op != Op::dal || canli.count(&s)) continue;
            Blok *t = pd.anlik(b.get());
            while (t && !canli_blok.count(t)) t = pd.anlik(t);
            bool canli_phi = false;               /* canli olmayan phi'ler zaten silinecek */
            if (t) for (auto &k : t->k) canli_phi |= k.op == Op::phi && canli.count(&k);
            if (!t || canli_phi) { isaretle(b.get(), &s); ek = true; }
        }
        if (!ek) break;
    }
    /* supur */
    int silinen = 0;
    for (auto &b : f.bloklar) {
        Komut &s = b->sonlandirici();
        if (s.op == Op::dal && !canli.count(&s)) {
            Blok *t = pd.anlik(b.get());
            while (!canli_blok.count(t)) t = pd.anlik(t);
            for (Blok *eski : s.b) if (eski != t) phi_kenar_sil(eski, b.get());
            s.op = Op::atla; s.a.clear(); s.b = {t};
            canli.insert(&s);
            silinen++;
        }
        size_t once = b->k.size();
        std::erase_if(b->k, [&](const Komut &k) { return !sonlandirici_mi(k.op) && !canli.count(&k); });
        silinen += (int)(once - b->k.size());
    }
    kenarlari_yenile(f);
    ulasilmazlari_sil(f);
    return silinen;
}
```

Bir ayrıntı: ölü bir dalı bir sonra-baskına yönlendirirken, hedef blokta canlı φ'ler varsa φ'ye yeni bir öncülden giriş eklemek gerekir; hangi değerin gireceği belirsiz. Bu durumda dal canlı sayılıyor ve işaretleme sürüyor. Sanal çıkış dışında canlı bir sonra-baskın hiç yoksa (sonsuz bir döngü) dal yine canlı sayılıyor.

```text
$ ./minic -p=ssa,kopya,adce -f=f ornekler/f16/olu.c
fonk f(n, k)
B0:
    n.1 = param 0
    atla B1
B1:                                ; onculler: B0 B4
    i.2 = phi [0, B0], [i.3, B4]
    s.2 = phi [0, B0], [s.3, B4]
    t1 = kucuk.i32 i.2, n.1
    dal t1, B2, B5
B2:                                ; onculler: B1
    s.3 = topla.i32 s.2, i.2
    atla B4
B4:                                ; onculler: B2
    i.3 = topla.i32 i.2, 1
    atla B1
B5:                                ; onculler: B1
    t8 = global @g
    sakla.i32 [t8], s.2
    don 0
```

`t`'nin üç sürümü ve `i * k` gitti; `sakla` kritik, `s` onun işleneni, `i` `s`'nin, döngü testi `i`'ye ve `s`'nin hesaplandığı bloğa karar veriyor: hepsi canlı. `if (k > 0)`'nin dalı ise artık hiçbir canlı komuta karar vermiyor (B3'teki her şey ölü) ve en yakın canlı sonra-baskına, B4'e giden bir atlamaya dönüştü; B3 ulaşılamaz olup silindi. `k > 0` karşılaştırması ve `k`'nin `param`'ı da gitti. Ardından CFG sadeleştirmesi (Bölüm 4) tek kenarla bağlı B2 ile B4'ü birleştiriyor:

```text
$ ./minic -p=ssa,kopya,adce,cfg-sade -f=f ornekler/f16/olu.c
fonk f(n, k)
B0:
    n.1 = param 0
    atla B1
B1:                                ; onculler: B0 B2
    i.2 = phi [0, B0], [i.3, B2]
    s.2 = phi [0, B0], [s.3, B2]
    t1 = kucuk.i32 i.2, n.1
    dal t1, B2, B5
B2:                                ; onculler: B1
    s.3 = topla.i32 s.2, i.2
    i.3 = topla.i32 i.2, 1
    atla B1
B5:                                ; onculler: B1
    t8 = global @g
    sakla.i32 [t8], s.2
    don 0
```

## 3. Ölü döngüler

Ders 16.12'deki SCCP örneğinde döngü sonuca hiçbir katkı yapmıyordu. Agresif DCE bütün döngüyü siliyor:

```text
$ ./minic -p=ssa,kopya,sccp,adce,cfg-sade -f=f ornekler/f16/sccp.c
fonk f(n)
B0:
    don 8
```

Bu güvenli mi? Döngü belki hiç bitmeyecekti. Bir örnek:

```c
#include <stdio.h>
void collatz(int n) {
    while (n != 1) {
        if (n % 2) n = 3 * n + 1;
        else n = n / 2;
    }
}
void bekle(void) {
    while (1) { }
}
int main(void) { collatz(27); printf("bitti\n"); return 0; }
```

`collatz` her `n` için biter mi? Kimse bilmiyor (Ders 14.11'deki açık problemlerden biri). Yine de:

```text
$ ./minic -p=ssa,kopya,adce,cfg-sade -f=collatz ornekler/f16/sonsuz.c
fonk collatz(n)
B0:
    don 0
$ clang -O2 -S -o - ornekler/f16/sonsuz.c        (collatz)
_collatz:                               ; @collatz
	ret
```

İkisi de döngüyü siliyor. C11'in 6.8.5p6 maddesi buna izin veriyor: koşulu sabit bir ifade olmayan, giriş/çıkış yapmayan, `volatile` nesnelere ve atomik işlemlere dokunmayan bir döngünün **biteceği varsayılabilir**. Koşulu sabit olan `while (1) { }` ise korunuyor:

```text
$ ./minic -p=ssa,kopya,adce,cfg-sade -f=bekle ornekler/f16/sonsuz.c
fonk bekle()
B0:                                ; onculler: B0
    atla B0
```

Bizim algoritmamızda bu, "canlı sonra-baskın yok" kuralından geliyor: sonsuz döngü sanal çıkışa bağlı ve dalının yönlendirilecek bir yeri yok. (`while (1)`'in koşulu zaten bir dal üretmiyor; döngü tek bir `atla B0`.) C++ ise sonlanma varsayımını daha da geniş tutuyor; C++26'ya kadar `while (1) { }` bile tanımsız davranıştı.

## 4. CFG sadeleştirme

Optimizasyonlar CFG'de iz bırakıyor: yalnızca bir `atla` içeren bloklar, tek kenarla bağlı blok çiftleri, koşulu sabitleşmiş dallar. Cooper ve Torczon'un "Clean" algoritması bunları sonsırada dolaşarak temizliyor:

```cpp
/* ---- 3. CFG sadelestirme (Cooper ve Torczon'un "Clean" algoritmasi) ---- */
static void hedef_degistir(Blok *b, Blok *eski, Blok *yeni) {
    Komut &s = b->sonlandirici();
    for (auto &h : s.b) if (h == eski) h = yeni;
    if (s.op == Op::dal && s.b[0] == s.b[1]) { s.op = Op::atla; s.a.clear(); s.b.pop_back(); }
}

int cfg_sade(Fonksiyon &f) {
    int n = 0;
    for (bool degisti = true; degisti;) {
        degisti = false;
        auto sira = ters_sonsira(f);
        for (auto it = sira.rbegin(); it != sira.rend() && !degisti; ++it) {   /* sonsira */
            Blok *b = *it;
            Komut &s = b->sonlandirici();
            /* a. sabit kosullu dal -> atlama */
            if (s.op == Op::dal && s.a[0].sabit()) {
                Blok *giden = s.a[0].s ? s.b[0] : s.b[1], *gitmeyen = s.a[0].s ? s.b[1] : s.b[0];
                phi_kenar_sil(gitmeyen, b);
                s.op = Op::atla; s.a.clear(); s.b = {giden};
                degisti = true; break;
            }
            if (s.op != Op::atla) continue;
            Blok *t = s.b[0];
            /* b. bos blok: yalnizca "atla t" iceren b'nin onculleri dogrudan t'ye gitsin */
            if (b->k.size() == 1 && b != f.giris() && t != b) {
                bool uygun = !b->onc.empty();
                for (Blok *p : b->onc) {
                    for (Blok *x : p->son) uygun &= x != t;   /* p zaten t'ye gidiyorsa phi bozulur */
                    uygun &= p != b;
                }
                if (uygun) {
                    for (auto &k : t->k) {              /* t'nin phi'lerinde b'nin girisi her oncul icin */
                        if (k.op != Op::phi) break;
                        size_t j = 0;
                        while (k.b[j] != b) j++;
                        Isl v = k.a[j];
                        k.a.erase(k.a.begin() + j); k.b.erase(k.b.begin() + j);
                        for (Blok *p : b->onc) { k.a.push_back(v); k.b.push_back(p); }
                    }
                    for (Blok *p : std::vector<Blok *>(b->onc)) hedef_degistir(p, b, t);
                    kenarlari_yenile(f);
                    degisti = true; break;
                }
            }
            /* c. birlestirme: b'nin tek ardili t, t'nin tek onculu b */
            if (t != b && t != f.giris() && t->onc.size() == 1) {
                b->k.pop_back();
                for (auto &k : t->k) {
                    if (k.op == Op::phi) { k.op = Op::kopya; k.b.clear(); }   /* tek girisli phi bir kopya */
                    b->k.push_back(k);
                }
                for (Blok *x : t->son)
                    for (auto &k : x->k) {
                        if (k.op != Op::phi) break;
                        for (auto &o : k.b) if (o == t) o = b;
                    }
                Komut bos(Op::don); bos.a = {Isl::S(0)};
                t->k = {bos};                        /* t artik ulasilamaz; silinecek */
                kenarlari_yenile(f);
                degisti = true; break;
            }
        }
        if (degisti) { n++; ulasilmazlari_sil(f); }
    }
    return n;
}
```

Üç dönüşüm:

- **Sabit dal → atlama.** Bırakılan ardılın φ'lerinden bu bloğun girişi siliniyor.
- **Boş blok.** Yalnızca `atla t` içeren bir bloğun öncülleri doğrudan `t`'ye gidiyor. `t`'de φ varsa boş bloğun girişi her öncül için çoğaltılıyor. Bir öncül zaten `t`'ye gidiyorsa (bir `dal`'ın iki kolu da `t`'ye çıkacaksa) dönüşüm yapılmıyor: φ'ye aynı öncülden iki farklı değer gelebilirdi.
- **Birleştirme.** `b`'nin tek ardılı `t` ve `t`'nin tek öncülü `b` ise ikisi tek blok oluyor. `t`'nin tek girişli φ'leri kopyaya dönüşüyor.

Kitaptaki dördüncü dönüşüm, boş bir bloğun sonundaki `dal`'ı öncülüne taşımak (branch hoisting), burada yok.

## 5. Rastgele programların bulduğu bir hata

Bu geçişi Ders 16.2'deki `fuzz.py` ile sınarken, ilk 100 programın ikincisinde (tohum 1) derleyici çöktü:

```text
libc++abi: terminating due to uncaught exception of type std::out_of_range: map::at:  key not found
```

Hata ayıklayıcıda çökme Ders 16.1'deki doğrulayıcının içinde, baskınlık ağacında bir bloğu ararken çıktı: bir blok ağaçta yoktu, yani girişten ulaşılamıyordu ama fonksiyonda duruyordu. Doğrulayıcının bu durumu çökmek yerine raporlaması sağlanınca IR görülebildi: sabit bir dalın atlamaya çevrildiği B3'ün bıraktığı B5'in hiç öncülü yoktu ve B6'nın öncül listesinde hâlâ duruyordu. Sebep: `cfg_sade` dalı atlamaya çevirdikten sonra ulaşılamayan blokları sildi, ama `ulasilmazlari_sil` blokların **eski** ardıl listelerine bakarak arama yaptı; B3'ün ardıl listesi hâlâ B5'i içeriyordu. Düzeltme tek satır: `ulasilmazlari_sil` aramaya başlamadan önce kenarları sonlandırıcılardan yeniden kuruyor (Ders 16.3'teki kod bu yüzden `kenarlari_yenile` ile başlıyor).

Sekiz test programının hiçbiri bu durumu üretmiyordu: koşulu sabit olan bir dal, ardından iki boş blok ve bunların bir φ'ye birleşmesi. Rastgele üretilen bir `(-294967296 ? ... : ...)` ifadesi tam bunu yaptı. Bu fazdaki her geçiş bu yüzden hem testlerle hem rastgele programlarla sınanıyor:

```text
$ EK_KIPLER="ssa,dce,cikis ssa,kopya,adce,cikis ssa,sccp,adce,cfg-sade,cikis" ./test.sh
8 test gecti, 0 test kaldi
$ python3 fuzz.py 200 dalli "-calistir -p=ssa,kopya,adce,cfg-sade,cikis"
200 rastgele program, 0 fark
```

---

## Alıştırmalar

**1** – `olu.c`'de `g = s;` satırını silersek agresif DCE neyi tutar? Fonksiyon kaç komuta iner?

**2** – Agresif DCE'de kritik komutlar arasında `yukle` neden yok? `volatile` bir değişkenden okumayı destekleseydik ne değişirdi?

**3** – `if (x) y = 1; else y = 1;` için SSA'da φ ve dal ne olur? Hangi geçiş sırası dalı tamamen siler?

**4** – CFG sadeleştirmesinin "boş blok" dönüşümünde, öncül zaten `t`'ye gidiyorsa dönüşümü neden yapmıyoruz? Bir örnek CFG çiz.

<details>
<summary>Cevaplar</summary>

**1** – Hiçbir `sakla` ya da çağrı kalmaz; tek kritik komut `don 0`. Döngünün dalı hiçbir canlı komuta karar vermez, girişten `don`'a giden bir atlamaya dönüşür, döngü ulaşılamaz olup silinir. Fonksiyon `don 0`'a iner (`param`'lar da ölü).

**2** – `yukle`'nin dışarıdan görünen bir etkisi yok: sonucu kullanılmıyorsa programın davranışı değişmiyor (tanımsız davranan programlar dışında). `volatile` bir okuma ise donanımla konuşabilir (bir aygıt yazmacını okumak onun durumunu değiştirebilir); kritik sayılmalı. IR'a bir `volatile` bayrağı eklemek ve kritik komut listesine o bayraklı yüklemeleri katmak gerekirdi.

**3** – `y.3 = phi [1, B1], [1, B2]`. SCCP φ'yi 1 bulur; `y`'nin kullanımlarına 1 yazılır. Dal artık hiçbir canlı komuta karar vermiyor; agresif DCE onu birleşme bloğuna giden bir atlamaya çevirir, iki kol ulaşılamaz olur. `ssa,sccp,adce,cfg-sade`.

**4** – Öncül `p`, `dal c, b, t` ile bitsin ve `b` boş (`atla t`). `t`'de `x = phi [x1, b], [x2, p]`. `b`'yi silip `p`'nin iki kolunu da `t`'ye yönlendirirsek `p` → `t` iki kenar olur ve φ'de iki `p` girişi farklı değerler (`x1` ve `x2`) taşır: hangisinin geçerli olduğu artık kenardan anlaşılamaz. Bu yüzden `b` korunuyor.

</details>

---

## Kaynaklar

- Ron Cytron ve diğerleri, "Efficiently Computing Static Single Assignment Form and the Control Dependence Graph", *ACM TOPLAS* 13(4), 1991, Bölüm 7.1.
- Cooper ve Torczon, *Engineering a Compiler*, 3. baskı, Bölüm 10.2 ("Eliminating Useless and Unreachable Code").
- ISO/IEC 9899:2011 (C11), 6.8.5 ("Iteration statements"), paragraf 6.
- Hans Boehm, "N1528: Why undefined behavior for infinite loops?", WG14, 2010.

**Sıradaki ders:** Global değer numaralandırma. LVN'yi baskınlık ağacı üzerinde bütün fonksiyona yaymak; ortak alt ifade eliminasyonu ve kısmi fazlalık eliminasyonunun (PRE) sezgisi.
