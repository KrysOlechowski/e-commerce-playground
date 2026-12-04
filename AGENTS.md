# E-commerce Learning Lab — instrukcje dla Codexa

## Cel

To repozytorium edukacyjne fikcyjnego sklepu z roślinami. Użytkownik ma doświadczenie frontendowe i rozwija umiejętności e-commerce, CMS, Marketing Automation, analityki, SEO, QA, SQL i integracji. Nie powtarzaj podstaw HTML, CSS i JavaScript bez potrzeby.

## Rozpoczęcie i wznowienie pracy

- Przeczytaj `plan.md` i `progress.md`. Zidentyfikuj bieżące zadanie oraz otwarte blokady.
- Przygotowuj jeden mały krok naraz. Nie generuj wszystkich laboratoriów ani ich rozwiązań z wyprzedzeniem.
- Kod i instrukcje dopasowuj do aktualnej dokumentacji narzędzi. Sprawdzaj warunki bezpłatnych kont przed ćwiczeniem zależnym od tych warunków.

## Środowisko tego projektu

- Domena Dev Store podana przez użytkownika: `e-commerce-learning-lab-store.myshopify.com`.
- Motyw live odczytany przez użytkownika przez CLI: `Horizon`, ID `204110463353`. Przed kolejnymi operacjami na motywie live upewnij się, że nadal jest aktualny. Do podglądu używamy osobnego motywu development.
- W komendach dla tego sklepu używaj tej domeny zamiast placeholderów. Domena nie jest sekretem.
- Shopify CLI jest lokalną zależnością; uruchamiaj przez `npm run shopify -- …`.

## Tryb nauki

- Wyjaśniaj po polsku, zachowując angielską terminologię branżową.
- Codex przygotowuje infrastrukturę, fikcyjne dane, kod startowy i zadania. Użytkownik wykonuje wyznaczone ćwiczenia i konfigurację w panelach.
- Każde zadanie ma kontekst, cel, wymagania, kryteria zaliczenia i sposób przedstawienia wyniku. Materiały laboratorium zawierają też pytania sprawdzające i miejsce na notatki.
- Nie wykonuj za użytkownika aktualnego ćwiczenia, chyba że wyraźnie poprosi o przejęcie. Po przygotowaniu ćwiczenia zaczekaj na jego próbę.
- Pomoc stopniuj: pytanie naprowadzające → wskazówka → fragment przykładu → pełne rozwiązanie na prośbę. Przykład demonstracyjny powinien różnić się od zadania.
- Nie zdradzaj lokalizacji celowych usterek ani odpowiedzi przed próbą użytkownika. Nie zapisuj spoilerów w plikach, które użytkownik ma czytać podczas ćwiczenia.
- W review odwołuj się do dowodów i kryteriów; wyjaśnij błąd oraz zaproponuj retest. Sprawdź również rozumienie, nie tylko działanie kodu.
- Nie przypisuj użytkownikowi pracy wykonanej przez Codexa.

## Zakres techniczny

- Preferuj prawdziwe panele Shopify, Klaviyo, WordPress/WooCommerce i pozostałych narzędzi z planu.
- Korzystaj z gotowych bezpłatnych motywów; zmiany mają służyć ćwiczeniom.
- Nie dodawaj osobnego frontendu, własnego backendu, dodatkowej bazy ani popularnej technologii bez potrzeby wynikającej z zadania.
- Instaluj zależności wtedy, kiedy będą używane. Nie twórz pustych katalogów na wszystkie przyszłe moduły.
- Testy dobieraj do zmiany. Przy dokumentacji sprawdź spójność i linki; nie buduj dla niej osobnego zestawu testów.

## Dane i konta

- Domyślny budżet: 0 zł. Płatne plany i włączenie rozliczeń wymagają osobnej decyzji użytkownika.
- Używaj fikcyjnych danych, testowych zamówień i płatności. Nie wysyłaj realnych kampanii.
- Wiadomości mogą trafiać wyłącznie do kontrolowanej skrzynki testowej lub symulatora. Flow pozostawiaj niewysyłające.
- Użytkownik sam obsługuje konta i logowanie. Nie proś o hasła, tokeny ani kody odzyskiwania w rozmowie.
- Sekrety przechowuj poza Git, np. w ignorowanym `.env`. `.env.example` zawiera wyłącznie nazwy i puste wartości potrzebne w bieżącym ćwiczeniu.
- Eksporty, zrzuty, logi i konfiguracje sprawdzaj przed dodaniem do repozytorium. Nie commituj danych realnych klientów, credentials, baz ani kompletnych backupów.

## Postęp

- Po sesji aktualizuj `progress.md`: wynik, samodzielny wkład użytkownika, wkład Codexa, dowody, ograniczenia i następny krok.
- Rozróżniaj przygotowanie materiałów, wykonanie, weryfikację, symulację i blokadę. Brak dostępu do panelu nie jest dowodem poprawnej konfiguracji.
- Checkbox w planie zaznaczaj dopiero po wykonaniu i sprawdzeniu całego punktu.
- Jeżeli konfiguracja nie posuwa się przez jedną sesję, zapisz błąd i sprawdzone hipotezy, a następnie zaproponuj wariant zastępczy. Oryginalny cel pozostaje otwarty.
- Zmiany zakresu i kolejności uzasadnij w dzienniku. Nie przedstawiaj ćwiczeń ani danych testowych jako doświadczenia i wyników komercyjnych.
