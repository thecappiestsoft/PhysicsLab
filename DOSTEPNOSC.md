# Dostępność: PhysicsLab

Cel: WCAG 2.2, poziom AA. Wzorzec: cappy-a11y v1.
Ostatni przegląd: 2026-12-27 (axe-core w Chrome, skrypt przechodzący ekran startowy klawiszem Tab, szerokość 320 px czyli powiększenie 400%).

Czytnik ekranu (NVDA) i test ręczny: jeszcze nie wykonane.

Błędy WCAG w axe przed i po poprawkach: 596 → 0. Liczone łącznie na 152 ekranach, po polsku i angielsku, przy 1280 i 320 px. Test automatyczny wykrywa tylko część problemów.

## Spełnione

- [x] Jest link „Przejdź do treści” (2.4.1), główny obszar strony, nagłówek główny (1.3.1)
- [x] Język strony zmienia się razem z PL/EN (3.1.1)
- [x] Klawisz Tab na ekranie startowym przechodzi przez 46 elementów i wraca na początek. Każdy ma nazwę (2.1.1, 2.1.2, 4.1.2)
- [x] Test axe nie znalazł za słabego kontrastu tekstu na sprawdzonych ekranach (1.4.3)
- [x] Każda z 36 symulacji ma opis słowami: co pokazuje i jakie są aktualne odczyty (1.1.1)
- [x] Wskaźnik z klawiatury: na obszarze rysowania Enter go włącza, strzałki prowadzą, spacja przytrzymuje, więc da się rysować i przeciągać bez myszy (2.1.1, 2.5.7). Sprawdzone w 5 z 6 symulacji z przeciąganiem
- [x] Przyciski wyglądu i logo mają nazwy, a wybrane przyciski stan
- [x] Menu i tabele mieszczą się na wąskim telefonie
- [x] Klawiatura na dalszych ekranach: skrypt przeszedł klawiszem Tab wszystkie 36 symulacji. Nigdzie się nie zaciął, a każdy element ma nazwę (2.1.1, 2.1.2, 4.1.2)
- [x] „Wykres słowami” pod wykresem: najmniejsza i największa wartość oraz tabela do 12 punktów na serię (1.1.1). Sprawdzone we wszystkich 36 symulacjach
- [x] Wskaźnik z klawiatury czyta aktualne odczyty. Indukcja też działa: najpierw wybierz ruch ręczny

## Do zrobienia

- [ ] Test z NVDA i ręczny test klawiaturą.
- [ ] Okna: na sprawdzonych ekranach skrypt żadnego nie otworzył, więc zamykania klawiszem Esc nie potwierdził.

## Zgłaszanie problemów

Problemy z dostępnością: zakładka Issues w tym repozytorium albo kontakt przez cappysoft.pl.
