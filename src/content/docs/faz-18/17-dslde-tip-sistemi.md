---
title: "18.17 DSL'de tip sistemi"
description: "Bir DSL'in tiplerini alanın kavramlarından kurmak: fiziksel boyutlar ve birimler; bir birimin tipi olarak üs vektörü ve ölçek; toplamanın aynı boyutu, çarpmanın üslerin toplamını, karekökün çift üsleri istemesi; vücut kitle indeksinin birim güvenli bir DSL'i; ölçekli birimler (cm, lb, inç) ve üreticinin eklediği dönüşümler; aynı kişinin iki birim sistemiyle aynı sonucu vermesi; Mars Climate Orbiter'ın lbf·s ile N·s karışıklığı; tiplerin çalışma zamanında hiçbir iz bırakmaması."
---

Faz 17'de tiplerin programları çalıştırmadan dışladığı hata sınıflarını gördük (Ders 17.11, 17.20): `3 + true` gibi işlemler. C'nin tipleri ise bir **makine** sorusuna cevap veriyor: bu değer kaç bayt, tam sayı mı kayan nokta mı. Alanın sorularına cevap vermiyor: bu `double` bir uzunluk mu, bir kütle mi, bir süre mi? `kilo / boy` ile `kilo / (boy * boy)` C için aynı tipte iki ifade; biri vücut kitle indeksi, öteki anlamsız. Bir DSL'in tip sistemi bu boşluğu doldurabilir: tipler **alanın** kavramlarından kurulur ve alanın kurallarını denetler. Bu dersin örneği, fizikte yüz yılı aşkın süredir elle yapılan bir denetim: **boyut analizi**.

---

## 1. Birimin tipi

Her fiziksel nicelik temel birimlerin bir çarpımı: hız m·s⁻¹, kuvvet kg·m·s⁻², enerji kg·m²·s⁻². Bir birimin **tipi** bu üslerin vektörü:

| Birim | kg | m | s | Ölçek |
| --- | --- | --- | --- | --- |
| m | 0 | 1 | 0 | 1 |
| cm | 0 | 1 | 0 | 0,01 |
| N = kg·m/s² | 1 | 1 | −2 | 1 |
| lbf | 1 | 1 | −2 | 4,448... |
| kg/m² | 1 | −2 | 0 | 1 |

İki birim aynı **boyuttaysa** (üs vektörleri eşitse) aralarında bir ölçek farkı var ve biri ötekine çevrilebilir (cm ile m, lbf ile N); boyutları farklıysa (m ile kg) hiçbir dönüşüm yok. Bu, Faz 6'daki gruplar ve vektör uzaylarıyla da yazılabilir: boyutlar, çarpma altında bir **değişmeli grup** (üs vektörlerinin toplamı); ölçek ise ayrı bir bileşen.

Tip kuralları:

$$
\frac{a : D \quad b : D}{a \pm b : D}
\qquad
\frac{a : D_1 \quad b : D_2}{a \cdot b : D_1 + D_2}
\qquad
\frac{a : D_1 \quad b : D_2}{a / b : D_1 - D_2}
\qquad
\frac{a : D \quad n \in \mathbb{Z}}{a^n : n D}
\qquad
\frac{a : D \quad D \text{'nin bütün bileşenleri çift}}{\sqrt{a} : D/2}
$$

Toplama ve çıkarma aynı boyutu istiyor; çarpma ve bölme boyutları topluyor ve çıkarıyor; karekök ancak üsler çiftse tanımlı (√(m²) = m, ama √m bir birim değil). Sayı sabitleri boyutsuz.

```c
/* ---- birim cebri ---- */
static Birim carp(Birim a, Birim b, int isaret) {
    for (int i = 0; i < B; i++) a.us[i] += isaret * b.us[i];
    a.olcek = isaret > 0 ? a.olcek * b.olcek : a.olcek / b.olcek;
    return a;
}
static Birim usle(Birim a, int k) {
    for (int i = 0; i < B; i++) a.us[i] *= k;
    a.olcek = pow(a.olcek, k);
    return a;
}
static int ayni_boyut(Birim a, Birim b) { return !memcmp(a.us, b.us, sizeof a.us); }
static Birim boyutsuz(void) { Birim b = {{0}, 1}; return b; }
static char *birim_metni(Birim a) {
    static char t[4][128]; static int k;
    char *s = t[k++ & 3]; s[0] = 0;
    int pay = 0;
    for (int i = 0; i < nt; i++) if (a.us[i] > 0) {
        char x[32]; snprintf(x, sizeof x, "%s%s", pay ? "*" : "", temel[i]); strcat(s, x);
        if (a.us[i] > 1) { snprintf(x, sizeof x, "^%d", a.us[i]); strcat(s, x); }
        pay = 1;
    }
    if (!pay) strcat(s, "1");
    for (int i = 0; i < nt; i++) if (a.us[i] < 0) {
        char x[32]; snprintf(x, sizeof x, "/%s", temel[i]); strcat(s, x);
        if (a.us[i] < -1) { snprintf(x, sizeof x, "^%d", -a.us[i]); strcat(s, x); }
    }
    if (!pay && !strcmp(s, "1")) strcpy(s, "boyutsuz");
    return s;
}
```

## 2. Dil

```text
# vki.br: vucut kitle indeksi, birim denetimli
temel kg, m, s;
birim cm = 0.01 * m;
birim g = 0.001 * kg;
birim lb = 0.45359237 * kg;         # libre (avoirdupois)
birim inc = 2.54 * cm;              # inch

formul vki_metrik {
    girdi kilo : kg;
    girdi boy : cm;
    cikti vki : kg / m^2 = kilo / (boy * boy);
}
formul vki_abd {
    girdi kilo : lb;
    girdi boy : inc;
    cikti vki : kg / m^2 = kilo / boy^2;
}
```

`temel` boyutları, `birim` türetilmiş ve ölçekli birimleri tanımlıyor; bir `formul`'ün girdileri kendi birimleriyle veriliyor, `ara` değerlerin birimi çıkarılıyor (Ders 17.12'deki tip çıkarımının çok küçük bir hali), `cikti`'nın bildirilen birimi ifadenin çıkarılan birimiyle denetleniyor. Denetleyici ifadeleri ayrıştırırken her alt ifadenin birimini de hesaplıyor:

```c
/* ---- degerler: her degiskenin bir birimi var; ifadeler C metnine ve birime cevrilir ---- */
typedef struct { char *ad; Birim b; } Degisken;
static Degisken deg[64]; static int ndeg;
typedef struct { char *c; Birim b; } Deger;
static Deger d_ifade(void);
static Deger d_atom(void) {
    bosluk();
    Deger r;
    if (isaret('(')) { r = d_ifade(); bekle(')'); asprintf(&r.c, "(%s)", r.c); return r; }
    if (isdigit((unsigned char)*p) || *p == '.') {
        const char *b = p; strtod(p, (char **)&p);
        r.c = strndup(b, p - b); r.b = boyutsuz();
        return r;
    }
    if (kelime("kok")) {                                 /* karekok: usler cift olmali */
        bekle('('); Deger x = d_ifade(); bekle(')');
        for (int i = 0; i < B; i++) if (x.b.us[i] % 2) { char m[160]; snprintf(m, sizeof m, "kok(%s): usler cift degil", birim_metni(x.b)); hata(m); }
        r.b = x.b;
        for (int i = 0; i < B; i++) r.b.us[i] /= 2;
        r.b.olcek = 1;
        asprintf(&r.c, "sqrt(%s)", x.c);
        return r;
    }
    char *a = ad_oku();
    for (int i = 0; i < ndeg; i++) if (!strcmp(deg[i].ad, a)) { r.c = a; r.b = deg[i].b; return r; }
    char m[96]; snprintf(m, sizeof m, "'%s' tanimli degil", a); hata(m);
    return r;
}
static Deger d_us(void) {
    Deger x = d_atom();
    if (isaret('^')) {
        bosluk(); int k = (int)strtol(p, (char **)&p, 10);
        Birim yeni = usle(x.b, k); yeni.olcek = 1;
        char *c; asprintf(&c, "pow(%s, %d)", x.c, k);
        x.c = c; x.b = yeni;
    }
    return x;
}
static Deger d_carpim(void) {
    Deger x = d_us();
    for (;;) {
        int op = isaret('*') ? '*' : isaret('/') ? '/' : 0;
        if (!op) return x;
        Deger y = d_us();
        char *c; asprintf(&c, "%s %c %s", x.c, op, y.c);
        x.c = c; x.b = carp(x.b, y.b, op == '*' ? 1 : -1); x.b.olcek = 1;
    }
}
static Deger d_ifade(void) {
    Deger x = d_carpim();
    for (;;) {
        bosluk();
        int op = *p == '+' || *p == '-' ? *p++ : 0;
        if (!op) return x;
        int s = satir;
        Deger y = d_carpim();
        if (!ayni_boyut(x.b, y.b)) {                     /* tip hatasi: farkli boyutlar toplanamaz */
            fprintf(stderr, "%s:%d: hata: '%c' iki yaninin birimleri farkli: %s ile %s\n", dosya, s, op, birim_metni(x.b), birim_metni(y.b));
            fprintf(stderr, "      sol: %s\n      sag: %s\n", x.c, y.c);
            hatalar++;
        }
        char *c; asprintf(&c, "%s %c %s", x.c, op, y.c);
        x.c = c;
    }
}
```

## 3. Hatalar

```text
temel kg, m, s;
birim cm = 0.01 * m;
formul hatali {
    girdi kilo : kg;
    girdi boy : cm;
    girdi sure : s;
    ara a = kilo + boy;
    ara h = boy / sure;
    cikti vki : kg / m^2 = kilo / boy;
}
```

```text
$ birim hatali.br
hatali.br:7: hata: '+' iki yaninin birimleri farkli: kg ile m
      sol: kilo
      sag: boy
hatali.br:9: hata: 'vki' kg/m^2 olarak bildirildi ama ifadenin birimi kg/m
2 birim hatasi
```

İki hata da C'de sessizce derlenip yanlış sonuç verirdi: kilogramla santimetreyi toplamak ve vücut kitle indeksinde boyun karesini almayı unutmak. `h = boy / sure` ise sorunsuz: birimi m/s olarak çıkarıldı (bir hız) ve hiçbir çıktıda kullanılmadığı için bir sorun değil.

Karekök kuralı:

```text
temel kg, m, s;
birim J = kg * m^2 / s^2;
formul hatali_kok {
    girdi E : J;
    cikti x : m = kok(E);
}
```

```text
$ birim kok_hata.br
kok_hata.br:5: hata: kok(kg*m^2/s^2): usler cift degil
```

Enerjinin karekökü bir uzunluk değil (√(kg·m²/s²) tanımsız); ama 2E/m'nin karekökü bir hız:

```text
# enerji.br: kinetik enerjiden hiz; kok() uslerin cift olmasini ister
temel kg, m, s;
birim J = kg * m^2 / s^2;
birim km = 1000 * m;
birim saat = 3600 * s;
formul hiz {
    girdi E : J;
    girdi kutle : kg;
    cikti v : km / saat = kok(2 * E / kutle);
}
```

```text
$ birim enerji.br
#include <math.h>
/* hiz: enerji.br dosyasindaki formulden birim ile uretildi. Icerde her deger SI tabaninda. */
void hiz(double E_g, double kutle_g, double *v_c) {
    const double E = E_g;   /* kg*m^2/s^2 */
    const double kutle = kutle_g;   /* kg */
    const double v = sqrt(2 * E / kutle);   /* m/s */
    *v_c = v / 0.277777777777778;   /* m/s -> km / saat */
}
```

## 4. Dönüşümler

Ölçekli birimlerin asıl değeri, dönüşümlerin **üretici tarafından** eklenmesi. `vki.br`'nin üretilen kodu:

```text
$ birim vki.br
#include <math.h>
/* vki_metrik: vki.br dosyasindaki formulden birim ile uretildi. Icerde her deger SI tabaninda. */
void vki_metrik(double kilo_g, double boy_g, double *vki_c) {
    const double kilo = kilo_g;   /* kg */
    const double boy = boy_g * 0.01;   /* cm -> m */
    const double vki = kilo / (boy * boy);   /* kg/m^2 */
    *vki_c = vki;
}
/* vki_abd: vki.br dosyasindaki formulden birim ile uretildi. Icerde her deger SI tabaninda. */
void vki_abd(double kilo_g, double boy_g, double *vki_c) {
    const double kilo = kilo_g * 0.45359237;   /* lb -> kg */
    const double boy = boy_g * 0.0254;   /* inc -> m */
    const double vki = kilo / pow(boy, 2);   /* kg/m^2 */
    *vki_c = vki;
}
```

Kural basit: üretilen kod içeride her değeri SI tabanında (kg, m, s) taşıyor; girdiler kendi birimlerinin ölçeğiyle çarpılıp tabana çevriliyor, çıktılar bildirilen birimin ölçeğine bölünüyor. Ölçeği 1 olan birimlerde hiçbir çarpma üretilmiyor. Aynı kişi, iki birim sistemiyle:

```c
/* vki_test.c: uretilen birim donusumlu fonksiyonlari ayni kisiyle iki birim sisteminde cagirir (Ders 18.17) */
#include <stdio.h>
void vki_metrik(double kilo_g, double boy_g, double *vki_c);
void vki_abd(double kilo_g, double boy_g, double *vki_c);
void itki(double kuvvet_g, double sure_g, double *impuls_c);
int main(void) {
    double a, b, c;
    vki_metrik(70.0, 175.0, &a);                       /* 70 kg, 175 cm */
    vki_abd(70.0 / 0.45359237, 175.0 / 2.54, &b);      /* ayni kisi libre ve inc ile */
    printf("vki_metrik(70 kg, 175 cm)    = %.4f kg/m^2\n", a);
    printf("vki_abd(154.32 lb, 68.90 inc) = %.4f kg/m^2\n", b);
    itki(1.0, 1.0, &c);
    printf("itki(1 lbf, 1 s) = %.6f N*s\n", c);
    return 0;
}
```

```text
$ ./vki_test
vki_metrik(70 kg, 175 cm)    = 22.8571 kg/m^2
vki_abd(154.32 lb, 68.90 inc) = 22.8571 kg/m^2
itki(1 lbf, 1 s) = 4.448222 N*s
```

İki çağrı aynı sonucu veriyor; kullanıcı libre ve inçle çalışırken bir dönüşüm unutamıyor, çünkü dönüşüm yazmıyor.

## 5. Mars Climate Orbiter

23 Eylül 1999'da NASA'nın Mars Climate Orbiter uydusu, Mars'ın yörüngesine girmeye çalışırken atmosfere fazla yaklaşıp kayboldu. Kaza raporuna göre yer yazılımının bir modülü (Lockheed Martin) itici ateşlemelerinin itkisini (impulse) **pound-force × saniye** biriminde üretiyordu; bu değerleri kullanan yörünge yazılımı (JPL) ise arayüz belirtimine uygun olarak **newton × saniye** bekliyordu. Aradaki 4,45'lik çarpan aylar boyunca yörünge hesabına sızdı. Değerler sayılar olarak aktı; hiçbir tip sistemi birimleri taşımıyordu.

```text
# itki.br: Mars Climate Orbiter'in birim hatasi. Yer yazilimi itkiyi lbf*s ile uretti,
# yorunge yazilimi N*s bekliyordu (NASA kaza raporu, 1999).
temel kg, m, s;
birim N = kg * m / s^2;
birim lbf = 4.4482216152605 * N;
formul itki {
    girdi kuvvet : lbf;
    girdi sure : s;
    cikti impuls : N * s = kuvvet * sure;
}
```

```text
$ birim itki.br
#include <math.h>
/* itki: itki.br dosyasindaki formulden birim ile uretildi. Icerde her deger SI tabaninda. */
void itki(double kuvvet_g, double sure_g, double *impuls_c) {
    const double kuvvet = kuvvet_g * 4.4482216152605;   /* lbf -> kg*m/s^2 */
    const double sure = sure_g;   /* s */
    const double impuls = kuvvet * sure;   /* kg*m/s */
    *impuls_c = impuls;
}
```

Birim bir **tip** olduğunda, "lbf·s ver, N·s bekle" hatası bir derleme hatasına ya da (burada olduğu gibi) otomatik bir dönüşüme dönüşüyor.

## 6. Çalışma zamanı maliyeti: sıfır

Üretilen C kodunda birim yok: yalnızca `double`'lar ve gerektiğinde bir çarpma. Tipler **derleme zamanında** denetlendi ve silindi (Ders 17.13'teki tip silme). Bu, bir DSL tip sisteminin en güçlü yanı: konak dilin hiçbir özelliğine ihtiyaç duymadan ve hiçbir çalışma zamanı maliyeti olmadan, alana özgü bir hata sınıfını yok ediyor.

Aynı denetimi bir iç DSL olarak yapmak da mümkün. F# birimleri dilin içine almış (`float<kg/m^2>`); C++'ta Boost.Units ve mp-units kütüphaneleri şablon parametreleriyle boyutları tipte taşıyor (Ders 18.20'deki yöntemlerle); C'de ise ancak her birim için ayrı bir `struct` sarmalayıcıyla ve bütün aritmetiği elle yazarak yapılabiliyor. Dış DSL'in avantajı, hata mesajlarının ve kuralların (karekök, ölçek dönüşümleri) tamamen alanın dilinde olması.

---

## Alıştırmalar

**1** – `birim` diline sıcaklık eklemek istiyoruz: `birim C = K - 273.15;` (Celsius, Kelvin'den bir **kaydırma**). Ölçek modeli neden yetmiyor? Bir sıcaklık **farkı** ile bir sıcaklık arasındaki ayrım tiplerde nasıl ifade edilir?

**2** – Açılar boyutsuz (radyan = m/m). `sin(x)` fonksiyonu eklersek argümanının boyutsuz olması mı gerekir? Derece ile radyan nasıl ayırt edilir?

**3** – `kok` kuralının çift üs koşulunu kaldırıp üsleri rasyonel sayılar yapsaydık ne kazanılır, ne kaybedilir?

**4** – Üretilen kodun bir girdiyi tabana çevirip çıktıyı geri çevirmesi, ölçeği aynı bir girdi ve çıktı için (cm girip cm almak) iki gereksiz işlem. Üretici bunu nasıl önler? Kayan noktada sonuç değişir mi?

<details>
<summary>Cevaplar</summary>

**1** – Celsius ile Kelvin arasında bir çarpan değil bir **öteleme** var (afin bir dönüşüm). İki sıcaklığı toplamak anlamsız (20 °C + 20 °C ≠ 40 °C'nin fiziksel anlamı), ama bir sıcaklığa bir sıcaklık farkı eklemek anlamlı. Tiplerde "nokta" (mutlak sıcaklık) ve "vektör" (fark) ayrı türler olmalı: nokta − nokta = vektör, nokta + vektör = nokta, nokta + nokta bir hata. Dönüşümde öteleme yalnızca noktalara uygulanır.

**2** – Evet, `sin`'in argümanı boyutsuz olmalı. Radyan boyut analizinde boyutsuz olduğu için derece ile radyan **boyutla** ayrılamaz; ayrı bir "açı" temel boyutu (rad) ve `derece = π/180 · rad` ölçekli birimi tanımlamak, `sin`'in argümanının açı boyutunda olmasını istemek ve üretilen kodda dereceyi radyana çevirmek gerekir.

**3** – `kok(m)` = m^(1/2) gibi birimler yazılabilir; bazı fizik formüllerinde (gürültü yoğunluğu, V/√Hz) gerçekten kullanılıyor. Kayıp: hatalı formüllerin bir kısmı artık hata vermez; "üs çift değil" hatası bazen gerçek bir yanlışlığı yakalıyordu.

**4** – Değer kullanılmadan önce bütün ifadenin birimi biliniyor; girdinin ölçeği ile çıktının ölçeği sabit, ve formül bir çarpım/bölüm zinciriyse aradaki dönüşümler tek bir sabit çarpana katlanabilir (Ders 18.18'deki sabit katlama). Kayan noktada sonuç değişebilir: 0,01 ile çarpıp 0,01'e bölmek her zaman özgün değeri vermez (0,01 ikilik tabanda tam temsil edilemiyor, Faz 3). Katlama bu yuvarlamaları azaltır.

</details>

---

## Kaynaklar

- NASA, *Mars Climate Orbiter Mishap Investigation Board Phase I Report*, 10 Kasım 1999.
- Andrew Kennedy, "Dimension Types", *ESOP* 1994; ve "Types for Units-of-Measure: Theory and Practice", *CEFP* 2009 (F#'ın birimleri).
- Michael Karr ve David B. Loveman III, "Incorporation of Units into Programming Languages", *Communications of the ACM* 21(5), 1978.
- Mateusz Pusz, mp-units kütüphanesi belgeleri (C++).
- Percy W. Bridgman, *Dimensional Analysis*, Yale University Press, 1922.

**Sıradaki ders:** DSL'de optimizasyon. Faz 16'nın tekniklerini (sabit katlama, cebirsel sadeleştirme, ortak alt ifade, ölü kod) bir DSL'in ara temsiline uygulamak; hangilerinin C derleyicisinin yapamadığı şeyleri yaptığı ve hangilerinin gereksiz olduğu.
