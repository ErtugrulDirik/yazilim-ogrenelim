---
title: "20.6 Futamura projeksiyonları"
description: "Futamura'nın üç gözlemi denklemlerle: yorumlayıcıyı programa özelleştirmek derlemek, özelleştiriciyi yorumlayıcıya özelleştirmek derleyici üretmek, özelleştiriciyi kendisine özelleştirmek derleyici üreticisi (cogen) üretmek; küçük bir akış dili ve 49 satırlık S0 yorumlayıcısı; birinci projeksiyonla Öklid algoritmasının bloklar başına bir fonksiyona derlenmesi; kendine uygulanabilir 179 satırlık mix.s0, 'hile' (The Trick) ve mix.s0'ın bölümlemesi; ikinci projeksiyonla 142 fonksiyonluk bir derleyici ve üç programda birinci projeksiyonla birebir aynı çıktılar; üçüncü projeksiyonla 744 fonksiyonluk cogen, cogen(akış) = derleyici ve cogen(mix) = cogen sabit noktası; adım sayıları: derleyici hedefi genel mix'ten 17–22 kat, cogen derleyiciyi 12 kat az adımda üretiyor; kendine uygulamayı ilk iki denemede bozan iki hata."
---

Yoshihiko Futamura 1971'de, o zamanlar Hitachi'de, iki sayfalık bir gözlem yayımladı. Bir yorumlayıcı iki girdi alıyor: bir program ve o programın verisi. Bir özelleştirici, iki girdili bir programı ilk girdisine özelleştiriyor. Yorumlayıcıyı programa özelleştirirsek ne elde ederiz? Programın, yorumlayıcının dilinde değil özelleştiricinin çıktı dilinde yazılmış bir hali: **derlenmiş** bir program. Futamura gözlemini iki adım daha ileri götürdü; ortaya, bir derleyiciyi elle yazmadan elde etmenin ve derleyici üreten bir programın tarifi çıktı. Bu fikir yirmi yıl boyunca kâğıt üzerinde kaldı; ilk kez 1984'te Kopenhag'da (Jones, Sestoft, Søndergaard) gerçekten çalıştırıldı. Bu ders üçünü de çalıştırıyor.

---

## 1. Üç projeksiyon

`int` bir yorumlayıcı, `p` onun dilinde bir program, `d` programın verisi:

$$
⟦\texttt{int}⟧(p, d) = ⟦p⟧(d)
$$

**Birinci projeksiyon.** `mix`'i `int`'e uygula, statik girdi `p`:

$$
\texttt{hedef} = ⟦\texttt{mix}⟧(\texttt{int}, p) \qquad ⟦\texttt{hedef}⟧(d) = ⟦\texttt{int}⟧(p, d) = ⟦p⟧(d)
$$

`hedef`, `p` ile aynı şeyi yapan ama `mix`'in çıktı dilinde (bizim için S0) yazılmış bir program: `p`'nin derlenmiş hali. Yorumlayıcının `p`'ye bağlı bütün işi (komutun türüne bakmak, değişkeni bulmak, bir sonraki bloğu aramak) özelleştirme sırasında yapıldı; geriye yalnızca `d`'ye bağlı iş kaldı.

**İkinci projeksiyon.** Birinci projeksiyon da iki girdili bir hesap: `mix` ve iki girdisi `int` ile `p`. `int` sabit, `p` değişiyorsa, `mix`'i `int`'e özelleştirebiliriz; bunun için `mix`'in kendisini `mix`'le özelleştiriyoruz:

$$
\texttt{derleyici} = ⟦\texttt{mix}⟧(\texttt{mix}, \texttt{int}) \qquad ⟦\texttt{derleyici}⟧(p) = ⟦\texttt{mix}⟧(\texttt{int}, p) = \texttt{hedef}
$$

`derleyici`, program alıp hedef veren bir program: bir **derleyici**. Elle yazılmadı; yorumlayıcıdan **türetildi**. Ershov'un terimiyle, yorumlayıcının **üretici uzantısı**.

**Üçüncü projeksiyon.** İkinci projeksiyon da iki girdili: `mix(mix, int)`. Bu kez ilk `mix`'i ikinci `mix`'e özelleştirelim:

$$
\texttt{cogen} = ⟦\texttt{mix}⟧(\texttt{mix}, \texttt{mix}) \qquad ⟦\texttt{cogen}⟧(\texttt{int}) = ⟦\texttt{mix}⟧(\texttt{mix}, \texttt{int}) = \texttt{derleyici}
$$

`cogen` (compiler generator), yorumlayıcı alıp derleyici veren bir program: bir **derleyici üreticisi**. Ders 20.1'in seviye tablosunun en üst satırı. Ve bir program olduğu için kendi girdisi de olabilir: ⟦cogen⟧(mix) = ⟦mix⟧(mix, mix) = cogen. Derleyici üreticisi, kendi kendisinin derleyici üreticisi; Ders 20.2'deki türden bir **sabit nokta**.

Denklemler kâğıt üzerinde kolay. Zorluk, ikinci ve üçüncü projeksiyonda `mix`'in **kendisini** özelleştirebilmesi: `mix` hem özelleştiren hem özelleştirilen program olmalı. Bu yüzden `mix`'in özelleştirdiği dilde (S0) yazılmış olması gerekiyor ve bu, Ders 20.4–20.5'teki C'deki `mix`'in yetmediği anlamına geliyor. Önce bir yorumlayıcı, sonra S0'da bir `mix`.

## 2. Yorumlanan dil: akış

Jones–Gomard–Sestoft'un kitabındaki gibi küçük bir **akış dili** (flowchart language): etiketli bloklar, atama, koşullu ve koşulsuz atlama, dönüş. Ders 1.2'nin akış diyagramlarının metin hali. Öklid algoritması (Ders 1.3'teki 1071 ve 462):

```text
((a b) (a b t)
 (dongu (eger (= b 0) son adim))
 (adim (:= t (% a b)) (:= a b) (:= b t) (git dongu))
 (son (don a)))
```

İlk liste girdiler, ikincisi bütün değişkenler (girdi olmayanlar 0 ile başlıyor), sonra bloklar; ilk blok giriş. Yorumlayıcı S0'da:

```scheme
; akis.s0: akis dili yorumlayicisi, S0 ile (Ders 20.6).
; program: ((girdiler ...) (degiskenler ...) (etiket komut ...) ...)
;   girdiler, degiskenlerin ilk k tanesi; digerleri 0 ile baslar. Ilk blok giris.
; komut: (:= x e) | (git L) | (eger e L1 L2) | (don e)
; ifade: sayi | degisken | (op e e), op: + - * / % = <
(define (calistir prog girdi)
  (blok (car (car (cdr (cdr prog)))) prog (car (cdr prog))
        (ilk (car prog) (car (cdr prog)) girdi)))
(define (ilk girdiler adlar girdi)
  (if (null? adlar)
      '()
      (if (null? girdiler)
          (cons 0 (ilk girdiler (cdr adlar) girdi))
          (cons (car girdi) (ilk (cdr girdiler) (cdr adlar) (cdr girdi))))))
(define (blok etiket prog adlar deg)
  (komutlar (blok-bul etiket (cdr (cdr prog))) prog adlar deg))
(define (blok-bul etiket bloklar)
  (if (eq? etiket (car (car bloklar))) (cdr (car bloklar)) (blok-bul etiket (cdr bloklar))))
(define (komutlar k prog adlar deg)
  (if (eq? (car (car k)) ':=)
      (komutlar (cdr k) prog adlar
                (ata (car (cdr (car k))) (ifade (car (cdr (cdr (car k)))) adlar deg) adlar deg))
      (if (eq? (car (car k)) 'git)
          (blok (car (cdr (car k))) prog adlar deg)
          (if (eq? (car (car k)) 'eger)
              (if (ifade (car (cdr (car k))) adlar deg)
                  (blok (car (cdr (cdr (car k)))) prog adlar deg)
                  (blok (car (cdr (cdr (cdr (car k))))) prog adlar deg))
              (ifade (car (cdr (car k))) adlar deg)))))
(define (ifade e adlar deg)
  (if (number? e)
      e
      (if (symbol? e)
          (bul e adlar deg)
          (uygula (car e) (ifade (car (cdr e)) adlar deg) (ifade (car (cdr (cdr e))) adlar deg)))))
(define (uygula op a b)
  (if (eq? op '+) (+ a b)
  (if (eq? op '-) (- a b)
  (if (eq? op '*) (* a b)
  (if (eq? op '/) (/ a b)
  (if (eq? op '%) (% a b)
  (if (eq? op '=) (= a b)
  (< a b))))))))
(define (bul x adlar deg)
  (if (eq? x (car adlar)) (car deg) (bul x (cdr adlar) (cdr deg))))
(define (ata x v adlar deg)
  (if (eq? x (car adlar))
      (cons v (cdr deg))
      (cons (car deg) (ata x v (cdr adlar) (cdr deg)))))
```

Değişkenlerin değerleri, adlarla aynı sırada bir liste (`deg`); `bul` ve `ata` iki listeyi birlikte yürüyor. Bu ayrım bilinçli: adlar programdan geliyor (statik), değerler çalışma anında (dinamik). Adlarla değerleri tek bir `((a . 1071) (b . 462))` listesinde tutsaydık, BTA bütün listeyi dinamik yapardı (uyum kuralı) ve adları da kaybederdik. Kısmi değerlendirilecek programları yazarken statik ve dinamik bilgiyi ayrı veri yapılarında tutmak, en önemli **bağlama zamanı iyileştirmesi** (binding-time improvement).

```text
$ ./kd calistir akis.s0 calistir "$(cat ebob.ak)" '(1071 462)'
21
978 adim, 0.000 s
$ ./kd bta akis.s0 calistir SD
```

| Fonksiyon | Statik | Dinamik |
| --- | --- | --- |
| `calistir` | `prog` | `girdi` |
| `blok`, `komutlar` | etiket ya da komutlar, `prog`, `adlar` | `deg` |
| `ifade`, `bul` | ifade ya da ad, `adlar` | `deg` |
| `ata` | ad, `adlar` | değer, `deg` |

Program, etiketler, komutlar ve adlar statik; yalnızca değerler dinamik. Beklediğimiz bölümleme bu.

## 3. Birinci projeksiyon

```text
$ ./kd ozel akis.s0 calistir "$(cat ebob.ak)" '?'
(define (calistir-1 girdi)
  (if
    (= (car (cdr girdi)) 0)
    (blok-2 (cons (car girdi) (cons (car (cdr girdi)) (cons 0 '()))))
    (blok-3 (cons (car girdi) (cons (car (cdr girdi)) (cons 0 '()))))))
(define (blok-2 deg) (car deg))
(define (blok-3 deg)
  (komutlar-4
    (cons
      (car deg)
      (cons (car (cdr deg)) (cons (% (car deg) (car (cdr deg))) (cdr (cdr (cdr deg))))))))
(define (komutlar-4 deg)
  (if
    (= (car (cdr (cdr deg))) 0)
    (blok-2 (cons (car (cdr deg)) (cons (car (cdr (cdr deg))) (cdr (cdr deg)))))
    (blok-3 (cons (car (cdr deg)) (cons (car (cdr (cdr deg))) (cdr (cdr deg)))))))
53 acilim, 1 kopyalama kuraliyla ozellestirme, 4 artik fonksiyon
```

Akış programı S0'a derlendi. Okuyalım:

- `calistir-1`: değişken listesini kuruyor (`a`, `b` girdiden, `t` = 0) ve `dongu` bloğunu **açılmış** olarak içeriyor: `b` = 0 mı? `git dongu` gibi bir atlama, hedef bloğun koduna dönüştü.
- `blok-2` (`son`): `a`'yı döndür. `(car deg)`: `bul a` özelleştirme anında `a`'nın listedeki yerini (0) buldu; geriye bir `car` kaldı.
- `blok-3` (`adim`): `t := a % b` ve hemen `komutlar-4`. Hesap bir kez yapılıyor ve sonuç listenin `t` yerine konuyor.
- `komutlar-4`: `a := b`, `b := t` ve `dongu`'nun sınaması. Atamalar `cons` ile yeni bir liste kuruyor; `(car (cons a b)) → a` sadeleştirmesi, okumaları doğrudan yeni değerlere bağlıyor.

`komutlar-4`'ün varlığı kopyalama kuralından: `t := a % b`'den sonra değişken listesinin kodu `%` içeriyor ve `komutlar`'ın `deg` parametresi gövdede birden çok kez kullanılıyor. Kural açılımı durdurup bir artık fonksiyon üretti; `%` böylece bir kez hesaplanıyor. Kural olmasaydı `(% (car deg) (car (cdr deg)))` üç kez yazılır ve her döngü turunda üç kez hesaplanırdı.

Hedef, yorumlayıcıyla aynı sonucu çok daha az işle veriyor:

| Program | Girdi | Yorumlayıcı (`akis.s0`) | Hedef (1. projeksiyon) |
| --- | --- | --- | --- |
| Öklid | 1071, 462 | 978 adım | 99 adım |
| Toplam (Σ i² mod 7) | 100 000 | 35 100 250 adım | 3 800 010 adım |
| aynı, C'ye çevrilmiş (`kd c`, `-O2`) | 100 000 | 6,30 ms | 3,16 ms |

S0 yorumlayıcısının altında 9 kat. Hem yorumlayıcıyı hem hedefi C'ye çevirince fark 2 kata iniyor: C derleyicisi yorumlayıcının statik kısımlarını da (`eq?` karşılaştırmaları, liste yürümeleri) çok ucuz makine komutlarına çeviriyor ve iki programın da zamanının büyük kısmı her atamada `cons` ile bellek ayırmak. Hedefin değişken listesi hâlâ bir liste; onu ayrı değişkenlere bölmek (**arity raising**, Romanenko 1990) bir sonraki adım olurdu. Ders 20.7'de bu farkı elle yazılmış bir üreticiyle karşılaştıracağız.

## 4. Kendine uygulanabilir bir mix

İkinci projeksiyon için `mix`'i S0'da yazmamız gerekiyor. Algoritma Ders 20.5'teki C'deki `mix` ve `indirge` ile **birebir** aynı: aynı işaretler, aynı sıra, aynı artık fonksiyon adları. Bu, sınanabilir bir iddia: aynı işaretli program ve aynı statik girdiyle iki `mix` aynı metni üretmeli.

```text
$ ./tumu.sh
ebob: kd mix ile mix.s0 ayni hedef
fakt: kd mix ile mix.s0 ayni hedef
topla: kd mix ile mix.s0 ayni hedef
...
```

Bu eşitlik önemli, çünkü ikinci ve üçüncü projeksiyonda **dıştaki** `mix` olarak C'deki hızlı `kd`'yi kullanacağız: ⟦kd⟧(mix.s0, int). `kd` ile `mix.s0` aynı fonksiyonu hesapladığı sürece ⟦kd⟧(mix.s0, int) = ⟦mix.s0⟧(mix.s0, int); aşağıda bunu da doğrudan, S0 yorumlayıcısında çalışan `mix.s0` ile sınayacağız. Kaynağın tamamı dersin sonunda; burada üç önemli parçası.

**Durumu elden ele vermek.** C'deki `mix` belleği global bir dizide tutuyordu. S0'da atama yok; `indirge` her seferinde `(sonuç . bellek)` çifti döndürüyor ve bellek bir sonraki hesaba aktarılıyor:

```scheme
(define (liste-indirge l sa sd da dk prog bellek)
  (if (null? l)
      (cons '() bellek)
      (liste-2 l sa sd da dk prog (indirge (car l) sa sd da dk prog bellek))))
(define (liste-2 l sa sd da dk prog sb)
  (liste-3 (car sb) (liste-indirge (cdr l) sa sd da dk prog (cdr sb))))
```

`liste-2`'nin `sb` parametresi gövdede iki kez kullanılıyor (`car sb` ve `cdr sb`). Ders 20.5'teki kopyalama kuralı tam bu kalıp için: ikinci projeksiyonda `sb`'nin kodu bir `indirge` çağrısı ve kopyalansaydı derleyici her alt ifadeyi iki kez derlerdi. (İlk denemede kural yoktu: üretilen derleyici, genel `mix`'ten **6 kat yavaş** çıktı.)

**Hile (The Trick).** Bellekteki bir kaydın fonksiyon adı, ikinci projeksiyonda **dinamik**: hangi fonksiyonların özelleştirileceği derlenen programa bağlı. Adla tanımı aramak (`fonk-bul f prog`) bu yüzden dinamik bir sonuç verir ve tanımın gövdesi, yani `indirge`'nin işlediği ifade, dinamik olur. Bu felaket olurdu: derleyici, yorumlayıcının kodunu çalışma anında yorumlayan bir `mix` olurdu. Çözüm, Jones–Gomard–Sestoft'un "hile" dediği kalıp: dinamik adı, **statik** bir tanım listesinde dolaşarak karşılaştırmak:

```scheme
(define (fonk-ile prog tanimlar f kayit bellek i)
  (if (null? tanimlar)
      'tanimsiz-fonksiyon
      (if (eq? f (car (car tanimlar)))
          (tanim-uret prog (car tanimlar) kayit bellek i)
          (fonk-ile prog (cdr tanimlar) f kayit bellek i))))
```

`(eq? f ...)` dinamik, ama her kolunda `(car tanimlar)` **statik**. İkinci projeksiyonda bu, yorumlayıcının her fonksiyonu için bir dal üreten bir `if` zincirine dönüşüyor; her dalda o fonksiyonun gövdesi statik ve derleyiciye derlenmiş olarak giriyor. Sonlu ve statik bir kümeden gelen dinamik bir değer, kümenin elemanları üzerinde dolaşarak "statikleştiriliyor". Ders 20.7'de yorumlayıcının kendisinde de aynı kalıbı kullanacağız.

**Genelleştirme.** Ana döngünün sayacı `i` 0'dan başlıyor ve her turda bir artıyor: Ders 20.5'teki `say` örneğinin aynısı. İşaretsiz bırakınca ikinci projeksiyon, "`dongu2`'yi `i` = 0, 1, 2, ... için özelleştir" diyerek hiç bitmedi. `(genellestir (+ i 1))` sayacı dinamik yapıyor.

`kd bta mix.s0 mix SSD` (program ve giriş adı statik, statik değerler dinamik) bölümlemesi:

| Fonksiyon | Statik | Dinamik |
| --- | --- | --- |
| `indirge`, `liste-indirge`, `sif-devam`, `dif-1`, `acil-1`, `ozel-1` | `e`, `sa`, `da`, `prog` | `sd`, `dk`, bellek |
| `fonk-ile`, `tanim-uret` | `prog`, `tanimlar` / `tanim` | `f`, kayıt, bellek, `i` |
| `bul` | `x`, `adlar` | `degerler` |
| `ilkel`, `artik-islem` | `op` | argümanlar |
| `kopya-guvenli` | parametreler, gövde | kodlar |
| `sayim`, `fonk-bul` | hepsi | — |
| `bellek-ara`, `ozel-2`, `ozel-3` | `f` | değerler, bellek |

İşlenen ifade (`e`), statik ve dinamik adlar (`sa`, `da`) ve program statik; değerler, kodlar ve bellek dinamik. Bu, iyi bir derleyicinin bölümlemesi: derleyici, kaynak programın yapısını derleme anında bilir, değerlerini bilmez.

## 5. İkinci projeksiyon: derleyici

```text
$ ./kd bta akis.s0 calistir SD > akis.ann
$ ./kd bta mix.s0 mix SSD > mix.ann
$ ./kd ozel mix.s0 mix "$(cat akis.ann)" calistir '?' > derleyici.s0
2939 acilim, 86 kopyalama kuraliyla ozellestirme, 142 artik fonksiyon
```

5 milisaniyede 142 fonksiyonluk (22 KB) bir S0 programı. Bir parçası:

```scheme
(define (indirge-37 sd dk bellek) (sif-devam-46 sd dk (cons (eq? (car (car (car sd))) ':=) bellek)))
(define (sif-devam-46 sd dk sb)
  (if (car sb) (indirge-55 sd dk (cdr sb)) (indirge-56 sd dk (cdr sb))))
(define (bellek-ara-47 s bellek)
  (if
    (null? bellek)
    #f
    (if
      (eq? 'komutlar (car (car bellek)))
      ...
```

`indirge-37`, `mix`'in yorumlayıcının `komutlar` fonksiyonundaki ilk `if`'e özelleştirilmiş hali: "sıradaki komut bir atama mı?" Derlenen programın komutları dinamik (derleyicinin girdisi), dolayısıyla soru kalıyor; ama `komutlar`'ın kodunu dolaşmak, `if`'in bir `sif` olduğunu anlamak, işaretlere bakmak, hepsi gitti. `bellek-ara-47`'de `'komutlar` sabiti, `mix`'in "hangi fonksiyonun kopyasını arıyorum?" sorusunun cevabı: statik, derleyicinin içine yazılmış. Derleyicinin gerisi aynı şekilde: yorumlayıcının her ifadesi için, o ifadenin **kodunu üreten** bir fonksiyon.

Derleyiciyi üç programda sınayalım:

```text
$ ./kd calistir derleyici.s0 mix-1 "($(cat ebob.ak))" > ebob_p2.s0
$ cmp ebob_p1.s0 ebob_p2.s0 && echo ayni
ayni
```

| Program | ⟦mix.s0⟧(akis, p) | ⟦derleyici⟧(p) | Hedefler |
| --- | --- | --- | --- |
| Öklid | 81 100 adım | 4 680 adım | aynı |
| Faktöriyel | 83 797 adım | 3 816 adım | aynı |
| Toplam | 112 040 adım | 5 244 adım | aynı |

Üç programda da derleyici, birinci projeksiyonla **karakteri karakterine** aynı hedefi üretiyor ve bunu genel `mix`'ten 17–22 kat az adımda yapıyor. Fark, `mix`'in yorumlayıcının kodunu her seferinde yeniden okuması (işaretlere bakmak, `fonk-bul` ile tanım aramak, `sayim` ile kullanım saymak); derleyici bunları bir kez, kendi üretilişi sırasında yaptı.

## 6. Üçüncü projeksiyon: cogen

```text
$ ./kd ozel mix.s0 mix "$(cat mix.ann)" mix '?' > cogen.s0
14126 acilim, 748 kopyalama kuraliyla ozellestirme, 744 artik fonksiyon
```

18 milisaniyede 744 fonksiyon (129 KB). Bu program bir **yorumlayıcı alıp derleyici veriyor**:

```text
$ ./kd calistir cogen.s0 mix-1 "($(cat akis.ann) calistir)" > derleyici_c.s0
627161 adim, 0.012 s
$ cmp derleyici.s0 derleyici_c.s0 && echo "cogen(akis) = 2. projeksiyonun derleyicisi"
cogen(akis) = 2. projeksiyonun derleyicisi
$ ./kd calistir cogen.s0 mix-1 "($(cat mix.ann) mix)" > cogen_c.s0
10706480 adim, 0.177 s
$ cmp cogen.s0 cogen_c.s0 && echo "cogen(mix) = cogen"
cogen(mix) = cogen
```

İki eşitlik de tutuyor. İkincisi, Ders 20.2'deki quine'ın derleyici boyutundaki hali: `cogen` kendi işaretli kaynağını girdi olarak alıp kendisini, 129 KB'ın tek bir baytı bile farklı olmadan yeniden üretiyor.

Son bir sınama, dıştaki `mix`'i C'deki `kd` değil, S0 yorumlayıcısında çalışan `mix.s0` yapmak, yani öz-uygulamanın tamamını S0'da yürütmek:

```text
$ ./kd calistir mix.s0 mix "$(cat mix.ann)" mix "($(cat akis.ann) calistir)" > derleyici_s.s0
7669963 adim, 0.089 s
$ cmp derleyici.s0 derleyici_s.s0 && echo "mix.s0(mix, akis) = derleyici"
mix.s0(mix, akis) = derleyici
```

| Ne üretiliyor | Genel yoldan | Özel yoldan | Oran |
| --- | --- | --- | --- |
| hedef (Öklid) | ⟦mix⟧(akis, ebob): 81 100 adım | ⟦derleyici⟧(ebob): 4 680 | 17× |
| derleyici | ⟦mix⟧(mix, akis): 7 669 963 adım | ⟦cogen⟧(akis): 627 161 | 12× |
| cogen | ⟦mix⟧(mix, mix): 42 305 431 adım | ⟦cogen⟧(mix): 10 706 480 | 4× |

Her satırda özelleştirilmiş program, genel `mix`'in yaptığı işi daha az adımda yapıyor; kazanç, statik girdinin (yorumlayıcının ya da `mix`'in kodu) ne kadar "yorumlandığına" bağlı. Son satırın oranı küçük, çünkü `mix`'in işinin büyük kısmı zaten dinamik (bellek aramaları, kod kurma).

## 7. Ne öğrendik?

**Derleyiciyi yazmadık.** Yorumlayıcıyı (49 satır) yazdık; derleyiciyi (142 fonksiyon) `mix` türetti. Derleyicinin doğruluğu, `mix`'in doğruluğuna ve yorumlayıcının doğruluğuna indirgeniyor: ikincisini okumak ve sınamak birincisinden çok daha kolay. Faz 18'de her DSL için bir yorumlayıcı **ve** bir üretici yazmıştık; ikisinin tutarlılığını fark testiyle sınamıştık (Ders 18.19). Futamura'nın yolunda tutarlılık bir **teorem**: üretici, yorumlayıcının kendisinden çıkıyor.

**Kendine uygulama kolay değil.** Bu dersin araçları çalışana kadar üç hata düzeltildi ve üçü de kısmi değerlendirmenin bilinen tuzakları:

- `fonk-ile`'nin "bulunamadı" kolunda `(car '())` vardı (bilerek bir hata). İkinci projeksiyonda hile tanım listesini statik dolaşırken o kola da **statik olarak** girdi ve özelleştirici `car` hatasıyla durdu. Çalışma anında hiç girilmeyecek bir kol, özelleştirme anında hesaplanıyor (**spekülatif değerlendirme**). Kol bir sembol döndürecek şekilde değiştirildi.
- `i` sayacı genelleştirilmedi: özelleştirme bitmedi (Ders 20.5).
- Kopyalama kuralı yoktu: derleyici doğruydu ama genel `mix`'ten yavaştı.

**Kalite bölümlemeyle belirleniyor.** İyi bir derleyici, `mix.s0`'ın bölümlemesinde ifadenin ve adların statik kalmasından geliyor; bunun için `mix.s0`'ı yazarken adları ve değerleri ayrı listelerde tuttuk ve hileyi kullandık. Jones bu kaliteyi ölçmek için bir ölçüt önerdi (**Jones optimalliği**): `mix`, kendi dilinin bir yorumlayıcısına (S0'da yazılmış bir S0 yorumlayıcısı) bir programla özelleştirilince o programın **kendisini** (en fazla adlar değişmiş) geri vermeli. Yani yorumlama katının bütün yükü kalkmalı. Ders 20.3'teki kulenin her katı 150 kat yavaşlatıyordu; Jones-optimal bir `mix` o katsayıyı 1'e indirir.

---

## Alıştırmalar

**1** – `akis.s0`'da `bul` ve `ata`'yı tek bir `((ad . değer) ...)` listesiyle çalışacak şekilde yeniden yaz. `kd bta` sonucu nasıl değişir? Birinci projeksiyonun hedefi neye benzer?

**2** – Faktöriyel programının hedefini oku (`kd ozel akis.s0 calistir "$(cat fakt.ak)" '?'`). Kaç artık fonksiyon var, her biri hangi bloğa karşılık geliyor? Kopyalama kuralı kaç kez devreye girdi ve neden?

**3** – Derleyicinin başındaki `mix-1` fonksiyonunda `(null? (cons ...))` gibi her zaman aynı sonucu veren ifadeler var. Nereden geliyorlar ve hangi sadeleştirme kuralı onları kaldırırdı?

**4** – Üçüncü projeksiyonun dıştaki `mix`'i `kd`, içteki `mix.s0`. Dıştaki için de `mix.s0`'ı S0 yorumlayıcısında çalıştırsaydık sonuç değişir miydi? `tumu.sh`'nin son satırı neyi sınıyor?

<details>
<summary>Cevaplar</summary>

**1** – Ad ve değer aynı `cons` hücresinde olunca, değeri dinamik olan liste uyum kuralıyla bütünüyle dinamik oluyor; `bul`'un `adlar` parametresi D, karşılaştırmalar `(eq? x (car (car deg)))` dinamik. Denedik: Öklid'in hedefi 4 yerine 12 artık fonksiyon; aralarında `(define (bul-2 deg) (if (eq? 'b (car (car deg))) (cdr (car deg)) (bul-2 (cdr deg))))` gibi, değişkeni çalışma anında listede arayan kopyalar ve `ata-6` gibi listeyi yeniden kuran döngüler var. Her okuma bir döngü olmuş; yorumlama yükünün önemli bir kısmı hedefe taşınmış. Bu, Bölüm 2'deki "statik ve dinamik bilgiyi ayır" kuralının neden önemli olduğunu gösteriyor.

**2** – Beş fonksiyon (`calistir-1` ve dört artık fonksiyon): `calistir-1` girişte `bas`'ı (`r := 1`) ve `dongu`'nun sınamasını açılmış olarak içeriyor; `blok-2` `son` (`r`'yi döndür), `blok-3` `adim`'in ilk ataması, `komutlar-4` ikinci ataması, `komutlar-5` `dongu`'nun sınaması. Kural iki kez devreye girdi: `r := r * n`'den sonra liste `*` içeriyor, `n := n - 1`'den sonra `-`; ikisinden sonra da `komutlar`'ın `deg`'i birden çok kez kullanılıyor.

**3** – `mix`'in ilk satırları belleği tek kayıtla kurup `(uzunluk bellek)` ile `i`'yi karşılaştırıyor. İkinci projeksiyonda bellek dinamik (statik değerler dinamik), ama ilk kaydın **yapısı** belli: `(cons kayit '())`. `(null? (cons a b))` her zaman `#f`, `(car (cons a b))` zaten sadeleşiyor ama `null?` ve `pair?` sadeleşmiyor. `artik-islem`'e `(null? (cons a b)) → #f` ve `(pair? (cons a b)) → #t` eklemek bu artıkları kaldırır (S0'da yan etki olmadığı için `a` ve `b`'nin hesabını atlamak güvenli; ama `a` ya da `b` sonlanmayan bir hesapsa yine Ders 20.4'teki "hesabı silme" sorusu).

**4** – Değişmezdi, çünkü `kd` ile `mix.s0` aynı algoritmanın iki uygulaması ve üç programda aynı çıktıyı verdikleri sınandı. Son satır tam bunu doğrudan sınıyor: dıştaki `mix` de `mix.s0` iken (S0 yorumlayıcısının altında, 7,7 milyon adımda) ikinci projeksiyonun derleyicisi, `kd` ile elde edilenle karakteri karakterine aynı. Üçüncü projeksiyonun aynı biçimde tam S0'da çalıştırılması 42 milyon adımda aynı `cogen`'i verdi.

</details>

---

## Kaynaklar

- Yoshihiko Futamura, "Partial Evaluation of Computation Process—An Approach to a Compiler-Compiler", *Systems, Computers, Controls* 2(5), 1971 (yeniden basım: *Higher-Order and Symbolic Computation* 12(4), 1999).
- Neil D. Jones, Peter Sestoft ve Harald Søndergaard, "An Experiment in Partial Evaluation: The Generation of a Compiler Generator", *Rewriting Techniques and Applications*, LNCS 202, 1985.
- Neil D. Jones, Carsten K. Gomard ve Peter Sestoft, *Partial Evaluation and Automatic Program Generation*, Prentice Hall, 1993, Bölüm 4 (akış dili ve "hile"), 5 ve 7.
- Neil D. Jones, "Challenging Problems in Partial Evaluation and Mixed Computation", *New Generation Computing* 6, 1988 (Jones optimalliği).
- Sergei A. Romanenko, "Arity Raiser and Its Use in Program Specialization", *ESOP* 1990.
- Andrei P. Ershov, "On the Essence of Compilation", 1978.

**Sıradaki ders:** Futamura uygulaması. Faz 18'deki durum makinesi yorumlayıcısının S0'da bir hali, turnikenin birinci projeksiyonla derlenmesi, cogen'den elde edilen durum makinesi derleyicisi ve Ders 18.6'da elle yazdığımız üreticiyle karşılaştırma.

---

## Ek: mix.s0'ın tam kaynağı

<details>
<summary>mix.s0</summary>

```scheme
; mix.s0: cevrimdisi ozellestirici, S0 ile (Ders 20.6).
; Girdi: isaretli program ((f (statik parametreler) (dinamik parametreler) govde) ...),
;        giris fonksiyonu f ve f'nin statik parametrelerinin degerleri.
; Cikti: artik program ((define (f-1 d ...) kod) ...).
; Algoritma kd.c'deki mix ve indirge ile birebir ayni: ayni sira, ayni adlar.
; Bellek (memo) her adimda elden ele verilir: indirge (sonuc . bellek) dondurur.
; Bellek kaydi: (f statik-degerler artik-ad), olusturulma sirasiyla.

(define (mix prog f sdeger)
  (dongu prog (cons (cons f (cons sdeger (cons (ad f 1) '()))) '()) 0))

; bellekteki i. kaydi isle; kayitlar islendikce yenileri eklenebilir
(define (dongu prog bellek i)
  (if (= i (uzunluk bellek))
      '()
      (dongu2 prog (sirada i bellek) bellek i)))
(define (dongu2 prog kayit bellek i)
  (fonk-ile prog prog (car kayit) kayit bellek i))
; "hile" (The Trick): kayittaki f dinamik, ama programin fonksiyonlari statik.
; Fonksiyonlari statik olarak dolasip f ile karsilastiriyoruz; eslesen dalda tanim statik kalir.
(define (fonk-ile prog tanimlar f kayit bellek i)
  (if (null? tanimlar)
      'tanimsiz-fonksiyon
      (if (eq? f (car (car tanimlar)))
          (tanim-uret prog (car tanimlar) kayit bellek i)
          (fonk-ile prog (cdr tanimlar) f kayit bellek i))))
(define (tanim-uret prog tanim kayit bellek i)
  (tanim-bitir prog tanim kayit
               (indirge (car (cdr (cdr (cdr tanim)))) (car (cdr tanim)) (car (cdr kayit))
                        (car (cdr (cdr tanim))) (car (cdr (cdr tanim))) prog bellek)
               i))
; genellestir: calisma aninda bir sey yapmaz; BTA'ya i'nin dinamik olmasi gerektigini soyler (Ders 20.5).
; Yoksa i, dinamik kontrol altinda surekli buyuyen statik bir deger olur ve ozellestirme bitmez.
(define (tanim-bitir prog tanim kayit sb i)
  (cons (cons 'define (cons (cons (car (cdr (cdr kayit))) (car (cdr (cdr tanim)))) (cons (car sb) '())))
        (dongu prog (cdr sb) (genellestir (+ i 1)))))

; ---- indirgeme: isaretli bir ifadeyi statik degerlerle hesapla, dinamik kisimlar icin kod kur ----
; sa/sd: statik adlar ve degerleri; da/dk: dinamik adlar ve kodlari
(define (indirge e sa sd da dk prog bellek)
  (if (eq? (car e) 'sabit) (cons (car (cdr e)) bellek)
  (if (eq? (car e) 'sdeg) (cons (bul (car (cdr e)) sa sd) bellek)
  (if (eq? (car e) 'ddeg) (cons (bul (car (cdr e)) da dk) bellek)
  (if (eq? (car e) 'lift) (kaldir-sb (indirge (car (cdr e)) sa sd da dk prog bellek))
  (if (eq? (car e) 'sop) (sop-sb (car (cdr e)) (liste-indirge (cdr (cdr e)) sa sd da dk prog bellek))
  (if (eq? (car e) 'dop) (dop-sb (car (cdr e)) (liste-indirge (cdr (cdr e)) sa sd da dk prog bellek))
  (if (eq? (car e) 'sif) (sif-devam e sa sd da dk prog (indirge (car (cdr e)) sa sd da dk prog bellek))
  (if (eq? (car e) 'dif) (dif-1 e sa sd da dk prog (indirge (car (cdr e)) sa sd da dk prog bellek))
  (if (eq? (car e) 'acil) (acil-1 e sa sd da dk prog (liste-indirge (car (cdr (cdr e))) sa sd da dk prog bellek))
  (ozel-1 e sa sd da dk prog (liste-indirge (car (cdr (cdr e))) sa sd da dk prog bellek))))))))))))

(define (liste-indirge l sa sd da dk prog bellek)
  (if (null? l)
      (cons '() bellek)
      (liste-2 l sa sd da dk prog (indirge (car l) sa sd da dk prog bellek))))
(define (liste-2 l sa sd da dk prog sb)
  (liste-3 (car sb) (liste-indirge (cdr l) sa sd da dk prog (cdr sb))))
(define (liste-3 x sb) (cons (cons x (car sb)) (cdr sb)))

(define (bul x adlar degerler)
  (if (eq? x (car adlar)) (car degerler) (bul x (cdr adlar) (cdr degerler))))

(define (kaldir-sb sb) (cons (kaldir (car sb)) (cdr sb)))
(define (kaldir v)
  (if (number? v) v (if (eq? v #t) v (if (eq? v #f) v (cons 'quote (cons v '()))))))

(define (sop-sb op sb) (cons (ilkel op (car sb)) (cdr sb)))
(define (ilkel op a)
  (if (eq? op '+) (+ (car a) (car (cdr a)))
  (if (eq? op '-) (- (car a) (car (cdr a)))
  (if (eq? op '*) (* (car a) (car (cdr a)))
  (if (eq? op '/) (/ (car a) (car (cdr a)))
  (if (eq? op '%) (% (car a) (car (cdr a)))
  (if (eq? op '=) (= (car a) (car (cdr a)))
  (if (eq? op '<) (< (car a) (car (cdr a)))
  (if (eq? op 'car) (car (car a))
  (if (eq? op 'cdr) (cdr (car a))
  (if (eq? op 'cons) (cons (car a) (car (cdr a)))
  (if (eq? op 'null?) (null? (car a))
  (if (eq? op 'pair?) (pair? (car a))
  (if (eq? op 'eq?) (eq? (car a) (car (cdr a)))
  (if (eq? op 'equal?) (equal? (car a) (car (cdr a)))
  (if (eq? op 'ad) (ad (car a) (car (cdr a)))
  (if (eq? op 'number?) (number? (car a))
  (symbol? (car a)))))))))))))))))))

; artik islem; (car (cons a b)) -> a, (cdr (cons a b)) -> b
(define (dop-sb op sb) (cons (artik-islem op (car sb)) (cdr sb)))
(define (artik-islem op args)
  (if (eq? op 'car) (car-cdr-sade op args (car args))
  (if (eq? op 'cdr) (car-cdr-sade op args (car args))
  (cons op args))))
(define (car-cdr-sade op args x)
  (if (pair? x)
      (if (eq? (car x) 'cons)
          (if (eq? op 'car) (car (cdr x)) (car (cdr (cdr x))))
          (cons op args))
      (cons op args)))

(define (sif-devam e sa sd da dk prog sb)
  (if (car sb)
      (indirge (car (cdr (cdr e))) sa sd da dk prog (cdr sb))
      (indirge (car (cdr (cdr (cdr e)))) sa sd da dk prog (cdr sb))))

; dinamik if: sinamanin kodu bir sabite indiyse (ornegin #t) dali simdi sec
(define (dif-1 e sa sd da dk prog sb1)
  (if (sabit-kod (car sb1))
      (if (car sb1)
          (indirge (car (cdr (cdr e))) sa sd da dk prog (cdr sb1))
          (indirge (car (cdr (cdr (cdr e)))) sa sd da dk prog (cdr sb1)))
      (dif-2 e sa sd da dk prog (car sb1) (indirge (car (cdr (cdr e))) sa sd da dk prog (cdr sb1)))))
(define (sabit-kod k) (if (pair? k) (eq? (car k) 'quote) (if (symbol? k) #f #t)))
(define (dif-2 e sa sd da dk prog k sb2)
  (dif-3 k (car sb2) (indirge (car (cdr (cdr (cdr e)))) sa sd da dk prog (cdr sb2))))
(define (dif-3 k a sb3)
  (cons (cons 'if (cons k (cons a (cons (car sb3) '())))) (cdr sb3)))

; acilim (unfold). Kopyalama kurali: govdede birden cok kez kullanilan bir dinamik parametreye
; kopyalanamayan bir kod gidiyorsa acma; cagriyi ozellestir (artik bir fonksiyon cagrisi yap).
(define (acil-1 e sa sd da dk prog sbs)
  (acil-2 (car (cdr e)) (fonk-bul (car (cdr e)) prog) (car sbs)
          (liste-indirge (car (cdr (cdr (cdr e)))) sa sd da dk prog (cdr sbs)) prog))
(define (acil-2 f tanim s sbd prog)
  (if (kopya-guvenli (car (cdr (cdr tanim))) (car sbd) (car (cdr (cdr (cdr tanim)))))
      (indirge (car (cdr (cdr (cdr tanim)))) (car (cdr tanim)) s (car (cdr (cdr tanim))) (car sbd) prog (cdr sbd))
      (ozel-2 f s sbd)))
(define (fonk-bul f tanimlar)
  (if (eq? f (car (car tanimlar))) (car tanimlar) (fonk-bul f (cdr tanimlar))))
(define (kopya-guvenli ps ks govde)
  (if (null? ps)
      #t
      (if (< 1 (sayim (car ps) govde))
          (if (kopyalanabilir (car ks)) (kopya-guvenli (cdr ps) (cdr ks) govde) #f)
          (kopya-guvenli (cdr ps) (cdr ks) govde))))
; kopyalanabilir kod: degisken, sabit, ve bunlardan car, cdr, cons ile kurulanlar
(define (kopyalanabilir k)
  (if (pair? k)
      (if (eq? (car k) 'quote) #t
      (if (eq? (car k) 'car) (kopyalanabilir (car (cdr k)))
      (if (eq? (car k) 'cdr) (kopyalanabilir (car (cdr k)))
      (if (eq? (car k) 'cons) (if (kopyalanabilir (car (cdr k))) (kopyalanabilir (car (cdr (cdr k)))) #f)
      #f))))
      #t))
; (ddeg p) govdenin bir calismasinda en fazla kac kez degerlendirilir: if'in kollarindan buyugu
(define (sayim p e)
  (if (eq? (car e) 'ddeg) (if (eq? (car (cdr e)) p) 1 0)
  (if (eq? (car e) 'sabit) 0
  (if (eq? (car e) 'sdeg) 0
  (if (eq? (car e) 'lift) (sayim p (car (cdr e)))
  (if (eq? (car e) 'sif) (+ (sayim p (car (cdr e))) (enbuyuk (sayim p (car (cdr (cdr e)))) (sayim p (car (cdr (cdr (cdr e)))))))
  (if (eq? (car e) 'dif) (+ (sayim p (car (cdr e))) (enbuyuk (sayim p (car (cdr (cdr e)))) (sayim p (car (cdr (cdr (cdr e)))))))
  (if (eq? (car e) 'sop) (sayim-liste p (cdr (cdr e)))
  (if (eq? (car e) 'dop) (sayim-liste p (cdr (cdr e)))
  (+ (sayim-liste p (car (cdr (cdr e)))) (sayim-liste p (car (cdr (cdr (cdr e)))))))))))))))
(define (sayim-liste p l) (if (null? l) 0 (+ (sayim p (car l)) (sayim-liste p (cdr l)))))
(define (enbuyuk a b) (if (< a b) b a))

(define (ozel-1 e sa sd da dk prog sbs)
  (ozel-2 (car (cdr e)) (car sbs) (liste-indirge (car (cdr (cdr (cdr e)))) sa sd da dk prog (cdr sbs))))
(define (ozel-2 f s sbd)
  (ozel-3 f s (car sbd) (bellek-ara f s (cdr sbd)) (cdr sbd)))
(define (ozel-3 f s d bulunan bellek)
  (if bulunan
      (cons (cons bulunan d) bellek)
      (ozel-4 f s d (ad f (+ 1 (uzunluk bellek))) bellek)))
(define (ozel-4 f s d yeni bellek)
  (cons (cons yeni d) (sona-ekle bellek (cons f (cons s (cons yeni '()))))))
(define (bellek-ara f s bellek)
  (if (null? bellek)
      #f
      (if (eq? f (car (car bellek)))
          (if (equal? s (car (cdr (car bellek))))
              (car (cdr (cdr (car bellek))))
              (bellek-ara f s (cdr bellek)))
          (bellek-ara f s (cdr bellek)))))

(define (uzunluk l) (if (null? l) 0 (+ 1 (uzunluk (cdr l)))))
(define (sirada i l) (if (= i 0) (car l) (sirada (- i 1) (cdr l))))
(define (sona-ekle l x) (if (null? l) (cons x '()) (cons (car l) (sona-ekle (cdr l) x))))
```

</details>
