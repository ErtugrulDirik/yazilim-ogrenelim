---
title: "16.3 Temel bloklar ve kontrol akış grafı (CFG)"
description: "Doğrusal üç adresli kodu temel bloklara bölmek: liderlerin üç kuralı, etiketlerin bloklara bağlanması, aşağı düşen bloklara açık atlama eklenmesi; blokların kenarlarla kontrol akış grafına dönüşmesi; ulaşılamayan blokların silinmesi; ters sonsıra; Graphviz ile çizim ve Faz 1'deki akış diyagramlarıyla karşılaştırma."
---

Ders 16.2'nin çıktısı etiketler ve atlamalarla dolu düz bir listeydi. Optimizasyonların hemen hepsi bu listeye değil, onun **yapısına** bakar: hangi komutlar her zaman birlikte çalışır, bir komuttan sonra hangi komutlar gelebilir? Bu yapının adı **kontrol akış grafı** (control flow graph, CFG). Düğümleri **temel bloklar**, kenarları blokların birbirine geçişleri. Bu derste doğrusal kodu bloklara bölüp grafı kuruyoruz.

---

## 1. Temel blok

Temel blok, şu iki özelliği olan en uzun komut dizisi:

1. Kontrol yalnızca ilk komuttan girer (ortadaki bir komuta atlanmaz).
2. Kontrol yalnızca son komuttan çıkar (ortada atlama ya da dönüş yok).

Bu tanımın sonucu: bir bloğun ilk komutu çalıştıysa hepsi çalışır, sırayla. Blok içindeki analizler (Ders 16.10'daki yerel değer numaralandırma gibi) bu yüzden kontrol akışını hiç düşünmeden, komutları baştan sona tek kez dolaşarak yapılabiliyor.

## 2. Liderler

Bir bloğun ilk komutuna **lider** denir. Dragon Book'un (8.4.1) üç kuralı:

1. Fonksiyonun ilk komutu liderdir.
2. Bir atlamanın hedefi liderdir.
3. Bir atlamadan (ya da dönüşten) hemen sonra gelen komut liderdir.

Her lider bir blok başlatır, blok bir sonraki lidere kadar sürer. Bizim kodumuzda atlamalar etiketlere gidiyor; etiketler komut değil, ardlarından gelen ilk gerçek komutun adı. Bu yüzden önce etiketler ayıklanıp her biri bir komut indisine bağlanıyor. Kural 2'de yalnızca **gerçekten hedef alınan** etiketler sayılıyor: `do`-`while`'ın koşul etiketi gibi yalnızca `continue` için açılmış ama hiç kullanılmamış bir etiket bir blok başlatmıyor.

```cpp
/* ---- liderler ve bloklar ---- */
void cfg_kur(Fonksiyon &f, bool iz) {
    /* etiketleri ayikla: her etiket, ardindan gelen ilk gercek komutun indisine baglanir */
    std::vector<Komut> R;
    std::map<int, int> etiket_yeri;
    for (auto &k : f.dogrusal) {
        if (k.op == Op::etiket) etiket_yeri[(int)k.k] = (int)R.size();
        else R.push_back(k);
    }
    std::set<int> hedef_alinan;
    for (auto &k : R)
        for (int j = 0; j < 2; j++) if (k.et[j] >= 0) hedef_alinan.insert(etiket_yeri.at(k.et[j]));

    /* Dragon Book 8.4.1: (1) ilk komut, (2) bir atlamanin hedefi, (3) bir atlamadan hemen sonraki komut */
    std::vector<int> lider;
    for (int j = 0; j < (int)R.size(); j++) {
        const char *neden = nullptr;
        if (j == 0) neden = "ilk komut";
        else if (hedef_alinan.count(j)) neden = "bir atlamanin hedefi";
        else if (sonlandirici_mi(R[j - 1].op)) neden = "bir atlama ya da donusun ardindan";
        if (!neden) continue;
        lider.push_back(j);
        if (iz) printf("  lider %3d: %-34s %s\n", j, neden, komut_yaz(f, R[j]).c_str());
    }

    f.bloklar.clear(); f.sonraki_blok = 0;
    std::map<int, Blok *> blogu;                 /* lider indisi -> blok */
    for (int l : lider) blogu[l] = f.yeni_blok();
    for (size_t i = 0; i < lider.size(); i++) {
        Blok *b = blogu[lider[i]];
        int son = i + 1 < lider.size() ? lider[i + 1] : (int)R.size();
        for (int j = lider[i]; j < son; j++) b->k.push_back(R[j]);
    }
    /* atlama hedeflerini bloklara cevir; asagi dusen bloklara acik bir "atla" ekle */
    for (size_t i = 0; i < lider.size(); i++) {
        Blok *b = blogu[lider[i]];
        if (b->k.empty() || !sonlandirici_mi(b->k.back().op)) {
            Komut a{Op::atla};
            a.b = {blogu[lider[i + 1]]};
            b->k.push_back(a);
        }
        Komut &s = b->k.back();
        if (s.op == Op::atla && s.b.empty()) s.b = {blogu.at(etiket_yeri.at(s.et[0]))};
        if (s.op == Op::dal) {
            s.b = {blogu.at(etiket_yeri.at(s.et[0])), blogu.at(etiket_yeri.at(s.et[1]))};
            if (s.b[0] == s.b[1]) { s.op = Op::atla; s.a.clear(); s.b.pop_back(); }   /* iki hedef ayni */
        }
        s.et[0] = s.et[1] = -1;
    }
    kenarlari_yenile(f);
}

void kenarlari_yenile(Fonksiyon &f) {
    for (auto &b : f.bloklar) { b->onc.clear(); b->son.clear(); }
    for (auto &b : f.bloklar) {
        Komut &s = b->sonlandirici();
        if (s.op == Op::don) continue;
        for (Blok *x : s.b) { b->son.push_back(x); x->onc.push_back(b.get()); }
    }
}
```

Blok kurulduktan sonra iki düzeltme yapılıyor. Bir blok bir atlamayla bitmiyorsa (bir sonraki blok bir etiketle başladığı için kesilmişse) kontrol bir sonraki bloğa **düşer**; bu düşüş açık bir `atla` ile yazılıyor. Böylece her bloğun son komutu bir sonlandırıcı oluyor ve blokların sırası anlamsızlaşıyor: blokları istediğimiz gibi yeniden sıralayabilir, silebilir, ekleyebiliriz. İkincisi, iki hedefi aynı olan bir `dal` (bu, dallanan koddan çıkabilir) bir `atla`ya çevriliyor; aynı iki blok arasında iki kenar, Ders 16.8'deki φ-fonksiyonlarını belirsizleştirirdi.

Ders 16.1'deki `toplam` için:

```text
$ ./minic -cfg-iz -f=toplam ornekler/f16/toplam.c
toplam:
  lider   0: ilk komut                          n = param 0
  lider   3: bir atlamanin hedefi               t1 = ke.i32 i, n
  lider   5: bir atlamanin hedefi               s = topla.i32 s, i
  lider   8: bir atlamanin hedefi               don s
  lider   9: bir atlama ya da donusun ardindan  don 0

fonk toplam(n)
B0:
    n = param 0
    s = 0
    i = 1
    atla B1
B1:                                ; onculler: B0 B2
    t1 = ke.i32 i, n
    dal t1, B2, B3
B2:                                ; onculler: B1
    s = topla.i32 s, i
    i = topla.i32 i, 1
    atla B1
B3:                                ; onculler: B1
    don s
B4:
    don 0
(1 ulasilamaz blok silindi)
```

Beş lider, beş blok. Komut 3 (`t1 = ke.i32 i, n`) döngünün başındaki `L0` etiketinin, 5 `L1`'in, 8 `L2`'nin hedefi. Komut 9, yani fonksiyonun sonuna eklenen `don 0`, bir dönüşün hemen ardında olduğu için lider; ama ona hiçbir atlama gitmiyor ve ondan önceki blok bir `don` ile bitiyor. `B4`'ün hiç öncülü yok: **ulaşılamaz**.

## 3. Kenarlar ve ulaşılamaz bloklar

Kenarlar sonlandırıcılardan okunuyor: `atla B` bir kenar, `dal c, B1, B2` iki kenar, `don` hiç. Her blok öncüllerini ve ardıllarını tutuyor; bir geçiş atlamaları değiştirdiğinde ikisi birlikte yeniden kuruluyor:

```cpp
/* ---- giristen ulasilamayan bloklari sil ---- */
int ulasilmazlari_sil(Fonksiyon &f) {
    kenarlari_yenile(f);                         /* kenarlar sonlandiricilardan: guncel olsun */
    std::set<Blok *> ulasilan;
    std::vector<Blok *> yigin = {f.giris()};
    while (!yigin.empty()) {
        Blok *b = yigin.back(); yigin.pop_back();
        if (!ulasilan.insert(b).second) continue;
        for (Blok *s : b->son) yigin.push_back(s);
    }
    int silinen = 0;
    for (auto &b : f.bloklar) {
        if (ulasilan.count(b.get())) continue;
        silinen++;
        for (Blok *s : b->son) {                 /* ardillarin phi'lerinden bu blogu cikar */
            for (auto &k : s->k) {
                if (k.op != Op::phi) continue;
                for (size_t j = 0; j < k.b.size(); j++)
                    if (k.b[j] == b.get()) { k.b.erase(k.b.begin() + j); k.a.erase(k.a.begin() + j); j--; }
            }
        }
    }
    std::erase_if(f.bloklar, [&](auto &b) { return !ulasilan.count(b.get()); });
    kenarlari_yenile(f);
    return silinen;
}
```

Ulaşılamaz bloklar giriş bloğundan derinlik öncelikli bir aramayla bulunup siliniyor. Silinen bir bloğun ardıllarında φ-fonksiyonları varsa, onlardaki "bu bloktan gelen" girişler de siliniyor (φ'ler Ders 16.8'de). Ulaşılamaz bloklar zararsız görünse de analizleri bozuyor: bir veri akışı analizi (Ders 16.4) hiç çalışmayacak bir bloğun bilgisini de birleştirir, baskınlık hesabı (Ders 16.7) ise girişten ulaşılamayan bir bloğa hiç değer veremez. Bu yüzden sürücü CFG'yi kurar kurmaz bunları siliyor.

## 4. Bir örnek: switch

Ders 15.22'nin `kontrol.c` testindeki `gun_sayisi`:

```c
int gun_sayisi(int ay) {
    switch (ay) {
    case 2: return 28;
    case 4: case 6: case 9: case 11: return 30;
    default: return 31;
    }
}
```

```text
$ ./minic -cfg -f=gun_sayisi testler/kontrol.c
fonk gun_sayisi(ay)
B0:
    ay = param 0
    t1 = esit.i32 ay, 2
    dal t1, B6, B1
B1:                                ; onculler: B0
    t2 = esit.i32 ay, 4
    dal t2, B7, B2
B2:                                ; onculler: B1
    t3 = esit.i32 ay, 6
    dal t3, B7, B3
B3:                                ; onculler: B2
    t4 = esit.i32 ay, 9
    dal t4, B7, B4
B4:                                ; onculler: B3
    t5 = esit.i32 ay, 11
    dal t5, B7, B5
B5:                                ; onculler: B4
    atla B8
B6:                                ; onculler: B0
    don 28
B7:                                ; onculler: B1 B2 B3 B4
    don 30
B8:                                ; onculler: B5
    don 31
B9:
    don 0
(1 ulasilamaz blok silindi)
```

Karşılaştırma zinciri `B0`'dan `B4`'e beş bloğa bölündü. `case 4: case 6: case 9: case 11:` dört ardışık etiket ama tek lider (aralarında komut yok): hepsi `B7`'nin başında. `B7`'nin dört öncülü var. `B5` yalnızca bir `atla` içeren **boş bir blok**: zincirin sonundaki "hiçbiri tutmadıysa `default`'a git". Ders 16.13'teki CFG sadeleştirmesi bu tür blokları silecek.

## 5. Ters sonsıra

Birçok analiz blokları belli bir sırada dolaşırsa çok daha hızlı biter. İleri yönlü analizler için en iyi sıra **ters sonsıra** (reverse postorder, RPO): derinlik öncelikli aramada bir bloğu, bütün ardılları bitince "bitmiş" say; bitiş sırasının tersi RPO. Geri kenarlar dışında, RPO'da her blok öncüllerinden sonra gelir.

```cpp
/* ---- ters sonsira (reverse postorder): ileri analizlerin dogal ziyaret sirasi ---- */
std::vector<Blok *> ters_sonsira(Fonksiyon &f) {
    std::vector<Blok *> sonsira;
    std::set<Blok *> gorulen;
    std::function<void(Blok *)> dolas = [&](Blok *b) {
        gorulen.insert(b);
        for (Blok *s : b->son) if (!gorulen.count(s)) dolas(s);
        sonsira.push_back(b);
    };
    dolas(f.giris());
    std::vector<Blok *> r(sonsira.rbegin(), sonsira.rend());
    for (auto &b : f.bloklar) b->sira = -1;
    for (size_t j = 0; j < r.size(); j++) r[j]->sira = (int)j;
    return r;
}
```

`Blok::sira` alanı bu sıradaki indisi tutuyor; Ders 16.4'ten itibaren analizler bloklara ait bilgileri bu indisle dizilerde saklıyor.

## 6. Graphviz ile çizim

`-dot`, CFG'yi Graphviz'in `dot` diline çeviriyor: her blok bir kutu, her kenar bir ok; `dal`'ın doğru kenarı düz ("1"), yanlış kenarı kesikli ("0").

```cpp
/* ---- Graphviz ---- */
void dot_yaz(const Fonksiyon &f, FILE *out) {
    fprintf(out, "digraph \"%s\" {\n  node [shape=box fontname=\"Menlo\" fontsize=10];\n  edge [fontname=\"Menlo\" fontsize=9];\n", f.s->ad);
    for (auto &b : f.bloklar) {
        fprintf(out, "  B%d [label=\"B%d:\\l", b->no, b->no);
        for (auto &k : b->k) {
            std::string s = komut_yaz(f, k);
            for (char c : s) { if (c == '"' || c == '\\') fputc('\\', out); fputc(c, out); }
            fprintf(out, "\\l");
        }
        fprintf(out, "\"];\n");
    }
    for (auto &b : f.bloklar) {
        const Komut &s = b->k.back();
        if (s.op == Op::dal) {
            fprintf(out, "  B%d -> B%d [label=\" 1\"];\n", b->no, s.b[0]->no);
            fprintf(out, "  B%d -> B%d [label=\" 0\" style=dashed];\n", b->no, s.b[1]->no);
        } else if (s.op == Op::atla) fprintf(out, "  B%d -> B%d;\n", b->no, s.b[0]->no);
    }
    fprintf(out, "}\n");
}
```

```text
$ ./minic -dot -f=toplam ornekler/f16/toplam.c
digraph "toplam" {
  node [shape=box fontname="Menlo" fontsize=10];
  edge [fontname="Menlo" fontsize=9];
  B0 [label="B0:\ln = param 0\ls = 0\li = 1\latla B1\l"];
  B1 [label="B1:\lt1 = ke.i32 i, n\ldal t1, B2, B3\l"];
  B2 [label="B2:\ls = topla.i32 s, i\li = topla.i32 i, 1\latla B1\l"];
  B3 [label="B3:\ldon s\l"];
  B0 -> B1;
  B1 -> B2 [label=" 1"];
  B1 -> B3 [label=" 0" style=dashed];
  B2 -> B1;
}
$ ./minic -dot -f=toplam ornekler/f16/toplam.c | dot -Tsvg -o toplam-cfg.svg
```

![toplam fonksiyonunun kontrol akış grafı: B0'dan B1'e, B1'den doğruysa B2'ye yanlışsa B3'e, B2'den geri B1'e](../../../assets/faz-16/toplam-cfg.svg)

Ders 16.2'deki `ornek` fonksiyonunun grafı daha zengin: iki kısa devre ve bir `?:` üç ayrı "elmas" oluşturuyor.

![ornek fonksiyonunun kontrol akış grafı: B0'daki a > 0 testi, B1'deki b < 10 testi, B3 ve B4'teki || için iki test, B5 ve B6'da u'nun 1 ve 0 değerleri, B8 ve B9'da ?: dalları, B10'da struct alanları ve kare çağrısı](../../../assets/faz-16/indirge-cfg.svg)

## 7. Akış diyagramlarıyla karşılaştırma

Ders 1.2'de akış diyagramlarıyla algoritma çizmiştik: dikdörtgen kutular işlem, elmaslar karar, oklar akış. CFG aynı fikrin derleyicideki hali, iki farkla:

- **Kutular birleşik.** Akış diyagramında her işlem kendi kutusundaydı. CFG'de art arda gelen, arada dallanma olmayan işlemlerin hepsi tek bir blokta. `toplam`'ın döngü gövdesi tek bir kutu: `B2`.
- **Kararlar bloğun sonunda.** Akış diyagramındaki elmas, CFG'de bir bloğun son komutu olan `dal`. Bir elmasın içindeki koşul (`i <= n`) bloğun içinde hesaplanıyor (`t1 = ke.i32 i, n`), elmas yalnızca sonucuna bakıyor.

Ders 1.3'teki iz sürme tablosunun satırları da CFG'de bir yol: girişten başlayıp her `dal`'da bir kenarı seçerek ilerleyen bir blok dizisi. Bu fazdaki analizlerin ortak sorusu bu yollarla ilgili: "bu noktaya **bir** yoldan gelinirse..." (canlılık, erişen tanımlar) ya da "**her** yoldan gelinirse..." (kullanılabilir ifadeler, baskınlık).

---

## Alıştırmalar

**1** – Ders 16.2'nin `ornek` fonksiyonu için liderleri `-cfg-iz` çalıştırmadan, `-ir` çıktısından bul. Kaç blok olur? Sonra `-cfg-iz` ile karşılaştır.

**2** – Bir temel bloğun tanımında "en uzun" dememizin sebebi ne? İki ardışık blok her zaman birleştirilebilir mi?

**3** – `while (1) { if (x) break; x++; }` için CFG'yi çiz. Hangi bloğun hiç `dal`'ı yok? Döngünün çıkışı nerede?

**4** – Ters sonsırada her bloğun öncüllerinden sonra geldiğini söyledik, "geri kenarlar dışında". `toplam`'ın RPO'sunu yaz ve hangi kenarın kuralı bozduğunu göster.

<details>
<summary>Cevaplar</summary>

**1** – Liderler: ilk komut (`a = param 0`), `L2`'nin hedefi (`t4 = kucuk.i32 b, 10`), `L0` (`k = topla.i32 k, 1`), `L1` (`t7 = kucuk.i32 a, b`), `L6` (`t8 = yukle.i32 [p]`), `L3` (`t6 = 1`), `L4` (`t6 = 0`), `L5` (`u = t6`), `L7` (`t10 = a`), `L8` (`t10 = b`), `L9` (`m = t10`) ve sondaki `don 0`. On iki blok; sonuncusu ulaşılamaz ve siliniyor, grafikteki on bir blok kalıyor.

**2** – "En uzun" olmasaydı her komut kendi başına bir blok olabilirdi; tanım işe yaramazdı. İki ardışık blok ancak ilkinin tek ardılı ikincisiyse ve ikincinin tek öncülü ilkiyse birleştirilebilir; Ders 16.13'teki CFG sadeleştirmesi tam bunu yapıyor.

**3** – Döngü başı `while (1)` için hiç karşılaştırma üretmiyor (`dal` sabit koşulla `atla` oluyor). Bloklar: döngü başı (yalnızca `atla`), `if (x)`'in `dal`'ı, `break`'in `atla`'sı döngü sonrasına, `x++` ve geri `atla`. Döngünün tek çıkışı `break`'in bloğundan; döngü başında çıkış yok.

**4** – RPO: B0, B1, B2, B3 (ya da B0, B1, B3, B2, derinlik öncelikli aramanın hangi ardılı önce izlediğine göre). B2 → B1 kenarında kaynak B2, hedef B1'den sonra geliyor: bu döngünün geri kenarı.

</details>

---

## Kaynaklar

- Aho, Lam, Sethi, Ullman, *Compilers*, 2. baskı, Bölüm 8.4 ("Basic Blocks and Flow Graphs").
- Cooper ve Torczon, *Engineering a Compiler*, 3. baskı, Bölüm 5.3.
- Frances E. Allen, "Control Flow Analysis", *SIGPLAN Notices* 5(7), 1970.
- Graphviz belgeleri: `graphviz.org/doc/info/lang.html`.

**Sıradaki ders:** Veri akışı analizi çerçevesi. Kafes, aktarım fonksiyonu, buluşma işleci; ileri ve geri analizler; iş listesiyle sabit noktaya kadar çözme.
