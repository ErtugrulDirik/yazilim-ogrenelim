---
title: "18.19 Kod üreticiyi test etmek"
description: "Bir kod üreticisinin dört düzeyde sınanması: altın dosyalar ve üretimin belirlenimciliği; referans yorumlayıcıya karşı fark testi ve tanımdan üretilen testler; rastgele değerler yerine modelin sabitleri ve kapsam yönlendirmeli senaryolar (2/11'e karşı 11/11 geçiş); mutasyon testi ve eşdeğer mutantlar; gidiş-dönüş özellikleri; tanımsız davranışı UBSan ile, bellek hatalarını bulanıklaştırma ve ASan ile yakalamak; bir üretici değişikliğinde altın dosyaların ve fark testinin farklı cevapları."
---

Bir kod üreticisinde hata iki katmanlı: üreticinin kendisi yanlış olabilir (yanlış C yazıyor) ya da doğru C yazıp yanlış **şeyi** yazıyor olabilir (Ders 18.5'teki anlamdan sapıyor). Üstelik üreticinin girdisi bir dil: sonsuz sayıda olası program var ve elle yazılmış birkaç örnek bunların çok küçük bir kısmı. Bu ders, bu fazın araçlarında kullandığımız test yöntemlerini bir araya topluyor. Ders 17.11'deki ilerleme ve korunma testi, Ders 16'daki rastgele MiniC programlarıyla fark testi, Ders 18.12'deki `regexec` karşılaştırması bu dersin önceki örnekleriydi.

---

## 1. Altın dosyalar

En basit yöntem: üretilen çıktıyı bir kez elle incele, kaydet; sonraki her değişiklikte yeni çıktıyı kaydedilenle karşılaştır. Kaydedilen çıktılara **altın dosya** (golden file, snapshot) deniyor:

```sh
#!/bin/sh
# altin.sh: her ornek icin uretilen C kodunu altin/ altindaki kayitli ciktiyla karsilastirir (Ders 18.19)
#   ./altin.sh kaydet    mevcut ciktilari altin dosya olarak kaydet (elle incelendikten sonra)
cd "$(dirname "$0")"
PROT=${PROT:-./prot}
T=${TMPDIR:-/tmp}/prot_altin; mkdir -p $T
gecen=0; kalan=0
for ad in turnike oturum hesap hijyen anahtar; do
  for bicim in switch tablo; do
    secenek=""; [ $bicim = tablo ] && secenek="-tablo"
    $PROT c ornek/$ad.prot $T/$ad $secenek || exit 1
    cat $T/$ad.h $T/$ad.c | sed "s|$T/||g" > $T/cikti.txt     # dosya yolu ciktiya girmesin
    if [ "$1" = kaydet ]; then cp $T/cikti.txt altin/$ad.$bicim; continue; fi
    if cmp -s $T/cikti.txt altin/$ad.$bicim; then gecen=$((gecen + 1))
    else kalan=$((kalan + 1)); echo "FARK: $ad ($bicim)"; diff altin/$ad.$bicim $T/cikti.txt | head -12; fi
  done
done
[ "$1" = kaydet ] || echo "$gecen altin dosya ayni, $kalan farkli"
```

```text
$ ./altin.sh
10 altin dosya ayni, 0 farkli
```

Altın dosyaların ön koşulu, üretimin **belirlenimci** olması: aynı girdi her zaman bayt bayt aynı çıktıyı vermeli. Bu betiğin ilk sürümü her çalıştırmada farklı bir geçici dosya adı kullanıyordu ve üretilen kodun `#include` satırı bu adı içerdiği için bütün karşılaştırmalar başarısız oluyordu. Zaman damgası, rastgele sayılar, karma tablolarının dolaşma sırası ve mutlak dosya yolları belirlenimciliği bozan tipik kaynaklar; bir üretici bunlardan hiçbirini çıktısına sızdırmamalı.

Altın dosyaların güçlü ve zayıf yanı aynı: **her** değişikliği yakalıyorlar. Üreticide küçük bir değişiklik yapalım: hedef durumu, eylemlerden **önce** atayalım (Ders 18.5'teki eylem sırasını değiştirmeyen, yalnızca C'deki satırların sırasını değiştiren bir yeniden düzenleme):

```text
$ ./degisiklik.sh
== altin dosya testi
86d85
<                 m->v_p = p_m;
87a87
>                 m->v_p = p_m;
103d102
<             m->v_p = p_m;
104a104
>             m->v_p = p_m;
FARK: anahtar (switch)
66a67
>             m->durum = Anahtar_D_case;
69d69
<             m->durum = Anahtar_D_case;
5 altin dosya ayni, 5 farkli
== fark testi (uretilen kod referans yorumlayiciya karsi)
tum testler gecti
tum testler gecti
tum testler gecti
```

Altın dosyaların yarısı (bütün `switch` çıktıları) değişti; tablo çıktıları aynı kaldı (o kod yolu değişmedi). Fark testi (aşağıda) ise hiçbir davranış farkı bulmadı, çünkü hiçbir eylem `m->durum`'u okumuyor. Altın dosyalar "çıktı değişti mi?" sorusunu cevaplıyor, "davranış doğru mu?" sorusunu değil; bu değişiklik kasıtlıysa altın dosyalar incelenip yeniden kaydedilmeli (`./altin.sh kaydet`). Diff'in kendisi bir **gözden geçirme aracı**: üreticideki bir değişikliğin üretilen koda tam olarak ne yaptığını gösteriyor.

## 2. Fark testi: referans yorumlayıcıya karşı

Ders 18.5'te bir referans yorumlayıcı yazmamızın nedeni buydu. `prot test`, tanımdan bir **C test programı** üretiyor: referans yorumlayıcıyı rastgele olay dizileriyle çalıştırıp her adımdan sonraki durumu ve değişkenleri bir tabloya yazıyor; üretilen C kodu aynı olayları alıp her adımda aynı sonuca ulaşmalı:

```c
/* ---- makine senaryolari: referans yorumlayici beklenen sonucu hesaplar ---- */
static void makine_testi(const Dosya *d, FILE *o, const Makine *m, int senaryo, int uzunluk) {
    int np = 1;
    for (int i = 0; i < m->nolay; i++) if (m->olay[i].nparam > np) np = m->olay[i].nparam;
    int nv = m->ndeg ? m->ndeg : 1;
    fprintf(o, "typedef struct { int olay; int64_t p[%d]; int durum; int64_t v[%d]; } %s_Adim;\n", np, nv, m->ad);
    fprintf(o, "static const %s_Adim %s_senaryo[%d][%d] = {\n", m->ad, m->ad, senaryo, uzunluk);
    nilginc = 0;
    for (int i = 0; i < m->ndurum; i++)
        for (int j = 0; j < m->durum[i].ng; j++) sabitleri_topla(m->durum[i].g[j].kosul);
    int alindi[64][64] = {{0}}, toplam = 0, kapsanan = 0;  /* hangi gecisler en az bir kez secildi */
    FILE *eski = yaz_cikti;
    yaz_cikti = NULL;                                       /* yorumlayicinin yaz eylemlerini sustur */
    for (int s = 0; s < senaryo; s++) {
        Yapilandirma y;
        ilk_yapilandirma(m, &y);
        fprintf(o, "  {\n");
        for (int a = 0; a < uzunluk; a++) {
            /* aday olaylar dene ve puanla (kapsam yonlendirmeli): 3 yeni bir gecis, 2 yeni gecisi olan bir
               duruma gider, 1 bitis disi bir duruma gider, 0 yok sayilir ya da bitise gider */
            int ol = 0, secilen = -1, once = y.durum, en_iyi = -1;
            long long p[16] = {0};
            for (int deneme = 0; deneme < (test_akilli ? 30 : 1); deneme++) {
                int aday = (int)(rastgele() % m->nolay);
                long long ap[16] = {0};
                for (int k = 0; k < m->olay[aday].nparam; k++) ap[k] = parametre_sec(test_akilli);
                int g = 0, puan = 0;
                for (; g < m->durum[once].ng; g++) {
                    const Gecis *gc = &m->durum[once].g[g];
                    if (gc->olay == aday && (!gc->kosul || ifade_degeri(gc->kosul, y.v, ap))) break;
                }
                if (g < m->durum[once].ng) {
                    int h = m->durum[once].g[g].hedef, yeni_var = 0;
                    for (int j = 0; j < m->durum[h].ng; j++) yeni_var |= !alindi[h][j];
                    puan = !alindi[once][g] ? 3 : yeni_var ? 2 : !m->durum[h].son ? 1 : 0;
                } else g = -1;
                if (puan > en_iyi) { en_iyi = puan; ol = aday; secilen = g; memcpy(p, ap, sizeof p); }
                if (puan == 3) break;
            }
            if (secilen >= 0) alindi[once][secilen] = 1;
            olay_isle(m, &y, ol, p, NULL);
            fprintf(o, "    {%d, {", ol);
            for (int k = 0; k < np; k++) fprintf(o, "%s%lld", k ? ", " : "", p[k]);
            fprintf(o, "}, %d, {", y.durum);
            for (int k = 0; k < nv; k++) fprintf(o, "%s%lld", k ? ", " : "", k < m->ndeg ? y.v[k] : 0LL);
            fprintf(o, "}},\n");
        }
        fprintf(o, "  },\n");
    }
    yaz_cikti = eski;
    for (int i = 0; i < m->ndurum; i++)
        for (int j = 0; j < m->durum[i].ng; j++) { toplam++; kapsanan += alindi[i][j]; }
    fprintf(stderr, "%s: senaryolar %d/%d gecisi kapsiyor\n", m->ad, kapsanan, toplam);
    for (int i = 0; i < m->ndurum; i++)
        for (int j = 0; j < m->durum[i].ng; j++)
            if (!alindi[i][j]) fprintf(stderr, "  kapsanmayan: %s --%s--> %s\n", m->durum[i].ad, m->durum[i].g[j].olay_ad, m->durum[i].g[j].hedef_ad);
    fprintf(o, "};\n");
    fprintf(o, "static int test_%s(void) {\n    int hata = 0;\n", m->ad);
    fprintf(o, "    for (int s = 0; s < %d; s++) {\n        %s m;\n        %s_baslat(&m);\n", senaryo, m->ad, m->ad);
    fprintf(o, "        for (int a = 0; a < %d; a++) {\n", uzunluk);
    fprintf(o, "            const %s_Adim *x = &%s_senaryo[s][a];\n", m->ad, m->ad);
    fprintf(o, "            %s_adim(&m, (%s_Olay)x->olay, x->p);\n", m->ad, m->ad);
    fprintf(o, "            int fark = (int)m.durum != x->durum;\n");
    for (int k = 0; k < m->ndeg; k++) fprintf(o, "            fark |= m.v_%s != x->v[%d];\n", m->deg[k].ad, k);
    fprintf(o, "            if (fark) {\n");
    fprintf(o, "                if (!hata) printf(\"  senaryo %%d adim %%d: beklenen %%s, bulunan %%s\\n\", s, a, %s_durum_adlari[x->durum], %s_durum_adlari[m.durum]);\n", m->ad, m->ad);
    fprintf(o, "                hata++;\n                break;\n            }\n        }\n    }\n");
    fprintf(o, "    printf(\"%%-12s %d senaryo x %d olay, referans yorumlayiciyla: %%s\\n\", \"%s\", hata ? \"FARK\" : \"ayni\");\n", senaryo, uzunluk, m->ad);
    fprintf(o, "    return hata;\n}\n\n");
    (void)d;
}

void test_uret(const Dosya *d, FILE *o, const char *taban, int senaryo, int uzunluk) {
    fprintf(o, "/* %s_test.c: %s dosyasindan prot ile uretildi. */\n", taban, d->ad);
    fprintf(o, "#include <stdio.h>\n#include <string.h>\n#include \"%s.h\"\n\n", taban);
    fprintf(o, "static uint64_t tohum = 88172645463325252ULL;\n");
    fprintf(o, "static uint64_t rastgele(void) { tohum ^= tohum << 13; tohum ^= tohum >> 7; tohum ^= tohum << 17; return tohum; }\n\n");
    for (int i = 0; i < d->nmesaj; i++) mesaj_testi(d, o, &d->mesaj[i]);
    for (int i = 0; i < d->nmakine; i++) makine_testi(d, o, &d->makine[i], senaryo, uzunluk);
    fprintf(o, "int main(void) {\n    int hata = 0;\n    (void)rastgele;\n");
    for (int i = 0; i < d->nmesaj; i++) fprintf(o, "    hata += test_%s();\n", d->mesaj[i].ad);
    for (int i = 0; i < d->nmakine; i++) fprintf(o, "    hata += test_%s();\n", d->makine[i].ad);
    fprintf(o, "    printf(hata ? \"BASARISIZ\\n\" : \"tum testler gecti\\n\");\n    return hata != 0;\n}\n");
}
```

```text
$ prot test turnike.prot turnike && cc turnike_test.c turnike.c && ./a.out
Turnike: senaryolar 8/8 gecisi kapsiyor
Turnike      20 senaryo x 50 olay, referans yorumlayiciyla: ayni
tum testler gecti
```

Bu yaklaşımın gücü, **beklenen değerlerin elle yazılmaması**: anlamın kendisi (yorumlayıcı) bir kahin (test oracle) olarak kullanılıyor. Aynı fikir Csmith'in GCC ve LLVM'de yüzlerce hata bulmasının (Ders 17.18) ve Faz 16'da MiniC'yi Clang'a karşı sınamamızın arkasında.

## 3. Hangi girdiler? Kapsam

Rastgele girdilerin bilinen zayıflığı (Ders 18.12'deki e-posta ifadesinde eşleşen yalnızca 2 dizgi vardı): ilginç davranışlar nadir girdilerde saklanıyor. Oturum protokolünde `Giris [parola == 1234 && ...]` geçişi ancak parola tam 1234 olunca seçiliyor; −5 ile 24 arasındaki rastgele bir değer bunu hiç bulamaz. Test üreticisi iki şey yapıyor:

1. **Modelin sabitleri:** koşullarda geçen sayılar ve komşuları (1233, 1234, 1235; 1, 2, 3...) parametre değerleri olarak yarı olasılıkla seçiliyor. Sınır değeri analizi (boundary value analysis) dediğimiz test tasarımı tekniğinin otomatik hali:

```c
/* ---- ilginc degerler: modeldeki sabitler ve komsulari (sinir degerleri) ---- */
static long long ilginc[256]; static int nilginc;
static void sabitleri_topla(const Ifade *e) {
    if (!e) return;
    if (e->tur == I_SAYI && nilginc < 250) { ilginc[nilginc++] = e->n - 1; ilginc[nilginc++] = e->n; ilginc[nilginc++] = e->n + 1; }
    if (e->tur == I_IKILI || e->tur == I_TEKLI) { sabitleri_topla(e->a); sabitleri_topla(e->b); }
}
static long long parametre_sec(int akilli) {
    if (akilli && nilginc && rastgele() % 2) return ilginc[rastgele() % nilginc];
    return (long long)(rastgele() % 30) - 5;
}
int test_akilli = 1;                                       /* 0: yalniz rastgele degerler (karsilastirma icin) */
```

2. **Kapsam yönlendirme:** her adımda 30 aday olay deneniyor ve puanlanıyor: henüz seçilmemiş bir geçişi tetikleyen aday en yüksek puanı alıyor; sonra henüz denenmemiş geçişleri olan bir duruma götüren; bitiş durumuna (oturumun `Kapali`'sı gibi, oradan çıkış yok) gidenler en düşük puanı. Bu, AFL ve libFuzzer gibi kapsam yönlendirmeli bulanıklaştırıcıların (coverage-guided fuzzing) fikrinin model düzeyindeki hali.

Etkisi:

```text
$ prot test oturum.prot oturum -rastgele
Oturum: senaryolar 2/11 gecisi kapsiyor
$ prot test oturum.prot oturum
Oturum: senaryolar 11/11 gecisi kapsiyor
```

Aynı sayıda senaryo ve olayla, salt rastgele üretim 11 geçişten 2'sini kapsıyor (`Merhaba` ile `surum == 1` hiç tutmadığı için oturum hemen kapanıyor), yönlendirilmiş üretim hepsini.

## 4. Testleri test etmek: mutasyon

Bir test kümesi "her şey geçti" dediğinde ne kadar güvenebiliriz? **Mutasyon testi** cevabı ölçüyor: koda bilerek küçük hatalar (mutantlar) sok ve testlerin kaçını yakaladığına (mutantı "öldürdüğüne") bak. Üretilen `oturum.c`'ye sekiz mutasyon:

```text
$ ./mutasyon.sh
surum == 1 yerine surum != 1                  akilli: OLDURULDU  rastgele: OLDURULDU
parola == 1234 yerine 1235                    akilli: OLDURULDU  rastgele: yasiyor  
deneme < 3 yerine deneme <= 3                 akilli: yasiyor    rastgele: yasiyor  
deneme < 2 yerine deneme < 1                  akilli: OLDURULDU  rastgele: yasiyor  
deneme + 1 yerine deneme + 2                  akilli: OLDURULDU  rastgele: yasiyor  
sira_no == beklenen yerine !=                 akilli: OLDURULDU  rastgele: yasiyor  
alinan + uzunluk yerine alinan + 1            akilli: OLDURULDU  rastgele: yasiyor  
Tanisildi hedefi Acik                         akilli: OLDURULDU  rastgele: yasiyor  
8 mutant: kapsam yonlendirmeli testler 7 tanesini, rastgele testler 1 tanesini oldurdu
```

Kapsam yönlendirmeli testler sekiz mutantın yedisini, rastgele testler birini öldürdü. Yaşayan mutant öğretici: `deneme < 3` yerine `deneme <= 3`. Model incelenince neden görülüyor: `deneme` yalnızca `deneme < 2` iken artıyor, dolayısıyla en fazla 2 olabiliyor; 3'e ulaşılamadığı için iki koşul **her ulaşılabilir durumda aynı** sonucu veriyor. Bu bir **eşdeğer mutant**: programın anlamını değiştirmeyen bir değişiklik; hiçbir test onu öldüremez. Eşdeğer mutantları otomatik olarak ayırt etmek genel olarak karar verilemez (Rice teoremi, Ders 14.9); ama modelin içinde bir şey söylüyorlar: `deneme < 3` koşulu gereksiz.

Mutasyon testinin bir dersi daha var: testlerin gücü, onları üreten aracın **modeli** ne kadar iyi kullandığına bağlı. Rastgele testler aynı sayıda adım attı ama modelin yalnızca bir köşesini gördü.

## 5. Özellikler: gidiş-dönüş

Bazı üretilen kodların bir referans yorumlayıcısı yok ama sağlaması gereken **özellikleri** var. Bir kodlayıcı/çözücü çifti için en temel özellik: `coz(yaz(m)) == m` her `m` için; ayrıca her kısa önek reddedilmeli. Ders 18.13'teki test üreticisi bunu her mesaj için 1000 rastgele değerle sınıyor:

```c
/* ---- mesaj testleri: uretilen C'nin icinde rastgele degerlerle ---- */
static void mesaj_testi(const Dosya *d, FILE *o, const Mesaj *ms) {
    fprintf(o, "static int test_%s(void) {\n", ms->ad);
    fprintf(o, "    int hata = 0;\n");
    fprintf(o, "    for (int t = 0; t < 1000; t++) {\n");
    fprintf(o, "        %s a, b;\n        memset(&a, 0, sizeof a); memset(&b, 0xAA, sizeof b);\n", ms->ad);
    for (int i = 0; i < ms->nalan; i++) {
        const Alan *f = &ms->alan[i];
        if (f->dizi == 0) {
            if (f->sabit_var) fprintf(o, "        a.%s = (%s)%lld;\n", f->ad, ctip(f->tip), f->sabit);
            else {
                int uzunluk_mu = 0;                         /* baska bir alanin uzunlugu ise sinirin icinde tut */
                for (int j = 0; j < ms->nalan; j++)
                    if (ms->alan[j].dizi < 0 && ms->alan[j].uzunluk_no == i) { fprintf(o, "        a.%s = (%s)(rastgele() %% %d);\n", f->ad, ctip(f->tip), ms->alan[j].en_cok + 1); uzunluk_mu = 1; }
                if (!uzunluk_mu) fprintf(o, "        a.%s = (%s)rastgele();\n", f->ad, ctip(f->tip));
            }
        } else {
            char say[64];
            if (f->dizi > 0) snprintf(say, sizeof say, "%d", f->dizi); else snprintf(say, sizeof say, "a.%s", f->uzunluk_ad);
            fprintf(o, "        for (size_t k = 0; k < (size_t)%s; k++) a.%s[k] = (%s)rastgele();\n", say, f->ad, ctip(f->tip));
        }
    }
    fprintf(o, "        uint8_t tampon[%d];\n", 1 + 64 * 32 * 8);
    fprintf(o, "        int n = %s_yaz(&a, tampon, sizeof tampon);\n", ms->ad);
    fprintf(o, "        if (n <= 0 || %s_coz(tampon, (size_t)n, &b) != n) { hata++; continue; }\n", ms->ad);
    for (int i = 0; i < ms->nalan; i++) {
        const Alan *f = &ms->alan[i];
        if (f->dizi == 0) fprintf(o, "        if (a.%s != b.%s) hata++;\n", f->ad, f->ad);
        else {
            char say[64];
            if (f->dizi > 0) snprintf(say, sizeof say, "%d", f->dizi); else snprintf(say, sizeof say, "a.%s", f->uzunluk_ad);
            fprintf(o, "        if (memcmp(a.%s, b.%s, sizeof a.%s[0] * (size_t)%s)) hata++;\n", f->ad, f->ad, f->ad, say);
        }
    }
    fprintf(o, "        for (int k = 0; k < n; k++) if (%s_coz(tampon, (size_t)k, &b) >= 0) hata++;   /* kisa girdi */\n", ms->ad);
    int ofs = 1;                                            /* ilk sabit alani boz */
    for (int i = 0; i < ms->nalan; i++) {
        const Alan *f = &ms->alan[i];
        if (f->dizi) break;
        if (f->sabit_var) { fprintf(o, "        tampon[%d] ^= 0xFF;\n        if (%s_coz(tampon, (size_t)n, &b) != PROT_SABIT) hata++;\n", ofs + alan_boyutu(f->tip) - 1, ms->ad); break; }
        ofs += alan_boyutu(f->tip);
    }
    fprintf(o, "    }\n");
    fprintf(o, "    printf(\"%%-12s 1000 gidis-donus: %%s\\n\", \"%s\", hata ? \"HATA\" : \"tamam\");\n", ms->ad);
    fprintf(o, "    return hata;\n}\n\n");
    (void)d;
}
```

Bu, özellik tabanlı testin (QuickCheck, Hypothesis; Ders 17.11) üretilen kodu sınamak için kullanılması. Ders 18.12'deki `regexec` karşılaştırması da bir özellik testiydi ("üretilen eşleştirici ile POSIX eşleştiricisi aynı kararı verir").

## 6. Sanitizer'lar

Üretilen kodun **testleri geçmesi** tanımsız davranış içermediği anlamına gelmiyor. Ders 18.5'te DSL'in aritmetiğini tanımlı yaptık ve üretici bunu yardımcı fonksiyonlarla (`prot_topla`) uyguladı. `-ham` seçeneği bu yardımcıları kullanmayıp düz C aritmetiği üretiyor. Taşmaya giden uzun senaryolarla:

```text
$ prot c hesap.prot hesap_ham -ham && prot test hesap.prot hesap -senaryo=5 -uzunluk=2000
$ cc -O2 hesap_test.c hesap_ham.c && ./a.out
Hesap        5 senaryo x 2000 olay, referans yorumlayiciyla: ayni
tum testler gecti
$ cc -O1 -fsanitize=undefined hesap_test.c hesap_ham.c && ./a.out
hesap_ham.c:57:31: runtime error: signed integer overflow: 7205759403792793599 * 2 cannot be represented in type 'long long'
SUMMARY: UndefinedBehaviorSanitizer: undefined-behavior hesap_ham.c:57:31 
```

Testler geçti: bu derleyici, bu optimizasyon düzeyinde işaretli taşma ikiler tümleyeninde sardı ve referans yorumlayıcıyla aynı sonucu verdi. Ama UBSan aynı programda tanımsız davranış buldu; başka bir derleyici ya da daha agresif bir optimizasyon bu kodu kırabilir. Sanitizer'lar, testlerin göremediği bir hata sınıfını görünür yapıyor: **sonuç doğru ama program yanlış**.

Bellek güvenliği için bulanıklaştırma (fuzzing): üretilen çözücüye iki milyon rastgele bayt dizisi, AddressSanitizer ile:

```c
/* bulanik.c: uretilen cozucuye rastgele baytlar ver (bulaniklastirma, fuzzing); ASan ve UBSan ile derlenir (Ders 18.19) */
#include <stdio.h>
#include <stdlib.h>
#include "oturum.h"
int main(void) {
    unsigned long long t = 7;
    long kabul = 0, ret[5] = {0};
    for (long deneme = 0; deneme < 2000000; deneme++) {
        uint8_t tampon[96];
        size_t n = 0;
        t ^= t << 13; t ^= t >> 7; t ^= t << 17;
        n = t % sizeof tampon;
        for (size_t i = 0; i < n; i++) { t ^= t << 13; t ^= t >> 7; t ^= t << 17; tampon[i] = (uint8_t)t; }
        if (n) tampon[0] = (uint8_t)(1 + t % 4);        /* cogunlukla gecerli bir mesaj kodu */
        uint8_t *kopya = malloc(n ? n : 1);             /* tam n baytlik bir yigin blogu: tasma ASan'a gorunsun */
        for (size_t i = 0; i < n; i++) kopya[i] = tampon[i];
        Paket pk;
        int r = paket_coz(kopya, n, &pk);
        free(kopya);
        if (r >= 0) kabul++; else ret[-r]++;
    }
    printf("2000000 rastgele girdi: %ld kabul, kisa %ld, sabit %ld, uzun %ld, kod %ld\n", kabul, ret[1], ret[2], ret[3], ret[4]);
    return 0;
}
```

```text
$ cc -fsanitize=address,undefined bulanik.c oturum.c && ./a.out
2000000 rastgele girdi: 1032740 kabul, kisa 135514, sabit 474404, uzun 357342, kod 0
```

Hiçbir bellek hatası yok; her girdi ya kabul edildi ya da bir hata koduyla reddedildi. Üreticinin uzunluk denetimlerinden birini (Ders 18.13'teki `PROT_UZUN`) silen bir mutant:

```text
$ grep -v "PROT_UZUN;" oturum.c > oturum_m.c && cc -fsanitize=address ... && ./a.out
ERROR: AddressSanitizer: stack-buffer-overflow
WRITE of size 1
    Veri_coz oturum_m.c:61
```

ASan, `Veri_coz`'un `icerik` dizisinin sonunun ötesine yazdığını (yığındaki `Paket` yapısının dışına taşan bir yazma) hemen buldu. Bu hata testlerde (gidiş-dönüş yalnızca geçerli mesajlarla çalışıyor) hiç görünmezdi; ağdan gelen kötü niyetli bir paket ise tam bunu yapardı.

## 7. Özet

| Yöntem | Neyi yakalar | Neyi yakalamaz |
| --- | --- | --- |
| Altın dosyalar | üretilen koddaki her değişiklik | değişikliğin doğru olup olmadığını |
| Fark testi (referans yorumlayıcı) | anlamdan sapmalar | yorumlayıcıyla üreticinin **ortak** hatalarını |
| Kapsam yönlendirmeli üretim | nadir davranışlara ulaşır | ulaşılamayan kodu (eşdeğer mutantlar) |
| Mutasyon testi | testlerin zayıflığını ölçer | bir hatayı doğrudan bulmaz |
| Özellikler (gidiş-dönüş) | kodlayıcı/çözücü uyumsuzluğu | ikisinin birlikte yanlış olmasını |
| UBSan, ASan + bulanıklaştırma | tanımsız davranış, bellek hataları | mantık hatalarını |

Hiçbiri tek başına yeterli değil. Ders 17.18'deki ispat yaklaşımı (anlamı korunan dönüşümler) bu tablonun dışında duruyor: bir kez yapıldığında bütün girdiler için geçerli; ama bir üreticinin tamamı için yapmak büyük bir iş (CompCert).

---

## Alıştırmalar

**1** – Fark testinin "yorumlayıcıyla üreticinin ortak hatalarını" yakalayamaması ne demek? Bu fazın araçlarında böyle bir hata nerede olabilir?

**2** – `deneme < 3` eşdeğer mutantını öldürmek için modelde ne değişmeli? Bu değişiklik modeli daha mı iyi yapar?

**3** – `bulanik.c` girdilerin çoğunda ilk baytı geçerli bir mesaj koduna zorluyor. Neden? Bu satır olmasaydı bulanıklaştırma ne kadar etkili olurdu?

**4** – Altın dosyalarda yalnızca **kasıtlı** değişiklikleri onaylamanın pratik bir yolu ne? Üretilen kod çok büyükse gözden geçirme nasıl yapılır?

<details>
<summary>Cevaplar</summary>

**1** – İkisi aynı yanlış anlamı uyguluyorsa (ör. ikisi de koşulları yazılış sırasının tersiyle denese) fark testi geçer. Bu fazda ikisinin ortak parçası ayrıştırıcı ve denetleyici: bir ayrıştırma hatası (ör. öncelik kuralı) her ikisine aynı yanlış ağacı verir. Ortak hatalara karşı savunma, ortak parçaları ayrı yollarla sınamak (ayrıştırıcı için `ifade_dsl` ile geri yazıp yeniden ayrıştırmak) ya da anlamı bağımsız bir uygulamayla (başka bir dilde yazılmış ikinci bir yorumlayıcı) karşılaştırmak.

**2** – Koşulun gereksiz kısmını silmek (`Giris [parola == 1234] -> Acik`) ya da `deneme`'nin 3'e ulaşabileceği bir yol eklemek. İlki modeli sadeleştirir (her ulaşılabilir durumda aynı davranış); test aracının bir eşdeğer mutantı bir model **uyarısına** dönüştürebilmesi (ölü koşul) Ders 18.4'teki denetimlerin doğal bir uzantısı.

**3** – Rastgele bir ilk baytın geçerli bir mesaj kodu olma olasılığı 4/256: girdilerin %98'inden fazlası ilk baytta `PROT_KOD` ile reddedilir ve çözücülerin içine hiç girilmez. Bu satır, kapsam yönlendirmesinin el yapımı bir hali; libFuzzer bunu otomatik yapıyor: çözücünün daha derinine giren girdileri saklayıp onlardan türetiyor.

**4** – Altın dosyaları sürüm denetiminde tutmak ve üreticideki her değişikliği altın dosya farklarıyla birlikte göndermek; gözden geçiren kişi diff'i okuyup onaylar. Üretilen kod çok büyükse diff'in kendisi de büyük olur; o zaman temsilî küçük örneklerin altın dosyaları tutulur ve büyük örnekler yalnızca fark testi ve sanitizer'larla sınanır.

</details>

---

## Kaynaklar

- William M. McKeeman, "Differential Testing for Software", *Digital Technical Journal* 10(1), 1998.
- Xuejun Yang, Yang Chen, Eric Eide ve John Regehr, "Finding and Understanding Bugs in C Compilers", *PLDI* 2011 (Csmith).
- Yue Jia ve Mark Harman, "An Analysis and Survey of the Development of Mutation Testing", *IEEE TSE* 37(5), 2011.
- Koen Claessen ve John Hughes, "QuickCheck", *ICFP* 2000.
- Konstantin Serebryany ve diğerleri, "AddressSanitizer: A Fast Address Sanity Checker", *USENIX ATC* 2012.
- Michał Zalewski, "American Fuzzy Lop" teknik belgeleri, 2014.

**Sıradaki ders:** C++ ile iç DSL. İfade şablonlarıyla (Eigen yaklaşımı) geçici nesnesiz vektör aritmetiği ve `constexpr` ile derleme zamanında tablo ve kod üretimi.
