---
title: "18.10 Üretilen kodda hata ayıklama"
description: "Üretilen koddaki bir hatayı kullanıcının yazdığı DSL dosyasına geri eşlemek: C'nin #line yönergesi ve derleyicinin sunduğu konum; üreticinin #line yazması ve C dosyasına geri dönmesi; derleyici uyarılarının DSL satırını göstermesi; DWARF satır tablosunda DSL dosyası; LLDB ile DSL satırına kesme noktası koymak, değişkenlere bakmak ve geri izleme; kaynak haritaları ve sınırları."
---

Ders 18.6'dan beri üretilen kodu okuduk ama kullanıcının okuması gerekmiyordu: kullanıcı DSL'i yazıyor, araç C'yi üretiyor, derleyici onu makine koduna çeviriyor. Bir şey ters gittiğinde ise bu katmanlar kullanıcının önüne çıkıyor: derleyici uyarısı `turnike.c:36`'yı gösteriyor, hata ayıklayıcı `Turnike_adim`'in içinde duruyor, kullanıcı yazmadığı bir dosyada kayboluyor. Bu ders, araçların üretilen kodu **görmezden gelip** DSL'i göstermesini sağlamanın yolunu anlatıyor.

---

## 1. `#line` yönergesi

C ön işlemcisinin bir yönergesi, derleyicinin "şu an hangi dosyanın hangi satırındayım" bilgisini değiştiriyor:

```c
#line 7 "turnike.prot"
```

Bundan sonraki satır derleyici için `turnike.prot`'un 7. satırı. Bu bilgi her yere yayılıyor: hata ve uyarı mesajlarına, `__FILE__` ve `__LINE__` makrolarına, `assert` mesajlarına ve hata ayıklama bilgisine (DWARF). Yönerge kod üreticileri için tasarlandı; yacc ve lex 1970'lerden beri kullanıyor, bison ve flex hâlâ kullanıyor (Ders 15.12'deki üretilmiş dosyalarda `#line` satırları vardı).

`prot c -satir` her eylemin ve koşulun önüne bir `#line` koyuyor:

```c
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
```

İki yönerge var: DSL satırına git (`dsl_satiri`) ve C dosyasına geri dön (`c_satirina_don`). Geri dönmek gerekli; yoksa `#line`'dan sonraki **bütün** satırlar (DSL'de karşılığı olmayan `switch`, `return`, kapanış parantezleri) DSL dosyasının satırları sanılır ve ardışık numaralar alır. Geri dönerken doğru satır numarasını yazabilmek için yazıcı kaç satır yazdığını sayıyor (Ders 18.7'deki `Yazici` yapısının `satir` alanı): bir sonraki satır C dosyasının `satir + 2`'nci satırı.

Üretilen kod:

```c
        case Turnike_O_jeton: {
            const int64_t p_deger = p[0]; (void)p_deger;
#line 7 "ornek/turnike.prot"
            if ((prot_topla(m->v_bakiye, p_deger) >= INT64_C(50))) {
#line 34 "uretilen/turnike_s.c"
#line 7 "ornek/turnike.prot"
                m->v_bakiye = prot_cikar(prot_topla(m->v_bakiye, p_deger), INT64_C(50));
#line 13 "ornek/turnike.prot"
                PROT_YAZDIR("kapi acildi\n");
#line 39 "uretilen/turnike_s.c"
                m->durum = Turnike_D_Acik;
                return 1;
        case Turnike_O_jeton: {
            const int64_t p_deger = p[0]; (void)p_deger;
```

`bakiye = bakiye + deger - 50` ataması `turnike.prot`'un 7. satırında, `kapi acildi` yazısı 13. satırda (Acik'in giriş eylemi): her C satırı, DSL'de **kendisini doğuran** satıra bağlandı.

## 2. Derleyici mesajları

Bir DSL eyleminde derleyicinin uyaracağı bir şey olsun. `-ham` kipinde (aritmetik yardımcıları olmadan, Ders 18.19'da ayrıntılı) sabit sıfıra bölme:

```text
# uyari.prot: derleyicinin uyaracagi bir eylem (ham aritmetikle)
makine Ortalama {
    olay ekle(x), sifirla;
    degisken toplam = 0, adet = 0, ort = 0;
    baslangic durum Calis {
        ekle -> Calis { toplam = toplam + x; adet = adet + 1; ort = toplam / adet; }
        sifirla -> Calis { toplam = 0; adet = 0; ort = toplam / 0; }
    }
}
```

`#line` olmadan:

```text
$ prot c uyari.prot uyari -ham && clang -Wall -c uyari.c
uretilen/uyari.c:36:37: warning: division by zero is undefined [-Wdivision-by-zero]
   36 |             m->v_ort = (m->v_toplam / INT64_C(0));
      |                                     ^ ~~~~~~~~~~
```

`#line` ile:

```text
$ prot c uyari.prot uyari -ham -satir && clang -Wall -c uyari.c
ornek/uyari.prot:7:37: warning: division by zero is undefined [-Wdivision-by-zero]
    7 |             m->v_ort = (m->v_toplam / INT64_C(0));
      |                                     ^ ~~~~~~~~~~
```

Mesaj artık `uyari.prot:7`'yi, kullanıcının `ort = toplam / 0` yazdığı satırı gösteriyor. Bir sınırlama görülüyor: dosya adı ve satır DSL'den geliyor ama sütun (37) ve gösterilen metin hâlâ C'nin (Clang kaynak parçasını kendi okuduğu tampondan basıyor). `#line` yalnızca satır düzeyinde bir eşleme veriyor; bir satırın içindeki konumu taşımıyor.

## 3. Hata ayıklama bilgisi

Derleyici `-g` ile derlerken her makine komutu için "bu komut hangi dosyanın hangi satırından geldi" bilgisini DWARF'ın **satır tablosuna** yazıyor. `#line` bu tabloya da yansıyor:

```text
$ clang -g -c turnike_s.c && dwarfdump --debug-line turnike_s.o
           name: "uretilen/turnike_s.c"
           name: "turnike_s.h"
           name: "_int64_t.h"
           name: "_uint64_t.h"
           name: "turnike_s.c"
           name: "turnike.prot"
...
0x00000000000000b0      7     29      5   0             0       0  is_stmt
0x00000000000000b4      7     32      5   0             0       0 
0x00000000000000b8      7     42      5   0             0       0 
0x00000000000000bc      7     18      5   0             0       0 
0x00000000000000c0      7     17      5   0             0       0 
```

Dosya tablosunda `turnike.prot` var; satır tablosunun dördüncü sütunu (dosya indisi) 5 olan satırlar makine kodu adreslerini DSL satırlarına bağlıyor. Hata ayıklayıcının kullandığı bilgi tam bu.

## 4. LLDB ile DSL düzeyinde

Üretilen makineyi birkaç olayla çalıştıran küçük bir program:

```c
/* surucu.c: uretilen turnikeyi birkac olayla calistirir (Ders 18.10) */
#include <stdio.h>
#include "turnike_s.h"
int main(void) {
    Turnike t;
    Turnike_baslat(&t);
    int64_t p[1];
    p[0] = 20; Turnike_adim(&t, Turnike_O_jeton, p);
    p[0] = 40; Turnike_adim(&t, Turnike_O_jeton, p);
    Turnike_adim(&t, Turnike_O_gec, NULL);
    printf("son durum: %s, bakiye %lld\n", Turnike_durum_adlari[t.durum], (long long)t.v_bakiye);
    return 0;
}
```

`-g -O0` ile derleyip LLDB'de **DSL dosyasının** 8. satırına bir kesme noktası koyalım (`Kilitli` durumunda, bakiye 50'ye ulaşmadığında çalışan geçiş):

```text
$ clang -g -O0 -o surucu surucu.c turnike_s.c
$ lldb --batch -o "breakpoint set -f turnike.prot -l 8" -o run -o "frame variable p_deger" \
       -o "p m->v_bakiye" -o "bt 3" -o continue surucu
(lldb) breakpoint set -f turnike.prot -l 8
Breakpoint 1: where = surucu`Turnike_adim + 228 at turnike.prot:8:38, address = 0x0000000100000694
(lldb) run
Process 36078 stopped
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 1.1
       frame #0: 0x0000000100000694 surucu`Turnike_adim(m=0x000000016fdfddf0, o=Turnike_O_jeton, p=0x000000016fdfde10) at turnike.prot:8:38
   5   	
   6   	    baslangic durum Kilitli {
   7   	        jeton [bakiye + deger >= 50] -> Acik { bakiye = bakiye + deger - 50; }
-> 8   	        jeton -> Kilitli { bakiye = bakiye + deger; yaz "bakiye", bakiye; }
    	                                     ^
   9   	        gec -> Kilitli { yaz "alarm: jetonsuz gecis"; }
   10  	        ariza -> Bozuk;
   11  	    }
(lldb) frame variable p_deger
(const int64_t) p_deger = 20
(lldb) p m->v_bakiye
(int64_t) 0
(lldb) bt 3
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 1.1
   * frame #0: 0x0000000100000694 surucu`Turnike_adim(m=0x000000016fdfddf0, o=Turnike_O_jeton, p=0x000000016fdfde10) at turnike.prot:8:38
     frame #1: 0x0000000100000500 surucu`main at surucu.c:8:16
     frame #2: 0x000000018ee354e4 dyld`start + 6992
(lldb) continue
bakiye 20
kapi acildi
son durum: Kilitli, bakiye 10
```

LLDB kesme noktasını `turnike.prot:8:38`'e koydu, programı orada durdurdu ve **DSL dosyasının satırlarını** gösterdi: ok 8. satırda. Geri izlemede (`bt`) `Turnike_adim`'in konumu `turnike.prot:8`, onu çağıran `main` ise `surucu.c:8`: iki dünya aynı yığında, her biri kendi kaynağıyla. Değişkenlere üretilen kodun adlarıyla bakılıyor: DSL'deki `deger` parametresi `p_deger`, `bakiye` değişkeni `m->v_bakiye` (Ders 18.9'daki önekler). Bu eşleme hata ayıklayıcı için görünmez; DSL kullanıcısının bilmesi gereken tek kural önekler.

Kesme noktası yalnızca bir kez tetiklendi: ikinci `jeton` (40) bakiyeyi 60'a çıkarıp koşullu geçişi (7. satır) seçti, 8. satıra hiç gelmedi.

## 5. Kaynak haritaları ve sınırlar

Aynı problem her derleyen dilde var ve çözümleri aynı fikrin çeşitleri:

- **JavaScript'in kaynak haritaları** (source maps): TypeScript ya da sıkıştırılmış JavaScript'ten özgün kaynağa satır **ve sütun** düzeyinde bir eşleme, ayrı bir JSON dosyasında. `#line`'dan daha ince, ama tarayıcının desteğini gerektiriyor.
- **JVM dilleri** (Kotlin, Scala) `SourceDebugExtension` (JSR-45) ile bayt kodunu birden çok kaynak dosyaya eşleyebiliyor.
- **DWARF** satır tablosu, bir komutun birden çok kaynak satırından gelebildiği satır içi açılımları (inlining) da temsil edebiliyor.

`#line`'ın sınırları:

1. **Satır düzeyi.** Bir DSL satırı birden çok C satırına açılırsa hepsi aynı DSL satırını gösterir; bir C satırı birden çok DSL satırından gelirse yalnızca biri seçilir.
2. **Değişkenler.** Hata ayıklayıcı C değişkenlerini gösteriyor; DSL kavramları (o anki durumun **adı**, makinenin bir önceki durumu) için ya üretilen koda yardımcı veri (`Turnike_durum_adlari` dizisi gibi) eklenmeli ya da hata ayıklayıcıya bir eklenti (LLDB'nin Python veri biçimlendiricileri) yazılmalı.
3. **Optimizasyon.** `-O2` ile derlenen kodda satırlar yeniden sıralanıyor ve birleşiyor; adım adım ilerleme DSL'de de C'de olduğu kadar zıplıyor.
4. **Biçimlendirme.** Üretilen dosya sonradan `clang-format`'tan geçerse satırlar değişir ve `c_satirina_don`'un numaraları yanlış olur (Ders 18.8'deki uyarı).

---

## Alıştırmalar

**1** – `c_satirina_don` çağrılmasaydı, `-satir` ile üretilen dosyada `uyari.prot`'un 9. satırından sonraki "satırlar" ne olurdu? Bir derleyici hatası bu durumda nereyi gösterirdi?

**2** – DSL'deki bir **koşulun** yanlış değerlendirildiğinden şüpheleniyorsun. Kesme noktasını nereye koyarsın? Koşulun alt ifadelerinin değerlerini nasıl görürsün?

**3** – `assert` makrosu DSL dosyasının satırını yazsın istiyoruz. `#line` bunu kendiliğinden sağlar mı?

**4** – Üreticinin `#line` yönergelerinde dosya adını mutlak yol olarak yazması mı daha iyi, göreli mi? Üretilen dosya başka bir makinede derlenirse ne olur?

<details>
<summary>Cevaplar</summary>

**1** – `#line 7 "uyari.prot"`'tan sonraki her satır 8, 9, 10, ... diye numaralanır; DSL dosyası 9 satır olduğu için C kodunun geri kalanı var olmayan 10, 11, ... satırlarına düşer. Kapanış parantezlerinden birinde bir hata olsa mesaj `uyari.prot:23` gibi var olmayan bir satırı gösterirdi.

**2** – Koşulun satırına (`-satir` ile koşulun önüne de bir `#line` konuyor): durunca koşulun bütün işlenenleri yerel değişkenler ya da `m->v_...` alanları olarak görülebilir ve `p` ile LLDB'de koşulun kendisi (`p prot_topla(m->v_bakiye, p_deger) >= 50`) hesaplanabilir. Alt ifadelerin ara değerleri C'de ayrı değişkenler olmadığı için ancak böyle hesaplatılarak görülür.

**3** – Evet: `assert` mesajı `__FILE__` ve `__LINE__`'ı kullanıyor ve bunlar `#line`'dan etkileniyor. Bir DSL `assert` eylemi üretilirse başarısızlık mesajı `uyari.prot:7` gibi bir konum yazar.

**4** – Göreli yol taşınabilir ama hata ayıklayıcı dosyayı **çalışma dizinine göre** arar (bu derste LLDB `prot` dizininden çalıştırıldığı için `ornek/turnike.prot` bulundu). Mutlak yol üretildiği makineye bağlıdır; başka bir makinede bulunamaz. Derleyicilerin `-fdebug-prefix-map` seçeneği hata ayıklama bilgisindeki yolları yeniden eşlemek için var; LLDB'nin `settings set target.source-map` komutu da arama yolunu değiştiriyor.

</details>

---

## Kaynaklar

- ISO/IEC 9899:2018 (C17), §6.10.4 ("Line control").
- DWARF Debugging Information Format Committee, *DWARF Debugging Information Format Version 5*, 2017, §6.2 ("Line Number Information").
- LLDB belgeleri, "Tutorial" ve "Variable Formatting".
- "Source Map Revision 3 Proposal", 2011 (çevrimiçi).
- JSR 45, "Debugging Support for Other Languages", 2003.

**Sıradaki ders:** Vaka 1: durum makinesi DSL'i. Aynı makineden `switch` tabanlı ve tablo tabanlı C üretmek; iki çıktının assembly'si, boyutu ve hızı.
