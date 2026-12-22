# VARIANTEN, Reihe, Modell, Ausführung

Stand 16.12.2026, Abschnitt „Frei konfigurierbar“ nach E-281 mit der Vorwahl der
einzigen Ausführung (AB#8484), Passung bei „Wird oft dazubestellt“ nach H1d
(8319). Grundfassung
24.11.2026, E-161 (Sascha) und E-162 (Master). Ersetzt das zweistufige
Modell und die kuratierten Ausstattungsstufen vom 24.08.2026, siehe unten.

## Modell
Der Katalog kennt drei Ebenen wie Microsoft unter Surface for Business:
Reihe, Modell, Ausführung. Das Modell ist Reihe plus Größenklasse, Edition und
Plattform, Schlüssel und Datei in MODELLE.md. Die Ausführung ist die MSKU.
Zubehör bleibt einstufig.

## Frei konfigurierbar
- Jede gelistete Ausführung (`listed`, DATA-CONTRACT.md) ist wählbar. Es gibt
  keine Bündelung in Stufen und grundsätzlich keine Vorauswahl.
- Ausnahme (AB#8484): Passt genau eine Ausführung zur Auswahl, ist sie
  vorgewählt. Das gilt auch, wenn `?v=` in der Adresse fehlt oder veraltet ist,
  und nach einem Filterwechsel. Passen mehrere, bleibt es ohne Vorauswahl, ein
  gültiges `?v=` wählt weiter seine Ausführung.
- Filter in dieser Folge, jeder nur bei mehr als einem Wert: Größe, Prozessor,
  Farbe, Konnektivität. Arbeitsspeicher und SSD wählt der Kunde in der Liste
  der Ausführungen. Einen Filter „Besonderheit“ gibt es nicht, damit auch
  keinen Wert „Ohne“ (E-281).
- Jeder Filter ist per zweitem Klick auf den gewählten Wert wieder aufhebbar.
  Kein gewählter Wert heißt: alle Ausführungen (E-281).
- Blickschutz, Smartcardleser und OLED stehen als Kennzeichen an der jeweiligen
  Ausführung in „Welche Ausführung passt?“ (E-281). Quelle sind
  `privacy_screen`, `smartcard` und `display` (DATA-CONTRACT.md). Ein
  Kennzeichen steht nur, wo `privacy_screen` oder `smartcard` wahr ist oder
  `display` den Wert `oled` hat. Es beschreibt die Ausstattung der Ausführung,
  die Rate steht wie bei jeder Ausführung daneben.
- Nichts springt. Ein Wert, der zur übrigen Auswahl nicht passt, ist ausgegraut
  mit Hinweis. Ändert der Kunde einen oberen Filter so, dass ein unterer nicht
  mehr passt, wird nur dieser zurückgesetzt, mit sichtbarem Hinweis.
- Verfügbarkeit steht an jeder Ausführung (SICHTBARKEIT.md).
- Copilot+ PC steht an jeder Ausführung, die `copilot_plus` trägt, und am
  Prozessor, wenn alle seine Ausführungen es tragen. An der Modellkarte steht
  es nur, wenn alle gelisteten Ausführungen des Modells es tragen (E-244,
  MODELLE.md).

### Wird oft dazubestellt (E-281)
- Bereich im Konfigurator mit Zubehör zum gewählten Gerät. Er zeigt nur
  Artikel, deren Passung den Geräteschlüssel der gewählten Ausführung nennt.
  Ist noch keine Ausführung gewählt, gilt der Geräteschlüssel des Modells
  (BAUSTEINE.md, E-106). Die Passung kommt aus derselben Quelle wie bei den
  Zubehörseiten, nach der Rangfolge in DATA-CONTRACT.md, Feld `fits`. Ein
  Artikel ohne Passung zum Gerät erscheint nicht.
- Jeder Artikel zeigt seine eigene Monatsrate unverändert aus products.json
  zur gewählten Laufzeit (E-099). Hat er zu dieser Laufzeit keine Rate,
  erscheint er bei dieser Laufzeit nicht, wie bei den Bausteinen.
- Ein Klick wählt einen Artikel dazu, ein zweiter wählt ihn ab. Nichts ist
  vorausgewählt. Die Gesamtrate in der Leiste zählt das gewählte Zubehör mit.
- Gewähltes Zubehör hängt am Gerät dieser Konfiguration (E-182,
  BAUSTEINE.md).
- Lizenzen, Garantie und Managed Workplace bleiben auf der Ausstattungsseite
  (BAUSTEINE.md).

## Lenovo: Konnektivität und Copilot+ PC (8409)
Stand 19.12.2026. Gilt nur für die Storefront `lenovo` (STOREFRONTS.md), Surface bleibt unverändert. Die
Felder stehen in DATA-CONTRACT.md, Abschnitt „Lenovo“.

- Der Filter Konnektivität hat die Werte `4G`, `5G` und `nachrüstbar 4G` aus `specs.wwan_typ`. Im Übrigen
  gelten die Filterregeln oben, auch „nur bei mehr als einem Wert“.
- `nachrüstbar 4G` ist ein eigener Wert und zählt nie als `4G`.
- Eine Ausführung ohne `wwan_typ` passt zu keinem Wert. Sie erscheint, solange kein Wert gewählt ist.
- Das Kennzeichen „Copilot+ PC“ kommt aus `specs.copilot_pc` (E-355). Wo es steht und was bei gemischten
  Modellen gilt, regeln die Abschnitte oben und MODELLE.md, für Lenovo mit `copilot_pc` an der Stelle von
  `copilot_plus`.

## Herkunft der Struktur
Der Feed liefert flache Artikel je MSKU. Die Zuordnung MSKU zu Modell und
Merkmalen macht die Preis-Pipeline: geparst, wo verlässlich, sonst über eine
gepflegte Tabelle mit Quelle. Fällt eine MSKU durch, steht sie in der Meldung der
Pipeline und erscheint nicht im Shop.

## Wirkung
Bildmatrix (IMAGES.md) und Geräteschlüssel (BAUSTEINE.md) bleiben bei Reihe,
Generation, Größe und Farbe. Raten kommen unverändert je MSKU aus products.json,
der Shop ordnet nur an und rechnet nie (E-099).

## Abgelöst am 24.11.2026
- Zweistufiges Modell Reihe und Variante, Produktseite je Reihe und Generation.
- Kuratierte Ausstattungsstufen essential, advanced, performance mit Beliebt-Flag
  als Vorauswahl (24.08.2026). Grund: Sascha will freie Konfiguration nach dem
  Muster von Microsoft.

## Abgelöst am 02.12.2026 (E-281)
- Filter „Besonderheit“ mit den Werten Blickschutz, Smartcardleser, OLED und
  „Ohne“. Grund: Kunden verstanden ihn nicht, „Ohne“ musste man aktiv wählen,
  Haken ließen sich nicht entfernen, und der Unterschied bei Blickschutz wirkte
  wie ein Aufpreis, war aber ein Unterschied der Ausstattung.
- Zubehör nur auf der Ausstattungsseite (Entscheidung vom 31.08.2026).
- S41 (8275) ist verworfen.

## Abgelöst am 04.12.2026 (8319, H1d)
Bisher galt bei „Wird oft dazubestellt“ (E-281): „Er zeigt nur Artikel, die laut
`fits` zum Geräteschlüssel der gewählten Ausführung passen. Ohne `fits` erscheint
ein Artikel nicht.“ Seit H1d gilt die Rangfolge in DATA-CONTRACT.md, Feld `fits`.

## Garantie-Bausteine (E-103, 07.11.2026)
Bausteine für neue Geräte. Rate und Artikel kommen aus dem Katalog, der Shop
rechnet nicht (E-099). Beträge aus dem Prototyp sind Platzhalter und gelten nicht.

| Baustein | Titel | Empfohlen bei |
|---|---|---|
| `garantie_1` | Garantie plus ein Jahr | keiner Laufzeit |
| `garantie_2` | Garantie plus zwei Jahre | 36 Monaten |
| `garantie_3` | Garantie plus drei Jahre | 48 Monaten |

- Bei 24 Monaten gibt es keine Empfehlung.
- `garantie_1`, `garantie_2` und `garantie_3` schließen sich gegenseitig aus.
- Der Satz „über die ganze Laufzeit“ steht nur am Baustein, der zur gewählten
  Laufzeit passt, also `garantie_2` bei 36 und `garantie_3` bei 48 Monaten.
- `garantie_3` folgt dem Muster von `garantie_2` und deckt die ganze Laufzeit von
  48 Monaten.
- Gibt es keinen passenden Artikel mit Rate, erscheint `garantie_3` nicht. Bei
  48 Monaten gibt es dann keine Empfehlung, bis der Artikel da ist.
- Die Kuration ist Datenpflege, kein Hardcode. Das Etikett heißt „Empfohlen“.
