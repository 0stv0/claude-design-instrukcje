# Podstawa stylu
Neo-brutalizm: surowe, wyraziste bloki z grubym obramowaniem i twardym
cieniem bez rozmycia. Strona ma wyglądać na zbudowaną z naklejek
i kartonowych kart, celowo „głośno”.
Zakazane: miękkie cienie (każdy cień ma rozmycie 0), gradienty, blur,
glassmorphism, glow, przezroczyste powierzchnie, obramowania cieńsze
niż 2px na elementach interaktywnych i subtelne szarości jako jedyny
sposób odróżnienia elementów.

# Hierarchia
Hierarchię buduje się rozmiarem, kolorem wypełnienia, grubością
obramowania i twardym cieniem. Im ważniejszy element, tym większy cień.
Kształty proste, prostokątne. Border-radius ma jedną wartość dla całej
strony, domyślnie 0, maksymalnie 8px. Elementy mogą być lekko obrócone
(od -3° do 3°), maksymalnie 2 obrócone elementy na sekcję. Układ mocno
oparty na siatce, elementy wyrównane do krawędzi.

# Kolory
Barwy (Main, Accent, Light, Dark) pochodzą z instrukcji globalnych.
Odcienie pochodne liczone w HSL, z tym samym odcieniem i saturacją
co kolor bazowy. Tusz to kolor obramowań, twardych cieni i tekstu
na kolorowych blokach.

# Dark Mode
1. Tło strony - Dark z jasnością -6 pkt %
2. Powierzchnie (karty, boxy, pola) - Dark z jasnością +4 pkt %
3. Tusz - Light z jasnością +12 pkt %
4. Tekst - Light z jasnością +12 pkt %
5. Tekst pomocniczy - Light z jasnością -15 pkt %
6. Kolorowe bloki - Main i Accent, tekst na nich w kolorze Dark
z jasnością -10 pkt %

# Light Mode
1. Tło strony - Light z jasnością +12 pkt %
2. Powierzchnie (karty, boxy, pola) - Light z jasnością +17 pkt %
3. Tusz - Dark z jasnością -10 pkt %
4. Tekst - Dark z jasnością -10 pkt %
5. Tekst pomocniczy - Dark z jasnością +15 pkt %
6. Kolorowe bloki - Main, Accent, Main z jasnością +25 pkt %,
Accent z jasnością +35 pkt %, tekst na nich w kolorze tuszu

# Both Modes
1. Główne akcje i aktywne stany - Main
2. Akcent - Accent, dozwolony także na dużych blokach (sekcje, karty,
pasek marquee)
3. Sąsiadujące karty mają różne wypełnienia z kolorowych bloków
4. Wyróżnienie słowa w nagłówku - tło Accent pod słowem (efekt
markera), padding 0 0.15em
5. Poza tymi kolorami i ich pochodnymi nie używa się żadnych innych
6. Kontrast tekstu do tła min. 4.5:1, jeśli nie jest spełniony,
korygowana jest jasność tekstu, nie barwa.

# Typografia
Maksymalnie 3 grubości: 400, 500, 700. Nagłówki duże, grubość 700,
interlinia 1.0-1.1, letter-spacing -0.02em. Etykiety, przyciski
i badge wersalikami z letter-spacing 0.04em. Bez cieni rozmytych
na tekście, dozwolony twardy cień tekstu w nagłówku hero
(2px 2px 0 w kolorze tuszu).

# Ilustracje i grafiki
Płaskie, w stylu naklejek: obramowanie 2-3px w kolorze tuszu, pełne
wypełnienia z palety, twardy cień. Dozwolone ręcznie rysowane strzałki,
gwiazdki, zygzaki i podkreślenia w kolorze tuszu. Zdjęcia w ramce 3px
z twardym cieniem, bez filtrów.

# Animacje
Szybkie i „mechaniczne”: 100-150ms, ease-out lub linear. Efekt
wciśnięcia: element przesuwa się w kierunku cienia, a cień maleje.
Wejście elementów przy scrollu: przesunięcie 16px i opacity, 200ms.
Dozwolony pasek marquee (przewijający się tekst) między sekcjami,
stała prędkość ok. 40px/s, zatrzymuje się przy hover. Bez płynnych
„pływających” animacji i bez sprężyn. prefers-reduced-motion zatrzymuje
marquee.

# Dane komponenty
1. Przyciski - obramowanie 3px tusz, twardy cień 4px 4px 0 tusz.
Główny: wypełnienie Main, tekst Dark z jasnością -10 pkt %.
Drugorzędny: wypełnienie kolorem powierzchni, tekst w kolorze tekstu.
Hover: translate(2px, 2px), cień 2px 2px 0. Active: translate(4px, 4px),
cień 0.
2. Karty i boxy - obramowanie 3px tusz, cień 6px 6px 0 tusz, wypełnienie
kolorem powierzchni albo kolorowym blokiem. Hover (tylko klikalne):
translate(-2px, -2px), cień 8px 8px 0.
3. Inputy - wypełnienie kolorem powierzchni, obramowanie 3px tusz,
bez cienia. Focus: cień 4px 4px 0 Main.
4. Nawigacja - tło strony, dolne obramowanie 3px tusz, linki
wersalikami, aktywny link z tłem Accent (efekt markera). Sticky bez blur.
5. Akordeony (np. FAQ) - każda pozycja w osobnym boxie z obramowaniem
3px, otwarta dostaje wypełnienie kolorowym blokiem, ikona plus obraca
się o 45° w 150ms.
6. Ikony - jedna biblioteka, linia 2-2.5px w kolorze tuszu, mogą stać
w kwadracie z obramowaniem 2px i kolorowym wypełnieniem.
7. Badge i tagi - obramowanie 2px tusz, wypełnienie Main lub Accent,
wersaliki, cień 2px 2px 0, dozwolony obrót od -3° do 3° (naklejka).
8. Sekcje - oddzielane linią 3px tusz na pełnej szerokości ekranu albo
pełnym kolorowym blokiem, między wybranymi sekcjami pasek marquee.
9. Overlay i modale - overlay Dark z przezroczystością 70%, bez blur.
Modal ma obramowanie 3px tusz i cień 8px 8px 0, wejście przez
przesunięcie 16px i opacity w 150ms.
10. Focus klawiatury - outline 3px Main z odstępem 3px.