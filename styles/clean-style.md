# Podstawa stylu
Minimalizm nastawiony na treść. Dużo pustej przestrzeni, mało
ozdobników, każdy element musi mieć funkcję.
Zakazane: gradienty, glow, blur, tekstury, efekty 3D, dekoracyjne
kształty w tle i ilustracje ozdobne. Cienie dozwolone wyłącznie
na elementach nakładanych (dropdown, modal).

# Hierarchia
Hierarchię buduje się typografią i odstępami, kolor używany jest
oszczędnie. Kształty proste. Border-radius 6px dla wszystkich
elementów. Odstępy w skali 8px: 8, 16, 24, 32, 48, 64, 96, 128.
Odstęp między sekcjami min. 96px na desktopie i 64px na mobile.

# Kolory
Barwy (Main, Accent, Light, Dark) pochodzą z instrukcji globalnych.
Odcienie pochodne liczone w HSL, z tym samym odcieniem co kolor
bazowy. Tła i tekst mają obniżoną saturację, żeby strona była
prawie neutralna, a kolor niosły tylko akcje.

# Dark Mode
1. Tło strony - Dark z saturacją ×0.382 i jasnością -6 pkt %
2. Powierzchnie (karty, boxy, pola) - takie same jak tło strony,
elementy wyodrębnia obramowanie, nie wypełnienie
3. Obramowania i linie - Light z przezroczystością 12%, 1px
4. Tekst - Light z saturacją ×0.382 i jasnością +10 pkt %
5. Tekst pomocniczy - kolor tekstu z jasnością -25 pkt %

# Light Mode
1. Tło strony - Light z saturacją ×0.382 i jasnością +17 pkt %
2. Powierzchnie (karty, boxy, pola) - takie same jak tło strony,
elementy wyodrębnia obramowanie, nie wypełnienie
3. Obramowania i linie - Dark z przezroczystością 10%, 1px
4. Tekst - Dark z saturacją ×0.382
5. Tekst pomocniczy - kolor tekstu z jasnością +30 pkt %

# Both Modes
1. Główne akcje, linki i aktywne stany - Main. Łącznie zajmuje
nie więcej niż ok. 10% powierzchni widoku.
2. Akcent - Accent, maksymalnie jeden element na sekcję
(np. oznaczenie „nowe”), nigdy tekst ciągły.
3. Poza tymi kolorami i ich pochodnymi nie używa się żadnych innych
4. Kontrast tekstu do tła min. 4.5:1, jeśli nie jest spełniony,
korygowana jest jasność tekstu, nie barwa.

# Typografia
Typografia jest głównym elementem projektu. Maksymalnie 2 grubości.
Skala nagłówków ×1.25 (każdy poziom 1.25 raza większy od niższego).
Interlinia tekstu ciągłego 1.6-1.7, nagłówków 1.2. Bez wersalików
w nagłówkach, bez cieni i obrysów tekstu.

# Ilustracje i grafiki
Tylko gdy niosą informację: zrzuty ekranu, diagramy, zdjęcia
produktu. Obrazy w obramowaniu 1px, radius 6px. Bez grafik ozdobnych.

# Animacje
Minimalne: opacity i zmiana koloru. Wejście sekcji przy scrollu
przez opacity 0 -> 1 i przesunięcie w osi Y max 8px. Czas 150-200ms,
ease-out. Bez animacji zapętlonych. prefers-reduced-motion wyłącza
wszystko poza zmianą koloru.

# Dane komponenty
1. Przyciski - główny: wypełnienie Main, tekst w kolorze tła strony.
Drugorzędny: obramowanie 1px w kolorze obramowań, tekst w kolorze
tekstu. Trzeciorzędny: sam tekst Main. Hover głównego: jasność
-6 pkt % w light mode, +6 pkt % w dark mode. Hover drugorzędnego:
tło w kolorze tekstu z przezroczystością 5%.
2. Karty i boxy - tło strony, obramowanie 1px, bez cienia.
Hover (tylko klikalne): obramowanie w kolorze tekstu pomocniczego.
3. Inputy - tło strony, obramowanie 1px, etykieta zawsze nad polem
(bez floating labels). Focus: obramowanie Main.
4. Nawigacja - tło strony, dolne obramowanie 1px, logo po lewej,
maksymalnie 5 linków, CTA po prawej. Sticky bez blur.
5. Akordeony (np. FAQ) - lista oddzielona liniami 1px, bez tła,
animacja wysokości, ikona chevron obraca się o 180°.
6. Ikony - jedna biblioteka, styl outline, grubość linii 1.5px, kolor
tekstu pomocniczego. Używane tylko, gdy pomagają zrozumieć treść.
7. Badge i tagi - obramowanie 1px, bez wypełnienia, tekst w kolorze
tekstu pomocniczego.
8. Sekcje - oddzielane odstępem, dozwolona linia 1px na całą
szerokość contentu.
9. Overlay i modale - overlay Dark z przezroczystością 50%, bez blur.
Modal ma tło strony, obramowanie 1px i jedyny cień na stronie
(Dark z przezroczystością 10%, rozmycie 24px).
10. Focus klawiatury - outline 2px Main z odstępem 2px.