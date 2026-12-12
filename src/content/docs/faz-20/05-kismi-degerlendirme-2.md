---
title: "20.5 Kısmi değerlendirme 2"
description: "Kararları özelleştirmeden önce vermek: bağlama zamanı analizi (BTA) ve bölümleme, uyum (congruence) kuralı, sabit nokta hesabı; on etiketli iki seviyeli dil (sabit, sdeg, ddeg, sop, dop, lift, sif, dif, acil, ozel) ve kd'nin işaretlediği programlar; işaretlere bakarak çalışan çevrimdışı özelleştirici; tek bölümlemenin (monovaryans) bedeli: çevrimiçi 29 hesaplarken çevrimdışının (* 5 5) kodu bırakması; sonlanma: dinamik kontrol altında büyüyen statik sayaçla iki özelleştiricinin de durmaması, genelleştirme sezgisi ve genellestir işareti, sezginin mod 3 sayacında gereğinden ihtiyatlı kalması; açma stratejisinin üç kuralı ve kopyalama kuralı."
---

Ders 20.4'teki özelleştirici her kararı **özelleştirme sırasında**, değerlere bakarak veriyordu: bu `if`'in sınaması biliniyor mu, bu işlemin iki argümanı da bilinen mi, bu çağrı dinamik bir `if`'in içinde mi? Bu esnek, ama iki bedeli var. Birincisi hız: her ifade için her seferinde "bu bir değer mi, kod mu?" diye bakılıyor. İkincisi, ve bu fazın geri kalanı için asıl önemli olanı: **kendine uygulanabilirlik**. Ders 20.6'da özelleştiriciyi kendisine uygulayacağız; çevrimiçi bir özelleştiricinin kendisi özelleştirilirken, "bu bir değer mi?" sorusunun cevabı bilinmiyor (değerler dinamik), dolayısıyla soru artık programa taşınıyor ve elde edilen derleyici kararlarını yine çalışma anında vermek zorunda kalıyor. Çözüm, kararları **önceden**, yalnızca programa ve hangi girdilerin bilineceğine bakarak veren bir analiz: **bağlama zamanı analizi** (binding-time analysis, BTA). Bu analizi kullanan özelleştiriciye **çevrimdışı** (offline) deniyor.

---

## 1. Bölümleme

Bir **bölümleme** (division), her fonksiyonun her parametresine iki etiketten birini veriyor: **S** (statik: özelleştirme anında bilinecek) ya da **D** (dinamik: çalışma anında gelecek). Giriş fonksiyonunun bölümlemesi kullanıcıdan geliyor (`us` için `x` D, `n` S); geri kalanı programdan **çıkarılıyor**:

- Bir sabit S; bir parametre, bölümlemedeki etiketi.
- Bir işlem, argümanlarından biri D ise D.
- Bir `if`, sınaması ya da kollarından biri D ise D.
- Bir çağrı: argümanı D olan her parametre, çağrılan fonksiyonda D olur.

Son kural **uyum** (congruence) kuralı: bir değer bir kez dinamik olduysa ondan hesaplanan hiçbir şey statik olamaz. Kuralları uygulamak bir etiketi yalnızca S'den D'ye çevirebiliyor; tersine hiç. Bu yüzden hepsini S'den başlatıp hiçbir şey değişmeyene kadar tekrarlamak bir **sabit noktada** duruyor: Ders 6.8'deki kafes (S < D) üzerinde monoton bir fonksiyonun en küçük sabit noktası; Ders 16'daki veri akışı analizleriyle aynı şema.

Analiz bir şeyi daha hesaplıyor: her çağrının **açılacak mı özelleştirilecek mi** olduğu. Ders 20.4'teki strateji burada statik bir kural oluyor: dinamik bir `if`'in kolunda duran bir çağrı özelleştirilir. İki ince ayar var, ikisi de bu dersin ve sonrakilerin örneklerinden doğdu:

- **Bütün parametreleri statik** olan bir fonksiyona yapılan çağrı her zaman açılır (tamamen hesaplanır). Dinamik bir `if`'in içinde bile olsa: argümanları bilinen bir hesabı ertelemenin hiçbir yararı yok.
- Gövdesi (açılan çağrılarıyla birlikte) **hiçbir dinamik `if`'e ulaşmayan** bir fonksiyon her zaman açılır. Özyinelemesi tamamen statik verilerle kontrol ediliyor; özelleştirici, programın kendisi sonlandığı sürece sonlanır. Bu fonksiyonlara `dallanan[f] = 0` diyoruz.

```c
/* ---------------- baglama zamani analizi (Ders 20.5) ---------------- */
/* bt[f][i]: 1 = dinamik. sonuc[f]: govdenin sonucu dinamik mi. */
static int bt[2048][64], sonuc_bt[2048], genellestir, degisti;
static Fonk *simdiki;
static int param_no(Fonk *f, D *x) { int i = 0; for (D *p = f->param; p != NIL; p = p->d, i++) if (p->a == x) return i; return -1; }
static void dinamik_yap(int *h) { if (!*h) { *h = 1; degisti = 1; } }
/* genellestirme sezgisi: dinamik kontrol altinda bir statik parametreye aritmetikle ya da cons ile
   buyuyen bir deger gidiyorsa (sayac, biriktirici) o parametre sinirsiz cok deger alabilir: dinamik yap.
   car/cdr ve fonksiyon cagrilari, statik verinin bir parcasini secmek sayilir (sinirli). */
static int buyuyen(D *e) {
    if (e->tur != CONS || e->a == S_QUOTE) return 0;
    int p = ilkel_no(e->a);
    if (p == P_TOPLA || p == P_CIKAR || p == P_CARP || p == P_CONS) return 1;
    for (D *l = e->d; l != NIL; l = l->d) if (buyuyen(l->a)) return 1;
    return 0;
}
static int statik_fonk(int fi) { for (int i = 0; i < fonk[fi].np; i++) if (bt[fi][i]) return 0; return 1; }
/* dallanan[f]: f'nin govdesi (acilan cagrilar dahil) dinamik bir if'e ulasabiliyor mu?
   Ulasamiyorsa f'nin butun ozyinelemesi statik kontrol altindadir; acmak guvenlidir. */
static int dallanan[2048];
static int ozel_mi(int dk, int fi) { return dk && !statik_fonk(fi) && dallanan[fi]; }
static int bta_ifade(D *e, int dk) {
    if (e->tur == SEMBOL) return bt[simdiki - fonk][param_no(simdiki, e)];
    if (e->tur != CONS || e->a == S_QUOTE) return 0;
    if (e->a == S_IF) {
        int k = bta_ifade(CADR(e), dk);
        if (k) dinamik_yap(&dallanan[simdiki - fonk]);
        int a = bta_ifade(CADDR(e), dk || k), b = bta_ifade(CADDDR(e), dk || k);
        return k | a | b;
    }
    int d[64], n = 0, herhangi = 0;
    for (D *a = e->d; a != NIL; a = a->d) { d[n] = bta_ifade(a->a, dk); herhangi |= d[n]; n++; }
    if (ilkel_no(e->a) == P_GENEL) return 1;
    if (ilkel_no(e->a) >= 0) return herhangi;
    Fonk *f = fonk_bul(e->a);
    if (!f) hata("tanimsiz fonksiyon", e->a);
    int fi = (int)(f - fonk); D *a = e->d;
    for (int i = 0; i < n; i++, a = a->d) {
        if (d[i]) dinamik_yap(&bt[fi][i]);
        else if (dk && genellestir && !statik_fonk(fi) && buyuyen(a->a)) dinamik_yap(&bt[fi][i]);
    }
    if (ozel_mi(dk, fi)) { dinamik_yap(&sonuc_bt[fi]); return 1; }   /* dinamik kontrol altinda: ozellestir */
    if (dallanan[fi]) dinamik_yap(&dallanan[simdiki - fonk]);         /* acilan cagri dallanmayi tasir */
    return sonuc_bt[fi];                          /* ac (unfold); butun parametreleri statikse tamamen hesaplanir */
}
static void bta(Fonk *giris, const char *bolum) {
    memset(bt, 0, sizeof bt); memset(sonuc_bt, 0, sizeof sonuc_bt); memset(dallanan, 0, sizeof dallanan);
    for (int i = 0; i < giris->np; i++) bt[giris - fonk][i] = bolum[i] == 'D';
    sonuc_bt[giris - fonk] = 1;
    do {
        degisti = 0;
        for (int i = 0; i < nfonk; i++) {
            simdiki = &fonk[i];
            if (bta_ifade(fonk[i].govde, 0)) dinamik_yap(&sonuc_bt[i]);
            for (int j = 0; j < fonk[i].np; j++) if (bt[i][j]) dinamik_yap(&sonuc_bt[i]);   /* dinamik parametre: sonuc kod */
        }
    } while (degisti);
}
/* isaretleme: iki seviyeli program */
static D *A_SABIT, *A_SDEG, *A_DDEG, *A_SOP, *A_DOP, *A_LIFT, *A_SIF, *A_DIF, *A_ACIL, *A_OZEL;
static D *isaretle(D *e, int dk, int *d);
static D *dinamik_olarak(D *e, int dk) { int d; D *x = isaretle(e, dk, &d); return d ? x : L2(A_LIFT, x); }
static D *isaretle(D *e, int dk, int *d) {
    if (e->tur == SEMBOL) { int i = param_no(simdiki, e); *d = bt[simdiki - fonk][i]; return L2(*d ? A_DDEG : A_SDEG, e); }
    if (e->tur != CONS) { *d = 0; return L2(A_SABIT, e); }
    if (e->a == S_QUOTE) { *d = 0; return L2(A_SABIT, CADR(e)); }
    if (e->a == S_IF) {
        int k; D *t = isaretle(CADR(e), dk, &k);
        if (k) { *d = 1; return L4(A_DIF, t, dinamik_olarak(CADDR(e), 1), dinamik_olarak(CADDDR(e), 1)); }
        int a, b; D *x = isaretle(CADDR(e), dk, &a), *y = isaretle(CADDDR(e), dk, &b);
        *d = a | b;
        if (*d && !a) x = L2(A_LIFT, x);
        if (*d && !b) y = L2(A_LIFT, y);
        return L4(A_SIF, t, x, y);
    }
    int p = ilkel_no(e->a);
    if (p == P_GENEL) { *d = 1; return dinamik_olarak(CADR(e), dk); }
    if (p >= 0) {
        int herhangi = 0, di[64], n = 0; D *x[64];
        for (D *a = e->d; a != NIL; a = a->d) { x[n] = isaretle(a->a, dk, &di[n]); herhangi |= di[n]; n++; }
        D *l = NIL;
        for (int i = n - 1; i >= 0; i--) l = cons(herhangi && !di[i] ? L2(A_LIFT, x[i]) : x[i], l);
        *d = herhangi;
        return cons(herhangi ? A_DOP : A_SOP, cons(e->a, l));
    }
    Fonk *f = fonk_bul(e->a); int fi = (int)(f - fonk);
    D *s = NIL, *dn = NIL; int i = 0;
    for (D *a = e->d; a != NIL; a = a->d, i++) {
        if (bt[fi][i]) dn = cons(dinamik_olarak(a->a, dk), dn);
        else { int di; D *x = isaretle(a->a, dk, &di); if (di) hata("BTA tutarsiz: statik parametreye dinamik arguman", e); s = cons(x, s); }
    }
    int ozel = ozel_mi(dk, fi);
    *d = ozel ? 1 : sonuc_bt[fi];
    return L4(ozel ? A_OZEL : A_ACIL, e->a, ters(s), ters(dn));
}
/* isaretli program: ((f (statik parametreler) (dinamik parametreler) govde) ...) */
static D *isaretli_program(void) {
    D *prog = NIL;
    for (int i = 0; i < nfonk; i++) {
        simdiki = &fonk[i];
        D *s = NIL, *dn = NIL; int j = 0;
        for (D *p = fonk[i].param; p != NIL; p = p->d, j++) { if (bt[i][j]) dn = cons(p->a, dn); else s = cons(p->a, s); }
        int dd; D *govde = sonuc_bt[i] ? dinamik_olarak(fonk[i].govde, 0) : isaretle(fonk[i].govde, 0, &dd);
        prog = cons(L4(fonk[i].ad, ters(s), ters(dn), govde), prog);
    }
    return ters(prog);
}
```

`bta` dış döngüsü sabit nokta yinelemesi; `bta_ifade` bir ifadenin etiketini hesaplarken çağrılan fonksiyonların parametre etiketlerini, `sonuc_bt`'yi ve `dallanan`'ı da güncelliyor. Her güncelleme `dinamik_yap` üzerinden geçiyor ve yalnızca 0'dan 1'e çeviriyor; `degisti` bayrağı sabit noktaya varıldığını söylüyor. Bir ayrıntı: dinamik bir parametresi olan fonksiyonun sonucu her zaman dinamik sayılıyor (döngünün içindeki ikinci satır). Bu ihtiyatlı kural, aşağıdaki kopyalama kuralının bir açılımı özelleştirmeye çevirebilmesi için gerekli: bir özelleştirilmiş çağrının sonucu her zaman koddur.

## 2. İki seviyeli program

Analizin sonucu, programın **işaretlenmiş** (annotated) bir kopyası: her yapının statik ve dinamik iki sürümü var. Ders 20.1'de `aile.c`'yi okurken "bu `%` kimin?" diye soruyorduk; işaretli program bu soruyu her düğüm için cevaplıyor.

| İşaret | Anlamı | Özelleştiricinin yaptığı |
| --- | --- | --- |
| `(sabit c)` | sabit | `c` |
| `(sdeg x)`, `(ddeg x)` | statik / dinamik değişken | değerini / kodunu ver |
| `(sop op e ...)` | statik işlem | hesapla |
| `(dop op e ...)` | dinamik işlem | `(op kod ...)` kur |
| `(lift e)` | statik değeri koda çevir | `3` ya da `'(a b)` |
| `(sif k a b)` | statik sınama | bir kolu seç |
| `(dif k a b)` | dinamik sınama | `(if k' a' b')` kur |
| `(acil f (s ...) (d ...))` | açılan çağrı | gövdeyi özelleştir |
| `(ozel f (s ...) (d ...))` | özelleştirilen çağrı | bellekte `f-k`'yi bul ya da ekle, `(f-k kod ...)` kur |

Her fonksiyon `(f (statik parametreler) (dinamik parametreler) gövde)` biçiminde. `kd bta`, analizi yapıp işaretli programı yazdırıyor:

```text
$ ./kd bta us.s0 us DS
(
(us
   (n)
   (x)
   (sif
     (sop = (sdeg n) (sabit 0))
     (lift (sabit 1))
     (dop * (ddeg x) (acil us ((sop - (sdeg n) (sabit 1))) ((ddeg x))))))
)
$ ./kd bta kategori.s0 kategori SD
(
(kategori
   (tablo)
   (v)
   (sif
     (sop null? (sop cdr (sdeg tablo)))
     (lift (sop car (sop cdr (sop car (sdeg tablo)))))
     (dif
       (dop < (ddeg v) (lift (sop car (sop car (sdeg tablo)))))
       (lift (sop car (sop cdr (sop car (sdeg tablo)))))
       (ozel kategori ((sop cdr (sdeg tablo))) ((ddeg v))))))
)
```

`us`'de bütün `n` hesabı `sop`, bütün `x` hesabı `dop`; özyinelemeli çağrı `acil`. `kategori`'de dış `if` statik (tablonun sonuna gelindi mi?), iç `if` dinamik (`v` eşikten küçük mü?), ve iç `if`'in kolundaki özyinelemeli çağrı `ozel`. Ders 20.4'te çevrimiçi özelleştiricinin anında verdiği kararların hepsi burada, kodu çalıştırmadan, okunabilir biçimde duruyor. Bu bir hata ayıklama aracı olarak da değerli: bir şeyin neden statik kalmadığını görmek için artık programı değil işaretli programı okuyoruz.

## 3. Çevrimdışı özelleştirici

İşaretli programın özelleştiricisi artık hiçbir şeye karar vermiyor, yalnızca işaretleri izliyor. "Bu bir değer mi kod mu?" sorusu yok: `sdeg` bir değer, `ddeg` bir kod, `sop` hesaplanır, `dop` kurulur. Fonksiyonun adı `indirge` (reduce):

```c
/* ---------------- cevrimdisi ozellestirici: mix (Ders 20.5-20.6) ---------------- */
/* isaretli programin uzerinde calisir; algoritma mix.s0 ile birebir ayni (Ders 20.6). */
typedef struct { D *ad, *sp, *dp, *govde; } IFonk;
static IFonk ifonk[2048]; static int nifonk;
static IFonk *ifonk_bul(D *ad) { for (int i = 0; i < nifonk; i++) if (ifonk[i].ad == ad) return &ifonk[i]; hata("isaretli programda yok", ad); return NULL; }
static void isaretli_yukle(D *p) {
    nifonk = 0;
    for (; p != NIL; p = p->d) { D *t = p->a; ifonk[nifonk++] = (IFonk){car(t), CADR(t), CADDR(t), CADDDR(t)}; }
}
typedef struct { D *f, *sdeger, *ad; } MKayit;
static MKayit mbellek[200000]; static int nmbellek;
static D *bul_deger(D *x, D *adlar, D *degerler) {
    for (; adlar != NIL; adlar = adlar->d, degerler = degerler->d) if (adlar->a == x) return degerler->a;
    hata("isaretli programda tanimsiz degisken", x); return NULL;
}
static D *indirge(D *e, D *sa, D *sd, D *da, D *dk);
static long sayac_donusen;
/* (ddeg p) isaretli e'nin bir calismasinda en fazla kac kez degerlendirilir (if: kollarin buyugu) */
static int isaretli_sayim(D *p, D *e) {
    D *t = car(e);
    if (t == A_DDEG) return CADR(e) == p;
    if (t == A_SABIT || t == A_SDEG) return 0;
    if (t == A_LIFT) return isaretli_sayim(p, CADR(e));
    if (t == A_SIF || t == A_DIF) {
        int a = isaretli_sayim(p, CADDR(e)), b = isaretli_sayim(p, CADDDR(e));
        return isaretli_sayim(p, CADR(e)) + (a > b ? a : b);
    }
    int n = 0;
    if (t == A_SOP || t == A_DOP) { for (D *l = CDDR(e); l != NIL; l = l->d) n += isaretli_sayim(p, l->a); return n; }
    for (D *l = CADDR(e); l != NIL; l = l->d) n += isaretli_sayim(p, l->a);
    for (D *l = CADDDR(e); l != NIL; l = l->d) n += isaretli_sayim(p, l->a);
    return n;
}
/* sabit kod: sayi, #t, #f ya da (quote ...) */
static int sabit_kod(D *k) { return k->tur == CONS ? k->a == S_QUOTE : k->tur != SEMBOL; }
/* kopyalanabilir kod: degisken, sabit ve bunlardan car, cdr, cons ile kurulanlar */
static int kopyalanabilir(D *k) {
    if (k->tur != CONS) return 1;
    if (k->a == S_QUOTE) return 1;
    if (k->a == S_CAR || k->a == S_CDR) return kopyalanabilir(CADR(k));
    if (k->a == S_CONS) return kopyalanabilir(CADR(k)) && kopyalanabilir(CADDR(k));
    return 0;
}
static D *liste_indirge(D *l, D *sa, D *sd, D *da, D *dk) {
    D *bas = NIL, **son = &bas;
    for (; l != NIL; l = l->d) { *son = cons(indirge(l->a, sa, sd, da, dk), NIL); son = &(*son)->d; }
    return bas;
}
static D *indirge(D *e, D *sa, D *sd, D *da, D *dk) {
    D *t = car(e);
    if (t == A_SABIT) return CADR(e);
    if (t == A_SDEG) return bul_deger(CADR(e), sa, sd);
    if (t == A_DDEG) return bul_deger(CADR(e), da, dk);
    if (t == A_LIFT) return kaldir(indirge(CADR(e), sa, sd, da, dk));
    if (t == A_SOP) {
        D *v = liste_indirge(CDDR(e), sa, sd, da, dk), *a[64]; int n = 0;
        for (; v != NIL; v = v->d) a[n++] = v->a;
        return ilkel_uygula(ilkel_no(CADR(e)), a);
    }
    if (t == A_DOP) return artik_islem(CADR(e), liste_indirge(CDDR(e), sa, sd, da, dk));
    if (t == A_SIF) return indirge(indirge(CADR(e), sa, sd, da, dk) != F ? CADDR(e) : CADDDR(e), sa, sd, da, dk);
    if (t == A_DIF) {
        D *k = indirge(CADR(e), sa, sd, da, dk);
        if (sabit_kod(k)) return indirge(k != F ? CADDR(e) : CADDDR(e), sa, sd, da, dk);   /* sinama sabite indi */
        D *a = indirge(CADDR(e), sa, sd, da, dk);
        D *b = indirge(CADDDR(e), sa, sd, da, dk);
        return L4(S_IF, k, a, b);
    }
    if (t == A_ACIL || t == A_OZEL) {
        D *s = liste_indirge(CADDR(e), sa, sd, da, dk), *d = liste_indirge(CADDDR(e), sa, sd, da, dk);
        if (t == A_ACIL) {
            /* kopyalama kurali: birden cok kullanilan dinamik parametreye kopyalanamayan kod gidiyorsa acma, ozellestir */
            IFonk *f = ifonk_bul(CADR(e));
            int guvenli = 1; D *p = f->dp;
            for (D *k = d; k != NIL && guvenli; k = k->d, p = p->d)
                if (isaretli_sayim(p->a, f->govde) > 1 && !kopyalanabilir(k->a)) guvenli = 0;
            if (guvenli) { sayac_acilim++; return indirge(f->govde, f->sp, s, f->dp, d); }
            sayac_donusen++;
        }
        D *ad = NULL;
        for (int i = 0; i < nmbellek; i++) if (mbellek[i].f == CADR(e) && esit(mbellek[i].sdeger, s)) { ad = mbellek[i].ad; break; }
        if (!ad) {
            if (nmbellek >= sinir) { fprintf(stderr, "ozellestirme siniri (%d) asildi: %s\n", sinir, CADR(e)->ad); exit(1); }
            char b[256]; snprintf(b, sizeof b, "%s-%d", CADR(e)->ad, nmbellek + 1);
            ad = sembol(b); mbellek[nmbellek++] = (MKayit){CADR(e), s, ad}; sayac_ozel++;
        }
        return cons(ad, d);
    }
    hata("bilinmeyen isaret", e); return NULL;
}
static D *mix(D *isaretli, D *f, D *sdeger) {
    isaretli_yukle(isaretli);
    nmbellek = 0;
    char b[256]; snprintf(b, sizeof b, "%s-1", f->ad);
    mbellek[nmbellek++] = (MKayit){f, sdeger, sembol(b)};
    D *prog = NIL;
    for (int i = 0; i < nmbellek; i++) {
        IFonk *g2 = ifonk_bul(mbellek[i].f);
        D *govde = indirge(g2->govde, g2->sp, mbellek[i].sdeger, g2->dp, g2->dp);
        prog = cons(L3(S_DEFINE, cons(mbellek[i].ad, g2->dp), govde), prog);
    }
    return ters(prog);
}
```

`mix` dış döngüsü Ders 20.4'tekiyle aynı iş listesi: bellekteki her kayıt `(f, statik değerler, f-k)` sırayla işleniyor, `ozel` çağrıları yeni kayıtlar ekleyebiliyor. İki ekleme var; ikisi de Ders 20.6'da özelleştiriciyi kendisine uygularken doğdu, şimdilik yalnızca ne yaptıklarını söyleyelim:

- **Sabite inen dinamik sınama.** `dif`'in sınamasının **kodu** bir sabite inmiş olabilir (`#t`): işaret dinamik dese de değer belli. O zaman `if` kurulmuyor, kol seçiliyor.
- **Kopyalama kuralı.** Ders 20.4'teki kopyalama sorunu burada da var: `acil` bir çağrıyı açarken dinamik parametrenin kodu gövdedeki her kullanım yerine kopyalanıyor. Çevrimiçi özelleştiricide `let` ekleyerek çözmüştük; burada farklı bir çözüm seçtik: gövdede (bir çalışmada, `if`'in kollarından büyüğünü sayarak) birden çok kez kullanılan bir parametreye **kopyalanamayan** bir kod gidiyorsa çağrı açılmıyor, özelleştiriliyor. Artık fonksiyonun parametresi, `let`'in yaptığı bağlamayı taze ad gerektirmeden yapıyor. "Kopyalanabilir" kod: değişkenler, sabitler ve onlardan `car`, `cdr`, `cons` ile kurulanlar (bunların kopyası ucuz ve `(car (cons a b)) → a` sadeleştirmesi onları zaten eritiyor).

`kd ozel`, BTA'yı ve `mix`'i art arda çalıştırıyor:

```text
$ ./kd ozel us.s0 us '?' 13
(define (us-1 x) (* x (* x (* x (* x (* x (* x (* x (* x (* x (* x (* x (* x (* x 1))))))))))))))
13 acilim, 0 kopyalama kuraliyla ozellestirme, 1 artik fonksiyon
$ ./kd ozel kategori.s0 kategori '((185 zayif) (250 normal) (300 fazla_kilolu) (- obez))' '?'
(define (kategori-1 v) (if (< v 185) 'zayif (kategori-2 v)))
(define (kategori-2 v) (if (< v 250) 'normal (kategori-3 v)))
(define (kategori-3 v) (if (< v 300) 'fazla_kilolu (kategori-4 v)))
(define (kategori-4 v) 'obez)
```

Çevrimiçi özelleştiricinin ürettiğiyle aynı artık programlar.

## 4. Tek bölümlemenin bedeli

Çevrimdışı özelleştirici her fonksiyona **tek bir** bölümleme veriyor (monovaryant BTA). Bir fonksiyon bir yerde statik, bir yerde dinamik argümanla çağrılırsa, dinamik olan kazanıyor:

```scheme
; iki.s0: ayni fonksiyon bir kez statik, bir kez dinamik argumanla (Ders 20.5)
(define (ana x d) (+ (kare-top x 2) (kare-top d 3)))
(define (kare-top a b) (+ (* a a) (* b b)))
```

```text
$ ./kd cevrimici iki.s0 ana 5 '?'
(define (ana-1 d) (+ 29 (+ (* d d) 9)))
$ ./kd ozel iki.s0 ana 5 '?'
(define (ana-1 d) (+ (+ (* 5 5) 4) (+ (* d d) 9)))
$ ./kd bta iki.s0 ana SD
(
(ana
   (x)
   (d)
   (dop + (acil kare-top ((sabit 2)) ((lift (sdeg x)))) (acil kare-top ((sabit 3)) ((ddeg d)))))
(kare-top (b) (a) (dop + (dop * (ddeg a) (ddeg a)) (lift (sop * (sdeg b) (sdeg b)))))
)
```

`kare-top`'un `a` parametresi ikinci çağrı yüzünden D; ilk çağrıdaki 5 bilinmesine rağmen kaldırılıp (`lift`) kod olarak işleniyor ve `(* 5 5)` artık programda kalıyor. Çevrimiçi özelleştirici iki çağrıya ayrı ayrı baktığı için ilkini 25 + 4 = 29 olarak hesapladı. Çözüm, fonksiyonun **her kullanım bölümlemesi için ayrı bir kopyasını** analiz eden çok değişkeli (polyvariant) bir BTA: `kare-top_SS` ve `kare-top_DS`. Gerçek özelleştiriciler (Similix, C için C-Mix, Tempo) bunu yapıyor; analizin maliyeti, bölümleme sayısıyla artan kopyalar.

## 5. Sonlanma

Ders 20.4'teki strateji ("dinamik `if`'in içindeki çağrıyı özelleştir") özelleştiricinin sonsuz **açılım** yapmasını önlüyor. Ama sonsuz **özelleştirme** de mümkün:

```scheme
; say.s0: n dinamik, sayac statik baslar (Ders 20.5)
(define (basla n) (say n 0))
(define (say n acc) (if (= n 0) acc (say (- n 1) (+ acc 1))))
```

```text
$ ./kd cevrimici say.s0 basla '?'
ozellestirme siniri (2000) asildi: say surekli yeni statik degerlerle cagriliyor
$ ./kd ozel say.s0 basla '?'
ozellestirme siniri (2000) asildi: say
```

`acc` statik (0'dan başlıyor, yalnızca kendisinden hesaplanıyor) ve dinamik bir `if`'in içindeki çağrıda `acc + 1` oluyor. Her özelleştirme yeni bir statik değer, dolayısıyla yeni bir kopya istiyor: `say` 0 için, 1 için, 2 için... Program çalışırken `acc`, `n` kadar artıp duruyor; ama `n`'yi bilmeyen özelleştirici için sınır yok. İki özelleştirici de aynı sebeple duramıyor ve `kd`'nin 2000 kayıtlık güvenlik sınırına çarpıyor.

Bu, özelleştirmenin temel zorluğu ve genel bir çözümü yok: bir statik değerin sınırlı sayıda değer alıp almadığına karar vermek, durma problemine denk (Ders 20.2). Pratik cevap **genelleştirme** (generalization): sınırsız büyüyebilecek statik bir değeri dinamik yapmak. Bilgiyi bilerek kaybediyoruz, karşılığında sonlanmayı kazanıyoruz. `kd`'de bunun iki yolu var:

**Sezgi (`-genel`).** Dinamik kontrol altındaki bir çağrıda statik bir parametreye **aritmetikle ya da `cons` ile büyüyen** bir değer gidiyorsa, o parametre D yapılıyor. `car`, `cdr` ve fonksiyon çağrılarıyla elde edilen değerler, statik bir verinin bir parçası sayılıyor (sınırlı). Bu, Jones'un "sınırlı statik değişim" (bounded static variation) fikrinin kaba bir hali:

```text
$ ./kd ozel say.s0 basla '?' -genel
(define (basla-1 n) (if (= n 0) 0 (say-2 (- n 1) (+ 0 1))))
(define (say-2 n acc) (if (= n 0) acc (say-2 (- n 1) (+ acc 1))))
```

**Açık işaret (`genellestir`).** Programcı, çalışma anında hiçbir şey yapmayan `(genellestir e)` ilkeliyle bir değerin dinamik olması gerektiğini söyleyebiliyor (Similix'teki `generalize`). Ders 20.6'daki özelleştirici bu işareti tam olarak bu sorun için kullanacak: içindeki bir döngü sayacı.

Sezginin bir yan etkisi, Ders 20.20'de rastgele sınamayla ortaya çıkacak: giriş fonksiyonu kendi içinden de çağrılıyorsa, sezgi (ya da uyum kuralı) **girişin** parametrelerini dinamik yapabiliyor ve kullanıcının verdiği statik değerler kayboluyor. Bu dersteki `basla` sarmalayıcıları tam bu yüzden var; `kd` artık bu durumu kendisi fark edip girişi bir sarmalayıcıya alıyor.

Sezgi ihtiyatlı ve bazen gereğinden fazla bilgi kaybediyor:

```scheme
; mod3.s0: statik deger buyumuyor, uc degerde donup duruyor
(define (basla n) (say n 0))
(define (say n k) (if (= n 0) k (say (- n 1) (% (+ k 1) 3))))
```

```text
$ ./kd cevrimici mod3.s0 basla '?'
(define (basla-1 n) (if (= n 0) 0 (say-2 (- n 1))))
(define (say-2 n) (if (= n 0) 1 (say-3 (- n 1))))
(define (say-3 n) (if (= n 0) 2 (say-4 (- n 1))))
(define (say-4 n) (if (= n 0) 0 (say-2 (- n 1))))
$ ./kd ozel mod3.s0 basla '?' -genel
(define (basla-1 n) (if (= n 0) 0 (say-2 (- n 1) (% (+ 0 1) 3))))
(define (say-2 n k) (if (= n 0) k (say-2 (- n 1) (% (+ k 1) 3))))
```

`k` hiçbir zaman 3 değerden fazlasını almıyor; çevrimiçi özelleştirici bunu **deneyerek** buldu (bellek, dördüncü kayıtta `k = 0`'a geri döndü) ve `k`'yi tamamen hesaplayan, döngüyü üç fonksiyona açan bir program üretti. Sezgi ise `+` gördü ve `k`'yi genelleştirdi. Çevrimiçi ve çevrimdışının dengesi bu örnekte açık: çevrimiçi, değerleri gördüğü için daha iyi sonuç veriyor; çevrimdışı, kararlarını önceden ve hızlı veriyor, ve (bir sonraki derste göreceğimiz gibi) kendisine uygulanabiliyor.

## 6. Açma stratejisi, özet

Çevrimdışı özelleştiricinin bir çağrıyı açıp açmayacağı artık dört kurala bağlı; üçü BTA'da, biri özelleştirme anında:

| Kural | Nerede | Neden |
| --- | --- | --- |
| Dinamik bir `if`'in kolundaki çağrı özelleştirilir | BTA | Özyineleme bilinmeyen bir koşulla duruyor olabilir |
| Bütün parametreleri statik olan fonksiyon açılır | BTA | Hesabın tamamı şimdi yapılabilir |
| Dinamik `if`'e ulaşamayan fonksiyon açılır | BTA | Özyineleme statik verilerle sınırlı |
| Kopyalanamayan kodu kopyalayacak açılım yapılmaz | `indirge` | Artık programda hesap tekrarı olmasın |

Dördüncüsü, işaretli programa değil **kodun kendisine** bakıyor, dolayısıyla tam anlamıyla "çevrimdışı" değil. Ama verdiği karar yalnızca "aç" ile "özelleştir" arasında; bir değerin statik mi dinamik mi olduğu hiçbir zaman özelleştirme anında değişmiyor.

---

## Alıştırmalar

**1** – `say.s0`'da `basla`'yı `(define (basla n) (say n (genellestir 0)))` olarak değiştir ve `-genel` olmadan özelleştir. Sonuç `-genel`'in sonucuyla aynı mı?

**2** – `us2.s0`'yu (`kare` ile ikili yöntem) `kd ozel` ile `?` 13 için özelleştir. Kopyalama kuralı devreye giriyor mu? Artık programı Ders 20.4'teki `let`'li sonuçla karşılaştır.

**3** – Monovaryant BTA'nın `iki.s0`'daki kaybını programı değiştirerek gider: `kare-top`'un bir kopyasını elle yaz. Bu, çok değişkeli BTA'nın otomatik olarak yaptığı şey. Kopya sayısı en kötü durumda ne kadar büyüyebilir?

**4** – BTA'nın sabit nokta yinelemesi kaç turda biter? Etiket sayısı (parametreler, sonuçlar, `dallanan`) *N* ise en fazla kaç tur gerekir?

<details>
<summary>Cevaplar</summary>

**1** – Aynı artık program: `genellestir` ilkeli `acc`'nin ilk değerini dinamik yapıyor; uyum kuralı yüzünden `say`'in `acc` parametresi D oluyor ve sezgi gerekmiyor. Fark, kararın **yeri**: sezgi bütün programa uygulanan bir kural, `genellestir` tek bir yerdeki bilinçli bir seçim. Büyük programlarda açık işaret tercih ediliyor; sezgi, işaretlenmemiş yerlerde bir güvenlik ağı.

**2** – `kare`'nin `y` parametresi gövdede iki kez geçiyor ve ona giden kod `(* x ...)` kopyalanamaz; kural üç kez devreye giriyor:

```text
$ ./kd ozel us2.s0 us '?' 13
(define (us-1 x) (* x (kare-2 (kare-2 (* x (kare-2 (* x 1)))))))
(define (kare-2 y) (* y y))
6 acilim, 3 kopyalama kuraliyla ozellestirme, 2 artik fonksiyon
```

`kare`'nin statik parametresi yok, dolayısıyla bellekte tek bir kaydı var ve üç kare alma da aynı `kare-2`'yi çağırıyor. `(kare-2 kod)` argümanını **bir kez** hesaplıyor; çarpma sayısı `let`'li sürümle aynı (6). Fark, ara değerlerin `let` yerine fonksiyon parametrelerinde durması; C derleyicisi bu küçük fonksiyonu satır içine alır.

**3** – `(define (kare-top-s a b) ...)` ve `(define (kare-top-d a b) ...)`; `ana` ilk çağrıda birini, ikincide ötekini kullanır. Çok değişkeli BTA her fonksiyon için **kullanılan** bölümleme kadar kopya üretir; *k* parametreli bir fonksiyon için en fazla 2^*k*. Pratikte çok daha azı kullanılıyor.

**4** – Her tur, sabit noktaya varılmadıysa en az bir etiketi 0'dan 1'e çeviriyor ve hiçbir etiket geri dönmüyor; *N* etiketle en fazla *N* + 1 tur (sonuncusu "değişiklik yok" turu). Her tur programın boyuyla doğrusal; toplam O(*N* · |program|). Ders 16.8'deki iş listesi algoritmasıyla bu, değişen etiketlere bağlı ifadeleri yeniden ziyaret ederek hızlandırılabilir.

</details>

---

## Kaynaklar

- Neil D. Jones, Carsten K. Gomard ve Peter Sestoft, *Partial Evaluation and Automatic Program Generation*, Prentice Hall, 1993, Bölüm 5 (Scheme0), 13 (sonlanma) ve 15 (BTA).
- Neil D. Jones, "Automatic Program Specialization: A Re-Examination from Basic Principles", *Partial Evaluation and Mixed Computation*, North-Holland, 1988.
- Anders Bondorf, "Automatic Autoprojection of Higher Order Recursive Equations", *Science of Computer Programming* 17, 1991 (Similix).
- Lars Ole Andersen, *Program Analysis and Specialization for the C Programming Language*, doktora tezi, DIKU, 1994 (C-Mix).
- Charles Consel ve diğerleri, "Tempo: Specializing Systems Applications and Beyond", *ACM Computing Surveys* 30(3es), 1998.

**Sıradaki ders:** Futamura projeksiyonları. Bir yorumlayıcıyı özelleştirmek derlemektir; özelleştiriciyi yorumlayıcıya özelleştirmek bir derleyici üretir; özelleştiriciyi kendisine özelleştirmek bir derleyici üreticisi. Üçünü de çalıştıracağız.
