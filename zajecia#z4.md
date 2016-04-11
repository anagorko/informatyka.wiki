# <a name="z4"></a> Pełna implementacja wielomianów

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