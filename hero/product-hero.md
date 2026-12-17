# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów
sekcji hero pokazującej interfejs produktu (aplikacji,
platformy, narzędzia). Wybierz ten najbardziej
pasujący do danego stylu i jego się trzymaj.
Jeśli dołączono kilka plików hero (np. 3D, wideo),
wybierz jeden rodzaj i jeden wariant.
Wygląd interfejsu również jest po twojej stronie,
wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej sekcji.

# Wariant v1 - Interfejs pod tekstem
Wycentrowany tytuł, opis i przyciski akcji. Pod nimi
duży widok interfejsu w ramce okna, przycięty dolną
krawędzią sekcji, żeby zachęcał do scrollowania.

```
---------------------------------
|             Title             |
|      Description  Actions     |
|   |-----------------------|   |
|   |  interfejs produktu   |   |
|   |   (ucięty krawędzią)  |   |
---------------------------------
```

# Wariant v2 - Urządzenie
Po lewej tytuł, opis i przyciski akcji. Po prawej
urządzenie (telefon, laptop, tablet) z interfejsem,
zależnie od tego, gdzie produkt działa.

```
---------------------------------
|                    |-----|    |
|   Title            |     |    |
|   Description      | UI  |    |
|   Actions          |     |    |
|                    |_____|    |
---------------------------------
```

# Wariant v3 - Demo
Po lewej tytuł, opis i przyciski akcji. Po prawej
działająca miniwersja interfejsu: można kliknąć,
przełączyć, wpisać tekst i zobaczyć reakcję.
Demo pokazuje jedną główną funkcję produktu.

```
---------------------------------
|   Title          |---------|  |
|   Description    | demo UI |  |
|   Actions        | (klikal-|  |
|                  |  ne)    |  |
|                  |_________|  |
---------------------------------
```

# Wariant v4 - Kod i podgląd
Dla narzędzi dla programistów. Wycentrowany tytuł,
pod nim edytor kodu po lewej i podgląd wyniku po prawej.
Kod sam się pisze albo zmienia, a podgląd aktualizuje się
na bieżąco. Przyciski akcji pod tytułem.

```
---------------------------------
|             Title             |
|   |-----------|-----------|   |
|   | kod       | podgląd   |   |
|   | (edytor)  | (wynik)   |   |
|   |___________|___________|   |
---------------------------------
```

# Wariant v5 - Rozłożony interfejs
Po lewej tytuł, opis i przyciski akcji. Po prawej
interfejs rozłożony na warstwy (tło, panele, okna,
powiadomienia) ustawione w perspektywie jedna nad drugą.
Każda warstwa może mieć krótką etykietę.

```
---------------------------------
|   Title          [warstwa 3]  |
|   Description   [warstwa 2]   |
|   Actions      [warstwa 1]    |
|              (perspektywa)    |
|                               |
---------------------------------
```

# Wariant v6 - Kroki
Wycentrowany tytuł, opis i przyciski. Pod nimi 3 karty
z fragmentami interfejsu pokazujące kolejne kroki
korzystania z produktu, połączone strzałkami.
Sekwencja odtwarza się automatycznie: aktywny krok
jest podświetlony, a w karcie dzieje się akcja.

```
---------------------------------
|             Title             |
|      Description  Actions     |
|  [krok 1] -> [krok 2] -> [3]  |
|   (sekwencja odtwarza się)    |
|                               |
---------------------------------
```

# Wariant v7 - Fragmenty wokół
Na środku widok interfejsu, wokół niego 3-4 pływające
fragmenty pokazujące funkcje (powiadomienie, wykres,
statystyka, karta). Tytuł nad interfejsem, przyciski
pod nim.

```
---------------------------------
|             Title             |
| [powiad.] |---------| [wykres]|
|           |interfejs|         |
| [stat.]   |_________| [karta] |
|            Actions            |
---------------------------------
```

# Interfejs
1. Interfejs zbudowany w HTML i CSS, nie jako obraz,
żeby był ostry na każdym ekranie
2. Wygląd interfejsu zgodny ze stylem strony
(kolory, zaokrąglenia, typografia)
3. Dane w interfejsie realistyczne i spójne (nazwy,
liczby, daty), bez lorem ipsum. Liczby przykładowe
oznaczone jako przykładowe, jeśli mogą zostać
odebrane jako prawdziwe.
4. Bez logotypów prawdziwych firm, których produkt
nie obsługuje
5. Ramka okna minimalna: pasek z nazwą, bez imitacji
konkretnego systemu operacyjnego

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Autodemo - w interfejsie odtwarza się scenariusz
(kursor klika, tekst się wpisuje), pętla 8-15s
2. Perspektywa - interfejs jest pochylony i przy scrollu
prostuje się do widoku z przodu
3. Hover - fragmenty interfejsu podświetlają się
przy najechaniu i pokazują podpis funkcji
4. Kursor - interfejs przechyla się lekko w stronę
kursora, max 6°

# Mobile i wydajność
1. Poniżej 768px interfejs pokazany w wersji mobilnej
albo przycięty do najważniejszego fragmentu,
v7 bez pływających fragmentów, v4 pokazuje tylko podgląd
2. Autodemo zatrzymuje się, gdy sekcja nie jest widoczna
3. Obrazy w interfejsie (awatary, miniatury) w WebP,
ładowane z lazy loadingiem
4. prefers-reduced-motion - interfejs statyczny
w stanie końcowym, bez autodemo i perspektywy

# Dopasowanie do stylów
1. Flat - v2, v6
2. Modern - v1, v5, v7
3. Clean - v1, v2
4. Abstract - v5
5. Neo-brutalism - v6, v7
6. Luxury - v2
7. Playful - v6, v7
8. Tech - v1, v3, v4

# Ustalenie
W przypadku kilku fragmentów interfejsu wszystkie powinny
być zróżnicowane, tzn. różne funkcje i różne przesłanie,
ale jeden spójny wygląd produktu.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Wariant sekcji hero: Produkt - Wybrany wariant, modyfikatory: lista"