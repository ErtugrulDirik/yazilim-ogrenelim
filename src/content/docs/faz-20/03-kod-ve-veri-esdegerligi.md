---
title: "20.3 Kod ve veri eşdeğerliği"
description: "Programların kendi veri yapılarıyla yazıldığı bir dil: Lisp ve homoikoniklik; C'de 245 satırlık bir Lisp (okuyucu, yazıcı, kuyruk konumunda döngüye dönen değerlendirici, ilkeller); kod üreten Lisp kodu ve eval; SICP'nin meta-dairesel değerlendiricisinin 63 satırlık hali ve kendi kendini değerlendirebilmesi için gereken tek hile (apply); yorumlayıcı kulesi: fib 15 doğrudan 0,2 ms, bir kat yorumlayıcı altında 36 ms, iki kat altında 7,8 s; her katın yaklaşık 150–200 kat yavaşlatması ve bunun Ders 20.4–20.7'nin çözeceği sorun olması."
---

Ders 20.2'de bir programın kendi metnini bir dizgi olarak elde etmesinin mümkün olduğunu gördük. Ama bir dizgiyle yapılabilecekler sınırlı: içinde arama, bir sayıyı değiştirme, özet hesaplama. Programın **yapısıyla** çalışmak istersek (bir fonksiyonun gövdesini bulmak, bir ifadeyi başka bir ifadeyle değiştirmek, bir alt ifadeyi değerlendirmek) önce dizgiyi ayrıştırıp bir ağaç kurmamız gerekiyor; Faz 15'in bütün işi buydu.

Bir dil bu adımı ortadan kaldırabilir: programları, dilin **kendi veri yapısıyla** yazarsa. Lisp'te bir program bir liste; o listeyi `car`, `cdr` ve `cons` ile, sıradan veriymiş gibi gezmek ve kurmak mümkün. Bu özelliğe **homoikoniklik** (homoiconicity: "aynı gösterim") deniyor. Bu ders C'de küçük bir Lisp yazıyor, onun içinde Lisp'le yazılmış bir Lisp yorumlayıcısı çalıştırıyor ve kod ile verinin bu yakınlığının bedelini ölçüyor. Ders 20.4–20.7'deki kısmi değerlendiricinin girdisi ve çıktısı da programlar olacak; onları rahatça işlemek için bu dersin gösterimini kullanacağız.

---

## 1. Program bir liste

```scheme
(define (fib n) (if (< n 2) n (+ (fib (- n 1)) (fib (- n 2)))))
```

Bu satır hem bir program hem de bir veri: dört elemanlı bir liste (`define`, `(fib n)`, `(if ...)`), ikinci ve üçüncü elemanları da liste. Okuyucu (reader) metni bu iç içe listeye çeviriyor; değerlendirici (evaluator) listeyi bir program olarak çalıştırıyor. Arada başka bir gösterim (AST düğüm tipleri, `struct`'lar) yok. Faz 15'te sözcük çözümleyici, ayrıştırıcı ve AST için yüzlerce satır yazmıştık; Lisp'in okuyucusu 30 satır, çünkü sözdiziminde tek bir yapı var: parantezli liste.

C'deki gösterim tek bir `struct`:

```c
typedef struct D D;
typedef D *(*Ilkel)(D *args);
enum { SAYI, SEMBOL, CONS, ILKEL, KAPANIS, BOS, DOGRU, YANLIS };
struct D {
    int tur;
    union {
        long n;
        const char *ad;
        struct { D *a, *d; };
        struct { Ilkel f; const char *iad; };
        struct { D *param, *govde, *ortam; };
    };
};
```

Bir **cons hücresi** iki işaretçi (`a` ve `d`, Lisp'teki `car` ve `cdr`); liste, son `d`'si boş liste olan bir cons zinciri (Faz 8'deki bağlı liste). Semboller **tekil**: aynı ad her zaman aynı hücreyi veriyor, böylece iki sembolün eşitliği tek bir işaretçi karşılaştırması (`eq?`). Bu, Ders 19.5'teki hash-consing'in en basit hali.

## 2. Değerlendirici

Değerlendiricinin kendisi bir `switch`'ten ibaret: ifade bir sembolse ortamda ara, liste değilse kendisi, listeyse ilk elemana bak:

```c
/* degerlendirici: kuyruk konumundaki if/begin/cond/uygulamalar dongude (C yigini buyumesin) */
static D *degerlendir(D *x, D *ortam) {
    for (;;) {
        if (x->tur == SEMBOL) return ara(x, ortam)->d;
        if (x->tur != CONS) return x;
        D *op = x->a, *a = x->d;
        if (op == S_QUOTE) return a->a;
        if (op == S_IF) {
            x = degerlendir(a->a, ortam) != F ? a->d->a : (a->d->d != NIL ? a->d->d->a : F);
            continue;
        }
        if (op == S_DEFINE) {
            if (a->a->tur == CONS) {                               /* (define (f x ...) govde...) */
                D *k = yeni(KAPANIS); k->param = a->a->d; k->govde = a->d; k->ortam = ortam;
                tanimla(a->a->a, k, ortam); return a->a->a;
            }
            tanimla(a->a, degerlendir(a->d->a, ortam), ortam); return a->a;
        }
        if (op == S_SET) { ara(a->a, ortam)->d = degerlendir(a->d->a, ortam); return NIL; }
        if (op == S_LAMBDA) { D *k = yeni(KAPANIS); k->param = a->a; k->govde = a->d; k->ortam = ortam; return k; }
        if (op == S_BEGIN) {
            if (a == NIL) return NIL;
            for (; a->d != NIL; a = a->d) degerlendir(a->a, ortam);
            x = a->a; continue;
        }
        if (op == S_COND) {
            D *sec = NULL;
            for (; a != NIL; a = a->d)
                if (a->a->a == S_ELSE || degerlendir(a->a->a, ortam) != F) { sec = a->a->d; break; }
            if (!sec) return F;
            for (; sec->d != NIL; sec = sec->d) degerlendir(sec->a, ortam);
            x = sec->a; continue;
        }
        if (op == S_LET) {                                         /* (let ((a 1) (b 2)) govde...) */
            D *c = NIL;
            for (D *b = a->a; b != NIL; b = b->d) c = cons(cons(b->a->a, degerlendir(b->a->d->a, ortam)), c);
            ortam = cons(c, ortam);
            D *g2 = a->d;
            for (; g2->d != NIL; g2 = g2->d) degerlendir(g2->a, ortam);
            x = g2->a; continue;
        }
        /* uygulama */
        D *f = degerlendir(op, ortam), *bas = NIL, **son = &bas;
        for (; a != NIL; a = a->d) { *son = cons(degerlendir(a->a, ortam), NIL); son = &(*son)->d; }
        if (f->tur == ILKEL) return f->f(bas);
        if (f->tur != KAPANIS) { fprintf(stderr, "uygulanamaz: "); yaz(f); putchar('\n'); exit(1); }
        ortam = genislet(f->param, bas, f->ortam);
        D *b = f->govde;
        for (; b->d != NIL; b = b->d) degerlendir(b->a, ortam);
        x = b->a;
    }
}
```

İki ayrıntı. **Kapanış** (closure, Ders 17.2): `lambda` değerlendirilince parametreler, gövde ve **o anki ortam** birlikte saklanıyor; fonksiyon çağrılınca gövde bu ortamın genişletilmiş haliyle değerlendiriliyor (sözcüksel kapsam). **Kuyruk konumu** (Ders 17.4): `if`'in seçilen kolu, `begin`'in son ifadesi ve bir fonksiyon gövdesinin son ifadesi için `degerlendir` kendini çağırmıyor, `x`'i değiştirip döngünün başına dönüyor. Kuyruk özyinelemeli bir Lisp döngüsü böylece C yığınını büyütmüyor; bu, aşağıdaki kulenin çalışabilmesi için gerekli.

Ortam bir çerçeveler listesi, her çerçeve `(ad . değer)` çiftlerinin listesi (Faz 8'deki ilişki listesi). Çöp toplayıcı yok: hücreler 65 536'lık bloklardan alınıyor ve hiç geri verilmiyor. Bu dersin ölçümleri için yeterli; ayrılan hücre sayısını da bir maliyet ölçüsü olarak kullanacağız.

## 3. Kod üreten kod

Program bir liste olduğuna göre, liste kuran her fonksiyon bir **kod üreticisi**:

```scheme
(define (us-kodu n) (if (= n 0) 1 (list '* 'x (us-kodu (- n 1)))))
(display (us-kodu 4)) (newline)
(define us4 (eval (list 'lambda '(x) (us-kodu 4))))
(display (us4 3)) (newline)
(define program '(define (kare x) (* x x)))
(display (car program)) (newline) (display (car (cdr program))) (newline)
(eval program)
(display (kare 12)) (newline)
```

```text
$ ./lisp mc.scm kod.scm
(* x (* x (* x (* x 1))))
81
define
(kare x)
144
```

Ders 20.1'deki `esik`'in bütün sorunları burada yok. Kaçış karakteri yok, çünkü üretilen şey bir metin değil bir liste; `'x` bir sembol, onu "tırnak içine almak" bir veri yapısı işlemi. Üretilen kodu çalıştırmak için ayrı bir derleme adımı da yok: `eval` onu üretildiği programın içinde, aynı anda çalıştırıyor. Lisp makrolarının (ve Ders 20.8'deki çok aşamalı programlamanın) temeli bu iki gözlem.

Tırnağın (`quote`) rolüne dikkat: `(* x x)` değerlendirilince bir sayı, `'(* x x)` değerlendirilince bir liste. Tırnak, bir ifadeyi **bir seviye yukarı** taşıyor: kodu, kodu işleyen programın verisine çeviriyor. `eval` ise tersini yapıyor: veriyi bir seviye aşağı, çalışan koda indiriyor. Ders 20.8'de bu iki işlem `quote` ve `run` adlarıyla, tiplerle korunmuş halde geri dönecek.

## 4. Lisp'te bir Lisp

McCarthy'nin 1960 makalesi Lisp'i tanımlarken dilin bir yorumlayıcısını **Lisp'in kendisiyle** yazdı (`eval` ve `apply`, bir sayfa); Abelson ve Sussman bunu *Structure and Interpretation of Computer Programs*'ın (SICP) 4. bölümünde **meta-dairesel değerlendirici** (metacircular evaluator) adıyla bir ders kitabı konusuna dönüştürdü. "Meta-dairesel", tanımlanan dil ile tanımlayan dilin aynı olması.

```scheme
; mc.scm: meta-dairesel degerlendirici (SICP 4.1'in kisaltilmis hali, Ders 20.3).
; Yalnizca kendi kullandigi bicimleri destekler: quote if define lambda cond begin.
; Bu yuzden kendisini de degerlendirebilir.
(define (cadr x) (car (cdr x)))
(define (cddr x) (cdr (cdr x)))
(define (caddr x) (car (cdr (cdr x))))
(define (cdddr x) (cdr (cdr (cdr x))))
(define (cadddr x) (car (cdr (cdr (cdr x)))))

; ortam: cercevelerin listesi; cerceve: ((ad . deger) ...)
(define (assq a l) (cond ((null? l) #f) ((eq? (car (car l)) a) (car l)) (else (assq a (cdr l)))))
(define (ara ad ortam)
  (cond ((null? ortam) (car (list 'tanimsiz ad)))
        (else (bul ad (assq ad (car ortam)) ortam))))
(define (bul ad cift ortam) (if cift (cdr cift) (ara ad (cdr ortam))))
(define (eslestir adlar degerler)
  (cond ((null? adlar) '())
        ((symbol? adlar) (list (cons adlar degerler)))
        (else (cons (cons (car adlar) (car degerler)) (eslestir (cdr adlar) (cdr degerler))))))
(define (tanimla ad deger ortam) (set-car! ortam (cons (cons ad deger) (car ortam))))

(define (m-eval e ortam)
  (cond ((symbol? e) (ara e ortam))
        ((pair? e)
         (cond ((eq? (car e) 'quote) (cadr e))
               ((eq? (car e) 'if) (if (m-eval (cadr e) ortam) (m-eval (caddr e) ortam) (m-eval (cadddr e) ortam)))
               ((eq? (car e) 'lambda) (list 'kapanis (cadr e) (cddr e) ortam))
               ((eq? (car e) 'define)
                (if (pair? (cadr e))
                    (tanimla (car (cadr e)) (list 'kapanis (cdr (cadr e)) (cddr e) ortam) ortam)
                    (tanimla (cadr e) (m-eval (caddr e) ortam) ortam)))
               ((eq? (car e) 'cond) (m-cond (cdr e) ortam))
               ((eq? (car e) 'begin) (sirayla (cdr e) ortam))
               (else (m-apply (m-eval (car e) ortam) (degerler (cdr e) ortam)))))
        (else e)))
(define (m-cond kollar ortam)
  (cond ((null? kollar) #f)
        ((eq? (car (car kollar)) 'else) (sirayla (cdr (car kollar)) ortam))
        ((m-eval (car (car kollar)) ortam) (sirayla (cdr (car kollar)) ortam))
        (else (m-cond (cdr kollar) ortam))))
(define (sirayla govde ortam)
  (if (null? (cdr govde)) (m-eval (car govde) ortam) (begin (m-eval (car govde) ortam) (sirayla (cdr govde) ortam))))
(define (degerler l ortam) (if (null? l) '() (cons (m-eval (car l) ortam) (degerler (cdr l) ortam))))

; ilkel: (ilkel <bir alt seviyenin degeri>). apply'i kendimiz uyguluyoruz ki kule calissin.
(define (m-apply f args)
  (cond ((eq? (car f) 'ilkel)
         (if (eq? (cadr f) apply)
             (m-apply (car args) (cadr args))
             (apply (cadr f) args)))
        (else (sirayla (caddr f) (cons (eslestir (cadr f) args) (cadddr f))))))

(define (ilkeller)
  (list (cons 'car (list 'ilkel car)) (cons 'cdr (list 'ilkel cdr)) (cons 'cons (list 'ilkel cons))
        (cons 'eq? (list 'ilkel eq?)) (cons 'null? (list 'ilkel null?)) (cons 'pair? (list 'ilkel pair?))
        (cons 'symbol? (list 'ilkel symbol?)) (cons 'number? (list 'ilkel number?))
        (cons '+ (list 'ilkel +)) (cons '- (list 'ilkel -)) (cons '* (list 'ilkel *))
        (cons '< (list 'ilkel <)) (cons '= (list 'ilkel =)) (cons 'list (list 'ilkel list))
        (cons 'set-car! (list 'ilkel set-car!)) (cons 'set-cdr! (list 'ilkel set-cdr!))
        (cons 'apply (list 'ilkel apply)) (cons 'display (list 'ilkel display)) (cons 'newline (list 'ilkel newline))))

(define (mc-calistir ifadeler) (hepsi ifadeler (list (ilkeller))))
(define (hepsi l ortam) (if (null? (cdr l)) (m-eval (car l) ortam) (begin (m-eval (car l) ortam) (hepsi (cdr l) ortam))))
```

`m-eval` C'deki `degerlendir`'in birebir karşılığı; yalnızca dallar `if` ve `switch` yerine bir `cond`, ortam işlemleri `assq` ile. Kapanış bir liste: `(kapanis parametreler gövde ortam)`. İlkel fonksiyonlar `(ilkel <değer>)` biçiminde sarılıyor; `<değer>` bir **alt seviyenin** fonksiyonu, `m-apply` onu alt seviyenin `apply`'ıyla çağırıyor.

Meta-dairesel değerlendirici **yalnızca kendi kullandığı biçimleri** destekliyor: `quote`, `if`, `define`, `lambda`, `cond`, `begin`. `let` yok, çünkü `mc.scm` `let` kullanmıyor. Bu kısıt onu kendi kendini değerlendirebilir yapıyor: `mc.scm`'nin bütün metni, `mc.scm`'nin anladığı dilde yazılmış.

**Tek hile: `apply`.** Kule kurulunca (değerlendiricinin değerlendiricisi), iç değerlendiricinin ilkelleri, dış değerlendiricinin sarılmış değerleri oluyor: içteki `car`, `(ilkel (ilkel <C'deki car>))`. İçteki `m-apply` bir ilkeli çağırmak için `(apply (cadr f) args)` diyor; bu çağrıyı dıştaki değerlendirici yorumluyor ve `apply`'ı C'nin `apply`'ına iletirse, C'nin `apply`'ı bir liste olan `(ilkel <car>)`'ı çağırmaya çalışıp duruyor. Çözüm, `apply`'ı her seviyede `m-apply`'ın **kendisinin** uygulaması: `(eq? (cadr f) apply)` ise `(m-apply (car args) (cadr args))`. Böylece her seviye, bir alt seviyenin `apply`'ını yalnızca gerçekten o seviyede doğmuş ilkeller için kullanıyor. Kod ve veri bu kadar iç içe olunca, bir değerin **hangi seviyeye ait olduğunu** takip etmek Ders 20.1'deki ters bölü sayımının daha ince bir hali.

## 5. Yorumlayıcı kulesi

Aynı `fib`'i üç kat çalıştıralım:

- **Seviye 0:** C'deki değerlendirici `fib.scm`'yi doğrudan çalıştırıyor.
- **Seviye 1:** C'deki değerlendirici `mc.scm`'yi çalıştırıyor; `mc.scm` `fib.scm`'yi.
- **Seviye 2:** C'deki değerlendirici `mc.scm`'yi çalıştırıyor; o `mc.scm`'nin bir kopyasını; o da `fib.scm`'yi.

```scheme
; seviye 2'nin surucusu: mc.scm'nin metni, kendi icinde calisan bir mc-calistir'a veri olarak veriliyor
(define r (mc-calistir (append (oku-dosya 'mc.scm)
                               (list (list 'mc-calistir (list 'quote (append (oku-dosya 'fib.scm) (list '(fib 12)))))))))
```

```text
$ ./kule.sh 10
(seviye 0 fib 10 = 55 25 us 1910 hucre)
(seviye 1 fib 10 = 55 3474 us 199038 hucre)
(seviye 2 fib 10 = 55 661757 us 38755902 hucre)
```

| *n* | seviye 0 | seviye 1 | seviye 2 | 1 / 0 | 2 / 1 |
| --- | --- | --- | --- | --- | --- |
| 5 | 6 µs, 209 hücre | 354 µs, 16 707 | 57,3 ms, 3 240 075 | 59× | 162× |
| 10 | 25 µs, 1 910 | 3,5 ms, 199 038 | 662 ms, 38 755 902 | 139× | 190× |
| 12 | 55 µs, 4 934 | 8,4 ms, 523 182 | 1,72 s, 101 895 150 | 152× | 206× |
| 15 | 210 µs, 20 768 | 35,8 ms, 2 220 436 | 7,84 s, 432 499 268 | 170× | 219× |

Sonuç her satırda doğru (55, 144, 610), ama her yorumlama katı programı **150–200 kat** yavaşlatıyor ve ayrılan bellek de benzer oranda büyüyor. Seviye 2'de `fib 15` için 432 milyon hücre (32 baytlık hücrelerle yaklaşık 14 GB) ayrıldı; çöp toplayıcısız bu Lisp'te bir kat daha çıkmak mümkün değil.

Katsayının nedeni bir `m-eval` çağrısının içinde yapılan iş: ifadenin türünü bulmak için sırayla `symbol?`, `pair?` ve en fazla yedi `eq?` karşılaştırması; bir sembolü bulmak için çerçeve listelerinde `assq` (ilkeller çerçevesi 19 elemanlı); argüman listesini `degerler` ile kurmak; kapanışı bir listeden `cadr`, `caddr`, `cadddr` ile söküp ortamı `eslestir` ile genişletmek. Bu işlerin her biri, alt seviyede birkaç düzine `degerlendir` çağrısı. Katsayı, *n* büyüdükçe biraz artıyor: daha derin özyinelemede çerçeve listeleri uzuyor ve `assq` daha çok dolaşıyor.

Yorumlayıcı yükü **çarpımsal**: iki kat 150 × 200 = 30 000 kat. Bu, dilleri yorumlayıcılarla üst üste kurmanın neden pratik olmadığını gösteriyor. Ama tablonun asıl mesajı başka: her kattaki işin büyük kısmı **programdan bağımsız** değil, **programa bağlı ama girdiden bağımsız**. `(fib (- n 1))` ifadesinin bir uygulama olduğunu, `fib`'in global çerçevede olduğunu, `-`'nin bir ilkel olduğunu her çağrıda yeniden keşfediyoruz; oysa bunlar program yazıldığı anda belli. Ders 18.6'da aynı gözlemi bir kod üreticisiyle elle kullanmıştık: yorumlayıcının programa bağlı işini bir kez yapıp geriye yalnızca girdiye bağlı işi bırakmak. Ders 20.4 bu işi **otomatik** yapan programı, bir özelleştiriciyi, yazmaya başlıyor; Ders 20.6'da onu bu türden bir yorumlayıcıya uygulayıp yorumlama katını tamamen ortadan kaldıracağız.

## 6. Kod ve veri ayrımının bedeli ve faydası

Homoikonikliğin bir bedeli var: her şey liste olunca tipler kayboluyor. `mc.scm`'de bir kapanış ile `kapanis` sembolüyle başlayan herhangi bir liste ayırt edilemiyor; kullanıcı programı `'(kapanis (x) ...)` gibi bir veri döndürse `m-apply` onu bir fonksiyon sanır. C'deki değerlendiricide bu sorun yok: kapanış ayrı bir `tur`. Ders 20.8'deki tipli kod değerleri, kodu veri olarak tutmanın kolaylığını korurken bu karışıklığı tiplerle önlemeyi deneyecek.

Kazancı da açık: bu dersteki iki yorumlayıcı arasında 245 ve 63 satır var. Lisp'te bir dil uygulamak, aynı dilin C'deki uygulamasının dörtte biri; çünkü okuyucu, gösterim ve bellek yönetimi alt seviyeden **ödünç alınıyor**. Bu, meta-dairesel değerlendiricinin bir dil tasarım aracı olarak kullanılmasının nedeni: SICP'nin geri kalanı aynı 63 satırı değiştirerek tembel değerlendirmeyi (4.2), belirlenimsiz hesabı (`amb`, 4.3) ve mantık programlamayı (4.4) deniyor. Değişiklikler küçük, çünkü değişmeyen her şey alt seviyede.

---

## Alıştırmalar

**1** – `mc.scm`'ye `let` ekle. `mc.scm`'nin kendisinde `let` kullanırsan seviye 2 kulesi hâlâ çalışır mı? Hangi koşulla?

**2** – Seviye 1'deki katsayıyı düşürmek için `m-eval`'e yapılabilecek en etkili tek değişiklik ne? (İpucu: ilkeller çerçevesinin uzunluğu ve `cond`'daki sıra.) Değişikliği yap ve `fib 15` için ölç.

**3** – `(define x '(+ 1 2))` ile `(define x (+ 1 2))` arasındaki fark ne? `(eval x)` her iki durumda ne verir?

**4** – `kod.scm`'deki `us-kodu` `(* x (* x (* x (* x 1))))` üretiyor. Ders 19.1'deki ikili yöntemi kullanarak `x^n`'i `let` ile ara değişkenlere kare alarak hesaplayan kodu üreten bir `us-kodu-ikili` yaz. Ürettiği kodu `eval` ile çalıştırıp sına.

<details>
<summary>Cevaplar</summary>

**1** – `m-eval`'e bir kol: `((eq? (car e) 'let) (sirayla (cddr e) (cons (eslestir (map car (cadr e)) (degerler (map cadr (cadr e)) ortam)) ortam)))` (bir `map` tanımıyla). `mc.scm` kendisi `let` kullanırsa seviye 2'deki iç değerlendirici, dıştaki tarafından yorumlanırken `let` biçimini görür; dıştaki de aynı `mc.scm` olduğu için onu tanır. Koşul, yeni biçimin **önce** tanımlanıp sonra kullanılması değil, değerlendiricinin desteklediği biçimlerin kendi kullandığı biçimleri **kapsaması**: değerlendiricinin dili, değerlendiricinin yazıldığı dilin bir üst kümesi olmalı.

**2** – En etkili değişiklik, ortamdaki aramayı kısaltmak: ilkeller çerçevesi 19 elemanlı ve `fib`, `<`, `+`, `-` her çağrıda bu listede aranıyor; kullanıcı tanımları da aynı çerçeveye ekleniyor. Sık kullanılanları başa almak ya da `cond`'da en sık durumu (uygulama) en başta denemek katsayıyı ölçülebilir biçimde düşürür; ama yük çarpımsal kalır. Kökten çözüm, değişkenlerin yerini (çerçeve, sıra) program **bir kez** okunurken hesaplamak: SICP 4.1.7'deki "analiz" adımı. Bu, programa bağlı işi girdiye bağlı işten ayırmak, yani elle yapılmış bir özelleştirme.

**3** – İlki üç elemanlı bir liste (veri), ikincisi 3 sayısı. `(eval x)` ilkinde listeyi bir program olarak çalıştırır ve 3 verir; ikincisinde 3'ü değerlendirir (sayılar kendilerine değerlenir) ve yine 3 verir. Sonuçların aynı olması, iki değerin aynı olduğu anlamına gelmiyor: `(car x)` ilkinde `+`, ikincisinde bir hata.

**4** – Örnek:

```scheme
(define (bol2 n) (if (< n 2) 0 (+ 1 (bol2 (- n 2)))))
(define (us-kodu-ikili n)
  (cond ((= n 1) 'x)
        ((= (- n (* 2 (bol2 n))) 0) (list 'let (list (list 'y (us-kodu-ikili (bol2 n)))) '(* y y)))
        (else (list '* 'x (us-kodu-ikili (- n 1))))))
```

(Bu Lisp'te bölme ilkeli olmadığı için `bol2` çıkarmayla tanımlandı.) `(us-kodu-ikili 8)`, `(let ((y (let ((y (let ((y x)) (* y y)))) (* y y)))) (* y y))` verir: 3 çarpma. `x = 3` ile 6561 = 3⁸, `us-kodu-ikili 13` ve `x = 2` ile 8192 = 2¹³. İç içe `let`'lerdeki `y`'lerin birbirini gölgelemesi sorun değil, çünkü her `let` kendi çerçevesini açıyor: üretilen kodda ad çakışması hijyen sorunu yaratmıyor, çünkü her ad yalnızca kendi kapsamında kullanılıyor (Ders 18.9).

</details>

---

## Kaynaklar

- John McCarthy, "Recursive Functions of Symbolic Expressions and Their Computation by Machine, Part I", *Communications of the ACM* 3(4), 1960.
- Harold Abelson ve Gerald Jay Sussman, *Structure and Interpretation of Computer Programs*, 2. baskı, MIT Press, 1996, Bölüm 4.1.
- John C. Reynolds, "Definitional Interpreters for Higher-Order Programming Languages", *ACM Annual Conference*, 1972 (yeniden basım: *Higher-Order and Symbolic Computation* 11, 1998).
- Brian C. Smith, "Reflection and Semantics in Lisp", *POPL* 1984 (yorumlayıcı kulesi fikri).
- Christian Queinnec, *Lisp in Small Pieces*, Cambridge University Press, 1996.

**Sıradaki ders:** Kısmi değerlendirme 1. Girdinin bir kısmı biliniyorken programı o kısma özelleştirmek: küçük bir birinci dereceden dil, onun yorumlayıcısı ve çevrimiçi bir özelleştirici; üs alma fonksiyonunun sabit bir üs için özelleştirilmesi.

---

## Ek: lisp.c'nin tam kaynağı

<details>
<summary>lisp.c</summary>

```c
/* lisp.c: kucuk bir Lisp (Ders 20.3). Programlar ve veriler ayni yapida: cons hucreleri.
   kullanim: lisp dosya.scm ...   (dosyalari sirayla okur ve degerlendirir)
   Ozel bicimler: quote if define lambda begin cond let set!
   Ilkeller: + - * < = car cdr cons eq? null? pair? symbol? number? set-car! set-cdr! list apply eval display newline
   Cop toplayici yok: hucreler buyuk bloklardan alinir ve hic geri verilmez. */
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

typedef struct D D;
typedef D *(*Ilkel)(D *args);
enum { SAYI, SEMBOL, CONS, ILKEL, KAPANIS, BOS, DOGRU, YANLIS };
struct D {
    int tur;
    union {
        long n;
        const char *ad;
        struct { D *a, *d; };
        struct { Ilkel f; const char *iad; };
        struct { D *param, *govde, *ortam; };
    };
};

static long hucre_sayisi;
static D *yeni(int tur) {
    static D *blok; static int kalan;
    if (!kalan) { blok = malloc(sizeof(D) * 65536); kalan = 65536; }
    hucre_sayisi++; kalan--;
    D *x = blok++; x->tur = tur; return x;
}
static D BOS_D = {BOS, {0}}, DOGRU_D = {DOGRU, {0}}, YANLIS_D = {YANLIS, {0}};
static D *const NIL = &BOS_D, *const T = &DOGRU_D, *const F = &YANLIS_D;

static D *sayi(long n) { D *x = yeni(SAYI); x->n = n; return x; }
static D *cons(D *a, D *d) { D *x = yeni(CONS); x->a = a; x->d = d; return x; }
static D *car(D *x) { if (x->tur != CONS) { fprintf(stderr, "car: cons degil\n"); exit(1); } return x->a; }
static D *cdr(D *x) { if (x->tur != CONS) { fprintf(stderr, "cdr: cons degil\n"); exit(1); } return x->d; }

/* semboller tekil: ayni ad, ayni hucre (eq? bir isaretci karsilastirmasi) */
static D *semboller = NULL;
static D *sembol(const char *ad) {
    for (D *s = semboller; s; s = s->d) if (!strcmp(s->a->ad, ad)) return s->a;
    D *x = malloc(sizeof *x); x->tur = SEMBOL; x->ad = strdup(ad);
    D *h = malloc(sizeof *h); h->tur = CONS; h->a = x; h->d = semboller; semboller = h;
    return x;
}
static D *S_QUOTE, *S_IF, *S_DEFINE, *S_LAMBDA, *S_BEGIN, *S_COND, *S_ELSE, *S_LET, *S_SET;

/* ---- okuyucu ---- */
static const char *g;
static void bosluk(void) {
    for (;;) {
        while (isspace((unsigned char)*g)) g++;
        if (*g == ';') { while (*g && *g != '\n') g++; continue; }
        return;
    }
}
static D *oku(void);
static D *liste_oku(void) {
    bosluk();
    if (*g == ')') { g++; return NIL; }
    if (*g == '.' && isspace((unsigned char)g[1])) { g++; D *x = oku(); bosluk(); g++; return x; }
    D *a = oku();
    return cons(a, liste_oku());
}
static D *oku(void) {
    bosluk();
    if (!*g) return NULL;
    if (*g == '(') { g++; return liste_oku(); }
    if (*g == '\'') { g++; return cons(S_QUOTE, cons(oku(), NIL)); }
    char b[128]; int n = 0;
    while (*g && !isspace((unsigned char)*g) && *g != '(' && *g != ')' && n < 127) b[n++] = *g++;
    b[n] = 0;
    if (!strcmp(b, "#t")) return T;
    if (!strcmp(b, "#f")) return F;
    if (isdigit((unsigned char)b[0]) || (b[0] == '-' && isdigit((unsigned char)b[1]))) return sayi(strtol(b, 0, 10));
    return sembol(b);
}

/* ---- yazici ---- */
static void yaz(D *x) {
    switch (x->tur) {
    case SAYI: printf("%ld", x->n); break;
    case SEMBOL: printf("%s", x->ad); break;
    case BOS: printf("()"); break;
    case DOGRU: printf("#t"); break;
    case YANLIS: printf("#f"); break;
    case ILKEL: printf("#<ilkel %s>", x->iad); break;
    case KAPANIS: printf("#<kapanis>"); break;
    case CONS:
        putchar('(');
        for (;;) {
            yaz(x->a); x = x->d;
            if (x->tur == CONS) { putchar(' '); continue; }
            if (x != NIL) { printf(" . "); yaz(x); }
            break;
        }
        putchar(')');
    }
}

/* ---- ortam: (cerceve . ust); cerceve bir ((ad . deger) ...) listesi ---- */
static D *ara(D *ad, D *ortam) {
    for (; ortam != NIL; ortam = ortam->d)
        for (D *c = ortam->a; c != NIL; c = c->d)
            if (c->a->a == ad) return c->a;
    fprintf(stderr, "tanimsiz: %s\n", ad->ad); exit(1);
}
static void tanimla(D *ad, D *deger, D *ortam) {
    for (D *c = ortam->a; c != NIL; c = c->d) if (c->a->a == ad) { c->a->d = deger; return; }
    ortam->a = cons(cons(ad, deger), ortam->a);
}
static D *genislet(D *param, D *arg, D *ortam) {
    D *c = NIL;
    for (; param->tur == CONS; param = param->d, arg = arg->d) c = cons(cons(param->a, arg->a), c);
    if (param != NIL) c = cons(cons(param, arg), c);           /* (lambda args ...) ya da (a . geri) */
    return cons(c, ortam);
}

static D *degerlendir(D *x, D *ortam);
static D *uygula(D *f, D *arg) {
    if (f->tur == ILKEL) return f->f(arg);
    if (f->tur != KAPANIS) { fprintf(stderr, "uygulanamaz: "); yaz(f); exit(1); }
    D *o = genislet(f->param, arg, f->ortam), *r = NIL;
    for (D *b = f->govde; b != NIL; b = b->d) r = degerlendir(b->a, o);
    return r;
}

/* degerlendirici: kuyruk konumundaki if/begin/cond/uygulamalar dongude (C yigini buyumesin) */
static D *degerlendir(D *x, D *ortam) {
    for (;;) {
        if (x->tur == SEMBOL) return ara(x, ortam)->d;
        if (x->tur != CONS) return x;
        D *op = x->a, *a = x->d;
        if (op == S_QUOTE) return a->a;
        if (op == S_IF) {
            x = degerlendir(a->a, ortam) != F ? a->d->a : (a->d->d != NIL ? a->d->d->a : F);
            continue;
        }
        if (op == S_DEFINE) {
            if (a->a->tur == CONS) {                               /* (define (f x ...) govde...) */
                D *k = yeni(KAPANIS); k->param = a->a->d; k->govde = a->d; k->ortam = ortam;
                tanimla(a->a->a, k, ortam); return a->a->a;
            }
            tanimla(a->a, degerlendir(a->d->a, ortam), ortam); return a->a;
        }
        if (op == S_SET) { ara(a->a, ortam)->d = degerlendir(a->d->a, ortam); return NIL; }
        if (op == S_LAMBDA) { D *k = yeni(KAPANIS); k->param = a->a; k->govde = a->d; k->ortam = ortam; return k; }
        if (op == S_BEGIN) {
            if (a == NIL) return NIL;
            for (; a->d != NIL; a = a->d) degerlendir(a->a, ortam);
            x = a->a; continue;
        }
        if (op == S_COND) {
            D *sec = NULL;
            for (; a != NIL; a = a->d)
                if (a->a->a == S_ELSE || degerlendir(a->a->a, ortam) != F) { sec = a->a->d; break; }
            if (!sec) return F;
            for (; sec->d != NIL; sec = sec->d) degerlendir(sec->a, ortam);
            x = sec->a; continue;
        }
        if (op == S_LET) {                                         /* (let ((a 1) (b 2)) govde...) */
            D *c = NIL;
            for (D *b = a->a; b != NIL; b = b->d) c = cons(cons(b->a->a, degerlendir(b->a->d->a, ortam)), c);
            ortam = cons(c, ortam);
            D *g2 = a->d;
            for (; g2->d != NIL; g2 = g2->d) degerlendir(g2->a, ortam);
            x = g2->a; continue;
        }
        /* uygulama */
        D *f = degerlendir(op, ortam), *bas = NIL, **son = &bas;
        for (; a != NIL; a = a->d) { *son = cons(degerlendir(a->a, ortam), NIL); son = &(*son)->d; }
        if (f->tur == ILKEL) return f->f(bas);
        if (f->tur != KAPANIS) { fprintf(stderr, "uygulanamaz: "); yaz(f); putchar('\n'); exit(1); }
        ortam = genislet(f->param, bas, f->ortam);
        D *b = f->govde;
        for (; b->d != NIL; b = b->d) degerlendir(b->a, ortam);
        x = b->a;
    }
}

/* ---- ilkeller ---- */
static D *GLOBAL;
static D *p_topla(D *a) { long s = 0; for (; a != NIL; a = a->d) s += a->a->n; return sayi(s); }
static D *p_carp(D *a) { long s = 1; for (; a != NIL; a = a->d) s *= a->a->n; return sayi(s); }
static D *p_cikar(D *a) { return a->d == NIL ? sayi(-a->a->n) : sayi(a->a->n - a->d->a->n); }
static D *p_kucuk(D *a) { return a->a->n < a->d->a->n ? T : F; }
static D *p_esit(D *a) { return a->a->n == a->d->a->n ? T : F; }
static D *p_car(D *a) { return car(a->a); }
static D *p_cdr(D *a) { return cdr(a->a); }
static D *p_cons(D *a) { return cons(a->a, a->d->a); }
static D *p_eq(D *a) {
    D *x = a->a, *y = a->d->a;
    if (x->tur == SAYI && y->tur == SAYI) return x->n == y->n ? T : F;
    return x == y ? T : F;
}
static D *p_null(D *a) { return a->a == NIL ? T : F; }
static D *p_pair(D *a) { return a->a->tur == CONS ? T : F; }
static D *p_symbol(D *a) { return a->a->tur == SEMBOL ? T : F; }
static D *p_number(D *a) { return a->a->tur == SAYI ? T : F; }
static D *p_setcar(D *a) { a->a->a = a->d->a; return NIL; }
static D *p_setcdr(D *a) { a->a->d = a->d->a; return NIL; }
static D *p_list(D *a) { return a; }
static D *p_apply(D *a) { return uygula(a->a, a->d->a); }
static D *p_eval(D *a) { return degerlendir(a->a, GLOBAL); }
static D *p_display(D *a) { yaz(a->a); return NIL; }
static D *p_newline(D *a) { (void)a; putchar('\n'); return NIL; }
static D *p_hucre(D *a) { (void)a; return sayi(hucre_sayisi); }
static D *p_saat(D *a) {                                           /* mikrosaniye */
    (void)a; struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t);
    return sayi(t.tv_sec * 1000000L + t.tv_nsec / 1000);
}
static D *p_dosya(D *a) {                                          /* (oku-dosya 'ad): dosyadaki ifadelerin listesi */
    FILE *f = fopen(a->a->ad, "rb");
    if (!f) { perror(a->a->ad); exit(1); }
    char *m = malloc(1 << 20); size_t n = fread(m, 1, (1 << 20) - 1, f); m[n] = 0; fclose(f);
    const char *eski = g; g = m;
    D *bas = NIL, **son = &bas;
    for (D *x; (x = oku()); ) { *son = cons(x, NIL); son = &(*son)->d; }
    g = eski; return bas;
}
static void ilkel(const char *ad, Ilkel f) { D *x = yeni(ILKEL); x->f = f; x->iad = ad; tanimla(sembol(ad), x, GLOBAL); }

int main(int argc, char **argv) {
    S_QUOTE = sembol("quote"); S_IF = sembol("if"); S_DEFINE = sembol("define"); S_LAMBDA = sembol("lambda");
    S_BEGIN = sembol("begin"); S_COND = sembol("cond"); S_ELSE = sembol("else"); S_LET = sembol("let"); S_SET = sembol("set!");
    GLOBAL = cons(NIL, NIL);
    ilkel("+", p_topla); ilkel("*", p_carp); ilkel("-", p_cikar); ilkel("<", p_kucuk); ilkel("=", p_esit);
    ilkel("car", p_car); ilkel("cdr", p_cdr); ilkel("cons", p_cons); ilkel("eq?", p_eq);
    ilkel("null?", p_null); ilkel("pair?", p_pair); ilkel("symbol?", p_symbol); ilkel("number?", p_number);
    ilkel("set-car!", p_setcar); ilkel("set-cdr!", p_setcdr); ilkel("list", p_list);
    ilkel("apply", p_apply); ilkel("eval", p_eval); ilkel("display", p_display); ilkel("newline", p_newline);
    ilkel("hucre-sayisi", p_hucre); ilkel("oku-dosya", p_dosya); ilkel("saat", p_saat);
    for (int i = 1; i < argc; i++) {
        FILE *f = fopen(argv[i], "rb");
        if (!f) { perror(argv[i]); return 1; }
        static char metin[1 << 20];
        size_t n = fread(metin, 1, sizeof metin - 1, f); metin[n] = 0; fclose(f);
        g = metin;
        for (D *x; (x = oku()); ) degerlendir(x, GLOBAL);
    }
    return 0;
}
```

</details>
