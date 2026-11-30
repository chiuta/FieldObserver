# Field Observer

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.4.3 · **Ostatnia aktualizacja:** 22.11.2026

**Status:** stabilna · **Offline:** pełny

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Obserwator terenowy w telefonie: GPS, kompas, ruch, światło, dźwięk, aparat, NFC i lokalnie zapisywane raporty.

**Aplikacja online:** https://chiuta.github.io/FieldObserver/

![Zrzut ekranu](screenshot.en.png)

## Czym jest

ASFAN Field Observer (v1.2.0) to aplikacja w jednym pliku, przeznaczona na telefony, która w czasie rzeczywistym wyświetla dane z czujników urządzenia i pozwala zapisywać terenowe „raporty” (dane z czujników, notatka, zdjęcie, nagranie audio). Interfejs jest dostępny w 8 językach (RO, EN, FR, IT, ES, PT, DE, HU).

## Funkcje

- Pasek stanu: zegar, światło (lux), sieć, poziom baterii, współrzędne GPS.
- Przycisk „▶ ACTIVARE COMPLETĂ”, który prosi o niezbędne uprawnienia jednym gestem; „RESET PERMISIUNI”, aby zacząć od nowa; „CONTINUĂ FĂRĂ CAMERĂ” otwiera aplikację także wtedy, gdy aparat/mikrofon są niedostępne (komputer, file://).
- Wizjer aparatu (tylny/przedni aparat; dwukrotne stuknięcie przełącza aparat) z nakładką graficzną.
- Panele: **BUSOLĂ** (azymut i kierunek), **MIȘCARE** (przyspieszenie m/s², prędkość kątowa °/s), **AUDIO** (poziom w dB), **LUMINĂ** (lux, jeśli czujnik istnieje), **BATERIE**, **REȚEA**.
- Przyciski: START (kamera), **FOTO**, **AUDIO** (nagrywanie), **TORȚĂ** (jeśli urządzenie na to pozwala), **NFC**, **SALVARE**, **ARHIVĂ**.
- Wykrywanie kodów QR / EAN-13 / Code 128 / Data Matrix / Aztec w obrazie z kamery, tam gdzie przeglądarka obsługuje `BarcodeDetector`.
- Pole notatki z dyktowaniem głosowym (`ro-RO`, jeśli przeglądarka oferuje rozpoznawanie mowy), potwierdzenia głosowe („Raport salvat”) i wibracje.
- Wake Lock do utrzymania włączonego ekranu, jeśli jest dostępny.
- Archiwum raportów: podgląd zdjęć, odtwarzanie dźwięku, udostępnianie (Web Share lub kopiowanie do schowka), pobieranie JSON, usuwanie; wyszukiwanie według notatki/daty, eksport całego archiwum (JSON ze zdjęciami/dźwiękiem) lub tabeli (CSV, bez multimediów), import wcześniej wyeksportowanego JSON (pola są walidowane), współrzędne z N/S i E/W (V po rumuńsku) oraz link „mapa” (`geo:`, otwiera aplikację map telefonu), Esc zamyka panel.

## Nowe funkcje (1.1.0)

- **Ślad GPS** (przycisk 🥾 TRASEU na dolnym pasku): zapisuje pozycje, dopóki strona pozostaje otwarta i aktywna. Punkt jest dodawany co najmniej 5 m od poprzedniego, a pozycje o dokładności gorszej niż 100 m są ignorowane; limit wynosi 50 000 punktów na ślad. Ślad jest zapisywany przyrostowo w IndexedDB (magazyn `tracks`). **Ograniczenie:** przeglądarki nie udostępniają stronie GPS w tle ani przy wyłączonym ekranie; w takim przypadku w tym przedziale brakuje punktów (nic nie jest interpolowane).
- **Eksport GPX 1.1** (archiwum → ⬇ GPX): pozycje raportów stają się punktami (`wpt`, z wysokością, czasem, notatką, azymutem i dokładnością w opisie), a ślady stają się `trk`/`trkseg`. Otwiera się w każdym programie map lub GPS, który czyta GPX. Raporty bez GPS są pomijane (żadne współrzędne nie są zmyślane).
- **Pakiet `.fff.json`** (archiwum → ⬇ .fff.json): całe archiwum (raporty ze zdjęciami/dźwiękiem oraz ślady) w pliku formatu `fff-bundle`, który można również zaimportować z archiwum (⬆ IMPORT, który teraz przyjmuje także ten format; sprawdzane jest `app`). **Uwaga:** kopia zapasowa w oknie „Przejrzystość” zestawu działa tylko z `localStorage`, a aplikacja go nie używa; w przypadku archiwum używaj przycisków w panelu Archiwum.
- **Kod QR na raporcie** (▦ QR przy każdym raporcie): kod zawiera albo pozycję (`geo:lat,lon`, którą telefon otwiera w aplikacji map), albo krótki tekst z datą, pozycją, azymutem i notatką (pierwsze 300 znaków). Generowany lokalnie.
- **Drukowanie** (archiwum → 🖨 TIPĂREȘTE): czytelna lista, białe tło, bez przycisków i bez zdjęć.
- **Przejrzystość** (archiwum → ℹ TRANSPARENȚĂ): standardowe okno „trade-free” z siecią (0 żądań zewnętrznych), pamięcią, uprawnieniami i weryfikacją pliku za pomocą SHA-256.

Interfejs jest dostępny w 8 językach (RO, EN, FR, IT, ES, PT, DE, HU); tłumaczenia inne niż rumuńskie są automatyczne i nie zostały zweryfikowane przez rodzimych użytkowników języka.

## Zestaw „fff-kit”

Moduły osadzone w `index.html`: `core`, `label`, `bundle`, `qr` (generator kodów QR, bez sieci). Bez nich aplikacja działa tak samo, ale bez przycisku QR i bez okna Przejrzystość (przetestowano). Plik `app.json` opisuje sieć, uprawnienia i SHA-256 pliku.

## Testy

`node tests/fff-r8.test.mjs` (Playwright, sieć zablokowana): ślad z pozycjami symulowanymi przez kontekst testowy (rzeczywiste API geolokalizacji przeglądarki), GPX (poprawnie sformułowany XML, znaki specjalne), pakiet `.fff.json` (eksport, import, odrzucenie obcego pakietu), kod QR zdekodowany z powrotem dekoderem zestawu, drukowanie, axe-core 0 naruszeń (w tym okna dialogowe), 360 px, bez zestawu.

## Instrukcja użytkownika

1. Otwórz stronę w telefonie przez **HTTPS** lub `localhost` (aparat nie działa przez niezabezpieczone HTTP; aplikacja wyświetla ostrzeżenie).
2. Naciśnij „▶ ACTIVARE COMPLETĂ” i przyznaj uprawnienia (lokalizacja, aparat, mikrofon, czujniki ruchu/orientacji).
3. Obserwuj panele BUSOLĂ, MIȘCARE, AUDIO, LUMINĂ, BATERIE, REȚEA.
4. Naciśnij „START”, aby włączyć kamerę; dwukrotne stuknięcie w obraz przełącza aparat. Używaj „FOTO”, „AUDIO” (rozpoczęcie/zakończenie nagrywania) i „TORȚĂ”.
5. Wpisz notatkę w polu tekstowym (lub podyktuj ją przyciskiem mikrofonu).
6. Naciśnij „SALVARE”: raport (czas, GPS, orientacja, ruch, światło, bateria, sieć, notatka, ostatnie zdjęcie / nagranie audio) zostanie zapisany lokalnie. Jeśli baza danych jest niedostępna lub zapis się nie powiedzie, pobierany jest plik JSON.
7. „ARHIVĂ” wyświetla listę raportów; stąd można je wyszukiwać, przeglądać, udostępniać, pobierać (JSON), usuwać, eksportować wszystko (JSON/CSV) lub importować wcześniej wyeksportowany JSON.
8. „◈ NFC” uruchamia odczyt tagów NFC (tam, gdzie przeglądarka obsługuje Web NFC).

## Prywatność i sieć

- **Pamięć lokalna:** IndexedDB, baza `ASFAN_FO` (wersja 3), magazyny `recs` (raporty, w tym zdjęcia i dźwięk) oraz `tracks` (ślady GPS, od 1.1.0; stara baza jest aktualizowana automatycznie, raporty pozostają). `localStorage` nie jest używany.
- **Sieć:** aplikacja nie zawiera wywołań `fetch` i ma politykę CSP z `connect-src 'self'`; nie łączy się z hostami zewnętrznymi. Link „Coffee” otwiera się tylko po kliknięciu.
- Uwaga: dyktowanie głosowe korzysta z funkcji rozpoznawania mowy przeglądarki, która w niektórych przeglądarkach (np. Chrome) może wysyłać dźwięk do usługi producenta przeglądarki; aplikacja nie ma nad tym kontroli.
- **Dane wrażliwe:** raporty zawierają lokalizację GPS, zdjęcia, nagrania audio i notatki, przechowywane bez szyfrowania w IndexedDB na urządzeniu; przycisk „SHARE” i pobieranie JSON mogą wynieść je poza aplikację. Wyczyszczenie danych witryny usuwa archiwum; wyeksportuj JSON jako kopię zapasową. Na udostępnionym lub zgubionym telefonie raporty może odczytać każdy, kto ma dostęp do profilu przeglądarki.
- Brak analityki.

## Użycie lokalne / offline

Pobierz `index.html` i otwórz go przez `localhost` (np. `python3 -m http.server 8080`) lub z hosta HTTPS; czujniki i aparat wymagają bezpiecznego kontekstu. Internet nie jest potrzebny. Dostępność czujników zależy od urządzenia i przeglądarki.

## Eksport Darwin Core (GBIF) i iNaturalist

Z Archiwum: **⬇ Darwin Core** i **⬇ iNaturalist** (CSV, UTF-8, bez BOM).

- **Darwin Core** (dla GBIF / IPT / walidatora GBIF): `occurrenceID` (`urn:fieldobserver:<moment>`), `basisOfRecord=HumanObservation`, `occurrenceStatus=present`, `eventDate` (ISO 8601, UTC), `decimalLatitude`, `decimalLongitude`, `geodeticDatum=EPSG:4326`, `coordinateUncertaintyInMeters` (dokładność GPS), `minimumElevationInMeters`/`maximumElevationInMeters` (wysokość GPS), `scientificName` (**puste**), `recordedBy` (puste), `occurrenceRemarks` (notatka), `associatedMedia` (puste), `datasetName`, `dynamicProperties` (JSON z azymutem, kątem wzniesienia, lux, baterią).
- **iNaturalist** czyta pierwsze 8 kolumn CSV **według pozycji** (nazwy nagłówków są ignorowane): Taxon name, Date observed, Description, Place name, Latitude, Longitude, Tags, Geoprivacy. Plik jest zgodny z tą kolejnością; data zawiera lokalne przesunięcie względem UTC.
- **Ważne:** aplikacja nie rejestruje gatunku, więc `scientificName` / „Taxon name” są puste; uzupełnij je (np. w arkuszu kalkulacyjnym) przed wysłaniem, w przeciwnym razie GBIF/iNaturalist nie może powiązać obserwacji z taksonem. Notatki zaczynające się od `=`, `+`, `-`, `@` otrzymują na początku apostrof (ochrona przed formułami arkusza).
- **Zdjęcia: w eksporcie ZIP (v2.2.0), nie w CSV.** Nie są zawarte w CSV (byłyby to ogromne obrazy base64, niezaakceptowane przez GBIF jako `associatedMedia`); pozostają w eksporcie JSON / `.fff.json`. Prawdziwe Darwin Core Archive z rozszerzeniem Simple Multimedia (meta.xml) nadal nie jest zaimplementowane; eksport ZIP nim nie jest.
- Zgodność z usługami zewnętrznymi została przetestowana tylko na strukturze pliku, nie na rzeczywistych wysyłkach; sprawdź wynik w walidatorze GBIF / na stronie importu iNaturalist.

## Eksport ZIP ze zdjęciami i dźwiękiem (v2.2.0)

Z Archiwum: **⬇ ZIP + media** tworzy ZIP (stored, CRC-32) z `occurrence.csv` (Darwin Core), zdjęciami i nagraniami audio jako plikami w `media/` oraz `LEAME-README.txt` (RO + EN). Kolumna `associatedMedia` zawiera ścieżki względne oddzielone ` | `. ZIP został zweryfikowany za pomocą `zipfile` z Pythona (CRC), a bajty multimediów za pomocą SHA-256 względem IndexedDB (`tests/zip-media.test.mjs`).

**Ograniczenia (nie symulowane):**
- To NIE jest Darwin Core Archive (brak `meta.xml`/`eml.xml`); GBIF oczekuje publicznych adresów URL dla multimediów, więc ścieżki względne nie mogą być tam bezpośrednio przyjęte. Nie testowano z GBIF.
- `scientificName` pozostaje puste: aplikacja nie rejestruje gatunku (byłaby to zmiana schematu).
- Zwykły CSV Darwin Core pozostaje bez zmian (bez multimediów). Nowe etykiety w fr/it/es/pt/de/hu to tłumaczenia maszynowe, oznaczone jako takie.

## Historia / Dziennik zmian

### 2.2.0 — 2026-10-27
- Eksport ZIP ze zdjęciami i dźwiękiem jako plikami (to nie jest Darwin Core Archive).

- **2.1.0 — 2026-10-27:** eksport **Darwin Core** (GBIF) i CSV **iNaturalist** z Archiwum (zdjęcia: planowane); linie Status/Offline; CHANGELOG.md (poprzednia: v2.0.0).

### 1.3.7 — 2026-10-23

- Poprawka: import pakietu .fff.json, którego wewnętrzna zawartość to `null`, nie zgłasza już nieobsłużonego wyjątku (teraz raportuje „brak prawidłowych rekordów”); hash CSP przeliczony.

### 1.3.6 — 2026-10-23
- Natywne alert/confirm/prompt zastąpione dostępnymi, przetłumaczonymi oknami FFF.dialog (fff-kit 1.2.0).

### 1.3.4 — 2026-10-22

fff-kit 1.1.4: cele dotykowe i minimalny rozmiar tekstu. Cele dotykowe/tekst poprawione w aplikacji.

### 1.3.3 — 2026-10-22
- Dostępność: wyraźna ramka fokusu na pasku notatek (kontrast co najmniej 3:1).

### 1.3.2 — 2026-10-22

fff-kit 1.1.2: PBKDF2 z 600 000 iteracji, ochrona przed clickjackingiem.

### 1.3.1 — 2026-10-22
- GPS nie jest już żądany przy otwarciu aplikacji: prośba o uprawnienie lokalizacji pojawia się przy pierwszej interakcji (lub od razu, jeśli zostało już przyznane).
- Potwierdzenie usunięcia rekordu to przetłumaczone okno modalne zamiast confirm() przeglądarki.
- Dostępność: pole notatek i pole importu archiwum mają teraz nazwy odczytywane przez czytniki ekranu.
- Mobilnie: tekst ma co najmniej 12 px, a przyciski i pola mają większe cele dotykowe na wąskich ekranach.

### 18 października 2026 — wersja 1.2.0
- Nowość: „↗ Bolta” (niebo w pozycji GPS: na żywo na pasku GPS; w archiwum, dla nowych raportów, w miejscu i chwili raportu). Nowe raporty zachowują moment UTC (`t`), używany także w GPX. Pozycja w linku jest zaokrąglona do ~1 km.

### 14 października 2026 — wersja 1.1.0
- Nowość: ślad GPS, eksport GPX 1.1, pakiet `.fff.json` (eksport/import), kod QR na raporcie (pozycja lub tekst), drukowanie archiwum, okno „Przejrzystość” (fff-kit: core, label, bundle, qr). Baza IndexedDB przechodzi na wersję 3 (nowy magazyn `tracks`). Nowe testy: `tests/fff-r8.test.mjs`. CSP: hash skryptu przeliczony.

### 12 października 2026 — wersja 1.0.4
- 1.0.4 — 2026-10-12: w aplikacji wyświetlana jest wersja i data ostatniej aktualizacji

### 11 października 2026 (trzecie przejście) — wersja 1.0.3
- Eksport CSV: kolumna `baterie_pct` zapisywała ułamek 0–1 (1 dla 100%); teraz zapisuje wartość procentową (100).
- Ekran aktywacji nie blokuje już aplikacji, gdy aparat jest niedostępny (file://, komputer): przycisk „CONTINUĂ FĂRĂ CAMERĂ”. CSP: hash przeliczony.

### 11 października 2026 (drugie przejście) — wersja 1.0.2
- Archiwum: wyszukiwanie, pełny eksport JSON i CSV (komórki chronione przed interpretacją jako formuły), import JSON z walidacją pól, współrzędne z poprawnymi półkulami (N/S, E/W (V po rumuńsku); wcześniej stałe „°N/°E”, także dla wartości ujemnych) i link „mapa”, komunikat o pustym archiwum z instrukcją, `aria-label` na przyciskach z emoji, okno dialogowe z fokusem i Esc, toast jako region `status`. CSP: hash przeliczony. Zrzut ekranu zaktualizowany.

### 11 października 2026
- Wersja 1.0.1 (w tytule, na ekranie startowym i w komentarzu w kodzie).
- Dostępność: nagłówek (`<header>` z `<h1>`), `<main>` i widżet wsparcia jako landmark; axe-core zgłasza 0 naruszeń przy 1280 i 360 px.
- Pigułka Buy Me a Coffee nie zasłania już paska przycisków (AUDIO, TORȚĂ, NFC, ARHIVĂ): znajduje się po prawej, pośrodku wizjera, a na wąskim ekranie startuje zwinięta.
- Przycisk „ACTIVARE COMPLETĂ” po aktywacji pozostawał na „⏳...”: teraz pokazuje „✓ ACTIV”.
- Bezpieczeństwo: 15 inline'owych obsług `onclick` zastąpiono obsługą delegowaną; CSP używa dla skryptu hasha SHA-256, bez `'unsafe-inline'` w `script-src`.

## Licencja

MIT — zob. plik LICENSE

## Audyt

2026-10-10: zweryfikowano, że kod nie zawiera `fetch`/XHR/WebSocket ani zasobów zewnętrznych (przy symulowanych uprawnieniach brak żądań sieciowych). Nazwa aplikacji w interfejsie i w bazie danych (`ASFAN_FO`) zawiera „ASFAN”; nie została zmieniona. Naprawiono zablokowane powiększanie (viewport), kontrast i ukryty element dający się sfokusować.

## Autor

Alexio — Alexandru-Ionuț Chiuță. Kontakt: alexio@trom.tf

## Podsumowanie

Field Observer to jednoplikowe, rumuńskojęzyczne narzędzie terenowe na urządzenia mobilne: GPS na żywo, kompas, ruch, światło otoczenia, poziom dźwięku, aparat z wykrywaniem kodów QR/kreskowych, latarka i NFC, a także zapisywane raporty terenowe (baza IndexedDB `ASFAN_FO`) z notatkami, zdjęciem i dźwiękiem, eksport JSON i udostępnianie. Brak żądań sieciowych (CSP connect-src 'self'). Licencja MIT.

Nowości w 1.1.0: zapis śladu GPS (tylko na pierwszym planie), eksport GPX 1.1 raportów i śladów, pakiet archiwum `.fff.json` (eksport/import), kod QR dla każdego raportu (pozycja geo: lub krótki tekst), widok wydruku archiwum oraz okno „Przejrzystość”. Interfejs użytkownika pozostaje wyłącznie rumuński. Zestaw nie dodaje żadnych żądań sieciowych.
