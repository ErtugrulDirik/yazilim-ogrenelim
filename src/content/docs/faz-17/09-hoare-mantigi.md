---
title: "17.9 Hoare mantığı"
description: "Programın ne yaptığını değil ne sağladığını söyleyen aksiyomatik semantik: {P} S {Q} üçlüleri, kısmi ve tam doğruluk; atama aksiyomu ve neden geriye doğru çalıştığı; sıra, koşul, sonuç ve while kuralları; döngü değişmezi ve Faz 1'deki iz tablolarıyla bağlantısı; toplam ve bölme programlarının ispat taslakları; kuralların sağlamlığı; sözleşmeleri çalışma zamanında denetlemek ve küçük bir girdi uzayını taramak; yanlış ve zayıf değişmezler."
---

Ders 17.6–17.8 bir programın anlamını tam olarak verdi: her girdi için çıktıyı. Ama çoğu zaman bu kadarını bilmek istemiyoruz. "Bu fonksiyon diziyi sıralıyor mu?" sorusunun cevabı için her girdinin tam çıktısını bilmeye gerek yok; çıktının sıralı ve girdinin bir permütasyonu olduğunu bilmek yetiyor. **Aksiyomatik semantik** programı, çalıştırdığında hangi **özelliklerin** doğru olacağıyla tanımlıyor. Tony Hoare 1969'da bunu yaptı; Robert Floyd'un 1967'deki akış diyagramı ispatlarına dayanıyordu ve Faz 1'deki akış diyagramlarıyla bağlantı buradan geliyor.

Bu ders kuralları ve elle ispatı, Ders 17.10 aynı ispatı otomatikleştiren aracı anlatıyor.

---

## 1. Hoare üçlüleri

$$
\{P\}\ S\ \{Q\}
$$

*P* **ön koşul** (precondition), *Q* **son koşul** (postcondition), ikisi de program değişkenleri üzerine mantık formülleri. Anlamı: "*P*'nin doğru olduğu bir durumda *S* çalıştırılır ve **sonlanırsa**, son durumda *Q* doğrudur." Bu **kısmi doğruluk**: sonlanmayan bir program her son koşulu boşu boşuna sağlıyor ($\{\texttt{true}\}\ \texttt{while (true) skip}\ \{\texttt{false}\}$ geçerli). **Tam doğruluk** $[P]\ S\ [Q]$ ayrıca sonlanmayı da istiyor.

Örnekler:

- $\{x = 5\}\ x = x + 1\ \{x = 6\}$ geçerli.
- $\{\texttt{true}\}\ \texttt{if}\ (x < 0)\ \{x = -x;\}\ \{x \ge 0\}$ geçerli.
- $\{x > 0\}\ x = x - 1\ \{x > 0\}$ **geçersiz**: `x = 1` karşı örnek.

Kucuk'ta üçlü programın içine yazılıyor: `requires P;` ve `ensures Q;`. Ders 17.1'deki `==>` (ise) işleci yalnızca bu formüller için var.

## 2. Kurallar

**Atama aksiyomu:**

$$
\{Q[x := e]\}\ x = e\ \{Q\}
$$

İlk bakışta ters görünüyor: neden ileri doğru ($\{P\}\ x = e\ \{P \wedge x = e\}$) değil? Çünkü *e*, *x*'i içerebilir. $\{x = 5\}\ x = x + 1\ \{x = 6\}$ için *Q* = ($x = 6$), $Q[x := x + 1]$ = ($x + 1 = 6$) = ($x = 5$). Geriye doğru okunuşu sezgisel: "atamadan sonra *Q* doğru olsun istiyorsan, önceden *Q*'nun *x* yerine *e* yazılmış hali doğru olmalı". İleri doğru yazmak mümkün ama atamadan önceki *x*'i anmak için yeni bir değişken (bir var-niceleyici) gerekiyor: $\{P\}\ x = e\ \{\exists x_0.\ P[x := x_0] \wedge x = e[x := x_0]\}$.

**Sıra, koşul, sonuç:**

$$
\frac{\{P\}\ S_1\ \{R\} \quad \{R\}\ S_2\ \{Q\}}{\{P\}\ S_1; S_2\ \{Q\}}
\qquad
\frac{\{P \wedge b\}\ S_1\ \{Q\} \quad \{P \wedge \neg b\}\ S_2\ \{Q\}}{\{P\}\ \texttt{if}\ (b)\ S_1\ \texttt{else}\ S_2\ \{Q\}}
\qquad
\frac{P \Rightarrow P' \quad \{P'\}\ S\ \{Q'\} \quad Q' \Rightarrow Q}{\{P\}\ S\ \{Q\}}
$$

Sıra kuralı bir **ara koşul** *R* istiyor: ilk komutun sağladığı, ikincisinin gerektirdiği. Sonuç kuralı (consequence) ön koşulu güçlendirmeye, son koşulu zayıflatmaya izin veriyor; mantık ile programın buluştuğu tek yer burası: $P \Rightarrow P'$ saf bir matematik önermesi, ispatı programla ilgisiz.

**While:**

$$
\frac{\{I \wedge b\}\ S\ \{I\}}{\{I\}\ \texttt{while}\ (b)\ S\ \{I \wedge \neg b\}}
$$

*I*, **döngü değişmezi** (loop invariant): döngü başında doğru olan ve gövdenin her turunun koruduğu bir formül. Kural tümevarımın ta kendisi: başta doğru (taban), her tur koruyor (adım), o halde döngü bittiğinde de doğru; üstelik döngü bittiği için koşul yanlış.

Kuralda bir yaratıcılık boşluğu var: *I* kuralın sonucunda görünmüyor, ispatı yapan kişinin bulması gerekiyor. Diğer bütün kurallar mekanik (Ders 17.10'da bir program tarafından uygulanacaklar), değişmezi bulmak değil. Kucuk'ta değişmez `invariant` satırlarıyla döngüye yazılıyor.

## 3. Değişmez: iz tablosunun genellemesi

Faz 1'den beri her algoritmayı bir iz tablosuyla takip ettik. Toplam programının `n = 5` için izi:

```c
# 0 + 1 + ... + (n-1)
int n, i, s;
requires n >= 0;
i = 0;
s = 0;
while (i < n)
    invariant 0 <= i && i <= n;
    invariant 2 * s == i * (i - 1);
{
    s = s + i;
    i = i + 1;
}
ensures 2 * s == n * (n - 1);
```

| tur | `i` | `s` | `2 * s` | `i * (i - 1)` |
| --- | --- | --- | --- | --- |
| başlangıç | 0 | 0 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 |
| 2 | 2 | 1 | 2 | 2 |
| 3 | 3 | 3 | 6 | 6 |
| 4 | 4 | 6 | 12 | 12 |
| 5 | 5 | 10 | 20 | 20 |

Son iki sütun her satırda eşit. Değişmez, bir iz tablosunun **her satırında** doğru olan ilişki; bir tablo yalnızca bir girdiyi gösterirken, değişmez bütün girdiler için konuşuyor. Değişmezi bulmanın en pratik yolu hâlâ bu: birkaç girdi için tabloyu yaz, sütunlar arasında hep doğru olan ilişkiyi ara.

İspat taslağı (proof outline), her komutun önüne ve arkasına geçerli koşulları yazarak:

```text
{ n >= 0 }
i = 0;
{ n >= 0 && i == 0 }
s = 0;
{ n >= 0 && i == 0 && s == 0 }                                 ⇒ I  (sonuç kuralı)
{ I : 0 <= i && i <= n && 2*s == i*(i-1) }
while (i < n) {
    { I && i < n }                                              ⇒ (*)
    { 0 <= i+1 && i+1 <= n && 2*(s+i) == (i+1)*i }
    s = s + i;
    { 0 <= i+1 && i+1 <= n && 2*s == (i+1)*i }
    i = i + 1;
    { 0 <= i && i <= n && 2*s == i*(i-1) }                      = I
}
{ I && !(i < n) }                                               ⇒ (**)
{ 2*s == n*(n-1) }
```

Atamaların önündeki koşullar atama aksiyomundan **geriye doğru** hesaplandı (sondaki *I*'dan başlayıp her atamada değişkenin yerine sağ tarafı yazarak). Geriye üç matematik önermesi kalıyor:

- Giriş: $n \ge 0 \wedge i = 0 \wedge s = 0 \Rightarrow 0 \le 0 \le n \wedge 0 = 0$. Doğru.
- (*), korunma: $0 \le i \le n \wedge 2s = i(i-1) \wedge i < n \Rightarrow 0 \le i+1 \le n \wedge 2(s + i) = (i+1)i$. $2s + 2i = i^2 - i + 2i = i^2 + i$. Doğru.
- (**), çıkış: $i \le n \wedge \neg(i < n)$ ise $i = n$, o halde $2s = n(n-1)$. Doğru.

Çıkış önermesinde $0 \le i \le n$'nin neden değişmezde olduğu görünüyor: yalnızca $2s = i(i-1)$ ile `i == n` çıkarılamaz. Değişmez son koşulu ispatlamaya yetecek kadar **güçlü**, gövde tarafından korunacak kadar **doğru** olmalı.

Bölme programı için aynı iş, değişmez $x = q \cdot y + r \wedge r \ge 0$:

```c
int x, y, q, r;
requires x >= 0 && y > 0;
q = 0;
r = x;
while (r >= y)
    invariant x == q * y + r && r >= 0;
{
    r = r - y;
    q = q + 1;
}
ensures x == q * y + r && 0 <= r && r < y;
```

Korunma: $r \ge y$ iken $x = (q+1)y + (r - y)$ ve $r - y \ge 0$. Çıkış: $\neg(r \ge y)$ yani $r < y$; son koşulun üç parçası değişmez ve çıkış koşulundan geliyor. Bu iki satırlık ispat, Faz 4'te yazdığımız her bölme fonksiyonunun doğruluğunun özü.

## 4. Kurallar doğru mu?

Bir mantığın kurallarının **sağlam** (sound) olması, kurallarla türetilebilen her üçlünün Ders 17.6–17.8'deki semantiğe göre gerçekten geçerli olması demek. Geçerliliği semantikle tanımlıyoruz:

$$
\models \{P\}\ S\ \{Q\} \iff \forall \sigma, \sigma'.\ \sigma \models P \wedge \langle S, \sigma \rangle \Downarrow \sigma' \Rightarrow \sigma' \models Q
$$

**Teorem (sağlamlık).** $\vdash \{P\}\ S\ \{Q\}$ ise $\models \{P\}\ S\ \{Q\}$.

İspat, Hoare türetmesi üzerine tümevarım; her kural için semantikte bir önsav. Atama için: $\sigma \models Q[x := e]$ ancak ve ancak $\sigma[x \mapsto \mathcal{A}[\![e]\!]\sigma] \models Q$ (yerine koyma önsavı: bir formülde *x*'in yerine *e* yazmak, durumda *x*'i *e*'nin değeriyle güncellemekle aynı). While için: büyük adım türetmesinin yüksekliği üzerine ikinci bir tümevarım; B-Iken-D'nin öncüllerinden biri yine aynı `while` olduğu için.

Tersine **tamlık** (completeness): geçerli her üçlü türetilebilir mi? Cook (1978): sonuç kuralındaki matematik önermeleri bir "kâhin" tarafından verilirse ve mantık değişmezleri ifade edecek kadar güçlüyse, evet (göreli tamlık). Kâhinsiz cevap hayır: tam sayılar üzerine aritmetik, Gödel'in eksiklik teoremine göre kendi başına tam değil.

## 5. Sözleşmeyi çalıştırarak denetlemek

Bir ispat yazmadan önce sözleşmenin en azından doğru **görünüp** görünmediğini sınamak ucuz. `kucuk -denetle`, Ders 17.7'deki büyük adım yorumlayıcısına üç denetim ekliyor: başta `requires`, her döngü turunun başında `invariant`, sonda `ensures`:

```c
/* ---- sozlesme denetimi ---- */
static int denetim;
static int kosul_dogru(const Ifade *e, const Durum *s, const char *ne, int satir) {
    Deger v;
    if (!ifade_hesapla(e, s, &v)) { hata_satiri = satir; return 0; }
    if (v.tip != T_BOOL || !v.n) { neden = ne; hata_satiri = satir; return 0; }
    return 1;
}
```

```text
$ ./kucuk -buyuk -denetle -g n=5 ornek/toplam.k
son durum {n=5, i=5, s=10}
$ ./kucuk -buyuk -denetle -g n=-2 ornek/toplam.k
on kosul saglanmiyor
```

C'deki `assert` makrosunun ve C++26'nın sözleşmelerinin (`pre`, `post`, `contract_assert`) yaptığı iş bu. Tek bir girdi yetersiz; `-tara=A..B` girdi değişkenlerini (Faz 16.5'teki canlılık analiziyle bulunan, girişte canlı değişkenler) aralıktaki bütün değerlerle deniyor:

```c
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

```text
$ ./kucuk -tara=-5..30 ornek/toplam.k
girdiler: n  (her biri -5..30)
36 girdi: 5 on kosulu saglamiyor, 31 gecti, 0 ihlal, 0 sinirda bitmedi
$ ./kucuk -tara=-3..12 ornek/bolme.k
girdiler: x y  (her biri -3..12)
256 girdi: 100 on kosulu saglamiyor, 156 gecti, 0 ihlal, 0 sinirda bitmedi
```

Döngü koşulunda küçük bir hata (`r >= y` yerine `r > y`) yapılmış bir bölme:

```text
$ ./kucuk -tara=-3..12 ornek/bolme_hatali.k
girdiler: x y  (her biri -3..12)
  ihlal: girdi {x=1, y=1} -> son kosul bozuldu, o anki durum {x=1, y=1, q=0, r=1}
  ihlal: girdi {x=2, y=1} -> son kosul bozuldu, o anki durum {x=2, y=1, q=1, r=1}
  ihlal: girdi {x=3, y=1} -> son kosul bozuldu, o anki durum {x=3, y=1, q=2, r=1}
256 girdi: 100 on kosulu saglamiyor, 121 gecti, 35 ihlal, 0 sinirda bitmedi
```

`r == y` olduğunda döngü bir tur erken bitiyor: değişmez doğru kalıyor ama son koşuldaki `r < y` sağlanmıyor. Hatalı bir değişmez de anında yakalanıyor:

```c
# toplam.k, ama degismez yanlis yazilmis: 2 * s == i * i
int n, i, s;
requires n >= 0;
i = 0;
s = 0;
while (i < n)
    invariant 0 <= i && i <= n;
    invariant 2 * s == i * i;
{
    s = s + i;
    i = i + 1;
}
ensures 2 * s == n * (n - 1);
```

```text
$ ./kucuk -tara=0..10 ornek/yanlis.k
girdiler: n  (her biri 0..10)
  ihlal: girdi {n=1} -> dongu degismezi bozuldu (satir 6), o anki durum {n=1, i=1, s=0}
  ihlal: girdi {n=2} -> dongu degismezi bozuldu (satir 6), o anki durum {n=2, i=1, s=0}
  ihlal: girdi {n=3} -> dongu degismezi bozuldu (satir 6), o anki durum {n=3, i=1, s=0}
11 girdi: 0 on kosulu saglamiyor, 1 gecti, 10 ihlal, 0 sinirda bitmedi
```

Ama taramanın bulamadığı bir hata türü var. Değişmezi çok **zayıf** yazılmış bir program:

```c
# dogru program, ama degismez cok zayif: yalniz 0 <= i <= n
int n, i, s;
requires n >= 0;
i = 0;
s = 0;
while (i < n)
    invariant 0 <= i && i <= n;
{
    s = s + i;
    i = i + 1;
}
ensures 2 * s == n * (n - 1);
```

```text
$ ./kucuk -tara=0..30 ornek/zayif.k
girdiler: n  (her biri 0..30)
31 girdi: 0 on kosulu saglamiyor, 31 gecti, 0 ihlal, 0 sinirda bitmedi
```

Bütün girdiler geçti: program doğru, değişmez her turda doğru, son koşul sağlanıyor. Ama Bölüm 2'deki kurallarla bu sözleşme **ispatlanamaz**: çıkışta elimizde yalnızca $0 \le i \le n \wedge i \ge n$ var, $s$ hakkında hiçbir şey yok. Tarama "programın davranışını" sınıyor; ispat "değişmezin yeterli olduğunu". Ders 17.10'daki araç bu farkı Z3'ten gelen bir karşı örnekle gösterecek: değişmezi sağlayan ama son koşulu bozan, programın hiç ulaşmadığı bir durum.

## 6. Tam doğruluk

Sonlanmayı da ispatlamak için her döngüye bir **varyant** (sınır fonksiyonu) gerekiyor: doğal sayı değerli, her turda kesin azalan bir ifade *t*:

$$
\frac{\{I \wedge b \wedge t = t_0\}\ S\ \{I \wedge t < t_0\} \quad I \wedge b \Rightarrow t \ge 0}{[I]\ \texttt{while}\ (b)\ S\ [I \wedge \neg b]}
$$

Toplamda $t = n - i$, bölmede $t = r$ (her tur $y > 0$ kadar azalıyor; $y > 0$ değişmeze eklenmeli). Doğal sayılarda sonsuz azalan dizi olmadığı için döngü bitiyor. Öklid programında (Ders 17.8) $a + b$ azalıyor ama yalnızca ikisi de pozitifken; $a = 0, b > 0$ girdisinde azalmıyor ve program gerçekten sonlanmıyor.

---

## Alıştırmalar

**1** – Atama aksiyomuyla $\{?\}\ y = x * 2;\ x = y + 1;\ \{x > 10\}$'daki en zayıf ön koşulu hesapla.

**2** – `int a, b, t; t = a; a = b; b = t;` takas programı için ön ve son koşul yaz (eski değerleri anmak için ne yapman gerekir?) ve ispat taslağını çıkar.

**3** – Üs alma: `p = 1; k = 0; while (k < n) { p = p * b; k = k + 1; }` için `p == b^k` değişmezini Kucuk'ta yazamazsın (üs işleci yok). Değişmezin hangi parçalarını yazabilirsin? Bu, aracın neyini sınırlıyor?

**4** – `zayif.k`'nin değişmezine ne eklenirse ispat mümkün olur? `-tara` bu iki sürümü ayırt edebilir mi?

<details>
<summary>Cevaplar</summary>

**1** – Sondan başla: `x = y + 1` için $(x > 10)[x := y + 1] = y + 1 > 10$. `y = x * 2` için $(y + 1 > 10)[y := x * 2] = 2x + 1 > 10$, yani $x \ge 5$ (tam sayılarda).

**2** – Eski değerleri adlandırmak için **mantıksal değişkenler** (programda atanmayan değişkenler) kullanılır: `requires a == A && b == B; ... ensures a == B && b == A;` ve `A`, `B` bildirilip hiç atanmaz. Taslak: sondan, `b = t` için $a = B \wedge t = A$; `a = b` için $b = B \wedge t = A$; `t = a` için $b = B \wedge a = A$: ön koşulun ta kendisi.

**3** – `p >= 1`, `0 <= k && k <= n` yazılabilir; `p == b^k` yazılamaz. Bir doğrulama dilinin ifade gücü, ispatlanabilecek özellikleri sınırlıyor (Cook'un "mantık değişmezleri ifade edecek kadar güçlü olmalı" koşulu). Gerçek araçlar (Dafny, Why3, Frama-C) kullanıcının özyinelemeli fonksiyonlar tanımlamasına izin veriyor: `function us(b, k)`.

**4** – `2 * s == i * (i - 1)` (yani `toplam.k`'nin değişmezi). `-tara` ayırt edemez: iki sürümde de bütün girdiler geçer, çünkü program aynı. Fark yalnızca ispatta: biri yeterli, öteki değil.

</details>

---

## Kaynaklar

- C. A. R. Hoare, "An Axiomatic Basis for Computer Programming", *Communications of the ACM* 12(10), 1969.
- Robert W. Floyd, "Assigning Meanings to Programs", *Mathematical Aspects of Computer Science*, AMS, 1967.
- Stephen A. Cook, "Soundness and Completeness of an Axiom System for Program Verification", *SIAM Journal on Computing* 7(1), 1978.
- Hanne Riis Nielson ve Flemming Nielson, *Semantics with Applications: An Appetizer*, Springer, 2007, Bölüm 9 ("Axiomatic Program Verification").
- Krzysztof R. Apt, Frank S. de Boer ve Ernst-Rüdiger Olderog, *Verification of Sequential and Concurrent Programs*, 3. baskı, Springer, 2009, Bölüm 3.
- David Gries, *The Science of Programming*, Springer, 1981 (değişmez bulma üzerine).

**Sıradaki ders:** En zayıf ön koşul. Dijkstra'nın wp hesabı; kuralları geriye doğru mekanik olarak uygulayıp bir programdan doğrulama koşulları üreten araç ve bu koşulları Z3'e ispatlatmak.
