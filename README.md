# med.i.scroll – pneumokokken-update-kinder

Arbeitsprojekt für das Scrollytelling **„Pneumokokken-Impfung bei Kindern“** auf Basis des **med.i.scroll Mastertemplate v2 (React/Vite)**.

## Projektstatus

- Arbeitstitel / Repository-Name: `pneumokokken-update-kinder`
- Basis: med.i.scroll Mastertemplate v2
- Content-Stand: 28.08.2026
- 14 Scroll-Kapitel inkl. Quellen, Impressum und finalem CME-CTA
- echte clientseitige PDF-Erstellung über jsPDF
- mobile Navigation, Kapitelmenü, Fortschrittsanzeige und Grafik-Lightbox aus v2 übernommen
- Piano-Tracking-Adapter aus v2 übernommen; **Piano SDK, site_id und collectDomain sind weiterhin noch nicht produktiv konfiguriert**
- Debug-Fallback-Queue projektspezifisch auf `window.__MEDI_SCROLL_TRACKING__` neutralisiert

## Inhaltsdramaturgie

1. Einstieg
2. Kernaussagen
3. Pneumokokken verstehen
4. Serotypen im Wandel
5. Valenz & Evidenz
6. Standardimpfung
7. Praxis-FAQ / Impfserie
8. Risikogruppen
9. STIKO 2026
10. Praxisnavigator
11. Praxisfälle
12. Literatur & Download
13. Impressum
14. CME-Vertiefung / finaler CTA

Die redaktionelle Story folgt der vereinbarten Logik:

**Relevanz → medizinisches Verständnis → Serotypen/Evidenz → Standardversorgung → Risikostratifizierung → Praxis → CME-Vertiefung**

## Wichtige Dateien

- `src/project.js` – alle Projektdaten, Texte, Kapitel, Quellen, CTA und Medienpfade
- `public/assets/images/` – Arbeitsgrafiken
- `public/assets/backgrounds/` – abgeleitete Hintergrundflächen für die v2-Vollbilddramaturgie
- `docs/med-i-scroll_Pneumokokken_Inhaltskonzept_Abstimmung_2026-08-28.docx` – inhaltliche Arbeitsgrundlage
- `docs/ASSET-MAPPING-PNEUMOKOKKEN.md` – ursprüngliches Asset-Mapping
- `PROJECT-STATUS.md` – offene Punkte bis zur nächsten Version

## Lokal starten

```bash
npm install
npm run dev
```

Build prüfen:

```bash
npm run build
```

## Deployment auf Vercel

- Framework: Vite
- Build Command: `npm run build`
- Output Directory: `dist`
- Node.js: 22.x

Das Projekt kann in ein eigenes GitHub-Repository mit dem Arbeitstitel `pneumokokken-update-kinder` übernommen und anschließend als neues Vercel-Projekt importiert werden.

## Vor Go-live zwingend offen

1. Direkte URL des CME-Moduls in `src/project.js` einsetzen. Aktuell führt der CTA als Arbeitsziel auf den allgemeinen Gelbe-Liste Campus.
2. Verbindliche CME-Punkte erst nach Zertifizierung ausspielen; bis dahin „geplant 2–3 CME-Punkte*“.
3. Medizinische Angaben, STIKO-Abstände und Serotypendaten gegen die zum Go-live aktuelle Primärquelle prüfen.
4. Referentennamen erst nach verbindlicher Zusage im CTA ergänzen.
5. Sponsor-/Compliance-Review der neutralen PCV13/PCV15/PCV20-Einordnung.
6. Piano SDK, `site_id`, `collectDomain` und Vidal-Semantik final abstimmen und produktiv aktivieren.
7. Finale Bild-/Grafiknachweise ergänzen.
