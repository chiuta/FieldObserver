# Field Observer

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.4.3 · **Posledná aktualizácia:** 2026-11-22

**Stav:** stabilná · **Offline:** úplne

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Terénny pozorovateľ vo vašom telefóne: GPS, kompas, pohyb, svetlo, zvuk, kamera, NFC a lokálne uložené záznamy.

**Živá aplikácia:** https://chiuta.github.io/FieldObserver/

![Snímka obrazovky](screenshot.en.png)

## Čo to je

ASFAN Field Observer (v1.2.0) je jednosúborová aplikácia určená pre telefóny, ktorá zobrazuje údaje zo senzorov zariadenia v reálnom čase a umožňuje ukladať terénne „záznamy" (údaje senzorov, poznámka, fotografia, zvukový záznam). Rozhranie má 8 jazykov (RO, EN, FR, IT, ES, PT, DE, HU).

## Funkcie

- Stavový riadok: hodiny, svetlo (lux), sieť, úroveň batérie, súradnice GPS.
- Tlačidlo „▶ ACTIVARE COMPLETĂ", ktoré vyžiada potrebné oprávnenia jedným gestom; „RESET PERMISIUNI" na opätovné spustenie; „CONTINUĂ FĂRĂ CAMERĂ" otvorí aplikáciu aj vtedy, keď kamera/mikrofón nie sú dostupné (počítač, file://).
- Hľadáčik kamery (zadná/predná kamera; dvojité ťuknutie prepína kameru) s grafickým prekrytím.
- Panely: **BUSOLĂ** (azimut a smer), **MIȘCARE** (zrýchlenie m/s², uhlová rýchlosť °/s), **AUDIO** (úroveň v dB), **LUMINĂ** (lux, ak senzor existuje), **BATERIE**, **REȚEA**.
- Tlačidlá: START (kamera), **FOTO**, **AUDIO** (nahrávanie), **TORȚĂ** (ak to zariadenie umožňuje), **NFC**, **SALVARE**, **ARHIVĂ**.
- Detekcia kódov QR / EAN-13 / Code 128 / Data Matrix / Aztec v obraze z kamery, ak prehliadač podporuje `BarcodeDetector`.
- Pole pre poznámku s hlasovým diktovaním (`ro-RO`, ak prehliadač ponúka rozpoznávanie reči), hlasové potvrdenia („Raport salvat") a vibrácie.
- Wake Lock na udržanie obrazovky zapnutej, ak je dostupný.
- Archív záznamov: prezeranie fotografií, prehrávanie zvuku, zdieľanie (Web Share alebo kopírovanie do schránky), sťahovanie JSON, mazanie; vyhľadávanie podľa poznámky/dátumu, export celého archívu (JSON s fotografiou/zvukom) alebo tabuľky (CSV, bez médií), import predtým exportovaného JSON (polia sa overujú), súradnice s N/S a E/W (V v rumunčine) a odkaz „mapa" (`geo:`, otvorí mapovú aplikáciu telefónu), Esc zatvorí panel.

## Nové funkcie (1.1.0)

- **Stopa GPS** (tlačidlo 🥾 TRASEU v spodnom paneli): zaznamenáva polohy, kým je stránka otvorená a aktívna. Bod sa pridá najmenej 5 m od predchádzajúceho a polohy s presnosťou horšou ako 100 m sa ignorujú; limit je 50 000 bodov na stopu. Stopa sa postupne ukladá do IndexedDB (úložisko `tracks`). **Obmedzenie:** prehliadače neposkytujú GPS stránke na pozadí ani pri vypnutej obrazovke; v takom prípade za dané obdobie body chýbajú (nič sa neinterpoluje).
- **Export GPX 1.1** (archív → ⬇ GPX): polohy záznamov sa stanú bodmi (`wpt`, s nadmorskou výškou, časom, poznámkou, azimutom a presnosťou v popise) a stopy sa stanú `trk`/`trkseg`. Otvorí sa v každom mapovom alebo GPS programe, ktorý číta GPX. Záznamy bez GPS sa vynechávajú (žiadne súradnice sa nevymýšľajú).
- **Balík `.fff.json`** (archív → ⬇ .fff.json): celý archív (záznamy s fotografiou/zvukom a stopy) v súbore vo formáte `fff-bundle`, ktorý možno importovať aj z archívu (⬆ IMPORT, ktorý teraz akceptuje aj tento formát; kontroluje sa `app`). **Poznámka:** záloha v okne „Transparentnosť" súpravy funguje iba s `localStorage` a aplikácia ho nepoužíva; pre archív použite tlačidlá v paneli Archív.
- **Kód QR na zázname** (▦ QR pri každom zázname): kód obsahuje buď polohu (`geo:lat,lon`, ktorú telefón otvorí v mapovej aplikácii), alebo krátky text s dátumom, polohou, azimutom a poznámkou (prvých 300 znakov). Generuje sa lokálne.
- **Tlač** (archív → 🖨 TIPĂREȘTE): čistý zoznam, biele pozadie, bez tlačidiel a bez fotografií.
- **Transparentnosť** (archív → ℹ TRANSPARENȚĂ): štandardné okno „trade-free" so sieťou (0 externých požiadaviek), úložiskom, oprávneniami a overením súboru pomocou SHA-256.

Rozhranie má 8 jazykov (RO, EN, FR, IT, ES, PT, DE, HU); preklady iné ako rumunský sú automatické a rodení hovoriaci ich neoverili.

## Súprava „fff-kit"

Moduly vložené do `index.html`: `core`, `label`, `bundle`, `qr` (generátor kódov QR, bez siete). Bez nich aplikácia funguje rovnako, ale bez tlačidla QR a bez okna Transparentnosť (testované). Súbor `app.json` popisuje sieť, oprávnenia a SHA-256 súboru.

## Testy

`node tests/fff-r8.test.mjs` (Playwright, sieť zablokovaná): stopa so simulovanými polohami cez testovací kontext (skutočné geolokačné API prehliadača), GPX (správne vytvorený XML, špeciálne znaky), balík `.fff.json` (export, import, odmietnutie cudzieho balíka), kód QR dekódovaný späť dekodérom súpravy, tlač, axe-core 0 porušení (vrátane dialógov), 360 px, bez súpravy.

## Používateľská príručka

1. Otvorte stránku v telefóne cez **HTTPS** alebo `localhost` (kamera nefunguje cez nezabezpečené HTTP; aplikácia zobrazí upozornenie).
2. Stlačte „▶ ACTIVARE COMPLETĂ" a udeľte oprávnenia (poloha, kamera, mikrofón, senzory pohybu/orientácie).
3. Sledujte panely BUSOLĂ, MIȘCARE, AUDIO, LUMINĂ, BATERIE, REȚEA.
4. Stlačte „START" pre kameru; dvojité ťuknutie na obraz prepne kameru. Použite „FOTO", „AUDIO" (spustenie/zastavenie nahrávania) a „TORȚĂ".
5. Napíšte poznámku do textového poľa (alebo ju nadiktujte tlačidlom mikrofónu).
6. Stlačte „SALVARE": záznam (čas, GPS, orientácia, pohyb, svetlo, batéria, sieť, poznámka, posledná fotografia / zvukový záznam) sa uloží lokálne. Ak je databáza nedostupná alebo uloženie zlyhá, stiahne sa súbor JSON.
7. „ARHIVĂ" zobrazí zoznam záznamov; z neho ich možno vyhľadávať, prezerať, zdieľať, sťahovať (JSON), mazať, exportovať všetko (JSON/CSV) alebo importovať predtým exportovaný JSON.
8. „◈ NFC" spustí čítanie značiek NFC (ak prehliadač podporuje Web NFC).

## Súkromie a sieť

- **Lokálne úložisko:** IndexedDB, databáza `ASFAN_FO` (verzia 3), úložiská `recs` (záznamy vrátane fotografie a zvuku) a `tracks` (stopy GPS, od 1.1.0; stará databáza sa aktualizuje automaticky, záznamy zostávajú). `localStorage` sa nepoužíva.
- **Sieť:** aplikácia neobsahuje volania `fetch` a má politiku CSP s `connect-src 'self'`; nekontaktuje servery tretích strán. Odkaz „Coffee" sa otvorí iba po kliknutí.
- Poznámka: hlasové diktovanie používa funkciu rozpoznávania reči prehliadača, ktorá v niektorých prehliadačoch (napr. Chrome) môže odosielať zvuk službe výrobcu prehliadača; aplikácia to nekontroluje.
- **Citlivé údaje:** záznamy obsahujú polohu GPS, fotografie, zvukové záznamy a poznámky uložené nešifrované v IndexedDB na zariadení; tlačidlo „SHARE" a sťahovanie JSON ich môžu dostať mimo aplikácie. Vymazanie údajov stránky odstráni archív; pre zálohu exportujte JSON. Na zdieľanom alebo stratenom telefóne môže záznamy prečítať ktokoľvek s prístupom k profilu prehliadača.
- Žiadna analytika.

## Lokálne použitie / offline

Stiahnite `index.html` a otvorte ho cez `localhost` (napr. `python3 -m http.server 8080`) alebo z HTTPS hostiteľa; senzory a kamera vyžadujú zabezpečený kontext. Internet nie je potrebný. Dostupnosť senzorov závisí od zariadenia a prehliadača.

## Export Darwin Core (GBIF) a iNaturalist

Z Archívu: **⬇ Darwin Core** a **⬇ iNaturalist** (CSV, UTF-8, bez BOM).

- **Darwin Core** (pre GBIF / IPT / validátor GBIF): `occurrenceID` (`urn:fieldobserver:<moment>`), `basisOfRecord=HumanObservation`, `occurrenceStatus=present`, `eventDate` (ISO 8601, UTC), `decimalLatitude`, `decimalLongitude`, `geodeticDatum=EPSG:4326`, `coordinateUncertaintyInMeters` (presnosť GPS), `minimumElevationInMeters`/`maximumElevationInMeters` (výška GPS), `scientificName` (**prázdne**), `recordedBy` (prázdne), `occurrenceRemarks` (poznámka), `associatedMedia` (prázdne), `datasetName`, `dynamicProperties` (JSON s azimutom, výškovým uhlom, lux, batériou).
- **iNaturalist** číta prvých 8 stĺpcov CSV **podľa pozície** (názvy hlavičiek sa ignorujú): Taxon name, Date observed, Description, Place name, Latitude, Longitude, Tags, Geoprivacy. Súbor dodržiava toto poradie; dátum nesie miestny posun UTC.
- **Dôležité:** aplikácia nezachytáva druh, takže `scientificName` / „Taxon name" sú prázdne; vyplňte ich (napr. v tabuľkovom procesore) pred nahraním, inak GBIF/iNaturalist nemôže pozorovanie priradiť k taxónu. Poznámky začínajúce `=`, `+`, `-`, `@` dostanú na začiatok apostrof (ochrana pred vzorcami tabuľkového procesora).
- **Fotografie: v exporte ZIP (v2.2.0), nie v CSV.** V CSV nie sú zahrnuté (boli by to obrovské obrázky base64, ktoré GBIF neakceptuje ako `associatedMedia`); zostávajú v exporte JSON / `.fff.json`. Skutočný Darwin Core Archive s rozšírením Simple Multimedia (meta.xml) stále nie je implementovaný; export ZIP ním nie je.
- Kompatibilita s externými službami bola testovaná iba na štruktúre súboru, nie na skutočných nahraniach; skontrolujte výsledok vo validátore GBIF / na importnej stránke iNaturalist.

## Export ZIP s fotografiami a zvukom (v2.2.0)

Z Archívu: **⬇ ZIP + media** vytvorí ZIP (bez kompresie, CRC-32) so súborom `occurrence.csv` (Darwin Core), fotografiami a zvukovými záznamami ako súbormi v `media/` a súborom `LEAME-README.txt` (RO + EN). Stĺpec `associatedMedia` obsahuje relatívne cesty oddelené ` | `. ZIP bol overený pomocou `zipfile` v Pythone (CRC) a bajty médií pomocou SHA-256 voči IndexedDB (`tests/zip-media.test.mjs`).

**Obmedzenia (nesimulované):**
- NIE JE to Darwin Core Archive (bez `meta.xml`/`eml.xml`); GBIF očakáva verejné adresy URL pre multimédiá, takže relatívne cesty sa tam nedajú priamo spracovať. Netestované s GBIF.
- `scientificName` zostáva prázdne: aplikácia nezachytáva druh (znamenalo by to zmenu schémy).
- Čistý CSV Darwin Core sa nemení (bez médií). Nové popisky v fr/it/es/pt/de/hu sú strojové preklady, označené ako také.

## História / Zoznam zmien

### 2.2.0 — 2026-10-27
- Export ZIP s fotografiami a zvukom ako súbormi (nie Darwin Core Archive).

- **2.1.0 — 2026-10-27:** export **Darwin Core** (GBIF) a CSV **iNaturalist** z Archívu (fotografie: plánované); riadky Stav/Offline; CHANGELOG.md (predchádzajúca: v2.0.0).

### 1.3.7 — 2026-10-23

- Oprava: import balíka .fff.json, ktorého vnútorný obsah je `null`, už nevyvolá neodchytenú výnimku (teraz hlási „žiadne platné záznamy"); hash CSP prepočítaný.

### 1.3.6 — 2026-10-23
- Natívne alert/confirm/prompt nahradené prístupnými, preloženými dialógmi FFF.dialog (fff-kit 1.2.0).

### 1.3.4 — 2026-10-22

fff-kit 1.1.4: dotykové plochy a minimálna veľkosť textu. Dotykové plochy/text opravené v aplikácii.

### 1.3.3 — 2026-10-22
- Prístupnosť: jasný indikátor zamerania na paneli poznámok (kontrast aspoň 3:1).

### 1.3.2 — 2026-10-22

fff-kit 1.1.2: PBKDF2 s 600 000 iteráciami, ochrana proti clickjackingu.

### 1.3.1 — 2026-10-22
- GPS sa už nevyžaduje pri otvorení aplikácie: výzva na oprávnenie polohy sa zobrazí pri prvej interakcii (alebo okamžite, ak už bolo udelené).
- Potvrdenie zmazania záznamu je preložený modálny dialóg namiesto confirm() prehliadača.
- Prístupnosť: pole poznámok a pole importu archívu majú teraz názvy oznamované čítačkami obrazovky.
- Mobil: text má aspoň 12 px a tlačidlá a polia majú väčšie dotykové plochy na úzkych obrazovkách.

### 18. október 2026 — verzia 1.2.0
- Nové: „↗ Bolta" (obloha na polohe GPS: naživo v paneli GPS; v archíve pri nových záznamoch na mieste a v čase záznamu). Nové záznamy uchovávajú okamih UTC (`t`), používaný aj v GPX. Poloha v odkaze je zaokrúhlená na ~1 km.

### 14. október 2026 — verzia 1.1.0
- Nové: stopa GPS, export GPX 1.1, balík `.fff.json` (export/import), kód QR na zázname (poloha alebo text), tlač archívu, okno „Transparentnosť" (fff-kit: core, label, bundle, qr). Databáza IndexedDB prechádza na verziu 3 (nové úložisko `tracks`). Nové testy: `tests/fff-r8.test.mjs`. CSP: hash skriptu prepočítaný.

### 12. október 2026 — verzia 1.0.4
- 1.0.4 — 2026-10-12: verzia a dátum poslednej aktualizácie sa zobrazujú v aplikácii

### 11. október 2026 (tretí prechod) — verzia 1.0.3
- Export CSV: stĺpec `baterie_pct` zapisoval zlomok 0–1 (1 pre 100 %); teraz zapisuje percentá (100).
- Aktivačná obrazovka už neblokuje aplikáciu, keď kamera nie je dostupná (file://, počítač): tlačidlo „CONTINUĂ FĂRĂ CAMERĂ". CSP: hash prepočítaný.

### 11. október 2026 (druhý prechod) — verzia 1.0.2
- Archív: vyhľadávanie, úplný export JSON a CSV (bunky chránené pred interpretáciou ako vzorce), import JSON s overovaním polí, súradnice so správnymi pologuľami (N/S, E/W (V v rumunčine); predtým pevné „°N/°E", aj pri záporných hodnotách) a odkaz „mapa", správa o prázdnom archíve s návodom, `aria-label` na tlačidlách s emoji, dialóg so zameraním a Esc, toast ako oblasť `status`. CSP: hash prepočítaný. Snímka obrazovky aktualizovaná.

### 11. október 2026
- Verzia 1.0.1 (v titulku, na úvodnej obrazovke a v komentári v kóde).
- Prístupnosť: hlavička (`<header>` s `<h1>`), `<main>` a miniaplikácia podpory ako orientačný bod; axe-core hlási 0 porušení pri 1280 a 360 px.
- Pilulka Buy Me a Coffee už neprekrýva panel tlačidiel (AUDIO, TORȚĂ, NFC, ARHIVĂ): je vpravo, v strede hľadáčika, a na úzkej obrazovke začína zbalená.
- Tlačidlo „ACTIVARE COMPLETĂ" zostávalo na „⏳..." po aktivácii: teraz zobrazuje „✓ ACTIV".
- Bezpečnosť: 15 inline obsluh `onclick` bolo nahradených delegovanou obsluhou; CSP používa hash SHA-256 pre skript, bez `'unsafe-inline'` v `script-src`.

## Licencia

MIT — pozri súbor LICENSE

## Audit

2026-10-10: overené, že kód neobsahuje `fetch`/XHR/WebSocket ani externé zdroje (so simulovanými oprávneniami žiadne sieťové požiadavky). Názov aplikácie v rozhraní a v databáze (`ASFAN_FO`) obsahuje „ASFAN"; nebol zmenený. Opravené zablokované približovanie (viewport), kontrast a skrytý zamerateľný prvok.

## Autor

Alexio — Alexandru-Ionuț Chiuță. Kontakt: alexio@trom.tf

## English summary

Field Observer je jednosúborový mobilný terénny nástroj v rumunskom jazyku: GPS naživo, kompas, pohyb, okolité svetlo, úroveň zvuku, kamera s detekciou QR/čiarových kódov, baterka a NFC, plus uložené terénne záznamy (databáza IndexedDB `ASFAN_FO`) s poznámkami, fotografiou a zvukom, exportom JSON a zdieľaním. Žiadne sieťové požiadavky (CSP connect-src 'self'). Licencia MIT.

Nové v 1.1.0: záznam stopy GPS (iba v popredí), export GPX 1.1 záznamov a stôp, archívny balík `.fff.json` (export/import), kód QR pre každý záznam (poloha geo: alebo krátky text), tlačový pohľad archívu a dialóg „Transparentnosť". Rozhranie zostáva iba v rumunčine. Súprava nepridáva žiadne sieťové požiadavky.
