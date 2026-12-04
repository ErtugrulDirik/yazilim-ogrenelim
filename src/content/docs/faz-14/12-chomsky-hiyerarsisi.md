---
title: "14.12 Chomsky hiyerarşisi ve özet"
description: "Fazın dört makinesini ve dört gramer türünü tek merdivende toplamak: düzenli, bağlamdan bağımsız, bağlama duyarlı ve kısıtsız gramerler; dört tipi de aynı yeniden yazma motoruyla çalıştıran bir C programı (sonu ab ile bitenler, aⁿbⁿ, aⁿbⁿcⁿ, a^(2^k)); her basamağın makinesi, karar verilebilirliği ve katı kapsamaların tanıkları; bir derleyicinin aşamalarının merdivene eşlenmesi: DFA olan lexer, PDA olan parser, sembol tablosu gerektiren semantik analiz ve kararsız çalışma zamanı özellikleri, dördünü ayrı ayrı yakalayan küçük bir derleyici; sınırların karıştığı yerler: C'nin typedef sorunu ve 1024 derinlikte kesilen C++ şablon hesaplaması; fazın özeti ve Faz 15'e köprü."
---

Bu fazda dört makine kurduk: Ders 14.2'deki DFA, Ders 14.9'daki yığınlı otomat, Ders 14.10'daki Turing makinesi, ve aralarında bir de Ders 14.10'da $a^nb^nc^n$'yi tanırken girdinin dışına hiç çıkmayan makine. Dört de gramer türü gördük: düzenli ifadeler (Ders 14.4), bağlamdan bağımsız gramerler (Ders 14.7), ve bu derste tanışacağımız iki tür daha. Noam Chomsky 1956'da bunları dilbilim için tek bir **merdivende** topladı. Merdiven bir derleyicinin de iskeleti: Faz 15'te yazacağımız MiniC derleyicisinin her aşaması merdivenin belirli bir basamağında çalışıyor, ve aşamaların neden **o sırayla** ve **o araçlarla** yazıldığını merdiven açıklıyor.

---

## 1. Dört gramer tipi

Bir gramerin kuralları genel olarak $\alpha \to \beta$ biçiminde: $\alpha$ ve $\beta$ değişken ve uç simgelerden oluşan dizgiler, ve bir türetme adımı bir dizginin içindeki bir $\alpha$'yı $\beta$ ile değiştiriyor. Chomsky, gramerleri kurallarına konan **kısıtlara** göre dört tipe ayırdı:

| tip | ad | kural biçimi | makine |
|---|---|---|---|
| 3 | düzenli | $A \to aB$, $A \to a$, $A \to \varepsilon$ | DFA / NFA (Ders 14.2–14.3) |
| 2 | bağlamdan bağımsız | $A \to \beta$ (solda tek değişken) | yığınlı otomat (Ders 14.9) |
| 1 | bağlama duyarlı | $\alpha \to \beta$, $\lvert\alpha\rvert \le \lvert\beta\rvert$ (hiçbir kural kısaltmıyor) | doğrusal sınırlı otomat |
| 0 | kısıtsız | $\alpha \to \beta$, hiçbir kısıt yok | Turing makinesi (Ders 14.10) |

Tip 1'in adı, kuralların eşdeğer bir biçiminden geliyor: $\gamma A \delta \to \gamma \beta \delta$, yani $A$ yalnızca $\gamma$ ve $\delta$ **bağlamında** $\beta$'ya dönüşebiliyor. Tip 2'de $A$'nın komşularına bakılmıyor: kural her bağlamda uygulanabiliyor.

**Doğrusal sınırlı otomat** (linear bounded automaton, LBA), şeridin yalnızca girdinin bulunduğu hücrelerini kullanabilen bir Turing makinesi. Ders 14.10'daki $a^nb^nc^n$ makinesi tam olarak böyleydi: harfleri işaretliyordu ama girdinin dışına hiç yazmıyordu.

Tip 0 en genel durum, ve bir dizgi yeniden yazma sistemini çalıştıran program, kurallar ne olursa olsun aynı. Aşağıdaki program dört tip için tek bir motor: kurallar `sol>sag` metinleri, büyük harfler değişken, küçükler uç simge. `S`'den başlayıp her konumda her kuralı deneyerek genişlik öncelikli türetiyor, ve uzunluğu bir sınırı aşan biçimleri atıyor.

```c
/* turet.c: Chomsky'nin dort gramer tipi icin tek bir motor. Bir gramer, "sol>sag" yeniden yazma
   kurallarinin listesi; buyuk harfler degisken, kucukler uc simge. S'den baslayip bicim uzunlugu
   SINIR'i gecmeyen her turetmeyi genislik oncelikli dener, uzunlugu UC'yi gecmeyen uc dizgileri yazar. */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

enum { KAPASITE = 1 << 22 };
static char *kume[KAPASITE];          /* acik adresli kiyim tablosu: gorulen bicimler */
static char *kuyruk[KAPASITE];
static int kn;

static unsigned kiyim(const char *s) { unsigned h = 2166136261u; while (*s) h = (h ^ (unsigned char)*s++) * 16777619u; return h; }
static int ekle(const char *s) {     /* yeniyse 1 */
    unsigned i = kiyim(s) & (KAPASITE - 1);
    while (kume[i]) { if (!strcmp(kume[i], s)) return 0; i = (i + 1) & (KAPASITE - 1); }
    kume[i] = strdup(s); kuyruk[kn++] = kume[i];
    return 1;
}
static int uc_mu(const char *s) { for (; *s; s++) if (*s >= 'A' && *s <= 'Z') return 0; return 1; }
static int kisa_once(const void *a, const void *b) {
    const char *x = *(char *const *)a, *y = *(char *const *)b;
    size_t m = strlen(x), n = strlen(y);
    return m != n ? (m < n ? -1 : 1) : strcmp(x, y);
}

static void turet(const char *ad, const char *kurallar, int sinir, int uc_siniri) {
    char sol[32][16], sag[32][16]; int r = 0;
    char kopya[512]; strcpy(kopya, kurallar);
    for (char *k = strtok(kopya, " "); k; k = strtok(NULL, " ")) {
        char *ok = strchr(k, '>'); *ok = 0;
        strcpy(sol[r], k); strcpy(sag[r], ok + 1); r++;
    }
    memset(kume, 0, sizeof kume); kn = 0;
    ekle("S");
    char *uclar[4096]; int un = 0;
    for (int i = 0; i < kn; i++) {
        const char *b = kuyruk[i];
        if (uc_mu(b)) { if ((int)strlen(b) <= uc_siniri) uclar[un++] = (char *)b; continue; }
        int bn = strlen(b);
        for (int k = 0; k < r; k++) {
            int sn = strlen(sol[k]), gn = strlen(sag[k]);
            if (bn - sn + gn > sinir) continue;
            for (const char *p = strstr(b, sol[k]); p; p = strstr(p + 1, sol[k])) {
                char yeni[64];
                int o = p - b;
                memcpy(yeni, b, o); memcpy(yeni + o, sag[k], gn); strcpy(yeni + o + gn, p + sn);
                ekle(yeni);
            }
        }
    }
    qsort(uclar, un, sizeof *uclar, kisa_once);
    printf("%s: %d bicim, %d uc dizgi:", ad, kn, un);
    for (int i = 0; i < un && i < 12; i++) printf(" %s", *uclar[i] ? uclar[i] : "ε");
    printf(un > 12 ? " ...\n" : "\n");
}

int main(void) {
    /* tip 3, duzenli (sag dogrusal): a ve b'lerden olusan, "ab" ile biten dizgiler */
    turet("tip 3", "S>aS S>bS S>aA A>b", 7, 4);
    /* tip 2, baglamdan bagimsiz: a^n b^n */
    turet("tip 2", "S>aSb S>ab", 12, 12);
    /* tip 1, baglama duyarli (hicbir kural kisaltmiyor): a^n b^n c^n */
    turet("tip 1", "S>aSBC S>aBC CB>BC aB>ab bB>bb bC>bc cC>cc", 12, 12);
    /* tip 0, kisitsiz (silen kurallar var): a^(2^k) */
    turet("tip 0", "S>ACaB Ca>aaC CB>DB CB>E aD>Da AD>AC aE>Ea AE>", 12, 12);
}
```

```
$ clang -std=c23 -O2 -o turet turet.c && ./turet
tip 3: 253 bicim, 7 uc dizgi: ab aab bab aaab abab baab bbab
tip 2: 12 bicim, 6 uc dizgi: ab aabb aaabbb aaaabbbb aaaaabbbbb aaaaaabbbbbb
tip 1: 106 bicim, 4 uc dizgi: abc aabbcc aaabbbccc aaaabbbbcccc
tip 0: 50 bicim, 3 uc dizgi: aa aaaa aaaaaaaa
```

Dört gramerin dört dili:

- **Tip 3**: `ab` ile biten dizgiler. Her kural tek bir uç simge ve **en fazla bir** değişken üretiyor, ve değişken hep sonda: bir türetme, bir DFA'nın soldan sağa okuyuşunun kaydı (değişkenler durumlar).
- **Tip 2**: $a^nb^n$. `S>aSb` kuralı uçlara eşzamanlı ekliyor: Ders 14.6'nın pompalama önsavına göre hiçbir DFA'nın yapamadığı şey.
- **Tip 1**: $a^nb^nc^n$. `S` önce $a^n(BC)^n$ üretiyor, sonra `CB>BC` kuralı (bir **komşuya bakan** kural) `B`'leri sola, `C`'leri sağa taşıyor; `aB>ab` gibi kurallar bir `B`'yi ancak solunda bir uç simge varken uç simgeye çeviriyor. 106 ara biçim, 4 uç dizgi.
- **Tip 0**: $a^{2^k}$. `A` ve `B` şeridin iki ucu, `C` sağa doğru yürüyüp her `a`'yı ikiye katlıyor, `D` başa dönüyor, `E` ise işi bitirip `AE>` kuralıyla (boş sağ taraf) **siliniyor**. Silen kurallar tip 1'de yasak.

### Neden tip 1'de üyelik karar verilebilir

Motor, uzunluğu sınırı aşan biçimleri attı. Tip 1 ve tip 2'de bu **güvenli**: hiçbir kural bir biçimi kısaltmadığı için, uzunluğu $|w|$'den büyük bir biçimden $w$ hiçbir zaman türetilemez. Uzunluğu $|w|$'yi geçmeyen biçimlerin sayısı sonlu, dolayısıyla genişlik öncelikli arama her zaman biter: "$w$ bu gramerden türer mi?" sorusuna her zaman karar verilir. Bağlama duyarlı dillerin hepsi karar verilebilir (ama bu yöntem üstel zaman alıyor; problem genel olarak PSPACE-tam).

Tip 0'da aynı budama **kanıt değil**: `AE>` gibi bir silen kural, uzun bir ara biçimden kısa bir uç dizgiye götürebilir. Yukarıda tip 0 için de bir sınır koyduk, ve bu yüzden çıktı yalnızca "bu sınır içinde bulunanlar": $a^{16}$, 12'den uzun ara biçimler gerektirdiği için listede yok. Tip 0 gramerler tam olarak Turing makinelerinin tanıdığı dilleri üretiyor, ve onlar için üyeliğe Ders 14.11'e göre genel olarak karar verilemez.

---

## 2. Merdiven

Dört tipin tanıdığı dil sınıfları iç içe:

$$\text{düzenli} \subsetneq \text{bağlamdan bağımsız} \subsetneq \text{bağlama duyarlı} \subsetneq \text{karar verilebilir} \subsetneq \text{tanınabilir (tip 0)}$$

Her kapsama **katı**, ve her basamağın bir tanığını bu fazda gördük:

| basamak | tanık: bir alttakinde olmayan dil | kanıtı |
|---|---|---|
| bağlamdan bağımsız, düzenli değil | $a^nb^n$, dengeli parantezler | pompalama, Myhill–Nerode (Ders 14.6) |
| bağlama duyarlı, bağlamdan bağımsız değil | $a^nb^nc^n$, $\{ww\}$ | bağlamdan bağımsız diller için pompalama (Alıştırma 2) |
| karar verilebilir, bağlama duyarlı değil | (köşegen yöntemiyle kurulan bir dil) | bağlama duyarlı gramerleri sıralayıp köşegen (Alıştırma 3) |
| tanınabilir, karar verilebilir değil | HALT | köşegen (Ders 14.11) |
| tanınabilir değil | $\overline{\text{HALT}}$ | Ders 14.11, bölüm 2 |

Merdivenin her basamağında makine biraz daha güçleniyor, ve karşılığında makine **hakkında** sorulabilecek soruların daha azı cevaplanabiliyor:

| | düzenli | bağlamdan bağımsız | bağlama duyarlı | tip 0 |
|---|---|---|---|---|
| üyelik ($w \in L$?) | $O(n)$ | $O(n^3)$ (CYK), deterministikse $O(n)$ | karar verilebilir, PSPACE-tam | karar verilemez |
| boşluk ($L = \emptyset$?) | karar verilebilir | karar verilebilir | karar verilemez | karar verilemez |
| denklik ($L_1 = L_2$?) | karar verilebilir (Ders 14.5) | karar verilemez | karar verilemez | karar verilemez |
| kesişim altında kapalı mı? | evet (çarpım otomatı) | **hayır** | evet | evet |
| tümleme altında kapalı mı? | evet | **hayır** | evet (Immerman–Szelepcsényi, 1988) | **hayır** |

Bağlamdan bağımsız dillerin kesişim altında kapalı olmaması somut: $\{a^nb^nc^m\}$ ve $\{a^mb^nc^n\}$ ikisi de bağlamdan bağımsız, kesişimleri $a^nb^nc^n$ değil.

---

## 3. Bir derleyicinin merdiveni

Bir programlama dilinin "geçerli programlar" kümesi bir dil. Hangi basamakta? C için cevap, gereksinimlere göre değişiyor:

- "Token'lar doğru yazılmış mı?" (`3x`, `@`): **düzenli**. Her token tipi bir düzenli ifade, lexer onların birleşiminin DFA'sı (Ders 14.2, 14.4).
- "Parantezler dengeli mi, her `if`'in bir koşulu var mı?": **bağlamdan bağımsız**. Gramer (Ders 14.7), parser bir PDA (Ders 14.9).
- "Her değişken kullanılmadan önce bildirilmiş mi, tipler uyuşuyor mu?": bağlamdan bağımsız **değil**. "Bildir, sonra kullan", $\{w \ldots w\}$ biçiminde bir eşleşme istiyor: bildirilen ad, uzak bir yerde **aynen** tekrarlanmalı. Bu, $\{ww\}$'nin dilidir, ve bağlamdan bağımsız diller için pompalama önsavı bunu dışlıyor. Bağlama duyarlı bir dil, ama kimse bunu bir gramerle yazmıyor: bir **sembol tablosuyla** denetliyor.
- "Program sıfıra böler mi, bir dizinin dışına yazar mı, durur mu?": Ders 14.11'e göre **karar verilemez**. Derleyici ancak yaklaşık cevaplar verebiliyor; asıl cevabı programın çalışması veriyor.

Derleyiciler bu yüzden aşamalara ayrılıyor, ve her aşama işini görebilen **en zayıf** makineyi kullanıyor. Zayıf makine hızlı ve analiz edilebilir: lexer her karakteri bir kez okuyor, LR parser her token'ı sabit işle işliyor, ve bu aşamaların doğruluğu hakkında (gramer belirsiz mi, iki lexer denk mi) sorular sorabiliyoruz. Güçlü makineyi yalnızca gerektiği yerde kullanıyoruz.

Aşağıdaki küçük derleyici, bir değişken bildirme ve atama dili için dört aşamayı gösteriyor. Lexer elle yazılmış bir DFA. Ayrıştırıcı özyinelemeli iniş (Ders 14.7), ve **aynı** ayrıştırıcı üç kipte çalışıyor: yalnızca sözdizimi; sözdizimi artı sembol tablosu; ve artı değerler (bir yorumlayıcı, Faz 15'teki gibi). Her örnek, hatasını görebilen ilk aşamada duruyor.

```c
/* asamalar.c: kucuk bir dil icin dort asama, her biri Chomsky merdiveninin bir basamaginda.
   program := { "int" ID ";" | ID "=" ifade ";" }
   ifade := terim { ("+"|"-") terim }   terim := carpan { ("*"|"/") carpan }
   carpan := SAYI | ID | "(" ifade ")" */
#include <ctype.h>
#include <setjmp.h>
#include <stdio.h>
#include <string.h>

/* ---- 1. Lexer: bir DFA (tip 3). Durumlar: 0 bas, 1 sayi, 2 ad. ---- */
typedef enum { T_SAYI, T_AD, T_INT, T_ISARET, T_SON } Tur;
typedef struct { Tur tur; char metin[16]; int sat; } Token;
static Token tk[256]; static int tn;
static char hata[128];

static int lex(const char *s) {
    tn = 0; int sat = 1;
    while (*s) {
        if (*s == '\n') { sat++; s++; continue; }
        if (isspace((unsigned char)*s)) { s++; continue; }
        Token t = { .sat = sat }; int n = 0;
        if (isdigit((unsigned char)*s)) {                        /* durum 1: rakam* */
            while (isdigit((unsigned char)*s)) t.metin[n++] = *s++;
            t.tur = T_SAYI;
        } else if (isalpha((unsigned char)*s)) {                 /* durum 2: harf (harf|rakam)* */
            while (isalnum((unsigned char)*s)) t.metin[n++] = *s++;
            t.tur = strcmp(t.metin, "int") ? T_AD : T_INT;
        } else if (strchr("=+-*/();", *s)) {
            t.metin[n++] = *s++; t.tur = T_ISARET;
        } else {
            snprintf(hata, sizeof hata, "satir %d: tanimsiz karakter '%c'", sat, *s);
            return 0;
        }
        tk[tn++] = t;
    }
    tk[tn] = (Token){ T_SON, "<son>", sat };
    return 1;
}

/* ---- 2-4. Ozyinelemeli inis: ayni ayristirici uc kipte calisiyor. ---- */
enum { SOZDIZIM, ANLAM, CALISTIR };
static int kip, p;
static jmp_buf kacis;
static struct { char ad[16]; int bildirildi; long deger; } tablo[64]; static int tablo_n;

static void dur(const char *bicim, const char *a) {
    snprintf(hata, sizeof hata, bicim, tk[p].sat, a);
    longjmp(kacis, 1);
}
static int esit(const char *m) { return tk[p].tur == T_ISARET && !strcmp(tk[p].metin, m); }
static void bekle(const char *m) { if (!esit(m)) dur("satir %d: '%s' bekleniyordu", m); p++; }
static int bul(const char *ad) {
    for (int i = 0; i < tablo_n; i++) if (!strcmp(tablo[i].ad, ad)) return i;
    return -1;
}

static long ifade(void);
static long carpan(void) {
    if (tk[p].tur == T_SAYI) { long v = 0; sscanf(tk[p].metin, "%ld", &v); p++; return v; }
    if (tk[p].tur == T_AD) {
        int i = bul(tk[p].metin);
        if (kip >= ANLAM && i < 0) dur("satir %d: '%s' bildirilmeden kullanildi", tk[p].metin);
        p++;
        return kip == CALISTIR ? tablo[i].deger : 0;
    }
    if (esit("(")) { p++; long v = ifade(); bekle(")"); return v; }
    dur("satir %d: ifade bekleniyordu, '%s' geldi", tk[p].metin);
    return 0;
}
static long terim(void) {
    long v = carpan();
    while (esit("*") || esit("/")) {
        int bol = esit("/"); p++;
        long w = carpan();
        if (kip == CALISTIR) {
            if (bol && w == 0) dur("satir %d: sifira bolme%s", "");
            v = bol ? v / w : v * w;
        }
    }
    return v;
}
static long ifade(void) {
    long v = terim();
    while (esit("+") || esit("-")) { int eksi = esit("-"); p++; long w = terim(); v = eksi ? v - w : v + w; }
    return v;
}
static void program(void) {
    p = 0; tablo_n = 0;
    while (tk[p].tur != T_SON) {
        if (tk[p].tur == T_INT) {
            p++;
            if (tk[p].tur != T_AD) dur("satir %d: ad bekleniyordu, '%s' geldi", tk[p].metin);
            if (kip >= ANLAM) {
                if (bul(tk[p].metin) >= 0) dur("satir %d: '%s' ikinci kez bildirildi", tk[p].metin);
                strcpy(tablo[tablo_n].ad, tk[p].metin); tablo[tablo_n++].deger = 0;
            }
            p++; bekle(";");
        } else if (tk[p].tur == T_AD) {
            int i = bul(tk[p].metin);
            if (kip >= ANLAM && i < 0) dur("satir %d: '%s' bildirilmeden atandi", tk[p].metin);
            p++; bekle("=");
            long v = ifade();
            if (kip == CALISTIR) tablo[i].deger = v;
            bekle(";");
        } else dur("satir %d: deyim bekleniyordu, '%s' geldi", tk[p].metin);
    }
}

static void derle(const char *ad, const char *kaynak) {
    printf("%-10s ", ad);
    if (!lex(kaynak)) { printf("lexer      : %s\n", hata); return; }
    const char *asama[] = {"parser    ", "semantik  ", "calisma   "};
    for (kip = SOZDIZIM; kip <= CALISTIR; kip++)
        if (setjmp(kacis)) { printf("%s : %s\n", asama[kip], hata); return; }
        else program();
    printf("tamam      :");
    for (int i = 0; i < tablo_n; i++) printf(" %s=%ld", tablo[i].ad, tablo[i].deger);
    printf("\n");
}

int main(void) {
    derle("dogru",    "int x; int y;\nx = 6;\ny = x * (x + 1) / 2;");
    derle("sozcuk",   "int x;\nx = 3 @ 4;");
    derle("sozdizim", "int x;\nx = (3 + ;");
    derle("bildirim", "int x;\nx = y + 1;");
    derle("iki kez",  "int x;\nint x;");
    derle("bolme",    "int x; int y;\ny = 5;\nx = 1 / (y - y);");
}
```

```
$ clang -std=c23 -O2 -o asamalar asamalar.c && ./asamalar
dogru      tamam      : x=6 y=21
sozcuk     lexer      : satir 2: tanimsiz karakter '@'
sozdizim   parser     : satir 2: ifade bekleniyordu, ';' geldi
bildirim   semantik   : satir 2: 'y' bildirilmeden kullanildi
iki kez    semantik   : satir 2: 'x' ikinci kez bildirildi
bolme      calisma    : satir 3: sifira bolme
```

Her hata, merdivenin hatayı **görebilen ilk basamağında** yakalanıyor:

- `@` bir DFA'nın bile tanımadığı bir karakter: lexer.
- `x = (3 + ;` token'ları doğru ama dengesi bozuk: parser. Lexer bu hatayı göremezdi, çünkü parantez dengesi düzenli değil.
- `y`'nin bildirilmemiş olması sözdizimsel olarak kusursuz bir programda: semantik analiz. Bir PDA bunu göremezdi.
- `1 / (y - y)` bütün derleme aşamalarından geçiyor; sıfıra bölme ancak çalışırken ortaya çıkıyor. Bu örnekte bir sabit yayılımı (Ders 16.12) `y - y`'nin 0 olduğunu bulabilirdi; ama Ders 14.11'e göre her sıfıra bölmeyi derleme sırasında bulan bir analiz yok.

### Sınırların karıştığı yerler

Gerçek diller merdivenin basamaklarına bu kadar düzgün oturmuyor. C'nin en ünlü sorunu: `T * x;` dizisi, `T` bir **tür** adıysa bir işaretçi bildirimi, bir **değişken** adıysa bir çarpma ifadesi.

```c
/* tur_mu.c: ayni token dizisi "T * x;", T'nin ne oldugu bilinmeden ayristirilamaz. */
typedef int T;
void bir(void) {
    T * x;          /* T bir tur: x, int'e bir isaretci olarak bildiriliyor */
    (void)x;
}
void iki(void) {
    int T = 6, x = 7;
    T * x;          /* T bir degisken: bir carpma ifadesi, sonucu atiliyor */
}
```

```
$ clang -std=c23 -Wall -Wextra -c tur_mu.c
tur_mu.c:9:7: warning: expression result unused [-Wunused-value]
    9 |     T * x;          /* T bir degisken: bir carpma ifadesi, sonucu atiliyor */
      |     ~ ^ ~
1 warning generated.
$ clang -std=c23 -fsyntax-only -Xclang -ast-dump tur_mu.c | grep -E "FunctionDecl|VarDecl|BinaryOperator"
|-FunctionDecl bir 'void (void)' external-linkage
|   | `-VarDecl used x 'T *'
`-FunctionDecl iki 'void (void)' external-linkage
    | |-VarDecl used T 'int' cinit
    | `-VarDecl used x 'int' cinit
    `-BinaryOperator 'int' '*'
```

Aynı üç token, `bir`'de bir değişken bildirimi (`VarDecl x 'T *'`), `iki`'de bir çarpma (`BinaryOperator '*'`). Parser hangisini seçeceğini bilmek için **sembol tablosuna**, yani semantik analizin bilgisine bakmak zorunda. C derleyicileri bunu "lexer hilesi" (lexer hack) ile çözüyor: lexer, bir adı sembol tablosunda arayıp `typedef` adıysa ona ayrı bir token tipi veriyor. Merdivenin iki basamağı arasında geriye doğru bir bilgi akışı. (Python'un girintisi de benzer bir sınır ihlali: girintilerin dengesi düzenli değil, ve Python'un lexer'ı bir DFA'nın ötesine geçip bir yığın tutarak `INDENT`/`DEDENT` token'ları üretiyor; Alıştırma 4.)

Ters yönde, bazı dillerde **derleme** işlemi merdivenin en üstüne çıkıyor. C++'ın şablon sistemi Turing-tam (Ders 14.10), dolayısıyla bir C++ programının derlenip derlenmeyeceği karar verilemez:

```cpp
// sonsuz.cpp: sablon orneklemesi bir hesaplama; derleyici durmayan hesaplamaya bir sinir koyuyor.
template <unsigned long N> struct Collatz {         // N'den 1'e kac adim?
    static constexpr unsigned long adim = 1 + Collatz<(N % 2 ? 3 * N + 1 : N / 2)>::adim;
};
template <> struct Collatz<1> { static constexpr unsigned long adim = 0; };
static_assert(Collatz<27>::adim == 111);            // derleme sirasinda hesaplandi

template <unsigned long N> struct Sonsuz {          // hic durmayan bir ozyineleme
    static constexpr unsigned long adim = 1 + Sonsuz<N + 1>::adim;
};
static_assert(Sonsuz<0>::adim > 0);
```

```
$ clang++ -std=c++20 -fsyntax-only sonsuz.cpp
sonsuz.cpp:9:47: fatal error: recursive template instantiation exceeded maximum depth of 1024
sonsuz.cpp:9:47: note: use -ftemplate-depth=N to increase recursive template instantiation depth
1 error generated.
```

`Collatz<27>`, derleme sırasında 111 adımda 1'e varıyor ve `static_assert` geçiyor. `Sonsuz<0>` hiç bitmiyor, ve derleyici, Ders 14.11'deki `dene_1000` adayıyla aynı şeyi yapıyor: bir sınır koyuyor (1024 iç içe örnekleme) ve aşılınca "durmuyor" kabul ediyor. Bu sınır **sağlam** değil: 1025 adımda biten geçerli bir program da reddediliyor (`-ftemplate-depth` ile sınırı yükseltmek mümkün). Ama derleyicinin her programda **durması**, her doğru programı kabul etmesinden daha önemli bulunmuş. `constexpr` fonksiyonlar için de aynı türden bir adım sınırı var.

---

## 4. Fazın özeti

| ders | kavram | kurduğumuz araç | ölçtüğümüz / kanıtladığımız |
|---|---|---|---|
| 14.1 | alfabe, dizgi, dil | dil işlemleri, shortlex sıralama | diller sayılamaz, programlar sayılabilir |
| 14.2 | DFA | C23 tamsayı sabiti tanıyıcı (16 durum) | 1236 adayda Clang ile 0 fark |
| 14.3 | NFA, alt küme yapısı | bit kümeli NFA | sondan $n$. simge: $n+1$ yerine $2^n$ durum |
| 14.4 | düzenli ifadeler | Thompson yapısı ve mini regex | geri izleyen $n = 28$'de 5.5 s, Thompson 0.002 ms |
| 14.5 | DFA küçültme | Hopcroft ve Moore | 796 363 durumda 140 ms ve 457 ms |
| 14.6 | düzenli olmayan diller | pompalama oyunu | parantez dili hiçbir DFA'da yok |
| 14.7 | CFG, BNF/EBNF | gramerden dizgi üreteci, ayrıştırma ağacı | Catalan sayıları |
| 14.8 | belirsizlik | ağaç sayan dinamik programlama | sallanan else: 2 ağaç yerine 1 |
| 14.9 | yığınlı otomat, CNF, CYK | PDA benzetimcisi, CYK | 488 280 dizgide iniş ayrıştırıcısıyla aynı karar |
| 14.10 | Turing makinesi | metin kurallı TM benzetimcisi | BB(5): 47 176 870 adım, 0.15 s |
| 14.11 | kararsızlık | köşegen, üç cevaplı durma çözümleyicisi | her `durur_mu` adayı yanılıyor; Rice |
| 14.12 | Chomsky hiyerarşisi | dört tip için yeniden yazma motoru | derleyici aşamaları merdivenin basamakları |

Faz 15'e taşıdığımız şeyler:

- **Lexer** (Ders 15.3–15.4): Ders 14.2'nin tablo güdümlü DFA'sı, ve Ders 14.4–14.5'in düzenli ifadeden küçük DFA'ya giden yolu. Elle yazacağız, ama her token tipinin bir düzenli ifade olduğunu bilerek.
- **Parser** (Ders 15.6–15.11): Ders 14.7'nin özyinelemeli inişi, Ders 14.8'in öncelik katmanları, ve Ders 14.9'un deterministik PDA'sı. LL(1) ve LR(1), deterministik bağlamdan bağımsız dillerin iki pratik alt sınıfı.
- **Semantik analiz** (Ders 15.13–15.18): merdivenin bağlamdan bağımsızın üstündeki kısmı, sembol tablosu ve tip kurallarıyla.
- **Statik analiz ve optimizasyon** (Faz 16): Ders 14.11'in sınırının hemen altında, her zaman sağlam tarafta yanılan yaklaşık analizler.

---

## Alıştırmalar

**1** – Aşağıdaki dilleri merdivenin **en alt** basamağına yerleştir, ve bir basamak aşağıda olmadıklarının gerekçesini söyle: (a) C tanıtıcıları, (b) dengeli `{}` blokları, (c) $\{a^p : p \text{ asal}\}$, (d) $\{a^nb^mc^nd^m\}$, (e) boş şeritte duran Turing makinelerinin tanımları, (f) $a^*b^*$ ile $\{a^nb^n\}$'nin kesişimi.

**2** – Bağlamdan bağımsız diller için pompalama önsavı: her bağlamdan bağımsız $L$ için bir $p$ var, öyle ki $|s| \ge p$ olan her $s \in L$, $s = uvxyz$ olarak yazılabilir, $|vxy| \le p$, $|vy| \ge 1$ ve her $i \ge 0$ için $uv^ixy^iz \in L$. Bunu kullanarak $a^nb^nc^n$'nin bağlamdan bağımsız olmadığını göster. Önsavın neden doğru olduğunu (bir ayrıştırma ağacında bir değişkenin bir yolda iki kez görünmesi) bir cümleyle açıkla.

**3** – Bağlama duyarlı gramerler sonlu metinler, dolayısıyla sıralanabilir: $G_1, G_2, \ldots$ $D = \{ w_i : w_i \notin L(G_i) \}$ dilinin karar verilebilir olduğunu ama bağlama duyarlı olmadığını göster. (İpucu: Ders 14.1'in 5. alıştırması, ve bölüm 1'deki üyelik algoritması.)

**4** – Python'un girintisi: bir satırın girintisi bir öncekinden fazlaysa `INDENT`, azsa ve önceki bir düzeye eşitse o düzeye kadar her biri için bir `DEDENT` üret, hiçbir önceki düzeye eşit değilse hata ver. Bunu bir **yığınla** yap. Girintileri doğru olan programların dili neden düzenli değil? Bu lexer'ın işi neden bir DFA'yla yapılamaz?

**5** – `asamalar`'a "bildirilmiş ama hiç kullanılmamış değişken" uyarısı ekle. Bu soru karar verilebilir mi? Peki "değeri programın sonucunu hiç etkilemeyen değişken" sorusu? İkisinin farkını Ders 14.11'deki sözdizimsel ve anlamsal özellik ayrımıyla açıkla.

<details>
<summary>Cevaplar</summary>

**1** – (a) Düzenli: `[A-Za-z_][A-Za-z0-9_]*`; daha aşağısı yok. (b) Bağlamdan bağımsız: `B → {B}B | ε`; düzenli değil, Ders 14.6. (c) Bağlama duyarlı: bir LBA girdinin üzerinde işaretleyerek asallığı deneyebilir (her $d$ için $a$'ları $d$'şer işaretle); bağlamdan bağımsız değil, çünkü tek harfli bir alfabe üzerindeki her bağlamdan bağımsız dil düzenlidir (Parikh teoremi), ve asal uzunluklar düzenli değil (Ders 14.6). (d) Bağlama duyarlı: iki çapraz eşleşme var (`a`–`c` ve `b`–`d`), bir yığın iç içe eşleşmeleri izleyebiliyor ama çaprazları izleyemiyor; pompalama önsavı bunu dışlıyor. C'deki "fonksiyon bildirimdeki parametre sayısıyla çağrılır" kuralı bu türden. (e) Tip 0, karar verilemez: Ders 14.11, Alıştırma 2. (f) $a^*b^* \cap \{a^nb^n\} = \{a^nb^n\}$, bağlamdan bağımsız. Bağlamdan bağımsız ile düzenlinin kesişimi her zaman bağlamdan bağımsız (PDA ile DFA'nın çarpımı); iki bağlamdan bağımsız dilinki ise olmayabilir.

**2** – $s = a^pb^pc^p$ al. $|vxy| \le p$ olduğu için $vxy$ en fazla **iki** farklı harf içerir (üçünü birden kapsayamaz: `a`'larla `c`'ler arasında $p$ tane `b` var). $i = 2$ ile pompalayınca en fazla iki harfin sayısı artıyor, üçüncüsününki aynı kalıyor: sayılar eşit olmaktan çıkıyor (ya da $v$ veya $y$ iki farklı harf içeriyorsa sıra bozuluyor). Neden doğru: dizgi yeterince uzunsa ayrıştırma ağacı yeterince derin, ve en uzun yolda (değişken sayısından fazla düğüm olduğu için) bir değişken $A$ iki kez görünüyor; üstteki $A$'nın altındaki parçayı ($vxy$) alttaki $A$'nın parçasıyla ($x$) değiştirmek ya da kopyalamak yine geçerli ağaçlar veriyor.

**3** – Karar verilebilir: $w$ verilince sıradaki konumunu $i$ bul, $G_i$'yi kur, ve bölüm 1'deki budanmış genişlik öncelikli aramayla $w_i \in L(G_i)$'ye karar ver, cevabı ters çevir. Bağlama duyarlı değil: olsaydı bir $G_j$ ile üretilirdi, ve $w_j \in D \iff w_j \notin L(G_j) = D$ çelişkisi. Bu, Ders 14.11'deki köşegenin aynısı; tek fark, $G_i$'ler hep durduğu için $D$'nin kendisinin karar verilebilir olması.

**4** – Yığında önceki girinti düzeyleri tutuluyor (başta 0). Yeni satırın girintisi tepedekinden büyükse it ve `INDENT`; küçükse eşit olana kadar çek, her çekişte `DEDENT`, eşit olanı bulamazsan hata. Girinti dili düzenli değil çünkü iç içe girintiler, dengeli parantezlerin bir kodlaması: `INDENT` açılış, `DEDENT` kapanış. Üstelik bir `DEDENT`'in geçerli olması, satırdaki boşluk sayısının çok önceki bir satırınkine **eşit** olmasını istiyor ($a^n\,b\,a^n$ gibi bir sayı eşleşmesi). Sonlu sayıda durumla ne iç içeliği ne de sınırsız genişlikleri hatırlamak mümkün: bu lexer artık bir DFA değil, yığınında sayılar tutan daha güçlü bir makine. Ama yığın parser'ınkiyle **ayrı**: lexer dengeyi kendi yığınıyla tutuyor ve parser'a düzgün `INDENT`/`DEDENT` token'ları veriyor, parser da bunlarla `{` `}` gibi çalışıyor.

**5** – "Hiç kullanılmamış": karar verilebilir, sözdizimsel. AST'de (ya da ayrıştırırken) adın bir ifadede geçip geçmediğine bak. Clang'ın `-Wunused-variable`'ı bu. "Sonucu etkilemiyor": anlamsal, Rice teoremine göre karar verilemez. `x = f(); if (P(w)'yi çalıştır) print(x);` gibi bir programda `x`'in etkisi $P(w)$'nin durmasına bağlı. Derleyiciler ikinci sorunun **yaklaşık** halini (Ders 16.13'teki ölü kod eliminasyonu) sağlam tarafta yanılarak çözüyor: etkisiz olduğunu **kanıtlayabildiği** atamaları siliyor, emin olamadıklarına dokunmuyor.

</details>

---

## Kaynaklar

- Noam Chomsky, "Three Models for the Description of Language", *IRE Transactions on Information Theory*, 2(3), 1956.
- Noam Chomsky, "On Certain Formal Properties of Grammars", *Information and Control*, 2(2), 1959.
- S.-Y. Kuroda, "Classes of Languages and Linear-Bounded Automata", *Information and Control*, 7(2), 1964.
- Neil Immerman, "Nondeterministic Space is Closed Under Complementation", *SIAM Journal on Computing*, 17(5), 1988; Róbert Szelepcsényi, "The Method of Forced Enumeration for Nondeterministic Automata", *Acta Informatica*, 26(3), 1988.
- John E. Hopcroft, Rajeev Motwani ve Jeffrey D. Ullman, *Introduction to Automata Theory, Languages, and Computation* (3. baskı), Bölüm 7 ve 9.
- Michael Sipser, *Introduction to the Theory of Computation* (3. baskı), Bölüm 2.3 (bağlamdan bağımsız diller için pompalama).
- Alfred V. Aho, Monica S. Lam, Ravi Sethi ve Jeffrey D. Ullman, *Compilers: Principles, Techniques, and Tools* (2. baskı), Bölüm 1–4.

**Sıradaki faz:** Derleyici ön yüzü. Bu fazdaki makineleri kullanarak MiniC için elle yazılmış bir lexer, bir özyinelemeli iniş parser'ı, sembol tablosu ve tip denetimi, ve sonunda bir bytecode sanal makinesi.
