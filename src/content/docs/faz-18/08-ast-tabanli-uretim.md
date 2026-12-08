---
title: "18.8 AST tabanlı üretim"
description: "Metin yerine hedef dilin ağacını üretmek: C'nin küçük bir soyut sözdizimi; öncelikten türetilen parantezler ve sözdizimsel olarak her zaman doğru çıktı; ağacı metne çevirirken satır kırma problemi; Wadler'in güzel yazıcı cebiri (metin, satır, iç içe, grup) ve Lindig'in katı algoritması; aynı ağacın 130, 80, 50 ve 28 sütunda yazdırılması ve dört çıktının aynı makine koduna derlenmesi."
---

Ders 18.7'deki şablonların temel zayıflığı, motorun hedef dili bilmemesiydi: bir tırnak işareti eksik ya da fazla olunca hatayı ancak derleyici buluyordu. Bunun kökten çözümü, metin yerine hedef dilin **ağacını** üretmek. Faz 15'te MiniC'nin AST'sini kurmuştuk; şimdi aynı şeyi ters yönde yapıyoruz: kod üreticisi C'nin AST'sini kuruyor, ayrı ve küçük bir **yazıcı** o ağacı metne çeviriyor. Hedef dilin sözdizimi kurallarını (parantezler, noktalı virgüller, tırnaklar, girinti) yalnızca yazıcı biliyor; üreticinin geri kalanı yanlış sözdizimi üretemiyor.

---

## 1. C'nin küçük bir AST'si

```c
/* ---- C'nin kucuk bir AST'si ---- */
typedef enum { C_AD, C_SAYI, C_DIZGI, C_IKILI, C_CAGRI, C_DONUS, C_EGER, C_IFADE_D, C_BLOK, C_FONK } CTur;
typedef struct C { CTur tur; const char *s; int op; struct C *a, *b, *c; struct C *liste[16]; int n; } C;
static C *dugum(CTur t) { C *x = calloc(1, sizeof *x); x->tur = t; return x; }
static C *ad(const char *s) { C *x = dugum(C_AD); x->s = s; return x; }
static C *dizgi(const char *s) { C *x = dugum(C_DIZGI); x->s = s; return x; }
static C *ikili(int op, C *a, C *b) { C *x = dugum(C_IKILI); x->op = op; x->a = a; x->b = b; return x; }
static C *cagri(const char *f, int n, C **arg) { C *x = dugum(C_CAGRI); x->s = f; x->n = n; memcpy(x->liste, arg, n * sizeof *arg); return x; }

static int oncelik(int op) { return op == '|' ? 1 : op == '&' ? 2 : op == '<' || op == '>' || op == '=' ? 3 : op == '+' || op == '-' ? 4 : 5; }
static const char *op_metni(int op) {
    switch (op) { case '|': return "||"; case '&': return "&&"; case '=': return "=="; default: { static char b[4][2]; static int k; char *s = b[k++ & 3]; s[0] = (char)op; s[1] = 0; return s; } }
}

/* AST -> belge: parantezleri oncelikten, satir kirma noktalarini dil yapisindan */
static Belge *ifade_belge(C *x, int ust) {
    switch (x->tur) {
    case C_AD: case C_SAYI: return metin(x->s);
    case C_DIZGI: { char *s = malloc(strlen(x->s) + 3); sprintf(s, "\"%s\"", x->s); return metin(s); }
    case C_IKILI: {
        int k = oncelik(x->op);
        Belge *d = grup(ard3(ifade_belge(x->a, k), ard(metin(" "), metin(op_metni(x->op))),
                             ic(4, ard(satir(), ifade_belge(x->b, k + 1)))));
        return k < ust ? ard3(metin("("), d, metin(")")) : d;
    }
    case C_CAGRI: {
        Belge *argler = yeni(B_BOS);
        for (int i = 0; i < x->n; i++) {
            Belge *a = ifade_belge(x->liste[i], 0);
            argler = i ? ard3(argler, metin(","), ard(satir(), a)) : a;
        }
        /* f(a, b) ya da f(\n    a,\n    b) */
        return grup(ard3(metin(x->s), metin("("), ard(ic(4, ard(yumusak(), argler)), ard(yumusak(), metin(")")))));
    }
    default: return metin("?");
    }
}
static Belge *deyim_belge(C *x) {
    switch (x->tur) {
    case C_DONUS: return ard3(metin("return "), ifade_belge(x->a, 0), metin(";"));
    case C_IFADE_D: return ard(ifade_belge(x->a, 0), metin(";"));
    case C_BLOK: {
        Belge *d = yeni(B_BOS);
        for (int i = 0; i < x->n; i++) d = ard(d, ard(yeni(B_SATIR), deyim_belge(x->liste[i])));
        return ard3(metin("{"), ic(4, d), ard(yeni(B_SATIR), metin("}")));   /* bloklar her zaman kirik */
    }
    case C_EGER: return ard3(metin("if ("), grup(ard(ic(4, ard(yumusak(), ifade_belge(x->a, 0))), yumusak())), ard(metin(") "), deyim_belge(x->b)));
    case C_FONK: return ard3(metin(x->s), metin(" "), deyim_belge(x->a));
    default: return metin("?");
    }
}

int main(int argc, char **argv) {
    int w = argc > 1 ? atoi(argv[1]) : 80;
    C *ag[3];
    ag[0] = dizgi("sicaklik %d, nem %d, basinc %d");
    ag[1] = ikili('+', ad("olculen_sicaklik"), ad("kalibrasyon_farki"));
    ag[2] = ikili('*', ikili('+', ad("ham_nem"), ad("nem_sapmasi")), ad("olcek"));
    C *b3[4] = {ag[0], ag[1], ag[2], ad("basinc")};
    C *yaz_d = dugum(C_IFADE_D); yaz_d->a = cagri("printf", 4, b3);
    C *kosul = ikili('&', ikili('>', ad("olculen_sicaklik"), ad("esik_degeri")), ikili('|', ad("alarm_etkin"), ad("zorla")));
    C *don = dugum(C_DONUS); don->a = ad("1");
    C *eger = dugum(C_EGER); eger->a = kosul;
    C *blok_ic = dugum(C_BLOK); blok_ic->liste[0] = yaz_d; blok_ic->liste[1] = don; blok_ic->n = 2;
    eger->b = blok_ic;
    C *don0 = dugum(C_DONUS); don0->a = ad("0");
    C *govde = dugum(C_BLOK); govde->liste[0] = eger; govde->liste[1] = don0; govde->n = 2;
    C *f = dugum(C_FONK); f->s = "int kontrol(void)"; f->a = govde;
    Belge *d = deyim_belge(f);
    for (int i = 0; i < w; i++) putchar(i % 10 == 9 ? '|' : '-');
    putchar('\n');
    yaz(w, d);
    return 0;
}
```

Ağaç bir fonksiyon, bir `if`, bir `printf` çağrısı ve aritmetik ifadeler içeriyor (`main` içinde kuruluyor). Üretici kodu bu tür bir ağacı kurar; ağaçta parantez yok, girinti yok, noktalı virgül yok. Parantezler yazıcıda ifadelerin önceliklerinden türetiliyor: bir alt ifadenin önceliği, içinde bulunduğu bağlamın beklediğinden düşükse parantez ekleniyor (`ifade_belge`'deki `k < ust`). Ders 17.1'deki Kucuk yazıcısının ve Ders 18.4'teki `ifade_dsl`'in aynı kuralı.

Böyle bir yazıcının **garantisi** şu: ağaç iyi biçimliyse çıktı derlenebilir C. Ağaçta "tırnağı kapatılmamış bir dizgi" diye bir şey olamaz; bir `C_DIZGI` düğümü yazıcıda her zaman iki tırnak arasında yazılıyor (gerçek bir yazıcıda içeriği de Ders 18.7'deki gibi kaçırılarak).

## 2. Satır kırma problemi

Ağacı metne çevirmenin zor kısmı, hangi satırların nerede kırılacağı. Tek satıra yazmak okunaksız; her işlemi ayrı satıra yazmak da öyle. İstediğimiz şey insanların yaptığı: **sığıyorsa tek satır, sığmıyorsa mantıklı yerlerden kır**. Bu bir arama problemi; naif çözüm her kırma noktası için iki seçeneği deneyip üstel bir aramaya giriyor.

Philip Wadler 1997'de (yayımı 2003) bunun için zarif bir cebir önerdi. Bir **belge** dört yapı taşından kuruluyor:

```c
/* ---- belge ---- */
typedef enum { B_BOS, B_METIN, B_SATIR, B_YUMUSAK, B_ARDISIK, B_IC, B_GRUP } BTur;   /* yumusak: duzde bos */
typedef struct Belge { BTur tur; const char *s; int n; struct Belge *a, *b; } Belge;
static Belge *yeni(BTur t) { Belge *d = calloc(1, sizeof *d); d->tur = t; return d; }
static Belge *metin(const char *s) { Belge *d = yeni(B_METIN); d->s = s; return d; }
static Belge *satir(void) { return yeni(B_SATIR); }
static Belge *yumusak(void) { return yeni(B_YUMUSAK); }
static Belge *ard(Belge *a, Belge *b) { Belge *d = yeni(B_ARDISIK); d->a = a; d->b = b; return d; }
static Belge *ic(int n, Belge *a) { Belge *d = yeni(B_IC); d->n = n; d->a = a; return d; }
static Belge *grup(Belge *a) { Belge *d = yeni(B_GRUP); d->a = a; return d; }
static Belge *ard3(Belge *a, Belge *b, Belge *c) { return ard(a, ard(b, c)); }
```

- `metin(s)`: olduğu gibi yazılan bir parça.
- `satir`: "burada kırılabilir"; kırılmazsa bir boşluk. (`yumusak`: kırılmazsa hiçbir şey; `f(` ile ilk argüman arasında olduğu gibi.)
- `ic(n, d)`: *d*'nin içinde kırılan satırlar *n* boşluk daha girintili başlasın.
- `grup(d)`: *d*'nin içindeki bütün `satir`'lar **birlikte** karar versin: ya hepsi boşluk (grup tek satıra sığıyorsa) ya da hepsi yeni satır.

Bir C çağrısının belgesi şöyle kuruluyor: `grup(f ( ic(4, yumusak argüman1 , satir argüman2 , ...) yumusak ))`. Sığarsa `f(a, b, c)`, sığmazsa:

```text
f(
    a,
    b,
    c
)
```

İkili işlemler de bir grup: sığmazsa sağ işlenen bir alt satıra ve 4 boşluk içeriye. İç içe gruplar bağımsız karar veriyor: dış grup kırılsa da içteki küçük bir ifade tek satırda kalabiliyor. Bu, insanların kodu biçimlendirme biçimine çok yakın.

## 3. Algoritma

Wadler'in özgün sürümü tembel değerlendirmeye (Haskell) dayanıyor. Christian Lindig 2000'de aynı fikri katı (strict) bir dilde, açık bir yığınla yazdı; burada onun sürümü var:

```c
/* ---- yazici: (girinti, kip, belge) yigini; kip 1 = duz (tek satir), 0 = kirik ---- */
typedef struct { int girinti, duz; Belge *d; } Is;
static int sigar(int kalan, Is *yigin, int sp) {         /* yigindaki isler duz kipte kalan genislige sigar mi */
    Is y[512]; int n = 0;
    for (int i = 0; i < sp && n < 512; i++) y[n++] = yigin[i];
    while (kalan >= 0) {
        if (!n) return 1;
        Is x = y[--n];
        switch (x.d->tur) {
        case B_BOS: break;
        case B_METIN: kalan -= (int)strlen(x.d->s); break;
        case B_SATIR: case B_YUMUSAK: if (!x.duz) return 1; kalan -= x.d->tur == B_SATIR; break;   /* kirik satir: sonrasi sonraki satirda */
        case B_ARDISIK: y[n++] = (Is){x.girinti, x.duz, x.d->b}; y[n++] = (Is){x.girinti, x.duz, x.d->a}; break;
        case B_IC: y[n++] = (Is){x.girinti + x.d->n, x.duz, x.d->a}; break;
        case B_GRUP: y[n++] = (Is){x.girinti, 1, x.d->a}; break;
        }
    }
    return 0;
}
static void yaz(int genislik, Belge *d) {
    Is yigin[4096]; int sp = 0, k = 0;                   /* k: satirda kullanilan sutun */
    yigin[sp++] = (Is){0, 0, d};
    while (sp) {
        Is x = yigin[--sp];
        switch (x.d->tur) {
        case B_BOS: break;
        case B_METIN: fputs(x.d->s, stdout); k += (int)strlen(x.d->s); break;
        case B_SATIR: case B_YUMUSAK:
            if (x.duz) { if (x.d->tur == B_SATIR) { putchar(' '); k++; } }
            else { putchar('\n'); for (int i = 0; i < x.girinti; i++) putchar(' '); k = x.girinti; }
            break;
        case B_ARDISIK: yigin[sp++] = (Is){x.girinti, x.duz, x.d->b}; yigin[sp++] = (Is){x.girinti, x.duz, x.d->a}; break;
        case B_IC: yigin[sp++] = (Is){x.girinti + x.d->n, x.duz, x.d->a}; break;
        case B_GRUP: {
            Is duz = {x.girinti, 1, x.d->a};             /* once tek satir dene: kalan isler kirik kipte */
            yigin[sp] = duz;
            int s = x.duz || sigar(genislik - k, yigin, sp + 1);
            yigin[sp++] = (Is){x.girinti, s, x.d->a};
            break;
        }
        }
    }
    putchar('\n');
}
```

Yığında üçlüler var: (girinti, kip, belge). Kip ya **düz** (bu belgedeki satırlar boşluk olacak) ya **kırık** (yeni satır olacak). Bir `grup`'a gelince yazıcı karar veriyor: grubun içeriğini düz kipte, geri kalan işleri olduğu gibi alıp **o anki satırın kalan genişliğine** sığıp sığmadığına bakıyor (`sigar`). Sığıyorsa grup düz kipte yazılıyor, sığmıyorsa kırık kipte. `sigar` en geç bir sonraki kırık satırda duruyor (`case B_SATIR: if (!x.duz) return 1`), çünkü oradan sonrası yeni bir satıra gidecek ve bu satırın genişliğini etkilemeyecek.

Algoritmanın güzelliği: her grup için tek bir karar veriliyor ve geri dönülmüyor (açgözlü). Wadler, bu açgözlü seçimin cebirin anlamına göre **en iyi** yerleşimi verdiğini gösterdi: her satır sığıyorsa sığıyor, sığmayan bir grup ancak gerçekten sığmıyorsa kırılıyor. `sigar` en fazla bir satır kadar ileri baktığı için toplam süre çıktının boyutuyla doğrusal (genişlik sabit kabul edilirse).

## 4. Aynı ağaç, dört genişlik

```text
$ ./guzel 130
---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
int kontrol(void) {
    if (olculen_sicaklik > esik_degeri && (alarm_etkin || zorla)) {
        printf("sicaklik %d, nem %d, basinc %d", olculen_sicaklik + kalibrasyon_farki, (ham_nem + nem_sapmasi) * olcek, basinc);
        return 1;
    }
    return 0;
}
$ ./guzel 50
---------|---------|---------|---------|---------|
int kontrol(void) {
    if (
        olculen_sicaklik > esik_degeri &&
            (alarm_etkin || zorla)
    ) {
        printf(
            "sicaklik %d, nem %d, basinc %d",
            olculen_sicaklik + kalibrasyon_farki,
            (ham_nem + nem_sapmasi) * olcek,
            basinc
        );
        return 1;
    }
    return 0;
}
$ ./guzel 28
---------|---------|--------
int kontrol(void) {
    if (
        olculen_sicaklik >
            esik_degeri &&
            (alarm_etkin ||
                zorla)
    ) {
        printf(
            "sicaklik %d, nem %d, basinc %d",
            olculen_sicaklik +
                kalibrasyon_farki,
            (ham_nem +
                nem_sapmasi) *
                olcek,
            basinc
        );
        return 1;
    }
    return 0;
}
```

130 sütunda her şey tek satıra sığdı (`printf` satırı 128 karakter). 50 sütunda dış gruplar kırıldı ama `(alarm_etkin || zorla)` ve `(ham_nem + nem_sapmasi) * olcek` gibi küçük gruplar kendi satırlarında kaldı. 28 sütunda neredeyse her grup kırıldı; dizgi sabiti bölünemediği için o satır yine de 28'i aşıyor (bir yazıcı bir dizgiyi kendi başına bölmemeli; C'de iki bitişik dizgiye ayırmak mümkün ama bu bir anlam kararı).

Dört çıktının **aynı programı** anlattığını denetleyelim: her birini derleyip makine kodlarını karşılaştıran bir betik:

```text
$ ./guzel_derle.sh
genislik 130:  7 satir, en uzun satir 128 karakter, nesne dosyasi ozeti 1614bee21e10
genislik  80: 12 satir, en uzun satir  67 karakter, nesne dosyasi ozeti 1614bee21e10
genislik  50: 15 satir, en uzun satir  49 karakter, nesne dosyasi ozeti 1614bee21e10
genislik  28: 20 satir, en uzun satir  45 karakter, nesne dosyasi ozeti 1614bee21e10
```

Dört farklı metin, aynı makine kodu (özetler aynı). Yazıcı yalnızca biçimi değiştiriyor, anlamı değil; bu da bir yazıcının doğruluk ölçütü.

## 5. Ne zaman hangisi?

| | Şablon (Ders 18.7) | `yaz` çağrıları (`prot`) | AST + yazıcı |
| --- | --- | --- | --- |
| Üretilecek kodu görmek | kolay: şablon kodun kendisi | orta | zor: kod parça parça kuruluyor |
| Sözdizimi doğruluğu | şablon yazarının dikkati | üretici yazarının dikkati | yazıcı garanti ediyor |
| Biçim (girinti, satır kırma) | şablondan | elle | yazıcıdan, otomatik |
| Üretilen kod üzerinde dönüşüm | yok | yok | var: ağaç yazılmadan önce optimize edilebilir |
| Uygun olduğu yer | çok sabit metin, az değişken kısım | küçük, düz yapılı çıktılar | karmaşık, iç içe yapılı çıktılar |

Gerçek üreticilerin çoğu bir karışım kullanıyor. LLVM'in C++ kodu üreten TableGen'i büyük ölçüde `yaz` çağrılarına benzer bir yaklaşım kullanıyor; Haskell ve OCaml'daki üreticiler (ör. `language-c`) çoğunlukla AST ve güzel yazıcıyla çalışıyor; Prettier (JavaScript), `rustfmt` ve `clang-format` gibi biçimlendiriciler ise Wadler'in algoritmasının akrabalarını kullanıyor. Pratik bir kısayol: üreticiyi basit tutup çıktıyı `clang-format`'tan geçirmek; ama o zaman da üretilen kod ile biçimlendirilmiş kod arasındaki satır numaraları değişir (Ders 18.10'da `#line` ile önemli olacak).

---

## Alıştırmalar

**1** – `ifade_belge`'nin `k < ust` kuralında `-` ve `/` gibi sola birleşen işleçler için sağ işlenene `k + 1` verilmesi neden gerekli? `a - (b - c)` örneğinde ne olurdu?

**2** – C'de `return` ifadesinin satırı uzun olursa nasıl kırılmalı? Bir belge yaz.

**3** – Wadler'in cebirine `hizala(d)` (içerideki satırlar, `hizala`'nın başladığı sütuna göre girintilensin) eklenebiliyor. Çağrı argümanlarını açılış parantezinin hizasında yazmak için nasıl kullanılır?

**4** – `sigar` neden ilk kırık satırda `1` döndürüyor? Bir sonraki satırın da sığıp sığmadığına bakmak daha iyi bir yerleşim verir mi?

<details>
<summary>Cevaplar</summary>

**1** – Aynı öncelikte bir sağ alt ifade parantezsiz yazılırsa sola birleşme yüzünden anlamı değişir: ağaç `a - (b - c)` iken `a - b - c` yazılsaydı `(a - b) - c` okunurdu. Sağ işlenene bir üst öncelik (`k + 1`) beklemek, aynı öncelikli bir sağ çocuğu parantezlemeye zorluyor. Sol işlenen için `k` yeterli: `(a - b) - c` parantezsiz `a - b - c` olarak doğru okunuyor.

**2** – `grup(return ic(4, satir ifade) ;)`: sığarsa `return x + y;`, sığmazsa `return` ve ifade bir alt satırda, girintili. Daha yaygın biçim ifadenin kendi grubunu kırmak (`return a +\n    b;`); bu ifadenin belgesinin zaten yaptığı iş.

**3** – `f(` yazıldıktan sonra argümanları `hizala(...)` içine almak: kırılan her satır açılış parantezinin bir sağından başlar (`printf("...",\n       x, y)`). Yazıcıda `hizala`, girintiyi o anki sütun `k`'ye eşitleyen bir `ic`.

**4** – Açgözlü seçim bu grup için yeterli: bu grubun düz kipte yazılması yalnızca **bu satırın** genişliğini etkiliyor; sonraki satırlarda verilecek kararlar o satırların kendi gruplarına ait. Daha ileri bakmak, bu grubun kırılmasının sonraki satırları daha iyi yapacağı durumları yakalayabilirdi (ör. hizalama), ama Wadler'in cebirinin "en iyi" tanımı ("her satır sığsın, sığan gruplar kırılmasın") için gerekmiyor ve algoritmayı doğrusal olmaktan çıkarıyor.

</details>

---

## Kaynaklar

- Philip Wadler, "A Prettier Printer", *The Fun of Programming*, Palgrave Macmillan, 2003.
- Christian Lindig, "Strictly Pretty", 2000 (çevrimiçi teknik not).
- Derek C. Oppen, "Prettyprinting", *ACM TOPLAS* 2(4), 1980.
- John Hughes, "The Design of a Pretty-printing Library", *Advanced Functional Programming*, LNCS 925, 1995.
- Jean-Philippe Bernardy, "A Pretty But Not Greedy Printer", *ICFP* 2017.

**Sıradaki ders:** İsim yönetimi ve hijyen. Üretilen kodda adların çakışması: DSL adlarının C anahtar kelimeleriyle ve üretilen kodun kendi adlarıyla çarpışması; önekler, `gensym` ve hijyenik makrolar.
