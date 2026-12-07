---
title: "17.3 Lambda calculus 2"
description: "Yalnızca fonksiyonlardan veri kurmak: Church mantık değerleri ve if, çiftler, Church sayıları; ardıl, toplama, çarpma ve üs alma; Kleene'nin öncül hilesi ve maliyeti; Y kombinatörü ile adsız özyineleme ve faktöriyel; değer ile çağrıda Y'nin ıraksaması ve Z kombinatörü; adım sayılarıyla kodlamaların bedeli."
---

Ders 17.2'deki dilde sayı, mantık değeri ya da veri yapısı yok; yalnızca fonksiyon var. Yine de lambda calculus Turing-tam. Bu, verinin de fonksiyonlarla **kodlanabilmesi** demek: bir mantık değeri "iki seçenekten birini seçen fonksiyon", bir sayı "bir fonksiyonu *n* kez uygulayan fonksiyon", bir çift "iki değeri saklayıp sorulana veren fonksiyon" olarak tanımlanıyor. Church bu kodlamaları 1930'larda yazdı; Ders 17.13'te aynı kodlamaların tipli halini, Ders 18'de bir DSL'in yapı taşlarını aynı mantıkla kuracağız.

Bu dersteki tanımların hepsi tek bir dosyada; `lc` dosyadaki tanımları okuyup her adı tanımıyla değiştiriyor:

```text
# church.lc: Church kodlamalari (Ders 17.3)
id    = \x. x;
true  = \x y. x;
false = \x y. y;
if    = \b t e. b t e;
not   = \b. b false true;
and   = \b c. b c false;
or    = \b c. b true c;

succ  = \n f x. f (n f x);
add   = \m n f x. m f (n f x);
mul   = \m n f. m (n f);
pow   = \m n. n m;
iszero = \n. n (\z. false) true;

pair  = \a b s. s a b;
fst   = \p. p true;
snd   = \p. p false;
# pred: (0,0) -> (0,1) -> (1,2) -> ... ciftini n kez kaydir, ilkini al
shift = \p. pair (snd p) (succ (snd p));
pred  = \n. fst (n shift (pair 0 0));
sub   = \m n. n pred m;
leq   = \m n. iszero (sub m n);

Y     = \f. (\x. f (x x)) (\x. f (x x));
Z     = \f. (\x. f (\v. x x v)) (\x. f (\v. x x v));
fact  = Y (\r n. if (iszero n) 1 (mul n (r (pred n))));
omega = (\x. x x) (\x. x x);
```

---

## 1. Mantık değerleri ve if

Bir mantık değeri ne işe yarar? İki seçenekten birini seçmeye. O halde mantık değerini **seçimin kendisi** olarak tanımlayalım:

$$
\texttt{true} = \lambda x\, y.\, x \qquad \texttt{false} = \lambda x\, y.\, y \qquad \texttt{if} = \lambda b\, t\, e.\, b\ t\ e
$$

`true` iki argümandan birincisini, `false` ikincisini döndürüyor. `if b t e` yalnızca `b`'yi `t` ve `e`'ye uyguluyor; aslında `if`'e gerek bile yok, `b t e` yeterli.

```text
$ ./lc -iz church.lc -e "if true a b"
> if true a b
     0  (\b t e. b t e) (\x y. x) a b
     1  (\t e. (\x y. x) t e) a b
     2  (\e. (\x y. x) a e) b
     3  (\x y. x) a b
     4  (\y. a) b
     5  a
-> a
   normal: 5 beta adimi
```

`not`, `and`, `or` aynı fikirle: `not b`, `b`'ye "doğruysan false, yanlışsan true seç" diyor; `and b c`, "`b` doğruysa sonuç `c`, değilse false".

```text
$ ./lc church.lc -e "not true" -e "and true (not false)"
> not true
-> \x y. y   [= 0]   [= false]
   normal: 3 beta adimi
> and true (not false)
-> \x y. x   [= true]
   normal: 7 beta adimi
```

Yorumlayıcı sonucu tanımlarla karşılaştırıp hangisine α-eşit olduğunu köşeli parantezde yazıyor. `false` ile `0` aynı terim (`\x y. y` ve `\f x. x`); C'de `0`'ın hem sayı hem yanlış olması burada da var.

## 2. Çiftler

$$
\texttt{pair} = \lambda a\, b\, s.\, s\ a\ b \qquad \texttt{fst} = \lambda p.\, p\ \texttt{true} \qquad \texttt{snd} = \lambda p.\, p\ \texttt{false}
$$

`pair a b`, iki değeri kapatıp bir seçici bekleyen bir fonksiyon: Ders 17.7'deki **kapanışın** (closure) ilk örneği. `fst`, çifte "birinciyi seç" fonksiyonunu veriyor.

```text
$ ./lc church.lc -e "fst (pair a b)"
> fst (pair a b)
-> a
   normal: 6 beta adimi
```

Çiftlerden listeler, ağaçlar, her türlü veri yapısı kurulabilir (Ders 17.14'teki cebirsel veri tiplerinin kodlaması).

## 3. Church sayıları

Bir doğal sayı ne işe yarar? Bir şeyi *n* kez yapmaya. O halde:

$$
\overline{n} = \lambda f\, x.\, \underbrace{f\ (f\ (\cdots (f}_{n}\ x)))
$$

$\overline{0} = \lambda f\, x.\, x$, $\overline{2} = \lambda f\, x.\, f\ (f\ x)$. `lc` dosyadaki rakamları bu terimlere açıyor ve sonucu bu biçimdeyse sayıyı köşeli parantezde yazıyor.

**Ardıl:** *n* kez uygulanmışın üzerine bir kez daha: $\texttt{succ} = \lambda n\, f\, x.\, f\ (n\ f\ x)$.

```text
$ ./lc -iz church.lc -e "succ 1"
> succ 1
     0  (\n f x. f (n f x)) (\f x. f x)
     1  \f x. f ((\f x. f x) f x)
     2  \f x. f ((\x. f x) x)
     3  \f x. f (f x)
-> \f x. f (f x)   [= 2]
   normal: 3 beta adimi
```

**Toplama:** *m* + *n* kez uygulamak, önce *n* kez sonra *m* kez uygulamaktır: $\texttt{add} = \lambda m\, n\, f\, x.\, m\ f\ (n\ f\ x)$.

**Çarpma:** *f*'yi *n* kez uygulayan fonksiyonu *m* kez uygulamak: $\texttt{mul} = \lambda m\, n\, f.\, m\ (n\ f)$. Bu, fonksiyon bileşkesinin (Ders 17.17) tekrarı.

**Üs:** $\texttt{pow} = \lambda m\, n.\, n\ m$; "*m*'yi *n* kez bileştir". Sayıların kendileri birer fonksiyon olduğu için üs almak sayıyı sayıya uygulamaktan ibaret.

```text
$ ./lc church.lc -e "add 2 3" -e "mul 2 3" -e "pow 2 3"
> add 2 3
-> \f x. f (f (f (f (f x))))   [= 5]
   normal: 6 beta adimi
> mul 2 3
-> \f x. f (f (f (f (f (f x)))))   [= 6]
   normal: 7 beta adimi
> pow 2 3
-> \x x1. x (x (x (x (x (x (x (x x1)))))))   [= 8]
   normal: 16 beta adimi, 7 alfa-donusumu
```

`pow 2 3`'ün normal biçimi `\x x1. ...`: aynı sayının α-eşit başka bir yazılışı (yorumlayıcı yakalamayı önlemek için yedi kez yeniden adlandırma yaptı). `[= 8]` etiketi α-eşitliği kontrol ettiği için sayıyı yine tanıyor.

**Sıfır testi:** $\texttt{iszero} = \lambda n.\, n\ (\lambda z.\, \texttt{false})\ \texttt{true}$. Sıfır kez uygulanırsa `true` kalır; bir kez bile uygulanırsa `false` olur.

## 4. Öncül: zor yol

Toplama, çarpma ve üs birkaç sembol tuttu. Bir eksiltmek (öncül, predecessor) ise Church'ü bile zorladı; çözümü öğrencisi Kleene buldu (anlatılana göre dişçi koltuğunda). Sorun şu: Church sayısı *f*'yi *n* kez uygulayabiliyor ama bir uygulamayı "geri alamıyor". Çözüm, *n* kez ilerleyen bir çift kullanmak:

$$
(0, 0) \to (0, 1) \to (1, 2) \to \cdots \to (n-1, n)
$$

Her adımda (*a*, *b*) → (*b*, *b*+1). *n* adımdan sonra çiftin birinci bileşeni *n* − 1. `church.lc`'deki `shift` ve `pred` bunu yapıyor; `pred 0 = 0` (Faz 2'deki işaretsiz sayılarda olduğu gibi aşağı taşma yok).

```text
$ ./lc church.lc -e "pred 3" -e "sub 5 2" -e "leq 2 3"
> pred 3
-> \f x. f (f x)   [= 2]
   normal: 36 beta adimi
> sub 5 2
-> \f x. f (f (f x))   [= 3]
   normal: 106 beta adimi
> leq 2 3
-> \x y. x   [= true]
   normal: 60 beta adimi
```

Bedel adım sayısında görünüyor:

| *n* | 0 | 1 | 2 | 3 | 5 | 10 | 20 | 40 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `pred n` β adımı | 9 | 16 | 26 | 36 | 56 | 106 | 206 | 406 |

`succ` her *n* için 3 adım, `pred` ise *n* ≥ 1 için 10*n* + 6 adım: Church sayılarında öncül O(1) değil O(*n*). `sub m n` = `n` kez `pred`, yani O(*m*·*n*). Kodlamanın seçimi maliyeti belirliyor: Scott kodlaması gibi başka sayı kodlamalarında öncül sabit zamanda, ama bu sefer toplama özyineleme gerektiriyor. Faz 8'deki "veri yapısı seçimi işlemlerin maliyetini belirler" ilkesinin en saf hali.

## 5. Özyineleme: Y kombinatörü

Faktöriyeli yazmak istiyoruz:

$$
\texttt{fact} = \lambda n.\, \texttt{if}\ (\texttt{iszero}\ n)\ 1\ (\texttt{mul}\ n\ (\texttt{fact}\ (\texttt{pred}\ n)))
$$

Ama lambda calculus'ta tanım yok; `lc`'nin `ad = terim;` satırları yalnızca kısaltma ve bir tanım kendi adını kullanamaz (sağ taraf okunurken `fact` henüz tanımlı değil). Fonksiyonun kendisine bir **parametre** olarak erişmesi gerekiyor:

$$
F = \lambda r\, n.\, \texttt{if}\ (\texttt{iszero}\ n)\ 1\ (\texttt{mul}\ n\ (r\ (\texttt{pred}\ n)))
$$

*F*, "bir sonraki çağrıda kullanılacak fonksiyonu" *r* olarak alıyor. Aradığımız `fact`, `fact = F fact` denklemini sağlayan terim: *F*'nin bir **sabit noktası**. Y kombinatörü her fonksiyonun sabit noktasını kuruyor:

$$
Y = \lambda f.\, (\lambda x.\, f\ (x\ x))\ (\lambda x.\, f\ (x\ x)) \qquad Y\ g \;\to_\beta\; (\lambda x.\, g\ (x\ x))\ (\lambda x.\, g\ (x\ x)) \;\to_\beta\; g\ (Y'\ g)
$$

Burada $Y'\,g$, ikinci adımdaki terim; $Y\ g$ ile aynı terime indirgeniyor. Yani $Y\ g$ indirgendikçe $g\ (g\ (g \cdots))$ oluyor:

```text
$ ./lc -iz -sinir=3 church.lc -e "Y g"
> Y g
     0  (\f. (\x. f (x x)) (\x. f (x x))) g
     1  (\x. g (x x)) (\x. g (x x))
     2  g ((\x. g (x x)) (\x. g (x x)))
-> 3 adim sonra sinir asildi (sonlanmiyor)
```

`g` serbest bir değişken olduğu için açılım hiç durmuyor. *F* ise `iszero n` doğru olunca *r*'yi kullanmadan durduğu için `Y F` sonlu kez açılıyor:

```text
$ ./lc church.lc -e "fact 3"
> fact 3
-> \f x. f (f (f (f (f (f x)))))   [= 6]
   normal: 1525 beta adimi
```

Y'nin ne yaptığı Ω'ya (Ders 17.2) bakınca anlaşılıyor: Ω kendisini kopyalayan bir terimdi; Y her kopyanın önüne bir *g* ekliyor. Özyineleme, kendini kopyalamaktan başka bir şey değil. Ders 17.8'de aynı fikri gösterimsel semantikte göreceğiz: bir `while` döngüsünün anlamı bir fonksiyonelin en küçük sabit noktası.

Adım sayıları hızla büyüyor:

| *n* | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| `fact n` (normal sıra) β adımı | 12 | 45 | 248 | 1525 | 10384 |

Bunun bir kısmı Church sayılarının birli (unary) olmasından, bir kısmı normal sıranın aynı argümanı defalarca yeniden hesaplamasından geliyor. Ders 17.4'te aynı `fact 4`'ün ihtiyaç ile çağrıda yaklaşık 27 kat daha az adımla bittiğini göreceğiz.

### Değer ile çağrıda Y

Y'yi argümanları önce hesaplayan bir dilde (C, Python, JavaScript; Ders 17.4'teki "değer ile çağrı") kullanırsak ne olur? $Y\ F$'nin ilk adımından sonraki $F\ (Y' F)$'de argüman önce hesaplanmaya çalışılıyor; o da $F\ (Y' F)$'yi içeriyor; sonsuza dek:

```text
$ ./lc -m=deger church.lc -e "fact 3"
> fact 3
-> 100000 beta sonra sinir asildi (sonlanmiyor)
```

Çözüm, kendini kopyalayan `x x`'i bir λ'nın arkasına saklamak (η-genişletme): $Z = \lambda f.\, (\lambda x.\, f\ (\lambda v.\, x\ x\ v))\ (\lambda x.\, f\ (\lambda v.\, x\ x\ v))$. Değer ile çağrı bir λ'nın içine girmediği için `x x` ancak gerçekten çağrılınca açılıyor. `if`'in iki kolunun da önceden hesaplanmaması için kolları da `\d. ...` ile sarmak gerekiyor:

```text
$ ./lc -m=deger church.lc -e "(Z (\r n. if (iszero n) (\d. 1) (\d. mul n (r (pred n))) id)) 3"
> (Z (\r n. if (iszero n) (\d. 1) (\d. mul n (r (pred n))) id)) 3
-> \f x. f (f (f (f (f (f x)))))   [= 6]
   deger ile cagri: 222 beta, 226 arguman hesabi
```

C'deki `?:` ve `&&` işleçlerinin neden fonksiyon olarak yazılamadığının (iki kolu da hesaplanırdı) cevabı da bu.

---

## Alıştırmalar

**1** – `or = \b c. b true c` tanımının doğruluk tablosunu `lc` ile kontrol et. `xor`'u yaz.

**2** – `iszero (pred 1)` kaç β adımında `true`'ya indirgenir? `pred 1`'in normal biçimini önce hesaplamak gerekir mi?

**3** – `exp = \m n. n (mul m) 1` ile `pow = \m n. n m` aynı sonucu verir mi? `pow 2 3` ve `exp 2 3`'ün adım sayılarını karşılaştır.

**4** – Fibonacci'yi Y ile yaz ve `fib 6`'yı hesapla. Adım sayısı neden faktöriyelden çok daha hızlı büyüyor?

<details>
<summary>Cevaplar</summary>

**1** – `or true x` → `true`, `or false x` → `x`; dört satır doğru. `xor = \b c. b (not c) c`: `b` doğruysa `not c`, yanlışsa `c`.

**2** – Gerekmez: normal sıra en dıştaki redeksi önce indirgediği için `iszero`'nun gövdesi açılıyor, `pred 1` ancak `iszero`'nun ihtiyaç duyduğu kadar indirgeniyor. `lc church.lc -e "iszero (pred 1)"` 19 adımda `true` veriyor; `pred 1` tek başına 16 adım, `iszero` 3 adım daha ekliyor.

**3** – İkisi de 8'e (α-eşit terimlere) indirgeniyor. `exp 2 3` 53 adım, `pow 2 3` 16 adım tutuyor: `exp` çarpmayı *n* kez uyguluyor ve her çarpma ayrıca indirgeniyor; `pow` sayının kendisinin bir fonksiyon olmasından doğrudan yararlanıyor.

**4** – `fib = Y (\r n. if (leq n 1) n (add (r (pred n)) (r (pred (pred n)))))`. `fib 6` normal sırada 8401 adımda 8 veriyor (`fact 3`'ün 1525 adımına karşı). Her çağrı iki özyinelemeli çağrı yapıyor (Faz 9'daki ağaç özyineleme), toplam çağrı sayısı fib(*n*) kadar üstel büyüyor; üstüne `leq` (= `sub` + `iszero`) her çağrıda O(*n*²) adım tutuyor.

</details>

---

## Kaynaklar

- Alonzo Church, *The Calculi of Lambda-Conversion*, Princeton, 1941.
- Henk Barendregt, *The Lambda Calculus: Its Syntax and Semantics*, North-Holland, 1984, Bölüm 6.
- Benjamin C. Pierce, *Types and Programming Languages*, MIT Press, 2002, §5.2 ("Programming in the Lambda-Calculus").
- Harold Abelson ve Gerald Jay Sussman, *Structure and Interpretation of Computer Programs*, 2. baskı, MIT Press, 1996, Alıştırma 2.6 (Church sayıları).
- Torben Æ. Mogensen, "Efficient Self-Interpretation in Lambda Calculus", *Journal of Functional Programming* 2(3), 1992 (Scott ve Church kodlamaları).

**Sıradaki ders:** Değerlendirme stratejileri. Değer ile, ad ile ve ihtiyaç ile çağrı; aynı terimin üç stratejide adım sayıları; hangi stratejinin normal biçimi her zaman bulduğu ve Church–Rosser teoremi.
