# Anagramy

> kworami, markowi, maworki, rowkami, mokrawi, krowami, karmowi, workami, kramowi

## Treść zadania

Napisz program, który grupuje anagramy w danym zbiorze słów.

### Wejście

Na wejściu program dostaje ciąg słów (każde słowo w osobnej linii).

### Wyjście

Na wyjściu program powinien wypisać grupy anagramów, po jednej grupie w każdej linii.

## Wydajność

Porównaj szybkość działania dwóch omawianych algorytmów (kwadratowego i liniowo-logarytmicznego).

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
