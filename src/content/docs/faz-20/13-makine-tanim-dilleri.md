---
title: "20.13 Makine tanım dilleri"
description: "Bir komut kümesini bir kez, bildirimsel olarak tanımlamak: RV32I'nin 49 satırlık tanımı (yedi biçim, dağıtılmış anlık değer parçaları, 38 komut ve her birinin C'de anlamı); 155 satırlık isa üreteci ve ürettiği kodlayıcı, çözücü ve emülatör; komut kümesinden bağımsız 136 satırlık sürücü (iki geçişli assembler, disassembler, sistem çağrıları); Fibonacci programının üretilen emülatörde çalışması; 1520 rastgele komutun ve Fibonacci programının LLVM'in assembler'ıyla bayt bayt aynı kodlanması; assembler → disassembler → assembler turunun kayıpsız olması; hizalama dolgusundaki tek farkın tanıma bir satır eklenerek giderilmesi; Faz 7'deki elle yazılmış emülatörle karşılaştırma ve LLVM TableGen, Sail ve CGEN."
---

Faz 7'nin sonunda yaklaşık 200 satırlık bir RV32I emülatörü yazdık. Komutların kodlamasını, yani hangi bitin nereye gittiğini, emülatörün **çözücüsüne** gömdük: B biçimindeki anlık değerin `imm[12|10:5]` ve `imm[4:1|11]` diye dağıtılmış parçalarını toplayan satırlar elle yazıldı. Bir assembler yazsaydık aynı bilgiyi **ters yönde** (parçaları dağıtarak) bir kez daha yazacaktık; bir disassembler için bir kez daha. Üç araç, aynı tablonun üç kopyası; birinde bir bit yanlışsa diğerleri onu fark etmez. Bu ders tabloyu bir kez yazıp üç aracı ondan üretiyor. Bu, Ders 20.1'in "tanım tek yerde" gerekçesinin en somut hali.

---

## 1. Tanım

```text
# rv32i.isa: RV32I'nin bildirimsel tanimi (Ders 20.13). Assembler, disassembler ve emulator bundan uretilir.
# bicim: alanlar 31. bitten 0. bite; imm[a:b] dagitilmis anlik degerin bir parcasi.
bicim R    f7:7 rs2:5 rs1:5 f3:3 rd:5 op:7
bicim I    imm[11:0] rs1:5 f3:3 rd:5 op:7
bicim IS   f7:7 imm[4:0] rs1:5 f3:3 rd:5 op:7   isaretsiz
bicim S    imm[11:5] rs2:5 rs1:5 f3:3 imm[4:0] op:7
bicim B    imm[12] imm[10:5] rs2:5 rs1:5 f3:3 imm[4:1] imm[11] op:7   goreli
bicim U    imm[31:12] rd:5 op:7   olcek=12
bicim J    imm[20] imm[10:1] imm[11] imm[19:12] rd:5 op:7   goreli
dolgu 0x00000013      # hizalama boslugu: addi zero, zero, 0 (nop)
# komut ad bicim sabit-alanlar "sozdizimi" { anlam (C) }
komut lui   U  op=0x37               "rd, imm"        { X(rd) = imm; }
komut auipc U  op=0x17               "rd, imm"        { X(rd) = pc + imm; }
komut jal   J  op=0x6f               "rd, imm"        { X(rd) = pc + 4; sonraki = pc + imm; }
komut jalr  I  op=0x67 f3=0          "rd, imm(rs1)"   { uint32_t t = pc + 4; sonraki = (x[rs1] + imm) & ~1u; X(rd) = t; }
komut beq   B  op=0x63 f3=0          "rs1, rs2, imm"  { if (x[rs1] == x[rs2]) sonraki = pc + imm; }
komut bne   B  op=0x63 f3=1          "rs1, rs2, imm"  { if (x[rs1] != x[rs2]) sonraki = pc + imm; }
komut blt   B  op=0x63 f3=4          "rs1, rs2, imm"  { if ((int32_t)x[rs1] < (int32_t)x[rs2]) sonraki = pc + imm; }
komut bge   B  op=0x63 f3=5          "rs1, rs2, imm"  { if ((int32_t)x[rs1] >= (int32_t)x[rs2]) sonraki = pc + imm; }
komut bltu  B  op=0x63 f3=6          "rs1, rs2, imm"  { if (x[rs1] < x[rs2]) sonraki = pc + imm; }
komut bgeu  B  op=0x63 f3=7          "rs1, rs2, imm"  { if (x[rs1] >= x[rs2]) sonraki = pc + imm; }
komut lb    I  op=0x03 f3=0          "rd, imm(rs1)"   { X(rd) = (int8_t)oku8(x[rs1] + imm); }
komut lh    I  op=0x03 f3=1          "rd, imm(rs1)"   { X(rd) = (int16_t)oku16(x[rs1] + imm); }
komut lw    I  op=0x03 f3=2          "rd, imm(rs1)"   { X(rd) = oku32(x[rs1] + imm); }
komut lbu   I  op=0x03 f3=4          "rd, imm(rs1)"   { X(rd) = oku8(x[rs1] + imm); }
komut lhu   I  op=0x03 f3=5          "rd, imm(rs1)"   { X(rd) = oku16(x[rs1] + imm); }
komut sb    S  op=0x23 f3=0          "rs2, imm(rs1)"  { yaz8(x[rs1] + imm, x[rs2]); }
komut sh    S  op=0x23 f3=1          "rs2, imm(rs1)"  { yaz16(x[rs1] + imm, x[rs2]); }
komut sw    S  op=0x23 f3=2          "rs2, imm(rs1)"  { yaz32(x[rs1] + imm, x[rs2]); }
komut addi  I  op=0x13 f3=0          "rd, rs1, imm"   { X(rd) = x[rs1] + imm; }
komut slti  I  op=0x13 f3=2          "rd, rs1, imm"   { X(rd) = (int32_t)x[rs1] < (int32_t)imm; }
komut sltiu I  op=0x13 f3=3          "rd, rs1, imm"   { X(rd) = x[rs1] < (uint32_t)imm; }
komut xori  I  op=0x13 f3=4          "rd, rs1, imm"   { X(rd) = x[rs1] ^ imm; }
komut ori   I  op=0x13 f3=6          "rd, rs1, imm"   { X(rd) = x[rs1] | imm; }
komut andi  I  op=0x13 f3=7          "rd, rs1, imm"   { X(rd) = x[rs1] & imm; }
komut slli  IS op=0x13 f3=1 f7=0x00  "rd, rs1, imm"   { X(rd) = x[rs1] << imm; }
komut srli  IS op=0x13 f3=5 f7=0x00  "rd, rs1, imm"   { X(rd) = x[rs1] >> imm; }
komut srai  IS op=0x13 f3=5 f7=0x20  "rd, rs1, imm"   { X(rd) = (uint32_t)((int32_t)x[rs1] >> imm); }
komut add   R  op=0x33 f3=0 f7=0x00  "rd, rs1, rs2"   { X(rd) = x[rs1] + x[rs2]; }
komut sub   R  op=0x33 f3=0 f7=0x20  "rd, rs1, rs2"   { X(rd) = x[rs1] - x[rs2]; }
komut sll   R  op=0x33 f3=1 f7=0x00  "rd, rs1, rs2"   { X(rd) = x[rs1] << (x[rs2] & 31); }
komut slt   R  op=0x33 f3=2 f7=0x00  "rd, rs1, rs2"   { X(rd) = (int32_t)x[rs1] < (int32_t)x[rs2]; }
komut sltu  R  op=0x33 f3=3 f7=0x00  "rd, rs1, rs2"   { X(rd) = x[rs1] < x[rs2]; }
komut xor   R  op=0x33 f3=4 f7=0x00  "rd, rs1, rs2"   { X(rd) = x[rs1] ^ x[rs2]; }
komut srl   R  op=0x33 f3=5 f7=0x00  "rd, rs1, rs2"   { X(rd) = x[rs1] >> (x[rs2] & 31); }
komut sra   R  op=0x33 f3=5 f7=0x20  "rd, rs1, rs2"   { X(rd) = (uint32_t)((int32_t)x[rs1] >> (x[rs2] & 31)); }
komut or    R  op=0x33 f3=6 f7=0x00  "rd, rs1, rs2"   { X(rd) = x[rs1] | x[rs2]; }
komut and   R  op=0x33 f3=7 f7=0x00  "rd, rs1, rs2"   { X(rd) = x[rs1] & x[rs2]; }
komut ecall I  op=0x73 f3=0 imm=0 rs1=0 rd=0 ""        { ecall(); }
```

İki tür satır var:

- **`bicim`**: 32 bitlik bir komutun alanları, 31. bitten aşağı doğru. `rd:5` beş bitlik bir alan; `imm[10:5]`, anlık değerin 10. ile 5. bitleri arasındaki parçası. B biçiminin satırı, RISC-V kılavuzundaki biçim çiziminin (Faz 7'de kâğıda çizdiğimiz) metin hali. Sondaki sözcükler anlamsal özellikler: `goreli` (değer `pc`'ye göre, dallanmalar), `olcek=12` (assembly metnindeki değer 12 bit sola kaydırılmış, `lui`), `isaretsiz` (kaydırma miktarı işaret genişletilmez).
- **`komut`**: ad, biçim, **sabit alanlar** (`op=0x33 f3=0 f7=0x20` bu komutu ötekilerden ayıran bitler), assembly **sözdizimi** ve **anlamı**, küçük bir C parçası olarak. `X(rd)` sıfır yazmacına yazmayı yok sayan bir makro; `sonraki` bir sonraki `pc`.

`dolgu` satırı, hizalama boşluklarının neyle doldurulacağını söylüyor (aşağıda neden gerektiğini göreceğiz).

## 2. Üretilen kod

`isa`, tanımdan üç şey üretiyor. **Her biçim için** iki fonksiyon: alanları bir sözcüğe yerleştiren `paketle_X` ve sözcükten alanları çıkaran `ac_X`. Dağıtılmış anlık değer, doğrudan kaydırma ve maskelere derleniyor:

```c
static uint32_t paketle_B(Alanlar a) {
    uint32_t w = 0;
    w |= (((uint32_t)a.imm >> 12) & 0x1u) << 31;   /* imm[12:12] */
    w |= (((uint32_t)a.imm >> 5) & 0x3fu) << 25;   /* imm[10:5] */
    w |= (a.rs2 & 0x1fu) << 20;
    w |= (a.rs1 & 0x1fu) << 15;
    w |= (a.f3 & 0x7u) << 12;
    w |= (((uint32_t)a.imm >> 1) & 0xfu) << 8;   /* imm[4:1] */
    w |= (((uint32_t)a.imm >> 11) & 0x1u) << 7;   /* imm[11:11] */
    w |= (a.op & 0x7fu) << 0;
    return w;
}
static Alanlar ac_B(uint32_t w) {
    Alanlar a = {0};
    uint32_t imm = 0; (void)imm;
    imm |= ((w >> 31) & 0x1u) << 12;
    imm |= ((w >> 25) & 0x3fu) << 5;
    a.rs2 = (w >> 20) & 0x1fu;
    a.rs1 = (w >> 15) & 0x1fu;
    a.f3 = (w >> 12) & 0x7u;
    imm |= ((w >> 8) & 0xfu) << 1;
    imm |= ((w >> 7) & 0x1u) << 11;
    a.op = (w >> 0) & 0x7fu;
    a.imm = (int32_t)(imm << 19) >> 19;   /* imm[12]'den isaret genisletme */
    return a;
}
```

İki fonksiyon **aynı** satırdan üretildiği için birbirinin tersi olmak zorunda: `paketle_B`'deki her `>> 5 ... << 25`, `ac_B`'de `>> 25 ... << 5` olarak görünüyor. İşaret genişletme bitinin (12) yeri de biçimden hesaplanıyor: en yüksek `imm` parçası. Faz 7'de bu satırları elle yazarken en çok hata yaptığımız yerler tam bunlardı.

**Çözücü**, sabit alanlardan bir karar ağacı: önce `op`'a göre `switch`, sonra `f3` ve `f7` sınamaları:

```c
    case 0x63:
        if (1 && f3 == 0) { *a = ac_B(w); return 4; }   /* beq */
        if (1 && f3 == 1) { *a = ac_B(w); return 5; }   /* bne */
        if (1 && f3 == 4) { *a = ac_B(w); return 6; }   /* blt */
        ...
```

**Emülatör**, çözülen komutun anlamını tanımdan olduğu gibi kopyalıyor:

```c
    case 3: { uint32_t t = pc + 4; sonraki = (x[rs1] + imm) & ~1u; X(rd) = t; } break;   /* jalr */
    case 4: { if (x[rs1] == x[rs2]) sonraki = pc + imm; } break;   /* beq */
```

Kodlayıcı (`kodla`), bir komutun sabit alanlarını yerleştirip biçimin `paketle`'sini çağırıyor. Bütün bunlar 374 satırlık bir C dosyası; elle yazılmış hiçbir satırı yok.

## 3. Sürücü

Komut kümesinden bağımsız kısım ayrı bir başlıkta, elle yazılmış: iki geçişli bir **assembler** (birinci geçiş etiketlerin adreslerini topluyor, ikincisi kodluyor), bir **disassembler** ve emülatörün ana döngüsü (bellek, sistem çağrıları: Faz 7'deki gibi `a7 = 64` write, `a7 = 93` exit). Assembler bir komutu kodlarken sözdizimi kalıbını (`"rd, imm(rs1)"`) tablodan okuyup girdiyle eşleştiriyor; disassembler aynı kalıbı tersine dolduruyor:

```c
static void ayir(uint32_t w, uint32_t adres, char *o) {      /* disassembler: sozdizimi kalibini tersine doldur */
    Alanlar a; int k = coz(w, &a);
    if (k < 0) { sprintf(o, ".word 0x%08x", w); return; }
    o += sprintf(o, "%s", komutlar[k].ad);
    if (komutlar[k].sozdizimi[0]) *o++ = '\t';
    int b = komutlar[k].bicim;
    for (const char *s = komutlar[k].sozdizimi; *s; ) {
        if (!strncmp(s, "rd", 2)) { o += sprintf(o, "%s", abi[a.rd]); s += 2; }
        else if (!strncmp(s, "rs1", 3)) { o += sprintf(o, "%s", abi[a.rs1]); s += 3; }
        else if (!strncmp(s, "rs2", 3)) { o += sprintf(o, "%s", abi[a.rs2]); s += 3; }
        else if (!strncmp(s, "imm", 3)) {
            if (bicim_olcek[b]) o += sprintf(o, "%u", (uint32_t)a.imm >> bicim_olcek[b]);
            else o += sprintf(o, "%d", a.imm);
            s += 3;
        } else *o++ = *s++;
    }
    *o = 0; (void)adres;
}
```

Sürücü bir **yorumlayıcı**, tanımdan üretilen tablolar onun programı: Ders 20.11'deki "tablo + genel sürücü" kalıbı bir kez daha. Başka bir komut kümesi için sürücü olduğu gibi kalıyor; yalnızca tanım değişiyor.

## 4. Çalıştırmak

Faz 7'deki gibi çarpma ve bölme kullanmadan sayı yazdıran bir program: 10⁹'dan küçük Fibonacci sayıları. Basamakları 10'un kuvvetlerini tekrar tekrar çıkararak buluyor; kuvvetler, programın sonunda `.align 11` ile 2048 adresine konmuş bir tabloda:

```text
$ ./isa rv32i.isa > rv.c && cc -O2 -o rv rv.c
7 bicim, 38 komut
$ ./rv as fib.s fib.bin
2092 bayt, 12 etiket
$ ./rv calistir fib.bin
0
1
1
2
...
433494437
701408733
10408 komut, cikis kodu 0
```

45 sayı, 10 408 komut. Bir döngü ölçümü (10⁸ tur, tur başına üç komut): 3 · 10⁸ komut 1,69 saniyede, saniyede yaklaşık 180 milyon komut. Üretilmiş bir emülatör, elle yazılmışından yavaş olmak zorunda değil: ikisi de aynı `switch`'e derleniyor.

## 5. LLVM'e karşı

Kodlamanın doğru olduğunu nasıl bilelim? Bağımsız bir uygulamayla karşılaştırarak: LLVM'in RISC-V assembler'ı (`llvm-mc`), sıkıştırılmış komutlar ve bağlayıcı gevşetmesi kapalı:

```text
$ llvm-mc -triple=riscv32 -mattr=-relax,-c -filetype=obj -o fib.o fib.s
$ llvm-objcopy -O binary fib.o fib_llvm.bin
$ cmp fib.bin fib_llvm.bin
fib.bin fib_llvm.bin differ: char 229, line 1
```

İlk denemede fark çıktı. 229. bayt, programın son komutundan (`jalr`) hemen sonra: `.align 11` boşluğu. LLVM hizalama boşluklarını `nop` (`addi zero, zero, 0` = `0x00000013`) ile dolduruyor, bizim sürücümüz sıfırla. Kodun kendisinde fark yok. Hangi komutun "hiçbir şey yapmayan" komut olduğu komut kümesine ait bir bilgi, dolayısıyla doğru yeri sürücü değil tanım: `dolgu 0x00000013` satırını ekledik, sürücü boşluğu `DOLGU` sabitiyle dolduruyor:

```text
$ ./rv as fib.s fib.bin && cmp fib.bin fib_llvm.bin && echo "fib.bin: llvm-mc ile bayt bayt AYNI"
fib.bin: llvm-mc ile bayt bayt AYNI
```

Daha sistematik bir sınama: her komut için, rastgele yazmaçlar ve geçerli aralıktaki rastgele anlık değerlerle 40 satır, toplam 1520 komut. Dallanmalar için çift sayılar, `lui` için 20 bitlik değerler, kaydırmalar için 0–31:

```text
$ ./rv as rastgele.s r.bin
6080 bayt, 0 etiket
$ llvm-mc -triple=riscv32 -mattr=-relax,-c -filetype=obj -o r.o rastgele.s && llvm-objcopy -O binary r.o r_llvm.bin
$ cmp r.bin r_llvm.bin && echo "rastgele.s: llvm-mc ile bayt bayt AYNI"
rastgele.s: llvm-mc ile bayt bayt AYNI
$ ./rv dis r.bin > r_dis.s && ./rv as r_dis.s r2.bin && cmp r.bin r2.bin && echo "tur: as -> dis -> as ayni"
tur: as -> dis -> as ayni
```

1520 komutun 6080 baytının hepsi LLVM'inkiyle aynı; disassembler'ın çıktısı yeniden assemble edilince aynı baytlar. İkinci sınama, kodlayıcı ile çözücünün birbirinin tersi olduğunu (`ac ∘ paketle = özdeşlik`) gösteriyor; birincisi, ikisinin birlikte **doğru** olduğunu (bağımsız bir uygulamaya göre). Ders 18.19'daki fark testi ve gidiş-dönüş testinin iki hali; Ders 20.20'de üretilmiş üreticilerin sınanmasında ikisini de yeniden kullanacağız.

## 6. Faz 7'ye karşı

| | Faz 7 (elle) | Bu ders |
| --- | --- | --- |
| emülatör | ≈ 200 satır | üretildi (374 satır) |
| assembler | yok (GNU araçları) | üretildi + 136 satırlık genel sürücü |
| disassembler | yok | üretildi |
| kodlama bilgisi | çözücünün içinde, bir kez | tanımda, bir kez; üç araçta kullanılıyor |
| yeni komut eklemek | çözücüye ve `switch`'e kod | tanıma bir satır |
| doğruluk | Faz 7'deki örnek programlar | LLVM ile 1520 komutta bayt eşitliği, gidiş-dönüş |

M uzantısını (çarpma, bölme) eklemek, Faz 7'nin son alıştırmasıydı. Burada sekiz satır: `komut mul R op=0x33 f3=0 f7=0x01 "rd, rs1, rs2" { X(rd) = x[rs1] * x[rs2]; }` ve benzerleri. Assembler, disassembler ve emülatör üçü birden yeni komutu öğreniyor.

## 7. Gerçek dünyada

- **LLVM TableGen**: her hedefin `.td` dosyaları, komutların kodlamasını, assembly sözdizimini, işlenenlerini ve (Ders 20.12'deki) seçim desenlerini tek yerde tanımlıyor. `llvm-tblgen` bunlardan assembler ayrıştırıcısını, kodlayıcıyı, disassembler'ı ve komut seçicinin tablolarını üretiyor. Bu dersin `llvm-mc`'si de böyle üretilmiş bir araç: iki **üretilmiş** assembler'ı karşılaştırdık.
- **Sail** (Cambridge, Armstrong ve diğerleri, 2019): komut kümelerinin anlamını yazmak için bir dil. RISC-V'nin resmi "altın modeli" Sail'de; aynı tanımdan bir C emülatörü, OCaml emülatörü ve Coq, Isabelle, HOL4 için **ispat modelleri** üretiliyor. Arm'ın resmi mimari tanımı (ASL) da benzer biçimde makine tarafından okunabilir ve bundan araçlar üretiliyor.
- **CGEN** (Red Hat, 1990'lar): GNU binutils'in bazı hedefleri için assembler, disassembler ve simülatörü Scheme ile yazılmış tanımlardan üreten araç.
- **nML, ISDL, LISA** (1990'lar): gömülü işlemciler için mimari tanım dilleri; LISA'dan derleyici, simülatör ve hatta donanım tanımı (HDL) üretiliyordu.

Ortak fikir, bu dersinkiyle aynı: komut kümesi bir kez, makine tarafından okunabilir bir dilde yazılıyor; araçlar ondan türetiliyor. Bir hata bir yerde düzeltiliyor ve bütün araçlar düzeliyor.

---

## Alıştırmalar

**1** – M uzantısını (`mul`, `mulh`, `mulhsu`, `mulhu`, `div`, `divu`, `rem`, `remu`) tanıma ekle. Sıfıra bölmenin RISC-V'deki tanımlı sonucunu (`div`: −1, `rem`: bölünen) anlamda nasıl yazarsın? `mulh`'nin 64 bitlik çarpımını C'de nasıl ifade edersin? Eklediklerini `llvm-mc -mattr=+m` ile karşılaştır.

**2** – `beq a0, a1, 4097` gibi geçersiz (tek) bir dallanma uzaklığını assembler fark ediyor mu? Aralık dışı bir anlık değeri (`addi a0, a0, 5000`)? Bu denetimleri tanımdan nasıl üretirsin?

**3** – Sıkıştırılmış (C) uzantıda komutlar 16 bit ve aynı alan farklı biçimlerde farklı bitlerde. Tanım dilinde neyin değişmesi gerekir? Sürücünün `pc + 4` varsayımı nerede bozulur?

**4** – Emülatörün `coz` fonksiyonu her komutta `op`'a göre `switch` ve ardından sırayla `if`'ler yapıyor. Bir **çözme önbelleği** (her adres için çözülmüş komut numarası ve alanlar) emülatörü nasıl hızlandırır? Bu, Ders 20.7'deki hangi fikrin emülatördeki karşılığı?

<details>
<summary>Cevaplar</summary>

**1** – Örneğin `komut div R op=0x33 f3=4 f7=0x01 "rd, rs1, rs2" { int32_t a = x[rs1], b = x[rs2]; X(rd) = b == 0 ? 0xffffffffu : (a == INT32_MIN && b == -1) ? (uint32_t)a : (uint32_t)(a / b); }` (taşma durumu da RISC-V'de tanımlı: sonuç bölünen). `mulh`: `X(rd) = (uint32_t)(((int64_t)(int32_t)x[rs1] * (int64_t)(int32_t)x[rs2]) >> 32);`. Kodlama tarafında yeni bir şey yok: hepsi R biçiminde, `f7 = 0x01`; assembler ve disassembler değişmeden yeni komutları tanıyor.

**2** – Hayır: `paketle_B` tek bitleri ve aralık dışını sessizce maskeleyip yanlış bir komut üretiyor. Denedik: iki satır hatasız assemble edildi ve disassembler'dan `beq a0, a1, -4096` ile `addi a0, a0, 904` olarak döndü. Denetim tanımdan çıkarılabilir: bir biçimin anlık değer parçalarından en düşük bit (B'de 1: değer çift olmalı) ve en yüksek bit (12: −4096 ile 4094 arası) belli. Üreteç `paketle_X`'in yanına bir `sigar_mi_X(imm)` yazabilir ve sürücü kodlamadan önce onu çağırır. Bilgi zaten tanımda; mesele onu bir **denetime** de dönüştürmek.

**3** – Tanım dilinde biçimlerin genişliği (16 ya da 32) ve her komutun uzunluğu olmalı; ayrıca C komutlarının çoğu yazmaç alanında yalnızca `x8`–`x15`'i (3 bit) kodluyor, bu da bir alan dönüşümü (`rd' + 8`). Sürücüde `pc + 4`, emülatörün `sonraki = pc + 4`'ünde ve assembler'ın iki geçişindeki adres hesabında; ikisi de komutun uzunluğunu tablodan okumalı. Çözücü, sözcüğün en düşük iki bitine bakarak uzunluğa karar veriyor (`11` ise 32 bit).

**4** – Bir komut bir kez çözülüp önbelleğe konur; döngüdeki komutlar her turda yeniden çözülmez. Bu, kodun bir **yorumlanmasının** programa (çalışan makine koduna) özelleştirilmesi: Ders 20.7'deki birinci projeksiyonun emülatördeki hali. Bir adım ötesi, sık çalışan temel blokları ana makinenin koduna çevirmek: QEMU'nun TCG'si, Rosetta 2 ve dinamik ikili çeviri. Kendini değiştiren kod (bir komutun üzerine yazılması) önbelleğin geçersizleştirilmesini gerektiriyor.

</details>

---

## Kaynaklar

- Andrew Waterman ve Krste Asanović (ed.), *The RISC-V Instruction Set Manual, Volume I: Unprivileged ISA*, 2019, Bölüm 2 ve 24 (biçimler ve opcode haritası).
- Alasdair Armstrong ve diğerleri, "ISA Semantics for ARMv8-A, RISC-V, and CHERI-MIPS", *POPL* 2019 (Sail).
- LLVM Project, "TableGen Overview" ve "Writing an LLVM Backend", llvm.org/docs.
- Andreas Fauth, Johan Van Praet ve Markus Freericks, "Describing Instruction Set Processors Using nML", *European Design and Test Conference* 1995.
- Stefan Pees ve diğerleri, "LISA—Machine Description Language for Cycle-Accurate Models of Programmable DSP Architectures", *DAC* 1999.
- Fabrice Bellard, "QEMU, a Fast and Portable Dynamic Translator", *USENIX ATC* 2005.

**Sıradaki ders:** Kurallardan optimizer üretimi. Faz 19'daki yeniden yazma kurallarını bir kural dilinde yazıp onlardan, kuralları tek tek denemek yerine bir karar ağacıyla eşleştiren C kodu üretmek.

---

## Ek: kaynaklar

<details>
<summary>isa.c</summary>

```c
/* isa.c: bildirimsel komut kumesi tanimindan assembler, disassembler ve emulator ureten arac (Ders 20.13).
   isa rv32i.isa > rv.c        uretilen dosya: rv as|dis|calistir
   Tanim: bicimler (alanlar 31. bitten asagi) ve komutlar (bicim, sabit alanlar, sozdizimi, C anlami). */
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct { char ad[8]; int hi, lo, imm_hi, imm_lo; } Parca;   /* talimattaki [hi:lo]; imm ise imm[imm_hi:imm_lo] */
typedef struct { char ad[8]; Parca p[12]; int np; int imm_ust, imm_alt, var_imm, goreli, olcek, isaretsiz; } Bicim;
typedef struct { char ad[16]; int bicim; char sabit_ad[6][8]; long sabit_d[6]; int ns; char sozdizimi[64], anlam[256]; } Komut;
static Bicim B[16]; static int nB;
static Komut K[64]; static int nK;
static unsigned long dolgu;

static int bicim_bul(const char *a) { for (int i = 0; i < nB; i++) if (!strcmp(B[i].ad, a)) return i; fprintf(stderr, "bicim yok: %s\n", a); exit(1); }
static void oku(const char *yol) {
    FILE *f = fopen(yol, "r"); if (!f) { perror(yol); exit(1); }
    char s[512];
    while (fgets(s, sizeof s, f)) {
        if (!strncmp(s, "bicim", 5)) {
            Bicim *b = &B[nB++]; int bit = 31; b->imm_ust = -1; b->imm_alt = 99;
            char *t = strtok(s + 5, " \t\n"); snprintf(b->ad, 8, "%s", t);
            while ((t = strtok(NULL, " \t\n"))) {
                if (!strcmp(t, "goreli")) { b->goreli = 1; continue; }
                if (!strcmp(t, "isaretsiz")) { b->isaretsiz = 1; continue; }        /* anlik deger isaret genisletilmez */        /* anlik deger pc'ye gore (dallanma) */
                if (!strncmp(t, "olcek=", 6)) { b->olcek = atoi(t + 6); continue; }   /* metindeki deger << olcek */
                Parca *p = &b->p[b->np++];
                int w;
                if (!strncmp(t, "imm[", 4)) {
                    int h, l; if (sscanf(t, "imm[%d:%d]", &h, &l) != 2) { sscanf(t, "imm[%d]", &h); l = h; }
                    strcpy(p->ad, "imm"); p->imm_hi = h; p->imm_lo = l; w = h - l + 1; b->var_imm = 1;
                    if (h > b->imm_ust) b->imm_ust = h;
                    if (l < b->imm_alt) b->imm_alt = l;
                } else { char *iki = strchr(t, ':'); *iki = 0; snprintf(p->ad, 8, "%s", t); w = atoi(iki + 1); }
                p->hi = bit; p->lo = bit - w + 1; bit -= w;
            }
            if (bit != -1) { fprintf(stderr, "%s bicimi 32 bit degil\n", b->ad); exit(1); }
        } else if (!strncmp(s, "dolgu", 5)) {            /* hizalama boslugunu dolduran komut (nop) */
            dolgu = strtoul(s + 5, 0, 0);
        } else if (!strncmp(s, "komut", 5)) {
            Komut *k = &K[nK++]; char *p = s + 5, ad[16], bi[8]; int n;
            sscanf(p, "%15s %7s%n", ad, bi, &n); p += n;
            snprintf(k->ad, 16, "%s", ad); k->bicim = bicim_bul(bi);
            while (*p == ' ') p++;
            while (*p != '"') {                              /* sabit alanlar: op=0x33 f3=0 ... */
                char a[8]; long d; int m; sscanf(p, "%7[^=]=%li%n", a, &d, &m);
                snprintf(k->sabit_ad[k->ns], 8, "%s", a); k->sabit_d[k->ns++] = d; p += m;
                while (*p == ' ') p++;
            }
            char *q = strchr(p + 1, '"'); snprintf(k->sozdizimi, 64, "%.*s", (int)(q - p - 1), p + 1);
            char *a1 = strchr(q, '{'), *a2 = strrchr(q, '}'); snprintf(k->anlam, 256, "%.*s", (int)(a2 - a1 - 1), a1 + 1);
        }
    }
    fclose(f);
}
static long sabit(Komut *k, const char *a, int *var) {
    for (int i = 0; i < k->ns; i++) if (!strcmp(k->sabit_ad[i], a)) { *var = 1; return k->sabit_d[i]; }
    *var = 0; return 0;
}

/* ---------------- uretim ---------------- */
static void uret(const char *kaynak) {
    printf("/* isa tarafindan %s dosyasindan uretildi: %d bicim, %d komut */\n", kaynak, nB, nK);
    printf("#include <stdint.h>\n#include <stdio.h>\n#include <stdlib.h>\n#include <string.h>\n#include <ctype.h>\n");
    printf("typedef struct { uint32_t op, f3, f7, rd, rs1, rs2; int32_t imm; } Alanlar;\n");
    printf("#define DOLGU 0x%08lxu   /* hizalama dolgusu */\n", dolgu);
    /* her bicim icin paketleme ve acma: anlik degerin parcalari dogrudan kaydirmalara derlenir */
    for (int i = 0; i < nB; i++) {
        Bicim *b = &B[i];
        printf("static uint32_t paketle_%s(Alanlar a) {\n    uint32_t w = 0;\n", b->ad);
        for (int j = 0; j < b->np; j++) {
            Parca *p = &b->p[j]; int w = p->hi - p->lo + 1;
            if (!strcmp(p->ad, "imm")) printf("    w |= (((uint32_t)a.imm >> %d) & 0x%xu) << %d;   /* imm[%d:%d] */\n", p->imm_lo, (1u << w) - 1, p->lo, p->imm_hi, p->imm_lo);
            else printf("    w |= (a.%s & 0x%xu) << %d;\n", p->ad, (1u << w) - 1, p->lo);
        }
        printf("    return w;\n}\n");
        printf("static Alanlar ac_%s(uint32_t w) {\n    Alanlar a = {0};\n    uint32_t imm = 0; (void)imm;\n", b->ad);
        for (int j = 0; j < b->np; j++) {
            Parca *p = &b->p[j]; int w = p->hi - p->lo + 1;
            if (!strcmp(p->ad, "imm")) printf("    imm |= ((w >> %d) & 0x%xu) << %d;\n", p->lo, (1u << w) - 1, p->imm_lo);
            else printf("    a.%s = (w >> %d) & 0x%xu;\n", p->ad, p->lo, (1u << w) - 1);
        }
        if (b->var_imm) {
            if (b->isaretsiz) printf("    a.imm = (int32_t)imm;\n");
            else if (b->imm_ust < 31) printf("    a.imm = (int32_t)(imm << %d) >> %d;   /* imm[%d]'den isaret genisletme */\n", 31 - b->imm_ust, 31 - b->imm_ust, b->imm_ust);
            else printf("    a.imm = (int32_t)imm;\n");
        }
        printf("    return a;\n}\n");
    }
    /* komut tablosu */
    printf("typedef struct { const char *ad, *sozdizimi; int bicim; } Komut;\nenum {");
    for (int i = 0; i < nB; i++) printf("%s B_%s", i ? "," : "", B[i].ad);
    printf(" };\nstatic const Komut komutlar[] = {\n");
    for (int i = 0; i < nK; i++) printf("    {\"%s\", \"%s\", B_%s},\n", K[i].ad, K[i].sozdizimi, B[K[i].bicim].ad);
    printf("};\nenum { KOMUT_SAYISI = %d };\n", nK);
    printf("static const int bicim_goreli[] = {"); for (int i = 0; i < nB; i++) printf("%s%d", i ? ", " : "", B[i].goreli); printf("};\n");
    printf("static const int bicim_olcek[] = {"); for (int i = 0; i < nB; i++) printf("%s%d", i ? ", " : "", B[i].olcek); printf("};\n");
    /* kodlayici: komutun sabit alanlarini yerlestir */
    printf("static uint32_t kodla(int k, Alanlar a) {\n    switch (k) {\n");
    for (int i = 0; i < nK; i++) {
        Komut *k = &K[i];
        printf("    case %d: ", i);
        for (int s = 0; s < k->ns; s++) printf("a.%s = %ld; ", k->sabit_ad[s], k->sabit_d[s]);
        printf("return paketle_%s(a);   /* %s */\n", B[k->bicim].ad, k->ad);
    }
    printf("    }\n    return 0;\n}\n");
    /* cozucu: op, f3, f7 kisitlarindan ic ice switch */
    printf("static int coz(uint32_t w, Alanlar *a) {\n    uint32_t op = w & 0x7f, f3 = (w >> 12) & 7, f7 = w >> 25;\n    (void)f3; (void)f7;\n    switch (op) {\n");
    for (int op = 0; op < 128; op++) {
        int var_mi = 0;
        for (int i = 0; i < nK; i++) { int v; if (sabit(&K[i], "op", &v) == op) var_mi = 1; }
        if (!var_mi) continue;
        printf("    case 0x%02x:\n", op);
        for (int i = 0; i < nK; i++) {
            int v; if (sabit(&K[i], "op", &v) != op) continue;
            int vf3, vf7, vimm; long f3 = sabit(&K[i], "f3", &vf3), f7 = sabit(&K[i], "f7", &vf7), im = sabit(&K[i], "imm", &vimm);
            printf("        if (1");
            if (vf3) printf(" && f3 == %ld", f3);
            if (vf7) printf(" && f7 == 0x%02lx", f7);
            if (vimm) printf(" && (w >> 20) == %ld", im);
            printf(") { *a = ac_%s(w); return %d; }   /* %s */\n", B[K[i].bicim].ad, i, K[i].ad);
        }
        printf("        return -1;\n");
    }
    printf("    }\n    return -1;\n}\n");
    /* emulator: her komutun anlami bir case */
    printf("static uint8_t bellek[1 << 20];\nstatic uint32_t x[32], pc;\nstatic long adim_sayisi; static int bitti, cikis_kodu;\n");
    printf("#define X(r) (*((r) ? &x[r] : &x_cop))\nstatic uint32_t x_cop;\n");
    printf("static uint32_t oku8(uint32_t a) { return bellek[a & 0xfffff]; }\n");
    printf("static uint32_t oku16(uint32_t a) { return oku8(a) | oku8(a + 1) << 8; }\n");
    printf("static uint32_t oku32(uint32_t a) { return oku16(a) | oku16(a + 2) << 16; }\n");
    printf("static void yaz8(uint32_t a, uint32_t v) { bellek[a & 0xfffff] = (uint8_t)v; }\n");
    printf("static void yaz16(uint32_t a, uint32_t v) { yaz8(a, v); yaz8(a + 1, v >> 8); }\n");
    printf("static void yaz32(uint32_t a, uint32_t v) { yaz16(a, v); yaz16(a + 2, v >> 16); }\n");
    printf("static void ecall(void) {                 /* Linux sistem cagrilari: a7 = 64 write, 93 exit */\n");
    printf("    if (x[17] == 64) { fwrite(&bellek[x[11]], 1, x[12], x[10] == 2 ? stderr : stdout); x[10] = x[12]; }\n");
    printf("    else if (x[17] == 93) { bitti = 1; cikis_kodu = (int)x[10]; }\n");
    printf("    else { fprintf(stderr, \"bilinmeyen sistem cagrisi %%u\\n\", x[17]); bitti = 1; cikis_kodu = 1; }\n}\n");
    printf("static void adim(void) {\n    Alanlar a; uint32_t w = oku32(pc), sonraki = pc + 4;\n    int k = coz(w, &a);\n");
    printf("    uint32_t rd = a.rd, rs1 = a.rs1, rs2 = a.rs2; int32_t imm = a.imm; (void)rd; (void)rs1; (void)rs2; (void)imm;\n");
    printf("    switch (k) {\n");
    for (int i = 0; i < nK; i++) printf("    case %d: {%s} break;   /* %s */\n", i, K[i].anlam, K[i].ad);
    printf("    default: fprintf(stderr, \"gecersiz komut 0x%%08x, pc 0x%%x\\n\", w, pc); bitti = 1; cikis_kodu = 1; return;\n    }\n");
    printf("    pc = sonraki; adim_sayisi++;\n}\n");
}

int main(int argc, char **argv) {
    if (argc < 2) { fprintf(stderr, "kullanim: isa tanim.isa > uretilen.c\n"); return 2; }
    oku(argv[1]);
    uret(argv[1]);
    printf("#include \"rv_surucu.h\"\n");
    fprintf(stderr, "%d bicim, %d komut\n", nB, nK);
    return 0;
}
```

</details>

<details>
<summary>rv_surucu.h</summary>

```c
/* rv_surucu.h: uretilen tablolari kullanan, komut kumesinden bagimsiz surucu (Ders 20.13).
   rv as kaynak.s cikti.bin | rv dis girdi.bin | rv calistir girdi.bin
   Assembler iki gecisli: once etiketler, sonra kodlama. Sozdizimi kaliplari tablodan okunur. */
static const char *const abi[32] = {"zero","ra","sp","gp","tp","t0","t1","t2","s0","s1","a0","a1","a2","a3","a4","a5",
                                     "a6","a7","s2","s3","s4","s5","s6","s7","s8","s9","s10","s11","t3","t4","t5","t6"};
static int yazmac_coz(const char *s, int *n) {
    char b[8]; int m = 0; while (isalnum((unsigned char)s[m]) && m < 7) { b[m] = s[m]; m++; } b[m] = 0; *n = m;
    if (b[0] == 'x' && isdigit((unsigned char)b[1])) return atoi(b + 1);
    if (!strcmp(b, "fp")) return 8;
    for (int i = 0; i < 32; i++) if (!strcmp(abi[i], b)) return i;
    return -1;
}
typedef struct { char ad[32]; uint32_t adres; } Etiket;
static Etiket etiket[1024]; static int netiket;
static int etiket_bul(const char *s, int n, uint32_t *a) {
    for (int i = 0; i < netiket; i++) if ((int)strlen(etiket[i].ad) == n && !strncmp(etiket[i].ad, s, n)) { *a = etiket[i].adres; return 1; }
    return 0;
}
static int satir_no;
static void hata(const char *m) { fprintf(stderr, "satir %d: %s\n", satir_no, m); exit(1); }
static int sayi_ya_da_etiket(const char **p, int32_t *v, int goreli, uint32_t pc, int gecis) {
    const char *s = *p;
    if (isdigit((unsigned char)*s) || *s == '-') { *v = (int32_t)strtol(s, (char **)p, 0); return 1; }
    int n = 0; while (isalnum((unsigned char)s[n]) || s[n] == '_' || s[n] == '.') n++;
    uint32_t a = 0;
    if (!etiket_bul(s, n, &a) && gecis == 2) hata("tanimsiz etiket");
    *v = goreli ? (int32_t)(a - pc) : (int32_t)a; *p = s + n; return 1;
}
/* bir satiri kodla; gecis 1'de yalnizca boyunu dondurur */
static uint32_t pc_as;
static int komut_kodla(const char *ad, const char *p, int gecis, uint32_t *w) {
    int k = 0; for (; k < KOMUT_SAYISI; k++) if (!strcmp(komutlar[k].ad, ad)) break;
    if (k == KOMUT_SAYISI) { if (gecis == 2) hata("bilinmeyen komut"); return 0; }
    Alanlar a = {0}; int b = komutlar[k].bicim;
    for (const char *s = komutlar[k].sozdizimi; *s; ) {
        while (*p == ' ' || *p == '\t') p++;
        if (*s == ' ') { s++; continue; }
        if (!strncmp(s, "rd", 2) || !strncmp(s, "rs1", 3) || !strncmp(s, "rs2", 3)) {
            int n, r = yazmac_coz(p, &n); if (r < 0) hata("yazmac bekleniyordu");
            if (s[1] == 'd') { a.rd = r; s += 2; } else { if (s[2] == '1') a.rs1 = r; else a.rs2 = r; s += 3; }
            p += n; continue;
        }
        if (!strncmp(s, "imm", 3)) {
            int32_t v; sayi_ya_da_etiket(&p, &v, bicim_goreli[b], pc_as, gecis);
            a.imm = bicim_olcek[b] ? (int32_t)((uint32_t)v << bicim_olcek[b]) : v;
            s += 3; continue;
        }
        if (*p != *s) hata("sozdizimi hatasi");
        p++; s++;
    }
    *w = kodla(k, a);
    return 1;
}
static uint8_t cikti[1 << 20]; static uint32_t ncikti;
static void derle(const char *metin, int gecis) {
    pc_as = 0; satir_no = 0;
    for (const char *s = metin; *s; ) {
        const char *son = strchr(s, '\n'); if (!son) son = s + strlen(s);
        char satir[256]; int n = (int)(son - s); if (n > 255) n = 255; memcpy(satir, s, n); satir[n] = 0;
        s = *son ? son + 1 : son; satir_no++;
        char *y = strchr(satir, '#'); if (y) *y = 0;
        char *p = satir; while (isspace((unsigned char)*p)) p++;
        char *iki = strchr(p, ':');
        if (iki && !strchr(p, '"')) {                          /* etiket */
            *iki = 0;
            if (gecis == 1) { snprintf(etiket[netiket].ad, 32, "%s", p); etiket[netiket++].adres = pc_as; }
            p = iki + 1; while (isspace((unsigned char)*p)) p++;
        }
        if (!*p) continue;
        char ad[16]; int m = 0; while (*p && !isspace((unsigned char)*p) && m < 15) ad[m++] = *p++; ad[m] = 0;
        while (isspace((unsigned char)*p)) p++;
        if (!strcmp(ad, ".ascii")) {                            /* "metin" ve \n */
            char *q = strchr(p, '"') + 1;
            for (; *q && *q != '"'; q++) { char c = *q; if (c == '\\' && q[1] == 'n') { c = '\n'; q++; } if (gecis == 2) cikti[pc_as] = (uint8_t)c; pc_as++; }
            continue;
        }
        if (!strcmp(ad, ".align")) {
            uint32_t h = 1u << atoi(p), w = DOLGU;
            while (pc_as & (h - 1)) { if (gecis == 2) memcpy(&cikti[pc_as], &w, 4); pc_as += 4; }
            continue;
        }
        if (!strcmp(ad, ".word")) { uint32_t v = (uint32_t)strtoul(p, 0, 0); if (gecis == 2) memcpy(&cikti[pc_as], &v, 4); pc_as += 4; continue; }
        uint32_t w = 0;
        if (gecis == 1) { pc_as += 4; continue; }
        komut_kodla(ad, p, gecis, &w);
        memcpy(&cikti[pc_as], &w, 4); pc_as += 4;
    }
    if (pc_as > ncikti) ncikti = pc_as;
}
static void ayir(uint32_t w, uint32_t adres, char *o) {      /* disassembler: sozdizimi kalibini tersine doldur */
    Alanlar a; int k = coz(w, &a);
    if (k < 0) { sprintf(o, ".word 0x%08x", w); return; }
    o += sprintf(o, "%s", komutlar[k].ad);
    if (komutlar[k].sozdizimi[0]) *o++ = '\t';
    int b = komutlar[k].bicim;
    for (const char *s = komutlar[k].sozdizimi; *s; ) {
        if (!strncmp(s, "rd", 2)) { o += sprintf(o, "%s", abi[a.rd]); s += 2; }
        else if (!strncmp(s, "rs1", 3)) { o += sprintf(o, "%s", abi[a.rs1]); s += 3; }
        else if (!strncmp(s, "rs2", 3)) { o += sprintf(o, "%s", abi[a.rs2]); s += 3; }
        else if (!strncmp(s, "imm", 3)) {
            if (bicim_olcek[b]) o += sprintf(o, "%u", (uint32_t)a.imm >> bicim_olcek[b]);
            else o += sprintf(o, "%d", a.imm);
            s += 3;
        } else *o++ = *s++;
    }
    *o = 0; (void)adres;
}
static char *dosya_oku(const char *yol, long *n) {
    FILE *f = fopen(yol, "rb"); if (!f) { perror(yol); exit(1); }
    fseek(f, 0, SEEK_END); *n = ftell(f); fseek(f, 0, SEEK_SET);
    char *m = malloc(*n + 1); *n = (long)fread(m, 1, *n, f); m[*n] = 0; fclose(f); return m;
}
int main(int argc, char **argv) {
    if (argc >= 4 && !strcmp(argv[1], "as")) {
        long n; char *m = dosya_oku(argv[2], &n);
        derle(m, 1); derle(m, 2);
        FILE *f = fopen(argv[3], "wb"); fwrite(cikti, 1, ncikti, f); fclose(f);
        fprintf(stderr, "%u bayt, %d etiket\n", ncikti, netiket);
        return 0;
    }
    if (argc >= 3 && !strcmp(argv[1], "dis")) {
        long n; uint8_t *m = (uint8_t *)dosya_oku(argv[2], &n);
        long son = argc > 3 ? strtol(argv[3], 0, 0) : n;     /* yalnizca kod bolgesi */
        for (long i = 0; i + 4 <= son; i += 4) { uint32_t w; memcpy(&w, m + i, 4); char o[64]; ayir(w, (uint32_t)i, o); printf("%s\n", o); }
        return 0;
    }
    if (argc >= 3 && !strcmp(argv[1], "calistir")) {
        long n; char *m = dosya_oku(argv[2], &n);
        memcpy(bellek, m, n); pc = 0; x[2] = sizeof bellek - 16;   /* sp */
        while (!bitti && adim_sayisi < 1000000000L) adim();
        fprintf(stderr, "%ld komut, cikis kodu %d\n", adim_sayisi, cikis_kodu);
        return cikis_kodu;
    }
    fprintf(stderr, "kullanim: rv as k.s c.bin | rv dis c.bin [kod_boyu] | rv calistir c.bin\n");
    return 2;
}
```

</details>
