# Claude Design Instructions

Zestaw instrukcji `.md` dla Claude Design. Dołączasz je do promptu, a designer dostaje jasne zasady: paletę, styl, układ strony i warianty sekcji. W efekcie projekty są spójne i przewidywalne zamiast generycznych.

## Przykład
 
Landing page frameworka [FSWeb](https://github.com/0stv0/fsweb): styl tech z dodatkami z neo-brutalism.
 
![Landing page FSWeb wygenerowany z instrukcjami](media/example.png)
 
<details>
<summary>Prompt i użyte pliki</summary>
 
Pliki:
 
```
design-global.md
styles/tech-style.md
styles/neo-brutalism-style.md
layouts/layout-devtool.md
hero/product-hero.md
about/deco-anim-about.md
```

Prompt:
 
```
Zaprojektuj landing page dla FSWeb, frameworka HTTP do Kotlina opartego na adnotacjach.
 
O projekcie:
- działa na wbudowanym serwerze JDK (com.sun.net.httpserver), bez zewnętrznego serwera
- kontrolery i trasy definiowane adnotacjami, wykrywane automatycznie przez skanowanie classpath
- konfiguracja z pliku .env, logowanie przez SLF4J i Logback
- open source, licencja MIT, wersja 0.1 beta
 
Styl: mieszanka tech i neo-brutalism. Styl bazowy to tech, z neo-brutalism weź tylko
grube obramowania, twarde cienie bez rozmycia i efekt markera na jednym słowie
w nagłówku. W konfliktach wygrywa tech.
 
W hero pokaż kod kontrolera z adnotacjami, a obok odpowiedź HTTP.
```
 
</details>

## Struktura

```
design-global.md   zasady globalne, dołączany zawsze
styles/            8 stylów: flat, modern, clean, abstract, neo-brutalism, luxury, playful, tech
layouts/           7 układów: saas, devtool, local-business, portfolio, agency, product, event
hero/              7 rodzajów hero: 3d, 2d, typography, photo, video, product, interactive
about/             6 rodzajów about: deco-anim, story, stats, timeline, team, values
pages/             10 podstron: products, product-detail, projects, case-study, blog,
                   article, pricing, contact, docs, 404
```

## Jak używać

1. Zawsze dołącz `design-global.md`.
2. Dodaj jeden styl i jeden layout.
3. Dodaj pliki sekcji i podstron, których potrzebujesz (jeden plik na sekcję).
4. Napisz krótki prompt: co to za strona, dla kogo, najważniejsze fakty.

Poza `design-global.md` każdy plik jest opcjonalny. Jeśli czegoś brakuje, designer dobiera to sam.

Przykład dla landing page frameworka:

```
design-global.md
styles/tech-style.md
layouts/layout-devtool.md
hero/product-hero.md
about/deco-anim-about.md
```

## Pierwszeństwo

Gdy instrukcje się różnią, obowiązuje kolejność:

1. Prompt wygrywa ze wszystkimi plikami
2. Barwy zawsze z `design-global.md`
3. Wygląd z pliku stylu
4. Kolejność sekcji z layoutu
5. Układ sekcji i podstron z ich plików

## Paleta

Cała paleta wynika z jednego koloru głównego, metodą Golden Ratio (wartości w HSL):

| Kolor  | Reguła                              | Przykład  |
|--------|-------------------------------------|-----------|
| Main   | kolor główny                        | `#24B3A7` |
| Accent | odcień − 137.5°, jasność × 0.95     | `#AA7722` |
| Light  | saturacja × 0.382, jasność 81%      | `#C2DBD9` |
| Dark   | jasność × 0.382                     | `#0E4440` |

## Mieszanie stylów

Przy dwóch plikach stylu designer wybierze jeden. Żeby je połączyć, napisz w prompcie, który styl jest bazowy i co wziąć z drugiego:

```
Styl bazowy: tech. Z neo-brutalism weź tylko grube obramowania i twarde cienie.
```

## Output

Po skończeniu designer odsyła użytą paletę, kolory borderów, użyte pliki z wybranymi wariantami i listę odstępstw. Od razu widać, czy instrukcje zadziałały.