# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów podstrony
cennika. Wybierz ten najbardziej pasujący do danego stylu
i modelu cenowego i jego się trzymaj.
Nawigacja i footer są takie same jak na stronie głównej
(z dołączonego layoutu, jeśli jest).
Nazwy planów i ich zawartość również są po twojej stronie,
wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej podstrony.

# Wariant v1 - Kolumny planów
Przełącznik miesięcznie / rocznie, pod nim 3 plany obok
siebie, środkowy wyróżniony. Niżej tabela porównania
i FAQ.

```
---------------------------------
|  Cennik  [Miesięcznie|Rocznie]|
| |-------| |=======| |-------| |
| | Basic | | Pro   | | Team  | |
| | 0 zł  | | 49 zł | | 99 zł | |
| |_______| |_______| |_______| |
---------------------------------
```

# Wariant v2 - Tabela porównania
Plany jako kolumny pełnej tabeli funkcji. Nazwy planów,
ceny i przyciski w nagłówku tabeli, który przypina się
(sticky) przy scrollowaniu.

```
---------------------------------
|          | Basic| Pro  | Team |
|          | 0 zł |49 zł |99 zł |
|-------------------------------|
| funkcja  |  v   |  v   |  v   |
| funkcja  |  -   |  v   |  v   |
| funkcja  |  -   |  -   |  v   |
---------------------------------
```

# Wariant v3 - Kalkulator
Suwak albo pola, w których ustawia się zużycie
(liczba użytkowników, zapytań, GB), a cena przelicza się
na żywo. Dla cen zależnych od zużycia.

```
---------------------------------
|   Cennik                      |
|   Użytkownicy  [----o-----] 25|
|   Zapytania    [--o-------] 1M|
|                               |
|   Razem: 129 zł / mies.       |
|   [Zacznij]                   |
---------------------------------
```

# Wariant v4 - Jeden plan
Jedna cena i lista wszystkiego, co zawiera, obok albo
pod nią. Dla prostych produktów i usług.

```
---------------------------------
|   Jeden plan, wszystko        |
|   w cenie                     |
|   |-------------| v funkcja   |
|   |  49 zł/mies.| v funkcja   |
|   |  [Zacznij]  | v funkcja   |
---------------------------------
```

# Wariant v5 - Plany i Enterprise
2-3 plany w kolumnach, pod nimi szeroki pasek planu
Enterprise z opisem i przyciskiem „Skontaktuj się”
zamiast ceny.

```
---------------------------------
| |-------| |=======| |-------| |
| | Basic | | Pro   | | Team  | |
| |_______| |_______| |_______| |
| |  Enterprise  [Skontaktuj] | |
| |___________________________| |
---------------------------------
```

# Ceny
1. Ceny prawdziwe albo placeholdery w nawiasach klamrowych
2. Jasno podane: waluta, netto czy brutto, okres rozliczenia
3. Rabat roczny podany jako prawdziwy procent albo kwota
4. Przy każdym planie: dla kogo jest, co zawiera, limity
5. Okres próbny i warunki anulowania jasno opisane
6. Maksymalnie jeden wyróżniony plan
7. Pod planami FAQ o płatnościach, fakturach, zmianie
planu i zwrotach

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Przełącznik - zmiana miesięcznie / rocznie płynnie
zmienia ceny (animacja liczb)
2. Hover - plan podświetla się przy najechaniu
3. Podpowiedzi - ikona „i” przy funkcjach pokazuje
wyjaśnienie w dymku
4. Rekomendacja - w v3 przy wybranym zużyciu podświetla się
najlepiej pasujący plan

# Mobile i wydajność
1. Plany jeden pod drugim, wyróżniony pierwszy
2. Tabela porównania jako zakładki z planami albo tabela
przewijana w poziomie z przypiętą pierwszą kolumną
3. Przełącznik miesięcznie / rocznie zawsze nad planami

# Dopasowanie do stylów
1. Flat - v1, v4
2. Modern - v1, v5
3. Clean - v2, v4
4. Abstract - v4
5. Neo-brutalism - v1, v4
6. Luxury - v4
7. Playful - v1, v3
8. Tech - v2, v3

# Ustalenie
Użytkownik w kilka sekund rozumie, ile zapłaci i za co.
Bez ukrytych kosztów i drobnego druku.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Podstrona: Cennik - Wybrany wariant, modyfikatory: lista"