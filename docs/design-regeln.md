# Design-Regeln für alle Web-Projekte

Gilt für Nox-Dashboard, Mac-App-Web, Praxis-Webseite, Personalkosten-App, Körperformen-Webseite und Bauwerk-Seiten. Die Hausregeln des jeweiligen Projekts gehen vor (Nox: Apple-Look in `CLAUDE.md`). Herkunft: Semihs Design-Videos vom 16.12.2026 (`/mnt/project-files/nox/tiktok-design-liste-2026-12-16.md`).

Was `tools/design-pruefung.mjs` prüft, steht in der Spalte „Prüfung“. Der Rest wird an den Screenshots angesehen.

## Handy und Formulare

| Regel | Prüfung |
|---|---|
| Eingabefelder mindestens 16 px Schrift, sonst zoomt das iPhone beim Antippen | Fehler „Handy“ |
| Zahlen mit `inputmode="numeric"` oder `"decimal"`, Telefon mit `type="tel"`, E-Mail mit `type="email"` | Warnung „Handy“ |
| SMS-Codes mit `autocomplete="one-time-code"`, in Gruppen anzeigen | Warnung „Handy“ |
| Hover nur in `@media (hover: hover)`, sonst bleibt er nach dem Tippen hängen | Warnung „Handy“ |
| Menüs, Blätter und Dialoge mit `overscroll-behavior: contain` | Warnung „Handy“ |
| `touch-action: manipulation` auf Knöpfen, `enterkeyhint="send"` im Chat | ansehen |
| Karussells mit `scroll-snap`, Höhe mit `100dvh` statt `100vh` | `100vh`: Warnung „Feinschliff“ |
| Formular lobt sofort (Häkchen, sobald ein Feld passt), Fehler erst beim Verlassen oder Absenden | ansehen |

## Schrift

| Regel | Prüfung |
|---|---|
| Zahlen in Listen, Tabellen und Beträgen mit `font-variant-numeric: tabular-nums` | Warnung „Feinschliff“ |
| Auf Deutsch „…“ statt gerader Anführungszeichen | Warnung „Feinschliff“ |
| Fette Reiter verschieben nichts (Breite vorher reservieren) | ansehen |
| Text in Knöpfen wirklich mittig (`text-box: trim-both cap alphabetic`, wo unterstützt) | ansehen |
| Überschriften mit `clamp()`, Kartentitel höchstens zwei Zeilen | ansehen |
| Lange Dateinamen in der Mitte kürzen („Lohnjournal_…_2026.pdf“) | ansehen |

## Form und Farbe

| Regel | Prüfung |
|---|---|
| Innerer Radius = äußerer Radius minus Abstand | ansehen |
| Rahmen halbtransparent statt grau | ansehen |
| Farben und Verläufe in OKLCH (`in oklch`) | ansehen |
| Im Dunkeln Tiefe durch hellere Flächen, nicht durch Schatten oder Glow | Nox: Fehler „Apple-Look“ bei Glow |
| Symbolstrich passt zur Schriftstärke | ansehen |
| Weniger Kästen in Kästen | ansehen |
| Zwei ruhige Farben plus eine Akzentfarbe, die den Blick führt (nicht für Nox, dort Cyan) | ansehen |

## Bewegung

| Regel | Prüfung |
|---|---|
| Nur `transform` und `opacity` animieren, nie Breite, Höhe, Abstand, Lage | Warnung „Bewegung“ |
| Einblenden ab Größe 0,97 statt 0, gedrückter Knopf 0,97 | ansehen |
| Bestätigen mit kurzem Puls: Häkchen zeichnet sich, Knopf pulsiert einmal | ansehen |
| Symbolwechsel (Mikro an/aus, Kopieren → Häkchen) mit Überblendung, Unschärfe und leichter Verkleinerung | ansehen |
| Detail wächst aus dem angetippten Element (View Transitions, nativ `matchedGeometryEffect`) | ansehen |
| Offener Dialog: Rest dunkler und leicht unscharf | ansehen |
| Über den Rand gezogen: Gummiband, dann Feder zurück | ansehen |
| Schritte gleiten in Laufrichtung, falsches Passwort wackelt kurz | ansehen |
| Tooltips nur beim ersten Mal verzögert | ansehen |
| Je öfter etwas benutzt wird, desto weniger Bewegung | ansehen |
| `prefers-reduced-motion` schaltet alles bis auf Überblenden ab | ansehen |

## Bedienung

| Regel | Prüfung |
|---|---|
| Fitts: wichtige Knöpfe groß und nah, im Dialog ein breiter Hauptknopf statt nur „x“ | Trefferfläche 44 px: Fehler |
| Hick: wenige Wahlmöglichkeiten, der Rest hinter „Mehr“ | ansehen |
| Doherty: Antwort unter 400 ms. Was länger dauert, wird sofort angezeigt (optimistisch) und im Hintergrund gespeichert, bei Fehler zurückgedreht | mit `--vorher`-Datei messen |
| Leere Zustände sagen, was als Nächstes zu tun ist; beim Laden Skeleton statt Drehkreisel | ansehen |
