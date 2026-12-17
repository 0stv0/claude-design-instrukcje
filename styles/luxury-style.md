# Podstawa stylu
Elegancki, spokojny styl premium. Dużo pustej przestrzeni, mało
elementów, każdy dopracowany. Strona ma sprawiać wrażenie drogiego
katalogu albo butiku, nie aplikacji.
Zakazane: jaskrawe wypełnienia dużych powierzchni, kolorowe gradienty,
glow, glassmorphism, bounce i sprężyste animacje, zaokrąglone pigułki,
emoji, ikony w kolorowych kafelkach, gęste układy z wieloma kartami
obok siebie i więcej niż jedno główne CTA w widoku.

# Hierarchia
Hierarchię buduje się skalą typografii, pustą przestrzenią i cienkimi
liniami. Kształty ostre, border-radius 0. Linie i obramowania 1px.
Odstęp między sekcjami min. 160px na desktopie i 96px na mobile.
Dozwolone układy asymetryczne (np. tekst na 5 kolumnach, zdjęcie
na 7) i elementy przesunięte względem siebie.

# Kolory
Barwy (Main, Accent, Light, Dark) pochodzą z instrukcji globalnych.
Odcienie pochodne liczone w HSL, z tym samym odcieniem co kolor
bazowy. Tła i tekst mają obniżoną saturację, całość jest stonowana.

# Dark Mode
1. Tło strony - Dark z saturacją ×0.618 i jasnością -8 pkt %
2. Powierzchnie (karty, boxy, pola) - kolor tła z jasnością +3 pkt %
3. Linie i obramowania - Accent z przezroczystością 35%, 1px
4. Tekst - Light z saturacją ×0.382 i jasnością +8 pkt %
5. Tekst pomocniczy - kolor tekstu z jasnością -25 pkt %

# Light Mode
1. Tło strony - Light z saturacją ×0.382 i jasnością +13 pkt %
2. Powierzchnie (karty, boxy, pola) - kolor tła z jasnością -3 pkt %
3. Linie i obramowania - Dark z przezroczystością 20%, 1px
4. Tekst - Dark z saturacją ×0.618 i jasnością -4 pkt %
5. Tekst pomocniczy - kolor tekstu z jasnością +30 pkt %

# Both Modes
1. Akcent - Accent jako szlachetny detal: cienkie linie, numeracja
sekcji, ornamenty, stany hover. Nigdy duże wypełnienia.
2. Main - oszczędnie, maksymalnie jeden element na widok (np. aktywny
stan albo jeden wyróżniony detal)
3. Tonalny gradient w hero dozwolony tylko w obrębie koloru tła,
różnica jasności max 6 pkt %
4. Zdjęcia mogą mieć nakładkę w kolorze tła z przezroczystością 30-50%
5. Poza tymi kolorami i ich pochodnymi nie używa się żadnych innych
6. Kontrast tekstu do tła min. 4.5:1, jeśli nie jest spełniony,
korygowana jest jasność tekstu, nie barwa.

# Typografia
Nagłówki mogą używać szeryfowej czcionki display (np. Cormorant
Garamond, Playfair Display), to wyjątek od czcionki globalnej. Tekst
ciągły, etykiety i przyciski zostają przy czcionce globalnej.
Nagłówki duże, grubość 300-400, interlinia 1.05-1.15, dozwolona kursywa
na pojedynczych słowach. Etykiety i nawigacja wersalikami, 11-13px,
letter-spacing 0.2em. Tekst ciągły 16-18px, interlinia 1.7.
Maksymalnie 3 grubości łącznie.

# Ilustracje i grafiki
Głównym elementem jest fotografia wysokiej jakości: kadry pionowe
lub panoramiczne, dużo negatywnej przestrzeni, stonowane światło.
Zdjęcia bez ramek i zaokrągleń, mogą wychodzić do krawędzi ekranu
(full-bleed). Ornamenty tylko liniowe: cienkie linie, ramki 1px,
numeracja (01, 02). Bez ilustracji, dekoracyjnych ikon i grafik
wektorowych.

# Animacje
Powolne i płynne: 600-1200ms, cubic-bezier(0.16, 1, 0.3, 1). Nagłówki
odsłaniane linia po linii przez maskę (overflow hidden i przesunięcie
w osi Y 100% -> 0), stagger 100ms. Zdjęcia odsłaniane maską
z powolnym oddaleniem (scale 1.08 -> 1, 1400ms). Paralaksa zdjęć max
10% prędkości scrolla. Hover na linkach: linia pod spodem rośnie
od lewej w 400ms. Bez bounce i bez skalowania przycisków.
prefers-reduced-motion zostawia samo opacity.

# Dane komponenty
1. Przyciski - główny: obramowanie 1px Accent, tło przezroczyste, tekst
wersalikami z letter-spacing 0.2em, padding 18px 40px. Hover: wypełnienie
Accent narasta od dołu w 500ms, tekst przechodzi w kolor tła strony.
Drugorzędny: sam tekst z linią 1px pod spodem.
2. Karty i boxy - bez tła i obramowania: zdjęcie, pod nim nazwa i krótki
opis oddzielone cienką linią. Hover: zdjęcie scale 1.04 w 800ms, linia
zmienia kolor na Accent.
3. Inputy - tylko dolna linia 1px, tło przezroczyste, etykieta
wersalikami nad polem. Focus: linia zmienia kolor na Accent w 400ms.
4. Nawigacja - przezroczysta nad hero, logo wyśrodkowane, linki
wersalikami po bokach. Po scrollu pełne tło strony bez blur, przejście
600ms. Menu mobilne pełnoekranowe, z dużymi linkami w czcionce nagłówków.
5. Akordeony (np. FAQ) - pozycje oddzielone liniami 1px, ikona plus
z linii 1px obraca się o 45°, animacja wysokości 600ms.
6. Ikony - używane wyjątkowo, linia 1px, max 20px, kolor tekstu
pomocniczego.
7. Badge i tagi - tekst wersalikami z letter-spacing 0.2em w kolorze
Accent, bez tła, opcjonalnie ramka 1px.
8. Sekcje - oddzielane dużym odstępem, numer sekcji (01, 02) w kolorze
Accent obok nagłówka.
9. Overlay i modale - pełnoekranowe, tło w kolorze tła strony
z przezroczystością 95%, wejście przez opacity w 600ms, zamknięcie
jako tekst „Zamknij” wersalikami.
10. Focus klawiatury - outline 1px Accent z odstępem 4px.