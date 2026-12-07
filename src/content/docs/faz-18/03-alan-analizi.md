---
title: "18.3 Alan analizi"
description: "Bir DSL yazmadan önce alanı anlamak: örneklerden ortak kavramları ve değişkenlikleri çıkarmak; durum makineleri ve ikili mesaj biçimleri için ortaklık/değişkenlik tablosu; dilin kapsamı ve bilerek dışarıda bırakılanlar; özellik modeli (FODA): zorunlu, seçimli, alternatif ve veya grupları, çapraz kısıtlar; Protokol DSL'inin özellik modeli ve geçerli yapılandırmaların C ile sayılması."
---

Bir DSL'in en zor kısmı ayrıştırıcısı ya da üreticisi değil; **neyi** anlatacağına karar vermek. Dil çok darsa kullanıcılar bir süre sonra ihtiyaçlarını onunla ifade edemiyor ve dilin dışına (elle yazılmış C koduna) kaçıyor; çok genişse Ders 18.1'deki uyarı gerçekleşiyor ve DSL kötü bir genel amaçlı dile dönüşüyor. **Alan analizi** (domain analysis) bu sınırı çizmenin sistematik yolu: bir alandaki somut örneklere bakıp neyin **hep aynı** (ortaklık, commonality), neyin **örnekten örneğe değişen** (değişkenlik, variability) olduğunu çıkarmak. Ortaklıklar dilin iskeleti ya da üreticinin sabit kodu oluyor, değişkenlikler dilin sözdizimi.

---

## 1. Örneklerden başlamak

Bu fazın DSL'i iki alanı kapsıyor: durum makineleri ve ikili mesaj biçimleri. Önce bunları elle yazılmış birkaç örnekte görelim; serinin önceki fazlarında zaten birçoğunu yazdık.

**Durum makineleri:**

- Faz 1'deki trafik lambası ve turnike akış diyagramları: durumlar, olaylar, geçişler.
- Faz 14'teki DFA'lar: durumlar, girdi sembolleri, geçiş fonksiyonu, kabul durumları.
- Faz 15'teki sözcük çözümleyicinin içi: karakter sınıflarına göre durum değiştiren bir döngü.
- Bir ağ oturumu: bağlantı bekleniyor → tanışıldı → kimlik doğrulandı → kapandı; parola denemelerini sayan bir sayaç ve "üç yanlış denemede kapat" kuralı.

**İkili mesaj biçimleri:**

- Faz 3'teki bayt sırası örnekleri; bir IPv4 başlığı (sabit alanlar, büyük uçlu sayılar, uzunluk alanı).
- Faz 4'teki `struct`'ları diske yazma denemesi ve hizalama boşlukları.
- Bir sensörün yolladığı paket: istasyon numarası, sıcaklık, nem, zaman damgası.

## 2. Ortaklık ve değişkenlik

Örnekleri yan yana koyunca şu tablo çıkıyor:

| | Ortak (her örnekte) | Değişken (örnekten örneğe) | DSL'deki karşılığı |
| --- | --- | --- | --- |
| Durum makinesi | sonlu sayıda durum | durumların adları ve sayısı | `durum Ad { ... }` |
| | bir başlangıç durumu | hangisi olduğu | `baslangic` |
| | olaylar | olayların adları, parametreleri | `olay jeton(deger)` |
| | (durum, olay) → hedef | hangi geçişlerin olduğu | `jeton -> Acik;` |
| | | geçişin bir koşula bağlı olup olmadığı | `[bakiye >= 50]` |
| | | makinenin hafızası (sayaçlar) | `degisken deneme = 0;` |
| | | geçişte yapılan iş | `{ deneme = deneme + 1; }` |
| | | duruma girerken/çıkarken yapılan iş | `giris { ... }`, `cikis { ... }` |
| | | bitiş durumu olup olmadığı | `son durum` |
| | işlenmeyen olayda ne olacağı | (bir karar: yok sayılır) | dilin anlamı, Ders 18.5 |
| Mesaj biçimi | bir tür kodu ve alanlar | alanların adları, sırası | `mesaj Ad = kod { ... }` |
| | sabit genişlikte tam sayılar | genişlik ve işaret | `u8`, `u16`, ..., `i64` |
| | | bayt sırası | `sira buyuk;` |
| | | sabit uzunluklu diziler | `u8 ad[8];` |
| | | uzunluğu başka bir alanda olan diziler | `u8 icerik[uzunluk <= 64];` |
| | | her zaman aynı olan alanlar (sihirli sayı, sürüm) | `u32 sihir = 0x50524F54;` |
| | kodlama ve çözme | (üreticinin sabit kodu) | üretilen `_yaz`, `_coz` |

Sol sütun dilin **anlamına** ve üreticinin **sabit kodlarına** gidiyor: her durum makinesi bir `switch` (ya da tablo) ve bir `adim` fonksiyonu; her mesaj bir `struct` ve bir çift kodlayıcı/çözücü. Bunlar DSL kullanıcısının yazmadığı, üreticinin her seferinde aynı biçimde ürettiği kısımlar. Orta sütun ise kullanıcının yazdığı her şey; DSL'in sözdizimi tam bu sütunu ifade edecek kadar zengin olmalı, daha fazlası değil.

Bir satırda karar gerekti: "işlenmeyen olayda ne olacak?" Örneklerin bir kısmı (DFA'lar) bunu hata sayıyor, bir kısmı (turnike) olayı yok sayıyor. Bu bir değişkenlik olabilirdi (makine başına bir seçenek); burada tek bir anlam seçtik ve dili sade tuttuk. Alan analizinin çıktılarından biri de bu tür **kapsam kararları**.

## 3. Kapsam: bilerek dışarıda bırakılanlar

Durum makinesi literatüründe (Harel'in 1987'deki statecharts'ı, UML durum diyagramları) birçok özellik daha var:

- **Hiyerarşik durumlar:** bir durumun içinde alt durumlar; dış durumun geçişleri bütün alt durumlara uygulanıyor.
- **Eşzamanlı bölgeler:** aynı anda birden çok aktif durum.
- **Zamanlayıcılar:** "5 saniye içinde olay gelmezse".
- **Geçmiş durumları:** bir duruma geri dönünce en son alt durumdan devam etmek.

Bunların hepsi alanın gerçek ihtiyaçları ama hepsi dilin anlamını (Ders 18.5) ve üreticiyi (Ders 18.11) karmaşıklaştırıyor. Bu fazda bunları dışarıda bıraktık; zamanlayıcı ihtiyacını bir olayla (`zaman_asimi`) karşılıyoruz: zamanı ölçmek makineyi çağıran kodun işi. İyi bir DSL'in kapsam belgesi "neyi yapmıyoruz" sorusunu açıkça cevaplıyor; aksi halde her yeni kullanıcı bir özellik isteğiyle geliyor ve dil sınırsızca büyüyor.

## 4. Özellik modeli

Değişkenlikleri ve aralarındaki ilişkileri bir ağaç olarak çizmenin standart yolu **özellik modeli** (feature model; Kang ve arkadaşları, FODA, 1990). Her düğüm bir özellik, kenarlar "parçasıdır" ilişkisi; dört tür ilişki var:

- **Zorunlu:** üst özellik seçildiyse bu da seçilir.
- **Seçimli:** seçilebilir ya da seçilmeyebilir.
- **Alternatif grup** (xor): kardeşlerden **tam biri** seçilir.
- **Veya grubu** (or): kardeşlerden **en az biri** seçilir.

Ayrıca ağacın dallarını aşan **çapraz kısıtlar**: "*A* seçilirse *B* de seçilmeli" (gerektirir) ya da "*A* ile *B* birlikte seçilemez" (dışlar).

Protokol DSL'inin (ve onu derleyen aracın) özellik modeli:

```text
Protokol
├── Makine                          (zorunlu)
│   ├── Koşullar                    (seçimli)
│   ├── Değişkenler                 (seçimli)
│   ├── Giriş/çıkış eylemi          (seçimli)
│   └── Hiyerarşik durum            (seçimli; bu fazda gerçeklenmedi)
├── Mesajlar                        (seçimli)
│   ├── Büyük uçlu | Küçük uçlu     (alternatif)
│   └── Değişken uzunluk            (seçimli)
├── Üretim                          (zorunlu)
│   └── switch | tablo              (alternatif)
└── Çıktılar                        (zorunlu)
    └── C kodu, Testler, Belge      (veya)

Kısıtlar: Testler gerektirir C kodu
          Hiyerarşik durum dışlar tablo
```

Bir **yapılandırma**, özelliklerin bir alt kümesi; modelin bütün kurallarına uyan yapılandırmalar geçerli. Kaç tane var? Elle hesaplamak mümkün ama hataya açık; 17 özellik için 2¹⁷ alt kümeyi tek tek denemek ise bilgisayar için önemsiz:

```c
/* ozellik.c: Protokol DSL'inin ozellik modeli ve gecerli yapilandirmalarin kaba kuvvetle sayimi (Ders 18.3).
   Ozellik turleri: ZORUNLU (ust secildiyse secilir), SECIMLI, ALT (kardesleriyle "tam biri"), VEYA ("en az biri"). */
#include <stdio.h>
#include <string.h>

typedef enum { KOK, ZORUNLU, SECIMLI, ALT, VEYA } Tur;
typedef struct { const char *ad; int ust; Tur tur; } Ozellik;
static const Ozellik oz[] = {
    /*  0 */ {"Protokol",            -1, KOK},
    /*  1 */ {"Makine",               0, ZORUNLU},
    /*  2 */ {"Kosullar",             1, SECIMLI},
    /*  3 */ {"Degiskenler",          1, SECIMLI},
    /*  4 */ {"Giris/cikis eylemi",   1, SECIMLI},
    /*  5 */ {"Hiyerarsik durum",     1, SECIMLI},
    /*  6 */ {"Mesajlar",             0, SECIMLI},
    /*  7 */ {"Buyuk uclu",           6, ALT},
    /*  8 */ {"Kucuk uclu",           6, ALT},
    /*  9 */ {"Degisken uzunluk",     6, SECIMLI},
    /* 10 */ {"Uretim",               0, ZORUNLU},
    /* 11 */ {"switch",              10, ALT},
    /* 12 */ {"tablo",               10, ALT},
    /* 13 */ {"Ciktilar",             0, ZORUNLU},
    /* 14 */ {"C kodu",              13, VEYA},
    /* 15 */ {"Testler",             13, VEYA},
    /* 16 */ {"Belge",               13, VEYA},
};
enum { N = sizeof oz / sizeof oz[0] };
/* capraz kisitlar: a secildiyse b secilmeli (gerektirir) ya da secilmemeli (dislar) */
static const struct { int a, b, dislar; const char *neden; } kisit[] = {
    {15, 14, 0, "testler uretilen C kodunu sinar"},
    {5, 12, 1, "hiyerarsik durumlar duz bir gecis tablosuna sigmaz"},
};

static int gecerli(unsigned s, int kisitlarla) {
    #define SEC(i) ((s >> (i)) & 1)
    if (!SEC(0)) return 0;
    for (int i = 1; i < N; i++) {
        int u = oz[i].ust;
        if (SEC(i) && !SEC(u)) return 0;                           /* alt ozellik ustsuz olamaz */
        if (oz[i].tur == ZORUNLU && SEC(u) && !SEC(i)) return 0;
    }
    for (int u = 0; u < N; u++) {                                  /* gruplar */
        if (!SEC(u)) continue;
        int alt = 0, alt_var = 0, veya = 0, veya_var = 0;
        for (int i = 1; i < N; i++) {
            if (oz[i].ust != u) continue;
            if (oz[i].tur == ALT) { alt_var = 1; alt += SEC(i); }
            if (oz[i].tur == VEYA) { veya_var = 1; veya += SEC(i); }
        }
        if (alt_var && alt != 1) return 0;
        if (veya_var && veya < 1) return 0;
    }
    for (size_t k = 0; kisitlarla && k < sizeof kisit / sizeof kisit[0]; k++)
        if (SEC(kisit[k].a) && SEC(kisit[k].b) == kisit[k].dislar) return 0;
    return 1;
}

int main(void) {
    long agac = 0, sayi = 0;
    for (unsigned s = 0; s < 1u << N; s++) { agac += gecerli(s, 0); sayi += gecerli(s, 1); }
    printf("%d ozellik, 2^%d = %u alt kume\n", N, N, 1u << N);
    printf("agac kurallarina uyan yapilandirma: %ld\n", agac);
    printf("capraz kisitlarla birlikte gecerli: %ld\n", sayi);
    return 0;
}
```

```text
$ ./ozellik
17 ozellik, 2^17 = 131072 alt kume
agac kurallarina uyan yapilandirma: 1120
capraz kisitlarla birlikte gecerli: 600
```

Sonucu elle de doğrulayalım. Ağaç kurallarıyla: Makine'nin 4 seçimli alt özelliği 2⁴ = 16 seçenek; Mesajlar ya hiç yok ya da (2 bayt sırası × 2) = 4 seçenekle var: 5; Üretim 2; Çıktılar'ın veya grubu 2³ − 1 = 7. Çarpım 16 · 5 · 2 · 7 = 1120. Kısıtlar: "Testler gerektirir C kodu" veya grubundan {Testler} ve {Testler, Belge}'yi çıkarıyor, 7 → 5; "Hiyerarşik dışlar tablo" Makine × Üretim'in 32 seçeneğinden hiyerarşik ve tablo olan 8'ini çıkarıyor, 32 → 24. Toplam 24 · 5 · 5 = 600.

Bu sayının pratik anlamı var: bir aracın her yapılandırmayı sınaması gerekiyorsa 600 farklı derleme demek. Gerçek ürün aileleri için (Linux çekirdeğinin Kconfig'i on binlerce özellik içeriyor) kaba kuvvet işe yaramıyor; geçerli yapılandırmaları saymak ve aramak için SAT çözücüleri kullanılıyor (Faz 19'da Z3 ile). Aynı model bir DSL'in **sözdizimine** de yön veriyor: alternatif gruplar tek bir seçenek bildirimine (`sira buyuk;` ya da `sira kucuk;`), seçimli özellikler isteğe bağlı sözdizimine (`[kosul]`), veya grupları aracın komut satırı seçeneklerine (`prot c`, `prot test`, `prot belge`) dönüşüyor.

## 5. Alanın sözlüğü

Alan analizinin bir yan ürünü, dilin anahtar kelimelerini oluşturan **sözlük**. Bu fazdaki DSL'in anahtar kelimeleri alanın kendi dilinden geliyor: `makine`, `durum`, `olay`, `baslangic`, `son`, `giris`, `cikis`, `mesaj`, `sira`. Kullanıcının zaten kullandığı kelimeleri seçmek dili öğrenmeyi kolaylaştırıyor; aynı kavrama birden fazla ad vermemek (örneğin hem `durum` hem `state`) ise belirsizliği önlüyor. Bu sözlük Ders 18.4'teki gramerin uç sembolleri olacak.

---

## Alıştırmalar

**1** – Bir otomatik içecek makinesinin (para atılır, ürün seçilir, para üstü verilir, stok biter) davranışını düşün. Ortaklık/değişkenlik tablosundaki hangi satırlar yeterli, hangi ihtiyaçlar karşılanmıyor?

**2** – Özellik modeline "Testler" altına alternatif bir grup ekle: "Rastgele" | "Kapsam yönlendirmeli". Geçerli yapılandırma sayısı ne olur? `ozellik.c` ile doğrula.

**3** – "Kosullar gerektirir Degiskenler" kısıtını eklemek mantıklı mı? Bu DSL'de bir koşul değişken olmadan yazılabilir mi?

**4** – Bir IPv4 başlığını (ilk 20 bayt) bu fazın mesaj diliyle tanımlamaya çalış. Hangi alanlar ifade edilemiyor?

<details>
<summary>Cevaplar</summary>

**1** – Durumlar (bekliyor, para alındı, veriyor, stok yok), olaylar (para atıldı, ürün seçildi), koşullar (bakiye ≥ fiyat), değişkenler (bakiye, stok) ve eylemler yeterli. Karşılanmayanlar: ürün başına ayrı fiyat ve stok (dizi ya da kayıt tipli değişkenler gerekir), zaman aşımı (dışarıdan bir olayla verilebilir), donanıma komut göndermek (eylemlerin `yaz` dışında bir dış çağrı yapabilmesi; bir "çıktı olayı" kavramı).

**2** – Testler seçildiğinde 2 alternatif: Çıktılar'ın veya grubunun Testler içeren 4 yapılandırmasından (kısıtla geriye 2'si kalır: {C, Testler}, {C, Testler, Belge}) her biri ikiye ayrılır. Geçerli Çıktılar seçenekleri 5'ten 3 + 2·2 = 7'ye çıkar, toplam 24 · 5 · 7 = 840. Programa iki satır eklenince aynı sayı çıkar.

**3** – Mantıklı değil: bir koşul yalnızca olayın parametrelerine bakabilir (`Merhaba [surum == 1]`); değişken gerekmez. Kısıt gereksiz yere geçerli yapılandırmaları azaltırdı. Özellik modelindeki kısıtlar dilin gerçek bağımlılıklarını yansıtmalı.

**4** – Sürüm ve başlık uzunluğu aynı baytı paylaşan 4 bitlik iki alan; bayraklar ve parça konumu 3 + 13 bitlik alanlar. Bu dil yalnızca bayt hizalı tam sayıları destekliyor; bit alanları için tipe bir "bit genişliği" kavramı eklenmeli. Ayrıca sağlama toplamı (checksum) bir alanın değerinin diğer alanlardan hesaplanması demek; bu da dilin ifade edemediği bir ilişki.

</details>

---

## Kaynaklar

- Kyo C. Kang, Sholom G. Cohen, James A. Hess, William E. Novak ve A. Spencer Peterson, "Feature-Oriented Domain Analysis (FODA) Feasibility Study", CMU/SEI-90-TR-21, 1990.
- David M. Weiss ve Chi Tau Robert Lai, *Software Product-Line Engineering: A Family-Based Software Development Process*, Addison-Wesley, 1999 (FAST yöntemi, ortaklık ve değişkenlik analizi).
- Krzysztof Czarnecki ve Ulrich W. Eisenecker, *Generative Programming: Methods, Tools, and Applications*, Addison-Wesley, 2000, Bölüm 2 ve 4.
- David Harel, "Statecharts: A Visual Formalism for Complex Systems", *Science of Computer Programming* 8(3), 1987.
- Don Batory, "Feature Models, Grammars, and Propositional Formulas", *SPLC* 2005.

**Sıradaki ders:** DSL sözdizimi tasarımı. Protokol DSL'inin grameri; okunabilirlik kararları; özyinelemeli inişli ayrıştırıcı; satır, sütun ve işaretli hata mesajları, "şunu mu demek istediniz" önerileri, unutulan noktalı virgül ve hata kurtarma.
