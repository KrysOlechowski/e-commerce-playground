# Stan do wznowienia pracy

Aktualizacja: 4 grudnia 2026 r. To bieżące podsumowanie, bez historii rozmowy. Zasady pracy: [AGENTS.md](AGENTS.md), mapa nauki: [plan.md](plan.md).

## Gdzie jesteśmy

Etap Shopify, **przed wykonaniem ćwiczenia z metafieldem**. Użytkownik poprosił o zatrzymanie nauki i uproszczenie dokumentacji. Nie potwierdził utworzenia pola ani wpisania wartości.

Następny krok w rozmowie: pomóc utworzyć produktowe `custom.care_instructions` typu Multi-line text (pojedyncza wartość). Użytkownik wpisuje różne teksty testowe dla Monstery i Epipremnum; Fikus pozostaje pusty do testu braku danych. Potem ćwiczenie wyświetlania pola w Liquid. Nie wykonuj konfiguracji ani rozwiązania ćwiczenia za użytkownika.

## Ważne informacje o środowisku

- Domena Dev Store podana przez użytkownika: `e-commerce-learning-lab-store.myshopify.com`.
- Motyw live odczytany przez użytkownika przez CLI: **Horizon**, ID **`204110463353`**. Sprawdź aktualność przed kolejną operacją zmieniającą motyw live.
- Lokalny motyw: `shopify-theme/`, Horizon **4.5.0**. Podgląd korzysta z osobnego motywu development i danych sklepu Shopify.
- CLI **5.2.1** jest lokalną devDependency. Node.js ostatnio sprawdzony: **22.22.3**, npm **10.9.8**. Zależności: `npm ci`.
- Uruchomienie podglądu: `npm run shopify -- theme dev --store e-commerce-learning-lab-store.myshopify.com --path shopify-theme`. Zwykle adres `http://127.0.0.1:9292/`; proces musi działać.
- Lista motywów: `npm run shopify -- theme list --store e-commerce-learning-lab-store.myshopify.com`.
- Logowanie, jeśli potrzebne: `npm run shopify -- auth login`. Hasło witryny jest w Online Store → Preferences → Password protection; nie zapisujemy jego wartości.
- Klaviyo: użytkownik potwierdził **Free**, połączenie Shopify oraz **app embed enabled**.
- Opcje **Sync your Shopify email subscribers to Klaviyo** i **Sync Klaviyo profiles to Shopify** są wyłączone według użytkownika. Nie oznacza to wyłączenia całej synchronizacji produktów/zamówień.
- Robocza marka: **Liść i Doniczka**. Źródło katalogu: `sample-data/products.json`; import Shopify: `sample-data/imports/products-shopify.csv`.
- JSON: `price_grosz` to cena w groszach PLN, `stock` to stan wariantu, SKU identyfikuje wariant. CSV ma ceny w złotych; ilości są przygotowane dla jednej lokalizacji. Kategorie z JSON mapujemy na własne pole **Type**.

## Potwierdzone wyniki

- Użytkownik sam skonfigurował dostęp do paneli i integrację, pobrał Horizon przez CLI i uruchomił podgląd. Pliki motywu są też potwierdzone lokalnie.
- Import: użytkownik potwierdził **5 produktów**; CSV i JSON przygotowane przez Codexa zawierają **7 wariantów**. Ceny Monstery: **79 i 119 zł**.
- Koszyk: **EPI-M niedostępny**, **EPI-S** dodaje się we właściwym rozmiarze i z ceną **39 zł**; 2 sztuki dają **78 zł**.
- Kolekcja „Rośliny zielone”: użytkownik przekazał **Fikus, Sansewieria, Zamiokulkas, Monstera** — skład zgodny z Type w danych.
- Użytkownik rozróżnił Dev Dashboard i Shopify Admin oraz produkt i wariant. SKU było nowym pojęciem; zostało wyjaśnione, utrwalamy je w praktyce.

## Do późniejszej weryfikacji

Brak zgłoszonej bieżącej blokady. Nie potwierdzono jeszcze pełnego porównania wszystkich SKU/stanów, strony kolekcji i automatycznej zmiany jej składu, limitów konkretnego konta Free, rzeczywistej synchronizacji danych do Klaviyo ani pomiaru zdarzeń. Nie było testowego zamówienia ani własnej zmiany Liquid. Wyjaśnienie działania lokalnego podglądu przekazano; samodzielne objaśnienie przez użytkownika pozostaje do sprawdzenia.

Wyniki paneli i testów pochodzą z relacji użytkownika; nie zakładaj bezpośredniej inspekcji kont przez Codexa. Kolejne wyniki aktualizujemy przy uzgodnionym podsumowaniu, bez dopisywania wpisu po każdym komunikacie. Zmiany planu i stanu mają być krótkie; instrukcje ćwiczeń zostają w rozmowie.
