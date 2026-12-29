# Przekazanie sesji (stan na 2026-12-29)

Plik dla Claude na innym komputerze. Przeczytaj go w całości, potem projekt i plan:

- Projekt: `docs/superpowers/specs/2026-12-29-zapisane-wyszukiwania-i-scrapery-csharp-design.md`
- Plan, 21 zadań (20 i 21 dopisane po pełnym przeglądzie lzx.pl, 20 wykonywane przed 19): `docs/superpowers/plans/2026-12-29-zapisane-wyszukiwania-i-scrapery-csharp.md`

## Gdzie jesteśmy

- Użytkownik zaakceptował pierwszą wersję projektu, a potem zmienił zakres: wszystkie portale w C#, stare dane z Pi niepotrzebne, funkcje spoza etapu mają być w planie. Projekt i plan są po tych zmianach **i czekają na ponowną akceptację**.
- Otwarte pytanie do użytkownika: sposób pracy (proponowane: po kolei w jednej sesji, jeden przegląd na końcu).
- **Kod nie jest zaczęty.** Użytkownik kazał czekać: „nie masz teraz nic nie pisać na razie ja dam znak”.
- Następny krok po jego znaku: zatwierdzenie planu i zadanie 1.

## Zasady użytkownika

- Odpowiadać po polsku, krótko.
- Nigdy nie uruchamiać `git` ani `gh`. Commituje i pushuje sam.
- Pytać o zgodę przed każdym poleceniem w terminalu, nawet tylko odczytującym.
- Przed zmianą wyglądu: rozmowa, pytania jedno na raz, bez zgadywania.
- Przed poprawką błędu: najpierw przyczyna.
- Większe porządki robić bezpośrednio, bez zbędnych planów, chyba że poprosi o plan.
- Nie tworzyć `scripts/apartment/nieruchomosci_online_scrapper.py`.

## Cel całości

Użytkownik chce mieć wszystkie funkcje lzx.pl i lepszą szatę graficzną.

### Co ma lzx.pl

Wyszukiwanie z wklejonego linku, interwały 2/5/10/15/30 min oraz 1/2/3/4/8/12/24 h, godziny działania od–do, alert o zmianie ceny, włącz/wyłącz, nazwy, statystyki, liczniki limitów, ulubione, archiwum, powiadomienia e-mail, przeglądarka i telefon, RSS, usuwanie konta, konta demo, ponad 100 portali. Ceny: pakiety 8–138 zł, abonamenty 15–299 zł. Technologia: Angular 9, prawdopodobnie ASP.NET Core, blog na WordPressie, Cloudflare, CashBill/PayU.

Przegląd z 2026-12-29: ekrany konta demo „Motoryzacja”, logowanie, rejestracja, reset hasła, FAQ, regulamin i artykuły (produktowe w całości, pozostałe przeszukane pod kątem funkcji). Nieobejrzane: prawdziwe konto, aplikacja mobilna, zakup. Doszły: podgląd linku („skanuj”), wspólna lista ofert z szukaniem, godziny osobno dla każdego kanału, logowanie Google/Facebook/Apple, historia płatności i subskrypcji, darmowy pierwszy miesiąc (100 sprawdzeń dziennie). Porównanie i rzeczy świadomie pominięte: rozdział 10 projektu.

### Kolejność

- **Część A:** .NET 10, test portali z VPS, baza, scrapery wszystkich portali w C#, zapisane wyszukiwania, usunięcie przepisanych skryptów Pythona (zadania 1–11).
- **Część B:** nowa szata, monitoring z linku, godziny działania i alert o cenie, lista ofert z ulubionymi i archiwum, push i ustawienia kanałów, RSS, limity planów (zadania 12–18), konto i strony publiczne (20), potem wdrożenie (19). Kolejne portale (21) mogą być po wdrożeniu.

## Decyzje i dlaczego

- **Pliki scraperów:** `src/WyszukiwaczNet.Api/Scraping/Portals/`, jeden plik na portal. Przepisane skrypty znikają w zadaniu 10, a do tego czasu są wzorem selektorów i adresów. **Decyzja użytkownika:** Allegro, AliExpress, Pepper i Carrot na razie zostają, razem z `scripts/config/` i `requirements.txt`.
- **Czysty start:** użytkownik na razie używa aplikacji sam, stare dane i alerty nie są przenoszone. Bazy na Pi nie ruszać.
- **C# zamiast Pythona:** AngleSharp do parsowania, CurlImpersonate.Http 1.0.0 dla portali blokujących zwykły `HttpClient`. Odrzucone: Python zwracający JSON, oficjalne API (OLX nie daje cudzych ofert, Allegro wymaga weryfikacji), Apify (za drogie).
- **Hosting:** Hostinger VPS (Ubuntu 64-bit) i Cloudflare z przodu. Zwykły hosting Hostingera i sam Cloudflare nie pasują. Pi ma system 32-bitowy (`armhf`), na którym pakiet CurlImpersonate nie działa. Pi zostaje jako plan awaryjny.
- **VPS jeszcze niekupiony.** Zalecenie: KVM 2 na najkrótszy okres, najpierw test z zadania 2, bo portale mogą blokować adresy serwerowni.
- **Docelowo aplikacja będzie publiczna** (potwierdzone przez użytkownika), więc żadnych zabezpieczeń nie odpuszczamy.

## Wyniki testów portali (Windows, łącze domowe)

- Zwykły `HttpClient` wystarcza dla 17 portali: OLX (3), Otomoto (2), Autoscout, Gratka, Sprzedajemy (2), Autocentrum, Samochody, Otodom, Amazon, JustJoinIT, NoFluffJobs, BulldogJob, SolidJobs.
- CurlImpersonate (Chrome142) jest potrzebny dla 2: Pracuj i theprotocol.it. Zwykły klient dostaje od nich HTTP 403.
- eBay: HTTP 403 także z nagłówkami ze skryptu Pythona, z CurlImpersonate 1 udana próba na 14. Oficjalne API wymaga zgody eBay na produkcję i ma ograniczenia licencyjne (rozdział 4 projektu). **Decyzja użytkownika: na razie wyłączony**, wyszukiwarka pokazuje „eBay jest chwilowo niedostępny”.
- Otodom: selektor `CardsList` ze skryptu już nie istnieje, 36 ofert jest w `__NEXT_DATA__`. JustJoinIT: API ignoruje `page`/`perPage`, działa `itemsCount=100&from=0`.
- Pełna tabela: rozdział 4 projektu. Nie sprawdzono adresu serwerowni ani częstych zapytań.
- **Decyzja użytkownika:** na OLX odrzucamy ogłoszenia, których tytuł nie zawiera żadnego słowa z frazy.
- OLX: strona ok. 4,3 MB. To samo ogłoszenie ma różne adresy przez `?search_reason=`. Dla losowych liter pokazuje 70 niezwiązanych ogłoszeń, bez żadnego znacznika.
- Pracuj: 16 z 50 ofert nie ma linku w HTML (wiele lokalizacji). Adres jest w `__NEXT_DATA__`, `groupedOffers[].offers[].offerAbsoluteUri`. Brak wyników: `[data-test='zero-offers-section']`.
- `BrowserProfile` jest w przestrzeni nazw `CurlImpersonate.Enums`.
- Program testowy i pobrane strony były w folderze tymczasowym i nie przechodzą. Plan opisuje, jak je odtworzyć (zadania 2 i 5).

## Bezpieczeństwo: do zrobienia przed wystawieniem na VPS

1. **Przejęcie cudzego konta.** `UsersController`, `OffersController` (`history/{userId}`) i `SubscriptionsController` nie porównują `userId` z użytkownikiem z tokenu. Zalogowana osoba może zmienić cudzy e-mail, a potem zresetować hasło. Wynika z kodu, ataku nie odtwarzano. Była na to karta osobnej sesji; karta nie przechodzi na inny komputer, a w planie jest to tylko warunkiem publicznego wdrożenia (zadanie 19). Trzeba dodać kontrolę właściciela na każdym endpoincie z `userId`.
2. **`DEPLOY_RASPBERRY.md` zawiera prawdziwy `CONFIG_KEY`.** Wymienić klucz, zaszyfrować konfigurację od nowa, usunąć klucz z pliku. Usunięcie z pliku nie czyści historii gita.
3. `NotificationsController`: cudze alerty i wysyłka maili na dowolny adres. Naprawia zadanie 10.

## Zrobione wcześniej w tej sesji

- Dane ładują się osobno dla każdego gridu we wszystkich kategoriach, poprawiony licznik powiadomień, poprawka Stripe (`SessionCreateOptions`), instrukcja `DEPLOY_RASPBERRY.md`.
- Usunięte dwa ostrzeżenia w `Cars.razor`. Builda po tej zmianie nie uruchomiono: `dotnet build frontend/WyszukiwaczApp --no-incremental`.

## Czego potrzeba od użytkownika

- Zadanie 1: zmienna `TEST_DB` z połączeniem do lokalnego PostgreSQL (hasła nie wklejać na czacie).
- Zadanie 2: VPS.
- Zadanie 3: nowa, pusta baza lokalna wskazana w `configuration.xml`.
- Zadanie 12: rozmowa o wyglądzie.
- Zadanie 20: treść regulaminu i polityki prywatności, klient OAuth Google (sekretu nie wklejać na czacie).

## Co zainstalować i przenieść na nowy komputer

- .NET SDK 9 (obecny kod) i 10 (po zadaniu 1), PostgreSQL (tu była wersja 15), a tylko do uruchamiania starej wersji: Python z `scripts/requirements.txt` oraz `curl_cffi`, którego tam brakuje.
- Pliki ignorowane przez git, do przeniesienia ręcznie i bezpiecznie: `configuration.xml`, `scripts/config/config.ini`, `CLAUDE.md` z katalogu projektu. Także `C:\Users\<użytkownik>\.claude\CLAUDE.md` z ogólnymi zasadami.
- Zmienne środowiskowe `CONFIG_KEY` i `DB_CONFIG_KEY`, jeśli są używane.
- Wtyczka `superpowers` w Claude Code. Do wykonania planu: `superpowers:executing-plans`.
