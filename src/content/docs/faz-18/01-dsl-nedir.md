---
title: "18.1 DSL nedir"
description: "Alana özgü dil ile genel amaçlı dilin farkı: ifade gücünü bilerek kısmak, alanın kavramlarını dilin kavramı yapmak; her gün kullanılan DSL'ler: SQL, düzenli ifadeler, make, printf bicim dizgisi, shader dilleri; bir SQL sorgusunun C karşılığı ve satır sayıları; printf'in bicim dizgisini yorumlayan küçük bir yorumlayıcı ve derleyicinin bu dili denetlemesi; yorumlanan ve derlenen DSL'ler; ne zaman DSL yazmaya değer, ne zaman değmez."
---

Faz 15 ve 16'da MiniC için bir derleyici yazdık; Faz 17'de bir dilin anlamının nasıl tanımlanacağını gördük. Bu faz o bilgiyi bir **araç** haline getiriyor: bir alanın problemlerini anlatmak için küçük bir dil tasarlamak ve o dilden okunabilir, derlenebilir C kodu üretmek. Bu tür dillere **alana özgü dil** (domain-specific language, DSL) deniyor.

Hedef dilin C olması bilinçli bir seçim: üretilen kodun kalitesini Faz 0–13'te öğrendiklerimizle ölçebiliyoruz. Taşma (Faz 3), hizalama ve bayt sırası (Faz 3–4), cache ve dallanma (Faz 11), SIMD (Faz 11) bu fazda üreticilerin doğru ve hızlı kod üretip üretmediğini denetlemek için kullanılacak.

---

## 1. Genel amaçlı ve alana özgü

C, Python, Java **genel amaçlı** diller (general-purpose language, GPL): her hesaplanabilir şey yazılabilir, hiçbir alana özel bir kavramları yok. Bir DSL ise bilerek **dar**: tek bir problem ailesini anlatıyor ve o ailenin kavramlarını dilin kendi kavramları yapıyor.

| | Genel amaçlı dil | DSL |
| --- | --- | --- |
| İfade gücü | Turing-tam | çoğu zaman bilerek değil |
| Kavramlar | değişken, döngü, fonksiyon | alanınki: tablo, sütun, durum, geçiş, kural |
| Kullanıcı | programcı | çoğu zaman alanın uzmanı |
| Ne söylenir | **nasıl** hesaplanacağı | **ne** istendiği |
| Analiz | genel olarak karar verilemez (Ders 14.9) | çoğu zaman karar verilebilir |

Son satır önemli. Faz 14'te gördük: Turing-tam bir dilde bir programın sonlanıp sonlanmadığı, bir satıra ulaşılıp ulaşılmadığı gibi sorular genel olarak cevaplanamıyor. Bir düzenli ifadenin eşleştiği dil ise her zaman sonlu bir otomatla tanınıyor; iki düzenli ifadenin aynı dili tanıyıp tanımadığı karar verilebilir (Ders 14.5'teki küçültme). DSL'in ifade gücünü kısmak, onun hakkında **akıl yürütmeyi** mümkün kılıyor: bu fazın araçları her DSL programını çalıştırmadan denetleyecek, belgesini ve testini çıkaracak.

## 2. Her gün kullandığımız DSL'ler

Seri boyunca farkında olmadan birçok DSL kullandık.

**Düzenli ifadeler.** Faz 14'teki teorinin pratik hali:

```text
$ echo "Ankara Izmir 2024-12-07 x@ornek.com 192.168.1.10" | grep -oE '[0-9]{4}-[0-9]{2}-[0-9]{2}|[a-z]+@[a-z]+\.[a-z]+'
2024-12-07
x@ornek.com
```

Bir satırlık ifade, elle yazılsa onlarca satır tutacak bir tanıyıcıyı tanımlıyor. Ders 18.12'de bu ifadeleri doğrudan C fonksiyonlarına derleyeceğiz.

**make.** Bir Makefile "neyin neye bağlı olduğunu" ve "nasıl yeniden kurulacağını" söylüyor; **hangi sırayla** ve **hangi adımların gerektiğini** make çıkarıyor:

```make
# Makefile: hedef, bagimliliklar ve tarif; make yalniz eskiyen hedefleri yeniden kurar
program: ana.o topla.o
	cc -o program ana.o topla.o

%.o: %.c
	cc -c $<
```

```text
$ make
cc -c ana.c
cc -c topla.c
cc -o program ana.o topla.o
$ make
make: `program' is up to date.
$ touch topla.c && make
cc -c topla.c
cc -o program ana.o topla.o
5
```

İkinci `make` hiçbir şey yapmadı; `topla.c` değişince yalnızca o ve bağlantı adımı yeniden çalıştı. Programcı bir bağımlılık grafiği tanımladı; make bu grafiği Faz 8'deki topolojik sıralamayla dolaştı ve dosya zamanlarına bakarak gereksiz düğümleri atladı.

**SQL.** İlişkisel cebirin (Codd, 1970) bir sözdizimi. Bir satış tablosunda en çok ciro yapan üç şehir:

```sql
-- en cok ciro yapan uc sehir
.mode csv
.import satis.csv satis
.mode column
SELECT sehir, SUM(adet * fiyat) AS ciro, COUNT(*) AS satir
FROM satis
GROUP BY sehir
ORDER BY ciro DESC
LIMIT 3;
```

```text
$ sqlite3 :memory: < sorgu.sql
sehir     ciro    satir
--------  ------  -----
Istanbul  3950.0  3    
Ankara    1635.0  2    
Izmir     1230.0  3    
```

Aynı sorunun C ile yazılışı:

```c
/* ciro.c: sorgu.sql'deki tek SELECT'in C ile yazilisi (Ders 18.1) */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct { char sehir[32]; double ciro; int satir; } Grup;

static int karsilastir(const void *a, const void *b) {
    double x = ((const Grup *)a)->ciro, y = ((const Grup *)b)->ciro;
    return x < y ? 1 : x > y ? -1 : 0;                  /* azalan */
}

int main(void) {
    FILE *f = fopen("satis.csv", "r");
    if (!f) { perror("satis.csv"); return 1; }
    char satir[256];
    Grup g[64];
    int n = 0;
    fgets(satir, sizeof satir, f);                       /* baslik satiri */
    while (fgets(satir, sizeof satir, f)) {
        char sehir[32], urun[32];
        int adet;
        double fiyat;
        if (sscanf(satir, "%31[^,],%31[^,],%d,%lf", sehir, urun, &adet, &fiyat) != 4) continue;
        int i = 0;
        while (i < n && strcmp(g[i].sehir, sehir)) i++;  /* GROUP BY sehir */
        if (i == n) { strcpy(g[n].sehir, sehir); g[n].ciro = 0; g[n].satir = 0; n++; }
        g[i].ciro += adet * fiyat;                       /* SUM(adet * fiyat) */
        g[i].satir++;                                    /* COUNT(*) */
    }
    fclose(f);
    qsort(g, n, sizeof g[0], karsilastir);               /* ORDER BY ciro DESC */
    for (int i = 0; i < n && i < 3; i++)                 /* LIMIT 3 */
        printf("%-9s %7.1f %d\n", g[i].sehir, g[i].ciro, g[i].satir);
    return 0;
}
```

```text
$ ./ciro
Istanbul   3950.0 3
Ankara     1635.0 2
Izmir      1230.0 3
```

SQL sorgusu 5 satır (yorum ve `.import` gibi sqlite komutları hariç), C sürümü 36 satır. Ama asıl fark satır sayısı değil: C sürümü **bir algoritma** seçti (doğrusal arama ile gruplama, `qsort`), SQL sürümü seçmedi. Tablo bir milyon satır olsaydı C kodunu yeniden yazmamız gerekirdi (doğrusal arama yerine bir karma tablosu, Faz 8); SQL'de veritabanı sorgu planlayıcısı (bir optimize edici, Faz 16'nın kuzeni) bunu kendisi seçiyor. C koddaki her yorumun bir SQL anahtar kelimesine karşılık gelmesine dikkat: DSL, bir algoritma ailesinin parametreleri.

Aynı soruyu Unix'in bir başka DSL'i, awk, tek satırla çözüyor:

```text
$ awk -F, 'NR > 1 { c[$1] += $3 * $4 } END { for (s in c) print c[s], s }' satis.csv | sort -rn | head -3
3950 Istanbul
1635 Ankara
1230 Izmir
```

**printf'in biçim dizgisi.** Faz 2'nin ilk programından beri kullandığımız `"%5d"` kendi sözdizimi ve anlamı olan küçük bir dil: `%`, bayraklar, genişlik, duyarlık, dönüşüm harfi. printf onu **çalışma zamanında yorumluyor**. Bir alt kümesinin yorumlayıcısı:

```c
/* bicim.c: printf'in bicim dizgisi kucuk bir dil; onu yorumlayan bir alt kume (Ders 18.1).
   Desteklenen: %d %u %x %s %c %%, bayraklar '-' ve '0', genislik. */
#include <stdarg.h>
#include <stdio.h>

static int mini_printf(const char *b, ...) {
    va_list va;
    va_start(va, b);
    int yazilan = 0;
    for (; *b; b++) {
        if (*b != '%') { putchar(*b); yazilan++; continue; }
        b++;
        int sola = 0, sifir = 0, genislik = 0;
        for (;; b++) { if (*b == '-') sola = 1; else if (*b == '0') sifir = 1; else break; }   /* bayraklar */
        while (*b >= '0' && *b <= '9') genislik = genislik * 10 + (*b++ - '0');                 /* genislik */
        char tampon[32], *s = tampon + sizeof tampon - 1;
        *s = 0;
        switch (*b) {                                                                             /* donusum */
        case 'd': { int x = va_arg(va, int); unsigned u = x < 0 ? 0u - (unsigned)x : (unsigned)x;
                    do *--s = (char)('0' + u % 10); while (u /= 10);
                    if (x < 0) *--s = '-'; break; }
        case 'u': { unsigned u = va_arg(va, unsigned); do *--s = (char)('0' + u % 10); while (u /= 10); break; }
        case 'x': { unsigned u = va_arg(va, unsigned); do *--s = "0123456789abcdef"[u % 16]; while (u /= 16); break; }
        case 'c': *--s = (char)va_arg(va, int); break;
        case 's': s = va_arg(va, char *); break;
        case '%': *--s = '%'; break;
        default: *--s = '?';
        }
        int n = 0; while (s[n]) n++;
        if (!sola) for (; n < genislik; genislik--) { putchar(sifir ? '0' : ' '); yazilan++; }
        for (; *s; s++) { putchar(*s); yazilan++; }
        if (sola) for (; n < genislik; genislik--) { putchar(' '); yazilan++; }
    }
    va_end(va);
    return yazilan;
}

int main(void) {
    const char *b = "[%5d] [%-5d] [%05d] [%x] [%-8s] [%c] %%\n";
    mini_printf(b, 42, 42, 42, 255, "dsl", '!');
    printf(b, 42, 42, 42, 255, "dsl", '!');
    return 0;
}
```

```text
$ ./bicim
[   42] [42   ] [00042] [ff] [dsl     ] [!] %
[   42] [42   ] [00042] [ff] [dsl     ] [!] %
```

İki satır aynı: `mini_printf` dilin bir alt kümesinin doğru bir yorumlayıcısı. Dikkat çekici olan derleyicinin bu dili **bilmesi**. Clang biçim dizgisini derleme zamanında ayrıştırıp argümanların tiplerini denetliyor; bir DSL'in tip denetimi (Ders 18.17), konak dilin derleyicisine gömülmüş:

```c
#include <stdio.h>
int main(void) {
    long n = 10;
    printf("%d adet, %s\n", n, 3.5);   /* derleyici bicim dilini biliyor: tipleri denetliyor */
    return 0;
}
```

```text
$ clang -Wall -c bicim_hata.c
bicim_hata.c:4:29: warning: format specifies type 'int' but the argument has type 'long' [-Wformat]
bicim_hata.c:4:32: warning: format specifies type 'char *' but the argument has type 'double' [-Wformat]
2 warnings generated.
```

**Shader dilleri.** GLSL, HLSL ve Apple'ın Metal'i, ekran kartında her piksel ya da her köşe için paralel çalışan küçük programları yazmak için tasarlanmış C'ye benzer diller: vektör ve matris tipleri (`vec4`, `mat4`) dilin kendisinde, işaretçi yok, özyineleme yok (ekran kartında yığın yok), dallanma pahalı. Sürücüler bu programları çalışma anında ekran kartının makine diline derliyor. Ders 18.16'daki hesaplama çekirdeği DSL'i aynı fikrin küçük bir hali: vektör ifadelerini NEON komutlarına derleyeceğiz.

## 3. Yorumlamak ya da derlemek

Bir DSL iki şekilde çalıştırılabilir:

- **Yorumlamak:** DSL programı veri olarak okunur, her çalıştırmada bir yorumlayıcı onu adım adım işler. printf, `regcomp`/`regexec`, SQL veritabanları (sorgu planını bir "sanal makinede" çalıştırıyorlar; SQLite'ın VDBE'si Faz 15'teki bytecode VM'in akrabası), awk.
- **Derlemek (kod üretmek):** DSL programı bir kez okunur, ondan genel amaçlı bir dilde kod üretilir, o kod derlenir. flex ve bison (Ders 15.12), re2c, protokol tanımlarından kod üreten araçlar (Protocol Buffers'ın `protoc`'u), GPU sürücülerinin shader derleyicileri.

Ders 18.6'da aynı DSL için ikisini de yazıp ölçeceğiz; Ders 18.12'de düzenli ifadelerden üretilen C kodunun `regexec`'ten 10–40 kat hızlı olduğunu göreceğiz. Ama derlemenin bedeli bir kurulum adımı: DSL değişince kod yeniden üretilmeli ve derlenmeli.

## 4. Ne zaman DSL yazmaya değer?

Bir DSL yazmak bir dil tasarlamak demek: sözdizimi, anlam, hata mesajları, araçlar, belgeler. Bu yatırım ancak şu durumlarda geri dönüyor:

1. **Aynı tür problem tekrar tekrar çıkıyorsa.** Bir protokolde tek bir mesaj için elle kodlayıcı yazmak bir DSL'den ucuz; yüz mesaj için değil (Ders 18.13).
2. **Problemin yapısı sabit, ayrıntıları değişiyorsa.** Bir durum makinesinin iskeleti hep aynı (durum, olay, geçiş); değişen hangi durumların ve geçişlerin olduğu. Bu "değişkenlikleri" Ders 18.3'te alan analiziyle çıkaracağız.
3. **Aynı tanımdan birden çok şey üretilecekse.** Kod, testler, belge, diyagram. Elle yazıldığında bunlar zamanla birbirinden ayrılıyor; tek bir tanımdan üretildiğinde ayrılamıyor (Ders 18.22).
4. **Alan uzmanı programcı değilse** ya da hata maliyeti yüksekse: DSL'in kısıtlı olması, yanlış şeylerin yazılamaması demek (Ders 18.17'deki birim hataları).
5. **Analiz gerekiyorsa:** ulaşılamayan durumlar, çakışan kurallar, sınır dışı erişimler. Genel amaçlı kodda bunları bulmak zor, DSL'de çoğu zaman kolay.

Değmediği durumlar: tek seferlik bir iş; alanın kendisi henüz anlaşılmamış (dil her hafta değişecekse); ya da var olan bir kütüphane yeterli. Bir uyarı da var: başarılı DSL'ler büyüme eğiliminde. Döngüler, değişkenler, fonksiyonlar eklene eklene sonunda kötü tasarlanmış bir genel amaçlı dile dönüşüyorlar (Make, CMake ve bazı yapılandırma dillerinin hikâyesi). Ders 18.3'teki alan analizi, dilin sınırını baştan çizmenin aracı.

## 5. Bu fazın yolu

| Dersler | Konu |
| --- | --- |
| 18.1–18.3 | DSL nedir, iç ve dış DSL'ler, alan analizi |
| 18.4–18.6 | Sözdizimi, anlam, yorumlayıcıdan üreticiye: Protokol DSL'i ve `prot` aracı |
| 18.7–18.10 | Kod üretmenin teknikleri: şablonlar, AST ve güzel yazıcı, adlar, hata ayıklama |
| 18.11–18.16 | Altı vaka: durum makinesi, regex, ikili biçim, lexer, parser, hesaplama çekirdeği |
| 18.17–18.19 | DSL'de tip sistemi, optimizasyon, üreticiyi test etmek |
| 18.20–18.21 | Konak dilin kendi üretim araçları: C++ şablonları ve `constexpr`, C ön işlemcisi |
| 18.22 | Proje: tek bir tanımdan C kodu, testler ve belge |

Bu fazın ana aracı `prot`, iki şeyi tanımlayan bir DSL'in derleyicisi: durum makineleri ve ikili mesaj biçimleri. Bir sunucunun oturum protokolü örneğin şöyle görünecek (Ders 18.22'de tamamı):

```text
mesaj Giris = 2 {
    u16 kullanici;
    u32 parola;
}
makine Oturum {
    olay Merhaba, Giris, Veri, Kapat, zaman_asimi;
    ...
    durum Tanisildi {
        Giris [parola == 1234 && deneme < 3] -> Acik { yaz "hos geldin", kullanici; }
        Giris [deneme < 2] -> Tanisildi { deneme = deneme + 1; }
        ...
```

---

## Alıştırmalar

**1** – Şu araçlardan hangileri DSL? Her biri için alanını ve neyi yorumladığını ya da derlediğini söyle: `find -name '*.c' -mtime -1`, `jq '.[] | .ad'`, LaTeX, CSS, `crontab` satırları, Graphviz'in `dot` dili.

**2** – `ciro.c`'ye "yalnızca kalem satışları" koşulu eklemek kaç satır değişiklik gerektirir? SQL'de?

**3** – `mini_printf`'e duyarlık (`%.3s`: en fazla 3 karakter) ekle. Dilin sözdizimi nasıl değişir?

**4** – Bir yapılandırma dosyası biçimi (INI, TOML, YAML) DSL midir? Turing-tam olması gerekir mi? Olursa ne kaybedilir?

<details>
<summary>Cevaplar</summary>

**1** – Hepsi DSL. `find`'ın ifade dili (`-name`, `-mtime`, `-and`), dosya ağacını gezen bir yorumlayıcıda; `jq` JSON dönüşümleri, yorumlanan bir sorgu dili; LaTeX dizgi (Turing-tam bir makro dili, bu yüzden bir DSL'in büyüyüp genelleşmesinin örneği); CSS görünüm kuralları, tarayıcının kural eşleyicisinde; crontab zaman ifadeleri, cron'un zamanlayıcısında; `dot` grafik tanımları, Graphviz'in yerleşim algoritmalarına girdi (Ders 18.22'de durum makinesinden `dot` üreteceğiz).

**2** – C'de `sscanf`'ten sonra bir `if (strcmp(urun, "kalem")) continue;` satırı; SQL'de `WHERE urun = 'kalem'`. İkisi de tek satır; ama SQL'de veritabanı bu koşulu bir dizinle hızlandırabilir, C'de algoritma değişmez.

**3** – Genişlikten sonra isteğe bağlı `.` ve bir sayı: `% [bayraklar] [genislik] [. duyarlik] donusum`. `%s` için dizginin ilk *duyarlık* karakterini yaz; sayılarda en az bu kadar basamak (sola sıfır). Sözdizimi bir düzenli ifadeyle tanımlanabilir: `%[-0]*[0-9]*(\.[0-9]+)?[duxcs%]`.

**4** – Evet: anahtarlar, bölümler ve değer tipleri olan bir veri dili. Turing-tam olması gerekmez; olursa (ör. bir yapılandırmanın içinde döngü ve koşul yazılabilirse) yapılandırmayı okumak bir programı çalıştırmak olur: sonlanmayabilir, sonucu analiz edilemez, güvenlik açığı oluşturabilir. Dhall ve CUE gibi yapılandırma dilleri bu yüzden bilerek Turing-tam değil.

</details>

---

## Kaynaklar

- Martin Fowler, *Domain-Specific Languages*, Addison-Wesley, 2010, Bölüm 1–2.
- Markus Voelter ve diğerleri, *DSL Engineering*, 2013, Bölüm 1–2 (çevrimiçi).
- Jon Bentley, "Little Languages", *Communications of the ACM* 29(8), 1986.
- Arie van Deursen, Paul Klint ve Joost Visser, "Domain-Specific Languages: An Annotated Bibliography", *ACM SIGPLAN Notices* 35(6), 2000.
- Marjan Mernik, Jan Heering ve Anthony M. Sloane, "When and How to Develop Domain-Specific Languages", *ACM Computing Surveys* 37(4), 2005.
- E. F. Codd, "A Relational Model of Data for Large Shared Data Banks", *Communications of the ACM* 13(6), 1970.

**Sıradaki ders:** İç ve dış DSL. Konak dilin içinde (C makroları, C++ akıcı arayüzleri) ve kendi sözdizimiyle yazılan DSL'ler; aynı durum makinesinin üç biçimi ve hata mesajlarının, denetimlerin ve maliyetin karşılaştırması.
