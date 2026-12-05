---
title: "16.1 Ara temsil (IR) tasarımı"
description: "Ön yüz ile arka yüz arasındaki dil: neden bir ara temsile ihtiyaç var; AST, yığın tabanlı bytecode, üç adresli kod ve graf IR'ları aynı fonksiyon üzerinde yan yana; yüksek, orta ve düşük seviyeli IR; Clang'ın LLVM IR'ı -O0 ve -O1'de; MiniC derleyicisinin C++'a taşınması; MiniC IR'ının tasarımı: tipler, işlemler, işlenenler, komutlar, bloklar; ve bütün Faz 16'nın üzerinde çalışacağı geçiş sürücüsü."
---

Faz 15'te MiniC kaynak kodunu bir AST'ye, AST'yi de doğrudan çalıştırılabilir bir bytecode'a çevirdik. Bu ikisinin arasında hiçbir optimizasyon yoktu: `s = s + i` her seferinde iki değişkeni bellekten okuyup sonucu belleğe geri yazıyordu. Faz 16'nın konusu bu boşluk: **orta katman**. Bir derleyicinin hızlı kod üreten kısmı burada yaşar. Ön yüz dili anlar, arka yüz makineyi tanır; orta katman ise ikisini de tanımayan, yalnızca **programın anlamını koruyarak onu daha ucuz bir programa çeviren** analizlerden ve dönüşümlerden oluşur. Bunların hepsi bir **ara temsil** (intermediate representation, IR) üzerinde çalışır. Bu derste IR'ın neden gerektiğini, nasıl tasarlandığını ve MiniC'nin kendi IR'ını görüyoruz.

---

## 1. Neden bir ara temsil

Bir derleyicinin *m* kaynak dili ve *n* hedef makinesi varsa, her dili her makineye doğrudan çeviren *m · n* derleyici yazmak gerekir. Aradaki ortak bir dil bu sayıyı *m + n*'ye indirir: her ön yüz IR üretir, her arka yüz IR tüketir. GCC (C, C++, Fortran, Ada, Go → GIMPLE → x86, ARM, RISC-V...) ve LLVM (Clang, Rust, Swift, Julia → LLVM IR → onlarca hedef) bu fikrin üzerine kurulu.

Daha önemli bir sebep var: **optimizasyon kaynak dilde ya da makine kodunda zor**. Kaynak dilde `a[i]` bir ifade; içinde bir çarpma, bir toplama ve bir bellek okuması saklı ve bunlar ayrı ayrı optimize edilemiyor. Makine kodunda ise her şey yazmaç adlarına ve adresleme modlarına gömülü; hangi değerin nereden geldiğini görmek zor. İyi bir IR ikisinin arasında durur:

- her işlem açık ve tek tek görünür (`a[i]` → çarp, topla, yükle),
- değerler adlandırılmış ve sayısız (yazmaç sınırı yok),
- kontrol akışı açık (atlamalar ve bloklar),
- ama makineye özgü ayrıntılar (yazmaç sayısı, komut kodlaması, çağrı kuralı) henüz yok.

## 2. Aynı fonksiyon, dört temsil

Bu dersin örneği 1'den n'e kadar toplayan küçük bir fonksiyon:

```c
#include <stdio.h>
int toplam(int n) {
    int s = 0, i = 1;
    while (i <= n) {
        s = s + i;
        i = i + 1;
    }
    return s;
}
int main(void) { printf("%d\n", toplam(100)); return 0; }
```

**AST** (Ders 15.8). Kaynağa en yakın temsil: ağaç, programın sözdizimsel yapısını korur. Tip denetimi ve ad çözümleme için ideal, optimizasyon için değil: `s + i`'nin hesaplanması ile `s`'ye yazılması aynı düğümün iki parçası.

```text
$ ./minic -agac ornekler/f16/toplam.c
FONKSIYON toplam 'int (int)'
`-BLOK
  |-YEREL s 'int'
  | `-SAYI 0
  |-YEREL i 'int'
  | `-SAYI 1
  |-IKEN
  | |-IKILI <=
  | | |-AD i
  | | `-AD n
  | `-BLOK
  |   |-IFADE
  |   | `-ATAMA
  |   |   |-AD s
  |   |   `-IKILI +
  |   |     |-AD s
  |   |     `-AD i
  |   `-IFADE
  |     `-ATAMA
  |       |-AD i
  |       `-IKILI +
  |         |-AD i
  |         `-SAYI 1
  `-DON
    `-AD s
```

**Yığın tabanlı bytecode** (Ders 15.20). Sanal makine için tasarlandı: kısa ve hızlı çözülüyor. Ama değerler adsız; bir değerin nerede kullanıldığını bulmak için yığını kafada simüle etmek gerekiyor. 53 kelimelik kodun içinde `s` ve `i` her seferinde bellekten okunuyor:

```text
$ ./minic -bc=toplam ornekler/f16/toplam.c
toplam:  (cerceve 16 bayt)
     0  YEREL_ADR    8
     2  SABIT        0
     4  YAZ4
     5  POP
     6  YEREL_ADR    12
     8  SABIT        1
    10  YAZ4
    11  POP
    12  YEREL_ADR    12
    14  OKU4
    15  YEREL_ADR    0
    17  OKU4
    18  KE
    19  ATLA_SIFIRSA 46
    21  YEREL_ADR    8
    23  YEREL_ADR    8
    25  OKU4
    26  YEREL_ADR    12
    28  OKU4
   ...
```

**Üç adresli kod** (three-address code, TAC). Her komut en fazla bir sonuç ve iki işlenen taşıyor: `x = y op z`. Ders 16.2'de yazacağımız MiniC IR'ı:

```text
$ ./minic -ir -f=toplam ornekler/f16/toplam.c
fonk toplam(n)
    n = param 0
    s = 0
    i = 1
L0:
    t1 = ke.i32 i, n
    dal t1, L1, L2
L1:
    s = topla.i32 s, i
    i = topla.i32 i, 1
    atla L0
L2:
    don s
    don 0
```

Değerlerin adı var (`t1`, `s`, `i`), işlemler tek tek görünüyor ve `s`, `i`, `n` artık bellekte değil, sayısız "sanal yazmaçta". Sondaki ikinci `don 0` fonksiyonun sonundan düşme durumu için eklenmiş ve hiçbir yoldan ulaşılamıyor; Ders 16.3'te kontrol akış grafını kurarken silinecek.

**Graf IR'lar.** Üç adresli kodun komutları bir listede sıralı. Bazı derleyiciler sırayı tamamen bırakıp yalnızca bağımlılıkları tutar: her değer onu hesaplayan işlemin düğümüdür ve kenarlar "bu değer şunu kullanır" demektir. Cliff Click'in **sea of nodes** temsili (Java HotSpot'un C2 derleyicisi, V8'in eski TurboFan'ı) kontrol akışını da aynı grafa düğüm olarak katar. Bu fazda kullanacağımız **SSA** biçimi (Ders 16.8), üç adresli koda değer grafının en önemli özelliğini ekler: her değerin tek bir tanımı olur, tanım-kullanım ilişkisi doğrudan isimden okunur.

## 3. Seviyeler

Gerçek derleyiciler tek bir IR kullanmaz; programı adım adım alçaltan bir IR dizisi kullanır:

| Seviye | Ne taşır | Örnek |
| --- | --- | --- |
| Yüksek (HIR) | kaynak dilin yapıları: döngüler, dizi indisleri, tipler | Clang AST, GCC GENERIC, Rust HIR/MIR, MLIR'ın `affine` lehçesi |
| Orta (MIR) | dilden bağımsız işlemler, sınırsız yazmaç, CFG | LLVM IR, GCC GIMPLE, MiniC IR |
| Düşük (LIR) | hedef makinenin komutları, gerçek yazmaçlar, yığın çerçevesi | LLVM MachineIR, GCC RTL |

Seviye seçimi hangi optimizasyonun kolay olduğunu belirler. Döngü değiştirme (Ders 16.17) için döngünün ve dizi indislerinin görünmesi gerekir: yüksek seviye. Ortak alt ifade eliminasyonu için `a[i]`'nin adres hesabının ayrı bir komut olması gerekir: orta seviye. Komut zamanlaması için gerçek komutlar ve gecikmeleri gerekir: düşük seviye. Ders 16.18'deki bağımlılık analizi bu yüzden kaynaktaki döngülere en yakın bilgiyle çalışır.

Clang'ın ürettiği LLVM IR'a bakalım. `-O0`'da her yerel değişken bir `alloca` ile bellekte; her okuma bir `load`, her yazma bir `store`:

```text
$ clang -O0 -S -emit-llvm -o - ornekler/f16/toplam.c
define i32 @toplam(i32 noundef %0) #0 {
  %2 = alloca i32, align 4
  %3 = alloca i32, align 4
  %4 = alloca i32, align 4
  store i32 %0, ptr %2, align 4
  store i32 0, ptr %3, align 4
  store i32 1, ptr %4, align 4
  br label %5

5:                                                ; preds = %9, %1
  %6 = load i32, ptr %4, align 4
  %7 = load i32, ptr %2, align 4
  %8 = icmp sle i32 %6, %7
  br i1 %8, label %9, label %15

9:                                                ; preds = %5
  %10 = load i32, ptr %3, align 4
  %11 = load i32, ptr %4, align 4
  %12 = add nsw i32 %10, %11
  store i32 %12, ptr %3, align 4
  %13 = load i32, ptr %4, align 4
  %14 = add nsw i32 %13, 1
  store i32 %14, ptr %4, align 4
  br label %5, !llvm.loop !5

15:                                               ; preds = %5
  %16 = load i32, ptr %3, align 4
  ret i32 %16
}
```

Bu, bizim bytecode'umuzun durumu: değişkenler bellekte. LLVM'in ilk işlerinden biri (`mem2reg` geçişi) adresi alınmayan değişkenleri yazmaçlara taşıyıp SSA'ya çevirmek. Bizim IR'ımız bunu Ders 16.2'deki indirgemede yapıyor. `-O1`'de ise bambaşka bir şey çıkıyor:

```text
$ clang -O1 -S -emit-llvm -o - ornekler/f16/toplam.c
define i32 @toplam(i32 noundef %0) local_unnamed_addr #0 {
  %2 = icmp slt i32 %0, 1
  br i1 %2, label %14, label %3

3:                                                ; preds = %1
  %4 = shl nuw i32 %0, 1
  %5 = add nsw i32 %0, -1
  %6 = zext nneg i32 %5 to i33
  %7 = add nsw i32 %0, -2
  %8 = zext i32 %7 to i33
  %9 = mul i33 %6, %8
  %10 = lshr i33 %9, 1
  %11 = trunc nuw i33 %10 to i32
  %12 = add i32 %4, %11
  %13 = add i32 %12, -1
  br label %14

14:                                               ; preds = %3, %1
  %15 = phi i32 [ 0, %1 ], [ %13, %3 ]
  ret i32 %15
}
```

Döngü yok olmuş. LLVM'in **scalar evolution** analizi `s`'nin her turda `i` kadar, `i`'nin her turda 1 artan bir dizi olduğunu fark edip toplamı kapalı biçimde, aşağı yukarı *n(n+1)/2* olarak hesaplıyor (taşmayı önlemek için 33 bitlik ara değerlerle). Bu fazın sonunda MiniC böyle bir şey yapmayacak, ama bunun hangi analizlerin üzerine kurulduğunu göreceğiz: indüksiyon değişkenleri (Ders 16.16), SSA (Ders 16.8) ve döngü analizi (Ders 16.15).

## 4. MiniC derleyicisi C++'a taşınıyor

Faz 15'teki derleyici C ile yazılmıştı. Orta katmanın veri yapıları (değişken uzunluklu komut listeleri, kümeler, eşlemeler, birbirine işaret eden bloklar) C'de elle yazılırsa kodun yarısı bellek yönetimi olur. Bu yüzden MiniC derleyicisi C++20'ye taşınıyor: ön yüz neredeyse aynı kalıyor, orta katman `std::vector`, `std::map`, `std::set` ve `std::unique_ptr` ile yazılıyor.

Taşımanın ilk adımı dosyaların uzantısını `.c`'den `.cpp`'ye çevirip `clang++` ile derlemek. C ile C++ arasındaki fark burada somut olarak görünüyor: 11 dosyanın 9'unda toplam 23 derleme hatası çıktı. Hepsi iki kurala aitti:

- **`void *` örtük dönüşmez.** C'de `Dugum *d = arena_al(sizeof *d);` geçerli; C++'ta `void *`'dan başka bir işaretçiye dönüşüm açıkça yazılmalı. 21 hata buydu. Arena ayırmaları için `minic.h`'ye küçük bir şablon eklendi, `malloc`/`realloc` çağrılarına da açık dönüşüm yazıldı:

  ```cpp
  template <class T> T *yeni() { return static_cast<T *>(arena_al(sizeof(T))); }   /* sifirlanmis bir T */
  ```

- **`enum` üzerinde `++` yok.** `for (TokTur t = K_BREAK; t <= K_WHILE; t++)` C++'ta hata: enum bir tamsayı değil, ayrı bir tip. `t = (TokTur)(t + 1)` oldu.

Hatalar bitince `-Wall -Wextra` uyarıları kaldı: dizgi sabitinin `char *`'a atanması (C++'ta dizgi sabiti `const char[]`), C'nin `(Konum){...}` bileşik sabitleri (C++'ta `Konum{...}`), ve eksik alanlı belirlenmiş ilklendiriciler. Hepsi düzeltildikten sonra ön yüzde 11 dosyada toplam yaklaşık 40 satır değişti ve Faz 15'in testleri aynen geçti:

```text
$ make && ./test.sh
8 test gecti, 0 test kaldi
```

Bir de ön yüze küçük bir ekleme yapıldı: `Param` yapısı artık parametrenin sembolünü de tutuyor (`struct Sembol *sembol`). Orta katman, parametrelerin hangi sembolle kullanıldığını bilmek zorunda.

## 5. MiniC IR'ı

Tasarım kararları:

1. **Üç adresli kod, sınırsız sanal yazmaç.** Her komut en fazla bir yazmaç tanımlar.
2. **İşlenen ya bir yazmaç ya bir sabit.** `t = topla.i32 x, 1`'de 1 için ayrı bir "sabit yükle" komutu yok. Bu, sabit katlama ve yayılımı basitleştirir.
3. **Tipler yalnızca genişlik ve işaret bilir.** `i8`, `i32`, `u32`, `i64`, `ptr`. Struct'lar ve diziler IR'da yok: onlar adresleriyle temsil ediliyor; alan erişimi bir adres toplaması, struct ataması bir `blokkopya`. Bu, LLVM IR'ın "opaque pointer" kararıyla aynı yönde.
4. **Aritmetiğin tek tanımı.** Ders 15.19'da yorumlayıcı, sanal makine ve sabit katlama aynı `aritmetik()` fonksiyonunu kullanıyordu. IR da öyle: `topla.i32 x, y`'nin anlamı `aritmetik(P_ARTI, x, y, int)`. Böylece bir optimizasyonun derleme zamanında hesapladığı değer, çalışma zamanında hesaplanacak olanla bit bit aynı.
5. **Bellek açık.** Adresi alınan, dizi ya da struct olan yereller çerçevede kalıyor; onlara `cerceve` ile adres alınıp `yukle`/`sakla` ile erişiliyor. Adresi hiç alınmayan skalerler yazmaçlarda yaşıyor.
6. **Kontrol akışı açık.** Her blok tek bir sonlandırıcıyla biter: `atla`, `dal` ya da `don`.

İşlem kümesi bir X-makrosu (Ders 15.20'deki bytecode gibi):

```cpp
/* ---- islemler ---- */
#define IR_ISLEMLER(X) \
    X(kopya)      /* h = a */ \
    X(param)      /* h = k'inci arguman */ \
    X(global)     /* h = global degiskenin adresi (k, ad) */ \
    X(cerceve)    /* h = fp + k: bellekteki yerel degiskenin adresi */ \
    X(topla) X(cikar) X(carp) X(bol) X(mod) X(ve) X(veya) X(xveya) X(sola) X(saga) \
    X(esit) X(esitd) X(kucuk) X(ke) X(buyuk) X(be)      /* karsilastirmalar: sonuc i32 0/1 */ \
    X(neg) X(tumle) X(degil) \
    X(donustur)   /* h = a'yi tip genisligine indir/genislet */ \
    X(yukle)      /* h = [a] */ \
    X(sakla)      /* [a] = b */ \
    X(blokkopya)  /* [a] = [b], k bayt (struct atamasi) */ \
    X(sifirla)    /* [a] = 0, k bayt */ \
    X(cagir)      /* h = f(a...) */ \
    X(phi)        /* h = phi(a[i] <- b[i]) */ \
    X(etiket)     /* dogrusal kodda: L(k) */ \
    X(atla)       /* atla L */ \
    X(dal)        /* dal a, L1, L2: a sifir degilse L1 */ \
    X(don)        /* don a */

#define IR_ENUM(ad) ad,
enum class Op : uint8_t { IR_ISLEMLER(IR_ENUM) sayisi };
#undef IR_ENUM
extern const char *OP_ADLARI[];
bool ikili_mi(Op o);                   /* topla..be */
bool karsilastirma_mi(Op o);
bool sonlandirici_mi(Op o);            /* atla, dal, don */
bool yan_etkili_mi(Op o);              /* silinemeyen: sakla, blokkopya, sifirla, cagir, sonlandiricilar */
bool tuzakli_mi(Op o);                 /* calisma hatasi verebilen: bol, mod (sifira bolme), yukle */
Op islem_op(TokTur t);                 /* P_ARTI -> topla ... */
TokTur op_islec(Op o);
```

İşlenenler, komutlar, bloklar ve fonksiyonlar:

```cpp
/* ---- islenen: yazmac ya da sabit ---- */
struct Isl {
    int r = -1;                        /* yazmac numarasi; -1 ise sabit */
    int64_t s = 0;
    bool sabit() const { return r < 0; }
    static Isl Y(int r) { Isl i; i.r = r; return i; }
    static Isl S(int64_t v) { Isl i; i.s = v; return i; }
    bool operator==(const Isl &o) const { return r == o.r && (r >= 0 || s == o.s); }
};

struct Blok;
struct Komut {
    Op op;
    explicit Komut(Op o = Op::kopya) : op(o) {}
    IT tip = IT::yok;                  /* ikili/tekli: islem tipi; yukle/sakla: bellekteki tip; donustur: hedef tip */
    int h = -1;                        /* tanimlanan yazmac (-1: yok) */
    std::vector<Isl> a;                /* islenenler */
    int64_t k = 0;                     /* sabit, param no, cerceve ofseti, global adres, bayt sayisi, etiket no */
    Sembol *f = nullptr;               /* cagir: fonksiyon ya da yerlesik */
    const char *ad = nullptr;          /* global: degiskenin adi */
    int et[2] = {-1, -1};              /* dogrusal kod: atla/dal hedef etiketleri */
    std::vector<Blok *> b;             /* CFG: atla 1, dal 2 hedef; phi: her islenenin geldigi blok */
};

struct Blok {
    int no;                            /* fonksiyon icinde benzersiz, yazdirilan ad: B<no> */
    std::vector<Komut> k;              /* phi'ler basta, sonlandirici sonda */
    std::vector<Blok *> onc, son;      /* oncul ve ardil bloklar */
    int sira = -1;                     /* analizlerin kullandigi gecici sira numarasi */
    Komut &sonlandirici() { return k.back(); }
};

struct Yazmac {
    std::string ad;
    IT tip;
    bool degisken;                     /* kaynak koddaki bir degisken (birden cok kez atanabilir) */
    int kaynak = -1;                   /* SSA'da: hangi degiskenin surumu */
};

struct Fonksiyon {
    Sembol *s;
    std::vector<Yazmac> yz;
    std::vector<Komut> dogrusal;       /* indirgemenin ciktisi (Ders 16.2) */
    std::vector<std::unique_ptr<Blok>> bloklar;   /* bloklar[0] giris blogu (Ders 16.3) */
    int cerceve_boyu = 0;              /* bellekte kalan yereller icin */
    int sonraki_blok = 0;
    bool ssa = false;

    int yeni_yazmac(const std::string &ad, IT tip, bool degisken = false);
    Blok *yeni_blok();
    Blok *giris() { return bloklar[0].get(); }
    std::string yazmac_adi(int r) const;
};

struct Program { std::vector<std::unique_ptr<Fonksiyon>> fonk; };   /* Sembol::no sirasiyla; govdesizler bos */
```

Bir komutun bütün alanları her işlem için anlamlı değil (`k` bir `cerceve` için ofset, bir `blokkopya` için bayt sayısı); bu, IR'ı tek bir düz yapıyla temsil etmenin bedeli. LLVM her işlem için ayrı bir sınıf kullanır (`BinaryOperator`, `LoadInst`, `PHINode`...); bizim 34 işlemimiz için tek yapı daha okunaklı.

`Blok`'ta öncül (`onc`) ve ardıl (`son`) listeleri ayrıca tutuluyor ama bunlar sonlandırıcılardan türetilebilir bilgi; bir geçiş atlamaları değiştirdiğinde `kenarlari_yenile` ile yeniden kuruluyor. `phi` komutu Ders 16.8'de, `etiket` ve `et` alanları Ders 16.2–16.3'te, yalnızca doğrusal kodda kullanılıyor.

**Doğrulayıcı.** Her geçişten sonra `dogrula` IR'ın yapısal tutarlılığını denetliyor: her blok bir sonlandırıcıyla bitiyor mu, phi'ler başta mı, öncül listeleri sonlandırıcılarla uyuşuyor mu, SSA'da her yazmaç bir kez mi tanımlanıyor ve her kullanım tanımı tarafından baskınlanıyor mu (Ders 16.7). LLVM'in `-verify` geçişi aynı işi görür. Bu fazda yazdığımız her geçişin hatası önce burada yakalandı.

## 6. Geçiş sürücüsü

Orta katman bir **geçişler** dizisi: her biri IR'ı alır, dönüştürür ve kaç değişiklik yaptığını söyler. Analizler ise yalnızca sonuçlarını yazar. Sürücü ikisini de adlarıyla çağırıyor:

```cpp
/* gecis.h: orta katmanin surucusu: gecisler ve analizler adlariyla cagrilir (Ders 16.1). */
#ifndef GECIS_H
#define GECIS_H
#include <string>
#include <vector>
#include "ir.h"

struct IrSecenek {
    bool etkin = false, ir = false, cfg = false, cfg_iz = false, dot = false, calistir = false, sayac = false, iz = false;
    std::vector<std::string> gecisler, analizler;
    const char *f = nullptr;                   /* yalnizca bu fonksiyon */
};
bool ir_secenegi(const char *arg, IrSecenek &s);
int orta_katman(IrSecenek &s);

/* Bir gecis bir fonksiyonu (ya da butun programi) donusturur ve kac degisiklik yaptigini dondurur. */
struct Gecis {
    const char *ad;
    int (*fonk)(Fonksiyon &);
    int (*program)(Program &);
    const char *aciklama;
};
/* Bir analiz yalnizca sonucunu yazar. */
struct Analiz { const char *ad; void (*fonk)(Fonksiyon &); void (*program)(Program &); const char *aciklama; };
extern bool gecis_izi;                         /* -iz: gecisler ne yaptiklarini anlatsin */
#endif
```

Komut satırı:

```text
$ ./minic
orta katman (Faz 16):
  -ir         dogrusal uc adresli kod
  -cfg        temel bloklar ve kontrol akis grafi (-cfg-iz: liderlerle)
  -p=a,b,..   CFG uzerinde sirayla calisacak gecisler (-p=liste: hepsi)
  -analiz=x   bir analizin sonucunu yaz (-analiz=liste: hepsi)
  -dot        CFG'yi Graphviz biciminde yaz
  -calistir   IR'i IR yorumlayicisinda calistir (-sayac: calisan komutlari say)
  -f=ad       yalnizca bu fonksiyonu yaz
```

Faz boyunca her ders bu tablolara satır ekliyor. Fazın sonundaki hali:

```text
$ ./minic -p=liste
  ssa            SSA'ya gecis: Cytron, budanmis
  ssa-minimal    SSA'ya gecis: Cytron, minimal
  ssa-yari       SSA'ya gecis: Cytron, yari budanmis
  ssa-braun      SSA'ya gecis: Braun ve digerleri
  kopya          SSA'da kopya yayma
  cikis-saf      SSA'dan cikis: onculde kopya (saf)
  cikis          SSA'dan cikis: kritik kenar + paralel kopya
  birlestir      kopya birlestirme: cakismayan yazmaclari tek yazmac yap
  katla          sabit katlama
  cebir          cebirsel sadelestirme
  lvn            yerel deger numaralandirma
  gozetleme      gozetleme deligi: carpma/bolme yerine kaydirma, atlama zincirleri
  sccp           seyrek kosullu sabit yayilimi
  sabit-yay      kosulsuz sabit yayilimi (butun kenarlar calisabilir)
  dce            olu kod: kullanilmayan tanimlar
  adce           agresif olu kod: kontrol bagimliligiyla
  cfg-sade       CFG sadelestirme
  gvn            baskinlik agacinda deger numaralandirma
  onbaslik       her donguye bir onbaslik blogu
  licm           dongu degismezlerini disari alma
  guc-azalt      induksiyon degiskenleriyle guc azaltma
  ac4            en ic donguleri 4 kez acma (SSA disinda)
  tam-ac         sabit sayida donen kucuk donguleri tamamen acma (SSA disinda)
  satir-ici      kucuk ve tek yerden cagrilan fonksiyonlari satir ici acma
  O              standart sira (Ders 16.22)
```

Bir boru hattı (pipeline) bu adların virgülle ayrılmış bir listesi: `-p=ssa,sccp,dce,cikis`. LLVM'in `opt -passes=mem2reg,sccp,dce` arayüzüyle aynı fikir. Her geçişten sonra doğrulayıcı çalışıyor ve `-calistir` IR'ı Ders 16.2'deki IR yorumlayıcısıyla çalıştırıyor, böylece her geçiş hem yapı hem anlam açısından sınanabiliyor.

---

## Alıştırmalar

**1** – `clang -O1 -S -emit-llvm` çıktısında `toplam`'ın kapalı biçimini çöz: `%4`'ten `%13`'e kadar olan komutların hesapladığı değeri *n* cinsinden yaz ve *n*(*n*+1)/2'ye eşit olduğunu göster. Neden 33 bitlik ara değerler kullanılıyor?

**2** – Aynı fonksiyonu `int` yerine `unsigned` ile yaz ve `-O1` çıktısına yeniden bak. Döngü yine kapalı biçime dönüşüyor mu? `nsw` ("no signed wrap") bayrağı ne anlatıyor?

**3** – MiniC IR'ında `a[i] = a[i] + 1` (a yerel bir `int` dizisi) kaç komut tutar? Önce kağıt üzerinde yaz, sonra `-ir` ile karşılaştır.

**4** – IR'ımızda struct tipi yok. Bunun kaybettirdiği bir optimizasyon düşün. (İpucu: iki işaretçinin aynı yeri gösterip gösteremeyeceği, Ders 16.20.)

<details>
<summary>Cevaplar</summary>

**1** – `%4 = 2n`, `%6 = n − 1`, `%8 = n − 2`, `%10 = (n−1)(n−2)/2`, sonuç `2n + (n−1)(n−2)/2 − 1`. Açınca (n² − 3n + 2)/2 + 2n − 1 = (n² + n)/2. (n−1)(n−2) çarpımı 32 bite sığmayabilir; ama 2'ye bölününce sığar. Çarpımı 33 bitte yapıp sonra kaydırmak taşmadan doğru sonucu verir.

**2** – Clang 23'te döngü yine kapalı biçime dönüşüyor, ama araya `@llvm.umax.i32(n + 1, 2)` giriyor ve hiçbir toplamada `nsw` yok. `unsigned` aritmetiği sarmalı (Ders 3), bu yüzden LLVM `i + 1`'in taşmayacağını varsayamıyor. `n == UINT_MAX` için `i <= n` hep doğru ve döngü hiç bitmiyor; C11'in 6.8.5p6 maddesi, yan etkisi olmayan ve koşulu sabit olmayan bir döngünün biteceğini varsaymaya izin veriyor, bu yüzden derleyici bu durumda da bir değer döndürebiliyor. `nsw` ("no signed wrap"), bir işaretli toplamanın taşmadığı (taşarsa tanımsız davranış olduğu) bilgisini sonraki optimizasyonlara taşıyan bayrak.

**3** – Dokuz komut. `-ir` önce sol tarafın adresini hesaplıyor (`cerceve 0`, `carp.i64 i, 4`, `topla.ptr`), sonra sağ tarafın adresini yeniden (`cerceve 0`, `carp.i64 i, 4`, `topla.ptr`), ardından `yukle.i32`, `topla.i32` ve `sakla.i32`. Sol ve sağ taraf ayrı ayrı indirgendiği için adres hesabı iki kez yapılıyor; Ders 16.10'daki yerel değer numaralandırma ikinci hesabı siliyor.

**4** – Tip tabanlı takma ad analizi (TBAA): `struct A *p` ve `struct B *q` C'nin katı takma ad kuralına göre aynı nesneyi gösteremez. Tipleri IR'dan atınca bu bilgi kaybolur. LLVM bu yüzden tip bilgisini komutlara "metadata" olarak ekler (`!tbaa`).

</details>

---

## Kaynaklar

- Keith Cooper ve Linda Torczon, *Engineering a Compiler*, 3. baskı, Bölüm 4 ("Intermediate Representations").
- Steven Muchnick, *Advanced Compiler Design and Implementation*, Bölüm 4.
- Chris Lattner ve Vikram Adve, "LLVM: A Compilation Framework for Lifelong Program Analysis & Transformation", CGO 2004.
- LLVM Language Reference Manual: `llvm.org/docs/LangRef.html`.
- Cliff Click ve Michael Paleczny, "A Simple Graph-Based Intermediate Representation", IR '95.

**Sıradaki ders:** AST'den üç adresli koda. Tipli AST'yi IR'a indiren geçiş: yazmaca yükseltme, ifadeler, kısa devre `&&`/`||`, döngüler ve `switch`; ve her optimizasyonu sınamak için bir IR yorumlayıcısı.
