# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów
sekcji about opartej na liczbach i wynikach firmy.
Wybierz ten najbardziej pasujący do danego stylu
i jego się trzymaj.
Jeśli dołączono kilka plików about, wybierz jeden rodzaj
i jeden wariant.
Dobór liczb również jest po twojej stronie,
wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej sekcji.

# Wariant v1 - Rząd
Nagłówek nad rzędem 3-4 liczb. Pod każdą liczbą krótki
podpis. Liczby oddzielone pionowymi liniami albo odstępem.

```
---------------------------------
|            Heading            |
|                               |
|   120+  |   8   |  2019 | 98% |
|  klient.| krajów|  rok  | zad.|
|                               |
---------------------------------
```

# Wariant v2 - Tekst i liczby
Po lewej nagłówek i krótki tekst o firmie, po prawej
siatka 2x2 z liczbami i podpisami.

```
---------------------------------
|                               |
|   Heading        | 120 |  8  ||
|   Text           |-----|-----||
|   Text           | 2019| 98% ||
|                               |
---------------------------------
```

# Wariant v3 - Duża liczba
Jedna najważniejsza liczba bardzo duża, pod nią zdanie
z kontekstem. Obok albo pod spodem 2 mniejsze liczby.

```
---------------------------------
|                               |
|   1 200 000                   |
|   zdanie z kontekstem         |
|                               |
|   [ 8 krajów ]  [ od 2019 ]   |
---------------------------------
```

# Wariant v4 - Karty
Liczby w kartach, każda z małą ikoną, liczbą, podpisem
i jednym zdaniem wyjaśnienia.

```
---------------------------------
|            Heading            |
|  |-------| |-------| |-------||
|  | (i)   | | (i)   | | (i)   ||
|  | 120+  | | 8     | | 98%   ||
|  |_opis__| |_opis__| |_opis__||
---------------------------------
```

# Wariant v5 - Wykresy
Każda liczba ma mały wykres pokazujący zmianę w czasie
(linia albo słupki z ostatnich lat). Tylko gdy firma
ma prawdziwe dane historyczne.

```
---------------------------------
|            Heading            |
|   120+       8         98%    |
|   __/        _/‾       ‾‾\_   |
|  klienci   kraje    zadowol.  |
|                               |
---------------------------------
```

# Wariant v6 - Pasek
Liczby z podpisami w poziomym pasku przewijającym się
w pętli (marquee), na całą szerokość ekranu.
Nad paskiem krótki nagłówek.

```
---------------------------------
|            Heading            |
|-------------------------------|
| <<< 120+ klientów · 8 krajów ·|
|-------------------------------|
|                               |
---------------------------------
```

# Liczby
1. Tylko prawdziwe liczby. Jeśli ich nie ma, wstaw
placeholder w nawiasach klamrowych, np. {LICZBA_KLIENTÓW}.
2. Każda liczba ma jednostkę i kontekst (od kiedy, gdzie,
czego dotyczy)
3. Zaokrąglenia typu „120+” tylko wtedy, gdy są prawdziwe
4. 3-6 liczb w sekcji
5. Liczby z font-variant-numeric: tabular-nums

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Licznik - liczby odliczają od 0 do wartości przy wejściu,
jednorazowo, 800-1500ms
2. Rysowanie - wykresy rysują się przy wejściu (v5)
3. Hover - karta albo liczba pokazuje dodatkowy opis
4. Wejście - liczby pojawiają się po kolei, stagger 100ms

# Mobile i wydajność
1. Poniżej 768px v1 układa liczby w siatce 2x2,
v2 pokazuje liczby pod tekstem, v4 w jednej kolumnie
2. Licznik startuje, gdy liczba jest widoczna
3. prefers-reduced-motion - liczby od razu w wartości
końcowej, marquee zatrzymane

# Dopasowanie do stylów
1. Flat - v1, v4
2. Modern - v2, v4, v5
3. Clean - v1, v2
4. Abstract - v3
5. Neo-brutalism - v4, v6
6. Luxury - v1, v3
7. Playful - v4, v6
8. Tech - v1, v5

# Ustalenie
Liczby w sekcji opisują różne rzeczy (skala, czas,
jakość, zasięg), a nie kilka wersji tej samej informacji.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Wariant sekcji about: Liczby - Wybrany wariant, modyfikatory: lista"