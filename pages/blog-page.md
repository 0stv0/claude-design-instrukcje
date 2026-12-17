# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów podstrony
z listą wpisów (blog, aktualności, artykuły). Wybierz ten
najbardziej pasujący do danego stylu i liczby wpisów
i jego się trzymaj.
Nawigacja i footer są takie same jak na stronie głównej
(z dołączonego layoutu, jeśli jest).
Tytuły i opisy wpisów również są po twojej stronie,
wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej podstrony.

# Wariant v1 - Wyróżniony i siatka
Najnowszy wpis jako duża karta na górze, pod nim
siatka pozostałych wpisów w 3 kolumnach.

```
---------------------------------
| Blog                          |
| |-------------| Tytuł, opis,  |
| |    obraz    | data   ->     |
| |_____________|               |
| [wpis]    [wpis]    [wpis]    |
---------------------------------
```

# Wariant v2 - Lista
Wpisy jako wiersze bez obrazów: data, tytuł,
jedno zdanie opisu, tagi. Wiersze oddzielone liniami.

```
---------------------------------
| Blog                          |
| 2026-12  Tytuł wpisu          |
|          opis, tagi           |
|-------------------------------|
| 2026-11  Tytuł wpisu          |
---------------------------------
```

# Wariant v3 - Kategorie
Nad siatką wpisów przyciski albo zakładki kategorii.
Wybór kategorii filtruje wpisy.

```
---------------------------------
| Blog                          |
| [Wszystkie] [Porady] [Firma]  |
| [wpis]    [wpis]    [wpis]    |
| [wpis]    [wpis]    [wpis]    |
|        [Pokaż więcej]         |
---------------------------------
```

# Wariant v4 - Magazyn
Wpisy w kartach o różnych rozmiarach, ułożonych jak
strona magazynu: jeden duży, kilka średnich, kilka małych.

```
---------------------------------
| Blog                          |
| |----------| [wpis]  [wpis]   |
| | duży wpis| [wpis]  [wpis]   |
| |__________|                  |
| [wpis średni]   [wpis średni] |
---------------------------------
```

# Wariant v5 - Z panelem bocznym
Po lewej lista wpisów, po prawej panel: wyszukiwarka,
kategorie, popularne wpisy, zapis do newslettera.

```
---------------------------------
| Blog                          |
| [wpis]          | [szukaj]    |
| [wpis]          | kategorie   |
| [wpis]          | popularne   |
| [wpis]          | newsletter  |
---------------------------------
```

# Wpis na liście
1. Tytuł, data, czas czytania, kategoria
2. Opis w 1-2 zdaniach
3. Obraz opcjonalny, jeśli jest, to w jednych proporcjach
dla wszystkich wpisów
4. Autor opcjonalny (imię i zdjęcie)
5. Tytuły i opisy prawdziwe albo placeholdery z opisem
tematu wpisu

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Hover - obraz lekko się przybliża, tytuł się podkreśla
2. Wyszukiwarka - wyniki filtrują się podczas pisania
3. Wejście - wpisy pojawiają się po kolei, stagger 60ms
4. Newsletter - pod listą blok zapisu do newslettera

# Mobile i wydajność
1. Wszystkie warianty w jednej kolumnie, v5 przenosi panel
pod listę wpisów
2. Kategorie przewijane w poziomie
3. Obrazy w WebP z lazy loadingiem
4. Paginacja albo „Pokaż więcej”, bez nieskończonego
przewijania (footer musi być osiągalny)

# Dopasowanie do stylów
1. Flat - v1, v3
2. Modern - v1, v3
3. Clean - v2, v5
4. Abstract - v4
5. Neo-brutalism - v1, v4
6. Luxury - v4, v2
7. Playful - v3, v1
8. Tech - v2, v5

# Ustalenie
Lista ułatwia znalezienie wpisu: daty, kategorie
i tytuły są czytelne na pierwszy rzut oka.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Podstrona: Blog - Wybrany wariant, modyfikatory: lista"