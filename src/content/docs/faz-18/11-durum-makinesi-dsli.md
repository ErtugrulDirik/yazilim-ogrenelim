---
title: "18.11 Vaka 1: durum makinesi DSL'i"
description: "Aynı durum makinesinden iki farklı C: iç içe switch ve geçiş tablosu ile genel bir döngü; koşulların ve eylemlerin tabloda fonksiyon işaretçisi olması; iki çıktının assembly'si: derleyicinin switch'i dallanmasız koda çevirmesi, tablonun dolaylı çağrıları; rastgele üretilen 4 ile 64 durumlu makinelerde hız ve kod boyutu; tablonun beklenenden büyük çıkması ve nedeni; sabit boyutlu tablolar ve üreticide sınır denetimi."
---

Bir durum makinesi, Faz 1'de akış diyagramıyla çizdiğimiz, Faz 14'te DFA olarak tanımladığımız, Faz 15'teki sözcük çözümleyicinin içinde gizlenen yapı. Bu fazın ilk vakası, durum makinesi DSL'inden C üretmenin iki klasik yolunu yan yana koyuyor ve Faz 7 ile Faz 11'deki araçlarla (assembly, ölçüm) karşılaştırıyor: **iç içe switch** ve **geçiş tablosu**. İkisi de Ders 18.5'teki anlamı uyguluyor; farkları makine kodunda.

---

## 1. İki üretim

Bu dersin örneği Ders 18.4'ten beri kullandığımız turnike; `prot dot` ile çizilmiş hali (Ders 18.22):

![Turnike makinesinin prot dot ve Graphviz ile üretilen durum diyagramı](../../../assets/faz-18/turnike.svg)

`prot c` varsayılan olarak bir `switch` üretiyor (Ders 18.6'da gördük); `-tablo` ile bir veri tablosu ve onu dolaşan genel bir döngü:

```text
$ prot c turnike.prot turnike_t -tablo
```

```c
static int Turnike_k0(const Turnike *m, const int64_t *p) {
    (void)m; (void)p;
    const int64_t p_deger = p[0]; (void)p_deger;
    return (prot_topla(m->v_bakiye, p_deger) >= INT64_C(50));
}
static void Turnike_e0(Turnike *m, const int64_t *p) {
    (void)m; (void)p;
    const int64_t p_deger = p[0]; (void)p_deger;
    m->v_bakiye = prot_cikar(prot_topla(m->v_bakiye, p_deger), INT64_C(50));
    PROT_YAZDIR("kapi acildi\n");
}
static void Turnike_e1(Turnike *m, const int64_t *p) {
    (void)m; (void)p;
    const int64_t p_deger = p[0]; (void)p_deger;
    m->v_bakiye = prot_topla(m->v_bakiye, p_deger);
    PROT_YAZDIR("bakiye %lld\n", (long long)m->v_bakiye);
}
static void Turnike_e2(Turnike *m, const int64_t *p) {
    (void)m; (void)p;
    PROT_YAZDIR("alarm: jetonsuz gecis\n");
}
static void Turnike_e3(Turnike *m, const int64_t *p) {
    (void)m; (void)p;
    PROT_YAZDIR("ariza bildirildi\n");
}
static void Turnike_e4(Turnike *m, const int64_t *p) {
    (void)m; (void)p;
    m->v_gecen = prot_topla(m->v_gecen, INT64_C(1));
}
static void Turnike_e5(Turnike *m, const int64_t *p) {
    (void)m; (void)p;
    const int64_t p_deger = p[0]; (void)p_deger;
    m->v_bakiye = prot_topla(m->v_bakiye, p_deger);
    PROT_YAZDIR("kapi acildi\n");
}
static void Turnike_e6(Turnike *m, const int64_t *p) {
    (void)m; (void)p;
    PROT_YAZDIR("ariza bildirildi\n");
}
typedef struct {
    unsigned char olay, hedef;
    int (*kosul)(const Turnike *, const int64_t *);
    void (*eylem)(Turnike *, const int64_t *);
} Turnike_Gecis;
static const Turnike_Gecis Turnike_tablo[] = {
    {Turnike_O_jeton, Turnike_D_Acik, Turnike_k0, Turnike_e0},   /* Kilitli */
    {Turnike_O_jeton, Turnike_D_Kilitli, 0, Turnike_e1},   /* Kilitli */
    {Turnike_O_gec, Turnike_D_Kilitli, 0, Turnike_e2},   /* Kilitli */
    {Turnike_O_ariza, Turnike_D_Bozuk, 0, Turnike_e3},   /* Kilitli */
    {Turnike_O_gec, Turnike_D_Kilitli, 0, Turnike_e4},   /* Acik */
    {Turnike_O_jeton, Turnike_D_Acik, 0, Turnike_e5},   /* Acik */
    {Turnike_O_ariza, Turnike_D_Bozuk, 0, Turnike_e6},   /* Acik */
    {Turnike_O_onar, Turnike_D_Kilitli, 0, 0},   /* Bozuk */
};
static const unsigned short Turnike_ilk[] = {0, 4, 7, 8};   /* durum i'nin gecisleri: [ilk[i], ilk[i+1]) */

int Turnike_adim(Turnike *m, Turnike_Olay o, const int64_t *p) {
    for (unsigned i = Turnike_ilk[m->durum]; i < Turnike_ilk[m->durum + 1]; i++) {
        const Turnike_Gecis *g = &Turnike_tablo[i];
        if (g->olay != o || (g->kosul && !g->kosul(m, p))) continue;
        if (g->eylem) g->eylem(m, p);
        m->durum = (Turnike_Durum)g->hedef;
        return 1;
    }
    return 0;
}
```

Tablo biçiminde:

- Her geçişin **koşulu** ve **eylemleri** ayrı birer `static` fonksiyon (`Turnike_k0`, `Turnike_e0`, ...). Tablo bunların adreslerini tutuyor; koşulu ya da eylemi olmayan geçişlerde işaretçi `0`.
- `Turnike_tablo`, bütün geçişleri durumlara göre sıralı olarak içeriyor; `Turnike_ilk[d]`, *d* durumunun geçişlerinin tablodaki başlangıcı (Faz 8'deki sıkıştırılmış satır, CSR, düzeni).
- `Turnike_adim` makineden bağımsız bir döngü: o anki durumun geçişlerini sırayla deniyor, ilk uyanı uyguluyor. Ders 18.5'teki "ilk uyan geçiş" kuralının birebir hali; yapı olarak da referans yorumlayıcıya (Ders 18.5) çok yakın, yalnızca koşullar ve eylemler ağaç yerine derlenmiş fonksiyonlar.

Üretici tarafında iki biçim aynı modelden, aynı ifade çeviricisiyle (`ifade_c`) çıkıyor; fark yalnızca kodun **iskeletinde**:

```c
/* ---- makine: gecis tablosu; kosullar ve eylemler ayri fonksiyonlar ---- */
static void makine_tablo(Yazici *c, const Makine *m) {
    int n = 0;
    for (int i = 0; i < m->ndurum; i++)
        for (int j = 0; j < m->durum[i].ng; j++, n++) {
            const Durum *d = &m->durum[i];
            const Gecis *g = &d->g[j];
            O = &m->olay[g->olay];
            if (g->kosul) {
                yaz(c, "static int %s_k%d(const %s *m, const int64_t *p) {", m->ad, n, m->ad);
                c->girinti++;
                yaz(c, "(void)m; (void)p;");
                param_yerelleri(c, O);
                dsl_satiri(c, g->kosul->k);
                yaz(c, "return %s;", ifade_metni(g->kosul));
                c_satirina_don(c);
                c->girinti--;
                yaz(c, "}");
            }
            if (d->cikis || g->eylem || m->durum[g->hedef].giris) {
                yaz(c, "static void %s_e%d(%s *m, const int64_t *p) {", m->ad, n, m->ad);
                c->girinti++;
                yaz(c, "(void)m; (void)p;");
                param_yerelleri(c, O);
                eylemler_c(c, d->cikis);
                eylemler_c(c, g->eylem);
                eylemler_c(c, m->durum[g->hedef].giris);
                c_satirina_don(c);
                c->girinti--;
                yaz(c, "}");
            }
        }
    yaz(c, "typedef struct {");
    yaz(c, "    unsigned char olay, hedef;");
    yaz(c, "    int (*kosul)(const %s *, const int64_t *);", m->ad);
    yaz(c, "    void (*eylem)(%s *, const int64_t *);", m->ad);
    yaz(c, "} %s_Gecis;", m->ad);
    yaz(c, "static const %s_Gecis %s_tablo[] = {", m->ad, m->ad);
    n = 0;
    int ilk[65];
    for (int i = 0; i < m->ndurum; i++) {
        ilk[i] = n;
        for (int j = 0; j < m->durum[i].ng; j++, n++) {
            const Gecis *g = &m->durum[i].g[j];
            int eylem = m->durum[i].cikis || g->eylem || m->durum[g->hedef].giris;
            char *k = g->kosul ? ad("%s_k%d", m->ad, n) : strdup("0");
            char *e = eylem ? ad("%s_e%d", m->ad, n) : strdup("0");
            yaz(c, "    {%s, %s, %s, %s},   /* %s */", olay_adi(m, g->olay), durum_adi(m, g->hedef), k, e, m->durum[i].ad);
        }
    }
    ilk[m->ndurum] = n;
    yaz(c, "};");
    char satir[1024] = "";
    for (int i = 0; i <= m->ndurum; i++) { char b[16]; snprintf(b, sizeof b, "%s%d", i ? ", " : "", ilk[i]); strcat(satir, b); }
    yaz(c, "static const unsigned short %s_ilk[] = {%s};   /* durum i'nin gecisleri: [ilk[i], ilk[i+1]) */", m->ad, satir);
    yaz(c, "");
    yaz(c, "int %s_adim(%s *m, %s_Olay o, const int64_t *p) {", m->ad, m->ad, m->ad);
    yaz(c, "    for (unsigned i = %s_ilk[m->durum]; i < %s_ilk[m->durum + 1]; i++) {", m->ad, m->ad);
    yaz(c, "        const %s_Gecis *g = &%s_tablo[i];", m->ad, m->ad);
    yaz(c, "        if (g->olay != o || (g->kosul && !g->kosul(m, p))) continue;");
    yaz(c, "        if (g->eylem) g->eylem(m, p);");
    yaz(c, "        m->durum = (%s_Durum)g->hedef;", m->ad);
    yaz(c, "        return 1;");
    yaz(c, "    }");
    yaz(c, "    return 0;");
    yaz(c, "}");
    yaz(c, "");
}
```

## 2. Assembly

İki çıktıyı `-O2` ile derleyip `Turnike_adim`'e bakalım. `switch` sürümünün başı:

```text
$ clang -O2 -S turnike.c
_Turnike_adim:                          ; @Turnike_adim
	ldr	w8, [x0]
	cmp	w8, #2
	b.eq	LBB1_12
	cmp	w8, #1
	b.eq	LBB1_7
	cbnz	w8, LBB1_11
	cmp	w1, #2
	b.eq	LBB1_16
	mov	w8, #0                          ; =0x0
	cmp	w1, #1
	b.eq	LBB1_15
	cbnz	w1, LBB1_13
	ldr	x8, [x2]
	ldr	x9, [x0, #8]
	add	x8, x9, x8
	sub	x9, x8, #50
	cmp	x8, #49
	csel	x8, x9, x8, gt
	cset	w1, gt
	str	x8, [x0, #8]
	b	LBB1_16
```

Üç ilginç şey:

- Dış `switch (m->durum)` üç durum için bir atlama tablosu değil, iki karşılaştırma (`cmp w8, #2`, `cmp w8, #1`) ve bir `cbnz` oldu: az sayıda `case` için derleyici karşılaştırma zincirini tercih ediyor (Faz 7).
- `Kilitli` durumundaki iki `jeton` geçişi (koşullu ve koşulsuz) **dallanmasız** koda dönüştü: `bakiye + deger` bir kez hesaplanıyor, iki olası yeni değer (`x8` ve `x8 - 50`) `csel` ile seçiliyor, hedef durum da `cset` ile koşulun sonucundan çıkıyor. Faz 11'deki dallanmasız programlamanın derleyici tarafından kendiliğinden yapılması; makinenin yapısı C kodunda açıkça göründüğü için mümkün.
- `yaz` eylemleri bu derlemede `PROT_YAZDIR(...)=0` ile susturulduğu için hiç kod üretmedi.

Tablo sürümünün başı:

```text
$ clang -O2 -S turnike_t.c
_Turnike_adim:                          ; @Turnike_adim
	stp	x24, x23, [sp, #-64]!           ; 16-byte Folded Spill
	stp	x22, x21, [sp, #16]             ; 16-byte Folded Spill
	stp	x20, x19, [sp, #32]             ; 16-byte Folded Spill
	stp	x29, x30, [sp, #48]             ; 16-byte Folded Spill
	add	x29, sp, #48
	ldr	w8, [x0]
Lloh0:
	adrp	x24, _Turnike_ilk@PAGE
Lloh1:
	add	x24, x24, _Turnike_ilk@PAGEOFF
	ldrh	w22, [x24, x8, lsl #1]
	add	w9, w8, #1
	ldrh	w9, [x24, w9, uxtw #1]
	cmp	w22, w9
	b.hs	LBB1_7
	mov	x20, x2
	mov	x21, x1
	mov	x19, x0
	mov	w9, #24                         ; =0x18
Lloh2:
	adrp	x10, _Turnike_tablo@PAGE
Lloh3:
	add	x10, x10, _Turnike_tablo@PAGEOFF
	umaddl	x23, w22, w9, x10
	b	LBB1_3
LBB1_2:                                 ;   in Loop: Header=BB1_3 Depth=1
	add	x22, x22, #1
	add	w9, w8, #1
	ldrh	w9, [x24, w9, uxtw #1]
	add	x23, x23, #24
	cmp	x22, x9
	b.hs	LBB1_7
LBB1_3:                                 ; =>This Inner Loop Header: Depth=1
	ldrb	w9, [x23]
	cmp	w21, w9
	b.ne	LBB1_2
	cbnz	w22, LBB1_8
	ldr	x8, [x23, #8]
	mov	x0, x19
	mov	x1, x20
	blr	x8
```

Burada bir döngü var: `Turnike_ilk`'ten aralık okunuyor, her girişin olayı (`ldrb w9, [x23]`) karşılaştırılıyor, eşleşince koşul fonksiyonu **dolaylı** olarak çağrılıyor (`blr`). Derleyici koşulu ve eylemi satır içine alamıyor, çünkü hangi fonksiyonun çağrılacağını ancak çalışma anında tablo söylüyor. Fonksiyonun başındaki dört `stp`, döngü boyunca çağrılar arasında yaşayan değerleri korumak için yığına kaydedilen yazmaçlar.

## 3. Hız ve boyut

İki küçük makinede (Ders 18.6'daki aynı ölçüm sürücüsüyle) fark büyüktü: `turnike`'de `switch` yaklaşık 4 ns, tablo 9–10 ns. Daha büyük makinelerde ne olur? Rastgele makineler üreten bir betik:

```python
# buyuk_uret.py D O: D durumlu, O olayli rastgele bir Protokol makinesi (Ders 18.11)
import random, sys
D, O = int(sys.argv[1]), int(sys.argv[2])
random.seed(D * 1000 + O)
print(f"# buyuk_uret.py {D} {O} ile uretildi")
print("makine Buyuk {")
print("    olay " + ", ".join(f"o{i}(x)" for i in range(O)) + ";")
print("    degisken n = 0;")
for d in range(D):
    print(f"    {'baslangic ' if d == 0 else ''}durum d{d} {{")
    for o in random.sample(range(O), max(1, O // 2)):          # her durum olaylarin yarisini isliyor
        if random.random() < 0.3:
            print(f"        o{o} [x > {random.randint(0, 20)}] -> d{random.randrange(D)} {{ n = n + x; }}")
        print(f"        o{o} -> d{random.randrange(D)};")
    print("    }")
print("}")
```

Her durum olayların yarısını işliyor, geçişlerin %30'unun önünde bir koşullu geçiş var; makine her olayda rastgele bir durumdan rastgele bir duruma geçiyor. Dört büyüklükte, aynı 5 milyon rastgele olayla:

```text
$ ./olcek.sh
D x O         gecis   yorum ns  switch ns   tablo ns  switch bayt   tablo bayt
4 x 4            10       11.6       4.08      11.00          228      320+314
16 x 8           81       11.5       6.53      10.31         1380     836+2170
64 x 16         664       14.1      11.50      12.75        10464   5696+16706
64 x 48        1969       21.3      10.42      18.44        12668  15812+48282
```

(Süreler olay başına ve beş ölçümün en iyisi; boyutlar `size -m` ile nesne dosyasının bölümleri: `switch` için yalnızca kod, tablo için kod ve sabit veri.)

Okunacaklar:

- **`switch` her büyüklükte en hızlı**, ama farkı makine büyüdükçe azalıyor. Büyük makinelerde süreyi belirleyen şey artık kodun kendisi değil, **dallanma tahmini**: makine her olayda rastgele bir duruma gidiyor ve bir sonraki `switch` dallanması öngörülemiyor (Faz 11). Bir dallanma yanlış tahmini birkaç nanosaniye tutuyor; bu, iki uygulamanın da ödediği ortak bir bedel.
- **Tablo, beklenenin aksine daha küçük değil.** Tablo tabanlı kod için sık duyulan bir iddia "tablolar daha az yer kaplar". Burada her tablo girişi 24 bayt (iki bayt olay ve hedef, hizalama, iki 8 baytlık fonksiyon işaretçisi) ve her koşul ve eylem kendi fonksiyonunu taşıyor (her biri bir giriş ve çıkış kodu). 64 × 48'lik makinede tablo sürümü toplamda `switch` sürümünün birkaç katı yer tutuyor. Fonksiyon işaretçileri yerine küçük indisler, ortak eylemleri paylaşmak ve koşulsuz geçişlerde boş girişleri atmak bunu azaltır; Ders 18.12'deki DFA tabloları (karakter sınıflarıyla sıkıştırılmış) bunun örneği.
- **Yorumlayıcı** 64 × 16'da ikisine yaklaşıyor: işin büyük kısmı artık dallanma tahmini ve bellek erişimi, yorumlama yükü göreli olarak küçük. 64 × 48'de ise durum başına geçiş sayısı arttığı için (24 olay, bir kısmı koşullu iki geçişli) hem yorumlayıcı hem tablo, geçiş listesini sırayla dolaştıkları için yeniden geride kalıyor; `switch` ise olay için doğrudan doğru `case`'e atlıyor.

Tablonun asıl avantajları başka yerde: tablo bir **veri** olduğu için çalışma anında değiştirilebilir (yeni bir yapılandırma yüklemek), seri hale getirilebilir, başka bir dilden okunabilir ve kod boyutu, makinenin karmaşıklığı arttıkça daha öngörülebilir. Gömülü sistemlerde tabloların salt okunur belleğe (flash) konabilmesi de bir avantaj; ama bu ölçümdeki tablo fonksiyon işaretçileri içerdiği için yükleme anında yeniden yerleştirme (relocation) gerektiriyor ve bu yüzden `__TEXT` değil `__DATA` bölütünde (`__DATA, __const`). İşaretçi yerine indis tutan bir tablo bu sorunu da çözer.

## 4. Üreticide sınırlar

Ölçeklendirme denemesinin ilk sürümünde 200 durumlu bir makine `prot`'u çökertti: araç sabit boyutlu diziler kullanıyor (`Durum durum[64]`) ve ayrıştırıcı bunu denetlemiyordu. Bir kod üreticisinin girdisi bir kullanıcının dosyası; bir derleyicinin hiçbir girdide çökmemesi gerektiği gibi (Ders 15.5), bir üreticinin de çökmemesi gerekiyor. Düzeltilmiş ayrıştırıcı her tabloyu doldurmadan önce denetliyor:

```c
static int sinir_asildi(int n, int en_cok, const char *ne) {   /* sabit boyutlu tablolar: tasmadan once dur */
    if (n < en_cok) return 0;
    tani(s.k, "hata", "en fazla %d %s desteklenir", en_cok, ne);
    kurtariliyor = 1;                                 /* ayristirmayi burada birak: kalan girdi okunmaz, */
    s.tur = S_SON;                                    /* zincirleme hata da basilmaz */
    return 1;
}
```

```text
$ python3 buyuk_uret.py 200 32 > b200.prot && prot denetle b200.prot
b200.prot:1466:11: hata: en fazla 64 durum desteklenir
 1466 |     durum d64 {
      |           ^~~
1 hata
```

Sınır aşılınca ayrıştırma duruyor ve başka mesaj basılmıyor (Ders 18.4'teki `kurtariliyor` bayrağı); kalan dosyada üretilecek hatalar sınırın yan ürünü olurdu. Kalıcı çözüm dinamik diziler; bu araçta bilinçli olarak sabit sınırlar bırakıldı (Faz 4'teki sabit boyutlu yapılar gibi), ama sınırlar artık belgelenmiş ve denetleniyor.

---

## Alıştırmalar

**1** – Turnike makinesinde `Acik` durumunda `jeton` geçişini silersek `switch` sürümünün assembly'si nasıl değişir? Tablo sürümünün tablosu?

**2** – Tablo girişlerini 24 bayttan 4 bayta indirmek için ne yapılabilir? Koşul ve eylem fonksiyonlarının adresleri yerine ne saklanır?

**3** – Rastgele makinelerde dallanma tahmini neden kötü? Gerçek bir protokolde olay dizileri rastgele mi? Ölçüm bu açıdan iyimser mi kötümser mi?

**4** – `switch` sürümünde bir durumun çok sayıda olayı varsa derleyici hangi yapıyı seçer? Clang'ın bir atlama tablosu ürettiğini assembly'de nasıl anlarsın?

<details>
<summary>Cevaplar</summary>

**1** – `switch` sürümünde `Acik` durumunun bloğundan `jeton` karşılaştırması ve onun eylemi (bakiyeye ekleme) kaybolur; `Acik`'te `jeton` gelince 0 döndüren kola düşülür. Tablo sürümünde `Acik`'in aralığı bir giriş kısalır, `Turnike_ilk` dizisindeki sonraki indisler bir azalır ve bir eylem fonksiyonu eksilir.

**2** – Bütün farklı koşul ve eylem fonksiyonlarını iki ayrı diziye koyup tabloda yalnızca **indislerini** (birer bayt) saklamak; olay ve hedef de birer bayt: toplam 4 bayt. Bedeli her çağrıda bir ek dolaylılık (indisten adrese). Bir adım ötesi, eylemleri bir bytecode'a çevirip tabloyu tamamen veri yapmak; bu, yorumlayıcıya geri dönmek demek.

**3** – Her olay ve her hedef bağımsız ve düzgün dağılımlı rastgele; işlemcinin dallanma tahmincisinin yakalayabileceği bir örüntü yok. Gerçek protokollerde olaylar büyük ölçüde öngörülebilir (bağlan, giriş, birçok veri, kapat); tahmin daha iyi çalışır ve `switch` sürümünün avantajı büyür. Bu ölçüm iki sürüm için de **kötümser**.

**4** – Yoğun ve çok sayıda `case` değeri için bir atlama tablosu: assembly'de `adr`/`adrp` ile bir tablonun adresinin alınması, `ldrb`/`ldrh` ile o tablodan bir kayma okunması ve `br` ile dolaylı atlama, ayrıca `.byte`/`.short` girişli bir veri bölümü (`LJTI...` etiketleri).

</details>

---

## Kaynaklar

- Miro Samek, *Practical UML Statecharts in C/C++*, 2. baskı, Newnes, 2008, Bölüm 3 (iç içe switch, durum tablosu ve durum deseni karşılaştırması).
- Martin Fowler, *Domain-Specific Languages*, Addison-Wesley, 2010, Bölüm 51 ("State Machine") ve 52 ("Transformer Generation").
- Agner Fog, *The Microarchitecture of Intel, AMD and VIA CPUs*, bölüm "Branch prediction" (çevrimiçi).
- Ragel State Machine Compiler belgeleri (tablo ve "goto" tabanlı çıktı biçimleri).

**Sıradaki ders:** Vaka 2: regex'ten C'ye. Faz 14'teki Thompson NFA → alt küme yapısı → küçültme zincirini kullanıp bir düzenli ifadeyi doğrudan C fonksiyonuna derlemek; doğrudan kodlanmış ve tablo tabanlı iki çıktının POSIX `regexec` ile karşılaştırılması.
