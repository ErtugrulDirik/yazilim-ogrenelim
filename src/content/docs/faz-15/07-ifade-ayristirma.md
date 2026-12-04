---
title: "15.7 İfade ayrıştırma"
description: "C'nin on üç öncelik düzeyini on üç fonksiyon yerine tek bir döngüyle ayrıştırmak: öncelik tırmanma ve Pratt ayrıştırıcısı. Bağlama güçleri (sol, sağ) ve birleşme yönünün tek bir sayı farkıyla ifade edilmesi; önek, sonek ve ikili işleçlerin aynı döngüde ele alınması; atama ve ?:'nin sağ birleşmesi; MiniC'nin Pratt ayrıştırıcısının tamamı; 1 + 2 * 3, a = b = c = 8 - 3 - 2 ve -x * *p + p[0]++ ifadelerinin adım adım izleri ve ortaya çıkan ağaçlar."
---

Ders 15.2'deki MiniC grameri ifadeler için on üç kural içeriyordu: `ifade`, `atama_ifadesi`, `kosul_ifadesi`, `veya_ifadesi`, ..., `carpma`, `tekli`. Ders 15.6'nın yöntemiyle her biri bir fonksiyon olurdu, ve tek bir `x` adını ayrıştırmak bile on üç iç içe çağrıdan geçmeyi gerektirirdi: `ifade` → `atama_ifadesi` → `kosul_ifadesi` → ... → `birincil`. Üstelik yeni bir işleç eklemek (C++'ın `<=>`'si gibi) gramere yeni bir katman ve yeni bir fonksiyon eklemek demek.

Bu derste bütün bu katmanları **tek bir fonksiyona ve bir tabloya** indiriyoruz. Yöntemin iki adı var, ve aslında ikisi aynı fikir: Theodore Norvell'in **öncelik tırmanma** (precedence climbing) dediği ve Vaughan Pratt'ın 1973'te "yukarıdan aşağı işleç önceliği" (top-down operator precedence) adıyla yayımladığı ayrıştırıcı. Clang'ın ifade ayrıştırıcısı (`Parser::ParseRHSOfBinaryExpression`) ve Go'nunki (`parseBinaryExpr`) bu yöntemi kullanıyor.

---

## 1. Fikir

Ders 14.8'deki öncelik katmanlarını hatırlayalım: `*`'nın `+`'dan güçlü bağlaması, `a + b * c`'de `b`'nin `+`'ya değil `*`'ya ait olması demek. Her işlece bir **bağlama gücü** verelim, ve her işlenenin "iki yanındaki işleçlerden güçlü olanına" ait olduğunu söyleyelim:

```
  a   +   b   *   c
    12  12  13  13
```

`b`'nin solunda gücü 12 olan `+`, sağında gücü 13 olan `*` var: `b`, `*`'ya gidiyor.

Ayrıştırıcı, bu kararı bir **eşikle** veriyor: `ifade_bp(min)` fonksiyonu "gücü en az `min` olan işleçleri ayrıştır, daha zayıf bir işleçle karşılaşınca dur" demek.

```
ifade_bp(min):
    sol = onek()                       -- bir sayı, ad, parantezli ifade ya da önek işleçli bir ifade
    döngü:
        op = bir sonraki token
        op bir ikili işleç değilse ya da gücü < min ise: dur
        op'u tüket
        sag = ifade_bp(op'un sağ gücü)  -- sağ tarafı, op'tan güçlü işleçlerle ayrıştır
        sol = (sol op sag)
    sol'u döndür
```

`a + b * c` için: `ifade_bp(0)` `a`'yı okuyor, `+`'yı görüyor (12 ≥ 0), sağ tarafı `ifade_bp(13)` ile okuyor. O `b`'yi okuyor, `*`'yı görüyor (13 ≥ 13), sağ tarafı `ifade_bp(14)` ile okuyor, o `c`'yi okuyup duruyor. `b * c` geri dönüyor, sonuç `a + (b * c)`.

---

## 2. Birleşme yönü: sol ve sağ güç

`8 - 3 - 2`, `(8 - 3) - 2` olmalı. Tek bir güç yetmiyor, çünkü iki `-` aynı güçte. Her işlece **iki** güç veriyoruz: solundaki işlenene ne kadar güçlü bağlandığı (sol güç) ve sağ tarafını ayrıştırırken kullanılacak eşik (sağ güç).

- **Sol birleşmeli** işleçler için sağ güç = sol güç + 1. `8 - 3 - 2`'de ilk `-`'nin sağ tarafı `ifade_bp(13)` ile okunuyor; ikinci `-`'nin sol gücü 12 < 13 olduğu için o çağrı `3`'te duruyor. İkinci `-` dış döngüye kalıyor: `(8 - 3) - 2`.
- **Sağ birleşmeli** işleçler için sağ güç = sol güç. `a = b = c`'de ilk `=`'in sağ tarafı `ifade_bp(2)` ile okunuyor; ikinci `=`'in sol gücü 2 ≥ 2 olduğu için o çağrı ikinci `=`'i de alıyor: `a = (b = c)`.

C'nin bütün ikili işleçleri, atama ve `?:` dışında, sol birleşmeli. Tablonun tamamı ve birleşme yönü, iki sayının farkında saklı:

| güç (sol, sağ) | işleçler | birleşme |
|---|---|---|
| (1, 2) | `,` | sol |
| (2, 2) | `=` `+=` `-=` ... `>>=` | **sağ** |
| (3, 3) | `?:` | **sağ** |
| (4, 5) | `\|\|` | sol |
| (5, 6) | `&&` | sol |
| (6, 7) | `\|` | sol |
| (7, 8) | `^` | sol |
| (8, 9) | `&` | sol |
| (9, 10) | `==` `!=` | sol |
| (10, 11) | `<` `>` `<=` `>=` | sol |
| (11, 12) | `<<` `>>` | sol |
| (12, 13) | `+` `-` | sol |
| (13, 14) | `*` `/` `%` | sol |
| 14 | önek: `-` `+` `!` `~` `*` `&` `++` `--` `sizeof`, cast | |
| 15 | sonek: `[]` `()` `.` `->` `++` `--` | |

Önek işleçleri, işlenenlerini `ifade_bp(14)` ile okuyor: `-x * y`'de `-`'nin işleneni `x` (çünkü `*`'nın gücü 13 < 14), yani `(-x) * y`. Sonek işleçleri herkesten güçlü (15): `*p++`, `*(p++)`.

C'nin önceliklerinde iyi bilinen bir tuzak bu tablodan okunuyor: `&` (8), `==`'dan (9) **zayıf**. `x & 1 == 0`, `x & (1 == 0)` olarak ayrıştırılıyor. Tarihsel bir kaza: `&&` ve `||` C'ye sonradan eklendi, ve önceden mantıksal "ve" olarak da kullanılan `&`'nin önceliği eski kodu bozmamak için değiştirilmedi (Dennis Ritchie, "The Development of the C Language", 1993).

---

## 3. MiniC'nin Pratt ayrıştırıcısı

```c
/* ---- ifadeler: Pratt ayristiricisi (Ders 15.7) ---- */
/* Ikili islecler icin (sol, sag) baglama gucleri. Sol birlesmeli: sag = sol + 1; sag birlesmeli: sag = sol. */
static bool ikili_guc(TokTur t, int *sol, int *sag) {
    int g;
    switch (t) {
    case P_VIRGUL: g = 1; break;
    case P_ESIT: case P_ARTIESIT: case P_EKSIESIT: case P_CARPESIT: case P_BOLESIT: case P_YUZDEESIT:
    case P_VEESIT: case P_VEYAESIT: case P_SAPKAESIT: case P_SOLKAYESIT: case P_SAGKAYESIT:
        *sol = 2; *sag = 2; return true;       /* sag birlesmeli */
    case P_SORU: *sol = 3; *sag = 3; return true;
    case P_VEYAVEYA: g = 4; break;
    case P_VEVE: g = 5; break;
    case P_VEYA: g = 6; break;
    case P_SAPKA: g = 7; break;
    case P_VE: g = 8; break;
    case P_ESITESIT: case P_ESITDEGIL: g = 9; break;
    case P_KUCUK: case P_BUYUK: case P_KE: case P_BE: g = 10; break;
    case P_SOLKAY: case P_SAGKAY: g = 11; break;
    case P_ARTI: case P_EKSI: g = 12; break;
    case P_YILDIZ: case P_BOLU: case P_YUZDE: g = 13; break;
    default: return false;
    }
    *sol = g; *sag = g + 1;
    return true;
}
enum { ONEK_GUC = 14, SONEK_GUC = 15 };

static void iz(const char *bicim, ...) {
    if (!iz_pratt) return;
    va_list ap; va_start(ap, bicim);
    printf("%*s", iz_derinlik * 2 - 2, "");
    vprintf(bicim, ap);
    printf("\n");
    va_end(ap);
}

static Dugum *ifade_bp(int min_guc);

static Dugum *birincil(void) {
    Token *t = ilerle();
    Dugum *d;
    switch (t->tur) {
    case T_SAYI:
        d = dugum(D_SAYI, t->k); d->deger = t->deger;
        d->tip = t->sayi_turu == S_INT ? tip_int : t->sayi_turu == S_UNSIGNED ? tip_unsigned : tip_long;
        iz("birincil: SAYI %.*s", t->k.uzunluk, kaynak.metin + t->k.ofset);
        return d;
    case T_DIZGI:
        d = dugum(D_DIZGI, t->k); d->metin = t->metin; d->uzunluk = t->uzunluk;
        return d;
    case T_AD:
        d = dugum(D_AD, t->k); d->ad = t->metin;
        iz("birincil: AD %s", t->metin);
        return d;
    case P_SOLPAR: {
        d = ifade();
        kapat(P_SAGPAR, t->k, "parantezli ifadenin sonunda");
        return d;
    }
    default:
        i--;
        sozdizim_hatasi(t->k, "bir ifade bekleniyordu, '%s' geldi", metni(t));
        d = dugum(D_SAYI, t->k); d->tip = tip_int;
        return d;
    }
}

static Tip *tip_adi(void) {                    /* cast ve sizeof icin: tip_belirteci {'*'} */
    Tip *t = tip_belirteci();
    while (kabul(P_YILDIZ)) t = isaretci(t);
    return t;
}

static Dugum *onek(void) {
    Token *t = bak();
    Dugum *d;
    switch (t->tur) {
    case P_EKSI: case P_ARTI: case P_UNLEM: case P_TILDE:
        ilerle();
        iz("onek: '%s', isleneni min %d ile oku", TOKEN_ADLARI[t->tur], ONEK_GUC);
        d = dugum(D_TEKLI, t->k); d->islec = t->tur; d->a = ifade_bp(ONEK_GUC);
        d->k = kapsa(t->k, d->a->k);
        return d;
    case P_YILDIZ: case P_VE:
        ilerle();
        iz("onek: '%s', isleneni min %d ile oku", TOKEN_ADLARI[t->tur], ONEK_GUC);
        d = dugum(t->tur == P_YILDIZ ? D_ICERIK : D_ADRES, t->k); d->a = ifade_bp(ONEK_GUC);
        d->k = kapsa(t->k, d->a->k);
        return d;
    case P_ARTIARTI: case P_EKSIEKSI:
        ilerle();
        iz("onek: '%s', isleneni min %d ile oku", TOKEN_ADLARI[t->tur], ONEK_GUC);
        d = dugum(D_ONEK, t->k); d->islec = t->tur; d->a = ifade_bp(ONEK_GUC);
        d->k = kapsa(t->k, d->a->k);
        return d;
    case K_SIZEOF:
        ilerle();
        if (bak()->tur == P_SOLPAR && tip_baslar(sonraki()->tur)) {
            ilerle();
            d = dugum(D_SIZEOF_TIP, t->k); d->tip = tip_adi();
            bekle(P_SAGPAR, "sizeof'taki tipten sonra");
        } else {
            d = dugum(D_SIZEOF_IFADE, t->k); d->a = ifade_bp(ONEK_GUC);
        }
        d->k = kapsa(t->k, tk[i - 1].k);
        return d;
    case P_SOLPAR:
        if (tip_baslar(sonraki()->tur)) {      /* (tip) ifade */
            ilerle();
            d = dugum(D_CAST, t->k); d->tip = tip_adi();
            bekle(P_SAGPAR, "cast'teki tipten sonra");
            d->a = ifade_bp(ONEK_GUC);
            d->k = kapsa(t->k, d->a->k);
            return d;
        }
        return birincil();
    default:
        return birincil();
    }
}

static Dugum *ifade_bp(int min_guc) {
    iz_derinlik++;
    iz("ifade_bp(min %d)", min_guc);
    Dugum *sol = onek();
    for (;;) {
        Token *t = bak();
        /* sonek islecler: hepsinden siki baglar */
        if (t->tur == P_SOLKOSE || t->tur == P_SOLPAR || t->tur == P_NOKTA || t->tur == P_OK ||
            t->tur == P_ARTIARTI || t->tur == P_EKSIEKSI) {
            if (SONEK_GUC < min_guc) break;
            ilerle();
            Dugum *d;
            if (t->tur == P_SOLKOSE) {
                d = dugum(D_INDIS, sol->k); d->a = sol; d->b = ifade();
                bekle(P_SAGKOSE, "indisten sonra");
            } else if (t->tur == P_SOLPAR) {
                d = dugum(D_CAGRI, sol->k);
                if (sol->tur != D_AD) hata(sol->k, "MiniC'de yalnizca adiyla fonksiyon cagrilabilir");
                d->ad = sol->ad;
                Dugum *ilk = NULL, **son = &ilk;
                if (bak()->tur != P_SAGPAR)
                    do { Dugum *a = ifade_bp(2); *son = a; son = &a->sonraki; } while (kabul(P_VIRGUL));
                kapat(P_SAGPAR, t->k, "arguman listesinin sonunda");
                d->b = ilk;
            } else if (t->tur == P_NOKTA || t->tur == P_OK) {
                d = dugum(t->tur == P_NOKTA ? D_UYE : D_OK, sol->k); d->a = sol;
                Token *u = bak();
                if (bekle(T_AD, t->tur == P_NOKTA ? "'.'dan sonra" : "'->'dan sonra")) d->ad = u->metin;
                else d->ad = "?";
            } else {
                d = dugum(D_SONEK, sol->k); d->islec = t->tur; d->a = sol;
            }
            d->k = kapsa(sol->k, tk[i - 1].k);
            iz("sonek: '%s'", metni(t));
            sol = d;
            continue;
        }
        int sg, sa;
        if (!ikili_guc(t->tur, &sg, &sa)) { iz("dur: '%s' ikili islec degil", metni(t)); break; }
        if (sg < min_guc) { iz("dur: '%s' sol guc %d < min %d", TOKEN_ADLARI[t->tur], sg, min_guc); break; }
        iz("ikili: '%s' sol guc %d >= min %d, sag tarafi min %d ile oku", TOKEN_ADLARI[t->tur], sg, min_guc, sa);
        ilerle();
        Dugum *d;
        if (t->tur == P_SORU) {
            d = dugum(D_KOSUL, sol->k); d->ik = t->k; d->a = sol; d->b = ifade();
            bekle(P_IKINOKTA, "'?' ifadesinde");
            d->c = ifade_bp(sa);
            d->k = kapsa(sol->k, d->c->k);
        } else {
            Dugum *sag = ifade_bp(sa);
            DugumTur tur = t->tur == P_ESIT ? D_ATAMA : t->tur == P_VEVE ? D_MANTIK_VE :
                           t->tur == P_VEYAVEYA ? D_MANTIK_VEYA : t->tur == P_VIRGUL ? D_VIRGUL :
                           (t->tur >= P_ARTIESIT && t->tur <= P_SAGKAYESIT) ? D_BILESIK : D_IKILI;
            d = dugum(tur, t->k); d->a = sol; d->b = sag; d->ik = t->k;
            static const TokTur bilesik[] = { P_ARTI, P_EKSI, P_YILDIZ, P_BOLU, P_YUZDE, P_VE, P_VEYA, P_SAPKA, P_SOLKAY, P_SAGKAY };
            d->islec = tur == D_BILESIK ? bilesik[t->tur - P_ARTIESIT] : t->tur;   /* a += b: islec + */
            d->k = kapsa(sol->k, sag->k);
        }
        sol = d;
    }
    iz_derinlik--;
    return sol;
}

static Dugum *ifade(void) { return ifade_bp(0); }
static Dugum *atama_ifadesi(void) { return ifade_bp(2); }
```

Pratt'ın terimleriyle her token'ın iki rolü olabiliyor: ifadenin **başında** (önek ya da birincil: Pratt'ın "nud"u, *null denotation*) ve bir ifadenin **ardından** (ikili ya da sonek: "led", *left denotation*). `-` iki rolü de oynuyor: `-x`'te önek, `a - x`'te ikili. Ayrıştırıcı hangisinin geçerli olduğunu **konumdan** biliyor: `onek()` çağrıldığında ifadenin başındayız, döngüdeyken bir ifadenin ardındayız. Bu, Ders 15.6'daki gramerde ayrı kurallarla (`tekli`, `toplama`) ifade edilen bilgi.

Birkaç ayrıntı:

- `?:` bir ikili işleç gibi başlıyor (sol gücü 3), ama ortasında bir `:` bekliyor. Ortadaki kısım **tam bir ifade** (`ifade()`, güç 0): `a ? b = 1 : c` C'de geçerli ve `b = 1` ortadaki ifade. Sağdaki kısım ise sağ birleşmeli: `a ? b : c ? d : e` = `a ? b : (c ? d : e)`.
- Fonksiyon argümanları `ifade_bp(2)` ile okunuyor, 0 ile değil: virgül işleci (güç 1) argüman listesinin içinde bir ayırıcı, işleç değil. `f((a, b))` yazılırsa parantezin içi bir ifade, ve oradaki virgül işleç.
- Bileşik atamada (`a += b`) düğüm `D_BILESIK`, ve `islec` alanı **temel** işleci tutuyor (`+`). Semantik analiz ve kod üretici `+=` ile `+`'yı ayrı ayrı bilmek zorunda kalmıyor.
- `iz` fonksiyonu, `-pratt` bayrağıyla açılan izi yazıyor. Ders 14.10'daki Turing makinesi izi gibi, algoritmayı **görmenin** en iyi yolu bu.

---

## 4. İzler

Yol haritasının istediği örnek:

```
$ cat ornekler/pratt/a.c
int main(void) { return 1 + 2 * 3; }
$ ./minic -pratt ornekler/pratt/a.c
ifade_bp(min 0)
birincil: SAYI 1
ikili: '+' sol guc 12 >= min 0, sag tarafi min 13 ile oku
  ifade_bp(min 13)
  birincil: SAYI 2
  ikili: '*' sol guc 13 >= min 13, sag tarafi min 14 ile oku
    ifade_bp(min 14)
    birincil: SAYI 3
    dur: ';' ikili islec degil
  dur: ';' ikili islec degil
dur: ';' ikili islec degil
```

Her `ifade_bp` çağrısı bir girinti düzeyi. `*`'nın sol gücü (13) eşiği (13) karşılıyor, `+`'nınki (12) karşılamıyordu. Sonuç `1 + (2 * 3)`.

Birleşme yönleri bir arada:

```
$ cat ornekler/pratt/b.c
int main(void) { int a, b, c; a = b = c = 8 - 3 - 2; return a; }
$ ./minic -pratt ornekler/pratt/b.c
ifade_bp(min 0)
birincil: AD a
ikili: '=' sol guc 2 >= min 0, sag tarafi min 2 ile oku
  ifade_bp(min 2)
  birincil: AD b
  ikili: '=' sol guc 2 >= min 2, sag tarafi min 2 ile oku
    ifade_bp(min 2)
    birincil: AD c
    ikili: '=' sol guc 2 >= min 2, sag tarafi min 2 ile oku
      ifade_bp(min 2)
      birincil: SAYI 8
      ikili: '-' sol guc 12 >= min 2, sag tarafi min 13 ile oku
        ifade_bp(min 13)
        birincil: SAYI 3
        dur: '-' sol guc 12 < min 13
      ikili: '-' sol guc 12 >= min 2, sag tarafi min 13 ile oku
        ifade_bp(min 13)
        birincil: SAYI 2
        dur: ';' ikili islec degil
      dur: ';' ikili islec degil
    dur: ';' ikili islec degil
  dur: ';' ikili islec degil
dur: ';' ikili islec degil
```

Üç `=` iç içe çağrılarda (sağ birleşme: her biri bir öncekinin **sağ** tarafında), iki `-` ise aynı çağrının döngüsünde (sol birleşme: ikincisi birincinin sonucunun **sağına** ekleniyor). Ağaç:

```
$ ./minic -agac ornekler/pratt/b.c
  |-IFADE
  | `-ATAMA
  |   |-AD a
  |   `-ATAMA
  |     |-AD b
  |     `-ATAMA
  |       |-AD c
  |       `-IKILI -
  |         |-IKILI -
  |         | |-SAYI 8
  |         | `-SAYI 3
  |         `-SAYI 2
```

Önek ve sonek işleçleri:

```
$ cat ornekler/pratt/c.c
int main(void) { int x = 2, *p = &x; return -x * *p + p[0]++; }
$ ./minic -pratt ornekler/pratt/c.c
  birincil: AD x
  dur: '*' sol guc 13 < min 14
ikili: '*' sol guc 13 >= min 0, sag tarafi min 14 ile oku
  ifade_bp(min 14)
  onek: '*', isleneni min 14 ile oku
    ifade_bp(min 14)
    birincil: AD p
    dur: '+' sol guc 12 < min 14
  dur: '+' sol guc 12 < min 14
ikili: '+' sol guc 12 >= min 0, sag tarafi min 13 ile oku
  ifade_bp(min 13)
  birincil: AD p
    ifade_bp(min 0)
    birincil: SAYI 0
    dur: ']' ikili islec degil
  sonek: '['
  sonek: '++'
  dur: ';' ikili islec degil
dur: ';' ikili islec degil
```

`-x`'te önek `-`, `x`'i güç 14 ile okuyup `*`'da (13 < 14) duruyor: `(-x) * ...`. `*p`'deki önek `*` de aynı şekilde `+`'da duruyor. `p[0]++`'da önce `[` (içindeki `0`, güç 0 ile ayrı bir ifade olarak okunuyor), sonra `++` sonek olarak sola ekleniyor: `(p[0])++`.

---

## 5. Neden daha iyi

Katmanlı özyinelemeli inişe göre üç kazanç:

- **Hız**: tek bir `x` için on üç değil, iki çağrı (`ifade_bp` ve `birincil`). İfadelerin çoğu kısa olduğu için bu, ayrıştırıcının en sık çalışan kısmında ciddi bir fark.
- **Bakım**: yeni bir işleç, `ikili_guc`'ta bir satır. Önceliği değiştirmek bir sayıyı değiştirmek.
- **Esneklik**: Swift ve Haskell gibi dillerde programcı **kendi işleçlerini** tanımlayıp önceliklerini belirleyebiliyor. Gramer çalışma sırasında değişiyor; tablo güdümlü bir ayrıştırıcı için bu sadece tabloya bir satır eklemek.

---

## Alıştırmalar

**1** – C'ye üs alma için sağ birleşmeli bir `**` işleci eklemek istiyoruz: `2 ** 3 ** 2` = `2 ** 9` = 512. `*`'dan güçlü, önek `-`'den zayıf olsun (`-2 ** 2` = `-(2 ** 2)`). `ikili_guc` tablosunda hangi sayıları seçersin? Lexer'da ne değişir? (İpucu: `a ** b` ile `a * *b` arasındaki belirsizliği düşün.)

**2** – `x & 1 == 0`'ın `-agac` çıktısını al. Clang bu satır için ne diyor (`-Wall` ile)? MiniC'ye benzer bir uyarı ekle: bir `&`, `|` ya da `^` işlecinin bir işleneni bir karşılaştırmaysa uyar.

**3** – Öncelik tırmanmanın özyinelemesi kaç derinliğe iner? `a = b = c = ... = z` (26 atama) ve `a + b + c + ... + z` (25 toplama) için `ifade_bp`'nin en büyük iç içelik derinliğini hesapla, sonra `-pratt` ile doğrula. Hangisi çağrı yığınını büyütür?

**4** – Pratt ayrıştırıcısını `?:` olmadan da yazabilir miydik, yani `?`'yi ve `:`'yı iki ayrı ikili işleç sayarak? `a ? b : c ? d : e` için ne olurdu?

<details>
<summary>Cevaplar</summary>

**1** – `**` = (14, 14). Sağ birleşme için sağ güç sol güce eşit. `*`'dan (13) güçlü olduğu için `a * b ** c` = `a * (b ** c)`. Önek işleçler işlenenlerini `ifade_bp(14)` ile okuyor: `-2 ** 2`'de önek `-`, `2`'yi okuduktan sonra `**`'yı görüyor, sol gücü 14 ≥ 14 olduğu için onu da kendi işleneninin içine alıyor: `-(2 ** 2)` = -4. Python'un seçimi de bu. Sonekler 15'te kalıyor (`a[0] ** 2` doğru çalışsın). Lexer'da yeni bir `P_USALMA` ve trie'ye `"**"`. Ama C'de `a ** b` zaten geçerli: `a * (*b)`. En uzun eşleşme kuralı yeni token'ı seçeceği için bu programların anlamı değişirdi; C'nin `**`'yı hiç eklememesinin nedenlerinden biri bu.

**2** – Ağaç: `IKILI &` → (`AD x`, `IKILI ==` → (`SAYI 1`, `SAYI 0`)). Clang `-Wall` ile: "& has lower precedence than ==; == will be evaluated first [-Wparentheses]". MiniC'de `ikili()`'de: `op` bir bit işleciyse ve işlenenlerden biri `islec` alanı bir karşılaştırma olan bir `D_IKILI` ise (ve kaynakta parantez içinde değilse, bunun için ayrıştırıcının parantezli ifadeleri işaretlemesi gerekir) `uyari`.

**3** – Atamalar sağ birleşmeli: her `=` bir önceki `ifade_bp`'nin içinde yeni bir çağrı açıyor; 25 `=` ile dıştaki çağrı dahil 26 düzey (iz bunu doğruluyor). Toplamalar sol birleşmeli: hepsi aynı döngüde, en fazla 2 derinlik (`ifade_bp(0)` ve her `+`'nın sağ tarafı için kısa süreliğine `ifade_bp(13)`). Derin özyineleme sağ birleşmeli işleçlerde ve parantez içinde; `((((...))))` gibi bir girdi, çağrı yığınını parantez sayısı kadar büyütüyor. Clang bu yüzden parantez derinliğini sınırlıyor (`-fbracket-depth`, varsayılan 256).

**4** – `?`'yi (3, 3) gücünde ikili bir işleç ve `:`'yı da ikili bir işleç saymak, `a ? b : c`'yi `(a ? b) : c` gibi anlamsız bir ağaca çevirirdi: `:`'nın hangi `?`'ye ait olduğu bilgisi kaybolur. `a ? b : c ? d : e`'de ikinci `?`, ilk `:`'nın sağ tarafında mı yoksa dışında mı, tamamen güçlere bağlı kalırdı. Doğrusu `?:`'yı **karışık** (mixfix) bir işleç olarak ele almak: `?` görülünce ortayı tam bir ifade olarak oku, `:`'yı zorunlu kıl, sonra sağ tarafı oku. MiniC'nin yaptığı bu.

</details>

---

## Kaynaklar

- Vaughan R. Pratt, "Top Down Operator Precedence", *POPL*, 1973.
- Theodore S. Norvell, "Parsing Expressions by Recursive Descent", 1999 (www.engr.mun.ca/~theo/Misc/exp_parsing.htm).
- Douglas Crockford, "Top Down Operator Precedence", *Beautiful Code*, O'Reilly, 2007.
- Robert Nystrom, *Crafting Interpreters*, Bölüm 17 ("Compiling Expressions": Pratt ayrıştırıcısı).
- Aleksey Kladov (matklad), "Simple but Powerful Pratt Parsing", 2020.
- Dennis M. Ritchie, "The Development of the C Language", *HOPL-II*, 1993.

**Sıradaki ders:** AST tasarımı. Düğüm türleri, düğümlerin bellekte temsili, arena ile ayırma ve ağacı yazdırmak.
