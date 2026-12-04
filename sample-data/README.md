# Wspólne dane testowe

Robocza marka: **Liść i Doniczka**. Wszystkie produkty, ceny i stany są fikcyjne. [products.json](products.json) zawiera 5 produktów i 7 wariantów do wykorzystania w kolejnych ćwiczeniach. Dane przygotował Codex; nie są jeszcze zaimportowane do żadnego sklepu.

## Model katalogu

- `id` — nasz stały identyfikator produktu, niezależny od identyfikatorów platform.
- `slug` — roboczy fragment adresu strony produktu.
- `name`, `category`, `description` — nazwa, kategoria i opis testowy.
- `variants` — pozycje sprzedawane w konkretnym rozmiarze; każdy produkt ma co najmniej jedną.
- `sku` — **Stock Keeping Unit**, wewnętrzny kod konkretnej pozycji katalogowej. Nadajemy go sami: `MON-S` oznacza u nas wariant S Monstery, a `MON-M` wariant M. Dzięki kodowi rozpoznajemy wariant w magazynie, importach i raportach; zachowamy go między platformami.
- `size` — wartość opcji „Rozmiar”.
- `price_grosz` — cena testowa w groszach, jako liczba całkowita; `7900` oznacza `79,00 PLN`. W scenariuszach sklepu traktujemy ją jako cenę dla klienta. Mapowanie podatków ustalimy przy konfiguracji platformy.
- `stock` — początkowa liczba sztuk. Scenariusz ćwiczeniowy zakłada brak sprzedaży ponad stan; ustawienia platformy muszą to później odzwierciedlać.

To wspólny format źródłowy, nie gotowy plik importowy Shopify lub WooCommerce. Każda platforma otrzyma własne mapowanie i zapisze własne identyfikatory. CSV przygotujemy przy ćwiczeniu importu.

## Małe zadanie przed importem

Przejrzyj dane i odpowiedz w rozmowie:

1. Ile wariantów ma Monstera i jakie są ich SKU?
2. Czy można uznać całe Epipremnum za niedostępne? Uzasadnij na podstawie stanów wariantów.

**Kryterium:** odróżniasz produkt od konkretnego wariantu i potrafisz przypisać cenę oraz stan do właściwej pozycji. Nie zmieniaj jeszcze danych ani nie importuj katalogu — import jest osobnym zadaniem.

**Wynik przeglądu:** użytkownik poprawnie wskazał dwa warianty Monstery i niedostępność wyłącznie `EPI-M`. Zgłosił brak znajomości pojęcia SKU; Codex wyjaśnił je na przykładach `MON-S` i `MON-M`. Rozróżnienie produktu i wariantu potwierdzone; pojęcie SKU utrwalamy w praktyce przy imporcie.

## Rozbudowa przy kolejnych ćwiczeniach

Kategorie i warianty są gotową propozycją do przeglądu. Profile klientów, zgody, zamówienia i zdarzenia powstaną, gdy będą potrzebne do konkretnego zadania. Na tym kroku nie oznaczamy całego punktu 0.4 planu jako ukończonego.
