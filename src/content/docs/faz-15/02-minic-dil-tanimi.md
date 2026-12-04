---
title: "15.2 MiniC dil tanımı"
description: "Bu fazda derleyeceğimiz dilin tam tanımı: C'nin char, int, unsigned, long, işaretçi, dizi, struct, fonksiyon ve denetim yapılarından oluşan alt kümesi; EBNF grameri; tipler, dönüşümler, kapsamlar ve bellek modeli hakkındaki anlamsal kurallar; bilerek dışarıda bırakılanlar; yerleşik printf, scanf, malloc; ve derleyiciyi Clang'a karşı sınayan test düzeni: her test programı Clang ile ve MiniC'nin üç çalıştırma yoluyla çalıştırılıp çıktılar karşılaştırılıyor, 150 rastgele ifade programında 0 fark."
---

Bir derleyici yazmadan önce **neyi** derleyeceğimizi kesin olarak bilmemiz gerekiyor. C standardı 700 sayfa; Faz 15'te hepsini değil, öğretici ama gerçekçi bir alt kümesini derleyeceğiz. Bu dersin üç çıktısı var: dilin **grameri** (hangi programlar sözdizimsel olarak doğru), **anlamsal kuralları** (doğru bir program ne yapar), ve **test düzeni** (derleyicinin bu kurallara uyduğunu nasıl bileceğiz).

---

## 1. MiniC'de ne var

MiniC'nin tasarım ilkesi: **her MiniC programı aynı zamanda geçerli bir C programıdır ve aynı şeyi yapar.** Bu ilke, test düzenini mümkün kılıyor: Clang bizim referans uygulamamız.

| | MiniC'de var | MiniC'de yok |
|---|---|---|
| tipler | `void`, `char`, `int`, `unsigned`, `long`, işaretçiler, diziler (çok boyutlu da), `struct` | `float`/`double`, `short`, `unsigned char`, `unsigned long`, `union`, `enum`, `typedef`, `const`, işlev göstericileri |
| bildirimler | global ve yerel değişkenler, ilklendirici listeleri, fonksiyon prototipleri, `static` (etkisiz) | yerel `static`, `extern`, parantezli bildiriciler (`int (*p)[3]`), değişken uzunluklu diziler |
| deyimler | `if`/`else`, `while`, `do`/`while`, `for` (bildirimli de), `switch`/`case`/`default`, `break`, `continue`, `return` | `goto`, etiketler |
| ifadeler | C'nin bütün tamsayı ve işaretçi işleçleri, bileşik atamalar, `?:`, `,`, `sizeof`, cast, `.` ve `->`, struct atama, struct'ı değerle geçirme ve döndürme | işlev göstericisi çağrısı, bileşik sabitler (compound literals) |
| ön işlemci | `#include` (yok sayılır), parametresiz `#define` | parametreli makrolar, `#if`, `#ifdef` |
| kütüphane | `printf`, `scanf` (yalnızca `%d`), `putchar`, `getchar`, `malloc`, `free`, `exit` | geri kalan her şey |

Bu alt küme küçük görünse de Ders 2–9'daki programların büyük çoğunluğunu derlemeye yetiyor. Fazın sonunda Ders 2.13'teki sağlık hesaplayıcısının beş dosyası, tek satırına dokunulmadan derlenecek.

İşte dilin özelliklerinin çoğunu kullanan bir program:

```c
#include <stdio.h>
#include <stdlib.h>
#define N 5

struct Ogrenci { char ad[12]; int not_; };

int ortalama(struct Ogrenci *s, int n) {
    int t = 0;
    for (int i = 0; i < n; i++) t += s[i].not_;
    return t / n;
}

int main(void) {
    struct Ogrenci sinif[N] = { {"ayse", 85}, {"mehmet", 72}, {"zeynep", 94}, {"can", 61}, {"elif", 78} };
    int ort = ortalama(sinif, N);
    for (int i = 0; i < N; i++)
        printf("%-8s %3d %s\n", sinif[i].ad, sinif[i].not_, sinif[i].not_ >= ort ? "ustunde" : "altinda");
    unsigned sayac = 0;
    char *ilk = sinif[2].ad;
    while (*ilk) sayac += *ilk++ == 'e';
    printf("ortalama %d, zeynep'te %u tane e\n", ort, sayac);
    return 0;
}
```

```
$ ./minic ornekler/tanitim.c
ayse      85 ustunde
mehmet    72 altinda
zeynep    94 ustunde
can       61 altinda
elif      78 ustunde
ortalama 78, zeynep'te 2 tane e
$ clang -o tanitim ornekler/tanitim.c && ./tanitim
ayse      85 ustunde
mehmet    72 altinda
zeynep    94 ustunde
can       61 altinda
elif      78 ustunde
ortalama 78, zeynep'te 2 tane e
```

---

## 2. Gramer

MiniC'nin sözdizimi, EBNF'te (Ders 14.7) bir sayfa:

```text
(* minic.ebnf: MiniC'nin sozdizimi. { X }: sifir ya da daha cok X; [ X ]: istege bagli X. *)

program        = { dis_bildirim } ;
dis_bildirim   = [ "static" ] tip_belirteci
                 ( ";"                                        (* struct P { ... }; *)
                 | bildirici fonk_govdesi                     (* fonksiyon tanimi *)
                 | bildirici [ "=" ilklendirici ] { "," bildirici [ "=" ilklendirici ] } ";" ) ;
fonk_govdesi   = blok ;

tip_belirteci  = "void" | "char" | "int" | "long" [ "long" ] [ "int" ] | "unsigned" [ "int" ]
               | "struct" AD [ "{" { uye_bildirimi } "}" ] ;
uye_bildirimi  = tip_belirteci bildirici { "," bildirici } ";" ;
bildirici      = { "*" } AD ( { "[" [ sabit_ifade ] "]" } | "(" parametreler ")" ) ;
parametreler   = "void" | [ parametre { "," parametre } ] ;
parametre      = tip_belirteci { "*" } [ AD ] { "[" [ sabit_ifade ] "]" } ;
ilklendirici   = atama_ifadesi | "{" [ ilklendirici { "," ilklendirici } [ "," ] ] "}" ;

blok           = "{" { yerel_bildirim | deyim } "}" ;
yerel_bildirim = tip_belirteci [ bildirici [ "=" ilklendirici ] { "," bildirici [ "=" ilklendirici ] } ] ";" ;
deyim          = blok | ";" | ifade ";"
               | "if" "(" ifade ")" deyim [ "else" deyim ]
               | "while" "(" ifade ")" deyim
               | "do" deyim "while" "(" ifade ")" ";"
               | "for" "(" ( yerel_bildirim | [ ifade ] ";" ) [ ifade ] ";" [ ifade ] ")" deyim
               | "switch" "(" ifade ")" blok
               | "case" kosul_ifadesi ":" | "default" ":"
               | "return" [ ifade ] ";" | "break" ";" | "continue" ";" ;

(* Ifadeler, oncelik sirasiyla (en zayiftan en gucluye). Ayristirici bunu bir oncelik tablosuyla yapiyor (Ders 15.7). *)
ifade          = atama_ifadesi { "," atama_ifadesi } ;
atama_ifadesi  = kosul_ifadesi [ ( "=" | "+=" | "-=" | "*=" | "/=" | "%=" | "&=" | "|=" | "^=" | "<<=" | ">>=" ) atama_ifadesi ] ;
kosul_ifadesi  = veya_ifadesi [ "?" ifade ":" kosul_ifadesi ] ;
veya_ifadesi   = ve_ifadesi { "||" ve_ifadesi } ;
ve_ifadesi     = bit_veya { "&&" bit_veya } ;
bit_veya       = bit_xor { "|" bit_xor } ;
bit_xor        = bit_ve { "^" bit_ve } ;
bit_ve         = esitlik { "&" esitlik } ;
esitlik        = iliski { ( "==" | "!=" ) iliski } ;
iliski         = kaydirma { ( "<" | ">" | "<=" | ">=" ) kaydirma } ;
kaydirma       = toplama { ( "<<" | ">>" ) toplama } ;
toplama        = carpma { ( "+" | "-" ) carpma } ;
carpma         = tekli { ( "*" | "/" | "%" ) tekli } ;
tekli          = ( "-" | "+" | "!" | "~" | "*" | "&" | "++" | "--" ) tekli
               | "sizeof" "(" tip_adi ")" | "sizeof" tekli
               | "(" tip_adi ")" tekli
               | sonek ;
tip_adi        = tip_belirteci { "*" } ;
sonek          = birincil { "[" ifade "]" | "(" [ atama_ifadesi { "," atama_ifadesi } ] ")"
                          | "." AD | "->" AD | "++" | "--" } ;
birincil       = SAYI | DIZGI | AD | "(" ifade ")" ;

(* Sozcukler (Ders 15.3-15.4) *)
AD             = harf { harf | rakam } ;                 (* harf: a-z A-Z _ *)
SAYI           = ( ondalik | "0" ( "x" | "X" ) onaltilik { onaltilik } | "0" { sekizlik } ) [ sonek_uL ]
               | "'" ( karakter | kacis ) "'" ;
DIZGI          = '"' { karakter | kacis } '"' ;          (* yan yana dizgiler birlesir *)
```

Bu gramerle ilgili üç gözlem:

- **İfade kısmı uzun ama düzenli.** On üç öncelik düzeyinin her biri bir kural. Ders 14.8'de gördüğümüz "katmanlı gramer" yöntemi bu: belirsizlik yok, ama her düzey bir fonksiyon çağrısı demek. Ders 15.7'de bu katmanların hepsini tek bir döngüye ve bir öncelik tablosuna indireceğiz.
- **Gramer, dilin tamamını tanımlamıyor.** `x = 1;` gramere uyuyor, ama `x` bildirilmemişse program yanlış. Ders 14.12'de gördüğümüz gibi "bildir, sonra kullan" bağlamdan bağımsız bir kural değil; o semantik analizin işi.
- **Sallanan else** (Ders 14.8) gramerde belirsiz: `if (a) if (b) x; else y;`'deki `else` iki `if`'e de bağlanabilir. Gramerin yanına bir **kural** ekliyoruz: `else` en yakın `if`'e bağlanır. Ayrıştırıcı bunu kendiliğinden yapıyor (Ders 15.9).

---

## 3. Anlamsal kurallar

Gramerin söylemediği her şey:

**Tipler ve boyutlar.** `char` 1 bayt ve işaretli, `int` ve `unsigned` 4 bayt, `long` ve işaretçiler 8 bayt. Bu, macOS ve Linux'taki 64 bitlik C'nin (LP64) seçimi; Clang'la karşılaştırabilmemiz için aynısını seçiyoruz. `sizeof`'un sonucu `long` (C'de `unsigned long`; fark, Ders 15.15'teki alıştırmanın konusu).

**Tamsayı dönüşümleri** (Ders 3.5–3.7): aritmetikten önce `char`, `int`'e yükseltilir; iki işlenenden biri `long` ise ikisi de `long`'a, değilse biri `unsigned` ise ikisi de `unsigned`'a çevrilir. Daha dar bir tipe dönüşüm, yüksek bitleri atar. `-1 < 1u` bu yüzden 0'dır.

**Taşma.** C'de işaretli taşma tanımsız davranış (Ders 2.12, 3.8). MiniC'de işaretli aritmetik **sarar** (ikinin tümleyeni). Bu, C'nin izin verdiği davranışlardan biri; testlerimiz tanımsız davranışa dayanmadığı sürece Clang'la aynı sonucu veriyoruz.

**Kapsamlar.** Her `{ }` bloğu, her fonksiyonun parametreleri ve her `for`'un bildirim kısmı yeni bir kapsam açar. Bir ad, bildiriminden sonra ve kapsamının sonuna kadar görünür; iç kapsamdaki bir bildirim dıştakini **gölgeler** (Ders 15.13).

**Bellek modeli.** MiniC programları 64 MB'lık düz bir bayt dizisinde çalışıyor. İlk 4096 bayt boş bırakılıyor, böylece `NULL`'u izlemek bir hata veriyor. Sonra global değişkenler ve dizgi sabitleri, sonra yığın (her fonksiyon çağrısı için bir çerçeve), en üstte de `malloc`'un bellek alanı geliyor. İşaretçiler bu dizideki konumlar. Ders 4'teki işaretçi aritmetiği aynen çalışıyor, ve `(char *)&k.b - (char *)&k` gibi ifadeler Clang'la aynı sonucu veriyor (Ders 15.17).

**Tanımsız davranış.** Dizi sınırlarının dışına yazmak ya da başlatılmamış bir yerel değişkeni okumak, C'de olduğu gibi MiniC'de de tanımsız. Sanal makine yalnızca 64 MB'ın dışına çıkan ya da `NULL`'u izleyen erişimleri yakalıyor.

---

## 4. Test düzeni

Bir derleyicinin doğruluğunu sınamanın en güçlü yolu, onu güvendiğin başka bir derleyiciyle **karşılaştırmak** (differential testing). MiniC her C programı aynı zamanda geçerli C olduğu için bu bedava: her test programını Clang ile derleyip çalıştırıyoruz, çıktısını ve çıkış kodunu MiniC'nin üç çalıştırma yolunun (ağaç yorumlayıcısı, `switch` ile çalışan sanal makine, hesaplanmış `goto` ile çalışan sanal makine) çıktılarıyla karşılaştırıyoruz.

```bash
#!/bin/bash
# test.sh: her test programini clang ile ve MiniC'nin uc calisma bicimiyle calistirip ciktilari karsilastirir.
cd "$(dirname "$0")"
gecen=0; kalan=0
for t in testler/*.c; do
    girdi=/dev/null; [ -f "${t%.c}.girdi" ] && girdi="${t%.c}.girdi"
    clang -std=c11 -w -o gecici/yerel "$t" || { echo "$t: clang derleyemedi"; continue; }
    beklenen=$(gecici/yerel < "$girdi"; echo "cikis $?")
    hepsi=1
    for kip in -yorumla switch goto; do
        case $kip in
            -yorumla) sonuc=$(./minic -yorumla "$t" < "$girdi" 2>&1; echo "cikis $?") ;;
            switch) sonuc=$(MINIC_DAGITIM=switch ./minic "$t" < "$girdi" 2>&1; echo "cikis $?") ;;
            goto) sonuc=$(./minic "$t" < "$girdi" 2>&1; echo "cikis $?") ;;
        esac
        if [ "$sonuc" != "$beklenen" ]; then
            hepsi=0
            echo "FARK: $t ($kip)"
            diff <(echo "$beklenen") <(echo "$sonuc") | head -10
        fi
    done
    if [ $hepsi = 1 ]; then gecen=$((gecen+1)); else kalan=$((kalan+1)); fi
done
echo "$gecen test gecti, $kalan test kaldi"
```

Test programları, dilin her köşesine dokunacak şekilde seçildi:

| test | ne sınıyor |
|---|---|
| `aritmetik.c` | yükseltmeler, olağan aritmetik dönüşümler, bölme ve kalan işaretleri, kaydırmalar, bileşik atamalar |
| `isaretci.c` | işaretçi aritmetiği, `p - q`, `4[a]`, iki boyutlu diziler, `void *` |
| `struct.c` | iç içe struct'lar, struct atama, değerle geçirme ve döndürme, dolgu ve hizalama |
| `kontrol.c` | döngüler, `break`/`continue`, `switch`'te düşme (fallthrough), kısa devre, sallanan else |
| `ozyineleme.c` | `fib`, Ackermann, Hanoi, hızlı sıralama, vezir problemi |
| `bagli_liste.c` | `malloc`, bağlı liste ters çevirme ve sıralı ekleme |
| `dizgi.c` | kaçış dizileri, `printf` biçimleri, global ilklendiriciler |
| `vki.c` | Ders 2.13'ün sağlık hesaplayıcısı, `vki.girdi` dosyasından okuyarak |

Bir test örneği:

```c
#include <stdio.h>
int sayac;
int yan_etki(int v) { sayac++; return v; }
int gun_sayisi(int ay) {
    switch (ay) {
    case 2: return 28;
    case 4: case 6: case 9: case 11: return 30;
    default: return 31;
    }
}
int main(void) {
    int t = 0;
    for (int i = 0; i < 20; i++) {
        if (i % 3 == 0) continue;
        if (i > 15) break;
        t += i;
    }
    printf("%d\n", t);
    int n = 0, i = 10;
    do { n += i; i -= 3; } while (i > 0);
    printf("%d %d\n", n, i);
    while (1) { if (++n > 30) break; }
    printf("%d\n", n);
    for (int ay = 1; ay <= 12; ay++) printf("%d ", gun_sayisi(ay));
    printf("\n");
    int k = 0;
    for (int j = 0; j < 5; j++) {
        switch (j) {
        case 0: k += 1;
        case 1: k += 10; break;
        case 3: continue;
        default: k += 100;
        }
        k += 1000;
    }
    printf("%d\n", k);
    sayac = 0;
    int r = yan_etki(0) && yan_etki(1);
    int r2 = yan_etki(1) || yan_etki(0);
    int r3 = yan_etki(2) && yan_etki(3);
    printf("%d %d %d %d\n", r, r2, r3, sayac);
    int m = 5;
    printf("%d %d\n", m > 3 ? m * 2 : -m, m < 3 ? 1 : m == 5 ? 2 : 3);
    int a = 1, b = 2;
    if (a) if (b == 3) printf("ic\n"); else printf("sallanan else en yakin if'e\n");
    int carpim = 1;
    for (int p = 1, q = 10; p < q; p++, q--) carpim *= q - p;
    printf("%d\n", carpim);
    int y = 0;
    for (;;) { y++; if (y == 7) break; }
    printf("%d\n", y);
    return 3;
}
```

```
$ ./test.sh
8 test gecti, 0 test kaldi
```

El ile yazılmış testler, yazarın aklına gelen durumları sınıyor. Aklına gelmeyenler için **rastgele** programlar üretiyoruz: altı rastgele tipte değişken ve onlara atanan, iç içe geçmiş rastgele ifadeler. Tanımsız davranıştan kaçınmak için bölenler `| 1` ile sıfırdan, kaydırma miktarları `& 15` ile aralık dışından korunuyor. İşaretli taşma Clang'ın `-O0`'da ürettiği kodda da sarıyor.

```python
# fuzz.py: rastgele tamsayi ifadeleri ureten fark testi. Her programi clang (-O0) ve MiniC calistirir.
# Tanimsiz davranistan kacinmak icin: bolende |1, kaydirmada &31. Isaretli tasma clang -O0'da da sarar.
import random, subprocess, sys
TIPLER = ["char", "int", "unsigned", "long"]
def ifade(d, degiskenler):
    if d == 0 or random.random() < 0.25:
        if random.random() < 0.5: return random.choice(degiskenler)
        return random.choice(["0", "1", "-1", "7", "255", "-128", "65535", "100000", "2147483647", "4000000000u", "3000000000L", "'a'"])
    r = random.random()
    a, b = ifade(d - 1, degiskenler), ifade(d - 1, degiskenler)
    if r < 0.55:
        op = random.choice(["+", "-", "*", "&", "|", "^", "<", ">", "<=", ">=", "==", "!="])
        return f"({a} {op} {b})"
    if r < 0.65: return f"({a} {random.choice(['/', '%'])} (({b}) | 1))"
    if r < 0.72: return f"({a} {random.choice(['<<', '>>'])} (({b}) & 15))"
    if r < 0.85: return f"(({random.choice(TIPLER)})({a}))"
    if r < 0.92: return f"({random.choice(['-', '~', '!'])} {a})"
    return f"({a} ? {b} : {ifade(d - 1, degiskenler)})"
def program(tohum):
    random.seed(tohum)
    satirlar = ["#include <stdio.h>", "int main(void) {"]
    degiskenler = []
    for i in range(6):
        t = random.choice(TIPLER); ad = f"v{i}"
        satirlar.append(f"    {t} {ad} = {random.choice(['3', '-5', '200', '-70000', '4000000000u', '123456789012L', '0'])};")
        degiskenler.append(ad)
    for i in range(12):
        hedef = random.choice(degiskenler)
        op = random.choice(["=", "+=", "-=", "^=", "*="])
        satirlar.append(f"    {hedef} {op} {ifade(3, degiskenler)};")
        satirlar.append(f'    printf("%ld\\n", (long){hedef});')
    satirlar.append("    return 0;\n}")
    return "\n".join(satirlar)
n = int(sys.argv[1]) if len(sys.argv) > 1 else 200
fark = 0
for t in range(n):
    open("gecici/fz.c", "w").write(program(t))
    subprocess.run(["clang", "-std=c11", "-O0", "-w", "-o", "gecici/fz", "gecici/fz.c"], check=True)
    yerel = subprocess.run(["gecici/fz"], capture_output=True, text=True).stdout
    for kip in (["./minic", "-yorumla"], ["./minic"]):
        m = subprocess.run(kip + ["gecici/fz.c"], capture_output=True, text=True)
        if m.stdout != yerel:
            fark += 1
            print(f"tohum {t} {' '.join(kip)}: fark"); print(m.stderr[:500])
            break
print(f"{n} rastgele program, {fark} fark")
```

```
$ python3 fuzz.py 150
150 rastgele program, 0 fark
```

Her programda on iki ifade var, her ifadede ortalama bir düzine işleç ve dört tip arasında dönüşümler. Bu 150 program, Ders 15.15'teki dönüşüm kurallarının yazımındaki her hatayı büyük olasılıkla yakalardı. Bu fazdaki derleyici geliştirilirken bu iki test her değişiklikten sonra çalıştırıldı.

Bu yöntemin endüstrideki adı **Csmith** (Yang ve diğerleri, 2011): rastgele C programları üretip GCC ve Clang'ın çıktılarını karşılaştıran bu araç, iki derleyicide 325'ten fazla hata buldu. Yöntemin sınırı da belli: iki derleyici **aynı** hatayı yaparsa test onu görmez. Bu yüzden rastgele testin yanında elle yazılmış, beklenen çıktısı bilinen testler de gerekiyor.

---

## Alıştırmalar

**1** – EBNF'te `bildirici` kuralı `int *a[3]` ve `int (*a)[3]`'ten hangisini kabul ediyor? İkisinin C'de ne anlama geldiğini yaz. MiniC'nin parantezli bildiricileri neden dışarıda bıraktığını Ders 15.9'u okumadan tahmin et.

**2** – `testler/` klasörüne kendi testini ekle: `int` taşmasının sardığını sınayan bir program (`2147483647 + 1`). `./test.sh` geçiyor mu? Aynı programı `clang -O2` ile derleyip karşılaştır. Bu test neden kötü bir test?

**3** – `fuzz.py`'deki bölen korumasını (`| 1`) kaldır ve birkaç tohum için çalıştır. Ne oluyor? `INT_MIN / -1` neden ayrıca tehlikeli?

**4** – MiniC'ye `unsigned char` eklemek isteseydik, bölüm 3'teki kurallardan hangileri değişirdi? Derleyicinin hangi dosyalarına dokunmak gerekirdi?

<details>
<summary>Cevaplar</summary>

**1** – `int *a[3]`: `a`, `int *`'lardan oluşan 3 elemanlı bir dizi. `int (*a)[3]`: `a`, 3 elemanlı bir `int` dizisini gösteren bir işaretçi. Gramerimiz yalnızca ilkini kabul ediyor, çünkü `bildirici` bir `(` ile başlayamıyor. Parantezli bildiriciler C'nin bildirim sözdiziminin "içten dışa okunan" kısmı. Ayrıştırıcı açısından zor değiller, ama `(`'nin bir bildiricinin mi yoksa bir fonksiyon parametre listesinin mi başlangıcı olduğunu ayırmak, ve bunun için doğru tip grafını kurmak gerekiyor. MiniC'nin işlev göstericilerine sahip olmaması bunların çoğunu gereksiz kılıyor.

**2** – MiniC'de `2147483647 + 1` sabit katlamayla `-2147483648` oluyor, sanal makinede de `KES4` ile aynısı. Clang `-O0` ile de aynı sonucu veriyor, test geçiyor. Ama işaretli taşma tanımsız davranış, ve Clang bundan yararlanıyor: `int buyuk_mu(int x) { return x + 1 > x; }` fonksiyonunu `2147483647` ile çağıran bir program `-O0`'da 0, `-O2`'de 1 yazdırıyor, çünkü optimizer "taşma olmaz" varsayımıyla karşılaştırmayı `1`'e sadeleştiriyor. Böyle bir test, derleyicinin bir **seçimini** sınıyor, dilin bir **kuralını** değil. Clang'ın bir sonraki sürümü farklı seçerse test "kırılır", ama ortada bir hata yoktur.

**3** – Bölen 0 olduğunda Clang'ın programı (arm64'te) bölme komutundan 0 alıp devam eder, x86-64'te ise SIGFPE ile çöker; MiniC "sıfıra bölme" diyerek durur. Çıktılar farklılaşır, ama hata MiniC'de değil, testin tanımsız davranışa dayanmasında. `INT_MIN / -1`'in sonucu ($2^{31}$) `int`'e sığmıyor: x86-64'te `idiv` komutu bunda da SIGFPE veriyor. MiniC `long`'da bu durumu (`INT64_MIN / -1`) ayrıca yakalıyor, çünkü yorumlayıcının kendisi C'de yazılmış ve C'de bu bölme MiniC'yi çalıştıran **işlemciyi** çökertebilir.

**4** – Yükseltme kuralı (`unsigned char` da `int`'e yükselir, ama sıfır genişletilerek), boyut tablosu, dönüşüm kuralları ve sabit türleri. Dosyalar: `lexer.c` değişmez (yeni anahtar sözcük yok), `parser.c`'de `tip_belirteci` (`unsigned char` şu an hata veriyor), `tip.c`'de yeni bir `TP_UCHAR`, `sema.c`'de `derece` ve `yukselt`, `bellek.c`'de `donustur`, `bellek_oku` ve `bellek_yaz`, bytecode'da sıfır genişleten yeni bir `OKU1U` ve `KES1U`. Yeni bir **tip** eklemek derleyicinin neredeyse her katmanını etkiliyor. Yeni bir **deyim** (örneğin `goto`) eklemek ise yalnızca parser'ı, semantik analizi ve kod üreticisini.

</details>

---

## Kaynaklar

- ISO/IEC 9899:2024 (C23), özellikle 6.2.5 (tipler), 6.3 (dönüşümler), 6.5 (ifadeler) ve Ek A (gramerin tamamı).
- Brian W. Kernighan ve Dennis M. Ritchie, *The C Programming Language* (2. baskı), Ek A ("Reference Manual").
- Xuejun Yang, Yang Chen, Eric Eide ve John Regehr, "Finding and Understanding Bugs in C Compilers", PLDI 2011 (Csmith).
- William M. McKeeman, "Differential Testing for Software", *Digital Technical Journal*, 10(1), 1998.

**Sıradaki ders:** Lexer 1. Token tipleri, karakterleri token'lara ayıran elle yazılmış bir DFA, ve anahtar sözcükleri tanımak için bir kıyım tablosu.
