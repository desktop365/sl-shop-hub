# Tracking, was der Shop misst und was nie

Fassung 1, Stand 30.11.2026, TR1 (8225, F-53), mit den Nachforderungen der ABNAHME 16191471. Grundlage: E-273 (Logbuch 7873), Messplan von SL SEO (16191419 an 8132), Vorgabe für die Leiste (16191433 an 8132), #vorschlag 16191418 an 8132, NACHTRAG von SL SEO 16191467 an 8132, dazu E-031, E-092, E-099, E-205, E-223.

## 0. Geltung
- Dieser Vertrag legt fest, welche Ereignisse der Shop an PostHog sendet, wie sie heißen, welche Angaben sie tragen und was nie erfasst wird. Er gilt für den Storefront `surface` auf `surface.love`.
- CC-Shop baut danach (TR4, 8228), SL SEO wertet danach aus, mit Zahlen und Karten, die Sascha aus PostHog weitergibt. Weicht der Code ab, ist das ein Fehler im Code oder es braucht zuerst eine Änderung dieses Vertrags per Hub-PR (Abschnitt 12).
- Text und Aussehen der Leiste regelt dieser Vertrag nicht. Den Wortlaut liefert CC-Marketing (TR3, 8227), das Aussehen Claude Design (TR2, 8226, E-226).
- Das Hub ist öffentlich (E-092). Hier stehen Ereignisse und Regeln, nie Messwerte, Projektkennung, Schlüssel oder Namen von Konten und Vaults.

## 1. Grundsatz
- Gemessen wird mit PostHog in der Cloud EU (Frankfurt), nur nach Einwilligung (E-273, Punkt 1 und 2). Ein Werkzeug mit einem Zweck, kein Google Analytics als Hauptwerkzeug, kein Microsoft Clarity.
- Der Shop startet ohne Erfassung. „Zustimmen“ schaltet die Erfassung ein, „Ablehnen“ lässt sie aus. Beide Entscheidungen werden gemerkt.
- Vor dem Klick wird nichts gesendet und nichts im Browser gespeichert, was der Messung dient. Das Skript von PostHog wird vor dem Ja nicht geladen, PostHog setzt vor dem Ja kein Cookie und keinen Eintrag im Speicher des Browsers.
- Weitersurfen ist keine Zustimmung. Ein Schließen ohne Wahl lässt den Zustand auf „offen“.
- Die Messzahlen aus E-031, Klicks am Kurzlink und Herkunft je Anfrage in HubSpot, bleiben unverändert.

## 2. Einwilligung
| Zustand | Bedeutung | Leiste | Erfassung |
|---|---|---|---|
| `offen` | noch keine Wahl, auch nach einem Widerruf | sichtbar | aus |
| `ja` | „Zustimmen“ geklickt | ausgeblendet | an, mit Aufzeichnung (Abschnitt 7) |
| `nein` | „Ablehnen“ geklickt | ausgeblendet | aus |

- **Gemerkt wird nur die Wahl,** im Speicher des Browsers unter dem Schlüssel `sl_einwilligung`, Wert `ja` oder `nein` mit dem Zeitpunkt der Wahl. Dieser Eintrag ist für die Funktion der Leiste nötig und dient nicht der Messung. Ohne Eintrag gilt `offen`.
- **Widerruf:** Der Link „Einwilligung ändern“ im Fuß setzt den Zustand auf `offen` und zeigt die Leiste wieder. Stand er auf `ja`, beendet der Shop sofort Erfassung und Aufzeichnung (`opt_out_capturing()`) und löscht, was PostHog im Browser gespeichert hat.
- **Nachweis:** Das Ja wird als Ereignis `einwilligung_ja` mit Zeitpunkt an PostHog gesendet, als erstes Ereignis nach dem Klick. Ob das als Nachweis genügt, prüft der Datenschutz.
- `einwilligung_ja` und `einwilligung_nein` sind reine Zähler. Sie tragen keine weiteren Angaben, auch nicht die Pflichtangaben aus Abschnitt 3.
- `einwilligung_nein` wird nicht gesendet, solange die Grundzählung der Ablehner aus ist (Abschnitt 8). Nach einem Nein verlässt sonst nichts die Seite.
- Technik: PostHog startet mit `opt_out_capturing_by_default`. Die Knöpfe rufen `opt_in_capturing()` und `opt_out_capturing()`, der Zustand ist über `get_explicit_consent_status()` lesbar. Maßgeblich für den Shop bleibt `sl_einwilligung`.

## 3. Namensregeln und Pflichtangaben
**Ereignisse**
- Name klein, mit Unterstrich, Aufbau `bereich_handlung`, deutsch wie der Code. Der erste Teil nennt den Bereich, der Rest die Handlung, die auch aus mehreren Teilen bestehen darf.
- Erlaubt sind `a` bis `z`, Ziffern und der Unterstrich, keine Umlaute (`ae`, `oe`, `ue`, `ss`). Muster: `^[a-z]+(_[a-z0-9]+)+$`.
- Eigene Ereignisse von PostHog mit `$` vorn sendet der Shop nicht selbst. Der automatische Seitenaufruf (`capture_pageview`) ist aus, `seite_aufruf` und `seite_verlassen` sendet der Shop selbst.
- Die Ereignisse aus Abschnitt 4 sind die Grundlage für Trichter, Auswertung und Namen. Die Ereignisse, die PostHog selbst mit `$` erzeugt, dienen nur Klickkarte, Scrollkarte und Web Vitals (Abschnitt 3a) und der Aufzeichnung (Abschnitt 7). Kein Trichter und keine Auswertung baut auf ihnen auf.

**Angaben**
- Namen der Angaben folgen derselben Schreibweise, klein, mit Unterstrich, ohne Umlaute.
- Jedes Ereignis trägt diese vier Pflichtangaben, ausgenommen die Ereignisse der Einwilligung:

| Angabe | Inhalt | Werte |
|---|---|---|
| `seitenart` | Seitentyp nach ROUTEN-UND-SEO.md Abschnitt 2 | `startseite`, `uebersicht`, `reihe`, `modell`, `konfigurator`, `vergleich`, `ausstattung`, `warenkorb`, `anfrage_kontakt`, `anfrage_pruefen`, `anfrage_danke`, `stories`, `stories_kategorie`, `story`, `recht`, `lizenz`, `leistung`, `zielseite`, `fehler`. Eine neue Seitenart kommt mit der Seite in diesen Vertrag |
| `adresse` | Pfad der Seite ohne Parameter und ohne Anker | etwa `/de/geraete/surface-pro`, nie `?pos=`, `?reihe=`, `?m=` oder ein Mess-Parameter |
| `breite` | Breite des Fensters als Stufe | `390` unter 768 px, `768` ab 768 px, `1024` ab 1024 px, `1280` ab 1280 px |
| `sprache` | Sprache der Seite | `de`, später die Sprachen aus MARKETS.md |

- Die Adressen, die PostHog selbst mitschickt (`$current_url`, `$pathname`, `$referrer`), werden vor dem Senden auf Pfad oder Host ohne Parameter gekürzt (`before_send` oder `sanitize_properties`).

**Klicks**
- Ein Klick trägt zusätzlich `element` und `abschnitt`.
- `element` ist der feste Name des Elements aus dem Attribut `data-mess` am Element, nie aus dem sichtbaren Text. So bricht eine Textänderung die Auswertung nicht.
- `abschnitt` ist der feste Name des Abschnitts aus dem Attribut `data-mess-abschnitt` am nächsten umgebenden Abschnitt.
- Beide Werte folgen der Schreibweise der Angaben, etwa `data-mess="konfigurieren"` und `data-mess-abschnitt="hero"`. Ein Name ist je Seitenart eindeutig. Ein Element ohne `data-mess` erzeugt kein Klick-Ereignis.
- Die Liste der Namen legt CC-Shop in TR4 an, sie kommt danach in Abschnitt 4.1 dieses Vertrags.

## 3a. Klickkarte, Scrollkarte und Web Vitals
Sascha will sehen, wo geklickt wird (E-273). Sascha gibt wöchentlich eine Klickkarte je Seitenart aus PostHog an SL SEO, SL SEO meldet die Auswertung am Board (Messplan 16191419). Dafür braucht PostHog die automatische Erfassung, die Erfassung beim Verlassen der Seite und die Heatmaps. Alles hier gilt erst nach dem Ja, wie Abschnitt 1. Abschnitt 6 gilt unverändert, ebenso die Regel, dass kein sichtbarer Text die Seite verlässt.

| Einstellung | Wert | Wozu |
|---|---|---|
| automatische Erfassung (`autocapture`) | an | Klickkarte |
| Text von Elementen (`mask_all_text`) | maskiert, kein Text verlässt die Seite | Abschnitt 6 |
| Attribute von Elementen (`mask_all_element_attributes`) | maskiert | Abschnitt 6 |
| Erfassung beim Verlassen der Seite (`capture_pageleave`) | an | Scrollkarte |
| Heatmaps (`capture_heatmaps`) | an | Klickkarte, Scrollkarte |
| Web Vitals (`capture_performance` mit `web_vitals`) | an | LCP, INP und CLS bei echten Besuchern für SL SEO |

- **Ausgenommen von der automatischen Erfassung und den Heatmaps** sind jedes Element mit `data-mess-maskiert` (Abschnitt 7) und der Bereich der Bestellstrecke, in dem eingegebene Daten stehen, also die Formulare auf `/de/anfrage/kontakt` und die Zusammenfassung auf `/de/anfrage/pruefen` und der Danke-Seite. Diese Bereiche tragen zusätzlich die Klasse `ph-no-capture`, mit der PostHog ein Element und alles darin auslässt.
- **Adressen** in diesen Ereignissen (`$current_url`, `$pathname`, `$referrer`, auch in `$pageleave`, `$autocapture` und den Web Vitals) werden vor dem Senden gekürzt wie in Abschnitt 3.
- Die Werte von Klick- und Scrollkarte, etwa Koordinaten und Scrolltiefe, sind keine Eingaben und dürfen mit.
- Braucht die Scrollkarte trotz `seite_aufruf` den automatischen Seitenaufruf von PostHog, meldet CC-Shop das im BERICHT zu TR4. Eingeschaltet wird er dann nur über eine Änderung dieses Vertrags.

## 4. Ereignisse
Alle Ereignisse aus dem Messplan 16191419. Die Spalte „Zusätzliche Angaben“ nennt, was zu den Pflichtangaben aus Abschnitt 3 hinzukommt.

| Bereich | Ereignis | Zusätzliche Angaben | Beantwortet |
|---|---|---|---|
| Alle Seiten | `seite_aufruf` | keine | Wie oft wird welche Seite aufgerufen |
| Alle Seiten | `seite_verlassen` | `verweildauer` in Sekunden, `scrolltiefe` in Vierteln (`25`, `50`, `75`, `100`) | Wie lange bleibt jemand, wie weit liest er |
| Alle Seiten | `klick_cta` | `element`, `abschnitt`, `ziel` | Welcher Knopf wird genutzt, welcher übersehen |
| Alle Seiten | `klick_menue` | `element`, `abschnitt`, `eintrag` | Wie finden Besucher ihren Weg |
| Alle Seiten | `klick_fuss` | `element`, `abschnitt`, `eintrag` | Wie finden Besucher ihren Weg |
| Alle Seiten | `abschnitt_sichtbar` | `abschnitt` | Welcher Abschnitt wird überhaupt gesehen |
| Startseite, Reihenseiten | `film_start` | `platz` | Tragen die Filme oder kosten sie nur Ladezeit |
| Startseite, Reihenseiten | `film_ende` | `platz` | Tragen die Filme oder kosten sie nur Ladezeit |
| Reihenseiten | `reihe_modell_gewaehlt` | `modell` | Welches Modell zieht |
| Reihenseiten | `reihe_verweis` | `element`, `abschnitt`, `ziel` | Wird der Verweis zur Ultra-Seite genutzt |
| Geräteübersicht | `filter_gesetzt` | `filter`, `wert` | Wonach suchen Besucher |
| Geräteübersicht | `kachel_klick` | `element`, `abschnitt`, `reihe` | Wonach suchen Besucher |
| Modellseite | `faq_geoeffnet` | `frage`, `modell` | Welche Fragen sind offen, bevor jemand konfiguriert |
| Modellseite | `vergleich_geoeffnet` | `modell` | Welche Fragen sind offen, bevor jemand konfiguriert |
| Konfigurator | `kfg_start` | `modell` | An welcher Wahl bleibt jemand hängen |
| Konfigurator | `kfg_filter` | `modell`, `filter`, `wert` | An welcher Wahl bleibt jemand hängen |
| Konfigurator | `kfg_ausfuehrung` | `modell`, `ausfuehrung`, `rate` | An welcher Wahl bleibt jemand hängen |
| Konfigurator | `kfg_laufzeit` | `modell`, `laufzeit`, `rate` | An welcher Wahl bleibt jemand hängen |
| Konfigurator | `kfg_baustein` | `modell`, `baustein`, `gewaehlt` (`ja` oder `nein`), `rate` | An welcher Wahl bleibt jemand hängen |
| Konfigurator | `kfg_in_warenkorb` | `modell`, `ausfuehrung`, `laufzeit`, `rate` | Wie viele Konfigurationen werden fertig |
| Warenkorb | `korb_ansicht` | `positionen`, `summe_raten` | Was fliegt wieder raus |
| Warenkorb | `korb_menge` | `positionen`, `summe_raten` | Was fliegt wieder raus |
| Warenkorb | `korb_entfernt` | `positionen`, `summe_raten`, `art` (`geraet` oder `baustein`) | Was fliegt wieder raus |
| Bestellstrecke | `anfrage_kontakt` | `schritt` | Wo bricht die Bestellanfrage ab |
| Bestellstrecke | `anfrage_pruefen` | `schritt` | Wo bricht die Bestellanfrage ab |
| Bestellstrecke | `anfrage_gesendet` | `schritt` | Wo bricht die Bestellanfrage ab |
| Bestellstrecke | `formular_fehler` | `feld`, `fehlerart`, nie der Inhalt | Welches Feld ist die Hürde |
| Lizenzen, Leistungen | `produkt_wahl` | `baustein` | Werden Lizenzen und Managed Workplace dazugebucht |
| Lizenzen, Leistungen | `produkt_in_warenkorb` | `baustein` | Werden Lizenzen und Managed Workplace dazugebucht |
| Stories | `story_gelesen` | `scrolltiefe`, `kategorie` | Welche Themen werden zu Ende gelesen |
| Stories | `story_zu_geraet` | `element`, `ziel` | Bringen Stories Besucher zu den Geräten |
| Fehlerseiten | `fehler_404` | `aufgerufen`, `herkunft` | Welche toten Links gibt es |
| Einwilligung | `einwilligung_ja` | keine, auch keine Pflichtangaben | Wie groß ist der Anteil, den wir sehen |
| Einwilligung | `einwilligung_nein` | keine, auch keine Pflichtangaben, gesendet erst nach Freigabe (Abschnitt 8) | Wie groß ist der Anteil, den wir sehen |

**Regeln zu den Angaben**
- `ziel`: Pfad des Ziels ohne Parameter, bei einem Ziel außerhalb des Shops nur der Host.
- `modell`, `ausfuehrung`, `reihe`, `baustein`: die Schlüssel aus `modelle.json`, `products.json` und `bausteine.json` (MODELLE.md, DATA-CONTRACT.md, BAUSTEINE.md), nie der angezeigte Name.
- `laufzeit`: Monate, `24`, `36` oder `48` (DATA-CONTRACT.md).
- `rate` und `summe_raten`: die Monatsrate in Euro als Zahl, so wie der Shop sie anzeigt. Raten sind öffentlich (E-099). Einen Kaufpreis gibt es nicht und er wird nie gesendet.
- `positionen`: Anzahl der Positionen im Warenkorb, keine Liste.
- `filter` und `wert`: Name des Filters und gewählter Wert als Schlüssel, etwa `groesse` und `13`, nie freier Text.
- `frage`: fester Name der Frage aus `data-mess`, nie ihr Wortlaut.
- `kategorie`: Slug der Kategorie aus Sanity.
- `platz`: fester Name des Films aus `data-mess`, etwa `hero` oder `rampenlicht`.
- `schritt`: `kontakt`, `pruefen` oder `gesendet`.
- `feld`: Name des Felds aus dem Formular, etwa `email` oder `firma`. `fehlerart`: `pflicht`, `format`, `laenge` oder `server`. Der Inhalt eines Felds wird nie gesendet, auch nicht gekürzt oder verschlüsselt.
- `aufgerufen`: aufgerufener Pfad ohne Parameter. `herkunft`: nur der Host der verweisenden Seite, leer bei direktem Aufruf.
- `anfrage_gesendet` wird erst gesendet, wenn der Server die Anfrage angenommen hat. Es trägt nie die Nummer der Bestellanfrage.

### 4.1 Namen der Elemente und Abschnitte
Die Werte für `data-mess` und `data-mess-abschnitt` legt CC-Shop in TR4 an. Bis dahin gilt die Regel aus Abschnitt 3. Die Liste wird danach hier eingetragen, je Seitenart eine Tabelle mit Element, Abschnitt und Ereignis.

## 5. Trichter
In PostHog fest angelegt, jeder Schritt mit dem Ereignis, das ihn misst.

1. **Vom Einstieg bis zur Anfrage:** `seite_aufruf` mit `seitenart` `startseite` oder `reihe`, `seite_aufruf` mit `seitenart` `modell`, `kfg_start`, `kfg_in_warenkorb`, `anfrage_kontakt`, `anfrage_pruefen`, `anfrage_gesendet`.
2. **Von der Story zum Gerät:** `seite_aufruf` mit `seitenart` `story`, `story_zu_geraet`, `kfg_start`.
3. **Von der Übersicht zum Konfigurator:** `seite_aufruf` mit `seitenart` `uebersicht`, `seite_aufruf` mit `seitenart` `modell`, `kfg_start`.

## 6. Nie erfasst
- Inhalte von Eingabefeldern, in keinem Ereignis und in keiner Aufzeichnung.
- Name, Firma, E-Mail, Telefon, auch nicht als Prüfsumme oder gekürzt.
- Die Nummer der Bestellanfrage (`SL-JJJJMMTT-XXXXXX`, E-249) im Klartext, weder als Angabe noch in einer Adresse noch sichtbar in einer Aufzeichnung.
- Parameter aus Adressen, also auch keine Positionen aus `?pos=` und keine Mess-Parameter.
- Kaufpreise, Einkaufspreise, Aufschläge oder Faktoren. Es gibt sie im Shop nicht (E-099). Raten dürfen mit.
- PostHog legt keine Person mit Namen oder E-Mail an. `identify` mit Daten aus der Anfrage ist verboten, Besucher bleiben anonym.
- IP-Adressen werden nicht gespeichert. Das regelt die Einstellung „Discard client IP data“ im PostHog-Projekt, für Organisationen in der EU laut PostHog die Voreinstellung. Sie wird im Projekt eingestellt und dort geprüft, nicht im Code. Ihr Stand steht nicht im Hub.

## 7. Aufzeichnung
- Aufzeichnungen einzelner Besuche nur mit Einwilligung. Sie starten erst nach dem Ja, nie vorher, und enden sofort mit einem Widerruf.
- Sie laufen auf allen indexierten Seiten und in der Bestellstrecke.
- Alle Eingabefelder sind maskiert (`maskAllInputs`).
- Zusätzlich maskiert ist jedes Element, das eingegebene Daten oder die Nummer der Bestellanfrage als Text zeigt, etwa die Zusammenfassung auf `/de/anfrage/pruefen` und die Danke-Seite. Solche Elemente tragen das Attribut `data-mess-maskiert`, die Aufzeichnung maskiert diesen Selektor (`maskTextSelector`).
- Ein gemeinsames Ja gilt für Analyse und Aufzeichnung, unter Vorbehalt der Datenschutzprüfung (E-273, Punkt 4). Verlangt sie eine getrennte Einwilligung, gilt Abschnitt 8.

## 8. Aus, bis der Datenschutz freigibt
| Punkt | Was gilt, solange es aus ist |
|---|---|
| Grundzählung der Ablehner ohne Cookies (`cookieless_mode` mit `on_reject`) | Nach einem Nein und im Zustand `offen` sendet der Shop nichts, auch nicht `einwilligung_nein`, der Anteil der Ablehner bleibt unbekannt. |
| Verknüpfung eines Besuchs mit dem HubSpot-Deal | Der Deal bekommt keinen Link auf den Besuch und PostHog keine Angabe aus der Anfrage, der Besuch bleibt anonym und unverknüpft. |
| Getrennte Einwilligung für die Aufzeichnung | Es gibt keinen eigenen Schalter, das eine Ja gilt für Analyse und Aufzeichnung, verlangt der Datenschutz die Trennung, geht die Gestaltung zurück an Sascha und dieser Vertrag wird geändert. |
| Auswertung mit KI über PostHog AI im Projekt | PostHog AI bleibt im Projekt ausgeschaltet, weil dafür laut Hinweis im Konto Daten an weitere Anbieter gehen (NACHTRAG von SL SEO 16191467 an 8132), ausgewertet wird nur mit den Werkzeugen von PostHog ohne KI. |
| Auswertung mit KI über den lesenden Zugriff per MCP für SL SEO und den Sales-Chat | Es gibt keinen Zugang per MCP zum PostHog-Projekt, weil dabei Ergebnisse von Abfragen an den Anbieter des Chats gehen. Bis zur Freigabe hat keine Rolle Zugang zum PostHog-Projekt. Ans Board gehen nur zusammengefasste Zahlen, nie Aufzeichnungen oder einzelne Besuche. |

Freigeschaltet wird jeder Punkt nur mit einer E-Nummer im Logbuch und einer Änderung dieses Vertrags.

## 9. Ausschlüsse
- **beta bleibt gesperrt (E-205).** Auf `beta.surface.love` und allen Testdomains aus ROUTEN-UND-SEO.md Abschnitt 1 gibt es kein Skript von PostHog. Der Schlüssel aus Abschnitt 11 ist dort nicht gesetzt.
- **Probe auf beta.** Damit Sascha die Leiste vor der Freigabe auf beta sieht (Manifest Abschnitt 7), zeigt beta mit der Probe-Variablen aus Abschnitt 11 Leiste und Link „Einwilligung ändern“. Die Wahl wird in `sl_einwilligung` gemerkt wie auf Produktion. PostHog wird dabei nie geladen und nichts gesendet, auch nicht nach dem Ja.
- **Eigene Zugriffe** werden ausgeschlossen, über den Filter für interne Nutzer in den Einstellungen des PostHog-Projekts. Die Werte des Filters stehen nicht im Hub. Wer im Team auf surface.love arbeitet, lehnt in der Leiste ab oder wird über den Filter erkannt.
- Die interne Bausteintafel `/de/bausteine` und die Schnittstellen unter `/de/api/` senden keine Ereignisse.

## 10. Ladeverhalten und SEO
Regeln aus E-273 Punkt 9, Wortlaut von SL SEO (16191433 an 8132).
- Die Leiste steht nicht im ersten HTML der Seite als Inhalt vor `main` und ist keine Überschrift.
- Keine Layoutverschiebung: Die Leiste liegt über der Seite und schiebt nichts.
- Das Skript von PostHog lädt nie blockierend, erst nach dem Ja.
- Kein Mess-Parameter in Kanonik, Sitemap oder internen Links.
- CLS, LCP und INP bei 390 und 1280 vorher und nachher stehen im BERICHT des Baus.
- Die Leiste verdeckt die Links zu Impressum und Datenschutz nicht, ebenso nicht die klebende Ratenleiste im Konfigurator und die feste Leiste der Bestellstrecke am Handy. Wie sie zusammen stehen, entscheidet der Entwurf (TR2).

## 11. Schalter
- Der Shop zeigt die Leiste, lädt PostHog und zeigt den Link „Einwilligung ändern“ nur, wenn die Umgebungsvariable `POSTHOG_KEY` gesetzt und nicht leer ist. Fehlt sie und ist auch die Probe nicht gesetzt, verhält sich der Shop wie heute.
- Der Schlüssel wird zur Laufzeit auf dem Server gelesen und an die Seite gegeben, nicht beim Build eingebaut. Deshalb kein Name mit `NEXT_PUBLIC_`. Ein- und Ausschalten braucht nur das Setzen oder Entfernen der Variablen und einen Neustart der App, keinen neuen Build.
- **Probe:** Ist die Umgebungsvariable `EINWILLIGUNG_PROBE` auf `1` gesetzt, zeigt der Shop Leiste und Link „Einwilligung ändern“ und merkt die Wahl in `sl_einwilligung`, lädt aber nie PostHog und sendet nichts, auch wenn `POSTHOG_KEY` gesetzt wäre. Sie wird wie `POSTHOG_KEY` zur Laufzeit auf dem Server gelesen, ohne `NEXT_PUBLIC_`. Sie ist nur für beta und die Testdomains gedacht und auf Produktion nie gesetzt. Die Sperre von beta (E-205) bleibt davon unberührt.
- Der Host ist die EU-Cloud von PostHog und steht im Code, nicht in einer Variablen. Ein Umweg über eine eigene Adresse kommt nur über eine Änderung dieses Vertrags.
- Der Schlüssel liegt nur im Key Vault, in Hostinger nur als Umgebungsvariable (E-273, Punkt 8, HOSTINGER-RULES.md). Er steht nie im Repo, nie in einem Bericht, nie in einer Ausgabe. Eingetragen ist der Name in INFRA.md Abschnitt 7.
- Start am 30.11.2026 (E-277, ersetzt E-274): Die Leiste mit PostHog geht nur im selben Release wie die Datenschutzerklärung mit dem Abschnitt zu PostHog auf Produktion, nie ohne sie. `POSTHOG_KEY` setzt Sascha erst nach grünem Release und Health. Die externe Datenschutzprüfung wird nachgeholt, ihr Ergebnis steht an 8216, was sie ändert, kommt über eine Änderung dieses Vertrags. Die Punkte in Abschnitt 8 bleiben aus bis zu ihrer Freigabe.

## 12. Pflege
- Neue Ereignisse, neue Angaben, neue Seitenarten und neue Werte kommen nur über eine Änderung dieses Vertrags per Hub-PR. Der Shop sendet nichts, was hier nicht steht.
- Einen Namen, der einmal ausgewertet wird, benennt niemand um. Wird ein Ereignis abgelöst, bleibt seine Zeile stehen, mit dem Hinweis, seit wann es nicht mehr gesendet wird.
- Nach TR4 trägt Claude Hub die Namen der Elemente und Abschnitte in Abschnitt 4.1 ein.
