# Bildspezifikation (images.json v2)

Maßgebliche Spezifikation für alle Produktbilder des Shops. Ersetzt das frühere Modell mit starrer
MSKU-Benennung.

## Idee in einem Satz
Nicht jede Produktvariante bekommt eigene Fotos. Es gibt ein Fotoset je Bildmodell, und jede MSKU wird
über eine Zuordnung auf ihr Bildmodell verwiesen.

## Warum
Der Distributor liefert viele Varianten je Gerät (CPU, RAM, Speicher, OS, Konnektivität), die sich
optisch nicht unterscheiden. Ein Bildmodell steht für eine einzigartige Kombination aus Familie,
Generation, Bildschirmgröße und Farbe. So genügen rund 25 Fotosets für den ganzen Katalog.

## Rollen
- Der Bild-Chat besitzt und pflegt images.json und erzeugt die Bilddateien.
- Die Preis-Pipeline liefert nur stabile MSKUs in products.json, keine Bildlogik.
- Der Shop-Resolver liest beide Dateien und verbindet sie über die MSKU.

## Schema von data/images.json
```
{
  "version": 2,
  "models": {
    "<slug>": {
      "family": "<familySlug>",      // z. B. surface-laptop, surface-pro, zubehoer
      "main":  "<datei>.webp",        // Hauptbild
      "thumb": "<datei>_thumb.webp",  // Vorschaubild
      "gallery": ["<datei>_open.webp", "..."]  // weitere Ansichten, kann leer sein
    }
  },
  "map": {
    "<MSKU>": "<slug>"                 // jede Varianten-MSKU zeigt auf ein Bildmodell
  }
}
```

## Dateinamen und Format
- Dateien sind je Bildmodell benannt (slug), nicht nach MSKU. Galeriebilder tragen sprechende Suffixe,
  zum Beispiel _open, _closed, _back, _left, _right, _top, _angle, _ports, _pen, _detail. Keine reinen
  Nummern.
- Nur Kleinbuchstaben, Ziffern und Bindestriche im slug, keine Leerzeichen, Umlaute oder Sonderzeichen.
  Groß- und Kleinschreibung der Dateinamen bleibt unverändert, die Auslieferung ist case-sensitiv.
- WebP, Qualität etwa 80. Kein PNG für Produktbilder, JPEG nur als Notfall.
- Hauptbild: quadratische Leinwand bis 1200 x 1200, Gerät proportional einpassen, nicht beschneiden,
  gleichmäßiger Rand. Vorschaubild bis 400 x 400, gleiches Motiv und Framing.
- Hintergrund transparent oder reines Weiß, Farbraum sRGB, Metadaten entfernen. Alle Geräte gleich groß
  im Bild, gleicher relativer Rand, gleiche Ausrichtung.
- Richtgröße Hauptbild unter etwa 200 KB, Vorschau unter etwa 40 KB.

## Aufnahmelisten je Familie
- Clamshell-Laptops: hero (Hauptbild), open, closed, back, left, right, top, optional detail.
- Tablets: hero mit Cover, tablet-only, back, angle, ports, optional pen.
- Zubehör: hero, optional eine zweite Ansicht.

## Fallback-Bilder
- Je Gerätefamilie ein Ersatzbild _fallback-{familySlug}.webp, zum Beispiel _fallback-surface-laptop.webp,
  _fallback-surface-pro.webp, _fallback-zubehoer.webp.
- Ein generisches _fallback.webp als letzte Stufe.

## Resolver im Shop
1. MSKU im map nachschlagen, ergibt den slug.
2. Fehlt die MSKU im map, den Schlüssel aus den Merkmalen des Artikels bilden (F-49, 24.11.2026):
   `specs.family`, `specs.generation`, `specs.size_inch` und `specs.color` aus products.json, in dieser
   Reihenfolge, als Slug wie oben, Größe mit Bindestrich statt Komma (13,8 wird 13-8). Gesucht wird
   absteigend: alle vier Teile, dann mit Farbe „platin“ (Erbregel 2), dann ohne Farbe, dann Reihe und
   Generation, dann Reihe allein. Der erste Treffer im models-Block gilt.
3. Modell im models-Block holen, Hauptbild und Vorschau anzeigen, die Galerie zeigt alle Ansichten
   des Modells.
4. Gibt es keinen Treffer, Fallback über die Familie (_fallback-{familySlug}.webp), sonst _fallback.webp.
Dateinamen kommen immer aus images.json, nie starr aus der MSKU konstruiert. Derselbe Schlüssel löst
auch das Datenblatt in specs.json auf (F-46).

## Ablage und Aufruf
- Alle Dateien nach gs://slshopv2-media/images/. Hochgeladen wird nach Fassung 3, Punkt 6 und 7.
- Öffentliche URL je Datei: https://storage.googleapis.com/slshopv2-media/images/{Dateiname}.

## Bildmodell-Matrix, entschieden 25.08.2026

Vier Festlegungen, sie beantworten die offenen Fragen weiter unten und sind
normativ.

1. **Surface Pro 12 Zoll und 13 Zoll sind getrennte Bildmodelle.** Die
   Bildschirmgröße ist Teil des Schlüssels, ein gemeinsames Fotoset gibt es
   nicht.
2. **Eine Farbe ohne beschaffbares Herstellerfoto erbt das Bildmodell von
   Platinum derselben Reihe und Größe** und wird als `foto_fehlt` geführt. Die
   Erbregel wird erst angewandt, wenn feststeht, dass zu einer Farbe kein Foto
   zu bekommen ist. Platinum wird deshalb zuerst fotografiert.
3. **5G ist ein Attribut, kein eigenes Bildmodell.** Ein 5G-Gerät erbt das
   Bildmodell von Generation und Größe.
4. **Slim-Pen-Bundles bekommen nur mit echtem Hersteller-Bundle-Foto ein
   eigenes Modell.** Sonst erben sie das Bildmodell der Tastatur.

Der Schlüssel eines Bildmodells lautet `familie-generation-groesse-farbe`,
Zubehör bekommt je Produkt ein eigenes Modell. Was sich aus dem Titel nicht
sicher bestimmen lässt, bleibt leer und wird als unsicher ausgewiesen, es wird
nicht geraten. Die abgeleitete Matrix und die Beschaffungsliste liegen im
privaten Repo `sl-bilder` unter `data/matrix.json` und
`docs/bildbedarf-2026-08-25.md`.

**Surface RTX Spark Dev Box (E-328).** Das Bildmodell heißt
`surface-rtx-spark-dev-box-1`, `family` ist `surface-rtx-spark-dev-box`. Die
Größe entfällt, weil das Gerät kein Display hat. Eine Farbe steht nur dahinter,
wenn `specs.color` sie trägt. Die Ansichten folgen dem Vokabular der Ableitung
v2 in der Reihenfolge für „alle übrigen“ (Nachtrag Ansichtsreihenfolge).

## Ableitung v2, entschieden 26.08.2026

Ergebnis des Abgleichs der Bildspezifikation v5 gegen diesen Kontrakt und die
Pipeline, Vorlage `berichte/bilder-v5-abgleich.md`. Diese fünf Punkte gehen den
älteren Abschnitten **Schema**, **Dateinamen und Format** und **Aufnahmelisten**
vor, wo sie ihnen widersprechen. Alles dort, was hier nicht angefasst wird,
gilt unverändert weiter.

1. **Ausgabemodell.** Je Bildmodell und Ansicht ein Breitenset 160, 400, 800 und
   1200 als WebP. 1600 und 2400 nur für die Leitansicht. Rückwärtskompatibel:
   `{key}.webp` bleibt Alias der 1200er Hauptansicht, `{key}_thumb.webp` Alias
   der 400er. Der bestehende Resolver läuft dadurch unverändert weiter, `main`
   und `thumb` im Schema behalten ihre Bedeutung. AVIF darf zusätzlich entstehen,
   wenn die Kodier-Umgebung es trägt, es blockiert WebP nie: fällt AVIF aus,
   wird trotzdem ausgeliefert.
2. **Hintergrund.** Transparent ist verbindlich, Kontaktschatten liegt im
   Alphakanal. Voraussetzung sind freigestellte Quellen, geprüft wird das am
   Beweismodell, bevor die Strecke breit läuft. Eine Quelle, die sich nicht
   freistellen lässt, bekommt ausnahmsweise Weiß und wird in der Matrix
   vermerkt, damit die Ausnahme sichtbar bleibt und nicht zur Regel wird.
3. **Benennung.** Matrix-Schlüssel plus Ansichtsvokabular aus v5, einfacher
   Bindestrich, Breite vor der Endung:
   `{key}-{ansicht}-{breite}.webp`. Ansichten sind `front-open`,
   `three-quarter`, `side-closed`, `detail`, `back`. Beispiel:
   `surface-laptop-8-13-8-platin-front-open-1200.webp`. Keine doppelten
   Bindestriche, keine Breite im Schlüsselteil. Die Aufzählung nennt nur das
   Vokabular. In welcher Reihenfolge der Shop die Ansichten zeigt und welche
   davon Leitansicht ist, steht im Nachtrag Ansichtsreihenfolge (03.12.2026).
4. **Manifest.** Es gibt genau **eine** `images.json` in Version 2, und sie trägt
   beide Ebenen. `map` bleibt unangetastet, jede MSKU zeigt auf ein Bildmodell,
   das ist die Brücke von der Preis-Seite zum Bild. `models` wird um die je
   Modell verfügbaren Ansichten und Breiten erweitert, damit der Konfigurator
   seine Slots füllen kann. Ein separates v5-Manifest wird nicht geführt, es
   verlöre die MSKU-Brücke.
5. **Farben.** Der Konfigurator zeigt nur Farben, die Feed und Matrix kennen,
   derzeit platin und schwarz. Consumer-Farben ohne B2B-Artikel werden nicht
   vorgehalten, weder als Auswahl noch als Bildmodell.

## Fassung 3, entschieden 24.11.2026 (E-168 bis E-171)

Gilt vor allen älteren Abschnitten, wo sie widersprechen. Was hier nicht
angefasst wird, gilt weiter.

### 1. Schlüssel
Der Schlüssel eines Bildmodells bleibt `familie-generation-groesse-farbe`.
`generation` ist die Edition, wie Microsoft sie zählt, genau wie in
`specs.generation` (MODELLE.md). Beispiel: Surface Pro 12 Zoll, 2. Edition,
Platin heißt `surface-pro-2-12-platin`. Die Brücke von der MSKU zum Bildmodell
bleibt `map`, sie hängt nicht am Schlüsselschema.

### 2. Drei Bildarten
| Bildart | Katalog | Inhalt |
|---|---|---|
| Produktfoto | `images.json` v2 | freigestelltes Gerät oder Zubehör, transparent, quadratische Leinwand, Ansichten nach Ableitung v2 |
| Lifestyle | `medien.json` je Modell | Gerät im Einsatz, mit Menschen oder Umgebung, für die Kapitel der Modellseite |
| Film | `medien.json` je Modell, Datei je Reihe | kurzer Produktfilm, einmal je Reihe |

Ein Lifestyle-Motiv steht nie als Produktfoto in `images.json`. Karten,
Konfigurator, Anfrage und Fotokatalog zeigen nur Produktfotos.

### 3. medien.json
Eine Datei je Modell unter `media/modelle/{modellschluessel}/medien.json` im
Bucket slshopv2-media, Modellschlüssel nach MODELLE.md. Pfade gelten ab der
Bucket-Wurzel.
```
{ "version": 1,
  "modell": "surface-laptop-8-intel",
  "stand": "2026-11-24",
  "kapitel": [
    { "thema": "alltag",            // tastatur | anschluesse | display | kamera | alltag
      "alt": "Kurzer deutscher Alt-Text",
      "quer": { "verhaeltnis": "3:2", "breiten": [800, 1200, 1600],
                "dateien": { "800": "media/modelle/<modell>/alltag-1-quer-800.webp" } },
      "hoch": { "verhaeltnis": "4:5", "breiten": [800, 1200],
                "dateien": { "800": "media/modelle/<modell>/alltag-1-hoch-800.webp" } } } ],
  "film": { "alt": "...",
            "quer": { "datei": "media/reihen/<reihe>/film-quer.mp4", "breite": 1920, "hoehe": 1080,
                      "dauer_s": 28, "poster": "media/reihen/<reihe>/film-quer-poster.webp" },
            "hoch": { "datei": "media/reihen/<reihe>/film-hoch.mp4", "breite": 1080, "hoehe": 1350,
                      "dauer_s": 28, "poster": "media/reihen/<reihe>/film-hoch-poster.webp" } } }
```
- `kapitel`: 0 bis 6 Einträge, mehrere je Thema erlaubt. Fehlt ein Thema, gibt es
  kein Ersatzbild.
- `breiten` nennt nur, was wirklich erzeugt wurde. Es wird nie hochskaliert.
- `film`: liegt einmal je Reihe unter `media/reihen/{reihe}/`, Reihen nach
  MODELLE.md. Ohne Film steht dort `null`.
- Keine Herkunftsangaben, keine Paketnamen, keine Lieferantennamen.
- Welches Kapitel welches Motiv zeigt, legt der Modelltext im Shop fest
  (`content/de/modelle/{modell}.json`, Feld `medium` mit dem Thema). Fehlt
  `medium`, gilt das Feld `bild` mit einer Ansicht aus `images.json`.

### 4. Plätze im Shop und Breiten
Der Shop baut `srcset` aus den Breiten, die im Katalog stehen, und gibt je Platz
`sizes` an. Der Server kodiert die Bilder nicht neu, sie sind schon fertig
kodiert.

| Platz | Quelle | Breiten im srcset | Handy |
|---|---|---|---|
| Modellkarte, Übersicht und Vergleich | Produktfoto, Leitansicht | 400, 800, 1200 | dasselbe Motiv |
| Ausführungsliste, Anfrage, Korb, Zubehörkarte | Produktfoto | 160, 400, 800 | dasselbe Motiv |
| Fotokatalog der Modellseite | Produktfoto, alle Ansichten | 800, 1200, 1600, 2400 | dasselbe Motiv |
| Daumen im Fotokatalog | Produktfoto | 160 | dasselbe Motiv |
| Kapitel der Modellseite | Lifestyle | quer 800, 1200, 1600 | hoch 4:5, 800, 1200 |
| Film der Modellseite | Film | quer 1920×1080 | hoch 1080×1350 |

Die Grenze zwischen Handy und Desktop liegt für Lifestyle und Film bei 800 px
Breite. Filme laufen stumm, starten erst im Sichtbereich, zeigen vorher das
Poster und respektieren `prefers-reduced-motion`.

### 5. Qualität und Richtwerte
- Bilder als WebP, Qualität etwa 80, sRGB, ohne Metadaten, nie hochskaliert.
- Produktfoto: 1200 unter etwa 200 KB, 400 unter etwa 40 KB.
- Lifestyle: 1600 unter etwa 350 KB.
- Film: H.264, CRF 28, höchstens 30 Sekunden, ohne Tonspur, `faststart`,
  unter etwa 8 MB je Datei. Poster als WebP.
- Originale aus dem Partnerportal sind Druckdaten und gehen nie in den
  öffentlichen Bucket.

### 6. Ablage
**Öffentlich, slshopv2-media** (der Shop liest nur hier):
- `images.json` im Root, Produktfotos unter `images/`.
- Lifestyle und `medien.json` unter `media/modelle/{modell}/`.
- Filme und Poster unter `media/reihen/{reihe}/`.

**Privat, slshopv2-assets** (nie öffentlich):
- `zip/{datum}/` die Pakete aus dem Partnerportal, so wie geladen.
- `archiv/{datum}/{paket}/` die entpackten Originale in voller Auflösung.
- `build/{datum}/` der vollständige Bau eines Laufs, für Neuaufbau und Rückweg.
- `backup/{datum}/` die Kataloge vor jedem Upload.
- `_katalog.json` als Inhaltsverzeichnis für alle vier Bereiche: Datum, Paket,
  Bildmodell oder Modell, Größe, Prüfsumme.

Cache-Control (B-CACHE, E-282, Stand 03.12.2026):
- Bilder und Filme (webp, mp4, svg, png unter `images/` und `media/`):
  `public, max-age=86400, stale-while-revalidate=604800`. Einen Tag frisch im
  Browser, danach bis zu sieben Tage nutzbar, während im Hintergrund neu geladen
  wird. Gesetzt beim Upload und für den Bestand nachgezogen (8300).
- Kataloge (`images.json`, `medien.json`): bleiben kurz, `public, max-age=300`.
  Die übrigen `.json` im Bucket bleiben ebenso kurz gültig und bekommen nie den
  Wert für Medien.
- Ein geändertes Motiv braucht einen neuen Dateinamen. Wird dieselbe Datei
  überschrieben, sehen Wiederkehrer bis zu einem Tag lang das alte Motiv.

Hochgeladen wird in dieser Folge: Dateien, dann `medien.json`, zuletzt
`images.json`.

### 7. Lokal und Git
- Das Repo der Bild-Strecke enthält Skripte, Tests, Dokumente und die
  Datendateien (Zuordnung, Bedarf, Matrix, Abdeckung, dazu eine Kopie von
  `images.json` und den `medien.json` für die Historie). Keine ZIPs, keine
  Originale, keine erzeugten WebP- oder MP4-Dateien. Ausnahme bleibt das kleine
  Fallback-Set.
- Lokal liegt nur der Stapel, der gerade bearbeitet wird. Jede Datei geht zuerst
  in den privaten Bucket, die Prüfsumme wird verglichen, erst dann wird die
  lokale Kopie gelöscht. Wer eine Datei wieder braucht, holt sie aus dem Bucket.
- Hochgeladen wird mit dem Upload-Dienstkonto der Bild-Strecke (INFRA.md,
  Abschnitt 3).

### 8. Abdeckungsbericht
Nach jedem Upload ein Bericht am Board, Story der Bilder, Tabelle je Modell:
gelistete Ausführungen, Bildmodelle, Farben, Ansichten, Lifestyle-Motive, Film,
Lücken mit Grund. Dieselben Zahlen stehen maschinenlesbar in der
Abdeckungsdatei im Repo der Bild-Strecke. Für alle anderen Chats ist die Wahrheit
`images.json` und `medien.json` im öffentlichen Bucket.

### 9. Sichtbar im Shop
- `images.json` kommt über den Katalog-Sync ins Leseabbild des Shops. Der Sync
  läuft nach jedem erfolgreichen Lauf der Preis-Pipeline, alle 20 Minuten (E-279).
  Ein Upload ist nach dem nächsten Lauf sichtbar, also spätestens nach etwa
  20 Minuten.
- `medien.json` liest der Shop zur Laufzeit, mit Neuvalidierung nach höchstens
  einer Stunde.

## Nachtrag Bausteine und Dienste, entschieden 25.11.2026 (E-185, W6)

### 1. Herkunft und Recht
Surface.Love ist Microsoft-CSP-Partner und Surface Authorized Reseller. Auf
dieser Grundlage zeigt der Shop Microsofts App-Logos und Bilder zu den Produkten,
die er anbietet (Entscheidung Sascha, 25.11.2026). Microsoft-Medien liegen nur im
privaten Repo der Bild-Strecke und im Bucket slshopv2-media, nie in diesem Hub.
Das Hub nennt nur Schlüssel, Pfade und Regeln.

### 2. Darstellung der Logos
- Unverändert: nicht verzerren, nicht beschneiden, nicht umfärben.
- Größe im Shop 32 px, nie unter 16 px. Alle Logos einer Reihe gleich breit und
  senkrecht mittig. Liegt ein Rasterbild kleiner als 32 px vor, steht es in seiner
  Originalgröße mittig im 32er Feld und wird nie hochskaliert. SVG wird auf 32 px
  gezeigt.
- Der Name neben dem Logo lautet so, wie Microsoft ihn auf seiner Planseite neben
  dem Logo führt, zum Beispiel „Word“, „Microsoft Teams“, „Microsoft Entra ID“,
  „Windows 11“. Der Shop liest ihn aus `content/de/bausteine/dienste.json`, Feld
  `name`. Für `copilot` lautet er „Microsoft 365 Copilot“.
- Der Name steht immer als Text daneben, das Logo trägt ein leeres `alt`. Der
  Abstand zum Namen ist mindestens ein Viertel der Logobreite, bevorzugt die
  Hälfte. Der Name steht in `ink` oder `ink-muted`, nie in der Farbe des Produkts.
- Logos stehen nur im Raster „Enthalten“ der Produktseiten und in der
  Schnellansicht, nicht als Schmuck und nie größer als unsere eigene Marke.
- Im Text steht bei der ersten Nennung „Microsoft“ vor dem App-Namen. Nie „M365“.
  Kein Satz deutet eine Empfehlung durch Microsoft an.

### 3. Ablage im Bucket slshopv2-media
- Logos unter `media/dienste/dienst-{schluessel}.svg`, nur wo Microsoft kein SVG
  anbietet als `.png` mit der größten verfügbaren Kantenlänge. Schlüssel wie in
  BAUSTEINE.md, Abschnitt Produktseiten.
- Katalog `media/dienste/dienste.json`:
  `{ "version": 1, "stand": "JJJJ-MM-TT", "dienste": { "word": { "datei": "media/dienste/dienst-word.svg", "breite": 48, "hoehe": 48 } } }`.
  Fehlt ein Schlüssel, zeigt der Shop nur den Namen, mit gleich breitem leerem Platz.
- Aufmacher der Produktseiten sind Lifestyle (Fassung 3, Punkt 2) und liegen unter
  `media/bausteine/{seite}/` mit einer `medien.json` nach Fassung 3, Punkt 3.
  `modell` ist der Seitenschlüssel, das einzige Kapitel hat `thema: "aufmacher"`,
  quer 3:2 in 800, 1200, 1600, hoch 4:5 in 800, 1200. Reicht die Quelle für hoch
  nicht, steht dort `null`, und das Handy zeigt die Fassung quer.
- Kleine Bilder der Bausteine für Ausstattung, Schnellansicht und Warenkorb kommen
  in `images.json` v2: Modelle mit `family: "baustein"`, nur die Ansicht
  `front-open`, Breiten 160, 400, 800, 1200. Dazu der optionale Block
  `bausteine`, er bildet den Baustein-Schlüssel auf den Slug im Block `models` ab.
  `map` bleibt MSKU zu Slug. Fehlt ein Eintrag, zeigt der Shop das bisherige Symbol.
- Cache-Control und Upload-Folge wie Fassung 3, Punkt 6: Dateien, dann
  `dienste.json` und `medien.json`, zuletzt `images.json`.

### 4. Bilder im Warenkorb
Der Warenkorb speichert keine Bildadressen. Er löst das Bild beim Anzeigen auf,
für Geräte über `map` und die MSKU, für Bausteine über `bausteine`. So bekommen
auch Positionen aus einem geteilten Link (`?pos=`) ihr Bild.

## Nachtrag Startseite, entschieden 26.11.2026 (E-194), Stand 27.11.2026 mit E-202, E-225 und E-229

Gilt für die Medien der Startseite nach der Bauspezifikation Startseite
(E-194). Was hier nicht steht, gilt aus Fassung 3. Microsoft-Medien sind nach
E-185 erlaubt, liegen aber nur im Repo der Bild-Strecke und im Bucket, nie in
diesem Hub (Nachtrag Bausteine, Punkt 1). Es zeigt nur Geräte in Platin oder
Schwarz (SICHTBARKEIT.md, Farbregel E-195).

### 1. Datei und Pfade
- Katalog: `media/startseite/medien.json` im Bucket slshopv2-media.
- Jede Datei, auf die der Katalog zeigt, liegt unter `media/startseite/`.
  Pfade gelten ab der Bucket-Wurzel, wie in Fassung 3.
- Bilder als WebP nach Fassung 3, Punkt 5, Freisteller mit Alphakanal.
- Filme als MP4 ohne Tonspur, sonst wie Fassung 3, Punkt 5. Poster als WebP.
- `breiten` nennt nur, was wirklich erzeugt wurde. Es wird nie hochskaliert,
  auch nicht, wenn eine Richtbreite unten größer ist als die Quelle.
- Cache-Control und Upload-Folge wie Fassung 3, Punkt 6: erst die Dateien,
  zuletzt `medien.json`. Der Shop liest die Datei zur Laufzeit wie Fassung 3,
  Punkt 9.

### 2. Zwei Formen, dieselben wie Fassung 3, Punkt 3
**Fassung**, ein Bild in mehreren Breiten:
```
{ "verhaeltnis": "3:2", "breiten": [800, 1600],
  "dateien": { "800": "media/startseite/<datei>-800.webp",
               "1600": "media/startseite/<datei>-1600.webp" } }
```
`verhaeltnis` ist das echte Seitenverhältnis der Dateien, gekürzt, als
`"Breite:Höhe"`. Zu jeder Breite in `breiten` gibt es genau einen Eintrag in
`dateien`.

**Film**, eine Datei:
```
{ "datei": "media/startseite/<film>.mp4", "breite": 1920, "hoehe": 1080,
  "dauer_s": 12, "poster": "media/startseite/<film>-poster.webp" }
```
Die Felder heißen wie im Film von Fassung 3 (`datei`, nicht `src`), damit der
Shop für beide Kataloge denselben Leser nutzt.

### 3. Schema
```
{ "version": 1,
  "stand": "2026-11-26",
  "einstieg": {
    "surface-pro":          <Fassung>,
    "surface-laptop":       <Fassung>,
    "surface-laptop-ultra": <Fassung>,
    "surface-rtx-spark-dev-box": <Fassung> },
  "buehne": [
    { "id": "prozessor",  "alt": "...", "fokus": [66, 50], "quer": <Fassung>, "hoch": <Fassung> | null, "film": <Film> | null,
      "hochkant": <Fassung> | null, "fokus_hochkant": [50, 40], "film_hochkant": <Film> | null },
    { "id": "sicherheit", ... }, { "id": "akku", ... }, { "id": "display-kamera", ... } ],
  "ki": [
    { "id": "...", "alt": "...", "film": <Film>, "standbild": <Fassung> } ],
  "uc": [
    { "id": "unterwegs", "alt": "...", "hoch": <Fassung> },
    { "id": "dock", ... }, { "id": "stift", ... }, { "id": "zuhause", ... } ],
  "schutz": { "alt": "...", "quer": <Fassung>, "quadrat": <Fassung> } }
```

| Platz | Abschnitt der Bauspezifikation | Inhalt | Richtwerte |
|---|---|---|---|
| `einstieg` | 4, Einstiegskarten | je Reihe ein Freisteller mit Alphakanal, Schlüssel wie `specs.family` (DATA-CONTRACT.md). Kein `alt`: die Karte trägt den Namen, das Bild steht mit leerem `alt` | Breiten 572 und 1144, soweit die Quelle reicht |
| `buehne` | 6, Vollbild-Bühne (E-222, E-225) | genau die vier `id` in dieser Reihenfolge: `prozessor`, `sicherheit`, `akku`, `display-kamera`. `quer` für die Vollbildfläche ab 1024 Breite, `hoch` für die Wischreihe darunter, `film` nur ab 1024 Breite. `hochkant`, `fokus_hochkant` und `film_hochkant` für das Hochformat unter 1024 Breite (E-229). Regeln für Format, Fokus, Ruhezone, Gewicht und Laden in Punkt 5 | `quer` 16:9 in 1280, 1920, 2560 und 3200, `hoch` 4:3 in 780, `hochkant` 9:19,5 in 780 und 1080 oder bis zur Quellbreite, Film quer höchstens 1920 breit, hochkant 720 breit |
| `ki` | 7, Kartenreihe KI und Copilot | drei bis fünf Karten in der Reihenfolge der Anzeige. `id` ist ein kurzer Schlüssel aus Kleinbuchstaben und Bindestrich, eindeutig in der Liste. `standbild` steht vor dem Start und bei reduzierter Bewegung | Film 4:5, 928 × 1160, Standbild 4:5 |
| `uc` | Use-Case-Karten „So arbeitet Ihr Team.“ (E-202) | genau die vier `id` in dieser Reihenfolge: `unterwegs`, `dock`, `stift`, `zuhause`. Hochformat für die Karte. Das Motiv (Person, Gesicht, Gerät) liegt in den oberen 60 %, die unteren 40 % liegen unter dem Text der Karte | `hoch` 4:5 in 600 und 1200 |
| `schutz` | 8, Support und Schutz | `quer` ab 1024 Breite, `quadrat` darunter | `quer` 16:9 in 1280 und 2560, `quadrat` 1:1 in 780 und 1000 |

- `alt` ist ein kurzer deutscher Alt-Text, wie in Fassung 3. Für Filme gilt der
  `alt` des Eintrags für das Poster, der Film selbst ist `aria-hidden`.
- Keine Herkunftsangaben, keine Paketnamen, keine Lieferantennamen, keine
  Dateinamen der Quelle (Fassung 3, Punkt 3).
- Welche Texte und Kennzahlen zu einer `id` gehören, steht in den Texten des
  Shops (`content/de/`), nicht in diesem Katalog.

### 4. Wenn etwas fehlt
Der Shop zeigt die Startseite immer, ohne Fehler und ohne Platzhalterbild.
- **Datei fehlt oder ist nicht lesbar:** alle Abschnitte stehen ohne diese
  Medien. Der Shop schreibt einen Hinweis ins Log, nie auf die Seite.
- **Ein Platz fehlt oder ist `null`:** der Abschnitt steht ohne Medien.
  Einstiegskarte ohne Bild: nur Text. Bühne ohne Medium: die Folie auf
  `surface-deep`. Schutz ohne Bild: Text auf `surface-deep`.
- **`hoch` ist `null`:** die Karte unter 1024 Breite zeigt einen Ausschnitt aus
  `quer`.
- **`film` ist `null`:** es steht das Bild aus `quer`.
- **`hochkant` ist `null`:** das `picture` hat keine `source` fürs Hochformat.
  Die Folie zeigt auch dort das Bild aus `quer` mit seinem `fokus`, die Bühne
  klebt trotzdem. Jede Folie soll aber ein Hochkantbild haben, vom Querbild
  bleibt am Handy nur ein schmaler Streifen.
- **`film_hochkant` ist `null`:** im Hochformat läuft kein Film, es steht das
  Bild aus `hochkant`.
- **`fokus_hochkant` fehlt:** es gilt `[50, 40]`.
- **KI-Karte ohne lesbaren `film`:** es steht das `standbild`. Fehlt auch das,
  entfällt die Karte.
- **Unbekannte `id` in `buehne`:** wird nicht gezeigt. Fehlt eine der vier,
  zeigt die Bühne die übrigen.
- **Fehlt ein Eintrag in `uc`:** die Karte steht als Text auf `surface-deep`.
  Eine unbekannte `id` in `uc` wird nicht gezeigt (E-202).

### 5. Bühne im Vollbild (E-222, E-225)
Gilt für den Platz `buehne` ab 1024 Breite, nach der Vorgabe G9 v3 von Claude
Design, Abschnitte 3.5, 5 und 5.1. Die Bühne trägt keinen Schleier in
Markenfarbe, der Text steht frei auf dem Bild (DESIGN.md, Verläufe).
- **Format:** `quer` 16:9. Das Motiv liegt bei 66 % der Breite und 50 % der
  Höhe, so bleibt es von 4:3 bis 21:9 im Bild.
- **Fokus:** `fokus` ist der Fokuspunkt des Motivs als zwei Zahlen in Prozent,
  erst Breite, dann Höhe. Der Shop setzt ihn als `object-position`. Fehlt er,
  gilt `[66, 50]`.
- **Ruhezone:** In der unteren Hälfte von 5 % bis 65 % der Breite steht der
  Text. Dort keine harten Kanten und keine weißen Flächen. Richtwert für die
  Auswahl: im Mittel nicht heller als Grauwert 145 von 255, an den hellsten
  Stellen (97. Perzentil) nicht heller als 170. Verbindlich ist die Abnahme:
  mindestens 4,5 : 1 an der hellsten Stelle hinter jedem Text, in allen
  Fenstern.
- **Breiten:** 1280, 1920, 2560 und 3200, als AVIF oder WebP. Jedes Motiv
  höchstens in Quellbreite, nie hochgerechnet (E-225, Punkt 2). Reicht die
  Quelle nicht bis 3200, endet `breiten` bei der Quellbreite.
- **Film:** MP4 ohne Tonspur, quer höchstens 1920 breit, höchstens 10 s, mit
  Poster.
- **Gewicht, Obergrenzen von SL SEO:** Standbild 150 KB bei 1280, 250 KB bei
  1920, 400 KB bei 2560, 600 KB bei 3200. Film quer 2,5 MB.
- **Alternativtext:** `alt` je Motiv, geschrieben von CC-Marketing.
- **Laden:** jedes Standbild als `img` mit `loading="lazy"` und
  `decoding="async"`, nie mit `preload`, nie mit `fetchpriority` und nie als
  Hintergrund im CSS. Jedes `img` trägt `width` und `height` oder liegt in
  einer Fläche mit fester Höhe aus dem CSS, damit sich nichts verschiebt.
  Quer und Hochkant sind ein `img` in einem `picture` mit Medienabfrage, nie
  zwei Bilder nebeneinander. Filme tragen im HTML keine Quelle, der Shop
  setzt sie erst, wenn ihre Folie aktiv wird. Die Startseite hat kein
  VideoObject.
- **Hochkant fürs Handy (E-229):** Das Hochformat unter 1024 Breite liest
  eigene Felder, damit die Wischreihe bis zum Bau des Hochformats weiterläuft.
  - `hochkant`: 9:19,5 in 780 und 1080, höchstens in Quellbreite, nie
    hochgerechnet. Reicht die Quelle nicht bis 1080, trägt die größte Stufe
    ihre Quellbreite, im Feld `breiten` und im Dateinamen. Gewicht höchstens
    100 KB bei 780 und 150 KB bei 1080. Für eine größte Stufe zwischen 780
    und 1080 gilt die Grenze von 1080.
  - **Echte Breite im `srcset`:** Jede Datei steht dort mit ihrer echten
    Breite aus `breiten`, nie mit einer festen Zahl. Sonst wählt der Browser
    eine zu kleine Datei und zeigt sie unscharf (SL SEO, E-223).
  - `film_hochkant`: MP4 ohne Tonspur, 720 breit, höchstens 10 s, höchstens
    1,2 MB, mit Poster. Sonst `null`.
  - Laden wie oben: Quer und Hochkant sind ein `img` in einem `picture`,
    Filme ohne Quelle im HTML.
  - `hoch` 4:3 in 780 bleibt für die Wischreihe, bis das Hochformat live ist.
    Danach räumt ein eigener Schritt `hoch` ab.
  - **Fokus hochkant:** `fokus_hochkant` sind zwei Zahlen in Prozent, erst
    Breite, dann Höhe. Der Shop setzt sie als `object-position` des
    Hochkantbilds und des Films hochkant. Es ist der Wert für die Position
    des Ausschnitts, nicht die Lage des Motivs. Fehlt das Feld, gilt
    `[50, 40]`. Die Werte je Motiv stehen in `medien.json`.
  - **Ruhezone hochkant:** die untere Hälfte in voller Breite. Dort keine
    harten Kanten, keine weißen Flächen und kein Schriftzug. Richtwert für
    die Auswahl, gemessen am Bild 780: im Mittel nicht heller als Grauwert
    145, an den hellsten Stellen (97. Perzentil) nicht heller als 195.
    Hochkant darf heller sein als quer, weil die Abdunklung stärker ist.
    Verbindlich bleibt die Abnahme mit mindestens 4,5 : 1 hinter jedem Text,
    in allen Fenstern.
  - **Zone des Titels:** zwischen 38 % und 50 % der Bildhöhe keine weiße
    Fläche und kein Schriftzug, es sei denn, `fokus_hochkant` hält sie vom
    Titel fern.
  - **Abdunklung hochkant:** kein eigenes Token. Unter 1024 Breite gilt
    `--sf-abdunklung-fuss` mit der Länge `--sf-abdunklung-fuss-h`, dazu
    `--sf-schatten-schrift`. Der Fleck `--sf-schatten-text` gilt nur ab
    1024 Breite.
  - **Kleben unter 1024 Breite:** nur im Hochformat ab 620 Fensterhöhe, bei
    erlaubter Bewegung und mit Skript, in derselben Medienabfrage wie ab
    1024. Sonst stehen die Folien untereinander, im Hochformat jede
    `max(clamp(560px, 70svh, 640px), 100vw)` hoch, im Querformat mit dem
    Bild aus `quer`.
  - **Film hochkant:** das Skript wählt die Quelle nach derselben Abfrage wie
    das `picture`, im Hochformat `film_hochkant`, sonst `film`. Poster ist
    das Hochkantbild der Folie.

### 6. Freisteller der Surface RTX Spark Dev Box in `einstieg` (E-334)
Gilt für die Datei unter `einstieg.surface-rtx-spark-dev-box`. Die Freisteller
der Laptops und des Surface Pro bleiben, wie sie sind.

| Maß | Wert |
|---|---|
| Leinwand | 569 : 464, wie bisher |
| Breite des Geräts | höchstens 66 % der Leinwandbreite, waagrecht mittig |
| Höhe | Mitte des Geräts bei 52 % der Leinwandhöhe |
| Grund | Alphakanal, kein Weiß |

Die Stile der Karte bleiben, die Regel gilt der Datei.

## Offene Fragen, vor der finalen Bildmatrix zu klären
**Alle vier am 25.08.2026 entschieden, siehe Abschnitt Bildmodell-Matrix. Der
Wortlaut bleibt als Beleg stehen, welche Frage womit beantwortet wurde.**
- Surface Pro 12 Zoll Snapdragon gegen Surface Pro 13 Zoll Intel, wirklich unterschiedliche
  Bildschirmgröße oder ein Bildmodell.
- Surface Laptop 13 Zoll, gibt es die Farbe Schwarz.
- Surface Laptop 5G, welche Generation, teilt er die Fotos mit dem Laptop 8.
- Slim-Pen-Bundles, eigene Bundle-Fotos oder erben sie das Tastaturbild.

## Workflow
Abgelöst durch Fassung 3, Punkt 6 und 7. Quellbilder kommen nicht mehr ins Repo, der Upload läuft
über die Bild-Strecke selbst.

## Nachtrag Reihenseiten, entschieden 27.11.2026 (E-217, R1), Stand 28.11.2026 mit E-238 (R1b), E-244 (R8) und E-254 (R13)

Gilt für die Medien der Reihenseiten `/de/geraete/{reihe}` (ROUTEN-UND-SEO.md,
Abschnitt 2). Was hier nicht steht, gilt aus dem Nachtrag Startseite, vor
allem die Formen Fassung und Film (Punkt 2) und die Regeln der Bühne
(Punkt 5). Microsoft-Medien liegen nur im Repo der Bild-Strecke und im Bucket,
nie in diesem Hub. Nichts wird von microsoft.com eingebunden (E-170, E-238).
Quellen: zuerst das Partnerportal, dann microsoft.com (E-238), für die Marke
Copilot dazu `copilot.com` mit Logos und Animationen (E-244). Für alle drei
gilt dasselbe: alles im eigenen Bucket, nichts eingebunden, nichts im Hub.
Auf den Medien der Reihenseite liegen Box und Schleier in `surface-deep`, eine
Ausnahme von E-225 nur für diese Seite (E-238, DESIGN.md, Verläufe). Der
Aufbau der Seite folgt der Bauvorgabe v2.1 von Claude Design (R2, 8153).

### 1. Datei und Pfade
- Katalog: `media/reihen/{reihe}/medien.json` im Bucket slshopv2-media, eine
  Datei je Reihenschlüssel aus `reihen` in `modelle.json`, für `lenovo` aus `reihen` in
  `modelle-lenovo.json` (MODELLE.md).
- Jede Datei, auf die der Katalog zeigt, liegt unter `media/reihen/{reihe}/`.
- CC-Bilder liefert (R4, 8155). Upload-Folge, Cache-Control und Lesen zur
  Laufzeit wie im Nachtrag Startseite, Punkt 1.
- **Reihe Surface Laptop Ultra (E-254):** Katalog
  `media/reihen/surface-laptop-ultra/medien.json`, alle Dateien unter
  `media/reihen/surface-laptop-ultra/`, Schema und Regeln wie bei der Reihe
  Surface Pro (`media/reihen/surface-pro/medien.json`). CC-Bilder liefert
  mit R16. `rampenlicht` zeigt das einzige Modell der Reihe. Die ids in
  `kapitel` folgen den Kapiteln aus R15 (MODELLE.md, Texte). Eine
  `lizenzkarte` gibt es nur, wenn die Texte der Reihe eine tragen.
- Die Kachel `surface-laptop-ultra` in `media/geraete/kacheln.json`
  (Punkt 7) bleibt, wie sie ist. Mit E-254 ändert sich nur ihr Ziel, nicht
  ihr Bild.
- **Reihe Surface RTX Spark Dev Box (E-328):** Katalog
  `media/reihen/surface-rtx-spark-dev-box/medien.json`, alle Dateien unter
  `media/reihen/surface-rtx-spark-dev-box/`, Schema und Regeln wie bei den
  anderen Reihen, dazu die weiteren Abschnitte nach R8 (Nachtrag 03.12.2026).
  Quellen sind Microsofts Geräteseite und Store-Seite der Dev Box (E-330). Die
  Dateien liegen im eigenen Bucket, nichts wird eingebunden. Die `id` folgen
  den Texten der Reihe. Für die Filme dieser Reihe gilt E-285 wie beim Surface
  Laptop Ultra. Die Kachel der Geräteübersicht steht in Punkt 7 (E-340).

### 2. Schema
```
{ "stand": "2026-11-27",
  "hero":        <Eintrag>,
  "kapitel":     [ <Eintrag>, … ],
  "sicherheit":  [ <Karte>, <Karte>, <Karte>, <Karte> ],
  "ki":          [ <Karte>, … ],
  "rampenlicht": <Eintrag>,
  "lizenzkarte": <Eintrag> }
```
**Eintrag:**
```
{ "id": "…", "alt": "...", "box": "links",
  "fokus": [66, 50], "fokus_hochkant": [50, 40],
  "quer": <Fassung> | null, "hochkant": <Fassung> | null,
  "film": <Film> | null, "film_hochkant": <Film> | null }
```
**Motiv**, für `sicherheit` (E-238):
```
{ "id": "…", "alt": "...", "fokus": [66, 50],
  "quer": <Fassung>, "hoch": <Fassung>,
  "film": <Film> | null, "film_hoch": <Film> | null }
```
**Karte**, für `ki`, so wie CC-Bilder sie gebaut hat:
```
{ "id": "…", "alt": "...", "hoch": <Fassung>, "film": <Film> | null }
```
**Film** wie im Nachtrag Startseite, Punkt 2. In `hero` und `rampenlicht`
dazu die Angaben für das VideoObject (Punkt 5), in den übrigen Plätzen nicht:
```
{ "datei", "breite", "hoehe", "dauer_s", "poster",
  "name": "…", "beschreibung": "…", "datum": "2026-11-27" }
```

| Platz | Inhalt |
|---|---|
| `hero` | `film` und `film_hochkant`, dazu `quer` und `hochkant` als Poster. Der Poster ist das LCP-Bild der Seite, deshalb eine Fassung in mehreren Breiten. `poster` im Film zeigt auf die größte Datei derselben Fassung. Ohne `id` |
| `kapitel` | je Kapitel ein Eintrag, `id` gleich der `id` des Kapitels in `content/de/reihen/{reihe}.json`. `quer`, `hochkant`, `film` und `film_hochkant` sind alle optional. `box` sagt, auf welcher Seite die Box steht |
| `sicherheit` | genau vier Motive in dieser Reihenfolge: `firmware-intune`, `zero-trust`, `secured-core`, `bitlocker` (E-238). `id` gleich der `id` der Karte im Text. Am Desktop Vollbild aus `quer`, am Handy Kachel zum Wischen aus `hoch`. Je Motiv immer ein Standbild, auf Wunsch dazu ein Film |
| `ki` | drei bis vier Karten in dieser Reihenfolge: `copilot-plus-pc`, `npu`, `copilot-m365`, `copilot-taste` (E-238). Je ein Bild in `hoch`. Die ersten drei tragen einen Film, dessen `poster` das Bild aus `hoch` ist, `copilot-taste` ist ein Standbild. `id` gleich der `id` der Karte im Text |
| `rampenlicht` | `film` und `film_hochkant`, jeder mit Poster. Ohne `id`, das Modell steht in `rampenlicht` von `reihen`. Gibt es den Film nur quer, schneidet CC-Bilder `film_hochkant` daraus, höchstens in Quellbreite, nie hochgerechnet. Grenzen wie bei Surface Pro (Punkt 3, Sicherheit): quer höchstens 1920 breit und 2,5 MB, hochkant 1,2 MB |
| `lizenzkarte` | optional, das Medium der Lizenzkarte in der Modellwahl (E-244, MODELLE.md). `quer` ist das Standbild im Bildfeld 5:4, `film` ein Film dazu, `hochkant` und `film_hochkant` bleiben `null`. Ohne `id`. Regeln unten, Punkt 6 |

- **Je Eintrag** `alt`, `fokus` und `fokus_hochkant`. `alt` gilt für Bild,
  Poster und Film, wie auf der Startseite. `fokus` fehlt: `[66, 50]`,
  `fokus_hochkant` fehlt: `[50, 40]`.
- **`box` je Eintrag (E-238):** `links` oder `rechts`, die Seite der Box ab
  1024 Breite. Fehlt das Feld oder ist der Wert unbekannt, gilt `links`.
  `display` steht auf `rechts`, weil das Gerät links im Bild liegt. Die Box
  steht im Hero immer links, `box` wirkt nur in `kapitel`. Unter 1024 Breite
  gibt es keine Box, das Feld wirkt dort nicht.
- **Je Motiv der Sicherheit** `alt`, `quer` und `hoch`, `fokus` für das
  Vollbild wie in `kapitel`. `quer` wie die Bühne: 16:9 in 1280, 1920, 2560
  und 3200. `hoch` ist die Kachel am Handy in 4:3, wie die Wischreihe der
  Startseite. `film` läuft am Desktop, `film_hoch` in der Kachel am Handy,
  beide dürfen `null` sein. Jedes Motiv hat immer ein Standbild in `quer`
  und `hoch`, auch wenn es als Film läuft (SL SEO 16177375). Ob dazu ein
  Film läuft, entscheidet CC-Bilder je Motiv: nur, wenn er die Grenze aus
  Punkt 3 hält.
- **Je Karte der KI** `alt` und `hoch`. Eine Karte hat dasselbe Bild in jeder
  Fensterbreite, deshalb kein `quer`, kein `hochkant` und keinen Fokuspunkt.
  Verhältnis 4:5, Filme und Standbilder 700 und 1400 breit, wie in der
  Bauvorgabe v2.1.
- `verhaeltnis` in der Fassung `hoch` nennt das Seitenverhältnis, der Shop
  setzt daraus `width` und `height`.

### 3. Formate, Grenzen und Laden
- **Wie Punkt 5 der Bühne:** `quer` 16:9, `hochkant` 9:19,5 in 780 und 1080,
  jedes Motiv höchstens in Quellbreite, im `srcset` mit der echten Breite aus
  `breiten`. Ruhezone, Gewicht der Standbilder und Grenzen der Filme wie
  dort. Quer und Hochkant sind ein `img` in einem `picture`.
- **Keine Abdunklung im Medium (E-225, E-232).** Bilder und Filme kommen ohne
  eingebrannten Schleier oder Verlauf. Ist ein Film unten hell, dunkelt die
  Seite per CSS-Token ab. Nach dem Entwurf R2 gilt ab 1024 Breite die Box,
  darunter `--sf-schleier-reihe` (DESIGN.md, Verläufe, E-238).
- **Schriftzug im Bild (E-229, E-232):** Lesbare Texte in Oberflächen,
  Dialogen und Abspann, besonders englische, sind ausgeschlossen. Aufdrucke
  auf Gerät oder Chip, etwa Markenzeichen oder Prozessorname, und
  Bildschirminhalte, die man nicht lesen kann, zählen nicht als Schriftzug.
- **Ausnahme englische Schrift (E-238):** Auf der Reihenseite dürfen genau
  vier Medien von Microsoft eine englische Oberfläche zeigen: die drei Filme
  der KI (`copilot-plus-pc`, `npu`, `copilot-m365`) und Motiv 4 der
  Sicherheit (`bitlocker`). Sonst nirgends. Ihre Alternativtexte bleiben
  deutsch, die englische Zeile wird nicht vorgelesen. Motiv 1 der Sicherheit
  darf kurz ein blaues Gerät zeigen (E-238).
- **Sicherheit, Grenzen von SL SEO:** Standbild `quer` 150 KB bei 1280,
  250 KB bei 1920, 400 KB bei 2560, 600 KB bei 3200. `hoch` 100 KB bei 780
  und 200 KB bei 1560. `film` quer höchstens 1920 breit und 2,5 MB,
  `film_hoch` 720 breit und 1,2 MB, beide ohne Tonspur, höchstens 10 s, mit
  Poster. Die Standbilder halten ihre Grenzen auch, wenn das Motiv als Film
  läuft. Geladen wird nur das Motiv, das gerade dran ist: das erste, wenn
  der Abschnitt ins Bild kommt, jedes weitere erst beim Wechsel
  (SL SEO 16177375).
- **KI:** Filme 700 breit, ohne Tonspur, mit Poster aus `hoch`, Grenzen der
  Standbilder 100 KB bei 700 und 200 KB bei 1400. Die drei Filme starten
  zusammen, wenn ihre Reihe ins Bild kommt, nicht vorher.
- **Ausnahme Hero:** Der Poster ist das LCP-Bild. Er lädt ohne `lazy`, mit
  `fetchpriority="high"`, als `img` im `picture`, nie als Hintergrund im CSS.
  Grenzen: 120 KB bei 1280, 200 KB bei 1920, 100 KB hochkant. Die Quelle des
  Films setzt der Shop erst nach dem Laden der Seite, der Poster bleibt
  stehen, bis der Film läuft.
- Alle anderen Standbilder laden mit `loading="lazy"` und
  `decoding="async"`, nie mit `preload` oder `fetchpriority`. Filme tragen im
  HTML keine Quelle, der Shop setzt sie erst, wenn ihr Abschnitt sichtbar
  wird.

### 4. Wenn etwas fehlt
- **Datei fehlt oder ist nicht lesbar:** die Seite steht ohne Medien, jeder
  Abschnitt auf `surface-deep`. Der Shop schreibt einen Hinweis ins Log, nie
  auf die Seite.
- **Ein Eintrag fehlt oder alle Medien darin sind `null`:** der Abschnitt
  steht ohne Medium auf `surface-deep`.
- **`hochkant` ist `null`:** das Bild aus `quer` gilt auch im Hochformat.
  **`film_hochkant` ist `null`:** im Hochformat läuft kein Film, das Bild
  bleibt. **`film` ist `null`:** es steht das Bild.
- **Standbild am Handy (E-334):** Ist `film_hochkant` leer und `hochkant`
  gesetzt, zeigt der Abschnitt im Hochformat, auch unter 768 Breite, das
  Standbild aus `hochkant`. Der Film aus `film` läuft dort nicht, auch wenn er
  gesetzt ist. Das gilt auch für den Hero: Solange kein Hochformat-Film nach
  Punkt 8 vorliegt, steht dort ein Standbild.
- **Sicherheit:** Fehlt ein Motiv, steht sein Punkt in der Box ohne
  Wechsel des Motivs, das vorige bleibt stehen. Fehlen alle, steht der
  Abschnitt auf `surface-deep`. `film_hoch` `null`: die Kachel zeigt `hoch`.
- **Unbekannte `id`:** wird nicht gezeigt.

### 5. VideoObject
- **Nur für `hero` und `rampenlicht` (E-238, SL SEO 16177205).** Die Filme
  in `kapitel`, `sicherheit` und `ki` bekommen keines, auch wenn sie die
  Angaben unten tragen. Auf der Startseite gibt es keines (Punkt 5 der
  Bühne).
- **Pflicht nur in `hero` und `rampenlicht` (SL SEO 16177375).** Die Filme
  in `kapitel`, `sicherheit` und `ki` brauchen `name`, `beschreibung` und
  `datum` nicht.
- Je Film in `hero` und `rampenlicht` fünf Angaben für das VideoObject: Titel (`name`), Beschreibung
  (`beschreibung`), Datum der Veröffentlichung (`datum`, ISO-Datum), Dauer
  (`dauer_s`, der Shop schreibt sie als ISO-Dauer, etwa `PT12S`) und Poster
  (`poster`, der Shop schreibt die absolute Adresse). Dazu `datei` als Adresse des Films.
- Fehlt eine der fünf Angaben, gibt der Shop für diesen Film kein
  VideoObject aus, denn ohne Titel, Datum und Poster wertet Google den Film
  nicht aus. Der Film läuft trotzdem.
- Jede Datei im `srcset` eines Posters steht mit ihrer echten Breite aus
  `breiten`, nie mit einer festen Zahl.
- `name` und `beschreibung` schreibt CC-Marketing, in eigenen Worten, ohne
  Raten und ohne Preise.

### 6. Lizenzkarte (E-244)
- **Grund im Bild:** Standbild und Film tragen als Grund `--surface-raised`,
  dasselbe Token wie das Bildfeld der Modellkarten. Hat die Quelle einen
  eigenen Grund, rechnet CC-Bilder ihn in der Datei auf das Token um, im Shop
  läuft kein Filter. Abnahme: der Grund misst den Wert des Tokens mit
  höchstens einer Stufe Abweichung je Farbkanal, zwischen Medium und Feld ist
  keine Kante zu sehen.
- **Unter 768 Breite** steht nur das Standbild, der Film wird nicht geladen.
- **Ab 768 Breite** steht zuerst das Standbild. Der Film hat keine Quelle im
  HTML, er bekommt sie, wenn die Karte zu 30 Prozent im Bild steht, und läuft
  ohne Ton in der Schleife nur im Bild. Bei reduzierter Bewegung und bei
  Datensparen startet er nicht.
- **Schmuck:** Der Film ist `aria-hidden`, nicht im Tab-Lauf und bekommt
  kein VideoObject. `alt` gilt für das Standbild.
- **Fehlt der Eintrag** oder ist `quer` `null`, steht die Karte mit leerem
  Bildfeld in `--surface-raised`.

### 7. Kacheln der Geräteübersicht (E-244)
- Katalog `media/geraete/kacheln.json` im Bucket, je Kachel ein Eintrag mit
  `id` gleich der `id` der Kachel (MODELLE.md, Kacheln) und `quer` als
  Fassung. Keine Filme.
- **Kein `alt`:** Die Kachel trägt ihren Namen als Linktext, das Bild steht
  mit leerem `alt`, wie die Einstiegskarten der Startseite.
- **Die erste Kachel ist das größte Bild beim Laden.** Sie ist ein Standbild,
  lädt ohne `lazy` mit `fetchpriority="high"` und wird vorgeladen. Das
  Vorladen der Übersicht aus SEO02 zieht auf diese Kachel um. Die übrigen
  laden mit `loading="lazy"`.
- **Grenzen von SL SEO:** 120 KB bei 1280 Breite, 200 KB bei 1920, 100 KB am
  Handy.
- Fehlt der Katalog oder ein Eintrag, steht die Kachel ohne Bild auf
  `--surface-raised`.
- **Kachel der Surface RTX Spark Dev Box (E-340, Vorgabe Claude Design
  16298557):** Eintrag `surface-rtx-spark-dev-box`, Fassung `quer`.
  - Motiv ist die Ansicht schräg von vorn, dasselbe Microsoft-Bild wie in der
    Einstiegskarte der Startseite (Nachtrag Startseite, Punkt 6).
  - Leinwand 1138 : 928, Grund durchsichtig, Breiten 390, 760 und 1138, wie bei
    den drei Surface-Kacheln. 390 und 760 sind Verkleinerungen, nichts wird
    hochgerechnet.
  - Das Gerät nimmt 65,4 % der Leinwandbreite ein und steht waagrecht mittig.
  - Die Standlinie der Kacheln liegt bei 88,5 % der Leinwandhöhe. Bei der Dev Box
    steht darauf die Unterkante des Schattens unter dem Sockel, der
    Gerätekörper mit Sockel endet bei 84,1 %. Der Schatten läuft bis 90,2 % aus
    und bleibt im Ausschnitt 3 : 2, der bei 90,9 % endet.
  - Gemessen wird an der Deckkraft der Datei von 0 bis 255: Gerätekörper ab 250,
    Schatten ab 200, Auslauf ab 8. Zulässig sind 0,3 Prozentpunkte Abweichung.
  - Ab 768 zeigt die Kachel den Ausschnitt 3 : 2, oben und unten fallen je
    9,1 % der Leinwand weg. Gerät und Schatten bleiben ganz im Bild.

### 8. Lage des Motivs im Hero und auf weißem Grund (E-334)
Prozente sind Anteile der Bildbreite und der Bildhöhe in der Datei.

**Hero der Reihen**

| Format | Regel |
|---|---|
| quer | Im ersten Bild des Films, dem Poster, steht das Gerät zwischen 46 % und 88 % der Bildbreite, rechts der Box |
| hochkant | Motiv zwischen 11 % und 30 % der Bildhöhe, `fokus_hochkant` senkrecht 0 |

Ein Ausschnitt aus dem Film ist zulässig, um die Lage zu treffen, nie
hochgerechnet.

- **Hero quer, jede Szene zählt (Claude Design, 16267592 an 8447):** Maß ist
  jede Szene, die das Gerät zeigt, nicht nur das erste Bild. Steht das Gerät in
  einer Szene am unteren Bildrand, ist `fokus` senkrecht 100.

**Motive auf weißem Grund in den Kapiteln**

| Format | Das Motiv steht | Dazu |
|---|---|---|
| quer 16 : 9 | zwischen 54 % und 88 % der Bildbreite und zwischen 30 % und 70 % der Bildhöhe | `box` `links`, `fokus` `[50, 50]` |
| hochkant 9 : 19,5 | zwischen 11 % und 30 % der Bildhöhe, 8 % Rand links und rechts | darunter liegt der Schleier |

- Der Grund ist in beiden Formaten reinweiß bis an alle Ränder.
- **Hand im Bild (Claude Design, 16267592 an 8447):** Hält eine Hand das Motiv,
  wird das gehaltene Motiv gemessen. Der Arm darf am unteren Bildrand
  auslaufen.
- **Breiten hochkant (Claude Design, 16267592 an 8447):** Dateien nur in
  Breiten, die die Quelle ohne Hochrechnen trägt.
- **Ausnahme, nur hochkant und nur das Kapitel `leistung` der Reihe
  `surface-rtx-spark-dev-box` (Claude Design, 16267592 an 8447):** Statt der
  Zeile hochkant oben gilt, weil der Text dieser Folie länger ist:
  - Die Hand mit dem Chip ist rund 62 % der Bildbreite breit, waagrecht mittig.
  - Der Chip steht zwischen rund 4 % und 16 % der Bildhöhe.
  - Hand und Arm laufen darunter weiter in den Schleier. Wo die Quelle endet,
    läuft der Arm weich in Weiß aus.
  - Nur die Breite 780. Die Breite 1080 nur, wenn eine größere Quelle von
    Microsoft sie trägt.
  - `fokus_hochkant` `[50, 0]`.
- Für diese Motive gelten die Vorgaben zu hellen Flächen in Ruhezone und Zone
  des Titels (Nachtrag Startseite, Punkt 5) nicht. Den Text tragen die Box und
  `--sf-schleier-reihe`, die Abnahme mit mindestens 4,5 : 1 hinter jedem Text
  bleibt.

## Nachtrag Ansichtsreihenfolge, entschieden 03.12.2026 (Sascha, Entscheidung 16218865 an 8083)

Gilt vor Ableitung v2, Punkt 3, und Fassung 3, Punkt 4, wo diese eine
Reihenfolge der Ansichten voraussetzen. Bilddaten, Dateinamen, `map` und
`models` in `images.json` bleiben unverändert.

### 1. Reihenfolge je Gerätefamilie
Der Shop zeigt die Ansichten eines Bildmodells in einer festen Reihenfolge, die
von `family` des Modells im Block `models` abhängt.

| Familie | Reihenfolge der Ansichten |
|---|---|
| Laptops: `surface-laptop`, `surface-laptop-ultra`, `surface-laptop-go`, `surface-laptop-studio` | `three-quarter`, `front-open`, `side-closed`, `detail`, `back` |
| alle übrigen, auch `surface-pro`, `surface-go`, `zubehoer`, `baustein` und jede unbekannte Familie | `front-open`, `three-quarter`, `side-closed`, `detail`, `back` |

Die zweite Zeile ist die bisherige Reihenfolge, für diese Familien ändert sich
nichts.

### 2. Leitansicht
- **Die Leitansicht ist die erste vorhandene Ansicht** in der Reihenfolge aus
  Punkt 1. Fehlt einem Laptop-Modell `three-quarter`, ist `front-open` die
  Leitansicht, und so weiter.
- **Sie ist Vorschau- und Leitbild an jedem Platz, der ein Bild zeigt**:
  Modellkarte, Übersicht und Vergleich, Ausführungsliste, Ausstattung,
  Warenkorb, Anfrage und Prüfen (Fassung 3, Punkt 4).
- **Der Fotokatalog der Modellseite** zeigt alle vorhandenen Ansichten in der
  Reihenfolge aus Punkt 1, die Leitansicht zuerst. Die Daumen folgen derselben
  Reihenfolge.
- **`main` und `thumb`:** Plätze, die heute `main` oder `thumb` lesen, nehmen
  die Leitansicht aus den Ansichten des Modells, sobald das Modell Ansichten
  trägt. `main`, `thumb` und die Aliase `{key}.webp` und `{key}_thumb.webp`
  (Ableitung v2, Punkt 1) bleiben als Rückfall für Modelle ohne Ansichten und
  werden nicht umgedeutet.
- **Grund:** Schräg von vorn sind Scharnier und Gehäuse eines Laptops sofort zu
  erkennen. Frontal und klein, in der Listengröße, sieht ein Laptop aus wie ein
  Surface Pro mit angesteckter Tastatur (BERICHT 16217705 an 8083).

### 3. Breiten
- Der Shop baut `srcset` weiter nur aus den Breiten, die im Katalog stehen
  (Fassung 3, Punkt 4). Neu erzeugt wird für diesen Nachtrag nichts.
- Ableitung v2, Punkt 1, sieht 1600 und 2400 nur für die Leitansicht vor. Im
  Bestand tragen diese Breiten, wo vorhanden, die bisherige Leitansicht
  `front-open`. Die neue Leitansicht `three-quarter` zeigt im Fotokatalog ihre
  größte vorhandene Breite, es wird nicht hochgerechnet.

### 4. Bausteine
Bausteine haben nur die Ansicht `front-open` (Nachtrag Bausteine, Punkt 3),
für sie ändert sich nichts.

## Nachtrag weitere Abschnitte der Reihenseiten, Stand 03.12.2026 (8313, R8), mit E-285

Ergänzt den Nachtrag Reihenseiten um sechs Schlüssel in
`media/reihen/{reihe}/medien.json`. Er fügt nur hinzu: die bisherigen Schlüssel,
ihre Formen und ihre Regeln bleiben unverändert. Was hier nicht steht, gilt aus
dem Nachtrag Reihenseiten.

### 1. Schema
Alle sechs Schlüssel sind optional und für jede Reihe zulässig. Zuerst füllt sie
die Reihe `surface-laptop-ultra`.
```
{ …,
  "karussell":    [ <Eintrag>, … ],
  "kuehlung":     <Eintrag>,
  "details":      [ <Eintrag>, … ],
  "tageszeit":    [ <Eintrag>, … ],
  "lokale_ki":    [ <Eintrag>, … ],
  "langlebigkeit": <Eintrag> }
```
**Eintrag** ist die Form aus dem Nachtrag Reihenseiten, Punkt 2: `id`, `alt`,
`fokus`, `fokus_hochkant`, `quer`, `hochkant`, `film`, `film_hochkant`. Es gibt
kein eigenes Feld für das Poster: das Standbild steht als Fassung in `quer` und
`hochkant`, das Poster eines Films in dessen Feld `poster`. `box` wird in diesen
sechs Schlüsseln nicht ausgewertet.

### 2. Plätze und ids
In den Listen ist `id` gleich der `id` im Abschnitt der Reihentexte
(`content/de/reihen/{reihe}.json`). Der Medienschlüssel heißt nicht überall wie
der Textschlüssel.

| Medienschlüssel | Abschnitt der Texte | Form | ids der Reihe `surface-laptop-ultra`, in dieser Reihenfolge |
|---|---|---|---|
| `karussell` | `verarbeitung`, `szenen` | Liste | `gehaeuse`, `tastatur`, `display` |
| `kuehlung` | `kuehlung` | ein Eintrag ohne `id` | |
| `details` | `details`, `karten` | Liste | `magnetisch-laden`, `touchpad`, `anschluesse`, `farben` |
| `tageszeit` | `display_tag`, `zeiten` | Liste | `morgen`, `nachmittag`, `abend` |
| `lokale_ki` | `lokale_ki`, `faelle` | Liste | `entwickeln`, `kreieren`, `analysieren` |
| `langlebigkeit` | `langlebigkeit` | ein Eintrag ohne `id` | |

Die Reihenfolge der Anzeige folgt den Texten.

### 3. Formate, Grenzen und Laden
- **Seitenverhältnis:** `quer` und `hochkant` sind Fassungen, `verhaeltnis` nennt
  das echte Seitenverhältnis der Dateien, der Shop setzt daraus `width` und
  `height`. Die festen Formate 16:9 und 9:19,5 aus Punkt 3 des Nachtrags
  Reihenseiten sind für diese sechs Schlüssel nicht vorgeschrieben.
- **Grenzen:** Gewicht der Standbilder und Grenzen der Filme wie in Punkt 3 des
  Nachtrags Reihenseiten, je Film eine Datei, ohne Tonspur, nie hochgerechnet.
  Für die Länge gilt unten die Ausnahme E-285.
- **Standbild:** Wo ein Film steht, steht auch ein Standbild in `quer`. Es gilt
  vor dem Start und bei reduzierter Bewegung.
- **Laden:** Standbilder mit `loading="lazy"` und `decoding="async"`. Filme
  tragen im HTML keine Quelle, der Shop setzt sie erst, wenn ihr Abschnitt
  sichtbar wird.
- **Schriftzug im Bild:** Es gilt die Regel aus Punkt 3 des Nachtrags
  Reihenseiten, außer bei der Ausnahme E-285.
- **Ausnahme E-285, nur `/de/geraete/surface-laptop-ultra` und
  `/de/geraete/surface-rtx-spark-dev-box` (E-330):** Sie gilt für diese Filme,
  quer wie hochkant:
  - Surface Laptop Ultra: die Display- und KI-Filme der Microsoft-Spezialseite,
    hier die Filme in `tageszeit` und `lokale_ki`.
  - Surface RTX Spark Dev Box: alle Filme der Reihe, heute in `hero` und in den
    `kapitel` `arbeitsspeicher` und `entwicklung`.

  Für sie gilt:
  - Es gibt keine Grenze von 10 s, die Filme laufen vollständig.
  - Lesbare Oberflächen, Uhrzeiten und Menüs sind erlaubt, auch auf Englisch.
    Das gilt auch für Standbild und Poster aus diesen Filmen. Die
    Alternativtexte bleiben deutsch.
  - Alle übrigen Grenzen bleiben: Gewicht, Breite, ohne Tonspur, nie
    hochgerechnet.

  Die Ausnahme ergänzt E-238 („Sonst nirgends“) nur für diese Filme der beiden
  Reihen Surface Laptop Ultra und Surface RTX Spark Dev Box. Für alle anderen
  Medien und alle anderen Seiten gilt E-229 unverändert.
- **VideoObject:** keines, es bleibt bei `hero` und `rampenlicht` (Punkt 5 des
  Nachtrags Reihenseiten).
- Keine Herkunftsangaben und keine Dateinamen der Quelle im Katalog (Fassung 3,
  Punkt 3). Die Herkunft je Datei steht im Abdeckungsbericht und im
  Download-Protokoll der Bild-Strecke, nicht in `medien.json`. Das ersetzt
  insoweit E-285 Punkt 3.

### 4. Wenn etwas fehlt
- **Schlüssel fehlt, ist `null` oder eine leere Liste:** der Abschnitt steht mit
  seinem Text ohne Medium, ohne Platzhalterbild.
- **Ein Eintrag fehlt in einer Liste:** seine Karte steht als Text.
- **Unbekannte `id`:** wird nicht gezeigt.
- **`hochkant`, `film` oder `film_hochkant` ist `null`:** wie im Nachtrag
  Reihenseiten, Punkt 4.

## Nachtrag Lenovo, Stand 10.12.2026 (E-264, E-092, E-307, L03, 8409), Nachtrag 11.12.2026 (E-318, E-320 bis E-323), Nachtrag 18.12.2026 (E-352, L03c)

Gilt für Bilder des Storefronts `lenovo`. Alles oben gilt weiter, soweit es nicht Surface-Medien betrifft.

### 1. Quellen-Rangfolge (E-318)
1. **Partner Hub** des Herstellers, soweit er für die Ausführung ein Bild liefert. Nach der Zusage des Herstellers (mündlich, 10.12.2026) führt er keine Produktbilder mehr, in der Regel greift deshalb Stufe 2.
2. **lenovo.com/de**, die öffentliche Herstellerseite: Produktseite, Galerie und Zoom. Die größte erreichbare Fassung je Ansicht gilt als Quelle (Punkt 6).
3. **PSREF** (psref.lenovo.com), die Spezifikationsdatenbank des Herstellers, nur wo die Stufen davor für die Ausführung nichts liefern.

Eine tiefere Quelle ersetzt eine höhere nie still. Welche Quelle ein Bild hat, steht im Abdeckungsbericht und im Download-Protokoll der Bild-Strecke (Fassung 3, Punkt 8), nicht in `medien.json`.

**Stand der Freigabe (E-359, Nachtrag 27.12.2026).** Die schriftliche Bestätigung von Lenovo Deutschland liegt vor (E-359). Damit gilt:
- Erlaubt sind Bilder, Filme, Name und Domain sowie Logos und Siegel von Lenovo, auch Bilder und Filme von Lenovo-Partnerseiten.
- **Kundenbewertungen sind nicht erlaubt.**
- Auf `lenovo-online` stehen nur Geräte aus dem Lenovo-Programm. Dienste und Lizenzen (Microsoft 365, Copilot, Managed Workplace) sind erlaubt. Zubehör anderer Hersteller kommt nur nach FRAGE an Sascha.
- **Aufgehoben durch E-359** sind die Hinweise E-318 Punkt 3 und 5, E-326, E-322 Punkt 3 und E-346 Punkt 3. Sie stehen unten und in SPECS.md unverändert und sind als aufgehoben markiert, nicht gelöscht.
- Unverändert bleibt E-092: Der Hub ist öffentlich, es liegen keine Lenovo-Bilder, Logos oder Motive im Repo (Punkt 4, Ausnahme nur die PSREF-Datenblätter nach E-323). Bilder und Filme liegen im Bucket und in `sl-bilder`.
- `indexable` bleibt `false` bis Gate G3 (ROUTEN-UND-SEO.md).

**Stand der Zusage (aufgehoben durch E-359, siehe „Stand der Freigabe“ oben).** Sie ist mündlich, die schriftliche Bestätigung des Herstellers steht aus (E-318 Punkt 5). Bis dahin gilt: Sammeln und Rohmaterial anlegen ist zulässig, **nichts geht live**, kein Lenovo-Bild und kein Lenovo-Film kommt in den öffentlichen Bucket, und `indexable` bleibt `false` (E-305, Gates G0 und G3, STOREFRONTS.md Abschnitt 7). Das Verbot gilt, bis die schriftliche Bestätigung vorliegt.

**Ausnahme nach E-326 (Beweismodell), aufgehoben durch E-359.** Die Bilder des Beweismodells ThinkPad T14 Gen 7 dürfen vor der schriftlichen Bestätigung nach `slshopv2-media`, solange `indexable` `false` ist und beta.lenovo-online.de hinter Passwort steht. Alle anderen Lenovo-Bilder und alle Filme warten weiter auf die Bestätigung.

### 2. Beschaffung
- **Partner Hub:** Die Bilder werden im **Fenster-Tab gemeinsam mit Sascha** geholt (E-264). Keine Rolle meldet sich dort mit Zugangsdaten an, niemand tippt Passwörter oder Secrets ein und löst keine CAPTCHAs (Manifest, Abschnitt 11).
- **lenovo.com/de und PSREF** sind öffentliche Seiten. Die Dateien kommen in der Bildsitzung der Reihe ins Eingangsverzeichnis (bei Filmen holt sie der LO Shop Master, E-322), CC-Bilder verarbeitet sie. Ausgenommen bleiben Preise, Aktionen und Lieferzeiten (E-314).

### 3. Keine Lenovo-Medien in KI-Generatoren
Lenovo-Medien, also Herstellerfotos, Bilder aus PSREF und Filme, gehen **nie** in einen KI-Generator, weder als Vorlage noch als Referenz noch zum Erweitern, Freistellen oder Hochskalieren mit einem Dienst, der sie hochlädt. Bearbeitet wird nur mit lokalen Werkzeugen der Bild-Strecke.

### 4. Grenzen im Hub (E-092, E-318, E-323)
Im öffentlichen Hub liegen keine Logos, Wortmarken, Siegel (auch keine Zertifizierungslogos als Bild), Motive und Herstellerfotos von Lenovo, auch nicht als Beispiel oder Platzhalter. **Einzige Ausnahme sind die PSREF-Datenblätter** (E-323, SPECS.md und DATA-CONTRACT.md, Abschnitt „Lenovo“). Die Bilder liegen im Bucket und in `sl-bilder` (privat), nicht im Hub. Die Schemas oben gelten für Lenovo unverändert, soweit die Punkte 5 bis 7 nichts anderes sagen. Der Name im Auftritt steht nie fest in einer Bilddatei, er kommt aus der Config des Storefronts (STOREFRONTS.md Abschnitt 7).

### 5. Bildmodell-Schlüssel und Ansichten (E-320, E-332)
**Schlüssel.** Das Bildmodell eines Lenovo-Modells trägt den Modellschlüssel nach MODELLE.md, Abschnitt „Lenovo“: `{modellreihe}-{generation}-{plattform}`, etwa `thinkpad-t14-7-amd`. Die Größe steht nicht im Schlüssel, sie ist Teil der Modellreihe, wo der Hersteller sie so führt. Die Farbe steht **nur dann als Dateiteil** dahinter, wenn sich die Bilder der Farben eines Modells unterscheiden: `{modellschluessel}-{farbe}`, etwa `thinkpad-t14-7-amd-storm-grey`. Die Farbe steht klein, mit Bindestrich, in der Schreibweise des Herstellers (`specs.color`, SPECS.md). Unterscheiden sich die Bilder nicht, gibt es ein Bildmodell je Modell ohne Farbe.

Dateiname wie bisher: `{schluessel}-{ansicht}-{breite}.webp`. `map` bleibt die Brücke vom Artikel zum Bildmodell, jeder Artikel einer Farbe mit eigenen Bildern zeigt auf `{modellschluessel}-{farbe}`, die übrigen auf `{modellschluessel}`. Die Erbregel „andere Farbe erbt Platinum“ (Bildmodell-Matrix, Punkt 2) gilt für Lenovo nicht. Fehlen einer Farbe die eigenen Bilder, erbt sie das Bildmodell ohne Farbe desselben Modells, und fehlt auch das, steht die Karte als Text (Punkt 8).

**`map` je MTM.** `map` trägt für Lenovo je MTM einen Eintrag nach der Regel oben. MTM, Farbe und Modellschlüssel kommen aus den Daten von L04 (8401), CC-Bilder trägt die Einträge in `images.json` ein. `family` im Bildmodell ist die Modellreihe, etwa `thinkpad-t14`.

**Resolver im Shop für `lenovo`.** Er weicht vom Abschnitt „Resolver im Shop“ ab, denn dessen Ersatzschlüssel aus Familie, Generation, Größe und Farbe kennt keine Plattform und trifft `thinkpad-t14-7-intel` nicht:
1. MTM bzw. MSKU im `map` nachschlagen.
2. Fehlt der Eintrag, den Schlüssel aus `specs.model` (mit Plattform) bilden: zuerst `{specs.model}-{farbe}` aus `specs.color`, dann `{specs.model}`. Der erste Treffer im `models`-Block gilt.
3. Kein Treffer: Die Karte steht als Text (Punkt 8). Kein Bild eines anderen Modells oder einer anderen Plattform, auch nicht über die Familie, und kein `_fallback`-Bild.

**Begründung.**
- Der Schlüssel ist dann derselbe wie die Adresse der Modellseite und der Schlüssel in `modelle.json` (für `lenovo` in `modelle-lenovo.json`) und `specs.json`. Wer ein Modell kennt, kennt sein Bildmodell, ohne eine zweite Regel zu lernen.
- E-320 macht alle Lenovo-Farben sichtbar (SICHTBARKEIT.md). Würde die Farbe immer im Schlüssel stehen, entstünden bei einem Modell in vier Farben vier Bildmodelle, auch wenn der Hersteller für die Farben dieselben Aufnahmen zeigt. Das erzeugt Dubletten und Lücken im Abdeckungsbericht, die keine sind.
- Die Farbe im Schlüssel wird so zur Ausnahme, die ein sichtbarer Unterschied der Bilder auslöst, nicht zur Regel, die jedes Modell aufbläht.

**Ansichten.** Das Vokabular `front-open`, `three-quarter`, `side-closed`, `detail`, `back` (Ableitung v2, Punkt 3) gilt weiter. **Neu für 2-in-1 und Detachable** kommen `tent` (Zelt), `tablet` (Tablet ohne Tastatur) und `stand` (Ständer) dazu, weil diese Bauformen Ansichten haben, die ein Laptop nicht kennt. Der Shop zeigt für `lenovo` die Reihenfolge `three-quarter`, `front-open`, `side-closed`, `detail`, `back`, `tent`, `tablet`, `stand`, die Leitansicht ist die erste vorhandene (Nachtrag Ansichtsreihenfolge, Punkt 2). Eine fehlende Ansicht wird übersprungen, die neuen Ansichten gibt es nur, wo die Quelle sie zeigt. Einen eigenen Typ oder eine eigene Familienliste braucht es dafür nicht.

### 6. Bildbreiten (E-321)
- **Zuerst größere Quellen suchen:** Zoom und Galerie auf lenovo.com/de, Bilder in PSREF. Die größte erreichbare Fassung je Ansicht gilt als Quelle.
- **Wo die größte Quelle nur 584 px breit ist,** gelten für Lenovo die Breiten **160, 400 und 584**. Die Leitansicht hat dann ebenfalls höchstens 584 px, 1600 und 2400 entfallen.
- **Sind größere Quellen vorhanden,** gelten die Breiten wie bei Surface (Ableitung v2, Punkt 1: 160, 400, 800, 1200, Leitansicht zusätzlich 1600 und 2400), nach oben begrenzt durch die Quelle.
- **Nie hochskalieren**, auch nicht mit lokalen Werkzeugen (Ableitung v2, Punkt 1, Punkt 3 dieses Nachtrags). `breiten` nennt nur, was erzeugt wurde, der Shop baut `srcset` aus dem Katalog (Fassung 3, Punkt 4) und braucht keine zweite Regel.
- Die Bildgröße ist **keine Bedingung** für die Aufnahme ins Modell: Ein Modell mit nur 584 px erscheint mit Bildern, nicht als reiner Text.
- Der Abdeckungsbericht nennt die Quellbreite je Ansicht (Fassung 3, Punkt 8).
- **Beweismodell ThinkPad T14 Gen 7 Intel:** Alle Quellen der Galerie sind 584 px breit.
- **Logostreifen:** Trägt eine Quelle unten einen Streifen mit Logo, wird er vor der Ableitung abgeschnitten. Das Gerät bleibt ganz und kommt auf eine quadratische Fläche.
- **`detail` ohne 584:** Ist die Fläche nach dem Zuschnitt schmaler als 584 px, entfällt die Breite 584 für diese Ansicht, `detail` darf mit 160 und 400 stehen. Es wird nicht aufgefüllt und nicht hochskaliert.

### 7. Film (E-322)
Für Lenovo gilt Fassung 3 für Filme, mit diesen Ergänzungen:
- **Form wie bei Surface:** eine eigene MP4 im Bucket (`media/reihen/{reihe}/…` oder je Modell), stumm, mit Poster, `prefers-reduced-motion`, Grenzen nach Fassung 3, Punkt 5 (H.264, höchstens 30 Sekunden, ohne Ton, unter etwa 8 MB). Keine YouTube-Einbettung auf der Seite, die Einwilligungsleiste braucht deshalb keine Erweiterung.
- **Quelle:** nur die offiziellen, öffentlichen Filme von lenovo.com/de, **als Datei**. Nie von YouTube, auch nicht mit Zusatzwerkzeugen (Nutzungsbedingungen von YouTube). Gibt es nur eine YouTube-Einbettung, bleibt es bei der Fundstelle in der Fundliste, und der Film fehlt, bis eine Dateiquelle da ist (`film` ist dann `null`).
- **Zeitpunkt (aufgehoben durch E-359, die schriftliche Bestätigung liegt vor):** Herunterladen erst nach der **schriftlichen Bestätigung** der Zusage (Punkt 1). Bis dahin werden keine Lenovo-Filme geladen.
- Ein Lenovo-Film geht nie in einen KI-Generator (Punkt 3).

### 8. Wenn etwas fehlt
Fehlt ein Bild, steht die Karte als Text, wie in den Abschnitten „Wenn etwas fehlt“ oben. Es gibt kein Ersatzbild von einer anderen Marke und kein Surface-Bild auf `lenovo`.

### 9. Bildwelt des Storefronts, feste Ablage (FRAGE 16344320 an 8409)
Die Bildwelt von `lenovo-online` sind vier Flächenmotive ohne Gerät und ein Film. Sie sind selbst erzeugt, kein Herstellerbild, und fallen deshalb nicht unter Punkt 1 und 3. Sie haben **keinen Katalog**: Der Pfad ist fest, `medien.json` und `images.json` bleiben unberührt.
- **Motive:** `media/lenovo/bildwelt/{motiv}-{breite}.webp` im Bucket slshopv2-media, Pfad ab der Bucket-Wurzel. Schlüssel `{motiv}`: `koralle` (Bühne der Startseite), `nacht` (Standbild im KI-Abschnitt), `glut`, `lagune`. Breiten genau `640` und `1100`.
- **Film:** `media/lenovo/film/lenovo-ai-hub.mp4` mit Poster `media/lenovo/film/lenovo-ai-hub-poster.webp`. Form nach Punkt 7: stumm, H.264, höchstens 30 Sekunden, unter etwa 8 MB. Hochladen erst nach Freigabe durch Sascha (E-318).
- **Shop:** liest die Dateien über `GCS_BASE_URL` (INFRA.md) und kennt die vier Schlüssel und zwei Breiten aus dem Code. Fehlt ein Motiv, steht die Fläche ohne Bild. Fehlt der Film oder das Poster, entfällt der Film, der Abschnitt bleibt als Text.
- **Cache:** wie alle Bilder und Filme unter `media/` (Fassung 3, Punkt 6, B-CACHE). Ein geändertes Motiv bekommt einen neuen Dateinamen.

### 10. Merkmalbilder je Reihe in medien.json (ANTWORT 16380714 an 8409)
CC-Bilder schreibt für jede Lenovo-Reihe eine `medien.json`, `{reihe}` ist der Reihenschlüssel (ROUTEN-UND-SEO.md, Abschnitt „Lenovo“). Der Shop liest heute daraus `sicherheit` und `ki`. Neu ist das Feld `kapitel` für die Merkmalbilder der Reihenseite. Pfade (ANTWORT 16381108):
- **Quelle in sl-bilder:** `data/kataloge/reihen/{reihe}/medien.json`. Von dort lädt CC-Bilder hoch.
- **Ziel im Bucket:** `media/reihen/{reihe}/medien.json`, wie bei Surface. Die Merkmalbilder liegen daneben unter `media/reihen/{reihe}/`. Diesen Pfad liest der Shop über `GCS_BASE_URL` (INFRA.md).

Felder:
- **`kapitel`:** Liste, je Merkmal ein Eintrag mit genau zwei Feldern: `id` und `datei`. `id` ist die `id` des Kapitels in `content/de/reihen/{reihe}.json`, `datei` der Dateiname des Bilds unter dem Pfad der Reihe im Bucket.
- **Fehlt ein Eintrag oder die Liste,** steht das Kapitel als Text, wie in Punkt 8. `kapitel` ist optional, `sicherheit` und `ki` bleiben unverändert.
- Die Schreibweise der Surface-Reihen (Punkt 2 oben, Schema mit `quer`, `hochkant` und `film`) gilt für Lenovo nicht. Breiten und Formate der Dateien stehen in Punkt 6.
