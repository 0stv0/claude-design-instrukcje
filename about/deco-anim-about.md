# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów
animowanych komponentów dekoracyjnych do sekcji about.
Komponent to zapętlona animacja, która obrazowo pokazuje,
czym zajmuje się firma albo produkt, np. pliki przechodzące
przez bundler i łączone w jeden plik.
Wybierz wariant najbardziej pasujący do tematyki
i stylu strony i jego się trzymaj.
Jeśli dołączono kilka plików about, wybierz jeden rodzaj
i jeden wariant.
Elementy animacji i ich podpisy dobierasz sam,
wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej sekcji.

# Układ L1 - 50/50
Po lewej nagłówek i tekst about, po prawej animacja
pokrywająca +- 50% szerokości contentu.

```
---------------------------------
|                               |
|   Heading        |---------|  |
|   Text           |animacja |  |
|   Text           |_________|  |
|                               |
---------------------------------
```

# Układ L2 - Center
Nagłówek i krótki tekst wycentrowane nad animacją,
animacja na całą szerokość contentu.

```
---------------------------------
|            Heading            |
|             Text              |
|  |-------------------------|  |
|  |        animacja         |  |
|  |_________________________|  |
---------------------------------
```

# Układ L3 - Trzy kolumny
Nagłówek nad trzema małymi animacjami, każda z podpisem
(np. jedna na każdą usługę albo etap działania).

```
---------------------------------
|            Heading            |
|  |-------| |-------| |-------||
|  | anim. | | anim. | | anim. ||
|  |_______| |_______| |_______||
|   podpis    podpis    podpis  |
---------------------------------
```

# Wariant v1 - Scalanie
Kilka elementów (pliki, dokumenty, ikony, paczki) kolejno
wlatuje z lewej strony do centralnego węzła. Węzeł je
przetwarza (pulsuje, obraca się albo pokazuje pasek postępu),
po czym z prawej wychodzi jeden element wynikowy.
Przykład: pliki a.ts, b.ts, styles.css i logo.svg przechodzą
przez bundler, a wychodzi jeden app.js.
Inne tematy: faktury -> jeden raport, zamówienia z wielu
sklepów -> jeden panel.

```
---------------------------------
|  [a.ts]----\                  |
|  [b.ts]-----\                 |
|  [c.css]----->[bundler]->[1]  |
|  [d.svg]----/                 |
|                  (pętla 4-6s) |
---------------------------------
```

# Wariant v2 - Rozdzielanie
Jeden element wchodzi do węzła, który rozsyła go
do kilku miejsc naraz. Przykład: jeden post publikowany
w kilku kanałach, jedno zamówienie trafia do magazynu,
księgowości i klienta, jeden plik dystrybuowany
na serwery w różnych regionach.

```
---------------------------------
|                   /-->[out 1] |
|  [in]-->[ węzeł ]---->[out 2] |
|                   \-->[out 3] |
|                               |
|                  (pętla 4-6s) |
---------------------------------
```

# Wariant v3 - Taśma
Element przechodzi od lewej do prawej przez kolejne etapy
i na każdym zmienia wygląd (surowy -> przetworzony ->
gotowy). Każdy etap ma podpis. Przykład: szkic -> projekt
-> gotowa strona, ziarno -> palenie -> kawa w paczce.

```
---------------------------------
|  [etap 1]->[etap 2]->[etap 3] |
|     o--------->o--------->o   |
|   surowy  przetworzony gotowy |
|                               |
|                  (pętla 5-8s) |
---------------------------------
```

# Wariant v4 - Transformacja
Chaotyczny stan zamienia się w uporządkowany:
rozrzucone bloki układają się w siatkę, splątane linie
prostują się, nieuporządkowany tekst staje się
sformatowanym dokumentem. Po chwili wraca do chaosu
i zaczyna od nowa.

```
---------------------------------
|   chaos            porządek   |
|  [ ]  [  ]        [ ][ ][ ]   |
|     [ ]    ---->  [ ][ ][ ]   |
|  [  ]  [ ]        [ ][ ][ ]   |
|                  (pętla 5-7s) |
---------------------------------
```

# Wariant v5 - Hub
Na środku produkt albo logo, wokół ikony integracji,
usług albo kanałów. Od środka do każdej ikony kolejno
biegnie impuls po linii, pokazując wymianę danych.
Ikony mogą powoli krążyć po orbicie.

```
---------------------------------
|     [i]       [i]       [i]   |
|        \       |       /      |
|  [i]------( produkt )------[i]|
|        /       |       \      |
|     [i]       [i]       [i]   |
---------------------------------
```

# Wariant v6 - Składanie
Części produktu albo usługi zjeżdżają się z różnych stron
i składają w całość, a gotowy obiekt na chwilę się
zatrzymuje. Przykład: obudowa, płytka i switche składają
się w klawiaturę, moduły składają się w gotową aplikację.

```
---------------------------------
|  [A]                          |
|       [B]      ---->  [ABCD]  |
|  [C]                 (gotowy) |
|       [D]                     |
|                  (pętla 5-7s) |
---------------------------------
```

# Wariant v7 - Wzrost
Słupki wykresu rosną kolejno, a liczby nad nimi się
odliczają. Pokazuje wyniki albo rozwój firmy w czasie.
Tylko prawdziwe dane albo placeholdery w nawiasach
klamrowych, np. {KLIENCI_2024}.

```
---------------------------------
|                         ___   |
|                  ___   |   |  |
|           ___   |   |  |   |  |
|    ___   |   |  |   |  |   |  |
|   2021   2022   2023   2024   |
---------------------------------
```

# Wariant v8 - Filtrowanie
Strumień różnych elementów przepływa przez filtr.
Pasujące idą dalej w kolorze Main, niepasujące odpadają
i znikają. Przykład: filtr spamu, selekcja kandydatów,
kontrola jakości, wyszukiwarka.

```
---------------------------------
|                     -->[v][v] |
|  [x][v][x][v]-->[filtr]       |
|                     -->[x] .. |
|                               |
|                  (pętla 4-6s) |
---------------------------------
```

# Wariant v9 - Synchronizacja
Dwa albo trzy urządzenia (laptop, telefon, tablet)
połączone ze sobą. Zmiana na jednym (wpisany tekst,
przesunięta karta) pojawia się na pozostałych.
Przykład: aplikacje do współpracy, chmura, CRM.

```
---------------------------------
| |------|  |------|  |-------| |
| |laptop|<>| sync |<>|telefon| |
| |______|  |______|  |_______| |
|  zmiana w jednym pojawia się  |
|  w pozostałych                |
---------------------------------
```

# Wariant v10 - Strumień zdarzeń
Okno z listą, do której co chwilę dochodzą nowe zdarzenia
(nowe zamówienie, zakończony deploy, wiadomość od klienta).
Nowy wpis pojawia się na górze, starsze przesuwają się
w dół i znikają. Pokazuje, że produkt żyje i działa.

```
---------------------------------
|   |-----------------------|   |
|   | + nowe zamówienie #128|   |
|   | + deploy zakończony   |   |
|   | + wiadomość od klienta|   |
|   |_______________________|   |
---------------------------------
```

# Animacja
1. Animacja tłumaczy, czym zajmuje się firma albo produkt.
Metafora ma być zrozumiała w 3s, nawet bez czytania tekstu.
2. Elementy mają prawdziwe podpisy z tematyki (nazwy plików,
usług, kanałów, produktów), bez lorem ipsum
3. 3-7 elementów w jednej animacji, więcej jest nieczytelne
4. Zbudowana w SVG albo HTML i CSS, nie jako wideo ani GIF
5. Wygląd zgodny ze stylem strony, np. flat - jednolite
kształty, tech - linie 1px i podpisy mono,
playful - sprężyste ruchy i zaokrąglone kształty
6. Pętla 4-8s bez widocznego skoku. Stan końcowy jest
widoczny przez min. 1s, zanim animacja zacznie od nowa.
7. Animacja startuje, gdy sekcja jest widoczna,
i zatrzymuje się poza widokiem
8. W układzie L1 i L2 jedna animacja, w L3 trzy

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Hover - animacja zwalnia, a wskazany element
podświetla się i pokazuje podpis
2. Scroll - zamiast pętli postęp animacji zależy
od postępu scrolla sekcji
3. Kliknięcie - przycisk albo kliknięcie w animację
odtwarza ją od nowa albo przechodzi do kolejnego kroku
4. Przeciąganie - użytkownik sam przeciąga element
do węzła (v1, v8) i uruchamia przetwarzanie

# Mobile i wydajność
1. Poniżej 768px animacja pod tekstem, przepływ idzie
z góry na dół zamiast z lewej do prawej, max 4 elementy,
L3 układa animacje w jednej kolumnie
2. Animowane tylko transform, opacity i stroke-dashoffset
3. prefers-reduced-motion - pokazany jest statyczny stan
końcowy ze strzałkami wskazującymi kierunek przepływu
4. Animacja jest dekoracyjna (aria-hidden), a obok jest
tekst opisujący proces dla czytników ekranu

# Dopasowanie do stylów
1. Flat - v1, v3, v6
2. Modern - v1, v5, v9
3. Clean - v3, v4
4. Abstract - v2, v4
5. Neo-brutalism - v1, v3, v8
6. Luxury - v4, v6
7. Playful - v1, v6, v8
8. Tech - v1, v3, v5, v10

# Ustalenie
W układzie L3 każda z trzech animacji używa innego wariantu
albo innych elementów, ale wszystkie mają ten sam język
wizualny (grubość linii, kształty, kolory) i to samo tempo.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Wariant sekcji about: Deco-anim - Wybrany wariant, układ: L?, modyfikatory: lista"