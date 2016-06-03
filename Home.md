### 3 czerwca 2016

* Analiza programu. Uzupełnienie: [allegro primitives](https://www.allegro.cc/manual/5/primitives.html)

```c++
#include<iostream>
using namespace std;

#include <allegro5/allegro.h>
#include <allegro5/allegro_primitives.h>
#include <math.h>

const int w = 800;
const int h = 600;

const double a = -3.14;
const double b = 3.14;

double sup, inf, v[w];

double f(double x)
{
    return sin(x);
}

int zero_x()
{
    return w * (0 - a) / (b - a);
}

int zero_y()
{
    return h * (0 - inf) / (sup - inf);
}


void calculate()
{
    sup = -1000000;
    inf = 1000000;
    
    for (int i = 0; i < w; i++) {
        v[i] = f( a + ((b - a) * i) / w );
        
        if (v[i] > sup) { sup = v[i]; }
        if (v[i] < inf) { inf = v[i]; }
    }
    
    cout << "sup = " << sup << endl;
    cout << "inf = " << inf << endl;
}

int main(int argc, char** argv)
{
    ALLEGRO_DISPLAY       *display = NULL;
 
    al_init();
    al_init_primitives_addon();

    al_set_new_display_option(ALLEGRO_SAMPLE_BUFFERS, 1, ALLEGRO_SUGGEST);
    al_set_new_display_option(ALLEGRO_SAMPLES, 8, ALLEGRO_SUGGEST);
 
    display = al_create_display(w, h);

    calculate();
    
    al_clear_to_color(al_map_rgb(0,0,0));     
    al_draw_line(0, zero_y(), w, zero_y(), al_map_rgb(255,255,255), 2);
    al_draw_line(zero_x(),0, zero_x(), h, al_map_rgb(255,255,255), 2);

    for (int i = 0; i < w; i++) {
        al_draw_pixel(i, h - (v[i] / (sup - inf) * h + zero_y()), al_map_rgb(255,255,255));
    }
    
    al_flip_display();
    
    al_rest(3);
    al_destroy_display(display);    

    return 0;
}
```

### Do domu

* Zadanie [Iteracje - smok Heighwaya](http://www.cke.edu.pl/images/_EGZAMIN_MATURALNY_OD_2015/Arkusze_egzaminacyjne/2009/informatyka/PR_2.pdf).
  Dla ciekawych polecam: [artykuł z Delty](http://www.deltami.edu.pl/temat/matematyka/zastosowania/2011/06/26/Uklady_iterowanych_przeksztalcen/), [fractal art](https://www.google.com/search?site=&tbm=isch&source=hp&biw=1280&bih=625&q=fractal+art&oq=fractal+art&gs_l=img.3..0j0i30l9.620.1728.0.1808.11.10.0.1.1.0.85.619.10.10.0....0...1ac.1.64.img..0.11.621.o8TV-D3in_c), [Mandelbulb](https://youtu.be/xO5fXGqeM5c).

### 24 maja 2016

* Omówienie problemów związanych z projektem Simple Addressbook
* Pisanie plików Makefile - podstawy
* Flagi, operacje na bitach
* [Wyjątki, konstrukcja try {} catch {}, instrukcja throw](https://pl.wikibooks.org/wiki/C%2B%2B/Obsługa_wyjątków)
* Asercje

#### Do domu (termin: 30 maja, godz. 23:59)

* Zadanie [ciekawe napisy](https://github.com/anagorko/informatyka/wiki/Ciekawe-napisy)

## Lista zadań

* [[Projekt Wielomiany|Projekt-Wielomiany]] (waga 3). Za zrobienie wersji z gwiazdką można dostać szóstkę.
* [Implementacja metod klasy Point](https://github.com/anagorko/informatyka/blob/master/punkt/punkt3d.cpp) (waga 1)
* [Zagadka Nicolo Tartaglii](http://main2.edu.pl/c/konkurs-podstaw-algorytmiki/p/tar/) (waga 1)
* [Akcelerator](http://main2.edu.pl/c/konkurs-podstaw-algorytmiki/p/akc/) (waga 1)