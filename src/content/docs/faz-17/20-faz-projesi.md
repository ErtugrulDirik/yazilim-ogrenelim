---
title: "17.20 Faz projesi"
description: "Kucuk dili için tek bir araçta üç aşama: tip denetleyici, küçük adım işlemsel semantiğe dayanan yorumlayıcı ve Hoare/wp tabanlı doğrulama koşulu üreteci (Z3 ile); aşamaların her birinin neyi garanti ettiği; çarpma, karekök, üçün en büyüğü ve ikili arama programlarında araç; eksik bir döngü değişmezinin karşı örnekle bulunması; altın çıktılı testler, kanıtlanan programların tarama ile çapraz denetimi, küçük ve büyük adımın denkliği; aracın tam kaynağı."
---

Bu faz bir dilin anlamını tanımlamanın yollarını ve bu tanımlar üzerine kurulan araçları anlattı. Proje, Kucuk dili için yazdığımız parçaları tek bir boru hattında birleştiriyor:

1. **Tip denetleyici:** programı çalıştırmadan önce, tip hatalarını (Ders 17.11'deki anlamda takılmaya yol açan hataları) dışlıyor.
2. **Doğrulama koşulu üreteci:** `requires`/`invariant`/`ensures` sözleşmelerinden wp ile mantık formülleri üretip Z3'e ispatlatıyor (Ders 17.9–17.10).
3. **Yorumlayıcı:** küçük adım işlemsel semantiğin birebir çevirisi (Ders 17.6); verilen bir girdide programı çalıştırıp son durumu ve son koşulun o çalıştırmada sağlanıp sağlanmadığını yazıyor.

Araç bunların yanında büyük adım yorumlayıcısını, türetme ağaçlarını, gösterimsel anlamı (Ders 17.8) ve aralık analizini (Ders 17.19) de içeriyor; hepsi aynı ayrıştırıcı ve aynı soyut sözdizimi üzerinde. Tam kaynak bu dersin sonunda.

---

## 1. Yapı

| Dosya | Satır | İçerik | Ders |
| --- | --- | --- | --- |
| `kucuk.h` | 87 | soyut sözdizim, durum, arayüzler | 17.1 |
| `sozdizim.c` | 300 | sözcük çözümleyici, öncelik tırmanmalı ayrıştırıcı, yazıcılar | 17.1 |
| `tip.c` | 87 | tip denetleyici | 17.20 |
| `adim.c` | 132 | küçük adım semantiği | 17.6 |
| `buyuk.c` | 228 | büyük adım, türetme ağacı, sözleşme denetimi, tarama | 17.7, 17.9 |
| `gosterim.c` | 126 | gösterimsel semantik, Kleene yinelemesi | 17.8 |
| `wp.c` | 224 | wp, VC üreteci, SMT-LIB, Z3 | 17.10 |
| `aralik.c` | 305 | aralık alanında soyut yorumlama | 17.19 |
| `main.c` | 131 | sürücü | |

Toplam 1620 satır C. Bütün parçalar Ders 17.1'deki tek bir ağaç yapısını (`Ifade`, `Komut`) paylaşıyor; her anlam tanımı bu ağaç üzerinde bir özyineleme, yani Ders 17.18'in diliyle bir katlama.

## 2. Tip denetleyici

Kucuk'un iki tipi var: `int` ve `bool`. Her değişken bildiriliyor; kurallar Ders 17.11'deki STLC kurallarının bağlam yerine bildirim tablosu kullanan hali:

$$
\frac{}{\Gamma \vdash n : \texttt{int}}
\qquad
\frac{\Gamma \vdash e_1 : \texttt{int} \quad \Gamma \vdash e_2 : \texttt{int}}{\Gamma \vdash e_1 + e_2 : \texttt{int}}
\qquad
\frac{\Gamma \vdash e_1 : T \quad \Gamma \vdash e_2 : T}{\Gamma \vdash e_1 == e_2 : \texttt{bool}}
\qquad
\frac{\Gamma(x) = T \quad \Gamma \vdash e : T}{\Gamma \vdash x = e\ \text{iyi biçimli}}
$$

Koşullar, değişmezler, `assert`, `requires` ve `ensures` `bool` olmalı.

```c
/* tip.c: Kucuk dilinin tip denetleyicisi (Ders 17.20). Kurallar:
     G |- n : int     G |- true : bool     G(x) = t  =>  G |- x : t
     e1, e2 : int  =>  e1 + e2 : int (- * / % de)        e1, e2 : int  =>  e1 < e2 : bool (<= > >= de)
     e1, e2 : t    =>  e1 == e2 : bool (!= de)           e1, e2 : bool =>  e1 && e2 : bool (|| ==> de)
   Komutlar "iyi bicimli"dir: atamada iki taraf ayni tipte, kosullar, degismezler, assert, requires, ensures bool. */
#include "kucuk.h"

static int hatalar;
static const char *tip_adi(Tip t) { return t == T_INT ? "int" : t == T_BOOL ? "bool" : "?"; }
static void hata(int satir, const char *m, const Ifade *e, Tip bulunan) {
    printf("satir %d: %s", satir, m);
    if (e) { printf(": "); ifade_yaz(stdout, e); printf(" : %s", tip_adi(bulunan)); }
    printf("\n");
    hatalar++;
}

/* ---- ifade tipi: hata varsa T_YOK (hata yalniz bir kez bildirilir) ---- */
static Tip tip(const Ifade *e) {
    switch (e->tur) {
    case I_SAYI: return T_INT;
    case I_MANTIK: return T_BOOL;
    case I_DEG:
        if (!P.tip[e->d]) { printf("satir %d: '%s' bildirilmemis\n", e->satir, P.ad[e->d]); hatalar++; return T_YOK; }
        return P.tip[e->d];
    case I_TEKLI: {
        Tip a = tip(e->sol), beklenen = e->op == '!' ? T_BOOL : T_INT;
        if (!a) return T_YOK;
        if (a != beklenen) { hata(e->satir, e->op == '!' ? "'!' bool ister" : "tekli '-' int ister", e->sol, a); return T_YOK; }
        return a;
    }
    case I_IKILI: break;
    }
    Tip a = tip(e->sol), b = tip(e->sag);
    if (!a || !b) return T_YOK;
    switch (e->op) {
    case '+': case '-': case '*': case '/': case '%':
        if (a != T_INT) { hata(e->satir, "aritmetik int ister", e->sol, a); return T_YOK; }
        if (b != T_INT) { hata(e->satir, "aritmetik int ister", e->sag, b); return T_YOK; }
        return T_INT;
    case '<': case '>': case OP_KE: case OP_BE:
        if (a != T_INT) { hata(e->satir, "karsilastirma int ister", e->sol, a); return T_YOK; }
        if (b != T_INT) { hata(e->satir, "karsilastirma int ister", e->sag, b); return T_YOK; }
        return T_BOOL;
    case OP_ESIT: case OP_FARK:
        if (a != b) { hata(e->satir, "esitligin iki yani ayni tipte olmali", e, a); return T_YOK; }
        return T_BOOL;
    default:                                              /* && || ==> */
        if (a != T_BOOL) { hata(e->satir, "mantik islemi bool ister", e->sol, a); return T_YOK; }
        if (b != T_BOOL) { hata(e->satir, "mantik islemi bool ister", e->sag, b); return T_YOK; }
        return T_BOOL;
    }
}
static void kosul(const Ifade *e, int satir, const char *ne) {
    Tip t = tip(e);
    if (t && t != T_BOOL) { char m[64]; snprintf(m, sizeof m, "%s bool olmali", ne); hata(satir, m, e, t); }
}

static void komut_denetle(const Komut *k) {
    switch (k->tur) {
    case K_ATLA: break;
    case K_ATAMA: {
        Tip t = tip(k->e);
        if (!P.tip[k->d]) { printf("satir %d: '%s' bildirilmemis\n", k->satir, P.ad[k->d]); hatalar++; }
        else if (t && t != P.tip[k->d]) {
            char m[96]; snprintf(m, sizeof m, "'%s' %s, atanan deger", P.ad[k->d], tip_adi(P.tip[k->d]));
            hata(k->satir, m, k->e, t);
        }
        break;
    }
    case K_SIRA: komut_denetle(k->k1); komut_denetle(k->k2); break;
    case K_EGER: kosul(k->e, k->satir, "if kosulu"); komut_denetle(k->k1); komut_denetle(k->k2); break;
    case K_IKEN:
        kosul(k->e, k->satir, "while kosulu");
        if (k->degismez) kosul(k->degismez, k->satir, "degismez");
        komut_denetle(k->k1);
        break;
    case K_DOGRULA: kosul(k->e, k->satir, "assert"); break;
    }
}

int tip_denetle(void) {
    hatalar = 0;
    if (P.on) kosul(P.on, P.on->satir, "requires");
    komut_denetle(P.govde);
    if (P.son) kosul(P.son, P.son->satir, "ensures");
    return hatalar;
}
```

Bir alt ifadede hata varsa `T_YOK` dönüyor ve üst ifadeler bunu sessizce geçiriyor: tek bir hata için bir hata zinciri basılmıyor. Ders 17.6'daki takılan programın tip denetiminden geçmediği:

```c
int x;
bool b;
x = 3;
b = x + 1;
if (x) {
    x = b && true;
}
```

```text
$ ./kucuk -tip ornek/tiphata.k
satir 4: 'b' bool, atanan deger: x + 1 : int
satir 5: if kosulu bool olmali: x : int
satir 6: 'x' int, atanan deger: b && true : bool
3 tip hatasi
```

**Ne garanti ediyor?** Tip denetiminden geçen ve bütün değişkenleri başlangıçta değer almış bir Kucuk programı, küçük adım semantiğinde yalnızca üç nedenle takılabilir: sıfıra bölme, taşma ya da yanlış bir `assert`. "İşlecin tipi uymuyor" ve "koşul mantık değil" takılmaları imkânsız. İspat Ders 17.11'dekinin aynısı: ilerleme (kanonik biçimler: `int` tipli bir değer sayı, `bool` tipli `true`/`false`) ve korunma (bir adım bir ifadenin tipini değiştirmiyor; atama durumda bir değişkene yalnızca bildirilen tipte değer yazıyor). Kalan üç takılmanın ilki Ders 17.10'daki tanımlılık koşullarıyla dışlanıyor; taşma VC'lerde modellenmiyor (sınırsız tam sayılar varsayılıyor), `assert`'ler de birer VC.

## 3. Boru hattı

`-hepsi` üç aşamayı sırayla çalıştırıyor; tip hatası varsa sonrakilere geçmiyor (tipsiz bir programın VC'si anlamsız: `x + true`'nun SMT karşılığı yok):

```c
/* main.c: kucuk aracinin surucusu.
   kucuk [secenekler] dosya.k
     -yaz            soyut sozdizim agacindan programi yeniden yaz     -agac   ifade agaclari
     -tip            tip denetimi
     -adim [-iz]     kucuk adim semantigiyle calistir                  -buyuk [-turetim]  buyuk adim
     -denetle        calisirken requires/invariant/ensures denetle     -g x=1,y=2  baslangic durumu
     -tara=A..B      girdileri A..B araliginda tara (Hoare uclusunu sinama)
     -gosterim=A..B  gosterimsel anlam: sonlu durum uzayinda Kleene yinelemesi
     -vc  -smt  -z3  dogrulama kosullari, SMT-LIB ciktisi, Z3 ile kanit
     -aralik [-genisletme=yok] [-daraltma=N]   aralik alaninda soyut yorumlama
     -hepsi [-g ...] tip denetimi, Z3 ile dogrulama ve kucuk adim calistirma, sirayla (Ders 17.20)
     -sinir=N        adim siniri */
#include <stdlib.h>
#include <string.h>
#include "kucuk.h"

static char *dosya_oku(const char *ad) {
    FILE *f = fopen(ad, "rb");
    if (!f) { perror(ad); exit(1); }
    fseek(f, 0, SEEK_END); long n = ftell(f); rewind(f);
    char *s = malloc(n + 1);
    s[fread(s, 1, n, f)] = 0;
    fclose(f);
    return s;
}

static void komut_agaci(const Komut *k, int d) {
    for (int i = 0; i < d; i++) printf(i == d - 1 ? "+-- " : "|   ");
    switch (k->tur) {
    case K_ATLA: printf("Atla\n"); break;
    case K_ATAMA: printf("Atama %s\n", P.ad[k->d]); agac_yaz(k->e, d + 1); break;
    case K_SIRA: printf("Sira\n"); komut_agaci(k->k1, d + 1); komut_agaci(k->k2, d + 1); break;
    case K_EGER: printf("Eger\n"); agac_yaz(k->e, d + 1); komut_agaci(k->k1, d + 1); komut_agaci(k->k2, d + 1); break;
    case K_IKEN: printf("Iken\n"); agac_yaz(k->e, d + 1); komut_agaci(k->k1, d + 1); break;
    case K_DOGRULA: printf("Dogrula\n"); agac_yaz(k->e, d + 1); break;
    }
}

static void durum_kur(Durum *s, const char *g) {           /* "x=3,y=-1,b=true" */
    memset(s, 0, sizeof *s);
    while (g && *g) {
        char ad[64]; int n = 0;
        while (*g && *g != '=' && n < 63) ad[n++] = *g++;
        ad[n] = 0;
        if (*g++ != '=') { fprintf(stderr, "-g: '=' bekleniyordu\n"); exit(1); }
        int d = -1;
        for (int i = 0; i < P.n; i++) if (!strcmp(P.ad[i], ad)) d = i;
        if (d < 0) { fprintf(stderr, "-g: '%s' programda yok\n", ad); exit(1); }
        if (!strncmp(g, "true", 4)) { s->v[d].tip = T_BOOL; s->v[d].n = 1; g += 4; }
        else if (!strncmp(g, "false", 5)) { s->v[d].tip = T_BOOL; s->v[d].n = 0; g += 5; }
        else { s->v[d].tip = T_INT; s->v[d].n = strtoll(g, (char **)&g, 10); }
        if (*g == ',') g++;
    }
}

int main(int argc, char **argv) {
    const char *dosya = NULL, *g = NULL, *kip = NULL;
    int iz = 0, turetim = 0, denetle = 0, genisletme = 1, daraltma = 1;
    long sinir = 1000000;
    long long alt = 0, ust = 0;
    for (int i = 1; i < argc; i++) {
        const char *a = argv[i];
        if (!strcmp(a, "-iz")) iz = 1;
        else if (!strcmp(a, "-turetim")) { turetim = 1; kip = "-buyuk"; }
        else if (!strcmp(a, "-denetle")) denetle = 1;
        else if (!strcmp(a, "-g") && i + 1 < argc) g = argv[++i];
        else if (!strncmp(a, "-sinir=", 7)) sinir = atol(a + 7);
        else if (!strcmp(a, "-genisletme=yok")) genisletme = 0;
        else if (!strncmp(a, "-daraltma=", 10)) daraltma = atoi(a + 10);
        else if (!strncmp(a, "-tara=", 6) || !strncmp(a, "-gosterim=", 10)) {
            kip = a;
            const char *s = strchr(a, '=') + 1;
            alt = strtoll(s, (char **)&s, 10);
            if (strncmp(s, "..", 2)) { fprintf(stderr, "%s: A..B bekleniyordu\n", a); return 1; }
            ust = strtoll(s + 2, NULL, 10);
        }
        else if (a[0] == '-') kip = a;
        else dosya = a;
    }
    if (!dosya) { fprintf(stderr, "kullanim: kucuk [secenekler] dosya.k\n"); return 1; }
    ayristir(dosya_oku(dosya));
    if (!kip || !strcmp(kip, "-yaz")) {
        for (int i = 0; i < P.n; i++) if (P.tip[i]) printf("%s %s;\n", P.tip[i] == T_INT ? "int" : "bool", P.ad[i]);
        if (P.on) { printf("requires "); ifade_yaz(stdout, P.on); printf(";\n"); }
        komut_yaz(stdout, P.govde, 0);
        if (P.son) { printf("ensures "); ifade_yaz(stdout, P.son); printf(";\n"); }
    } else if (!strcmp(kip, "-agac")) komut_agaci(P.govde, 0);
    else if (!strcmp(kip, "-tip")) {
        int n = tip_denetle();
        if (n) printf("%d tip hatasi\n", n); else printf("tipler dogru\n");
        return n != 0;
    } else if (!strcmp(kip, "-adim") || !strcmp(kip, "-buyuk")) {
        Durum s;
        durum_kur(&s, g);
        if (!strcmp(kip, "-adim")) return kucuk_adim_calistir(&s, iz, sinir);
        int r = buyuk_calistir(&s, turetim, denetle, sinir);
        if (r == 0) { printf("son durum "); durum_yaz(stdout, &s); printf("\n"); }
        else if (r == 2) printf("%ld adimda bitmedi\n", sinir);
        else if (r == 3) printf("on kosul saglanmiyor\n");
        else { printf("hata: %s, durum ", buyuk_neden()); durum_yaz(stdout, &s); printf("\n"); }
        return r;
    } else if (!strncmp(kip, "-tara=", 6)) tara(alt, ust, sinir);
    else if (!strncmp(kip, "-gosterim=", 10)) gosterim(alt, ust);
    else if (!strcmp(kip, "-vc")) vc_uret(0, 0);
    else if (!strcmp(kip, "-smt")) vc_uret(1, 0);
    else if (!strcmp(kip, "-z3")) vc_uret(0, 1);
    else if (!strcmp(kip, "-aralik")) aralik_analizi(genisletme, daraltma);
    else if (!strcmp(kip, "-hepsi")) {                    /* faz projesi: uc asama */
        printf("1. tip denetimi\n");
        int n = tip_denetle();
        if (n) { printf("   %d tip hatasi: dogrulama ve calistirma yapilmadi\n", n); return 1; }
        printf("   tipler dogru\n2. dogrulama kosullari (Z3)\n");
        int kanit = vc_uret(0, 2);
        printf("3. calistirma (kucuk adim): ");
        Durum s;
        durum_kur(&s, g);
        if (P.on) {                                       /* on kosul saglanmiyorsa calistirmanin anlami yok */
            Deger v;
            if (!ifade_hesapla(P.on, &s, &v) || v.tip != T_BOOL || !v.n) { printf("girdi on kosulu saglamiyor\n"); return 1; }
        }
        int r = kucuk_adim_calistir(&s, 0, sinir);
        if (r == 0 && P.son) {
            Deger v;
            int tamam = ifade_hesapla(P.son, &s, &v) && v.tip == T_BOOL && v.n;
            printf("   son kosul bu calistirmada %s\n", tamam ? "dogru" : "YANLIS");
        }
        return r != 0 || !kanit;
    }
    else { fprintf(stderr, "bilinmeyen secenek %s\n", kip); return 1; }
    return 0;
}
```

Ders 17.9–17.10'daki toplam programı:

```text
$ ./kucuk -hepsi -g n=10 ornek/toplam.k
1. tip denetimi
   tipler dogru
2. dogrulama kosullari (Z3)
  VC1 on kosul ==> wp(govde, son kosul)    gecerli
  VC2 degismez korunur (satir 6)           gecerli
  VC3 cikista son kosul (satir 6)          gecerli
  3/3 VC gecerli: program sozlesmesine uyuyor
3. calistirma (kucuk adim): bitti: 149 adim, son durum {n=10, i=10, s=45}
   son kosul bu calistirmada dogru
```

İki farklı türden bilgi yan yana: 2. aşama **her** `n ≥ 0` için konuşuyor (ispat), 3. aşama yalnızca `n = 10` için (bir çalıştırma). İkisi birbirini tamamlıyor: çalıştırma bir ispatın yerine geçmiyor, ama bir ispatın karşı örneği programın gerçek bir hatası mı yoksa zayıf bir değişmez mi, onu ayırt etmeye yarıyor.

## 4. Örnekler

**Çarpma, yalnızca toplamayla:**

```c
# carpma, yalniz toplamayla
int x, y, z, i;
requires y >= 0;
z = 0;
i = 0;
while (i < y)
    invariant z == x * i && i <= y;
{
    z = z + x;
    i = i + 1;
}
ensures z == x * y;
```

```text
$ ./kucuk -hepsi -g x=7,y=6 ornek/carp.k
1. tip denetimi
   tipler dogru
2. dogrulama kosullari (Z3)
  VC1 on kosul ==> wp(govde, son kosul)    gecerli
  VC2 degismez korunur (satir 6)           gecerli
  VC3 cikista son kosul (satir 6)          gecerli
  3/3 VC gecerli: program sozlesmesine uyuyor
3. calistirma (kucuk adim): bitti: 93 adim, son durum {x=7, y=6, z=42, i=6}
   son kosul bu calistirmada dogru
```

Değişmez `z == x * i && i <= y`: `i <= y` olmadan çıkışta `i == y` çıkarılamaz (Ders 17.9'daki toplamla aynı ders). `x` negatif olabilir; `requires` yalnızca `y`'yi kısıtlıyor.

**Tam sayı karekök:**

```c
# tam sayi karekok: r * r <= n < (r + 1) * (r + 1)
int n, r;
requires n >= 0;
r = 0;
while ((r + 1) * (r + 1) <= n)
    invariant r >= 0 && r * r <= n;
{
    r = r + 1;
}
ensures r * r <= n && n < (r + 1) * (r + 1);
```

```text
$ ./kucuk -hepsi -g n=50 ornek/karekok.k
1. tip denetimi
   tipler dogru
2. dogrulama kosullari (Z3)
  VC1 on kosul ==> wp(govde, son kosul)    gecerli
  VC2 degismez korunur (satir 5)           gecerli
  VC3 cikista son kosul (satir 5)          gecerli
  3/3 VC gecerli: program sozlesmesine uyuyor
3. calistirma (kucuk adim): bitti: 102 adim, son durum {n=50, r=7}
   son kosul bu calistirmada dogru
```

Son koşul, karekökün tam tanımı: `r*r <= n < (r+1)*(r+1)`. Değişmezin `r * r <= n` kısmı döngü koşulunun doğru olduğu turda bir sonraki *r* için de doğru (korunma VC'si bunu ispatlıyor); üst sınır ise döngü çıkışında koşulun yanlış olmasından geliyor. Z3 doğrusal olmayan tam sayı aritmetiğinde (çarpımlar) genel olarak karar veremez, ama bu VC'ler onun sezgisel yöntemleriyle kapanıyor.

**Üçün en büyüğü:**

```c
# uc sayinin en buyugu
int a, b, c, m;
if (a >= b && a >= c) {
    m = a;
} else if (b >= c) {
    m = b;
} else {
    m = c;
}
ensures m >= a && m >= b && m >= c && (m == a || m == b || m == c);
```

```text
$ ./kucuk -hepsi -g a=3,b=9,c=4 ornek/enbuyuk3.k
1. tip denetimi
   tipler dogru
2. dogrulama kosullari (Z3)
  VC1 on kosul ==> wp(govde, son kosul)    gecerli
  1/1 VC gecerli: program sozlesmesine uyuyor
3. calistirma (kucuk adim): bitti: 11 adim, son durum {a=3, b=9, c=4, m=9}
   son kosul bu calistirmada dogru
```

Döngü yok, tek VC. Son koşulun ikinci yarısı (`m == a || m == b || m == c`) Ders 17.16'daki `enbuyuk`'tan tanıdık: onsuz `m = a + b + c` (negatif olmayan sayılarda) da sözleşmeyi sağlardı.

**İkili arama, eksik bir değişmezle:**

```c
# [0, n) araliginda kare(k) <= hedef olan en buyuk k: ikili arama
int n, hedef, lo, hi, orta;
bool bulundu;
requires n >= 1 && hedef >= 0 && hedef < n * n;
lo = 0;
hi = n;
while (hi - lo > 1)
    invariant 0 <= lo && lo < hi && hi <= n && lo * lo <= hedef && (hi == n || hedef < hi * hi);
{
    orta = (lo + hi) / 2;
    if (orta * orta <= hedef) {
        lo = orta;
    } else {
        hi = orta;
    }
}
bulundu = lo * lo == hedef;
ensures lo * lo <= hedef && hedef < (lo + 1) * (lo + 1);
```

```text
$ ./kucuk -hepsi -g n=10,hedef=50 ornek/ikili_arama.k
1. tip denetimi
   tipler dogru
2. dogrulama kosullari (Z3)
  VC1 on kosul ==> wp(govde, son kosul)    gecerli
  VC2 degismez korunur (satir 7)           gecerli
  VC3 cikista son kosul (satir 7)          GECERSIZ, karsi ornek: n = 1, hedef = 1, lo = 0, hi = 1, orta = 0, bulundu = false
  2/3 VC gecerli: program kanitlanamadi
3. calistirma (kucuk adim): bitti: 81 adim, son durum {n=10, hedef=50, lo=7, hi=8, orta=8, bulundu=false}
   son kosul bu calistirmada dogru
```

Çalıştırma doğru sonuç verdi (`50` için `7`), ama ispat başarısız ve karşı örnek bilgilendirici: `n = 1, hedef = 1, lo = 0, hi = 1`. Değişmezin `(hi == n || hedef < hi * hi)` parçası `hi == n` iken `hedef` hakkında hiçbir şey söylemiyor; döngü çıkışında `hedef < (lo+1)*(lo+1)` çıkarılamıyor. Program bu duruma hiç ulaşmıyor (`requires` `hedef < n * n` diyor) ama değişmez bunu "unutmuş": `requires`'taki bilgi döngüye girerken kullanılıyor, döngünün içinde ve çıkışında yalnızca değişmez var. Düzeltme, bilgiyi değişmeze taşımak: `hi` başta `n` olduğu için `hedef < hi * hi` başta doğru ve döngü boyunca korunuyor:

```text
$ ./kucuk -hepsi -g n=10,hedef=50 ornek/ikili_arama2.k
1. tip denetimi
   tipler dogru
2. dogrulama kosullari (Z3)
  VC1 on kosul ==> wp(govde, son kosul)    gecerli
  VC2 degismez korunur (satir 7)           gecerli
  VC3 cikista son kosul (satir 7)          gecerli
  3/3 VC gecerli: program sozlesmesine uyuyor
3. calistirma (kucuk adim): bitti: 81 adim, son durum {n=10, hedef=50, lo=7, hi=8, orta=8, bulundu=false}
   son kosul bu calistirmada dogru
```

**Sıfıra bölme:** Ders 17.10'daki ortalama programının hatalı sürümü, `adet = 0` girdisinde:

```text
$ ./kucuk -hepsi -g toplam=10,adet=0 ornek/ortalama2.k
1. tip denetimi
   tipler dogru
2. dogrulama kosullari (Z3)
  VC1 on kosul ==> wp(govde, son kosul)    GECERSIZ, karsi ornek: toplam = 1, adet = 0, ort = 0
  0/1 VC gecerli: program kanitlanamadi
3. calistirma (kucuk adim): takildi (sifira bolme), 6 adimdan sonra: ort = 10 / 0;
```

Z3'ün karşı örneği (`adet = 0`) ile çalıştırmanın takıldığı girdi aynı: burada karşı örnek gerçek bir hata. Tip denetimi bu programı geçirdi; sıfıra bölme tipin değil değerin bir özelliği.

## 5. Sınama

Aracın kendisinin doğruluğu için üç sınama var.

**Altın çıktılar.** `testler.txt`'deki her program ve girdi için `-hepsi` çıktısı elle incelenip `beklenen/` altına kaydedildi; `test.sh` her değişiklikten sonra çıktıları bunlarla karşılaştırıyor (Ders 18.19'da kod üreticileri için aynı yöntem):

```text
arttir x=5
toplam n=10
yanlis n=3
zayif n=4
bolme x=17,y=5
bolme_hatali x=12,y=4
carp x=7,y=6
karekok n=50
enbuyuk3 a=3,b=9,c=4
ikili_arama n=10,hedef=50
ikili_arama2 n=10,hedef=50
ortalama toplam=10,adet=3
ortalama2 toplam=10,adet=0
ortalama3 toplam=10,adet=0
tiphata
```

```text
$ ./test.sh
15 test gecti, 0 test kaldi
```

**Çapraz denetim.** Z3'ün kanıtladığı her program, bir girdi aralığının tamamında çalıştırılıp sözleşmesi denetleniyor. Bir ispatın bir taramayla çelişmesi ya VC üretecinde ya da yorumlayıcıda bir hata demek:

```text
$ ./capraz.sh
arttir         kanitlandi; 17 girdi: 16 on kosulu saglamiyor, 1 gecti, 0 ihlal, 0 sinirda bitmedi
toplam         kanitlandi; 17 girdi: 4 on kosulu saglamiyor, 13 gecti, 0 ihlal, 0 sinirda bitmedi
bolme          kanitlandi; 289 girdi: 133 on kosulu saglamiyor, 156 gecti, 0 ihlal, 0 sinirda bitmedi
carp           kanitlandi; 289 girdi: 68 on kosulu saglamiyor, 221 gecti, 0 ihlal, 0 sinirda bitmedi
karekok        kanitlandi; 17 girdi: 4 on kosulu saglamiyor, 13 gecti, 0 ihlal, 0 sinirda bitmedi
enbuyuk3       kanitlandi; 4913 girdi: 0 on kosulu saglamiyor, 4913 gecti, 0 ihlal, 0 sinirda bitmedi
ikili_arama2   kanitlandi; 289 girdi: 158 on kosulu saglamiyor, 131 gecti, 0 ihlal, 0 sinirda bitmedi
ortalama3      kanitlandi; 289 girdi: 120 on kosulu saglamiyor, 169 gecti, 0 ihlal, 0 sinirda bitmedi
```

Sekiz programın hepsinde ihlal yok. `enbuyuk3`'te üç girdinin her biri −4..12 aralığında: 4913 girdi.

**İki semantiğin denkliği.** Ders 17.7'deki betik, küçük ve büyük adım yorumlayıcılarının aynı son durumları verdiğini kontrol ediyor; Ders 17.8'deki gösterimsel semantik de büyük adım yorumlayıcısıyla karşılaştırılıyor:

```text
$ python3 denklik.py ornek/carp.k x y -5 8
196 girdi: 196 ayni son durum, 0 ikisinde de sonuc yok, 0 fark
$ ./kucuk -gosterim=0..8 ornek/obeb.k | tail -6
[[program]]: 65 durumda sonlaniyor, 16 durumda tanimsiz (sonlanmiyor), 0 durumda hata
buyuk adim yorumlayicisiyla 81/81 durumda ayni sonuc
  ornek tanimsiz: {a=1, b=0}
  ornek tanimsiz: {a=2, b=0}
  ornek tanimsiz: {a=3, b=0}
  ornek tanimsiz: {a=4, b=0}
```

Negatif `y` değerlerinde `carp.k`'nin döngüsü hiç çalışmıyor (`requires` denetimi bu kipte kapalı); iki yorumlayıcı yine aynı sonucu veriyor.

## 6. Faz 17'nin özeti

| Soru | Araç | Ders |
| --- | --- | --- |
| Program nasıl çalışır? | küçük ve büyük adım yorumlayıcıları | 17.6, 17.7 |
| Program neyi hesaplar? | gösterimsel anlam, Kleene yinelemesi | 17.8 |
| Program neyi sağlar? | Hoare mantığı, wp, Z3 | 17.9, 17.10 |
| Hangi hatalar çalıştırmadan dışlanır? | tip sistemi, ilerleme ve korunma | 17.11, 17.20 |
| Tipleri yazmadan bulabilir miyiz? | Hindley–Milner | 17.12 |
| Programlar ispat olabilir mi? | Curry–Howard, Lean | 17.15, 17.16 |
| Dönüşümler nasıl bileşir? | kategoriler, funktorlar, katlamalar | 17.17, 17.18 |
| Çalıştırmadan ne öğrenilebilir? | soyut yorumlama | 17.19 |

Faz 18'de DSL'ler tasarlayıp onlardan C üreteceğiz. Her DSL'in bir sözdizimi (Ders 17.1), bir referans yorumlayıcısı (Ders 17.6–17.7) ve bir tip sistemi (Ders 17.11; Ders 18.17'de birimler) olacak; üretilen C kodunun doğruluğu, referans yorumlayıcıyla karşılaştırılarak (bu dersin çapraz denetimi gibi) sınanacak.

---

## Alıştırmalar

**1** – Kucuk'a `for (i = a; i < b; i = i + 1) invariant I; { S }` ekle. Ayrıştırıcıda bir `while`'a çevirmek (sözdizimsel şeker) yeterli mi? Tip denetleyici, küçük adım semantiği ve wp için ayrıca bir şey gerekir mi?

**2** – `int` ve `bool`'a üçüncü bir tip, `nat` (negatif olmayan tam sayı) ekle. Tip kuralları ne olmalı? `x - y`'nin tipi? Hangi takılma ya da VC yeni ortaya çıkar?

**3** – `ikili_arama2.k`'nin döngüsü sonlanıyor mu? Bir varyant (Ders 17.9) öner ve korunma VC'sine benzer bir "varyant azalır" VC'sini `wp.c`'ye nasıl ekleyeceğini taslak olarak yaz.

**4** – `-hepsi`'nin 3. aşaması tek bir girdiyle çalışıyor. VC'lerden biri geçersizse, Z3'ün karşı örneğini otomatik olarak girdi yapıp programı o girdide çalıştıran bir kip tasarla. Bu kip zayıf değişmez ile gerçek hata arasındaki farkı her zaman ayırt edebilir mi?

<details>
<summary>Cevaplar</summary>

**1** – Sözdizimsel şeker yeterli: `i = a; while (i < b) invariant I; { S; i = i + 1; }`. Tip denetimi, semantik ve wp çevrilmiş program üzerinde çalışır; hiçbirine yeni bir kural gerekmez. Tek ayrıntı hata mesajlarında satır numaralarının korunması.

**2** – `nat` sabitleri ve `nat + nat : nat`, `nat * nat : nat`; `nat`, `int` beklenen yere verilebilir (alt tipleme, Ders 17.13). `x - y`'nin tipi `int` olmalı (sonuç negatif olabilir); `nat` bir değişkene `int` atamak ya yasak ya da bir VC (`e >= 0`) gerektirmeli. Bu, sıfıra bölme gibi bir tanımlılık koşulu: tipler artık değer bilgisine dayanıyor (Ders 17.16'daki alt tiplerin hafif hali, "refinement types").

**3** – Sonlanıyor: `hi - lo` her turda kesin azalıyor (`orta` kesin `lo` ile `hi` arasında, çünkü `hi - lo > 1`) ve `> 1` iken pozitif. VC: `I && b && hi - lo == V ==> wp(S, hi - lo < V)` ve `I && b ==> hi - lo >= 0`; `V` yeni bir mantıksal değişken (SMT'de `declare-const` ile). `wp.c`'de `vc_ekle` ile iki VC daha; varyant için `invariant`'a benzer bir `decreases e;` sözdizimi.

**4** – Tasarım: `z3_sor`'un döndürdüğü modeli `durum_kur` biçimine çevir, girdi değişkenlerini (Ders 17.9'daki canlılıkla bulunan) bu değerlerle başlat ve `-denetle` ile çalıştır. Her zaman ayırt edemez: korunma ya da çıkış VC'lerinin karşı örnekleri **döngü ortasındaki** bir durum, programın girdisi değil (`zayif.k`'deki `s = 4` gibi). Girdi değişkenlerinin değerlerini alıp programı baştan çalıştırmak o duruma ulaşmayabilir; o zaman sonuç "bu karşı örnek muhtemelen zayıf bir değişmezden" olur, kesin bir cevap değil.

</details>

---

## Kaynaklar

- Hanne Riis Nielson ve Flemming Nielson, *Semantics with Applications: An Appetizer*, Springer, 2007 (bu fazın Kucuk dili kitabın While diline dayanıyor).
- Benjamin C. Pierce ve diğerleri, *Software Foundations*, Cilt 1–2 ("Logical Foundations", "Programming Language Foundations"), çevrimiçi kitap.
- K. Rustan M. Leino, *Program Proofs*, MIT Press, 2023.
- Jean-Christophe Filliâtre ve Andrei Paskevich, "Why3: Where Programs Meet Provers", *ESOP* 2013.
- Pascal Cuoq ve diğerleri, "Frama-C: A Software Analysis Perspective", *SEFM* 2012.

---

## Ek: tam kaynak

Aşağıdaki dosyalar aracın tamamı; `make` ile derleniyor (`-std=c11 -Wall -Wextra` ile uyarısız), `z3` yalnızca `-z3` ve `-hepsi` için gerekiyor. Örnek programlar dersler boyunca gösterildi.

<details>
<summary>kucuk.h</summary>

```c
/* kucuk.h: Kucuk dili (MiniC'nin while alt kumesi) icin ortak tanimlar (Ders 17.1, 17.6-17.10, 17.19, 17.20).
   Program:  int x, y; bool b;          bildirimler
             requires e;                on kosul (istege bagli)
             komutlar
             ensures e;                 son kosul (istege bagli)
   Komutlar: x = e;  skip;  assert e;  if (e) {..} else {..}  while (e) invariant e; {..}  */
#ifndef KUCUK_H
#define KUCUK_H
#include <stdio.h>

/* ---- ifade ve komut agaclari ---- */
enum {                         /* tek karakterli islecler kendi ASCII kodlarini kullanir: + - * / % < > ! */
    OP_KE = 256, OP_BE, OP_ESIT, OP_FARK, OP_VE, OP_VEYA, OP_ISE, OP_EKSI   /* <= >= == != && || ==> tekli - */
};
typedef enum { I_SAYI, I_MANTIK, I_DEG, I_IKILI, I_TEKLI } IfadeTur;
typedef struct Ifade {
    IfadeTur tur;
    int op;                    /* I_IKILI, I_TEKLI */
    long long n;               /* I_SAYI: deger, I_MANTIK: 0/1 */
    int d;                     /* I_DEG: degisken numarasi */
    struct Ifade *sol, *sag;
    int satir;
} Ifade;

typedef enum { K_ATLA, K_ATAMA, K_SIRA, K_EGER, K_IKEN, K_DOGRULA } KomutTur;
typedef struct Komut {
    KomutTur tur;
    int d;                     /* K_ATAMA: hedef degisken */
    Ifade *e;                  /* atanan deger, kosul, dogrulanan */
    struct Komut *k1, *k2;     /* K_SIRA: k1; k2   K_EGER: then/else   K_IKEN: govde */
    Ifade *degismez;           /* K_IKEN: dongu degismezi (yoksa NULL) */
    int satir;
} Komut;

typedef enum { T_YOK, T_INT, T_BOOL } Tip;
typedef struct {
    int n;                     /* degisken sayisi */
    const char *ad[64];
    Tip tip[64];               /* bildirilen tip (T_YOK: bildirilmemis) */
    Ifade *on, *son;           /* requires / ensures (yoksa NULL) */
    Komut *govde;
} Program;

extern Program P;

/* ---- deger: tamsayi ya da mantik; durum: degisken -> deger ---- */
typedef struct { Tip tip; long long n; } Deger;     /* tip T_YOK: tanimsiz */
typedef struct { Deger v[64]; } Durum;

/* sozdizim.c */
Program ayristir(const char *kaynak);
Ifade *sayi(long long n);
Ifade *mantik(int b);
Ifade *degisken(int d);
Ifade *ikili(int op, Ifade *a, Ifade *b);
Ifade *tekli(int op, Ifade *a);
Komut *komut(KomutTur tur);
void ifade_yaz(FILE *o, const Ifade *e);
void komut_yaz(FILE *o, const Komut *k, int girinti);   /* girinti < 0: tek satir */
void agac_yaz(const Ifade *e, int derinlik);
const char *op_adi(int op);
void durum_yaz(FILE *o, const Durum *s);
int ikili_hesapla(int op, Deger a, Deger b, Deger *r);    /* 1 tamam, 0 tip, -1 sifira bolme, -2 tasma */

/* tip.c */
int tip_denetle(void);                 /* hata sayisi */

/* adim.c */
int kucuk_adim_calistir(Durum *s, int iz, long sinir);

/* buyuk.c */
int ifade_hesapla(const Ifade *e, const Durum *s, Deger *v);   /* 1 tamam, 0 hata */
const char *buyuk_neden(void);
int buyuk_calistir(Durum *s, int turetim, int denetle, long sinir);   /* 0: normal, 1: hata, 2: sinir */
void tara(long long alt, long long ust, long sinir);
void girdiler(int *g);                 /* girisi canli degiskenler */

/* gosterim.c */
void gosterim(long long alt, long long ust);

/* wp.c */
int vc_uret(int smt, int z3);         /* z3: 0 yok, 1 formullerle, 2 kisa; donus: hepsi gecerli mi */

/* aralik.c */
void aralik_analizi(int genisletme, int daraltma);

#endif
```

</details>

<details>
<summary>sozdizim.c</summary>

```c
/* sozdizim.c: Kucuk dilinin somut sozdiziminden soyut sozdizimine (Ders 17.1). */
#include <ctype.h>
#include <stdlib.h>
#include <string.h>
#include "kucuk.h"

Program P;

/* ---- kurucular ---- */
static Ifade *ifade(IfadeTur tur) { Ifade *e = calloc(1, sizeof *e); e->tur = tur; return e; }
Ifade *sayi(long long n) { Ifade *e = ifade(I_SAYI); e->n = n; return e; }
Ifade *mantik(int b) { Ifade *e = ifade(I_MANTIK); e->n = b; return e; }
Ifade *degisken(int d) { Ifade *e = ifade(I_DEG); e->d = d; return e; }
Ifade *ikili(int op, Ifade *a, Ifade *b) { Ifade *e = ifade(I_IKILI); e->op = op; e->sol = a; e->sag = b; return e; }
Ifade *tekli(int op, Ifade *a) { Ifade *e = ifade(I_TEKLI); e->op = op; e->sol = a; return e; }
Komut *komut(KomutTur tur) { Komut *k = calloc(1, sizeof *k); k->tur = tur; return k; }

/* ---- sozcuk cozumleyici ---- */
enum { S_SON = 0, S_SAYI = 300, S_AD, S_INT, S_BOOL, S_REQUIRES, S_ENSURES, S_INVARIANT, S_IF, S_ELSE,
       S_WHILE, S_SKIP, S_ASSERT, S_TRUE, S_FALSE };
static const char *anahtar[] = {"int", "bool", "requires", "ensures", "invariant", "if", "else",
                                "while", "skip", "assert", "true", "false"};
static const char *p;
static int satir, sozcuk;          /* son okunan sozcuk */
static long long sozcuk_n;
static char sozcuk_ad[64];

static _Noreturn void hata(const char *m) { fprintf(stderr, "satir %d: %s\n", satir, m); exit(1); }
static void ilerle(void) {
    for (;;) {
        while (isspace((unsigned char)*p)) { if (*p == '\n') satir++; p++; }
        if (*p == '#' || (p[0] == '/' && p[1] == '/')) { while (*p && *p != '\n') p++; continue; }
        break;
    }
    if (!*p) { sozcuk = S_SON; return; }
    if (isdigit((unsigned char)*p)) { sozcuk_n = strtoll(p, (char **)&p, 10); sozcuk = S_SAYI; return; }
    if (isalpha((unsigned char)*p) || *p == '_') {
        int n = 0;
        while (isalnum((unsigned char)*p) || *p == '_') { if (n < 63) sozcuk_ad[n++] = *p; p++; }
        sozcuk_ad[n] = 0;
        sozcuk = S_AD;
        for (int i = 0; i < 12; i++) if (!strcmp(sozcuk_ad, anahtar[i])) sozcuk = S_INT + i;
        return;
    }
    static const struct { const char *s; int t; } iki[] = {
        {"==>", OP_ISE}, {"<=", OP_KE}, {">=", OP_BE}, {"==", OP_ESIT}, {"!=", OP_FARK}, {"&&", OP_VE}, {"||", OP_VEYA}};
    for (int i = 0; i < 7; i++)
        if (!strncmp(p, iki[i].s, strlen(iki[i].s))) { p += strlen(iki[i].s); sozcuk = iki[i].t; return; }
    sozcuk = *p++;
}
static void bekle(int s, const char *m) { if (sozcuk != s) hata(m); ilerle(); }

static int degisken_no(const char *ad) {
    for (int i = 0; i < P.n; i++) if (!strcmp(P.ad[i], ad)) return i;
    if (P.n == 64) hata("cok fazla degisken");
    P.ad[P.n] = strdup(ad);
    return P.n++;
}

/* ---- ifadeler: oncelik tirmanmasi ---- */
static int oncelik(int op) {
    switch (op) {
    case OP_ISE: return 1;
    case OP_VEYA: return 2;
    case OP_VE: return 3;
    case OP_ESIT: case OP_FARK: return 4;
    case '<': case '>': case OP_KE: case OP_BE: return 5;
    case '+': case '-': return 6;
    case '*': case '/': case '%': return 7;
    default: return 0;
    }
}
static Ifade *ifade_oku(int en_az);
static Ifade *birincil(void) {
    int s = satir;
    Ifade *e;
    switch (sozcuk) {
    case S_SAYI: e = sayi(sozcuk_n); ilerle(); break;
    case S_TRUE: case S_FALSE: e = mantik(sozcuk == S_TRUE); ilerle(); break;
    case S_AD: e = degisken(degisken_no(sozcuk_ad)); ilerle(); break;
    case '(': ilerle(); e = ifade_oku(1); bekle(')', "')' bekleniyordu"); break;
    case '-': ilerle(); e = tekli(OP_EKSI, birincil()); break;
    case '!': ilerle(); e = tekli('!', birincil()); break;
    default: hata("ifade bekleniyordu");
    }
    e->satir = s;
    return e;
}
static Ifade *ifade_oku(int en_az) {
    Ifade *sol = birincil();
    for (;;) {
        int op = sozcuk, o = oncelik(op);
        if (!o || o < en_az) return sol;
        int s = satir;
        ilerle();
        Ifade *sag = ifade_oku(op == OP_ISE ? o : o + 1);   /* ==> saga, digerleri sola birlesir */
        sol = ikili(op, sol, sag);
        sol->satir = s;
    }
}

/* ---- komutlar ---- */
static Komut *blok(void);
static Komut *sirala(Komut *a, Komut *b) {
    Komut *k = komut(K_SIRA); k->k1 = a; k->k2 = b; k->satir = a->satir;
    return k;
}
static Komut *tek_komut(void) {
    Komut *k;
    int s = satir;
    switch (sozcuk) {
    case S_SKIP: ilerle(); bekle(';', "';' bekleniyordu"); k = komut(K_ATLA); break;
    case S_ASSERT: ilerle(); k = komut(K_DOGRULA); k->e = ifade_oku(1); bekle(';', "';' bekleniyordu"); break;
    case S_AD:
        k = komut(K_ATAMA); k->d = degisken_no(sozcuk_ad); ilerle();
        bekle('=', "'=' bekleniyordu");
        k->e = ifade_oku(1);
        bekle(';', "';' bekleniyordu");
        break;
    case S_IF:
        ilerle(); bekle('(', "'(' bekleniyordu");
        k = komut(K_EGER); k->e = ifade_oku(1);
        bekle(')', "')' bekleniyordu");
        k->k1 = blok();
        if (sozcuk == S_ELSE) { ilerle(); k->k2 = sozcuk == S_IF ? tek_komut() : blok(); }
        else k->k2 = komut(K_ATLA);
        break;
    case S_WHILE:
        ilerle(); bekle('(', "'(' bekleniyordu");
        k = komut(K_IKEN); k->e = ifade_oku(1);
        bekle(')', "')' bekleniyordu");
        while (sozcuk == S_INVARIANT) {          /* birden cok degismez: && ile birlestir */
            ilerle();
            Ifade *d = ifade_oku(1);
            k->degismez = k->degismez ? ikili(OP_VE, k->degismez, d) : d;
            bekle(';', "';' bekleniyordu");
        }
        k->k1 = blok();
        break;
    default: hata("komut bekleniyordu");
    }
    k->satir = s;
    return k;
}
static Komut *dizi(int bitis) {             /* bitis sozcugune kadar komutlar, saga yaslanmis: a; (b; (c; d)) */
    Komut *k[512]; int n = 0;
    while (sozcuk != bitis && sozcuk != S_SON && sozcuk != S_ENSURES) {
        if (n == 512) hata("cok fazla komut");
        k[n++] = tek_komut();
    }
    if (!n) return komut(K_ATLA);
    Komut *r = k[--n];
    while (n--) r = sirala(k[n], r);
    return r;
}
static Komut *blok(void) {
    bekle('{', "'{' bekleniyordu");
    Komut *k = dizi('}');
    bekle('}', "'}' bekleniyordu");
    return k;
}

Program ayristir(const char *kaynak) {
    p = kaynak; satir = 1;
    ilerle();
    while (sozcuk == S_INT || sozcuk == S_BOOL) {
        Tip t = sozcuk == S_INT ? T_INT : T_BOOL;
        do {
            ilerle();
            if (sozcuk != S_AD) hata("degisken adi bekleniyordu");
            int d = degisken_no(sozcuk_ad);
            if (P.tip[d]) hata("degisken iki kez bildirildi");
            P.tip[d] = t;
            ilerle();
        } while (sozcuk == ',');
        bekle(';', "';' bekleniyordu");
    }
    if (sozcuk == S_REQUIRES) { ilerle(); P.on = ifade_oku(1); bekle(';', "';' bekleniyordu"); }
    P.govde = dizi(S_SON);
    if (sozcuk == S_ENSURES) { ilerle(); P.son = ifade_oku(1); bekle(';', "';' bekleniyordu"); }
    if (sozcuk != S_SON) hata("dosya sonu bekleniyordu");
    return P;
}

/* ---- yazdirma ---- */
const char *op_adi(int op) {
    static char tek[2];
    switch (op) {
    case OP_KE: return "<="; case OP_BE: return ">="; case OP_ESIT: return "=="; case OP_FARK: return "!=";
    case OP_VE: return "&&"; case OP_VEYA: return "||"; case OP_ISE: return "==>"; case OP_EKSI: return "-";
    default: tek[0] = (char)op; return tek;
    }
}
static void ifade_yaz_(FILE *o, const Ifade *e, int ust) {
    switch (e->tur) {
    case I_SAYI: fprintf(o, "%lld", e->n); break;
    case I_MANTIK: fputs(e->n ? "true" : "false", o); break;
    case I_DEG: fputs(P.ad[e->d], o); break;
    case I_TEKLI: fputs(op_adi(e->op), o); ifade_yaz_(o, e->sol, 9); break;
    case I_IKILI: {
        int k = oncelik(e->op);
        if (k < ust) fputc('(', o);
        ifade_yaz_(o, e->sol, e->op == OP_ISE ? k + 1 : k);
        fprintf(o, " %s ", op_adi(e->op));
        ifade_yaz_(o, e->sag, e->op == OP_ISE ? k : k + 1);
        if (k < ust) fputc(')', o);
    }
    }
}
void ifade_yaz(FILE *o, const Ifade *e) { ifade_yaz_(o, e, 0); }

static void girinti_yaz(FILE *o, int g) { for (int i = 0; i < g; i++) fputs("    ", o); }
void komut_yaz(FILE *o, const Komut *k, int g) {
    int tek = g < 0;
    const char *son = tek ? " " : "\n";
    switch (k->tur) {
    case K_SIRA: komut_yaz(o, k->k1, g); if (tek) fputc(' ', o); komut_yaz(o, k->k2, g); return;
    default: break;
    }
    if (!tek) girinti_yaz(o, g);
    switch (k->tur) {
    case K_ATLA: fputs("skip;", o); break;
    case K_ATAMA: fprintf(o, "%s = ", P.ad[k->d]); ifade_yaz(o, k->e); fputc(';', o); break;
    case K_DOGRULA: fputs("assert ", o); ifade_yaz(o, k->e); fputc(';', o); break;
    case K_EGER:
        fputs("if (", o); ifade_yaz(o, k->e); fprintf(o, ") {%s", son);
        komut_yaz(o, k->k1, tek ? g : g + 1);
        if (tek) fputs(" } else {", o); else { girinti_yaz(o, g); fputs("} else {\n", o); }
        if (tek) fputc(' ', o);
        komut_yaz(o, k->k2, tek ? g : g + 1);
        if (tek) fputs(" }", o); else { girinti_yaz(o, g); fputc('}', o); }
        break;
    case K_IKEN:
        fputs("while (", o); ifade_yaz(o, k->e); fputs(") ", o);
        if (k->degismez && !tek) { fputs("invariant ", o); ifade_yaz(o, k->degismez); fputs("; ", o); }
        fprintf(o, "{%s", son);
        komut_yaz(o, k->k1, tek ? g : g + 1);
        if (tek) fputs(" }", o); else { girinti_yaz(o, g); fputc('}', o); }
        break;
    default: break;
    }
    if (!tek) fputc('\n', o);
}

void agac_yaz(const Ifade *e, int d) {
    for (int i = 0; i < d; i++) printf(i == d - 1 ? "+-- " : "|   ");
    switch (e->tur) {
    case I_SAYI: printf("Sayi %lld\n", e->n); break;
    case I_MANTIK: printf("Mantik %s\n", e->n ? "true" : "false"); break;
    case I_DEG: printf("Degisken %s\n", P.ad[e->d]); break;
    case I_TEKLI: printf("Tekli %s\n", op_adi(e->op)); agac_yaz(e->sol, d + 1); break;
    case I_IKILI: printf("Ikili %s\n", op_adi(e->op)); agac_yaz(e->sol, d + 1); agac_yaz(e->sag, d + 1); break;
    }
}

void durum_yaz(FILE *o, const Durum *s) {
    int ilk = 1;
    fputc('{', o);
    for (int i = 0; i < P.n; i++) {
        if (s->v[i].tip == T_YOK) continue;
        fprintf(o, "%s%s=", ilk ? "" : ", ", P.ad[i]);
        if (s->v[i].tip == T_BOOL) fputs(s->v[i].n ? "true" : "false", o); else fprintf(o, "%lld", s->v[i].n);
        ilk = 0;
    }
    fputc('}', o);
}

/* ---- katı (kisa devresiz) ikili islem: 1 tamam, 0 tip uyusmazligi, -1 sifira bolme, -2 tasma ---- */
int ikili_hesapla(int op, Deger a, Deger b, Deger *r) {
    int tam = a.tip == T_INT && b.tip == T_INT, mant = a.tip == T_BOOL && b.tip == T_BOOL;
    long long x = a.n, y = b.n, z = 0;
    r->tip = T_INT;
    switch (op) {
    case '+': if (!tam) return 0; if (__builtin_add_overflow(x, y, &z)) return -2; break;
    case '-': if (!tam) return 0; if (__builtin_sub_overflow(x, y, &z)) return -2; break;
    case '*': if (!tam) return 0; if (__builtin_mul_overflow(x, y, &z)) return -2; break;
    case '/': case '%':
        if (!tam) return 0;
        if (y == 0) return -1;
        if (x == (-9223372036854775807LL - 1) && y == -1) return -2;
        z = op == '/' ? x / y : x % y;                   /* C gibi: sifira dogru yuvarlama */
        break;
    case '<': case '>': case OP_KE: case OP_BE:
        if (!tam) return 0;
        r->tip = T_BOOL;
        z = op == '<' ? x < y : op == '>' ? x > y : op == OP_KE ? x <= y : x >= y;
        break;
    case OP_ESIT: case OP_FARK:
        if (!tam && !mant) return 0;
        r->tip = T_BOOL; z = (x == y) == (op == OP_ESIT); break;
    case OP_VE: case OP_VEYA: case OP_ISE:
        if (!mant) return 0;
        r->tip = T_BOOL;
        z = op == OP_VE ? x && y : op == OP_VEYA ? x || y : !x || y;
        break;
    default: return 0;
    }
    r->n = z;
    return 1;
}
```

</details>

<details>
<summary>tip.c</summary>

```c
/* tip.c: Kucuk dilinin tip denetleyicisi (Ders 17.20). Kurallar:
     G |- n : int     G |- true : bool     G(x) = t  =>  G |- x : t
     e1, e2 : int  =>  e1 + e2 : int (- * / % de)        e1, e2 : int  =>  e1 < e2 : bool (<= > >= de)
     e1, e2 : t    =>  e1 == e2 : bool (!= de)           e1, e2 : bool =>  e1 && e2 : bool (|| ==> de)
   Komutlar "iyi bicimli"dir: atamada iki taraf ayni tipte, kosullar, degismezler, assert, requires, ensures bool. */
#include "kucuk.h"

static int hatalar;
static const char *tip_adi(Tip t) { return t == T_INT ? "int" : t == T_BOOL ? "bool" : "?"; }
static void hata(int satir, const char *m, const Ifade *e, Tip bulunan) {
    printf("satir %d: %s", satir, m);
    if (e) { printf(": "); ifade_yaz(stdout, e); printf(" : %s", tip_adi(bulunan)); }
    printf("\n");
    hatalar++;
}

/* ---- ifade tipi: hata varsa T_YOK (hata yalniz bir kez bildirilir) ---- */
static Tip tip(const Ifade *e) {
    switch (e->tur) {
    case I_SAYI: return T_INT;
    case I_MANTIK: return T_BOOL;
    case I_DEG:
        if (!P.tip[e->d]) { printf("satir %d: '%s' bildirilmemis\n", e->satir, P.ad[e->d]); hatalar++; return T_YOK; }
        return P.tip[e->d];
    case I_TEKLI: {
        Tip a = tip(e->sol), beklenen = e->op == '!' ? T_BOOL : T_INT;
        if (!a) return T_YOK;
        if (a != beklenen) { hata(e->satir, e->op == '!' ? "'!' bool ister" : "tekli '-' int ister", e->sol, a); return T_YOK; }
        return a;
    }
    case I_IKILI: break;
    }
    Tip a = tip(e->sol), b = tip(e->sag);
    if (!a || !b) return T_YOK;
    switch (e->op) {
    case '+': case '-': case '*': case '/': case '%':
        if (a != T_INT) { hata(e->satir, "aritmetik int ister", e->sol, a); return T_YOK; }
        if (b != T_INT) { hata(e->satir, "aritmetik int ister", e->sag, b); return T_YOK; }
        return T_INT;
    case '<': case '>': case OP_KE: case OP_BE:
        if (a != T_INT) { hata(e->satir, "karsilastirma int ister", e->sol, a); return T_YOK; }
        if (b != T_INT) { hata(e->satir, "karsilastirma int ister", e->sag, b); return T_YOK; }
        return T_BOOL;
    case OP_ESIT: case OP_FARK:
        if (a != b) { hata(e->satir, "esitligin iki yani ayni tipte olmali", e, a); return T_YOK; }
        return T_BOOL;
    default:                                              /* && || ==> */
        if (a != T_BOOL) { hata(e->satir, "mantik islemi bool ister", e->sol, a); return T_YOK; }
        if (b != T_BOOL) { hata(e->satir, "mantik islemi bool ister", e->sag, b); return T_YOK; }
        return T_BOOL;
    }
}
static void kosul(const Ifade *e, int satir, const char *ne) {
    Tip t = tip(e);
    if (t && t != T_BOOL) { char m[64]; snprintf(m, sizeof m, "%s bool olmali", ne); hata(satir, m, e, t); }
}

static void komut_denetle(const Komut *k) {
    switch (k->tur) {
    case K_ATLA: break;
    case K_ATAMA: {
        Tip t = tip(k->e);
        if (!P.tip[k->d]) { printf("satir %d: '%s' bildirilmemis\n", k->satir, P.ad[k->d]); hatalar++; }
        else if (t && t != P.tip[k->d]) {
            char m[96]; snprintf(m, sizeof m, "'%s' %s, atanan deger", P.ad[k->d], tip_adi(P.tip[k->d]));
            hata(k->satir, m, k->e, t);
        }
        break;
    }
    case K_SIRA: komut_denetle(k->k1); komut_denetle(k->k2); break;
    case K_EGER: kosul(k->e, k->satir, "if kosulu"); komut_denetle(k->k1); komut_denetle(k->k2); break;
    case K_IKEN:
        kosul(k->e, k->satir, "while kosulu");
        if (k->degismez) kosul(k->degismez, k->satir, "degismez");
        komut_denetle(k->k1);
        break;
    case K_DOGRULA: kosul(k->e, k->satir, "assert"); break;
    }
}

int tip_denetle(void) {
    hatalar = 0;
    if (P.on) kosul(P.on, P.on->satir, "requires");
    komut_denetle(P.govde);
    if (P.son) kosul(P.son, P.son->satir, "ensures");
    return hatalar;
}
```

</details>

<details>
<summary>adim.c</summary>

```c
/* adim.c: kucuk adim islemsel semantik (Ders 17.6). Her fonksiyon bir kural kumesinin birebir cevirisi:
   bir yapilandirma <S, s> icin uygulanabilen kurali bulur, yeni yapilandirmayi kurar ve kuralin adini yazar.
   Hicbir kural uygulanamiyorsa (ve S skip degilse) program takilmistir. */
#include <stdlib.h>
#include <string.h>
#include "kucuk.h"

static char kural[256];                  /* bu adimda kullanilan kurallar: dis kuraldan ic kurala */
static const char *takilma;              /* takilmanin nedeni */
static void kural_ekle(const char *k) {
    if (kural[0]) strcat(kural, " > ");
    strcat(kural, k);
}
static int deger_mi(const Ifade *e) { return e->tur == I_SAYI || e->tur == I_MANTIK; }
static Deger deger(const Ifade *e) { Deger v = {e->tur == I_SAYI ? T_INT : T_BOOL, e->n}; return v; }
static Ifade *ifade_of(Deger v) { return v.tip == T_INT ? sayi(v.n) : mantik((int)v.n); }

/* ---- ifade kurallari: e, s -> e' ---- */
static Ifade *ifade_adim(Ifade *e, const Durum *s) {
    Ifade *r;
    switch (e->tur) {
    case I_SAYI: case I_MANTIK: return NULL;                       /* deger: kural yok */
    case I_DEG:                                                    /* E-DEG: x -> s(x) */
        if (s->v[e->d].tip == T_YOK) { takilma = "tanimsiz degisken"; return NULL; }
        kural_ekle("E-DEG");
        return ifade_of(s->v[e->d]);
    case I_TEKLI:
        if (!deger_mi(e->sol)) {                                   /* E-TEKLI: e -> e'  =>  op e -> op e' */
            kural_ekle("E-TEKLI");
            return (r = ifade_adim(e->sol, s)) ? tekli(e->op, r) : NULL;
        }
        if (e->op == OP_EKSI && e->sol->tur == I_SAYI) { kural_ekle("E-EKSI"); return sayi(-e->sol->n); }
        if (e->op == '!' && e->sol->tur == I_MANTIK) { kural_ekle("E-DEGIL"); return mantik(!e->sol->n); }
        takilma = "tekli islecin tipi uymuyor";
        return NULL;
    case I_IKILI: break;
    }
    if (!deger_mi(e->sol)) {                                       /* E-SOL */
        kural_ekle("E-SOL");
        return (r = ifade_adim(e->sol, s)) ? ikili(e->op, r, e->sag) : NULL;
    }
    int op = e->op;
    if ((op == OP_VE || op == OP_VEYA || op == OP_ISE) && e->sol->tur == I_MANTIK) {   /* kisa devre */
        int b = (int)e->sol->n;
        if (op == OP_VE)   { kural_ekle(b ? "E-VE-D" : "E-VE-Y");     return b ? e->sag : mantik(0); }
        if (op == OP_VEYA) { kural_ekle(b ? "E-VEYA-D" : "E-VEYA-Y"); return b ? mantik(1) : e->sag; }
        kural_ekle(b ? "E-ISE-D" : "E-ISE-Y");
        return b ? e->sag : mantik(1);
    }
    if (!deger_mi(e->sag)) {                                       /* E-SAG: sol deger olduktan sonra */
        kural_ekle("E-SAG");
        return (r = ifade_adim(e->sag, s)) ? ikili(op, e->sol, r) : NULL;
    }
    Deger v;                                                       /* E-OP: v1 op v2 -> v */
    int k = ikili_hesapla(op, deger(e->sol), deger(e->sag), &v);
    if (k <= 0) { takilma = k == 0 ? "islecin tipi uymuyor" : k == -1 ? "sifira bolme" : "tasma"; return NULL; }
    kural_ekle("E-OP");
    return ifade_of(v);
}

/* ---- komut kurallari: <S, s> -> <S', s'> ---- */
static Komut *komut_adim(Komut *k, Durum *s) {
    Komut *r; Ifade *e;
    switch (k->tur) {
    case K_ATLA: return NULL;
    case K_ATAMA:
        if (!deger_mi(k->e)) {                                     /* S-ATAMA-E */
            kural_ekle("S-ATAMA-E");
            if (!(e = ifade_adim(k->e, s))) return NULL;
            r = komut(K_ATAMA); r->d = k->d; r->e = e;
            return r;
        }
        kural_ekle("S-ATAMA");                                     /* <x = v, s> -> <skip, s[x := v]> */
        s->v[k->d] = deger(k->e);
        return komut(K_ATLA);
    case K_SIRA:
        if (k->k1->tur == K_ATLA) { kural_ekle("S-SIRA-ATLA"); return k->k2; }   /* <skip; S, s> -> <S, s> */
        kural_ekle("S-SIRA");                                      /* S1 -> S1'  =>  S1; S2 -> S1'; S2 */
        if (!(r = komut_adim(k->k1, s))) return NULL;
        { Komut *y = komut(K_SIRA); y->k1 = r; y->k2 = k->k2; return y; }
    case K_EGER:
        if (!deger_mi(k->e)) {
            kural_ekle("S-EGER-E");
            if (!(e = ifade_adim(k->e, s))) return NULL;
            r = komut(K_EGER); *r = *k; r->e = e;
            return r;
        }
        if (k->e->tur != I_MANTIK) { takilma = "kosul mantik degil"; return NULL; }
        kural_ekle(k->e->n ? "S-EGER-D" : "S-EGER-Y");
        return k->e->n ? k->k1 : k->k2;
    case K_IKEN: {                                                 /* while b S -> if b { S; while b S } else skip */
        kural_ekle("S-IKEN");
        Komut *sira = komut(K_SIRA); sira->k1 = k->k1; sira->k2 = k;
        r = komut(K_EGER); r->e = k->e; r->k1 = sira; r->k2 = komut(K_ATLA);
        return r;
    }
    case K_DOGRULA:
        if (!deger_mi(k->e)) {
            kural_ekle("S-DOGRULA-E");
            if (!(e = ifade_adim(k->e, s))) return NULL;
            r = komut(K_DOGRULA); r->e = e;
            return r;
        }
        if (k->e->tur == I_MANTIK && k->e->n) { kural_ekle("S-DOGRULA"); return komut(K_ATLA); }
        takilma = "assert yanlis";
        return NULL;
    }
    return NULL;
}

/* ---- surucu: skip'e ya da takilmaya kadar adim at; 0 bitti, 1 takildi, 2 sinir ---- */
int kucuk_adim_calistir(Durum *s, int iz, long sinir) {
    Komut *k = P.govde;
    long n = 0;
    if (iz) { printf("%4d %-34s ", 0, ""); durum_yaz(stdout, s); printf("  "); komut_yaz(stdout, k, -1); printf("\n"); }
    while (k->tur != K_ATLA) {
        kural[0] = 0; takilma = NULL;
        Komut *y = komut_adim(k, s);
        if (!y) {
            printf("takildi (%s), %ld adimdan sonra: ", takilma ? takilma : "?", n);
            komut_yaz(stdout, k, -1); printf("\n");
            return 1;
        }
        k = y;
        if (++n >= sinir) { printf("%ld adimda bitmedi\n", n); return 2; }
        if (iz) { printf("%4ld %-34s ", n, kural); durum_yaz(stdout, s); printf("  "); komut_yaz(stdout, k, -1); printf("\n"); }
    }
    printf("bitti: %ld adim, son durum ", n);
    durum_yaz(stdout, s);
    printf("\n");
    return 0;
}
```

</details>

<details>
<summary>buyuk.c</summary>

```c
/* buyuk.c: buyuk adim islemsel semantik (Ders 17.7), turetim agaci, calisma zamaninda sozlesme denetimi
   ve kucuk bir girdi araligini tamamen tarayarak Hoare uclusunu sinama (Ders 17.9). */
#include <stdlib.h>
#include <string.h>
#include "kucuk.h"

#define SOL_ACI "\xe2\x9f\xa8"           /* UTF-8 sol aci parantez */
#define SAG_ACI "\xe2\x9f\xa9"
#define ASAGI "\xe2\x87\x93"             /* UTF-8 asagi cift ok: buyuk adim bagintisi */

static const char *neden;                 /* hata nedeni */
static int hata_satiri;

/* ---- ifade: <e, s> asagi v  (&&, ||, ==> kisa devreli) ---- */
int ifade_hesapla(const Ifade *e, const Durum *s, Deger *v) {
    Deger a, b;
    switch (e->tur) {
    case I_SAYI: v->tip = T_INT; v->n = e->n; return 1;
    case I_MANTIK: v->tip = T_BOOL; v->n = e->n; return 1;
    case I_DEG:
        if (s->v[e->d].tip == T_YOK) { neden = "tanimsiz degisken"; return 0; }
        *v = s->v[e->d]; return 1;
    case I_TEKLI:
        if (!ifade_hesapla(e->sol, s, &a)) return 0;
        if (e->op == OP_EKSI && a.tip == T_INT) { v->tip = T_INT; v->n = -a.n; return 1; }
        if (e->op == '!' && a.tip == T_BOOL) { v->tip = T_BOOL; v->n = !a.n; return 1; }
        neden = "tekli islecin tipi uymuyor"; return 0;
    case I_IKILI: break;
    }
    if (!ifade_hesapla(e->sol, s, &a)) return 0;
    if (a.tip == T_BOOL && ((e->op == OP_VE && !a.n) || (e->op == OP_VEYA && a.n) || (e->op == OP_ISE && !a.n))) {
        v->tip = T_BOOL; v->n = e->op != OP_VE; return 1;          /* sag tarafa bakmadan */
    }
    if (!ifade_hesapla(e->sag, s, &b)) return 0;
    int k = ikili_hesapla(e->op, a, b, v);
    if (k <= 0) { neden = k == 0 ? "islecin tipi uymuyor" : k == -1 ? "sifira bolme" : "tasma"; return 0; }
    return 1;
}

/* ---- turetim agaci: once sonuc satiri ayrilir, onculler altina yazilir, sonra sonuc doldurulur ---- */
static char *satirlar[4096];
static int satir_sayisi, turet;
static int satir_ayir(void) { if (satir_sayisi < 4096) satirlar[satir_sayisi] = NULL; return satir_sayisi++; }
static void satir_doldur(int i, int derinlik, const Komut *k, const Durum *once, const Durum *sonra, const char *kural, const char *not) {
    if (i >= 4096) return;
    char *buf; size_t n;
    FILE *o = open_memstream(&buf, &n);
    for (int j = 0; j < derinlik; j++) fputs("  ", o);
    fputs(SOL_ACI, o);
    if (k->tur == K_SIRA) fputs("S1; S2", o);
    else if (k->tur == K_IKEN) { fputs("while (", o); ifade_yaz(o, k->e); fputs(") {..}", o); }
    else if (k->tur == K_EGER) { fputs("if (", o); ifade_yaz(o, k->e); fputs(") {..} else {..}", o); }
    else {                                       /* tek komut, sondaki ';' olmadan */
        char *t; size_t m;
        FILE *y = open_memstream(&t, &m);
        komut_yaz(y, k, -1);
        fclose(y);
        if (m && t[m - 1] == ';') t[m - 1] = 0;
        fputs(t, o);
        free(t);
    }
    fputs(", ", o); durum_yaz(o, once); fputs(SAG_ACI " " ASAGI " ", o); durum_yaz(o, sonra);
    fprintf(o, "   (%s%s%s)", kural, not ? "; " : "", not ? not : "");
    fclose(o);
    satirlar[i] = buf;
}

/* ---- sozlesme denetimi ---- */
static int denetim;
static int kosul_dogru(const Ifade *e, const Durum *s, const char *ne, int satir) {
    Deger v;
    if (!ifade_hesapla(e, s, &v)) { hata_satiri = satir; return 0; }
    if (v.tip != T_BOOL || !v.n) { neden = ne; hata_satiri = satir; return 0; }
    return 1;
}

/* ---- komut: <S, s> asagi s'  (1 tamam, 0 hata, -1 adim siniri) ---- */
static long yakit;
static int calistir(const Komut *k, Durum *s, int d) {
    Deger v;
    Durum once;
    if (turet) once = *s;
    int ben = turet ? satir_ayir() : 0;
    char not[128] = "";
    const char *kural = "";
    if (--yakit < 0) return -1;
    switch (k->tur) {
    case K_ATLA: kural = "B-ATLA"; break;
    case K_ATAMA:
        if (!ifade_hesapla(k->e, s, &v)) { hata_satiri = k->satir; return 0; }
        s->v[k->d] = v;
        kural = "B-ATAMA";
        if (turet) {
            char *buf; size_t n; FILE *o = open_memstream(&buf, &n);
            ifade_yaz(o, k->e); fputs(" " ASAGI " ", o);
            if (v.tip == T_BOOL) fputs(v.n ? "true" : "false", o); else fprintf(o, "%lld", v.n);
            fclose(o); snprintf(not, sizeof not, "%s", buf); free(buf);
        }
        break;
    case K_SIRA: {
        int r = calistir(k->k1, s, d + 1);
        if (r <= 0) return r;
        if ((r = calistir(k->k2, s, d + 1)) <= 0) return r;
        kural = "B-SIRA";
        break;
    }
    case K_EGER: {
        if (!ifade_hesapla(k->e, s, &v)) { hata_satiri = k->satir; return 0; }
        if (v.tip != T_BOOL) { neden = "kosul mantik degil"; hata_satiri = k->satir; return 0; }
        int r = calistir(v.n ? k->k1 : k->k2, s, d + 1);
        if (r <= 0) return r;
        kural = v.n ? "B-EGER-D" : "B-EGER-Y";
        break;
    }
    case K_IKEN:
        if (denetim && k->degismez && !kosul_dogru(k->degismez, s, "dongu degismezi bozuldu", k->satir)) return 0;
        if (!ifade_hesapla(k->e, s, &v)) { hata_satiri = k->satir; return 0; }
        if (v.tip != T_BOOL) { neden = "kosul mantik degil"; hata_satiri = k->satir; return 0; }
        if (v.n && !turet) {             /* agac yazilmiyorsa ayni kural dongu olarak: yigin derinlesmez */
            for (;;) {
                int r = calistir(k->k1, s, d + 1);
                if (r <= 0) return r;
                if (--yakit < 0) return -1;
                if (denetim && k->degismez && !kosul_dogru(k->degismez, s, "dongu degismezi bozuldu", k->satir)) return 0;
                if (!ifade_hesapla(k->e, s, &v)) { hata_satiri = k->satir; return 0; }
                if (v.tip != T_BOOL) { neden = "kosul mantik degil"; hata_satiri = k->satir; return 0; }
                if (!v.n) break;
            }
            kural = "B-IKEN-D";
        } else if (v.n) {                /* B-IKEN-D: govde, sonra ayni dongu yeni durumda */
            int r = calistir(k->k1, s, d + 1);
            if (r <= 0) return r;
            if ((r = calistir(k, s, d + 1)) <= 0) return r;
            kural = "B-IKEN-D";
        } else kural = "B-IKEN-Y";
        break;
    case K_DOGRULA:
        if (!kosul_dogru(k->e, s, "assert yanlis", k->satir)) return 0;
        kural = "B-DOGRULA";
        break;
    }
    if (turet) satir_doldur(ben, d, k, &once, s, kural, not[0] ? not : NULL);
    return 1;
}

int buyuk_calistir(Durum *s, int turetim, int denetle, long sinir) {
    turet = turetim; denetim = denetle; yakit = sinir; satir_sayisi = 0;
    if (denetim && P.on && !kosul_dogru(P.on, s, "on kosul saglanmiyor", 0)) return 3;
    int r = calistir(P.govde, s, 0);
    if (r == 1 && denetim && P.son && !kosul_dogru(P.son, s, "son kosul bozuldu", 0)) r = 0;
    if (turet) {
        for (int i = 0; i < satir_sayisi && i < 4096; i++) if (satirlar[i]) { printf("%s\n", satirlar[i]); free(satirlar[i]); }
    }
    return r == 1 ? 0 : r == 0 ? 1 : 2;
}
const char *buyuk_neden(void) { return neden; }
int buyuk_satir(void) { return hata_satiri; }

/* ---- girdi degiskenleri: girisinde canli olanlar (Ders 16.5'in AST uzerindeki hali) ---- */
typedef unsigned long long Kume;
static Kume fv(const Ifade *e) {
    if (!e) return 0;
    switch (e->tur) {
    case I_DEG: return 1ULL << e->d;
    case I_TEKLI: return fv(e->sol);
    case I_IKILI: return fv(e->sol) | fv(e->sag);
    default: return 0;
    }
}
static Kume canli(const Komut *k, Kume cikis) {
    switch (k->tur) {
    case K_ATLA: return cikis;
    case K_ATAMA: return (cikis & ~(1ULL << k->d)) | fv(k->e);
    case K_SIRA: return canli(k->k1, canli(k->k2, cikis));
    case K_EGER: return fv(k->e) | canli(k->k1, cikis) | canli(k->k2, cikis);
    case K_DOGRULA: return cikis | fv(k->e);
    case K_IKEN: {
        Kume L = cikis | fv(k->e) | fv(k->degismez), y;
        while ((y = L | canli(k->k1, L)) != L) L = y;
        return L;
    }
    }
    return cikis;
}
void girdiler(int *g) {
    Kume L = canli(P.govde, fv(P.son)) | fv(P.on);
    for (int i = 0; i < P.n; i++) g[i] = (L >> i) & 1;
}

/* ---- tara: girdileri [alt, ust] araliginda tum birlesimleriyle calistir ---- */
void tara(long long alt, long long ust, long sinir) {
    int g[64], idx[64], m = 0;
    girdiler(g);
    for (int i = 0; i < P.n; i++) if (g[i]) idx[m++] = i;
    printf("girdiler:");
    for (int i = 0; i < m; i++) printf(" %s", P.ad[idx[i]]);
    printf("  (her biri %lld..%lld)\n", alt, ust);
    long long deger[64];
    for (int i = 0; i < m; i++) deger[i] = P.tip[idx[i]] == T_BOOL ? 0 : alt;
    long toplam = 0, atlanan = 0, gecen = 0, ihlal = 0, bitmeyen = 0;
    for (;;) {
        Durum s; memset(&s, 0, sizeof s);
        for (int i = 0; i < m; i++) { s.v[idx[i]].tip = P.tip[idx[i]] == T_BOOL ? T_BOOL : T_INT; s.v[idx[i]].n = deger[i]; }
        Durum giris = s;
        int r = buyuk_calistir(&s, 0, 1, sinir);
        toplam++;
        if (r == 3) atlanan++;
        else if (r == 0) gecen++;
        else if (r == 2) bitmeyen++;
        else {
            if (ihlal++ < 3) {
                printf("  ihlal: girdi "); durum_yaz(stdout, &giris);
                printf(" -> %s", neden);
                if (hata_satiri) printf(" (satir %d)", hata_satiri);
                printf(", o anki durum "); durum_yaz(stdout, &s); printf("\n");
            }
        }
        int i = 0;                                 /* sonraki birlesim (sayac gibi) */
        for (; i < m; i++) {
            long long tavan = P.tip[idx[i]] == T_BOOL ? 1 : ust;
            if (deger[i] < tavan) { deger[i]++; break; }
            deger[i] = P.tip[idx[i]] == T_BOOL ? 0 : alt;
        }
        if (i == m) break;
    }
    printf("%ld girdi: %ld on kosulu saglamiyor, %ld gecti, %ld ihlal, %ld sinirda bitmedi\n",
           toplam, atlanan, gecen, ihlal, bitmeyen);
}
```

</details>

<details>
<summary>gosterim.c</summary>

```c
/* gosterim.c: gosterimsel semantik (Ders 17.8). Bir komutun anlami durumdan duruma kismi bir fonksiyondur:
     [[x = e]] s = s[x := A[[e]] s]      [[S1; S2]] = [[S2]] o [[S1]]
     [[if b S1 S2]] s = B[[b]] s ? [[S1]] s : [[S2]] s
     [[while b S]] = lfp F,   F(g) s = B[[b]] s ? g([[S]] s) : s
   Sonlu bir durum uzayinda (her degisken [alt, ust] araliginda) her anlam bir tablo olarak hesaplanir;
   donguler icin Kleene yinelemesi: g0 = tanimsiz (alt eleman), g(k+1) = F(gk), sabit noktaya kadar. */
#include <stdlib.h>
#include <string.h>
#include "kucuk.h"

enum { ALT = -1, HATA = -2 };        /* ALT: tanimsiz (sonlanmiyor), HATA: aralik disi, sifira bolme, assert */
static long long alt_s, ust_s;
static int N, genislik[64];

static int boyut(int i) { return P.tip[i] == T_BOOL ? 2 : (int)(ust_s - alt_s + 1); }
static void coz(int no, Durum *s) {               /* tablo indeksi -> durum */
    for (int i = 0; i < P.n; i++) {
        int b = boyut(i);
        s->v[i].tip = P.tip[i] == T_BOOL ? T_BOOL : T_INT;
        s->v[i].n = (P.tip[i] == T_BOOL ? 0 : alt_s) + no % b;
        no /= b;
    }
}
static int kodla(const Durum *s) {                /* durum -> tablo indeksi (aralik disindaysa HATA) */
    int no = 0, carpan = 1;
    for (int i = 0; i < P.n; i++) {
        long long t = s->v[i].n - (P.tip[i] == T_BOOL ? 0 : alt_s);
        if (t < 0 || t >= boyut(i)) return HATA;
        no += (int)t * carpan;
        carpan *= boyut(i);
    }
    return no;
}
static int kosul(const Ifade *e, int no) {        /* 1 dogru, 0 yanlis, -1 hata */
    Durum s; Deger v;
    coz(no, &s);
    if (!ifade_hesapla(e, &s, &v) || v.tip != T_BOOL) return -1;
    return (int)v.n;
}
static int uygula(const int *f, int x) { return x < 0 ? x : f[x]; }   /* ALT ve HATA yayilir */

static int *anlam(const Komut *k) {
    int *f = malloc(N * sizeof *f);
    switch (k->tur) {
    case K_ATLA: for (int i = 0; i < N; i++) f[i] = i; break;
    case K_ATAMA:
        for (int i = 0; i < N; i++) {
            Durum s; Deger v;
            coz(i, &s);
            if (!ifade_hesapla(k->e, &s, &v)) { f[i] = HATA; continue; }
            s.v[k->d] = v;
            f[i] = kodla(&s);
        }
        break;
    case K_SIRA: {
        int *a = anlam(k->k1), *b = anlam(k->k2);
        for (int i = 0; i < N; i++) f[i] = uygula(b, a[i]);
        free(a); free(b);
        break;
    }
    case K_EGER: {
        int *a = anlam(k->k1), *b = anlam(k->k2);
        for (int i = 0; i < N; i++) { int c = kosul(k->e, i); f[i] = c < 0 ? HATA : c ? a[i] : b[i]; }
        free(a); free(b);
        break;
    }
    case K_DOGRULA:
        for (int i = 0; i < N; i++) f[i] = kosul(k->e, i) == 1 ? i : HATA;
        break;
    case K_IKEN: {
        int *govde = anlam(k->k1), *y = malloc(N * sizeof *y);
        for (int i = 0; i < N; i++) f[i] = ALT;                       /* g0: her yerde tanimsiz */
        printf("dongu (satir %d), Kleene yinelemesi:\n", k->satir);
        for (int tur = 1;; tur++) {
            int tanimli = 0, degisen = 0;
            for (int i = 0; i < N; i++) {                             /* y = F(f) */
                int c = kosul(k->e, i);
                y[i] = c < 0 ? HATA : c ? uygula(f, govde[i]) : i;
                tanimli += y[i] != ALT;
                degisen += y[i] != f[i];
            }
            printf("  F^%-3d(alt): %4d / %d durumda tanimli\n", tur, tanimli, N);
            memcpy(f, y, N * sizeof *f);
            if (!degisen) { printf("  F^%d = F^%d: en kucuk sabit nokta bulundu\n", tur, tur - 1); break; }
        }
        free(govde); free(y);
        break;
    }
    }
    return f;
}

void gosterim(long long alt, long long ust) {
    alt_s = alt; ust_s = ust;
    double n = 1;
    for (int i = 0; i < P.n; i++) n *= boyut(i);
    if (n > 4e6) { printf("durum uzayi cok buyuk (%.0f)\n", n); return; }
    N = (int)n;
    (void)genislik;
    printf("durum uzayi: %d degisken, %d durum\n", P.n, N);
    int *f = anlam(P.govde);
    int sonlanan = 0, alt_say = 0, hata = 0, uyusan = 0;
    for (int i = 0; i < N; i++) {
        if (f[i] == ALT) alt_say++; else if (f[i] == HATA) hata++; else sonlanan++;
        Durum s, t;                                                    /* islemsel semantikle karsilastir */
        coz(i, &s);
        int r = buyuk_calistir(&s, 0, 0, 100000);
        int beklenen = r == 2 ? ALT : r == 1 ? HATA : kodla(&s);
        if (beklenen == f[i]) uyusan++;
        else if (uyusan == i) {
            coz(i, &t);
            printf("  uyusmazlik: "); durum_yaz(stdout, &t); printf("\n");
        }
    }
    printf("[[program]]: %d durumda sonlaniyor, %d durumda tanimsiz (sonlanmiyor), %d durumda hata\n",
           sonlanan, alt_say, hata);
    printf("buyuk adim yorumlayicisiyla %d/%d durumda ayni sonuc\n", uyusan, N);
    int gosterilen = 0;
    for (int i = 0; i < N && gosterilen < 4; i++) {
        if (f[i] != ALT) continue;
        Durum s; coz(i, &s);
        printf("  ornek tanimsiz: "); durum_yaz(stdout, &s); printf("\n");
        gosterilen++;
    }
    free(f);
}
```

</details>

<details>
<summary>wp.c</summary>

```c
/* wp.c: en zayif on kosul (Dijkstra) ve dogrulama kosulu (VC) ureteci (Ders 17.10).
   Programdan mantik formulleri uretir: kendisi de bir kod uretici. Formuller SMT-LIB'e cevrilip Z3'e sorulur:
   "VC'nin degili karsilanabilir mi?"  unsat: VC her durumda dogru;  sat: karsi ornek var. */
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include "kucuk.h"

/* ---- yerine koyma: e[x := r]  (ifadelerde baglayici yok, yakalama olmaz) ---- */
static Ifade *yerine(Ifade *e, int x, Ifade *r) {
    switch (e->tur) {
    case I_DEG: return e->d == x ? r : e;
    case I_TEKLI: { Ifade *a = yerine(e->sol, x, r); return a == e->sol ? e : tekli(e->op, a); }
    case I_IKILI: {
        Ifade *a = yerine(e->sol, x, r), *b = yerine(e->sag, x, r);
        return a == e->sol && b == e->sag ? e : ikili(e->op, a, b);
    }
    default: return e;
    }
}

/* ---- sadelestirme: true/false ile mantik, sabitlerle aritmetik ---- */
static int dogru(const Ifade *e) { return e->tur == I_MANTIK && e->n; }
static int yanlis(const Ifade *e) { return e->tur == I_MANTIK && !e->n; }
static Ifade *ve(Ifade *a, Ifade *b) {
    if (dogru(a)) return b;
    if (dogru(b) || yanlis(a)) return a;
    if (yanlis(b)) return b;
    return ikili(OP_VE, a, b);
}
static Ifade *ise(Ifade *a, Ifade *b) {
    if (dogru(a)) return b;
    if (yanlis(a) || dogru(b)) return mantik(1);
    return ikili(OP_ISE, a, b);
}
static Ifade *degil(Ifade *a) {
    if (a->tur == I_MANTIK) return mantik(!a->n);
    if (a->tur == I_TEKLI && a->op == '!') return a->sol;
    return tekli('!', a);
}
static Ifade *sade(Ifade *e) {
    if (e->tur == I_TEKLI) {
        Ifade *a = sade(e->sol);
        if (e->op == '!') return degil(a);
        if (a->tur == I_SAYI) return sayi(-a->n);
        return a == e->sol ? e : tekli(e->op, a);
    }
    if (e->tur != I_IKILI) return e;
    Ifade *a = sade(e->sol), *b = sade(e->sag);
    if (e->op == OP_VE) return ve(a, b);
    if (e->op == OP_ISE) return ise(a, b);
    if (e->op == OP_VEYA) {
        if (dogru(a) || dogru(b)) return mantik(1);
        if (yanlis(a)) return b;
        if (yanlis(b)) return a;
    }
    if ((a->tur == I_SAYI || a->tur == I_MANTIK) && (b->tur == I_SAYI || b->tur == I_MANTIK)) {
        Deger x = {a->tur == I_SAYI ? T_INT : T_BOOL, a->n}, y = {b->tur == I_SAYI ? T_INT : T_BOOL, b->n}, r;
        if (ikili_hesapla(e->op, x, y, &r) == 1) return r.tip == T_INT ? sayi(r.n) : mantik((int)r.n);
    }
    if (e->op == '+' && b->tur == I_SAYI && b->n == 0) return a;
    if (e->op == '+' && a->tur == I_SAYI && a->n == 0) return b;
    if (e->op == '-' && b->tur == I_SAYI && b->n == 0) return a;
    if (e->op == '*' && b->tur == I_SAYI && b->n == 1) return a;
    if (e->op == '*' && a->tur == I_SAYI && a->n == 1) return b;
    return a == e->sol && b == e->sag ? e : ikili(e->op, a, b);
}

/* ---- tanimli(e): e hesaplanirken sifira bolme olmaz (kisa devreye uygun) ---- */
static Ifade *tanimli(Ifade *e) {
    switch (e->tur) {
    case I_TEKLI: return tanimli(e->sol);
    case I_IKILI: break;
    default: return mantik(1);
    }
    Ifade *a = tanimli(e->sol), *b = tanimli(e->sag);
    switch (e->op) {
    case OP_VE: case OP_ISE: return ve(a, ise(e->sol, b));
    case OP_VEYA: return ve(a, ise(degil(e->sol), b));
    case '/': case '%': return ve(ve(a, b), ikili(OP_FARK, e->sag, sayi(0)));
    default: return ve(a, b);
    }
}

/* ---- wp(S, Q) ve donguler icin yan kosullar ---- */
typedef struct { char ad[96]; Ifade *f; } VC;
static VC vcler[256];
static int vc_sayisi;
static void vc_ekle(const char *ad, int satir, Ifade *f) {
    f = sade(f);
    if (vc_sayisi == 256 || dogru(f)) return;            /* sadelesince 'true' kalan VC yazilmaz */
    snprintf(vcler[vc_sayisi].ad, sizeof vcler[0].ad, "%s (satir %d)", ad, satir);
    vcler[vc_sayisi++].f = f;
}

static Ifade *wp(const Komut *k, Ifade *Q) {
    switch (k->tur) {
    case K_ATLA: return Q;                                                /* wp(skip, Q) = Q */
    case K_ATAMA: return ve(tanimli(k->e), yerine(Q, k->d, k->e));        /* wp(x = e, Q) = Q[x := e] */
    case K_SIRA: return wp(k->k1, wp(k->k2, Q));                          /* wp(S1; S2, Q) = wp(S1, wp(S2, Q)) */
    case K_EGER:                                                          /* (b ==> wp(S1,Q)) && (!b ==> wp(S2,Q)) */
        return ve(tanimli(k->e), ve(ise(k->e, wp(k->k1, Q)), ise(degil(k->e), wp(k->k2, Q))));
    case K_DOGRULA: return ve(tanimli(k->e), ve(k->e, Q));
    case K_IKEN: {
        Ifade *I = k->degismez;
        if (!I) { printf("uyari: satir %d'deki dongunun degismezi yok, 'true' alindi\n", k->satir); I = mantik(1); }
        vc_ekle("degismez korunur", k->satir, ise(ve(I, k->e), wp(k->k1, I)));   /* {I && b} S {I} */
        vc_ekle("cikista son kosul", k->satir, ise(ve(I, degil(k->e)), Q));     /* I && !b ==> Q */
        vc_ekle("kosul tanimli", k->satir, ise(I, tanimli(k->e)));
        return I;                                                         /* girerken I dogru olmali */
    }
    }
    return Q;
}

/* ---- SMT-LIB ciktisi ---- */
static void smt_yaz(FILE *o, const Ifade *e) {
    switch (e->tur) {
    case I_SAYI: if (e->n < 0) fprintf(o, "(- %lld)", -e->n); else fprintf(o, "%lld", e->n); return;
    case I_MANTIK: fputs(e->n ? "true" : "false", o); return;
    case I_DEG: fputs(P.ad[e->d], o); return;
    case I_TEKLI: fputs(e->op == '!' ? "(not " : "(- ", o); smt_yaz(o, e->sol); fputc(')', o); return;
    case I_IKILI: break;
    }
    const char *op;
    switch (e->op) {
    case '/': op = "cdiv"; break;  case '%': op = "cmod"; break;
    case OP_KE: op = "<="; break;  case OP_BE: op = ">="; break;
    case OP_ESIT: op = "="; break; case OP_VE: op = "and"; break;
    case OP_VEYA: op = "or"; break; case OP_ISE: op = "=>"; break;
    case OP_FARK: fputs("(not (= ", o); smt_yaz(o, e->sol); fputc(' ', o); smt_yaz(o, e->sag); fputs("))", o); return;
    default: op = op_adi(e->op);
    }
    fprintf(o, "(%s ", op); smt_yaz(o, e->sol); fputc(' ', o); smt_yaz(o, e->sag); fputc(')', o);
}
static void smt_bas(FILE *o) {
    fputs("(define-fun cdiv ((a Int) (b Int)) Int (ite (>= a 0) (div a b) (- (div (- a) b))))   ; C: sifira dogru\n", o);
    fputs("(define-fun cmod ((a Int) (b Int)) Int (- a (* b (cdiv a b))))\n", o);
    for (int i = 0; i < P.n; i++) fprintf(o, "(declare-const %s %s)\n", P.ad[i], P.tip[i] == T_BOOL ? "Bool" : "Int");
}

/* z3'un "sat ((x 3) (y (- 1)))" cevabini "x = 3, y = -1" bicimine cevirir */
static void model_yaz(const char *s) {
    const char *p = strchr(s, '(');
    if (!p) return;
    p++;
    int ilk = 1;
    while ((p = strchr(p, '('))) {
        p++;
        char ad[64], deg[64]; int n = 0;
        while (*p == ' ') p++;
        while (*p && *p != ' ' && n < 63) ad[n++] = *p++;
        ad[n] = 0;
        while (*p == ' ') p++;
        n = 0;
        if (*p == '(') {                                     /* (- 1) */
            p++;
            while (*p && *p != ')') { if (*p != ' ' && n < 63) deg[n++] = *p; p++; }
            p++;
        } else while (*p && *p != ')' && n < 63) deg[n++] = *p++;
        deg[n] = 0;
        while (*p && *p != ')') p++;
        if (*p) p++;
        printf("%s%s = %s", ilk ? "" : ", ", ad, deg);
        ilk = 0;
    }
}

static int z3_sor(const Ifade *vc) {
    char yol[256];
    const char *t = getenv("TMPDIR");
    snprintf(yol, sizeof yol, "%s/kucuk_vc_XXXXXX", t ? t : "/tmp");
    int fd = mkstemp(yol);
    FILE *o = fdopen(fd, "w");
    smt_bas(o);
    fputs("(assert (not ", o); smt_yaz(o, vc); fputs("))\n(check-sat)\n(get-value (", o);
    for (int i = 0; i < P.n; i++) fprintf(o, "%s ", P.ad[i]);
    fputs("))\n", o);
    fclose(o);
    char komut[300];
    snprintf(komut, sizeof komut, "z3 -T:10 %s 2>&1", yol);
    FILE *z = popen(komut, "r");
    char cevap[4096] = "", satir[1024];
    while (fgets(satir, sizeof satir, z)) if (strlen(cevap) + strlen(satir) < sizeof cevap) strcat(cevap, satir);
    pclose(z);
    unlink(yol);
    for (char *q = cevap; *q; q++) if (*q == '\n') *q = ' ';
    if (!strncmp(cevap, "unsat", 5)) { printf("gecerli\n"); return 1; }
    if (!strncmp(cevap, "sat", 3)) { printf("GECERSIZ, karsi ornek: "); model_yaz(cevap + 3); printf("\n"); return 0; }
    printf("bilinmiyor (%s)\n", cevap);
    return 0;
}

int vc_uret(int smt, int z3) {
    vc_sayisi = 0;
    Ifade *Q = P.son ? P.son : mantik(1);
    Ifade *on = P.on ? P.on : mantik(1);
    Ifade *ana = wp(P.govde, Q);
    VC giris = {"", sade(ise(on, ana))};
    snprintf(giris.ad, sizeof giris.ad, "on kosul ==> wp(govde, son kosul)");
    memmove(vcler + 1, vcler, vc_sayisi * sizeof vcler[0]);       /* ana VC en basa */
    vcler[0] = giris;
    vc_sayisi++;
    int gecerli = 0;
    if (smt) { smt_bas(stdout); printf("\n"); }
    for (int i = 0; i < vc_sayisi; i++) {
        if (smt) {
            printf("; VC%d: %s\n(push)\n(assert (not ", i + 1, vcler[i].ad);
            smt_yaz(stdout, vcler[i].f);
            printf("))\n(check-sat)\n(pop)\n");
            continue;
        }
        if (z3 == 2) printf("  VC%d %-36s ", i + 1, vcler[i].ad);   /* kisa: formulsuz */
        else {
            printf("VC%d %s:\n    ", i + 1, vcler[i].ad);
            ifade_yaz(stdout, vcler[i].f);
            printf("\n");
        }
        if (z3) { if (z3 != 2) printf("    z3: "); gecerli += z3_sor(vcler[i].f); }
    }
    if (z3) printf("%s%d/%d VC gecerli: program %s\n", z3 == 2 ? "  " : "", gecerli, vc_sayisi,
                   gecerli == vc_sayisi ? "sozlesmesine uyuyor" : "kanitlanamadi");
    return gecerli == vc_sayisi;
}
```

</details>

<details>
<summary>aralik.c</summary>

```c
/* aralik.c: aralik alaninda soyut yorumlama (Ders 17.19).
   Somut durum kumeleri yerine her degisken icin bir [alt, ust] araligi tutulur (Cousot & Cousot, 1977).
   Galois baglantisi: alfa(kume) = [min, max], gama([a, b]) = {x | a <= x <= b}.
   Donguler: X = giris |_| govde(X ve kosul) denkleminin sabit noktasi; sonsuz artan zincirler genisletmeyle
   (widening) kesilir, ardindan daraltma (narrowing) kaybedilen kesinligin bir kismini geri alir. */
#include <limits.h>
#include <stdlib.h>
#include <string.h>
#include "kucuk.h"

/* ---- aralik: lo > hi ise bos; LLONG_MIN/LLONG_MAX sonsuz ---- */
#define EKSI_SONSUZ LLONG_MIN
#define ARTI_SONSUZ LLONG_MAX
typedef struct { long long lo, hi; } Aralik;
typedef struct { int ulasilmaz; Aralik v[64]; } ADurum;

static const Aralik UST = {EKSI_SONSUZ, ARTI_SONSUZ};
static int bos(Aralik a) { return a.lo > a.hi; }
static Aralik aralik(long long lo, long long hi) { Aralik a = {lo, hi}; return a; }
static long long en_az(long long a, long long b) { return a < b ? a : b; }
static long long en_cok(long long a, long long b) { return a > b ? a : b; }
static Aralik birlesim(Aralik a, Aralik b) {
    if (bos(a)) return b;
    if (bos(b)) return a;
    return aralik(en_az(a.lo, b.lo), en_cok(a.hi, b.hi));
}
static Aralik kesisim(Aralik a, Aralik b) { return aralik(en_cok(a.lo, b.lo), en_az(a.hi, b.hi)); }

/* sinirlarla doygun aritmetik: sonsuz + sonlu = sonsuz */
static long long topla_s(long long a, long long b) {
    if (a == EKSI_SONSUZ || b == EKSI_SONSUZ) return EKSI_SONSUZ;
    if (a == ARTI_SONSUZ || b == ARTI_SONSUZ) return ARTI_SONSUZ;
    long long r;
    if (__builtin_add_overflow(a, b, &r)) return a > 0 ? ARTI_SONSUZ : EKSI_SONSUZ;
    return r;
}
static long long eksi_s(long long a) { return a == EKSI_SONSUZ ? ARTI_SONSUZ : a == ARTI_SONSUZ ? EKSI_SONSUZ : -a; }
static long long carp_s(long long a, long long b) {
    if (a == 0 || b == 0) return 0;
    int isaret = (a < 0) != (b < 0);
    if (a == EKSI_SONSUZ || a == ARTI_SONSUZ || b == EKSI_SONSUZ || b == ARTI_SONSUZ) return isaret ? EKSI_SONSUZ : ARTI_SONSUZ;
    long long r;
    if (__builtin_mul_overflow(a, b, &r)) return isaret ? EKSI_SONSUZ : ARTI_SONSUZ;
    return r;
}
static void sinir_yaz(FILE *o, long long x) {
    if (x == EKSI_SONSUZ) fputs("-inf", o); else if (x == ARTI_SONSUZ) fputs("+inf", o); else fprintf(o, "%lld", x);
}
static void aralik_yaz(FILE *o, Aralik a) {
    if (bos(a)) { fputs("bos", o); return; }
    if (a.lo == a.hi) { sinir_yaz(o, a.lo); return; }
    fputc('[', o); sinir_yaz(o, a.lo); fputs(", ", o); sinir_yaz(o, a.hi); fputc(']', o);
}
static void adurum_yaz(FILE *o, const ADurum *s) {
    if (s->ulasilmaz) { fputs("ulasilmaz", o); return; }
    fputc('{', o);
    for (int i = 0; i < P.n; i++) {
        fprintf(o, "%s%s=", i ? ", " : "", P.ad[i]);
        if (P.tip[i] == T_BOOL) {
            Aralik a = s->v[i];
            fputs(a.lo == a.hi ? (a.lo ? "true" : "false") : "true|false", o);
        } else aralik_yaz(o, s->v[i]);
    }
    fputc('}', o);
}

/* ---- soyut islemler ---- */
static int sessiz;                        /* donguler yakinsarken uyari basma */
static Aralik soyut_hesapla(const Ifade *e, const ADurum *s);
static Aralik ikili_soyut(int op, Aralik a, Aralik b, int satir) {
    if (bos(a) || bos(b)) return aralik(1, 0);
    switch (op) {
    case '+': return aralik(topla_s(a.lo, b.lo), topla_s(a.hi, b.hi));
    case '-': return aralik(topla_s(a.lo, eksi_s(b.hi)), topla_s(a.hi, eksi_s(b.lo)));
    case '*': {
        long long k[4] = {carp_s(a.lo, b.lo), carp_s(a.lo, b.hi), carp_s(a.hi, b.lo), carp_s(a.hi, b.hi)};
        Aralik r = aralik(k[0], k[0]);
        for (int i = 1; i < 4; i++) r = birlesim(r, aralik(k[i], k[i]));
        return r;
    }
    case '/': case '%':
        if (b.lo <= 0 && 0 <= b.hi) {
            if (!sessiz) {
                printf("satir %d: sifira bolme %s (bolen ", satir, b.lo == 0 && b.hi == 0 ? "KESIN" : "olabilir");
                aralik_yaz(stdout, b); printf(")\n");
            }
            if (b.lo == 0 && b.hi == 0) return aralik(1, 0);
            if (b.lo == 0) b.lo = 1; else if (b.hi == 0) b.hi = -1;
            else return op == '/' ? UST : aralik(topla_s(eksi_s(en_cok(eksi_s(b.lo), b.hi)), 1), topla_s(en_cok(eksi_s(b.lo), b.hi), -1));
        }
        if (op == '%') {                   /* |a % b| < |b|, isaret a'nin isareti */
            long long m = topla_s(en_cok(eksi_s(b.lo), b.hi), -1);
            Aralik r = aralik(a.lo < 0 ? eksi_s(m) : 0, a.hi > 0 ? m : 0);
            return a.lo >= 0 ? kesisim(r, aralik(0, a.hi)) : r;
        }
        {   /* bolen sifir icermiyor: kose degerleri (sonsuz / sonlu = sonsuz) */
            long long k[4]; int n = 0;
            long long xs[2] = {a.lo, a.hi}, ys[2] = {b.lo, b.hi};
            for (int i = 0; i < 2; i++)
                for (int j = 0; j < 2; j++) {
                    long long x = xs[i], y = ys[j];
                    if (y == ARTI_SONSUZ || y == EKSI_SONSUZ) k[n++] = 0;
                    else if (x == ARTI_SONSUZ || x == EKSI_SONSUZ) k[n++] = ((x > 0) == (y > 0)) ? ARTI_SONSUZ : EKSI_SONSUZ;
                    else k[n++] = x / y;
                }
            Aralik r = aralik(k[0], k[0]);
            for (int i = 1; i < n; i++) r = birlesim(r, aralik(k[i], k[i]));
            return r;
        }
    }
    return UST;
}
/* mantik degerleri [0,0] yanlis, [1,1] dogru, [0,1] bilinmiyor */
static Aralik karsilastir(int op, Aralik a, Aralik b) {
    if (bos(a) || bos(b)) return aralik(1, 0);
    int kesin_d, kesin_y;
    switch (op) {
    case '<': kesin_d = a.hi < b.lo; kesin_y = a.lo >= b.hi; break;
    case OP_KE: kesin_d = a.hi <= b.lo; kesin_y = a.lo > b.hi; break;
    case '>': kesin_d = a.lo > b.hi; kesin_y = a.hi <= b.lo; break;
    case OP_BE: kesin_d = a.lo >= b.hi; kesin_y = a.hi < b.lo; break;
    case OP_ESIT: kesin_d = a.lo == a.hi && b.lo == b.hi && a.lo == b.lo; kesin_y = bos(kesisim(a, b)); break;
    default: kesin_d = bos(kesisim(a, b)); kesin_y = a.lo == a.hi && b.lo == b.hi && a.lo == b.lo; break;
    }
    return kesin_d ? aralik(1, 1) : kesin_y ? aralik(0, 0) : aralik(0, 1);
}
static Aralik soyut_hesapla(const Ifade *e, const ADurum *s) {
    switch (e->tur) {
    case I_SAYI: case I_MANTIK: return aralik(e->n, e->n);
    case I_DEG: return s->v[e->d];
    case I_TEKLI: {
        Aralik a = soyut_hesapla(e->sol, s);
        if (bos(a)) return a;
        return e->op == '!' ? aralik(1 - a.hi, 1 - a.lo) : aralik(eksi_s(a.hi), eksi_s(a.lo));
    }
    case I_IKILI: break;
    }
    Aralik a = soyut_hesapla(e->sol, s);
    switch (e->op) {
    case OP_VE: case OP_VEYA: case OP_ISE: {
        Aralik b = soyut_hesapla(e->sag, s);
        if (e->op == OP_ISE) a = aralik(1 - a.hi, 1 - a.lo);
        if (e->op == OP_VE) return aralik(en_az(a.lo, b.lo), en_az(a.hi, b.hi));
        return aralik(en_cok(a.lo, b.lo), en_cok(a.hi, b.hi));
    }
    case '<': case '>': case OP_KE: case OP_BE: case OP_ESIT: case OP_FARK:
        return karsilastir(e->op, a, soyut_hesapla(e->sag, s));
    default: return ikili_soyut(e->op, a, soyut_hesapla(e->sag, s), e->satir);
    }
}

/* ---- birlesim ve genisletme ---- */
static ADurum adurum_birlesim(ADurum a, const ADurum *b) {
    if (b->ulasilmaz) return a;
    if (a.ulasilmaz) return *b;
    for (int i = 0; i < P.n; i++) a.v[i] = birlesim(a.v[i], b->v[i]);
    return a;
}
static ADurum genislet(const ADurum *x, const ADurum *y) {       /* x V y: artan sinir sonsuza atlar */
    if (x->ulasilmaz) return *y;
    if (y->ulasilmaz) return *x;
    ADurum r = *y;
    for (int i = 0; i < P.n; i++) {
        r.v[i].lo = y->v[i].lo < x->v[i].lo ? EKSI_SONSUZ : x->v[i].lo;
        r.v[i].hi = y->v[i].hi > x->v[i].hi ? ARTI_SONSUZ : x->v[i].hi;
    }
    return r;
}
static ADurum daralt(const ADurum *x, const ADurum *y) {         /* x A y: yalniz sonsuz sinirlari iyilestir */
    if (x->ulasilmaz || y->ulasilmaz) return *y;
    ADurum r = *x;
    for (int i = 0; i < P.n; i++) {
        if (x->v[i].lo == EKSI_SONSUZ) r.v[i].lo = y->v[i].lo;
        if (x->v[i].hi == ARTI_SONSUZ) r.v[i].hi = y->v[i].hi;
    }
    return r;
}
static int esit(const ADurum *a, const ADurum *b) {
    if (a->ulasilmaz || b->ulasilmaz) return a->ulasilmaz == b->ulasilmaz;
    for (int i = 0; i < P.n; i++) if (a->v[i].lo != b->v[i].lo || a->v[i].hi != b->v[i].hi) return 0;
    return 1;
}

/* ---- kosula gore suzme: s'den, kosulu 'deger' yapan durumlari birak ---- */
static int ters(int op) {
    switch (op) {
    case '<': return OP_BE; case OP_BE: return '<'; case '>': return OP_KE; case OP_KE: return '>';
    case OP_ESIT: return OP_FARK; default: return OP_ESIT;
    }
}
static int cevir(int op) {               /* a op b  ==  b cevir(op) a */
    switch (op) { case '<': return '>'; case '>': return '<'; case OP_KE: return OP_BE; case OP_BE: return OP_KE; default: return op; }
}
static ADurum suz_(ADurum s, const Ifade *e, int deger);
static void degisken_suz(ADurum *s, int d, int op, Aralik b) {
    Aralik *x = &s->v[d];
    switch (op) {
    case '<': x->hi = en_az(x->hi, topla_s(b.hi, -1)); break;
    case OP_KE: x->hi = en_az(x->hi, b.hi); break;
    case '>': x->lo = en_cok(x->lo, topla_s(b.lo, 1)); break;
    case OP_BE: x->lo = en_cok(x->lo, b.lo); break;
    case OP_ESIT: *x = kesisim(*x, b); break;
    case OP_FARK:
        if (b.lo == b.hi) { if (x->lo == b.lo) x->lo++; else if (x->hi == b.lo) x->hi--; }
        break;
    }
    if (bos(*x)) s->ulasilmaz = 1;
}
static ADurum suz(ADurum s, const Ifade *e, int deger) {
    if (s.ulasilmaz) return s;
    sessiz++;
    ADurum r = suz_(s, e, deger);
    sessiz--;
    return r;
}
static ADurum suz_(ADurum s, const Ifade *e, int deger) {
    if (s.ulasilmaz) return s;
    if (e->tur == I_TEKLI && e->op == '!') return suz_(s, e->sol, !deger);
    if (e->tur == I_IKILI && (e->op == OP_VE || e->op == OP_VEYA || e->op == OP_ISE)) {
        /* a && b:  dogru = a ve b dogru;   yanlis = a yanlis  |_|  a dogru ve b yanlis
           a || b:  yanlis = ikisi yanlis;   dogru = a dogru  |_|  a yanlis ve b dogru
           a ==> b  =  !a || b */
        int kisa = e->op == OP_VE ? 0 : e->op == OP_VEYA ? 1 : 0;   /* a'nin bu degeri sonucu tek basina belirler */
        int sonuc = e->op == OP_VE ? 0 : 1;                          /* ... ve o zaman sonuc budur */
        if (deger != sonuc) return suz_(suz_(s, e->sol, !kisa), e->sag, deger);
        ADurum a = suz_(s, e->sol, kisa);
        ADurum b = suz_(suz_(s, e->sol, !kisa), e->sag, deger);
        return adurum_birlesim(a, &b);
    }
    if (e->tur == I_IKILI && (e->op == '<' || e->op == '>' || e->op == OP_KE || e->op == OP_BE || e->op == OP_ESIT || e->op == OP_FARK)) {
        int op = deger ? e->op : ters(e->op);
        Aralik a = soyut_hesapla(e->sol, &s), b = soyut_hesapla(e->sag, &s);
        if (e->sol->tur == I_DEG) degisken_suz(&s, e->sol->d, op, b);
        if (!s.ulasilmaz && e->sag->tur == I_DEG) degisken_suz(&s, e->sag->d, cevir(op), a);
        if (s.ulasilmaz) return s;
    }
    if (e->tur == I_DEG && P.tip[e->d] == T_BOOL) { s.v[e->d] = kesisim(s.v[e->d], aralik(deger, deger)); if (bos(s.v[e->d])) s.ulasilmaz = 1; return s; }
    Aralik v = soyut_hesapla(e, &s);                        /* son care: kesin ters ise ulasilmaz */
    if (v.lo == v.hi && v.lo != deger) s.ulasilmaz = 1;
    return s;
}

/* ---- komutlarin soyut anlami ---- */
static int genisletme_acik = 1, daraltma_sayisi = 1;
static void kontrol(const Ifade *e, const ADurum *s, const char *ne, int satir) {
    if (sessiz) return;
    Aralik v = s->ulasilmaz ? aralik(1, 1) : soyut_hesapla(e, s);
    printf("satir %d: %s ", satir, ne); ifade_yaz(stdout, e);
    printf(": %s\n", v.lo == 1 ? "kanitlandi" : v.hi == 0 ? "HER ZAMAN YANLIS" : "kanitlanamadi");
}
static ADurum analiz(const Komut *k, ADurum s) {
    if (s.ulasilmaz) return s;
    switch (k->tur) {
    case K_ATLA: return s;
    case K_ATAMA: { Aralik v = soyut_hesapla(k->e, &s); s.v[k->d] = v; if (bos(v)) s.ulasilmaz = 1; return s; }
    case K_SIRA: return analiz(k->k2, analiz(k->k1, s));
    case K_EGER: {
        soyut_hesapla(k->e, &s);
        ADurum a = analiz(k->k1, suz(s, k->e, 1)), b = analiz(k->k2, suz(s, k->e, 0));
        return adurum_birlesim(a, &b);
    }
    case K_DOGRULA: kontrol(k->e, &s, "assert", k->satir); return suz(s, k->e, 1);
    case K_IKEN: {
        ADurum X = s;
        int tur = 0;
        sessiz++;
        for (;;) {                                               /* X = s |_| govde(X ve kosul) */
            ADurum govde = analiz(k->k1, suz(X, k->e, 1));
            ADurum Y = adurum_birlesim(s, &govde);
            tur++;
            if ((genisletme_acik && tur > 2) || tur > 1000) Y = genislet(&X, &Y);   /* iki tur dogrudan, sonra genislet */
            if (esit(&X, &Y)) break;
            X = Y;
            if (tur == 1000 && sessiz == 1) printf("dongu (satir %d): 1000 turda yakinsamadi, genisletmeye geciliyor\n", k->satir);
        }
        ADurum genis = X;
        for (int i = 0; i < daraltma_sayisi; i++) {
            ADurum govde = analiz(k->k1, suz(X, k->e, 1));
            ADurum Y = adurum_birlesim(s, &govde);
            X = daralt(&X, &Y);
        }
        sessiz--;
        if (!sessiz) {
            printf("dongu (satir %d): %d tur", k->satir, tur);
            if (daraltma_sayisi && !esit(&genis, &X)) { printf(", genisletme sonrasi "); adurum_yaz(stdout, &genis); printf("\n   daraltma sonrasi"); }
            printf(", basinda "); adurum_yaz(stdout, &X); printf("\n");
            if (k->degismez) kontrol(k->degismez, &X, "degismez", k->satir);
            analiz(k->k1, suz(X, k->e, 1));                     /* govdeyi son haliyle bir kez daha: uyarilar */
        }
        return suz(X, k->e, 0);
    }
    }
    return s;
}

void aralik_analizi(int genisletme, int daraltma) {
    genisletme_acik = genisletme; daraltma_sayisi = daraltma;
    ADurum s; memset(&s, 0, sizeof s);
    for (int i = 0; i < P.n; i++) s.v[i] = P.tip[i] == T_BOOL ? aralik(0, 1) : UST;
    if (P.on) s = suz(s, P.on, 1);
    printf("giris: "); adurum_yaz(stdout, &s); printf("\n");
    s = analiz(P.govde, s);
    printf("cikis: "); adurum_yaz(stdout, &s); printf("\n");
    if (P.son) kontrol(P.son, &s, "ensures", P.son->satir);
}
```

</details>

<details>
<summary>main.c</summary>

```c
/* main.c: kucuk aracinin surucusu.
   kucuk [secenekler] dosya.k
     -yaz            soyut sozdizim agacindan programi yeniden yaz     -agac   ifade agaclari
     -tip            tip denetimi
     -adim [-iz]     kucuk adim semantigiyle calistir                  -buyuk [-turetim]  buyuk adim
     -denetle        calisirken requires/invariant/ensures denetle     -g x=1,y=2  baslangic durumu
     -tara=A..B      girdileri A..B araliginda tara (Hoare uclusunu sinama)
     -gosterim=A..B  gosterimsel anlam: sonlu durum uzayinda Kleene yinelemesi
     -vc  -smt  -z3  dogrulama kosullari, SMT-LIB ciktisi, Z3 ile kanit
     -aralik [-genisletme=yok] [-daraltma=N]   aralik alaninda soyut yorumlama
     -hepsi [-g ...] tip denetimi, Z3 ile dogrulama ve kucuk adim calistirma, sirayla (Ders 17.20)
     -sinir=N        adim siniri */
#include <stdlib.h>
#include <string.h>
#include "kucuk.h"

static char *dosya_oku(const char *ad) {
    FILE *f = fopen(ad, "rb");
    if (!f) { perror(ad); exit(1); }
    fseek(f, 0, SEEK_END); long n = ftell(f); rewind(f);
    char *s = malloc(n + 1);
    s[fread(s, 1, n, f)] = 0;
    fclose(f);
    return s;
}

static void komut_agaci(const Komut *k, int d) {
    for (int i = 0; i < d; i++) printf(i == d - 1 ? "+-- " : "|   ");
    switch (k->tur) {
    case K_ATLA: printf("Atla\n"); break;
    case K_ATAMA: printf("Atama %s\n", P.ad[k->d]); agac_yaz(k->e, d + 1); break;
    case K_SIRA: printf("Sira\n"); komut_agaci(k->k1, d + 1); komut_agaci(k->k2, d + 1); break;
    case K_EGER: printf("Eger\n"); agac_yaz(k->e, d + 1); komut_agaci(k->k1, d + 1); komut_agaci(k->k2, d + 1); break;
    case K_IKEN: printf("Iken\n"); agac_yaz(k->e, d + 1); komut_agaci(k->k1, d + 1); break;
    case K_DOGRULA: printf("Dogrula\n"); agac_yaz(k->e, d + 1); break;
    }
}

static void durum_kur(Durum *s, const char *g) {           /* "x=3,y=-1,b=true" */
    memset(s, 0, sizeof *s);
    while (g && *g) {
        char ad[64]; int n = 0;
        while (*g && *g != '=' && n < 63) ad[n++] = *g++;
        ad[n] = 0;
        if (*g++ != '=') { fprintf(stderr, "-g: '=' bekleniyordu\n"); exit(1); }
        int d = -1;
        for (int i = 0; i < P.n; i++) if (!strcmp(P.ad[i], ad)) d = i;
        if (d < 0) { fprintf(stderr, "-g: '%s' programda yok\n", ad); exit(1); }
        if (!strncmp(g, "true", 4)) { s->v[d].tip = T_BOOL; s->v[d].n = 1; g += 4; }
        else if (!strncmp(g, "false", 5)) { s->v[d].tip = T_BOOL; s->v[d].n = 0; g += 5; }
        else { s->v[d].tip = T_INT; s->v[d].n = strtoll(g, (char **)&g, 10); }
        if (*g == ',') g++;
    }
}

int main(int argc, char **argv) {
    const char *dosya = NULL, *g = NULL, *kip = NULL;
    int iz = 0, turetim = 0, denetle = 0, genisletme = 1, daraltma = 1;
    long sinir = 1000000;
    long long alt = 0, ust = 0;
    for (int i = 1; i < argc; i++) {
        const char *a = argv[i];
        if (!strcmp(a, "-iz")) iz = 1;
        else if (!strcmp(a, "-turetim")) { turetim = 1; kip = "-buyuk"; }
        else if (!strcmp(a, "-denetle")) denetle = 1;
        else if (!strcmp(a, "-g") && i + 1 < argc) g = argv[++i];
        else if (!strncmp(a, "-sinir=", 7)) sinir = atol(a + 7);
        else if (!strcmp(a, "-genisletme=yok")) genisletme = 0;
        else if (!strncmp(a, "-daraltma=", 10)) daraltma = atoi(a + 10);
        else if (!strncmp(a, "-tara=", 6) || !strncmp(a, "-gosterim=", 10)) {
            kip = a;
            const char *s = strchr(a, '=') + 1;
            alt = strtoll(s, (char **)&s, 10);
            if (strncmp(s, "..", 2)) { fprintf(stderr, "%s: A..B bekleniyordu\n", a); return 1; }
            ust = strtoll(s + 2, NULL, 10);
        }
        else if (a[0] == '-') kip = a;
        else dosya = a;
    }
    if (!dosya) { fprintf(stderr, "kullanim: kucuk [secenekler] dosya.k\n"); return 1; }
    ayristir(dosya_oku(dosya));
    if (!kip || !strcmp(kip, "-yaz")) {
        for (int i = 0; i < P.n; i++) if (P.tip[i]) printf("%s %s;\n", P.tip[i] == T_INT ? "int" : "bool", P.ad[i]);
        if (P.on) { printf("requires "); ifade_yaz(stdout, P.on); printf(";\n"); }
        komut_yaz(stdout, P.govde, 0);
        if (P.son) { printf("ensures "); ifade_yaz(stdout, P.son); printf(";\n"); }
    } else if (!strcmp(kip, "-agac")) komut_agaci(P.govde, 0);
    else if (!strcmp(kip, "-tip")) {
        int n = tip_denetle();
        if (n) printf("%d tip hatasi\n", n); else printf("tipler dogru\n");
        return n != 0;
    } else if (!strcmp(kip, "-adim") || !strcmp(kip, "-buyuk")) {
        Durum s;
        durum_kur(&s, g);
        if (!strcmp(kip, "-adim")) return kucuk_adim_calistir(&s, iz, sinir);
        int r = buyuk_calistir(&s, turetim, denetle, sinir);
        if (r == 0) { printf("son durum "); durum_yaz(stdout, &s); printf("\n"); }
        else if (r == 2) printf("%ld adimda bitmedi\n", sinir);
        else if (r == 3) printf("on kosul saglanmiyor\n");
        else { printf("hata: %s, durum ", buyuk_neden()); durum_yaz(stdout, &s); printf("\n"); }
        return r;
    } else if (!strncmp(kip, "-tara=", 6)) tara(alt, ust, sinir);
    else if (!strncmp(kip, "-gosterim=", 10)) gosterim(alt, ust);
    else if (!strcmp(kip, "-vc")) vc_uret(0, 0);
    else if (!strcmp(kip, "-smt")) vc_uret(1, 0);
    else if (!strcmp(kip, "-z3")) vc_uret(0, 1);
    else if (!strcmp(kip, "-aralik")) aralik_analizi(genisletme, daraltma);
    else if (!strcmp(kip, "-hepsi")) {                    /* faz projesi: uc asama */
        printf("1. tip denetimi\n");
        int n = tip_denetle();
        if (n) { printf("   %d tip hatasi: dogrulama ve calistirma yapilmadi\n", n); return 1; }
        printf("   tipler dogru\n2. dogrulama kosullari (Z3)\n");
        int kanit = vc_uret(0, 2);
        printf("3. calistirma (kucuk adim): ");
        Durum s;
        durum_kur(&s, g);
        if (P.on) {                                       /* on kosul saglanmiyorsa calistirmanin anlami yok */
            Deger v;
            if (!ifade_hesapla(P.on, &s, &v) || v.tip != T_BOOL || !v.n) { printf("girdi on kosulu saglamiyor\n"); return 1; }
        }
        int r = kucuk_adim_calistir(&s, 0, sinir);
        if (r == 0 && P.son) {
            Deger v;
            int tamam = ifade_hesapla(P.son, &s, &v) && v.tip == T_BOOL && v.n;
            printf("   son kosul bu calistirmada %s\n", tamam ? "dogru" : "YANLIS");
        }
        return r != 0 || !kanit;
    }
    else { fprintf(stderr, "bilinmeyen secenek %s\n", kip); return 1; }
    return 0;
}
```

</details>

<details>
<summary>Makefile, test.sh, capraz.sh, denklik.py</summary>

```make
CFLAGS = -std=c11 -O2 -Wall -Wextra -D_GNU_SOURCE
kucuk: main.c sozdizim.c tip.c adim.c buyuk.c gosterim.c wp.c aralik.c kucuk.h
	cc $(CFLAGS) -o kucuk main.c sozdizim.c tip.c adim.c buyuk.c gosterim.c wp.c aralik.c
```

```sh
#!/bin/sh
# test.sh: testler.txt'deki her programi -hepsi ile calistirir, ciktiyi beklenen/AD.txt ile karsilastirir.
#   ./test.sh kaydet   ciktilari beklenen/ altina yazar (elle incelendikten sonra)
cd "$(dirname "$0")"
mkdir -p beklenen
gecen=0; kalan=0
gecici=${TMPDIR:-/tmp}/kucuk_test_$$.txt
while read ad girdi; do
    ./kucuk -hepsi -g "$girdi" ornek/$ad.k > "$gecici" 2>&1
    echo "cikis kodu $?" >> "$gecici"
    if [ "$1" = kaydet ]; then cp "$gecici" beklenen/$ad.txt; continue; fi
    if cmp -s "$gecici" beklenen/$ad.txt; then gecen=$((gecen + 1))
    else kalan=$((kalan + 1)); echo "KALDI: $ad"; diff beklenen/$ad.txt "$gecici" | head -5; fi
done < testler.txt
rm -f "$gecici"
[ "$1" = kaydet ] || echo "$gecen test gecti, $kalan test kaldi"
[ "$kalan" -eq 0 ]
```

```sh
#!/bin/sh
# capraz.sh: Z3'un kanitladigi her program, kucuk bir girdi araliginin tamaminda calistirilip sozlesmesi denetlenir.
cd "$(dirname "$0")"
for ad in arttir toplam bolme carp karekok enbuyuk3 ikili_arama2 ortalama3; do
    if ./kucuk -z3 ornek/$ad.k > /dev/null; then
        printf "%-14s kanitlandi; " $ad
        ./kucuk -tara=-4..12 ornek/$ad.k | tail -1
    else
        printf "%-14s KANITLANAMADI\n" $ad
    fi
done
```

```python
# denklik.py: kucuk adim ve buyuk adim semantigi ayni son durumu veriyor mu? (Ders 17.7)
#   python3 denklik.py dosya.k degisken1 degisken2 ... alt ust
import itertools, re, subprocess, sys
dosya, *adlar, alt, ust = sys.argv[1:]
aralik = range(int(alt), int(ust) + 1)
ayni = farkli = bitmeyen = 0
for degerler in itertools.product(aralik, repeat=len(adlar)):
    g = ",".join(f"{a}={v}" for a, v in zip(adlar, degerler))
    k = subprocess.run(["./kucuk", "-adim", "-sinir=20000", "-g", g, dosya], capture_output=True, text=True).stdout
    b = subprocess.run(["./kucuk", "-buyuk", "-sinir=20000", "-g", g, dosya], capture_output=True, text=True).stdout
    kd = re.search(r"son durum (\{.*\})", k)
    bd = re.search(r"son durum (\{.*\})", b)
    if kd is None and bd is None: bitmeyen += 1
    elif kd and bd and kd.group(1) == bd.group(1): ayni += 1
    else: farkli += 1; print("fark:", g, k.strip(), "|", b.strip())
print(f"{ayni + farkli + bitmeyen} girdi: {ayni} ayni son durum, {bitmeyen} ikisinde de sonuc yok, {farkli} fark")
```

</details>
