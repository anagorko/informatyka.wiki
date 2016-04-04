## Zadanie

Zaimplementuj klasę reprezentującą wielomiany oraz następujące operacje na tej klasie.

```c++
class Polynomial
{
  vector<double> a;

  public:
    double getA(int n);
    void setA(int n, double v);

    // oraz konstruktory
};
```

1. Wypisywanie wielomianu na standardowym wyjściu.
 ```c++
   void Polynomial::print();
 ```

2. Obliczanie stopnia wielomianu.
 ```c++
   int Polynomial::deg();
 ```

3. Obliczanie wartości wielomianu dla argumentu a (za pomocą schematu Hornera).
 ```c++
   double Polynomial::value(double);
 ```

4. Dodawanie, odejmowanie, mnożenie wielomianów.
 ```c++
   Polynomial mult(Polynomial, Polynomial);
 ```

5. Dzielenie wielomianu z resztą.
 ```c++
   void div(Polynomial, Polynomial, Polynomial &, Polynomial &);
 ```

6. Znajdowanie wymiernych pierwiastków wielomianu o współczynnikach całkowitych.
 ```c++
   vector<double> Polynomial::rational_roots();
 ```

7. Znajdowanie największego wspólnego dzielnika dwóch wielomianów, za pomocą algorytmu Euklidesa (*).
 ```c++
    Polynomial gcd(Polynomial, Polynomial);
 ```
