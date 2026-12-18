# Bausteine und Zustände, surface.love

Stand `slshopv18-arbeit.html`, Artifact-Version 24, Designsystem Surface.Love V2-2026. Verläufe auf Bild und Film kommen aus dem Token `schleier` (`blue-950`), die Stopps sind feste Werte und als Ausnahme angenommen (A1 bis A4, B1).

Diese Datei trägt die Übersetzung nach React. Der Prototyp wird nicht kopiert. Beschrieben ist die berechnete Wirkung für `data-sf="surface"`, der Block ab Zeile 742 überschreibt die allgemeinen Regeln davor. V18 enthält keinen Lenovo-Zweig mehr. Raten stehen als Daten im Prototyp, es gibt keine Faktoren (E-099). Texte in Anführungszeichen stehen so im Code.

„Gemessen“ heißt: im Prototyp in Chrome ausgeführt, Schirmbreite 1398 px und 372 px, Werte aus `getComputedStyle` und `getAnimations`.

## Token-Brücke

Alle Bausteine laufen über diese Variablen aus dem Block `[data-sf="surface"]` (Zeile 11 bis 36). Die rechte Spalte löst über `ds/surfacelove/tokens.css` auf.

| Variable | Wert im Block | Aufgelöst, hell |
|---|---|---|
| `--sf-accent` | `var(--brand)` | `#00A3E0` |
| `--sf-accent-strong` | `var(--accent-text)` | `#0076A8` |
| `--sf-accent-weak` | `var(--chip-cool)` | `#DFF0F8` |
| `--sf-action` | `var(--action)` | `#FFB23E` |
| `--sf-action-hover` | `var(--action-hover)` | `#CB891A` |
| `--sf-action-ink` | `var(--on-action)` | `#000000` |
| `--sf-focus` | `var(--focus)` | `#000000` |
| `--sf-ink` | `var(--ink)` | `#000000` |
| `--sf-text-2` | `var(--ink-muted)` | `#42494D` |
| `--sf-surface` | `var(--surface)` | `#FFFFFF` |
| `--sf-surface-2` | `var(--surface-raised)` | `#F6F9FA` |
| `--sf-border` | `var(--line)` | `#DFE3E5` |
| `--sf-border-strong` | `var(--control-border)` | `#747C7F` |
| `--sf-logo-ink` | `var(--brand)` | `#00A3E0` |
| `--sf-success` | `var(--success)` | `#007066` |
| `--sf-incoming` | `var(--warning)` | `#734C0F` |
| `--sf-onrequest` | `var(--ink-subtle)` | `#5A6265` |
| `--sf-badge-new-bg` | `var(--surface-raised)` | `#F6F9FA` |
| `--sf-badge-new-ink` | `var(--ink)` | `#000000` |
| `--sf-badge-ref-bg` | `var(--chip-cool)` | `#DFF0F8` |
| `--sf-badge-ref-ink` | `var(--on-chip-cool)` | `#124163` |
| `--sf-font` | `var(--font-sans)` | `"Open Sans", "Segoe UI", Arial, sans-serif` |
| `--sf-w-display` | `300` | gleich |
| `--sf-w-body` | `400` | gleich |
| `--sf-w-strong` | `600` | gleich |
| `--sf-text-display` | `clamp(2.75rem, 1.9rem + 3.6cqw, 4rem)` | gleich |
| `--sf-text-h1` | `clamp(2rem, 1.55rem + 1.9cqw, 2.75rem)` | gleich |
| `--sf-text-h2` | `clamp(1.5rem, 1.3rem + 0.9cqw, 2rem)` | gleich |
| `--sf-text-h3` | `1.125rem` | gleich |
| `--sf-text-body` | `1rem` | gleich |
| `--sf-text-small` | `0.875rem` | gleich |
| `--sf-text-micro` | `0.75rem` | gleich |
| `--sf-w-h2` | `300` | gleich |
| `--sf-tracking-display` | `0` | gleich |
| `--sf-leading-tight` | `1.094` | gleich |
| `--sf-leading-body` | `1.5` | gleich |
| `--sf-radius` | `var(--radius-none)` | `0px` |
| `--sf-radius-sm` | `var(--radius-none)` | `0px` |
| `--sf-radius-btn` | `var(--radius-s)` | `4px` |
| `--sf-shadow-card` | `none` | gleich |
| `--sf-shadow-float` | `none` | gleich |
| `--sf-ease` | `cubic-bezier(.2,.7,.3,1)` | gleich |
| `--sf-dur-1` | `150ms` | gleich |
| `--sf-dur-2` | `260ms` | gleich |
| `--sf-dur-3` | `550ms` | gleich |
| `--sf-pulse` | `3.5s` | gleich, seit E-200 (vorher `0s`) |
| `--sf-tint` | `0%` | gleich |
| `--sf-space-1` | `var(--space-1)` | `4px` |
| `--sf-space-2` | `var(--space-2)` | `8px` |
| `--sf-space-3` | `var(--space-3)` | `12px` |
| `--sf-space-4` | `var(--space-4)` | `16px` |
| `--sf-space-5` | `var(--space-6)` | `24px` |
| `--sf-space-6` | `var(--space-8)` | `32px` |
| `--sf-space-7` | `var(--space-12)` | `48px` |
| `--sf-space-8` | `var(--space-16)` | `64px` |
| `--sf-space-9` | `var(--space-24)` | `96px` |
| `--sf-container` | `1240px` | gleich |
| `--sf-gutter` | `clamp(20px, 4cqw, 40px)` | gleich |

Ergänzungen:

| Punkt | Wert |
|---|---|
| Lokale Überschreibung | `[data-screen-label="Vorteile"]` und `[data-screen-label="Inspiration"]` setzen `--sf-accent-strong` auf `--accent-text-sand` (`#06557F`) |
| Abstand | `--sf-space-5` ist `--space-6` (24 px), `--space-5` im Designsystem ist 20 px. Beide kommen im Code vor, je Baustein steht der tatsächlich benutzte Name |
| Dunkler Modus | `tokens.css` enthält `[data-theme="dark"]`, der Prototyp setzt `data-theme` nie |
| Lokale Variablen je Element | `--d` (Verzögerung, wirkt nur zusammen mit `data-rev`), `--devc` (Gerätefarbe, im Surface-Zweig durch flache Flächen ohne sichtbare Wirkung), `--c` (Farbkreis, Hexwert aus den Daten) |

## Bewegung, Grundregeln

#### Dauern und Kurven

| Name | Wert | Glossar | Einsatz |
|---|---|---|---|
| `--sf-dur-1` | 150 ms | Duration | Hover an Knöpfen und Pfeilen |
| `--sf-dur-2` | 260 ms | Duration | Listenzeilen, Marker, kleine Zustandswechsel |
| `--sf-dur-3` | 550 ms | Duration | Reglerfüllung, Schalter, Tinte, Gerätebild |
| `--sf-ease` | `cubic-bezier(.2,.7,.3,1)` | Ease-out, als Cubic-bezier | Standardkurve überall |
| `--sf-pulse` | `3.5s` | Duration | Herzschlag im Doppelschlag, Periode 3,5 s, seit E-200. Im Prototyp gemessen mit `0s`, also ohne sichtbare Wirkung |
| Überschwingkurve | `cubic-bezier(.34,1.56,.64,1)`, fester Wert, kein Token | Bounce, Näherung (Kurve statt Feder) | `ratepulse`, `chkIn`, Rückfedern des Griffs |
| Zähler im JS | `1 - (1 - p)^3`, 420 ms, fester Wert, kein Token | Ease-out | `animateRate()` |
| Weitere feste Dauern, kein Token | .3s, .35s, .4s, .42s, .45s, .55s, .6s, .7s, .9s, 220 ms | Duration | je Baustein genannt |

#### Keyframes

| Keyframes | Eigenschaft | Dauer, Kurve, Verzögerung | Glossar | Wirkung im Surface-Zweig |
|---|---|---|---|---|
| `revUp` | `transform`, translateY(18px) nach none | .7s, `--sf-ease`, `var(--d,0s)` | Enter, mit Translate. Mit gesetztem `--d`: Stagger | Läuft auf jedem `[data-rev]`, bei jedem Einfügen ins DOM |
| `chkIn` | `transform`, scale(.6) nach scale(1) | 220 ms, Überschwingkurve | Pop in | Auf `.bst.on .chk svg` |
| `ratepulse` | `transform`, scale 1, 1.045, 1 | .42s, Überschwingkurve | Pulse, Näherung (läuft einmal) | Auf `.rate-live.pulse` |
| `slBandFlash` | `border-top-color`, `--brand` nach `--line` | .6s, `--sf-ease` | Pulse, Näherung (einmal, nur Randfarbe) | Auf `.band.flash`, ersetzt `ring` |
| `dlgIn` | `transform`, translateY(12px) nach none | .3s, `--sf-ease` | Enter, mit Translate | Auf `.dlg-in` |
| `sheetUp` | `transform`, translateY(40px) nach none | .35s, `--sf-ease` | Enter, mit Translate | Auf `.dlg.bottom .dlg-in` und `.dlg.zub .dlg-in` unter 760 px |
| `zubSide` | `transform`, translateX(60px) nach none | .4s, `--sf-ease` | Enter, mit Translate | Auf `.dlg.zub .dlg-in` ab 760 px |
| `beat` | `transform`, scale 1, 1.12, 1, 1.08, 1 | `var(--sf-pulse,0s)`, 3 Durchläufe | Pulse | Keine: Dauer 0s auf `.heart.go`, `.logo .heart` hat `animation:none` (gemessen, Prototyp). Der Kopf des Shops nutzt eigene Keyframes `sl-doppelschlag` mit `--sf-pulse` 3,5 s, ohne Ende, still bei reduzierter Bewegung (E-200, S23). `beat` und `.heart.go` gibt es im Shop nicht. |
| `ring` | `box-shadow` | .6s | Pulse, Näherung | Keine: von `slBandFlash` überschrieben |
| `kb` | `transform`, scale und translate, `forwards` | 7s | Scale mit Fill mode, Näherung | Keine: `.scene-art` ist `display:none` |
| `fadeUp` | `transform`, translateY(20px) nach none | .9s | Enter, mit Translate | Keine: `.fx` wird nicht gerendert |
| `morph` | `opacity`, `transform` | .4s | Fade in mit Translate | Keine: `.morph` wird nicht gerendert |

#### Reduced Motion (Glossar: Reduced motion)

| Stelle | Regel |
|---|---|
| CSS, Zeile 61 bis 64 | `@media (prefers-reduced-motion: reduce)`: `*, *::before, *::after {animation:none!important; transition:none!important}`, `[data-rev]{opacity:1!important; transform:none!important}` |
| `REDUCE` im JS | Einmal beim Laden aus `matchMedia` gelesen |
| Medien | `slVideo()` liefert nur Poster, `slVctl()` nichts, `vslot()` im Akkordeon die Szene plus `.tag` „Videoslot: eigenes Material folgt“, `observeMedia()` läuft nicht (gemessen: 0 Videos, 0 `.vctl`) |
| Neigung | `[data-stage]` bindet keine Zeigerereignisse |
| Zahlen | `animateRate()` setzt den Endwert ohne Zählen |
| Rechenhinweis | `updateAus()` zeigt „Rate wird neu berechnet“ nicht |
| Griff | Schließen ohne Bewegung, Rückfedern ohne Transition |
| Punktnavigation | `scrollTo` mit `behavior:"auto"` |

## Breakpoints

Alle Schwellen sind `@container screen`, bezogen auf die Inline-Breite von `.screen`, nicht auf das Fenster. Handy heißt unter der jeweiligen Schwelle, Desktop darüber. Bei `max-width` gilt die Regel unter und bis zur Schwelle.

| Schwelle | Regel | Betroffen |
|---|---|---|
| `max-width:560px` | Kurzzeile statt Langzeile | `.b2 .hl-l`, `.b2 .hl-s` |
| `min-width:560px` | 2 Spalten | `.frow` |
| `min-width:620px` | 2 Spalten | `.uc` |
| `max-width:699px` | Umbruch erlaubt | `.railhead` |
| `min-width:700px` | 2 Spalten | `.typegrid`, `.ref-promise` |
| `max-width:760px` | `min-height:0`, Kampagne mit `padding-top:200px` und eigenem Verlauf | `.b2-in`, `.mood-in`, `.b2 .sl-veil` |
| `min-width:760px` | 3 Spalten, Seitenblatt statt Unterblatt | `.insp`, `.sl-imp-g`, `.dlg.zub` |
| `min-width:800px` | Navigation und Telefon an, Menüknopf aus, 3 Spalten im Fuß | `.nav`, `.phone-l`, `.only-m`, `.ftr-grid` |
| `min-width:820px` | 4 Spalten | `.cyc` |
| `min-width:840px` | 2 Spalten, Punktnavigation an | `.leaf`, `.dots` |
| `min-width:860px` | 2 Spalten, Bahn ohne Scrollen, Bühne klebt | `.vlist`, `.acc`, `.split`, `.kfg`, `.kstage-wrap`, `.bahn` |
| `max-width:899px` | Verlauf für Handy | `.sl-hf-a .sl-veil` |
| `min-width:900px` | 4 Spalten, 3 Spalten, Summenleiste statt Unterleiste | `.uc`, `.sl-rateband-in`, `.aus`, `.aus-sum`, `.aus-bar` |
| `min-width:1000px` | 3 und 4 Spalten | `.typegrid`, `.ref-promise` |

Außerhalb von Container-Regeln:

| Stelle | Bedingung | Wirkung |
|---|---|---|
| `screenStartSurface()` | `state.view === "mobile"` oder `window.innerWidth < 700` | Hero-Video und Poster in der Mobilfassung |
| `SZ` in `pimg()` | Media-Angaben in `sizes`, nur wenn `IMAGES.live` wahr ist | `card`, `leaf`, `stage`, `thumb` |
| `initScreen()` | `(pointer:fine)` | 3D-Neigung der Bühne |

Abgeleitete Größen über `cqw`, ohne feste Schwelle: `--sf-text-display`, `--sf-text-h1`, `--sf-text-h2`, `--sf-gutter`, `.sect`, `.sect-tight`.

## Global

### Seitenraster (`.screen`, `.wrap`, `.sect`, `.sect-tight`, `renderScreen()`, alle Seiten)
Trägt Container-Breite, Seitenrand und vertikale Abschnittsabstände.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | Seite gerendert | `.screen` scrollt vertikal, `overflow-x:hidden`, `container-name:screen`, `isolation:isolate` |
| Blatt offen | `state.sheet` wahr, Klasse `.sheetopen` | `.screen` mit `overflow:hidden` |
| Abschnitt | Markup | `.wrap.sect` und `.wrap.sect-tight` tragen Seitenrand plus vertikalen Abstand |
| An einer Fläche | Klasse `sl-an-flaeche` am Abschnitt | Abstand nach oben 0, auf jeder Breite. Seitenrand, Abstand nach unten und Inhalt bleiben |

Flächen stoßen aneinander (E-270, `DESIGN.md`):
- Fläche ist alles in voller Breite mit Farbe: `surface-brand`, `surface-sand`, `surface-deep`, randloses Bild, randloser Film. Fläche auf Fläche hat Abstand 0. `.sect` und `.sect-tight` stehen nur zwischen Weiß und Weiß und zwischen Fläche und weißem Inhalt. Ein Medium an einer Fläche ist auf jeder Breite randlos.
- Ein Abschnitt, der oben an eine Fläche anschließt, trägt `sl-an-flaeche`, sein Abstand nach oben ist 0. Die Regel hängt an dieser Angabe, nicht an der Nachbarschaft im HTML. Stil in `shop-basis.css`, direkt hinter `.sect` und `.sect-tight`, damit er beide schlägt.
- Abstand nach unten: Steht eine Fläche vor einer Fläche, trägt die obere keinen Abstand nach unten. Beispiel: Die Bühne der Startseite vor dem Abschnitt in Sand hat auf jeder Breite `padding-bottom:0`.
- `sl-an-flaeche` setzt nur Abstand. Sie verbirgt nichts, Text, Überschriften, Medien und Reihenfolge im HTML bleiben (E-223).
- Kein neues Token, kein neuer Baustein.

Tokens: `--sf-surface`, `--sf-ink`, `--sf-font`, `--sf-text-body`, `--sf-leading-body`, `--sf-container`, `--sf-gutter`, `--sf-border-strong` (Scrollleiste). `.sect` `clamp(48px,7cqw,96px)`, `.sect-tight` `clamp(32px,5cqw,64px)`, beide fester Wert, kein Token.

Handy: gemessen bei 372 px Seitenrand 20 px, `.sect` 48 px, `.sect-tight` 32 px.

Desktop: gemessen bei 1398 px Seitenrand 40 px, `.sect` 96 px, `.sect-tight` 64 px, `.wrap` bis 1240 px.

Bewegung: keine.

### Fokusring (`:focus-visible`, kein JS, alle Seiten)
Einzige erlaubte Schattenform, Regel gilt für alles Fokussierbare, Abweichungen stehen in der Tabelle.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Fokus, Standard | Tastaturfokus | `outline:0`, `box-shadow:var(--focus-ring)`, 2 px Weiß, 2 px Schwarz (gemessen) |
| Fokus an `.sw`, `.sw.on` | Tastaturfokus | `[data-sf] .sw{box-shadow:none}` steht später bei gleicher Spezifität, kein sichtbarer Fokus (gemessen) |
| Fokus an `.stop.on` | Tastaturfokus, auch nach Pfeiltaste per `again.focus()` | `.stop.on{box-shadow:none}`, kein sichtbarer Fokus (gemessen) |
| Fokus an `.stop` ohne `.on` | Tastaturfokus | Ring, blendet über die Transition von `box-shadow` ein |
| Fokus an `.zgal-dots button` | Tastaturfokus | Ring plus `outline:2px solid`, `outline-offset:6px` (gemessen) |
| Fokus an `.zgal-thumbs button` | Tastaturfokus | Ring plus `outline:2px solid`, `outline-offset:2px` |
| Fokus an `.fld input` | `:focus`, auch per Maus | Ring plus `border-color:var(--focus)` |
| Fokus an `.nav span`, `.ftr-col span` | nicht fokussierbar | im Prototyp nicht gezeichnet |

Tokens: `--focus-ring`, `--focus`, `--sf-focus`.

Handy: gleich.

Desktop: gleich.

Bewegung: keine, außer `.stop` (Interpolation / Tween, `box-shadow`, 260 ms, `--sf-ease`, Verzögerung 0).

### Typografie (`.display`, `.h1`, `.h2`, `.lead`, `.small`, `.micro`, `.num`, Markup, alle Seiten)
Die Schriftstufen des Shops, jede Stufe als Zeile.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| `.display` | Klasse | `--sf-text-display`, Gewicht 300, Zeilenhöhe 1.094, `text-wrap:balance`. Gemessen 44 px bei 372, 64 px bei 1398 |
| `.h1` | Klasse | `--sf-text-h1`, Gewicht 300, Zeilenhöhe 1.18, `balance`. Gemessen 32 px bei 372, 44 px bei 1398 |
| `.h2` | Klasse | `--sf-text-h2`, Gewicht 300, Zeilenhöhe 1.25, `balance` |
| `.lead` | Klasse | 18/28 px, Gewicht 300, `--ink-muted`, `max-width:52ch`, `text-wrap:pretty` |
| `.small` | Klasse | `--sf-text-small`, Zeilenhöhe 20 px, `--sf-text-2` |
| `.micro` | Klasse | `--sf-text-micro`, Zeilenhöhe 16 px, `--ink-subtle` |
| `.num` | Klasse | `font-variant-numeric:tabular-nums` |

Auf `--surface-deep` gelten statt der Farben oben die Rollen aus `DESIGN.md`, Schrift auf dunklem Grund (E-302): Fließtext (`.lead`, Text, `.small`, auch die Ratenzeile) in `--on-deep`. `--on-deep-muted` steht nur an Micro, an Einheit und Beschriftung einer Kennzahl, an Zählern und im Fuß.

Tokens: `--sf-text-display`, `--sf-text-h1`, `--sf-text-h2`, `--sf-text-small`, `--sf-text-micro`, `--sf-w-display`, `--sf-w-h2`, `--sf-tracking-display`, `--ink-muted`, `--ink-subtle`, `--sf-text-2`. `.lead` 18/28 px und die Zeilenhöhen 1.18, 1.25 fester Wert, kein Token.

Handy: Größe über `cqw`, siehe Tabelle.

Desktop: Größe über `cqw`, siehe Tabelle.

Bewegung: keine. Tabular numbers über `.num`.

### Etikett Zeile (`.lbl`, `.kick`, `.sl-eyebrow`, Markup, alle Seiten)
Kleine Kopfzeile über Überschriften und Gruppen.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Standard `.lbl`, `.kick` | Klasse | 12/16 px, Gewicht 600, Sperrung .14em, Versalien, `--sf-accent-strong` |
| In `.grp-h`, `.bkat-h`, `.kstage-wrap` | Eltern | Keine Sperrung, keine Versalien, `--ink-muted` |
| `.cmp-c.lbl` | Vergleichstabelle | 14/20 px, Gewicht 400, keine Versalien, `--ink-muted` |
| Auf Sand | `[data-screen-label="Vorteile"]`, `"Inspiration"` | Farbe `--accent-text-sand` |
| Auf tiefer Fläche | `.dark .lbl` | `--on-deep-accent` |
| `.sl-eyebrow` | Hero | 12/16 px, 600, .14em, Versalien, `--on-deep-accent` |

Tokens: `--sf-accent-strong`, `--ink-muted`, `--accent-text-sand`, `--on-deep-accent`, `--accent-text` (Grundwert `.sl-eyebrow`). 12/16 px und .14em fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Abschnittskopf (`.railhead`, Markup, Startseite, Geräte)
Setzt Etikett und Überschrift links, Link oder Lead rechts.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | Markup | `flex`, `align-items:flex-end`, `space-between`, `gap:20px`, `margin-bottom:clamp(28px,4cqw,52px)` |
| Breitenbegrenzung | Inline `max-width` am Kind | `max-width:38rem!important`, der Inline-Wert in `ch` wirkt nicht |

Tokens: keine, alle Maße fester Wert, kein Token.

Handy: bis 699 px `flex-wrap:wrap`.

Desktop: ab 700 px einzeilig.

Bewegung: keine.

### Kopf (`.hdr`, `.hdr-in`, `.hdr-cta`, `header()`, alle Seiten)
Klebende Kopfzeile mit Herz links, Navigation, Telefon und Anfragekorb (E-200).

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | immer, Klassen `.solid .onlight` | `--surface`, 1 px Linie unten, kein Blur, `position:sticky`, `z-index:20` |
| Über dem Hero | `.overhero` | im Prototyp nicht gezeichnet, `hdr.dataset.hero` wird nie gesetzt |

Tokens: `--surface`, `--line`, `--border-hair`. `.hdr-in` `height:74px`, `gap:20px`, fester Wert, kein Token.

Handy: unter 800 px Reihenfolge Menüknopf, Herz, dann rechts der Korb (E-200). Navigation und Telefon aus.

Desktop: ab 800 px Reihenfolge Herz, Navigation, dann rechts Telefon und Korb (E-200).

Bewegung: `transition` auf `background` und `border-color` 260 ms, `--sf-ease`, Verzögerung 0 ist definiert. Die Klassen wechseln nicht, also keine sichtbare Bewegung.

### Hauptnavigation (`.nav`, `header()`, alle Seiten)
Fünf Textziele im Kopf. Das fünfte und letzte ist „Stories“ (`/de/stories`). Es steht hinter einem Schalter in der Storefront-Konfiguration, voreingestellt aus (E-107). Auf dem Handy steht es im Menü.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | 14 px, `--ink-muted`, `gap:26px` |
| Hover | Zeiger | Farbe `--ink`, Unterstrich 1 px in `currentColor` wächst von links |
| Aktiv, aktuelle Seite | | im Prototyp nicht gezeichnet |
| Ohne Ziel | „So funktioniert es“ hat kein `data-go` | Kein Klickziel, Hover wie alle |
| Fokus | `span`, nicht fokussierbar | im Prototyp nicht gezeichnet |

Tokens: `--ink-muted`, `--ink`, `--sf-text-small`, `--sf-dur-2`, `--sf-ease`. `gap:26px` fester Wert, kein Token.

Handy: unter 800 px `display:none`.

Desktop: ab 800 px `display:flex`.

Bewegung: Hover effect mit Scale und Transform origin links, `::after`, `transform` scaleX(0) nach scaleX(1), 260 ms, `--sf-ease`, Verzögerung 0 (gemessen). Farbe springt.

### Menüknopf (`.only-m`, `header()`, alle Seiten)
Öffnet im Prototyp nichts.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe, Hover, Fokus | wie Symbolknopf | siehe `.iconbtn` |
| Menü offen | | im Prototyp nicht gezeichnet, kein Klick-Handler |

Tokens: wie `.iconbtn`.

Handy: unter 800 px sichtbar, ganz links.

Desktop: ab 800 px `display:none`.

Bewegung: wie `.iconbtn`.

### Telefonlink (`.phone-l`, `.ph-r`, `header()` und `screenStartSurface()`, alle Seiten)
Zeigt die Vanity-Nummer, die Rufnummer klappt bei Hover aus.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | 14 px, Gewicht 600, Icon in `--icon`. Im Kopf `--ink-muted`, in `.contactline` `--sf-ink` |
| Hover | Zeiger, nur im Kopf | `.ph-r` wächst auf `max-width:130px`, `margin-left:6px` |
| Fokus | Tastatur | Ring |
| Klick | `a[href^="tel:"]` | Im Prototyp `preventDefault` |

Tokens: `--icon`, `--ink-muted`, `--sf-ink`, `--sf-text-2`, `--sf-text-small`, `--sf-ease`. `.35s`, `130px`, `gap:8px` fester Wert, kein Token.

Handy: unter 800 px im Kopf aus. In `.contactline` per Inline-Stil immer sichtbar, dort ohne `.ph-r`.

Desktop: ab 800 px im Kopf sichtbar.

Bewegung: Reveal, Näherung (über `max-width` statt Clip-path), `max-width` und `margin-left`, .35s, `--sf-ease`, Verzögerung 0 (gemessen).

### Symbolknopf (`.iconbtn`, `header()`, `sheetHTML()`, `zubSheet()`, `screenAusstattung()`, alle Seiten)
Quadratischer Knopf für Korb, Menü und Schließen.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | 42 x 42 px, `--radius-s`, ohne Rand, Icon in `--sf-ink` |
| Hover | Zeiger | Fläche `--surface-raised` |
| Aktiv | | im Prototyp nicht gezeichnet |
| Fokus | Tastatur | Ring |

Tokens: `--radius-s`, `--surface-raised`, `--sf-ink`, `--sf-dur-1`, `--sf-ease`. 42 px fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: Hover effect, `background`, 150 ms, `--sf-ease`, Verzögerung 0 (gemessen).

### Korbzähler (`.count`, `header()`, alle Seiten)
Zeigt die Gerätemenge im Anfragekorb am Korbsymbol.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Mit Inhalt | `cartCount()` größer 0 | 17 px hohe Pille oben rechts, `--marker`, Schrift `--on-action`, 11 px, 600 |
| Leer | `cartCount()` ist 0 | Inline `display:none` |
| Platzhalter | Korb startet aus `BRANDS.surface.cart` mit Menge 5, danach `localStorage` | Zahl 5 |

Tokens: `--marker`, `--on-action`, `--radius-pill`. 17 px, 11 px, `top:4px`, `right:2px` fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Herz und Logo (`.logo`, `.heart`, `markSurface`, `header()`, alle Seiten)
Einziges Logo, links im Kopf, führt zur Startseite (E-200, im Prototyp noch rechts außen).

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | SVG 43 x 38 px, Füllung `--sf-accent`, `margin-left:var(--space-3)`, `flex:none` |
| Hover | Zeiger | Keine Änderung: `[data-sf] .logo .heart{animation:none}` (gemessen) |
| Nach Seitenwechsel | `render()` setzt `.go` | Keine Änderung, gleicher Grund |
| Fokus | Tastatur | Ring |

Tokens: `--sf-accent`, `--space-3`, `--sf-pulse`.

Handy: gleich.

Desktop: gleich.

Bewegung: keine. `beat` ist definiert und wirkt nicht, siehe Keyframes (gemessen, Prototyp). Der Kopf des Shops nutzt eigene Keyframes `sl-doppelschlag` mit `--sf-pulse` 3,5 s, ohne Ende, still bei reduzierter Bewegung (E-200, S23). `beat` und `.heart.go` gibt es im Shop nicht.

Fehlerseiten: Auf 404 und Störung steht das Herz zusätzlich groß im Inhalt. Regel und Grenzen stehen nur in `DESIGN.md`, Abschnitt Logo (E-220).

### Seitenende (E-269, alle Seiten außer 404 und Störung)
Die feste Reihenfolge am Ende jeder Seite, von hell nach dunkel. Grundlage ist die Bauvorgabe W9 Seitenabschluss v1 von Claude Design (8194), Fassung E, von Sascha am Bild gewählt. Die Regel steht in `DESIGN.md`, Abschnitt Seitenende. Hier stehen Reihenfolge im HTML, Zustände und Maße. Die vier Bausteine darunter (Fußnoten, Slogan-Band, Fuß, klebende Ratenleiste) tragen die Einzelheiten.

Reihenfolge im HTML:

```
<main>
  … Inhalt der Seite …
  <section class="wrap sl-fussnoten">        nur wenn die Seite Fußnoten hat
  <section class="ftr-band">                 Slogan-Band
  <section class="band-deep sl-abschluss">   oder .sl-rab oder .kfg-rateleiste, nur wo vorhanden
</main>
<section class="sl-ew">                      nur solange die Einwilligungsleiste offen ist (E-276)
<footer class="ftr">                         folgt auf main, erste Zeile immer .ftr-linie
```

- Das dunkle Stück ist das letzte Element in seiner Hülle, danach steht in `main` nichts mehr. Daran erkennt der Fuß über `:has`, dass er ohne Luft oben und mit Linie beginnt (Baustein Fuß). Eine Klasse am `footer` gibt es dafür nicht.
- Im Story-Artikel steht `.st-abschluss` in `--surface-sand` vor dem Slogan-Band.
- Auf Seiten ohne dunkles Stück darf das Slogan-Band wie bisher zwischen `main` und `footer` stehen. Sichtbar ist das gleich.
- `.sl-abschluss`, `.sl-rab`, `.kfg-rateleiste` und `.st-abschluss` bleiben in Fläche und Inhalt unverändert. Sie ändern nur ihren Platz.

| Seitenart | Abfolge nach dem Inhalt | Flächenwechsel |
|---|---|---|
| Startseite | Fußnoten, Slogan-Band, Abschlussband `.sl-abschluss`, Fuß | 2 |
| Reihenseite | Fußnoten, Slogan-Band, Rampenlicht `.sl-rab`, Fuß | 2 |
| Modellseite | Fußnoten, Slogan-Band, Fuß | 2 |
| Konfigurator | Slogan-Band, klebende Ratenleiste `.kfg-rateleiste`, Fuß | 2 |
| Story-Artikel | Abschluss `.st-abschluss` in Sand, Slogan-Band, Fuß | 3 |
| alle übrigen, auch die Bestellstrecke am Handy | wie die Modellseite | 2 |
| 404 und Störung | unverändert, Ausnahme nach E-269 Punkt 5: Inhalt wie bisher, Slogan-Band, Fuß in Fläche und Farben wie vor E-269 (Baustein Fuß, Zustand Fehlerseite) | unverändert |

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Mit Fußnoten | Seite hat Fußnoten | Fußnoten auf Weiß, direkt danach das Slogan-Band, Abstand 0 |
| Ohne Fußnoten | Seite hat keine | Der Block entfällt ganz. Das Slogan-Band folgt direkt auf den Inhalt, es bleibt kein Streifen und keine Linie |
| Ohne dunkles Stück | kein Abschlussband, kein Rampenlicht, keine Ratenleiste | Inhalt, Slogan-Band, Fuß. Der Fuß hat oben 80 px Luft, unter 1024 Breite 48 px, keine Linie oben |
| Mit dunklem Stück | Abschlussband, Rampenlicht oder Ratenleiste als letztes Stück in `main` | Der Fuß hat oben keine Luft und beginnt mit der sichtbaren Linie `.ftr-linie`, danach 56 px bis zu den Spalten. Erkannt über `:has`, siehe Baustein Fuß |
| Fehlerseite | `.sl-fehlerseite` auf der Seite (404, Störung) | Fuß wie vor E-269, siehe Baustein Fuß. Ohne `:has` dunkler Fuß, als Rückfall hingenommen |
| Fokus | Tastatur | der vorhandene Fokusring `--focus-ring`, innen Weiß, außen Schwarz, auch auf dem dunklen Fuß sichtbar. Der Rücksprung der letzten Fußnote kommt im Tastaturweg vor dem Knopf im Abschlussband |
| Bewegung | | keine neue, nichts blendet ein |

Maße, gemessen von Claude Design am Entwurf:

| Stelle | 1280 | 390 |
|---|---|---|
| Fußnoten bis Slogan-Band | 0 | 0 |
| Höhe Slogan-Band | 80 | 160 |
| Herz, frei nach oben und unten | 26 | 66 |
| Herz bis Text | 24 | 24 |
| Dunkles Stück bis Linie im Fuß | 0 | 0 |
| Linie bis Spalten | 56 | 56 |
| Fuß oben ohne dunkles Stück | 80 | 48 |
| Höhe Fuß mit Linie, ohne Linie | 442, 465 | 673, 664 |

Tokens: `--surface`, `--surface-brand`, `--surface-deep`, `--surface-sand`, `--sf-space-14`, `--focus-ring`. Alle anderen Maße fester Wert, kein Token. Kein neues Token, kein neuer Baustein.

Suche (E-223): Die Fußnoten bleiben im ersten HTML, auf derselben Seite, mit denselben Ankern und Rücksprüngen. Auf Startseite und Reihenseite steht die Überschrift „Fußnoten“ im HTML vor der Überschrift des Abschlussbands. Der Text des Slogan-Bands bleibt im HTML. Keine neue Adresse, keine Medien, kein Skript.

### Fußnoten (`.sl-fussnoten`, `.sl-fussnoten-h`, alle Seiten mit Fußnoten)
Liste der Fußnoten am Ende des Inhalts. Klasse und Aufbau kommen aus dem Shop, der Hub legt seit E-269 Platz und Nummern fest.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | Seite hat Fußnoten | auf `--surface`, Teil des Inhalts. Linie oben, Überschrift „Fußnoten“, Liste, je Eintrag ein Rücksprung zur Stelle im Text, dieselben Anker wie bisher |
| Nummern | immer | sichtbar: `list-style:decimal`, `padding-left:2em`, die Nummer (`::marker`) in `--ink-muted`, tabellarisch. Die Nummer gleicht dem Zeichen im Text |
| Ohne Fußnoten | Seite hat keine | Der Block entfällt ganz, keine Linie, kein Streifen |
| Fokus | Tastatur auf einem Rücksprung | Ring |

Platz: immer direkt vor dem Slogan-Band, Abstand 0. Auf Startseite und Reihenseite stehen sie damit vor Abschlussband und Rampenlicht. Im Abschlussband stehen keine Fußnotenzeichen.

Suche (E-223): im ersten HTML, auf derselben Seite, mit Ankern und Rücksprüngen. Kein Nachladen, kein Ausklapper.

Tokens: `--surface`, `--ink-muted`, `--sf-border`, `--focus-ring`. `2em` fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Slogan-Band (`.ftr-band`, `.ftr-band-text`, `.statement`, `.small`, Herz, alle Seiten außer 404 und Störung)
Hellblaues Band am Seitenende mit Titel, Satz und weißem Herz. Seit E-269 steht der Text links und das Herz rechts, das Band steht nach den Fußnoten und vor dem dunklen Stück der Seite (Abschnitt Seitenende).

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Fläche `--surface-brand`, randlos, `padding-block` 24 px. Titel `.statement` und Satz `.small` in `--on-brand`, Herz in `--on-brand-display` (`DESIGN.md`, Farbe) |
| Aufbau | | Raster mit zwei Spalten `minmax(0,1fr) auto`, links `.ftr-band-text` mit Titel und Satz, rechts das Herz, senkrecht mittig. Abstand 8 px zwischen den Zeilen, 24 px zwischen Text und Herz. Im HTML erst der Text, dann das Herz |
| Titel | | wird nicht getrennt, `hyphens:manual` |
| Platz | Seitenart | direkt nach Inhalt oder Fußnoten, direkt vor dem dunklen Stück, ohne dunkles Stück direkt vor dem Fuß |

Tokens: `--surface-brand`, `--on-brand`, `--on-brand-display`. 24 px, 8 px und Herz 32 x 28 px fester Wert, kein Token.

Handy: unter 768 px Titel und Satz untereinander, Abstand 8 px. Höhe 160 px bei 390.

Desktop: ab 768 px Titel und Satz auf einer Grundlinie nebeneinander, Abstand 24 px. Höhe 80 px bei 1280.

HTML: bleibt eine `section` mit `aria-label`. Der Text bleibt wörtlich, Texte ändert nur CC-Marketing.

Bewegung: keine.

### Fuß (`.ftr`, `.ftr-grid`, `.ftr-col`, `.ftr-base`, `.ftr-linie`, `.sl-claim`, `.sl-ftr-note`, `.sl-ftr-kontakt`, `footer()`, alle Seiten, auf 404 und Störung mit Ausnahme)
Claim, Hinweiszeile, Telefon und E-Mail, zwei Linkspalten, Grundzeile. Seit E-269 auf `--surface-deep`, außer auf den Fehlerseiten. Aufbau, Texte und Spalten bleiben.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Fläche `--surface-deep`, Schrift `--on-deep` |
| Claim „work love balance“ | | `--on-deep`, Gewicht 300, dreizeilig |
| Hinweiszeile unter dem Claim | `.micro` | `--on-deep-muted` |
| Telefon und E-Mail | | `--on-deep`, die stärkste Zeile des Fußes (NACHTRAG 16183265 an 8194) |
| Spaltentitel | `.ftr-col h2` | `--on-deep` |
| Link | `.ftr-col a` | `--on-deep-muted` |
| Link Hover | Zeiger, nur `(hover:hover)` | `--on-deep`, Unterstrich mit Abstand 3 px |
| Grundzeile | `.ftr-base` | `--on-deep-muted`, Linie darüber auf dunkler Fläche |
| Ohne dunkles Stück davor | `.ftr` | oben 80 px ab 1024 Breite, darunter 48 px, keine Linie oben |
| Linie oben | `.ftr-linie` | steht immer als erste Zeile im Fuß, ein leeres Element in `.wrap`, damit die Linie in Inhaltsbreite steht. Verborgen (`display:none`), sichtbar nur nach einem dunklen Stück |
| Nach einem dunklen Stück | `main:has(:is(.sl-abschluss, .sl-reihe > .sl-rab, .kfg-rateleiste):last-child) ~ .ftr`, seit E-276 mit `~`, weil die Einwilligungsleiste zwischen `main` und Fuß stehen darf | oben 0, `.ftr-linie` sichtbar, danach 56 px (`--sf-space-14`) bis zu den Spalten |
| Fehlerseite | `.screen:has(.sl-fehlerseite) .ftr` | Fläche und Farben wie vor E-269: keine eigene Fläche, Claim und Spaltentitel `--heading`, Links `--ink-muted`, Hover `--sf-ink`, Hinweiszeile und Grundzeile `--ink-subtle`, Linie der Grundzeile `--sf-border`, Telefon und E-Mail in der Schriftfarbe der Seite. Abstände wie ohne dunkles Stück |
| Fokus | Tastatur | `--focus-ring` unverändert, innen Weiß, außen Schwarz |

Erkennung über `:has` (16183306, ABNAHME 16183315 an 8195): Der Fuß weiß nicht, was vor ihm steht, und die Fehlerseiten können dem gemeinsamen Layout nichts mitgeben. Beides erkennt deshalb eine Stilregel. Voraussetzung im Shop: `.screen` umschließt `main` und den Fuß, der Fuß folgt auf `main`, dazwischen steht höchstens die Einwilligungsleiste `.sl-ew`, das dunkle Stück ist das letzte Element seiner Hülle, `.sl-rab` ist ein direktes Kind von `.sl-reihe`, `.sl-fehlerseite` steht nur auf 404 und Störung. `:has` nutzt der Bestand schon (`warenkorb.css`).

Rückfall ohne `:has`: Nach einem dunklen Stück hat der Fuß oben Luft und keine Linie. Auf den Fehlerseiten steht der dunkle Fuß. Beides ist hingenommen.

Linie auf dunkler Fläche: `1px solid color-mix(in srgb, var(--white) 28%, transparent)`, ohne `color-mix` als Rückfall `var(--white)`. Wie im Bestand bei `.sl-schutz-schritte`. Sie steht über der Grundzeile und als `.ftr-linie`.

Kontrast, gemessen von Claude Design: Links und Grundzeile 7,8 : 1, Claim, Telefon und E-Mail errechnet 10,7 : 1.

Tokens: `--surface-deep`, `--on-deep`, `--on-deep-muted`, `--white`, `--sf-space-14`, `--focus-ring`, `--sf-fs-small`, `--sf-lh-small`. `.ftr` oben 48 und 80 px, `.ftr-base` 12/16 px fester Wert, kein Token.

Handy: unter 768 px zwei Spalten, der Block mit Claim über die ganze Breite, `gap` 32 px.

Desktop: ab 768 px 3 Spalten `1.3fr 1fr 1fr`.

Bewegung: keine.

### Klebende Ratenleiste am Seitenende (`.kfg-rateleiste`, Konfigurator)
Die dunkle Ratenleiste des Konfigurators ist dort das dunkle Stück der Seite (Abschnitt Seitenende).

- Sie bleibt `position:sticky` und das letzte Stück in `main`. Fläche und Inhalt bleiben. `bottom` ist `var(--sl-ew-h, 0px)`, ohne offene Einwilligungsleiste also 0, in engen Fenstern klebt sie nicht, solange die Leiste offen ist (Baustein Einwilligungsleiste).
- Das Slogan-Band steht im Fluss direkt vor ihr. Solange das Seitenende nicht erreicht ist, liegt die Leiste über dem Inhalt. Am Seitenende steht das Slogan-Band über der Leiste.
- Zwischen Leiste und Fuß ist kein Abstand. Der Fuß erkennt die Leiste über `:has` und beginnt mit der sichtbaren `.ftr-linie`, danach 56 px bis zu den Spalten.
- Am Handy gilt dasselbe, die Leiste ist dort gestapelt.

Tokens: keine neuen.

Bewegung: keine neue.

### Einwilligungsleiste (`.sl-ew`, `.sl-ew-in`, `.sl-ew-text`, `.sl-ew-knoepfe`, `.sl-ew-aendern`, `data-ew-offen`, `--sl-ew-h`, alle Seiten)
Schmale Leiste am unteren Rand, mit der der Shop beim ersten Besuch um die Einwilligung zur Messung fragt (E-273, `contracts/TRACKING.md`). Grundlage ist die Bauvorgabe Einwilligungsleiste v2 von Claude Design (8226), von Sascha am Bild gewählt (E-276): Fassung C Dunkelblau, kein Sprunglink, enge Fenster nach Fassung B. Die Regel steht in `DESIGN.md`, Abschnitt Einwilligungsleiste, der Stil in `shop-basis.css`. Den Wortlaut schreibt CC-Marketing (TR3, `content/de/einwilligung.json`), Speichern der Wahl und Schalter baut CC-Shop (TR4).

Aufbau im HTML:

```
<main id="inhalt">…</main>
<section class="sl-ew" aria-label="Einwilligung">
  <div class="wrap sl-ew-in">
    <p class="sl-ew-text">Satz mit <a href="/de/datenschutz">Datenschutzerklärung</a>.</p>
    <div class="sl-ew-knoepfe">
      <button type="button" class="btn on-dark">Ablehnen</button>
      <button type="button" class="btn on-dark">Zustimmen</button>
    </div>
  </div>
</section>
<footer class="ftr">…</footer>
```

- Steht direkt nach `main` und vor dem Fuß, nicht in `main` und nicht davor (E-273 Punkt 9). Das ist die früheste Stelle, die die Tastatur ohne Sprunglink erreicht.
- `section` mit `aria-label`, keine Überschrift, kein Dialog, kein Schließen-Kreuz.
- Zwei `button` mit derselben Klasse `.btn.on-dark`, Reihenfolge „Ablehnen“, dann „Zustimmen“. Keiner ist hervorgehoben.
- Der Link führt zur Datenschutzerklärung.
- Die Leiste steht beim ersten Bild im HTML und erscheint nicht später. Ohne JavaScript steht sie nicht, sie ließe sich nicht schließen.
- Solange die Leiste offen ist, trägt `html` das Merkmal `data-ew-offen`, ebenfalls beim ersten Bild.
- Die Leiste steht zwischen `main` und Fuß und nimmt dort keinen Platz ein (`position:fixed`). Regeln, die auf den Fuß nach `main` zielen, nutzen deshalb `~`, nicht `+` (Baustein Fuß).

Gestaltung:

| Teil | Angabe |
|---|---|
| Fläche | `--surface-deep` |
| Schrift | `--on-deep`, 14/20 (`--sf-fs-small`, `--sf-lh-small`), Gewicht 400 (`--sf-w-body`) |
| Link im Satz | Farbe der Schrift, unterstrichen, Abstand der Linie 3 px |
| Linie oben | 1 px, Linie auf dunkler Fläche wie im Fuß: Weiß mit 28 Prozent, ohne `color-mix` `--white` |
| Knöpfe | `.btn.on-dark` aus dem Bestand, Rand und Schrift `--on-deep`, 48 hoch (`--sf-control-h`), 14, Gewicht 600 |
| Breite | Raster der Seite (`.wrap`), der Text höchstens `72ch` |
| Abstand oben und unten | `--sf-space-4` (16), unten mindestens die sichere Zone des Geräts |
| Abstand Text zu Knöpfen | `--sf-space-3` (12) untereinander, `--sf-space-6` (32) nebeneinander |
| Abstand zwischen den Knöpfen | `--sf-space-3` (12) |
| Ebene | `--sf-z-sticky` (10), Kopf, Schleier, Blatt und Toast liegen darüber |
| Druck | ausgeblendet |

Maße, gemessen von Claude Design am Entwurf, mit einem Satz von 160 Zeichen (Wortlaut aus TR3, 159 Zeichen). Die Höhe enthält die Linie oben:

| Breite | Höhe | Zeilen | Knöpfe |
|---|---|---|---|
| 1280 und 1024 | 81 | zwei | je 144 x 48 |
| 768 | 113 | vier | je 144 x 48 |
| 390 | 173 | vier | je 169 x 48 |
| 320 | 173 | vier | je 134 x 48 |

Unter 768 Breite steht der Text oben, darunter die zwei Knöpfe nebeneinander, je halbe Breite. Ab 768 steht der Text links, die Knöpfe rechts, je 144 breit.

Laufzeitwert `--sl-ew-h`: die gemessene Höhe der offenen Leiste, vom Baustein an `:root` gesetzt und bei Änderung der Breite oder nach dem Nachladen der Schrift nachgeführt, sonst `0px`. Sie ist kein Gestaltungswert und steht nicht in der Tokenliste (ABNAHME 16191569 an 8226). Bis TR4 setzt sie niemand, alle Regeln mit ihr wirken also mit 0.

Zusammenspiel mit den Leisten der Seite (Bauvorgabe Abschnitt 5): Die Einwilligungsleiste steht ganz unten, eine Leiste der Seite, die unten klebt oder fest steht, steht auf ihr.

| Leiste | Ohne Einwilligungsleiste | Leiste offen |
|---|---|---|
| klebende Leiste `.band`, etwa `.band.kfg-rateleiste` im Konfigurator | `bottom:0` | `bottom:var(--sl-ew-h, 0px)` in der Regel `[data-sf="surface"] .band`. Eine eigene Regel an `.kfg-rateleiste` verliert gegen sie (live gemessen von Claude Design), deshalb steht der Wert dort und nirgends sonst. In engen Fenstern `position:static` |
| feste Leiste der Bestellstrecke am Handy (im Prototyp `.bs-unten`, `position:fixed`) | `bottom:0` | versetzt über `transform:translateY(calc(-1 * var(--sl-ew-h, 0px)))`, nicht über `bottom`. Mit `bottom` misst der Browser 0,036 Layoutverschiebung, mit `transform` 0. Sie bleibt in jedem Fenster stehen, sie ist nur 73 hoch. Name und Regel im Shop baut CC-Shop in TR4, der Hub kennt die Klasse nicht |

Enge Fenster (Saschas Wahl B, Bauvorgabe Abschnitt 5.1): Solange die Leiste offen ist, klebt `.band` nicht, unter 768 Breite immer, ab 768 Breite nur in Fenstern unter 540 Höhe. Sie steht dann an ihrem Platz im Lauf der Seite, im Konfigurator am Ende des Inhalts vor dem Fuß. Nach der Wahl klebt sie wieder.

```
@media (max-width:767.98px),(max-height:539px){
  [data-sf="surface"][data-ew-offen] .band{position:static}
}
```

- Die Zahl 540 (Abfrage `max-height:539px`) ist ein fester Wert neben der Regel, kein Token, nach E-276. In Abfragen nach Breite oder Höhe wirken Tokens nicht.
- `data-sf` und `data-ew-offen` sitzen beide an `html` (`app/[locale]/layout.tsx` im Shop). Spezifität der Regel 0,3,0, der Regel `[data-sf="surface"] .band` 0,2,0. Sie gewinnt also unabhängig von der Reihenfolge. In der Bauvorgabe steht sie als `:root[data-ew-offen] .band`, ebenfalls 0,3,0.
- Am Handy hängt die Regel nur an der Breite, sie springt nicht, wenn der Browser beim Rollen seine Leisten einzieht.

Seitenende: Solange die Leiste offen ist, bekommt das Seitenende so viel Luft, wie die Leiste hoch ist. Auf Seiten mit Fuß trägt sie `.ftr::after`, auf Seiten ohne Fuß `main:not(:has(~ .ftr))::after`, je mit der Höhe `--sl-ew-h`. So stehen Impressum, Datenschutz und alle Links des Fußes frei über der Leiste. `.ftr` nutzt sonst weder `::before` noch `::after`, `.ftr-linie` ist ein eigenes Element (W9b). Im Shop ist `main` kein Raster, die Luft steht dort als letztes Kind von `main`.

„Einwilligung ändern“ im Fuß: in der Spalte „Rechtliches“ nach „Widerruf“, ein `button`, weil er keine Seite aufruft. Er sieht aus wie `.ftr-col a`: 14/20, oben und unten 12, `--on-deep-muted`, beim Überfahren `--on-deep` und unterstrichen. Er öffnet die Leiste, der Fokus steht dann auf „Ablehnen“. Ist sie schon offen, setzt er nur den Fokus. Die Seite rollt dabei nicht von selbst.

Zustände (Bauvorgabe Abschnitt 7):

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Erster Besuch | noch keine Wahl | Leiste offen auf jeder Seite, `data-ew-offen` an `html`, `--sl-ew-h` mit der Höhe |
| Wahl getroffen | „Ablehnen“ oder „Zustimmen“ | Leiste weg, sofort und ohne Bewegung. `--sl-ew-h` ist `0px`, `data-ew-offen` entfällt, die Leisten der Seite stehen wieder am unteren Rand, am Handy klebt die Ratenleiste wieder, die Luft am Seitenende entfällt. Die Seite rollt nicht |
| Enge Fenster, Leiste offen | unter 768 Breite oder unter 540 Höhe | `.band` klebt nicht, siehe oben |
| Wieder geöffnet | „Einwilligung ändern“ | wie beim ersten Besuch, Fokus auf „Ablehnen“. Kein zweiter Satz: Der Zustand ist dann `offen` und die Erfassung beendet (`contracts/TRACKING.md`, Abschnitt 2) |
| Am Seitenende wieder geöffnet | | liegt zuerst über der Fußzeile, am Handy auch über „Einwilligung ändern“. Weiterrollen legt alles frei |
| Überfahren und Drücken der Knöpfe | | wie `.btn.on-dark` im Bestand |
| Blatt oder Dialog offen | | liegt nach den Ebenen im Bestand über der Leiste |
| Druck | | ausgeblendet |
| Ohne JavaScript | | Leiste steht nicht |

Tastatur und Fokus (Bauvorgabe Abschnitt 8):

- Kein Sprunglink. Reihenfolge: Kopf, Inhalt, dann die Leiste mit dem Link zur Datenschutzerklärung, „Ablehnen“ und „Zustimmen“, dann der Fuß.
- Kein Dialog, keine Fokusfalle. Esc schließt nicht, weil Schließen keine Wahl ist.
- Nach der Wahl geht der Fokus ohne Rollen (`preventScroll`) auf `main#inhalt`, das trägt im Shop schon `tabindex="-1"` und zeigt dabei keinen Ring. Wurde die Leiste über den Fuß geöffnet, geht der Fokus zurück auf „Einwilligung ändern“.
- Fokusring: der vorhandene `--focus-ring`, an allen drei Halten sichtbar.
- Für Screenreader ist die Leiste ein benannter Bereich, sie wird nicht von selbst vorgelesen.

Trefferflächen (Bauvorgabe Abschnitt 9):

| Element | Trefferfläche |
|---|---|
| „Ablehnen“ und „Zustimmen“ ab 768 | je 144 x 48 |
| „Ablehnen“ und „Zustimmen“ bei 390 | je 169 x 48 |
| „Ablehnen“ und „Zustimmen“ bei 320 | je 134 x 48 |
| Abstand zwischen den Knöpfen | 12 |
| Link im Satz | 144 x 44, die Fläche wächst über `::after` auf `--sf-hit`, die Zeile bleibt |
| „Einwilligung ändern“ | 128 x 44 |

Beide Knöpfe sind in jeder Breite gleich groß.

Kontrast, gemessen von Claude Design: Text, Link, Knopftext und Knopfrand je 10,7 : 1, Linie oben 1,3 : 1.

Suche (E-223, E-273 Punkt 9): nicht vor `main`, keine Überschrift, gemessene Layoutverschiebung 0 im Prototyp. Adressen, Titel und strukturierte Daten unverändert. Die Schlussmessung von CLS, LCP und INP macht CC-Shop in TR4.

Tokens: `--surface-deep`, `--on-deep`, `--on-deep-muted`, `--white`, `--sf-z-sticky`, `--sf-space-3`, `--sf-space-4`, `--sf-space-6`, `--sf-fs-small`, `--sf-lh-small`, `--sf-w-body`, `--sf-control-h`, `--sf-hit`, `--focus-ring`. 144 px, `72ch`, 3 px und 540 fester Wert, kein Token. `--sl-ew-h` ist ein Laufzeitwert. Kein neues Token.

Handy: Text oben, Knöpfe darunter nebeneinander, `.band` klebt nicht, solange die Leiste offen ist.

Desktop: Text links, Knöpfe rechts, `.band` steht auf der Leiste.

Bewegung: keine.

Lenovo: `neutral/basis.css` im Shop wird aus `shop-basis.css` abgeleitet. Die Leiste für den Lenovo-Shop ist nicht entworfen, sie ist bei der Lenovo-Entscheidung zu prüfen (E-101). In `neutral/basis.css` stehen die zwei Regeln am Fuß heute noch mit `+`. Steht dort einmal eine Leiste zwischen `main` und Fuß, brauchen sie ebenfalls `~`.

### Reseller-Logo (`.sl-reseller`, `footer()`, `screenStartSurface()`, alle Seiten)
Unverändertes Logo aus dem Designsystem.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Höhe 48 px, Breite automatisch. Im Fuß `margin-top:var(--space-6)` |

Tokens: `--space-6`. 48 px fester Wert, kein Token.

Handy: gleich.

Desktop: gleich, in `.sl-rateband-in` ab 900 px als dritte Spalte.

Bewegung: keine.

### Knopf (`.btn`, `.primary`, `.ghost`, `.ghostw`, `.block`, `.loading`, Markup, alle Seiten)
Einziger Aktionsknopf, drei Varianten. Wann im Shop ein Knopf steht und wann ein Link, regelt der Abschnitt „Knopf oder Link“ (E-297).

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe `.primary` | | `--action`, Schrift `--on-action`, 14/20 px, 600, `padding:12px 16px`, `min-height:44px`, `--radius-s` (gemessen) |
| Hover `.primary` | Zeiger | `--action-hover` |
| Aktiv `.primary` | `:active` | `--action-active`, keine Verschiebung, `transform:none` |
| Ruhe `.ghost` | | Transparent, Schrift `--heading`, Rand 1 px `--line-strong` |
| Hover `.ghost` | Zeiger | `--surface-raised` |
| Ruhe `.ghostw` | Auf tiefer Fläche | Transparent, Schrift und Rand `--on-deep` |
| Hover `.ghostw` | Zeiger | Fläche `--on-deep`, Schrift `--heading` |
| Aktiv `.ghost`, `.ghostw` | | im Prototyp nicht gezeichnet |
| Fokus | Tastatur | Ring |
| Laden | `.loading`, gesetzt von `data-send` und `data-pay`, Text wird ersetzt | `opacity:.7`, `pointer-events:none` (gemessen). 900 ms |
| Gesperrt | | im Prototyp nicht gezeichnet |
| Volle Breite | `.block` | `width:100%` |

Tokens: `--action`, `--action-hover`, `--action-active`, `--on-action`, `--heading`, `--line-strong`, `--surface-raised`, `--on-deep`, `--radius-s`, `--sf-w-strong`, `--sf-dur-1`, `--sf-ease`. 14/20 px, 12/16 px Innenabstand, 44 px, `gap:9px` fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: Hover effect, `background`, 150 ms, `--sf-ease`, Verzögerung 0 (gemessen). Farbwechsel bei `.ghostw` springt. Press / Tap feedback gibt es nicht.

### Textlink (`.lnk`, `.onw`, Markup, Startseite, Geräte, Konfigurator, Ausstattung, Anfrage-Blatt, Geprüftes Gerät, Kasse)
Unterstrichener Link mit Pfeil. Im Shop nur als Zusatzweg, siehe „Knopf oder Link“, R3 (E-297).

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | 14 px, 600, `--sf-accent-strong`, unterstrichen, Abstand 3 px, Pfeil rechts, `gap:7px` |
| Hover | Zeiger | Pfeil rückt 4 px nach rechts |
| Auf Bild | `.onw` | `--on-deep` |
| Rücklink | Inline `color:var(--sf-text-2)` | Pfeil links vor dem Text, um 180 Grad gedreht, auch bei Hover, keine Verschiebung |
| Klein | Inline `font-size:var(--sf-text-micro)`, „Positionen ändern“, „Bestellung ändern“ | 12 px |
| Fokus | Tastatur | Ring |

Tokens: `--sf-accent-strong`, `--on-deep`, `--sf-text-small`, `--sf-text-2`, `--sf-text-micro`, `--sf-dur-1`, `--sf-ease`.

Handy: gleich.

Desktop: gleich.

Bewegung: Hover effect mit Translate, `transform` translateX(4px) am `svg`, 150 ms, `--sf-ease`, Verzögerung 0 (gemessen).

### Ink-Link (`.lnk-ink`, `refBand()`, `recompute()`, `bstRowHTML()`, `altDlg()`, `screenRefProd()`, Startseite, Geräte, Konfigurator, Ausstattung, Anfrage-Blatt, Geprüftes Gerät)
Schwarzer Link für Hinweise auf geprüfte Geräte und Stufenwechsel.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | 14 px, 600, `--ink`, ohne Unterstrich |
| Hover | Zeiger | Unterstrich mit Abstand 3 px, Pfeil rückt 4 px |
| In `.bst-cond` | Eltern | 12 px |
| Fokus | Tastatur | Ring |

Tokens: `--ink`, `--sf-text-small`, `--sf-text-micro`, `--sf-dur-1`, `--sf-ease`.

Handy: gleich.

Desktop: gleich.

Bewegung: Hover effect mit Translate, `transform` translateX(4px) am `svg`, 150 ms, `--sf-ease`, Verzögerung 0 (gemessen).

### Knopf oder Link (E-297, R1 bis R6, alle Seiten)
Eine Regel für alle Seiten des Shops. Grundlage ist die Design-Vorgabe G8 von Claude Design, Abschnitt 2 (16237925 an 8357), umgesetzt mit 8359. Die Klassen sind die des Shops aus `shop-basis.css`, die Blöcke „Knopf“, „Textlink“ und „Ink-Link“ oben beschreiben den Prototyp. Neue Formen entstehen nicht.

| Nr | Form | Wann |
|---|---|---|
| R1 | Knopf erste Stufe, `.btn.primary` | Der Klick beginnt oder führt den Weg zur Anfrage weiter: Gerät oder Modell wählen, konfigurieren, ausstatten, in den Warenkorb, Anfrage senden. Derselbe Schritt sieht überall gleich aus. Je Karte, Spalte oder Abschnitt höchstens einer |
| R2 | Knopf zweite Stufe, `.btn.secondary`, auf dunkler Fläche dazu `.on-dark` | a) das einzige Ziel eines Abschnitts, Bandes oder einer Box, das auf eine andere Seite führt. b) zwei oder drei gleichrangige Ziele eines Abschnitts, neben denen kein Knopf steht. c) der Klick ändert etwas auf der Seite. Auf- und Zuklappen trägt `.btn.text` |
| R3 | Link, `.lnk`, unterstrichen | Zusatzweg: neben einem Knopf, in einer Zeile einer Liste, am Ende eines Textes, rechts im Kopf eines Abschnitts mit Karten. Höchstens drei in einer Reihe |
| R4 | Überschrift und Kartentitel | nie unterstrichen. Führt eine Karte irgendwohin, ist die ganze Karte das Ziel, der Titel trägt den Link ohne Unterstrich |
| R5 | Liste | vier oder mehr gleiche Ziele: ohne Unterstrich, 14/20 mit Gewicht 600 in `--sf-ink`, Unterstrich erst bei Zeiger und Fokus, je Eintrag 44 hoch. Das ist `.btn.text`, der Ink-Link |
| R6 | Link im Fließtext | bleibt unterstrichen in der Farbe des Textes: Stories, Antworten, Rechtstexte, Telefonnummer. Krümelpfad und Fußnoten bleiben |

Prüffrage beim Bau, in dieser Reihenfolge: Überschrift oder Kartentitel, dann R4. Führt der Klick zur Anfrage oder einen Schritt dorthin, dann R1. Ist es das Ziel des Abschnitts oder ändert der Klick etwas auf der Seite, dann R2. Vier oder mehr gleiche Ziele, dann R5. Sonst R3.

Stellen, die sich mit E-297 und E-298 ändern (Zeilennummern der Vorgabe):

| Zeile | Seite und Stelle | Form |
|---|---|---|
| 1 | Reihenseiten, Band „Auf Wunsch in derselben Monatsrate“ | R4 und R2a, siehe „Reihenseite“ |
| 2 | Vergleichstabellen, „Konfigurieren“ | R1, siehe „Vergleichstabellen“, T7 |
| 3 | Startseite, Hero, „Geräte ansehen“ | R1 (E-298) |
| 4 | Startseite, Leiste zu Copilot, „Copilot ansehen“ | R2a auf dunkel |
| 5 | Startseite, „Garantie ansehen“ und „Managed Workplace ansehen“ | R2b auf dunkel |
| 6 | Reihenseiten, „Im Rampenlicht“, Link mit dem Modellnamen | R2a auf dunkel |
| 7 | Reihenseiten, Wechsel zu den anderen Reihen | R2b |
| 8 | Modellseiten, „Ausführlich vergleichen“ | R2a |
| 9 | Reihenseite Surface Pro, „Alles Zubehör ansehen“ und die Namen der Teile | Knopf R2a, die Namen als Liste R5 |
| 10 | Lizenzseiten, „Alle … Dienste anzeigen“ | R2c, `.btn.text` |

Zeile 3 war mit E-297 ausgenommen, seit E-298 gilt für sie der Vorschlag der Vorgabe.

Außerhalb der Bestandsliste wird „Lizenz vorhanden“ in der Schnellansicht und in der Hinweiszeile ein Knopf der zweiten Stufe (R2c, E-298), siehe „Seite Managed Workplace und Lizenz vorhanden“.

Alle übrigen `.lnk` bleiben Link nach R3, etwa „Details“ und Rücklink im Konfigurator, „Mehr erfahren“ und „Ändern“ in der Ausstattung und die Verweise am Ende eines Textes oder im Kopf eines Abschnitts mit Karten. Den Wortlaut neuer Knöpfe liefert CC-Marketing.

**Pfeile** (Design-Abnahme 16239696 an 8357, N4): Knöpfe nach R1 und R2 tragen keinen Pfeil. Pfeile stehen nur an Wegweisern, nicht an jeder Aktion (`DESIGN.md`).

**Startseite, Abschnitt Schutz und Leiste zu Copilot** (N4): Stehen die beiden Ziele nebeneinander, stehen ihre Knöpfe unten bündig auf einer Linie, wie im Band der Reihenseiten. Stehen sie untereinander, folgt der Knopf mit 16 Abstand auf seinen Text.

Suche (E-223): Wo aus einem Link ein Knopf wird, der auf eine Seite führt, bleibt er ein `a` mit `href`.

Trefferflächen: mindestens 44.

### Platzhalter-Kennzeichen (`.platzhalter`, Markup, alle Seiten)
Kennzeichnet Platzhalter sichtbar. Die Kennzeichnung heißt immer „Platzhalter“, das Wort „Demo“ meint nur Demo-Geräte, und die gibt es im Shop nicht (E-099).

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | 11/16 px, 400, Pille, Rand 1 px `--line`, Schrift `--ink-subtle`, `padding:0 8px`, `margin-left:8px` |
| Auf Bild | `.b2-in .platzhalter`, `.mood-in .platzhalter` | Schrift und Rand `--on-deep` |
| Platzhalter, Texte | Daten oder Markup | „Platzhalter“, „Link-Ziel Platzhalter“, „Platzhalter-Motive“, „Platzhalter: Motive und Link-Ziele“, „Platzhalter-Bestand“, „Platzhalter-Bausteine“ |
| Platzhalter, Texte | Markup | „Platzhalter“, „Gerüst, Text folgt vom Master“ |

Tokens: `--line`, `--ink-subtle`, `--radius-pill`, `--on-deep`. 11/16 px fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Medien-Etikett (`.tag`, `.dark`, `pimg()`, `slMotiv()`, `scene()`, `vslot()`, Startseite, Geräte, Konfigurator, Anfrage-Blatt, Geprüfte Geräte Katalog, Geprüftes Gerät, Kasse)
Sagt auf Bildern an, dass das Motiv Platzhalter oder Referenz ist.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | `top:14px`, `left:14px`, `--surface`, `--ink-muted`, 11/16 px, Pille, `padding:4px 12px`, `z-index:3` |
| In Geräte- und Typfeld, Bühne | `.dev-field`, `.type-field`, `.kstage` | `top:auto`, `bottom:14px` |
| Dunkel | `.tag.dark` | `--scrim`, `--on-deep` |
| Im Thumb | `pimg()` in `.line-thumb` | `.line-thumb` ist `position:static`, Bezug ist `.sheet` oder `.screen`. Das Etikett liegt außerhalb des Thumbs oben links am Blatt (gemessen) |
| Platzhalter, Texte | Render-Funktion | „Kampagnenmotiv, Platzhalter“, „Redaktionsmotiv, Platzhalter“, „Referenz Microsoft, Feed-Bild folgt“, „Kampagnenmotiv, Platzhalter, Slot leer“, Bildname plus „, Platzhalter“ |
| Ersatz, Texte | Reduced Motion oder Bildfehler | „Videoslot: eigenes Material folgt“, „Bildslot: eigenes Material folgt“ |

Tokens: `--surface`, `--ink-muted`, `--scrim`, `--on-deep`, `--radius-pill`. Maße fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Etikett Geprüft (`.type-badge`, `refCard()`, `screenRefProd()`, Geprüfte Geräte Katalog, Geprüftes Gerät)
Markiert Geräte der geprüften Spur auf dem Bild.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | „Geprüft“, `top:14px`, `left:14px`, 12/16 px, 600, Pille, `--chip-cool`, `--on-chip-cool`, `padding:4px 12px` |

Tokens: `--chip-cool`, `--on-chip-cool`, `--radius-pill`. Maße fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Etikett Zustand und Farbe (`.pill-ink`, `.type-meta`, `refCard()`, `screenRefProd()`, Geprüfte Geräte Katalog, Geprüftes Gerät)
Zeigt „Zustand gut“, „Zustand sehr gut“ und „Farbe ...“ neben dem Status.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | `t.zustand`, `t.farbe` | 12/16 px, 600, Pille, `--chip-cool`, `--on-chip-cool`, `padding:4px 12px`, ohne Rand (gemessen) |
| Ohne Farbe | `t.farbe` fehlt | Keine Farb-Pille |

Tokens: `--chip-cool`, `--on-chip-cool`, `--radius-pill`. `.type-meta` `gap:12px`, `margin-top:12px` fester Wert, kein Token.

Handy: gleich, `flex-wrap:wrap`.

Desktop: gleich.

Bewegung: keine.

### Etikett warm (`.bst-etikett`, `bstRowHTML()`, `recompute()`, Konfigurator, Ausstattung)
Warmes Etikett neben Titeln, Text „Empfohlen“, kuratiert (E-065).

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Empfohlen | `bstEmpList()` aus `KUR.empfohlen` | 12/16 px, 600, Pille, `--chip-warm`, `--accent-warm-text`, `padding:4px 12px`, `margin-left:8px` (gemessen) |
| Stufe | `KUR.empfohlene_stufe`, sonst `t.empfohlen` | Gleiches Aussehen |

Tokens: `--chip-warm`, `--accent-warm-text`, `--radius-pill`. Maße fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Verfügbarkeit (`.stat`, `statHTML()`, `stockState()`, `refBand()`, Startseite, Geräte, Geprüfte Geräte Katalog, Geprüftes Gerät)
Punkt plus Text aus dem Bestand.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Sofort verfügbar | Bestand über `CFG.knappSchwelle` (5), `.ok` | Punkt `--sf-success`, Text `--sf-text-2`, „sofort verfügbar“ |
| Im Band | `refBand()`, fest `.ok` | Text „Sofort verfügbar“, unabhängig von der Menge |
| Knapp | Bestand 2 bis 5, `.low` | Punkt und Text `--warning`, „nur noch n verfügbar“ |
| Einzelstück | Bestand 1, `.low` | Punkt und Text `--warning`, „Einzelstück“ |
| Vergriffen | Bestand 0, `.out` | Punkt `--sf-onrequest`, Text `--sf-text-2`, „derzeit vergriffen“. Nur auf der Produktseite, der Katalog filtert auf Bestand |

Tokens: `--sf-success`, `--sf-incoming`, `--warning`, `--sf-onrequest`, `--sf-text-2`, `--sf-text-small`. Punkt 8 x 8 px rund (50 %), `gap:8px`, fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Eingabefeld (`.fld`, `sheetHTML()`, `screenRefKasse()`, Anfrage-Blatt, Kasse)
Beschriftetes Textfeld.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Label 12/16 px, 600, `--ink-muted`. Feld Rand 1 px `--control-border`, `--radius-s`, `--surface-raised`, `padding:var(--space-3)`, `min-height:44px` (gemessen) |
| Platzhalter | leer | `--ink-subtle` |
| Hover | | im Prototyp nicht gezeichnet |
| Fokus | `:focus` | Ring plus Rand `--focus` |
| Fehler | | im Prototyp nicht gezeichnet, keine Prüfung, kein `required` |
| Gesperrt | | im Prototyp nicht gezeichnet |

Tokens: `--ink-muted`, `--control-border`, `--radius-s`, `--surface-raised`, `--space-3`, `--ink-subtle`, `--focus`, `--focus-ring`, `--sf-ink`, `--sf-space-5` (Abstand nach unten). 12/16 px, 44 px fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Feldzeile (`.frow`, `sheetHTML()`, `screenRefKasse()`, Anfrage-Blatt, Kasse)
Setzt Name und E-Mail nebeneinander.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | `grid`, `gap:0 20px` |

Tokens: keine, `gap` fester Wert, kein Token.

Handy: unter 560 px 1 Spalte.

Desktop: ab 560 px `1fr 1fr`.

Bewegung: keine.

### Zustimmung (`.chk-line`, `sheetHTML()`, `screenRefKasse()`, Anfrage-Blatt, Kasse)
Natives Kontrollkästchen mit Text.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | 12 px, `--sf-text-2`, Zeilenhöhe 1.55, `gap:12px` |
| Gewählt | Nutzer | `accent-color:var(--accent-text)` |
| Fokus | Tastatur | Ring (gemessen) |
| Fehler, nicht gesetzt | | im Prototyp nicht gezeichnet, Weitergehen ist ohne Haken möglich |

Tokens: `--sf-text-micro`, `--sf-text-2`, `--accent-text`, `--sf-space-4`.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Menge (`.qty`, `.qv`, `data-q`, `data-lq`, `data-bq`, `data-rq`, Konfigurator, Ausstattung, Anfrage-Blatt, Geprüftes Gerät)
Plus-Minus-Zähler in drei Größen.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe, Standard | `.qty` | 44 x 44 px, `--radius-s`, Rand 1 px `--control-border`, Zahl `.qv` 1.5rem, 600, tabellarisch, `min-width:56px` |
| Ruhe, in `.line-ctl` | Anfrage-Blatt | 32 x 32 px, Zeichen 15 px, `.qv` `min-width:34px`, `--sf-text-body` |
| Ruhe, in `.bst-qty` | Ausstattung | 30 x 30 px, Zeichen 14 px, `.qv` `min-width:26px`, `--sf-text-small` |
| Hover | Zeiger | `--sf-surface-2` |
| Aktiv | | im Prototyp nicht gezeichnet |
| Fokus | Tastatur | Ring |
| Minimum | Menge 1 | Minus bleibt aktiv, Wert bleibt 1 |
| Maximum, gesperrt | Nur Geprüftes Gerät, Menge gleich Bestand | Plus `disabled`, Inline `opacity:.4`, `cursor:default`, darunter `.small` „maximal n verfügbar“ (gemessen) |

Tokens: `--control-border`, `--radius-s`, `--sf-surface-2`, `--sf-text-body`, `--sf-text-small`, `--sf-dur-1`, `--sf-ease`. Maße fester Wert, kein Token. Trefferfläche `::after`, `inset:-8px`.

Handy: gleich.

Desktop: gleich.

Bewegung: Hover effect, `background`, 150 ms, `--sf-ease`, Verzögerung 0 (gemessen). Tabular numbers.

### Haken (`.chk`, `recompute()`, `bstRowHTML()`, Konfigurator, Ausstattung)
Quadrat mit Häkchen als Auswahlanzeige.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | 26 x 26 px, `--radius-s`, Rand 1.5 px `--control-border`, Häkchen `color:transparent` |
| Gewählt in `.tierrow.on` | Stufe gewählt | Fläche und Rand `--sf-ink`, Häkchen `#fff`, fester Wert, kein Token |
| Gewählt in `.bst.on` | Baustein gewählt | Fläche und Rand `--sf-accent-strong`, Häkchen `#fff`, fester Wert, kein Token |

Tokens: `--control-border`, `--radius-s`, `--sf-ink`, `--sf-accent-strong`, `--sf-dur-2`, `--sf-ease`.

Handy: gleich.

Desktop: gleich.

Bewegung: Pop in nur in `.bst.on`: `chkIn`, `transform` am `svg`, 220 ms, Überschwingkurve, Verzögerung 0. `updateAus()` schreibt die Karten neu, deshalb startet die Bewegung bei jedem Klick an allen gewählten Bausteinen (gemessen). `transition` auf `background`, `border-color`, `color` 260 ms ist definiert, läuft nicht, weil `.tierrow` und `.bst` neu geschrieben werden (gemessen).

### Entfernen (`.line-x`, `sheetHTML()`, `ausRowsHTML()`, `screenRefKasse()`, Anfrage-Blatt, Ausstattung, Kasse)
Kreuz zum Entfernen einer Position.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | 30 x 30 px, `--radius-s`, Icon `--sf-ink` (gemessen): `.line-x{color:var(--sf-text-2)}` verliert gegen `.screen button` |
| In `.arow` | Ausstattung | 26 x 26 px, `margin-top:-2px` |
| Hover | Zeiger | `--sf-surface-2`, Icon `--sf-ink` |
| Fokus | Tastatur | Ring |

Tokens: `--radius-s`, `--sf-surface-2`, `--sf-ink`. Maße fester Wert, kein Token. Trefferfläche `::after`, `inset:-8px`.

Handy: gleich.

Desktop: gleich.

Bewegung: keine, Hover springt.

### Summe (`.sum`, `sheetHTML()`, `screenRefKasse()`, Anfrage-Blatt, Kasse)
Summenzeile mit großer Rate, darunter meist die Bruttozeile als `.micro`.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Linie oben, `padding-top:var(--sf-space-4)`, Betrag 28/32 px, 300, `--sf-accent-strong`, tabellarisch |
| Ohne Linie | Kasse Schritt 3, Inline `border-top:0` | Keine Linie |

Tokens: `--sf-border`, `--sf-space-2`, `--sf-space-4`, `--sf-accent-strong`, `--sf-text-small`. 28/32 px fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine. Tabular numbers.

### Positionsbild (`.line-thumb`, `sheetHTML()`, `screenRefKasse()`, Anfrage-Blatt, Kasse)
Kleines Quadrat mit Gerätebild in Positionszeilen.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | 64 px, 1:1, `--sf-surface-2`, `--sf-radius-sm`, Bild 86 % |
| Ohne Bild | `fam` fehlt, etwa Baustein-Position in der Anfrage | `.mock` |

Tokens: `--sf-surface-2`, `--sf-radius-sm`. 64 px fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Positionszeile (`.aus-rows`, `.arow`, `.rt`, `ausRowsHTML()`, Ausstattung, Anfrage-Blatt, Kasse)
Kompakte Liste aus Gerät und Bausteinen.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | 14 px, `padding:11px 0`, Linie oben außer erste Zeile, Titel 600, Unterzeile 12 px `--sf-text-2`, Betrag tabellarisch |
| Entfernbar | `removable` wahr, Summenleiste und Positionsblatt | Mit `.line-x` |
| Nur Anzeige | Abschluss Anfrage und Kasse | Ohne `.line-x` |
| Mit Paketinhalt | `ctx.zub` | Je Teil eine Zeile „inkl. ...“ |
| Mit Menge | Menge größer 1 | „Menge n“ in der Unterzeile |

Tokens: `--sf-border`, `--sf-text-small`, `--sf-text-micro`, `--sf-text-2`. `padding`, `gap:10px` fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine. Tabular numbers.

### Leerzustand (`.empty`, `sheetHTML()`, `screenRefKat()`, Anfrage-Blatt, Geprüfte Geräte Katalog)
Mittiger Hinweis mit einem Knopf.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Leer, Anfrage | Korb ohne Positionen | „Noch nichts drin“, Text, `.btn.ghost` „Geräte ansehen“, kein Blattfuß |
| Leer, Katalog | Bestand „alles vergriffen“ | „Gerade sind alle Geräte im Einsatz“, Text mit Rate ab `abFrom()`, `.btn.primary` „Neugerät konfigurieren“ |

Tokens: keine eigenen. `padding:clamp(40px,8cqw,80px) 0` fester Wert, kein Token.

Handy: gleich, Abstand über `cqw`.

Desktop: gleich, Abstand über `cqw`.

Bewegung: keine.

### Abschluss (`.done`, `.done-heart`, `.done-id`, `sheetHTML()`, `screenRefKasse()`, Anfrage-Blatt, Kasse)
Bestätigung nach Anfrage oder Zahlung.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Anfrage gesendet | `state.aqStep` 3 | Herz, „Anfrage gesendet“, „Ihre Anfrage-ID“, feste Platzhalter-ID, Text, Positionen aus `state.lastOrder` |
| Abo aktiv | `state.kaStep` 4 | Herz, „Abo aktiv, vielen Dank“, „Ihre Abo-Nummer“, feste Platzhalter-ID, Text, Positionen |
| Zahlung abgebrochen | `state.kaStep` 5 | Ohne Herz, „Zahlung abgebrochen“, siehe Kasse |

Tokens: `--sf-space-5`, `--sf-ink` (Inline an `.done-id`). Herz 64 x 57 px, `padding:clamp(30px,6cqw,60px) 0` fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: Enter mit Translate über `data-rev`: `revUp`, .7s, `--sf-ease`, Verzögerung 0. Das Herz trägt `.go`, `beat` läuft mit Dauer 0s, also ohne sichtbare Wirkung (gemessen, Prototyp). Im Shop schlägt das Herz auf „Anfrage gesendet“ nicht.

### Inklusivliste (`.incl`, `inclList()`, Konfigurator, Geprüftes Gerät)
Vier Leistungen plus Schlusszeile.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Punkt 9 x 9 px in `--marker` statt Haken (`svg` aus), `--ink`, 14 px, `padding:13px 0`, Linie oben `--line` |
| Schlusszeile | `.last` | Ohne Punkt, 600, `--heading` |

Tokens: `--marker`, `--radius-pill`, `--ink`, `--line`, `--heading`, `--sf-text-small`. 9 px, 13 px, `gap:12px` fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Konditionszeile (`.cond`, `screenRefProd()`, `screenAusstattung()`, Ausstattung, Geprüftes Gerät)
Eingerahmte Textzeile für Mindestlaufzeit, Vergriffen-Text und Rückrichtung.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Linie oben und unten, `padding:16px 0`, 14 px, `--sf-text-2`, `b` 600 `--sf-ink` |
| Variante | Inline `border-bottom:0` oder `border-top:0;padding-bottom:0` | Eine Linie weniger |

Tokens: `--sf-border`, `--sf-text-small`, `--sf-text-2`, `--sf-ink`. 16 px fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Gruppe (`.grp`, `.grp-h`, `.now`, `screenKonfig()`, `screenRefProd()`, Konfigurator, Geprüftes Gerät)
Auswahlblock mit Kopfzeile links und aktuellem Wert rechts.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | `padding:var(--sf-space-5) 0`, Linie oben, erstes Vorkommen ohne Linie. `.now` 14 px, 600 |
| Wert | `recompute()` schreibt `[data-now]` | Text wechselt ohne Bewegung |

Tokens: `--sf-space-5`, `--sf-space-4`, `--sf-border`, `--sf-text-small`. `gap:14px` fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Bühne (`.kfg`, `.kstage-wrap`, `.kstage`, `.tilt`, `.kstage-cap`, `initScreen()`, Konfigurator, Geprüftes Gerät)
Zweispalter mit Gerätebild links, das auf den Zeiger reagiert.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | `.kstage` 1:1, `--surface-raised`, kein Verlauf, `--sf-radius` (gemessen `background-image:none`) |
| Neigung | Zeiger über `[data-stage]`, nur `(pointer:fine)` und ohne `REDUCE` | `.tilt` `rotateY(x*7deg) rotateX(-y*5deg)`, `x` und `y` von -.5 bis .5 |
| Verlassen | `pointerleave` | Inline-`transform` leer, Rückkehr über die Transition |
| Farbe gewechselt | `recompute()`, `data-stageimg` | `pimg()` schreibt das Bild neu. Beide Farben zeigen dasselbe Referenzbild, solange `IMAGES.live` falsch ist |
| Laden, Fehler | Bildfehler | `src` wechselt auf `surface-pro-freisteller.png`, ohne Zwischenzustand |

Tokens: `--surface-raised`, `--sf-radius`, `--sf-text-small`, `--sf-text-2`, `--sf-ink`, `--sf-space-5`, `--sf-space-6`, `--sf-ease`. `perspective:1100px`, `top:96px`, Spaltenmaße fester Wert, kein Token.

Handy: unter 860 px 1 Spalte, `gap:var(--sf-space-6)`, `.kstage-wrap` statisch.

Desktop: ab 860 px `1.02fr .98fr`, `gap:clamp(32px,5cqw,80px)`, `.kstage-wrap` `position:sticky`, `top:96px` (gemessen).

Bewegung: 3D tilt / Flip mit Perspective, `transform` an `.tilt`, .35s, `--sf-ease`, Verzögerung 0 (gemessen). `.kstage` hat `transition:background .6s`, `.kstage img` `transform .5s`, `opacity .4s`, beide ohne Auslöser im Surface-Zweig.

### Ratenband (`.band`, `.band-in`, `.band-break`, `screenKonfig()`, `screenRefProd()`, Konfigurator, Geprüftes Gerät)
Klebende Leiste unten mit Rate, Aufschlüsselung und Hauptknopf.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | `--surface`, Linie oben, kein Blur, `position:sticky`, `bottom:0`, `z-index:15`. Im Hub seit E-276 `bottom:var(--sl-ew-h, 0px)` (Baustein Einwilligungsleiste) |
| Einwilligungsleiste offen | `--sl-ew-h` gesetzt | steht auf der Einwilligungsleiste. In engen Fenstern mit `data-ew-offen` an `html` `position:static` (Baustein Einwilligungsleiste) |
| Geändert | `pushRate(..., true)` setzt `.flash`, nur Konfigurator | Linie oben wechselt von `--brand` zurück auf `--line` |
| Geprüftes Gerät | `screenRefProd()` | Statische Summe, kein `.rate-live`, kein `.flash`, „Abo starten“, Hinweis „Zubehör und Lizenzen wählen Sie im nächsten Schritt“ |
| Vergriffen | Bestand 0 auf der Produktseite | Band entfällt |
| Aufschlüsselung | `[data-brk-dev]`, `[data-brk-add]`, `[data-brk-gross]` | „Gerät x €“, leer für Zubehör (keine `data-ad`-Zeile im Render), Brutto |

Tokens: `--surface`, `--sf-border`, `--brand`, `--line`, `--sf-gutter`, `--sf-container`, `--sf-text-micro`, `--sf-text-2`, `--sf-ink`, `--sf-ease`. `padding:14px` plus `env(safe-area-inset-bottom)`, `gap:18px` fester Wert, kein Token.

Handy: `.band-in` mit `flex-wrap:wrap`, Knopf per `margin-left:auto`. Rate gemessen 28 px.

Desktop: Rate gemessen 44 px, `.band-in` bis `calc(var(--sf-container) - 2*var(--sf-gutter))`.

Bewegung: Pulse, Näherung: `slBandFlash`, `border-top-color`, .6s, `--sf-ease`, Verzögerung 0 (gemessen).

### Rate im Band (`.band-num`, `.rate-live`, `pushRate()`, `animateRate()`, Konfigurator, Ausstattung, Geprüftes Gerät)
Große Monatsrate mit Einheit.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Betrag `clamp(28px,3.4cqw,44px)!important`, 300, `--sf-accent-strong`, tabellarisch, Einheit 14 px `--sf-text-2` |
| Zählt | Wert ändert sich, auch beim Laden des Konfigurators von 0 an | Zahlen laufen zum Zielwert |
| Pulst | `pushRate()` mit `flash` wahr und geändertem Wert | Betrag skaliert kurz |
| Inline-Größe | `.aus-bar` setzt `font-size:1.55rem` | Wirkt nicht, `!important` gewinnt, gemessen 28 px |

Tokens: `--sf-accent-strong`, `--sf-text-small`, `--sf-text-2`. `clamp` fester Wert, kein Token.

Handy: gemessen 28 px.

Desktop: gemessen 44 px.

Bewegung: Number ticker mit Tabular numbers, Text per `requestAnimationFrame`, 420 ms, Ease-out `1-(1-p)^3`, Verzögerung 0. Pulse, Näherung: `ratepulse`, `transform`, .42s, Überschwingkurve, Verzögerung 0 (gemessen).

### Dialog (`.dlg`, `.dlg-in`, `altDlg()`, `screenRefKasse()`, `screenAusstattung()`, `zubSheet()`, `placeSheet()`, Anfrage-Blatt, Kasse, Ausstattung, Geprüftes Gerät)
Modale Ebene mit Scrim, Inhalt je Seite als eigener Baustein.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Offen | Zustand wahr, `data-dlgpos` | `absolute`, `top` und `height` aus `scrollTop` und `clientHeight`, `--scrim`, `z-index:44`, `.dlg-in` `--sf-surface`, ohne Schatten, `max-width:520px` |
| Fokus | | Knöpfe mit Ring, Fokussteuerung im Prototyp nicht gezeichnet |
| Escape | | im Prototyp nicht gezeichnet |
| Seite dahinter | | Bleibt scrollbar, nur `.sheetopen` sperrt |

Tokens: `--scrim`, `--sf-surface`, `--sf-radius`. `padding:24px`, `clamp(24px,4cqw,36px)`, `max-width:520px` fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: Enter mit Translate: `dlgIn`, `transform`, .3s, `--sf-ease`, Verzögerung 0 (gemessen).

### Griff (`.grip`, `data-grip`, `shDragEnd()`, Ausstattung, Geprüftes Gerät)
Ziehleiste oben am Unterblatt.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Balken 44 x 5 px, `--sf-border-strong`, `--radius-none`, `cursor:grab`, `touch-action:none`, `aria-hidden` |
| Ziehen | `pointerdown` am Griff | Blatt folgt dem Zeiger nach unten, nach oben begrenzt auf 0. `.dlg` Inline `rgba(12,14,17, .42*(1-dy/h))`, fester Wert, kein Token (gemessen) |
| Loslassen, weit | Weg über 30 % der Höhe oder Tempo über .6 px/ms | Blatt fährt um Höhe plus 24 px raus, Scrim auf 0, nach 260 ms geschlossen (gemessen) |
| Loslassen, kurz | sonst | Blatt federt auf 0, Scrim wieder `--scrim` (gemessen) |
| Fassen während Rückfedern | `pointerdown` | Aktueller Versatz wird aus `DOMMatrixReadOnly` übernommen |
| Ab 760 px im Zubehörblatt | Container-Regel | `display:none` |

Tokens: `--sf-border-strong`, `--radius-none`, `--sf-dur-2`, `--sf-ease`, `--scrim`. Balkenmaße und Schwellen fester Wert, kein Token.

Handy: sichtbar.

Desktop: im Positionsblatt sichtbar, dieses öffnet nur unter 900 px. Im Zubehörblatt ab 760 px aus.

Bewegung: Drag, `transform`, ohne Transition, will-change nur während des Ziehens. Swipe to dismiss, `transform`, 260 ms, `--sf-ease`, Verzögerung 0. Rückfedern Bounce, Näherung, `transform`, .45s, Überschwingkurve, Verzögerung 0. Interruptible animation beim erneuten Fassen.

### Medienslot (`.vslot`, `.vposter`, `vslot()`, `slVideo()`, `slMotiv()`, `observeMedia()`, Startseite, Geräte)
Einheitlicher Rahmen für Film, Poster oder Motiv.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Video läuft | Sichtbar ab 15 %, `IntersectionObserver`, im Akkordeon nur `.acc-layer.on` | `video` `muted loop playsinline`, `object-fit:cover` |
| Video pausiert | Außerhalb des Bildes, oder `data-up` durch den Nutzer | Standbild |
| Poster | `REDUCE` oder `OFFLINE` | `img.vposter` |
| Motiv | `slMotiv()` | `img.vposter` plus `.tag` |
| Fehler | `error` an `video` oder `img` im Slot, `initScreen()` | Inhalt wird `.slot-leer` plus `.tag` „Bildslot: eigenes Material folgt“ |
| Laden | `preload="metadata"` | im Prototyp nicht gezeichnet |

Tokens: `--surface-deep` (in `.sl-hf`). Sonst `background:#0E1116`, fester Wert, kein Token.

Handy: Hero mit eigener Video-Datei, siehe Breakpoints.

Desktop: gleich.

Bewegung: Loop des Videos, keine CSS-Bewegung.

### Videoknopf (`.vctl`, `slVctl()`, Startseite)
Hält das Hero-Video an und startet es wieder.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Spielt | Standard | 44 x 44 px, `--radius-s`, Rand `--on-deep`, `--scrim`, Pause-Icon `.ic-pause` |
| Pausiert | Klick, `.paused`, setzt `data-up` am Video | Play-Icon `.ic-play`, `aria-label` bleibt „Video anhalten“ |
| Hover | Zeiger | `--surface-deep` |
| Fokus | Tastatur | Ring |
| Reduced Motion | `REDUCE` oder `OFFLINE` | Knopf entfällt |

Tokens: `--radius-s`, `--on-deep`, `--scrim`, `--surface-deep`. 44 px, `top:18px`, `right:18px` fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine, Hover springt.

### Produktbild (`.dev-field img`, `.type-field img`, `.kstage img`, `.line-thumb img`, `pimg()`, `imgModel()`, `IMAGES`, Fehler-Listener am `document`, Startseite, Geräte, Konfigurator, Anfrage-Blatt, Geprüfte Geräte Katalog, Geprüftes Gerät, Kasse)
Bildslot mit `srcset` aus dem Manifest.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Platzhalter, Referenz | `IMAGES.live` falsch, heutiger Stand | `img` mit `m.ref` plus `.tag` „Referenz Microsoft, Feed-Bild folgt“ |
| Live | `IMAGES.live` wahr | `srcset` aus `IMG_W`, `sizes` aus `SZ`, WebP |
| Ohne Modell | `OFFLINE` oder keine MSKU | `.mock` |
| Laden | `fetchpriority="high"` oder `loading="lazy"`, `decoding="async"` | im Prototyp nicht gezeichnet |
| Fehler | `error` in `.dev-field`, `.type-field`, `.kstage`, `.line-thumb` | `src` wird `surface-pro-freisteller.png`, einmalig über `data-lokal` |
| Randlos | `src` enthält `Produkt/` in `.dev-field`, `.type-field`, `.kstage` | 100 % x 100 %, `object-fit:cover` |

Tokens: keine, Maße fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine eigene, siehe Träger.

### Bildersatz (`.scene`, `.sc-team`, `.sc-focus`, `.sc-detail`, `.mock`, `.slot-leer`, `scene()`, `mock()`, `slotArt()`, Geräte, Startseite, Geprüftes Gerät)
Motive aus der Bildwelt, wo kein eigenes Material vorliegt. Fehlt ein Medium, steht eine ruhige Fläche mit Etikett. Es gibt keine gezeichnete Szene und keine Verläufe mehr (B2).

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| `.scene` | Standard | `--surface-sand` plus `Bildwelt/surface-go-kontext.jpg`, `28% 40%/cover` |
| `.sc-team` | `scene("team")` | Position `88% 22%`, Größe 190 % |
| `.sc-focus` | `scene("focus")` | Position `52% 62%`, Größe 150 % |
| `.sc-detail` | `scene("detail")` | `--surface-raised` plus `surface-pro-freisteller.png`, zentriert, `contain` |
| Drittes Use-Case-Motiv | `.ucard:nth-child(3) .scene`, auch `.mood .scene` | `surface-stift-dunkel.jpg`, `60% 50%`, `cover` |
| `.mock` | `mock()` | 88 % breit, 16:9, `surface-pro-freisteller.png`, `contain` |
| Slot ohne Kurationsmotiv | `slotArt()`, Quelle immer `null` | `.scene` plus `.tag` „..., Slot leer“ |
| Medium fehlt oder lädt nicht | `error` an `video` oder `img`, Film bei reduzierter Bewegung ohne Standbild | `.slot-leer`, flach `--surface-raised`, `.tag` „Bildslot: eigenes Material folgt“ oder „Videoslot: eigenes Material folgt“ |

Tokens: `--surface-sand`, `--surface-raised`. Bildpositionen fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Refurbished-Band (`.refslot`, `.refband`, `refBand()`, Startseite, Geräte)
Einziger Hinweis auf geprüfte Geräte auf diesen Seiten.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe, Bestand vorhanden | `refAvail()` nicht leer | `--surface-sand`, `padding:20px 24px`, `.stat.ok` „Sofort verfügbar“, Text mit kleinster Rate aus `refMin()`, `.platzhalter`, `.lnk-ink` |
| Ohne Bestand | Schalter „alles vergriffen“ | Funktion liefert leer. Auf der Geräteseite bleibt `section.sect-tight` als Abstand |
| Bestand knapp, Einzelstücke, ein Typ vergriffen | Schalter | Rate neu aus den verfügbaren Typen, Aussehen gleich |
| `.refslot.off` | | Klasse wird nie gesetzt |

Tokens: `--surface-sand`, `--sf-radius`, `--sf-ink`, `--sf-text-small`. `padding`, `margin-top:clamp(20px,3cqw,34px)`, `min-width:15rem` fester Wert, kein Token.

Handy: `flex-wrap:wrap`.

Desktop: einzeilig.

Bewegung: keine. Accordion / Collapse über `grid-template-rows` 550 ms ist definiert und hat keinen Auslöser.

### Use-Case-Kachel (`.uc`, `.slim`, `.ucard`, `.ucard-in`, `.ucard-go`, `screenStartSurface()`, `useCases()`, Startseite, Geräte)
Situation als Bildkarte, führt mit Vorbelegung in den Konfigurator.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe, Startseite | `.uc` | 4:5, `slMotiv()` plus `.tag`, Plakette `linear-gradient` nach oben, Titel 18/26 px, 600, `--on-deep` |
| Ruhe, Geräte | `.uc.slim` | 3:2 (gemessen), `slotArt()` mit Bildersatz |
| Hover | Zeiger | Pfeil in „Passendes Gerät“ rückt 4 px |
| Aktiv | | im Prototyp nicht gezeichnet |
| Fokus | Tastatur | Ring |
| Klick | `data-uc` | `state.fami`, `state.presetSize`, Seite Konfigurator |
| Platzhalter | Motive | `.tag`, Abschnitt mit `.platzhalter` „Platzhalter-Motive“ |

Tokens: `--on-deep`, `--sf-radius`, `--sf-text-micro`, `--space-12`, `--sf-dur-1`, `--sf-ease`. Verlauf `Token `schleier``, `b` 18/26 px, Sperrung -.01em, `padding:48px 20px 22px` fester Wert, kein Token. `.ucard:first-child .vposter` `scale(1.02)` fest.

Handy: unter 620 px 1 Spalte, ab 620 px 2 Spalten.

Desktop: ab 900 px 4 Spalten, `gap:clamp(12px,1.8cqw,20px)`.

Bewegung: Hover effect mit Translate, `transform` translateX(4px) am `svg`, 150 ms, `--sf-ease`, Verzögerung 0 (gemessen). `--d` ist gesetzt und wirkt nicht, das Element trägt kein `data-rev`.

## Startseite

Reihenfolge in `screenStartSurface()`: Kopf, Hero, Ratenband, Kampagne, Geräte, Use Cases, Vorteile, Können, Mood, Modern Workplace, Community, Inspiration, Zitat, Band Versprechen, Fuß.

### Hero (`.sl-hf`, `.sl-hf-hero`, `.sl-hf-a`, `.sl-hf-in`, `.sl-veil`, `.hero-cta`, `screenStartSurface()`, Startseite)
Film über die ganze Breite mit blauem Verlauf, Kernsatz und zwei Knöpfen.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | `display:flex`, `align-items:flex-end`, Grund `--surface-deep`, Film absolut, `.sl-veil` darüber, Text `--on-deep`, Eyebrow `--on-deep-accent` |
| Video pausiert | `.vctl` | Standbild, siehe Videoknopf |
| Reduced Motion | `REDUCE` | Nur Poster, kein `.vctl` |
| Bildfehler | `error` | `scene()` plus `.tag`, siehe Medienslot |
| Knöpfe | „Gerät wählen“, `.btn.primary`. „So funktioniert es“, `.btn.ghostw` | Beide führen auf `geraete` |

Tokens: `--surface-deep`, `--on-deep`, `--on-deep-accent`, `--space-3`, `--space-4`, `--space-6`, `--space-12`, `--sf-text-display`. `min-height:clamp(520px,47cqw,800px)`, `.lead` `max-width:50ch`, `.hero-cta` `gap:12px`, Verlauf `Token `schleier`` fester Wert, kein Token.

Handy: gemessen `min-height:520px`, Display 44 px. Verlauf `180deg, schleier 10 % 0%, schleier 60 % 28%, schleier 92 % 100%`. Video `surface-business-hero-mobil.mp4`, wenn `state.view` mobil oder Fenster unter 700 px.

Desktop: gemessen `min-height:657px` bei 1398 px, Display 64 px. Verlauf `180deg, schleier 0 % 18%, schleier 55 % 52%, schleier 90 % 100%`.

Bewegung: Loop des Videos, `autoplay`. Sonst keine, `.display`, `.lead` tragen kein `.fx` und kein `data-rev`.

### Hero-Ratenband (`.sl-rateband`, `.sl-rateband-in`, `.sl-rb-rate`, `.sl-rb-fig`, `.sl-rb-u`, `.sl-rb-facts`, `screenStartSurface()`, Startseite)
Blaues Band direkt unter dem Hero mit kleinster Rate, drei Fakten und Reseller-Logo.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | `abFrom(b.fams[1])` | Fläche `--surface-brand`, Zahl 44/48 px, 300, `--on-brand-display`, Einheit und Fakten 14/20 px `--on-brand`, Punkt 6 x 6 px `--on-brand` |

Tokens: `--surface-brand`, `--on-brand`, `--on-brand-display`, `--radius-pill`, `--space-1`, `--space-2`, `--space-3`, `--space-4`, `--space-5`, `--space-6`, `--space-12`. 44/48 px, 14/20 px, 6 px fester Wert, kein Token.

Handy: unter 900 px 1 Spalte, Blöcke untereinander.

Desktop: ab 900 px `auto 1fr auto`, `align-items:baseline`, Logo `align-self:center` (gemessen 3 Spalten).

Bewegung: keine.

### Kampagne (`.b2`, `.b2-in`, `.hl-l`, `.hl-s`, `screenStartSurface()`, Startseite)
Großes Motiv mit englischer Kopfzeile, deutscher Subzeile und Link.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | `b.slots.buehne2` | Motiv `Motive/buehne.jpg`, `.sl-veil` z 2, Text z 3 in `--on-deep`, `.h1` `max-width:24ch`, `.lead` `max-width:50ch` |
| Link Hover | `.lnk.onw` | Pfeil rückt 4 px |
| Platzhalter | Motiv und Link-Ziel | `.tag` „Kampagnenmotiv, Platzhalter“, `.platzhalter` „Link-Ziel Platzhalter“. Link führt im Prototyp auf `geraete` |

Tokens: `--on-deep`, `--sf-radius`, `--space-2`, `--space-8`. `min-height:clamp(320px,38cqw,500px)`, Verlauf `Token `schleier``, `object-position:50% 22%` fester Wert, kein Token.

Handy: bis 760 px `padding-top:200px` und Verlauf `180deg, schleier 0 % 12%, schleier 78 % 40%, schleier 94 % 100%`. Bis 560 px Kurzzeile `.hl-s` statt `.hl-l`. Gemessen `min-height:320px`.

Desktop: Verlauf `180deg, schleier 0 % 18%, schleier 72 % 50%, schleier 94 % 100%`. Gemessen `min-height:500px`, `padding:32px`.

Bewegung: keine.

### Gerätebahn (`.bahn`, `screenStartSurface()`, Startseite)
Drei Gerätekarten nebeneinander, auf dem Handy als Snap-Karussell.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | `grid`, `gap:clamp(14px,2cqw,28px)` |
| Wischen | Handy, nativ | `scroll-snap-type:x mandatory`, Scrollleiste aus |

Tokens: keine, Maße fester Wert, kein Token.

Handy: unter 860 px `grid-auto-columns:min(78%,420px)`, `overflow-x:auto` (gemessen 259 px je Karte bei 372).

Desktop: ab 860 px `grid-auto-columns:1fr`, `overflow:visible` (gemessen 3 Spalten je 368 px).

Bewegung: keine, Snap ist nativ.

### Gerätekarte (`.dev`, `.dev-field`, `.dev-name`, `.dev-claim`, `.dev-meta`, `.dev-rate`, `.dev-go`, `devCard()`, Startseite)
Karte je Gerätereihe, führt in den Konfigurator.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Feld 4:3.4, `--surface-raised`. Name 24/32 px, 400. Rate 28/32 px, 300, `--sf-accent-strong`, `small` `--ink-muted`. Pfeilfeld 38 x 38 px, `--radius-s`, Rand `--control-border` |
| Hover | Zeiger | Bild `translateY(-8px) scale(1.03)`. `.dev-go` Fläche und Rand `--sf-ink`, Pfeil `--sf-surface`, `translateX(3px)` |
| Aktiv | | im Prototyp nicht gezeichnet |
| Fokus | Tastatur | Ring |
| Klick | `data-fam` | `state.fami`, Seite Konfigurator |
| Platzhalter | `pimg()` | `.tag` unten links |

Tokens: `--surface-raised`, `--sf-radius`, `--sf-text-small`, `--sf-text-2`, `--sf-text-micro`, `--ink-muted`, `--sf-accent-strong`, `--radius-s`, `--control-border`, `--sf-ink`, `--sf-surface`, `--sf-border`, `--sf-dur-1`, `--sf-dur-3`, `--sf-ease`. 24/32 px, 28/32 px, 38 px fester Wert, kein Token.

Handy: Breite aus `.bahn`.

Desktop: Breite aus `.bahn`.

Bewegung: Hover effect mit Translate und Scale, `transform` am Bild, 550 ms, `--sf-ease`, Verzögerung 0. Hover effect, `.dev-go` `background`, `border-color`, `transform`, 150 ms, `--sf-ease`, Verzögerung 0 (gemessen). Pfeilfarbe springt. `--d` ist gesetzt und wirkt nicht.

### Karten einer Reihe gleich hoch (W1, 8095, Shop-PR 92, alle Seiten mit Kartenreihen)
Karten einer Reihe sind gleich hoch, der Fuß steht bündig.

- Ab 768 Breite stehen Bild, Titel, Zeile unter dem Titel (Etikett oder Satz), Inhalt und Fuß mit Rate und Knöpfen über die ganze Reihe auf gleichen Linien, auch wenn ein Titel umbricht oder einer Karte ein Teil fehlt.
- Umgesetzt als Subgrid, jeder Teil auf fester Spur, die Karte teilt die Spuren der Reihe.
- Modellkarte (`.sl-mk-raster`, `/de/geraete`, Reihenseite Surface Pro, „Passende Geräte“ der Produktseiten): fünf Spuren, Bild, Titel, Etikett „Copilot+ PC“, Fakten, Fuß. Die Lizenzkarte teilt die Spuren. Der Reihenabstand von 40 px steht als Polster unter jeder Zelle, nicht als Rasterlücke, sonst verteilt der Browser die Lücke in die Kartenspuren. Fester Wert, kein Token.
- Einstiegskarte der Startseite (`.sl-einstieg`): fünf Spuren, Name, Satz, Rate, Wegweiser, Bild. Die Mindesthöhe von 420 und 520 px trägt ein leeres `::before`, weil ein Subgrid keine eigene trägt. Feste Werte, kein Token.
- Reihenseite mit Gruppen (`.sl-rw-karten`, Surface Laptop): Subgrid aus S38 (E-271), siehe „Modellwahl mit Gruppen und Lizenzkarte“.
- Unter 768 Breite einspaltig, jede Karte so hoch wie ihr Inhalt.
- Nur `--sf-*`, keine neuen Tokens, kein Gewicht 700, keine eigene Bewegung.

### Einstiegskarte: die Rate (`.sl-ek-rate`, Startseite und 404, 8490)
Nach der Vorgabe von Claude Design 16303816, Weg A.

- **Textrolle:** Unter 768 Breite steht die Rate in der kleinen Textrolle, `--sf-fs-small` mit `--sf-lh-small` (14 mit Zeilenhöhe 20), dieselbe Rolle wie `.sl-gk-rate` in der Kachel der Geräteübersicht. Ab 768 Breite bleibt sie in 18. 768 ist die einzige Stufe. Farbe, Tabellenziffern und der Abstand nach oben sind in beiden Stufen gleich. Kein neues Token.
- **Trennstelle:** Der Satz (`home.geraete.ab`) steht in zwei `span`. Teil eins reicht vom Anfang bis einschließlich des eingesetzten Betrags, Teil zwei ist der Rest. Jeder Teil bricht in sich nicht um, dazwischen steht ein normales Leerzeichen. Passt der Satz nicht in eine Zeile, steht der Betrag oben und „netto im Monat“ darunter, nie bricht er vor „im Monat“. Muster wie die H1 der Reihenseite.
- **Im HTML** bleibt es derselbe Satz im selben Element, als echter Text der ersten Antwort.
- **Zeilen am Handy:** Mit zwei und mit drei Stellen vor dem Komma stehen alle vier Karten ab 373 Breite in einer Zeile (gemessen in Chromium, bei 375 bleiben mit drei Stellen 2 Luft). Ist es schmaler, der Betrag länger oder die Schrift breiter, gilt der Umbruch nach dem Betrag. Kein Fehlerfall.
- **Nicht betroffen** ist die Karte im Nicht-Surface-Zweig der Startseite, obwohl sie denselben Schlüssel liest.

### Vorteile (`.vlist`, `.vrow`, `[data-screen-label="Vorteile"]`, `screenStartSurface()`, Startseite)
Vier nummerierte Vorteile auf Sand über die volle Breite.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Sand über `::before` mit `width:100cqw`, `z-index:-1`. Zeile Linie oben `--sand-300`, Marker 32 x 2 px `--marker`, Nummer `--ink-subtle`, `h3` 18 px, 600, `p` 14 px `--ink-muted` |
| Hover | Zeiger auf Zeile | Kinder rücken 8 px, Marker bleibt |

Tokens: `--surface-sand`, `--accent-text-sand`, `--sand-300`, `--marker`, `--border-rule`, `--ink-subtle`, `--ink-muted`, `--sf-text-h3`, `--sf-text-small`, `--sf-text-micro`, `--sf-dur-2`, `--sf-ease`. `padding:26px 0`, `gap:20px`, `max-width:44ch` fester Wert, kein Token.

Handy: unter 860 px 1 Spalte.

Desktop: ab 860 px `1fr 1fr`, `column-gap:clamp(32px,5cqw,72px)`.

Bewegung: Hover effect mit Translate, `transform` translateX(8px) an `.vrow>*`, 260 ms, `--sf-ease`, Verzögerung 0 (gemessen). `--d` ist gesetzt und wirkt nicht.

### Kontaktzeile (`.contactline`, `screenStartSurface()`, Startseite)
Satz plus Telefonlink am Ende der Vorteile.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Linie oben `--sand-300`, `padding-top:24px`, Text 14 px `--sf-ink`, `.phone-l` immer sichtbar |

Tokens: `--sand-300`, `--sf-ink`, `--sf-text-small`. `margin-top:clamp(20px,3cqw,32px)`, `min-width:15rem` fester Wert, kein Token.

Handy: `flex-wrap:wrap`.

Desktop: einzeilig.

Bewegung: keine, Telefonlink hier ohne `.ph-r`.

### Können-Akkordeon (`.acc`, `.acc-stage`, `.acc-layer`, `.acc-item`, `.acc-tx`, Klick-Handler `.acc-item`, Startseite)
Vier Fähigkeiten, je eine offen, Film wechselt mit.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | `.acc-item` Linie oben, `padding:20px 0 20px 22px`, `b` 18 px, 600, Strich links 2 px `--sf-border` bei scaleY(.85) |
| Gewählt | `.on`, Standard Index 0 | Strich `--marker`, scaleY(1), Text 14 px in `--sf-ink` offen (gemessen, `.acc-item{color:var(--sf-text-2)}` verliert gegen `.screen button`), Schicht `.acc-layer.on` sichtbar, Video spielt |
| Hover | | im Prototyp nicht gezeichnet |
| Fokus | Tastatur | Ring |
| Reduced Motion | `REDUCE` | Szene plus `.tag` „Videoslot: eigenes Material folgt“ in jeder Schicht (gemessen) |
| Schließen aller | | Nicht vorgesehen, Klick auf die offene Zeile ändert nichts |

Tokens: `--sf-border`, `--marker`, `--sf-ink`, `--sf-text-2`, `--sf-text-h3`, `--sf-text-small`, `--sf-radius`, `--sf-space-6`, `--sf-dur-2`, `--sf-ease`. `.acc-stage` 5:4, Maße fester Wert, kein Token.

Handy: unter 860 px 1 Spalte, `gap:var(--sf-space-6)`, Bühne über der Liste.

Desktop: ab 860 px `1.1fr .9fr`, `align-items:center`, `gap:clamp(40px,5cqw,80px)`.

Bewegung (alle gemessen, Quelle `.acc-item` Klick): Crossfade, `.acc-layer` `opacity`, .55s, `--sf-ease`, Verzögerung 0. Scale, `.acc-layer` `transform` scale(1.015) nach none, .9s, `--sf-ease`, Verzögerung 0. Accordion / Collapse, `.acc-tx` `grid-template-rows`, .45s, `--sf-ease`, Verzögerung 0. Fade in, Text `opacity`, .35s, `--sf-ease`, Verzögerung .1s, dazu `padding-top`, .45s, Verzögerung 0. Scale, Strich `transform` und `background`, 260 ms, `--sf-ease`, Verzögerung 0.

### Mood (`.mood`, `.mood-in`, `screenStartSurface()`, Startseite)
Film mit kurzem Satz, unten links.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | `b.slots.mood` | Video `tastatur.mp4` ohne `.vctl`, spielt bei Sichtbarkeit. `.h1` und `.lead` in `--on-deep`, `.sl-veil` z 2 |
| Reduced Motion | `REDUCE` | Poster |
| Platzhalter | Text | `.platzhalter` „Platzhalter“ in der Subzeile |

Tokens: `--on-deep`, `--sf-text-h1`, `--space-2`, `--space-8`, `--sf-radius`. `min-height:clamp(320px,34cqw,460px)`, `.lead` 18/28 px. Verlauf aus `schleier`, `180deg, 0 % bei 30 %, 85 % bei 100 %`.

Handy: gemessen `min-height:320px`. Bis 760 px Verlauf `180deg, 0 % bei 0 %, 88 % bei 30 %, 96 % bei 100 %`, weil der Titel dort oben liegt. Kontrast Titel 11,71, Text 13,29.

Desktop: gemessen `min-height:460px`.

Bewegung: Loop des Videos.

### Modern Workplace (`.dark`, `.cyc`, `.cyc-step`, `.cyc-ic`, `screenStartSurface()`, Startseite)
Tiefe Fläche mit vier weißen Karten zum Lebenszyklus.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Fläche `--surface-deep`, Text `--on-deep`, `.lead` `--on-deep` (E-302, `DESIGN.md`, Schrift auf dunklem Grund). Karte `--surface`, `padding:var(--space-6)`, `b` 18/26 px `--heading`, `p` 14/20 px `--ink-muted`, Icon 32 px hoch |

Tokens: `--surface-deep`, `--on-deep`, `--on-deep-accent`, `--surface`, `--ink`, `--heading`, `--ink-muted`, `--space-4`, `--space-5`, `--space-6`. 18/26 px, 14/20 px, 32 px, `margin-top:clamp(32px,5cqw,64px)` fester Wert, kein Token.

Handy: unter 820 px 1 Spalte, `gap:var(--space-5)`.

Desktop: ab 820 px 4 Spalten.

Bewegung: keine.

### Community (`.thread`, `.thread-ico`, `screenStartSurface()`, Startseite)
Sonderfall: Community und Zitat auf der Startseite sind Platzhalter ohne Inhalt. Regel: im Shop nur ausspielen, wenn echte Daten vorliegen, sonst Abschnitt ausblenden (E-065).

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Platzhalter | `b.community`, heutiger Stand | `.platzhalter` „Platzhalter“, eckige Klammern in Überschrift, Beiträgen und `.micro` „[Link zur Community]“ |
| Ruhe, Zeile | | Linie oben, `padding:20px 4px`, Icon `--icon`, Titel 16 px, 600 und per Vererbung `--sf-text-2` (gemessen), Metazeile 12 px |
| Hover | Zeiger auf Zeile | Alle Kinder rücken 12 px |
| Fokus | Tastatur | Ring |
| Klick | | Kein Handler |
| Leer, keine Beiträge | | im Prototyp nicht gezeichnet |

Tokens: `--sf-border`, `--icon`, `--sf-text-body`, `--sf-text-micro`, `--sf-text-2`, `--sf-dur-2`, `--sf-ease`. Maße fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: Hover effect mit Translate, `transform` translateX(12px) an `.thread>*`, 260 ms, `--sf-ease`, Verzögerung 0 (gemessen).

### Inspiration (`.insp`, `.icard`, `.icard-media`, `[data-screen-label="Inspiration"]`, `screenStartSurface()`, Startseite)
Drei Redaktionskarten auf Sand.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Bild 3:2, `.kick` in `--accent-text-sand` (gemessen), Titel 18 px, 600, Text 14 px |
| Hover | Zeiger | Titel unterstrichen, Abstand 3 px |
| Fokus | Tastatur | Ring |
| Klick | `data-ziel` | Kein Handler |
| Platzhalter | Motive und Ziele | `.tag` „Redaktionsmotiv, Platzhalter“, `.platzhalter` „Platzhalter: Motive und Link-Ziele“ |

Tokens: `--surface-sand`, `--accent-text-sand`, `--sf-radius`, `--sf-text-h3`, `--sf-text-small`, `--sf-text-2`. `gap:clamp(14px,2cqw,22px)` fester Wert, kein Token.

Handy: unter 760 px 1 Spalte.

Desktop: ab 760 px 3 Spalten.

Bewegung: keine, Unterstreichung springt. `--d` ist gesetzt und wirkt nicht.

### Zitat (`.sl-zitat`, `screenStartSurface()`, Startseite)
Sonderfall: Community und Zitat auf der Startseite sind Platzhalter ohne Inhalt. Regel: im Shop nur ausspielen, wenn echte Daten vorliegen, sonst Abschnitt ausblenden (E-065).

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Platzhalter | `b.stories[0]`, heutiger Stand | `.h1` mit Text in eckigen Klammern, `.small` mit Angaben in eckigen Klammern, `.platzhalter` „Platzhalter“ |
| Leer | | im Prototyp nicht gezeichnet |

Tokens: `--sf-text-h1`, `--sf-text-small`, `--sf-text-2`. `max-width:760px` fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

## Geräte

Reihenfolge in `screenGeraete()`: Kopf, Seitenkopf, Punktnavigation und drei Blätter, Vergleich, Use-Case-Kachel `.uc.slim`, Service, Refurbished-Band, Band Versprechen, Fuß.

### Seitenkopf Geräte (`.sheets`, `screenGeraete()`, Geräte)
Einleitung über den Blättern.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | `.lbl`, `h1.display` mit Inline `font-size:var(--sf-text-h1)`, `.lead` |
| Scroll Snap | `.sheets{scroll-snap-type:y proximity}`, `.leaf{scroll-snap-align:start}` | Keine Wirkung: `.sheets` scrollt nicht, `.screen` hat keinen Snap (gemessen) |

Tokens: `--sf-text-h1`. `padding:clamp(32px,5cqw,64px) 0 8px` fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: Enter mit Translate, `revUp` über `data-rev` an der `h1`, `transform`, .7s, `--sf-ease`, Verzögerung 0 (gemessen).

### Geräteblatt (`.leaf`, `.leaf-facts`, `.leaf-fact`, `screenGeraete()`, Geräte)
Ein Blatt je Gerätereihe mit Bild, Fakten und Knopf.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | `data-leaf` | Linie oben, Bild im `.dev-field`, `.lbl` „0n, Claim“, Faktenzeilen 14 px, Rate inline in `--sf-accent-strong` |
| Knopf | Index 0 `.btn.primary`, sonst `.btn.ghost` | „Konfigurieren“, `data-fam` |
| Platzhalter | `pimg()` Ansicht `three-quarter` | `.tag` unten links |

Tokens: `--sf-border`, `--sf-space-5`, `--sf-space-6`, `--sf-text-h1`, `--sf-text-small`, `--sf-text-2`, `--sf-accent-strong`. `min-height:clamp(560px,74cqw,760px)`, `padding:clamp(40px,6cqw,72px) 0` fester Wert, kein Token.

Handy: unter 840 px 1 Spalte, gemessen `min-height:560px`.

Desktop: ab 840 px `1.06fr .94fr`, `gap:clamp(36px,6cqw,90px)`, gemessen `min-height:760px`.

Bewegung: keine, `--d` ist gesetzt und wirkt nicht. Die Hover-Regel für das Bild hängt an `.dev:hover`, hier nicht aktiv.

### Punktnavigation (`.dots`, `pass()`, `data-dot`, Geräte)
Zeigt und wählt das sichtbare Blatt.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | 9 x 9 px, `--radius-s`, Rand `--sf-border-strong` |
| Gewählt | `pass()` beim Scrollen, Oberkante über Schirmmitte | `--sf-ink`, `scale(1.3)` |
| Hover | | im Prototyp nicht gezeichnet |
| Fokus | Tastatur | Ring |
| Klick | `data-dot` | `scrollTo` auf das Blatt minus 60 px |
| Trefferfläche | `::after`, `inset:-18px` bei 19 px Raster | Die Flächen überlappen, der spätere Punkt liegt oben. Klick auf die Mitte von Punkt 2 trifft Punkt 3 (gemessen) |

Tokens: `--radius-s`, `--sf-border-strong`, `--sf-ink`, `--sf-dur-1`, `--sf-ease`. Maße fester Wert, kein Token.

Handy: unter 840 px `display:none`.

Desktop: ab 840 px `display:flex`, `position:sticky`, `top:50%`, `float:right`, `gap:10px`.

Bewegung: Scale, `transform` und `background`, 150 ms, `--sf-ease`, Verzögerung 0. Scrollen: Translate, Näherung, natives `behavior:"smooth"`, Dauer und Kurve vom Browser.

### Vergleich (`.cmpwrap`, `.cmp`, `.cmp-c`, `.hd`, `.rate`, `screenGeraete()`, Geräte)
Drei Geräte nebeneinander in vier Zeilen.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Kopfzelle 18/26 px, 600, `--heading`, unten 2 px `--line-strong`. Zelle 14 px, `padding:16px 14px`, Linie oben. `.lbl` 14/20 px, 400 |
| Rate | `.rate` | `--sf-accent-strong`, 400, tabellarisch |
| Überlauf | Schirm schmaler als `.cmp` | `.cmpwrap` scrollt horizontal, schmale Scrollleiste |

Tokens: `--heading`, `--line-strong`, `--border-rule`, `--sf-border`, `--sf-accent-strong`, `--sf-text-small`, `--ink-muted`. Spalten `minmax(96px,150px) repeat(3,minmax(130px,1fr))`, `min-width:600px` fester Wert, kein Token.

Handy: gemessen 4 Spalten je 150 px, 600 px breit, scrollbar.

Desktop: gemessen 150 px plus 3 x 337 px.

Bewegung: keine.

### Vergleichstabellen (`table.sl-cmp`, E-297 und E-299, T1 bis T8)
Regel für jede Vergleichstabelle des Shops. Grundlage ist die Design-Vorgabe G8, Abschnitt 3 (16237925 an 8357), umgesetzt mit 8360. Der Block „Vergleich“ darüber beschreibt den Prototyp, wo beide sich unterscheiden, gilt diese Regel.

| Nr | Regel |
|---|---|
| T1 | Alle Wertspalten gleich breit (`table-layout: fixed`). Die Spalte der Merkmale ist ab 1024 Breite 160 breit, darunter 120 und dort ohne Innenabstand rechts (E-299) |
| T2 | Im Kopf der Name in 18/24 mit Gewicht 600, darunter in eigener Zeile die Plattform in 14/20, Gewicht 400, `--ink-muted`. Gilt für jede Tabelle, nicht nur ab vier Modellen |
| T3 | Kopfzellen unten bündig auf der Linie von 2 px `--sf-ink`. Plattform und Linie liegen in allen Spalten auf einer Höhe, auch wenn ein Name umbricht |
| T4 | Der Link im Kopf wird nicht in 44 Höhe zentriert, die Trefferfläche bleibt über den Innenabstand mindestens 44. Kein Unterstrich |
| T5 | Jede Zeile oben bündig, alle Zellen 14/20 mit Innenabstand 16. Fußnotenziffern ändern die Zeilenhöhe nicht |
| T6 | Mehrzeilige Namen und Werte brechen ausgeglichen um (`text-wrap: balance`). Ausnahme: Zellen mit mehreren Angaben, siehe unten |
| T7 | Die Aktion ist `.btn.primary`, links bündig mit den Werten, alle Knöpfe auf einer Linie. Die Zeile hat oben die übliche Linie, Innenabstand oben 16, unten 0. „Konfigurieren“ bleibt ein `a` mit `href` |
| T8 | Passt eine Tabelle nicht in ihren Rahmen, wird sie gewischt, bei jeder Breite mit fester Merkmalspalte auf `--sf-surface`. Wertspalten sind mindestens 160 breit, ab vier Wertspalten und ab 768 Breite je 176. Fünf Modelle stehen damit ab 1120 Breite nebeneinander, vier ab 888 (E-299, ändert für 1120 bis 1279 die frühere Grenze von 1280) |

| Wo | Gilt |
|---|---|
| Reihenseiten, Geräteübersicht, Modellseiten bei „… im Vergleich“ | T1 bis T8. Auf der Modellseite bleibt die Spalte des gezeigten Modells ohne Link |
| Abschnitt Prozessoren auf der Modellseite | T1 bis T8, ohne Zeile mit Knöpfen |
| `/de/geraete/vergleich` | nur T2 und T3 |
| Erweiterte Garantie, „Die Stufen im Vergleich“ | T1, T3, T5 und T6. T2, T4, T7 und T8 nicht, siehe unten |
| Datenblatt `table.sl-dbl` | unverändert, die Regel gilt dort nicht |

**Zellen mit mehreren Angaben**, Ausnahme zu T6 (Design-Abnahme 16243548 an 8369, N4, Bug 8373). Gilt in jeder `table.sl-cmp`, nur für Zellen mit mehreren Angaben:

- Je Angabe ein Block: `dl`, je Angabe ein `div` mit `dt` und `dd`. Zwischen den Blöcken 8 Abstand.
- Die Beschriftung bis zum Doppelpunkt steht in `--ink-muted`, Gewicht 400.
- Der Wert steht in Textfarbe. Der Wert bleibt zusammen, solange er in die Spalte passt. Ist er breiter als die Spalte, bricht er normal um, statt in die Nachbarzelle zu laufen (Design-FREIGABE 16243694 an 8369, Abweichung 1).
- Passen Beschriftung und Wert in eine Zeile, bleibt es eine Zeile. Sonst rückt der Wert als Ganzes in die nächste.
- Angaben ohne Doppelpunkt haben keine graue Beschriftung und brechen normal um.
- In diesen Zellen `text-wrap: wrap` statt `balance`. Das muss auch am `dd` greifen, weil `shop-basis.css` dort `pretty` setzt.
- T3 und T5 bleiben unverändert.

**Erweiterte Garantie** (Design-Abnahme 16239696 an 8357, N1):

- Die Tabelle wird nie gewischt.
- Ab 1120 Breite `table-layout: fixed`, Breite 100 %, keine Mindestbreite, Merkmalspalte 160.
- Unter 1120 Breite steht statt der Tabelle die gestapelte Form `.pk-vgl-gestapelt`. Der Umbruch von `.pk-vgl-tabelle` liegt bei 1120.
- Die Kopfzellen haben rechts 8 statt 16 Innenabstand, damit lange Stufennamen bei 1120 Platz haben.

Tokens: `--sf-ink`, `--ink-muted`, `--sf-surface`, `--space-2` (8 zwischen den Angaben). 120, 160, 176 und die Schriftmaße fester Wert, kein Token.

Bewegung: keine.

### Service (`.split`, `.split-media`, `screenGeraete()`, Geräte)
Bild und Text nebeneinander.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Bild 4:3, `.lbl`, `.h1`, `.lead`, `.lnk` „Gerät konfigurieren“ |
| Platzhalter | `slotArt()` | `.scene.sc-team` plus `.tag` „Kampagnenmotiv, Platzhalter, Slot leer“ |

Tokens: `--sf-radius`, `--sf-space-6`. `gap:clamp(40px,6cqw,88px)` fester Wert, kein Token.

Handy: unter 860 px 1 Spalte.

Desktop: ab 860 px `1fr 1fr`.

Bewegung: keine, `--d` ist gesetzt und wirkt nicht.

## Konfigurator

Reihenfolge in `screenKonfig()`: Kopf, Rücklink, Familienschalter, Bühne, Größe, Farbe, Leistung, Laufzeit, Menge, Inklusivliste mit Hinweis geprüfte Geräte, Ratenband, Band Versprechen, Fuß. Zustand liegt in den `data-*` von `.cfg`, `recompute()` schreibt Texte und Klassen.

### Familienschalter (`.famswitch`, `.ink`, `syncInk()`, `screenKonfig()`, Konfigurator)
Wechselt zwischen den drei Gerätereihen.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | 16 px, 600, `--sf-text-2`, `padding:16px 0 18px`, `gap:26px`, Linie unten |
| Gewählt | `.on` | `--sf-ink`, Tinte 2 px `--sf-ink` |
| Hover | | im Prototyp nicht gezeichnet |
| Fokus | Tastatur | Ring |
| Überlauf | Schmaler Schirm | `overflow-x:auto`, Scrollleiste aus |
| Vorbelegt | `state.presetSize` aus Use Case oder Rückrichtung | Größe vorgewählt |

Tokens: `--sf-text-body`, `--sf-text-2`, `--sf-ink`, `--sf-border`, `--sf-space-5`, `--sf-dur-1`, `--sf-dur-3`, `--sf-ease`. Maße fester Wert, kein Token.

Handy: gleich, scrollt bei Bedarf.

Desktop: gleich.

Bewegung: Layout animation, `.ink` `transform`, 550 ms, `--sf-ease`, Verzögerung 0. Klick schreibt die Seite neu (`render()`), die Tinte läuft daher bei jedem Rendern von links ein, die Breite springt (gemessen).

### Größe (`.rail`, `.rail-item`, `recompute()`, `screenKonfig()`, Konfigurator)
Größenwahl mit Preisdelta. **Für den Shop abgelöst durch „Größe als Wahlfeld“ (E-297), siehe unten.** Dieser Block beschreibt nur noch den Prototyp.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | `b` `clamp(1.1rem,1.6cqw,1.375rem)`, 600, `--sf-text-2`. Unterzeile `.s` und Delta `.d` 12 px in `--sf-ink` (gemessen): `.rail-item{color:var(--sf-text-2)}` verliert gegen `.screen button` |
| Gewählt | `.on`, `data-opt="size"` | `b` `--sf-ink`, `.d` 600 „gewählt“, Tinte darunter |
| Delta | `dfmt()` | „plus 10,00 €“, „minus ...“, „inklusive“ |
| Größe in dieser Stufe nicht lieferbar | `f.rates[size][tier]` leer | Statt Delta „in dieser Stufe nicht lieferbar“, die Größe bleibt wählbar, die Stufe springt auf die nächste lieferbare |
| Hover | | im Prototyp nicht gezeichnet |
| Fokus | Tastatur | Ring |
| Eine Größe | `f.sizes.length` ist 1 | Keine Leiste, `.small` „Dieses Gerät gibt es in einer Größe.“, `.now` fest |
| „Empfohlen“ | `s.sub` in `.s`, kuratiert | Text, nur aus Kurationsdaten (E-065) |

Tokens: `--sf-text-2`, `--sf-ink`, `--sf-text-micro`, `--sf-border`, `--sf-dur-1`, `--sf-dur-3`, `--sf-ease`. `gap:clamp(16px,3cqw,40px)` fester Wert, kein Token.

Handy: gemessen `gap:16px`.

Desktop: gemessen `gap:40px`.

Bewegung (gemessen): Layout animation, `.ink` `transform` und `width`, 550 ms, `--sf-ease`, Verzögerung 0. Beim Laden läuft nur `transform` von links ein. Interpolation / Tween, `b` `color`, 150 ms, `--sf-ease`, Verzögerung 0.

### Größe als Wahlfeld (`.kfg-groesse`, E-297, Konfigurator)
Je Größe ein Feld mit Rahmen, die Felder nebeneinander. Grundlage ist die Design-Vorgabe G8, Abschnitt 1 (16237925 an 8357), umgesetzt mit 8358. Kein neuer Baustein: Gewählt sieht es aus wie das Feld der Ausführung auf derselben Seite. Die Leiste `.rail` braucht die Größe nicht mehr.

| Teil | Angabe |
|---|---|
| Raster | `repeat(auto-fit, minmax(140px, 1fr))`, Lücke 12 (`--space-3`) |
| Feld | Rand 1 px `--sf-border-strong`, Ecke `--sf-radius-btn`, Fläche `--sf-surface`, Innenabstand 16 |
| Wert | 24/32, Gewicht 300, `--sf-ink` |
| Zeile mit der Rate | 12/16, `--ink-muted`, Tabellenziffern, 4 unter dem Wert |
| Höhe | ergibt sich, 86 am Entwurf. Kein fester Wert |

| Zustand | Aussehen |
|---|---|
| Ruhe | wie oben |
| Zeiger darauf | Rand `--sf-ink` |
| Gewählt | wie `.kfg-karte.kfg-gewaehlt`: Fläche `--chip-cool`, links 2 px `--surface-deep`, Rand der drei anderen Seiten dunkel in `--sf-ink` (Design-Abnahme 16239696 an 8357, Frage b). Wert in Gewicht 600, Zeile in `--on-chip-cool`. Der Inhalt springt nicht, Innenabstand links 15 statt 16 |
| Fokus | `--focus-ring` |
| Nicht lieferbar | `aria-disabled="true"`, Deckkraft 0,4 |
| Nichts gewählt | alle Felder in Ruhe, der Rahmen zeigt die Wählbarkeit |
| Eine Größe | keine Wahl, wie bisher |

Verhalten bleibt (`contracts/VARIANTEN.md`): `role="radiogroup"` und `role="radio"` mit `aria-checked`, Pfeiltasten, ein zweiter Klick wählt ab. Rechts im Kopf der Gruppe steht die Wahl.

Breiten: ab 375 zwei nebeneinander, bei 320 untereinander, ab drei Größen Umbruch, kein Feld schmaler als 140.

Tokens: `--space-3`, `--sf-border-strong`, `--sf-radius-btn`, `--sf-surface`, `--sf-ink`, `--ink-muted`, `--chip-cool`, `--surface-deep`, `--on-chip-cool`, `--focus-ring`, `--sf-dur-instant`, `--sf-ease-out`. 140 fester Wert, kein Token.

Bewegung: Fläche und Rand wechseln in `--sf-dur-instant` mit `--sf-ease-out`.

### Prozessor, Zeile in der Wahl und Verweis (`.opt`, E-297, Konfigurator)
Grundlage ist die Design-Vorgabe G8, Abschnitt 4, Entwurf A und B (8361). Die Werte kommen aus `prozessoren` in `modelle.json` (`contracts/MODELLE.md`), nie aus Code oder Texten.

- **Zeile (A):** in jeder Option der Gruppe „Prozessor“ eine Zeile zwischen Name und vorhandenem Satz (`prozessorZeilen`, `contracts/MODELLE.md`) mit Kernen und höchstem Takt, 12/16 (`--sf-fs-micro`), `--sf-ink`, Tabellenziffern, 2 Abstand nach oben. Der Satz darunter bleibt in `--ink-subtle`.
- **Fehlt ein Wert** (Kerne oder Takt), entfällt die Zeile für diesen Prozessor. Nichts wird geschätzt.
- **Verweis (B):** „Prozessoren vergleichen“ steht am Ende der Gruppe, nicht im Kopf: nach der letzten Zeile, links bündig mit der Gruppe, 16 Abstand, als `.lnk.small` in der Farbe der anderen Verweise, zum Abschnitt „Prozessoren“ der Modellseite (R3, Design-Abnahme 16239696 an 8357, N3). Der Kopf bleibt wie in jeder Gruppe: links „Prozessor“, rechts die Wahl, eine Zeile. Wortlaut von CC-Marketing. Ohne Abschnitt kein Verweis.

### Abschnitt „Prozessoren“ (E-297, Modellseite)
Entwurf B aus Blatt 4, auf allen Modellseiten mit belegten Werten, von Sascha zusätzlich zu A gewählt (8361).

**Modell ohne belegte Werte** (ANTWORT 16238129 an 8364, nach E-297 „was nicht belegt ist, bleibt weg“): Hat kein angebotener Prozessor des Modells einen Wert für eine der fünf Wertzeilen (Kerne bis Arbeitsspeicher bis, „Passt für“ zählt nicht), oder fehlt `prozessoren`, entfallen dort der Abschnitt, sein Eintrag in der Kapitelleiste und der Verweis im Konfigurator. Eine Tabelle nur mit Namen gibt es nicht.

| Von oben | Festlegung |
|---|---|
| Platz | zwischen „Technische Daten“ und „… im Vergleich“ |
| Überschrift | `h2` in `.h1` |
| Satz | `.lead` |
| Tabelle | `table.sl-cmp` nach T1 bis T8, die angebotenen Prozessoren des Modells als Spalten (E-298, `contracts/MODELLE.md`), keine Zeile mit Knöpfen. Passt sie nicht in ihren Rahmen, wird sie gewischt (T8) |
| Zeilen | Kerne, Threads, Takt bis, NPU, Arbeitsspeicher bis, nur aus belegten Herstellerangaben. Darunter als letzte Zeile „Passt für“ (E-298) mit dem Text je Prozessor aus `passtFuer` (`contracts/MODELLE.md`) |
| Erklärungen | bis zu drei kurze als `dl`, nur zu Zeilen, die in der Tabelle stehen (Design-Abnahme 16239696 an 8357, N5): Titel 18/24 mit Gewicht 600, Text 14/20 in `--ink-muted`, ab 1024 drei Spalten mit `--sf-gap-split` |

- Prozessoren, die das Modell im Shop nicht anbietet, erscheinen nicht, auch wenn sie im Datenblatt stehen. Einleitungssätze nennen keine anderen Prozessoren (E-298).
- Eine Zeile ohne Wert bei allen Prozessoren entfällt. Fehlt der Wert nur bei einzelnen, steht dort nichts ohne Beleg, wie beim Vergleich der Modelle (E-244).
- „Arbeitsspeicher bis“ meint, was das Surface-Modell anbietet (`ram_bis_gb`).
- Der Abschnitt ist ein Sprungziel mit Eintrag in der Kapitelleiste, zwischen „Technische Daten“ und „Vergleich“.
- Überschrift, Eintrag, Satz, Erklärungen, die Beschriftung „Passt für“ und die Texte der Zeile kommen von CC-Marketing, aus `content/` des Shops. Alle Texte und Werte stehen im ersten HTML (E-223), der neue Inhalt geht durch SEO16.

### Farbe (`.swrow`, `.sw`, `recompute()`, `screenKonfig()`, Konfigurator)
Farbfelder aus dem Bildfeed.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | 40 x 40 px, `--radius-s`, Rand 1 px `--control-border`, Fläche `var(--c)` aus den Daten |
| Hover | Zeiger | `scale(1.06)` |
| Gewählt | `.on` | `::after`, Rahmen 1.5 px `--sf-ink`, `inset:-6px`, `--radius-s` |
| Fokus | Tastatur | Kein sichtbarer Fokus, siehe Fokusring (gemessen) |
| Leer | `imgModel()` liefert nichts, `OFFLINE` | `.small` „Ausführungen werden geladen, sobald Artikel im Feed geführt werden.“ |
| Hinweis | Immer bei Farben | `.small` „inklusive“, `.micro` „Weitere Ausführungen erscheinen hier, sobald sie im Feed geführt werden.“ |

Tokens: `--radius-s`, `--control-border`, `--border-hair`, `--sf-ink`, `--sf-dur-2`, `--sf-ease`. Hexwerte `#C9CCD1`, `#26262A` aus den Daten, 40 px, 1.5 px fester Wert, kein Token.

Handy: gleich, `flex-wrap:wrap`, `gap:14px`.

Desktop: gleich.

Bewegung (gemessen): Hover effect mit Scale, `.sw` `transform`, 260 ms, `--sf-ease`, Verzögerung 0. Scale in, `::after` `opacity` und `transform` scale(.86) nach scale(1), 260 ms, `--sf-ease`, Verzögerung 0.

### Leistung (`.tierrow`, `.shelf-tx`, `.shelf-rate`, `recompute()`, `data-tierlist`, Konfigurator)
Radiogruppe der Stufen mit Mehrwert-Satz, Spezifikation und Delta.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Linie oben, `padding:15px 2px`, `.chk` leer, Titel 14 px, 600, Text und `.micro` 12 px, Delta 14 px `--sf-text-2`, „plus x € im Monat“ |
| Gewählt | `.on`, `aria-checked` | `.chk` `--sf-ink`, Delta `--sf-ink`, 600, Text „gewählt“ |
| Vorauswahl | `KUR.empfohlene_stufe`, sonst `f.def.tier` | Gewählt beim Laden |
| Nicht lieferbar | `.aus`, `disabled`, Rate fehlt in dieser Größe | Text `--sf-text-2`, `.chk` 40 % Deckkraft, `cursor:not-allowed`, statt Delta „in dieser Größe nicht lieferbar“, kein Preis |
| „Empfohlen“ | `KUR.empfohlene_stufe`, sonst `t.empfohlen` | `.bst-etikett`, nur aus Kurationsdaten (E-065) |
| Hover | | im Prototyp nicht gezeichnet |
| Fokus | Tastatur | Ring (gemessen) |

Tokens: `--sf-border`, `--sf-ink`, `--sf-text-small`, `--sf-text-micro`, `--sf-text-2`. Maße fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: Liste wird bei jedem `recompute()` neu geschrieben, keine Transition läuft (gemessen).

### Laufzeit-Regler (`.trk`, `.trk-in`, `.trk-line`, `.trk-fill`, `.stop`, `.stop-lbl`, `trackHTML()`, `setTrack()`, `nearestStop()`, Konfigurator)
Regler mit festen Stufen, zieh- und per Pfeiltaste bedienbar. Es gibt nur Leasing, keine Vertragsart zur Wahl (E-099).

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Linie 2 px `--sf-border`, Füllung 2 px `--sf-ink`, Stop 16 x 16 px, `--radius-s`, Rand 2 px `--control-border`, Fläche `--sf-surface`, Beschriftung 12 px |
| Hover | Zeiger auf Stop | Rand `--sf-ink` |
| Gewählt | `.on` | `--ink`, `scale(1.15)`, kein Halo, Beschriftung `--sf-ink` (gemessen) |
| Ziehen | `pointerdown` auf `.trk` | Nächster Stop rastet, `recompute(host,false)`, beim Loslassen `recompute(host,true)` |
| Tastatur | Pfeil links, rechts auf `.stop` | Wechsel plus `focus()`, Fokus unsichtbar an `.stop.on`, siehe Fokusring |
| Stufen | `TERMS` | 24, 36, 48 Monate, Voreinstellung 48. Die beworbene ab-Rate ist die 48-Monats-Rate. Die Pipeline liefert auch 60 und 72, der Shop blendet sie aus |
| Überschrift | `.now` | „Laufzeit 48 Monate“, im Shop `config.termNow` mit „Laufzeit {term} Monate“ (E-240, M11) |
| Satz darunter | `[data-saving]` | „Bei n Monaten zahlen Sie x € weniger im Monat.“ oder „Längste Laufzeit, x € günstiger als bei n Monaten.“ |
| Rand | `.first`, `.last` | Beschriftung links- und rechtsbündig |

Raten: Nur aus `products.json`, Feld `rates.leasing`, je Größe, Stufe und Laufzeit. Der Prototyp hält dieselben Werte als Tabelle `f.rates`, Stand HubSpot 06.11.2026.

Tokens: `--sf-border`, `--sf-ink`, `--ink`, `--control-border`, `--sf-surface`, `--radius-s`, `--radius-none`, `--sf-text-micro`, `--sf-text-2`, `--sf-dur-2`, `--sf-dur-3`, `--sf-ease`. `.trk` `height:74px`, Stop 16 px fester Wert, kein Token. Trefferfläche `::after`, `inset:-14px`.

Handy: gleich, `touch-action:pan-y`.

Desktop: gleich.

Bewegung (gemessen): Layout animation, `.trk-fill` `width`, 550 ms, `--sf-ease`, Verzögerung 0. Scale, `.stop` `transform`, `background`, `border-color`, 260 ms, `--sf-ease`, Verzögerung 0. Interpolation / Tween, `.stop-lbl b` `color`, 260 ms. Drag ohne Momentum.

### Hinweis geprüfte Geräte (`.amz`, `.in`, `recompute()`, `refMatch()`, Konfigurator)
Zeile unter der Inklusivliste, nur bei Bestand gleicher Reihe und Größenklasse.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Sichtbar | `refMatch()` findet Typ | „Auch als geprüftes Gerät ab x € im Monat, sofort verfügbar“, `.platzhalter`, `.lnk-ink` „Ansehen“ mit `data-rt` |
| Ohne Treffer | Kein Typ, etwa Schalter „alles vergriffen“ | `.off`, Höhe 0, Inhalt nach 280 ms geleert |

Tokens: `--sf-text-small`, `--sf-text-2`, `--sf-ink`, `--sf-dur-2`, `--sf-ease`. `margin-top:18px` fester Wert, kein Token.

Handy: `flex-wrap:wrap`.

Desktop: gleich.

Bewegung: Accordion / Collapse, `grid-template-rows`, 260 ms, `--sf-ease`, Verzögerung 0.

## Ausstattung

Reihenfolge in `screenAusstattung()`: Kopf, Rücklink, Seitenkopf, Auswahlzeile, Komplett ausstatten, Kategorien, Summenleiste, Unterleiste, Band Versprechen, Fuß. Daten kommen aus dem Block `platzhalter-bausteine`, nichts ist vorausgewählt. Der Kontext ist `ausContext()`, Welt `neu` oder `refurb`.

### Seitenkopf Ausstattung (`.aus`, `screenAusstattung()`, Ausstattung)
Zweispalter aus Karten und Summenleiste, darüber Einleitung.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | `.lbl` „Ausstattung“, `.platzhalter` „Platzhalter-Bausteine“, `.h1`, `.lead`, Rücklink auf `konfigurator` oder `refprod` |

Tokens: `--sf-space-4`, `--sf-space-5`. `padding-bottom:clamp(32px,5cqw,56px)` fester Wert, kein Token.

Handy: unter 900 px 1 Spalte. Gemessen bei 372 px wird die Spalte 365 px breit statt 332 px, weil `.bst` 327 px Mindestinhalt hat, rechts werden 13 px durch `overflow-x:hidden` abgeschnitten.

Desktop: ab 900 px `1fr minmax(320px,384px)`, `gap:clamp(28px,4cqw,72px)` (gemessen 720 px und 384 px).

Bewegung: Enter mit Translate, `revUp` über `data-rev` am Kopfblock, `transform`, .7s, `--sf-ease`, Verzögerung 0.

### Auswahlzeile (`.stufe1`, `screenAusstattung()`, Ausstattung)
Zeigt das gewählte Gerät mit Link zum Ändern.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Neugerät | `ctx.welt` „neu“ | Rahmen 1 px `--sf-border`, `padding:14px 18px`, 14 px, `.lnk` „Ändern“ |
| Geprüftes Gerät | `ctx.welt` „refurb“ | Dazu `.cond` „Mindestlaufzeit 12 Monate ...“ ohne Linie oben |
| Mit Menge | Menge größer 1 | „, Menge n“ |

Tokens: `--sf-border`, `--sf-radius-sm`, `--sf-text-small`. Maße fester Wert, kein Token.

Handy: `flex-wrap:wrap`.

Desktop: gleich.

Bewegung: keine.

### Komplett ausstatten (`.komplett`, `komplettHTML()`, `bstKomplett()`, Ausstattung)
Wählt mit einem Klick alle empfohlenen Bausteine.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | Mindestens ein Empfohlener wählbar und nicht gewählt | `--surface-sand`, `padding:14px 18px`, `.small`, `.btn.ghost` mit Inline `padding:12px 22px` (gemessen) |
| Alles gewählt | Nichts mehr hinzuzufügen | Block entfällt |
| Nach Klick | `data-komplett` | `.bst-note` „Hinzugekommen: ...“, darunter Karten neu |

Tokens: `--surface-sand`, `--sf-radius-sm`. Maße fester Wert, kein Token.

Handy: `flex-wrap:wrap`.

Desktop: gleich.

Bewegung: keine eigene, Karten siehe Bausteinzeile.

### Kategorie (`.bkats`, `.bkat`, `.bkat-h`, `bkatsHTML()`, `bstKatItems()`, Ausstattung)
Karte je Kategorie in der Reihenfolge `KUR.reihenfolge`.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Rahmen 1 px `--sf-border`, `padding:18px 18px 8px` (gemessen), `.lbl` plus `.platzhalter` „Platzhalter“, `.micro` „je Nutzer, monatlich“ oder „je Gerät, in der Rate“ |
| Leere Kategorie | Kein Baustein sichtbar | Keine Karte |
| Gar keine Karte | Alle ausgeblendet | `.small` „Für diese Auswahl gibt es derzeit keine Bausteine. Sie können direkt fortfahren.“ |
| Sortierung | `bstEmpList()` | Empfohlene zuerst |

Tokens: `--sf-border`, `--sf-radius`. Maße fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Bausteinzeile (`.bst`, `.bst-main`, `.bst-tx`, `.nutz`, `.neben`, `.bst-delta`, `bstRowHTML()`, `bstState()`, `bstSelect()`, Ausstattung)
Ein Schalter je Baustein mit Nutzen und Monatsdelta.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | `bstState` „ok“ | Rand 1 px `--sf-border`, `.chk` leer, Titel 14 px, 600, `.nutz` 14 px, `.neben` 12 px, Delta 14 px `--sf-text-2`, „plus x € im Monat“ |
| Empfohlen, nicht gewählt | `.emp` | Rand `--sf-border-strong`, `.bst-etikett` „Empfohlen“ |
| Gewählt | `.on`, `role="switch"`, `aria-checked` | Rand `--sf-accent-strong`, `outline` 1 px `--accent-text`, Versatz -2 px, ohne Schatten, `.chk` `--sf-accent-strong`, Delta `--sf-ink`, 600 |
| Gewählt, Menge größer 1 | `state.bstSel` | Dazu `.micro` „n × x €“ |
| Gesperrt | `bstState` „bedingt“, `.locked` | `--sf-surface-2`, `.bst-main` `disabled`, `cursor:default`, Hinweis `.bst-cond` |
| Ausgeblendet | `bstState` „hidden“ | Nicht gerendert |
| Hover | | im Prototyp nicht gezeichnet |
| Fokus | Tastatur auf `.bst-main` | Ring |
| Platzhalter | Schalter Bausteine „alles verfügbar“ | Standard |
| Platzhalter | Schalter „Copilot bedingt“ | Copilot gesperrt, in Welt neu |
| Platzhalter | Schalter „Dock ohne Preis“ | Dock ausgeblendet |
| Platzhalter | Schalter „Zubehör geprüfte Geräte nicht verfügbar“ | Kategorie Zubehör in Welt refurb ausgeblendet |
| Abhängigkeiten | `benoetigt`, `benoetigt_oder`, `schliesst_aus` | Automatisch mit- oder abgewählt, Rückmeldung über `.bst-note` |

Tokens: `--sf-border`, `--sf-border-strong`, `--sf-accent-strong`, `--accent-text`, `--border-hair`, `--sf-surface-2`, `--sf-ink`, `--sf-text-small`, `--sf-text-micro`, `--sf-text-2`, `--sf-radius-sm`, `--sf-dur-1`, `--sf-ease`. Maße fester Wert, kein Token.

Handy: Delta rechts mit `white-space:nowrap`, siehe Seitenkopf zur Mindestbreite.

Desktop: gleich.

Bewegung: Pop in, siehe Haken. `transition` auf `border-color`, `box-shadow` 150 ms ist definiert, läuft nicht, weil `updateAus()` die Karten neu schreibt (gemessen). Tabular numbers am Delta.

### Bedingungszeile (`.bst-cond`, `bstRowHTML()`, Ausstattung)
Text unter einer Zeile, wenn eine Voraussetzung gilt.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Gesperrt | `bstState` „bedingt“ | „verfügbar ab Stufe“, `.lnk-ink` „Stufe wechseln“, führt in den Konfigurator |
| Voraussetzung | Nicht gewählt, `x.hinweis_voraus` | Text aus den Daten |

Tokens: `--sf-text-micro`, `--sf-text-2`. `padding:0 16px 12px 54px` fester Wert, kein Token.

Handy: `flex-wrap:wrap`.

Desktop: gleich.

Bewegung: keine.

### Bausteinmenge (`.bst-qty`, `bstRowHTML()`, `data-bq`, Ausstattung)
Mengenzeile unter gewählten, mengenfähigen Bausteinen.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Sichtbar | `.on` und `x.mengenfaehig` | `.qty` 30 x 30 px, Text „Menge, Startwert folgt der Gerätemenge“ |
| Ausgeblendet | Nicht gewählt oder nicht mengenfähig | Nicht gerendert |
| Minimum | Menge 1 | Minus bleibt aktiv, Wert bleibt 1 |

Tokens: `--sf-text-micro`, `--sf-text-2`, `--sf-text-small`. `padding:0 16px 12px 54px` fester Wert, kein Token.

Handy: `flex-wrap:wrap`.

Desktop: gleich.

Bewegung: siehe Menge.

### Hinweiszeile (`.bst-note`, `bkatsHTML()`, `komplettHTML()`, `bstSelect()`, Ausstattung)
Sagt nach einem Klick, was automatisch mitgewählt oder abgewählt wurde.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Sichtbar | `state.bstNotes`, `role="status"` | `--info-surface`, `--info`, 14/20 px, `padding:var(--space-3) var(--space-4)`, eckig |
| Leer | Mengenänderung oder Schalter Bausteine | `state.bstNotes` leer, keine Zeile |

Tokens: `--info-surface`, `--info`, `--radius-none`, `--space-3`, `--space-4`. 14/20 px fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Weitere Optionen (`.exp`, `.exp-h`, `.exp-b`, `.ch`, `bkatsHTML()`, `data-bstexp`, Ausstattung)
Klappt Bausteine ab dem vierten in einer Kategorie auf.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Geschlossen | Mehr als 3 Bausteine | „Weitere Optionen (n)“, 14 px, 600, Pfeil `--sf-text-2` |
| Offen | `.on`, `state.bstOpen` | Pfeil 90 Grad, Inhalt sichtbar |
| Fokus | Tastatur | Ring |
| Platzhalter | Daten haben höchstens 3 je Kategorie | Wird mit den heutigen Daten nicht gerendert |

Tokens: `--sf-border`, `--sf-text-small`, `--sf-ink`, `--sf-text-2`, `--sf-space-5`, `--sf-dur-2`, `--sf-ease`. `padding:18px 0` fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: Accordion / Collapse, `grid-template-rows`, 260 ms, `--sf-ease`, und Rotate, `transform` rotate(90deg) an `.ch`, 260 ms, sind definiert. Beide laufen nicht, `updateAus(false)` schreibt den Inhalt neu.

### Summenleiste (`.aus-sum`, `screenAusstattung()`, `updateAus()`, `ausStatus()`, Ausstattung)
Klebende Spalte mit Rate, Positionen und Weiter-Knopf.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Rahmen 1 px `--sf-border`, `padding:24px`, `.lbl` „Ihre Rate“, `.platzhalter`, Rate, Brutto und Positionszahl als `.micro`, `.aus-rows`, `.btn.primary.block` |
| Laden | Klick mit Änderung, `ausStatus()` | `.micro` „Rate wird neu berechnet“ für 200 ms |
| Serverrate weicht ab | `KUR.mengenstaffel` | Zählt nach 420 ms nach. Der Datenblock hat keine `mengenstaffel`, also nicht erreichbar |
| Neugerät | `ctx.cta` | „Weiter zur Anfrage“, Satz „Unverbindlich, das Angebot kommt per E-Mail.“ |
| Geprüftes Gerät | `ctx.cta` | „Weiter zur Kasse“, Satz „Zahlung erst im nächsten Schritt.“ |
| Fehler | | im Prototyp nicht gezeichnet |

Tokens: `--sf-border`, `--sf-radius`, `--sf-surface`. `padding:24px`, `top:90px` fester Wert, kein Token.

Handy: unter 900 px `display:none`.

Desktop: ab 900 px `display:block`, `position:sticky`, `top:90px` (gemessen).

Bewegung: siehe Rate im Band. Der Klick setzt `.flash` auf das erste `[data-band]`, das ist `.aus-bar`, dafür gibt es keine Regel, also keine Bewegung (gemessen).

### Unterleiste (`.aus-bar`, `screenAusstattung()`, `data-ausbar`, Ausstattung)
Klebende Leiste unten auf dem Handy, öffnet die Positionsliste.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | `--surface`, Linie oben, kein Blur, Rate 28 px (Inline 1.55rem wirkt nicht), Brutto, Positionszahl, `.btn.primary` mit Inline `padding:13px 22px` (gemessen) |
| Klick auf Leiste | `data-ausbar` | Öffnet Positionsblatt |
| Klick auf Knopf | `data-aus-go` | Weiter zu Anfrage oder Kasse, ohne Blatt |
| Fokus | `tabindex="0"`, `role="button"` | Ring, Enter und Leertaste ohne Handler |
| Laden | wie Summenleiste | `.micro` „Rate wird neu berechnet“ |

Tokens: `--surface`, `--sf-border`, `--sf-gutter`. `padding:12px` plus `env(safe-area-inset-bottom)`, `gap:14px` fester Wert, kein Token.

Handy: unter 900 px `display:flex`, `position:sticky`, `bottom:0`, `z-index:15`.

Desktop: ab 900 px `display:none`.

Bewegung: Number ticker und Pulse, siehe Rate im Band. Kein Band-Blinken.

### Positionsblatt (`.dlg.bottom`, `screenAusstattung()`, `state.ausSheet`, Ausstattung)
Unterblatt mit allen Positionen.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Offen | `state.ausSheet` | `.dlg-in` volle Breite, `max-height:82%`, `overflow-y:auto`, `.grip`, `h2` „Ihre Positionen“, `.iconbtn`, `.aus-rows`, `.btn.primary.block` |
| Schließen | `.iconbtn`, Klick auf Scrim, Griff | Blatt weg |
| Fokus | Tastatur | Ring |
| Entfernen | `.line-x`, `updateAus()` | Zeile weg, Blatt bleibt offen, keine Einblendung |

Tokens: `--sf-radius`, `--sf-surface`, `--scrim`. `max-height:82%` fester Wert, kein Token.

Handy: Öffnet nur unter 900 px, Auslöser ist die Unterleiste.

Desktop: Kein Auslöser ab 900 px.

Bewegung: Enter mit Translate, `sheetUp`, `transform`, .35s, `--sf-ease`, Verzögerung 0 (gemessen). Ziehen siehe Griff.

## Anfrage-Blatt

Wird in `renderScreen()` auf jeder Seite ins DOM gesetzt, sichtbar nur mit `.sheetopen`. Tab „Anfrage“ legt Ausstattung als Hintergrund.

### Blatt (`.sheet`, `.scrim2`, `.sheetopen`, `.sheet-top`, `.sheet-body`, `.sheet-foot`, `sheetHTML()`, `placeSheet()`, alle Seiten)
Seitliches Blatt für Korb, Kontakt und Bestätigung.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Geschlossen | `state.sheet` falsch | `translateX(101%)`, `.scrim2` `opacity:0`, `pointer-events:none` |
| Offen | `data-sheet="open"`, `.sheetopen` | `transform:none`, `.scrim2` `--scrim`, `.screen` ohne Scrollen, Rand links 1 px `--line`, ohne Schatten |
| Schritt 1 | `state.aqStep` 1 | Titel „Ihre Anfrage“, Positionen, Summe, Knopf „Weiter zum Kontakt“ |
| Schritt 2 | `state.aqStep` 2 | Titel „Kontakt“, Formular, Knopf „Anfrage senden“ |
| Schritt 3 | `state.aqStep` 3 | Titel „Fertig“, `.done`, `.btn.ghost.block` „Weiter stöbern“ |
| Leer | Korb leer, nicht Schritt 3 | Titel „Ihre Anfrage“, `.empty`, kein `.sheet-foot` |
| Fokus | Tastatur | Ring an `.iconbtn`, Fokussteuerung im Prototyp nicht gezeichnet |
| Escape | | im Prototyp nicht gezeichnet |
| Speicher | `saveCart()`, `localStorage` `slshop-cart-surface` | Korb überlebt Neuladen |

Tokens: `--sf-surface`, `--line`, `--border-hair`, `--scrim`, `--sf-border`, `--sf-space-5`, `--sf-dur-3`, `--sf-ease`. `width:min(560px,100%)`, `.45s`, `z-index:41` fester Wert, kein Token.

Handy: gemessen 372 px, also volle Breite.

Desktop: gemessen 560 px, rechts.

Bewegung: CSS definiert Slide in, `.sheet` `transform`, .45s, `--sf-ease`, Verzögerung 0, und Fade in, `.scrim2` `opacity`, 550 ms, `--sf-ease`, Verzögerung 0. Beides läuft im Prototyp nicht, Öffnen und Schließen gehen über `render()`, die Elemente entstehen im Endzustand (gemessen). Im Hintergrund startet dabei `revUp` neu.

### Blatt-Fortschritt (`.sheet-prog`, `sheetHTML()`, Anfrage-Blatt)
Drei Striche für die drei Schritte.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Offen | | 2 px, `--sf-border`, eckig |
| Erreicht | `.on` | `--sf-accent` |

Tokens: `--sf-border`, `--sf-accent`, `--radius-none`, `--sf-space-5`, `--sf-dur-2`, `--sf-ease`. 2 px, `gap:6px` fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: `transition` auf `background` 260 ms definiert, läuft nicht, jeder Schritt rendert neu.

### Anfrageposition (`.line`, `.line-tx`, `.line-ctl`, `.line-rate`, `.lr`, `.cart-total`, `sheetHTML()`, `data-lq`, `data-rm`, Anfrage-Blatt)
Eine Korbzeile mit Menge und Betrag.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | `.line-thumb`, Titel 14 px, 600, Unterzeile 12 px, `.qty` 32 x 32 px, `.qv` 16 px `--sf-text-2`, Betrag `b.lr` 14 px, 600, als Block, „mtl.“ darunter 12 px, beide `--sf-text-2` und tabellarisch (gemessen, `.line-tx span` gewinnt gegen `.line-rate`), `.line-x` rechts |
| Menge geändert | `data-lq` | Zahl, Betrag, `.cart-total` und `.count` sofort neu, ohne Rendern |
| Entfernt | `data-rm` | `render()`, letzte Position führt zum Leerzustand |
| Baustein-Position | Aus Ausstattung, ohne `fam` | `.mock` als Bild, Unterzeile „Baustein · Kategorie“ |
| Platzhalter | Startkorb `BRANDS.surface.cart` | Eine Position mit Menge 5 |

Tokens: `--sf-border`, `--sf-text-small`, `--sf-text-micro`, `--sf-text-2`. `padding:18px 0`, `gap:16px` fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine. Tabular numbers.

### Kontaktformular (`.fldwrap`, `sheetHTML()`, `data-send`, Anfrage-Blatt)
Schritt 2, Felder Firma, Name, E-Mail, Telefon optional, Nachricht optional, eine Zustimmung.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | `.fld`, `.frow`, `.chk-line`, `.sum`, `.lnk` „Positionen ändern“ |
| Laden | `data-send` | `.btn.loading`, Text „Wird gesendet…“, 900 ms, dann Schritt 3 |
| Fehler | | im Prototyp nicht gezeichnet, Senden geht auch leer |

Tokens: keine eigenen, über `.fld`, `.chk-line`, `.sum`, `.lnk`: `--control-border`, `--surface-raised`, `--focus-ring`, `--ink-muted`, `--accent-text`, `--sf-border`, `--sf-accent-strong`, `--sf-text-micro`.

Handy: `.frow` 1 Spalte unter 560 px.

Desktop: `.frow` 2 Spalten ab 560 px, gemessen wird der Schirm, nicht das Blatt.

Bewegung: keine.

### Alternativen-Dialog (`.alt`, `.alt-tx`, `.alt-take`, `.altref`, `altDlg()`, Anfrage-Blatt)
Später Verfügbarkeits-Check beim Schritt von 1 nach 2, einmal je Sitzung.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Offen | `data-step="2"` und `state.altDone` falsch | `h2` „Ihre Variante ist gerade nicht lieferbar“, `.lead` plus `.platzhalter`, bis 3 Zeilen, `.btn.ghost.block` „Bei meiner Auswahl bleiben“, `.micro` |
| Zeile Ruhe | | Linie oben, `padding:16px 2px`, Titel 14 px, 600, Unterzeile 12 px, „Übernehmen“ 12 px, 600, `--sf-accent-strong` |
| Zeile Hover | Zeiger | Kinder rücken 8 px |
| Fokus | Tastatur | Ring |
| Mit geprüftem Gerät | `refMatch()` findet Typ | `.altref`, Linie `--sf-border-strong`, `.lbl`, `.lnk-ink` „Geprüfte Geräte ansehen“, `.platzhalter` |
| Ohne geprüftes Gerät | Kein Typ, Schalter „alles vergriffen“ | Block entfällt |
| Auswahl | `data-altok`, `data-altkeep` | `state.altDone` wahr, Schritt 2 |
| Schließen über Scrim | | im Prototyp nicht gezeichnet |

Tokens: `--sf-border`, `--sf-border-strong`, `--sf-accent-strong`, `--sf-text-small`, `--sf-text-micro`, `--sf-text-2`, `--sf-space-4`, `--sf-space-5`, `--sf-dur-2`, `--sf-ease`. Maße fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: Enter mit Translate und Stagger über `data-rev`, `revUp`, .7s, `--sf-ease`, Verzögerung 0, 60, 120 ms je Zeile, `.altref` 220 ms. Hover effect mit Translate, `transform` translateX(8px) an `.alt>*`, 260 ms, `--sf-ease`, Verzögerung 0. Dialog siehe Dialog.

## Geprüfte Geräte Katalog

Reihenfolge in `screenRefKat()`: Kopf, Seitenkopf, Versprechen, je Reihe Gruppenkopf und Raster, Zubehörzeile oder Leerzustand, Band Versprechen, Fuß.

### Versprechen (`.sl-feat`, `.sl-feat-sand`, `.ref-promise`, `.sl-feat-dot`, `.sl-feat-s`, `screenRefKat()`, Geprüfte Geräte Katalog)
Vier feste Aussagen auf Sand unter der Überschrift.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | `--surface-sand`, `padding:var(--space-5) var(--space-6)`, Punkt 9 x 9 px `--marker`, Text 14/20 px `--ink` (gemessen) |
| Kopf | `.lbl` plus `.platzhalter` „Platzhalter-Bestand“ | `h1.display` in `--sf-text-h1`, `.lead` |

Tokens: `--surface-sand`, `--space-3`, `--space-5`, `--space-6`, `--marker`, `--radius-pill`, `--ink`, `--sf-text-h1`. 9 px, 14/20 px fester Wert, kein Token.

Handy: unter 700 px 1 Spalte.

Desktop: ab 700 px 2 Spalten, ab 1000 px 4 Spalten.

Bewegung: Enter mit Translate, `revUp` an der `h1`, `transform`, .7s, `--sf-ease`, Verzögerung 0.

### Gruppenkopf (`.grouphead`, `screenRefKat()`, Geprüfte Geräte Katalog)
Reihenname und Anzahl der Varianten.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Linie oben, `padding-top:18px`, `h3` 18 px, 600, `.small` „n Varianten auf Lager“ |
| Eine Variante | Liste Länge 1 | „1 Variante auf Lager“ |
| Reihe ohne Bestand | Schalter | Gruppe entfällt |

Tokens: `--sf-border`, `--sf-text-h3`. `margin:clamp(28px,4cqw,44px) 0 18px` fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Typkarte (`.typegrid`, `.type`, `.type-field`, `.type-sym`, `.type-name`, `.type-spec`, `.type-foot`, `.type-rate`, `.type-go`, `refCard()`, Geprüfte Geräte Katalog)
Karte je Lagertyp, nach Rate sortiert, führt zur Produktseite.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | Feld 4:3, `--surface-raised`, `.type-badge`, `.tag`, „Symbolbild der Reihe“ 12 px, Name 18 px, 600, Spezifikation 14 px, `.pill-ink`, `.stat`, Rate 28/32 px, 300, `.platzhalter`, Pfeilfeld 36 x 36 px `--radius-s` |
| Mit Zubehör | `t.enthalten_zubehoer` | Zeile „inkl. ...“ |
| Hover | Zeiger | `.type-go` Fläche und Rand `--sf-ink`, Pfeil `--sf-surface`, `translateX(3px)`. Bild bleibt ruhig |
| Fokus | Tastatur | Ring |
| Bestand knapp | Schalter „knapp“ | `.stat.low` „nur noch n verfügbar“ |
| Einzelstück | Schalter „Einzelstücke“ | `.stat.low` „Einzelstück“ |
| Ein Typ vergriffen | Schalter „ein Typ vergriffen“ | Typ `weg1` fehlt im Raster, Zähler im Gruppenkopf sinkt |
| Alles vergriffen | Schalter | Keine Karte, `.empty` |

Tokens: `--surface-raised`, `--sf-radius`, `--sf-text-micro`, `--sf-text-h3`, `--sf-text-small`, `--sf-text-2`, `--sf-accent-strong`, `--ink-muted`, `--radius-s`, `--control-border`, `--sf-ink`, `--sf-surface`, `--sf-border`, `--sf-dur-1`, `--sf-ease`. 28/32 px, 36 px fester Wert, kein Token.

Handy: unter 700 px 1 Spalte, `gap:clamp(14px,2cqw,22px)`.

Desktop: ab 700 px 2 Spalten, ab 1000 px 3 Spalten.

Bewegung: Hover effect mit Translate, `.type-go` `background`, `border-color`, `transform`, 150 ms, `--sf-ease`, Verzögerung 0. Pfeilfarbe springt.

### Zubehörzeile (`.accline`, `screenRefKat()`, Geprüfte Geräte Katalog)
Nennt buchbares Zubehör aus `b.refAdd`.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | Mindestens eine Gruppe | `--surface-sand`, `padding:18px 22px`, 14 px, `--sf-text-2`, rechter Text per `margin-left:auto` |
| Alles vergriffen | Keine Gruppe | Entfällt |

Tokens: `--surface-sand`, `--sf-radius-sm`, `--sf-text-small`, `--sf-text-2`. Maße fester Wert, kein Token.

Handy: `flex-wrap:wrap`.

Desktop: einzeilig.

Bewegung: keine.

## Geprüftes Gerät

Reihenfolge in `screenRefProd()`: Kopf, Rücklink, Bühne mit `.type-badge`, Im Paket enthalten, Produktspalte, Ratenband, Band Versprechen, Fuß.

### Produktspalte (`.kfg > div`, `.type-meta`, `.cond`, `.grp`, `screenRefProd()`, `stockOf()`, `stockState()`, Geprüftes Gerät)
Rechte Spalte, zwei Grundzustände aus dem Bestand.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Verfügbar | Bestand größer 0 | `.h1`, `.lead`, `.pill-ink`, `.stat`, `.cond` „Mindestlaufzeit 12 Monate“, Menge, Inklusivliste, Rückrichtung, Ratenband |
| Bestand knapp, Einzelstück | Schalter | `.stat.low`, Plus-Knopf sperrt bei Bestand |
| Vergriffen | Bestand 0 | `.cond` mit `.stat.out` und Text, `.btn.primary` „Andere Geräte ansehen“, `.btn.ghost` „Als Neugerät konfigurieren“. Kein Band, kein Paketinhalt |
| Tab im Schalter „ein Typ vergriffen“ | `t.weg1` setzt `state.rt` | Zeigt genau den vergriffenen Typ |
| Bildzeile | `.kstage-cap` | „Symbolbild der Reihe. Geprüft, gereinigt und mit Windows 11 Pro neu aufgesetzt, mit Gewährleistung.“ |

Tokens: keine eigenen, über `.pill-ink`, `.stat`, `.cond`, `.grp`: `--chip-cool`, `--on-chip-cool`, `--sf-success`, `--warning`, `--sf-onrequest`, `--sf-border`, `--sf-text-2`, `--sf-ink`, `--sf-text-small`, `--sf-space-5`.

Handy: Bühne über der Spalte, unter 860 px.

Desktop: Zweispalter ab 860 px, Bühne klebt.

Bewegung: keine eigene.

### Im Paket enthalten (`.zubrow`, `.zk`, `.zthumb`, `.zchip`, `zubIncludedHTML()`, Geprüftes Gerät)
Zeigt mitgeliefertes Zubehör ohne Preis und ohne Schalter.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Kachel Ruhe | Bildmodell in `ZUBBILD` | Rahmen 1 px `--sf-border`, `--radius-s`, Bild 80 x 60 px eckig, Titel 14 px, 600 |
| Kachel Hover | Zeiger | `--sf-surface-2` |
| Kachel Fokus | Tastatur | Ring, die eigene `outline`-Regel verliert (gemessen) |
| Chip ohne Bilder | Kein Bildmodell | `.zchip`, Pille, Rahmen, `padding:11px 18px`, nicht klickbar |
| Leer | `enthalten_zubehoer` fehlt | Block entfällt |
| Vergriffen | Bestand 0 | Block entfällt |
| Mehrzahl | `menge` größer 1 | „2× Titel“ |

Tokens: `--sf-border`, `--radius-s`, `--radius-none`, `--radius-pill`, `--sf-surface-2`, `--sf-text-small`, `--sf-ink`, `--sf-dur-1`, `--sf-ease`. Maße fester Wert, kein Token. Trefferfläche `::after`, `inset:-4px`.

Handy: `flex-wrap:wrap`, `gap:10px`.

Desktop: gleich.

Bewegung: Hover effect, `background`, `border-color`, 150 ms, `--sf-ease`, Verzögerung 0.

### Zubehörblatt (`.dlg.zub`, `.zgal`, `.zgal-dots`, `.zgal-thumbs`, `zubSheet()`, Geprüftes Gerät)
Eigene Galerie je Zubehörteil, ohne Preis, nur Schließen.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Offen | `data-zub` | `.grip`, `h2`, `.iconbtn`, `.small` „Geprüft und gereinigt“, `.zgal` 4:3 mit `.scene.sc-detail` plus `.tag` |
| Ein Bild | `gallery` leer | Keine Punkte |
| 2 bis 3 Bilder | `bilder.length` ab 2 | `.zgal-dots`, Punkt 9 x 9 px `--radius-s` |
| Ab 4 Bildern | `bilder.length` ab 4 | Zusätzlich `.zgal-thumbs` 64 x 48 px. Die Daten erreichen das heute nicht |
| Gewählt | `.on` | Punkt `--sf-ink`. Thumb Rand plus `inset` 1 px `--sf-ink` |
| Fokus | Tastatur | Siehe Fokusring |
| Schließen | `.iconbtn`, Scrim, Griff | `state.zubKeep` hält die Scrollposition |
| Platzhalter | Keine echten Bilder | `.tag` „Hauptansicht, Platzhalter“ |

Tokens: `--sf-radius`, `--sf-radius-sm`, `--sf-surface-2`, `--sf-border`, `--sf-border-strong`, `--sf-ink`, `--sf-focus`, `--radius-s`, `--radius-none`, `--scrim`. Maße fester Wert, kein Token.

Handy: unter 760 px Unterblatt, volle Breite, `max-height:88%`, Griff sichtbar (gemessen).

Desktop: ab 760 px Seitenblatt rechts, `width:min(460px,94%)`, volle Höhe, Griff aus (gemessen 460 px).

Bewegung: Handy Enter mit Translate, `sheetUp`, .35s, `--sf-ease`, Verzögerung 0. Desktop Enter mit Translate, `zubSide`, `transform`, .4s, `--sf-ease`, Verzögerung 0. Klick auf einen Punkt rendert neu und startet die Bewegung erneut (gemessen). Ziehen siehe Griff.

### Ausklapper Einmalig kaufen (`.exp`, `.exp-h`, `.exp-in`, `.buyprice`, `data-buytoggle`, `data-cash="kauf"`, `screenRefProd()`, Geprüftes Gerät)
Stille Kauf-Option nach E-099, nur auf der Produktseite. Kaufpreis aus dem HubSpot-Feld Kaufpreis netto. Nie in Teasern, Querverweisen, Kampagnen oder Vergleichen.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Kein Kaufpreis | `t.kauf` leer, im Prototyp Surface Pro 9 | Der Ausklapper fehlt ganz, das Gerät ist nicht kaufbar |
| Geschlossen | `state.buy` falsch | „Einmalig kaufen statt monatlicher Service“ |
| Offen | `state.buy` wahr, `.on` | `.buyprice` 28/32 px, 300, `.platzhalter`, `.small`, `.btn.ghost` „Zur Kasse mit Kaufpreis“ |

Tokens: `--sf-border`, `--sf-text-small`, `--sf-ink`, `--sf-text-2`, `--sf-space-5`. 28/32 px, `.exp-in` `padding-bottom:22px` fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: Accordion / Collapse und Rotate sind definiert, laufen nicht, `render()` schreibt neu (gemessen).

### Rückrichtung (`.cond`, `.lnk-ink`, `newMin()`, `data-newfam`, `screenRefProd()`, Geprüftes Gerät)
Verweist auf das günstigste Neugerät gleicher Reihe und Größenklasse.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Sichtbar | `newMin()` findet Gerät | `.cond` ohne untere Linie, „Als Neugerät mit Vollgarantie ab x € im Monat.“, `.lnk-ink` „Zum Konfigurator“ |
| Vergriffen | Bestand 0 | Entfällt |
| Klick | `data-newfam` | Konfigurator mit vorbelegter Reihe und Größe |

Tokens: `--sf-border`, `--sf-text-small`, `--sf-text-2`, `--sf-ink`, `--ink`.

Handy: gleich.

Desktop: gleich.

Bewegung: siehe Ink-Link.

## Kasse

`screenRefKasse()`, drei Schritte plus zwei Endzustände, nur für geprüfte Geräte.

### Kassenrahmen (`.cash`, `screenRefKasse()`, Kasse)
Schmale Spalte für alle Schritte.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | | `max-width:640px`, zentriert, Fußknopf mit `margin-top:30px` |

Tokens: keine, `padding:clamp(26px,4cqw,48px) 0 clamp(40px,6cqw,72px)` fester Wert, kein Token.

Handy: gemessen `padding-top:26px`.

Desktop: gemessen `padding-top:48px`.

Bewegung: Enter mit Translate, `revUp` auf `[data-rev]` bei jedem Schritt, `transform`, .7s, `--sf-ease`, Verzögerung 0 (gemessen).

### Kassen-Fortschritt (`.cash-prog`, `screenRefKasse()`, Kasse)
Drei Striche für die Schritte 1 bis 3.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Offen | | 2 px, `--sf-border`, eckig, `gap:6px` |
| Erreicht | `.on` | `--sf-accent` |
| Endzustand | `state.kaStep` 4 oder 5 | Nicht gerendert |

Tokens: `--sf-border`, `--sf-accent`, `--radius-none`, `--sf-space-6`. 2 px fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Schritt 1, Bestellung (`.crow`, `.crow-tx`, `.crow-rate`, `screenRefKasse()`, Kasse)
Gerätezeile, gewählte Bausteine, Summe.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | `state.cashMode` „abo“ | Gerät mit `.line-thumb`, „Service, Mindestlaufzeit 12 Monate · Menge n“, „inkl. ...“. Bausteine mit `margin-left:80px` und `.line-x`. `.sum` „Monatliche Rate gesamt“, `.micro` Brutto plus `.platzhalter` |
| Baustein entfernt | `data-bst-rm` | `render()` |
| Knopf | `data-kastep="2"` | „Weiter zu den Firmendaten“ |
| Kaufmodus | `state.cashMode` „kauf“ | „Einmalkauf“, Kaufpreis statt Rate, „Einmalsumme netto“. Kaufweg nach E-099, nur von der Produktseite und nur mit Kaufpreis (`t.kauf`). |

Tokens: `--sf-border`, `--sf-text-small`, `--sf-text-micro`, `--sf-text-2`. `padding:18px 0`, `gap:16px` fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine eigene, siehe Kassenrahmen. Tabular numbers an `.num`.

### Schritt 2, Firmendaten (`.fld`, `.frow`, `.chk-line`, `screenRefKasse()`, `data-kastep`, Kasse)
Felder Firma, Name, E-Mail, Telefon optional, Lieferadresse, „USt-IdNr, optional“, drei Zustimmungen.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | `state.kaStep` 2 | `.h1` „Firmendaten“, Felder, Knopf „Weiter zur Übergabe“, `.lnk` „Bestellung ändern“ |
| Fehler | | im Prototyp nicht gezeichnet, Weitergehen ohne Prüfung |

Tokens: keine eigenen, über `.fld`, `.chk-line`, `.lnk`: `--control-border`, `--surface-raised`, `--focus-ring`, `--ink-muted`, `--accent-text`, `--sf-accent-strong`, `--sf-text-micro`.

Handy: `.frow` 1 Spalte unter 560 px.

Desktop: `.frow` 2 Spalten (gemessen 310 px je Spalte).

Bewegung: siehe Kassenrahmen.

### Schritt 3, Übergabe (`.sum`, `.btn.loading`, `screenRefKasse()`, `data-pay`, Kasse)
Letzter Schritt vor Stripe.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | `state.kaStep` 3 | `.h1` „Übergabe“, `.lead`, `.sum` ohne Linie, `.btn.primary.block` „Weiter zur sicheren Zahlung“, `.micro` „Sichere Zahlung über Stripe, monatliche Rechnung.“ |
| Laden | `data-pay` | `.btn.loading`, „Wird an Stripe übergeben…“, 900 ms (gemessen) |
| Konflikt | Menge größer als Bestand minus 1 | Konflikt-Dialog. Standardtyp hat Bestand 1, ohne vorherige Typwahl tritt er also immer ein (gemessen) |
| Zahlung gelingt | Schalter Stripe „Zahlung gelingt“ | Abo aktiv |
| Abbruch | Schalter Stripe „Abbruch“ | Stripe-Abbruch |
| Kaufmodus | `kauf` wahr | „Einmalsumme netto“, „einmalige Abbuchung“. Kaufweg nach E-099, nur von der Produktseite und nur mit Kaufpreis (`t.kauf`). |

Tokens: keine eigenen, über `.sum`, `.btn`: `--sf-accent-strong`, `--sf-text-small`, `--action`, `--on-action`.

Handy: gleich.

Desktop: gleich.

Bewegung: siehe Kassenrahmen.

### Abo aktiv (`.done`, `.aus-rows`, `screenRefKasse()`, `state.kaStep` 4, Kasse)
Erfolgsende nach Stripe.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ruhe | `state.stripeFail` falsch | Siehe Abschluss, Positionen `max-width:440px`, `.btn.ghost` „Weitere Geräte ansehen“ |

Tokens: keine eigenen, über `.done`: `--sf-space-5`, `--sf-ink`, `--sf-text-small`, `--sf-text-2`.

Handy: gleich.

Desktop: gleich.

Bewegung: siehe Abschluss.

### Stripe-Abbruch (`.done`, `screenRefKasse()`, `state.kaStep` 5, Kasse)
Ende, wenn die Zahlung abbricht.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Stripe-Abbruch | `state.stripeFail` wahr | Ohne Herz, `h2` „Zahlung abgebrochen“, `.lead` „Es wurde nichts abgebucht und nichts reserviert. Sie können jederzeit weitermachen, wo Sie waren.“, `.btn.primary` „Zurück zur Kasse“, `.btn.ghost` „Zum Gerät“ |

Tokens: keine eigenen, über `.done`: `--sf-space-5`, `--sf-ink`, `--sf-text-small`, `--sf-text-2`.

Handy: gleich.

Desktop: gleich.

Bewegung: siehe Abschluss.

### Konflikt-Dialog (`.dlg`, `.btn`, `screenRefKasse()`, `state.conflict`, `data-fix`, Kasse)
Bestand hat sich zwischen Auswahl und Zahlung geändert.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Rest vorhanden | Bestand minus 1 größer 0 | „Von diesem Gerät sind noch n verfügbar, Sie hatten m gewählt. ...“, `.btn.primary` „Menge auf n anpassen“, `.btn.ghost` „Anderes geprüftes Gerät wählen“, `.btn.ghost` „Als Neugerät anfragen“ |
| Kein Rest | Bestand minus 1 ist 0 | „Dieses Gerät ist inzwischen vergeben. Es wurde nichts abgebucht und nichts reserviert.“ (gemessen), `.btn.primary` „Anderes geprüftes Gerät wählen“, `.btn.ghost` „Als Neugerät anfragen“ |
| Auswahl | `data-fix` `qty`, `kat`, `neu` | Menge plus Schritt 1, Katalog, Konfigurator |
| Schalter Bestand | Klick im Prototyp | Setzt `state.conflict` zurück |

Tokens: keine eigenen, über `.dlg`, `.btn`: `--scrim`, `--sf-surface`, `--action`, `--on-action`, `--heading`, `--line-strong`.

Handy: gleich.

Desktop: gleich.

Bewegung: siehe Dialog.

## Rechtsseiten

Sonderfall: Impressum und Datenschutz sind Gerüste, die Texte liefert der Master.

### Rechtskopf (`.lbl`, `.platzhalter`, `.h1`, `.lead`, `rechtKopf()`, Rechtsseiten)
Kopf beider Seiten mit Kennzeichnung.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Gerüst | Heutiger Stand | `.lbl` „Rechtliches“, `.platzhalter` „Gerüst, Text folgt vom Master“, `.h1`, `.lead` mit Platzhalter |

Tokens: `--sf-accent-strong`, `--sf-text-h1`, `--ink-muted`, `--line`, `--ink-subtle`, `--radius-pill`, `--space-2` (`.sl-imp .lead`).

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

### Impressum (`.sl-imp`, `.sl-imp-g`, `.sl-imp-b`, `screenImpressum()`, Rechtsseiten)
Fünf Blöcke mit Überschrift, Inhalt liefert der Master.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Gerüst | Heutiger Stand | `h2` „Anbieter“, „Vertretung“, „Kontakt“, „Register“, „Umsatzsteuer“, je `[Text vom Master]` |

Tokens: `--ink`, `--heading`, `--space-2`, `--space-8`, `--space-12`. `h2` 18/26 px, 600, Text 16/24 px fester Wert, kein Token.

Handy: unter 760 px 1 Spalte.

Desktop: ab 760 px 3 Spalten (gemessen).

Bewegung: keine.

### Datenschutz (`.sl-recht`, `.sl-recht-a`, `screenDatenschutz()`, Rechtsseiten)
Drei Abschnitte als Gerüst, Inhalt liefert der Master.

Zustände:

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Gerüst | Heutiger Stand | `.lead` „Stand [Datum]“, je `h2` `[Überschrift Abschnitt n]` und `[Text vom Master]`, `max-width:72ch` |

Tokens: `--ink`, `--heading`, `--space-2`, `--space-8`. `h2` 18/26 px, 600, Text 16/24 px, 72ch fester Wert, kein Token.

Handy: gleich.

Desktop: gleich.

Bewegung: keine.

## Reihenseite

Die Reihenseiten `/de/geraete/{reihe}` folgen der Bauvorgabe R2 v2.1 von Claude Design (8153), gewählt von Sascha am Bild (E-238). Surface Laptop folgt dazu der Bauvorgabe R7 v1 (8164, E-244). An der H1 gilt für beide Reihen die Bauvorgabe Surface Pro v2.2. Hier stehen nur die Bausteine, die der Hub festlegt. Box und Schleier in Dunkelblau sind eine Ausnahme von E-225 nur für diese Seite (`DESIGN.md`, Verläufe). Medien und Feld `box` in `contracts/IMAGES.md`, Nachtrag Reihenseiten, Texte in `contracts/MODELLE.md`, Texte der Reihenseite.

### Bühne mit zwei Gesichtern (Vollbild-Bühne aus G9, Startseite und Reihenseite)
Ein Baustein, zwei Varianten. Mechanik wie die Bühne aus G9: Fläche klebt, ein Schritt je Folie, Wechsel über Deckkraft, Fortschritt und Pausenknopf, kein Scroll-Ereignis. Medien, Fokus und Laden wie in `IMAGES.md`, Nachtrag Startseite, Punkt 5.

| Variante | Wo | Text ab 1024 Breite | Text unter 1024 Breite |
|---|---|---|---|
| frei | Startseite `#leistung` (G9, E-225) | frei auf dem Bild, Fleck `--sf-schatten-text`, Schrift `--sf-text-buehne-*` | frei, `--sf-abdunklung-fuss` mit `--sf-schatten-schrift` |
| Box | Reihenseite, Kapitel (E-238) | Box in `--surface-deep`, siehe unten, Seite nach `box` je Medium | frei auf `--sf-schleier-reihe`, dazu `--sf-schatten-schrift` |

- Die Variante wählt die Seite, nicht das Medium. Die Startseite zeigt nie eine Box, die Reihenseite nie den Fleck.
- In der Variante Box stehen Fortschritt und Pausenknopf in der Box, am unteren Rand ihres Innenabstands.
- `box` gleich `rechts` setzt Box, Fortschritt und Pausenknopf an den rechten Rand des Seitenrasters. Fehlt das Feld, gilt `links`.

### Box auf Bild und Film (Hero, Kapitel, Sicherheit, Reihenseite)
Kleine Fläche in `--surface-deep` mit Schrift `--on-deep`, unten am Seitenraster, nur ab 1024 Breite.

| Maß | 1024 bis 1279 | ab 1280 |
|---|---|---|
| Breite `--sf-box-w` | 420 | 480 |
| Innenabstand `--sf-box-pad` | 32 | 40 |
| Abstand zur Unterkante `--sf-box-unten` | 40 | 56 |
| H1 im Hero `--sf-text-box-h1` / `--sf-lh-box-h1` | 36 / 44 | 40 / 48 |
| H2 in Kapitel und Sicherheit `--sf-text-box-h2` / `--sf-lh-box-h2` | 28 / 36 | 32 / 40 |
| Satz `--sf-text-box-satz` / `--sf-lh-box-satz` | 16 / 24 (`--sf-fs-body`) | 18 / 28 (`--sf-fs-lead`) |
| Kennzahl `--sf-text-box-kz` / `--sf-lh-box-kz` | 36 / 44 | 44 / 48 (`--sf-fs-figure-xl`) |
| Zeile der Kennzahl `--sf-text-box-zeile` / `--sf-lh-box-zeile` | 14 / 20 (`--sf-fs-small`) | 14 / 20 |

- **Hero:** H1, `erster_satz`, zwei Knöpfe („Modell wählen“ zu `#modelle`, „Modelle vergleichen“ zu `#tabelle`). Die Box steht immer links. Die Rate steht nicht im Hero, sondern im Band darunter (`rate_satz`).
- **Kapitel:** H2, Satz, Kennzahl mit Zeile, Knopf aus `kapitel_knopf` zu `#modelle`.
- **Sicherheit:** dieselbe Box, sie läuft durch die vier Punkte, das Motiv wechselt je Punkt über Deckkraft. Ein Knopf in `--action`.
- Steht in der Box im Hero eine Ratenzeile, dann in `--on-deep` wie der übrige Text, nie in `--on-deep-muted` (E-302, `DESIGN.md`, Schrift auf dunklem Grund).
- Kein Schatten, keine Rundung, kein Verlauf an der Box. Abstand der Teile 12 px (`--space-3`).
- Gemessen von Claude Design: 10,7 : 1 bei jedem Bild, 1024 bis 1920 Breite.

### Schleier der Reihenseite (unter 1024 Breite)
Text frei auf Bild und Film, darunter `--sf-schleier-reihe`.

- Das Element des Schleiers reicht von der Unterkante der Fläche bis 96 px über die Oberkante des Textblocks. Der Verlauf deckt bis 96 px unter seiner Oberkante mit 94 %, darüber läuft er auf 0 aus.
- Die Höhe folgt dem Text, nicht dem Bild. Längerer Text macht den Schleier höher.
- Gilt im Hero und in den Kapiteln. Die Sicherheit steht am Handy als vier Kacheln 4:3 zum Wischen, ohne Schleier.
- Der Text auf dem Schleier steht in `--on-deep`, im Hero auch die Ratenzeile. `--on-deep-muted` steht nie auf Bild oder Film (E-302).
- Gemessen von Claude Design: 8,8 bis 11,4 : 1 bei 390 und 768 Breite.

### Abschlussband (Reihenseite)
Band in `--surface-deep` nach den Fußnoten und dem Slogan-Band, direkt vor dem Fuß (E-269, Abschnitt Seitenende), Schrift `--on-deep`. H2 aus `abschluss.h2`, eine Zeile aus `abschluss.zeile` mit der Rate, ebenfalls in `--on-deep` (E-302, `DESIGN.md`, Schrift auf dunklem Grund), Knopf aus `abschluss.knopf` in `--action` zu `#modelle`. Fehlt der Block `abschluss`, steht kein Band. Fehlt die Rate, entfällt die Zeile.

### H1 im Hero (E-244, Bauvorgabe Surface Pro v2.2)
Die H1 aus `hero.h1` ist ein einziges Element. Sie darf am Handy und in der Box in zwei Zeilen stehen und bricht nur nach dem Namen der Reihe um.

- Beginnt `hero.h1` mit `titel` der Reihe (MODELLE.md, Reihen), setzt der Shop den Namen der Reihe und den Rest je in ein `span` in derselben H1, jedes mit `white-space: nowrap`. Zwischen beiden steht ein normales Leerzeichen. So steht nie ein einzelnes Wort in der zweiten Zeile.
- Die ganze H1 trägt nie `white-space: nowrap`. Die Regel „H1 am Handy in einer Zeile“ aus v2.1 entfällt, für Surface Pro und Surface Laptop.
- Beginnt `hero.h1` nicht mit dem Namen der Reihe, steht sie ohne Teilung und bricht frei um.
- Größe: unter 1024 Breite wie in der Vorlage, unter 360 Breite eine Stufe kleiner (Bauvorgabe v2.2), ab 1024 Breite `--sf-text-box-h1`. Kein neues Token.
- Für die Suche bleibt es eine H1 mit dem ganzen Text (SL SEO 16181272).

### Modellwahl mit Gruppen und Lizenzkarte (E-244)
Daten und Regeln in `contracts/MODELLE.md`, Reihen und Texte der Reihenseite.

- **Ohne Gruppen** (Surface Pro): wie bisher.
- **Mit Gruppen** (Surface Laptop): ein Raster für alle Gruppen. Die H3 der Gruppen stehen in Zeile 1, je mit einer Linie darüber, die ersten Karten in Zeile 2, die zweiten in Zeile 3. Bild, Name, Rate und Knöpfe fluchten über die Spalten. Abstand der Kartenzeilen 40 px, fester Wert, kein Token.
- **Unter 768 Breite:** Gruppen untereinander, jede mit ihrer H3, Karten flach wie in der Vorlage.
- **Lizenzkarte:** Aufbau wie eine Modellkarte, Bildfeld in `--surface-raised`, Etikett, Titel als H4 mit dem Link über die ganze Karte, Zeile, Satz, Knopf in der zweiten Stufe. Keine Rate, kein „Konfigurieren“. Klick auf Bild und Text trifft den Link im Titel, Klick auf den Knopf den Knopf. Unter 768 Breite nur das Standbild.

### Einzelkarte quer (`.sl-mk-raster`, E-334)
Form von `.sl-mk-raster` für eine Modellwahl mit genau einer Karte. Wann sie gilt, steht in `contracts/MODELLE.md`, Modellwahl mit genau einer Karte.

| Breite | Form |
|---|---|
| ab 1024 | Karte über zwei der drei Spalten, Bild 5 : 4 in Spalte 1, Text in Spalte 2, Abstand `--sf-space-6` |
| 768 bis 1023 | Karte über beide Spalten, Bild links, Text rechts |
| unter 768 | gestapelt |

- Titel oben bündig mit der Bildoberkante, darunter mit je `--sf-space-3` die Fakten und der Fuß. Ist der Inhalt kürzer als das Bild, schließt der Fuß mit der Bildunterkante ab.
- Im Fuß die Rate oder „Auf Anfrage“, 16 darunter die Knöpfe (fester Wert, kein Token).
- Fakten ohne die Zeile Display, wenn das Modell keines hat.
- Die Folge im HTML bleibt wie bei der Modellkarte (Bild, Titel, Etikett, Fakten, Fuß), nur die Anordnung ändert sich.

### Zeile „Auf Anfrage“ (`.sl-mk-rate`, `.sl-kauf-rate`, E-334)
Nur ohne Rate, an der Stelle der Rate. Alle anderen Stellen der Rate entfallen ohne Ersatz (`contracts/MODELLE.md`, Rückfall ohne Rate).

| Wo | Zeile |
|---|---|
| Modellkarte, `.sl-mk-rate` | „Auf Anfrage“ in der Rolle `.price`, ohne zweite Zeile |
| Kaufbox der Modellseite, `.sl-kauf-rate` | „Auf Anfrage“ in der Rolle `title`, keine große Zahl |

### Textpaare für Sicherheit und KI (`.sl-r9.sl-r9-paare`, E-334)
Gilt, wenn keine Karte des Abschnitts ein Medium hat. Derselbe Baustein wie „Nachhaltigkeit und Reparatur“ auf der Reihenseite Surface Laptop.

- Keine Bühne, keine Kachelreihe, kein leerer Rahmen.
- Ab 1280 Breite zwei Spalten, 72 Abstand waagrecht, 32 senkrecht. Je Karte Haarlinie oben, 16 Abstand, Titel 18/24 mit Gewicht 600, Satz 16/24. Ein Knopf an einer Karte steht unter ihrem Satz. Feste Werte, kein Token.
- Sicherheit steht auf Weiß, KI auf `band-sand`.
- H2 für den Abschnitt, H3 je Karte.
- Gemischt, also Medien nur bei einem Teil der Karten, bleibt es bei den vorhandenen Formen mit `.ohne-medium`.

### Vergleich mit mehr als drei Modellen (E-244)
- Fünf Spalten stehen ab 1280 Breite nebeneinander. Von 768 bis 1279 Breite und am Handy wischt man zur Seite.
- Im Kopf der Spalte steht die Plattform in einer eigenen Zeile unter dem Namen. Rate und Knöpfe fluchten über alle Spalten.
- Eine Zeile ohne Wert bei allen Modellen entfällt (`contracts/MODELLE.md`).
- Aussehen, Spaltenbreiten und Knöpfe nach „Vergleichstabellen“, T1 bis T8 (E-297). Die Plattform in eigener Zeile gilt dort für jede Tabelle (T2).

### Band „Auf Wunsch in derselben Monatsrate“ (E-297, Reihenseite)
Dunkles Band mit den Leistungen, die auf Wunsch in der Rate stehen. Seit E-297 tragen die Titel keinen Link mehr (R4), je Zielseite steht ein Knopf (R2a).

- Die Titel bleiben `h3` in 18/24, Gewicht 600, `--on-deep`. Kein Link, kein Unterstrich.
- Je Zielseite eine Gruppe mit ihren ein oder zwei Punkten und einem Knopf `.btn.secondary.on-dark`, ein `a` mit `href`. Auf jeder Reihenseite drei Gruppen.
- Surface Pro und Surface Laptop: Managed Workplace mit „Eingerichtet ankommen“, Erweiterte Garantie mit „Austausch bei Defekt“, Microsoft 365. Surface Laptop Ultra: Managed Workplace, Erweiterte Garantie mit „Austausch bei Defekt“, Microsoft 365.
- Ab 1280 Breite drei Spalten, die Knöpfe unten bündig auf einer Linie, mindestens 32 unter dem letzten Text.
- Unter 1280 Breite folgt der Knopf mit 24 Abstand auf seine Gruppe, zwischen den Gruppen 40.
- In einer Gruppe 32 zwischen den Punkten, der Text 8 unter dem Titel.
- Kein Apricot im Band, die Hauptaktion der Seite bleibt „Modell wählen“.
- Den Wortlaut der Knöpfe liefert CC-Marketing.

Tokens: `--surface-deep`, `--on-deep`. 18/24 und die Abstände fester Wert, kein Token.

Bewegung: keine.

### Kacheln der Geräteübersicht (E-244, E-340)
Vier Kacheln oben auf `/de/geraete`, unter der H1 der Seite, über „Alle Modelle“ (H2): Surface Pro, Surface Laptop, Surface Laptop Ultra und Surface RTX Spark Dev Box. Fehlt die Dev Box im Katalog, stehen die drei Surface-Kacheln. Texte, Bedingungen, Linkzeile und `sizes` in `contracts/MODELLE.md`, Kacheln, Bilder in `contracts/IMAGES.md`, Nachtrag Reihenseiten, Punkt 7.

- Jede Kachel ist ein echter Link. Der Name ist eine H2 mit dem Link darin, der Link spannt sich über die Kachel. Darunter die Zeile mit der Rate.
- Keine Kachel ist ein Film.
- Die Zeile mit der Rate (`.sl-gk-rate`, `rate_satz`) steht in der kleinen Textrolle, `--sf-fs-small` mit `--sf-lh-small`. Sie hat dieselbe Trennstelle wie die Rate der Einstiegskarte: zwei `span`, jedes in sich ohne Umbruch, Umbruch nur nach dem Betrag (Abschnitt „Einstiegskarte: die Rate“, 8490, Vorgabe 16303816).

Vier Kacheln, nach der Vorgabe von Claude Design 16298557:

| Fenster | Kacheln | Abstand | Kachel breit | Bild | Name |
|---|---|---|---|---|---|
| ab 1280 | vier in einer Reihe | 16 | 278 | 278 × 185 | voll |
| 1024 bis 1279 | vier in einer Reihe | 16 | 220 bis 278 | 220 × 147 bei 1024 | `kurz`, wo vorhanden |
| 768 bis 1023 | zwei mal zwei | 32 | 328 bis 456 | 328 × 219 bei 768 | voll |
| unter 768 | untereinander, flach, Bild links | 16 | ganze Breite | 112 × 84 | voll, auch zweizeilig |

- Baustein `.sl-gk`, kein neues Token. Abstände aus `--sf-space-4` (16) und `--sf-space-6` (32).
- Ab 1024 stehen Name und Rate 16 vom Kachelrand.
- Ab 768 steht der Name in `--sf-text-h3`, 18 mit Gewicht 600, in allen Breiten gleich.
- Bricht ein Name um, stehen die Namen der Reihe oben bündig und die Raten bleiben auf einer Linie, etwa mit `grid-template-rows: subgrid` über Bild, Name und Rate.

Drei Kacheln, wie bisher:

- Ab 1280 Breite drei nebeneinander. Von 768 bis 1279 Breite sind die Zeilen für Name, Rate und Link fest reserviert, der Link trägt `kurz`. Am Handy flache Kacheln untereinander, Bild links.

## Surface Stories

Die Seiten unter `/de/stories` laufen über ein eigenes Layout und nutzen die Bausteine dieser Datei (E-107, E-121). Dazu kommen nur die zwei Punkte unten und, für die Übersicht, der Abschnitt „Stories-Magazin“ (E-291). Weitere eigene Farben, Größen oder Abstände gibt es nicht.

### Lagune-Leiste (Stories-Layout, nur Stories-Seiten)
4 px hohe Leiste über dem Kopf, gefüllt mit `--gradient-lagune`.

Tokens: `--gradient-lagune` aus `tokens.css`. Die Höhe von 4 px ist ein fester Wert, kein Token.

Nur auf den Stories-Seiten, über deren eigenes Layout. Der Kopf des Shops bleibt unverändert. Braucht das Layout einen Einhängepunkt am Kopf, kommt er aus dem Shop (8070).

### Lesetext lang (Stories-Beitrag, Lesespalte)
Fließtext eines Beitrags in 18/30.

Tokens: `--sf-text-long` (1.125rem, 18 px) und `--sf-leading-long` (1.667, 30 px bei 18 px), beide in `sf-bruecke.css`. Alle übrigen Größen der Stories-Seiten laufen über die vorhandenen `--sf-text-*`, neue Stufen gibt es nicht.

## Stories-Magazin (Übersicht `/de/stories`, E-291, E-292)

Grundlage ist die Bauvorgabe Stories-Magazin v1 von Claude Design vom 03.12.2026, gewählt am Bild (E-226). Maße stammen nur aus ihr, die SEO-Vorgaben aus der FREIGABE von CC-SEO zu S-M1 (8037). Die vier Kategorieseiten und die Artikel bleiben, wie sie sind. Kopf und Menüzeile bleiben (E-227), die Lagune-Leiste bleibt.

### Aufbau

| Nr | Abschnitt | Kennung | Baustein aus dem Shop | Neu daran |
|---|---|---|---|---|
| 1 | Titel | | `.sl-hf.on-media` mit `.eyebrow`, `.display`, `.lead`, `.sl-hf-cta`, `.sl-sprung` | Bild statt Film, Logo oben links, Schleier von oben, Autorenzeile |
| 2 | Leitsatz | | Fläche `surface-brand` wie `.sl-rateband` | ein Satz |
| 3 | Real Life Stories | `#real-life` | `.railhead`, `a.sl-ucard.on-media`, `.pill.warm`, `.lnk` | Mosaik |
| 4 | Surface Expert Talk | `#expert-talk` | `.band-deep`, `.eyebrow`, `.h1`, `.btn.secondary.on-dark` | geteiltes Band, Bild randlos |
| 5 | Lifestyle | `#lifestyle` | `.railhead`, `ul.bahn.sl-uc`, `a.sl-ucard` | nichts |
| 6 | Bilderwand | `#bilderwand` | `.band-sand`, `.railhead`, `.lnk` | Mosaik aus Quadraten |
| 7 | Alle Stories | `#alle` | `.railhead`, `ul.famswitch.sl-reiter`, `.btn.secondary` | Karte mit Bild 3:2 |
| 8 | Abschluss | | wie heute, danach `.ftr-band` und Fuß (E-269) | nichts |

Entfallen in der Übersicht: Seitenkopf nach V19 mit Pillen, Raster der Liste, Zitat-Band.

### Titel
- Die `h1` ist das Logo, `alt` wie heute. Der Kurztitel der Titelstory ist `h2` im Aussehen `.display`. Dachzeile, Leitzeile und Autorenzeile sind keine Überschrift.
- Höhe aus `.sl-hf`: 732 bei 1280 mal 900, 600 bei 1024 mal 768, 820 bei 768 mal 1024, 660 bei 390 mal 844.
- Logo 477 mal 72 ab 768, darunter volle Breite.
- Titel `.display` 72/76 bei 1280, 64 bei 1024, 44/48 bei 768 und darunter.
- Hinter dem Logo der Schleier von oben: `--sf-abdunklung-kopf`, Höhe `--sf-abdunklung-kopf-h`, an der Oberkante, ohne Klickfläche. Die Abdunklung unten kommt aus `.sl-hf`. Erprobt ist der Schleier von oben erst an einem Bild, an einem hellen Bild nicht.
- Die Unterzeile ist kurz, höchstens rund 110 Zeichen.
- „Story lesen“ ist der einzige Hauptknopf im ersten Bild, daneben „Alle Stories“ als Zweitknopf zu `#alle`.
- Das Titelbild ist ein `img` in `picture`, mit Vorrang geladen, `sizes="100vw"`, feste Maße. Zuschnitt je Breite über den Brennpunkt des Bildes: unter 768 3:5, von 768 bis 1023 1:1, ab 1024 7:4. Alle Bilder darunter laden verzögert.
- Die Titelstory ist die gekennzeichnete, sonst die neueste. Sie steht nicht noch einmal in ihrer Rubrik.

### Sprungkacheln
- `nav.sl-sprung` im Titel, je Rubrik und für „Alle Stories“ eine Kachel, unter 1024 seitlich zu schieben wie auf der Startseite.
- Echte Links auf die Kennungen oben, ohne Parameter, ohne eigenen Zustand, sie gehen ohne Skript.

### Leitsatz
Ein Satz auf `surface-brand`, Gewicht 300, Schrift `ink`, 24/32, ab 768 28/36, 84 hoch bei 1280. Er steht genau einmal auf der Seite.

### Rubriken
- Jede Rubrik hat eine `h2`, darüber ein kurzer Strich in `--marker`, `--sf-space-6` breit (32 px), `--border-rule` hoch, `--space-3` Abstand.
- **Real Life Stories:** Kopf mit Wegweiser „Alle Stories ansehen“ zu `#alle`. Jede Kachel ist ein einziger Link, unten auf dem Bild die Kategorie als warme Pille, der Titel in Gewicht 300 (groß 44, klein 24), bei der großen Kachel der Vorspann, Wegweiser „Story lesen“. Schleier und Schriftschatten wie `.sl-ucard`.

| Breite | Große Kachel | Kleine Kacheln |
|---|---|---|
| 1280 | 663 mal 616, links, über zwei Zeilen | je 473 mal 296, rechts übereinander |
| 1024 | 528 mal 495 | je 377 mal 236 |
| 768 | 689 mal 430, volle Breite | je 332 mal 332, nebeneinander |
| 390 | 350 mal 438 | je 350 mal 438, untereinander |

- Mit zwei Stories zwei gleich große Kacheln nebeneinander, mit einer eine Kachel in voller Breite, 16:10.
- **Surface Expert Talk:** Band in `surface-deep` ohne Innenabstand. Ab 1024 zwei gleiche Hälften, links das Bild randlos, mindestens 600 hoch, rechts Dachzeile in `on-deep-accent` (als `h2` im Aussehen der Dachzeile), Zitat als `blockquote.h1`, Name mit Rolle, Knopf. Darunter gestapelt, Bild 4:3 oben. **Hier sprechen nur echte Menschen, nie die erfundenen Figuren (E-292).** Zum Start gibt es kein Gespräch, der Abschnitt entfällt.
- **Lifestyle:** Kacheln 4:5 im Baustein `ul.bahn.sl-uc` ohne Änderung: 272 mal 340 bei 1280, 214 mal 268 bei 1024, unter 1024 eine Bahn zum Schieben, 280 mal 350 bei 390. Mit weniger als vier Stories behalten die Kacheln ihre Breite, die Zeile bleibt links.
- Titel in Mosaik und Lifestyle sind keine Überschriften.

### Bilderwand
- Fläche Sand, Kopf mit `h2` und Wegweiser zum eigenen Konto bei Instagram.
- Neun Quadrate: sechs Spalten ab 768, darunter drei, Lücke 8. Das erste Bild belegt zwei mal zwei Felder. Kleines Feld 187 bei 1280, 148 bei 1024, 108 bei 768, 111 bei 390.
- Jedes Bild ist ein Link zum Beitrag. `alt` aus dem Beitragstext, fehlt er, heißt der Link „Beitrag auf Instagram ansehen“. Bei Zeiger wächst das Bild leicht (1,03, `--sf-dur-slow`, `--sf-ease-out`), bei reduzierter Bewegung nicht.
- Die Beiträge holt der Server, die Bilder liefert der Shop selbst, kein Widget und kein fremdes Skript (E-291 Punkt 5). Regeln der Bildroute in `contracts/ROUTEN-UND-SEO.md`.

### Alle Stories
`h2`, darunter die Reiter Alle, Praxis, Geräte, Modern Workplace, Einblicke als Links auf die Adressen von heute. Karten in drei Spalten ab 768, darunter eine: Bild 3:2, Etikett und Datum, Titel 24/32 als `h3`, Vorspann. Darunter „Mehr Stories laden“ als Zweitknopf.

### Leere Rubrik
**Hat eine Rubrik keinen Inhalt, entfallen Abschnitt, Kennung und Sprungkachel gemeinsam.** Kein Sprung ins Leere, kein Platzhalter, kein Ladebalken. Das gilt auch für die Bilderwand bei weniger als neun Bildern oder ohne Stand von Instagram, die Seite antwortet normal.

### Apricot
Nur an vier Stellen: Hauptknopf im Titel, Kategorie als warme Pille, kurzer Strich über den Rubriken, Dachzeile des Expert Talk. Pille und Strich sind eine Ausnahme für diese Seite (E-291, DESIGN.md).

### Text
„Real Life Stories“ bleibt als Name. Dass die Figuren erfunden sind, steht in der Fußnote des Blogs, als Text im HTML. Keine Auszeichnung als Bewertung oder Kundenstimme (E-291 Punkt 6).

## Zubehörseiten (E-286, E-287, E-290, E-294)

Übersicht `/de/zubehoer` und Detailseite `/de/zubehoer/{slug}`. Grundlage ist die Design-Vorgabe Zubehörseiten v1 von Claude Design vom 04.12.2026 mit den vom Master angenommenen Abweichungen 1 (ohne Bild kein Symbol) und 3 (US-Hinweis entfällt bei kleinen Bildern) und den fünf Festlegungen aus der Design-FREIGABE (8319). Dieser Abschnitt regelt das Aussehen. Adressen, Index, Kanonik, Sitemap und strukturierte Daten stehen in `contracts/ROUTEN-UND-SEO.md`, Abschnitt „Zubehörseiten“, die Daten in `contracts/DATA-CONTRACT.md`.

Kein neuer Baustein, kein neues Token. Die Seiten setzen Bausteine zusammen, die es im Shop schon gibt. Maße, die es dort noch nicht gab (Farbpunkte, Abstände am Bildhinweis, 24 unter der H2 einer Gruppe, 720 für den Kopf ohne Bild), kommen aus dem 4er Raster, feste Werte, kein Token. Nur die Gewichte 300, 400 und 600, nichts unter 12 px Schrift, Trefferflächen mindestens 44.

### Übersicht

| Von oben | Baustein | Festlegung |
|---|---|---|
| Brotkrume | `nav.wrap.pk-krumen` | Start, Zubehör |
| Seitenkopf | `header.wrap.sl-seitenkopf` | H1 `.h1`, 16 darunter die Einleitung als `p.lead`, Breite wie auf `/de/geraete`. Kein Bild, keine Fläche, kein Etikett über der H1 |
| Sprungleiste | `nav.wrap` mit `ul.famswitch.sl-reiter` | die Gruppen als Sprungmarken, kein Filter, kein gewählter Zustand. Am Handy seitlich wischbar |
| Gruppe, je Art | `section.wrap` | H2 `.h2`, 24 darunter das Raster. Eine leere Gruppe entfällt |
| Raster | `ul.sl-mk-raster` | drei Spalten ab 1024, zwei ab 768, darunter eine. In jeder Gruppe stehen Karten mit Bild vor Karten ohne Bild |
| Seitenende | Fußnoten, `.ftr-band`, Fuß | nach E-269. **56 zwischen der letzten Textzeile und dem Slogan-Band, auf jeder Breite** |

Keine Fläche in Sand oder Blau, kein Aufmacher, kein Apricot.

### Zubehörkarte (`.sl-mk`, Übersicht und „Auch passend“)

Die Modellkarte ohne Fakten und ohne Knöpfe. Ihre Teile sind Spuren einer Reihe (W1), die Linien halten über die Reihe, auch neben einer Karte ohne Bild.

| Von oben | Festlegung |
|---|---|
| Bildfeld `.sl-mk-bild` | 5:4, Fläche `surface-raised`, Bild mittig mit `object-fit: contain`, kein Innenrand, kein Rahmen, kein Schatten |
| Bildhinweis | nur bei US-Bildern, siehe „Hinweise“ |
| Name | `h3.title` mit Link, 18/24, Gewicht 600, 20 unter dem Bildfeld |
| Farbpunkte | nur bei mehr als einer Farbe: Quadrate 16 mal 16, Radius 4, Rand 1 px `control-border`, Abstand 8, 12 unter dem Namen. Anzeige, kein Bedienelement, die Farbnamen stehen als Text für Screenreader dabei |
| Rate im Fuß | `.price` 16/24 „ab … im Monat“, darunter `.micro` mit der Einheit wie auf der Modellkarte. Die kleinste Rate über die Farben (E-287 Punkt 4) |

Kein Knopf, kein Pfeilfeld, kein Etikett, kein Beschreibungssatz. Bild und Name führen zum Teil. Zeiger und Fokus wie bei der Modellkarte, keine eigene Bewegung.

### Detailseite

| Von oben | Baustein | Festlegung |
|---|---|---|
| Brotkrume | `nav.wrap.pk-krumen` | Start, Zubehör, Teil |
| Kaufblock | `section.wrap.sl-kauf` | ab 1024 zwei Spalten, links Bild, rechts Text, der Text klebt wie auf der Modellseite. Darunter einspaltig, Bild zuerst |
| Bildspalte | `.sl-kauf-galerie` | Bühne `.sl-kauf-buehne` 1:1 auf `surface-raised`, Bildhinweis darunter. Blätterpfeile und Daumen nur ab zwei Ansichten. Farbwahl `.sw` 44 mal 44 als echte Links, nur bei mehr als einer Farbe |
| Textspalte | `.sl-kauf-text` | H1 `.h1`, Kurzsatz als `p.lead`, Rate als `.figure-xl` „ab …“ mit der Einheit in `.small`, dann Knopf und Hinweise. Kein Etikett über der H1 |
| Das Wichtigste | `section.wrap.sl-pd-abschnitt` | H2 `.h1`. Langtext als Lesetext, höchstens 720 breit. Merkmale mit Titel und Satz als `ul.sl-vorteile`, einzelne Zeilen als schlichte Liste in der Lesespalte |
| Technische Daten | `table.sl-dbl` | eine Tabelle, höchstens 720 breit, Aufbau wie auf der Modellseite. Nur mit Inhalt |
| Passt zu | `ul.sl-passt-reihe` mit `a.sl-passt-karte` | je Modell eine Kachel: Name, Rate, Bild des Modells, Wegweiser zur Modellseite. Passt das Teil zu allen, steht statt der Kacheln ein Satz mit `.lnk` zu `/de/geraete`. Ohne Passungsangabe entfällt der Abschnitt (`contracts/ROUTEN-UND-SEO.md`) |
| Häufige Fragen | `ul.sl-faq` mit `li.exp` | höchstens 720 breit. „Alle aufklappen“ erst ab drei Fragen |
| Auch passend | `ul.sl-mk-raster` | Zubehörkarten, höchstens drei |
| Seitenende | Fußnoten, `.ftr-band`, Fuß | nach E-269 |

Keine Kapitelleiste. Auf der Seite steht genau ein Knopf in Apricot, der im Kaufblock.

### Knopf im Kaufblock („Mit Gerät anfragen“)

`.btn.primary`, 48 hoch, Breite nach Inhalt, linksbündig, auch am Handy. Er steht unter der Rate und in jedem Zustand an derselben Stelle. Zubehör gibt es nur an einem Gerät (E-287), die Regeln zu Weg und Vorwahl stehen in `contracts/BAUSTEINE.md`.

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Ein Modell oder passt zu allen | kein passendes Gerät im Warenkorb | Der Knopf ist ein Link mit Wegweiser-Pfeil. Darüber das Hinweisfeld `.pk-note`: Fläche `surface-raised`, Polster 16, Symbol 20, Satz in `.small`, 12 Abstand zum Knopf. Ohne Satz in den Texten entfällt das Feld |
| Mehrere Modelle | kein passendes Gerät im Warenkorb | Hinweisfeld wie oben. Der Knopf trägt einen Winkel statt des Pfeils und `aria-expanded` und klappt darunter die Liste „Zu welchem Gerät?“ auf: Breite der Textspalte, je Modell eine Zeile mit mindestens 56 Höhe, feine Linie, Name 14/20 mit Gewicht 600 links, Pfeil rechts. Sie schiebt den Inhalt darunter, kein Dialog, keine Abdunklung, Bewegung wie bei `.exp` |
| Passendes Gerät im Warenkorb | Warenkorb | „In den Warenkorb“ legt das Teil zu diesem Gerät. Statt `.pk-note` eine Zeile `.small`, zu welchem Gerät es kommt |
| Hinzugefügt | nach dem Klick | Knopf gesperrt, darunter eine Statuszeile mit `role="status"` und ein `.lnk` zum Warenkorb |

### Hinweise zur US-Tastatur und zu anderen Sprachen

| Hinweis | Gehört zu | Ort und Aussehen |
|---|---|---|
| US-Tastatur (`zubehoerSeite.hinweisUs`) | Bild | direkt darunter, linksbündig, nie auf dem Bild, nicht als Etikett, nicht im Alt-Text. Unter der Bühne `p.small` in `ink-muted`, 12 Abstand, vor Daumen und Farbwahl. Unter dem Bildfeld der Karte und in der Kachel „Passt dazu“ `.micro` in `ink-subtle`, 8 Abstand |
| Andere Sprachen (`zubehoerSeite.andereSprachen`) | Entscheidung | im Kaufblock direkt unter dem Knopf, `p.small` in `ink-muted`, 16 Abstand, ohne Symbol und ohne Kasten. Nur bei Surface Pro Type Covern (E-287 Punkt 8) |

Der US-Hinweis steht überall, wo ein US-Bild ab etwa 160 Kantenlänge zu sehen ist. In der Vorschau im Warenkorb und in Zeilen unter 100 entfällt er (Abweichung 3).

### Bilder

- Nur Produktfotos aus `images.json`: freigestellt, transparent, quadratische Leinwand (`contracts/IMAGES.md`). Gezeigt wird die Leitansicht, die erste vorhandene Ansicht.
- Die Fläche dahinter ist immer `surface-raised`, auch bei hellen Teilen. Ein Bild mit weißem oder grauem Grund geht nicht live (E-289).
- Nie beschneiden, hochrechnen, drehen oder spiegeln. Kein Schatten und kein Rahmen aus dem CSS.

| Platz | Feld | Bild bei 1280 | Bild bei 375 | Quellen |
|---|---|---|---|---|
| Karte | 5:4 | Feld 365 mal 292, Bild 292 | Feld 335 mal 268, Bild 268 | 160, 400, 800 |
| Bühne | 1:1 | 635 | 335 | 800, 1200, mehr wo vorhanden. Als Leitbild sofort geladen |
| Daumen | 1:1 | 64 | 64 | 160 |
| Kachel „Passt zu“ und „Passt dazu“ | frei | 230 mal 150 | wie die Kachel im Shop | 160, 400, 800 |

### Ohne Bild (Abweichung 1, E-294)

**Die Bildfläche bleibt leer: kein Symbol, kein Ersatzbild.** Nie das Bild einer anderen Farbe oder eines anderen Teils, auch eine Zweitfarbe ohne eigenes Bild zeigt keines. Ein geerbtes Bild, das nicht den Lieferumfang zeigt, etwa ohne den beiliegenden Stift, zählt als kein Bild.

| Platz | Aussehen |
|---|---|
| Karte und Kachel | Das Bildfeld bleibt, flach in `surface-raised`, ohne Etikett, ohne Symbol und ohne Text (`.slot-leer`, `DESIGN.md`) |
| Detailseite | Die Bildspalte entfällt ganz, keine leere Bühne. Der Kopf steht einspaltig, Textspalte links, höchstens 720 breit, gleiche Folge und Abstände. Die Farbwahl rückt unter den Kurzsatz |
| Warenkorb und Zeilen | Zubehör-Symbol als Platzhalter (E-287 Punkt 5), nur hier |

### Rhythmus und Abstände

| Maß | 1280 | 1024 | 768 | 375 |
|---|---|---|---|---|
| Seitenrand | 40 | 40 | 32 | 20 |
| Seitenkopf oben, unten | 64, 64 | 64, 64 | 48, 64 | 32, 64 |
| H1 | 44/52 | 44/52 | 39/46 | 32/38 |
| H2 der Gruppe | 32/40 | 30/37 | 28/34 | 24/30 |
| Über jeder Gruppe | 64 | 64 | 48 | 32 |
| Spalten, Kartenbreite | 3, 365 | 3, 288 | 2, 328 | 1, 335 |
| Spaltenabstand | 32 | 32 | 32 | entfällt |
| Unter jeder Karte | 40 | 40 | 40 | 40 |
| Seitenende der Übersicht bis Slogan-Band | 56 | 56 | 56 | 56 |
| Kaufblock oben, unten | 32, 56 | 32, 56 | 32, 56 | 32, 56 |
| Kaufblock Spalten | 635 und 453, Abstand 72 | 500 und 357, Abstand 72 | eine, Abstand 64 | eine, Abstand 64 |
| Abschnitt der Detailseite oben | 56 mit feiner Linie | 56 | 56 | 56 |

Unter der H2 eines Abschnitts der Detailseite 32. In der Textspalte: 16 zwischen H1 und Kurzsatz, 24 über der Rate, 16 bis zum Hinweisfeld oder Knopf, 16 unter dem Knopf.

### Reihenfolge in Kacheln und Listen

**Teile mit ausdrücklicher Passung zum Modell stehen vor Teilen, die zu allen passen.** Ausdrücklich heißt, die Passung des Teils nennt das Modell (Rangfolge von `passt_zu` und `fits` in `contracts/DATA-CONTRACT.md`), nicht „alle“. Das gilt für die Kacheln „Passt dazu“ der Modellseiten, für „Wird oft dazubestellt“ (innerhalb jeder Art) und für die Zubehör-Links der Reihenseite. Gibt es kein ausdrücklich passendes Teil, steht eines, das zu allen passt. Ob ein Teil ein Bild hat, ändert die Auswahl nicht (E-294).

### Nachbarstellen

| Stelle | Festlegung |
|---|---|
| „Wird oft dazubestellt“ im Konfigurator (`contracts/VARIANTEN.md`) | Zeilen ohne Bilder, sechs Teile sichtbar, darunter der Ausklapper als Zeile in voller Breite der Gruppe, 56 hoch, 14/20 mit Gewicht 600, Winkel rechts, kein Knopf in Apricot, keine Pille. Ein vorgewähltes Teil kündigt eine Hinweiszeile über der Liste an, gebaut wie `.bst-note` |
| „Details“ in diesen Zeilen | Textlink in eigener Zeile unter dem Teilenamen, wählt nichts an. **Trefferfläche 44, darunter 12 bis zur Trennlinie, ohne Überlappung mit der Zeile des Hakens.** Die 12 zählen ab der Trefferfläche, nicht ab dem sichtbaren Text |
| Zubehörabschnitt der Reihenseite | **„Alles Zubehör ansehen“ zuerst und allein in seiner Zeile. Darunter die Links der Teile, je 44 hoch ohne Überlappung, 32 Abstand in der Zeile.** Seit E-297 ist „Alles Zubehör ansehen“ ein Knopf der zweiten Stufe und die Links der Teile stehen als Liste ohne Unterstrich („Knopf oder Link“, R2a und R5). Reihenfolge, Höhe und Abstand bleiben. Die Namen der Teile stehen links bündig mit Überschrift und Knopf, dafür wird der linke Innenabstand von `.btn.text` ausgeglichen (Design-Abnahme 16239696 an 8357, N6) |
| Warenkorb | Zubehörbild freigestellt auf `surface-raised`, so groß wie das Gerätebild |
| Kachel „Passt dazu“ der Modellseiten | wie die übrigen Kacheln, ein US-Bild mit Bildhinweis |

## Seite Managed Workplace und „Lizenz vorhanden“ (E-288, E-289, E-295)

Stand 07.12.2026, abgelesen aus dem Shop auf `main` nach U10, U10b und U10c (8320). Grundlage sind die Design-FREIGABEN 16229870 und 16233899 an 8320. Dieser Abschnitt regelt Aussehen und Zustände. Wann was wählbar ist, steht in `contracts/BAUSTEINE.md`, das Feld und die Antwort des Endpunkts in `contracts/ANFRAGE.md`, Abschnitt 2.1. Texte kommen aus den Inhaltsdateien des Shops, nie aus dem Code. Kein neues Token.

### Seite `/de/leistungen/managed-workplace`

Nach dem Kopf der Produktseite in fester Folge: Problem, Ablauf, „Wir und Sie“, Zwei Wege, Sicherheit, Updates, Team, Voraussetzungen, Warum, „Passt zu jedem Surface“, Fragen, Fußnoten, dann das Seitenende nach E-269: Slogan-Band und der Abschluss als dunkles Stück (`.sl-abschluss`) mit einem Knopf in Apricot. Jeder Abschnitt hat eine H2, Karten, Schritte und die beiden Modelle haben H3. Alle Texte stehen im ersten HTML, die Schaubilder sind HTML-Text, ihre Linien und Kreise sind reine Gestaltung. Keine eigene Bewegung.

### Ablauf in Schritten (`ol.sl-mw-ablauf`)

Eine geordnete Liste auf Sand. Je Schritt eine Nummer im Kreis (40 mal 40, 1 px `--sf-ink`, für Screenreader ausgeblendet), H3, Satz in `--sf-ink` und, wo es ein Ziel gibt, ein `.lnk` mit mindestens 44 Trefferfläche. Die Linie zwischen den Kreisen ist 1 px in `--sf-ink`.

| Breite | Aussehen |
|---|---|
| unter 1200 | untereinander, Kreis links, Text rechts, 16 Abstand dazwischen, 32 unter jedem Schritt, die Linie läuft senkrecht |
| ab 1200 | fünf Spalten nebeneinander, Kreis über dem Text, die Linie läuft waagerecht |

Die Schwelle 1200 ist das Soll aus der Design-FREIGABE 16229870. Stand 08.12.2026: Auf `main` stehen die Schritte noch ab 1024 nebeneinander, die Umstellung ist U10d (8348, Shop-PR 124, offen).

### Tabelle „Wir und Sie“ (`table.sl-mw-tab`)

Eine echte Tabelle mit den Spalten Aufgabe, Wir und Sie, dieselbe für alle Breiten. Spalten- und Zeilenköpfe bleiben auch dann Tabellenköpfe, wenn die Anzeige gestapelt ist. Text 14/20, die Aufgabe als Zeilenkopf 16 groß, Köpfe mit Gewicht 600.

| Breite | Aussehen |
|---|---|
| ab 768 | Spalten 28, 36 und 36 Prozent, 2 px `--sf-ink` unter der Kopfzeile, 1 px `--line` unter jeder Zeile, 16 oben und unten |
| unter 768 | je Aufgabe ein Block mit 1 px `--line` darüber und 16 Innenabstand. Die Aufgabe steht als Titel mit Gewicht 600, darunter „Wir“ und „Sie“ als Zeilen, der Spaltenname in `--ink-muted` in 40 Breite davor. Die Kopfzeile ist nur für Screenreader da |

### Schaubild „Zwei Wege“ (`.sl-mw-wurzel`, `ul.sl-mw-wege`)

Oben die Wurzel als Feld in `--surface-deep` mit Schrift `--on-deep`, 14/20, Gewicht 600, so breit wie ihr Text. Darunter je Modell ein Kasten mit 1 px `--sf-ink`, 24 Innenabstand, H3 und Satz. Kein Link, kein Knopf, nichts wählbar.

| Breite | Aussehen |
|---|---|
| unter 768 | Kästen untereinander, 32 eingerückt, 16 Abstand. Die Linie läuft links hinunter, ein Stich führt zu jedem Kasten |
| ab 768 | Wurzel mittig, die Linie verzweigt sich zu zwei Kästen nebeneinander |

### Angabe „Lizenz vorhanden“ (`.bst-lizenz`, Ausstattung)

Eine Checkbox direkt in der Zeile Microsoft 365 Business Premium, eingerückt um 36, mit dem Wort „Lizenz vorhanden“ in `.small`, mindestens 44 hoch. Darunter eine Erklärung in `.micro`, `--ink-muted`, höchstens 60 Zeichen breit, sie nennt Managed Workplace oder, ohne Managed Workplace, Copilot. Die Checkbox ist über `aria-describedby` mit der Erklärung verbunden, Fokus mit `--focus-ring`.

| Zustand | Auslöser | Aussehen |
|---|---|---|
| Nicht angeboten | an diesem Gerät braucht nichts Gewähltes die Lizenz und die Angabe ist nicht gesetzt | die Checkbox fehlt ganz |
| Angeboten | Managed Workplace gewählt, oder Copilot ohne Business Standard | Checkbox leer, nie vorausgewählt |
| Gesetzt | Klick | Haken, Business Premium ist abgewählt, Managed Workplace und Copilot bleiben gewählt. Es entsteht keine Lizenzrate |
| Zurückgenommen | Klick auf die gesetzte Checkbox | braucht noch etwas die Lizenz, wählt der Shop Business Premium wieder mit (E-187) |
| Entfallen | Business Premium wird gewählt, oder weder Managed Workplace noch Copilot ist mehr gewählt | die Angabe ist weg |

Wo die gesetzte Angabe danach steht, immer an der Geräteposition:

| Ort | Aussehen |
|---|---|
| „Ihre Auswahl“ in der Ausstattung | Zeile in `.micro`, `--ink-muted`, unter dem Gerätenamen |
| Warenkorb, Kontaktdaten, Schnellansicht | `.lizenz-hinweis`: Haken 16, 6 Abstand, kurzer Satz in `.micro`, `--ink-muted`, 4 darüber |
| Prüfen und Bestätigung | `.lizenz-hinweis` mit dem Satz zur Anfrage |

In der Schnellansicht nach dem Hinzufügen von Managed Workplace oder Copilot steht „Lizenz vorhanden“ als Knopf der zweiten Stufe (`.btn.secondary`, R2c, E-298) bei der mitgewählten Lizenz und im Hinweis nach deren Abwählen. Nach dem Klick geht der Fokus auf den Titel der Schnellansicht.

### Zustand „Wahl entfallen“ (`.bst`, `.bst-cond`)

Wird die Lizenz abgewählt, die Managed Workplace oder Copilot voraussetzen, und ist „Lizenz vorhanden“ nicht gesetzt, entfallen diese Zeilen.

| Teil | Aussehen |
|---|---|
| Entfallene Zeile | wie nicht gewählt: Kästchen leer, kein Rahmen in `--sf-accent`, keine Fläche `--surface-raised`, keine Mengenwahl. Kein eigenes Aussehen für „entfallen“ |
| Hinweiszeile | an der abgewählten Lizenzzeile, `.micro`, `--ink-muted`, `role="status"`, eingerückt um 36, ab 768 um 56 |
| „Lizenz vorhanden“ in der Hinweiszeile | Knopf der zweiten Stufe (`.btn.secondary`, R2c, E-298), mindestens 44 Trefferfläche. Er stellt die entfallene Wahl wieder her, setzt die Angabe, die Lizenz bleibt abgewählt, der Fokus geht auf die Checkbox |

Rahmen und Fläche wechseln mit der Bewegung der Bausteinzeile (`--sf-dur-base`), bei reduzierter Bewegung sofort. Beurteilt wird der Zustand nach dem Ende der Bewegung.

### Bild statt Symbol bei Lizenzen und Leistungen (E-295)

**In „Ihre Auswahl“, im Warenkorb und auf „Prüfen“ steht zuerst das Hauptbild des Bausteins aus `images.json` (Block `bausteine`, `contracts/IMAGES.md`). Das Symbol der Art ist nur der Ersatz, wenn die Zuordnung fehlt.** Das Kästchen behält Größe und Platz, die Textkante bleibt, das Bild steht mit `object-fit: contain` auf `--surface-raised` und trägt keinen Alt-Text, der Name steht daneben.

| Ort | Kästchen | Ersatz |
|---|---|---|
| „Ihre Auswahl“ in der Ausstattung | 32 mal 32 | Symbol 16 |
| Kontaktdaten, Prüfen und Bestätigung | 32 mal 32 | Symbol 16 |
| Zusatzzeile im Warenkorb | 40 mal 40 | Symbol der Art |

E-295 nennt 32. Im Warenkorb ist das Kästchen im Shop 40 groß und war es schon vor dem Bild (live gemessen am 07.12.2026, 16234211 an 8320).

## Sammelzeilen

Prototyp-Hülle, kein Baustein: `.bar`, `.bar-title`, `.barlbl`, `.tabs`, `.tab`, `#stage`, `.devlabel`, `.phone`, `.frame`, `.desk`, `.browserbar`, `.wdots`, `.url`.

Reine Hilfsklassen und Zustandsträger ohne eigene Gestalt, jeweils beim Träger beschrieben: `.cfg`, `.solid`, `.onlight`, `.n`, `.tx`, `.s`, `.d`, `.first`, `.last`, `.on`, `.off`, `.go`, `.emp`, `.locked`, `.low`, `.ok`, `.out`, `.ic-pause`, `.ic-play`, `.paused`, `.pulse`, `.flash`, `.hide`, `.hr`.

Innenteile von `.scene`, im Surface-Zweig `display:none`: `.scene-art`, `.kb`, `.sc-grain`, `.sc-light`, `.sc-desk`, `.sc-window`, `.sc-person`, `.body`, `.lap`, `.lap2`, `.p1`, `.p2`, `.sc-table`, `.sc-cup`, `.sc-note`, `.sc-mockwrap`, `.mock-screen`, `.mock-base`.

Im CSS oder JS vorhanden, im Surface-Zweig nicht gerendert: `.hero`, `.scrim`, `.hero-in`, `.hero-sl`, `.hero-sl-in`, `.hero-sl-media`, `.hero-anchor`, `.u`, `.hero-facts`, `.fx`, `.fx2`, `.fx3`, `.fx4`, `.morph`, `.story`, `.stories`, `.story-in`, `.story-q`, `.story-a`, `.story-dev`, `.shelf-row`, `.sw-note`, `.badge`, `.bigrate`, `.ftr-contact`, `.slogan`, `.done-ico`, `.sc-hero`, `.overhero`, `.ondark`, `.tier-detail`, `.rcfg`, `.dd`. Funktionen ohne Aufruf im Surface-Zweig: `heroSurface()`, `stageB2()`, `moodBand()`, `inspTeaser()`, `islot()`, `recomputeRef()` ohne Wirkung. Attribute `data-ad`, `data-radd`, `data-ru`: kein Element im Render. `data-mess`, `data-mess-*`: am Markup vorhanden, kein Handler im Prototyp.

#### Prototyp-Schalter und ihre Zustände

| Schalter | Wert | Wirkung | Beschrieben bei |
|---|---|---|---|
| Bestand | normal | `t.bestand` | Verfügbarkeit, Typkarte |
| Bestand | knapp | `min(bestand, 3)` | Verfügbarkeit, Typkarte, Menge |
| Bestand | Einzelstücke | 1 je Typ mit Bestand | Verfügbarkeit, Typkarte, Konflikt-Dialog |
| Bestand | ein Typ vergriffen | Typ `weg1` ist 0, Produkt-Tab zeigt ihn | Typkarte, Produktspalte |
| Bestand | alles vergriffen | Alle 0 | Refurbished-Band, Hinweis geprüfte Geräte, Leerzustand, Produktspalte, Alternativen-Dialog |
| Stripe | Zahlung gelingt | `state.stripeFail` falsch | Abo aktiv |
| Stripe | Abbruch | `state.stripeFail` wahr | Stripe-Abbruch |
| Bausteine | alles verfügbar, Copilot bedingt, Dock ohne Preis, Zubehör geprüfte Geräte nicht verfügbar | `state.bstMode` | Bausteinzeile |
| Ansicht | Desktop, Mobil | `.desk` oder `.phone`, Schirmbreite gemessen 1398 und 372 px | Breakpoints, Hero |

