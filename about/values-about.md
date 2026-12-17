# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów
sekcji about opartej na wartościach, misji
i tym, co wyróżnia firmę.
Wybierz ten najbardziej pasujący do danego stylu
i jego się trzymaj.
Jeśli dołączono kilka plików about, wybierz jeden rodzaj
i jeden wariant.
Treść również jest po twojej stronie,
wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej sekcji.

# Wariant v1 - Siatka kart
Nagłówek nad siatką 3-6 kart, każda z ikoną, tytułem
wartości i jednym zdaniem.

```
---------------------------------
|            Heading            |
|  |-------| |-------| |-------||
|  | (i)   | | (i)   | | (i)   ||
|  | tytuł | | tytuł | | tytuł ||
|  |_opis__| |_opis__| |_opis__||
---------------------------------
```

# Wariant v2 - Lista numerowana
Wartości jako wiersze z dużym numerem (01, 02, 03),
tytułem i opisem. Wiersze oddzielone liniami.

```
---------------------------------
|   Heading                     |
|   01   Tytuł      opis        |
|-------------------------------|
|   02   Tytuł      opis        |
|-------------------------------|
---------------------------------
```

# Wariant v3 - Misja i wartości
U góry jedno zdanie misji, wycentrowane i duże.
Pod nim rząd 3-4 wartości z krótkim opisem.

```
---------------------------------
|                               |
|    ZDANIE MISJI NA 1-2 LINIE  |
|                               |
|   tytuł    tytuł    tytuł     |
|   opis     opis     opis      |
---------------------------------
```

# Wariant v4 - Zakładki
Po lewej lista tytułów wartości, po prawej opis
wybranej wartości ze zdjęciem albo ilustracją.
Kliknięcie tytułu zmienia treść po prawej.

```
---------------------------------
|   > Wartość 1  |  opis        |
|     Wartość 2  |  wybranej    |
|     Wartość 3  |  wartości    |
|     Wartość 4  |  [zdjęcie]   |
|                |              |
---------------------------------
```

# Wariant v5 - Porównanie
Dwie kolumny: po lewej, jak zwykle wygląda to w branży,
po prawej, jak robi to firma. Każdy wiersz porównuje
jedną rzecz.

```
---------------------------------
|            Heading            |
|   Zwykle        |  U nas      |
|   x opis        |  v opis     |
|   x opis        |  v opis     |
|   x opis        |  v opis     |
---------------------------------
```

# Wariant v6 - Stos kart
Karty wartości przypięte (sticky) jedna nad drugą.
Przy scrollu każda kolejna karta wjeżdża na poprzednią,
tworząc stos.

```
---------------------------------
|            Heading            |
|   |-----------------------|   |
|   |  karta 3 (na wierzchu)|   |
|   |-----------------------|   |
|   |__karta 2__|__karta 1__|   |
---------------------------------
```

# Treść
1. Wartości opisują zachowanie, nie przymiotniki:
„Odpowiadamy w 24h” zamiast „Komunikatywność”
2. 3-6 wartości, każda max 2 zdania
3. Zakazane puste hasła: „pasja”, „jakość”, „profesjonalizm”,
„zaufanie” bez konkretu, co za nimi stoi
4. W v5 porównanie uczciwe, bez wymieniania z nazwy
konkurencji
5. Ikony z jednej biblioteki, w jednym stylu

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Wejście - karty albo wiersze pojawiają się po kolei,
stagger 80-100ms
2. Hover - karta podświetla się albo rozwija dodatkowy opis
3. Podświetlanie - w v2 wiersz na środku ekranu jest
podświetlony, pozostałe przygaszone
4. Automat - w v4 zakładki przełączają się same co 5s,
do pierwszego kliknięcia

# Mobile i wydajność
1. Poniżej 768px v1 w jednej kolumnie, v4 zamienia się
w akordeon, v5 pokazuje „Zwykle” i „U nas” pod sobą
w każdym wierszu, v6 bez sticky
2. Zdjęcia w v4 w WebP z lazy loadingiem
3. prefers-reduced-motion - bez stosu kart i automatycznego
przełączania

# Dopasowanie do stylów
1. Flat - v1
2. Modern - v1, v6
3. Clean - v2, v3
4. Abstract - v6
5. Neo-brutalism - v1, v5
6. Luxury - v2, v4
7. Playful - v1, v6
8. Tech - v2, v5

# Ustalenie
Wartości są zróżnicowane i nie powtarzają tej samej myśli
innymi słowami. Każda opisuje inny obszar (klient,
jakość, tempo, sposób pracy).

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Wariant sekcji about: Wartości - Wybrany wariant, modyfikatory: lista"