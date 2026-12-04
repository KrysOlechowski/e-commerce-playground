# Postęp nauki

## Bieżące miejsce

- **Etap:** 0 — warsztat, dane i sprawdzenie dostępu.
- **Aktualne zadanie:** [połączenie Klaviyo z Shopify](labs/00-setup/klaviyo-shopify.md).
- **Status:** użytkownik potwierdził połączenie Klaviyo z Shopify i status app embed „enabled”. Konfiguracja połączenia i dodatku potwierdzona relacją użytkownika; poprawność synchronizacji danych i pomiaru zdarzeń jeszcze niesprawdzona.
- **Następny krok:** użytkownik odczytuje stan opcji synchronizacji subskrybentów ze sklepu do listy Klaviyo oraz profili Klaviyo do Shopify. Po tym zamykamy przegląd ustawień; testy na konkretnych danych wykonamy po przygotowaniu katalogu.

## Profil startowy

- HTML/CSS/JavaScript i frontend: doświadczenie wskazane w planie źródłowym.
- Shopify — początek nauki: potwierdzony dostęp do sklepu i poprawne zastosowanie rozróżnienia Dev Dashboard / Shopify Admin.
- Praktyka w Shopify, Liquid, Klaviyo, WordPress/WooCommerce, GA4/GTM, SEO/GSC, QA/Postman, SQL/BigQuery i n8n: do doprecyzowania przez użytkownika; nie zakładamy poziomu.

## Stan etapu 0

| Punkt planu | Stan | Co pozostaje |
| --- | --- | --- |
| 0.1 — zasady i punkt startowy | Zasady zapisane przez Codexa | Użytkownik uzupełnia znajomość narzędzi |
| 0.2 — Git i higiena repozytorium | Git na `main`, pierwszy commit materiałów Codexa: `752b691` | Samodzielny przegląd `.gitignore` |
| 0.3 — dostęp do platform | Shopify, konto Klaviyo Free, połączenie obu platform i app embed enabled potwierdzone przez użytkownika | Odczyt ustawień synchronizacji, limity konkretnego konta oraz później połączenie motywu przez CLI |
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
| Klaviyo | Połączenie Shopify i app embed enabled potwierdzone przez użytkownika. Synchronizacja na konkretnych danych i tracking jeszcze niesprawdzone; limity konta Free nieprzekazane |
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

### Powrót do konfiguracji — integracja Shopify

Po omówieniu alternatyw użytkownik wrócił do ćwiczenia i potwierdził: jest na dashboardzie Klaviyo, integracji Shopify jeszcze nie klikał. Codex przygotował `labs/00-setup/klaviyo-shopify.md` na podstawie aktualnej dokumentacji. Zadanie obejmuje instalację i autoryzację połączenia; app embed, tracking oraz weryfikacja rzeczywistych danych integracji pozostają do kolejnych ćwiczeń.

**Decyzja ćwiczeniowa:** najpierw obserwujemy dane przychodzące z Shopify. Synchronizacja profili do Shopify oraz przypisywanie subskrybentów do list pozostają wyłączone na tym kroku; omówimy je przy profilach i zgodach. Nie utworzono ani nie zatwierdzono żadnego połączenia za użytkownika.

**Następne działanie:** użytkownik wykonuje instrukcję i przekazuje stan integracji lub dokładny komunikat blokady. Nie oznaczamy punktu 0.3 jako ukończonego.

### Ekran weryfikacji tożsamości przy próbie instalacji

**Próba użytkownika:** Shopify → Install w Klaviyo przekierowało do admin.shopify.com z komunikatem „Verify your identity. Keep your account secure by verifying your identity with Stripe, our trusted payments partner.”

**Weryfikacja dokumentacji:** Shopify opisuje weryfikację tożsamości partnera, obejmującą dokument i selfie, przy niektórych działaniach. Artykuł wymienia żądania dostępu współpracownika i klucze Catalog API, więc nie dowodzi, że ten ekran jest obowiązkowym etapem instalacji Klaviyo we własnym Dev Store. Źródło: https://help.shopify.com/en/partners/manage-account/verifying-your-identity.

**Stan:** przyczyna i kontekst ekranu do wyjaśnienia. Nie potwierdzono weryfikacji tożsamości, zakupu, konfiguracji płatności ani zainstalowania aplikacji. Następny krok to podanie przez użytkownika samej ścieżki adresu (bez parametrów/tokenów) i nazw przycisków. Nie prosimy o dokumenty ani selfie w rozmowie.

### Potwierdzenie wymogu instalacji aplikacji

Użytkownik przekazał pełniejszy komunikat „Identity verification required”, który wprost wymaga weryfikacji użytkownika lub właściciela organizacji posiadającej sklep, aby instalować zewnętrzne aplikacje na development store. To rozstrzyga wcześniejszą niepewność; nie potrzebujemy już ścieżki adresu do rozpoznania przyczyny. Wymóg wynika z komunikatu Shopify w tym środowisku, nie z ograniczeń darmowego planu Klaviyo.

Codex uzupełnił instrukcję o ten warunek. Weryfikacja dokumentu i selfie pozostaje czynnością użytkownika poza rozmową. Nie potwierdzono jej wykonania ani instalacji aplikacji. Jeżeli użytkownik rezygnuje z weryfikacji, integracja pozostaje niezaliczona, a nauka może trwać w dostępnym zakresie na fikcyjnych danych.

### Połączenie Shopify potwierdzone — app embed wyłączony

Użytkownik zgłosił: „mam już połączenie z shopify” i przekazał komunikat o wyłączonym Klaviyo app embed oraz konieczności zapisania zmiany w Shopify theme editor. Zaliczone kryterium połączenia na podstawie relacji użytkownika. Nie wnioskujemy z tego, jakie czynności dotyczące tożsamości wykonał; nie zapisujemy dokumentów ani danych weryfikacyjnych.

Codex przygotował następny mały krok: włączenie dodatku w motywie i sprawdzenie zielonego statusu w Klaviyo. Źródło: https://help.klaviyo.com/hc/en-us/articles/4425956184731. Sam zielony status nie będzie jeszcze dowodem poprawnego pomiaru zdarzeń ani synchronizacji zamówień.

### App embed enabled

Użytkownik potwierdził „jest enabled”. Kryterium włączenia dodatku zaliczone na podstawie relacji użytkownika. Codex uzupełnił instrukcję o odczyt dwóch opcji w Sync settings: przypisywania subskrybentów Shopify do listy Klaviyo i synchronizacji profili Klaviyo do Shopify. Wartości tych opcji nie zostały jeszcze przekazane; nie przypisujemy im domyślnego stanu.
