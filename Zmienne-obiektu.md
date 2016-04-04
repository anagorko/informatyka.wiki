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
