# Etap 0 — połączenie Klaviyo z Shopify

## Cel

Połączyć istniejące konto Klaviyo z własnym Dev Store. To krok sprawdzający dostępność integracji. Poprawność synchronizacji produktów i zamówień sprawdzimy później na konkretnych danych.

Integracja danych i tracking na stronie to osobne elementy: samo połączenie kont nie potwierdza jeszcze pomiaru oglądanych produktów czy koszyka.

## Wymagania i podział pracy

Masz dostęp do Shopify Admin swojego sklepu oraz do Klaviyo na planie Free. Codex przygotował instrukcję; sam wykonujesz konfigurację i czytasz uprawnienia aplikacji.

### Dodatkowy warunek instalacji — weryfikacja tożsamości

W naszym Dev Store podczas próby instalacji Shopify wyświetliło: „To install third-party apps on a development store, you or the owner of the organization that owns the store needs to verify their identity.” To potwierdzony komunikatem warunek instalacji zewnętrznych aplikacji w tym środowisku.

Jeśli widzisz ten ekran, do kontynuacji potrzebna jest weryfikacja Twojej tożsamości lub właściciela organizacji posiadającej sklep. Przechodzisz ją samodzielnie w procesie Shopify i jego dostawcy weryfikacji. Może obejmować dokument tożsamości i selfie; nie przekazuj ich Codexowi ani nie zapisuj ich w repozytorium. Po potwierdzeniu weryfikacji ponów instalację i autoryzację z istniejącym kontem Klaviyo.

Jeżeli nie chcesz wykonywać tej weryfikacji, pozostawiamy integrację Shopify nieukończoną. Możemy kontynuować pracę z motywem i katalogiem Shopify w dostępnym zakresie, a ćwiczenia Klaviyo przygotować na fikcyjnych danych. Nie oznacza to przetestowania połączenia obu platform.

Źródła: dokładny komunikat Shopify przekazany przez użytkownika oraz [opis procesu weryfikacji partnera](https://help.shopify.com/en/partners/manage-account/verifying-your-identity). Wymóg przy instalacji aplikacji wynika z komunikatu w naszym środowisku; artykuł opisuje sam proces i inne objęte nim działania.

## Zadanie — około 10–15 minut

1. W Klaviyo otwórz **Integrations → Explore apps**, znajdź **Shopify** i wybierz **Install**. Możesz również rozpocząć od kafelka połączenia Shopify na dashboardzie.
2. Wpisz domenę swojego sklepu w formacie `nazwa-sklepu.myshopify.com`. Znajdziesz ją w Shopify Admin w **Settings → Domains**. Tutaj potrzebny jest adres Dev Store; pole Company website z rejestracji konta nie zastępuje adresu integracji.
3. Przejrzyj ustawienia kierunków synchronizacji. Na ten krok pozostaw synchronizację profili **To Shopify** wyłączoną. Jeżeli włączono opcję dopisywania subskrybentów do listy, odznacz ją — listę i zgody przećwiczymy osobno. Dzięki temu obserwujemy najpierw dane przychodzące ze sklepu.
4. Wybierz **Connect to Shopify**. W Shopify sprawdź nazwę sklepu i uprawnienia, następnie wybierz **Install app**. Po powrocie do Klaviyo sprawdź, czy widzisz swoje istniejące konto i właściwy sklep, i potwierdź przez **Integrate**. Nie twórz drugiego konta Klaviyo.
5. Otwórz **Integrations → Shopify** i zanotuj stan połączenia oraz ewentualny błąd.

Na dziś wystarczy potwierdzenie połączenia. Komunikat o wyłączonym **app embed** dotyczy osobnego kroku trackingu w motywie; przepisz go, ale nie traktuj automatycznie jako błędu autoryzacji integracji. Nie aktywuj flow ani kampanii.

Jeśli instalacja wymaga płatnego planu lub pojawi się błąd dostępu, zanotuj komunikat. Sprawdzamy możliwości konkretnego Dev Store, nie zakładamy, że instalacja musi się udać.

## Kryteria zaliczenia

- [x] W Klaviyo widzę połączenie z właściwym sklepem testowym i jego stan bez błędu autoryzacji — użytkownik potwierdził połączenie w rozmowie.
- [x] Potrafię opisać wybrane kierunki synchronizacji — użytkownik potwierdził, że obie omawiane opcje są wyłączone.
- [ ] Rozróżniam potwierdzenie połączenia od potwierdzenia synchronizacji danych i trackingu.

## Jak przedstawić wynik

Napisz stan integracji, czy domena zgadza się z Twoim sklepem i czy pojawił się komunikat o app embed albo inny błąd. Wystarczy opis, bez danych logowania i tokenów.

## Kolejny krok — włączenie app embed

Po potwierdzeniu połączenia użytkownik otrzymał komunikat o wyłączonym app embed. Dodatek w motywie umożliwia działanie formularzy Klaviyo i części trackingu na stronie.

1. Przy komunikacie w Klaviyo wybierz **Turn on**.
2. W otwartym edytorze motywu Shopify przejdź do **App embeds** i włącz **Klaviyo** / **Klaviyo Onsite Javascript**. Pracuj na aktualnym motywie sklepu testowego.
3. Kliknij **Save** w Shopify — samo przestawienie przełącznika nie zapisuje zmiany.
4. Wróć do ustawień integracji Shopify w Klaviyo i odśwież stronę. Sprawdź, czy status dodatku zmienił się na enabled.

- [x] Klaviyo potwierdza włączony app embed po zapisaniu motywu — użytkownik przekazał status „enabled”.

To kryterium konfiguracji dodatku. Test zdarzeń wykonamy oddzielnie. Źródło: [Klaviyo: onsite tracking dla Shopify](https://help.klaviyo.com/hc/en-us/articles/4425956184731).

### Sprawdzenie kierunków synchronizacji

W Klaviyo otwórz **Integrations → Shopify → Sync settings** i odczytaj:

- **From Shopify:** stan opcji **Sync your Shopify email subscribers to Klaviyo** — dotyczy przypisywania subskrybentów ze sklepu do wybranej listy w Klaviyo. Wyłączenie tej opcji nie oznacza wyłączenia całej integracji produktów i zamówień.
- **To Shopify:** stan opcji **Sync Klaviyo profiles to Shopify** — dotyczy przekazywania profili lub ich danych z Klaviyo do sklepu.

Przekaż stan obu opcji (włączone/wyłączone). To sprawdzenie faktycznie zapisanych ustawień; nie zakładamy, że zalecane wcześniej wartości zostały zastosowane.

**Wynik próby:** użytkownik potwierdził, że obie opcje są wyłączone. Przegląd podstawowej konfiguracji zakończony. Pozostaje późniejszy test synchronizacji i trackingu na konkretnych danych.

## Pytanie do omówienia po próbie

Czy stan „połączono” wystarczy, żeby uznać, że każde nowe zamówienie trafia do Klaviyo? Jak można byłoby to sprawdzić?

## Materiały

Instrukcja sprawdzona 4 grudnia 2026 r.:

- [Klaviyo: integracja z Shopify](https://help.klaviyo.com/hc/en-us/articles/115005080407).
- [Klaviyo: dane synchronizowane z Shopify](https://help.klaviyo.com/hc/en-us/articles/115005080447).

Przy tworzeniu katalogu w etapie 1, a następnie laboratorium Klaviyo, wykonamy testy na fikcyjnym produkcie, profilu i zamówieniu. Pusty katalog po świeżym połączeniu nie będzie jeszcze dowodem awarii.
