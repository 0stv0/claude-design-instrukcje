# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów podstrony
dokumentacji (produkt, API, biblioteka, narzędzie).
Wybierz ten najbardziej pasujący do danego stylu
i ilości dokumentacji i jego się trzymaj.
Nawigacja górna i footer są takie same jak na stronie głównej
(z dołączonego layoutu, jeśli jest), footer może być
uproszczony.
Struktura i treść przykładowych stron również są po twojej
stronie, wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej podstrony.

Dokumentacja może używać szerszego kontenera niż sekcje
strony głównej (panel boczny, treść i spis treści),
ale sama kolumna treści ma szerokość 65-80 znaków.

# Wariant v1 - Trzy kolumny
Po lewej panel nawigacji po dokumentacji, na środku treść,
po prawej przypięty (sticky) spis treści strony.
Klasyczny układ dla średnich i dużych dokumentacji.

```
---------------------------------
| Logo   [Szukaj  Ctrl+K]  v2.1 |
|-------------------------------|
| Start   | Tytuł      | Na tej |
| > Inst. | opis       | stronie|
|   Konf. | treść...   | - H2   |
| API     | treść...   | - H2   |
---------------------------------
```

# Wariant v2 - Dwie kolumny
Po lewej panel nawigacji, po prawej treść. Spis treści
jako rozwijana lista „Na tej stronie” nad treścią.
Dla mniejszych dokumentacji i krótszych stron.

```
---------------------------------
| Logo   [Szukaj  Ctrl+K]       |
|-------------------------------|
| Start     | Tytuł             |
| > Instal. | [Na tej stronie v]|
|   Konfig. | treść...          |
| API       | treść...          |
---------------------------------
```

# Wariant v3 - Referencja API
Po lewej panel nawigacji z endpointami albo metodami.
Na środku opis: parametry, typy, odpowiedzi.
Po prawej przypięte przykłady kodu i odpowiedzi
w kilku językach, przewijane razem z opisem.

```
---------------------------------
| Logo   [Szukaj]               |
|-------------------------------|
| GET /x  | POST /users| [curl] |
| POST /x | opis       | kod... |
| DEL /x  | parametry  | odpow. |
|         | odpowiedzi | {...}  |
---------------------------------
```

# Wariant v4 - Strona startowa
Wejście do dokumentacji. Duża wyszukiwarka na środku,
pod nią karty głównych działów (Pierwsze kroki,
Poradniki, API, Przykłady), niżej popularne strony
i linki do społeczności.

```
---------------------------------
|        Dokumentacja           |
|   [Szukaj w dokumentacji   ]  |
| [Start] [Poradniki] [API]     |
| [Przykłady] [Changelog]       |
| Popularne: -> -> ->           |
---------------------------------
```

# Wariant v5 - Jedna strona
Cała dokumentacja na jednej długiej stronie z przypiętym
spisem treści po lewej. Dla małych bibliotek i narzędzi,
jak rozbudowany README.

```
---------------------------------
| Logo                  GitHub  |
|-------------------------------|
| > Instalacja | treść...       |
|   Użycie     | treść...       |
|   API        | treść...       |
| (sticky)     | treść...       |
---------------------------------
```

# Wariant v6 - Zakładki działów
U góry zakładki działów dokumentacji (Poradniki, API,
SDK, Changelog). Panel boczny pokazuje tylko strony
wybranego działu. Dalej układ jak w v1.
Dla dużych produktów z wieloma rodzajami dokumentacji.

```
---------------------------------
| Logo   [Szukaj  Ctrl+K]       |
| [Poradniki] [API] [SDK] [Log] |
|-------------------------------|
| strony  | Tytuł      | Na tej |
| działu  | treść...   | stronie|
---------------------------------
```

# Nawigacja dokumentacji
1. Panel boczny z grupami stron, grupy zwijane, aktualna
strona podświetlona, jej grupa rozwinięta
2. Wybór wersji dokumentacji (np. v2.1), jeśli produkt
ma kilka wersji
3. Okruszki (breadcrumbs) nad tytułem strony
4. Na dole strony linki „Poprzednia” i „Następna”
z tytułami stron

# Wyszukiwarka
1. Otwierana skrótem Ctrl+K / Cmd+K i kliknięciem pola
2. Wyniki pogrupowane według działów, z fragmentem tekstu
i podświetloną frazą
3. Obsługa klawiaturą: strzałki, Enter, Esc
4. Brak wyników: komunikat i link do strony startowej
albo kontaktu

# Strona dokumentacji
1. Tytuł i opis w jednym zdaniu, czego dotyczy strona
2. Nagłówki H2 i H3 z kotwicami (link do nagłówka)
3. Pod treścią: data ostatniej aktualizacji, link „Edytuj
na GitHubie”, pytanie „Czy ta strona pomogła?” (tak / nie)
4. Opcjonalnie przycisk „Kopiuj stronę jako Markdown”

# Elementy treści
1. Bloki kodu: etykieta z nazwą pliku albo języka, przycisk
„Skopiuj”, podświetlanie wybranych linii, oznaczenie
dodanych i usuniętych linii (diff)
2. Zakładki w blokach kodu dla wariantów (npm / pnpm / yarn,
różne języki), wybór zapamiętany na wszystkich stronach
3. Ramki z informacją: Wskazówka, Uwaga, Ostrzeżenie,
Niebezpieczeństwo, każda z ikoną i własnym kolorem
z palety (Niebezpieczeństwo może użyć koloru błędu)
4. Tabele parametrów: nazwa, typ, wymagany, domyślna
wartość, opis
5. Kroki: numerowane etapy (1, 2, 3) połączone linią,
dla instrukcji krok po kroku
6. Metody API jako badge (GET, POST, PUT, DELETE), każda
w innym kolorze z palety
7. Kod inline i klawisze (kbd) wyróżnione tłem

# Treść
1. Każda strona odpowiada na jedno pytanie albo opisuje
jedną rzecz
2. Kod w przykładach jest prawdziwy i działa, brakujące
wartości jako placeholdery w nawiasach klamrowych
(np. {API_KEY})
3. Te same pojęcia nazywane tak samo na wszystkich stronach
4. Pierwsze kroki prowadzą do działającego efektu
w kilka minut

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Śledzenie spisu treści - nagłówek aktualnie czytanej
części podświetla się w spisie treści
2. Przełącznik motywu - jasny i ciemny tryb dokumentacji
3. Podgląd linku - najechanie na link do innej strony
dokumentacji pokazuje jej opis w dymku
4. Interaktywne API - w v3 przycisk „Wypróbuj” wysyła
przykładowe zapytanie i pokazuje odpowiedź

# Mobile i wydajność
1. Panel boczny otwierany przyciskiem jako panel
wysuwany z lewej
2. Spis treści jako rozwijana lista „Na tej stronie”
nad treścią
3. W v3 przykłady kodu pod opisem każdej metody
4. Bloki kodu i tabele przewijane w poziomie
5. Strony dokumentacji generowane statycznie, wyszukiwarka
ładowana dopiero po otwarciu

# Dopasowanie do stylów
1. Flat - v2, v4
2. Modern - v1, v6
3. Clean - v1, v2, v5
4. Abstract - v4
5. Neo-brutalism - v2, v4
6. Luxury - v5
7. Playful - v2, v4
8. Tech - v1, v3, v6

# Ustalenie
Dokumentacja jest przede wszystkim narzędziem. Efekty
dekoracyjne stylu (animacje, kształty, ciężkie grafiki)
są dozwolone tylko na stronie startowej (v4). Strony
z treścią są spokojne niezależnie od stylu.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Podstrona: Dokumentacja - Wybrany wariant, modyfikatory: lista"