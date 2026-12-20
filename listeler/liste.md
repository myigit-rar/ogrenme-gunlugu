# Öğrendiğim Şeyler.

## Nerede karşılaştım?

Sinan Hocanın Reposunda gezerken öğrendiğim şeyler.

## Ne öğrendim?

Kurucu fonksiyona parametre göndermeyi.

## Örnek
```
#include <iostream>
#include <string>
#include <windows.h>
using namespace std;

class Araba
{
private:
    string marka;
    int hiz;

public:
    // Kurucu fonksiyon da diğer fonksiyonlar gibi parametre alabilir.
    Araba(string m, int h)
    {
        marka = m;
        hiz = h;
    }

    void hiziGoster()
    {
        cout << marka << ": " << hiz << endl;
    }
};

int main(int argc, char** argv)
{
    SetConsoleCP(CP_UTF8);
    SetConsoleOutputCP(CP_UTF8);

    // Kurucuya gönderilecek değerler nesne adından sonra parantez içinde yazılır.
    Araba ford("Ford", 0);
    ford.hiziGoster(); // Ford: 0

    Araba toyota("Toyota", 10);
    toyota.hiziGoster(); // Toyota: 10

    return 0;
}
```
## Kaynak
https://github.com/sinanilyas/cpp/blob/master/Windows/28%20nesneye%20dayali%20programlama/18_kurucu_fonksiyona_parametre_gonderme.cpp
