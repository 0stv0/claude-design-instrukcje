# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów podstrony
pojedynczego produktu (karta produktu). Wybierz ten
najbardziej pasujący do danego stylu i produktu
i jego się trzymaj.
Nawigacja i footer są takie same jak na stronie głównej
(z dołączonego layoutu, jeśli jest).
Opisy i parametry produktu również są po twojej stronie,
wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej podstrony.

# Wariant v1 - Galeria i panel
Po lewej galeria: duże zdjęcie i miniatury pod nim.
Po prawej panel zakupu. Pod spodem zakładki: opis,
specyfikacja, opinie.

```
---------------------------------
| |-----------| Nazwa  ★★★★☆    |
| |  zdjęcie  | Cena            |
| |___________| ( ) ( ) warianty|
| [m] [m] [m] [Dodaj do koszyka]|
| [Opis] [Specyfikacja] [Opinie]|
---------------------------------
```

# Wariant v2 - Przypięty panel
Po lewej wszystkie zdjęcia produktu jedno pod drugim.
Po prawej panel zakupu przypięty (sticky) podczas
scrollowania zdjęć. Pod zdjęciami opis i specyfikacja.

```
---------------------------------
| |-----------| Nazwa           |
| |  zdjęcie 1| Cena            |
| |-----------| warianty        |
| |  zdjęcie 2| [Dodaj]         |
| |-----------| (przypięty)     |
---------------------------------
```

# Wariant v3 - Pełna szerokość
Duże zdjęcie na całą szerokość ekranu, pod nim
wycentrowany panel zakupu, a dalej sekcje jak na
landingu produktu (cechy, szczegóły, specyfikacja).

```
---------------------------------
| zdjęcie na całą szerokość     |
|                               |
|-------------------------------|
|      Nazwa, cena, warianty    |
|      [Dodaj do koszyka]       |
| sekcje: cechy, specyfikacja   |
---------------------------------
```

# Wariant v4 - Konfigurator
Po lewej model 3D albo duże zdjęcie, które zmienia się
po wybraniu wariantu (kolor, materiał, wersja).
Po prawej panel z wyborem wariantów krok po kroku
i ceną aktualizowaną na żywo.

```
---------------------------------
| |-----------| 1. Kolor  ( )( )|
| |  model /  | 2. Wersja [ ][ ]|
| |  zdjęcie  | 3. Dodatki [ ]  |
| |___________| Cena: 499 zł    |
|               [Dodaj]         |
---------------------------------
```

# Wariant v5 - Minimal
Jedno zdjęcie na środku, pod nim nazwa, cena, krótki opis
i przycisk. Dla małych sklepów z prostymi produktami.

```
---------------------------------
|        |-------------|        |
|        |   zdjęcie   |        |
|        |_____________|        |
|          Nazwa, cena          |
|      opis  [Dodaj do koszyka] |
---------------------------------
```

# Panel zakupu
1. Nazwa, cena brutto (przy promocji stara cena), średnia
ocena z liczbą opinii
2. Wybór wariantu: niedostępne warianty przekreślone,
nie ukryte. Bez wybranego wariantu przycisk pokazuje
komunikat, co trzeba wybrać.
3. Ilość, jeden główny przycisk „Dodaj do koszyka”
4. Pod przyciskiem: stan magazynu, czas i koszt dostawy,
zwroty, metody płatności
5. Ceny, parametry i opinie tylko prawdziwe albo
placeholdery w nawiasach klamrowych

# Sekcje pod produktem
1. Opis - czym jest produkt i dla kogo, 2-4 akapity
2. Specyfikacja - tabela parametrów
3. Opinie - średnia, rozkład ocen, lista opinii z datą
4. Podobne produkty - 4 karty jak na liście produktów

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Zoom - powiększenie zdjęcia po najechaniu
2. Lightbox - kliknięcie zdjęcia otwiera galerię
na pełnym ekranie
3. Zmiana zdjęcia - wybór wariantu zmienia zdjęcie
na odpowiadające mu
4. Widok 360° - produkt obracany przeciąganiem

# Mobile i wydajność
1. Galeria przewijana palcem z kropkami zamiast miniatur
2. Na dole ekranu przypięty pasek z ceną i przyciskiem
„Dodaj do koszyka”
3. Zakładki zamieniają się w akordeony
4. Pierwsze zdjęcie ładowane priorytetowo, pozostałe
z lazy loadingiem

# Dopasowanie do stylów
1. Flat - v1, v5
2. Modern - v2, v4
3. Clean - v1, v5
4. Abstract - v3
5. Neo-brutalism - v1, v3
6. Luxury - v2, v3
7. Playful - v1, v4
8. Tech - v1, v4

# Ustalenie
Najważniejsze informacje do decyzji o zakupie (cena,
warianty, dostawa, przycisk) są widoczne bez scrollowania.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Podstrona: Karta produktu - Wybrany wariant, modyfikatory: lista"