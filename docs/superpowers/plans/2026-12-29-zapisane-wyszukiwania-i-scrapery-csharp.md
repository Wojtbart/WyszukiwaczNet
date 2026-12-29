# Zapisane wyszukiwania i scrapery w C#: plan wykonania

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Wszystkie portale w C# zamiast w Pythonie, alerty zapisane w bazie, a na nich funkcje z lzx.pl i nowa szata graficzna.

**Architecture:** Wyszukiwarka i alerty korzystają z jednego interfejsu `IListingSource`, za którym stoi jeden scraper na portal. Hangfire co minutę uruchamia dispatcher, który zleca wyszukiwania z tabeli `saved_searches`. Schemat bazy przechodzi na migracje EF.

**Tech Stack:** .NET 10, EF Core 10 + Npgsql, Hangfire 1.8, AngleSharp, CurlImpersonate.Http 1.0.0, xUnit, PostgreSQL, Blazor Server + Radzen.

**Spec:** [projekt](../specs/2026-12-29-zapisane-wyszukiwania-i-scrapery-csharp-design.md)

## Global Constraints

- **Nigdy nie uruchamiać `git` ani `gh`.** Commity robi użytkownik. Każde zadanie kończy się „Punktem commita”: podać listę zmienionych plików i proponowany opis.
- Pytać użytkownika o zgodę przed każdym poleceniem w terminalu.
- Odpowiedzi i komunikaty dla użytkownika po polsku, z polskimi znakami.
- Nie tworzyć `scripts/apartment/nieruchomosci_online_scrapper.py`.
- Nie łączyć się z bazą na Pi ani jej nie zmieniać. Testy tworzą własne bazy `wyszukiwacz_test_<guid>` i tylko takie usuwają.
- Nie wypisywać ani nie zapisywać w repo sekretów (`CONFIG_KEY`, hasła do bazy).
- Wszystkie daty w bazie w UTC; harmonogram dzienny w strefie `Europe/Warsaw`.
- Interwał alertu: 1–1440 min. Limit czasu strony: 30 s.
- Serwis (host bez `www.`; `olx.pl`, `otomoto.pl` i `sprzedajemy.pl` są wspólne dla kilku portali): jedno zapytanie naraz, min. 2 s odstępu, pamięć podręczna strony 60 s, przerwa 15 min po 403 lub 429.
- Wygląd stron bez zmian do zadania 12. Ekrany z zadań 13–18, 20 i 21 powstają według dokumentu wyglądu z zadania 12.
- Nowe pola w bazie z części B: osobna migracja w zadaniu, które ich używa.

## Review Focus

1. Fraza ze znakami specjalnymi (`c#`, `.net`, `c++`, `łódź`): poprawny adres, a nie ucięty po `#`. Test w zadaniu 5.
2. To samo ogłoszenie dwa razy na stronie (promowane i zwykłe): jedna oferta. Test w zadaniu 4.
3. Tekst dłuższy niż kolumna albo absurdalna cena: oferta zapisana z przycięciem lub bez ceny, reszta strony nie przepada. Test w zadaniu 4.
4. E-mail lub Discord nie działa: oferty i tak są w aplikacji, a pozostałe kanały dostają wiadomość. Test w zadaniu 9.
5. Wklejony link prowadzi poza portal (adres wewnętrzny, `olx.pl.zlo.pl`, przekierowanie): serwer go nie otwiera. Test w zadaniu 13.

## Struktura plików

Wszystko w `src/WyszukiwaczNet.Api/`, jeśli nie podano inaczej.

| Plik | Odpowiedzialność |
|---|---|
| `Data/DatabaseInitializer.cs` | migracje, dane startowe, odmowa startu na starej bazie |
| `Data/Migrations/*` | migracje |
| `Entities/SavedSearchEntities.cs` | nowe encje |
| `Scraping/PlatformCatalog.cs` | jedyna lista portali: nazwa, typ, kategoria |
| `Scraping/SearchFilters.cs` | filtry, normalizacja polskich wartości |
| `Scraping/PhraseValidator.cs` | dozwolone frazy |
| `Scraping/IListingSource.cs` | interfejs i `FetchResult` |
| `Scraping/OfferStore.cs` | zapis ofert i historii cen |
| `Scraping/PageFetchers.cs`, `PortalGate.cs` | pobieranie stron i ograniczenia ruchu |
| `Scraping/Portals/*Scraper.cs` | adres i parser, jeden plik na portal |
| `Scraping/ListingSource.cs` | spięcie w całość |
| `Searches/SearchSchedule.cs` | następny termin |
| `Searches/SavedSearchRunner.cs`, `SearchDispatcher.cs`, `SearchNotifier.cs` | uruchamianie i powiadomienia |
| `Searches/SavedSearchService.cs`, `Controllers/SearchesController.cs` | API |
| `Searches/PortalLink.cs`, `Controllers/FeedController.cs`, `FavoritesController.cs`, `PushController.cs` | część B |
| `tests/WyszukiwaczNet.Api.Tests/` | testy; zapisane strony w `Fixtures/` |
| `tools/PortalProbe/` | test portali z VPS |

---

## Część A: fundament

### Task 1: .NET 10 i projekt testowy

**Files:**
- Modify: `src/WyszukiwaczNet.Api/WyszukiwaczNet.Api.csproj`, `frontend/WyszukiwaczApp/WyszukiwaczApp.csproj`, `frontend/WyszukiwaczAppDTO/WyszukiwaczAppDTO.csproj`, `frontend/WyszukiwaczAppOther/WyszukiwaczAppOther.csproj`, `WyszukiwaczNet.sln`
- Create: `tests/WyszukiwaczNet.Api.Tests/WyszukiwaczNet.Api.Tests.csproj`, `tests/WyszukiwaczNet.Api.Tests/TestDatabase.cs`

**Interfaces:**
- Produces: `TestDatabase : IAsyncLifetime` z `string ConnectionString` i `ApplicationDbContext CreateContext()`. Czyta zmienną środowiskową `TEST_DB` (połączenie do lokalnego PostgreSQL z prawem tworzenia baz), tworzy pustą bazę `wyszukiwacz_test_<guid>` i usuwa ją na końcu. Bez `TEST_DB` rzuca wyjątek z instrukcją po polsku, nie pomija testów.

- [ ] **Step 1:** Zmień `TargetFramework` na `net10.0` w czterech projektach. Podnieś do najnowszego `10.0.x`: `Microsoft.AspNetCore.Authentication.JwtBearer`, `Microsoft.EntityFrameworkCore.Design`, `Npgsql.EntityFrameworkCore.PostgreSQL`, `Microsoft.AspNetCore.Components.WebAssembly`. Innych pakietów nie ruszaj. `tools/ConfigTool` zostaje na net8.0.
- [ ] **Step 2:** Utwórz projekt testowy xUnit (net10.0) z referencją do API i dodaj go do `WyszukiwaczNet.sln`.
- [ ] **Step 3:** Napisz `TestDatabase` i test:

```csharp
[Fact]
public async Task Test_database_accepts_connections()
{
    await using var db = _database.CreateContext();
    Assert.True(await db.Database.CanConnectAsync());
}
```

- [ ] **Step 4:** Poproś użytkownika, żeby sam ustawił `TEST_DB` w swoim terminalu lub zmiennych systemowych (hasła nie wpisuje się w czacie).
- [ ] **Step 5:** `dotnet build WyszukiwaczNet.sln --no-incremental` i `dotnet build frontend/WyszukiwaczApp --no-incremental`. Oczekiwane: 0 błędów, bez nowych ostrzeżeń względem stanu sprzed zmiany.
- [ ] **Step 6:** `dotnet test tests/WyszukiwaczNet.Api.Tests`. Oczekiwane: PASS.
- [ ] **Step 7:** Uruchom API i frontend. Sprawdź logowanie, jedno wyszukiwanie w `/cars` i start Hangfire (zgodność `Hangfire.PostgreSql` 1.21.1 z nowym Npgsql).
- [ ] **Step 8: Punkt commita:** `chore: przejście na .NET 10 i projekt testowy`

---

### Task 2: Test portali z VPS (bramka)

Zadania 3–4 nie zależą od wyniku. Jeśli VPS nie jest jeszcze kupiony, można robić dalsze zadania lokalnie, ale wdrożenie (19) czeka na dobry wynik.

**Files:**
- Create: `tools/PortalProbe/PortalProbe.csproj`, `tools/PortalProbe/Program.cs`

- [ ] **Step 1:** Program konsolowy net10.0 (AngleSharp, CurlImpersonate.Http 1.0.0), 5 rund. Różne serwisy równolegle, w obrębie serwisu po kolei co 2 s. Pracuj i theprotocol.it przez `CurlHandler` z `BrowserProfile.Chrome142` (`using CurlImpersonate.Enums`), reszta przez `HttpClient`. Nagłówki: `User-Agent` Chrome 142 na Windows, `Accept-Language: pl-PL`. Adresy i karty:

| Portal | Adres | Karta |
|---|---|---|
| olx | `https://www.olx.pl/oferty/q-rower/` | `div[data-cy='l-card']` |
| olxnieruchomosci | `https://www.olx.pl/nieruchomosci/krakow/` | jak wyżej |
| olxciagniki | `https://www.olx.pl/rolnictwo/ciagniki/q-ursus/` | jak wyżej |
| otomoto | `https://www.otomoto.pl/osobowe/bmw/` | `article[data-orientation='horizontal']` |
| otomotorolnicze | `https://www.otomoto.pl/maszyny-rolnicze/ursus` | jak wyżej |
| autoscout | `https://www.autoscout24.pl/lst/bmw` | tablica obiektów z `url` od `/oferta/` w `__NEXT_DATA__` |
| gratka | `https://motogratka.pl/motoryzacja/osobowe/bmw?sort=newest` | `div.listing__content div.listing__teaserWrapper` |
| sprzedajemy | `https://sprzedajemy.pl/motoryzacja/samochody-osobowe/bmw?sort=inp_srt_date_d&offset=0` | `ul.normal > li` |
| sprzedajemyciagniki | `https://sprzedajemy.pl/temat/ursus?sort=inp_srt_date_d` | `article.element` |
| autocentrum | `https://www.autocentrum.pl/ogloszenia/bmw/?order=date-desc` | `div.offersItems div.listing__item` |
| samochody | `https://samochody.pl/samochody-osobowe/bmw?sortuj=najnowsze` | `article[class*='OfferCard_card']` |
| otodom | `https://www.otodom.pl/pl/wyniki/wynajem/mieszkanie/malopolskie/krakow?limit=36&by=LATEST&direction=DESC` | `props.pageProps.data.searchAds.items` w `__NEXT_DATA__` |
| amazon | `https://www.amazon.pl/s?k=laptop` | `div[data-component-type='s-search-result']` |
| justjoinit | `https://justjoin.it/api/candidate-api/offers?categories=net&itemsCount=100&from=0&sortBy=newest&orderBy=descending` | `data[]` |
| nofluffjobs | `https://nofluffjobs.com/pl/.net` | `a.posting-list-item` |
| bulldogjob | `https://bulldogjob.pl/companies/jobs/s/skills,.NET/order,published,desc` | `a[href*='/companies/jobs/']:has(h3)` |
| solidjobs | `https://solid.jobs/sitemap-offers.xml` | `<loc>` |
| pracuj | `https://it.pracuj.pl/praca/.net;kw?rd=0&sc=0` | `div[data-test='default-offer']` |
| theprotocolit | `https://theprotocol.it/filtry/.net;t?sort=date` | `a[data-test='list-item-offer']` |

- [ ] **Step 2:** Uruchom lokalnie. Oczekiwane: 5/5 dla każdego portalu (Amazon może raz zwrócić 503).
- [ ] **Step 3:** `dotnet publish tools/PortalProbe -c Release -r linux-x64 --self-contained -o publish/probe`. Podaj użytkownikowi polecenia do skopiowania i uruchomienia na VPS.
- [ ] **Step 4:** Zapisz wynik w rozdziale 5 projektu. Jeśli część portali jest zablokowana, przedstaw opcje: inny dostawca, płatne proxy, pobieranie na komputerze w domu.
- [ ] **Step 5: Punkt commita:** `test: narzędzie sprawdzające dostęp do portali`

---

### Task 3: Migracje EF i nowe tabele

Start z czystą bazą: starych danych nie przenosimy.

**Files:**
- Create: `Data/DatabaseInitializer.cs`, `Data/Migrations/*`, `Entities/SavedSearchEntities.cs`, `.config/dotnet-tools.json`, `tests/.../DatabaseInitializerTests.cs`
- Modify: `Data/ApplicationDbContext.cs`, `Entities/AllEntities.cs` (`Offer`), `Program.cs:77-81`

**Interfaces:**
- Produces:
  - `static Task DatabaseInitializer.InitializeAsync(ApplicationDbContext db, CancellationToken ct = default)`
  - `Offer.UrlHash` (`string`, tylko do odczytu), `Offer.LastSeenAt` (`DateTime`)
  - Encje `SavedSearch`, `SavedSearchPlatform`, `SavedSearchOffer`, `OfferPriceHistory` z kolumnami z rozdziału 6 projektu. `Filters` jako `string` typu `jsonb`; `DailyAt` jako `TimeOnly?`; statusy platform jako `string?`. `SavedSearch.Platforms` to kolekcja `SavedSearchPlatform`, a ta ma nawigację `Platform`.
  - DbSety: `SavedSearches`, `SavedSearchPlatforms`, `SavedSearchOffers`, `OfferPriceHistories`

- [ ] **Step 1:** Napisz testy, które nie przechodzą:

```csharp
[Fact] public async Task Empty_database_gets_full_schema()        // GetPendingMigrationsAsync() puste
[Fact] public async Task Second_start_changes_nothing()           // liczba platform, kanałów i planów bez zmian
[Fact] public async Task Seed_contains_platforms_channels_and_plans()
// 20 platform z tabeli w zadaniu 4; kanały email, sms, discord, inapp; plany free, premium, pro zgodne z PlanLimits.ForSlug
[Fact] public async Task Old_database_without_migrations_is_refused_and_untouched()
// tabela users z 1 wierszem, bez __EFMigrationsHistory → InvalidOperationException z prośbą o nową bazę; wiersz nadal jest
[Fact] public async Task Same_url_on_same_platform_is_rejected_by_index()
```

- [ ] **Step 2:** Rozszerz model. `UrlHash`: `HasComputedColumnSql("md5(url)", stored: true)`, unikalny indeks `(PlatformId, UrlHash)`. `LastSeenAt`: `HasDefaultValueSql("now()")`. `CHECK ((interval_min IS NULL) <> (daily_at IS NULL))`. Indeks częściowy `next_run_at WHERE enabled`. Kasowanie kaskadowe po użytkowniku i wyszukiwaniu.
- [ ] **Step 3:** Dodaj lokalne narzędzie `dotnet-ef` 10.0.x i wygeneruj jedną migrację: `dotnet ef migrations add InitialCreate --project src/WyszukiwaczNet.Api -o Data/Migrations`. Dane startowe w tej samej migracji. `StripePriceId` planów zostaje puste i jest uzupełniane na serwerze (zadanie 19).
- [ ] **Step 4:** Napisz `InitializeAsync` i podmień nim `EnsureCreated()` w `Program.cs`.
- [ ] **Step 5:** `dotnet test tests/WyszukiwaczNet.Api.Tests --filter DatabaseInitializerTests`. Oczekiwane: 5 PASS.
- [ ] **Step 6:** Poproś użytkownika, żeby wskazał w `configuration.xml` nową, pustą bazę lokalną. Starej nie kasować.
- [ ] **Step 7: Punkt commita:** `feat: migracje EF i tabele zapisanych wyszukiwań`

---

### Task 4: Wspólne typy, filtry i zapis ofert

**Files:**
- Create: `Scraping/PlatformCatalog.cs`, `SearchFilters.cs`, `PhraseValidator.cs`, `IListingSource.cs`, `OfferStore.cs`; testy `SearchFiltersTests.cs`, `OfferStoreTests.cs`

**Interfaces:**
- Produces:

```csharp
public record PlatformInfo(string Name, string Type, string Category);
public static class PlatformCatalog
{
    public static IReadOnlyList<PlatformInfo> All { get; }
    public static PlatformInfo? Find(string name);                       // bez względu na wielkość liter
    public static string? DeriveCategory(IEnumerable<string> platforms); // olx liczy się jako Zakupy tylko, gdy nie ma portalu z innej kategorii
}
public record SearchFilters(string? Fuel = null, string? Gearbox = null, int? EngineCapacityFrom = null,
    int? EngineCapacityTo = null, decimal? PriceFrom = null, decimal? PriceTo = null, int? AreaFrom = null,
    int? AreaTo = null, int? Rooms = null, string? WorkLocation = null, int? EmploymentLevel = null, int? ContractType = null)
{ public SearchFilters Normalize(); }
public record SearchQuery(string Phrase, SearchFilters Filters);
public static class PhraseValidator { public static bool IsValid(string? phrase); }

public enum FetchStatus { Ok, Empty, Blocked, LayoutChanged, Failed }
public record FetchResult(FetchStatus Status, IReadOnlyList<int> OfferIds, string? Error);
public interface IListingSource
{ Task<FetchResult> FetchAsync(string platform, SearchQuery query, CancellationToken ct); }

public record ScrapedOffer(string Url, string Title, decimal? Price, string? Currency, string? ImageUrl,
    string? SellerName, string? Location, string? AdditionalInfo, JobDetail? Job = null, VehicleDetail? Vehicle = null);
public class OfferStore { public Task<IReadOnlyList<int>> SaveAsync(string platform, IReadOnlyList<ScrapedOffer> offers, CancellationToken ct); }
```

**Portale:**

| Kategoria (typ) | Nazwy |
|---|---|
| Motoryzacja (car) | otomoto, autoscout, gratka, sprzedajemy, autocentrum, samochody |
| Nieruchomości (flat) | otodom, olxnieruchomosci |
| Zakupy (shop) | olx, amazon, ebay |
| Praca (work) | pracuj, justjoinit, nofluffjobs, theprotocolit, bulldogjob, solidjobs |
| Ciągniki (tractor) | olxciagniki, sprzedajemyciagniki, otomotorolnicze |

- [ ] **Step 1:** Napisz testy, które nie przechodzą:

```csharp
// SearchFiltersTests.Normalize
"benzyna"→"petrol", "hybryda"→"plugin-hybrid", "elektryczny"→"electric", "diesel"→"diesel",
"manualna"→"manual", "automatyczna"→"automatic"

// PhraseValidator: "c# .net", "łódź" → true; "", "--fuel", "a;b", 201 znaków → false
```

```csharp
[Fact] public async Task Known_offer_returns_same_id_and_updates_last_seen()
[Fact] public async Task First_price_and_each_change_are_recorded()   // 100, 100, 90 → historia [100, 90], Price == 90
[Fact] public async Task Missing_price_does_not_erase_known_price()   // 100, null → Price == 100, historia [100]
[Fact] public async Task Same_url_twice_on_page_gives_one_offer()     // zwraca jedno id
[Fact] public async Task Oversized_values_do_not_lose_the_page()
// Location 300 znaków → 255; Price 999999999m → null; druga, zwykła oferta z tej strony też zapisana
[Fact] public async Task Concurrent_saves_do_not_create_duplicates()  // dwa konteksty równolegle
```

- [ ] **Step 2:** `dotnet test tests/WyszukiwaczNet.Api.Tests`. Oczekiwane: nowe testy FAIL.
- [ ] **Step 3:** Zaimplementuj. `SaveAsync` działa w transakcji: `INSERT ... ON CONFLICT (platform_id, url_hash) DO NOTHING`, potem odczyt wierszy z `FOR UPDATE` i porównanie cen. Kolejność zwróconych id jak na stronie. `CreatedAt` istniejącej oferty się nie zmienia.
- [ ] **Step 4:** `dotnet test tests/WyszukiwaczNet.Api.Tests`. Oczekiwane: PASS.
- [ ] **Step 5: Punkt commita:** `feat: wspólne filtry i zapis ofert z historią cen`

---

### Task 5: Pobieranie stron, OLX i Pracuj

**Files:**
- Create: `Scraping/PageFetchers.cs`, `Scraping/PortalGate.cs`, `Scraping/ListingSource.cs`, `Scraping/Portals/OlxScraper.cs`, `Scraping/Portals/PracujScraper.cs`; testy `OlxScraperTests.cs`, `PracujScraperTests.cs`, `PortalGateTests.cs`, `ListingSourceTests.cs`; `tests/WyszukiwaczNet.Api.Tests/Fixtures/*.html`
- Modify: `Program.cs`, csproj (`AngleSharp`, `CurlImpersonate.Http` 1.0.0)

**Interfaces:**
- Produces:

```csharp
public record PageResponse(int StatusCode, string Html);
public interface IPageFetcher { Task<PageResponse> GetAsync(string url, CancellationToken ct); }
public class HttpClientPageFetcher : IPageFetcher; public class CurlPageFetcher : IPageFetcher;
public record ParseResult(FetchStatus Status, IReadOnlyList<ScrapedOffer> Offers);
public interface IPortalScraper
{ string Platform { get; } bool NeedsBrowserFingerprint { get; } string BuildUrl(SearchQuery q); ParseResult Parse(string html, SearchQuery q); }
// Tylko dla portali, których lista nie zawiera danych oferty (solidjobs, zadanie 7):
public interface IDetailPageScraper : IPortalScraper
{ IReadOnlyList<string> GetDetailUrls(string listing, SearchQuery q); ScrapedOffer? ParseDetail(string url, string html, SearchQuery q); }
public class PortalGate   // singleton, konstruktor przyjmuje TimeProvider; ograniczenia liczone na serwis, nie na portal
{ public Task<(FetchStatus Status, string? Html, string? Error)> GetPageAsync(string url, IPageFetcher fetcher, CancellationToken ct); }
public class ListingSource : IListingSource;   // brak scrapera → Failed "{portal} jest chwilowo niedostępny"; zła fraza → Failed bez pobierania
```

- [ ] **Step 1: Pliki testowe.** Pobierz strony: wyniki i fraza `qzxvkjwqpzx`, dla obu portali. Przytnij wyniki do 10 kart. OLX: zostaw `<style>` w cenie i oba rodzaje `search_reason`. Pracuj: co najmniej 3 karty bez `link-offer`, a w `__NEXT_DATA__` tylko `groupedOffers` tych kart. Dodaj `cloudflare-block.html` z tytułem `Just a moment...`.
- [ ] **Step 2:** Napisz testy, które nie przechodzą:

```csharp
// OlxScraper.BuildUrl
"kia ceed"             → https://www.olx.pl/oferty/q-kia-ceed/?search%5Border%5D=created_at%3Adesc
"c#"                   → zawiera "/q-c%23/"
"łódź"                 → zawiera "/q-%C5%82%C3%B3d%C5%BA/"
"bmw", Fuel "diesel"   → zaczyna się od https://www.olx.pl/motoryzacja/samochody/q-bmw/ i zawiera search%5Bfilter_enum_petrol%5D%5B0%5D=diesel
"bmw", PriceTo 15000   → /oferty/ oraz search%5Bfilter_float_price%3Ato%5D=15000

// OlxScraper.Parse
wyniki → 10 ofert; żaden Url nie ma "?"; Url zaczyna się od https://www.olx.pl/; cena "14 000 zł do negocjacji" → 14000 PLN
fraza "qzxvkjwqpzx" na olx-empty.html → Empty, 0 ofert
strona bez kart, ale z [data-testid='total-count'] → Empty; bez obu → LayoutChanged
dopasowanie: fraza "rowery górskie", tytuł "Rower gorski Kross" → zostaje; "Czasopismo PSX" → odpada

// PracujScraper.BuildUrl
".net", WorkLocation "warszawa", EmploymentLevel 17, ContractType 3 → https://it.pracuj.pl/praca/.net;kw/warszawa;wp?rd=0&et=17&sc=0&tc=3
"c#" → https://it.pracuj.pl/praca/c%23;kw?rd=0&sc=0

// PracujScraper.Parse
każda karta z frazą w tytule lub technologiach daje ofertę z adresem https://www.pracuj.pl/praca/... bez "?", także te bez link-offer
[data-test='zero-offers-section'] → Empty; brak sekcji ofert i brak zero-offers → LayoutChanged
płaca "20 000–26 000 zł netto (+ VAT) / mies." → 20000, 26000, PLN, monthly

// PortalGate (FakeTimeProvider, fałszywy fetcher)
ten sam adres w ciągu 60 s → 1 pobranie; po 61 s → 2
drugi adres tego samego serwisu czeka 2 s od poprzedniego, także gdy to inny portal (olx i olxciagniki)
403 → Blocked, kolejne zapytanie w ciągu 15 min nie wywołuje fetchera, po 15 min wywołuje
500, potem 200 → Ok po 2 pobraniach; 500, 500 → Failed po 2 pobraniach; błędu nie zapamiętuje
wyjątek ładowania biblioteki → Failed z opisem

// ListingSource (prawdziwa baza)
dwa wywołania na tych samych danych → te same id, bez nowych ofert
"ebay" → Failed, "eBay jest chwilowo niedostępny"
```

- [ ] **Step 3:** Zaimplementuj scrapery według `olx_scrapper.py` i `pracuj_scrapper.py`, z różnicami:
  - OLX: słowo pasuje, gdy tytuł bez polskich znaków i wielkości liter zawiera jego początek o długości `max(3, długość − 2)`, nie dłuższy niż słowo. Wystarczy jedno słowo. Dodawaj pusty `VehicleDetail`, jak skrypt.
  - Pracuj: tytuł z `[data-test='offer-title']`. Gdy nie ma `a[data-test='link-offer']`, znajdź w `__NEXT_DATA__` wpis `groupedOffers` o tym samym `jobTitle` i `companyName` i weź `offerAbsoluteUri` oferty o najmniejszym `partitionId`. Karta bez adresu jest pomijana z ostrzeżeniem w logu.
- [ ] **Step 4:** Zarejestruj scrapery, `PortalGate` i `ListingSource` w `Program.cs`.
- [ ] **Step 5:** `dotnet test tests/WyszukiwaczNet.Api.Tests`. Oczekiwane: PASS.
- [ ] **Step 6: Punkt commita:** `feat: scrapery OLX i Pracuj w C#`

---

### Task 6: Motoryzacja i ciągniki

**Files:**
- Create: `Scraping/Portals/` `OtomotoScraper.cs` (otomoto i otomotorolnicze), `AutoscoutScraper.cs`, `GratkaScraper.cs`, `SprzedajemyScraper.cs`, `SprzedajemyCiagnikiScraper.cs`, `AutocentrumScraper.cs`, `SamochodyScraper.cs`, `OlxCiagnikiScraper.cs`; test i strona w `Fixtures/` dla każdego
- Modify: `Scraping/Portals/OlxScraper.cs` (wspólny parser karty OLX), `Program.cs`

**Interfaces:**
- Consumes: `IPortalScraper`, `ParseResult` z zadania 5

- [ ] **Step 1:** Pobierz i przytnij do 10 kart stronę wyników każdego portalu (adresy w zadaniu 2) oraz stronę bez wyników.
- [ ] **Step 2:** Napisz testy, które nie przechodzą. Wartości filtrów na portal bierz z `DataController.cs:69-289`, a nazwy parametrów z `build_url` w skrypcie. Dla każdego portalu:

```csharp
// BuildUrl: "bmw x5" + Fuel "diesel", Gearbox "manual", PriceTo 50000, np.
otomoto   → https://www.otomoto.pl/osobowe/bmw/x5/?… search%5Bfilter_enum_fuel_type%5D=diesel, …gearbox%5D=manual, …price%3Ato%5D=50000
gratka    → https://motogratka.pl/motoryzacja/osobowe/bmw/x5/diesel?… skrzynia-biegow%5B0%5D=manualna
autoscout → https://www.autoscout24.pl/lst/bmw/x5, bez filtrów
// Parse na zapisanej stronie: 10 ofert; każda ma tytuł i adres bezwzględny; pierwsza oferta porównana pole po polu
//   (cena, waluta, zdjęcie, sprzedawca, miejsce, rok, przebieg, paliwo) z wartościami odczytanymi ze strony
// strona bez wyników → Empty; strona bez kontenera ofert → LayoutChanged
```

- [ ] **Step 3:** Zaimplementuj według skryptów w `scripts/auto` i `scripts/agriculture`. Otomoto: tytuł z linku, który ma tekst (pierwszy link w karcie bywa pusty). Autoscout: dane z `__NEXT_DATA__`, waluta EUR.
- [ ] **Step 4:** `dotnet test tests/WyszukiwaczNet.Api.Tests`. Oczekiwane: PASS.
- [ ] **Step 5: Punkt commita:** `feat: portale motoryzacyjne i rolnicze w C#`

---

### Task 7: Nieruchomości, praca i Amazon

**Files:**
- Create: `Scraping/Portals/` `OtodomScraper.cs`, `OlxNieruchomosciScraper.cs`, `AmazonScraper.cs`, `JustJoinItScraper.cs`, `NoFluffJobsScraper.cs`, `TheProtocolItScraper.cs`, `BulldogJobScraper.cs`, `SolidJobsScraper.cs`; test i strona w `Fixtures/` dla każdego
- Modify: `Scraping/ListingSource.cs` (obsługa `IDetailPageScraper`), `Program.cs`

- [ ] **Step 1:** Zapisz strony testowe jak w zadaniu 6. Dla SolidJobs: skrócona mapa strony i dwie strony ofert.
- [ ] **Step 2:** Napisz testy, które nie przechodzą: `BuildUrl` z filtrami i `Parse` jak w zadaniu 6 oraz:

```csharp
otodom:        36 pozycji w __NEXT_DATA__ → oferty z tytułem, ceną, metrażem; adres https://www.otodom.pl/pl/oferta/{slug}; hidePrice → cena null
justjoinit:    adres zawiera itemsCount=100 i from=0 (nie page/perPage); EmploymentLevel i ContractType filtrowane po pobraniu
theprotocolit: NeedsBrowserFingerprint == true; EmploymentLevel 4, ContractType 3 → mid i kontrakt-b2b w adresie
bulldogjob:    EmploymentLevel 19 → experienceLevel,lead
solidjobs:     fraza "c#" → tylko adresy z csharp, c-sharp, dotnet, asp-net, zmienione w ciągu 45 dni
solidjobs w ListingSource: 15 pasujących adresów, 3 znane bazie → 10 pobranych stron, wynik zawiera też 3 znane; następne sprawdzenie pobiera 2
```

- [ ] **Step 3:** Zaimplementuj według skryptów w `scripts/apartment`, `scripts/marketplace` i `scripts/work`. Otodom tylko z `__NEXT_DATA__` (`props.pageProps.data.searchAds.items`). Gdy fraza zawiera miasto spoza listy województw ze skryptu, wynik to `Failed` z opisem „Nieobsługiwane miasto”.
- [ ] **Step 4:** Sprawdź w przeglądarce, że trzy adresy zbudowane dla Otodom otwierają właściwe ogłoszenia.
- [ ] **Step 5:** `dotnet test tests/WyszukiwaczNet.Api.Tests`. Oczekiwane: PASS.
- [ ] **Step 6: Punkt commita:** `feat: nieruchomości, praca i Amazon w C#`

---

### Task 8: Wyszukiwarka na nowych scraperach

**Files:**
- Modify: `Controllers/DataController.cs`, `Repositories/OfferRepository.cs`

**Interfaces:**
- Consumes: `IListingSource`
- Produces: `IOfferRepository.GetOffersByIdsAsync(IReadOnlyList<int> ids)` → `Task<List<Offer>>` z `VehicleDetail`, `JobDetail`, `Platform`; kolejność jak w `ids`

- [ ] **Step 1:** Napisz testy: powtórzone wyszukiwanie zwraca te same oferty; błąd jednego portalu nie zmienia wyniku pozostałych; `count` i `output` jak dziś; filtry dla każdego portalu trafiają do `SearchFilters` bez polskich nazw.
- [ ] **Step 2:** Uprość `DataController`: dla każdej strony `FetchAsync`, potem `GetOffersByIdsAsync` z pierwszymi `RequestNumber` id. `Ok` i `Empty` → `{ count, output }`, reszta → `{ error }`. Portal spoza katalogu jest pomijany z ostrzeżeniem, jak dziś. Usuń `GetScriptName`.
- [ ] **Step 3:** W `OfferRepository` posortuj `GetRecentOffersAsync` i `GetOffersByPlatformAsync` malejąco po `CreatedAt`, a `GetPlatformByNameAsync` niech ignoruje wielkość liter.
- [ ] **Step 4:** `dotnet test tests/WyszukiwaczNet.Api.Tests`. Oczekiwane: PASS.
- [ ] **Step 5:** Uruchom aplikację. Po jednym wyszukiwaniu z filtrem w każdej kategorii, każde dwa razy: drugie ma pokazać te same oferty. W logu nie ma uruchomienia Pythona.
- [ ] **Step 6: Punkt commita:** `feat: wyszukiwarka bez Pythona`

---

### Task 9: Uruchamianie zapisanych wyszukiwań

**Files:**
- Create: `Searches/SearchSchedule.cs`, `Searches/SearchNotifier.cs`, `Searches/SavedSearchRunner.cs`, `Searches/SearchDispatcher.cs`; testy `SearchScheduleTests.cs`, `SavedSearchRunnerTests.cs`, `SearchDispatcherTests.cs`
- Modify: `Program.cs`

**Interfaces:**
- Consumes: `IListingSource`, encje z zadania 3, `IEmailService`, `ISmsProvider`, `IDiscordProvider`
- Produces:

```csharp
public static class SearchSchedule { public static DateTime Next(int? intervalMin, TimeOnly? dailyAt, DateTime? previousDueUtc, DateTime nowUtc); }
public interface ISearchNotifier { Task NotifyAsync(SavedSearch search, List<Offer> offers); }   // błędy kanałów loguje, nie rzuca
public class SavedSearchRunner { public Task RunAsync(int savedSearchId, CancellationToken ct); }
public class SearchDispatcher { public Task DispatchAsync(CancellationToken ct); }
```

- [ ] **Step 1:** Napisz testy, które nie przechodzą:

```csharp
// SearchSchedule.Next (UTC)
90 min, poprzedni 10:00:00, teraz 10:00:20 → 11:30:00
1 min,  poprzedni 10:00:00, teraz 10:00:20 → 10:01:00
90 min, poprzedni 10:00, teraz 15:00 → 16:30              // po przestoju jedno sprawdzenie
codziennie 08:00, teraz 2027-01-10 12:00 → 2027-01-11 07:00
codziennie 08:00, teraz 2027-03-27 12:00 → 2027-03-28 06:00
codziennie 02:30, teraz 2027-03-27 12:00 → 2027-03-28 01:30 // ta godzina nie istnieje, przesuwa się na 03:30

// SavedSearchRunner (fałszywy IListingSource i kanały, prawdziwa baza)
[Fact] public async Task Two_users_with_same_search_both_get_the_offer()
[Fact] public async Task Offer_is_sent_only_once_per_search()
[Fact] public async Task New_alert_sends_first_results()
[Fact] public async Task Sends_at_most_max_results_and_marks_rest_as_seen()       // 5 ofert, limit 2 → 2 w wiadomości, 0 przy następnym
[Fact] public async Task One_failing_platform_does_not_stop_others()              // status i błąd zapisane przy właściwej platformie
[Fact] public async Task Failing_email_keeps_feed_items_and_other_channels()
[Fact] public async Task Disabled_or_deleted_search_does_nothing()
[Fact] public async Task Second_parallel_run_is_skipped()

// SearchDispatcher
[Fact] public async Task Enqueues_only_due_and_enabled_and_moves_next_run()
```

- [ ] **Step 2:** Zaimplementuj runner. W jednej transakcji: wpisy `saved_search_offers`, powiadomienia (`Status = "new"`, `Channel` jak w `NotificationJob.cs:114`), statystyki (`found_count` rośnie o wszystkie nowe oferty). Wysyłka dopiero po zatwierdzeniu. Równoległość blokuje `pg_try_advisory_lock` na osobnym połączeniu.
- [ ] **Step 3:** `SearchNotifier`: e-mail przez `SendOffersEmailAsync`, SMS na `Notification:DefaultPhone` i Discord z obecnymi tekstami. Każdy kanał w osobnym `try`.
- [ ] **Step 4:** Dispatcher i runner mają `[AutomaticRetry(Attempts = 0)]`, dispatcher też `[DisableConcurrentExecution(30)]`. W `Program.cs` zarejestruj zadanie cykliczne `saved-search-dispatcher` z `Cron.Minutely`.
- [ ] **Step 5:** `dotnet test tests/WyszukiwaczNet.Api.Tests`. Oczekiwane: PASS.
- [ ] **Step 6: Punkt commita:** `feat: uruchamianie zapisanych wyszukiwań`

---

### Task 10: API wyszukiwań i usunięcie przepisanych skryptów

Zadania 10 i 11 wdrażać razem: stare adresy API znikają tutaj, a frontend przestaje ich używać w 11.

**Files:**
- Create: `Searches/SavedSearchService.cs`, `Controllers/SearchesController.cs`; test `SearchesControllerTests.cs`
- Modify: `DTOs/Requests.cs`, `Program.cs`, `appsettings*.json` (`ScriptsPath`)
- Delete: `Controllers/NotificationsController.cs`, `Jobs/NotificationJob.cs`, `Services/PythonScriptService.cs`, `UserJobDto`, 20 przepisanych skryptów: całe `scripts/auto`, `scripts/work`, `scripts/apartment`, `scripts/agriculture` oraz `amazon_scrapper.py`, `ebay_scrapper.py` i `olx_scrapper.py` z `scripts/marketplace`
- **Zostają (decyzja użytkownika):** `scripts/marketplace/allegro_scraper.py`, `scripts/marketplace/aliexpress_scrapper.py`, `scripts/promotions/`, `scripts/config/`, `scripts/requirements.txt`

**Interfaces:**
- Produces:

```csharp
public record SaveSearchRequest(string? Name, string? Category, List<string> Websites, string Phrase, string? AdditionalPhrase,
    int MaxResults, int? IntervalMin, string? DailyAt, bool Email, bool Sms, bool Discord, bool InApp, SearchFilters? Filters);
public record SetSearchEnabledRequest(bool Enabled);
public record SavedSearchPlatformDto(string Name, string? LastStatus, string? LastError, DateTime? LastRunAt);
public record SavedSearchDto(int Id, string Name, string? Category, string Phrase, string? AdditionalPhrase, int MaxResults,
    int? IntervalMin, string? DailyAt, bool Email, bool Sms, bool Discord, bool InApp, SearchFilters Filters, bool Enabled,
    DateTime? NextRunAt, DateTime? LastRunAt, DateTime? LastFoundAt, int FoundCount, List<SavedSearchPlatformDto> Platforms);
```

  Adresy jak w rozdziale 9 projektu. Odpowiedzi: `{ success, data }`; błąd danych 400 z `{ success = false, message }`; cudze lub nieistniejące `id` 404.

- [ ] **Step 1:** Napisz testy, które nie przechodzą:

```csharp
// SearchesController z ClaimsPrincipal użytkownika A
cudze id: PUT, PATCH, DELETE → 404 i wiersz bez zmian; GET → tylko własne
POST z IntervalMin 90 → NextRunAt == teraz, Name == Phrase, gdy brak nazwy
POST z DailyAt "08:00" → DailyAt 08:00 i NextRunAt z SearchSchedule
400: oba terminy naraz; żaden; IntervalMin 0 lub 1441; DailyAt "25:00"; MaxResults 0; zła fraza; brak znanych portali
POST z portalami "olx", "brzozowiak" → zapisany tylko olx
POST z Fuel "benzyna" → w bazie "petrol"
PATCH wznowienie → NextRunAt od nowa
```

- [ ] **Step 2:** Zaimplementuj serwis i kontroler. Id użytkownika tylko z `ClaimTypes.NameIdentifier`.
- [ ] **Step 3:** Usuń pliki z listy Delete. Najpierw sprawdź wyszukiwaniem, że nic ich nie używa.
- [ ] **Step 4:** `dotnet test tests/WyszukiwaczNet.Api.Tests`. Oczekiwane: PASS.
- [ ] **Step 5: Punkt commita:** wspólny z zadaniem 11.

---

### Task 11: Podłączenie strony powiadomień

**Files:**
- Modify: `frontend/WyszukiwaczApp/Components/Pages/Notification.razor`, `frontend/WyszukiwaczApp/Proxies/NotificationProxy.cs`, `frontend/WyszukiwaczAppDTO/DTOs.cs`, `frontend/WyszukiwaczApp/Program.cs`
- Delete: `frontend/WyszukiwaczApp/Services/NotificationServiceClient.cs`

**Interfaces:**
- Consumes: API z zadania 10. Klasy DTO w `WyszukiwaczAppDTO` o tych samych nazwach i polach zastępują `UserJobDto` i `UserJobsResponse`.
- Produces: `NotificationProxy.CreateSearchAsync(SaveSearchRequest)`, `GetSearchesAsync()`, `DeleteSearchAsync(int id)`; każda zwraca `ApiResponse<T>` z komunikatem z API.

- [ ] **Step 1:** Podmień metody proxy. „Usuń wszystkie” usuwa po kolei wszystkie wyszukiwania z listy i zgłasza, ile się nie udało.
- [ ] **Step 2:** W `Notification.razor`:
  - lista z `SavedSearchDto`; termin „Co {n} min” lub „Codziennie o HH:mm”; stan „OK”, gdy wszystkie portale mają `Ok` lub `Empty`, „Błąd” przy innym, „—” przed pierwszym uruchomieniem;
  - `Max` interwału z 100 na 1440;
  - usuń `NieruchomosciOnline` i `Brzozowiak` z list portali;
  - po zapisie odśwież listę; gdy API zwróci błąd, pokaż jego treść zamiast „Zmiany zapisano.” (dziś wynik jest ignorowany).
- [ ] **Step 3:** `dotnet build frontend/WyszukiwaczApp --no-incremental`. Oczekiwane: 0 błędów i 0 nowych ostrzeżeń.
- [ ] **Step 4:** Sprawdź w przeglądarce na testowym koncie: alert co 1 min na OLX pojawia się na liście, w ciągu 2 min są oferty w powiadomieniach, następne uruchomienia nie powtarzają ofert, usunięcie działa, interwał 90 zapisuje się poprawnie.
- [ ] **Step 5: Punkt commita (zadania 10 i 11):** `feat: alerty z bazy zamiast zadań Hangfire`

---

## Część B: funkcje

Zachowanie każdej funkcji opisuje rozdział 10 projektu. Nowe endpointy biorą użytkownika tylko z tokenu, a cudze `id` zwraca 404.

### Task 12: Nowa szata graficzna

**Bramka:** kod dopiero po akceptacji wyglądu przez użytkownika.

- [ ] **Step 1:** `superpowers:brainstorming`: styl, kolory, układ, telefon. Pytania jedno na raz. Makiety: lista wyszukiwań (nazwa, stan, statystyki, edycja, pauza), wyniki, karta oferty, znalezione oferty z archiwum, ulubione, ustawienia powiadomień i kanałów, konto, strony publiczne.
- [ ] **Step 2:** Zapisz `docs/superpowers/specs/<data>-szata-graficzna-design.md` i poczekaj na akceptację.
- [ ] **Step 3:** Napisz osobny plan (`superpowers:writing-plans`) i wykonaj go. Obejmuje wszystkie istniejące strony oraz edycję i pauzę wyszukiwań (`PUT` i `PATCH` z zadania 10).
- [ ] **Step 4:** Sprawdź w przeglądarce na komputerze i w szerokości telefonu 375 px. Build frontendu: 0 błędów.
- [ ] **Step 5: Punkt commita:** `feat: nowa szata graficzna`

---

### Task 13: Monitoring z linku

**Files:**
- Create: `Searches/PortalLink.cs`, migracja `SearchSourceUrl`, test `PortalLinkTests.cs`
- Modify: `SearchQuery`, `ListingSource.cs`, `PageFetchers.cs`, `SavedSearchService.cs`, formularz wyszukiwania

**Interfaces:**
- Produces: `static bool PortalLink.TryResolve(string url, out string platform, out string normalizedUrl, out string? error)`; `SearchQuery.SourceUrl` (`string?`); kolumna `saved_searches.source_url`. Gdy adres jest podany, scraper pomija `BuildUrl` i filtr słów, a fraza nie jest wymagana.

- [ ] **Step 1:** Napisz testy, które nie przechodzą:

```csharp
"https://www.olx.pl/motoryzacja/samochody/bmw/?search…" → olx;  "/rolnictwo/ciagniki/" → olxciagniki;  "/nieruchomosci/" → olxnieruchomosci
"https://www.otomoto.pl/maszyny-rolnicze/…" → otomotorolnicze;  "https://it.pracuj.pl/…" → pracuj
odrzucone: http://, "https://olx.pl.zlo.pl/", "https://www.olx.pl@zlo.pl/", "https://127.0.0.1/", port inny niż 443, solidjobs, ebay
odrzucone: strona pojedynczego ogłoszenia (OLX "/d/oferta/", Otomoto "/oferta/") z komunikatem, że potrzebna jest strona wyników
przekierowanie na host spoza listy → Failed, drugi adres nie jest pobierany (HttpClient i Curl)
sortowanie od najnowszych jest dopisywane, pozostałe parametry użytkownika zostają
```

- [ ] **Step 2:** Zaimplementuj. Automatyczne przekierowania wyłączone w obu fetcherach; najwyżej 3 ręczne, każde sprawdzane tą samą listą.
- [ ] **Step 3:** Podgląd: `POST /api/searches/preview` z `{ url }` zwraca `{ platform, offers }` (najwyżej 5 ofert) i nic nie zapisuje w bazie. Testy: zły adres → 400 z opisem; `Blocked` i `LayoutChanged` → czytelny błąd, nie pusta lista; ponad 10 podglądów na minutę od użytkownika → 429.
- [ ] **Step 4:** Dodaj w formularzu pole linku i przycisk „Sprawdź”, z rozpoznanym portalem i ofertami z podglądu. Testy PASS. W przeglądarce: link OLX z filtrem ceny daje tylko oferty w tym przedziale.
- [ ] **Step 5: Punkt commita:** `feat: monitoring z wklejonego linku`

---

### Task 14: Godziny działania i alert o zmianie ceny

**Files:**
- Create: migracja `ActiveHoursAndPriceAlerts`; testy w `SearchScheduleTests.cs`, `SavedSearchRunnerTests.cs`
- Modify: `SearchSchedule.cs`, `SavedSearchRunner.cs`, `SearchNotifier.cs`, `SaveSearchRequest`, `SavedSearchDto`, formularz

**Interfaces:**
- Produces: `saved_searches.active_from`, `active_to` (`time null`, oba albo żadne), `price_alert` (`none` | `drop` | `any`, domyślnie `none`); `saved_search_offers.last_price` i `last_currency`; `SearchSchedule.Next` z dodatkowymi parametrami `TimeOnly? activeFrom, TimeOnly? activeTo`

- [ ] **Step 1:** Napisz testy, które nie przechodzą:

```csharp
co 30 min, 08:00–20:00, teraz 19:50 → następnego dnia 08:00 (czas polski);  22:00–06:00, teraz 23:50 → 00:20
od == do → 400;  tylko jedno z pól → 400;  DailyAt poza godzinami → 400
drop: 100→90 wysyła "100 → 90 PLN"; 90→95 nie wysyła; 95→80 wysyła;  any: 90→95 wysyła;  none: nic
brak ceny lub inna waluta → bez alertu;  ta sama zmiana nie jest wysyłana drugi raz
zmiana ceny wykryta przez wyszukiwanie A nie zabiera alertu wyszukiwaniu B
```

- [ ] **Step 2:** Zaimplementuj, dodaj pola w formularzu. Przy alercie o cenie pokaż ograniczenie z rozdziału 10. Testy PASS.
- [ ] **Step 3: Punkt commita:** `feat: godziny działania i alert o zmianie ceny`

---

### Task 15: Lista znalezionych ofert, ulubione i archiwum

**Files:**
- Create: encje `FavoriteOffer` (`user_id` + `offer_id` jako klucz, `note` do 1000 znaków, `created_at`) i `ArchivedOffer` (`user_id` + `offer_id` jako klucz, `created_at`), migracja, `Controllers/FavoritesController.cs`, `Controllers/FoundOffersController.cs`, strony ulubionych i znalezionych ofert, testy `FavoritesControllerTests.cs`, `FoundOffersControllerTests.cs`

**Interfaces:**
- Produces: `GET /api/favorites` (z historią ceny), `PUT /api/favorites/{offerId}` z `{ note }`, `DELETE /api/favorites/{offerId}`
- Produces: `GET /api/found-offers?state=new|archived|all&search=&searchId=&platform=&page=1&pageSize=20` → `{ total, items }`; `PUT` i `DELETE /api/found-offers/{offerId}/archive`

- [ ] **Step 1:** Testy ulubionych: dodanie dwa razy daje jeden wpis; drugi użytkownik nie widzi wpisu ani notatki; nieistniejąca oferta → 404; historia ceny rosnąco po dacie.
- [ ] **Step 2:** Testy listy: oferta z dwóch wyszukiwań tego samego użytkownika jest raz; cudze oferty niewidoczne; archiwizacja przez A nie zmienia listy B; `%` i `_` w `search` traktowane dosłownie; `pageSize` inny niż 10/20/50/100 → 400; najnowsze (`first_seen_at`) na górze; ulubiona oferta w archiwum zostaje w ulubionych.
- [ ] **Step 3:** Zaimplementuj API, gwiazdkę i archiwizację przy ofertach oraz strony. Testy PASS, sprawdzenie w przeglądarce.
- [ ] **Step 4: Punkt commita:** `feat: lista ofert, ulubione i archiwum`

---

### Task 16: Powiadomienia push i ustawienia kanałów

**Files:**
- Create: encja `PushSubscription` (`endpoint` unikalny, `p256dh`, `auth`, `user_id`), migracja, `Controllers/PushController.cs`, `Services/PushSender.cs`, `wwwroot/service-worker.js`, `wwwroot/manifest.webmanifest`, ikony, test `PushSenderTests.cs`
- Modify: `SearchNotifier.cs`, `saved_searches.notify_push`, formularz, ustawienia

- [ ] **Step 1:** Wybierz utrzymywany pakiet NuGet do Web Push (VAPID) i podaj użytkownikowi, dlaczego ten. Klucze VAPID w konfiguracji poza repozytorium.
- [ ] **Step 2:** Testy: odpowiedź 404 lub 410 usuwa subskrypcję; błąd push nie zatrzymuje innych kanałów; wylogowanie usuwa subskrypcję tej przeglądarki; ten sam `endpoint` po zalogowaniu innej osoby należy już tylko do niej; `endpoint` musi być `https` i nie może wskazywać adresu prywatnego.
- [ ] **Step 3:** Zaimplementuj. Zgoda przeglądarki dopiero po kliknięciu przycisku. Service worker tylko pokazuje powiadomienia i otwiera ofertę, niczego nie zapisuje w pamięci podręcznej (Blazor Server wymaga połączenia).
- [ ] **Step 4:** Sprawdź na komputerze (Chrome, Firefox). Telefon po wdrożeniu, bo push wymaga HTTPS.
- [ ] **Step 5:** Ustawienia kanałów. Encja `UserChannelSetting` (`user_id` + `channel` jako klucz; `channel`: `email`, `discord`, `sms`, `push`; `enabled` domyślnie `true`; `active_from`, `active_to`: `time null`, oba albo żadne), encja `PendingNotification` (`user_id`, `channel`, `saved_search_id`, `offer_id`, `created_at`), migracja, `GET` i `PUT /api/channel-settings`, sekcja w ustawieniach. Testy:

```csharp
brak wiersza ustawień → kanał działa całą dobę;  kanał wyłączony → brak wysyłki, oferty są w aplikacji
okno 08:00–20:00, oferty o 23:00 i 02:00 → jedna wiadomość po 08:00 (czas polski);  okno przez północ 22:00–06:00
dispatcher wysyła zaległe, gdy okno jest otwarte, i usuwa je dopiero po udanej wysyłce
wyłączenie kanału lub usunięcie wyszukiwania kasuje jego zaległe wpisy;  od == do → 400
```

- [ ] **Step 6: Punkt commita:** `feat: powiadomienia push i ustawienia kanałów`

---

### Task 17: RSS

**Files:**
- Create: `Controllers/FeedController.cs`, migracja (`saved_searches.feed_token`, unikalny, null = wyłączony), test `FeedControllerTests.cs`

**Interfaces:**
- Produces: `GET /feed/{token}.xml` bez logowania; `POST /api/searches/{id}/feed` (nowy token), `DELETE /api/searches/{id}/feed`

- [ ] **Step 1:** Testy: poprawny RSS 2.0 z 50 ostatnimi ofertami; tytuł z `&` i `<` nie psuje XML; stary token po wygenerowaniu nowego → 404; brak danych użytkownika w treści; limit 60 zapytań na godzinę na token → 429.
- [ ] **Step 2:** Token: 32 losowe bajty z `RandomNumberGenerator`, zapis base64url. Odpowiedź przez `SyndicationFeed`. Token nie trafia do logów.
- [ ] **Step 3:** Przycisk „Kopiuj adres RSS” i „Wygeneruj nowy”. Testy PASS.
- [ ] **Step 4: Punkt commita:** `feat: kanał RSS`

---

### Task 18: Limity planów

**Files:**
- Modify: `SavedSearchService.cs`, `SearchDispatcher.cs`, `SubscriptionService.cs`, formularz i lista wyszukiwań; test `PlanLimitsTests.cs`

**Interfaces:**
- Consumes: `PlanLimits.ForSlug` (`MaxAlerts`, `MaxPortals`, `RefreshIntervalMin`). Wartości bez zmian.

- [ ] **Step 1:** Testy:

```csharp
free: drugi włączony alert → 403 z opisem limitu; 3 portale → 403; interwał 60 → 403, 360 → OK;  wstrzymany alert nie liczy się do limitu
premium: interwał 14 → 403, 15 → OK;  pro: 5 → OK
wznowienie (PATCH) sprawdza limit tak samo jak POST;  dwa równoległe POST-y na free → jeden alert
pro → free: najstarszy włączony alert działa dalej, najwyżej na 2 pierwszych portalach i co 360 min; reszta wstrzymana z opisem, nic nie skasowane
status "past_due" → limity free;  administrator → bez limitów
```

- [ ] **Step 2:** Zaimplementuj. Sprawdzenie i zapis w jednej transakcji z blokadą na użytkowniku. Dispatcher też stosuje limity, żeby zmiana planu działała bez edycji alertu.
- [ ] **Step 3:** W interfejsie licznik „1 z 1 alertów” i odnośnik do planów. Testy PASS.
- [ ] **Step 4: Punkt commita:** `feat: egzekwowanie limitów planów`

---

### Task 20: Konto i strony publiczne

Wykonywane przed zadaniem 19 (numer 19 zostaje, bo odwołują się do niego inne miejsca). Usunięcie konta, regulamin i polityka prywatności muszą być gotowe przed otwarciem rejestracji dla obcych.

**Files:**
- Create: `Services/AccountDeletionService.cs`, `Services/GoogleLoginService.cs`, `Services/DemoGuard.cs`, migracja (`users.terms_accepted_at`, `users.google_subject` unikalny, `users.is_demo`), strony `/portale`, `/faq`, `/regulamin`, `/prywatnosc`, testy `AccountTests.cs`, `DemoAccountTests.cs`
- Modify: `UsersController.cs`, `SubscriptionsController.cs`, `Register.razor`, `Login.razor`, `Account.razor`, `Billing.razor`

**Interfaces:**
- Produces: `DELETE /api/users/me` z `{ password }`; `POST /api/users/google`; `POST /api/users/demo`; `POST /api/subscriptions/portal` (adres portalu klienta Stripe). Użytkownik zawsze z tokenu.

- [ ] **Step 1:** Poproś użytkownika o treść regulaminu i polityki prywatności oraz o klienta OAuth z Google Cloud (sekret poza czatem i repozytorium). Nie pisz za niego treści prawnej.
- [ ] **Step 2:** Testy:

```csharp
usunięcie: złe hasło → 403; dobre → znikają konto, wyszukiwania, ulubione, archiwum, powiadomienia, subskrypcje push; wspólne oferty zostają
błąd anulowania w Stripe → konto nie jest usuwane, komunikat dla użytkownika;  stary token po usunięciu → 401
konto założone przez Google nie ma hasła → usunięcie po ponownym logowaniu Google
rejestracja bez zgody na regulamin → 400;  zgoda zapisuje datę
Google: podpis, odbiorca i email_verified sprawdzane; e-mail istniejącego konta → najpierw logowanie hasłem i dopiero połączenie
demo: każdy zapis (POST, PUT, PATCH, DELETE) → 403; wyszukiwania demo nie wysyłają żadnych powiadomień
```

- [ ] **Step 3:** Zaimplementuj. Lista na `/portale` pochodzi z `PlatformCatalog`, nie jest wpisana ręcznie.
- [ ] **Step 4:** Testy PASS. W przeglądarce: rejestracja, usunięcie konta testowego, demo, portal Stripe w trybie testowym.
- [ ] **Step 5: Punkt commita:** `feat: usuwanie konta, logowanie Google, demo i strony publiczne`

---

### Task 21: Kolejne portale

Może być zrobione po wdrożeniu, portal po portalu.

**Files:**
- Create: po jednym `Scraping/Portals/<Nazwa>Scraper.cs`, zapisane strony w `Fixtures/`, testy parsera
- Modify: `tools/PortalProbe`, `PlatformCatalog.cs`, `PortalLink.cs`, strona właściwej kategorii

- [ ] **Step 1:** Dopisz do `PortalProbe` kandydatów: Allegro Lokalnie, Vinted, Lento, Autoplac, Ovoko, Mobile.de, Morizon, Domiporta, Adresowo, Kleinanzeigen. Uruchom z VPS (5 prób na portal) i sprawdź, czy z kart da się odczytać tytuł, link i cenę.
- [ ] **Step 2:** Pokaż użytkownikowi tabelę wyników. On wybiera portale. Zablokowane odpadają.
- [ ] **Step 3:** Dla każdego wybranego portalu testy i scraper jak w zadaniu 6. Ceny w EUR zapisuj z walutą, bez przeliczania.
- [ ] **Step 4:** `dotnet test tests/WyszukiwaczNet.Api.Tests`. Oczekiwane: PASS. W przeglądarce: jedno wyszukiwanie i jeden wklejony link na portal.
- [ ] **Step 5: Punkt commita po każdym portalu:** `feat: portal <nazwa>`

---

### Task 19: Wdrożenie na VPS

Można je zrobić wcześniej, zaraz po części A. Wtedy po każdej funkcji z części B powtarza się tylko aktualizacja.

**Files:**
- Create: `DEPLOY_VPS.md`
- Modify: `src/WyszukiwaczNet.Api/Program.cs`, `frontend/WyszukiwaczApp/Program.cs`, `CLAUDE.md` (zastąpić zasady pisania skryptów Pythona opisem dodawania portalu w C#; wspomnieć, że cztery stare skrypty zostały)

- [ ] **Step 1:** W obu `Program.cs` dodaj `UseForwardedHeaders` (`XForwardedFor | XForwardedProto`) jako pierwszy element potoku. Zaufany tylko lokalny nginx (domyślne `KnownProxies`).
- [ ] **Step 2:** Sprawdź lokalnie: żądanie do frontendu z `X-Forwarded-Proto: https` nie dostaje przekierowania 307, a `/hangfire` z `X-Forwarded-For: 203.0.113.5` jest zablokowany. Bez tego panel Hangfire byłby za nginx publiczny, bo wpuszcza połączenia lokalne.
- [ ] **Step 3:** Napisz `DEPLOY_VPS.md` według rozdziału 12 projektu, z poleceniami gotowymi do wklejenia. Musi zawierać:
  - nginx: frontend z obsługą WebSocketów i `real_ip` z zakresów Cloudflare; z API publiczne tylko `/api/subscriptions/webhook` (wymaga go Stripe) i `/feed/` (RSS);
  - klucz `CONFIG_KEY` generowany na serwerze, zapisany w pliku usługi z prawami tylko dla roota; w dokumencie wyłącznie symbol zastępczy;
  - pustą bazę, założenie konta administratora i uzupełnienie `stripe_price_id` planów;
  - powrót na Pi: zatrzymać VPS, uruchomić usługi na Pi;
  - codzienny `pg_dump` kopiowany poza VPS.
- [ ] **Step 4:** `dotnet test tests/WyszukiwaczNet.Api.Tests` i build obu rozwiązań. Oczekiwane: PASS, 0 błędów.
- [ ] **Step 5: Warunek publicznego wdrożenia.** Nie wystawiać aplikacji, dopóki: (a) każdy endpoint z `userId` w `UsersController`, `OffersController` i `SubscriptionsController` odrzuca cudze id (osobne zadanie, sprawdzić dwoma kontami), (b) `CONFIG_KEY` jest wymieniony i usunięty z `DEPLOY_RASPBERRY.md`. Zanim założą konta obcy ludzie, musi być też gotowe zadanie 20; do tego czasu rejestracja na serwerze jest wyłączona.
- [ ] **Step 6:** Wdrożenie wykonuje użytkownik według dokumentu. Sprawdźcie razem punkty z rozdziału 14 projektu.
- [ ] **Step 7: Punkt commita:** `docs: wdrożenie na VPS`
