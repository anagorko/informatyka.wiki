#### Projekt "Simple Address Book"

  Napisz aplikację służącą do zapamiętywania, wyszukiwania i aktualizacji danych adresowych - czyli książkę adresową.

#### Use cases

  Aplikacja powinna pozwalać na wykonanie następujących czynności.

1. Otwarcie wcześniej utworzonej książki adresowej, dając możliwość przechowywania kilku różnych książek.
2. Przegląd zapisanych adresów, z możliwością sortowania ich po imieniu czy nazwisku.
3. Dodawanie nowych wpisów.
4. Modyfikację istniejących wpisów.
5. Kasowanie istniejących wpisów.

#### Specyfikacja

  Będzie to aplikacja obsługiwana z konsoli. Parametry polecenia do wykonania będzie pobierać z konsoli lub z [linii komend](http://c-for-dummies.com/blog/?p=630) ([linia komend w Windows](http://www.bleepingcomputer.com/tutorials/windows-command-prompt-introduction/)). Książkę adresową będzie przechowywać w pliku ([czytanie i zapis z pliku](http://www.cprogramming.com/tutorial/lesson10.html)). Nazwa pliku z wpisami jest jednym z parametrów wykonywanych poleceń.

  Każdy wpis w książce powinien zawierać pola "name", "surname", "email", "phone" (wypełnienie ich nie jest obowiązkowe). Można dodać pole "id" - identyfikator wpisu. Może ono być pomocne np. jako argument podawany przy usuwaniu wpisów z książki.

  Przykładowe polecenia.

1. `list` - wyświetla zawartość książki adresowej; dodanie `sort name` powoduje sortowanie wyświetlanych wpisów z książki po imionach.

2. `add` - dodaje nowy wpis do książki.

3. `modify <id>` - modyfikuje wpis o identyfikatorze <id>

4. `delete <id>` - usuwa wpis o identyfikatorze <id>

#### Projekt

  Zacznij od zaprojektowania klas i ich interfejsów.

  W mojej implementacji utworzyłem klasy

1. Person - obiekty reprezentują pojedyncze wpisy do książki. Klasa implementuje operatory << i >>, wykorzystywane do zapisu i odczytu rekordów.

2. Addressbook - reprezentuje książkę adresową. Zawiera obiekt z klasy `vector<Person>` przechowujący wpisy. Implementuje metody `read(nazwa pliku)` i `write(nazwa pliku)`, oraz metody pozwalające na odszukanie/modyfikację/usunięcie wpisu.

3. UI - klasa implementująca interfejs użytkownika; zawiera np. metodę tworzącą obiekt Person na podstawie odpowiedzi udzielonych przez użytkownika na zadane pytania (oczywiście z wykorzystaniem konsoli).

#### Technikalia

* Zapisywanie do pliku

```c++
    vector<Person> bk;

    void write(string bookname) {
        ofstream bookfile;
        
        bookfile.open(bookname, ios::trunc);
        
        for (Person& p: bk) {
            bookfile << p;
        }
        
        bookfile.close();
    }
```

* Sortowanie (wymaga kompilacji w standardzie C++11)

```c++
    vector<Person> v = book.getPersons();
    sort(begin(v), end(v), [] (const Person& lhs, const Person& rhs) { return lhs.getName() < rhs.getName(); });
```

* Odczytywanie argumentów z linii komend

```c++
int main(int argc, char* argv[])
{
    UI iface;

    if (argc == 1 || (argc > 1 && string(argv[1]) == "help")) {
        iface.help(); 
        return 0;
    }
```

#### Przykładowa sesja z programem

> $ g++ --std=c++11 addressbook.cpp -o abook

> $ ./abook ex

```
Simple Address Book 1.0

Opening a new address book 'ex'.

Contents:
```

> $ ./abook ex add

```
Simple Address Book 1.0

Opening a new address book 'ex'.

Enter contact information: 
Name: Andrzej
Surname: Nagórko
Email: -
Phone: -
```

> $ ./abook ex add

```
Simple Address Book 1.0

Read 1 book entries.

Enter contact information: 
Name: Monika
Surname: Nagórko
Email: -
Phone: -
```

> $ ./abook ex add

```
Simple Address Book 1.0

Read 2 book entries.

Enter contact information: 
Name: Franciszek 
Surname: Nagórko
Email: -
Phone: -
```

> $ ./abook ex

```
Simple Address Book 1.0

Read 3 book entries.

Contents:

1 Andrzej Nagórko - -
2 Monika Nagórko - -
3 Franciszek Nagórko - -
```

> $ ./abook ex sort name

```
Simple Address Book 1.0

Read 3 book entries.

Contents:

1 Andrzej Nagórko - -
3 Franciszek Nagórko - -
2 Monika Nagórko - -
```

> $ ./abook ex modify 1

```
Simple Address Book 1.0

Read 3 book entries.

Found address book entry: 1 Andrzej Nagórko - -

Enter updated contact information: 
Name: Andrzej
Surname: Nagórko
Email: amn@...
Phone: -
```

> $ ./abook ex

```
Simple Address Book 1.0

Read 3 book entries.

Contents:

1 Andrzej Nagórko amn@... -
2 Monika Nagórko - -
3 Franciszek Nagórko - -
```

> $ ./abook ex delete 1

```
Simple Address Book 1.0

Read 3 book entries.

Removing address book entry: 1 Andrzej Nagórko amn@... -
```

> $ ./abook ex

```
Simple Address Book 1.0

Read 2 book entries.

Contents:

2 Monika Nagórko - -
3 Franciszek Nagórko - -
```
