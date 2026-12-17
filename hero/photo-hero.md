# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów
sekcji hero opartej na zdjęciach. Wybierz ten najbardziej
pasujący do danego stylu i jego się trzymaj.
Jeśli dołączono kilka plików hero (np. 3D, wideo),
wybierz jeden rodzaj i jeden wariant.
Dobór zdjęć również jest po twojej stronie,
wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej sekcji.

# Wariant v1 - Full-bleed
Zdjęcie na całą sekcję, od krawędzi do krawędzi ekranu.
Nakładka w kolorze tła strony zapewnia kontrast tekstu.
Tytuł, opis i przyciski w lewym dolnym rogu albo na środku.

```
---------------------------------
| zdjęcie na całą sekcję        |
|  + nakładka dla kontrastu     |
|                               |
|   Title                       |
|   Actions                     |
---------------------------------
```

# Wariant v2 - Split
Sekcja podzielona na pół. Po lewej tytuł, opis i przyciski,
po prawej zdjęcie na pełną wysokość sekcji, dochodzące
do prawej krawędzi ekranu.

```
---------------------------------
|                |              |
|   Title        |              |
|   Description  |   zdjęcie    |
|   Actions      | (do krawędzi)|
|                |              |
---------------------------------
```

# Wariant v3 - Kolaż
Po lewej tytuł, opis i przyciski. Po prawej 3-5 zdjęć
w asymetrycznej siatce o różnych rozmiarach, pokazujących
różne strony działalności (produkt, ludzie, miejsce).

```
---------------------------------
|                [zdj]  [zdj]   |
|   Title        [  zdjęcie  ]  |
|   Description  [zdj]   [zdj]  |
|   Actions                     |
|                               |
---------------------------------
```

# Wariant v4 - Maska
Po lewej tytuł, opis i przyciski. Po prawej zdjęcie
w kształcie (łuk, koło, organiczny kształt, okno)
zgodnym ze stylem strony.

```
---------------------------------
|                   .-----.     |
|   Title          /       \    |
|   Description   | zdjęcie |   |
|   Actions       |  (łuk)  |   |
|                 |_________|   |
---------------------------------
```

# Wariant v5 - Warstwy
Zdjęcie rozdzielone na tło i wycięty obiekt (PNG
z przezroczystością). Ogromny tytuł leży pomiędzy
warstwami: za obiektem, ale przed tłem. Opis
i przyciski akcji pod tytułem.

```
---------------------------------
|        tło zdjęcia            |
|   T Y T |-------| U Ł         |
|   T Y T |obiekt | U Ł         |
|         |_______|             |
|      Description  Actions     |
---------------------------------
```

# Wariant v6 - Slider
Kilka zdjęć (3-5) zmieniających się co 5-7s
z przenikaniem i powolnym przybliżaniem (Ken Burns).
Tytuł, opis i przyciski stałe, nie zmieniają się
razem ze zdjęciem. Kropki pokazują aktualne zdjęcie.

```
---------------------------------
| zdjęcie 1 -> 2 -> 3           |
|  (przenikanie, Ken Burns)     |
|                               |
|   Title                       |
|   Actions            o  o  o  |
---------------------------------
```

# Wariant v7 - Przed i po
Dla usług, w których liczy się efekt (remont, kosmetyka,
fotografia, sprzątanie). Tytuł i opis nad zdjęciem,
zdjęcie z suwakiem: po lewej stan przed, po prawej po.
Suwak przesuwa się myszką albo palcem.

```
---------------------------------
|   Title                       |
|   Description                 |
|   |   PRZED    ||    PO    |  |
|   |            <>          |  |
|   |____________||__________|  |
---------------------------------
```

# Zdjęcia
1. Źródło: zdjęcia klienta, potem licencjonowane stocki.
Jeśli nie ma zdjęć, wstaw placeholder z opisem, co ma
na nim być, np. „zdjęcie: wnętrze kawiarni, poranne
światło”.
2. Wszystkie zdjęcia w jednej tonacji kolorystycznej,
dozwolony filtr albo duotone w kolorach z palety
3. Nakładki i maski tylko w kolorach z palety
4. Kontrast tekstu do zdjęcia z nakładką min. 4.5:1
w najgorszym miejscu
5. Każde zdjęcie ma tekst alternatywny
6. Osobny kadr na mobile (art direction), jeśli główny
obiekt znika przy przycięciu

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Ken Burns - powolne przybliżanie zdjęcia, 1.0 -> 1.08
w 10-15s
2. Paralaksa - zdjęcie przesuwa się wolniej niż treść
przy scrollu, max 20% prędkości scrolla
3. Odsłanianie - zdjęcie odsłaniane maską przy wejściu,
800-1200ms
4. Hover - zdjęcia w kolażu lekko się przybliżają (1.04)

# Mobile i wydajność
1. Poniżej 768px v2, v3 i v4 układają zdjęcie pod tekstem,
v3 ogranicza się do 2 zdjęć
2. Zdjęcie hero w AVIF albo WebP z srcset, na mobile
max 200 KB, na desktopie max 400 KB
3. Zdjęcie hero ładowane priorytetowo (preload,
fetchpriority="high"), bez lazy loadingu
4. prefers-reduced-motion - bez Ken Burns, paralaksy
i automatycznej zmiany zdjęć

# Dopasowanie do stylów
1. Flat - v2, v4
2. Modern - v1, v3
3. Clean - v2, v7
4. Abstract - v4, v5
5. Neo-brutalism - v3, v7
6. Luxury - v1, v2, v6
7. Playful - v3, v4
8. Tech - v2, wyłącznie prawdziwe zdjęcia produktu lub sprzętu

# Ustalenie
W przypadku kilku zdjęć w danym wariancie wszystkie
powinny być zróżnicowane, tzn. różne ujęcia i różne
przesłanie, ale jedna tonacja i jeden sposób obróbki.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Wariant sekcji hero: Zdjęcie - Wybrany wariant, modyfikatory: lista"