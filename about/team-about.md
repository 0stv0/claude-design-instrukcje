# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów
sekcji about opartej na zespole.
Wybierz ten najbardziej pasujący do danego stylu
i jego się trzymaj.
Jeśli dołączono kilka plików about, wybierz jeden rodzaj
i jeden wariant.
Układ i opisy również są po twojej stronie,
wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej sekcji.

# Wariant v1 - Siatka
Nagłówek nad siatką kart, każda ze zdjęciem, imieniem,
nazwiskiem i rolą. 3-4 karty w rzędzie.

```
---------------------------------
|            Heading            |
|  |-----| |-----| |-----| |---||
|  | zdj | | zdj | | zdj | |zdj||
|  |_____| |_____| |_____| |___||
|  imię    imię    imię    imię |
---------------------------------
```

# Wariant v2 - Założyciele
2-3 duże karty założycieli, każda ze zdjęciem, imieniem,
rolą i krótkim bio (2-3 zdania). Dla małych firm.

```
---------------------------------
|            Heading            |
|  |-----------| |-----------|  |
|  |  zdjęcie  | |  zdjęcie  |  |
|  |___________| |___________|  |
|  imię, rola, bio  imię, bio   |
---------------------------------
```

# Wariant v3 - Lista
Zespół jako lista wierszy: imię i nazwisko, rola, link.
Wiersze oddzielone liniami. Zdjęcie osoby pojawia się
przy kursorze po najechaniu na wiersz.

```
---------------------------------
|   Heading                     |
|   Imię Nazwisko   rola    ->  |
|-------------------------------|
|   Imię Nazwisko   rola    ->  |
|-------------------------------|
---------------------------------
```

# Wariant v4 - Tekst i awatary
Po lewej nagłówek i tekst o zespole (jak pracujecie,
ile osób), po prawej siatka małych okrągłych awatarów
z licznikiem „+12 osób”.

```
---------------------------------
|                               |
|   Heading        (o)(o)(o)(o) |
|   Text           (o)(o)(o)(o) |
|   Text           (o)(o) +12   |
|                               |
---------------------------------
```

# Wariant v5 - Karuzela
Karty zespołu w poziomym rzędzie przewijanym przeciąganiem,
scrollem albo strzałkami. Dla większych zespołów.

```
---------------------------------
|   Heading                < >  |
|  |-----| |-----| |-----| |--  |
|  | zdj | | zdj | | zdj | |    |
|  |_____| |_____| |_____| |__  |
|  imię    imię    imię    i..  |
---------------------------------
```

# Wariant v6 - Zdjęcie grupowe
Jedno duże zdjęcie całego zespołu. Po najechaniu
na osobę pojawia się dymek z imieniem i rolą.
Pod zdjęciem krótki tekst.

```
---------------------------------
|   |-----------------------|   |
|   |   zdjęcie grupowe     |   |
|   |   (o) (o)[Imię] (o)   |   |
|   |_______________________|   |
|             Text              |
---------------------------------
```

# Zespół
1. Tylko prawdziwe osoby, za ich zgodą. Jeśli nie ma zdjęć,
wstaw placeholder z inicjałami albo sylwetką.
2. Wszystkie zdjęcia w jednym stylu: ten sam kadr, tło,
odległość i obróbka kolorystyczna
3. Bez stockowych zdjęć „zespołu w biurze”
4. Role konkretne („Backend, płatności”), nie ogólne
(„Specjalista”)
5. Każde zdjęcie ma tekst alternatywny z imieniem osoby
6. Linki do LinkedIn albo GitHub opcjonalne, jako ikony

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Hover - zdjęcie zmienia się z czarno-białego na kolorowe
albo pokazuje krótkie bio
2. Wejście - karty pojawiają się po kolei, stagger 80ms
3. Obrót - karta obraca się przy hover i pokazuje bio
na odwrocie
4. Kursor - w v3 zdjęcie podąża za kursorem

# Mobile i wydajność
1. Poniżej 768px v1 w 2 kolumnach, v2 w jednej kolumnie,
v3 pokazuje zdjęcie obok imienia zamiast przy kursorze,
v6 zamienia dymki na listę pod zdjęciem
2. Zdjęcia w WebP, max 400px szerokości, lazy loading
3. prefers-reduced-motion - bez obrotów i podążania
za kursorem

# Dopasowanie do stylów
1. Flat - v1
2. Modern - v1, v4
3. Clean - v1, v3
4. Abstract - v5, v6
5. Neo-brutalism - v1, v5
6. Luxury - v2, v3
7. Playful - v1, v5
8. Tech - v3, v4

# Ustalenie
Wszystkie osoby pokazane w ten sam sposób, bez wyróżniania
jednej osoby, chyba że wariant tego wymaga (v2).

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Wariant sekcji about: Zespół - Wybrany wariant, modyfikatory: lista"