---
title: "20.7 Futamura uygulaması"
description: "Faz 18'deki durum makinesi DSL'inin anlamını taşıyan 49 satırlık bir S0 yorumlayıcısı ve turnikenin veri olarak tanımı; bölümlemede geçiş sayacının genelleştirilmesi; birinci projeksiyonla turnikenin her durum için bir fonksiyona, her geçiş denemesi için bir sınamaya derlenmesi; cogen'den 749 bin adımda elde edilen 162 fonksiyonluk durum makinesi derleyicisi ve onun turnikeyi genel mix'ten 13,6 kat az adımda, karakteri karakterine aynı derlemesi; ikinci bir makine (trafik lambası); S0'dan C'ye arka uç ve etiketli değerler; 10⁶ olayda yorumlayıcı 12,5–14 ns, otomatik derlenmiş makine 5,2–7 ns; Ders 18.6'daki elle yazılmış üreticinin 3,8 ns'si ve aradaki farkın veri gösteriminden gelmesi."
---

Ders 18.6'nın sonunda bir iddiada bulunmuştuk: `prot`'un C üreticisi, yorumlayıcının belirli bir makineye **özelleştirilmiş** hali; Futamura'ya göre bu üreticiyi elle yazmamız gerekmiyordu. Ders 20.6 bu iddiayı küçük bir akış dili için kanıtladı. Bu ders aynı yolu Faz 18'in kendi DSL'ine uyguluyor: durum makinesi yorumlayıcısını S0'da yazıp `mix` ve `cogen` ile derleyicisini türetiyor, sonra bu derleyicinin çıktısını C'ye çevirip Ders 18.6'daki elle yazılmış üreticinin çıktısıyla karşılaştırıyor.

---

## 1. Yorumlayıcı

Ders 18.5'teki anlamın S0'a sığan hali: bir makinenin değişkenleri, bir başlangıç durumu ve durumlar; her durumun geçişleri sırayla deneniyor, olay adı uyan ve koşulu doğru olan **ilk** geçiş uygulanıyor; uyan geçiş yoksa olay yok sayılıyor. Yan etki olmadığı için `yaz` eylemleri yok; yorumlayıcı son durumu, yapılan geçiş sayısını ve değişkenlerin son değerlerini döndürüyor.

```scheme
; makine.s0: durum makinesi yorumlayicisi, S0 ile (Ders 20.7). Ders 18.5'teki anlamin kucuk hali.
; makine: ((degiskenler ...) baslangic-durumu (durum gecis ...) ...)
; gecis:  (olay (parametreler ...) kosul hedef ((degisken ifade) ...))
; olay:   (ad deger ...)   ifade: sayi | ad | (op e e), op: + - * = <
; sonuc:  (son-durum gecis-sayisi degisken-degerleri ...)
(define (calistir m olaylar)
  (dongu m (car (cdr m)) (sifirlar (car m)) olaylar 0))
(define (sifirlar adlar) (if (null? adlar) '() (cons 0 (sifirlar (cdr adlar)))))
(define (dongu m d deg olaylar n)
  (if (null? olaylar)
      (cons d (cons n deg))
      (gecisler m d (durum-bul d (cdr (cdr m))) deg (car olaylar) (cdr olaylar) n)))
(define (durum-bul d durumlar)
  (if (eq? d (car (car durumlar))) (cdr (car durumlar)) (durum-bul d (cdr durumlar))))
; ilk uyan gecis: olay adi ayni ve kosul dogru
(define (gecisler m d gl deg olay kalan n)
  (if (null? gl)
      (dongu m d deg kalan n)
      (if (eq? (car olay) (car (car gl)))
          (if (ifade (car (cdr (cdr (car gl)))) (car m) deg (car (cdr (car gl))) (cdr olay))
              (dongu m (car (cdr (cdr (cdr (car gl)))))
                     (atamalar (car (cdr (cdr (cdr (cdr (car gl)))))) (car m) deg (car (cdr (car gl))) (cdr olay))
                     kalan (+ n 1))
              (gecisler m d (cdr gl) deg olay kalan n))
          (gecisler m d (cdr gl) deg olay kalan n))))
(define (atamalar as adlar deg padlar pdeg)
  (if (null? as)
      deg
      (atamalar (cdr as) adlar
                (ata (car (car as)) (ifade (car (cdr (car as))) adlar deg padlar pdeg) adlar deg)
                padlar pdeg)))
(define (ata x v adlar deg)
  (if (eq? x (car adlar)) (cons v (cdr deg)) (cons (car deg) (ata x v (cdr adlar) (cdr deg)))))
; ifade: degiskenler (adlar/deg) ve olay parametreleri (padlar/pdeg)
(define (ifade e adlar deg padlar pdeg)
  (if (number? e) e
  (if (eq? e #t) #t
  (if (symbol? e) (bul e adlar deg padlar pdeg)
  (uygula (car e) (ifade (car (cdr e)) adlar deg padlar pdeg) (ifade (car (cdr (cdr e))) adlar deg padlar pdeg))))))
(define (bul x adlar deg padlar pdeg)
  (if (null? padlar)
      (if (eq? x (car adlar)) (car deg) (bul x (cdr adlar) (cdr deg) padlar pdeg))
      (if (eq? x (car padlar)) (car pdeg) (bul x adlar deg (cdr padlar) (cdr pdeg)))))
(define (uygula op a b)
  (if (eq? op '+) (+ a b)
  (if (eq? op '-) (- a b)
  (if (eq? op '*) (* a b)
  (if (eq? op '=) (= a b)
  (< a b))))))
```

Ders 18.4'ten beri kullandığımız turnike, bu yorumlayıcının **verisi** olarak:

```text
((bakiye gecen) Kilitli
 (Kilitli (jeton (deger) (< 49 (+ bakiye deger)) Acik ((bakiye (- (+ bakiye deger) 50))))
          (jeton (deger) #t Kilitli ((bakiye (+ bakiye deger))))
          (gec () #t Kilitli ())
          (ariza () #t Bozuk ()))
 (Acik    (gec () #t Kilitli ((gecen (+ gecen 1))))
          (jeton (deger) #t Acik ((bakiye (+ bakiye deger))))
          (ariza () #t Bozuk ()))
 (Bozuk   (onar () #t Kilitli ())))
```

`prot`'un sözdizimi yerine düz bir liste, ama anlam aynı: `jeton(deger) [bakiye + deger >= 50] -> Acik / bakiye = bakiye + deger - 50` burada ilk satır. (`>=` yerine `49 <`; S0'da yalnızca `<` ve `=` var.)

```text
$ ./kd calistir makine.s0 calistir "$(cat turnike.mk)" \
    '((jeton 20) (jeton 30) (gec) (gec) (jeton 60) (ariza) (gec) (onar) (jeton 5))'
(Kilitli 8 15 1)
1300 adim, 0.000 s
```

Dokuz olaydan sekizi bir geçiş yaptı (`Bozuk`'ken gelen `gec` yok sayıldı), turnike `Kilitli` durumda, bakiye 15, geçen sayısı 1. Ders 18.4'teki elle izlemenin sonucuyla aynı.

Yorumlayıcıyı yazarken Ders 20.6'nın iki dersini uyguladık. Değişken **adları** (`(car m)`) ve **değerleri** (`deg`) ayrı listelerde; olay parametrelerinin adları (`padlar`) ve değerleri (`pdeg`) de öyle. Durumun tanımını bulan `durum-bul`, adı programdan gelen statik bir değerle çağrılıyor; bu yüzden hileye gerek kalmadı.

## 2. Bölümleme

```text
$ ./kd bta makine.s0 calistir SD -genel
```

| Fonksiyon | Statik | Dinamik |
| --- | --- | --- |
| `calistir` | `m` | `olaylar` |
| `dongu` | `m`, `d` | `deg`, `olaylar`, `n` |
| `gecisler` | `m`, `d`, `gl` | `deg`, `olay`, `kalan`, `n` |
| `durum-bul` | hepsi | — |
| `atamalar` | `as`, `adlar`, `padlar` | `deg`, `pdeg` |
| `ifade`, `bul` | ifade ya da ad, `adlar`, `padlar` | `deg`, `pdeg` |
| `ata` | `x`, `adlar` | `v`, `deg` |

Makine, **o anki durum** (`d`) ve denenen geçiş listesi (`gl`) statik. O anki durumun statik olması kilit nokta: yorumlayıcı durumu bir değişkende tutuyor ve bir sonraki durum bir geçişin hedefinden, yani makineden geliyor. Statik bir değer, dinamik bir sınamanın kollarında farklı statik değerlere dönüşüyor (`Acik` ya da `Kilitli`) ve özelleştirici her biri için ayrı bir `dongu` kopyası üretecek: **her durum için bir fonksiyon**.

`-genel` olmadan geçiş sayacı `n` statik kalıyordu (0'dan başlıyor, yalnızca kendisinden hesaplanıyor) ve özelleştirme Ders 20.5'teki `say` gibi bitmiyordu: `gecisler` `n` = 0, 1, 2, ... için. Sezgi, dinamik kontrol altında `(+ n 1)` ile büyüdüğünü görüp `n`'yi genelleştirdi.

## 3. Birinci projeksiyon: turnike derlendi

```text
$ ./kd ozel makine.s0 calistir "$(cat turnike.mk)" '?' -genel
80 acilim, 4 kopyalama kuraliyla ozellestirme, 17 artik fonksiyon
```

```scheme
(define (calistir-1 olaylar)
  (if
    (null? olaylar)
    (cons 'Kilitli (cons 0 '(0 0)))
    (gecisler-2 '(0 0) (car olaylar) (cdr olaylar) 0)))
(define (gecisler-2 deg olay kalan n)
  (if
    (eq? (car olay) 'jeton)
    (if
      (< 49 (+ (car deg) (car (cdr olay))))
      (dongu-4
        (atamalar-3 (cons (- (+ (car deg) (car (cdr olay))) 50) (cdr deg)) (cdr olay))
        kalan
        (+ n 1))
      (gecisler-5 deg olay kalan n))
    (gecisler-5 deg olay kalan n)))
(define (atamalar-3 deg pdeg) deg)
(define (dongu-4 deg olaylar n)
  (if (null? olaylar) (cons 'Acik (cons n deg)) (gecisler-6 deg (car olaylar) (cdr olaylar) n)))
(define (gecisler-5 deg olay kalan n)
  (if
    (eq? (car olay) 'jeton)
    (dongu-7 (atamalar-3 (cons (+ (car deg) (car (cdr olay))) (cdr deg)) (cdr olay)) kalan (+ n 1))
    (gecisler-8 deg olay kalan n)))
...
(define (dongu-7 deg olaylar n)
  (if (null? olaylar) (cons 'Kilitli (cons n deg)) (gecisler-2 deg (car olaylar) (cdr olaylar) n)))
...
```

Yapısı Ders 18.6'daki üretilen koda çok benziyor:

| Ders 18.6, elle yazılmış üretici | Birinci projeksiyon |
| --- | --- |
| `switch (m->durum)`: her durum bir `case` | her durum bir fonksiyon: `dongu-7` (`Kilitli`), `dongu-4` (`Acik`), `dongu-13` (`Bozuk`) |
| iç `switch (o)`: olaya göre `case` | `gecisler-k` zinciri: her geçiş denemesi bir `(eq? (car olay) 'jeton)` |
| koşul düz bir C ifadesi | `(< 49 (+ (car deg) (car (cdr olay))))` |
| `m->v_bakiye`: yapı alanı | `(car deg)`: listenin ilk elemanı |
| `m->durum = Turnike_D_Acik` | `dongu-4`'ü çağırmak: durum artık **programın neresinde olduğumuz** |

Son satır en ilginci: artık programda "o anki durum" diye bir değişken yok. Durum, statik bir değer olarak özelleştirmenin içinde kaldı ve kontrol akışına dönüştü; Ders 1.3'teki turnike diyagramındaki her kutu bir fonksiyon, her ok bir çağrı. Ders 18.11'de bir durum makinesini `switch` ve tablo olarak iki biçimde üretmiştik; bu, üçüncü bir biçim (Ders 18.12'deki doğrudan kodlanmış DFA'nın, re2c'nin ürettiği biçim) ve onu kimse tasarlamadı.

İki kusur da görülüyor. Koşulu `#t` olan geçişlerde `(if #t ...)` yerine doğrudan çağrı var (Ders 20.5'teki "sabite inen sınama"), ama `atamalar-3` gibi `deg`'i olduğu gibi döndüren küçük fonksiyonlar kaldı: boş atama listesi, kopyalama kuralı yüzünden açılmak yerine özelleştirildi. Kural ihtiyatlı; `atamalar`'ın gövdesinde `deg` iki kez kullanılıyor ama hangi kolun seçileceği (liste boş mu?) özelleştirme anında belli. C derleyicisi bu fonksiyonları satır içine aldığı için hız bedeli yok.

## 4. İkinci projeksiyon: durum makinesi derleyicisi

Ders 20.6'nın `cogen`'i yorumlayıcı alıp derleyici veriyor. Yeni yorumlayıcıyı ona verelim:

```text
$ ./kd bta makine.s0 calistir SD -genel > makine.ann
$ ./kd calistir cogen.s0 mix-1 "($(cat makine.ann) calistir)" > mderleyici.s0
749135 adim, 0.017 s
$ grep -c "^(define" mderleyici.s0
162
```

17 milisaniyede 162 fonksiyonluk bir **durum makinesi derleyicisi**. `cogen` bu yorumlayıcıyı daha önce hiç görmedi; Ders 20.6'da akış dili için ne yaptıysa burada da onu yaptı.

```text
$ ./kd calistir mderleyici.s0 mix-1 "($(cat turnike.mk))" > turnike_p2.s0
13874 adim, 0.000 s
$ cmp turnike_hedef.s0 turnike_p2.s0 && echo AYNI
AYNI
$ ./kd calistir mix.s0 mix "$(cat makine.ann)" calistir "($(cat turnike.mk))" > /dev/null
188271 adim, 0.002 s
```

Derleyici turnikeyi birinci projeksiyonla karakteri karakterine aynı derliyor ve bunu genel `mix`'ten 13,6 kat az adımda yapıyor. Turnikeyi hiç bilmeyen ikinci bir makine:

```text
((sure) Kirmizi
 (Kirmizi (tik () (< 28 sure) Yesil ((sure 0)))
          (tik () #t Kirmizi ((sure (+ sure 1)))))
 (Yesil   (tik () (< 23 sure) Sari ((sure 0)))
          (yaya () (< 9 sure) Sari ((sure 0)))
          (tik () #t Yesil ((sure (+ sure 1)))))
 (Sari    (tik () (< 3 sure) Kirmizi ((sure 0)))
          (tik () #t Sari ((sure (+ sure 1))))))
```

```text
$ ./kd calistir mderleyici.s0 mix-1 "($(cat lamba.mk))" > lamba_hedef.s0
12989 adim, 0.000 s
$ ./kd calistir lamba_hedef.s0 calistir-1 '((tik) (tik) (yaya) (tik))'
(Kirmizi 3 3)
86 adim, 0.000 s
$ ./kd calistir makine.s0 calistir "$(cat lamba.mk)" '((tik) (tik) (yaya) (tik))'
(Kirmizi 3 3)
546 adim, 0.000 s
```

Trafik lambası 15 fonksiyona derlendi; aynı olaylarla yorumlayıcıyla aynı sonuç, 6 kat az adım. `Kirmizi`'de `yaya` geçişi olmadığı için o olay yok sayıldı.

Zincir şimdi tam: Faz 18'de **iki** program yazmıştık, bir yorumlayıcı (`prot` yorumlama kipi) ve bir üretici (`prot c`); ikisinin aynı anlamı taşıdığını sınamak için Ders 18.19'da fark testleri yazdık. Burada **bir** program yazdık, yorumlayıcı; üreticiyi `cogen` türetti ve aynı anlamı taşıması bir teorem: ⟦derleyici⟧(m) = ⟦mix⟧(yorumlayıcı, m) ve ⟦⟦mix⟧(yorumlayıcı, m)⟧(olaylar) = ⟦yorumlayıcı⟧(m, olaylar).

## 5. C'ye

S0'dan C'ye çevirmek için `kd c` var. S0'ın değerleri tipsiz (bir değişken bir sayı da olabilir bir liste de), bu yüzden C'de her değer 64 bitlik **etiketli bir sözcük**: en düşük bit 1 ise sayı (`(n << 1) | 1`), 0 ise bir hücreye işaretçi (hücreler 8 baytlık sınırlara hizalı olduğu için işaretçilerin en düşük biti her zaman 0; Faz 4'teki hizalama burada bir bit kazandırıyor). Toplama, etiketi bozmadan tek komut: (2*a* + 1) + (2*b* + 1) − 1 = 2(*a* + *b*) + 1.

```c
typedef intptr_t V;
#define SAYI(n) ((V)(((intptr_t)(n) << 1) | 1))
#define NUM(v) ((intptr_t)(v) >> 1)
static inline V kd_topla(V a, V b) { return a + b - 1; }
static inline V kd_carp(V a, V b) { return SAYI(NUM(a) * NUM(b)); }
```

Çeviri, Ders 18.6'daki `ifade_c` gibi bir katlama: her S0 ifadesi bir C ifadesi, `if` bir `?:`, her fonksiyon tek bir `return`; sabit listeler (`'(0 0)`) program başında bir kez kurulup `K[]` dizisinden okunuyor:

```c
/* ---------------- C arka ucu (Ders 20.7) ---------------- */
static const char *c_adi(D *s, char on) {       /* S0 adini C tanimlayicisina cevir: f_ fonksiyon, v_ degisken */
    static char b[8][256]; static int k; char *o = b[k++ % 8]; int n = 0;
    o[n++] = on; o[n++] = '_';
    for (const char *p = s->ad; *p && n < 250; p++) {
        if (isalnum((unsigned char)*p) || *p == '_') o[n++] = *p;
        else if (*p == '-') o[n++] = '_';
        else if (*p == '?') { o[n++] = '_'; o[n++] = 'p'; }
        else if (*p == '!') { o[n++] = '_'; o[n++] = 'x'; }
        else n += sprintf(o + n, "_%02x", (unsigned char)*p);
    }
    o[n] = 0; return o;
}
#define c_ad(s) c_adi(s, 'v')
#define c_fad(s) c_adi(s, 'f')
static D *c_sabitler; static int c_nsabit;
static int c_sabit(D *v) {                       /* sabit S-ifadeyi bir kez kur, numarasini ver */
    int i = 0; for (D *l = c_sabitler; l != NIL; l = l->d, i++) if (esit(l->a, v)) return c_nsabit - 1 - i;
    c_sabitler = cons(v, c_sabitler); return c_nsabit++;
}
static void c_ifade(FILE *o, D *e, D *adlar) {
    if (e->tur == SEMBOL) { fputs(c_ad(e), o); return; }
    if (e->tur == SAYI) { fprintf(o, "SAYI(%ldL)", e->n); return; }
    if (e == T) { fputs("DOGRU", o); return; }
    if (e == F) { fputs("YANLIS", o); return; }
    if (e == NIL) { fputs("BOS", o); return; }
    if (e->a == S_QUOTE) { D *v = CADR(e); if (v->tur == SAYI || v == T || v == F || v == NIL) c_ifade(o, v, adlar); else fprintf(o, "K[%d]", c_sabit(v)); return; }
    if (e->a == S_LET) {                         /* GNU deyim ifadesi: ({ V y = e; govde; }) */
        D *b = car(CADR(e));
        fprintf(o, "({ V %s = ", c_ad(car(b))); c_ifade(o, CADR(b), adlar); fputs("; ", o); c_ifade(o, CADDR(e), adlar); fputs("; })", o); return;
    }
    if (e->a == S_IF) { fputs("(", o); c_ifade(o, CADR(e), adlar); fputs(" != YANLIS ? ", o); c_ifade(o, CADDR(e), adlar); fputs(" : ", o); c_ifade(o, CADDDR(e), adlar); fputs(")", o); return; }
    int p = ilkel_no(e->a);
    if (p >= 0) fprintf(o, "kd_%s(", (const char *[]){"topla", "cikar", "carp", "bol", "kalan", "esit", "kucuk", "car", "cdr", "cons", "null", "pair", "eq", "equal", "ad", "sayimi", "sembolmu", "genellestir"}[p]);
    else fprintf(o, "%s(", c_fad(e->a));
    for (D *a = e->d; a != NIL; a = a->d) { c_ifade(o, a->a, adlar); if (a->d != NIL) fputs(", ", o); }
    fputc(')', o);
}
static void c_uret(D *prog) {
    program_yukle(prog);
    c_sabitler = NIL; c_nsabit = 0;
    char *govde; size_t n; FILE *o = open_memstream(&govde, &n);
    for (int i = 0; i < nfonk; i++) {
        fprintf(o, "static V %s(", c_fad(fonk[i].ad));
        for (D *p = fonk[i].param; p != NIL; p = p->d) fprintf(o, "V %s%s", c_ad(p->a), p->d != NIL ? ", " : "");
        if (fonk[i].param == NIL) fputs("void", o);
        fprintf(o, ") {\n    return ");
        c_ifade(o, fonk[i].govde, fonk[i].param);
        fprintf(o, ";\n}\n");
    }
    fclose(o);
    printf("/* kd c tarafindan uretildi */\n#include \"kd_rt.h\"\n");
    printf("static V K[%d];\n", c_nsabit ? c_nsabit : 1);
    for (int i = 0; i < nfonk; i++) {
        printf("static V %s(", c_fad(fonk[i].ad));
        for (D *p = fonk[i].param; p != NIL; p = p->d) printf("V%s", p->d != NIL ? ", " : "");
        if (fonk[i].param == NIL) printf("void");
        printf(");\n");
    }
    fputs(govde, stdout);
    printf("static void sabitleri_kur(void) {\n");
    int i = c_nsabit - 1;
    for (D *l = c_sabitler; l != NIL; l = l->d, i--) { printf("    K[%d] = kd_oku(\"", i); yaz(stdout, l->a); printf("\");\n"); }
    printf("}\n");
}
```

```c
static V f_gecisler_2(V v_deg, V v_olay, V v_kalan, V v_n) {
    return (kd_eq(kd_car(v_olay), K[2]) != YANLIS ? (kd_kucuk(SAYI(49L), kd_topla(kd_car(v_deg), kd_car(kd_cdr(v_olay)))) != YANLIS ? f_dongu_4(f_atamalar_3(kd_cons(kd_cikar(kd_topla(kd_car(v_deg), kd_car(kd_cdr(v_olay))), SAYI(50L)), kd_cdr(v_deg)), kd_cdr(v_olay)), v_kalan, kd_topla(v_n, SAYI(1L))) : f_gecisler_5(v_deg, v_olay, v_kalan, v_n)) : f_gecisler_5(v_deg, v_olay, v_kalan, v_n));
}
```

Her çağrı kuyruk konumunda (`return f(...)`); Clang `-O2` bunları atlamalara çeviriyor ve bir milyon olaylık zincir yığını büyütmüyor. Fonksiyonlar arası atlamalar, Ders 18.11'deki `switch`'in `case`'leri arasındaki atlamaların aynısı.

Aynı C çalışma zamanıyla iki programı ölçelim: `makine.s0`'ın kendisini C'ye çevirip makineyi veri olarak vermek (C'de yazılmış bir yorumlayıcı) ve turnikenin artık programını C'ye çevirmek. Bir milyon rastgele olay (Ders 18.6'daki gibi xorshift ile, dört olaydan biri, `jeton` parametresi −5 ile 24 arası), beş ölçümün en iyisi, üç tekrar:

```text
$ ./yorum_olc "$(cat turnike.mk)" 1000000
(Kilitli 500778 46 11999)   olay basina 12.75 ns
$ ./ozel_olc "$(cat turnike.mk)" 1000000
(Kilitli 500778 46 11999)   olay basina 5.17 ns
```

| Uygulama | olay başına |
| --- | --- |
| `makine.s0`, C'ye çevrilmiş yorumlayıcı | 12,5–14,1 ns |
| birinci projeksiyon, C'ye çevrilmiş | 5,2–7,1 ns |
| Ders 18.6, `prot` yorumlayıcısı | 11,5 ns |
| Ders 18.6, `prot c`'nin ürettiği kod | 3,8 ns |

İki program aynı son durumu, aynı geçiş sayısını (500 778) ve aynı değişken değerlerini verdi. Otomatik derleme yorumlayıcıyı yaklaşık 2,4 kat hızlandırdı. Ders 18.6'daki elle yazılmış üretici 3 kat hızlandırmıştı ve mutlak olarak hâlâ daha hızlı. (Ölçüm koşulları birebir aynı değil: Ders 18.6'nın olayları bir dizide, buradakiler bir bağlı listede; makineler aynı.)

## 6. Fark nereden geliyor?

Elle yazılmış üretici ile otomatik derleyicinin **kontrol akışı** neredeyse aynı: durum başına bir dal, geçiş başına bir sınama. Fark **veri gösteriminde**:

| | `prot c` (Ders 18.6) | birinci projeksiyon |
| --- | --- | --- |
| değişkenler | `struct` alanları, yerinde güncellenir | bir liste; her atamada `cons` ile yeni liste |
| olay | bir `enum` tamsayısı | bir sembol, `eq?` ile karşılaştırılır |
| olay parametresi | `p[0]` | `(car (cdr olay))` |
| geçiş sayacı | `int` | etiketli sayı |

Özelleştirici yorumlayıcının **verdiği** gösterimi koruyor: yorumlayıcı değişkenleri bir listede tutuyorsa artık program da öyle tutuyor. Liste yerine ayrı değişkenler kullanmak (Ders 20.6'da adını andığımız arity raising), değişmezleri yerinde güncellemek (atama yok, ama değişkenler artık fonksiyonların parametreleri olabilir), sembolleri küçük tamsayılara çevirmek: bunların hepsi özelleştiricinin bilmediği, alana özgü kararlar. Elle yazılmış bir üreticinin üstünlüğü tam olarak bu kararlar.

Ama bedeli de var: `prot c` yüzlerce satır ve Ders 18.19'daki fark testleri, yorumlayıcıyla tutarlılığını ancak sınayarak gösterebiliyor. Bu dersin derleyicisi yorumlayıcıdan **türetildi**; tutarlılık inşa gereği. Gerçek sistemler iki yolu birleştiriyor:

- **Truffle ve GraalVM** (Oracle, Würthinger ve diğerleri, 2013–2017): dil uygulayıcısı yalnızca bir AST yorumlayıcısı yazıyor; GraalVM bu yorumlayıcıyı çalışma anında, sık çalışan programa **kısmi değerlendirerek** makine koduna derliyor. Birinci Futamura projeksiyonu bir JIT olarak; JavaScript, Python, Ruby ve R'nin GraalVM uygulamaları böyle.
- **PyPy** (Bolz ve diğerleri, 2009): RPython'da yazılmış bir Python yorumlayıcısından, yorumlayıcının **izini** süren bir JIT üretiliyor (meta-tracing). Kısmi değerlendirme değil ama aynı fikir: JIT elle değil yorumlayıcıdan türetiliyor.
- **Veri gösterimi ipuçları**: iki sistemde de yorumlayıcı yazarı, özelleştiriciye hangi değerin sabit kalacağını (`@CompilationFinal`), hangi döngünün açılacağını (`@ExplodeLoop`) bildiren işaretler koyuyor. Ders 20.5'teki `genellestir` işaretinin ters yönlüsü: "bunu statik tut".

---

## Alıştırmalar

**1** – `makine.s0`'yu, `dongu`'nun `d` parametresini dinamik yapacak şekilde değiştir (örneğin `(genellestir (car (cdr m)))`). Birinci projeksiyonun çıktısı nasıl değişir? Hızı?

**2** – Turnikeye 20 durum ekle (her biri bir sonrakine `tik` ile geçen bir zincir). Artık programın fonksiyon sayısı nasıl büyür? Yorumlayıcının olay başına süresi ile artık programınki nasıl değişir?

**3** – Değişken listesini arity raising ile ayırmak için yorumlayıcıyı nasıl yazardın? (İpucu: değişken sayısı makineden belli, yani statik.) S0'ın fonksiyonlarının sabit sayıda parametresi olması burada neden bir engel?

**4** – Truffle'da yorumlayıcı yazarı bir düğümün alt düğümlerini `@CompilationFinal` ile işaretliyor. Bu işaret, Ders 20.5'teki BTA'nın hangi bilgisini yerine koyuyor?

<details>
<summary>Cevaplar</summary>

**1** – `d` dinamik olunca `durum-bul`'un sonucu (o durumun geçiş listesi) da dinamik olur; uyum kuralıyla geçişler, ifadeler ve değişken adları da dinamikleşir. Denediğimizde özelleştirme önce `hata: car: cons degil: ()` ile duruyor: `bul` artık dinamik bir adı statik `adlar` listesinde arıyor, her adımda dinamik bir sınamanın kolunda kendini özelleştiriyor ve listenin sonuna gelince `(car '())`'ı **statik olarak** hesaplıyor (Ders 20.6'daki spekülatif değerlendirme tuzağının aynısı). `bul`'a bir "liste bitti" kolu eklenince özelleştirme biter, ama artık program o anki durumun geçişlerini çalışma anında listede arayan bir döngüdür: yorumlayıcının kendisine çok yakın, hız kazancının büyük kısmı kaybolur. Durum adını yeniden statik yapmak için Ders 20.6'daki **hile** gerekir: dinamik `d`'yi statik durum listesinde dolaşıp karşılaştırmak, her kolda o durumun statik geçişleriyle devam etmek. Durumların sonlu ve statik bir kümeden gelmesi, hilenin uygulanabilmesinin koşulu.

**2** – Her yeni durum bir `dongu-k` ve geçişleri kadar `gecisler-k` ekler: doğrusal büyüme. Artık programın olay başına süresi neredeyse değişmez, çünkü her olayda yalnızca o anki durumun birkaç sınaması yapılıyor ve durum zaten kontrol akışında. Yorumlayıcı da o anki durumun geçişlerine bakıyor; ama `durum-bul` her olayda durum listesini baştan dolaşıyor ve bu, durum sayısıyla doğrusal: yorumlayıcı yavaşlar, artık program yavaşlamaz.

**3** – Değişkenleri tek liste yerine sabit sayıda parametre olarak taşımak; ama S0'da bir fonksiyonun parametre sayısı programda yazılı, makineye göre değişemez. Arity raising'i özelleştirici yapmalı: statik **yapısı** belli (uzunluğu statik), elemanları dinamik bir listeyi, artık fonksiyonda ayrı parametrelere bölmek. Bu, "kısmen statik yapılar" (partially static structures) denen bir BTA genişlemesi gerektiriyor: bir değerin kendisi değil, şekli statik.

**4** – Bir değerin statik olduğu bilgisini. BTA bunu programdan **çıkarıyor**; Truffle'da yorumlayıcı yazarı **bildiriyor**, çünkü JIT'in bütün bir analiz yapacak zamanı yok ve Java'nın nesne yönelimli, yan etkili kodunda böyle bir analiz çok daha zor. Kısmi değerlendiricinin kararlarını programcının bildirimlerine bırakmak, Ders 20.8'deki çok aşamalı programlamaya giden yol: bağlama zamanlarını programın kendisinde, açıkça yazmak.

</details>

---

## Kaynaklar

- Neil D. Jones, Carsten K. Gomard ve Peter Sestoft, *Partial Evaluation and Automatic Program Generation*, Prentice Hall, 1993, Bölüm 6 ve 7.
- Thomas Würthinger ve diğerleri, "One VM to Rule Them All", *Onward!* 2013.
- Thomas Würthinger ve diğerleri, "Practical Partial Evaluation for High-Performance Dynamic Language Runtimes", *PLDI* 2017.
- Carl Friedrich Bolz, Antonio Cuni, Maciej Fijałkowski ve Armin Rigo, "Tracing the Meta-Level: PyPy's Tracing JIT Compiler", *ICOOOLPS* 2009.
- Martin Fowler, *Domain-Specific Languages*, Addison-Wesley, 2010, Bölüm 51 ("State Machine").

**Sıradaki ders:** Çok aşamalı programlama. Bağlama zamanlarını bir analize bırakmak yerine programın içinde, tiplerle yazmak: kod değerleri, `quote`, `splice` ve `run`; C'de tipli bir kod üretme kütüphanesi.

---

## Ek: kd'nin tam kaynağı

<details>
<summary>kd.c</summary>

```c
/* kd.c: kisimsal degerlendirme tezgahi (Ders 20.4-20.7, 20.20).
   S0: birinci dereceden, yan etkisiz, S-ifadeli kucuk bir dil.
     program  ::= (define (f x ...) e) ...
     e        ::= sayi | #t | #f | x | (quote d) | (if e e e) | (op e ...) | (f e ...)
     op       ::= + - * / % = < car cdr cons null? pair? eq? equal? ad number? symbol?
   kullanim:
     kd calistir prog.s0 f arg ...            programi calistir (arg: S-ifade)
     kd cevrimici prog.s0 f arg|? ...         cevrimici ozellestirme (? = dinamik)
     kd bta prog.s0 f SD.. [-genel]           baglama zamani analizi, isaretli program
     kd ozel prog.s0 f arg|? ... [-genel]     bta + cevrimdisi ozellestirme
     kd mix isaretli.s0 f arg|? ...           isaretli programi dogrudan ozellestir
     kd c prog.s0 f                           S0 programini C'ye cevir                   */
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

/* ---------------- degerler ---------------- */
typedef struct D D;
enum { SAYI, SEMBOL, CONS, BOS, DOGRU, YANLIS };
struct D { int tur; union { long n; const char *ad; struct { D *a, *d; }; }; };
static D *yeni(int tur) {
    static D *blok; static int kalan;
    if (!kalan) { blok = malloc(sizeof(D) * 65536); kalan = 65536; }
    kalan--; D *x = blok++; x->tur = tur; return x;
}
static D BOS_D = {BOS, {0}}, DOGRU_D = {DOGRU, {0}}, YANLIS_D = {YANLIS, {0}};
static D *const NIL = &BOS_D, *const T = &DOGRU_D, *const F = &YANLIS_D;
static D *sayi(long n) { D *x = yeni(SAYI); x->n = n; return x; }
static D *cons(D *a, D *d) { D *x = yeni(CONS); x->a = a; x->d = d; return x; }
static void hata(const char *m, D *x);
static D *car(D *x) { if (x->tur != CONS) hata("car: cons degil", x); return x->a; }
static D *cdr(D *x) { if (x->tur != CONS) hata("cdr: cons degil", x); return x->d; }
#define CADR(x) car(cdr(x))
#define CDDR(x) cdr(cdr(x))
#define CADDR(x) car(cdr(cdr(x)))
#define CADDDR(x) car(cdr(cdr(cdr(x))))
static D *L2(D *a, D *b) { return cons(a, cons(b, NIL)); }
static D *L3(D *a, D *b, D *c) { return cons(a, L2(b, c)); }
static D *L4(D *a, D *b, D *c, D *d) { return cons(a, L3(b, c, d)); }
static int uzunluk(D *l) { int n = 0; for (; l->tur == CONS; l = l->d) n++; return n; }
static D *ters(D *l) { D *r = NIL; for (; l != NIL; l = l->d) r = cons(l->a, r); return r; }

#define SEMBOL_TABLOSU 4096
static D *stab[SEMBOL_TABLOSU];
static D *sembol(const char *ad) {
    unsigned h = 5381; for (const char *p = ad; *p; p++) h = h * 33 + (unsigned char)*p;
    for (unsigned i = h % SEMBOL_TABLOSU;; i = (i + 1) % SEMBOL_TABLOSU) {
        if (!stab[i]) { D *x = malloc(sizeof *x); x->tur = SEMBOL; x->ad = strdup(ad); return stab[i] = x; }
        if (!strcmp(stab[i]->ad, ad)) return stab[i];
    }
}
static int esit(D *x, D *y) {                     /* equal?: yapisal esitlik */
    if (x == y) return 1;
    if (x->tur != y->tur) return 0;
    if (x->tur == SAYI) return x->n == y->n;
    if (x->tur == CONS) return esit(x->a, y->a) && esit(x->d, y->d);
    return 0;
}

/* ---------------- okuyucu ve yazici ---------------- */
static const char *g;
static void bosluk(void) {
    for (;;) {
        while (isspace((unsigned char)*g)) g++;
        if (*g == ';') { while (*g && *g != '\n') g++; continue; }
        return;
    }
}
static D *S_QUOTE;
static D *oku(void);
static D *liste_oku(void) {
    bosluk();
    if (*g == ')') { g++; return NIL; }
    if (!*g) { fprintf(stderr, "beklenmeyen dosya sonu\n"); exit(1); }
    D *a = oku();
    return cons(a, liste_oku());
}
static D *oku(void) {
    bosluk();
    if (!*g) return NULL;
    if (*g == '(') { g++; return liste_oku(); }
    if (*g == '\'') { g++; return L2(S_QUOTE, oku()); }
    char b[256]; int n = 0;
    while (*g && !isspace((unsigned char)*g) && *g != '(' && *g != ')' && n < 255) b[n++] = *g++;
    b[n] = 0;
    if (!strcmp(b, "#t")) return T;
    if (!strcmp(b, "#f")) return F;
    if (isdigit((unsigned char)b[0]) || (b[0] == '-' && isdigit((unsigned char)b[1]))) return sayi(strtol(b, 0, 10));
    return sembol(b);
}
static D *metinden(const char *s) { const char *e = g; g = s; D *x = oku(); g = e; return x; }
static D *dosya_oku(const char *yol) {          /* dosyadaki butun ifadelerin listesi */
    FILE *f = fopen(yol, "rb");
    if (!f) { perror(yol); exit(1); }
    fseek(f, 0, SEEK_END); long n = ftell(f); fseek(f, 0, SEEK_SET);
    char *m = malloc(n + 1); n = (long)fread(m, 1, n, f); m[n] = 0; fclose(f);
    const char *e = g; g = m;
    D *bas = NIL, **son = &bas;
    for (D *x; (x = oku()); ) { *son = cons(x, NIL); son = &(*son)->d; }
    g = e; return bas;
}
static void yaz(FILE *o, D *x) {
    switch (x->tur) {
    case SAYI: fprintf(o, "%ld", x->n); return;
    case SEMBOL: fputs(x->ad, o); return;
    case BOS: fputs("()", o); return;
    case DOGRU: fputs("#t", o); return;
    case YANLIS: fputs("#f", o); return;
    case CONS:
        if (x->a == S_QUOTE && x->d->tur == CONS && x->d->d == NIL) { fputc('\'', o); yaz(o, x->d->a); return; }
        fputc('(', o);
        for (;;) {
            yaz(o, x->a); x = x->d;
            if (x->tur == CONS) { fputc(' ', o); continue; }
            if (x != NIL) { fputs(" . ", o); yaz(o, x); }
            break;
        }
        fputc(')', o);
    }
}
static void hata(const char *m, D *x) { fprintf(stderr, "hata: %s: ", m); yaz(stderr, x); fputc('\n', stderr); exit(1); }
static int genislik(D *x) {                      /* duz yazildiginda kac karakter */
    char *s; size_t n; FILE *o = open_memstream(&s, &n); yaz(o, x); fclose(o); free(s); return (int)n;
}
static void guzel(FILE *o, D *x, int girinti) {   /* uzun listeleri alt alta yaz */
    if (x->tur != CONS || girinti + genislik(x) <= 100 || (x->a == S_QUOTE)) { yaz(o, x); return; }
    fputc('(', o); yaz(o, x->a);
    int ic = girinti + 2;
    D *l = x->d;
    if (x->a->tur == SEMBOL && !strcmp(x->a->ad, "define") && l != NIL) { fputc(' ', o); yaz(o, l->a); l = l->d; }
    for (; l != NIL; l = l->d) { fprintf(o, "\n%*s", ic, ""); guzel(o, l->a, ic); }
    fputc(')', o);
}

/* ---------------- programlar ---------------- */
static D *S_IF, *S_DEFINE, *S_LAMBDA, *S_LET;
typedef struct { D *ad, *param, *govde; int np; } Fonk;
static Fonk fonk[2048]; static int nfonk;
static Fonk *fonk_bul(D *ad) { for (int i = 0; i < nfonk; i++) if (fonk[i].ad == ad) return &fonk[i]; return NULL; }
static void program_yukle(D *prog) {
    nfonk = 0;
    for (; prog != NIL; prog = prog->d) {
        D *t = prog->a;                           /* (define (f x ...) e) */
        if (t->tur != CONS || car(t) != S_DEFINE) hata("define bekleniyordu", t);
        Fonk *f = &fonk[nfonk++];
        f->ad = car(CADR(t)); f->param = cdr(CADR(t)); f->govde = CADDR(t); f->np = uzunluk(f->param);
    }
}

/* ilkel islemler */
enum { P_TOPLA, P_CIKAR, P_CARP, P_BOL, P_KALAN, P_ESIT, P_KUCUK, P_CAR, P_CDR, P_CONS, P_NULL, P_PAIR, P_EQ, P_EQUAL, P_AD, P_SAYIMI, P_SEMBOLMU, P_GENEL, P_SAYI };
static const char *const ilkel_ad[] = {"+", "-", "*", "/", "%", "=", "<", "car", "cdr", "cons", "null?", "pair?", "eq?", "equal?", "ad", "number?", "symbol?", "genellestir"};
static D *ilkel_sembol[P_SAYI];
static int ilkel_no(D *s) { for (int i = 0; i < P_SAYI; i++) if (ilkel_sembol[i] == s) return i; return -1; }
static long adim;                                 /* yorumlayicinin ilkel+cagri sayaci */
static D *ilkel_uygula(int p, D **a) {
    adim++;
    switch (p) {
    case P_TOPLA: return sayi(a[0]->n + a[1]->n);
    case P_CIKAR: return sayi(a[0]->n - a[1]->n);
    case P_CARP: return sayi(a[0]->n * a[1]->n);
    case P_BOL: if (!a[1]->n) hata("sifira bolme", a[0]); return sayi(a[0]->n / a[1]->n);
    case P_KALAN: if (!a[1]->n) hata("sifira bolme", a[0]); return sayi(a[0]->n % a[1]->n);
    case P_ESIT: return a[0]->n == a[1]->n ? T : F;
    case P_KUCUK: return a[0]->n < a[1]->n ? T : F;
    case P_CAR: return car(a[0]);
    case P_CDR: return cdr(a[0]);
    case P_CONS: return cons(a[0], a[1]);
    case P_NULL: return a[0] == NIL ? T : F;
    case P_PAIR: return a[0]->tur == CONS ? T : F;
    case P_EQ: return (a[0] == a[1] || (a[0]->tur == SAYI && a[1]->tur == SAYI && a[0]->n == a[1]->n)) ? T : F;
    case P_EQUAL: return esit(a[0], a[1]) ? T : F;
    case P_GENEL: return a[0];                   /* calisma aninda ozdeslik; BTA icin "dinamik yap" */
    case P_SAYIMI: return a[0]->tur == SAYI ? T : F;
    case P_SEMBOLMU: return a[0]->tur == SEMBOL ? T : F;
    case P_AD: { char b[256]; snprintf(b, sizeof b, "%s-%ld", a[0]->ad, a[1]->n); return sembol(b); }
    }
    return NIL;
}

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

/* ---------------- baglama zamani analizi (Ders 20.5) ---------------- */
/* bt[f][i]: 1 = dinamik. sonuc[f]: govdenin sonucu dinamik mi. */
static int bt[2048][64], sonuc_bt[2048], genellestir, degisti;
static Fonk *simdiki;
static int param_no(Fonk *f, D *x) { int i = 0; for (D *p = f->param; p != NIL; p = p->d, i++) if (p->a == x) return i; return -1; }
static void dinamik_yap(int *h) { if (!*h) { *h = 1; degisti = 1; } }
/* genellestirme sezgisi: dinamik kontrol altinda bir statik parametreye aritmetikle ya da cons ile
   buyuyen bir deger gidiyorsa (sayac, biriktirici) o parametre sinirsiz cok deger alabilir: dinamik yap.
   car/cdr ve fonksiyon cagrilari, statik verinin bir parcasini secmek sayilir (sinirli). */
static int buyuyen(D *e) {
    if (e->tur != CONS || e->a == S_QUOTE) return 0;
    int p = ilkel_no(e->a);
    if (p == P_TOPLA || p == P_CIKAR || p == P_CARP || p == P_CONS) return 1;
    for (D *l = e->d; l != NIL; l = l->d) if (buyuyen(l->a)) return 1;
    return 0;
}
static int statik_fonk(int fi) { for (int i = 0; i < fonk[fi].np; i++) if (bt[fi][i]) return 0; return 1; }
/* dallanan[f]: f'nin govdesi (acilan cagrilar dahil) dinamik bir if'e ulasabiliyor mu?
   Ulasamiyorsa f'nin butun ozyinelemesi statik kontrol altindadir; acmak guvenlidir. */
static int dallanan[2048];
static int ozel_mi(int dk, int fi) { return dk && !statik_fonk(fi) && dallanan[fi]; }
static int bta_ifade(D *e, int dk) {
    if (e->tur == SEMBOL) return bt[simdiki - fonk][param_no(simdiki, e)];
    if (e->tur != CONS || e->a == S_QUOTE) return 0;
    if (e->a == S_IF) {
        int k = bta_ifade(CADR(e), dk);
        if (k) dinamik_yap(&dallanan[simdiki - fonk]);
        int a = bta_ifade(CADDR(e), dk || k), b = bta_ifade(CADDDR(e), dk || k);
        return k | a | b;
    }
    int d[64], n = 0, herhangi = 0;
    for (D *a = e->d; a != NIL; a = a->d) { d[n] = bta_ifade(a->a, dk); herhangi |= d[n]; n++; }
    if (ilkel_no(e->a) == P_GENEL) return 1;
    if (ilkel_no(e->a) >= 0) return herhangi;
    Fonk *f = fonk_bul(e->a);
    if (!f) hata("tanimsiz fonksiyon", e->a);
    int fi = (int)(f - fonk); D *a = e->d;
    for (int i = 0; i < n; i++, a = a->d) {
        if (d[i]) dinamik_yap(&bt[fi][i]);
        else if (dk && genellestir && !statik_fonk(fi) && buyuyen(a->a)) dinamik_yap(&bt[fi][i]);
    }
    if (ozel_mi(dk, fi)) { dinamik_yap(&sonuc_bt[fi]); return 1; }   /* dinamik kontrol altinda: ozellestir */
    if (dallanan[fi]) dinamik_yap(&dallanan[simdiki - fonk]);         /* acilan cagri dallanmayi tasir */
    return sonuc_bt[fi];                          /* ac (unfold); butun parametreleri statikse tamamen hesaplanir */
}
static void bta(Fonk *giris, const char *bolum) {
    memset(bt, 0, sizeof bt); memset(sonuc_bt, 0, sizeof sonuc_bt); memset(dallanan, 0, sizeof dallanan);
    for (int i = 0; i < giris->np; i++) bt[giris - fonk][i] = bolum[i] == 'D';
    sonuc_bt[giris - fonk] = 1;
    do {
        degisti = 0;
        for (int i = 0; i < nfonk; i++) {
            simdiki = &fonk[i];
            if (bta_ifade(fonk[i].govde, 0)) dinamik_yap(&sonuc_bt[i]);
            for (int j = 0; j < fonk[i].np; j++) if (bt[i][j]) dinamik_yap(&sonuc_bt[i]);   /* dinamik parametre: sonuc kod */
        }
    } while (degisti);
}
/* isaretleme: iki seviyeli program */
static D *A_SABIT, *A_SDEG, *A_DDEG, *A_SOP, *A_DOP, *A_LIFT, *A_SIF, *A_DIF, *A_ACIL, *A_OZEL;
static D *isaretle(D *e, int dk, int *d);
static D *dinamik_olarak(D *e, int dk) { int d; D *x = isaretle(e, dk, &d); return d ? x : L2(A_LIFT, x); }
static D *isaretle(D *e, int dk, int *d) {
    if (e->tur == SEMBOL) { int i = param_no(simdiki, e); *d = bt[simdiki - fonk][i]; return L2(*d ? A_DDEG : A_SDEG, e); }
    if (e->tur != CONS) { *d = 0; return L2(A_SABIT, e); }
    if (e->a == S_QUOTE) { *d = 0; return L2(A_SABIT, CADR(e)); }
    if (e->a == S_IF) {
        int k; D *t = isaretle(CADR(e), dk, &k);
        if (k) { *d = 1; return L4(A_DIF, t, dinamik_olarak(CADDR(e), 1), dinamik_olarak(CADDDR(e), 1)); }
        int a, b; D *x = isaretle(CADDR(e), dk, &a), *y = isaretle(CADDDR(e), dk, &b);
        *d = a | b;
        if (*d && !a) x = L2(A_LIFT, x);
        if (*d && !b) y = L2(A_LIFT, y);
        return L4(A_SIF, t, x, y);
    }
    int p = ilkel_no(e->a);
    if (p == P_GENEL) { *d = 1; return dinamik_olarak(CADR(e), dk); }
    if (p >= 0) {
        int herhangi = 0, di[64], n = 0; D *x[64];
        for (D *a = e->d; a != NIL; a = a->d) { x[n] = isaretle(a->a, dk, &di[n]); herhangi |= di[n]; n++; }
        D *l = NIL;
        for (int i = n - 1; i >= 0; i--) l = cons(herhangi && !di[i] ? L2(A_LIFT, x[i]) : x[i], l);
        *d = herhangi;
        return cons(herhangi ? A_DOP : A_SOP, cons(e->a, l));
    }
    Fonk *f = fonk_bul(e->a); int fi = (int)(f - fonk);
    D *s = NIL, *dn = NIL; int i = 0;
    for (D *a = e->d; a != NIL; a = a->d, i++) {
        if (bt[fi][i]) dn = cons(dinamik_olarak(a->a, dk), dn);
        else { int di; D *x = isaretle(a->a, dk, &di); if (di) hata("BTA tutarsiz: statik parametreye dinamik arguman", e); s = cons(x, s); }
    }
    int ozel = ozel_mi(dk, fi);
    *d = ozel ? 1 : sonuc_bt[fi];
    return L4(ozel ? A_OZEL : A_ACIL, e->a, ters(s), ters(dn));
}
/* isaretli program: ((f (statik parametreler) (dinamik parametreler) govde) ...) */
static D *isaretli_program(void) {
    D *prog = NIL;
    for (int i = 0; i < nfonk; i++) {
        simdiki = &fonk[i];
        D *s = NIL, *dn = NIL; int j = 0;
        for (D *p = fonk[i].param; p != NIL; p = p->d, j++) { if (bt[i][j]) dn = cons(p->a, dn); else s = cons(p->a, s); }
        int dd; D *govde = sonuc_bt[i] ? dinamik_olarak(fonk[i].govde, 0) : isaretle(fonk[i].govde, 0, &dd);
        prog = cons(L4(fonk[i].ad, ters(s), ters(dn), govde), prog);
    }
    return ters(prog);
}

/* ---------------- cevrimdisi ozellestirici: mix (Ders 20.5-20.6) ---------------- */
/* isaretli programin uzerinde calisir; algoritma mix.s0 ile birebir ayni (Ders 20.6). */
typedef struct { D *ad, *sp, *dp, *govde; } IFonk;
static IFonk ifonk[2048]; static int nifonk;
static IFonk *ifonk_bul(D *ad) { for (int i = 0; i < nifonk; i++) if (ifonk[i].ad == ad) return &ifonk[i]; hata("isaretli programda yok", ad); return NULL; }
static void isaretli_yukle(D *p) {
    nifonk = 0;
    for (; p != NIL; p = p->d) { D *t = p->a; ifonk[nifonk++] = (IFonk){car(t), CADR(t), CADDR(t), CADDDR(t)}; }
}
typedef struct { D *f, *sdeger, *ad; } MKayit;
static MKayit mbellek[200000]; static int nmbellek;
static D *bul_deger(D *x, D *adlar, D *degerler) {
    for (; adlar != NIL; adlar = adlar->d, degerler = degerler->d) if (adlar->a == x) return degerler->a;
    hata("isaretli programda tanimsiz degisken", x); return NULL;
}
static D *indirge(D *e, D *sa, D *sd, D *da, D *dk);
static long sayac_donusen;
/* (ddeg p) isaretli e'nin bir calismasinda en fazla kac kez degerlendirilir (if: kollarin buyugu) */
static int isaretli_sayim(D *p, D *e) {
    D *t = car(e);
    if (t == A_DDEG) return CADR(e) == p;
    if (t == A_SABIT || t == A_SDEG) return 0;
    if (t == A_LIFT) return isaretli_sayim(p, CADR(e));
    if (t == A_SIF || t == A_DIF) {
        int a = isaretli_sayim(p, CADDR(e)), b = isaretli_sayim(p, CADDDR(e));
        return isaretli_sayim(p, CADR(e)) + (a > b ? a : b);
    }
    int n = 0;
    if (t == A_SOP || t == A_DOP) { for (D *l = CDDR(e); l != NIL; l = l->d) n += isaretli_sayim(p, l->a); return n; }
    for (D *l = CADDR(e); l != NIL; l = l->d) n += isaretli_sayim(p, l->a);
    for (D *l = CADDDR(e); l != NIL; l = l->d) n += isaretli_sayim(p, l->a);
    return n;
}
/* sabit kod: sayi, #t, #f ya da (quote ...) */
static int sabit_kod(D *k) { return k->tur == CONS ? k->a == S_QUOTE : k->tur != SEMBOL; }
/* kopyalanabilir kod: degisken, sabit ve bunlardan car, cdr, cons ile kurulanlar */
static int kopyalanabilir(D *k) {
    if (k->tur != CONS) return 1;
    if (k->a == S_QUOTE) return 1;
    if (k->a == S_CAR || k->a == S_CDR) return kopyalanabilir(CADR(k));
    if (k->a == S_CONS) return kopyalanabilir(CADR(k)) && kopyalanabilir(CADDR(k));
    return 0;
}
static D *liste_indirge(D *l, D *sa, D *sd, D *da, D *dk) {
    D *bas = NIL, **son = &bas;
    for (; l != NIL; l = l->d) { *son = cons(indirge(l->a, sa, sd, da, dk), NIL); son = &(*son)->d; }
    return bas;
}
static D *indirge(D *e, D *sa, D *sd, D *da, D *dk) {
    D *t = car(e);
    if (t == A_SABIT) return CADR(e);
    if (t == A_SDEG) return bul_deger(CADR(e), sa, sd);
    if (t == A_DDEG) return bul_deger(CADR(e), da, dk);
    if (t == A_LIFT) return kaldir(indirge(CADR(e), sa, sd, da, dk));
    if (t == A_SOP) {
        D *v = liste_indirge(CDDR(e), sa, sd, da, dk), *a[64]; int n = 0;
        for (; v != NIL; v = v->d) a[n++] = v->a;
        return ilkel_uygula(ilkel_no(CADR(e)), a);
    }
    if (t == A_DOP) return artik_islem(CADR(e), liste_indirge(CDDR(e), sa, sd, da, dk));
    if (t == A_SIF) return indirge(indirge(CADR(e), sa, sd, da, dk) != F ? CADDR(e) : CADDDR(e), sa, sd, da, dk);
    if (t == A_DIF) {
        D *k = indirge(CADR(e), sa, sd, da, dk);
        if (sabit_kod(k)) return indirge(k != F ? CADDR(e) : CADDDR(e), sa, sd, da, dk);   /* sinama sabite indi */
        D *a = indirge(CADDR(e), sa, sd, da, dk);
        D *b = indirge(CADDDR(e), sa, sd, da, dk);
        return L4(S_IF, k, a, b);
    }
    if (t == A_ACIL || t == A_OZEL) {
        D *s = liste_indirge(CADDR(e), sa, sd, da, dk), *d = liste_indirge(CADDDR(e), sa, sd, da, dk);
        if (t == A_ACIL) {
            /* kopyalama kurali: birden cok kullanilan dinamik parametreye kopyalanamayan kod gidiyorsa acma, ozellestir */
            IFonk *f = ifonk_bul(CADR(e));
            int guvenli = 1; D *p = f->dp;
            for (D *k = d; k != NIL && guvenli; k = k->d, p = p->d)
                if (isaretli_sayim(p->a, f->govde) > 1 && !kopyalanabilir(k->a)) guvenli = 0;
            if (guvenli) { sayac_acilim++; return indirge(f->govde, f->sp, s, f->dp, d); }
            sayac_donusen++;
        }
        D *ad = NULL;
        for (int i = 0; i < nmbellek; i++) if (mbellek[i].f == CADR(e) && esit(mbellek[i].sdeger, s)) { ad = mbellek[i].ad; break; }
        if (!ad) {
            if (nmbellek >= sinir) { fprintf(stderr, "ozellestirme siniri (%d) asildi: %s\n", sinir, CADR(e)->ad); exit(1); }
            char b[256]; snprintf(b, sizeof b, "%s-%d", CADR(e)->ad, nmbellek + 1);
            ad = sembol(b); mbellek[nmbellek++] = (MKayit){CADR(e), s, ad}; sayac_ozel++;
        }
        return cons(ad, d);
    }
    hata("bilinmeyen isaret", e); return NULL;
}
static D *mix(D *isaretli, D *f, D *sdeger) {
    isaretli_yukle(isaretli);
    nmbellek = 0;
    char b[256]; snprintf(b, sizeof b, "%s-1", f->ad);
    mbellek[nmbellek++] = (MKayit){f, sdeger, sembol(b)};
    D *prog = NIL;
    for (int i = 0; i < nmbellek; i++) {
        IFonk *g2 = ifonk_bul(mbellek[i].f);
        D *govde = indirge(g2->govde, g2->sp, mbellek[i].sdeger, g2->dp, g2->dp);
        prog = cons(L3(S_DEFINE, cons(mbellek[i].ad, g2->dp), govde), prog);
    }
    return ters(prog);
}

/* ---------------- yazdirma ---------------- */
static void program_yaz(D *p) { for (; p != NIL; p = p->d) { guzel(stdout, p->a, 0); putchar('\n'); } }
static void kullanim(void) {
    fprintf(stderr, "kullanim: kd calistir|cevrimici|bta|ozel|mix|c prog.s0 f ...\n"); exit(2);
}

/* ---------------- C arka ucu (Ders 20.7) ---------------- */
static const char *c_adi(D *s, char on) {       /* S0 adini C tanimlayicisina cevir: f_ fonksiyon, v_ degisken */
    static char b[8][256]; static int k; char *o = b[k++ % 8]; int n = 0;
    o[n++] = on; o[n++] = '_';
    for (const char *p = s->ad; *p && n < 250; p++) {
        if (isalnum((unsigned char)*p) || *p == '_') o[n++] = *p;
        else if (*p == '-') o[n++] = '_';
        else if (*p == '?') { o[n++] = '_'; o[n++] = 'p'; }
        else if (*p == '!') { o[n++] = '_'; o[n++] = 'x'; }
        else n += sprintf(o + n, "_%02x", (unsigned char)*p);
    }
    o[n] = 0; return o;
}
#define c_ad(s) c_adi(s, 'v')
#define c_fad(s) c_adi(s, 'f')
static D *c_sabitler; static int c_nsabit;
static int c_sabit(D *v) {                       /* sabit S-ifadeyi bir kez kur, numarasini ver */
    int i = 0; for (D *l = c_sabitler; l != NIL; l = l->d, i++) if (esit(l->a, v)) return c_nsabit - 1 - i;
    c_sabitler = cons(v, c_sabitler); return c_nsabit++;
}
static void c_ifade(FILE *o, D *e, D *adlar) {
    if (e->tur == SEMBOL) { fputs(c_ad(e), o); return; }
    if (e->tur == SAYI) { fprintf(o, "SAYI(%ldL)", e->n); return; }
    if (e == T) { fputs("DOGRU", o); return; }
    if (e == F) { fputs("YANLIS", o); return; }
    if (e == NIL) { fputs("BOS", o); return; }
    if (e->a == S_QUOTE) { D *v = CADR(e); if (v->tur == SAYI || v == T || v == F || v == NIL) c_ifade(o, v, adlar); else fprintf(o, "K[%d]", c_sabit(v)); return; }
    if (e->a == S_LET) {                         /* GNU deyim ifadesi: ({ V y = e; govde; }) */
        D *b = car(CADR(e));
        fprintf(o, "({ V %s = ", c_ad(car(b))); c_ifade(o, CADR(b), adlar); fputs("; ", o); c_ifade(o, CADDR(e), adlar); fputs("; })", o); return;
    }
    if (e->a == S_IF) { fputs("(", o); c_ifade(o, CADR(e), adlar); fputs(" != YANLIS ? ", o); c_ifade(o, CADDR(e), adlar); fputs(" : ", o); c_ifade(o, CADDDR(e), adlar); fputs(")", o); return; }
    int p = ilkel_no(e->a);
    if (p >= 0) fprintf(o, "kd_%s(", (const char *[]){"topla", "cikar", "carp", "bol", "kalan", "esit", "kucuk", "car", "cdr", "cons", "null", "pair", "eq", "equal", "ad", "sayimi", "sembolmu", "genellestir"}[p]);
    else fprintf(o, "%s(", c_fad(e->a));
    for (D *a = e->d; a != NIL; a = a->d) { c_ifade(o, a->a, adlar); if (a->d != NIL) fputs(", ", o); }
    fputc(')', o);
}
static void c_uret(D *prog) {
    program_yukle(prog);
    c_sabitler = NIL; c_nsabit = 0;
    char *govde; size_t n; FILE *o = open_memstream(&govde, &n);
    for (int i = 0; i < nfonk; i++) {
        fprintf(o, "static V %s(", c_fad(fonk[i].ad));
        for (D *p = fonk[i].param; p != NIL; p = p->d) fprintf(o, "V %s%s", c_ad(p->a), p->d != NIL ? ", " : "");
        if (fonk[i].param == NIL) fputs("void", o);
        fprintf(o, ") {\n    return ");
        c_ifade(o, fonk[i].govde, fonk[i].param);
        fprintf(o, ";\n}\n");
    }
    fclose(o);
    printf("/* kd c tarafindan uretildi */\n#include \"kd_rt.h\"\n");
    printf("static V K[%d];\n", c_nsabit ? c_nsabit : 1);
    for (int i = 0; i < nfonk; i++) {
        printf("static V %s(", c_fad(fonk[i].ad));
        for (D *p = fonk[i].param; p != NIL; p = p->d) printf("V%s", p->d != NIL ? ", " : "");
        if (fonk[i].param == NIL) printf("void");
        printf(");\n");
    }
    fputs(govde, stdout);
    printf("static void sabitleri_kur(void) {\n");
    int i = c_nsabit - 1;
    for (D *l = c_sabitler; l != NIL; l = l->d, i--) { printf("    K[%d] = kd_oku(\"", i); yaz(stdout, l->a); printf("\");\n"); }
    printf("}\n");
}

int main(int argc, char **argv) {
    S_QUOTE = sembol("quote"); S_IF = sembol("if"); S_DEFINE = sembol("define"); S_LAMBDA = sembol("lambda"); S_LET = sembol("let");
    S_CAR = sembol("car"); S_CDR = sembol("cdr"); S_CONS = sembol("cons");
    for (int i = 0; i < P_SAYI; i++) ilkel_sembol[i] = sembol(ilkel_ad[i]);
    A_SABIT = sembol("sabit"); A_SDEG = sembol("sdeg"); A_DDEG = sembol("ddeg"); A_SOP = sembol("sop"); A_DOP = sembol("dop");
    A_LIFT = sembol("lift"); A_SIF = sembol("sif"); A_DIF = sembol("dif"); A_ACIL = sembol("acil"); A_OZEL = sembol("ozel");
    if (argc < 3) kullanim();
    for (int i = 1; i < argc; i++) if (!strcmp(argv[i], "-kopyala")) { kopyala = 1; for (int j = i; j < argc - 1; j++) argv[j] = argv[j + 1]; argc--; i--; }
    for (int i = 1; i < argc; i++) if (!strcmp(argv[i], "-genel")) { genellestir = 1; for (int j = i; j < argc - 1; j++) argv[j] = argv[j + 1]; argc--; i--; }
    for (int i = 1; i < argc - 1; i++) if (!strcmp(argv[i], "-sinir")) { sinir = atoi(argv[i + 1]); for (int j = i; j < argc - 2; j++) argv[j] = argv[j + 2]; argc -= 2; i--; }
    const char *kip = argv[1];
    D *prog = dosya_oku(argv[2]);
    if (!strcmp(kip, "c")) { c_uret(prog); return 0; }
    if (!strcmp(kip, "mix")) {                   /* kd mix isaretli.s0 f sarg ...  (isaretli dosya: tek bir liste) */
        D *sdeger = NIL;
        for (int i = argc - 1; i >= 4; i--) sdeger = cons(metinden(argv[i]), sdeger);
        program_yaz(mix(prog->a, sembol(argv[3]), sdeger));
        fprintf(stderr, "%ld acilim, %ld kopyalama kuraliyla ozellestirme, %d artik fonksiyon\n", sayac_acilim, sayac_donusen, nmbellek);
        return 0;
    }
    program_yukle(prog);
    if (argc < 4) kullanim();
    Fonk *f = fonk_bul(sembol(argv[3]));
    if (!f) hata("giris fonksiyonu yok", sembol(argv[3]));
    int narg = argc - 4;
    if (!strcmp(kip, "calistir")) {
        D *arg[64];
        for (int i = 0; i < narg; i++) arg[i] = metinden(argv[4 + i]);
        clock_t t0 = clock();
        D *r = calistir(f->govde, f->param, arg);
        double sn = (double)(clock() - t0) / CLOCKS_PER_SEC;
        int program_mi = r->tur == CONS;          /* sonuc bir (define ...) listesiyse program olarak yaz */
        for (D *l = r; l != NIL && program_mi; l = l->d) program_mi = l->tur == CONS && l->a->tur == CONS && l->a->a == S_DEFINE;
        if (program_mi) program_yaz(r); else { guzel(stdout, r, 0); putchar('\n'); }
        fprintf(stderr, "%ld adim, %.3f s\n", adim, sn);
        return 0;
    }
    if (!strcmp(kip, "cevrimici")) {
        R arg[64];
        for (int i = 0; i < narg; i++) arg[i] = strcmp(argv[4 + i], "?") ? (R){1, metinden(argv[4 + i])} : (R){0, NULL};
        D *p = f->param;
        for (int i = 0; i < narg; i++, p = p->d) if (!arg[i].statik) arg[i].v = p->a;
        program_yaz(cevrimici_ozellestir(f, arg));
        fprintf(stderr, "%ld acilim, %ld ozellestirme\n", sayac_acilim, sayac_ozel);
        return 0;
    }
    if (!strcmp(kip, "bta") || !strcmp(kip, "ozel")) {
        char bolum[64] = {0};
        if (!strcmp(kip, "bta")) strncpy(bolum, argv[4], 63);
        else for (int i = 0; i < narg; i++) bolum[i] = strcmp(argv[4 + i], "?") ? 'S' : 'D';
        bta(f, bolum);
        /* BTA (uyum ya da genellestirme) giris fonksiyonunun statik bir parametresini dinamik yaptiysa,
           kullanicinin verdigi statik deger kaybolurdu (Ders 20.20'de rastgele sinamayla bulundu).
           Cozum: girisi, hic cagrilmayan bir sarmalayiciya al: (define (giris x ...) (f x ...)). */
        int degisti_mi = 0;
        for (int i = 0; i < f->np; i++) if (bt[f - fonk][i] != (bolum[i] == 'D')) degisti_mi = 1;
        if (degisti_mi) {
            Fonk *s = &fonk[nfonk++];
            s->ad = sembol("giris"); s->param = f->param; s->np = f->np; s->govde = cons(f->ad, f->param);
            fprintf(stderr, "uyari: %s'nin bolumlemesi degisti; giris bir sarmalayiciya alindi\n", f->ad->ad);
            f = s; bta(f, bolum);
        }
        D *isaretli = isaretli_program();
        if (!strcmp(kip, "bta")) {
            printf("(\n");
            for (D *l = isaretli; l != NIL; l = l->d) { guzel(stdout, l->a, 1); putchar('\n'); }
            printf(")\n");
            return 0;
        }
        D *sdeger = NIL;
        for (int i = narg - 1; i >= 0; i--) if (bolum[i] == 'S') sdeger = cons(metinden(argv[4 + i]), sdeger);
        program_yaz(mix(isaretli, f->ad, sdeger));
        fprintf(stderr, "%ld acilim, %ld kopyalama kuraliyla ozellestirme, %d artik fonksiyon\n", sayac_acilim, sayac_donusen, nmbellek);
        return 0;
    }
    kullanim();
    return 0;
}
```

</details>

<details>
<summary>kd_rt.h</summary>

```c
/* kd_rt.h: kd c'nin urettigi programlarin calisma zamani (Ders 20.4, 20.7).
   Degerler 64 bitlik etiketli sozcukler: sayilar (n << 1) | 1, digerleri hizali isaretciler. */
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>
typedef intptr_t V;
typedef struct { int tur; V a, d; const char *ad; } H;          /* tur: 0 cons, 1 sembol, 2 ozel */
static H kd_ozel[3] = {{2, 0, 0, "()"}, {2, 0, 0, "#t"}, {2, 0, 0, "#f"}};
#define BOS ((V)&kd_ozel[0])
#define DOGRU ((V)&kd_ozel[1])
#define YANLIS ((V)&kd_ozel[2])
#define SAYI(n) ((V)(((intptr_t)(n) << 1) | 1))
#define NUM(v) ((intptr_t)(v) >> 1)
#define HP(v) ((H *)(v))
static inline V kd_bool(int b) { return b ? DOGRU : YANLIS; }
static inline V kd_topla(V a, V b) { return a + b - 1; }
static inline V kd_cikar(V a, V b) { return a - b + 1; }
static inline V kd_carp(V a, V b) { return SAYI(NUM(a) * NUM(b)); }
static inline V kd_bol(V a, V b) { return SAYI(NUM(a) / NUM(b)); }
static inline V kd_kalan(V a, V b) { return SAYI(NUM(a) % NUM(b)); }
static inline V kd_esit(V a, V b) { return kd_bool(a == b); }
static inline V kd_kucuk(V a, V b) { return kd_bool(NUM(a) < NUM(b)); }
static H *kd_yigin; static long kd_kalan_h;
static inline V kd_cons(V a, V d) {
    if (!kd_kalan_h) { kd_yigin = malloc(sizeof(H) * 1048576); kd_kalan_h = 1048576; }
    H *h = kd_yigin++; kd_kalan_h--; h->tur = 0; h->a = a; h->d = d; return (V)h;
}
static inline V kd_car(V x) { return HP(x)->a; }
static inline V kd_cdr(V x) { return HP(x)->d; }
static inline V kd_null(V x) { return kd_bool(x == BOS); }
static inline V kd_pair(V x) { return kd_bool(!(x & 1) && HP(x)->tur == 0); }
static inline V kd_sayimi(V x) { return kd_bool(x & 1); }
static inline V kd_sembolmu(V x) { return kd_bool(!(x & 1) && HP(x)->tur == 1); }
static inline V kd_genellestir(V x) { return x; }
static inline V kd_eq(V a, V b) { return kd_bool(a == b); }
static inline int kd_esit_mi(V a, V b) {
    if (a == b) return 1;
    if ((a & 1) || (b & 1) || HP(a)->tur || HP(b)->tur) return 0;
    return kd_esit_mi(HP(a)->a, HP(b)->a) && kd_esit_mi(HP(a)->d, HP(b)->d);
}
static inline V kd_equal(V a, V b) { return kd_bool(kd_esit_mi(a, b)); }
static H *kd_semboller[4096];
static inline V kd_sembol(const char *ad) {
    unsigned h = 5381; for (const char *p = ad; *p; p++) h = h * 33 + (unsigned char)*p;
    for (unsigned i = h % 4096;; i = (i + 1) % 4096) {
        if (!kd_semboller[i]) { H *x = malloc(sizeof *x); x->tur = 1; x->ad = strdup(ad); kd_semboller[i] = x; return (V)x; }
        if (!strcmp(kd_semboller[i]->ad, ad)) return (V)kd_semboller[i];
    }
}
static inline V kd_ad(V s, V n) { char b[256]; snprintf(b, sizeof b, "%s-%ld", HP(s)->ad, (long)NUM(n)); return kd_sembol(b); }
static const char *kd_g;
static inline V kd_oku_(void) {
    while (isspace((unsigned char)*kd_g)) kd_g++;
    if (*kd_g == '(') {
        kd_g++; V bas = BOS, *son = &bas;
        for (;;) {
            while (isspace((unsigned char)*kd_g)) kd_g++;
            if (*kd_g == ')') { kd_g++; return bas; }
            *son = kd_cons(kd_oku_(), BOS); son = &HP(*son)->d;
        }
    }
    if (*kd_g == '\'') { kd_g++; return kd_cons(kd_sembol("quote"), kd_cons(kd_oku_(), BOS)); }
    char b[256]; int n = 0;
    while (*kd_g && !isspace((unsigned char)*kd_g) && *kd_g != '(' && *kd_g != ')') b[n++] = *kd_g++;
    b[n] = 0;
    if (!strcmp(b, "#t")) return DOGRU;
    if (!strcmp(b, "#f")) return YANLIS;
    if (isdigit((unsigned char)b[0]) || (b[0] == '-' && isdigit((unsigned char)b[1]))) return SAYI(strtol(b, 0, 10));
    return kd_sembol(b);
}
static inline V kd_oku(const char *s) { kd_g = s; return kd_oku_(); }
static inline void kd_yaz(V x) {
    if (x & 1) { printf("%ld", (long)NUM(x)); return; }
    H *h = HP(x);
    if (h->tur) { fputs(h->ad, stdout); return; }
    putchar('(');
    for (;;) { kd_yaz(h->a); if (h->d == BOS) break; if (h->d & 1 || HP(h->d)->tur) { fputs(" . ", stdout); kd_yaz(h->d); break; } putchar(' '); h = HP(h->d); }
    putchar(')');
}
```

</details>
