---
title: "20.4 Kısmi değerlendirme 1"
description: "Girdinin bir kısmı biliniyorken programı o kısma özelleştirmek: mix denklemi; birinci dereceden, yan etkisiz küçük bir dil (S0) ve yorumlayıcısı; çevrimiçi özelleştirici: her değerin özelleştirme anında 'bilinen' ya da 'kod' olması, bilinen if'leri seçmek, bilinen işlemleri hesaplamak, çağrıları açmak ya da belleğe alarak özelleştirmek; x^n'in n = 13 için 13 çarpmalık düz koda, x = 3 için özyinelemeli bir fonksiyona, ikisi bilinince tek bir sayıya inmesi; ikili yöntemde kopyalanan kodun 13 için 20, 1000 için 1511 çarpma üretmesi ve let eklemeyle 6 ve 15'e inmesi; C'ye çevrilen sürümlerin ölçümü: genel 13–17 ns, özelleştirilmiş 2,4 ns ve 0,85 ns; Ders 20.1'deki esik üreticisinin aynı özelleştiriciyle kendiliğinden elde edilmesi."
---

Ders 20.1'de `esik`'in aslında bir özelleştirici olduğunu söylemiştik: "eşik tablosu ve VKİ alıp kategori veren" iki girdili bir programı, tabloya **özelleştirilmiş** tek girdili programlar üretiyordu. Ders 20.3'te yorumlayıcı kulesinin her katında aynı işin, programın yapısını yeniden keşfetmenin, tekrar tekrar yapıldığını gördük. İkisinin ortak çözümü bir **özelleştirici**: bir programı ve girdilerinin bir kısmını alıp, o kısmı "hesaplanmış" olarak içeren yeni bir program üreten program. Bu işlemin adı **kısmi değerlendirme** (partial evaluation). Bu ders onu küçük bir dil için sıfırdan yazıyor; sonraki üç ders, aynı aracı yorumlayıcılara uygulayarak derleyici, sonra derleyici üreticisi elde edecek.

---

## 1. Denklem

Ders 20.1'deki denklem:

$$
⟦\texttt{mix}⟧(p, s) = p_s \quad \text{öyle ki her } d \text{ için} \quad ⟦p_s⟧(d) = ⟦p⟧(s, d)
$$

*s* **statik** girdi: özelleştirme anında biliniyor. *d* **dinamik** girdi: ancak program çalışırken gelecek. `mix`'in görevi, `p`'nin *s*'ye bağlı bütün hesabını **şimdi** yapıp, *d*'ye bağlı hesap için **kod** bırakmak. Elde edilen *p_s*'ye **artık program** (residual program) deniyor: `p`'den geriye kalan.

En küçük örnek, serinin ilk fazlarından beri tanıdığımız üs alma:

```text
us(x, n) = 1                  n = 0 ise
         = x · us(x, n − 1)   değilse
```

`n` = 13 bilinirse artık program `x · x · ... · x` (13 çarpma), döngüsüz; `x` = 3 bilinirse 3'le çarpan bir döngü; ikisi birden bilinirse yalnızca bir sayı: 1 594 323. Aynı `mix`, aynı programdan üç farklı artık program çıkarmalı.

## 2. S0: özelleştirilecek dil

Özelleştiricinin girdisi bir program olduğu için, programları kolay işlenen bir dilde yazmak istiyoruz. Ders 20.3'ün dersi: programları liste olarak tutan bir dil. **S0**, Jones–Gomard–Sestoft'un kitabındaki Scheme0'ın (Bölüm 5) küçük bir kuzeni:

```text
program ::= (define (f x ...) e) ...
e       ::= sayı | #t | #f | x | (quote d) | (if e e e) | (op e ...) | (f e ...)
op      ::= + - * / % = < car cdr cons null? pair? eq? equal? number? symbol? ad
```

S0 **birinci dereceden** (fonksiyonlar değer değil, `lambda` yok) ve **yan etkisiz** (atama yok, giriş-çıkış yok). İki kısıt da bilinçli: yan etkisiz bir dilde bir ifadeyi hesaplamak ya da hesaplamayı ertelemek yalnızca **ne zaman** hesaplandığını değiştiriyor, sonucu değil; özelleştiricinin doğruluğu bu gözleme dayanıyor. `ad` ilkeli bir sembol ve bir sayıdan yeni bir sembol yapıyor (`(ad 'f 3)` → `f-3`); özelleştiricinin artık fonksiyonlara ad vermesi için (Ders 20.6'da S0 ile yazılmış bir özelleştirici de bu ilkeli kullanacak).

Her şey `kd` (kısmi değerlendirme) adlı tek bir C aracında: okuyucu ve yazıcı Ders 20.3'teki Lisp'in kuzeni, yorumlayıcı tek bir döngü:

```c
/* ---------------- yorumlayici ---------------- */
static D *calistir(D *e, D *adlar, D **deger) {
    for (;;) {
        if (e->tur == SEMBOL) {
            int i = 0;
            for (D *a = adlar; a != NIL; a = a->d, i++) if (a->a == e) return deger[i];
            hata("tanimsiz degisken", e);
        }
        if (e->tur != CONS) return e;
        D *op = e->a;
        if (op == S_QUOTE) return CADR(e);
        if (op == S_IF) { adim++; e = calistir(CADR(e), adlar, deger) != F ? CADDR(e) : CADDDR(e); continue; }
        if (op == S_LET) {                        /* (let ((x e)) govde) */
            D *b = car(CADR(e)), *v = calistir(CADR(b), adlar, deger);
            int n = uzunluk(adlar);
            D **yd = malloc(sizeof(D *) * (n + 1)); yd[0] = v; memcpy(yd + 1, deger, sizeof(D *) * n);
            adlar = cons(car(b), adlar); deger = yd; e = CADDR(e); continue;
        }
        D *arg[64]; int n = 0;
        for (D *a = e->d; a != NIL; a = a->d) arg[n++] = calistir(a->a, adlar, deger);
        int p = ilkel_no(op);
        if (p >= 0) return ilkel_uygula(p, arg);
        Fonk *f = fonk_bul(op);
        if (!f) hata("tanimsiz fonksiyon", op);
        if (f->np != n) hata("arguman sayisi yanlis", e);
        adim++;
        static D **havuz; static int hkalan;      /* cop toplayici yok: cerceveler bir havuzdan */
        if (hkalan < n + 1) { havuz = malloc(sizeof(D *) * 1048576); hkalan = 1048576; }
        D **yeni_deger = havuz; havuz += n; hkalan -= n;
        memcpy(yeni_deger, arg, sizeof(D *) * n);
        e = f->govde; adlar = f->param; deger = yeni_deger;
    }
}
```

```text
$ cat us.s0
; us.s0: x^n, tanimdan (Ders 20.4)
(define (us x n)
  (if (= n 0)
      1
      (* x (us x (- n 1)))))
$ ./kd calistir us.s0 us 3 13
1594323
67 adim, 0.000 s
```

`adim`, yorumlayıcının yaptığı ilkel işlem, `if` ve fonksiyon çağrısı sayısı; bu fazda yorumlama maliyetini ölçmek için kullanacağız.

## 3. Çevrimiçi özelleştirici

Özelleştiricinin her ifadeye verdiği cevap iki türden biri: ifadenin değeri ya **biliniyor** (statik bir değer) ya da bilinmiyor ve onun yerine onu hesaplayacak **kod** var. C'de bir çift:

```c
typedef struct { int statik; D *v; } R;          /* statik: v bir deger; degilse v artik kod */
```

Bu derste her ifadenin hangisi olduğuna özelleştirme **sırasında**, değerlere bakarak karar veriliyor; bu yüzden bu tür özelleştiriciye **çevrimiçi** (online) deniyor. Kurallar, S0'ın her yapısı için birer satır:

| İfade | Bilinenler | Sonuç |
| --- | --- | --- |
| sabit, `(quote d)` | — | statik değer |
| değişken | — | ortamdaki `R` (bilinen değer ya da parametrenin adı) |
| `(op e1 e2)` | ikisi de bilinen | **hesapla**: `(+ 3 4)` → `7` |
| `(op e1 e2)` | biri bilinmeyen | **kod kur**: bilinenleri koda çevir (`3` → `3`, `'(a b)` → `'(a b)`) |
| `(if k a b)` | `k` bilinen | yalnızca seçilen kolu özelleştir |
| `(if k a b)` | `k` bilinmeyen | iki kolu da özelleştir, `(if k' a' b')` kur |
| `(f e ...)` | — | **aç** ya da **özelleştir** (aşağıda) |

Bilinen bir değeri koda çevirmeye **kaldırma** (lift) deniyor: `3` yine `3`, bir liste ise `(quote ...)` içinde. Kod kurarken tek bir sadeleştirme yapılıyor: `(car (cons a b))` → `a` ve `(cdr (cons a b))` → `b` (Ders 20.6'da bunun neden önemli olduğunu göreceğiz):

```c
/* ---------------- ortak: artik kod kurma ---------------- */
/* statik bir degeri koda cevir (lift) */
static D *kaldir(D *v) { return (v->tur == SAYI || v == T || v == F) ? v : L2(S_QUOTE, v); }
/* artik islem; (car (cons a b)) -> a, (cdr (cons a b)) -> b sadelestirmesiyle */
static D *S_CAR, *S_CDR, *S_CONS;
static D *artik_islem(D *op, D *args) {
    if ((op == S_CAR || op == S_CDR) && args->a->tur == CONS && args->a->a == S_CONS)
        return op == S_CAR ? CADR(args->a) : CADDR(args->a);
    return cons(op, args);
}
```

### Çağrılar: açmak ya da özelleştirmek

Bir fonksiyon çağrısıyla karşılaşınca iki seçenek var:

- **Açmak** (unfold): çağrıyı fonksiyonun gövdesiyle değiştirip gövdeyi yeni argümanlarla özelleştirmek. `us(x, 13)` açılınca gövdedeki `if`'in sınaması `(= 13 0)` bilinen, yanlış; kalan `(* x (us x 12))` ve `us(x, 12)` yine açılıyor. Sonuç düz bir çarpım zinciri.
- **Özelleştirmek**: fonksiyonun, bilinen argümanlarına özel bir kopyasını (`us-1`) artık programa eklemek ve çağrıyı `(us-1 x)` ile değiştirmek.

Her zaman açmak tehlikeli: `us(3, n)`'de `n` bilinmiyor, `if (= n 0)` dinamik, ikinci kolda `us(3, n − 1)` yine açılır, o da yine... özelleştirici sonsuza kadar çalışır. Program çalışırken bu özyineleme `n` sıfıra inince duruyor; ama `n`'yi bilmeyen özelleştirici nerede duracağını bilemez.

Kullandığımız strateji Jones–Gomard–Sestoft'unki (Bölüm 5.5): **dinamik bir `if`'in kolları içindeki çağrılar açılmaz, özelleştirilir; diğerleri açılır.** Dinamik bir `if`'in içinde olmak, özyinelemenin bilinmeyen bir koşulla durduğu anlamına geliyor; tam orada durup bir artık fonksiyon üretmek güvenli. Özelleştirilen her kopya bir **bellekte** (memo) tutuluyor: aynı fonksiyon aynı bilinen değerlerle ikinci kez istenirse yeni kopya üretilmiyor, eskisinin adı kullanılıyor. `us(3, n)`'deki özyinelemeli çağrı, `us`'nin `x = 3` için zaten istenmiş kopyası olduğu için kendi kendine bir döngüye dönüşüyor.

```c
/* ---------------- cevrimici ozellestirici (Ders 20.4) ---------------- */
typedef struct { int statik; D *v; } R;          /* statik: v bir deger; degilse v artik kod */
typedef struct { Fonk *f; D *anahtar; D *ad; D *dparam; } Kayit;   /* bellek: (f, statik degerler) -> f-k */
static Kayit bellek[100000]; static int nbellek, islenen;
static int sinir = 2000, acilim_derinligi;
static long sayac_acilim, sayac_ozel;
static D *R_kod(R r) { return r.statik ? kaldir(r.v) : r.v; }
static R cevrimici(D *e, D *adlar, R *deger, int dk);
static int kopyala, taze;
static int gecis(D *e, D *x) {                    /* x, e'de kac kez geciyor */
    if (e == x) return 1;
    if (e->tur != CONS || e->a == S_QUOTE) return 0;
    int n = 0; for (; e != NIL; e = e->d) n += gecis(e->a, x);
    return n;
}
static R cevrimici_cagri(Fonk *f, R *arg, int dk) {
    /* dinamik kontrol altinda degilse ac (unfold); altindaysa bellekle ozellestir */
    if (!dk) {
        sayac_acilim++;
        if (++acilim_derinligi > 1000) { fprintf(stderr, "acilim cok derin: %s (sonsuz acilim?)\n", f->ad->ad); exit(1); }
        /* let ekleme: govdede birden cok kez gecen bir parametreye basit olmayan bir kod gidiyorsa,
           kodu kopyalamak yerine taze bir ada bagla (hesap ve kod tekrarini onler) */
        R yarg[64]; D *baglar = NIL; D *p = f->param;
        for (int i = 0; i < f->np; i++, p = p->d) {
            yarg[i] = arg[i];
            if (!arg[i].statik && !kopyala && arg[i].v->tur == CONS && arg[i].v->a != S_QUOTE && gecis(f->govde, p->a) > 1) {
                char b[256]; snprintf(b, sizeof b, "%s_%d", p->a->ad, ++taze);
                D *t = sembol(b);
                baglar = cons(L2(t, arg[i].v), baglar);
                yarg[i] = (R){0, t};
            }
        }
        R r = cevrimici(f->govde, f->param, yarg, 0);
        acilim_derinligi--;
        if (r.statik) return r;
        for (; baglar != NIL; baglar = baglar->d) r.v = L3(S_LET, cons(baglar->a, NIL), r.v);
        return r;
    }
    /* anahtar: her parametre icin statikse (deger) dinamikse ? */
    D *anahtar = NIL, *dparam = NIL, *dkod = NIL; D *soru = sembol("?");
    D *p = f->param;
    for (int i = 0; i < f->np; i++, p = p->d) {
        if (arg[i].statik) anahtar = cons(L2(S_QUOTE, arg[i].v), anahtar);
        else { anahtar = cons(soru, anahtar); dparam = cons(p->a, dparam); dkod = cons(arg[i].v, dkod); }
    }
    anahtar = ters(anahtar); dparam = ters(dparam); dkod = ters(dkod);
    D *ad = NULL;
    for (int i = 0; i < nbellek; i++) if (bellek[i].f == f && esit(bellek[i].anahtar, anahtar)) { ad = bellek[i].ad; break; }
    if (!ad) {
        if (nbellek >= sinir) { fprintf(stderr, "ozellestirme siniri (%d) asildi: %s surekli yeni statik degerlerle cagriliyor\n", sinir, f->ad->ad); exit(1); }
        char b[256]; snprintf(b, sizeof b, "%s-%d", f->ad->ad, nbellek + 1);
        ad = sembol(b);
        bellek[nbellek++] = (Kayit){f, anahtar, ad, dparam};
        sayac_ozel++;
    }
    return (R){0, cons(ad, dkod)};               /* artik cagri: (f-k dinamik-kodlar...) */
}
static R cevrimici(D *e, D *adlar, R *deger, int dk) {
    if (e->tur == SEMBOL) {
        int i = 0;
        for (D *a = adlar; a != NIL; a = a->d, i++) if (a->a == e) return deger[i];
        hata("tanimsiz degisken", e);
    }
    if (e->tur != CONS) return (R){1, e};
    D *op = e->a;
    if (op == S_QUOTE) return (R){1, CADR(e)};
    if (op == S_IF) {
        R k = cevrimici(CADR(e), adlar, deger, dk);
        if (k.statik) return cevrimici(k.v != F ? CADDR(e) : CADDDR(e), adlar, deger, dk);
        R a = cevrimici(CADDR(e), adlar, deger, 1), b = cevrimici(CADDDR(e), adlar, deger, 1);
        return (R){0, L4(S_IF, k.v, R_kod(a), R_kod(b))};
    }
    R arg[64]; int n = 0, hepsi_statik = 1;
    for (D *a = e->d; a != NIL; a = a->d) { arg[n] = cevrimici(a->a, adlar, deger, dk); hepsi_statik &= arg[n].statik; n++; }
    int p = ilkel_no(op);
    if (p == P_GENEL) return (R){0, R_kod(arg[0])};
    if (p >= 0) {
        if (hepsi_statik) { D *v[64]; for (int i = 0; i < n; i++) v[i] = arg[i].v; return (R){1, ilkel_uygula(p, v)}; }
        D *k = NIL; for (int i = n - 1; i >= 0; i--) k = cons(R_kod(arg[i]), k);
        return (R){0, artik_islem(op, k)};
    }
    Fonk *f = fonk_bul(op);
    if (!f) hata("tanimsiz fonksiyon", op);
    return cevrimici_cagri(f, arg, dk);
}
static D *cevrimici_ozellestir(Fonk *f, R *arg) {
    nbellek = 0; islenen = 0;
    cevrimici_cagri(f, arg, 1);                  /* giris noktasi her zaman artik bir fonksiyon */
    D *prog = NIL;
    while (islenen < nbellek) {
        Kayit *k = &bellek[islenen++];
        /* parametre degerleri: statikler anahtardan, dinamikler kendi adlariyla */
        R deger[64]; D *a = k->anahtar, *p = k->f->param;
        for (int i = 0; i < k->f->np; i++, a = a->d, p = p->d)
            deger[i] = a->a->tur == SEMBOL ? (R){0, p->a} : (R){1, CADR(a->a)};
        R govde = cevrimici(k->f->govde, k->f->param, deger, 0);
        prog = cons(L3(S_DEFINE, cons(k->ad, k->dparam), R_kod(govde)), prog);
    }
    return ters(prog);
}
```

`cevrimici_ozellestir` bir **iş listesi** döngüsü: giriş fonksiyonu belleğe ilk kayıt olarak giriyor; her kayıt işlenirken (gövdesi özelleştirilirken) dinamik `if`'lerin altındaki çağrılar yeni kayıtlar ekleyebiliyor; bütün kayıtlar işlenince artık program tamam. Bu, Faz 9'daki çizge gezinmesi: düğümler (fonksiyon, bilinen değerler) çiftleri, bellek ziyaret edilmişler kümesi.

## 4. Üç artık program

```text
$ ./kd cevrimici us.s0 us '?' 13
(define (us-1 x) (* x (* x (* x (* x (* x (* x (* x (* x (* x (* x (* x (* x (* x 1))))))))))))))
13 acilim, 1 ozellestirme
$ ./kd cevrimici us.s0 us 3 '?'
(define (us-1 n) (if (= n 0) 1 (* 3 (us-1 (- n 1)))))
0 acilim, 1 ozellestirme
$ ./kd cevrimici us.s0 us 3 13
(define (us-1) 1594323)
13 acilim, 1 ozellestirme
```

`?` dinamik girdiyi işaretliyor. Üç sonuç da beklenen:

- **`n` bilinen**: `if`'ler statik, 13 çağrı açılıyor, döngü kayboluyor. Sondaki `(* x 1)` gereksiz; özelleştirici cebir bilmiyor (Ders 19.2'nin kurallarından biri, `A * 1 → A`, eklenebilir).
- **`x` bilinen**: `if` dinamik, özyinelemeli çağrı bir kopyaya dönüşüyor ve bellek sayesinde o kopya **kendisi**: `us-1` kendini çağırıyor. Kazanç küçük (`x` yerine sabit 3), ama özelleştirici sonlandı.
- **ikisi bilinen**: bütün hesap özelleştirme anında yapıldı; artık program bir sabit. Bu uç durumda `mix` bir **yorumlayıcı** gibi davranıyor.

## 5. Kopyalanan kod

Ders 19.1'deki ikili yöntem daha az çarpma yapıyordu. S0'da:

```scheme
; us2.s0: x^n, ikili yontemle (Ders 19.1'deki kurallar)
(define (us x n)
  (if (= n 0)
      1
      (if (= (% n 2) 0)
          (kare (us x (/ n 2)))
          (* x (us x (- n 1))))))
(define (kare y) (* y y))
```

`kare` açılınca `y`'nin yerine argümanın **kodu** konuyor ve `y` gövdede iki kez geçiyor:

```text
$ ./kd cevrimici us2.s0 us '?' 13 -kopyala
(define (us-1 x)
  (*
    x
    (*
      (* (* x (* (* x 1) (* x 1))) (* x (* (* x 1) (* x 1))))
      (* (* x (* (* x 1) (* x 1))) (* x (* (* x 1) (* x 1)))))))
```

Kod doğru ama ikili yöntemin bütün amacı kayboldu: her kare alma, altındaki ifadeyi **iki kez** yazıyor ve iki kez hesaplatıyor. Çarpma sayısı üs büyüdükçe patlıyor. Çözüm Ders 18.9'dan tanıdık: kopyalamak yerine bir ada **bağlamak**. S0'a `(let ((y e)) gövde)` ekledik; açılan bir fonksiyonun bir parametresi gövdede birden çok kez geçiyorsa ve ona giden kod basit değilse (bir değişken ya da sabit değilse), özelleştirici kodu taze bir ada bağlıyor (`y_1`, `y_2`, ...; tazelik, Ders 18.9'daki `gensym` gibi bir sayaçtan):

```text
$ ./kd cevrimici us2.s0 us '?' 13
(define (us-1 x)
  (* x (let ((y_3 (let ((y_2 (* x (let ((y_1 (* x 1))) (* y_1 y_1))))) (* y_2 y_2)))) (* y_3 y_3))))
```

| *n* | yazılan çarpma, kopyalayarak | `let` ile |
| --- | --- | --- |
| 13 | 20 | 6 |
| 100 | 163 | 9 |
| 1000 | 1511 | 15 |

`let` ile çarpma sayısı Ders 19.1'deki ikili yöntemin sayısı (artı sondaki `x · 1`); kopyalayarak *n* ile neredeyse doğrusal büyüyor ve **çalışma anında** hesaplanan çarpma sayısı bundan da kötü, çünkü her kopya ayrıca hesaplanıyor. Kopyalama, kısmi değerlendirmenin en sinsi tuzağı: artık program doğru, ama özgün programdan **yavaş** olabilir. Ders 20.6'da aynı tuzağa çok daha pahalı bir yerde düşüp başka bir çözüm bulacağız.

## 6. Ne kadar hızlı?

Artık programlar S0'da; onları C'ye çeviren küçük bir arka uç da `kd`'de (`kd c`, ayrıntısı Ders 20.7'de). Değerler etiketli 64 bitlik sözcükler (tamsayılar `(n << 1) | 1`), `let` bir GNU deyim ifadesi:

```c
static V f_us_1(V v_x) {
    return kd_carp(v_x, ({ V v_y_3 = ({ V v_y_2 = kd_carp(v_x, ({ V v_y_1 = kd_carp(v_x, SAYI(1L)); kd_carp(v_y_1, v_y_1); })); kd_carp(v_y_2, v_y_2); }); kd_carp(v_y_3, v_y_3); }));
}
```

Aynı çalışma zamanıyla yazılmış genel `us(x, 13)`'e karşı, 10 milyon çağrıda (`x` 0 ile 7 arasında; Apple M2, `-O2`):

| Fonksiyon | çağrı başına |
| --- | --- |
| genel `us(x, n)`, `n = 13` | 13–17 ns |
| özelleştirilmiş, tanımdan (13 çarpma zinciri) | 2,45 ns |
| özelleştirilmiş, ikili yöntem + `let` | 0,85 ns |

İki toplam (genel ve özel çağrıların toplamı) her denemede aynı çıktı. Özelleştirme özyinelemeyi ve `n`'yle ilgili bütün karşılaştırmaları ortadan kaldırdı; ikili yöntemi seçmek bir de çarpma sayısını düşürdü. İkinci kazanç özelleştiricinin değil **programın** marifeti: özelleştirici yalnızca programda yazılı olan hesabı yapıyor, yeni bir algoritma icat etmiyor.

## 7. Ders 20.1'in üreticisi, kendiliğinden

Ders 20.1'in son alıştırmasında `esik`'in hangi iki girdili programın özelleştiricisi olduğunu sorduk. S0'da o program:

```scheme
; kategori.s0: Ders 20.1'deki esik tablosunun yorumlayicisi. VKI ondalik yerine onla carpilmis tamsayi.
(define (kategori tablo v)
  (if (null? (cdr tablo))
      (car (cdr (car tablo)))
      (if (< v (car (car tablo)))
          (car (cdr (car tablo)))
          (kategori (cdr tablo) v))))
```

```text
$ ./kd calistir kategori.s0 kategori '((185 zayif) (250 normal) (300 fazla_kilolu) (- obez))' 227
normal
$ ./kd cevrimici kategori.s0 kategori '((185 zayif) (250 normal) (300 fazla_kilolu) (- obez))' '?'
(define (kategori-1 v) (if (< v 185) 'zayif (kategori-2 v)))
(define (kategori-2 v) (if (< v 250) 'normal (kategori-3 v)))
(define (kategori-3 v) (if (< v 300) 'fazla_kilolu (kategori-4 v)))
(define (kategori-4 v) 'obez)
```

Bu, Ders 20.1'de `esik`'in ürettiği `vki_kategori`'nin S0 hali: tablo kayboldu, eşikler sabit oldu. Tek fark, `if` zincirinin dört fonksiyona bölünmesi; sınama dinamik olduğu için her özyinelemeli çağrı özelleştirildi. Tablo her adımda **kısalan** statik bir veri olduğu için bu çağrıları açmak da güvenli olurdu; özelleştiricinin stratejisi bunu bilmiyor, ihtiyatlı davranıyor. Ders 20.5 bu ihtiyatın ölçüsünü bir analizle ayarlayacak.

Önemli olan şu: `esik`'i elle yazmıştık; şimdi tablo yorumlayıcısını (`kategori`) yazıp ona `mix`'i uyguladık ve `esik`'in **çıktısını** elde ettik. `esik`'in kendisini elde etmek, yani "tablo alıp program veren" programı üretmek, `mix`'i `kategori`'ye değil kendisine uygulamayı gerektiriyor. Bu Futamura'nın ikinci projeksiyonu ve Ders 20.6'nın konusu.

---

## Alıştırmalar

**1** – `us.s0`'yu `?` 0 ile özelleştir. Sonuç ne? `us` `n` < 0 için ne yapar, özelleştirici `?` -1 ile ne yapar?

**2** – Çevrimiçi özelleştiriciye `(* e 1) → e` ve `(* 1 e) → e` sadeleştirmelerini ekle. Bu kuralları **kod** kurarken mi, **değer** hesaplarken mi uygulamalısın? `(* x 0) → 0` kuralı neden tehlikeli?

**3** – `kategori`'nin tablo üzerindeki özyinelemesini açmak güvenli. Özelleştiricinin bunu anlaması için hangi bilgiye ihtiyacı var? Ona bu bilgiyi programın içinde vermenin bir yolunu öner.

**4** – Kopyalama sorununun `let` ile çözülmesi, Ders 18.9'daki hijyen sorununu geri getirir mi? `us2`'de iç içe açılımlar `y_1`, `y_2`, `y_3` üretti; hepsine `y` denseydi sonuç yanlış olur muydu?

<details>
<summary>Cevaplar</summary>

**1** – `(define (us-1 x) 1)`: `(= 0 0)` bilinen, doğru; `x` dinamik olduğu için artık fonksiyonun parametresi olarak kalıyor ama kullanılmıyor. `n` < 0 için `us` hiç durmaz (her adımda `n` küçülür, sıfıra hiç uğramaz). Özelleştirici de durmaz: `?` -1 ile `if` her adımda statik ve yanlış, çağrı açılıyor; `kd` 1000 açılım derinliğinde "acilim cok derin: us (sonsuz acilim?)" diyerek duruyor. Bu, özelleştiricinin bir hatası değil: program o girdide zaten sonlanmıyor, özelleştirici yalnızca bunu daha erken (çalışma yerine özelleştirme anında) ortaya çıkarıyor. Kısmi değerlendirmenin genel bir özelliği: özelleştirici, programın statik girdi üzerindeki hesabını **yapıyor**; o hesap sonsuzsa özelleştirme de sonsuz.

**2** – Kod kurarken: biri bilinen, diğeri kod olan bir işlemde (`artik_islem`'de) bilinen taraf 1 ise yalnızca öteki kodu döndür. Değer hesaplarken gerek yok, çünkü iki taraf da biliniyorsa sonuç zaten hesaplanıyor. `(* x 0) → 0` S0'da yan etki olmadığı için anlam olarak doğru, ama `x`'in kodu hata verebilecek ya da sonlanmayabilecek bir hesapsa (`(car '())`, sonsuz bir özyineleme) o hesabı **silmiş** oluyoruz: artık program, özgün programın hata verdiği bir girdide 0 döndürür. Çoğu özelleştirici bu yüzden "hesabı silme" dönüşümlerini yapmıyor ya da yalnızca kod basitse yapıyor.

**3** – Özyinelemeyi kontrol eden statik argümanın her çağrıda **küçüldüğünü** (burada `(cdr tablo)`) bilmesi gerekiyor: küçülen bir statik değer sonlu sayıda adımda biter, bu yüzden açmak sonlanır. Programda bunu söylemenin bir yolu, Ders 20.5'te göreceğimiz gibi açma kararını önceden, bir analizle vermek; daha basit bir yol, programcının çağrıya bir işaret koyması (bazı özelleştiricilerde `unfold` bildirimi).

**4** – Bu örnekte hepsi `y` olsaydı da sonuç doğru olurdu: her `let`'in değeri, iç `let`'in dışında hesaplanıyor ve gövdede yalnızca kendi `y`'si kullanılıyor. Ama genelde yanlış olur: açılan gövdeye **başka** bir parametrenin kodu olarak, dıştaki `y`'yi kullanan bir ifade girerse, içteki `(let ((y ...)) ...)` onu yakalar. Taze adlar (bir sayaçla) bu sorunu kökten önlüyor; bedeli, özelleştiricinin bir sayaç gibi bir **durum** taşıması. Ders 20.6'da S0 ile yazılmış bir özelleştiricide bu durum taşıma maliyetli olacak ve `let` yerine başka bir çözüm seçeceğiz.

</details>

---

## Kaynaklar

- Neil D. Jones, Carsten K. Gomard ve Peter Sestoft, *Partial Evaluation and Automatic Program Generation*, Prentice Hall, 1993, Bölüm 1, 4 ve 5 (kitap yazarların izniyle çevrimiçi ücretsiz).
- Yoshihiko Futamura, "Partial Evaluation of Computation Process—An Approach to a Compiler-Compiler", *Systems, Computers, Controls* 2(5), 1971.
- Charles Consel ve Olivier Danvy, "Tutorial Notes on Partial Evaluation", *POPL* 1993.
- Erik Ruf ve Daniel Weise, "Opportunities for Online Partial Evaluation", Stanford CSL-TR-92-516, 1992.

**Sıradaki ders:** Kısmi değerlendirme 2. Kararları özelleştirmeden **önce** veren bir analiz (bağlama zamanı analizi), iki seviyeli program, çevrimdışı özelleştirici; ve özelleştiricinin sonlanmaması sorunu.
