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
| lenovo | lenovo.online | Lenovo | eigene Marke, noch zu gestalten, Arbeitsname (Abschnitt 7) | Deutschland aktiv, USA vorbereitet | vorbereitet, `indexable: false` bis G3 |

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
Stand 10.12.2026. Dieser Abschnitt gilt für den Storefront `lenovo`. Er enthält keine Logos, Motive,
Herstellerfotos, Datenblätter, Bestands- oder Artikelzahlen, Kundennamen und keine EK, VK oder Faktoren
(E-092).

**Marke und Recht (E-305).**
- Lenovos veröffentlichte Markenregeln untersagen Lenovo-Marken in eigenen Produktnamen und in der
  Stammdomain einer eigenen Website. Domain lenovo.online und Wortmarke brauchen deshalb eine schriftliche
  Zustimmung von Lenovo. Das ist Gate G0.
- **Gate G0:** Bis zur Zustimmung oder zu einem Ersatznamen gibt es keine öffentliche Seite, kein DNS der
  Produktion und keine fertige Wortmarke. Gebaut wird auf beta hinter Passwort.
- **Name:** Der Name im Auftritt ist ein **Arbeitsname** und endgültig erst nach G0. Im Code ist er eine
  einzige Zeile in `config/storefronts/lenovo.ts`. Kein Text, kein Titel und keine Datei darf ihn an
  anderer Stelle fest einbauen, alle lesen ihn aus der Config.
- **Kein „Lenovo as a Service“** als Angebotsname. „Device as a Service“ vertreibt Lenovo selbst unter
  TruScale.
- Ob SL Deutschland ein Partner-Kennzeichen aus Lenovo 360 führen darf, wird in der ersten
  Partnerportal-Sitzung geprüft.- Keine Rechtsberatung. Vor dem Livegang prüft ein Anwalt Domain, Name und Rechtstexte.

**Werte des Storefronts `lenovo`.**

| Feld | Wert |
|---|---|
| `id` | `lenovo` |
| Status | vorbereitet |
| `indexable` | `false`, bis Gate G3. Gilt für alle Seiten, auch die Sitemap (leer) und robots.txt (`Disallow: /`), Regeln wie für Testdomains in ROUTEN-UND-SEO.md Abschnitt 1 |
| Hersteller-Filter | Lenovo |
| Domains | `lenovo.online` kanonisch, `beta.lenovo.online` Vorstufe. DNS der Produktion erst nach G0 (E-308) |
| Hostname | bestimmt die Storefront (E-308), siehe ROUTEN-UND-SEO.md Abschnitt „Lenovo“ |
| Name im Auftritt | Arbeitsname, eine Zeile in `config/storefronts/lenovo.ts` |
| Aktive Märkte | Deutschland, USA vorbereitet, wie in der Tabelle oben |

**Hosting (E-308).** Variante H1: `lenovo.online` und `beta.lenovo.online` als zweite Domains an denselben
Hostinger-Websites wie `surface.love` und `beta.surface.love`. Ein Build, eine Datenbank, ein Satz
Umgebungsvariablen, der Storefront ergibt sich aus dem Hostnamen. Nur wenn H1 nicht geht, gilt H2, eine
eigene Hostinger-Website aus demselben Zweig. Die Website worklove.shop wird in keinem Fall gelöscht oder
neu angelegt. `beta.lenovo.online` ist wie `beta.surface.love` mit Passwort geschützt (E-205) und läuft mit
`INQUIRY_DRY_RUN`.

**Lenovo-Regeln, die den Storefront betreffen.**
- Der Hersteller-Filter aus Abschnitt 5 gilt auch hier. Auf `lenovo` ist nie ein Surface-Gerät zu sehen.
- Modellschlüssel und Ausführungen nach MODELLE.md, Abschnitt „Lenovo“. Zählung und Filter des Katalogs
  nach DATA-CONTRACT.md, Abschnitt „Lenovo“.
- Release: Die erste Lenovo-Woche läuft unter den Regeln von E-253, ein Konto, nur der SL Shop Master V3
  mergt und bringt einen Stand auf den Weg nach `release` (E-309). Der Umbau des GitHub-Zugangs ist eine
  Story in LO-E8 und ist erledigt, bevor Stufe 2 (alle Reihen) beginnt. Der LO Shop Master mergt nie und
  öffnet keine PRs nach `release`.

## 8. Offene Punkte
- Marken-Identität für lenovo, Logo, Tokens, Name im Auftritt. Die Gestaltung liegt bei Claude Design im
  eigenen Chat für lenovo.online (E-311), Logos und Motive bleiben im Hub ausgeschlossen (E-092).
- Ergebnis der Partner- und Markenprüfung, Gate G0 (E-305).
- Sortimentsschnitt für lenovo, welche Lenovo-Linien der Storefront zeigt. Die Leitreihen der Startseite
  stehen in ROUTEN-UND-SEO.md (E-306), der Rest folgt mit Stufe 2.
- Absenderadressen und Postfächer je Storefront.
- Ergebnis der Hosting-Prüfung H1 durch den VS-Code-Master (E-308).
