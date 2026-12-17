# Podstawa stylu
Każdy element ma jednolite wypełnienie kolorem.
Zakazane: cienie (box-shadow, text-shadow, drop-shadow), gradienty,
blur, glassmorphism, glow, tekstury, efekty 3D, skeuomorfizm
i realistyczne zdjęcia jako tła sekcji.

# Hierachia
Hierarchię buduje się kolorem, rozmiarem, kontrastem i odstępami,
nigdy głębią. Kształty proste: prostokąty, koła, linie. Border-radius
ma jedną wartość dla całej strony, domyślnie 8px.

# Kolory
Barwy (Main, Accent, Light, Dark) pochodzą z instrukcji globalnych.
Odcienie pochodne liczone w HSL, z tym samym odcieniem i saturacją
co kolor bazowy.

# Dark Mode
1. Tło strony - Dark
2. Powierzchnie (karty, boxy, pola) - Dark z jasnością +6 pkt %
3. Tekst - Light
4. Tekst pomocniczny - Light z jasnością -20 pkt %

# Light Mode
1. Tło strony - Light z jasnością +12 pkt %
2. Powierzchnie (karty, boxy, pola) - Light z jasnością +6 pkt %
3. Tekst - Dark
4. Tekst pomocniczny - Dark z jasnością +20 pkt %

# Both Modes
1. Główne akcje i aktywne stany - Main
2. Akcent - Accent, tylko drobne wyróżnienia (ikony, badge, podkreślenia),
nigdy tekst ciągły.
3. Poza tymi kolorami i ich pochodnymi nie używa się żadnych innych
4. Kontrast tekstu do tła min. 4.5:1, jeśli nie jest spełniony,
korygowana jest jasność tekstu, nie barwa.

# Typografia
Maksymalnie 3 grubości. Hierarchię nagłówków buduję się rozmiarem
i grubością, bez cieni i obrysów tekstu.

# Ilustracje i grafiki
Płaskie, wyłącznie kolory z palety, bez cieniowania i gradientów.

# Animacje
Proste: zmiana koloru, przesunięcie, opacity, wysokość.
Czas 150-250ms, ease-out. Bez efektu "uniesienia" z cieniem
i bez skalowania powyżej 1.03.

# Dane komponenty
1. Przyciski - główny: wypełnienie Main, tekst w kolorze tła strony.
Drugorzędny: obramowanie 2px Main, tło przezroczyste.
Hover: jasność tła +8 pkt %, active: −8 pkt %.
2. Karty i boxy - wypełnienie kolorem powierzchni, bez obramowania.
Hover: jasność tła +4 pkt %.
3. Inputy - wypełnienie kolorem powierzchni, bez inner shadow.
Focus: obramowanie 2px Main.
4. Nawigacja - płaski pasek w kolorze tła strony, bez blur przy
scrollu. Aktywny link w kolorze Main.
5. Akordeony (np. FAQ) - animacja wysokości, ikona chevron obraca
się o 180°.
6. Ikony - jedna biblioteka, jeden styl (outline), jedna grubość linii,
jeden kolor na ikonę.
7. Badge i tagi - pełne wypełnienie Accent, tekst w kolorze tła strony.
8. Sekcje - oddzielane odstępem albo naprzemiennym kolorem tła
i powierzchni, nie liniami.
9. Overlay i modale - tło overlayu to Dark z przezroczystością 70%,
bez blur. Modal ma wypełnienie kolorem powierzchni.
10. Focus klawiatury - widoczny outline 2px Main z odstępem 2px.