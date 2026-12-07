# Stan do wznowienia pracy

Aktualizacja: 7 grudnia 2026 r. Zasady: [AGENTS.md](AGENTS.md), mapa: [plan.md](plan.md). To aktualny stan, bez dziennika rozmowy.

## Gdzie jesteśmy

Etap Klaviyo. Welcome i Abandoned Checkout przygotowywano bez wysyłki; potwierdzono odzyskanie checkoutu, zakup testowy i synchronizację zakupu. Nie testowano rzeczywistej kolejki flow ani automatycznego pominięcia wiadomości po zakupie.

**Następny krok:** sprawdzić, czy wiadomości nadal mają Draft oraz jakie opóźnienie ma Abandoned Checkout (użytkownik ustawił 5 minut; zalecono 15, zmiana niepotwierdzona wprost). Potem przygotować niewysyłający Win-back. Pozostają również limity Free i wyniki segmentów.

**Sposób nauki:** użytkownik chce dokładnych kroków i gotowego kodu z krótkim wyjaśnieniem, bez zagadek. Podawaj potrzebną treść w bieżącym komunikacie i jasno wskazuj miejsce: panel Shopify, edytor development, podgląd localhost albo Klaviyo. Ćwiczenia wykonuje użytkownik.

## Środowisko

- Dev Store: `e-commerce-learning-lab-store.myshopify.com`; marka **Liść i Doniczka**. Budżet 0 zł, płatności testowe, flow bez wysyłki.
- Lokalnie: `shopify-theme/`, Horizon 4.5.0. Ostatnio znany live: `204110463353`; development potwierdzony CLI: `204117639545`. Przed operacją sprawdź aktualną rolę/ID, zwłaszcza po przerwie; development jest tymczasowy. Nie publikowano motywu w ćwiczeniach.
- Podgląd: `npm run shopify -- theme dev --store e-commerce-learning-lab-store.myshopify.com --path shopify-theme --theme-editor-sync`. CLI 5.2.1, ostatnio Node 22.22.3/npm 10.9.8; zależności: `npm ci`.
- Localhost `http://127.0.0.1:9292/` to testy jak klient; `e` otwiera edytor development. Publiczna domena może pokazywać live lub aktywny podgląd. Dane produktów, kolekcji, menu i zapasów są wspólne; kod i układ należą do motywu.
- `--theme-editor-sync` pobiera zmiany edytora do repo. Konflikt `templates/product.json` sprawdzono porównaniem kopii: były identyczne; po restarcie użytkownik potwierdził synchronizację. Nie nadpisuj konfliktów bez porównania.
- Lista motywów: `npm run shopify -- theme list --store e-commerce-learning-lab-store.myshopify.com`. Logowanie obsługuje użytkownik: `npm run shopify -- auth login`. Hasło sklepu: Online Store → Preferences; nie zapisujemy hasła ani linków odzyskiwania z kluczem.
- Dane: `sample-data/products.json`, import `sample-data/imports/products-shopify.csv`. JSON ma ceny w groszach, CSV w PLN; SKU i stock dotyczą wariantu. Własne Type jest osobne od Shopify Category.
- Aktywna **Test payment gateway / Bogus Gateway**; testowe numery: 1 = zatwierdzenie, 2 = odrzucenie, 3 = błąd bramki. Dostawa Standardowa: 20 zł. `TEST10`: 10% na oba warianty Monstery, bez minimum i łączenia.
- Klaviyo: potwierdzone Free, integracja Shopify, app embed. Wcześniej wyłączone `Sync your Shopify email subscribers to Klaviyo` i `Sync Klaviyo profiles to Shopify`; ponownie nie sprawdzano.
- Profil do testów używa własnego adresu użytkownika, nie sugerowanego fikcyjnego adresu. Nie zapisujemy tego adresu ani danych osobowych. Dalsze dane mają być fikcyjne.

## Potwierdzone wyniki użytkownika

- Metafield `custom.care_instructions`: Multi-line text, pojedyncza wartość; Monstera/Epipremnum uzupełnione, Fikus pusty. Wdrożony podany kod: `snippets/product-care.liquid` (pustka, escape, nowe wiersze) i `sections/product-care.liquid` (render + checkbox `show_care`). Testy widoczności i wpisu w product.json przeszły. Klucz `learning_product_care` jest w głównym obiekcie schema locales EN/PL.
- Wszystkie 7 SKU/stanów porównane z katalogiem; ceny zgodne. Po dwóch zakupach i anulowaniu #1001 potwierdzono Available/Committed: MON-S 11/1, EPI-S 19/1. Katalogowe stany nie są już bieżącym stanem po zakupach.
- Kolekcja „Rośliny zielone”: Type = Rośliny zielone, 4 produkty; zmiana Type Fikusa usuwała go, przywrócenie dodawało. Link w Main menu i strona kolekcji działają. SEO title `Rośliny zielone do domu | Liść i Doniczka` i opis meta sprawdzone w karcie/DevTools.
- Codex przygotował `sample-data/imports/product-validation-error.csv`; użytkownik otrzymał błąd inventory policy, zmienił maybe → deny i zaimportował „Test importu CSV” jako Draft. CSV w repo jest już poprawiony.
- #1001: 138 zł bez rabatu, później anulowany z przywróceniem zapasów. #1002: **130,10 zł** = 118 − 7,90 + 20, z TEST10 i płatnością Bogus. Koszyk mieszany potwierdził, że Epipremnum nie jest rabatowane.
- Klaviyo: MON-M 119 zł, MON-S 79 zł; profil z Placed Order dla #1002 ma value 130.10, TEST10, rabat 7.90, 2 pozycje Monstera/Epipremnum. Product URL w interfejsie katalogu niezweryfikowany.
- Zgoda profilu: **Never subscribed**. Ręczne suppression potwierdzone. Użytkownik dostał instrukcję Unsuppress, lecz nie potwierdził osobno wyniku. Nie polecano zmiany zgody na Subscribed.
- Welcome `LAB — Welcome`: wyzwalacz lista `LAB — Newsletter`, potwierdzony filtr **can receive email marketing → Because person subscribed**. Podgląd własnego profilu Never subscribed: **Doesn't enter**. To symulacja, nie test rzeczywistej kolejki.
- Abandoned Checkout `LAB — Abandoned Checkout`: użytkownik potwierdził dodanie układu Checkout Started [Shopify] → delay (początkowo 5 min) → Email Draft. Instrukcja filtrów: Placed Order zero times since starting this flow AND can receive email marketing because subscribed. Przycisk używa `{{ event.extra.checkout_url }}`.
- Checkout Started 7 grudnia **20:12**; porzucony checkout **`73245516267897`** widoczny od 20:22. Początkowo recovery link zwracał HTTP 302 na stronę główną (Codex odtworzył); później Codex i użytkownik potwierdzili działające odtworzenie **Zamiokulkas M, 1 × 69 + dostawa 20 = 89 zł**. Nie rozdzielono wpływu czasu i ochrony hasłem na wcześniejszy problem.
- Odzyskany zakup to zamówienie **#1003**, **89 zł**, Shopify: **Paid / Unfulfilled**, utworzone 7 grudnia o **20:28** z Online Store. Porzucony checkout ma status **Recovered**; Klaviyo zarejestrowało **Placed Order 89 zł, 20:29 GMT+1**. ID porzuconego checkoutu jest osobne od numeru zamówienia.

## Ograniczenia i pozostałe kroki

- Lista Newsletter istnieje jako wyzwalacz Welcome. Segmenty `LAB — zakup z TEST10` i `LAB — TEST10 i zgoda email` opisano do utworzenia; użytkownik przechodził dalej, ale nie podał wyników/liczebności.
- Treści maili Welcome/Checkout przygotowywano według instrukcji. Wymagany status: **Draft**; nie zlecano Send test, Manual ani Live. Nie potwierdzono dostarczania maili ani kolejki; podgląd ma ograniczenia dotyczące subskrypcji.
- Shopify uznaje niedokończony checkout z e-mailem za porzucony po ponad 10 minutach. Sam Checkout Started w Klaviyo nie oznacza jeszcze wpisu w Abandoned checkouts. `_kx` to tracking Klaviyo, nie klucz odzyskania Shopify.
- Zakup nastąpił 17 minut po Checkout Started. Przy delay 15 min i spełnionych zgodach pierwszy mail Live mógłby wyjść przed zakupem; filtr blokowałby późniejsze. W Draft nie testowano tego wykonania.
- Pozostają: limity konkretnego Free, potwierdzenie segmentów/Unsuppress, Win-back, pozytywne scenariusze wejścia i niewysyłające sprawdzenie kolejki, własny responsywny HTML Email/personalizacja/fallbacki/UTM, pełniejsze deliverability. Zależność repo/development/live wyjaśniono, ale samodzielnego objaśnienia i mapy ścieżki klienta z pomiarem nie sprawdzono.

Wyniki paneli pochodzą z relacji użytkownika; inspekcja Codexa objęła lokalne pliki, porównanie kopii motywu i recovery link. Nie zakładaj inspekcji całych kont. Sekrety i tokenizowane linki pozostają poza repo.
