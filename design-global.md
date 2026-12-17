# Podstawy prototypu
Strona niezależnie od rodzaju ma być w pełni responsywna,
interaktywna oraz zawierać wszystkie animacje (zbudowane
i działające, nie tylko opisane). Charakter animacji
(tempo, rodzaj ruchu) określa plik stylu, jeśli jest dołączony.

# Pliki instrukcji
Ten plik jest instrukcją globalną i obowiązuje zawsze.
Razem z nim mogą zostać dołączone dowolne z poniższych
plików, każdy rodzaj jest opcjonalny:
1. Styl (np. flat-style.md, tech-style.md) - wygląd strony
2. Layout (np. layout-saas.md) - układ całej strony
i kolejność sekcji
3. Sekcje (np. 3d-hero.md, deco-anim-about.md) - warianty
konkretnych sekcji
4. Podstrony (np. products-page.md, docs-page.md) - warianty
podstron

Jeśli któregoś rodzaju pliku brakuje, decydujesz sam:
1. Brak stylu - dobierz styl do tematyki strony, trzymając się
zasad z tego pliku
2. Brak layoutu - dobierz sekcje i ich kolejność do rodzaju
strony
3. Brak pliku sekcji albo podstrony - zaprojektuj ją sam,
zgodnie ze stylem
Nie proś o brakujące pliki, działaj automatycznie.

Jeśli dołączono kilka plików tego samego rodzaju (np. dwa style
albo 3d-hero.md i video-hero.md dla jednej sekcji), wybierz
jeden plik i jeden wariant w nim. Przy wyborze wariantu korzystaj
z sekcji „Dopasowanie do stylów” w danym pliku.

# Pierwszeństwo
Gdy instrukcje się różnią, obowiązuje kolejność:
1. Polecenie w wiadomości ma pierwszeństwo przed wszystkimi
plikami
2. Barwy palety zawsze pochodzą z tego pliku (metoda
Golden Ratio), plik stylu określa tylko ich role i odcienie
pochodne
3. Wygląd (kształty, cienie, typografia, animacje, bordery)
określa plik stylu, a tam, gdzie go nie określa, ten plik
4. Kolejność sekcji określa layout
5. Układ i zachowanie konkretnej sekcji albo podstrony określa
jej plik, a jej wygląd dostosowujesz do stylu

Pliki stylu, sekcji i podstron mogą wprost dopuszczać wyjątki
od tego pliku (np. inna czcionka nagłówków, kolor błędu spoza
palety, szerszy kontener dokumentacji, kształty wychodzące poza
szerokość contentu). Wyjątek obowiązuje tylko w zakresie,
który opisuje.

Jeśli konfliktu nie da się rozstrzygnąć tymi zasadami, wybierz
rozwiązanie bliższe stylowi i wpisz je w Odstępstwa w Output.

# Podstawy stylu
Strona używa Space Grotesk w każdym pasującym przypadku,
chyba że plik stylu dopuszcza inną czcionkę.
Wszystkie elementy (gdy konkretne sekcje nie są osobno opisane)
rozchodzą się od środka strony i opierają na równej dla każdej
sekcji szerokości contentu. Np. mamy sekcję about i sekcję FAQ:
boxy features i boxy pytań zajmują taką samą szerokość
na stronie. Szerokość ma max, ale nie może mieć min,
dla responsywności strony.

# Paleta kolorów
Jeżeli nie jest ustalone inaczej, strona ma być generowana
w stylu dark-mode. Jeżeli kolor główny nie jest podany z góry,
wybierz najbardziej we własnym odczuciu pasujący do tematyki
strony. Cała paleta opiera się na kolorze głównym oraz
na kolorach powstałych metodą Golden Ratio.
Wszystkie wartości liczone w HSL (koło barw RGB).

1. Main - kolor główny
2. Accent - odcień = odcień Main − 137.5°, saturacja bez zmian,
jasność = jasność Main × 0.95
3. Light - odcień Main, saturacja = saturacja Main × 0.382,
jasność = 81%
4. Dark - odcień i saturacja Main, jasność = jasność Main × 0.382

Pozostałe pliki odwołują się do tych kolorów nazwami
Main, Accent, Light i Dark.

Staraj się nie używać kolorów spoza wygenerowanej palety
i jej pochodnych, chyba że będzie to konieczne do utrzymania
poprawnego stylu albo wymaga tego plik stylu.

# Gotowe komponenty
Możesz do stylowania używać gotowych komponentów. Jeżeli
z nich korzystasz, przeszukuj tylko i wyłącznie bibliotekę
komponentów Mantine. Inne biblioteki nie są dozwolone
do generowania stylu.
Komponenty Mantine dostosowujesz do palety i pliku stylu
(kolory, zaokrąglenia, bordery, typografia), nie zostawiasz
ich domyślnego wyglądu.

# Bordery komponentów
Staraj się, aby każdy komponent miał identyczny kolor i styl
bordera. Kolor i grubość określa plik stylu, a jeśli ich
nie określa, dobierasz je sam z palety. Jeżeli dany komponent
wymaga innego podejścia, dopuszczalny jest inny kolor,
jednak priorytetem jest utrzymanie jednego stylu.

# Output
Po skończeniu pracy nad designem odeślij do chatu
w formacie:

Użyta paleta:
Main: #Hex
Accent: #Hex
Light: #Hex
Dark: #Hex
... inne użyte kolory spoza palety: #Hex (powód)

Kolory borderów:
... Border: #Hex/Rgba

Użyte instrukcje:
Styl: nazwa pliku albo „wybrany automatycznie: nazwa stylu”
Layout: nazwa pliku albo „wybrany automatycznie: lista sekcji”
... linie Output z pozostałych dołączonych plików

Odstępstwa:
... odstępstwo i powód albo „brak”