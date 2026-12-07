---
title: "17.15 Curry–Howard eşlemesi"
description: "Tiplerin önerme, programların ispat olması: ise = fonksiyon tipi, ve = çarpım, veya = toplam, doğru = birim, yanlış = boş tip, değil = yanlışa giden fonksiyon; HM'nin bulduğu tiplerin önermeler mantığının totolojileri olması ve S, K'nın aksiyomlar olması; Lean'de ispatları program olarak yazmak, taktiklerin ürettiği terimler; niceleyiciler ve bağımlı tipler; yapıcı mantık, üçüncü halin olmazlığı ve #print axioms; β-indirgeme ve kesme eleme; sonlanmayan programların mantığı çökertmesi."
---

Ders 17.5'te Curry'nin bir gözlemini andık: K kombinatörünün tipi $p \to q \to p$, S'ninki $(p \to q \to r) \to (p \to q) \to p \to r$, ve bunlar Hilbert tarzı önermeler mantığının iki aksiyomu. Howard 1969'da (yayımı 1980) bunun bir rastlantı olmadığını gösterdi: yapıcı mantığın **ispatları** ile tipli lambda calculus'un **programları** birebir aynı şey. Bu ders bu eşlemeyi kuruyor ve sonuçlarını Lean'de kullanıyor. Ders 17.16'daki bağımlı tipler ve Faz 19–20'de kod üreticilerin doğruluğunu ispatlamak bu köprü üzerinde duruyor.

---

## 1. Eşleme

| Mantık | Tip | Program |
| --- | --- | --- |
| önerme *p* | tip *A* | — |
| *p*'nin ispatı | *A* tipinde bir terim | bir değer/program |
| *p* ⇒ *q* | *A* → *B* | fonksiyon: *p*'nin ispatını *q*'nunkine çeviren |
| *p* ∧ *q* | *A* × *B* | çift: iki ispat birlikte |
| *p* ∨ *q* | *A* + *B* | `inl` ya da `inr`: hangisi olduğuyla birlikte bir ispat |
| ⊤ (doğru) | 1 (birim) | tek değer, her zaman ispatlı |
| ⊥ (yanlış) | 0 (boş tip) | değeri yok: ispatı yok |
| ¬*p* | *A* → 0 | *p*'nin ispatından çelişki üreten fonksiyon |
| modus ponens | uygulama | `f x` |
| ⇒-giriş (varsayım) | λ-soyutlama | `fun x -> ...` |
| ∨-eleme (durum incelemesi) | `case` | desen eşleme |
| ∀*x*. *P*(*x*) | bağımlı fonksiyon $(x : A) \to P\,x$ | her *x* için bir ispat üreten fonksiyon |
| ∃*x*. *P*(*x*) | bağımlı çift $(x : A) \times P\,x$ | bir tanık ve onun için bir ispat |

Bir önermenin ispatını aramak, o tipte bir program yazmakla aynı iş. Bir program yazmak, tipinin söylediği önermeyi ispatlamakla aynı iş. Bir tip **boşsa** (hiç programı yoksa) önerme ispatlanamaz.

## 2. HM tipleri totolojidir

Ders 17.12'deki çıkarım aracı tip değişkenleriyle bir tip bulduğunda, bu tip (değişkenler önerme değişkeni, `->` ise, `*` ve, `+` veya okunursa) yapıcı önermeler mantığında bir **teorem**:

```text
$ ./fun -tip -e "fun x -> fun y -> x"
tip: 'a -> 'b -> 'a
$ ./fun -tip -e "fun x -> fun y -> fun z -> x z (y z)"
tip: ('a -> 'b -> 'c) -> ('a -> 'b) -> 'a -> 'c
$ ./fun -tip -e "fun f -> fun x -> f x"
tip: ('a -> 'b) -> 'a -> 'b
$ ./fun -tip -e "fun f -> fun g -> fun x -> g (f x)"
tip: ('a -> 'b) -> ('b -> 'c) -> 'a -> 'c
$ ./fun -tip -e "fun p -> (snd p, fst p)"
tip: 'a * 'b -> 'b * 'a
$ ./fun -tip -e "fun s -> case s of inl a -> inr a | inr b -> inl b"
tip: 'a + 'b -> 'b + 'a
$ ./fun -tip -e "fun a -> inl a"
tip: 'a -> 'a + 'b
```

Okunuşları:

- `'a -> 'b -> 'a`: "*p* doğruysa, *q* ne olursa olsun *p* doğru" (K, aksiyom 1).
- `('a -> 'b -> 'c) -> ('a -> 'b) -> 'a -> 'c`: S, aksiyom 2.
- `('a -> 'b) -> 'a -> 'b`: modus ponens.
- `('a -> 'b) -> ('b -> 'c) -> 'a -> 'c`: ise'nin geçişliliği (kıyas). Program fonksiyon bileşkesi.
- `'a * 'b -> 'b * 'a`: ve'nin değişmesi. Program çiftin yerini değiştiriyor.
- `'a + 'b -> 'b + 'a`: veya'nın değişmesi.
- `'a -> 'a + 'b`: veya-giriş.

Ders 17.5'teki parantez soyutlaması da bu ışıkta yeniden okunuyor: her lambda terimini S ve K'ya çevirmek, doğal çıkarım ispatlarını yalnızca iki aksiyom ve modus ponens kullanan Hilbert ispatlarına çevirmek. Mantıktaki adı **çıkarım teoremi** (deduction theorem); ispatı, `soyutla` fonksiyonunun ta kendisi.

Ters yön de doğru: **yapıcı** önermeler mantığının her teoremi bir programın tipi. Ama klasik mantığın her teoremi değil:

- Peirce yasası $((p \to q) \to p) \to p$: klasik bir totoloji (doğruluk tablosu her satırda doğru), ama bu tipte bir Fun programı yazılamıyor. Kendin dene: elinde yalnızca `(p -> q) -> p` tipinde bir fonksiyon var, ona bir `p -> q` vermen gerekiyor, ama hiç `p`'n yok ki `q` üretesin.
- Üçüncü halin olmazlığı $p \vee \neg p$: `'a + ('a -> void)` tipinde bir değer, hangi kolun doğru olduğunu **bilmeyi** gerektiriyor. Bir program *p*'nin doğru olup olmadığına karar veremez (Ders 14.8'deki durma problemi gibi bir *p* için).

Yapıcı mantıkta "*p* ∨ *q*'nun ispatı" hangisinin doğru olduğunu ve onun ispatını içeriyor; "∃*x*. *P*(*x*)'in ispatı" bir tanık *x* içeriyor. İspat bir **hesaplama**: bir varlık ispatından tanığı çıkarıp çalıştırabiliyoruz. Bu, ispatlardan program **çıkarmanın** (program extraction; Coq'tan OCaml'a, Lean'den C'ye) temeli.

## 3. Lean: ispat yazmak, program yazmak

Lean 4'te `Prop` önermelerin tipi; bir `theorem`, tipi bir önerme olan bir tanım:

```text
/- CurryHoward.lean: tip = onerme, program = ispat (Ders 17.15). -/

-- ---- ve, veya, ise: cift, toplam, fonksiyon
-- p ∧ q → q ∧ p : bir cifti alip bilesenlerini yer degistiren fonksiyon
theorem ve_degis {p q : Prop} : p ∧ q → q ∧ p :=
  fun h => ⟨h.2, h.1⟩

-- p ∨ q → q ∨ p : iki durumlu bir case
theorem veya_degis {p q : Prop} : p ∨ q → q ∨ p :=
  fun h => match h with
    | Or.inl hp => Or.inr hp
    | Or.inr hq => Or.inl hq

-- modus ponens: fonksiyon uygulamasi
theorem modus_ponens {p q : Prop} : (p → q) → p → q :=
  fun f x => f x

-- K ve S kombinatorleri (Ders 17.5) birer aksiyom semasidir
theorem K {p q : Prop} : p → q → p := fun x _ => x
theorem S {p q r : Prop} : (p → q → r) → (p → q) → p → r := fun f g x => f x (g x)

-- ¬p, p → False demektir; karsit ters cevirme bir bileske
theorem karsit {p q : Prop} : (p → q) → ¬q → ¬p :=
  fun f nq hp => nq (f hp)

-- ---- yapici mantikta ispatlanabilenler ve ispatlanamayanlar
-- ¬¬(p ∨ ¬p): ucuncu halin olmazliginin "cift deyili" yapici olarak ispatlanir
theorem ucuncu_hal_cift_degil {p : Prop} : ¬¬(p ∨ ¬p) :=
  fun h => h (Or.inr (fun hp => h (Or.inl hp)))

-- p ∨ ¬p ise bir program olarak yazilamaz: aksiyom gerekir
theorem ucuncu_hal (p : Prop) : p ∨ ¬p := Classical.em p

-- ---- niceleyiciler: ∀ bagimli fonksiyon, ∃ bagimli cift
theorem var_ornek : ∃ x : Nat, x + 2 = 5 := ⟨3, rfl⟩

theorem her_ornek : ∀ n : Nat, n + 0 = n := fun _ => rfl

-- ---- taktikler de ayni terimleri uretir
theorem ve_degis' (p q : Prop) : p ∧ q → q ∧ p := by
  intro h
  exact ⟨h.2, h.1⟩

#print ve_degis
#print ve_degis'
#print axioms ve_degis
#print axioms ucuncu_hal
#check @S
```

```text
$ lean CurryHoward.lean
theorem ve_degis : ∀ {p q : Prop}, p ∧ q → q ∧ p :=
fun {p q} h => ⟨h.right, h.left⟩
theorem ve_degis' : ∀ (p q : Prop), p ∧ q → q ∧ p :=
fun p q h => ⟨h.right, h.left⟩
've_degis' does not depend on any axioms
'ucuncu_hal' depends on axioms: [propext, Classical.choice, Quot.sound]
@S : ∀ {p q r : Prop}, (p → q → r) → (p → q) → p → r
```

Okunacaklar:

- `ve_degis` bir fonksiyon: bir çift (`h : p ∧ q`) alıp bileşenleri yer değiştirilmiş bir çift döndürüyor. Fun'daki `fun p -> (snd p, fst p)`'nin aynısı. `#print` gövdesini gösteriyor: `fun {p q} h => ⟨h.right, h.left⟩`.
- `veya_degis` bir `match`: toplam tipinde desen eşleme.
- `karsit`'ın gövdesi `fun f nq hp => nq (f hp)`: bileşke. ¬*q* = *q* → `False` olduğu için, *p*'nin ispatını *f* ile *q*'ya, sonra *nq* ile `False`'a götürüyor.
- `ve_degis'` **taktiklerle** yazıldı (`intro`, `exact`). Taktikler bir ispat terimi kuran küçük programlar; `#print` ürettikleri terimi gösteriyor ve el ile yazılanla aynı. Taktik dili bir **kod üreticisi**: ispat terimlerini üretiyor. Lean'in büyük kütüphanesi (Mathlib) on binlerce teoremi bu yolla kuruyor.
- `var_ornek`: ∃'nin ispatı bir çift, tanık `3` ve `3 + 2 = 5`'in ispatı `rfl` (her iki taraf aynı değere hesaplanıyor).
- `her_ornek`: ∀'nın ispatı bir fonksiyon; her `n` için `n + 0 = n`'nin ispatını döndürüyor.

### Yapıcı mantığın sınırı

`ucuncu_hal_cift_degil`, $\neg\neg(p \vee \neg p)$'yi aksiyomsuz ispatlıyor: üçüncü halin olmazlığının **reddedilemeyeceği** yapıcı olarak doğru. Ama $p \vee \neg p$'nin kendisi için Lean bir aksiyom kullanmak zorunda (`Classical.em`). `#print axioms` bunu gösteriyor: `ve_degis` hiçbir aksiyoma dayanmıyor; `ucuncu_hal` seçim aksiyomuna (`Classical.choice`) ve ondan gelen iki aksiyoma. Bir ispatın yapıcı olup olmadığı, yani ondan bir program çıkarılıp çıkarılamayacağı böyle denetlenebiliyor.

## 4. Hesaplama = ispat sadeleştirme

Eşleme yalnızca tipler ve önermeler arasında değil, **dinamikte** de geçerli. Bir ispatta önce bir ⇒-giriş, hemen ardından aynı ⇒'nin elemesi (modus ponens) gereksiz bir dolambaç:

```text
  [p]                             
   ⋮                               
   q                    ⋮          
 ───── ⇒-giriş         p          
 p ⇒ q                             
 ──────────────────────── ⇒-eleme 
            q                      
```

Bunu sadeleştirmek (*p*'nin ispatını varsayımın yerine koyup ara adımı kaldırmak) mantıkta **kesme eleme** (cut elimination; Gentzen 1934) ya da ispat normalleştirme. Program tarafında aynı dolambaç $(\lambda x.\, e)\ a$, sadeleştirme β-indirgeme: $e[x := a]$. Normal biçimdeki bir ispat, "dolambaçsız" bir ispat; Ders 17.11'deki güçlü normalleşme teoremi her ispatın böyle bir biçime getirilebildiğini söylüyor ve **tutarlılığın** ispatı bundan geliyor: ⊥'nin normal biçimdeki bir ispatı olsaydı son kuralı bir giriş kuralı olurdu, ama ⊥'nin giriş kuralı yok.

## 5. Sonlanmayan programlar ve tutarsızlık

Genel özyinelemeli bir dilde her tip doluyor:

```text
$ ./fun -tip -e "let rec f x = f x in f"
tip: 'a -> 'b
```

`'a -> 'b`: "her şey her şeyi gerektirir". Bu program `f 0 : false_ispati` gibi bir şey yazmamıza izin verir; ama hiç sonlanmadığı için bir değer üretmez. Programlama dili olarak sorun değil (Ders 17.11'deki ilerleme ve korunma hâlâ doğru); mantık olarak felaket: her önerme ispatlanıyor. Bu yüzden Lean'de:

- Her özyinelemeli tanımın sonlandığı kanıtlanmalı (yapısal özyineleme ya da azalan bir ölçü; Ders 17.9'daki varyantın aynısı). Kanıtlanamayanlar `partial` işaretleniyor ve ispatlarda kullanılamıyor.
- Her `match` tam olmalı (Ders 17.14'te gördük): eksik bir kol, o durumda bir ispat "uydurmak" olurdu.
- `sorry` (ispatsız kabul) bir aksiyom olarak izleniyor; `#print axioms` onu da gösteriyor.

Haskell'de `undefined :: a` her tipte; Haskell bir programlama dili olarak tutarlı, ama bir mantık olarak değil. Coq, Agda, Lean, Idris ise mantık olarak da kullanılabilmek için sonlanmayı zorunlu kılıyor ve bunun bedelini (bazı programları yazmanın zorlaşmasını) ödüyor.

---

## Alıştırmalar

**1** – $(p \wedge q \to r) \to (p \to q \to r)$'yi bir Fun programıyla "ispatla". Tersi de ispatlanabilir mi? (Ders 17.14'teki curry eşyapısı.)

**2** – $\neg(p \vee q) \to \neg p \wedge \neg q$ yapıcı olarak doğru mu? Lean'de yaz. Tersi? Ya $\neg(p \wedge q) \to \neg p \vee \neg q$?

**3** – `fun x -> x x`'in tipi yok. Curry–Howard açısından bu neye karşılık gelir? Russell paradoksuyla ilişkisini kur.

**4** – Bir Fun programının HM tipi `'a -> 'b` çıktı. Bu programın davranışı hakkında ne söyleyebilirsin?

<details>
<summary>Cevaplar</summary>

**1** – `fun f -> fun x -> fun y -> f (x, y)`, tipi `('a * 'b -> 'c) -> 'a -> 'b -> 'c`. Tersi `fun g -> fun p -> g (fst p) (snd p)`: `('a -> 'b -> 'c) -> 'a * 'b -> 'c`. İkisi de yapıcı olarak ispatlanabilir; eşyapının iki yönü.

**2** – Doğru: `theorem t (p q : Prop) : ¬(p ∨ q) → ¬p ∧ ¬q := fun h => ⟨fun hp => h (Or.inl hp), fun hq => h (Or.inr hq)⟩`. Tersi de doğru (`fun ⟨np, nq⟩ h => h.elim np nq`). Ama $\neg(p \wedge q) \to \neg p \vee \neg q$ yapıcı değil: hangi kolun doğru olduğunu seçmek için *p*'nin ya da *q*'nun yanlış olduğunu **bilmek** gerekiyor; `Classical.em` olmadan ispatlanamaz.

**3** – `x x` için *x*'in tipi $A = A \to B$ olmalı. Mantıkta bu, kendisini "*A* ise *B*" diye tanımlayan bir önerme: "Bu cümle doğruysa *B*" (Curry paradoksu). Böyle önermelere izin veren bir mantıkta *B* ne olursa olsun ispatlanıyor. Russell'ın "kendini içermeyen kümelerin kümesi" aynı kendine göndermeyi kullanıyor; Church'ün basit tipleri ve Russell'ın tip kuramı tam bunu yasaklamak için icat edildi.

**4** – Parametriklikle (Ders 17.13): her `'a` için her `'b`'yi üreten bir fonksiyon, `'b` tipinde hiçbir değer bilmeden bir `'b` döndüremez. Program ya sonlanmıyor ya da bir hata/istisna ile duruyor; hiçbir zaman bir değer döndürmüyor. Tip, programın "boş" olduğunu söylüyor: mantıktaki "⊥'den her şey çıkar"ın (ex falso) ta kendisi.

</details>

---

## Kaynaklar

- William A. Howard, "The Formulae-as-Types Notion of Construction", 1969 (yayımı: *To H. B. Curry: Essays on Combinatory Logic, Lambda Calculus and Formalism*, Academic Press, 1980).
- Philip Wadler, "Propositions as Types", *Communications of the ACM* 58(12), 2015.
- Morten Heine Sørensen ve Paweł Urzyczyn, *Lectures on the Curry–Howard Isomorphism*, Elsevier, 2006.
- Jean-Yves Girard, Yves Lafont ve Paul Taylor, *Proofs and Types*, Cambridge, 1989.
- Jeremy Avigad, Leonardo de Moura, Soonho Kong ve Sebastian Ullrich, *Theorem Proving in Lean 4*, çevrimiçi kitap, Bölüm 3 ("Propositions and Proofs").
- Gerhard Gentzen, "Untersuchungen über das logische Schließen", *Mathematische Zeitschrift* 39, 1935.

**Sıradaki ders:** Bağımlı tiplere giriş. Bir tipin bir değere bağlı olması; uzunluğu tipte taşınan vektör, boş vektörün başını almanın yazılamaması, uzunlukları toplanan ekleme; Fin ile dizin hatalarını tipte dışlamak; sonucun özelliğini tipine koyan fonksiyonlar.
