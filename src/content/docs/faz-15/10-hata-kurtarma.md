---
title: "15.10 Hata kurtarma"
description: "İlk hatada durmayan bir ayrıştırıcı: panik modu, senkronizasyon token'ları ve bir hatanın yan etkilerini susturan bayrak; eksik bir ';' ya da ')' için 'eklenmiş gibi davran' stratejisi; parantez derinliğini sayan senkronizasyonun bir zincirleme hatayı nasıl önlediği; tanımsız bir adı bildirip devam eden semantik analiz; beş hatalı bir dosyada MiniC ve Clang; ve ölçüm: dört test programından rastgele birer token silinerek üretilen 200 bozuk programda MiniC'nin 155'inde, Clang'ın 116'sında tam bir hata raporlaması."
---

Ders 15.6'daki ayrıştırıcılar ilk hatada duruyordu: `HATA: F bekleniyordu`. Bir öğrenci için bu kabul edilebilir, ama 50 000 satırlık bir projede her derleme denemesinde **tek** bir hata öğrenmek, programcının zamanını derleyicinin hızına bağlıyor. Derleyiciler bu yüzden bir hatadan sonra **toparlanıp** devam etmeye çalışıyor, ve bir kerede olabildiğince çok **gerçek** hata raporluyor.

Zorluk ikinci kelimede: **gerçek**. Kötü bir kurtarma, bir hatanın ardından onun yan etkisi olan bir sürü anlamsız hata üretiyor. Eski derleyicilerin "bir noktalı virgül eksik, 200 hata" çıktıları bunun ünlü örnekleri. İyi kurtarma, bir hatadan sonra ayrıştırıcıyı programın **geri kalanının doğru okunabileceği** bir yere getirmek.

---

## 1. Panik modu

En eski ve hâlâ en yaygın strateji (Dragon Book'un "panic mode"u):

1. Bir hata bulunduğunda raporla, ve **panik** durumuna geç.
2. Panik sürerken başka hata raporlama: ayrıştırıcı ne olduğunu anlamadığı bir yerde, ürettiği her hata büyük olasılıkla ilkinin yan etkisi.
3. Token'ları, bir **senkronizasyon noktasına** gelene kadar atla: bir deyimin sonu (`;`), bir bloğun sonu (`}`), ya da yeni bir deyimin başlangıcı (`if`, `while`, `return`, bir tip anahtar sözcüğü).
4. Paniği bitir ve ayrıştırmaya devam et.

MiniC'nin kodu:

```c
/* ---- hatalar ve panik modu (Ders 15.10) ---- */
static void sozdizim_hatasi(Konum k, const char *bicim, ...) {
    if (panik) return;                          /* ayni hatanin yan etkilerini raporlama */
    panik = true;
    char m[256];
    va_list ap; va_start(ap, bicim); vsnprintf(m, sizeof m, bicim, ap); va_end(ap);
    hata(k, "%s", m);
}

static bool bekle(TokTur t, const char *nerede) {
    if (kabul(t)) return true;
    /* ; ) ] eksikse clang gibi bir onceki tokenin sonunu goster */
    if (t == P_NOKTALI || t == P_SAGPAR || t == P_SAGKOSE) {
        if (!panik) {                           /* clang gibi: eksik token'i nereye koyacagini da goster */
            panik = true;
            hata_duzeltmeli(onceki_son(), TOKEN_ADLARI[t], "'%s' bekleniyordu (%s)", TOKEN_ADLARI[t], nerede);
        }
        return false;
    }
    sozdizim_hatasi(bak()->k, "'%s' bekleniyordu (%s)", TOKEN_ADLARI[t], nerede);
    return false;
}

/* kapanmayan bir parantez icin: acildigi yeri de goster */
static void kapat(TokTur t, Konum acilis, const char *nerede) {
    int once = hata_sayisi;
    bekle(t, nerede);
    if (hata_sayisi > once) not_(acilis, "eslesmesi gereken '%s' burada", TOKEN_ADLARI[t - 1]);
}

static bool deyim_baslar(TokTur t) {
    switch (t) {
    case K_IF: case K_WHILE: case K_DO: case K_FOR: case K_RETURN: case K_BREAK: case K_CONTINUE:
    case K_SWITCH: case K_CASE: case K_DEFAULT: case K_INT: case K_CHAR: case K_LONG:
    case K_UNSIGNED: case K_VOID: case K_STRUCT: case P_SOLSUSLU:
        return true;
    default: return false;
    }
}

/* Senkronizasyon: ';'yi yutarak ya da '}' veya yeni bir deyimin basinda durarak toparlan. */
static void senkronize(int baslangic) {
    if (!panik) return;
    int derinlik = 0;                           /* atlanan parantezlerin icindeyken durma */
    while (bak()->tur != T_SON) {
        TokTur t = bak()->tur;
        if (derinlik == 0) {
            if (kabul(P_NOKTALI)) break;
            if (t == P_SAGSUSLU) { if (i == baslangic) i++; break; }
            if (i > baslangic && deyim_baslar(t) && t != P_SOLSUSLU) break;
        }
        if (t == P_SOLPAR || t == P_SOLKOSE || t == P_SOLSUSLU) derinlik++;
        else if ((t == P_SAGPAR || t == P_SAGKOSE || t == P_SAGSUSLU) && derinlik > 0) derinlik--;
        i++;
    }
    panik = false;
}
```

`panik` bayrağı ikinci adımı yapıyor: `sozdizim_hatasi` panik sürerken sessiz kalıyor. Panik bayrağı açıkken ayrıştırıcı **çalışmaya devam ediyor**. Fonksiyonlar beklenen token'ı bulamasa bile normal biçimde dönüyor (bir ifade yerine `0` sayısı, bir ad yerine `"?"`), ve deyim ya da bildirim düzeyine kadar çıkılıyor. `blok` ve `ayristir`, her deyimden ve bildirimden sonra `senkronize` çağırıyor: panik yoksa hiçbir şey yapmıyor, varsa üçüncü adımı uyguluyor.

Panik ile senkronizasyon arasındaki bu ayrım önemli. Hata, ifadenin derinliklerinde, örneğin `ifade_bp`'nin üçüncü iç içe çağrısında bulunuyor. Oradan senkronize etmek (token atlamak), dıştaki çağrıların beklediği token'ları da yutabilirdi. Bunun yerine hata bulunduğu yerden yalnızca **işaretleniyor**, ve senkronizasyon, ayrıştırıcının durumunun basit olduğu deyim sınırında yapılıyor.

### Eksik token: eklenmiş gibi davran

`bekle(P_NOKTALI, ...)` bir `;` bulamadığında token **tüketmiyor**. Bu, programcının en sık yaptığı hata için doğru tahmin: `;` unutulmuştur, bir sonraki token bir sonraki deyimin başıdır. Ayrıştırıcı `;`'yi oraya eklemiş gibi davranıyor, ve Ders 15.5'teki düzeltme önerisi de tam bunu söylüyor. `)` ve `]` için de aynı. Dragon Book buna **ifade düzeyinde kurtarma** (phrase-level recovery) diyor: hatanın yerinde küçük bir düzeltme (bir token eklemek ya da silmek) yapıp devam etmek.

### Senkronizasyonda parantezler

Senkronizasyon noktası seçmek göründüğünden ince. İlk sürümde `senkronize` parantezleri saymıyordu ve şu dosyada sorun çıkardı:

```c
int *a[3];
int (*b)[3];
int (*f)(int);
char *(*g[2])(void);
```

`int (*f)(int);` satırındaki hatadan sonra senkronizasyon, `(int)`'in içindeki `int`'i "yeni bir bildirimin başlangıcı" sanıp orada duruyordu. Ayrıştırıcı `int);`'i bir bildirim olarak okumaya çalışıyor ve `bir ad bekleniyordu, ')' geldi` diye ikinci, anlamsız bir hata veriyordu. Düzeltme, atlanan token'lar arasında açılan parantezleri saymak: bir parantezin **içindeyken** hiçbir şey senkronizasyon noktası değil. Şimdi her satır için tek bir hata:

```
$ ./minic ornekler/bildiriciler.c
ornekler/bildiriciler.c:2:5: hata: MiniC'de parantezli bildirici (orn. 'int (*p)[3]') yok
    2 | int (*b)[3];
      |     ^
ornekler/bildiriciler.c:3:5: hata: MiniC'de parantezli bildirici (orn. 'int (*p)[3]') yok
    3 | int (*f)(int);
      |     ^
ornekler/bildiriciler.c:4:7: hata: MiniC'de parantezli bildirici (orn. 'int (*p)[3]') yok
    4 | char *(*g[2])(void);
      |       ^
```

---

## 2. Beş hatalı bir dosya

```c
int kare(int x) {
    return x * x
}

int main(void) {
    int a = 3 +;
    int b[4];
    if (a > 2 {
        b[0] = kare(a);
    }
    while (a) a--
    return b[0] @ 2;
}
```

Beş ayrı hata var: 2. satırda eksik `;`, 6. satırda eksik işlenen, 8. satırda eksik `)`, 11. satırda eksik `;`, 12. satırda `@`.

```
$ ./minic ornekler/hatali.c
ornekler/hatali.c:12:17: hata: beklenmeyen karakter '@'
   12 |     return b[0] @ 2;
      |                 ^
ornekler/hatali.c:2:17: hata: ';' bekleniyordu (return'den sonra)
    2 |     return x * x
      |                 ^
      |                 ;
ornekler/hatali.c:6:16: hata: bir ifade bekleniyordu, ';' geldi
    6 |     int a = 3 +;
      |                ^
ornekler/hatali.c:8:14: hata: ')' bekleniyordu (kosuldan sonra)
    8 |     if (a > 2 {
      |              ^
      |              )
ornekler/hatali.c:11:18: hata: ';' bekleniyordu (ifadeden sonra)
   11 |     while (a) a--
      |                  ^
      |                  ;
ornekler/hatali.c:12:16: hata: ';' bekleniyordu (return'den sonra)
   12 |     return b[0] @ 2;
      |                ^
      |                ;
```

Beşinin beşi de bulunuyor. Bir de **yan etki** var: son satırdaki `';' bekleniyordu`. `@`'yi lexer bir hata olarak raporlayıp attı, ve ayrıştırıcı `return b[0] 2;` gördü. İki aşama birbirinden habersiz olduğu için lexer'ın düzeltmesi (karakteri atmak) ayrıştırıcı için yeni bir hata yarattı. Hataların sırası da bu ayrılıktan geliyor: MiniC'nin lexer'ı bütün dosyayı ayrıştırıcıdan **önce** okuduğu için `@` hatası ilk sırada. (Clang'ın lexer'ı ayrıştırıcının istediği an bir token üretiyor, bu yüzden hataları kaynak sırasıyla çıkıyor.)

```
$ clang -fsyntax-only ornekler/hatali.c
ornekler/hatali.c:2:17: error: expected ';' after return statement
ornekler/hatali.c:6:16: error: expected expression
ornekler/hatali.c:8:15: error: expected ')'
ornekler/hatali.c:8:8: note: to match this '('
3 errors generated.
```

Clang'ın çıktısında yalnızca üç hata var. 8. satırdaki eksik `)`'den sonra Clang'ın kurtarması `if`'in geri kalanını ve onu izleyen deyimleri atlıyor, ve 11. ile 12. satırlardaki hataları hiç görmüyor. Kurtarma bir **tahmin**, ve her tahmin bazı programlarda yanlış: MiniC bu dosyada daha iyi tahmin etti, Clang başka dosyalarda daha iyi tahmin edecek.

---

## 3. Semantik analizde kurtarma

Semantik analiz de ilk hatada durmuyor, ama onun sorunu farklı: bir hatanın yan etkileri **tipler** üzerinden yayılıyor. `y` bildirilmemişse, `y = f(1)` satırında `y`'nin tipi ne? Bilinmiyorsa, atamanın kendisi de hatalı görünüyor, ve `y`'nin her kullanımı yeni bir hata üretiyor.

MiniC'nin çözümü Clang'ınkine benziyor: bildirilmemiş bir adı ilk gördüğünde hatayı raporla, sonra adı **o kapsamda bir `int` olarak bildir**. Sonraki kullanımlar onu buluyor ve sessiz kalıyor.

```c
struct P { int x; };
int f(int a, int b) { return a + b; }
int main(void) {
    int x = 1;
    int x = 2;
    struct P p;
    int *q = 5;
    char *s = &x;
    p.y = 3;
    y = f(1);
    3 = x;
    p = 4;
    return p;
}
```

```
$ ./minic ornekler/anlam.c 2>&1 | grep hata:
ornekler/anlam.c:5:9: hata: 'x' ayni kapsamda yeniden bildiriliyor
ornekler/anlam.c:7:14: hata: ilklendirme: tamsayidan isaretciye ('int' -> 'int *') ortuk donusum yok; bir cast kullan
ornekler/anlam.c:8:15: hata: ilklendirme: 'int *' tipinden 'char *' tipine uyumsuz isaretci donusumu
ornekler/anlam.c:9:5: hata: 'struct P' icinde 'y' adli uye yok
ornekler/anlam.c:10:5: hata: 'y' bildirilmeden kullanildi
ornekler/anlam.c:10:9: hata: 'f' 2 arguman bekliyor, 1 verildi
ornekler/anlam.c:11:7: hata: atamanin sol tarafi degistirilebilir bir lvalue degil
ornekler/anlam.c:12:9: hata: atama: 'int' tipi 'struct P' tipine donusturulemez
ornekler/anlam.c:13:12: hata: return: 'struct P' tipi 'int' tipine donusturulemez
```

Sekiz satırda dokuz hata, ve her biri gerçek. 10. satırdaki `y = f(1)` iki ayrı hata veriyor (bildirilmemiş `y` ve eksik argüman). İlk sürümde bildirilmemiş `y`'nin yerine bir `0` sayısı konuyordu, ve aynı satır bir de hayali `atamanin sol tarafi degistirilebilir bir lvalue degil` hatası veriyordu. 11. satırdaki aynı hata ise gerçek: `3 = x`.

Daha genel yöntem bir **hata tipi**: bir ifadenin tipi belirlenemediğinde ona özel bir `<hata>` tipi verilir, ve bu tipi içeren her denetim sessizce geçer. Clang, Rust ve TypeScript derleyicileri bunu yapıyor, MiniC de (`tip_hata`, Ders 15.15): `q + q` gibi geçersiz bir toplamanın tipi `tip_hata` oluyor, ve onu `q`'ya atamak ikinci bir hata üretmiyor. Sözdizimi hatası olan bir dosya ise MiniC'de semantik analize hiç girmiyor (Ders 15.5); bu da hatalı bir ağacın anlamsız tip hataları üretmesini önlemenin en basit, ama en kaba yolu.

---

## 4. Ölçmek

Kurtarmanın kalitesini bir dosyaya bakarak değil, **çok sayıda** hatalı program üzerinde ölçmek gerekiyor. Gerçekçi hatalar üretmenin basit bir yolu: doğru bir programdan **rastgele bir token silmek**. Silinen bir `;`, `)`, bir ad ya da bir işleç, programcıların en sık yaptığı hatalara benziyor. İdeal bir derleyici her bozulmada tam **bir** hata raporlamalı.

```python
# kurtarma.py: dogru programlardan rastgele bir token silip MiniC'nin ve Clang'in kac hata raporladigini sayar.
# Ideal kurtarma: her bozulmada tam 1 hata.
import random, re, subprocess, collections
random.seed(15)
dosyalar = ["testler/kontrol.c", "testler/ozyineleme.c", "testler/struct.c", "testler/bagli_liste.c"]
def tokenler(kaynak):                       # MiniC'nin lexer'ini kullanarak token konumlarini al
    open("gecici/k.c", "w").write(kaynak)
    cikti = subprocess.run(["./minic", "-tokenler", "gecici/k.c"], capture_output=True, text=True).stdout
    satirlar = kaynak.split("\n"); sonuc = []
    for s in cikti.splitlines():
        m = re.match(r"\s*(\d+):(\d+)\s+(\S+)", s)
        if not m or m.group(3) == "<son>": continue
        st, su = int(m.group(1)), int(m.group(2))
        ofset = sum(len(x) + 1 for x in satirlar[:st - 1]) + su - 1
        sonuc.append(ofset)
    return sonuc
def hata_say(komut):
    r = subprocess.run(komut, capture_output=True, text=True, timeout=10)   # derle ama calistirma
    return len(re.findall(r": (hata|error):", r.stderr))
minic_say = collections.Counter(); clang_say = collections.Counter(); n = 0
for d in dosyalar:
    kaynak = open(d).read()
    konumlar = tokenler(kaynak)
    for _ in range(50):
        o = random.choice(konumlar)
        # bu konumdaki tokenin uzunlugunu bul: bir sonraki konuma ya da bosluga kadar
        son = o + 1
        while son < len(kaynak) and (kaynak[son].isalnum() or kaynak[son] == "_") and (kaynak[o].isalnum() or kaynak[o] == "_"): son += 1
        bozuk = kaynak[:o] + " " + kaynak[son:]
        open("gecici/k.c", "w").write(bozuk)
        m = hata_say(["./minic", "-tipli", "gecici/k.c"]); c = hata_say(["clang", "-fsyntax-only", "-w", "gecici/k.c"])
        minic_say[min(m, 5)] += 1; clang_say[min(c, 5)] += 1; n += 1
print(f"{n} bozulma (her biri tek bir token silinerek)")
print(f"{'hata sayisi':>12} {'MiniC':>6} {'Clang':>6}")
for k in range(6):
    print(f"{(str(k) if k < 5 else '5+'):>12} {minic_say[k]:>6} {clang_say[k]:>6}")
```

```
$ python3 kurtarma.py
200 bozulma (her biri tek bir token silinerek)
 hata sayisi  MiniC  Clang
           0     14     17
           1    155    116
           2     12     25
           3      6     12
           4      3      7
          5+     10     23
```

Bu deneyin okunması dikkat istiyor:

- **0 hata** satırı, silmenin geçerli bir program bıraktığı durumlar: `-x`'ten `-`'yi, `a, b`'den `b`'yi ya da bir `else`'i silmek. Bunlar hata değil, ve iki derleyici de çoğunda uyuşuyor.
- **1 hata**: MiniC 200'ün 155'inde, Clang 116'sında tam bir hata raporluyor.
- Clang'ın fazladan hatalarının bir kısmı haksız değil: Clang sözdizimi hatasından sonra semantik analize de geçiyor, ve bir token'ın silinmesi gerçekten iki ayrı soruna yol açabiliyor (örneğin bir bildirimin adı silinince sonraki kullanımlar da tanımsız). MiniC sözdizimi hatası gördüğünde semantik analizi atladığı için bu hataları hiç raporlamıyor. Yani karşılaştırma MiniC'nin lehine biraz eğik.

Asıl ders şu: kurtarma kalitesi **ölçülebilir**, ve bir ayrıştırıcıdaki her senkronizasyon kararı (parantez saymak, `else`'te durmak, `}`'yi tüketmek ya da bırakmak) bu sayıları değiştiriyor. Clang'ın ve GCC'nin ayrıştırıcılarındaki kurtarma kodu yıllar içinde böyle deneylerle ve kullanıcı şikâyetleriyle büyüdü.

---

## Alıştırmalar

**1** – `senkronize`'den parantez sayma kısmını çıkar (`derinlik`'i hep 0 tut) ve `kurtarma.py`'yi yeniden çalıştır. "1 hata" sütunu nasıl değişiyor?

**2** – Lexer'ı, tanınmayan bir karakter için bir hata token'ı (`T_HATA`) üretecek şekilde değiştir; ayrıştırıcı bu token'ı gördüğünde sessizce atlasın. `hatali.c`'deki yan etki kayboluyor mu? Hataların sırası nasıl değişiyor?

**3** – Bison'un hata kurtarması gramere eklenen **hata üretimleriyle** çalışıyor: `deyim: error ';'` kuralı "bir hata olursa `;`'ye kadar atla ve bunu bir deyim say" demek. MiniC'nin `senkronize`'i bu kuralın hangi biçimine denk geliyor? Hata üretimlerinin elle yazılmış koddan avantajı ve dezavantajı ne?

**4** – Bazı modern ayrıştırıcılar (rust-analyzer, Roslyn, tree-sitter) hatalı kodda bile **tam** bir ağaç üretiyor: eksik token'lar ağaçta "eksik" olarak işaretli düğümler oluyor. Bir derleyici için değil ama bir **editör** için bu neden şart? (İpucu: kod tamamlama, programcı yazarken çalışıyor.)

<details>
<summary>Cevaplar</summary>

**1** – Aynı tohumla (`random.seed(15)`) ölçünce tam bir hata raporlanan bozulmaların sayısı 155'ten 148'e düşüyor. Parantezlerin içinde senkronize olmak ikinci hataları geri getiriyor: `int (*f)(int);` gibi satırlar yeniden iki hata veriyor, ve `kare(a, b` gibi kapanmamış bir çağrıdan sonra argüman listesinin içindeki bir tip adı ayrıştırıcıyı yanlış yere götürüyor.

**2** – `@`'nin yerinde bir `T_HATA` token'ı olunca ayrıştırıcı `b[0]`'dan sonra onu görüyor; sessizce atlarsa `2`'yi görüyor ve yine `;` bekliyor. Yan etkiyi yok etmek için ayrıştırıcının `T_HATA`'yı görünce paniğe girip (ama raporlamadan) senkronize olması gerekiyor: o zaman `;`'ye kadar atlanıyor ve ikinci hata kayboluyor. Sıra değişmiyor, çünkü lexer hâlâ bütün dosyayı önce okuyor; sırayı düzeltmek için lexer'ın hatayı raporlamayıp yalnızca token'a koyması, raporlamayı ayrıştırıcının yapması gerekiyor.

**3** – `senkronize`, yaklaşık olarak `deyim: error ';'` ve `blok: '{' error '}'` kurallarının birleşimi: hatadan sonra `;`'ye ya da `}`'ye kadar atla. Hata üretimlerinin avantajı bildirimsel olmaları: kurtarma noktaları gramerde, okunabilir. Dezavantajı, LR ayrıştırıcının hata durumunda yığından ne kadar geri gideceğinin (hangi durumun `error` token'ını kabul ettiğinin) öngörülmesinin zor olması, ve iyi mesaj üretmenin (Ders 15.5) neredeyse imkânsızlığı. GCC'nin 2004'te Bison'dan elle yazılmış bir ayrıştırıcıya geçmesinin nedenlerinden biri buydu (Ders 15.12).

**4** – Bir editör, programcı yazarken her tuş vuruşunda ayrıştırıyor, ve kodun büyük kısmı **çoğu zaman** hatalı: `obj.` yazılmış ama ardından henüz bir şey gelmemiş. Kod tamamlama, "`obj`'nin tipi ne, hangi üyeleri var?" sorusunu cevaplamak için `obj.`'ye kadar olan kısmın tam bir ağacına ve semantik analizine ihtiyaç duyuyor. Bir hatada ağaç üretmeyi bırakan bir ayrıştırıcı, editörün en çok ihtiyaç duyduğu anda işe yaramıyor. Bu ayrıştırıcılar bu yüzden ağaçta eksik ve fazla token'ları temsil ediyor ve hiçbir girdide çökmeyecek şekilde tasarlanıyor.

</details>

---

## Kaynaklar

- Aho, Lam, Sethi ve Ullman, *Compilers* (2. baskı), Bölüm 4.1.4 ("Error-Recovery Strategies"), 4.4.5 ve 4.8.3.
- Robert Nystrom, *Crafting Interpreters*, Bölüm 6.3 ("Syntax Errors": panik modu ve senkronizasyon).
- Chris Lattner, "Amazing feats of Clang Error Recovery", LLVM Blog, 2010.
- Lukas Diekmann ve Laurence Tratt, "Don't Panic! Better, Fewer, Syntax Errors for LR Parsers", ECOOP 2020.
- Max Brunsfeld, tree-sitter belgeleri, "Error recovery" bölümü.

**Sıradaki ders:** LR ayrıştırma kuramı. LR(0) öğeleri, SLR ve LALR(1) tabloları, kaydırma/indirgeme çakışmaları, ve küçük bir tabloyu adım adım kurmak.
