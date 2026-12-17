# Podstawa stylu
Ekspresyjny styl oparty na abstrakcyjnych formach: organiczne
kształty (bloby), figury geometryczne, łuki, linie i wzory.
Kompozycje asymetryczne, elementy mogą na siebie nachodzić
i być obrócone.

Treść (tekst, przyciski, formularze) trzyma się szerokości contentu
z instrukcji globalnych. Kształty dekoracyjne mogą z niej wychodzić
i być przycięte krawędzią ekranu (overflow-x: hidden na body).

Dozwolone: gradienty (liniowe, radialne, nakładające się), blur,
mix-blend-mode, tekstura szumu (grain), obrys tekstu w nagłówkach.
Zakazane: skeuomorfizm, realistyczne zdjęcia jako tła sekcji
i kształty, które zasłaniają treść albo obniżają jej kontrast.

Border-radius zróżnicowany: elementy treści 20px, karty i obrazy
mogą mieć asymetryczny promień (np. 32px 8px 32px 8px).

# Kolory
Barwy (Main, Accent, Light, Dark) pochodzą z instrukcji globalnych.
Odcienie pochodne liczone w HSL, z tym samym odcieniem i saturacją
co kolor bazowy.

# Dark Mode
1. Tło strony - Dark z jasnością -6 pkt %
2. Powierzchnie (karty, boxy, pola) - Dark, nad kształtami
z przezroczystością 80% i backdrop-blur 20px
3. Kształty dekoracyjne - Main, Accent i ich pochodne o jasności
od -20 do +20 pkt %, przezroczystość 40-100%
4. Tekst - Light z jasnością +12 pkt %
5. Tekst pomocniczy - Light z jasnością -15 pkt %

# Light Mode
1. Tło strony - Light z jasnością +14 pkt %
2. Powierzchnie (karty, boxy, pola) - Light z jasnością +17 pkt %,
nad kształtami z przezroczystością 80% i backdrop-blur 20px
3. Kształty dekoracyjne - Main, Accent i ich pochodne o jasności
od -10 do +25 pkt %, przezroczystość 40-100%
4. Tekst - Dark
5. Tekst pomocniczy - Dark z jasnością +20 pkt %

# Both Modes
1. Main i Accent używane śmiało, w dużych płaszczyznach kształtów
dekoracyjnych
2. Gradienty Main -> Accent z interpolacją w oklch
(linear-gradient(in oklch, ...)), żeby przejście nie szarzało.
Dozwolone radialne i nakładające się gradienty.
3. Grain - tekstura szumu na całej stronie, przezroczystość 3-6%
4. Poza tymi kolorami i ich pochodnymi nie używa się żadnych innych
5. Kontrast tekstu do tła min. 4.5:1, mierzony w najgorszym miejscu
(nad kształtem). Jeśli nie jest spełniony, treść dostaje tło
powierzchni albo korygowana jest jasność tekstu, nie barwa.

# Typografia
Nagłówki bardzo duże: H1 w zakresie clamp(3rem, 10vw, 9rem),
letter-spacing -0.03em, interlinia 0.95. Maksymalnie 4 grubości.
Dozwolone mieszanie grubości w jednym nagłówku, pojedyncze słowa
w obrysie (text-stroke 1.5px, wypełnienie przezroczyste) i pionowe
etykiety dekoracyjne. Tekst ciągły zwykły, poziomy i czytelny.

# Ilustracje i grafiki
Rysowane w SVG: bloby, koła, pierścienie, łuki, siatki kropek, fale
i linie. Zdjęcia dozwolone w maskach o organicznych kształtach
(clip-path) albo z nałożonym Main przez mix-blend-mode. Każda sekcja
ma inny układ kształtów, ten sam wzór się nie powtarza.

# Animacje
Ciągłe i wolne: morfing blobów i dryfowanie kształtów w pętli 8-20s,
ease-in-out. Paralaksa kształtów przy scrollu (warstwy z różną
prędkością, max 30% prędkości scrolla). Kształty lekko reagują
na kursor (przesunięcie max 20px). Elementy treści wchodzą przy
scrollu w 400-700ms. Animowane tylko transform, opacity i ścieżki SVG.
prefers-reduced-motion zatrzymuje pętle i paralaksę. Na mobile bez
reakcji na kursor i z ograniczoną paralaksą.

# Dane komponenty
1. Przyciski - główny: wypełnienie Main, tekst w kolorze tła strony,
radius 999px. Hover: scale 1.04 i jasność tła +10 pkt %.
Drugorzędny: obrys 2px Main, tło przezroczyste, przy hover wypełnia
się kolorem Main od lewej.
2. Karty i boxy - wypełnienie kolorem powierzchni, asymetryczny radius,
w rogu mały dekoracyjny kształt (koło lub łuk) w Main albo Accent.
Dozwolony lekki obrót od -2° do 2°, który znika przy hover.
Na mobile bez obrotu.
3. Inputy - wypełnienie kolorem powierzchni, radius 20px, obramowanie
1px w kolorze tekstu z przezroczystością 15%. Focus: obramowanie 2px Main.
4. Nawigacja - pływająca pigułka (radius 999px) odsunięta 16px
od góry, powierzchnia z przezroczystością 80% i backdrop-blur 16px.
5. Akordeony (np. FAQ) - karty z asymetrycznym radiusem, animacja
wysokości, ikona plus obraca się o 45°, otwarta pozycja dostaje
obramowanie 2px Main.
6. Ikony - jedna biblioteka, styl outline, umieszczone w blobie 48px
w kolorze Main z przezroczystością 20%.
7. Badge i tagi - radius 999px, wypełnienie Accent, tekst w kolorze
tła strony, dozwolony obrót od -4° do 4°.
8. Sekcje - każda ma własną kompozycję kształtów w tle, przejścia
między sekcjami falą lub łukiem SVG zamiast prostej krawędzi.
9. Overlay i modale - overlay Dark z przezroczystością 70%
i backdrop-blur 8px. Modal ma wypełnienie kolorem powierzchni
i asymetryczny radius, wejście przez scale 0.9 -> 1 i obrót -2° -> 0.
10. Focus klawiatury - outline 2px Main z odstępem 3px, także
na interaktywnych kształtach.