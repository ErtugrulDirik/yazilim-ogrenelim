---
title: "16.9 SSA'dan çıkış"
description: "φ-fonksiyonlarını gerçek komutlara çevirmek: her φ için öncüllerin sonuna kopya koyan saf yöntem; SSA'da kopya yaymanın ardından bu yöntemin yanlış sonuç verdiği iki klasik durum, kayıp kopya ve takas problemleri, ikisinin de IR yorumlayıcısında yeniden üretilmesi; kritik kenarları bölmek ve her kenarın kopyalarını paralel kopya olarak sıraya dizmek; döngüsel kopyaları geçici bir yazmaçla kırmak; çıkışın eklediği kopyaları canlılıkla (girişim grafı) birleştirmek ve test programlarında çalışan komut sayıları."
---

Ders 16.8'de programı SSA'ya çevirdik. Optimizasyonlar SSA'da yapılacak (Ders 16.10–16.16), ama sonunda program gerçek bir makinede çalışacak ve hiçbir makinede φ komutu yok. Bu derste φ'leri sıradan kopyalara çeviriyoruz. İlk bakışta basit görünen bu iş, SSA üzerinde optimizasyon yapıldıktan sonra iki ince hataya açık; derleyici yazarlarının bu hataları bulması on yıl sürdü (Briggs ve arkadaşları 1998).

---

## 1. Saf yöntem

`x.3 = phi [x.1, B1], [x.2, B2]`'nin anlamı: B1'den gelindiyse `x.3 = x.1`, B2'den gelindiyse `x.3 = x.2`. En doğal çeviri bu kopyaları öncüllerin **sonuna**, atlamadan hemen önce koymak:

```cpp
/* ---- saf cikis: her phi icin her oncule bir kopya ---- */
int ssa_cikis_saf(Fonksiyon &f) {
    int n = 0;
    for (auto &b : f.bloklar) {
        for (auto &k : b->k) {
            if (k.op != Op::phi) break;
            for (size_t j = 0; j < k.a.size(); j++) {
                Komut c(Op::kopya); c.h = k.h; c.a = {k.a[j]};
                sonlandiricidan_once(k.b[j], c);
                n++;
            }
        }
        std::erase_if(b->k, [](const Komut &k) { return k.op == Op::phi; });
    }
    f.ssa = false;
    return n;
}
```

Doğrudan Ders 16.8'in çıktısına uygulanınca çalışıyor: `EK_KIPLER="ssa,cikis-saf"` ile bütün testler geçiyor. Sorun, SSA üzerinde optimizasyon yaptıktan **sonra** ortaya çıkıyor.

## 2. Kopya yayma

SSA'nın en basit optimizasyonu: `x = y` bir kopyaysa, `x`'in her kullanımına `y` yazılabilir ve kopya silinebilir. SSA'da bu her zaman doğru, çünkü ne `x` ne `y` bir daha tanımlanıyor; `x` her yerde `y`'ye eşit.

```cpp
/* ---- SSA'da kopya yayma: x = a ise x'in her kullanimi a olur ---- */
int kopya_yay(Fonksiyon &f) {
    std::map<int, Isl> yerine;
    for (auto &b : f.bloklar)
        for (auto &k : b->k)
            if (k.op == Op::kopya) yerine[k.h] = k.a[0];
    auto coz_ = [&](Isl i) {
        for (int adim = 0; !i.sabit() && yerine.count(i.r) && adim < 1000; adim++) i = yerine[i.r];
        return i;
    };
    for (auto &b : f.bloklar) {
        for (auto &k : b->k) for (auto &i : k.a) i = coz_(i);
        std::erase_if(b->k, [](const Komut &k) { return k.op == Op::kopya; });
    }
    return (int)yerine.size();
}

static void sonlandiricidan_once(Blok *b, const Komut &k) { b->k.insert(b->k.end() - 1, k); }
```

Ders 16.2'deki son ek `++` kopyası (`t20 = i.2; i.3 = topla t20, 1`) bu geçişle `i.3 = topla i.2, 1` oluyor. Kopya yayma, sabit yayılımı ve değer numaralandırmanın bıraktığı kopyaları temizlediği için her boru hattında birkaç kez çalışıyor. Ama φ'lerin işlenenlerini de değiştiriyor ve bu, saf çıkışın varsayımlarını bozuyor.

## 3. Kayıp kopya problemi

```c
#include <stdio.h>
int son_deger(int n) {
    int x = 0, y;
    do {
        y = x;
        x = x + 1;
    } while (x < n);
    return y;
}
int main(void) { printf("%d\n", son_deger(10)); return 0; }
```

`son_deger(10)` döngüden çıkmadan önceki son `x`'i, yani 9'u döndürmeli. SSA'da ve kopya yaymadan sonra:

```text
$ ./minic -p=ssa,kopya -f=son_deger ornekler/f16/kayip_kopya.c
fonk son_deger(n)
B0:
    n.1 = param 0
    atla B1
B1:                                ; onculler: B0 B1
    x.2 = phi [0, B0], [x.3, B1]
    x.3 = topla.i32 x.2, 1
    t2 = kucuk.i32 x.3, n.1
    dal t2, B1, B2
B2:                                ; onculler: B1
    don x.2
```

`y = x` kopyası yayıldı: `return y` artık `don x.2`. Yani döngüden sonra **φ'nin sonucu** okunuyor. Saf çıkış `x.2 = x.3` kopyasını B1'in sonuna, `dal`'dan önce koyuyor:

```text
$ ./minic -p=ssa,kopya,cikis-saf -f=son_deger ornekler/f16/kayip_kopya.c
fonk son_deger(n)
B0:
    n.1 = param 0
    x.2 = 0
    atla B1
B1:                                ; onculler: B0 B1
    x.3 = topla.i32 x.2, 1
    t2 = kucuk.i32 x.3, n.1
    x.2 = x.3
    dal t2, B1, B2
B2:                                ; onculler: B1
    don x.2
```

Döngüden çıkılırken de bu kopya çalışıyor ve `x.2`'nin eski değeri (9) yeni değerle (10) eziliyor; B2'de `don x.2` 10 döndürüyor:

```text
$ clang -o kayip_kopya ornekler/f16/kayip_kopya.c && ./kayip_kopya
9
$ ./minic -calistir -p=ssa,cikis-saf ornekler/f16/kayip_kopya.c
9
$ ./minic -calistir -p=ssa,kopya,cikis-saf ornekler/f16/kayip_kopya.c
10
```

Kopya yaymadan önce sonuç doğru (`y` ayrı bir yazmaçtı ve kopyanın ezmesinden etkilenmiyordu); kopya yaymadan sonra bir kopya "kayboldu". Sebep: B1 → B1 kenarı **kritik**. Kaynağının birden çok ardılı (B1 ve B2), hedefinin birden çok öncülü (B0 ve B1) var. Kopya bu kenara özgü olmalı, ama B1'in sonuna konunca B1 → B2 kenarında da çalışıyor.

## 4. Takas problemi

```c
#include <stdio.h>
int main(void) {
    int a = 1, b = 2, i = 0;
    while (i < 5) {
        int t = a;
        a = b;
        b = t;
        i = i + 1;
    }
    printf("%d %d\n", a, b);
    return 0;
}
```

```text
$ ./minic -p=ssa,kopya -f=main ornekler/f16/takas.c
fonk main()
B0:
    atla B1
B1:                                ; onculler: B0 B2
    i.2 = phi [0, B0], [i.3, B2]
    b.2 = phi [2, B0], [a.2, B2]
    a.2 = phi [1, B0], [b.2, B2]
    t1 = kucuk.i32 i.2, 5
    dal t1, B2, B3
B2:                                ; onculler: B1
    i.3 = topla.i32 i.2, 1
    atla B1
B3:                                ; onculler: B1
    t3 = global @"%d %d\n"
    t4 = cagir printf(t3, a.2, b.2)
    don 0
```

Kopya yayma `t = a; a = b; b = t` üçlüsünü ortadan kaldırdı ve geriye iki φ kaldı: `b.2 = phi [..., a.2]` ve `a.2 = phi [..., b.2]`. Bu iki φ **aynı anda** değerlenir: yeni `b` eski `a`, yeni `a` eski `b`. Saf çıkış bunları B2'nin sonuna **sırayla** koyuyor: `b.2 = a.2; a.2 = b.2`. İkinci kopya, birincinin az önce ezdiği değeri okuyor ve iki değişken de aynı değeri alıyor:

```text
$ ./minic -calistir -p=ssa,kopya,cikis-saf ornekler/f16/takas.c
1 1
$ ./minic -calistir ornekler/f16/takas.c
2 1
```

Burada kenar kritik değil; sorun kopyaların sırası. Bir bloğun φ'leri birlikte bir **paralel kopya** oluşturuyor ve paralel kopya, sıralı kopyalarla dikkatsizce yazılamıyor.

## 5. Doğru çıkış

İki problemin iki çaresi var.

**Kritik kenar bölme.** Kritik bir kenarın ortasına yeni, boş bir blok koy: `p → h` kenarı `p → ara → h` olur. Kenara özgü kopyalar artık o bloğa konabilir ve yalnızca o kenarda çalışır.

```cpp
/* ---- kritik kenar: birden cok ardili olan bir bloktan phi'li bir bloga ---- */
int kritik_kenar_bol(Fonksiyon &f) {
    int n = 0;
    size_t sayi = f.bloklar.size();
    for (size_t i = 0; i < sayi; i++) {
        Blok *p = f.bloklar[i].get();
        if (p->son.size() < 2) continue;
        Komut &s = p->sonlandirici();
        for (auto &hedef : s.b) {
            Blok *h = hedef;
            if (h->k.empty() || h->k[0].op != Op::phi) continue;
            Blok *ara = f.yeni_blok();           /* p -> ara -> h */
            Komut a(Op::atla); a.b = {h};
            ara->k.push_back(a);
            hedef = ara;
            for (auto &k : h->k) {
                if (k.op != Op::phi) break;
                for (auto &x : k.b) if (x == p) { x = ara; break; }
            }
            n++;
        }
    }
    kenarlari_yenile(f);
    return n;
}
```

**Paralel kopyayı sıralama.** Bir kenarın kopyaları (`d₁, d₂, ... ← s₁, s₂, ...`) şu kuralla sıraya diziliyor: hedefi başka hiçbir bekleyen kopyanın kaynağı olmayan bir kopya güvenle yazılabilir. Böyle bir kopya kalmadıysa kalanlar bir **döngü** oluşturur (`a ← b, b ← a`); döngüyü kırmak için bir hedefin eski değeri geçici bir yazmaca kurtarılır ve onu okuyan kopyalar o geçiciyi okur. Bu, iki değişkenin değerini üçüncü bir değişkenle takas etmenin genel hali.

```cpp
/* ---- paralel kopyayi siraya dizme: d1,d2,... = s1,s2,... ayni anda ---- */
static int paralel_kopya(Fonksiyon &f, Blok *b, std::vector<std::pair<int, Isl>> bekleyen) {
    int yazilan = 0;
    std::erase_if(bekleyen, [](auto &c) { return !c.second.sabit() && c.first == c.second.r; });
    while (!bekleyen.empty()) {
        bool ilerledi = false;
        for (size_t j = 0; j < bekleyen.size(); j++) {
            int d = bekleyen[j].first;
            bool kaynak_mi = false;              /* d'yi baska bir bekleyen kopya hala okuyor mu? */
            for (auto &c : bekleyen) kaynak_mi |= !c.second.sabit() && c.second.r == d;
            if (kaynak_mi) continue;
            Komut k(Op::kopya); k.h = d; k.a = {bekleyen[j].second};
            sonlandiricidan_once(b, k);
            yazilan++;
            bekleyen.erase(bekleyen.begin() + j);
            ilerledi = true;
            break;
        }
        if (ilerledi) continue;
        /* kalanlarin hepsi bir dongude (ornegin takas a,b = b,a): birini gecici bir yazmaca kurtar */
        int d = bekleyen[0].first;
        int t = f.yeni_yazmac(f.yz[d].ad + "'", f.yz[d].tip);
        Komut k(Op::kopya); k.h = t; k.a = {Isl::Y(d)};
        sonlandiricidan_once(b, k);
        yazilan++;
        for (auto &c : bekleyen) if (!c.second.sabit() && c.second.r == d) c.second = Isl::Y(t);
    }
    return yazilan;
}

int ssa_cikis(Fonksiyon &f) {
    int bolunen = kritik_kenar_bol(f), n = 0;
    for (auto &bp : f.bloklar) {
        Blok *b = bp.get();
        if (b->k.empty() || b->k[0].op != Op::phi) continue;
        for (Blok *p : std::vector<Blok *>(b->onc)) {
            std::vector<std::pair<int, Isl>> kopyalar;
            for (auto &k : b->k) {
                if (k.op != Op::phi) break;
                for (size_t j = 0; j < k.b.size(); j++) if (k.b[j] == p) kopyalar.push_back({k.h, k.a[j]});
            }
            n += paralel_kopya(f, p, kopyalar);
        }
        std::erase_if(b->k, [](const Komut &k) { return k.op == Op::phi; });
    }
    f.ssa = false;
    if (gecis_izi) fprintf(stderr, "  %s: %d kritik kenar bolundu, %d kopya\n", f.s->ad, bolunen, n);
    return n;
}
```

İki problem birden çözülüyor:

```text
$ ./minic -iz -p=ssa,kopya,cikis -f=son_deger ornekler/f16/kayip_kopya.c
  son_deger: 1 phi
  main: 0 phi
  son_deger: 1 kritik kenar bolundu, 2 kopya
  main: 0 kritik kenar bolundu, 0 kopya
fonk son_deger(n)
B0:
    n.1 = param 0
    x.2 = 0
    atla B1
B1:                                ; onculler: B0 B4
    x.3 = topla.i32 x.2, 1
    t2 = kucuk.i32 x.3, n.1
    dal t2, B4, B2
B2:                                ; onculler: B1
    don x.2
B4:                                ; onculler: B1
    x.2 = x.3
    atla B1
```

B1 → B1 kenarı bölündü: yeni B4 bloğu yalnızca geri kenarda çalışıyor ve `x.2 = x.3` kopyası orada. Döngüden çıkılırken `x.2` hâlâ 9.

```text
$ ./minic -p=ssa,kopya,cikis -f=main ornekler/f16/takas.c
fonk main()
B0:
    i.2 = 0
    b.2 = 2
    a.2 = 1
    atla B1
B1:                                ; onculler: B0 B2
    t1 = kucuk.i32 i.2, 5
    dal t1, B2, B3
B2:                                ; onculler: B1
    i.3 = topla.i32 i.2, 1
    i.2 = i.3
    b.2' = b.2
    b.2 = a.2
    a.2 = b.2'
    atla B1
B3:                                ; onculler: B1
    t3 = global @"%d %d\n"
    t4 = cagir printf(t3, a.2, b.2)
    don 0
```

`b.2'` geçicisi döngüyü kırdı: önce eski `b` kurtarılıyor, sonra `b = a`, sonra `a = ` eski `b`. İki program da doğru:

```text
$ ./minic -calistir -p=ssa,kopya,cikis ornekler/f16/kayip_kopya.c
9
$ ./minic -calistir -p=ssa,kopya,cikis ornekler/f16/takas.c
2 1
```

## 6. Kopyaları birleştirmek

SSA'dan çıkış doğru ama pahalı: her φ her öncülde bir kopyaya dönüşüyor. Test programlarında çalışan IR komutu sayıları (Ders 16.2'deki sayaç):

```text
$ for t in testler/*.c; do ...; done     # SSA'sız, SSA+kopya+çıkış, ayrıca birleştirme
testler/aritmetik.c         450      501      377
testler/bagli_liste.c      2453     2611     2245
testler/dizgi.c             366      379      348
testler/isaretci.c          727      742      660
testler/kontrol.c           729      795      676
testler/ozyineleme.c     655566   711299   622850
testler/struct.c            360      362      356
testler/vki.c              1356     1387     1356
```

İkinci sütun ilkinden **büyük**: kopya yayma bazı kopyaları silse de çıkışın eklediği kopyalar daha çok. Çoğu gereksiz: `i.3 = topla i.2, 1` ve geri kenarda `i.2 = i.3`. `i.2` ve `i.3` hiçbir yerde **aynı anda canlı** değilse ikisi tek bir yazmaç olabilir ve kopya kendi kendine kopyaya (`i = i`) dönüşüp silinir.

Bunun için Ders 16.5'teki canlılıktan bir **girişim grafı** (interference graph) kuruyoruz: bir yazmacın tanımlandığı noktada canlı olan her yazmaç onunla çakışır. `x = y` kopyasında `x` ile `y` çakışmaz sayılıyor: aynı değeri tutuyorlar. Çakışmayan her kopya çifti birleştiriliyor (Chaitin 1982'nin "agresif birleştirme"si):

```cpp
/* ---- kopya birlestirme (coalescing): "x = y" kopyasinda x ve y hicbir yerde ayni anda canli degilse
   ikisi tek bir yazmac olabilir ve kopya kaybolur (Chaitin 1982; Ders 16.5'teki canlilik ile). ---- */
int kopya_birlestir(Fonksiyon &f) {
    if (f.ssa) { fprintf(stderr, "birlestir: SSA'dan cikmis IR bekleniyor\n"); return 0; }
    int n = 0;
    for (bool degisti = true; degisti;) {
        degisti = false;
        /* girisim (interference) grafi: bir tanim noktasinda canli olan her yazmac tanimlananla cakisir */
        Canlilik c = canlilik(f);
        std::vector<std::set<int>> cakisir(f.yz.size());
        for (auto &b : f.bloklar) {
            auto sonra = komut_canliligi(f, b.get(), c.c.out[b->sira]);
            for (size_t j = 0; j < b->k.size(); j++) {
                Komut &k = b->k[j];
                if (k.h < 0) continue;
                sonra[j].her([&](int r) {
                    if (r == k.h || (k.op == Op::kopya && !k.a[0].sabit() && k.a[0].r == r)) return;   /* x = y: x ile y cakismaz */
                    cakisir[k.h].insert(r); cakisir[r].insert(k.h);
                });
            }
        }
        std::vector<int> temsil(f.yz.size());
        for (size_t r = 0; r < temsil.size(); r++) temsil[r] = (int)r;
        std::function<int(int)> bul = [&](int r) { return temsil[r] == r ? r : temsil[r] = bul(temsil[r]); };
        for (auto &b : f.bloklar)
            for (auto &k : b->k) {
                if (k.op != Op::kopya || k.a[0].sabit()) continue;
                int x = bul(k.h), y = bul(k.a[0].r);
                if (x == y || cakisir[x].count(y)) continue;
                temsil[y] = x;                       /* y'nin butun gecisimleri artik x'in */
                for (int z : cakisir[y]) { cakisir[x].insert(z); cakisir[z].insert(x); }
                n++; degisti = true;
            }
        for (auto &b : f.bloklar) {
            for (auto &k : b->k) {
                for (auto &i : k.a) if (!i.sabit()) i.r = bul(i.r);
                if (k.h >= 0) k.h = bul(k.h);
            }
            std::erase_if(b->k, [](const Komut &k) { return k.op == Op::kopya && !k.a[0].sabit() && k.a[0].r == k.h; });
        }
    }
    return n;
}
```

Üçüncü sütun birleştirmeden sonraki sayı: her testte SSA'sız koddan daha az ya da aynı komut. `ozyineleme.c`'de 655.566'dan 622.850'ye. `kayip_kopya.c`'deki `x.2 = x.3` ise birleştirilemiyor: B1'de `x.3` tanımlandığı anda `x.2` hâlâ canlı (döngüden çıkılırsa B2'de okunacak); ikisi gerçekten iki ayrı değer. Gerçek derleyiciler bu birleştirmeyi yazmaç atamasıyla birlikte yapıyor; Boissinot ve arkadaşlarının (2009) yöntemi ise φ'leri çıkarırken girişimi doğrudan SSA'da sınayıp gereksiz kopyaları hiç üretmiyor.

Bütün yöntemlerin test sonuçları:

```text
$ EK_KIPLER="ssa,cikis-saf ssa,kopya,cikis ssa-braun,kopya,cikis ssa,kopya,cikis,birlestir" ./test.sh
8 test gecti, 0 test kaldi
```

Testlerin hiçbiri `ssa,kopya,cikis-saf`'ın hatasını yakalamıyor; bu iki problem ancak özel olarak kurulmuş programlarda görünüyor. Derleyici hatalarının çoğu böyledir: sıradan testler geçer, belirli bir kalıp bozar. Bu yüzden Ders 16.22'de rastgele programlarla da sınayacağız.

---

## Alıştırmalar

**1** – `takas.c`'de üç değişkenli bir döngüsel kaydırma (`t = a; a = b; b = c; c = t;`) yaz. Paralel kopya kaç kopya ve kaç geçici yazmaçla sıralanır? `-p=ssa,kopya,cikis` ile doğrula.

**2** – Kayıp kopya probleminde kenar bölmek yerine kopyayı B2'nin başına `x.2 = ...` olarak koymak bir çözüm olur muydu?

**3** – `paralel_kopya`'da bir döngü yokken bile her zaman ilk uygun kopyayı yazıyoruz. Yazma sırası sonucun doğruluğunu ya da kopya sayısını etkiler mi?

**4** – Birleştirme neden `x = y` kopyasında `x` ile `y`'yi çakışmaz sayıyor? Bu istisna olmasaydı hangi kopyalar hiç birleştirilemezdi?

<details>
<summary>Cevaplar</summary>

**1** – Üç φ: `a ← b`, `b ← c`, `c ← a`. Her hedef bir başka kopyanın kaynağı; döngü. Bir geçici ve dört kopya; MiniC'nin çıktısı `c.2' = c.2; c.2 = a.2; a.2 = b.2; b.2 = c.2'` ve program Clang'la aynı `2 3 1`'i yazıyor. Genel olarak *k* uzunluklu bir döngü *k* + 1 kopya ve bir geçici ister.

**2** – Hayır. B2'nin tek öncülü B1; B2'ye gelindiğinde `x.3` zaten hesaplanmış, ama `x.2`'nin döngü dışındaki değeri bu kez doğru. Asıl sorun geri kenardaki kopyanın çıkış kenarında da çalışması; kopyayı yalnızca geri kenarda çalıştıracak bir yer yok. Kenar bölme tam olarak bu yeri yaratıyor. (B2'de φ olmadığı için oraya kopya konacak bir şey de yok.)

**3** – Doğruluğu etkilemez: "hedefi bekleyen bir kopyanın kaynağı olmayan" her kopya güvenli. Kopya sayısını da etkilemez: döngüsüz kısımlar her durumda tam bir kez yazılıyor; döngüler ise ancak bütün döngüsüz kopyalar bittikten sonra kalıyor ve her döngü bir geçici gerektiriyor.

**4** – `x = y`'nin hemen ardından `y` hâlâ canlı olabilir (başka yerde okunuyorsa). Kural uygulansaydı `x` ile `y` çakışırdı ve tam da birleştirmek istediğimiz kopyalar, yani SSA çıkışının `i.2 = i.3`'leri, hiç birleştirilemezdi. İki yazmaç aynı değeri tuttuğu sürece aynı anda canlı olmaları sorun değil; sorun, biri değişirken ötekinin eski değeri gerekiyorsa çıkar ve o durumda bir başka tanım noktasında girişim zaten görünür.

</details>

---

## Kaynaklar

- Preston Briggs, Keith Cooper, Timothy Harvey ve L. Taylor Simpson, "Practical Improvements to the Construction and Destruction of Static Single Assignment Form", *Software Practice and Experience* 28(8), 1998.
- Benoit Boissinot, Alain Darte, Fabrice Rastello, Benoît Dupont de Dinechin ve Christophe Guillon, "Revisiting Out-of-SSA Translation for Correctness, Code Quality, and Efficiency", CGO 2009.
- Vugranam Sreedhar, Roy Ju, David Gillies ve Vatsa Santhanam, "Translating Out of Static Single Assignment Form", SAS 1999.
- Gregory Chaitin, "Register Allocation & Spilling via Graph Coloring", SIGPLAN 1982.
- Rastello ve Bouchez Tichadou (ed.), *SSA-based Compiler Design*, Bölüm 21.

**Sıradaki ders:** Yerel optimizasyonlar. Sabit katlama, Ders 12'deki yeniden yazma kurallarıyla cebirsel sadeleştirme ve yerel değer numaralandırma.
