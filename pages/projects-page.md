# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów podstrony
z listą projektów albo realizacji (portfolio, agencja,
firma usługowa). Wybierz ten najbardziej pasujący
do danego stylu i liczby projektów i jego się trzymaj.
Nawigacja i footer są takie same jak na stronie głównej
(z dołączonego layoutu, jeśli jest).
Opisy projektów również są po twojej stronie,
wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej podstrony.

# Wariant v1 - Siatka
Nagłówek i krótki opis, pod nim siatka kart projektów
w 2-3 kolumnach: obraz, nazwa, kategoria, rok.

```
---------------------------------
| Projekty                      |
| krótki opis                   |
| |-------| |-------| |-------| |
| |  obraz| |  obraz| |  obraz| |
| nazwa     nazwa     nazwa     |
---------------------------------
```

# Wariant v2 - Duże karty
Projekty jako duże karty na całą szerokość contentu,
jedna pod drugą. Obraz na przemian po lewej i po prawej,
obok nazwa, opis w 2 zdaniach i wynik.

```
---------------------------------
| Projekty                      |
| |---------|  Nazwa, opis,     |
| |  obraz  |  wynik  ->        |
|  Nazwa, opis,   |---------|   |
|  wynik  ->      |  obraz  |   |
---------------------------------
```

# Wariant v3 - Lista z podglądem
Projekty jako wiersze: nazwa, kategoria, rok.
Po najechaniu na wiersz obraz projektu pojawia się
przy kursorze.

```
---------------------------------
| Projekty                      |
| Nazwa projektu   web    2025  |
|-------------------------------|
| Nazwa projektu   app  [obraz] |
|-------------------------------|
| Nazwa projektu   brand  2023  |
---------------------------------
```

# Wariant v4 - Masonry
Obrazy projektów o różnych wysokościach ułożone
w kolumnach bez pustych miejsc. Nazwa i kategoria
pojawiają się po najechaniu.

```
---------------------------------
| Projekty                      |
| |-----| |-----| |-----|       |
| |     | |_____| |     |       |
| |_____| |-----| |_____|       |
| |-----| |     | |-----|       |
---------------------------------
```

# Wariant v5 - Filtry kategorii
Nad siatką przyciski kategorii (np. Wszystkie, Web,
Mobile, Branding). Wybór kategorii płynnie przestawia
siatkę, ukrywając niepasujące projekty.

```
---------------------------------
| Projekty                      |
| [Wszystkie] [Web] [Mobile]    |
| |-------| |-------| |-------| |
| |  obraz| |  obraz| |  obraz| |
| nazwa     nazwa     nazwa     |
---------------------------------
```

# Wariant v6 - Przewijanie poziome
Sekcja przypięta (sticky), a przy scrollu w dół projekty
przesuwają się w poziomie jak taśma. Po ostatnim projekcie
strona przewija się dalej normalnie.

```
---------------------------------
| Projekty                      |
| |-------| |-------| |-------|-|
| | proj. | | proj. | | proj. | |
| |_______| |_______| |_______|-|
|        <- przewijanie ->      |
---------------------------------
```

# Projekty
1. Tylko prawdziwe projekty, publikowane za zgodą klienta.
Brakujące jako placeholdery z opisem.
2. Każdy projekt: obraz albo mockup, nazwa, klient,
kategoria, rok, rola, technologie
3. Wynik (liczba, efekt), jeśli jest znany
4. Każdy projekt prowadzi do case study albo zewnętrznego
linku (strona, repozytorium)
5. Obrazy w jednym stylu i jednych proporcjach (poza v4)

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Hover - obraz lekko się przybliża i pokazuje krótki opis
2. Podgląd przy kursorze - obraz podąża za kursorem (v3)
3. Przestawianie - płynna animacja siatki przy zmianie
filtra (v5)
4. Wejście - karty pojawiają się po kolei, stagger 80ms

# Mobile i wydajność
1. Siatka w jednej kolumnie, v3 pokazuje miniaturę
obok nazwy, v6 zamienia się w listę pionową
2. Przyciski kategorii przewijane w poziomie
3. Obrazy w WebP z lazy loadingiem, poza pierwszym rzędem

# Dopasowanie do stylów
1. Flat - v1, v5
2. Modern - v1, v2
3. Clean - v1, v3
4. Abstract - v4, v6
5. Neo-brutalism - v1, v5
6. Luxury - v2, v3
7. Playful - v4, v5
8. Tech - v3, v1

# Ustalenie
Projekty są zróżnicowane (różni klienci, branże, rodzaje
prac), ale pokazane w jednym spójnym stylu.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Podstrona: Lista projektów - Wybrany wariant, modyfikatory: lista"