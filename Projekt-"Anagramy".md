# Anagramy

> kworami, markowi, maworki, rowkami, mokrawi, krowami, karmowi, workami, kramowi

## Optymalizacja wydajności

Napisz klasę reprezentującą napisy i zaimplementuj na niej `operator<` porównujący je po ich sygnaturach.

```
class Anagram
{
public:
    Anagram(string);
    bool operator<(const Anagram&) const;
}

```

Napisz program, który sortuje napisy po sygnaturach i grupuje je wg powtarzających się sygnatur.

## Pierwsza aproksymacja

Napisz funkcję

```
  string sygnatura(string)
```

porządkującą litery napisu (według alfabetu).

Następnie napisz program wczytujący z konsoli napisy i grupujący napisy o tych samych sygnaturach.
