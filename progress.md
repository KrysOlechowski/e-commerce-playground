# Postęp nauki

## Bieżące miejsce

- **Etap:** 0 — warsztat, dane i sprawdzenie dostępu.
- **Aktualne zadanie:** [dostęp do Klaviyo i sprawdzenie planu](labs/00-setup/klaviyo-access.md).
- **Status:** ćwiczenie Shopify zaliczone. Użytkownik potwierdził zalogowanie do Klaviyo i darmowy plan; limity jego bezpłatnego konta nie zostały jeszcze przekazane. Omawiamy liczenie profili i wysyłek na przykładzie płatnego planu.
- **Następny krok:** dokończyć omówienie limitów i potwierdzić limity konta Free, następnie sprawdzić możliwość integracji Shopify. Sam dostęp do konta nie potwierdza synchronizacji.

## Profil startowy

- HTML/CSS/JavaScript i frontend: doświadczenie wskazane w planie źródłowym.
- Shopify — początek nauki: potwierdzony dostęp do sklepu i poprawne zastosowanie rozróżnienia Dev Dashboard / Shopify Admin.
- Praktyka w Shopify, Liquid, Klaviyo, WordPress/WooCommerce, GA4/GTM, SEO/GSC, QA/Postman, SQL/BigQuery i n8n: do doprecyzowania przez użytkownika; nie zakładamy poziomu.

## Stan etapu 0

| Punkt planu | Stan | Co pozostaje |
| --- | --- | --- |
| 0.1 — zasady i punkt startowy | Zasady zapisane przez Codexa | Użytkownik uzupełnia znajomość narzędzi |
| 0.2 — Git i higiena repozytorium | Git na `main`, pierwszy commit materiałów Codexa: `752b691` | Samodzielny przegląd `.gitignore` |
| 0.3 — dostęp do platform | Shopify zaliczone; dostęp do Klaviyo i plan Free potwierdzone przez użytkownika | Limity konkretnego konta, możliwość integracji oraz połączenie motywu |
| 0.4 — fikcyjna marka i model danych | Propozycja marki w README | Uzgodnienie katalogu, wariantów, SKU i scenariuszy |
| 0.5 — wynik etapu i następny krok | W toku | Podsumowanie po weryfikacji dostępu |

## Środowiska

| Element | Potwierdzony stan |
| --- | --- |
| Node.js | v22.22.3 — odczyt lokalny |
| npm | 10.9.8 — odczyt lokalny |
| Git | Lokalne repozytorium na gałęzi `main`, bez skonfigurowanego zdalnego repozytorium |
| Shopify CLI | Nie znaleziono w PATH; nie instalowano |
| Shopify Dev Store | Sklep w Stores oraz Products i Themes w jego Admin potwierdzone przez użytkownika; brak bezpośredniej inspekcji ustawień konta przez Codexa |
| Klaviyo | Użytkownik potwierdził dostęp i darmowy plan; integracja Shopify oraz limity konkretnego konta jeszcze niepotwierdzone |
| Pozostałe narzędzia | Jeszcze niesprawdzane |

## Sesja — 4 grudnia 2026

**Cel:** rozpocząć etap 0 i przygotować pierwsze samodzielne zadanie.

**Wkład Codexa:** odczyt planu, sprawdzenie lokalnego środowiska, przygotowanie zasad, README, dziennika, `.gitignore`, `.env.example`, szablonu laboratorium i instrukcji pierwszego zadania. Sprawdzenie dokumentacji Shopify dotyczącej Dev Store. Inicjalizacja lokalnego Git i przygotowanie pierwszego commita z materiałami startowymi.

**Wkład użytkownika:** rozpoczęcie pracy według planu. Próba zadania i jej rezultat nie zostały jeszcze przekazane.

**Dowody:** pliki w repozytorium, lokalny odczyt wersji Node.js/npm i wynik inicjalizacji Git. Sprawdzono lokalne odsyłacze Markdown oraz ignorowanie przykładowych ścieżek z sekretami i danymi usług; `.env.example` pozostaje widoczny dla Git. Brak dowodów konfiguracji kont lub sklepu.

**Decyzje:** pracujemy jednym zadaniem naraz; nie instalujemy jeszcze CLI. Robocza propozycja marki to „Liść i Doniczka”; dane przygotujemy osobno. Po pierwszym zadaniu uzupełnimy znajomość technologii, bez powtarzania podstaw frontendu.

**Ograniczenia:** brak potwierdzenia kont nie oznacza blokady technicznej. Najpierw potrzebna jest próba użytkownika.

**Następne działanie:** użytkownik otwiera Dev Dashboard i próbuje utworzyć Dev Store według instrukcji. Przekazuje wynik lub etap, na którym utknął.

### Aktualizacja po pierwszej próbie

**Wkład użytkownika:** otworzył Dev Dashboard i przekazał dokładny komunikat: „401: Brak autoryzacji” oraz informację, że konto nie jest powiązane ze sklepami ani organizacjami z dostępem. Ekran oferuje utworzenie organizacji partnerskiej lub przyjęcie zaproszenia.

**Wkład Codexa:** uzupełnienie instrukcji o brakujący krok organizacji partnerskiej i sprawdzenie dokumentacji programu oraz uprawnień. Pierwotna instrukcja nie opisywała tego warunku dla nowego konta.

**Wniosek:** najpierw tworzymy własną organizację, a potem ponawiamy wejście do Dev Dashboard. Nie potwierdzono jeszcze utworzenia organizacji ani sklepu. Nie przechodzimy na WooCommerce po pierwszym komunikacie, ponieważ mamy konkretny krok do sprawdzenia.

**Dowód:** komunikat przekazany przez użytkownika; brak bezpośredniego wglądu Codexa w konto. Formularz tworzenia organizacji wymaga logowania — nie zakładamy jego aktualnych pól.

**Następne działanie:** użytkownik przechodzi przez link „Utwórz nową organizację partnerską” i zgłasza, czy uzyskał dostęp do Dev Dashboard, lub podaje opcje formularza, jeśli potrzebuje pomocy w wyborze.

### Aktualizacja po powrocie do Dev Dashboard

Użytkownik zgłosił wejście do Shopify Admin, poprosił o wyjaśnienie różnicy między panelami i o sposób powrotu do Dev Dashboard. Po podaniu bezpośredniego linku odpowiedział „zrobione”. Traktujemy to jako potwierdzenie powrotu do panelu, bez zaliczania całego ćwiczenia. Nie mamy jeszcze jednoznacznego potwierdzenia typu sklepu, sekcji Products/Themes ani samodzielnego wyjaśnienia różnicy między panelami.

**Następne działanie:** sprawdzić istniejący sklep na liście Stores oraz dostęp do Products i Themes w jego Admin.

### Potwierdzenie sklepu i sekcji Admin

Na prośbę o sprawdzenie sklepu w Stores i sekcji Products oraz Online Store → Themes użytkownik odpowiedział „jest wszystko”. W pliku ćwiczenia użytkownik zaznaczył wszystkie trzy kryteria zaliczenia; zachowujemy te zmiany. Codex sprawdzi jeszcze rozróżnienie paneli na krótkich przykładach i przygotuje zadanie dostępu do Klaviyo. Cały punkt 0.3 pozostaje otwarty.

### Zaliczenie pierwszego ćwiczenia i przejście do Klaviyo

**Wkład użytkownika:** prawidłowo wskazał „Produkty → dodaj produkt” dla dodania rośliny i ceny oraz „Dev dashboard → utwórz sklep” dla nowego sklepu testowego. Pierwszą odpowiedź przyjmujemy jako ścieżkę w Shopify Admin. Razem z wcześniejszym potwierdzeniem dostępu spełnia to trzy kryteria ćwiczenia Shopify.

**Wkład Codexa:** sprawdzenie odpowiedzi, weryfikacja oficjalnej dokumentacji bezpłatnego planu Klaviyo i przygotowanie kolejnego małego zadania. Nie zakładano konta ani nie łączono integracji za użytkownika.

**Następne działanie:** wykonać `labs/00-setup/klaviyo-access.md` i przekazać stan konta oraz limity. Dokumentacja wskazuje 250 aktywnych profili i 500 wysyłek miesięcznie w planie free email; nie jest to dowód planu konkretnego konta ani działania synchronizacji Shopify.

### Dostęp do Klaviyo i pytanie o koszty

Użytkownik potwierdził: „zalogowałem się i mam darmowy plan”. Zaliczone dwa kryteria dostępu na podstawie relacji użytkownika. Nie potwierdzono jeszcze limitów jego konta ani integracji. Podczas rejestracji pytał o użycie własnego projektu Nature Lens w polu Company website; dopuszczono ten adres tymczasowo, ze zmianą na adres sklepu później. Nie mamy potwierdzenia, jaki adres ostatecznie wpisał.

Użytkownik zapytał, czy 5 000 miesięcznych wysyłek za 20 USD nie jest zbyt małym limitem dla sklepu z tysiącami użytkowników. Codex sprawdził cennik i zasady rozliczeń: próg Email za 20 USD obejmuje 500 aktywnych profili i 5 000 wysyłek; większe bazy mają wyższe progi. Omawiane pojęcia: odwiedzający sklep, aktywny profil rozliczeniowy, kampania i pojedyncza wysyłka. To wyjaśnienie modelu kosztów, bez zakupu planu.
