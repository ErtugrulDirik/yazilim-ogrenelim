---
title: "17.16 Bağımlı tiplere giriş"
description: "Tipin bir değere bağlı olması: bağımlı fonksiyon ve bağımlı çift; Lean 4'te uzunluğu tipte taşınan Vec; boş vektörün başının yazılamaması, uzunlukları toplanan ekleme, eşit uzunluk isteyen fermuar; Fin n ile sınır dışı erişimi tipte dışlamak; derleyicinin yakaladığı uzunluk hataları; tümevarımla ispatlanan bir uzunluk teoremi; sonucun özelliğini tipine koyan alt tipler, sıfır olmayan bölen ispatı; evrenler ve bağımlı tiplerin bedeli."
---

Ders 17.15'te ∀ ve ∃'yi "bağımlı fonksiyon" ve "bağımlı çift" diye karşıladık ama örnekleri önermelerdi. Bu derste tip ile değer arasındaki sınır kalkıyor: bir tip, bir **değere** bağlı olabiliyor. "Uzunluğu *n* olan tam sayı vektörü" bir tip: `Vec Int n`. Bir fonksiyonun dönüş tipi argümanının değerine bağlı olabiliyor: `sifirlar : (n : Nat) → Vec Int n`. Böylece Faz 4'ten beri C'de elle denetlediğimiz bir sınıf hata (dizi sınırı, boş yapıdan okuma, uzunluk uyuşmazlığı) derleme zamanında dışlanabiliyor.

---

## 1. Bağımlı fonksiyon ve bağımlı çift

Sıradan bir fonksiyon tipi $A \to B$: her girdi için aynı tip *B*. **Bağımlı fonksiyon tipi** (Π-tipi):

$$
(x : A) \to B\,x
$$

Sonucun tipi, girdinin **değerine** göre değişiyor. Ders 17.13'teki System F'in `(α : Type) → α → α`'sı bunun özel hali (girdi bir tip). **Bağımlı çift** (Σ-tipi) $(x : A) \times B\,x$: ikinci bileşenin tipi birincinin değerine bağlı. Curry–Howard ile Π "her *x* için", Σ "öyle bir *x* var ki" (Ders 17.15).

C'de buna en yakın şey C99'un değişken uzunluklu dizileri: `void f(int n, int a[n])`. Ama `n` tipte yalnızca belgeleme; derleyici `a`'nın gerçekten `n` elemanlı olduğunu denetlemiyor. Bağımlı tiplerde denetliyor.

## 2. Uzunluğu tipte taşınan vektör

```text
/- Vektor.lean: uzunlugu tipte tasinan vektor ve ispatli fonksiyonlar (Ders 17.16). -/

-- ---- Vec: tip, bir dogal sayiya bagimli
inductive Vec (α : Type) : Nat → Type where
  | nil  : Vec α 0
  | cons : α → Vec α n → Vec α (n + 1)

namespace Vec

-- bos vektorun basi yoktur: n + 1 uzunluk, tipte zorunlu
def bas : Vec α (n + 1) → α
  | cons x _ => x

def kuyruk : Vec α (n + 1) → Vec α n
  | cons _ xs => xs

-- ekleme: uzunluklar toplanir, derleyici bunu denetler
def ekle : Vec α n → Vec α m → Vec α (m + n)
  | nil,       ys => ys
  | cons x xs, ys => cons x (ekle xs ys)

def esle (f : α → β) : Vec α n → Vec β n
  | nil       => nil
  | cons x xs => cons (f x) (esle f xs)

-- fermuar: iki vektor ayni uzunlukta olmali; "uzunluk farkli" durumu yazilamaz bile
def fermuar : Vec α n → Vec β n → Vec (α × β) n
  | nil,       nil       => nil
  | cons x xs, cons y ys => cons (x, y) (fermuar xs ys)

-- Fin n: n'den kucuk dogal sayilar; dizin hatasi tipte imkansiz
def al : Vec α n → Fin n → α
  | cons x _,  ⟨0, _⟩     => x
  | cons _ xs, ⟨i + 1, h⟩ => al xs ⟨i, Nat.lt_of_succ_lt_succ h⟩

def listeye : Vec α n → List α
  | nil       => []
  | cons x xs => x :: listeye xs

theorem listeye_uzunluk (v : Vec α n) : (listeye v).length = n := by
  induction v with
  | nil => rfl
  | cons x xs ih => simp [listeye, ih]

end Vec

open Vec in
def v3 : Vec Nat 3 := cons 1 (cons 2 (cons 3 nil))
open Vec in
def v2 : Vec Nat 2 := cons 10 (cons 20 nil)

#eval (Vec.ekle v3 v2).listeye
#eval (Vec.fermuar v3 (Vec.esle (· * 100) v3)).listeye
#eval Vec.bas v2
#eval Vec.al v3 ⟨2, by decide⟩
#check Vec.ekle v3 v2

-- ---- ispatli fonksiyonlar: sonucun ozelligi tipin parcasi
-- sifira bolme: bolen sifir degilse cagrilabilir
def bol (a b : Nat) (_h : b ≠ 0) : Nat := a / b
#eval bol 17 5 (by decide)

-- ispatla birlikte donen sonuc: {q // ozellik}
def yarim (n : Nat) : { k : Nat // k + k = n ∨ k + k + 1 = n } :=
  ⟨n / 2, by omega⟩
#eval (yarim 17).val

-- en buyuk: sonuc iki argumandan da buyuk ya da esit
def enbuyuk (a b : Nat) : { m : Nat // a ≤ m ∧ b ≤ m ∧ (m = a ∨ m = b) } :=
  if h : a ≤ b then ⟨b, by omega⟩ else ⟨a, by omega⟩
#eval (enbuyuk 7 12).val
```

```text
$ lean Vektor.lean
[1, 2, 3, 10, 20]
[(1, 100), (2, 200), (3, 300)]
10
3
v3.ekle v2 : Vec Nat (2 + 3)
3
8
12
```

`Vec α : Nat → Type`: bir **tip ailesi**; her doğal sayı için bir tip. İki kurucu: `nil : Vec α 0` ve `cons : α → Vec α n → Vec α (n + 1)`. Uzunluk, kurucuların tiplerinde hesaplanıyor; çalışma zamanında saklanması gerekmiyor (Lean derlerken bu tür argümanları siliyor).

Fonksiyonlar tek tek:

- **`bas : Vec α (n + 1) → α`**. Girdinin tipi "en az bir elemanlı". `nil` için bir kol yok ve olması da gerekmiyor: `nil`'in tipi `Vec α 0`, `Vec α (n + 1)` ile hiçbir *n* için eşleşemez. Lean bunu görüp eksik desen hatası vermiyor (Ders 17.14'te eksik bir kol hataydı; burada kol **imkânsız**). C'deki `if (v->n == 0) return HATA;` denetimi, tipe taşındı.
- **`ekle : Vec α n → Vec α m → Vec α (m + n)`**. Sonucun uzunluğu tipte hesaplanıyor. `#check Vec.ekle v3 v2` tipi `Vec Nat (2 + 3)` diye yazıyor: Lean tip düzeyinde aritmetik yapıyor.
- **`fermuar : Vec α n → Vec β n → Vec (α × β) n`**. İki vektör **aynı** *n*'ye sahip olmalı. Farklı uzunlukta iki vektörün fermuarı yazılamıyor; dolayısıyla "uzunluklar farklıysa ne yapmalı" sorusu (Python'un `zip`'i kısa olana kadar gidiyor, sessizce) hiç ortaya çıkmıyor.
- **`al : Vec α n → Fin n → α`**. `Fin n`, *n*'den küçük doğal sayılar: bir sayı **ve** onun *n*'den küçük olduğunun ispatı (bir Σ-tipi). Dizin her zaman sınırların içinde; Faz 4'teki taşma hatalarının en yaygın türü (sınır dışı okuma) tipte imkânsız. `al v3 ⟨2, by decide⟩` çağrısında `by decide`, `2 < 3`'ün ispatını hesaplayarak buluyor.

## 3. Derleyicinin yakaladığı hatalar

```text
/- Hata.lean: tip denetiminin yakaladigi uzunluk hatalari (Ders 17.16). -/
inductive Vec (α : Type) : Nat → Type where
  | nil  : Vec α 0
  | cons : α → Vec α n → Vec α (n + 1)

def Vec.bas : Vec α (n + 1) → α
  | cons x _ => x

def Vec.fermuar : Vec α n → Vec β n → Vec (α × β) n
  | nil,       nil       => nil
  | cons x xs, cons y ys => cons (x, y) (fermuar xs ys)

def v3 : Vec Nat 3 := .cons 1 (.cons 2 (.cons 3 .nil))
def v2 : Vec Nat 2 := .cons 10 (.cons 20 .nil)

#check Vec.bas (Vec.nil : Vec Nat 0)
#check Vec.fermuar v3 v2
```

```text
$ lean Hata.lean
Hata.lean:16:15: error: Application type mismatch: The argument
  Vec.nil
has type
  Vec Nat 0
but is expected to have type
  Vec ?m.1 (?m.2 + 1)
in the application
  Vec.nil.bas
Hata.lean:17:22: error: Application type mismatch: The argument
  v2
has type
  Vec Nat 2
but is expected to have type
  Vec ?m.3 3
in the application
  v3.fermuar v2
```

Boş vektörün başını almak ve 3 ile 2 elemanlı vektörlerin fermuarı derleme zamanında reddedildi. Mesajlar Ders 17.12'deki birleştirmenin bağımlı hali: `Vec Nat 0` ile `Vec ?m (?n + 1)` birleşemiyor çünkü `0 = ?n + 1`'in doğal sayılarda çözümü yok; `Vec Nat 2` ile `Vec ?m 3` birleşemiyor çünkü `2 ≠ 3`.

Burada birleştirme artık yalnızca tip yapılarını değil **değerleri** de karşılaştırıyor: `Vec Nat (2 + 3)` ile `Vec Nat 5` aynı tip mi? Lean iki tarafı hesaplayıp (normal biçime indirip; Ders 17.4'teki değerlendirmeyle normalleştirme) karşılaştırıyor: evet. Ama `Vec Nat (n + m)` ile `Vec Nat (m + n)` (değişkenlerle) hesaplamayla eşitlenemiyor: toplamanın değişmeli olduğu bir **teorem**, tanım gereği değil. Böyle durumlarda programcı bir ispat verip tipi dönüştürmek zorunda. Bağımlı tiplerle programlamanın zorluğunun büyük kısmı buradan geliyor.

## 4. İspat: fonksiyonun bir özelliği

`listeye_uzunluk` bir vektörü listeye çeviren fonksiyonun, uzunluğu koruduğunu söylüyor: `(listeye v).length = n`. İspat vektör üzerinde tümevarım: `nil` için iki taraf da 0 (`rfl`), `cons` için tümevarım hipotezi ve `simp`. Ders 17.9'daki döngü değişmezi ispatının özyinelemeli bir fonksiyon için hali: taban durum ve adım.

Bu teorem ile fonksiyonun tipi arasındaki ilişki önemli: `listeye : Vec α n → List α` tipi uzunluk hakkında bir şey söylemiyor, bu yüzden ayrı bir teorem gerekti. Tipi `Vec α n → {l : List α // l.length = n}` yapsaydık teorem tipin içinde olurdu. İkisi arasında seçim bir tasarım kararı: ya özelliği **tipe gömmek** (içsel doğrulama) ya da ayrı bir teorem olarak **dışarıdan** ispatlamak (dışsal doğrulama).

## 5. Sonucun özelliği tipte

`Vektor.lean`'in son kısmı içsel doğrulama örnekleri:

- **`bol (a b : Nat) (_h : b ≠ 0)`**: sıfıra bölme, ispat argümanı olmadan çağrılamıyor. Ders 17.10'daki tanımlılık koşulu (`adet != 0`) burada fonksiyonun tipinde; çağıran ispatı sağlamak zorunda (`by decide`, sabit 5 için hesaplayarak).
- **`yarim (n : Nat) : {k : Nat // k + k = n ∨ k + k + 1 = n}`**: sonuç bir sayı ve onun *n*'nin yarısı olduğunun (aşağı yuvarlanmış) ispatı. `omega`, doğrusal tam sayı aritmetiği için bir karar prosedürü (Z3'ün yaptığının küçük ve kesin bir parçası; Presburger aritmetiği).
- **`enbuyuk (a b : Nat) : {m // a ≤ m ∧ b ≤ m ∧ (m = a ∨ m = b)}`**: sonuç iki argümandan büyük-eşit **ve** onlardan biri. Bu tip `enbuyuk`'un tam bir belirtimi: bu tipte yazılabilen her fonksiyon doğru bir `max`.

Son örnek, Ders 17.9–17.10'daki Hoare üçlüsünün bağımlı tipteki karşılığı: ön koşul argümanların tipinde (`_h : b ≠ 0`), son koşul dönüş tipinde. Fark şu: Kucuk'ta sözleşme ve program ayrı, VC üreteci aralarındaki bağı kuruyordu; Lean'de sözleşme programın tipinin parçası ve denetim tip denetiminin parçası.

## 6. Evrenler ve bedel

Tipler de birer değer olunca "tipin tipi" ne? `Nat : Type`, `Type : Type 1`, `Type 1 : Type 2`, ... Bir **evrenler hiyerarşisi**. `Type : Type` olsaydı Girard'ın paradoksu (Ders 17.15'teki Russell paradoksunun tip kuramındaki hali) her tipi dolduracak bir terim kurmaya izin verirdi; Ders 17.13'te `CSayi`'nin `Type 1`'de çıkması bu hiyerarşinin sonucuydu.

Bağımlı tiplerin bedelleri:

- **Tip denetimi hesaplama gerektiriyor.** İki tipin eşitliğine karar vermek için terimleri normal biçime indirmek gerekiyor; sonlanma zorunluluğu (Ders 17.15) bunun için de şart: tip denetleyicisi sonsuz döngüye girmemeli.
- **Tip çıkarımı yok.** Ders 17.12'deki HM'nin çıkarımı bağımlı tiplerde karar verilemez; çoğu tip yazılmalı.
- **İspat yükü.** `Vec α (n + m)` ile `Vec α (m + n)` gibi denklikler elle ispatlanmalı. Lean'in taktikleri (`simp`, `omega`, `decide`) bu yükün bir kısmını otomatikleştiriyor.

Karşılığında, doğruluğu derleyicinin denetlediği programlar: CompCert (Coq ile doğrulanmış bir C derleyicisi), seL4 (Isabelle ile doğrulanmış bir işletim sistemi çekirdeği), Lean'in kendi kütüphanesindeki matematik. Faz 19 ve 20'de kod üreticilerin doğruluğu için aynı aracı kullanacağız; Ders 17.18'de küçük bir derleyicinin doğruluğunu Lean'de ispatlayarak ilk adımı atıyoruz.

---

## Alıştırmalar

**1** – `Vec.son : Vec α (n + 1) → α` (son eleman) fonksiyonunu yaz. Hangi durumlar gerekiyor?

**2** – `Vec.ters : Vec α n → Vec α n`'i `ekle` ile yazmaya çalış (`ters (cons x xs) = ekle (ters xs) (cons x nil)`). Hangi tip uyuşmazlığı çıkar? Neden?

**3** – C'de `int al(int *v, int n, int i)` fonksiyonu için Lean'deki `Fin n` güvencesini sağlamanın en yakın yolu ne? Bu güvence derleme zamanında mı, çalışma zamanında mı?

**4** – `enbuyuk`'un tipindeki `(m = a ∨ m = b)` parçasını silersek, tipi sağlayan ama `max` olmayan bir fonksiyon yaz.

<details>
<summary>Cevaplar</summary>

**1** – İki durum: tek elemanlı vektör ve en az iki elemanlı vektör. Lean'in bunları ayırt edebilmesi için uzunluk argümanını da desende açmak gerekiyor:

```lean
def son : {n : Nat} → Vec α (n + 1) → α
  | 0,     cons x nil         => x
  | _ + 1, cons _ (cons y ys) => son (cons y ys)
```

`n` örtük bırakılıp yalnızca `cons x nil` yazılırsa Lean `nil`'in uzunluğunun (0) beklenen `n` ile aynı olduğunu göremiyor ve tip uyuşmazlığı veriyor. `son (cons 1 (cons 2 (cons 3 nil)))` = 3; `nil` durumu yine imkânsız.

**2** – Lean 4.36 şu hatayı veriyor: `ters xs`'in tipi `Vec α n✝`, beklenen `Vec α 1`. Lean dönüş tipi `Vec α (m + n)`'yi beklenen `Vec α (n✝ + 1)` ile sözdizimsel olarak birleştirip `m := n✝`, `n := 1` seçiyor, bu da ilk argümanın uzunluğunu 1 yapıyor. Asıl sorun aynı: `ekle (ters xs) (cons x nil)`'in uzunluğu `1 + n`, istenen `n + 1`, ve ikisi değişken *n* için hesaplamayla eşitlenemiyor (`Nat.add` ikinci argümanı üzerinde özyinelemeli tanımlı: `n + 1` açılıyor, `1 + n` açılmıyor). Çözüm `Nat.add_comm` ile tipi dönüştürmek (`ekle`'nin dönüş tipini `Vec α (n + m)` yapmak sorunu yalnızca yer değiştirir: bu sefer `ekle`'nin kendi `cons` kolunda `(k + 1) + m` ile `(k + m) + 1` eşleşmez). Bağımlı tiplerle programlamada bu tür aritmetik eşitlikler sürekli ispatlanmak zorunda.

**3** – `assert(0 <= i && i < n)` ya da bir `if` denetimi: çalışma zamanında. Derleme zamanında denetlemek için Frama-C gibi bir araçla `requires 0 <= i < n` yazılıp her çağrı yerinde Ders 17.10'daki gibi ispatlanmalı. Lean'de bu ispat tipin parçası olarak taşınıyor.

**4** – `fun a b => ⟨a + b, by omega⟩`: `a + b` her ikisinden de büyük-eşit (doğal sayılarda), tip sağlanıyor ama `max` değil. Belirtim eksikse doğru tipli ama yanlış program yazılabiliyor; tip ancak söylediği kadarını garanti ediyor.

</details>

---

## Kaynaklar

- Per Martin-Löf, *Intuitionistic Type Theory*, Bibliopolis, 1984.
- Thierry Coquand ve Gérard Huet, "The Calculus of Constructions", *Information and Computation* 76(2–3), 1988.
- Leonardo de Moura ve Sebastian Ullrich, "The Lean 4 Theorem Prover and Programming Language", *CADE-28*, 2021.
- Jeremy Avigad, Leonardo de Moura, Soonho Kong ve Sebastian Ullrich, *Theorem Proving in Lean 4*, Bölüm 7 ("Inductive Types") ve 8 ("Induction and Recursion").
- David Thrane Christiansen, *Functional Programming in Lean*, çevrimiçi kitap, 2023, Bölüm 8 ("Programming with Dependent Types").
- Xavier Leroy, "Formal Verification of a Realistic Compiler", *Communications of the ACM* 52(7), 2009.
- Gerwin Klein ve diğerleri, "seL4: Formal Verification of an OS Kernel", *SOSP* 2009.

**Sıradaki ders:** Kategori teorisi 1. Nesneler, morfizmalar, bileşke ve birim; tipler ve fonksiyonlar kategorisi; funktorlar ve yasaları; Lean'de yasaların ispatı, C++'ta rastgele girdilerle sınanması ve yasayı bozan bir "funktor".
