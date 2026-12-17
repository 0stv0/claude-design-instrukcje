# Podstawa stylu
Nowoczesny styl w duchu współczesnych stron produktowych. Głębia
jest dozwolona, ale subtelna: miękkie cienie, delikatne gradienty,
blur tylko na elementach nakładanych na treść (nawigacja, modale).
Zakazane: skeuomorfizm, tekstury, twarde cienie (rozmycie poniżej
16px), efekty neonowe i gradienty z kolorów spoza palety.

# Hierarchia
Hierarchię buduje się rozmiarem, kontrastem, odstępami i warstwami.
Kształty zaokrąglone. Border-radius: 16px dla kart i dużych bloków,
10px dla przycisków i pól, 999px dla badge. Układy oparte na siatce,
dozwolony bento grid (boxy o różnej wielkości w jednej siatce).

# Kolory
Barwy (Main, Accent, Light, Dark) pochodzą z instrukcji globalnych.
Odcienie pochodne liczone w HSL, z tym samym odcieniem i saturacją
co kolor bazowy.

# Dark Mode
1. Tło strony - Dark z jasnością -6 pkt %
2. Powierzchnie (karty, boxy, pola) - Dark
3. Obramowania - Light z przezroczystością 10%, 1px
4. Tekst - Light z jasnością +12 pkt %
5. Tekst pomocniczy - Light z jasnością -20 pkt %
6. Głębia - budowana głównie obramowaniami, cienie tylko pod
modalami i dropdownami (Dark z jasnością -10 pkt %, przezroczystość 50%)

# Light Mode
1. Tło strony - Light z jasnością +14 pkt %
2. Powierzchnie (karty, boxy, pola) - Light z jasnością +17 pkt %
3. Obramowania - Dark z przezroczystością 8%, 1px
4. Tekst - Dark
5. Tekst pomocniczy - Dark z jasnością +20 pkt %
6. Cienie - Dark z przezroczystością 8-12%, rozmycie 24-48px,
przesunięcie w dół 8-16px

# Both Modes
1. Główne akcje i aktywne stany - Main
2. Akcent - Accent, wyróżnienia i dekoracyjne poświaty
3. Gradienty tylko z kolorów palety. Domyślnie Main -> Main
z jasnością +15 pkt %, kąt 135°. Main -> Accent tylko w poświatach
tła. Maksymalnie jeden gradient na sekcję.
4. Poświata w hero - rozmyte koło Main z przezroczystością 15-25%,
blur 120px, za treścią. Maksymalnie 2 poświaty na stronę.
5. Poza tymi kolorami i ich pochodnymi nie używa się żadnych innych
6. Kontrast tekstu do tła min. 4.5:1, jeśli nie jest spełniony,
korygowana jest jasność tekstu, nie barwa.

# Typografia
Duże, wyraziste nagłówki. H1 skalowany przez clamp(), na desktopie
min. 3.5rem, letter-spacing -0.02em. Maksymalnie 3 grubości.
Dozwolony gradient Main -> Main +15 pkt % na jednym słowie nagłówka
w hero. Nad nagłówkami sekcji mała etykieta (eyebrow) w kolorze Main.

# Ilustracje i grafiki
Mockupy i zrzuty produktu w zaokrąglonych ramkach (radius 16px)
z cieniem lub obramowaniem. Abstrakcyjne poświaty w tle. Bez clipartów
i ilustracji z postaciami.

# Animacje
Płynne: wejście elementów przy scrollu (opacity 0 -> 1, przesunięcie
w osi Y 24px -> 0), stagger 60-80ms między elementami listy, uniesienie
przy hover. Czas 200-400ms, cubic-bezier(0.22, 1, 0.36, 1).
Animowane tylko transform i opacity. prefers-reduced-motion wyłącza
przesunięcia, zostaje samo opacity.

# Dane komponenty
1. Przyciski - główny: wypełnienie Main (dozwolony gradient Main ->
Main +15 pkt %), tekst w kolorze tła strony, radius 10px.
Drugorzędny: wypełnienie kolorem powierzchni, obramowanie 1px.
Hover: translateY(-2px) i cień Main z przezroczystością 30%,
rozmycie 24px. Active: translateY(0).
2. Karty i boxy - wypełnienie kolorem powierzchni, obramowanie 1px,
radius 16px, w light mode cień. Hover: translateY(-4px), obramowanie
Main z przezroczystością 40%. Sekcja features w układzie bento grid.
3. Inputy - wypełnienie kolorem powierzchni, obramowanie 1px,
radius 10px. Focus: obramowanie Main i ring 4px Main
z przezroczystością 20%.
4. Nawigacja - sticky, tło strony z przezroczystością 70%
i backdrop-blur 12px, dolne obramowanie 1px pojawia się po scrollu.
Dozwolony wariant pływający (pigułka odsunięta 16px od góry).
5. Akordeony (np. FAQ) - każda pozycja jako karta z radius 16px,
animacja wysokości i opacity treści, ikona plus obraca się o 45°.
6. Ikony - jedna biblioteka, styl outline, umieszczone w kwadracie
40px z radius 10px i tłem Main z przezroczystością 12%.
7. Badge i tagi - pigułka (radius 999px), tło Main z przezroczystością
15%, obramowanie 1px Main z przezroczystością 30%, tekst Main.
8. Sekcje - oddzielane odstępem, nagłówek sekcji poprzedzony etykietą
(eyebrow).
9. Overlay i modale - overlay Dark z przezroczystością 60%
i backdrop-blur 8px. Modal ma wypełnienie kolorem powierzchni,
radius 16px, wejście przez scale 0.96 -> 1 i opacity.
10. Focus klawiatury - ring 2px Main z odstępem 2px.