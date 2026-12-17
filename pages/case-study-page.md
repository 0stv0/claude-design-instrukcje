# Podział instrukcji
Instrukcje zawierają kilka różnych wariantów podstrony
pojedynczego projektu (case study). Wybierz ten najbardziej
pasujący do danego stylu i rodzaju projektu i jego się trzymaj.
Nawigacja i footer są takie same jak na stronie głównej
(z dołączonego layoutu, jeśli jest).
Treść projektu również jest po twojej stronie,
wszystko powinno się trzymać w danej tematyce.
Kolorystyka i reszta znajduje się w pozostałych instrukcjach,
które nadpisują styl twojego wymysłu do tej podstrony.

# Wariant v1 - Klasyczny
Duży obraz projektu i tytuł, pod nim rząd metadanych
(klient, rola, rok, technologie). Dalej sekcje:
Wyzwanie, Rozwiązanie, Wynik, z obrazami pomiędzy.
Na końcu link do następnego projektu.

```
---------------------------------
| obraz projektu + tytuł        |
| klient | rola | rok | stack   |
|-------------------------------|
| Wyzwanie      [obraz]         |
| Rozwiązanie   Wynik           |
| Następny projekt ->           |
---------------------------------
```

# Wariant v2 - Przypięte metadane
Po lewej przypięty (sticky) panel z metadanymi i spisem
treści, który podświetla aktualną sekcję. Po prawej
długa treść z obrazami.

```
---------------------------------
| klient    | Wyzwanie          |
| rola      | tekst, obraz      |
| rok       | Rozwiązanie       |
| > sekcja  | tekst, obraz      |
| (sticky)  | Wynik             |
---------------------------------
```

# Wariant v3 - Wizualny
Głównie duże obrazy na całą szerokość z krótkimi
podpisami, mało tekstu. Dla projektów graficznych,
brandingu i fotografii.

```
---------------------------------
| Tytuł, klient, rok            |
| obraz na całą szerokość       |
| podpis                        |
| [obraz]        [obraz]        |
| obraz na całą szerokość       |
---------------------------------
```

# Wariant v4 - Wyniki na start
Pod tytułem od razu 3-4 najważniejsze wyniki w liczbach,
dopiero potem historia projektu. Dla projektów
z mierzalnym efektem.

```
---------------------------------
| Tytuł projektu                |
| +40%    | 2x     | 3 tyg.     |
| konwer. | szybsze| wdrożenie  |
|-------------------------------|
| Wyzwanie, Rozwiązanie, Wynik  |
---------------------------------
```

# Wariant v5 - Techniczny
Dla projektów programistycznych. Po opisie problemu
diagram architektury, tabela technologii, fragmenty kodu,
trudności techniczne i wnioski.

```
---------------------------------
| Tytuł, stack, repozytorium    |
| Problem                       |
| [diagram architektury]        |
| [kod]   Trudności             |
| Wnioski                       |
---------------------------------
```

# Treść
1. Sekcje: Wyzwanie (co było problemem), Rozwiązanie
(co zostało zrobione i dlaczego tak), Wynik (co się zmieniło)
2. Wyniki konkretne i prawdziwe, brakujące jako placeholdery
w nawiasach klamrowych, np. {WZROST_KONWERSJI}
3. Opcjonalnie opinia klienta z imieniem i rolą
4. Obrazy z podpisami, co pokazują
5. Projekt publikowany za zgodą klienta

# Modyfikatory
Zachowania, które można dodać do każdego wariantu,
maksymalnie 2 naraz:
1. Pasek postępu - cienki pasek u góry pokazuje postęp
czytania
2. Odsłanianie - obrazy odsłaniane maską przy wejściu
3. Paralaksa - główny obraz przesuwa się wolniej niż treść
4. Przejście - następny projekt jako duży obraz na dole,
po kliknięciu płynnie przechodzi w hero następnego projektu

# Mobile i wydajność
1. Metadane jako lista nad treścią, v2 bez sticky,
spis treści jako rozwijana lista
2. Obrazy w WebP z srcset i lazy loadingiem, poza pierwszym
3. Bloki kodu przewijają się w poziomie

# Dopasowanie do stylów
1. Flat - v1, v4
2. Modern - v1, v4
3. Clean - v2, v1
4. Abstract - v3
5. Neo-brutalism - v1, v4
6. Luxury - v3, v2
7. Playful - v1, v3
8. Tech - v5, v2

# Ustalenie
Case study opowiada historię od problemu do efektu.
Obrazy pokazują różne etapy i elementy projektu,
nie kilka podobnych ujęć tego samego ekranu.

# Output
Po skończeniu pracy nad designem, odeślij do chatu:
"Podstrona: Case study - Wybrany wariant, modyfikatory: lista"