# Field Observer

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.4.3 · **Soñki yañartma:** 2026 senesi 22 Kasım

**Vaziyet:** sabit · **Oflayn:** tam

Arayüz tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Telefonıñızda saa közetici: GPS, pusula, areket, yaqtılıq, ses, kamera, NFC ve yerli saqlanğan raportlar.

**Canlı ilova:** https://chiuta.github.io/FieldObserver/

![Ekran körüntisi](screenshot.en.png)

## Bu nedir

ASFAN Field Observer (v1.2.0) telefonlar içün tasarlanğan bir dosyalı ilovadır; cihaznıñ sensor malümatlarını real vaqıtta köstere ve saada "raportlar" (sensor malümatı, kaydetme, fotoğraf, ses yazısı) saqlamağa imkân bere. Arayüz 8 tillidir (RO, EN, FR, IT, ES, PT, DE, HU).

## İmkânlar

- Vaziyet çubuğı: saat, yaqtılıq (lux), şebeke, batareya seviyesi, GPS koordinatları.
- Kerekli izinlerni bir areketnen soraycaq "▶ ACTIVARE COMPLETĂ" düymesi; baştan başlamaq içün "RESET PERMISIUNI"; kamera/mikrofon yoq olğanda da (masaüstü, file://) ilovanı açqan "CONTINUĂ FĂRĂ CAMERĂ".
- Grafik üst qatlamlı kamera körüv oynası (arqa/ögdeki kamera; eki kere basuv kamerağa almaştıra).
- Paneller: **BUSOLĂ** (azimut ve yöneliş), **MIȘCARE** (tezleşüv m/s², burçaq sürati °/s), **AUDIO** (dB ile seviye), **LUMINĂ** (lux, sensor olsa), **BATERIE**, **REȚEA**.
- Düymeler: START (kamera), **FOTO**, **AUDIO** (yazma), **TORȚĂ** (cihaz izin berse), **NFC**, **SALVARE**, **ARHIVĂ**.
- Brauzer `BarcodeDetector` destekleğende, kamera körüntisinde QR / EAN-13 / Code 128 / Data Matrix / Aztec kodlarını tapuv.
- Sesnen diktovlı kaydetme sahası (`ro-RO`, brauzer söz tanıtuvnı teklif etse), sesli tasdıqlamalar ("Raport salvat") ve titreşim.
- Mümkün olğanda ekranı açıq tutmaq içün Wake Lock.
- Raport arhivi: fotoğraf körmek, ses yazısını oynatmaq, paylaşuv (Web Share ya da panoğa kopiyalav), JSON yükletüv, yoq etüv; kaydetme/tarih boyunca qıdıruv, bütün arhivnen (fotoğraf/sesli JSON) ya da cedvelniñ (CSV, medyasız) tışqa ketirilmesi, evelden tışqa ketirilgen JSON'nıñ içeri alınması (saalar tekşerile), N/S ve E/W (romencede V) ile koordinatlar ve "xarita" bağlantısı (`geo:`, telefonnıñ xarita ilovasını açar), Esc panelni qapatır.

## Yañı imkânlar (1.1.0)

- **GPS izi** (alt çubıqtaki 🥾 TRASEU düymesi): saifa açıq ve aktiv qalğan müddette cayları yaza. Nöqta evelkisinden eñ az 5 m uzaqta qoşula ve doğrulığı 100 m'den fena olğan cayları nazarğa alınmay; bir iz içün sınır 50.000 nöqtedir. İz IndexedDB'de (`tracks` saqlağıçı) azıq-azıq saqlana. **Çeklev:** brauzerler arqa planda ya da ekran sönük olğanda saifağa GPS bermeyler; bu halde o aralıqta nöqteler eksik qala (hiç bir şey interpolyasiya etilmey).
- **GPX 1.1 tışqa ketirüv** (arhiv → ⬇ GPX): raport cayları nöqte (`wpt`; yüksekçe, vaqıt, kaydetme, azimut ve doğrulıq tarifte) ola, izler ise `trk`/`trkseg` ola. GPX oquğan er bir xarita ya da GPS programında açıla. GPS'siz raportlar atlana (hiç bir koordinat uydurılmay).
- **`.fff.json` paketi** (arhiv → ⬇ .fff.json): bütün arhiv (fotoğraf/sesli raportlar ve izler) `fff-bundle` formatlı dosyada; arhivden de içeri alına bile (⬆ IMPORT endi bu formatnı da qabul ete; `app` tekşerile). **Kaydetme:** kitniñ "Şeffaflıq" penceresindeki yedek yalıñız `localStorage` ile işley ve ilova onı qullanmay; arhiv içün Arhiv panelindeki düymelerni qullanıñız.
- **Raportta QR kodu** (er raportta ▦ QR): kodda ya cay (`geo:lat,lon`, telefon onı xarita ilovasında açar), ya da tarih, cay, azimut ve kaydetme (ilk 300 işaret) olğan qısqa metin buluna. Yerli olaraq yaratıla.
- **Basuv** (arhiv → 🖨 TIPĂREȘTE): temiz cedvel, aq fon, düymesiz ve fotoğrafsız.
- **Şeffaflıq** (arhiv → ℹ TRANSPARENȚĂ): şebeke (0 tış taleb), saqlav, izinler ve SHA-256 ile dosya tekşerüvi kösterilgen standart "trade-free" pencere.

Arayüz 8 tillidir (RO, EN, FR, IT, ES, PT, DE, HU); romence haricindeki tercimeler avtomatik olıp ana tilinde söyleşiciler tarafından tekşerilmegen.

## "fff-kit" kiti

`index.html` içine kömülgen modüller: `core`, `label`, `bundle`, `qr` (QR kod yaratıcısı, şebekesiz). Olarsız ilova aynı şekilde işley, amma QR düymesi ve Şeffaflıq penceresi olmay (sınalğan). `app.json` dosyası şebekeni, izinlerni ve dosyanıñ SHA-256 qıymetini tarif ete.

## Sınavlar

`node tests/fff-r8.test.mjs` (Playwright, şebeke bloklanğan): sınav kontekstinden simulyasiya etilgen cayları olğan iz (brauzerniñ aqiqiy geolokatsiya API'si), GPX (doğru tüzülgen XML, hususiy işaretler), `.fff.json` paketi (tışqa ketirüv, içeri almaq, yabancı paketniñ ret etilüvi), kitniñ deşifratorı ile keri okulğan QR kodu, basuv, axe-core 0 bozuqlıq (diyaloglar da), 360 px, kitsiz.

## Qullanıcı rehberi

1. Saifanı telefonıñızda **HTTPS** ya da `localhost` üzerinden açıñız (kamera emniyetsiz HTTP üzerinden işlemey; ilova ihtar köstere).
2. "▶ ACTIVARE COMPLETĂ" düymesine basıñız ve izinlerni beriñiz (yer, kamera, mikrofon, areket/yöneliş sensorları).
3. BUSOLĂ, MIȘCARE, AUDIO, LUMINĂ, BATERIE, REȚEA panellerini közetiñiz.
4. Kamera içün "START" düymesine basıñız; körüntige eki kere basuv kamerağa almaştıra. "FOTO", "AUDIO" (yazuvnı başlat/toqtat) ve "TORȚĂ" düymelerini qullanıñız.
5. Metin sahasına kaydetme yazıñız (ya da mikrofon düymesinen diktovlañız).
6. "SALVARE" düymesine basıñız: raport (vaqıt, GPS, yöneliş, areket, yaqtılıq, batareya, şebeke, kaydetme, soñki fotoğraf / ses yazısı) yerli olaraq saqlana. Malümat bazası yoq olsa ya da saqlav muvaffaqiyetsiz olsa, bir JSON dosyası yükletile.
7. "ARHIVĂ" raportlarnı sıralay; ondan qıdırıp, körip, paylaşıp, yükletip (JSON), yoq etip, er şeyni tışqa ketirip (JSON/CSV) ya da evelden tışqa ketirilgen JSON'nı içeri ala bilesiñiz.
8. "◈ NFC" NFC etiketlerini oquvnı başlata (brauzer Web NFC'ni desteklese).

## Mahremlik ve şebeke

- **Yerli saqlav:** IndexedDB, `ASFAN_FO` bazası (sürüm 3), `recs` saqlağıçları (raportlar, fotoğraf ve sesni de ketirip) ve `tracks` (GPS izleri, 1.1.0'dan berli; eski baza avtomatik yañartıla, raportlar qala). `localStorage` qullanılmay.
- **Şebeke:** ilovada hiç bir `fetch` çağırışı yoq ve `connect-src 'self'` olğan CSP siyaseti bar; üçünci taraf serverlerge baqlanmay. "Coffee" bağlantısı yalıñız basqanda açıla.
- Qayd: sesnen diktovlav brauzerniñ söz tanıtuv funktsiyasını qullana; bazı brauzerlerde (meselâ Chrome) bu ses brauzer yapıcısınıñ hızmetine yibere bile; ilova bunı teñşemey.
- **Hassas malümat:** raportlarda GPS yeri, fotoğraflar, ses yazıları ve kaydetmeler bulunalar; olar cihazda IndexedDB'de şifrelenmeden saqlanalar; "SHARE" düymesi ve JSON yükletüv olarnı ilovadan çıqara bile. Sayt malümatınıñ temizlenüvi arhivni yoq ete; yedek içün JSON tışqa ketiriñiz. Paylaşılğan ya da yoğalğan telefonda raportlarnı brauzer profiline kirüvi olğan er kes oqıy bile.
- Analitika yoq.

## Yerli / oflayn qullanuv

`index.html` dosyasını yükletip `localhost` üzerinden (meselâ `python3 -m http.server 8080`) ya da HTTPS serverinden açıñız; sensorlar ve kamera emniyetli kontekst talap eteler. İnternet kerek degil. Sensorlarnıñ mevcutlığı cihazğa ve brauzerge bağlı.

## Darwin Core (GBIF) ve iNaturalist tışqa ketirüvi

Arhivden: **⬇ Darwin Core** ve **⬇ iNaturalist** (CSV, UTF-8, BOM yoq).

- **Darwin Core** (GBIF / IPT / GBIF doğrulayıcısı içün): `occurrenceID` (`urn:fieldobserver:<moment>`), `basisOfRecord=HumanObservation`, `occurrenceStatus=present`, `eventDate` (ISO 8601, UTC), `decimalLatitude`, `decimalLongitude`, `geodeticDatum=EPSG:4326`, `coordinateUncertaintyInMeters` (GPS doğrulığı), `minimumElevationInMeters`/`maximumElevationInMeters` (GPS yüksekçesi), `scientificName` (**boş**), `recordedBy` (boş), `occurrenceRemarks` (kaydetme), `associatedMedia` (boş), `datasetName`, `dynamicProperties` (azimut, yüksekçe burçağı, lux, batareya ile JSON).
- **iNaturalist** CSV'niñ ilk 8 sütunını **yerine köre** oqıy (başlıq adları nazarğa alınmay): Taxon name, Date observed, Description, Place name, Latitude, Longitude, Tags, Geoprivacy. Dosya bu tertipni tuta; tarih yerli UTC farqını taşıy.
- **Mühim:** ilova türni yazmay, onıñ içün `scientificName` / "Taxon name" boştır; yüklemezden evel olarnı toldurıñız (meselâ cedvelde), aksi halde GBIF/iNaturalist közetüvni taksonğa bağlay almay. `=`, `+`, `-`, `@` ile başlağan kaydetmelerniñ başına apostrof qoşula (cedvel formula qorçalavı).
- **Fotoğraflar: ZIP tışqa ketirüvinde (v2.2.0), CSV'de degil.** Olar CSV'ge kirsetilmeyler (pek büyük base64 körüntiler olur edi, GBIF olarnı `associatedMedia` olaraq qabul etmey); JSON / `.fff.json` tışqa ketirüvinde qalalar. Simple Multimedia kenişletüvi (meta.xml) olğan aqiqiy Darwin Core Archive alâ de yapılmağan; ZIP tışqa ketirüvi bu degil.
- Tış hızmetlernen uyumlılıq yalıñız dosya strukturasında sınaldı, aqiqiy yükletüvlerde degil; neticeni GBIF doğrulayıcısında / iNaturalist içeri almaq saifasında tekşeriñiz.

## Fotoğraf ve sesli ZIP tışqa ketirüvi (v2.2.0)

Arhivden: **⬇ ZIP + media** `occurrence.csv` (Darwin Core), `media/` içinde dosya olaraq fotoğraflar ve ses yazıları ve `LEAME-README.txt` (RO + EN) olğan ZIP (stored, CRC-32) yarata. `associatedMedia` sütununda ` | ` ile ayırılğan nisbiy yollar buluna. ZIP Python'nıñ `zipfile` modulinen (CRC) ve medya baytları IndexedDB'ge qarşı SHA-256 ile tekşerildi (`tests/zip-media.test.mjs`).

**Çeklevler (simulyasiya etilmegen):**
- Bu Darwin Core Archive DEGİL (`meta.xml`/`eml.xml` yoq); GBIF multimedia içün ammaviy URL'ler küte, onıñ içün nisbiy yollar oraya doğrudan qabul etilip olmay. GBIF ile sınalmağan.
- `scientificName` boş qala: ilova türni yazmay (bu şema deñişikligi olur edi).
- Adiy Darwin Core CSV deñişmedi (medya yoq). fr/it/es/pt/de/hu tillerindeki yañı yarlıqlar maşina tercimesidir, işaretlengen.

## Tarih / Deñişiklikler jurnalı

### 2.2.0 — 2026-10-27
- Fotoğraf ve ses dosya olaraq olğan ZIP tışqa ketirüvi (Darwin Core Archive degil).

- **2.1.0 — 2026-10-27:** Arhivden **Darwin Core** (GBIF) tışqa ketirüvi ve **iNaturalist** CSV (fotoğraflar: planlaştırılğan); Vaziyet/Oflayn satırları; CHANGELOG.md (evelki: v2.0.0).

### 1.3.7 — 2026-10-23

- Tüzetme: içki mazmunı `null` olğan .fff.json paketini içeri almaq endi tutulmağan istisna çıqarmay ("yaraqlı yazı yoq" dep bildire); CSP hash'i yañıdan esaplandı.

### 1.3.6 — 2026-10-23
- Yerli alert/confirm/prompt erişilebilir ve tercime etilgen FFF.dialog diyaloglarına almaştırıldı (fff-kit 1.2.0).

### 1.3.4 — 2026-10-22

fff-kit 1.1.4: tokunuv ammaçları ve eñ az metin ölçüsi. Tokunuv ammaçları/metin ilovada tüzetildi.

### 1.3.3 — 2026-10-22
- Erişilebilirlik: kaydetme çubuğında añlaşılır odaq halqası (eñ az 3:1 kontrast).

### 1.3.2 — 2026-10-22

fff-kit 1.1.2: 600.000 iterasiyalı PBKDF2, clickjacking'ge qarşı qorçalav.

### 1.3.1 — 2026-10-22
- GPS endi ilova açılğanda soralmay: yer izni soravı ilk etkileşimde (ya da evelden berilgen olsa derhal) çıqa.
- Yazını yoq etüv tasdığı brauzerniñ confirm() penceresi deveri tercime etilgen modal diyalogtır.
- Erişilebilirlik: kaydetme sahası ve arhiv içeri almaq sahası endi ekran oquvcıları tarafından añdırılğan adlarğa saip.
- Mobil: metin eñ az 12 px'tir ve dar ekranlarda düymeler ve sahalar büyükçe tokunuv ammaçlarına saip.

### 2026 senesi 18 Oktâbir — sürüm 1.2.0
- Yañı: "↗ Bolta" (GPS yerindeki köv: GPS çubuğında canlı; arhivde yañı raportlar içün raportnıñ yerinde ve vaqıtında). Yañı raportlar UTC anını (`t`) saqlaylar, bu GPX'te de qullanıla. Bağlantıdaki yer taqriben 1 km'ge yuvarlaqlana.

### 2026 senesi 14 Oktâbir — sürüm 1.1.0
- Yañı: GPS izi, GPX 1.1 tışqa ketirüvi, `.fff.json` paketi (tışqa ketirüv/içeri almaq), raportta QR kodu (cay ya da metin), arhivni basuv, "Şeffaflıq" penceresi (fff-kit: core, label, bundle, qr). IndexedDB bazası 3-cü sürümge keçe (yañı `tracks` saqlağıçı). Yañı sınavlar: `tests/fff-r8.test.mjs`. CSP: skript hash'i yañıdan esaplandı.

### 2026 senesi 12 Oktâbir — sürüm 1.0.4
- 1.0.4 — 2026-10-12: sürüm ve soñki yañartma tarihi ilovada kösterile

### 2026 senesi 11 Oktâbir (üçünci keçiş) — sürüm 1.0.3
- CSV tışqa ketirüvi: `baterie_pct` sütuni 0–1 kesirini yaza edi (100% içün 1); endi yüzdeni yaza (100).
- Aktivleştirüv ekranı kamera yoq olğanda (file://, masaüstü) endi ilovanı bloklamay: "CONTINUĂ FĂRĂ CAMERĂ" düymesi. CSP: hash yañıdan esaplandı.

### 2026 senesi 11 Oktâbir (ekinci keçiş) — sürüm 1.0.2
- Arhiv: qıdıruv, tam JSON ve CSV tışqa ketirüvi (cedvel formulası olaraq añlanmağa qarşı qorçalanğan çeynekler), saa tekşerüvli JSON içeri almaq, doğru yarımküreli koordinatlar (N/S, E/W (romencede V); evelce fiks "°N/°E", menfiy qıymetler içün de) ve "xarita" bağlantısı, yol köstergenli boş arhiv haberi, emoji düymelerinde `aria-label`, odaqlı ve Esc'li diyalog, `status` region olaraq toast. CSP: hash yañıdan esaplandı. Ekran körüntisi yañartıldı.

### 2026 senesi 11 Oktâbir
- Sürüm 1.0.1 (serlevada, bașlanğıç ekranında ve kod şerhinde).
- Erişilebilirlik: serlevha (`<h1>` ile `<header>`), `<main>` ve destek vidjeti landmark olaraq; axe-core 1280 ve 360 px'te 0 bozuqlıq bildire.
- Buy Me a Coffee kapsulı endi düyme çubuğını (AUDIO, TORȚĂ, NFC, ARHIVĂ) kapamay: oñ tarafta, körüv oynasınıñ ortasında tura ve dar ekranda yığılğan başlana.
- "ACTIVARE COMPLETĂ" düymesi aktivleştirmeden soñ "⏳..." üstünde qala edi: endi "✓ ACTIV" köstere.
- Emniyet: 15 satır içi `onclick` işleyici delegatlı işleyiciğe almaştırıldı; CSP skript içün SHA-256 hash'i qullana, `script-src` içinde `'unsafe-inline'` yoq.

## Lisenziya

MIT — LICENSE dosyasına baqıñız

## Denetim

2026-10-10: kodda `fetch`/XHR/WebSocket ya da tış resurslar olmağanı tekşerildi (simulyasiya etilgen izinlernen şebeke talapları yoq). Arayüzdeki ve bazadaki (`ASFAN_FO`) ilova adı "ASFAN" ihtiva ete; deñiştirilmedi. Bloklanğan zoom (viewport), kontrast ve odaqlanılabilir gizli element tüzetildi.

## Müellif

Alexio — Alexandru-Ionuț Chiuță. Alâqa: alexio@trom.tf

## İngiliz tilinde hulâsa

Field Observer bir dosyalı, romence arayüzli mobil saa aletidir: canlı GPS, pusula, areket, ortam yaqtılığı, ses seviyesi, QR/barkod tapuvlı kamera, fener ve NFC, ayrıca kaydetme, fotoğraf ve sesli saqlanğan saa raportları (IndexedDB bazası `ASFAN_FO`), JSON tışqa ketirüvi ve paylaşuv. Şebeke talapları yoq (CSP connect-src 'self'). MIT lisenziyası.

1.1.0'daki yañılıqlar: GPS izi yazuvı (yalıñız ögde planda), raportlarnıñ ve izlerniñ GPX 1.1 tışqa ketirüvi, `.fff.json` arhiv paketi (tışqa ketirüv/içeri almaq), er raport içün QR kodu (geo: yeri ya da qısqa metin), arhivniñ basuv körünişi ve "Şeffaflıq" diyalogı. UI yalıñız romence qala. Kit hiç bir şebeke talabı qoşmay.
