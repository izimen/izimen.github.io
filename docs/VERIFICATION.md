<!-- generated-by: gsd-doc-writer -->
# Kontrola strony powitalnej

Otwórz [index.html](../index.html) w przeglądarce. Plik ładuje [style.css](../style.css) i [script.js](../script.js) z tego samego katalogu. Nie wymaga instalacji pakietów.

## Układ na różnych ekranach

| Szerokość okna | Oczekiwany wygląd |
| --- | --- |
| Powyżej 768 px | W tle widać trzy dekoracyjne koła. |
| Od 481 do 768 px | Koła znikają, a nagłówek ma rozmiar `3rem`. |
| Do 480 px | Nagłówek ma rozmiar `2rem` i odstęp między literami 1 px. |

## Diagnoza animacji

- Jeśli brakuje tła, sprawdź obecność `#particles` przed załadowaniem skryptu. Powinno w nim powstać 50 elementów `.particle`.
- Po zatrzymaniu myszy ślad w `body` znika po około sekundzie. Iskry wewnątrz `.container` nadal powstają co 300 ms i znikają po dwóch sekundach.
- Jeśli litery pozostają nieruchome, sprawdź elementy `span` w `#text`. Skrypt przypisuje im animację `wave`, której definicji `@keyframes` obecnie brakuje w arkuszu. Ruch całego kontenera zapewnia osobna animacja `float-container`.
