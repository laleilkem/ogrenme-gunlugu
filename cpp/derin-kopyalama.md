# C++ ile Sığ ve Derin Kopyalama (Shallow vs Deep Copy)

## Nerede karşılaştım?
BSM103 Programlamaya Giriş dersi kapsamında dinamik bellek (char*) kullanan bir C++ sınıfı yazarken nesneleri birbirine kopyaladığımda programın çökmesi sorunuyla karşılaştım.

## Ne öğrendim?
Bir sınıfın içinde işaretçi (pointer) kullanıldığında, derleyicinin varsayılan kopyalama işlemi yalnızca bellek adresini kopyalar; buna sığ kopyalama denir. İki nesne aynı bellek adresini gösterdiği için nesnelerden biri yok edildiğinde (destructor çalıştığında) bellek serbest bırakılır ve diğer nesne geçersiz bir adresi göstermeye başlar. Derin kopyalamada ise yeni nesne için ayrı bir bellek alanı ayrılır ve veriler tek tek bu yeni alana kopyalanır. Ayrıca atama operatöründe nesnenin kendisine atanması durumunu (self-assignment) kontrol etmek gerekir.

## Örnek
```cpp
class Metin {
private:
    char* veri;
    int uzunluk;
public:
    // Derin kopyalama yapan copy constructor
    Metin(const Metin& diger) {
        uzunluk = diger.uzunluk;
        veri = new char[uzunluk + 1];
        for (int i = 0; i <= uzunluk; i++) {
            veri[i] = diger.veri[i];
        }
    }

    ~Metin() {
        delete[] veri;
    }
};
```

## Kaynak
[cppreference.com - Copy constructors](https://en.cppreference.com/w/cpp/language/copy_constructor)
