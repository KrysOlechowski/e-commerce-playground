# Postęp nauki

## Bieżące miejsce

- **Etap:** 0 — warsztat, dane i sprawdzenie dostępu.
- **Aktualne zadanie:** [dostęp do Shopify Dev Store](labs/00-setup/README.md).
- **Status:** materiały przygotowane; oczekujemy na próbę użytkownika.
- **Następny krok po próbie:** omówić wynik, uzupełnić profil umiejętności i kontynuować sprawdzenie dostępu do Klaviyo. Shopify CLI dopiero po potwierdzeniu sklepu.

## Profil startowy

- HTML/CSS/JavaScript i frontend: doświadczenie wskazane w planie źródłowym.
- Praktyka w Shopify, Liquid, Klaviyo, WordPress/WooCommerce, GA4/GTM, SEO/GSC, QA/Postman, SQL/BigQuery i n8n: do doprecyzowania przez użytkownika; nie zakładamy poziomu.

## Stan etapu 0

| Punkt planu | Stan | Co pozostaje |
| --- | --- | --- |
| 0.1 — zasady i punkt startowy | Zasady zapisane przez Codexa | Użytkownik uzupełnia znajomość narzędzi |
| 0.2 — Git i higiena repozytorium | Git zainicjalizowany na `main`; pliki przygotowane do pierwszego commita | Samodzielny przegląd `.gitignore`; wynik commita potwierdza historia Git |
| 0.3 — dostęp do platform | Zadanie Shopify przygotowane | Próba użytkownika; później sprawdzenie Klaviyo |
| 0.4 — fikcyjna marka i model danych | Propozycja marki w README | Uzgodnienie katalogu, wariantów, SKU i scenariuszy |
| 0.5 — wynik etapu i następny krok | W toku | Podsumowanie po weryfikacji dostępu |

## Środowiska

| Element | Potwierdzony stan |
| --- | --- |
| Node.js | v22.22.3 — odczyt lokalny |
| npm | 10.9.8 — odczyt lokalny |
| Git | Lokalne repozytorium na gałęzi `main`, bez skonfigurowanego zdalnego repozytorium |
| Shopify CLI | Nie znaleziono w PATH; nie instalowano |
| Shopify Dev Store | Dostęp niepotwierdzony |
| Klaviyo | Dostęp i zakres bezpłatnego konta niepotwierdzone |
| Pozostałe narzędzia | Jeszcze niesprawdzane |

## Sesja — 4 grudnia 2026

**Cel:** rozpocząć etap 0 i przygotować pierwsze samodzielne zadanie.

**Wkład Codexa:** odczyt planu, sprawdzenie lokalnego środowiska, przygotowanie zasad, README, dziennika, `.gitignore`, `.env.example`, szablonu laboratorium i instrukcji pierwszego zadania. Sprawdzenie dokumentacji Shopify dotyczącej Dev Store. Inicjalizacja lokalnego Git i przygotowanie pierwszego commita z materiałami startowymi.

**Wkład użytkownika:** rozpoczęcie pracy według planu. Próba zadania i jej rezultat nie zostały jeszcze przekazane.

**Dowody:** pliki w repozytorium, lokalny odczyt wersji Node.js/npm i wynik inicjalizacji Git. Sprawdzono lokalne odsyłacze Markdown oraz ignorowanie przykładowych ścieżek z sekretami i danymi usług; `.env.example` pozostaje widoczny dla Git. Brak dowodów konfiguracji kont lub sklepu.

**Decyzje:** pracujemy jednym zadaniem naraz; nie instalujemy jeszcze CLI. Robocza propozycja marki to „Liść i Doniczka”; dane przygotujemy osobno. Po pierwszym zadaniu uzupełnimy znajomość technologii, bez powtarzania podstaw frontendu.

**Ograniczenia:** brak potwierdzenia kont nie oznacza blokady technicznej. Najpierw potrzebna jest próba użytkownika.

**Następne działanie:** użytkownik otwiera Dev Dashboard i próbuje utworzyć Dev Store według instrukcji. Przekazuje wynik lub etap, na którym utknął.
