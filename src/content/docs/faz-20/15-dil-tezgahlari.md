---
title: "20.15 Dil tezgâhları"
description: "Bir dilin bütün araçlarını tanımlardan üreten sistemler: Fowler'ın 2005'teki 'dil tezgâhı' terimi; Spoofax (SDF3, Statix, Stratego), JetBrains MPS (izdüşümsel düzenleme), Rascal, Xtext ve Langium, tree-sitter; editör hizmetleri ve Language Server Protocol'ün N × M sorununu N + M'ye indirmesi; tek bir sözcük tanımından VS Code'un TextMate gramerini ve terminalde renklendiren bir C programını üreten 70 satırlık vurgu aracı; iki üreticinin aynı tanımı farklı eşleştirme kurallarıyla yorumlayınca ortaya çıkan '==' hatası; bu fazın kendi tezgâhının planı."
---

Bu fazın ilk yarısında üreticileri tek tek ürettik: yorumlayıcıdan derleyici (20.6–20.7), gramerden ayrıştırıcı (20.11), nitelik denklemlerinden semantik analizci (20.10), makine tanımından komut seçici ve emülatör (20.12–20.13), kurallardan optimizer (20.14). Her biri bir dilin **bir** aracıydı. Bir dili gerçekten kullanılabilir yapan şey ise araçların **hepsi**: ayrıştırıcı, ad çözümleme, tip denetimi, dönüşümler, kod üretimi ve editörde renklendirme, hata altı çizgileri, tamamlama, tanıma gitme, yeniden adlandırma. Bunların hepsini bir dilin tanımından birlikte üreten sistemlere **dil tezgâhı** (language workbench) deniyor. Bu ders gerçek tezgâhları tanıtıyor; sonraki üç ders kendimizinkini yazacak.

---

## 1. Terim ve iddia

"Dil tezgâhı" Martin Fowler'ın 2005 tarihli bir denemesinden: "Language Workbenches: The Killer-App for Domain Specific Languages?". Fowler'ın gözlemi, Faz 18'in başındaki gözlemle aynıydı: DSL'ler değerli, ama bir DSL'i iyi araçlarla desteklemenin maliyeti yüksek. Genel amaçlı bir dil (Java, C#) için IDE'ler yüzlerce kişi-yıl emek istiyor; küçük bir DSL'in bu desteği hiç olmuyor ve kullanıcılar DSL'i, renklendirmesi ve hata bildirimi olan genel amaçlı dile tercih ediyor. Tezgâhın iddiası, bu desteğin **dilin tanımından türetilebileceği**: gramer bir kez yazılırsa ayrıştırıcı da, renklendirme de, anahat görünümü de ondan çıkar; ad bağlama kuralları bir kez yazılırsa tanıma gitme de, yeniden adlandırma da ondan çıkar.

Bu, Ders 20.13'ün "tanım tek yerde" ilkesinin bir dilin bütününe uygulanması. Erdweg ve diğerlerinin 2013'teki karşılaştırması (aynı küçük dili on tezgâhta uygulayan "Language Workbench Challenge") tezgâhların sunduğu hizmetleri üç gruba ayırıyor:

| Grup | Hizmetler | Bu fazda karşılığı |
| --- | --- | --- |
| Tanım | sözdizimi, ad bağlama, tip sistemi, dönüşüm, üretim | 20.10–20.14, 20.16–20.17 |
| Editör | renklendirme, anahat, hata bildirimi, tamamlama, tanıma gitme, yeniden adlandırma, biçimlendirme | bu ders (renklendirme) |
| Bileşim | dilleri birleştirmek, bir dili başka bir dilin içine gömmek | Ders 20.10'daki Silver |

## 2. Tezgâhlar

**Spoofax** (TU Delft; Kats ve Visser, OOPSLA 2010). Bir dil üç meta-dilde tanımlanıyor: sözdizimi **SDF3**'te (bildirimsel gramer; her türlü bağlamdan bağımsız grameri kabul eden SGLR ayrıştırıcısı, Ders 20.11'deki GLR'nin bir türü, ve ondan otomatik olarak güzel yazıcı ve renklendirme), statik anlam **Statix**'te (ad bağlama ve tip kuralları, **kapsam çizgeleri** üzerinde kısıtlar olarak; van Antwerpen ve diğerleri, 2018), dönüşümler **Stratego**'da (Ders 19.2'deki yeniden yazma, programlanabilir stratejilerle). Tanımdan bir Eclipse eklentisi (Spoofax 2) ya da bağımsız bir araç zinciri (Spoofax 3) üretiliyor.

**JetBrains MPS** (2003'ten beri). Farklı bir yol: program bir **metin** değil, doğrudan bir **ağaç**. Kullanıcı editörde metin yazmıyor, ağacın izdüşümünü (projection) düzenliyor: bir `if` eklemek, ağaca bir `if` düğümü eklemek. Ayrıştırıcı yok, dolayısıyla belirsizlik de yok; tablolar, matematik notasyonu ve diyagramlar metinle karışık kullanılabiliyor. Bedeli, alışılmadık bir düzenleme deneyimi ve programların metin araçlarıyla (diff, grep, git) zor işlenmesi. Voelter'in **mbeddr**'ı, gömülü C için MPS üzerinde kurulmuş bir dil ailesi (birimler, durum makineleri, gereksinim izleme); Ders 18.17'deki birim denetiminin ve Ders 18.11'deki durum makinesinin endüstriyel karşılığı.

**Rascal** (CWI Amsterdam; Klint, van der Storm, Vinju, 2009). Bir meta-programlama dili: gramerler dilin birinci sınıf değerleri, ayrıştırma GLL ile, ağaçlar üzerinde güçlü desen eşleme ve görselleştirme. Program analizi ve dönüşüm araştırmalarında yaygın.

**Xtext ve Langium** (itemis ve TypeFox). Xtext (2006'dan beri) bir gramerden EMF meta-modeli, ANTLR tabanlı bir ayrıştırıcı ve Eclipse editörü üretiyor; endüstride en yaygın tezgâh. Langium (2021'den beri) aynı fikrin TypeScript ile, tarayıcıda ve VS Code'da çalışan hali: gramerden doğrudan bir **dil sunucusu** üretiyor.

**tree-sitter** (Brunsfeld, GitHub, 2018). Tam bir tezgâh değil, ama editör tarafının bugünkü standardı: bir JavaScript gramer tanımından C'de **artımlı** bir ayrıştırıcı üretiyor; dosyada bir karakter değişince ağacın yalnızca etkilenen kısmı yeniden ayrıştırılıyor. Neovim, Zed, Helix ve GitHub'ın kod gezinmesi tree-sitter ayrıştırıcılarıyla çalışıyor.

## 3. N × M'den N + M'ye

Editör hizmetlerinin bir sorunu daha vardı: her dilin her editör için ayrı bir eklentisi. *N* dil ve *M* editör için *N* × *M* eklenti. Microsoft 2016'da VS Code için **Language Server Protocol**'ü (LSP) yayımladı: dile özgü zekâ (tanıma git, tamamla, hata bildir) ayrı bir süreçte, bir **dil sunucusunda** çalışıyor; editör onunla JSON-RPC üzerinden konuşuyor ("şu dosyanın 12. satırının 8. sütunundaki adın tanımı nerede?"). Her dil bir sunucu, her editör bir istemci yazıyor: *N* + *M*.

```text
   N × M                                N + M
 C     ──┬── VS Code              C     ─┐              ┌─ VS Code
 Rust  ──┼── Neovim               Rust  ─┼── LSP (JSON) ─┼─ Neovim
 prot  ──┴── Emacs                prot  ─┘              └─ Emacs
```

Bu, Ders 18.1'deki ara temsil fikrinin araçlar dünyasındaki karşılığı: *N* ön uç ve *M* arka ucu doğrudan bağlamak yerine ortak bir ara biçim (LLVM IR ya da LSP). Bugün tezgâhların çoğu bir dil sunucusu **üretiyor**; editör desteği, dilin tanımından bir ürün.

Renklendirme ise iki katmanda yapılıyor. Hızlı, sözcük düzeyinde olanı **TextMate gramerleri** (2004'te TextMate editörü için tanımlanan, düzenli ifadelere dayalı bir JSON/plist biçimi; VS Code, GitHub ve birçok araç hâlâ kullanıyor); anlamsal olanı (bu ad bir değişken mi, bir tip mi?) dil sunucusundan "semantic tokens" olarak geliyor.

## 4. Küçük bir örnek: bir tanım, iki hizmet

Tezgâh fikrini küçük ölçekte görelim. Faz 18'in `prot` dilinin sözcük yapısını bir dosyada tanımlayalım:

```text
# prot.vurgu: Faz 18'deki durum makinesi DSL'inin sozcuk yapisi (Ders 20.15)
ad prot
uzanti .prot
yorum #
dizgi "
anahtar makine durum olay degisken baslangic giris cikis yaz eger
sabit dogru yanlis
islec -> = == != <= >= < > + - * / % ! && ||
```

`vurgu` aracı bu tanımdan iki şey üretiyor: VS Code'un doğrudan yükleyebileceği bir **TextMate grameri** ve terminalde ANSI renk kodlarıyla vurgulayan bir **C programı**.

```text
$ ./vurgu prot.vurgu -tm > prot.tmLanguage.json
$ python3 -c "import json; d = json.load(open('prot.tmLanguage.json')); print(len(d['patterns']), 'desen, gecerli JSON')"
6 desen, gecerli JSON
```

```json
{
  "name": "prot",
  "scopeName": "source.prot",
  "fileTypes": ["prot"],
  "patterns": [
    { "name": "comment.line.prot", "match": "#.*$" },
    { "name": "string.quoted.prot", "begin": "\"", "end": "\"" },
    { "name": "keyword.control.prot", "match": "\\b(makine|durum|olay|degisken|baslangic|giris|cikis|yaz|eger)\\b" },
    { "name": "constant.language.prot", "match": "\\b(dogru|yanlis)\\b" },
    { "name": "constant.numeric.prot", "match": "\\b[0-9]+\\b" },
    { "name": "keyword.operator.prot", "match": "->|==|!=|<=|>=|&&|\\|\\||<|\\+|-|=|\\*|\\/|%|!|>" }
  ]
}
```

```text
$ ./vurgu prot.vurgu -c > vurgula.c && cc -O2 -o vurgula vurgula.c
$ ./vurgula < turnike.prot | cat -v
^[[1;35mmakine^[[0m Turnike
  ^[[1;35mdegisken^[[0m bakiye ^[[1m=^[[0m ^[[33m0^[[0m
  ^[[1;35mdurum^[[0m Kilitli
    ^[[1;35molay^[[0m jeton(deger) ^[[1;35meger^[[0m bakiye ^[[1m+^[[0m deger ^[[1m>=^[[0m ^[[33m50^[[0m ^[[1m->^[[0m Acik  ^[[90m# kapi acilir
```

(`cat -v` renk kodlarını görünür yapıyor: `^[[1;35m` kalın mor, anahtar sözcükler; `^[[33m` sarı, sayılar; `^[[90m` gri, yorumlar.)

Bu küçük örnekte tezgâhların gerçek bir zorluğu ortaya çıktı. İlk sürümde TextMate gramerindeki işleçler tanımdaki sırayla yazılıyordu: `->|=|==|...`. TextMate'in düzenli ifade motoru (Oniguruma) seçenekleri **soldan sağa** deniyor ve ilk uyanı alıyor: `a == b`'deki `==`, iki ayrı `=` olarak renkleniyordu. C vurgulayıcısı ise en **uzun** eşleşmeyi seçtiği için doğruydu. Aynı tanım, iki üreticide iki farklı eşleştirme kuralıyla yorumlanmıştı. Düzeltme, TextMate'e yazarken işleçleri uzundan kısaya sıralamak:

```text
$ python3 -c "import json, re; ...; print(re.findall(op, 'a == b -> c >= d && e'))"
['==', '->', '>=', '&&']
```

Ders şu: bir tanımdan birden çok araç üretmek, tanımın **anlamını** her üreticide aynı tutmayı gerektiriyor. Ders 20.13'te kodlayıcı ile çözücünün birbirinin tersi olduğunu gidiş-dönüşle sınamıştık; burada iki vurgulayıcının aynı sözcükleri bulduğunu sınamak gerekirdi. Gerçek tezgâhlar bu sorunu, editör hizmetlerini ayrıştırıcının **kendisinden** (aynı sözcük çözümleyicisinden) türeterek çözüyor: SDF3'ün renklendirmesi, SDF3'ün ayrıştırıcısının ürettiği ağaçtan.

## 5. Bizim tezgâhımız

Sonraki üç ders küçük bir tezgâh yazacak: **`tez`**. Planı:

```text
                 dil.tez (gramer + ağaç kurma)       dil.sablon (ağaçtan kod)
                         │                                  │
Ders 20.16:   tez ──▶ sözcük çözümleyici, ayrıştırıcı, AST yazıcısı (C)
Ders 20.17:   tez ──▶ + şablonlardan kod üreticisi (C) ─▶ dil için bir derleyici
Ders 20.18:   tez.tez + tez.sablon ──tez──▶ tez'in kendisi (C); ikinci nesil = üçüncü nesil
Ders 20.22:   ikinci bir dil, sıfırdan; tezgâh ve kendi kendini üretmesi sınanmış halde
```

Ders 20.11'deki LR üreteci yerine özyinelemeli inişli ayrıştırıcılar üreteceğiz: ürettiği kod okunabilir, hata mesajları anlaşılır, ve Ders 20.18'deki önyüklemede üretilen kodun **kendisinin** bir program olarak okunması gerekecek. Ders 20.10'un nitelik gramerleri yerine daha basit ama aynı işi gören bir araç kullanacağız: ağaç üzerinde özyinelemeyle gezen **şablonlar** (StringTemplate ve Stratego'nun şablonlarına benzer).

---

## Alıştırmalar

**1** – `prot.vurgu`'ya iç içe yorumları (`/* ... */`) eklemek istesen tanım dilinde ve iki üreticide neyin değişmesi gerekir? TextMate gramerinin bu konudaki sınırı ne?

**2** – İzdüşümsel düzenlemenin (MPS) metin tabanlı düzenlemeye göre bir **avantajını** ve bir **dezavantajını**, bu fazın araçlarından birini örnek vererek açıkla.

**3** – Bir dil sunucusu "tanıma git" isteğini cevaplamak için hangi bilgilere ihtiyaç duyar? Bu bilgiler Ders 20.10'daki hangi niteliklerle hesaplanabilir?

**4** – tree-sitter'ın artımlı ayrıştırması, Ders 20.10'daki talep güdümlü değerlendiricideki hangi fikre benziyor? Bir dosyada tek bir karakter değişince ne yeniden hesaplanmalı?

<details>
<summary>Cevaplar</summary>

**1** – Tanım dilinde "çok satırlı yorum: başlangıç `/*`, bitiş `*/`" gibi bir satır; TextMate'te bunun karşılığı `begin`/`end` desenli bir kural (dizgiler gibi). C vurgulayıcısında satır satır okuma yetmez: yorumun satır sonunda bitmediğini hatırlayan bir durum gerekir. İç içe yorumlar (`/* /* */ */`) ise düzenli değil (Ders 14.6'daki parantez dengesi gibi); TextMate'in `begin`/`end`'i özyinelemeli kurallarla bunu taklit edebiliyor ama düzenli ifadeler tek başına yetmiyor. Bu, renklendirmenin neden giderek gerçek ayrıştırıcılara (tree-sitter, semantic tokens) taşındığının bir örneği.

**2** – Avantaj: belirsizlik yok. Ders 20.11'deki sarkan `else` çakışması izdüşümsel bir editörde ortaya çıkmaz, çünkü kullanıcı `else`'i doğrudan belirli bir `if` düğümüne ekliyor. Dezavantaj: programlar metin olmadığı için `diff`, `grep` ve Ders 18.19'daki altın dosya testleri gibi metin araçları doğrudan çalışmıyor; sürüm denetimi için ağacın özel bir metin serileştirmesi gerekiyor.

**3** – Her ad kullanımının hangi bildirime bağlandığı (ad çözümleme) ve her bildirimin dosyadaki konumu. Ders 20.10'daki `ortam` miras niteliği, adların görünür bildirimlerini yukarıdan aşağı taşıyordu; ortama türün yanında **bildirimin konumunu** da koymak ve her `e_ad` düğümüne `tanim` adlı sentezlenmiş bir nitelik (`bul(E.ortam, $metin)`'in konumu) eklemek yeterli. Statix'in kapsam çizgeleri bu fikrin genelleştirilmiş hali (modüller, içe aktarmalar, iç içe kapsamlar).

**4** – İkisi de "yalnızca gerekeni, ve önceki sonuçları saklayarak hesapla" fikri. Ders 20.10'da nitelikler düğümlerde saklanıyordu; bir düğüm değişince ona bağlı nitelikleri geçersiz kılıp yeniden hesaplamak artımlı değerlendirme olurdu. tree-sitter'da değişen karakterin çevresindeki düğümler geçersiz sayılıyor, ayrıştırıcı eski ağacın etkilenmeyen alt ağaçlarını olduğu gibi yeniden kullanıyor; ağacın tamamı değil, değişikliğin dokunduğu yol yeniden ayrıştırılıyor.

</details>

---

## Kaynaklar

- Martin Fowler, "Language Workbenches: The Killer-App for Domain Specific Languages?", martinfowler.com, 2005.
- Lennart C. L. Kats ve Eelco Visser, "The Spoofax Language Workbench: Rules for Declarative Specification of Languages and IDEs", *OOPSLA* 2010.
- Sebastian Erdweg ve diğerleri, "The State of the Art in Language Workbenches", *SLE* 2013.
- Hendrik van Antwerpen, Casper Bach Poulsen, Arjen Rouvoet ve Eelco Visser, "Scopes as Types", *OOPSLA* 2018 (Statix).
- Markus Voelter ve diğerleri, *DSL Engineering*, 2013, Bölüm III (MPS ve mbeddr).
- Paul Klint, Tijs van der Storm ve Jurgen Vinju, "Rascal: A Domain Specific Language for Source Code Analysis and Manipulation", *SCAM* 2009.
- Microsoft, *Language Server Protocol Specification*, microsoft.github.io/language-server-protocol.

**Sıradaki ders:** Kendi dil tezgâhımız 1. Bir gramer ve ağaç kurma tanımından sözcük çözümleyici, özyinelemeli inişli ayrıştırıcı ve AST kodu üreten meta-üretici.

---

## Ek: vurgu.c

<details>
<summary>vurgu.c</summary>

```c
/* vurgu.c: tek bir sozcuk tanimindan iki editor hizmeti ureten arac (Ders 20.15).
   vurgu dil.vurgu -tm   VS Code icin TextMate grameri (JSON)
   vurgu dil.vurgu -c    terminalde ANSI renkleriyle vurgulayan bir C programi */
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
static char ad[32], uzanti[16], yorum[8], dizgi[4], anahtar[64][24], sabit[32][24], islec[64][8];
static int nanahtar, nsabit, nislec;
static void oku(const char *yol) {
    FILE *f = fopen(yol, "r"); if (!f) { perror(yol); exit(1); }
    char s[512];
    while (fgets(s, sizeof s, f)) {
        if (s[0] == '#' || s[0] == '\n') continue;
        char k[16]; int n; sscanf(s, "%15s%n", k, &n);
        char *p = s + n;
        for (char *t = strtok(p, " \t\n"); t; t = strtok(NULL, " \t\n")) {
            if (!strcmp(k, "ad")) snprintf(ad, 32, "%s", t);
            else if (!strcmp(k, "uzanti")) snprintf(uzanti, 16, "%s", t);
            else if (!strcmp(k, "yorum")) snprintf(yorum, 8, "%s", t);
            else if (!strcmp(k, "dizgi")) snprintf(dizgi, 4, "%s", t);
            else if (!strcmp(k, "anahtar")) snprintf(anahtar[nanahtar++], 24, "%s", t);
            else if (!strcmp(k, "sabit")) snprintf(sabit[nsabit++], 24, "%s", t);
            else if (!strcmp(k, "islec")) snprintf(islec[nislec++], 8, "%s", t);
        }
    }
    fclose(f);
}
static void rx(const char *s) {                    /* JSON icinde duzenli ifade kacisi */
    for (; *s; s++) { if (strchr("\\.*+?()[]{}|^$/", *s)) printf("\\\\"); if (*s == '"') printf("\\"); putchar(*s); }
}
static int uzun_once(const void *a, const void *b) { return (int)strlen(b) - (int)strlen(a); }
static void textmate(void) {
    /* Oniguruma secenekleri soldan saga dener: "=" "=="'den once gelirse "==" iki "=" olur. En uzunlar once. */
    qsort(islec, nislec, sizeof islec[0], uzun_once);
    printf("{\n  \"name\": \"%s\",\n  \"scopeName\": \"source.%s\",\n  \"fileTypes\": [\"%s\"],\n  \"patterns\": [\n", ad, ad, uzanti + 1);
    printf("    { \"name\": \"comment.line.%s\", \"match\": \"", ad); rx(yorum); printf(".*$\" },\n");
    printf("    { \"name\": \"string.quoted.%s\", \"begin\": \"", ad); rx(dizgi); printf("\", \"end\": \""); rx(dizgi); printf("\" },\n");
    printf("    { \"name\": \"keyword.control.%s\", \"match\": \"\\\\b(", ad);
    for (int i = 0; i < nanahtar; i++) printf("%s%s", i ? "|" : "", anahtar[i]);
    printf(")\\\\b\" },\n    { \"name\": \"constant.language.%s\", \"match\": \"\\\\b(", ad);
    for (int i = 0; i < nsabit; i++) printf("%s%s", i ? "|" : "", sabit[i]);
    printf(")\\\\b\" },\n    { \"name\": \"constant.numeric.%s\", \"match\": \"\\\\b[0-9]+\\\\b\" },\n", ad);
    printf("    { \"name\": \"keyword.operator.%s\", \"match\": \"", ad);
    for (int i = 0; i < nislec; i++) { if (i) printf("|"); rx(islec[i]); }
    printf("\" }\n  ]\n}\n");
}
static void c_vurgulayici(void) {
    printf("/* vurgu tarafindan uretildi: %s dili icin ANSI vurgulayici */\n#include <ctype.h>\n#include <stdio.h>\n#include <string.h>\n", ad);
    printf("static const char *const anahtar[] = {"); for (int i = 0; i < nanahtar; i++) printf("\"%s\", ", anahtar[i]); printf("0};\n");
    printf("static const char *const sabit[] = {"); for (int i = 0; i < nsabit; i++) printf("\"%s\", ", sabit[i]); printf("0};\n");
    printf("static const char *const islec[] = {"); for (int i = 0; i < nislec; i++) printf("\"%s\", ", islec[i]); printf("0};\n");
    printf("static int icinde(const char *const *l, const char *s, size_t n) { for (; *l; l++) if (strlen(*l) == n && !strncmp(*l, s, n)) return 1; return 0; }\n");
    printf("int main(void) {\n    char s[4096];\n    while (fgets(s, sizeof s, stdin)) {\n        for (char *p = s; *p; ) {\n");
    printf("            if (!strncmp(p, \"%s\", %zu)) { printf(\"\\033[90m%%s\\033[0m\", p); break; }   /* yorum: gri */\n", yorum, strlen(yorum));
    printf("            if (*p == '%s') { char *q = strchr(p + 1, '%s'); int n = q ? (int)(q - p + 1) : (int)strlen(p); printf(\"\\033[32m%%.*s\\033[0m\", n, p); p += n; continue; }\n", dizgi, dizgi);
    printf("            if (isalpha((unsigned char)*p) || *p == '_') {\n                char *q = p; while (isalnum((unsigned char)*q) || *q == '_') q++;\n");
    printf("                const char *r = icinde(anahtar, p, q - p) ? \"\\033[1;35m\" : icinde(sabit, p, q - p) ? \"\\033[36m\" : \"\";\n");
    printf("                printf(\"%%s%%.*s%%s\", r, (int)(q - p), p, *r ? \"\\033[0m\" : \"\"); p = q; continue;\n            }\n");
    printf("            if (isdigit((unsigned char)*p)) { char *q = p; while (isdigit((unsigned char)*q)) q++; printf(\"\\033[33m%%.*s\\033[0m\", (int)(q - p), p); p = q; continue; }\n");
    printf("            size_t en = 0; for (int i = 0; islec[i]; i++) { size_t n = strlen(islec[i]); if (n > en && !strncmp(p, islec[i], n)) en = n; }\n");
    printf("            if (en) { printf(\"\\033[1m%%.*s\\033[0m\", (int)en, p); p += en; continue; }\n");
    printf("            putchar(*p++);\n        }\n    }\n    return 0;\n}\n");
}
int main(int argc, char **argv) {
    if (argc < 3) { fprintf(stderr, "kullanim: vurgu dil.vurgu -tm | -c\n"); return 2; }
    oku(argv[1]);
    if (!strcmp(argv[2], "-tm")) textmate(); else c_vurgulayici();
    return 0;
}
```

</details>
