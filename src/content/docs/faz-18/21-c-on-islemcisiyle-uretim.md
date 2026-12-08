---
title: "18.21 C ön işlemcisiyle üretim"
description: "C'nin kendi kod üreticisi: X-makrolarla tek bir listeden enum, ad tablosu, switch, sayaç ve yapı üretmek; ön işlemcinin açtığı kod; çakışan kodların derleyici tarafından bedavaya yakalanması; ## ve # işleçleri ve iki katmanlı makro hilesi; bir mesaj yapısının alanlarını X-makroyla paketlemek ve makinenin bayt sırasının sızması; ön işlemcinin sınırları: döngü, koşul, hesap ve hata mesajları; ne zaman X-makro, ne zaman ayrı bir üretici."
---

Bu fazın her üreticisi ayrı bir program: bir DSL dosyasını okuyup C yazıyor. C'nin ise 1970'lerden beri kendi içinde bir kod üreticisi var: **ön işlemci**. Makrolar metni metne çeviriyor; Ders 18.2'de bir iç DSL kurmak, Ders 18.9'da adları gensym ile üretmek için kullandık. Bu ders ön işlemcinin en kullanışlı üretim kalıbını anlatıyor: **X-makrolar**. Tek bir listeyi birden çok kez farklı biçimlerde açarak, bu fazın Ders 18.22'de vardığı hedefe ("tek tanımdan birden çok çıktı") hiçbir ek araç olmadan bir ölçüde ulaşmak. Linux çekirdeği, LLVM (`.def` dosyaları), SQLite ve birçok gömülü proje bu kalıbı yoğun biçimde kullanıyor.

---

## 1. Problem: aynı listenin dört kopyası

Bir hata kodu listesi düşünelim. C'de genellikle dört yerde yazılıyor: bir `enum`, kodları metinlere çeviren bir dizi ya da `switch`, belki bir sayaç ve bir "bütün hatalar" listesi. Biri eklenince dördü de güncellenmeli; biri unutulunca kod derleniyor ama yanlış çalışıyor (yeni hata kodu "bilinmeyen hata" olarak yazılıyor). Ders 18.3'teki ortaklık/değişkenlik diliyle: liste **değişken**, onu kullanan dört yapı **ortak**.

## 2. X-makro

Liste bir kez, bir makronun argümanı olarak yazılıyor; her satır bir `X(...)` çağrısı ve `X` henüz tanımlı değil:

```c
/* xmakro.c: X-makrolarla tek kaynaktan enum, ad tablosu, switch ve yapi uretimi (Ders 18.21) */
#include <stdio.h>
#include <stdint.h>
#include <string.h>

/* ---- tek kaynak: her satir bir hata (ad, kod, aciklama) ---- */
#define HATALAR(X)                                   \
    X(TAMAM,        0, "basarili")                   \
    X(BULUNAMADI,   2, "dosya bulunamadi")           \
    X(IZIN_YOK,    13, "erisim izni yok")            \
    X(DOLU,        28, "aygitta yer kalmadi")        \
    X(GECERSIZ,    22, "gecersiz arguman")           \
    HATA_EK(X)

#ifdef CAKISMA                                      /* -DCAKISMA: ayni kodu kullanan bir satir ekle */
#define HATA_EK(X) X(YOK,  2, "ayni kod")
#else
#define HATA_EK(X)
#endif

/* 1. enum */
#define X_ENUM(ad, kod, aciklama) HATA_##ad = kod,
typedef enum { HATALAR(X_ENUM) } Hata;

/* 2. ad ve aciklama: switch ile (kodlar ardisik degil) */
#define X_DURUM(ad, kod, aciklama) case HATA_##ad: return #ad ": " aciklama;
static const char *hata_metni(Hata h) {
    switch (h) {
    HATALAR(X_DURUM)
    }
    return "bilinmeyen hata";
}

/* 3. sayac ve hepsinin listesi */
#define X_SAY(ad, kod, aciklama) + 1
enum { HATA_SAYISI = 0 HATALAR(X_SAY) };
#define X_LISTE(ad, kod, aciklama) HATA_##ad,
static const Hata butun_hatalar[] = { HATALAR(X_LISTE) };

/* ---- ikinci kullanim: bir yapinin alanlari (Ders 18.13'teki mesajin elle hali) ---- */
#define OLCUM_ALANLARI(X)          \
    X(uint16_t, istasyon, "%u")    \
    X(int16_t,  sicaklik, "%d")    \
    X(uint8_t,  nem,      "%u")    \
    X(uint32_t, zaman,    "%u")

#define X_ALAN(tip, ad, bicim) tip ad;
typedef struct { OLCUM_ALANLARI(X_ALAN) } Olcum;

#define X_YAZ(tip, ad, bicim) printf("  %-9s = " bicim "\n", #ad, (unsigned)o->ad);
static void olcum_yaz(const Olcum *o) { OLCUM_ALANLARI(X_YAZ) }

#define X_BOYUT(tip, ad, bicim) + sizeof(tip)
enum { OLCUM_TEL_BOYUTU = 0 OLCUM_ALANLARI(X_BOYUT) };   /* bosluksuz tel boyutu */

#define X_PAKETLE(tip, ad, bicim) memcpy(p, &o->ad, sizeof(tip)); p += sizeof(tip);   /* makinenin bayt sirasiyla! */
static size_t olcum_paketle(const Olcum *o, uint8_t *p) { uint8_t *b = p; OLCUM_ALANLARI(X_PAKETLE) return (size_t)(p - b); }

int main(void) {
    printf("%d hata tanimli:\n", HATA_SAYISI);
    for (int i = 0; i < HATA_SAYISI; i++) printf("  %2d  %s\n", butun_hatalar[i], hata_metni(butun_hatalar[i]));
    Olcum o = {7, -12, 65, 1700000000u};
    uint8_t tampon[32];
    size_t n = olcum_paketle(&o, tampon);
    printf("Olcum: sizeof %zu, tel boyutu %d, paketlenen %zu bayt:", sizeof(Olcum), OLCUM_TEL_BOYUTU, n);
    for (size_t i = 0; i < n; i++) printf(" %02x", tampon[i]);
    printf("\n");
    olcum_yaz(&o);
    return 0;
}
```

`HATALAR(X)`'e farklı bir `X` verince liste farklı bir şeye açılıyor:

- `X_ENUM` her satırı `HATA_ad = kod,` yapıyor: bir `enum`.
- `X_DURUM` her satırı `case HATA_ad: return "ad: aciklama";` yapıyor: bir `switch`. `#ad` işleci argümanı bir dizgiye çeviriyor; bitişik dizgileri C derleyicisi birleştiriyor.
- `X_SAY` her satırı `+ 1` yapıyor; `0 HATALAR(X_SAY)` = `0 + 1 + 1 + 1 + 1 + 1`: listenin uzunluğu, derleme zamanında.
- `X_LISTE` bütün kodların bir dizisini kuruyor.

Ön işlemcinin açtığı hali:

```text
$ clang -E -P xmakro.c | grep -A3 "typedef enum"
typedef enum { HATA_TAMAM = 0, HATA_BULUNAMADI = 2, HATA_IZIN_YOK = 13, HATA_DOLU = 28, HATA_GECERSIZ = 22, } Hata;
static const char *hata_metni(Hata h) {
    switch (h) {
    case HATA_TAMAM: return "TAMAM" ": " "basarili"; case HATA_BULUNAMADI: return "BULUNAMADI" ": " "dosya bulunamadi"; case HATA_IZIN_YOK: return "IZIN_YOK" ": " "erisim izni yok"; case HATA_DOLU: return "DOLU" ": " "aygitta yer kalmadi"; case HATA_GECERSIZ: return "GECERSIZ" ": " "gecersiz arguman";
```

(Ön işlemci her açılımı tek satıra koyuyor; okunabilirlik onun işi değil.)

```text
$ ./xmakro
5 hata tanimli:
   0  TAMAM: basarili
   2  BULUNAMADI: dosya bulunamadi
  13  IZIN_YOK: erisim izni yok
  28  DOLU: aygitta yer kalmadi
  22  GECERSIZ: gecersiz arguman
Olcum: sizeof 12, tel boyutu 9, paketlenen 9 bayt: 07 00 f4 ff 41 00 f1 53 65
  istasyon  = 7
  sicaklik  = -12
  nem       = 65
  zaman     = 1700000000
```

Listeye bir satır eklemek dört yapıyı birden güncelliyor; birini unutmak artık mümkün değil.

### Bedava bir denetim

Aynı kodu iki hataya vermek (`-DCAKISMA`, listeye `X(YOK, 2, ...)` ekliyor):

```text
$ clang -DCAKISMA -c xmakro.c
xmakro.c:29:13: error: duplicate case value: 'HATA_BULUNAMADI' and 'HATA_YOK' both equal '2'
1 error generated.
```

`enum` iki aynı değere izin veriyor, ama aynı liste bir `switch`'e de açıldığı için iki `case HATA_...:` aynı değeri alıyor ve C derleyicisi bunu bir hata olarak yakalıyor. Ders 18.2'deki makro DSL'inde de aynı şans eseri denetimi görmüştük; X-makrolarda listeyi bir `switch`'e açmak bu denetimi bilerek elde etmenin yolu. Mesaj ise yine konak dilin dilinde ve satır numarası listenin değil `switch`'in satırını gösteriyor.

## 3. Yapılar ve tel biçimi

Aynı kalıp bir yapının alanlarına da uygulanabiliyor (dosyanın ikinci yarısı): `OLCUM_ALANLARI` listesinden bir `struct`, bir yazdırma fonksiyonu, tel boyutu ve bir paketleme fonksiyonu. Ders 18.13'teki mesaj DSL'inin el yapımı küçük bir hali. Çıktıya yeniden bakalım:

```text
Olcum: sizeof 12, tel boyutu 9, paketlenen 9 bayt: 07 00 f4 ff 41 00 f1 53 65
```

`sizeof(Olcum)` 12 (hizalama boşlukları), tel boyutu 9; bunu X-makro doğru hesapladı. Ama paketlenen baytlar `07 00 f4 ff ...`: `istasyon = 7` **küçük uçlu** yazılmış, çünkü `X_PAKETLE` her alanı `memcpy` ile kopyalıyor ve makinenin bayt sırası tel biçimine sızıyor. Büyük uçlu bir tel biçimi için her tip için ayrı bir dönüşüm gerekiyor: X-makro bir `tip` argümanı alıyor ama ön işlemci bir tipin **genişliğine göre** farklı kod seçemiyor (`#if sizeof(tip) == 2` ön işlemcide çalışmıyor; `sizeof` derleyicinin kavramı). Çözüm, listeye ayrıca bir "kodlayıcı adı" sütunu eklemek (`X(uint16_t, istasyon, "%u", yaz16b)`) ya da C11'in `_Generic`'iyle tipe göre fonksiyon seçmek; ikisi de dili biraz daha karmaşıklaştırıyor. Ders 18.13'teki üreticinin bunu doğal biçimde yapabilmesinin nedeni, tipleri **bilen** bir programın kod yazması.

## 4. Ön işlemcinin araçları ve tuzakları

- **`#x`** (dizgileştirme): argümanı bir dizgi sabitine çeviriyor (`#ad` → `"TAMAM"`).
- **`a##b`** (yapıştırma): iki sözcüğü birleştiriyor (`HATA_##ad` → `HATA_TAMAM`).
- **İki katmanlı makro hilesi:** `#` ve `##` argümanlarını **açmadan** kullanıyor. `BIRLESTIR(gecici_, __COUNTER__)` doğrudan `a##b` olsaydı `gecici___COUNTER__` olurdu; araya bir makro katmanı daha koymak, argümanların önce açılmasını sağlıyor (Ders 18.9'daki `BIRLESTIR_`).
- **Virgüller:** bir makro argümanında parantezsiz virgül bir argüman ayırıcı sayılıyor; `X(std::pair<int, int>, ...)` iki ayrı argümana bölünüyor. Tipleri parantez içine almak ya da `__VA_ARGS__` kullanmak gerekiyor.

## 5. Sınırlar

Ön işlemci bir kod üreticisi olarak bilerek zayıf:

- **Döngü ve özyineleme yok.** Bir makro kendini açamıyor; X-makro "listeyi bir kez dolaş"tan fazlasını yapamıyor (Boost.Preprocessor bunu, sabit derinlikte önceden açılmış makrolarla taklit ediyor: yüzlerce satırlık hilelerle).
- **Hesap yok.** `+ 1` zinciri derleyiciye bir ifade bırakıyor, ön işlemci saymıyor. Bir alanın tel konumunu (önceki alanların boyutlarının toplamı) her alan için ayrı bir sabit olarak üretmek mümkün değil; Ders 18.22'deki belgenin "Konum" sütunu X-makrolarla üretilemez.
- **Analiz yok.** "Bu liste sıralı mı?", "iki satır aynı mı?" gibi sorular ancak açılan kodun C derleyicisi tarafından yakalanmasıyla (yinelenen `case`) dolaylı olarak sorulabiliyor.
- **Tek hedef.** Çıktı C; aynı listeden Markdown ya da bir Graphviz dosyası üretilemiyor (ancak ayrı bir C programı derlenip çalıştırılarak).
- **Hata mesajları ve hata ayıklama.** Hatalar açılmış kodun satırlarında; hata ayıklayıcı makroların içine giremiyor.

Bu sınırlar X-makroların yerini belirliyor: **küçük, düz listeler** (hata kodları, komut adları, IR işlem kodları, yapı alanları) ve **tek bir dilin içinde kalan** çıktılar. Faz 16'daki IR'ın 34 işlem kodu tam böyle bir X-makroyla (`IR_ISLEMLER`) tanımlanmıştı. Liste bir yapı kazanınca (iç içe bloklar, koşullar, ifadeler, türetilmiş değerler), ya da çıktı başka bir dile gidince, bu fazın yolu daha uygun: ayrı bir DSL, ayrı bir üretici.

---

## Alıştırmalar

**1** – `HATALAR` listesinden kodları ardışık olmayan bu `enum` için bir `hata_gecerli_mi(int kod)` fonksiyonu üret. Hangi X açılımı?

**2** – X-makro listesine bir sütun ekleyerek `Olcum`'u büyük uçlu paketleyen bir `X_PAKETLE_B` yaz. Tipe göre doğru dönüşüm nasıl seçilir?

**3** – Bir X-makro listesindeki satırların sırası `enum` değerlerini nasıl etkiliyor? Kodlar açıkça verilmeseydi (`X(TAMAM, "basarili")`) bir satırı listenin ortasına eklemek neyi bozardı?

**4** – LLVM'in `.def` dosyaları ayrı bir dosyaya yazılmış X-makro listeleri (`#include "Instruction.def"`). Listeyi makronun argümanı yerine ayrı bir dosyada tutmanın avantajı ne?

<details>
<summary>Cevaplar</summary>

**1** – `#define X_GECERLI(ad, kod, aciklama) case kod:` ile `switch (kod) { HATALAR(X_GECERLI) return 1; default: return 0; }`. Bütün geçerli kodlar aynı `return 1`'e düşüyor.

**2** – Listeye bir kodlayıcı sütunu: `X(uint16_t, istasyon, "%u", prot_yaz16b)`; `#define X_PAKETLE_B(tip, ad, bicim, yazici) yazici(p, (tip)o->ad); p += sizeof(tip);`. Ya da C11 `_Generic`: `#define YAZ(p, x) _Generic((x), uint16_t: yaz16b, int16_t: yaz16b, uint32_t: yaz32b, uint8_t: yaz8)(p, x)`; işaretli tipleri işaretsiz karşılıklarına dönüştürmeyi unutmamak gerekir.

**3** – Açıkça verilen kodlarla sıra yalnızca çıktıların sırasını (ad listesi, `switch`) etkiler; değerler sabit. Kodlar verilmeseydi `enum` değerleri sıradan gelirdi (0, 1, 2, ...) ve ortaya bir satır eklemek sonraki **bütün** değerleri kaydırırdı: diske yazılmış ya da ağdan gönderilen eski kodlar artık başka hataları gösterirdi. Tel biçimine giden değerler her zaman açıkça verilmeli (Ders 18.13'teki mesaj kodları gibi).

**4** – Aynı liste birden çok dosyada farklı `X` tanımlarıyla `#include` edilebiliyor (her `#include` öncesi `X`'i tanımlayıp sonra `#undef`); liste tek bir makronun içine sığmak zorunda değil (ters bölülerle satır devam ettirmek gerekmiyor), koşullu derleme (`#ifdef`) listenin içinde kullanılabiliyor ve dosya hem okunabilir hem de bir **veri dosyası** gibi başka araçlarla işlenebilir.

</details>

---

## Kaynaklar

- Randy Meyers, "The New C: X Macros", *C/C++ Users Journal* 19(5), 2001.
- ISO/IEC 9899:2018 (C17), §6.10.3 ("Macro replacement"), özellikle §6.10.3.2–3 (`#` ve `##`).
- LLVM kaynak ağacı, `llvm/include/llvm/IR/Instruction.def`.
- Paul Mensonides ve Vesa Karvonen, Boost.Preprocessor belgeleri.
- GCC belgeleri, "The C Preprocessor", bölüm "Macro Pitfalls".

**Sıradaki ders:** Faz projesi. Durum makinesi ve ikili biçim DSL'i: tek bir tanımdan C kodu, test kodu ve belge üreten `prot` aracının tamamı.
