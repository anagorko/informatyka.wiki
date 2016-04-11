## Projekt Wielomiany

```c++
class Polynomial
{
    vector<double> a;
    
    double findRoot(double, double, double);
    
public:
    Polynomial();
    Polynomial(initializer_list<double>);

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
        
    const Polynomial differential() const;
    
    vector<double> rationalRoots() const;
    vector<double> realRoots(double) const;
};

void div(const Polynomial &W, const Polynomial &P, Polynomial &Q, Polynomial &R);
const Polynomial gcd(const Polynomial &, const Polynomial &);
```
