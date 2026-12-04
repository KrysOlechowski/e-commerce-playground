# Etap 0 — pierwsze zadanie: Shopify Dev Store

## Cel i kontekst

Potwierdzić, że mamy środowisko do pracy z katalogiem i motywem Liquid. Na tym kroku ćwiczymy dostęp do prawdziwego panelu; nie potrzebujemy jeszcze CLI.

**Shopify Admin** to panel konkretnego sklepu: produkty, zamówienia, motywy i ustawienia. **Dev Dashboard** służy m.in. do tworzenia środowisk deweloperskich. **Dev Store** jest sklepem do testów, z ograniczeniami opisanymi w dokumentacji. Nie wybieramy sklepu przeznaczonego do przekazania klientowi (Client transfer).

Codex przygotował instrukcję. Konto, logowanie i poniższe czynności wykonujesz sam.

## Zadanie — około 15–25 minut

1. Otwórz [Shopify Dev Dashboard](https://dev.shopify.com/). Zaloguj się lub przejdź proces rejestracji, jeśli nie masz konta. Jeśli otrzymasz **401: Brak autoryzacji** z informacją o braku powiązania ze sklepami lub organizacjami, wykonaj krok opisany poniżej i dopiero wróć do tworzenia sklepu.
2. Przejdź do **Stores → Create store** i wybierz typ **Dev**. Jeśli widzisz inny układ, zanotuj dostępne opcje — nie zgaduj, że zwykły płatny sklep to to samo.
3. Nadaj roboczą nazwę, np. `lisc-i-doniczka-lab`. Adres może wymagać unikalnego dopisku. Pozostaw feature previews wyłączone. Sklep może być pusty: własny katalog przygotujemy w osobnym ćwiczeniu.
4. Wybierz ustawienia dostępne w ramach Dev Store i utwórz sklep. Nie uruchamiaj płatnego abonamentu ani zwykłego okresu próbnego sklepu jako zamiennika. Jeśli ekran wymaga opłaty lub karty, zapisz treść komunikatu i wróć z wynikiem.
5. Otwórz Shopify Admin i znajdź **Products** oraz **Online Store → Themes**. Na razie wystarczy zlokalizować te miejsca.

Jeśli masz już własny Dev Store do ćwiczeń, możesz sprawdzić go zamiast tworzyć kolejny. Nie podłączaj sklepu rzeczywistego klienta.

## Kryteria zaliczenia

- [x] Mam dostęp do Shopify Admin własnego Dev Store.
- [x] Potrafię znaleźć Products i Themes.
- [x] Potrafię własnymi słowami rozróżnić Dev Dashboard i Shopify Admin.

Utworzenie sklepu nie zalicza jeszcze całego punktu 0.3: pozostanie sprawdzenie Klaviyo i późniejszego połączenia motywu.

## Jak przedstawić wynik

Odpowiedz w rozmowie:

```text
Dev Store: utworzony / istniejący / zatrzymałem się na…
Shopify Admin: mam dostęp / nie mam dostępu
Products i Themes: znalazłem / problem z…
Różnica między Dev Dashboard a Shopify Admin: …
```

Jeśli utkniesz, podaj krok i dokładny komunikat bez danych konta. Nie potrzebuję hasła, tokenów ani adresu e-mail. Adres sklepu będzie przydatny dopiero przy pracy z CLI.

## Pytanie do zastanowienia

Dlaczego możliwość otwarcia sklepu w przeglądarce nie musi oznaczać uprawnień do edycji jego motywu?

## Materiał źródłowy

Instrukcja zweryfikowana 4 grudnia 2026 r. na podstawie [Shopify: Dev stores for themes](https://shopify.dev/docs/storefronts/themes/tools/development-stores). Dostępność i układ panelu sprawdzamy na Twoim koncie.
