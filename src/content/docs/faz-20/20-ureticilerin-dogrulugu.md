---
title: "20.20 Üreticilerin doğruluğu"
description: "Üretilmiş üreticileri sınamak: bir özelleştiricinin doğruluğu tek bir denklem (⟦mix(p, s)⟧(d) = ⟦p⟧(s, d)) ve onu sınayan 73 satırlık rastgele sınayıcı; sonlanması garantili rastgele S0 programları ve rastgele bölümlemeler; ilk çalıştırmada çevrimdışı özelleştiricinin 300 programın 70'inde yanlış sonuç vermesi, nedeni (genelleştirme giriş fonksiyonunun bölümlemesini değiştirince statik girdilerin kaybolması) ve düzeltmesi; düzeltmeden sonra 1000 programda sıfır hata; bilerek eklenmiş yedi hatayla mutasyon sınaması: üretecin kapsamı, eşdeğer mutantlar, altın testlerin ve verim ölçümlerinin yakaladıkları; Csmith ve EMI'nin derleyicilerde bulduğu hatalar; CompCert ve CakeML ile doğrulanmış derleyiciler."
---

Bu fazda yazdığımız araçların bir özelliği var: bir hata, **çarpılarak** yayılıyor. Ders 20.6'daki `mix`'te bir hata, `mix`'in kendisiyle ürettiğimiz her derleyiciye, o derleyicilerin derlediği her programa ve `cogen`'in ürettiği her yeni derleyiciye taşınıyor. Ders 20.1'de bunu bir avantaj olarak sunmuştuk: "doğruluk bir kez ispatlanır". Tersi de doğru: yanlışlık da bir kez yapılıyor ve her yerde görünüyor. Bu ders, üretici üreten bir aracı nasıl sınayacağımızı soruyor ve cevabı Ders 20.4–20.7'nin `kd`'sine uygulayarak veriyor. Uygulama, o derslerde gözden kaçmış gerçek bir hata buldu.

---

## 1. Kâhin

Bir sınamanın en zor kısmı, doğru cevabın ne olduğunu söyleyen şey: **kâhin** (oracle). Elle yazılmış bir derleyici için kâhin zor bulunur (çıktı programın "doğru" olduğunu kim söyleyecek?). Bu fazın araçlarının çoğunun ise kâhini kendi tanımında:

| Araç | Kâhin | Ders |
| --- | --- | --- |
| özelleştirici | ⟦mix(*p*, *s*)⟧(*d*) = ⟦*p*⟧(*s*, *d*) | 20.4 |
| iki uygulama | `kd`'nin `mix`'i ile `mix.s0` aynı çıktıyı vermeli | 20.6 |
| Futamura | ⟦derleyici⟧(*p*) = ⟦mix⟧(int, *p*) | 20.6 |
| önyükleme | tez1.c = tez2.c | 20.18 |
| kodlayıcı ve çözücü | çöz(kodla(*x*)) = *x*; LLVM'in çıktısıyla aynı | 20.13 |
| kural tabanlı optimizer | anlam değişmemeli: rastgele değişkenlerle önce = sonra | 20.14 |
| komut seçici | üretilen assembly = C karşılığı | 20.12 |

Hepsi aynı kalıp: elimizde iki şey var ve **eşit olmaları** gerekiyor. Ders 18.19'daki fark testi; ama üreticilerde iki tarafı da elle yazmamız gerekmiyor, çünkü eşitlik zaten aracın tanımı.

Kâhin elde olunca geriye girdiler kalıyor. Elle yazılmış örnekler (`us`, `kategori`, `turnike`) değerli ama az; araç yazarının aklına gelen durumları sınıyorlar. **Rastgele** üretilmiş girdiler, aklına gelmeyenleri.

## 2. Rastgele programlar

`sina.py`, rastgele S0 programları üretip her birini iki özelleştiriciyle (çevrimiçi ve çevrimdışı) rastgele bir bölümlemeyle özelleştiriyor; artık programı ve özgün programı aynı girdiyle çalıştırıp karşılaştırıyor. Bir programı rastgele üretmenin tuzağı, üretilen programın **sonlanmaması**: o zaman kâhin hiçbir şey söylemiyor. Çözüm, programları yapı gereği sonlanan biçimde üretmek:

```python
def program(r):
    nf = r.randint(1, 4)
    satirlar = []
    for i in range(nf):
        govde = f"(if (< n 1) {ifade(r, 2, nf, False)} {ifade(r, 3, nf)})"   # taban durumda cagri yok
        satirlar.append(f"(define (f{i} n x y) {govde})")
    return "\n".join(satirlar) + "\n"
```

Her fonksiyonun ilk parametresi `n` bir **yakıt**: her çağrı `(- n 1)` ile yapılıyor ve `n < 1` olunca çağrı içermeyen bir taban ifadesi seçiliyor. (İlk sürümde taban ifadesinin de çağrı içerebileceğini unutmuştuk: `n` negatife düşüp sonsuza kadar gidiyordu ve sınayıcının kendisi zaman aşımına uğradı. Rastgele üretim, üretecin kendisini de sınıyor.) İfadeler `+ - * %`, `if` ve karşılaştırmalardan, isteğe bağlı olarak `car`/`cdr`/`cons`'tan oluşuyor; girdiler küçük sayılar; bölümleme, üç parametreden rastgele birkaçını statik yapıyor.

```text
$ python3 sina.py ./kd 300
HATA (cevrimdisi), deneme 1: girdi ['2', '1', '-2'], bolum SSD
(define (f0 n x y) (if (< n 1) (% (- y 5) 7) (if (< (if (< (% x 7) (% y 7)) (f1 (- n 1) x x) (f1 (- n 1) n y)) ...
(define (f1 n x y) (if (< n 1) x (f1 (- n 1) (+ (+ x y) (% x 7)) (+ (f0 (- n 1) x 7) (if (< 2 x) y y)))))
beklenen 2 bulunan -5
deneme=300 cevrimici=296 cevrimdisi=230 sonlanmadi=4 HATA=70
```

İlk çalıştırmada, ilk birkaç denemede: **çevrimdışı özelleştirici 300 programın 70'inde yanlış sonuç veriyor.** Çevrimiçi özelleştiricinin sonuçları doğru (4 programda statik bir değer sınırsız büyüdüğü için durmadı; bu bir hata değil, Ders 20.5'teki sonlanma sorunu).

## 3. Hata

Artık programa bakınca neden belli oluyor:

```text
$ ./kd ozel h1.s0 f0 2 1 '?' -genel
(define (f0-1 n x y)
  (if
    (< n 1)
    ...
```

Kullanıcı `n = 2` ve `x = 1`'in statik, yalnızca `y`'nin dinamik olduğunu söyledi; artık program ise **üç** parametre alıyor ve statik değerler hiçbir yerde yok. `f0`, `f1`'in içinden dinamik kontrol altında `(- n 1)` ile çağrılıyor; `-genel` sezgisi (Ders 20.5) bu büyüyen değeri görüp `f0`'ın `n` ve `x` parametrelerini dinamik yaptı. Ama `f0` aynı zamanda **giriş** fonksiyonu: bölümlemesi kullanıcının verdiğiydi ve `mix`'e verilen statik değerler o bölümlemeye göre sıralanmıştı. BTA'nın girişin bölümlemesini değiştirmesi, statik değerleri sessizce düşürdü.

Ders 20.5–20.7'deki örnekler neden bu hatayı göstermedi? Çünkü özyinelemeli örnekleri yazarken girişi hep bir sarmalayıcıya koymuştuk (`say.s0`'daki `basla`, `mod3.s0`'daki `basla`): giriş fonksiyonu hiç çağrılmayan bir fonksiyondu. Elle yazılmış örnekler, yazarın alışkanlıklarını taşıyor; rastgele programların alışkanlığı yok. Jones–Gomard–Sestoft'un kitabındaki çözüm de bu: girişi her zaman yapay bir "hedef" fonksiyona almak. `kd`'ye eklenen düzeltme, bunu yalnızca gerektiğinde yapıyor:

```c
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
```

```text
$ ./kd ozel h1.s0 f0 2 1 '?' -genel
uyari: f0'nin bolumlemesi degisti; giris bir sarmalayiciya alindi
(define (giris-1 y)
  ...
$ python3 sina.py ./kd 1000 7
deneme=1000 cevrimici=986 cevrimdisi=1000 sonlanmadi=14 HATA=0
$ python3 sina.py ./kd 1000 7 -liste
deneme=1000 cevrimici=994 cevrimdisi=1000 sonlanmadi=6 HATA=0
```

Bin programda sıfır hata, listelerle de. Düzeltme, Ders 20.6–20.7'deki bütün sonuçları değiştirmeden bıraktı: `tumu.sh`'nin dokuz denetimi (iki `mix`'in eşitliği, üç projeksiyon, `cogen`'in sabit noktası) ve turnikenin çıktısı aynı; o örneklerde girişin bölümlemesi hiç değişmiyordu. Ders 20.7'nin ekindeki `kd.c` düzeltilmiş halidir.

## 4. Sınayıcıyı sınamak

Sıfır hata, sınayıcının iyi olduğunu mu gösteriyor, yoksa hataları göremediğini mi? Bunu ölçmenin yolu **mutasyon sınaması** (DeMillo, Lipton ve Sayward, 1978): araca bilerek küçük hatalar (mutantlar) eklemek ve sınayıcının kaçını yakaladığını saymak. `mutasyon.py`, `kd.c`'ye yedi tek satırlık hata ekleyip her biri için 300 rastgele program çalıştırıyor:

| Eklenen hata | 300'de yakalanan | `-liste` ile |
| --- | --- | --- |
| `(car (cons a b))` sadeleştirmesi tersine (`b` veriyor) | 0 | 84 |
| bellek, statik değerlere bakmadan eşleştiriyor | 13 | 15 |
| sabite inen dinamik sınamada kollar ters | 0 | 0 |
| BTA: `if`'in sınaması uyuma katılmıyor | 0 | 0 |
| çevrimiçi: statik `if`'te kollar ters | 108 | 118 |
| kaldırma: negatif sayılar yanlış koda dönüşüyor | 114 | 126 |
| kopyalama kuralı kapalı | 0 | 0 |

Yakalanmayan dört mutant, dört farklı ders veriyor.

**Üretecin kapsamı.** `car`/`cdr` hatası, liste işlemi içermeyen programlarla hiçbir zaman ortaya çıkamaz: hatalı kod hiç çalışmıyor. Üretece liste işlemleri eklenince (`-liste`) 300 programın 84'ünde yakalandı. Rastgele sınamanın gücü, üretilen programların dilin ne kadarını kapsadığıyla sınırlı.

**Seyrek yollar.** "Sabite inen sınama" kuralı (Ders 20.5) yalnızca dinamik bir `if`'in sınamasının kodu bir sabite indiğinde çalışıyor; rastgele aritmetik programlarda bu neredeyse hiç olmuyor. Aynı mutant, Ders 20.7'nin turnike testinde **hemen** yakalanıyor: koşulu `#t` olan geçişler tam bu yolu kullanıyor.

```text
$ ./kd_m3 ozel makine.s0 calistir "$(cat turnike.mk)" '?' -genel > t.s0 && ./kd calistir t.s0 calistir-1 '((jeton 20) ...)'
(Acik 1 10 0)                     # dogrusu: (Kilitli 8 15 1)
```

Rastgele testler ile alana özgü elle yazılmış testler birbirini tamamlıyor; ikisinden biri yetmiyor.

**Eşdeğer mutantlar.** BTA'daki mutasyon (`k | a | b` yerine `a | b`) hiçbir testte ortaya çıkmıyor, çünkü **gerçekten** zararsız: `isaretle` fonksiyonu `if`'in sınamasının bağlama zamanını kendisi yeniden hesaplıyor ve "dinamik parametreli fonksiyonun sonucu dinamiktir" kuralı geri kalanını örtüyor. Mutasyon sınamasının bilinen bir sorunu: bazı mutantlar programın anlamını değiştirmiyor ve hiçbir test onları "öldüremez". Burada bir yan ürünü var: BTA'da gereksiz bir hesap olduğunu gösteriyor.

**Doğruluk değil, verim.** Kopyalama kuralını kapatmak anlamı değiştirmiyor (kopyalanan kod doğru, yalnızca tekrar hesaplanıyor), dolayısıyla hiçbir doğruluk testi onu yakalayamaz. Yakalayan şey bir **verim** ölçümü:

```text
$ ./kd    ... ikinci projeksiyon; derleyici ebob'u derliyor:   4680 adim
$ ./kd_m7 ... ikinci projeksiyon; derleyici ebob'u derliyor: 149097 adim
```

Kopyalama kuralı olmadan üretilen derleyici 32 kat yavaş (Ders 20.6'da ilk denemede gördüğümüz durum). Üreticiler için "doğru ama yavaş" bir hata sınıfı ve onu yakalamak için ölçüm eşiklerine sahip testler gerekiyor: Ders 18.19'daki altın dosyalara bir de "adım sayısı şunu aşmamalı" satırı.

## 5. Gerçek derleyiciler

Bu dersin yöntemi, derleyici sınamanın son on beş yılındaki en verimli yönteminin küçük bir hali:

- **Csmith** (Yang, Chen, Eide ve Regehr, PLDI 2011): tanımsız davranış içermeyen rastgele C programları üretip GCC ve LLVM'in farklı sürümleri ve seçenekleriyle derleyip çıktılarını karşılaştırıyor (fark testi). Üç yılda 325'ten fazla hata buldu. Programları sonlanan ve tanımlı tutmak, `sina.py`'nin yakıt hilesinin çok daha zor bir hali: Csmith'in kodunun büyük kısmı tanımsız davranıştan kaçınmakla ilgili.
- **EMI** (Le, Afshari ve Su, PLDI 2014): "girdide hiç çalışmayan kodu değiştir, çıktı değişmemeli" ilkesiyle, ikinci bir derleyiciye gerek duymadan kâhin üretiyor. Yüzlerce GCC ve LLVM hatası buldu.
- **CompCert** (Leroy, 2006–2009): C'nin büyük bir alt kümesi için, Coq kanıt yardımcısında yazılmış ve doğruluğu **ispatlanmış** bir derleyici. Ana teorem: derlenmiş programın gözlenebilir davranışı, kaynağınkiyle aynı. Csmith ekibi, CompCert'in ispatlanmış orta katmanında hiç hata bulamadığını raporladı; bulunan az sayıdaki hata, ispatın kapsamı dışındaki ön uçtaydı.
- **CakeML** (Kumar, Myreen, Norrish ve Owens, POPL 2014): ML'nin bir lehçesi için HOL4'te doğrulanmış bir derleyici; kendisi de doğrulanmış bir biçimde **önyüklenmiş**: Ders 20.18'deki sabit noktanın ispatlı hali, Thompson'ın güven sorusuna verilmiş en güçlü cevaplardan biri.

Bu fazın açısından en ilginç olanı, ispatın **nereye** yapıldığı. Futamura'nın yolunda, `mix`'in doğruluğu ispatlanırsa ondan üretilen her derleyici kendiliğinden doğru (Ders 20.1). Doğrulanmış kısmi değerlendiriciler üzerine çalışmalar var, ama pratikte ispat çoğu zaman bir derleyiciye (CompCert) ya da her çeviriye ayrı ayrı (Ders 19.23'teki çeviri doğrulaması, Alive) uygulanıyor. Bir sınayıcı ise ucuz ve her araç için hemen yazılabiliyor: `sina.py` 73 satır ve iki dakika içinde bir hata buldu.

---

## Alıştırmalar

**1** – `sina.py`'nin rastgele programları her zaman `(n x y)` parametreli. Bölümlemenin `n`'yi statik yaptığı durumlarda artık programlar nasıl görünür? Rastgele programları farklı parametre sayılarıyla üretmek hangi hataları ortaya çıkarabilir?

**2** – `mix.s0` ile `kd`'nin `mix`'ini rastgele programlarla karşılaştıran bir sınama yaz (aynı işaretli programla iki çıktının eşitliği). Bu sınama, `kd`'deki hangi mutantları, `sina.py`'nin yakalayamadığı halde yakalayabilir?

**3** – Verim mutantı için otomatik bir test öner: hangi ölçüyü, hangi eşikle karşılaştırırsın? Eşik çok sıkıysa ne olur?

**4** – CompCert'in ispatı "derlenmiş program kaynakla aynı gözlenebilir davranışı gösterir" diyor. Bu teorem bir derleyicinin **hızlı** kod ürettiğini söylüyor mu? Kopyalama kuralı mutantı CompCert'te olsaydı ispat onu yakalar mıydı?

<details>
<summary>Cevaplar</summary>

**1** – `n` statik olunca bütün yakıt hesapları özelleştirme sırasında yapılır: özyineleme tamamen açılır (statik `if` ve `n` küçüldükçe), artık program genellikle tek bir büyük ifade olur. Farklı parametre sayıları, `kd`'nin parametre listelerini işleyen kodunu (bölümleme dizisi, statik ve dinamik parametrelerin sırası, `al`/`bul` yürüyüşleri) sınar; örneğin hiç dinamik parametresi olmayan bir giriş fonksiyonu (sıfır parametreli artık program) ya da hiç statik parametresi olmayan bir fonksiyon. Sınır durumlar, rastgele üretecin özellikle ürettiği şeyler olmalı.

**2** – Her rastgele program için `kd bta` ile işaretli programı al, `kd mix` ve `kd calistir mix.s0 mix ...` ile iki artık programı üret, metin olarak karşılaştır. Bu sınama, iki uygulamanın **aynı** algoritma olduğunu sınıyor; `kd`'nin yalnızca C tarafında yapılan bir değişiklik (örneğin bellek aramasının sırası ya da artık fonksiyonlara verilen adlar) anlamı bozmasa bile farkı gösterir. Ders 20.6'daki üçüncü projeksiyonun "dıştaki `mix` C'de olabilir" iddiası tam bu eşitliğe dayanıyor; o eşitliği sınamak, iddiayı sınamak demek.

**3** – Ders 20.6'daki adım sayılarını altın değer olarak sakla (örneğin "`derleyici` `ebob`'u en fazla 5000 adımda derler") ve her değişiklikte karşılaştır. Eşik çok sıkıysa (ör. tam 4680), verimi değiştiren her meşru değişiklik (daha iyi bir sadeleştirme) testi kırar; çok gevşekse küçük gerilemeler görünmez. Pratik çözüm, sonucun bir öncekine göre belirli bir oranda (örneğin %10) kötüleşmesini hata saymak ve iyileşmeleri bildirip yeni altın değer yapmak.

**4** – Hayır: teorem yalnızca anlamı söylüyor; derleyicinin optimizasyon yapıp yapmadığı ispatın konusu değil. Kopyalama kuralını kapatan bir mutant anlamı korur ve ispat geçerli kalırdı. CompCert'in ürettiği kodun hızı ayrı olarak ölçülüyor (GCC'nin `-O1`'ine yakın). Doğrulama "yanlış değil" der; "iyi" demez. İkincisini söyleyen yine ölçüm.

</details>

---

## Kaynaklar

- Xuejun Yang, Yang Chen, Eric Eide ve John Regehr, "Finding and Understanding Bugs in C Compilers", *PLDI* 2011 (Csmith).
- Vu Le, Mehrdad Afshari ve Zhendong Su, "Compiler Validation via Equivalence Modulo Inputs", *PLDI* 2014.
- Xavier Leroy, "Formal Verification of a Realistic Compiler", *Communications of the ACM* 52(7), 2009 (CompCert).
- Ramana Kumar, Magnus O. Myreen, Michael Norrish ve Scott Owens, "CakeML: A Verified Implementation of ML", *POPL* 2014.
- Richard A. DeMillo, Richard J. Lipton ve Frederick G. Sayward, "Hints on Test Data Selection: Help for the Practicing Programmer", *IEEE Computer* 11(4), 1978 (mutasyon sınaması).
- Junjie Chen ve diğerleri, "A Survey of Compiler Testing", *ACM Computing Surveys* 53(1), 2020.

**Sıradaki ders:** Katmanlar arası hata ayıklama. Bir hata DSL programında mı, üretilen derleyicide mi, onu üreten tanımda mı? Köken bilgisini katmanlar boyunca taşımak.

---

## Ek: sina.py ve mutasyon.py

<details>
<summary>sina.py</summary>

```python
# sina.py: kd'nin ozellestiricilerini rastgele S0 programlariyla mix denklemine karsi sinar (Ders 20.20).
#   python3 sina.py KD N [tohum]
# Her deneme: rastgele bir program p (f0..f3, her biri (n x y)), rastgele bir bolumleme ve rastgele girdiler.
# Denklem: [[mix(p, s)]](d) == [[p]](s, d). Hem cevrimici hem cevrimdisi ozellestirici sinanir.
import random, subprocess, sys, os, tempfile
LISTE = '-liste' in sys.argv
if LISTE: sys.argv.remove('-liste')

def ifade(r, d, fonk, cagri=True):
    """rastgele ifade; n ile her cagri sonlanir: f_j cagrilari (- n 1) alir ve (< n 1) ile korunur"""
    if d == 0 or r.random() < 0.25:
        return r.choice(['x', 'y', 'n', str(r.randint(-3, 9))])
    k = r.random()
    e = lambda: ifade(r, d - 1, fonk, cagri)
    if k < 0.35 or (not cagri and k >= 0.65):
        return f"({r.choice(['+', '-', '*'])} {e()} {e()})"
    if k < 0.55:
        return f"(if (< {e()} {e()}) {e()} {e()})"
    if k < 0.65:
        return f"(% {e()} 7)"
    if LISTE and k < 0.75:                               # -liste: car/cdr/cons da uret (tipleri tutarli)
        return f"({r.choice(['car', 'cdr'])} (cons {e()} {e()}))"
    j = r.randrange(fonk)
    return f"(f{j} (- n 1) {ifade(r, d-1, fonk)} {ifade(r, d-1, fonk)})"

def program(r):
    nf = r.randint(1, 4)
    satirlar = []
    for i in range(nf):
        govde = f"(if (< n 1) {ifade(r, 2, nf, False)} {ifade(r, 3, nf)})"   # taban durumda cagri yok
        satirlar.append(f"(define (f{i} n x y) {govde})")
    return "\n".join(satirlar) + "\n"

def calistir(args):
    try:
        p = subprocess.run(args, capture_output=True, text=True, timeout=20)
    except subprocess.TimeoutExpired:
        return -1, '', 'zaman asimi'
    return p.returncode, p.stdout.strip(), p.stderr.strip()

def main():
    kd, N = sys.argv[1], int(sys.argv[2])
    r = random.Random(int(sys.argv[3]) if len(sys.argv) > 3 else 1)
    sayac = {'deneme': 0, 'cevrimici': 0, 'cevrimdisi': 0, 'sonlanmadi': 0, 'HATA': 0}
    d = tempfile.mkdtemp(dir='.')
    for t in range(N):
        prog = program(r)
        pyol = os.path.join(d, 'p.s0'); open(pyol, 'w').write(prog)
        girdi = [str(r.randint(0, 4)), str(r.randint(-5, 9)), str(r.randint(-5, 9))]
        bolum = [r.random() < 0.5 for _ in range(3)]       # True: statik
        if all(bolum): bolum[r.randrange(3)] = False
        kod, beklenen, _ = calistir([kd, 'calistir', pyol, 'f0'] + girdi)
        if kod != 0: continue                               # (ozgun program bile calismadi: atla)
        sayac['deneme'] += 1
        sargs = [g if b else '?' for g, b in zip(girdi, bolum)]
        dargs = [g for g, b in zip(girdi, bolum) if not b]
        for kip, ek in (('cevrimici', []), ('cevrimdisi', ['-genel'])):
            k, artik, hata = calistir([kd, 'cevrimici' if kip == 'cevrimici' else 'ozel', pyol, 'f0'] + sargs + ek)
            if k != 0:
                sayac['sonlanmadi'] += 1; continue
            ayol = os.path.join(d, 'a.s0'); open(ayol, 'w').write(artik)
            giris = artik.split()[1].lstrip('(')
            k, sonuc, hata = calistir([kd, 'calistir', ayol, giris] + dargs)
            if k == 0 and sonuc == beklenen:
                sayac[kip] += 1
            else:
                sayac['HATA'] += 1
                if sayac['HATA'] <= 1:
                    print(f"HATA ({kip}), deneme {t}: girdi {girdi}, bolum {''.join('S' if b else 'D' for b in bolum)}")
                    print(prog.strip()); print("beklenen", beklenen, "bulunan", sonuc or hata)
    print(" ".join(f"{a}={b}" for a, b in sayac.items()))

main()
```

</details>

<details>
<summary>mutasyon.py</summary>

```python
# mutasyon.py: kd.c'ye bilerek tek bir hata ekleyip sina.py'nin onu yakalayip yakalamadigini olcer (Ders 20.20)
import subprocess, re, sys
EK = sys.argv[1:]
M = [
 ("car/cdr sadelestirmesi ters", "return op == S_CAR ? CADR(args->a) : CADDR(args->a);", "return op == S_CAR ? CADDR(args->a) : CADR(args->a);"),
 ("bellek statik degerlere bakmiyor", "if (mbellek[i].f == CADR(e) && esit(mbellek[i].sdeger, s))", "if (mbellek[i].f == CADR(e))"),
 ("sabite inen sinamada kollar ters", "if (sabit_kod(k)) return indirge(k != F ? CADDR(e) : CADDDR(e), sa, sd, da, dk);", "if (sabit_kod(k)) return indirge(k != F ? CADDDR(e) : CADDR(e), sa, sd, da, dk);"),
 ("BTA: if'in sinamasi uyuma katilmiyor", "        return k | a | b;\n    }\n    int d[64]", "        return a | b;\n    }\n    int d[64]"),
 ("cevrimici: statik if'te kollar ters", "if (k.statik) return cevrimici(k.v != F ? CADDR(e) : CADDDR(e), adlar, deger, dk);", "if (k.statik) return cevrimici(k.v != F ? CADDDR(e) : CADDR(e), adlar, deger, dk);"),
 ("kaldirma: negatif sayilar tirnaksiz degil", "static D *kaldir(D *v) { return (v->tur == SAYI || v == T || v == F) ? v : L2(S_QUOTE, v); }", "static D *kaldir(D *v) { return (v->tur == SAYI && v->n >= 0) || v == T || v == F ? v : (v->tur == SAYI ? sayi(-v->n) : L2(S_QUOTE, v)); }"),
 ("kopyalama kurali kapali (yalnizca verim)", "if (k->tur != CONS) return 1;\n    if (k->a == S_QUOTE) return 1;", "return 1;\n    if (k->a == S_QUOTE) return 1;"),
]
kaynak = open('kd.c').read()
print("| hata | yakalanan / 300 | ilk yakalanan deneme |")
print("| --- | --- | --- |")
for ad, eski, yeni in M:
    assert eski in kaynak, ad
    open('kd_m.c', 'w').write(kaynak.replace(eski, yeni))
    subprocess.run(['cc', '-std=c11', '-O2', '-w', '-o', 'kd_m', 'kd_m.c'], check=True)
    o = subprocess.run(['python3', 'sina.py', './kd_m', '300'] + EK, capture_output=True, text=True).stdout
    hata = int(re.search(r'HATA=(\d+)', o).group(1))
    ilk = re.search(r'deneme (\d+):', o)
    print(f"| {ad} | {hata} | {ilk.group(1) if ilk else '-'} |")
```

</details>
