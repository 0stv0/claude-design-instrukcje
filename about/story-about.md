# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów
sekcji about opartej na historii i opisie firmy.
Wybierz ten najbardziej pasujący do danego stylu
i jego się trzymaj.
Jeśli dołączono kilka plików about, wybierz jeden rodzaj
i jeden wariant.
Treść i dobór zdjęć również są po twojej stronie,
wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej sekcji.

# Wariant v1 - Split
Po lewej nagłówek i 2-3 krótkie akapity o firmie,
po prawej zdjęcie (zespół, miejsce, produkt w użyciu).

```
---------------------------------
|                               |
|   Heading        |---------|  |
|   Text           | zdjęcie |  |
|   Text           |_________|  |
|                               |
---------------------------------
```

# Wariant v2 - Statement
Jedno duże zdanie o misji albo celu firmy, wycentrowane,
na 2-3 linie. Pod nim krótki akapit uzupełniający
i opcjonalnie link do pełnej historii.

```
---------------------------------
|                               |
|   JEDNO DUŻE ZDANIE O MISJI   |
|      NA DWIE, TRZY LINIE      |
|                               |
|       krótki akapit, link     |
---------------------------------
```

# Wariant v3 - Rozdziały
2-3 rzędy na przemian: tekst po lewej i zdjęcie po prawej,
potem odwrotnie. Każdy rząd to jeden rozdział historii
(początek, rozwój, dziś).

```
---------------------------------
|   Rozdział 1     [zdjęcie]    |
|                               |
|   [zdjęcie]      Rozdział 2   |
|                               |
|   Rozdział 3     [zdjęcie]    |
---------------------------------
```

# Wariant v4 - Cytat założyciela
Duży cytat założyciela albo założycielki o tym, dlaczego
firma powstała. Obok albo pod cytatem zdjęcie,
imię, nazwisko, rola i opcjonalnie podpis odręczny.

```
---------------------------------
|                               |
|   „Duży cytat o tym, dlaczego |
|    firma powstała.”           |
|                               |
|   [zdj]  Imię Nazwisko, rola  |
---------------------------------
```

# Wariant v5 - Bento
Siatka boxów o różnych rozmiarach, która mieści wszystko
naraz: box z tekstem o firmie, zdjęcie, 2 liczby,
krótki cytat i rok założenia.

```
---------------------------------
| Heading        | [zdjęcie]    |
| Text           |--------------|
| Text           | 120+  | 2019 |
|----------------|--------------|
| „cytat”        | [zdjęcie]    |
---------------------------------
```

# Wariant v6 - Sticky nagłówek
Po lewej nagłówek przypięty (sticky) podczas scrollowania,
po prawej dłuższy tekst (4-6 akapitów) przewija się obok.
Styl magazynowy, dla firm z ciekawą historią do opowiedzenia.

```
---------------------------------
|   Heading      | akapit 1     |
|   (przypięty)  | akapit 2     |
|                | akapit 3  ^  |
|                | akapit 4  v  |
|                | akapit 5     |
---------------------------------
```

# Treść
1. Konkret zamiast ogólników: rok, miejsce, ludzie,
powód powstania, co firma robi dziś
2. Zakazane puste frazy: „pasja”, „innowacyjność”,
„lider rynku”, „kompleksowe rozwiązania”,
„zespół profesjonalistów” bez konkretu
3. Akapity max 3-4 linie, cała sekcja 80-200 słów
(v6 do 400 słów)
4. Zdjęcia: prawdziwe zdjęcia firmy albo placeholder
z opisem, co ma na nim być, np. „zdjęcie: zespół
przy stole warsztatowym”
5. Nagłówek sekcji mówi coś o firmie, nie tylko „O nas”

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Odsłanianie - tekst pojawia się linia po linii
przy wejściu sekcji
2. Podświetlanie - słowa tekstu zmieniają kolor
z pomocniczego na główny w miarę scrollowania
3. Paralaksa - zdjęcia przesuwają się wolniej niż tekst,
max 20% prędkości scrolla
4. Hover - zdjęcie lekko się przybliża (1.04)

# Mobile i wydajność
1. Poniżej 768px zdjęcia pod tekstem, v3 zawsze w kolejności
tekst -> zdjęcie, v5 w jednej kolumnie, v6 bez sticky
2. Zdjęcia w AVIF albo WebP z srcset i lazy loadingiem
3. prefers-reduced-motion - tekst od razu widoczny,
bez podświetlania i paralaksy

# Dopasowanie do stylów
1. Flat - v1, v3
2. Modern - v1, v5
3. Clean - v1, v6
4. Abstract - v2, v3
5. Neo-brutalism - v2, v5
6. Luxury - v3, v4, v6
7. Playful - v3, v5
8. Tech - v1, v6

# Ustalenie
W przypadku kilku zdjęć wszystkie powinny być
zróżnicowane, tzn. różne ujęcia i różne przesłanie,
ale jedna tonacja i jeden sposób obróbki.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Wariant sekcji about: Historia - Wybrany wariant, modyfikatory: lista"