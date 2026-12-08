---
title: "18.22 Faz projesi"
description: "Durum makinesi ve ikili biçim DSL'i: bir sunucunun oturum protokolünü tek bir dosyada tanımlayıp ondan C kodu (mesaj kodlayıcı ve çözücüleri, oturum makinesi), test kodu (gidiş-dönüş ve referans yorumlayıcıya karşı fark testi), Markdown belge ve Graphviz diyagramı üretmek; iki yarıyı birleştiren bir sunucu benzetimi; make ile üretim zinciri; aracın test kümesi; prot'un tam kaynağı."
---

Bu fazın bütün dersleri tek bir aracın parçalarını kurdu: Ders 18.3'te alanı analiz ettik, 18.4'te sözdizimini, 18.5'te anlamı tanımladık, 18.6'da yorumlayıcıdan üreticiye geçtik, 18.9–18.10'da adları ve hata ayıklamayı ele aldık, 18.11'de durum makinesini iki biçimde, 18.13'te ikili mesajları ürettik, 18.19'da hepsini sınadık. Proje bunları bir araya getiriyor: **tek bir tanım**, dört farklı çıktı. Bir protokolün mesajlarını, davranışını, testlerini ve belgesini ayrı ayrı yazan bir ekipte bu dört şey zamanla birbirinden ayrılır: belge eski bir mesaj biçimini anlatır, testler yeni eklenen bir durumu sınamaz. Tek bir tanımdan üretildiklerinde ayrılamazlar.

---

## 1. Tanım

Bir sunucunun oturum protokolü: istemci önce tanışıyor (`Merhaba`, sürüm denetimiyle), sonra kimliğini doğruluyor (`Giris`, en fazla üç deneme), sonra sıra numaralı veri paketleri yolluyor (`Veri`), sonunda bağlantıyı kapatıyor:

```text
# oturum.prot: bir sunucunun oturum protokolu. Ayni tanimdan: mesaj kodlayici/cozucu,
# oturum durum makinesi, testler ve belge uretilir (Ders 18.22).
sira buyuk;

mesaj Merhaba = 1 {
    u32 sihir = 0x50524F54;      # "PROT"
    u8  surum;
    u16 istemci;
}
mesaj Giris = 2 {
    u16 kullanici;
    u32 parola;                  # parolanin ozeti
}
mesaj Veri = 3 {
    u16 sira_no;
    u8  uzunluk;
    u8  icerik[uzunluk <= 64];
}
mesaj Kapat = 4 {
    u8 neden;
}

makine Oturum {
    olay Merhaba, Giris, Veri, Kapat, zaman_asimi;
    degisken deneme = 0, beklenen = 0, alinan = 0;

    baslangic durum Bekliyor {
        Merhaba [surum == 1] -> Tanisildi;
        Merhaba -> Kapali { yaz "desteklenmeyen surum", surum; }
        zaman_asimi -> Kapali;
    }
    durum Tanisildi {
        Giris [parola == 1234 && deneme < 3] -> Acik { yaz "hos geldin", kullanici; }
        Giris [deneme < 2] -> Tanisildi { deneme = deneme + 1; }
        Giris -> Kapali { yaz "cok fazla deneme"; }
        zaman_asimi -> Kapali;
    }
    durum Acik {
        Veri [sira_no == beklenen] -> Acik { beklenen = beklenen + 1; alinan = alinan + uzunluk; }
        Veri -> Kapali { yaz "sira hatasi (beklenen, gelen):", beklenen, sira_no; }
        Kapat -> Kapali;
        zaman_asimi -> Kapali;
    }
    son durum Kapali {
        giris { yaz "oturum kapandi"; }
    }
}
```

Mesaj olayları (`olay Merhaba, Giris, ...`) bir mesajla aynı adı taşıyınca parametreleri o mesajın alanlarından geliyor: `Giris` geçişinin koşulu `parola`'yı, eylemi `kullanici`'yı doğrudan kullanıyor. `zaman_asimi` ise bir mesaj değil, sunucunun kendi zamanlayıcısından gelen sıradan bir olay.

```text
$ prot denetle oturum.prot
oturum.prot: 4 mesaj, 1 makine (4 durum, 5 olay, 11 gecis), 0 uyari
```

Referans yorumlayıcıyla (Ders 18.5) bir senaryo:

```text
$ prot calistir oturum.prot "Merhaba 1347571540 1 7; Giris 5 999; Giris 5 1234; Veri 0 10; Veri 1 20; Veri 5 3" -iz
baslangic: Bekliyor
  Bekliyor --Merhaba(1347571540, 1, 7)--> Tanisildi
  Tanisildi --Giris(5, 999)--> Tanisildi
  Tanisildi --Giris(5, 1234)--> Acik
hos geldin 5
  Acik --Veri(0, 10)--> Acik
  Acik --Veri(1, 20)--> Acik
  Acik --Veri(5, 3)--> Kapali
sira hatasi (beklenen, gelen): 2 5
oturum kapandi
son: Kapali  [deneme=1, beklenen=2, alinan=30]  (6 olay, 6 gecis)
```

## 2. Üretim zinciri

```make
# Makefile: prot ile uretim ve derleme. oturum.prot degisince uretilen dosyalar ve testler yeniden kurulur.
PROT = ../prot
CC = cc
CFLAGS = -std=c11 -O2 -Wall -Wextra

all: sunucu oturum_test oturum.md oturum.svg

oturum.c oturum.h: oturum.prot $(PROT)
	$(PROT) c oturum.prot oturum
oturum_test.c: oturum.prot $(PROT)
	$(PROT) test oturum.prot oturum
oturum.md: oturum.prot $(PROT)
	$(PROT) belge oturum.prot > oturum.md
oturum.svg: oturum.prot $(PROT)
	$(PROT) dot oturum.prot | dot -Tsvg -o oturum.svg

sunucu: sunucu.c oturum.c oturum.h
	$(CC) $(CFLAGS) -o sunucu sunucu.c oturum.c
oturum_test: oturum_test.c oturum.c oturum.h
	$(CC) $(CFLAGS) '-DPROT_YAZDIR(...)=0' -o oturum_test oturum_test.c oturum.c

test: oturum_test
	./oturum_test

temizle:
	rm -f oturum.c oturum.h oturum_test.c oturum.md oturum.svg sunucu oturum_test
```

Her çıktı `oturum.prot`'a (ve aracın kendisine) bağlı; tanım değişince make yalnızca etkilenen çıktıları yeniden kuruyor (Ders 18.1). `prot`'un kendisi de bir bağımlılık: araç değişince bütün üretilen dosyalar yenileniyor.

```text
$ make temizle && make
../prot c oturum.prot oturum
cc -std=c11 -O2 -Wall -Wextra -o sunucu sunucu.c oturum.c
../prot test oturum.prot oturum
Oturum: senaryolar 11/11 gecisi kapsiyor
cc -std=c11 -O2 -Wall -Wextra '-DPROT_YAZDIR(...)=0' -o oturum_test oturum_test.c oturum.c
../prot belge oturum.prot > oturum.md
../prot dot oturum.prot | dot -Tsvg -o oturum.svg
```

## 3. Çıktı 1: C kodu

Başlık dosyası iki yarıyı birlikte sunuyor: mesaj yapıları ve kodlayıcı/çözücüleri (Ders 18.13), makinenin tipleri ve adım fonksiyonu (Ders 18.11), ve ikisini birleştiren `Oturum_mesaj`:

```c
/* ---- makine Oturum ---- */
typedef enum {
    Oturum_D_Bekliyor,
    Oturum_D_Tanisildi,
    Oturum_D_Acik,
    Oturum_D_Kapali,
    Oturum_DURUM_SAYISI
} Oturum_Durum;
typedef enum {
    Oturum_O_Merhaba,
    Oturum_O_Giris,
    Oturum_O_Veri,
    Oturum_O_Kapat,
    Oturum_O_zaman_asimi,
    Oturum_OLAY_SAYISI
} Oturum_Olay;
typedef struct {
    Oturum_Durum durum;
    int64_t v_deneme;
    int64_t v_beklenen;
    int64_t v_alinan;
} Oturum;
extern const char *const Oturum_durum_adlari[];
extern const char *const Oturum_olay_adlari[];
void Oturum_baslat(Oturum *m);
/* p: olayin parametreleri (yoksa NULL); donus: 1 gecis yapildi, 0 olay yok sayildi */
int Oturum_adim(Oturum *m, Oturum_Olay o, const int64_t *p);
int Oturum_mesaj(Oturum *m, const Paket *pk);   /* mesaj olaylarini makineye ver */

#endif
```

```c
int Oturum_mesaj(Oturum *m, const Paket *pk) {
    int64_t p[16];
    switch (pk->kod) {
    case Merhaba_KOD:
        p[0] = (int64_t)pk->u.Merhaba.sihir;
        p[1] = (int64_t)pk->u.Merhaba.surum;
        p[2] = (int64_t)pk->u.Merhaba.istemci;
        return Oturum_adim(m, Oturum_O_Merhaba, p);
    case Giris_KOD:
        p[0] = (int64_t)pk->u.Giris.kullanici;
        p[1] = (int64_t)pk->u.Giris.parola;
        return Oturum_adim(m, Oturum_O_Giris, p);
    case Veri_KOD:
        p[0] = (int64_t)pk->u.Veri.sira_no;
        p[1] = (int64_t)pk->u.Veri.uzunluk;
        return Oturum_adim(m, Oturum_O_Veri, p);
    case Kapat_KOD:
        p[0] = (int64_t)pk->u.Kapat.neden;
        return Oturum_adim(m, Oturum_O_Kapat, p);
    default: return 0;
    }
}
```

`Oturum_mesaj`, çözülmüş bir paketin türüne bakıp alanlarını olay parametrelerine kopyalıyor ve makineyi bir adım ilerletiyor. Kullanıcının kodu yalnızca bayt akışından paketleri ayırmak ve onları makineye vermekle uğraşıyor:

```c
/* sunucu.c: uretilen mesaj kodlayicilari ve oturum makinesiyle kucuk bir sunucu benzetimi (Ders 18.22).
   Istemci tarafi mesajlari Xxx_yaz ile bir bayt akisina yazar; sunucu tarafi akisi paket_coz ile
   parcalara ayirip her paketi Oturum_mesaj ile makineye verir. */
#include <stdio.h>
#include <string.h>
#include "oturum.h"

static size_t akis_n;
static uint8_t akis[1024];
#define GONDER(tip, ...) do { tip m_ = __VA_ARGS__; int n_ = tip##_yaz(&m_, akis + akis_n, sizeof akis - akis_n); \
                              if (n_ > 0) akis_n += (size_t)n_; } while (0)

int main(void) {
    /* istemci: bir oturum */
    GONDER(Merhaba, {.surum = 1, .istemci = 42});
    GONDER(Giris, {.kullanici = 7, .parola = 1111});
    GONDER(Giris, {.kullanici = 7, .parola = 1234});
    GONDER(Veri, {.sira_no = 0, .uzunluk = 5, .icerik = "merha"});
    GONDER(Veri, {.sira_no = 1, .uzunluk = 3, .icerik = "ba!"});
    GONDER(Kapat, {.neden = 0});
    printf("akis: %zu bayt:", akis_n);
    for (size_t i = 0; i < akis_n; i++) printf(" %02x", akis[i]);
    printf("\n");

    /* sunucu: akisi paketlere ayir, makineye ver */
    Oturum o;
    Oturum_baslat(&o);
    size_t i = 0;
    while (i < akis_n) {
        Paket pk;
        int n = paket_coz(akis + i, akis_n - i, &pk);
        if (n < 0) { printf("bozuk paket (%d), %zu. baytta\n", n, i); break; }
        const char *once = Oturum_durum_adlari[o.durum];
        int gecti = Oturum_mesaj(&o, &pk);
        printf("  [%2zu..%2zu] kod %u: %s -> %s%s\n", i, i + (size_t)n - 1, pk.kod, once,
               Oturum_durum_adlari[o.durum], gecti ? "" : " (yok sayildi)");
        i += (size_t)n;
    }
    printf("son durum %s, deneme %lld, alinan %lld bayt\n", Oturum_durum_adlari[o.durum],
           (long long)o.v_deneme, (long long)o.v_alinan);
    return 0;
}
```

```text
$ ./sunucu
akis: 40 bayt: 01 50 52 4f 54 01 00 2a 02 00 07 00 00 04 57 02 00 07 00 00 04 d2 03 00 00 05 6d 65 72 68 61 03 00 01 03 62 61 21 04 00
  [ 0.. 7] kod 1: Bekliyor -> Tanisildi
  [ 8..14] kod 2: Tanisildi -> Tanisildi
hos geldin 7
  [15..21] kod 2: Tanisildi -> Acik
  [22..30] kod 3: Acik -> Acik
  [31..37] kod 3: Acik -> Acik
oturum kapandi
  [38..39] kod 4: Acik -> Kapali
son durum Kapali, deneme 1, alinan 8 bayt
```

40 baytlık akış: `01 50 52 4f 54 01 00 2a` bir `Merhaba` (sihirli sayı "PROT" büyük uçlu, sürüm 1, istemci 42), `02 00 07 00 00 04 57` yanlış parolalı bir `Giris` (1111 = 0x457), sonra doğru parola (1234 = 0x4D2), iki `Veri` ve bir `Kapat`. Sunucu her paketi çözüp makineye verdi; `hos geldin` ve `oturum kapandi` satırları geçiş ve giriş eylemlerinin `yaz`'ları (Ders 18.5'teki eylem sırasıyla). İki yarı birbirinden habersiz yazılmadı: makinenin gördüğü `parola` ile çözücünün okuduğu `parola` aynı tanımdan geliyor.

## 4. Çıktı 2: testler

```text
$ make test
./oturum_test
Merhaba      1000 gidis-donus: tamam
Giris        1000 gidis-donus: tamam
Veri         1000 gidis-donus: tamam
Kapat        1000 gidis-donus: tamam
Oturum       20 senaryo x 50 olay, referans yorumlayiciyla: ayni
tum testler gecti
```

Mesajlar için gidiş-dönüş, kısa girdi ve bozuk sabit testleri; makine için referans yorumlayıcıya karşı 20 senaryo × 50 olay, kapsam yönlendirmeli (11 geçişin hepsi). Test kodu da tanımdan üretildiği için protokole yeni bir mesaj ya da geçiş eklenince testler kendiliğinden genişliyor (Ders 18.19).

## 5. Çıktı 3: belge

`prot belge`'nin ürettiği Markdown, bu dersin içinde olduğu gibi:

```markdown
# oturum.prot

Bu belge `oturum.prot` tanimindan `prot belge` ile uretildi.

## Mesajlar

Tel bicimi: once 1 baytlik mesaj kodu, sonra alanlar bosluksuz art arda; cok baytli sayilar buyuk uclu (ag sirasi).

### Merhaba (kod 1)

| Konum | Alan | Tip | Bayt | Not |
| --- | --- | --- | --- | --- |
| 0 | (kod) | u8 | 1 | `1` |
| 1 | `sihir` | u32 | 4 | her zaman `1347571540` (0x50524F54) |
| 5 | `surum` | u8 | 1 |  |
| 6 | `istemci` | u16 | 2 |  |

Toplam 8 bayt.

### Giris (kod 2)

| Konum | Alan | Tip | Bayt | Not |
| --- | --- | --- | --- | --- |
| 0 | (kod) | u8 | 1 | `2` |
| 1 | `kullanici` | u16 | 2 |  |
| 3 | `parola` | u32 | 4 |  |

Toplam 7 bayt.

### Veri (kod 3)

| Konum | Alan | Tip | Bayt | Not |
| --- | --- | --- | --- | --- |
| 0 | (kod) | u8 | 1 | `3` |
| 1 | `sira_no` | u16 | 2 |  |
| 3 | `uzunluk` | u8 | 1 |  |
| 4 | `icerik` | u8[] | 1 x `uzunluk` (en cok 64) | eleman sayisi `uzunluk` alaninda, en cok 64 |

Toplam 4 ile 68 bayt arasi.

### Kapat (kod 4)

| Konum | Alan | Tip | Bayt | Not |
| --- | --- | --- | --- | --- |
| 0 | (kod) | u8 | 1 | `4` |
| 1 | `neden` | u8 | 1 |  |

Toplam 2 bayt.

## Makine Oturum

4 durum, 5 olay. Baslangic durumu `Bekliyor`. Degiskenler: `deneme` (ilk 0), `beklenen` (ilk 0), `alinan` (ilk 0).

| Durum | Olay | Kosul | Hedef | Eylemler |
| --- | --- | --- | --- | --- |
| Bekliyor | `Merhaba(sihir, surum, istemci)` | `surum == 1` | Tanisildi |  |
|  | `Merhaba(sihir, surum, istemci)` |  | Kapali | yaz "desteklenmeyen surum", surum |
|  | `zaman_asimi` |  | Kapali |  |
| Tanisildi | `Giris(kullanici, parola)` | `parola == 1234 && deneme < 3` | Acik | yaz "hos geldin", kullanici |
|  | `Giris(kullanici, parola)` | `deneme < 2` | Tanisildi | deneme = deneme + 1 |
|  | `Giris(kullanici, parola)` |  | Kapali | yaz "cok fazla deneme" |
|  | `zaman_asimi` |  | Kapali |  |
| Acik | `Veri(sira_no, uzunluk)` | `sira_no == beklenen` | Acik | beklenen = beklenen + 1; alinan = alinan + uzunluk |
|  | `Veri(sira_no, uzunluk)` |  | Kapali | yaz "sira hatasi (beklenen, gelen):", beklenen, sira_no |
|  | `Kapat(neden)` |  | Kapali |  |
|  | `zaman_asimi` |  | Kapali |  |
| Kapali | | | | (son durum) |

Tabloda olmayan (durum, olay) ciftlerinde olay yok sayilir.
```

Tel biçimi tablosundaki konumlar ve toplam boyutlar, Ders 18.13'teki kodlayıcının kullandığı kurallarla aynı hesaplamadan geliyor; geçiş tablosundaki koşullar ve eylemler, DSL'deki ifadelerin geri yazılmış hali (Ders 18.4'teki `ifade_dsl`). Bir protokol belgesindeki en yaygın hata türü (belgedeki alan sırası ya da boyutu koddakiyle uyuşmuyor) bu yolla imkânsız.

## 6. Çıktı 4: diyagram

`prot dot` Graphviz dilinde (bir başka DSL) bir çizim üretiyor; `dot -Tsvg` onu bir resme çeviriyor:

```text
$ prot dot oturum.prot
digraph Oturum {
  rankdir=LR;
  node [shape=box, style=rounded, fontname="Helvetica"];
  edge [fontname="Helvetica", fontsize=10];
  bas [shape=point];
  bas -> Bekliyor;
  Kapali [peripheries=2];
  Bekliyor -> Tanisildi [label="Merhaba [surum == 1]"];
  Bekliyor -> Kapali [label="Merhaba"];
  Bekliyor -> Kapali [label="zaman_asimi"];
  Tanisildi -> Acik [label="Giris [parola == 1234 && deneme < 3]"];
  Tanisildi -> Tanisildi [label="Giris [deneme < 2]"];
  Tanisildi -> Kapali [label="Giris"];
  Tanisildi -> Kapali [label="zaman_asimi"];
  Acik -> Acik [label="Veri [sira_no == beklenen]"];
  Acik -> Kapali [label="Veri"];
  Acik -> Kapali [label="Kapat"];
  Acik -> Kapali [label="zaman_asimi"];
}
```

![Oturum makinesinin prot dot ve Graphviz ile üretilen durum diyagramı](../../../assets/faz-18/oturum.svg)

Çift çerçeve bitiş durumu (`son durum Kapali`), noktadan çıkan ok başlangıç durumu. Diyagram ile kod arasında bir çevirmen yok: ikisi de aynı ağaçtan.

## 7. Aracın test kümesi

Bu fazda `prot` için kurulan sınamaların özeti:

```text
$ ./altin.sh
10 altin dosya ayni, 0 farkli
$ ./mutasyon.sh | tail -1
8 mutant: kapsam yonlendirmeli testler 7 tanesini, rastgele testler 1 tanesini oldurdu
```

Ders 18.19'daki bulanıklaştırma (2 milyon rastgele paket, ASan ve UBSan ile, sıfır hata), Ders 18.6 ve 18.11'deki hız ölçümleri ve Ders 18.9'daki hijyen örnekleri de aynı ağacın üzerinde çalışıyor.

## 8. Yapı ve kapsam

| Dosya | Satır | İçerik | Ders |
| --- | --- | --- | --- |
| `prot.h` | 122 | AST ve arayüzler | 18.4 |
| `sozcuk.c` | 98 | sözcükler, tanılar, düzenleme uzaklığı | 18.4 |
| `ayristir.c` | 310 | ayrıştırıcı, hata kurtarma, sınırlar | 18.4, 18.11 |
| `denetle.c` | 199 | ad çözümü, tipler, model uyarıları, ad doğrulama | 18.4, 18.9 |
| `yorumla.c` | 117 | referans yorumlayıcı | 18.5 |
| `uret_c.c` | 478 | C üretimi: switch, tablo, mesajlar, `#line` | 18.6–18.13 |
| `uret_test.c` | 156 | test üretimi, kapsam yönlendirme | 18.19 |
| `uret_belge.c` | 139 | Markdown ve Graphviz | 18.22 |
| `main.c` | 101 | sürücü | |

Bilinçli olarak dışarıda bırakılanlar (Ders 18.3'teki kapsam): hiyerarşik ve eşzamanlı durumlar, zamanlayıcılar, bit alanları ve sağlama toplamları, dosya düzeyinde ad öneki (iki protokolün aynı programda kullanılması; Ders 18.9'un alıştırması), dizgilerde kaçış dizileri. Her biri bu yapının üzerine eklenebilir: ayrıştırıcıya bir kural, denetleyiciye birkaç denetim, anlama bir kural, üreticiye ve yorumlayıcıya birer kol ve test üreticisine bir senaryo türü. Bir DSL'in büyümesi her zaman bu beş yerin birlikte büyümesi demek.

## 9. Faz 18'in özeti

| Ders | Soru | Bu fazdaki cevap |
| --- | --- | --- |
| 18.1–18.3 | Ne zaman ve neyi DSL yapmalı? | tekrarlanan, yapısı sabit, birden çok çıktısı olan problemler; özellik modeli |
| 18.4–18.5 | Dil nasıl görünmeli ve ne demek? | alanın sözlüğü, iyi hata mesajları; yazılı kurallar ve referans yorumlayıcı |
| 18.6 | Neden üretmeli? | yorumlayıcının işini bir kez yapmak: 3–6 kat hız |
| 18.7–18.10 | Kod nasıl üretilmeli? | şablonlar, AST ve güzel yazıcı, hijyen, `#line` |
| 18.11–18.16 | Altı vaka | durum makinesi, regex, ikili biçim, lexer, parser, hesaplama çekirdeği |
| 18.17–18.18 | Tipler ve optimizasyon | alanın tipleri (birimler); C derleyicisinin bilmediğini optimize etmek |
| 18.19 | Nasıl sınanmalı? | altın dosyalar, fark testi, kapsam, mutasyon, sanitizer'lar |
| 18.20–18.21 | Konak dilin araçları | ifade şablonları, `constexpr`, X-makrolar |

Faz 19'da üreticilerin kararlarını matematik veriyor: Z3 ile doğrulanmış bit hileleri, cebirsel dönüşümlerle türetilen FFT çekirdekleri, Halide tarzı çizelgeler. Faz 20'de ise üreticinin kendisi üretiliyor: bu fazın her üreticisinin bir yorumlayıcının özelleştirilmiş hali olduğu fikri (Ders 18.6, Futamura) bir araca dönüşüyor.

---

## Alıştırmalar

**1** – Protokole bir `Ping = 5 { u32 zaman; }` mesajı ve `Acik` durumunda `Ping -> Acik { yaz "ping", zaman; }` geçişi ekle. Hangi dosyaları elle değiştirmen gerekiyor? `make` hangi adımları yeniden çalıştırıyor?

**2** – `sunucu.c`'de akışın ortasındaki bir paket bozuksa (ör. bir `Veri`'nin uzunluk alanı 200) ne olur? Sunucunun akışın geri kalanını işleyebilmesi için tel biçimine ne eklenmeli?

**3** – Belge üreticisi geçişleri durum sırasıyla yazıyor. "Bu olay hangi durumlarda işleniyor?" sorusuna cevap veren, olaylara göre gruplanmış ikinci bir tablo eklemek için `uret_belge.c`'de ne yapılmalı?

**4** – Aynı tanımdan bir Python istemcisi (mesajları kodlayan) üretmek isteseydik aracın hangi parçaları değişmeden kullanılabilirdi, hangileri yeniden yazılmalıydı?

<details>
<summary>Cevaplar</summary>

**1** – Yalnızca `oturum.prot`. Olay listesine `Ping` eklenmeli (bir mesajla aynı ad olduğu için parametreleri `zaman` olur) ve `Acik`'e geçiş yazılmalı. `make` dört çıktıyı da (C, test, belge, diyagram) yeniden üretir ve `sunucu` ile `oturum_test`'i yeniden derler; testler yeni mesajın gidiş-dönüşünü ve yeni geçişi kendiliğinden kapsar.

**2** – `paket_coz` `PROT_UZUN` döndürür ve sunucu döngüden çıkar: akışta bir sonraki paketin nerede başladığı bilinmiyor, çünkü `Veri`'nin uzunluğu güvenilmez. Çözüm, her mesajın önüne mesajın **toplam uzunluğunu** koymak (çerçeveleme, framing; TCP üzerindeki çoğu protokolün yaptığı): bozuk bir mesaj atlanıp bir sonrakine geçilebilir. DSL'de bu bir dosya düzeyi seçeneği (`cerceve u16;`) olabilir.

**3** – Olayların üzerinde dönen ikinci bir döngü: her olay için bütün durumların geçişlerini tarayıp o olayı işleyenleri satır olarak yazmak. Model zaten bütün bilgiyi içeriyor; yeni bir görünüm yalnızca yeni bir dolaşma.

**4** – Sözcük çözümleyici, ayrıştırıcı, denetleyici ve referans yorumlayıcı değişmeden kalır: bunlar dilin kendisi. Yeni bir **arka uç** yazılır: Python'da `struct.pack('>IBH', ...)` ile kodlayan fonksiyonlar (bayt sırası `sira` bildiriminden). Test üreticisi de Python istemcisinin ürettiği baytları C çözücüsüne vererek iki dil arasında fark testi yapabilir. Bu, Ders 18.16'daki "donanım değişince yalnızca üretici değişir" fikrinin dil düzeyindeki hali.

</details>

---

## Kaynaklar

- Martin Fowler, *Domain-Specific Languages*, Addison-Wesley, 2010, Bölüm 3 ("Implementing DSLs") ve 7 ("Alternative Computational Models").
- Markus Voelter ve diğerleri, *DSL Engineering*, 2013, Bölüm 11 ("Building Interpreters") ve 12 ("Testing DSLs").
- Krzysztof Czarnecki ve Ulrich W. Eisenecker, *Generative Programming*, Addison-Wesley, 2000.
- Gerard J. Holzmann, *Design and Validation of Computer Protocols*, Prentice Hall, 1991 (protokollerin durum makineleri ve doğrulanması).
- Emden R. Gansner ve Stephen C. North, "An Open Graph Visualization System and its Applications to Software Engineering", *Software: Practice and Experience* 30(11), 2000 (Graphviz).

---

## Ek: prot'un tam kaynağı

Aşağıdaki dosyalar aracın tamamı; `make` ile derleniyor (`-std=c11 -Wall -Wextra` ile uyarısız). Örnek tanımlar dersler boyunca gösterildi.

<details>
<summary>prot.h</summary>

```c
/* prot.h: Protokol DSL'i (Faz 18). Bir dosyada iki tur bildirim var:
     mesaj Ad = kod { alanlar }        ikili bir mesaj bicimi (Ders 18.13)
     makine Ad { olaylar, degiskenler, durumlar }   bir durum makinesi (Ders 18.4-18.11)
   Arac ayni tanimdan referans yorumlayici, C kodu, test kodu ve belge uretir (Ders 18.22). */
#ifndef PROT_H
#define PROT_H
#include <stdint.h>
#include <stdio.h>

/* ---- kaynak konumu ---- */
typedef struct { int satir, sutun; } Konum;

/* ---- ifadeler ve eylemler (kosullar ve gecis eylemleri) ---- */
enum { OP_KE = 256, OP_BE, OP_ESIT, OP_FARK, OP_VE, OP_VEYA, OP_EKSI };   /* <= >= == != && || tekli - */
typedef enum { I_SAYI, I_MANTIK, I_AD, I_IKILI, I_TEKLI } ITur;
typedef enum { B_DEGISKEN, B_PARAMETRE } Bag;         /* bir ad neye bagli: makine degiskeni ya da olay parametresi */
typedef struct Ifade {
    ITur tur;
    int op;
    long long n;
    char *ad;
    Bag bag; int no;                                  /* ad cozulunce doldurulur */
    struct Ifade *a, *b;
    Konum k;
} Ifade;

typedef enum { E_ATAMA, E_YAZ } ETur;
typedef struct Eylem {
    ETur tur;
    char *hedef; int no;                              /* E_ATAMA: degisken */
    Ifade *e;
    char *metin;                                      /* E_YAZ: "metin" e1, e2, ... */
    Ifade *arg[8]; int narg;
    Konum k;
    struct Eylem *sonraki;
} Eylem;

/* ---- durum makinesi ---- */
typedef struct {
    char *olay_ad; int olay;
    Ifade *kosul;                                     /* NULL: her zaman */
    char *hedef_ad; int hedef;
    Eylem *eylem;
    Konum k, hk;                                      /* olayin ve hedefin konumu */
} Gecis;
typedef struct {
    char *ad; Konum k;
    int son;                                          /* bitis durumu */
    Eylem *giris, *cikis;
    Gecis g[64]; int ng;
} Durum;
typedef struct {
    char *ad; Konum k;
    char *param[16]; int nparam;
    int mesaj;                                        /* bu olay bir mesajsa onun numarasi, yoksa -1 */
} Olay;
typedef struct { char *ad; long long ilk; Konum k; } Degisken;
typedef struct {
    char *ad; Konum k;
    Olay olay[64]; int nolay;
    Degisken deg[32]; int ndeg;
    Durum durum[64]; int ndurum;
    int baslangic;
} Makine;

/* ---- ikili mesaj bicimi ---- */
typedef enum { A_U8, A_U16, A_U32, A_U64, A_I8, A_I16, A_I32, A_I64 } ATip;
typedef struct {
    char *ad; ATip tip; Konum k;
    int dizi;                                         /* 0: tek deger, >0: sabit uzunluk, -1: uzunlugu bir alanda */
    char *uzunluk_ad; int uzunluk_no; int en_cok;     /* -1 icin: uzunluk alani ve ust sinir */
    int sabit_var; long long sabit;                   /* "= deger": cozerken denetlenir */
} Alan;
typedef struct {
    char *ad; int kod; Konum k;
    Alan alan[32]; int nalan;
} Mesaj;

typedef struct {
    const char *ad, *metin;
    int buyuk_uclu;                                   /* 1: ag sirasi (big-endian) */
    Mesaj mesaj[32]; int nmesaj;
    Makine makine[8]; int nmakine;
} Dosya;

/* sozcuk.c: sozcukler ve tanilar */
typedef enum { S_SON, S_AD, S_SAYI, S_METIN, S_ISARET } SozTur;
typedef struct { SozTur tur; char *metin; long long n; int op; Konum k; } Sozcuk;
void kaynak_ayarla(const char *ad, const char *metin);
Sozcuk sozcuk_al(void);
void tani(Konum k, const char *tur, const char *bicim, ...);   /* "hata" ya da "uyari" */
extern int hata_sayisi, uyari_sayisi;
int benzerlik(const char *a, const char *b);         /* duzenleme uzakligi */

/* ayristir.c */
void ayristir(Dosya *d);

/* denetle.c */
int denetle(Dosya *d);                                 /* hata sayisi */
int alan_boyutu(ATip t);
const char *ctip(ATip t);

/* yorumla.c */
typedef struct { int durum; long long v[32]; } Yapilandirma;
void ilk_yapilandirma(const Makine *m, Yapilandirma *y);
int olay_isle(const Makine *m, Yapilandirma *y, int olay, const long long *p, FILE *iz);   /* 1: gecis yapildi */
long long ifade_degeri(const Ifade *e, const long long *v, const long long *p);
void calistir(const Dosya *d, const char *olaylar, int iz);
extern FILE *yaz_cikti;                                /* yaz eylemlerinin gittigi yer (NULL: sessiz) */
char *ifade_dsl(const Ifade *e);                       /* uret_belge.c: ifadeyi DSL sozdiziminde yaz */

/* uret_c.c */
typedef struct { int tablo, satir_yonergesi, naif, ham; } Secenek;   /* ham: tanimsiz davranisli C aritmetigi */
void c_uret(const Dosya *d, FILE *h, FILE *c, const char *taban, Secenek s);

/* uret_test.c, uret_belge.c */
extern int test_akilli;
void test_uret(const Dosya *d, FILE *o, const char *taban, int senaryo, int uzunluk);
void belge_uret(const Dosya *d, FILE *o);
void dot_uret(const Makine *m, FILE *o);

#endif
```

</details>

<details>
<summary>sozcuk.c</summary>

```c
/* sozcuk.c: Protokol DSL'inin sozcuk cozumleyicisi ve tani (hata mesaji) yazicisi (Ders 18.4). */
#include <ctype.h>
#include <stdarg.h>
#include <stdlib.h>
#include <string.h>
#include "prot.h"

static const char *dosya_adi, *kaynak, *p;
static int satir, sutun;
int hata_sayisi, uyari_sayisi;

void kaynak_ayarla(const char *ad, const char *metin) {
    dosya_adi = ad; kaynak = p = metin; satir = 1; sutun = 1;
}

/* ---- tani: dosya:satir:sutun, kaynak satiri ve isaret ---- */
void tani(Konum k, const char *tur, const char *bicim, ...) {
    va_list va;
    if (!strcmp(tur, "hata")) hata_sayisi++;
    else if (!strcmp(tur, "uyari")) uyari_sayisi++;
    if (!strcmp(tur, "not")) fprintf(stderr, "      = ");
    else fprintf(stderr, "%s:%d:%d: %s: ", dosya_adi, k.satir, k.sutun, tur);
    va_start(va, bicim);
    vfprintf(stderr, bicim, va);
    va_end(va);
    fputc('\n', stderr);
    if (!strcmp(tur, "not") || k.satir <= 0) return;
    const char *s = kaynak;                            /* hatali satiri bul */
    for (int i = 1; i < k.satir && *s; s++) if (*s == '\n') i++;
    const char *son = strchr(s, '\n');
    int uz = son ? (int)(son - s) : (int)strlen(s);
    fprintf(stderr, "%5d | %.*s\n      | ", k.satir, uz, s);
    for (int i = 1; i < k.sutun; i++) fputc(s[i - 1] == '\t' ? '\t' : ' ', stderr);
    fputc('^', stderr);
    const char *q = s + k.sutun - 1;                   /* bir ad ise altini ciz */
    if (q < s + uz && (isalnum((unsigned char)*q) || *q == '_'))
        for (q++; q < s + uz && (isalnum((unsigned char)*q) || *q == '_'); q++) fputc('~', stderr);
    fputc('\n', stderr);
}

/* ---- duzenleme uzakligi (Levenshtein): "sunu mu demek istediniz?" icin ---- */
int benzerlik(const char *a, const char *b) {
    int n = (int)strlen(a), m = (int)strlen(b), d[64][64];
    if (n > 63 || m > 63) return 99;
    for (int i = 0; i <= n; i++) d[i][0] = i;
    for (int j = 0; j <= m; j++) d[0][j] = j;
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++) {
            int x = d[i - 1][j] + 1, y = d[i][j - 1] + 1, z = d[i - 1][j - 1] + (tolower(a[i - 1]) != tolower(b[j - 1]));
            d[i][j] = x < y ? (x < z ? x : z) : (y < z ? y : z);
        }
    return d[n][m];
}

/* ---- sozcukler ---- */
static void ilerle(void) { if (*p == '\n') { satir++; sutun = 1; } else sutun++; p++; }

Sozcuk sozcuk_al(void) {
    Sozcuk s = {0};
    for (;;) {                                         /* bosluk ve # yorumlari */
        while (isspace((unsigned char)*p)) ilerle();
        if (*p == '#') { while (*p && *p != '\n') ilerle(); continue; }
        break;
    }
    s.k.satir = satir; s.k.sutun = sutun;
    if (!*p) { s.tur = S_SON; return s; }
    const char *bas = p;
    if (isalpha((unsigned char)*p) || *p == '_') {
        while (isalnum((unsigned char)*p) || *p == '_') ilerle();
        s.tur = S_AD; s.metin = strndup(bas, p - bas);
        return s;
    }
    if (isdigit((unsigned char)*p)) {
        char *son;
        s.n = strtoll(p, &son, 0);                     /* 0x.. de kabul */
        while (p < son) ilerle();
        s.tur = S_SAYI;
        return s;
    }
    if (*p == '"') {
        ilerle();
        bas = p;
        while (*p && *p != '"' && *p != '\n') ilerle();
        if (*p != '"') { tani(s.k, "hata", "kapanmamis metin"); s.tur = S_METIN; s.metin = strndup(bas, p - bas); return s; }
        s.tur = S_METIN; s.metin = strndup(bas, p - bas);
        ilerle();
        return s;
    }
    static const struct { const char *m; int op; } iki[] = {
        {"->", 'G'}, {"<=", OP_KE}, {">=", OP_BE}, {"==", OP_ESIT}, {"!=", OP_FARK}, {"&&", OP_VE}, {"||", OP_VEYA}};
    s.tur = S_ISARET;
    for (int i = 0; i < 7; i++)
        if (!strncmp(p, iki[i].m, 2)) { s.op = iki[i].op; ilerle(); ilerle(); return s; }
    s.op = (unsigned char)*p;
    if (!strchr("{}()[];,=+-*/%<>!.:", *p)) { tani(s.k, "hata", "beklenmeyen karakter '%c'", *p); }
    ilerle();
    return s;
}
```

</details>

<details>
<summary>ayristir.c</summary>

```c
/* ayristir.c: Protokol DSL'inin ozyinelemeli inisli ayristiricisi (Ders 18.4).
   dosya    ::= ( "sira" ("buyuk"|"kucuk") ";" | mesaj | makine )*
   mesaj    ::= "mesaj" AD "=" SAYI "{" alan* "}"
   alan     ::= TIP AD [ "[" (SAYI | AD "<=" SAYI) "]" ] [ "=" SAYI ] ";"
   makine   ::= "makine" AD "{" oge* "}"
   oge      ::= "olay" olaytanim ("," olaytanim)* ";"
              | "degisken" AD "=" SAYI ("," AD "=" SAYI)* ";"
              | ["baslangic"] ["son"] "durum" AD "{" ( "giris" blok | "cikis" blok | gecis )* "}"
   gecis    ::= AD [ "[" ifade "]" ] "->" AD ( ";" | blok )
   blok     ::= "{" ( AD "=" ifade ";" | "yaz" METIN ("," ifade)* ";" )* "}"  */
#include <stdlib.h>
#include <string.h>
#include "prot.h"

static Sozcuk s;                 /* bakilan sozcuk */
static Konum onceki_son;         /* bir onceki sozcugun bittigi yer: unutulan ';' icin */

static void al(void) {
    onceki_son = s.k;
    if (s.tur == S_AD || s.tur == S_METIN) onceki_son.sutun += (int)strlen(s.metin) + (s.tur == S_METIN ? 2 : 0);
    else if (s.tur == S_ISARET) onceki_son.sutun += s.op >= 256 || s.op == 'G' ? 2 : 1;
    else { char b[32]; onceki_son.sutun += snprintf(b, sizeof b, "%lld", s.n); }
    s = sozcuk_al();
}
static int isaret(int op) { return s.tur == S_ISARET && s.op == op; }
static int kelime(const char *k) { return s.tur == S_AD && !strcmp(s.metin, k); }
static const char *ne(void) {                         /* hata mesajinda bulunan sozcuk */
    static char b[64];
    switch (s.tur) {
    case S_SON: return "dosya sonu";
    case S_AD: snprintf(b, sizeof b, "'%s'", s.metin); return b;
    case S_SAYI: snprintf(b, sizeof b, "'%lld'", s.n); return b;
    case S_METIN: return "metin";
    default:
        if (s.op == 'G') return "'->'";
        snprintf(b, sizeof b, "'%c'", s.op < 256 ? s.op : '?'); return b;
    }
}

/* ---- hata kurtarma: ';' ya da '}' gorene kadar atla ---- */
static int kurtariliyor;
static void beklenen(const char *m) {
    if (!kurtariliyor) {
        if (!strcmp(m, "';'") && s.k.satir > onceki_son.satir)   /* satir sonunda unutulmus */
            tani(onceki_son, "hata", "%s bekleniyordu", m);
        else tani(s.k, "hata", "%s bekleniyordu, %s bulundu", m, ne());
    }
    kurtariliyor = 1;
}
static void senkronize(void) {                      /* ic ice bloklari butun olarak atla */
    while (s.tur != S_SON && !isaret(';') && !isaret('}')) {
        if (isaret('{')) {
            int derinlik = 0;
            do { if (isaret('{')) derinlik++; else if (isaret('}')) derinlik--; al(); } while (derinlik && s.tur != S_SON);
            continue;
        }
        al();
    }
    if (isaret(';')) al();
    kurtariliyor = 0;
}
/* ';' bekle; yoksa ve siradaki sozcuk yeni bir ogeye basliyorsa hic atlamadan devam et (unutulmus ';') */
static int yeni_oge(void) {
    static const char *k[] = {"olay", "degisken", "durum", "baslangic", "son", "giris", "cikis", "makine", "mesaj", "sira", NULL};
    if (isaret('}')) return 1;
    for (int i = 0; k[i]; i++) if (s.tur == S_AD && !strcmp(s.metin, k[i])) return 1;
    return 0;
}
static void noktali_virgul(void) {
    if (isaret(';')) { al(); kurtariliyor = 0; return; }
    beklenen("';'");
    if (yeni_oge()) { kurtariliyor = 0; return; }
    senkronize();
}
static int bekle(int op, const char *m) {
    if (isaret(op)) { al(); kurtariliyor = 0; return 1; }   /* beklenen geldi: kurtarma bitti */
    beklenen(m);
    return 0;
}
static char *ad_bekle(const char *ne_icin) {
    if (s.tur == S_AD) { char *a = s.metin; al(); return a; }
    char m[64]; snprintf(m, sizeof m, "%s adi", ne_icin);
    beklenen(m);
    return strdup("?");
}

/* ---- ifadeler: oncelik tirmanmasi ---- */
static int oncelik(int op) {
    switch (op) {
    case OP_VEYA: return 1; case OP_VE: return 2; case OP_ESIT: case OP_FARK: return 3;
    case '<': case '>': case OP_KE: case OP_BE: return 4;
    case '+': case '-': return 5; case '*': case '/': case '%': return 6;
    default: return 0;
    }
}
static Ifade *yeni_ifade(ITur t, Konum k) { Ifade *e = calloc(1, sizeof *e); e->tur = t; e->k = k; return e; }
static Ifade *ifade(int en_az);
static Ifade *birincil(void) {
    Ifade *e;
    Konum k = s.k;
    if (s.tur == S_SAYI) { e = yeni_ifade(I_SAYI, k); e->n = s.n; al(); return e; }
    if (kelime("true") || kelime("false")) { e = yeni_ifade(I_MANTIK, k); e->n = kelime("true"); al(); return e; }
    if (s.tur == S_AD) { e = yeni_ifade(I_AD, k); e->ad = s.metin; al(); return e; }
    if (isaret('(')) { al(); e = ifade(1); bekle(')', "')'"); return e; }
    if (isaret('-') || isaret('!')) {
        int op = isaret('-') ? OP_EKSI : '!';
        al();
        e = yeni_ifade(I_TEKLI, k); e->op = op; e->a = birincil(); return e;
    }
    beklenen("ifade");
    return yeni_ifade(I_SAYI, k);
}
static Ifade *ifade(int en_az) {
    Ifade *a = birincil();
    for (;;) {
        if (s.tur != S_ISARET) return a;
        int o = oncelik(s.op);
        if (!o || o < en_az) return a;
        Ifade *e = yeni_ifade(I_IKILI, s.k);
        e->op = s.op; al();
        e->a = a; e->b = ifade(o + 1);
        a = e;
    }
}

/* ---- eylemler ---- */
static Eylem *blok(void) {
    Eylem *ilk = NULL, **son = &ilk;
    if (!bekle('{', "'{'")) { senkronize(); return NULL; }
    while (!isaret('}') && s.tur != S_SON) {
        Eylem *y = calloc(1, sizeof *y);
        y->k = s.k;
        if (kelime("yaz")) {
            al();
            y->tur = E_YAZ;
            if (s.tur == S_METIN) { y->metin = s.metin; al(); } else y->metin = strdup("");
            while (isaret(',') && y->narg < 8) { al(); y->arg[y->narg++] = ifade(1); }
        } else {
            y->tur = E_ATAMA;
            y->hedef = ad_bekle("degisken");
            bekle('=', "'='");
            y->e = ifade(1);
        }
        if (!bekle(';', "';'")) { senkronize(); continue; }
        *son = y; son = &y->sonraki;
    }
    bekle('}', "'}'");
    return ilk;
}

/* ---- makine ---- */
static int sinir_asildi(int n, int en_cok, const char *ne) {   /* sabit boyutlu tablolar: tasmadan once dur */
    if (n < en_cok) return 0;
    tani(s.k, "hata", "en fazla %d %s desteklenir", en_cok, ne);
    kurtariliyor = 1;                                 /* ayristirmayi burada birak: kalan girdi okunmaz, */
    s.tur = S_SON;                                    /* zincirleme hata da basilmaz */
    return 1;
}
static void durum_oku(Makine *m, int baslangic, int son) {
    if (sinir_asildi(m->ndurum, 64, "durum")) return;
    Durum *d = &m->durum[m->ndurum];
    memset(d, 0, sizeof *d);
    d->k = s.k;
    d->ad = ad_bekle("durum");
    d->son = son;
    if (baslangic) m->baslangic = m->ndurum;
    m->ndurum++;
    if (!bekle('{', "'{'")) { senkronize(); return; }
    while (!isaret('}') && s.tur != S_SON) {
        if (kelime("giris")) { al(); d->giris = blok(); continue; }
        if (kelime("cikis")) { al(); d->cikis = blok(); continue; }
        if (sinir_asildi(d->ng, 64, "gecis (durum basina)")) return;
        Gecis *g = &d->g[d->ng];
        memset(g, 0, sizeof *g);
        g->k = s.k;
        g->olay_ad = ad_bekle("olay");
        if (isaret('[')) { al(); g->kosul = ifade(1); bekle(']', "']'"); }
        if (!bekle('G', "'->'")) { senkronize(); continue; }
        g->hk = s.k;
        g->hedef_ad = ad_bekle("hedef durum");
        if (isaret('{')) g->eylem = blok();
        else noktali_virgul();
        d->ng++;
    }
    bekle('}', "'}'");
}

static void makine_oku(Dosya *dz) {
    if (sinir_asildi(dz->nmakine, 8, "makine")) return;
    Makine *m = &dz->makine[dz->nmakine++];
    memset(m, 0, sizeof *m);
    m->k = s.k;
    m->ad = ad_bekle("makine");
    m->baslangic = -1;
    if (!bekle('{', "'{'")) return;
    while (!isaret('}') && s.tur != S_SON) {
        if (kelime("olay")) {
            do {
                al();
                if (sinir_asildi(m->nolay, 64, "olay")) return;
                Olay *o = &m->olay[m->nolay++];
                memset(o, 0, sizeof *o);
                o->k = s.k; o->mesaj = -1;
                o->ad = ad_bekle("olay");
                if (isaret('(')) {
                    do { al(); if (sinir_asildi(o->nparam, 16, "parametre")) return; o->param[o->nparam++] = ad_bekle("parametre"); } while (isaret(','));
                    bekle(')', "')'");
                }
            } while (isaret(','));
            noktali_virgul();
        } else if (kelime("degisken")) {
            do {
                al();
                if (sinir_asildi(m->ndeg, 32, "degisken")) return;
                Degisken *v = &m->deg[m->ndeg++];
                v->k = s.k;
                v->ad = ad_bekle("degisken");
                v->ilk = 0;
                if (isaret('=')) {
                    al();
                    int eksi = isaret('-'); if (eksi) al();
                    if (s.tur == S_SAYI) { v->ilk = eksi ? -s.n : s.n; al(); } else beklenen("sayi");
                }
            } while (isaret(','));
            noktali_virgul();
        } else if (kelime("durum") || kelime("baslangic") || kelime("son")) {
            int bas = 0, son = 0;
            while (kelime("baslangic") || kelime("son")) { if (kelime("son")) son = 1; else bas = 1; al(); }
            if (!kelime("durum")) { beklenen("'durum'"); senkronize(); continue; }
            al();
            durum_oku(m, bas, son);
        } else {
            int yanlis_yazim = s.tur == S_AD;
            const char *ad = yanlis_yazim ? s.metin : "";
            beklenen("'olay', 'degisken' ya da 'durum'");
            static const char *k[] = {"olay", "degisken", "durum", "baslangic", "son"};
            for (int i = 0; yanlis_yazim && i < 5; i++)          /* anahtar kelimenin yanlis yazimi mi */
                if (benzerlik(ad, k[i]) <= 2) { tani((Konum){0, 0}, "not", "sunu mu demek istediniz: '%s'?", k[i]); break; }
            senkronize();
        }
    }
    bekle('}', "'}'");
}

/* ---- mesaj ---- */
static const char *tipler[] = {"u8", "u16", "u32", "u64", "i8", "i16", "i32", "i64"};
static void mesaj_oku(Dosya *dz) {
    if (sinir_asildi(dz->nmesaj, 32, "mesaj")) return;
    Mesaj *ms = &dz->mesaj[dz->nmesaj++];
    memset(ms, 0, sizeof *ms);
    ms->k = s.k;
    ms->ad = ad_bekle("mesaj");
    bekle('=', "'='");
    if (s.tur == S_SAYI) { ms->kod = (int)s.n; al(); } else beklenen("mesaj kodu");
    if (!bekle('{', "'{'")) { senkronize(); return; }
    while (!isaret('}') && s.tur != S_SON) {
        if (sinir_asildi(ms->nalan, 32, "alan (mesaj basina)")) return;
        Alan *a = &ms->alan[ms->nalan];
        memset(a, 0, sizeof *a);
        a->k = s.k;
        int t = -1;
        for (int i = 0; i < 8; i++) if (kelime(tipler[i])) t = i;
        if (t < 0) {
            beklenen("alan tipi (u8, u16, u32, u64, i8, i16, i32, i64)");
            senkronize();
            continue;
        }
        a->tip = (ATip)t;
        al();
        a->k = s.k;                                   /* tanilar alanin adini gostersin */
        a->ad = ad_bekle("alan");
        if (isaret('[')) {
            al();
            if (s.tur == S_SAYI) { a->dizi = (int)s.n; al(); }
            else {
                a->dizi = -1;
                a->uzunluk_ad = ad_bekle("uzunluk alani");
                if (bekle(OP_KE, "'<='") && s.tur == S_SAYI) { a->en_cok = (int)s.n; al(); }
                else beklenen("ust sinir");
            }
            bekle(']', "']'");
        }
        if (isaret('=')) {
            al();
            if (s.tur == S_SAYI) { a->sabit_var = 1; a->sabit = s.n; al(); } else beklenen("sabit deger");
        }
        if (!bekle(';', "';'")) { senkronize(); continue; }
        ms->nalan++;
    }
    bekle('}', "'}'");
}

void ayristir(Dosya *d) {
    d->buyuk_uclu = 1;
    s = sozcuk_al();
    while (s.tur != S_SON) {
        if (kelime("makine")) { al(); makine_oku(d); }
        else if (kelime("mesaj")) { al(); mesaj_oku(d); }
        else if (kelime("sira")) {
            al();
            if (kelime("buyuk") || kelime("kucuk")) { d->buyuk_uclu = kelime("buyuk"); al(); }
            else beklenen("'buyuk' ya da 'kucuk'");
            if (!bekle(';', "';'")) senkronize();
        } else {
            beklenen("'makine', 'mesaj' ya da 'sira'");
            senkronize();
            if (isaret('}')) al();
        }
    }
}
```

</details>

<details>
<summary>denetle.c</summary>

```c
/* denetle.c: anlamsal denetim (Ders 18.4, 18.5). Adlari cozer, tipleri denetler ve
   modelin kendisindeki kusurlari (ulasilamayan durum, hic kullanilmayan olay, golgelenmis gecis) bildirir. */
#include <string.h>
#include "prot.h"

int alan_boyutu(ATip t) { static const int b[] = {1, 2, 4, 8, 1, 2, 4, 8}; return b[t]; }
const char *ctip(ATip t) {
    static const char *c[] = {"uint8_t", "uint16_t", "uint32_t", "uint64_t", "int8_t", "int16_t", "int32_t", "int64_t"};
    return c[t];
}

/* ---- "sunu mu demek istediniz?" ---- */
static void oner(const char *ad, char **adaylar, int n) {
    int en = 99; const char *iyi = NULL;
    for (int i = 0; i < n; i++) { int u = benzerlik(ad, adaylar[i]); if (u < en) { en = u; iyi = adaylar[i]; } }
    if (iyi && en <= 2 && en < (int)strlen(ad)) tani((Konum){0, 0}, "not", "sunu mu demek istediniz: '%s'?", iyi);
}

/* ---- C'ye oneksiz giden adlar (makine, mesaj, alan): C'nin ayrilmis kelimeleri ve uretilen adlar olamaz ---- */
static int c_ayrilmis(const char *a) {
    static const char *k[] = {"auto", "break", "case", "char", "const", "continue", "default", "do", "double", "else",
        "enum", "extern", "float", "for", "goto", "if", "inline", "int", "long", "register", "restrict", "return",
        "short", "signed", "sizeof", "static", "struct", "switch", "typedef", "union", "unsigned", "void", "volatile",
        "while", "bool", "true", "false", "_Bool", "Paket", "paket_coz", "main", NULL};
    for (int i = 0; k[i]; i++) if (!strcmp(k[i], a)) return 1;
    return !strncmp(a, "prot_", 5) || !strncmp(a, "PROT_", 5);
}
static void c_adi_denetle(const char *ad, Konum k, const char *ne) {
    if (c_ayrilmis(ad)) {
        tani(k, "hata", "'%s' uretilen C kodunda ayrilmis bir ad; %s adi olamaz", ad, ne);
        tani((Konum){0, 0}, "not", "%s adlari C'ye oneksiz gider (kullanicinin cagiracagi API'nin parcasi)", ne);
    }
}

/* ---- ifade tipi: 0 int, 1 bool, -1 hata ---- */
static int ifade_tipi(Ifade *e, const Makine *m, const Olay *o) {
    switch (e->tur) {
    case I_SAYI: return 0;
    case I_MANTIK: return 1;
    case I_AD:
        if (o) for (int i = 0; i < o->nparam; i++)
            if (!strcmp(o->param[i], e->ad)) { e->bag = B_PARAMETRE; e->no = i; return 0; }
        for (int i = 0; i < m->ndeg; i++)
            if (!strcmp(m->deg[i].ad, e->ad)) { e->bag = B_DEGISKEN; e->no = i; return 0; }
        tani(e->k, "hata", "'%s' tanimli degil", e->ad);
        {
            char *ad[64]; int n = 0;
            for (int i = 0; i < m->ndeg; i++) ad[n++] = m->deg[i].ad;
            if (o) for (int i = 0; i < o->nparam; i++) ad[n++] = o->param[i];
            oner(e->ad, ad, n);
        }
        return -1;
    case I_TEKLI: {
        int t = ifade_tipi(e->a, m, o);
        if (t < 0) return -1;
        if (t != (e->op == '!' ? 1 : 0)) { tani(e->k, "hata", "'%s' %s ister", e->op == '!' ? "!" : "-", e->op == '!' ? "mantik degeri" : "sayi"); return -1; }
        return t;
    }
    case I_IKILI: break;
    }
    int a = ifade_tipi(e->a, m, o), b = ifade_tipi(e->b, m, o);
    if (a < 0 || b < 0) return -1;
    switch (e->op) {
    case OP_VE: case OP_VEYA:
        if (a != 1 || b != 1) { tani(e->k, "hata", "'%s' iki mantik degeri ister", e->op == OP_VE ? "&&" : "||"); return -1; }
        return 1;
    case OP_ESIT: case OP_FARK:
        if (a != b) { tani(e->k, "hata", "esitligin iki yani ayni tipte olmali"); return -1; }
        return 1;
    case '<': case '>': case OP_KE: case OP_BE:
        if (a || b) { tani(e->k, "hata", "karsilastirma iki sayi ister"); return -1; }
        return 1;
    default:
        if (a || b) { tani(e->k, "hata", "aritmetik iki sayi ister"); return -1; }
        return 0;
    }
}

static void eylem_denetle(Eylem *y, const Makine *m, const Olay *o) {
    for (; y; y = y->sonraki) {
        if (y->tur == E_YAZ) { for (int i = 0; i < y->narg; i++) ifade_tipi(y->arg[i], m, o); continue; }
        y->no = -1;
        for (int i = 0; i < m->ndeg; i++) if (!strcmp(m->deg[i].ad, y->hedef)) y->no = i;
        if (y->no < 0) {
            int param = 0;
            if (o) for (int i = 0; i < o->nparam; i++) if (!strcmp(o->param[i], y->hedef)) param = 1;
            if (param) tani(y->k, "hata", "'%s' bir olay parametresi; yalniz degiskenlere atanabilir", y->hedef);
            else tani(y->k, "hata", "'%s' adinda bir degisken yok", y->hedef);
        }
        if (ifade_tipi(y->e, m, o) == 1) tani(y->e->k, "hata", "degiskenler sayi tutar, mantik degeri atanamaz");
    }
}

/* ---- makine ---- */
static int ad_bul(char **adlar, int n, const char *ad) { for (int i = 0; i < n; i++) if (!strcmp(adlar[i], ad)) return i; return -1; }

static void makine_denetle(Makine *m, Dosya *d) {
    char *dad[64], *oad[64];
    c_adi_denetle(m->ad, m->k, "makine");
    for (int i = 0; i < m->ndurum; i++) {
        dad[i] = m->durum[i].ad;
        if (ad_bul(dad, i, dad[i]) >= 0) tani(m->durum[i].k, "hata", "'%s' durumu iki kez tanimlandi", dad[i]);
    }
    for (int i = 0; i < m->nolay; i++) {
        Olay *o = &m->olay[i];
        oad[i] = o->ad;
        if (ad_bul(oad, i, oad[i]) >= 0) tani(o->k, "hata", "'%s' olayi iki kez tanimlandi", oad[i]);
        for (int j = 0; j < d->nmesaj; j++)                     /* olay bir mesajsa parametreleri alanlari */
            if (!strcmp(d->mesaj[j].ad, o->ad)) {
                o->mesaj = j;
                if (o->nparam) tani(o->k, "hata", "'%s' bir mesaj; parametreleri mesajin alanlarindan gelir", o->ad);
                o->nparam = 0;
                for (int k = 0; k < d->mesaj[j].nalan; k++)
                    if (d->mesaj[j].alan[k].dizi == 0) o->param[o->nparam++] = d->mesaj[j].alan[k].ad;
            }
    }
    for (int i = 0; i < m->ndeg; i++)
        for (int j = 0; j < i; j++)
            if (!strcmp(m->deg[i].ad, m->deg[j].ad)) tani(m->deg[i].k, "hata", "'%s' degiskeni iki kez tanimlandi", m->deg[i].ad);
    if (m->baslangic < 0) {
        tani(m->k, "hata", "'%s' makinesinin baslangic durumu yok", m->ad);
        tani((Konum){0, 0}, "not", "bir durumun onune 'baslangic' yazin");
        m->baslangic = 0;
    }
    int kullanildi[64] = {0};
    for (int i = 0; i < m->ndurum; i++) {
        Durum *dr = &m->durum[i];
        eylem_denetle(dr->giris, m, NULL);
        eylem_denetle(dr->cikis, m, NULL);
        for (int j = 0; j < dr->ng; j++) {
            Gecis *g = &dr->g[j];
            g->olay = ad_bul(oad, m->nolay, g->olay_ad);
            g->hedef = ad_bul(dad, m->ndurum, g->hedef_ad);
            if (g->olay < 0) { tani(g->k, "hata", "'%s' adinda bir olay yok", g->olay_ad); oner(g->olay_ad, oad, m->nolay); }
            else kullanildi[g->olay] = 1;
            if (g->hedef < 0) {
                tani(g->hk, "hata", "'%s' adinda bir durum yok (gecis '%s -> %s')", g->hedef_ad, g->olay_ad, g->hedef_ad);
                oner(g->hedef_ad, dad, m->ndurum);
            }
            const Olay *o = g->olay >= 0 ? &m->olay[g->olay] : NULL;
            if (g->kosul && ifade_tipi(g->kosul, m, o) == 0) tani(g->kosul->k, "hata", "kosul bir mantik degeri olmali");
            eylem_denetle(g->eylem, m, o);
            for (int k = 0; k < j; k++)                          /* ayni olay, onceki kosulsuz: bu gecis olu */
                if (dr->g[k].olay == g->olay && g->olay >= 0 && !dr->g[k].kosul)
                    tani(g->k, "uyari", "'%s' durumunda '%s' icin onceki kosulsuz gecis bunu golgeliyor; hic secilmez", dr->ad, g->olay_ad);
        }
        if (!dr->ng && !dr->son) tani(dr->k, "uyari", "'%s' durumundan cikis yok; 'son durum' olarak isaretleyin", dr->ad);
    }
    for (int i = 0; i < m->nolay; i++)
        if (!kullanildi[i]) tani(m->olay[i].k, "uyari", "'%s' olayi hicbir durumda islenmiyor", m->olay[i].ad);
    /* ulasilabilirlik: baslangictan, kosullari yok sayarak (Faz 8'deki genislik oncelikli arama) */
    int ulasildi[64] = {0}, kuyruk[64], bas = 0, son = 0;
    ulasildi[m->baslangic] = 1; kuyruk[son++] = m->baslangic;
    while (bas < son) {
        Durum *dr = &m->durum[kuyruk[bas++]];
        for (int j = 0; j < dr->ng; j++) {
            int h = dr->g[j].hedef;
            if (h >= 0 && !ulasildi[h]) { ulasildi[h] = 1; kuyruk[son++] = h; }
        }
    }
    for (int i = 0; i < m->ndurum; i++)
        if (!ulasildi[i]) tani(m->durum[i].k, "uyari", "'%s' durumuna baslangictan ulasilamiyor", m->durum[i].ad);
}

/* ---- mesaj ---- */
static void mesaj_denetle(Mesaj *ms, Dosya *d, int no) {
    c_adi_denetle(ms->ad, ms->k, "mesaj");
    for (int i = 0; i < ms->nalan; i++) c_adi_denetle(ms->alan[i].ad, ms->alan[i].k, "alan");
    for (int i = 0; i < no; i++) {
        if (d->mesaj[i].kod == ms->kod) tani(ms->k, "hata", "'%s' ile '%s' ayni kodu (%d) kullaniyor", d->mesaj[i].ad, ms->ad, ms->kod);
        if (!strcmp(d->mesaj[i].ad, ms->ad)) tani(ms->k, "hata", "'%s' mesaji iki kez tanimlandi", ms->ad);
    }
    if (ms->kod < 0 || ms->kod > 255) tani(ms->k, "hata", "mesaj kodu 0..255 araliginda olmali (bir bayt)");
    for (int i = 0; i < ms->nalan; i++) {
        Alan *a = &ms->alan[i];
        for (int j = 0; j < i; j++) if (!strcmp(ms->alan[j].ad, a->ad)) tani(a->k, "hata", "'%s' alani iki kez tanimlandi", a->ad);
        if (a->dizi < 0) {
            a->uzunluk_no = -1;
            for (int j = 0; j < i; j++) if (!strcmp(ms->alan[j].ad, a->uzunluk_ad)) a->uzunluk_no = j;
            if (a->uzunluk_no < 0) tani(a->k, "hata", "'%s' uzunlugu icin '%s' alani bu alandan once tanimlanmali", a->ad, a->uzunluk_ad);
            else if (ms->alan[a->uzunluk_no].dizi || ms->alan[a->uzunluk_no].tip >= A_I8)
                tani(a->k, "hata", "uzunluk alani '%s' isaretsiz tek bir sayi olmali", a->uzunluk_ad);
            if (a->en_cok <= 0 || a->en_cok > 4096) tani(a->k, "hata", "ust sinir 1..4096 araliginda olmali");
        }
        if (a->sabit_var) {
            int bit = alan_boyutu(a->tip) * 8;
            long long en_az = a->tip >= A_I8 ? -(1LL << (bit - 1)) : 0;
            unsigned long long en_cok = a->tip >= A_I8 ? (1ULL << (bit - 1)) - 1 : (bit == 64 ? ~0ULL : (1ULL << bit) - 1);
            if (a->sabit < en_az || (a->sabit > 0 && (unsigned long long)a->sabit > en_cok))
                tani(a->k, "hata", "%lld degeri %s alanina sigmiyor", a->sabit, ctip(a->tip));
        }
    }
}

int denetle(Dosya *d) {
    for (int i = 0; i < d->nmesaj; i++) mesaj_denetle(&d->mesaj[i], d, i);
    for (int i = 0; i < d->nmakine; i++) makine_denetle(&d->makine[i], d);
    return hata_sayisi;
}
```

</details>

<details>
<summary>yorumla.c</summary>

```c
/* yorumla.c: Protokol makinelerinin referans yorumlayicisi (Ders 18.5). Anlam kurallari:
   - Yapilandirma: (durum, degiskenler). Baslangicta baslangic durumu, degiskenler ilk degerlerinde,
     baslangic durumunun giris eylemi calismis.
   - Bir olay geldiginde o durumun gecisleri YAZILIS SIRASIYLA denenir; olayi tutan ve kosulu dogru olan
     ILK gecis secilir. Secilen gecis icin sirasiyla: kaynagin cikis eylemi, gecisin eylemi, hedefin giris
     eylemi; sonra durum hedef olur. (Kendine gecis de cikis ve giris calistirir.)
   - Hicbir gecis secilmezse olay yok sayilir, yapilandirma degismez.
   - Sayilar 64 bit, tasma ikiler tumleyeninde sarar; x / 0 = 0 ve x % 0 = 0 (tanimsiz davranis yok). */
#include <ctype.h>
#include <stdlib.h>
#include <string.h>
#include "prot.h"

/* ---- aritmetik: C'deki tanimsiz davranislari tanimli hale getiren kurallar ---- */
static long long sar(unsigned long long x) { return (long long)x; }
long long ifade_degeri(const Ifade *e, const long long *v, const long long *p) {
    switch (e->tur) {
    case I_SAYI: case I_MANTIK: return e->n;
    case I_AD: return e->bag == B_PARAMETRE ? p[e->no] : v[e->no];
    case I_TEKLI: {
        long long a = ifade_degeri(e->a, v, p);
        return e->op == '!' ? !a : sar(0ULL - (unsigned long long)a);
    }
    case I_IKILI: break;
    }
    long long a = ifade_degeri(e->a, v, p);
    if (e->op == OP_VE) return a && ifade_degeri(e->b, v, p);      /* kisa devre */
    if (e->op == OP_VEYA) return a || ifade_degeri(e->b, v, p);
    long long b = ifade_degeri(e->b, v, p);
    switch (e->op) {
    case '+': return sar((unsigned long long)a + (unsigned long long)b);
    case '-': return sar((unsigned long long)a - (unsigned long long)b);
    case '*': return sar((unsigned long long)a * (unsigned long long)b);
    case '/': return b == 0 ? 0 : (b == -1 ? sar(0ULL - (unsigned long long)a) : a / b);
    case '%': return b == 0 || b == -1 ? 0 : a % b;
    case '<': return a < b; case '>': return a > b;
    case OP_KE: return a <= b; case OP_BE: return a >= b;
    case OP_ESIT: return a == b; case OP_FARK: return a != b;
    }
    return 0;
}

FILE *yaz_cikti;
static void eylemler(const Eylem *y, long long *v, const long long *p, FILE *cikti) {
    cikti = yaz_cikti;
    for (; y; y = y->sonraki) {
        if (y->tur == E_ATAMA) { v[y->no] = ifade_degeri(y->e, v, p); continue; }
        if (!cikti) continue;
        fprintf(cikti, "%s", y->metin);
        for (int i = 0; i < y->narg; i++) fprintf(cikti, " %lld", ifade_degeri(y->arg[i], v, p));
        fputc('\n', cikti);
    }
}

/* ---- kurallar ---- */
void ilk_yapilandirma(const Makine *m, Yapilandirma *y) {
    y->durum = m->baslangic;
    for (int i = 0; i < m->ndeg; i++) y->v[i] = m->deg[i].ilk;
    eylemler(m->durum[m->baslangic].giris, y->v, NULL, stdout);
}

int olay_isle(const Makine *m, Yapilandirma *y, int olay, const long long *p, FILE *iz) {
    const Durum *d = &m->durum[y->durum];
    for (int i = 0; i < d->ng; i++) {
        const Gecis *g = &d->g[i];
        if (g->olay != olay) continue;
        if (g->kosul && !ifade_degeri(g->kosul, y->v, p)) continue;
        if (iz) {
            fprintf(iz, "  %s --%s", d->ad, m->olay[olay].ad);
            if (m->olay[olay].nparam) {
                fputc('(', iz);
                for (int k = 0; k < m->olay[olay].nparam; k++) fprintf(iz, "%s%lld", k ? ", " : "", p[k]);
                fputc(')', iz);
            }
            fprintf(iz, "--> %s\n", m->durum[g->hedef].ad);
        }
        eylemler(d->cikis, y->v, p, stdout);
        eylemler(g->eylem, y->v, p, stdout);
        eylemler(m->durum[g->hedef].giris, y->v, p, stdout);
        y->durum = g->hedef;
        return 1;
    }
    if (iz) fprintf(iz, "  %s: '%s' yok sayildi\n", d->ad, m->olay[olay].ad);
    return 0;
}

/* ---- surucu: "olay arg arg; olay; ..." metnini ilk makineye uygula ---- */
void calistir(const Dosya *d, const char *olaylar, int iz) {
    const Makine *m = &d->makine[0];
    Yapilandirma y;
    printf("baslangic: %s\n", m->durum[m->baslangic].ad);
    ilk_yapilandirma(m, &y);
    const char *q = olaylar;
    int adim = 0, gecis = 0;
    while (*q) {
        while (*q && (isspace((unsigned char)*q) || *q == ';')) q++;
        if (!*q) break;
        char ad[64]; int n = 0;
        while (*q && !isspace((unsigned char)*q) && *q != ';' && n < 63) ad[n++] = *q++;
        ad[n] = 0;
        long long p[16]; int np = 0;
        for (;;) {
            while (*q == ' ' || *q == '\t') q++;
            if (!(isdigit((unsigned char)*q) || *q == '-')) break;
            p[np++] = strtoll(q, (char **)&q, 0);
        }
        int o = -1;
        for (int i = 0; i < m->nolay; i++) if (!strcmp(m->olay[i].ad, ad)) o = i;
        if (o < 0) { printf("  bilinmeyen olay '%s'\n", ad); continue; }
        while (np < m->olay[o].nparam) p[np++] = 0;
        adim++;
        gecis += olay_isle(m, &y, o, p, iz ? stdout : NULL);
    }
    printf("son: %s", m->durum[y.durum].ad);
    for (int i = 0; i < m->ndeg; i++) printf("%s%s=%lld", i ? ", " : "  [", m->deg[i].ad, y.v[i]);
    printf("%s  (%d olay, %d gecis)\n", m->ndeg ? "]" : "", adim, gecis);
}
```

</details>

<details>
<summary>uret_c.c</summary>

```c
/* uret_c.c: Protokol tanimindan C kodu (Ders 18.6-18.11, 18.13).
   Ciktilar: bir baslik (tipler, bildirimler, satir ici yardimcilar) ve bir kaynak dosya.
   Durum makinesi iki bicimde uretilebiliyor: ic ice switch (varsayilan) ya da gecis tablosu (-tablo). */
#include <stdarg.h>
#include <stdlib.h>
#include <string.h>
#include "prot.h"

/* ---- yazici: girinti ve satir sayaci (#line yonergeleri icin) ---- */
typedef struct { FILE *o; int girinti, satir; const char *ad; } Yazici;
static void yaz(Yazici *y, const char *bicim, ...) {
    va_list va;
    char tampon[4096];
    va_start(va, bicim);
    vsnprintf(tampon, sizeof tampon, bicim, va);
    va_end(va);
    if (tampon[0] && tampon[0] != '#')
        for (int i = 0; i < y->girinti; i++) fputs("    ", y->o);
    fputs(tampon, y->o);
    fputc('\n', y->o);
    y->satir++;
}

static Secenek sec;
static const Dosya *D;

/* ---- adlar: DSL'deki adlar C'deki adlarla carpismasin diye onekleniyor (Ders 18.9) ---- */
static char *ad(const char *bicim, ...) {
    char *s; va_list va;
    va_start(va, bicim);
    vasprintf(&s, bicim, va);
    va_end(va);
    return s;
}
static char *durum_adi(const Makine *m, int i) { return sec.naif ? strdup(m->durum[i].ad) : ad("%s_D_%s", m->ad, m->durum[i].ad); }
static char *olay_adi(const Makine *m, int i) { return sec.naif ? strdup(m->olay[i].ad) : ad("%s_O_%s", m->ad, m->olay[i].ad); }
static char *deg_adi(const Makine *m, int i) { return sec.naif ? strdup(m->deg[i].ad) : ad("v_%s", m->deg[i].ad); }
static char *param_adi(const Olay *o, int i) { return sec.naif ? strdup(o->param[i]) : ad("p_%s", o->param[i]); }

/* ---- C dizgisi: kacis karakterleri (Ders 18.7'deki tuzak) ---- */
static char *c_dize(const char *s) {
    char *r = malloc(strlen(s) * 4 + 3), *q = r;
    *q++ = '"';
    for (; *s; s++) {
        if (*s == '"' || *s == '\\') { *q++ = '\\'; *q++ = *s; }
        else if (*s == '%') { *q++ = '%'; *q++ = '%'; }           /* printf bicimine gidiyor */
        else if (*s == '\n') { *q++ = '\\'; *q++ = 'n'; }
        else *q++ = *s;
    }
    *q++ = '"'; *q = 0;
    return r;
}

/* ---- ifadeler ---- */
static const Makine *M; static const Olay *O;
static void ifade_c(FILE *o, const Ifade *e) {
    switch (e->tur) {
    case I_SAYI: fprintf(o, "INT64_C(%lld)", e->n); return;
    case I_MANTIK: fprintf(o, "%d", (int)e->n); return;
    case I_AD:
        if (e->bag == B_PARAMETRE) fputs(param_adi(O, e->no), o);
        else fprintf(o, "m->%s", deg_adi(M, e->no));
        return;
    case I_TEKLI:
        if (e->op == '!') { fputs("!(", o); ifade_c(o, e->a); fputc(')', o); }
        else { fputs(sec.ham ? "-(" : "prot_eksi(", o); ifade_c(o, e->a); fputc(')', o); }
        return;
    case I_IKILI: break;
    }
    const char *yardimci = NULL, *op = NULL;
    switch (e->op) {
    case '+': yardimci = "prot_topla"; op = "+"; break;
    case '-': yardimci = "prot_cikar"; op = "-"; break;
    case '*': yardimci = "prot_carp"; op = "*"; break;
    case '/': yardimci = "prot_bol"; op = "/"; break;
    case '%': yardimci = "prot_kalan"; op = "%"; break;
    case '<': op = "<"; break; case '>': op = ">"; break;
    case OP_KE: op = "<="; break; case OP_BE: op = ">="; break;
    case OP_ESIT: op = "=="; break; case OP_FARK: op = "!="; break;
    case OP_VE: op = "&&"; break; case OP_VEYA: op = "||"; break;
    }
    if (yardimci && !sec.ham) {                 /* tasma ve sifira bolme tanimli: yorumlayiciyla ayni anlam */
        fprintf(o, "%s(", yardimci); ifade_c(o, e->a); fputs(", ", o); ifade_c(o, e->b); fputc(')', o);
    } else {
        fputc('(', o); ifade_c(o, e->a); fprintf(o, " %s ", op); ifade_c(o, e->b); fputc(')', o);
    }
}
static char *ifade_metni(const Ifade *e) {
    char *s; size_t n;
    FILE *o = open_memstream(&s, &n);
    ifade_c(o, e);
    fclose(o);
    return s;
}

/* ---- #line: hata ayiklayici ve derleyici mesajlari DSL satirini gostersin (Ders 18.10) ---- */
static void dsl_satiri(Yazici *y, Konum k) { if (sec.satir_yonergesi) yaz(y, "#line %d \"%s\"", k.satir, D->ad); }
static void c_satirina_don(Yazici *y) { if (sec.satir_yonergesi) yaz(y, "#line %d \"%s\"", y->satir + 2, y->ad); }

static void eylemler_c(Yazici *y, const Eylem *e) {
    for (; e; e = e->sonraki) {
        dsl_satiri(y, e->k);
        if (e->tur == E_ATAMA) { yaz(y, "m->%s = %s;", deg_adi(M, e->no), ifade_metni(e->e)); continue; }
        char bicim[512] = "", args[2048] = "";
        char *d = c_dize(e->metin);
        snprintf(bicim, sizeof bicim, "%.*s", (int)strlen(d) - 1, d);    /* kapanan tirnak sonra */
        for (int i = 0; i < e->narg; i++) {
            strcat(bicim, " %lld");
            strcat(args, ", (long long)");
            strcat(args, ifade_metni(e->arg[i]));
        }
        yaz(y, "PROT_YAZDIR(%s\\n\"%s);", bicim, args);
    }
}

/* ---- makine: tipler ---- */
static void makine_baslik(Yazici *h, const Makine *m) {
    yaz(h, "/* ---- makine %s ---- */", m->ad);
    yaz(h, "typedef enum {");
    for (int i = 0; i < m->ndurum; i++) yaz(h, "    %s,", durum_adi(m, i));
    yaz(h, "    %s_DURUM_SAYISI", m->ad);
    yaz(h, "} %s_Durum;", m->ad);
    yaz(h, "typedef enum {");
    for (int i = 0; i < m->nolay; i++) yaz(h, "    %s,", olay_adi(m, i));
    yaz(h, "    %s_OLAY_SAYISI", m->ad);
    yaz(h, "} %s_Olay;", m->ad);
    yaz(h, "typedef struct {");
    yaz(h, "    %s_Durum durum;", m->ad);
    for (int i = 0; i < m->ndeg; i++) yaz(h, "    int64_t %s;", deg_adi(m, i));
    yaz(h, "} %s;", m->ad);
    yaz(h, "extern const char *const %s_durum_adlari[];", m->ad);
    yaz(h, "extern const char *const %s_olay_adlari[];", m->ad);
    yaz(h, "void %s_baslat(%s *m);", m->ad, m->ad);
    yaz(h, "/* p: olayin parametreleri (yoksa NULL); donus: 1 gecis yapildi, 0 olay yok sayildi */");
    yaz(h, "int %s_adim(%s *m, %s_Olay o, const int64_t *p);", m->ad, m->ad, m->ad);
    for (int i = 0; i < m->nolay; i++)
        if (m->olay[i].mesaj >= 0) {
            yaz(h, "int %s_mesaj(%s *m, const Paket *pk);   /* mesaj olaylarini makineye ver */", m->ad, m->ad);
            break;
        }
    yaz(h, "");
}

static void adlar_c(Yazici *c, const Makine *m) {
    yaz(c, "const char *const %s_durum_adlari[] = {", m->ad);
    for (int i = 0; i < m->ndurum; i++) yaz(c, "    \"%s\",", m->durum[i].ad);
    yaz(c, "};");
    yaz(c, "const char *const %s_olay_adlari[] = {", m->ad);
    for (int i = 0; i < m->nolay; i++) yaz(c, "    \"%s\",", m->olay[i].ad);
    yaz(c, "};");
    yaz(c, "");
    yaz(c, "void %s_baslat(%s *m) {", m->ad, m->ad);
    c->girinti++;
    yaz(c, "m->durum = %s;", durum_adi(m, m->baslangic));
    for (int i = 0; i < m->ndeg; i++) yaz(c, "m->%s = INT64_C(%lld);", deg_adi(m, i), m->deg[i].ilk);
    O = NULL;
    eylemler_c(c, m->durum[m->baslangic].giris);
    c_satirina_don(c);
    c->girinti--;
    yaz(c, "}");
    yaz(c, "");
}

/* ---- makine: ic ice switch ---- */
static void param_yerelleri(Yazici *c, const Olay *o) {
    for (int k = 0; k < o->nparam; k++) yaz(c, "const int64_t %s = p[%d]; (void)%s;", param_adi(o, k), k, param_adi(o, k));
}
static void gecis_govdesi(Yazici *c, const Makine *m, const Durum *d, const Gecis *g) {
    eylemler_c(c, d->cikis);
    eylemler_c(c, g->eylem);
    eylemler_c(c, m->durum[g->hedef].giris);
    c_satirina_don(c);
    yaz(c, "m->durum = %s;", durum_adi(m, g->hedef));
    yaz(c, "return 1;");
}
static void makine_switch(Yazici *c, const Makine *m) {
    yaz(c, "int %s_adim(%s *m, %s_Olay o, const int64_t *p) {", m->ad, m->ad, m->ad);
    c->girinti++;
    yaz(c, "(void)p;");
    yaz(c, "switch (m->durum) {");
    for (int i = 0; i < m->ndurum; i++) {
        const Durum *d = &m->durum[i];
        yaz(c, "case %s:", durum_adi(m, i));
        c->girinti++;
        yaz(c, "switch (o) {");
        int yapildi[64] = {0};
        for (int j = 0; j < d->ng; j++) {
            int ol = d->g[j].olay;
            if (yapildi[ol]) continue;                       /* ayni olayin gecisleri tek case'te, sirasiyla */
            yapildi[ol] = 1;
            O = &m->olay[ol];
            int kosulsuz = 0;
            yaz(c, "case %s: {", olay_adi(m, ol));
            c->girinti++;
            param_yerelleri(c, O);
            for (int k = j; k < d->ng; k++) {
                const Gecis *g = &d->g[k];
                if (g->olay != ol) continue;
                if (g->kosul) {
                    dsl_satiri(c, g->kosul->k);
                    yaz(c, "if (%s) {", ifade_metni(g->kosul));
                    c_satirina_don(c);
                    c->girinti++;
                    gecis_govdesi(c, m, d, g);
                    c->girinti--;
                    yaz(c, "}");
                } else { gecis_govdesi(c, m, d, g); kosulsuz = 1; break; }  /* sonrakiler olu kod */
            }
            if (!kosulsuz) yaz(c, "break;");
            c->girinti--;
            yaz(c, "}");
        }
        yaz(c, "default: break;");
        yaz(c, "}");
        yaz(c, "break;");
        c->girinti--;
    }
    yaz(c, "default: break;");
    yaz(c, "}");
    yaz(c, "return 0;");
    c->girinti--;
    yaz(c, "}");
    yaz(c, "");
}

/* ---- makine: gecis tablosu; kosullar ve eylemler ayri fonksiyonlar ---- */
static void makine_tablo(Yazici *c, const Makine *m) {
    int n = 0;
    for (int i = 0; i < m->ndurum; i++)
        for (int j = 0; j < m->durum[i].ng; j++, n++) {
            const Durum *d = &m->durum[i];
            const Gecis *g = &d->g[j];
            O = &m->olay[g->olay];
            if (g->kosul) {
                yaz(c, "static int %s_k%d(const %s *m, const int64_t *p) {", m->ad, n, m->ad);
                c->girinti++;
                yaz(c, "(void)m; (void)p;");
                param_yerelleri(c, O);
                dsl_satiri(c, g->kosul->k);
                yaz(c, "return %s;", ifade_metni(g->kosul));
                c_satirina_don(c);
                c->girinti--;
                yaz(c, "}");
            }
            if (d->cikis || g->eylem || m->durum[g->hedef].giris) {
                yaz(c, "static void %s_e%d(%s *m, const int64_t *p) {", m->ad, n, m->ad);
                c->girinti++;
                yaz(c, "(void)m; (void)p;");
                param_yerelleri(c, O);
                eylemler_c(c, d->cikis);
                eylemler_c(c, g->eylem);
                eylemler_c(c, m->durum[g->hedef].giris);
                c_satirina_don(c);
                c->girinti--;
                yaz(c, "}");
            }
        }
    yaz(c, "typedef struct {");
    yaz(c, "    unsigned char olay, hedef;");
    yaz(c, "    int (*kosul)(const %s *, const int64_t *);", m->ad);
    yaz(c, "    void (*eylem)(%s *, const int64_t *);", m->ad);
    yaz(c, "} %s_Gecis;", m->ad);
    yaz(c, "static const %s_Gecis %s_tablo[] = {", m->ad, m->ad);
    n = 0;
    int ilk[65];
    for (int i = 0; i < m->ndurum; i++) {
        ilk[i] = n;
        for (int j = 0; j < m->durum[i].ng; j++, n++) {
            const Gecis *g = &m->durum[i].g[j];
            int eylem = m->durum[i].cikis || g->eylem || m->durum[g->hedef].giris;
            char *k = g->kosul ? ad("%s_k%d", m->ad, n) : strdup("0");
            char *e = eylem ? ad("%s_e%d", m->ad, n) : strdup("0");
            yaz(c, "    {%s, %s, %s, %s},   /* %s */", olay_adi(m, g->olay), durum_adi(m, g->hedef), k, e, m->durum[i].ad);
        }
    }
    ilk[m->ndurum] = n;
    yaz(c, "};");
    char satir[1024] = "";
    for (int i = 0; i <= m->ndurum; i++) { char b[16]; snprintf(b, sizeof b, "%s%d", i ? ", " : "", ilk[i]); strcat(satir, b); }
    yaz(c, "static const unsigned short %s_ilk[] = {%s};   /* durum i'nin gecisleri: [ilk[i], ilk[i+1]) */", m->ad, satir);
    yaz(c, "");
    yaz(c, "int %s_adim(%s *m, %s_Olay o, const int64_t *p) {", m->ad, m->ad, m->ad);
    yaz(c, "    for (unsigned i = %s_ilk[m->durum]; i < %s_ilk[m->durum + 1]; i++) {", m->ad, m->ad);
    yaz(c, "        const %s_Gecis *g = &%s_tablo[i];", m->ad, m->ad);
    yaz(c, "        if (g->olay != o || (g->kosul && !g->kosul(m, p))) continue;");
    yaz(c, "        if (g->eylem) g->eylem(m, p);");
    yaz(c, "        m->durum = (%s_Durum)g->hedef;", m->ad);
    yaz(c, "        return 1;");
    yaz(c, "    }");
    yaz(c, "    return 0;");
    yaz(c, "}");
    yaz(c, "");
}

/* ---- mesajlar: yapi, kodlayici, cozucu ---- */
static void mesaj_baslik(Yazici *h) {
    if (!D->nmesaj) return;
    yaz(h, "/* ---- mesajlar (tel bicimi: 1 bayt kod, sonra alanlar, %s) ---- */", D->buyuk_uclu ? "buyuk uclu (ag sirasi)" : "kucuk uclu");
    yaz(h, "enum { PROT_KISA = -1, PROT_SABIT = -2, PROT_UZUN = -3, PROT_KOD = -4 };   /* hata kodlari */");
    for (int i = 0; i < D->nmesaj; i++) {
        const Mesaj *ms = &D->mesaj[i];
        yaz(h, "#define %s_KOD %d", ms->ad, ms->kod);
        yaz(h, "typedef struct {");
        for (int j = 0; j < ms->nalan; j++) {
            const Alan *a = &ms->alan[j];
            if (a->dizi > 0) yaz(h, "    %s %s[%d];", ctip(a->tip), a->ad, a->dizi);
            else if (a->dizi < 0) yaz(h, "    %s %s[%d];   /* gecerli eleman sayisi: %s */", ctip(a->tip), a->ad, a->en_cok, a->uzunluk_ad);
            else yaz(h, "    %s %s;%s", ctip(a->tip), a->ad, a->sabit_var ? "   /* sabit */" : "");
        }
        yaz(h, "} %s;", ms->ad);
        yaz(h, "int %s_coz(const uint8_t *b, size_t n, %s *m);        /* okunan bayt ya da < 0 */", ms->ad, ms->ad);
        yaz(h, "int %s_yaz(const %s *m, uint8_t *b, size_t n);        /* yazilan bayt ya da < 0 */", ms->ad, ms->ad);
    }
    yaz(h, "typedef struct {");
    yaz(h, "    uint8_t kod;");
    yaz(h, "    union {");
    for (int i = 0; i < D->nmesaj; i++) yaz(h, "        %s %s;", D->mesaj[i].ad, D->mesaj[i].ad);
    yaz(h, "    } u;");
    yaz(h, "} Paket;");
    yaz(h, "int paket_coz(const uint8_t *b, size_t n, Paket *pk);    /* ilk bayttaki koda gore */");
    yaz(h, "");
}

static void mesaj_c(Yazici *c) {
    const char *uc = D->buyuk_uclu ? "b" : "k";
    for (int i = 0; i < D->nmesaj; i++) {
        const Mesaj *ms = &D->mesaj[i];
        /* cozucu */
        yaz(c, "int %s_coz(const uint8_t *b, size_t n, %s *m) {", ms->ad, ms->ad);
        c->girinti++;
        yaz(c, "size_t i = 0;");
        yaz(c, "if (n < 1) return PROT_KISA;");
        yaz(c, "if (b[i++] != %s_KOD) return PROT_KOD;", ms->ad);
        for (int j = 0; j < ms->nalan; j++) {
            const Alan *a = &ms->alan[j];
            int bt = alan_boyutu(a->tip);
            if (a->dizi == 0) {
                yaz(c, "if (n - i < %d) return PROT_KISA;", bt);
                yaz(c, "m->%s = (%s)prot_oku%d%s(b + i); i += %d;", a->ad, ctip(a->tip), bt * 8, uc, bt);
                if (a->sabit_var) yaz(c, "if (m->%s != (%s)%lld) return PROT_SABIT;", a->ad, ctip(a->tip), a->sabit);
            } else {
                char *say = a->dizi > 0 ? ad("%d", a->dizi) : ad("m->%s", a->uzunluk_ad);
                if (a->dizi < 0) yaz(c, "if (%s > %d) return PROT_UZUN;", say, a->en_cok);
                yaz(c, "if ((n - i) / %d < (size_t)%s) return PROT_KISA;", bt, say);
                yaz(c, "for (size_t k = 0; k < (size_t)%s; k++, i += %d) m->%s[k] = (%s)prot_oku%d%s(b + i);", say, bt, a->ad, ctip(a->tip), bt * 8, uc);
            }
        }
        yaz(c, "return (int)i;");
        c->girinti--;
        yaz(c, "}");
        /* kodlayici */
        yaz(c, "int %s_yaz(const %s *m, uint8_t *b, size_t n) {", ms->ad, ms->ad);
        c->girinti++;
        yaz(c, "size_t i = 0;");
        yaz(c, "if (n < 1) return PROT_KISA;");
        yaz(c, "b[i++] = %s_KOD;", ms->ad);
        for (int j = 0; j < ms->nalan; j++) {
            const Alan *a = &ms->alan[j];
            int bt = alan_boyutu(a->tip);
            if (a->dizi == 0) {
                yaz(c, "if (n - i < %d) return PROT_KISA;", bt);
                if (a->sabit_var) yaz(c, "prot_yaz%d%s(b + i, (uint%d_t)%lld); i += %d;", bt * 8, uc, bt * 8, a->sabit, bt);
                else yaz(c, "prot_yaz%d%s(b + i, (uint%d_t)m->%s); i += %d;", bt * 8, uc, bt * 8, a->ad, bt);
            } else {
                char *say = a->dizi > 0 ? ad("%d", a->dizi) : ad("m->%s", a->uzunluk_ad);
                if (a->dizi < 0) yaz(c, "if (%s > %d) return PROT_UZUN;", say, a->en_cok);
                yaz(c, "if ((n - i) / %d < (size_t)%s) return PROT_KISA;", bt, say);
                yaz(c, "for (size_t k = 0; k < (size_t)%s; k++, i += %d) prot_yaz%d%s(b + i, (uint%d_t)m->%s[k]);", say, bt, bt * 8, uc, bt * 8, a->ad);
            }
        }
        yaz(c, "return (int)i;");
        c->girinti--;
        yaz(c, "}");
        yaz(c, "");
    }
    yaz(c, "int paket_coz(const uint8_t *b, size_t n, Paket *pk) {");
    yaz(c, "    if (n < 1) return PROT_KISA;");
    yaz(c, "    pk->kod = b[0];");
    yaz(c, "    switch (b[0]) {");
    for (int i = 0; i < D->nmesaj; i++)
        yaz(c, "    case %s_KOD: return %s_coz(b, n, &pk->u.%s);", D->mesaj[i].ad, D->mesaj[i].ad, D->mesaj[i].ad);
    yaz(c, "    default: return PROT_KOD;");
    yaz(c, "    }");
    yaz(c, "}");
    yaz(c, "");
}

/* bir paketi, mesaj olaylari olan makineye ver: alanlar parametre olur */
static void makine_mesaj(Yazici *c, const Makine *m) {
    int var = 0;
    for (int i = 0; i < m->nolay; i++) var |= m->olay[i].mesaj >= 0;
    if (!var) return;
    yaz(c, "int %s_mesaj(%s *m, const Paket *pk) {", m->ad, m->ad);
    c->girinti++;
    yaz(c, "int64_t p[16];");
    yaz(c, "switch (pk->kod) {");
    for (int i = 0; i < m->nolay; i++) {
        const Olay *o = &m->olay[i];
        if (o->mesaj < 0) continue;
        const Mesaj *ms = &D->mesaj[o->mesaj];
        yaz(c, "case %s_KOD:", ms->ad);
        for (int k = 0; k < o->nparam; k++) yaz(c, "    p[%d] = (int64_t)pk->u.%s.%s;", k, ms->ad, o->param[k]);
        yaz(c, "    return %s_adim(m, %s, p);", m->ad, olay_adi(m, i));
    }
    yaz(c, "default: return 0;");
    yaz(c, "}");
    c->girinti--;
    yaz(c, "}");
    yaz(c, "");
}

/* ---- baslikta satir ici yardimcilar: tanimli aritmetik ve bayt sirasi ---- */
static void yardimcilar(Yazici *h) {
    yaz(h, "#ifndef PROT_YAZDIR");
    yaz(h, "#define PROT_YAZDIR printf   /* yaz eylemleri; testler sessizlestirmek icin degistirebilir */");
    yaz(h, "#endif");
    yaz(h, "/* tanimli aritmetik: 64 bit, ikiler tumleyeninde sarma, x / 0 = 0 (DSL'in anlami, Ders 18.5) */");
    yaz(h, "static inline int64_t prot_topla(int64_t a, int64_t b) { return (int64_t)((uint64_t)a + (uint64_t)b); }");
    yaz(h, "static inline int64_t prot_cikar(int64_t a, int64_t b) { return (int64_t)((uint64_t)a - (uint64_t)b); }");
    yaz(h, "static inline int64_t prot_carp(int64_t a, int64_t b) { return (int64_t)((uint64_t)a * (uint64_t)b); }");
    yaz(h, "static inline int64_t prot_eksi(int64_t a) { return (int64_t)(0 - (uint64_t)a); }");
    yaz(h, "static inline int64_t prot_bol(int64_t a, int64_t b) { return b == 0 ? 0 : b == -1 ? prot_eksi(a) : a / b; }");
    yaz(h, "static inline int64_t prot_kalan(int64_t a, int64_t b) { return b == 0 || b == -1 ? 0 : a %% b; }");
    if (!D->nmesaj) { yaz(h, ""); return; }
    yaz(h, "/* bayt sirasi: hizalanmamis okuma/yazma, makinenin kendi sirasindan bagimsiz (Faz 3) */");
    const char *uc = D->buyuk_uclu ? "b" : "k";
    for (int bit = 8; bit <= 64; bit *= 2) {
        int n = bit / 8;
        char oku[512] = "", yz[512] = "";
        for (int i = 0; i < n; i++) {
            int kay = D->buyuk_uclu ? (n - 1 - i) * 8 : i * 8;
            char b[96];
            snprintf(b, sizeof b, "%s(uint%d_t)p[%d] << %d", i ? " | " : "", bit, i, kay);
            strcat(oku, b);
            snprintf(b, sizeof b, " p[%d] = (uint8_t)(x >> %d);", i, kay);
            strcat(yz, b);
        }
        yaz(h, "static inline uint%d_t prot_oku%d%s(const uint8_t *p) { return %s; }", bit, bit, uc, oku);
        yaz(h, "static inline void prot_yaz%d%s(uint8_t *p, uint%d_t x) {%s }", bit, uc, bit, yz);
    }
    yaz(h, "");
}

void c_uret(const Dosya *d, FILE *hf, FILE *cf, const char *taban, Secenek s) {
    sec = s; D = d;
    char *hadi = ad("%s.h", taban), *cadi = ad("%s.c", taban);
    Yazici h = {hf, 0, 0, hadi}, c = {cf, 0, 0, cadi};
    char koruma[128]; int k = 0;
    for (const char *q = taban; *q && k < 120; q++) {
        char ch = *q;
        if (ch == '/' || ch == '.') { k = 0; continue; }       /* yalniz dosya adi */
        koruma[k++] = (ch >= 'a' && ch <= 'z') ? ch - 32 : ch;
    }
    koruma[k] = 0;
    yaz(&h, "/* %s.h: %s dosyasindan prot ile uretildi; elle degistirmeyin. */", taban, d->ad);
    yaz(&h, "#ifndef %s_H", koruma);
    yaz(&h, "#define %s_H", koruma);
    yaz(&h, "#include <stddef.h>");
    yaz(&h, "#include <stdint.h>");
    yaz(&h, "");
    yardimcilar(&h);
    mesaj_baslik(&h);
    for (int i = 0; i < d->nmakine; i++) makine_baslik(&h, &d->makine[i]);
    yaz(&h, "#endif");

    const char *kisa = strrchr(hadi, '/');
    yaz(&c, "/* %s.c: %s dosyasindan prot ile uretildi; elle degistirmeyin. */", taban, d->ad);
    yaz(&c, "#include <stdio.h>");
    yaz(&c, "#include \"%s\"", kisa ? kisa + 1 : hadi);
    yaz(&c, "");
    if (d->nmesaj) mesaj_c(&c);
    for (int i = 0; i < d->nmakine; i++) {
        M = &d->makine[i];
        adlar_c(&c, M);
        if (s.tablo) makine_tablo(&c, M); else makine_switch(&c, M);
        makine_mesaj(&c, M);
    }
}
```

</details>

<details>
<summary>uret_test.c</summary>

```c
/* uret_test.c: tanimdan test programi (Ders 18.19, 18.22).
   Mesajlar icin: rastgele degerlerle yaz -> coz gidis-donusu, her kisa onekin reddedilmesi, bozuk sabit alan.
   Makineler icin: referans yorumlayicinin urettigi senaryolar (fark testi): uretilen kod her adimda
   yorumlayiciyla ayni durumda ve ayni degisken degerlerinde olmali. */
#include <stdlib.h>
#include <string.h>
#include "prot.h"

static unsigned long long tohum = 0x9E3779B97F4A7C15ULL;
static unsigned long long rastgele(void) { tohum ^= tohum << 13; tohum ^= tohum >> 7; tohum ^= tohum << 17; return tohum; }

/* ---- mesaj testleri: uretilen C'nin icinde rastgele degerlerle ---- */
static void mesaj_testi(const Dosya *d, FILE *o, const Mesaj *ms) {
    fprintf(o, "static int test_%s(void) {\n", ms->ad);
    fprintf(o, "    int hata = 0;\n");
    fprintf(o, "    for (int t = 0; t < 1000; t++) {\n");
    fprintf(o, "        %s a, b;\n        memset(&a, 0, sizeof a); memset(&b, 0xAA, sizeof b);\n", ms->ad);
    for (int i = 0; i < ms->nalan; i++) {
        const Alan *f = &ms->alan[i];
        if (f->dizi == 0) {
            if (f->sabit_var) fprintf(o, "        a.%s = (%s)%lld;\n", f->ad, ctip(f->tip), f->sabit);
            else {
                int uzunluk_mu = 0;                         /* baska bir alanin uzunlugu ise sinirin icinde tut */
                for (int j = 0; j < ms->nalan; j++)
                    if (ms->alan[j].dizi < 0 && ms->alan[j].uzunluk_no == i) { fprintf(o, "        a.%s = (%s)(rastgele() %% %d);\n", f->ad, ctip(f->tip), ms->alan[j].en_cok + 1); uzunluk_mu = 1; }
                if (!uzunluk_mu) fprintf(o, "        a.%s = (%s)rastgele();\n", f->ad, ctip(f->tip));
            }
        } else {
            char say[64];
            if (f->dizi > 0) snprintf(say, sizeof say, "%d", f->dizi); else snprintf(say, sizeof say, "a.%s", f->uzunluk_ad);
            fprintf(o, "        for (size_t k = 0; k < (size_t)%s; k++) a.%s[k] = (%s)rastgele();\n", say, f->ad, ctip(f->tip));
        }
    }
    fprintf(o, "        uint8_t tampon[%d];\n", 1 + 64 * 32 * 8);
    fprintf(o, "        int n = %s_yaz(&a, tampon, sizeof tampon);\n", ms->ad);
    fprintf(o, "        if (n <= 0 || %s_coz(tampon, (size_t)n, &b) != n) { hata++; continue; }\n", ms->ad);
    for (int i = 0; i < ms->nalan; i++) {
        const Alan *f = &ms->alan[i];
        if (f->dizi == 0) fprintf(o, "        if (a.%s != b.%s) hata++;\n", f->ad, f->ad);
        else {
            char say[64];
            if (f->dizi > 0) snprintf(say, sizeof say, "%d", f->dizi); else snprintf(say, sizeof say, "a.%s", f->uzunluk_ad);
            fprintf(o, "        if (memcmp(a.%s, b.%s, sizeof a.%s[0] * (size_t)%s)) hata++;\n", f->ad, f->ad, f->ad, say);
        }
    }
    fprintf(o, "        for (int k = 0; k < n; k++) if (%s_coz(tampon, (size_t)k, &b) >= 0) hata++;   /* kisa girdi */\n", ms->ad);
    int ofs = 1;                                            /* ilk sabit alani boz */
    for (int i = 0; i < ms->nalan; i++) {
        const Alan *f = &ms->alan[i];
        if (f->dizi) break;
        if (f->sabit_var) { fprintf(o, "        tampon[%d] ^= 0xFF;\n        if (%s_coz(tampon, (size_t)n, &b) != PROT_SABIT) hata++;\n", ofs + alan_boyutu(f->tip) - 1, ms->ad); break; }
        ofs += alan_boyutu(f->tip);
    }
    fprintf(o, "    }\n");
    fprintf(o, "    printf(\"%%-12s 1000 gidis-donus: %%s\\n\", \"%s\", hata ? \"HATA\" : \"tamam\");\n", ms->ad);
    fprintf(o, "    return hata;\n}\n\n");
    (void)d;
}

/* ---- ilginc degerler: modeldeki sabitler ve komsulari (sinir degerleri) ---- */
static long long ilginc[256]; static int nilginc;
static void sabitleri_topla(const Ifade *e) {
    if (!e) return;
    if (e->tur == I_SAYI && nilginc < 250) { ilginc[nilginc++] = e->n - 1; ilginc[nilginc++] = e->n; ilginc[nilginc++] = e->n + 1; }
    if (e->tur == I_IKILI || e->tur == I_TEKLI) { sabitleri_topla(e->a); sabitleri_topla(e->b); }
}
static long long parametre_sec(int akilli) {
    if (akilli && nilginc && rastgele() % 2) return ilginc[rastgele() % nilginc];
    return (long long)(rastgele() % 30) - 5;
}
int test_akilli = 1;                                       /* 0: yalniz rastgele degerler (karsilastirma icin) */

/* ---- makine senaryolari: referans yorumlayici beklenen sonucu hesaplar ---- */
static void makine_testi(const Dosya *d, FILE *o, const Makine *m, int senaryo, int uzunluk) {
    int np = 1;
    for (int i = 0; i < m->nolay; i++) if (m->olay[i].nparam > np) np = m->olay[i].nparam;
    int nv = m->ndeg ? m->ndeg : 1;
    fprintf(o, "typedef struct { int olay; int64_t p[%d]; int durum; int64_t v[%d]; } %s_Adim;\n", np, nv, m->ad);
    fprintf(o, "static const %s_Adim %s_senaryo[%d][%d] = {\n", m->ad, m->ad, senaryo, uzunluk);
    nilginc = 0;
    for (int i = 0; i < m->ndurum; i++)
        for (int j = 0; j < m->durum[i].ng; j++) sabitleri_topla(m->durum[i].g[j].kosul);
    int alindi[64][64] = {{0}}, toplam = 0, kapsanan = 0;  /* hangi gecisler en az bir kez secildi */
    FILE *eski = yaz_cikti;
    yaz_cikti = NULL;                                       /* yorumlayicinin yaz eylemlerini sustur */
    for (int s = 0; s < senaryo; s++) {
        Yapilandirma y;
        ilk_yapilandirma(m, &y);
        fprintf(o, "  {\n");
        for (int a = 0; a < uzunluk; a++) {
            /* aday olaylar dene ve puanla (kapsam yonlendirmeli): 3 yeni bir gecis, 2 yeni gecisi olan bir
               duruma gider, 1 bitis disi bir duruma gider, 0 yok sayilir ya da bitise gider */
            int ol = 0, secilen = -1, once = y.durum, en_iyi = -1;
            long long p[16] = {0};
            for (int deneme = 0; deneme < (test_akilli ? 30 : 1); deneme++) {
                int aday = (int)(rastgele() % m->nolay);
                long long ap[16] = {0};
                for (int k = 0; k < m->olay[aday].nparam; k++) ap[k] = parametre_sec(test_akilli);
                int g = 0, puan = 0;
                for (; g < m->durum[once].ng; g++) {
                    const Gecis *gc = &m->durum[once].g[g];
                    if (gc->olay == aday && (!gc->kosul || ifade_degeri(gc->kosul, y.v, ap))) break;
                }
                if (g < m->durum[once].ng) {
                    int h = m->durum[once].g[g].hedef, yeni_var = 0;
                    for (int j = 0; j < m->durum[h].ng; j++) yeni_var |= !alindi[h][j];
                    puan = !alindi[once][g] ? 3 : yeni_var ? 2 : !m->durum[h].son ? 1 : 0;
                } else g = -1;
                if (puan > en_iyi) { en_iyi = puan; ol = aday; secilen = g; memcpy(p, ap, sizeof p); }
                if (puan == 3) break;
            }
            if (secilen >= 0) alindi[once][secilen] = 1;
            olay_isle(m, &y, ol, p, NULL);
            fprintf(o, "    {%d, {", ol);
            for (int k = 0; k < np; k++) fprintf(o, "%s%lld", k ? ", " : "", p[k]);
            fprintf(o, "}, %d, {", y.durum);
            for (int k = 0; k < nv; k++) fprintf(o, "%s%lld", k ? ", " : "", k < m->ndeg ? y.v[k] : 0LL);
            fprintf(o, "}},\n");
        }
        fprintf(o, "  },\n");
    }
    yaz_cikti = eski;
    for (int i = 0; i < m->ndurum; i++)
        for (int j = 0; j < m->durum[i].ng; j++) { toplam++; kapsanan += alindi[i][j]; }
    fprintf(stderr, "%s: senaryolar %d/%d gecisi kapsiyor\n", m->ad, kapsanan, toplam);
    for (int i = 0; i < m->ndurum; i++)
        for (int j = 0; j < m->durum[i].ng; j++)
            if (!alindi[i][j]) fprintf(stderr, "  kapsanmayan: %s --%s--> %s\n", m->durum[i].ad, m->durum[i].g[j].olay_ad, m->durum[i].g[j].hedef_ad);
    fprintf(o, "};\n");
    fprintf(o, "static int test_%s(void) {\n    int hata = 0;\n", m->ad);
    fprintf(o, "    for (int s = 0; s < %d; s++) {\n        %s m;\n        %s_baslat(&m);\n", senaryo, m->ad, m->ad);
    fprintf(o, "        for (int a = 0; a < %d; a++) {\n", uzunluk);
    fprintf(o, "            const %s_Adim *x = &%s_senaryo[s][a];\n", m->ad, m->ad);
    fprintf(o, "            %s_adim(&m, (%s_Olay)x->olay, x->p);\n", m->ad, m->ad);
    fprintf(o, "            int fark = (int)m.durum != x->durum;\n");
    for (int k = 0; k < m->ndeg; k++) fprintf(o, "            fark |= m.v_%s != x->v[%d];\n", m->deg[k].ad, k);
    fprintf(o, "            if (fark) {\n");
    fprintf(o, "                if (!hata) printf(\"  senaryo %%d adim %%d: beklenen %%s, bulunan %%s\\n\", s, a, %s_durum_adlari[x->durum], %s_durum_adlari[m.durum]);\n", m->ad, m->ad);
    fprintf(o, "                hata++;\n                break;\n            }\n        }\n    }\n");
    fprintf(o, "    printf(\"%%-12s %d senaryo x %d olay, referans yorumlayiciyla: %%s\\n\", \"%s\", hata ? \"FARK\" : \"ayni\");\n", senaryo, uzunluk, m->ad);
    fprintf(o, "    return hata;\n}\n\n");
    (void)d;
}

void test_uret(const Dosya *d, FILE *o, const char *taban, int senaryo, int uzunluk) {
    fprintf(o, "/* %s_test.c: %s dosyasindan prot ile uretildi. */\n", taban, d->ad);
    fprintf(o, "#include <stdio.h>\n#include <string.h>\n#include \"%s.h\"\n\n", taban);
    fprintf(o, "static uint64_t tohum = 88172645463325252ULL;\n");
    fprintf(o, "static uint64_t rastgele(void) { tohum ^= tohum << 13; tohum ^= tohum >> 7; tohum ^= tohum << 17; return tohum; }\n\n");
    for (int i = 0; i < d->nmesaj; i++) mesaj_testi(d, o, &d->mesaj[i]);
    for (int i = 0; i < d->nmakine; i++) makine_testi(d, o, &d->makine[i], senaryo, uzunluk);
    fprintf(o, "int main(void) {\n    int hata = 0;\n    (void)rastgele;\n");
    for (int i = 0; i < d->nmesaj; i++) fprintf(o, "    hata += test_%s();\n", d->mesaj[i].ad);
    for (int i = 0; i < d->nmakine; i++) fprintf(o, "    hata += test_%s();\n", d->makine[i].ad);
    fprintf(o, "    printf(hata ? \"BASARISIZ\\n\" : \"tum testler gecti\\n\");\n    return hata != 0;\n}\n");
}
```

</details>

<details>
<summary>uret_belge.c</summary>

```c
/* uret_belge.c: tanimdan belge (Markdown) ve Graphviz cizimi (Ders 18.22). Belge koddan degil ayni
   tanimdan uretildigi icin kodla celisemez. */
#include <stdlib.h>
#include <string.h>
#include "prot.h"

/* ---- ifadeyi DSL sozdiziminde geri yaz (gecis tablosu icin) ---- */
static void ifade_yaz(FILE *o, const Ifade *e, int ust) {
    static const char *opad[] = {"<=", ">=", "==", "!=", "&&", "||", "-"};
    switch (e->tur) {
    case I_SAYI: fprintf(o, "%lld", e->n); return;
    case I_MANTIK: fputs(e->n ? "true" : "false", o); return;
    case I_AD: fputs(e->ad, o); return;
    case I_TEKLI: fputs(e->op == '!' ? "!" : "-", o); ifade_yaz(o, e->a, 9); return;
    case I_IKILI: break;
    }
    int k;
    switch (e->op) {
    case OP_VEYA: k = 1; break; case OP_VE: k = 2; break; case OP_ESIT: case OP_FARK: k = 3; break;
    case '<': case '>': case OP_KE: case OP_BE: k = 4; break; case '+': case '-': k = 5; break; default: k = 6;
    }
    if (k < ust) fputc('(', o);
    ifade_yaz(o, e->a, k);
    if (e->op >= 256) fprintf(o, " %s ", opad[e->op - 256]); else fprintf(o, " %c ", e->op);
    ifade_yaz(o, e->b, k + 1);
    if (k < ust) fputc(')', o);
}
char *ifade_dsl(const Ifade *e) {
    char *s; size_t n;
    FILE *o = open_memstream(&s, &n);
    ifade_yaz(o, e, 0);
    fclose(o);
    return s;
}
static char *tablo_icin(char *s) {              /* Markdown tablosunda '|' hucre ayirici: kacir */
    char *r = malloc(strlen(s) * 2 + 1), *q = r;
    for (; *s; s++) { if (*s == '|') *q++ = '\\'; *q++ = *s; }
    *q = 0;
    return r;
}
static char *eylem_dsl(const Eylem *y) {
    char *s; size_t n;
    FILE *o = open_memstream(&s, &n);
    for (int ilk = 1; y; y = y->sonraki, ilk = 0) {
        if (!ilk) fputs("; ", o);
        if (y->tur == E_ATAMA) fprintf(o, "%s = %s", y->hedef, ifade_dsl(y->e));
        else {
            fprintf(o, "yaz \"%s\"", y->metin);
            for (int i = 0; i < y->narg; i++) fprintf(o, ", %s", ifade_dsl(y->arg[i]));
        }
    }
    fclose(o);
    return s;
}

/* ---- Markdown ---- */
static const char *tipad[] = {"u8", "u16", "u32", "u64", "i8", "i16", "i32", "i64"};
void belge_uret(const Dosya *d, FILE *o) {
    fprintf(o, "# %s\n\n", d->ad);
    fprintf(o, "Bu belge `%s` tanimindan `prot belge` ile uretildi.\n\n", d->ad);
    if (d->nmesaj) {
        fprintf(o, "## Mesajlar\n\nTel bicimi: once 1 baytlik mesaj kodu, sonra alanlar bosluksuz art arda; cok baytli sayilar %s.\n\n",
                d->buyuk_uclu ? "buyuk uclu (ag sirasi)" : "kucuk uclu");
        for (int i = 0; i < d->nmesaj; i++) {
            const Mesaj *ms = &d->mesaj[i];
            fprintf(o, "### %s (kod %d)\n\n| Konum | Alan | Tip | Bayt | Not |\n| --- | --- | --- | --- | --- |\n", ms->ad, ms->kod);
            fprintf(o, "| 0 | (kod) | u8 | 1 | `%d` |\n", ms->kod);
            int ofs = 1, en_az = 1, en_cok = 1, degisken = 0;
            for (int j = 0; j < ms->nalan; j++) {
                const Alan *a = &ms->alan[j];
                int b = alan_boyutu(a->tip);
                char konum[32], bayt[48], not_[96] = "";
                if (degisken) snprintf(konum, sizeof konum, "degisken"); else snprintf(konum, sizeof konum, "%d", ofs);
                if (a->dizi > 0) { snprintf(bayt, sizeof bayt, "%d", b * a->dizi); ofs += b * a->dizi; en_az += b * a->dizi; en_cok += b * a->dizi; }
                else if (a->dizi < 0) {
                    snprintf(bayt, sizeof bayt, "%d x `%s` (en cok %d)", b, a->uzunluk_ad, b * a->en_cok);
                    snprintf(not_, sizeof not_, "eleman sayisi `%s` alaninda, en cok %d", a->uzunluk_ad, a->en_cok);
                    en_cok += b * a->en_cok; degisken = 1;
                } else { snprintf(bayt, sizeof bayt, "%d", b); ofs += b; en_az += b; en_cok += b; }
                if (a->sabit_var) snprintf(not_, sizeof not_, "her zaman `%lld` (0x%llX)", a->sabit, (unsigned long long)a->sabit);
                char tip[32];
                if (a->dizi > 0) snprintf(tip, sizeof tip, "%s[%d]", tipad[a->tip], a->dizi);
                else if (a->dizi < 0) snprintf(tip, sizeof tip, "%s[]", tipad[a->tip]);
                else snprintf(tip, sizeof tip, "%s", tipad[a->tip]);
                fprintf(o, "| %s | `%s` | %s | %s | %s |\n", konum, a->ad, tip, bayt, not_);
            }
            if (en_az == en_cok) fprintf(o, "\nToplam %d bayt.\n\n", en_az);
            else fprintf(o, "\nToplam %d ile %d bayt arasi.\n\n", en_az, en_cok);
        }
    }
    for (int i = 0; i < d->nmakine; i++) {
        const Makine *m = &d->makine[i];
        fprintf(o, "## Makine %s\n\n", m->ad);
        fprintf(o, "%d durum, %d olay. Baslangic durumu `%s`.", m->ndurum, m->nolay, m->durum[m->baslangic].ad);
        if (m->ndeg) {
            fprintf(o, " Degiskenler:");
            for (int k = 0; k < m->ndeg; k++) fprintf(o, "%s `%s` (ilk %lld)", k ? "," : "", m->deg[k].ad, m->deg[k].ilk);
            fputc('.', o);
        }
        fprintf(o, "\n\n| Durum | Olay | Kosul | Hedef | Eylemler |\n| --- | --- | --- | --- | --- |\n");
        for (int j = 0; j < m->ndurum; j++) {
            const Durum *dr = &m->durum[j];
            for (int k = 0; k < dr->ng; k++) {
                const Gecis *g = &dr->g[k];
                const Olay *ol = &m->olay[g->olay];
                fprintf(o, "| %s | `%s", k ? "" : dr->ad, ol->ad);
                if (ol->nparam) {
                    fputc('(', o);
                    for (int p = 0; p < ol->nparam; p++) fprintf(o, "%s%s", p ? ", " : "", ol->param[p]);
                    fputc(')', o);
                }
                fprintf(o, "` | %s%s%s | %s | %s |\n", g->kosul ? "`" : "", g->kosul ? tablo_icin(ifade_dsl(g->kosul)) : "", g->kosul ? "`" : "",
                        m->durum[g->hedef].ad, g->eylem ? tablo_icin(eylem_dsl(g->eylem)) : "");
            }
            if (!dr->ng) fprintf(o, "| %s | | | | %s |\n", dr->ad, dr->son ? "(son durum)" : "");
        }
        fprintf(o, "\nTabloda olmayan (durum, olay) ciftlerinde olay yok sayilir.\n\n");
    }
}

/* ---- Graphviz ---- */
void dot_uret(const Makine *m, FILE *o) {
    fprintf(o, "digraph %s {\n  rankdir=LR;\n  node [shape=box, style=rounded, fontname=\"Helvetica\"];\n  edge [fontname=\"Helvetica\", fontsize=10];\n", m->ad);
    fprintf(o, "  bas [shape=point];\n  bas -> %s;\n", m->durum[m->baslangic].ad);
    for (int i = 0; i < m->ndurum; i++)
        if (m->durum[i].son) fprintf(o, "  %s [peripheries=2];\n", m->durum[i].ad);
    for (int i = 0; i < m->ndurum; i++)
        for (int j = 0; j < m->durum[i].ng; j++) {
            const Gecis *g = &m->durum[i].g[j];
            fprintf(o, "  %s -> %s [label=\"%s", m->durum[i].ad, m->durum[g->hedef].ad, m->olay[g->olay].ad);
            if (g->kosul) {
                fputs(" [", o);
                for (const char *q = ifade_dsl(g->kosul); *q; q++) { if (*q == '"') fputc('\\', o); fputc(*q, o); }
                fputc(']', o);
            }
            fputs("\"];\n", o);
        }
    fprintf(o, "}\n");
}
```

</details>

<details>
<summary>main.c</summary>

```c
/* main.c: prot surucusu.
   prot denetle dosya.prot
   prot calistir dosya.prot "olay arg; olay; ..." [-iz]   referans yorumlayici
   prot c dosya.prot taban [-tablo] [-satir] [-naif] [-ham]  taban.h ve taban.c uret
   prot test dosya.prot taban [-senaryo=N] [-uzunluk=L]     taban_test.c uret
   prot belge dosya.prot                                     Markdown belge
   prot dot dosya.prot                                       Graphviz cizimi */
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include "prot.h"

static char *dosya_oku(const char *ad) {
    FILE *f = fopen(ad, "rb");
    if (!f) { perror(ad); exit(2); }
    fseek(f, 0, SEEK_END); long n = ftell(f); rewind(f);
    char *s = malloc(n + 1);
    s[fread(s, 1, n, f)] = 0;
    fclose(f);
    return s;
}
static FILE *ac(const char *ad) { FILE *f = fopen(ad, "w"); if (!f) { perror(ad); exit(2); } return f; }

int main(int argc, char **argv) {
    if (argc < 3) { fprintf(stderr, "kullanim: prot (denetle|calistir|c|test|belge|dot) dosya.prot ...\n"); return 2; }
    const char *kip = argv[1];
    static Dosya d;
    d.ad = argv[2];
    d.metin = dosya_oku(argv[2]);
    yaz_cikti = stdout;
    kaynak_ayarla(d.ad, d.metin);
    ayristir(&d);
    if (!hata_sayisi) denetle(&d);
    if (hata_sayisi) {
        fprintf(stderr, "%d hata\n", hata_sayisi);
        return 1;
    }
    Secenek s = {0};
    int senaryo = 20, uzunluk = 50, iz = 0;
    for (int i = 3; i < argc; i++) {
        if (!strcmp(argv[i], "-tablo")) s.tablo = 1;
        else if (!strcmp(argv[i], "-satir")) s.satir_yonergesi = 1;
        else if (!strcmp(argv[i], "-naif")) s.naif = 1;
        else if (!strcmp(argv[i], "-ham")) s.ham = 1;
        else if (!strcmp(argv[i], "-iz")) iz = 1;
        else if (!strcmp(argv[i], "-rastgele")) test_akilli = 0;
        else if (!strncmp(argv[i], "-senaryo=", 9)) senaryo = atoi(argv[i] + 9);
        else if (!strncmp(argv[i], "-uzunluk=", 9)) uzunluk = atoi(argv[i] + 9);
    }
    if (!strcmp(kip, "denetle")) {
        int nd = 0, ng = 0, no = 0;
        for (int i = 0; i < d.nmakine; i++) {
            nd += d.makine[i].ndurum; no += d.makine[i].nolay;
            for (int j = 0; j < d.makine[i].ndurum; j++) ng += d.makine[i].durum[j].ng;
        }
        printf("%s: %d mesaj, %d makine (%d durum, %d olay, %d gecis), %d uyari\n", d.ad, d.nmesaj, d.nmakine, nd, no, ng, uyari_sayisi);
    } else if (!strcmp(kip, "calistir")) {
        if (!d.nmakine) { fprintf(stderr, "makine yok\n"); return 2; }
        calistir(&d, argc > 3 && argv[3][0] != '-' ? argv[3] : "", iz);
    } else if (!strcmp(kip, "c") && argc > 3) {
        char h[512], c[512];
        snprintf(h, sizeof h, "%s.h", argv[3]); snprintf(c, sizeof c, "%s.c", argv[3]);
        FILE *hf = ac(h), *cf = ac(c);
        c_uret(&d, hf, cf, argv[3], s);
        fclose(hf); fclose(cf);
    } else if (!strcmp(kip, "test") && argc > 3) {
        char t[512];
        snprintf(t, sizeof t, "%s_test.c", argv[3]);
        FILE *f = ac(t);
        const char *taban = strrchr(argv[3], '/');
        test_uret(&d, f, taban ? taban + 1 : argv[3], senaryo, uzunluk);
        fclose(f);
    } else if (!strcmp(kip, "hiz")) {                  /* referans yorumlayicinin hizi (Ders 18.6) */
        long n = argc > 3 ? atol(argv[3]) : 1000000;
        const Makine *m = &d.makine[0];
        int *ol = malloc(n * sizeof *ol);
        long long (*pr)[4] = malloc(n * sizeof *pr);
        unsigned long long t = 0x2545F4914F6CDD1DULL;  /* uretilen kodun olcum surucusuyle ayni dizi */
        for (long i = 0; i < n; i++) {
            t ^= t << 13; t ^= t >> 7; t ^= t << 17; ol[i] = (int)(t % (unsigned)m->nolay);
            for (int k = 0; k < 4; k++) { t ^= t << 13; t ^= t >> 7; t ^= t << 17; pr[i][k] = (long long)(t % 30) - 5; }
        }
        yaz_cikti = NULL;
        Yapilandirma y;
        double en = 1e9; long gecis = 0;
        for (int tur = 0; tur < 5; tur++) {
            struct timespec a, b;
            clock_gettime(CLOCK_MONOTONIC, &a);
            ilk_yapilandirma(m, &y);
            gecis = 0;
            for (long i = 0; i < n; i++) gecis += olay_isle(m, &y, ol[i], pr[i], NULL);
            clock_gettime(CLOCK_MONOTONIC, &b);
            double s = ((b.tv_sec - a.tv_sec) + (b.tv_nsec - a.tv_nsec) * 1e-9) / n * 1e9;
            if (s < en) en = s;
        }
        printf("yorumlayici: %ld olay, %ld gecis, son durum %s, olay basina %.1f ns\n", n, gecis, m->durum[y.durum].ad, en);
    } else if (!strcmp(kip, "belge")) belge_uret(&d, stdout);
    else if (!strcmp(kip, "dot")) { for (int i = 0; i < d.nmakine; i++) dot_uret(&d.makine[i], stdout); }
    else { fprintf(stderr, "bilinmeyen kip %s\n", kip); return 2; }
    return 0;
}
```

</details>

<details>
<summary>Makefile</summary>

```make
CFLAGS = -std=c11 -O2 -Wall -Wextra -D_GNU_SOURCE
KAYNAK = main.c sozcuk.c ayristir.c denetle.c yorumla.c uret_c.c uret_test.c uret_belge.c
prot: $(KAYNAK) prot.h
	cc $(CFLAGS) -o prot $(KAYNAK)
```

</details>
