# Field Observer

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.4.3 · **Laste ĝisdatigita:** 2026-11-22

**Stato:** stabila · **Senrete (offline):** plene

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Kampa observanto en via telefono: GPS, kompaso, movo, lumo, sono, fotilo, NFC kaj loke konservitaj raportoj.

**Vivanta apo:** https://chiuta.github.io/FieldObserver/

![Ekrankopio](screenshot.en.png)

## Kio ĝi estas

ASFAN Field Observer (v1.2.0) estas unudosiera apo, desegnita por telefonoj, kiu montras la datumojn de la sensiloj de la aparato en reala tempo kaj ebligas konservi kampajn „raportojn“ (sensildatumoj, noto, foto, sonregistraĵo). La interfaco havas 8 lingvojn (RO, EN, FR, IT, ES, PT, DE, HU).

## Funkcioj

- Statusa breto: horloĝo, lumo (lux), reto, bateria nivelo, GPS-koordinatoj.
- Butono „▶ ACTIVARE COMPLETĂ“, kiu petas la necesajn permesojn per unu gesto; „RESET PERMISIUNI“ por rekomenci; „CONTINUĂ FĂRĂ CAMERĂ“ malfermas la apon eĉ kiam la fotilo/mikrofono ne disponeblas (labortablo, file://).
- Vidilo de la fotilo (malantaŭa/antaŭa fotilo; duobla tuŝeto ŝanĝas la fotilon), kun grafika surmetaĵo.
- Paneloj: **BUSOLĂ** (azimuto kaj direkto), **MIȘCARE** (akcelo m/s², angula rapido °/s), **AUDIO** (nivelo en dB), **LUMINĂ** (lux, se la sensilo ekzistas), **BATERIE**, **REȚEA**.
- Butonoj: START (fotilo), **FOTO**, **AUDIO** (registrado), **TORȚĂ** (se la aparato permesas), **NFC**, **SALVARE**, **ARHIVĂ**.
- Detekto de kodoj QR / EAN-13 / Code 128 / Data Matrix / Aztec en la bildo de la fotilo, kie la retumilo subtenas `BarcodeDetector`.
- Notokampo kun voĉa diktado (`ro-RO`, se la retumilo ofertas voĉrekonon), voĉaj konfirmoj („Raport salvat“) kaj vibrado.
- Wake Lock por teni la ekranon ŝaltita, kie disponeble.
- Arkivo de raportoj: rigardado de fotoj, ludado de sono, kunhavigo (Web Share aŭ kopio al la tondujo), elŝuto de JSON, forigo; serĉo laŭ noto/dato, eksporto de la tuta arkivo (JSON kun foto/sono) aŭ de la tabelo (CSV, sen aŭdvidaĵoj), importo de antaŭe eksportita JSON (kampoj validigataj), koordinatoj kun N/S kaj E/W (V en la rumana) kaj ligilo „mapo“ (`geo:`, malfermas la mapan apon de la telefono), Esc fermas la panelon.

## Novaĵoj (1.1.0)

- **GPS-spuro** (butono 🥾 TRASEU en la malsupra breto): registras poziciojn dum la paĝo restas malfermita kaj aktiva. Punkto estas aldonata almenaŭ 5 m de la antaŭa, kaj pozicioj kun precizeco pli malbona ol 100 m estas ignorataj; la limo estas 50 000 punktoj por spuro. La spuro estas konservata iom post iom en IndexedDB (la konservejo `tracks`). **Limigo:** retumiloj ne donas GPS al paĝo en la fono aŭ kun malŝaltita ekrano; tiakaze punktoj mankas por tiu intervalo (nenio estas interpolata).
- **Eksporto GPX 1.1** (arkivo → ⬇ GPX): la pozicioj de la raportoj fariĝas punktoj (`wpt`, kun alteco, tempo, noto, azimuto kaj precizeco en la priskribo), kaj la spuroj fariĝas `trk`/`trkseg`. Ĝi malfermiĝas en ĉiu mapa aŭ GPS-programo, kiu legas GPX. Raportoj sen GPS estas preterlasataj (neniuj koordinatoj estas inventataj).
- **Pakaĵo `.fff.json`** (arkivo → ⬇ .fff.json): la tuta arkivo (raportoj, kun foto/sono, kaj spuroj) en dosiero de formato `fff-bundle`, importebla ankaŭ el la arkivo (⬆ IMPORT, kiu nun akceptas ankaŭ ĉi tiun formaton; `app` estas kontrolata). **Noto:** la sekurkopio en la fenestro „Travidebleco“ de la ilaro funkcias nur kun `localStorage`, kaj la apo ĝin ne uzas; por la arkivo uzu la butonojn en la panelo Arkivo.
- **QR-kodo sur raporto** (▦ QR sur ĉiu raporto): la kodo enhavas aŭ la pozicion (`geo:lat,lon`, kiun la telefono malfermas en la mapa apo), aŭ mallongan tekston kun la dato, pozicio, azimuto kaj noto (unuaj 300 signoj). Ĝi estas generata loke.
- **Presado** (arkivo → 🖨 TIPĂREȘTE): pura listo, blanka fono, sen butonoj kaj sen fotoj.
- **Travidebleco** (arkivo → ℹ TRANSPARENȚĂ): la norma „trade-free“ fenestro kun la reto (0 eksteraj petoj), konservado, permesoj kaj dosiera kontrolo per SHA-256.

La interfaco havas 8 lingvojn (RO, EN, FR, IT, ES, PT, DE, HU); la tradukoj krom la rumana estas aŭtomataj kaj ne kontrolitaj de denaskaj parolantoj.

## Ilaro „fff-kit“

Moduloj enkorpigitaj en `index.html`: `core`, `label`, `bundle`, `qr` (generilo de QR-kodoj, sen reto). Sen ili la apo funkcias same, sed sen la butono QR kaj sen la fenestro Travidebleco (testite). La dosiero `app.json` priskribas la reton, la permesojn kaj la SHA-256 de la dosiero.

## Testoj

`node tests/fff-r8.test.mjs` (Playwright, reto blokita): spuro kun pozicioj simulitaj tra la testa kunteksto (la reala geolokiga API de la retumilo), GPX (bone formita XML, specialaj signoj), pakaĵo `.fff.json` (eksporto, importo, malakcepto de fremda pakaĵo), QR-kodo malkodita reen per la malkodilo de la ilaro, presado, axe-core 0 malobservoj (inkluzive de dialogoj), 360 px, sen la ilaro.

## Uzgvido

1. Malfermu la paĝon en via telefono, per **HTTPS** aŭ `localhost` (la fotilo ne funkcias per nesekura HTTP; la apo montras averton).
2. Premu „▶ ACTIVARE COMPLETĂ“ kaj donu la permesojn (loko, fotilo, mikrofono, sensiloj de movo/orientiĝo).
3. Rigardu la panelojn BUSOLĂ, MIȘCARE, AUDIO, LUMINĂ, BATERIE, REȚEA.
4. Premu „START“ por la fotilo; duobla tuŝeto sur la bildo ŝanĝas la fotilon. Uzu „FOTO“, „AUDIO“ (komenci/fini registradon) kaj „TORȚĂ“.
5. Skribu noton en la tekstokampo (aŭ diktu ĝin per la mikrofona butono).
6. Premu „SALVARE“: la raporto (tempo, GPS, orientiĝo, movo, lumo, baterio, reto, noto, lasta foto / sonregistraĵo) estas konservata loke. Se la datumbazo ne disponeblas aŭ la konservado malsukcesas, JSON-dosiero estas elŝutata.
7. „ARHIVĂ“ listigas la raportojn; el ĝi vi povas serĉi, rigardi, kunhavigi, elŝuti (JSON), forigi ilin, eksporti ĉion (JSON/CSV) aŭ importi antaŭe eksportitan JSON.
8. „◈ NFC“ komencas legi NFC-etikedojn (kie la retumilo subtenas Web NFC).

## Privateco kaj reto

- **Loka konservado:** IndexedDB, la datumbazo `ASFAN_FO` (versio 3), la konservejoj `recs` (raportoj, inkluzive de foto kaj sono) kaj `tracks` (GPS-spuroj, ekde 1.1.0; la malnova datumbazo estas aŭtomate ĝisdatigata, raportoj restas). `localStorage` ne estas uzata.
- **Reto:** la apo ne enhavas vokojn al `fetch` kaj havas CSP-politikon kun `connect-src 'self'`; ĝi ne kontaktas triajn gastigojn. La ligilo „Coffee“ malfermiĝas nur per alklako.
- Noto: la voĉa diktado uzas la voĉrekonan funkcion de la retumilo, kiu en iuj retumiloj (ekz. Chrome) povas sendi sonon al la servo de la retumila vendisto; la apo tion ne regas.
- **Sentemaj datumoj:** la raportoj enhavas GPS-lokon, fotojn, sonregistraĵojn kaj notojn, konservitajn nekriptite en IndexedDB en la aparato; la butono „SHARE“ kaj la elŝuto de JSON povas elporti ilin el la apo. Forigo de retejaj datumoj forigas la arkivon; eksportu JSON por sekurkopio. En kunhavata aŭ perdita telefono la raportojn povas legi ĉiu, kiu havas aliron al la profilo de la retumilo.
- Neniu analizado.

## Loka / senreta uzo

Elŝutu `index.html` kaj malfermu ĝin per `localhost` (ekz. `python3 -m http.server 8080`) aŭ de HTTPS-gastiganto; la sensiloj kaj la fotilo postulas sekuran kuntekston. Interreto ne necesas. La disponeblo de sensiloj dependas de la aparato kaj la retumilo.

## Eksporto al Darwin Core (GBIF) kaj iNaturalist

El la Arkivo: **⬇ Darwin Core** kaj **⬇ iNaturalist** (CSV, UTF-8, sen BOM).

- **Darwin Core** (por GBIF / IPT / la validigilo de GBIF): `occurrenceID` (`urn:fieldobserver:<moment>`), `basisOfRecord=HumanObservation`, `occurrenceStatus=present`, `eventDate` (ISO 8601, UTC), `decimalLatitude`, `decimalLongitude`, `geodeticDatum=EPSG:4326`, `coordinateUncertaintyInMeters` (GPS-precizeco), `minimumElevationInMeters`/`maximumElevationInMeters` (GPS-alteco), `scientificName` (**malplena**), `recordedBy` (malplena), `occurrenceRemarks` (la noto), `associatedMedia` (malplena), `datasetName`, `dynamicProperties` (JSON kun azimuto, alta angulo, lux, baterio).
- **iNaturalist** legas la unuajn 8 kolumnojn de la CSV **laŭ pozicio** (la kapnomoj estas ignorataj): Taxon name, Date observed, Description, Place name, Latitude, Longitude, Tags, Geoprivacy. La dosiero sekvas tiun ordon; la dato portas la lokan deŝovon de UTC.
- **Grave:** la apo ne registras la specion, tial `scientificName` / „Taxon name“ estas malplenaj; plenigu ilin (ekz. en kalkultabelo) antaŭ alŝuto, alie GBIF/iNaturalist ne povas ligi la observon al taksono. Notoj komenciĝantaj per `=`, `+`, `-`, `@` ricevas komencan apostrofon (protekto kontraŭ formuloj de kalkultabeloj).
- **Fotoj: en la ZIP-eksporto (v2.2.0), ne en la CSV.** Ili ne estas inkluzivitaj en la CSV (ili estus grandegaj base64-bildoj, ne akceptataj de GBIF kiel `associatedMedia`); ili restas en la eksporto JSON / `.fff.json`. Vera Darwin Core Archive kun la etendo Simple Multimedia (meta.xml) ankoraŭ ne estas realigita; la ZIP-eksporto ne estas tia.
- La kongruo kun la eksteraj servoj estis testita nur sur la dosierstrukturo, ne sur realaj alŝutoj; kontrolu la rezulton en la validigilo de GBIF / en la importa paĝo de iNaturalist.

## ZIP-eksporto kun fotoj kaj sono (v2.2.0)

El la Arkivo: **⬇ ZIP + media** produktas ZIP (stored, CRC-32) kun `occurrence.csv` (Darwin Core), fotoj kaj sonregistraĵoj kiel dosieroj en `media/`, kaj `LEAME-README.txt` (RO + EN). La kolumno `associatedMedia` enhavas relativajn vojojn apartigitajn per ` | `. La ZIP estis kontrolita per `zipfile` de Python (CRC) kaj la bajtoj de la aŭdvidaĵoj per SHA-256 kontraŭ IndexedDB (`tests/zip-media.test.mjs`).

**Limoj (ne simulitaj):**
- Ĝi NE estas Darwin Core Archive (sen `meta.xml`/`eml.xml`); GBIF atendas publikajn URL-ojn por aŭdvidaĵoj, do relativaj vojoj ne povas esti rekte enigataj tie. Ne testite kun GBIF.
- `scientificName` restas malplena: la apo ne registras la specion (tio estus skemŝanĝo).
- La simpla CSV Darwin Core ne ŝanĝiĝis (sen aŭdvidaĵoj). Novaj etikedoj en fr/it/es/pt/de/hu estas maŝintradukoj, markitaj kiel tiaj.

## Historio / Ŝanĝoprotokolo

### 2.2.0 — 2026-10-27
- ZIP-eksporto kun fotoj kaj sono kiel dosieroj (ne Darwin Core Archive).

- **2.1.0 — 2026-10-27:** eksporto **Darwin Core** (GBIF) kaj CSV de **iNaturalist** el la Arkivo (fotoj: planitaj); linioj Status/Offline; CHANGELOG.md (antaŭa: v2.0.0).

### 1.3.7 — 2026-10-23

- Korekto: importo de pakaĵo .fff.json, kies interna enhavo estas `null`, ne plu ĵetas neaperkaptitan escepton (nun ĝi raportas „neniuj validaj registraĵoj“); CSP-haketo rekalkulita.

### 1.3.6 — 2026-10-23
- Denaskaj alert/confirm/prompt anstataŭigitaj per alireblaj, tradukitaj dialogoj FFF.dialog (fff-kit 1.2.0).

### 1.3.4 — 2026-10-22

fff-kit 1.1.4: tuŝcelaj areoj kaj minimuma teksta grandeco. Tuŝcelaj areoj/teksto korektitaj en la apo.

### 1.3.3 — 2026-10-22
- Alirebleco: klara fokusa ringo sur la notobreto (kontrasto de almenaŭ 3:1).

### 1.3.2 — 2026-10-22

fff-kit 1.1.2: PBKDF2 kun 600 000 iteracioj, protekto kontraŭ clickjacking.

### 1.3.1 — 2026-10-22
- GPS ne plu estas petata kiam la apo malfermiĝas: la peto pri loka permeso aperas ĉe la unua interago (aŭ tuj, se ĝi jam estis donita).
- La konfirmo de forigo de registraĵo estas tradukita modala dialogo anstataŭ la confirm() de la retumilo.
- Alirebleco: la notokampo kaj la importa kampo de la arkivo nun havas nomojn anoncatajn de ekranlegiloj.
- Poŝtelefone: teksto estas almenaŭ 12 px kaj butonoj kaj kampoj havas pli grandajn tuŝcelajn areojn sur mallarĝaj ekranoj.

### 18 oktobro 2026 — versio 1.2.0
- Nova: „↗ Bolta“ (la ĉielo ĉe la GPS-pozicio: vive en la GPS-breto; en la arkivo, por novaj raportoj, ĉe la loko kaj momento de la raporto). Novaj raportoj konservas la UTC-momenton (`t`), uzatan ankaŭ en GPX. La pozicio en la ligilo estas rondigita al ~1 km.

### 14 oktobro 2026 — versio 1.1.0
- Nova: GPS-spuro, eksporto GPX 1.1, pakaĵo `.fff.json` (eksporto/importo), QR-kodo sur raporto (pozicio aŭ teksto), presado de la arkivo, la fenestro „Travidebleco“ (fff-kit: core, label, bundle, qr). La datumbazo IndexedDB transiras al versio 3 (nova konservejo `tracks`). Novaj testoj: `tests/fff-r8.test.mjs`. CSP: la haketo de la skripto rekalkulita.

### 12 oktobro 2026 — versio 1.0.4
- 1.0.4 — 2026-10-12: la versio kaj la dato de la lasta ĝisdatigo estas montrataj en la apo

### 11 oktobro 2026 (tria trairo) — versio 1.0.3
- Eksporto CSV: la kolumno `baterie_pct` skribis la frakcion 0–1 (1 por 100%); ĝi nun skribas la procenton (100).
- La aktiviga ekrano ne plu blokas la apon kiam la fotilo ne disponeblas (file://, labortablo): la butono „CONTINUĂ FĂRĂ CAMERĂ“. CSP: haketo rekalkulita.

### 11 oktobro 2026 (dua trairo) — versio 1.0.2
- Arkivo: serĉo, plena eksporto JSON kaj CSV (ĉeloj protektitaj kontraŭ interpreto kiel formuloj), importo de JSON kun kampa validigo, koordinatoj kun ĝustaj hemisferoj (N/S, E/W (V en la rumana); antaŭe fiksa „°N/°E“, eĉ por negativaj valoroj) kaj ligilo „mapo“, mesaĝo pri malplena arkivo kun gvido, `aria-label` sur la emoĝiaj butonoj, dialogo kun fokuso kaj Esc, toast kiel regiono `status`. CSP: haketo rekalkulita. Ekrankopio ĝisdatigita.

### 11 oktobro 2026
- Versio 1.0.1 (en la titolo, la komenca ekrano kaj la koda komento).
- Alirebleco: kaplinio (`<header>` kun `<h1>`), `<main>` kaj la subtena fenestraĵo kiel orientpunkto (landmark); axe-core raportas 0 malobservojn je 1280 kaj 360 px.
- La pilolo Buy Me a Coffee ne plu kovras la butonan breton (AUDIO, TORȚĂ, NFC, ARHIVĂ): ĝi staras dekstre, meze de la vidilo, kaj sur mallarĝa ekrano ĝi komencas faldita.
- La butono „ACTIVARE COMPLETĂ“ restis ĉe „⏳...“ post la aktivigo: ĝi nun montras „✓ ACTIV“.
- Sekureco: la 15 enliniaj traktiloj `onclick` estis anstataŭigitaj per delegita traktilo; la CSP uzas SHA-256-haketon por la skripto, sen `'unsafe-inline'` en `script-src`.

## Licenco

MIT — vidu la dosieron LICENSE

## Revizio

2026-10-10: kontrolite, ke la kodo enhavas neniun `fetch`/XHR/WebSocket nek eksterajn rimedojn (kun simulitaj permesoj, neniuj retaj petoj). La nomo de la apo en la interfaco kaj en la datumbazo (`ASFAN_FO`) enhavas „ASFAN“; ĝi ne estis ŝanĝita. Korektitaj la blokita zomo (viewport), la kontrasto kaj kaŝita fokusebla elemento.

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță. Kontakto: alexio@trom.tf

## Angla resumo

Field Observer estas unudosiera, rumanlingva poŝtelefona kampa ilo: viva GPS, kompaso, movo, ĉirkaŭa lumo, sona nivelo, fotilo kun detekto de QR/strekkodoj, lanterno kaj NFC, plus konservitaj kampaj raportoj (datumbazo IndexedDB `ASFAN_FO`) kun notoj, foto kaj sono, eksporto JSON kaj kunhavigo. Neniuj retaj petoj (CSP connect-src 'self'). Licenco MIT.

Nova en 1.1.0: registrado de GPS-spuro (nur en la fronto, ne en la fono), eksporto GPX 1.1 de raportoj kaj spuroj, arkiva pakaĵo `.fff.json` (eksporto/importo), QR-kodo por raporto (pozicio geo: aŭ mallonga teksto), presa vido de la arkivo kaj la dialogo „Travidebleco“. La UI restas nur rumana. La ilaro aldonas neniujn retajn petojn.
