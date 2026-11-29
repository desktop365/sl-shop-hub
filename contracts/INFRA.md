# Infrastruktur, die Umgebung schwarz auf weiß

Hält fest, was wo läuft, damit kein Chat mehr rät. Ergänzt LANDKARTE.md Abschnitt 14 um die konkreten Projekte, Buckets, Zugänge und Domains.

## 1. Hosting, die neue App
- Hostinger, Business-Tarif, gemanagtes Node-Hosting, Server in Frankfurt, IP 92.113.22.128.
- App surface-love-shop, Next.js, verbunden mit GitHub, Auto-Deploy bei jedem Push auf main.
- Datenbank MySQL u704706543_shop2, auf demselben Server, Verbindung über 127.0.0.1, nicht localhost.
- Verwaltung aus Claude Code über das Hostinger-Plugin, projekt-getrennt je Konto, siehe HOSTINGER-RULES.md.
- Arbeitsadresse worklove.shop, live mit Zertifikat. surface-service.com registriert, im Review.

## 2. Google Cloud, zwei Projekte, klar getrennt
- Projekt slshopv2, Projektnummer 197908221956. Enthält den Bucket slshopv2-media in europe-west2. Er hält die Medien und die Live-Dateien products.json und images.json. Der neue Shop liest von hier über GCS_BASE_URL. Das bleibt.
- Seit 26.08.2026 zusätzlich der Bucket slshopv2-assets, ebenfalls Projekt slshopv2, Region europe-west3. Uniform bucket-level access, public access prevention enforced, kein Lifecycle, Aufbewahrung unbegrenzt. Er ist **privat und bleibt privat**, es gibt keine öffentliche URL darauf.
  - `zip/` hält die Pakete aus dem Partnerportal, so wie geladen, je Datum (E-170).
  - `archiv/` hält das Stufe-1-Archiv der Portal-Originale in voller Auflösung, neue Pakete je Datum und Paket.
  - `build/` hält den vollständigen Bau eines Bild-Laufs je Datum, für Neuaufbau und Rückweg (E-170).
  - `backup/` hält die Kataloge vor jedem Upload.
  - `marketing/` hält Marketing- und Kampagnenmaterial.
  - `_katalog.json` im Root ist das Inhaltsverzeichnis des Buckets.
  - Lokal auf einem Arbeitsrechner liegt nur der Stapel, der gerade bearbeitet wird. Alles andere liegt hier (E-170, IMAGES.md Fassung 3).
  - Niemals öffentlich schalten, niemals EK-Daten ablegen. Die beiden Buckets nicht verwechseln: was der Shop liest, liegt in slshopv2-media, nicht hier.
- Projekt slwebai26. Enthält den alten AI-Studio-Shop als Cloud-Run-Dienst in europe-west1. Genau dieser Dienst läuft heute noch unter surface.love. Bleibt live bis zum Umschalten. Offen, Gemini-API-Schlüssel aus dem Privatkonto hierher migrieren.

## 3. Der GCS-Schreibzugang
- Die Preis-Pipeline und die Bild-Pipeline schreiben in den Bucket slshopv2-media.
- Empfehlung, ein dedizierter Service-Account im Projekt slshopv2 mit Schreibrecht nur auf diesen Bucket, Schlüssel nur als Secret der Pipeline, nie im Repo.
- Die Bild-Strecke schreibt mit ihrem eigenen Upload-Dienstkonto, Rolle roles/storage.objectAdmin, begrenzt auf genau zwei Buckets: slshopv2-assets und seit E-169 auch slshopv2-media. Der Schlüssel dazu ist ein Secret der Bild-Strecke und gehört nie ins Repo, nie in eine Ausgabe, nie in einen Bericht.
- Der Shop hat nur Lesezugriff über die öffentliche URL, keinen Schreibzugang.

## 4. Cloudflare
- Cloudflare ist die Kante für surface.love, DNS, CDN, WAF, und das Turnstile-Widget.
- Aktueller Stand, CNAME www auf ghs.googlehosted.com, DNS only, Apex per Weiterleitung auf www. Zeigt also auf den alten Cloud-Run-Shop.
- surface.love bleibt bei Cloudflare.
- Turnstile-Widget, Modus Managed, gegen Spam am Anfrage-Endpunkt, siehe ANFRAGE.md.

## 5. Der Umschaltweg, später
Wenn der neue Shop steht, wandert surface.love bei Cloudflare vom alten Cloud-Run-Dienst auf die Hostinger-App, sonst nichts. Der alte Shop und das Projekt slwebai26 können danach stillgelegt werden. Bis dahin unberührt.

## 6. Öffentliche Aufrufe
- Medien und Daten, https://storage.googleapis.com/slshopv2-media/... , ohne End-Slash in GCS_BASE_URL.
- Bilder je Datei, https://storage.googleapis.com/slshopv2-media/images/{Dateiname}.

## 7. Messung mit PostHog (E-273, TRACKING.md)
- Werkzeug PostHog, Cloud EU (Frankfurt). Regeln, Ereignisse und Ausschlüsse stehen in TRACKING.md.
- Umgebungsvariable der Node-App: `POSTHOG_KEY`. Hier steht nur der Name, nie ein Wert. Der Wert liegt im Key Vault, in Hostinger nur als Umgebungsvariable, gesetzt nach HOSTINGER-RULES.md und der Setz-Regel in ARBEITSWEISE.md.
- Gelesen zur Laufzeit auf dem Server, kein `NEXT_PUBLIC_`. Ist sie nicht gesetzt oder leer, zeigt der Shop keine Leiste und lädt kein Skript. Setzen oder Entfernen schaltet die Messung ohne neuen Build.
- Auf beta und den Testdomains bleibt sie ungesetzt (E-205).
- Umgebungsvariable für die Probe der Leiste: `EINWILLIGUNG_PROBE`, eingeschaltet mit `1`, kein Geheimnis. Sie zeigt auf beta Leiste und Link „Einwilligung ändern“, merkt die Wahl in `sl_einwilligung` und lädt nie PostHog (TRACKING.md Abschnitt 9 und 11). Gelesen zur Laufzeit, kein `NEXT_PUBLIC_`. Auf Produktion ist sie nie gesetzt. beta bleibt gesperrt (E-205).
- „Discard client IP data“ wird im PostHog-Projekt eingestellt und dort geprüft, nicht im Code (TRACKING.md Abschnitt 6).
