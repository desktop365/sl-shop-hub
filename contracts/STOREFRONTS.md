# Storefronts, Einmarken-Auftritte je Domain

Status: Gerüst mit festgelegtem Modell. Die Struktur steht, die konkreten Werte je Storefront folgen mit
der Config im Shop-Repo.

Master der Werte ist die Config im Shop-Repo, dieses Dokument beschreibt sie. Es gilt zusammen mit
[MARKETS.md](MARKETS.md) und [HUBSPOT.md](HUBSPOT.md).

## 1. Begriff
Ein Storefront ist eine Konfiguration je Domain. Sie legt fest, welche Marke auftritt, welche Optik gilt,
welcher Hersteller-Filter auf den Katalog wirkt, welche rechtlichen Texte und Kontaktdaten gezeigt werden,
mit welchem Absender Mails hinausgehen und mit welchen Parametern nach HubSpot geschrieben wird.

Die App erkennt beim Aufruf die Domain, lädt den passenden Storefront und rendert den Auftritt danach.
Eine Codebasis, ein HubSpot, ein Bestand. Nach außen getrennte Marken-Shops, die nichts voneinander wissen.

## 2. Drei Achsen, die sich kombinieren
| Achse | Was sie bestimmt | Woher |
|---|---|---|
| Storefront | Marke, Domain, Optik, Hersteller-Filter, Absender, HubSpot-Parameter | dieses Dokument |
| Markt | Land, Sprache, Währung, Recht, Vertragsarten | [MARKETS.md](MARKETS.md) |
| Lane | Zweig neu oder refurbished, Kassenweg, Preislogik | [DATA-CONTRACT.md](DATA-CONTRACT.md), [DB-SCHEMA.md](DB-SCHEMA.md) |

Die Achsen sind unabhängig und werden kombiniert. Ein Aufruf ist immer ein Tripel aus Storefront, Markt
und Lane, zum Beispiel surface, Deutschland, refurbished. Nicht jede Kombination ist freigeschaltet, was
aktiv ist, steht je Storefront unter aktive Märkte und in MARKETS.md.

## 3. Storefront-Liste
| id | Domain | Hersteller | Marken-Identität | Märkte | Status |
|---|---|---|---|---|---|
| surface | surface.love | Microsoft Surface | Herz und Cyan | Deutschland aktiv, USA vorbereitet | aktiv |
| lenovo | lenovo-online.de | Lenovo | eigene Marke, noch zu gestalten, Arbeitsname (Abschnitt 7) | Deutschland aktiv, USA vorbereitet | vorbereitet, `indexable: false` bis G3 |

- surface ist der bestehende Auftritt und der Referenzfall.
- lenovo ist angelegt und noch nicht live. Er geht mit derselben Codebasis und demselben Bestandsmodell an
  den Start, sobald Marke, Recht und Sortiment stehen. Gebaut wird bis dahin auf beta hinter Passwort
  (E-305, Gate G0). Die Werte stehen im Abschnitt 7.

## 4. Felder je Storefront
- **id** stabiler Schlüssel, klein geschrieben, zum Beispiel surface, lenovo. Wird in Daten und in HubSpot
  mitgeführt.
- **Domains** eine oder mehrere, eine davon ist kanonisch, die übrigen leiten dorthin.
- **Marken-Identität** Logo, Token-Satz für Farben, Typo und Radius, Name der Marke für Titel und Texte.
- **Hersteller-Filter** welche Hersteller der Storefront zeigt. Der Katalog ist herstellerneutral, der
  Filter schneidet ihn zu. Ein Gerät, das nicht zum Filter passt, ist im Storefront nicht auffindbar.
- **Rechtliche Texte** Impressum, Datenschutz, AGB, Widerruf, Versand und Zahlung, je Storefront und Markt.
- **Kontaktdaten** Anschrift, Telefon, Mailadresse, wie sie im Auftritt erscheinen.
- **Mail-Absender** Absenderadresse und Anzeigename für ausgehende Mails, getrennt je Storefront.
- **HubSpot-Markenwert** der Wert des Deal-Feldes Marke, siehe [HUBSPOT.md](HUBSPOT.md) Abschnitt 9.
- **HubSpot-Deal-Quelle** der Quellenwert, der je Storefront am Deal gesetzt wird.
- **Aktive Märkte** welche Märkte aus MARKETS.md dieser Storefront ausliefert.
- **SEO** kanonische Domain, eigene Sitemap und robots je Storefront, getrennte Metadaten. Kein Inhalt
  erscheint unter zwei Domains ohne Kanonik.

## 5. Regel, kein markenübergreifender Querverkauf
Der eingebaute Querverkauf zwischen neu und refurbished bleibt innerhalb einer Marke. Ein Surface-Besucher
sieht nie ein Lenovo-Angebot und umgekehrt. Verwandte Produkte, Banner, Empfehlungen und Suchergebnisse
respektieren den Hersteller-Filter des Storefronts ohne Ausnahme.

Das ist bewusst so: die Auftritte sind nach außen eigenständige Marken-Shops, ein Hinweis auf die andere
Marke würde den Einmarken-Charakter zerstören.

## 6. Was geteilt wird und was getrennt
- Geteilt: Codebasis, Datenbank, refurbished Bestand, Preislogik, HubSpot-Portal und Deal-Pipeline,
  Bild-Pipeline, Betriebsabläufe.
- Getrennt: Domain, Marke und Optik, Sortiment über den Hersteller-Filter, rechtliche Texte, Kontaktdaten,
  Mail-Absender, SEO, alles was der Kunde sieht.

## 7. Lenovo (E-304, E-305, E-308, E-309, L03, 8409)
Stand 10.12.2026, Nachtrag 11.12.2026 (E-324), Nachtrag 18.12.2026 (E-352, L03c). Dieser Abschnitt gilt für den Storefront `lenovo`. Er enthält
keine Logos, Motive, Herstellerfotos, Bestands- oder Artikelzahlen, Kundennamen und keine EK, VK oder
Faktoren (E-092). Einzige Ausnahme von E-092 sind die PSREF-Datenblätter (E-323, SPECS.md, Abschnitt
„Lenovo“).

**Marke und Recht (E-305).**
- Lenovos veröffentlichte Markenregeln untersagen Lenovo-Marken in eigenen Produktnamen und in der
  Stammdomain einer eigenen Website. Domain lenovo-online.de und Wortmarke brauchen deshalb eine schriftliche
  Zustimmung von Lenovo. Das ist Gate G0.
- **Gate G0:** Bis zur Zustimmung oder zu einem Ersatznamen gibt es keine öffentliche Seite, kein DNS der
  Produktion und keine fertige Wortmarke. Gebaut wird auf beta hinter Passwort.
- **Name:** Der Shop heißt im Auftritt **lenovo-online** (E-355), die Domain bleibt `lenovo-online.de`. Der
  Name ist ein **Arbeitsname** und endgültig erst nach G0. Im Code ist er eine
  einzige Zeile in `config/storefronts/lenovo.ts`. Kein Text, kein Titel und keine Datei darf ihn an
  anderer Stelle fest einbauen, alle lesen ihn aus der Config.
- **Kein „Lenovo as a Service“** als Angebotsname. „Device as a Service“ vertreibt Lenovo selbst unter
  TruScale.
- Ob SL Deutschland ein Partner-Kennzeichen aus Lenovo 360 führen darf, wird in der ersten
  Partnerportal-Sitzung geprüft. Bis dahin steht im Hinweis nur „Authorized Reseller“ als Text, kein Logo
  (E-324 Punkt 4).
- **Keine Anwaltsprüfung als Livegang-Bedingung (E-324).** Die Prüfung durch einen Anwalt vor dem Livegang
  entfällt auf Saschas Wort, die Verantwortung liegt bei Sascha. Die Gates bleiben: G0 (schriftliche
  Zustimmung von Lenovo zu Domain und Wortmarke, E-305) und G3 (SL SEO gibt `indexable` frei), dazu die
  Release-Genehmigung durch Sascha und der Merge durch den SL Shop Master V3 (E-310, E-253). Ein Gate ändert
  nur eine eigene ENTSCHEIDUNG, die das Gate im Wortlaut nennt.

**Hinweistexte des Storefronts `lenovo` (E-324).** Pflichtinhalt, nur Text: kein Logo, kein Partner-Kennzeichen,
keine Wortmarke als Bild (E-324 Punkt 4, E-092). Der Wortlaut ist verbindlich. CC-Shop trägt ihn in
`content/de/recht.json` ein, je Storefront unter `storefronts.lenovo.hinweis`. Die Texte gehen nicht wortgleich
in Marketing-Texte ein, werden nicht übersetzt, bevor CC-i18n einen Auftrag hat, und gehören in keine
Surface-Seite. „Authorized Reseller“ bleibt auch im deutschen Satz so stehen.

| Schlüssel unter `storefronts.lenovo.hinweis` | Wo | Wortlaut |
|---|---|---|
| `reseller` | Footer auf jeder Seite, Impressum | Die SL Deutschland GmbH ist Lenovo Authorized Reseller. |
| `unabhaengig` | Footer direkt hinter `reseller`, Impressum | lenovo-online ist ein Angebot der SL Deutschland GmbH. Die Lenovo Group Limited betreibt diese Website nicht und ist nicht Vertragspartner der hier angefragten Leistungen. |
| `marken` | Footer, Impressum | Lenovo, ThinkPad und ThinkBook sind Marken oder eingetragene Marken der Lenovo Group Limited oder ihrer Tochtergesellschaften. Intel, AMD, Qualcomm Snapdragon, Microsoft und Windows sind Marken ihrer jeweiligen Inhaber. Alle weiteren genannten Produkt- und Firmennamen können Marken ihrer jeweiligen Inhaber sein. |
| `quelle` | Modellseite unter den technischen Daten und unter dem Download „Datenblatt“ | Technische Angaben nach Lenovo PSREF und lenovo.com, Stand {datum}. Maßgeblich ist die Ausstattung im Angebot. |
| `abbildung` | Modellseite und Reihenseite, unter der Bildstrecke | Abbildungen können vom gelieferten Gerät abweichen, etwa in Farbe, Anschlüssen oder Tastaturbelegung. |

- `{datum}` in `quelle` ist das Abrufdatum der Daten aus dem Katalog (SPECS.md), kein fester Text.
- Die Marken in `marken` stehen nach Fund der Listung: ThinkPad, ThinkBook und Lenovo V, „Lenovo“ deckt V ab.
  Kommt eine weitere Lenovo-Marke in den Katalog, etwa Yoga oder Legion, wird sie in Satz 1 ergänzt.
- Die Schlüsselnamen folgen dem Schema von `recht.json` (Blöcke je Bereich, Platzhalter in geschweiften
  Klammern). Der Wortlaut bleibt, die Namen darf der Bau dem Schema anpassen, wenn der Vertrag nachzieht.
- Keine Rechtsberatung durch diesen Kontrakt.

**Werte des Storefronts `lenovo`.**

| Feld | Wert |
|---|---|
| `id` | `lenovo` |
| Status | vorbereitet |
| `indexable` | `false`, bis Gate G3. Gilt für alle Seiten, auch die Sitemap (leer) und robots.txt (`Disallow: /`), Regeln wie für Testdomains in ROUTEN-UND-SEO.md Abschnitt 1 |
| Hersteller-Filter | Lenovo |
| Domains | `lenovo-online.de` kanonisch, `beta.lenovo-online.de` Vorstufe. DNS der Produktion erst nach G0 (E-308). `lenovo-online.com` folgt später (E-353) |
| Hostname | bestimmt die Storefront (E-308), siehe ROUTEN-UND-SEO.md Abschnitt „Lenovo“ |
| Name im Auftritt | `lenovo-online` (E-355), Arbeitsname bis G0, eine Zeile in `config/storefronts/lenovo.ts` |
| Aktive Märkte | Deutschland, USA vorbereitet, wie in der Tabelle oben |

**Hosting (E-354).** Eigene Hostinger-Website für `lenovo-online.de` und `beta.lenovo-online.de`, DNS über
Cloudflare (Zone angelegt, wartet auf die Umstellung der Nameserver). Sie nutzt dieselbe Datenbank wie
`surface.love`. Auf der lenovo-Website läuft nie eine Migration und kein Katalog-Sync, der Build ist
`npm run build:ci` mit `SKIP_DB_MIGRATE=1` (Shop-PR 151). Der Storefront ergibt sich aus dem Hostnamen. Die
Website worklove.shop wird in keinem Fall gelöscht oder neu angelegt. `beta.lenovo-online.de` ist wie
`beta.surface.love` mit Passwort geschützt (E-205).

**Anfragen bis G0 (E-352).** Bis Gate G0 ist der Storefront `lenovo` auf jedem Host ein Prüflauf
(`PRUEFLAUF_BIS_G0`): kein Deal, keine Mail, nur ein Eintrag im Log. Das hängt nicht an
`INQUIRY_DRY_RUN` (ANFRAGE.md Abschnitt 2.2).

**Storefront am Deal.** `sl_marke` ist Lenovo, `sl_deal_quelle` ist `lenovo.online` (HUBSPOT.md Abschnitte 4
und 9). Das ist der Auswahlwert in HubSpot, nicht die Domain, die Umstellung ist offen bis G0 (E-354). Ein
eigenes Feld für den Storefront gibt es nicht.

**Lenovo-Regeln, die den Storefront betreffen.**
- Der Hersteller-Filter aus Abschnitt 5 gilt auch hier. Auf `lenovo` ist nie ein Surface-Gerät zu sehen.
- Modellschlüssel und Ausführungen nach MODELLE.md, Abschnitt „Lenovo“. Zählung und Filter des Katalogs
  nach DATA-CONTRACT.md, Abschnitt „Lenovo“.
- **Modelldatei je Storefront (E-363):** `surface` liest nur `modelle.json`, `lenovo` nur `modelle-lenovo.json`.
  Der Storefront ergibt sich aus der Datei, am Eintrag gibt es kein Feld dafür.
- Release: Die erste Lenovo-Woche läuft unter den Regeln von E-253, ein Konto, nur der SL Shop Master V3
  mergt und bringt einen Stand auf den Weg nach `release` (E-309). Der Umbau des GitHub-Zugangs ist eine
  Story in LO-E8 und ist erledigt, bevor Stufe 2 (alle Reihen) beginnt. Der LO Shop Master mergt nie und
  öffnet keine PRs nach `release`.

## 8. Offene Punkte
- Marken-Identität für lenovo, Logo, Tokens, Name im Auftritt. Die Gestaltung liegt bei Claude Design im
  eigenen Chat für lenovo-online (E-311), Logos und Motive bleiben im Hub ausgeschlossen (E-092).
- Ergebnis der Partner- und Markenprüfung, Gate G0 (E-305).
- Sortimentsschnitt für lenovo, welche Lenovo-Linien der Storefront zeigt. Die Leitreihen der Startseite
  stehen in ROUTEN-UND-SEO.md (E-306), der Rest folgt mit Stufe 2.
- Absenderadressen und Postfächer je Storefront.
