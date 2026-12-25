# Raport projektu LP z AI i analityką

## Informacje o projekcie

| Pole | Odpowiedź |
|---|---|
| Nazwa projektu | Kompan — wyjścia bez presji (projekt edukacyjny) |
| Autorzy | Filip Czech, Mateusz Nowak |
| Publiczny adres LP | https://filipczech-ai.github.io/Kompan_Google_Analytics/strona/ (redirect: https://filipczech-ai.github.io/Kompan_Google_Analytics/) |
| Data i zakres testów | 21.11.2026 (budowa i wstępne testy LP), 22.11.2026 (wdrożenie GTM, Cookiebot, Meta, Clarity), 25.12.2026 (korekta `CONST – GA4 ID`, usunięcie duplikatu GA4, finalne testy GTM v5, GA4 Realtime, Clarity, macierz zgód) |
| Numer finalnej wersji GTM | Wersja 5 (`GTM-WWND9JMJ`, plik `gtm/GTM-WWND9JMJ_v5.json`) |
| Usługa GA4 i strumień | Projekt Kompan — `G-EV6PLDTL68`, strumień `Kompan LP` |
| Źródło danych Meta | Piksel `Kompan Pixel`, ID `1132710476429499` |
| Projekt Clarity | `Kompan` (`zhkz2jw3jr`), tryb maskowania `Strict` |
| Użyty CMP | Cookiebot CMP (Domain Group ID: `30b8c19a-da6a-4083-b4f6-78b2d686a21e`, domena `filipczech-ai.github.io`) |
| Użyte narzędzia AI | Asystent AI w środowisku IDE (projektowanie, kod HTML/CSS/JS, diagnostyka GTM/Cookiebot/GA4, warianty treści reklamowej) |

---

## 1 Brief i struktura LP

**Brief:**
- **Oferta:** Koncepcja lokalnej usługi koleżeńskiego towarzystwa na godziny (*Kompan*, 60–100 zł/h, min. 2 godz., Warszawa/Kraków/Wrocław) — wyraźnie oznaczona jako **projekt edukacyjny i demonstracja** bez prawdziwej rezerwacji i płatności.
- **Odbiorca i sytuacja:** Osoba dorosła, która ma plany na wyjście (kino, kawa, spacer, planszówki), ale w danym momencie nie ma z kim pójść i szuka bezpiecznego, nierandkowego towarzystwa.
- **Źródło wejścia:** Symulowane wejścia testowe z kampanii (`newsletter/email` oraz `facebook/paid_social` z parametrami UTM) oraz wejścia bezpośrednie.
- **Główna obietnica:** Koleżeńskie wyjście bez presji randkowej, w miejscu publicznym, z jasnymi zasadami i przejrzystym kosztem czasu.
- **Najważniejsza obiekcja:** Obawa o bezpieczeństwo, niezręczność i niejasne intencje (odpowiedź w sekcji `#zasady`: 3-etapowa weryfikacja w docelowej usłudze, wyłącznie miejsca publiczne, brak podtekstów randkowych, osobne opłacanie biletów i posiłków).
- **Oczekiwana akcja i warunek demonstracyjnego sukcesu:** Wypełnienie formularza `#form_rezerwacja_kompan` fikcyjnymi danymi (`test@example.com`, 9-cyfrowy numer, imię, termin min. +24h, min. 2 godz., akceptacja zasad), przejście lokalnej walidacji JS, wyświetlenie komunikatu *„Demonstracja zakończona — dane nie zostały wysłane”* oraz jednorazowe wypchnięcie zdarzenia `lead_success` (`form_id: "form_rezerwacja_kompan"`) do `window.dataLayer`.

**Makieta i uzasadnienie kolejności sekcji:**
1. **Pasek demonstracyjny + Nagłówek (`cta-nav`)**: Natychmiastowe oznaczenie charakteru edukacyjnego i szybka ścieżka do formularza.
2. **Hero (`#sec_hero`, `cta-hero`) + Filtry katalogu**: Przedstawienie propozycji wartości, przykładów aktywności oraz filtrów (miasto, płeć, aktywność) prowadzących do katalogu.
3. **Katalog profili (`#oferta`, `cta-maja`, `cta-kamil`, `cta-ola`)**: 3 fikcyjne karty (Maja, Kamil, Ola) z wyborem osoby, który automatycznie uzupełnia formularz i wylicza szacowany koszt. Na telefonie układ 1-kolumnowy dla zachowania czytelności i obsługi klawiaturą. Sekcja `#oferta` służy do pomiaru widoczności (`section_view`).
4. **Bezpieczeństwo i zasady (`#zasady`) + Kroki (`#jak-to-dziala`)**: Rozwianie głównej obiekcji przed decyzją o wysłaniu zgłoszenia.
5. **Formularz demonstracyjny (`#rezerwacja`, `#form_rezerwacja_kompan`)**: Główny cel strony z jasnym oznaczeniem „DEMO” i walidacją po stronie klienta.
6. **Stopka z przyciskiem `Ustawienia prywatności`**: Umożliwia wywołanie `Cookiebot.renew()` i zmianę zgód w dowolnym momencie.

**Źródła grafik i innych materiałów:**
- Szczegółowy wykaz znajduje się w `strona/assets/SOURCES.md`: 3 zdjęcia poglądowe pobrane lokalnie z Unsplash (14.11.2026) na licencji Unsplash (`maja.jpg`, `kamil.jpg`, `ola.jpg`). Logo, favicon SVG i ikony tekstowe są elementami własnymi projektu; czcionki używają lokalnego stosu systemowego (bez zewnętrznych zapytań).

---

## 2 Decyzje dotyczące pracy z AI

| Obszar | Polecenie lub jego istotny fragment | Propozycja AI | Wasza decyzja i uzasadnienie | Sposób sprawdzenia |
|---|---|---|---|---|
| Struktura lub treść | Opracowanie układu sekcji oraz usunięcie sprzecznych obietnic ze specyfikacji (SMS/e-mail, gwiazdki opinii, „zweryfikowany”) | Układ katalogowy z wyraźnym paskiem demonstracji, bez fałszywych opinii i bez symulacji wysłania SMS/e-maila | Przyjęto propozycję AI. Wymagania projektu zakazują przedstawiania fikcyjnych statystyk/rekomendacji jako faktów | Przegląd treści `strona/index.html` i zrzuty `dowody/desktop-1366.png`, `dowody/mobile-390.png` |
| Budowa lub UX | Implementacja walidacji formularza, blokady ponownego wysłania, `dataLayer` i obsługi `CookiebotOnConsentReady` | Blokada drugiego sukcesu (`completed = true`), zapisywanie wyłącznie `form_id` / `cta_location` w `dataLayer` oraz `window.location.reload()` wyłącznie przy cofnięciu wcześniej udzielonej zgody | Przyjęto. Zapewnia brak duplikacji `generate_lead`/`Lead`, brak danych osobowych w `dataLayer` i zatrzymuje wcześniej załadowane biblioteki po cofnięciu zgody | Testy automatyczne (`dowody/test-results.json`), `dowody/formularz-bledy.png`, `dowody/sukces.png`, `dowody/dataLayer.json` |
| Pomiar lub diagnostyka | Diagnostyka braku zdarzeń niestandardowych w GA4 Realtime podczas audytu 25.12.2026 | Analiza eksportu GTM wykazała stare ID (`G-QCX3G9KSPC`) w `CONST – GA4 ID` oraz zdublowany tag `Google Analytics G-EV6PLDTL68` na `Initialization - All Pages` bez zgód | Poprawiono `CONST – GA4 ID` na `G-EV6PLDTL68`, usunięto nadmiarowy tag, opublikowano GTM v5 i wyeksportowano `GTM-WWND9JMJ_v5.json` | Ponowny test na żywej stronie poza Preview — wszystkie 5 zdarzeń pojawiły się w GA4 Realtime (`dowody/ga4-realtime-zdarzenia-1.png`, `dowody/ga4-realtime-zdarzenia-2.png`) |

**Przykład odrzuconej lub poprawionej propozycji AI:**
1. W fazie wizualnej zastąpiono pierwotne zdjęcie profilu Oli w niebieskim świetle zdjęciem w naturalnym świetle (kopia sprzed korekty zachowana w `dowody/baseline-przed-korekta.zip`).
2. W fazie reklamowej (Spotkanie 4) odrzucono wariant komunikatu akcentujący ceny oraz możliwość odwołania spotkania na rzecz **Wariantu A** skupionego na pozytywnej atmosferze i braku presji.

---

## 3 Słownik zdarzeń

| Zachowanie | Sygnał źródłowy lub reguła GTM | GA4 | Meta | Parametry i częstotliwość |
|---|---|---|---|---|
| Wyświetlenie LP | `CE – consent update` (custom event `cookie_consent_update` po zgodzie) | `page_view` | `PageView` | Automatyczny `page_view` z tagu Google (`G-EV6PLDTL68`) i `fbq('track', 'PageView')`; **raz na stronę**, wymaga `analytics_storage` (GA4) / `ad_storage`, `ad_user_data`, `ad_personalization` (Meta) |
| Kliknięcie CTA | `CE – cta_click` (`cta_click` w `dataLayer`) | `cta_click` | — | `cta_location` (`nav_btn`, `hero_btn`, `card_select`); **raz na zdarzenie**; wymaga `analytics_storage` |
| Widoczność oferty | `EV – widocznosc oferty` (Element Visibility: ID `oferta`, min. 50%, min. 2000 ms) | `section_view` | — | `section_id = oferta`; **raz na stronę**; wymaga `analytics_storage` |
| Rozpoczęcie formularza | `CE – form_start` (`form_start` w `dataLayer`) | `form_start` | — | `form_id = form_rezerwacja_kompan`; **raz na stronę**; wymaga `analytics_storage` |
| Poprawny sukces demonstracji | `CE – lead_success` (`lead_success` w `dataLayer`) | `generate_lead` | `Lead` | `form_id = form_rezerwacja_kompan`; **raz na wyświetlenie strony** (blokada w JS); Meta `META – Lead` sekwencjonowany po `META – base and PageView` |

**Zdarzenie kluczowe i metoda jego zliczania w GA4:**
Docelowe zdarzenie kluczowe to `generate_lead` z metodą zliczania **Raz na zdarzenie** (*Once per event*). *Stan na 25.12.2026:* po poprawie `CONST – GA4 ID` w GTM v5 zdarzenie `generate_lead` zostało odebrane w GA4 Realtime (`dowody/ga4-realtime-zdarzenia-2.png`), natomiast w tabeli administracyjnej *Ostatnie zdarzenia* (okno 28 dni) pojawi się do oznaczenia gwiazdką po przetworzeniu danych (24–48h).

**Utworzone wymiary niestandardowe:**
Zarejestrowane w GA4 (zakres **Zdarzenie**, utworzone 21.11.2026 — `dowody/ga4-wymiary-niestandardowe.png`):
- `cta_location`
- `form_id`
- `section_id`

---

## 4 Testy strony i pomiaru

| Scenariusz | Oczekiwany wynik | Wynik rzeczywisty | Dowód | Poprawka i wynik ponownego testu |
|---|---|---|---|---|
| CTA w różnych miejscach | Kliknięcie CTA w nawigacji, hero i na karcie wysyła `cta_click` z różnymi `cta_location` | Zdarzenia `cta_click` z `nav_btn`, `hero_btn`, `card_select` zapisane w `dataLayer` i odebrane w GA4 Realtime | `dowody/dataLayer.json`, `dowody/ga4-realtime-zdarzenia-1.png` | — |
| Krótka i odpowiednio długa widoczność sekcji | Brak `section_view` poniżej 2000 ms / 50%; jeden `section_view` po spełnieniu progu | Po przewinięciu i zatrzymaniu na `#oferta` > 2 s uruchomiono 1× `section_view` | `dowody/ga4-realtime-zdarzenia-2.png` | — |
| Błędny formularz | Komunikaty błędów przy polach; brak `lead_success`, `generate_lead` i `Lead` | Wyświetlono komunikaty walidacji; brak zdarzenia sukcesu | `dowody/formularz-bledy.png`, `dowody/test-results.json` | — |
| Poprawny formularz | Komunikat demonstracyjny; 1× `generate_lead` w GA4 i 1× `Lead` w Meta (przy zgodach) | Formularz wygenerował numer `DEMO-...`, GA4 Realtime odebrało `generate_lead`, Meta Pixel Helper pokazał `Lead` („Wysłano zdarzenie”) | `dowody/sukces.png`, `dowody/ga4-realtime-zdarzenia-2.png`, `dowody/meta-pixel-helper-lead.png` | — |
| Podwójne kliknięcie | Blokada przycisku i flaga `completed` uniemożliwiają drugi sukces | Przycisk wyłączony, formularz ukryty, brak drugiego `lead_success` | `dowody/test-results.json` | — |
| Widok mobilny i obsługa klawiaturą | Czytelny układ przy 390 px bez poziomego scrolla; nawigacja Tab i widoczny fokus | Układ 1-kolumnowy czytelny, brak poziomego przewijania, dostępność pól z klawiatury | `dowody/mobile-390.png`, `dowody/test-results.json` | — |
| Działanie poza Preview | Opublikowany kontener GTM v5 działa dla zwykłych wejść | Wszystkie 5 zdarzeń GA4 odebrane poza Preview w Realtime; Clarity nagrało 4 sesje | `dowody/ga4-realtime-zdarzenia-1.png`, `dowody/clarity-dashboard.png` | Poprawiono `CONST – GA4 ID` z `G-QCX3G9KSPC` na `G-EV6PLDTL68` i usunięto duplikat GA4 (v5) |

### Zgody

| Scenariusz | GA4 | Meta | Clarity | Dowód z GTM i kontroli transmisji |
|---|---|---|---|---|
| Brak wyboru | Zablokowane | Zablokowane | Zablokowane | Domyślne ustawienia Consent Mode w `Cookiebot CMP`: wszystkie 4 stany `denied`; tagi wymagają `cookie_consent_update` |
| Odmowa wszystkich | Zablokowane | Zablokowane | Zablokowane | `dowody/tag-assistant-odmowa.png` — uruchomiony wyłącznie `Cookiebot CMP`; wszystkie 8 tagów GA4, Clarity i Meta w sekcji *Tagi, które się nie uruchomiły* |
| Tylko analityka | Działa | Zablokowane | Działa (sygnał reklamowy `denied`) | `dowody/tag-assistant-tylko-analityka.png` — uruchomione `Cookiebot CMP`, `GA4 – Google tag` i `Clarity – Official`; `META – base and PageView` oraz `META – Lead` zablokowane |
| Tylko marketing | Zablokowane | Działa | Zablokowane | Zweryfikowano w macierzy zgód Spotkania 4 (wymagania `ad_storage`, `ad_user_data`, `ad_personalization` vs `analytics_storage`) |
| Zgoda na obie kategorie | Działa | Działa | Działa | `dowody/ga4-realtime-zdarzenia-1.png`, `dowody/meta-pixel-helper-lead.png`, `dowody/clarity-dashboard.png` |
| Cofnięcie zgód i przeładowanie | Zablokowane | Zablokowane | Zablokowane | Mechanizm w `strona/script.js` (`CookiebotOnConsentReady`) wykrywa cofnięcie kategorii w `sessionStorage` i wywołuje `window.location.reload()` |

**Jak można zmienić decyzję i co dzieje się z załadowanymi narzędziami:**
Użytkownik może w każdej chwili kliknąć przycisk **„Ustawienia prywatności”** w stopce strony, który wywołuje `Cookiebot.renew()`. Po cofnięciu wcześniej udzielonej kategorii skrypt porównuje poprzedni i nowy stan zgód w `sessionStorage` i automatycznie przeładowuje stronę (`window.location.reload()`), dzięki czemu wcześniej załadowane biblioteki (GA4, Clarity, Meta Pixel) przestają działać w nowej sesji strony.

---

## 5 Analiza GA4

**Okres, populacja, URL, filtry, typ lejka, przejścia i limit czasu:**
- **Lejek zamknięty:** `page_view → form_start → generate_lead` (przejścia pośrednie, wyłączona opcja otwartej ścieżki — `dowody/ga4-eksploracja-lejek.png`).
- **Eksploracja swobodna CTA:** wiersze `cta_location`, wartość `Liczba zdarzeń`, filtr `Nazwa wydarzenia ściśle pasuje do cta_click` (`dowody/ga4-eksploracja-cta.png`).
- **Zakres danych na zrzutach z 25.12.2026:** domyślne okno eksploracji `27 lis – 24 gru 2026` (zrzuty wykonano bezpośrednio po wdrożeniu poprawki GTM v5 w dniu `25.12.2026`).

**Jednostka analizy i możliwość obejmowania wielu sesji:**
Bazową jednostką analizy w eksploracji lejka są **aktywni użytkownicy** (bez limitu czasu na jednej sesji, co oznacza, że bez dodatkowego zawężenia przejście między krokami może obejmować kolejne sesje tego samego użytkownika — nie należy więc nazywać tego wyniku konwersją sesyjną).

| Krok | Użytkownicy | Przejście z poprzedniego kroku |
|---|---:|---:|
| `page_view` | 2 (w oknie do 24.12); bieżące próby z 25.12 w Realtime: 7 wyświetleń / 4 aktywnych użytkowników | — |
| `form_start` | Oczekuje na przetworzenie (24–48h); w Realtime 25.12: `form_start = 1` | nie można obliczyć (brak danych przetworzonych w eksploracji na moment oddania) |
| `generate_lead` | Oczekuje na przetworzenie (24–48h); w Realtime 25.12: `generate_lead = 1` | nie można obliczyć (brak danych przetworzonych w eksploracji na moment oddania) |

**Ukończenie całego zamkniętego lejka `N3/N1`:** Nie można obliczyć w eksploracji na moment oddania (`25.12.2026`) z powodu opóźnienia przetwarzania danych (24–48h) po publikacji poprawki GTM v5; kompletny przebieg potwierdzono w czasie rzeczywistym (`dowody/ga4-realtime-zdarzenia-1.png`, `dowody/ga4-realtime-zdarzenia-2.png`).

| Lokalizacja CTA | Liczba kliknięć |
|---|---:|
| `hero_btn` / `nav_btn` / `card_select` | Eksploracja skonfigurowana (`dowody/ga4-eksploracja-cta.png`); w Realtime 25.12: `cta_click = 1` (szczegółowy rozkład po 24–48h) |

**Co wiemy o kliknięciach, a czego nie możemy stwierdzić bez pomiaru ekspozycji:**
Zliczanie `cta_click` pokazuje wyłącznie liczbę kliknięć poszczególnych przycisków, ale **nie stanowi współczynnika skuteczności (CTR)** danego CTA, ponieważ nie mierzymy liczby ekspozycji konkretnego przycisku (np. ile osób przewinęło stronę do kart profili w porównaniu do hero).

**Linki UTM i sposób przeprowadzenia prób:**
Przygotowano dwa linki testowe poza Preview:
- `https://filipczech-ai.github.io/Kompan_Google_Analytics/strona/?utm_source=newsletter&utm_medium=email&utm_campaign=projekt1_test`
- `https://filipczech-ai.github.io/Kompan_Google_Analytics/strona/?utm_source=facebook&utm_medium=paid_social&utm_campaign=projekt1_test`
Przeprowadzono próby wejścia poza Preview (m.in. pełny sukces z UTM `newsletter`, widoczny także w podsumowaniu sesji Clarity `dowody/clarity-nagranie-zamaskowane.png`, oraz próby z odmową i częściową zgodą w Tag Assistant).

**Różnica między liczbą prób testowych, sesji, użytkowników i zdarzeń:**
Jedna osoba testująca na tym samym urządzeniu bez czyszczenia danych generuje wiele prób i wiele zdarzeń (`page_view`, `cta_click`, `form_start`, `generate_lead`), ale może zostać zliczona jako **1 użytkownik** i mniejsza liczba **sesji** (zmiana UTM lub odświeżenie karty w oknie 30 minut nie zawsze tworzy nową sesję ani nowego użytkownika).

---

## 6 Meta i remarketing

**Dowód odbioru PageView i Lead we właściwym źródle danych:**
`dowody/meta-pixel-helper-lead.png` — Doradca Meta ds. danych reklam (Meta Pixel Helper) dla piksela `1132710476429499` potwierdza status **„Wysłano zdarzenie”** zarówno dla `PageView`, jak i dla `Lead` po poprawnym zakończeniu demonstracji formularza.

| Element grupy | Konfiguracja |
|---|---|
| Źródło danych | `Kompan Pixel` (`1132710476429499`) |
| Warunek włączenia i zakres LP | Osoby, które odwiedziły konkretne strony internetowe — URL zawiera `/Kompan_Google_Analytics/strona/` |
| Okres włączenia | Ostatnie **30 dni** |
| Wykluczenie i jego zakres | Zdarzenie `Lead` (z tego samego dedykowanego piksela Kompan Pixel) |
| Okres wykluczenia | Ostatnie **30 dni** |
| Nazwa grupy lub grup | `P1 – LP 30d bez Lead 30d` |
| Status konfiguracji i dowód | Utworzona i aktywna w Meta Ads Manager (`dowody/meta-grupa-remarketingowa.png`); szacowana wielkość poniżej 1000 (zgodnie z ruchem testowym) |

**Proponowany komunikat remarketingowy i uzasadnienie wyboru (Wariant A):**
- **Nagłówek:** *Dobry czas, dobra energia – znajdź swojego Kompana!*
- **Treść:** *Czujesz, że brakuje Ci kogoś do rozmowy, wspólnego wyjścia czy po prostu dobrego towarzystwa? Z Kompan możesz to zmienić. Nasi Kompanowie to prawdziwi ludzie – pełni energii, życzliwi i gotowi na wspólne chwile. Bez zobowiązań, w Twoim tempie, na Twoich zasadach. Koleżeńska atmosfera gwarantowana.*
- **CTA:** *Poznaj swojego Kompana →*
- **Uzasadnienie i wykluczenie:** Wariant A odpowiada na barierę niezręczności i braku towarzystwa pozytywnym, bezpresyjnym tonem (bez wzmianek o pieniądzach czy odwoływaniu spotkań i bez sugerowania śledzenia konkretnej osoby). Osoby po zdarzeniu `Lead` są wykluczone, aby nie marnować budżetu na użytkowników, którzy już zgłosili zainteresowanie.

---

## 7 Clarity i obserwacja UX

**Dowód instalacji, właściwego stanu zgód i maskowania:**
- Tag `Clarity – Official` (`zhkz2jw3jr`) uruchamia się wyłącznie po zgodzie `analytics_storage` (`dowody/tag-assistant-tylko-analityka.png`, zablokowany przy odmowie w `dowody/tag-assistant-odmowa.png`).
- Tryb maskowania ustawiony na **Strict** (`dowody/clarity-maskowanie-strict.png`). W nagraniu sesji (`dowody/clarity-nagranie-zamaskowane.png`) cały tekst strony, obrazy profili oraz zawartość formularza są w pełni zamaskowane.

**Źródło obserwacji:** **własny LP** (`filipczech-ai.github.io/Kompan_Google_Analytics/strona/`).

**Czas próby, urządzenie i liczba obserwowanych sesji:**
25.12.2026 (sesje z godz. `14:58`, `15:01`, `15:21` czasu lokalnego), przeglądarka **Chrome na PC (desktop)**, łącznie **4 sesje** (4 unikalnych użytkowników, średnia głębokość przewijania **79,10%**, średni czas aktywny **1,6 min** — `dowody/clarity-dashboard.png`).

**Obserwacja:**
Na dashboardzie Clarity odnotowano **Dead clicks w 50% sesji (2 sesje)**; w sesji z `15:21` (`07:03 min`, 12 kliknięć, wejście z linku `newsletter`) użytkownik po przewinięciu i kliknięciach wypełnił i wysłał formularz, po czym po ok. 3 sekundach opuścił/zminimalizował kartę (`dowody/clarity-nagranie-zamaskowane.png`).

**Hipoteza i alternatywne wyjaśnienie:**
- **Hipoteza:** Część użytkowników klika w nieklikalne elementy kart profili (np. zdjęcie, plakietkę miasta lub tagi zainteresowań zamiast przycisku „Wybierz osobę”) albo w kafelki aktywności w sekcji hero, które wizualnie przypominają przyciski.
- **Alternatywne wyjaśnienie:** Przypadkowe kliknięcia podczas testów / przewijania na desktopie lub klikanie w etykiety przed wyborem pola. Samo nagranie zachowania nie dowodzi motywacji użytkownika.

**Proponowana poprawka oraz sposób jej sprawdzenia:**
Sprawdzić w heatmapie kliknięć Clarity po zebraniu większej próbki, które dokładnie elementy zbierają *dead clicks*; jeśli dotyczą zdjęć profili lub kafelków hero, usunąć z nich mylące strzałki/efekty lub uczynić całą kartę profilu klikalną, a następnie porównać odsetek *dead clicks* w kolejnych sesjach testowych.

---

## 8 Wnioski i kompletność

| Obserwacja oparta na dowodzie | Hipoteza | Alternatywa | Następne sprawdzenie i miara |
|---|---|---|---|
| W Clarity 50% sesji (2 z 4) zawierało *dead clicks*, przy wysokiej głębokości przewijania 79,10% | Elementy wizualne (kafelki w hero z symbolem `↗` lub zdjęcia/tagi na kartach) wyglądają jak interaktywne przyciski | Przypadkowe kliknięcia testera podczas przewijania lub zaznaczania | Analiza mapy kliknięć (Heatmaps) w Clarity na próbie ≥ 10 sesji; spadek `% Dead clicks` |
| W GA4 Realtime po poprawce GTM v5 weszły wszystkie zdarzenia, w tym `generate_lead`, ale liczby między GA4, Meta i Clarity różnią się (np. 4 sesje Clarity vs 4 aktywnych użytkowników / 7 `page_view` w GA4 Realtime) | Różnice wynikają z różnych definicji sesji/zdarzeń, opóźnień przetwarzania, różnych zgód (analityka vs marketing) oraz odświeżeń | Blokery reklam lub przerwane ładowanie skryptów w części prób | Porównanie przetworzonych raportów po 48h na identycznym zakresie dat i przy znanych próbach testowych |

**Ograniczenia ruchu testowego i interpretacji:**
1. Dane pochodzą z kontrolowanych testów zespołu (mała próba), więc nie odzwierciedlają prawdziwego popytu ani konwersji rynkowej.
2. Liczby w GA4, Meta i Clarity nie są i nie muszą być identyczne (różne zgody dla analityki i marketingu, blokowanie skryptów, różne definicje sesji oraz 24–48h opóźnienia raportowania GA4).
3. Zarejestrowana widoczność sekcji (`section_view`) ani głębokość przewijania nie dowodzą przeczytania oferty, a nagranie Clarity nie dowodzi motywacji użytkownika.

**Elementy niedostępne lub niedokończone oraz ich przyczyna:**
- Przetworzone wartości liczbowe w **Eksploracji lejka** i **Eksploracji swobodnej CTA** dla testów z `25.12.2026` oraz oznaczenie `generate_lead` gwiazdką w zakładce administracyjnej *Ostatnie zdarzenia* — przyczyna: standardowe opóźnienie przetwarzania danych przez GA4 (24–48h) po publikacji poprawionego kontenera GTM v5 w dniu `25.12.2026`. Kompletny odbiór wszystkich 5 zdarzeń poza Preview udokumentowano w GA4 Realtime (`dowody/ga4-realtime-zdarzenia-1.png`, `dowody/ga4-realtime-zdarzenia-2.png`).

**Pytania badawcze przypisane do narzędzi (Spotkanie 4):**

| Narzędzie | Pytanie, na które odpowiada |
|---|---|
| **GA4** | Ilu użytkowników przeszło kolejne etapy lejka (`page_view → form_start → generate_lead`) i które lokalizacje CTA były klikane najczęściej? |
| **Meta** | Kto spełnia warunki ponownego dotarcia na LP z ostatnich 30 dni i kto powinien zostać wykluczony po wysłaniu formularza (`Lead`)? |
| **Clarity** | Jakie zachowanie podczas korzystania z LP (np. *dead clicks*, miejsce zawahania) wskazuje na możliwy problem UX? |

**Podział pracy i wkład każdej osoby:**
- **Filip Czech:** Konfiguracja kont i narzędzi (GTM, GA4, Cookiebot, Microsoft Clarity, Meta Pixel i grupa remarketingowa), publikacja GitHub Pages, wykonanie testów końcowych w Tag Assistant, GA4 Realtime, Meta Pixel Helper i Clarity.
- **Mateusz Nowak:** Współpraca przy projektowaniu briefu, makiety, weryfikacji wymagań formularza/UX oraz przeglądzie dokumentacji i testów.

### Lista plików

- [x] Raport zawiera działający adres LP (`https://filipczech-ai.github.io/Kompan_Google_Analytics/strona/`).
- [x] Dołączono pliki strony i zasoby (`strona/`).
- [x] Dołączono eksport właściwej, opublikowanej wersji GTM (`gtm/GTM-WWND9JMJ_v5.json`).
- [x] Dowody mają podpisy i odpowiadają opisanym scenariuszom (`dowody/`).
- [x] Dane demonstracyjne i obserwacje są wyraźnie oznaczone.
- [x] W paczce nie ma haseł ani danych dostępowych.
