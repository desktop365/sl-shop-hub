# Modelle (modelle.json)

Stand 28.11.2026, E-161, E-162 und mit den Reihenseiten E-217 (R1, 8152), E-238 (R1b, 8163), E-244 (R8, 8170) und E-254 (R13, 8183), `prozessoren` seit E-297 (08.12.2026, 8364), angebotene Prozessoren und „Passt für“ seit E-298 (08.12.2026, 8367), Surface RTX Spark Dev Box und Einstiegskarten seit E-328 (12.12.2026, 8443), Einzelkarte quer, Rückfall ohne Rate und Textpaare seit E-334 (13.12.2026, 8443), vier Kacheln der Geräteübersicht seit E-340 (16.12.2026, 8484), ab-Raten der Startseite ohne Vorgänger seit E-347 (17.12.2026, 8490). Erzeugt von der Preis-Pipeline aus einer
gepflegten Tabelle, liegt im Bucket neben products.json, jede Nacht neu geschrieben.

**Nur Surface (E-363).** surface.love liest nur `modelle.json`, und diese Datei enthält nur Surface. Die
Modelle des Storefronts `lenovo` stehen in `modelle-lenovo.json` (Abschnitt „Lenovo“).

## Begriffe
- **Reihe** heißt in den Verträgen nur noch die Reihe der Reihenseiten: ein
  Eintrag im Block `reihen`, heute `surface-pro`, `surface-laptop`,
  `surface-laptop-ultra` und `surface-rtx-spark-dev-box` (Abschnitt Reihen,
  E-254, E-328).
- **Modellreihe** heißt das Feld `reihe` am Modell in `items`, etwa
  `surface-pro-12-zoll`. Es ist feiner als die Reihe und bildet den ersten
  Teil des Modellschlüssels. Der Feldname bleibt `reihe`, er wird nicht
  umbenannt.
- **Familie** heißt `specs.family` in products.json (DATA-CONTRACT.md). Sie ist
  weder Reihe noch Modellreihe und dient vor allem der Zuordnung von Bildern
  (IMAGES.md).

## Drei Ebenen
1. **Modellreihe**, etwa Surface Pro, Surface Pro 12 Zoll, Surface Laptop
   Ultra. Für die Reihenseiten fasst der Block `reihen` sie gröber zu Reihen
   zusammen, siehe unten.
2. **Modell**, Modellreihe plus Größenklasse, Edition und Plattform. Jedes Modell hat
   eine eigene Produktseite und einen eigenen Konfigurator. Intel, Snapdragon und
   NVIDIA sind immer getrennte Modelle.
3. **Ausführung**, die einzelne MSKU in products.json mit `specs.model`.

## Modellschlüssel
`{reihe}-{edition}-{plattform}`.
- `reihe`, die Modellreihe: `surface-pro`, `surface-pro-12-zoll`,
  `surface-laptop`, `surface-laptop-13-zoll`, `surface-laptop-ultra`,
  `surface-rtx-spark-dev-box`. Neue
  Modellreihen nur über diesen Kontrakt. Dass `surface-pro`,
  `surface-laptop`, `surface-laptop-ultra` und `surface-rtx-spark-dev-box`
  hier auch als Modellreihe vorkommen, ist erlaubt: ein
  Modellschlüssel hat immer Edition und Plattform dahinter und gleicht deshalb
  nie einem Reihenschlüssel.
- `edition`: die Edition, wie Microsoft sie zählt, etwa `8` beim Surface Laptop
  13,8 und 15 Zoll (8. Edition), `2` beim Surface Pro 12 Zoll (2. Edition).
- `plattform`: `intel`, `snapdragon`, `nvidia`.

Beispiele: `surface-laptop-8-intel`, `surface-laptop-13-zoll-2-snapdragon`,
`surface-pro-12-zoll-2-snapdragon`, `surface-laptop-ultra-1-nvidia`,
`surface-rtx-spark-dev-box-1-nvidia` (E-328).

Der Modellschlüssel ist die Adresse der Modellseite: `/de/geraete/{schluessel}`.
Der Shop bildet ihn nie selbst, er liest ihn aus `specs.model`.

## Aufbau modelle.json
```
{ "meta": { "generated_at", "count" },
  "reihen": [ … siehe Abschnitt Reihen … ],
  "items": [
    { "key": "surface-laptop-8-intel",
      "reihe": "surface-laptop",
      "title": "Surface Laptop, 13,8 und 15 Zoll (8. Edition) | Intel",
      "title_short": "Surface Laptop 8 | Intel",
      "generation": "8",
      "platform": "intel",
      "sizes": [13.8, 15],
      "gruppe": "13-8-und-15-zoll",
      "neu": false,
      "vorgaenger": false,
      "reihenfolge": 20 } ] }
```

- `neu`: wahr, solange Microsoft das Modell als neu führt.
- `vorgaenger`: wahr, wenn es eine neuere Edition derselben Reihe und Plattform gibt.
  Vorgänger stehen im Shop unter „Weiterhin erhältlich“.
- `reihenfolge`: kleiner zuerst, innerhalb der Reihe.
- `gruppe` (E-244): optional, Schlüssel einer Gruppe aus `gruppen` der Reihe,
  in der das Modell steht. Nur für Reihen mit Gruppen, siehe Abschnitt Reihen.
- Ein Modell ohne gelistete Ausführung (`listed`) erscheint nicht.
- `prozessoren` (E-297): optional, die technischen Angaben je Prozessor des
  Modells, siehe unten.
- **Immer vorhanden (E-364):** Die Pipeline löscht `modelle.json` nie. Kann der Shop sie nicht lesen,
  behält er den zuletzt gelesenen Stand, und die Health wird sofort rot. Keine Reihen- oder Modellseite
  antwortet deshalb mit 301 oder 404 (ROUTEN-UND-SEO.md, Regel 4.7). Den Fall „noch kein Stand
  gelesen“ legt dieser Vertrag nicht fest (E-364).

## Prozessoren je Modell (E-297)
Jedes Modell in `items` bekommt eine Liste `prozessoren`. Der Shop zeigt damit
die Zeile in der Prozessorwahl und den Abschnitt „Prozessoren“ der Modellseite
(`brand/surface/bausteine-und-zustaende.md`). Die Daten liefert CC-Pricing mit
der Preis-Pipeline (8362).

```
"prozessoren": [
  { "cpu", "kerne", "threads", "takt_bis_ghz",
    "npu_tops", "npu_bis_zu", "ram_bis_gb" } ]
```

| Feld | Typ | Bedeutung |
|---|---|---|
| `cpu` | Text, Pflicht | Name des Prozessors, zeichengleich mit `specs.cpu` der Ausführungen in products.json (DATA-CONTRACT.md). Darüber ordnet der Shop zu |
| `kerne` | ganze Zahl | Zahl der Kerne |
| `threads` | ganze Zahl | Zahl der Threads |
| `takt_bis_ghz` | Zahl | höchster Takt in GHz |
| `npu_tops` | Zahl | Leistung der NPU in TOPS |
| `npu_bis_zu` | wahr oder falsch | wahr, wenn der Hersteller `npu_tops` nur als „bis zu“ angibt. Die Anzeige übernimmt das |
| `ram_bis_gb` | ganze Zahl | größter Arbeitsspeicher in GB, den das Surface-Modell mit diesem Prozessor laut Microsoft anbietet, nicht das Maximum des Prozessors |

- Alle Felder außer `cpu` sind optional. Was nicht belegt ist, fehlt als Feld,
  ohne Ersatzwert, ohne `null` und ohne Schätzung.
- Der Shop rechnet und ergänzt nichts.
- Quellen und Abrufdatum stehen nicht in `modelle.json`, sie bleiben im Repo
  der Pipeline.

### Angebotene Prozessoren (E-298)
- **Angeboten** ist ein Prozessor, wenn mindestens eine gelistete Ausführung
  (`listed`) des Modells ihn als `specs.cpu` trägt.
- **Spalten der Prozessortabelle sind nur die angebotenen Prozessoren.** Ein
  Eintrag in `prozessoren` oder im Datenblatt, den der Shop für das Modell
  nicht anbietet, erscheint nicht. Ein angebotener Prozessor ohne Eintrag in
  `prozessoren` bleibt eine Spalte, ohne Werte ohne Beleg.
- `prozessoren` darf mehr Prozessoren führen, als angeboten werden. Die
  Auswahl trifft der Shop, die Pipeline kürzt die Liste dafür nicht.
- **Einleitungssätze nennen keine anderen Prozessoren** und kündigen keine
  Auswahl an, die die Tabelle nicht zeigt. Das gilt für den Satz des
  Abschnitts (`prozessorenSatz` in `content/de/modelle/{schluessel}.json`).
  Weil sich das Angebot mit dem Katalog ändern kann, sind Sätze ohne Namen
  einzelner Prozessoren haltbarer.

### Zeile „Passt für“ (E-298)
Die Prozessortabelle hat eine Zeile „Passt für“ mit einem kurzen Text je
angebotenem Prozessor.

| Was | Festlegung |
|---|---|
| Feld | `passtFuer`, eigenes Feld in `content/de/modelle/{schluessel}.json` im Shop |
| Form | Objekt `passtFuer["<cpu>"]`, Schlüssel zeichengleich mit `specs.cpu` aus products.json wie in `prozessorZeilen`, Wert ist der Text |
| Länge | höchstens sechs Wörter je Text |
| Herkunft | CC-Marketing schreibt nur auf Grundlage der Herstellerangaben, nichts wird erfunden |

- **Zwei Felder für zwei Stellen:** `passtFuer` speist nur die Zeile „Passt
  für“ der Tabelle. `prozessorZeilen` bleibt der Satz an der Option im
  Konfigurator, ein reiner Text je Prozessor. Die Tabelle liest
  `prozessorZeilen` nicht, auch nicht als Ersatz.
- Der Text kommt aus `content/`, nie aus `modelle.json` und nie aus dem Code.
- Fehlt der Text bei einzelnen angebotenen Prozessoren, gilt dort dieselbe
  Regel wie bei fehlenden Werten. Fehlt er bei allen, entfällt die Zeile.
- „Passt für“ zählt nicht als belegter Wert: Ob es den Abschnitt
  „Prozessoren“ gibt, entscheiden allein die Werte aus `prozessoren`.
- Einträge für Prozessoren, die nicht angeboten werden, liest die Tabelle
  nicht.
- Der Text steht im HTML der ersten Antwort (E-223).

## Reihen (E-217)
Die Reihenseiten `/de/geraete/{reihe}` lesen den Block `reihen` in
`modelle.json`. Die Daten liefert CC-Pricing mit der Preis-Pipeline (R5, 8156)
aus derselben gepflegten Tabelle wie die Modelle.

```
"reihen": [
  { "key": "surface-pro",
    "titel": "Surface Pro",
    "reihenfolge": 10,
    "aktuell": ["surface-pro-12-zoll-2-snapdragon", "…"],
    "vorgaenger": ["…"],
    "rampenlicht": "surface-pro-12-zoll-2-snapdragon" },
  { "key": "surface-laptop",
    "titel": "Surface Laptop",
    "gruppen": [ { "key": "13-zoll", "titel": "13 Zoll" }, … ],
    … },
  { "key": "surface-laptop-ultra",
    "titel": "Surface Laptop Ultra",
    "aktuell": ["surface-laptop-ultra-1-nvidia"],
    "vorgaenger": [],
    "rampenlicht": "surface-laptop-ultra-1-nvidia",
    … } ]
```

- `key`: Reihenschlüssel und Adresse der Reihenseite, `/de/geraete/{key}`.
  Heute genau `surface-pro`, `surface-laptop`, `surface-laptop-ultra` und
  `surface-rtx-spark-dev-box` (ROUTEN-UND-SEO.md, Abschnitt 2, E-254, E-328).
  Neue Reihen nur über diesen Kontrakt.
- `titel`: Anzeigename der Reihe ohne Marke „Surface.Love“.
- `reihenfolge`: kleiner zuerst, etwa in der Geräteübersicht.
- `aktuell`: Liste der Modellschlüssel der aktuellen Modelle, in der
  Reihenfolge der Anzeige. Mindestens ein Eintrag.
- `vorgaenger`: Liste der Modellschlüssel, die die Seite unter „Weiterhin
  erhältlich“ zeigt. Darf leer sein.
- `rampenlicht`: genau ein Modellschlüssel aus `aktuell`, das Modell im
  Abschnitt Rampenlicht der Seite.
- `gruppen` (E-244): optional, die Gruppen der Modellwahl in der Reihenfolge
  der Anzeige. Je Gruppe `key` (Kleinbuchstaben, Ziffern, Bindestrich,
  eindeutig in der Reihe) und `titel`, der Name der Gruppe als Text, etwa
  „13 Zoll“. Fehlt das Feld oder ist es leer, hat die Reihe keine Gruppen und
  die Modellwahl steht wie bisher (Surface Pro).
- **Gruppe am Modell:** Hat eine Reihe Gruppen, trägt jedes Modell in
  `aktuell` ein Feld `gruppe` mit einem `key` aus `gruppen`. Die Pipeline
  prüft das vor dem Upload und lädt sonst nicht hoch. In der Gruppe stehen
  die Modelle in der Reihenfolge von `aktuell`. Eine Gruppe ohne gezeigtes
  Modell entfällt samt Überschrift. Bei Modellen in `vorgaenger` und in
  Reihen ohne Gruppen liest der Shop `gruppe` nicht.
- **Zuordnung:** Jedes Modell steht in höchstens einer Reihe, entweder in
  `aktuell` oder in `vorgaenger`. Surface Laptop 13 Zoll gehört zu
  `surface-laptop`, Surface Pro 12 Zoll zu `surface-pro`.
  **Einzige Ausnahme (E-254):** `surface-laptop-ultra-1-nvidia` steht in
  `aktuell` von `surface-laptop-ultra` und zugleich in `aktuell` von
  `surface-laptop`, dort als eigene Gruppe. Die Pipeline lässt genau diese
  doppelte Zuordnung zu und lehnt jede andere ab.
  Das Feld `reihe` eines Modells (Modellreihe) bleibt, wie es ist. Es ist
  feiner als der Reihenschlüssel und dient nur dem Modellschlüssel.
- **`umfasst` gehört nicht in `modelle.json`.** CC-Pricing darf die Reihe in
  der gepflegten Tabelle über die Modellreihen bilden, die sie umfasst.
  Ausgegeben werden nur `aktuell` und `vorgaenger`, der Shop liest nichts
  anderes.
- **Ein Reihenschlüssel ist nie zugleich ein Modellschlüssel,** und umgekehrt.
  Beide teilen sich das Segment `/de/geraete/`. Die Pipeline prüft das vor
  dem Upload und lädt sonst nicht hoch.
- Ein Modellschlüssel in `reihen`, den `items` nicht führt oder der keine
  gelistete Ausführung hat, wird übergangen. Hat eine Reihe dann kein
  aktuelles Modell mehr, leitet ihre Adresse dauerhaft mit 301 auf
  `/de/geraete` weiter, nicht 404, und fällt aus der Sitemap. So behält die
  Adresse, was sie sich erarbeitet hat (SL SEO 16177375, ROUTEN-UND-SEO.md,
  Abschnitt 8).
- **Die ab-Rate der Reihe wird ausgewählt, nicht gerechnet (E-099).** Der
  Shop nimmt je gelisteter Ausführung der Modelle in `aktuell` die beworbene
  ab-Rate nach PRICING.md, Abschnitt 6, also aus `rates.leasing` mit der
  beworbenen Laufzeit des Markts, nicht aus `rate_from`. Die kleinste davon
  zeigt er mit „ab“.
  **Vorgänger zählen nicht,** auch wenn ein Modell in `vorgaenger` günstiger
  ist. Kein Mittelwert, keine Rundung, keine eigene Rechnung. `reihen` trägt
  keine Rate.

### Reihe Surface Laptop Ultra (E-254)
- **Eine Reihe mit genau einem Modell.** `aktuell` trägt nur
  `surface-laptop-ultra-1-nvidia`, `rampenlicht` ist dasselbe Modell.
  `vorgaenger` ist leer, solange es keine ältere Edition gibt. Die Reihe hat
  keine `gruppen`. Die Daten liefert CC-Pricing (R14).
- **Reihenseite und Modellseite bleiben getrennt.** Die Reihenseite liegt
  unter `/de/geraete/surface-laptop-ultra`, die Modellseite mit Konfigurator
  bleibt unverändert unter `/de/geraete/surface-laptop-ultra-1-nvidia`.
  Konfiguriert wird nur auf der Modellseite.
- **Vorlage** ist die Reihenseite Surface Pro (Bauvorgabe R2 v2.2). Die
  Modellwahl steht ohne Gruppen. Hat sie genau eine Karte, gilt „Modellwahl
  mit genau einer Karte“ unten (E-334), mit einer Lizenzkarte bleibt es beim
  Raster.
- **ab-Rate** wie oben: die kleinste beworbene ab-Rate der gelisteten
  Ausführungen des einen Modells. Sie ist damit dieselbe wie auf der
  Modellseite.
- **Auf der Seite Surface Laptop bleibt die Gruppe Ultra** mit dem Modell
  und bekommt einen Verweis auf die neue Reihenseite, siehe Texte,
  `modellwahl.verweise`.
- **Live** geht die Reihenseite, sobald R14 (Daten) und R15 (Texte)
  gemergt und released sind, wie die Seite Surface Laptop, die mit einem
  gelisteten Modell und ihren Texten live ging (E-255, E-256, SL Shop
  Master V3 16182491 an 8183). Die Kacheln der Geräteübersicht kommen erst
  mit allen drei Reihenseiten (E-239, E-254). Neuer Titel und neue
  Beschreibung der Modellseite `surface-laptop-ultra-1-nvidia` gehen im
  selben Lauf live wie die Reihenseite, vorher ändert sich die Modellseite
  nicht (ROUTEN-UND-SEO.md, Abschnitt „Reihenseite Surface Laptop Ultra“).
  Bis dahin leitet die Adresse nach der Regel oben mit 301 auf
  `/de/geraete`, weil ihre Texte fehlen.

### Reihe Surface RTX Spark Dev Box (E-328)
- **Eigene Reihe mit genau einem Modell.** `key` `surface-rtx-spark-dev-box`,
  `titel` „Surface RTX Spark Dev Box“, `aktuell` trägt nur
  `surface-rtx-spark-dev-box-1-nvidia`, `rampenlicht` ist dasselbe Modell.
  `vorgaenger` ist leer, die Reihe hat keine `gruppen`.
- **Modellschlüssel** nach der Regel oben: Modellreihe
  `surface-rtx-spark-dev-box`, Edition `1` als erstes Gerät seiner Reihe wie
  beim Surface Laptop Ultra, Plattform `nvidia`. Reihen- und Modellschlüssel
  sind verschieden.
- **Keine Gruppe in einer anderen Reihe.** Die Ausnahme zur Zuordnung oben
  bleibt allein beim Surface Laptop Ultra, die anderen Reihen bekommen auch
  keinen `modellwahl.verweise` auf die Dev Box.
- **Ohne Display** ist `sizes` eine leere Liste. Der Shop zeigt keine Größe und
  keine Größenwahl (SPECS.md, Gerätetyp Desktop).
- **Eine Ausführung,** ein Artikel außerhalb des Lieferanten-Feeds
  (DATA-CONTRACT.md, PRICING.md, Abschnitt 8). Die Daten liefert CC-Pricing.
- **Ohne Rate** bleiben Reihe und Modell stehen. Es entfallen die Rate und die
  Sätze mit `{ab_rate}`, wie im Abschnitt „Texte der Reihenseite“, an den
  einzelnen Stellen nach „Rückfall ohne Rate“ unten.
- **Reihenseite und Modellseite bleiben getrennt,** konfiguriert wird nur auf
  der Modellseite. Vorlage ist die Reihenseite Surface Laptop Ultra. Die
  Modellwahl hat genau eine Karte und steht als Einzelkarte quer (E-334,
  unten).
- **Kapitel:** Die `id` der Kapitel kommen mit den Texten und werden dann hier
  festgelegt.
- **Live** geht die Reihenseite, sobald Daten und Texte gemergt und released
  sind. Bis dahin gilt die 301-Regel oben.

### Modellwahl mit genau einer Karte (E-334)
Gilt, wenn das Raster genau eine Karte hat: ein Modell, keine Lizenzkarte,
keine Gruppen. Die Karte steht dann als Einzelkarte quer. Kommt eine zweite
Karte dazu, gilt wieder das Raster.

| Breite | Form |
|---|---|
| ab 1024 | über zwei der drei Spalten, Bild 5 : 4 in Spalte 1, Text in Spalte 2, Abstand `--sf-space-6` |
| 768 bis 1023 | über beide Spalten, Bild links, Text rechts |
| unter 768 | gestapelt |

- Nur die Anordnung ändert sich. Die Folge im HTML bleibt: Bild, Titel,
  Etikett, Fakten, Fuß.
- Die Fakten stehen ohne die Zeile Display, wenn das Modell keines hat, ohne
  Ersatz.
- Im Fuß steht die Rate oder „Auf Anfrage“ (unten), darunter die Knöpfe.
- Maße in `brand/surface/bausteine-und-zustaende.md`, Reihenseite.

### Rückfall ohne Rate (E-334)
Regelfall ist die Seite mit Rate. Fehlt die Rate, fehlt das Element, ohne
Strich, Null, Platzhalter oder Platzhalterbetrag, was darunter steht, rückt
nach. Nur in Modellkarte und Kaufbox, wo die Rate die Kopfzeile eines Blocks
ist, steht an ihrer Stelle „Auf Anfrage“. Gilt für Reihen und Modelle der
Geräte, nicht für Zubehör.

| Stelle | Mit Rate | Ohne Rate |
|---|---|---|
| Einstiegskarte, `.sl-ek-rate` | wie die anderen Gerätekarten | Element fehlt. Ab 768 Breite hält das Raster die Zeile für die Nachbarkarte, der Link bleibt auf deren Linie |
| Hero der Reihe, `.sl-rh-rate` | wie bisher | Element fehlt. Die Box wird um Zeile und Abstand niedriger und bleibt unten verankert |
| Klebende Leiste, `.sl-rb-rate` | wie bisher | nur der Name |
| Modellkarte, `.sl-mk-rate` | Rate und Zeile zur Laufzeit | an derselben Stelle eine Zeile „Auf Anfrage“ in der Rolle `.price`, ohne zweite Zeile |
| Abschlussband, `.sl-rab` | Ratenzeile | nur Überschrift und Knopf |
| Kaufbox der Modellseite, `.sl-kauf-rate` | Zahl und Zeile | an derselben Stelle eine Zeile „Auf Anfrage“ in der Rolle `title`, keine große Zahl, kein großes „Auf Anfrage“ |

Ohne Rate gibt es keinen Product-Block (ROUTEN-UND-SEO.md).

### Sicherheit und KI ohne Medien (E-334)
- Hat keine Karte des Abschnitts ein Medium, steht er nicht als Bühne und nicht
  als Kachelreihe, sondern als Textpaare: `.sl-r9.sl-r9-paare`
  (`brand/surface/bausteine-und-zustaende.md`, Reihenseite).
- Hat nur ein Teil der Karten ein Medium, bleibt es bei den vorhandenen Formen
  mit `.ohne-medium`. Haben alle eines, gilt die Form der Reihenseite Surface
  Laptop Ultra.
- Eine H1 je Seite, der Abschnitt trägt eine H2, jede Karte eine H3, auch in
  der Textform. Die Texte stehen im HTML der ersten Antwort.

### Modellwahl, Etikett und Vergleich der Reihenseite (E-244)
- **Überschriften:** H2 aus `modellwahl.h2` der Texte. Mit Gruppen trägt
  jede Gruppe ihren `titel` als H3, jede Karte darin ist eine H4. Der Name
  der Gruppe steht als echter Text im HTML der ersten Antwort, nie als Bild
  und nie im Code (SL SEO 16181284).
- **Raster:** Die Gruppen stehen nebeneinander in einem Raster, die
  Überschriften in einer Zeile, die n-te Karte jeder Gruppe in derselben
  Zeile. Unter 768 Breite stehen die Gruppen untereinander, jede mit ihrer
  H3. Aufbau in `brand/surface/bausteine-und-zustaende.md`, Reihenseite.
- **Etikett „Copilot+ PC“:** Eine Modellkarte trägt es nur, wenn alle
  gelisteten Ausführungen (`listed`) des Modells `copilot_plus` tragen
  (DATA-CONTRACT.md). Trägt es nur ein Teil, steht an der Karte keines. Die
  Ausführung selbst trägt es weiter nach VARIANTEN.md. Gilt für jede
  Modellkarte. Für Reihenseite und Vergleich der Modellseite gilt „Copilot+
  bei gemischten Modellen“ unten (E-303, E-329).
- **Vergleich:** Die Spalten folgen der Reihenfolge der Gruppen, darin der
  Reihenfolge von `aktuell`. Eine Zeile entfällt, wenn kein Modell der
  Tabelle den Wert hat, bei Surface Laptop etwa 5G. Hat ihn nur ein Teil der
  Modelle, bleibt die Zeile, und für die übrigen steht nichts ohne Beleg
  (SPECS.md).
- **Copilot+ bei gemischten Modellen (E-303, E-329):** Was steht, hängt davon
  ab, wie viele der gelisteten Ausführungen (`listed`) des Modells
  `copilot_plus` tragen. Reihenseite und Modellseite zeigen das verschieden.
  - **Reihenseite,** eigene Zeile Copilot+:
    1. „ja“, wenn alle gelisteten Ausführungen `copilot_plus` tragen.
    2. „ab {ram} Arbeitsspeicher“, wenn nur einige es tragen. `{ram}` ist der
       kleinste Arbeitsspeicher unter ihnen.
    3. „nein“, wenn keine es trägt.
    Die Fußnote `copilot-ram` bleibt wie bisher.
  - **Modellseite,** Vergleich der Modelle der Reihe, Zelle Prozessor unter dem
    Prozessornamen:
    1. Das Abzeichen „Copilot+ PC“, wenn alle es tragen.
    2. Der Text „Copilot+ PC je nach Ausführung“ ohne Abzeichen, wenn nur
       einige es tragen.
    3. Nichts, wenn keine es trägt.
  Für beide gilt: Gezählt werden nur gelistete Ausführungen. Der Shop leitet
  den Fall aus `copilot_plus` in `products.json` ab. `modelle.json` bekommt
  dafür kein Feld, und die Daten bleiben, wie sie sind (Vertragsregel in
  DATA-CONTRACT.md: NPU 40 TOPS, 16 GB, 256 GB). Unverändert bleiben das
  Etikett der Modellkarte (Punkt „Etikett“ oben) und die Seite
  `/geraete/vergleich`.

## Texte der Reihenseite (content/de/reihen)
Die Texte stehen im Shop unter `content/de/reihen/{reihe}.json`, eine Datei je
Reihenschlüssel. CC-Marketing schreibt sie (R3, 8154), gegliedert nach dem
Konzept der Reihenseiten (P2, Abschnitt 4), seit E-238 nach der Bauvorgabe
v2.1 von Claude Design (R2, 8153). Titel und Beschreibung nach
ROUTEN-UND-SEO.md, Abschnitt 9.

```
{ "meta": { "titel": "…", "beschreibung": "…" },
  "hero": { "h1": "…", "erster_satz": "…", "rate_satz": "…",
            "sprung": { "id": "…", "text": "…" } },
  "leiste": { "name": "…" },
  "modellwahl": { "h2": "…", "satz": "…",
                  "lizenzkarte": { "seite": "…", "etikett": "…", "titel": "…",
                                   "zeile": "…", "satz": "…", "knopf": "…" },
                  "verweise": [ { "gruppe": "…", "reihe": "…", "text": "…" } ] },
  "kapitel_knopf": "…",
  "kapitel": [
    { "id": "…", "titel": "…", "satz": "…",
      "kennzahl": "…", "kennzahl_zeile": "…",
      "link": { "text": "…", "ziel": "/de/stories/…" } } ],
  "sicherheit": { "h2": "…", "karten": [ { "id": "…", "titel": "…", "satz": "…", "ziel": "…" } ] },
  "ki":         { "h2": "…", "karten": [ … wie sicherheit … ] },
  "service":    { "h2": "…", "karten": [ … wie sicherheit … ] },
  "rampenlicht": { "h2": "…", "satz": "…" },
  "tabelle":    { "h2": "…" },
  "zubehoer":   { "h2": "…", "satz": "…" },
  "andere":     { "h2": "…", "satz": "…" },
  "weiterhin":  { "h2": "…", "satz": "…" },
  "faq": [ { "frage": "…", "antwort": "…" } ],
  "abschluss": { "h2": "…", "zeile": "…", "knopf": "…" },
  "fussnoten": [ { "id": "…", "text": "…" } ] }
```

| Feld | Regel |
|---|---|
| `meta` | `titel` ohne Marke, höchstens 50 Zeichen, das Wichtigste in den ersten 45 (ROUTEN-UND-SEO.md, Abschnitt 9). `beschreibung` 120 bis 155 Zeichen. Keine Rate darin |
| `hero` | `h1` ist die einzige H1 der Seite. Zwei Felder statt des früheren `satz` (E-238): `erster_satz` steht unter der H1, genau ein Satz, ohne Rate. `rate_satz` steht im Band unter dem Hero, mit `{ab_rate}` und „netto im Monat“. Der Shop trennt nie selbst am ersten Punkt. `sprung` ist der Knopf zu einem Abschnitt der Seite, `id` ist die `id` dieses Abschnitts. `h1` steht als ein Element, am Handy bricht sie nur nach dem Namen der Reihe um (E-244, `bausteine-und-zustaende.md`, Reihenseite) |
| `leiste` | `name` steht in der klebenden Leiste unter dem Kopf, dem Band, links neben `rate_satz` aus `hero` |
| `kapitel_knopf` | Text des Knopfs in jeder Kapitelbox, etwa „Modell wählen“ (E-238). Ziel ist immer `#modelle`, es steht nicht im Text. Fehlt das Feld, steht in den Boxen kein Knopf |
| `modellwahl` | optional, „Modellwahl kurz“ (Konzept P2, Abschnitt 4, Nr. 2). `h2`, `satz` optional. Die Modellkarten kommen aus `aktuell` in `reihen` und aus `products.json`, nicht aus dem Text, die Gruppen aus `gruppen` in `reihen` |
| `modellwahl.lizenzkarte` | optional, Kartenart „Lizenz“ (E-244), eine Karte, die keine Modellkarte ist. `seite` ist der `slug` einer Seite aus `seiten` in `bausteine.json` (BAUSTEINE.md, Produktseiten), nie ein Pfad. Der Shop bildet daraus die Adresse nach ROUTEN-UND-SEO.md, Abschnitt 2. Fehlt die Seite in `seiten` oder ist `bausteine.json` nicht lesbar, entfällt die Karte, sie zeigt nie auf eine 404. `titel` ist die H4 und trägt den Link, der sich über die ganze Karte spannt. `knopf` führt zum selben Ziel, es bleibt bei zwei Links mit sichtbarem Text. `etikett`, `zeile` und `satz` sind optional. Keine Rate, kein Knopf „Konfigurieren“, keine Zahl im Text. Mit Gruppen steht die Karte als letzte in der letzten Gruppe, ohne Gruppen nach der letzten Modellkarte. Medium in IMAGES.md, Nachtrag Reihenseiten |
| `modellwahl.verweise` | optional, Verweis einer Gruppe auf eine eigene Reihenseite (E-254). Heute genau einer: auf der Seite `surface-laptop` die Gruppe Ultra auf `surface-laptop-ultra`. `gruppe` ist ein `key` aus `gruppen` dieser Reihe, `reihe` ein `key` aus `reihen`, nie ein Pfad. Der Shop bildet daraus `/de/geraete/{reihe}`. **Platz:** am Ende der Gruppe, nach ihren Modellkarten und vor einer Lizenzkarte, falls die Gruppe sie trägt. Ein Textlink mit sichtbarem `text`, kein Knopf, keine eigene Überschrift, keine Rate. Unter 768 Breite steht er unter der letzten Karte der Gruppe. **Wortlaut** schreibt CC-Marketing (R15, 8185), SL SEO prüft ihn. Fehlt die Gruppe, wird die Reihenseite nicht ausgeliefert oder leitet sie weiter, entfällt der Verweis (ROUTEN-UND-SEO.md, Regel 4.5). Ob der Platz am Bild so bleibt, entscheidet Claude Design mit Sascha (E-226) |
| `kapitel` | 4 bis 6 Einträge in der Reihenfolge der Anzeige. `id` ist ein kurzer Schlüssel aus Kleinbuchstaben und Bindestrich, eindeutig in der Datei, und verbindet das Kapitel mit seinen Medien (IMAGES.md, Nachtrag Reihenseiten). Die ids sind Sprungziele und je Reihe fest (E-244): `surface-pro` `leistung`, `display`, `zwei-in-eins`, `kamera`, `akku`, `surface-laptop` `leistung`, `display`, `tastatur`, `kamera`, `akku`, `surface-laptop-ultra` (E-254) `leistung`, `arbeitsspeicher`, `display`, `anschluesse`, `akku` (Vorschlag CC-Marketing 16182577 an 8185, übernommen vom SL Shop Master V3 16182606 an 8183). Beim Ultra bewusst ohne `kamera` und `tastatur`, Sicherheit und KI haben eigene Abschnitte. CC-Bilder liefert die Medien der Kapitel mit diesen ids (R16). Ändern nur über diesen Kontrakt. `kennzahl` und `kennzahl_zeile` sind optional und stehen nur zusammen. `link` ist optional, mit `text` und `ziel`: ein Pfad im Shop ohne Host, etwa eine Story, der nicht weiterleitet (ROUTEN-UND-SEO.md, Regel 4.5). Fehlt eines der beiden Felder, steht kein Link |
| `sicherheit`, `ki`, `service` | je `h2` und Karten mit `id`, `titel`, `satz`. `ziel` ist optional, ein interner Pfad ohne Host, der nicht weiterleitet (ROUTEN-UND-SEO.md, Regel 4.5) |
| `rampenlicht` | `h2` und `satz`. Das Modell kommt aus `rampenlicht` in `reihen` |
| `tabelle` | nur `h2`. Die Zeilen kommen aus den Daten (`modelle.json`, `specs.json`). Eine Zeile entfällt, wenn kein Modell der Tabelle den Wert hat (E-244, Abschnitt Reihen) |
| `zubehoer`, `andere` | je `h2` und `satz`. `andere` verweist auf die anderen Reihen, mit der Dev Box (E-328) sind es je Seite bis zu drei |
| `weiterhin` | optional, „Weiterhin erhältlich“ (Konzept P2, Abschnitt 4, Nr. 9). `h2`, `satz` optional. Die Karten kommen aus `vorgaenger` in `reihen` und aus `products.json`. Ist `vorgaenger` leer, steht der Abschnitt nicht auf der Seite |
| `faq` | 10 bis 15 Einträge mit `frage` und `antwort` (E-232). Jede Frage ist echt, die Antwort steht im ersten Satz, keine Frage doppelt eine Frage der Modellseiten |
| `abschluss` | optional, das Abschlussband in `surface-deep` (E-238), seit E-269 nach den Fußnoten und dem Slogan-Band, direkt vor dem Fuß. `h2` ist die Überschrift, `zeile` eine Zeile mit `{ab_rate}`, `knopf` der Text des Knopfs. Ziel ist immer `#modelle`. Fehlt der Block, steht kein Band |
| `fussnoten` | `id` und `text`. Verweise im Text auf eine Fußnote wie in `content/de/modelle/` |

- **Raten nur als Platzhalter `{ab_rate}`.** Der Shop setzt die ab-Rate der
  Reihe aus dem Abschnitt Reihen ein. Nie eine Zahl im Text (E-099). Fehlt
  die Rate, lässt der Shop den Satz mit dem Platzhalter weg.
- **Was der Shop einsetzt:** nur den Betrag mit Euro-Zeichen, im deutschen
  Format mit zwei Nachkommastellen und geschütztem Leerzeichen vor dem €,
  etwa „12,34 €“ (Beispiel erfunden). „ab“ und „netto im Monat“ stehen im
  Text um den Platzhalter, nicht im eingesetzten Wert.
- **Ohne Rate:** Fehlt die Rate, steht im Band nur `name` und im
  Abschlussband nur `h2` und Knopf.
- **Im HTML der ersten Antwort (SL SEO 16177375):** `erster_satz` unter der
  H1 und `rate_satz` im Band, mit eingesetzter Rate, stehen als echter Text
  im HTML, das der Server zuerst ausliefert. Nie per Skript nachgeladen oder
  erst im Browser eingesetzt.
- **`hero.satz` aus R1 entfällt.** CC-Marketing stellt die Texte mit R3 auf
  `erster_satz` und `rate_satz` um, bevor der Shop die Reihenseite baut
  (E-238, Reihenfolge der Merges). Der Shop liest `hero.satz` nicht.
- Fehlt ein optionaler Abschnitt, steht er nicht auf der Seite. Pflicht sind
  `meta`, `hero`, `kapitel` und `faq`. Fehlt die Datei, leitet die
  Reihenseite wie eine Reihe ohne aktuelles Modell mit 301 auf `/de/geraete`
  weiter und fällt aus der Sitemap (SL SEO 16177375).
- Microsoft-Namen nach IMAGES.md, Punkt 2. Keine Preise von Microsoft, keine
  Firmen- oder Lieferantennamen.

## Kacheln der Geräteübersicht (E-244, E-254, E-340)
Über „Alle Modelle“ auf `/de/geraete` stehen vier Kacheln als Einstieg: Surface
Pro, Surface Laptop, Surface Laptop Ultra und als vierte die Reihe
`surface-rtx-spark-dev-box` (E-340). Fehlt die Dev Box im Katalog, stehen die
drei Surface-Kacheln. Die Texte stehen in `content/de/devices.json`,
CC-Marketing schreibt sie (R10, 8172, vierte Kachel 8484).

**E-254 ändert E-244:** Die dritte Kachel, Surface Laptop Ultra, zeigt auf
die neue Reihenseite `/de/geraete/surface-laptop-ultra` statt auf die
Modellseite. Sie trägt deshalb `reihe` statt `modell`. Ihre `id` bleibt
`surface-laptop-ultra`, das Bild aus `kacheln.json` bleibt gültig.

```
"kacheln": {
  "liste": [ { "id": "surface-pro", "reihe": "surface-pro", "name": "…",
               "rate_satz": "…", "kurz": "…" },
             { "id": "surface-laptop", "reihe": "surface-laptop", … },
             { "id": "surface-laptop-ultra", "reihe": "surface-laptop-ultra",
               "name": "…", "rate_satz": "…", "kurz": "…" },
             { "id": "surface-rtx-spark-dev-box",
               "reihe": "surface-rtx-spark-dev-box",
               "name": "…", "rate_satz": "…", "kurz": "…" } ],
  "alle_modelle": "…" }
```

| Feld | Regel |
|---|---|
| `id` | Schlüssel der Kachel, verbindet sie mit ihrem Bild (IMAGES.md, Nachtrag Reihenseiten, Punkt 7) |
| `reihe` oder `modell` | genau eines. `reihe` ist ein `key` aus `reihen`, Ziel ist die Reihenseite. `modell` ist ein Modellschlüssel, Ziel ist die Modellseite. Alle vier Kacheln tragen `reihe`, auch Surface Laptop Ultra (seit E-254) und die Dev Box (E-340). Die frühere Festlegung „ein Modell und keine Reihe“ (SL SEO 16181284, E-244) ist damit abgelöst. `modell` bleibt im Schema für spätere Kacheln |
| `name` | Name der Reihe oder des Modells, H2 der Kachel und Linktext. Der Link sitzt in der H2 und spannt sich über die Kachel |
| `rate_satz` | Zeile unter dem Namen mit `{ab_rate}` und „netto im Monat“. Bei einer Reihe die ab-Rate der Reihe (Abschnitt Reihen), bei einem Modell die ab-Rate seiner Modellseite. Fehlt die Rate, entfällt die Zeile. Der Satz bricht nur nach dem Betrag um (`brand/surface/bausteine-und-zustaende.md`, Kacheln der Geräteübersicht) |
| `kurz` | optional, kurze Fassung des Linktexts. Bei vier Kacheln von 1024 bis 1279 Breite, bei drei Kacheln von 768 bis 1279 |
| `alle_modelle` | H2 über den Reitern und Karten der heutigen Übersicht |

- **Reihenfolge der Seite:** die H1 der Übersicht bleibt der erste Text,
  darunter die Kacheln in der Reihenfolge von `liste`, darunter
  `alle_modelle` als H2. Keine verborgene Überschrift über den Kacheln.
- **Wann sie stehen:** nur, wenn alle drei Reihenseiten ausgeliefert werden,
  also alle drei Reihen ein aktuelles Modell und ihre Texte haben (E-239,
  E-254). Sonst
  steht keine Kachel und `alle_modelle` entfällt mit. Fehlt das Ziel einer
  einzelnen Kachel, entfällt nur diese.
- Raten nur als Platzhalter, wie in den Texten der Reihenseite (E-099).
- **Die vierte Kachel ändert die Bedingung oben nicht (E-340).** Ob Kacheln
  stehen, entscheiden weiter allein die drei Surface-Reihenseiten, die Dev Box
  zählt dafür nicht. Fehlt die Dev Box im Katalog, entfällt nur ihre Kachel.
- **Linkzeile:** Auf der ungefilterten Übersicht führt die Kachel zur
  Reihenseite der Dev Box, die Linkzeile „Surface RTX Spark Dev Box ansehen“
  unter den Reitern entfällt. Ist der Reiter der Dev Box gewählt, bleibt die
  Zeile stehen.

### Vier Kacheln in den Breiten (E-340, Vorgabe Claude Design 16298557)

| Fenster | Kacheln | Abstand | Kachel breit | Bild | Name |
|---|---|---|---|---|---|
| ab 1280 | vier in einer Reihe | 16 | 278 | 278 × 185 | voll |
| 1024 bis 1279 | vier in einer Reihe | 16 | 220 bis 278 | 220 × 147 bei 1024 | `kurz`, wo vorhanden |
| 768 bis 1023 | zwei mal zwei | 32 | 328 bis 456 | 328 × 219 bei 768 | voll |
| unter 768 | untereinander, flach, Bild links | 16 | ganze Breite | 112 × 84 | voll, auch zweizeilig |

- **Baustein** bleibt `.sl-gk`, kein neues Token. Abstände aus `--sf-space-4`
  (16) und `--sf-space-6` (32).
- **Ab 1024** stehen Name und Rate 16 vom Kachelrand.
- **Ab 768** steht der Name in `--sf-text-h3`, 18 mit Gewicht 600, in allen
  Breiten gleich. Die große Stufe ab 1280 (32 mit Gewicht 300) gilt nur bei drei
  Kacheln.
- **Bricht ein Name um,** stehen die Namen der Reihe oben bündig und die Raten
  bleiben auf einer Linie, etwa mit `grid-template-rows: subgrid` über Bild,
  Name und Rate.
- **`sizes`** ist am Bild und am Vorladen der ersten Kachel gleich:
  `(min-width:1280px) 278px, (min-width:1024px) calc(25vw - 32px), (min-width:768px) calc(50vw - 48px), 112px`.
- **Bei drei Kacheln** gilt nichts aus diesem Abschnitt. Raster, Abstände,
  Namensgröße und `kurz` bleiben wie vor E-340.

## Einstiegskarten der Startseite (E-328)
- Die Startseite hat vier Einstiegskarten: Surface Pro, Surface Laptop,
  Surface Laptop Ultra und als vierte die Reihe `surface-rtx-spark-dev-box`.
  Sie ersetzt die Copilot-Karte.
- Die vierte Karte erscheint nur, wenn die Reihe ein Modell mit gelisteter
  Ausführung im Katalog hat. Sonst entfällt sie. Tausch und Katalogeintrag
  gehen deshalb im selben Release live.
- Ziel ist die Reihenseite `/de/geraete/surface-rtx-spark-dev-box`, nie eine
  Adresse, die weiterleitet (ROUTEN-UND-SEO.md, Regel 4.5).
- Ohne Rate steht die Karte ohne Rate (E-099).
- Textrolle der Rate am Handy und Trennstelle nach dem Betrag stehen in
  `brand/surface/bausteine-und-zustaende.md`, „Einstiegskarte: die Rate“ (8490).
- **Aussehen (E-334):** hell wie die drei Gerätekarten (`--surface-raised`),
  nicht dunkel, ohne Logo und ohne Etikett. Die Linkzeile darf zwei Zeilen
  haben. Ihren Wortlaut liefert CC-Marketing (8446).
- Das Bild ist der Freisteller in `einstieg` (IMAGES.md, Nachtrag
  Startseite).
- **Copilot bleibt** im KI-Band der Startseite und über die Copilot-Seite
  erreichbar.

### ab-Raten der Startseite, ohne Vorgänger (E-347)
Vorgänger ist ein Modell, das in `vorgaenger` einer Reihe steht oder am Modell
`vorgaenger: true` trägt. Keine ab-Rate der Startseite kommt von einem
Vorgänger, auch wenn er günstiger ist.

| Stelle | ab-Rate |
|---|---|
| Einstiegskarte, Reihenseite live | die ab-Rate der Reihe (Abschnitt Reihen), dieselbe Zahl wie auf der Reihenseite und in der Kachel der Geräteübersicht |
| Einstiegskarte, ohne Live-Reihe | die kleinste beworbene ab-Rate der Familie ohne Vorgänger |
| Ratenband, das große „ab“ oben | die kleinste beworbene ab-Rate über die aktuellen Modelle, ohne Vorgänger |
| Abschluss der Startseite | wie das Ratenband |

- **Live** ist eine Reihenseite, wenn sie ausgeliefert wird. Leitet ihre Adresse
  nach der Regel im Abschnitt Reihen mit 301 weiter, gilt „ohne Live-Reihe“.
- Die ab-Rate wird ausgewählt, nicht gerechnet, aus derselben Quelle wie die
  ab-Rate der Reihe (E-099, PRICING.md, Abschnitt 6).
- Die Einstiegskarten auf der 404 sind dieselben Karten und zeigen dieselbe
  ab-Rate.
- Bleibt ohne Vorgänger keine Rate übrig, gilt das wie eine fehlende Rate. Es
  wird nicht auf die Rate eines Vorgängers zurückgefallen.

## Lenovo (E-307, E-306, L03, 8409)
Stand 10.12.2026, Nachtrag 30.12.2026 (Reihen und Gruppen, AUFTRAG 16380630), Nachtrag 02.01.2027 (eigene Datei `modelle-lenovo.json`, E-363, 8525). Gilt für den Storefront `lenovo` (STOREFRONTS.md). Die Abschnitte oben beschreiben Surface
und bleiben unverändert. Wo dieser Abschnitt abweicht, gilt er für Lenovo. Er löst für Lenovo die Stufen
aus E-015 und die Stufen aus E-100 ab (E-307). Keine Logos, Motive, Herstellerfotos,
Bestands- oder Artikelzahlen und keine Preise (E-092). Ausnahme sind allein die PSREF-Datenblätter (E-323,
SPECS.md, Abschnitt „Lenovo“).

### Modellschlüssel
`{modellreihe}-{generation}-{plattform}`, derselbe Aufbau wie bei Surface, `edition` heißt hier
`generation`.
- `modellreihe`: die Reihe samt Größe oder Typ, so wie der Hersteller sie führt, etwa `thinkpad-t14`.
  Form nach ROUTEN-UND-SEO.md Regel 4.3.
- `generation`: die Generation, wie der Hersteller sie zählt, als Zeichenkette.
- `plattform`: `intel`, `amd`, `snapdragon`. Der Wert `amd` kommt für Lenovo neu dazu, `snapdragon` gilt wie
  bei Surface (Herstellername der Plattform). Weitere Plattformwerte kommen nur über diesen Kontrakt.

Beispiele: `thinkpad-t14-7-intel` und `thinkpad-t14-7-amd` sind zwei Modelle, jedes mit eigener Modellseite
und eigenem Konfigurator. Die Listung führt außerdem das ThinkPad T14s Gen 7 mit Snapdragon (drei MTM),
Schlüssel `thinkpad-t14s-7-snapdragon`.

Der Modellschlüssel ist wie bei Surface die Adresse der Modellseite, `/de/geraete/{schluessel}`. Der Shop
bildet ihn nie selbst. Ein Modellschlüssel ist nie zugleich ein Reihenschlüssel.

### Grafik der Workstations
Die Grafik der Workstations (etwa der ThinkPad-P-Reihe) ist **kein Plattformwert**. Sie ist ein Merkmal
der Ausführung, Feld `gpu` in `specs` (DATA-CONTRACT.md, Abschnitt „Lenovo“). Zwei Ausführungen mit
unterschiedlicher Grafik gehören zum selben Modell, wenn Reihe, Generation und Plattform gleich sind.

### Ausführung
Eine Ausführung ist ein Artikel mit seiner **MTM**, zehn Zeichen, dieselbe Zeichenfolge wie `hs_sku` in
HubSpot (HUBSPOT.md). Die MTM ist der Schlüssel der Ausführung im Konfigurator und in der Datenübergabe.

### Reihenseite und Vorgängermodelle
- Auf der Reihenseite steht die **aktuelle Generation vorn**.
- Ältere Generationen erscheinen nur, **solange Artikel lieferbar sind**, und tragen das Etikett
  „Vorgängermodell“. Das Feld dafür ist `vorgaenger` (Abschnitt „Aufbau modelle.json“).
- Ein Modell ohne gelistete lieferbare Ausführung erscheint nicht (Regel oben).

### Konfigurator (E-307, nach P1 und E-281)
- Filter in fester Folge, **jeder nur bei mehr als einem Wert**. Darunter die **Ausführungsliste** mit Rate
  und Verfügbarkeit je Artikel.
- Nichts springt, unpassende Werte stehen ausgegraut. Die Regeln von VARIANTEN.md gelten.
- Raten nur aus `products.json` (E-099).

### Reihen und Startseite (E-306, E-100)
- Die Startseite von `lenovo-online.de` zeigt **vier Leitreihen** und „Alle Reihen“: ThinkPad X1 und X,
  ThinkPad T, ThinkPad P, ThinkBook. Je Kachel die ab-Rate und die Modellzahl **aus den Daten**, nie
  geschätzt. Die Reihenfolge ist Kuration (E-015).
- Die Geräteseite bleibt nach E-100 **nach Reihen** gegliedert, ohne Typ-Ebene, höchstens drei Karten je
  Zeile und höchstens zwei Filter.
- E-306 löst E-100 nur für die Startseite ab.
- Die Reihen sind je Storefront getrennt. Ein Surface-Besucher sieht nie eine Lenovo-Reihe, ein
  Lenovo-Besucher nie eine Surface-Reihe (STOREFRONTS.md Abschnitt 5). Die Trennung ergibt sich aus der
  Datei (Abschnitt „Eigene Datei `modelle-lenovo.json`“), am Eintrag gibt es dafür kein Feld.

### Reihen und Gruppen (AUFTRAG 16380630, Grundgerüst 16375473 Abschnitt 3.1, 30.12.2026)
Eine Reihe ist wie bei Surface ein Eintrag im Block `reihen` (Abschnitt Reihen oben). Der Code kennt keine
einzelne Reihe: Eine neue Reihe ist nur Daten, Bilder und Texte. Für Lenovo gelten die Regeln des Abschnitts
Reihen mit diesen Festlegungen:
- **Zehn Reihen**, Reihenschlüssel und Adressen in ROUTEN-UND-SEO.md, Abschnitt 13. Ein Reihenschlüssel ist nie ein
  Modellschlüssel. Die Nummer der Tabelle ist `reihenfolge` (E-015).
- **Jede Reihe hat `gruppen`** mit `key` und `titel`, jedes Modell in `aktuell` trägt ein Feld `gruppe` mit einem
  `key` daraus (Abschnitt Reihen, „Gruppe am Modell“). `vorgaenger` hat keine Gruppe, die Modelle stehen dort
  unter „Weiterhin erhältlich“. Der `titel` einer Gruppe ist Text, nie ein Bild.
- **Vorgänger:** Eine ältere Generation ist Vorgänger, wenn es dasselbe Modell in neuerer Generation **und gleicher
  Plattform** gibt. Sie steht in `vorgaenger`, trägt am Modell `vorgaenger: true` und zählt nicht für die ab-Rate
  (E-347). Gibt es die neuere Generation nur auf einer anderen Plattform, ist die ältere kein Vorgänger.
- **`rampenlicht`:** genau ein Modell aus `aktuell`. Die Tabelle unten nennt es je Reihe als Vorschlag
  des Hubs, die Kuration (E-015) darf ein anderes wählen.
- **`leitreihen`:** unverändert die vier Reihen 1 bis 4 (E-306). Die übrigen sechs Reihen erscheinen nur unter
  „Alle Reihen“.
- **Ein Modell steht in genau einer Reihe.** Anders als bei Surface Laptop Ultra (E-254) gibt es für Lenovo keine
  Ausnahme. Die Pipeline lehnt jede doppelte Zuordnung ab.
- **Arbeitsnamen:** „2-in-1“, „Detachable“ und „Mit Grafikkarte“ sind Arbeitsnamen (E-355 Frage 3). `titel` ist
  Text aus den Daten, ein späterer Name ändert nur ihn.
- **Live** ist eine Reihe wie bei Surface: Sie steht in `reihen`, hat Texte (`reihen/{reihe}.json`) und mindestens
  ein gelistetes aktuelles Modell. Eine Reihe ohne Daten erscheint nicht (E-065), das gilt für die Kachel der Startseite wie der
  Geräteübersicht.
- **Zurückgestellt:** `thinkpad-t14s-7-snapdragon` bleibt in `zurueckgestellt` und steht in keiner Reihe.

Die Tabelle zeigt, was CC-Pricing in `modelle-tabelle.json` pflegt. Gruppen mit ihrem `key` stehen in Klammern,
Modelle in der Reihenfolge von `aktuell`. Die Zuordnung zu Gruppen mit Zollangabe folgt der Bildschirmgröße der
Modellreihe laut PSREF, CC-Pricing prüft sie beim Pflegen.

| Nr | Reihe (`key`) | Gruppen und aktuelle Modelle | Vorgänger | Rampenlicht |
|---|---|---|---|---|
| 1 | ThinkPad X1 und X (`thinkpad-x`) | je Modell eine Gruppe: ThinkPad X1 Carbon (`x1-carbon`) `thinkpad-x1-carbon-14-intel`; ThinkPad X13 (`x13`) `thinkpad-x13-7-intel`; ThinkPad X9 15p (`x9-15p`) `thinkpad-x9-15p-1-intel` | keine | `thinkpad-x1-carbon-14-intel` |
| 2 | ThinkPad T (`thinkpad-t`) | 14 Zoll (`14-zoll`): `thinkpad-t14-7-intel`, `thinkpad-t14-7-amd`, `thinkpad-t14s-7-intel`, `thinkpad-t14s-7-amd`; 16 Zoll (`16-zoll`): `thinkpad-t16-5-intel`, `thinkpad-t16-5-amd` | `thinkpad-t16-4-intel` | `thinkpad-t14-7-intel` |
| 3 | ThinkPad P (`thinkpad-p`) | 14 Zoll: `thinkpad-p14s-7-amd`, `thinkpad-p14s-7-intel`; 16 Zoll: `thinkpad-p1-9-intel`, `thinkpad-p16-3-intel`, `thinkpad-p16s-5-amd`, `thinkpad-p16s-5-intel` | `thinkpad-p1-8-intel` | `thinkpad-p1-9-intel` |
| 4 | ThinkBook (`thinkbook`) | 14 Zoll: `thinkbook-14-10-intel`, `thinkbook-14-9-amd`, `thinkbook-14x-1-intel`; 16 Zoll: `thinkbook-16-10-intel`, `thinkbook-16-9-amd` | `thinkbook-14-9-intel`, `thinkbook-16-9-intel` | `thinkbook-14-10-intel` |
| 5 | ThinkPad L (`thinkpad-l`) | 13 Zoll (`13-zoll`): `thinkpad-l13-6-intel`; 14 Zoll: `thinkpad-l14-7-amd`, `thinkpad-l14-7-intel`; 16 Zoll: `thinkpad-l16-3-amd`, `thinkpad-l16-3-intel` | keine | `thinkpad-l14-7-intel` |
| 6 | ThinkPad E (`thinkpad-e`) | 14 Zoll: `thinkpad-e14-8-amd`, `thinkpad-e14-8-intel`; 16 Zoll: `thinkpad-e16-4-amd`, `thinkpad-e16-4-intel` | `thinkpad-e14-7-intel` | `thinkpad-e14-8-intel` |
| 7 | 2-in-1 (`2-in-1`) | ThinkPad (`thinkpad`): `thinkpad-x1-2-in-1-11-intel`, `thinkpad-t14s-2-in-1-2-intel`, `thinkpad-l13-2-in-1-6-intel`; ThinkBook (`thinkbook`): `thinkbook-14-2-in-1-6-intel`, `thinkbook-plus-autotwist-7-intel` | `thinkpad-x1-2-in-1-10-intel` | `thinkpad-x1-2-in-1-11-intel` |
| 8 | Detachable (`detachable`) | eine Gruppe, ThinkPad (`thinkpad`): `thinkpad-x13-detachable-1-intel` | keine | `thinkpad-x13-detachable-1-intel` |
| 9 | Mit Grafikkarte (`mit-grafikkarte`) | ThinkPad (`thinkpad`): `thinkpad-t1g-9-intel`, `thinkpad-t16g-3-intel`; ThinkBook (`thinkbook`): `thinkbook-16p-6-intel` | keine | `thinkpad-t1g-9-intel` |
| 10 | Lenovo V (`lenovo-v`) | 15 Zoll (`15-zoll`): `lenovo-v15-7-intel`, `lenovo-v15-6-amd`; 17 Zoll (`17-zoll`): `lenovo-v17-7-intel` | keine | `lenovo-v15-7-intel` |

- **Modellstand** nach E-316, nur Windows 11 Pro. Die Tabelle nennt keine Maschinentypen und keine Zahlen. Die MTM je
  Ausführung kommen aus den Daten (Abschnitt Ausführung).
- **`reihenfolge`** zählt in der Lenovo-Datei nach der Nummer der Tabelle von 1 bis 10, ohne den Versatz ab 1000
  (E-363).
- **Die Modellschlüssel der Reihen 1 und 2** gleichen denen von `data/kuration/lenovo.json` im Shop. Die übrigen
  folgen der Form `{modellreihe}-{generation}-{plattform}` (Abschnitt Modellschlüssel) und sind gesetzt, sobald
  CC-Pricing sie mit L04 (8401, L22 8456) pflegt. Stimmt ein Schlüssel nach den PSREF-Daten nicht, ändert CC-Pricing
  ihn per FRAGE an CC-Hub vor dem Upload, danach gilt Regel 4.1.
- **Modellreihen der 2-in-1-Geräte:** `thinkpad-x1-2-in-1`, `thinkpad-t14s-2-in-1` und `thinkpad-l13-2-in-1`
  sind eigene Modellreihen und stehen deshalb in `2-in-1`, nicht in `thinkpad-x`, `thinkpad-t` oder `thinkpad-l`.

### Kuration (E-352, L13 8402, Nachtrag 18.12.2026)
Die Lenovo-Kuration kommt wie bei Surface aus `data/modelle-tabelle.json` der Preis-Pipeline
(`surface-love-pricing`), CC-Pricing pflegt sie mit L04 (8401). Die Datei `data/kuration/lenovo.json` im Shop
ist nur der Arbeitsstand bis dahin und **gilt nur als Übergang bis L04, danach entfällt sie**. Liegt `reihen` für
`lenovo` in `modelle-lenovo.json` noch nicht vor, gilt `data/kuration/lenovo.json`, sobald es sie liefert, nur noch
`modelle-lenovo.json` (E-363). Neben `items` und `reihen` gibt es zwei Felder:
- `zurueckgestellt`: Liste von Modellschlüsseln, die noch nicht gezeigt werden. Ein solches Modell steht in
  keiner Liste `aktuell` oder `vorgaenger` und erscheint auf keiner Seite.
- `leitreihen`: die Leitreihen der Startseite (E-306) in der Reihenfolge der Kacheln, je Eintrag `key`
  (Reihenschlüssel, ROUTEN-UND-SEO.md Abschnitt „Lenovo“), `titel` und `reihenfolge`. Optional ist `start`: das Modell, dessen Karte die Bühne der Startseite zeigt
  (Modellschlüssel aus `aktuell` dieser Reihe). Fehlt `start`, gilt `rampenlicht` der Reihe. Für `thinkpad-t` ist
  `start` heute `thinkpad-t14-7-intel`.

### Eigene Datei `modelle-lenovo.json` (E-363, 8525, 02.01.2027)
Die Modelle und Reihen des Storefronts `lenovo` stehen **nicht** in `modelle.json`, sondern in einer eigenen
Datei im Bucket neben ihr.
- **Name und Ort:** `modelle-lenovo.json`, im Bucket neben `modelle.json` und `products.json`, in jedem Lauf
  der Preis-Pipeline neu geschrieben, also alle 20 Minuten (AUFTRAG 16416067).
- **Aufbau:** wie `modelle.json` (`meta`, `reihen`, `items`, Abschnitt „Aufbau modelle.json“ und „Reihen“),
  dazu die Felder `zurueckgestellt` und `leitreihen` (Abschnitt Kuration). Alle Regeln dieses Abschnitts
  „Lenovo“ gelten für die Einträge.
- **Der Storefront ergibt sich aus der Datei.** Es gibt kein Feld am Eintrag, weder an Modell noch an Reihe.
  Der Shop liest für `lenovo` nur `modelle-lenovo.json`, für `surface` nur `modelle.json`.
- **`reihenfolge`** zählt von 1 bis 10 nach der Tabelle oben, ohne den Versatz ab 1000.
- **Eigenes Tor:** Fällt die Prüfung der Lenovo-Daten durch, wird nur `modelle-lenovo.json` nicht
  geschrieben. `modelle.json`, `products.json` und der Lauf für Surface sind davon nicht betroffen
  (DATA-CONTRACT.md, Abschnitt „Lenovo“).
- **Immer vorhanden (E-364):** Die Pipeline löscht `modelle-lenovo.json` nie. Kann der Shop sie nicht
  lesen, behält er den zuletzt gelesenen Stand. Keine Reihen- oder Modellseite antwortet deshalb mit 301
  oder 404 (ROUTEN-UND-SEO.md, Abschnitt 13). Den Fall „noch kein Stand gelesen“ legt dieser Vertrag nicht
  fest (E-364).
- **Health:** Die Seitenprüfung liest für `lenovo` aus `modelle-lenovo.json`. Ist die Datei nicht lesbar,
  wird die Seitenprüfung für `lenovo` sofort rot, mit dem bekannten Hinweis, auch wenn der Shop den
  zuletzt gelesenen Stand zeigt. Für `surface` gilt dasselbe mit `modelle.json`.
- **Nicht Teil dieses Vertrags:** Daten, Code und Reihentexte.

### Spezifikationen
Die Spezifikationen je MTM kommen aus der Spezifikationsdatenbank des Herstellers (PSREF) in der
Pipeline, nie aus dem Feedtitel (SPECS.md, Abschnitt „Lenovo“).

## Nicht in modelle.json
Keine Texte außer `title`, `title_short` und `titel` in `reihen` und in `gruppen`. Einleitung, Prozessor-Hinweis,
Kapitel, Vorteile, FAQ und Fußnoten pflegt der Shop unter content/de/modelle/.
Keine Preise, keine Raten, keine Firmen- oder Lieferantennamen.
