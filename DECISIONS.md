# Dziennik decyzji — Budżet tracker

> Dawny `CLAUDE.md`. Odwołania „CLAUDE.md §N” w komentarzach kodu wskazują sekcje TEGO pliku.
> Instrukcje pracy (komendy, konwencje, definicja „gotowe”) są w `CLAUDE.md`, `api/CLAUDE.md` i `web/CLAUDE.md`.
>
> Dokument przekazania kontekstu (handoff). Powstał z sesji projektowej, w której ustalono
> analizę biznesową, architekturę, model ML, stack frontendowy i zakres MVP.
> Czytaj to jako źródło decyzji już podjętych — zanim zaproponujesz zmianę, sprawdź,
> czy dana rzecz nie była świadomie rozstrzygnięta poniżej (z uzasadnieniem).
> Nowa decyzja albo zmiana starej = blok `> **REWIZJA — RRRR-MM-DD: temat**` w sekcji, której dotyczy.

---

## 1. Czym jest projekt

Osobisty tracker wydatków. **Single-user MVP**, z opcją produktu dla innych „może kiedyś"
(personal-first, product-optional).

**Problem użytkownika:** nie śledzi wydatków systematycznie. Dzisiejszy workaround to wrzucanie
Excela do AI ad-hoc, żeby zobaczyć „gdzie ucieka kasa". To działa, ale kosztuje (za każdym razem),
jest ulotne (nic nie zostaje między analizami) i wyłącznie retrospektywne.

**Propozycja wartości:** produktyzacja pętli „zbierz dane → dostań wgląd" przez usunięcie jej
najgorszych części. Import CSV zastępuje ręczne składanie Excela; trwały dashboard z kategoryzacją ML
zastępuje jednorazową analizę. Dochodzi trwałość (historia, pamięć o dużych wydatkach) i planowanie w przód.

**Prawdziwy konkurent:** nie YNAB ani apka bankowa — własny obecny nawyk użytkownika (Excel→AI, nieregularnie).
MVP musi być **wyraźnie mniej uciążliwy** od tego, inaczej nie ma racji bytu. To ryzyko egzystencjalne, nie kosmetyczne.

**Dane wejściowe:** 2 konta bankowe + 1 karta lunchowa. Integracja z bankiem (API) **odrzucona** —
rdzeniem jest import plików CSV eksportowanych ręcznie z bankowości.

**⚠️ OTWARTE:** użytkownik zasygnalizował, że „aplikacja będzie dużo większa" niż obecny MVP,
ale nie sprecyzował wizji. Kierunki do dopytania: więcej funkcji dla tego samego usera / multi-user /
więcej źródeł danych / mądrzejszy ML / skala techniczna. To wpływa na rewizję odroczeń (multi-user, SQLite,
separacja domeny) — patrz sekcja 4. **Nie zakładaj zakresu docelowego — dopytaj.**

---

## 2. Zakres i etapy (buduj przyrostowo, nie all-at-once)

Kolejność nie jest dowolna — każdy etap żywi się danymi z poprzedniego.

### Etap 0 — RDZEŃ (to budujemy teraz), 5 procesów:
1. **Import CSV** (z 2 kont; karta lunchowa/gotówka ręcznie)
2. **Dodaj transakcję ręcznie** (zawiera „oznacz duży wydatek" jako flagę)
3. **Popraw kategorię** (kolejka „do przeglądu" → korekta → douczanie ML)
4. **Oznacz duży wydatek** (flaga na transakcji, nie osobny ekran)
5. **Przeglądaj wydatki** — dashboard „gdzie ucieka kasa" (agregacja per kategoria)

### Etap 1 — po 1–2 mies. historii:
- Budżety / limity na kategorie, sprawdzanie stanu budżetu

### Etap 2 — po kilku mies. danych:
- Prognozy, planowanie/śledzenie większych i nadchodzących wydatków

**Metodyka:** iteracyjnie/przyrostowo, w duchu kanban (przepływ, nie sprinty; solo-dev po godzinach).
Znamy cel (diagramy use case + klas = mapa docelowa), ale projektujemy szczegółowo i implementujemy
tylko to, co aktualnie „ciągniemy". Nie budujemy na zapas rzeczy, których kształtu nie znamy bez danych.

---

## 3. Kategoryzacja / ML

**Podejście hybrydowe (NIE czyste ML):** reguły + ML.
- **Reguły** łapią oczywiste przypadki (np. „Biedronka"→Jedzenie, „Orange"→Rachunki) i służą do
  **bootstrapu** — generują pierwsze etykiety, gdy nie ma jeszcze danych treningowych (problem zimnego startu).
- **ML** zajmuje się resztą.

**Pętla aktywnego uczenia:** model przewiduje kategorię + pewność → jeśli pewność **≥ próg (0.7)**
→ auto-kategoria; jeśli **< próg** → status „do przeglądu" → użytkownik poprawia → poprawka staje się
danymi treningowymi → retrening. Każda korekta usera (także zatwierdzenie/zmiana auto-kategorii) douczają model.

**Model — klasyczne ML, NIE deep learning** (opisy transakcji to krótki, zaszumiony tekst):
- TF-IDF na **char n-gramach (3–5)** + word n-gramach → **klasyfikator liniowy** (Regresja Logistyczna /
  w ML.NET: `SdcaMaximumEntropy`).
- Cechy: znormalizowany opis + **kwota** + znak (przychód/wydatek), ewentualnie dzień miesiąca.
- Normalizacja opisu przed wektoryzacją: lowercase, usuń daty/numery kart/ciągi cyfr, zbij białe znaki.
- Char n-gramy są kluczowe: odporność na literówki i sklejone kody sprzedawców („BIEDRONKA1234WAW").

**Implementacja: ML.NET in-process** (ta sama aplikacja co API), za interfejsem `ICategorizer`.
Model zapisany do pliku `.zip`, ładowany przez `PredictionEnginePool`. **Bez osobnego mikroserwisu**
(zbędna złożoność przy single-user). `FeaturizeText` z jawnie włączonymi char-gramami (`FeaturizeTextOptions`).

Przewaga sytuacyjna: user = jednocześnie deweloper i użytkownik → idealna pętla zwrotna, model douczają się
szybko na jego własnych danych.

> **REWIZJA — 2026-09-02.** Model widzi **wyłącznie wydatki**. Zbiór treningowy (1224 wiersze)
> nie zawiera ani jednego wpływu, a wszystkie kategorie bazowe są wydatkowe — więc zapytany
> o wynagrodzenie klasyfikator i tak musi wskazać którąś z nich. Na realnym wyciągu robił to
> z pewnością ~1.0 (wypłata → „Gastronomia"), czyli **powyżej progu**, więc taka transakcja
> nie trafiała nawet do przeglądu. Wysoka pewność nie znaczy tu „trafione" — znaczy
> „pytanie było źle zadane".
> - `HybridCategorizer` nie kieruje kwot dodatnich do modelu. Brak reguły = brak kategorii.
> - Wpływy obsługują wyłącznie reguły, przez `CategoryRule.Direction` (Any/Expense/Income).
> - `CategoryRule.TransactionTypePattern` dopasowuje **typ operacji**, nie opis. Bez tego nie da
>   się złapać wypłaty z bankomatu: jej opisem jest adres bankomatu, nierozróżnialny od zakupu.
>   Ta reguła musi mieć **niski priorytet** — bankomat stojący w sklepie inaczej wyląduje
>   w „Jedzeniu", bo wygra wzorzec opisowy.
> - Kategorie przychodowe: `Wynagrodzenie`, `Zwroty`, `Przychody inne`. Wyprowadzone z danych
>   (81 wpływów dzieli się dokładnie tak), nie wymyślone. Ostatnia jest świadomie jednym workiem —
>   z wyciągu nie wynika, kto i za co przelał.
>
> ⚠️ Gdyby kiedyś model miał obsłużyć też wpływy, trzeba **najpierw** je oetykietować.
> Samo zdjęcie bramki przywróci ten sam błąd.

---

## 4. Architektura backendu (.NET)

**Wybór: Vertical Slice na Minimal APIs.** NIE pełny Clean/Onion, NIE klasyczne N-tier.
- Clean = koszt (warstwy, mapowania, ceremonia) płacony z góry, zwrot dopiero przy dużym zespole/długim życiu — przerost dla solo MVP.
- N-tier = tanie na start, ale logika rozłazi się po wspólnych serwisach przy rozroście featurami.
- Vertical slice = kod wokół funkcji, nie warstw; nowy feature = nowy folder, bez grzebania w reszcie.

**Dwa twarde szwy za interfejsami** (tylko tam, gdzie realnie będzie druga implementacja):
- `IStatementParser` — parser per bank (2 banki + karta → formaty będą się mnożyć).
- `ICategorizer` — reguły dziś, ML jutro, może inny model potem.
- **NIE** robimy repository-per-entity (brak drugiej implementacji = ceremonia bez zysku).

**Lekki CQRS bez CQRS:** komendy zmieniają stan, zapytania czytają — wychodzi naturalnie ze slice'ów
(`ImportHandler` = komenda, `ListTransactionsHandler`/dashboard = query). **Bez MediatR** — endpoint woła
handler wprost. Pełny CQRS (osobne modele read/write, event sourcing) **odrzucony** — overkill dla single-user.
Rewizja: osobny read-model (SQL views / tabele zmaterializowane) rozważyć DOPIERO, gdy agregacje dashboardu/prognoz
staną się kosztowne.

**Dane:** EF Core + **PostgreSQL 18** (provider `Npgsql.EntityFrameworkCore.PostgreSQL`), uruchamiany
lokalnie przez `docker-compose.yml` w korzeniu repo (`docker compose up -d db`).

> **REWIZJA — 2026-08-31.** Pierwotnie ustalono SQLite na MVP, z migracją na Postgres dopiero „gdy pojawi
> się multi-user". User odwrócił tę decyzję przed pierwszą linijką kodu — idziemy od razu na Postgres.
> Co to zmienia:
> - Baza jest **usługą, nie plikiem** — opis „jeden serwer + jeden plik" z diagramu komponentów jest
>   nieaktualny; uruchomienie projektu wymaga działającego Dockera.
> - Znikają za to pułapki późniejszej migracji: SQLite nie ma prawdziwego `decimal` (trzyma go jako
>   `TEXT`/`REAL`) ani typu `date`. Kwoty i daty trzeba by było przemapować — a najgorszy moment na taki
>   refaktor to ten, w którym masz już w bazie realną historię wydatków.
> - **Mapowanie typów (pilnuj tego):** `Kwota` → `numeric(18,2)`, nigdy `float`/`double`;
>   `Data` (`DateOnly`) → `date`; `Confidence` → `numeric(4,3)`; znacznik czasu importu → `timestamptz`.
> - Dochodzą narzędzia, których SQLite nie miał: indeksy GIN, `pg_trgm`, natywne `ILIKE` — przydatne przy
>   wyszukiwaniu po opisie sprzedawcy. **Nie używaj ich na zapas**, dopiero gdy zapytanie zacznie boleć.
> - Multi-user (sekcja niżej) pozostaje odroczony — Postgres go nie wprowadza, tylko przestaje blokować.

**Wyjątki domenowe → kody HTTP w jednym miejscu:** `DomainExceptionHandler` (`IExceptionHandler`
+ `app.UseExceptionHandler()`). Endpointy **nie** obudowują handlerów w `try/catch` — reguła
„nieznany `BusinessId` = 404" jest przekrojowa, a rozpisana przy każdej operacji prędzej czy
później gdzieś wypadnie i literówka w adresie da 500 zamiast 404.
- Handler mapuje TYLKO to, co zna, i przepuszcza resztę (`false`) — inaczej prawdziwa awaria
  udawałaby ładny 4xx.
- ⚠️ **`BadHttpRequestException` musi być w mapie.** Samo dołożenie `UseExceptionHandler`
  przechwytuje ten wyjątek, zanim host odczyta jego status — bez jawnej gałęzi zepsuty JSON
  w ciele żądania zaczyna zwracać **500 zamiast 400**. To nie jest hipoteza, tylko regresja
  złapana przy wdrażaniu tego handlera.
- ⚠️ Cena: kody odpowiedzi znikają z kodu endpointu. Dlatego endpointy deklarują je przez
  `Produces` — to jedyny ślad po kontrakcie, jaki zostaje przy `MapPost`.
- Endpoint MOŻE złamać domyślne mapowanie, jeśli ma powód. Import łapie `EntityNotFoundException`
  sam i zwraca **400**, nie 404: identyfikator budżetu przychodzi tam w parametrze/ciele,
  a nie w adresie zasobu, więc 404 mówiłby „nie ma endpointu importu".
- **Wyjątki nie noszą tekstów dla użytkownika.** Zdanie, które zobaczy człowiek, żyje w `.resx`;
  wyjątek niesie tylko typ i identyfikator. Ten sam tekst zapisany w obu miejscach rozjedzie się
  przy pierwszej poprawce.

**Multi-user — ODROCZONY, ale z tanim hakiem:** teraz BEZ `UserId`/logowania. Ale cały dostęp do danych
trzymamy w handlerach feature'ów, żeby później dołożyć multi-user przez EF Core **global query filters**
(dodanie kolumny + jeden globalny filtr). Opcjonalnie: `Domain` jako osobny projekt (nie tylko folder),
by chronić encje przed logiką i łagodzić główną pułapkę slice'ów (duplikacja/rozłażenie domeny).

> **REWIZJA — 2026-09-17/18: multi-user włączony (`UserId` + filtr Owner), potem RLS w Postgresie
> jako druga warstwa.** Ten wpis nigdy nie doczekał się osobnej rewizji, gdy `UserId`/logowanie
> faktycznie ruszyło (BudgetTracker.Identity, OpenIddict) — poniżej to nadrabia razem z krokiem, który
> po nim nastąpił.
> - **Krok 1 (17.09, migracja `AddBudgetOwner`):** `Budget.UserId` (z `sub` tokenu OpenIddict) + nazwany
>   filtr EF Core `"Owner"` w `AppDbContext` (`x.UserId == CurrentUserId`, wyłączony poza żądaniem HTTP —
>   testy/seedy/Hangfire). Dokładnie hak zapowiedziany wyżej: jedna kolumna, jeden globalny filtr.
> - **Krok 2 (18.09, migracja `AddChildUserIdAndRls`):** filtr EF Core chroni WYŁĄCZNIE `Budget` — jego
>   dzieci (`Transaction`, `BudgetItem`, `StandingOrder`, `EpisodicOrder`, `SavingsGoal`,
>   `SavingsReservation`, `ImportBatch`) świadomie nie mają relacji EF do budżetu (CLAUDE.md §5 —
>   handlery filtrują je indeksem po `BudgetBusinessId`, nie joinem), więc nic na poziomie EF nie broni
>   zapytania, które ominie najpierw pobranie własnego budżetu. Naprawiono to DWIEMA warstwami: (a)
>   `UserId` doszedł też do tych siedmiu tabel (powielony z `Budget.UserId`) + ten sam filtr `"Owner"`;
>   (b) **row-level security w samym Postgresie** na `Budgets` i wszystkich siedmiu dzieciach —
>   niezależna od EF Core, więc chroni też przed przyszłym bugiem w handlerze, nie tylko przed dzisiejszym.
> - **RLS wymagał trzeciej roli Postgresa, nie dwóch.** Appka łączy się jedną wspólną rolą dla
>   wszystkich użytkowników, więc polityki porównują `UserId` ze zmienną sesyjną `app.current_user_id`
>   (`RlsSessionInterceptor`, ustawiana przy każdym otwarciu połączenia). Pierwotny plan: appka jako
>   `budget` traci `SUPERUSER`, dostaje RLS naprawdę. Postgres na to nie pozwolił — `budget` jest
>   *bootstrap superuserem* klastra (rola z `POSTGRES_USER` przy `initdb`) i **nie da się** jej zdjąć
>   superusera (`permission denied to alter role`), a superuser zawsze omija RLS, niezależnie od
>   `FORCE ROW LEVEL SECURITY`. Stąd appka dostała NOWĄ, zwykłą rolę `budget_app` (RLS jej naprawdę
>   dotyczy), a `budget` (superuser) został wyłącznie Twoim kontem administracyjnym do psql/DBeaver —
>   dokładnie tym, czym efektywnie już był, tylko appka mu teraz nie ufa.
> - **`budget_jobs` (NOLOGIN, `BYPASSRLS`)** — zadania bez kontekstu użytkownika, które CELOWO widzą
>   wszystkich: `BudgetPurger` (Hangfire, czyszczenie budżetów WSZYSTKICH użytkowników po oknie
>   retencji) i seed (`DevSeed`/`DemoSeed` przy starcie appki, poza żądaniem HTTP — bez tego strażnik
>   „czy dane już są" w seedzie widziałby zawsze pustkę pod RLS i próbowałby dosypać dane po raz drugi,
>   co wywala się duplikatem klucza). Appka wchodzi w `budget_jobs` jawnie przez `SET LOCAL ROLE` na
>   czas jednej transakcji — widoczne w kodzie w dokładnie tych dwóch miejscach, nie ukryte za flagą.
> - **Role i uprawnienia tabel są POZA migracjami EF** (`api/db/setup-rls-roles.sql` — raz na klaster;
>   `api/db/grant-app-privileges.sql` — raz na bazę, po migracjach) — role są własnością całego klastra
>   Postgresa, nie jednej bazy, więc migracja odpalona drugi raz na innej bazie tego samego klastra
>   wywaliłaby się błędem „rola już istnieje".
> - Zweryfikowane ręcznie na `budgettracker_uiverify`: `budget_app` bez `app.current_user_id` widzi
>   zero wierszy, z poprawnym `UserId` widzi swoje, z cudzym `UserId` znowu zero; `budget_jobs` widzi
>   wszystko niezależnie od zmiennej; pełny przepływ HTTP (dashboard, zmiana limitu) działa poprawnie
>   przez `budget_app`. **`budgettracker` (prawdziwe dane) świadomie NIE dostało migracji ani ról** —
>   wymaga osobnej, wyraźnej zgody i backupu (patrz root CLAUDE.md), zanim ktokolwiek to odpali.
>
> **REWIZJA — 2026-09-20: reguły kategoryzacji należą do konta (RLS na `CategoryRules`).** Do tej pory reguły
> były jedną listą dla całej instalacji; przy wielu kontach użytkownik nie może widzieć ani zmieniać cudzych.
> - **`CategoryRule.UserId`** (nazwa jak w pozostałych tabelach, nie `UserBusinessId`). Pusty Guid
>   (`CategoryRule.SharedUserId`) = reguła **wspólna**: bazowa z `BaselineSeed` albo z pliku lokalnego. Widzą ją wszyscy,
>   nikt jej nie zmieni ani nie skasuje (API odpowiada 409 `CategoryRule_SharedReadOnly`). Bez wspólnych nowe konto
>   nie miałoby zimnego startu.
> - **Cztery polityki zamiast jednej** (migracja `EnableRulesRls`): odczyt własnych ORAZ wspólnych, zapis tylko własnych.
>   Jedna polityka „własne" ukryłaby reguły bazowe przed wszystkimi, a „własne lub wspólne" pozwoliłaby je edytować.
> - **Seed reguł bazowych i lokalnych działa jako `budget_jobs`** (`Program.cs`), bo `budget_app` nie może wstawić
>   wiersza z cudzym (pustym) `UserId`.
> - **`OwnerDataService`** kasuje i przepisuje reguły konta, ale NIGDY wspólnych, a reguły nie wchodzą do podsumowania ani
>   do „danych bez właściciela" (puste `UserId` wyglądałoby jak sierota, a jego usunięcie zabrałoby reguły bazowe wszystkim).
> - ⚠️ **Konsekwencja:** reguły z `data/category-rules.json` są seedowane jako wspólne, więc nie da się ich edytować ani
>   usuwać przez API. To decyzja do potwierdzenia: alternatywą jest konfigurowalny właściciel tych reguł.
>   Reguły dodane ręcznie przed tą migracją też stały się wspólne (backfill nie zna właściciela).
> - **Testy RLS** (`CategoryRulesRlsTests`) łączą się jako `budget_app` na bazie z prawdziwych migracji; testy handlerów
>   idą jako superuser `budget` i RLS omijają. Instrukcja dodawania RLS do tabeli: wiki „Jak dodać RLS do tabeli".

> **REWIZJA — 2026-10-02: własne kategorie kont (RLS na `Categories`).** Kategorie były jedną listą dla całej instalacji;
> użytkownik może teraz dodać własne, widoczne tylko dla jego konta (ekran: Ustawienia → Kategorie).
> - **Ten sam wzorzec co reguły:** `Category.UserId`, pusty Guid (`Category.SharedUserId`) = kategoria **wspólna** (bazowa, tylko do
>   odczytu — API odpowiada 409 `Category_SharedReadOnly`). Cztery polityki RLS (odczyt własnych i wspólnych, zapis tylko
>   własnych), migracja `CustomCategories`, seed bazowy dalej działa jako `budget_jobs`. Istniejące kategorie stały się wspólne.
> - **Typ kategorii** (`CategoryType`: `Expense`/`Income`, słownik `CategoryTypes`) zastępuje heurystykę „wszystkie reguły są
>   wpływowe" z `LimitCategories`: limit można nałożyć tylko na wydatkową. Migracja ustawia `Income` kategoriom, których wszystkie
>   żywe reguły mają kierunek `Income`; reszta dostaje `Expense`. Kategoria wspólna, która ma być przychodowa mimo to, wymaga
>   ręcznej poprawki w bazie.
> - **Ręczne przypisanie:** kategoria przychodowa nie przyjmie transakcji o kwocie ujemnej (400 `Category_TypeMismatch`), kategoria
>   wydatkowa przyjmie każdą — bo zwrot zakupu jest dodatni i musi móc trafić do kategorii wydatku. Kontrola dotyczy edycji
>   inline i masowego ustawienia kategorii, a **nie** importu ani kategoryzatora (reguły mają własny `Direction`).
> - **Nazwa:** unikalna u właściciela (indeks częściowy `UserId + Name`) i dodatkowo sprawdzana przez handler względem kategorii
>   wspólnych, bez względu na wielkość liter (409 `Category_NameTaken`). Dwa konta mogą mieć własne kategorie o tej samej nazwie.
> - **Zmiana i usunięcie:** nazwę własnej kategorii zawsze można zmienić; typ i usunięcie tylko, gdy kategoria nie ma transakcji,
>   reguł, limitów, zleceń epizodycznych ani wpłat na rezerwacje (409 `Category_TypeLocked` / `Category_InUse`).
> - **Konto:** usunięcie konta kasuje jego własne kategorie, a przepisanie danych przenosi je na konto docelowe; kategorii wspólnych
>   żadna z tych operacji nie rusza. ⚠️ Przepisanie na konto, które ma kategorię o tej samej nazwie, złamie unikalny indeks.
> - ⚠️ Reguły wspólne nie mogą wskazywać na kategorię własną (wspólne widzą wszyscy). Własna reguła na własną kategorię działa.

> **REWIZJA — 2026-09-03: tożsamość, kasowanie, kaskady.** Trzy reguły przekrojowe, ustalone przy
> okazji projektowania ekranu ustawień budżetów. Obowiązują **wszystkie encje**, nie tylko budżet.
> Plan wdrożenia: `plans/business-id-soft-delete.md`.
> - **`BusinessId` (Guid) na każdej encji i to na nim operujemy.** `int Id` zostaje kluczem głównym
>   i obcym w bazie, ale **nie wychodzi z API** — kontrakty, adresy i front posługują się wyłącznie
>   `BusinessId`. Klucz zapisu i klucz publiczny to dwie różne rzeczy: pierwszy służy indeksom,
>   drugi ma być stabilny przy re-seedzie i przenoszeniu danych między środowiskami.
>   Generowanie: `Guid.CreateVersion7()` (uporządkowany w czasie — indeks rośnie na końcu,
>   zamiast fragmentować się losowo), nie `Guid.NewGuid()`.
> - **Soft delete zamiast kasowania.** Każda encja ma `DeletedAt` (`timestamptz`, `null` = żywy)
>   i globalny filtr EF `HasQueryFilter(e => e.DeletedAt == null)`. Usunięcie stempluje rodzica
>   i jego dzieci jawnie, w handlerze, w jednej transakcji. Dwa skutki uboczne, o których łatwo
>   zapomnieć: indeksy unikalne muszą stać się **częściowe** (`WHERE "DeletedAt" IS NULL`), inaczej
>   skasowany wiersz blokuje utworzenie nowego o tej samej nazwie; a deduplikacja importu **nie może**
>   widzieć skasowanych, inaczej reset budżetu cicho zablokuje ponowny import tego samego pliku.
> - **Kaskadowe usuwanie w bazie jest OSTATECZNOŚCIĄ, wszędzie.** Domyślnie `DeleteBehavior.Restrict`.
>   Skoro nic nie kasujemy fizycznie, kaskada nie ma czego robić, a zostawiona w konfiguracji jest
>   naładowaną bronią. Kaskada wchodzi w grę wyłącznie dla wiersza czysto podrzędnego, bez własnego
>   znaczenia poza rodzicem, i tylko gdy soft delete rodzica nie ma sensu. Taki przypadek dziś nie istnieje.
>
> **Stan wdrożenia (2026-09-03): zrobione.** Migracja `BusinessIdOnAllEntities`, wszystkie siedem
> encji, kontrakty i front. Szczegóły, o których warto wiedzieć przy dokładaniu kolejnej encji:
> - Oba pola siedzą w abstrakcyjnej klasie **`Entity`**, po której dziedziczą wszystkie encje.
>   `BusinessId` nadaje **inicjalizator właściwości**, nie interceptor — dzięki temu identyfikator
>   istnieje od razu po `new`, a nie dopiero po `SaveChanges`, więc da się go użyć przed zapisem.
>   ⚠️ `Entity` jest bazą CZYSTO KODOWĄ: EF jej nie mapuje, bo nie ma własnego `DbSet` i nic na nią
>   nie wskazuje nawigacją. Gdyby ktoś dodał taką nawigację, EF zrobi z tego hierarchię TPH
>   i **wszystkie tabele wpadną do jednej**.
> - Unikalny indeks i filtr globalny zakłada PĘTLA po `Model.GetEntityTypes()` w `AppDbContext` —
>   nowa encja dziedzicząca po `Entity` dostaje jedno i drugie bez dopisywania czegokolwiek.
>   Pilnuje tego test `Every_entity_has_business_id_and_soft_delete`.
> - `SoftDeleteInterceptor` odpowiada **wyłącznie** za zamianę `db.Remove(x)` na stempel `DeletedAt` —
>   tego jednego nie da się zrobić w encji, bo konstruktor nie przechwyci kasowania.
>   Musi być podpięty także w testach, jeśli test sprawdza kasowanie.
> - **Seedy nie mają wpisanych literałów Guid.** Identyfikator wyprowadza `DeterministicGuid.For(nazwa)`
>   (UUID v5 z nazwy): ta sama nazwa zawsze daje ten sam Guid, a dołożenie kategorii nie wymaga
>   dopisywania i pilnowania kolejnego literału. Zmiana `DeterministicGuid.Namespace` przestawia
>   WSZYSTKIE identyfikatory danych seedowanych.
> - Nieznany `BusinessId` = **404**, nigdy cichy fallback na pierwszy z brzegu — inaczej literówka
>   w adresie pokazywałaby liczby innego budżetu jako swoje.

### Struktura projektu (docelowa)
Repo jest **monorepo** — backend, frontend i infrastruktura w jednym miejscu, bo przy solo-devie jedna
zmiana kontraktu API i jej konsumpcja w UI powinny mieścić się w jednym commicie.

```
budget-tracker/                    # nazwa repozytorium; lokalny katalog może nazywać się inaczej
├── docker-compose.yml             # Postgres 18 — jedyna zależność infrastrukturalna
├── global.json                    # przypina SDK .NET 10
├── .env / .env.example            # dane dostępowe do bazy (.env poza repo)
├── web/                           # Angular 22 + NG-ZORRO (sekcja 7)
└── api/
    ├── BudgetTracker.slnx
    ├── tests/BudgetTracker.Api.Tests/
    └── src/BudgetTracker.Api/
        ├── Features/
        │   └── <Feature>/                 # Budgets, Categorization, Dashboard, Import, Savings, Transactions
        │       ├── <Feature>Module.cs     # DI + endpointy (+ zadania cykliczne feature'a)
        │       ├── Commands/              # <Verb><Noun>CommandHandler — operacje zmieniające stan
        │       ├── Queries/               # Get<Noun>QueryHandler — odczyty
        │       ├── Services/              # logika współdzielona przez handlery feature'a
        │       ├── Contracts/             # *RequestDto / *ResponseDto — to, co jedzie przez HTTP
        │       ├── Models/                # typy wewnętrzne feature'a (wejście modelu ML, wynik parsera)
        │       ├── Consts/                # enumy feature'a i stałe (numeracja od 1)
        │       └── Exceptions/            # wyjątki feature'a, jeden na plik
        ├── Domain/                # encje (Entity) i słowniki (DictionaryEntity) + Consts/ — enumy domenowe
        ├── Infrastructure/        # AppDbContext (EF Core + Npgsql), Migrations/, Jobs/ (Hangfire), Exceptions/
        └── Program.cs             # spina moduły: AddJobs().AddBudgets()…; UseJobsDashboard().UseBudgetJobs()
```

Rejestracja DI trzymana per slice (np. `BudgetsModule.AddBudgets()`); `Program.cs` tylko woła metody rozszerzające,
mapuje endpointy (`app.MapBudgets()` itd.) i rejestruje zadania cykliczne feature'ów (`app.UseBudgetJobs()`).
Dodanie banku = nowy `IStatementParser` + 1 linijka w `AddImport`.

> **REWIZJA — 2026-09-11: konwencja feature'a i zadania cykliczne** (plan `plans/backend-cqrs-hangfire-refactor.md`).
> - **Jeden handler na operację** z metodą `HandleAsync`: zapis = `*CommandHandler` w `Commands/`, odczyt =
>   `*QueryHandler` w `Queries/`. Endpoint dalej woła handler wprost — **bez MediatR**. Wspólne kroki kilku
>   handlerów idą do `Services/`, a nie do kopii w każdym handlerze.
> - **Jeden typ najwyższego poziomu na plik** — kontrakty, wyjątki, encje.
> - **Zadania cykliczne: Hangfire, nie `BackgroundService`.** Serwer w procesie API, storage w tym samym Postgresie
>   (schemat `hangfire`, poza migracjami EF). Zadanie rejestruje moduł feature'a. **Historia przebiegów jest audytem** —
>   dlatego `JobHistoryRetentionFilter` trzyma ją przez `Jobs:HistoryRetentionDays`; domyślnie Hangfire kasuje udane
>   przebiegi po dobie. Panel `/hangfire` tylko w Development.
>   **REWIZJA 2026-10-24: storage Hangfire w pamięci procesu, nie w Postgresie** — patrz §13, wpis z tej daty.
> - **Komentarze w kodzie źródłowym: wyłącznie XML doc** typów i członków. Uzasadnienie pułapki idzie do `<remarks>`
>   członka, którego dotyczy — nie do komentarza w ciele metody.
>
> ⚠️ **Stan wdrożenia (2026-09-12): wszystkie feature'y przebudowane** — Budgets, Dashboard, Transactions, Import,
> Savings i Categorization mają `Commands/`, `Queries/`, `Services/`, `Contracts/` i `Exceptions/`, a jeden typ na plik
> obowiązuje też w `Domain/` i `Infrastructure/`. Ustawienia feature'a (`BudgetOptions`, `CategorizationOptions`) zostają
> w korzeniu feature'a, obok modułu. Krok wspólny dla kilku handlerów idzie do `Services/` — także jako klasa statyczna
> (`ReservationViews`, `CategoryRuleValidator`), jeśli nie ma własnego stanu.

> **REWIZJA — 2026-09-12: gdzie co leży** (plan `plans/backend-conventions-entities.md`).
> - **`Contracts/` to wyłącznie kontrakt HTTP**, a każdy typ w nim kończy się `RequestDto` albo `ResponseDto` —
>   także części składowe odpowiedzi (`DashboardMetricsResponseDto`, `CategorySpendResponseDto`). Sufiksy `*View`,
>   `*Result` i `*Option` nie istnieją. Nazwa typu mówi kierunek; JSON-a to nie zmienia.
> - **`Models/` to typy wewnętrzne feature'a**, które nigdy nie wychodzą przez API: `ParsedRow` (szew parsera),
>   `TransactionFeatures` i `CategoryPrediction` (wejście i wyjście ML.NET), `TrainingSet`, `ModelCatalog`.
>   Dzięki temu sufiks `*Dto` coś znaczy zamiast wisieć na wszystkim.
> - **`Consts/` trzyma enumy i stałe.** Enum domenowy, zapisywany w bazie, idzie do `Domain/Consts/'
>   (`TransactionStatus`, `RuleDirection`, `AccountType`); enum ekranowy do `Features/<Feature>/Consts/`
>   (`BudgetStatus` z konwerterem, `MonthVerdict`, `ReservationStatus`, `TransactionDirection`, `CreateBudgetError`).
>   Tam też lądują stałe bez zachowania (`TransactionLimits`).
> - **Wyjątki mieszkają w feature'ach**, a nie w `Domain`: `Features/<Feature>/Exceptions/`. Jedyny wyjątek
>   generyczny — `EntityNotFoundException` — stoi w `Infrastructure/Exceptions/`.
>   ⚠️ Konsekwencja: `Infrastructure/BudgetScope` zna `Features.Budgets.Exceptions`, bo rzuca
>   `BudgetNotFoundException`. To jedyne miejsce, gdzie Infrastructure sięga po feature — alternatywą byłby
>   wyjątek generyczny, który nie mówi, czego nie znaleziono.

---

## 5. Model domenowy (z diagramu klas)

- **Konto**: Id, Nazwa, Typ
- **Transakcja**: Id, Data (DateOnly), Kwota (decimal), Opis, DuzyWydatek (bool), CategoryId, Confidence (decimal), Status
- **Kategoria**: Id, Nazwa
- **Budzet**: Id, Miesiac        (Etap 1)
- **PozycjaBudzetu**: Limit      (łączy Budzet ↔ Kategoria; Etap 1)
- **Regula**: Wzorzec → Kategoria
- **ImportCSV**: Id, Data        (batch importu → wiele transakcji)
- **Predykcja**: Kategoria, Pewnosc   (osobno, bo trzyma pewność ML do progu)

**Relacje:** Konto 1→* Transakcja; ImportCSV 1→* Transakcja; Transakcja *→1 Kategoria;
Transakcja 1→1 Predykcja; Regula *→1 Kategoria; Budzet 1→* PozycjaBudzetu; PozycjaBudzetu *→1 Kategoria.

> **REWIZJA — 2026-09-01 (review PR #1).** Powyższe polskie nazwy encji opisują **pojęcia domenowe**,
> nie identyfikatory. **W kodzie wszystkie nazwy są po angielsku** — `Transaction`, `Category`,
> `Account`, `Budget`, `BudgetItem`. Komentarze pozostają po polsku.
> Teksty widoczne dla użytkownika nie mogą być zaszyte w kodzie: backend trzyma je w
> `Resources/SharedResource*.resx` (przez `IStringLocalizer`), frontend w `web/public/i18n/*.json`
> (przez `ngx-translate`). Kultura domyślna: `pl`.

**Stany transakcji (enum `TransactionStatus`):**
`Imported` → (`powyżej progu`) `AutoCategorized` / (`poniżej progu`) `PendingReview`
`PendingReview` → `ManuallyCategorized`; `AutoCategorized` → (`poprawka`) `ManuallyCategorized`;
oba → `Confirmed`. Stan mapuje się wprost na wygląd wiersza w tabeli (żółty status / zielony ptaszek / neutralny).

Do bazy trafia **nazwa** stanu (kod słownika `TransactionStatuses`) — zmiana nazwy wymaga migracji danych (rewizja niżej).

> **REWIZJA — 2026-09-11: słowniki w bazie.** Wartość z zamkniętej listy zapisywana w bazie to **słownik**:
> tabela dziedzicząca po `DictionaryEntity`, z czytelnym **kodem jako kluczem głównym** (bez `BusinessId`
> i soft delete), seedowana przez `HasData`. Kolumna odwołująca się do słownika trzyma **kod**, nie liczbowe
> ID — przy budżecie stoi `PLN` (kod ISO 4217, nietłumaczony), żeby przeglądając bazę nie trzeba było niczego
> sprawdzać. Strażnik `Every_entity_has_business_id_and_soft_delete` dopuszcza wyłącznie `Entity`
> i `DictionaryEntity` i wymaga seeda każdego słownika.
> - **Relacje bez nawigacji** — klucz obcy zostaje w bazie; dotyczy także `Category` i `Account`.
> - Enumy zostają w C# dla logiki, a do bazy mają trafiać jako kod. Zmiana nazwy członka enuma jest wtedy
>   dozwolona, ale **wymaga migracji danych**.
>
> - Słownik na enumie dziedziczy po `DictionaryEntity<TEnum>` (`TransactionStatusDictionary`, `RuleDirectionDictionary`,
>   `AccountTypeDictionary`), a waluta po `DictionaryEntity<string>`. ⚠️ Kod jest generyczny, bo EF zakłada klucz obcy
>   tylko między właściwościami **tego samego typu CLR** — słownik z kluczem `string` nie połączy się z kolumną typu enum.
>   Seed idzie z `Enum.GetValues`, więc nowa wartość enuma dostaje wiersz słownika w migracji wygenerowanej razem z nią.
> - Zmiana liczby na kod w istniejącej kolumnie to migracja **pisana ręcznie** (`ALTER COLUMN ... USING CASE`):
>   wygenerowane `AlterColumn` zapisałoby `'1'` zamiast `'AutoCategorized'` i klucz obcy odrzuciłby dane.
>
> ⚠️ **Stan wdrożenia:** słowniki zrobione (`Currency`, `TransactionStatuses`, `RuleDirections`, `AccountTypes`,
> migracja `EnumDictionaries`). Nawigacje usunięte (schemat bez zmian) — nazwę kategorii dociąga złączenie albo
> podzapytanie po `db.Categories`. Konsekwencja: wiersz nadrzędny, którego klucz jest potrzebny dzieciom (np. `ImportBatch`
> przy imporcie), zapisuje się pierwszym `SaveChanges` wewnątrz transakcji, bo bez nawigacji EF nie uzupełni klucza sam.

> **REWIZJA — 2026-09-12: encje z zachowaniem i numeracja enumów** (plan `plans/backend-conventions-entities.md`).
> - **Encja nie ma publicznych setterów.** Wszystkie właściwości są `{ get; protected set; }`, komplet wymaganych
>   pól idzie **konstruktorem**, a stan zmienia się **metodą o nazwie operacji**: `Budget.Disable(at)`,
>   `Transaction.Recategorize(categoryId, status, confidence)`, `SavingsReservation.Settle(at, transactionBusinessId)`,
>   `ImportBatch.CountImported()`, `Entity.MarkDeleted(at)` / `Restore()`. Pola, które muszą ruszać się razem,
>   mają jedną metodę — rozjazd kategorii, statusu i pewności jest niewidoczny na ekranie.
> - ⚠️ **Metody encji nie podejmują decyzji feature'a.** Encja przyjmuje trójkę (kategoria, status, pewność),
>   ale o tym, CO w nią wpisać, decyduje handler: próg pewności i `ManualCategoryCorrection` zostają w feature'rze.
>   Encja nie zna zegara, bazy ani progu — datę i czas dostaje w argumencie.
> - ⚠️ **EF materializuje encje PO KONSTRUKTORZE** (wiąże parametry po nazwach właściwości), więc nazwy parametrów
>   nie są dowolne, a zmiana nazwy parametru wywala materializację w runtime, nie w kompilacji. Słowniki też mają
>   konstruktor z kodem, a `HasData` buduje je tym konstruktorem.
> - **Deterministyczny `BusinessId` seedów** nadaje jawne `WithSeedBusinessId<T>(guid)` — jedyna droga, którą
>   identyfikator da się zmienić po utworzeniu, i wyłącznie dla danych seedowanych.
> - **Enumy numerujemy od 1**, jawnie przy każdym członie, i trzymamy w folderze `Consts` (patrz §4).
>   `0` przestaje być legalną wartością, więc pominięte pole w JSON-ie albo niezainicjalizowana właściwość nie
>   udaje świadomego wyboru. Na słownikach w bazie wychodzi to jako naruszenie klucza obcego — kod spoza słownika.
>   Złapane dwa razy przy tej zmianie: konto bez `Type` w teście i reguła bez `direction` w `data/category-rules.json`
>   (brak pola = `Any` jest teraz mapowany jawnie w `LocalRulesSeed`). Pilnuje tego `EnumConventionsTests`.

> **REWIZJA — 2026-09-02: czym jest budżet.** Powyższy opis („Budzet: Id, Miesiac" + pozycje
> z limitami) był niepełny i doprowadził do dwóch błędów. Ustalenie użytkownika:
>
> **Budżet to byt abstrakcyjny — zbiór zasad, na których pracują procesy wokół
> zaimportowanych transakcji.** Z tego wynika:
> - **Transakcje należą do budżetu** (`Transaction.BudgetId`), a import w kroku 1 wskazuje,
>   na który budżet naliczać.
> - **Budżet ma własny bilans.** `Budget.InitialBalance` to punkt startu;
>   `bilans(dzień) = InitialBalance + suma transakcji budżetu z datą ≤ dzień`.
>   Ujemny bilans początkowy jest dozwolony — debet to legalny stan konta.
> - **Kilka budżetów na ten sam miesiąc jest poprawne** — porównywanie wariantów tych samych
>   danych. Rozróżnia je NAZWA, nie okres. Nie dodawaj ograniczenia unikalności po miesiącu.
> - **Deduplikacja importu działa W OBRĘBIE BUDŻETU**, nie globalnie. To wynika wprost
>   z powyższego: skoro budżety służą do porównywania wariantów tych samych danych, ten sam
>   wyciąg MUSI dać się wgrać na drugi budżet. Przy zasięgu globalnym drugi wariant
>   przychodził pusty — każdy wiersz był „duplikatem" wiersza z pierwszego budżetu.
>   Dlatego `POST /api/import/preview` też przyjmuje `budgetId`: bez niego podgląd
>   pokazywałby inny wynik niż zapis.
> - **Dashboard liczy wszystko dla WYBRANEGO budżetu.** Wcześniej `budgetId` służył wyłącznie
>   do zsumowania limitów, więc przełączanie budżetu nie zmieniało żadnej liczby na ekranie.
> - Kafel i wykres „Stan budżetu" pokazują **bilans na dany dzień**, nie narastające wydatki
>   w okresie. Wykres startuje od bilansu otwarcia (`InitialBalance` + wszystko sprzed okna),
>   bo data nie przenosi pieniędzy.
> - `BudgetItem` (limity per kategoria) to nadal Etap 1 i **inna wielkość niż bilans** —
>   nie mieszaj ich na jednym wykresie.

> **REWIZJA — 2026-09-13: limity wydatków (Etap 1).** Decyzje użytkownika i to, co z nich wynika w kodzie
> (`Features/Limits`, ekran `/limits`, makieta Figma — strona „Limity wydatków"):
> - **Limit na KATEGORIĘ, a miesięczny limit budżetu to ich SUMA** — nie osobne pole. **Bez podpowiedzi kwot**:
>   prognozy to osobne zadanie (dlatego kreator budżetu już nie obiecuje „podpowiemy limity").
> - **Limit ma historię** (`BudgetItem.ValidFrom` / `ValidTo`), tak jak cel oszczędnościowy. Zmiana kończy poprzedni
>   limit miesiąc wcześniej i zakłada nowy; każdy miesiąc liczy się z limitem, który obowiązywał W NIM.
>   ⚠️ Każde miejsce sumujące `BudgetItems` musi filtrować po miesiącu — suma wszystkich wierszy liczy każdą zmianę
>   kwoty jako osobny limit (tak było w `BudgetListItemReader`, poprawione).
> - **Historia jest zamknięta**: zmiana istniejącego limitu wstecz to 409. Wyjątek: PIERWSZY limit kategorii wolno
>   zadeklarować wstecz (inaczej cała dotychczasowa historia zostaje „bez limitu").
> - **Próg ostrzeżenia ustawiany przy każdym limicie** (`WarningThreshold`, domyślnie 80%); stan paska liczony na kwotach,
>   nie na zaokrąglonym procencie.
> - **Do limitu liczą się wszystkie wydatki z kategorią, także oznaczone jako duże.** Wydatki bez kategorii nie liczą się
>   do żadnego limitu i ekran mówi o nich osobnym zdaniem. Kategorie przychodowe (wszystkie reguły `Income`) i
>   „Oszczędności" nie dostają limitu i nie wchodzą do „wydane poza limitami".
> - Przełącznik budżetu to wspólny `core/budget-switcher` — wybór idzie do ADRESU, bo adres wygrywa z `ActiveBudget`.

> **REWIZJA — 2026-09-14: zlecenia stałe** (etap 1 zgłoszenia #18 na tablicy; `Features/StandingOrders`, ekran
> `/standing-orders`, makieta Figma — strona „Zlecenia”):
> - **Zlecenie stałe to osobny byt** („Czynsz”) z regułą: tytuł ZAWIERA frazę (≥ 3 znaki, to dane — nie wzorzec LIKE)
>   + ZAKRES kwoty wydatku. Zakres, nie jedna kwota, bo czynsz po podwyżce dalej ma być czynszem.
> - ⚠️ **Zlecenie TYLKO SIĘ PRZYPINA** (`Transaction.StandingOrderBusinessId`) — **nie zmienia kategorii** (decyzja
>   użytkownika). Kolumna „Kategoria” na ekranie to najczęstsza kategoria PRZYPIĘTYCH transakcji.
> - Przypinanie **wstecz** (zapis/zmiana zlecenia przelicza całą historię budżetu) i **przy imporcie** (w tej samej
>   transakcji bazodanowej co zapis wierszy). Transakcja należy do jednego zlecenia — pierwsze wygrywa.
> - ⚠️ **Ręczne „Odepnij” jest pamiętane** (`StandingOrderUnpinnedFrom`) — bez tego każda zmiana reguły przypinałaby
>   transakcję z powrotem. Pamiętane jest KONKRETNE zlecenie, więc transakcja może trafić do innego.
> - Zlecenie jest ZASADĄ budżetu, jak cel oszczędnościowy: **reset je zostawia, usunięcie zabiera**, przywrócenie
>   oddaje, purge kasuje (`BudgetChildren.SoftDeleteSavingsAsync`, `BudgetPurger`).
> - Lista transakcji ma filtr `standingOrderId` i okruszek `?origin=standing-orders` („Przejdź do powiązanych”).
> - Reguł jest wiele (jsonb, łączone „lub”, każda z własnym zakresem kwot). Zakończenie (`EndMonth`) to nie usunięcie:
>   po ostatnim miesiącu zlecenie nie jest oczekiwane ani liczone w sumie, a import go już nie przypina.

> **REWIZJA — 2026-09-14: zlecenia epizodyczne ZASTĄPIŁY flagę „duży wydatek”** (etap 2 zgłoszenia #18;
> `Features/EpisodicOrders`, ekran `/episodic-orders`, makiety Figma — strona „Zlecenia”):
> - **`Transaction.IsLargeExpense` nie istnieje.** Wydatek jednorazowy to transakcja ZREALIZOWANEGO zlecenia
>   epizodycznego — na tym stoi dowód na ekranie celów (`GetSavingsQueryHandler`). Migracja `EpisodicOrders` przeniosła
>   flagi (tylko wydatki z budżetem) i usunęła kolumnę. Akcji masowej nie ma: każde zlecenie potrzebuje nazwy.
> - ⚠️ **Jedno źródło liczb:** zaplanowane ma plan (kategoria, kwota, termin), zrealizowane wskazuje transakcję
>   i kwotę, datę oraz kategorię bierze Z NIEJ. Plan zostaje po realizacji — po nim poznajemy, co da się
>   „cofnąć do zaplanowanych”.
> - **„Załóż cel oszczędzania” tworzy zwykłą rezerwację**, którą zlecenie RZĄDZI: zmiana planu przepisuje nierozliczoną
>   rezerwację, usunięcie zlecenia ją zabiera, „Oznacz jako kupione” rozlicza ją ZAKUPEM (nie wypłatą z oszczędności —
>   warunki z ekranu rezerwacji tu nie obowiązują). Uzbierane liczy `GetSavingsReservationsQueryHandler`, nie drugi kod.
> - Zrealizowane, którego transakcja zniknęła (usunięcie, reset), jest ukryte, a nie kasowane — przywrócenie transakcji
>   je oddaje. Cykl życia budżetu jak przy zleceniach stałych (reset zostawia, usunięcie zabiera).
> - Oznaczenie z listy transakcji idzie bez `budgetId` — serwer bierze budżet TRANSAKCJI, bo lista pokazuje kilka naraz.

> **REWIZJA — 2026-09-14: wpłaty na cel zamiast kolejki zbierania** (zgłoszenie #23, makiety Figma — strona
> „Cele oszczędzania”, `239:2030` i `239:2116`):
> - ⚠️ **Uzbierane to suma RĘCZNYCH wpłat** (`SavingsReservation.Contributions`, jsonb). Kolejka, która rozkładała stan
>   konta od najbliższego terminu, nie istnieje — pokazywała 100% zaraz po założeniu rezerwacji przy pełnym koncie.
> - **Dwa limity wpłaty:** nie więcej niż brakuje do kwoty rezerwacji i nie więcej niż zostało na koncie po wpłatach na
>   inne nierozliczone cele (`AvailableToContribute`). Kwoty rezerwacji (i planu zlecenia epizodycznego) nie da się
>   obniżyć poniżej wpłat.
> - **Wolne środki = stan konta − pełne kwoty NIEROZLICZONYCH rezerwacji** (decyzja użytkownika: wpłaty ich nie zmieniają).
>   ⚠️ Odwraca to decyzję z #11: rozliczona rezerwacja PRZESTAJE pomniejszać wolne środki.
> - Istniejące rezerwacje dostały pustą listę wpłat — dawnego „uzbieranego” nie da się odtworzyć jako wpłat.

> **REWIZJA — 2026-09-30: okładka logowania** (makieta Figma — strona „Dashboard”, „Splash — sprawdzanie logowania”
> i „Splash — wczytywanie danych”; `core/auth-splash`, `public/boot-splash.js`):
> - Podczas logowania było widać powłokę z samą górną belką, przekierowanie, znów powłokę i ładowanie. Teraz pełnoekranowa
>   okładka z logo przykrywa powłokę (ta jest `inert`) aż do gotowości aplikacji.
> - ⚠️ **Tylko przy autentykacji** (decyzja użytkownika): startuje widoczna po powrocie z Identity (`/auth-callback`),
>   zapala się przy braku sesji i wylogowaniu. Odświeżenie strony z ważną sesją jej nie pokazuje.
> - „Gotowa” = jest sesja, pierwsza nawigacja się skończyła i żadne żądanie HTTP nie leci przez 250 ms
>   (`PendingRequests`, interceptor liczy wszystkie żądania). Ekran zaczyna żądania po własnym pierwszym renderze, więc sam
>   koniec nawigacji byłby za wcześnie. Bezpiecznik 10 s odkrywa aplikację mimo trwających żądań, ale nigdy bez sesji.
> - Na czas ładowania paczki stoi statyczna kopia w `index.html` (`#boot-splash`), zapalana przez `boot-splash.js` tylko
>   przy logowaniu. Osobny plik, nie skrypt inline — CSP nie zezwala na inline. Teksty statusu tylko w `pl.json`/`en.json`;
>   statyczna kopia ma puste miejsca na wersję i status o tej samej wysokości, żeby przejście do wersji Angulara nie skakało.

> **REWIZJA — 2026-09-30: wpłata na cel ze zwykłego konta** (makiety Figma — strona „Cele oszczędzania”, `343:2049`,
> `343:2069`, `343:2143`; strona „Dashboard”, `343:4724`):
> - Wpłata ma **źródło** (`ContributionSource`: `Savings` domyślnie, `Regular`) i — dla `Regular` — **kategorię limitu**
>   wybieraną przy wpłacie (`SavingsContribution.CategoryBusinessId`). Kategorię ograniczają te same reguły co limity
>   (`LimitCategories`), więc „Oszczędności” odpadają.
> - ⚠️ **Wpłata ze zwykłego konta nie jest transakcją.** Bank i tak wyśle wyciąg, więc druga transakcja zdublowałaby ruch.
>   Do limitu wlicza ją `LimitSpending` z listy wpłat, po dacie wpłaty, i tylko dla rezerwacji NIEROZLICZONYCH —
>   rozliczenie zakupem tworzy prawdziwą transakcję w swojej kategorii, więc wpłata liczona dalej byłaby podwójna.
>   `LimitSpending` jest jedynym miejscem liczenia „wydane”: ekran limitów i podgląd w oknie wpłaty czytają tę samą liczbę.
> - **Limity wpłaty:** z oszczędności jak dotąd (brakująca kwota i stan konta po wpłatach na inne cele); ze zwykłego konta
>   tylko brakująca kwota — stanu zwykłego konta aplikacja nie zna, wydatki wchodzą z wyciągów. Przekroczenie limitu
>   kategorii **ostrzega, nie blokuje**.
> - `AvailableToContribute` liczy wyłącznie wpłaty z oszczędności. **Wolne środki = stan konta − (kwoty rezerwacji − wpłaty
>   ze zwykłego konta)** — część pokryta ze zwykłego konta nie obciąża oszczędności. To rozszerza decyzję z #23 („wpłaty
>   nie zmieniają wolnych środków”), która dotyczyła wpłat z oszczędności.
> - „Zarezerwowane na zwykłym koncie” (`ReservedOnRegular`) to suma wpłat `Regular` na rezerwacje nierozliczone: nagłówek
>   ekranu rezerwacji i kafel dashboardu (tylko gdy większe od zera; nie zależy od okna dat, to stan na dziś).
> - Migracja `ContributionSource` to wyłącznie dane (wpłaty siedzą w `jsonb`): istniejące wpłaty dostają `Source = 1`
>   i brak kategorii.

> **REWIZJA — 2026-12-23: aplikacja tymczasowo wyłączona, landing o tym mówi.** API i serwer tożsamości są zatrzymane,
> a plan App Service zszedł z B1 na F1 (B1 kosztuje także przy zatrzymanych aplikacjach). Zmiana zrobiona przez `az`,
> poza Terraformem; F1 nie obsługuje własnych domen, więc wiązania i certyfikaty `api.` i `auth.wydatki.com` są zdjęte.
> - Landing: `APP_OFF` w `app.ts` pokazuje komunikat i chowa logowanie, prośbę o dostęp oraz pobieranie APK.
> - ⚠️ `terraform apply` przywróci płatny plan B1, domeny i certyfikaty — nie uruchamiaj go przypadkiem.
> - Włączenie z powrotem: `terraform apply`, `az webapp start` dla obu aplikacji, potem `APP_OFF` na `false`.

> **REWIZJA — 2026-09-30: landing dla zwykłego użytkownika** (makieta Figma — strona „Landing — beta i dokumenty”,
> ramka „Landing — strona główna v3, od produktu”; zastępuje decyzję z #12 „prezentacja projektu, nie landing produktu”):
> - Ktoś z zewnątrz uznał stronę za „bardzo techniczną”. Adresatem jest teraz człowiek, który chce zobaczyć, na co idą jego
>   pieniądze: prosty język, prawdziwe zrzuty ekranu, jedno wezwanie do działania (prośba o dostęp do bety). Żargon
>   (ADR-y, izolacja w bazie, ML.NET, roadmapa) wyleciał ze strony; został w repozytorium, a stronie służy jedno zdanie
>   „Programujesz? Kod jest otwarty”. Test pilnuje braku żargonu.
> - Układ: tekst do lewej, tytuł sekcji w lewej kolumnie i lista w prawej (zamiast wyśrodkowanych nagłówków i rzędu kart),
>   zero emoji i gradientów, jeden kolor akcentu (Primary). Złoty (Warn-300) tylko jako akcent TEKSTU na ciemnej zieleni.
>   Kolory wyłącznie z tokenów (`--ds-*`; do mostu dopisane `warn-300`, `neutral-300`, `error-600`).
> - ⚠️ Logo tylko w górnym pasku (decyzja właściciela) — stopka go nie ma; test pilnuje, że jest dokładnie jedno.
> - Czcionka IBM Plex Sans na całej stronie, także na statycznych stronach dokumentów (`public/fonts` + `@font-face`
>   w `legal.css`; poza bundlem Angulara nie ma skąd wziąć fontu). Przycisk: biały tekst na Primary-700 (kontrast > 5:1),
>   zaokrąglenie 8px, waga 600; NG-ZORRO wypadł z landingu (strona nie używa jego komponentów).
> - ⚠️ Zrzuty ekranu mają obcięty górny pasek, bo pochodziły sprzed zmiany nazwy na „Wydatki.com” i pokazywały
>   „BudgetTracker”. To rozwiązanie tymczasowe — trzeba zrobić nowe zrzuty z działającej aplikacji.

> **REWIZJA — 2026-09-30: prośby o dostęp do bety z landingu** (makiety Figma — strona „Landing — beta i dokumenty”
> oraz „Logowanie (Identity)”, ramka „Admin — prośby o dostęp”; `BetaAccessRequest`, `BetaRequestsController`):
> - Formularz na landingu (adres + zgoda) wysyła `POST /api/beta-requests` do **serwera tożsamości**, nie do API budżetu:
>   adres należy do osoby bez konta, a zaproszenia (`BetaInvite`) już tam żyją. Nowa tabela `BetaAccessRequests`
>   (unikalny znormalizowany adres, data, **wersja dokumentów zaakceptowana przy zapisie**).
> - ⚠️ Endpoint jest publiczny: CORS tylko dla originów `Clients:Landing:Origins` (pusta lista = formularz nie działa, nie
>   „działa dla wszystkich”), limit 5 żądań / 10 min na IP, pole-pułapka `website`. Odpowiedź `202` jest taka sama dla nowego
>   adresu, powtórki i wykrytego bota — formularz nie ma służyć do sprawdzania, kto jest na liście. Adresów nie logujemy.
> - Zgoda jest warunkiem zapisu (serwer odrzuca `consent=false`), a jej wersja to `BetaAccessRequestService.ConsentVersion`.
>   ⚠️ **Podbij ją razem ze zmianą treści** `regulamin.html` / `polityka-prywatnosci.html` — zgoda pod starą wersją dotyczy
>   starego tekstu.
> - Panel administratora: zakładka „Prośby o dostęp” (Zaproś = dopisanie do `BetaInvite` + oznaczenie prośby; Usuń nie rusza
>   zaproszenia ani konta). Oba działania idą do dziennika audytu (`BetaRequestInvited`, `BetaRequestRemoved`). Liczba na
>   zakładce jest w `ViewData` ustawianym w `OnActionExecutionAsync`, żeby nie dopisywać jej do czterech modeli widoków.
> - Dokumenty (regulamin, polityka prywatności, usuwanie konta, kontakt) to **statyczny HTML w `public/` landingu** — landing
>   celowo nie ma routera. Adresy bez `.html` daje `routes` w `staticwebapp.config.json` (lokalnie działają tylko z `.html`).
>   Wzorem struktury był serwis o podobnym profilu, treść dopasowana do faktów tej aplikacji.
> - Retencja adresu z prośby: czas aktywności konta + 30 dni po jego usunięciu (decyzja właściciela). ⚠️ **Nie ma jeszcze
>   automatycznego kasowania** — usuwa się ręcznie w panelu; polityka obiecuje termin, którego nic samo nie pilnuje.

> **REWIZJA — 2026-09-03: cykl życia budżetu.** Ekran „Ustawienia → Budżety" (issue #3)
> wprowadza cztery operacje, których wcześniej nie było. Różnice między nimi są subtelne
> i pomylenie ich daje błąd, którego nie widać na ekranie.
>
> | Operacja | Co robi | Co zostaje |
> |---|---|---|
> | **Wyłączenie** (`DisabledAt`) | zamyka budżet na **nowe dane** | wszystko; zarządzanie działa normalnie |
> | **Reset** | stempluje `DeletedAt` na transakcjach, importach i limitach | budżet z nazwą, walutą, miesiącem, `InitialBalance` **oraz celem i rezerwacjami** |
> | **Usunięcie** | to co reset **plus** cele, rezerwacje i stempel na samym budżecie | wszystko, przez `RetentionDays` |
> | **Przywrócenie** | zdejmuje stempel z budżetu i dzieci skasowanych **razem z nim** | — |
>
> - **`DisabledAt` to NIE `DeletedAt`.** Wyłączony budżet jest w pełni widoczny — filtr globalny
>   go nie dotyczy. Wyłączenie zamyka go na import i dopisywanie transakcji, a **nie** na edycję,
>   reset, usunięcie i przywrócenie; inaczej byłoby pułapką, z której trzeba się wygrzebywać
>   ponownym włączeniem. Import na wyłączony budżet to **409**, nie 400 — żądanie jest poprawne,
>   to stan zasobu na nie nie pozwala. Sprawdzenie działa też w **podglądzie**: bez tego
>   użytkownik przeszedłby cały stepper i dopiero „Zapisz" powiedziałoby mu, że się nie da.
> - **Przywracanie porównuje znacznik czasu.** Wracają tylko dzieci, których `DeletedAt` równa się
>   `DeletedAt` budżetu. Bez tego reset wykonany przed usunięciem zostałby po cichu cofnięty.
> - **`GET /api/budgets` to jedyne miejsce w aplikacji z `IgnoreQueryFilters()`.** Ekran ustawień
>   pokazuje usunięte jako czwarty stan — bez tego nie byłoby gdzie ich przywrócić.
> - **Okno retencji jest USTAWIENIEM** (`Budgets:RetentionDays`), nie liczbą w kodzie ani w tekście
>   tłumaczenia. Front dostaje je razem z listą i wstawia do modala usuwania. Po jego upływie
>   sprzątanie kasuje fizycznie — `BudgetPurger` to jedyne miejsce, w którym dane naprawdę znikają,
>   i dlatego idzie przez `ExecuteDelete`, a nie `db.Remove` (to drugie znaczy tu „ostempluj").
>
> **REWIZJA — 2026-09-12: dwa wejścia do sprzątania, jedna mechanika.** Mechanika kasowania siedzi
> w `Features/Budgets/Services/BudgetPurger.cs`, a handlery różnią się WYŁĄCZNIE progiem czasu:
> - `purge-deleted-budgets` (cron z `Budgets:PurgeCron`) — kasuje to, co przeleżało okno retencji.
> - `purge-deleted-budgets-now` — kasuje **wszystko oznaczone do usunięcia**, bez czekania.
>   Istnieje, bo „usuń teraz" jest potrzebne, gdy w budżecie wylądowały dane, których nie wolno
>   trzymać ani dnia dłużej (import na zły budżet, cudzy wyciąg).
>
> ⚠️ To drugie zadanie stoi na **`Cron.Never()`** i nie wolno mu dać harmonogramu. Rejestrujemy je
> jako cykliczne tylko po to, żeby było widoczne w `/hangfire` z przyciskiem „Trigger now" —
> Hangfire nie ma innego sposobu pokazania zadania uruchamianego ręcznie. Cron sprowadziłby okno
> retencji do zera i zamieniłby komunikat z modala usuwania w kłamstwo przy pierwszym przebiegu.
> W storage widać to wprost: wpis ma cron `0 0 31 2 *` i **nie ma pola `NextExecution`**.
>
> ⚠️ Warunek `DeletedAt != null` należy do `BudgetPurger`, nie do handlerów. Gdyby każdy budował
> własne zapytanie, to jego pominięcie zamieniłoby wymuszone sprzątanie w „skasuj wszystko" —
> bez ostrzeżenia i bez możliwości cofnięcia. Pilnują tego testy w `BudgetSettingsTests`.
> Wymuszony przebieg loguje się na poziomie `Warning`, bo pomija obietnicę daną użytkownikowi,
> a historia przebiegów jest audytem.
>
> Konsekwencja, o której trzeba wiedzieć: panel jest dostępny tylko w Development, więc na
> produkcji nie ma dziś czym tego wyzwolić. Dla narzędzia kasującego dane z pominięciem retencji
> to właściwość, nie brak — wejście dla użytkownika ma sens dopiero z ekranem, który pyta „na pewno".
>
> **REWIZJA — 2026-09-12: cele oszczędzania i rezerwacje są DZIEĆMI budżetu.**
> `SavingsGoal.BudgetBusinessId` i `SavingsReservation.BudgetBusinessId` przypisują je do budżetu
> (zwykła kolumna, bez relacji EF, jak przy transakcji), a zasięg ekranów rozstrzyga `SavingsBudgetScope`
> — ta sama reguła budżetu domyślnego co na dashboardzie i liście transakcji.
>
> ⚠️ **Cykl życia budżetu tego nie honorował.** Oba typy powstały PO `BudgetChildren`, więc nikt ich
> tam nie dopisał: usunięcie budżetu zostawiało żywy cel wskazujący na budżet, którego nie widać,
> przywrócenie wracało bez niego, a `BudgetPurger` — jedyne miejsce kasujące fizycznie — robił
> z nich SIEROTY na zawsze. Na bazie deweloperskiej wyszło z tego 1 cel i 12 rezerwacji bez budżetu.
>
> ⚠️ **`SoftDeleteAsync` i `SoftDeleteSavingsAsync` są rozdzielone celowo**, bo pierwsza ma dwóch
> wywołujących o różnych intencjach. Usunięcie woła obie; **RESET woła tylko pierwszą**, bo cel
> i rezerwacja są ZASADĄ, nie danymi — przeżywają reset tak samo jak nazwa i bilans początkowy.
> Dopisanie oszczędności do wspólnej metody kasowało cel przy resecie; złapał to
> `Reset_leaves_the_goal_and_reservations_alone`, a nie przegląd kodu.
> - **Dashboard nie ukrywa wyłączonych budżetów** — historię ogląda się także po zamknięciu
>   budżetu. Oznacza je tagiem i gasi kafle dopisujące dane. Ukrycie ich byłoby cichym
>   skasowaniem widoku na przeszłość.

> **REWIZJA — 2026-09-14: powiązany budżet oszczędnościowy** (zgłoszenie #10). Pierwsza wersja tego
> zadania próbowała rozwiązać „dwa konta w jednym budżecie" nową encją `Account` biorącą udział
> w imporcie i parowaniem transakcji między dwoma kontami. User to odrzucił — zbyt duża konstrukcja
> wbrew zasadzie „budżet to zbiór reguł grupowania zaimportowanych transakcji". Konto **nadal nie
> bierze udziału w imporcie** (rewizja z §6 zostaje w mocy) — poniższe podejście jej nie odwraca.
>
> - **Konto oszczędnościowe importuje się jako OSOBNY budżet**, dokładnie dzisiejszym mechanizmem
>   („kolejny budżet, kolejny CSV") — zero zmian w `CommitImportCommandHandler` po stronie zapisu wierszy.
>   `Budget.LinkedSavingsBudgetBusinessId` (bez FK, jednokierunkowo z głównego na oszczędnościowy)
>   łączy oba budżety. Ekran tworzenia budżetu ma opcję „Dodaj połączony budżet oszczędnościowy",
>   zakładającą oba budżety jedną operacją.
> - **Reguła transferu (`Budget.SavingsTransferRules`, jsonb) rozpoznaje WŁASNE transakcje budżetu
>   głównego** będące przelewem do/z powiązanego — ten sam kształt co `StandingOrderRule` (tytuł
>   zawiera frazę + zakres kwoty, „lub"), świadomie NIE rozszerza `StandingOrder`: rytm i „czy zeszło
>   w tym miesiącu" nie mają tu zastosowania. ⚠️ W odróżnieniu od zleceń stałych dopasowanie działa
>   na WARTOŚCI BEZWZGLĘDNEJ i **niezależnie od znaku kwoty** — transfer do oszczędności jest
>   wydatkiem, powrotny przychodem, jedna reguła łapie oba kierunki.
> - **Przypięcie (`Transaction.SavingsTransferBudgetBusinessId`) NIE zmienia kategorii ani opisu** —
>   historia zostaje 1:1 z bankiem. Wyklucza transakcję z `totalExpenses`/`totalIncome`/rozbicia po
>   kategoriach na dashboardzie i liście transakcji. **Bilans budżetu — bez zmian, świadomie**:
>   przelew i tak jest realną operacją na koncie, a wykluczenie zepsułoby stan na dzień, w którym
>   tylko jedna noga pary mieści się w oknie dat.
> - **Deduplikacja importu nie wymagała zmian.** Ryzyko z issue („zasięg dedup: budżet czy konto")
>   okazało się nieaktualne — `IdentityKey()` formatuje kwotę ZE ZNAKIEM, więc -1500 i +1500 tej
>   samej pary transferowej nigdy nie mają tego samego klucza.
> - **`SavingsAccount.BalanceAsync` naprawiony przy okazji.** Fallback po kategorii „Oszczędności"
>   (reguła na słowo „przeniesien") liczy wpłaty i wypłaty ze znakiem, ale w praktyce łapał tylko
>   wpłaty — wypłaty z konta oszczędnościowego mają inny opis, więc nigdy nie dostawały tej kategorii,
>   a licznik rósł bez końca. Budżet z powiązaniem czyta teraz PRAWDZIWY bilans budżetu
>   oszczędnościowego (`InitialBalance` + suma jego transakcji) — fallback zostaje wyłącznie dla
>   budżetów bez powiązania.
> - **Usunięcie powiązanego budżetu oszczędnościowego czyści link i reguły na budżecie głównym** —
>   inaczej zostałoby martwe wskazanie na budżet, którego nie widać. Przywrócenie usuniętego budżetu
>   NIE oddaje powiązania: user wskazuje je ponownie świadomie.
>
> Poza zakresem: integracja z celem oszczędnościowym (#7) — `MonthlyTotalsAsync` w `GetSavingsQueryHandler`
> dalej czyta „odłożone"/„wypłacone" z kategorii, nie z powiązanego budżetu; to osobne zadanie.

> **REWIZJA — 2026-09-29: okres rozliczeniowy zamiast miesiąca kalendarzowego (limity i zlecenia).**
> Wypłata przychodzi np. 28., więc limity ustawiane „na miesiąc" pokazywały poprzedni okres, a nie ten, w którym
> użytkownik faktycznie wydaje. Makiety: Figma `335:2772` (Ustawienia, edycja budżetu) i `335:3323` (Limity).
>
> - **Dzień początku okresu (1–28) jest ustawieniem BUDŻETU** (`Budget.PeriodStartDay`, domyślnie 1, check constraint
>   w bazie), edytowanym w Ustawieniach obok nazwy i bilansu. Limity, zlecenia i cele już działały w zakresie jednego
>   budżetu, więc jedno ustawienie na konto rozjeżdżałoby się przy dwóch budżetach. Dni 29–31 odpadają: nie istnieją w każdym
>   miesiącu, a reguła dla krótkich miesięcy byłaby źródłem błędów granicznych.
> - **Okres nosi nazwę miesiąca, w którym się KOŃCZY** (28.09–27.10 = „październik"): pensja z 28.09 finansuje październik.
>   Kluczem okresu jest nadal pierwszy dzień tego miesiąca — ten sam typ co `BudgetItem.ValidFrom` i `DueMonth`, więc
>   historia limitów i zleceń NIE wymaga przeliczania, a budżety z dniem 1 zachowują się dokładnie jak dotąd.
>   Reguły w jednym miejscu: `Domain/BillingPeriod.cs`.
> - **Zakres:** limity oraz zlecenia stałe i epizodyczne (ekrany z „bieżącym miesiącem"). Dashboard zostaje na
>   kroczących 30 dniach (§7), oszczędności i rezerwacje na miesiącu kalendarzowym — dotykałyby danych, których zmiana nie była
>   potrzebna do zgłoszonego problemu. Wybór budżetu domyślnego dalej rozstrzyga miesiąc kalendarzowy.
> - ⚠️ **Zmiana dnia działa WSTECZ:** granice okresów przesuwają się także w historii, więc te same transakcje wpadną do innych
>   okresów. Modal edycji ostrzega o tym alertem na górze, po faktycznej zmianie wartości (jak alert o bilansie).
> - `PUT /api/budgets/{id}`: brak `periodStartDay` w żądaniu = bez zmiany (CLI i stare klienty nie mogą po cichu zresetować okresu do 1).
> - Odstępstwo od makiety: zakres dat („28.09 – 27.10.2026") pokazujemy tylko przy dniu > 1, bo dla miesiąca kalendarzowego
>   nic nie dodaje do nazwy miesiąca. Wybór okresu zostaje w „Konfiguracji" (jak przed zmianą), a nie na pasku nad tabelą.

> **REWIZJA — 2026-09-29: publikacja modelu zakłada brakujący kontener użytkownika.** Kontener na modele (nazwa = id konta,
> `UserBlobContainer`) miał powstawać RAZ przy rejestracji, a jego brak w trakcie pracy miał być twardym błędem. Na produkcji
> zamieniło to trening, który się już policzył, w stracony przebieg (`ContainerNotFoundException`, zadanie bez ponowień).
> `ModelStore.Publish` robi teraz `CreateIfNotExists` i loguje ostrzeżenie — widoczność przeniesiona z przerwanego treningu do logu.
> - ⚠️ **Pusty identyfikator** (`Guid.Empty`) odrzucają i zadanie, i `Publish`: bez tego zakładanie w locie stworzyłoby kontener
>   „00000000-…" bez właściciela.
> - Logi: zgłoszenie, start, koniec (metryki) i niepowodzenie treningu niosą `UserId` i `JobId`. Ślad SUKCESU to wiersz `ModelVersion`
>   (konto, zgłoszenie, metryki, ETag); niepowodzenia są tylko w logu i w panelu Hangfire (dev). Osobna tabela audytu nie powstała.
> - Przyczyna potwierdzona na produkcji (2026-09-29): konto nie miało kontenera — `PUT` zwrócił `201 Created`, nie `409`, a autoryzacja
>   tożsamością zarządzaną działała. Kontener `shared` z Terraforma to inny kontener niż użytkownika (nazwa = id konta). Rejestracja tego
>   konta nie założyła kontenera (wywołanie `/container` nie doszło do skutku); od teraz naprawia to pierwszy trening.

> **REWIZJA — 2026-09-30: saldo po operacji jest zapisywane przy transakcji (`Transaction.BalanceAfter`).** Po imporcie dwóch plików
> z różnych okresów wyliczony bilans rozjeżdżał się z bankiem, a rekord nie niósł tego, co bank pokazał. Makieta: Figma `342:5571`.
> - **Tylko dana z wyciągu.** Bilans budżetu nadal jest WYLICZANY (`InitialBalance` + suma kwot) i nic nie czyta nowego pola — świadoma
>   decyzja właściciela; pole ma być punktem odniesienia, gdy wyliczenie rozjedzie się z bankiem.
> - `decimal?`: puste dla transakcji ręcznych i gdy bank salda nie podał albo nie da się go odczytać (brak salda NIE odrzuca wiersza).
>   Parsery: PKO „Saldo po transakcji", mBank „#Saldo po operacji".
> - ⚠️ Saldo NIE wchodzi do klucza deduplikacji (`ParsedRow.IdentityKey`) — ten sam wiersz z saldem i bez salda to jedna transakcja.
>   Scalona pozycja (kilka wierszy o tym samym kluczu) niesie saldo OSTATNIEGO z nich.
> - Saldo jedzie przez podgląd i wraca z frontu przy zatwierdzeniu (serwer nie trzyma podglądu).
> - Lista transakcji: kolumna „Saldo po operacji" za kwotą, sortowalna (`sort=balance`, także w CLI); wiersze bez salda zawsze na końcu.
> - Istniejące transakcje zostają bez salda (na dzień zmiany w bazie ich nie było); dedup pomija duplikaty, więc ponowny import ich nie uzupełni.

> **REWIZJA — 2026-09-30 (później): bilans budżetu z SALDA BANKU (`BalanceLedger`) — odwrócenie decyzji powyżej „bilans dalej wyliczany".**
> Na produkcji dashboard pokazywał 1031,23, a bank 2292,41 (różnica 1261,18 = różnica między bilansem początkowym 5011,70 a saldem banku
> przed pierwszą transakcją, 6272,88; żadna transakcja nie zginęła). Wzór „bilans początkowy + suma kwot" jest poprawny tylko przy pełnej
> historii i dokładnie znanym punkcie startu, więc właściciel zdecydował, że dashboard ma się zgadzać z bankiem.
> - **Reguła (`Features/Budgets/Services/BalanceLedger.cs`):** transakcja z saldem USTAWIA bilans na to saldo; transakcja bez salda (ręczna)
>   DOLICZA kwotę do bilansu z poprzedniej pozycji. Bilans początkowy budżetu jest punktem wyjścia TYLKO, gdy żadna transakcja nie ma
>   salda — wtedy wynik jest identyczny jak dawniej. Przed pierwszą transakcją z saldem bilans to jej saldo sprzed operacji.
> - ⚠️ **Kolejność w obrębie dnia** ustalana wg CIĄGŁOŚCI SAŁD (każde saldo = poprzednie + kwota), nie wg `Id`: kolejność zapisu nie zawsze
>   zgadza się z bankiem (na produkcji rozjeżdżała się w 78 miejscach, zawsze parami znoszącymi się w obrębie dnia), więc „ostatnia wg `Id`"
>   dawała saldo ze środka dnia. Start dnia wyznacza saldo zamykające poprzedni dzień; gdy łańcuch się nie składa (brak wiersza, niespójne
>   saldo), zostaje kolejność zapisu, bez wyjątku. Poprawia to też wykres bilansu w ciągu dnia.
> - Jedna księga zasila cztery miejsca (`BudgetLedgers`): dashboard, listę budżetów (Ustawienia), podsumowanie importu i konto
>   oszczędnościowe (bilans powiązanych budżetów) — ten sam budżet nie może mieć dwóch kwot na dwóch ekranach.
> - `BudgetListItemResponseDto.BalanceFromBank`: gdy bilans idzie z banku, edycja budżetu NIE ostrzega o „przeliczeniu całego budżetu"
>   i nie podgląda zmiany (bilans początkowy niczego wtedy nie zmienia); podpowiedź pod polem mówi, skąd jest bilans. Bez makiety —
>   zmieniły się tylko teksty istniejącego modalu i warunki ich pokazania.
> - Sprawdzone na realnych danych produkcyjnych (1402 transakcje): bilans końcowy 2292,41 = saldo banku, zero przerwań łańcucha po ułożeniu dni.
> - Koszt: księga wczytuje WSZYSTKIE transakcje budżetu (4 kolumny) przy każdym zapytaniu o dashboard, zamiast sumy w SQL. Dla tysięcy
>   wierszy nieistotne; jeśli urośnie, można startować od ostatniej kotwicy sprzed zakresu.

> **REWIZJA — 2026-10-03: kreator strategii, backend (etap 1a)** (issue #27 na tablicy; makiety Figma — strona „Strategia”, ramka
> `377:97` i okolice; `Features/Strategies`):
> - **Strategia to nazwany GRAF kafelków w jednym budżecie** (zdarzenia, akcje, warunki, połączenia), z którego czysta funkcja
>   `StrategySimulator` liczy gotówkę i dług miesiąc po miesiącu. Zasada budżetu jak cele i zlecenia: **reset ją zostawia, usunięcie
>   zabiera**, przywrócenie oddaje, purge kasuje (`BudgetChildren`, `BudgetPurger`). Węzły i połączenia siedzą w kolumnach `jsonb`
>   (`Nodes`, `Edges`) — wartości bez własnego cyklu życia, bez osobnych tabel.
> - ⚠️ **Dane wpisane w kafelkach, bez encji kredytu** (decyzja użytkownika): kredyt, premia i nadwyżka to parametry kafelków, a
>   aplikacja nie zna długu. Dlatego akcje „Nadpłać kredyt”, „Zwiększ nadwyżkę” i „Spłać resztę” istnieją tylko w symulacji;
>   „cel”, „rezerwacja”, „zakończ zlecenie”, „limit” są akcjami do zastosowania w budżecie (etap 3), w symulacji bez skutku.
> - **Kolejność w miesiącu ma znaczenie** (komentarz w `StrategySimulator`): start kredytu, zdarzenia i ich łańcuchy akcji na saldach
>   z końca poprzedniego miesiąca, odsetki i rata, nadwyżka, na końcu warunki i akcje, które z nich wynikają. Dzięki temu nadpłata
>   w maju liczy odsetki od niższego salda już za maj, a podwyżka ze stycznia działa od stycznia.
> - ⚠️ **Nadwyżka jest PO racie kredytu:** rata zmniejsza dług, ale nie odejmuje gotówki (rata jest już w wydatkach, z których
>   powstaje nadwyżka). Odsetki wg daty rzeczywistej (rok 365 dni). To SZACUNEK, nie porada — ekran musi to mówić.
> - **Pętla tylko przez „Czekaj”.** Węzeł wykonuje się najwyżej raz w miesiącu, „Czekaj” przenosi następniki na kolejny miesiąc;
>   cykl bez „Czekaj” jest problemem grafu i taki węzeł się nie wykonuje.
> - **Problem grafu to nie błąd zapisu.** Szkic zapisuje się zawsze; `StrategyGraphAnalyzer` zwraca problemy (brak parametru, brak
>   połączenia wchodzącego, zdarzenie bez akcji, „Czekaj” bez wyjścia, cykl, duplikat kredytu/poduszki), które klient rysuje na
>   węzłach, a symulator pomija takie węzły. Odrzucane jest tylko to, czego nie da się zapisać (`StrategyGraphValidator`: powtórzony
>   identyfikator, połączenie do nieistniejącego węzła lub węzła z samym sobą, etykieta tak/nie poza warunkiem, wartości spoza zakresu).
> - **Podgląd symulacji niezapisanego grafu to `POST /api/strategies/simulate`** — niczego nie zapisuje, przechodzi tę samą walidację
>   co zapis. Ekran liczy wynik na bieżąco przy każdej zmianie tablicy.
> - Enumy węzłów są w `jsonb` jako LICZBY (`StrategyNodeType` z grupami co 10, żeby dopisać rodzaj bez przenumerowania) — numeracja
>   jest częścią formatu danych. Szablon „kredyt i poduszka” ma liczby PRZYKŁADOWE, a jego podpisy idą przez zasoby (`Strategy_Template_*`).
> - **RLS** jak przy pozostałych encjach budżetu (`owner_isolation` + `FORCE`) — strategia niesie salda i kredyt, a `StrategiesRlsTests`
>   sprawdza izolację w bazie na prawdziwej migracji.
> - Poza tym PR-em: ekran (etap 1b, `@foblex/flow` po spike'u z PR #85), warianty (etap 2), „Zastosuj w budżecie” (etap 3),
>   „zdarzenie nastąpiło” (etap 4), changelog (etap 5).

> **REWIZJA — 2026-10-03: kreator strategii, ekran (etap 1b)** (issue #27; makiety Figma — strona „Strategia”: lista 381:453,
> tablica 377:97, ustawienia węzłów 380:415 / 385:246 / 385:532 / 385:812, błędy 386:301, menu węzła 386:575;
> `features/strategies`, `features/strategy-board`, trasy `/strategies` i `/strategies/:id`):
> - **Nowa zależność: `@foblex/flow` 19.3.0** (MIT) — wybrana po spike'u na Angularze 22.2 (PR #85, test z prawdziwymi zdarzeniami
>   wskaźnika i klawiatury). Węzły i połączenia z przeciąganiem to realny problem, którego CDK `drag-drop` nie rozwiązuje.
>   Motyw biblioteki jest w `angular.json` → `styles`, a jej kolory przejmują tokeny aplikacji (`--ff-*` ustawione na `.sb__flow`).
> - ⚠️ **Biblioteka NIE trzyma grafu.** Przesunięcie, połączenie, upuszczenie z palety i usunięcie wracają do komponentu jako
>   zdarzenia, a on aktualizuje sygnały (`nodes`, `edges`), z których szablon rysuje tablicę. Stan roboczy jest osobno od
>   zapisanego: „Odrzuć zmiany” i znacznik „niezapisane zmiany” liczą się z porównania podpisów (`JSON.stringify`) obu.
> - **Symulacja na bieżąco:** zmiana tablicy woła po 400 ms `POST /api/strategies/simulate` (nic nie zapisuje); odpowiedź spóźniona
>   nie nadpisuje nowszej, a graf, którego serwer nie przyjmie, zostawia poprzedni wynik bez komunikatu. „Zapisz” to jeden `PUT`.
> - **Identyfikatory złączy:** `<id>-in`, `<id>-out`, a warunek ma dwa wyjścia `<id>-out-yes` i `<id>-out-no` — dzięki temu etykieta
>   tak/nie wynika z miejsca, z którego poprowadzono strzałkę, a nie z zgadywania. Wyjścia mają `fConnectorMultiple` (domyślnie
>   biblioteka dopuszcza z wyjścia JEDNĄ strzałkę).
> - **Paleta:** kafelek przeciąga się na tablicę albo dodaje przyciskiem „+”, który stawia go obok zaznaczonego i łączy z nim.
>   ⚠️ Przycisk jest OBOK elementu `fExternalItem`, nie w środku — biblioteka ustawia inline `pointer-events: none` na wszystkich
>   jego dzieciach, więc „+” w środku nigdy nie dostałby kliknięcia.
> - ⚠️ **Pułapka z `ngModel` i datą:** pole miesiąca w formularzu kafelka musi dostawać TĘ SAMĄ instancję `Date` między renderami
>   (`computed`, nie metoda). Metoda zwracała nową przy każdym renderze → `ngModel` widział „zmianę”, emitował ją, tablica się
>   aktualizowała, formularz renderował od nowa — pętla, która wywracała renderer przeglądarki po zaznaczeniu kredytu. Testy
>   jednostkowe tego nie widziały (jsdom), złapał to dopiero test w prawdziwej przeglądarce; regresja ma test, który BEZ poprawki wisi.
> - **Biblioteka przestawia kolejność węzłów w DOM po zaznaczeniu** (z-order), więc testy wybierają węzły po treści, nie po indeksie.
>   `ResizeObserver` dla jsdom jest stubowany w `src/test-setup.ts`; ostrzeżenia FF1006 (geometria 0×0) w jsdom to fałszywy alarm,
>   specy je wyciszają. Geometrię i strzałki sprawdza przegląd w przeglądarce.
> - Zakres tego PR-a: lista strategii (zakładanie pustej albo z szablonu, usuwanie), tablica, paleta, formularz kafelka,
>   problemy grafu, parametry strategii, podsumowanie symulacji. **Nie ma:** „Zastosuj w budżecie” (etap 3), wariantów i wykresu
>   (etap 2), „Duplikuj” (brak operacji w API), polskich komunikatów czytnika ekranu (biblioteka mówi po angielsku; nazwy połączeń
>   niosą już tytuły kafelków), ochrony przed opuszczeniem ekranu z niezapisanymi zmianami.

---

## 6. Przepływ importu + mapowanie

**Flow:** wybierz bank → wgraj CSV → parsuj + normalizuj → dla każdej transakcji: reguła pasuje?
tak → kategoria z reguły / nie → predykcja ML → pewność ≥ 0.7 auto, inaczej „do przeglądu" → zapisz → podsumowanie.

**Mapowanie — WAŻNE rozróżnienie:**
- **W UI (stepperze) NIE MA mapowania kolumn.** Użytkownik nie wskazuje „ta kolumna to data". Parser per bank
  zna z góry układ swojego formatu (wynika z wyboru źródła w kroku 1).
- **W kodzie mapowanie JEST**, trzy warstwy: surowy CSV → `XxxRawRecord` (kształt banku, CsvHelper)
  → `ParsedRow` (wspólny znormalizowany kontrakt: DateOnly, decimal, oczyszczony opis) → `Transaction` (domena).
- Dzięki temu reszta silnika (kategoryzacja, zapis, dashboard) nie wie, z którego banku pochodzi plik.
  `ICategorizer` dostaje znormalizowany opis, nie surowy wiersz.
- Ręczny ekran mapowania kolumn pojawi się DOPIERO przy „wgraj dowolny CSV z nieznanego banku" (brak parsera).

**⚠️ Ślepa plama:** karta lunchowa (Pluxee/Edenred itp.) często nie ma wygodnego eksportu CSV, a wydatki są
zawężone do jednej kategorii (jedzenie). Realnie: kilka pozycji ręcznie albo traktowanie jako stała kwota na jedzenie.
Gotówka też ręcznie. **Do zweryfikowania**, czy karta w ogóle daje eksport.

---

## 7. Frontend

**Stack: Angular + NG-ZORRO (Ant Design).**
- PrimeNG **odrzucony**: przeszedł pod PrimeUI z modelem klucza licencyjnego (stare wersje MIT zostają darmowe,
  ale nowy nurt może być płatny).
- Blazor **odrzucony** przez usera: trzymałby jeden język (C#), ale ma mniejszy ekosystem komponentów;
  przy apce component-heavy (tabele/wykresy/formularze) to realna wada.
- NG-ZORRO: darmowy (MIT), bogaty, mocna tabela — dobry zamiennik PrimeNG. Estetyka Ant Design: gęsta,
  danocentryczna, pasuje do apki pełnej tabel.
- **AG Grid Community** (MIT) jako opcja pod JEDEN widok transakcji, jeśli tabela będzie potrzebować ciężkiej
  artylerii (wirtualizacja, grupowanie).

**Font — ROZSTRZYGNIĘTY (2026-08-31): IBM Plex Sans.** Nie jest to już rekomendacja, tylko odczyt
z design systemu w Figmie (strona `🅰 Typography` — wszystkie style tekstowe używają IBM Plex Sans).
Serwowany lokalnie z `@fontsource/ibm-plex-sans` (wagi 400 i 600), bez CDN-a. Subset `latin-ext`
jest w buildzie, więc polskie znaki diakrytyczne mają pokrycie.

Krytyczne: **cyfry tabelaryczne** — `font-variant-numeric: tabular-nums` / `font-feature-settings: "tnum"` na kolumnach
z kwotami, żeby liczby wyrównywały się w pionie. Klasa `.tnum` / `.amount` czeka w `web/src/styles.scss`.

> **REWIZJA — 2026-09-12: każde `nz-input-number` MUSI mieć `[nzParser]="parseAmount"`.**
> Domyślny parser NG-ZORRO zakłada format en-US: usuwa przecinki jako separator tysięcy
> i zostawia spacje. Na polskich kwotach daje to dwa błędy, z czego drugi jest groźniejszy:
> - `6 278,88` → `NaN`, więc wklejenie jest odrzucane i pole wraca do poprzedniej wartości
>   (na ekranie wygląda to jak wyzerowanie),
> - `278,88` → **27888**, czyli kwota stukrotnie za duża **bez żadnego objawu**. Nic nie wygląda
>   na zepsute, a do bazy idzie inna liczba niż na wyciągu.
>
> ⚠️ `nzParser` jest zwykłym inputem sygnałowym, **nie `WithConfig`**, więc nie da się tego
> ustawić globalnie przez `NZ_CONFIG` — każde pole musi dostać atrybut osobno i o tym najłatwiej
> zapomnieć przy dodawaniu nowego. Dziś wszystkie 10 pól liczbowych w aplikacji to kwoty.
>
> Jedyna niejednoznaczność (`6.278` to tysiące czy grosze?) jest rozstrzygnięta jawnie w
> `decimalSeparatorOf` na korzyść formatu polskiego — przy grupie dokładnie trzech cyfr to
> tysiące, `6.50` zostaje kwotą dziesiętną. Nie zmieniaj tego bez przeczytania tamtego doca.
>
> `parseAmount` zwraca `NaN` dla śmieci — tak NG-ZORRO rozpoznaje „nie ruszaj wartości pola".
> Zwrócenie `0` zamieniłoby literówkę w cichy zapis zera.

> **REWIZJA — 2026-09-13: budżet w widoku (`core/active-budget.ts`, issue #16).**
> Budżet między ekranami jeździ w adresie (`?budgetId`), ale NIE każde wejście go niesie: wyszukiwarka
> akcji w nagłówku, okruszki i linki wewnątrz ekranów nawigują gołą trasą, a dashboard trzymał wybór
> tylko w pamięci komponentu. Skutek: wybierasz budżet na dashboardzie, klikasz „Cele oszczędzania"
> i widzisz budżet domyślny. Przy kilku budżetach z tym samym miesiącem domyślny to ostatnio UTWORZONY,
> więc świeży, pusty budżet przejmował każdy ekran.
>
> **Reguła: adres wygrywa, gdy coś mówi; gdy milczy — obowiązuje `ActiveBudget`.** Ekran zależny od budżetu
> czyta `activeBudget.resolve(budżetyZAdresu)`, a gdy dostaje `budgetId` w adresie albo użytkownik zmienia
> wybór, publikuje go przez `activeBudget.set(...)`. Usunięcie budżetu woła `forget`.
>
> ⚠️ Celowo NIE dopisujemy `budgetId` do każdego linku. Pięć miejsc już o tym zapomniało (nagłówek,
> oszczędności → rezerwacje ×2, oszczędności → transakcje, rezerwacje → oszczędności), a szóste zapomni
> przy następnym ekranie. Fallback w miejscu ODCZYTU nie da się pominąć — ale nowy ekran MUSI go użyć.
>
> Stan żyje w pamięci karty: przeładowanie wraca do budżetu domyślnego jak dotąd. To, czy domyślny
> powinien uwzględniać pusty, świeżo utworzony budżet, jest osobną, otwartą decyzją.

> **REWIZJA — 2026-09-15: `ActiveBudget` pamięta wybór w `localStorage` (issue #16, druga wersja).**
> Powyższy stan żył tylko w pamięci karty — przeładowanie strony (i nowa sesja przeglądarki) wracały
> do budżetu domyślnego, mimo że użytkownik oglądał akurat inny. Teraz `current` startuje odczytem
> z `localStorage` i każda zmiana (`set`/`forget`) tam wraca, tym samym wzorcem co
> `dashboard/budget-range-memory.ts` (klucz `budget-tracker:active-budget`, zapis/odczyt w `try/catch`,
> uszkodzony wpis = brak zapamiętanego wyboru). Reguła „adres wygrywa, gdy coś mówi" się nie zmienia —
> to tylko podmiana źródła fallbacku z pustej listy na to, co zostało zapamiętane.

> **REWIZJA — 2026-09-15: podręcznik użytkownika (issue #19).** Nowy ekran `/handbook`
> (`features/handbook`) — lista tematów po lewej, treść po prawej, renderowana przez `ngx-markdown`
> (`<markdown [src]>`) z plików `public/handbook/<temat>.md`. Treść to zwykły tekst dla użytkownika,
> więc leży poza kodem, jak `i18n/*.json` i `SharedResource*.resx`.
> - **Wybór tematu jeździ w adresie** (`?topic=`), tym samym wzorcem co `?budgetId=` — da się zapisać
>   w zakładkach, wraca po cofnięciu. Mapowanie klucz→plik i trasa→temat siedzi w
>   `core/handbook-topics.ts`.
> - **Ikona w nagłówku jest kontekstowa**: `App.handbookTopic` liczy temat z `router.url` (mapa
>   `ROUTE_TOPIC`) przy KAŻDEJ nawigacji, więc kliknięcie na ekranie Oszczędności otwiera podręcznik
>   od razu na temacie oszczędności, a nie zawsze od pierwszego z listy.
> - ⚠️ **`ngx-markdown` ma jeden dynamiczny `import('marked-katex-extension')`** (opcjonalny plugin
>   matematyki LaTeX, którego nie używamy) oznaczony `/* @vite-ignore */`. Ten komentarz działa TYLKO
>   w Vite; esbuild (którego używa też Angularowy dev-server i `ng build`) i tak próbuje go
>   statycznie rozwiązać i wywala `ng serve` błędem `Could not resolve "marked-katex-extension"`
>   — mimo że produkcyjny `ng build` przechodzi bez zarzutu. Naprawa **bez** dokładania zależności
>   (`marked-katex-extension` + `katex` byłyby martwym kodem): `externalDependencies` w
>   `angular.json` (`projects.web.architect.build.options`), zgodnie z podpowiedzią z komunikatu
>   błędu esbuild. Gdyby kiedyś doszła obsługa LaTeX-a w podręczniku, to pierwsze miejsce do usunięcia.
> - **Wyszukiwarka nad listą tematów filtruje po tytule I po treści** wszystkich 9 plików `.md`
>   naraz (`forkJoin` przy starcie ekranu, `normalizeText` — ten sam mechanizm co wyszukiwarka
>   akcji w nagłówku). Wyświetlanie nadal ładuje tylko jeden plik przez `<markdown [src]>` —
>   ładowanie „do szukania" jest od tego niezależne.
> - **Zrzuty ekranu w treści tematów pochodzą z pliku makiet Figma** (`75y55ipSEgD2YtzJ5z0uH4`),
>   nie z uruchomionej aplikacji: `get_screenshot` na istniejącej ramce ekranu + `curl` na zwrócony
>   URL, zapisane w `public/handbook/images/*.png`. Ekrany bez gotowej makiety (dziś: Import) nie
>   mają zrzutu — dopisanie go wymaga najpierw makiety tego ekranu w Figmie, potem tego samego
>   mechanizmu. ⚠️ Kilka węzłów w pliku ma mylące nazwy (np. `Lista transakcji` żyje pod węzłem
>   nazwanym „Dashboard - ikona ustawień" — kopia z innego ekranu, nazwa nigdy nie została
>   poprawiona) — przed użyciem nowego węzła zweryfikuj treścią zrzutu, nie samą nazwą.

### Motyw NG-ZORRO ↔ design system

Źródło prawdy dla kolorów i typografii to plik Figma **Design System**
(`10vPHd0SjYP23dPMaPcYrG`), strony `🎨 Colors` i `🅰 Typography`.

- `web/src/styles/design-tokens.less` — surowe tokeny przepisane z Figmy (6 palet × 11 odcieni
  + tokeny semantyczne `Text/*`, `Input/*`, `Stroke/*`). **To jedyne miejsce z hexami.**
- `web/src/theme.less` — mapowanie tokenów na zmienne Less NG-ZORRO.

**Pułapka, o którą łatwo się rozbić:** Less ewaluuje zmienne leniwie i wygrywa *ostatnia*
deklaracja. Nadpisania muszą iść **po** `@import` ng-zorro. Odwrotna kolejność kompiluje się
bez błędu i po cichu nie robi nic — zostaje domyślny Ant `#1890FF`.

Skala typograficzna z Figmy (IBM Plex Sans): Heading 60/48/40, Subtitle 28/18, Body 18/16,
line-height 1.3, wagi 400 i 600. `@font-size-base` = **16px**, nie ant-owe 14px — to zmienia
wysokości komponentów w całej apce, więc nie „poprawiaj" tego z powrotem bez decyzji.

**Platformy:** web + mobile. Mobile służy głównie do podglądu; import to zadanie „przy biurku". Responsywny web
wystarczy na MVP (NG-ZORRO: `responsiveLayout` stack/scroll). NIE natywna apka mobilna na tym etapie.

> **REWIZJA (2026-10-04): jest aplikacja mobilna — Capacitor, Android i iOS.** Ten sam front Angulara w WebView,
> bez osobnego kodu ekranów (`web/android`, `web/ios`, `web/capacitor.config.ts`, build `production,mobile`).
> Odrzucone: PWA (nie trafia do sklepów, na iOS ograniczone), NativeScript (NG-ZORRO tam nie działa),
> Ionic (nowa biblioteka UI obok NG-ZORRO bez realnej potrzeby).
>
> Logowanie to osobny klient publiczny `budgettracker-mobile`, nie dodatkowe adresy SPA (RFC 8252):
> - strona logowania otwiera się w **systemowej przeglądarce** (Custom Tabs / SFSafariViewController), nie w WebView —
>   apka nie widzi hasła, a 2FA i ekrany Identity działają bez zmian;
> - powrót przez własny schemat `com.wydatki.app:/auth-callback`, zgoda **jawna** (schemat może przejąć inna apka);
> - **refresh token** (`offline_access`), wbrew decyzji dla SPA. Cichy iframe w apce nie zadziała: ciasteczko sesji
>   Identity żyje w przeglądarce systemowej, nie w WebView. Tokeny w localStorage WebView (sandbox apki), bo
>   sessionStorage ginie, gdy system zabije proces w tle;
> - originy WebView (`https://localhost`, `capacitor://localhost`) są w CORS API i Identity, ale NIE na liście SPA,
>   więc nie dostają `frame-ancestors` ani zgody na powrót po open redirect.
>
> Ekrany Identity otwierane z „Konto i bezpieczeństwo" (2FA, hasło, usunięcie konta) otwierają się w przeglądarce
> i po zakończeniu wracają do wersji webowej, nie do apki — do poprawy, jeśli będzie przeszkadzać.

> **REWIZJA (2026-10-04): widok mobilny poniżej 768 px** (apka i przeglądarka w telefonie; desktop bez zmian).
> Makiety: Figma, strona „Mobile (propozycja)”. Ekran wybiera szablon przez `Viewport.isMobile()`, nie samo CSS —
> tabele 1280 px nie dają się sensownie ścisnąć.
> - **Nawigacja:** dolny pasek Dashboard / Limity / Cele / Zlecenia stałe / Więcej. Lista transakcji jest w „Więcej” —
>   z telefonu ważniejsze są limity, cele i zlecenia niż ogólna lista. W nagłówku zostaje podręcznik i wyszukiwarka;
>   „Co nowego”, terminal, ustawienia i wylogowanie są w „Więcej”.
> - **Ikony:** kolorowe ikony sekcji z `public/icons`, reszta z Ant Design — te same co w aplikacji.
> - **Świadomie pominięte na telefonie:** „Ostatnie akcje” na dashboardzie, „Ostatnio przypięte transakcje”
>   w zleceniach, zaznaczanie wielu transakcji i akcje masowe. Cele dostają mały wykres słupkowy zamiast liniowego.
> - Wspólne klocki (`m-tiles`, `m-list`, `m-sheet-form`, `m-count`) są globalne w `styles.scss`: powielone w ekranach
>   przekraczały budżet rozmiaru stylu komponentu.

> **REWIZJA (2026-10-06): aplikacja na pełnym ekranie i aktualizacje z paska.**
> - Pasek statusu i systemowe przyciski nawigacji są ukryte (wracają chwilowo po przeciągnięciu od krawędzi).
>   Treść **ignoruje otwór na kamerę** — jak w React Native bez `SafeAreaView`; kamera może przykryć fragment
>   nagłówka. Odsuwanie treści od otworu było próbowane i odrzucone: nagłówek rósł o całą wysokość otworu.
> - Aktualizacje: apka na Androida porównuje swoją wersję z najnowszym wydaniem na GitHubie (najwyżej raz na
>   godzinę) i pokazuje pasek „Jest nowa wersja”. „Zaktualizuj” pobiera APK; Android pyta o zgodę — poza Google
>   Play tego kroku nie da się ominąć. Aktualizacje „na żywo” samego frontu (OTA) świadomie odłożone.
> - Ikona aplikacji i ekran startowy z logo, generowane `node scripts/app-icons.mjs` (`@capacitor/assets`).

**Stepper importu (NG-ZORRO `nz-steps`), 4 kroki:**
1. **Źródło** — wybór konta/banku (determinuje parser). Warunek: źródło wybrane.
2. **Plik** — upload CSV (`nz-upload`). Wstępny parse. Zły format → status kroku `error` z komunikatem
   (to gałąź „Format OK? → nie"). Warunek: plik + parse OK.
3. **Podgląd** — tabela wczytanych wierszy + kategorie (poniżej progu = „do przeglądu"). Kategoryzacja odpala się
   przed tym krokiem (pokaż spinner — może być wiele wierszy). Warunek: potwierdzenie „Zapisz import".
4. **Gotowe** — `nz-result`: ile zaimportowano / ile do przeglądu + przycisk „Przejdź do przeglądu" (→ kolejka korekt).
- Liniowy (bez skoków w przód), wstecz dozwolony (podmiana pliku). **Bez kroku mapowania kolumn** (patrz sekcja 6).

> **REWIZJA — 2026-09-02 (po lekturze makiet w Figmie).** Powyższy opis powstał ze specyfikacji,
> a nie z makiet, i w kilku miejscach się z nimi rozjeżdżał. Rozstrzygnięcia użytkownika:
>
> | | Ten dokument | Makieta | Zbudowano |
> |---|---|---|---|
> | Liczba kroków | 4 | ramki kroku 1 → **5** (z „Konfiguracją konwertera"), ramki 2–4 → 4 | **4** |
> | Orientacja | — | **pionowa, po lewej, z opisami** | pionowa |
> | Krok 1 | konto + bank | **bank + budżet** | bank + budżet |
> | Krok 3 | podgląd + potwierdzenie | **edytowalny**: zaznaczanie, „Usuń zaznaczone", szukajka, korekta kategorii | edytowalny |
> | Krok 4 | `nz-result` | **panel statystyk** | panel statystyk |
>
> - **Makiety są wewnętrznie niespójne**: ramki kroku 1 (`2:3`, `36:677`, `36:1034`) mają pięć
>   kroków, ramki 2–4 (`32:112`, `32:1082`, `56:8930`) już tylko cztery. Wersja 4-krokowa wygrywa,
>   bo zgadza się z §6: parser per bank zna format z góry, więc nie ma czego konfigurować.
>   Ekran mapowania kolumn wróci dopiero przy „wgraj CSV z nieznanego banku".
> - **Budżet zamiast konta** to świadoma decyzja użytkownika wbrew modelowi z §5 — tam relacji
>   Budżet→Transakcja nie ma, bo budżet był zestawem miesięcznych limitów per kategoria.
>   Relacja `Transaction.BudgetId` powstała pod tę makietę. `ImportBatch` też wskazuje budżet,
>   nie konto. Konto **nie bierze udziału w imporcie**.
> - Import jest **dwufazowy**: `POST /api/import/preview` liczy i nic nie zapisuje,
>   `POST /api/import` przyjmuje **wiersze po edycji użytkownika**, nie plik. Ponowne parsowanie
>   pliku przy zapisie wyrzuciłoby do kosza wszystko, co użytkownik poprawił w kroku 3.
> - `CommitRowRequestDto.Edited` rozstrzyga status: korekta człowieka daje `ManuallyCategorized`
>   i zeruje `Confidence` (decyzja człowieka nie jest predykcją), więc nie wraca do kolejki
>   przeglądu, którą właśnie ręcznie rozbroił.
> - **Duplikatów nie ma w makiecie**, a system je wykrywa. Pokazujemy je w tabeli jako wygaszony
>   wiersz ze znacznikiem „Duplikat" i nie wysyłamy do zapisu.

---

## 8. Materiały referencyjne z sesji

W trakcie sesji powstały diagramy (do odtworzenia/rozbudowy w razie potrzeby):
- Przepływ danych importu; pętla uczenia ML; roadmapa etapów; mapa procesów użytkownika; makieta głównego ekranu.
- Zestaw UML: use case, klasy, sekwencja (import), stany (transakcja), komponenty — zebrane w pliku
  `diagramy-uml-tracker.html`.
- 3 flowcharty MVP: import, popraw kategorię (z pętlą douczania), dodaj ręcznie.

---

## 9. Założenia do potwierdzenia z userem
- **Kryterium sukcesu:** przyjęto adopcję (faktyczne użycie co miesiąc). Potwierdzić.
- **Budżet czasu:** przyjęto „kilka tygodni po godzinach". Potwierdzić — skaluje rozmiar MVP.
- **Próg pewności 0.7** — do strojenia na realnych danych.
- **Wizja „dużo większej aplikacji"** (sekcja 1) — dopytać PRZED decyzjami, które trudno odwrócić.

---

## 10. Zasady pracy dla Claude'a w tym repo
- Trzymaj się vertical slice: nowa funkcja = nowy folder w `Features/`, logika obok endpointu.
- Nowy bank = nowy `IStatementParser` + rejestracja; nie ruszaj handlera importu.
- Nie wprowadzaj MediatR, pełnego CQRS, repository-per-entity ani Clean Architecture bez wyraźnej potrzeby
  (były świadomie odrzucone — jeśli proponujesz, uzasadnij zmianę realnym bólem).
- Kategoryzacja zawsze za `ICategorizer`; ML in-process.
- Pilnuj, by dostęp do danych szedł przez handlery (przyszły multi-user przez global query filters).
- Jeśli duplikujesz tę samą logikę w 3. slice — wyciągnij do wspólnej domeny (to sygnał, nie zapasowa abstrakcja).

> **ZASADA — 2026-09-11: szczegół z czyjejś historii nie trafia do repozytorium.**
> Wzorzec reguły, fikstura testowa, komentarz albo przykład, który istnieje tylko dlatego, że to
> *czyjś* wyciąg — konkretna przychodnia, catering, lokalna stacja paliw, miasto, kwota z realnej
> transakcji — jest daną osobową. Do kodu trafiają wyłącznie wzorce, które pomogą **dowolnemu**
> polskiemu użytkownikowi. Resztę dodaje się przez `POST /api/categorization/rules` albo do
> `data/category-rules.json`, który leży poza repozytorium (issue #13).
>
> ⚠️ **Dotyczy to także wyjaśniania, dlaczego coś usunięto.** Komentarz, test, commit czy opis PR,
> który „dla kontekstu" wymienia usunięte nazwy, wnosi je z powrotem — i to z etykietą, że dotyczą
> autora, czyli gorzej niż przed usunięciem. Przy #13 zrobiłem to dwa razy: strażnik w teście
> trzymał listę prywatnych wzorców jako literały, a doc handlera podawał je jako przykłady.
> Obie wpadki złapał dopiero grep przed commitem, więc **grep po znanych prywatnych nazwach
> jest obowiązkowym krokiem przed każdym commitem, który dotyka reguł, seedów albo fikstur.**
> Strażnik, który potrzebuje takiej listy, czyta ją z pliku poza repo (patrz `BaselineSeedTests`).

> **ROZSTRZYGNIĘCIE — 2026-09-07: makieta jest źródłem prawdy.**
> Gdy makieta w Figmie i plan/issue mówią co innego, **wygrywa makieta** — plany powstają
> zwykle PRZED nią i to ona jest ostatnią wypowiedzianą decyzją. Nie znaczy to, że planu się
> nie czyta: plan niesie *uzasadnienia*, których w makiecie nie widać, więc rozjazd trzeba
> **opisać** (tak jak §7 przy stepperze importu i rewizja w `plans/savings-potential.md`),
> a nie po cichu wybrać jedną wersję.
>
> ⚠️ **Rozjazd to nie to samo co milczenie.** Makieta, która czegoś NIE pokazuje, bo powstała
> przed tą funkcją, niczego nie rozstrzyga — wtedy pytaj, zamiast traktować brak jako decyzję.
> Ale pytaj też, zanim uznasz coś za lukę: przy „Celach oszczędzania" wziąłem brak kafla na
> makiecie dashboardu za przeoczenie, bo breadcrumb mówi „Dashboard / …". Wniosek był błędny —
> patrz zasada o breadcrumbach niżej.

> **ZASADA — 2026-09-08: makietę trzeba ZOBACZYĆ, nie tylko odczytać jej węzły.**
> Zrzut drzewa z Figma MCP oddaje teksty, a grafikę zwraca jako puste ramki i grupy
> (`Group 7`, `Frame 2`). Kafel rezerwacji (`147:96`) zbudowałem z samych węzłów tekstowych
> i wyszedł rząd osobnych kółek postępu zamiast **jednego wykresu o pierścieniach
> współśrodkowych** — a to nie była różnica kosmetyczna: pierścienie współśrodkowe pokazują
> podział JEDNEJ puli, osobne kółka mówią „niepowiązane paski".
>
> Przy każdym kaflu, wykresie lub czymkolwiek z grafiką: **`get_screenshot` na ramce**, zanim
> zaczniesz pisać szablon. Sam `get_figma_data` wystarcza tylko dla formularzy i tabel.

> **ROZSTRZYGNIĘCIE — 2026-09-07: czym są breadcrumby.**
> Breadcrumb to **szybki powrót do poprzedniego ekranu**, a `Dashboard` jest **ekranem matką** —
> korzeniem, pod którym wisi wszystko inne.
>
> ⚠️ Breadcrumb **nie jest mapą nawigacji** i nie obiecuje, że na ekranie nadrzędnym istnieje
> odnośnik w dół. „Dashboard / Cele oszczędzania" znaczy „stąd wrócisz na dashboard", a nie
> „na dashboardzie jest kafel oszczędności". Wejście w ekran może iść zupełnie inną drogą —
> np. przez wyszukiwarkę akcji w nagłówku, która jest na każdym ekranie.
>
> Stąd ścieżka bywa ZALEŻNA OD POCHODZENIA: lista transakcji pokazuje „Ustawienia / Dane
> treningowe / Lista transakcji", gdy przyszło się z zakładki treningowej (`?origin=training`),
> bo powrót ma prowadzić tam, skąd użytkownik przyszedł — a nie do korzenia.

---

## 11. Wydatki CLI (issue #25)

Issue: *„Wszystkie operacje powinny być wykonywalne z poziomu CLI. W aplikacji powinna być ikona
terminala w którym można by się do niego podłączyć, ale chciałbym żeby jakiś AI mógł korzystać
z tej aplikacji bez potrzeby wchodzenia na nią, tylko bezpośrednio z wbudowanego terminala."*

**Architektura: cienka warstwa NAD istniejącymi handlerami, zero duplikacji logiki.** Jeden nowy
endpoint, `POST /api/cli/execute`, przyjmuje całą linię komendy (`{"line": "budget list"}`) i woła
DOKŁADNIE te same handlery co odpowiedni endpoint REST — ta sama walidacja, te same DTO, ten sam
`DomainExceptionHandler`. `Features/Cli/Services/CliCommandRegistry` trzyma rejestr `rzeczownik
czasownik → delegat`, budowany raz w `Program.cs` przez `Map<Feature>Cli()` w każdym istniejącym
`<Feature>Module.cs` (dokładnie ten sam wzorzec co lista `app.Map<Feature>()` dla REST) — zero
nowych plików na komendę, moduł nadal zna tylko swój feature.

- **Składnia: `rzeczownik czasownik --flagi`**, jak `gh`/`kubectl` — decyzja użytkownika, nie
  domysł. Nazwy flag = nazwy pól istniejącego Request DTO, żeby nie utrzymywać drugiego słownika.
- **Wyjątek domenowy z handlera NIE jest łapany w dispatcherze.** Leci dalej przez pipeline ASP.NET
  do TEGO SAMEGO `DomainExceptionHandler`, który już mapuje wyjątki na 400/404/409 dla REST —
  zero nowego mapowania błędów do napisania i utrzymania. Dispatcher łapie WYŁĄCZNIE
  `CliArgumentException` (brakująca/zła flaga) — to błąd składni CLI, nie reguły biznesowej.
- **Pola złożone (jsonb: reguły zleceń stałych, reguły transferu) idą jako `--pole-json '<JSON>'`**
  zamiast wymyślonego mini-języka do zagnieżdżonych flag — AI generujące komendy pisze JSON bez
  wysiłku, człowiek kopiuje z przykładu w `help`.
- **Import (jedyny endpoint z uploadem pliku): `--content <base64>` zamiast strumienia.** Świadomie
  BEZ nowej ścieżki czytania z dysku serwera — CLI nie ma być furtką do systemu plików hosta.
- **`help` i `<rzeczownik> help`** zwracają pełną listę komend z opisem, przykładem użycia i listą
  flag — kluczowe, żeby AI (albo user) mogło poznać składnię BEZ dokumentacji poza samym API.

> **⚠️ GOTCHA — tokenizacja i podwójny cudzysłów w JSON-ie.** Pierwsza wersja tokenizera rozumiała
> tylko `"…"` jako cudzysłów. Wartość flagi z surowym JSON-em (`--rules-json "[{\"a\":1}]"`) ma
> WŁASNE podwójne cudzysłowy w środku — naiwne parowanie `"`...`"` ucinało token na PIERWSZYM z nich,
> rozbijając JSON na kawałki bez żadnego czytelnego błędu (po prostu zła wartość flagi). Złapał to
> test integracyjny `standing-order create` z regułami, nie przegląd kodu. Naprawa: tokenizer
> rozumie TAKŻE `'…'` (pojedynczy cudzysłów), który nie koliduje ze składnią JSON — konwencja: JSON
> zawsze w pojedynczym cudzysłowie, zwykły tekst ze spacją w podwójnym. Patrz `CliCommandDispatcher.Tokenize`.

**Zakres: wszystkie 12 rzeczowników = wszystkie dzisiejsze endpointy** (`budget`, `transaction`,
`category`, `dashboard`, `import`, `limit`, `standing-order`, `episodic-order`, `savings`,
`reservation`, `model`, `rule`) — decyzja usera, nie faza „na start". `model train/recategorize/
activate` w CLI są cienkim wrapperem jak reszta; ich WŁASNĄ logikę (pliki modelu ML.NET) sprawdzają
już `CategoryModelTrainingTests`/`ModelStoreTests` — CLI niczego tam nie duplikuje.

**Frontend: panel terminala jako `nz-drawer`, nie osobna trasa.** Otwierany z nowej ikony w nagłówku
(obok zębatki), NIE zmienia adresu — to nakładka nad bieżącym ekranem, nie ekran sam w sobie.
Ciemne tło (jedyne miejsce w aplikacji, które ma wyglądać jak prawdziwy terminal, nie jak reszta
UI) i monospace systemowy zamiast doładowanej czcionki. Historia komend (strzałki góra/dół) w
`sessionStorage` — pamięć TEJ karty na czas wizyty, jak `budget-range-memory.ts`, nie coś, co ma
przetrwać zamknięcie przeglądarki.

> **⚠️ GOTCHA — `*nzDrawerContent` renderuje przez CDK Portal, poza drzewem komponentu.**
> `fixture.detectChanges()` w teście nie zawsze dociera do treści portalowanej przez `nz-drawer` —
> ten sam rodzaj niedopasowania cyklu change detection co przy `router.navigate` (`web/CLAUDE.md`).
> Test na historię komend (strzałka góra) failował mimo poprawnej logiki komponentu (sygnał `input`
> miał już właściwą wartość), bo DOM input-a jej nie odzwierciedlał — naprawa: `await
> fixture.whenStable()` po mutacji, zanim odczytasz `input.value` z portalowanej treści.

**Kliencki CLI poza przeglądarką: instalowalny moduł PowerShell (`tools/bt-cli/`), nie tylko `curl`.**
Panel w nagłówku i sam endpoint spełniały literę issue #25, ale „AI ma korzystać bezpośrednio
z wbudowanego terminala" w praktyce oznacza prawdziwą komendę w POWŁOCE, nie kopiowanie `curl`-a za
każdym razem. `tools/bt-cli/install.ps1` kopiuje moduł `Bt` do katalogu modułów bieżącego
użytkownika (`$env:PSModulePath`, ten pod `$HOME`) i trwale ustawia `BT_API_URL`
(`[Environment]::SetEnvironmentVariable(..., 'User')`) — PowerShell sam doładowuje moduły z
`PSModulePath` przy pierwszym użyciu nierozpoznanej komendy, więc po jednorazowej instalacji `bt
budget list` działa w KAŻDYM nowym oknie, bez importu i bez wpisu w `$PROFILE` (doświadczenie jak
instalator `az`/`gh`, nie skrypt do dot-source'owania). Żadnego twardego domyślnego adresu API —
świadomie, bo `bt` ma trafiać czasem w lokalne dev API (5031), czasem w środowisko demo (5099);
zgadnięty domyślny adres byłby cichą pułapką (komenda z pozoru działa, ale na złej bazie).

> **⚠️ GOTCHA — `Invoke-RestMethod` w Windows PowerShell 5.1 NIE wypełnia `$_.ErrorDetails.Message`
> tak jak w PowerShell 7.** W 5.1 błąd 4xx/5xx rzuca zwykły `System.Net.WebException` i
> `ErrorDetails.Message` zostaje pusty — komunikat z API (np. „«not-a-guid» to nie jest poprawny
> identyfikator") ginie za gołosłownym „The remote server returned an error: (400) Bad Request.",
> chyba że ręcznie czyta się ciało z `$_.Exception.Response.GetResponseStream()`. Złapane przy
> ręcznym teście `bt budget disable <zły-guid>` na żywym API, nie przez czytanie dokumentacji —
> `Bt.psm1` sprawdza najpierw `ErrorDetails.Message` (ścieżka PS7), a dopiero potem strumień
> odpowiedzi (ścieżka PS 5.1), żeby moduł działał tak samo na obu.

## 12. Logowanie (BudgetTracker.Identity): tokeny, HTTPS, klucze

**Kształt.** Osobny serwer tożsamości (ASP.NET Identity + OpenIddict) trzyma konta i wystawia tokeny; front nie ma własnych
ekranów logowania (kod + PKCE), API tylko waliduje podpis JWT przez JWKS i czyta `sub`. SPA odnawia sesję ukrytym iframe'em
(silent renew) na ciasteczku Identity — **bez refresh tokena** na froncie.

**Czasy życia tokenów** (sekcja `Tokens` w konfiguracji): access i id token 15 min, refresh token 14 dni i to wyłącznie dla
`bt-cli` (SPA go nie używa). API sprawdza tylko podpis i nie pyta Identity o unieważnienie, więc **skradziony access token działa do `exp`**,
nawet po zmianie hasła — dlatego jest krótki. Świadomie nie robimy introspekcji na każde żądanie (koszt i zależność API od dostępności Identity).

**Gdzie leży token na froncie.** `angular-auth-oidc-client` domyślnie trzyma tokeny w `sessionStorage`, więc XSS ma do nich dostęp.
Ograniczamy skutki, nie usuwamy przyczyny: krótki czas życia, brak refresh tokena i CSP (niżej). Zmiana na tokeny w pamięci
albo wzorzec BFF byłaby osobną, większą decyzją.

**HTTPS wszędzie, także lokalnie.** Identity `https://localhost:7226`, API `https://localhost:7133` (demo `:5099`), front `:4200`/`:4310`,
jeden certyfikat deweloperski ASP.NET (CN=localhost). `launchSettings.json` ma tylko profile https, ciasteczka (logowania i antiforgery) mają
`Secure` zawsze, a OpenIddict ma włączony wymóg transportu bez wyjątku dla Development. `ng serve` bierze certyfikat z `web/.certs`
(poza gitem, eksport: `tools/dev-certs.ps1`). Klient SPA w OpenIddict jest uzgadniany z konfiguracją przy KAŻDYM starcie
(`OpenIddictSeeder`), inaczej zmiana adresów nie dotarłaby do klienta zapisanego już w bazie.

**Klucze produkcyjne (poza repo, fail-fast).** Poza Development serwer nie wstanie bez: certyfikatu podpisującego i szyfrującego
(`Identity:Certificates:Signing|Encryption:Path` + `Password`) oraz katalogu kluczy Data Protection (`DataProtection:KeysPath`).
Ścieżki i hasła z sekretów/zmiennych środowiskowych, nigdy z pliku w repo. Certyfikat podpisujący pozwala wystawić token dla dowolnego
użytkownika, klucze Data Protection pozwalają podrobić ciasteczko logowania. Przykład wygenerowania pary (nie sprawdzany w tym repo):
`New-SelfSignedCertificate -Subject "CN=BudgetTracker Identity Signing" -KeyUsage DigitalSignature -KeyAlgorithm RSA -KeyLength 2048`
i `Export-PfxCertificate`; certyfikat szyfrujący analogicznie z `-KeyUsage KeyEncipherment`.

**CSP.** Identity: middleware `SecurityHeadersMiddleware` (`script-src 'self'`, bez `unsafe-inline`, `frame-ancestors 'none'`,
`form-action` z originami SPA — Chrome egzekwuje je także po przekierowaniu z formularza). Widoki nie mają `style=`, `<script>` bez `src`
ani `onXxx=` — pilnuje tego test. Front: `security.autoCsp` w buildzie produkcyjnym (strict CSP na hashach, `<meta>` w `index.html`)
plus `referrer` w `index.html`. ⚠️ `public/silent-renew.html` ładuje się w UKRYTEJ RAMCE, więc musi dać się osadzić: patrz REWIZJA 2026-10-12 niżej.

**bt-cli.** Token (w tym refresh) leży w `%LOCALAPPDATA%\bt-cli\token.json` zaszyfrowany DPAPI — odczyta go tylko to samo konto Windows na tym
komputerze. Starszy plik z jawnym JSON-em jest przy pierwszym odczycie migrowany.

**Maile i teksty.** Maile to szablony HTML z CSS (`BudgetTracker.Identity/Emails`, makiety w Figmie, strona „Logowanie (Identity)"), wszystkie
teksty Identity w `Resources/SharedResource*.resx` (en + pl; test pilnuje kompletu kluczy). Wysyłka: MailKit, MailHog lokalnie, SMTP z Azure na środowiskach
(poświadczenia tylko z sekretów).

**Czego to nie zamyka.** Brak testów end-to-end logowania w CI (sprawdzane ręcznie w przeglądarce), brak plain-text alternatywy w mailach,
brak rotacji kluczy podpisujących i brak listy unieważnionych tokenów.

### 12a. Zarządzanie użytkownikami i usuwanie danych kont

**Gdzie żyje.** Ekrany administratora i „Usuń moje konto" są w Identity (Razor), nie w Angularze: konta to domena serwera
tożsamości, dostęp chroni ciasteczko z rolą, więc nie ma nowego REST-a dla przeglądarki (ani CORS). Angular tylko linkuje
(zakładka „Konto i bezpieczeństwo": sekcja „Administracja" widoczna po roli `admin` z id_tokenu oraz „Usuń konto").
Makiety: Figma, strona „Logowanie (Identity)", ramki „Admin — …" i „Usuń moje konto".

**Rola admin.** Rola `admin` (ASP.NET Identity) jest nadawana adresom z konfiguracji `Admin:Emails` (user-secrets / zmienne
środowiskowe, nie repo) przy starcie serwera i po potwierdzeniu adresu e-mail. ⚠️ Tylko kontom z POTWIERDZONYM adresem, inaczej
ktoś mógłby zarejestrować cudzy adres z listy. Nie da się jej nadać przez rejestrację ani ekran w aplikacji.

**Dwie bazy, jedna kolejność.** Konta leżą w bazie Identity, dane w bazie API, więc usunięcie nie jest jedną transakcją i
kolejność kroków decyduje, co zostaje po awarii (`UserDeletionService`, testowane bez bazy):
- **admin usuwa cudze konto:** blokada konta → dane w API → sesje (tokeny i autoryzacje OpenIddict) → konto. Blokada pierwsza, bo
  użytkownik mógłby w trakcie dokładać dane. Awaria API zostawia konto ZABLOKOWANE i nietknięte; ponowienie jest bezpieczne;
- **użytkownik usuwa własne konto:** dane w API → blokada → sesje → konto. Dane PRZED blokadą, żeby awaria API nie zamknęła
  użytkownikowi drogi do ponowienia;
- ⚠️ nigdy konto przed danymi: dane bez konta trafiają do zakładki „Dane bez właściciela".
Zabezpieczenia: admin nie usuwa siebie z ekranu admina, nikt nie usuwa ostatniego admina, potwierdzenie przez wpisanie adresu
e-mail (admin) albo hasła i kodu 2FA (właściciel). ⚠️ Blokada na stałe z usuwania NIE jest zdejmowana przez reset hasła
(`LockoutEnd = MaxValue`), w odróżnieniu od blokady anty-bruteforce.

**Identity → API: token serwisowy.** Serwer tożsamości woła `/api/admin` API budżetu tokenem client credentials klienta
`budgettracker-admin` (zakres `budgettracker_admin`), który pobiera od WŁASNEGO `/connect/token`. Zakres ma tylko ten klient
(SPA i `bt-cli` dostają `invalid_scope`), a API wymaga go osobną polityką: rola `admin` użytkownika NIE otwiera surowego API danych.
Endpointy działają w jednej transakcji na roli `budget_jobs` (omija RLS, jak `BudgetPurger`), kasują też wiersze skasowane
logicznie i są idempotentne. Zakładka „Dane bez właściciela" pozwala PRZEPISAĆ dane na konto (nic nie kasuje) albo skasować.

**Czyszczenie tokenów.** `OpenIddictPruningService` co 6 h usuwa tokeny i autoryzacje starsze niż 14 dni od wygaśnięcia
(sekcja `Tokens`: `PruneAfter`, `PruneInterval`). Bez niego tabela rosła przy każdym odnowieniu sesji.

**Konfiguracja, której trzeba lokalnie (Identity nie wstanie bez pierwszej):**
- `Clients:Admin:Secret`: `dotnet user-secrets set "Clients:Admin:Secret" "<losowy>"` w `BudgetTracker.Identity` (wymagany w każdym
  środowisku; przy każdym starcie uzgadniany z klientem w bazie);
- `Admin:Emails:0` (user-secrets / zmienna `Admin__Emails__0`): adres administratora;
- `Api:BaseUrl`: dev ma `https://localhost:7133` w `appsettings.Development.json`, inne środowiska muszą podać własny (tylko https).

**Dziennik audytu.** Tabela `AdminAuditLog` w bazie Identity (`IAdminAuditLog`), tylko do dopisywania: kto (`ActorId`), co
(`Action`: usunięcie konta przez admina, usunięcie własnego konta, przepisanie albo usunięcie danych bez właściciela), z jakim
skutkiem (`Outcome`: udane, brak konta, odmowa „to ty” / „ostatni admin”, serwis danych niedostępny), kogo dotyczy
(`SubjectId`), ile wierszy danych zniknęło (`Rows`) i kiedy. Zapisuje się KAŻDA próba, także odmowy i awarie, bo pytanie „kto próbował”
jest równie ważne jak „kto usunął”. Wykonawca trafia też do logu serwera.
- ⚠️ **Adresu e-mail nie ma w tabeli**, tylko jego skrót SHA-256 (małe litery, bez spacji): audyt ma przeżyć konto, a adres to dana
  osobowa, którą po usunięciu konta usuwamy, nie zachowujemy. To pseudonimizacja, nie anonimizacja: skrót zgadnie się słownikiem
  adresów, więc służy do sprawdzenia „czy to konto tu było” (`AuditEmailHash.Compute`), nie do odczytu adresu. Przy własnej
  polityce retencji tabelę można okrajać po `OccurredAt`.
- **Zapis jest „fail-open”**: dziennik jest zapisywany PO operacji, której nie da się cofnąć, więc awaria zapisu (log błędu z całym
  wpisem) nie zamienia udanego usunięcia w błąd 500. Cena: przy awarii bazy Identity wpis może zginąć, zostaje w logu serwera.
- Nie są audytowane: próba usunięcia konta, którego już nie ma w chwili otwarcia ekranu (kontroler odpowiada sam, nic się nie
  zmienia), oraz odczyt listy użytkowników. Wyścig „konto zniknęło między sprawdzeniem a usunięciem” jest audytowany jako `NotFound`.
- To jest dziennik operacji administracyjnych, nie historia przebiegów zadań (Hangfire, §4), i nie zastępuje logów serwera.
- **Zakładka „Historia”** (trzecia obok „Użytkownicy” i „Dane bez właściciela”; makieta: Figma, ramka „Admin — historia operacji”):
  tylko do odczytu, od najnowszego, 50 wpisów na stronę, godziny w UTC (serwer nie zna strefy przeglądarki). Ponieważ adresu
  nie ma w dzienniku, konto pokazujemy jako początek identyfikatora (pełny w podpowiedzi) i początek skrótu adresu; wykonawcę
  z adresem, dopóki jego konto istnieje. ⚠️ Ekran świadomie NIE woła API budżetu (to tam zagląda się, gdy coś poszło nie tak, także
  z API), więc zakładka „Dane bez właściciela” jest na nim bez liczby. Każda wartość enuma akcji/wyniku musi mieć tekst
  `Admin_History_Action_*` / `Admin_History_Outcome_*` w obu `.resx` (pilnuje tego `ResourceKeysTests`).

**Czego to nie zamyka.** Brak cofania usunięcia, brak filtrów i wyszukiwania w historii (tylko stronicowanie), liczba danych
w tabeli używa formy bez odmiany („Budżety: 3"), bo polska odmiana liczebników nie ma tu prostej reguły w zasobach.

### 12b. Zamknięta beta: kto może założyć konto

**Problem.** Rejestracja była otwarta dla każdego, kto zna adres serwera. Przy wdrożeniu poza `localhost` (Azure, §13)
to znaczy: dowolna osoba z internetu zakłada konto w bazie właściciela. Beta ma być zamknięta — konto zakłada tylko
ten, kogo zaproszono.

**Gdzie żyje lista.** W BAZIE Identity (tabela `BetaInvites`, encja `BetaInvite`), a nie w konfiguracji jak
`Admin:Emails`. Powód jest praktyczny: zaprasza się w trakcie działania serwera, więc dopisanie adresu nie może
wymagać restartu ani dostępu do sekretów hostingu. Adres leży tam **jawnie** (inaczej niż w dzienniku audytu, gdzie
jest sam skrót) — ekran ma pokazać, kogo zaproszono, a skrótu nie da się odczytać. ⚠️ To zbiór adresów e-mail osób
bez konta, czyli dane osobowe: po becie tabela ma zostać skasowana, nie „zostawiona na wszelki wypadek”.

**Przełącznik jest w konfiguracji, nie w panelu.** `Registration:ClosedBeta`, **domyślnie `true`**. Dwie decyzje:
- domyślne „zamknięte”, bo pominięcie sekcji w konfiguracji wdrożenia ma najwyżej zablokować zapisy (widać od razu),
  a nie po cichu wpuścić każdego. Zła strona pomyłki ma być bezpieczniejsza — pilnuje tego test;
- **nie w panelu administratora**, bo otwarcie rejestracji dla całego internetu to decyzja o wdrożeniu, a nie operacja
  na koncie: ma wymagać dostępu do konfiguracji serwera, nie samego ciasteczka z rolą. Panel pokazuje za to stan
  przełącznika — lista, która niczego nie ogranicza, wygląda tak samo jak lista, która ogranicza.

**Adresy z `Admin:Emails` przechodzą zawsze**, także przy pustej liście. Bez tego świeża instalacja z domyślnie włączoną
betą jest zamknięta również dla osoby, która ma ją skonfigurować: zaproszenia dopisuje się z panelu, do którego trzeba
wejść kontem, którego nie dałoby się założyć. To nie jest furtka — adres i tak musi stać w konfiguracji serwera, a rolę
`admin` konto dostaje dopiero po potwierdzeniu adresu (§12a).

**Sprawdzenie idzie PRZED `CreateAsync`**, żeby konto niezaproszonego nie powstało nawet na chwilę. Odmowa mówi wprost,
że adresu nie ma na liście. ⚠️ To ujawnia, KOGO zaproszono, ale nie ujawnia, kto ma konto — tej granicy pilnują jak
dotąd `ForgotPassword` i `ResendEmailConfirmation`, które odpowiadają zawsze tak samo. Świadomy wybór: bez tej
informacji zaproszony z literówką w adresie i osoba niezaproszona widzą dokładnie ten sam komunikat, czyli zamknięta
beta jest nie do odróżnienia od zepsutego formularza. Ekran rejestracji mówi o becie od razu, nad formularzem, żeby
nie kazać nikomu wypełniać hasła i regulaminu po to, by usłyszeć „nie ma cię na liście”.

**Normalizacja i unikalność.** Adres trafia do bazy przycięty i małymi literami (`BetaInvite.Normalize`), a unikalny
indeks jest częścią reguły, nie optymalizacją: dwa równoległe dopisania tego samego adresu przeszłyby oba przez
sprawdzenie w serwisie, a duplikat robi wpis, który trzeba usunąć dwa razy, żeby naprawdę przestał wpuszczać.

**Zakładka „Zaproszenia”** (druga, obok „Użytkownicy”): lista od najnowszych po 20, formularz dopisania jednego adresu,
usunięcie wpisu. Wiersz pokazuje, czy zaproszony zdążył się zarejestrować — bo ⚠️ **usunięcie zaproszenia NIE kasuje
konta**, które na nim powstało, i ekran nie może sugerować inaczej. Dopisanie i usunięcie idą do dziennika audytu
(`BetaInviteAdded`, `BetaInviteRemoved`; podmiotem jest identyfikator wpisu, adres jako skrót), razem z wyścigiem
„wpisu już nie ma” jako `NotFound`.

**Czego to nie zamyka.** Zaproszenie nie wysyła maila (dostajesz adres kanałem, którym i tak się umawiasz), nie ma
wygasania ani limitu użyć, nie ma importu listy hurtem, a rejestracja nie jest ograniczona co do liczby kont na adres IP.

> **REWIZJA — 2026-09-30: 401 z API odnawia sesję albo odsyła na logowanie (`unauthorizedInterceptor`).** Po długiej przerwie
> (uśpiony komputer, karta odtworzona z poprzedniej sesji) storage trzymał wygasły token, a odnowienie w tle (cichy iframe) nie miało
> czym się udać, gdy sesja na Identity też wygasła. Biblioteka OIDC nie dawała wtedy sygnału aplikacji: każdy ekran kończył się
> 401 (`token was expired` / `missing_token` w logach API) zamiast odświeżeniem albo wylogowaniem.
> - Interceptor na `/api/`: 401 → `forceRefreshSession()` → ponowienie żądania RAZ; nieudane odświeżenie albo drugi 401 → `logoffLocal()` +
>   `authorize()` (przekierowanie na logowanie). Stan (trwające odświeżenie, przekierowanie) w `SessionRecovery` — równoległe 401 dzielą
>   jedno odświeżenie i jedno przekierowanie.
> - ⚠️ Stoi PRZED `authInterceptor()`, żeby ponowione żądanie dostało świeży token. Nie zmieniamy `useRefreshToken: false` (patrz
>   komentarz w `app.config.ts`).
> - Ograniczenie: po ponownym zalogowaniu aplikacja ląduje na `/`, nie na ekranie, na którym była (zapamiętywanie trasy robi tylko
>   guard biblioteki).

> **REWIZJA — 2026-09-30: `bt-cli` to klient PUBLICZNY z kodem + PKCE na loopbacku; sekret i grant hasła znikają.** CLI ma być dla
> WSZYSTKICH użytkowników, a poprzedni projekt (klient poufny z sekretem + grant hasła, „jedyny użytkownik jest też jedynym deweloperem")
> tego nie znosił: sekret rozdany każdemu nie jest sekretem, a na produkcji nikt go nie znał (losował go Terraform, `random_password.cli_client`),
> więc `bt login` do produkcji w ogóle nie działał (`client credentials are invalid`).
> - `bt login` otwiera przeglądarkę na zwykłej stronie logowania Identity i odbiera kod na `http://127.0.0.1:<port>/callback` (RFC 8252).
>   Hasło nie przechodzi przez CLI, więc działa też 2FA (grant hasła odrzucał konta z 2FA). Grant hasła (`AllowPasswordFlow`) usunięty z serwera.
> - Porty loopback: stała lista (`OAuthDefaults.CliLoopbackPorts`, 53682–53686), bo `redirect_uri` jest porównywany DOSŁOWNIE, z portem.
>   Ta sama lista jest w module (`$script:BtLoopbackPorts`); test w `Identity.Tests` pilnuje zgodności. CLI bierze pierwszy wolny port.
> - Zgoda JAWNA (jak SPA), nie domyślna: klient publiczny na loopbacku może się podszyć pod `bt-cli` dowolna lokalna aplikacja, a ekran zgody
>   to jedyny moment, w którym użytkownik widzi, komu daje dostęp. Zapisuje się trwale, więc pytanie pada raz.
> - ⚠️ Loopback trafia do `form-action` w CSP (Chrome sprawdza je także dla przekierowań po formularzu), ale NIE do `SpaOrigins` — ta lista
>   służy też do CORS, open-redirectów i `frame-ancestors`.
> - `OpenIddictSeeder` uzgadnia klienta przy KAŻDYM starcie (jak SPA), więc istniejący klient z sekretem zostaje przy wdrożeniu przekształcony
>   w publiczny (sprawdzone na bazie z „starym" klientem). Stare wersje modułu `bt` przestają działać — trzeba zaktualizować moduł.
>   Znika `Clients:Cli:Secret` (konfiguracja, Terraform, `BT_CLI_CLIENT_SECRET`).
> - Odświeżanie tokenu jak wcześniej (`offline_access`, refresh token 14 dni), tylko bez sekretu; token dalej zaszyfrowany DPAPI.
> - Sprawdzone ręcznie na lokalnym Identity: rejestracja, zgoda, przekierowanie na loopback, wymiana kodu z PKCE, odświeżenie. Port spoza listy
>   i brak PKCE → 400.

## 13. Wdrożenie na Azure (Terraform)

Kod infrastruktury: `infra/`. Instrukcja uruchomienia i kroki ręczne: `infra/README.md`. Tu są same decyzje.

**App Service F1 na obie aplikacje .NET, jeden plan.** Limit to 10 aplikacji na plan, więc API i serwer
tożsamości mieszczą się bez sztuczek. Dzielą za to 60 minut CPU na dobę (⚠️ liczone **per region per
subskrypcja**, nie per aplikacja — po przekroczeniu App Service odpowiada 403 do końca doby), 1 GB pamięci
na cały plan i 165 MB transferu dziennie. Dla zamkniętej bety na kilka osób to wystarcza; dla pokazu na
żywo przed publicznością nie.

⚠️ **W F1 nie ma Always On, więc Hangfire faktycznie nie działa.** Proces jest usypiany po ok. 20 minutach
bez ruchu, a zakolejkowane zadanie nie ruszy, dopóki ktoś nie obudzi aplikacji żądaniem. Dotyczy to treningu
modelu i `BudgetPurger`. To jest znany koszt wybranego planu, nie usterka do naprawienia w kodzie — jeśli
zadania w tle mają działać naprawdę, trzeba B1 (ok. 13 USD/mies.) albo przeniesienie ich poza App Service.

**Front i landing na dwóch osobnych Static Web Apps.** Dwa osobne buildy w jednym workspace i dwaj różni
adresaci. Plan Free: 100 GB transferu miesięcznie, 500 MB na aplikację, własne domeny z certyfikatem w cenie.
⚠️ Static Web Apps istnieje tylko w pięciu regionach (`westeurope`, `eastus2`, `centralus`, `westus2`,
`eastasia`), dlatego region SWA jest w Terraformie **osobną zmienną** niż region App Service — wpisanie tam
`polandcentral` kończy się błędem przy `apply`, nie ostrzeżeniem.

⚠️ **Plan Free Static Web Apps nie ma „linked backend"**, więc odwrotne proxy do App Service nie wchodzi w grę:
front woła API między originami, czyli przez CORS. **REWIZJA (2026-09-25):** `app.UseCors` w API stało dotąd
wyłącznie w gałęzi `IsDevelopment()`. Było to poprawne, dopóki front i API chodziły na jednym localhoście —
na Azure oznaczałoby, że aplikacja nie może wykonać ani jednego żądania, mimo poprawnego tokenu. Polityka
obowiązuje teraz w każdym środowisku, a lista originów dalej pochodzi wyłącznie z konfiguracji (pusta lista
nie otwiera niczego, bo `WithOrigins()` bez wartości nie dopasuje żadnego żądania).

**Baza poza Terraformem, na Neonie.** Azure nie ma darmowego Postgresa na stałe (Flexible Server B1ms jest
darmowy 12 miesięcy na nowej subskrypcji, potem płatny). Terraform przyjmuje gotowe connection stringi
i tylko je wstrzykuje. ⚠️ Connection string API musi używać roli `budget_app`, **nie właściciela bazy**:
RLS nie dotyczy właściciela tabel, więc połączenie właścicielem po cichu wyłącza izolację danych.

**Neon unosi wymagany schemat ról — sprawdzone 2026-09-25.** Wątpliwość była realna: schemat wymaga roli
`budget_jobs` z atrybutem `BYPASSRLS`, a ten atrybut może nadać wyłącznie rola, która sama go ma (atrybutów
ról nie dziedziczy się przez członkostwo, więc samo członkostwo w `neon_superuser` by nie wystarczyło).
Pomiar rozstrzygnął: `neondb_owner` ma `rolbypassrls` i `rolcreaterole` jako **własne** atrybuty, a
`CREATE ROLE … BYPASSRLS` przechodzi. `api/db/setup-rls-roles.sql` idzie bez zmian.

⚠️ Ta sama właściwość jest najgroźniejszą pułapką wdrożenia: skoro `neondb_owner` omija RLS, to connection
string wskazujący tę rolę wyłącza izolację danych **po cichu** — nic się nie psuje, a każdy zalogowany widzi
cudze budżety. Test po migracji: jako `budget_app` zapytanie `SELECT count(*) FROM "Budgets"` bez ustawionego
`app.current_user_id` musi zwrócić **0**.

**Stan Terraforma w Azure Storage, nie lokalnie.** W stanie leżą sekrety jawnym tekstem (connection stringi,
hasło SMTP, hasła do certyfikatów, sekret klienta admina), więc konto magazynu na stan ma **wyłączone klucze
dostępu** i wymusza tożsamość Entra ID — nie powstaje druga, cicha droga dostępu, której nikt nie odbierze.
Problem kury i jajka rozwiązuje osobny moduł `infra/bootstrap`, który trzyma swój stan lokalnie; jego stan
jest odtwarzalny, stan modułu głównego nie.

**Tożsamość zarządzana zamiast kluczy do magazynu.** API czyta i zapisuje modele przez `DefaultAzureCredential`,
które poza `Development` nie wyklucza `ManagedIdentityCredential`. Konto magazynu na modele ma więc też
wyłączone klucze, a dostęp daje przypisanie roli `Storage Blob Data Contributor` tożsamości aplikacji.

**Certyfikaty OpenIddict generuje Terraform. REWIZJA (2026-09-25):** pierwsza wersja zostawiała je jako krok
ręczny, bo `ServerCertificateLoader` czytał wyłącznie PFX ze ścieżki. Krok ręczny raz na kilka lat to jednak
dokładnie ten rodzaj kroku, o którym się zapomina i który wywraca wdrożenie w najgorszym momencie, a na App
Service plik musiałby jechać w paczce wdrożeniowej — czyli materiał kryptograficzny leżałby obok kodu
i kasował się przy każdym wydaniu. Loader dostał więc drugą drogę: para PEM-ów (base64) wprost z konfiguracji,
a `certificates.tf` je wytwarza. Ścieżka do PFX zostaje i ma pierwszeństwo niższe niż PEM.

⚠️ To NIE są certyfikaty TLS — te dla `*.azurewebsites.net` Azure daje sam. Samopodpisany jest tu poprawny,
nie jest kompromisem: nikt nie weryfikuje łańcucha zaufania, bo API bierze klucz publiczny z JWKS serwera
tożsamości. Certyfikat jest opakowaniem na parę kluczy.

⚠️ Klucz podpisujący leży przez to w stanie Terraforma — kto go ma, wystawi token dowolnego użytkownika.
Świadomie zaakceptowane, dopóki `terraform apply` puszcza się lokalnie, a stan siedzi na koncie z wyłączonymi
kluczami dostępu. Przy przeniesieniu wdrożenia do CI to jest pierwsza rzecz do przemyślenia na nowo.

⚠️ Wymiana tych certyfikatów unieważnia wszystkie wydane tokeny i wylogowuje wszystkich, dlatego ważność jest
długa (5 lat), a `early_renewal_hours = 0` — Terraform nie wymieni ich sam przy okazji niepowiązanego `apply`.
Po wygaśnięciu serwer nie wstanie, zamiast po cichu podpisywać byle czym.

**Czego ten Terraform nie robi.** Nie wgrywa kodu (Static Web Apps przez akcję GitHuba z tokenem wdrożeniowym,
App Service przez `az webapp deploy`), nie zakłada bazy ani ról, nie uruchamia migracji i nie konfiguruje
dostawcy poczty. ⚠️ Bez SMTP serwer tożsamości **nie wstanie** (`ValidateOnStart`),
a rejestracja i tak wymaga maila z potwierdzeniem adresu.

**Poczta: Azure Communication Services przez SDK, nie przez przekaźnik SMTP. REWIZJA (2026-09-25):**
najpierw zapisano tu przekaźnik SMTP, bo nie wymagał zmiany w kodzie. Okazał się jednak drogą, której
właściciel nie może przejść tym, co ma: klucz dostępu ACS z portalu obsługuje WYŁĄCZNIE SDK, a SMTP
wymaga rejestracji aplikacji w Entra ID, roli na zasobie ACS i osobnego zasobu „SMTP Username" — trzech
bytów do założenia ręcznie. Doszła więc druga implementacja `IEmailSender` (`AcsEmailSender`), a wybiera
je konfiguracja, nie kod: wypełniona sekcja `Acs:Email` wygrywa, pusta zostawia SMTP dla Development
i MailHoga. Zysk jest większy niż uniknięcie klikania: connection string czyta Terraform wprost z zasobu
ACS, więc nie przechodzi ani przez plik, ani przez zmienną środowiskową, ani przez niczyje ręce.

⚠️ `WaitUntil.Started`, nie `Completed`: wysyłka jest w ACS operacją długotrwałą, a czekanie na
doręczenie zatrzymałoby żądanie HTTP rejestracji. Zachowanie jest przez to takie samo jak przy SMTP —
odrzucenie widać od razu, niepowodzenie doręczenia później jest dla aplikacji niewidoczne.

⚠️ **SPROSTOWANIE:** wcześniejsze wersje tej sekcji i `infra/README.md` twierdziły, że bez konfiguracji
poczty serwer tożsamości nie wstanie, bo `SmtpOptions` ma `ValidateOnStart`. Nieprawda:
`ValidateOnStart()` bez żadnej reguły walidacji niczego nie sprawdza, a wiązanie konfiguracji nie
wymusza `required` (obiekt powstaje przez refleksję). Serwer wstawał z `Host = null`, a wywalała się
dopiero pierwsza rejestracja — czyli błąd konfiguracji wychodził u użytkownika zamiast przy starcie.
Dopisana reguła (`SmtpOptions.IsUsable`) sprawia, że to zdanie jest prawdziwe dopiero teraz.

### REWIZJA 2026-09-30 — rola zadań systemowych osobno od roli aplikacji

**Problem:** `budget_jobs` (BYPASSRLS) była członkiem-celem `budget_app` (`GRANT budget_jobs TO budget_app`), a kod wchodził w nią przez `SET LOCAL ROLE`. Każdy z connection stringiem `budget_app` mógł więc wykonać `SET ROLE budget_jobs` i przeczytać dane wszystkich użytkowników — RLS chroniło przed błędem w kodzie, ale nie przed wyciekiem poświadczeń.

**Decyzja:** zadania systemowe (`BudgetPurger`, `OwnerDataService`, seedy) używają OSOBNEGO kontekstu (`SystemDb`) na osobnym connection stringu roli `budget_worker` (LOGIN + BYPASSRLS). `budget_app` traci członkostwo w `budget_jobs` (`api/db/separate-worker-role.sql`, krok po wdrożeniu). Tor zapasowy (`SET LOCAL ROLE`, gdy `PostgresWorker` nie jest ustawiony) zostaje do czasu wdrożenia roli i znika samoistnie po odebraniu członkostwa; bez `PostgresWorker` poza Development start loguje ostrzeżenie.

**Odrzucone:** sekret w politykach RLS (sesja bez sekretu widzi zero wierszy) — nie warto; szyfrowanie pól opisów transakcji — psuje filtrowanie i sortowanie w `IQueryable` po stronie bazy.

⚠️ **Zakres:** oba stringi leżą w ustawieniach tej samej aplikacji, więc włamanie DO APLIKACJI daje oba. Zmiana chroni przed wyciekiem samego stringa webowego (logi, kopia ustawień, stacja robocza), nie przed przejęciem procesu. Pełne rozdzielenie wymagałoby osobnej aplikacji dla zadań.

**Nie sprawdzone:** testy na bazie (Docker był wyłączony przy pisaniu; nowe `SystemDbTests` i istniejące testy RLS przejdą dopiero w CI). Skrypt ról nie był uruchamiany na Neonie.

### 2026-10-01 — panel Hangfire na produkcji przez bilet z panelu administratora

**Problem:** panel `/hangfire` istniał tylko w Development (połączenia lokalne), więc na produkcji nie dało się obejrzeć historii zadań (np. nieudanego treningu modelu) ani uruchomić zadania z palca.

**Decyzja:** w panelu administratora Identity jest link „Zadania w tle ↗”. Identity pobiera od API (token serwisowy, polityka `AdminPolicies.Admin`) bilet jednorazowy ważny ok. 60 s i przekierowuje na `/hangfire/enter?ticket=…`. API przyjmuje bilet raz, ustawia ciasteczko (HttpOnly, Secure, SameSite=Strict, ścieżka `/hangfire`, 30 min) i przekierowuje do panelu; autoryzuje go `JobsDashboardAuthorizationFilter`. Panel jest w PEŁNYM trybie (uruchamianie, ponawianie, kasowanie zadań). Każde wejście trafia do dziennika audytu (`JobsDashboardOpened`), także nieudane.

**Odrzucone:** panel hostowany w Identity (Identity nie ma dostępu do bazy API); osobne hasło Basic Auth (kolejny sekret).

⚠️ **Zakres i ograniczenia:** bilet jedzie w adresie, więc trafia do logów i telemetrii — dlatego jest krótki i jednorazowy. Zużyte bilety pamięta proces (jedna instancja); klucze Data Protection nie są utrwalane, więc po restarcie aplikacji trzeba wejść ponownie. Panel pokazuje argumenty zadań (identyfikatory użytkowników), a pozwala kasować zadania — dostęp ma wyłącznie administrator.

**Nie sprawdzone:** przepływ end-to-end na działającym Identity i API (bez Dockera); testy obejmują bilet i ciasteczko (`JobsDashboardAccessTests`) oraz zgodność zasobów Identity.


### 2026-10-24 — Hangfire w pamięci, żeby darmowy Neon mógł zasnąć

**Problem:** w październiku skończył się darmowy limit compute Neona i baza stanęła. Przyczyną nie był ruch użytkowników, tylko
Hangfire: dwa serwery (domyślny i treningowy) na storage w Postgresie odpytują kolejkę i harmonogram co 15 s, a heartbeat idzie
co 30 s. Neon usypia compute dopiero po 5 minutach bez żadnego zapytania, a od przejścia na B1 z Always On proces API nigdy nie
zasypia. Neon chodził więc całą dobę i limit nie mógł wystarczyć.

**Rozważone i odrzucone:**
- **Azure Database for PostgreSQL B1ms** (najtańszy SKU, Poland Central): ok. 14,5 USD/mies. compute + 4,4 USD za 32 GB storage.
  Płacilibyśmy za skutek problemu, który siedzi w kodzie.
- **Dłuższe interwały odpytywania (powyżej 5 min)**: Neon by zasnął, ale kliknięty trening czekałby na start do kilku minut,
  a każde zadanie i tak budziłoby bazę zapisem historii.

**Decyzja:** `Hangfire.InMemory` zamiast `Hangfire.PostgreSql`. Hangfire w ogóle nie dotyka bazy; Neon budzi się, gdy ktoś
korzysta z aplikacji, i przy codziennym sprzątaniu budżetów. Limitu CPU po stronie B1 nie ma, więc koszt odpytywania w pamięci
jest pomijalny.

**Cena, świadomie przyjęta:**
- restart procesu (wdrożenie, restart App Service) kasuje historię w panelu `/hangfire` i zadania czekające w kolejce. Zadania
  cykliczne rejestrują się od nowa przy starcie, więc harmonogram nie ginie; przepada co najwyżej trening zgłoszony tuż przed
  restartem — użytkownik klika go ponownie. Audytem udanych treningów i tak jest `ModelVersion`, nie Hangfire;
- działa tylko przy **jednej** instancji aplikacji. Szeregowanie treningu (`JobsModule`) już wcześniej zakładało jedną.

⚠️ **Identyfikatory zgłoszeń to GUID-y** (`InMemoryStorageIdType.Guid`). Storage w pamięci domyślnie numeruje od 1 po każdym
restarcie, a `JobId` treningu leży w `ModelVersion` i po nim `GetTrainingStatusQueryHandler` rozpoznaje „gotowe”. Powtórzony
numer pokazałby świeżo zgłoszony trening jako skończony, z raportem starego przebiegu. Pilnuje tego `JobsStorageTests`.

⚠️ **`MaxExpirationTime` ustawiony na okres retencji.** Domyślnie storage w pamięci przycina wygasanie do 3 godzin, co po cichu
skróciłoby historię ustawioną przez `JobHistoryRetentionFilter`.

Skrypt `api/db/setup-hangfire-schema.sql` usunięty. Schemat `hangfire` na produkcyjnym Neonie zostaje nietknięty; można go
skasować ręcznie (`DROP SCHEMA hangfire CASCADE`), gdy baza wróci.

**Nie sprawdzone:** pełny `dotnet test` (Docker był wyłączony; przeszły testy bez bazy: `JobsStorageTests`,
`JobsDashboardAccessTests`) i zachowanie na produkcji, bo Neon jest wstrzymany do odnowienia limitu 1 listopada.

## 14. Telemetria (Application Insights)

**OpenTelemetry z eksportem do Azure Monitor, tylko API.** Dystrybucja `Azure.Monitor.OpenTelemetry.AspNetCore` zbiera żądania HTTP, HttpClient, runtime .NET oraz zapytania Npgsql (źródło i metryki `Npgsql` wbudowane w sterownik). Własne metryki i spany (`AppTelemetry`): podgląd i zapis importu oraz trening modelu, w tym kroki `training.fit`/`training.evaluate`/`training.save`. Identity, frontend i Hangfire poza treningiem nie są objęte.

- **Eksport włącza się tylko przy `APPLICATIONINSIGHTS_CONNECTION_STRING`** (albo `ApplicationInsights:ConnectionString`). Lokalnie i w testach nic nie wychodzi; dystrybucja rzuca wyjątek przy starcie bez connection stringa, dlatego rejestracja jest warunkowa.
- **Zasoby w Terraformie** (`infra/monitoring.tf`): Log Analytics (retencja 30 dni, dzienny limit `log_daily_quota_gb` = 0,1 GB) i Application Insights. Connection string trafia do ustawień App Service API wprost z zasobu, bez zmiennej środowiskowej.
- ⚠️ **Limit dzienny jest twardy:** po jego przekroczeniu dane przestają wpływać do końca doby UTC. Zapytania SQL zajmują najwięcej miejsca — po kilku dniach sprawdź zużycie.
- ⚠️ **Etykiety metryk tylko o niskiej kardynalności** (krok, wynik); nigdy identyfikator użytkownika, budżetu ani opis transakcji. Npgsql nie wysyła wartości parametrów SQL do spanów — nie włączaj ich.
- Polityka prywatności opisuje telemetrię (punkt 2d); wersja dokumentów `2026-10-01` (`BetaAccessRequestService.ConsentVersion`).

**Co pokazały pierwsze pomiary (2026-10-01).** Pierwsze żądanie po każdym starcie procesu płaci ok. 5 s za pierwszy token tożsamości zarządzanej (`/msi/token`) i ok. 1 s za zimne połączenie z Neonem. Dlatego `AzureWarmupService` pobiera token i otwiera połączenie zaraz po starcie, na TYM SAMYM singletonie `TokenCredential`, którego używa klient bloba (osobna instancja miałaby osobną pamięć podręczną). Rozgrzany endpoint odpowiada w ok. 1 s. Stałym kosztem pozostaje odległość do bazy: Neon stoi w `us-east-2`, a aplikacja w Poland Central, więc każde zapytanie to ok. 125 ms, a każde żądanie dokłada dwa `set_config` (RLS).

**Decyzja właściciela (2026-10-01): baza zostaje na Neonie w `us-east-2`, na razie bez przenoszenia.** Azure Flexible Server B1ms w Poland Central to ok. 14,5 USD/mies. samego compute (storage i kopie osobno), więc odpada; darmowy Neon w `aws-eu-central-1` (Frankfurt) jest możliwy, gdy opóźnienie zacznie przeszkadzać. Dawne repozytorium `budget-tracker-2-infrastructure` zostało usunięte — jedyny Terraform to `infra/`.

**Do rozstrzygnięcia:** scalenie sekwencyjnych zapytań w `GET /api/dashboard` i `GET /api/categorization/training-set`. Trening modelu trwa ok. 40–50 s na 154 wierszach (CPU, jeden rdzeń B1) — po wdrożeniu spanów kroków widać, który krok dominuje.

**Nie sprawdzone:** działanie rozgrzewki po wdrożeniu (kod zbudowany, ale bez testów — Docker nie działał) oraz zachowanie `health_check_path` z `UseHttpsRedirection` (patrz `infra/app-service.tf`).

> **REWIZJA — 2026-10-03: „Co nowego” (changelog w aplikacji)** (`web/src/app/core/changelog`, `web/public/changelog.json`;
> makiety Figma — strona „Co nowego”: 387:362 i 387:412):
> - Lista wydań to **statyczny plik** `public/changelog.json` (pl + en w jednym wpisie, od najnowszego) — bez backendu i migracji.
>   Nowe wydanie = nowy wpis NA GÓRZE tablicy; kolejność w tablicy jest jedynym źródłem „co nowsze”.
> - „Przeczytane” pamięta **localStorage** (`bt.changelog.seen` = id najnowszego widzianego wydania), więc stan jest per przeglądarka.
>   Prefiks `bt.` jest celowy: wylogowanie i zmiana konta czyszczą takie klucze (patrz `App.clearLocalAppState`).
> - Pierwsza wizyta (brak zapisu) albo zapis o nieznanym wydaniu pokazuje tylko NAJNOWSZE wydanie, nie całą historię.
> - Okno wyskakuje samo raz na sesję, gdy znika okładka logowania i są nieprzeczytane wydania; ikona gwiazdki w nagłówku
>   (z czerwoną kropką) otwiera historię. Każde zamknięcie okna (przycisk, Esc, tło) oznacza wydania jako przeczytane.
> - Błąd pobierania pliku zostawia listę pustą — „co nowego” nigdy nie blokuje aplikacji.

> **REWIZJA — 2026-10-04: kafelki tablicy strategii — trzy kategorie i select „Rodzaj”** (makiety Figma „Strategia”: 388:361,
> 388:626, 388:896; `strategy-node-meta.ts`, `strategy-palette`, `strategy-node-form`):
> - Zamiast ~15 pozycji w palecie (zakładki Zdarzenia / Akcje / Warunki + wyszukiwarka) są **trzy kafelki: Zdarzenie, Akcja, Warunek**.
>   Rodzaj (nadpłata, cel oszczędzania…) wybiera select „Rodzaj” w ustawieniach kafelka, z grupami (np. akcje: „Liczy symulacja” /
>   „Zakłada w budżecie”). Model grafu i API bez zmian — rodzaj to nadal `StrategyNodeType`, istniejące strategie działają.
> - Zmiana rodzaju (`retype` + `edgesAfterRetype`, czyste funkcje w `strategy-node-meta.ts`): zostają pola wspólne dla obu rodzajów,
>   reszta jest czyszczona (nic nie zostaje po cichu w symulacji), a strzałki, których nowy rodzaj nie może mieć (wejście do zdarzenia,
>   wyjście z „Koniec”), znikają; zmiana z/na warunek przepisuje etykiety tak/nie, nadmiarowe wyjścia warunku odpadają.
> - Reguła „po wpływie nie ma limitu kategorii” przeniosła się z palety do selecta rodzajów: opcja jest wyszarzona, gdy do kafelka
>   prowadzi strzałka z wpływu jednorazowego.
> - Następny krok (osobny PR): akcje z grupy „Zakłada w budżecie” realnie zakładają obiekty po „Zastosuj w budżecie”, plus nowy rodzaj
>   „Dodaj wydatek jednorazowy” (zlecenie epizodyczne).

> **REWIZJA — 2026-10-04: strategie — „Zastosuj w budżecie” i akcje zakładające obiekty** (makiety Figma „Strategia”: 391:451, 392:451;
> `Features/Strategies` — `StrategyApplyPlanner`, `ApplyStrategyCommandHandler`, `GetStrategyApplyPreviewQueryHandler`; `strategy-apply`):
> - ⚠️ **Cel oszczędzania w aplikacji to JEDNA kwota miesięczna na budżet** (`SetSavingsGoal`), bez „kwoty docelowej” i terminu — wcześniejsza
>   makieta kafelka z „Rodzajem celu” i „Terminem” była błędna. „Poduszka 15 000 zł” to rezerwacja albo węzeł bazowy `CushionGoal`, nie cel.
> - Akcje z grupy „Zakłada w budżecie”: cel miesięczny, rezerwacja (nazwa = podpis kafelka, termin opcjonalny), limit kategorii
>   (`CategoryId`, próg ostrzeżenia w `Threshold`, domyślnie 80), zakończenie zlecenia stałego (`StandingOrderId` + ostatni miesiąc)
>   i NOWY rodzaj `CreateEpisodicOrder` (zlecenie epizodyczne; w symulacji odejmuje gotówkę w miesiącu wykonania, termin = ten miesiąc).
>   Nowe pola kafelka siedzą w `jsonb`, więc migracja `AddStrategyNodeReferences` nie zmienia schematu.
> - `POST /api/strategies/{id}/apply` woła TE SAME handlery co ekrany celów, rezerwacji, limitów i zleceń, więc obowiązują ich reguły
>   (np. zamknięta historia limitów). Atomowość daje transakcja żądania (`RlsTransactionEndpointFilter`) — błąd jednej akcji cofa wszystkie.
>   Stan akcji liczy się od nowa przy zastosowaniu, nie z okna sprzed minuty.
> - Statusy: nowa / zmiana / już jest / czeka / niekompletna. „Czeka” = miesiąc wykonania akcji w SYMULACJI jeszcze nie nadszedł (miesiąc
>   z symulacji, nie z kafelka). „Już jest”: cel i limit po kwocie (i progu), rezerwacja i zlecenie epizodyczne po nazwie, kwocie (i terminie),
>   zlecenie stałe po tym, że już jest zakończone nie później niż w wybranym miesiącu. Zastosowanie działa na ZAPISANEJ strategii.
> - Szablon „Kredyt i poduszka” jest uniwersalny: bez zlecenia stałego (wymagałoby wskazania konkretnego obiektu użytkownika); po spłacie
>   kredytu zakłada cel miesięczny. Listy kategorii i zleceń do pól wyboru: `GET /api/strategies/{id}/references`.
> - Nie ma jeszcze: wariantów i wykresu (etap 2), przycisku „zdarzenie nastąpiło” (etap 4).

> **REWIZJA — 2026-10-05: strategie w CLI** (`StrategiesModule.MapStrategiesCli`): rzeczownik `strategy` z komendami `list`, `get`, `create`,
> `save`, `simulate`, `delete`, `references`, `apply-preview`, `apply` — te same handlery co endpointy REST, więc ta sama walidacja i atomowość.
> Graf przy `save` i `simulate` idzie jako surowy JSON w `--json` (jak reguły przy `rule create`).

> **REWIZJA — 2026-10-10: strategie — warianty i wykres (etap 2)** (makiety Figma „Strategia”: tablica z wariantami 423:451, porównanie
> 423:762; `Strategy.Variants`, `SimulateStrategyVariantsQueryHandler`, `strategy-variants-panel`, `strategy-compare`):
> - **Wariant to LISTA WYŁĄCZONYCH KAFELKÓW tego samego grafu**, nie osobny graf ani osobne parametry (`StrategyVariant`: `Id`, `Name`,
>   `DisabledNodeIds` w kolumnie `jsonb`, jak węzły i połączenia). „Bazowy” (brak wyłączeń) NIE jest zapisywany — istnieje zawsze.
>   Dzięki temu zmiana kwoty w kafelku zmienia wynik wszystkich wariantów i nic się nie rozjeżdża. Cena: wariant nie może mieć innej
>   kwoty podwyżki, tylko ją wyłączyć. Gdyby to było potrzebne, to osobna, większa zmiana modelu.
> - ⚠️ **Wyłączony kafelek jest dla symulatora „zablokowany”** (`StrategyInput.DisabledNodeIds`, tak jak węzeł z problemem grafu), więc
>   nie wykonuje się też to, do czego prowadzi wyłącznie on — wyłączone zdarzenie wyłącza cały swój łańcuch. Problemy grafu w wyniku
>   liczone są dla CAŁEGO grafu: wariant ich nie ukrywa i nie dodaje.
> - **Walidacja** (`StrategyVariantInvalidException` → 400): do 10 wariantów (`Strategy.MaxVariants`), nazwa 1–60 znaków niepowtarzalna bez
>   względu na wielkość liter, niepowtarzalne identyfikatory, a wyłączony kafelek musi istnieć w grafie (identyfikator w CIELE żądania, którego
>   nie ma = 400). Dlatego front zdejmuje usunięty kafelek z wyłączeń wszystkich wariantów (`pruneNode`). `Variants` w żądaniu jest
>   opcjonalne — starszy klient zapisuje strategię bez wariantów i kasuje je.
> - **Migracja `AddStrategyVariants`:** nowa kolumna `Variants` (jsonb) z domyślnym `[]` (EF podstawia `{}`, poprawione ręcznie) — istniejące
>   strategie mają tylko wariant bazowy i liczą się tak jak wcześniej.
> - **Symulacja wariantów jednym żądaniem:** `POST /api/strategies/simulate-variants` zwraca wynik bazowy i każdego wariantu (niczego nie
>   zapisuje); tablica woła je zamiast `simulate` przy każdej zmianie, bo karty wariantów i porównanie pokazują wyniki obok siebie.
>   `simulate` zostaje (CLI). Odpowiedź `GET/PUT` niesie wynik każdego wariantu.
> - **„Zastosuj w budżecie” działa na wybranym wariancie** (`VariantId` w `POST /apply` i `?variantId=` w podglądzie): akcje wyłączone
>   w wariancie nie trafiają na listę, a „czeka” liczy się z symulacji TEGO wariantu. CLI: `--variant-id` przy `apply-preview` i `apply`,
>   komenda `strategy simulate-variants`.
> - **Wykres to zwykłe SVG z tokenów aplikacji** (`strategy-compare`), bez biblioteki wykresów — nowa zależność dla jednego okna. Okno
>   „Porównanie wariantów” (alert „to szacunek” pierwszym elementem) pokazuje gotówkę, dług albo gotówkę − dług oraz tabelę dat i kwot
>   z różnicą względem bazowego; bez wariantów to „Przebieg symulacji” jednej serii.
> - Wybrany wariant to tylko widok tablicy (nie jest zapisywany). Poza tym PR-em: „zdarzenie nastąpiło” (etap 4), „Duplikuj” strategię
>   i ochrona przed opuszczeniem ekranu z niezapisanymi zmianami (osobny PR), changelog (etap 5). Zakładka „Wykres” z makiety nie powstała —
>   wykres otwiera się z chipa wyniku, jak w makiecie okna.

> **REWIZJA — 2026-10-10: strategie — „Duplikuj” i wyjście z niezapisanymi zmianami** (makiety Figma „Strategia”: 423:1353, 423:1340;
> `DuplicateStrategyCommandHandler`, `strategy-leave.guard`, `strategy-changes`):
> - **Duplikowanie to jedna operacja API** (`POST /api/strategies/{id}/duplicate`, `{ name, copyVariants }`), nie składanie kopii z kilku żądań
>   po stronie klienta — przy błędzie w środku zostawałaby połowiczna strategia. Kopia ma własne listy węzłów, połączeń i wariantów (test
>   „zmiana kopii nie rusza oryginału”), identyfikatory kafelków zostają (to adresy WEWNĄTRZ strategii) i trafia do tego samego budżetu.
>   ⚠️ Kopia NIE jest „zastosowana w budżecie”: nic, co oryginał założył w celach, rezerwacjach czy limitach, nie jest powielane.
>   Lista strategii niesie `VariantCount`, żeby okno pytało o kopiowanie wariantów tylko wtedy, gdy jakieś są. CLI: `strategy duplicate`.
> - **Wyjście z tablicy z niezapisanymi zmianami** przechodzi przez strażnika trasy (`canDeactivate` → `StrategyBoard.canLeave()`),
>   który otwiera okno „Wyjść bez zapisania?” z trzema wyborami; `beforeunload` łapie zamknięcie karty i odświeżenie (tego strażnik trasy
>   nie widzi). „Zapisz i wyjdź” przy nieudanym zapisie zostawia na tablicy — inaczej zmiany przepadłyby po cichu. Drugie pytanie przed
>   odpowiedzią odrzuca pierwsze jako „zostań”. Okno wypisuje, co się zmieniło (`summarizeChanges`): kafelki dodane/usunięte/zmienione
>   (przesunięcie to zmiana), połączenia porównywane po początku, końcu i etykiecie (nowy identyfikator tej samej strzałki to nie zmiana),
>   warianty i parametry.
> - Nadal poza zakresem: changelog (etap 5). „Zdarzenie nastąpiło” (etap 4) jest w następnej rewizji.

> **REWIZJA — 2026-10-10: strategie — „zdarzenie nastąpiło” (etap 4)** (makieta Figma „Strategia”: 423:1016; `StrategyNode.ActualMonth`,
> `ActualAmount`, `StrategySimulator`, `strategy-facts-bar`):
> - **Fakt leży OBOK planu, nie zamiast niego.** Kafelek zdarzenia ma pola `ActualMonth` i `ActualAmount` (jsonb, jak reszta kafelka — bez
>   migracji schematu; wiersze sprzed zmiany nie mają tych kluczy i czytają się jako „nie nastąpiło”, pilnuje tego test na wierszu bez kluczy).
>   „Nastąpiło” to `ActualMonth != null`. Plan (`Month`, `Amount`) zostaje do porównania i do „wyłącz przełącznik = wróć do planu”.
> - **Symulator liczy zdarzenie z faktu**: miesiąc faktyczny i kwota faktyczna zamiast planowych; cały łańcuch akcji po zdarzeniu przesuwa się
>   razem z nim. ⚠️ Wpływ albo wydatek z faktem BEZ kwoty to problem grafu (`MissingParameter`) i zdarzenie się nie wykonuje — nie zgadujemy
>   kwoty z planu, bo wpływ „nastąpił”, a po cichu liczył się z planu, wprowadzałby w błąd.
> - **Tylko zdarzenia** (`Trigger`, `Income`, `Expense`): fakt na innym rodzaju, kwota faktu bez miesiąca albo kwota faktu przy zdarzeniu bez
>   skutku to 400 (`StrategyGraphInvalidException`). Zmiana rodzaju kafelka w ustawieniach czyści fakt, którego nowy rodzaj nie ma (`retype`),
>   inaczej zapis kończyłby się błędem, którego nie widać na tablicy.
> - **Fakt jest częścią tablicy**, zapisuje się razem z nią jednym `PUT` (nie ma osobnego „Zapisz fakt” z makiety — ustawienia kafelka działają
>   na żywo, jak pozostałe pola) i liczy się w oknie „Wyjść bez zapisania?” jako zmieniony kafelek. Nie jest powiązany z transakcją z wyciągu —
>   to świadomie prosty model „wpisz, co się stało”; powiązanie z transakcją to osobne, większe zadanie.
> - **Ekran:** zielony ✓ zamiast ⚡ i fakt zamiast planu w opisie kafelka, pasek „Zdarzenia: N z M zrealizowane” nad tablicą, dopisek „od faktów”
>   w chipie wyniku, ramka „Zdarzenie nastąpiło” w ustawieniach (kwota i miesiąc faktu, różnica w gotówce: wpływ większy to plus, wydatek większy
>   to minus).

## 15. Issues z błędów 500 (issue #29)

**Decyzja (2026-10-10):** nieobsłużony wyjątek (HTTP 500) w API i w Identity zakłada issue w
`KubaKrychowski/budget-tracker-2-boards` ze stack tracem i logami żądania. Kod jest wspólny: `shared/ErrorReporting/`,
dołączany do obu projektów jako `Compile Include` z `Link` (bez osobnego projektu — workflow'y publikują każdy
projekt osobno, a to oszczędza zmian w pipeline'ach).

- **Włączenie:** tylko gdy jest `ErrorReporting__Token` (token GitHub z uprawnieniem „Issues: read and write" na
  repo tablicy). Bez tokena nic się nie dzieje — Rider i testy nie wołają GitHuba. Token wyłącznie w sekretach.
- **Kolejność handlerów:** `ErrorReportingExceptionHandler` jest zarejestrowany PO `DomainExceptionHandler`, więc
  wyjątki domenowe (4xx) go nie dosięgają. Zawsze zwraca `false` — odpowiedź buduje standardowy mechanizm.
- **Wysyłka w tle** (`Channel` + `BackgroundService`): awaria GitHuba nie spowalnia ani nie psuje odpowiedzi.
- **Deduplikacja:** odcisk = typ wyjątku + 5 pierwszych ramek stosu bez numerów linii (komunikat NIE wchodzi do
  odcisku — niesie wartości). Dwa poziomy: okno 60 min w pamięci procesu oraz wyszukanie OTWARTEGO issue ze
  znacznikiem `BT-FP-<odcisk>`. Samo wyszukiwanie nie wystarcza, bo indeks GitHuba ma opóźnienie.
- **Dane wrażliwe:** do issue nie trafiają nagłówki, ciało ani query string — tylko metoda i ścieżka. Stack trace,
  komunikat i logi przechodzą przez `ErrorMasker` (e-maile, JWT, Bearer, `password=`/`token=`, IBAN, długie numery).
  To siatka bezpieczeństwa, nie gwarancja: issue zostaje na GitHubie na zawsze.
- **Logi:** `RecentLogBuffer` trzyma w pamięci 500 ostatnich linii (od Information); do issue idą linie tego samego
  `TraceId`, a gdy ich brak — ostatnie ostrzeżenia i błędy.
- **Nie zgłaszamy:** przerwanych żądań (`RequestAborted`).

## 16. Widżet limitów na pulpit Androida

**Decyzja (2026-10-10):** natywny widżet (`web/android/.../widget/`) pokazuje do 4 wybranych limitów jednego budżetu:
pasek wykorzystania w kolorze progu i tekst „zostało X zł" (po przekroczeniu „przekroczono o X zł"). Budżet i limity
wybiera się RAZ, przy dodawaniu widżetu; zmiana wymaga dodania go od nowa. Tylko Android (iOS to WidgetKit, którego na
Windowsie nie zbudujemy ani nie sprawdzimy).

- **Osobny klient OAuth `budgettracker-widget`** (publiczny, kod + PKCE, schemat powrotu `com.wydatki.app.widget:/callback`),
  zamiast współdzielenia sesji z aplikacją. ⚠️ OpenIddict obraca refresh tokeny: gdyby widżet i aplikacja używały tego
  samego, drugie użycie zużytego tokena unieważniłoby całą autoryzację i wylogowało użytkownika z aplikacji.
  Access token żyje 15 minut, więc widżet bez własnego odświeżania byłby nieaktualny niemal zawsze.
- **Schemat powrotu inny niż aplikacji**, żeby deep link z logowania widżetu trafił do `WidgetAuthCallbackActivity`,
  a nie do Capacitora i Angulara. Wpisany w `OAuthDefaults`, `AndroidManifest.xml`, `WidgetConfig.java` i w `form-action` CSP;
  `WidgetClientTests` pilnuje zgodności.
- **Tokeny** w `EncryptedSharedPreferences` (klucz w Android Keystore); jedno odświeżanie naraz (blokada), bo refresh token
  jest obracany. Po usunięciu ostatniego widżetu tokeny są kasowane.
- **Odświeżanie:** co 30 minut (minimum Androida) i po dodaniu. Bez sieci widżet pokazuje ostatnie dane z godziną.
  Wygasła sesja = komunikat i dotknięcie otwiera ponowne logowanie.
- **Zgoda jawna** na ekranie logowania, jak w aplikacji: schemat adresu może zająć każda aplikacja na telefonie.
- Adresy API i Identity są zaszyte w `WidgetConfig.java` (te same, co `web/mobile/config.json`).
- ⚠️ **Kolejność wdrożenia:** najpierw Identity (nowy klient uzgadnia się przy starcie), potem wydanie APK.

## 17. Paragony (OCR)

**Paragon to załącznik transakcji, nie jej część.** Zdjęcie albo PDF paragonu jest odczytywane OCR-em (sprzedawca, data, suma), a użytkownik dopasowuje je do transakcji z importu CSV. Paragon niczego nie zmienia: ani kwoty, ani kategorii, ani opisu. ⚠️ Zasada „transakcja jest najmniejszą jednostką” (README) zostaje bez zmian — **pozycji paragonu pierwotnie świadomie nie odczytywaliśmy** — to się zmieniło, patrz REWIZJA 2026-10-12 („produkty z paragonu”) na końcu pliku; podział transakcji na kategorie według pozycji nadal NIE jest zrobiony; kategorie PRODUKTÓW (osobny słownik, rozbicie wykresu) — REWIZJA 2026-10-14. Makieta: Figma, strona „Lista transakcji”, ramka 432:6880.

- **Silnik: Azure AI Document Intelligence, model `prebuilt-receipt`** (decyzja właściciela, 2026-10-10). Wybór siedzi za `IReceiptReader` i konfiguracją (`Receipts:Endpoint`): jest adres → `AzureReceiptReader`; `Demo:Seed=true` bez adresu → `DemoReceiptReader` (zmyślone pola, do zrzutów i UI); w pozostałych przypadkach `UnconfiguredReceiptReader` zwraca 503, a reszta API działa. Brak adresu NIE przewraca startu — inaczej niż `Storage:BlobServiceUri`.
- ⚠️ **Obraz paragonu wychodzi do chmury Microsoftu.** To jedyne takie miejsce w aplikacji i dlatego ekran dodawania mówi o tym wprost (alert u góry). Uwierzytelnienie to tożsamość zarządzana API (rola „Cognitive Services User”), konto usługi ma wyłączone klucze (`local_auth_enabled = false`) — jak magazyn blob.
- **Koszt:** jeden paragon = jedna strona. Cennik pre-built to rząd ok. 10 USD za 1000 stron (do potwierdzenia w kalkulatorze Azure — oficjalna strona nie renderowała cen w chwili decyzji), więc przy kilkudziesięciu paragonach miesięcznie to grosze. `infra/receipts.tf`: domyślnie poziom F0 (darmowy, limit stron), zmienna `receipts_ocr_sku` = S0 przełącza na płatny; F0 może być tylko jeden na subskrypcję.
- **Region: Niemcy Zachodnio-Środkowe (Frankfurt), `receipts_ocr_location`** (2026-10-10). ⚠️ Quota na konto `FormRecognizer` jest przyznawana per region: w `polandcentral` (region grupy zasobów) tworzenie kończyło się `SpecialFeatureOrQuotaIdRequired` dla F0 i S0, w `eastus` działało, w `germanywestcentral` działa — wybrano najbliższy działający, żeby obraz paragonu zostawał w UE. Konto `wydatki-beta-receipts` powstało z CLI, a potem zostało zaimportowane do stanu Terraforma; **klucze lokalne są wyłączone** (`disableLocalAuth`), dostęp tylko tożsamością zarządzaną.
- **Pliki** leżą w kontenerze blob użytkownika (`UserBlobContainer`), pod nazwą `receipts/{guid}.{rozszerzenie}` nadaną przez serwer (nigdy z nazwy pliku). W bazie wiersz `Receipts` z RLS (`owner_isolation`, migracja `AddReceipts`). Przyjmujemy JPG, PNG, HEIC, PDF do 10 MB; typ sprawdza serwer, a przeglądarka tylko odrzuca oczywiste błędy przed wysłaniem.
- **Kolejność w `UploadReceiptCommandHandler`: najpierw odczyt, potem zapis pliku** — niedostępna usługa OCR nie zostawia osieroconego bloba ani wiersza bez pól. Odczyt jest jednym płatnym wywołaniem; poprawianie pól na ekranie weryfikacji nie woła go ponownie.
- **Dopasowanie** (`ReceiptCandidateFinder`, czysta funkcja): tylko wydatki, ta sama kwota (±0,005) w oknie ±3 dni to „pasuje” (`Exact`), kwota w granicach większej z 2 zł i 5% to „możliwe”; do pięciu najlepszych. Nic nie przypina się samo — kandydat „pasuje” jest tylko zaznaczony z góry, a użytkownik zatwierdza. Kandydaci są osobnym zapytaniem, więc zmiana sumy na ekranie przelicza je bez OCR.
- **Test na żywym Azure (2026-10-12) i kontrola sumy.** Zmyślone paragony (z kropką i z przecinkiem) czytane są poprawnie: sprzedawca, data, suma. ⚠️ Paragon o nietypowym układzie dał jednak sumę 20 zamiast 20,60 przy pewności 0,993 — pewność modelu nie chroni przed taką pomyłką. Dlatego `ReceiptTotalCheck` porównuje sumę z sumą cen pozycji (tylko gdy WSZYSTKIE pozycje mają cenę) i przy rozjeździe powyżej 0,01 obniża pewność sumy do 0,5, czyli ekran pokazuje „sprawdź”. Rozjazd bywa uczciwy (rabat, zaokrąglenie) — wtedy użytkownik po prostu potwierdza.
- **Paragon bez przypięcia** („Żadna z nich”) jest zapisywany, ale **nie ma jeszcze ekranu, który go pokaże** — to otwarta sprawa (np. zakładka „Paragony”). Usunięcie transakcji i budżetu kasuje jej paragony — patrz REWIZJA 2026-10-15 („usunięcie transakcji i budżetu kasuje jej paragony”) na końcu pliku.
- **Usunięcie paragonu kasuje plik od razu**, mimo soft delete wiersza: zdjęcie paragonu to dana osobowa. Menu wiersza ma „Usuń paragon” zamiast „Odłącz paragon” z makiety — odłączony paragon byłby niewidoczny w UI, więc zostałby plikiem bez właściciela.
- **Aparat** (`Zrób zdjęcie`) to `<input type="file" capture>` w aplikacji Capacitor, bez nowej wtyczki natywnej. ⚠️ Nie sprawdzone na urządzeniu — na Androidzie przechwytywanie z WebView może wymagać uprawnienia `CAMERA` w manifeście.

> **REWIZJA — 2026-10-12: odnawianie sesji nie działało na produkcji** (zgłoszenie #32 „Tokeny się nie odświeżają”; `web/public/staticwebapp.config.json`,
> `silent-renew.html`, `scripts/check-silent-renew.mjs`):
> - Objaw: po długiej sesji ekrany dostają 401 i pomaga dopiero przeładowanie okna. **Przyczyna:** `globalHeaders` Static Web Apps (`X-Frame-Options: DENY`,
>   `frame-ancestors 'none'`) obejmowały KAŻDY plik, także `silent-renew.html`, który odnawianie sesji ładuje w ukrytej ramce. Przeglądarka odmawiała
>   jego wyrenderowania, więc ramka nigdy nie odpowiadała, a odnowienie kończyło się dopiero timeoutem biblioteki (ok. 20 s) — w tym czasie żądania szły z wygasłym tokenem.
>   Mechanizm odzyskiwania z 401 (`unauthorizedInterceptor` + `SessionRecovery`) był poprawny, ale czekał na to samo, zepsute odnowienie.
>   Po stronie Identity było dobrze (`frame-ancestors https://app.wydatki.com`) — sprawdzone na produkcji.
> - Naprawa: wpis `routes` dla `/silent-renew.html` z `X-Frame-Options: SAMEORIGIN` i `frame-ancestors 'self'` (nadpisuje globalne nagłówki tylko dla tej strony);
>   skrypt strony przeniesiony do `silent-renew.js` (CSP strony: `script-src 'self'` — hash skryptu inline zależałby od końców linii w checkoucie).
> - `renewTimeBeforeTokenExpiresInSeconds: 60`: odnawiamy minutę PRZED wygaśnięciem, a nie po (domyślne 0), więc zwykła praca nie wpada w okno z wygasłym tokenem.
> - `npm run lint` uruchamia `check-silent-renew.mjs`: pilnuje wyjątku dla tej jednej strony i tego, że reszta serwisu zostaje nie do osadzenia. Test jednostkowy
>   nie widzi nagłówków hostingu, dlatego to skrypt na pliku konfiguracji.
> - ⚠️ Nie sprawdzone po wdrożeniu ani w przeglądarce: potwierdzić, że `curl -I https://app.wydatki.com/silent-renew.html` zwraca SAMEORIGIN, a po 15 minutach pracy 401 nie wraca.

> **REWIZJA — 2026-10-12: produkty z paragonu** (decyzja właściciela; `Domain/ReceiptLine.cs`, `Receipt.Items`, migracja `AddReceiptItems`,
> `SaveReceiptCommandHandler`, `receipt-dialog`, wiersz rozwijany w `transactions`; makieta Figma, strona „Lista transakcji”, ramka 434:6171):
> - **Zmienia zasadę „bez pozycji paragonu” — ale tylko w jednym wymiarze.** Aplikacja odczytuje i pokazuje PRODUKTY z paragonu, lecz transakcja zostaje
>   jednym rekordem z jedną kwotą i jedną kategorią. Produkty to warstwa informacyjna: nie dzielą kwoty, nie mają kategorii, nie wchodzą do sum ani
>   limitów. Podział transakcji na kategorie według pozycji NIE jest zrobiony i wymagałby osobnej decyzji (encja pozycji, podział kwoty).
> - **Dane:** `Receipt.Items` to kolumna `jsonb` (lista `ReceiptLine`: nazwa, ilość, cena jednostkowa, wartość), kasuje się z paragonem. Azure zwraca pozycje
>   w tej samej odpowiedzi, więc to nie jest dodatkowe płatne wywołanie. Nazwa traci literę stawki PTU doklejoną przez kasę („…320g-C” → „…320g”).
>   Paragony wgrane PRZED tą zmianą nie mają produktów (lista pusta) i nie da się ich odczytać wstecz bez ponownego płatnego odczytu pliku.
> - **Ekran:** wiersz transakcji z paragonem ma szewron; rozwinięcie pobiera `GET /api/transactions/{id}/receipts` (lista nie niesie produktów całej strony,
>   tylko licznik). Pokazuje produkty, „Razem z pozycji” i znacznik, czy suma zgadza się z kwotą transakcji (rozjazd bywa uczciwy: rabat, zaokrąglenie).
>   Ekran weryfikacji pokazuje produkty tylko do wglądu. Nie ma jeszcze rozwijania na widoku mobilnym (karty).
> - **„Żadna z nich” zakłada nową transakcję z paragonu** (`CreateTransaction`): data i sprzedawca z paragonu (po poprawkach), kwota UJEMNA, budżet z żądania albo
>   domyślny, bez partii importu i numeru referencyjnego (jak transakcja ręczna). Przechodzi tę samą ścieżkę co wiersz importu: kategoryzator (reguły, potem ML),
>   próg pewności decyduje o statusie (poniżej progu albo bez kategorii → do przeglądu), potem przypięcie do zleceń stałych i reguł transferu.
> - ⚠️ **Znane ryzyko, świadomie przyjęte:** gdy ta sama płatność wpadnie później z wyciągu banku, będzie dwa razy (nie ma wykrywania duplikatu między paragonem
>   a importem). Rozwiązanie na później: przy imporcie dopasować nową transakcję do istniejącej z paragonu po kwocie i dacie.
> - Sprawdzone na żywym Azure na prawdziwym paragonie: sprzedawca, data, suma 8,99 i produkt „PIEROGI RUSKI 320g” (ilość 1, 8,99) odczytane poprawnie.

> **REWIZJA — 2026-10-13: zapamiętany rozmiar strony tabeli** (zgłoszenie #31; `web/src/app/core/page-size-memory.ts`, lista transakcji):
> - Wybór „wierszy na stronę” w tabeli transakcji (10/20/50/100) jest zapamiętywany w `localStorage` pod `bt.pageSize.<tabela>` i staje się DOMYŚLNYM
>   rozmiarem przy kolejnym wejściu na ekran. Wybór jest per przeglądarka, nie per konto na serwerze — jak „przeczytane” w „Co nowego”;
>   prefiks `bt.` jest czyszczony przy wylogowaniu i zmianie konta, więc kolejna osoba na tej przeglądarce nie dziedziczy cudzego ustawienia.
> - Kolejność: rozmiar jawny w adresie (`?pageSize=`) > zapamiętany wybór > 10. Odnośnik z jawnym rozmiarem niczego nie nadpisuje w pamięci —
>   zapamiętuje się wyłącznie zmiana zrobiona w kontrolce tabeli. Wartość spoza dozwolonych albo uszkodzony wpis = „nic nie zapamiętano”.
> - Pozostałe tabele nie mają przełącznika rozmiaru (stały `nzPageSize`), więc nie ma czego pamiętać; moduł jest gotowy na kolejne (klucz per tabela).

> **REWIZJA — 2026-10-14: kategorie produktów z paragonów i rozbicie na wykresie wydatków** (decyzja właściciela; `Domain/ProductCategory.cs`, `Domain/ProductRule.cs`,
> `ReceiptLine.ProductCategoryId`, migracja `AddProductCategories`, `Features/ProductCategories/`, `Features/Dashboard/Services/ProductBreakdown.cs`;
> makieta Figma 447:6254 (lista transakcji) i 447:18335 (dashboard)):
> - **Zmienia zasadę „produkty nie mają kategorii”.** Pozycja paragonu dostaje kategorię PRODUKTU z OSOBNEGO słownika (Nabiał, Pieczywo, Chemia domowa…), nie
>   kategorię budżetową. Transakcja nadal jest jednym rekordem z jedną kwotą i kategorią (odbiorcą); kategoria produktu NIE dzieli kwoty, nie wchodzi do sald ani
>   limitów, tylko ROZBIJA słupek kategorii na wykresie wydatków. Podział transakcji według pozycji nadal NIE jest zrobiony. Powód osobnego słownika: wspólny
>   rozbijałby „Jedzenie” na „Jedzenie” i podkategorie o tej samej nazwie.
> - **Kategoryzacja = reguły, potem ML.NET** (jak przy transakcjach, `ProductCategorizer`). Reguły bazowe to ogólne słowa kluczowe (`ProductBaselineSeed`, bez marek);
>   reguły NAUCZONE powstają z wyboru użytkownika (`ProductRuleLearning`: pełne dopasowanie znormalizowanej nazwy, jedna na nazwę) i wygrywają z bazowymi.
>   Nazwa jest normalizowana bez gramatur i jednostek (`ProductNameNormalizer`), więc reguła z „Mleko 1 l” łapie „Mleko 500 ml”.
> - **Model ML (`ProductMlCategorizer`) jest w procesie, bez wersji i bloba:** uczy się z pozycji potwierdzonych PRZEZ UŻYTKOWNIKA (`CategoryConfirmed`) — kategoria z reguły
>   albo z modelu nie uczy modelu (inaczej powtarzałby własne pomyłki). Włącza się od `MinExamples` = 20 przykładów w co najmniej 2 kategoriach; do tego czasu działają same reguły.
>   Transformer żyje w pamięci procesu pod odciskiem zbioru, więc zmiana jednej kategorii uczy model od nowa przy następnym wgraniu paragonu. Podpowiedź modelu wchodzi
>   powyżej progu pewności z konfiguracji kategoryzacji i tylko wtedy, gdy model zna jakiś fragment nazwy (bramka jak w `MlCategorizer`). ⚠️ Przy wielu instancjach API
>   każda uczy własną kopię; przy skali osobistego trackera to nie boli, a osobna wersja w blobie byłaby przedwczesna.
> - **Rozbicie na dashboardzie zawsze sumuje się do słupka.** Transakcja bez paragonu z cenami idzie do „Bez paragonu”; pozycje przekraczające kwotę transakcji (rabat) są
>   skalowane w dół; różnica w drugą stronę (nieodczytana pozycja) idzie do „Bez kategorii”. Rozbicie liczy się w pamięci (`jsonb`), dwoma dodatkowymi zapytaniami na ekran.
> - ⚠️ **Rozjazd z makietą:** klik w słupek wykresu nadal otwiera listę transakcji (ustalenie z 2026-09-04), więc rozbicie nie rozwija się „w słupku”, tylko w OSOBNEJ liście
>   pod wykresem (kategorie z rozbiciem, szewron rozwija produkty). Makieta zakładała rozwijanie klikiem w kategorię.
> - **Nie ma jeszcze:** edycji kategorii na ekranie weryfikacji paragonu (tylko po przypięciu), ponownej kategoryzacji paragonów wgranych wcześniej (pozycje bez kategorii czekają
>   na wybór), filtra transakcji po kategorii produktu, widoku mobilnego rozwijanych produktów.

> **REWIZJA — 2026-10-15: paragony w polityce prywatności i dane paragonów przy usuwaniu** (`DeleteReceiptCommandHandler`, `OwnerDataService`, migracja
> `PurgeSoftDeletedReceipts`, `web/projects/landing/public/{polityka-prywatnosci,regulamin,usun-konto}.html`, `BetaAccessRequestService.ConsentVersion`):
> - **Powód:** landing i polityka obiecywały „bez wysyłania opisów transakcji do zewnętrznych usług” i „natychmiastowe, nieodwracalne skasowanie” konta, a paragony
>   (OCR w Microsoft Azure, plik w magazynie, produkty w bazie) tego nie spełniały. Przegląd kodu znalazł dwie realne luki, naprawione tu zamiast opisywania ich w polityce:
>   1. **Usunięcie paragonu było miękkie** (plik znikał, wiersz ze sprzedawcą, produktami i nazwą pliku zostawał na stałe — retencja sprząta tylko budżety). Teraz kasuje
>      wiersz fizycznie (`ExecuteDeleteAsync` omija `SoftDeleteInterceptor`); migracja jednorazowo kasuje stare wiersze z `DeletedAt` (nieodwracalna).
>   2. **Usunięcie konta (`OwnerDataService`) nie ruszało `Receipts`, `ProductRules` ani własnych `ProductCategories`** — po „skasowanym” koncie zostawały dane zakupów.
>      Teraz je kasuje (i przepisuje przy `ReassignAsync`); wspólnych kategorii i reguł (pusty `UserId`) nie rusza nigdy. Pliki znikają z kontenerem konta, jak dotąd.
> - **(Zamknięte kaskadą — patrz następna REWIZJA 2026-10-15 na końcu pliku.) Było otwarte, opisane w polityce zamiast naprawione:** usunięcie transakcji/budżetu NIE kasuje jej paragonów, a paragon bez istniejącej transakcji nie ma ekranu
>   (nie da się go usunąć w aplikacji). Do rozstrzygnięcia: kaskada przy usuwaniu transakcji albo ekran „Paragony”. Do tego czasu: na żądanie ręcznie, albo razem z kontem.
> - **Fakty w dokumentach sprawdzone:** Document Intelligence przetwarza dane w regionie zasobu (Germany West Central) i trzyma plik oraz wynik 24 godziny, potem usuwa
>   (dokumentacja Microsoft, strona „Data, privacy, and security for Document Intelligence”, aktualizacja 2026-07); baza paragonów jest na Neonie w us-east-2 (poza EOG),
>   pliki w Azure Blob w Poland Central. Kod nie woła „Delete Analyze Result”, więc dokument mówi tylko o 24 godzinach.
> - **Podstawy prawne dopisane, do potwierdzenia przez prawnika:** produkty z paragonów mogą ujawniać dane szczególnych kategorii (np. leki) — dokument powołuje się na wyraźną
>   zgodę przez dobrowolne wgranie (art. 9 ust. 2 lit. a RODO); to samo dotyczy opisów w wyciągach CSV, których dotąd nie opisywano tą podstawą.
> - **Wersja dokumentów 2026-10-29** (z datą obowiązywania 29.10.2026): polityka obiecuje powiadomić posiadaczy kont e-mailem z 14-dniowym wyprzedzeniem, więc data wypada
>   14 dni po dniu wdrożenia. `ConsentVersion` podbita razem z dokumentami; `ConsentVersionTests` pilnuje, żeby się nie rozjechały.

> **REWIZJA — 2026-10-15: usunięcie transakcji i budżetu kasuje jej paragony** (decyzja właściciela: kaskada zamiast ekranu „Paragony”; `Features/Receipts/Services/ReceiptCleaner.cs`,
> `BulkDeleteTransactionsCommandHandler`, `ResetBudgetCommandHandler`, `DeleteBudgetCommandHandler`, `BudgetPurger`, `ReceiptCascadeTests`;
> `web/projects/landing/public/{polityka-prywatnosci,regulamin,usun-konto}.html`, `BetaAccessRequestService.ConsentVersion`):
> - **Zamyka lukę z poprzedniej rewizji** („usunięcie transakcji NIE kasuje jej paragonów”, §17 i REWIZJA 2026-10-15 wyżej). Paragon bez istniejącej transakcji nie miał
>   żadnego ekranu, a wiersz niesie sprzedawcę, produkty i nazwę pliku — użytkownik nie mógł go usunąć. Rozważane: (a) kaskada, (b) ekran „Paragony” z nieprzypiętymi
>   (wymagałby makiety), (c) hybryda. Wybrana (a): paragon jest dowodem transakcji i bez niej traci sens; nic nie zostaje bez właściciela i bez nowego ekranu.
> - **Co kasuje** (zawsze plik z magazynu, potem wiersz, fizycznie — jak `DeleteReceiptCommandHandler`): usunięcie transakcji z listy (pojedyncze i masowe, `bulk-delete`),
>   reset budżetu, usunięcie budżetu oraz — jako siatka bezpieczeństwa — trwałe usunięcie budżetu w `BudgetPurger` (paragony po transakcjach skasowanych przed kaskadą
>   albo takie, których plik nie dał się usunąć). Purge woła `ReceiptCleaner` PRZED skasowaniem transakcji: potem kolumna `TransactionBusinessId` nie wskazywałaby już niczego.
> - ⚠️ **Przywrócenie budżetu NIE oddaje paragonów.** Usunięcie budżetu jest odwracalne przez okno retencji, ale paragony znikają od razu: zdjęcie paragonu to dana osobowa,
>   a „usunąłem” ma znaczyć to samo przy transakcji i przy budżecie. Dialog usuwania budżetu mówi o tym wprost; dialogi resetu i usuwania transakcji też.
> - **Kolejność w `ReceiptCleaner`:** pliki pierwsze, wiersze potem — niepowodzenie kasowania z magazynu zostawia wiersz, więc następna próba (albo purge) dokończy.
>   Kasowanie transakcji nie jest w jednej transakcji z magazynem blob (nie da się): przy awarii po usunięciu plików a przed stemplem transakcji zostaje transakcja bez paragonu,
>   co jest stanem poprawnym.
> - **Paragon w ogóle bez transakcji** (przerwane dodawanie) nadal nie ma ekranu; znika z kontem albo na żądanie. To już dużo mniejsza luka niż „każda usunięta transakcja”.
> - **Wersja dokumentów zostaje 2026-10-29** (obowiązuje od 29.10.2026, potwierdzone przez właściciela: 15.10 + 14 dni powiadomienia). Ten PR zmienia tylko treść punktu o retencji
>   paragonów w wersji z poprzedniej rewizji; `ConsentVersion` i `ConsentVersionTests` bez zmian względem niej.
