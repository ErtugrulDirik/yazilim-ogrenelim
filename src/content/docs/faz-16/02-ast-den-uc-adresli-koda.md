---
title: "16.2 AST'den üç adresli koda"
description: "Tipli AST'yi MiniC IR'ına indiren geçiş: adresi alınmayan yerellerin yazmaca yükseltilmesi, lvalue'lar için yer soyutlaması, ifadelerin geçici yazmaçlara açılması, kısa devre && ve || için değer üretmeden dallanan kod ve değer gereken yerde 0/1 üreten kod, ?: ve son ek ++'nın tuzağı, döngüler, break/continue ve switch'in karşılaştırma zincirine indirgenmesi; çağrılar ve struct dönüşü; IR'ı çalıştıran IR yorumlayıcısı ve Clang'la fark testi."
---

Ders 16.1'de IR'ın biçimini tasarladık. Bu derste tipli AST'yi o biçime çeviren geçişi yazıyoruz: **indirgeme** (lowering). Ders 15.20'deki bytecode üreticisi de aynı işi yapıyordu ama hedefi bir yığın makinesiydi; değerler yığında adsız duruyordu. Burada her ara değere bir ad veriyoruz ve kontrol akışını etiketler ve atlamalarla açıkça yazıyoruz. Çıktı **doğrusal** bir komut listesi; Ders 16.3 onu temel bloklara bölecek.

Dersin örneği, indirgemenin ilginç durumlarının hepsini içeren bir fonksiyon:

```c
#include <stdio.h>
struct nokta { int x, y; };
int kare(int v) { return v * v; }
int ornek(int a, int b, int *p) {
    int k = a + b * 2;
    if (a > 0 && b < 10) k = k + 1;
    int u = a < b || *p == 0;
    int m = a > b ? a : b;
    struct nokta n;
    n.x = k;
    n.y = m;
    p[a]++;
    return kare(n.x + n.y) + u;
}
int main(void) {
    int d[3] = {0, 5, 0};
    printf("%d %d\n", ornek(1, 2, d), d[1]);
    return 0;
}
```

---

## 1. Komut üretimi

İndirgeyici, geçerli fonksiyonun doğrusal listesine komut ekleyen birkaç küçük fonksiyonla başlıyor:

```cpp
/* ---- komut uretimi ---- */
static Komut &ekle(Komut k) { F->dogrusal.push_back(k); return F->dogrusal.back(); }
static int gecici(IT t, bool degisken = false) { return F->yeni_yazmac("t" + std::to_string(++gecici_sayisi), t, degisken); }
static int yeni_etiket() { return etiket_sayisi++; }
static void etiket(int L) { Komut k{Op::etiket}; k.k = L; ekle(k); }
static void atla(int L) { Komut k{Op::atla}; k.et[0] = L; ekle(k); }
static void dal(Isl c, int L1, int L2) {
    if (c.sabit()) { atla(c.s ? L1 : L2); return; }
    Komut k{Op::dal}; k.a = {c}; k.et[0] = L1; k.et[1] = L2; ekle(k);
}
static Isl uret(Op op, IT tip, std::vector<Isl> a, IT sonuc) {   /* h = op.tip a... */
    Komut k{op}; k.tip = tip; k.a = a; k.h = gecici(sonuc);
    return Isl::Y(ekle(k).h);
}
static Isl cerceve(int64_t o) { Komut k{Op::cerceve}; k.k = o; k.h = gecici(IT::ptr); return Isl::Y(ekle(k).h); }
static Isl global(int64_t adres, const char *ad) { Komut k{Op::global}; k.k = adres; k.ad = ad; k.h = gecici(IT::ptr); return Isl::Y(ekle(k).h); }
static Isl ptr_topla(Isl p, int64_t n) { return n ? uret(Op::topla, IT::ptr, {p, Isl::S(n)}, IT::ptr) : p; }
static void kopya(int h, Isl v) {
    if (!v.sabit() && !F->dogrusal.empty() && F->dogrusal.back().h == v.r && !F->yz[v.r].degisken) {
        F->dogrusal.back().h = h;              /* "t5 = a + b; x = t5" yerine "x = a + b" */
        return;
    }
    Komut k{Op::kopya}; k.a = {v}; k.h = h; ekle(k);
}
```

`uret`, bir işlemi yeni bir geçici yazmaca (`t1`, `t2`, ...) yazan komutu ekleyip o yazmacı döndürüyor. Bütün ifade indirgemesi bunun üzerine kurulu: bir ifadenin değeri ya bir sabit ya da bir yazmaç (`Isl`). `dal`, koşul derleme zamanında biliniyorsa doğrudan `atla`'ya dönüşüyor; `while (1)` bu yüzden hiç karşılaştırma üretmiyor.

`kopya` küçük bir iyileştirme yapıyor: `x = a + b` önce `t5 = topla a, b` ve `x = t5` diye iki komut olacakken, son eklenen komutun hedefi `t5` ise o komutun hedefi doğrudan `x` yapılıyor. Bu yalnızca `t5`'in yeni üretilmiş ve başka hiçbir yerde kullanılmamış bir geçici olduğu durumda güvenli; `degisken` bayrağı taşıyan yazmaçlar (kaynak koddaki değişkenler ve birden çok yerde atanan geçiciler) hiç yeniden hedeflenmiyor.

## 2. Yazmaca yükseltme

Ders 15.19'daki yorumlayıcıda her yerel değişken çerçevede bir adres, her okuma bir bellek erişimiydi. IR'da yerellerin çoğu **yazmaçta** yaşıyor. Hangilerinin yaşayabileceğine fonksiyon indirgenmeden önce karar veriliyor:

```cpp
/* ---- yazmaca yukseltme: adresi hic alinmayan skaler yereller bellekte durmak zorunda degil ---- */
static void adresi_alinanlar(Dugum *d, std::set<Sembol *> &s) {
    for (; d; d = d->sonraki) {
        if (d->tur == D_ADRES && d->a->tur == D_AD) s.insert(d->a->sembol);
        for (Dugum *c : {d->a, d->b, d->c, d->d, d->ilk_deger}) if (c) adresi_alinanlar(c, s);
    }
}
static void yerelleri_topla(Dugum *d, std::vector<Sembol *> &v) {
    for (; d; d = d->sonraki) {
        if (d->tur == D_YEREL) v.push_back(d->sembol);
        if (d->tur != D_YEREL) for (Dugum *c : {d->a, d->b, d->c, d->d}) if (c) yerelleri_topla(c, v);
    }
}

static std::unique_ptr<Fonksiyon> fonksiyon_indir(Sembol *s) {
    auto f = std::make_unique<Fonksiyon>();
    F = f.get(); f->s = s;
    f->cerceve_boyu = s->govde->cerceve_boyu;
    yazmaci.clear(); durum_etiketi.clear();
    etiket_sayisi = gecici_sayisi = 0;
    std::set<Sembol *> alinan;
    adresi_alinanlar(s->govde->a, alinan);
    std::map<std::string, int> adlar;
    auto yukselt = [&](Sembol *x) {
        if (!skaler_mi(x->tip) || alinan.count(x)) return false;
        int n = ++adlar[x->ad];
        yazmaci[x] = f->yeni_yazmac(n == 1 ? x->ad : std::string(x->ad) + "_" + std::to_string(n), ir_tipi(x->tip), true);
        return true;
    };
    int no = s->tip->taban->tur == TP_STRUCT;   /* gizli parametre 0'inci arguman */
    for (Param *p = s->tip->paramlar; p; p = p->sonraki, no++) {
        if (yukselt(p->sembol)) { Komut k{Op::param}; k.k = no; k.tip = ir_tipi(p->tip); k.h = yazmaci[p->sembol]; ekle(k); continue; }
        Isl a = uret(Op::param, ir_tipi(p->tip), {}, ir_tipi(p->tip));   /* bellekte kalan parametre */
        F->dogrusal.back().k = no;
        Isl yer_ = cerceve(p->ofset);
        if (p->tip->tur == TP_STRUCT) { Komut c{Op::blokkopya}; c.a = {yer_, a}; c.k = p->tip->boyut; ekle(c); }
        else { Komut c{Op::sakla}; c.tip = ir_tipi(p->tip); c.a = {yer_, a}; ekle(c); }
    }
    std::vector<Sembol *> yereller;
    yerelleri_topla(s->govde->a, yereller);
    for (Sembol *x : yereller) yukselt(x);
    deyim(s->govde->a);
    bool bellek_var = false;
    for (auto &k : f->dogrusal) bellek_var |= k.op == Op::cerceve;
    if (!bellek_var) f->cerceve_boyu = 0;   /* butun yereller yazmaclarda */
    Komut son{Op::don}; son.a = {Isl::S(0)};   /* sondan dusen fonksiyon 0 dondurur */
    ekle(son);
    return f;
}

Program ir_uret() {
    Program p;
    for (int j = 0; j < fonksiyon_sayisi; j++) {
        Sembol *s = fonksiyonlar[j];
        p.fonk.push_back(s->govde ? fonksiyon_indir(s) : nullptr);
    }
    return p;
}
```

Kural basit: bir yerel **skaler** (char, int, unsigned, long ya da işaretçi) ve **adresi hiç alınmıyorsa** yazmaca yükseltilebilir. Adresi alınan bir değişken (`&x`) bir işaretçi üzerinden değiştirilebilir; o zaman değerinin tek kopyası bellekte olmalı. Diziler ve struct'lar zaten adresleriyle kullanılıyor. Yükseltilen parametreler `x = param i` ile, bellekte kalanlar `param` ve ardından `sakla` ile alınıyor. Aynı adda iki yerel (farklı kapsamlarda iki `i`) ayrı yazmaç oluyor: `i` ve `i_2`.

Bu, LLVM'in `mem2reg` geçişinin yaptığının sadeleştirilmiş hali. Clang `-O0`'da her yereli `alloca` ile belleğe koyar (Ders 16.1); `mem2reg` sonra adresi yalnızca yükleme ve saklamada kullanılan `alloca`'ları yazmaca çevirir. Bizim indirgememiz bu kararı AST'de, adres alma işlecine bakarak veriyor.

## 3. Yerler: lvalue'lar

Atama, bileşik atama ve `++` hep bir **yer**e yazıyor. Yer ya bir yazmaç (yükseltilmiş değişken) ya da bir bellek adresi:

```cpp
/* ---- yer: bir lvalue ya bir yazmac ya da bir bellek adresi ---- */
struct Yer { int r = -1; Isl adr; IT tip; };
static Isl deger(Dugum *d);
static Isl adres(Dugum *d);

static Yer yer(Dugum *d) {
    Yer y; y.tip = ir_tipi(d->tip);
    if (d->tur == D_AD && yazmaci.count(d->sembol)) y.r = yazmaci[d->sembol];
    else y.adr = adres(d);
    return y;
}
static Isl oku(const Yer &y) { return y.r >= 0 ? Isl::Y(y.r) : uret(Op::yukle, y.tip, {y.adr}, y.tip); }
static void yaz(const Yer &y, Isl v) {
    if (y.r >= 0) { kopya(y.r, v); return; }
    Komut k{Op::sakla}; k.tip = y.tip; k.a = {y.adr, v}; ekle(k);
}

static Isl adres(Dugum *d) {
    switch (d->tur) {
    case D_AD: {
        Sembol *s = d->sembol;
        if (s->yerel) return cerceve(s->ofset + d->deger);
        const char *ad = s->ad;
        if (d->deger) { char t[256]; snprintf(t, sizeof t, "%s+%lld", s->ad, (long long)d->deger); ad = arena_kopya(t, (int)strlen(t)); }
        return global(s->ofset + d->deger, ad);
    }
    case D_ICERIK: return deger(d->a);
    case D_UYE: return ptr_topla(deger(d->a), d->uye->ofset);
    case D_DIZGI: {                             /* adi, icerigi: @"%d\n" */
        std::string m = "\"";
        for (int j = 0; j < d->uzunluk && j < 16; j++) {
            char c = d->metin[j];
            if (c == '\n') m += "\\n"; else if (c == '"' || c == '\\') { m += '\\'; m += c; } else m += c;
        }
        m += d->uzunluk > 16 ? "...\"" : "\"";
        return global(d->deger, arena_kopya(m.c_str(), (int)m.size()));
    }
    default: return deger(d);                   /* struct donduren cagri, struct atamasi */
    }
}

static bool zaten_kanonik(Tip *kaynak, Tip *hedef) {   /* bytecode.cpp'dekiyle ayni */
    if (hedef->tur == TP_LONG || hedef->tur == TP_ISARETCI) return true;
    if (hedef->tur == TP_INT) return kaynak->tur == TP_CHAR || kaynak->tur == TP_INT;
    if (hedef->tur == TP_UNSIGNED) return kaynak->tur == TP_UNSIGNED;
    return kaynak->tur == TP_CHAR;
}
static Isl donustur_(Isl v, Tip *kaynak, Tip *hedef) {
    if (zaten_kanonik(kaynak, hedef)) return v;
    if (v.sabit()) return Isl::S(donustur(v.s, hedef));
    return uret(Op::donustur, ir_tipi(hedef), {v}, ir_tipi(hedef));
}
```

`oku` bir yazmaç yerini doğrudan döndürüyor (hiç komut yok), bellek yerini `yukle` ile okuyor. `yaz` ya `kopya` ya `sakla` üretiyor. `adres` fonksiyonu Ders 15.19'daki yorumlayıcının `adres`'inin birebir karşılığı: global bir değişken `global @ad`, bellekteki bir yerel `cerceve ofset`, `*p` p'nin değeri, `s.alan` s'nin adresi artı alanın ofseti.

## 4. İfadeler

```cpp
/* ---- ifadeler ---- */
static Isl deger(Dugum *d) {
    switch (d->tur) {
    case D_SAYI: return Isl::S(d->deger);
    case D_AD: case D_ICERIK: case D_UYE: case D_DIZGI: return adres(d);   /* struct ve diziler: adres */
    case D_YUKLE: return oku(yer(d->a));
    case D_CURUME: case D_ADRES: return adres(d->a);
    case D_DONUSUM: {
        Isl v = deger(d->a);
        return d->tip->tur == TP_VOID ? Isl::S(0) : donustur_(v, d->a->tip, d->tip);
    }
    case D_IKILI: {
        Isl x = deger(d->a), y = deger(d->b);
        Op op = islem_op(d->islec);
        IT t = ir_tipi(d->a->tip);
        IT sonuc = karsilastirma_mi(op) ? IT::i32 : ir_tipi(d->tip);   /* p - q: ptr islenenler, i64 sonuc */
        if (sonuc != t && !karsilastirma_mi(op) && !(t == IT::ptr && sonuc == IT::i64)) { fprintf(stderr, "indir: tip uyusmazligi\n"); exit(1); }
        return uret(op, t, {x, y}, sonuc);
    }
    case D_TEKLI: {
        Isl v = deger(d->a);
        if (d->islec == P_UNLEM) return uret(Op::degil, ir_tipi(d->a->tip), {v}, IT::i32);
        return uret(d->islec == P_EKSI ? Op::neg : Op::tumle, ir_tipi(d->tip), {v}, ir_tipi(d->tip));
    }
    case D_ATAMA: {
        Yer y = yer(d->a);
        if (d->tip->tur == TP_STRUCT) {
            Isl k = deger(d->b);
            Komut c{Op::blokkopya}; c.a = {y.adr, k}; c.k = d->tip->boyut; ekle(c);
            return y.adr;
        }
        Isl v = deger(d->b);
        yaz(y, v);
        return y.r >= 0 ? Isl::Y(y.r) : v;
    }
    case D_BILESIK: {                           /* a op= b: yorumla.cpp'deki sirayla */
        Yer y = yer(d->a);
        Isl eski = oku(y), b = deger(d->b), yeni;
        if (d->islem_tipi->tur == TP_ISARETCI)
            yeni = uret(d->islec == P_ARTI ? Op::topla : Op::cikar, IT::ptr, {eski, b}, IT::ptr);
        else {
            IT t = ir_tipi(d->islem_tipi);
            yeni = uret(islem_op(d->islec), t, {donustur_(eski, d->tip, d->islem_tipi), b}, t);
            yeni = donustur_(yeni, d->islem_tipi, d->tip);
        }
        yaz(y, yeni);
        return y.r >= 0 ? Isl::Y(y.r) : yeni;
    }
    case D_ONEK: case D_SONEK: {
        Yer y = yer(d->a);
        Isl eski = oku(y);
        if (d->tur == D_SONEK && y.r >= 0) {     /* eski deger, degisken degismeden once saklanmali */
            int t = gecici(y.tip);
            Komut k{Op::kopya}; k.a = {eski}; k.h = t; ekle(k);
            eski = Isl::Y(t);
        }
        int64_t adim = d->tip->tur == TP_ISARETCI ? d->tip->taban->boyut : 1;
        Isl yeni = uret(d->islec == P_ARTIARTI ? Op::topla : Op::cikar, y.tip, {eski, Isl::S(adim)}, y.tip);
        yaz(y, yeni);
        if (d->tur == D_ONEK) return y.r >= 0 ? Isl::Y(y.r) : yeni;
        return eski;
    }
    case D_MANTIK_VE: case D_MANTIK_VEYA: {     /* deger gereken yerde: 1 ya da 0'i bir degiskene yaz */
        int t = gecici(IT::i32, true), L1 = yeni_etiket(), L2 = yeni_etiket(), L3 = yeni_etiket();
        kosul(d, L1, L2);
        etiket(L1); kopya(t, Isl::S(1)); atla(L3);
        etiket(L2); kopya(t, Isl::S(0));
        etiket(L3);
        return Isl::Y(t);
    }
    case D_KOSUL: {
        int L1 = yeni_etiket(), L2 = yeni_etiket(), L3 = yeni_etiket();
        bool bos = d->tip->tur == TP_VOID;
        int t = bos ? -1 : gecici(ir_tipi(d->tip), true);
        kosul(d->a, L1, L2);
        etiket(L1); { Isl v = deger(d->b); if (!bos) kopya(t, v); } atla(L3);
        etiket(L2); { Isl v = deger(d->c); if (!bos) kopya(t, v); }
        etiket(L3);
        return bos ? Isl::S(0) : Isl::Y(t);
    }
    case D_VIRGUL: deger(d->a); return deger(d->b);
    case D_CAGRI: {
        Komut k{Op::cagir}; k.f = d->sembol;
        if (d->tip->tur == TP_STRUCT) k.a.push_back(cerceve(d->gecici));   /* gizli ilk arguman: donus yeri */
        for (Dugum *a = d->b; a; a = a->sonraki) k.a.push_back(deger(a));
        bool bos = d->tip->tur == TP_VOID;
        if (!bos) k.h = gecici(ir_tipi(d->tip));
        ekle(k);
        return bos ? Isl::S(0) : Isl::Y(k.h);
    }
    default:
        fprintf(stderr, "indir: beklenmeyen dugum %s\n", DUGUM_ADLARI[d->tur]);
        exit(1);
    }
}
```

Çoğu dal birkaç satır: işlenenleri indirge, bir komut üret. Ayrıntıların çoğu Faz 15'teki tip sisteminden geliyor:

- **Tipler.** `topla.i32`'deki tip işlemin yapıldığı tip, yani Ders 15.15'teki olağan aritmetik dönüşümlerden sonra işlenenlerin ortak tipi. Karşılaştırmaların sonucu her zaman `i32` (C'de `int`). İşaretçi farkı (`p - q`) `ptr` işlenenlerle yapılıp `i64` sonuç veriyor.
- **Dönüşümler.** Sema'nın eklediği `DONUSUM` düğümleri, değer zaten hedef tipte kanonikse (Ders 15.16'daki `zaten_kanonik`) hiçbir komut üretmiyor. `int`'ten `long`'a genişletme bu yüzden bedava: `int` değerleri IR'da zaten işaret genişletilmiş 64 bit tutuluyor.
- **Son ek `++`'nın tuzağı.** `x++`'nın değeri `x`'in eski değeri. `x` bir yazmaçsa, `oku` doğrudan `x`'i döndürür; ardından `x = x + 1` yazılınca o "eski değer" de değişmiş olur. Bu yüzden son ekte eski değer önce yeni bir geçiciye kopyalanıyor (`t6 = i; i = topla t6, 1`). Bu kopya, sonucu kullanılmayan `i++`'larda gereksiz; Ders 16.9'daki kopya yayma ve 16.13'teki ölü kod eliminasyonu onu siliyor.

## 5. Kısa devre: dallanan kod

C'nin `&&` ve `||` işleçleri kısa devre yapar: `a > 0 && b < 10`'da `a > 0` yanlışsa `b < 10` hiç hesaplanmaz. Ders 15.20'de bytecode bunu 0/1 değeri üretip sonra dallanarak yapıyordu. Değer gerekmeyen yerde (bir `if`'in ya da döngünün koşulunda) bu israf: Dragon Book'un "dallanan kod" (jumping code) tekniği koşulu doğrudan iki hedefe dallanan komutlara çeviriyor:

```cpp
/* ---- kosullar: deger uretmeden dallanan kod (Dragon Book 6.6) ---- */
static void kosul(Dugum *d, int dogru, int yanlis) {
    if (d->tur == D_MANTIK_VE) {
        int L = yeni_etiket();
        kosul(d->a, L, yanlis); etiket(L); kosul(d->b, dogru, yanlis);
    } else if (d->tur == D_MANTIK_VEYA) {
        int L = yeni_etiket();
        kosul(d->a, dogru, L); etiket(L); kosul(d->b, dogru, yanlis);
    } else if (d->tur == D_TEKLI && d->islec == P_UNLEM) {
        kosul(d->a, yanlis, dogru);
    } else dal(deger(d), dogru, yanlis);
}
```

`kosul(d, dogru, yanlis)`, `d` doğruysa `dogru`'ya, yanlışsa `yanlis`'a giden kod üretir. `a && b` için: `a`'yı ara bir etikete (`L`) ya da doğrudan `yanlis`'a dallandır, `L`'de `b`'yi iki hedefe dallandır. `!a` için hedefleri yer değiştir; hiç komut yok.

Değerin gerçekten gerektiği yerde (`int u = a < b || *p == 0;`) aynı `kosul` iki etikete dallanıyor ve iki etikette bir geçici değişkene 1 ve 0 yazılıyor (`D_MANTIK_VE` dalı). Bu geçici `degisken` olarak işaretli, çünkü iki yerde atanıyor; Ders 16.8'de SSA'ya geçerken bir φ-fonksiyonuna dönüşecek. `?:` da aynı yapıda.

## 6. Deyimler

```cpp
/* ---- deyimler ---- */
struct Hedefler { int kir, devam; };
static std::vector<Hedefler> donguler;        /* break ve continue'nun gidecegi etiketler */
static std::map<Dugum *, int> durum_etiketi;  /* case ve default dugumlerinin etiketleri */

static void deyim(Dugum *d) {
    switch (d->tur) {
    case D_BLOK: for (Dugum *x = d->a; x; x = x->sonraki) deyim(x); break;
    case D_YEREL:
        if (!d->ilk_deger) break;
        if (d->ilk_deger->tur == D_BLOK) {
            Komut k{Op::sifirla}; k.a = {cerceve(d->sembol->ofset)}; k.k = d->tip->boyut; ekle(k);
            for (Dugum *x = d->ilk_deger->a; x; x = x->sonraki) deger(x);
        } else deger(d->ilk_deger);
        break;
    case D_IFADE_DEYIMI: deger(d->a); break;
    case D_BOS: break;
    case D_EGER: {
        int L1 = yeni_etiket(), L2 = yeni_etiket(), L3 = d->c ? yeni_etiket() : L2;
        kosul(d->a, L1, L2);
        etiket(L1); deyim(d->b);
        if (d->c) { atla(L3); etiket(L2); deyim(d->c); }
        etiket(L3);
        break;
    }
    case D_IKEN: {
        int bas = yeni_etiket(), govde = yeni_etiket(), son = yeni_etiket();
        etiket(bas); kosul(d->a, govde, son);
        etiket(govde);
        donguler.push_back({son, bas}); deyim(d->b); donguler.pop_back();
        atla(bas);
        etiket(son);
        break;
    }
    case D_YAP: {
        int govde = yeni_etiket(), kos = yeni_etiket(), son = yeni_etiket();
        etiket(govde);
        donguler.push_back({son, kos}); deyim(d->b); donguler.pop_back();
        etiket(kos); kosul(d->a, govde, son);
        etiket(son);
        break;
    }
    case D_ICIN: {
        if (d->a) deyim(d->a);
        int bas = yeni_etiket(), govde = yeni_etiket(), adim = yeni_etiket(), son = yeni_etiket();
        etiket(bas);
        if (d->b) kosul(d->b, govde, son);
        etiket(govde);
        donguler.push_back({son, adim}); deyim(d->d); donguler.pop_back();
        etiket(adim);
        if (d->c) deger(d->c);
        atla(bas);
        etiket(son);
        break;
    }
    case D_DON: {
        Komut k{Op::don};
        if (d->a) {
            Isl v = deger(d->a);
            if (d->a->tip->tur == TP_STRUCT) {   /* gizli parametredeki adrese kopyala */
                Isl h = uret(Op::param, IT::ptr, {}, IT::ptr);
                F->dogrusal.back().k = 0;
                Komut c{Op::blokkopya}; c.a = {h, v}; c.k = d->a->tip->boyut; ekle(c);
                v = h;
            }
            k.a = {v};
        } else k.a = {Isl::S(0)};
        ekle(k);
        break;
    }
    case D_KIR: atla(donguler.back().kir); break;
    case D_DEVAM: {
        for (int j = (int)donguler.size() - 1; j >= 0; j--)   /* switch icindeki continue, dongunun */
            if (donguler[j].devam >= 0) { atla(donguler[j].devam); break; }
        break;
    }
    case D_SECIM: {                             /* karsilastirma zinciri, sonra govde */
        Isl v = deger(d->a);
        IT t = ir_tipi(d->a->tip);
        int son = yeni_etiket(), varsayilan = son;
        for (Dugum *x = d->b->a; x; x = x->sonraki) {
            if (x->tur == D_DURUM) {
                int L = durum_etiketi[x] = yeni_etiket(), sonraki = yeni_etiket();
                dal(uret(Op::esit, t, {v, Isl::S(x->deger)}, IT::i32), L, sonraki);
                etiket(sonraki);
            } else if (x->tur == D_VARSAYILAN) varsayilan = durum_etiketi[x] = yeni_etiket();
        }
        atla(varsayilan);
        donguler.push_back({son, -1});
        for (Dugum *x = d->b->a; x; x = x->sonraki) deyim(x);
        donguler.pop_back();
        etiket(son);
        break;
    }
    case D_DURUM: case D_VARSAYILAN: etiket(durum_etiketi[d]); break;
    default:
        fprintf(stderr, "indir: beklenmeyen deyim %s\n", DUGUM_ADLARI[d->tur]);
        exit(1);
    }
}
```

Döngülerin hepsi aynı kalıpta: başa bir etiket, koşul, gövde, geri atlama, sona bir etiket. `break` ve `continue` için bir hedef yığını tutuluyor; `switch` da yığına `devam`'ı -1 olan bir giriş koyuyor, böylece `switch` içindeki `continue` dıştaki döngünün adımına gidiyor.

**`switch`.** Ders 15.20'de `SECIM` komutu bir tablo kullanıyordu. IR'da `switch` bir **karşılaştırma zincirine** iniyor: her `case` için bir `esit` ve bir `dal`, en sonda `default`'a (ya da sona) bir `atla`. Ardından gövde olduğu gibi yazılıyor; `case` etiketleri gövdenin içinde etiket komutları olarak duruyor, düşme (fall-through) böylece kendiliğinden doğru. Gerçek derleyiciler yoğun `case` değerleri için atlama tablosu, seyrek değerler için ikili arama ağacı üretir; LLVM IR'da bunun için ayrı bir `switch` komutu var ve seçim arka yüze bırakılıyor.

## 7. Çıktı

```text
$ ./minic -ir -f=ornek ornekler/f16/indirge.c
fonk ornek(a, b, p)  [cerceve 48 bayt]
    a = param 0
    b = param 1
    p = param 2
    t1 = carp.i32 b, 2
    k = topla.i32 a, t1
    t3 = buyuk.i32 a, 0
    dal t3, L2, L1
L2:
    t4 = kucuk.i32 b, 10
    dal t4, L0, L1
L0:
    k = topla.i32 k, 1
L1:
    t7 = kucuk.i32 a, b
    dal t7, L3, L6
L6:
    t8 = yukle.i32 [p]
    t9 = esit.i32 t8, 0
    dal t9, L3, L4
L3:
    t6 = 1
    atla L5
L4:
    t6 = 0
L5:
    u = t6
    t11 = buyuk.i32 a, b
    dal t11, L7, L8
L7:
    t10 = a
    atla L9
L8:
    t10 = b
L9:
    m = t10
    t12 = cerceve 36
    sakla.i32 [t12], k
    t13 = cerceve 36
    t14 = topla.ptr t13, 4
    sakla.i32 [t14], m
    t15 = carp.i64 a, 4
    t16 = topla.ptr p, t15
    t17 = yukle.i32 [t16]
    t18 = topla.i32 t17, 1
    sakla.i32 [t16], t18
    t19 = cerceve 36
    t20 = yukle.i32 [t19]
    t21 = cerceve 36
    t22 = topla.ptr t21, 4
    t23 = yukle.i32 [t22]
    t24 = topla.i32 t20, t23
    t25 = cagir kare(t24)
    t26 = topla.i32 t25, u
    don t26
    don 0
```

Kaynağı satır satır izleyelim:

- `int k = a + b * 2;` iki komut: `t1 = carp`, `k = topla` (yeniden hedefleme sayesinde `k`'ye doğrudan).
- `if (a > 0 && b < 10)` dallanan kod: `L2` ara etiket, `L0` "doğru", `L1` "yanlış". Hiçbir 0/1 değeri üretilmedi.
- `int u = a < b || *p == 0;` değer gereken kısa devre: `L3`'te `t6 = 1`, `L4`'te `t6 = 0`, `L5`'te `u = t6`. `*p`, `p` bir yazmaç olduğu için doğrudan `yukle [p]`.
- `?:` aynı kalıpta `t10`'a.
- `struct nokta n` adresi alınmasa da skaler değil: çerçevede (ofset 36) kaldı, alanlarına `cerceve 36` ve `+ 4` ile erişiliyor.
- `p[a]++` bellekte bir son ek: eski değer `t17` zaten bir geçici, ek kopya gerekmedi. Değeri kullanılmıyor.
- `n.x + n.y` için çerçeve adresi iki kez daha hesaplanıyor. İndirgeme yerel ve unutkan: her ifade kendi komutlarını üretiyor. Fazlalıkları temizlemek Ders 16.10 ve 16.14'ün işi.

## 8. IR yorumlayıcısı

Bir optimizasyonun doğru olduğunu nasıl anlarız? Bu fazın cevabı Faz 15'tekiyle aynı: **çalıştırıp Clang'la karşılaştırmak**. Bunun için IR'ı doğrudan çalıştıran bir yorumlayıcı yazdık. Ders 16.3'ten sonraki CFG biçimini çalıştırıyor (doğrusal kodda etiketler yerine bloklar):

```cpp
/* ir_yorumla.cpp: CFG bicimindeki IR'i calistiran yorumlayici. Her optimizasyonun programin
   anlamini degistirmedigini sinamak ve calisan komutlari saymak icin (Ders 16.2 ve sonrasi). */
#include <pthread.h>
#include <cstdio>
#include <cstring>
#include "ir.h"

IrSayac ir_sayac;
static Program *P;
static int64_t fp, sp;
static int derinlik;
enum { YIGIN_SONU = BELLEK_BOYU / 2, AZAMI_DERINLIK = 100000 };

static int64_t calistir(Fonksiyon &f, const int64_t *arg) {
    std::vector<int64_t> r(f.yz.size(), 0);     /* tanimsiz yazmaclar 0 okunur */
    int64_t eski_fp = fp, eski_sp = sp;
    fp = (sp + 15) & ~(int64_t)15;
    if (fp + f.cerceve_boyu > YIGIN_SONU || derinlik == AZAMI_DERINLIK)
        bellek_hata("yigin tasmasi ('%s' cagrilirken, derinlik %d)", f.s->ad, derinlik);
    sp = fp + f.cerceve_boyu;
    derinlik++;
    Blok *b = f.giris(), *onceki = nullptr;
    std::vector<int64_t> phi_degeri;
    auto V = [&](const Isl &i) { return i.sabit() ? i.s : r[i.r]; };
    for (;;) {
        /* phi'ler blogun girisinde, hepsi ayni anda: once tum degerleri oku, sonra yaz */
        size_t j = 0;
        phi_degeri.clear();
        for (; j < b->k.size() && b->k[j].op == Op::phi; j++) {
            Komut &k = b->k[j];
            size_t i = 0;
            while (k.b[i] != onceki) i++;
            phi_degeri.push_back(V(k.a[i]));
        }
        for (size_t i = 0; i < phi_degeri.size(); i++) r[b->k[i].h] = phi_degeri[i];
        ir_sayac.komut += j; ir_sayac.op[(int)Op::phi] += j;
        for (; j < b->k.size(); j++) {
            Komut &k = b->k[j];
            ir_sayac.komut++; ir_sayac.op[(int)k.op]++;
            switch (k.op) {
            case Op::kopya: r[k.h] = V(k.a[0]); break;
            case Op::param: r[k.h] = arg[k.k]; break;
            case Op::global: r[k.h] = k.k; break;
            case Op::cerceve: r[k.h] = fp + k.k; break;
            case Op::topla: case Op::cikar: case Op::carp: case Op::bol: case Op::mod: case Op::ve: case Op::veya:
            case Op::xveya: case Op::sola: case Op::saga: case Op::esit: case Op::esitd: case Op::kucuk: case Op::ke:
            case Op::buyuk: case Op::be: {
                bool sb;
                r[k.h] = aritmetik(op_islec(k.op), V(k.a[0]), V(k.a[1]), c_tipi(k.tip), &sb);
                if (sb) bellek_hata("sifira bolme ('%s' icinde)", f.s->ad);
                break;
            }
            case Op::neg: r[k.h] = donustur((int64_t)(0 - (uint64_t)V(k.a[0])), c_tipi(k.tip)); break;
            case Op::tumle: r[k.h] = donustur(~V(k.a[0]), c_tipi(k.tip)); break;
            case Op::degil: r[k.h] = !V(k.a[0]); break;
            case Op::donustur: r[k.h] = donustur(V(k.a[0]), c_tipi(k.tip)); break;
            case Op::yukle: r[k.h] = bellek_oku(V(k.a[0]), c_tipi(k.tip)); break;
            case Op::sakla: bellek_yaz(V(k.a[0]), c_tipi(k.tip), V(k.a[1])); break;
            case Op::blokkopya: {
                int64_t h = V(k.a[0]), s = V(k.a[1]);
                adres_denetle(h, (int)k.k); adres_denetle(s, (int)k.k);
                memmove(bellek + h, bellek + s, k.k);
                break;
            }
            case Op::sifirla: adres_denetle(V(k.a[0]), (int)k.k); memset(bellek + V(k.a[0]), 0, k.k); break;
            case Op::cagir: {
                int64_t a[64];
                for (size_t i = 0; i < k.a.size(); i++) a[i] = V(k.a[i]);
                int64_t v = k.f->tur == SM_YERLESIK ? yerlesik_cagir(k.f->no, a, (int)k.a.size())
                                                     : calistir(*P->fonk[k.f->no], a);
                if (k.h >= 0) r[k.h] = v;
                break;
            }
            case Op::atla: onceki = b; b = k.b[0]; goto sonraki_blok;
            case Op::dal: onceki = b; b = V(k.a[0]) ? k.b[0] : k.b[1]; goto sonraki_blok;
            case Op::don: {
                int64_t v = k.a.empty() ? 0 : V(k.a[0]);
                fp = eski_fp; sp = eski_sp; derinlik--;
                return v;
            }
            default: bellek_hata("IR yorumlayici: beklenmeyen komut %s", OP_ADLARI[(int)k.op]);
            }
        }
        bellek_hata("IR yorumlayici: B%d sonlandiricisiz bitti", b->no);
    sonraki_blok:;
    }
}

static int sonuc;
static void *is(void *) {
    sp = (veri_sonu + 15) & ~(int64_t)15;
    fp = sp;
    sonuc = (int)calistir(*P->fonk[ana_fonksiyon->no], nullptr);
    return nullptr;
}

int ir_calistir(Program &p) {
    P = &p;
    pthread_attr_t a;
    pthread_attr_init(&a);
    pthread_attr_setstacksize(&a, (size_t)1 << 30);
    pthread_t t;
    if (pthread_create(&t, &a, is, nullptr)) is(nullptr);
    else pthread_join(t, nullptr);
    return sonuc;
}
```

Birkaç noktası var:

- **Bellek ve aritmetik ortak.** `yukle` ve `sakla` Faz 15'in `bellek_oku`/`bellek_yaz`'ını, aritmetik `aritmetik()`'i çağırıyor. Ağaç yorumlayıcısı, sanal makine ve IR yorumlayıcısı aynı bellek modelinde aynı aritmetiği yapıyor; farklı sonuç veriyorlarsa hata indirgemede ya da optimizasyondadır.
- **Tanımsız yazmaçlar 0 okunur.** İlk değeri verilmemiş bir yerel C'de tanımsız davranış; IR yorumlayıcısı onu 0 sayıyor. Ders 16.8'deki SSA dönüşümü de tanımı olmayan bir değişkeni 0 sabitiyle değiştiriyor; ikisi tutarlı.
- **φ'ler paralel.** Bir blokta birden çok φ varsa hepsi bloğa girerken aynı anda değer alır: önce bütün değerler okunuyor, sonra yazılıyor. Ders 16.9'daki "takas problemi" bu kuralın sıralı kopyalarla bozulmasından doğuyor.
- **Sayaç.** Her çalışan komut sayılıyor (`-sayac`). Bu fazın ölçüsü saniye değil **çalışan IR komutu sayısı**: yorumlayıcının hızı makinenin o anki durumuna göre değişebiliyor, komut sayısı değişmiyor.

Örnek:

```text
$ ./minic -calistir ornekler/f16/indirge.c
65 6
$ clang -o indirge ornekler/f16/indirge.c && ./indirge
65 6
```

`test.sh`'ye dördüncü bir kip eklendi: `ir`, yani `-calistir`. Faz 15'in sekiz test programı (Ders 2.13'ün sağlık hesaplayıcısı dahil) dört kipte de Clang'la aynı çıktıyı veriyor:

```text
$ ./test.sh
8 test gecti, 0 test kaldi
```

Faz 15'teki rastgele program üreteci `fuzz.py` de genişletildi: `dalli` seçeneğiyle iç içe `if`/`else` ve sınırlı `for` döngüleri de üretiyor, ek bayraklarla MiniC'yi istenen kiplerde çalıştırıyor. 100 rastgele programda IR yorumlayıcısı ile Clang arasında fark yok:

```text
$ python3 fuzz.py 100 dalli "-calistir"
100 rastgele program, 0 fark
```

---

## Alıştırmalar

**1** – `if (!(a > 0 && b < 10)) k = 0;` için `-ir` çıktısını önce kağıtta tahmin et, sonra karşılaştır. `!` için kaç komut üretildi?

**2** – `int f(int x) { int *p = &x; *p = 5; return x; }` için `-ir` çıktısında `x` nerede yaşıyor? `&x` satırını silince ne değişir?

**3** – `switch` için karşılaştırma zinciri, `case` sayısı *n* iken en kötü durumda kaç karşılaştırma yapar? Bir atlama tablosu kaç? 1, 2, 3, ..., 100 gibi yoğun değerler ve 1, 1000, 1000000 gibi seyrek değerler için hangisi daha iyi?

**4** – `kopya`'daki yeniden hedefleme iyileştirmesinin neden `degisken` yazmaçlarda yapılmadığını `int u = a && b;` üzerinde göster: bu kısıt olmasaydı ne bozulurdu?

<details>
<summary>Cevaplar</summary>

**1** – `!` için hiç komut üretilmez: `kosul` hedefleri yer değiştirip `&&`'yi indirger. `a > 0` yanlışsa doğrudan `k = 0`'a, doğruysa `b < 10`'a; `b < 10` doğruysa `if`'in sonuna, yanlışsa `k = 0`'a.

**2** – `x` adresi alındığı için yükseltilmez: `param 0`, `cerceve` ve `sakla` ile çerçeveye yazılır, `*p = 5` bir `sakla`, `return x` bir `yukle`. `&x` silinince `x` bir yazmaç olur: `x = param 0` ve `don x`.

**3** – Zincir *n* karşılaştırma yapar (son `case`'e ya da `default`'a kadar). Atlama tablosu bir sınır denetimi ve bir dolaylı atlama: sabit süre. Yoğun değerlerde tablo açıkça iyi. Seyrek değerlerde tablo 1.000.000 girişlik olurdu; ikili arama log₂ *n* karşılaştırma yapar. Clang ve GCC ikisini karıştırır: yoğun kümeler için tablolar, aralarında ikili arama.

**4** – `a && b`'nin değeri bir geçiciye iki yerde yazılıyor: `L1: t = 1; atla L3` ve `L2: t = 0`, ardından `L3`'te `u = t`. `u = t` üretilirken son eklenen komut `L2`'deki `t = 0`. Yeniden hedefleme yapılsaydı bu komut `u = 0` olur, `u = t` kopyası hiç yazılmazdı; `L1` yolundan gelindiğinde `t = 1` olur ama `u`'ya hiç aktarılmazdı ve `u` yanlış değerle kalırdı. Yeniden hedefleme yalnızca tek bir yerde tanımlanıp hemen kullanılan geçiciler için doğru; `degisken` bayrağı "bu yazmaç birden çok yerde yazılıyor" demek.

</details>

---

## Kaynaklar

- Aho, Lam, Sethi, Ullman, *Compilers: Principles, Techniques, and Tools*, 2. baskı, Bölüm 6 ("Intermediate-Code Generation"), özellikle 6.6 ("Control Flow") ve 6.7 ("Backpatching").
- Cooper ve Torczon, *Engineering a Compiler*, 3. baskı, Bölüm 7 ("Code Shape").
- LLVM belgeleri, `mem2reg` geçişi: `llvm.org/docs/Passes.html`.

**Sıradaki ders:** Temel bloklar ve kontrol akış grafı. Doğrusal koddaki liderleri bulmak, kodu bloklara bölmek, blokları kenarlarla bağlamak ve grafı Graphviz ile çizmek.
