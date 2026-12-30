# Field Observer

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versia:** 2.4.3 · **Ancaj nevo ratyardini:** 2026-11-22

**Statusi:** stabilno · **Offline:** kompletno

Limbi le interfejsoski: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Dikhutno pe teren ando telefoni: GPS, busola, mishkimos, luminya, zuralipe le glasosko, kamera, NFC thaj raporturi ikerde lokalno.

**Aplikacia pe linija:** https://chiuta.github.io/FieldObserver/

![Screenshot](screenshot.en.png)

## So si

ASFAN Field Observer (v1.2.0) si jekh aplikacia ando jekh file, keri pala telefonura, savi sikavel ando chacho vaxt le datura le senzorendar le aparatosqe thaj te ikeras "raporturi" katar o teren (datura katar senzorura, nota, fotografia, audio-zapisi). O interfejsi si ando 8 limbi (RO, EN, FR, IT, ES, PT, DE, HU).

## Funkcii

- Bara le statusosqi: ceasi, luminya (lux), rjeca, nivelo le bateriako, koordinati GPS.
- O buton "▶ ACTIVARE COMPLETĂ" so manglol e trebuintsa permisii ando jekh gesto; "RESET PERMISIUNI" te ashares palpale; "CONTINUĂ FĂRĂ CAMERĂ" putrel e aplikacia vi kana e kamera/o mikrofoni si nane (desktop, file://).
- Vizoro le kameraki (palutni/anglutni kamera; duj dromes dabyardo bishalel e kamera), jekhe grafikane ovrelaj.
- Paneluri: **BUSOLĂ** (azimuto thaj direkcia), **MIȘCARE** (akseleracia m/s², zuralipe le uglosko °/s), **AUDIO** (nivelo ando dB), **LUMINĂ** (lux, te si senzori), **BATERIE**, **REȚEA**.
- Butonura: START (kamera), **FOTO**, **AUDIO** (zapisi), **TORȚĂ** (te dozvolinel o aparati), **NFC**, **SALVARE**, **ARHIVĂ**.
- Arakhipe le kodengo QR / EAN-13 / Code 128 / Data Matrix / Aztec ando chitrimos le kameraki, kaj o brauzeri sustinel `BarcodeDetector`.
- Than le notako le glasosko diktarimasa (`ro-RO`, te o brauzeri del glasosko pindjaripe), glasosko dikhipe ("Raport salvat") thaj vibracia.
- Wake Lock te ikerel o ekrani aprindo, kaj si.
- Arhiva le raporturengi: dikhipe le fotografiengo, ashunipe le audio-zapisengo, kidipe (Web Share vai kopiripe ando clipboard), thodipe (download) JSON, mekhipe; rodipe pala nota/data, exporto le sasti arhivako (JSON jekhe fotografiasa/audio) vai le tabelako (CSV, bi media), importo le JSON-ko angleder exportime (le jekhe phuvyen verificime), koordinati le N/S thaj E/W (V ando romanipe) thaj linko "harta" (`geo:`, putrel e aplikacia le hartengi le telefonosko), Esc phandel o panelo.

## Neve funkcii (1.1.0)

- **Trasa GPS** (o buton 🥾 TRASEU ando tele bara): zapisinel le pozicii dok e patrin ristil putrdi thaj aktivno. Jekh punkto si thodino kam 5 m dur katar o angluno thaj le pozicii le akuratetasa maj bari katar 100 m si nashtisarde; o limito si 50.000 punkturi pe jekh trasa. E trasa si ikerdi pe kotor ando IndexedDB (o magazino `tracks`). **Limito:** o brauzeri na del GPS la patrinake ando fundo vai kana o ekrani si phandlo; ando kodo intervalo si te naj punkturi (khanchi na si interpolisardo).
- **Exporto GPX 1.1** (arhiva → ⬇ GPX): le pozicii le raporturengi ovel punkturi (`wpt`, altitudasa, vaxtosa, notasa, azimutosa thaj akuratetasa ando fuzhipe), thaj le trasi ovel `trk`/`trkseg`. Putrel ande sa e programi le hartengi vai GPS so cititinel GPX. Le raporturi bi GPS si nashtisarde (nisave koordinati na si artisarde).
- **Pachet `.fff.json`** (arhiva → ⬇ .fff.json): e sasti arhiva (raporturi, fotografiasa/audiosa, thaj trasi) ando file le formatosko `fff-bundle`, importabilno vi andi arhiva (⬆ IMPORT, savo akana primisarel vi kado format; `app` si verificimo). **Nota:** o backup andi fereastra "Transparență" le kitosko kerel buti numai le `localStorage`, thaj e aplikacia na ushtyarel les; ande arhiva ushtyaren le butonura andi panelo Arhiva.
- **Kodo QR pe jekh raport** (▦ QR pe sako raport): o kodo ikerel vi e pozicia (`geo:lat,lon`, so o telefoni putrel ando aplikacia le hartengi), vi jekh cikno tekstosko le datasa, poziciasa, azimutosa thaj notasa (angluni 300 semne). Kerdo lokalno.
- **Tiparipe** (arhiva → 🖨 TIPĂREȘTE): jekh chistimo lista, parno fundo, bi butonura thaj bi fotografii.
- **Transparencia** (arhiva → ℹ TRANSPARENȚĂ): o standardno "trade-free" prozoro la rjecasa (0 avrial mangipe), ikeripe, permisii thaj verificipe le file-eskoro prin SHA-256.

O interfejsi si ando 8 limbi (RO, EN, FR, IT, ES, PT, DE, HU); le fordipe avre katar o romanipe si automatike thaj na si verificime katar nativne vorbitorura.

## Kitosko "fff-kit"

Modulura ande `index.html`: `core`, `label`, `bundle`, `qr` (generatori QR kodosko, bi rjeca). Lenge bi, e aplikacia kerel buti sar sas, numai bi buton QR thaj bi fereastra Transparență (testisardo). O file `app.json` ramol e rjeca, le permisii thaj o SHA-256 le file-esko.

## Testuri

`node tests/fff-r8.test.mjs` (Playwright, rjeca phandli): trasa le simulime poziciasa prin kontekstosko le testosko (o chacho API le brauzereskoro le geolokaciako), GPX (XML kerdo shukar, specialne semne), pachet `.fff.json` (exporto, importo, regetosko le avrial pachetosko), kodo QR palpale dekodisardo le dekoderosa le kitosko, tiparipe, axe-core 0 greshale (vi le dialogura), 360 px, bi kit.

## Ghid le tryvdosko

1. Putren e patrin ando telefoni, prin **HTTPS** vai `localhost` (e kamera na kerel buti prin HTTP bi siguripe; e aplikacia sikavel jekh upozorinipe).
2. Daben "▶ ACTIVARE COMPLETĂ" thaj den le permisii (pozicia, kamera, mikrofoni, senzorura le mishkimaskere/orientaciake).
3. Dikhen le panelura BUSOLĂ, MIȘCARE, AUDIO, LUMINĂ, BATERIE, REȚEA.
4. Daben "START" vaš e kamera; duj dromes dabyardo pe chitrimos bishalel e kamera. Rodin "FOTO", "AUDIO" (start/stop zapisi) thaj "TORȚĂ".
5. Rakhen jekh nota ando than le tekstosko (vai diktarisaren la prin buton le mikrofonosko).
6. Daben "SALVARE": o raport (vaxt, GPS, orientacia, mishkimos, luminya, bateria, rjeca, nota, palutni fotografia / audio-zapisi) si ikerdo lokalno. Te e baza le datenqi naj vai e ikeripe nashti, jekh file JSON si thodino (download).
7. "ARHIVĂ" sikavel le raporturen; andar late shaj rodes, dikhes, kides, thodes (JSON), mekhes len, exportines sa (JSON/CSV) vai importines jekh JSON angleder exportime.
8. "◈ NFC" shuzharel o cititipe le NFC tagurengo (kaj o brauzeri sustinel Web NFC).

## Privatnost thaj rjeca

- **Lokalno ikeripe:** IndexedDB, e baza `ASFAN_FO` (versia 3), le magazini `recs` (raporturi, vi fotografia thaj audio) thaj `tracks` (trasi GPS, katar 1.1.0; e purani baza si ushtyardi korkori, le raporturi ristin). `localStorage` na si tryvdo.
- **Rjeca:** e aplikacia naj la nisavo `fetch` thaj si la politika CSP `connect-src 'self'`; na vorbil le avre hostensa. O linko "Coffee" putrel numai pe dabyaripe.
- Nota: o diktaripe le glasosko tryvel e funkcia le brauzereskiri le glasosko pindjaripeski, savi ande vareso brauzerura (e.g. Chrome) shaj bichhalel audio ando servisi le brauzereskere kerdyarnesko; e aplikacia na kontrolil kado.
- **Senzitivne datura:** le raporturi ikerel e GPS pozicia, fotografii, audio-zapisi thaj nota, ikerde bi shifrimos ando IndexedDB pe aparati; o buton "SHARE" thaj o JSON download shaj len lasha andar e aplikacia. Le datura le sajtosqe mekhipe mekhel e arhiva; exportin JSON vaš backup. Pe jekh telefoni kidino vai nasul, le raporturi shaj ovel cititime katar sako kon si leste access ando profili le brauzereskoro.
- Naj analitika.

## Lokalno / offline tryvdo

Thoden `index.html` thaj putren les prin `localhost` (e.g. `python3 -m http.server 8080`) vai katar jekh HTTPS host; le senzorura thaj e kamera mangen siguro kontekstos. Naj trebuintsa internet. O ladzhipe le senzorengo trobul katar e aparati thaj o brauzeri.

## Exporto Darwin Core (GBIF) thaj iNaturalist

Andar e Arhiva: **⬇ Darwin Core** thaj **⬇ iNaturalist** (CSV, UTF-8, bi BOM).

- **Darwin Core** (vaš GBIF / IPT / le validatori le GBIF-esko): `occurrenceID` (`urn:fieldobserver:<moment>`), `basisOfRecord=HumanObservation`, `occurrenceStatus=present`, `eventDate` (ISO 8601, UTC), `decimalLatitude`, `decimalLongitude`, `geodeticDatum=EPSG:4326`, `coordinateUncertaintyInMeters` (akuratetasa le GPS-eskiri), `minimumElevationInMeters`/`maximumElevationInMeters` (altituda le GPS-eskiri), `scientificName` (**chuchi**), `recordedBy` (chuchi), `occurrenceRemarks` (e nota), `associatedMedia` (chuchi), `datasetName`, `dynamicProperties` (JSON azimutosa, uglosa le uchipeskere, lux, bateria).
- **iNaturalist** cititinel le anglune 8 kolone le CSV-eskere **pala than** (le anavi le kapitoskere si na dikhle): Taxon name, Date observed, Description, Place name, Latitude, Longitude, Tags, Geoprivacy. O file lel kadava ordini; e data ikerel le lokalno UTC offset.
- **Important:** e aplikacia na ikerel e specia, vaš kodja `scientificName` / "Taxon name" si chuche; pherren len (e.g. ande jekh tabela) angla te thoden len opre, aver GBIF/iNaturalist nashti phandel e dikhipe le taksonosa. Le nota so shaj pe `=`, `+`, `-`, `@` lel angle jekh apostrofo (arakhipe katar formuli ande tabela).
- **Fotografii: ando exporto ZIP (v2.2.0), na ando CSV.** Von na si ande CSV (ela bare base64 chitrimata, na primime katar GBIF sar `associatedMedia`); von achen ando exporto JSON / `.fff.json`. Jekh chacho Darwin Core Archive le extensia Simple Multimedia (meta.xml) nashti si kerdo; o exporto ZIP na si jekh.
- E kompatibilitas le avrial servisensa sas testisardi numai pe e struktura le file-eskiri, na pe chache thodipe; dikhen e rezultato ando validatori le GBIF-eskoro / ando pagina le importoski le iNaturalist.

## Exporto ZIP fotografiasa thaj audiosa (v2.2.0)

Andar e Arhiva: **⬇ ZIP + media** kerel jekh ZIP (stored, CRC-32) le `occurrence.csv` (Darwin Core), le fotografii thaj audio-zapisi sar file-uri ando `media/`, thaj `LEAME-README.txt` (RO + EN). E kolona `associatedMedia` ikerel relativne drumurya xutyarde katar ` | `. O ZIP sas verificimo le `zipfile` katar Python (CRC) thaj le baitura le media prin SHA-256 pala IndexedDB (`tests/zip-media.test.mjs`).

**Limite (na simulime):**
- Na si Darwin Core Archive (bi `meta.xml`/`eml.xml`); GBIF mangel publike URL vaš multimedia, vaj relativne drumurya nashti si primime iranes. Na testisardo le GBIF.
- `scientificName` ashel chuchi: e aplikacia na ikerel e specia (ela jekh nevi schema).
- O chisto Darwin Core CSV na ankerdyilo (bi media). Neve etiketi ande fr/it/es/pt/de/hu si mashinake fordipe, markime.

## Istoria / Changelog

### 2.2.0 — 2026-10-27
- Exporto ZIP fotografiasa thaj audiosa sar file-uri (na Darwin Core Archive).

- **2.1.0 — 2026-10-27:** Exporto **Darwin Core** (GBIF) thaj CSV **iNaturalist** andar e Arhiva (fotografii: planuime); rindyi Status/Offline; CHANGELOG.md (angluno: v2.0.0).

### 1.3.7 — 2026-10-23

- Fix: o importo le bundleskoro .fff.json savesko pashutno kontinutos si `null` na shudel nasul jekh na-chiptino exceptia (akana phenel "nane valide inregistrimata"); hash CSP palpale xasardo.

### 1.3.6 — 2026-10-23
- Alert/confirm/prompt le brauzereskere ale ashtyarde le dialogurensa FFF.dialog, xasuarde thaj fordime (fff-kit 1.2.0).

### 1.3.4 — 2026-10-22

fff-kit 1.1.4: tintsi le atingeribaske thaj minimalno shaipe le tekstosko. Atingeribaske/tekst thode ande aplikacia.

### 1.3.3 — 2026-10-22
- Accesibilitate: chisto fokus ring pe bara le notengi (kontrast kam 3:1).

### 1.3.2 — 2026-10-22

fff-kit 1.1.2: PBKDF2 le 600.000 iteraciensa, arakhipe anti-clickjacking.

### 1.3.1 — 2026-10-22
- E GPS na si mangli kana putrel e aplikacia: o pitipe le permisiako le poziciako ale kana si e angluni interakcia (vai ekhatar te sas dino).
- O kinipe le mekhipeskoro le inregistrimatesko si jekh modalno dialogo, fordisardo, ande than le browser confirm().
- Accesibilitate: o than le notengo thaj o than le importosko le arhivako si len akana anava so le ashunen le ekranski cititorura.
- Mobil: o tekstos si kam 12 px thaj le butonura thaj le thana si len maj baro than vaš atingeribe pe cine ekranura.

### 18 oktobro 2026 — versia 1.2.0
- Nevo: "↗ Bolta" (o cheri pe e GPS pozicia: pe dzhivdo ande bara GPS; ande arhiva, vaš nevo raporturi, ando than thaj ando vaxt le raportosko). Le nevo raporturi ikeren e UTC vaxt (`t`), tryvdo vi ando GPX. E pozicia ando linko si zaokrugli pasha 1 km.

### 14 oktobro 2026 — versia 1.1.0
- Nevo: trasa GPS, exporto GPX 1.1, pachet `.fff.json` (exporto/importo), kodo QR pe jekh raport (pozicia vai tekstos), tiparipe le arhivako, e fereastra "Transparență" (fff-kit: core, label, bundle, qr). E baza IndexedDB zhal ando versia 3 (nevo magazino `tracks`). Nevo testuri: `tests/fff-r8.test.mjs`. CSP: hash le scriptosko palpale xasardo.

### 12 oktobro 2026 — versia 1.0.4
- 1.0.4 — 2026-10-12: e versia thaj e data le ancaj nevo ratyardinipeski si sikade ando aplikacia

### 11 oktobro 2026 (trito pasajo) — versia 1.0.3
- Exporto CSV: e kolona `baterie_pct` ramolas e fraktia 0–1 (1 vaš 100%); akana ramol o procento (100).
- O ekrani le aktivaciako na phandel maj e aplikacia kana e kamera naj (file://, desktop): o buton "CONTINUĂ FĂRĂ CAMERĂ". CSP: hash palpale xasardo.

### 11 oktobro 2026 (dujto pasajo) — versia 1.0.2
- Arhiva: rodipe, sasto exporto JSON thaj CSV (le kelii arakhle katar interpretisaripe sar formuli), importo JSON verificime pe le phuvyen, koordinati le chache emisfere (N/S, E/W (V ando romanipe); angleder jekh fiksno "°N/°E", vi vaš negative valori) thaj jekh linko "harta", mesaji vaš chuchi arhiva le ghidipeha, `aria-label` pe le butonura le emojinengere, dialogo le fokusosa thaj Esc, toast sar regiuni `status`. CSP: hash palpale xasardo. Screenshot nevo.

### 11 oktobro 2026
- Versia 1.0.1 (ando titlo, ando ekrani le startosko thaj ando komentari le kodosko).
- Accesibilitate: header (`<header>` le `<h1>`), `<main>` thaj e vidzheta le sprijinosko sar landmark; axe-core sikavel 0 greshale pe 1280 thaj 360 px.
- E pilula Buy Me a Coffee na pokrel maj e bara le butonengi (AUDIO, TORȚĂ, NFC, ARHIVĂ): si pe i dzhambi, ando maškar le vizorosko, thaj pe cino ekrani ashel phandlo.
- O buton "ACTIVARE COMPLETĂ" ashilo pe "⏳..." pala aktivacia: akana sikavel "✓ ACTIV".
- Siguripe: le 15 inline handlerura `onclick` ale ashtyarde jekhe delegisime handlerosa; CSP tryvel jekh hash SHA-256 vaš e script, bi `'unsafe-inline'` ande `script-src`.

## Licenca

MIT — dikhen o file LICENSE

## Audito

2026-10-10: verificime kaj o kodo na ikerel `fetch`/XHR/WebSocket vai avrial resursi (le simulime permisiensa, naj rjeca-mangipe). O anav le aplikaciako ando interfejsi thaj ando baza (`ASFAN_FO`) ikerel "ASFAN"; na sas ashtyardo. Ashtyardo o phandlo zoom (viewport), o kontrast thaj jekh garuvdo element so shaj lel fokus.

## Autori

Alexio — Alexandru-Ionuț Chiuță. Kontakto: alexio@trom.tf

## Rezumato ando englezitko

Field Observer si jekh mobilno instrumento pe teren ando jekh file, ando romanipe: GPS ando chacho vaxt, busola, mishkimos, luminya, nivelo le glasosko, kamera le QR/barcode arakhipeha, torta thaj NFC, thaj ikerde raporturi pe teren (e baza IndexedDB `ASFAN_FO`) notasa, fotografiasa thaj audiosa, exporto JSON thaj kidipe. Naj rjeca-mangipe (CSP connect-src 'self'). Licenca MIT.

Nevo ando 1.1.0: zapisi le trasako GPS (numai ando angluno plano), exporto GPX 1.1 le raporturengo thaj le trasengo, pachet `.fff.json` le arhivako (exporto/importo), kodo QR pe sako raport (pozicia geo: vai cikno tekstos), forma tiparipeski le arhivako, thaj o dialogo "Transparență". O UI ashel numai ando romanipe. O kit na thol nisave rjeca-mangipe.
