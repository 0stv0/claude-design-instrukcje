# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów
sekcji hero opartej wyłącznie na typografii,
bez zdjęć, ilustracji i modeli. Wybierz ten najbardziej
pasujący do danego stylu i jego się trzymaj.
Jeśli dołączono kilka plików hero (np. 3D, wideo),
wybierz jeden rodzaj i jeden wariant.
Treść tytułu wymyślasz sam, musi mówić konkretnie,
czym zajmuje się strona.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej sekcji.

# Wariant v1 - Statement
Ogromny tytuł na całą szerokość contentu, 2-3 linie.
Pod nim krótki opis po lewej i przycisk akcji po prawej.
Nic więcej w sekcji.

```
---------------------------------
|                               |
|  WIELKI TYTUŁ NA CAŁĄ         |
|  SZEROKOŚĆ SEKCJI             |
|                               |
|  Description        [Action]  |
---------------------------------
```

# Wariant v2 - Zmienne słowo
Tytuł ma jedno słowo, które co 2-3s zmienia się
na kolejne (3-5 wariantów), np. „Budujemy strony /
aplikacje / sklepy”. Zmienne słowo w kolorze Main.
Pod tytułem opis i przyciski akcji.

```
---------------------------------
|                               |
|    Budujemy [ strony    ]     |
|             [ aplikacje ]     |
|             [ sklepy    ]     |
|      Description  Actions     |
---------------------------------
```

# Wariant v3 - Marquee
Kilka rzędów bardzo dużego tekstu przewijających się
w poziomie, sąsiednie rzędy w przeciwnych kierunkach.
Na środku, nad tekstem, box z przyciskami akcji.
Tekst w rzędach to hasła związane z tematyką.

```
---------------------------------
| <<< TEKST TEKST TEKST TEKST   |
|   TEKST TEKST TEKST TEKST >>> |
|           [Actions]           |
| <<< TEKST TEKST TEKST TEKST   |
|   TEKST TEKST TEKST TEKST >>> |
---------------------------------
```

# Wariant v4 - Maska
Ogromny tytuł, w którego literach widać zdjęcie,
wideo albo animowany gradient z palety
(background-clip: text). Tło sekcji jednolite.
Pod tytułem opis i przyciski akcji.

```
---------------------------------
|                               |
|   T Y T U Ł   (w środku liter |
|   T Y T U Ł     obraz)        |
|                               |
|      Description  Actions     |
---------------------------------
```

# Wariant v5 - Rozłożony tytuł
Słowa tytułu rozmieszczone w różnych miejscach siatki
(lewo, prawo, przesunięte), jak w magazynie. Przy słowach
małe opisy albo etykiety. Przycisk akcji w prawym
dolnym rogu.

```
---------------------------------
| SŁOWO          opis           |
|        opis           SŁOWO   |
|     SŁOWO     opis            |
|                     [Action]  |
|                               |
---------------------------------
```

# Wariant v6 - Scroll
Na wejściu tytuł zajmuje cały ekran. Przy scrollu
maleje i przesuwa się do góry, aż staje się logo
albo tytułem w nawigacji. Pod nim odsłania się
opis i przyciski akcji.

```
---------------------------------
|                               |
|        T Y T U Ł              |
|   (przy scrollu maleje i      |
|    przechodzi w nawigację)    |
|                               |
---------------------------------
```

# Wariant v7 - Kinetyczny
Duży tytuł w czcionce zmiennej (variable font).
Litery najbliżej kursora zmieniają grubość albo
szerokość, tworząc falę podążającą za kursorem.
Pod tytułem opis i przyciski akcji.

```
---------------------------------
|                               |
|     T y T U ł  <- kursor      |
|   (litery przy kursorze       |
|    zmieniają grubość)         |
|      Description  Actions     |
---------------------------------
```

# Typografia
1. Czcionka z instrukcji globalnych, chyba że plik stylu
dopuszcza inną do nagłówków
2. Rozmiar tytułu przez clamp(), min. 2.5rem na mobile
3. Interlinia tytułu 0.9-1.1, letter-spacing od -0.04em
do -0.01em zależnie od rozmiaru
4. Tytuł musi być czytelny w całości w ciągu 2s,
efekt nie może go ukrywać na dłużej
5. Maksymalnie jeden główny efekt na hero
6. Tylko prawdziwa treść, bez lorem ipsum

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Odsłanianie - tytuł pojawia się linia po linii
przez maskę, stagger 80-120ms
2. Grubość - zmiana grubości czcionki zmiennej przy hover
albo scrollu
3. Scroll - tytuł zmienia rozmiar lub położenie
przy scrollu
4. Podkreślenie - jedno słowo dostaje podkreślenie
albo marker rysowany przy wejściu

# Mobile i wydajność
1. Poniżej 768px v5 układa słowa w jednej kolumnie,
v7 działa bez kursora (fala co kilka sekund albo
statycznie), v3 zwalnia o 30%
2. Tekst nigdy nie wychodzi poza ekran w poziomie,
poza marquee (overflow-x: hidden)
3. Czcionka wczytana z font-display: swap, preload
dla czcionki tytułu
4. prefers-reduced-motion - tytuł statyczny, marquee
zatrzymane, zmienne słowo pokazuje pierwszy wariant

# Dopasowanie do stylów
1. Flat - v1, v2
2. Modern - v2, v6
3. Clean - v1, v2
4. Abstract - v4, v5, v7
5. Neo-brutalism - v1, v3
6. Luxury - v4, v5, v6
7. Playful - v2, v3, v7
8. Tech - v1, v2

# Ustalenie
W hero jest jeden dominujący efekt typograficzny.
Pozostałe elementy (opis, przyciski) są spokojne
i nie konkurują z tytułem.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Wariant sekcji hero: Typografia - Wybrany wariant, modyfikatory: lista"