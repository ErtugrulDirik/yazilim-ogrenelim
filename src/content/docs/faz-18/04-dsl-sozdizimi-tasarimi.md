---
title: "18.4 DSL sözdizimi tasarımı"
description: "Protokol DSL'inin sözdizimi: okunabilirlik kararları ve alanın sözlüğü; gramer; sözcük çözümleyici ve Faz 15'teki öncelik tırmanmasının uyarlanması; iyi bir hata mesajının parçaları: dosya, satır, sütun, kaynak satırı ve işaret; unutulan noktalı virgülün önceki satırda bildirilmesi; düzenleme uzaklığıyla 'şunu mu demek istediniz' önerileri; iç içe blokları atlayan hata kurtarma; tip hataları ve modelin kendisindeki kusurlar için uyarılar."
---

Ders 18.3'teki alan analizi neyin söyleneceğini belirledi; bu ders **nasıl** söyleneceğini. Bir DSL'in sözdizimi, kullanıcısının en çok zaman geçirdiği yer: her gün okuyacağı, yazacağı ve hatalarını düzelteceği metin. Faz 15'te MiniC için bir ayrıştırıcı yazdık; burada aynı teknikleri bir DSL'e uyguluyoruz ve bir şeye ayrıca özen gösteriyoruz: **hata mesajları**. Bir genel amaçlı dilin kullanıcısı derleyicinin tuhaflıklarına alışır; bir DSL'in kullanıcısı çoğu zaman programcı bile değil.

---

## 1. Tasarım kararları

Örnek bir dosya:

```text
# turnike.prot: jetonla acilan turnike
makine Turnike {
    olay jeton(deger), gec, ariza, onar;
    degisken bakiye = 0, gecen = 0;

    baslangic durum Kilitli {
        jeton [bakiye + deger >= 50] -> Acik { bakiye = bakiye + deger - 50; }
        jeton -> Kilitli { bakiye = bakiye + deger; yaz "bakiye", bakiye; }
        gec -> Kilitli { yaz "alarm: jetonsuz gecis"; }
        ariza -> Bozuk;
    }
    durum Acik {
        giris { yaz "kapi acildi"; }
        gec -> Kilitli { gecen = gecen + 1; }
        jeton -> Acik { bakiye = bakiye + deger; }
        ariza -> Bozuk;
    }
    durum Bozuk {
        giris { yaz "ariza bildirildi"; }
        onar -> Kilitli;
    }
}
```

Kararlar ve gerekçeleri:

- **Bloklar süslü parantezle, deyimler noktalı virgülle.** C'ye alışkın kullanıcıya tanıdık; girinti duyarlı bir sözdizimi (Python gibi) yerine seçildi çünkü üretilen belgelerde ve tablolarda metin yeniden biçimlendirilebiliyor.
- **Anahtar kelimeler alanın sözlüğünden** (Ders 18.3): `makine`, `durum`, `olay`, `baslangic`, `giris`, `cikis`. İngilizce teknik terimler yerine kullanıcının alanında kullandığı kelimeler.
- **Geçiş satırı bir okla:** `jeton -> Acik;`. Bir durum diyagramındaki oku metne en doğrudan çeviren biçim. Koşul köşeli parantezde, UML'deki "guard" gösterimi gibi: `jeton [bakiye + deger >= 50] -> Acik`.
- **Durum bir blok, geçişler onun içinde.** Bir durumun bütün davranışı tek bir yerde görülebiliyor. Alternatif (bütün geçişlerin tek bir tabloda olması) Ders 18.22'de **belgede** üretiliyor; kaynak metinde durum durum okumak daha kolay.
- **Değerlerin ve eylemlerin dili küçük.** Tam sayılar, mantık değerleri, `+ - * / %`, karşılaştırmalar, `&& || !`, atama ve `yaz`. Döngü yok, fonksiyon yok, dizi yok: her eylem sonlu ve kısa (Ders 18.2'nin sonundaki "bilerek dar" ilkesi).
- **Yorumlar `#` ile.** Kabuk betiklerinde ve yapılandırma dosyalarında alışılmış olan.

## 2. Gramer

```text
dosya    ::= ( "sira" ("buyuk"|"kucuk") ";" | mesaj | makine )*
mesaj    ::= "mesaj" AD "=" SAYI "{" alan* "}"
alan     ::= TIP AD [ "[" (SAYI | AD "<=" SAYI) "]" ] [ "=" SAYI ] ";"
makine   ::= "makine" AD "{" oge* "}"
oge      ::= "olay" olaytanim ("," olaytanim)* ";"
           | "degisken" AD "=" SAYI ("," AD "=" SAYI)* ";"
           | ["baslangic"] ["son"] "durum" AD "{" ( "giris" blok | "cikis" blok | gecis )* "}"
gecis    ::= AD [ "[" ifade "]" ] "->" AD ( ";" | blok )
blok     ::= "{" ( AD "=" ifade ";" | "yaz" METIN ("," ifade)* ";" )* "}"  */
```

`ifade` C'nin öncelik kurallarını izliyor (Faz 15). Gramer LL(1)'e yakın: her yapı, ilk sözcüğüyle (`makine`, `mesaj`, `olay`, `durum`, ...) seçilebiliyor; bu yüzden Ders 15.6'daki özyinelemeli inişli ayrıştırıcıyla, geri izleme olmadan yazılıyor. Tek istisna bir geçiş ile bir eylem ataması arasındaki ayrım; ikisi de bir adla başlıyor ama farklı bağlamlarda (durum bloğu ile eylem bloğu) ortaya çıktıkları için çakışmıyorlar.

## 3. Sözcük çözümleyici

```c
/* ---- sozcukler ---- */
static void ilerle(void) { if (*p == '\n') { satir++; sutun = 1; } else sutun++; p++; }

Sozcuk sozcuk_al(void) {
    Sozcuk s = {0};
    for (;;) {                                         /* bosluk ve # yorumlari */
        while (isspace((unsigned char)*p)) ilerle();
        if (*p == '#') { while (*p && *p != '\n') ilerle(); continue; }
        break;
    }
    s.k.satir = satir; s.k.sutun = sutun;
    if (!*p) { s.tur = S_SON; return s; }
    const char *bas = p;
    if (isalpha((unsigned char)*p) || *p == '_') {
        while (isalnum((unsigned char)*p) || *p == '_') ilerle();
        s.tur = S_AD; s.metin = strndup(bas, p - bas);
        return s;
    }
    if (isdigit((unsigned char)*p)) {
        char *son;
        s.n = strtoll(p, &son, 0);                     /* 0x.. de kabul */
        while (p < son) ilerle();
        s.tur = S_SAYI;
        return s;
    }
    if (*p == '"') {
        ilerle();
        bas = p;
        while (*p && *p != '"' && *p != '\n') ilerle();
        if (*p != '"') { tani(s.k, "hata", "kapanmamis metin"); s.tur = S_METIN; s.metin = strndup(bas, p - bas); return s; }
        s.tur = S_METIN; s.metin = strndup(bas, p - bas);
        ilerle();
        return s;
    }
    static const struct { const char *m; int op; } iki[] = {
        {"->", 'G'}, {"<=", OP_KE}, {">=", OP_BE}, {"==", OP_ESIT}, {"!=", OP_FARK}, {"&&", OP_VE}, {"||", OP_VEYA}};
    s.tur = S_ISARET;
    for (int i = 0; i < 7; i++)
        if (!strncmp(p, iki[i].m, 2)) { s.op = iki[i].op; ilerle(); ilerle(); return s; }
    s.op = (unsigned char)*p;
    if (!strchr("{}()[];,=+-*/%<>!.:", *p)) { tani(s.k, "hata", "beklenmeyen karakter '%c'", *p); }
    ilerle();
    return s;
}
```

Faz 15'teki sözcük çözümleyiciden iki farkı var. Her sözcük satır ve sütun konumunu taşıyor (bütün tanılar buna dayanıyor). Anahtar kelimeler sözcük çözümleyicide değil ayrıştırıcıda tanınıyor (`kelime("durum")`): bu sayede `son` ya da `giris` gibi kelimeler bağlam dışında olağan ad olarak kullanılabiliyor ve yeni bir anahtar kelime eklemek eski dosyaları bozmuyor.

## 4. Ayrıştırıcı

İfadeler Ders 15.7'deki öncelik tırmanmasıyla:

```c
/* ---- ifadeler: oncelik tirmanmasi ---- */
static int oncelik(int op) {
    switch (op) {
    case OP_VEYA: return 1; case OP_VE: return 2; case OP_ESIT: case OP_FARK: return 3;
    case '<': case '>': case OP_KE: case OP_BE: return 4;
    case '+': case '-': return 5; case '*': case '/': case '%': return 6;
    default: return 0;
    }
}
static Ifade *yeni_ifade(ITur t, Konum k) { Ifade *e = calloc(1, sizeof *e); e->tur = t; e->k = k; return e; }
static Ifade *ifade(int en_az);
static Ifade *birincil(void) {
    Ifade *e;
    Konum k = s.k;
    if (s.tur == S_SAYI) { e = yeni_ifade(I_SAYI, k); e->n = s.n; al(); return e; }
    if (kelime("true") || kelime("false")) { e = yeni_ifade(I_MANTIK, k); e->n = kelime("true"); al(); return e; }
    if (s.tur == S_AD) { e = yeni_ifade(I_AD, k); e->ad = s.metin; al(); return e; }
    if (isaret('(')) { al(); e = ifade(1); bekle(')', "')'"); return e; }
    if (isaret('-') || isaret('!')) {
        int op = isaret('-') ? OP_EKSI : '!';
        al();
        e = yeni_ifade(I_TEKLI, k); e->op = op; e->a = birincil(); return e;
    }
    beklenen("ifade");
    return yeni_ifade(I_SAYI, k);
}
static Ifade *ifade(int en_az) {
    Ifade *a = birincil();
    for (;;) {
        if (s.tur != S_ISARET) return a;
        int o = oncelik(s.op);
        if (!o || o < en_az) return a;
        Ifade *e = yeni_ifade(I_IKILI, s.k);
        e->op = s.op; al();
        e->a = a; e->b = ifade(o + 1);
        a = e;
    }
}
```

Makinenin ve durumların ayrıştırıcısı:

```c
/* ---- makine ---- */
static int sinir_asildi(int n, int en_cok, const char *ne) {   /* sabit boyutlu tablolar: tasmadan once dur */
    if (n < en_cok) return 0;
    tani(s.k, "hata", "en fazla %d %s desteklenir", en_cok, ne);
    kurtariliyor = 1;                                 /* ayristirmayi burada birak: kalan girdi okunmaz, */
    s.tur = S_SON;                                    /* zincirleme hata da basilmaz */
    return 1;
}
static void durum_oku(Makine *m, int baslangic, int son) {
    if (sinir_asildi(m->ndurum, 64, "durum")) return;
    Durum *d = &m->durum[m->ndurum];
    memset(d, 0, sizeof *d);
    d->k = s.k;
    d->ad = ad_bekle("durum");
    d->son = son;
    if (baslangic) m->baslangic = m->ndurum;
    m->ndurum++;
    if (!bekle('{', "'{'")) { senkronize(); return; }
    while (!isaret('}') && s.tur != S_SON) {
        if (kelime("giris")) { al(); d->giris = blok(); continue; }
        if (kelime("cikis")) { al(); d->cikis = blok(); continue; }
        if (sinir_asildi(d->ng, 64, "gecis (durum basina)")) return;
        Gecis *g = &d->g[d->ng];
        memset(g, 0, sizeof *g);
        g->k = s.k;
        g->olay_ad = ad_bekle("olay");
        if (isaret('[')) { al(); g->kosul = ifade(1); bekle(']', "']'"); }
        if (!bekle('G', "'->'")) { senkronize(); continue; }
        g->hk = s.k;
        g->hedef_ad = ad_bekle("hedef durum");
        if (isaret('{')) g->eylem = blok();
        else noktali_virgul();
        d->ng++;
    }
    bekle('}', "'}'");
}

static void makine_oku(Dosya *dz) {
    if (sinir_asildi(dz->nmakine, 8, "makine")) return;
    Makine *m = &dz->makine[dz->nmakine++];
    memset(m, 0, sizeof *m);
    m->k = s.k;
    m->ad = ad_bekle("makine");
    m->baslangic = -1;
    if (!bekle('{', "'{'")) return;
    while (!isaret('}') && s.tur != S_SON) {
        if (kelime("olay")) {
            do {
                al();
                if (sinir_asildi(m->nolay, 64, "olay")) return;
                Olay *o = &m->olay[m->nolay++];
                memset(o, 0, sizeof *o);
                o->k = s.k; o->mesaj = -1;
                o->ad = ad_bekle("olay");
                if (isaret('(')) {
                    do { al(); if (sinir_asildi(o->nparam, 16, "parametre")) return; o->param[o->nparam++] = ad_bekle("parametre"); } while (isaret(','));
                    bekle(')', "')'");
                }
            } while (isaret(','));
            noktali_virgul();
        } else if (kelime("degisken")) {
            do {
                al();
                if (sinir_asildi(m->ndeg, 32, "degisken")) return;
                Degisken *v = &m->deg[m->ndeg++];
                v->k = s.k;
                v->ad = ad_bekle("degisken");
                v->ilk = 0;
                if (isaret('=')) {
                    al();
                    int eksi = isaret('-'); if (eksi) al();
                    if (s.tur == S_SAYI) { v->ilk = eksi ? -s.n : s.n; al(); } else beklenen("sayi");
                }
            } while (isaret(','));
            noktali_virgul();
        } else if (kelime("durum") || kelime("baslangic") || kelime("son")) {
            int bas = 0, son = 0;
            while (kelime("baslangic") || kelime("son")) { if (kelime("son")) son = 1; else bas = 1; al(); }
            if (!kelime("durum")) { beklenen("'durum'"); senkronize(); continue; }
            al();
            durum_oku(m, bas, son);
        } else {
            int yanlis_yazim = s.tur == S_AD;
            const char *ad = yanlis_yazim ? s.metin : "";
            beklenen("'olay', 'degisken' ya da 'durum'");
            static const char *k[] = {"olay", "degisken", "durum", "baslangic", "son"};
            for (int i = 0; yanlis_yazim && i < 5; i++)          /* anahtar kelimenin yanlis yazimi mi */
                if (benzerlik(ad, k[i]) <= 2) { tani((Konum){0, 0}, "not", "sunu mu demek istediniz: '%s'?", k[i]); break; }
            senkronize();
        }
    }
    bekle('}', "'}'");
}
```

## 5. İyi bir hata mesajı

Bir hata mesajının dört işi var: **nerede** (dosya, satır, sütun), **ne** (beklenen ve bulunan), **neye bakılacağı** (kaynak satırı ve bir işaret) ve mümkünse **ne yapılacağı** (bir öneri). Hepsi tek bir fonksiyonda:

```c
/* ---- tani: dosya:satir:sutun, kaynak satiri ve isaret ---- */
void tani(Konum k, const char *tur, const char *bicim, ...) {
    va_list va;
    if (!strcmp(tur, "hata")) hata_sayisi++;
    else if (!strcmp(tur, "uyari")) uyari_sayisi++;
    if (!strcmp(tur, "not")) fprintf(stderr, "      = ");
    else fprintf(stderr, "%s:%d:%d: %s: ", dosya_adi, k.satir, k.sutun, tur);
    va_start(va, bicim);
    vfprintf(stderr, bicim, va);
    va_end(va);
    fputc('\n', stderr);
    if (!strcmp(tur, "not") || k.satir <= 0) return;
    const char *s = kaynak;                            /* hatali satiri bul */
    for (int i = 1; i < k.satir && *s; s++) if (*s == '\n') i++;
    const char *son = strchr(s, '\n');
    int uz = son ? (int)(son - s) : (int)strlen(s);
    fprintf(stderr, "%5d | %.*s\n      | ", k.satir, uz, s);
    for (int i = 1; i < k.sutun; i++) fputc(s[i - 1] == '\t' ? '\t' : ' ', stderr);
    fputc('^', stderr);
    const char *q = s + k.sutun - 1;                   /* bir ad ise altini ciz */
    if (q < s + uz && (isalnum((unsigned char)*q) || *q == '_'))
        for (q++; q < s + uz && (isalnum((unsigned char)*q) || *q == '_'); q++) fputc('~', stderr);
    fputc('\n', stderr);
}
```

İşaretin altı çizilen kısmı, işaretin başladığı yer bir adsa adın tamamı (`^~~~~`).

### Unutulan noktalı virgül

En sık sözdizimi hatası. Ayrıştırıcının `;` beklediğini **anladığı** yer bir sonraki satırın başı; ama hatanın **olduğu** yer bir önceki satırın sonu:

```text
makine Lamba {
    olay bas, birak
    baslangic durum Sonuk {
        bas -> Yanik;
    }
    durum Yanik {
        birak -> Sonuk;
    }
}
```

```text
$ prot denetle noktali.prot
ornek/hata/noktali.prot:2:20: hata: ';' bekleniyordu
    2 |     olay bas, birak
      |                    ^
1 hata
```

Mesaj 2. satırın sonunu gösteriyor, 3. satırın başını değil. Ayrıştırıcı bunun için bir önceki sözcüğün **bittiği** konumu tutuyor; beklenen `;` ise ve bulunan sözcük daha sonraki bir satırdaysa hatayı oraya koyuyor. İkinci incelik: hata tek kaldı. Ayrıştırıcı bulduğu sözcüğün (`baslangic`) yeni bir öğe başlattığını görüp hiçbir şey atlamadan devam etti; noktalı virgülü "varmış gibi" kabul etti.

### Hata kurtarma

Bir dosyadaki bütün hataları tek seferde görmek, düzelt-derle-düzelt döngüsünü kısaltıyor. Ders 15.10'daki panik kipi kurtarma burada şöyle:

```c
/* ---- hata kurtarma: ';' ya da '}' gorene kadar atla ---- */
static int kurtariliyor;
static void beklenen(const char *m) {
    if (!kurtariliyor) {
        if (!strcmp(m, "';'") && s.k.satir > onceki_son.satir)   /* satir sonunda unutulmus */
            tani(onceki_son, "hata", "%s bekleniyordu", m);
        else tani(s.k, "hata", "%s bekleniyordu, %s bulundu", m, ne());
    }
    kurtariliyor = 1;
}
static void senkronize(void) {                      /* ic ice bloklari butun olarak atla */
    while (s.tur != S_SON && !isaret(';') && !isaret('}')) {
        if (isaret('{')) {
            int derinlik = 0;
            do { if (isaret('{')) derinlik++; else if (isaret('}')) derinlik--; al(); } while (derinlik && s.tur != S_SON);
            continue;
        }
        al();
    }
    if (isaret(';')) al();
    kurtariliyor = 0;
}
/* ';' bekle; yoksa ve siradaki sozcuk yeni bir ogeye basliyorsa hic atlamadan devam et (unutulmus ';') */
static int yeni_oge(void) {
    static const char *k[] = {"olay", "degisken", "durum", "baslangic", "son", "giris", "cikis", "makine", "mesaj", "sira", NULL};
    if (isaret('}')) return 1;
    for (int i = 0; k[i]; i++) if (s.tur == S_AD && !strcmp(s.metin, k[i])) return 1;
    return 0;
}
static void noktali_virgul(void) {
    if (isaret(';')) { al(); kurtariliyor = 0; return; }
    beklenen("';'");
    if (yeni_oge()) { kurtariliyor = 0; return; }
    senkronize();
}
static int bekle(int op, const char *m) {
    if (isaret(op)) { al(); kurtariliyor = 0; return 1; }   /* beklenen geldi: kurtarma bitti */
    beklenen(m);
    return 0;
}
static char *ad_bekle(const char *ne_icin) {
    if (s.tur == S_AD) { char *a = s.metin; al(); return a; }
    char m[64]; snprintf(m, sizeof m, "%s adi", ne_icin);
    beklenen(m);
    return strdup("?");
}
```

`senkronize` bir `;` ya da `}` görene kadar sözcükleri atlıyor; yolda bir `{` görürse eşleşen `}`'ye kadar bütün bloğu atlıyor (yoksa bloğun kapanışını dıştaki yapının kapanışı sanıp onu da erken bitirirdi). `kurtariliyor` bayrağı, kurtarma sırasında yeni hatalar basılmasını önlüyor: tek bir hatanın yol açtığı zincirleme mesajlar (cascading errors) kullanıcıyı yanıltır. Bayrak, beklenen bir sözcük yeniden bulununca (`bekle` başarılı olunca) iniyor.

```text
makine Lamba {
    olay bas, birak;
    degisken sayac = 0;
    baslangic durum Sonuk {
        bas -> Yanik { sayac = sayac + ; }
        birk -> Sonuk;
    }
    durum Yanik {
        birak -> Sonk;
    }
    durumm Bozuk { }
}
```

```text
$ prot denetle cok.prot
ornek/hata/cok.prot:5:40: hata: ifade bekleniyordu, ';' bulundu
    5 |         bas -> Yanik { sayac = sayac + ; }
      |                                        ^
ornek/hata/cok.prot:11:5: hata: 'olay', 'degisken' ya da 'durum' bekleniyordu, 'durumm' bulundu
   11 |     durumm Bozuk { }
      |     ^~~~~~
      = sunu mu demek istediniz: 'durum'?
2 hata
```

İki sözdizimi hatası, ikisi de doğru yerde. `durumm` için öneri, anahtar kelimelerle düzenleme uzaklığından geliyor. Dosyadaki diğer iki hata (`birk` ve `Sonk`) anlamsal hatalar; ayrıştırma hataları varken anlamsal denetim yapılmıyor, çünkü yarım ayrıştırılmış bir ağaçta bulunan "hatalar" çoğu zaman hayali. Sözdizimi düzeltilince:

```text
$ prot denetle cok2.prot
ornek/hata/cok2.prot:6:9: hata: 'birk' adinda bir olay yok
    6 |         birk -> Sonuk;
      |         ^~~~
      = sunu mu demek istediniz: 'birak'?
ornek/hata/cok2.prot:9:18: hata: 'Sonk' adinda bir durum yok (gecis 'birak -> Sonk')
    9 |         birak -> Sonk;
      |                  ^~~~
      = sunu mu demek istediniz: 'Sonuk'?
ornek/hata/cok2.prot:11:11: uyari: 'Bozuk' durumundan cikis yok; 'son durum' olarak isaretleyin
   11 |     durum Bozuk { }
      |           ^~~~~
ornek/hata/cok2.prot:11:11: uyari: 'Bozuk' durumuna baslangictan ulasilamiyor
   11 |     durum Bozuk { }
      |           ^~~~~
2 hata
```

### "Şunu mu demek istediniz?"

Bir ad bulunamadığında, aynı türdeki adlar arasında en yakını öneriliyor. Yakınlık ölçüsü **düzenleme uzaklığı** (Levenshtein): bir dizgiyi ötekine çeviren en az ekleme, silme ve değiştirme sayısı; Faz 9'daki dinamik programlamanın klasik örneği:

```c
/* ---- duzenleme uzakligi (Levenshtein): "sunu mu demek istediniz?" icin ---- */
int benzerlik(const char *a, const char *b) {
    int n = (int)strlen(a), m = (int)strlen(b), d[64][64];
    if (n > 63 || m > 63) return 99;
    for (int i = 0; i <= n; i++) d[i][0] = i;
    for (int j = 0; j <= m; j++) d[0][j] = j;
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++) {
            int x = d[i - 1][j] + 1, y = d[i][j - 1] + 1, z = d[i - 1][j - 1] + (tolower(a[i - 1]) != tolower(b[j - 1]));
            d[i][j] = x < y ? (x < z ? x : z) : (y < z ? y : z);
        }
    return d[n][m];
}
```

```c
/* ---- "sunu mu demek istediniz?" ---- */
static void oner(const char *ad, char **adaylar, int n) {
    int en = 99; const char *iyi = NULL;
    for (int i = 0; i < n; i++) { int u = benzerlik(ad, adaylar[i]); if (u < en) { en = u; iyi = adaylar[i]; } }
    if (iyi && en <= 2 && en < (int)strlen(ad)) tani((Konum){0, 0}, "not", "sunu mu demek istediniz: '%s'?", iyi);
}
```

Öneri ancak uzaklık en fazla 2 ve adın uzunluğundan küçükse yapılıyor; aksi halde `x` için `y` gibi anlamsız öneriler çıkıyor. Clang, Rust ve Python aynı yöntemi kullanıyor.

## 6. Anlamsal denetim

Sözdizimi doğru ama anlamsız programlar için ikinci bir geçiş: adları çözen, tipleri denetleyen ve modelin kendisine bakan `denetle.c`. Kucuk'taki tip denetleyicisinin (Ders 17.20) bir benzeri:

```text
makine Sayac {
    olay arttir(miktar), sifirla;
    degisken n = 0;
    baslangic durum Calisiyor {
        arttir [n] -> Calisiyor { n = n + miktar; }
        arttir [miktar > 0 && n] -> Calisiyor;
        sifirla -> Calisiyor { miktar = 0; n = n < 10; }
    }
}
```

```text
$ prot denetle tip.prot
ornek/hata/tip.prot:5:17: hata: kosul bir mantik degeri olmali
    5 |         arttir [n] -> Calisiyor { n = n + miktar; }
      |                 ^
ornek/hata/tip.prot:6:28: hata: '&&' iki mantik degeri ister
    6 |         arttir [miktar > 0 && n] -> Calisiyor;
      |                            ^
ornek/hata/tip.prot:7:32: hata: 'miktar' adinda bir degisken yok
    7 |         sifirla -> Calisiyor { miktar = 0; n = n < 10; }
      |                                ^~~~~~
ornek/hata/tip.prot:7:50: hata: degiskenler sayi tutar, mantik degeri atanamaz
    7 |         sifirla -> Calisiyor { miktar = 0; n = n < 10; }
      |                                                  ^
4 hata
```

Dikkat: `miktar` bir olay parametresi, `sifirla` olayının değil `arttir`'ın; `sifirla`'nın geçişinde görünmüyor. Ad çözümü her geçişte o geçişin olayının parametrelerine bakıyor.

Son olarak, hatasız ama muhtemelen yanlış modeller için **uyarılar**. Bunlar ancak bir dış DSL'de verilebilen türden (Ders 18.2):

```text
makine Kapi {
    olay ac, kapat, kilitle, alarm;
    baslangic durum Kapali {
        ac -> Acik;
        ac -> Kilitli;
        kilitle -> Kilitli;
    }
    durum Acik {
        kapat -> Kapali;
    }
    durum Kilitli { }
    durum Bakim {
        ac -> Kapali;
    }
}
```

```text
$ prot denetle model.prot
ornek/hata/model.prot:5:9: uyari: 'Kapali' durumunda 'ac' icin onceki kosulsuz gecis bunu golgeliyor; hic secilmez
    5 |         ac -> Kilitli;
      |         ^~
ornek/hata/model.prot:11:11: uyari: 'Kilitli' durumundan cikis yok; 'son durum' olarak isaretleyin
   11 |     durum Kilitli { }
      |           ^~~~~~~
ornek/hata/model.prot:2:30: uyari: 'alarm' olayi hicbir durumda islenmiyor
    2 |     olay ac, kapat, kilitle, alarm;
      |                              ^~~~~
ornek/hata/model.prot:12:11: uyari: 'Bakim' durumuna baslangictan ulasilamiyor
   12 |     durum Bakim {
      |           ^~~~~
ornek/hata/model.prot: 0 mesaj, 1 makine (4 durum, 4 olay, 5 gecis), 4 uyari
```

- Gölgelenen geçiş: aynı olay için koşulsuz bir geçişten sonra yazılan geçiş hiçbir zaman seçilmez (Ders 18.5'teki "ilk uyan geçiş" kuralı).
- Çıkışsız durum: `son` olarak işaretlenmemişse muhtemelen unutulmuş geçişler var.
- İşlenmeyen olay ve ulaşılamayan durum: başlangıçtan bir genişlik öncelikli arama (Faz 8) koşulları yok sayarak her durumu ziyaret ediyor; ziyaret edilmeyenler ölü.

```c
/* ---- makine ---- */
static int ad_bul(char **adlar, int n, const char *ad) { for (int i = 0; i < n; i++) if (!strcmp(adlar[i], ad)) return i; return -1; }

static void makine_denetle(Makine *m, Dosya *d) {
    char *dad[64], *oad[64];
    c_adi_denetle(m->ad, m->k, "makine");
    for (int i = 0; i < m->ndurum; i++) {
        dad[i] = m->durum[i].ad;
        if (ad_bul(dad, i, dad[i]) >= 0) tani(m->durum[i].k, "hata", "'%s' durumu iki kez tanimlandi", dad[i]);
    }
    for (int i = 0; i < m->nolay; i++) {
        Olay *o = &m->olay[i];
        oad[i] = o->ad;
        if (ad_bul(oad, i, oad[i]) >= 0) tani(o->k, "hata", "'%s' olayi iki kez tanimlandi", oad[i]);
        for (int j = 0; j < d->nmesaj; j++)                     /* olay bir mesajsa parametreleri alanlari */
            if (!strcmp(d->mesaj[j].ad, o->ad)) {
                o->mesaj = j;
                if (o->nparam) tani(o->k, "hata", "'%s' bir mesaj; parametreleri mesajin alanlarindan gelir", o->ad);
                o->nparam = 0;
                for (int k = 0; k < d->mesaj[j].nalan; k++)
                    if (d->mesaj[j].alan[k].dizi == 0) o->param[o->nparam++] = d->mesaj[j].alan[k].ad;
            }
    }
    for (int i = 0; i < m->ndeg; i++)
        for (int j = 0; j < i; j++)
            if (!strcmp(m->deg[i].ad, m->deg[j].ad)) tani(m->deg[i].k, "hata", "'%s' degiskeni iki kez tanimlandi", m->deg[i].ad);
    if (m->baslangic < 0) {
        tani(m->k, "hata", "'%s' makinesinin baslangic durumu yok", m->ad);
        tani((Konum){0, 0}, "not", "bir durumun onune 'baslangic' yazin");
        m->baslangic = 0;
    }
    int kullanildi[64] = {0};
    for (int i = 0; i < m->ndurum; i++) {
        Durum *dr = &m->durum[i];
        eylem_denetle(dr->giris, m, NULL);
        eylem_denetle(dr->cikis, m, NULL);
        for (int j = 0; j < dr->ng; j++) {
            Gecis *g = &dr->g[j];
            g->olay = ad_bul(oad, m->nolay, g->olay_ad);
            g->hedef = ad_bul(dad, m->ndurum, g->hedef_ad);
            if (g->olay < 0) { tani(g->k, "hata", "'%s' adinda bir olay yok", g->olay_ad); oner(g->olay_ad, oad, m->nolay); }
            else kullanildi[g->olay] = 1;
            if (g->hedef < 0) {
                tani(g->hk, "hata", "'%s' adinda bir durum yok (gecis '%s -> %s')", g->hedef_ad, g->olay_ad, g->hedef_ad);
                oner(g->hedef_ad, dad, m->ndurum);
            }
            const Olay *o = g->olay >= 0 ? &m->olay[g->olay] : NULL;
            if (g->kosul && ifade_tipi(g->kosul, m, o) == 0) tani(g->kosul->k, "hata", "kosul bir mantik degeri olmali");
            eylem_denetle(g->eylem, m, o);
            for (int k = 0; k < j; k++)                          /* ayni olay, onceki kosulsuz: bu gecis olu */
                if (dr->g[k].olay == g->olay && g->olay >= 0 && !dr->g[k].kosul)
                    tani(g->k, "uyari", "'%s' durumunda '%s' icin onceki kosulsuz gecis bunu golgeliyor; hic secilmez", dr->ad, g->olay_ad);
        }
        if (!dr->ng && !dr->son) tani(dr->k, "uyari", "'%s' durumundan cikis yok; 'son durum' olarak isaretleyin", dr->ad);
    }
    for (int i = 0; i < m->nolay; i++)
        if (!kullanildi[i]) tani(m->olay[i].k, "uyari", "'%s' olayi hicbir durumda islenmiyor", m->olay[i].ad);
    /* ulasilabilirlik: baslangictan, kosullari yok sayarak (Faz 8'deki genislik oncelikli arama) */
    int ulasildi[64] = {0}, kuyruk[64], bas = 0, son = 0;
    ulasildi[m->baslangic] = 1; kuyruk[son++] = m->baslangic;
    while (bas < son) {
        Durum *dr = &m->durum[kuyruk[bas++]];
        for (int j = 0; j < dr->ng; j++) {
            int h = dr->g[j].hedef;
            if (h >= 0 && !ulasildi[h]) { ulasildi[h] = 1; kuyruk[son++] = h; }
        }
    }
    for (int i = 0; i < m->ndurum; i++)
        if (!ulasildi[i]) tani(m->durum[i].k, "uyari", "'%s' durumuna baslangictan ulasilamiyor", m->durum[i].ad);
}
```

---

## Alıştırmalar

**1** – Gramerde `olay` bildirimlerini `durum`'lardan sonra yazmaya izin vermek ayrıştırıcıda neyi değiştirir? Denetleyicide?

**2** – `senkronize`'deki iç içe blok atlamasını kaldırırsan (yalnızca `;` ya da `}` görene kadar atla) `cok.prot`'ta ne olur?

**3** – Koşulsuz bir geçişten sonra **koşullu** bir geçiş yazmak da ölü kod. Denetleyici bunu da uyarıyor mu? Ya koşullu bir geçişten sonra aynı koşulla yazılmış ikinci bir geçiş?

**4** – Ulaşılabilirlik analizi koşulları yok sayıyor. Ulaşılabilir görünen ama hiçbir girdide ulaşılamayan bir durum örneği ver.

<details>
<summary>Cevaplar</summary>

**1** – Ayrıştırıcıda hiçbir şey: öğeler zaten herhangi bir sırayla okunuyor (`makine_oku`'daki döngü). Denetleyici de bütün ayrıştırma bittikten sonra çalıştığı için adları her yerden bulabiliyor. Tek geçişte hem ayrıştırıp hem çözümleseydik (C'nin "önce bildir" kuralı gibi) sıra önemli olurdu.

**2** – `durumm Bozuk { }`'de atlama `{`'yi geçip `Bozuk`'un `}`'sinde durur; makinenin ayrıştırıcısı bu `}`'yi makinenin kapanışı sanıp makineyi bitirir. Dosyanın son satırındaki gerçek `}` üst düzeyde beklenmedik olur ve fazladan bir hata çıkar: `'makine', 'mesaj' ya da 'sira' bekleniyordu, '}' bulundu`. Bu mesaj kurtarmanın yan ürünü, gerçek bir hata değil.

**3** – Evet: denetim, önceki geçişlerden herhangi biri aynı olay için **koşulsuzsa** uyarıyor; sonrakinin koşulu olup olmaması önemli değil. Aynı koşulla yazılmış ikinci geçiş için uyarı yok: iki koşulun eşdeğer olduğuna karar vermek genel olarak ifadelerin eşdeğerliğini bilmeyi gerektiriyor. Sözdizimsel olarak aynı iki koşul için basit bir karşılaştırma eklenebilir; tam çözüm bir SMT çözücüsüyle (Faz 19) yapılabilir.

**4** – `degisken n = 0; baslangic durum A { e [n > 0] -> B; }`: `n` hiçbir yerde artmıyorsa B'ye hiç gidilemez, ama analiz koşulu yok saydığı için B'yi ulaşılabilir sayar. Analiz **sağlam** yönde yanılıyor (ulaşılamaz dediği her durum gerçekten ulaşılamaz) ama tam değil; Ders 17.19'daki soyut yorumlama, değişkenlerin aralıklarını izleyerek bu durumu bulabilirdi.

</details>

---

## Kaynaklar

- Terence Parr, *Language Implementation Patterns*, Pragmatic Bookshelf, 2009, Bölüm 2–3.
- Markus Voelter ve diğerleri, *DSL Engineering*, 2013, Bölüm 7 ("Concrete Syntax").
- Elm derleyicisinin hata mesajları üzerine: Evan Czaplicki, "Compiler Errors for Humans", 2015 (çevrimiçi).
- V. I. Levenshtein, "Binary Codes Capable of Correcting Deletions, Insertions, and Reversals", *Soviet Physics Doklady* 10(8), 1966.
- Clang belgeleri, "Expressive Diagnostics".

**Sıradaki ders:** DSL semantiği. Protokol makinelerinin anlamını Faz 17'deki işlemsel semantikle kurallar olarak yazmak; bilinçli anlam kararları (geçiş seçimi, yok sayılan olaylar, taşma ve sıfıra bölme); kuralların birebir çevirisi olan referans yorumlayıcı.
