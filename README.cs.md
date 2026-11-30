# Field Observer

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.4.3 · **Naposledy aktualizováno:** 22. 11. 2026

**Stav:** stabilní · **Offline:** plně

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Terénní pozorovatel v telefonu: GPS, kompas, pohyb, světlo, zvuk, fotoaparát, NFC a lokálně uložené záznamy.

**Živá aplikace:** https://chiuta.github.io/FieldObserver/

![Snímek obrazovky](screenshot.en.png)

## Co to je

ASFAN Field Observer (v1.2.0) je aplikace v jediném souboru určená pro telefony, která zobrazuje data ze senzorů zařízení v reálném čase a umožňuje ukládat terénní „záznamy“ (data ze senzorů, poznámka, fotografie, zvukový záznam). Rozhraní je v 8 jazycích (RO, EN, FR, IT, ES, PT, DE, HU).

## Funkce

- Stavový řádek: hodiny, světlo (lux), síť, stav baterie, souřadnice GPS.
- Tlačítko „▶ ACTIVARE COMPLETĂ“, které vyžádá potřebná oprávnění jedním gestem; „RESET PERMISIUNI“ pro začátek od nuly; „CONTINUĂ FĂRĂ CAMERĂ“ otevře aplikaci i tehdy, když fotoaparát/mikrofon nejsou dostupné (počítač, file://).
- Hledáček fotoaparátu (zadní/přední kamera; dvojité klepnutí kameru přepne) s grafickým překryvem.
- Panely: **BUSOLĂ** (azimut a směr), **MIȘCARE** (zrychlení m/s², úhlová rychlost °/s), **AUDIO** (úroveň v dB), **LUMINĂ** (lux, pokud senzor existuje), **BATERIE**, **REȚEA**.
- Tlačítka: START (kamera), **FOTO**, **AUDIO** (nahrávání), **TORȚĂ** (pokud to zařízení umožňuje), **NFC**, **SALVARE**, **ARHIVĂ**.
- Detekce kódů QR / EAN-13 / Code 128 / Data Matrix / Aztec v obraze z kamery, pokud prohlížeč podporuje `BarcodeDetector`.
- Pole pro poznámku s hlasovým diktováním (`ro-RO`, pokud prohlížeč nabízí rozpoznávání řeči), hlasová potvrzení („Raport salvat“) a vibrace.
- Wake Lock pro udržení zapnuté obrazovky, kde je dostupný.
- Archiv záznamů: prohlížení fotografií, přehrávání zvuku, sdílení (Web Share nebo kopírování do schránky), stažení JSON, mazání; vyhledávání podle poznámky/data, export celého archivu (JSON s fotografiemi/zvukem) nebo tabulky (CSV, bez médií), import dříve exportovaného JSON (pole jsou validována), souřadnice s N/S a E/W (V v rumunštině) a odkaz „mapa“ (`geo:`, otevře mapovou aplikaci telefonu), Esc zavře panel.

## Nové funkce (1.1.0)

- **Stopa GPS** (tlačítko 🥾 TRASEU ve spodní liště): zaznamenává polohy, dokud je stránka otevřená a aktivní. Bod se přidá nejméně 5 m od předchozího a polohy s přesností horší než 100 m se ignorují; limit je 50 000 bodů na stopu. Stopa se průběžně ukládá do IndexedDB (úložiště `tracks`). **Omezení:** prohlížeče neposkytují stránce GPS na pozadí ani při vypnuté obrazovce; v takovém případě v daném intervalu body chybějí (nic se neinterpoluje).
- **Export GPX 1.1** (archiv → ⬇ GPX): polohy záznamů se stanou body (`wpt`, s nadmořskou výškou, časem, poznámkou, azimutem a přesností v popisu) a stopy se stanou `trk`/`trkseg`. Otevře se v jakémkoli mapovém nebo GPS programu, který čte GPX. Záznamy bez GPS se vynechají (žádné souřadnice se nevymýšlejí).
- **Balíček `.fff.json`** (archiv → ⬇ .fff.json): celý archiv (záznamy s fotografiemi/zvukem a stopy) v souboru formátu `fff-bundle`, importovatelný také z archivu (⬆ IMPORT, který nyní přijímá i tento formát; kontroluje se `app`). **Poznámka:** záloha v okně „Transparentnost“ sady funguje pouze s `localStorage`, které aplikace nepoužívá; pro archiv použijte tlačítka v panelu Archiv.
- **Kód QR u záznamu** (▦ QR u každého záznamu): kód obsahuje buď polohu (`geo:lat,lon`, kterou telefon otevře v mapové aplikaci), nebo krátký text s datem, polohou, azimutem a poznámkou (prvních 300 znaků). Generuje se lokálně.
- **Tisk** (archiv → 🖨 TIPĂREȘTE): přehledný seznam, bílé pozadí, bez tlačítek a bez fotografií.
- **Transparentnost** (archiv → ℹ TRANSPARENȚĂ): standardní okno „trade-free“ se sítí (0 externích požadavků), úložištěm, oprávněními a ověřením souboru pomocí SHA-256.

Rozhraní je v 8 jazycích (RO, EN, FR, IT, ES, PT, DE, HU); překlady jiné než rumunské jsou automatické a nebyly ověřeny rodilými mluvčími.

## Sada „fff-kit“

Moduly vložené do `index.html`: `core`, `label`, `bundle`, `qr` (generátor kódů QR, bez sítě). Bez nich aplikace funguje stejně, ale bez tlačítka QR a bez okna Transparentnost (otestováno). Soubor `app.json` popisuje síť, oprávnění a SHA-256 souboru.

## Testy

`node tests/fff-r8.test.mjs` (Playwright, síť zablokována): stopa s polohami simulovanými prostřednictvím testovacího kontextu (skutečné geolokační API prohlížeče), GPX (správně utvořené XML, speciální znaky), balíček `.fff.json` (export, import, odmítnutí cizího balíčku), kód QR zpětně dekódovaný dekodérem sady, tisk, axe-core 0 porušení (včetně dialogů), 360 px, bez sady.

## Uživatelská příručka

1. Otevřete stránku v telefonu přes **HTTPS** nebo `localhost` (kamera nefunguje přes nezabezpečené HTTP; aplikace zobrazí varování).
2. Stiskněte „▶ ACTIVARE COMPLETĂ“ a udělte oprávnění (poloha, kamera, mikrofon, senzory pohybu/orientace).
3. Sledujte panely BUSOLĂ, MIȘCARE, AUDIO, LUMINĂ, BATERIE, REȚEA.
4. Stiskněte „START“ pro kameru; dvojité klepnutí na obraz přepne kameru. Použijte „FOTO“, „AUDIO“ (zahájení/ukončení nahrávání) a „TORȚĂ“.
5. Napište poznámku do textového pole (nebo ji nadiktujte tlačítkem mikrofonu).
6. Stiskněte „SALVARE“: záznam (čas, GPS, orientace, pohyb, světlo, baterie, síť, poznámka, poslední fotografie / zvukový záznam) se uloží lokálně. Pokud je databáze nedostupná nebo uložení selže, stáhne se soubor JSON.
7. „ARHIVĂ“ vypíše záznamy; odtud je můžete vyhledávat, prohlížet, sdílet, stahovat (JSON), mazat, exportovat vše (JSON/CSV) nebo importovat dříve exportovaný JSON.
8. „◈ NFC“ spustí čtení značek NFC (kde prohlížeč podporuje Web NFC).

## Soukromí a síť

- **Lokální úložiště:** IndexedDB, databáze `ASFAN_FO` (verze 3), úložiště `recs` (záznamy včetně fotografií a zvuku) a `tracks` (stopy GPS, od 1.1.0; stará databáze se aktualizuje automaticky, záznamy zůstanou). `localStorage` se nepoužívá.
- **Síť:** aplikace neobsahuje žádná volání `fetch` a má politiku CSP s `connect-src 'self'`; nekontaktuje servery třetích stran. Odkaz „Coffee“ se otevře jen po kliknutí.
- Poznámka: hlasové diktování využívá funkci rozpoznávání řeči prohlížeče, která v některých prohlížečích (např. Chrome) může odesílat zvuk službě výrobce prohlížeče; aplikace to nemůže ovlivnit.
- **Citlivá data:** záznamy obsahují polohu GPS, fotografie, zvukové záznamy a poznámky, uložené nešifrovaně v IndexedDB na zařízení; tlačítko „SHARE“ a stažení JSON je mohou z aplikace dostat ven. Vymazání dat webu smaže archiv; pro zálohu exportujte JSON. Na sdíleném nebo ztraceném telefonu mohou být záznamy přečteny kýmkoli, kdo má přístup k profilu prohlížeče.
- Žádná analytika.

## Lokální / offline použití

Stáhněte `index.html` a otevřete jej přes `localhost` (např. `python3 -m http.server 8080`) nebo z hostitele s HTTPS; senzory a kamera vyžadují zabezpečený kontext. Internet není potřeba. Dostupnost senzorů závisí na zařízení a prohlížeči.

## Export Darwin Core (GBIF) a iNaturalist

Z Archivu: **⬇ Darwin Core** a **⬇ iNaturalist** (CSV, UTF-8, bez BOM).

- **Darwin Core** (pro GBIF / IPT / validátor GBIF): `occurrenceID` (`urn:fieldobserver:<moment>`), `basisOfRecord=HumanObservation`, `occurrenceStatus=present`, `eventDate` (ISO 8601, UTC), `decimalLatitude`, `decimalLongitude`, `geodeticDatum=EPSG:4326`, `coordinateUncertaintyInMeters` (přesnost GPS), `minimumElevationInMeters`/`maximumElevationInMeters` (výška GPS), `scientificName` (**prázdné**), `recordedBy` (prázdné), `occurrenceRemarks` (poznámka), `associatedMedia` (prázdné), `datasetName`, `dynamicProperties` (JSON s azimutem, výškovým úhlem, lux, baterií).
- **iNaturalist** čte prvních 8 sloupců CSV **podle pozice** (názvy záhlaví se ignorují): Taxon name, Date observed, Description, Place name, Latitude, Longitude, Tags, Geoprivacy. Soubor tomuto pořadí odpovídá; datum nese místní posun od UTC.
- **Důležité:** aplikace nezaznamenává druh, takže `scientificName` / „Taxon name“ jsou prázdné; před nahráním je doplňte (např. v tabulkovém procesoru), jinak GBIF/iNaturalist nemůže pozorování přiřadit k taxonu. Poznámky začínající znaky `=`, `+`, `-`, `@` dostanou na začátek apostrof (ochrana před vzorci v tabulkách).
- **Fotografie: v exportu ZIP (v2.2.0), ne v CSV.** V CSV nejsou zahrnuty (byly by to obrovské obrázky v base64, které GBIF jako `associatedMedia` nepřijímá); zůstávají v exportu JSON / `.fff.json`. Skutečný Darwin Core Archive s rozšířením Simple Multimedia (meta.xml) stále není implementován; export ZIP jím není.
- Kompatibilita s externími službami byla testována pouze na struktuře souboru, nikoli na skutečných nahrávkách; zkontrolujte výsledek ve validátoru GBIF / na stránce importu iNaturalist.

## Export ZIP s fotografiemi a zvukem (v2.2.0)

Z Archivu: **⬇ ZIP + media** vytvoří ZIP (stored, CRC-32) s `occurrence.csv` (Darwin Core), fotografiemi a zvukovými záznamy jako soubory v `media/` a `LEAME-README.txt` (RO + EN). Sloupec `associatedMedia` obsahuje relativní cesty oddělené ` | `. ZIP byl ověřen pomocí `zipfile` v Pythonu (CRC) a bajty médií pomocí SHA-256 vůči IndexedDB (`tests/zip-media.test.mjs`).

**Omezení (nesimulováno):**
- NENÍ to Darwin Core Archive (bez `meta.xml`/`eml.xml`); GBIF pro multimédia očekává veřejné URL, takže relativní cesty tam nelze přímo načíst. Netestováno s GBIF.
- `scientificName` zůstává prázdné: aplikace druh nezaznamenává (byla by to změna schématu).
- Prostý CSV Darwin Core je beze změny (bez médií). Nové popisky ve fr/it/es/pt/de/hu jsou strojové překlady, označené jako takové.

## Historie / Seznam změn

### 2.2.0 — 2026-10-27
- Export ZIP s fotografiemi a zvukem jako soubory (nejde o Darwin Core Archive).

- **2.1.0 — 2026-10-27:** export **Darwin Core** (GBIF) a CSV pro **iNaturalist** z Archivu (fotografie: plánováno); řádky Stav/Offline; CHANGELOG.md (předchozí: v2.0.0).

### 1.3.7 — 2026-10-23

- Oprava: import balíčku .fff.json, jehož vnitřní obsah je `null`, již nevyvolá neošetřenou výjimku (nově hlásí „žádné platné záznamy“); hash CSP přepočítán.

### 1.3.6 — 2026-10-23
- Nativní alert/confirm/prompt nahrazeny přístupnými, přeloženými dialogy FFF.dialog (fff-kit 1.2.0).

### 1.3.4 — 2026-10-22

fff-kit 1.1.4: dotykové cíle a minimální velikost textu. Dotykové cíle/text opraveny v aplikaci.

### 1.3.3 — 2026-10-22
- Přístupnost: výrazný fokusový rámeček na liště poznámek (kontrast nejméně 3:1).

### 1.3.2 — 2026-10-22

fff-kit 1.1.2: PBKDF2 s 600 000 iteracemi, ochrana proti clickjackingu.

### 1.3.1 — 2026-10-22
- GPS se při otevření aplikace již nevyžaduje: výzva k oprávnění polohy se zobrazí při první interakci (nebo okamžitě, pokud již bylo uděleno).
- Potvrzení smazání záznamu je přeložený modální dialog namísto confirm() prohlížeče.
- Přístupnost: pole poznámek a pole importu archivu mají nyní jména oznamovaná odečítači obrazovky.
- Mobil: text má nejméně 12 px a tlačítka a pole mají na úzkých obrazovkách větší dotykové cíle.

### 18. října 2026 — verze 1.2.0
- Nově: „↗ Bolta“ (nebe na pozici GPS: živě v liště GPS; v archivu u nových záznamů v místě a čase záznamu). Nové záznamy uchovávají okamžik UTC (`t`), používaný i v GPX. Pozice v odkazu je zaokrouhlena na ~1 km.

### 14. října 2026 — verze 1.1.0
- Nově: stopa GPS, export GPX 1.1, balíček `.fff.json` (export/import), kód QR u záznamu (poloha nebo text), tisk archivu, okno „Transparentnost“ (fff-kit: core, label, bundle, qr). Databáze IndexedDB přechází na verzi 3 (nové úložiště `tracks`). Nové testy: `tests/fff-r8.test.mjs`. CSP: hash skriptu přepočítán.

### 12. října 2026 — verze 1.0.4
- 1.0.4 — 2026-10-12: v aplikaci se zobrazuje verze a datum poslední aktualizace

### 11. října 2026 (třetí průchod) — verze 1.0.3
- Export CSV: sloupec `baterie_pct` zapisoval zlomek 0–1 (1 pro 100 %); nyní zapisuje procento (100).
- Aktivační obrazovka již neblokuje aplikaci, když kamera není dostupná (file://, počítač): tlačítko „CONTINUĂ FĂRĂ CAMERĂ“. CSP: hash přepočítán.

### 11. října 2026 (druhý průchod) — verze 1.0.2
- Archiv: vyhledávání, úplný export JSON a CSV (buňky chráněny proti interpretaci jako vzorce), import JSON s validací polí, souřadnice se správnými polokoulemi (N/S, E/W (V v rumunštině); dříve pevné „°N/°E“, i pro záporné hodnoty) a odkaz „mapa“, zpráva o prázdném archivu s návodem, `aria-label` na emoji tlačítkách, dialog s fokusem a Esc, toast jako oblast `status`. CSP: hash přepočítán. Snímek obrazovky aktualizován.

### 11. října 2026
- Verze 1.0.1 (v titulku, na úvodní obrazovce a v komentáři v kódu).
- Přístupnost: hlavička (`<header>` s `<h1>`), `<main>` a widget podpory jako landmark; axe-core hlásí 0 porušení při 1280 a 360 px.
- Pilulka Buy Me a Coffee již nezakrývá lištu tlačítek (AUDIO, TORȚĂ, NFC, ARHIVĂ): je vpravo uprostřed hledáčku a na úzké obrazovce začíná sbalená.
- Tlačítko „ACTIVARE COMPLETĂ“ po aktivaci zůstávalo na „⏳...“: nyní zobrazí „✓ ACTIV“.
- Zabezpečení: 15 inline obsluh `onclick` bylo nahrazeno delegovanou obsluhou; CSP používá pro skript hash SHA-256, bez `'unsafe-inline'` v `script-src`.

## Licence

MIT — viz soubor LICENSE

## Audit

2026-10-10: ověřeno, že kód neobsahuje `fetch`/XHR/WebSocket ani externí zdroje (se simulovanými oprávněními žádné síťové požadavky). Název aplikace v rozhraní a v databázi (`ASFAN_FO`) obsahuje „ASFAN“; nebyl změněn. Opraveno blokované přibližování (viewport), kontrast a skrytý fokusovatelný prvek.

## Autor

Alexio — Alexandru-Ionuț Chiuță. Kontakt: alexio@trom.tf

## Souhrn

Field Observer je terénní nástroj pro mobilní zařízení v jediném souboru, v rumunském jazyce: živé GPS, kompas, pohyb, okolní světlo, hladina zvuku, kamera s detekcí QR/čárových kódů, svítilna a NFC, plus uložené terénní záznamy (databáze IndexedDB `ASFAN_FO`) s poznámkami, fotografií a zvukem, export JSON a sdílení. Žádné síťové požadavky (CSP connect-src 'self'). Licence MIT.

Nově v 1.1.0: záznam stopy GPS (pouze v popředí), export GPX 1.1 záznamů a stop, archivní balíček `.fff.json` (export/import), kód QR pro každý záznam (poloha geo: nebo krátký text), náhled tisku archivu a dialog „Transparentnost“. Uživatelské rozhraní zůstává pouze rumunské. Sada nepřidává žádné síťové požadavky.
