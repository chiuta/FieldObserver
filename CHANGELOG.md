# Jurnal de modificări — Field Observer

Format: [SemVer](https://semver.org/lang/ro/) MAJOR.MINOR.PATCH.

## 2.5.2 — 2026-12-27

- fix: dictarea păstrează nota scrisă și frazele anterioare
- fff-kit 1.8.5: bara de zoom nu mai acoperă controale; anularea importului și sincronizarea nu mai pierd date.

## 2.5.1 — 2026-12-27

- «Șterge datele aplicației» golește acum și istoricul (instantaneele locale): la ștergerea cu reîncărcare, datele șterse rămâneau în „mașina timpului” (fff-kit 1.8.4). Dacă ai șters datele înainte de această versiune, apasă butonul încă o dată.

## 2.5.0 — 2026-12-26

- Actualizare automată v2: bara „Este disponibilă o versiune nouă” apare în cele 8 limbi ale interfeței, versiunea nouă se caută la deschidere și la revenirea în filă, iar orice republicare a paginii (nu doar schimbarea numărului de versiune) e detectată; pagina se reîncarcă doar după „Actualizează”.
- Hash de integritate corectat pe eticheta `<html>`.

## 2.4.4 — 2026-11-30

fff-kit 1.8.2 + fff-texturi 1.2.0: bara de distribuire strânsă implicit pe orice ecran; «Buy Me a Coffee» apare după câteva minute de utilizare activă, fără să acopere alte elemente; contrast garantat (WCAG) pentru textul de pe texturile fractale.

## 2.4.3 — 2026-11-19

- Bara de acțiuni: pe ecrane de 360 px ultimul buton (Arhivă) ieșea din ecran, tăiat de «overflow-x: hidden» al paginii. Kit fff 1.8.1: ghidajul care mărește țintele tactile la 44 px nu mai mărește un rând de butoane dacă prin asta rândul ar ieși din ecran (constatat de bateria adversarială din 19 noiembrie 2026)
- Kit fff 1.8.1: dacă stocarea locală este indisponibilă (mod privat, politică de browser), aplicația pornește cu o stocare temporară în memorie, în loc să se oprească
- Metadate: numele aplicației din `app.json` și din `fff-info` era un fragment de cod (un `<title>` dintr-un șablon SVG al scriptului, luat în locul titlului paginii); acum este titlul real (constatat la scanarea tuturor fișierelor app.json din depozite, 19 noiembrie 2026; kit fff 1.8.1 corectează citirea titlului)

## 2.4.2 — 2026-11-17

- Compatibilitate cu browsere mai vechi (Chrome/Edge 55+, Firefox 52+, Safari 10.1+/iOS 10.3+): kitul 1.8.0 aduce stratul de compatibilitate (rezerve pentru API-urile care lipsesc în motoarele vechi), iar sintaxa JavaScript mai nouă decât ES2017 a fost înlocuită cu forme echivalente acolo unde exista; expresiile regulate noi și `import()` trec prin rezerve. Fără modificări de funcționalitate intenționate. Verificat cu parser ES2017 și într-un motor vechi simulat, nu pe dispozitive reale.

## 2.4.1 — 2026-11-15

- Nou: butoane de distribuire pe rețele sociale (vertical, pe marginea din stânga; fără scripturi externe, doar linkuri deschise la clic); bara de zoom cu lupă și „potrivire ecran” revine pe marginea din dreapta, centrată pe verticală; corectat afișarea suprapusă la zoom mare (panourile cu înălțimi în vh/vw nu mai ies din ecran).

## 2.4.0 — 2026-11-15

- Nou: accesibilitate pe toate ecranele — butonul „Aa” (mărimea textului, contrast ridicat, fără animații, text lizibil, linkuri subliniate, citire cu voce), săgeata „Înapoi sus” și „Sari la conținut”; fereastra se potrivește mereu ecranului; zoom-ul cu lupă și „potrivire ecran” stau acum pe marginea din stânga (fff-kit 1.6.0).

## 2.3.9 — 2026-11-15

- Nou: texturi fractale hiper-detaliate (fff-texturi 1.1.2) — fundalul și suprafețele mari (carduri, panouri, antete, butoane; filele și dialogurile ascunse la încărcare, când se deschid) primesc un material generat local (WebGL2, fără rețea și fără imagini), care se repetă fără cusătură; culorile aplicației rămân ale ei. Se oprește din dialogul „Transparență” sau cu `?notex=1`.

## 2.3.2 — 2026-11-03

Etapa 7: versiunea din titlu, comentariul de antet, creatorul GPX și plicul .fff.json de export urmează acum versiunea reală (rămăseseră pe 2.3.0).

## 2.3.1 — 2026-11-03

Etapa 4: jurnal de teren geolocalizat comun (plicul geo/journal, export GeoJSON/GPX), cu atlas în Arhiva fără frontiere

## 2.3.0 — 2026-11-02 (reîmprospătare kit)

- Nou (kit): **Sincronizare între dispozitive** (`FFF.sync`) — în dialogul «Transparență» (clic pe versiune → Copie de siguranță): conectezi două dispozitive direct (WebRTC, cod/QR, fără server și fără cont) și își schimbă datele aplicației; cea mai recentă valoare câștigă, secretele (chei API, parole) nu se trimit, ștergerile nu se propagă. Aplicarea trece prin importul kitului (confirmare, chei permise, rollback).
- Nou (kit): **Istoric local — «mașina timpului»** (`FFF.history`) — instantanee automate ale datelor (IndexedDB, fără secrete), diferență față de starea curentă și restaurare reversibilă; «Șterge datele aplicației» șterge și istoricul.
- Module adăugate: `qr`, `p2p`, `sync`, `history` (+~140 KB). Versiunea aplicației nu se schimbă.

## 2.3.0 — 2026-11-01

- Corectat: adaptorul «Trimite la…» nu mai aruncă eroare când kitul FFF lipsește (gardian pe fiecare bloc; găsit de testul «fără kit» din CI).

Nou: «Trimite la…» (fff-kit, modulul FFF.bridge) — după orice export de fișier (GPX, ICS, CSV, Markdown) apare butonul «Trimite la…» către aplicațiile compatibile, iar importul de fișiere al aplicației primește plicuri .fff.json trimise de ele, cu confirmare înainte de import. Fără rețea, fără telemetrie.

## 2.2.1 — 2026-10-28 (anterior: 2.2.0)

Corectat:
- Export „ZIP + media”: numele fișierelor din `media/` pot coincide când ID-urile rândurilor diferă doar prin caractere înlocuite cu `_` (ex. `x:1` și `x_1`) sau doar prin majuscule/minuscule (`CASE-1` / `case-1`). Rezultatul avea două intrări cu același nume în ZIP (o fotografie o suprascria pe cealaltă la extragere, iar ambele rânduri CSV indicau aceeași cale) sau fișiere care se suprapun pe Windows/macOS. Numele sunt acum unice fără a ține seama de majuscule (sufix `_2`, `_3`…). Descoperit cu un verificator independent (Python `zipfile`/`csv`).

Teste:
- Test nou `tests/zip-independent.test.mjs` + `tests/verify_zip.py` (doar biblioteca standard Python și `unzip -t`) și `tests/fixtures/app-generated-zip-media.zip` (ZIP produs de codul aplicației; sintetic). Nu s-a adăugat `meta.xml`: schema XSD TDWG nu a putut fi obținută pentru validare (vezi `tests/fixtures/README.md`).

## 2.2.0 — 2026-10-27 (anterior: 2.1.0)

Fotografii și audio în export:
- Buton nou „⬇ ZIP + media” în Arhivă: ZIP „store” (CRC-32), cu `occurrence.csv` Darwin Core, fotografiile și audio ca fișiere în `media/`, `LEAME-README.txt` (RO + EN); `associatedMedia` cu căi relative separate prin ` | `.
- Verificat cu `zipfile` din Python (CRC) și SHA-256 al octeților media față de IndexedDB; test nou `tests/zip-media.test.mjs`.
- Limite documentate: nu e arhivă Darwin Core (fără meta.xml), GBIF cere URL-uri publice, netestat cu GBIF; `scientificName` rămâne gol (specia nu e captată). Traduceri noi fr/it/es/pt/de/hu = automate, marcate.
- CSV-ul Darwin Core simplu și iNaturalist: neschimbate.

---

## 2.1.0 — 2026-10-27 (anterior: v2.0.0)

Stare: stabil · Offline: complet

Aplicat după mini-recenzia din 2026-10-27.

### Adăugat / modificat
- Export **Darwin Core** (CSV pentru GBIF) din Arhivă: `occurrenceID`, `basisOfRecord=HumanObservation`, `occurrenceStatus`, `eventDate` (ISO 8601 UTC), `decimalLatitude`/`decimalLongitude`, `geodeticDatum=EPSG:4326`, `coordinateUncertaintyInMeters`, `minimum/maximumElevationInMeters`, `scientificName` (gol), `occurrenceRemarks`, `datasetName`, `dynamicProperties` (JSON: azimut, elevație, lux, baterie).
- Export **iNaturalist** (CSV): primele 8 coloane în ordinea cerută de importul lor (iNaturalist citește după poziție, nu după numele antetului — verificat în documentația/forumul iNaturalist).
- Notele cu `=`, `+`, `-`, `@` la început sunt neutralizate (apostrof); coordonatele negative rămân numere; coordonate invalide nu se exportă; rapoartele vechi fără `t` folosesc `ts`.
- Textele în 8 limbi (titluri, toast-uri); README (8 limbi): secțiunea „Export Darwin Core (GBIF) și iNaturalist”; Stare: stabil · Offline: complet.
- Test nou `tests/darwincore.test.mjs` (28 de verificări); versiune 2.1.0 (index.html, sw.js, app.json, README, `fff-info`, antetul GPX/`.fff.json`; hash CSP + `sha256` recalculate).

### Neimplementat
- **Fotografii atașate: planificat.** Nu sunt incluse în CSV (base64 uriaș, neacceptat de GBIF ca `associatedMedia`); rămân în JSON / `.fff.json`. O arhivă Darwin Core cu extensia Simple Multimedia (ZIP) cere un generator ZIP care nu există în aplicație.
- **Câmp de specie în aplicație:** aplicația nu captează taxonul, deci `scientificName` / „Taxon name” sunt goale și se completează de utilizator înainte de încărcare (documentat în README). Adăugarea unui câmp ar schimba schema rapoartelor (IndexedDB, import, 8 limbi) și nu face parte dintr-o recenzie sigură.
- Compatibilitatea a fost testată pe structura fișierului, nu pe încărcări reale în GBIF/iNaturalist.

## 2.0.0
- Versiunea anterioară (vezi istoricul din README).
