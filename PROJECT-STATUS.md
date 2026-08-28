# Projektstatus – pneumokokken-update-kinder

## In dieser v0.1 umgesetzt

- Mastertemplate v2 als technische Basis übernommen.
- Projektstammdaten auf Pneumokokken-Impfung bei Kindern umgestellt.
- Content aus dem abgestimmten Word-Arbeitspapier in `src/project.js` übertragen.
- 12 fachliche Story-Bausteine plus Quellen, Impressum und finaler CME-CTA angelegt.
- Alle 12 Arbeitsgrafiken eingebunden.
- v2-Grafik-Lightbox auf die eingebetteten Fachgrafiken erweitert.
- Abgeleitete, unscharfe Vollbildhintergründe für eine ruhigere Scrollytelling-Optik erstellt.
- Neuer wiederverwendbarer `cta`-Content-Typ für den CME-Abschluss ergänzt.
- PDF-Engine auf Inline-Fachgrafiken und CTA-Kapitel erweitert.
- Tracking-Fallback von `__MALARIA_TRACKING__` auf `__MEDI_SCROLL_TRACKING__` umbenannt.

## Bewusst noch nicht finalisiert

- Finaler CME-Link: derzeit allgemeiner Gelbe-Liste Campus als Arbeitsziel.
- CME-Punkte: weiterhin nur geplant / vorbehaltlich Zertifizierung.
- Referentennamen im CME-CTA: noch nicht ausgespielt.
- Interaktiver Praxisnavigator: aktuell als Steps-Komponente + Arbeitsgrafik umgesetzt; echter Entscheidungs-Wizard erst nach Medical Validation.
- Finale Fotowelt / lizenzierte Bildwelt: derzeit ausschließlich Arbeitsgrafiken.
- Piano SDK / produktive Site-Konfiguration: weiterhin offen gemäß Tracking-Abstimmung.
- Medical Review und Sponsor-/Compliance-Review: vor Go-live erforderlich.

## Nächster sinnvoller Arbeitsschritt

Nach inhaltlicher Freigabe der v0.1: visuelles Feintuning in Browser/Mobile, ggf. echter interaktiver Impfnavigator und Austausch des CME-Arbeitslinks gegen die finale Modul-URL.

## Technische Prüfung in dieser Arbeitsumgebung

- `src/project.js`, PDF-Engine, Tracking-Adapter und Vite-Konfiguration wurden per Node-Syntaxcheck geprüft.
- Alle in `project.js` referenzierten lokalen Assets sind vorhanden.
- Ein vollständiger `npm install` / Vite-Build konnte in der Arbeitsumgebung nicht abgeschlossen werden, weil der Zugriff auf das npm-Registry beim Installieren der Dependencies in das Timeout lief. Es lag dabei kein gemeldeter Build- oder Quellcodefehler vor. Vor GitHub/Vercel-Übergabe daher einmal lokal bzw. in Vercel `npm install` + `npm run build` ausführen.

## v0.2 – Responsive Headlines
- Deutsche automatische Silbentrennung (`hyphens: auto`) für Headlines und Untertitel ergänzt.
- Sicheres Umbruchverhalten (`overflow-wrap: break-word`) für lange medizinische Begriffe wie „Pneumokokken“.
- Mobile Headline-Größen unter 640 px leicht reduziert und `max-width: 100%` gesetzt, damit Überschriften nicht aus dem Viewport laufen.
- Desktop-Typografie des v2-Templates bleibt unverändert.
