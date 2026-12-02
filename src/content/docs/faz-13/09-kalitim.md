---
title: "13.9 Kalıtım"
description: "Ders 13.2'deki struct gömmenin dildeki karşılığı: class Circle : public Shape; temel sınıfın türetilmiş nesnenin başına gömüldüğünü clang'ın -fdump-record-layouts çıktısıyla görmek; protected erişim ve private'ın türetilmiş sınıfa da kapalı olduğu; kurulumda önce temel, yıkımda önce türetilmiş; Circle kurucusunun Shape'in C2 kurucusunu çağırdığı arm64 kodu; yukarı dönüşümün ücretsiz olduğu; sanal olmayan fonksiyonun statik tipe göre seçildiği (s->yaz() Shape'inkini çağırıyor); isim gizleme ve Base::f ile nitelikli erişim; değerle geçirmede dilimleme."
---

Ders 13.2'de kalıtımı elle kurduk: türetilmiş struct temelini **ilk üye** olarak gömüyor, bir `Circle *` gerektiğinde `Shape *`'a çevriliyor, türetilmiş tip temelin fonksiyonlarını tablosuna kopyalayarak "miras" alıyordu. Bu derste aynı fikrin C++'taki halini görüyoruz, ama önce **yalnızca yarısını**: verinin ve sanal olmayan fonksiyonların kalıtımı. Çok biçimlilik (tablolar) Ders 13.10'da.

---

## 1. Temel ve türetilmiş sınıf

```cpp
// kalitim.cpp: sanal olmayan kalitim. Ders 13.2'deki struct gommenin C++ hali.
#include <cstdio>
#include <cstddef>

class Shape {
public:
    Shape(double x, double y) : x_(x), y_(y) { std::printf("  Shape(%g, %g)\n", x, y); }
    ~Shape() { std::printf("  ~Shape\n"); }
    void tasi(double dx, double dy) { x_ += dx; y_ += dy; }
    void yaz() const { std::printf("Shape @ (%g, %g)", x_, y_); }
protected:                                    // turetilmisler gorur, disarisi gormez
    double x_, y_;
};

class Circle : public Shape {
public:
    Circle(double x, double y, double r) : Shape(x, y), r_(r) { std::printf("  Circle(r=%g)\n", r); }
    ~Circle() { std::printf("  ~Circle\n"); }
    double alan() const { return 3.14159265358979 * r_ * r_; }
    void yaz() const { std::printf("Circle @ (%g, %g) r=%g", x_, y_, r_); }   // gizler, ezmez
private:
    double r_;
};

class Rect : public Shape {
public:
    Rect(double x, double y, double w, double h) : Shape(x, y), w_(w), h_(h) {}
    double alan() const { return w_ * h_; }
protected:
    double w_, h_;
};

class Square : public Rect {
public:
    Square(double x, double y, double a) : Rect(x, y, a, a) {}
};

int main() {
    std::printf("kurulus:\n");
    {
        Circle c(1, 2, 3);
        c.tasi(10, 0);                        // Shape'ten miras
        std::printf("  "); c.yaz(); std::printf("  alan=%.4f\n", c.alan());

        Shape *s = &c;                        // yukari donusum: kendiliginden
        Shape &r = c;
        std::printf("  s->yaz(): "); s->yaz(); std::printf("\n");     // statik tip Shape: Shape::yaz
        std::printf("  r.yaz():  "); r.yaz(); std::printf("\n");
        std::printf("  &c = %p, s = %p\n", (void *)&c, (void *)s);
        std::printf("yikilis:\n");
    }
    std::printf("sizeof: Shape %zu, Circle %zu, Rect %zu, Square %zu\n",
                sizeof(Shape), sizeof(Circle), sizeof(Rect), sizeof(Square));
    Square q(0, 0, 4);
    std::printf("Square alan = %g (Rect::alan miras)\n", q.alan());
}
```

```
$ clang++ -std=c++20 -Wall -O2 kalitim.cpp -o k && ./k
kurulus:
  Shape(1, 2)
  Circle(r=3)
  Circle @ (11, 2) r=3  alan=28.2743
  s->yaz(): Shape @ (11, 2)
  r.yaz():  Shape @ (11, 2)
  &c = 0x16bbaa060, s = 0x16bbaa060
yikilis:
  ~Circle
  ~Shape
sizeof: Shape 16, Circle 24, Rect 32, Square 32
  Shape(0, 0)
Square alan = 16 (Rect::alan miras)
  ~Shape
```

`class Circle : public Shape`, "her Circle bir Shape'tir" demek. Circle, Shape'in bütün üyelerini (veri ve fonksiyon) **miras alıyor**: `c.tasi(10, 0)`, Circle'da tanımlı olmadığı halde çalışıyor. Square de Rect'in `alan`'ını miras alıyor ve kendi kodu yalnızca bir kurucu.

### Kurulum ve yıkım sırası

Circle'ın kurucusu, temeli başlatma listesinin **ilk** elemanı gibi kuruyor: `: Shape(x, y), r_(r)`. Sıra her zaman aynı, Ders 13.5'teki üye kuralının genişlemesi:

1. Temel sınıflar (bildirim sırasıyla),
2. Üyeler (bildirim sırasıyla),
3. Kurucunun gövdesi.

Yıkım bunun tam tersi: önce `~Circle`'ın gövdesi, sonra üyeler, sonra `~Shape`. Çıktıda `Shape(1, 2)` → `Circle(r=3)` ve `~Circle` → `~Shape`. Mantığı Ders 13.2'deki C kodunda gördüğümüzle aynı: türetilmiş kısım temele dayanabilir (`Circle::yaz` `x_`'i okuyor), dolayısıyla temel önce var olmalı ve en son gitmeli.

Kurucunun derlenmiş hali:

```cpp
struct Shape { double x, y; Shape(double a, double b); };
struct Circle : Shape { double r; Circle(double a, double b, double c); };
Circle::Circle(double a, double b, double c) : Shape(a, b), r(c) {}
```

```
$ clang++ -std=c++20 -O2 -S kurucu_asm.cpp -o -
__ZN6CircleC2Eddd:
	stp	d9, d8, [sp, #-32]!
	stp	x29, x30, [sp, #16]
	add	x29, sp, #16
	mov.16b	v8, v2                  ; c'yi (r) cagri boyunca sakla
	bl	__ZN5ShapeC2Edd             ; Shape::Shape(this, a, b): x0 = this, d0 = a, d1 = b
	str	d8, [x0, #16]               ; this->r = c   (temelden sonraki ilk bayt: 16)
	ldp	x29, x30, [sp, #16]
	ldp	d9, d8, [sp], #32
	ret
__ZN6CircleC1Eddd:
	... (ayni govde)
```

`this` olduğu gibi Shape'in kurucusuna geçiyor: temel parça, nesnenin **başında**. Ardından `r`, 16. bayta yazılıyor. Ders 13.2'deki `shape_baslat(&c->temel, ...); c->r = r;` ile aynı iş. (Apple'ın arm64 ABI'sinde kurucular `this`'i `x0`'da geri döndürüyor; bu yüzden çağrıdan sonra `x0`'ı yeniden yüklemeye gerek yok.) Ders 13.5'te sözünü ettiğimiz `C1` ve `C2` burada ikisi de görünüyor: `C1` "tam nesne" kurucusu, `C2` "temel nesne" kurucusu. Sanal kalıtım olmadıkça (Ders 13.12) aynı kodu taşıyorlar ve Circle, Shape'i kurarken onun `C2` sürümünü çağırıyor.

---

## 2. Bellek düzeni

Clang, bir sınıfın bellekteki düzenini yazdırabiliyor:

```
$ clang++ -std=c++20 -Xclang -fdump-record-layouts -fsyntax-only kalitim.cpp
         0 | class Square
         0 |   class Rect (base)
         0 |     class Shape (base)
         0 |       double x_
         8 |       double y_
        16 |     double w_
        24 |     double h_
           | [sizeof=32, dsize=32, align=8,
           |  nvsize=32, nvalign=8]
```

Ders 13.2'nin çizimiyle aynı: Square'in içinde bir Rect, onun içinde bir Shape, hepsi 0. bayttan başlıyor. Türetilmiş sınıf, temelin düzenine **dokunmadan** sonuna ekliyor. Bu yüzden:

- **Yukarı dönüşüm ücretsiz.** `Shape *s = &c;` hiçbir komut üretmiyor: `&c` ve `s` aynı adres (çıktıda `0x16bbaa060` ikisi de). Kalıtım tek ve sanal değilken temel parçanın uzaklığı hep 0.
- **Shape 16 bayt**, C sürümünde 24'tü. Fark `vt` pointer'ı: bu sınıfların henüz hiçbir sanal fonksiyonu yok, dolayısıyla tabloya da ihtiyaçları yok. C++'ta **kullanmadığın şeye ödemezsin** (zero-overhead principle). Ders 13.10'da `virtual` eklediğimiz anda 8 bayt geri gelecek.

---

## 3. Erişim: `protected`

Shape'in alanları `protected`. Üç erişim düzeyi şöyle:

```cpp
class Temel { protected: int gizli = 1; private: int ozel = 2; };
class Turev : public Temel {
public:
    int a() { return gizli; }       // tamam
    int b() { return ozel; }        // private: turetilmis de goremez
};
int c(Temel &t) { return t.gizli; } // disaridan protected
```

```
$ clang++ -std=c++20 -c korumali.cpp
korumali.cpp:5:22: error: 'ozel' is a private member of 'Temel'
korumali.cpp:7:28: error: 'gizli' is a protected member of 'Temel'
```

| | sınıfın kendisi | türetilmiş sınıf | dışarısı |
| --- | --- | --- | --- |
| `public` | evet | evet | evet |
| `protected` | evet | evet | hayır |
| `private` | evet | **hayır** | hayır |

`private` türetilmiş sınıfa da kapalı. Bu, Ders 13.1'deki değişmez fikrinin sonucu: temel sınıfın değişmezini korumak temelin işi, ve türetilmiş sınıflar onu bozamamalı. `protected` veri ise bu korumayı **bütün türetilmiş sınıflara** açıyor, ki onların sayısı sınırsız. Pratikte `protected` en çok fonksiyonlar için kullanılıyor (türetilmişlere yardımcı arayüz), veri için dikkatli olmak gerekiyor. Bu derste `x_` ve `y_`'yi örnek kısa olsun diye `protected` yaptık.

`class Circle : public Shape`'deki `public` da bir erişim belirteci: miras alınan üyelerin dışarıdan nasıl görüneceğini söylüyor. `public` kalıtım "is-a" (bir türüdür) ilişkisi demek ve neredeyse her zaman istenen bu. `private` kalıtım (`class Yigin : private std::vector<int>`) temelin üyelerini türetilmişin içinde private yapıyor ve "is-a" değil, "is-implemented-in-terms-of" (onunla gerçekleştirilmiş) anlamına geliyor: bir `Yigin *`, `std::vector<int> *`'a dışarıdan dönüştürülemiyor. Çoğu zaman bunun yerine bir **üye** tutmak daha açık.

---

## 4. Sanal olmayan fonksiyonlar: statik tip

Çıktının en önemli satırları şunlar:

```
  Circle @ (11, 2) r=3  alan=28.2743      <- c.yaz()
  s->yaz(): Shape @ (11, 2)               <- Shape *s = &c; s->yaz()
  r.yaz():  Shape @ (11, 2)               <- Shape &r = c;  r.yaz()
```

Üç çağrı da **aynı nesne** üzerinde, ama `s` ve `r` üzerinden yapılanlar Shape'in `yaz`'ını çağırdı. Neden? Derleyici, sanal olmayan bir fonksiyonu **ifadenin statik tipine** bakarak seçiyor: `s`'nin tipi `Shape *`, o halde `s->yaz()` `Shape::yaz`. Nesnenin gerçekte bir Circle olduğunu derleme zamanında bilmiyor ve bilmeye çalışmıyor. Seçim Ders 13.3'teki aşırı yükleme gibi derleme zamanında, ve çağrı doğrudan bir `bl __ZNK5Shape3yazEv`.

`Circle::yaz`, `Shape::yaz`'ı **ezmiyor** (override), yalnızca **gizliyor** (hide): aynı adlı yeni bir fonksiyon. Ders 13.2'deki C kodunda bunun karşılığı, Circle için tabloya koyulmamış, adı tesadüfen benzer bir fonksiyon. Ders 13.2'deki `toplam_alan`'ı burada yazamayız: bir `Shape *` dizisinden alanı soracak bir `alan` fonksiyonu Shape'te yok, ve olsaydı da Shape'inki çağrılırdı. Doğru fonksiyonu **nesnenin dinamik tipine** göre seçmek `virtual`'ın işi.

### İsim gizleme

Gizleme, aşırı yüklemeyle birleşince sürpriz yapıyor:

```cpp
// dilim.cpp: dilimleme, isim gizleme, protected
#include <cstdio>
struct Hayvan {
    const char *ad = "hayvan";
    void ses() const { std::printf("%s: ...\n", ad); }
    void ses(int n) const { for (int i = 0; i < n; i++) ses(); }
};
struct Kedi : Hayvan {
    int can = 9;
    Kedi() { ad = "kedi"; }
    void ses() const { std::printf("%s: miyav (%d can)\n", ad, can); }
};
void dinle(Hayvan h) { h.ses(); }                 // degerle: dilimlenir
int main() {
    Kedi k;
    Hayvan h = k;                                 // yalnizca Hayvan parcasi kopyalanir
    std::printf("sizeof(Kedi)=%zu, sizeof(Hayvan)=%zu\n", sizeof(Kedi), sizeof(Hayvan));
    h.ses();
    dinle(k);
    k.ses();
    k.Hayvan::ses(2);                             // gizlenen asiri yuklemeye nitelikli erisim
}
```

Kedi, `ses()`'i yeniden tanımladı. Peki `k.ses(3)`?

```
$ clang++ -std=c++20 -c gizle.cpp          # void f(Kedi &k) { k.ses(3); }
gizle.cpp:2:20: error: too many arguments to function call, expected 0, have 1; did you mean 'Hayvan::ses'?
```

Derleyici `ses` adını önce Kedi'nin kapsamında arıyor, **bulduğu anda** aramayı durduruyor ve Hayvan'daki `ses(int)`'e hiç bakmıyor. Türetilmiş sınıfta bir adı tanımlamak, temeldeki **bütün** aşırı yüklemelerini gizliyor. İki çözüm: çağrıda `k.Hayvan::ses(2)` diye nitelemek, ya da Kedi'nin içine `using Hayvan::ses;` yazıp temelin aşırı yüklemelerini görünür yapmak. Clang'ın mesajı da ilk çözümü öneriyor.

---

## 5. Dilimleme

```
$ clang++ -std=c++20 dilim.cpp -o dilim && ./dilim
sizeof(Kedi)=16, sizeof(Hayvan)=8
kedi: ...
kedi: ...
kedi: miyav (9 can)
kedi: ...
kedi: ...
```

`Hayvan h = k;` bir Kedi'yi bir Hayvan'a kopyalıyor. `h` 8 baytlık bir Hayvan: içine yalnızca Kedi'nin **Hayvan parçası** sığıyor ve `can` kesilip atılıyor. Buna **dilimleme** (slicing) deniyor (Ders 13.6, Alıştırma 4). `h.ses()` Hayvan'ınki, çünkü `h` gerçekten bir Hayvan: ne `can` alanı var, ne de bir Kedi olduğunu hatırlıyor. `ad` hâlâ "kedi", çünkü bu alan Hayvan'ın bir parçasıydı ve kopyalandı.

`dinle(k)` aynı şeyi gizlice yapıyor: parametre **değerle** bir Hayvan, ve argüman ona dilimlenerek kopyalanıyor.

Dilimleme bir hata değil, kuralların doğal sonucu: bir değişken tek bir tipte ve tek bir boyutta. Ama çok biçimli kullanımın (Ders 13.10) önünde duran engel: Shape'lerden oluşan bir `std::vector<Shape>`'e Circle koyarsan Circle'lar kesilir. Çok biçimli nesneler bu yüzden her zaman **pointer ya da referansla** tutuluyor: `std::vector<Shape *>`, `std::vector<std::unique_ptr<Shape>>` (Ders 13.24). Ders 13.2'deki C kodunun da `Shape *s[]` dizisi kullanması bu yüzdendi.

---

## Alıştırmalar

**1** – `Square`'e kendi `yaz()`'ını ekle. `Square q(...); Rect &r = q; r.yaz();` ne yazdırır? Hangisi çağrılır, `Rect::yaz` mı `Shape::yaz` mı (Rect'te `yaz` yok)? Neden?

**2** – Kurucusu olmayan bir temel sınıftan türetilmiş bir sınıf, temelin kurucusunu çağırmadan derlenebilir mi? Temelin yalnızca `Shape(double, double)` kurucusu varsa, türetilmiş kurucuda `: Shape(x, y)` yazmayı unutursak hata mesajı ne der?

**3** – `-fdump-record-layouts` ile şu sınıfın düzenini yazdır ve dolguyu (padding) bul: `struct A { char c; }; struct B : A { int i; }; struct C : B { char d; };`. `sizeof(C)` ne? Temelin sonundaki dolgu türetilmiş sınıfın alanları için kullanılabiliyor mu? (`dsize` ve `nvsize` sütunlarına bak.)

**4** – Boş bir temel sınıf (`struct Bos {}; struct T : Bos { int x; };`) türetilmiş nesnenin boyutuna ne ekler? `sizeof(Bos)` neden 1? Buna "boş temel optimizasyonu" (EBO) deniyor; Ders 13.24'teki `unique_ptr` silicisini nasıl ücretsiz tutuyor?

**5** – Ders 13.2'deki `Square SQUARE_VT` tablosu, Rect'in `alan`'ını "miras" alıyordu. C++ sürümünde `q.alan()` hangi makine kodunu üretir: bir dolaylı çağrı mı, doğrudan çağrı mı, satır içi bir çarpma mı? `-S` ile doğrula.

<details>
<summary>Cevaplar</summary>

**1** – `Shape::yaz`. `r`'nin statik tipi `Rect &`. Derleyici `yaz`'ı Rect'in kapsamında arıyor, bulamıyor, temeli Shape'e çıkıp orada buluyor. Square'in kendi `yaz`'ı statik tip Rect olduğu için hiç düşünülmüyor.

**2** – Temelin varsayılan kurucusu varsa evet: başlatma listesinde yazılmayan temel, varsayılan kurucusuyla kuruluyor. Yoksa: "constructor for 'Circle' must explicitly initialize the base class 'Shape' which does not have a default constructor".

**3** – Itanium ABI'de `A` 1 bayt; `B`'de `i` 4'e hizalı, yani 1–3 dolgu ve `sizeof(B) = 8`; `C`'de `d` 8. baytta ve `sizeof(C) = 12`. Burada temelin sonunda dolgu yok. Ama temelin kendi sonundaki dolgu "POD olmayan" (örneğin kurucusu olan) tiplerde türetilmiş alanlar için yeniden kullanılabiliyor: `nvsize` ile `sizeof` arasındaki fark bu yeniden kullanılabilir kısmı gösteriyor. C uyumlu "standart düzen" tiplerinde bu yapılmıyor.

**4** – Hiçbir şey: `sizeof(T) == sizeof(int)`. Tek başına bir `Bos` nesnesinin boyutu 1, çünkü iki farklı nesnenin aynı adreste olmaması gerekiyor (bir `Bos` dizisinin elemanları ayrı adreslere sahip olmalı). Ama **temel sınıf** olarak kullanıldığında bu kural gevşiyor ve boş temel sıfır bayt yer kaplıyor. `std::unique_ptr<T, Silici>`, durumu olmayan silici nesnesini bu yolla (ya da C++20'nin `[[no_unique_address]]` özniteliğiyle) saklıyor ve boyutu bir pointer kadar kalıyor.

**5** – `alan` sanal değil ve sınıf içinde tanımlı (inline): derleyici `w_ * h_`'yi doğrudan satır içine alıyor. Çağrı bile yok, bir `fmul`. C sürümündeki dolaylı çağrının tam tersi: miras alınan fonksiyon, türetilmiş sınıfın kendi fonksiyonu kadar ucuz.

</details>

---

## Kaynaklar

- Bjarne Stroustrup, *A Tour of C++* (3. baskı), Bölüm 5.5 ("Class Hierarchies").
- Stanley B. Lippman, *Inside the C++ Object Model*, Bölüm 3.4 ("Inheritance and the Data Member": kalıtımda bellek düzeni).
- Scott Meyers, *Effective C++* (3. baskı), Madde 32 ("Make sure public inheritance models is-a"), 33 ("Avoid hiding inherited names"), 38–39 (birleştirme ve private kalıtım).
- "Itanium C++ ABI", §2.4 ("Non-POD Class Types": `dsize`, `nvsize` ve temel sınıf yerleşimi).
- Apple, "Writing ARM64 code for Apple platforms" (kurucuların `this` döndürmesi dahil, AAPCS64'ten sapmalar).

**Sıradaki ders:** Sanal fonksiyonlar. `virtual` ile vtable ve vptr'nin geri gelişi, bellekteki yerleri, ve Ders 13.2'deki C tablosuyla satır satır, komut komut karşılaştırma.
