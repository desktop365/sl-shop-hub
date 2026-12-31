# Datenblatt und Funktionen (specs.json)

Stand 24.11.2026, F-46 und F-49 (Story C5 und C9), angepasst an E-161. Erzeugt von der Preis-Pipeline,
liegt im Bucket neben products.json, jede Nacht neu geschrieben.

## Zweck
Die Modellseite zeigt ein Datenblatt und eine Liste der
Funktionen als Ausklapper. Die Werte der gewählten Ausführung (Prozessor,
Arbeitsspeicher, Speicher, Farbe) kommen aus `specs` in products.json, alles, was
für das Modell gilt, aus specs.json.

## Schlüssel
Der Modellschlüssel nach MODELLE.md, etwa `surface-laptop-8-intel`. Werte, die je
Größe abweichen, stehen je Größe getrennt (siehe Aufbau).

## Aufbau
```
{ "meta": { "generated_at", "count" },
  "models": {
    "<schluessel>": {
      "datenblatt": [
        { "gruppe": "Display", "zeilen": [
          { "name": "Auflösung", "werte": { "13.8": "2304 x 1536 (201 PPI)", "15": "3270 x 2180 (262 PPI)" } },
          { "name": "Bildwiederholrate", "wert": "bis 120 Hz" } ] }
      ],
      "funktionen": [
        { "titel": "…", "text": "…" }
      ]
    }
  } }
```

- `datenblatt`: Gruppen in dieser Reihenfolge: Prozessor, NPU, Grafik, Arbeitsspeicher
  und Speicher, Display, Größe und Gewicht, Akku, Sicherheit, Kameras, Audio,
  Stromversorgung, Netzwerk und Anschlüsse, Software, Barrierefreiheit,
  Nachhaltigkeit, Wartung, Gehäuse und Farben, Sensoren, Lieferumfang, Garantie.
  Eine Gruppe ohne gesicherten Wert fehlt.
- Eine Zeile hat entweder `wert` (gilt für alle Größen des Modells) oder `werte`
  (Größe als Schlüssel, wie `size_inch`, als Zeichenkette).
- `wert` und jeder Eintrag in `werte` ist fertiger Anzeigetext auf Deutsch mit Einheit, deutsches Zahlenformat.
- `funktionen`: drei bis acht Einträge, Titel kurz, Text ein bis drei Sätze.

## Regeln
- Alle Texte in eigenen Worten, nie die Formulierung des Herstellers oder eines
  Händlers (Master 06.10.2026). Werte sind Fakten und dürfen übernommen werden.
- Nur gesicherte Werte. Was die Quellen nicht eindeutig belegen, fehlt.
- Keine Preise, keine Raten, keine Firmen- oder Lieferantennamen, keine Quellpfade.
- Fehlt specs.json oder der Schlüssel, blendet der Shop Datenblatt und Funktionen aus.

## Gerätetyp Desktop (E-328, 8443)
Ein Desktop ist ein Gerät ohne eingebautes Display, ohne Akku und ohne eigene Eingabegeräte. Heute gehört
genau ein Modell dazu, `surface-rtx-spark-dev-box-1-nvidia`. Der Typ ist eine Regel dieses Kontrakts, kein
Feld in `specs.json`. Quelle der Werte ist die Spezifikation des Herstellers.

- **Es entfallen** die Gruppen Display und Akku sowie alle Zeilen zu Tastatur, Touchpad und Stift.
- **Es entfallen zusätzlich** (E-339) Frontkamera, IR-Kamera, Rückkamera, Kameraeffekte, Mikrofone,
  Lautsprecher und Sensoren. Bluetooth-Audio bleibt, das Gerät hat Bluetooth. Grund: Das Gerät hat keinen
  Bildschirm, und Microsoft nennt Kamera, Mikrofone, Lautsprecher und Sensoren nicht. Ein ausdrücklicher
  Beleg „hat keine“ fehlt, es ist eine Entscheidung und kein Quellenbeleg.
- **Im Vergleich** steht bei allem, was entfällt, „entfällt“, nicht „keine Angabe“.
- **Es bleiben oder kommen dazu:** unter „Netzwerk und Anschlüsse“ die Anschlüsse und das Netzwerk, unter
  „Größe und Gewicht“ die Maße und das Gewicht, unter „Lieferumfang“ das Netzteil (E-339, nicht unter
  „Stromversorgung“).
- **Die Reihenfolge** der übrigen Gruppen bleibt wie im Abschnitt „Aufbau“. Auch hier fehlt eine Gruppe ohne
  gesicherten Wert.
- **Ohne Größen:** Jede Zeile hat `wert`, nie `werte`.
- **Lieferumfang:** nennt das Netzteil und sagt, dass Monitor und Tastatur nicht dabei sind.

## Lenovo (E-307, L03, 8409)
Stand 10.12.2026. Gilt für die Modelle des Storefronts `lenovo`. Alles oben gilt weiter.

- **Quelle je MTM.** Die Spezifikationen kommen je MTM aus der Spezifikationsdatenbank des Herstellers
  (PSREF), gelesen **in der Pipeline**, nie im Browser und **nie aus dem Feedtitel** des Lieferanten.
  Der Feedtitel dient höchstens der Zuordnung, nicht als Wertquelle.
- **Ebene.** Werte, die je Ausführung abweichen, stehen am Artikel in `specs` von `products.json`
  (DATA-CONTRACT.md, Abschnitt „Lenovo“), je MTM. Was für das ganze Modell gilt, steht in `specs.json` unter
  dem Modellschlüssel nach MODELLE.md, Abschnitt „Lenovo“.
- **Nur gesicherte Werte.** Was PSREF für die MTM nicht eindeutig belegt, fehlt. Es wird nicht aus dem
  Titel, aus einer Nachbar-MTM oder aus Erfahrung ergänzt.
- **Bei Widerspruch** zwischen PSREF und Feedtitel gilt PSREF. Der Lauf meldet den Widerspruch im Bericht
  der Pipeline, er korrigiert ihn nicht still.

### Quellen, Fakten und Texte (E-318, Nachtrag 11.12.2026)
- **Quellen:** die öffentlichen Seiten lenovo.com/de und psref.lenovo.com, gelesen in der Pipeline oder als
  Rohmaterial außerhalb von Repo und Shop. Ausgenommen sind Preise, Aktionen und Lieferzeiten (E-314).
- **Fakten und Werte 1:1.** Was eine Tatsache ist, wird wortgleich aus PSREF und lenovo.com/de übernommen:
  Prozessor, Arbeitsspeicher, Speicher, Display, Anschlüsse, Maße, Gewicht, Akku, Zertifizierungen als Text
  und andere Zahlen und Bezeichnungen. Nur gesicherte Werte (Regel oben).
- **Fließtexte in eigenen Worten (E-172).** Feature-Beschreibungen, Einleitungen und alle werblichen Texte
  stehen **nie wortgleich** im Shop. Sie schreibt CC-Marketing in `content/de/modelle/`. Die wortgleichen
  Rohtexte bleiben Quellenmaterial außerhalb von Repo und Shop.
- **`datenblatt` und `funktionen`:** Die Gruppen und die Reihenfolge von `datenblatt` bleiben wie im
  Abschnitt „Aufbau“ oben, auch für Lenovo. Die Werte darin sind die Fakten nach dem Punkt davor,
  `funktionen` sind Texte und folgen der Regel zu Fließtexten.
- **Nicht übernommen (Logos und Siegel aufgehoben durch E-359, Bewertungen bleiben ausgeschlossen)** werden Logos, Wortmarken, Siegel und Zertifizierungslogos als Bild, Bewertungen sowie
  Fragen und Antworten (E-318 Punkt 3).
- **Stand der Zusage (E-359, 27.12.2026):** Die schriftliche Bestätigung von Lenovo Deutschland liegt vor,
  Kundenbewertungen bleiben ausgeschlossen, alles Übrige steht in IMAGES.md, Nachtrag Lenovo, „Stand der
  Freigabe“. Die Hinweise zu E-318 Punkt 3 und 5 und E-326 hier sind aufgehoben und bleiben als Verlauf stehen.
  `indexable` bleibt `false` bis Gate G3 (ROUTEN-UND-SEO.md).
- **Stand der Zusage bis E-359 (aufgehoben):** mündlich, die schriftliche Bestätigung steht aus. Bis dahin geht nichts live und
  `indexable` bleibt `false` (E-305, Gates G0 und G3). Ausnahme nach E-326: Die Daten der Reihe ThinkPad T
  dürfen vor der Bestätigung für das Beweismodell ThinkPad T14 Gen 7 verwendet werden, solange `indexable`
  `false` ist und beta.lenovo-online.de hinter Passwort steht (IMAGES.md, Nachtrag Lenovo, Punkt 1).
- **Kennzeichnung im Shop:** Der Quellenhinweis zu den Produktangaben steht unter den technischen Daten
  (STOREFRONTS.md Abschnitt 7, Schlüssel `quelle`, E-324).

### PSREF-Datenblatt als Download (E-323)
Das PSREF-Datenblatt (PDF) eines Lenovo-Modells darf im Hub liegen und im Shop als Download „Datenblatt“ auf
der Modellseite stehen. **Das ist die einzige Ausnahme von E-092.** Logos, Wortmarken, Siegel, Herstellerfotos
und andere Motive bleiben draußen.

- **Feld:** `datenblatt_pdf` je Modellschlüssel in `specs.json` (Feld und Ablageort in DATA-CONTRACT.md,
  Abschnitt „Lenovo“). Der Wert ist der Dateiname, ohne Pfad. Fehlt das Feld, zeigt die Modellseite keinen
  Download.
- **Dateiname:** `{modellschluessel}-datenblatt.pdf`, der Modellschlüssel nach MODELLE.md, Abschnitt „Lenovo“,
  etwa `thinkpad-t14-7-amd-datenblatt.pdf`. Kleinbuchstaben, Ziffern und Bindestriche.
- **Ablage im Hub:** `datenblaetter/lenovo/`. Die Dateien selbst legt CC-Bilder oder CC-Hub nach der
  Lieferung des LO Shop Master ab (Quelle `source\lenovo\`), nie in dem PR, der diesen Vertrag ändert.
- **Hinweis, keine Bedingung:** Der Hub ist öffentlich, jeder kann die Dateien lesen und kopieren. Die Zusage
  ist mündlich, die schriftliche Bestätigung steht aus. Empfohlen ist, dass sie die Weitergabe der
  Datenblätter ausdrücklich nennt (E-323 Punkt 3). Ob Dateien schon vor der Bestätigung im Hub liegen,
  entscheidet der LO Shop Master mit der Lieferung (E-318 Punkt 5).
- **Anzeige:** Unter dem Download steht der Quellenhinweis (STOREFRONTS.md Abschnitt 7, Schlüssel `quelle`).
  Wie der Shop die Datei ausliefert, legt der Auftrag an CC-Shop fest.
