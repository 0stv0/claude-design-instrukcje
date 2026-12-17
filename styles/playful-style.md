# Podstawa stylu
Radosny, przyjazny styl. Zaokrąglone kształty, żywe kolory, sprężyste
animacje i ilustracje. Strona ma wywoływać uśmiech, ale pozostać
czytelna.
Zakazane: ostre narożniki, linie cieńsze niż 2px na elementach
interaktywnych, ciemne i stonowane zestawy kolorów, rozmyte cienie jako
główny środek głębi, glassmorphism, realistyczne zdjęcia stockowe jako
tła i sztywne liniowe animacje.

# Hierarchia
Hierarchię buduje się rozmiarem, kolorem wypełnienia i „grubością”
elementu. Głębię daje twarda dolna krawędź (cień bez rozmycia
przesunięty tylko w dół), nie rozmyty cień. Kształty mocno zaokrąglone:
border-radius 24px dla kart i bloków, 16px dla pól, 999px dla przycisków
i badge. Dozwolony lekki obrót kart i elementów dekoracyjnych
(od -2° do 2°).

# Kolory
Barwy (Main, Accent, Light, Dark) pochodzą z instrukcji globalnych.
Odcienie pochodne liczone w HSL, z tym samym odcieniem i saturacją
co kolor bazowy. Barwy są używane w wielu jasnościach, żeby strona
była kolorowa mimo czterech kolorów bazowych.

# Dark Mode
1. Tło strony - Dark z jasnością -4 pkt %
2. Powierzchnie (karty, boxy, pola) - Dark z jasnością +6 pkt %
3. Kolorowe bloki - Main, Accent, Main z jasnością +15 pkt %,
Accent z jasnością +15 pkt %
4. Tekst - Light z jasnością +12 pkt %
5. Tekst pomocniczy - Light z jasnością -12 pkt %
6. Dolna krawędź elementów - kolor elementu z jasnością -15 pkt %

# Light Mode
1. Tło strony - Light z jasnością +14 pkt %
2. Powierzchnie (karty, boxy, pola) - Light z jasnością +17 pkt %
3. Kolorowe bloki - Main, Light, Main z jasnością +30 pkt %,
Accent z jasnością +38 pkt %
4. Tekst - Dark
5. Tekst pomocniczy - Dark z jasnością +20 pkt %
6. Dolna krawędź elementów - kolor elementu z jasnością -15 pkt %

# Both Modes
1. Główne akcje i aktywne stany - Main
2. Akcent - Accent używany śmiało: kolorowe bloki, naklejki,
ilustracje, podkreślenia
3. Sąsiadujące karty mają różne kolory bloków
4. Tekst na kolorowych blokach w kolorze Dark z jasnością -10 pkt %
5. Poza tymi kolorami i ich pochodnymi nie używa się żadnych innych
6. Kontrast tekstu do tła min. 4.5:1, jeśli nie jest spełniony,
korygowana jest jasność tekstu, nie barwa.

# Typografia
Nagłówki mogą używać zaokrąglonej czcionki display (np. Fredoka,
Nunito), to wyjątek od czcionki globalnej. Tekst ciągły zostaje przy
czcionce globalnej. Nagłówki grube (700), duże, interlinia 1.1.
Dozwolone pojedyncze słowa w kolorze Main albo z falistym
podkreśleniem SVG. Tekst ciągły 17-18px, interlinia 1.6, krótkie
zdania. Maksymalnie 3 grubości.

# Ilustracje i grafiki
Płaskie ilustracje z zaokrąglonymi formami, kontury 2-3px w kolorze
tekstu, wypełnienia z palety. Doodle wokół nagłówków i w tłach sekcji:
gwiazdki, iskierki, spirale, faliste linie, kropki. Dozwolona maskotka
lub postać, jeśli pasuje do marki. Zdjęcia w kształtach z dużym
zaokrągleniem albo w blobach, na kolorowym tle.

# Animacje
Sprężyste: cubic-bezier(0.34, 1.56, 0.64, 1), 300-500ms. Elementy
wchodzą przy scrollu przez scale 0.85 -> 1 i opacity, stagger 80ms.
Ikony i naklejki przy hover lekko się kołyszą (wiggle ±6°, 400ms).
Doodle unoszą się w pętli (przesunięcie w osi Y ±6px, 3-5s). Po udanej
akcji (np. wysłanie formularza) krótkie konfetti w kolorach palety.
Poza pętlami żadna animacja nie trwa dłużej niż 600ms.
prefers-reduced-motion wyłącza pętle, wiggle i konfetti.

# Dane komponenty
1. Przyciski - pigułka, grubość tekstu 700. Główny: wypełnienie Main,
tekst Dark z jasnością -10 pkt %, dolna krawędź 0 4px 0 (Main
z jasnością -15 pkt %). Hover: translateY(-2px), krawędź 6px.
Active: translateY(4px), krawędź 0. Drugorzędny: obramowanie 2px Main,
wypełnienie kolorem powierzchni, ta sama mechanika krawędzi.
2. Karty i boxy - radius 24px, wypełnienie kolorowym blokiem, dolna
krawędź 0 6px 0. Hover: translateY(-4px) i obrót -1°.
3. Inputy - radius 16px, obramowanie 2px w kolorze tekstu pomocniczego,
wypełnienie kolorem powierzchni. Focus: obramowanie Main i scale 1.02.
Błąd: krótkie potrząśnięcie pola (shake 300ms).
4. Nawigacja - pigułka odsunięta 12px od góry, wypełnienie kolorem
powierzchni, linki z kolorowym tłem w kształcie bloba przy hover
i dla aktywnego.
5. Akordeony (np. FAQ) - zaokrąglone karty (radius 20px), otwarta
zmienia wypełnienie na kolorowy blok, ikona plus zamienia się w minus
ze sprężystym obrotem.
6. Ikony - jedna biblioteka, styl rounded, linia 2px, w kółku 48px
z kolorowym tłem.
7. Badge i tagi - pigułki w kolorach bloków, jak naklejki z obrotem
od -4° do 4°.
8. Sekcje - przejścia falistą krawędzią SVG, w tle sekcji pojedyncze
doodle.
9. Overlay i modale - overlay Dark z przezroczystością 60%, modal
z radius 32px, wejście przez scale 0.8 -> 1 ze sprężyną.
10. Focus klawiatury - ring 3px Main z odstępem 3px, z zaokrągleniem
elementu.