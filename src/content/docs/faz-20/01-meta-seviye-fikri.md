---
title: "20.1 Meta seviye fikri"
description: "Program, program üreten program ve üretici üreten program: VKİ kategorisini hesaplayan bir fonksiyon, onu bir eşik tablosundan üreten 15 satırlık esik ve esik'in kaynağını bir tanımdan yazan 28 satırlık aile; aile'nin çıktısının elle yazılmış esik ile yorum satırı dışında aynı çıkması; Jones'un ⟦p⟧ notasyonu, yorumlayıcı, derleyici ve özelleştirici denklemleri, Bratman'ın T diyagramları; seviyeleri karıştırmamak: her seviyede ikiye katlanan ters bölüler, kimin olduğu belli olmayan % işaretleri ve 'bu değer ne zaman biliniyor?' sorusu; seviyenin bir programın özelliği değil bir ilişki olması; fazın yolu."
---

Faz 18'de bir DSL tanımından C kodu üreten araçlar yazdık; Faz 19'da üretilen kodun kararlarını bir kural sistemine, bir aramaya ya da bir çözücüye bıraktık. İki fazda da bir şey değişmedi: **üreticinin kendisini** biz yazdık. `prot`'un ayrıştırıcısını, denetleyicisini, `ifade_c` katlamasını; `secici`'nin örtü tablosunu ve dinamik programlamasını; `bolen`'in `printf` satırlarını elle yazdık.

Bir kod üreticisi de bir program. O halde o da üretilebilir. Bu faz bu cümlenin üzerine kurulu: bir dilin **tanımından** derleyicisini, bir makinenin **tanımından** komut seçicisini, bir yorumlayıcıdan **otomatik olarak** bir derleyici elde etmek. Serinin kuramsal zirvesi burası; ama her ders yine çalışan, ölçülen bir C aracıyla ilerliyor. İlk ders, sonraki 21 dersin konuşacağı dili kuruyor: seviyeler, notasyon ve seviyeleri karıştırmamanın kuralları.

---

## 1. Üç program, üç seviye

Serinin ilk gününden beri yanımızda olan problemle başlayalım: VKİ'den kategori. **Seviye 0**, veriyi işleyen program:

```c
/* esik tarafindan uretildi */
const char *vki_kategori(double v) {
    if (v < 18.5) return "zayif";
    if (v < 25) return "normal";
    if (v < 30) return "fazla_kilolu";
    return "obez";
}
```

Bu fonksiyonu elle yazmadık. Eşikler bir tabloda duruyor ve fonksiyonu tablodan **seviye 1** bir program üretiyor:

```text
$ cat vki.esik
18.5 zayif
25 normal
30 fazla_kilolu
- obez
```

```c
/* esik.c: seviye 1. Esik tablosundan C fonksiyonu ureten uretici (Ders 20.1).
   girdi satirlari: "<ust sinir> <etiket>", son satir "- <etiket>" */
#include <stdio.h>
#include <string.h>
int main(void) {
    char sinir[64], etiket[64];
    printf("/* esik tarafindan uretildi */\n");
    printf("const char *vki_kategori(double v) {\n");
    while (scanf("%63s %63s", sinir, etiket) == 2) {
        if (strcmp(sinir, "-") == 0) printf("    return \"%s\";\n", etiket);
        else printf("    if (v < %s) return \"%s\";\n", sinir, etiket);
    }
    printf("}\n");
    return 0;
}
```

```text
$ ./esik < vki.esik > vki_kategori.c
$ cc -o dene dene.c vki_kategori.c && ./dene
vki 22.7: normal
```

`esik` Faz 18'in herhangi bir üreticisinin minyatürü. Ama bir sorunu var: yalnızca **bir** fonksiyon üretebiliyor. Adı `vki_kategori`, girdisi `double`, çıktısı bir dizgi; bunlar `esik.c`'nin içine gömülü. Sınav puanından harf notu üreten bir fonksiyon (`char harf_notu(int)`) istesek `esik.c`'yi kopyalayıp üç yerini değiştirmemiz gerekir. Bu "kopyala ve değiştir" işini bir **seviye 2** programa verelim:

```c
/* aile.c: seviye 2. Bir "esik fonksiyonu" tanimindan, o fonksiyonu ureten ureticinin
   C kaynagini yazar (Ders 20.1). girdi: "ad <isim>", "girdi <C tipi>", "cikti string|char|int" */
#include <stdio.h>
#include <string.h>
int main(void) {
    char ad[64] = "f", girdi[64] = "int", cikti[64] = "int", k[64], d[64];
    while (scanf("%63s %63s", k, d) == 2) {
        if (!strcmp(k, "ad")) strcpy(ad, d);
        else if (!strcmp(k, "girdi")) strcpy(girdi, d);
        else if (!strcmp(k, "cikti")) strcpy(cikti, d);
    }
    /* seviye 1'in yazacagi donus degeri: seviye 0'da "zayif", 'A' ya da 3 */
    const char *tip = !strcmp(cikti, "string") ? "const char *" : !strcmp(cikti, "char") ? "char " : "int ";
    const char *sol = !strcmp(cikti, "string") ? "\\\"" : !strcmp(cikti, "char") ? "'" : "";
    printf("/* %s uretecinin kaynagi: aile tarafindan uretildi */\n", ad);
    printf("#include <stdio.h>\n#include <string.h>\n");
    printf("int main(void) {\n");
    printf("    char sinir[64], etiket[64];\n");
    printf("    printf(\"/* esik tarafindan uretildi */\\n\");\n");
    printf("    printf(\"%s%s(%s v) {\\n\");\n", tip, ad, girdi);
    printf("    while (scanf(\"%%63s %%63s\", sinir, etiket) == 2) {\n");
    printf("        if (strcmp(sinir, \"-\") == 0) printf(\"    return %s%%s%s;\\n\", etiket);\n", sol, sol);
    printf("        else printf(\"    if (v < %%s) return %s%%s%s;\\n\", sinir, etiket);\n", sol, sol);
    printf("    }\n");
    printf("    printf(\"}\\n\");\n");
    printf("    return 0;\n}\n");
    return 0;
}
```

`aile`'ye VKİ fonksiyonunun tanımını verince elle yazdığımız `esik.c`'yi geri alıyoruz:

```text
$ cat vki.aile
ad vki_kategori
girdi double
cikti string
$ ./aile < vki.aile > esik2.c
$ diff esik.c esik2.c
1,2c1
< /* esik.c: seviye 1. Esik tablosundan C fonksiyonu ureten uretici (Ders 20.1).
<    girdi satirlari: "<ust sinir> <etiket>", son satir "- <etiket>" */
---
> /* vki_kategori uretecinin kaynagi: aile tarafindan uretildi */
```

Fark yalnızca baştaki yorum satırı. Elle yazdığımız üretici, üretilebilir bir şeymiş. Aynı `aile`'den ikinci bir üretici:

```text
$ printf 'ad harf_notu\ngirdi int\ncikti char\n' | ./aile > noturet.c
$ cc -o noturet noturet.c
$ printf '50 F\n60 D\n70 C\n85 B\n- A\n' | ./noturet > harf_notu.c
$ cat harf_notu.c
/* esik tarafindan uretildi */
char harf_notu(int v) {
    if (v < 50) return 'F';
    if (v < 60) return 'D';
    if (v < 70) return 'C';
    if (v < 85) return 'B';
    return 'A';
}
$ cc -o dene2 dene2.c harf_notu.c && ./dene2
12:F 50:D 69:C 70:B 84:B 85:A 100:A
```

Zincir:

```text
not.aile ──aile──▶ noturet.c ──cc──▶ noturet ──(esik tablosu)──▶ harf_notu.c ──cc──▶ program ──(puan)──▶ 'B'
 seviye 2 girdisi    seviye 1 kaynak               seviye 1 girdisi   seviye 0 kaynak          seviye 0 girdisi
```

Üç girdi var ve üçü **farklı zamanlarda** geliyor: fonksiyonun imzası (bir kez, tasarımda), eşikler (yönetmelik değiştikçe), puan (her öğrenci için). Her seviye bir girdiyi tüketip geriye kalan girdileri bekleyen bir program bırakıyor. Bu, fazın bütün araçlarının ortak şekli.

## 2. Notasyon

Seviyeler arttıkça düz Türkçe yetmiyor; "üreticinin ürettiği programın çıktısı" gibi cümleler hızla okunmaz hale geliyor. Jones, Gomard ve Sestoft'un kitabındaki notasyon (Bölüm 1) bu fazın dili olacak.

Bir **program** `p`, bir metin; bir veri. Onun **anlamı** ⟦p⟧, girdiden çıktıya bir fonksiyon (Faz 17'deki gösterimsel semantiğin çift köşeli parantezi). Programın hangi dilde olduğu önemliyse alt simge: ⟦p⟧_C, ⟦p⟧_Lisp. Program bir metin olduğu için **başka bir programın girdisi ya da çıktısı olabilir**; bütün meta seviye bu basit gözleme dayanıyor.

Bu dersin üç programı:

$$
⟦\texttt{vki\_kategori}⟧(22.7) = \texttt{"normal"} \qquad
⟦\texttt{esik}⟧(\text{tablo}) = \texttt{vki\_kategori} \qquad
⟦\texttt{aile}⟧(\text{imza}) = \texttt{esik}
$$

Birleşince:

$$
⟦\,⟦\,⟦\texttt{aile}⟧(\text{imza})\,⟧(\text{tablo})\,⟧(\text{vki}) = \text{kategori}
$$

Fazın her aracı birkaç denklemden birini sağlıyor. Bir dil *S*'nin programlarını çalıştıran, *L* dilinde yazılmış bir **yorumlayıcı** `int`:

$$
⟦\texttt{int}⟧_L(p, d) = ⟦p⟧_S(d)
$$

*S*'den *T*'ye bir **derleyici** `comp`:

$$
⟦\texttt{comp}⟧(p) = t \quad \text{öyle ki} \quad ⟦t⟧_T(d) = ⟦p⟧_S(d)
$$

Bir **özelleştirici** (specializer) `mix`: iki girdili bir programı ilk girdisine sabitleyip tek girdili bir program üretiyor:

$$
⟦\texttt{mix}⟧(p, s) = p_s \quad \text{öyle ki} \quad ⟦p_s⟧(d) = ⟦p⟧(s, d)
$$

Üçüncü denklem bu fazın kalbi. `esik` aslında böyle bir şey: "tablo ve VKİ alıp kategori veren" iki girdili bir programın tabloya özelleştirilmiş hallerini üretiyor. Ders 20.4–20.7 `mix`'i yazacak ve Futamura'nın üç gözlemini (yorumlayıcıyı özelleştirmek derlemektir; özelleştiriciyi yorumlayıcıya özelleştirmek derleyici üretir; özelleştiriciyi kendisine özelleştirmek derleyici üreticisi üretir) tek tek çalıştıracak.

Bu denklemlerin bir de resmi var: **T diyagramları** (Bratman, 1961). Bir derleyici bir T harfiyle çiziliyor: sol kolda kaynak dil, sağ kolda hedef dil, ayakta derleyicinin yazıldığı dil:

```text
  ┌──────────────────┐           ┌───────────────┐
  │ esik      ──▶  C │           │ C     ──▶ ARM │
  └────┐        ┌────┘           └───┐       ┌───┘
       │   C    │                    │  ARM  │
       └────────┘                    └───────┘
   esik.c: esik tablosunu          cc: C'yi ARM'a
   C'ye çeviren, C ile yazılmış    çeviren, ARM'da çalışan
```

Bir T'nin ayağı başka bir T'nin sol koluna oturunca o derleyici **derlenmiş** oluyor: `esik.c`'nin ayağı "C", `cc`'nin girdisi "C"; sonuç, ayağı "ARM" olan, yani makinede çalışan bir `esik`. Önyükleme (Ders 20.18) bu diyagramların en sevilen bulmacası: ayağı kendi kaynak diline oturan bir derleyici.

## 3. Seviyeleri karıştırmamak

`aile.c`'yi okumak `esik.c`'yi okumaktan belirgin biçimde zor. Nedeni, tek bir dosyada **üç farklı zamana** ait şeylerin yan yana durması. Bu, bütün meta programlamanın ilk ve en kalıcı tuzağı.

**Ters bölüler katlanıyor.** Seviye 0'daki bir dizgi sabiti `"zayif"`. Onu yazan seviye 1 programın `printf` dizgisinde tırnağın önüne bir ters bölü gerekiyor: `\"`. Seviye 2'de bu iki karakterin **her biri** kaçırılmalı: ters bölü `\\` olur, tırnak `\"`; toplam `\\\"`. Satır sonu için de aynı şey:

| Seviye 0'da görünen | Seviye 1 kaynağında | Seviye 2 kaynağında | Seviye 3 kaynağında |
| --- | --- | --- | --- |
| `"` | `\"` | `\\\"` | `\\\\\\\"` |
| satır sonu | `\n` | `\\n` | `\\\\n` |
| `%` (printf deliği) | `%s` | `%%s` | `%%%%s` |

Tırnak için *k*. seviyede 2^*k* − 1 ters bölü; satır sonu için 2^(*k*−1). Üç seviyede bir dizgi, okunamaz hale geliyor. Bu yüzden ciddi üreticiler metin yerine **ağaç** üretiyor (Ders 18.8): bir dizgi sabiti, kaçış kuralları yalnızca bir kez, yazdırıcıda uygulanan bir düğüm. Ders 20.8 bunu bir adım ileri götürecek: üretilen kodu tipli değerler olarak tutan ve kaçış hatası yapmayı **imkânsız** kılan bir kütüphane.

**`%` işaretleri kimin?** `aile.c`'nin şu satırına bakalım:

```c
printf("        else printf(\"    if (v < %%s) return %s%%s%s;\\n\", sinir, etiket);\n", sol, sol);
```

Dört `%` deliği var. İkisi (`%s`, `%s`) `aile`'nin kendi `printf`'inin, `sol` ile şimdi doluyor; ikisi (`%%s`, `%%s`) üretilen `esik`'in `printf`'inin, eşik tablosu okunurken dolacak. Yanlış sayıda `%` yazmak derleme hatası vermiyor; derleyicinin `-Wformat` uyarısı yalnızca dış `printf`'i denetleyebiliyor. Hata, üretilen üretici çalışınca, iki seviye aşağıda ortaya çıkıyor (Ders 20.21'in konusu).

**Bu değer ne zaman biliniyor?** En önemli soru bu ve bir tablo onu açıkça cevaplıyor:

| Ad | Nerede | Ne zaman biliniyor | Seviye |
| --- | --- | --- | --- |
| `ad`, `girdi`, `cikti`, `sol` | `aile.c` | fonksiyon ailesi tasarlanırken | 2 |
| `sinir`, `etiket` | `esik.c` | yönetmelik (eşik tablosu) yazılırken | 1 |
| `v` | `vki_kategori.c` | program her çağrıldığında | 0 |

`aile`, `sinir`'in **değerini** bilmiyor; yalnızca onun bir değişken olacağını biliyor ve onu okuyan kodu yazıyor. `esik`, `v`'nin değerini bilmiyor; onu karşılaştıran kodu yazıyor. Bir değerin ne zaman bilindiği, Ders 20.5'te bir analizin adı olacak: **bağlama zamanı** (binding time). Statik (erken bilinen) değerlerle hesap yapılır; dinamik (geç bilinen) değerler için kod üretilir. Bu derste bu ayrımı elle, `printf`'lerin içine gömerek yaptık; Ders 20.5 onu bir programdan otomatik olarak çıkaracak.

## 4. Seviye bir ilişki

"Bu program kaçıncı seviye?" sorusunun tek bir cevabı yok. `esik`, `vki_kategori`'ye göre seviye 1, `aile`'ye göre seviye 0 (`aile`'nin ürettiği bir **veri**). Seviye, bir programın özelliği değil, iki program arasındaki bir **ilişki**: biri ötekinin metnini üretiyor mu?

Gerçek araçlarda da öyle. Bir C programının kullanıcısı için seviye 0 o program; derleyici seviye 1. Derleyicinin içindeki ayrıştırıcıyı bison üretiyorsa, bison seviye 2. LLVM'in komut seçicisi makine kodu üretiyor (seviye 1); ama bu seçicinin kendisini `llvm-tblgen`, hedef makinenin bildirimsel tanımından (`.td` dosyaları) üretiyor (seviye 2):

| Seviye | VKİ zinciri | Bir C derleyicisinin zinciri | Bu fazdaki karşılığı |
| --- | --- | --- | --- |
| 0 | `vki_kategori` | kullanıcının programı | özelleştirilmiş program, üretilen ayrıştırıcı |
| 1 | `esik` | derleyici: Clang, GCC | derleyici, ayrıştırıcı üreticisi (20.11), komut seçici (20.12) |
| 2 | `aile` | bison, `llvm-tblgen`, GCC'nin `.md` makine tanımı okuyucuları | derleyici üreten özelleştirici (20.6), dil tezgâhı (20.16–20.17) |
| 3 | — | — | derleyici üreticisi üreten `cogen` (20.6), kendini üreten tezgâh (20.18) |

Fikir yeni değil. Brooker ve Morris'in Manchester'daki **Compiler Compiler**'ı 1960'ların başında Atlas bilgisayarı için dil tanımlarından derleyici üretiyordu; Johnson'ın **yacc**'ı (1975) adını bu geleneğe borçlu: "Yet Another Compiler-Compiler". Ershov 1977'de bir programın girdilerinden birini alıp ona özel programı üreten programa **üretici uzantı** (generating extension) adını verdi; `esik`, "tablo ve VKİ'den kategori" programının üretici uzantısı. Ders 20.6'da bu terimi tekrar göreceğiz: Futamura'nın ikinci projeksiyonunun ürettiği derleyici, yorumlayıcının üretici uzantısı.

## 5. Neden bir seviye çıkmalı?

`aile` yazmak `esik` yazmaktan zordu. Neden zahmet edelim?

- **Tekrar.** Aynı ailenin her üyesi için bir üretici yazmak yerine aile bir kez yazılıyor. `aile` 28 satır; ürettiği her üretici 15. Üçüncü üreticide kâra geçiyoruz, ama asıl kazanç sayıda değil:
- **Tutarlılık.** Elle yazılmış on üreticide aynı hata on farklı biçimde düzeltilir (ya da düzeltilmez). Üretilmiş on üreticide hata bir yerde, `aile`'de. Bir hatayı düzeltmek bütün aileyi düzeltiyor.
- **Doğruluk bir kez ispatlanır.** Ders 20.6'daki özelleştirici doğruysa, onunla yorumlayıcıdan elde edilen **her** derleyici, yorumlayıcıyla aynı anlamı taşıyor. Derleyicinin doğruluğu, yorumlayıcının doğruluğuna indirgeniyor; yorumlayıcı yazmak ve okumak derleyiciden çok daha kolay.
- **Tanım tek yerde.** Ders 20.13'te bir RISC-V komutunun kodlaması bir kez yazılacak ve assembler, disassembler ve emülatör aynı satırdan üretilecek. Üçü ayrı ayrı yazılınca aralarında tutarsızlık çıkması kaçınılmaz; tek kaynaktan çıkınca tutarsızlık imkânsız.

Bedeli de belli: her seviye, hata ayıklamayı bir kat zorlaştırıyor (Ders 20.21) ve meta kodu okumak, sıradan kodu okumaktan daha fazla dikkat istiyor. Bu fazın tekniklerinin çoğu bu bedeli düşürmekle ilgili: kaçış yerine ağaçlar, elle seviye ayrımı yerine bağlama zamanı analizi, metin yerine tipli kod değerleri.

## 6. Fazın yolu

| Bölüm | Dersler | Soru |
| --- | --- | --- |
| Kendine referans | 20.2–20.3 | Bir program kendi metnini nasıl üretir; kod ile veri arasındaki sınır ne kadar ince? |
| Kısmi değerlendirme | 20.4–20.7 | Bir programı girdisinin bir kısmına özelleştirmek; yorumlayıcıdan derleyici, özelleştiriciden derleyici üreticisi |
| Aşamalar | 20.8–20.9 | Seviyeleri dilin içinde, tiplerle ayırmak: C'de kod değerleri, C++'ta derleme zamanı |
| Tanımdan üretici | 20.10–20.14 | Gramerden semantik analiz ve ayrıştırıcı, makine tanımından komut seçici, assembler ve emülatör, kurallardan eşleştirici |
| Dil tezgâhı | 20.15–20.18 | Bir dilin tanımından bütün araçlarını üreten sistem; sistemin kendi kendini üretmesi |
| Örnekler ve güven | 20.19–20.21 | Örneklerden üretici sentezlemek; üretilmiş üreticileri sınamak; katmanlar arasında hata bulmak |
| Proje | 20.22 | Kendini üretebilen mini dil tezgâhı |

---

## Alıştırmalar

**1** – `aile`'ye `cikti string` ve `ad not` verilince ne olur? Üretilen üreticiyi, ürettiği fonksiyonu ve onu çağıran bir programı derlemeye çalış. Hata hangi seviyede ortaya çıkıyor ve hangi seviyede düzeltilmeli?

**2** – Tablodaki üçüncü satırı doğrula: seviye 3'te bir tırnak için neden 7 ters bölü gerekiyor? *k*. seviye için formülü tümevarımla kur.

**3** – `aile`'nin ürettiği üreticiler eşiklerin artan sırada olduğunu varsayıyor. Bu denetimi hangi seviyeye koymalısın: `aile`'ye mi, üretilen üreticiye mi, üretilen fonksiyona mı? Neden?

**4** – `esik`'i hem bir derleyici hem de bir özelleştirici olarak tarif et: hangi dilden hangi dile derliyor; hangi iki girdili programın hangi girdisine özelleştiriyor? O iki girdili programı C'de yaz.

<details>
<summary>Cevaplar</summary>

**1** – `aile` ve üretilen üretici sorunsuz çalışır; üretilen fonksiyon `const char *not(double v)` olur ve C++'ta `not` bir ayrılmış sözcük olduğu için (C'de `<iso646.h>` eklenince bir makro) derleme ancak **seviye 0**'da, onu kullanan program derlenirken bozulabilir. Hatanın kaynağı ise seviye 2'nin girdisi: geçerli bir C tanımlayıcısı olmayan ya da ayrılmış bir sözcükle çakışan bir ad. Düzeltme `aile`'de yapılmalı (adı denetlemek ya da Ders 18.9'daki gibi bir önek eklemek); aşağı seviyelerde yapılan her düzeltme, ailenin öteki üyelerinde aynı hatayı bırakır.

**2** – Seviye *k*'deki kaynakta, seviye *k* − 1'de görünmesi gereken her ters bölü `\\` olarak, her tırnak `\"` olarak yazılıyor. *t_k* tırnak için ters bölü sayısı olsun: *t*₁ = 1 ve *t_k* = 2 *t*_(*k*−1) + 1 (öncekilerin her biri ikiye katlanıyor, tırnağın kendisi bir tane daha istiyor). Çözüm *t_k* = 2^*k* − 1: *t*₃ = 7. Satır sonu için *n*₁ = 1, *n_k* = 2 *n*_(*k*−1): *n_k* = 2^(*k*−1).

**3** – Üretilen üreticiye (seviye 1): eşikler o seviyenin girdisi ve hata **tablo yazılırken** yakalanmalı, kullanıcıya hangi satırda olduğu söylenerek. `aile` eşikleri görmüyor (onun girdisi yalnızca imza); üretilen fonksiyona koymak ise hatayı her çağrıda, çok geç ve çalışma zamanı maliyetiyle yakalar. Genel kural: bir denetim, denetlediği değerin **bilindiği ilk seviyeye** konur. Bunu yapmak için `aile`'nin, üretilen üreticiye bir sıra denetimi **yazması** gerekir: yine bir seviye 2 kodu, seviye 1 zamanında çalışacak.

**4** – Derleyici olarak: eşik tablosu dilinden C'ye. Özelleştirici olarak: aşağıdaki iki girdili programın ilk girdisine (tablo) özelleştirilmiş halini üretiyor; `vki_kategori.c`, ⟦mix⟧(kategori, tablo).

```c
const char *kategori(int n, const double *sinir, const char *const *etiket, double v) {
    for (int i = 0; i < n - 1; i++) if (v < sinir[i]) return etiket[i];
    return etiket[n - 1];
}
```

Özelleştirilmiş halde döngü açılmış, `sinir[i]` ve `etiket[i]` sabitlere dönüşmüş. Ders 20.4'te bunu elle değil, bir özelleştiriciyle yapacağız.

</details>

---

## Kaynaklar

- Neil D. Jones, Carsten K. Gomard ve Peter Sestoft, *Partial Evaluation and Automatic Program Generation*, Prentice Hall, 1993, Bölüm 1 ve 3.
- Harvey Bratman, "An Alternate Form of the 'UNCOL Diagram'", *Communications of the ACM* 4(3), 1961.
- R. A. Brooker, I. R. MacCallum, D. Morris ve J. S. Rohl, "The Compiler Compiler", *Annual Review in Automatic Programming* 3, 1963.
- Stephen C. Johnson, "Yacc: Yet Another Compiler-Compiler", Bell Laboratories Computing Science Technical Report 32, 1975.
- Andrei P. Ershov, "On the Essence of Compilation", *Formal Description of Programming Concepts* içinde, North-Holland, 1978.
- Walid Taha, "A Gentle Introduction to Multi-stage Programming", *Domain-Specific Program Generation*, LNCS 3016, 2004.

**Sıradaki ders:** Kendini üreten programlar. Kendi kaynağını yazdıran bir C programı, onun neden mümkün olduğunu söyleyen Kleene özyineleme teoremi ve kendine referansın bir programlama tekniği olarak kullanılması.
