---
title: "18.5 DSL semantiği"
description: "Protokol makinelerinin anlamını Faz 17'deki işlemsel semantikle yazmak: yapılandırma, olay ve geçiş kuralları; geçiş seçimi, yok sayılan olaylar, kendine geçişte çıkış ve giriş eylemleri gibi bilinçli anlam kararları; ifadelerin anlamı: 64 bitte sarma, sıfıra bölme, kısa devre ve C'nin tanımsız davranışlarından kaçınmak; belirlenimcilik; kuralların birebir çevirisi olan referans yorumlayıcı ve izli çalıştırmalar."
---

Ders 18.4'teki ayrıştırıcı ve denetleyici bir Protokol dosyasının **iyi biçimli** olup olmadığına karar veriyor. Ama "bu makine ne yapar?" sorusunun cevabını henüz hiçbir yerde yazmadık. Faz 17'nin ana dersi şuydu: bir kod üreticisinin doğru olduğunu söyleyebilmek için kaynak dilin anlamı **tanımlı** olmalı (Ders 17.1). Bu ders Protokol DSL'inin anlamını Ders 17.6–17.7'deki işlemsel semantikle yazıyor ve o kuralların birebir çevirisi olan bir **referans yorumlayıcı** veriyor. Bundan sonraki her üretici (Ders 18.6, 18.11) bu yorumlayıcıyla aynı şeyi yapmak zorunda; Ders 18.19'daki testler bunu denetleyecek.

---

## 1. Yapılandırma

Bir makinenin o anki hali bir **yapılandırma** (Ders 17.6):

$$
\langle d, \sigma \rangle
$$

*d* o anki durum, σ makinenin değişkenlerinden tam sayılara bir eşleme. Başlangıç yapılandırması $\langle d_0, \sigma_0' \rangle$: $d_0$ `baslangic` ile işaretlenen durum, $\sigma_0$ değişkenlerin bildirilen ilk değerleri, $\sigma_0'$ ise $d_0$'ın `giris` eylemleri $\sigma_0$ üzerinde çalıştırıldıktan sonraki eşleme.

Bir **olay** bir ad ve parametre değerleri: $e(v_1, \ldots, v_k)$. Makinenin bir adımı bir yapılandırmayı ve bir olayı yeni bir yapılandırmaya götürüyor:

$$
\langle d, \sigma \rangle \xrightarrow{\ e(\vec v)\ } \langle d', \sigma' \rangle
$$

## 2. Kurallar

*d* durumunun geçişleri yazılış sırasıyla $g_1, \ldots, g_n$ olsun. Her $g_i$'nin bir olayı $o_i$, bir koşulu $k_i$ (yazılmadıysa `true`), bir hedefi $h_i$ ve bir eylem listesi $E_i$ var. $\mathcal{E}[\![E]\!]_{\vec v}$, eylem listesinin anlamı: σ'yı atamalarla güncelleyen bir fonksiyon (Ders 17.8'deki $\mathcal{C}$'nin karşılığı); $\mathcal{B}[\![k]\!]_{\sigma, \vec v}$ koşulun değeri.

**Geçiş kuralı.** $i$, $o_i = e$ ve $\mathcal{B}[\![k_i]\!]_{\sigma,\vec v} = \texttt{true}$ olan **en küçük** indis ise:

$$
\frac{\sigma_1 = \mathcal{E}[\![\mathrm{cikis}_d]\!](\sigma) \quad \sigma_2 = \mathcal{E}[\![E_i]\!]_{\vec v}(\sigma_1) \quad \sigma' = \mathcal{E}[\![\mathrm{giris}_{h_i}]\!](\sigma_2)}{\langle d, \sigma \rangle \xrightarrow{\ e(\vec v)\ } \langle h_i, \sigma' \rangle}\ \textsc{Gecis}
$$

**Yok sayma kuralı.** Böyle bir *i* yoksa:

$$
\langle d, \sigma \rangle \xrightarrow{\ e(\vec v)\ } \langle d, \sigma \rangle \quad \textsc{Yoksay}
$$

Bu iki kural, Ders 18.3'teki alan analizinde açık bıraktığımız soruları cevaplıyor. Her biri bilinçli bir **anlam kararı**; başka seçimler de makul olurdu:

| Soru | Seçimimiz | Başka bir makul seçim |
| --- | --- | --- |
| Birden çok geçiş uyarsa? | yazılış sırasında ilki | hata ("belirlenimci değil"); rastgele biri; hepsi (eşzamanlı) |
| Hiçbiri uymazsa? | olay yok sayılır | hata; ayrı bir "işlenmeyen olay" eylemi |
| Eylemlerin sırası | çıkış, geçiş, giriş | geçiş, çıkış, giriş (bazı araçlar) |
| Kendine geçiş | çıkış ve giriş çalışır | hiçbiri çalışmaz ("iç geçiş") |
| Koşulun gördüğü σ | geçişten önceki | — |
| `son` durumda olay gelirse | sıradan bir durum gibi: geçiş yoksa yok sayılır | hata |

Bir anlamı yazılı olarak sabitlemenin değeri, bu tür soruların cevabının **tek** bir yerde olması. Yazılmazsa cevabı yorumlayıcının, C üreticisinin, testlerin ve belgenin her biri kendi bildiği gibi verir ve zamanla birbirinden ayrılırlar.

**Belirlenimcilik.** Kurallar belirlenimci: "en küçük indis" seçimi her yapılandırma ve olay için tek bir sonuç veriyor (Ders 17.6'daki teoremin aynısı; ispat da aynı: iki kuralın koşulları birbirini dışlıyor, Geçiş'te seçilen *i* tek). Ders 18.4'teki "gölgelenen geçiş" uyarısı da bu seçimin sonucu: koşulsuz bir geçişten sonra gelen aynı olaylı geçiş hiçbir zaman en küçük indis olamaz.

## 3. İfadelerin anlamı

Koşulların ve eylemlerin değerleri tam sayılar. İlk akla gelen tanım "C'deki gibi" olurdu; ama C'nin tam sayı aritmetiği tanımsız davranışlarla dolu (Ders 17.1): işaretli taşma, sıfıra bölme, `INT64_MIN / -1`. Bir DSL bu boşlukları **kapatmalı**, çünkü:

1. Kullanıcı C programcısı olmayabilir; "taşarsa her şey olabilir" bir DSL için kabul edilemez bir cevap.
2. Referans yorumlayıcı ile üretilen kodun **her** girdide aynı sonucu vermesi gerekiyor. C'nin tanımsız davranışı, derleyicinin ve optimizasyon düzeyinin seçimine göre farklı sonuçlar demek.

Seçimlerimiz:

$$
\mathcal{A}[\![a \oplus b]\!] = \mathrm{sar}_{64}(\mathcal{A}[\![a]\!] \oplus \mathcal{A}[\![b]\!]) \qquad \oplus \in \{+, -, *\}
$$

$$
\mathcal{A}[\![a / b]\!] = \begin{cases} 0 & \mathcal{A}[\![b]\!] = 0 \\ \mathrm{sar}_{64}(-\mathcal{A}[\![a]\!]) & \mathcal{A}[\![b]\!] = -1 \\ \mathcal{A}[\![a]\!] \mathbin{/} \mathcal{A}[\![b]\!] \ (\text{sıfıra doğru}) & \text{diğer} \end{cases}
$$

$\mathrm{sar}_{64}$, sonucu $2^{64}$ modunda alıp ikiler tümleyeniyle yorumlamak (Faz 3): Java ve Rust'ın `wrapping_*` işlemleri gibi. `x / 0 = 0` alışılmadık ama bazı diller (Pony, bazı akıllı sözleşme dilleri) aynı seçimi yapıyor; alternatif, sıfıra bölmenin makineyi bir hata durumuna götürmesi. `&&` ve `||` kısa devreli (Ders 17.6'daki E-Ve kuralları); karşılaştırmalar 0 ya da 1 veriyor.

C'de bu anlam, taşmayı tanımlı olan **işaretsiz** aritmetikle hesaplayıp sonucu işaretliye çevirerek elde ediliyor:

```c
/* ---- aritmetik: C'deki tanimsiz davranislari tanimli hale getiren kurallar ---- */
static long long sar(unsigned long long x) { return (long long)x; }
long long ifade_degeri(const Ifade *e, const long long *v, const long long *p) {
    switch (e->tur) {
    case I_SAYI: case I_MANTIK: return e->n;
    case I_AD: return e->bag == B_PARAMETRE ? p[e->no] : v[e->no];
    case I_TEKLI: {
        long long a = ifade_degeri(e->a, v, p);
        return e->op == '!' ? !a : sar(0ULL - (unsigned long long)a);
    }
    case I_IKILI: break;
    }
    long long a = ifade_degeri(e->a, v, p);
    if (e->op == OP_VE) return a && ifade_degeri(e->b, v, p);      /* kisa devre */
    if (e->op == OP_VEYA) return a || ifade_degeri(e->b, v, p);
    long long b = ifade_degeri(e->b, v, p);
    switch (e->op) {
    case '+': return sar((unsigned long long)a + (unsigned long long)b);
    case '-': return sar((unsigned long long)a - (unsigned long long)b);
    case '*': return sar((unsigned long long)a * (unsigned long long)b);
    case '/': return b == 0 ? 0 : (b == -1 ? sar(0ULL - (unsigned long long)a) : a / b);
    case '%': return b == 0 || b == -1 ? 0 : a % b;
    case '<': return a < b; case '>': return a > b;
    case OP_KE: return a <= b; case OP_BE: return a >= b;
    case OP_ESIT: return a == b; case OP_FARK: return a != b;
    }
    return 0;
}

FILE *yaz_cikti;
static void eylemler(const Eylem *y, long long *v, const long long *p, FILE *cikti) {
    cikti = yaz_cikti;
    for (; y; y = y->sonraki) {
        if (y->tur == E_ATAMA) { v[y->no] = ifade_degeri(y->e, v, p); continue; }
        if (!cikti) continue;
        fprintf(cikti, "%s", y->metin);
        for (int i = 0; i < y->narg; i++) fprintf(cikti, " %lld", ifade_degeri(y->arg[i], v, p));
        fputc('\n', cikti);
    }
}
```

## 4. Referans yorumlayıcı

Kurallar `olay_isle`'de birebir:

```c
/* ---- kurallar ---- */
void ilk_yapilandirma(const Makine *m, Yapilandirma *y) {
    y->durum = m->baslangic;
    for (int i = 0; i < m->ndeg; i++) y->v[i] = m->deg[i].ilk;
    eylemler(m->durum[m->baslangic].giris, y->v, NULL, stdout);
}

int olay_isle(const Makine *m, Yapilandirma *y, int olay, const long long *p, FILE *iz) {
    const Durum *d = &m->durum[y->durum];
    for (int i = 0; i < d->ng; i++) {
        const Gecis *g = &d->g[i];
        if (g->olay != olay) continue;
        if (g->kosul && !ifade_degeri(g->kosul, y->v, p)) continue;
        if (iz) {
            fprintf(iz, "  %s --%s", d->ad, m->olay[olay].ad);
            if (m->olay[olay].nparam) {
                fputc('(', iz);
                for (int k = 0; k < m->olay[olay].nparam; k++) fprintf(iz, "%s%lld", k ? ", " : "", p[k]);
                fputc(')', iz);
            }
            fprintf(iz, "--> %s\n", m->durum[g->hedef].ad);
        }
        eylemler(d->cikis, y->v, p, stdout);
        eylemler(g->eylem, y->v, p, stdout);
        eylemler(m->durum[g->hedef].giris, y->v, p, stdout);
        y->durum = g->hedef;
        return 1;
    }
    if (iz) fprintf(iz, "  %s: '%s' yok sayildi\n", d->ad, m->olay[olay].ad);
    return 0;
}
```

Geçişler yazılış sırasıyla deneniyor ve ilk uyan seçiliyor (Gecis); döngü bitince olay yok sayılıyor (Yoksay). Eylemler kuraldaki sırayla: kaynağın `cikis`'ı, geçişin kendi eylemleri, hedefin `giris`'ı. Yorumlayıcı bilerek basit: hız için değil, **açıklık** için yazıldı. "Bir Protokol makinesi ne yapar?" sorusunun cevabı bu 30 satır.

İzli çalıştırma, Ders 17.6'daki küçük adım izlerinin karşılığı (her satır bir kural uygulaması):

```text
$ prot calistir turnike.prot "jeton 20; jeton 20; gec; jeton 25; gec; ariza; jeton 50; onar" -iz
baslangic: Kilitli
  Kilitli --jeton(20)--> Kilitli
bakiye 20
  Kilitli --jeton(20)--> Kilitli
bakiye 40
  Kilitli --gec--> Kilitli
alarm: jetonsuz gecis
  Kilitli --jeton(25)--> Acik
kapi acildi
  Acik --gec--> Kilitli
  Kilitli --ariza--> Bozuk
ariza bildirildi
  Bozuk: 'jeton' yok sayildi
  Bozuk --onar--> Kilitli
son: Kilitli  [bakiye=15, gecen=1]  (8 olay, 7 gecis)
```

`Bozuk`'ta `jeton` için bir geçiş yok: Yoksay kuralı. Kendine geçişte giriş eyleminin yeniden çalıştığı bir örnek (tablodaki "kendine geçiş" kararı):

```text
$ prot calistir turnike.prot "jeton 60; jeton 5; gec" -iz
baslangic: Kilitli
  Kilitli --jeton(60)--> Acik
kapi acildi
  Acik --jeton(5)--> Acik
kapi acildi
  Acik --gec--> Kilitli
son: Kilitli  [bakiye=15, gecen=1]  (3 olay, 3 gecis)
```

`Acik --jeton--> Acik` geçişinde "kapi acildi" ikinci kez yazıldı. Bu istenmeyen bir davranışsa kural değil model değişmeli: `Acik`'teki `jeton` geçişini yazmamak (olay yok sayılır) ya da giriş eylemini geçişin eylemine taşımak.

Aritmetik kararların sonuçları:

```text
# hesap.prot: eylemlerinde cok aritmetik olan bir makine (Ders 18.6, 18.19)
makine Hesap {
    olay a(x), b(x);
    degisken s = 0, t = 1, u = 0;
    baslangic durum D {
        a [x > 3] -> E { s = s + x * x - t; t = t * 3 + x; u = (u + s) % 1000; }
        a -> D { s = s - x; }
        b -> D { t = t + 1; }
    }
    durum E {
        b [s % 2 == 0] -> D { u = u + t / (x + 10); }
        b -> E { s = s * 2 + 1; }
        a -> E { t = t - x; }
    }
}
```

```text
$ prot calistir hesap.prot "a 3037000500; b -10" -iz
baslangic: D
  D --a(3037000500)--> E
  E --b(-10)--> E
son: E  [s=290948383, t=3037000503, u=-617]  (2 olay, 2 gecis)
$ prot calistir hesap.prot "a 5; b -10" -iz
baslangic: D
  D --a(5)--> E
  E --b(-10)--> D
son: D  [s=24, t=8, u=24]  (2 olay, 2 gecis)
```

İlk çalıştırmada 3037000500² ≈ 9,22·10¹⁸, `int64_t`'nin üst sınırını (2⁶³ − 1 ≈ 9,22·10¹⁸) biraz aşıyor ve sarıyor: `s` negatif oluyor (`u = -617` bunun izi), sonra `s * 2` yeniden sarıp pozitife dönüyor. İkinci çalıştırmada `t / (x + 10)`, `x = -10` için sıfıra bölme: `u` değişmedi (24 + 0). C'de ikisi de tanımsız davranış olurdu; burada sonuç tek ve tanımlı.

## 5. Neden referans yorumlayıcı?

Bu fazın her üreticisi için aynı yapı kullanılacak:

1. DSL'in anlamı **kurallarla** yazılır.
2. Kuralların birebir çevirisi olan, basit ve yavaş bir **referans yorumlayıcı** yazılır.
3. Hızlı **üretici** yazılır (Ders 18.6, 18.11).
4. Üretilen kod, rastgele ve hedeflenmiş girdilerde referans yorumlayıcıyla **karşılaştırılır** (fark testi; Ders 18.19).

Faz 16'da MiniC'nin her optimizasyonunu Clang'a karşı sınadık; burada karşılaştırılacak bir "Clang" yok, onun yerine kendi referansımızı yazıyoruz. Referansın kendisinin doğruluğu, kurallarla yan yana okunarak denetleniyor; kuralların bu kadar kısa olmasının bir nedeni de bu.

---

## Alıştırmalar

**1** – Geçiş seçimini "birden çok geçiş uyarsa hata" olarak değiştirseydik `turnike.prot` geçerli kalır mıydı? `Kilitli`'deki iki `jeton` geçişini bu anlama uygun yeniden yaz.

**2** – Eylem sırasını "geçiş, çıkış, giriş" yapsaydık hangi örnekte sonuç değişirdi? Bir makine kur.

**3** – `x % 0` için anlam ne olmalı? Yorumlayıcı `x % -1` için neden ayrı bir durum kullanıyor?

**4** – `yaz` eylemleri σ'yı değiştirmiyor ama bir **çıktı** üretiyor. Kurallara çıktıyı nasıl eklersin?

<details>
<summary>Cevaplar</summary>

**1** – Hayır: `jeton` geldiğinde bakiye ≥ 50 ise iki geçiş de uyar (ikincisi koşulsuz). Koşulları ayrık yazmak gerekir: `jeton [bakiye + deger >= 50] -> Acik ...` ve `jeton [bakiye + deger < 50] -> Kilitli ...`. Bu anlam, kullanıcıyı her olay için koşulların ayrıklığını düşünmeye zorlar (ve denetleyicinin bunu kanıtlaması bir SMT sorusudur, Faz 19).

**2** – Çıkış eyleminin, geçiş eyleminin yazdığı bir değişkeni okuduğu ya da üzerine yazdığı her makinede. Örneğin `durum A { cikis { n = 0; } e -> B { n = 5; } }`: bizim sıramızla `n = 5`, öbür sırayla `n = 0`.

**3** – Bölmeyle tutarlı olması için `x % 0 = 0` seçildi: `(x / y) * y + x % y == x` özdeşliği `y = 0`'da `0 + 0 == x` olur ve ancak `x = 0` için tutar; tam bir tutarlılık mümkün değil, bu yüzden basit olan seçildi. `x % -1` matematikte 0; ama C'de `INT64_MIN % -1` (bölme taşacağı için) tanımsız davranış ve x86'da program çöküyor; ayrı durum bunu engelliyor.

**4** – Adımı bir çıktı dizisiyle etiketlemek: $\langle d, \sigma \rangle \xrightarrow{e(\vec v)\,/\,w} \langle d', \sigma' \rangle$, *w* eylemlerin sırasıyla ürettiği satırlar. Bir çalıştırmanın çıktısı adımların *w*'lerinin art arda eklenmesi. Testler (Ders 18.19) bu çıktıyı da karşılaştırabilir.

</details>

---

## Kaynaklar

- Gordon D. Plotkin, "A Structural Approach to Operational Semantics", 1981 (Ders 17.6).
- David Harel ve Amnon Naamad, "The STATEMATE Semantics of Statecharts", *ACM TOSEM* 5(4), 1996.
- Michael von der Beeck, "A Comparison of Statecharts Variants", *FTRTFT* 1994 (aynı diyagram dilinin yirmiden fazla farklı anlamı).
- Object Management Group, *Unified Modeling Language*, sürüm 2.5.1, 2017, Bölüm 14 (durum makineleri ve "run-to-completion" anlamı).
- The Rust Reference, "Integer overflow" ve `wrapping_*` metotları.

**Sıradaki ders:** Yorumlayıcıdan üreticiye. Aynı DSL için C kodu üretmek; üretilen kodun yapısı; yorumlayıcı ile üretilen kodun hız karşılaştırması ve üretim zamanı ile çalışma zamanı maliyetleri.
