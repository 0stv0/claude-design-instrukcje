# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów
sekcji hero opartej na grafice 2D (ilustracje,
grafiki wektorowe, kształty). Wybierz ten najbardziej
pasujący do danego stylu i jego się trzymaj.
Jeśli dołączono kilka plików hero (np. 3D, wideo),
wybierz jeden rodzaj i jeden wariant.
Ilustracje tworzysz sam w SVG, wszystko powinno się
trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej sekcji.

# Wariant v1 - 50/50
Po lewej stronie tytuł, opis i przyciski akcji.
Po prawej ilustracja związana z tematyką,
pokrywa +- 50% przeznaczonego miejsca.

```
---------------------------------
|                               |
|   Title          |---------|  |
|   Description    | ilustr. |  |
|   Actions        |_________|  |
|                               |
---------------------------------
```

# Wariant v2 - Scena
Ilustrowana scena na całą szerokość sekcji (krajobraz,
miasto, wnętrze, miejsce pracy) związana z tematyką.
Tytuł, opis i przyciski leżą w spokojnej części sceny
(np. niebo, pusta ściana), bez nakładki.

```
---------------------------------
|   Title         (spokojna     |
|   Actions        część sceny) |
|      /\      __       /\      |
|  ___/  \____/  \_____/  \___  |
|   ilustrowana scena na dole   |
---------------------------------
```

# Wariant v3 - Center
Na środku ilustracja, pod nią wycentrowany tytuł,
opis i przyciski akcji.

```
---------------------------------
|        |-------------|        |
|        | ilustracja  |        |
|        |_____________|        |
|             Title             |
|      Description  Actions     |
---------------------------------
```

# Wariant v4 - Wzór w tle
Wycentrowany tytuł, opis i przyciski akcji.
Tło to powtarzalny wzór z prostych motywów związanych
z tematyką (ikony, kształty, linie), z niską widocznością
(przezroczystość 6-12%), żeby nie konkurował z treścią.

```
---------------------------------
| + o + o + o + o + o + o + o + |
| o + o +     Title     o + o + |
| + o +    Description    + o + |
| o + o +    Actions    + o + o |
| + o + o + o + o + o + o + o + |
---------------------------------
```

# Wariant v5 - Rozsypane
Wycentrowany tytuł, opis i przyciski akcji.
Wokół rozsypane małe ilustracje (5-8) w asymetrycznych
pozycjach, każda przedstawia inny element tematyki.

```
---------------------------------
|  [i]                  [i]     |
|             Title        [i]  |
|   [i]    Description          |
|            Actions            |
|       [i]             [i]     |
---------------------------------
```

# Wariant v6 - Postać
Po lewej tytuł, opis i przyciski akcji. Ilustrowana postać
(człowiek albo maskotka) wchodzi w interakcję z treścią:
opiera się o tytuł, wskazuje przycisk, trzyma produkt.
Postać pasuje do grupy docelowej strony.

```
---------------------------------
|                         o     |
|   Title                /|\    |
|   Description          / \    |
|   [Actions] <---- postać      |
|                               |
---------------------------------
```

# Wariant v7 - Rysunek liniowy
Po lewej tytuł, opis i przyciski akcji. Po prawej
ilustracja z samych linii (bez wypełnień), która
rysuje się przy wejściu na stronę (stroke-dashoffset,
1.5-3s), a na końcu pojawiają się wypełnienia
albo akcenty w kolorze Main.

```
---------------------------------
|                               |
|   Title          |~~~~~~~~~|  |
|   Description    | rysunek |  |
|   Actions        | liniowy |  |
|                  |~~~~~~~~~|  |
---------------------------------
```

# Grafika
1. Ilustracje w SVG, osadzone w kodzie albo jako pliki SVG
2. Kolory wyłącznie z palety i ich pochodnych
3. Jeden styl ilustracji na stronę: ta sama grubość linii,
te same zaokrąglenia, ten sam poziom detalu
4. Styl ilustracji zgodny ze stylem strony, np. flat -
płaskie wypełnienia, luxury - cienkie linie,
playful - grube kontury i pękate kształty
5. Bez clipartów, stockowych ilustracji i obrazów rastrowych
6. Ilustracja nigdy nie zasłania tytułu ani przycisków akcji

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Rysowanie - linie ilustracji rysują się przy wejściu,
1.5-3s
2. Paralaksa - warstwy ilustracji przesuwają się z różną
prędkością przy scrollu albo ruchu kursora, max 20px
3. Spoczynek - drobne ruchy w pętli: unoszenie elementów,
mruganie postaci, kołysanie roślin, 3-6s
4. Hover - pojedyncze elementy ilustracji reagują
na najechanie (obrót, podskok, zmiana koloru)

# Mobile i wydajność
1. Poniżej 768px ilustracja pod tekstem, v5 ogranicza
liczbę elementów do max 4, v2 przycina scenę zamiast
ją skalować
2. SVG zoptymalizowane (np. SVGO), jedna ilustracja max 150 KB
3. Animacje tylko przez transform, opacity i stroke-dashoffset
4. prefers-reduced-motion - ilustracja od razu w stanie
końcowym, bez pętli i paralaksy
5. Ilustracja ma opis alternatywny albo aria-hidden,
jeśli jest czysto dekoracyjna

# Dopasowanie do stylów
1. Flat - v1, v3, v5
2. Modern - v1, v2
3. Clean - v1, v3
4. Abstract - v2, v4, v7
5. Neo-brutalism - v5, v6
6. Luxury - v7
7. Playful - v2, v5, v6
8. Tech - v7, wyłącznie jako rysunek techniczny produktu

# Ustalenie
W przypadku kilku ilustracji w danym wariancie
wszystkie powinny być zróżnicowane, tzn. różne kształty
i różne przesłanie, ale jeden styl ilustracji
zgodny ze stylem strony.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Wariant sekcji hero: 2D - Wybrany wariant, modyfikatory: lista"