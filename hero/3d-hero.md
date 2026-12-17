# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów
sekcji hero w wydaniu 3D. Wybierz ten najbardziej
pasujący do danego stylu i jego się trzymaj.
Jeśli dołączono kilka plików hero (np. 2D, wideo),
wybierz jeden rodzaj i jeden wariant.
Wybór modeli 3D również jest po twojej stronie,
wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej sekcji.

# Wariant v1 - 50/50
Po lewej stronie tworzysz tytuł i opis,
powinny się też znaleźć jakieś przyciski akcji
np. Zarejestruj się, przejdź do platformy, itp.

Po prawej stronie odpowiedni model 3D który powinien
pokrywać +- 50% przeznaczonego miejsca.

```
---------------------------------
|                               |
|   Title          |---------|  |
|   Description    |  model  |  |
|   Actions        |_________|  |
|                               |
---------------------------------
```

# Wariant v2 - Center
Sekcja hero nie zawiera żadnych opisów, na środku
jest główny dla tematyki strony model.
Tło całej sekcji również powinno/może zawierać
inne modele jako dekoracja tła. Przykład:
- Sklep internetowy z butami, na środku model jordan 4
a wokół np. tematyka leśna czyli jakieś rośliny 3d itp.

```
---------------------------------
|  ~                         ~  |
|        |-------------|        |
|   ~    |    model    |    ~   |
|        |_____________|        |
|  ~                         ~  |
---------------------------------
~ = modele dekoracyjne w tle
```

# Wariant v3 - BorderLayout
Dzielisz pole sekcji na 5 części:
1. Środek
2. Lewy-górny róg
3. Lewy-dolny róg
4. Prawy-górny róg
5. Prawy-dolny róg
Środkowa część sekcji wyznaczona jest na tematyczny
model 3D. Po rogach rozstawiasz:
- Modele 3D, i/lub
- Content związany z działalnością/tematyką strony

```
---------------------------------
| [LG]                     [PG] |
|        |-------------|        |
|        |    model    |        |
|        |_____________|        |
| [LD]                     [PD] |
---------------------------------
```

# Wariant v4 - Random
Sekcja hero ma wycentrowany content, czyli: Opis, Tytuł, Przyciski akcji itp.
Jako tło dodajesz kilka modeli w losowych/asymetrycznych względem siebie pozycjach,
modele mają być ze sobą powiązane tematyką strony.

```
---------------------------------
|  [m]                  [m]     |
|             Title        [m]  |
|   [m]    Description          |
|            Actions            |
|       [m]             [m]     |
---------------------------------
```

# Wariant v5 - Scroll
Sekcja hero jest wyższa niż ekran, model jest przypięty
(sticky) po prawej stronie albo na środku. Przy scrollu
model obraca się lub zmienia, a po lewej przewijają się
kolejne bloki tekstu (2-4), każdy opisuje to, co w danym
momencie pokazuje model. Pierwszy blok zawiera tytuł
i przyciski akcji.

```
---------------------------------
|                               |
|   Blok 1  ^      |---------|  |
|   Blok 2  scroll |  model  |  |
|   Blok 3  v      |_________|  |
|                  (przypięty)  |
---------------------------------
```

# Wariant v6 - Exploded view
Model rozkłada się na części (przy scrollu albo po kliknięciu),
przy każdej części pojawia się opis połączony linią odniesienia.
Tytuł i przyciski akcji po lewej albo nad modelem.
Części opisują prawdziwe elementy produktu/usługi.

```
---------------------------------
|   Title                       |
|   Actions   [część A]--- opis |
|             [część B]--- opis |
|             [część C]--- opis |
|                               |
---------------------------------
```

# Wariant v7 - Konfigurator
Układ jak w v1, ale model można obracać myszką/palcem,
a pod nim znajdują się przełączniki wariantów (kolor,
materiał, wersja). Zmiana wariantu podmienia model
lub jego materiał. Przeznaczony dla sklepów i produktów.

```
---------------------------------
|   Title          |---------|  |
|   Description    |  model  |  |
|   Cena           | (obrót) |  |
|   Actions        |_________|  |
|                  ( ) ( ) ( )  |
---------------------------------
```

# Wariant v8 - Pełna scena
Zamiast pojedynczego modelu całe tło sekcji to scena 3D
(otoczenie związane z tematyką), kamera powoli się porusza.
Tytuł, opis i przyciski leżą na scenie w lewym dolnym rogu.

```
---------------------------------
| scena 3D na całą sekcję       |
|  (kamera powoli się porusza)  |
|                               |
|   Title                       |
|   Actions                     |
---------------------------------
```

# Wariant v9 - Model w tekście
Tytuł zajmuje całą szerokość sekcji i jest bardzo duży.
Model wchodzi pomiędzy litery: część liter jest za modelem,
część przed nim. Opis i przyciski akcji pod tytułem.

```
---------------------------------
|                               |
|  T I T |-------| L E          |
|  T I T | model | L E          |
|        |_______|              |
|      Description  Actions     |
---------------------------------
```

# Wariant v10 - Horyzont
Tytuł, opis i przyciski wycentrowane w górnej części.
Model (planeta, glob, kopuła, pierścień itp.) wyłania się
od dołu sekcji i jest przycięty jej krawędzią.

```
---------------------------------
|             Title             |
|          Description          |
|            Actions            |
|        _______________        |
|   ____/     model     \____   |
---------------------------------
```

# Wariant v11 - Showcase
Kilka modeli przełączanych strzałkami albo kropkami,
jeden naraz na środku. Tytuł i opis zmieniają się
razem z modelem. Przeznaczony dla linii produktów.

```
---------------------------------
|             Title             |
|        |-------------|        |
|   <    |    model    |    >   |
|        |_____________|        |
|            o  o  o            |
---------------------------------
```

# Wariant v12 - Bento
Hero jako siatka boxów o różnych rozmiarach. Największy
box zawiera tytuł, opis i przyciski, pozostałe zawierają
mały model i krótki tekst.

```
---------------------------------
| Title          | [m]   | [m]  |
| Description    |--------------|
| Actions        | [m]  tekst   |
|----------------|--------------|
| [m] tekst      | [m] tekst    |
---------------------------------
```

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Kursor - model przechyla się w stronę kursora, max 10°
2. Spoczynek - powolne unoszenie (±8px, 4-6s) i obrót
(pełny obrót w 20-30s)
3. Scroll - obrót lub przybliżenie modelu powiązane
z postępem scrolla sekcji
4. Przeciąganie - obracanie modelu myszą lub palcem,
po puszczeniu model wraca do pozycji wyjściowej

# Render
1. Wszystkie modele w jednej stylistyce renderu (materiały,
oświetlenie, poziom detalu), zgodnej ze stylem strony
2. Kolory materiałów wyłącznie z palety
3. Model nigdy nie zasłania tytułu ani przycisków akcji
4. Kontrast tekstu do tła spełniony także tam, gdzie tekst
nachodzi na model albo scenę

# Mobile i wydajność
1. Poniżej 768px model jest uproszczony albo zastąpiony
statycznym renderem (obrazem). v3, v4 i v12 ograniczają
liczbę modeli do max 2, v1 i v7 układają model pod tekstem.
2. Przed załadowaniem sceny widoczny jest poster (statyczny
obraz modelu) w tym samym miejscu i rozmiarze
3. Brak WebGL albo błąd ładowania - zostaje poster,
strona nigdy nie pokazuje błędu
4. Modele w formacie glTF/GLB z kompresją Draco, łącznie
max 3 MB, tekstury max 2048px
5. Scena renderuje się tylko, gdy sekcja jest widoczna,
poza widokiem render się zatrzymuje
6. prefers-reduced-motion wyłącza modyfikatory i animacje
modeli, model zostaje statyczny
7. Tytuł, opis i przyciski są w HTML, nie w scenie 3D

# Dopasowanie do stylów
1. Flat - v1, v3, v4, v12
2. Modern - v1, v5, v8, v10
3. Clean - v1, v2, v7
4. Abstract - v2, v4, v8, v9
5. Neo-brutalism - v3, v4, v9, v12
6. Luxury - v1, v2, v5, v8
7. Playful - v2, v4, v11, v12
8. Tech - v1, v5, v6, v10

# Ustalenie
W przypadku kilku modeli użytych w danym wariancie
wszystkie powinny być zróżnicowane, tzn. różne kształty
i różne przesłanie, ale jedna stylistyka renderu
zgodna ze stylem strony.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Wariant sekcji hero: 3D - Wybrany wariant, modyfikatory: lista"