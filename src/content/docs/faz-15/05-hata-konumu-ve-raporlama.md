---
title: "15.5 Hata konumu ve raporlama"
description: "Bir derleyicinin kullanıcıyla konuştuğu tek yer: hata mesajları. Konum bilgisinin token'lardan AST düğümlerine taşınması ve iki konumun birleştirilmesi; satır ve sütunun bayt konumundan bulunması; Clang tarzı mesaj: dosya:satır:sütun, renkli tür etiketi, kaynak satırı, işlecin altında ^ ve işlenenlerin altında ~ aralıkları, eksik token için düzeltme önerisi, ve 'eşleşmesi gereken ( burada' gibi notlar; ANSI renk kodları ve isatty; aynı hatalı dosyalarda MiniC ile Clang'ın çıktılarının yan yana karşılaştırması; ve UTF-8 karakterlerin imleci neden kaydırdığı."
---

Bir derleyicinin en çok okunan çıktısı hata mesajları. Doğru bir program bir kez derlenip unutuluyor; yanlış bir program ise düzeltilene kadar defalarca derleniyor, ve her seferinde programcı derleyicinin söylediğini okuyor. Clang'ın GCC karşısındaki ilk büyük avantajı daha hızlı ya da daha iyi kod üretmesi değil, **daha iyi hata mesajları** vermesiydi (2010 civarında GCC'nin mesajları "error: expected ';' before '}' token" ile sınırlıydı, ve GCC sonraki sürümlerde Clang'ın biçimini benimsedi).

İyi bir hata mesajı üç soruyu cevaplıyor: **nerede**, **ne** ve **ne yapmalıyım**. Bu derste MiniC'nin hata mesajlarını Clang'ınkilere olabildiğince yaklaştıracağız.

---

## 1. Konum

"Nerede" sorusunu cevaplayabilmek için, her token'ın ve her AST düğümünün kaynakta nereden geldiğini bilmesi gerekiyor:

```c
/* ---- konum ---- */
typedef struct { int satir, sutun, ofset, uzunluk; } Konum;
```

Dört alan: insan için **satır** ve **sütun**, makine için **bayt konumu** (`ofset`, kaynağın başından itibaren) ve **uzunluk**. Satır ve sütun, bayt konumundan her zaman hesaplanabilir (satır başlarını sayarak), ama her hatada bunu yapmamak için lexer onları bir kez hesaplayıp saklıyor (Ders 15.3).

Token'ların konumu lexer'dan geliyor. AST düğümlerininki parser'dan: bir ikili ifadenin konumu, sol işleneninin başından sağ işleneninin sonuna kadar. Parser'ın konum yardımcıları:

```c
/* ---- token akisi ---- */
static Token *tk;
static int i;
static bool panik;                             /* bir sozdizim hatasindan sonra senkronize olana kadar */
bool iz_pratt;
static int iz_derinlik;

static Token *bak(void)   { return &tk[i]; }
static Token *sonraki(void) { return tk[i].tur == T_SON ? &tk[i] : &tk[i + 1]; }
static Token *ilerle(void) { Token *t = &tk[i]; if (t->tur != T_SON) i++; return t; }
static bool kabul(TokTur t) { if (tk[i].tur == t) { i++; return true; } return false; }

static const char *metni(Token *t) {            /* hata mesajlari icin tokenin kaynaktaki yazilisi */
    static char m[4][64]; static int j;
    if (t->tur == T_SON) return "dosya sonu";
    j = (j + 1) % 4;
    snprintf(m[j], sizeof m[j], "%.*s", t->k.uzunluk < 60 ? t->k.uzunluk : 60, kaynak.metin + t->k.ofset);
    return m[j];
}

static Konum kapsa(Konum a, Konum b) {          /* a'nin basindan b'nin sonuna */
    Konum k = a;
    if (b.ofset + b.uzunluk > a.ofset) k.uzunluk = b.ofset + b.uzunluk - a.ofset;
    return k;
}

static Konum onceki_son(void) {                 /* bir onceki tokenin hemen sonu */
    if (i == 0) return tk[0].k;
    Konum k = tk[i - 1].k;
    k.sutun += k.uzunluk; k.ofset += k.uzunluk; k.uzunluk = 1;
    return k;
}
```

`kapsa`, iki konumu birleştiriyor: `a + b * c` düğümünün aralığı `a`'nın başından `c`'nin sonuna. `onceki_son` ise **bir önceki token'ın hemen sonrasını** döndürüyor. Eksik bir noktalı virgülü bir sonraki satırın başında değil, bir önceki satırın sonunda göstermek için. `metni`, bir token'ın kaynaktaki yazılışını veriyor, böylece mesajlarda `T_AD` yerine `bool` yazabiliyoruz.

---

## 2. Mesajın biçimi

```c
/* ---- kaynak satirini ve altini cizmeyi yazmak ----
   imlec: '^' konacak yer; araliklar: '~' ile altlari cizilecek kaynak parcalari (ayni satirdaysa);
   duzeltme: imlecin altina yazilacak oneri (orn. eksik ';'). */
static void satiri_goster(Konum imlec, const Konum *araliklar, int n, const char *duzeltme) {
    const char *bas = kaynak.metin + imlec.ofset;
    while (bas > kaynak.metin && bas[-1] != '\n') bas--;
    const char *son = kaynak.metin + imlec.ofset;
    while (*son && *son != '\n') son++;
    int sb = (int)(bas - kaynak.metin), boy = (int)(son - bas);
    fprintf(stderr, "%5d | %.*s\n", imlec.satir, boy, bas);
    /* alt satir: her kaynak baytina karsilik bir isaret; sekmeler aynen kalir ki hizalama bozulmasin */
    char alt[1024];
    int m = boy + 1 < (int)sizeof alt ? boy + 1 : (int)sizeof alt - 1;
    for (int i = 0; i < m; i++) alt[i] = i < boy && bas[i] == '\t' ? '\t' : ' ';
    for (int j = 0; j < n; j++)
        for (int i = araliklar[j].ofset - sb; i < araliklar[j].ofset - sb + araliklar[j].uzunluk; i++)
            if (i >= 0 && i < m) alt[i] = '~';
    int ik = imlec.ofset - sb;
    for (int i = ik + 1; i < ik + imlec.uzunluk && i < m; i++) alt[i] = '~';
    if (ik >= 0 && ik < m) alt[ik] = '^';
    int sonu = m;
    while (sonu > 0 && (alt[sonu - 1] == ' ' || alt[sonu - 1] == '\t')) sonu--;
    fprintf(stderr, "      | ");
    for (int i = 0; i < sonu; i++) {
        bool isaret = alt[i] == '^' || alt[i] == '~';
        if (isaret) fprintf(stderr, "%s%c%s", YESIL, alt[i], SIFIRLA); else fputc(alt[i], stderr);
    }
    fputc('\n', stderr);
    if (duzeltme) {
        fprintf(stderr, "      | ");
        for (int i = 0; i < ik && i < m; i++) fputc(alt[i] == '\t' ? '\t' : ' ', stderr);
        fprintf(stderr, "%s%s%s\n", YESIL, duzeltme, SIFIRLA);
    }
}

static void mesaj(Konum k, const Konum *araliklar, int n, const char *duzeltme,
                  const char *tur, const char *renk, const char *bicim, va_list ap) {
    fprintf(stderr, "%s%s:%d:%d: %s%s:%s %s", KALIN, kaynak.ad, k.satir, k.sutun, renk, tur, SIFIRLA, KALIN);
    vfprintf(stderr, bicim, ap);
    fprintf(stderr, "%s\n", SIFIRLA);
    satiri_goster(k, araliklar, n, duzeltme);
}

static void hata_sayaci(void) {
    if (++hata_sayisi >= 20) { fprintf(stderr, "cok fazla hata, duruluyor\n"); exit(1); }
}

void hata(Konum k, const char *bicim, ...) {
    va_list ap; va_start(ap, bicim);
    mesaj(k, NULL, 0, NULL, "hata", KIRMIZI, bicim, ap);
    va_end(ap);
    hata_sayaci();
}

/* ikili bir islecin hatasi: imlec islecte, iki islenenin alti cizili */
void hata_aralikli(Konum imlec, Konum a, Konum b, const char *bicim, ...) {
    Konum r[2] = { a, b };
    va_list ap; va_start(ap, bicim);
    mesaj(imlec, r, 2, NULL, "hata", KIRMIZI, bicim, ap);
    va_end(ap);
    hata_sayaci();
}

/* eksik bir token: imlecin altina eklenmesi gereken metni yaz */
void hata_duzeltmeli(Konum k, const char *ekle, const char *bicim, ...) {
    va_list ap; va_start(ap, bicim);
    mesaj(k, NULL, 0, ekle, "hata", KIRMIZI, bicim, ap);
    va_end(ap);
    hata_sayaci();
}

void uyari(Konum k, const char *bicim, ...) {
    va_list ap; va_start(ap, bicim);
    mesaj(k, NULL, 0, NULL, "uyari", MOR, bicim, ap);
    va_end(ap);
    uyari_sayisi++;
}

void not_(Konum k, const char *bicim, ...) {
    va_list ap; va_start(ap, bicim);
    mesaj(k, NULL, 0, NULL, "not", CAMGOBEGI, bicim, ap);
    va_end(ap);
}
```

Bir mesaj dört parçadan oluşuyor:

1. **Başlık**: `dosya:satır:sütun: tür: mesaj`. Bu biçim keyfi değil: GCC, Clang, Rust ve Go aynı biçimi kullanıyor, ve editörler (VS Code, Vim, Emacs) bu satırı tanıyıp tıklanabilir bir bağlantıya çeviriyor.
2. **Kaynak satırı**, olduğu gibi.
3. **İşaret satırı**: imlecin altında `^`, ilgili aralıkların altında `~`. Burada bir incelik var: kaynak satırında bir sekme (`\t`) varsa, işaret satırında da **aynı yerde** bir sekme olmalı. Sekmenin ekranda kaç sütun kapladığını bilmiyoruz (2, 4 ya da 8), ama iki satırda aynı yerde olursa hizalama korunuyor.
4. İsteğe bağlı bir **düzeltme önerisi**: imlecin altına eklenmesi gereken metin. Clang buna **fix-it** diyor, ve bazı editörler bunu tek tıklamayla uygulayabiliyor.

Ardından gelen **notlar** (`not:`) ayrı mesajlar, ama bir hataya bağlı: "bu fonksiyon burada bildirildi", "eşleşmesi gereken `(` burada". Bir hatanın nedeni çoğu zaman başka bir yerde; not, programcıyı oraya götürüyor.

---

## 3. Renkler

Renkler, bir terminale özel kontrol dizileriyle (ANSI kaçış kodları) yazılıyor: `ESC [ 1 ; 31 m` "bundan sonrası kalın ve kırmızı", `ESC [ 0 m` "normale dön" demek. `ESC`, 27 numaralı karakter (`\033`).

```c
/* ---- renkler ---- */
#define KALIN   (renkli ? "\033[1m" : "")
#define KIRMIZI (renkli ? "\033[1;31m" : "")
#define MOR     (renkli ? "\033[1;35m" : "")
#define CAMGOBEGI (renkli ? "\033[1;36m" : "")
#define YESIL   (renkli ? "\033[1;32m" : "")
#define SIFIRLA (renkli ? "\033[0m" : "")
```

Renkler yalnızca çıktı bir **terminale** gidiyorsa açılıyor: `isatty(2)` standart hata akışının bir terminal olup olmadığını söylüyor (Ders 10). Çıktı bir dosyaya ya da bir boruya yönlendirilmişse kaçış kodları istenmiyor, çünkü orada okunmuyorlar, bozuk karakterler olarak görünüyorlar. `-renkli` bayrağı renkleri zorla açıyor. Bunun içinde ne olduğunu `cat -v` ile görebiliriz (`^[`, ESC karakteri):

```
$ ./minic -renkli ornekler/noktali.c 2>&1 | head -3 | cat -v
^[[1mornekler/noktali.c:2:14: ^[[1;31mhata:^[[0m ^[[1m';' bekleniyordu (bildirimden sonra)^[[0m
    2 |     int x = 1
      |              ^[[1;32m^^[[0m
```

Clang aynı kuralı izliyor (`-fcolor-diagnostics` ile zorlanıyor), ve `TERM=dumb` olan terminallerde de renkleri kapatıyor. `main.c`'deki denetim bunu yapıyor.

---

## 4. MiniC ve Clang, yan yana

Sözdizimi hataları:

```c
int main(void) {
    int x = 1
    int y = (x + 2;
    return x
}
```

```
$ ./minic ornekler/noktali.c
ornekler/noktali.c:2:14: hata: ';' bekleniyordu (bildirimden sonra)
    2 |     int x = 1
      |              ^
      |              ;
ornekler/noktali.c:3:19: hata: ')' bekleniyordu (parantezli ifadenin sonunda)
    3 |     int y = (x + 2;
      |                   ^
      |                   )
ornekler/noktali.c:3:13: not: eslesmesi gereken '(' burada
    3 |     int y = (x + 2;
      |             ^
ornekler/noktali.c:4:13: hata: ';' bekleniyordu (return'den sonra)
    4 |     return x
      |             ^
      |             ;
```

```
$ clang -fsyntax-only ornekler/noktali.c
ornekler/noktali.c:2:14: error: expected ';' at end of declaration
    2 |     int x = 1
      |              ^
      |              ;
ornekler/noktali.c:3:19: error: expected ')'
    3 |     int y = (x + 2;
      |                   ^
ornekler/noktali.c:3:13: note: to match this '('
    3 |     int y = (x + 2;
      |             ^
ornekler/noktali.c:4:13: error: expected ';' after return statement
    4 |     return x
      |             ^
      |             ;
3 errors generated.
```

Neredeyse aynı. Üç hata da aynı satır ve sütunda, aynı düzeltme önerisiyle. Fark mesajların sözcüklerinde: Clang `expected ';' at end of declaration` derken MiniC `bildirimden sonra` diyor. Bu sözcükler parser'ın **hangi kuralda** olduğunu anlatıyor; `bekle`'nin ikinci argümanı tam olarak bunun için var.

Anlamsal hatalar (Ders 15.13–15.16'da yazacağımız denetimler):

```c
int topla(int a, int b) { return a + b; }
int main(void) {
	char *s = "merhaba";
	int x = topla(1, 2, 3);
	x = s * 2 + x;
	x = topla(x, s);
	return x;
}
```

```
$ ./minic ornekler/konum.c
ornekler/konum.c:4:10: hata: 'topla' 2 arguman bekliyor, 3 verildi
    4 | 	int x = topla(1, 2, 3);
      | 	        ^~~~~~~~~~~~~~
ornekler/konum.c:1:5: not: 'topla' burada bildirildi
    1 | int topla(int a, int b) { return a + b; }
      |     ^~~~~
ornekler/konum.c:5:8: hata: '*' islecinin islenenleri gecersiz ('char *' ve 'int')
    5 | 	x = s * 2 + x;
      | 	    ~ ^ ~
ornekler/konum.c:6:15: hata: 'topla' cagrisinin 2. argumani: isaretciden tamsayiya ('char *' -> 'int') ortuk donusum yok; bir cast kullan
    6 | 	x = topla(x, s);
      | 	             ^
ornekler/konum.c:1:22: not: 'b' parametresine aktariliyor
    1 | int topla(int a, int b) { return a + b; }
      |                      ^
3 hata uretildi.
```

```
$ clang -fsyntax-only ornekler/konum.c
ornekler/konum.c:4:22: error: too many arguments to function call, expected 2, have 3
    4 |         int x = topla(1, 2, 3);
      |                 ~~~~~       ^
ornekler/konum.c:1:5: note: 'topla' declared here
    1 | int topla(int a, int b) { return a + b; }
      |     ^     ~~~~~~~~~~~~
ornekler/konum.c:5:8: error: invalid operands to binary expression ('char *' and 'int')
    5 |         x = s * 2 + x;
      |             ~ ^ ~
ornekler/konum.c:6:15: error: incompatible pointer to integer conversion passing 'char *' to parameter of type 'int' [-Wint-conversion]
    6 |         x = topla(x, s);
      |                      ^
ornekler/konum.c:1:22: note: passing argument to parameter 'b' here
    1 | int topla(int a, int b) { return a + b; }
      |                      ^
3 errors generated.
```

`s * 2` hatasında iki derleyici de imleci **işlecin** üzerine koyuyor ve iki işleneni `~` ile işaretliyor (`~ ^ ~`). Bunun için ikili ifade düğümleri işlecin konumunu ayrıca saklıyor (`Dugum.ik`), ve semantik analiz bu tür hataları `hata_aralikli` ile raporluyor. Argüman sayısı hatasında Clang daha keskin: imleci **fazla olan** argümana koyuyor (`3`'ün altına) ve fonksiyonun adının altını çiziyor; MiniC bütün çağrının altını çiziyor. Bu ve benzeri incelikler Alıştırma 1'in konusu.

Bir fark daha var: MiniC, bir dosyada sözdizimi hatası varsa semantik analize **geçmiyor**. Clang geçiyor, ve iki türden hataları birlikte raporluyor. Bunun bedeli, hatalı bir ağaç üzerinde çalışan semantik analizin anlamsız hatalar üretme riski; Ders 15.10'da bunu tartışacağız.

---

## 5. Bayt, karakter, sütun

Sütun numarası ne sayıyor? MiniC'de (ve Clang'da) **baytları**. ASCII'de bayt ile karakter aynı şey, ama UTF-8'de değil: `ç`, `ğ`, `ü` ikişer bayt.

```
$ ./minic ornekler/utf8.c
ornekler/utf8.c:1:48: hata: '*' islecinin islenenleri gecersiz ('char *' ve 'int')
    1 | int main(void) { char *s = "çğü"; int x = s * 2; return x; }
      |                                              ~ ^ ~
$ clang -fsyntax-only ornekler/utf8.c
ornekler/utf8.c:1:48: error: invalid operands to binary expression ('char *' and 'int')
    1 | int main(void) { char *s = "çğü"; int x = s * 2; return x; }
      |                                           ~ ^ ~
```

İki derleyici de 48. sütun diyor (ikisi de bayt sayıyor), ama MiniC'nin `~ ^ ~` işaretleri üç sütun sağa kaymış: dizgideki üç Türkçe harf altı bayt, ama ekranda üç sütun. Clang işaret satırını **ekran sütunlarına** göre çiziyor. Bunu düzeltmek, her baytın bir UTF-8 karakterin devamı olup olmadığına bakmayı gerektiriyor (Alıştırma 3). Ekran genişliği konusu bununla da bitmiyor: bazı karakterler (Çince, emoji) ekranda **iki** sütun kaplıyor, ve birleşik aksanlar sıfır.

---

## Alıştırmalar

**1** – Argüman sayısı hatasını Clang gibi göster: imleç fazla olan ilk argümanın üzerinde (ya da eksikse kapanan parantezde), fonksiyon adının altı `~` ile çizili. Hangi bilgileri `cagri` fonksiyonuna taşıman gerekiyor?

**2** – `-Werror` bayrağı ekle: uyarılar hata sayılsın ve program derlenmesin. Clang bunun bir ince ayarını da sunuyor: `-Werror=sign-compare` yalnızca bir uyarıyı hataya çeviriyor. Bunu MiniC'de nasıl düzenlersin?

**3** – `satiri_goster`'i UTF-8 uyumlu yap: bir UTF-8 devam baytı (`10xxxxxx` biçimindeki, yani `(c & 0xC0) == 0x80` olan) için işaret satırına hiçbir şey yazma. `ornekler/utf8.c` ile dene.

**4** – Clang `-fdiagnostics-format=sarif` ile hataları JSON tabanlı bir biçimde (SARIF) üretebiliyor. Bir derleyicinin mesajlarını makinelerin de okuyabileceği bir biçimde üretmesi neden yararlı? Hangi araçlar bunu kullanır?

<details>
<summary>Cevaplar</summary>

**1** – `cagri`, argümanların düğümlerine zaten sahip (`d->b` listesi). Fazla argüman varsa imleç `ft->param_sayisi`'nci argümanın (sıfırdan sayarak) konumu, eksikse kapanan parantezin konumu olmalı; bunun için parser'ın `D_CAGRI` düğümüne `)`'nin konumunu da yazması gerekiyor. Fonksiyon adının aralığı ise `D_CAGRI` düğümünün başından adın uzunluğu kadar. Sonra `hata_aralikli(imlec, ad_araligi, bos, ...)`.

**2** – `main.c`'de bir `uyarilar_hata` bayrağı; `uyari` fonksiyonu bu bayrak açıksa `hata` gibi davranıp `hata_sayisi`'ni artırsın. Seçici sürüm için her uyarıya bir **ad** vermek gerekiyor (`uyari(k, "sign-compare", ...)`), ve bir tablo hangi adların hataya çevrildiğini tutuyor. Clang'ın her uyarısının köşeli parantez içindeki adı (`[-Wsign-compare]`) bu tablonun anahtarı.

**3** – İşaret satırını doldururken her `i` için `((unsigned char)bas[i] & 0xC0) == 0x80` ise o baytı atla (çıktıya ne boşluk ne işaret yaz). Böylece her **karakter** işaret satırında bir sütun kaplıyor. `ornekler/utf8.c`'de `~ ^ ~` üç sütun sola kayarak Clang'ınkiyle aynı yere geliyor. Çift genişlikli karakterler için `wcwidth` gibi bir tablo gerekiyor.

**4** – Editörler, sürekli tümleştirme (CI) sistemleri ve kod inceleme araçları hataları **yapısal** olarak işlemek istiyor: GitHub'ın kod tarama sonuçları, VS Code'un "Problems" paneli, statik analiz panoları. Metin mesajlarını düzenli ifadelerle ayrıştırmak kırılgan (mesajın sözcükleri bir sürümden diğerine değişebilir); SARIF ise konumu, aralıkları, düzeltme önerilerini ve kural adını ayrı alanlarda taşıyor. Dil sunucuları (Language Server Protocol) da aynı bilgiyi editörlere yapısal olarak gönderiyor.

</details>

---

## Kaynaklar

- Clang belgeleri, "Expressive Diagnostics" (clang.llvm.org/diagnostics.html).
- Chris Lattner, "Amazing feats of Clang Error Recovery", LLVM Blog, 2010.
- Robert Nystrom, *Crafting Interpreters*, Bölüm 4.1.1 ("Error handling").
- ECMA-48, "Control Functions for Coded Character Sets" (ANSI kaçış kodları).
- OASIS, *Static Analysis Results Interchange Format (SARIF) Version 2.1.0*, 2020.

**Sıradaki ders:** Özyinelemeli iniş. Gramerden fonksiyona birebir çeviri, LL(1) koşulu, ve FIRST ile FOLLOW kümelerini hesaplayan bir program.
