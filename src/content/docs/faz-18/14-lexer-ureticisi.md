---
title: "18.14 Vaka 4: lexer üreticisi"
description: "Kendi küçük flex'imiz: sözcük tanımlarından (ad ve düzenli ifade) tablo tabanlı bir C sözcük çözümleyicisi üretmek; bütün kuralları tek bir NFA'da birleştirmek; kabul durumlarında kural önceliği; en uzun eşleşme ve son kabulü hatırlamak; MiniC'nin 16 sözcük türü için 38 durumlu bir DFA; 9,5 MB'lık bir dosyada flex ile aynı 5,34 milyon sözcüklük dizi; hız ve kod boyutu karşılaştırması ve ölçümün adilliği."
---

Faz 15'te MiniC'nin sözcük çözümleyicisini elle yazdık (Ders 15.3–15.4) ve Ders 15.12'de aynı işi flex'e yaptırdık. Bu vaka ikisinin arasındaki boşluğu dolduruyor: flex'in **içinde** ne olduğunu, Ders 18.12'deki `otomat` aracını genişleterek görüyoruz. Bir lexer üreticisinin girdisi bir DSL (kurallar dosyası), çıktısı bir C fonksiyonu; arada Faz 14'ün bütün zinciri.

---

## 1. Kurallar dosyası

```text
# minic.lex: MiniC'nin (Faz 15) sozcukleri. Her satir: AD ve duzenli ifade.
# Once yazilan kural esitlikte kazanir: anahtar kelimeler AD'den once.
BOSLUK   [ \t\n\r]+
YORUM    //[^\n]*
IF       if
ELSE     else
WHILE    while
INT      int
RETURN   return
AD       [a-zA-Z_][a-zA-Z0-9_]*
SAYI     [0-9]+
KE       <=
BE       >=
ESIT     ==
FARK     !=
VE       &&
VEYA     \|\|
ISLEC    [-+*/%<>=!;,(){}\[\]&]
```

Her satır bir sözcük türünün adı ve onu tanımlayan bir düzenli ifade. flex'in dosyasından farkı, kurallara bağlı C eylemleri olmaması: üretilen fonksiyon yalnızca sözcüğün **türünü** ve **uzunluğunu** döndürüyor; sözcükle ne yapılacağı çağıranın işi. Bu bilinçli bir tasarım kararı (Ders 18.2'deki "bilerek dar"): eylemler C kodu olsaydı, DSL'e genel amaçlı bir dilin bütün sorunları (hijyen, hata ayıklama, Ders 18.9–18.10) taşınırdı.

## 2. Birçok ifade, tek bir otomat

Bir sözcük çözümleyici her konumda **bütün kuralları aynı anda** denemeli. Çözüm, kuralların NFA'larını yeni bir başlangıç durumundan epsilon kenarlarıyla bağlamak; her NFA'nın kabul durumu kendi **kural numarasını** taşıyor:

```c
    } else if (!strcmp(argv[1], "lexer") && argc >= 4) {
        /* her satir: AD  ifade ; butun kurallar tek bir NFA'da, ortak bir baslangictan epsilon ile */
        char *metin = dosya_oku(argv[2]), *satir = strtok(metin, "\n");
        nn = 0;
        int bas = yeni_nd(), son_bas = bas;
        for (; satir; satir = strtok(NULL, "\n")) {
            while (isspace((unsigned char)*satir)) satir++;
            if (!*satir || *satir == '#') continue;
            char *bosluk = satir;
            while (*bosluk && !isspace((unsigned char)*bosluk)) bosluk++;
            *bosluk++ = 0;
            while (isspace((unsigned char)*bosluk)) bosluk++;
            kural_ad[nkural++] = strdup(satir);
            r = bosluk;
            Parca p = birlesim();
            nfa[p.son].kabul = nkural;
            int ara = yeni_nd();                       /* bas -> (onceki secenekler | bu kural) zinciri */
            nfa[son_bas].e1 = p.bas; nfa[son_bas].e2 = ara;
            son_bas = ara;
        }
        nfa_n = nn;
        alt_kume(bas);
        kucuk_dfa();
        fprintf(stderr, "%d kural: NFA %d, DFA %d, en kucuk DFA %d durum\n", nkural, nfa_n, dn, kn);
        lexer_uret(stdout, argv[3], argv[2]);
```

Alt küme yapısı bu birleşik NFA'dan tek bir DFA kuruyor. Bir DFA durumu birden çok kuralın kabul durumunu içerebilir: `if` dizgisini okuyunca hem `IF` kuralı hem `AD` kuralı kabul ediyor. Hangisi? flex ile aynı kural: **önce yazılan kazanır**. Bu yüzden anahtar kelimeler dosyada `AD`'den önce:

```c
static int dfa_bul_ya_da_ekle(int *k, int n) {
    for (int i = 0; i < dn; i++) if (dfa[i].n == n && !memcmp(dfa[i].k, k, n * sizeof *k)) return i;
    if (dn == EN_COK_DFA) { fprintf(stderr, "DFA cok buyuk\n"); exit(1); }
    DDurum *d = &dfa[dn];
    d->k = malloc(n * sizeof *k); memcpy(d->k, k, n * sizeof *k); d->n = n;
    d->kabul = 0;
    for (int i = 0; i < n; i++)                          /* birden cok kural kabul ediyorsa ONCE yazilan kazanir */
        if (nfa[k[i]].kabul && (!d->kabul || nfa[k[i]].kabul < d->kabul)) d->kabul = nfa[k[i]].kabul;
    return dn++;
}
```

Küçültme de kabul etiketlerine saygı gösteriyor: Moore'un ilk bölünmesi durumları "kabul/değil" yerine kural numarasına göre ayırıyor (Ders 18.12'deki `kucult`), böylece `IF` kabul eden bir durum ile `AD` kabul eden bir durum hiçbir zaman birleşmiyor.

```text
$ otomat lexer minic.lex mc > mc.c
16 kural: NFA 105, DFA 40, en kucuk DFA 38 durum
```

16 kural, 105 durumlu birleşik NFA, 38 durumlu en küçük DFA ve 24 karakter sınıfı.

## 3. En uzun eşleşme

Bir otomat bir dizginin **bir dile ait olup olmadığına** karar veriyor; bir sözcük çözümleyicinin sorusu ise farklı: girdinin başından itibaren **hangi önek** bir sözcük? `<==` girdisi için `<` (ISLEC), `<=` (KE) ve `<==` (hiçbiri) var. Kural (flex, Faz 15): **en uzun eşleşme** (maximal munch). Uygulaması, DFA'yı geçiş kalmayana kadar yürütmek ve yol boyunca **son görülen kabul durumunu** hatırlamak:

```c
static int mc_sozcuk(const char **p, int *n) {
    const unsigned char *s = (const unsigned char *)*p;
    if (!*s) { *n = 0; return mc_SON; }
    int d = 0, son_kabul = mc_HATA, son_uzunluk = 1;
    for (int i = 0; s[i]; i++) {
        if ((d = mc_gecis[d][mc_sinif[s[i]]]) < 0) break;
        if (mc_kabul[d]) { son_kabul = mc_kabul[d]; son_uzunluk = i + 1; }   /* en uzun eslesmeyi hatirla */
    }
    *n = son_uzunluk;
    *p += son_uzunluk;
    return son_kabul;
}
```

Döngü bir geçişin olmadığı karakterde (`d < 0`) duruyor ve son kabule geri dönüyor: `<==`'de `<=` okununca kabul (KE), `=` için geçiş yok, sonuç KE ve uzunluk 2. Bu "geri dönüş" yalnızca son kabulden sonra okunan birkaç karakter; DFA tabanlı bir sözcük çözümleyicinin en kötü durumu yine de girdide karesel olabiliyor (`aaaa...ab` gibi patolojik kurallarda), ama programlama dillerinin sözcükleri için pratikte doğrusal.

Zor girdiler:

```text
$ echo 'ifx if iff while1 <== ||| x&&y' | ./lexer_surucu
AD      'ifx'
IF      'if'
AD      'iff'
AD      'while1'
KE      '<='
ISLEC   '='
VEYA    '||'
hata: '|'
AD      'x'
VE      '&&'
AD      'y'
```

`ifx` ve `iff` en uzun eşleşme yüzünden `AD` (yoksa `if` + `x` olurdu); `if` ise eşit uzunlukta iki kural arasında önce yazılan `IF`. `|||` girdisinde `||` bir `VEYA` ve kalan `|` hiçbir kurala uymuyor: sözcük çözümleyici `HATA` döndürüp bir karakter ilerliyor (hata kurtarma çağıranın işi).

Bir MiniC dosyasının ilk sözcükleri:

```text
int toplam(int n) {
    int s = 0;   // biriktirici
    while (n >= 1) { s = s + n; n = n - 1; }
    if (s != 0 && n == 0) return s;
    return -1;
}
```

```text
$ ./lexer_surucu ornek.mc 12
INT     'int'
AD      'toplam'
ISLEC   '('
INT     'int'
AD      'n'
ISLEC   ')'
ISLEC   '{'
INT     'int'
AD      's'
ISLEC   '='
SAYI    '0'
ISLEC   ';'
```

## 4. flex ile karşılaştırma

Aynı kurallar flex için (`minic.l`; eylemler yalnızca türü döndürüyor), 9,5 MB'lık bir MiniC dosyası (`ornek.mc`'nin 60 000 kopyası, adlar ve sayılar değiştirilerek) ve iki sürücü: biri `otomat`'ın, biri flex'in çözümleyicisini çağırıyor. İkisi de her sözcüğün türünü ve uzunluğunu bir özete katıyor:

```text
$ ./karsilastir.sh
lexer_surucu  5340000 sozcuk, ozet fe55da5f288a57f3, 9.5 MB, en iyi 645 MB/s
lexer_flex    5340000 sozcuk, ozet fe55da5f288a57f3, 9.5 MB, en iyi 109 MB/s
lexer_flex_cf 5340000 sozcuk, ozet fe55da5f288a57f3, 9.5 MB, en iyi 389 MB/s
```

Üç çözümleyici aynı 5,34 milyon sözcüklük diziyi üretti (özetler aynı). `otomat`'ın üretimi bu ölçümde varsayılan flex'ten yaklaşık 6 kat, flex'in en hızlı tablo kipinden (`-Cf`, sıkıştırılmamış tablolar) yaklaşık 1,6 kat hızlı. Ama ölçüm **tam adil değil**, ve nedenleri öğretici:

- `otomat`'ın sürücüsü dosyanın tamamını önce belleğe okuyor; flex ise girdiyi `fread` ile parça parça okuyup bir tampon yönetiyor (dosyanın sonunda olup olmadığını her sözcükte denetliyor). Okuma süresi ölçüme flex için dahil, `otomat` için değil.
- flex her sözcükte `yytext`'i (sözcüğün sonuna geçici bir `\0` koyarak) ve satır sayacı gibi durumları hazırlıyor; `otomat`'ın çözümleyicisi yalnızca türü ve uzunluğu döndürüyor.
- flex'in varsayılan tabloları **sıkıştırılmış** (iki düzeyli, "base/next/check" düzeni): daha az bellek, daha çok dolaylılık. `-Cf` sıkıştırmayı kapatıyor ve farkı büyük ölçüde kapatıyor.

Boyut tarafında: flex'in ürettiği C dosyası 1834 satır (genel tampon yönetimi ve yeniden girilebilirlik kodu dahil), `otomat`'ınki 87 satır. Bu bir değerlendirme değil, kapsam farkı: flex etkileşimli girdiyi, birden çok tamponu, başlangıç koşullarını (start conditions) ve geri itmeyi destekliyor. Bir üreticinin ne kadarını uygulayacağı, Ders 18.3'teki alan analizinin kararı.

## 5. Elle yazılmış ile üretilmiş

Faz 15'teki elle yazılmış MiniC sözcük çözümleyicisi bir `switch` ve birkaç döngüden oluşuyordu. Neden bir üretici?

- **Doğruluk:** kurallar bildirimsel. Yeni bir işleç ya da anahtar kelime eklemek bir satır; elle yazılmış kodda uzun eşleşmeyi doğru yapmak (`<`, `<=`, `<<`, `<<=`) her seferinde ayrı bir dikkat.
- **Analiz:** üretici, iki kuralın tamamen aynı dili tanıyıp tanımadığını (biri hiç seçilemez), bir kuralın boş dizgiyi kabul edip etmediğini (sonsuz döngü) denetleyebilir; bunlar DFA üzerinde kolay sorular.
- **Hız:** bu ölçümde tablo tabanlı çözümleyici yeterince hızlı. Elle yazılmış en hızlı çözümleyiciler (simdjson'ın SIMD tabanlı ayrıştırıcısı, Faz 11) üreticilerin önünde; ama onlar tek bir dil için yıllarca ayarlanmış kodlar.

GCC ve Clang'ın sözcük çözümleyicileri elle yazılmış (C'nin ön işlemciyle iç içe geçmiş sözcük yapısı yüzünden); birçok dilin çözümleyicileri ise üretiliyor (PHP re2c ile, eski Ruby ve Bash yacc/lex ile).

---

## Alıştırmalar

**1** – `minic.lex`'te `IF` kuralını `AD`'den sonraya taşırsan ne olur? `otomat` bunu fark edip uyarabilir mi?

**2** – Bir kuralın boş dizgiyi kabul etmesi (`BOSLUK [ \t]*`) neden tehlikeli? Üretilen `mc_sozcuk` ne yapar?

**3** – flex'in "başlangıç koşulları" (bir dizginin ya da yorumun içinde başka kurallar geçerli olsun) bu üreticiye nasıl eklenir? (İpucu: birden çok başlangıç durumu.)

**4** – `mc_sozcuk`'ta en uzun eşleşmenin en kötü durumu karesel. Hangi kural kümesi ve girdi bunu gösterir?

<details>
<summary>Cevaplar</summary>

**1** – `if` dizgisi hem `IF` hem `AD` kabul durumunda; önce yazılan kazandığı için `AD` olur ve `IF` kuralı **hiçbir zaman** seçilmez. `otomat` bunu küçük DFA'da görebilir: bir kuralın numarası hiçbir kabul durumunun etiketi olarak kalmamışsa o kural ölü; bir uyarı (Ders 18.4'teki gölgelenen geçiş uyarısının sözcük çözümleyicideki karşılığı) eklemek birkaç satır.

**2** – Başlangıç durumu kabul eder; hiçbir karakter eşleşmezse `son_uzunluk` boş eşleşmeyi gösterir ve çözümleyici sıfır uzunluklu bir sözcük döndürüp ilerlemez: çağıran sonsuz döngüye girer. (Bu üretimde `son_uzunluk` 1'den başladığı ve kabul yalnızca en az bir karakter okununca güncellendiği için boş eşleşme döndürülmüyor; ama kuralın `[ \t]*` yerine `[ \t]+` yazılması gerektiği bir DSL denetimi olarak bildirilmeli.)

**3** – Her başlangıç koşulu için ayrı bir NFA başlangıç durumu (yalnızca o koşulda geçerli kuralları bağlayan) ve ayrı bir DFA; çözümleyici o anki koşulu bir değişkende tutar ve onun DFA'sının başlangıç durumundan başlar. Kurallar koşulu değiştiren bir sonuç döndürebilir (`DIZGI_BASLA`).

**4** – `A a` ve `B a*b` kuralları ve `aaaa...a` (n tane) girdisi: her konumda DFA `B`'nin `b`'sini arayarak sona kadar gidiyor, bulamıyor ve son kabule (tek bir `a`) dönüyor. *n* sözcük için toplam *n* + (*n* − 1) + ... adım: O(*n*²). flex aynı davranışı gösteriyor; re2c ve bazı çözümleyiciler bunu sınırlamak için ek mekanizmalar sunuyor.

</details>

---

## Kaynaklar

- M. E. Lesk ve E. Schmidt, "Lex — A Lexical Analyzer Generator", Bell Labs CSTR 39, 1975.
- Vern Paxson ve diğerleri, *Flex: The Fast Lexical Analyzer* kılavuzu, özellikle "Performance Considerations" ve "Table Compression".
- Alfred V. Aho, Monica S. Lam, Ravi Sethi ve Jeffrey D. Ullman, *Compilers: Principles, Techniques, and Tools*, 2. baskı, 2006, Bölüm 3.8–3.9.
- Thomas Reps, "'Maximal-Munch' Tokenization in Linear Time", *ACM TOPLAS* 20(2), 1998.

**Sıradaki ders:** Vaka 5: parser üreticisi. Bir gramerden FIRST ve FOLLOW kümelerini, LL(1) tablosunu ve tablo tabanlı öngörülü bir ayrıştırıcıyı üreten mini bir üretici; çakışmalar; LR tablo üretiminin ana hatları.
