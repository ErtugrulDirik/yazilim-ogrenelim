---
title: "20.8 Çok aşamalı programlama"
description: "Bağlama zamanlarını bir analize bırakmak yerine programın içine tiplerle yazmak: MetaML ve MetaOCaml'ın quote, splice ve run işlemleri; C'de 143 satırlık tipli kod değerleri kütüphanesi (KodI, KodD, KodB), kaldırma, let ile kopyalamayı programcının önlemesi, cc ve dlopen ile run; x^13'ün 4 çarpmalık koda inmesi; aynı switch'in bir kez değer, bir kez kod döndürmesiyle yorumlayıcıdan derleyiciye: ifade başına 35–56 ns'den 0,9–1,0 ns'ye, 340–370 ms derleme ve 6–11 milyon değerlik başa baş; üç aşama hatasının Clang tip hatası olarak yakalanması; kapsamdan kaçan değişkenin kod üretilirken yakalanması; elle yazılmış bir aşamalı yorumlayıcının cogen'in ürettiği derleyiciyle aynı şey olması."
---

Ders 20.5'teki BTA, bir programın her parçasına "şimdi mi, sonra mı?" etiketini **kendisi** buluyordu. Güçlü ama iki zayıflığı var: programcı etiketleri görmüyor (bir değerin neden dinamik kaldığını anlamak için işaretli programı okumak gerekiyor) ve analiz ihtiyatlı davrandığı yerde (Ders 20.5'teki `mod3`, Ders 20.7'deki `atamalar-3`) programcı ona karışamıyor. Ters yön de mümkün: etiketleri **programcı yazsın**, dil de onları denetlesin. Bu, Taha ve Sheard'ın 1997'de MetaML ile başlattığı **çok aşamalı programlama** (multi-stage programming). Bu ders C'de küçük bir çok aşamalı programlama kütüphanesi yazıyor; tip sistemi C'nin kendisi.

---

## 1. Üç işlem

MetaOCaml'da (MetaML'in OCaml'a taşınmış hali) bir ifadeyi köşeli parantezlerle **tırnaklamak**, onu çalıştırmak yerine bir **kod değeri** yapıyor; tipi `int code`. Üç işlem var:

| İşlem | MetaOCaml | Anlamı | Ders 20.3'teki karşılığı |
| --- | --- | --- | --- |
| tırnak (quote) | `.< x + 1 >.` | bir sonraki aşamanın kodu | `'(+ x 1)` |
| ek (splice, escape) | `.~ e` | tırnağın içine bir kod değeri yerleştir | `(list '+ e 1)`'deki `e` |
| çalıştır (run) | `Runcode.run c` | kodu derleyip çalıştır | `eval` |

Fark, tiplerde. `.< 1 + 2 >.`'nin tipi `int code`; `.< "a" + 2 >.` daha **üretilirken** tip hatası, kod çalışırken değil. Ders 20.3'te `(list '+ "a" 2)` üretmek mümkündü; hata ancak `eval` anında çıkıyordu. MetaOCaml'ın iddiası (Taha'nın tezi, 1999): iyi tiplenmiş bir aşamalı program **yalnızca iyi tiplenmiş kod üretir**. Ders 20.1'deki ters bölü patlaması, Ders 18.7'deki şablon tuzakları, hepsi bu iddianın kapsamında: kod bir metin değil, tipli bir değer.

## 2. C'de kod değerleri

C'de tırnak sözdizimi yok, ama tipler var. Her aşama ve her tip için ayrı bir `struct`:

```c
typedef struct { Dugum *d; } KodI;   /* yarin int64_t hesaplayacak kod */
typedef struct { Dugum *d; } KodD;   /* yarin double hesaplayacak kod  */
typedef struct { Dugum *d; } KodB;   /* yarin dogru/yanlis verecek kod */
```

İçleri aynı (bir ağaç düğümüne işaretçi), ama C'nin tip sistemi için üç farklı tip: biri ötekinin yerine geçemez. Bugünün değerleri sıradan C tipleri: `int64_t n` **bugün** bilinen bir sayı, `KodI x` **yarın** bilinecek bir sayının kodu. Ders 20.5'teki bölümleme artık tiplerin kendisi: `int64_t` = S, `KodI` = D.

İşlemler bu tipleri birleştiriyor:

```c
static inline KodI kod_i(int64_t x);              /* kaldirma: bugunun sayisi -> yarinin sabiti */
static inline KodI kod_topla(KodI a, KodI b);      /* ek: iki kodu birlestir */
static inline KodB kod_kucuk(KodI a, KodI b);
static inline KodI kod_eger(KodB k, KodI a, KodI b);
static inline KodI kod_bagla(Fonk *f, KodI e);    /* let: e'yi bir kez hesapla, degiskeni dondur */
static void *derle(Fonk *f);                       /* run: C'ye yaz, cc ile derle, dlopen ile yukle */
```

Tırnak ve ek örtük: `kod_topla(a, b)` çağırmak, `.< .~a + .~b >.` yazmak. `kod_i`, Ders 20.5'teki `lift`. `derle`, kodu bir C dosyasına yazıp `cc -O2 -shared` ile paylaşılan bir kütüphaneye derliyor ve `dlopen`/`dlsym` (Faz 10) ile çalışan sürece yüklüyor: `run`, gerçek makine koduna.

Yazdırıcı, ağacı tam parantezli C'ye çeviriyor; tamsayı işlemleri taşmanın tanımlı olması için Ders 18.6'daki gibi işaretsiz aritmetikle (`TOPLA`, `CIKAR`, `CARP` makroları). Kütüphanenin tamamı dersin sonunda (143 satır).

## 3. Aşamalı üs alma

Ders 20.4'teki ikili yöntem, bu kez aşamaları **elle** yazarak:

```c
/* us.c: asamali us alma (Ders 20.8). n bugun biliniyor, x yarin gelecek. */
#include "asama.h"
static KodI us(Fonk *f, KodI x, int n) {
    if (n == 0) return kod_i(1);
    if (n % 2 == 0) { KodI y = kod_bagla(f, us(f, x, n / 2)); return kod_carp(y, y); }
    return kod_carp(x, us(f, x, n - 1));
}
int main(int argc, char **argv) {
    int n = argc > 1 ? atoi(argv[1]) : 13;
    Fonk *f = fonk_ac("us_n", T_I);
    KodI x = param_i(f);
    bitir_i(f, us(f, x, n));
    fonk_yaz(stdout, f);
    int64_t (*p)(int64_t) = (int64_t (*)(int64_t))derle(f);
    printf("derleme %.1f ms; us_n(3) = %lld\n", asama_derleme_ms, (long long)p(3));
    return 0;
}
```

Fonksiyon, sıradan `us`'ün neredeyse aynısı. Farklar tiplerde: `n` bir `int` (bugün), `x` bir `KodI` (yarın), dönüş bir `KodI`. `n == 0` ve `n % 2` bugün hesaplanıyor; `kod_carp` yarın hesaplanacak bir çarpmanın **kodunu** kuruyor. Kopyalama tuzağı (Ders 20.4) burada da var: `kod_carp(y, y)`'de `y` bir ağaçsa iki kez yazılır. Çözüm bu kez programcının elinde: `kod_bagla`, `y`'yi bir kez hesaplayan bir `const` deyimi üretip yerine değişkeni koyuyor.

```text
$ ./us 13
int64_t us_n(int64_t v0) {
    const int64_t v1 = CARP(v0, 1);
    const int64_t v2 = CARP(v0, CARP(v1, v1));
    const int64_t v3 = CARP(v2, v2);
    return CARP(v0, CARP(v3, v3));
}
derleme 367.2 ms; us_n(3) = 1594323
```

Ders 20.4'te çevrimiçi özelleştiricinin bulduğu kodun aynısı; ama burada ne bir özelleştirici, ne bir analiz var. Yalnızca bir C programı ve tipleri. Değişken adları (`v0`, `v1`, ...) kütüphanenin sayacından: taze, dolayısıyla Ders 18.9'daki ad çakışması imkânsız.

## 4. Aşamalı yorumlayıcı = derleyici

Çok aşamalı programlamanın en ünlü sonucu Taha'nın sloganı: **aşamalandırılmış bir yorumlayıcı, bir derleyicidir.** Küçük bir hesap makinesi dili (sayılar, `x`, `+ - *`, parantez ve `a < b ? c : d`) için bir yorumlayıcı ve onun aşamalı hali, yan yana:

```c
/* yorumlayici */
static int64_t deger(If *e, int64_t x) {
    switch (e->tur) {
    case 'n': return e->n;
    case 'x': return x;
    case '+': return (int64_t)((uint64_t)deger(e->a, x) + (uint64_t)deger(e->b, x));
    case '-': return (int64_t)((uint64_t)deger(e->a, x) - (uint64_t)deger(e->b, x));
    case '*': return (int64_t)((uint64_t)deger(e->a, x) * (uint64_t)deger(e->b, x));
    default:  return deger(e->a, x) < deger(e->b, x) ? deger(e->c, x) : deger(e->d, x);
    }
}
/* asamali yorumlayici: ayni switch; x artik bir deger degil, bir KOD */
static KodI kodla(If *e, KodI x) {
    switch (e->tur) {
    case 'n': return kod_i(e->n);
    case 'x': return x;
    case '+': return kod_topla(kodla(e->a, x), kodla(e->b, x));
    case '-': return kod_cikar(kodla(e->a, x), kodla(e->b, x));
    case '*': return kod_carp(kodla(e->a, x), kodla(e->b, x));
    default:  return kod_eger(kod_kucuk(kodla(e->a, x), kodla(e->b, x)), kodla(e->c, x), kodla(e->d, x));
    }
}
```

İki fonksiyon satır satır eşleşiyor. `kodla`'da ifade ağacı (`e`) bugün, `x` yarın: ağacı dolaşan `switch` bugün çalışıyor ve geriye yalnızca aritmetiğin kodu kalıyor. Bu, Ders 20.6'daki ikinci projeksiyonun **elle yapılmış** hali: `kodla`, `deger`'in üretici uzantısı. `cogen`'e `deger`'i verseydik (ve `deger` S0'da yazılmış olsaydı) elde edeceğimiz derleyici tam olarak `kodla` olurdu.

```text
$ ./hesap "x*x*x - 2*x*x + 3*x - 4"
int64_t hesap(int64_t v0) {
    return CIKAR(TOPLA(CIKAR(CARP(CARP(v0, v0), v0), CARP(CARP(2, v0), v0)), CARP(3, v0)), 4);
}
yorumlayici 35.47 ns, derlenmis 0.86 ns, toplamlar ayni; derleme 370 ms, basabas 11 milyon deger
$ ./hesap "(x*x*x - 2*x*x + 3*x - 4) * (x - 7) + (x < 5000000 ? 3*x*x : 100 - x)"
int64_t hesap(int64_t v0) {
    return TOPLA(CARP(CIKAR(TOPLA(CIKAR(CARP(CARP(v0, v0), v0), CARP(CARP(2, v0), v0)), CARP(3, v0)), 4), CIKAR(v0, 7)), ((v0 < 5000000) ? CARP(CARP(3, v0), v0) : CIKAR(100, v0)));
}
yorumlayici 56.12 ns, derlenmis 1.04 ns, toplamlar ayni; derleme 348 ms, basabas 6 milyon deger
```

| İfade | yorumlayıcı | derlenmiş | `run` (derle + yükle) | başa baş |
| --- | --- | --- | --- | --- |
| 3. derece polinom | 35 ns | 0,86 ns | 339–370 ms | 10–11 milyon değer |
| polinom × doğru + koşul | 56 ns | 1,03 ns | 348 ms | 6 milyon değer |

On milyon `x` değerinde iki toplam aynı. Derlenmiş kod 35–55 kat hızlı: ağaç dolaşmak, `switch`, özyinelemeli çağrılar gitti; geriye Clang'ın yazmaçlarda hesapladığı birkaç çarpma ve toplama kaldı. Bedeli, `run`'ın kendisi: macOS'ta bir C derleyicisini çalıştırıp paylaşılan kütüphane bağlamak 340–370 ms. Ders 18.6'daki başa baş hesabı burada da geçerli; ifade birkaç milyon kezden az değerlendirilecekse yorumlayıcı kazanıyor. Gerçek çok aşamalı sistemler bu yüzden `run` için harici bir derleyici yerine bellekte kod üreten bir arka uç kullanıyor (LLVM'in ORC JIT'i, Terra'nın LLVM'i): aynı iş milisaniyenin altında.

## 5. Aşama hataları

Kütüphanenin asıl değeri, yanlış aşamalı kodun **derlenmemesi**. Üç tipik hata:

```c
KodI f1(KodI x) { return kod_topla(x, 3); }                 /* bugunun 3'u kaldirilmadan */
KodI f2(KodI x) { if (x < 3) return x; return kod_i(0); }   /* yarinin degeri bugun sinaniyor */
KodD f3(KodI x) { return kod_dcarp(x, kod_d(2.5)); }        /* int kodu double koduna */
```

```text
$ cc -std=c11 -c hata1.c
2:39: error: passing 'int' to parameter of incompatible type 'KodI'
3:25: error: invalid operands to binary expression ('KodI' and 'int')
4:36: error: passing 'KodI' to parameter of incompatible type 'KodD'
```

- **Kaldırma unutuldu.** `3` bugünün sayısı; kodun içine girebilmesi için `kod_i(3)` gerekiyor. Ders 20.5'teki BTA bunu `lift` ekleyerek kendisi yapıyordu; burada programcı açıkça yazıyor.
- **Aşama sızıntısı.** `x < 3`, yarının değerini bugün sınamak: imkânsız, çünkü değer henüz yok. Ders 20.1'deki "bu değer ne zaman biliniyor?" sorusunun yanlış cevabı, bir tip hatası. Doğrusu `kod_eger(kod_kucuk(x, kod_i(3)), ...)`: sınamanın kendisini yarına bırakmak. Ders 20.5'te bunun adı dinamik `if`'ti.
- **Yarının tipi yanlış.** `int64_t` kodu `double` bekleyen yere: dönüşüm açıkça (`kod_cevir`) yapılmalı.

Hatalar, Ders 20.1'de `printf` dizgilerinde gizli kalan ve iki seviye aşağıda ortaya çıkan sorunların aynısı; ama bu kez kod üretilmeden önce, üreticinin kendisi derlenirken yakalanıyor.

## 6. Kapsamdan kaçan değişken

Tipler her şeyi yakalamıyor. Bir fonksiyonun içinde bağlanmış bir değişkenin kodu, bir global değişkende saklanıp **başka** bir fonksiyonun koduna konabilir:

```c
/* kapsam.c: kapsamdan kacan degisken (scope extrusion) */
#include "asama.h"
static KodI sakla;
int main(void) {
    Fonk *f = fonk_ac("f", T_I);
    KodI x = param_i(f);
    sakla = kod_bagla(f, kod_carp(x, x));         /* f'nin yerel degiskeni */
    bitir_i(f, sakla);
    Fonk *g = fonk_ac("g", T_I);
    KodI y = param_i(g);
    bitir_i(g, kod_topla(y, sakla));              /* f'nin degiskeni g'de: hata */
    derle(f); printf("f derlendi\n");
    derle(g); printf("g derlendi\n");
    return 0;
}
```

```text
$ ./kapsam
kapsam hatasi: f'nin v1 degiskeni g icinde kullanildi
f derlendi
```

`sakla`'nın tipi doğru (`KodI`), ama işaret ettiği `v1`, `g`'nin kodunda **tanımsız**. Bu sorunun adı **kapsam kaçışı** (scope extrusion) ve çok aşamalı programlamanın en zor kuramsal sorunlarından biri: MetaOCaml'ın tip sistemi onu yan etkili programlarda yakalayamıyor; Kiselyov'un BER MetaOCaml'ı (2014) bu yüzden onu bu derstekiyle aynı yöntemle, kod üretilirken dinamik bir denetimle yakalıyor. Bizim kütüphanemizde her değişken ait olduğu fonksiyonu biliyor ve yazdırıcı onu başka bir fonksiyonun içinde görürse duruyor. `f` sorunsuz derlendi; `g`'nin hatası Clang'a gitmeden, kod yazılırken yakalandı.

## 7. Yerini bulmak

| Yaklaşım | Aşamalar nerede? | Kim denetliyor? | Bu fazda |
| --- | --- | --- | --- |
| Metin üretmek | `printf` dizgilerinde | kimse | 20.1 |
| Kod = veri (Lisp) | `quote` ve liste işlemleri | çalışma anında `eval` | 20.3 |
| Kısmi değerlendirme | BTA'nın bulduğu işaretler | analiz | 20.4–20.7 |
| Çok aşamalı programlama | programcının yazdığı tipler | tip denetleyicisi | 20.8 |
| C++ şablonları, `constexpr` | derleme zamanı ve çalışma zamanı | C++ derleyicisi | 20.9 |

Gerçek dünyadaki örnekler: MetaOCaml (Kiselyov, sürüyor); Scala'da **Lightweight Modular Staging** (Rompf ve Odersky, 2010), tiplerle aşamalandırılmış Scala'dan C ve GPU kodu üretiyor ve Delite derleyicilerinin temeli; **Terra** (DeVito ve diğerleri, 2013), Lua'dan aşamalandırılmış, LLVM ile derlenen C benzeri bir dil; Rust'ın prosedürel makroları ve Haskell'in Template Haskell'i (tipli tırnaklarla). Ve bu fazın sonuna doğru tekrar karşılaşacağımız bir örnek: Ders 19.18'deki Halide, algoritmayı ve zamanlamayı ayıran iki aşamalı bir dil.

---

## Alıştırmalar

**1** – `us.c`'de `kod_bagla` çağrısını kaldır (`KodI y = us(f, x, n / 2);`). *n* = 13 ve *n* = 1000 için üretilen kodun boyu ne olur? Clang'ın ortak alt ifade eleme (CSE) optimizasyonu bu kaybı geri kazanır mı?

**2** – `hesap.c`'deki `kodla`'ya `x * 0 → 0` ve `x * 1 → x` sadeleştirmelerini ekle. Bu kuralları **bugün** mü uygulamalısın, yoksa yarının koduna mı bırakmalısın? Hangi bilgiye bakıyorsun?

**3** – `kod_eger` her iki kolun kodunu da üretiyor ama yalnızca biri çalışacak. `deger`'deki `?:` ile karşılaştır: yorumlayıcıda kollardan yalnızca biri **değerlendiriliyor**; aşamalı yorumlayıcıda ikisi de **kodlanıyor**. Bu bir sorun mu? Hangi durumda olur?

**4** – `derle`'nin 350 ms'sinin ne kadarı derleme, ne kadarı bağlama? Ölçmek için bir deney tasarla. Kod üretimini daha hızlı yapmanın, harici derleyici çağırmayan bir yolunu öner.

<details>
<summary>Cevaplar</summary>

**1** – Kopyalama, her kare almada alt ağacı iki kez yazar: *n* = 13'te yaklaşık 20 çarpma yazılır, *n* = 1000'de 1500'ün üzerinde (Ders 20.4'teki tablonun aynısı). Clang `-O2`'nin CSE'si aynı alt ifadeleri bulup bir kez hesaplar: çalışma süresi kayıpsız kalabilir. Ama kaynak kodun boyu üssel büyüdüğü için **derleme süresi** büyür; *n* ikinin bir kuvveti olunca (örneğin 2²⁰) kopyalanmış kod 2²⁰ çarpma içerir ve C derleyicisi saatlerce çalışır. `kod_bagla`, sorunu kaynağında, kod üretilirken çözüyor.

**2** – Bugün: `kodla`, `e->a` ya da `e->b`'nin bir `'n'` düğümü olup olmadığına, yani **statik** bilgiye bakabilir. `x * 0`'daki `0` ağaçta bugün görünüyor; `kod_carp`'ı çağırmadan `kod_i(0)` döndürmek mümkün. Yarının koduna bırakmak da çalışır (Clang `x * 0`'ı katlar), ama sadeleştirmeyi bugün yapmak üretilen kodu küçültüyor ve sonraki sadeleştirmelere (örneğin `0 + y → y`) yol açıyor. Kural yalnızca statik bilgiyle çalışıyor; `x * y`'de `y`'nin yarın 0 olup olmayacağı bugün bilinmez.

**3** – Kod boyu olarak bir bedel: iç içe *k* koşul 2^*k* kol kodlayabilir. Anlam olarak sorun değil, çünkü `?:` yalnızca birini çalıştırır. Sorun, **kodlama** sırasında bugün yapılan işin sonsuz olabileceği yerde çıkar: bir özyinelemeli yorumlayıcıda bir dalın kodlanması, o dalın altında yeni bir özyinelemeli kodlama başlatırsa (yorumlanan dilde özyinelemeli fonksiyonlar varsa) aşamalı yorumlayıcı sonsuza kadar kod üretir. Ders 20.4'teki "dinamik `if`'in altındaki çağrıyı özelleştir, açma" kuralının aşamalı karşılığı, kodlanan dilin fonksiyonları için **üretilen** kodda bir fonksiyon tanımlamak ve onu çağırmak.

**4** – `cc -O2 -c` ile yalnızca derleme süresini, ardından `cc -shared -o x.so x.o` ile bağlama süresini ayrı ölç; `dlopen` için ayrıca. (macOS'ta Clang'ı başlatmak ve bağlayıcı, küçük bir dosyada sürenin çoğunu alır.) Harici derleyici çağırmamak için: kodu doğrudan makine koduna çeviren küçük bir arka uç (Ders 19.4'teki komut seçici ve Faz 7'deki kodlama bilgisi yeter), `mmap` ile çalıştırılabilir bir bellek ayırıp oraya yazmak (macOS'ta `MAP_JIT` ve `pthread_jit_write_protect_np` gerekir) ya da LLVM'in ORC JIT'i gibi bir kütüphane kullanmak.

</details>

---

## Kaynaklar

- Walid Taha ve Tim Sheard, "Multi-Stage Programming with Explicit Annotations", *PEPM* 1997 (MetaML).
- Walid Taha, *Multi-Stage Programming: Its Theory and Applications*, doktora tezi, Oregon Graduate Institute, 1999.
- Walid Taha, "A Gentle Introduction to Multi-stage Programming", *Domain-Specific Program Generation*, LNCS 3016, 2004.
- Oleg Kiselyov, "The Design and Implementation of BER MetaOCaml", *FLOPS* 2014.
- Tiark Rompf ve Martin Odersky, "Lightweight Modular Staging: A Pragmatic Approach to Runtime Code Generation and Compiled DSLs", *GPCE* 2010.
- Zachary DeVito ve diğerleri, "Terra: A Multi-Stage Language for High-Performance Computing", *PLDI* 2013.

**Sıradaki ders:** C++'ta aşamalar. Şablon metaprogramlama ve `constexpr`'i derleme zamanının ayrı bir aşaması olarak okumak: derleme anında çalışan bir yorumlayıcı ve onun sınırları.

---

## Ek: asama.h'nin tam kaynağı

<details>
<summary>asama.h</summary>

```c
/* asama.h: C'de tipli kod degerleri (Ders 20.8). Tek basliklik kutuphane.
   Bugun calisan C programi, yarin calisacak C kodunu deger olarak kurar:
     KodI  = int64_t hesaplayan kod      KodD = double hesaplayan kod      KodB = mantiksal kod
   Ayri struct tipleri asamalari ve tipleri karistirmayi derleme hatasi yapar.
     kod_i(3)            bugunku 3'u yarinin koduna kaldir (lift)
     kod_topla(a, b)     a ve b kodlarini birlestir (splice)
     kod_bagla(f, e)     e'yi f'nin govdesinde taze bir degiskene bagla, degiskeni dondur (let)
     derle(f)            f'yi C'ye yaz, cc ile derle, dlopen ile yukle (run) */
#ifndef ASAMA_H
#define ASAMA_H
#include <dlfcn.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <unistd.h>

typedef enum { T_I, T_D, T_B } Tip;
typedef struct Dugum Dugum;
typedef struct Fonk Fonk;
struct Dugum {
    char tur;                     /* 'k' sabit, 'v' degisken, 'o' ikili islem, 'e' eger (?:), 'c' cevirme */
    Tip tip;
    const char *op;               /* "+", "<", ... */
    Dugum *a, *b, *c;
    int64_t i; double d;
    int no; Fonk *sahip;          /* degisken: numara ve ait oldugu fonksiyon */
};
typedef struct { Dugum *d; } KodI;
typedef struct { Dugum *d; } KodD;
typedef struct { Dugum *d; } KodB;

struct Fonk {
    char ad[64]; Tip donus;
    int nparam; Tip ptip[8];
    int ndeg;                     /* taze degisken sayaci: v0, v1, ... */
    char *govde; size_t gboy; FILE *g;   /* bagla() ile eklenen deyimler */
    Dugum *sonuc;
};

static Dugum *dugum_(char tur, Tip tip) { Dugum *d = calloc(1, sizeof *d); d->tur = tur; d->tip = tip; return d; }
static Dugum *ikili_(const char *op, Tip tip, Dugum *a, Dugum *b) { Dugum *d = dugum_('o', tip); d->op = op; d->a = a; d->b = b; return d; }

/* ---- kaldirma (lift): bugunun degeri yarinin sabiti ---- */
static inline KodI kod_i(int64_t x) { Dugum *d = dugum_('k', T_I); d->i = x; return (KodI){d}; }
static inline KodD kod_d(double x) { Dugum *d = dugum_('k', T_D); d->d = x; return (KodD){d}; }
/* ---- islemler: her biri yalnizca dogru tipte kodlari kabul eder ---- */
static inline KodI kod_topla(KodI a, KodI b) { return (KodI){ikili_("+", T_I, a.d, b.d)}; }
static inline KodI kod_cikar(KodI a, KodI b) { return (KodI){ikili_("-", T_I, a.d, b.d)}; }
static inline KodI kod_carp(KodI a, KodI b) { return (KodI){ikili_("*", T_I, a.d, b.d)}; }
static inline KodD kod_dtopla(KodD a, KodD b) { return (KodD){ikili_("+", T_D, a.d, b.d)}; }
static inline KodD kod_dcarp(KodD a, KodD b) { return (KodD){ikili_("*", T_D, a.d, b.d)}; }
static inline KodB kod_kucuk(KodI a, KodI b) { return (KodB){ikili_("<", T_B, a.d, b.d)}; }
static inline KodB kod_dkucuk(KodD a, KodD b) { return (KodB){ikili_("<", T_B, a.d, b.d)}; }
static inline KodI kod_eger(KodB k, KodI a, KodI b) { Dugum *d = dugum_('e', T_I); d->a = k.d; d->b = a.d; d->c = b.d; return (KodI){d}; }
static inline KodD kod_deger(KodB k, KodD a, KodD b) { Dugum *d = dugum_('e', T_D); d->a = k.d; d->b = a.d; d->c = b.d; return (KodD){d}; }
static inline KodD kod_cevir(KodI a) { Dugum *d = dugum_('c', T_D); d->a = a.d; return (KodD){d}; }

/* ---- fonksiyonlar ve degiskenler ---- */
static Fonk *fonk_ac(const char *ad, Tip donus) {
    Fonk *f = calloc(1, sizeof *f);
    snprintf(f->ad, sizeof f->ad, "%s", ad); f->donus = donus;
    f->g = open_memstream(&f->govde, &f->gboy);
    return f;
}
static Dugum *degisken_(Fonk *f, Tip t) { Dugum *d = dugum_('v', t); d->no = f->ndeg++; d->sahip = f; return d; }
static inline KodI param_i(Fonk *f) { f->ptip[f->nparam++] = T_I; return (KodI){degisken_(f, T_I)}; }
static inline KodD param_d(Fonk *f) { f->ptip[f->nparam++] = T_D; return (KodD){degisken_(f, T_D)}; }

static const char *tip_c(Tip t) { return t == T_I ? "int64_t" : t == T_D ? "double" : "int"; }
static Fonk *yazilan;            /* kapsam denetimi: yazilmakta olan fonksiyon */
static void yaz_(FILE *o, Dugum *d) {
    switch (d->tur) {
    case 'k':
        if (d->tip == T_D) fprintf(o, "%.17g", d->d);
        else if (d->i >= -2147483647 && d->i <= 2147483647) fprintf(o, "%lld", (long long)d->i);
        else fprintf(o, "INT64_C(%lld)", (long long)d->i);
        return;
    case 'v':
        if (d->sahip != yazilan) { fprintf(stderr, "kapsam hatasi: %s'nin v%d degiskeni %s icinde kullanildi\n", d->sahip->ad, d->no, yazilan->ad); exit(1); }
        fprintf(o, "v%d", d->no); return;
    case 'o':
        if (d->tip == T_I) {                      /* tasma tanimli olsun: isaretsiz aritmetik (Ders 18.6) */
            fprintf(o, "%s(", d->op[0] == '+' ? "TOPLA" : d->op[0] == '-' ? "CIKAR" : "CARP");
            yaz_(o, d->a); fputs(", ", o); yaz_(o, d->b); fputc(')', o);
        } else { fputc('(', o); yaz_(o, d->a); fprintf(o, " %s ", d->op); yaz_(o, d->b); fputc(')', o); }
        return;
    case 'e': fputc('(', o); yaz_(o, d->a); fputs(" ? ", o); yaz_(o, d->b); fputs(" : ", o); yaz_(o, d->c); fputc(')', o); return;
    case 'c': fputs("((double)", o); yaz_(o, d->a); fputc(')', o); return;
    }
}
/* let: e'yi bir kez hesapla, taze degiskeni dondur. Kodun kopyalanmasini onler. */
static Dugum *bagla_(Fonk *f, Dugum *e) {
    if (e->tur == 'v' || e->tur == 'k') return e;            /* zaten basit */
    Dugum *v = degisken_(f, e->tip);
    Fonk *eski = yazilan; yazilan = f;
    fprintf(f->g, "    const %s v%d = ", tip_c(e->tip), v->no); yaz_(f->g, e); fputs(";\n", f->g);
    yazilan = eski;
    return v;
}
static inline KodI kod_bagla(Fonk *f, KodI e) { return (KodI){bagla_(f, e.d)}; }
static inline KodD kod_dbagla(Fonk *f, KodD e) { return (KodD){bagla_(f, e.d)}; }
static inline void bitir_i(Fonk *f, KodI e) { f->sonuc = e.d; }
static inline void bitir_d(Fonk *f, KodD e) { f->sonuc = e.d; }

/* fonksiyonun C kaynagi */
static void fonk_yaz(FILE *o, Fonk *f) {
    fflush(f->g);
    fprintf(o, "%s %s(", tip_c(f->donus), f->ad);
    for (int i = 0; i < f->nparam; i++) fprintf(o, "%s%s v%d", i ? ", " : "", tip_c(f->ptip[i]), i);
    fprintf(o, ") {\n%s    return ", f->govde);
    Fonk *eski = yazilan; yazilan = f; yaz_(o, f->sonuc); yazilan = eski;
    fprintf(o, ";\n}\n");
}

#define ASAMA_ONSOZ "#include <stdint.h>\n" \
    "#define TOPLA(a, b) ((int64_t)((uint64_t)(a) + (uint64_t)(b)))\n" \
    "#define CIKAR(a, b) ((int64_t)((uint64_t)(a) - (uint64_t)(b)))\n" \
    "#define CARP(a, b) ((int64_t)((uint64_t)(a) * (uint64_t)(b)))\n"
/* run: yaz, derle, yukle. Donus: fonksiyon isaretcisi (cagiran dogru tipe cevirir). */
static double asama_derleme_ms;
static void *derle(Fonk *f) {
    static int sayac;
    char c[256], so[256], komut[1024];
    snprintf(c, sizeof c, "/tmp/asama_%d_%d.c", (int)getpid(), sayac);
    snprintf(so, sizeof so, "/tmp/asama_%d_%d.so", (int)getpid(), sayac++);
    FILE *o = fopen(c, "w");
    fputs(ASAMA_ONSOZ, o);
    fonk_yaz(o, f);
    fclose(o);
    struct timespec t0, t1; clock_gettime(CLOCK_MONOTONIC, &t0);
    snprintf(komut, sizeof komut, "cc -O2 -shared -fPIC -o %s %s", so, c);
    if (system(komut) != 0) { fprintf(stderr, "derleme basarisiz: %s\n", c); exit(1); }
    void *h = dlopen(so, RTLD_NOW);
    if (!h) { fprintf(stderr, "dlopen: %s\n", dlerror()); exit(1); }
    void *p = dlsym(h, f->ad);
    clock_gettime(CLOCK_MONOTONIC, &t1);
    asama_derleme_ms = (t1.tv_sec - t0.tv_sec) * 1e3 + (t1.tv_nsec - t0.tv_nsec) * 1e-6;
    remove(c); remove(so);
    return p;
}
#endif
```

</details>
