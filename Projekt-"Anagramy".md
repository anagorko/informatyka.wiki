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

Rozwiązanie kwadratowe w pliku `kwa.cpp`, liniowo-logarytmiczne w pliku `log.cpp`.

Przydatne komendy:

* `time` - pomiar czasu wykonania
* `cat dict` - wyświetlenie zawartości pliku `dict`
* `head -n 1000 dict` - wyświetlenie 1000 pierwszych linii pliku `dict`
* `L | P` - posłanie wyjścia programu L do programu P
* `L > P` - posłanie wyjścia programu L do pliku P

Połączone w jedno: `time head -n 1000 | ./kwa > kwa1000.txt`.

## Optymalizacja wydajności

Napisz klasę reprezentującą napisy i zaimplementuj na niej `operator<` porównujący je po ich alfabetyzacjach.

```
class Slowo
{
public:
    Slowo(string);
    bool operator<(const Anagram&) const;
}

```

Napisz program, który sortuje napisy po alfabetyzacjach i grupuje je wg powtarzających się alfabetyzacji.

## Pierwsza aproksymacja

Napisz funkcję

```
  string alfa(string)
```

porządkującą litery napisu (według alfabetu).

Następnie napisz program wczytujący z konsoli napisy i grupujący napisy o tych samych alfabetyzacjach.
