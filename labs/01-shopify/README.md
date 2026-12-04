# Shopify / Liquid — 1.1: dostęp do motywu przez CLI

## Cel i kontekst

CLI (command-line interface) pozwala pracować ze sklepem z terminala. Najpierw potwierdzimy dostęp, wyświetlając listę motywów. Później pobierzemy aktualny motyw do `shopify-theme/` i uruchomimy jego podgląd.

## Przygotowanie wykonane przez Codexa

- Shopify CLI **5.2.1** zainstalowane lokalnie jako devDependency, z wersją przypiętą w `package.json` i `package-lock.json`.
- Skrypt `npm run shopify -- …` uruchamia CLI z tego repozytorium.
- Sprawdzono uruchomienie polecenia `version` i dostępność pomocy `theme list`.
- Nie wykonano logowania ani żadnego polecenia na zdalnym sklepie.

Node.js w tym środowisku ma wersję 22.22.3 i spełnia opisane przez Shopify wymaganie minimum 22.12. Po sklonowaniu repozytorium zależności odtwarzamy przez `npm ci`.

## Twoje zadanie — lista motywów

1. Domena tego Dev Store, podana przez użytkownika, to `e-commerce-learning-lab-store.myshopify.com`.
2. W terminalu, w katalogu `e-commerce-playground`, wykonaj:

```sh
npm run shopify -- theme list --store e-commerce-learning-lab-store.myshopify.com
```

3. Jeżeli CLI poprosi o logowanie w przeglądarce, zaloguj się samodzielnie kontem mającym dostęp do tego sklepu. Wykonaj instrukcje CLI dotyczące otwarcia strony i ewentualnego kodu autoryzacji.
4. Zapisz nazwę i rolę motywu oznaczonego jako `live`. To motyw używany obecnie przez sklep.

Oczekiwany wynik to lista motywów z identyfikatorami, nazwami i rolami. To polecenie odczytuje listę. Pobieranie i modyfikację motywu wykonamy w następnym kroku.

## Kryteria i przedstawienie wyniku

- [x] Polecenie wyświetla motywy właściwego sklepu — wynik przekazany przez użytkownika.
- [x] Potrafię wskazać motyw `live` — `Horizon`, ID `204110463353`.

Przekaż nazwę motywu `live` i ewentualny komunikat błędu. Nie przekazuj tokenów ani kodów logowania. Nie używaj trybu `--verbose` do przesyłania logów, ponieważ może zawierać dane konta.

To pierwszy fragment punktu 1.1. Całość zaliczymy po pobraniu motywu i uruchomieniu podglądu lokalnych plików.

## Kolejne zadanie — pobranie Horizon i podgląd

Codex przygotował pusty katalog `shopify-theme/`. Wykonaj poniższe polecenia w głównym katalogu repozytorium.

Najpierw pobierz wskazany motyw:

```sh
npm run shopify -- theme pull --store e-commerce-learning-lab-store.myshopify.com --theme 204110463353 --path shopify-theme
```

`theme pull` pobiera pliki ze sklepu do lokalnego katalogu. Po powodzeniu sprawdź w edytorze, czy pojawiły się m.in. `layout`, `sections`, `snippets`, `templates` i `assets`.

Następnie uruchom podgląd:

```sh
npm run shopify -- theme dev --store e-commerce-learning-lab-store.myshopify.com --path shopify-theme
```

Ta komenda wysyła lokalne pliki do osobnego motywu development i uruchamia serwer podglądu, synchronizujący kolejne zmiany plików. Otwórz adres podglądu wskazany przez CLI i zostaw terminal uruchomiony. W razie pytania o hasło sklepu użyj własnego hasła do witryny testowej w przeglądarce.

Do podglądu używamy komendy powyżej, bez wskazywania ID motywu live i bez `--allow-live`. Dane produktów i zamówień nadal pochodzą ze sklepu Shopify; pobieramy kod motywu, a nie cały backend do pracy offline.

### Kryteria i wynik

- [x] Pobranie zakończyło się powodzeniem; w repozytorium są pliki Horizon — obecność i metadata potwierdzone lokalnie przez Codexa.
- [x] Podgląd z `theme dev` otwiera sklep w przeglądarce — potwierdzenie użytkownika.

Napisz, czy oba kroki się udały. Jeżeli wystąpi błąd, przekaż jego treść. Pliki konfiguracyjne motywu przejrzymy przed commitem, a własną zmianę Liquid wykonamy w oddzielnym ćwiczeniu.

Źródła: [theme pull](https://shopify.dev/docs/api/shopify-cli/theme/theme-pull), pomoc `theme dev --help` sprawdzona lokalnie w CLI 5.2.1 i [CLI do pracy z motywami](https://shopify.dev/docs/storefronts/themes/tools/cli).

**Następne ćwiczenie:** [import katalogu 1.2a](catalog-import.md). Praktyczna część 1.1 ukończona; rozumienie relacji kodu i danych sprawdzimy przy imporcie.

## Dlaczego lokalny podgląd pokazuje aktualne produkty?

Pod `127.0.0.1:9292` działa serwer podglądu CLI połączony ze sklepem Shopify. `theme dev` synchronizuje lokalne pliki z motywem deweloperskim, a widoki korzystają z aktualnych danych sklepu: produktów, wariantów, cen i stanów. Shopify przetwarza szablony Liquid przy generowaniu strony.

Po imporcie produktów dane są zapisane w Shopify i mogą pojawić się w podglądzie po odświeżeniu strony. `theme pull` pobiera kod motywu; nie jest potrzebny do pobrania nowych produktów. Repozytoryjny `products.json` służył do przygotowania importu; aktualny katalog wyświetlany na stronie pochodzi z Shopify.

Źródło: [theme dev — podgląd wykorzystujący dane sklepu](https://shopify.dev/docs/api/shopify-cli/theme/theme-dev). Użytkownik zaobserwował obecność nowych produktów w podglądzie i zapytał o mechanizm. Codex podał wyjaśnienie; samodzielne objaśnienie przez użytkownika pozostaje do sprawdzenia.

## Pomoc i pytania

### Zamknięte okno logowania lub brak automatycznego otwarcia przeglądarki

1. Jeśli poprzednie polecenie nadal czeka w terminalu, przerwij je przez **Ctrl+C**.
2. Rozpocznij logowanie osobno:

```sh
npm run shopify -- auth login
```

3. Przeczytaj komunikat CLI. Jeśli prosi o naciśnięcie klawisza, naciśnij Enter. Jeśli wyświetla link do logowania, możesz otworzyć go ręcznie w przeglądarce. Pozostaw terminal otwarty do zakończenia procesu.
4. Po potwierdzeniu logowania ponów polecenie `theme list` z domeną powyżej. Jeżeli lista motywów pojawi się bez ponownego otwierania przeglądarki, CLI ma już potrzebną sesję.

Jeśli nadal nie możesz przejść dalej, przekaż treść ostatniego komunikatu CLI, pomijając kody logowania, tokeny i pełne adresy autoryzacji. Nie resetujemy ani nie usuwamy plików sesji bez zdiagnozowania objawu. Pomoc `auth login --help` została sprawdzona w CLI 5.2.1; nie uruchamiano logowania za użytkownika.

Jeśli polecenie się nie powiedzie, podaj komunikat i etap, na którym wystąpił błąd. Podpowiedź dobierzemy do konkretnej próby.

Do omówienia po zadaniu: co potwierdza lista motywów, a co dopiero uruchomienie podglądu lokalnego kodu?

Notatki i dowody zapiszemy przy tym laboratorium w miarę pracy.

## Materiały

- [Shopify CLI: wymagania i instalacja](https://shopify.dev/docs/api/shopify-cli).
- [Shopify CLI do pracy z motywami](https://shopify.dev/docs/storefronts/themes/tools/cli).

Instrukcja przygotowana 4 grudnia 2026 r. na podstawie dokumentacji oraz pomocy zainstalowanego CLI.
