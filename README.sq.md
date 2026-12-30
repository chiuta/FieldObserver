# Field Observer

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.4.3 · **Përditësuar së fundi:** 22 nëntor 2026

**Statusi:** i qëndrueshëm · **Offline:** i plotë

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Vëzhgues terreni në telefonin tuaj: GPS, busull, lëvizje, dritë, tingull, kamerë, NFC dhe raporte të ruajtura lokalisht.

**Aplikacioni live:** https://chiuta.github.io/FieldObserver/

![Pamje ekrani](screenshot.en.png)

## Çfarë është

ASFAN Field Observer (v1.2.0) është një aplikacion me një skedar të vetëm, i projektuar për telefona, që shfaq në kohë reale të dhënat e sensorëve të pajisjes dhe lejon ruajtjen e «raporteve» të terrenit (të dhëna sensorësh, shënim, foto, regjistrim audio). Ndërfaqja ka 8 gjuhë (RO, EN, FR, IT, ES, PT, DE, HU).

## Funksionet

- Shiriti i gjendjes: ora, drita (lux), rrjeti, niveli i baterisë, koordinatat GPS.
- Butoni «▶ ACTIVARE COMPLETĂ» që kërkon lejet e nevojshme me një gjest të vetëm; «RESET PERMISIUNI» për të nisur nga e para; «CONTINUĂ FĂRĂ CAMERĂ» e hap aplikacionin edhe kur kamera/mikrofoni nuk janë të disponueshëm (kompjuter, file://).
- Vizori i kamerës (kamera e pasme/e përparme; prekja e dyfishtë ndërron kamerën), me një mbivendosje grafike.
- Panelet: **BUSOLĂ** (azimuti dhe drejtimi), **MIȘCARE** (nxitimi m/s², shpejtësia këndore °/s), **AUDIO** (niveli në dB), **LUMINĂ** (lux, nëse sensori ekziston), **BATERIE**, **REȚEA**.
- Butonat: START (kamera), **FOTO**, **AUDIO** (regjistrim), **TORȚĂ** (nëse pajisja e lejon), **NFC**, **SALVARE**, **ARHIVĂ**.
- Zbulimi i kodeve QR / EAN-13 / Code 128 / Data Matrix / Aztec në figurën e kamerës, kur shfletuesi mbështet `BarcodeDetector`.
- Fusha e shënimit me diktim zanor (`ro-RO`, nëse shfletuesi ofron njohje të të folurit), konfirmime zanore («Raport salvat») dhe dridhje.
- Wake Lock për ta mbajtur ekranin ndezur, kur është i disponueshëm.
- Arkivi i raporteve: shikimi i fotove, luajtja e audios, ndarja (Web Share ose kopjim në kujtesën e ndërmjetme), shkarkimi i JSON, fshirja; kërkim sipas shënimit/datës, eksportim i gjithë arkivit (JSON me foto/audio) ose i tabelës (CSV, pa media), importim i JSON-it të eksportuar më parë (fushat validohen), koordinata me N/S dhe E/W (V në rumanisht) dhe një lidhje «hartë» (`geo:`, hap aplikacionin e hartave të telefonit), Esc mbyll panelin.

## Funksione të reja (1.1.0)

- **Gjurma GPS** (butoni 🥾 TRASEU në shiritin e poshtëm): regjistron pozicionet për sa kohë faqja mbetet e hapur dhe aktive. Një pikë shtohet të paktën 5 m larg së mëparshmes dhe pozicionet me saktësi më të keqe se 100 m shpërfillen; kufiri është 50 000 pika për gjurmë. Gjurma ruhet në mënyrë graduale në IndexedDB (depoja `tracks`). **Kufizim:** shfletuesit nuk i japin GPS faqes në sfond ose me ekranin e fikur; në atë rast pikat mungojnë për atë interval (asgjë nuk interpolohet).
- **Eksportimi GPX 1.1** (arkivi → ⬇ GPX): pozicionet e raporteve bëhen pika (`wpt`, me lartësi, kohë, shënim, azimut dhe saktësi në përshkrim), ndërsa gjurmët bëhen `trk`/`trkseg`. Hapet në çdo program hartash ose GPS që lexon GPX. Raportet pa GPS lihen jashtë (nuk shpiket asnjë koordinatë).
- **Paketa `.fff.json`** (arkivi → ⬇ .fff.json): i gjithë arkivi (raportet, me foto/audio, dhe gjurmët) në një skedar të formatit `fff-bundle`, i importueshëm edhe nga arkivi (⬆ IMPORT, i cili tani e pranon edhe këtë format; kontrollohet `app`). **Shënim:** kopja rezervë në dritaren «Transparenca» të kompletit funksionon vetëm me `localStorage`, ndërsa aplikacioni nuk e përdor; për arkivin përdorni butonat në panelin Arkivi.
- **Kodi QR në një raport** (▦ QR në çdo raport): kodi përmban ose pozicionin (`geo:lat,lon`, të cilin telefoni e hap në aplikacionin e hartave), ose një tekst të shkurtër me datën, pozicionin, azimutin dhe shënimin (300 karakteret e para). Gjenerohet lokalisht.
- **Printimi** (arkivi → 🖨 TIPĂREȘTE): një listë e pastër, sfond i bardhë, pa butona dhe pa foto.
- **Transparenca** (arkivi → ℹ TRANSPARENȚĂ): dritarja standarde «trade-free» me rrjetin (0 kërkesa të jashtme), ruajtjen, lejet dhe verifikimin e skedarit përmes SHA-256.

Ndërfaqja ka 8 gjuhë (RO, EN, FR, IT, ES, PT, DE, HU); përkthimet përveç rumanishtes janë automatike dhe nuk janë verifikuar nga folës amtarë.

## Kompleti «fff-kit»

Modulet e ngulitura në `index.html`: `core`, `label`, `bundle`, `qr` (gjenerator kodesh QR, pa rrjet). Pa to aplikacioni funksionon njëlloj, por pa butonin QR dhe pa dritaren Transparenca (testuar). Skedari `app.json` përshkruan rrjetin, lejet dhe SHA-256 e skedarit.

## Testet

`node tests/fff-r8.test.mjs` (Playwright, rrjeti i bllokuar): gjurmë me pozicione të simuluara përmes kontekstit të testit (API reale e gjeolokalizimit të shfletuesit), GPX (XML i formuar saktë, karaktere speciale), paketa `.fff.json` (eksportim, importim, refuzim i një pakete të huaj), kod QR i dekoduar përsëri me dekoderin e kompletit, printimi, axe-core 0 shkelje (përfshirë dialogët), 360 px, pa kompletin.

## Udhëzuesi i përdoruesit

1. Hapeni faqen në telefon përmes **HTTPS** ose `localhost` (kamera nuk funksionon përmes HTTP të pasigurt; aplikacioni shfaq një paralajmërim).
2. Shtypni «▶ ACTIVARE COMPLETĂ» dhe jepni lejet (vendndodhja, kamera, mikrofoni, sensorët e lëvizjes/orientimit).
3. Vëzhgoni panelet BUSOLĂ, MIȘCARE, AUDIO, LUMINĂ, BATERIE, REȚEA.
4. Shtypni «START» për kamerën; prekja e dyfishtë mbi figurë ndërron kamerën. Përdorni «FOTO», «AUDIO» (nisje/ndalim regjistrimi) dhe «TORȚĂ».
5. Shkruani një shënim në fushën e tekstit (ose diktojeni me butonin e mikrofonit).
6. Shtypni «SALVARE»: raporti (ora, GPS, orientimi, lëvizja, drita, bateria, rrjeti, shënimi, foto/regjistrimi audio i fundit) ruhet lokalisht. Nëse baza e të dhënave nuk është e disponueshme ose ruajtja dështon, shkarkohet një skedar JSON.
7. «ARHIVĂ» liston raportet; prej andej mund t'i kërkoni, shikoni, ndani, shkarkoni (JSON), fshini, mund të eksportoni gjithçka (JSON/CSV) ose të importoni një JSON të eksportuar më parë.
8. «◈ NFC» nis leximin e etiketave NFC (kur shfletuesi mbështet Web NFC).

## Privatësia dhe rrjeti

- **Ruajtja lokale:** IndexedDB, baza `ASFAN_FO` (versioni 3), depot `recs` (raportet, përfshirë foton dhe audion) dhe `tracks` (gjurmët GPS, nga 1.1.0; baza e vjetër përmirësohet automatikisht, raportet mbeten). `localStorage` nuk përdoret.
- **Rrjeti:** aplikacioni nuk përmban thirrje `fetch` dhe ka një politikë CSP me `connect-src 'self'`; nuk kontakton host-e të palëve të treta. Lidhja «Coffee» hapet vetëm me klikim.
- Shënim: diktimi zanor përdor funksionin e njohjes së të folurit të shfletuesit, i cili në disa shfletues (p.sh. Chrome) mund ta dërgojë audion te shërbimi i prodhuesit të shfletuesit; aplikacioni nuk e kontrollon këtë.
- **Të dhëna të ndjeshme:** raportet përmbajnë vendndodhjen GPS, foto, regjistrime audio dhe shënime, të ruajtura pa enkriptim në IndexedDB në pajisje; butoni «SHARE» dhe shkarkimi i JSON mund t'i nxjerrin jashtë aplikacionit. Pastrimi i të dhënave të sajtit e fshin arkivin; eksportoni JSON për një kopje rezervë. Në një telefon të ndarë ose të humbur, raportet mund t'i lexojë kushdo që ka akses në profilin e shfletuesit.
- Pa analitikë.

## Përdorimi lokal / offline

Shkarkoni `index.html` dhe hapeni përmes `localhost` (p.sh. `python3 -m http.server 8080`) ose nga një host HTTPS; sensorët dhe kamera kërkojnë kontekst të sigurt. Nuk kërkohet internet. Disponueshmëria e sensorëve varet nga pajisja dhe shfletuesi.

## Eksportimi Darwin Core (GBIF) dhe iNaturalist

Nga Arkivi: **⬇ Darwin Core** dhe **⬇ iNaturalist** (CSV, UTF-8, pa BOM).

- **Darwin Core** (për GBIF / IPT / validuesin e GBIF): `occurrenceID` (`urn:fieldobserver:<moment>`), `basisOfRecord=HumanObservation`, `occurrenceStatus=present`, `eventDate` (ISO 8601, UTC), `decimalLatitude`, `decimalLongitude`, `geodeticDatum=EPSG:4326`, `coordinateUncertaintyInMeters` (saktësia e GPS), `minimumElevationInMeters`/`maximumElevationInMeters` (lartësia e GPS), `scientificName` (**bosh**), `recordedBy` (bosh), `occurrenceRemarks` (shënimi), `associatedMedia` (bosh), `datasetName`, `dynamicProperties` (JSON me azimutin, këndin e ngritjes, lux, bateria).
- **iNaturalist** i lexon 8 kolonat e para të CSV **sipas pozicionit** (emrat e kokës shpërfillen): Taxon name, Date observed, Description, Place name, Latitude, Longitude, Tags, Geoprivacy. Skedari ndjek atë renditje; data bart zhvendosjen lokale nga UTC.
- **E rëndësishme:** aplikacioni nuk e regjistron llojin, ndaj `scientificName` / «Taxon name» janë bosh; plotësojini (p.sh. në një fletë llogaritëse) para ngarkimit, përndryshe GBIF/iNaturalist nuk mund ta lidhë vëzhgimin me një takson. Shënimet që fillojnë me `=`, `+`, `-`, `@` marrin një apostrof në fillim (mbrojtje nga formulat e fletës llogaritëse).
- **Fotot: në eksportin ZIP (v2.2.0), jo në CSV.** Nuk përfshihen në CSV (do të ishin imazhe base64 shumë të mëdha, që GBIF nuk i pranon si `associatedMedia`); mbeten në eksportin JSON / `.fff.json`. Një Darwin Core Archive i vërtetë me zgjerimin Simple Multimedia (meta.xml) ende nuk është implementuar; eksporti ZIP nuk është i tillë.
- Pajtueshmëria me shërbimet e jashtme u testua vetëm në strukturën e skedarit, jo me ngarkime reale; kontrolloni rezultatin te validuesi i GBIF / faqja e importit të iNaturalist.

## Eksportimi ZIP me foto dhe audio (v2.2.0)

Nga Arkivi: **⬇ ZIP + media** prodhon një ZIP (stored, CRC-32) me `occurrence.csv` (Darwin Core), foto dhe regjistrime audio si skedarë në `media/`, dhe `LEAME-README.txt` (RO + EN). Kolona `associatedMedia` mban shtigje relative të ndara me ` | `. ZIP-i u verifikua me `zipfile` të Python-it (CRC) dhe bajtet e medias me SHA-256 kundrejt IndexedDB (`tests/zip-media.test.mjs`).

**Kufizime (të pasimuluara):**
- NUK është një Darwin Core Archive (pa `meta.xml`/`eml.xml`); GBIF pret URL publike për multimedian, kështu që shtigjet relative nuk mund të përpunohen drejtpërdrejt atje. Nuk është testuar me GBIF.
- `scientificName` mbetet bosh: aplikacioni nuk e regjistron llojin (do të ishte ndryshim skeme).
- CSV i thjeshtë Darwin Core është i pandryshuar (pa media). Etiketat e reja në fr/it/es/pt/de/hu janë përkthime makinerike, të shënuara si të tilla.

## Historiku / Regjistri i ndryshimeve

### 2.2.0 — 2026-10-27
- Eksportim ZIP me foto dhe audio si skedarë (nuk është Darwin Core Archive).

- **2.1.0 — 2026-10-27:** eksportim **Darwin Core** (GBIF) dhe CSV **iNaturalist** nga Arkivi (fotot: të planifikuara); rreshtat Statusi/Offline; CHANGELOG.md (e mëparshmja: v2.0.0).

### 1.3.7 — 2026-10-23

- Korrigjim: importimi i një pakete .fff.json, përmbajtja e brendshme e së cilës është `null`, nuk hedh më një përjashtim të pakapur (tani raporton «nuk ka regjistrime të vlefshme»); hashi i CSP u rillogarit.

### 1.3.6 — 2026-10-23
- Alert/confirm/prompt-et native u zëvendësuan me dialogë FFF.dialog të aksesueshëm dhe të përkthyer (fff-kit 1.2.0).

### 1.3.4 — 2026-10-22

fff-kit 1.1.4: objektivat e prekjes dhe madhësia minimale e tekstit. Objektivat e prekjes/teksti u rregulluan në aplikacion.

### 1.3.3 — 2026-10-22
- Aksesueshmëria: unazë e qartë fokusi në shiritin e shënimeve (kontrast të paktën 3:1).

### 1.3.2 — 2026-10-22

fff-kit 1.1.2: PBKDF2 me 600 000 përsëritje, mbrojtje kundër clickjacking.

### 1.3.1 — 2026-10-22
- GPS nuk kërkohet më kur hapet aplikacioni: kërkesa për lejen e vendndodhjes shfaqet në ndërveprimin e parë (ose menjëherë nëse ishte dhënë tashmë).
- Konfirmimi i fshirjes së regjistrimit është një dialog modal i përkthyer në vend të confirm() të shfletuesit.
- Aksesueshmëria: fusha e shënimeve dhe fusha e importit të arkivit tani kanë emra që lexohen nga lexuesit e ekranit.
- Mobil: teksti është të paktën 12 px dhe butonat e fushat kanë objektiva prekjeje më të mëdhenj në ekrane të ngushta.

### 18 tetor 2026 — versioni 1.2.0
- E re: «↗ Bolta» (qielli në pozicionin GPS: live në shiritin GPS; në arkiv, për raportet e reja, në vendin dhe çastin e raportit). Raportet e reja ruajnë çastin UTC (`t`), që përdoret edhe në GPX. Pozicioni në lidhje rrumbullakohet në ~1 km.

### 14 tetor 2026 — versioni 1.1.0
- E re: gjurma GPS, eksportimi GPX 1.1, paketa `.fff.json` (eksportim/importim), kodi QR në një raport (pozicion ose tekst), printimi i arkivit, dritarja «Transparenca» (fff-kit: core, label, bundle, qr). Baza IndexedDB kalon në versionin 3 (depo e re `tracks`). Teste të reja: `tests/fff-r8.test.mjs`. CSP: hashi i skriptit u rillogarit.

### 12 tetor 2026 — versioni 1.0.4
- 1.0.4 — 2026-10-12: versioni dhe data e përditësimit të fundit shfaqen në aplikacion

### 11 tetor 2026 (kalimi i tretë) — versioni 1.0.3
- Eksportimi CSV: kolona `baterie_pct` shkruante thyesën 0–1 (1 për 100%); tani shkruan përqindjen (100).
- Ekrani i aktivizimit nuk e bllokon më aplikacionin kur kamera nuk është e disponueshme (file://, kompjuter): butoni «CONTINUĂ FĂRĂ CAMERĂ». CSP: hashi u rillogarit.

### 11 tetor 2026 (kalimi i dytë) — versioni 1.0.2
- Arkivi: kërkim, eksportim i plotë JSON dhe CSV (qelizat të mbrojtura nga interpretimi si formula), importim JSON me validim fushash, koordinata me hemisfera të sakta (N/S, E/W (V në rumanisht); më parë një «°N/°E» fiks, edhe për vlera negative) dhe një lidhje «hartë», mesazh për arkivin bosh me udhëzim, `aria-label` te butonat me emoji, dialog me fokus dhe Esc, toast si rajon `status`. CSP: hashi u rillogarit. Pamja e ekranit u përditësua.

### 11 tetor 2026
- Versioni 1.0.1 (në titull, në ekranin e nisjes dhe në komentin e kodit).
- Aksesueshmëria: koka (`<header>` me `<h1>`), `<main>` dhe miniaplikacioni i mbështetjes si landmark; axe-core raporton 0 shkelje në 1280 dhe 360 px.
- Pilula Buy Me a Coffee nuk e mbulon më shiritin e butonave (AUDIO, TORȚĂ, NFC, ARHIVĂ): ndodhet djathtas, në mes të vizorit, dhe në ekran të ngushtë nis e palosur.
- Butoni «ACTIVARE COMPLETĂ» mbetej te «⏳...» pas aktivizimit: tani shfaq «✓ ACTIV».
- Siguria: 15 trajtuesit inline `onclick` u zëvendësuan me një trajtues të deleguar; CSP përdor një hash SHA-256 për skriptin, pa `'unsafe-inline'` në `script-src`.

## Licenca

MIT — shihni skedarin LICENSE

## Auditimi

2026-10-10: u verifikua që kodi nuk përmban `fetch`/XHR/WebSocket ose burime të jashtme (me leje të simuluara, pa kërkesa rrjeti). Emri i aplikacionit në ndërfaqe dhe në bazën e të dhënave (`ASFAN_FO`) përmban «ASFAN»; nuk u ndryshua. U rregullua zmadhimi i bllokuar (viewport), kontrasti dhe një element i fokusueshëm i fshehur.

## Autori

Alexio — Alexandru-Ionuț Chiuță. Kontakt: alexio@trom.tf

## Përmbledhje

Field Observer është një mjet terreni për celular, me një skedar të vetëm dhe në gjuhën rumune: GPS live, busull, lëvizje, dritë mjedisi, nivel zëri, kamerë me zbulim kodesh QR/me vija, elektrik dore dhe NFC, plus raporte terreni të ruajtura (baza IndexedDB `ASFAN_FO`) me shënime, foto dhe audio, eksportim JSON dhe ndarje. Pa kërkesa rrjeti (CSP connect-src 'self'). Licenca MIT.

E re në 1.1.0: regjistrim i gjurmës GPS (vetëm në plan të parë), eksportim GPX 1.1 i raporteve dhe gjurmëve, paketa e arkivit `.fff.json` (eksportim/importim), kod QR për çdo raport (pozicion geo: ose tekst i shkurtër), pamje printimi e arkivit dhe dialogu «Transparenca». Ndërfaqja e përdoruesit mbetet vetëm në rumanisht. Kompleti nuk shton asnjë kërkesë rrjeti.
