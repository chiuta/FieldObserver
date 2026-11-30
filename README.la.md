# Field Observer

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.4.3 · **Ultima renovatio:** 2026-11-22

**Status:** stabilis · **Sine rete (offline):** plene

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Observator agrestis in telephono tuo: GPS, pyxis nautica, motus, lux, sonus, camera, NFC et relationes localiter servatae.

**Applicatio viva:** https://chiuta.github.io/FieldObserver/

![Imago tabulae](screenshot.en.png)

## Quid sit

ASFAN Field Observer (v1.2.0) est applicatio in uno fasciculo, telephonis destinata, quae notitias sensorum instrumenti in tempore reali exhibet et permittit ut „relationes“ agrestes (notitiae sensorum, nota, photographia, vocis recordatio) servari possint. Interfacies octo linguas habet (RO, EN, FR, IT, ES, PT, DE, HU).

## Facultates

- Tabula status: horologium, lux (lux), rete, gradus accumulatoris, coordinatae GPS.
- Botto „▶ ACTIVARE COMPLETĂ“, qui permissiones necessarias uno gestu petit; „RESET PERMISIUNI“ ad iterum incipiendum; „CONTINUĂ FĂRĂ CAMERĂ“ applicationem aperit etiam cum camera/microphonum non praesto sunt (mensa operis, file://).
- Perspicillum camerae (camera posterior/anterior; duplex tactus cameram mutat), cum superimpositione graphica.
- Tabulae: **BUSOLĂ** (azimuth et directio), **MIȘCARE** (acceleratio m/s², celeritas angularis °/s), **AUDIO** (gradus in dB), **LUMINĂ** (lux, si sensorium adest), **BATERIE**, **REȚEA**.
- Bottones: START (camera), **FOTO**, **AUDIO** (recordatio), **TORȚĂ** (si instrumentum permittit), **NFC**, **SALVARE**, **ARHIVĂ**.
- Detectio codicum QR / EAN-13 / Code 128 / Data Matrix / Aztec in imagine camerae, ubi navigatrum `BarcodeDetector` sustinet.
- Campus notae cum dictatione vocali (`ro-RO`, si navigatrum cognitionem vocis praebet), confirmationibus vocalibus („Raport salvat“) et vibratione.
- Wake Lock ad tabulam accensam servandam, ubi praesto est.
- Archivum relationum: inspectio photographiarum, auditio sonorum, communicatio (Web Share vel exscriptio in memoriam transitoriam), depositio JSON, deletio; quaestio per notam/diem, exportatio totius archivi (JSON cum photographia/sono) vel tabulae (CSV, sine instrumentis), importatio JSON antea exportati (campi comprobantur), coordinatae cum N/S et E/W (V Romanice) et nexus „tabula“ (`geo:`, applicationem tabularum geographicarum telephoni aperit), Esc tabulam claudit.

## Nova (1.1.0)

- **Vestigium GPS** (botto 🥾 TRASEU in vecta inferiore): positiones notat dum pagina aperta et activa manet. Punctum additur ad minimum quinque metra a praecedenti, et positiones cum accuratione peiore quam centum metra neglegantur; terminus est quinquaginta milia punctorum per vestigium. Vestigium paulatim in IndexedDB servatur (repositorium `tracks`). **Limitatio:** navigatra paginae in occulto vel exstincta tabula GPS non praebent; tunc in eo intervallo puncta desunt (nihil interpolatur).
- **Exportatio GPX 1.1** (archivum → ⬇ GPX): positiones relationum fiunt puncta (`wpt`, cum altitudine, tempore, nota, azimuth et accuratione in descriptione), et vestigia fiunt `trk`/`trkseg`. Aperitur in omni programmate tabularum vel GPS quod GPX legit. Relationes sine GPS omittuntur (nullae coordinatae fingantur).
- **Fasciculus `.fff.json`** (archivum → ⬇ .fff.json): totum archivum (relationes, cum photographia/sono, et vestigia) in fasciculo formae `fff-bundle`, ex archivo quoque importabilis (⬆ IMPORT, qui nunc hanc formam quoque accipit; `app` comprobatur). **Nota:** copia subsidiaria in fenestra „Perspicuitas“ instrumentorum solum cum `localStorage` operatur, quo applicatio non utitur; pro archivo bottonibus in tabula Archivi utere.
- **Codex QR in relatione** (▦ QR in omni relatione): codex continet aut positionem (`geo:lat,lon`, quam telephonum in applicatione tabularum aperit), aut brevem textum cum die, positione, azimuth et nota (primi 300 characteres). Localiter generatur.
- **Impressio** (archivum → 🖨 TIPĂREȘTE): index purus, fundus albus, sine bottonibus et sine photographiis.
- **Perspicuitas** (archivum → ℹ TRANSPARENȚĂ): fenestra norma „trade-free“ cum rete (0 petitiones externae), repositione, permissionibus et comprobatione fasciculi per SHA-256.

Interfacies octo linguas habet (RO, EN, FR, IT, ES, PT, DE, HU); versiones praeter Romanicam automaticae sunt et a locutoribus nativis non comprobatae.

## Instrumenta „fff-kit“

Moduli in `index.html` inclusi: `core`, `label`, `bundle`, `qr` (generator codicum QR, sine rete). Sine his applicatio eodem modo operatur, sed sine botto QR et sine fenestra Perspicuitatis (probatum). Fasciculus `app.json` rete, permissiones et SHA-256 fasciculi describit.

## Probationes

`node tests/fff-r8.test.mjs` (Playwright, rete interclusum): vestigium cum positionibus per contextum probationis simulatis (API geolocationis navigatri vera), GPX (XML recte formatum, characteres speciales), fasciculus `.fff.json` (exportatio, importatio, repudiatio fasciculi alieni), codex QR per decodatorem instrumentorum retro decodatus, impressio, axe-core 0 violationes (dialogis inclusis), 360 px, sine instrumentis.

## Manuale usoris

1. Aperi paginam in telephono tuo per **HTTPS** vel `localhost` (camera per HTTP non tutum non operatur; applicatio monitum ostendit).
2. Preme „▶ ACTIVARE COMPLETĂ“ et permissiones da (locus, camera, microphonum, sensoria motus/orientationis).
3. Tabulas BUSOLĂ, MIȘCARE, AUDIO, LUMINĂ, BATERIE, REȚEA observa.
4. Preme „START“ pro camera; duplex tactus in imagine cameram mutat. Utere „FOTO“, „AUDIO“ (recordationem incipere/finire) et „TORȚĂ“.
5. Scribe notam in campo textus (vel eam dicta per bottonem microphoni).
6. Preme „SALVARE“: relatio (tempus, GPS, orientatio, motus, lux, accumulator, rete, nota, ultima photographia / vocis recordatio) localiter servatur. Si basis datorum non praesto est vel servatio fallit, fasciculus JSON deponitur.
7. „ARHIVĂ“ relationes enumerat; ex ea quaerere, inspicere, communicare, deponere (JSON), delere, omnia exportare (JSON/CSV) vel JSON antea exportatum importare potes.
8. „◈ NFC“ lectionem tesserarum NFC incipit (ubi navigatrum Web NFC sustinet).

## Secretum et rete

- **Repositio localis:** IndexedDB, basis datorum `ASFAN_FO` (versio 3), repositoria `recs` (relationes, photographia et sono inclusis) et `tracks` (vestigia GPS, ab 1.1.0; basis vetus sponte promovetur, relationes manent). `localStorage` non adhibetur.
- **Rete:** applicatio nullas vocationes `fetch` continet et normam CSP cum `connect-src 'self'` habet; hospites tertios non contactat. Nexus „Coffee“ solum clic aperitur.
- Nota: dictatio vocalis facultate cognitionis vocis navigatri utitur, quae in quibusdam navigatris (e.g. Chrome) sonum ad servitium venditoris navigatri mittere potest; applicatio hoc non regit.
- **Notitiae sensibiles:** relationes locum GPS, photographias, vocis recordationes et notas continent, non cryptatas in IndexedDB in instrumento servatas; botto „SHARE“ et depositio JSON eas ex applicatione extrahere possunt. Deletio notitiarum situs archivum delet; JSON exporta ad copiam subsidiariam. In telephono communi vel amisso relationes a quovis legi possunt qui aditum ad profilum navigatri habet.
- Nullae analyses.

## Usus localis / sine rete

Depone `index.html` et aperi per `localhost` (e.g. `python3 -m http.server 8080`) vel ex hospite HTTPS; sensoria et camera contextum tutum requirunt. Nullum interrete necessarium est. Praesentia sensorum ab instrumento et navigatro pendet.

## Exportatio in Darwin Core (GBIF) et iNaturalist

Ex Archivo: **⬇ Darwin Core** et **⬇ iNaturalist** (CSV, UTF-8, sine BOM).

- **Darwin Core** (pro GBIF / IPT / validatore GBIF): `occurrenceID` (`urn:fieldobserver:<moment>`), `basisOfRecord=HumanObservation`, `occurrenceStatus=present`, `eventDate` (ISO 8601, UTC), `decimalLatitude`, `decimalLongitude`, `geodeticDatum=EPSG:4326`, `coordinateUncertaintyInMeters` (accuratio GPS), `minimumElevationInMeters`/`maximumElevationInMeters` (altitudo GPS), `scientificName` (**vacuum**), `recordedBy` (vacuum), `occurrenceRemarks` (nota), `associatedMedia` (vacuum), `datasetName`, `dynamicProperties` (JSON cum azimuth, angulo elevationis, lux, accumulatore).
- **iNaturalist** primas 8 columnas CSV **per positionem** legit (nomina capitum neglegantur): Taxon name, Date observed, Description, Place name, Latitude, Longitude, Tags, Geoprivacy. Fasciculus illum ordinem sequitur; dies discrimen horarium locale a UTC portat.
- **Magni momenti:** applicatio speciem non capit, itaque `scientificName` / „Taxon name“ vacua sunt; ea imple (e.g. in tabula calculatoria) ante impositionem, alioquin GBIF/iNaturalist observationem cum taxo coniungere non possunt. Notae a `=`, `+`, `-`, `@` incipientes apostrophum initialem accipiunt (tutela contra formulas tabularum calculatoriarum).
- **Photographiae: in exportatione ZIP (v2.2.0), non in CSV.** In CSV non includuntur (imagines base64 ingentes essent, a GBIF ut `associatedMedia` non acceptae); in exportatione JSON / `.fff.json` manent. Verum Darwin Core Archive cum extensione Simple Multimedia (meta.xml) nondum effectum est; exportatio ZIP tale non est.
- Compatibilitas cum servitiis externis in structura fasciculi sola probata est, non in impositionibus veris; eventum in validatore GBIF / in pagina importationis iNaturalist comproba.

## Exportatio ZIP cum photographiis et sono (v2.2.0)

Ex Archivo: **⬇ ZIP + media** ZIP (stored, CRC-32) producit cum `occurrence.csv` (Darwin Core), photographiis et vocis recordationibus ut fasciculis in `media/`, et `LEAME-README.txt` (RO + EN). Columna `associatedMedia` vias relativas per ` | ` separatas continet. ZIP per `zipfile` Pythonis (CRC) comprobatum est et bytes instrumentorum per SHA-256 contra IndexedDB (`tests/zip-media.test.mjs`).

**Limites (non simulati):**
- NON est Darwin Core Archive (sine `meta.xml`/`eml.xml`); GBIF URL publicas pro multimedia exspectat, itaque viae relativae ibi directe recipi non possunt. Cum GBIF non probatum.
- `scientificName` vacuum manet: applicatio speciem non capit (mutatio schematis esset).
- CSV Darwin Core simplex immutatum est (sine instrumentis). Novae tituli in fr/it/es/pt/de/hu versiones machinales sunt, ut tales notatae.

## Historia / Index mutationum

### 2.2.0 — 2026-10-27
- Exportatio ZIP cum photographiis et sono ut fasciculis (non Darwin Core Archive).

- **2.1.0 — 2026-10-27:** exportatio **Darwin Core** (GBIF) et CSV **iNaturalist** ex Archivo (photographiae: in consilio); lineae Status/Offline; CHANGELOG.md (praecedens: v2.0.0).

### 1.3.7 — 2026-10-23

- Correctio: importatio fasciculi .fff.json cuius contentum internum est `null` iam exceptionem non captam non iacit (nunc nuntiat „nulla acta valida“); hash CSP recomputatus.

### 1.3.6 — 2026-10-23
- Alert/confirm/prompt nativa dialogis FFF.dialog accessibilibus et translatis substituta (fff-kit 1.2.0).

### 1.3.4 — 2026-10-22

fff-kit 1.1.4: scopi tactus et magnitudo textus minima. Scopi tactus/textus in applicatione correcti.

### 1.3.3 — 2026-10-22
- Accessibilitas: anulus foci clarus in vecta notarum (contrastus saltem 3:1).

### 1.3.2 — 2026-10-22

fff-kit 1.1.2: PBKDF2 cum 600 000 iterationibus, tutela contra clickjacking.

### 1.3.1 — 2026-10-22
- GPS iam non petitur cum applicatio aperitur: petitio permissionis loci in prima interactione apparet (vel statim si iam concessa erat).
- Confirmatio deletionis acti est dialogus modalis translatus pro confirm() navigatri.
- Accessibilitas: campus notarum et campus importationis archivi nunc nomina habent a lectoribus tabulae enuntiata.
- Mobile: textus saltem 12 px est et bottones et campi scopos tactus maiores in tabulis angustis habent.

### 18 Octobris 2026 — versio 1.2.0
- Novum: „↗ Bolta“ (caelum in positione GPS: vivum in vecta GPS; in archivo, pro relationibus novis, in loco et momento relationis). Relationes novae momentum UTC (`t`) servant, quod in GPX quoque adhibetur. Positio in nexu ad ~1 km rotundatur.

### 14 Octobris 2026 — versio 1.1.0
- Novum: vestigium GPS, exportatio GPX 1.1, fasciculus `.fff.json` (exportatio/importatio), codex QR in relatione (positio vel textus), impressio archivi, fenestra „Perspicuitas“ (fff-kit: core, label, bundle, qr). Basis datorum IndexedDB ad versionem 3 transit (novum repositorium `tracks`). Novae probationes: `tests/fff-r8.test.mjs`. CSP: hash scripti recomputatus.

### 12 Octobris 2026 — versio 1.0.4
- 1.0.4 — 2026-10-12: versio et dies ultimae renovationis in applicatione ostenduntur

### 11 Octobris 2026 (tertia recensio) — versio 1.0.3
- Exportatio CSV: columna `baterie_pct` fractionem 0–1 scribebat (1 pro 100%); nunc centesimam scribit (100).
- Tabula activationis iam applicationem non impedit cum camera non praesto est (file://, mensa operis): botto „CONTINUĂ FĂRĂ CAMERĂ“. CSP: hash recomputatus.

### 11 Octobris 2026 (secunda recensio) — versio 1.0.2
- Archivum: quaestio, exportatio plena JSON et CSV (cellae contra interpretationem ut formulae tutae), importatio JSON cum comprobatione camporum, coordinatae cum hemisphaeriis rectis (N/S, E/W (V Romanice); antea „°N/°E“ fixum, etiam pro valoribus negativis) et nexus „tabula“, nuntius archivi vacui cum directione, `aria-label` in bottonibus emoji, dialogus cum foco et Esc, toast ut regio `status`. CSP: hash recomputatus. Imago tabulae renovata.

### 11 Octobris 2026
- Versio 1.0.1 (in titulo, tabula initiali et commentario codicis).
- Accessibilitas: caput (`<header>` cum `<h1>`), `<main>` et instrumentum auxilii ut landmark; axe-core 0 violationes refert ad 1280 et 360 px.
- Pilula Buy Me a Coffee iam vectam bottonum non operit (AUDIO, TORȚĂ, NFC, ARHIVĂ): a dextra stat, in medio perspicilli, et in tabula angusta contracta incipit.
- Botto „ACTIVARE COMPLETĂ“ post activationem in „⏳...“ manebat: nunc „✓ ACTIV“ ostendit.
- Securitas: 15 tractatores `onclick` in linea per tractatorem delegatum substituti sunt; CSP hash SHA-256 pro scripto adhibet, sine `'unsafe-inline'` in `script-src`.

## Licentia

MIT — vide fasciculum LICENSE

## Recensio

2026-10-10: comprobatum est codicem nullum `fetch`/XHR/WebSocket nec subsidia externa continere (cum permissionibus simulatis, nullae petitiones retis). Nomen applicationis in interfacie et in basi datorum (`ASFAN_FO`) „ASFAN“ continet; non mutatum est. Correcta sunt zoom impeditum (viewport), contrastus et elementum occultum focari capax.

## Auctor

Alexio — Alexandru-Ionuț Chiuță. Contactus: alexio@trom.tf

## Summarium Anglicum

Field Observer est instrumentum agreste mobile in uno fasciculo, Romanice scriptum: GPS vivum, pyxis nautica, motus, lux ambiens, gradus soni, camera cum detectione QR/codicum virgulatorum, lucerna et NFC, praeterea relationes agrestes servatae (basis datorum IndexedDB `ASFAN_FO`) cum notis, photographia et sono, exportatio JSON et communicatio. Nullae petitiones retis (CSP connect-src 'self'). Licentia MIT.

Novum in 1.1.0: recordatio vestigii GPS (in priore plano tantum), exportatio GPX 1.1 relationum et vestigiorum, fasciculus archivi `.fff.json` (exportatio/importatio), codex QR per relationem (positio geo: vel brevis textus), conspectus impressionis archivi et dialogus „Perspicuitas“. UI Romanice tantum manet. Instrumenta nullas petitiones retis addunt.
