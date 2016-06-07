## Spis Treści

* [Pierwsze podejście](#pierwsze)
* [Drugie podejście](#drugie)
* [Pełna implementacja](#pelna)

## <a name="pelna"></a>Pełna implementacja

### Wersja podstawowa

```c++
class Polynomial
{
    vector<double> a;
    
public:
    Polynomial();
    double getA(int n) const;
    void setA(int n, double _a);    
    int deg() const;
    
    Polynomial& operator+=(const Polynomial &q);
    const Polynomial operator+(const Polynomial &q) const;

    Polynomial& operator-=(const Polynomial &q);
    const Polynomial operator-(const Polynomial &q) const;

    Polynomial& operator*=(const Polynomial &q);
    const Polynomial operator*(const Polynomial &q) const;

    bool operator==(const Polynomial &q) const;    
    bool operator!=(const Polynomial &q) const;

    double v(double x) const;
    
    friend ostream& operator<<(ostream&, const Polynomial&);
        
    vector<double> rationalRoots() const;
};

void div(const Polynomial &W, const Polynomial &P, Polynomial &Q, Polynomial &R);
```

### Wersja z gwiazdką

Dodatkowa implementacja poniższych funkcji.

```c++
double Polynomial::findRoot(double, double, double);
const Polynomial Polynomial::differential() const;    
vector<double> Polynomial::realRoots(double) const;

const Polynomial gcd(const Polynomial &, const Polynomial &);
```

### Testy

```c++
    Polynomial p = { 1, 3, 0, 0, 2, 1 };
    Polynomial w = Polynomial({2, 1}) * Polynomial({-1, 1});

    Polynomial q, r; 
    
    div(p, w, q, r);

    cout << "After dividing " << p << " by " << w << " we obtain" << endl;
    cout << "  " << p << " = (" << q << ") * (" << w << ") + " << r << endl;
```

Wynik działania
>After dividing x^5 + 2x^4 + 3x + 1 by x^2 + x - 2 we obtain
>
>  x^5 + 2x^4 + 3x + 1 = (x^3 + x^2 + x + 1) * (x^2 + x - 2) + 4x + 3

## <a name="drugie"></a>Drugie podejście

* [operatory](http://courses.cms.caltech.edu/cs11/material/cpp/donnie/cpp-ops.html)
* kopiowanie obiektów; konstruktor kopiujący i operator podstawienia
* przekazywanie wartości przez referencje
* modyfikator const
* strumienie
* (*) numeryczne wyznaczanie pierwiastków wielomianu: algorytm bisekcji; pochodne

```c++
class Rational
{
    int p, q;
    
public:
    Rational(int _p, int _q) {
        p = _p; q = _q;
    }
    
    Rational operator+(Rational r) {
        return Rational(p * r.q + q * r.p, q * r.q);
    }
    
    friend ostream& operator<<(ostream &, const Rational &);
};

ostream& operator<<(ostream & os, const Rational & l)
{
    return os << l.p << "/" << l.q;
}

int main()
{
    Rational a(1,2), b(1,3);
    
    cout << a << " + " << b << " == " << a + b << endl;
    
    return 0;
}
```

## <a name="pierwsze"></a>Pierwsze podejście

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