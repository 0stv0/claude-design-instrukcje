# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów podstrony
kontaktu. Wybierz ten najbardziej pasujący do danego stylu
i rodzaju firmy i jego się trzymaj.
Nawigacja i footer są takie same jak na stronie głównej
(z dołączonego layoutu, jeśli jest).
Treści i pola formularza również są po twojej stronie,
wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej podstrony.

# Wariant v1 - Split
Po lewej nagłówek, krótki tekst i dane kontaktowe
(e-mail, telefon, adres, godziny), po prawej formularz.

```
---------------------------------
| Kontakt         |-----------| |
| krótki tekst    | imię      | |
| e-mail          | e-mail    | |
| telefon         | wiadomość | |
| adres, godziny  | [Wyślij]  | |
---------------------------------
```

# Wariant v2 - Formularz na środku
Wycentrowany nagłówek i formularz, pod nim w rzędzie
inne sposoby kontaktu (e-mail, telefon, social media).

```
---------------------------------
|            Kontakt            |
|        |-------------|        |
|        | formularz   |        |
|        |_[Wyślij]____|        |
|   e-mail   telefon   social   |
---------------------------------
```

# Wariant v3 - Mapa
Mapa na całą szerokość u góry, pod nią dane kontaktowe,
godziny otwarcia i formularz. Dla firm z lokalem.

```
---------------------------------
| mapa na całą szerokość        |
|                               |
|-------------------------------|
| adres, godziny  | formularz   |
| telefon, e-mail | [Wyślij]    |
---------------------------------
```

# Wariant v4 - Kanały
Karty dla różnych spraw (sprzedaż, wsparcie, media,
kariera), każda z krótkim opisem i własnym e-mailem
albo linkiem. Pod kartami ogólny formularz.

```
---------------------------------
|            Kontakt            |
| [sprzedaż] [wsparcie] [media] |
|  e-mail     e-mail     e-mail |
|-------------------------------|
|   ogólny formularz [Wyślij]   |
---------------------------------
```

# Wariant v5 - Rezerwacja
Po lewej krótki tekst o spotkaniu (czas, forma, z kim),
po prawej kalendarz z wyborem dnia i godziny.
Dla konsultacji, wizyt i rozmów sprzedażowych.

```
---------------------------------
| Umów rozmowę    | kalendarz   |
| 30 min, online  | [ ][x][ ]   |
| z kim, po co    | 10:00 11:00 |
|                 | [Zarezerwuj]|
|                               |
---------------------------------
```

# Formularz
1. Minimum pól: imię, e-mail, wiadomość. Dodatkowe pola
tylko, gdy są potrzebne (np. temat, budżet).
2. Etykiety nad polami, nie tylko placeholdery
3. Walidacja przy polu z jasnym komunikatem, co poprawić
4. Po wysłaniu komunikat potwierdzenia z informacją,
kiedy przyjdzie odpowiedź
5. Zgoda na przetwarzanie danych (RODO) z linkiem
do polityki prywatności
6. Ochrona przed spamem bez uciążliwej captchy
(np. ukryte pole honeypot)
7. Dane kontaktowe prawdziwe albo placeholdery w nawiasach
klamrowych

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Kopiowanie - kliknięcie w e-mail kopiuje go
z potwierdzeniem „Skopiowano”
2. Status - informacja, czy firma jest teraz otwarta
albo dostępna, na podstawie godzin
3. Kroki - dłuższy formularz podzielony na 2-3 kroki
z paskiem postępu
4. Wysyłanie - przycisk pokazuje stan wysyłania
i sukcesu bez przeładowania strony

# Mobile i wydajność
1. Dane kontaktowe nad formularzem, telefon i e-mail
klikalne
2. Pola formularza z odpowiednim typem (email, tel),
żeby otwierała się właściwa klawiatura
3. Mapa ładowana po kliknięciu (statyczny podgląd
zamiast osadzonej mapy)
4. Kalendarz w v5 jako lista dni i godzin

# Dopasowanie do stylów
1. Flat - v1, v2
2. Modern - v1, v5
3. Clean - v2, v1
4. Abstract - v2
5. Neo-brutalism - v1, v4
6. Luxury - v2, v3
7. Playful - v2, v5
8. Tech - v1, v4

# Ustalenie
Kontakt jest możliwy na co najmniej dwa sposoby
(formularz i e-mail albo telefon), a najszybszy sposób
jest widoczny bez scrollowania.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Podstrona: Kontakt - Wybrany wariant, modyfikatory: lista"