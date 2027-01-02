# Routen und SEO (surface.love)

Fassung 2, Stand 05.12.2026, SEO20 leere Story-Kategorien (8335), R1 (8152), SEO10 Teil 2 (8143), R1b (8163), R13 (8183, E-254), die Werte von SL SEO zur Reihenseite Surface Laptop Ultra (16182566 an 8183), H1 Route Zubehör (8319, E-286), H1e SEO-Vorgaben der Zubehörseiten (8319) und die Textquelle der Seite Managed Workplace (8320). Grundlage: E-174, E-176, E-180, E-186, E-215, E-217, E-219, E-228, E-230, E-231, E-234, E-238, E-240, E-242, E-243, E-286, S14 (C9), S16 (Livegang), S17 (Warenkorb), Vertragstext von CC-SEO (SEO05, 8138).
Fassung 1 vom 25.11.2026, W3 (8097), abgeglichen gegen Shop-`main` `0786e2e`, den Zweig `s17-warenkorb` und `https://surface.love/sitemap.xml` (26 Adressen) am 25.11.2026.

## 0. Geltung
- Dieser Vertrag ist die Pflichtquelle für die Punkte 1 (Adressen) und 2 (SEO) der Auswirkungsprüfung nach E-180. Jeder Shop-PR, der eine Route, eine Weiterleitung, eine Kanonik oder die Sitemap berührt, prüft gegen ihn.
- Er gilt für den Storefront `surface` auf `surface.love`. Für `lenovo` gilt der Abschnitt 13, Stand 10.12.2026 (L03, 8409), solange der Storefront nicht live ist.
- Die Werte stehen im Shop-Code: `lib/routen.ts`, `lib/stories/paths.ts`, `next.config.mjs`, `proxy.ts`, `lib/seo/`, `config/storefronts/surface.ts`. Weicht der Code von diesem Vertrag ab, ist das ein Fehler im Code oder es braucht zuerst eine Vertragsänderung per Hub-PR.

## 1. Hosts
| Host | Rolle | Index | Verhalten |
|---|---|---|---|
| `surface.love` | kanonische Domain | ja | einzige Domain mit Kanonik, Sitemap und offener robots.txt |
| `www.surface.love` | Alias | nein | 308 auf `https://surface.love`, in einem Sprung auf das Endziel: die Wurzel direkt auf `/de`, Altpfade direkt auf ihr Ziel aus Abschnitt 8. Im Shop (`proxy.ts`). E-176 sieht 301 vor, 308 ist gleichwertig und nötig, weil das Zertifikat für Stamm und www ohne Proxy an der Kante ausgestellt wird |
| `beta.surface.love` und weitere Testdomains aus `config/storefronts/surface.ts` | Vorstufe | nein | `X-Robots-Tag: noindex, nofollow`, meta noindex, robots.txt `Disallow: /`, leere Sitemap |
| jede unbekannte Adresse, etwa eine Vorschau des Hosters | keine | nein | wie Testdomain |
| Länder `at`, `de`, `dk`, `es`, `fr`, `uk` unter surface.love | Altadressen | nein | 301 auf `https://surface.love/de`, an der Kante (E-176) |
| `blog` und `stories` unter surface.love | Altadressen | nein | 301 auf `https://surface.love/de/stories` ohne Pfad, an der Kante (E-176) |
| `http://` auf jedem Host oben | unverschlüsselt | nein | dauerhaft auf `https://surface.love` mit dem Endziel, in höchstens zwei Sprüngen: zuerst hebt der Hoster auf https, dann leitet der Shop auf die kanonische Adresse. „HTTPS erzwingen“ beim Hoster bleibt eingeschaltet. Mehr als zwei Sprünge sind ein Fehler (E-231, ändert E-219 für http) |
| `cms.surface.love` | Bilder des alten Shops | nein | ohne DNS-Eintrag, keine Weiterleitung |
| `surface-service.com`, `www.surface-service.com` | Domain für „Surface as a Service“ (E-228) | nein | als Ganzes dauerhaft auf die Zielseite „Device as a Service“ im Shop, `/de/device-as-a-service` (E-234), über http und https, in einem Sprung, beim Hoster. Bis die Zielseite live ist, bleibt die Domain, wie sie ist. Ihre robots.txt sperrt den Abruf nicht, sonst folgt Google der Weiterleitung nicht |

## 2. Adressen, Deutsch
Jede öffentliche Adresse trägt die Sprache als erstes Segment. Aktiv ist nur `de`.

| Pfad | Seitentyp | Index | Kanonik | Sitemap | Slug aus |
|---|---|---|---|---|---|
| `/de` | Startseite | ja | selbst | ja | |
| `/de/geraete` | Geräteübersicht, Reiter mit `?reihe=` | ja | selbst, ohne Parameter | ja | |
| `/de/geraete/{reihe}`, also `/de/geraete/surface-pro` und `/de/geraete/surface-laptop` | Reihenseite (E-217) | ja | selbst | ja | `key` in `reihen` von `modelle.json`, Texte aus `content/de/reihen/{reihe}.json` |
| `/de/geraete/surface-laptop-ultra` | Reihenseite, geplant (E-254). Werte im Abschnitt „Reihenseite Surface Laptop Ultra“ unten | ja | selbst | ja | wie oben, Reihenschlüssel `surface-laptop-ultra` |
| `/de/geraete/surface-rtx-spark-dev-box` | Reihenseite, geplant (E-328). Abschnitt „Reihenseite Surface RTX Spark Dev Box“ unten | ja | selbst | ja | wie oben, Reihenschlüssel `surface-rtx-spark-dev-box` |
| `/de/geraete/{modell}` | Modellseite | ja | selbst | ja | `key` in `modelle.json` |
| `/de/geraete/{modell}/konfigurieren` | Zusammenstellung | nein, follow | keine | nein | wie Modellseite |
| `/de/geraete/vergleich` mit `?m=` | Vergleich | nein, follow | keine | nein | |
| `/de/ausstattung` | Ausstattung, nur mit Parametern. Ohne Parameter 308 auf `/de/geraete`, Abschnitt 8 | nein, follow | keine | nein | |
| `/de/anfrage` mit `?pos=` | Warenkorb (E-179) | nein, nofollow | keine | nein | |
| `/de/anfrage/kontakt`, `/de/anfrage/pruefen`, `/de/anfrage/danke` | Anfrage-Schritte und Danke-Seite (S17) | nein, nofollow | keine | nein | |
| `/de/stories` | Surface Stories, Übersicht | ja | selbst | ja | |
| `/de/stories/kategorie/{slug}` | Kategorie. Ohne veröffentlichten Beitrag siehe „Stories-Kategorien“ unten | ja, ohne Beitrag `noindex, follow` | selbst, ohne Beitrag keine | ja, ohne Beitrag nein | Sanity |
| `/de/stories/{slug}` | Beitrag | ja | selbst | ab E-167, Punkt 5 | Sanity |
| `/de/impressum`, `/de/datenschutz`, `/de/agb`, `/de/widerruf` | Rechtstexte | ja | selbst | ja | |
| `/de/device-as-a-service` | Zielseite „Device as a Service“, geplant (E-228, E-234) | ja | selbst | ja | |
| `/de/lizenzen/{slug}`, `/de/leistungen/{slug}` | Produktseiten der Bausteine, Abschnitt 3 | ja | selbst | ja | `slug` in `seiten` von `bausteine.json` |
| `/de/lizenzen`, `/de/leistungen` | noch keine Seite (Stufe 2) | 404 | keine | nein | |
| `/de/zubehoer` | Zubehör-Übersicht, geplant (E-286). Werte im Abschnitt „Zubehörseiten“ unten | ja | selbst | ja | |
| `/de/zubehoer/{slug}` | Zubehör-Detailseite, geplant (E-286). Werte wie oben | ja, dünne Seiten `noindex, follow` | Hauptfarbe des Modells, dünne Seiten keine | nur indexierbare Hauptfarben | `data/zubehoer-slugs.json` im Shop-Repo |
| `/de/bausteine` | Bausteintafel, nur intern | nein, nofollow | keine | nein | |
| `/de/api/…` | Schnittstellen | nein | keine | nein | |
| jeder andere Pfad unter `/de/` | Fehlerseite | 404 | keine | nein | |

Pfade ohne Sprache leiten auf `/de` weiter, siehe Abschnitt 8. `/en/…` ist vorbereitet und leitet bis zur Freigabe des Markts auf die deutsche Fassung.

**Stories-Kategorien (SEO20, 8335).** Kategorie ohne veröffentlichten Beitrag: `noindex, follow`, ohne Kanonik, nicht in der Sitemap. Die Seite bleibt erreichbar und antwortet mit 200. Ab dem ersten veröffentlichten Beitrag ist sie von selbst wieder indexiert, mit Kanonik auf sich selbst und Eintrag in der Sitemap. Gezählt werden nur veröffentlichte Beiträge. Ist Sanity nicht lesbar, schaltet die Seite nicht auf `noindex`. Die Regel gilt weder für die Übersicht `/de/stories` noch für Beiträge. Auf Testdomains und unbekannten Hosts gilt weiter Abschnitt 1.

**Reihe und Modell teilen sich das Segment `/de/geraete/`.** Ein Reihenschlüssel ist nie zugleich ein Modellschlüssel. Ein neuer Modellschlüssel in `modelle.json` darf keinem Reihenschlüssel gleichen, und umgekehrt (MODELLE.md, Abschnitt Reihen). Die 12- und 13-Zoll-Modelle gehören zu `surface-pro` und `surface-laptop`. Surface Laptop Ultra hat seit E-254 eine eigene Reihe `surface-laptop-ultra` und steht zusätzlich als Gruppe auf der Seite `surface-laptop` (MODELLE.md, Zuordnung). Reihenschlüssel `surface-laptop-ultra` und Modellschlüssel `surface-laptop-ultra-1-nvidia` sind verschieden, die Regel oben ist erfüllt.

**Reihenseite Surface Laptop Ultra (E-254).** Adresse `/de/geraete/surface-laptop-ultra`, endgültig. Die Modellseite `/de/geraete/surface-laptop-ultra-1-nvidia` bleibt mit ihrer Adresse bestehen, Titel und Beschreibung ändern sich nach der Tabelle unten. Reihen- und Modellseite dürfen sich in der Suche nicht gegenseitig Konkurrenz machen. Die Werte hat SL SEO an 8132 festgelegt (E-223, E-254, Punkt 5, SL SEO 16182565 an 8132 und 16182566 an 8183), die Begründung steht dort.

| Feld | Wert | Quelle |
|---|---|---|
| Titel (`meta.titel` in `content/de/reihen/surface-laptop-ultra.json`) | „Surface Laptop Ultra as a Service für Unternehmen“ | SL SEO, 16182566 |
| H1 (`hero.h1`) | „Surface Laptop Ultra as a Service“ | SL SEO, 16182566 |
| Beschreibung (`meta.beschreibung`) | 120 bis 155 Zeichen, nach dem Muster aus Abschnitt 9, sagt, wofür das Gerät da ist. Wortlaut CC-Marketing (R15) | SL SEO, 16182566 |
| Index und Kanonik der Reihenseite | Index ja, Kanonik auf sich selbst | SL SEO, 16182566 |
| Sitemap | ja, sobald die Seite live ist | SL SEO, 16182566 |
| Titel der Modellseite `surface-laptop-ultra-1-nvidia` | ändert sich: „Surface Laptop Ultra konfigurieren, as a Service“. Einzige Ausnahme vom Muster „{Modellname} as a Service“, weil Reihe und Modell denselben Namen tragen | SL SEO, 16182566 |
| Beschreibung der Modellseite | ändert sich: Ausführungen, Arbeitsspeicher, SSD und Rate je Ausführung nach vorn. Die Rate nur als Inhalt der Seite, ohne Betrag (Abschnitt 9). Wortlaut CC-Marketing (R15) | SL SEO, 16182566, Master 16182606 |
| H1 und Kanonik der Modellseite | unverändert, Kanonik auf sich selbst. Keine Kanonik von einer der beiden Seiten auf die andere | SL SEO, 16182566 |
| Brotkrume der Modellseite | über `surface-laptop-ultra`, sobald die Reihenseite live ist, bis dahin wie heute | SL SEO, 16182566 |
| Weiterleitungen mit Muster `surface-laptop…` | unverändert auf `/de/geraete/surface-laptop` | SL SEO, 16182566 |

- **Abgrenzung:** Die Reihenseite bedient die Suche nach dem Gerät als Angebot („Surface Laptop Ultra as a Service“, für Unternehmen). Die Modellseite bedient die Auswahl: Ausführungen, technische Daten, Konfigurator.
- **Livegang:** Der neue Titel und die neue Beschreibung der Modellseite gehen im selben Lauf live wie die Reihenseite. Vorher ändert sich die Modellseite nicht. Die Reihenseite geht live, sobald R14 und R15 gemergt und released sind (MODELLE.md, Abschnitt „Reihe Surface Laptop Ultra“).
- **Kachel und Verweis:** Die dritte Kachel und der Verweis aus der Gruppe Ultra zeigen erst auf die Reihenseite, wenn sie live ist (Regel 4.5). Der Linktext nennt „Surface Laptop Ultra“. Die Kacheln stehen erst mit allen drei Reihenseiten (E-239, E-254).
- **Strukturierte Daten:** wie die anderen Reihenseiten, CollectionPage mit ItemList (ein Eintrag), BreadcrumbList, VideoObject nur für Hero und Rampenlicht. Kein Product und kein FAQPage auf der Reihenseite.

**Reihenseite Surface RTX Spark Dev Box (E-328).** Adresse `/de/geraete/surface-rtx-spark-dev-box`, dazu die Modellseite `/de/geraete/surface-rtx-spark-dev-box-1-nvidia`. Beide: Index ja, Kanonik auf sich selbst, Sitemap ja, sobald die Seite live ist. Für die Reihenseite gelten Livegang (Daten und Texte, MODELLE.md), Brotkrume und strukturierte Daten wie bei der Reihenseite Surface Laptop Ultra. Der Product-Block der Modellseite steht nur mit sichtbarer Rate, ohne Rate kein `Product`. Titel, H1 und Beschreibung beider Seiten legt SL SEO vor dem Bau fest, auch ob die Modellseite wegen des gleichen Namens wie beim Ultra vom Muster abweicht.

**Zielseite „Device as a Service“ (E-228, E-234).** Sie liegt unter `/de/device-as-a-service`. Die Adresse ist endgültig und wird nach der Veröffentlichung nicht umbenannt. Eine indexierte Seite mit Kanonik auf sich selbst und Eintrag in der Sitemap. Sie nennt „Surface as a Service“ deutlich, im Titel oder in der H1 und im Text, und wirbt mit Monatsraten, nie mit Kaufpreisen. Bis die Seite live ist, leitet `surface-service.com` nicht weiter. Offen sind der Wortlaut (Auftrag an CC-Marketing beim Bau) und das Aussehen (nach E-233 mit dem Gesamtentwurf v2), nicht die Adresse.

**Zubehörseiten (E-286).** Übersicht `/de/zubehoer`, Detailseite je Teil `/de/zubehoer/{slug}`. Beide Adressen sind geplant und gelten als veröffentlicht, sobald sie auf `surface.love` erreichbar sind (Regel 4.1).

| Feld | Übersicht | Detailseite |
|---|---|---|
| Index | ja | ja, dünne Seiten `noindex, follow` (siehe unten) |
| Kanonik | auf sich selbst | auf die Adresse der Hauptfarbe des Modells (siehe „Farben eines Modells“), dünne Seiten ohne Kanonik |
| Sitemap | ja, sobald live | sobald live, je Modell nur die Hauptfarbe, dünne Seiten nicht |
| Slug | fest | je MSKU einmal festgelegt in `data/zubehoer-slugs.json` im Shop-Repo, Form nach Regel 4.3, nie aus dem Feedtitel (Regel 4.1) |
| Brotkrume | Start › Zubehör | Start › Zubehör › {Teil} |
| Strukturierte Daten | BreadcrumbList, kein Product, keine Rate | BreadcrumbList. Product wie bei den Modellseiten (Abschnitt 9, E-230) nur auf indexierbaren Seiten mit sichtbarer Rate |
| Texte | `uebersicht` in `content/de/zubehoer.json` | `teile.{slug}` dort |

- **Welche Teile eine Seite haben:** Jedes Teil in `data/zubehoer-slugs.json` hat eine Seite. Dazu gehören Texte in `content/de/zubehoer.json` und ein Artikel in `products.json` mit `category` `"zubehoer"` und nicht `listed: false` (DATA-CONTRACT.md). `fits` allein ist keine Bedingung, das Teil braucht aber eine Passung aus `passt_zu` oder `fits` (DATA-CONTRACT.md), denn Zubehör gibt es nur an einem Gerät (E-287 Punkt 1). Ein Teil ohne jede Passung hat keine Seite, seine Adresse zählt wie die eines Teils, das aus dem Angebot gefallen ist. Fremde Tastaturbelegungen und fremde Netzstecker bekommen keine Seite und erscheinen nicht als Variante (E-286, Punkte 3 und 4).
- **Farben eines Modells:** Jede Farbe hat ihre eigene Adresse, für die Suche zählt je Modell eine. Die Kanonik aller Farben zeigt auf die Hauptfarbe, die Hauptfarbe auf sich selbst, und nur sie steht in der Sitemap. Die weiteren Farben sind deshalb nicht `noindex`. Modell, Farbe und Rang der Farben stehen fest in `data/zubehoer-slugs.json`, nie aus Rate oder Bestand berechnet. Fällt die Hauptfarbe aus dem Angebot, rückt die nächste angebotene Farbe nach. Eine Kanonik zeigt nie auf eine Adresse, die weiterleitet.
- **Dünne Seiten:** Eine Detailseite ohne technische Angabe außer „Treiber und Firmware“ ist `noindex, follow`, ohne Kanonik und nicht in der Sitemap. Das gilt für die ganze Farbgruppe des Modells. Maßgeblich ist das wirksame `technik`, aus `zubehoer.json` (DATA-CONTRACT.md), sonst aus den Texten. Der Shop berechnet das, mit belegten Angaben wird die Seite von selbst indexierbar. Dünne Seiten bleiben erreichbar und von der Übersicht verlinkt.
- **„Passt zu“:** Ist `passt_zu` des Teils in `data/zubehoer-slugs.json` leer, steht die Seite ohne den Abschnitt „Passt zu“ (8319, U11b). Die Rangfolge von `passt_zu` und `fits` steht in DATA-CONTRACT.md.
- **Unbekannter oder nie veröffentlichter Slug:** 404.
- **Teil fällt aus dem Angebot:** Erfüllt ein Teil mit veröffentlichter Detailseite die Bedingungen oben nicht mehr, leitet seine Adresse dauerhaft, mit 301 oder 308, auf die Übersicht `/de/zubehoer`, nie 404, und fällt aus der Sitemap (Abschnitt 8). Sein Eintrag in `data/zubehoer-slugs.json` bleibt stehen, damit der Shop die Adresse weiter kennt.
- **Product-Block:** Nur auf indexierbaren Seiten mit sichtbarer Rate, ohne Rate kein `Product`. `lowPrice` im `AggregateOffer` ist die sichtbare Rate der Seite bei 48 Monaten, „ab … netto im Monat“ (E-099), dazu eine `UnitPriceSpecification` mit Monat und Laufzeit. Der Block ist abschaltbar wie bei den Modellseiten. Auf den Zubehörseiten gibt es kein `FAQPage`, auch nicht bei Teilen mit Fragen.
- **Warenkorb:** Zubehör kommt nur zu einem Gerät in den Warenkorb, mit dessen Laufzeit (E-287 Punkt 1). „Hinzufügen“ erzeugt keine eigene Adresse.
- **Ohne passendes Gerät im Warenkorb (E-287 Punkt 2):** Ein Knopf führt zur Wahl eines passenden Geräts, bei einem Modell oder nach der Wahl aus mehreren in dessen Konfigurator mit `?dazu={msku}`, bei Teilen für alle Geräte auf `/de/geraete`. Der Weg zum Gerät steht im ersten HTML und geht ohne Skript. Der Konfigurator bleibt `noindex, follow` ohne Kanonik, die Adresse mit Parameter steht nie in der Sitemap. Regeln der Vorwahl in BAUSTEINE.md.
- **Verweise:** Die Teaser in den sandfarbenen Bereichen („Passt dazu“, Zubehör-Abschnitt der Reihenseiten) zeigen auf die Detailseite, sobald sie live ist (Regel 4.5).

**Brotkrumen:** Start › Geräte › Reihe › Modell. Die Reihenseite endet bei der Reihe, die Modellseite führt über ihre Reihenseite. Bis die Reihenseiten live sind, entfällt die Stufe Reihe, nach Regel 4.5 verlinkt keine Brotkrume eine Adresse, die es noch nicht gibt oder die weiterleitet.

## 3. Produktseiten der Bausteine (W6, 8100)
Entschieden von Sascha am 25.11.2026. Es gibt zwei Segmente, die Slugs tragen den vollen Produktnamen, und es gibt noch keine Übersichtsseiten.

| Seite (`seite` in `seiten`) | Pfad | Index | Kanonik | Sitemap |
|---|---|---|---|---|
| `m365-standard` | `/de/lizenzen/microsoft-365-business-standard` | ja | selbst | ja |
| `m365-premium` | `/de/lizenzen/microsoft-365-business-premium` | ja | selbst | ja |
| `copilot` | `/de/lizenzen/microsoft-365-copilot-business` | ja | selbst | ja |
| `managed` | `/de/leistungen/managed-workplace` | ja | selbst | ja |
| `garantie` | `/de/leistungen/erweiterte-garantie` | ja | selbst | ja |

- **Lizenzen und Leistungen:** `/de/lizenzen` trägt die drei Microsoft-Lizenzen. `/de/leistungen` trägt unsere eigenen Leistungen, also Managed Workplace und die erweiterte Garantie.
- **Slug:** Er steht im Feld `slug` im Block `seiten` von `bausteine.json` (BAUSTEINE.md, Abschnitt „Produktseiten“) und muss genau dem Pfad oben entsprechen. Mit dieser Fassung ist der Slug keine Vorlage mehr. Sobald die Seite auf `surface.love` steht, gilt Regel 4.1.
- **Übersichten:** `/de/lizenzen` und `/de/leistungen` haben in Stufe 1 keine eigene Seite. Sie antworten mit 404 und werden nicht verlinkt. Die Brotkrumen einer Produktseite führen von der Startseite direkt zur Seite. Die Übersichten kommen mit Stufe 2 und werden vorher hier eingetragen. Die Zubehör-Übersicht `/de/zubehoer` (E-286, Abschnitt 2) bringt sie noch nicht mit.
- Die Vormerkung (E-186) liegt im Browser (`sl-vormerkung-v1`) und erzeugt keine eigene Adresse. Danach geht es auf `/de/geraete` weiter.

## 4. Grundregeln für Adressen
1. **Eine veröffentlichte Adresse ändert sich nie ohne 301** und einen Eintrag in der Weiterleitungsliste (Abschnitt 8). Veröffentlicht ist eine Adresse, sobald sie auf `surface.love` erreichbar ist.
2. **Slugs kommen aus den Daten.** Modellseiten aus `modelle.json`, für `lenovo` aus `modelle-lenovo.json`, Produktseiten aus `seiten` in `bausteine.json`, Zubehör aus `data/zubehoer-slugs.json` im Shop-Repo, Stories aus Sanity. Jede Änderung eines Slugs dort ist eine Adressänderung und braucht Regel 4.1.
3. **Form:** Kleinbuchstaben, Ziffern und Bindestrich, höchstens 96 Zeichen, Umlaute als ae, oe, ue und ss.
4. **Parameter tragen Zustand, nie eigenen Inhalt.** Bekannt sind `reihe`, `m`, `pos`, mit F-43 `v` und, mit den Zubehörseiten, `dazu` am Konfigurator. Eine Seite mit Parametern kanonisiert auf die Adresse ohne Parameter oder ist noindex.
5. **Interne Links zeigen nie auf eine Adresse, die weiterleitet.** Navigation, Kopf, Fuß und Stories verlinken das Ziel selbst.
6. **Eine neue Seite steht hier, bevor sie gebaut wird** (E-180). Der Shop-PR nennt den Abschnitt dieses Vertrags.
7. **Ist `modelle.json` nicht lesbar, antwortet keine Reihen- oder Modellseite deshalb mit 301 oder 404.** Der Shop zeigt den zuletzt gelesenen Stand (E-364, MODELLE.md, Abschnitt „Aufbau modelle.json“).

## 5. Kanonik und hreflang
- **Indexierte Seite:** absolute, selbstbezogene Kanonik auf `https://surface.love` plus Pfad, ohne Parameter. Ausnahme sind die weiteren Farben eines Zubehörmodells, ihre Kanonik zeigt auf die Hauptfarbe (Abschnitt 2, „Zubehörseiten“).
- **noindex-Seite:** keine Kanonik. noindex und ein Verweis auf eine andere Adresse widersprechen sich.
- **Testdomain und unbekannter Host:** noindex, keine Kanonik auf `surface.love`.
- **Das Layout setzt keine Kanonik.** Jede Seite setzt ihre eigene, damit keine Unterseite still die Kanonik der Startseite erbt.
- **hreflang:** Solange nur Deutsch ausgeliefert wird, gibt es kein hreflang. Mit der zweiten Sprache (EP9) nennt jede indexierte Seite alle Sprachfassungen und `x-default`. `x-default` zeigt auf die deutsche Fassung, bis es eine Sprachwahl gibt. Die Pfadsegmente je Sprache legt EP9 in diesem Vertrag fest.

## 6. Sitemap
- Nur auf `surface.love`, unter `/sitemap.xml`, bei jedem Abruf neu erzeugt. Jeder andere Host liefert eine leere Sitemap.
- **Drin:** alle Adressen mit „Sitemap: ja“ aus den Abschnitten 2 und 3.
- **Nicht drin:** alle noindex-Seiten, Adressen mit Parametern, `/de/api/…`, `/de/bausteine`, Weiterleitungen und Fehlerseiten.
- **Stand 25.11.2026:** 26 Adressen. Startseite, Geräteübersicht, 15 Modellseiten, Stories-Übersicht, 4 Kategorien, 4 Rechtstexte.
- **Zuwachs:** 5 Produktseiten mit W6, die Beiträge der Stories mit E-167, Punkt 5, 2 Reihenseiten mit E-217, eine dritte mit E-254 nach dem Abschnitt „Reihenseite Surface Laptop Ultra“, eine vierte mit E-328 nach dem Abschnitt „Reihenseite Surface RTX Spark Dev Box“. `lastmod` der Reihenseite kommt aus `content/de/reihen/{reihe}.json`. Mit dem Zubehör (E-286) kommen die Übersicht und je indexierbarem Modell die Adresse der Hauptfarbe dazu (Abschnitt 2, „Zubehörseiten“), ihr `lastmod` kommt aus `content/de/zubehoer.json`.
- `lastmod` nennt die letzte inhaltliche Änderung der Seite, nicht den Zeitpunkt des Abrufs. `changefreq` und `priority` sind erlaubt, Suchmaschinen werten sie kaum.

## 7. robots.txt
- `surface.love`: `Allow: /`, `Disallow: /*/api/`, dazu die Zeile `Sitemap: https://surface.love/sitemap.xml`.
- Jeder andere Host: `Disallow: /`. Dazu wie in Abschnitt 1 `X-Robots-Tag` und meta noindex.

## 8. Weiterleitungsliste
Fertig gestellt am 27.11.2026 nach dem Vertragstext von CC-SEO (SEO05, 8138). Grundsätze:

- **Ein Sprung.** Jede Weiterleitung zeigt direkt auf das Endziel, absolut mit `https://surface.love`. Kein Ziel leitet selbst weiter (E-219).
- **Ausnahme http (E-231):** Eine `http://`-Adresse kommt in höchstens zwei dauerhaften Sprüngen an, zuerst Hoster auf https, dann Shop auf das Endziel. Für `https://` bleibt es bei einem Sprung.
- **Dauerhaft.** 301 oder 308. 307 gibt es nur noch vorläufig: für `/en/…` bis zur Freigabe des Markts und für Pfade ohne Sprache bis zur Sprachwahl.
- **Reihenfolge im Shop:** erst Host und Protokoll, dann die Altpfade, dann Kleinschreibung, dann die Sprache. Die Altpfade werden vor der Kleinschreibung geprüft, weil sie Großbuchstaben tragen können.
- **Altpfade** des alten Shops haben die Form `/{kultur}/{markt}/…`, etwa `/de-de/deutschland/…` oder `/en-gb/united-kingdom/…`. Die Regeln gelten für jede Kultur und jeden Markt und unter `surface.love` wie unter `www.surface.love`.
- **410** steht nur bei den benannten Altmustern in der Tabelle, mit Grund in der Zeile. Jede andere unbekannte Adresse bleibt 404.
- Eine pauschale Weiterleitung ist in der Spalte „Art“ markiert.
- **Bildroute für Vorschaubilder:** `/og/…` ist keine Seitenadresse und fällt nicht unter diese Liste. Eine veraltete Kennung leitet dort mit 302 und kurzer Zwischenspeicherung auf das aktuelle Bild, ohne Karte antwortet sie mit 404 (SEO15, 8177).
- **Bildroute der Instagram-Bilderwand:** Die Bilder der Bilderwand auf `/de/stories` liefert eine eigene Bildroute des Shops in passenden Größen. Sie ist keine Seitenadresse, fällt nicht unter diese Liste und steht nicht in der Sitemap, eine Bild-Sitemap gibt es nicht. Jede Antwort trägt `X-Robots-Tag: noindex`. Die Bilder laufen nicht über `/_next/image`, und `proxy.ts` leitet die Route nicht auf `/de/…` um (E-291 Punkt 5, CC-SEO 16227442 an 8037, Punkt 7.4). Der Pfad ist noch nicht festgelegt und wird mit dem Bau (U12) hier nachgetragen.

| Quelle | Ziel | Code | Art | Ort |
|---|---|---|---|---|
| `http://surface.love/{pfad}`, `http://www.surface.love/{pfad}` | zuerst `https://` mit demselben Host und Pfad, dann das Endziel nach den Zeilen unten | dauerhaft | Muster, höchstens zwei Sprünge (E-231) | erst Hoster („HTTPS erzwingen“ bleibt an), dann Shop, `proxy.ts` |
| `https://www.surface.love/{pfad}` | `https://surface.love/{pfad}`, Endziel nach den Zeilen unten | 308 | Muster | Shop, `proxy.ts` |
| `https://surface.love/` | `https://surface.love/de` | 308 | einzeln | Shop, `proxy.ts` |
| Pfad mit Großbuchstaben, etwa `/DE/geraete` | derselbe Pfad klein geschrieben | 308 | Muster | Shop, `proxy.ts` |
| `/{pfad}` ohne Sprache, außer den Altpfaden und der Wurzel | `/de/{pfad}` | 307 | Muster | Shop, `proxy.ts`, vorläufig bis zur Sprachwahl |
| `/en/{pfad}` | `/de/{pfad}` | 307 | Muster | Shop, `proxy.ts`, bis zur Freigabe des Markts |
| `/stories` | `/de/stories` | 308 | einzeln | Shop, `proxy.ts` |
| `{at,de,dk,es,fr,uk}.surface.love/*` | `https://surface.love/de` | 301 | pauschal | Kante |
| `blog.surface.love/*`, `stories.surface.love/*` | `https://surface.love/de/stories` | 301 | pauschal | Kante |
| `surface-service.com/*`, `www.surface-service.com/*`, über http und https | `/de/device-as-a-service` (E-234) | 301 | pauschal, erst wenn die Zielseite live ist (E-228) | Hoster |
| `/de/katalog` | `/de/geraete` | 308 | einzeln | Shop, `proxy.ts` |
| `/de/konfigurator` | `/de/geraete` | 301 | einzeln | Shop, `proxy.ts` |
| `/de/geraete/{reihe}`, wenn die Reihe kein aktuelles Modell mehr hat oder ihre Texte fehlen (MODELLE.md, Reihen) | `/de/geraete` | 301 | Muster. Die Seite fällt aus der Sitemap, kein 404 (SL SEO 16177375) | Shop, Route der Reihenseite |
| `/de/zubehoer/{slug}` eines veröffentlichten Teils, das aus dem Angebot gefallen ist (Abschnitt 2, Zubehörseiten) | `/de/zubehoer` | 301 oder 308 | Muster. Die Seite fällt aus der Sitemap, kein 404 (8319) | Shop, Route der Zubehörseite |
| `/de/konfigurator/{reihe-generation}` | die Reihenseite: `surface-pro…` auf `/de/geraete/surface-pro`, `surface-laptop…` auf `/de/geraete/surface-laptop`. Bis die Reihenseiten live sind, `/de/geraete` | 301 | Muster | Shop, `proxy.ts` |
| `/de/ausstattung` ohne Parameter | `/de/geraete` | 308 | einzeln | Shop, Seite `ausstattung` |
| `/{kultur}/{markt}/` und `/{kultur}/` | `/de` | 301 | pauschal auf die Startseite | Shop, `proxy.ts` |
| Zubehör: `…/{boutique/accessoires, shop/zubehoer, store/accessories, winkel/accessoires, butik/tilbehoer, tienda/accesorios}/…`, auch Filter und Detailseiten | `/de/zubehoer`, bis die Seite live ist `/de/geraete` | 301 | pauschal auf die Übersicht (E-215, E-286) | Shop, `proxy.ts` |
| Zubehör unter der alten Produktliste: `…/{shop/produkte, store/products, shop/geraete, store/devices, boutique/appareils}/…/{name}`, wenn der Name kein Gerät ist | `/de/zubehoer`, bis die Seite live ist `/de/geraete` | 301 | pauschal auf die Übersicht (E-215, E-286) | Shop, `proxy.ts` |
| Gerät Surface Pro: Name `surface_pro{zahl}` oder `surface_pro_x` | `/de/geraete/surface-pro`, bis dahin `/de/geraete` | 301 | Muster | Shop, `proxy.ts` |
| Gerät Surface Laptop: Name `surface_laptop…` | `/de/geraete/surface-laptop`, bis dahin `/de/geraete` | 301 | Muster | Shop, `proxy.ts` |
| Gerät ohne Angebot: `surface_go…`, `surface_studio…`, `surface_book…`, `surface_duo…` | `/de/geraete` | 301 | pauschal | Shop, `proxy.ts` |
| Gerät ohne verwandtes Ziel: `surface_hub…`, `hololens…` | keins | 410 | Muster. Grund: Konferenz- und Mixed-Reality-Geräte, kein Angebot | Shop, `proxy.ts` |
| Geräteliste ohne Detail, auch mit Filtern, und `…/bundle` | `/de/geraete` | 301 | pauschal | Shop, `proxy.ts` |
| Lizenz mit Detail: `…/{boutique/licences, shop/lizenzen, store/licences, tienda/licencias}/details/{id}/{name}` | nach Liste L unten | 301 | einzeln | Shop, `proxy.ts` |
| Lizenz von Adobe, Visio oder Power BI | keins | 410 | Muster. Grund: nicht im Angebot, in keinem Business-Paket enthalten | Shop, `proxy.ts` |
| Lizenzliste ohne Detail, auch Kategorien | `/de/lizenzen/microsoft-365-business-standard`, mit Stufe 2 auf `/de/lizenzen` | 301 | pauschal | Shop, `proxy.ts` |
| Leistungen: `…/{boutique/services, shop/dienstleistungen, store/services}`, `…/modern-workplace-definition` | `/de/leistungen/managed-workplace` | 301 | pauschal | Shop, `proxy.ts` |
| Service für Geräte: Name `surface_business_support` oder `hardware_service…` | `/de/leistungen/erweiterte-garantie` | 301 | einzeln | Shop, `proxy.ts` |
| `…/{impressum, imprint}` | `/de/impressum` | 301 | einzeln | Shop, `proxy.ts` |
| `…/{datenschutz, privacy-policy, dataprotectionadvice}` | `/de/datenschutz` | 301 | einzeln | Shop, `proxy.ts` |
| `…/{agb, conditions}` | `/de/agb` | 301 | einzeln | Shop, `proxy.ts` |
| `…/{conocimiento, knowledge}/notebook-leasing-fuer-unternehmen` | `/de/geraete` | 301 | einzeln | Shop, `proxy.ts` |
| Inhaltsseiten ohne Gegenstück: `…/{ueber-uns, about-us, vorteile, advantages, voordelen, faq, kontakt, contact, bestell-ablauf, order-process, market-info, markt-info, market-and-culture, sprache-waehlen}` | `/de` | 301 | pauschal auf die Startseite | Shop, `proxy.ts` |
| `…/{bildung, education}` | keins | 410 | Muster. Grund: kein Angebot für Bildung | Shop, `proxy.ts` |
| `…/{karriere, careers}` und Stellenanzeigen | keins | 410 | Muster. Grund: keine Stellenseite | Shop, `proxy.ts` |
| jeder übrige Pfad unter `/{kultur}/…` | keins | 404 | Auffangregel. Kein 410: 410 gilt nur für die benannten Altmuster oben, jede andere unbekannte Adresse bleibt 404 | Shop, Fehlerseite |

**Liste L, Lizenzen des alten Shops nach Name im Pfad**

| Name im Altpfad | Ziel |
|---|---|
| `m365_business_premium`, `microsoft_365_e3`, `microsoft_365_e5`, `office_365_e3`, `office_365_e5`, `m365_apps_enterprise`, `enterprise_mobility_security_e5`, `microsoft_intune`, `azure_active_directory_premium_1`, `azure_active_directory_premium_2`, `microsoft_cloud_app_security`, `exchange_online_protection` | `/de/lizenzen/microsoft-365-business-premium` |
| `m365_business_standard`, `m365_business_basic`, `ms365_apps_business`, `office_365_e1`, `office_365_f3`, `exchange_online_plan1`, `exchange_online_plan2`, `sharepoint_online_plan_1`, `sharepoint_online_plan_2`, `onedrive_for_business_plan_1`, `onedrive_for_business_plan_2` | `/de/lizenzen/microsoft-365-business-standard` |
| alle Namen mit `adobe_`, `acrobat_`, `creative_cloud`, dazu `visio_online_plan_1`, `visio_online_plan_2`, `power_bi_pro` | 410 |

Die Liste ist damit fertig. Die Zeilen der Fassung 1 mit „seit“ stehen in der Git-History, die offene Zeile zu l16b (7203) entfällt.

## 9. Titel und Beschreibung
- **Muster:** Der Shop setzt den Titel als `{Seitentitel}, Surface.Love`. Der Seitentitel in den Daten enthält die Marke nie selbst.
- **Länge:** Seitentitel höchstens 50 Zeichen ohne den Anhang „, Surface.Love“, das Wichtigste steht in den ersten 45 (SL SEO 16181351 an 8132). Beschreibung 120 bis 155 Zeichen. Gilt für alle Seiten.
- **Jede indexierte Seite hat eine eigene Beschreibung.** Keine Seite erbt die Beschreibung der Startseite.
- **Texte** schreibt CC-Marketing. Microsoft-Namen nach IMAGES.md, Punkt 2. Keine Preise von Microsoft, Raten nur aus unseren Daten (E-099).
- **Keine Rate in Titel oder Beschreibung.** Sie ändert sich mit `products.json`, ein Suchergebnis mit einer alten Zahl wäre falsch.
- **Kein „leasen“ und kein „Leasing“ (E-240).** Nicht in Titeln, Beschreibungen, Überschriften, sichtbaren Texten, Alternativtexten und strukturierten Daten. Das Angebot heißt as a Service zur Monatsrate. Ausgenommen sind interne Felder wie `rates.leasing` und `contract_types` sowie die Rechtstexte. Alte Adressen, die das Wort enthalten, leiten nur weiter (Abschnitt 8). Diese Regel gilt für alle Kontrakte, sie steht nur hier.
  - **Einzige Ausnahme (E-242):** Der Satz „Die Rate ist auf Leasing berechnet.“ steht an genau einer Stelle, in der FAQ der Startseite.
- **Muster für Titel und H1 nach E-240** (SL SEO, 16179627 an 8167 und 16179693 an 8132, im Ganzen an 8167):

| Seite | Titel | H1 |
|---|---|---|
| Reihenseite | „{Reihe} as a Service für Unternehmen“ | „{Reihe} as a Service“ |
| Modellseite | „{Modellname} as a Service“ | unverändert (CC-Marketing 16180930 an 8167) |
| Geräteübersicht | „Microsoft Surface für Unternehmen, as a Service“ | unverändert (CC-Marketing 16180930 an 8167) |

  - Die Beschreibung nennt „Monatsrate“ und „Unternehmen“ oder „as a Service“.
  - Kein Wort für eine Vertragsart in Titel, H1 und Beschreibung. Auch kein Ersatz: nicht „mieten“, „Miete“, „Abo“, „Finanzierung“, „Ratenkauf“. Erlaubt sind „as a Service“, „Monatsrate“, „monatlich“, „Laufzeit“, „Rate“.
  - Länge wie oben, dieselbe für alle Seiten.
  - Beispiel Reihenseite Surface Laptop (SL SEO 16181272): Titel „Surface Laptop as a Service für Unternehmen“, H1 „Surface Laptop as a Service“.
  - **Einzige Ausnahme bei der Modellseite:** `surface-laptop-ultra-1-nvidia` heißt „Surface Laptop Ultra konfigurieren, as a Service“, weil Reihe und Modell denselben Namen tragen (Abschnitt 2, „Reihenseite Surface Laptop Ultra“).

| Seitentyp | Titel aus | Beschreibung aus |
|---|---|---|
| Startseite | `content/de/common.json`, `meta.defaultTitle` | `meta.description` |
| Geräteübersicht | `content/de/devices.json`, `modelle.uebersicht.title` | eigener Schlüssel in `devices.json` |
| Reihenseite | `meta.titel` in `content/de/reihen/{reihe}.json` | `meta.beschreibung` dort |
| Modellseite | `meta.titel` in `content/de/modelle/{key}.json`, fehlt er, `title` aus `modelle.json`, für `lenovo` aus `modelle-lenovo.json` | `meta.beschreibung` dort, fehlt sie, die Einleitung ohne Fußnoten, gekürzt auf 155 Zeichen am Wortende |
| Produktseite, außer Managed Workplace | `meta.titel` in `content/de/bausteine/{seite}.json` | `meta.beschreibung` dort |
| Produktseite Managed Workplace (`managed`) | `meta.titel` in `content/de/leistungen/managed-workplace.json`, siehe „Textquelle“ unten | `meta.beschreibung` dort |
| Zubehör-Übersicht | `uebersicht.meta.titel` in `content/de/zubehoer.json` | `uebersicht.meta.beschreibung` dort |
| Zubehör-Detailseite | `teile.{slug}.meta.titel` in `content/de/zubehoer.json` | `teile.{slug}.meta.beschreibung` dort |
| Stories, Kategorie, Beitrag | Sanity, Felder der Seite | Sanity |
| Rechtstexte, Impressum | Titel des Texts | eigener Schlüssel in `content/de/recht.json` |
| noindex-Seiten | Schlüssel der Seite | keine Pflicht |

**Textquelle der Seite Managed Workplace (8320).** `content/de/leistungen/managed-workplace.json` ist die eine Textquelle der Seite `/de/leistungen/managed-workplace`, auch für Überschriften, FAQ und den Namen „Managed Workplace“. Sie gilt, sobald der Umbau der Seite live ist, bis dahin liest die Seite `content/de/bausteine/managed.json`. Adresse, Slug aus `seiten` in `bausteine.json`, Index, Kanonik und Sitemap bleiben unverändert (Abschnitt 3).

**Strukturierte Daten, Product-Block der Modellseiten (E-230):**
- `lowPrice` im `AggregateOffer` ist die sichtbare Rate der Seite, „ab … netto im Monat“ aus `rateFrom.net` des Shops. Nie ein anderes Minimum, nie von Hand gesetzt (E-029, E-030, E-099). Dazu eine `UnitPriceSpecification` mit Monat und Laufzeit.
- **Der Block ist abschaltbar.** Meldet Google einen Verstoß oder eine manuelle Maßnahme, geht er sofort auf Weg B ohne Preis zurück, ohne neue Entscheidung.
- Lizenzen bleiben ohne Preis. Managed Workplace trägt die eigene Rate aus `bausteine.json`.
- Titel und Beschreibung der Modellseite sagen, dass es um as a Service zur Monatsrate geht (E-240, Muster oben). Die Rate selbst steht dort nicht (siehe oben).
- Die Reihenseiten tragen keinen Product-Block, E-230 gilt nur für die Modellseiten (bestätigt von SL SEO an 8152). Sie tragen CollectionPage, ItemList und BreadcrumbList wie im Vertragstext SEO05, dazu VideoObject nur für Hero und Rampenlicht (E-238, SL SEO 16177205, IMAGES.md, Nachtrag Reihenseiten, Punkt 5). Die Filme der Kapitel, der KI und der Sicherheit bekommen keines.
- **`uploadDate` im VideoObject** trägt Datum, Uhrzeit und Zeitzone, etwa `2026-11-28T10:00:00+01:00`, nie nur das Datum (SL SEO 16182566 an 8183).

## 10. Search Console
- **Property:** `surface.love` als Domain-Property. Zugang hat Sascha.
- **Sitemap:** `https://surface.love/sitemap.xml` wird in der Property eingereicht. Das liegt seit dem 24.11.2026 offen bei Sascha.
- **Prüfung:** in den ersten vier Wochen nach dem Livegang wöchentlich, danach monatlich und nach jedem Release mit neuen Adressen. Geprüft werden die Berichte „Seiten“ und „Sitemaps“ sowie die Liste der 404-Fehler.
- **Befunde** gehen als Kommentar an F-18 SEO-Grundlage (7168). Der Master leitet daraus Aufträge ab.
- **Suchbegriffe** je Seitentyp liefert CC-Marketing nach. Sie kommen in diesen Abschnitt.

## 11. Abweichungen am 25.11.2026
Abgleich gegen Shop-`main` `0786e2e` und die Live-Seiten. Behoben werden sie mit einem eigenen Auftrag an CC-Shop, die Texte zu Punkt 4 und 6 liefert CC-Marketing.

1. **Kanonik geerbt:** Das Layout setzt für jede Seite `canonical: /de`. Impressum, Datenschutz, AGB und Widerruf sind indexiert und stehen in der Sitemap, zeigen aber mit ihrer Kanonik auf die Startseite. Die Ausstattung erbt sie ebenso.
2. **noindex mit Kanonik:** Die Zusammenstellung verweist auf die Modellseite, der Vergleich auf sich selbst.
3. **Links auf eine Weiterleitung:** Kopf, Hauptnavigation, Fuß und die Linkziele der Stories zeigen auf `/de/konfigurator`. Diese Adresse leitet mit 301 auf `/de/geraete` weiter.
4. **Beschreibung geerbt:** Geräteübersicht, Impressum und Rechtstexte tragen die Beschreibung der Startseite.
5. **robots.txt** sperrt `/de/api/` nicht. `lastmod` in der Sitemap ist der Zeitpunkt des Abrufs.
6. **Marke doppelt im Titel:** `meta.titel` von `managed` und `garantie` enthält „| Surface.Love“, der Shop hängt „, Surface.Love“ noch einmal an.

## 12. Pflege
- Änderungen nur per Hub-PR mit Eintrag im CHANGELOG.
- Neue Seiten, Slugs und Weiterleitungen kommen vor dem Bau hierher (Regel 4.6).
- Der Master gleicht den Vertrag nach jedem Release mit neuen Adressen gegen die Live-Sitemap ab.

## 13. Lenovo (E-306, E-308, E-100, E-223, L03, 8409)
Stand 10.12.2026, Nachtrag 18.12.2026 (E-352, L03c), Nachtrag 30.12.2026 (Phase 2 des Grundgerüsts 16375473, AUFTRAG 16380630, 8409): die zehn Reihenschlüssel, Brotkrumen und Sitemap je Reihe. Seitenkarte, Titelmuster, Indexregeln und Product-Block nach CC-SEO L11 (8407). Gilt für den Storefront `lenovo` (STOREFRONTS.md). Abschnitt 4 (Grundregeln für Adressen), Abschnitt 5 (Kanonik) und Abschnitt 8 (Weiterleitungen) gelten sinngemäß mit der Domain des Storefronts. Nach Regel 4.6 steht jede Seite hier, bevor sie gebaut wird.

**Hostname bestimmt die Storefront (E-308).** Die App liest den Hostnamen und lädt daraus den Storefront. Ein Build, eine Datenbank, ein Satz Umgebungsvariablen. Ein Host gehört zu genau einem Storefront, nie darf ein Pfad den Storefront wechseln.

| Host | Storefront | Rolle | Index |
|---|---|---|---|
| `lenovo-online.de` | `lenovo` | kanonische Domain, DNS der Produktion erst nach Gate G0 (E-305) | nein bis Gate G3 |
| `beta.lenovo-online.de` | `lenovo` | Vorstufe mit Passwort (E-205), Anfragen bis G0 immer Prüflauf (ANFRAGE.md Abschnitt 2.2) | nein |
| `www.lenovo-online.de` | `lenovo` | Alias, 308 auf `https://lenovo-online.de` wie in Abschnitt 1 | nein |
| jeder andere Host | keiner | wie unbekannter Host in Abschnitt 1 | nein |

**Adressen und Seitenkarte, Deutsch.** Dieselbe Form wie in Abschnitt 2, die Sprache steht als erstes Segment, aktiv ist nur `de`. Die Spalte „Index ab G3“ gilt erst nach Gate G3, bis dahin gilt „SEO bis Gate G3“ unten für jede Zeile.

| Pfad | Seitentyp | Index ab G3 | Kanonik | Sitemap | Grundlage |
|---|---|---|---|---|---|
| `/de` | Startseite mit vier Leitreihen und „Alle Reihen“ | ja | selbst | ja | E-306 |
| `/de/geraete` | Geräte nach Reihen, ohne Typ-Ebene, höchstens drei Karten je Zeile, höchstens zwei Filter. Ziel von „Alle Reihen“ | ja | selbst, ohne Parameter | ja | E-100, E-306 |
| `/de/geraete/{reihe}`, zuerst `/de/geraete/thinkpad-t` | Reihenseite | ja | selbst | ja | `key` in `reihen` von `modelle-lenovo.json` |
| `/de/geraete/{modell}`, etwa `/de/geraete/thinkpad-t14-7-intel` | Modellseite | ja | selbst | ja | `key` in `modelle-lenovo.json`, Form `{modellreihe}-{generation}-{plattform}` (MODELLE.md, Abschnitt „Lenovo“) |
| `/de/geraete/{modell}/konfigurieren` mit `?v=` | Zusammenstellung mit Ausführungsliste | nein, follow | keine | nein | E-307 |
| `/de/geraete/vergleich` mit `?m=` | Vergleich | nein, follow | keine | nein | wie Abschnitt 2 |
| `/de/zubehoer`, `/de/zubehoer/{slug}` | Zubehör, erst mit Lenovo-Zubehör | wie Abschnitt 2, „Zubehörseiten“ | wie dort | wie dort | E-286 |
| `/de/anfrage` und Folgeschritte | Warenkorb, Bestellanfrage | nein, nofollow | keine | nein | wie Abschnitt 2 |
| `/de/impressum`, `/de/datenschutz`, `/de/agb`, `/de/widerruf` | Rechtstexte je Storefront | ja | selbst | ja | STOREFRONTS.md Abschnitt 4 |

- **Modelle der Reihe ThinkPad T:** `thinkpad-t14-7-intel`, `thinkpad-t14-7-amd`, `thinkpad-t14s-7-intel`, `thinkpad-t14s-7-amd`, `thinkpad-t16-5-intel`, `thinkpad-t16-5-amd`, dazu als Vorgängermodell `thinkpad-t16-4-intel`. `thinkpad-t14s-7-snapdragon` ist zurückgestellt (MODELLE.md, Abschnitt „Lenovo“, Kuration): Seite, Index und Sitemap erst mit seinen Daten.
- **Reihenschlüssel der Leitreihen:** `thinkpad-x` (Kachel „ThinkPad X1 und X“), `thinkpad-t`, `thinkpad-p`, `thinkbook`.
- **Reihenschlüssel aller zehn Reihen (AUFTRAG 16380630, Grundgerüst 16375473 Abschnitt 3.1).** Die Nummer ist die Reihenfolge der Kuration (E-015), sie steht in `reihenfolge` (MODELLE.md, Abschnitt „Lenovo“, „Reihen und Gruppen“). Jede Reihe hat genau eine Reihenseite `/de/geraete/{schlüssel}`:

| Nr | Reihe | Reihenschlüssel | Adresse der Reihenseite | Stand |
|---|---|---|---|---|
| 1 | ThinkPad X1 und X | `thinkpad-x` | `/de/geraete/thinkpad-x` | Leitreihe, festgelegt |
| 2 | ThinkPad T | `thinkpad-t` | `/de/geraete/thinkpad-t` | Leitreihe, festgelegt |
| 3 | ThinkPad P | `thinkpad-p` | `/de/geraete/thinkpad-p` | Leitreihe, festgelegt |
| 4 | ThinkBook | `thinkbook` | `/de/geraete/thinkbook` | Leitreihe, festgelegt |
| 5 | ThinkPad L | `thinkpad-l` | `/de/geraete/thinkpad-l` | neu festgelegt |
| 6 | ThinkPad E | `thinkpad-e` | `/de/geraete/thinkpad-e` | neu festgelegt |
| 7 | 2-in-1 | `2-in-1` | `/de/geraete/2-in-1` | neu festgelegt, Arbeitsname |
| 8 | Detachable | `detachable` | `/de/geraete/detachable` | neu festgelegt, Arbeitsname |
| 9 | Mit Grafikkarte | `mit-grafikkarte` | `/de/geraete/mit-grafikkarte` | neu festgelegt, Arbeitsname |
| 10 | Lenovo V | `lenovo-v` | `/de/geraete/lenovo-v` | neu festgelegt |

- **Arbeitsnamen (E-355 Frage 3):** „2-in-1“, „Detachable“ und „Mit Grafikkarte“ bleiben Arbeitsnamen. Die drei Schlüssel können sich noch ändern, solange keine der Seiten auf `lenovo-online.de` erreichbar ist, dann nur per Vertragsänderung. Danach gilt Regel 4.1. Der Titel einer Reihe kommt aus den Daten (`titel` in `reihen`) und steht in keinem Code fest.
- **Ein Reihenschlüssel ist nie ein Modellschlüssel (Abschnitt 2).** Modellschlüssel haben immer Generation und Plattform am Ende (`{modellreihe}-{generation}-{plattform}`, MODELLE.md), Reihenschlüssel nie. Die sechs neuen Schlüssel erfüllen das: `thinkpad-l` ist kein Modellschlüssel, `thinkpad-l13-6-intel` ist keiner Reihe gleich. Die Pipeline prüft es vor dem Upload.
- **Brotkrumen je Reihe:** Start › Geräte › {Reihe} auf der Reihenseite, Start › Geräte › {Reihe} › {Modell} auf der Modellseite, jeweils mit dem `titel` der Reihe aus den Daten. Die Stufe Reihe verlinkt nur eine Reihenseite, die live ist (Regel 4.5). Ein Modell, das in keiner Reihe steht, gibt es nicht (ein Modell steht in genau einer Reihe).
- **Sitemap je Reihe:** Die Adresse einer Reihenseite steht in der Sitemap, wenn die Reihe live ist, also ein gelistetes aktuelles Modell und ihre Texte hat (MODELLE.md, Abschnitt „Reihen und Gruppen“), und erst nach Gate G3. Vorher leitet die Adresse einer Reihe ohne aktuelles Modell oder ohne Texte nach Abschnitt 8 mit 301 auf `/de/geraete`, und die Sitemap bleibt leer (siehe „SEO bis Gate G3“).
- **Kachel und Verweis:** Die Kachel der Geräteübersicht und der Leitreihen der Startseite zeigt erst auf die Reihenseite, wenn sie live ist (Regel 4.5). Eine Reihe ohne Daten hat keine Kachel (E-065).
- **`indexable` bleibt `false` bis Gate G3** für alle zehn Reihen, wie für jede Seite des Storefronts.
- **404 auf `lenovo`:** `/de/stories`, `/de/lizenzen/…`, `/de/leistungen/…`, `/de/device-as-a-service` und alle Surface-Adressen. Keine Weiterleitung zwischen den Domains.
- **Wurzel:** `/` leitet mit 308 auf `/de`. Die Altpfade aus Abschnitt 8 gelten auf `lenovo` nicht.
- **Leitreihen der Startseite (E-306):** ThinkPad X1 und X, ThinkPad T, ThinkPad P, ThinkBook, dazu „Alle Reihen“. Die Kacheln führen auf die Reihenseite. Die Reihenfolge ist Kuration (E-015). Nach Regel 4.5 zeigt eine Kachel erst auf die Reihenseite, wenn sie live ist.
- **Reihe und Modell teilen sich das Segment `/de/geraete/`.** Ein Reihenschlüssel ist nie zugleich ein Modellschlüssel (Abschnitt 2).
- **Modellseite:** Pro Modell, also je Plattform eine eigene Seite. `thinkpad-t14-7-intel` und `thinkpad-t14-7-amd` sind zwei Adressen. Die Ausführung (MTM) hat keine eigene Adresse, sie steht in der Ausführungsliste des Konfigurators.
- **Vorgängermodelle:** Ein Modell mit dem Etikett „Vorgängermodell“ behält seine Adresse, solange Artikel lieferbar sind. Fällt es aus dem Angebot, gilt Regel 4.1: Die Adresse leitet dauerhaft auf die Reihenseite, nie 404.
- **Kanonik und Index:** Eine indexierbare Seite hat die absolute, selbstbezogene Kanonik auf `https://` plus kanonischer Domain des Storefronts plus Pfad, ohne Parameter. Konfigurator, Vergleich und Anfrage-Schritte sind wie bei Surface `noindex, follow` oder `nofollow` ohne Kanonik (Abschnitt 2).
- **Modelldatei nicht lesbar (E-364):** Ist `modelle-lenovo.json` nicht lesbar, antwortet keine Reihen- oder Modellseite deshalb mit 301 oder 404. Der Shop zeigt den zuletzt gelesenen Stand. Die Regeln für 301 aus einzelnen Daten (Vorgängermodell fällt aus dem Angebot, Reihe ohne aktuelles Modell oder ohne Texte) bleiben unverändert.
- **Parameter** tragen Zustand, nie eigenen Inhalt (Regel 4.4).
- **Kein Querverkauf:** Eine Lenovo-Seite verlinkt nie auf `surface.love` und umgekehrt (STOREFRONTS.md Abschnitt 5). Keine Kanonik und keine Weiterleitung zwischen den Domains.

**SEO bis Gate G3 (E-223).** `indexable` bleibt `false` bis Gate G3. Solange gilt für jede Seite des Storefronts:
- meta `noindex, nofollow` und `X-Robots-Tag: noindex, nofollow`, keine Kanonik (Abschnitt 5, noindex-Seite),
- `robots.txt` mit `Disallow: /`, leere Sitemap.

**Titelmuster (L11, 8407).** Der Shop setzt den Titel als `{Seitentitel}, {Name aus der Config}`. Die Längen aus Abschnitt 9 gelten. Die Titelmuster „as a Service“ aus Abschnitt 9 gelten für `lenovo` nicht:

| Seite | Seitentitel |
|---|---|
| Startseite | „Lenovo Notebooks für Unternehmen zur Monatsrate“ |
| Geräteübersicht | „Lenovo Geräte für Unternehmen zur Monatsrate“ |
| Reihenseite | „Lenovo {Reihe} für Unternehmen, Monatsrate“ |
| Modellseite | „{Modell mit Generation} {Plattform} zur Monatsrate“, etwa „ThinkPad T14 Gen 7 Intel zur Monatsrate“ |

- Intel und AMD stehen immer im Namen, sonst sind zwei Seiten gleich.
- Kein „as a Service“, kein Wort für eine Vertragsart (auch nicht „mieten“, „Miete“) und keine Rate in Titel, H1 und Beschreibung.

**Product-Block (E-230, E-334, E-352).** Ein `Product` trägt nur die Modellseite, und nur mit sichtbarer Rate. Fehlt die Rate oder steht dort „Platzhalter“, gibt es **kein `Product`**, nie 0 oder einen Ersatzwert. Die `BreadcrumbList` bleibt. Die Reihenseite trägt wie bei Surface kein `Product`.

Dieser Abschnitt enthält **nur Regeln**. Wortlaut von Titeln, Beschreibungen, Überschriften und Suchbegriffen legt SL SEO fest (Grundlage L11, 8407), er kommt nach G3 hierher. Die Wortwahl folgt E-240, E-246 und E-216, die Raten stehen nur als „ab … netto im Monat“ aus den Daten (E-099), nie ein Kaufpreis. Der Name des Storefronts ist ein Arbeitsname, gelesen aus der Config (STOREFRONTS.md Abschnitt 7), und steht in keinem Titel fest.

**Pflege.** Änderungen nur per Hub-PR mit Eintrag im CHANGELOG (Abschnitt 12). Mit Gate G3 und der Freigabe von SL SEO wird dieser Abschnitt um Hosts mit Index, Sitemap, Titel und Weiterleitungsliste erweitert.

## Abgelöst am 04.12.2026 (E-287, H1f)
Bisher galt im Abschnitt „Zubehörseiten“ (H1, H1c): „`fits` ist keine Bedingung.“ ohne Forderung nach einer Passung, und „**Warenkorb:** Zubehör kann ohne Gerät und zu einem gewählten Gerät in den Warenkorb, mit Laufzeit wie im Warenkorb (E-286, Punkt 7).“

## Abgelöst am 04.12.2026 (8319, H1e)
Bisher galt (H1 bis H1d):

- Abschnitt 2, Zeile `/de/zubehoer/{slug}`: Index „ja“, Kanonik „selbst“, Sitemap „ja“.
- Abschnitt „Zubehörseiten“, Detailseite: Index „ja“. Kanonik „auf sich selbst, auch bei Teilen, die sich nur in der Farbe unterscheiden“. Sitemap „ja, sobald live, je Teil eine Adresse“. Strukturierte Daten „BreadcrumbList, dazu Product wie bei den Modellseiten (Abschnitt 9, E-230)“.
- Abschnitt „Zubehörseiten“, „Teil fällt aus dem Angebot“ und Abschnitt 8, Zeile `/de/zubehoer/{slug}`: „301“.
- Abschnitt „Zubehörseiten“: „**Product-Block:** `lowPrice` im `AggregateOffer` ist die sichtbare Rate der Seite, „ab … netto im Monat“ aus `rate_from.net` des Artikels (E-099), dazu eine `UnitPriceSpecification` mit Monat und Laufzeit. Ohne Rate kein `AggregateOffer`. Der Block ist abschaltbar wie bei den Modellseiten. Weitere Typen, auch FAQPage für die Fragen eines Teils, sind nicht festgelegt.“
- Abschnitt 6, „Zuwachs“: „Mit dem Zubehör (E-286) kommen die Übersicht und je Detailseite eine Adresse dazu“.

## Abgelöst am 04.12.2026 (8319, H1c)
Bisher galt im Abschnitt „Zubehörseiten“ (H1): „**Welche Teile eine Seite haben:** Das Teil steht in `data/zubehoer-slugs.json`, hat Texte in `content/de/zubehoer.json`, und sein Artikel in `products.json` trägt `category` `"zubehoer"`, `fits` und nicht `listed: false` (DATA-CONTRACT.md). Fremde Tastaturbelegungen, fremde Netzstecker und Zubehör ohne passendes Gerät bekommen keine Seite und erscheinen nicht als Variante (E-286, Punkte 3 und 4).“
