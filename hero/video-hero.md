# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów
sekcji hero opartej na wideo. Wybierz ten najbardziej
pasujący do danego stylu i jego się trzymaj.
Jeśli dołączono kilka plików hero (np. 3D, zdjęcie),
wybierz jeden rodzaj i jeden wariant.
Dobór materiału wideo również jest po twojej stronie,
wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej sekcji.

# Wariant v1 - Tło
Wyciszone wideo w pętli (8-20s) na całą sekcję.
Nakładka w kolorze tła strony zapewnia kontrast tekstu.
Tytuł, opis i przyciski w lewym dolnym rogu albo na środku.
W prawym dolnym rogu przycisk pauzy.

```
---------------------------------
| wideo w pętli na całą sekcję  |
|  + nakładka dla kontrastu     |
|                               |
|   Title                       |
|   Actions               [||]  |
---------------------------------
```

# Wariant v2 - Ramka
Po lewej tytuł, opis i przyciski akcji. Po prawej
wyciszone wideo w pętli w ramce (kształt i zaokrąglenie
zgodne ze stylem strony), pokrywa +- 50% miejsca.

```
---------------------------------
|                               |
|   Title          |---------|  |
|   Description    |  wideo  |  |
|   Actions        |_________|  |
|                               |
---------------------------------
```

# Wariant v3 - Showreel
Wycentrowany tytuł, pod nim duży poster wideo
z przyciskiem odtwarzania. Kliknięcie otwiera pełne
wideo z dźwiękiem w modalu albo rozwija je w miejscu.
Pod posterem przyciski akcji.

```
---------------------------------
|             Title             |
|        |-------------|        |
|        |     (>)     |        |
|        |____poster___|        |
|            Actions            |
---------------------------------
```

# Wariant v4 - Scroll
Wideo przypięte (sticky) po prawej, klatka wideo zależy
od postępu scrolla, a nie od czasu. Po lewej przewijają się
bloki tekstu opisujące to, co w danym momencie widać.
Pierwszy blok zawiera tytuł i przyciski akcji.
Przeznaczony do pokazania produktu z kilku stron.

```
---------------------------------
|                               |
|   Blok 1  ^      |---------|  |
|   Blok 2  scroll |  wideo  |  |
|   Blok 3  v      |_________|  |
|              (klatka = scroll)|
---------------------------------
```

# Wariant v5 - Wideo w tekście
Ogromny tytuł, w którego literach odtwarza się wideo
(maska tekstu). Tło sekcji jednolite. Pod tytułem
opis i przyciski akcji.

```
---------------------------------
|                               |
|   T Y T U Ł   (w środku liter |
|   T Y T U Ł     gra wideo)    |
|                               |
|      Description  Actions     |
---------------------------------
```

# Wariant v6 - Kafelki
Wycentrowany tytuł, pod nim 2-3 kafelki z krótkimi
wyciszonymi wideo odtwarzanymi jednocześnie, każde
pokazuje inną stronę działalności. Pod kafelkami
przyciski akcji.

```
---------------------------------
|             Title             |
|   |-------| |-------| |-----| |
|   | wideo | | wideo | |wideo| |
|   |_______| |_______| |_____| |
|            Actions            |
---------------------------------
```

# Wideo
1. Źródło: materiały klienta, potem licencjonowane stocki.
Jeśli nie ma materiału, wstaw placeholder z opisem, co ma
być na nagraniu, np. „wideo: dłonie składające klawiaturę,
zbliżenie”.
2. Wideo w tle zawsze wyciszone, z autoplay, muted,
playsinline i loop. Dźwięk tylko po kliknięciu (v3).
3. Każde wideo ma poster (pierwsza klatka jako obraz)
4. Pętla bez widocznego skoku między końcem a początkiem
5. Wszystkie nagrania w jednej tonacji kolorystycznej,
dozwolony filtr w kolorach z palety
6. Ruchome wideo dłuższe niż 5s ma przycisk pauzy

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Pauza poza widokiem - wideo zatrzymuje się,
gdy sekcja nie jest widoczna
2. Hover - w v6 kafelek przybliża się i odtwarza
szybciej, pozostałe zwalniają
3. Odsłanianie - wideo odsłaniane maską przy wejściu
4. Paralaksa - wideo przesuwa się wolniej niż treść,
max 20% prędkości scrolla

# Mobile i wydajność
1. Wideo w tle max 720p, H.264 MP4 oraz WebM, max 3 MB
na desktopie i 1.5 MB na mobile
2. Poniżej 768px v4 zastąpiony sekwencją 3-4 zdjęć,
v6 pokazuje 1 kafelek, v2 układa wideo pod tekstem
3. Przy włączonym oszczędzaniu danych (Save-Data)
zamiast wideo pokazywany jest poster
4. prefers-reduced-motion - wideo zatrzymane na posterze
5. Wideo ładuje się po wyrenderowaniu tytułu
i przycisków, poster ładowany priorytetowo

# Dopasowanie do stylów
1. Flat - v2, v3
2. Modern - v1, v4
3. Clean - v2, v3
4. Abstract - v1, v5
5. Neo-brutalism - v2, v6
6. Luxury - v1, v4
7. Playful - v3, v6
8. Tech - v2, v4, wyłącznie nagrania prawdziwego produktu
(np. ekranu, terminala, sprzętu)

# Ustalenie
W przypadku kilku nagrań w danym wariancie wszystkie
powinny być zróżnicowane, tzn. różne ujęcia i różne
przesłanie, ale jedna tonacja i jedno tempo montażu.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Wariant sekcji hero: Wideo - Wybrany wariant, modyfikatory: lista"