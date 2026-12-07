---
title: "18.2 İç ve dış DSL"
description: "Bir DSL'i konak dilin içine gömmek ya da kendi sözdizimiyle yazmak: C makrolarıyla bir durum makinesi DSL'i ve ön işlemcinin açtığı kod; C++ akıcı arayüzüyle çalışma zamanında kurulan model; kendi sözdizimi olan dış DSL ve derleyicisi; aynı yazım hatasının üç biçimdeki hata mesajı; dil sınırları, analiz, araç maliyeti ve esneklik karşılaştırması."
---

Bir DSL'i iki yoldan kurabiliriz. **İç DSL** (internal ya da embedded DSL) var olan bir dilin içinde yaşıyor: konak dilin sözdizimini, derleyicisini ve araçlarını ödünç alıp, kütüphane fonksiyonları, makrolar ya da şablonlarla bir alanın kelime dağarcığını kuruyor. **Dış DSL** (external DSL) kendi sözdizimine sahip; onu okuyan bir ayrıştırıcı, denetleyen bir denetleyici ve ondan kod üreten bir üretici yazmak gerekiyor. Bu ders aynı modeli, bir turnikenin durum makinesini, üç biçimde yazıp karşılaştırıyor.

---

## 1. C makrolarıyla iç DSL

Ön işlemci, metni metne çeviren bir araç (Ders 18.21'de ayrıntılı). Birkaç makroyla, okunuşu bir durum tablosuna benzeyen ama derleyiciye bir `switch` olarak giden bir dil kurulabiliyor:

```c
/* ic_makro.c: C makrolariyla bir ic DSL: turnike makinesi (Ders 18.2) */
#include <stdio.h>

/* ---- DSL: birkac makro, C'nin switch'ine acilir ---- */
#define DURUMLAR(...)   enum { __VA_ARGS__ }
#define OLAYLAR(...)    enum { __VA_ARGS__ }
#define MAKINE(ad)      static int ad(int *durum, int olay) { switch (*durum) {
#define DURUM(d)        case d: switch (olay) {
#define GECIS(o, h)     case o: *durum = h; return 1;
#define DURUM_SONU      default: return 0; }
#define MAKINE_SONU     } return 0; }

/* ---- DSL ile yazilmis model ---- */
DURUMLAR(Kilitli, Acik);
OLAYLAR(jeton, gec);
MAKINE(turnike)
    DURUM(Kilitli)
        GECIS(jeton, Acik)
        GECIS(gec, Kilitli)
    DURUM_SONU
    DURUM(Acik)
        GECIS(gec, Kilitli)
        GECIS(jeton, Acik)
    DURUM_SONU
MAKINE_SONU

int main(void) {
    static const char *ad[] = {"Kilitli", "Acik"};
    int d = Kilitli, olaylar[] = {gec, jeton, jeton, gec};
    for (int i = 0; i < 4; i++) { turnike(&d, olaylar[i]); printf("%s ", ad[d]); }
    printf("\n");
    return 0;
}
```

```text
$ ./ic_makro
Kilitli Acik Acik Kilitli 
```

`MAKINE(turnike)` bir fonksiyon başlığına ve bir `switch`'in açılışına, `DURUM(Kilitli)` bir `case`'e, `GECIS(jeton, Acik)` iç `switch`'te bir `case`'e ve atamaya açılıyor. Ön işlemciden geçmiş hali:

```text
$ clang -E -P ic_makro.c | grep -A3 "static int turnike"
static int turnike(int *durum, int olay) { switch (*durum) {
    case Kilitli: switch (olay) {
        case jeton: *durum = Acik; return 1;
        case gec: *durum = Kilitli; return 1;
```

Maliyeti sıfır: hiçbir yeni araç yok, üretilen kod elle yazılan `switch`'in aynısı. Ama bedeli dilin sınırlarında:

- **Hatalar konak dilin diliyle geliyor.** Bir durumun adı yanlış yazılınca:

```text
$ clang -c ic_makro_hata.c
ic_makro_hata.c:18:22: error: use of undeclared identifier 'Acikk'; did you mean 'Acik'?
   18 |         GECIS(jeton, Acikk)
      |                      ^~~~~
      |                      Acik
ic_makro_hata.c:9:42: note: expanded from macro 'GECIS'
    9 | #define GECIS(o, h)     case o: *durum = h; return 1;
      |                                          ^
ic_makro_hata.c:14:19: note: 'Acik' declared here
   14 | DURUMLAR(Kilitli, Acik);
      |                   ^
1 error generated.
```

  Clang'ın mesajı burada iyi (yazım düzeltme önerisi bile var), ama "note: expanded from macro 'GECIS'" satırları kullanıcıya DSL'in iç yapısını gösteriyor. Daha karmaşık makrolarda bu mesajlar onlarca satırlık açılım zincirlerine dönüşüyor.

- **Analiz yapılamıyor.** Makro sistemi metni kopyalıyor, modeli bilmiyor. "Bu duruma ulaşılabiliyor mu?", "bu olay hiç işleniyor mu?" sorularını soracak bir yer yok. Bir şey tesadüfen yakalanıyor: aynı durumda aynı olaya iki geçiş yazılırsa iki `case` aynı değeri alıyor ve C derleyicisi bunu reddediyor:

```text
$ clang -c ic_makro_golge.c
ic_makro_golge.c:23:15: error: duplicate case value 'gec'
1 error generated.
```

  Ama bu bir şans; koşullu geçişler (aynı olaya birden çok, koşula göre seçilen geçiş) bu DSL'de yazılamıyor bile.

- **Tek bir çıktı var.** Makrolar C kodu üretiyor; aynı tanımdan bir belge ya da bir diyagram üretemiyorlar (X-makroları bunu kısmen aşıyor; Ders 18.21).

## 2. C++ akıcı arayüzüyle iç DSL

C++'ta (Faz 13) bir başka yaygın kalıp **akıcı arayüz** (fluent interface; Fowler ve Evans, 2005): her metot nesnenin kendisini döndürüyor, çağrılar zincirleniyor ve zincir bir cümle gibi okunuyor:

```cpp
// ic_akici.cpp: C++'ta "akici arayuz" (fluent interface) ile bir ic DSL (Ders 18.2).
// Model bir veri yapisi olarak calisma zamaninda kurulur; denetim de calisma zamaninda.
#include <cstdio>
#include <map>
#include <stdexcept>
#include <string>
#include <vector>

class Makine {
    struct Gecis { std::string olay, hedef; };
    std::map<std::string, std::vector<Gecis>> durumlar;
    std::string son, simdiki;
public:
    Makine &durum(const std::string &d) { durumlar[d]; son = d; if (simdiki.empty()) simdiki = d; return *this; }
    Makine &gecis(const std::string &olay, const std::string &hedef) { durumlar[son].push_back({olay, hedef}); return *this; }
    void denetle() const {                       // dis DSL'in derleme zamaninda yaptigini burada calisirken
        for (auto &[d, g] : durumlar)
            for (auto &x : g)
                if (!durumlar.count(x.hedef)) throw std::runtime_error(d + ": '" + x.olay + " -> " + x.hedef + "' hedefi yok");
    }
    const std::string &olay(const std::string &o) {
        for (auto &x : durumlar.at(simdiki)) if (x.olay == o) { simdiki = x.hedef; break; }
        return simdiki;
    }
};

int main(int argc, char **) {
    Makine m;
    m.durum("Kilitli").gecis("jeton", argc > 1 ? "Acikk" : "Acik").gecis("gec", "Kilitli")
     .durum("Acik").gecis("gec", "Kilitli").gecis("jeton", "Acik");
    try {
        m.denetle();
        for (const char *o : {"gec", "jeton", "jeton", "gec"}) std::printf("%s ", m.olay(o).c_str());
        std::printf("\n");
    } catch (const std::exception &e) {
        std::printf("calisma zamani hatasi: %s\n", e.what());
        return 1;
    }
}
```

```text
$ ./ic_akici
Kilitli Acik Acik Kilitli 
$ ./ic_akici yazim_hatasi
calisma zamani hatasi: Kilitli: 'jeton -> Acikk' hedefi yok
```

Bu kez model bir **veri yapısı**: durumlar ve geçişler bir `std::map`'te. Bu iki şeyi mümkün kılıyor: model çalışma zamanında denetlenebilir (`denetle`) ve programın kendisi onu dolaşabilir (belge ya da diyagram üretmek, bir test senaryosu çıkarmak). Bedeli ise denetimin **çalışma zamanına** kayması: yazım hatası program derlenirken değil, çalışırken bulunuyor; durum ve olay adları dizgiler olduğu için derleyici hiçbir şeyi denetleyemiyor ve her geçiş bir `map` aramasıyla yapılıyor. Bu yaklaşımın ileri bir hali, Boost.MSM gibi kütüphanelerin şablonlarla modeli **derleme zamanında** kurması: tipler durumları temsil ediyor ve hatalar derleme hatası oluyor; ama Ders 17.13'te gördüğümüz şablon hata mesajlarının bedeliyle.

## 3. Dış DSL

Aynı model, kendi sözdizimiyle:

```text
makine Turnike {
    olay jeton, gec;
    baslangic durum Kilitli {
        jeton -> Acikk;
        gec -> Kilitli;
    }
    durum Acik {
        gec -> Kilitli;
        jeton -> Acik;
    }
}
```

Bu dosya bu fazın aracı `prot`'un dili. Yazım hatası kasıtlı olarak bırakıldı:

```text
$ prot denetle hata.prot
hata.prot:4:18: hata: 'Acikk' adinda bir durum yok (gecis 'jeton -> Acikk')
    4 |         jeton -> Acikk;
      |                  ^~~~~
      = sunu mu demek istediniz: 'Acik'?
hata.prot:7:11: uyari: 'Acik' durumuna baslangictan ulasilamiyor
    7 |     durum Acik {
      |           ^~~~
1 hata
```

Hata mesajı tamamen DSL'in kavramlarıyla konuşuyor: "durum", "geçiş", DSL dosyasının satırı ve sütunu, ve kullanıcının yazdığı metin. Ulaşılamayan durum uyarısı makro DSL'de verilemeyecek bir analizin sonucu (aracın denetleyicisi, başlangıç durumundan bir genişlik öncelikli arama yapıyor; Ders 18.4).

Bedeli ise apaçık: bir sözcük çözümleyici, bir ayrıştırıcı, bir denetleyici, bir üretici; ve kullanıcının derleme sürecine yeni bir adım (`prot c ... && cc ...`). Bu fazdaki `prot` aracı yaklaşık 1700 satır C.

## 4. Karşılaştırma

| | C makroları | C++ akıcı arayüz | Dış DSL (`prot`) |
| --- | --- | --- | --- |
| Yeni araç gerekir mi | hayır | hayır | evet: ayrıştırıcı, üretici, derleme adımı |
| Sözdizimi | konak dilin sınırları içinde | konak dilin sınırları içinde | serbest |
| Hata mesajları | konak derleyicininki, makro açılımlarıyla | çalışma zamanında, kendi yazdığımız | DSL'in kavramlarıyla, derleme zamanında |
| Model üzerinde analiz | yok | çalışma zamanında | derleme zamanında |
| Birden çok çıktı | yok | çalışma zamanında | kod, test, belge, diyagram |
| Konak dilin olanakları | hepsi (dikkatli olunmazsa DSL'e sızar) | hepsi | yalnızca DSL'in verdikleri |
| Çalışma zamanı maliyeti | yok | var (`map` aramaları) | yok (üretilen kod) |
| IDE desteği | var (C'nin) | var (C++'ın) | sıfırdan yazılmalı |

İç DSL'ler hızlı başlamanın ve konak dilin bütün araçlarını kullanmanın yolu; dış DSL'ler dilin sınırlarını kontrol etmenin ve modeli analiz etmenin yolu. Gerçek sistemlerde ikisi sık sık birlikte görülüyor: Protocol Buffers bir dış DSL'den C++ kodu üretiyor, üretilen kod ise bir iç DSL gibi kullanılan bir API sunuyor. Ders 18.20'de C++'ın iç DSL araçlarına (ifade şablonları, `constexpr`) geri döneceğiz; bu fazın geri kalanı ise dış DSL'lerin nasıl yazıldığı üzerine.

Dış DSL'in bir avantajı tabloda tek satıra sığmıyor: **dilin bilerek dar olması**. Makro DSL'de bir geçiş eyleminin içine istenen C kodu yazılabilir; bir dosya silmek, bir global değişkeni değiştirmek, sonsuz bir döngü. Dış DSL'de eylemler yalnızca dilin izin verdiği atamalar ve `yaz` komutları; bu yüzden aracın denetleyicisi her geçişin sonlandığını, yalnızca makinenin kendi değişkenlerini değiştirdiğini ve hiçbir tanımsız davranışa yol açmadığını (Ders 18.5) garanti edebiliyor.

---

## Alıştırmalar

**1** – `ic_makro.c`'ye koşullu geçiş eklemek için `GECIS_EGER(olay, kosul, hedef)` makrosunu yaz. Aynı olaya ikinci bir koşullu geçiş eklemek neden mümkün olmuyor? Makroları nasıl değiştirirsen olur?

**2** – `ic_akici.cpp`'ye, hiçbir geçişin hedefi olmayan (başlangıç hariç) durumları bulan bir denetim ekle. Bu denetim makro DSL'de yapılabilir mi?

**3** – Python'da bir iç DSL ile C'de bir iç DSL arasında hangi farklar olur? (İpucu: çalışma zamanında kod ile veri arasındaki sınır.)

**4** – Bir ekip, durum makinelerini bir Excel tablosunda tanımlayıp bir betikle C kodu üretiyor. Bu bir iç DSL mi, dış DSL mi? Avantajları ve tuzakları neler?

<details>
<summary>Cevaplar</summary>

**1** – `#define GECIS_EGER(o, k, h) case o: if (k) { *durum = h; return 1; } break;`. İkinci bir `case o:` aynı `switch`'te yinelenen bir etiket olur. Çözüm, her olayın bütün geçişlerini tek bir `case`'te toplamak: `OLAY(o)` makrosu `case o:` açsın, `GECIS(k, h)` yalnızca `if (k) {...}` olsun, `OLAY_SONU` `break;` yazsın. Dil, makroların kısıtlarına göre şekillenmiş olur.

**2** – `denetle()`'de bütün geçişlerin hedeflerini bir kümeye topla, ilk durum dışında kümede olmayanları raporla. Makro DSL'de yapılamaz: makrolar modeli bir veri yapısı olarak tutmuyor; derleme zamanında ancak C'nin kendi denetimleri (tanımsız ad, yinelenen `case`) çalışıyor.

**3** – Python'da model çalışma zamanında kurulan nesneler olur ve programın kendisi onları dolaşıp kod bile üretebilir (iç ve dış arasındaki sınır bulanıklaşır); ama hiçbir şey derlemede denetlenmez. C'de iç DSL derleme zamanında çözülür (makrolar), hızlıdır, ama model programın içinden görülemez.

**4** – Bir dış DSL: kendi "sözdizimi" (tablo sütunları) ve kendi üreticisi var. Avantajı alan uzmanlarının alışkın olduğu bir araç; tuzakları sürüm denetiminde fark görmenin zorluğu (ikili dosya), sözdizimi hatalarını hücre düzeyinde bildirmenin zorluğu ve tablo biçiminin dilin büyümesine (koşullar, eylemler) izin vermemesi.

</details>

---

## Kaynaklar

- Martin Fowler, *Domain-Specific Languages*, Addison-Wesley, 2010, Bölüm 2–4 (iç ve dış DSL'ler) ve 35 (akıcı arayüzler).
- Paul Hudak, "Building Domain-Specific Embedded Languages", *ACM Computing Surveys* 28(4es), 1996.
- Markus Voelter ve diğerleri, *DSL Engineering*, 2013, Bölüm 4.
- Boost.MSM (Meta State Machine) belgeleri.
- Google, "Protocol Buffers Language Guide" (çevrimiçi).

**Sıradaki ders:** Alan analizi. Bir alanın kavramlarını, sabitlerini ve değişkenliklerini çıkarmak; Protokol DSL'inin özellik modeli ve geçerli yapılandırmaların sayılması.
