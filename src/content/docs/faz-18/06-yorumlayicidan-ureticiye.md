---
title: "18.6 Yorumlayıcıdan üreticiye"
description: "Aynı DSL için ikinci bir uygulama: makineyi çalıştırmak yerine onu çalıştıran C kodunu üretmek; üreticinin yorumlayıcının her çalışmada tekrarladığı işi bir kez yapması (özelleştirme); üretilen başlık ve kaynak dosyasının yapısı; ifadelerin C'ye çevrilmesi ve tanımlı aritmetik yardımcıları; yorumlayıcı ile üretilen kodun aynı olay dizisiyle ölçülmesi; üretim ve derleme maliyeti ve başa baş noktası."
---

Ders 18.5'teki yorumlayıcı bir makineyi **veri** olarak tutuyor: her olay geldiğinde durumun geçiş listesini dolaşıyor, olayları karşılaştırıyor, koşul ifadelerinin ağaçlarını özyinelemeyle hesaplıyor, eylem listelerini dolaşıyor. Bu işlerin çoğu her olayda **aynı**: makine değişmiyor, yalnızca durum ve değişkenler değişiyor. Bir **kod üreticisi** bu sabit işi bir kez, üretim zamanında yapıyor ve geriye yalnızca değişen kısmı hesaplayan bir program bırakıyor. Bu dersin konusu bu dönüşüm ve bedeli.

---

## 1. Yorumlayıcının her seferinde yaptığı

`olay_isle`'nin bir olay için yaptıkları:

```c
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
```

Bir `jeton(20)` olayı için yorumlayıcı: o anki durumun geçiş dizisini baştan dolaşıyor (`for i`), her geçişin olay numarasını karşılaştırıyor, uyan ilk geçişin koşul ağacını `ifade_degeri` ile dolaşıyor (`bakiye + deger >= 50` için üç düğüm, üç özyinelemeli çağrı, her birinde bir `switch`), sonra eylem listelerini dolaşıp her atamanın ifade ağacını yeniden hesaplıyor. Makinenin yapısına dair bütün kararlar (hangi durumda hangi geçişler var, koşul hangi işlemlerden oluşuyor, hangi değişken nereye yazılıyor) her olayda yeniden veriliyor.

## 2. Üretilen kod

```text
$ prot c turnike.prot turnike
```

Başlık dosyası makinenin **tiplerini** veriyor:

```c
/* ---- makine Turnike ---- */
typedef enum {
    Turnike_D_Kilitli,
    Turnike_D_Acik,
    Turnike_D_Bozuk,
    Turnike_DURUM_SAYISI
} Turnike_Durum;
typedef enum {
    Turnike_O_jeton,
    Turnike_O_gec,
    Turnike_O_ariza,
    Turnike_O_onar,
    Turnike_OLAY_SAYISI
} Turnike_Olay;
typedef struct {
    Turnike_Durum durum;
    int64_t v_bakiye;
    int64_t v_gecen;
} Turnike;
extern const char *const Turnike_durum_adlari[];
extern const char *const Turnike_olay_adlari[];
void Turnike_baslat(Turnike *m);
/* p: olayin parametreleri (yoksa NULL); donus: 1 gecis yapildi, 0 olay yok sayildi */
int Turnike_adim(Turnike *m, Turnike_Olay o, const int64_t *p);

#endif
```

Durumlar ve olaylar birer `enum`; değişkenler bir `struct`'ın alanları (adların önündeki `Turnike_D_`, `Turnike_O_`, `v_` önekleri Ders 18.9'un konusu). Kaynak dosyada `adim` fonksiyonu:

```c
int Turnike_adim(Turnike *m, Turnike_Olay o, const int64_t *p) {
    (void)p;
    switch (m->durum) {
    case Turnike_D_Kilitli:
        switch (o) {
        case Turnike_O_jeton: {
            const int64_t p_deger = p[0]; (void)p_deger;
            if ((prot_topla(m->v_bakiye, p_deger) >= INT64_C(50))) {
                m->v_bakiye = prot_cikar(prot_topla(m->v_bakiye, p_deger), INT64_C(50));
                PROT_YAZDIR("kapi acildi\n");
                m->durum = Turnike_D_Acik;
                return 1;
            }
            m->v_bakiye = prot_topla(m->v_bakiye, p_deger);
            PROT_YAZDIR("bakiye %lld\n", (long long)m->v_bakiye);
            m->durum = Turnike_D_Kilitli;
            return 1;
        }
        case Turnike_O_gec: {
            PROT_YAZDIR("alarm: jetonsuz gecis\n");
            m->durum = Turnike_D_Kilitli;
            return 1;
        }
        case Turnike_O_ariza: {
            PROT_YAZDIR("ariza bildirildi\n");
            m->durum = Turnike_D_Bozuk;
            return 1;
        }
        default: break;
        }
        break;
    case Turnike_D_Acik:
        switch (o) {
        case Turnike_O_gec: {
            m->v_gecen = prot_topla(m->v_gecen, INT64_C(1));
            m->durum = Turnike_D_Kilitli;
            return 1;
        }
        case Turnike_O_jeton: {
            const int64_t p_deger = p[0]; (void)p_deger;
            m->v_bakiye = prot_topla(m->v_bakiye, p_deger);
            PROT_YAZDIR("kapi acildi\n");
            m->durum = Turnike_D_Acik;
            return 1;
        }
        case Turnike_O_ariza: {
            PROT_YAZDIR("ariza bildirildi\n");
            m->durum = Turnike_D_Bozuk;
            return 1;
        }
        default: break;
        }
        break;
    case Turnike_D_Bozuk:
        switch (o) {
        case Turnike_O_onar: {
            m->durum = Turnike_D_Kilitli;
            return 1;
        }
        default: break;
        }
        break;
    default: break;
    }
    return 0;
}
```

Yorumlayıcıdaki her döngü ve her ağaç dolaşması burada ya **kod yapısına** ya da **sabite** dönüştü:

| Yorumlayıcıda (her olayda) | Üretilen kodda |
| --- | --- |
| durumun geçiş dizisini dolaşmak | dış `switch (m->durum)`: bir atlama tablosu |
| geçişin olayını karşılaştırmak | iç `switch (o)` |
| koşul ağacını özyinelemeyle hesaplamak | düz bir C ifadesi: `prot_topla(m->v_bakiye, p_deger) >= INT64_C(50)` |
| değişken adını numarayla `v[no]` dizisinde bulmak | `struct` alanı: sabit bir adres kayması |
| eylem listesini dolaşmak | art arda yazılmış atamalar |
| `giris`/`cikis` eylemlerini hedef duruma göre bulmak | geçişin sonuna doğrudan kopyalanmış eylemler |
| aritmetikte işaretsiz dönüşüm | satır içi yardımcı fonksiyonlar (aşağıda) |

C derleyicisi de üretilen kodun üzerinde kendi işini yapıyor (Faz 16): sabit katlama, yazmaç ataması, `switch`'leri atlama tablolarına çevirmek. Yorumlayıcıda bu optimizasyonların hiçbiri makinenin **kendisine** uygulanamıyordu, çünkü makine bir veriydi.

Üreticinin ifade çevirisi Ders 18.5'teki anlamı koruyor: `+ - * / %` için başlıktaki satır içi yardımcılar kullanılıyor ve bunlar yorumlayıcının `ifade_degeri`'ndeki kuralların aynısı:

```c
static inline int64_t prot_topla(int64_t a, int64_t b) { return (int64_t)((uint64_t)a + (uint64_t)b); }
static inline int64_t prot_cikar(int64_t a, int64_t b) { return (int64_t)((uint64_t)a - (uint64_t)b); }
static inline int64_t prot_carp(int64_t a, int64_t b) { return (int64_t)((uint64_t)a * (uint64_t)b); }
static inline int64_t prot_eksi(int64_t a) { return (int64_t)(0 - (uint64_t)a); }
static inline int64_t prot_bol(int64_t a, int64_t b) { return b == 0 ? 0 : b == -1 ? prot_eksi(a) : a / b; }
static inline int64_t prot_kalan(int64_t a, int64_t b) { return b == 0 || b == -1 ? 0 : a % b; }
```

`(uint64_t)` dönüşümleri hiçbir makine komutu üretmiyor (iki tip aynı bitleri taşıyor); C derleyicisi bunları sıradan bir `add`'e çeviriyor. Tanımsız davranıştan kaçınmanın çalışma zamanı maliyeti sıfır; yalnızca `prot_bol` ve `prot_kalan`'daki karşılaştırmalar birkaç komut ekliyor.

Üreticinin ifade çevirmeni Ders 17.18'deki **katamorfizmanın** bir örneği: ifade ağacının her kurucusu (sayı, ad, ikili işlem) için bir C metni üreten bir katlama:

```c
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
```

## 3. Hız

Aynı olay dizisini (aynı tohumla üretilen 10 milyon rastgele olay) hem yorumlayıcıya hem de üretilen koda veren iki ölçüm programı var. Yorumlayıcının ölçümü `prot hiz` kipinde; üretilen kodunki, üretilen başlığı içeren küçük bir sürücüde:

```c
/* hiz_surucu.c: uretilen makineyi prot'un "hiz" kipiyle ayni olay dizisiyle olcer (Ders 18.6, 18.11).
   MAKINE ve BASLIK derlemede verilir: -DMAKINE=Turnike -DBASLIK='"turnike.h"' */
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include BASLIK
#define B_(a, b) a##b
#define B(a, b) B_(a, b)
int main(int argc, char **argv) {
    long n = argc > 1 ? atol(argv[1]) : 1000000;
    int *ol = malloc(n * sizeof *ol);
    int64_t (*pr)[4] = malloc(n * sizeof *pr);
    unsigned long long t = 0x2545F4914F6CDD1DULL;
    for (long i = 0; i < n; i++) {
        t ^= t << 13; t ^= t >> 7; t ^= t << 17; ol[i] = (int)(t % (unsigned)B(MAKINE, _OLAY_SAYISI));
        for (int k = 0; k < 4; k++) { t ^= t << 13; t ^= t >> 7; t ^= t << 17; pr[i][k] = (int64_t)(t % 30) - 5; }
    }
    MAKINE m;
    double en = 1e9; long gecis = 0;
    for (int tur = 0; tur < 5; tur++) {
        struct timespec a, b;
        clock_gettime(CLOCK_MONOTONIC, &a);
        B(MAKINE, _baslat)(&m);
        gecis = 0;
        for (long i = 0; i < n; i++) gecis += B(MAKINE, _adim)(&m, ol[i], pr[i]);
        clock_gettime(CLOCK_MONOTONIC, &b);
        double s = ((b.tv_sec - a.tv_sec) + (b.tv_nsec - a.tv_nsec) * 1e-9) / n * 1e9;
        if (s < en) en = s;
    }
    printf("uretilen:    %ld olay, %ld gecis, son durum %s, olay basina %.2f ns\n", n, gecis, B(MAKINE, _durum_adlari)[m.durum], en);
    return 0;
}
```

```text
$ python3 basabas.py turnike Turnike
yorumlayici: 10000000 olay, 4996415 gecis, son durum Bozuk, olay basina 11.5 ns
uretilen:    10000000 olay, 4996415 gecis, son durum Bozuk, olay basina 3.79 ns
uretim 4.7 ms + derleme (surucuyle) 146.6 ms = 151.4 ms
olay basina kazanc 7.7 ns: uretim 19.6 milyon olaydan sonra kendini oduyor
$ python3 basabas.py hesap Hesap
yorumlayici: 10000000 olay, 10000000 gecis, son durum E, olay basina 25.0 ns
uretilen:    10000000 olay, 10000000 gecis, son durum E, olay basina 3.96 ns
uretim 4.8 ms + derleme (surucuyle) 148.6 ms = 153.5 ms
olay basina kazanc 21.0 ns: uretim 7.3 milyon olaydan sonra kendini oduyor
```

İki program aynı sayıda geçiş yaptı ve aynı son durumda bitti: üretilen kod bu girdide yorumlayıcıyla aynı şeyi yaptı (Ders 18.19'da bunu sistematik olarak sınayacağız). Hız farkı makinenin yapısına bağlı:

- **Turnike** neredeyse hiç aritmetik yapmıyor; yorumlayıcının işi çoğunlukla geçiş listelerini dolaşmak. Üretilen kod yaklaşık 3 kat hızlı.
- **Hesap**'ın her geçişinde birkaç aritmetik işlem var; yorumlayıcı her biri için ağaç düğümlerini özyinelemeyle dolaşıyor. Üretilen kod 6 kattan fazla hızlı.

Faz 15'teki ağaç yürüyen yorumlayıcı ile bytecode VM arasında da benzer bir fark görmüştük. Üretilen C kodu bunun bir adım ötesi: yorumlama katmanının **tamamen** kaldırılması.

## 4. Maliyet: ne zaman kazandırır?

Üretmenin bedeli, makine her değiştiğinde iki adım: `prot c` (birkaç milisaniye) ve C derleyicisi (on milisaniyelerce; ölçümde bağlamayla birlikte yaklaşık 160 ms). Yukarıdaki betik başa baş noktasını da hesaplıyor: üretilen kodun olay başına kazandırdığı süre, bu sabit maliyeti birkaç milyon ile birkaç on milyon olay arasında geri ödüyor.

Bu sayılar şu kararı veriyor:

- Makine **sık değişiyor** ve **az olay** işliyorsa (bir test aracı, bir tasarım aracında simülasyon) yorumlayıcı daha iyi: değişiklik anında görünür.
- Makine **sabit** ve **çok olay** işliyorsa (bir ağ sunucusunun her bağlantısı, gömülü bir cihazın sürücüsü) üretilen kod daha iyi. Ayrıca üretilen kod yorumlayıcıyı (ayrıştırıcı, denetleyici, AST) programa taşımıyor: gömülü sistemlerde bellek de bir maliyet.
- Bazı sistemler ikisini birden yapıyor: önce yorumla, sık kullanılan kısımları çalışma anında derle (JIT; Faz 20'de tekrar).

## 5. Üretici = özelleştirilmiş yorumlayıcı

Bu dersin asıl fikri bir cümleye sığıyor: **üretici, yorumlayıcının belirli bir programa özelleştirilmiş halini yazıyor.** Yorumlayıcı iki girdi alıyor (makine ve olaylar), üretici birinciyi sabitleyip ikinciyi bekleyen bir program çıkarıyor. Matematikte bu, iki argümanlı bir fonksiyonu ilk argümanında **kısmi değerlendirmek**: $f(x, y)$'den $f_x(y)$'ye. Yoshihiko Futamura 1971'de bunun ötesini gösterdi: yorumlayıcıyı bir programa özelleştiren aracın kendisini yorumlayıcıya özelleştirirsek bir **derleyici** elde ederiz; bu derleyiciyi elle yazmamız gerekmez. Faz 20 tam bu fikir üzerine kurulu: üretici üreten üreticiler.

Bu dersteki üreticiyi elle yazdık; ama yapısı yorumlayıcının yapısını izliyor: yorumlayıcının `switch (e->tur)`'unun her kolu, üreticinin `ifade_c`'sinde bir C metni üreten kola dönüştü. İkisini yan yana okumak, üreticinin doğruluğunu kontrol etmenin de en kolay yolu.

---

## Alıştırmalar

**1** – Yorumlayıcıyı hızlandırmanın üretmeden mümkün olan yolları neler? (İpucu: Faz 15'teki bytecode, Faz 8'deki karma tabloları.) Her biri olay başına süreyi nereye kadar indirebilir?

**2** – `turnike.prot`'a 50 durum daha eklense üretilen kodun boyutu ve hızı nasıl değişir? Yorumlayıcının hızı?

**3** – Üretilen kod `p` parametre dizisini `const int64_t *` olarak alıyor. Her olay için ayrı tipte parametreler alan fonksiyonlar (`Turnike_jeton(Turnike *m, int64_t deger)`) üretmenin artısı ve eksisi ne?

**4** – Başa baş noktası hesabında derleme süresini neden "bağlamayla birlikte" ölçtük? Gerçek bir projede hangi süre önemlidir?

<details>
<summary>Cevaplar</summary>

**1** – Koşul ve eylem ifadelerini Faz 15'teki gibi bytecode'a derleyip bir yığın makinesinde çalıştırmak (özyineleme ve `switch` yükü azalır); her durum için olay numarasından geçiş indisine bir tablo kurmak (geçiş listesini dolaşmak yerine doğrudan atlama). Bunlar yorumlayıcıyı üretilen koda yaklaştırır ama bir dolaylılık katmanı (bytecode dağıtımı) hep kalır; tipik olarak 2–3 kat yavaş kalır.

**2** – Üretilen kodun boyutu durum ve geçiş sayısıyla doğrusal büyür; hız neredeyse değişmez, çünkü `switch` bir atlama tablosuyla O(1). Yorumlayıcının hızı da durum sayısına bağlı değil (o anki durumun geçişlerine bakıyor), ama bir durumdaki geçiş sayısı artarsa her ikisi de yavaşlar: yorumlayıcı listeyi dolaşır, üretilen kod `if` zincirini (aynı olayın birden çok koşullu geçişi) dener.

**3** – Artısı tip güvenliği: yanlış sayıda ya da tipte parametre derleme hatası olur ve çağrı yeri daha okunabilir. Eksisi, olayları bir kuyrukta saklayan ya da ağdan okuyan genel kodun her olay için ayrı bir fonksiyon çağırmak zorunda kalması; bu yüzden ikisi birlikte üretilebilir: tipli sarmalayıcılar ve genel `adim`.

**4** – Üretilen kodun çalışabilmesi için derlenip bağlanması gerekiyor; ölçüm programı bu yüzden bütün adımları içeriyor. Gerçek bir projede önemli olan artımlı derleme süresi: makine değişince yalnızca üretilen dosyanın yeniden derlenmesi ve bağlama (Ders 18.1'deki make örneği).

</details>

---

## Kaynaklar

- Yoshihiko Futamura, "Partial Evaluation of Computation Process—An Approach to a Compiler-Compiler", *Systems, Computers, Controls* 2(5), 1971 (yeniden basım: *Higher-Order and Symbolic Computation* 12, 1999).
- Neil D. Jones, Carsten K. Gomard ve Peter Sestoft, *Partial Evaluation and Automatic Program Generation*, Prentice Hall, 1993, Bölüm 1.
- Martin Fowler, *Domain-Specific Languages*, Addison-Wesley, 2010, Bölüm 8 ("Code Generation") ve 51 ("State Machine").
- Terence Parr, *Language Implementation Patterns*, Pragmatic Bookshelf, 2009, Bölüm 9–10.

**Sıradaki ders:** Şablon tabanlı üretim. Metin şablonlarıyla C üretmek; girinti, kaçış karakterleri ve `printf` biçim dizgisi tuzakları ve küçük bir şablon motorunda çözümleri.
