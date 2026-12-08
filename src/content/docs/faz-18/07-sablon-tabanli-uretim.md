---
title: "18.7 Şablon tabanlı üretim"
description: "Kodu metin şablonlarıyla üretmek: yer tutucular, tekrarlanan bölümler ve veri modeli; 120 satırlık bir şablon motoru; üç tuzak: çok satırlı değerlerin girintisi, C dizgisi içindeki tırnak ve ters bölü, printf biçim dizgisine sızan yüzde işareti; üretilen kodun derlenmemesi ve sessizce yanlış çalışması; filtreler ve girintiyi koruyan ekleme ile çözüm; şablonun ve modelin ayrılması; prot üreticisinin yaklaşımı."
---

Ders 18.6'daki üretici C kodunu `fprintf` benzeri çağrılarla, satır satır yazıyordu. Bunun yaygın bir alternatifi **şablon** (template): üretilecek dosyanın neredeyse tamamını hedef dilde yazmak ve değişen yerlere **yer tutucular** koymak. Web sayfaları (Jinja, Mustache, ERB), yapılandırma dosyaları (Helm), ve birçok kod üreticisi (Protocol Buffers'ın bazı eklentileri, Swagger/OpenAPI üreticileri, Parr'ın StringTemplate'i) böyle çalışıyor. Şablonun en büyük avantajı okunabilirlik: üretilecek kod şablonda doğrudan görülüyor. En büyük tehlikesi ise şablon motorunun hedef dili **bilmemesi**: metni metne yapıştırıyor; hedef dilin sözdizimi kurallarını korumak şablonu yazanın sorumluluğu.

---

## 1. Küçük bir şablon motoru

Yer tutucular `{{ad}}`, tekrarlanan bölümler `{{#liste}}...{{/liste}}` (Mustache sözdizimi):

```c
/* sablon.c: kucuk bir metin sablonu motoru ve uc tuzagi (Ders 18.7).
   Sablon sozdizimi:
     {{ad}}            degeri oldugu gibi koy
     {{ad|c}}          C dizgisi icin kacir (\" \\ \n %)
     {{#liste}}..{{/liste}}   listenin her elemani icin tekrarla
     {{>ad}}           cok satirli degeri, isaretin bulundugu sutundaki girintiyle koy
   Kullanim: sablon (naif|duzgun) */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ---- veri: ad -> metin ya da ad -> eleman listesi ---- */
typedef struct Veri Veri;
typedef struct { const char *ad, *metin; Veri *liste; int n; } Alan;
struct Veri { Alan alan[8]; int n; };
static const Alan *bul(const Veri *v, const char *ad, size_t uz) {
    for (int i = 0; i < v->n; i++) if (strlen(v->alan[i].ad) == uz && !strncmp(v->alan[i].ad, ad, uz)) return &v->alan[i];
    return NULL;
}

/* ---- filtreler ---- */
static void c_kacir(FILE *o, const char *s) {
    for (; *s; s++) {
        if (*s == '"' || *s == '\\') fprintf(o, "\\%c", *s);
        else if (*s == '\n') fputs("\\n", o);
        else if (*s == '%') fputs("%%", o);
        else fputc(*s, o);
    }
}
static void girintili(FILE *o, const char *s, int sutun) {   /* ilk satirdan sonrakileri de ayni sutuna */
    for (; *s; s++) {
        fputc(*s, o);
        if (*s == '\n' && s[1]) for (int i = 0; i < sutun; i++) fputc(' ', o);
    }
}

/* ---- motor ---- */
static void isle(const char *s, const char *son, const Veri *v, FILE *o, int *sutun) {
    while (s < son) {
        const char *ac = strstr(s, "{{");
        if (!ac || ac >= son) ac = son;
        for (; s < ac; s++) { fputc(*s, o); *sutun = *s == '\n' ? 0 : *sutun + 1; }
        if (s >= son) return;
        const char *kapa = strstr(s, "}}");
        const char *ic = s + 2;
        size_t uz = kapa - ic;
        if (*ic == '#') {                                 /* {{#liste}} ... {{/liste}} */
            char bitis[64]; snprintf(bitis, sizeof bitis, "{{/%.*s}}", (int)(uz - 1), ic + 1);
            const char *govde = kapa + 2, *gson = strstr(govde, bitis);
            const Alan *a = bul(v, ic + 1, uz - 1);
            if (*govde == '\n') govde++;                  /* {{#..}} satirinin kendisi ciktiya girmesin */
            for (int i = 0; a && i < a->n; i++) isle(govde, gson, &a->liste[i], o, sutun);
            s = gson + strlen(bitis);
            if (*s == '\n') s++;
            continue;
        }
        int yerlesik = *ic == '>';
        if (yerlesik) { ic++; uz--; }
        const char *boru = memchr(ic, '|', uz);
        size_t aduz = boru ? (size_t)(boru - ic) : uz;
        const Alan *a = bul(v, ic, aduz);
        const char *deger = a && a->metin ? a->metin : "";
        if (boru && !strncmp(boru + 1, "c}}", 3)) c_kacir(o, deger);
        else if (yerlesik) girintili(o, deger, *sutun);
        else fputs(deger, o);
        *sutun += (int)strlen(deger);
        s = kapa + 2;
    }
}

int main(int argc, char **argv) {
    int duzgun = argc > 1 && !strcmp(argv[1], "duzgun");
    /* veri: her biri bir mesaj basan fonksiyonlar */
    static Veri m[3] = {
        {{{"ad", "acilis", 0, 0}, {"metin", "Program basladi", 0, 0},
          {"govde", "int i = 0;\nwhile (i < 3) {\n    printf(\"%d\\n\", i);\n    i++;\n}", 0, 0}}, 3},
        {{{"ad", "dosya_yok", 0, 0}, {"metin", "\"ayar.ini\" bulunamadi", 0, 0}, {"govde", "return;", 0, 0}}, 3},
        {{{"ad", "ilerleme", 0, 0}, {"metin", "%50 tamamlandi", 0, 0}, {"govde", "fflush(stdout);", 0, 0}}, 3},
    };
    Veri kok = {{{"mesajlar", 0, m, 3}}, 1};
    const char *naif =
        "#include <stdio.h>\n"
        "{{#mesajlar}}\n"
        "void {{ad}}(void) {\n"
        "    printf(\"{{metin}}\\n\");\n"
        "    {{govde}}\n"
        "}\n"
        "{{/mesajlar}}\n";
    const char *iyi =
        "#include <stdio.h>\n"
        "{{#mesajlar}}\n"
        "void {{ad}}(void) {\n"
        "    printf(\"{{metin|c}}\\n\");\n"
        "    {{>govde}}\n"
        "}\n"
        "{{/mesajlar}}\n";
    const char *s = duzgun ? iyi : naif;
    int sutun = 0;
    isle(s, s + strlen(s), &kok, stdout, &sutun);
    return 0;
}
```

Motor üç parçadan oluşuyor: bir **veri modeli** (her alan ya bir metin ya da bir eleman listesi), bir **şablon** (hedef dilde metin ve yer tutucular) ve ikisini birleştiren `isle`. `isle` şablonu baştan sona okuyor, `{{` görene kadar karakterleri olduğu gibi kopyalıyor; bir listeyle karşılaşınca bölümün gövdesini listenin her elemanı için özyinelemeyle işliyor. Veride üç mesaj fonksiyonu var; her biri bir metin yazıp bir gövde çalıştıracak.

## 2. Naif şablon ve üç tuzak

Naif şablon her değeri olduğu gibi koyuyor:

```text
$ ./sablon naif > naif.c
#include <stdio.h>
void acilis(void) {
    printf("Program basladi\n");
    int i = 0;
while (i < 3) {
    printf("%d\n", i);
    i++;
}
}
void dosya_yok(void) {
    printf(""ayar.ini" bulunamadi\n");
    return;
}
void ilerleme(void) {
    printf("%50 tamamlandi\n");
    fflush(stdout);
}
```

İlk bakışta doğru görünüyor. Derleyelim:

```text
$ clang -Wall -c naif.c
naif.c:11:14: error: expected ')'
naif.c:15:16: warning: invalid conversion specifier ' ' [-Wformat-invalid-specifier]
1 warning and 1 error generated.
```

Üç ayrı sorun var, üçü de üretilen kodda farklı bir belirtiyle:

1. **Kaçış karakterleri (derleme hatası).** `"ayar.ini" bulunamadi` metnindeki tırnaklar C dizgisini kapattı: `printf(""ayar.ini" bulunamadi\n")`. Sonuç sözdizimi hatası. Daha kötü durumda bir ters bölü (`C:\yeni`) hiçbir hata vermeden `\y` gibi bir kaçış dizisine dönüşür; derleyici yalnızca uyarabilir.
2. **printf biçim dizgisi (uyarı ve yanlış çıktı).** `%50 tamamlandi` metni bir `printf` biçim dizgisine girdi; `%50 t` artık "50 genişlikte bir şey" demek. Derleyici uyardı; uyarı görmezden gelinirse program çalışma zamanında yanlış ya da tanımsız davranışlı bir çıktı üretir. Kullanıcı verisini biçim dizgisi olarak kullanmak C'de bilinen bir güvenlik açığı türü (format string vulnerability): `%n` ile belleğe yazmaya bile izin veriyor.
3. **Girinti (derleniyor ama okunaksız).** `acilis` fonksiyonunun gövdesi çok satırlı bir değer; yer tutucunun sütunu (4 boşluk) yalnızca ilk satıra uygulandı, `while` döngüsü sola yaslandı. Derleyici umursamıyor; ama Ders 18.10'da göreceğimiz gibi üretilen kod okunacak, hata ayıklanacak ve değişiklikler gözden geçirilecek; okunaksız kod bunları zorlaştırıyor.

Bu üçünün ortak noktası: şablon motoru **değerin nereye konduğunu** bilmiyor. Aynı metin bir C dizgisinin içine, bir biçim dizgisine, bir yorumun içine ya da bir tanımlayıcı olarak konduğunda farklı biçimde kaçırılmalı. Web şablonlarında aynı sorun HTML'in içine kullanıcı verisi koymakta yaşanıyor (cross-site scripting); modern web şablon motorları bu yüzden varsayılan olarak HTML kaçırıyor.

## 3. Çözüm: bağlama göre kaçırma ve girintiyi koruma

Düzgün şablon iki şey kullanıyor: dizgi içine konacak değerler için bir **filtre** (`{{metin|c}}`: tırnak, ters bölü ve yeni satırı kaçırıyor, `%`'yi `%%` yapıyor) ve çok satırlı değerler için **girintiyi koruyan ekleme** (`{{>govde}}`: ikinci ve sonraki satırları, yer tutucunun bulunduğu sütundan başlatıyor):

```text
$ ./sablon duzgun > duzgun.c && clang -Wall -c duzgun.c
#include <stdio.h>
void acilis(void) {
    printf("Program basladi\n");
    int i = 0;
    while (i < 3) {
        printf("%d\n", i);
        i++;
    }
}
void dosya_yok(void) {
    printf("\"ayar.ini\" bulunamadi\n");
    return;
}
void ilerleme(void) {
    printf("%%50 tamamlandi\n");
    fflush(stdout);
}
(uyarisiz derlendi)
```

Filtre ve girinti, motorun kodundaki iki küçük fonksiyon (`c_kacir`, `girintili`). Şablon motoru sütunu izlemek için kopyaladığı her karakterde bir sayaç tutuyor.

Ama çözüm hâlâ **şablonu yazanın dikkatine** bağlı: `|c` filtresini bir yerde unutmak aynı hatayı geri getirir. Daha sağlam bir tasarım, şablon motorunun hedef dilin bağlamını izlemesi (bir dizginin içinde mi, dışında mı?) ve kaçırmayı kendisi seçmesi; HTML için bunu yapan motorlar var (Go'nun `html/template` paketi), C gibi bir dil için ise bu neredeyse bir ayrıştırıcı yazmak demek. O noktada Ders 18.8'deki yaklaşım daha mantıklı hale geliyor: metin yerine hedef dilin **ağacını** üretmek.

## 4. Şablon ve model ayrılığı

Terence Parr, StringTemplate'i tasarlarken bir ilke koydu: şablon yalnızca **gösterim** içermeli, hesap içermemeli (model-view separation). Şablonda döngü değil yalnızca "listeyi tekrarla", koşul değil yalnızca "değer varsa yaz" olmalı; hesaplanması gereken her şey (adların biçimlendirilmesi, sıralama, filtreleme) modelde hazırlanmalı. Bu motorun bilerek koşul ve aritmetik desteklememesi bu yüzden. Kural çiğnenince şablon kendi başına bir programlama diline dönüşüyor (Jinja ve ERB'de olduğu gibi) ve iki dilin (şablon dili ve hedef dil) iç içe geçtiği, ikisinin de araç desteği olmayan dosyalar ortaya çıkıyor.

## 5. prot'un yaklaşımı

Bu fazın üreticisi `prot` şablon motoru kullanmıyor; kodu `yaz(...)` çağrılarıyla yazıyor ve her çağrıda girintiyi kendisi yönetiyor:

```c
/* ---- yazici: girinti ve satir sayaci (#line yonergeleri icin) ---- */
typedef struct { FILE *o; int girinti, satir; const char *ad; } Yazici;
static void yaz(Yazici *y, const char *bicim, ...) {
    va_list va;
    char tampon[4096];
    va_start(va, bicim);
    vsnprintf(tampon, sizeof tampon, bicim, va);
    va_end(va);
    if (tampon[0] && tampon[0] != '#')
        for (int i = 0; i < y->girinti; i++) fputs("    ", y->o);
    fputs(tampon, y->o);
    fputc('\n', y->o);
    y->satir++;
}

static Secenek sec;
static const Dosya *D;
```

Girinti bir sayaç (`girinti`), her blok açıldığında artırılıyor; böylece her satır doğru sütundan başlıyor. Dizgi kaçırma tek bir fonksiyonda:

```c
/* ---- C dizgisi: kacis karakterleri (Ders 18.7'deki tuzak) ---- */
static char *c_dize(const char *s) {
    char *r = malloc(strlen(s) * 4 + 3), *q = r;
    *q++ = '"';
    for (; *s; s++) {
        if (*s == '"' || *s == '\\') { *q++ = '\\'; *q++ = *s; }
        else if (*s == '%') { *q++ = '%'; *q++ = '%'; }           /* printf bicimine gidiyor */
        else if (*s == '\n') { *q++ = '\\'; *q++ = 'n'; }
        else *q++ = *s;
    }
    *q++ = '"'; *q = 0;
    return r;
}
```

ve `yaz` eylemlerinin metinleri yalnızca bu fonksiyondan geçerek koda giriyor. DSL kullanıcısı bir `yaz "%50 tamamlandi"` eylemi yazarsa:

```text
makine Yuzde {
    olay e;
    baslangic durum A {
        e -> A { yaz "%50 tamam, dosya C:\yeni"; }
    }
}
```

```text
$ prot c yuzde.prot yuzde && grep PROT_YAZDIR yuzde.c
            PROT_YAZDIR("%%50 tamam, dosya C:\\yeni\n");
(uyarisiz derlendi)
```

Yüzde işareti `%%`'ye, ters bölü `\\`'ye dönüştü; çıktı tam olarak DSL'de yazılan metin olacak. (Bu fazın DSL'inde dizgi içinde tırnak yazmanın yolu yok, çünkü sözcük çözümleyici kaçış dizisi tanımıyor; bu bilinçli bir sadelik.)

Şablonla ve `yaz` çağrılarıyla üretmenin ortak zayıflığı aynı: üretilen kodun **sözdizimsel olarak doğru** olduğunu ancak derleyerek öğreniyoruz. Ders 18.8 bunun garantili olduğu yolu gösteriyor.

---

## Alıştırmalar

**1** – `{{metin|c}}` filtresi bir C **yorumunun** içine konan değer için yeterli mi? Hangi metin bir yorumu bozar?

**2** – Bir şablonda bir tanımlayıcı olarak (`void {{ad}}(void)`) kullanılan değer için hangi denetim gerekir? Bir filtre mi, bir doğrulama mı?

**3** – Şablon motorunun `{{#liste}}` bölümlerinin içinde dış veriye (örneğin tüm listenin adı) erişmek istiyoruz. Mustache bunu bağlam yığınıyla yapıyor. `isle`'ye nasıl eklersin?

**4** – `girintili` fonksiyonu boş satırlara da girinti ekliyor mu? Bunun üretilen kodda ne zararı olur?

<details>
<summary>Cevaplar</summary>

**1** – Hayır: `*/` içeren bir metin yorumu kapatır ve geri kalanı kod olarak okunur. Yorum bağlamı için ayrı bir filtre gerekir (`*/`'yi `* /` yapmak gibi) ya da değer yoruma hiç konmamalı.

**2** – Bir doğrulama: tanımlayıcı yalnızca harf, rakam ve alt çizgiden oluşmalı, rakamla başlamamalı ve C'nin bir anahtar kelimesi olmamalı. "Kaçırmak" anlamlı değil (bir tanımlayıcının içinde tırnak olamaz); geçersiz bir ad modelde reddedilmeli. Ders 18.9'daki önek kuralı da burada uygulanır.

**3** – `isle`'ye bir bağlam yığını (`const Veri *ust[16]`) ver; `bul` önce en içteki bağlamda, bulamazsa dışarıdakilerde arasın. Liste bölümüne girerken elemanı yığına it, çıkarken çıkar.

**4** – Eklemiyor: girinti yalnızca bir yeni satırdan sonra **başka bir karakter daha** geliyorsa yazılıyor (`s[1]` denetimi); ama arada boş bir satır varsa (iki ardışık `\n`) ikinci satırın başına girinti yazılır ve satır sonunda boşluk kalır. Derleyici etkilenmez; ama sürüm denetimi araçları ve kod biçimlendiriciler satır sonundaki boşlukları gereksiz farklar olarak gösterir.

</details>

---

## Kaynaklar

- Terence Parr, "Enforcing Strict Model-View Separation in Template Engines", *WWW* 2004.
- Terence Parr, *Language Implementation Patterns*, Pragmatic Bookshelf, 2009, Bölüm 12 ("Generating DSLs with Templates").
- Mustache, "Logic-less templates" belirtimi (çevrimiçi).
- Martin Fowler, *Domain-Specific Languages*, Addison-Wesley, 2010, Bölüm 56 ("Templated Generation").
- Scut / team teso, "Exploiting Format String Vulnerabilities", 2001.

**Sıradaki ders:** AST tabanlı üretim. Hedef dilin ağacını kurup yazdırmak; öncelikten parantezler; Wadler'in güzel yazıcısı ile aynı kodu farklı satır genişliklerine sığdırmak.
