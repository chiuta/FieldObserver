# Field Observer

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.4.3 · **Posljednje ažuriranje:** 2026-11-22

**Status:** stabilna · **Izvan mreže:** potpuno

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Terenski promatrač na vašem telefonu: GPS, kompas, kretanje, svjetlo, zvuk, kamera, NFC i lokalno spremljena izvješća.

**Aplikacija uživo:** https://chiuta.github.io/FieldObserver/

![Snimka zaslona](screenshot.en.png)

## Što je to

ASFAN Field Observer (v1.2.0) jednodatotečna je aplikacija namijenjena telefonima, koja u stvarnom vremenu prikazuje podatke senzora uređaja i omogućuje spremanje terenskih „izvješća" (podaci senzora, bilješka, fotografija, audiozapis). Sučelje ima 8 jezika (RO, EN, FR, IT, ES, PT, DE, HU).

## Značajke

- Statusna traka: sat, svjetlo (lux), mreža, razina baterije, GPS koordinate.
- Gumb „▶ ACTIVARE COMPLETĂ" koji jednom gestom zatražuje potrebna dopuštenja; „RESET PERMISIUNI" za početak ispočetka; „CONTINUĂ FĂRĂ CAMERĂ" otvara aplikaciju i kad kamera/mikrofon nisu dostupni (računalo, file://).
- Tražilo kamere (stražnja/prednja kamera; dvostruki dodir mijenja kameru) s grafičkim preklopom.
- Paneli: **BUSOLĂ** (azimut i smjer), **MIȘCARE** (ubrzanje m/s², kutna brzina °/s), **AUDIO** (razina u dB), **LUMINĂ** (lux, ako senzor postoji), **BATERIE**, **REȚEA**.
- Gumbi: START (kamera), **FOTO**, **AUDIO** (snimanje), **TORȚĂ** (ako uređaj to dopušta), **NFC**, **SALVARE**, **ARHIVĂ**.
- Prepoznavanje QR / EAN-13 / Code 128 / Data Matrix / Aztec kodova na slici kamere, ako preglednik podržava `BarcodeDetector`.
- Polje za bilješku s glasovnim diktiranjem (`ro-RO`, ako preglednik nudi prepoznavanje govora), glasovne potvrde („Raport salvat") i vibracija.
- Wake Lock za održavanje zaslona uključenim, ako je dostupan.
- Arhiva izvješća: pregled fotografija, reprodukcija zvuka, dijeljenje (Web Share ili kopiranje u međuspremnik), preuzimanje JSON-a, brisanje; pretraga po bilješci/datumu, izvoz cijele arhive (JSON s fotografijom/zvukom) ili tablice (CSV, bez medija), uvoz prethodno izvezenog JSON-a (polja se provjeravaju), koordinate s N/S i E/W (V na rumunjskom) i poveznica „karta" (`geo:`, otvara aplikaciju karata na telefonu), Esc zatvara panel.

## Nove značajke (1.1.0)

- **GPS trasa** (gumb 🥾 TRASEU u donjoj traci): bilježi položaje dok stranica ostaje otvorena i aktivna. Točka se dodaje na najmanje 5 m od prethodne, a položaji s točnošću lošijom od 100 m se zanemaruju; ograničenje je 50 000 točaka po trasi. Trasa se postupno sprema u IndexedDB (spremnik `tracks`). **Ograničenje:** preglednici ne daju GPS stranici u pozadini ni kad je zaslon isključen; u tom slučaju točke za to razdoblje nedostaju (ništa se ne interpolira).
- **Izvoz GPX 1.1** (arhiva → ⬇ GPX): položaji izvješća postaju točke (`wpt`, s nadmorskom visinom, vremenom, bilješkom, azimutom i točnošću u opisu), a trase postaju `trk`/`trkseg`. Otvara se u svakom programu za karte ili GPS koji čita GPX. Izvješća bez GPS-a izostavljaju se (koordinate se ne izmišljaju).
- **Paket `.fff.json`** (arhiva → ⬇ .fff.json): cijela arhiva (izvješća, s fotografijom/zvukom, i trase) u datoteci formata `fff-bundle`, koja se može uvesti i iz arhive (⬆ IMPORT, koji sada prihvaća i taj format; provjerava se `app`). **Napomena:** sigurnosna kopija u prozoru „Transparentnost" kompleta radi samo s `localStorage`, a aplikacija ga ne koristi; za arhivu koristite gumbe u panelu Arhiva.
- **QR kod na izvješću** (▦ QR na svakom izvješću): kod sadrži ili položaj (`geo:lat,lon`, koji telefon otvara u aplikaciji karata) ili kratak tekst s datumom, položajem, azimutom i bilješkom (prvih 300 znakova). Generira se lokalno.
- **Ispis** (arhiva → 🖨 TIPĂREȘTE): čist popis, bijela pozadina, bez gumba i bez fotografija.
- **Transparentnost** (arhiva → ℹ TRANSPARENȚĂ): standardni prozor „trade-free" s mrežom (0 vanjskih zahtjeva), pohranom, dopuštenjima i provjerom datoteke pomoću SHA-256.

Sučelje ima 8 jezika (RO, EN, FR, IT, ES, PT, DE, HU); prijevodi osim rumunjskog automatski su i nisu provjereni od izvornih govornika.

## Komplet „fff-kit"

Moduli ugrađeni u `index.html`: `core`, `label`, `bundle`, `qr` (generator QR koda, bez mreže). Bez njih aplikacija radi jednako, ali bez gumba QR i bez prozora Transparentnost (testirano). Datoteka `app.json` opisuje mrežu, dopuštenja i SHA-256 datoteke.

## Testovi

`node tests/fff-r8.test.mjs` (Playwright, mreža blokirana): trasa sa simuliranim položajima putem testnog konteksta (stvarni API preglednika za geolokaciju), GPX (ispravan XML, posebni znakovi), paket `.fff.json` (izvoz, uvoz, odbijanje stranog paketa), QR kod dekodiran natrag dekoderom kompleta, ispis, axe-core 0 povreda (uključujući dijaloge), 360 px, bez kompleta.

## Korisnički vodič

1. Otvorite stranicu na telefonu preko **HTTPS-a** ili `localhost` (kamera ne radi preko nesigurnog HTTP-a; aplikacija prikazuje upozorenje).
2. Pritisnite „▶ ACTIVARE COMPLETĂ" i odobrite dopuštenja (lokacija, kamera, mikrofon, senzori kretanja/orijentacije).
3. Pratite panele BUSOLĂ, MIȘCARE, AUDIO, LUMINĂ, BATERIE, REȚEA.
4. Pritisnite „START" za kameru; dvostruki dodir na sliku mijenja kameru. Koristite „FOTO", „AUDIO" (početak/kraj snimanja) i „TORȚĂ".
5. Napišite bilješku u tekstno polje (ili je izdiktirajte gumbom mikrofona).
6. Pritisnite „SALVARE": izvješće (vrijeme, GPS, orijentacija, kretanje, svjetlo, baterija, mreža, bilješka, posljednja fotografija / audiozapis) sprema se lokalno. Ako je baza podataka nedostupna ili spremanje ne uspije, preuzima se JSON datoteka.
7. „ARHIVĂ" popisuje izvješća; iz nje ih možete pretraživati, pregledavati, dijeliti, preuzimati (JSON), brisati, izvesti sve (JSON/CSV) ili uvesti prethodno izvezeni JSON.
8. „◈ NFC" pokreće čitanje NFC oznaka (ako preglednik podržava Web NFC).

## Privatnost i mreža

- **Lokalna pohrana:** IndexedDB, baza `ASFAN_FO` (verzija 3), spremnici `recs` (izvješća, uključujući fotografiju i zvuk) i `tracks` (GPS trase, od 1.1.0; stara baza nadograđuje se automatski, izvješća ostaju). `localStorage` se ne koristi.
- **Mreža:** aplikacija ne sadrži pozive `fetch` i ima CSP politiku s `connect-src 'self'`; ne kontaktira poslužitelje trećih strana. Poveznica „Coffee" otvara se samo na klik.
- Napomena: glasovno diktiranje koristi značajku prepoznavanja govora preglednika, koja u nekim preglednicima (npr. Chrome) može slati zvuk usluzi proizvođača preglednika; aplikacija to ne kontrolira.
- **Osjetljivi podaci:** izvješća sadrže GPS lokaciju, fotografije, audiozapise i bilješke, pohranjene nešifrirano u IndexedDB-u na uređaju; gumb „SHARE" i preuzimanje JSON-a mogu ih iznijeti iz aplikacije. Brisanje podataka web-mjesta briše arhivu; za sigurnosnu kopiju izvezite JSON. Na zajedničkom ili izgubljenom telefonu izvješća može pročitati svatko tko ima pristup profilu preglednika.
- Bez analitike.

## Lokalna upotreba / izvan mreže

Preuzmite `index.html` i otvorite ga preko `localhost` (npr. `python3 -m http.server 8080`) ili s HTTPS poslužitelja; senzori i kamera zahtijevaju siguran kontekst. Internet nije potreban. Dostupnost senzora ovisi o uređaju i pregledniku.

## Izvoz Darwin Core (GBIF) i iNaturalist

Iz Arhive: **⬇ Darwin Core** i **⬇ iNaturalist** (CSV, UTF-8, bez BOM-a).

- **Darwin Core** (za GBIF / IPT / GBIF validator): `occurrenceID` (`urn:fieldobserver:<moment>`), `basisOfRecord=HumanObservation`, `occurrenceStatus=present`, `eventDate` (ISO 8601, UTC), `decimalLatitude`, `decimalLongitude`, `geodeticDatum=EPSG:4326`, `coordinateUncertaintyInMeters` (točnost GPS-a), `minimumElevationInMeters`/`maximumElevationInMeters` (visina GPS-a), `scientificName` (**prazno**), `recordedBy` (prazno), `occurrenceRemarks` (bilješka), `associatedMedia` (prazno), `datasetName`, `dynamicProperties` (JSON s azimutom, kutom elevacije, lux, baterijom).
- **iNaturalist** čita prvih 8 stupaca CSV-a **po položaju** (nazivi zaglavlja se zanemaruju): Taxon name, Date observed, Description, Place name, Latitude, Longitude, Tags, Geoprivacy. Datoteka slijedi taj redoslijed; datum nosi lokalni pomak od UTC-a.
- **Važno:** aplikacija ne bilježi vrstu, pa su `scientificName` / „Taxon name" prazni; ispunite ih (npr. u proračunskoj tablici) prije prijenosa, inače GBIF/iNaturalist ne mogu povezati opažanje s taksonom. Bilješke koje počinju s `=`, `+`, `-`, `@` dobivaju apostrof na početku (zaštita od formula proračunskih tablica).
- **Fotografije: u ZIP izvozu (v2.2.0), ne u CSV-u.** Nisu uključene u CSV (bile bi golemi base64 prikazi slika, koje GBIF ne prihvaća kao `associatedMedia`); ostaju u izvozu JSON / `.fff.json`. Pravi Darwin Core Archive s proširenjem Simple Multimedia (meta.xml) još nije implementiran; ZIP izvoz to nije.
- Kompatibilnost s vanjskim uslugama testirana je samo na strukturi datoteke, a ne na stvarnim prijenosima; provjerite rezultat u GBIF validatoru / na stranici za uvoz iNaturalista.

## ZIP izvoz s fotografijama i zvukom (v2.2.0)

Iz Arhive: **⬇ ZIP + media** stvara ZIP (bez kompresije, CRC-32) s `occurrence.csv` (Darwin Core), fotografijama i audiozapisima kao datotekama u `media/` te `LEAME-README.txt` (RO + EN). Stupac `associatedMedia` sadrži relativne putanje odvojene s ` | `. ZIP je provjeren pomoću `zipfile` iz Pythona (CRC), a bajtovi medija pomoću SHA-256 u odnosu na IndexedDB (`tests/zip-media.test.mjs`).

**Ograničenja (nisu simulirana):**
- NIJE Darwin Core Archive (bez `meta.xml`/`eml.xml`); GBIF očekuje javne URL-ove za multimediju, pa se relativne putanje tamo ne mogu izravno unijeti. Nije testirano s GBIF-om.
- `scientificName` ostaje prazan: aplikacija ne bilježi vrstu (to bi bila promjena sheme).
- Obični Darwin Core CSV nepromijenjen je (bez medija). Nove oznake na fr/it/es/pt/de/hu strojni su prijevodi, označeni kao takvi.

## Povijest / Popis promjena

### 2.2.0 — 2026-10-27
- ZIP izvoz s fotografijama i zvukom kao datotekama (nije Darwin Core Archive).

- **2.1.0 — 2026-10-27:** izvoz **Darwin Core** (GBIF) i CSV **iNaturalist** iz Arhive (fotografije: planirano); retci Status/Izvan mreže; CHANGELOG.md (prethodna: v2.0.0).

### 1.3.7 — 2026-10-23

- Ispravak: uvoz paketa .fff.json čiji je unutarnji sadržaj `null` više ne baca neuhvaćenu iznimku (sada javlja „nema valjanih zapisa"); CSP hash ponovno izračunan.

### 1.3.6 — 2026-10-23
- Izvorni alert/confirm/prompt zamijenjeni su pristupačnim, prevedenim dijalozima FFF.dialog (fff-kit 1.2.0).

### 1.3.4 — 2026-10-22

fff-kit 1.1.4: dodirne površine i minimalna veličina teksta. Dodirne površine/tekst ispravljeni u aplikaciji.

### 1.3.3 — 2026-10-22
- Pristupačnost: jasan prsten fokusa na traci bilježaka (kontrast najmanje 3:1).

### 1.3.2 — 2026-10-22

fff-kit 1.1.2: PBKDF2 sa 600 000 iteracija, zaštita od clickjackinga.

### 1.3.1 — 2026-10-22
- GPS se više ne zatražuje pri otvaranju aplikacije: upit za dopuštenje lokacije pojavljuje se pri prvoj interakciji (ili odmah ako je već odobreno).
- Potvrda brisanja zapisa prevedeni je modalni dijalog umjesto confirm() preglednika.
- Pristupačnost: polje bilježaka i polje uvoza arhive sada imaju nazive koje najavljuju čitači zaslona.
- Mobilno: tekst je najmanje 12 px, a gumbi i polja imaju veće dodirne površine na uskim zaslonima.

### 18. listopada 2026. — verzija 1.2.0
- Novo: „↗ Bolta" (nebo na GPS položaju: uživo u GPS traci; u arhivi, za nova izvješća, na mjestu i u trenutku izvješća). Nova izvješća čuvaju UTC trenutak (`t`), koji se koristi i u GPX-u. Položaj u poveznici zaokružen je na ~1 km.

### 14. listopada 2026. — verzija 1.1.0
- Novo: GPS trasa, izvoz GPX 1.1, paket `.fff.json` (izvoz/uvoz), QR kod na izvješću (položaj ili tekst), ispis arhive, prozor „Transparentnost" (fff-kit: core, label, bundle, qr). Baza IndexedDB prelazi na verziju 3 (novi spremnik `tracks`). Novi testovi: `tests/fff-r8.test.mjs`. CSP: hash skripte ponovno izračunan.

### 12. listopada 2026. — verzija 1.0.4
- 1.0.4 — 2026-10-12: verzija i datum posljednjeg ažuriranja prikazuju se u aplikaciji

### 11. listopada 2026. (treći prolaz) — verzija 1.0.3
- CSV izvoz: stupac `baterie_pct` zapisivao je razlomak 0–1 (1 za 100 %); sada zapisuje postotak (100).
- Zaslon aktivacije više ne blokira aplikaciju kad kamera nije dostupna (file://, računalo): gumb „CONTINUĂ FĂRĂ CAMERĂ". CSP: hash ponovno izračunan.

### 11. listopada 2026. (drugi prolaz) — verzija 1.0.2
- Arhiva: pretraga, potpuni izvoz JSON i CSV (ćelije zaštićene od tumačenja kao formule), uvoz JSON-a s provjerom polja, koordinate s ispravnim polutkama (N/S, E/W (V na rumunjskom); prije fiksno „°N/°E", čak i za negativne vrijednosti) i poveznica „karta", poruka o praznoj arhivi s uputom, `aria-label` na gumbima s emotikonima, dijalog s fokusom i Esc, toast kao regija `status`. CSP: hash ponovno izračunan. Snimka zaslona ažurirana.

### 11. listopada 2026.
- Verzija 1.0.1 (u naslovu, početnom zaslonu i komentaru u kodu).
- Pristupačnost: zaglavlje (`<header>` s `<h1>`), `<main>` i widget podrške kao orijentir; axe-core prijavljuje 0 povreda pri 1280 i 360 px.
- Pilula Buy Me a Coffee više ne prekriva traku gumba (AUDIO, TORȚĂ, NFC, ARHIVĂ): nalazi se desno, na sredini tražila, a na uskom zaslonu počinje skupljena.
- Gumb „ACTIVARE COMPLETĂ" ostajao je na „⏳..." nakon aktivacije: sada prikazuje „✓ ACTIV".
- Sigurnost: 15 ugrađenih rukovatelja `onclick` zamijenjeno je delegiranim rukovateljem; CSP koristi SHA-256 hash za skriptu, bez `'unsafe-inline'` u `script-src`.

## Licencija

MIT — vidi datoteku LICENSE

## Revizija

2026-10-10: provjereno je da kod ne sadrži `fetch`/XHR/WebSocket ni vanjske resurse (uz simulirana dopuštenja nema mrežnih zahtjeva). Naziv aplikacije u sučelju i u bazi podataka (`ASFAN_FO`) sadrži „ASFAN"; nije mijenjan. Ispravljeni su blokirano zumiranje (viewport), kontrast i skriveni element koji može primiti fokus.

## Autor

Alexio — Alexandru-Ionuț Chiuță. Kontakt: alexio@trom.tf

## English summary

Field Observer je jednodatotečni mobilni terenski alat na rumunjskom jeziku: GPS uživo, kompas, kretanje, okolno svjetlo, razina zvuka, kamera s prepoznavanjem QR/crtičnih kodova, svjetiljka i NFC, uz spremljena terenska izvješća (baza IndexedDB `ASFAN_FO`) s bilješkama, fotografijom i zvukom, izvozom JSON i dijeljenjem. Bez mrežnih zahtjeva (CSP connect-src 'self'). Licencija MIT.

Novo u 1.1.0: snimanje GPS trase (samo u prvom planu), izvoz GPX 1.1 izvješća i trasa, arhivski paket `.fff.json` (izvoz/uvoz), QR kod za svako izvješće (položaj geo: ili kratak tekst), pregled za ispis arhive i dijalog „Transparentnost". Sučelje ostaje samo na rumunjskom. Komplet ne dodaje mrežne zahtjeve.
