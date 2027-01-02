# Datenvertrag products.json

Stand 04.12.2026, angeglichen nach B2 (Board 7875) und P08, Begleitdateien der Reihenseiten nach E-217, E-238 (R1b, 8163) und E-244 (R8, 8170), Zubehör nach E-286 (H1, 8319). Erzeugt von der Preis-Pipeline, Herkunft und Ausgabe in contracts/PRICING.md. Kanonischer Dateiname im Bucket: products.json, siehe INFRA.md. Beispiel zum Bauen: data/products.sample.json, die Raten darin sind erfunden.

Die Laufzeiten 24, 36 und 48 sowie `rate_from` über 48 Monate gelten ab dem ersten Pipeline-Lauf nach P08, also ab dem Nachtlauf am 25.11.2026. Bis dahin trägt die Datei noch 60 und 72 Monate und `rate_from` über 36 Monate.

## Grundsätze
- Öffentlich sind nur fertige Monatsraten. Keine EK-, VK- oder Faktorwerte, weder in `meta` noch in den Produkten. Die Pipeline prüft das vor jedem Upload. Schlägt die Prüfung fehl, lädt sie nicht hoch, und die letzte gute Version bleibt live. Die Modelldateien `modelle.json` und `modelle-lenovo.json` löscht die Pipeline nie (E-364, MODELLE.md).
- `net` ist der B2B-Standard, `gross` (net mal 1,19, kaufmännisch gerundet) liegt als Komfortfeld dabei.
- Nie raten: Was die Pipeline nicht sicher erkennt, fehlt als Feld. Es wird nicht mit null oder einem Schätzwert gefüllt.
- Defensiv bauen, optionale Felder können fehlen.

## Aufbau
```
{ "meta": { ... }, "products": [ ... ] }
```

## meta
- `source`, neutrale Herkunft, „Preisliste Lieferant“. Der Lieferant wird öffentlich nie genannt (E-092).
- `generated_at`, Bauzeitpunkt mit Zeitzone, ISO 8601.
- `source_date`, optional, Datenstand der Preise als Datum, Europe/Berlin.
- `note`, optional, Hinweis im Klartext, etwa wenn die Preise aus einer älteren Quelle stammen.
- `currency`, `"EUR"`.
- `vat_rate`, `1.19`.
- `contract_types`, genau `{ "leasing": [24, 36, 48] }`.
- `count`, Zahl der Produkte.

## Felder je Produkt

### Pflicht
- `sku`, `msku`, `manufacturer`
- `name` (bereinigt), `title_raw` (Original)
- `rates.leasing[]`, je `{ term, net, gross }`, genau die Laufzeiten 24, 36 und 48
- `rate_from { net, contract, term }`, die Rate über 48 Monate Leasing: `contract` ist `"leasing"`, `term` ist `48`, `net` gleich der 48-Monats-Rate aus `rates.leasing`. Sie ist ausdrücklich nicht die günstigste Rate.

Ausnahme: Ist für ein Produkt keine Rate berechenbar, ist `rates.leasing` leer und `rate_from` null. Der Shop zeigt dann keine Rate.

### Optional
- `category`, einer von `"geraet"`, `"zubehoer"`, `"ersatzteil"`. Fehlt, wenn die Zuordnung unsicher ist.
- `size_inch`, `os`, `is_5g`, `without_charger`, aus dem Rohtitel.
- `listed`, wahr für die Standardausführung: mit Netzteil, bei Laptops mit deutschem Tastaturlayout. Varianten ohne Netzteil oder mit anderem Layout sind kuratierte Dubletten, bleiben in der Datei mit `listed: false` und sind auf Anfrage erhältlich (SICHTBARKEIT.md). Der Shop listet nur `listed: true`. Fehlt das Feld, gilt der Artikel als gelistet. Beim Zubehör heißt `listed: false`: fremde Tastaturbelegung, fremder Netzstecker oder per Entscheidung nicht im Shop. Der Shop zeigt den Artikel nicht, auch nicht als Variante (E-286). Nach E-287 gehören dazu der Surface Business Pen 2 (IVD-00001), der zu keinem Gerät im Katalog passt (Punkt 7), und die Type Cover Pro 8/9 mit CH/Lux- und mit Eng/NL/PL-Belegung (8X8-00148 und 8X8-00147, Punkt 8).
- `availability { status, stock }`, `status` in `in_stock`, `incoming`, `out_of_stock`. `stock` ist optional und öffentlich nur als weiche Stufe anzuzeigen. Ist der Status unbekannt, fehlt das Feld, der Shop zeigt dann „auf Anfrage“.
- `display_name`, gepflegter Anzeigename.
- `specs`, nur bei `category` `"geraet"`. Jeder Schlüssel steht nur mit sicherem Wert da:
  - `model`, Modellschlüssel aus der gepflegten Tabelle, siehe MODELLE.md
  - `platform`, `intel`, `snapdragon` oder `nvidia`
  - `family`, Slug der Gerätefamilie, nicht die Reihe der Reihenseiten (MODELLE.md, Begriffe): `surface-pro`, `surface-laptop`, `surface-laptop-studio`, `surface-laptop-ultra`, `surface-laptop-go`, `surface-go`, `surface-studio`, `surface-hub`, `surface-rtx-spark-dev-box` (E-328)
  - `generation`, Zeichenkette, die Edition, wie Microsoft sie zählt, etwa `"8"` beim Surface Laptop (8. Edition) oder `"2"` beim Surface Pro 12 Zoll (2. Edition)
  - `size_inch`, Zahl
  - `cpu`, voller Name, eindeutig je Wahlmöglichkeit im Modell, etwa `"Intel Core Ultra 7 366H"`, `"Snapdragon X2 Plus (10 Kerne)"`, `"NVIDIA RTX Spark N1X (20 Kerne, 6144 GPU-Kerne)"`
  - `copilot_plus`, wahr, wenn die Ausführung die Copilot+-Regel erfüllt: NPU des Prozessors laut Microsoft-Datenblatt mindestens 40 TOPS, mindestens 16 GB RAM und mindestens 256 GB SSD. Unklar heißt falsch.
  - `ram_gb`, `storage_gb`, ganze Zahlen in GB
  - `color`, Klartext, etwa `"Platin"`, `"Schwarz"` oder `"Nightfall"`
  - `display`, `"lcd"`, `"oled"` oder `"mini-led"`, nur wo das Modell eine Wahl bietet
  - `privacy_screen`, `smartcard`, wahr oder falsch, nur wo das Modell eine Wahl bietet
  - `keyboard_layout`, nur Laptops, etwa `"de"`, `"emea"`, `"ch"`
  - `screen_inch`, nur aus der gepflegten Zuordnung

  Gepflegte Werte je MSKU gehen dem Parser vor. Angereichert wird nur in der Pipeline, nie im Browser.
- `fits`, nur bei `category` `"zubehoer"`: Liste der Geräteschlüssel, zu denen der Artikel passt, etwa `surface-pro-11-13` (E-106). `["*"]` heißt allgemein nutzbar, etwa Mäuse, Docks, Netzteile, Hubs und die Bluetooth-Tastatur (E-286). Regeln und Schlüssel in BAUSTEINE.md.
  - **Rangfolge der Passung (8319, U11b):** Zuerst gilt `passt_zu` des Teils in `data/zubehoer-slugs.json` im Shop-Repo, mit denselben Schlüsseln wie `fits`. `fits` gilt nur, wo `passt_zu` leer ist oder der Artikel nicht in der Datei steht. Beide Listen werden nie vereinigt, sonst hebt ein pauschales `["*"]` die engere Angabe auf.
  - **Teile in der Slug-Datei brauchen kein `fits`,** wenn `passt_zu` gefüllt ist. Ist `passt_zu` leer und nennt auch `fits` nichts, bietet der Shop das Teil nicht an, denn Zubehör gibt es nur an einem Gerät (E-287 Punkt 1). `category` und `listed` gelten weiter.
  - Ein Artikel, der nicht in der Slug-Datei steht und keine Liste `fits` hat, wird nicht angeboten.
- `art`, nur bei `category` `"zubehoer"`: Art des Zubehörs, einer von `pen`, `tastatur`, `dock`, `maus`, `tasche`, `netzteil`, `sonstiges`. Der Shop wählt damit Titel und Nutzensatz aus dem Copy-Baukasten. Fehlt `art`, zeigt der Shop nur `display_name` ohne Nutzensatz.

## Nicht in products.json
- Demo-, OPENBOX- und Vorführgeräte, siehe PRICING.md Abschnitt 7.
- Geprüfte Geräte aus eigenem Bestand, siehe PRICING.md Abschnitt 4.
- Finanzierung und andere Laufzeiten als 24, 36 und 48 Monate.

## Vertragsarten und Laufzeiten
Nur Leasing, 24, 36 und 48 Monate (E-099). Was der Shop wählbar macht und bewirbt, steht in PRICING.md Abschnitt 6.

## Desktop und Artikel außerhalb des Lieferanten-Feeds (E-328, 8443)
- **`listed` beim Desktop** (SPECS.md, Gerätetyp Desktop) heißt: mit Netzteil. Eine Tastaturregel gibt es
  nicht, `keyboard_layout`, `size_inch` und `screen_inch` fehlen.
- **Ein Artikel außerhalb des Lieferanten-Feeds ist zulässig.** Er steht in `products.json` wie jeder andere,
  mit denselben Pflichtfeldern und Regeln. Sein Kennzeichen legt CC-Pricing im privaten Repo fest.
- **Verfügbarkeit:** Ohne `availability.status` zeigt der Shop „auf Anfrage“. Das gilt für diesen Artikel
  ausdrücklich, er trägt keinen `status`. „Im Zulauf“ gibt es erst mit einem erwarteten Datum
  (SICHTBARKEIT.md).
- **Ohne Rate** ist `rates.leasing` leer und `rate_from` null, der Artikel bleibt gelistet (PRICING.md,
  Abschnitt 8).

## zubehoer.json
Eigene Datei im Bucket neben products.json, erzeugt vom Lauf der Preis-Pipeline (E-286, Punkt 2). Sie trägt die technischen Angaben zu den Zubehörseiten (ROUTEN-UND-SEO.md, Abschnitt „Zubehörseiten“). **Keine Raten:** Die stehen nur am Artikel in products.json, verbunden über `msku` (E-099).

```
{ "meta": { "generated_at", "count" },
  "items": [ { "msku", "slug", "name", "art", "fits", "technik", "quellen": [ { "url", "stand" } ] } ] }
```

| Feld | Pflicht | Inhalt | Quelle |
|---|---|---|---|
| `meta.generated_at` | ja | Bauzeitpunkt mit Zeitzone, ISO 8601 | Lauf |
| `meta.count` | ja | Zahl der Einträge in `items` | Lauf |
| `msku` | ja | Artikelnummer wie in products.json | Lauf |
| `slug` | ja | gleich dem Eintrag der MSKU in `data/zubehoer-slugs.json` im Shop-Repo. Diese Datei führt, der Slug wird nie aus dem Feedtitel gebildet | gepflegt |
| `name` | ja | bereinigter Name auf Deutsch, nie `title_raw` | gepflegt |
| `art` | ja | wie `art` in products.json | Lauf |
| `fits` | ja, nie leer | wie `fits` in products.json | Lauf |
| `technik` | ja, darf leer sein (`{}`) | Objekt Merkmal zu Wert. Keine Angabe ohne Quelle, fehlt eine Angabe, fehlt das Merkmal. Eine feste Merkmalliste je `art` ist noch nicht festgelegt | gepflegt, Herstellerseiten auf microsoft.com/de-de |
| `quellen` | ja, leer nur bei leerem `technik` | je Quelle `url`, beginnt mit `https://www.microsoft.com/de-de/`, und `stand` als Datum JJJJ-MM-TT | gepflegt |

- **Aufgenommen** werden nur gepflegte Artikel mit `category` `"zubehoer"`, mit `fits` und ohne `listed: false`.
- **Keine Varianten nach Belegung oder Stecker.** Fremde Ausführungen werden ausgefiltert (E-286, Punkt 3), das im Bericht P18 (8102) vorgeschlagene Feld `varianten` entfällt.
- **Die Datei ist optional.** Solange sie fehlt oder ein Teil in ihr fehlt, bauen die Seiten aus products.json, `data/zubehoer-slugs.json` und `content/de/zubehoer.json`. Eine leere Datei wird nicht veröffentlicht. Liegt ein nicht leeres `technik` vor, ersetzt es das `technik` aus den Texten.

## Begleitdateien
- zubehoer.json           Angaben der Zubehörseiten ohne Raten, siehe Abschnitt „zubehoer.json“
- product-overrides.json  handgepflegt: featured, badge, priority, marketing je MSKU
- images.json             version 2, maßgebliche Bildschicht (models plus map), siehe IMAGES.md
- bausteine.json          Lizenzen, Garantie und Managed Workplace mit Raten, siehe BAUSTEINE.md
- modelle.json            Modelle mit Schlüssel, Titel, Edition, Plattform, Größen, Gruppe und Prozessorangaben, dazu die Reihen der Reihenseiten mit den Gruppen der Modellwahl, siehe MODELLE.md. Nur Surface
- modelle-lenovo.json     wie modelle.json, nur für den Storefront `lenovo`, dazu `zurueckgestellt` und `leitreihen`, siehe MODELLE.md, Abschnitt „Lenovo“ (E-363)
- specs.json              Datenblatt und Funktionen je Modellschlüssel, siehe SPECS.md. Für Lenovo dazu das Feld `datenblatt_pdf`, siehe Abschnitt „Lenovo“
- media/reihen/{reihe}/medien.json  Medien der Reihenseite mit Feld `box` je Medium und dem Medium der Lizenzkarte, siehe IMAGES.md, Nachtrag Reihenseiten
- media/geraete/kacheln.json        Bilder der Kacheln der Geräteübersicht, siehe IMAGES.md, Nachtrag Reihenseiten, Punkt 7

Die Texte der Reihenseite (`content/de/reihen/{reihe}.json`, MODELLE.md) und der Kacheln (`content/de/devices.json`, MODELLE.md, Kacheln) liegen im Shop, nicht im Bucket. Keine dieser Dateien trägt eine Rate, die ab-Rate der Reihe kommt aus products.json (E-099). Ebenso liegen die Zubehörtexte (`content/de/zubehoer.json`) und die Slugs (`data/zubehoer-slugs.json`) im Shop.

## Lenovo (E-307, E-099, L03, 8409)
Stand 19.12.2026 (`wwan_typ`, `copilot_pc`). Gilt für Artikel des Herstellers Lenovo in `products.json` und für `modelle-lenovo.json`, die der
Storefront `lenovo` zeigt (STOREFRONTS.md). Alles oben gilt weiter, auch die Grundsätze: nur fertige
Monatsraten, keine EK-, VK- oder Faktorwerte, nie raten. Keine Bestands- oder Artikelzahlen im Hub (E-092).

**Raten nur aus `products.json` (E-099).** Jede Rate und jedes ab-Rate, auch auf Kacheln und Reihenseiten,
kommt aus `rates` und `rate_from` des Artikels. `modelle.json` und die Texte tragen keine Rate.

**Felder je Lenovo-Artikel in `products.json`.**
- `manufacturer` ist `"Lenovo"`. Der Hersteller-Filter des Storefronts schneidet den herstellerneutralen
  Katalog damit zu (STOREFRONTS.md Abschnitt 4).
- `msku` und `sku` gelten wie oben. Die **MTM**, zehn Zeichen, ist die Ausführung (MODELLE.md, Abschnitt
  „Lenovo“) und gleicht `hs_sku` in HubSpot.
- `specs.model` ist der Modellschlüssel `{modellreihe}-{generation}-{plattform}`, etwa `thinkpad-t14-7-amd`.
- `specs.platform` kennt zusätzlich `amd`. `snapdragon` gilt wie bei Surface auch für Lenovo, etwa
  `thinkpad-t14s-7-snapdragon`. Intel, AMD und Snapdragon sind immer getrennte Modelle.
- `specs.generation` ist die Generation als Zeichenkette.
- `specs.gpu`: optional, die Grafik der Ausführung, voller Name, nur mit sicherem Wert. Gilt vor allem für
  Workstations. Die Grafik ist ein Merkmal der Ausführung, kein Plattformwert (MODELLE.md).
- `specs.wwan_typ`: optional, der Mobilfunk der Ausführung, genau `"4G"`, `"5G"` oder `"nachrüstbar 4G"`.
  Quelle ist PSREF je MTM. Nur Storefront `lenovo`. `"nachrüstbar 4G"` heißt: vorbereitet, aber ohne
  eingebautes Modem. Fehlt ein sicherer Wert, fehlt das Feld.
- `is_5g` folgt bei Lenovo aus `specs.wwan_typ`, nicht aus dem Rohtitel: wahr genau bei `"5G"`. Es steht wie
  oben am Artikel, nicht in `specs`. Ohne `wwan_typ` fehlt es.
- `specs.copilot_pc`: wahr oder falsch, ob die Ausführung laut PSREF ein Copilot+ PC ist. Nur Storefront
  `lenovo`, dort die Quelle für das Kennzeichen „Copilot+ PC“ (E-355) anstelle von `copilot_plus`. Fehlt das
  Feld, gibt es kein Kennzeichen.
- Die übrigen Felder von `specs` (`cpu`, `ram_gb`, `storage_gb`, `color`, `size_inch` und so weiter) gelten
  wie oben, jeder Schlüssel nur mit sicherem Wert. Die Werte kommen aus der Spezifikationsdatenbank des
  Herstellers je MTM (SPECS.md, Abschnitt „Lenovo“), nicht aus dem Feedtitel.
- Weitere Lenovo-Felder legen die Nachbarn fest: L04 (8401), L05 (8410), L06 (8411).

**Felder in `modelle-lenovo.json` (E-363).** Die Modelle des Storefronts `lenovo` stehen in `items` der eigenen
Datei `modelle-lenovo.json`, nicht in `modelle.json`, mit dem Schlüssel nach MODELLE.md, Abschnitt „Lenovo“, und
den Feldern `generation`, `platform`, `vorgaenger` und `reihenfolge` wie bei Surface. Die Reihen für die
Startseite und die Reihenseiten stehen im Block `reihen`, dazu kommen `zurueckgestellt` und `leitreihen`. Der
Storefront ergibt sich aus der Datei, kein Feld am Eintrag. `reihenfolge` zählt von 1 bis 10, ohne den Versatz
ab 1000.

**Eigenes Tor für Lenovo (E-363).** Die Pipeline prüft die Lenovo-Daten für sich. Fällt die Prüfung durch, wird
nur `modelle-lenovo.json` nicht geschrieben. `modelle.json`, `products.json` und der Lauf für Surface laufen
weiter, ein Fehler in den Lenovo-Daten sperrt den Upload für surface.love nie.

**Datenblatt-PDF je Modell (E-323).** Das PSREF-Datenblatt eines Modells ist die einzige Datei des
Herstellers, die im Hub liegen darf (Ausnahme von E-092, Regeln in SPECS.md, Abschnitt „Lenovo“).
- **Feld:** `datenblatt_pdf` je Modellschlüssel in `specs.json`, Zeichenkette, nur der Dateiname. Das Feld
  trägt keinen Pfad, keine Adresse und keine Quellangabe. Fehlt es, gibt es keinen Download.
- **Dateiname:** `{modellschluessel}-datenblatt.pdf`, Modellschlüssel nach MODELLE.md, Abschnitt „Lenovo“.
- **Ablageort:** im Hub unter `datenblaetter/lenovo/`, eine Datei je Modell. Pro Modell genau ein
  Datenblatt, bei mehreren Ausführungen das des Modells, nicht je MTM.
- **Nicht im Hub** liegen weiterhin Logos, Wortmarken, Siegel, Herstellerfotos und andere Motive.
- Die Dateien legt CC-Bilder oder CC-Hub nach der Lieferung ab, nicht in dem PR, der diesen Vertrag ändert.

**Zählung vor dem Storefront-Filter.** Das Feld `imKatalog` zählt **vor** dem Storefront-Filter. Welche
Folgen das für Kacheln und Zahlen der Reihen hat, regelt L05 (8410). Bis dahin zeigt kein Auftritt eine
Zahl, die er nicht aus den für seinen Storefront sichtbaren Artikeln gebildet hat (E-306: Modellzahl aus
den Daten, nie geschätzt).

## Abgelöst am 04.12.2026 (E-287, H1f)
Bisher galt beim Feld `fits` (H1c): „Teile in der Slug-Datei werden immer angeboten, auch ohne `fits`. Ist `passt_zu` leer und nennt auch `fits` nichts, gibt es das Teil nur ohne Gerät.“ Zubehör ohne Gerät gibt es seit E-287 Punkt 1 nicht.

## Abgelöst am 04.12.2026 (8319, H1c)
Bisher galt beim Feld `fits` (E-106, H1): „Fehlt die Liste, bietet der Shop den Artikel nicht an.“ Für Artikel, die nicht in `data/zubehoer-slugs.json` stehen, gilt das weiter. Für Teile in der Datei gilt die Rangfolge beim Feld `fits`.
