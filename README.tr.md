# Field Observer

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.4.3 · **Son güncelleme:** 22 Kasım 2026

**Durum:** kararlı · **Çevrimdışı:** tam

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Telefonunuzda saha gözlemcisi: GPS, pusula, hareket, ışık, ses, kamera, NFC ve yerel olarak kaydedilen raporlar.

**Canlı uygulama:** https://chiuta.github.io/FieldObserver/

![Ekran görüntüsü](screenshot.en.png)

## Nedir

ASFAN Field Observer (v1.2.0), telefonlar için tasarlanmış tek dosyalı bir uygulamadır; cihazın sensör verilerini gerçek zamanlı olarak gösterir ve sahada "rapor" (sensör verileri, not, fotoğraf, ses kaydı) kaydetmeye olanak tanır. Arayüz 8 dillidir (RO, EN, FR, IT, ES, PT, DE, HU).

## Özellikler

- Durum çubuğu: saat, ışık (lux), ağ, pil seviyesi, GPS koordinatları.
- Gerekli izinleri tek bir hareketle isteyen "▶ ACTIVARE COMPLETĂ" düğmesi; baştan başlamak için "RESET PERMISIUNI"; kamera/mikrofon kullanılamadığında (masaüstü, file://) bile uygulamayı açan "CONTINUĂ FĂRĂ CAMERĂ".
- Grafik bir bindirmeyle kamera vizörü (arka/ön kamera; çift dokunuş kamerayı değiştirir).
- Paneller: **BUSOLĂ** (azimut ve yön), **MIȘCARE** (ivme m/s², açısal hız °/s), **AUDIO** (dB cinsinden seviye), **LUMINĂ** (lux, sensör varsa), **BATERIE**, **REȚEA**.
- Düğmeler: START (kamera), **FOTO**, **AUDIO** (kayıt), **TORȚĂ** (cihaz izin veriyorsa), **NFC**, **SALVARE**, **ARHIVĂ**.
- Tarayıcı `BarcodeDetector` desteklediğinde, kamera görüntüsünde QR / EAN-13 / Code 128 / Data Matrix / Aztec kodlarının algılanması.
- Sesle dikte (`ro-RO`, tarayıcı konuşma tanıma sunuyorsa), sesli onaylar ("Raport salvat") ve titreşim içeren not alanı.
- Mümkün olduğunda ekranı açık tutmak için Wake Lock.
- Rapor arşivi: fotoğraf görüntüleme, ses kaydı oynatma, paylaşma (Web Share veya panoya kopyalama), JSON indirme, silme; nota/tarihe göre arama, tüm arşivin (fotoğraf/ses içeren JSON) veya tablonun (CSV, medya olmadan) dışa aktarılması, daha önce dışa aktarılmış JSON'un içe aktarılması (alanlar doğrulanır), N/S ve E/W (Rumencede V) ile koordinatlar ve bir "harita" bağlantısı (`geo:`, telefonun harita uygulamasını açar), Esc paneli kapatır.

## Yeni özellikler (1.1.0)

- **GPS izi** (alt çubuktaki 🥾 TRASEU düğmesi): sayfa açık ve etkin kaldığı sürece konumları kaydeder. Bir nokta, bir öncekinden en az 5 m uzakta eklenir ve doğruluğu 100 m'den kötü olan konumlar yok sayılır; bir iz için sınır 50.000 noktadır. İz, IndexedDB'ye (`tracks` deposu) artımlı olarak kaydedilir. **Sınırlama:** tarayıcılar arka planda veya ekran kapalıyken sayfaya GPS sağlamaz; bu durumda o aralıktaki noktalar eksik kalır (hiçbir şey enterpole edilmez).
- **GPX 1.1 dışa aktarma** (arşiv → ⬇ GPX): rapor konumları nokta (`wpt`; yükseklik, zaman, not, azimut ve doğruluk açıklamada) olur, izler ise `trk`/`trkseg` olur. GPX okuyan her harita veya GPS programında açılır. GPS'siz raporlar atlanır (hiçbir koordinat uydurulmaz).
- **`.fff.json` paketi** (arşiv → ⬇ .fff.json): tüm arşiv (fotoğraf/ses içeren raporlar ve izler) `fff-bundle` biçiminde bir dosyada; arşivden de içe aktarılabilir (⬆ IMPORT artık bu biçimi de kabul eder; `app` denetlenir). **Not:** kitin "Şeffaflık" penceresindeki yedekleme yalnızca `localStorage` ile çalışır ve uygulama bunu kullanmaz; arşiv için Arşiv panelindeki düğmeleri kullanın.
- **Raporda QR kodu** (her raporda ▦ QR): kod ya konumu (`geo:lat,lon`; telefon bunu harita uygulamasında açar) ya da tarih, konum, azimut ve notu (ilk 300 karakter) içeren kısa bir metni barındırır. Yerel olarak üretilir.
- **Yazdırma** (arşiv → 🖨 TIPĂREȘTE): temiz bir liste, beyaz arka plan, düğmesiz ve fotoğrafsız.
- **Şeffaflık** (arşiv → ℹ TRANSPARENȚĂ): ağ (0 harici istek), depolama, izinler ve SHA-256 ile dosya doğrulamasını gösteren standart "trade-free" penceresi.

Arayüz 8 dillidir (RO, EN, FR, IT, ES, PT, DE, HU); Rumence dışındaki çeviriler otomatiktir ve anadili konuşanlarca doğrulanmamıştır.

## "fff-kit" kiti

`index.html` içine gömülü modüller: `core`, `label`, `bundle`, `qr` (QR kodu üreteci, ağsız). Bunlar olmadan uygulama aynı şekilde çalışır, ancak QR düğmesi ve Şeffaflık penceresi olmaz (test edildi). `app.json` dosyası ağı, izinleri ve dosyanın SHA-256 değerini tanımlar.

## Testler

`node tests/fff-r8.test.mjs` (Playwright, ağ engelli): test bağlamı üzerinden simüle edilen konumlarla iz (tarayıcının gerçek coğrafi konum API'si), GPX (iyi biçimlendirilmiş XML, özel karakterler), `.fff.json` paketi (dışa aktarma, içe aktarma, yabancı paketin reddi), kitin kod çözücüsüyle geri çözülen QR kodu, yazdırma, axe-core 0 ihlal (iletişim kutuları dahil), 360 px, kitsiz.

## Kullanım kılavuzu

1. Sayfayı telefonunuzda **HTTPS** veya `localhost` üzerinden açın (kamera güvensiz HTTP üzerinden çalışmaz; uygulama bir uyarı gösterir).
2. "▶ ACTIVARE COMPLETĂ" düğmesine basın ve izinleri verin (konum, kamera, mikrofon, hareket/yön sensörleri).
3. BUSOLĂ, MIȘCARE, AUDIO, LUMINĂ, BATERIE, REȚEA panellerini izleyin.
4. Kamera için "START" düğmesine basın; görüntüye çift dokunmak kamerayı değiştirir. "FOTO", "AUDIO" (kaydı başlat/durdur) ve "TORȚĂ" düğmelerini kullanın.
5. Metin alanına bir not yazın (veya mikrofon düğmesiyle dikte edin).
6. "SALVARE" düğmesine basın: rapor (zaman, GPS, yön, hareket, ışık, pil, ağ, not, son fotoğraf / ses kaydı) yerel olarak kaydedilir. Veritabanı kullanılamıyorsa veya kaydetme başarısız olursa bir JSON dosyası indirilir.
7. "ARHIVĂ" raporları listeler; buradan arama yapabilir, görüntüleyebilir, paylaşabilir, indirebilir (JSON), silebilir, her şeyi dışa aktarabilir (JSON/CSV) veya daha önce dışa aktarılmış bir JSON'u içe aktarabilirsiniz.
8. "◈ NFC", NFC etiketlerinin okunmasını başlatır (tarayıcı Web NFC'yi destekliyorsa).

## Gizlilik ve ağ

- **Yerel depolama:** IndexedDB, `ASFAN_FO` veritabanı (sürüm 3), `recs` depoları (fotoğraf ve ses dahil raporlar) ve `tracks` (GPS izleri, 1.1.0'dan beri; eski veritabanı otomatik olarak yükseltilir, raporlar kalır). `localStorage` kullanılmaz.
- **Ağ:** uygulama hiçbir `fetch` çağrısı içermez ve `connect-src 'self'` içeren bir CSP politikasına sahiptir; üçüncü taraf ana bilgisayarlarla iletişim kurmaz. "Coffee" bağlantısı yalnızca tıklandığında açılır.
- Not: sesle dikte, tarayıcının konuşma tanıma özelliğini kullanır; bu özellik bazı tarayıcılarda (ör. Chrome) sesi tarayıcı sağlayıcısının hizmetine gönderebilir; uygulama bunu denetlemez.
- **Hassas veriler:** raporlar GPS konumu, fotoğraflar, ses kayıtları ve notlar içerir; bunlar cihazda IndexedDB içinde şifrelenmeden saklanır; "SHARE" düğmesi ve JSON indirme bunları uygulamanın dışına çıkarabilir. Site verilerinin temizlenmesi arşivi siler; yedek için JSON dışa aktarın. Paylaşılan veya kaybolan bir telefonda raporlar, tarayıcı profiline erişimi olan herkes tarafından okunabilir.
- Analitik yok.

## Yerel / çevrimdışı kullanım

`index.html` dosyasını indirin ve `localhost` üzerinden (ör. `python3 -m http.server 8080`) veya bir HTTPS ana bilgisayarından açın; sensörler ve kamera güvenli bir bağlam gerektirir. İnternet gerekmez. Sensörlerin kullanılabilirliği cihaza ve tarayıcıya bağlıdır.

## Darwin Core (GBIF) ve iNaturalist dışa aktarma

Arşivden: **⬇ Darwin Core** ve **⬇ iNaturalist** (CSV, UTF-8, BOM yok).

- **Darwin Core** (GBIF / IPT / GBIF doğrulayıcısı için): `occurrenceID` (`urn:fieldobserver:<moment>`), `basisOfRecord=HumanObservation`, `occurrenceStatus=present`, `eventDate` (ISO 8601, UTC), `decimalLatitude`, `decimalLongitude`, `geodeticDatum=EPSG:4326`, `coordinateUncertaintyInMeters` (GPS doğruluğu), `minimumElevationInMeters`/`maximumElevationInMeters` (GPS yüksekliği), `scientificName` (**boş**), `recordedBy` (boş), `occurrenceRemarks` (not), `associatedMedia` (boş), `datasetName`, `dynamicProperties` (azimut, yükseklik açısı, lux, pil içeren JSON).
- **iNaturalist**, CSV'nin ilk 8 sütununu **konuma göre** okur (başlık adları yok sayılır): Taxon name, Date observed, Description, Place name, Latitude, Longitude, Tags, Geoprivacy. Dosya bu sırayı izler; tarih yerel UTC farkını taşır.
- **Önemli:** uygulama türü kaydetmez, bu nedenle `scientificName` / "Taxon name" boştur; yüklemeden önce bunları doldurun (ör. bir e-tabloda), aksi halde GBIF/iNaturalist gözlemi bir taksona bağlayamaz. `=`, `+`, `-`, `@` ile başlayan notların başına kesme işareti eklenir (e-tablo formülü koruması).
- **Fotoğraflar: ZIP dışa aktarmada (v2.2.0), CSV'de değil.** CSV'ye dahil edilmezler (çok büyük base64 görüntüleri olurdu, GBIF bunları `associatedMedia` olarak kabul etmez); JSON / `.fff.json` dışa aktarmasında kalırlar. Simple Multimedia uzantılı (meta.xml) gerçek bir Darwin Core Archive hâlâ uygulanmamıştır; ZIP dışa aktarma bu değildir.
- Harici hizmetlerle uyumluluk yalnızca dosya yapısı üzerinde test edildi, gerçek yüklemelerde değil; sonucu GBIF doğrulayıcısında / iNaturalist içe aktarma sayfasında kontrol edin.

## Fotoğraf ve ses içeren ZIP dışa aktarma (v2.2.0)

Arşivden: **⬇ ZIP + media**, `occurrence.csv` (Darwin Core), `media/` içinde dosya olarak fotoğraflar ve ses kayıtları ile `LEAME-README.txt` (RO + EN) içeren bir ZIP (stored, CRC-32) üretir. `associatedMedia` sütunu ` | ` ile ayrılmış göreli yolları içerir. ZIP, Python'un `zipfile` modülüyle (CRC) ve medya baytları IndexedDB'ye karşı SHA-256 ile doğrulandı (`tests/zip-media.test.mjs`).

**Sınırlar (simüle edilmedi):**
- Bir Darwin Core Archive DEĞİLDİR (`meta.xml`/`eml.xml` yok); GBIF çoklu ortam için herkese açık URL'ler bekler, bu nedenle göreli yollar oraya doğrudan alınamaz. GBIF ile test edilmedi.
- `scientificName` boş kalır: uygulama türü kaydetmez (bu bir şema değişikliği olurdu).
- Düz Darwin Core CSV değişmedi (medya yok). fr/it/es/pt/de/hu içindeki yeni etiketler makine çevirisidir, işaretlenmiştir.

## Geçmiş / Değişiklik günlüğü

### 2.2.0 — 2026-10-27
- Fotoğraf ve sesin dosya olarak yer aldığı ZIP dışa aktarma (Darwin Core Archive değil).

- **2.1.0 — 2026-10-27:** Arşivden **Darwin Core** (GBIF) dışa aktarma ve **iNaturalist** CSV (fotoğraflar: planlandı); Durum/Çevrimdışı satırları; CHANGELOG.md (önceki: v2.0.0).

### 1.3.7 — 2026-10-23

- Düzeltme: iç içeriği `null` olan bir .fff.json paketini içe aktarmak artık yakalanmamış bir istisna fırlatmıyor ("geçerli kayıt yok" bildiriyor); CSP karması yeniden hesaplandı.

### 1.3.6 — 2026-10-23
- Yerel alert/confirm/prompt, erişilebilir ve çevrilmiş FFF.dialog iletişim kutularıyla değiştirildi (fff-kit 1.2.0).

### 1.3.4 — 2026-10-22

fff-kit 1.1.4: dokunma hedefleri ve asgari metin boyutu. Dokunma hedefleri/metin uygulamada düzeltildi.

### 1.3.3 — 2026-10-22
- Erişilebilirlik: not çubuğunda net odak halkası (en az 3:1 kontrast).

### 1.3.2 — 2026-10-22

fff-kit 1.1.2: 600.000 yinelemeli PBKDF2, tıklama hırsızlığı (clickjacking) koruması.

### 1.3.1 — 2026-10-22
- GPS artık uygulama açıldığında istenmiyor: konum izni istemi ilk etkileşimde (veya zaten verilmişse hemen) görünür.
- Kayıt silme onayı, tarayıcının confirm() penceresi yerine çevrilmiş bir kalıcı iletişim kutusudur.
- Erişilebilirlik: not alanı ve arşiv içe aktarma alanı artık ekran okuyucular tarafından seslendirilen adlara sahip.
- Mobil: metin en az 12 px'tir ve dar ekranlarda düğmeler ve alanlar daha büyük dokunma hedeflerine sahiptir.

### 18 Ekim 2026 — sürüm 1.2.0
- Yeni: "↗ Bolta" (GPS konumundaki gökyüzü: GPS çubuğunda canlı; arşivde yeni raporlar için raporun yeri ve anında). Yeni raporlar UTC anını (`t`) tutar, bu GPX'te de kullanılır. Bağlantıdaki konum yaklaşık 1 km'ye yuvarlanır.

### 14 Ekim 2026 — sürüm 1.1.0
- Yeni: GPS izi, GPX 1.1 dışa aktarma, `.fff.json` paketi (dışa aktarma/içe aktarma), raporda QR kodu (konum veya metin), arşiv yazdırma, "Şeffaflık" penceresi (fff-kit: core, label, bundle, qr). IndexedDB veritabanı sürüm 3'e geçer (yeni `tracks` deposu). Yeni testler: `tests/fff-r8.test.mjs`. CSP: betik karması yeniden hesaplandı.

### 12 Ekim 2026 — sürüm 1.0.4
- 1.0.4 — 2026-10-12: sürüm ve son güncelleme tarihi uygulamada gösteriliyor

### 11 Ekim 2026 (üçüncü geçiş) — sürüm 1.0.3
- CSV dışa aktarma: `baterie_pct` sütunu 0–1 kesrini yazıyordu (%100 için 1); artık yüzdeyi yazıyor (100).
- Etkinleştirme ekranı, kamera kullanılamadığında (file://, masaüstü) artık uygulamayı engellemiyor: "CONTINUĂ FĂRĂ CAMERĂ" düğmesi. CSP: karma yeniden hesaplandı.

### 11 Ekim 2026 (ikinci geçiş) — sürüm 1.0.2
- Arşiv: arama, tam JSON ve CSV dışa aktarma (hücreler formül olarak yorumlanmaya karşı korunur), alan doğrulamalı JSON içe aktarma, doğru yarım kürelerle koordinatlar (N/S, E/W (Rumencede V); önceden negatif değerler için bile sabit bir "°N/°E") ve bir "harita" bağlantısı, rehberlik içeren boş arşiv iletisi, emoji düğmelerinde `aria-label`, odak ve Esc içeren iletişim kutusu, `status` bölgesi olarak toast. CSP: karma yeniden hesaplandı. Ekran görüntüsü güncellendi.

### 11 Ekim 2026
- Sürüm 1.0.1 (başlıkta, başlangıç ekranında ve kod yorumunda).
- Erişilebilirlik: üst bilgi (`<h1>` içeren `<header>`), `<main>` ve destek parçacığı bir landmark olarak; axe-core 1280 ve 360 px'te 0 ihlal bildiriyor.
- Buy Me a Coffee hapı artık düğme çubuğunu (AUDIO, TORȚĂ, NFC, ARHIVĂ) örtmüyor: sağda, vizörün ortasında duruyor ve dar ekranda kapalı başlıyor.
- "ACTIVARE COMPLETĂ" düğmesi etkinleştirmeden sonra "⏳..." üzerinde kalıyordu: artık "✓ ACTIV" gösteriyor.
- Güvenlik: 15 satır içi `onclick` işleyicisi, devredilmiş bir işleyiciyle değiştirildi; CSP, betik için SHA-256 karması kullanıyor, `script-src` içinde `'unsafe-inline'` yok.

## Lisans

MIT — LICENSE dosyasına bakın

## Denetim

2026-10-10: kodun `fetch`/XHR/WebSocket veya harici kaynak içermediği doğrulandı (simüle edilmiş izinlerle ağ isteği yok). Arayüzdeki ve veritabanındaki (`ASFAN_FO`) uygulama adı "ASFAN" içerir; değiştirilmedi. Engellenen yakınlaştırma (viewport), kontrast ve odaklanabilir gizli bir öğe düzeltildi.

## Yazar

Alexio — Alexandru-Ionuț Chiuță. İletişim: alexio@trom.tf

## İngilizce özet

Field Observer, tek dosyalı, Rumence arayüzlü bir mobil saha aracıdır: canlı GPS, pusula, hareket, ortam ışığı, ses seviyesi, QR/barkod algılamalı kamera, fener ve NFC; ayrıca not, fotoğraf ve ses içeren kaydedilmiş saha raporları (IndexedDB veritabanı `ASFAN_FO`), JSON dışa aktarma ve paylaşım. Ağ isteği yok (CSP connect-src 'self'). MIT lisansı.

1.1.0'daki yenilikler: GPS izi kaydı (yalnızca ön planda), raporların ve izlerin GPX 1.1 dışa aktarması, `.fff.json` arşiv paketi (dışa aktarma/içe aktarma), rapor başına QR kodu (geo: konumu veya kısa metin), arşivin yazdırma görünümü ve "Şeffaflık" iletişim kutusu. Arayüz yalnızca Rumence kalır. Kit hiçbir ağ isteği eklemez.
