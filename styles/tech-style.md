# Podstawa stylu
Styl narzędzia inżynierskiego: precyzja, gęstość informacji, widoczna
siatka i monospace. Inspiracją są dokumentacje techniczne, konsole,
karty katalogowe i rysunki techniczne, nie filmy o hakerach.

Zasada nadrzędna: każdy „techniczny” element niesie prawdziwą
informację albo pełni funkcję. Element, który tylko udaje technologię,
nie trafia na stronę.

Zakazane (klisze AI i stockowego „tech”):
1. Gradienty fioletowo-niebieskie i jakiekolwiek gradienty dekoracyjne,
także na tekście
2. Neonowy glow, poświaty i świecące obramowania
3. Matrix rain, cząsteczki (particles), sieci połączonych kropek, kule
ziemskie z liniami
4. Hexagony, wzory płytek drukowanych, tła z losowych zer i jedynek
5. Glassmorphism, blur, 3D bloby, rendery 3D, izometryczne ilustracje
serwerów
6. Stockowe zdjęcia: kłódki, kaptury, kod na monitorze, ludzie przed
ekranem
7. Ikony w kolorowych kafelkach ułożone w siatkę 3×2 jako sekcja
features
8. Glitch i aberracja chromatyczna
9. Losowe ciągi hex, hashe i kod jako dekoracja
10. Wymyślone liczby (99.9% uptime, 10x szybciej, 1M+ użytkowników)
i logotypy nieistniejących klientów
11. Puste hasła: „rewolucyjny”, „nowa generacja”, „unleash”, „seamless”,
„powered by AI” bez konkretu
12. Emoji

# Hierarchia
Siatka 12 kolumn w szerokości contentu z instrukcji globalnych. Linie
siatki są widoczne: 1px, w kolorze linii siatki. Elementy wyrównane
do linii siatki, bez swobodnego pozycjonowania.
Odstępy w skali 4px: 4, 8, 12, 16, 24, 32, 48, 64, 96.
Hierarchię buduje się numeracją sekcji, rozmiarem i grubością,
kontrastem tekstu (główny i pomocniczy) oraz obramowaniami 1px.
Nie kolorem i nie głębią.
Border-radius 2px dla pól, przycisków i badge, 0 dla komórek siatki.
Treść dzielona na komórki ze wspólnymi obramowaniami (jak tabela albo
karta katalogowa), a nie na osobne karty z odstępami.
Gęstość większa niż w innych stylach: odstęp między sekcjami 64-96px,
padding komórek 24px.

# Kolory
Barwy (Main, Accent, Light, Dark) pochodzą z instrukcji globalnych.
Odcienie pochodne liczone w HSL, z tym samym odcieniem co kolor
bazowy. Tła i tekst są prawie neutralne, kolor niesie stan
i znaczenie, nie dekorację.

# Dark Mode
1. Tło strony - Dark z saturacją ×0.382 i jasnością -10 pkt %
2. Powierzchnie (aktywne komórki, bloki kodu, pola) - kolor tła
z jasnością +3 pkt %
3. Linie siatki - Light z przezroczystością 6%
4. Obramowania - Light z przezroczystością 14%
5. Tekst - Light z saturacją ×0.382 i jasnością +10 pkt %
6. Tekst pomocniczy - kolor tekstu z jasnością -35 pkt %

# Light Mode
1. Tło strony - Light z saturacją ×0.382 i jasnością +16 pkt %
2. Powierzchnie (aktywne komórki, bloki kodu, pola) - kolor tła
z jasnością -3 pkt %
3. Linie siatki - Dark z przezroczystością 7%
4. Obramowania - Dark z przezroczystością 16%
5. Tekst - Dark z saturacją ×0.382 i jasnością -6 pkt %
6. Tekst pomocniczy - kolor tekstu z jasnością +40 pkt %

# Both Modes
1. Main - główne akcje, aktywne stany, kursor, prompt terminala,
stan „OK”
2. Akcent - Accent: ostrzeżenia, adnotacje, stringi w kodzie,
stan „w toku”
3. Błąd - jedyny kolor spoza palety: barwa 0°, saturacja i jasność
jak Accent. Tylko dla stanów błędu.
4. Kolorowanie składni: słowa kluczowe Main, stringi Accent, liczby
i stałe Light (w light mode Dark z jasnością +10 pkt %), funkcje
i typy kolor tekstu, komentarze kolor tekstu pomocniczego
5. Kolor nigdy nie jest jedynym nośnikiem informacji, każdy stan ma
też etykietę tekstową (np. OK, ERR, BETA)
6. Poza tymi kolorami i ich pochodnymi nie używa się żadnych innych
7. Kontrast tekstu do tła min. 4.5:1, jeśli nie jest spełniony,
korygowana jest jasność tekstu, nie barwa.

# Typografia
Dwie czcionki: globalna do nagłówków i tekstu ciągłego oraz monospace
(Space Mono, JetBrains Mono albo IBM Plex Mono), to wyjątek od
czcionki globalnej.
Monospace używa się do etykiet, numeracji, nawigacji, przycisków,
badge, liczb, kodu, komend i metadanych (wersje, daty, rozmiary).
Monospace nie używa się do tekstu ciągłego dłuższego niż 2 linie.
Nagłówki: grubość 500, letter-spacing -0.02em, H1 max 4.5rem,
bez wersalików.
Etykiety mono: 11-12px, wersaliki, letter-spacing 0.06em, kolor tekstu
pomocniczego.
Liczby: font-variant-numeric: tabular-nums, w tabelach wyrównane
do prawej, zawsze z jednostką (ms, MB, req/s).
Numeracja sekcji w formacie „01 / NAZWA SEKCJI” (etykieta mono) nad
nagłówkiem.
Maksymalnie 2 grubości na czcionkę.

# Treść i mikrocopy
1. Konkret zamiast przymiotników: „Odpowiedź w 40 ms” zamiast
„błyskawicznie szybki”.
2. Liczby, wersje, limity i komendy tylko prawdziwe. Jeśli ich nie ma,
wstaw widoczny placeholder w nawiasach klamrowych, np. {LATENCJA_MS},
zamiast wymyślać.
3. Nagłówek opisuje w jednym zdaniu, co produkt robi.
4. Etykiety przycisków to czynności: „Zainstaluj”, „Czytaj
dokumentację”, „Skopiuj”.
5. Bez „hakerskich” metafor i żartów z terminala.

# Kod i terminal
1. Bloki kodu: prawdziwy, poprawny składniowo kod w języku produktu,
max 15 linii, kolorowanie składni z sekcji Both Modes. Numery linii
w kolorze tekstu pomocniczego, przycisk „Skopiuj” w prawym górnym
rogu, nad blokiem etykieta z nazwą pliku albo języka.
2. Komenda instalacji w hero jako jednolinijkowy blok z promptem „$”
w kolorze Main i przyciskiem „Skopiuj”. Prompt nie jest kopiowany.
3. Terminal demo: maksymalnie jeden na stronę. Komenda pisze się
w tempie 30-50ms na znak, wynik pojawia się linia po linii (40ms
odstępu), nie znak po znaku. Wynik jest realistyczny dla tej komendy.
Po zakończeniu kursor miga, animacja się nie zapętla.
4. Kursor: blok w kolorze Main, miganie co 1s, steps(1).
5. Okno terminala bez imitacji systemu (bez trzech kropek z macOS),
tylko pasek z nazwą i obramowanie 1px.

# Ilustracje i grafiki
1. Diagramy architektury i przepływu danych: prostokąty z obramowaniem
1px, linie 1px łamane pod kątem prostym, etykiety mono. Rysowane w SVG.
2. Wykresy: linie 1.5px, bez gradientowych wypełnień, osie i siatka
w kolorze linii siatki, dane prawdziwe albo oznaczone jako przykładowe.
3. Zrzuty i fragmenty interfejsu produktu w ramce 1px, bez cienia
i bez perspektywy 3D.
4. Adnotacje jak na rysunku technicznym: linia odniesienia z etykietą
mono, wymiary, znaczniki narożników (+) przy wybranych komórkach.
Maksymalnie jeden motyw adnotacji na sekcję.
5. Dozwolone tło z siatki kropek (dot grid): kropka 1px co 24px,
przezroczystość jak linie siatki.
6. Bez zdjęć stockowych, ilustracji z postaciami i renderów 3D.

# Animacje
Funkcjonalne i szybkie: 120-200ms, ease-out lub linear. Animacja
pokazuje stan, przepływ albo odpowiedź na akcję, nie dekoruje.
1. Hover: zmiana tła na kolor powierzchni albo obramowania na Main,
bez przesunięć i skalowania.
2. Wejście sekcji przy scrollu: tylko opacity 0 -> 1, 200ms, bez
przesunięć.
3. Linie diagramów: przepływ danych przez animowany stroke-dashoffset,
wolno (pętla 2-4s), maksymalnie jeden animowany diagram na widok.
4. Liczniki: tylko prawdziwe wartości, jednorazowo, 800ms, tabular-nums.
5. Efekt „dekodowania” tekstu (losowe znaki zamieniają się we właściwe):
maksymalnie raz na stronę, tylko dla krótkiej etykiety, do 500ms.
6. Zakazane: bounce, sprężyny, paralaksa, obroty, pływające elementy,
glitch.
7. prefers-reduced-motion: terminal pokazuje od razu gotowy wynik,
diagramy są statyczne, liczniki pokazują wartość końcową.

# Dane komponenty
1. Przyciski - mono, 13px, wersaliki, letter-spacing 0.04em,
wysokość 36-40px. Główny: wypełnienie Main, tekst w kolorze tła strony.
Drugorzędny: obramowanie 1px, tło przezroczyste. Trzeciorzędny: tekst
ze strzałką „→”, która przy hover przesuwa się o 4px. Dozwolona
podpowiedź skrótu klawiszowego (kbd) w przycisku.
2. Komórki (zamiast kart) - siatka komórek ze wspólnym obramowaniem 1px,
bez odstępów między nimi. W rogu komórki etykieta mono z numerem
(01, 02). Hover (tylko klikalne): tło w kolorze powierzchni i znaczniki
narożników w kolorze Main.
3. Inputy - mono, wypełnienie kolorem powierzchni, obramowanie 1px,
prefiks „>” albo etykieta mono nad polem. Focus: obramowanie Main
i blokowy kursor w kolorze Main. Błąd: obramowanie w kolorze błędu
i komunikat mono pod polem z prefiksem ERR.
4. Nawigacja - tło strony, dolna linia 1px, linki mono wersalikami.
Po lewej logo i wersja produktu (badge mono, tylko prawdziwa). Po prawej
dokumentacja, GitHub i główne CTA. Sticky bez blur.
5. Akordeony (np. FAQ) - wiersze oddzielone liniami 1px, znacznik [+]
i [−] w mono, animacja wysokości 150ms. Pytanie w czcionce globalnej,
odpowiedź może zawierać kod inline.
6. Ikony - używane oszczędnie, linia 1.5px, 16px, kolor tekstu
pomocniczego. Pierwszeństwo mają etykiety tekstowe.
7. Badge i tagi - mono, 11px, wersaliki, obramowanie 1px, bez
wypełnienia. Status: kropka 6px w kolorze stanu z etykietą (OK, BETA,
DEPRECATED).
8. Sekcje - oddzielane linią 1px na pełnej szerokości. Każda zaczyna się
wierszem nagłówka: po lewej numer i nazwa sekcji (mono), po prawej
metadane (np. liczba elementów, link „zobacz wszystko →”).
9. Overlay i modale - overlay w kolorze tła z przezroczystością 85%,
bez blur. Modal: tło strony, obramowanie 1px, pasek tytułu z nazwą
(mono) i przyciskiem [ESC]. Wejście przez opacity w 120ms, zamykanie
klawiszem Esc.
10. Tabele i specyfikacje - wiersze oddzielone liniami 1px, nagłówki
kolumn jako etykiety mono, liczby wyrównane do prawej z tabular-nums.
Hover wiersza: tło w kolorze powierzchni. Bez pasków zebry.
11. Kod inline - mono, tło w kolorze powierzchni, padding 2px 6px.
12. Klawisze (kbd) - mono 11px, obramowanie 1px i dolne obramowanie 2px.
13. Toasty i powiadomienia - prawy dolny róg, mono, obramowanie 1px,
kropka statusu, znikają po 4s.
14. Focus klawiatury - outline 1px Main z odstępem 2px, cała strona
obsługiwana z klawiatury.

# Kontrola przed oddaniem
1. Żaden element z listy „Zakazane” nie występuje.
2. Każda liczba, wersja, komenda i logo są prawdziwe albo oznaczone
placeholderem w nawiasach klamrowych.
3. Każdy blok kodu jest poprawny składniowo i dotyczy produktu.
4. Monospace nie występuje w tekście dłuższym niż 2 linie.
5. Elementy są wyrównane do siatki, a odstępy należą do skali 4px.
6. Żaden stan nie jest oznaczony wyłącznie kolorem.

# Wzorce/Referencje
- https://vercel.com/
- https://nextjs.org/
- https://oxide.computer/
- https://bun.sh/
- https://zed.dev/
- https://resend.com/
- https://linear.app/
- https://www.raycast.com/
- https://nestjs.com/