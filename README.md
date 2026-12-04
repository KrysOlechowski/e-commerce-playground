# E-commerce Learning Lab

Praktyczna nauka na przykładzie fikcyjnego sklepu z roślinami: Shopify/Liquid, Klaviyo, WordPress/WooCommerce, GA4/GTM, SEO, QA, SQL i n8n.

Codex przygotowuje warsztat i sprawdza wyniki. Ja wykonuję ćwiczenia, konfiguruję narzędzia i uczę się wyjaśniać decyzje.

## Od czego zacząć

- [Plan pracy](plan.md) — etapy i kryteria zaliczenia.
- [Postęp](progress.md) — aktualne zadanie, wyniki i następny krok.
- [Zasady dla Codexa](AGENTS.md) — sposób współpracy i ograniczenia zakresu.
- [Pierwsze zadanie](labs/00-setup/README.md) — dostęp do Shopify Dev Store.
- [Shopify CLI — aktualne ćwiczenie](labs/01-shopify/README.md) — wyświetlenie motywów sklepu.
- [Dane testowe](sample-data/README.md) — wspólny katalog i model wariantów.
- [Szablon laboratorium](labs/_template.md) — do wykorzystania przy kolejnych modułach.

## Stan projektu

Warsztat i podstawowa konfiguracja Shopify–Klaviyo są przygotowane. Kod Horizon jest w `shopify-theme/`, a użytkownik potwierdził działający podgląd CLI. Aktualne ćwiczenie to [import katalogu produktów](labs/01-shopify/catalog-import.md). Bieżący stan i otwarte części etapu 0 są w `progress.md`.

Shopify CLI jest lokalną zależnością projektu. Do odtworzenia zależności służy `npm ci`; CLI uruchamiamy przez `npm run shopify -- …`. Projekt wymaga Node.js 22.12 lub nowszego.

## Dane i środowisko

Budżet domyślny to 0 zł. Korzystamy z fikcyjnych profili, testowych płatności i niewysyłających flow. Sekrety nie trafiają do repozytorium; `.env.example` będzie uzupełniany dopiero wraz z potrzebnymi integracjami.

Robocza propozycja marki: **Liść i Doniczka**. Na późniejszym kroku przygotujemy minimum 5 roślin, warianty i wspólne SKU. Nazwa i model danych czekają na uzgodnienie; nie są jeszcze gotowym katalogiem.
