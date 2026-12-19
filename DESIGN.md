# Designsprache und Tokens

Stand 29.11.2026, nach E-098, E-144, E-200, E-220, E-224, E-237, E-238, E-269 und E-270. Surface.Love folgt dem Designsystem V2-2026, die Storefront surface.love dem Prototyp V18, gebaut nach dem Bauplan V18 Fassung 4. lenovo-online ist ein eigenes System und nicht Teil von Beta 1 (E-101).

Verbindlich für den Bau von surface.love ist das Paket `brand/surface/`:

| Datei | Inhalt |
|---|---|
| `tokens.css`, `tokens.json` | Rollen und Werte, aus `tokens.json` erzeugt, nicht von Hand ändern |
| `sf-bruecke.css` | Shop-Namen `--sf-*`, Bauwerte für Raster, Schrift, Bildformate, Ebenen und Bewegung (E-144), gesetzt über `data-sf="surface"` |
| `shop-basis.css` | Grundstile, Raster, Typografie und Kernbausteine nach dem Bauplan, nach `sf-bruecke.css` einbinden (E-144) |
| `fonts/` | Open Sans 300, 400, 600, 700, SIL OFL. Der Shop lädt nur 300, 400, 600 (K02) |
| `bausteine-und-zustaende.md` | Jeder Baustein mit Zuständen, Tokens, Handy, Desktop und Bewegung |
| `seitenliste.md`, `aenderungsliste.md`, `offene-punkte.md` | Seiten, Versionen, Nacharbeit |

Der Bauplan V18 Fassung 4 liegt mit Bausteintafel, UX-Profil und Referenz-Prototyp im privaten Shop-Repo unter `docs/design/v18/`. Rangfolge: dieser Vertrag und `brand/surface/`, dann das Logbuch am Board, dann der Bauplan, dann `bausteine-und-zustaende.md`, dann der Prototyp (E-144).

Der Prototyp liegt nicht im Hub, weil er Platzhalter-Kaufpreise enthält. Er wird im Shop übersetzt, nicht kopiert. Komponenten kennen nur `--sf-*`, die Optik kommt allein aus den Tokens, umgeschaltet über `data-sf` am Wurzelelement.

Nicht mehr maßgeblich für surface.love: `brand/DESIGN-V2.md`, `brand/tokens.css`, `brand/tokens.surface.css`, `brand/colors.md` und die älteren Prototypen unter `brand/`. Sie bleiben als Historie liegen.

## surface.love

### Farbe
- Fläche 60 Prozent `surface` und `surface-sand`, 30 Prozent Blau, 10 Prozent `marker`. Apricot ist der einzige warme Akzent.
- Zuerst die Rollen nutzen: `surface`, `heading`, `ink`, `accent-text`, `action`, `marker`. Die Reihen `blue-*`, `neutral-*`, `apricot-*` nur, wenn keine Rolle passt.
- Markenblau `blue-500` #00A3E0 (PANTONE 299 C) und Schwarz #000000 (PANTONE Black 6 C) sind verbindlich.
- Die Hauptaktion ist `action` (Apricot) mit Schrift `on-action`, nicht Blau.
- Blau als Text nur in `accent-text`, nie `brand` unter 24 px. Auf `surface-sand` wird daraus `accent-text-sand`.
- Auf `surface-brand` stehen nur Herz und Headlines ab 24 px in Weiß, das ist eine dokumentierte Ausnahme mit 2,87 : 1. Alles Kleinere steht dort in Schwarz (`on-brand`) oder wandert auf `surface-deep`.
- Raten und große Zahlen auf `surface-brand` stehen immer in Schwarz (`on-brand`, 7,31 : 1), ebenso der Titel im Fußband. `on-brand-display` (Weiß) gilt nicht für Raten (F12, E-145).
- `marker` nur auf `surface`, `surface-sand` und `surface-deep`. Einzige Ausnahme ist das Vorschaubild beim Teilen: Dort darf `marker` als Fläche eines Etiketts auf `surface-brand` stehen, mit Schrift in `ink` (E-224). Sonst nirgends.
- Status immer mit Wort, nie in Akzentfarbe: `success`, `warning`, `ink-subtle`.

### Schrift auf dunklem Grund (E-302)
Für jede Schrift auf `surface-deep`. Bauvorgabe G9-10 von Claude Design (8379), die Ratenzeile in Weiß hat Sascha am Bild gewählt.

| Schrift auf `surface-deep` (#124163) | Rolle | Kontrast |
|---|---|---|
| Überschrift, Titel, Kennzahl, Knopf, Link | `on-deep` (#FFFFFF) | 10,7 : 1 |
| Fließtext: Lead, Text 16/24, Klein 14/20, auch die Ratenzeile | `on-deep` (#FFFFFF) | 10,7 : 1 |
| Micro 12/16, Einheit und Beschriftung an einer Kennzahl, Zähler | `on-deep-muted` (#BDE2F0) | 7,8 : 1 |
| Fuß: Hinweiszeile, Links, Grundzeile, „Einwilligung ändern“ | `on-deep-muted` (#BDE2F0) | 7,8 : 1 |
| Dachzeile | `on-deep-accent` (#FECE91) | 7,4 : 1 |

1. Fließtext ist jeder Satz, den jemand lesen soll, von einer Zeile bis zum Absatz.
2. `on-deep-muted` trägt nie einen Absatz und steht nie auf Bild oder Film.
3. Auf dunklem Grund gibt es genau diese drei Schriftfarben. Keine Deckkraft, kein Mischwert, keine vierte Farbe.
4. Die Gewichte bleiben wie gebaut, mit einer Ausnahme: Die Einleitung im Band Leistungen der Startseite (`.sl-schutz-tx .lead`) steht ab 1024 Breite in Gewicht 400 (`--sf-w-body`) statt 300, in 16/24. Sonst wäre sie schwächer als der Kartentext darunter.

- Unter 1024 Breite steht der Text im Hero der Reihenseite auf dem Schleier über dem Bild. Auch dort gilt `on-deep`, für die Ratenzeile ebenso, gemessen 8,8 bis 11,4 : 1.
- Neue dunkle Bänder folgen der Rolle, ohne Rückfrage. Kein neues Token.

### Verläufe
- Es gelten nur die vier Verläufe aus den Tokens: `gradient-tiefe`, `gradient-himmel`, `gradient-lagune`, `gradient-glut`. Blau wird nie in Apricot, Koralle oder Violett überblendet.
- Über Fotos und Filmen liegt keine Markenfarbe. Steht Text darauf, wird nur in neutralem Schwarz abgedunkelt, mit `schatten-text`, `abdunklung-hoch` oder `abdunklung-fuss` (`ink` mit Deckkraft, E-225). Der Kontrast hängt damit am Bild: Abgenommen wird an der hellsten Stelle hinter jedem Text, mindestens 4,5 : 1.
- Die Kennzahl der Vollbild-Bühne ist weiß wie alle Schrift dort, die aktive Linie bleibt `marker` (E-225).
- **Stories-Magazin (E-291):** Im Titel der Übersicht `/de/stories` liegt hinter dem Logo zusätzlich ein Schleier von oben, `--sf-abdunklung-kopf` in neutralem Schwarz. Apricot steht dort zusätzlich als warme Pille für die Kategorie und als kurzer Strich in `marker` über den Rubriken. Beides gilt nur dort, die Regeln stehen in `bausteine-und-zustaende.md`, Abschnitt Stories-Magazin.
- **Ausnahme Reihenseite (E-238):** Auf den Reihenseiten `/de/geraete/{reihe}` steht der Text in Hero und Kapiteln ab 1024 Breite in einer Box auf `surface-deep` mit Schrift `on-deep`, darunter frei auf dem Schleier `--sf-schleier-reihe` (`surface-deep` mit 94 % Deckung, 96 px Auslauf). Die Sicherheit steht im Vollbild mit derselben Box und einem Knopf in `action`. Maße und Schriftstufen der Box in `sf-bruecke.css`, das Verhalten in `bausteine-und-zustaende.md`, Abschnitt Reihenseite. Sascha hat das am Bild gewählt, gemessen 10,7 : 1 in der Box und 8,8 bis 11,4 : 1 auf dem Schleier. Die Ausnahme gilt nur dort, die Startseite bleibt bei E-225.
- Bestand bis G10 (E-225): Hero, Kampagne, Mood und Use-Case-Karten der Startseite stehen noch auf einem Verlauf aus dem Token `schleier` (`blue-950`). Die Stopps stehen je Stelle in `bausteine-und-zustaende.md`, angenommen als Ausnahmen A1 bis A4 und B1 (E-099). Kontraste bei Filmen im Abnahmetest erneut prüfen.
- Kein Muster auf blauen Flächen. Fehlt ein Medium, steht `surface-raised` ohne Etikett (`.slot-leer`), keine gezeichnete Ersatz-Szene (B2, Bauplan 6.22).

### Schrift
- Jeder Text in Open Sans, selbst gehostet. Headlines in Light, Lesetext in Regular, Auszeichnung in SemiBold. Segoe wird nicht mehr verwendet.
- Stufen nur aus den Tokens: `--sf-text-display`, `-h1`, `-h2` fließend, alles andere fest über `--sf-fs-*` und `--sf-lh-*` (E-144). Die Vollbild-Bühne hat eigene Stufen `--sf-text-buehne-*`, fließend ab 1920 Breite (E-225). Die Box der Reihenseite hat feste Stufen `--sf-text-box-*` und `--sf-lh-box-*`, zwei Sätze für 1024 bis 1279 und ab 1280 Breite (E-238). Nur die Gewichte 300, 400, 600, nichts unter 12 px. Zahlen tabellarisch, Preise ohne Umbruch.

### Form und Raum
- Flächen, Bänder, Karten und Bilder sind eckig (`radius-none`). Rund sind nur Bedienelemente (`radius-s`, 4 px) sowie Chips und Preisplaketten (`radius-pill`).
- Keine Schatten außer `focus-ring`. Tiefe entsteht durch Weiß, Sand und Blau. Ausnahme ist Text frei auf Bild und Film: Dort gelten `schatten-text` und `schatten-schrift`, dazu ein weicher Schatten in neutralem Schwarz unter der Linie des Fortschritts der Bühne (E-225). Sonst nirgends.
- Abstände aus dem 4-px-Raster. Klickziele mindestens 44 px.

### Flächen stoßen aneinander (E-270)
Sascha hat das am Bild gewählt, Fassung A „bündig“ der Bauvorgabe Flächenübergänge Startseite v1 von Claude Design. Die Regel gilt für jede Seite.

1. **Fläche** ist alles, was in voller Breite Farbe trägt: `surface-brand`, `surface-sand`, `surface-deep`, ein randloses Bild oder ein randloser Film.
2. **Fläche auf Fläche:** Folgt eine Fläche auf eine Fläche, stoßen beide aneinander. Der Abstand ist 0, es steht kein Weiß dazwischen.
3. **Abstand gehört zu Weiß:** `--sf-sect` und `--sf-sect-tight` stehen zwischen Weiß und Weiß und zwischen einer Fläche und weißem Inhalt, sonst nirgends.
4. **Medium an einer Fläche:** Ein Bild oder Film, das an eine Fläche grenzt, ist randlos, auf jeder Breite.

- Ein Abschnitt, der oben an eine Fläche anschließt, sagt das selbst mit der Klasse `sl-an-flaeche`. Die Regel hängt nicht an der Reihenfolge im HTML. Steht eine Fläche vor einer Fläche, trägt die obere keinen Abstand nach unten.
- `sl-an-flaeche` setzt nur Abstand. Sie verbirgt nichts und ändert weder Text, Überschriften, Medien noch die Reihenfolge im HTML.
- Kein neues Token, kein neuer Baustein. Die Regel steht in `bausteine-und-zustaende.md`, Abschnitt Seitenraster, der Stil in `shop-basis.css`.

### Seitenende (E-269)
Jede Seite endet in derselben Reihenfolge, ruhig von hell nach dunkel. Sascha hat das am Bild gewählt, Fassung E „Treppe“ der Bauvorgabe W9 v1 von Claude Design (8194).

1. Inhalt der Seite auf `surface`.
2. Fußnoten, wenn die Seite welche hat. Sie gehören zum Inhalt, stehen auf `surface` und zeigen ihre Nummern.
3. Das Slogan-Band `.ftr-band` auf `surface-brand`.
4. Das dunkle Stück der Seite, wenn sie eines hat: Abschlussband der Startseite, Rampenlicht der Reihenseite oder klebende Ratenleiste des Konfigurators.
5. Der Fuß `.ftr` auf `surface-deep`.

- Das Slogan-Band steht immer direkt vor dem ersten dunklen Stück. Hat die Seite keines, steht es direkt vor dem Fuß. Zwischen dunklem Stück und Fuß wechselt die Fläche nicht.
- Im Story-Artikel steht der Abschluss in `surface-sand` vor dem Slogan-Band. Alle übrigen Seiten, auch die Bestellstrecke am Handy, folgen der Modellseite: Inhalt, Fußnoten, Slogan-Band, Fuß.
- **Ausnahme:** Die Fehlerseiten 404 und Störung behalten ihr Seitenende, wie es ist (E-269).
- **Fuß auf `surface-deep`:** Claim „work love balance“, Spaltentitel, Telefon und E-Mail in `on-deep`. Hinweiszeile unter dem Claim, Links der Spalten und Grundzeile in `on-deep-muted`, Links beim Überfahren in `on-deep`. Fokus unverändert mit `focus-ring`. Gemessen von Claude Design: Claim, Telefon und E-Mail 10,7 : 1, Links und Grundzeile 7,8 : 1.
- **Slogan-Band:** Titel und Satz in `on-brand`, Herz in `on-brand-display`. Der Text beginnt links, das Herz steht rechts (Abschnitt Logo).
- **Fußnoten:** im ersten HTML, auf derselben Seite, mit Ankern und Rücksprüngen. Im Abschlussband stehen keine Fußnotenzeichen, die Liste steht davor.
- Kein neues Token, kein neuer Baustein. Maße, Zustände und Reihenfolge im HTML stehen in `bausteine-und-zustaende.md`, Abschnitt Seitenende, die Stile in `shop-basis.css`.

### Einwilligungsleiste (E-276)
Beim ersten Besuch fragt eine schmale Leiste am unteren Rand, ob der Shop den Besuch auswerten darf (E-273, `contracts/TRACKING.md`). Sascha hat am Bild gewählt, Bauvorgabe Einwilligungsleiste v2 von Claude Design (8226):

1. **Fassung C, Dunkelblau:** Fläche `surface-deep`, Schrift `on-deep`, oben die feine Linie wie im Fuß. Nicht gewählt sind Weiß und Sand.
2. **Kein Sprunglink** „Zur Einwilligung“. Die Leiste steht deshalb im HTML direkt nach `main` und vor dem Fuß.
3. **Enge Fenster, Fassung B:** Solange die Leiste offen ist, klebt die Leiste der Seite unter 768 Breite nicht, ab 768 Breite nur in Fenstern unter 540 Höhe nicht. Nach der Wahl klebt sie wieder.

- Ein Satz mit Link zur Datenschutzerklärung, zwei gleiche Knöpfe „Ablehnen“ und „Zustimmen“, kein Schließen-Kreuz, kein Dialog, keine Abdunklung. Die Leiste liegt über der Seite und schiebt nichts.
- Leisten der Seite, die unten kleben oder fest stehen, stehen auf ihr. Das Seitenende bekommt ihre Höhe als Luft, damit Impressum und Datenschutz frei bleiben. „Einwilligung ändern“ im Fuß öffnet sie wieder.
- Keine Bewegung, kein neues Token. Die Höhe der offenen Leiste ist ein Laufzeitwert, `--sl-ew-h`, kein Token.
- Aufbau, Maße, Zustände, Tastatur, Trefferflächen und das Zusammenspiel mit den Leisten stehen in `bausteine-und-zustaende.md`, Abschnitt Einwilligungsleiste, die Stile in `shop-basis.css`.
- Für lenovo-online ist die Leiste nicht entworfen.

### Logo
- Das Logo ist nur das Herz, zusammen mit dem Claim „work love balance“. Die Wortmarke Surface mit Herz wird nirgends mehr verwendet, der Markenname steht als Text „Surface.Love“.
- Das Herz nicht nachzeichnen, verzerren, umfärben oder mit Effekten versehen. Rundum mindestens die halbe Herzhöhe frei. Im Kopf des Surface-Shops steht es links (E-200), sonst rechts, auch im Slogan-Band am Seitenende (E-269). Text und Claim beginnen links.
- Im Surface-Shop steht das Herz im Kopf links und ist der Link zur Startseite. Es schlägt im Doppelschlag, zwei Schläge und dann Ruhe, Periode `--sf-pulse` 3,5 s, ohne Ende, nur `transform`. Bei reduzierter Bewegung steht es still. Bewusste Abweichung von WCAG 2.2.2 nach E-200. Lenovo bleibt ohne Puls (`--sf-pulse:0s`).
- Ausnahme nur für die Fehlerseiten 404 und Störung des Surface-Shops (E-220): Dort steht das Herz zusätzlich groß im Inhalt, bei 404 als Null im Motiv „4 Herz 4“, bis 213 × 187 px. Form, Verhältnis und Farbe bleiben unverändert, Weiß auf `surface-deep`, der Pfad kommt aus `brand/SL_Heart_RGB.svg`. Die halbe Herzhöhe frei gilt dort nicht zwischen Herz und Ziffern, nach außen bleibt sie. Das große Herz schlägt einmal beim Laden und danach nur, solange Zeiger oder Fokus auf ihm oder auf dem Knopf zur Startseite liegen, nie dauerhaft. Bei reduzierter Bewegung steht es still. Die Abweichung von WCAG 2.2.2 aus E-200 bleibt auf das Herz im Kopf beschränkt. Nirgends sonst steht das Herz als Buchstabe, Ziffer oder Aufzählungszeichen.

### Bewegung
- App-Bewegung: 100, 150, 200, 300 ms (`--sf-dur-instant`, `-fast`, `-base`, `-slow`), öffnen mit `--sf-ease-out`, schließen mit `--sf-ease-in`. Nur `transform` und `opacity`, keine Überschwingkurve (K10, E-144).
- Markenbewegung nur auf Marketingflächen: Einblenden 550 ms, Rate zählt 420 ms. Nicht in Formular, Blatt und Kasse. `--sf-dur-1` bis `-3` bleiben nur für den Bestand.
- Bewegung antwortet auf eine Aktion. Was im Prototyp nur wegen des Neuschreibens nicht läuft (Anfrage-Blatt, Ausklapper, Teile von `.bst`, `.chk`, `.tierrow`), wird in React so gebaut, wie die Bausteine es beschreiben.
- Bei reduzierter Bewegung steht alles still, Medien zeigen das Standbild, Zahlen springen auf den Endwert.

### Pflicht beim Bau von Beta 1
Einordnung des Masters zu `offene-punkte.md`, Abschnitt 4 (Board 6970, 16072757):
- Fokusring auch an `.sw` und `.stop.on`.
- Trefferflächen von `.dots` mindestens 44 px, ohne Überlappung.
- Der Überlauf von 13 px in „Ausstattung“ bei 372 px Breite wird behoben.
- Jeder Hover-Versatz gilt auch bei `:focus-visible` und ist bei reduzierter Bewegung aus.
- Die Nummern 01 bis 04 bei den Vorteilen entfallen. Pfeile nur an Wegweisern, nicht an jeder Aktion.
- Abschnitte ohne freigegebenen Inhalt entfallen. Öffentlich gibt es keine Platzhalter.

### Preise in der Oberfläche
- Die Rate kommt immer fertig aus den Katalogdaten. Menge mal Rate und der Hinweis zur Mehrwertsteuer sind Anzeige, keine Preisbildung (E-099, siehe `contracts/PRICING.md`).
- Neue Geräte: 24, 36, 48 Monate, Voreinstellung 48, kein Kaufpreis. Geprüfte Geräte: siehe `contracts/REFURBISHED.md`.
- Das Etikett heißt „Empfohlen“ und ist kuratiert, nicht „Beliebt“ (E-065, E-099).
- Platzhalter heißen „Platzhalter“, nie „Demo“. „Demo“ meint nur Demo-Geräte, und die gibt es im Shop nicht.

### Sprache
- Warm, freundlich und knapp, Wir-Form, Anrede „Sie“. Überschriften in Satzanfangs-Großschreibung. Keine Ausrufezeichen, keine Emojis, keine langen Gedankenstriche.
- Immer ein Gespräch anbieten, konkret „zwanzig Minuten per Teams“.
- „Service“, nicht „Miete“ oder „Vermietung“. „Bankprüfung nicht erforderlich“, nicht „ohne Bank“.
- Im Shop nie „refurbished“, „aufbereitet“, „gebraucht“ oder „Rückläufer“, sondern „geprüft, gereinigt und mit Windows 11 Pro neu aufgesetzt“, ergänzt um „mit Gewährleistung“.
- Nie Bezugsquellen nennen. Verfügbarkeit neutral: „sofort verfügbar“.

### Medien
- Menschen beim Arbeiten in hellen, ruhigen Räumen, Geräte als Freisteller oder im Einsatz.
- Microsoft-Medien sind für den Shop freigegeben (E-104) und liegen nie in diesem Repo (E-092). Ablage nach `contracts/IMAGES.md`. Mindestgröße und Schutzraum des Reseller-Logos werden vor der Abnahme gegen die Co-Branding-Richtlinie geprüft.
- Icons im Strich des Designsystems, Farbe `icon`, keine Emojis.

### Nicht in dieses Repo
Firmenangaben gehören in die Rechtstexte der App, nicht in den Design-Vertrag (E-092). Die Tabelle „Firmenangaben“ aus der README des Designsystems wird deshalb nie übernommen. Das gilt auch für den Prototyp und für Medien.

### Stand der offenen Punkte aus `brand/surface/offene-punkte.md`
Das Paket bleibt wie geliefert, diese Punkte darin sind inzwischen entschieden:
- Garantie bei 48 Monaten: E-103, siehe `contracts/VARIANTEN.md`.
- Nutzung der Microsoft-Medien: E-104.
- `DESIGN.md`: mit dieser Fassung umgestellt.
- Sand auf der Startseite bleibt (E-146). Der Kontaktblock im Fuß zeigt nur Telefon und E-Mail, Anschrift im Impressum (F14, E-146).

## lenovo-online

Das Grunddesign G2 ist abgenommen (E-290), Stand `1797580598-7560` (Quelle E-355). Der Shop heißt auf der Seite, in Kopf, Fuß, Texten, Titeln und Mails **lenovo-online**, die Domain ist `lenovo-online.de`.

Eigenständige Storefront im selben Code, nicht Teil von Beta 1. Alles ist Entwurf bis zur Markenfreigabe (E-017), die Freischaltung bleibt bis dahin gesperrt. Kennzeichnung im Entwurf: „Platzhalter“ (E-099). Im Hub stehen nur Regeln, keine Logos und keine Motive (E-092). Das Token-Paket wird beim Bau von lenovo-online neu eingeordnet, `brand/tokens.lenovo.css` ist bis dahin nicht gegen das Designsystem vom 05.11.2026 geprüft.

- Vollständig getrennt von Surface.Love: kein Herz, kein Claim, kein Open Sans, kein Markenblau, keine Microsoft-Medien, auch nicht als Platzhalter.
- Eigenständig gegenüber dem Hersteller: nie dessen Schriftzug, nie Kasten mit weißem Schriftzug oder vollflächiges Rot mit weißer Schrift, nur eigene Motive.
- Seite neutral, die Farbe kommt aus Logo und Motiven. `sf-accent` sparsam für Rate, primären Button und aktiven Schritt, `sf-action` höchstens einmal je Ansicht.
- Schrift: Bricolage Grotesque 700 für Wortmarke, `display`, `h1`, `h2`, Inter für alles andere, beide SIL OFL.
- Runde Karten und Bilder, zwei Schattentiefen, keine farbigen Schatten. Dieselben drei Dauern und dieselbe Kurve, kein Marken-Puls.

Solange Lenovo nicht gebaut ist, zeigt die Storefront im Shop nur eine neutrale Fassung.

## Gemeinsam für beide

- Klickziele mindestens 44 px, sichtbarer Fokusring, reduzierte Bewegung, Kontrast nach den Tokens.
- Rote Linien (E-065): nichts vorausgewählt, was kostet, kein Confirmshaming, keine künstliche Verknappung, kein erfundener Social Proof, Abwahl nie schwerer als Zuwahl.
- Je Shop nur die eigenen Schriften laden. `tokens.css` setzt ihre Werte auf `:root`, im Shop deshalb unter `[data-sf]` einbinden.
- Abnahme durch Sascha auf beta.surface.love, nicht im Prototyp (E-098).
