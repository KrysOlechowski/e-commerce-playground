# E-commerce Learning Lab — plan pracy z Codexem

Data przygotowania: 4 grudnia 2026 r.

Punkt wyjścia: [Projekt E-commerce w Notion](https://app.notion.com/p/Projekt-E-commerce-42b215ade4d380dca0b7d09085781c2f).

## Cel i założenia

Budujemy warsztat do praktycznej nauki e-commerce, Marketing Automation, CMS, analityki, SEO, QA, SQL i integracji. Wspólnym przykładem jest fikcyjny sklep z roślinami doniczkowymi. Efektem mają być umiejętności, które potrafię zastosować i wyjaśnić na rozmowie rekrutacyjnej, oraz repozytorium z dowodami samodzielnej pracy.

- Wykorzystujemy moje doświadczenie frontendowe. HTML, CSS i JavaScript przypominamy tylko przy konkretnym problemie.
- Pracujemy na prawdziwych narzędziach: najpierw Shopify i Klaviyo, później WordPress/WooCommerce oraz pozostałe platformy.
- Korzystamy z gotowych, bezpłatnych motywów. Zakres zmian wyglądu wynika z ćwiczeń; nie projektujemy całego sklepu od zera.
- Na start wystarczają pliki CSV/JSON oraz bazy i panele używanych platform. Nie dodajemy własnego backendu, Supabase ani osobnego frontendu.
- Budżet domyślny wynosi 0 zł. Nie włączamy płatnych planów, usług ani rozliczeń chmurowych bez osobnej decyzji.
- Dane klientów, zamówienia i wyniki są fikcyjne. Flow pozostają w trybie niewysyłającym; podglądy wiadomości kierujemy wyłącznie do kontrolowanej skrzynki testowej lub lokalnego symulatora poczty.
- Zaczynamy od małego zakresu i rozwijamy go wraz z nauką. Kolejność można dostosować do konkretnej rozmowy rekrutacyjnej.

**Obecny etap:** rozpoczęte przygotowanie warsztatu (etap 0). Aktualny stan, zadanie i dowody zapisujemy w `progress.md`; poniższa lista opisuje zakres docelowy.

## Jak pracujemy razem

Jedna sesja to orientacyjnie 60–90 minut, a jedno zadanie powinno dać się sprawdzić osobno. Nie realizujemy całego modułu jednym poleceniem „zrób wszystko”. Podane w Notion 39 godzin traktujemy jako orientację dla pierwszego przejścia, bez gwarancji czasu konfiguracji, utrwalenia i poprawek.

### Stały cykl sesji

1. **Wracamy do kontekstu.** Codex czyta `plan.md`, a po ich utworzeniu również `AGENTS.md` i `progress.md`. Wybieramy pierwszy niezakończony krok bez blokujących zależności.
2. **Ustalamy cel.** Codex podaje krótki kontekst, potrzebne pojęcia, zadanie i obserwowalne kryteria zaliczenia.
3. **Przygotowujemy ćwiczenie.** Codex tworzy niezbędne dane, kod startowy lub instrukcję. Oddziela przygotowanie techniczne od zadania, które wykonuję sam.
4. **Pracuję samodzielnie.** Wykonuję konfigurację w panelu, zmianę kodu, analizę albo test. Codex nie przejmuje ćwiczenia bez mojej prośby.
5. **Korzystam z pomocy stopniowo.** Najpierw pytanie naprowadzające, potem wskazówka, następnie fragment przykładu. Pełne rozwiązanie na moją prośbę albo po zakończeniu próby.
6. **Sprawdzamy wynik.** Codex ocenia dostarczony kod i dowody, pyta o rozumienie, wskazuje błędy i proponuje retest. Jeśli nie widzi konfiguracji w panelu, nie uznaje jej za zweryfikowaną.
7. **Zapisujemy postęp.** Uzupełniamy `progress.md`: co zrobiłem sam, wynik sprawdzenia, dowody, decyzje, blokady oraz następny konkretny krok.

Instrukcje są po polsku, z angielską terminologią branżową. Każde laboratorium ma krótką teorię, zadania, kryteria akceptacji, pytania sprawdzające i miejsce na moje notatki. Odpowiedzi oraz lokalizacja celowych usterek nie trafiają do instrukcji ćwiczenia przed moją próbą.

### Zasady zaliczania i wznawiania

- Checkbox zaznaczamy po wykonaniu i sprawdzeniu zadania, nie po wygenerowaniu materiałów.
- Dowodem może być commit, plik konfiguracji bez sekretów, raport, zrzut lub wynik testu. Zrzuty oczyszczamy z danych konta i tokenów.
- Rozróżniamy: **wykonane i sprawdzone**, **wykonane — czeka na sprawdzenie**, **symulacja**, **blokada**. Symulacja nie potwierdza działania prawdziwej integracji.
- Po jednej sesji bez postępu w konfiguracji zapisujemy błąd, sprawdzone hipotezy i wariant zastępczy. Idziemy dalej tam, gdzie blokada nie przeszkadza, a niezrealizowany fragment pozostaje otwarty.
- Na końcu modułu potrafię wyjaśnić rozwiązanie własnymi słowami oraz powtórzyć kluczowy fragment bez kopiowania gotowej odpowiedzi. Samo działanie kodu nie wystarcza do zaliczenia nauki.
- Zmianę kolejności lub zakresu zapisujemy wraz z powodem. `plan.md` opisuje drogę, a `progress.md` jest bieżącym dziennikiem pracy.

### Polecenia do kolejnych rozmów

**Rozpoczęcie:**

> Przeczytaj plan.md i dostępne pliki AGENTS.md oraz progress.md. Rozpocznij etap 0. Przygotuj tylko pierwszy krok i zadanie dla mnie. Nie wykonuj za mnie części przeznaczonej do nauki.

**Kontynuacja:**

> Wznów pracę według plan.md i progress.md. Zaproponuj następne małe zadanie, wyjaśnij potrzebne pojęcia i podaj kryteria zaliczenia. Poczekaj na moją próbę przed pokazaniem rozwiązania.

**Sprawdzenie:**

> Sprawdź moje rozwiązanie względem kryteriów zadania. Oddziel potwierdzone wyniki od przypuszczeń, zadaj pytania o rozumienie i wskaż, co powinienem przetestować ponownie.

**Koniec sesji:**

> Zapisz w progress.md wykonane ćwiczenia, mój samodzielny wkład, dowody, ograniczenia i następny krok. Nie oznaczaj niezweryfikowanych rzeczy jako ukończone.

## Kolejność etapów

| Etap | Zakres | Zależności i rezultat |
| --- | --- | --- |
| 0 | Warsztat, dane i dostęp | Ustalony tryb nauki, szkielet repozytorium, decyzja o dostępnych środowiskach |
| 1 | Shopify / Liquid | Po 0; katalog, zmiana motywu i testowy zakup |
| 2 | Klaviyo / HTML Email | Po 0 i najlepiej 1; segmenty, trzy flow, szablon i testy logiki |
| 3 | WordPress / WooCommerce | Po 0; drugi sklep na wspólnych danych, CMS i odtwarzanie środowiska |
| 4 | GA4 / GTM | Po 3; plan pomiaru, kompletny lejek i sprawdzone zdarzenia |
| 5 | SEO / GSC / CRO | Po 3, część CRO po 4; audyt przed/po i projekt eksperymentu |
| 6 | Manual QA / Postman | Testy od 1, pełne laboratorium po 3; regresja i raporty błędów |
| 7 | SQL / BigQuery / Looker Studio | Po 0, najlepiej po 4; zapytania, dashboard i wnioski |
| 8 | n8n / integracje | Po 3 i podstawach API z 6; workflow z obsługą awarii |
| 9 | Samodzielne zadanie przekrojowe | Po wybranych modułach; sprawdzenie umiejętności i opis projektu |

**Zmiany względem Notion:** WooCommerce trafia przed pełne GA4/GTM i SEO, żeby ćwiczenia nie zależały od możliwości checkoutu Shopify. QA towarzyszy nam od pierwszego sklepu, a etap 6 porządkuje tę praktykę. Dodajemy etap przygotowania i samodzielne zadanie końcowe.

## Etap 0 — warsztat, dane i sprawdzenie dostępu

**Cel:** następne rozmowy mają jasny kontekst, a brak dostępu do usługi nie zaskakuje nas w środku ćwiczenia.

**Codex przygotowuje:** minimalne `AGENTS.md`, `README.md`, `progress.md`, `.gitignore`, `.env.example` oraz szablon instrukcji laboratorium. Proponuje fikcyjną markę i wspólny model danych. Nie instaluje wszystkich narzędzi na zapas.

**Moje kroki:**

- [ ] **0.1.** Ustalić z Codexem zasady nauki i zapisać je w `AGENTS.md`. Zanotować, które technologie znam, a które zaczynam od zera.
- [ ] **0.2.** Przygotować lokalne repozytorium Git oraz pierwszy commit. Przejrzeć `.gitignore` i ustalić, jakie pliki oraz eksporty mogą trafić do repozytorium.
- [ ] **0.3.** Sprawdzić dostęp do Shopify Dev Store, uprawnienia do pracy z motywem i możliwość instalacji bezpłatnej integracji Klaviyo. Konta i logowanie obsługuję sam; zapisujemy wynik, nie zakładamy powodzenia.
- [ ] **0.4.** Ustalić dane: minimum 5 roślin, produkty z wariantami, stałe SKU, kategorie, ceny w PLN oraz fikcyjne profile i scenariusze zamówień. Oddzielić zgodę marketingową od faktu zakupu.
- [ ] **0.5.** Zapisać w `progress.md` dostępne środowiska, ograniczenia i pierwszy krok etapu 1.

**Decyzja o środowisku:** domyślnie zaczynamy od Shopify Dev Store. Dokumentacja opisuje bezpłatne środowisko do pracy z motywami, z ochroną hasłem, testowymi płatnościami i ograniczeniami instalacji aplikacji. Sprawdzamy aktualne warunki dla naszego konta. [Shopify: Dev stores for themes](https://shopify.dev/docs/storefronts/themes/tools/development-stores)

Jeżeli Shopify jest zablokowane, realizujemy najpierw etap 3, a etap 1 pozostaje otwarty. Jeżeli niedostępna jest tylko integracja Klaviyo, pozostałe ćwiczenia Shopify mogą trwać dalej.

**Zaliczenie:** mogę wskazać następne zadanie, wiem, gdzie zapisujemy postęp, oraz rozumiem, które narzędzia są dostępne, a które wymagają wariantu zastępczego.

## Etap 1 — Shopify, Liquid i obsługa sklepu

**Cel:** samodzielnie zarządzać podstawowym katalogiem i rozumieć małą zmianę w istniejącym motywie.

**Codex przygotowuje:** instrukcję Shopify CLI zgodną z aktualną dokumentacją, dane importowe i zadanie w gotowym bezpłatnym motywie. Pokazuje jeden krótki przykład Liquid na innym elemencie niż ten do samodzielnego wykonania.

**Moje kroki:**

- [ ] **1.1.** Połączyć lokalny motyw z Dev Store i uruchomić podgląd. Wyjaśnić relację między lokalnymi plikami, motywem testowym a opublikowanym motywem.
- [ ] **1.2.** Zaimportować minimum 5 produktów. Ustawić warianty, kolekcje, metafields i metadata SEO; sprawdzić ceny, stany oraz błędy importu.
- [ ] **1.3.** Dodać sekcję lub snippet „Jak dbać o tę roślinę”, korzystający z metafield. Obsłużyć brak wartości i udostępnić sensowne ustawienie w edytorze motywu.
- [ ] **1.4.** Przetestować wybór wariantu, niedostępny produkt, koszyk, kod rabatowy i zakup przez bramkę testową. Zapisać krótką checklistę smoke.
- [ ] **1.5.** Naszkicować ścieżkę klienta oraz momenty, w których chcemy mierzyć produkt, koszyk, checkout i zakup. To przygotowanie do etapu 4, bez wdrażania całej analityki.

**Dowody i zaliczenie:** zmiana Liquid w repozytorium, wynik importu, checklista i testowe zamówienie. Potrafię wyjaśnić section, block, snippet, template, variant i metafield oraz znaleźć źródło wyświetlanej informacji.

**Zależność:** przed etapem 2 sklep ma działający katalog i możliwość testowego zakupu albo zapisujemy, dlaczego ćwiczenie integracji jest zablokowane.

## Etap 2 — Klaviyo, Marketing Automation i HTML Email

**Cel:** rozumieć, kto trafia do segmentu lub flow, dlaczego otrzymuje daną wiadomość i kiedy powinien przestać ją otrzymywać.

**Codex przygotowuje:** fikcyjne persony i zdarzenia, tabelę oczekiwanych wejść/wyjść oraz szkielet HTML Email. Przed ćwiczeniem sprawdza aktualny zakres bezpłatnego konta i instrukcję integracji. [Klaviyo: integracja z Shopify](https://help.klaviyo.com/hc/en-us/articles/115005080407)

**Moje kroki:**

- [ ] **2.1.** Podłączyć Shopify i sprawdzić na konkretnym produkcie, profilu oraz zamówieniu, co faktycznie się synchronizuje. Porównać obserwacje z dokumentacją; brak zdarzenia potraktować jako problem do zdiagnozowania.
- [ ] **2.2.** Utworzyć listę i minimum 3 segmenty: nowi subskrybenci, osoby zainteresowane zakupem i nieaktywni kupujący. Wyjaśnić różnicę między listą a segmentem.
- [ ] **2.3.** Zaprojektować Welcome Flow, Abandoned Cart/Checkout i Win-back: trigger, filtry, opóźnienia, warunki wyjścia i ograniczenie ponownego wejścia. Rozróżnić porzucenie koszyka od rozpoczętego checkoutu i wybrać dostępny trigger. Wiadomości pozostawić niewysyłające.
- [ ] **2.4.** Przygotować responsywny HTML Email z personalizacją, fallbackiem, linkami, UTM i wypisem z subskrypcji. Sprawdzić wersję mobilną oraz podgląd; test w przeglądarce oddzielić od testu w klientach pocztowych.
- [ ] **2.5.** Sprawdzić co najmniej 5 przypadków: brak zgody, suppression, brak imienia, zakup po porzuceniu i ponowne zdarzenie. Zapisać oczekiwane oraz rzeczywiste zachowanie.
- [ ] **2.6.** Wyjaśnić KPI, ograniczenia open rate, sens testu A/B i podstawy deliverability: SPF, DKIM, DMARC, bounce. Nie kupować domeny wyłącznie na potrzeby ćwiczenia.

**Dowody i zaliczenie:** trzy opisane flow, definicje segmentów, szablon HTML i tabela testów. Potrafię prześledzić drogę konkretnego profilu oraz wskazać, co wynika ze zgody, zdarzenia i warunku flow.

**Wariant zastępczy:** użyć fikcyjnych profili i zdarzeń w Klaviyo, jeśli konto je obsługuje. Gdy dana funkcja jest niedostępna, wykonać projekt logiki i ręczną symulację, oznaczając ograniczenie. Połączenie Shopify → Klaviyo pozostaje niezaliczone, dopóki nie sprawdzimy go w praktyce.

## Etap 3 — WordPress, WooCommerce i praca z CMS

**Cel:** uruchomić drugi sklep tej samej marki i wykonywać typowe zadania CMS oraz utrzymania środowiska.

**Codex przygotowuje:** jedno lokalne środowisko: domyślnie Local; Docker Compose, jeżeli jest już dostępny i wygodniejszy. Przygotowuje mapowanie wspólnych produktów na format WooCommerce oraz instrukcję odtworzenia środowiska. Nie budujemy własnego systemu zarządzania treścią.

**Moje kroki:**

- [ ] **3.1.** Uruchomić WordPress i WooCommerce, poznać role panelu, motywu, wtyczek, PHP oraz MySQL/MariaDB.
- [ ] **3.2.** Zaimportować produkty z tymi samymi SKU co w Shopify, utworzyć kategorie, warianty i menu. Porównać model produktów obu platform.
- [ ] **3.3.** Zbudować landing page w Gutenbergie, dodać media, metadata i formularz. Sprawdzić walidację, komunikaty oraz obsługę klawiaturą.
- [ ] **3.4.** Wprowadzić małą zmianę przez motyw potomny, odpowiedni szablon lub hook. Wyjaśnić, dlaczego wybrana metoda przetrwa aktualizację motywu bazowego.
- [ ] **3.5.** Przejść testowy zakup, wykonać backup, aktualizację i odtworzenie środowiska. Przechwycić wiadomości sklepu lokalnie.

**Dowody i zaliczenie:** instrukcja uruchomienia, własna zmiana, test zakupu i zapis udanego odtworzenia. Potrafię opublikować treść i przywrócić środowisko po nieudanej zmianie. Kod WordPressa, pliki bazy oraz kompletne backupy nie muszą trafiać do Git.

**Opcjonalnie:** porównać integrację Klaviyo z WooCommerce. Nie mieszamy jej danych ze sklepem Shopify; dodatkowa integracja nie jest warunkiem przejścia dalej.

## Etap 4 — GA4, GTM i jakość pomiaru

**Cel:** przejść od pytania biznesowego do zdarzenia, konfiguracji tagu i potwierdzenia, że dane mają właściwe znaczenie.

**Codex przygotowuje:** zadanie do planu pomiaru, specyfikację pól i punkty podpięcia w WooCommerce. Ćwiczenie pełnego `dataLayer` realizujemy tutaj. Na Shopify osobno porównujemy dostępne integracje i mechanizmy Customer Events; nie zakładamy, że kod motywu obejmuje checkout.

Google opisuje ograniczenia własnych pikseli Shopify, w tym Tag Assistant i trybu Preview GTM. To uzasadnia przeniesienie głównego laboratorium na WooCommerce. [Google: ograniczenia pomiaru w Shopify](https://support.google.com/tagmanager/answer/16000892?hl=en)

**Moje kroki:**

- [ ] **4.1.** Zdefiniować pytania, KPI i plan pomiaru: zdarzenie, moment wysłania, parametry, źródło danych oraz sposób sprawdzenia. Oddzielić działania użytkownika od wyników biznesowych.
- [ ] **4.2.** Utworzyć testową usługę GA4, strumień i kontener GTM. Dla każdego zdarzenia ustalić jedno źródło wysyłki, aby wtyczka i własny kod nie mierzyły go podwójnie.
- [ ] **4.3.** Wdrożyć `view_item`, `add_to_cart`, `begin_checkout`, `purchase` oraz zdarzenie poprawnego wysłania formularza. Sprawdzić `items`, identyfikatory, `currency`, `value` i `transaction_id`. Porównać znaczenie kwot z dokumentacją. [GA4: pomiar e-commerce](https://developers.google.com/analytics/devguides/collection/ga4/ecommerce)
- [ ] **4.4.** Skonfigurować i przetestować stany zgód oraz Consent Mode: przed decyzją, po akceptacji i po odmowie. Rozróżnić zachowanie tagów od samego wyglądu banera; nie przekazywać e-maili ani innych danych osobowych do zdarzeń.
- [ ] **4.5.** Użyć Tag Assistant, DebugView i DevTools. Wykryć celowy błąd parametru oraz duplikat; sprawdzić odświeżenie potwierdzenia zakupu i niepoprawne wysłanie formularza.
- [ ] **4.6.** Przejść lejek na kilku sesjach testowych i opisać, co można z niego wywnioskować, a czego nie da się ustalić przy tak małej próbce.

**Dowody i zaliczenie:** specyfikacja pomiaru, eksport GTM bez sekretów, zmiany kodu oraz macierz testów zgód i zdarzeń. Potrafię pokazać pochodzenie parametru i wykryć błędny pomiar. Rozróżniam potwierdzenie w debugowaniu od późniejszego przetworzenia w raportach.

## Etap 5 — SEO techniczne, GSC i CRO

**Cel:** znaleźć problemy, ustalić ich priorytet, wdrożyć poprawki i sprawdzić efekt techniczny.

**Codex przygotowuje:** kontrolowany zestaw usterek w lokalnym WooCommerce i szablon audytu. Nie podaje od razu ich lokalizacji. Pomaga wybrać dostępny crawler oraz Lighthouse i DevTools.

**Moje kroki:**

- [ ] **5.1.** Przeprowadzić audyt i znaleźć minimum 5 usterek. Sprawdzić metadata, nagłówki, canonical, sitemap, robots, linki, odpowiedzi 404, dane strukturalne oraz wydajność.
- [ ] **5.2.** Dla każdej usterki zapisać URL, dowód, wpływ, priorytet i proponowaną poprawkę. Odróżnić problem indeksowania od problemu treści i UX.
- [ ] **5.3.** Poprawić usterki i powtórzyć te same kontrole. Zanotować elementy zarządzane przez platformę; nie edytować ich przypadkowo w kilku miejscach.
- [ ] **5.4.** Przećwiczyć weryfikację i URL Inspection w GSC na dostępnej witrynie, do której mam uprawnienia. Lokalny sklep i sklep za hasłem służą do innych ćwiczeń; nie oczekujemy z nich rzeczywistych danych indeksowania.
- [ ] **5.5.** Przygotować hipotezę CRO, wariant zmiany, metrykę główną i ochronną oraz sposób oceny eksperymentu. Wskazać, dlaczego próbka testowa nie dowodzi wzrostu konwersji.

**Dowody i zaliczenie:** audyt przed/po, minimum 5 opisanych problemów i projekt eksperymentu. Jeżeli nie mam witryny do GSC, zapisujemy tę część jako blokadę, a analizę przykładowego raportu jako symulację. Nie publikujemy sklepu ani nie kupujemy hostingu tylko po to, żeby odhaczyć GSC.

## Etap 6 — Manual QA i testowanie API

**Cel:** odtworzyć błąd, jasno go zgłosić i wykazać poprawność naprawy. Wykorzystujemy checklisty zbierane od etapu 1.

**Codex przygotowuje:** scenariusz biznesowy, kilka ukrytych usterek w kontrolowanym środowisku i szablony test case oraz bug report. Do API używamy dostępnego interfejsu WooCommerce; w razie blokady prostego lokalnego mocka, oznaczonego jako symulacja.

**Moje kroki:**

- [ ] **6.1.** Przygotować minimum 5 test cases z danymi, warunkami początkowymi i oczekiwanym wynikiem. Ułożyć checklistę smoke oraz zakres regresji po zmianie koszyka, formularza lub checkoutu.
- [ ] **6.2.** Przetestować scenariusze poprawne i błędne, stany graniczne, urządzenia mobilne, klawiaturę, focus i komunikaty walidacji. Zapisać ryzyka i zakres, którego nie sprawdziłem.
- [ ] **6.3.** W Postmanie sprawdzić autoryzację, metody HTTP, statusy i JSON. Wykonać poprawne żądanie, próbę bez uprawnień, odczyt nieistniejącego zasobu oraz błędne dane; porównać odpowiedzi z kontraktem API.
- [ ] **6.4.** Opisać minimum 2 błędy: środowisko, kroki, expected/actual, dowód, severity i priority. Po naprawie wykonać retest oraz potrzebną regresję.

**Dowody i zaliczenie:** test cases, wyniki regresji, dwa raporty oraz kolekcja Postman z pustymi zmiennymi na sekrety. Potrafię odróżnić błąd produktu od błędu danych, konfiguracji i własnego scenariusza.

**Rozszerzenie pod ofertę:** podstawy ISTQB, DNS, HTTP/TCP/IP, VPN i MFA, jeśli są potrzebne do konkretnej rekrutacji.

## Etap 7 — SQL, BigQuery i Looker Studio

**Cel:** odpowiedzieć na pytanie o sprzedaż lub zachowanie klientów i obronić sposób obliczenia wyniku.

**Codex przygotowuje:** większy, powtarzalny zbiór fikcyjnych klientów, produktów, zamówień, pozycji zamówień i zdarzeń. Dodaje znane przypadki kontrolne: zwrot, brak zakupu, duplikat i zamówienie z kilkoma pozycjami. Nie ujawnia wyników przed moją próbą.

**Moje kroki:**

- [ ] **7.1.** Opisać relacje i ziarnistość tabel. Ustalić definicje przychodu, liczby zamówień, AOV, konwersji i powracającego klienta.
- [ ] **7.2.** Napisać minimum 6 zapytań z `SELECT`, `WHERE`, `GROUP BY`, `JOIN` i agregacjami. Odpowiedzieć na pytania o sprzedaż, produkty, powracających klientów, lejek oraz niespójności danych.
- [ ] **7.3.** Uruchomić zapytania na małych danych w BigQuery sandbox bez podpinania rozliczeń. Sprawdzić przetwarzany wolumen i wyniki na ręcznie policzonej próbce. Sandbox ma ograniczenia funkcji i trwałości danych; pliki źródłowe oraz SQL zachowujemy w repozytorium. [BigQuery sandbox](https://docs.cloud.google.com/bigquery/docs/sandbox)
- [ ] **7.4.** Zbudować dashboard w Looker Studio — nazwa używana w planie Notion; korzystamy z aktualnej wersji usługi raportowej Google. Dodać KPI, trend, produkty, filtr dat oraz opis źródła i fikcyjnego charakteru danych.
- [ ] **7.5.** Napisać 3 wnioski i co najmniej 2 ograniczenia analizy. Sprawdzić, czy JOIN nie mnoży przychodu i czy zwroty są traktowane zgodnie z przyjętą definicją.

**Ważna decyzja kosztowa:** bezpośredni konektor BigQuery do narzędzia raportowego wymaga projektu z kontem rozliczeniowym. W wariancie bezpłatnym przenosimy wyniki zapytań przez CSV lub Google Sheets i zaznaczamy, że dashboard nie odświeża się bezpośrednio z BigQuery. [Google: wymagania konektora BigQuery](https://docs.cloud.google.com/data-studio/connect-to-google-bigquery)

**Dowody i zaliczenie:** pliki SQL, definicje KPI, porównanie z próbką kontrolną i dashboard. Gdy nie mam dostępu do BigQuery, SQL ćwiczę lokalnie na SQLite, a praktykę w BigQuery pozostawiam otwartą i opisuję różnice dialektu.

## Etap 8 — n8n, webhooki i niezawodność integracji

**Cel:** zautomatyzować mały proces i przewidzieć, co stanie się po błędnych danych lub ponownym dostarczeniu zdarzenia.

**Codex przygotowuje:** lokalne n8n, przykładowy payload, kontrolowany endpoint testowy i symulator poczty. Nie wprowadza dodatkowej usługi chmurowej, jeżeli wystarczy lokalny plik lub dostępny magazyn danych.

**Moje kroki:**

- [ ] **8.1.** Połączyć formularz z WooCommerce z webhookiem n8n. Zrozumieć różnicę między adresem testowym a adresem aktywnego workflow.
- [ ] **8.2.** Zwalidować i zmapować dane, zapisać fikcyjny kontakt oraz wygenerować wiadomość do lokalnego symulatora. Odrzucić niepoprawny payload i obsłużyć brak wymaganych pól.
- [ ] **8.3.** Dodać identyfikator zdarzenia i ochronę przed powtórnym wykonaniem. Wysłać ten sam payload dwa razy i sprawdzić, czy kontakt oraz wiadomość nie powstają ponownie.
- [ ] **8.4.** Zasymulować timeout, błąd 4xx i 5xx. Zaplanować retry z limitem i opóźnieniem, wskazać błędy niepodlegające ponawianiu oraz sposób ręcznego wznowienia.
- [ ] **8.5.** Wyeksportować workflow bez credentials i opisać wejścia, wyjścia, logi oraz procedurę diagnozy awarii. Sprawdzić zachowanie po restarcie i zakres trwałości rejestru duplikatów.

**Dowody i zaliczenie:** eksport workflow, przykłady payloadów, wyniki prób błędów i instrukcja odtworzenia. Potrafię wyjaśnić różnicę między retry a idempotency oraz ograniczenia naszego uproszczonego rozwiązania.

## Etap 9 — samodzielne zadanie przekrojowe

**Cel:** sprawdzić transfer wiedzy bez instrukcji prowadzącej przez każdy klik.

Codex przygotowuje nowy brief, np. „wprowadzamy zestaw roślin dla początkujących”. Zakres obejmuje kilka poznanych narzędzi: produkt i landing page, logikę segmentu lub flow, plan pomiaru, testy i krótki raport. Nie wymaga kolejnej aplikacji ani nowych technologii.

- [ ] Samodzielnie podzielić brief na zadania i wskazać zależności.
- [ ] Zrealizować uzgodniony zakres; z pomocy korzystać dopiero po własnej próbie diagnozy.
- [ ] Przedstawić dowody działania i pozostałe ograniczenia. Codex przeprowadza review i krótką rozmowę sprawdzającą.
- [ ] Przygotować opis projektu: problem, mój wkład, decyzje, rezultat i czego nadal nie umiem. Wyraźnie oznaczyć projekt jako edukacyjny.
- [ ] Uzupełnić pytania rekrutacyjne i listę tematów do powtórki na podstawie rzeczywistych trudności.

**Zaliczenie:** potrafię sam wybrać narzędzie, wykonać zadanie, sprawdzić wynik i wyjaśnić decyzję. Umiem oddzielić to, co zrobiłem sam, od przygotowania i pomocy Codexa.

## Docelowa struktura repozytorium

Poniższe katalogi powstają dopiero wtedy, kiedy są potrzebne. Numery laboratoriów odpowiadają kolejności tego planu.

```text
e-commerce-playground/
├── plan.md
├── AGENTS.md
├── README.md
├── progress.md
├── .gitignore
├── .env.example
├── sample-data/
│   ├── products.json          # wspólny katalog i stałe SKU
│   ├── customers.json         # fikcyjne profile i scenariusze zgód
│   ├── orders.csv             # dane do analizy
│   ├── order-items.csv
│   ├── events.json
│   └── imports/               # osobne formaty Shopify i WooCommerce
├── shopify-theme/
├── woocommerce/               # własne zmiany i instrukcja środowiska
├── email-templates/
├── labs/
│   ├── 01-shopify/
│   ├── 02-klaviyo/
│   ├── 03-wordpress/
│   ├── 04-ga4-gtm/
│   ├── 05-seo-cro/
│   ├── 06-manual-qa/
│   ├── 07-sql-analytics/
│   └── 08-n8n/
└── interview-questions/
```

Każde laboratorium dostaje `README.md`, moje `notes.md` i katalog `evidence/`. Pliki SQL, kolekcje Postman, eksporty GTM i workflow przechowujemy przy odpowiednim laboratorium. Rozwiązania omawiamy po mojej próbie.

Wspólny model danych nie oznacza identycznych plików importowych. Każda platforma wymaga mapowania pól. `orders.csv` jest przede wszystkim materiałem analitycznym; zamówienia w sklepie tworzymy przez testowy checkout lub obsługiwany mechanizm API, a nie zakładany import dowolnego CSV. Identyfikatory platform zapisujemy oddzielnie od wspólnych SKU.

## Pierwsza sesja

1. Przeczytać wspólnie zasady z tego pliku i przygotować `AGENTS.md` oraz pozostałe pliki z etapu 0.
2. Sprawdzić dostęp do Shopify Dev Store i Klaviyo oraz zapisać wynik w `progress.md`.
3. Jeżeli środowisko jest dostępne, przygotować instrukcję i zadanie **1.1**. W przeciwnym razie przygotować **3.1**, pozostawiając Shopify jako otwarty temat.
4. Zakończyć sesję konkretnym następnym krokiem. Nie generować z góry rozwiązań wszystkich laboratoriów.
