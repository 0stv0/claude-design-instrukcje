# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów podstrony
z listą produktów (sklep, katalog). Wybierz ten najbardziej
pasujący do danego stylu i liczby produktów i jego się trzymaj.
Nawigacja i footer są takie same jak na stronie głównej
(z dołączonego layoutu, jeśli jest).
Dobór produktów i ich opisów również jest po twojej stronie,
wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej podstrony.

# Wariant v1 - Filtry boczne
Po lewej panel filtrów (kategoria, cena, kolor, dostępność),
po prawej sortowanie i liczba wyników nad siatką produktów
w 3 kolumnach. Na dole przycisk „Pokaż więcej” albo
paginacja. Dla dużych katalogów.

```
---------------------------------
| Tytuł kategorii               |
|---------|---------------------|
| Filtry  | 24 wyniki  [Sortuj] |
| [ ] kat.| [p] [p] [p]         |
| [ ] cena| [p] [p] [p]         |
|         |  [Pokaż więcej]     |
---------------------------------
```

# Wariant v2 - Filtry u góry
Pasek z filtrami jako rozwijane listy albo przyciski
nad siatką produktów w 4 kolumnach. Dla małych
i średnich katalogów.

```
---------------------------------
| Tytuł kategorii               |
| [Kategoria v] [Cena v] [Sort] |
|-------------------------------|
| [p]   [p]   [p]   [p]         |
| [p]   [p]   [p]   [p]         |
|        [Pokaż więcej]         |
---------------------------------
```

# Wariant v3 - Kategorie i siatka
U góry kafelki kategorii ze zdjęciami, pod nimi
siatka produktów z wybranej kategorii. Dla sklepów
z kilkoma wyraźnymi kategoriami.

```
---------------------------------
| [kat. 1] [kat. 2] [kat. 3]    |
|-------------------------------|
| 18 wyników           [Sortuj] |
| [p]   [p]   [p]   [p]         |
| [p]   [p]   [p]   [p]         |
|                               |
---------------------------------
```

# Wariant v4 - Wyróżniony produkt
Pierwszy produkt (nowość albo bestseller) zajmuje
duże pole 2x2 w siatce, pozostałe produkty obok
i pod nim w zwykłym rozmiarze.

```
---------------------------------
| Tytuł kategorii      [Sortuj] |
| |-----------| [p]   [p]       |
| | wyróżniony| [p]   [p]       |
| |___________|                 |
| [p]   [p]   [p]   [p]         |
---------------------------------
```

# Wariant v5 - Lista
Produkty w wierszach: zdjęcie po lewej, nazwa, krótki opis
i najważniejsze parametry na środku, cena i przycisk
po prawej. Dla produktów technicznych, które się porównuje.

```
---------------------------------
| Tytuł kategorii      [Sortuj] |
| [zdj] Nazwa, parametry  cena  |
|-------------------------------|
| [zdj] Nazwa, parametry  cena  |
|-------------------------------|
| [zdj] Nazwa, parametry  cena  |
---------------------------------
```

# Wariant v6 - Lookbook
Duże zdjęcia produktów o różnych rozmiarach, ułożone
jak w magazynie, z minimalną ilością informacji (nazwa
i cena pod zdjęciem). Dla mody, wnętrz i produktów premium.

```
---------------------------------
| |------------| |-----|        |
| |  duże zdj. | | zdj |        |
| |____________| |_____|        |
| nazwa, cena    nazwa, cena    |
|       |-----| |------------|  |
---------------------------------
```

# Karta produktu w liście
1. Zdjęcie w jednych proporcjach dla wszystkich produktów
(1:1 albo 4:5)
2. Nazwa, cena, przy promocji stara cena przekreślona
3. Opcjonalnie: kolory jako kropki, badge („Nowość”, „-20%”)
4. Produkt niedostępny jest wyszarzony z etykietą
„Niedostępny”, nie znika z listy
5. Tylko prawdziwe produkty albo placeholdery z opisem

# Filtry i sortowanie
1. Filtry odpowiadają prawdziwym cechom produktów,
przy każdej opcji liczba wyników
2. Aktywne filtry widoczne jako przyciski z „x”
do usunięcia i przyciskiem „Wyczyść wszystko”
3. Sortowanie: popularność, cena rosnąco, cena malejąco,
nowości
4. Filtry i sortowanie zapisane w adresie URL
5. Brak wyników: komunikat i przycisk wyczyszczenia filtrów

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Drugie zdjęcie - po najechaniu zdjęcie zmienia się
na drugie ujęcie produktu
2. Szybki podgląd - przycisk na karcie otwiera modal
z wyborem wariantu i dodaniem do koszyka
3. Szybkie dodanie - przycisk „Dodaj do koszyka” pojawia się
na karcie po najechaniu
4. Wejście - karty pojawiają się po kolei, stagger 50ms

# Mobile i wydajność
1. Siatka w 2 kolumnach, v5 i v6 w jednej
2. Filtry otwierane w panelu od dołu ekranu z przyciskiem
„Pokaż wyniki (24)”
3. Pasek „Filtry” i „Sortuj” przypięty pod nawigacją
4. Zdjęcia w WebP z lazy loadingiem, poza pierwszym rzędem

# Dopasowanie do stylów
1. Flat - v2, v3
2. Modern - v1, v4
3. Clean - v1, v2
4. Abstract - v6
5. Neo-brutalism - v2, v4
6. Luxury - v4, v6
7. Playful - v2, v3
8. Tech - v1, v5

# Ustalenie
Wszystkie karty produktów wyglądają tak samo,
różnią się tylko treścią. Wyjątkiem jest wyróżniony
produkt w v4.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Podstrona: Lista produktów - Wybrany wariant, modyfikatory: lista"