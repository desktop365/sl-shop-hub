# Anfrage-Kontrakt, Endpunkt und Schlüssel

Maßgeblich für die Anfrage-Logik des Neu-Zweigs. Die Logik stammt aus dem ersten Anlauf, früher archive/KONZEPT.md Abschnitt 11. Sie gilt unverändert, nur das Ziel ist jetzt die Hostinger-Node-App als Next.js-API-Route, nicht mehr ein FastAPI-Dienst auf Cloud Run.

## Stand, ehrlich
Stand 25.11.2026: Der Endpunkt ist als Next.js-API-Route gebaut (B4, 7877) und läuft seit dem Livegang am 24.11.2026 auf beta.surface.love und surface.love. HubSpot-Private-App, Graph-App-Registrierung und Turnstile-Widget sind eingerichtet, die Schlüssel stehen als Umgebungsvariablen der Hostinger-Apps.

## 1. Zweck
Der Neu-Zweig verkauft nicht, er nimmt eine unverbindliche Anfrage entgegen. Aus einer Anfrage entsteht ein Deal in HubSpot und eine Mail an Sales. Der Warenkorb ist eine eigene Seite mit Schritten wie bei einem Kauf (E-179), rechtlich bleibt es eine unverbindliche Anfrage. Keine Zahlung, kein Kundenkonto.

## 2. Ablauf des Endpunkts /api/anfrage
1. Eingaben validieren. Unter den Positionen muss immer mindestens ein Gerät sein, sonst 400 `positionen` (E-182, E-287 Punkt 1). Zubehör, Lizenzen und Leistungen sind nur Zusätze zu einem Gerät, eine Anfrage nur mit Zubehör oder nur mit Lizenzen ist nicht möglich, siehe BAUSTEINE.md. Artikel mit `listed: false` bietet der Shop nicht an, darunter der Surface Business Pen 2 (IVD-00001) und die Type Cover Pro 8/9 mit CH/Lux- und mit Eng/NL/PL-Belegung (E-287 Punkte 7 und 8, DATA-CONTRACT.md, Feld `listed`).
2. Turnstile serverseitig prüfen, bei Fehlschlag 400. Das Widget steht auf der Seite „Prüfen“ direkt vor dem Absenden. Nach einem Fehlschlag setzt die Seite es zurück, damit ein neuer Versuch ein neues Zeichen hat (E-182).
3. HubSpot, nur wenn aktiviert, Kontakt upserten und Deal anlegen, Fehler nur loggen.
4. Mail über Microsoft Graph, nur wenn aktiviert, Token holen, sendMail an das interne Ziel.
5. Antwort nach E-090 (03.11.2026). Mit 200 und der Anfrage-ID antworten, sobald mindestens ein Weg zugestellt hat, HubSpot oder Mail. Scheitert ein Weg, kippt das die Antwort nicht, solange der andere zugestellt hat. Hat kein Weg zugestellt, mit 503 antworten, auch wenn beide zur Laufzeit scheitern und nicht nur bei fehlender Konfiguration. Ist gar kein Weg eingeschaltet, antwortet der Endpunkt sofort mit 503, bevor er Eingaben oder Turnstile prüft. Bei 503 zeigt die Seite Telefonnummer und Mailadresse der Storefront, die Eingaben bleiben stehen. Der Prüflauf `INQUIRY_DRY_RUN` ist nur für lokale Tests, er greift nur bei Aufruf über localhost und wird nie auf beta oder live gesetzt.
6. Der Vorgang wird zusätzlich im Anfragen-Log der Datenbank festgehalten, siehe DB-SCHEMA.md Abschnitt 2.5.

Anfrage-ID-Format, SL-JJJJMMTT-XXXXXX, sechs hexadezimale Großbuchstaben, siehe DETAILS.md. Marke, Storefront, Markt und Lane gehen aus der erkannten Domain mit an Deal und Log.

### 2.1 Angabe „Lizenz vorhanden“ je Gerätposition (E-288, E-289 Punkt 3)
- **Feld:** `lizenzVorhanden` an der Gerätposition, wahr oder falsch, optional. Fehlt es, gilt falsch.
- **Bedeutung:** Für dieses Gerät hat das Unternehmen Microsoft 365 Business Premium oder Microsoft 365 Enterprise schon. Die Angabe stammt vom Kunden.
- **Voraussetzung:** Managed Workplace gibt es an einem Gerät nur mit der Position `lizenz_m365_premium` am selben Gerät oder mit `lizenzVorhanden: true`. Für `lizenz_copilot` genügt `lizenz_m365_standard`, `lizenz_m365_premium` oder `lizenzVorhanden: true`. Die Regeln der Wahl stehen in BAUSTEINE.md.
- **Keine Lizenzposition:** Mit `lizenzVorhanden: true` trägt das Gerät keine Position `lizenz_m365_premium`, es entsteht keine Lizenzrate.
- **Antwort 400 ohne Voraussetzung:** Fehlt die Voraussetzung am Gerät, steht also Managed Workplace dort ohne `lizenz_m365_premium` und ohne `lizenzVorhanden: true`, oder `lizenz_copilot` ohne `lizenz_m365_standard`, ohne `lizenz_m365_premium` und ohne `lizenzVorhanden: true`, antwortet der Endpunkt mit 400, `fehler` ist `positionen`, das Feld `abgelehnt` nennt die abgelehnten Positionen. Abgelehnt wird die ganze Anfrage, nichts wird zugestellt. Dieselbe Antwort gibt es für jede andere abgelehnte Position und für eine Anfrage ohne Gerät.
- **Weitergabe:** Die Deal-Position des Geräts in HubSpot und die Mail an Sales nennen die Angabe.

### 2.2 Storefront `lenovo`: Prüflauf bis Gate G0 (E-305, E-352, L16 8450)
Gilt nur für `lenovo`. Für `surface` bleibt Abschnitt 2 unverändert.
- **Auf jedem Host:** Bis Gate G0 (STOREFRONTS.md Abschnitt 7) ist jede Anfrage der Storefront `lenovo` ein Prüflauf, auf `beta.lenovo-online.de` wie auf `lenovo-online.de`. Im Code steht die Sperre als `PRUEFLAUF_BIS_G0`.
- **Nichts wird zugestellt:** kein Kontakt, keine Firma und kein Deal in HubSpot, keine interne Mail und keine Kundenmail.
- **Antwort und Log:** Eine gültige Anfrage bekommt 200 mit Anfrage-ID. Sie steht im Anfragen-Log mit „Prueflauf, nichts zugestellt“ und als Zeile im Server-Log. Prüfungen und Ablehnungen aus Abschnitt 2 gelten weiter.
- **Unabhängig von Schaltern:** Die Sperre hängt nicht an `INQUIRY_DRY_RUN`, `HUBSPOT_ENABLED` oder `MAIL_ENABLED`. `beta.lenovo-online.de` teilt die Umgebung mit `beta.surface.love` (E-308).
- **Storefront aus dem Host:** Der Endpunkt erkennt `lenovo` selbst aus dem Host-Kopf, auch wo der Build sonst ohne Kopfzeilen auflöst. Sonst würde eine Lenovo-Anfrage als `surface` zum Deal.
- **Ende der Sperre:** Sie entfällt erst mit G0, als eigene Änderung an diesem Vertrag und im Shop.

**Storefront am Deal.** Den Storefront tragen `sl_marke` (Surface, Lenovo) und `sl_deal_quelle` (surface.love, lenovo.online), siehe HUBSPOT.md. `lenovo.online` ist der Auswahlwert in HubSpot, nicht die Domain, die Umstellung ist offen bis G0 (E-354). Es gibt kein eigenes Feld dafür.

## 3. HubSpot, zwei Zugänge
- MCP im Betriebs-Cowork, für die tägliche Arbeit am CRM durch dich und die Agenten.
- API-Token aus dem Shop, mit dem der Anfrage-Endpunkt automatisch den Deal anlegt. Das ist ein eigener Private-App-Token, getrennt vom MCP.

HubSpot ist nachgelagert, keine Preisquelle. Der Shop-Deal landet in der SL-Pipeline auf der Stufe Shop Anfrage, siehe HUBSPOT.md.

## 4. Umgebungsvariablen, Schlüssel
Werte nur als Umgebungsvariable der Hostinger-App, nie im Repo, nie öffentlich, außer dem öffentlichen Turnstile-Sitekey.
- GRAPH_TENANT_ID, GRAPH_CLIENT_ID, GRAPH_CLIENT_SECRET, für den App-only-Mailversand über Graph.
- MAIL_SENDER, technischer Absender shop@surface.love, nie angezeigt. MAIL_TO, Ziel sales@surface.love. MAIL_ENABLED.
- HUBSPOT_ACCESS_TOKEN, der Private-App-Token. HUBSPOT_ENABLED. HUBSPOT_PIPELINE_ID, die SL-Pipeline. HUBSPOT_DEAL_STAGE_ID, Standard Shop Anfrage, Wert 5550972114.
- TURNSTILE_SECRET, plus der öffentliche Turnstile-Sitekey TURNSTILE_SITEKEY.
- INQUIRY_DRY_RUN, nur lokal, siehe Abschnitt 2 Punkt 5. Auf beta und live nie gesetzt.

Reply-To der Antwortmails ist sales@surface.love, siehe DETAILS.md.

## 5. Einrichtung im neuen Stack, erledigt bis zum Livegang am 24.11.2026
- Endpunkt als Next.js-API-Route bauen, inhaltlich wie oben.
- HubSpot-Private-App im Portal 145452563 anlegen oder prüfen, Token setzen.
- Graph-App-Registrierung für shop@surface.love prüfen oder anlegen, App-only-Berechtigung Mail.Send, Zustimmung erteilen.
- Turnstile-Widget prüfen, Hostnamen um worklove.shop und surface.love ergänzen. Erledigt am 03.11.2026: Widget SLSHOP im SL-Cloudflare-Konto, Sitekey 0x4AAAAAADmruW75S_EfYCVr, Modus managed, ohne Pre-Clearance, Hostnamen jetzt beta.surface.love, worklove.shop, surface.love und die alte Cloud-Run-Adresse. Ablage des Secrets siehe Vorgang 7877.

## Abgelöst am 04.12.2026 (E-287)
Bisher galt in Abschnitt 2, Punkt 1 (E-286 Punkt 7, H1b): „Unter den Positionen muss mindestens ein Gerät oder ein Zubehörteil sein, sonst 400 `positionen`. Eine Anfrage nur mit Zubehör ist erlaubt (E-286, Punkt 7). Beim Zubehör ohne Gerät ist die Menge je Teil frei, die Laufzeit ist die des Warenkorbs. Lizenzen, Garantie und Managed Workplace gibt es weiter nur zusammen mit einem Gerät (E-182).“ Diese Fassung ging nicht live. Damit ist auch der Abschnitt „Abgelöst am 04.12.2026 (E-286)“ unten überholt, die Gerätepflicht aus E-182 gilt wieder auch für Zubehör.

## Abgelöst am 04.12.2026 (E-286)
Bisher galt in Abschnitt 2, Punkt 1 (E-182): „Unter den Positionen muss mindestens ein Gerät sein, sonst 400 `positionen`. Bausteine und Zubehör gibt es nur zusammen mit einem Gerät.“ Für Lizenzen, Garantie und Managed Workplace gilt das weiter, für Zubehör nicht mehr.
