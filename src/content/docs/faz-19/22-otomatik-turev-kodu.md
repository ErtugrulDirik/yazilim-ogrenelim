---
title: "19.22 Otomatik türev kodu"
description: "Bir programın gradyanını üç yoldan üretmek: Faz 12'nin sembolik türevini hash-consing'li bir DAG üzerinde her değişken için ayrı ayrı almak, ileri mod (ikili sayılar) ve geri mod (eşlenikler) otomatik türev kodu; düz programları okuyup dördünü birden C olarak üreten 250 satırlık bir araç; Rosenbrock ve sinüslerin çarpımı üzerinde 10, 100 ve 1 000 değişkenle ölçüm: geri modun gradyanı fonksiyonun 1,6–2,3 katı sürede hesaplaması (ucuz gradyan ilkesi, Baur–Strassen), ileri modun n ile doğrusal büyüyüp 1 786 kata çıkması, sembolik gradyanın çarpımda O(n²) 503 bin işleme şişmesi, 22 MB'lık C kaynağı ve 6 dakikalık derlemesi; üç yöntemin 10⁻¹⁴ içinde uyuşması ve sonlu farkla sınama; geri modun bellek bedeli ve derin öğrenmedeki yeri."
---

Ders 12.13'te türevi bir ağaç dönüşümü olarak yazdık: toplamın türevi türevlerin toplamı, çarpımın türevi çarpım kuralı, zincir kuralıyla `sin`, `exp`, `log`. Sonuç bir **ifade**ydi ve ifade şişiyordu: 1/(1 + *x*²)'nin türevi sadeleştirmeden önce 29 düğüm. O dersin konusu bir türevin ifadesini bulmaktı. Bu dersin konusu başka: bir **programın** türevini hesaplayan **başka bir program** üretmek, ve bunu fonksiyonun kendisinden çok daha pahalı olmayacak biçimde yapmak.

Bilimsel hesapta, optimizasyonda ve özellikle makine öğrenmesinde gereken şey tek bir türev değil, bir **gradyan**: *n* değişkenli skaler bir *f*'nin bütün kısmi türevleri. *n* bir sinir ağında milyarlarca. Bu ders gradyanı üç yoldan türetiyor ve aralarındaki farkın neden asimptotik olduğunu ölçüyor.

---

## 1. Program

Girdi düz bir program: değişkenler ve sırayla atamalar.

```text
# ornek.prg
girdi x y
t = x * y + sin(x)
f = t * t / y
```

`turev` aracı bunu Ders 19.2 ve 19.16'daki gibi hash-consing'li bir DAG'e çeviriyor; akıllı kurucular sabitleri katlıyor ve 0, 1 birim öğelerini atıyor. Her düğüm bir **ara değer**: *v₂* = *x* · *y*, *v₃* = sin *x*, ... Bu temsile otomatik türev literatüründe **Wengert listesi** (Wengert, 1964) deniyor: programın her ara sonucunun tek bir temel işlemle hesaplandığı düz bir liste.

```c
/* ---- dugumler: hash-consing'li DAG (Ders 19.2, 19.16) ---- */
enum { SAB, GIR, TOPLA, CIKAR, CARP, BOL, SIN, COS, EXP, LOG, KOK, EKSI };
static const char *fad[] = {"", "", "+", "-", "*", "/", "sin", "cos", "exp", "log", "sqrt", "-"};
typedef struct { int op, a, b; double c; } D;
#define ED (1 << 22)
static D N[ED]; static int nd, *ht;
static int dug(int op, int a, int b, double c) {
    unsigned long long bit; memcpy(&bit, &c, 8);
    unsigned h = (unsigned)op * 2654435761u ^ (unsigned)a * 0x9E3779B1u ^ (unsigned)b * 0x85EBCA77u ^ (unsigned)(bit ^ bit >> 31);
    unsigned m = (1 << 23) - 1, i = h & m;
    for (; ht[i]; i = (i + 1) & m) { D *d = &N[ht[i] - 1]; if (d->op == op && d->a == a && d->b == b && !memcmp(&d->c, &c, 8)) return ht[i] - 1; }
    if (nd == ED) { fprintf(stderr, "DAG doldu\n"); exit(1); }
    N[nd] = (D){op, a, b, c}; ht[i] = nd + 1; return nd++;
}
static int k(double c) { return dug(SAB, -1, -1, c == 0 ? 0 : c); }
static int sabit_mi(int x, double c) { return N[x].op == SAB && N[x].c == c; }
/* akilli kuruculer: sabit katlama ve birim ogeler */
static int topla(int a, int b) { if (sabit_mi(a, 0)) return b; if (sabit_mi(b, 0)) return a; if (N[a].op == SAB && N[b].op == SAB) return k(N[a].c + N[b].c); if (a > b) { int t = a; a = b; b = t; } return dug(TOPLA, a, b, 0); }
static int eksi(int a) { if (N[a].op == SAB) return k(-N[a].c); if (N[a].op == EKSI) return N[a].a; return dug(EKSI, a, -1, 0); }
static int cikar(int a, int b) { if (sabit_mi(b, 0)) return a; if (sabit_mi(a, 0)) return eksi(b); if (a == b) return k(0); if (N[a].op == SAB && N[b].op == SAB) return k(N[a].c - N[b].c); return dug(CIKAR, a, b, 0); }
static int carp(int a, int b) {
    if (sabit_mi(a, 0) || sabit_mi(b, 0)) return k(0);
    if (sabit_mi(a, 1)) return b; if (sabit_mi(b, 1)) return a;
    if (N[a].op == SAB && N[b].op == SAB) return k(N[a].c * N[b].c);
    if (N[b].op == SAB) { int t = a; a = b; b = t; }
    if (N[a].op != SAB && a > b) { int t = a; a = b; b = t; }
    return dug(CARP, a, b, 0);
}
static int bol(int a, int b) { if (sabit_mi(a, 0)) return k(0); if (sabit_mi(b, 1)) return a; if (N[a].op == SAB && N[b].op == SAB) return k(N[a].c / N[b].c); return dug(BOL, a, b, 0); }
static int fonk(int op, int a) { return dug(op, a, -1, 0); }
```

## 2. Sembolik gradyan

İlk yol Faz 12'nin yolu: her *xᵥ* için ∂*f* / ∂*xᵥ*'nin ifadesini kur. Bellekli özyinelemeyle her düğümün türevi bir kez hesaplanıyor, hash-consing ortak alt ifadeleri paylaştırıyor:

```c
/* ---- sembolik turev: d(e)/d(x_v), bellekli (Faz 12.13'un DAG ustundeki hali) ---- */
static int *bellek, *damga;                               /* damga[e] == v + 1 ise bellek[e] gecerli */
static int sembolik(int e, int v) {
    if (damga[e] == v + 1) return bellek[e];
    D *d = &N[e]; int r = 0, a = d->a, b = d->b;
    switch (d->op) {
    case SAB: r = k(0); break;
    case GIR: r = k(d->a == v); break;
    case TOPLA: r = topla(sembolik(a, v), sembolik(b, v)); break;
    case CIKAR: r = cikar(sembolik(a, v), sembolik(b, v)); break;
    case EKSI: r = eksi(sembolik(a, v)); break;
    case CARP: r = topla(carp(sembolik(a, v), b), carp(a, sembolik(b, v))); break;
    case BOL: r = bol(cikar(carp(sembolik(a, v), b), carp(a, sembolik(b, v))), carp(b, b)); break;
    case SIN: r = carp(fonk(COS, a), sembolik(a, v)); break;
    case COS: r = eksi(carp(fonk(SIN, a), sembolik(a, v))); break;
    case EXP: r = carp(e, sembolik(a, v)); break;
    case LOG: r = bol(sembolik(a, v), a); break;
    case KOK: r = bol(sembolik(a, v), carp(k(2), e)); break;
    }
    bellek[e] = r; damga[e] = v + 1;
    return r;
}
```

Bu yolun bedeli fonksiyona bağlı. İki sınama fonksiyonu:

- **Rosenbrock**: *f* = Σ [100 (*xᵢ₊₁* − *xᵢ*²)² + (1 − *xᵢ*)²]. Her terim yalnızca iki değişkene bağlı; ∂*f* / ∂*xᵢ* en fazla iki terimden geliyor.
- **Sinüslerin çarpımı**: *f* = sin *x*₁ · sin *x*₂ ⋯ sin *xₙ*. Her kısmi türev cos *xᵢ* ile diğer *n* − 1 sinüsün çarpımı.

```text
$ ./turev say r1000.prg
1000 girdi; f: 7991 islem (agac olarak 10988); sembolik gradyan: 14984 islem paylasimli, 2.7e+04 agac olarak; ...
$ ./turev say c1000.prg
1000 girdi; f: 1999 islem (agac olarak 1999); sembolik gradyan: 503497 islem paylasimli, 2e+06 agac olarak; ...
```

| fonksiyon | *n* | *f* işlem | sembolik gradyan (paylaşımlı) | ağaç olarak |
| --- | --- | --- | --- | --- |
| Rosenbrock | 10 | 71 | 134 | 242 |
| | 100 | 791 | 1 484 | 2 670 |
| | 1 000 | 7 991 | 14 984 | 27 000 |
| sinüs çarpımı | 10 | 19 | 82 | 190 |
| | 100 | 199 | 5 347 | 19 900 |
| | 1 000 | 1 999 | 503 497 | 2 000 000 |

Rosenbrock'ta sembolik gradyan *f*'nin iki katı: mükemmel. Çarpımda ise *n*² / 2 civarında, 1 000 değişkende 503 bin işlem: *f*'nin 250 katı. Hash-consing bile kurtaramıyor, çünkü her kısmi türev **farklı** bir (*n* − 1)'li çarpım. Ders 12.13'ün "ifade şişmesi" burada bir asimptotik gerçek: sembolik türev her değişken için **ayrı** bir hesap, paylaşılabilecek ara sonuçlar (önek ve sonek çarpımlar) türev kurallarının hiçbirinde görünmüyor.

## 3. İleri mod

İkinci yol, türevi bir ifade olarak değil, bir **değer** olarak taşımak. Her ara değerin yanına onun bir yön boyunca türevini ekle: *v̇* = Σ (∂*v* / ∂*xᵢ*) *ẋᵢ*. Her işlemin kuralı yerel: *v* = *a* · *b* ise *v̇* = *ȧ* *b* + *a* *ḃ*; *v* = sin *a* ise *v̇* = cos *a* · *ȧ*. Program bir kez çalıştırılınca *f* ve *ḟ* = ∇*f* · *ẋ* (yön türevi) birlikte çıkıyor. Bu, **ikili sayılarla** (dual numbers, *a* + *b*ε, ε² = 0) hesap yapmak: Clifford'un 1873'teki cebiri, otomatik türevin en eski biçimi.

Üretilen kod her ara değeri ve türevini yan yana hesaplıyor:

```c
double ileri(const double *x, const double *dx, double *df) {
    const double v2 = x[0] * x[1];
    const double d2 = dx[0] * x[1] + x[0] * dx[1];
    const double v3 = sin(x[0]);
    const double d3 = cos(x[0]) * dx[0];
    const double v4 = v2 + v3;
    const double d4 = d2 + d3;
    const double v5 = v4 * v4;
    const double d5 = d4 * v4 + v4 * d4;
    const double v6 = v5 / x[1];
    const double d6 = (d5 - v6 * dx[1]) / x[1];
    *df = d6;
    return v6;
}
```

Bir yön türevi *f*'nin yaklaşık 2–3 katı. Ama gradyan için *n* yön gerekiyor (*ẋ* = *e*₁, *e*₂, ...): ileri mod gradyanı *n* · (2–3) · *f*. Tek girdili, çok çıktılı fonksiyonlar (bir eğrinin bütün bileşenlerinin bir parametreye göre türevi) için ideal; çok girdili skaler fonksiyonlar için kötü.

## 4. Geri mod

Üçüncü yol türevleri **çıktıdan girdiye** doğru yayıyor. Her ara değer için bir **eşlenik** (adjoint) tanımla: *v̄* = ∂*f* / ∂*v*. Çıktı için *f̄* = 1. Zincir kuralının geriye okunuşu: *v* = *a* · *b* ise *v*'nin eşleniği hem *a*'ya hem *b*'ye dağılıyor: *ā* += *v̄* · *b*, *b̄* += *v̄* · *a*. Program önce ileri yönde bir kez çalıştırılıp bütün ara değerler saklanıyor, sonra liste **ters sırayla** dolaşılıp eşlenikler biriktiriliyor. Sonunda *x̄ᵢ* = ∂*f* / ∂*xᵢ*: **bütün** gradyan, tek geri geçişte.

```c
    /* 3. geri mod: ileri gecis degerleri, geri gecis eslenikleri (adjoint) */
    fprintf(o, "double geri(const double *x, double *g) {\n");
    for (int i = 0; i < nsira; i++) if (N[sira[i]].op >= TOPLA) deger_yaz(o, sira[i]);
    for (int i = 0; i < nsira; i++) if (N[sira[i]].op >= TOPLA) fprintf(o, "    double a%d = %d;\n", sira[i], sira[i] == f);
    fprintf(o, "    for (int i = 0; i < %d; i++) g[i] = 0;\n", ng);
    for (int i = nsira - 1; i >= 0; i--) {
        int e = sira[i]; D *d = &N[e];
        if (d->op < TOPLA) continue;
#define ES(x, ...) do { if (N[x].op == SAB) break; if (N[x].op == GIR) fprintf(o, "    g[%d] += ", N[x].a); else fprintf(o, "    a%d += ", x); fprintf(o, __VA_ARGS__); fprintf(o, ";\n"); } while (0)
        switch (d->op) {
        case TOPLA: ES(d->a, "a%d", e); ES(d->b, "a%d", e); break;
        case CIKAR: ES(d->a, "a%d", e); ES(d->b, "-a%d", e); break;
        case EKSI: ES(d->a, "-a%d", e); break;
        case CARP: {
            char bb[32], aa[32];
            if (N[d->b].op == SAB) snprintf(bb, 32, "%.17g", N[d->b].c); else if (N[d->b].op == GIR) snprintf(bb, 32, "x[%d]", N[d->b].a); else snprintf(bb, 32, "v%d", d->b);
            if (N[d->a].op == SAB) snprintf(aa, 32, "%.17g", N[d->a].c); else if (N[d->a].op == GIR) snprintf(aa, 32, "x[%d]", N[d->a].a); else snprintf(aa, 32, "v%d", d->a);
            ES(d->a, "a%d * %s", e, bb); ES(d->b, "a%d * %s", e, aa); break;
        }
        case BOL: {
            char bb[32]; if (N[d->b].op == SAB) snprintf(bb, 32, "%.17g", N[d->b].c); else if (N[d->b].op == GIR) snprintf(bb, 32, "x[%d]", N[d->b].a); else snprintf(bb, 32, "v%d", d->b);
            ES(d->a, "a%d / %s", e, bb); ES(d->b, "-a%d * v%d / %s", e, e, bb); break;
        }
        default: {
            char aa[32]; if (N[d->a].op == GIR) snprintf(aa, 32, "x[%d]", N[d->a].a); else snprintf(aa, 32, "v%d", d->a);
            if (d->op == SIN) ES(d->a, "a%d * cos(%s)", e, aa);
            if (d->op == COS) ES(d->a, "-a%d * sin(%s)", e, aa);
            if (d->op == EXP) ES(d->a, "a%d * v%d", e, e);
            if (d->op == LOG) ES(d->a, "a%d / %s", e, aa);
            if (d->op == KOK) ES(d->a, "a%d / (2 * v%d)", e, e);
        }
        }
    }
    fprintf(o, "    return "); V(f); fprintf(o, ";\n}\n");
```

Üretilen kod:

```c
double geri(const double *x, double *g) {
    const double v2 = x[0] * x[1];
    const double v3 = sin(x[0]);
    const double v4 = v2 + v3;
    const double v5 = v4 * v4;
    const double v6 = v5 / x[1];
    double a2 = 0;
    double a3 = 0;
    double a4 = 0;
    double a5 = 0;
    double a6 = 1;
    for (int i = 0; i < 2; i++) g[i] = 0;
    a5 += a6 / x[1];
    g[1] += -a6 * v6 / x[1];
    a4 += a5 * v4;
    a4 += a5 * v4;
    a2 += a4;
    a3 += a4;
    g[0] += a3 * cos(x[0]);
    g[0] += a2 * x[1];
    g[1] += a2 * x[0];
    return v6;
}
```

İleri geçiş beş değeri hesaplıyor; geri geçiş eşlenikleri ters sırayla dağıtıyor. `a4 += a5 * v4` iki kez görünüyor: *v*₅ = *v*₄ · *v*₄, çarpımın iki işleneni de *v*₄. `g[0]` ve `g[1]`, *x* ve *y*'nin birden fazla yerde kullanılmasından dolayı birkaç katkı topluyor.

**Ucuz gradyan ilkesi** (Baur ve Strassen, 1983; Griewank): geri modun gradyanı hesaplama maliyeti, *n*'den **bağımsız** olarak, *f*'nin maliyetinin küçük bir sabit katı (teorik olarak en fazla 4–5). Her ara değer için geri geçişte sabit sayıda işlem yapılıyor, toplam iş ileri geçişle orantılı.

## 5. Ölçüm

`olc.c` dört fonksiyonu da çağırıyor, gradyanları karşılaştırıyor ve süreleri ölçüyor. İleri mod gradyanı *n* yön türeviyle hesaplanıyor. Doğruluk iki yoldan sınanıyor: üç gradyanın birbirine bağıl farkı ve 10 bileşende merkezi sonlu farkla karşılaştırma (Ders 12.13'teki sınama). Çarpım fonksiyonunda girdiler π/2 civarında seçildi (sin *xᵢ* ≈ 1); yoksa 1 000 sinüsün çarpımı 0'a taşıyor ve bütün karşılaştırmalar anlamsızlaşıyor (bu dersin ilk ölçümünde öyle oldu).

| fonksiyon | *n* | *f* | geri mod | ileri mod (*n* geçiş) | sembolik | fark: sembolik / ileri / sonlu fark |
| --- | --- | --- | --- | --- | --- | --- |
| Rosenbrock | 100 | 0,21 µs | 0,33 µs (1,6×) | 19,0 µs (92×) | 0,10 µs (0,5×) | 2e-15 / 2e-15 / 6e-09 |
| | 1 000 | 2,10 µs | 3,55 µs (1,7×) | 2 075 µs (989×) | 1,37 µs (0,7×) | 2e-14 / 2e-14 / 4e-07 |
| sinüs çarpımı | 10 | 0,04 µs | 0,09 µs (2,1×) | 0,3 µs (8×) | 0,06 µs (1,5×) | 2e-16 / 2e-16 / 9e-10 |
| | 100 | 0,34 µs | 0,73 µs (2,1×) | 53,7 µs (157×) | 0,77 µs (2,3×) | 1e-15 / 1e-15 / 3e-09 |
| | 1 000 | 2,91 µs | 6,69 µs (2,3×) | 5 189 µs (1 786×) | 370 µs (127×) | 6e-15 / 6e-15 / 8e-09 |

Üç yöntem 10⁻¹⁴ içinde aynı gradyanı veriyor (sonlu fark, kendi kesme hatası yüzünden 10⁻⁷–10⁻⁹ civarında). Süreler ise üç farklı hikâye:

**Geri mod** her durumda *f*'nin 1,6–2,3 katı ve bu oran *n*'den bağımsız. 1 000 değişkenli bir fonksiyonun bütün gradyanı, fonksiyonun iki katından biraz fazlası.

**İleri mod** *n* ile doğrusal büyüyor: 1 000 değişkende *f*'nin 1 000–1 800 katı.

**Sembolik** gradyan iki uç arasında savruluyor. Rosenbrock'ta *f*'den bile **hızlı** (0,5–0,7×): *f*'nin kendisi uzun bir toplam zinciri (her terim bir öncekine ekleniyor, gecikme sınırlı), gradyanın bileşenleri ise bağımsız ve işlemci onları paralel yürütebiliyor. Çarpımda ise 127 kat yavaş ve **derlenmesi** ayrı bir sorun: 503 bin işlemlik sembolik gradyanın C kaynağı 22 MB, Clang'ın onu `-O2` ile derlemesi 371 saniye sürdü.

## 6. Geri modun bedeli: bellek

Geri mod bedava değil: ileri geçişin **bütün** ara değerlerini geri geçiş için saklamak gerekiyor. Burada her ara değer bir yerel değişken (`const double v...`), derleyici onları yazmaçlarda ya da yığında tutuyor. Döngüler, dallanmalar ve milyarlarca işlem içeren gerçek programlarda bu bir **kaset** (tape): ara değerlerin ve işlemlerin kaydı, gerektiğinde gigabaytlarca. İki çözüm yaygın:

- **Kontrol noktaları** (checkpointing; Griewank, 1992): ileri geçişin yalnızca bazı ara durumlarını sakla, geri geçişte gerekenleri yeniden hesapla. Bellek O(log *n*)'e iner, zaman O(log *n*) kat artar; Halide'in (Ders 19.18) "yeniden hesapla ya da sakla" dengesinin aynısı.
- **Kaynak dönüşümü**: bu dersin aracının yaptığı gibi, türev kodunu derleme anında üretmek (Tapenade, Enzyme). Çalışma anında bir kaset tutan **işleç aşırı yüklemesine** dayalı araçlara (ADOL-C, PyTorch'un autograd'ı) göre daha hızlı; derleyici türev kodunu da optimize edebiliyor.

Derin öğrenme tam olarak bu dersin sonucunun üzerine kurulu: bir sinir ağının kaybı milyarlarca parametrenin skaler bir fonksiyonu ve "geri yayılım" (backpropagation; Rumelhart, Hinton ve Williams, 1986) geri mod otomatik türevin ta kendisi. JAX ve PyTorch programı bir hesap grafiği olarak kaydediyor ve geri modu uyguluyor; JAX ayrıca `jit` ile türev kodunu XLA'ya derliyor. Enzyme (Moses ve Churavy, NeurIPS 2020), türevi LLVM IR üzerinde, optimizasyonlardan **sonra** alarak C, C++, Rust, Julia gibi dillerden gelen programları türevlenebilir yapıyor.

---

## Alıştırmalar

**1** – `ornek.prg` için ∂*f* / ∂*x*'i elle hesapla ve `geri`'nin ürettiği `g[0]` ile karşılaştır.

**2** – Sinüs çarpımının gradyanını *O*(*n*) işlemle hesaplayan bir yöntemi elle yaz (önek ve sonek çarpımları). Bu yöntem geri modla nasıl ilişkili?

**3** – Bir *f*: ℝⁿ → ℝᵐ fonksiyonunun Jacobian'ını hesaplamak için ileri mod mu geri mod mu? *m* ve *n*'ye göre karar ver.

**4** – Geri mod `a4 += a5 * v4` satırını iki kez üretiyor. Bunu tek bir `a4 += 2 * a5 * v4` satırına indirmek doğru mu? Hangi durumda kayan nokta sonucu değişir?

<details>
<summary>Cevaplar</summary>

**1** – *t* = *xy* + sin *x*, *f* = *t*² / *y*. ∂*f*/∂*x* = (2*t* / *y*) · ∂*t*/∂*x* = (2*t* / *y*)(*y* + cos *x*). `geri`'de: `a6 = 1`, `a5 += a6 / x[1]` = 1/*y*, `a4 += a5 * v4` iki kez = 2*t*/*y*, `a2 += a4`, `a3 += a4`, `g[0] += a3 * cos(x[0])` + `g[0] += a2 * x[1]` = (2*t* / *y*)(cos *x* + *y*). Aynı.

**2** – Önek çarpımlar *Pᵢ* = sin *x*₁ ⋯ sin *xᵢ*, sonek çarpımlar *Sᵢ* = sin *xᵢ* ⋯ sin *xₙ*; ∂*f*/∂*xᵢ* = *Pᵢ₋₁* · cos *xᵢ* · *Sᵢ₊₁*. Toplam 3*n* çarpma civarı. Geri mod tam olarak bunu yapıyor: ileri geçiş önek çarpımları (*f*₀, *f*₁, ..., *fₙ*) saklıyor; geri geçişte eşlenikler *āᵢ* = ∂*f* / ∂*fᵢ* = sonek çarpımlar olarak birikiyor. Geri mod bu "akıllı" algoritmayı, programın yapısından **otomatik olarak** buluyor.

**3** – İleri mod bir geçişte Jacobian'ın bir **sütununu** (bir girdi yönü), geri mod bir **satırını** (bir çıktının gradyanı) veriyor. *n* ≤ *m* (az girdi, çok çıktı) ise *n* ileri geçiş, *m* < *n* ise *m* geri geçiş. Sinir ağlarında *m* = 1 (kayıp) ve *n* devasa: geri mod. Bir ODE çözücüsünün parametre duyarlılığında (*n* küçük, *m* büyük) ileri mod.

**4** – Gerçel sayılarda doğru. Kayan noktada `a4 += a5 * v4; a4 += a5 * v4;` iki yuvarlama yapıyor, `a4 += 2 * a5 * v4` bir (2 ile çarpma tam). Sonuçlar son bitte farklı olabilir, ama ikincisi daha doğru ve daha hızlı. Bu, Ders 19.6'nın e-graph'ının ve Ders 19.24'ün sadeleştiricisinin türev kodu üzerinde yapabileceği bir iyileştirme: AD aracı yerel kuralları mekanik uygular, ardından bir optimizer onları birleştirir (Enzyme'in LLVM optimizasyonlarından sonra türev alıp **yeniden** optimize etmesinin gerekçesi).

</details>

---

## Kaynaklar

- Andreas Griewank ve Andrea Walther, *Evaluating Derivatives: Principles and Techniques of Algorithmic Differentiation*, 2. baskı, SIAM, 2008.
- Robert E. Wengert, "A Simple Automatic Derivative Evaluation Program", *Communications of the ACM* 7(8), 1964.
- Walter Baur ve Volker Strassen, "The Complexity of Partial Derivatives", *Theoretical Computer Science* 22(3), 1983.
- Andreas Griewank, "Achieving Logarithmic Growth of Temporal and Spatial Complexity in Reverse Automatic Differentiation", *Optimization Methods and Software* 1(1), 1992.
- Atılım Güneş Baydin, Barak A. Pearlmutter, Alexey Andreyevich Radul ve Jeffrey Mark Siskind, "Automatic Differentiation in Machine Learning: a Survey", *JMLR* 18, 2018.
- William S. Moses ve Valentin Churavy, "Instead of Rewriting Foreign Code for Machine Learning, Automatically Synthesize Fast Gradients", *NeurIPS* 2020 (Enzyme).
- David E. Rumelhart, Geoffrey E. Hinton ve Ronald J. Williams, "Learning Representations by Back-Propagating Errors", *Nature* 323, 1986.

**Sıradaki ders:** Üretilen kodun doğruluğu. Çeviri doğrulaması: üreticinin kendisini değil, her çıktısını kaynağıyla SMT üzerinden karşılaştırmak.

---

## Ek: turev'in tam kaynağı

<details>
<summary>turev.c</summary>

```c
/* turev.c: duz bir programin gradyanini uc yoldan ureten arac (Ders 19.22).
   turev say dosya          islem sayilari: f, sembolik gradyan (DAG ve agac), ileri ve geri mod
   turev c dosya            C kodu: f(), ileri() (yon turevi), geri() (tam gradyan), sembolik()
   dosya: "girdi x1 x2 ..." satiri, sonra "ad = ifade" atamalari (+ - * / ^tamsayi, sin cos exp log sqrt), son atama cikti */
#include <ctype.h>
#include <math.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ---- dugumler: hash-consing'li DAG (Ders 19.2, 19.16) ---- */
enum { SAB, GIR, TOPLA, CIKAR, CARP, BOL, SIN, COS, EXP, LOG, KOK, EKSI };
static const char *fad[] = {"", "", "+", "-", "*", "/", "sin", "cos", "exp", "log", "sqrt", "-"};
typedef struct { int op, a, b; double c; } D;
#define ED (1 << 22)
static D N[ED]; static int nd, *ht;
static int dug(int op, int a, int b, double c) {
    unsigned long long bit; memcpy(&bit, &c, 8);
    unsigned h = (unsigned)op * 2654435761u ^ (unsigned)a * 0x9E3779B1u ^ (unsigned)b * 0x85EBCA77u ^ (unsigned)(bit ^ bit >> 31);
    unsigned m = (1 << 23) - 1, i = h & m;
    for (; ht[i]; i = (i + 1) & m) { D *d = &N[ht[i] - 1]; if (d->op == op && d->a == a && d->b == b && !memcmp(&d->c, &c, 8)) return ht[i] - 1; }
    if (nd == ED) { fprintf(stderr, "DAG doldu\n"); exit(1); }
    N[nd] = (D){op, a, b, c}; ht[i] = nd + 1; return nd++;
}
static int k(double c) { return dug(SAB, -1, -1, c == 0 ? 0 : c); }
static int sabit_mi(int x, double c) { return N[x].op == SAB && N[x].c == c; }
/* akilli kuruculer: sabit katlama ve birim ogeler */
static int topla(int a, int b) { if (sabit_mi(a, 0)) return b; if (sabit_mi(b, 0)) return a; if (N[a].op == SAB && N[b].op == SAB) return k(N[a].c + N[b].c); if (a > b) { int t = a; a = b; b = t; } return dug(TOPLA, a, b, 0); }
static int eksi(int a) { if (N[a].op == SAB) return k(-N[a].c); if (N[a].op == EKSI) return N[a].a; return dug(EKSI, a, -1, 0); }
static int cikar(int a, int b) { if (sabit_mi(b, 0)) return a; if (sabit_mi(a, 0)) return eksi(b); if (a == b) return k(0); if (N[a].op == SAB && N[b].op == SAB) return k(N[a].c - N[b].c); return dug(CIKAR, a, b, 0); }
static int carp(int a, int b) {
    if (sabit_mi(a, 0) || sabit_mi(b, 0)) return k(0);
    if (sabit_mi(a, 1)) return b; if (sabit_mi(b, 1)) return a;
    if (N[a].op == SAB && N[b].op == SAB) return k(N[a].c * N[b].c);
    if (N[b].op == SAB) { int t = a; a = b; b = t; }
    if (N[a].op != SAB && a > b) { int t = a; a = b; b = t; }
    return dug(CARP, a, b, 0);
}
static int bol(int a, int b) { if (sabit_mi(a, 0)) return k(0); if (sabit_mi(b, 1)) return a; if (N[a].op == SAB && N[b].op == SAB) return k(N[a].c / N[b].c); return dug(BOL, a, b, 0); }
static int fonk(int op, int a) { return dug(op, a, -1, 0); }

/* ---- ayristirici ---- */
#define EG 4096
static char gad[EG][16]; static int ng, gir[EG];        /* girdiler */
static char aad[1 << 16][16]; static int na, adeg[1 << 16];   /* atamalar */
static const char *p;
static void bos(void) { while (*p == ' ' || *p == '\t') p++; }
static int toplamsal(void);
static int birincil(void) {
    bos();
    if (*p == '(') { p++; int e = toplamsal(); bos(); p++; return e; }
    if (*p == '-') { p++; return eksi(birincil()); }
    if (isdigit((unsigned char)*p) || *p == '.') return k(strtod(p, (char **)&p));
    const char *b = p; while (isalnum((unsigned char)*p) || *p == '_') p++;
    int n = (int)(p - b);
    static const char *fn[] = {"sin", "cos", "exp", "log", "sqrt"}; static const int fo[] = {SIN, COS, EXP, LOG, KOK};
    for (int i = 0; i < 5; i++) if ((int)strlen(fn[i]) == n && !strncmp(fn[i], b, n)) { bos(); p++; int a = toplamsal(); bos(); p++; return fonk(fo[i], a); }
    for (int i = na - 1; i >= 0; i--) if ((int)strlen(aad[i]) == n && !strncmp(aad[i], b, n)) return adeg[i];
    for (int i = 0; i < ng; i++) if ((int)strlen(gad[i]) == n && !strncmp(gad[i], b, n)) return gir[i];
    fprintf(stderr, "bilinmeyen ad %.*s\n", n, b); exit(1);
}
static int us(void) {                                     /* e ^ n (n tamsayi): carpmaya acilir */
    int e = birincil(); bos();
    if (*p == '^') { p++; bos(); int n = (int)strtol(p, (char **)&p, 10), r = e; for (int i = 1; i < n; i++) r = carp(r, e); return r; }
    return e;
}
static int carpimsal(void) { int e = us(); for (;;) { bos(); if (*p == '*') { p++; e = carp(e, us()); } else if (*p == '/') { p++; e = bol(e, us()); } else return e; } }
static int toplamsal(void) { int e = carpimsal(); for (;;) { bos(); if (*p == '+') { p++; e = topla(e, carpimsal()); } else if (*p == '-' ) { p++; e = cikar(e, carpimsal()); } else return e; } }
static int oku(const char *dosya) {
    FILE *f = fopen(dosya, "r"); if (!f) { perror(dosya); exit(1); }
    static char satir[1 << 16]; int cikti = -1;
    while (fgets(satir, sizeof satir, f)) {
        satir[strcspn(satir, "#\n")] = 0; p = satir; bos();
        if (!*p) continue;
        if (!strncmp(p, "girdi", 5)) { p += 5; for (;;) { bos(); if (!*p) break; const char *b = p; while (isalnum((unsigned char)*p) || *p == '_') p++; snprintf(gad[ng], 16, "%.*s", (int)(p - b), b); gir[ng] = dug(GIR, ng, -1, 0); ng++; } continue; }
        const char *b = p; while (isalnum((unsigned char)*p) || *p == '_') p++;
        snprintf(aad[na], 16, "%.*s", (int)(p - b), b);
        bos(); p++;                                        /* = */
        adeg[na] = toplamsal(); cikti = adeg[na]; na++;
    }
    fclose(f);
    return cikti;
}

/* ---- sembolik turev: d(e)/d(x_v), bellekli (Faz 12.13'un DAG ustundeki hali) ---- */
static int *bellek, *damga;                               /* damga[e] == v + 1 ise bellek[e] gecerli */
static int sembolik(int e, int v) {
    if (damga[e] == v + 1) return bellek[e];
    D *d = &N[e]; int r = 0, a = d->a, b = d->b;
    switch (d->op) {
    case SAB: r = k(0); break;
    case GIR: r = k(d->a == v); break;
    case TOPLA: r = topla(sembolik(a, v), sembolik(b, v)); break;
    case CIKAR: r = cikar(sembolik(a, v), sembolik(b, v)); break;
    case EKSI: r = eksi(sembolik(a, v)); break;
    case CARP: r = topla(carp(sembolik(a, v), b), carp(a, sembolik(b, v))); break;
    case BOL: r = bol(cikar(carp(sembolik(a, v), b), carp(a, sembolik(b, v))), carp(b, b)); break;
    case SIN: r = carp(fonk(COS, a), sembolik(a, v)); break;
    case COS: r = eksi(carp(fonk(SIN, a), sembolik(a, v))); break;
    case EXP: r = carp(e, sembolik(a, v)); break;
    case LOG: r = bol(sembolik(a, v), a); break;
    case KOK: r = bol(sembolik(a, v), carp(k(2), e)); break;
    }
    bellek[e] = r; damga[e] = v + 1;
    return r;
}
/* ---- sayim: DAG (paylasimli) ve agac (paylasimsiz) islem sayisi ---- */
static char *gor; static double *agac;
static long dag_say(int e) {
    if (gor[e]) return 0;
    gor[e] = 1;
    D *d = &N[e];
    long s = d->op >= TOPLA;
    if (d->a >= 0 && d->op != GIR) s += dag_say(d->a);
    if (d->b >= 0) s += dag_say(d->b);
    return s;
}
static double agac_say(int e) {
    if (agac[e] >= 0) return agac[e];
    D *d = &N[e]; double s = d->op >= TOPLA;
    if (d->a >= 0 && d->op != GIR) s += agac_say(d->a);
    if (d->b >= 0) s += agac_say(d->b);
    return agac[e] = s;
}

/* ---- kod uretimi ---- */
static int *sira, nsira; static char *isaret;
static void topo(int e) {                                 /* sonradan sirali */
    if (isaret[e]) return;
    isaret[e] = 1;
    if (N[e].op != GIR && N[e].a >= 0) topo(N[e].a);
    if (N[e].b >= 0) topo(N[e].b);
    sira[nsira++] = e;
}
static void ad_yaz(FILE *o, int e, const char *on) {
    if (N[e].op == SAB) fprintf(o, "%.17g", N[e].c);
    else if (N[e].op == GIR) fprintf(o, "%sx[%d]", on[0] == 'd' ? "d" : "", N[e].a);
    else fprintf(o, "%s%d", on, e);
}
static void deger_yaz(FILE *o, int e) {                   /* v_e = ... */
    D *d = &N[e];
    fprintf(o, "    const double v%d = ", e);
    if (d->op >= SIN && d->op <= KOK) { fprintf(o, "%s(", fad[d->op]); ad_yaz(o, d->a, "v"); fprintf(o, ")"); }
    else if (d->op == EKSI) { fprintf(o, "-"); ad_yaz(o, d->a, "v"); }
    else { ad_yaz(o, d->a, "v"); fprintf(o, " %s ", fad[d->op]); ad_yaz(o, d->b, "v"); }
    fprintf(o, ";\n");
}
static void kod(FILE *o, int f) {
    sira = malloc(nd * sizeof *sira); isaret = calloc(nd, 1); nsira = 0;
    topo(f);
    fprintf(o, "#include <math.h>\n/* turev.c ile uretildi: %d girdi, %d islem */\n", ng, nsira);
    /* 1. f */
    fprintf(o, "double f(const double *x) {\n");
    for (int i = 0; i < nsira; i++) if (N[sira[i]].op >= TOPLA) deger_yaz(o, sira[i]);
    fprintf(o, "    return "); ad_yaz(o, f, "v"); fprintf(o, ";\n}\n");
    /* 2. ileri mod: her degerin yanina yon turevi (ikili sayilar) */
    fprintf(o, "double ileri(const double *x, const double *dx, double *df) {\n");
    for (int i = 0; i < nsira; i++) {
        int e = sira[i]; D *d = &N[e];
        if (d->op < TOPLA) continue;
        deger_yaz(o, e);
        fprintf(o, "    const double d%d = ", e);
#define V(x) ad_yaz(o, x, "v")
#define DV(x) (N[x].op == SAB ? (void)fprintf(o, "0") : ad_yaz(o, x, "d"))
        switch (d->op) {
        case TOPLA: DV(d->a); fprintf(o, " + "); DV(d->b); break;
        case CIKAR: DV(d->a); fprintf(o, " - "); DV(d->b); break;
        case EKSI: fprintf(o, "-"); DV(d->a); break;
        case CARP: DV(d->a); fprintf(o, " * "); V(d->b); fprintf(o, " + "); V(d->a); fprintf(o, " * "); DV(d->b); break;
        case BOL: fprintf(o, "("); DV(d->a); fprintf(o, " - v%d * ", e); DV(d->b); fprintf(o, ") / "); V(d->b); break;
        case SIN: fprintf(o, "cos("); V(d->a); fprintf(o, ") * "); DV(d->a); break;
        case COS: fprintf(o, "-sin("); V(d->a); fprintf(o, ") * "); DV(d->a); break;
        case EXP: fprintf(o, "v%d * ", e); DV(d->a); break;
        case LOG: DV(d->a); fprintf(o, " / "); V(d->a); break;
        case KOK: DV(d->a); fprintf(o, " / (2 * v%d)", e); break;
        }
        fprintf(o, ";\n");
    }
    fprintf(o, "    *df = "); DV(f); fprintf(o, ";\n    return "); V(f); fprintf(o, ";\n}\n");
    /* 3. geri mod: ileri gecis degerleri, geri gecis eslenikleri (adjoint) */
    fprintf(o, "double geri(const double *x, double *g) {\n");
    for (int i = 0; i < nsira; i++) if (N[sira[i]].op >= TOPLA) deger_yaz(o, sira[i]);
    for (int i = 0; i < nsira; i++) if (N[sira[i]].op >= TOPLA) fprintf(o, "    double a%d = %d;\n", sira[i], sira[i] == f);
    fprintf(o, "    for (int i = 0; i < %d; i++) g[i] = 0;\n", ng);
    for (int i = nsira - 1; i >= 0; i--) {
        int e = sira[i]; D *d = &N[e];
        if (d->op < TOPLA) continue;
#define ES(x, ...) do { if (N[x].op == SAB) break; if (N[x].op == GIR) fprintf(o, "    g[%d] += ", N[x].a); else fprintf(o, "    a%d += ", x); fprintf(o, __VA_ARGS__); fprintf(o, ";\n"); } while (0)
        switch (d->op) {
        case TOPLA: ES(d->a, "a%d", e); ES(d->b, "a%d", e); break;
        case CIKAR: ES(d->a, "a%d", e); ES(d->b, "-a%d", e); break;
        case EKSI: ES(d->a, "-a%d", e); break;
        case CARP: {
            char bb[32], aa[32];
            if (N[d->b].op == SAB) snprintf(bb, 32, "%.17g", N[d->b].c); else if (N[d->b].op == GIR) snprintf(bb, 32, "x[%d]", N[d->b].a); else snprintf(bb, 32, "v%d", d->b);
            if (N[d->a].op == SAB) snprintf(aa, 32, "%.17g", N[d->a].c); else if (N[d->a].op == GIR) snprintf(aa, 32, "x[%d]", N[d->a].a); else snprintf(aa, 32, "v%d", d->a);
            ES(d->a, "a%d * %s", e, bb); ES(d->b, "a%d * %s", e, aa); break;
        }
        case BOL: {
            char bb[32]; if (N[d->b].op == SAB) snprintf(bb, 32, "%.17g", N[d->b].c); else if (N[d->b].op == GIR) snprintf(bb, 32, "x[%d]", N[d->b].a); else snprintf(bb, 32, "v%d", d->b);
            ES(d->a, "a%d / %s", e, bb); ES(d->b, "-a%d * v%d / %s", e, e, bb); break;
        }
        default: {
            char aa[32]; if (N[d->a].op == GIR) snprintf(aa, 32, "x[%d]", N[d->a].a); else snprintf(aa, 32, "v%d", d->a);
            if (d->op == SIN) ES(d->a, "a%d * cos(%s)", e, aa);
            if (d->op == COS) ES(d->a, "-a%d * sin(%s)", e, aa);
            if (d->op == EXP) ES(d->a, "a%d * v%d", e, e);
            if (d->op == LOG) ES(d->a, "a%d / %s", e, aa);
            if (d->op == KOK) ES(d->a, "a%d / (2 * v%d)", e, e);
        }
        }
    }
    fprintf(o, "    return "); V(f); fprintf(o, ";\n}\n");
    /* 4. sembolik gradyan: her kismi turevin ifadesi, ortak alt ifadeler paylasimli */
    int *g = malloc(ng * sizeof *g);
    for (int v = 0; v < ng; v++) g[v] = sembolik(f, v);
    free(sira); free(isaret);
    sira = malloc(nd * sizeof *sira); isaret = calloc(nd, 1); nsira = 0;
    for (int v = 0; v < ng; v++) topo(g[v]);
    fprintf(o, "void sembolik_gradyan(const double *x, double *g) {\n");
    for (int i = 0; i < nsira; i++) if (N[sira[i]].op >= TOPLA) deger_yaz(o, sira[i]);
    for (int v = 0; v < ng; v++) { fprintf(o, "    g[%d] = ", v); V(g[v]); fprintf(o, ";\n"); }
    fprintf(o, "}\n");
}
int main(int argc, char **argv) {
    if (argc != 3) { fprintf(stderr, "kullanim: turev say|c dosya\n"); return 2; }
    ht = calloc(1 << 23, sizeof *ht);
    int f = oku(argv[2]);
    int nf = nd;
    bellek = malloc(ED * sizeof *bellek); damga = calloc(ED, sizeof *damga);
    if (!strcmp(argv[1], "c")) { kod(stdout, f); return 0; }
    gor = calloc(ED, 1); agac = malloc(ED * sizeof *agac);
    long fs = dag_say(f);
    for (int i = 0; i < ED; i++) agac[i] = -1;
    double fa = agac_say(f);
    int *g = malloc(ng * sizeof *g);
    for (int v = 0; v < ng; v++) g[v] = sembolik(f, v);
    memset(gor, 0, ED);
    long gs = 0; for (int v = 0; v < ng; v++) gs += dag_say(g[v]);   /* butun gradyan, paylasimli */
    for (int i = 0; i < ED; i++) agac[i] = -1;
    double ga = 0; for (int v = 0; v < ng; v++) ga += agac_say(g[v]);
    printf("%d girdi; f: %ld islem (agac olarak %.0f); sembolik gradyan: %ld islem paylasimli, %.3g agac olarak; dugum %d -> %d\n",
           ng, fs, fa, gs, ga, nf, nd);
    return 0;
}
```

</details>

