---
title: "16.14 Global değer numaralandırma (GVN)"
description: "Ders 16.10'daki yerel değer numaralandırmayı bütün fonksiyona yaymak: SSA sayesinde 'bu yazmaç hâlâ aynı değeri tutuyor mu' sorusunun kalkması ve tablonun baskınlık ağacında kapsamlı bir yığın olarak taşınması (Briggs, Cooper ve Simpson); anlamsız ve fazlalık φ'ler; enbuyuk_fark'ta dokuz gereksiz hesabın silinmesi ve kullanılabilir ifadelerin adlara takılan sonucuyla karşılaştırma; yüklemelerin neden numaralanmadığı; bir yolda hesaplanmış ifadeler ve kısmi fazlalık eliminasyonunun (PRE) sezgisi."
---

Ders 16.6'da kullanılabilir ifadeler `enbuyuk_fark`'ta dört gereksiz hesap bulmuştu ama `&a[i]`'nin dört kopyasını farklı ifadeler sanmıştı: adlara bakıyordu. Ders 16.10'daki LVN değerlere bakıyordu ama yalnızca bir bloğun içinde. Bu derste ikisinin iyi yanlarını birleştiriyoruz: değerlere bakan ve bütün fonksiyonu gören **global değer numaralandırma** (GVN). SSA burada işi çok kolaylaştırıyor.

---

## 1. SSA'da değer numaralandırma

LVN'nin en ince kısmı, bir değer numarasını tutan yazmacın sonradan yeniden tanımlanıp tanımlanmadığını izlemekti (`tutan`). SSA'da bu soru yok: her yazmaç tek bir kez tanımlanıyor, değeri hiç değişmiyor. Bu yüzden bir yazmacın kendisi değer numarası olabilir: aynı değeri hesaplayan ikinci komut, ilkinin yazmacıyla değiştirilir.

Bütün fonksiyona yaymanın tek koşulu, değiştirdiğimiz yazmacın tanımının kullanımlara **baskın** olması (Ders 16.7). B2'de hesaplanan `i * 4`, B2'nin baskın olduğu B3, B4 ve B5'te kullanılabilir; ama B3'te hesaplanan bir şey B4'te kullanılamaz (B4'e B3'ten geçmeden gelinebilir). Briggs, Cooper ve Simpson'un (1997) **baskınlık ağacında değer numaralandırma** (dominator-based value numbering, DVNT) yöntemi bunu doğrudan uyguluyor: tabloyu baskınlık ağacında derinlik öncelikli dolaşırken bir **kapsam yığını** gibi kullan. Bir bloğa girince eklediğin girdileri bloktan çıkarken sil. Böylece bir blokta yalnızca ona baskın blokların hesapladıkları görünüyor; Ders 15.13'teki iç içe kapsamlı sembol tablosunun aynısı.

```cpp
/* gvn.cpp: baskinlik agacina dayali deger numaralandirma (Briggs, Cooper ve Simpson 1997; Ders 16.14).
   LVN'nin tablosu bir blokla sinirliydi; burada tablo baskinlik agacinda iner: bir blok, kendisine
   baskin olan her blogun hesapladiklarini gorur. SSA sayesinde bir yazmacin degeri hic degismez,
   bu yuzden "hala ayni degeri tutuyor mu" sorusu kalkar. */
#include <cstdio>
#include <functional>
#include <map>
#include <tuple>
#include "dominator.h"
#include "gecis.h"
#include "opt.h"

int gvn(Fonksiyon &f) {
    if (!f.ssa) { fprintf(stderr, "gvn: once SSA gerekli\n"); return 0; }
    Baskinlik d = baskinlik(f);
    using Anahtar = std::tuple<int, int, int64_t, int64_t, int64_t, int64_t>;   /* op, tip, sabit mi, isl1, isl2, k */
    std::map<Anahtar, Isl> tablo;
    std::map<std::string, Isl> phi_tablo;           /* "blok: islenen@oncul, ..." -> phi */
    std::vector<Isl> temsil(f.yz.size());
    for (size_t r = 0; r < temsil.size(); r++) temsil[r] = Isl::Y((int)r);
    auto T = [&](Isl i) { return i.sabit() ? i : temsil[i.r]; };
    auto anahtar = [](const Komut &k, Isl a, Isl b) {
        auto kod = [](Isl i) { return std::make_pair<int64_t, int64_t>(i.sabit() ? 1 : 0, i.sabit() ? i.s : i.r); };
        auto [s1, v1] = kod(a);
        auto [s2, v2] = kod(b);
        if ((k.op == Op::topla || k.op == Op::carp || k.op == Op::ve || k.op == Op::veya || k.op == Op::xveya ||
             k.op == Op::esit || k.op == Op::esitd) && std::make_pair(s1, v1) > std::make_pair(s2, v2)) {
            std::swap(s1, s2); std::swap(v1, v2);
        }
        return Anahtar{(int)k.op, (int)k.tip, s1 * 2 + s2, v1, v2, k.k};
    };
    int n = 0;
    auto degistir = [&](Blok *b, Komut &k, Isl v, const char *neden) {
        if (gecis_izi) fprintf(stderr, "  B%-3d %-34s -> %-8s (%s)\n", b->no, komut_yaz(f, k).c_str(), isl_yaz(f, v).c_str(), neden);
        temsil[k.h] = v;
        k.op = Op::kopya; k.a = {v}; k.b.clear();
        n++;
    };
    std::function<void(Blok *)> dolas = [&](Blok *b) {
        std::vector<Anahtar> eklenen;
        std::vector<std::string> eklenen_phi;
        for (auto &k : b->k) {
            if (k.op == Op::phi) {
                bool hepsi_ayni = true;
                for (auto &i : k.a) hepsi_ayni &= T(i) == T(k.a[0]) || (!T(i).sabit() && T(i).r == k.h);
                if (hepsi_ayni && !(!T(k.a[0]).sabit() && T(k.a[0]).r == k.h)) { degistir(b, k, T(k.a[0]), "anlamsiz phi"); continue; }
                /* ayni bloktaki ayni islenenli phi: anahtar blok no + islenenler */
                std::string s = std::to_string(b->no) + ":";
                for (size_t j = 0; j < k.a.size(); j++) s += isl_yaz(f, T(k.a[j])) + "@" + std::to_string(k.b[j]->no) + ",";
                auto it = phi_tablo.find(s);
                if (it != phi_tablo.end()) { degistir(b, k, it->second, "ayni phi"); continue; }
                phi_tablo[s] = Isl::Y(k.h); eklenen_phi.push_back(s);
                continue;
            }
            for (auto &i : k.a) i = T(i);
            if (k.h < 0) continue;
            if (k.op == Op::kopya) { temsil[k.h] = k.a[0]; continue; }
            if (!katlanabilir_mi(k.op) && k.op != Op::global && k.op != Op::cerceve) continue;
            if (katlanabilir_mi(k.op)) {
                int64_t x[2]; bool hepsi = true; int64_t r;
                for (size_t j = 0; j < k.a.size(); j++) { hepsi &= k.a[j].sabit(); x[j] = k.a[j].s; }
                if (hepsi && katla(k, x, r)) { degistir(b, k, Isl::S(r), "sabit"); continue; }
            }
            Anahtar a = anahtar(k, k.a.size() > 0 ? k.a[0] : Isl::S(0), k.a.size() > 1 ? k.a[1] : Isl::S(0));
            auto it = tablo.find(a);
            if (it != tablo.end()) { degistir(b, k, it->second, "baskin blokta hesaplanmis"); continue; }
            tablo[a] = Isl::Y(k.h); eklenen.push_back(a);
        }
        for (Blok *s : b->son)                       /* ardillarin phi'lerinde bu bloktan gelen islenen */
            for (auto &k : s->k) {
                if (k.op != Op::phi) break;
                for (size_t j = 0; j < k.b.size(); j++) if (k.b[j] == b) k.a[j] = T(k.a[j]);
            }
        for (Blok *c : d.cocuklari(b)) dolas(c);
        for (auto &a : eklenen) tablo.erase(a);      /* kapsami kapat */
        for (auto &a : eklenen_phi) phi_tablo.erase(a);
    };
    dolas(f.giris());
    /* geriye kalan butun kullanimlar temsilcilere */
    for (auto &b : f.bloklar) for (auto &k : b->k) for (auto &i : k.a) i = T(i);
    phileri_basa_al(f);
    return n;
}
```

Komut komut:

- İşlenenler önce **temsilcilerine** çevriliyor (`T`): daha önce bir başka yazmaçla eşlenmiş bir yazmaç yerine o yazmaç. Böylece `t10 = carp i, 4` → `t6` bulunduğunda, ardından gelen `topla a, t10` işlenen olarak `t6`'yı görüyor ve `topla a, t6` olarak tanınıyor. Kullanılabilir ifadelerin takıldığı yer tam burasıydı.
- Hepsi sabit işlenenler katlanıyor (Ders 16.10'un `katla`'sı).
- Değişmeli işlemlerde işlenenler sıralanıyor; `cerceve` ve `global` için sabit alan da anahtara giriyor.
- **φ'ler.** Bütün işlenenleri aynı değer olan bir φ **anlamsızdır**: o değerle değiştirilir. Aynı bloktaki, aynı öncüllerden aynı değerleri alan iki φ **fazlalıktır**: ikincisi birincisiyle değiştirilir. Geri kenarlardan gelen işlenenler henüz işlenmemiş olabilir; o zaman φ olduğu gibi kalıyor (bu basit yöntem döngülerde bazı eşitlikleri kaçırıyor; Alıştırma 4).
- Bir bloğu bitirince CFG'deki ardıllarının φ'lerinde, bu bloktan gelen işlenenler de temsilcilerine çevriliyor.

## 2. enbuyuk_fark

```text
$ ./minic -iz -p=ssa,kopya,gvn -f=enbuyuk_fark ornekler/f16/enbuyuk.c
  B0   t3 = topla.ptr a.1, 0              -> t1       (baskin blokta hesaplanmis)
  B4   t13 = carp.i64 i.2, 4              -> t6       (baskin blokta hesaplanmis)
  B4   t14 = topla.ptr a.1, t6            -> t7       (baskin blokta hesaplanmis)
  B5   t17 = carp.i64 i.2, 4              -> t6       (baskin blokta hesaplanmis)
  B5   t18 = topla.ptr a.1, t6            -> t7       (baskin blokta hesaplanmis)
  B3   t10 = carp.i64 i.2, 4              -> t6       (baskin blokta hesaplanmis)
  B3   t11 = topla.ptr a.1, t6            -> t7       (baskin blokta hesaplanmis)
  B0   t2 = cerceve 0                     -> t1       (baskin blokta hesaplanmis)
  B0   t9 = cerceve 0                     -> t1       (baskin blokta hesaplanmis)
[gvn: 9 degisiklik]
```

(Son iki satır `main`'den: `a` dizisinin adresi üç kez `cerceve 0` ile hesaplanıyordu.) `enbuyuk_fark`'ta yedi fazlalık: B0'daki `a[0]` adresi, B3, B4 ve B5'teki `i * 4` ve `&a[i]`. Kullanılabilir ifadeler (Ders 16.6) `i * 4`'leri bulmuştu ama `&a[i]`'leri bulamamıştı; GVN ikisini de tek geçişte buluyor, çünkü `t10` → `t6` eşlemesi `topla a, t10`'u `topla a, t6`'ya çeviriyor. Kopya yayma ve ölü kod silmeden sonra:

```text
$ ./minic -p=ssa,kopya,gvn,kopya,dce -f=enbuyuk_fark ornekler/f16/enbuyuk.c
fonk enbuyuk_fark(a, n)
B0:
    a.1 = param 0
    n.1 = param 1
    t1 = topla.ptr a.1, 0
    enk.1 = yukle.i32 [t1]
    enb.1 = yukle.i32 [t1]
    atla B1
B1:                                ; onculler: B0 B6
    i.2 = phi [1, B0], [i.3, B6]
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
    enk.3 = yukle.i32 [t7]
    atla B6
B4:                                ; onculler: B2
    t15 = yukle.i32 [t7]
    t16 = buyuk.i32 t15, enb.2
    dal t16, B5, B6
B5:                                ; onculler: B4
    enb.3 = yukle.i32 [t7]
    atla B6
B6:                                ; onculler: B3 B4 B5
    enb.4 = phi [enb.2, B3], [enb.2, B4], [enb.3, B5]
    enk.4 = phi [enk.3, B3], [enk.2, B4], [enk.2, B5]
    i.3 = topla.i32 i.2, 1
    atla B1
B7:                                ; onculler: B1
    t22 = cikar.i32 enb.2, enk.2
    don t22
```

Döngü gövdesinde `&a[i]` artık bir kez hesaplanıyor (`t7`). Ama `yukle [t7]` dört kez duruyor: B2, B3, B4 ve B5'te. Hepsi aynı değeri okuyor; araya hiçbir yazma girmiyor. GVN'miz yüklemeleri numaralamıyor: iki yükleme arasında **herhangi bir yolda** bir saklama ya da çağrı olup olmadığını bilmek gerekiyor ve bu bir veri akışı sorusu. LVN bunu bir bloğun içinde bellek sürümüyle yapıyordu. Bütün fonksiyon için LLVM **MemorySSA** kullanıyor: belleği de bir SSA değeri gibi sürümlendiren ve her yüklemeye "en son hangi bellek tanımını görüyor" sorusunun cevabını veren ek bir yapı. B3'teki `enk.3 = yukle [t7]`, B2'deki `t8` ile aynı sürümü görür ve `t8` ile değiştirilebilir.

## 3. Kısmi fazlalık

GVN, baskın bir yerde hesaplanmış bir değeri buluyor. Ama bir ifade bir birleşme noktasına bazı yollardan hesaplanmış, bazılarından hesaplanmamış gelebilir:

```c
#include <stdio.h>
int kismi(int a, int b, int c) {
    int x = 0;
    if (c) x = a * b;
    int y = a * b;
    return x + y;
}
int main(void) { printf("%d %d\n", kismi(3, 4, 1), kismi(3, 4, 0)); return 0; }
```

```text
$ ./minic -p=ssa,kopya,gvn,kopya,dce -f=kismi ornekler/f16/pre.c
fonk kismi(a, b, c)
B0:
    a.1 = param 0
    b.1 = param 1
    c.1 = param 2
    dal c.1, B1, B2
B1:                                ; onculler: B0
    x.2 = carp.i32 a.1, b.1
    atla B2
B2:                                ; onculler: B0 B1
    x.3 = phi [0, B0], [x.2, B1]
    y.1 = carp.i32 a.1, b.1
    t3 = topla.i32 x.3, y.1
    don t3
```

`y.1 = carp a, b` B2'de. `c` doğruysa aynı çarpma B1'de zaten yapılmıştı; `c` yanlışsa yapılmamıştı. B1, B2'ye baskın değil: GVN bir şey yapamıyor. İfade **kısmen fazla** (partially redundant): bir yolda fazla, ötekinde değil. Ders 16.6'daki kullanılabilir ifadeler ∩ kullanıyordu ve bu yüzden onu bulamıyordu; ∪ ile tanımlasaydık "bir yolda kullanılabilir" olurdu ama silemezdik.

**Kısmi fazlalık eliminasyonu** (partial redundancy elimination, PRE) çözümü: ifadeyi hesaplanmadığı yollara **ekle**, böylece her yolda hesaplanmış olsun; sonra birleşme noktasındaki hesabı bir φ ile değiştir. Elle:

```c
int kismi(int a, int b, int c) {
    int x = 0, t;
    if (c) { t = a * b; x = t; }
    else t = a * b;              /* eklenen hesap */
    int y = t;                   /* artık her yolda hesaplanmış: phi(t, t) */
    return x + y;
}
```

`c` doğruyken çarpma sayısı 2'den 1'e indi, yanlışken 1'de kaldı: hiçbir yol kötüleşmedi. PRE'nin ana fikri bu: **hiçbir yolu uzatmadan** fazlalığı silmek. Bu bir dengeleme: eklemeyi nereye yaptığımız önemli. Ekleme çok erken yapılırsa (fonksiyonun başına) hesap, sonucunu hiç kullanmayan yollarda da yapılır ve değeri yazmaçta gereğinden uzun tutulur.

Morel ve Renvoise'nin (1979) ilk PRE algoritması dört veri akışı problemini birlikte çözüyordu. Knoop, Rüthing ve Steffen'in (1992) **tembel kod hareketi** (lazy code motion) ise problemi dört ayrı, Ders 16.4 biçiminde bit kümesi analizine böldü: "ne kadar erken hesaplanabilir" (anticipability, geri yönlü), "ne kadar erken kullanılabilir" (availability, ileri yönlü), sonra hesap hem güvenli hem de mümkün olduğunca **geç** bir yere konuyor: yazmaç baskısı en az. GCC'nin `-ftree-pre`'si ve LLVM'in `GVN` geçişinin PRE kısmı bu fikrin SSA'daki sürümleri.

PRE'nin özel bir durumu bir sonraki iki derste: bir döngüde her turda aynı değeri hesaplayan bir ifade, döngü başında "bir yolda" (önceki turdan) kullanılabilir, girişte değil. Onu döngünün önüne taşımak (Ders 16.16'daki LICM) tam olarak bir kısmi fazlalık eliminasyonu.

## 4. Sınama

```text
$ EK_KIPLER="ssa,gvn,dce,cikis ssa,kopya,gvn,kopya,dce,cikis,birlestir" ./test.sh
8 test gecti, 0 test kaldi
$ python3 fuzz.py 100 dalli "-calistir -p=ssa,kopya,gvn,kopya,dce,cikis"
100 rastgele program, 0 fark
```

---

## Alıştırmalar

**1** – `if (c) x = a + b; else x = b + a;` için GVN ne yapar? φ'yi kim siler?

**2** – GVN'nin tablosunu baskınlık ağacında değil de ters sonsırada bütün fonksiyon boyunca tutsaydık (hiç silmeden) ne bozulurdu? `enbuyuk_fark`'tan bir örnek ver.

**3** – `kismi`'de PRE'yi uygularken eklenen hesabı `if`'ten **önce** koysaydık sonuç doğru olur muydu? Neden kötü bir seçim olabilirdi?

**4** – `i.2 = phi [0, B0], [i.3, B1]` ve `j.2 = phi [0, B0], [j.3, B1]`, gövdede `i.3 = i.2 + 1`, `j.3 = j.2 + 1`. `i` ile `j` hep eşit; bizim GVN'miz bunu bulur mu? Neden?

<details>
<summary>Cevaplar</summary>

**1** – İki kol farklı bloklar ve birbirine baskın değil; GVN ikisini ayrı hesap olarak bırakır. Birleşmede `x = phi [t1, B1], [t2, B2]`; `t1` ve `t2` farklı yazmaçlar ama aynı değer numarasına sahip olsalar da (değişmeli işlemde sıralama sayesinde aynı anahtar) farklı bloklarda oldukları için bizim GVN'miz onları eşlemiyor. Bu bir "kod kaldırma" (hoisting) fırsatı: ifadeyi iki koldan `if`'in önüne taşıyıp φ'yi anlamsız hale getirmek. LLVM bunu `GVNHoist` ve `SimplifyCFG`'nin ortak kodu birleştirmesiyle yapıyor.

**2** – B3'te hesaplanan bir değer B4'te kullanılabilir sanılırdı, oysa B4'e B3'ten geçmeden gelinir. `enbuyuk_fark`'ta B3'teki `enk.3 = yukle [t7]` bir yükleme olduğu için tabloya girmiyor, ama B3'te bir `topla` olsaydı ve B4'te aynı `topla` tekrar edilseydi, B4'teki hesap B3'ün yazmacıyla değiştirilir ve B4 yolundan gelindiğinde tanımsız bir yazmaç okunurdu. Doğrulayıcının "tanım kullanıma baskın değil" hatası tam bunu yakalardı.

**3** – Doğru olurdu (çarpma tuzaksız ve her iki yolda da sonuç gerekiyor). Ama ifade artık iki koldan da önce hesaplanıyor; `c` doğruyken B1'deki hesap da fazla olur ve onu da silmek gerekir. Daha kötüsü, `if`'ten önce ile kullanım arasında değer yazmaçta tutulmak zorunda: yazmaç baskısı artar. Tembel kod hareketi bu yüzden "en geç güvenli nokta"yı seçer.

**4** – Bulmaz. `i.2`'yi işlerken geri kenardan gelen `i.3` henüz işlenmemiş; φ'nin işlenenleri `[0, i.3]` ve `j.2` için `[0, j.3]`: farklı yazmaçlar, farklı anahtar. Bunu bulmak için iyimser bir yaklaşım gerekir: önce `i.2` ile `j.2`'yi eşit varsay, gövdeyi işle, `i.3` ile `j.3`'ün de eşit çıktığını gör ve varsayımı doğrula (Alpern, Wegman ve Zadeck 1988; Ders 16.12'deki SCCP'nin iyimserliğiyle aynı fikir). LLVM'in `NewGVN` geçişi bu iyimser yöntemi kullanıyor.

</details>

---

## Kaynaklar

- Preston Briggs, Keith Cooper ve L. Taylor Simpson, "Value Numbering", *Software Practice and Experience* 27(6), 1997.
- Bowen Alpern, Mark Wegman ve F. Kenneth Zadeck, "Detecting Equality of Variables in Programs", POPL 1988.
- Etienne Morel ve Claude Renvoise, "Global Optimization by Suppression of Partial Redundancies", *Communications of the ACM* 22(2), 1979.
- Jens Knoop, Oliver Rüthing ve Bernhard Steffen, "Lazy Code Motion", PLDI 1992.
- Cooper ve Torczon, *Engineering a Compiler*, 3. baskı, Bölüm 8.5 ve 10.3.
- LLVM belgeleri, `MemorySSA`: `llvm.org/docs/MemorySSA.html`.

**Sıradaki ders:** Döngü analizi. Geri kenarlar, doğal döngüler, döngü iç içeliği ve ön başlık bloğu.
