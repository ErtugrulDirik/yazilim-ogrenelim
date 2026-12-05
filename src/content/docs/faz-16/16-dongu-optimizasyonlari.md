---
title: "16.16 Döngü optimizasyonları"
description: "Döngüden bağımsız hesapları ön başlığa taşımak (LICM): değişmezliğin SSA'daki tanımı, güvenli taşıma ve tuzaklı işlemler, yüklemelerin neden taşınmadığı; indüksiyon değişkenleri: temel IV'ler, i * c ve p + i gibi türetilmiş IV'ler; güç azaltma: çarpmanın her turda bir toplamayla değiştirilmesi; işaretli taşmanın tanımsız olmasının bu dönüşümü nasıl mümkün kıldığı; döngüsel ölü değerlerin temizlenmesi; olcekle üzerinde çalışan komut sayıları ve Clang'ın AArch64 koduyla karşılaştırma; LFTR."
---

Ders 16.15'te döngüleri bulduk ve her birine bir ön başlık verdik. Bu derste döngülerin içindeki iki tür israfı temizliyoruz: **her turda aynı sonucu veren** hesaplar ve **her turda bir öncekinden tahmin edilebilir biçimde değişen** hesaplar. İlki LICM ile döngünün dışına çıkıyor, ikincisi güç azaltmayla bir toplamaya iniyor. Örnek:

```c
#include <stdio.h>
void olcekle(int *a, int n, int k, int c) {
    for (int i = 0; i < n; i++)
        a[i] = a[i] * (k * c + 1);
}
int main(void) {
    int a[1000];
    for (int i = 0; i < 1000; i++) a[i] = i;
    olcekle(a, 1000, 3, 2);
    printf("%d %d\n", a[1], a[999]);
    return 0;
}
```

```text
$ ./minic -p=ssa,kopya -f=olcekle ornekler/f16/olcekle.c
fonk olcekle(a, n, k, c)
B0:
    a.1 = param 0
    n.1 = param 1
    k.1 = param 2
    c.1 = param 3
    atla B1
B1:                                ; onculler: B0 B2
    i.2 = phi [0, B0], [i.3, B2]
    t1 = kucuk.i32 i.2, n.1
    dal t1, B2, B3
B2:                                ; onculler: B1
    t2 = carp.i64 i.2, 4
    t3 = topla.ptr a.1, t2
    t4 = carp.i64 i.2, 4
    t5 = topla.ptr a.1, t4
    t6 = yukle.i32 [t5]
    t7 = carp.i32 k.1, c.1
    t8 = topla.i32 t7, 1
    t9 = carp.i32 t6, t8
    sakla.i32 [t3], t9
    i.3 = topla.i32 i.2, 1
    atla B1
B3:                                ; onculler: B1
    don 0
```

Gövde (B2) her turda on komut: iki kez `&a[i]` (sol ve sağ taraf ayrı indirgendi), `k * c + 1` ve asıl iş olan yükleme, çarpma, saklama.

---

## 1. Döngüden bağımsız kod (LICM)

Bir komut döngüde **değişmez** (loop-invariant) ise her turda aynı değeri hesaplar. SSA'da tanımı kolay: komutun bütün işlenenleri ya sabit, ya döngünün **dışında** tanımlanmış, ya da kendisi değişmez bir komutun sonucu. Değişmezler döngünün önüne, ön başlığa taşınabilir: bir kez hesaplanır.

```cpp
/* ---- 3. dongu degismezlerini disari alma (LICM) ---- */
int licm(Fonksiyon &f) {
    if (!f.ssa) { fprintf(stderr, "licm: once SSA gerekli\n"); return 0; }
    onbaslik(f);
    Baskinlik d = baskinlik(f);
    DonguBilgisi db = donguleri_bul(f, d);
    int n = 0;
    for (auto &L : db.donguler) {                    /* en icten disa: ic dongunun tasidigi, dis dongude yeniden aday */
        std::map<int, Blok *> tanim_blogu;
        for (auto &b : f.bloklar) for (auto &k : b->k) if (k.h >= 0) tanim_blogu[k.h] = b.get();
        auto sira = ters_sonsira(f);
        std::set<int> degismez;
        std::vector<Komut> tasinan;
        for (bool degisti = true; degisti;) {
            degisti = false;
            for (Blok *b : sira) {
                if (!L->govde.count(b)) continue;
                for (auto &k : b->k) {
                    if (k.h < 0 || degismez.count(k.h) || !saf_mi(k)) continue;
                    bool hepsi = true;
                    for (int u : kullanimlar(k))
                        hepsi &= !L->govde.count(tanim_blogu[u]) || degismez.count(u);
                    if (!hepsi) continue;
                    degismez.insert(k.h);
                    tasinan.push_back(k);
                    if (gecis_izi) fprintf(stderr, "  B%d -> B%d: %s\n", b->no, L->onbaslik->no, komut_yaz(f, k).c_str());
                    degisti = true;
                }
            }
        }
        for (auto &b : f.bloklar)
            if (L->govde.count(b.get())) std::erase_if(b->k, [&](const Komut &k) { return k.h >= 0 && degismez.count(k.h); });
        for (auto &k : tasinan) L->onbaslik->k.insert(L->onbaslik->k.end() - 1, k);
        n += (int)tasinan.size();
    }
    return n;
}
```

Taşımanın güvenliği bir soru daha soruyor: komut döngü hiç dönmese de (koşul ilk turda yanlışsa) ön başlıkta çalışacak. Bu, yalnızca komut yan etkisiz ve **tuzaksızsa** zararsız. `saf_mi` (Ders 16.10'da tanımlı) bunu söylüyor: aritmetik ve karşılaştırmalar evet, `bol` ve `mod` yalnızca bölen sıfırdan farklı bir sabitse, `yukle` hayır (geçersiz bir adresi döngü hiç dönmediği halde okumak programı çökertebilir), `sakla` ve `cagir` hayır.

Yüklemeleri taşımak için iki şey gerekir: döngüde o adrese hiçbir yazma olmadığını bilmek (Ders 16.20'deki takma ad analizi) ve yüklemenin döngü her girildiğinde zaten çalıştığını bilmek. İkincisi bizim döngü biçimimizde hiçbir zaman doğru değil: `while` ve `for` önce koşulu test ediyor, gövde ilk turda bile çalışmayabilir. LLVM bu yüzden döngüleri önce **döndürüyor** (loop rotation): `while (c) S` → `if (c) do S while (c)`. Döndürülmüş bir döngünün gövdesi, korumanın (`if (c)`) içinde her girişte en az bir kez çalışır ve yüklemeler korumanın içine, döngünün önüne güvenle taşınabilir.

```text
$ ./minic -iz -p=ssa,kopya,gvn,kopya,licm -f=olcekle ornekler/f16/olcekle.c
  B2 -> B0: t7 = carp.i32 k.1, c.1
  B2 -> B0: t8 = topla.i32 t7, 1
  B2 -> B0: t2 = cerceve 0
```

`k * c` ve `+ 1` B0'a taşındı. (Üçüncü satır `main`'den: dizinin adresi.) Önce GVN çalıştı ve iki `&a[i]`'yi birleştirdi; bu sıra önemli, Bölüm 3'te göreceğiz.

## 2. İndüksiyon değişkenleri

Bir **indüksiyon değişkeni** (IV), her turda sabit bir miktar artan değişken. SSA'da tanınması kolay: döngü başında `i = phi(bas, i + c)` biçiminde bir φ, yani girişte `bas`, geri kenardan gelince kendisi artı bir sabit. Buna **temel IV** denir. Ondan türeyen değerler de IV:

- `j = i * c` (*c* sabit): her turda *c* · adım artar.
- `p = x + i` (*x* döngüde değişmez): her turda adım kadar artar. Dizi adresleri böyle: `&a[i] = a + i * 4`.

Her IV bir (başlangıç, adım) çiftiyle tarif ediliyor: `i` (0, 1), `i * 4` (0, 4), `a + i * 4` (`a`, 4).

## 3. Güç azaltma

Türetilmiş bir IV'yi her turda yeniden hesaplamak (bir çarpma ve bir toplama) yerine, onu da bir φ yapıp her turda adımı kadar artırabiliriz: `p = phi(a, p + 4)`. Çarpma bir toplamaya dönüşüyor; işlemin "gücü" azalıyor (strength reduction).

```cpp
/* ---- 4. induksiyon degiskenleri ve guc azaltma ---- */
struct IV { Isl bas; int64_t adim; IT tip; };   /* her turda adim kadar artan, ilk degeri bas */

int guc_azalt(Fonksiyon &f) {
    if (!f.ssa) { fprintf(stderr, "guc-azalt: once SSA gerekli\n"); return 0; }
    onbaslik(f);
    Baskinlik d = baskinlik(f);
    DonguBilgisi db = donguleri_bul(f, d);
    int n = 0;
    for (auto &L : db.donguler) {
        if (L->arka.size() != 1) continue;
        Blok *h = L->baslik, *arka = L->arka[0], *on = L->onbaslik;
        std::map<int, Komut *> tanim;
        std::map<int, Blok *> tanim_blogu;
        for (auto &b : f.bloklar) for (auto &k : b->k) if (k.h >= 0) { tanim[k.h] = &k; tanim_blogu[k.h] = b.get(); }
        auto degismez = [&](Isl i) { return i.sabit() || !L->govde.count(tanim_blogu[i.r]); };
        /* temel IV: i = phi(bas, i + c), isaretli tipte (isaretli tasma tanimsiz: sarmayi dusunmemize gerek yok) */
        std::map<int, IV> iv;
        std::set<int> artirma;                       /* IV'lerin kendi artirmalari: yeniden aday degiller */
        for (auto &k : h->k) {
            if (k.op != Op::phi || k.a.size() != 2 || (k.tip != IT::i32 && k.tip != IT::i64)) continue;
            int ic = k.b[0] == arka ? 0 : 1;
            Isl sonraki = k.a[ic], bas = k.a[1 - ic];
            if (sonraki.sabit() || !tanim.count(sonraki.r)) continue;
            Komut *t = tanim[sonraki.r];
            if ((t->op != Op::topla && t->op != Op::cikar) || t->a[0].sabit() || t->a[0].r != k.h || !t->a[1].sabit()) continue;
            iv[k.h] = {bas, t->op == Op::topla ? t->a[1].s : -t->a[1].s, k.tip};
            artirma.insert(sonraki.r);
            if (gecis_izi) fprintf(stderr, "  temel IV %s: bas %s, adim %lld\n", f.yazmac_adi(k.h).c_str(), isl_yaz(f, bas).c_str(), (long long)iv[k.h].adim);
        }
        /* turetilmis IV: j = i * c, j = i << c, j = x + i (x degismez). Her biri yeni bir phi'ye donusur. */
        auto on_komut = [&](Op op, IT tip, Isl a, Isl b) -> Isl {   /* onbaslikta hesapla (sabitse katla) */
            Komut k(op); k.tip = tip; k.a = {a, b};
            int64_t x[2] = {a.s, b.s}, r;
            if (a.sabit() && b.sabit() && katla(k, x, r)) return Isl::S(r);
            k.h = f.yeni_yazmac("on" + std::to_string(f.yz.size()), tip);
            on->k.insert(on->k.end() - 1, k);
            return Isl::Y(k.h);
        };
        for (bool degisti = true; degisti;) {
            degisti = false;
            for (Blok *b : std::vector<Blok *>(L->govde.begin(), L->govde.end())) {
                for (auto &k : b->k) {
                    if (k.h < 0 || iv.count(k.h) || artirma.count(k.h)) continue;
                    IV yeni; bool oldu = false;
                    if ((k.op == Op::carp || k.op == Op::sola) && !k.a[0].sabit() && iv.count(k.a[0].r) && k.a[1].sabit()) {
                        IV &i = iv[k.a[0].r];
                        int64_t c = k.op == Op::carp ? k.a[1].s : (int64_t)1 << k.a[1].s;
                        yeni = {on_komut(Op::carp, k.tip, i.bas, Isl::S(c)), i.adim * c, k.tip};
                        oldu = true;
                    } else if (k.op == Op::topla) {
                        for (int s = 0; s < 2 && !oldu; s++) {
                            Isl a = k.a[s], x = k.a[1 - s];
                            if (a.sabit() || !iv.count(a.r) || !degismez(x)) continue;
                            if (x.sabit() && k.tip != IT::ptr) continue;   /* i + c: kazanc yok */
                            IV &i = iv[a.r];
                            yeni = {on_komut(Op::topla, k.tip, i.bas, x), i.adim, k.tip};
                            oldu = true;
                        }
                    }
                    if (!oldu) continue;
                    /* yeni phi: j = phi(bas, j + adim); artirma arka blogun sonunda. Once k'yi degistir:
                       phi ve artirma eklenince blok vektorleri yer degistirebilir. */
                    int eski = k.h;
                    std::string metin = gecis_izi ? komut_yaz(f, k) : "";
                    int j = f.yeni_yazmac(f.yazmac_adi(eski) + "'", k.tip), jn = f.yeni_yazmac(f.yazmac_adi(eski) + "''", k.tip);
                    IT tip = k.tip;
                    k.op = Op::kopya; k.a = {Isl::Y(j)};
                    Komut phi(Op::phi); phi.h = j; phi.tip = tip;
                    for (Blok *o : h->onc) { phi.a.push_back(o == arka ? Isl::Y(jn) : yeni.bas); phi.b.push_back(o); }
                    h->k.insert(h->k.begin(), phi);
                    Komut art(Op::topla); art.h = jn; art.tip = tip; art.a = {Isl::Y(j), Isl::S(yeni.adim)};
                    arka->k.insert(arka->k.end() - 1, art);
                    if (gecis_izi) fprintf(stderr, "  guc azaltma: %-28s -> %s = phi(%s, %s + %lld)\n", metin.c_str(),
                                           f.yazmac_adi(j).c_str(), isl_yaz(f, yeni.bas).c_str(), f.yazmac_adi(j).c_str(), (long long)yeni.adim);
                    iv[eski] = yeni; iv[j] = yeni;
                    artirma.insert(jn);
                    n++; degisti = true;
                    goto yeniden;                    /* bloklarin komut listeleri degisti */
                }
            }
        yeniden:;
        }
    }
    return n;
}
```

Geçiş önce döngü başındaki temel IV'leri buluyor, sonra gövdede onlardan türeyen her `carp`, `sola` ve `topla`'yı yeni bir φ ve geri kenardaki bir artırmayla değiştiriyor. Başlangıç değeri ön başlıkta hesaplanıyor (sabitse katlanarak). Yeni φ'ler de IV sayıldığı için zincirler (`i` → `i * 4` → `a + i * 4`) adım adım çözülüyor. Kendi artırmaları (`t3'' = t3' + 4`) yeniden aday sayılmıyor; ilk denemede bu kural yoktu ve geçiş, kendi ürettiği artırmalardan yeni IV'ler türeterek sonsuz bir döngüye girdi.

```text
$ ./minic -iz -p=ssa,kopya,gvn,kopya,licm,guc-azalt -f=olcekle ornekler/f16/olcekle.c
  temel IV i.2: bas 0, adim 1
  guc azaltma: t2 = carp.i64 i.2, 4         -> t2' = phi(0, t2' + 4)
  guc azaltma: t3 = topla.ptr a.1, t2       -> t3' = phi(on25, t3' + 4)
  temel IV i.2: bas 0, adim 1
  guc azaltma: t3 = carp.i64 i.2, 4         -> t3' = phi(0, t3' + 4)
  guc azaltma: t4 = topla.ptr t2, t3        -> t4' = phi(on21, t4' + 4)
[guc-azalt: 4 degisiklik]
```

İlk üç satır `olcekle`'nin: temel IV `i`, `t2 = i * 4` → `t2' = phi(0, t2' + 4)`, `t3 = a + t2` → `t3' = phi(a + 0, t3' + 4)`. Sonrakiler `main`'deki ilklendirme döngüsünden.

**Taşma.** `i` bir `int` (`i32`) ve `t2' = i * 4` bir `i64`. `i` 2³¹'e ulaşıp sarsaydı, `i * 4` negatife dönerdi ama `t2'` büyümeye devam ederdi: iki değer ayrışırdı. Dönüşüm yine de doğru, çünkü C'de **işaretli taşma tanımsız davranış**: derleyici `i`'nin taşmadığını varsayabilir. Ders 3'te tanımsız davranışın neden "her şey olabilir" demek olduğunu görmüştük; buradaki, onun tersi: derleyicinin daha hızlı kod üretmek için o özgürlüğü kullandığı yer. Geçiş yalnızca `i32` ve `i64` IV'lere uygulanıyor; `unsigned` (`u32`) bir sayaç sarmalı ve tanımlı, onun için bu dönüşüm yanlış olurdu. Ders 16.1'deki `nsw` bayrağı LLVM'de tam bu bilgiyi taşıyor.

## 4. Temizlik

Güç azaltma eski hesapları kopyalara çeviriyor ve arkasında ölü IV'ler bırakıyor: `t2'` (her turda `+ 4`) artık hiçbir şey tarafından kullanılmıyor ama kendi artırması tarafından kullanılıyor. Ders 16.13'teki basit DCE bu döngüsel ölü değeri silemiyordu; agresif DCE siliyor. Bütün boru hattı:

```text
$ ./minic -p=ssa,kopya,gvn,kopya,licm,guc-azalt,kopya,cebir,kopya,adce -f=olcekle ornekler/f16/olcekle.c
fonk olcekle(a, n, k, c)
B0:
    a.1 = param 0
    n.1 = param 1
    k.1 = param 2
    c.1 = param 3
    t7 = carp.i32 k.1, c.1
    t8 = topla.i32 t7, 1
    atla B1
B1:                                ; onculler: B0 B2
    t3' = phi [a.1, B0], [t3'', B2]
    i.2 = phi [0, B0], [i.3, B2]
    t1 = kucuk.i32 i.2, n.1
    dal t1, B2, B3
B2:                                ; onculler: B1
    t6 = yukle.i32 [t3']
    t9 = carp.i32 t6, t8
    sakla.i32 [t3'], t9
    i.3 = topla.i32 i.2, 1
    t3'' = topla.ptr t3', 4
    atla B1
B3:                                ; onculler: B1
    don 0
```

Gövde on komuttan altıya indi: bir yükleme, bir çarpma, bir saklama, iki toplama ve geri atlama. `cebir`, ön başlıktaki `a + 0`'ı `a`'ya indirdi; `t3'`'ün başlangıcı doğrudan `a.1`.

Sıra: GVN, güç azaltmadan önce çalışmazsa iki `&a[i]` iki ayrı işaretçi IV'ye dönüşür (iki φ, iki artırma); sonra onları birleştirmek GVN için zor, çünkü φ'lerin geri kenar işlenenleri farklı yazmaçlar (Ders 16.14, Alıştırma 4).

## 5. Ölçüm

`olcekle(a, 1000, 3, 2)` çalışırken çalışan IR komutları (bütün program, SSA'dan çıkıp kopyalar birleştirildikten sonra):

```text
$ ./minic -sayac -p=ssa,kopya,cikis,birlestir ornekler/f16/olcekle.c
calisan IR komutu: 21024
  carp       5000
$ ./minic -sayac -p=ssa,kopya,gvn,kopya,licm,cikis,birlestir ornekler/f16/olcekle.c
calisan IR komutu: 16025
  carp       3001
$ ./minic -sayac -p=ssa,kopya,gvn,kopya,licm,guc-azalt,kopya,cebir,kopya,adce,cikis,birlestir ornekler/f16/olcekle.c
calisan IR komutu: 14025
  carp       1001
```

Çarpma sayısı 5000'den 1001'e indi. Başta `olcekle`'nin her turunda dört çarpma vardı (iki `i * 4`, `k * c` ve asıl çarpma), `main`'in ilklendirme döngüsünde bir (`i * 4`). GVN ve LICM ikisini (bir `i * 4` ve `k * c`) çıkardı, güç azaltma kalan `i * 4`'leri; geriye `olcekle`'de turda bir çarpma (asıl iş) ve ön başlıkta bir tane kaldı. Toplam komut üçte bir azaldı.

Clang'ın aynı fonksiyon için ürettiği AArch64 kodu (vektörleştirme ve açma kapalı, Ders 16.17 ve 16.19'a kadar):

```text
$ clang -O2 -fno-vectorize -fno-unroll-loops -S -o - ornekler/f16/olcekle.c
_olcekle:                               ; @olcekle
	cmp	w1, #1
	b.lt	LBB0_3
	mov	w8, #1                          ; =0x1
	madd	w8, w3, w2, w8
	mov	w9, w1
LBB0_2:                                 ; =>This Inner Loop Header: Depth=1
	ldr	w10, [x0]
	mul	w10, w10, w8
	str	w10, [x0], #4
	subs	x9, x9, #1
	b.ne	LBB0_2
LBB0_3:
	ret
```

Aynı yapı: `madd w8, w3, w2, w8` (`k * c + 1` tek komutla) döngünün önünde; döngüde `ldr`, `mul`, `str` ve işaretçi artırma. `str w10, [x0], #4` işaretçiyi saklamayla **birlikte** artırıyor (art-indeksli adresleme): bizim `t3'' = t3' + 4` komutumuz makinede bedava. Bir fark var: Clang'da `i` yok. Döngü `x9` sayacıyla geriye sayıyor (`subs x9, x9, #1` ve `b.ne`); `i < n` testi yerine "kalan tur sayısı sıfır mı" testi. Bunun adı **doğrusal fonksiyon test değiştirme** (linear function test replacement, LFTR): çıkış testi, başka hiçbir şey tarafından kullanılmayan temel IV yerine başka bir IV'yle yazılıyor ve temel IV ölü kod olarak siliniyor. Bizim boru hattımızda `i.2` yalnızca çıkış testi için yaşıyor; LFTR onu `t3' < a + n * 4` testiyle değiştirip silerdi (Alıştırma 3).

## 6. Sınama

```text
$ EK_KIPLER="ssa,kopya,licm,cikis ssa,kopya,gvn,kopya,licm,guc-azalt,kopya,cebir,kopya,adce,cikis,birlestir" ./test.sh
8 test gecti, 0 test kaldi
$ python3 fuzz.py 100 dalli "-calistir -p=ssa,kopya,gvn,licm,guc-azalt,kopya,adce,cikis"
100 rastgele program, 0 fark
```

---

## Alıştırmalar

**1** – `for (i = 0; i < n; i++) s += x / y;` (x ve y parametre) için LICM `x / y`'yi taşır mı? Neden? `y` sabit 7 olsaydı?

**2** – `olcekle`'de `a[i]` yerine `a[2 * i + 1]` olsaydı güç azaltma hangi IV'leri üretirdi? Başlangıç ve adımları yaz.

**3** – LFTR'yi elle uygula: `olcekle`'nin optimize edilmiş IR'ında `t1 = kucuk.i32 i.2, n.1` testini `t3'` ile ifade et. Ön başlığa ne eklenmesi gerekir? `i` artık neden ölü?

**4** – `unsigned i` sayaçlı bir döngüde `a[i]` için Clang hâlâ işaretçi artırma kullanabiliyor mu? `-O2 -S` ile dene ve farkı açıkla.

<details>
<summary>Cevaplar</summary>

**1** – Taşımaz: `bol` yalnızca bölen sıfırdan farklı bir sabitse güvenli sayılıyor. `y` 0 olabilir ve döngü hiç dönmüyorsa (n ≤ 0), program orijinalinde hiç bölme yapmazken ön başlıkta sıfıra bölerdi. `y` sabit 7 ise `saf_mi` doğru döner ve taşınır (Ders 16.11'deki gözetleme deliği de sonra onu çarpmaya çevirir).

**2** – `t = 2 * i` (0, 2), `u = t + 1` (1, 2) (sabit eklemek kazanç getirmediği için bu adım güç azaltılmaz; kopyası kalır), `v = u * 4` (4, 8), `p = a + v` (`a + 4`, 8). Toplamda işaretçi 8'er artan bir IV; çarpmalar kalkar.

**3** – `t1 = kucuk.ptr t3', son` ve ön başlıkta `son = a + n * 4` (bir çarpma ve bir toplama, bir kez). İşaretçi karşılaştırması işaretsiz (`ptr`), `a + n*4`'ün taşmayacağı varsayılmalı. Bu değişiklikten sonra `i.2`'yi yalnızca kendi artırması kullanıyor: döngüsel ölü değer; agresif DCE `i`'yi tamamen siler. Gövde beş komuta iner.

**4** – Genellikle evet, ama ek bir koşulla: `unsigned i` sarmalı olduğu için `i` 2³²'de 0'a dönebilir ve `a + i*4` geri sıçrar. Clang döngünün kaç tur döndüğünü `n`'den hesaplayabiliyorsa (`i < n` ve `n` de `unsigned`, `i` 0'dan başlıyor: `i` hiçbir zaman `n`'yi aşmadan sarmayamaz) dönüşümü yine yapar; hesaplayamadığı durumlarda (örneğin `i += 3` ve `i != n` testi) indisi her turda genişletmek zorunda kalır. İşaretli sayaçlarda bu soruyu hiç sormasına gerek yok.

</details>

---

## Kaynaklar

- Cooper ve Torczon, *Engineering a Compiler*, 3. baskı, Bölüm 10.3.1 (LICM) ve 10.7.2 ("Strength Reduction").
- Keith D. Cooper, L. Taylor Simpson ve Christopher A. Vick, "Operator Strength Reduction", *ACM TOPLAS* 23(5), 2001.
- Frances E. Allen, John Cocke ve Ken Kennedy, "Reduction of Operator Strength", *Program Flow Analysis* içinde, Prentice Hall, 1981.
- Muchnick, *Advanced Compiler Design and Implementation*, Bölüm 13–14.
- LLVM belgeleri, `licm`, `loop-rotate`, `indvars` ve `loop-reduce` geçişleri.

**Sıradaki ders:** Döngü dönüşümleri. Döngü açma, birleştirme, değiştirme ve döşeme: Faz 11'de elle yaptıklarımızın otomatiği.
