---
title: "19.3 Sonlanma ve konfluens"
description: "Bir kural sisteminin her zaman durduğunu ve sonucun uygulama sırasından bağımsız olduğunu ispatlamak: sonlanmanın genel olarak karar verilemezliği ve indirgeme sıralamaları; sözlüksel yol sıralaması (LPO) ve onunla Peano aritmetiğinin, hatta ilkel özyinelemeli olmayan Ackermann fonksiyonunun sonlanma ispatı; LPO'nun gösteremediği sonlanan bir kural; Newman lemması, birleştirme (Robinson), kritik çiftler ve kritik çift lemması; grup aksiyomlarının üç kuralında birleşmeyen bir kritik çift; Knuth–Bendix tamamlama algoritmasının C'de 270 satırlık bir uygulaması ve grup aksiyomlarından 20 kural üretip 10 kurallık tam sistemle bitmesi; tam sistemle grup kuramının kelime probleminin çözülmesi."
---

Ders 19.2'nin son iki örneği iki ayrı hastalık gösterdi. `topla(X, Y) -> topla(Y, X)` sonsuza kadar döndü: sistem **sonlanmıyordu**. `f(a) -> b` ile `a -> c` aynı terimden iki farklı normal form üretti: sistem **konfluent** değildi. Bir kod üreticisi için ikisi de felaket: biri derleyiciyi kilitler, öteki çıktıyı kuralların hangi sırayla denendiğine bağlar. Bu ders iki soruyu soruyor: bir kural sisteminin sonlandığı nasıl **ispatlanır**? Konfluent olmayan bir sistem nasıl **onarılır**? İkinci sorunun cevabı, bu fazın ilk gerçek "türetme" algoritması: Knuth–Bendix tamamlaması, bir denklem kümesinden onu karar verebilen bir kural sistemi **üretiyor**.

---

## 1. Sonlanma

Bir TRS, sonsuz bir indirgeme zinciri *t₀ → t₁ → t₂ → ...* yoksa **sonlanıyor**. Genel olarak buna karar verilemiyor (Huet ve Lankford, 1978): bir Turing makinesini tek bir kural sistemiyle taklit etmek mümkün, dolayısıyla sonlanma, durma probleminin (Ders 14.9) bir örneği. Karar verilemeyen bir özellik için yapılabilecek en iyi şey, **yeterli** bir koşul bulmak: koşul sağlanıyorsa sistem kesin sonlanıyor; sağlanmıyorsa bilmiyoruz.

Klasik yeterli koşul bir **indirgeme sıralaması**: terimler üzerinde iyi temelli (sonsuz azalan zinciri olmayan, Ders 6.7) bir katı sıralama >, iki özelliği olan:

- **ikameyle kapalı:** *s* > *t* ise her σ için *s*σ > *t*σ;
- **bağlamla kapalı:** *s* > *t* ise her *f* için *f*(..., *s*, ...) > *f*(..., *t*, ...).

Bu iki özellik sayesinde her kural için *l* > *r* göstermek yeterli: o zaman her indirgeme adımında terim kesin küçülür (*s*|ₚ = *l*σ > *r*σ, bağlam bunu korur), iyi temellilik de sonsuz azalan zinciri yasaklar. Sonlanma ispatı, **sonsuz** sayıda terim hakkındaki bir sorudan, **sonlu** sayıda kural çifti hakkındaki bir soruya iniyor.

## 2. Sözlüksel yol sıralaması

İyi bir indirgeme sıralaması nereden gelir? En yaygın kullanılanlardan biri, Kamin ve Lévy'nin (1980) **sözlüksel yol sıralaması** (lexicographic path ordering, LPO). Fonksiyon sembolleri üzerinde bir **öncelik** (precedence) seçiliyor, ör. `fib > carp > topla > s`, ve iki terim şöyle karşılaştırılıyor. *s* = *f*(*s₁*, ..., *sₘ*) ise *s* >ₗₚₒ *t* ancak ve ancak:

1. *t* bir değişken ve *s*'de geçiyor; ya da
2. (a) bir *sᵢ* için *sᵢ* ≥ₗₚₒ *t* (bir argüman zaten *t*'den büyükse, *s* de öyle); ya da
   (b) *t* = *g*(*t₁*, ..., *tₙ*), *f* > *g* ve her *tⱼ* için *s* >ₗₚₒ *tⱼ*; ya da
   (c) *t* = *f*(*t₁*, ..., *tₙ*) (aynı sembol), her *tⱼ* için *s* >ₗₚₒ *tⱼ* ve (*s₁*, ..., *sₘ*) argümanları (*t₁*, ..., *tₙ*)'den sözlüksel olarak büyük.

Fikir: yüksek öncelikli bir sembol, kendisinden düşük öncelikli sembollerle kurulmuş **her** terimden büyük, yeter ki argümanları kontrol altında olsun. Bir fonksiyon tanımı "yüksek öncelikli `carp`'ı düşük öncelikli `topla`'ya açıyor"; argümanların küçüldüğü özyinelemeli çağrılar da (c) ile kapsanıyor. LPO'nun bir indirgeme sıralaması olduğu (ve öncelik iyi temelliyse iyi temelli olduğu) Kruskal'ın ağaç teoremine dayanıyor; ispatı Baader–Nipkow'un 5. bölümünde.

C'de LPO, tanımın satır satır karşılığı:

```c
/* ---- LPO: s >lpo t ---- */
static int lpo(int s, int t);
static int lpo_esit(int s, int t) { return s == t || lpo(s, t); }
static int lpo(int s, int t) {
    if (s == t) return 0;
    if (degisken_mi(T[s].f)) return 0;
    if (degisken_mi(T[t].f)) return icinde(T[t].f, s);
    for (int i = 0; i < T[s].n; i++) if (lpo_esit(T[s].a[i], t)) return 1;          /* (a) */
    int f = T[s].f, g = T[t].f;
    if (oncelik[f] > oncelik[g]) {                                                  /* (b) */
        for (int j = 0; j < T[t].n; j++) if (!lpo(s, T[t].a[j])) return 0;
        return 1;
    }
    if (f == g) {                                                                   /* (c) */
        for (int j = 0; j < T[t].n; j++) if (!lpo(s, T[t].a[j])) return 0;
        for (int i = 0; i < T[s].n; i++) {
            if (T[s].a[i] == T[t].a[i]) continue;
            return lpo(T[s].a[i], T[t].a[i]);
        }
    }
    return 0;
}
```

Sonuç:

```text
$ ./kb sirala peano.kural
  l > r  topla(0, x) -> x
  l > r  topla(s(x), y) -> s(topla(x, y))
  l > r  carp(0, x) -> 0
  l > r  carp(s(x), y) -> topla(y, carp(x, y))
  l > r  fib(0) -> 0
  l > r  fib(s(0)) -> s(0)
  l > r  fib(s(s(x))) -> topla(fib(s(x)), fib(x))
LPO butun kurallari siraliyor: sistem sonlaniyor
```

(`kb` değişkenleri yazdırırken `x, y, z` olarak yeniden adlandırıyor.) Ders 19.2'de Peano sisteminin sonlandığını **gözlemlemiştik**; şimdi ispatladık. Daha çarpıcı bir örnek, Ackermann fonksiyonu:

```text
# Ackermann fonksiyonu: ilkel ozyinelemeli degil, ama LPO sonlandigini gosteriyor
oncelik ack > s.
ack(0, Y) -> s(Y).
ack(s(X), 0) -> ack(X, s(0)).
ack(s(X), s(Y)) -> ack(X, ack(s(X), Y)).
```

```text
$ ./kb sirala ack.kural
  l > r  ack(0, x) -> s(x)
  l > r  ack(s(x), 0) -> ack(x, s(0))
  l > r  ack(s(x), s(y)) -> ack(x, ack(s(x), y))
LPO butun kurallari siraliyor: sistem sonlaniyor
```

Üçüncü kural ilginç: sağ tarafta `ack`'ın içinde yine `ack` var ve ikinci argüman `ack(s(X), Y)` sol taraftaki `s(Y)`'den **çok** büyük olabilir. LPO yine de kabul ediyor, çünkü argümanları sözlüksel karşılaştırıyor: ilk argüman `s(X)`'ten `X`'e küçüldü, ikinci argümanın ne olduğu önemsiz. Ackermann fonksiyonu ilkel özyinelemeli değil; sonlanmasını terimlere sayı atayan basit yöntemlerle (polinom yorumlar) göstermek mümkün değil. LPO'nun gücü buradan geliyor.

LPO da yeterli bir koşul, gerekli değil:

```text
$ ./kb sirala zantema.kural
    ?    f(f(x)) -> f(g(f(x)))
LPO bu oncelikle sonlanmayi gosteremedi
$ ./kb sirala degis.kural
    ?    topla(x, y) -> topla(y, x)
LPO bu oncelikle sonlanmayi gosteremedi
```

İkincisi gerçekten sonlanmıyor. Birincisi sonlanıyor (sağ taraftaki `g` iki `f`'nin yan yana gelmesini engelliyor; bir `f(f(...))` deseni her adımda azalıyor), ama LPO hiçbir öncelikle bunu gösteremiyor: `f > g` ise (c) durumunda `f(x) > g(f(x))` gerekiyor ve bu, `f(x) > f(x)` gerektiriyor. Gerçek sonlanma araçları (AProVE, TTT2) LPO, polinom yorumlar, bağımlılık çiftleri gibi onlarca yöntemi birlikte deniyor.

## 3. Konfluens

Bir TRS **konfluent**: bir terimden iki farklı yola sapan her indirgeme (*t* →* *u₁*, *t* →* *u₂*) yeniden birleştirilebiliyorsa (*u₁* →* *v* ←* *u₂*). Sonlanan ve konfluent bir sistemde her terimin tek bir normal formu var; böyle sistemlere **tam** (convergent, complete) deniyor.

"Her iki yol" sonsuz sayıda durum demek. İki adım küçültme bunu sonlu bir denetime indiriyor.

**Newman lemması** (1942). Sonlanan bir sistem, ancak ve ancak **yerel konfluent**se konfluenttir. Yerel konfluens yalnızca **tek** adımlık sapmaları soruyor: *t* → *u₁* ve *t* → *u₂* ise *u₁* ve *u₂* birleşebiliyor mu?

**Kritik çift lemması** (Knuth–Bendix, 1970; Huet, 1980). Bir sistem ancak ve ancak bütün **kritik çiftleri** birleşebiliyorsa yerel konfluenttir.

Kritik çift, iki kuralın sol taraflarının **örtüştüğü** yerden çıkıyor. İki redeks birbirinden ayrık konumlardaysa sorun yok: birini uygulamak ötekini bozmuyor. Biri ötekinin bir **değişkeninin** içindeyse de sorun yok: dıştaki kural o değişkeni kopyalasa bile, içteki kural her kopyada uygulanabiliyor. Tek tehlikeli durum, bir kuralın sol tarafının **değişken olmayan** bir alt teriminin öteki kuralın sol tarafıyla eşleşebilmesi. Örtüşmenin en genel örneğini bulmak için iki terimi **birleştirmek** gerekiyor: her ikisini aynı terime dönüştüren en genel σ ikamesi (Robinson, 1965). Eşleştirme yalnızca desenin değişkenlerini bağlıyordu; birleştirme **iki taraftaki** değişkenleri birden bağlıyor:

```c
static int birlestir(int s, int t) {                 /* en genel birlestirici, ik[] icine (Robinson) */
    s = uygula(s); t = uygula(t);
    if (s == t) return 1;
    if (degisken_mi(T[s].f)) { if (icinde(T[s].f, t)) return 0; ik[T[s].f] = t + 1; return 1; }
    if (degisken_mi(T[t].f)) return birlestir(t, s);
    if (T[s].f != T[t].f || T[s].n != T[t].n) return 0;
    for (int i = 0; i < T[s].n; i++) if (!birlestir(T[s].a[i], T[t].a[i])) return 0;
    return 1;
}
```

`icinde` denetimi **occurs check**: `X` ile `f(X)` birleşemez, çünkü `X = f(X)` sonlu bir terimle sağlanamaz. Kritik çiftler, *l₁*'in değişken olmayan her alt terimini (değişkenleri ayrıştırılmış) *l₂* ile birleştirmeye çalışıyor; başarılı olunca terimin iki yoldan nereye gittiği bir çift olarak kaydediliyor:

```c
static int yerine(int t, const int *yol, int n, int u) { /* t[u]_yol */
    if (!n) return u;
    int a[3]; memcpy(a, T[t].a, sizeof a);
    a[yol[0]] = yerine(T[t].a[yol[0]], yol + 1, n - 1, u);
    return terim(T[t].f, T[t].n, a);
}

static int yol[64];
static void kritik_gez(int l1, int r1, int l2, int r2, int alt, int d, int ayni) {
    if (degisken_mi(T[alt].f)) return;
    if (!(ayni && d == 0)) {                         /* bir kuralin kendisiyle kokteki cakismasi onemsiz */
        memset(ik, 0, sizeof ik);
        if (birlestir(alt, l2)) {
            int s = uygula(r1), t = uygula(yerine(l1, yol, d, r2));
            ekle(s, t);
        }
    }
    for (int i = 0; i < T[alt].n; i++) { yol[d] = i; kritik_gez(l1, r1, l2, r2, T[alt].a[i], d + 1, ayni); }
}

static void kritik(int r1, int r2) {
    memset(tazele_es, 0, sizeof tazele_es); tazele_sayac = 0; tazele_on = 'U';
    int l1 = tazele_(Rl[r1]), rr1 = tazele_(Rr[r1]);
    memset(tazele_es, 0, sizeof tazele_es); tazele_sayac = 0; tazele_on = 'W';
    int l2 = tazele_(Rl[r2]), rr2 = tazele_(Rr[r2]);
    kritik_gez(l1, rr1, l2, rr2, l1, 0, r1 == r2);
}
```

Ders 19.2'deki konfluent olmayan sistem:

```text
$ ./kb kritik ikili.kural
  b <-.-> f(c)   BIRLESMIYOR: b / f(c)
1 kritik cift, 1 birlesmeyen
$ ./kb kritik peano.kural
0 kritik cift, 0 birlesmeyen
```

`f(a)`'da iki kural örtüşüyor, iki sonuç da normal formda ve farklı: sistem konfluent değil. Peano sisteminde hiç kritik çift yok (sol tarafların hiçbiri bir başkasının içine oturmuyor; böyle sistemlere **ortogonal** deniyor); sonlandığını da gösterdiğimize göre tam.

## 4. Grup aksiyomları

Daha ilginç bir sistem: Ders 6.21'deki grup aksiyomları. Çarpma `m`, ters `i`, birim `e`; `kb` bunları `x * y`, `x'` ve `e` olarak yazdırıyor:

```text
# grup.denk: grup aksiyomlari; m carpma, i ters, e birim
oncelik i > m > e.
m(e, X) = X.
m(i(X), X) = e.
m(m(X, Y), Z) = m(X, m(Y, Z)).
```

Aksiyomları soldan sağa kural olarak okuyalım (`grup3.kural`: aynı öncelik satırı ve `=` yerine `->`):

```text
$ ./kb kritik grup3.kural
  e * (x * y) <-.-> x * y   birlesiyor
  x' * (x * y) <-.-> e * y   BIRLESMIYOR: x' * (x * y) / y
  (x * y) * (z * x3) <-.-> (x * (y * z)) * x3   birlesiyor
3 kritik cift, 1 birlesmeyen
```

İkinci satır: `(x' * x) * y` terimi bir yandan birleşme kuralıyla `x' * (x * y)`'ye, öte yandan ters kuralıyla `e * y`'ye ve oradan `y`'ye gidiyor. İkisi de **doğru** eşitlikler (aksiyomlardan çıkıyorlar), ama üç kural `x' * (x * y)`'yi `y`'ye indiremiyor. Sistem eksik: grup kuramında doğru olan bir eşitliği **göremiyor**.

## 5. Knuth–Bendix tamamlama

Knuth ve Bendix'in (1970) fikri basit: birleşmeyen kritik çift, aksiyomlardan çıkan yeni bir **eşitlik**. Onu LPO ile yönlendirip yeni bir kural olarak ekle. Yeni kural yeni kritik çiftler doğurabilir; onları da işle. Her kritik çift birleşene kadar devam et.

```text
girdi: denklemler E, indirgeme sıralaması >
R = {}
E boş olmadıkça:
    E'den bir s = t al; ikisini de R ile normal forma indir: s', t'
    s' = t' ise at
    s' > t' ise l -> r = s' -> t'; t' > s' ise l -> r = t' -> s'; değilse BAŞARISIZ
    R'deki her kuralı yeni kuralla sadeleştir:
        sol tarafı indirgenebiliyorsa kuralı sil ve denklem olarak E'ye geri koy
        sağ tarafı indirgenebiliyorsa normal forma indir
    yeni kuralın R'deki her kuralla (kendisiyle de) kritik çiftlerini E'ye ekle
```

Sadeleştirme adımı (Huet, 1981) önemli: eski kurallar yeni kurallar tarafından gereksiz hale getirildikçe silinmezse sistem gereksiz yere büyüyor ve kritik çift sayısı patlıyor. Algoritma üç şekilde bitebilir: **başarı** (E boşaldı; R tam bir sistem), **başarısızlık** (yönlendirilemeyen bir denklem, ör. değişmelilik) ya da **hiç bitmemek** (sonsuz sayıda kural gerekiyor). Döngünün C hali:

```c
    } else if (!strcmp(argv[1], "tamamla")) {
        long adim = 0;
        while (ne) {
            int en = 0;                               /* en kucuk denklemi sec */
            for (int i = 1; i < ne; i++) if (boyut(E[i].s) + boyut(E[i].t) < boyut(E[en].s) + boyut(E[en].t)) en = i;
            int s = normal(E[en].s), t = normal(E[en].t);
            E[en] = E[--ne];
            if (s == t) continue;
            int l, r;
            if (lpo(s, t)) { l = s; r = t; } else if (lpo(t, s)) { l = t; r = s; }
            else { printf("yonlendirilemeyen denklem: "); cift_yaz(s, "=", t); printf("\n"); return 1; }
            int yeni = nkural++;
            Rl[yeni] = l; Rr[yeni] = r; Rcanli[yeni] = 1; adim++;
            printf("  kural %2d: ", yeni + 1); cift_yaz(l, "->", r); printf("\n");
            for (int k = 0; k < yeni; k++) {           /* eski kurallari yeni kuralla sadelestir */
                if (!Rcanli[k]) continue;
                Rcanli[k] = 0;
                int ln = normal(Rl[k]);
                if (ln != Rl[k]) { ekle(Rl[k], Rr[k]); printf("           kural %d silindi\n", k + 1); continue; }
                Rr[k] = normal(Rr[k]);
                Rcanli[k] = 1;
            }
            for (int k = 0; k <= yeni; k++) if (Rcanli[k]) { kritik(yeni, k); if (k != yeni) kritik(k, yeni); }
        }
        int n = 0;
        for (int k = 0; k < nkural; k++) n += Rcanli[k];
        printf("tamamlandi: %d kural uretildi, %d kural kaldi\n", (int)adim, n);
        for (int k = 0, j = 0; k < nkural; k++) if (Rcanli[k]) { printf("  %2d. ", ++j); cift_yaz(Rl[k], "->", Rr[k]); printf("\n"); }
```

En küçük denklemi önce seçmek bir sezgi; sonucu değiştirmiyor ama süreyi çok değiştiriyor (büyük denklemler genellikle sonradan bulunan küçük kurallarla zaten sadeleşiyor).

```text
$ ./kb tamamla grup.denk
  kural  1: e * x -> x
  kural  2: x' * x -> e
  kural  3: (x * y) * z -> x * (y * z)
  kural  4: x' * (x * y) -> y
  kural  5: e' * x -> x
  kural  6: (x')' * e -> x
  kural  7: (e')' * x -> x
  kural  8: e' -> e
           kural 5 silindi
           kural 7 silindi
  kural  9: ((x')')' * x -> e
  kural 10: (x')' * y -> x * y
           kural 6 silindi
           kural 9 silindi
  kural 11: x * x' -> e
  kural 12: x * e -> x
  kural 13: (x')' -> x
           kural 10 silindi
  kural 14: x * (x' * y) -> y
  kural 15: x * (y * (x * y)') -> e
  kural 16: x * (y' * x)' -> y
  kural 17: x * (y * x)' -> y'
           kural 15 silindi
           kural 16 silindi
  kural 18: (x' * y)' -> y' * x
  kural 19: (x * y)' * x -> y'
  kural 20: (x * y)' -> y' * x'
           kural 17 silindi
           kural 18 silindi
           kural 19 silindi
tamamlandi: 20 kural uretildi, 10 kural kaldi
   1. e * x -> x
   2. x' * x -> e
   3. (x * y) * z -> x * (y * z)
   4. x' * (x * y) -> y
   5. e' -> e
   6. x * x' -> e
   7. x * e -> x
   8. (x')' -> x
   9. x * (x' * y) -> y
  10. (x * y)' -> y' * x'
```

Bu çıktı bir bilgisayar cebiri tarihinin ünlü sonucu: Knuth ve Bendix'in 1970 makalesindeki on kural, burada 270 satırlık bir C programından aynen çıktı. Aksiyomlar yalnızca **sol** birimi ve **sol** tersi veriyordu; algoritma **sağ** birimin (`x * e -> x`, kural 7) ve sağ tersin (`x * x' -> e`, kural 6) aksiyomlardan çıktığını, `e' = e` olduğunu, ters almanın kendi tersi olduğunu (`(x')' -> x`) ve çarpımın tersinin sırayı çevirdiğini (`(x * y)' -> y' * x'`) kendisi buldu. Ders 6.21'de bunları elle ispatlamıştık; burada her biri bir kritik çiftten **türetildi**.

İzde sadeleştirmenin işi görülüyor: kural 10 `(x')' * y -> x * y`, kural 13 `(x')' -> x` gelince gereksizleşip siliniyor; 18 ve 19, 20'nin özel halleri. 20 kural üretildi, 10'u kaldı. Sonucun tam olduğunu bağımsız olarak denetleyebiliriz:

```text
$ ./kb kritik grup10.kural | tail -1
55 kritik cift, 0 birlesmeyen
$ ./kb sirala grup10.kural | tail -1
LPO butun kurallari siraliyor: sistem sonlaniyor
```

55 kritik çiftin hepsi birleşiyor, sistem sonlanıyor: Newman lemmasıyla tam.

## 6. Kelime problemi

Tam bir sistemin ödülü bir **karar prosedürü**: iki terim grup aksiyomlarından eşit çıkıyorsa ancak ve ancak normal formları aynı. Bir grupta (herhangi bir grupta) iki ifadenin her zaman eşit olup olmadığını, ispat aramadan, yalnızca iki normal form hesaplayıp karşılaştırarak bilebiliyoruz. On kuralı Ders 19.2'nin `yaz` aracına verelim:

```text
$ yaz grup.kural 'm(i(m(a, b)), m(a, m(b, c)))'
m(i(m(a, b)), m(a, m(b, c)))  ->*  c   (4 adim, 36 farkli terim)
$ yaz grup.kural 'i(m(i(a), m(b, i(c))))'
i(m(i(a), m(b, i(c))))  ->*  m(c, m(i(b), a))   (5 adim, 39 farkli terim)
$ yaz grup.kural 'm(m(a, i(b)), m(b, i(a)))'
m(m(a, i(b)), m(b, i(a)))  ->*  e   (3 adim, 31 farkli terim)
$ yaz grup.kural 'm(a, b)'
m(a, b)  ->*  m(a, b)   (0 adim, 24 farkli terim)
$ yaz grup.kural 'm(b, a)'
m(b, a)  ->*  m(b, a)   (0 adim, 24 farkli terim)
```

`(ab)⁻¹(a(bc)) = c` ve `(ab⁻¹)(ba⁻¹) = e` her grupta doğru. `ab` ile `ba`'nın normal formları farklı: aksiyomlar değişmeliliği **gerektirmiyor** (değişmeli olmayan gruplar var; Ders 6.21'deki permütasyon grupları). Normal formların farklı olması, eşitliğin aksiyomlardan **çıkmadığının** ispatı; tam bir sistem hem "evet"i hem "hayır"ı söylüyor.

Bu fazın geri kalanı için ders: bir kural kümesi **tam** ise sıra sorunu yok ve sonuç tek. Kod üreticilerinde kullanılan kural kümeleri (ör. LLVM InstCombine'ın binlerce kuralı) neredeyse hiçbir zaman tam değil; değişmelilik gibi yönlendirilemeyen eşitlikler var ve bazı kurallar yalnızca bazı sıralarda uygulanabiliyor. Ders 19.5–19.6 bu durumda başka bir yol izliyor: eşitlikleri yönlendirmek yerine **hepsini birden** tutmak.

---

## Alıştırmalar

**1** – `kb tamamla`'ya değişmeli bir grup ver: `grup.denk`'e `m(X, Y) = m(Y, X).` ekle. Ne oluyor, neden?

**2** – `oncelik m > i > e` (yani `i` ile `m`'nin yeri değişmiş) ile tamamlamayı dene. Sonuç neden farklı?

**3** – Kritik çift lemmasında yalnızca **değişken olmayan** alt terimlere bakılıyor. `f(X, X) -> a` ve `b -> c` kurallarında `f(b, b)` terimi için iki yol hangileri? Bu bir kritik çift mi? Sistem konfluent mi?

**4** – Faz 12'nin sadeleştiricisinden `topla(X, 0) -> X`, `carp(X, 1) -> X`, `carp(X, 0) -> 0` ve `carp(X, topla(Y, Z)) -> topla(carp(X, Y), carp(X, Z))` kurallarının kritik çiftlerini `kb kritik` ile bul. Birleşmeyen var mı?

<details>
<summary>Cevaplar</summary>

**1** – Algoritma `yonlendirilemeyen denklem` ile duruyor: `m(X, Y) = m(Y, X)` iki yönde de LPO ile sıralanamıyor (iki taraf aynı sembollerden, yalnızca değişken sırası farklı; hiçbir indirgeme sıralaması *s* > *s*σ ve *s*σ > *s*'yi birlikte sağlayamaz). Çözüm **modulo** tamamlama: değişmeliliği ve birleşmeliliği kural olarak değil, eşitlik teorisinin parçası olarak tutmak ve AC-birleştirme kullanmak (Peterson–Stickel, 1981). Değişmeli gruplar için böyle tam bir sistem var.

**2** – Algoritma bu kez başarısız oluyor:

```text
$ ./kb tamamla g2.denk | tail -1
yonlendirilemeyen denklem: (x' * y)' = y' * x
```

İlk 17 kural aynı çıkıyor, ama `(x' * y)' = y' * x` denklemi iki yönde de sıralanamıyor. `m > i` olunca sağ taraf (`m` ile başlayan) sol taraftan büyük olmak için `m(y', x) > m(x', y)` gerektiriyor; argümanlar sözlüksel karşılaştırılınca `y'` ile `x'` kıyaslanamıyor. Ters yön için `i(...)`'nin `m(...)`'den büyük olması gerekiyor, ama `i` artık daha düşük öncelikli. Tamamlamanın sonucu, hatta başarılı olup olmadığı, sıralamaya bağlı: sıralama algoritmanın girdisinin bir parçası. Pratikte birkaç öncelik deneniyor.

**3** – `f(b, b) → a` (kökte) ve `f(b, b) → f(c, b)` (içte). İkinci yol `f(c, b)`'ye gidiyor ve `f(X, X)` artık eşleşmiyor (argümanlar farklı); oradan `f(c, c)`'ye, sonra `a`'ya gidiyor. Birleşiyor. Bu bir kritik çift değil: `b`, `f(X, X)`'in değişken konumunda. Doğrusal olmayan kurallarda bu tür sapmaların birleşmesi değişkenin **bütün** kopyalarını indirmeyi gerektiriyor; sonlanan sistemlerde bu her zaman mümkün. Sistem tam.

**4** – Tek bir kritik çift var:

```text
$ ./kb kritik f12.kural
  topla(carp(x, y), carp(x, 0)) <-.-> carp(x, y)   birlesiyor
1 kritik cift, 0 birlesmeyen
```

Dağılma kuralı ile `topla(X, 0) -> X` örtüşüyor: `carp(x, topla(y, 0))` bir yandan `topla(carp(x, y), carp(x, 0))`'a, öte yandan `carp(x, y)`'ye gidiyor; birincisi `carp(x, 0) -> 0` ve `topla(X, 0) -> X` ile ikincisine iniyor. `carp(X, 1) -> X`'in sol tarafı dağılma kuralıyla örtüşmüyor (`1` ile `topla(Y, Z)` birleşmez). `kb sirala` (`carp > topla > 1 > 0` önceliğiyle) sonlanmayı da gösteriyor: bu küçük sistem tam. Faz 12'nin bütün kuralları (değişmelilik, sıralı yeniden yazma, sabit katlama) bir arada ise tam değil.

</details>

---

## Kaynaklar

- Donald E. Knuth ve Peter B. Bendix, "Simple Word Problems in Universal Algebras", *Computational Problems in Abstract Algebra*, Pergamon, 1970.
- Franz Baader ve Tobias Nipkow, *Term Rewriting and All That*, Cambridge University Press, 1998, Bölüm 5 (sonlanma), 6 (konfluens), 7 (tamamlama).
- Gérard Huet, "Confluent Reductions: Abstract Properties and Applications to Term Rewriting Systems", *Journal of the ACM* 27(4), 1980.
- Gérard Huet, "A Complete Proof of Correctness of the Knuth–Bendix Completion Algorithm", *Journal of Computer and System Sciences* 23(1), 1981.
- Sam Kamin ve Jean-Jacques Lévy, "Two Generalizations of the Recursive Path Ordering", yayımlanmamış not, University of Illinois, 1980.
- J. Alan Robinson, "A Machine-Oriented Logic Based on the Resolution Principle", *Journal of the ACM* 12(1), 1965.
- M. H. A. Newman, "On Theories with a Combinatorial Definition of 'Equivalence'", *Annals of Mathematics* 43(2), 1942.

**Sıradaki ders:** Yeniden yazma ile kod üretimi. Kural tabanlı optimizasyon ve ağaç örtme ile komut seçimi; Faz 5 bit hilelerinin kural olarak yazılması ve üretilen AArch64 kodunun çalıştırılarak sınanması.

---

## Ek: kb'nin tam kaynağı

<details>
<summary>kb.c</summary>

```c
/* kb.c: sonlanma (LPO), kritik ciftler ve Knuth-Bendix tamamlama (Ders 19.3).
   kullanim: kb sirala|kritik|tamamla dosya
   dosya: "oncelik f > g > h." satiri, "sol -> sag." kurallari ya da "sol = sag." denklemleri */
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ---- semboller ve hash-consing'li terimler (Ders 19.2'deki gibi) ---- */
#define ES 512
static char *sad[ES];
static int nsembol, oncelik[ES];                 /* buyuk sayi = yuksek oncelik; 0 = belirtilmedi */
static int sembol(const char *s, int n) {
    for (int i = 0; i < nsembol; i++) if ((int)strlen(sad[i]) == n && !strncmp(sad[i], s, n)) return i;
    sad[nsembol] = strndup(s, n);
    return nsembol++;
}
static int degisken_mi(int s) { return isupper((unsigned char)sad[s][0]); }
#define ET (1 << 20)
typedef struct { int f, n, a[3]; } Terim;
static Terim T[ET];
static int nterim, tablo[1 << 21];
static int terim(int f, int n, const int *a) {
    unsigned h = (unsigned)f * 2654435761u;
    for (int i = 0; i < n; i++) h = (h ^ (unsigned)a[i]) * 0x9E3779B1u;
    unsigned m = (1 << 21) - 1, i = h & m;
    for (; tablo[i]; i = (i + 1) & m) {
        int t = tablo[i] - 1;
        if (T[t].f == f && T[t].n == n && !memcmp(T[t].a, a, n * sizeof *a)) return t;
    }
    if (nterim == ET) { fprintf(stderr, "terim tablosu doldu\n"); exit(1); }
    T[nterim].f = f; T[nterim].n = n; memcpy(T[nterim].a, a, n * sizeof *a);
    tablo[i] = nterim + 1;
    return nterim++;
}
static int degisken(int v) { return terim(v, 0, NULL); }
static int boyut(int t) { int s = 1; for (int i = 0; i < T[t].n; i++) s += boyut(T[t].a[i]); return s; }
static int icinde(int v, int t) {                /* v degiskeni t'de geciyor mu */
    if (T[t].n == 0) return T[t].f == v;
    for (int i = 0; i < T[t].n; i++) if (icinde(v, T[t].a[i])) return 1;
    return 0;
}

/* ---- yazdirma: m(x, y) -> x * y, i(x) -> x', degiskenler x, y, z, ... adiyla ---- */
static int ad_esle[ES], ad_sayac;
static void yazdir(int t, int ic) {
    Terim *u = &T[t];
    if (degisken_mi(u->f)) {
        if (!ad_esle[u->f]) ad_esle[u->f] = ++ad_sayac;
        int k = ad_esle[u->f] - 1;
        if (k < 3) printf("%c", "xyz"[k]); else printf("x%d", k);
        return;
    }
    if (!strcmp(sad[u->f], "m") && u->n == 2) {
        if (ic) printf("(");
        yazdir(u->a[0], 1); printf(" * "); yazdir(u->a[1], 1);
        if (ic) printf(")");
        return;
    }
    if (!strcmp(sad[u->f], "i") && u->n == 1) {
        int a = u->a[0];
        if (T[a].n == 0) { yazdir(a, 1); printf("'"); } else { printf("("); yazdir(a, 0); printf(")'"); }
        return;
    }
    printf("%s", sad[u->f]);
    if (!u->n) return;
    printf("(");
    for (int i = 0; i < u->n; i++) { if (i) printf(", "); yazdir(u->a[i], 0); }
    printf(")");
}
static void cift_yaz(int l, const char *ok, int r) {
    memset(ad_esle, 0, sizeof ad_esle); ad_sayac = 0;
    yazdir(l, 0); printf(" %s ", ok); yazdir(r, 0);
}

/* ---- LPO: s >lpo t ---- */
static int lpo(int s, int t);
static int lpo_esit(int s, int t) { return s == t || lpo(s, t); }
static int lpo(int s, int t) {
    if (s == t) return 0;
    if (degisken_mi(T[s].f)) return 0;
    if (degisken_mi(T[t].f)) return icinde(T[t].f, s);
    for (int i = 0; i < T[s].n; i++) if (lpo_esit(T[s].a[i], t)) return 1;          /* (a) */
    int f = T[s].f, g = T[t].f;
    if (oncelik[f] > oncelik[g]) {                                                  /* (b) */
        for (int j = 0; j < T[t].n; j++) if (!lpo(s, T[t].a[j])) return 0;
        return 1;
    }
    if (f == g) {                                                                   /* (c) */
        for (int j = 0; j < T[t].n; j++) if (!lpo(s, T[t].a[j])) return 0;
        for (int i = 0; i < T[s].n; i++) {
            if (T[s].a[i] == T[t].a[i]) continue;
            return lpo(T[s].a[i], T[t].a[i]);
        }
    }
    return 0;
}

/* ---- ikame, eslestirme, birlestirme ---- */
static int ik[ES];                                   /* degisken -> terim + 1 */
static int uygula(int t) {                           /* ikameyi sonuna kadar uygula */
    if (degisken_mi(T[t].f)) return ik[T[t].f] ? uygula(ik[T[t].f] - 1) : t;
    int a[3];
    for (int i = 0; i < T[t].n; i++) a[i] = uygula(T[t].a[i]);
    return terim(T[t].f, T[t].n, a);
}
static int yerlestir(int t) {                        /* eslestirmenin ikamesi: tek gecis */
    if (degisken_mi(T[t].f)) return ik[T[t].f] ? ik[T[t].f] - 1 : t;
    int a[3];
    for (int i = 0; i < T[t].n; i++) a[i] = yerlestir(T[t].a[i]);
    return terim(T[t].f, T[t].n, a);
}
static int eslestir(int d, int t) {
    if (degisken_mi(T[d].f)) {
        if (ik[T[d].f]) return ik[T[d].f] - 1 == t;
        ik[T[d].f] = t + 1; return 1;
    }
    if (T[d].f != T[t].f || T[d].n != T[t].n) return 0;
    for (int i = 0; i < T[t].n; i++) if (!eslestir(T[d].a[i], T[t].a[i])) return 0;
    return 1;
}
static int birlestir(int s, int t) {                 /* en genel birlestirici, ik[] icine (Robinson) */
    s = uygula(s); t = uygula(t);
    if (s == t) return 1;
    if (degisken_mi(T[s].f)) { if (icinde(T[s].f, t)) return 0; ik[T[s].f] = t + 1; return 1; }
    if (degisken_mi(T[t].f)) return birlestir(t, s);
    if (T[s].f != T[t].f || T[s].n != T[t].n) return 0;
    for (int i = 0; i < T[s].n; i++) if (!birlestir(T[s].a[i], T[t].a[i])) return 0;
    return 1;
}

/* ---- kurallar ve normal form ---- */
#define EK 4096
static int Rl[EK], Rr[EK], Rcanli[EK], nkural;
static int normal(int t) {
    int a[3];
    for (int i = 0; i < T[t].n; i++) a[i] = normal(T[t].a[i]);
    if (T[t].n) t = terim(T[t].f, T[t].n, a);
    for (int r = 0; r < nkural; r++) {
        if (!Rcanli[r]) continue;
        memset(ik, 0, sizeof ik);
        if (eslestir(Rl[r], t)) return normal(yerlestir(Rr[r]));
    }
    return t;
}

/* degiskenleri yeniden adlandir: her kuralin kendi degiskenleri olsun */
static int tazele_sayac; static char tazele_on;  /* her kural kendi on ekiyle: U1, U2, ... ve W1, W2, ... */
static int tazele_es[ES];
static int tazele_(int t) {
    if (degisken_mi(T[t].f)) {
        if (!tazele_es[T[t].f]) { char b[16]; int n = snprintf(b, sizeof b, "%c%d", tazele_on, ++tazele_sayac); tazele_es[T[t].f] = degisken(sembol(b, n)) + 1; }
        return tazele_es[T[t].f] - 1;
    }
    int a[3];
    for (int i = 0; i < T[t].n; i++) a[i] = tazele_(T[t].a[i]);
    return terim(T[t].f, T[t].n, a);
}

/* ---- kritik ciftler: l1'in degisken olmayan her alt teriminde l2 ile birlesme ---- */
typedef struct { int s, t; } Cift;
static Cift *E; static int ne, kap;
static void ekle(int s, int t) {
    if (ne == kap) { kap = kap ? 2 * kap : 256; E = realloc(E, kap * sizeof *E); }
    E[ne].s = s; E[ne].t = t; ne++;
}
static int yerine(int t, const int *yol, int n, int u) { /* t[u]_yol */
    if (!n) return u;
    int a[3]; memcpy(a, T[t].a, sizeof a);
    a[yol[0]] = yerine(T[t].a[yol[0]], yol + 1, n - 1, u);
    return terim(T[t].f, T[t].n, a);
}
static int yol[64];
static void kritik_gez(int l1, int r1, int l2, int r2, int alt, int d, int ayni) {
    if (degisken_mi(T[alt].f)) return;
    if (!(ayni && d == 0)) {                         /* bir kuralin kendisiyle kokteki cakismasi onemsiz */
        memset(ik, 0, sizeof ik);
        if (birlestir(alt, l2)) {
            int s = uygula(r1), t = uygula(yerine(l1, yol, d, r2));
            ekle(s, t);
        }
    }
    for (int i = 0; i < T[alt].n; i++) { yol[d] = i; kritik_gez(l1, r1, l2, r2, T[alt].a[i], d + 1, ayni); }
}
static void kritik(int r1, int r2) {
    memset(tazele_es, 0, sizeof tazele_es); tazele_sayac = 0; tazele_on = 'U';
    int l1 = tazele_(Rl[r1]), rr1 = tazele_(Rr[r1]);
    memset(tazele_es, 0, sizeof tazele_es); tazele_sayac = 0; tazele_on = 'W';
    int l2 = tazele_(Rl[r2]), rr2 = tazele_(Rr[r2]);
    kritik_gez(l1, rr1, l2, rr2, l1, 0, r1 == r2);
}

/* ---- ayristirici: ad(arg, ...) onek bicimi ---- */
static const char *p;
static void bosluk(void) { for (;;) { while (isspace((unsigned char)*p)) p++; if (*p != '#') return; while (*p && *p != '\n') p++; } }
static int ayristir(void) {
    bosluk();
    const char *b = p;
    while (isalnum((unsigned char)*p) || *p == '_') p++;
    if (p == b) { fprintf(stderr, "terim bekleniyordu: %.20s\n", p); exit(1); }
    int f = sembol(b, (int)(p - b)), a[3], n = 0;
    bosluk();
    if (*p == '(') { p++; do { a[n++] = ayristir(); bosluk(); } while (*p == ',' && p++); if (*p++ != ')') { fprintf(stderr, "')' eksik\n"); exit(1); } }
    return terim(f, n, a);
}

int main(int argc, char **argv) {
    setvbuf(stdout, NULL, _IOLBF, 0);
    if (argc != 3) { fprintf(stderr, "kullanim: kb sirala|kritik|tamamla dosya\n"); return 2; }
    FILE *f = fopen(argv[2], "r");
    if (!f) { perror(argv[2]); return 1; }
    static char metin[1 << 16];
    metin[fread(metin, 1, sizeof metin - 1, f)] = 0; fclose(f);
    for (p = metin; bosluk(), *p;) {
        if (!strncmp(p, "oncelik", 7)) {             /* oncelik f > g > h. */
            p += 7; int k = 100;
            for (;;) { int t = ayristir(); oncelik[T[t].f] = k--; bosluk(); if (*p == '>') p++; else break; }
        } else {
            int l = ayristir(); bosluk();
            if (*p == '=') { p++; ekle(l, ayristir()); }
            else if (p[0] == '-' && p[1] == '>') { p += 2; Rl[nkural] = l; Rr[nkural] = ayristir(); Rcanli[nkural++] = 1; }
            else { fprintf(stderr, "'->' ya da '=' bekleniyordu\n"); return 1; }
        }
        bosluk();
        if (*p++ != '.') { fprintf(stderr, "'.' eksik\n"); return 1; }
    }
    if (!strcmp(argv[1], "sirala")) {
        int hepsi = 1;
        for (int r = 0; r < nkural; r++) {
            int ok = lpo(Rl[r], Rr[r]); hepsi &= ok;
            printf("  %s  ", ok ? "l > r" : "  ?  "); cift_yaz(Rl[r], "->", Rr[r]); printf("\n");
        }
        printf(hepsi ? "LPO butun kurallari siraliyor: sistem sonlaniyor\n" : "LPO bu oncelikle sonlanmayi gosteremedi\n");
    } else if (!strcmp(argv[1], "kritik")) {
        for (int a = 0; a < nkural; a++) for (int b = 0; b < nkural; b++) kritik(a, b);
        int kotu = 0;
        for (int i = 0; i < ne; i++) {
            int s = normal(E[i].s), t = normal(E[i].t);
            printf("  "); cift_yaz(E[i].s, "<-.->", E[i].t);
            if (s == t) printf("   birlesiyor\n");
            else { printf("   BIRLESMIYOR: "); cift_yaz(s, "/", t); printf("\n"); kotu++; }
        }
        printf("%d kritik cift, %d birlesmeyen\n", ne, kotu);
    } else if (!strcmp(argv[1], "tamamla")) {
        long adim = 0;
        while (ne) {
            int en = 0;                               /* en kucuk denklemi sec */
            for (int i = 1; i < ne; i++) if (boyut(E[i].s) + boyut(E[i].t) < boyut(E[en].s) + boyut(E[en].t)) en = i;
            int s = normal(E[en].s), t = normal(E[en].t);
            E[en] = E[--ne];
            if (s == t) continue;
            int l, r;
            if (lpo(s, t)) { l = s; r = t; } else if (lpo(t, s)) { l = t; r = s; }
            else { printf("yonlendirilemeyen denklem: "); cift_yaz(s, "=", t); printf("\n"); return 1; }
            int yeni = nkural++;
            Rl[yeni] = l; Rr[yeni] = r; Rcanli[yeni] = 1; adim++;
            printf("  kural %2d: ", yeni + 1); cift_yaz(l, "->", r); printf("\n");
            for (int k = 0; k < yeni; k++) {           /* eski kurallari yeni kuralla sadelestir */
                if (!Rcanli[k]) continue;
                Rcanli[k] = 0;
                int ln = normal(Rl[k]);
                if (ln != Rl[k]) { ekle(Rl[k], Rr[k]); printf("           kural %d silindi\n", k + 1); continue; }
                Rr[k] = normal(Rr[k]);
                Rcanli[k] = 1;
            }
            for (int k = 0; k <= yeni; k++) if (Rcanli[k]) { kritik(yeni, k); if (k != yeni) kritik(k, yeni); }
        }
        int n = 0;
        for (int k = 0; k < nkural; k++) n += Rcanli[k];
        printf("tamamlandi: %d kural uretildi, %d kural kaldi\n", (int)adim, n);
        for (int k = 0, j = 0; k < nkural; k++) if (Rcanli[k]) { printf("  %2d. ", ++j); cift_yaz(Rl[k], "->", Rr[k]); printf("\n"); }
    }
    return 0;
}
```

</details>

