# Shopify — 1.2a: import katalogu

## Cel i podział pracy

Zaimportować dane i sprawdzić produkty oraz warianty. Codex przygotował [CSV](../../sample-data/imports/products-shopify.csv) na podstawie [JSON](../../sample-data/products.json). Ty wykonujesz import i kontrolę w panelu. Plik przeszedł lokalne sprawdzenie struktury, SKU, cen i stanów; wynik importu w Shopify czeka na Twoją próbę.

## Model importu

5 produktów i 7 wariantów. `URL handle` grupuje warianty produktu, `Option1 name/value` określają rozmiar, a `SKU` identyfikuje wariant. `Price` zawiera kwotę w walucie sklepu, np. `79.00`; grosze ze źródłowego JSON przeliczyliśmy na złote.

Nasze kategorie trafiają do własnego pola **Type**. Kolekcje, metafields i SEO przygotujesz osobno. Plik ustawia produkty jako active, publikowane w Online Store, śledzenie zapasów Shopify i brak sprzedaży ponad stan. Podatki są oznaczone jako naliczane; stawki i kwoty zależą od ustawień sklepu i przećwiczymy je później. Obrazów jeszcze nie dodajemy.

## Zadanie

1. Sprawdź, czy waluta sklepu to **PLN**. CSV nie ustawia waluty. Jeśli widzisz inną, przekaż jej nazwę przed importem — dopasujemy ustawienia lub dane.
2. Sprawdź liczbę lokalizacji w **Settings → Locations**. `Inventory quantity` w tym CSV jest przeznaczone dla sklepu z jedną lokalizacją. Jeśli jest ich więcej, przekaż tę informację; przygotujemy osobny import stanów.
3. W Shopify Admin otwórz **Products → Import** i wskaż `sample-data/imports/products-shopify.csv` z repozytorium.
4. Pozostaw nadpisywanie istniejących produktów wyłączone. Sprawdź podgląd: 5 produktów; Monstera i Epipremnum mają po dwa warianty. Jeśli panel zgłasza konflikt lub błąd, zanotuj komunikat przed zatwierdzeniem.
5. Jeśli podgląd jest zgodny, zatwierdź import. Otwórz produkty i porównaj ceny, SKU oraz stany ze źródłowym JSON. Sprawdź dostępność w kanale Online Store.
6. W działającym podglądzie motywu otwórz `/products/monstera`, a następnie `/products/epipremnum`, korzystając z tego samego adresu podglądu. Sprawdź zmianę wariantu, ceny i dostępności. Linkowanie z głównej strony zrobimy osobno.

## Kryteria i wynik

**Potwierdzone w rozmowie:** użytkownik zaimportował 5 produktów i podał ceny Monstery 79 oraz 119 zł, zgodne z JSON. Potwierdził też brak możliwości dodania wariantu M Epipremnum do koszyka. Wszystkie SKU, stany oraz zakup dostępnego wariantu S nadal wymagają sprawdzenia.

- [ ] Zaimportowane 5 produktów i 7 wariantów z pliku, bez nadpisywania innych produktów.
- [ ] Ceny, SKU i stany zgadzają się z JSON.
- [ ] W podglądzie można wybrać wariant Monstery.
- [x] EPI-M nie można dodać do koszyka — potwierdzone przez użytkownika.
- [ ] Dostępny wariant EPI-S można dodać do koszyka i jest w nim właściwy rozmiar.

Przekaż liczbę zaimportowanych produktów, ceny obu wariantów Monstery i zachowanie EPI-M. W razie błędu przekaż komunikat i etap. Zwróć uwagę, co zapisane jest na poziomie produktu, a co wariantu.

### Dokończenie testu koszyka — dostępny wariant

1. Na stronie Epipremnum wybierz S i dodaj jedną sztukę do koszyka.
2. Sprawdź w koszyku nazwę, rozmiar S i cenę jednostkową 39 zł.
3. Zwiększ ilość do 2 i sprawdź kwotę tej pozycji: 78 zł przed rabatami i dostawą.
4. Usuń pozycję z koszyka, przywracając stan początkowy testu.

Przekaż, czy zgadzają się wariant, cena i przeliczenie ilości; jeśli nie, opisz różnicę. To uzupełnia potwierdzony wcześniej scenariusz niedostępnego EPI-M. Zadanie nie obejmuje checkoutu.

## Pytanie do omówienia

Czy ponowne pobranie motywu jest potrzebne, aby zobaczyć świeżo zaimportowane produkty? Wyjaśnij na podstawie tego, gdzie przechowujemy kod motywu, a gdzie dane katalogu.

Notatki i dowody z panelu zapisujemy przy laboratorium w miarę pracy, a wynik w progress.md.

## Materiał źródłowy

[Shopify: kolumny CSV, warianty i ograniczenia importu zapasów](https://help.shopify.com/en/manual/products/import-export/using-csv), sprawdzone 4 grudnia 2026 r.
