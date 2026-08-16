# 🎓 Trener Angielskiego

Aplikacja do nauki **mówienia** po angielsku — działa w przeglądarce (Chrome/Edge), bez instalacji.

**Demo:** otwórz `index.html` lub wejdź na stronę GitHub Pages tego repozytorium.

## Tryby

- 🎭 **Scenariusze** — odgrywasz na głos dialogi (kawiarnia, lotnisko, hotel, zakupy, rozmowa o pracę, small talk, lekarz). Aplikacja mówi swoją kwestię, Ty odpowiadasz do mikrofonu, a program ocenia każde słowo.
- 🗣️ **Wymowa** — trening trudnych dźwięków (*th*, *w/v*), słów i całych zdań: posłuchaj → powtórz → wynik.
- 🤖 **Rozmowa z Claude** — swobodna rozmowa głosowa z AI-korepetytorem, który odpowiada głosem, poprawia błędy i podtrzymuje rozmowę. Wymaga własnego klucza API Anthropic (klucz zapisuje się wyłącznie w Twojej przeglądarce).

## Technika

Jeden plik HTML — Web Speech API (rozpoznawanie i synteza mowy) + Anthropic Messages API (tryb rozmowy). Zero backendu, zero zależności.
