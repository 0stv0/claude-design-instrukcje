# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów
sekcji about opartej na osi czasu albo procesie.
Wybierz ten najbardziej pasujący do danego stylu
i jego się trzymaj.
Jeśli dołączono kilka plików about, wybierz jeden rodzaj
i jeden wariant.
Dobór wydarzeń również jest po twojej stronie,
wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej sekcji.

# Wariant v1 - Oś środkowa
Pionowa linia na środku sekcji, wydarzenia na przemian
po lewej i po prawej stronie linii. Każde wydarzenie
ma punkt na linii.

```
---------------------------------
|            Heading            |
|   2019 wydarzenie  o          |
|                    o  2021 wyd|
|   2023 wydarzenie  o          |
|                    o  dziś    |
---------------------------------
```

# Wariant v2 - Oś boczna
Pionowa linia po lewej stronie, wszystkie wydarzenia
po prawej. Prostsza wersja v1, czytelna także na mobile.

```
---------------------------------
|   Heading                     |
|   o  2019 - wydarzenie        |
|   |                           |
|   o  2021 - wydarzenie        |
|   o  dziś - wydarzenie        |
---------------------------------
```

# Wariant v3 - Oś pozioma
Pozioma linia z latami, wydarzenia jako karty nad
albo pod linią. Przewijana w poziomie przeciąganiem,
scrollem albo strzałkami.

```
---------------------------------
|   Heading              < >    |
|  [karta]   [karta]   [karta]  |
|  ---o---------o---------o---  |
|    2019      2021      2023   |
|                               |
---------------------------------
```

# Wariant v4 - Sticky rok
Po lewej duży rok przypięty (sticky), który zmienia się
podczas scrollowania. Po prawej przewijają się wydarzenia
z opisami i opcjonalnie zdjęciami.

```
---------------------------------
|                | wydarzenie 1 |
|   2019         | wydarzenie 2 |
|  (przypięty,   | wydarzenie 3 |
|   zmienia się) | wydarzenie 4 |
|                |      ^ v     |
---------------------------------
```

# Wariant v5 - Proces
Zamiast historii pokazuje, jak firma pracuje.
3-5 numerowanych kroków (01, 02, 03) w poziomym rzędzie,
połączonych linią, każdy z tytułem i krótkim opisem.

```
---------------------------------
|            Heading            |
|   01 ------ 02 ------ 03      |
|  krok      krok      krok     |
|  opis      opis      opis     |
|                               |
---------------------------------
```

# Oś czasu
1. Tylko prawdziwe daty i wydarzenia. Jeśli ich nie ma,
wstaw placeholder w nawiasach klamrowych, np. {ROK_ZAŁOŻENIA}.
2. 4-8 wydarzeń, każde z datą, tytułem i 1-2 zdaniami opisu
3. Ostatnie wydarzenie to stan obecny („dziś”)
4. W v5 kroki opisują prawdziwy sposób pracy firmy,
nie ogólniki
5. Linia osi i punkty w kolorze tekstu pomocniczego,
aktywny punkt w kolorze Main

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Rysowanie - linia osi rysuje się przy scrollu
2. Wejście - wydarzenia pojawiają się po kolei, gdy linia
do nich dotrze
3. Aktywny punkt - punkt przy wydarzeniu na środku ekranu
podświetla się w kolorze Main
4. Hover - karta wydarzenia rozwija dodatkowy opis

# Mobile i wydajność
1. Poniżej 768px v1 i v4 zamieniają się w v2, v3 przewija się
palcem, v5 układa kroki w pionie
2. Zdjęcia przy wydarzeniach w WebP z lazy loadingiem
3. prefers-reduced-motion - linia i wydarzenia od razu
widoczne

# Dopasowanie do stylów
1. Flat - v2, v5
2. Modern - v1, v4
3. Clean - v2
4. Abstract - v3
5. Neo-brutalism - v3, v5
6. Luxury - v1, v4
7. Playful - v3, v5
8. Tech - v2, v5

# Ustalenie
Wydarzenia są zróżnicowane (start, przełomy, liczby,
nowe produkty, dziś), a nie kilka podobnych kroków.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Wariant sekcji about: Oś czasu - Wybrany wariant, modyfikatory: lista"