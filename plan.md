# E-commerce Learning Lab — plan nauki

Cel: praktyczna nauka e-commerce, CMS, Marketing Automation, analityki, SEO, QA, SQL i integracji na fikcyjnym sklepie z roślinami. Wykorzystujemy dotychczasowe doświadczenie frontendowe.

Punkt wyjścia: [plan w Notion](https://app.notion.com/p/Projekt-E-commerce-42b215ade4d380dca0b7d09085781c2f). Zaczynamy od Shopify i Klaviyo. WooCommerce realizujemy przed pełnym GA4/GTM, aby mieć większą kontrolę nad ćwiczeniami pomiarowymi. Kolejność można dostosować do nauki i rekrutacji.

`[x]` oznacza wykonany i potwierdzony zakres punktu; nie oznacza pełnego opanowania technologii. Aktualne miejsce, dane środowiska i ograniczenia są w [progress.md](progress.md). Instrukcje ćwiczeń dostajesz w rozmowie.

## 0. Warsztat

- [x] Przygotować repozytorium i lokalne Shopify CLI.
- [x] Uzyskać dostęp do Shopify Dev Store i konta Klaviyo Free.
- [x] Przygotować wspólny fikcyjny katalog: 5 produktów, 7 wariantów, SKU, ceny PLN i stany.
- [x] Ustalić prosty tryb współpracy: zadania w rozmowie, krótki stan zamiast dokumentowania każdego kroku.

## 1. Shopify / Liquid — w toku

- [x] Połączyć CLI ze sklepem, pobrać Horizon i uruchomić podgląd.
- [x] Zaimportować 5 produktów i sprawdzić ceny wariantów Monstery.
- [x] Przetestować Epipremnum: niedostępny M, dostępny S, właściwy wariant w koszyku i przeliczenie ilości.
- [x] Utworzyć kolekcję „Rośliny zielone” i sprawdzić jej skład: 4 właściwe produkty.
- [ ] Utworzyć metafield `custom.care_instructions` i zapisać treści dla produktów — następny krok.
- [ ] Wyświetlić instrukcję pielęgnacji w własnej sekcji/snippet Liquid; obsłużyć pustą wartość i ustawienie w edytorze motywu.
- [ ] Sprawdzić pozostałe SKU i stany po imporcie; przećwiczyć błędny import.
- [ ] Sprawdzić stronę kolekcji i automatyczną zmianę składu; dodać nawigację oraz metadata SEO.
- [ ] Przetestować promocję i pełny zakup przez bramkę testową.
- [ ] Wyjaśnić relację lokalnego kodu, motywu development i danych sklepu; naszkicować ścieżkę klienta oraz momenty pomiaru.

## 2. Klaviyo / HTML Email

- [x] Połączyć konta Shopify–Klaviyo i włączyć app embed w motywie.
- [ ] Sprawdzić synchronizację konkretnego produktu, fikcyjnego profilu i testowego zamówienia; zweryfikować limity konta Free.
- [ ] Utworzyć listy i segmenty; przećwiczyć zgody i suppression.
- [ ] Zbudować niewysyłające Welcome, Abandoned Cart/Checkout i Win-back; przetestować warunki wejścia/wyjścia i zakup po porzuceniu.
- [ ] Przygotować responsywny HTML Email: personalizacja, fallbacki, UTM, wypis i testy renderowania.
- [ ] Omówić KPI, A/B i deliverability: SPF, DKIM, DMARC, bounce.

## 3. WordPress / WooCommerce

- [ ] Uruchomić lokalne środowisko i zaimportować wspólny katalog.
- [ ] Zbudować landing page w Gutenbergie, nawigację i formularz; wprowadzić małą zmianę motywu/hooka.
- [ ] Przetestować zakup, backup, aktualizację i odtworzenie środowiska.

## 4. GA4 / GTM

- [ ] Przygotować pytania biznesowe, KPI i plan pomiaru.
- [ ] Wdrożyć dataLayer oraz view_item, add_to_cart, begin_checkout, purchase i poprawne wysłanie formularza.
- [ ] Sprawdzić parametry, zgody/Consent Mode, duplikaty oraz Tag Assistant i DebugView.
- [ ] Przeanalizować lejek i ograniczenia danych testowych; porównać możliwości pomiaru WooCommerce i Shopify.

## 5. SEO / GSC / CRO

- [ ] Znaleźć i poprawić minimum 5 usterek: metadata, canonical, sitemap, robots, nagłówki, linki, 404, dane strukturalne lub wydajność; porównać przed/po.
- [ ] Przećwiczyć GSC na dostępnej zweryfikowanej witrynie; brak rzeczywistych danych oznaczyć jako ograniczenie.
- [ ] Przygotować hipotezę CRO, wariant A/B, metrykę sukcesu i sposób oceny eksperymentu.

## 6. Manual QA / Postman

- [ ] Przygotować minimum 5 test cases i checklistę regresji, także dla walidacji, mobile, klawiatury i focus.
- [ ] Opisać minimum 2 błędy z dowodami, severity/priority i retestem.
- [ ] Przećwiczyć REST API w Postmanie: autoryzacja, poprawne/błędne żądania, statusy HTTP i JSON.

## 7. SQL / BigQuery / Looker Studio

- [ ] Przygotować fikcyjne dane klientów, zamówień, pozycji i zdarzeń; ustalić definicje KPI i relacje tabel.
- [ ] Napisać minimum 6 zapytań z filtrowaniem, JOIN i agregacjami; sprawdzić duplikaty, zwroty i poprawność wyników.
- [ ] Przećwiczyć BigQuery sandbox bez rozliczeń oraz dashboard i wnioski. Bezpośrednie połączenie raportu z BigQuery sprawdzić pod kątem kosztów; wariant bez rozliczeń: wyniki przez CSV/Sheets.

## 8. n8n / integracje

- [ ] Uruchomić lokalne n8n; połączyć formularz z webhookiem, walidacją i zapisem testowego kontaktu oraz wiadomością do symulatora poczty.
- [ ] Obsłużyć błędy, retry, duplikaty i idempotency; sprawdzić restart oraz odtworzyć workflow z eksportu bez sekretów.

## 9. Zadanie przekrojowe

- [ ] Samodzielnie zrealizować nowy brief wykorzystujący poznane narzędzia, przejść review i opowiedzieć o decyzjach, własnym wkładzie i ograniczeniach.

Budżet pozostaje 0 zł. Bez własnego backendu i dodatkowej bazy na start. Korzystamy z fikcyjnych danych i testowych płatności; symulacje oznaczamy jawnie. Materiały robocze tworzymy wtedy, gdy są potrzebne.
