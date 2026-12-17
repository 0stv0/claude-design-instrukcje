# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów
sekcji hero opartej na interakcji i grafice generowanej
w kodzie (canvas, shadery, SVG). Wybierz ten najbardziej
pasujący do danego stylu i jego się trzymaj.
Jeśli dołączono kilka plików hero (np. 3D, wideo),
wybierz jeden rodzaj i jeden wariant.
Rodzaj interakcji również jest po twojej stronie,
wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej sekcji.

# Wariant v1 - Tło generatywne
Wycentrowany tytuł, opis i przyciski akcji. Tło sekcji
to grafika generowana w kodzie (fale, pola przepływu,
płynne plamy koloru, linie), która powoli się zmienia.
Wzór nawiązuje do tematyki (np. fale dla audio,
linie wysokości dla turystyki).

```
---------------------------------
|  ~  ~  ~  ~  ~  ~  ~  ~  ~  ~ |
|  ~  ~  ~    Title    ~  ~  ~  |
|  ~  ~   Description   ~  ~  ~ |
|  ~  ~  ~   Actions   ~  ~  ~  |
|  ~  ~  ~  ~  ~  ~  ~  ~  ~  ~ |
---------------------------------
~ = tło generatywne
```

# Wariant v2 - Siatka
Wycentrowany tytuł, opis i przyciski akcji. Tło to siatka
punktów albo komórek, które reagują na kursor: odsuwają się,
powiększają albo podświetlają w kolorze Main w promieniu
wokół kursora.

```
---------------------------------
| . . . . . . . . . . . . . . . |
| . . . .   Title   . o O o . . |
| . . . Description . . o . . . |
| . . . .  Actions  . . . . . . |
| . . . . . . . . . . . . . . . |
---------------------------------
o O = punkty reagujące na kursor
```

# Wariant v3 - Ślad kursora
Po lewej tytuł, opis i przyciski akcji. Kursor
zostawia za sobą ślad (linia, kształty, kolorowa smuga
z palety), który powoli znika w 1-2s. Ślad nigdy
nie zasłania treści na dłużej.

```
---------------------------------
|                               |
|   Title       ~~~~~~~>(k)     |
|   Description  (ślad kursora) |
|   Actions                     |
|                               |
---------------------------------
```

# Wariant v4 - Fizyka
Wycentrowany tytuł, opis i przyciski akcji. W dolnej
części sekcji leżą elementy (tagi usług, słowa, ikony,
logo), które przy wejściu spadają z góry i odbijają się
od siebie. Można je przeciągać i rzucać.

```
---------------------------------
|             Title             |
|      Description  Actions     |
|                               |
|   [tag]  [tag]     [tag]      |
| [tag] [tag] [tag]  [tag] [tag]|
---------------------------------
```

# Wariant v5 - Zabawka
Po lewej tytuł, opis i przyciski akcji. Po prawej mała
interaktywna rzecz związana z tematyką, którą można
klikać i się nią bawić (np. przełącznik klawiatury
do wciskania, pokrętło, suwak zmieniający coś
na żywo). Zabawka pokazuje istotę produktu.

```
---------------------------------
|                               |
|   Title          |---------|  |
|   Description    | zabawka |  |
|   Actions        |(klikaj) |  |
|                  |_________|  |
---------------------------------
```

# Wariant v6 - Odsłanianie
Sekcja ma dwie warstwy, a kursor działa jak latarka,
która w swoim promieniu pokazuje drugą warstwę
(np. szkic i gotowy projekt, dzień i noc, przed i po).
Tytuł i przyciski w lewym dolnym rogu.

```
---------------------------------
| warstwa A  .-----.            |
|           ( (k)   ) warstwa B |
|   Title    `-----'  pod       |
|   Actions           kursorem  |
|                               |
---------------------------------
```

# Interakcja
1. Treść (tytuł, opis, przyciski) jest czytelna i działa
bez żadnej interakcji
2. Interakcja jest łatwa do odkrycia: krótka podpowiedź
(np. „przeciągnij”, „najedź”) albo ruch, który sam się
odtwarza przez pierwsze 2-3s
3. Każda interakcja ma odpowiednik dotykowy
4. Kolory wyłącznie z palety i ich pochodnych
5. Grafika generowana w kodzie (canvas 2D, WebGL, SVG),
bez gotowych obrazów
6. Interakcja nawiązuje do tematyki strony, nie jest
przypadkowym efektem

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Autoplay - przez pierwsze 2-3s interakcja odtwarza się
sama, żeby pokazać, że istnieje
2. Scroll - parametry grafiki (prędkość, gęstość, kolor)
zmieniają się przy scrollu
3. Kliknięcie - kliknięcie w tło wywołuje jednorazowy efekt
(fala, rozsypanie, zmiana wzoru)
4. Spoczynek - bez ruchu kursora grafika powoli się zmienia

# Mobile i wydajność
1. Poniżej 768px kursor zastąpiony dotykiem i przechyleniem
urządzenia albo grafika działa sama bez interakcji
2. Animacja w 60 klatkach na sekundę, gęstość grafiki
zmniejszona na słabszych urządzeniach
3. Render tylko, gdy sekcja jest widoczna
4. Przy braku WebGL wersja canvas 2D albo statyczny obraz,
strona nigdy nie pokazuje błędu
5. prefers-reduced-motion - grafika statyczna, interakcja
działa tylko na kliknięcie

# Dopasowanie do stylów
1. Flat - v4, v5
2. Modern - v1, v6
3. Clean - v5
4. Abstract - v1, v3
5. Neo-brutalism - v4, v5
6. Luxury - v6
7. Playful - v3, v4, v5
8. Tech - v2, v5, bez cząsteczek i dekoracyjnych gradientów

# Ustalenie
W hero jest jedna główna interakcja. Pozostałe
elementy sekcji są statyczne i nie odciągają uwagi.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Wariant sekcji hero: Interaktywny - Wybrany wariant, modyfikatory: lista"