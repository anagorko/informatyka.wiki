## 17 maja 2016

### Project Address Book

## 13 maja 2016

### Wyszukiwanie binarne

## 11 kwietnia 2016

### Operatory

### Konstruktor kopiujący, operator podstawienia

## 21 marca 2016

### Gra w klasy, czyli paradygmat programowania obiektowego

Materiały na slajdach (do uzyskania u prowadzącego) i w katalogu `punkt/`

Mechanizmy programowania obiektowego w C++ konieczne do tego, by specyfikować rozwiązania zadań maturalnych za pomocą interfejsów klas.

* Klasy i obiekty
    * Składowe obiektu
    * Metody dostępowe i ustawiające
    * Konstruktory
    * Klasa `vector`
* Operatory
    * Składnia infiksowa, deklaracja wewnątrz i na zewnątrz klasy
    * Operatory na strumieniach, klauzula `friend`
    * Operator podstawienia
* Kopiowanie obiektów
    * Konstruktor kopiujący
    * Referencje
    * Modyfikator `const`

#### Zmienne obiektu 

```c++

class Test {
  int x;

public:
  Test(int _x) : x(_x) {}

  int getX() {
    return x;
  }
};

int main()
{
  Test a(1), b(2);

  cout << a.getX() << endl;
  cout << b.getX() << endl;
}

```

## 7 marca 2016

### Algorytmy na liczbach całkowitych

1. Sprawdzanie, czy liczba jest liczbą pierwszą, doskonałą; rozkładanie liczby na czynniki pierwsze; 

    * Motywacja: [Encryption and HUGE numbers](https://youtu.be/M7kEpw1tn50)

    * Algorytm i jego złożoność

    * Zadania: [Liczby pierwsze](http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/lic/) ([wysyłanie rozwiązania](http://main2.edu.pl/c/konkurs-wstepu-do-programowania/submit/)), [Rozkład] (https://zadania.oig.edu.pl/OIG/stored_files/pdfPreview/4366155) (patrz email)

    * Dodatek: [RSA](https://pl.wikipedia.org/wiki/RSA_(kryptografia))

2. Reprezentacja liczb w dowolnym systemie pozycyjnym, w tym w dwójkowym i szesnastkowym; wydawanie reszty metodą zachłanną

    * [Dziesiętny na czwórkowy](https://zadania.oig.edu.pl/OIG/stored_files/download/11938465)

3. Iteracyjna i rekurencyjna realizacja algorytmu Euklidesa; 

    * Algorytm Euklidesa - implementacja rekurencyjna i iteracyjna

    * Zadanie: [największy wspólny dzielnik](http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/nwd/)

    * Zadanie z gwiazdką: [skoczki](http://www.oi.edu.pl/old/php/show.php?ac=p171100&module=show&file=zadania/oi12/sko)

4. Iteracyjne i rekurencyjne obliczanie wartości liczb Fibonacciego; 

    * Zadanie: [even Fibonacci numbers](https://projecteuler.net/problem=2)

### Rozkład na czynniki pierwsze i algorytm RSA

Małe twierdzenie Fermata

> Jeżeli p jest liczbą pierwszą, to p | (a^p) - a.

Dowód: dwumian Newtona i indukcja. Wykorzystujemy fakt, że jeżeli p jest liczbą pierwszą, to "p nad k"
  jest podzielne przez p dla 0 < k < p.

### Szukanie dzielników

Aby sprawdzić jakie są dzielniki liczby x należy sprawdzić liczby do pierwiastek(x),
bo jeśli x=ab to a<=pierwiastek(x) i b<=pierwiastek(x)
(jeśli zaś a>pierwiastek(x) i b>pierwiastek(x), to ab>x, czyli sprzeczność [piorun]).

* Zadanie LIC (liczby pierwsze)

### Pozycyjne układy liczenia: dwójkowy, szesnastkowy, ósemkowy, dziesiętny

0b 1011 – liczba 1011 w systemie binarnym
0x 1011 – liczba 1011 w systemie szesnastkowym (oprócz liczb 0,1...8,9 jeszcze A,B,C,D,E,F)
0 1011 – liczba 1011 w systemie ósemkowym
1011 – liczba 1011 w systemie dziesiętnym

Każda cyfra w systemie szesnastkowym zajmuje dokładnie cztery bity.

0		0000
1		0001
.		….
.		….
.		….
E		1110
F (=15)	1111

referowanie liczb w różnych systemach (szesnastkowym i binarnym)

Np.:
123=64+32+16+8+0+2+1
123 (10) = 1111011 (2)

#### Algorytm wydawania reszty w sklepie

> Notatka na boku: 123/10==12 (dzielenie w C++; nie wydaje ułamków)

%10->3
/10->12
%10->2
/10->1
%10->1
/10->0

123%2=1 123/2=61
61%2=1 61/2=30
30%2=0 30/2=15
15%2=1 15/2=7

	…

...1011		(ostatnie 4 cyfry liczby 123 w systemie binarnym)

## Zmienne

### Zmienne lokalne, stos

### Sterta

### Pamięć komputera, wskaźniki

## Budowa komputera

### Boot Up

### Procesor

### Pamięć