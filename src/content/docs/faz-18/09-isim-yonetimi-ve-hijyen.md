---
title: "18.9 İsim yönetimi ve hijyen"
description: "Üretilen kodda ad çakışmalarının dört türü: DSL adının C anahtar kelimesi ya da kütüphane adı olması, üreticinin kendi adlarıyla çarpışması, iki tanımın aynı global ad alanını paylaşması ve makro açılımında ad yakalama; öneklerle ad alanları, kullanıcıya açık adların doğrulanması, gensym ile taze adlar ve __COUNTER__; hijyenik makro kavramı ve Faz 17'deki değişken yakalamayla ilişkisi; bu ders yazılırken prot'ta bulunan bir hijyen açığı."
---

Bir kod üreticisi iki ayrı ad kümesini aynı dosyada buluşturuyor: DSL kullanıcısının seçtiği adlar (durumlar, olaylar, değişkenler) ve üreticinin kendisinin kullandığı adlar (fonksiyon parametreleri, yardımcı fonksiyonlar, geçici değişkenler). Hedef dilin de kendi ayrılmış adları var (anahtar kelimeler, standart kütüphane). Bu kümeler çakıştığında üretilen kod ya derlenmiyor ya da, daha kötüsü, derlenip yanlış çalışıyor. Bu problem Ders 17.2'deki **değişken yakalamanın** kod üretimindeki hali; çözümleri de aynı aileden: adları yeniden adlandırmak ve taze adlar üretmek.

---

## 1. Dört tür çakışma

Kasıtlı olarak kötü adlar seçilmiş bir makine:

```text
# anahtar.prot: adlari C'de anahtar kelime ya da kutuphane adi olan bir makine
makine Anahtar {
    olay printf(int), return;
    degisken int = 0, m = 0;
    baslangic durum default {
        printf -> case { int = int + 1; m = int; }
    }
    durum case {
        return -> default;
    }
}
```

DSL'in kendi kuralları açısından bu dosyada hiçbir sorun yok: `int`, `default`, `case` DSL'de sıradan adlar. Ama bu adlar C'ye olduğu gibi giderse:

```text
$ prot c anahtar.prot anahtar_naif -naif && clang -c anahtar_naif.c
uretilen/anahtar_naif.h:20:5: error: expected identifier
uretilen/anahtar_naif.h:21:5: error: expected identifier
uretilen/anahtar_naif.h:25:5: error: redefinition of 'printf'
uretilen/anahtar_naif.h:26:5: error: expected identifier
uretilen/anahtar_naif.h:31:13: error: cannot combine with previous 'type-name' declaration specifier
uretilen/anahtar_naif.c:15:16: error: expected expression
```

`-naif` kipi DSL adlarını hiç değiştirmeden kullanıyor; sonuç onlarca hata. Çakışmaların türleri:

1. **Hedef dilin ayrılmış adları.** `default`, `case`, `int`, `return` C anahtar kelimeleri; bir `enum` sabiti ya da yapı alanı olamazlar.
2. **Kütüphane adları.** `printf` adlı bir olay bir `enum` sabiti olunca `<stdio.h>`'deki `printf` fonksiyonuyla çakışıyor ("redefinition of 'printf'"). Daha sinsi durumda (bir yerel değişken `printf` adını gölgelerse) kod derlenir ama `yaz` eylemleri artık çalışmaz.
3. **Üreticinin kendi adları.** Üretilen `adim` fonksiyonunun parametreleri `m` (makine), `o` (olay), `p` (parametreler). DSL'de `m` adlı bir değişken ya da olay parametresi, naif üretimde bu adları gölgeliyor:

```text
# hijyen.prot: C'de anlami olan adlar kullanan bir makine
makine Isik {
    olay ayarla(m), kapat;
    degisken p = 0;
    baslangic durum Kapali {
        ayarla [m > 0] -> Acik { p = m; }
    }
    durum Acik {
        kapat -> Kapali;
        ayarla -> Acik { p = m; }
    }
}
makine Kapi {
    olay ac, kapat;
    baslangic durum Kapali { ac -> Acik; }
    durum Acik { kapat -> Kapali; }
}
```

```text
$ prot c hijyen.prot hijyen -naif && clang -c hijyen.c
uretilen/hijyen.h:41:5: error: redefinition of enumerator 'Kapali'
uretilen/hijyen.h:42:5: error: redefinition of enumerator 'Acik'
uretilen/hijyen.h:47:5: error: redefinition of enumerator 'kapat'
uretilen/hijyen.c:27:20: error: member reference type 'int64_t' (aka 'long long') is not a pointer
uretilen/hijyen.c:28:20: error: member reference type 'int64_t' (aka 'long long') is not a pointer
uretilen/hijyen.c:44:16: error: member reference type 'int64_t' (aka 'long long') is not a pointer
```

   `ayarla(m)` olayının parametresi `m`, üretilen kodda `const int64_t m = p[0];` oluyor ve bir sonraki satırdaki `m->durum` artık bir sayıya `->` uygulamaya çalışıyor.
4. **Ortak global ad alanı.** İki makinenin (`Isik` ve `Kapi`) ikisinde de `Kapali` ve `Acik` durumları var; C'nin `enum` sabitleri tek bir global ad alanında olduğu için "redefinition of enumerator" hataları.

## 2. Çözüm 1: önekler (ad alanları)

`prot`'un varsayılan üretimi her DSL adını, türünü ve sahibini belirten bir önekle yazıyor:

```c
/* ---- adlar: DSL'deki adlar C'deki adlarla carpismasin diye onekleniyor (Ders 18.9) ---- */
static char *ad(const char *bicim, ...) {
    char *s; va_list va;
    va_start(va, bicim);
    vasprintf(&s, bicim, va);
    va_end(va);
    return s;
}
static char *durum_adi(const Makine *m, int i) { return sec.naif ? strdup(m->durum[i].ad) : ad("%s_D_%s", m->ad, m->durum[i].ad); }
static char *olay_adi(const Makine *m, int i) { return sec.naif ? strdup(m->olay[i].ad) : ad("%s_O_%s", m->ad, m->olay[i].ad); }
static char *deg_adi(const Makine *m, int i) { return sec.naif ? strdup(m->deg[i].ad) : ad("v_%s", m->deg[i].ad); }
static char *param_adi(const Olay *o, int i) { return sec.naif ? strdup(o->param[i]) : ad("p_%s", o->param[i]); }
```

| DSL'deki ad | C'deki ad | Neden |
| --- | --- | --- |
| durum `Acik` (makine `Kapi`) | `Kapi_D_Acik` | makine ve tür öneki: iki makine çakışmaz |
| olay `kapat` | `Kapi_O_kapat` | aynı |
| değişken `m` | `v_m` (yapı alanı) | `v_` öneki: üreticinin `m`'siyle çakışmaz |
| parametre `m` | `p_m` (yerel) | `p_` öneki: `m`, `o`, `p` ile çakışmaz |

Öneklerin işe yaraması için bir koşul var: üreticinin kendi adları bu öneklerle **başlamamalı**. `prot`'un adları `m`, `o`, `p`, `prot_...`, `PROT_...` ve `<Makine>_adim` gibi biçimlerde; hiçbiri `v_`, `p_` ile başlamıyor ve `<Makine>_D_`, `<Makine>_O_` biçiminde değil. Böylece iki ad kümesi bir yapı gereği ayrık; çakışma imkânsız.

```text
$ prot c anahtar.prot anahtar && clang -Wall -c anahtar.c && echo temiz
temiz
```

```c
int Anahtar_adim(Anahtar *m, Anahtar_Olay o, const int64_t *p) {
    (void)p;
    switch (m->durum) {
    case Anahtar_D_default:
        switch (o) {
        case Anahtar_O_printf: {
            const int64_t p_int = p[0]; (void)p_int;
            m->v_int = prot_topla(p_int, INT64_C(1));
            m->v_m = p_int;
            m->durum = Anahtar_D_case;
            return 1;
        }
        default: break;
        }
```

`int` adlı değişken `m->v_int`, `printf` adlı olay `Anahtar_O_printf`, `int` adlı parametre `p_int` oldu. Kod çirkin ama doğru; ve önemli olan, kullanıcının bu kodu okuması değil çağırması (Ders 18.10'da hata ayıklarken bu adlara geri döneceğiz).

## 3. Çözüm 2: kullanıcıya açık adları doğrulamak

Her adı öneklemek her zaman mümkün değil: bazı adlar kullanıcının **çağıracağı API'nin** parçası. Makinenin adı (`Turnike`, `Turnike_baslat`, `Turnike_adim`), mesajların adları (`Merhaba`, `Merhaba_coz`) ve mesaj alanlarının adları (`m.surum`) kullanıcının kendi kodunda yazacağı adlar; onları `prot_m_Turnike` diye öneklemek kullanımı zorlaştırırdı. Bu adlar için çözüm **doğrulamak**: DSL'de geçerli ama C'de sorunlu bir ad seçilirse daha DSL aşamasında reddetmek.

Bu ders yazılırken `prot`'un ilk sürümünde tam bu açık vardı. Makinenin adı denetlenmiyordu ve `makine switch { ... }` dosyası denetimden geçip derlenmeyen bir C kodu üretiyordu (`typedef struct { ... } switch;`). Düzeltilmiş denetleyici:

```c
/* ---- C'ye oneksiz giden adlar (makine, mesaj, alan): C'nin ayrilmis kelimeleri ve uretilen adlar olamaz ---- */
static int c_ayrilmis(const char *a) {
    static const char *k[] = {"auto", "break", "case", "char", "const", "continue", "default", "do", "double", "else",
        "enum", "extern", "float", "for", "goto", "if", "inline", "int", "long", "register", "restrict", "return",
        "short", "signed", "sizeof", "static", "struct", "switch", "typedef", "union", "unsigned", "void", "volatile",
        "while", "bool", "true", "false", "_Bool", "Paket", "paket_coz", "main", NULL};
    for (int i = 0; k[i]; i++) if (!strcmp(k[i], a)) return 1;
    return !strncmp(a, "prot_", 5) || !strncmp(a, "PROT_", 5);
}
static void c_adi_denetle(const char *ad, Konum k, const char *ne) {
    if (c_ayrilmis(ad)) {
        tani(k, "hata", "'%s' uretilen C kodunda ayrilmis bir ad; %s adi olamaz", ad, ne);
        tani((Konum){0, 0}, "not", "%s adlari C'ye oneksiz gider (kullanicinin cagiracagi API'nin parcasi)", ne);
    }
}
```

```text
$ prot denetle anahtar_switch.prot
ornek/anahtar_switch.prot:2:8: hata: 'switch' uretilen C kodunda ayrilmis bir ad; makine adi olamaz
    2 | makine switch {
      |        ^~~~~~
      = makine adlari C'ye oneksiz gider (kullanicinin cagiracagi API'nin parcasi)
1 hata
```

Hata artık DSL aşamasında, DSL'in kavramlarıyla ve kullanıcının yazdığı satırda veriliyor; C derleyicisinin `typedef requires a name` mesajını görmesi gerekmiyor. Liste C'nin anahtar kelimelerini ve üreticinin öneksiz kullandığı adları (`Paket`, `paket_coz`, `prot_`/`PROT_` ile başlayanlar) içeriyor. Kütüphane adları (`printf`, `malloc`) da eklenebilir; ama C'nin standart kütüphanesi yüzlerce ad içeriyor ve hangi başlıkların dahil edileceği üretilen koda bağlı, bu yüzden kesin bir liste yerine önekleme daha sağlam.

## 4. Çözüm 3: taze adlar (gensym)

Üreticinin kendi **geçici** adlarına ihtiyaç duyduğu durumlar var: bir ifadeyi bir kez hesaplayıp sonucunu iki yerde kullanmak, bir döngü sayacı, bir ara sonuç. Bu adlar hem kullanıcı adlarıyla hem de birbiriyle çakışmamalı. Lisp'in çözümü `gensym` ("generate symbol"): her çağrıda daha önce hiç kullanılmamış bir ad döndüren bir fonksiyon (`G0001`, `G0002`, ...). Ders 17.2'deki yakalamayı önleyen yerine koymanın `taze` fonksiyonu tam buydu. Ders 18.16'daki hesaplama çekirdeği üreticisi geçici değerlere düğüm numarasıyla `t13`, `t17` adlarını veriyor; numaralar tek olduğu için çakışma yok.

C'nin ön işlemcisi de bir tür gensym sunuyor: `__COUNTER__` her kullanımda bir artan bir sayıya açılıyor (GCC, Clang ve MSVC uzantısı; standart C23 bunu içermiyor). Makrolarda ad yakalama:

```c
/* makro_hijyen.c: C makrolarinda ad yakalama ve gensym ile cozumu (Ders 18.9) */
#include <stdio.h>

/* ---- naif: makronun ici 't' adini kullaniyor ---- */
#define TAKAS_NAIF(a, b) do { int t = (a); (a) = (b); (b) = t; } while (0)

/* ---- hijyenik: her acilimda taze bir ad (gensym); __COUNTER__ her kullanimda bir artar ---- */
#define BIRLESTIR_(a, b) a##b
#define BIRLESTIR(a, b) BIRLESTIR_(a, b)
#define TAKAS_I(a, b, g) do { __typeof__(a) g = (a); (a) = (b); (b) = g; } while (0)
#define TAKAS(a, b) TAKAS_I(a, b, BIRLESTIR(takas_gecici_, __COUNTER__))

int main(void) {
    int s = 1, t = 2;
    TAKAS_NAIF(s, t);
    printf("naif:     s = %d, t = %d   (beklenen s = 2, t = 1)\n", s, t);
    s = 1; t = 2;
    TAKAS(s, t);
    printf("hijyenik: s = %d, t = %d\n", s, t);
    double x = 1.5, y = 2.5;
    TAKAS(x, y);                                       /* __typeof__: double icin de dogru */
    printf("double:   x = %g, y = %g\n", x, y);
    return 0;
}
```

```text
$ ./makro_hijyen
naif:     s = 1, t = 2   (beklenen s = 2, t = 1)
hijyenik: s = 2, t = 1
double:   x = 2.5, y = 1.5
$ clang -E makro_hijyen.c | grep "do {"
    do { int t = (s); (s) = (t); (t) = t; } while (0);
    do { __typeof__(s) takas_gecici_0 = (s); (s) = (t); (t) = takas_gecici_0; } while (0);
    do { __typeof__(x) takas_gecici_1 = (x); (x) = (y); (y) = takas_gecici_1; } while (0);
```

Naif makro `int t = (s); (s) = (t); (t) = t;` oldu: makronun içindeki `t`, çağıranın `t` değişkenini **yakaladı** ve takas hiçbir şey yapmadı; derleyici hiçbir uyarı vermedi. Hijyenik sürüm her açılımda `takas_gecici_0`, `takas_gecici_1` gibi taze adlar kullanıyor. `BIRLESTIR` makrosundaki çift katman, `__COUNTER__`'ın önce açılması için gerekli: `##` işleci argümanlarını açmadan yapıştırıyor (Ders 18.21).

## 5. Hijyenik makrolar

Bir makro sistemi, makronun içinde tanımlanan adların çağıranın adlarını yakalamamasını ve çağıranın adlarının makronun içindeki adları değiştirmemesini **kendiliğinden** garanti ediyorsa **hijyenik** deniyor (Kohlbecker, Friedman, Felleisen ve Duba, 1986). Scheme'in `syntax-rules`'ı ve Racket'in makroları hijyenik (Rust'ın `macro_rules!` makroları yerel değişkenler için öyle): makronun içindeki `t`, açıldığı yerdeki `t`'den otomatik olarak ayrılıyor (arka planda her adı tanımlandığı bağlamla etiketleyerek; Ders 17.2'deki α-dönüşümünün sistematik hali). C'nin ön işlemcisi metin düzeyinde çalıştığı için hijyenik olamaz; hijyen programcının (gensym, uzun önekler) sorumluluğu.

Bir kod üreticisi için ders şu: üretici, hedef dilin bir **hijyenik makro sistemi** gibi davranmalı. DSL kullanıcısı hangi adı seçerse seçsin üretilen kod derlenmeli ve DSL'deki anlamı korumalı. Bunun için:

1. Üreticinin iç adları ile kullanıcı adları **yapı gereği** ayrık olmalı (önekler).
2. Önekleyemediğin adları **doğrula** ve DSL aşamasında reddet.
3. Geçici adları **gensym** ile üret.
4. Hepsini **sına**: Ders 18.19'daki testlerde rastgele üretilen adlar arasına C anahtar kelimeleri de katılabilir.

---

## Alıştırmalar

**1** – `prot`'ta bir makine `Paket` adını alamıyor. Neden? İki mesaj dosyası aynı programda kullanılırsa `Paket` adı nasıl bir sorun çıkarır?

**2** – Bir mesaj alanının adı `sizeof` olsa ne olurdu? Doğrulama bunu yakalıyor mu?

**3** – `TAKAS(s, t)` yerine `TAKAS(dizi[i++], x)` yazılırsa hijyenik sürüm de yanlış davranır. Neden? Bu hangi derste gördüğümüz soruna benziyor?

**4** – İki farklı DSL dosyasından üretilen iki C dosyası aynı programa bağlanırsa hangi adlar hâlâ çakışabilir?

<details>
<summary>Cevaplar</summary>

**1** – Üretici her mesaj dosyası için `Paket` adlı bir birleşim tipi ve `paket_coz` fonksiyonu üretiyor; bir makine aynı adı alsaydı `typedef` çakışırdı. İki mesaj dosyası aynı programda kullanılırsa iki `Paket` tanımı ve iki `paket_coz` olur; çözüm bu adları da dosyaya özgü bir önekle üretmek (ör. dosya adından) ya da kullanıcının bir `onek` bildirimi yazabilmesi.

**2** – `uint8_t sizeof;` bir sözdizimi hatası olurdu. `sizeof` anahtar kelime listesinde; doğrulama alan adlarını da denetlediği için `'sizeof' uretilen C kodunda ayrilmis bir ad; alan adi olamaz` hatası verir.

**3** – Argüman ifadesi makronun içinde iki kez geçiyor (`(a)` hem okunuyor hem yazılıyor); `i++` iki kez çalışır. Bu Ders 17.4'teki makroların **ad ile çağrı** sorunu: argüman bir değer değil, bir metin. Hijyen ad yakalamayı çözer, değerlendirme sayısını çözmez; çözüm argümanın adresini bir kez alıp onu kullanmak (`__typeof__(a) *pa = &(a)`).

**4** – Önekli adlar makine adını içerdiği için iki farklı makinede çakışmaz; ama `prot_topla` gibi `static inline` yardımcılar her başlıkta yeniden tanımlanır (iki başlık aynı dosyada dahil edilirse "redefinition" hatası) ve `Paket`, `paket_coz` gibi dosya düzeyindeki adlar çakışır. Çözüm, ortak yardımcıları ayrı bir başlığa koyup bir `#ifndef` koruması altında tanımlamak ve dosya düzeyindeki adları öneklemek.

</details>

---

## Kaynaklar

- Eugene Kohlbecker, Daniel P. Friedman, Matthias Felleisen ve Bruce Duba, "Hygienic Macro Expansion", *LFP* 1986.
- William D. Clinger ve Jonathan Rees, "Macros That Work", *POPL* 1991.
- Matthew Flatt, "Binding as Sets of Scopes", *POPL* 2016 (Racket'in hijyen modeli).
- Guy L. Steele Jr., *Common Lisp the Language*, 2. baskı, 1990, §10.3 (`gensym`).
- GCC belgeleri, "Common Predefined Macros" (`__COUNTER__`).

**Sıradaki ders:** Üretilen kodda hata ayıklama. `#line` yönergeleriyle derleyici mesajlarını ve hata ayıklayıcıyı DSL dosyasına yönlendirmek; LLDB'de bir DSL satırında durmak ve değişkenlere bakmak.
