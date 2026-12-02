---
title: "13.1 C'de nesne yönelimli tasarım"
description: "Nesne = durum + o durumu koruyan işlemler; C'de bunun üç aracı: opak struct (kapsülleme), kurucu/yıkıcı fonksiyon çifti (nesne ömrü) ve ilk parametre olarak geçirilen nesne pointer'ı (gizli this'in elle hali). Büyüyen bir Dizgi tipi; değişmezin her çıkışta assert ile korunması; yarım kurulmuş nesne bırakmayan kurucu; derleyicinin opak tipe erişimi üç ayrı hatayla engellemesi; yığında yaşayan, alanları görünür ama 'özel' sayılan ikinci bir tasarım ve sınıf düzeyinde ortak durum; ASan ile üç ömür hatası (sızıntı, silinmiş nesne, eski iç pointer)."
---

Faz 13'ün yolu şu: önce nesne yönelimli programlamayı (OOP) **C'de elle** kuracağız, sonra C++'ın aynı şeyi nasıl otomatik yaptığına bakacağız. Böylece her C++ özelliğini gördüğünde arkasında hangi C kodunun durduğunu ve maliyetinin ne olduğunu bileceksin. İlk adım, OOP'nin en temel fikri: **nesne**.

Bir nesne, bir **durum** (alanlar) ve o durumu **tutarlı tutan** işlemlerden oluşuyor. "Tutarlı" sözcüğü önemli: her nesnenin bir **değişmezi** (invariant) var, yani nesne yaşadığı sürece her zaman doğru olması gereken bir kural. Kesirde "payda sıfır değil", tarihte "ay 1 ile 12 arasında". OOP'nin söz verdiği şey bu kuralın **yalnız nesnenin kendi işlemleri** tarafından korunması. Dışarıdaki kod durumu doğrudan değiştiremez.

Bunun C'deki araçlarını Ders 8.1'de soyut veri tipi (ADT) olarak gördük. Bu derste aynı araçlara bir nesne gözüyle, üç kavram üzerinden yeniden bakıyoruz: **kapsülleme**, **nesne ömrü** (kurucu ve yıkıcı) ve **metot çağrısı**.

---

## 1. Kapsülleme: opak struct

Örnek nesnemiz `Dizgi`: sonuna ekleme yapıldıkça büyüyen bir karakter dizisi. Kullanıcının gördüğü her şey başlık dosyasında:

```c
/* dizgi.h: buyuyen karakter dizisi. Kullanici yalnizca bunu gorur. */
#ifndef DIZGI_H
#define DIZGI_H
#include <stddef.h>

typedef struct Dizgi Dizgi;                 /* opak: alanlar burada yok */

Dizgi      *dizgi_yeni(const char *ilk);    /* kurucu: NULL = bellek yok */
void        dizgi_sil(Dizgi *d);            /* yikici: NULL ile de cagrilabilir */

int         dizgi_ekle(Dizgi *d, const char *s);   /* 0 = basarili */
int         dizgi_ekle_kar(Dizgi *d, char c);
size_t      dizgi_uzunluk(const Dizgi *d);
const char *dizgi_cstr(const Dizgi *d);     /* d yasadikca ve degismedikce gecerli */
#endif
```

`struct Dizgi` burada yalnızca **bildiriliyor**, tanımı yok. Bu bir tamamlanmamış tip (Ders 8.1). Alanları sadece uygulama dosyası biliyor:

```c
/* dizgi.c: uygulama. Degismez: v[uz] == '\0' ve uz < kap. */
#include <stdlib.h>
#include <string.h>
#include <assert.h>
#include "dizgi.h"

struct Dizgi {
    char  *v;
    size_t uz, kap;
};

static void dogrula(const Dizgi *d) {       /* degismezi her ciktiginda kontrol et */
    assert(d->v && d->uz < d->kap && d->v[d->uz] == '\0');
}

static int buyut(Dizgi *d, size_t gerek) {  /* gerek: '\0' dahil gereken bayt */
    if (gerek <= d->kap) return 0;
    size_t yeni = d->kap ? d->kap : 8;
    while (yeni < gerek) yeni *= 2;
    char *p = realloc(d->v, yeni);
    if (!p) return -1;                      /* eski tampon hala gecerli: nesne bozulmadi */
    d->v = p; d->kap = yeni;
    return 0;
}

Dizgi *dizgi_yeni(const char *ilk) {
    Dizgi *d = malloc(sizeof *d);
    if (!d) return NULL;
    d->v = NULL; d->uz = 0; d->kap = 0;
    if (buyut(d, 1) != 0) { free(d); return NULL; }   /* yarim kurulmus nesne birakma */
    d->v[0] = '\0';
    if (ilk && dizgi_ekle(d, ilk) != 0) { dizgi_sil(d); return NULL; }
    dogrula(d);
    return d;
}

void dizgi_sil(Dizgi *d) {
    if (!d) return;
    free(d->v);
    free(d);
}

int dizgi_ekle(Dizgi *d, const char *s) {
    size_t n = strlen(s);
    if (buyut(d, d->uz + n + 1) != 0) return -1;
    memcpy(d->v + d->uz, s, n + 1);
    d->uz += n;
    dogrula(d);
    return 0;
}

int dizgi_ekle_kar(Dizgi *d, char c) {
    char t[2] = { c, '\0' };
    return dizgi_ekle(d, t);
}

size_t dizgi_uzunluk(const Dizgi *d) { return d->uz; }
const char *dizgi_cstr(const Dizgi *d) { return d->v; }
```

Değişmez iki parçalı: tampon her zaman `'\0'` ile bitiyor (yani `dizgi_cstr` her an geçerli bir C string'i döndürüyor) ve uzunluk kapasiteden küçük. `dogrula`, durumu değiştiren her fonksiyonun **sonunda** çağrılıyor. `-DNDEBUG` ile derlenince `assert` kayboluyor ve maliyeti sıfıra iniyor. Geliştirirken açık tutmak, değişmezi bozan bir hatayı hatanın yapıldığı yerde yakalatıyor, sonradan başka bir yerde değil.

`buyut`'ta bir incelik var: `realloc` başarısız olursa eski tamponu serbest bırakmıyor. `d->v`'yi ancak başarıdan sonra değiştirdiğimiz için **başarısız bir işlem nesneyi bozmuyor**: `dizgi_ekle` `-1` döndürüyor ama dizgi eski haliyle geçerli. Bu, Ders 13.14'te adını koyacağımız "güçlü istisna güvenliği garantisi"nin C'deki hali.

Kullanıcı içeriye dokunmaya çalışırsa:

```c
#include "dizgi.h"
int main(void) {
    Dizgi *d = dizgi_yeni("x");
    d->uz = 100;                 /* degismezi bozmaya calis */
    Dizgi yigindaki;             /* yiginda bir tane kur */
    return (int)sizeof(Dizgi);
}
```

```
$ clang -std=c11 -c hile.c
hile.c:4:6: error: incomplete definition of type 'Dizgi' (aka 'struct Dizgi')
hile.c:5:11: error: variable has incomplete type 'Dizgi' (aka 'struct Dizgi')
hile.c:6:17: error: invalid application of 'sizeof' to an incomplete type 'Dizgi' (aka 'struct Dizgi')
3 errors generated.
```

Kapsülleme **derleyici tarafından** uygulanıyor: değişmezi yalnızca `dizgi.c`'deki fonksiyonlar bozabilir. Bir hata olduğunda aranacak yer 60 satırlık bir dosya, bütün program değil.

---

## 2. Metot: ilk parametredeki nesne

```c
#include <stdio.h>
#include "dizgi.h"

int main(void) {
    Dizgi *d = dizgi_yeni("merhaba");
    dizgi_ekle(d, ", ");
    dizgi_ekle(d, "dunya");
    dizgi_ekle_kar(d, '!');
    printf("'%s' (%zu karakter)\n", dizgi_cstr(d), dizgi_uzunluk(d));

    Dizgi *sayilar = dizgi_yeni(NULL);
    for (int i = 0; i < 20; i++) { char t[8]; snprintf(t, sizeof t, "%d ", i); dizgi_ekle(sayilar, t); }
    printf("'%s' (%zu karakter)\n", dizgi_cstr(sayilar), dizgi_uzunluk(sayilar));

    dizgi_sil(sayilar);
    dizgi_sil(d);
    dizgi_sil(NULL);                         /* free(NULL) gibi: zararsiz */
    return 0;
}
```

```
$ clang -std=c11 -Wall -Wextra -O2 dizgi.c demo.c -o demo && ./demo
'merhaba, dunya!' (15 karakter)
'0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 ' (50 karakter)
```

Her fonksiyonun ilk parametresi **üzerinde çalıştığı nesne**: `dizgi_ekle(d, "dunya")`. C++'ta bu `d.ekle("dunya")` diye yazılacak ve `d`'nin adresi yine ilk parametre olarak, gizli bir `this` pointer'ı halinde geçecek (Ders 13.4'te bunu assembly'de göreceğiz). Yani C++'ın "metot çağrısı" dediği şey, C'de zaten yazdığın şeyin sözdizimi.

Adlandırma da aynı işi görüyor: `dizgi_` öneki, C'de olmayan **isim alanının** (namespace) elle hali. `dizgi_ekle` ve bir başka modüldeki `liste_ekle` çakışmıyor. C++'ta bunu derleyici `Dizgi::ekle` diye yapacak (Ders 13.3).

`const Dizgi *` alan fonksiyonlar (`dizgi_uzunluk`, `dizgi_cstr`) nesneyi değiştirmeyeceklerine söz veriyor. C++'ta bunun karşılığı **const üye fonksiyon**.

---

## 3. Nesne ömrü: kurucu ve yıkıcı

Bir nesnenin ömrü üç evreli: **kurulma** (değişmez ilk kez sağlanıyor), **kullanım** (her işlem değişmezi koruyor), **yıkılma** (nesnenin sahip olduğu kaynaklar geri veriliyor). `dizgi_yeni` ve `dizgi_sil` bu evrelerin başı ve sonu.

Kurucunun iki kuralı:

1. **Ya tam kur, ya hiç.** `dizgi_yeni`'de ikinci ayırma (`buyut` içindeki `realloc(NULL, 8)`, yani tampon) başarısız olursa ilk ayrılan `Dizgi`'yi serbest bırakıp `NULL` döndürüyoruz. Çağıran, ya tamamen geçerli bir nesne alıyor, ya hiçbir şey. "Yarı kurulmuş" bir nesne, değişmezi sağlanmamış bir nesne demek.
2. **Kurucu bittiğinde değişmez doğru.** `dogrula(d)` son satır.

Yıkıcının kuralı: nesnenin **sahip olduğu** her kaynağı, ayrılışın tersi sırayla geri ver. `Dizgi` iki şeye sahip: kendi struct'ı ve tampon. Önce tampon (`d->v`), sonra struct. Ters sıra yanlış olurdu: `free(d)` sonrasında `d->v`'yi okumak, silinmiş belleği okumak.

`dizgi_sil(NULL)`'ın zararsız olması bilinçli bir tasarım: hata yolu temizliklerinde "bu nesne kuruldu mu?" diye sormadan yıkıcıyı çağırabiliyorsun. C++'ta `delete nullptr` da aynı şekilde zararsız.

### Ömür hataları

C'de kurucu ve yıkıcıyı **sen** çağırıyorsun, ve unutmak ya da yanlış zamanda çağırmak derleyicinin yakalayamadığı hatalar üretiyor. Üç tipik hatayı AddressSanitizer ile görelim (Ders 10.19):

```c
/* hatalar.c: omur hatalari. ASan ile derle. */
#include <stdio.h>
#include <string.h>
#include "dizgi.h"

int main(int argc, char **argv) {
    const char *hangi = argc > 1 ? argv[1] : "";
    if (!strcmp(hangi, "sizinti")) {
        Dizgi *d = dizgi_yeni("unutuldu");
        (void)d;                               /* dizgi_sil yok */
    } else if (!strcmp(hangi, "olu")) {
        Dizgi *d = dizgi_yeni("kisa");
        dizgi_sil(d);
        printf("%zu\n", dizgi_uzunluk(d));     /* silinmis nesneyi kullan */
    } else if (!strcmp(hangi, "eski")) {
        Dizgi *d = dizgi_yeni("abc");
        const char *p = dizgi_cstr(d);         /* ic tampona bakan pointer */
        dizgi_ekle(d, "0123456789");           /* buyurken tampon tasindi */
        printf("%c\n", p[0]);
        dizgi_sil(d);
    }
    return 0;
}
```

```
$ clang -std=c11 -g -fsanitize=address dizgi.c hatalar.c -o hatalar
$ ASAN_OPTIONS=detect_leaks=1 ./hatalar sizinti
==32687==ERROR: LeakSanitizer: detected memory leaks
    #0 0x0001046a940c in malloc+0x70 (libclang_rt.asan_osx_dynamic.dylib:arm64+0x5540c)
    #1 0x0001040d47d4 in dizgi_yeni dizgi.c:27
    #2 0x0001040d5428 in main hatalar.c:9
    #0 0x0001046a95f0 in realloc+0x78 (libclang_rt.asan_osx_dynamic.dylib:arm64+0x555f0)
    #1 0x0001040d4b40 in buyut dizgi.c:20
    #2 0x0001040d4c9c in dizgi_ekle dizgi.c:45
SUMMARY: AddressSanitizer: 40 byte(s) leaked in 2 allocation(s).

$ ./hatalar olu
==32692==ERROR: AddressSanitizer: heap-use-after-free on address 0x603000001c38 ...
    #0 0x000104a6d26c in dizgi_uzunluk dizgi.c:57
    #1 0x000104a6d468 in main hatalar.c:14
0x603000001c38 is located 8 bytes inside of 24-byte region [0x603000001c30,0x603000001c48)
freed by thread T0 here:
    #1 0x000104a6ce34 in dizgi_sil dizgi.c:40

$ ./hatalar eski
==32697==ERROR: AddressSanitizer: heap-use-after-free on address 0x6020000000d0 ...
    #0 0x000104981510 in main hatalar.c:19
0x6020000000d0 is located 0 bytes inside of 8-byte region [0x6020000000d0,0x6020000000d8)
freed by thread T0 here:
    #0 0x0001051bd5f0 in realloc+0x78 (libclang_rt.asan_osx_dynamic.dylib:arm64+0x555f0)
    #1 0x000104980b40 in buyut dizgi.c:20
```

- **Sızıntı:** 40 bayt, iki ayrı ayırma: 24 baytlık `struct Dizgi` (üç 8 baytlık alan) ve 16 baytlık tampon. Yıkıcının çağrılmaması, nesnenin sahip olduğu **her şeyin** kaybı demek.
- **Ölü nesne:** "8 bytes inside of 24-byte region": `uz` alanı struct'ın 8. baytında. ASan, alanın struct içindeki yerini bile gösteriyor.
- **Eski iç pointer:** En sinsi olanı. `dizgi_cstr`'ın döndürdüğü pointer, nesnenin **iç durumuna** bakıyor. `dizgi_ekle` tamponu 8 bayttan 16'ya büyütürken `realloc` onu taşıdı ve `p` eski yeri gösterir kaldı. Başlık dosyasındaki yorum ("d yaşadıkça ve değişmedikçe geçerli") bu sözleşmeyi yazıyor, ama derleyici onu uygulayamıyor. C++'taki `std::string::c_str()` ve `std::vector` yineleyicileri tam olarak aynı kurala tabi (Ders 13.22).

İlk ikisini C++ **otomatik yıkıcılarla** çözecek: nesne kapsamdan çıkınca yıkıcı kendiliğinden çağrılıyor (Ders 13.5, RAII). Üçüncüsü C++'ta da senin sorumluluğunda kalıyor.

---

## 4. İkinci tasarım: yığında yaşayan nesne

Opak tipin bir bedeli var: kullanıcı `sizeof`'u bilmediği için nesneyi **yalnızca modül** oluşturabilir, ve modül bunu `malloc` ile yapmak zorunda. 8 baytlık bir saat değeri için her seferinde `malloc` çağırmak, ve sonra `free`'yi hatırlamak, gereksiz pahalı.

Diğer yol: struct'ı başlık dosyasına koy, kullanıcı onu kendisi (yığında, bir dizide, başka bir struct'ın içinde) tanımlasın, kurucu da yalnızca **başlatsın**:

```c
/* zaman.h: yiginda yasayabilen nesne. Alanlar gorunur ama "_" ile ozel sayilir. */
#ifndef ZAMAN_H
#define ZAMAN_H
typedef struct {
    long _toplam_sn;            /* degismez: 0 <= _toplam_sn < 86400 */
} Zaman;

int  zaman_baslat(Zaman *z, int sa, int dk, int sn);   /* 0 = gecerli */
void zaman_ekle(Zaman *z, long sn);
void zaman_yaz(const Zaman *z, char tampon[9]);
int  zaman_canli(void);                                /* kac nesne baslatildi, bitirilmedi */
void zaman_bitir(Zaman *z);
#endif
```

```c
#include <stdio.h>
#include "zaman.h"

static int canli;               /* "sinif duzeyinde" durum: butun nesneler paylasir */

int zaman_baslat(Zaman *z, int sa, int dk, int sn) {
    if (sa < 0 || sa > 23 || dk < 0 || dk > 59 || sn < 0 || sn > 59) return -1;
    z->_toplam_sn = sa * 3600L + dk * 60L + sn;
    canli++;
    return 0;
}
void zaman_ekle(Zaman *z, long sn) {
    z->_toplam_sn = ((z->_toplam_sn + sn) % 86400 + 86400) % 86400;
}
void zaman_yaz(const Zaman *z, char t[9]) {
    long s = z->_toplam_sn;
    snprintf(t, 9, "%02ld:%02ld:%02ld", s / 3600, s / 60 % 60, s % 60);
}
int  zaman_canli(void) { return canli; }
void zaman_bitir(Zaman *z) { (void)z; canli--; }
```

```c
#include <stdio.h>
#include "zaman.h"
int main(void) {
    Zaman a, b;                                  /* yiginda: malloc yok */
    char t[9];
    zaman_baslat(&a, 23, 59, 30);
    zaman_ekle(&a, 45); zaman_yaz(&a, t); printf("23:59:30 + 45 sn  = %s\n", t);
    zaman_baslat(&b, 0, 0, 10);
    zaman_ekle(&b, -20); zaman_yaz(&b, t); printf("00:00:10 - 20 sn  = %s\n", t);
    printf("canli nesne: %d\n", zaman_canli());
    Zaman c;
    printf("25:00:00 gecerli mi: %s\n", zaman_baslat(&c, 25, 0, 0) == 0 ? "evet" : "hayir");
    zaman_bitir(&b); zaman_bitir(&a);
    printf("canli nesne: %d, sizeof(Zaman) = %zu\n", zaman_canli(), sizeof(Zaman));
    return 0;
}
```

```
$ clang -std=c11 -Wall -O2 zaman.c zdemo.c -o zdemo && ./zdemo
23:59:30 + 45 sn  = 00:00:15
00:00:10 - 20 sn  = 23:59:50
canli nesne: 2
25:00:00 gecerli mi: hayir
canli nesne: 0, sizeof(Zaman) = 8
```

Burada üç şey değişti:

- **Bellek ve başlatma ayrıldı.** Bellek çağıranın (`Zaman a;`), başlatma modülün (`zaman_baslat`). C++'ta bir yığın nesnesinin kurucusu da tam olarak böyle çalışıyor: derleyici yığında yer açıyor, kurucu o adresi `this` olarak alıp alanları dolduruyor.
- **Kapsülleme bir sözleşmeye düştü.** `a._toplam_sn = -5;` derleniyor. `_` öneki yalnızca "dokunma" diyor. C++'ın `private` anahtar sözcüğü (Ders 13.4) bu iki tasarımı birleştiriyor: struct'ın boyutu herkese görünür, alanlarına erişim derleyici tarafından yasak.
- **Sınıf düzeyinde durum.** `canli`, tek bir nesnenin değil bütün `Zaman` nesnelerinin ortak durumu. Dosya düzeyinde `static` olduğu için yine kapsüllü. C++'ta karşılığı `static` veri üyesi.

`25:00:00`'ı reddeden kurucu, değişmezin kapıda korunduğunu gösteriyor: geçersiz bir `Zaman` hiç oluşamıyor. Ama `c` başlatılamadığı halde değişken olarak duruyor ve içinde çöp var. C'de "başlatılmamış nesne" diye bir durum mümkün, C++'ta kurucusu başarısız olan nesne hiç var olmuyor (kurucu istisna fırlatıyor, Ders 13.14).

### Hangisi ne zaman

| | opak + heap (`Dizgi`) | görünür + yığın (`Zaman`) |
| --- | --- | --- |
| kapsülleme | derleyici zorluyor | sözleşme (`_` öneki) |
| oluşturma maliyeti | `malloc` + `free` | sıfır |
| uygulama değişirse | yalnız `dizgi.c` yeniden derlenir | struct'ı içeren her dosya |
| dizide tutma | pointer dizisi (dolaylı) | doğrudan, bitişik bellek |
| uygun olduğu yer | kaynak sahibi, büyük, uzun ömürlü | küçük değer tipleri |

Gerçek C kütüphaneleri ikisini de kullanıyor: `FILE *` opak, `struct timespec` görünür. C++ ikisinin arasındaki boşluğu `private` ile kapatıyor ve "pimpl" (pointer to implementation) adlı bir kalıpla birinci tasarımı da sunuyor.

---

## Alıştırmalar

**1** – `Dizgi`'ye `int dizgi_ekle_bicim(Dizgi *d, const char *bicim, ...)` ekle (`vsnprintf` ile önce gereken boyutu öğren, sonra büyüt ve yaz). Değişmezin korunduğunu `dogrula` ile kontrol et.

**2** – `dizgi_cstr`'ın döndürdüğü pointer'ın ömür sorununu arayüz düzeyinde nasıl daraltırdın? İki seçenek düşün: (a) `dizgi_kopyala_cstr` (çağıran serbest bırakır), (b) `dizgi_icinde_gez(d, geri_cagirma)`. Her birinin maliyeti ve güvenliği nedir?

**3** – `dizgi_yeni`'nin "ya tam kur ya hiç" kuralını sınamak için `malloc`'u ikinci çağrıda `NULL` döndüren bir sarmalayıcı yaz (`-Dmalloc=deneme_malloc` gibi). ASan ile sızıntı olmadığını doğrula.

**4** – `Zaman`'ı opak yapmadan derleyicinin `_toplam_sn`'e erişimi engellemesini sağlayabilir misin? (İpucu: struct'ın içine `char _gizli[8]` koyup gerçek alanı sadece `zaman.c` içinde `memcpy` ile oku. Hizalama ne olur?) Bu yaklaşımın adı ve sorunları ne?

**5** – `canli` sayacı çok iş parçacıklı bir programda neden yanlış sayar? Ders 10.12'deki araçlardan biriyle düzelt.

<details>
<summary>Cevaplar</summary>

**1** – `va_list a; va_start(a, bicim); int n = vsnprintf(NULL, 0, bicim, a); va_end(a);` ile gereken uzunluk; `buyut(d, d->uz + n + 1)`; ikinci bir `va_start` ile `vsnprintf(d->v + d->uz, n + 1, bicim, a)`. `va_list` bir kez tüketildiği için iki ayrı `va_start` (ya da `va_copy`) şart. Sonunda `d->uz += n; dogrula(d);`.

**2** – (a) Güvenli: kopya çağıranın, nesne değişse de geçerli. Bedeli her çağrıda bir `malloc` ve bir kopya, ve `free`'yi unutma riski. (b) Pointer hiç dışarı çıkmıyor; geri çağırma çalışırken nesne değişmediği sürece güvenli. Ama geri çağırmanın içinden `dizgi_ekle` çağrılırsa aynı sorun geri geliyor. Gerçek kütüphaneler genelde (c) seçiyor: pointer'ı veriyor ve sözleşmeyi belgeliyor. C++'ın `std::string_view`'ı (Ders 13.25) aynı ödünleşmenin modern hali.

**3** – `static int sayac; void *deneme_malloc(size_t n) { return ++sayac == 2 ? NULL : (malloc)(n); }`. Parantezli `(malloc)` makroyu atlatıyor. `dizgi_yeni` `malloc` ile yalnızca `Dizgi`'yi alıyor, tampon `buyut` içindeki `realloc`'tan geliyor; ikinci ayırmayı düşürmek için `realloc`'u da aynı biçimde sarmala (ortak bir sayaçla). ASan sızıntı bildirmemeli ve `dizgi_yeni` `NULL` döndürmeli.

**4** – Bu, "opak depolama" (opaque storage) kalıbı: başlıkta yalnızca boyutu ve hizalaması doğru bir bayt dizisi, gerçek struct `.c` dosyasında. Hizalama için `_Alignas(long)` ya da bir `long` üyeli union gerekiyor, yoksa `char[8]` 1 bayta hizalanabilir. Sorunlar: boyut elle senkron tutulmalı (`_Static_assert(sizeof(GercekZaman) <= sizeof(Zaman))`), ve `memcpy` yerine pointer dönüştürmek strict aliasing kuralını çiğner (Ders 4.27).

**5** – `canli++` oku-değiştir-yaz: iki iş parçacığı aynı değeri okuyup aynı değeri yazabilir ve bir artış kaybolur (Ders 10.10). `_Atomic int canli;` ya da `atomic_fetch_add(&canli, 1)` ile düzelir.

</details>

---

## Kaynaklar

- David R. Hanson, *C Interfaces and Implementations*, Bölüm 1–2 (arayüz, uygulama ve opak tipler).
- Axel-Tobias Schreiner, *Object-Oriented Programming with ANSI-C*, 1993 (yazarın sitesinde serbest PDF), Bölüm 1–2.
- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 5.1–5.2 (sınıflar ve değişmezler).
- Bertrand Meyer, *Object-Oriented Software Construction* (2. baskı), Bölüm 11 ("Design by Contract": değişmez, ön ve son koşul).
- Clang belgeleri, "AddressSanitizer" ve "LeakSanitizer".

**Sıradaki ders:** C'de kalıtım ve çok biçimlilik. Struct gömme, elle yazılmış bir vtable ve aynı kodun `Circle` ile `Rect` üzerinde farklı davranması.
