# Wyszukiwacz: scrapery w C#, zapisane wyszukiwania i funkcje z lzx.pl

Data: 2026-12-29. Status: **zmieniony po Twoich uwagach, do ponownej akceptacji**.

Oznaczenia: **[Ty]** to Twoja decyzja z rozmowy, **[Propozycja]** to mój wybór, który możesz zmienić.

## 1. Po co

**[Ty]** Aplikacja ma mieć funkcje takie jak lzx.pl i lepszy wygląd, a skrypty Pythona mają zniknąć na rzecz C#.

Projekt ma dwie części. **Część A** to fundament: baza, scrapery i zapisane wyszukiwania. Naprawia też błędy, które psują powiadomienia już dziś. **Część B** to funkcje, które na nim stoją: nowa szata graficzna, monitoring z linku, godziny działania, alert o cenie, ulubione, push, RSS i limity planów. Obie są w planie.

**[Ty]** Na razie aplikacji używasz sam, więc stare dane i alerty z Pi nie są przenoszone. Nowy serwer startuje z pustą bazą.

**[Ty]** Docelowo aplikacja będzie dostępna publicznie, dla obcych ludzi. Dlatego żadnych zabezpieczeń nie odpuszczamy, a przed wystawieniem jej w internecie muszą być zamknięte znane luki: dostęp do cudzych kont przez `userId` w API oraz `CONFIG_KEY` zapisany w `DEPLOY_RASPBERRY.md`.

## 2. Co jest dziś nie tak

| Problem | Gdzie | Skutek |
|---|---|---|
| Oferta znana już bazie jest pomijana dla wszystkich | `offer_exists` w skryptach | drugi użytkownik nie dostaje o niej powiadomienia |
| Wynik to „wszystko z platformy od startu skryptu” | `PythonScriptService`, `GetNewOffersByPlatformAsync` | równoległe wyszukiwania mieszają oferty |
| Alerty istnieją tylko jako joby Hangfire | `NotificationJob` | brak edycji, pauzy i statystyk |
| `*/N` w cronie dla N > 59 | `GetCronExpression` | alert „co 90 min” działa co godzinę |
| Filtry w powiadomieniach idą po polsku („benzyna”) bez tłumaczenia na wartości portalu | `NotificationJob.BuildExtraArgs` | inne filtry niż w wyszukiwarce; dla OLX paliwo i skrzynia są pomijane |
| `EnsureCreated()` zamiast migracji | `Program.cs` | nowe tabele nie powstaną w istniejącej bazie |
| `userId` brany z adresu lub treści zapytania | `NotificationsController` | zalogowany użytkownik może czytać i kasować cudze alerty |
| Selektor `CardsList` już nie istnieje na stronie | `otodom_scrapper.py` | Otodom nie zwraca żadnych ofert |
| API ignoruje `page` i `perPage`, więc skrypt pobiera w kółko te same 10 ofert | `justjoinit_scrapper.py` | w teście 10 ofert zamiast 229 |
| Selektor tytułu nie pasuje do części ofert | `pracuj_scrapper.py` | w teście 16 z 50 ofert Pracuj nie miało tytułu i zostałoby pominiętych |

## 3. Cele

1. Każde wyszukiwanie samo pamięta, które oferty już pokazało. Dwaj użytkownicy z tym samym wyszukiwaniem dostają te same oferty.
2. Alerty są w bazie i mają nazwę, harmonogram, stan włączony/wyłączony i statystyki.
3. Wszystkie portale działają w C#, a aplikacja nie uruchamia już Pythona. Wyjątkiem jest eBay (rozdział 4).
4. Nowy serwer startuje z pustą bazą, w której są portale, kanały i plany.
5. Zmiany ceny są zapisywane dla wszystkich portali.
6. Działają funkcje z części B (rozdział 10).

**Czego nie wolno zrobić:** skasować ani zmienić bazy na Pi, utworzyć `scripts/apartment/nieruchomosci_online_scrapper.py`.

## 4. Rozważone podejścia

| Podejście | Za | Przeciw |
|---|---|---|
| **A. C# + AngleSharp + pakiet NuGet CurlImpersonate dla portali blokujących zwykły `HttpClient`** (C# wybrane **[Ty]**, sposób pobierania **[Propozycja]**) | jeden język, zapis do bazy w jednym miejscu, brak procesu na każde sprawdzenie | wymaga .NET 10 i systemu 64-bitowego; pakiet jest młody (1.0.0) |
| A2. To samo, ale uruchamiany jest osobny program curl-impersonate | działa też na 32-bitowym Pi | dodatkowy program do wgrania i pilnowania |
| B. Python zwraca JSON, C# zapisuje | mało pracy | zostają dwa języki |
| C. Oficjalne API lub gotowe usługi | stabilne | OLX nie pozwala czytać cudzych ofert, Allegro wymaga weryfikacji, Apify ok. 100 USD miesięcznie za jedno częste wyszukiwanie |

**Dowód, że A działa** (test 2026-12-29, Windows, łącze domowe, 3 próby na portal):

| Portal | Zwykły `HttpClient` | CurlImpersonate | Uwagi |
|---|---|---|---|
| OLX | 3/3, 51 ofert | 3/3 | |
| OLX nieruchomości | 3/3, 52 | 3/3 | |
| OLX ciągniki | 3/3, 51 | 3/3 | |
| Otomoto | 3/3, 32 | 3/3 | |
| Otomoto rolnicze | 3/3, 32 | 3/3 | |
| Autoscout24 | 3/3, 20 | 3/3 | dane z `__NEXT_DATA__` |
| Gratka | 3/3, 32 | 3/3 | |
| Sprzedajemy | 3/3, 30 | 3/3 | |
| Sprzedajemy ciągniki | 3/3, 30 | 3/3 | |
| Autocentrum | 3/3, 29 | 3/3 | |
| Samochody.pl | 3/3, 30 | 3/3 | |
| Otodom | strona 3/3 | strona 3/3 | 36 ofert w `__NEXT_DATA__` (sprawdzone na jednej stronie); selektory ze skryptu są nieaktualne |
| Amazon | 3/3, 60 | 2/3, raz HTTP 503 | |
| JustJoinIT | 3/3 | 3/3 | API; 100 ofert naraz po zmianie parametrów |
| NoFluffJobs | 3/3, 20 | 3/3 | |
| BulldogJob | 3/3, 24 | 3/3 | |
| SolidJobs | 3/3, 17 pasujących | 3/3 | mapa strony i osobna strona każdej oferty |
| Pracuj | **0/3, HTTP 403** | 3/3, 50 | |
| theprotocol.it | **0/3, HTTP 403** | 3/3, 50 | |
| **eBay** | **0/3, HTTP 403** | **1 udana próba na 14**, różne profile | niestabilny |

Test sprawdzał pobranie strony i to, że z kart da się odczytać tytuł, link i cenę. Nie sprawdzał filtrów ani pozostałych pól; to robią testy parserów z planu.

**[Ty]** eBay na razie wyłączamy: wyszukiwarka pokaże „eBay jest chwilowo niedostępny”. Zostawienie go w Pythonie nic nie da, bo zapytanie z tymi samymi nagłówkami co w skrypcie też dostaje 403.

Oficjalne API eBay (Browse API, sprawdzone 2026-12-29) obsługuje Polskę (`EBAY_PL`), ale nie da się go włączyć od ręki:

- Według [wymagań eBay](https://developer.ebay.com/api-docs/buy/static/buy-requirements.html) produkcja jest dla partnerów: konto eBay Partner Network, wniosek, decyzja do 10 dni roboczych, umowa. Zgoda nie jest gwarantowana. Bez wniosku dostępny jest tylko sandbox. Na forum eBay są sprzeczne informacje, czy samo wyszukiwanie też wymaga zgody.
- Licencja, według wyników wyszukiwania i cytatów z forum: ofert eBay nie wolno mieszać z ofertami innych serwisów (muszą być wizualnie oddzielone), a kopie danych trzeba usuwać, gdy nie są już potrzebne. Historia ceny, ulubione i wspólne powiadomienia mogą tego nie spełniać.
- Nie potwierdzono: dziennego limitu (wpis z forum z 2024 r. podaje 5000 zapytań), kosztu i pełnej treści licencji.

Jeśli eBay da zgodę, powstanie `EbayScraper` na API w osobnym zadaniu. Reszta projektu się nie zmienia.

Nie sprawdzono: serwera w Hostingerze (Linux, adres IP centrum danych), częstych zapytań.

## 5. Hosting

**[Ty]** Docelowo Cloudflare albo Hostinger, nie Raspberry Pi.

**[Propozycja]** Oba naraz, w różnych rolach:

- **Hostinger VPS** (Ubuntu 64-bit) uruchamia aplikację: API, Blazor Server, PostgreSQL i Hangfire. Python nie jest potrzebny.
- **Cloudflare** stoi przed nim: domena, DNS, HTTPS i ochrona. Jego proxy obsługuje WebSockety, których wymaga Blazor Server.

Odrzucone:

- **Zwykły hosting Hostingera (shared):** aplikacje ASP.NET Core Hostinger kieruje na VPS.
- **Całość w Cloudflare:** dysk kontenera jest domyślnie nietrwały, więc PostgreSQL musiałby być gdzie indziej, a stale działające Hangfire i Blazor Server słabo pasują do modelu usypianych kontenerów.

**Warunek wstępny, przed kodowaniem scraperów:** test pobierania wszystkich portali z tego VPS. Portale często traktują adresy centrów danych ostrzej niż domowe, a dotychczasowy test był z domowego łącza.

Jeśli portale zablokują VPS, wracam do Ciebie z wyborem: inny dostawca, płatne proxy albo pobieranie ofert na Pi w domu. Reszta projektu się nie zmienia.

## 6. Baza danych

### Nowe tabele

```text
saved_searches
  id, user_id (FK, kasowane z użytkownikiem)
  name, category, phrase, additional_phrase
  filters            jsonb
  max_results        int            ile ofert najwyżej w jednym powiadomieniu
  interval_min       int null       dokładnie jedno z pary interval_min / daily_at
  daily_at           time null      czas Europe/Warsaw
  notify_email, notify_discord, notify_sms, notify_inapp   bool
  enabled            bool
  next_run_at, last_run_at, last_found_at   timestamptz
  found_count        int
  created_at, updated_at

saved_search_platforms
  saved_search_id + platform_id     klucz główny
  last_run_at, last_status, last_error

saved_search_offers
  saved_search_id + offer_id        klucz główny
  first_seen_at

offer_price_history
  id, offer_id (FK), price, currency, seen_at
```

Indeksy: `saved_searches(next_run_at) WHERE enabled`, `saved_searches(user_id)`, `offer_price_history(offer_id, seen_at)`.

### Zmiana w `offers`

- Kolumna `url_hash`, liczona przez bazę jako `md5(url)`, i unikalny indeks `(platform_id, url_hash)`. Hash, bo długie adresy mogą nie zmieścić się w zwykłym indeksie. Baza liczy go sama.
- Kolumna `last_seen_at` z wartością domyślną w bazie.

**[Propozycja]** `offer_history` i `background_jobs` wyglądają na nieużywane, ale ich nie kasuję. `user_notification_configs` zostaje, bo korzysta z niej obecny formularz.

Kolumny dla funkcji z części B dochodzą osobnymi migracjami, razem z funkcją.

### Czysty start

1. Migracja `InitialCreate` tworzy cały schemat, a `Migrate()` zastępuje `EnsureCreated()`.
2. Dane startowe: portale, kanały powiadomień i plany (free, premium, pro).
3. Jeśli aplikacja trafi na starą bazę bez historii migracji, zatrzymuje się z komunikatem, żeby wskazać nową. Niczego sama nie kasuje.

## 7. Pobieranie ofert

```csharp
public interface IListingSource
{
    bool Supports(string platform);
    Task<FetchResult> FetchAsync(string platform, SearchQuery query, CancellationToken ct);
}

public record FetchResult(FetchStatus Status, IReadOnlyList<int> OfferIds, string? Error);
public enum FetchStatus { Ok, Empty, Blocked, LayoutChanged, Failed }
```

Kod wszystkich portali leży w API, po jednym pliku na portal: `src/WyszukiwaczNet.Api/Scraping/Portals/`. Zapisane strony do testów: `tests/WyszukiwaczNet.Api.Tests/Fixtures/`. Przepisane skrypty znikają z `scripts/`, gdy nic ich już nie używa.

`FetchResult` zawiera **wszystkie** oferty ze strony, także znane bazie. O tym, co jest nowe, decyduje dopiero wyszukiwanie.

### Zasady

- `IPageFetcher` ma dwie implementacje: `HttpClient` (domyślna) i CurlImpersonate (Pracuj, theprotocol.it). Którego użyć, mówi scraper portalu.
- Limit czasu 30 s, jedna ponowna próba przy błędzie sieci lub 5xx.
- Błąd załadowania biblioteki to `Failed` z czytelnym opisem w logu, a nie „brak ofert”.
- Przy 403 lub 429: status `Blocked`, bez ponawiania, przerwa 15 min dla tego portalu.
- Jedno zapytanie naraz do jednego serwisu, co najmniej 2 s odstępu. Trzy portale OLX, dwa Otomoto i dwa Sprzedajemy liczą się jako jeden serwis.
- Identyczne zapytania są pobierane raz i trzymane 60 s. To ważne, bo strona OLX ma ok. 4,3 MB po rozpakowaniu.
- Brak kart ofert bez komunikatu „brak wyników” to `LayoutChanged`, nie `Empty`. Dzięki temu zmiana strony portalu nie udaje braku ofert.
- Parser to czysta funkcja HTML → lista ofert, bez sieci i bazy.
- OLX: usunąć `<style>` przed czytaniem ceny, usunąć parametry śledzące z linku.
- Pracuj: host `it.pracuj.pl`. Oferty z wieloma lokalizacjami (16 z 50 w teście) nie mają linku w HTML. Ich adres jest w danych JSON strony (`__NEXT_DATA__`). Zachować obecne odrzucanie ofert bez frazy w tytule lub technologiach.
- **[Ty]** OLX nigdy nie mówi „brak wyników”: dla przypadkowego ciągu liter pokazał 70 niezwiązanych ogłoszeń. Dlatego odrzucamy ogłoszenia, których tytuł nie zawiera żadnego słowa z frazy (z tolerancją na odmianę). Bez tego alert na rzadką frazę wysyłałby śmieci.
- Otodom i Autoscout24: dane z `__NEXT_DATA__`, bo nazwy klas i atrybutów HTML często się zmieniają.
- SolidJobs: strony ofert są pobierane tylko dla ofert nieznanych bazie, najwyżej 10 na jedno sprawdzenie. Reszta dochodzi przy następnym.
- `OfferStore` dodaje ofertę albo odświeża istniejącą. Pierwsza cena i każda jej zmiana trafia do `offer_price_history`.

### Co zostaje w `scripts/`

Skrypty Allegro, AliExpress, Pepper i Carrot piszą do starych tabel spoza obecnego modelu i aplikacja ich nie uruchamia. **[Ty]** Na razie zostają, razem z `scripts/config/` i `requirements.txt`, których potrzebują. Na serwer ich nie wgrywamy. `NieruchomosciOnline` i `Brzozowiak` znikają z formularza powiadomień, bo nigdy nie miały działającego skryptu.

### Filtry

Jeden typ `SearchFilters` z wartościami, które wysyła już wyszukiwarka (`petrol`, `diesel`, `manual`...). Tłumaczenie na wartości portalu jest w jednym miejscu i zastępuje dwie kopie: w `DataController` i `NotificationJob`. Polskie wartości z formularza powiadomień („benzyna”) są zamieniane na te same nazwy.

## 8. Uruchamianie wyszukiwań

1. Hangfire co minutę uruchamia `SearchDispatcher`. Bierze włączone wyszukiwania z `next_run_at <= teraz`, ustawia następny termin i zleca `SavedSearchRunner`.
2. Runner pobiera każdą platformę. Błąd jednej nie zatrzymuje reszty.
3. Dopisuje oferty do `saved_search_offers`. Te, których tam nie było, są nowe.
4. Wysyła jedno zbiorcze powiadomienie z najwyżej `max_results` ofertami i dodaje je do listy w aplikacji. Nadmiar jest zapisany jako widziany.
5. Aktualizuje statystyki i status platform.

Zasady:

- **Pierwsze sprawdzenie** nowego alertu wysyła oferty jak dziś.
- To samo wyszukiwanie nie działa dwa razy równocześnie.
- Po przestoju serwera zaległe terminy to jedno sprawdzenie, nie seria.
- Interwał: 1–1440 min. Ograniczenia z planów: rozdział 10.
- Nieudana wysyłka e-maila lub Discorda nie blokuje wpisu w aplikacji. Jest zapisywana w logu.

## 9. API i frontend

| Metoda | Adres | Działanie |
|---|---|---|
| GET | `/api/searches` | moje wyszukiwania ze statystykami |
| POST | `/api/searches` | nowe |
| PUT | `/api/searches/{id}` | edycja |
| PATCH | `/api/searches/{id}/enabled` | pauza i wznowienie |
| DELETE | `/api/searches/{id}` | usunięcie |

- Użytkownik zawsze z tokenu. Cudze `id` zwraca 404.
- Stare adresy `cronJob`, `jobsForUser`, `deleteJobsForUser` i `job/{id}` znikają razem ze zmianą frontendu.
- **[Propozycja]** `notifications/email`, `sms` i `discord` też znikają. Dziś każdy zalogowany może przez nie wysłać dowolną wiadomość na dowolny adres. Woła je tylko `NotificationServiceClient`, którego żadna strona nie używa, więc ta klasa też znika.
- `Notification.razor` dostaje nowe adresy, interwał do 1440 min i nic więcej. Edycja i pauza w interfejsie powstaną od razu w nowej szacie (rozdział 10).
- `/api/data/getData` zachowuje format odpowiedzi.

**Widoczna zmiana:** wyszukiwarka pokaże wszystkie znalezione oferty (do limitu), a nie tylko te, których nie było w bazie. Dziś powtórzenie wyszukiwania często daje pusty grid.

## 10. Część B: funkcje

**[Ty]** Funkcje z pierwszej tabeli są w planie. Szczegóły zachowania to **[Propozycja]**.

| Funkcja | Jak działa |
|---|---|
| **Nowa szata** | Najpierw rozmowa o wyglądzie i makiety, osobny dokument i Twoja akceptacja. Dopiero potem kod. Ekrany pozostałych funkcji powstają od razu w nowej szacie. |
| **Monitoring z linku** | Wklejasz adres wyników z filtrami ustawionymi na portalu. Aplikacja rozpoznaje portal i używa tego samego parsera. Przyjmuje tylko `https` i adresy z listy obsługiwanych portali, także po przekierowaniu, żeby nikt nie kazał serwerowi otwierać dowolnych stron. SolidJobs jest wyłączony, bo korzysta z mapy strony. |
| **Godziny działania** | Pola od–do w czasie Europe/Warsaw, także przez północ (22:00–6:00). Poza godzinami portale nie są sprawdzane. Pierwsze sprawdzenie po przerwie zbiera to, co jest wtedy na stronie wyników. |
| **Alert o zmianie ceny** | Przełącznik w wyszukiwaniu: wyłączony, tylko spadek albo każda zmiana. Porównuje z ceną, którą dane wyszukiwanie widziało ostatnio. **Ograniczenie:** widzi zmianę tylko wtedy, gdy oferta nadal jest na sprawdzanej stronie wyników. |
| **Ulubione** | Gwiazdka przy ofercie, lista ulubionych z historią ceny i własną notatką. Zostają, nawet gdy ogłoszenie zniknie z portalu. |
| **Push** | Powiadomienia przeglądarki na komputerze i telefonie. Na iPhonie działają dopiero po dodaniu strony do ekranu początkowego. |
| **RSS** | Osobny tajny adres dla każdego wyszukiwania, z możliwością wygenerowania nowego. Kto zna adres, widzi oferty, ale nie konto. |
| **Limity planów** | Egzekwuje limity, które już są w `PlanLimits`: free 1 alert, 2 portale, co 360 min; premium co 15 min; pro co 5 min, bez limitu alertów i portali. Po obniżeniu planu nadmiarowe alerty są wstrzymywane, nie kasowane. Konto administratora nie ma limitów. |

### Dopisane po pełnym przeglądzie lzx.pl (2026-12-29)

Obejrzane: ekrany konta demo, logowanie, rejestracja, reset hasła, FAQ, regulamin i artykuły. Tych rzeczy brakowało w projekcie. Wszystkie to **[Propozycja]**.

| Funkcja | Jak działa |
|---|---|
| **Podgląd linku** | Przycisk „Sprawdź” przy wklejonym adresie pokazuje rozpoznany portal i pierwsze oferty przed zapisaniem. |
| **Lista znalezionych ofert** | Jedna lista z wszystkich wyszukiwań: szukanie po tytule, filtr po wyszukiwaniu i portalu, strony po 10/20/50/100. |
| **Archiwum** | Przeniesienie oferty do archiwum i z powrotem, widok: nowe, archiwalne, wszystkie. Dotyczy tylko danego użytkownika. |
| **Ustawienia kanałów** | Dla całego konta: włącz/wyłącz każdy kanał i godziny, w których wolno mu wysyłać. Oferty znalezione poza godzinami są od razu na liście w aplikacji, a wiadomość przychodzi zbiorczo po otwarciu okna. |
| **Usunięcie konta** | Po podaniu hasła. Kasuje konto, wyszukiwania, ulubione i powiadomienia, a płatną subskrypcję anuluje wcześniej w Stripe. |
| **Logowanie przez Google** | lzx.pl ma też Facebooka i Apple; proponuję zacząć od Google. |
| **Historia płatności** | Odnośnik do portalu klienta Stripe z płatnościami i fakturami. |
| **Strony publiczne** | Obsługiwane portale, FAQ, regulamin i polityka prywatności oraz zgoda na regulamin przy rejestracji. Treść prawną dostarczasz Ty. |
| **Konto demo** | Podgląd aplikacji bez rejestracji, tylko do odczytu. |
| **Kolejne portale** | Lista lzx.pl ma ponad 100 serwisów. Pierwsza partia to te popularne u nich: Allegro Lokalnie, Vinted, Lento, Autoplac, Ovoko, Mobile.de, Morizon, Domiporta, Adresowo, Kleinanzeigen. Żaden nie był jeszcze testowany. |

**Świadomie inaczej niż lzx.pl** (możesz zmienić):

- **Rozliczanie:** lzx.pl sprzedaje sprawdzenia (pakiety 1000–50 000 oraz abonamenty 100–10 000 dziennie) i daje pierwszy miesiąc za darmo. Tu zostają plany free, premium i pro, bez pakietów i bez okresu próbnego.
- **Interwał:** lzx.pl schodzi do 2 min. Tu najkrótszy w planie pro to 5 min.
- **Aplikacja mobilna:** zamiast osobnej w Google Play i App Store jest push w przeglądarce telefonu.
- **Allegro:** pominięte. Oficjalne API wymaga weryfikacji, a regulamin lzx.pl dopuszcza monitoring Allegro tylko dla sprzedających.
- **Blog i czat z obsługą:** pominięte.

Jeden stary artykuł lzx.pl wspomina o historii VIN i porównywarce pojazdów. W koncie demo ich nie ma, więc nie są w planie.

**Kolejność:** szata, monitoring z linku, godziny i alert o cenie, lista ofert z ulubionymi i archiwum, push i ustawienia kanałów, RSS, limity, konto i strony publiczne, kolejne portale.

## 11. Testy

Projekt nie ma dziś testów. Powstaje `tests/WyszukiwaczNet.Api.Tests` (xUnit):

- parser każdego portalu na zapisanej stronie, także: brak wyników, strona blokady, zmieniony układ,
- `OfferStore`: nowa oferta, ta sama oferta, zmiana ceny,
- dwa wyszukiwania dwóch użytkowników dostają tę samą ofertę,
- wyliczanie następnego terminu, w tym 90 min i zmiana czasu,
- funkcje z części B, w tym odrzucanie obcych adresów w monitoringu z linku,
- cudze wyszukiwanie zwraca 404,
- migracja na pustej bazie i odmowa startu na starej.

Testy bazy używają prawdziwego PostgreSQL, nie bazy w pamięci.

## 12. Wdrożenie na VPS

1. Ubuntu 64-bit, osobny użytkownik dla aplikacji, runtime ASP.NET Core 10, PostgreSQL, nginx.
2. Zapora: z internetu dostępne tylko SSH oraz 80/443. PostgreSQL i port API nie są wystawione.
3. Domena w Cloudflare, tryb SSL „Full (strict)”, certyfikat także na serwerze.
4. Aplikacje działają jako usługi systemd. Sekrety są poza repozytorium, z nowym `CONFIG_KEY`.
5. Pusta baza na VPS, start backendu (tworzy schemat i dane startowe), potem frontendu. Zakładasz nowe konto.
6. Sprawdzenie: logi migracji, jedno wyszukiwanie w każdej kategorii, jeden alert, płatność testowa Stripe.
7. Codzienna kopia bazy trzymana poza VPS.

**Zmiana w kodzie:** API i frontend muszą rozpoznawać nagłówki proxy (`UseForwardedHeaders`, tylko od zaufanego proxy). Dziś tego nie robią, więc za nginx i Cloudflare widziałyby zły adres użytkownika i protokół, a `UseHttpsRedirection` mógłby zapętlić przekierowania.

**Powrót:** Pi zostaje nietknięte z oryginalną bazą i starą wersją. Wystarczy uruchomić tam usługi. Dopóki działają oba, powiadomienia mogą przychodzić podwójnie.

Powstanie nowa instrukcja wdrożenia na VPS.

## 13. Kolejność prac

**Część A**

1. .NET 10 we wszystkich projektach i projekt testowy.
2. Test wszystkich portali z VPS.
3. Migracje EF i nowe tabele.
4. `OfferStore` i wspólne filtry.
5. Scrapery: najpierw OLX i Pracuj, potem motoryzacja i ciągniki, potem nieruchomości, praca i Amazon.
6. Wyszukiwarka przechodzi na C#.
7. Dispatcher, runner, API, podłączenie `Notification.razor`, usunięcie przepisanych skryptów Pythona.

**Część B** w kolejności z rozdziału 10, na końcu wdrożenie.

Jeśli chcesz mieć aplikację na serwerze wcześniej, wdrożenie można zrobić zaraz po części A.

## 14. Gotowe, gdy

- Dwa konta z tym samym alertem dostają tę samą nową ofertę.
- Alert „co 90 min” działa co 90 minut.
- Każdy portal poza eBayem zwraca oferty bez Pythona, także na VPS.
- W `scripts/` zostały tylko Allegro, AliExpress, Pepper, Carrot, `config/` i `requirements.txt`.
- Każda funkcja z rozdziału 10 działa w przeglądarce, w nowej szacie.

## 15. Ryzyka

- Portale mogą zablokować adres IP przy częstym sprawdzaniu, a scraping może łamać ich regulaminy. Przerwy i limity zmniejszają pierwsze ryzyko, drugie zostaje po Twojej stronie.
- CurlImpersonate może przestać być rozwijany albo Pracuj i theprotocol.it mogą zmienić zabezpieczenia. Dlatego jest za `IPageFetcher`.
- Adres IP serwera w centrum danych może być blokowany przez portale. Dlatego test z rozdziału 5 jest pierwszy.

## 16. Zostaje dla wykonawcy

Nazwy klas pomocniczych, podział na pliki, sposób uruchamiania PostgreSQL w testach, dokładne teksty logów.
