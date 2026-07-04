# Kirchenrecht Erzbistum Hamburg


<!-- BEGIN plugin-sofort-download-section (autogen) -->
## Sofort-Downloads

Direkt-Downloads ohne Umwege. Die URLs sind stabil und zeigen immer auf die aktuelle Version (`latest`-Release).

### Plugin als ZIP

| Inhalt | Download |
| --- | --- |
| **Dieses Plugin** (`kirchenrecht-erzbistum-hamburg`) | [`kirchenrecht-erzbistum-hamburg.zip`](https://github.com/Klotzkette/claude-fuer-deutsches-recht/releases/latest/download/kirchenrecht-erzbistum-hamburg.zip) |
| **Alle Skills als Markdown** | [`alle-skills-markdown.zip`](https://github.com/Klotzkette/claude-fuer-deutsches-recht/releases/latest/download/alle-skills-markdown.zip) |

Dieses Plugin hat (bewusst) keine eigene Demonstrations-Akte.

<!-- END plugin-sofort-download-section (autogen) -->

<!-- BEGIN direkt-loslegen (autogen) -->
## Was ist das hier?

Kirchliches Recht des Erzbistums Hamburg für Pfarreien und Gremien: Kirchenvorstand, Fachausschüsse, Wahlen, Genehmigungscheck nach Paragraf 50 KVVG, Bauausschuss mit Vertragsmustern, Vermögens- und Immobilienreform (VIR). Alle Rechtsgrundlagen liegen als Volltexte bei; keine Internet-Recherche nötig.

Dieses Plugin gehört zum Marketplace mit 234 Plugins für deutsches Recht. Es bündelt die zugehörigen Skills, Prüfraster, Vorlagen und Arbeitsroutinen in einem installierbaren Plugin-ZIP. Die zwei Markdown-Prompts sind vollwertige Ein-Datei-Starts für den Fall, dass kein Plugin-Setup genutzt werden soll: Werkstatt für den ausführlichen Arbeitsmodus, Schnellstart für den kompakten Einstieg.

Schneller Weg: Für eine erste Ergebnisrichtung den Schnellstart laden, für einen tragfähigen Arbeitsmodus die Werkstatt. Beide Prompts sollen mit einem konkreten Arbeitsprodukt beginnen, nur eng nachfragen und nicht in einer Materialinventur hängen bleiben.

## Downloads

| Was | Format | Direkt-Download |
| --- | --- | --- |
| Plugin als Komplett-ZIP (Hauptweg) | ZIP | [`kirchenrecht-erzbistum-hamburg.zip`](https://github.com/Klotzkette/claude-fuer-deutsches-recht/releases/latest/download/kirchenrecht-erzbistum-hamburg.zip) |
| Großer Prompt (Werkstatt) | Markdown | <a href="https://raw.githubusercontent.com/Klotzkette/claude-fuer-deutsches-recht/main/kirchenrecht-erzbistum-hamburg/kirchenrecht-erzbistum-hamburg-werkstatt.md" download><code>kirchenrecht-erzbistum-hamburg-werkstatt.md</code></a> |
| Kleiner Prompt (Schnellstart) | Markdown | <a href="https://raw.githubusercontent.com/Klotzkette/claude-fuer-deutsches-recht/main/kirchenrecht-erzbistum-hamburg/kirchenrecht-erzbistum-hamburg-schnellstart.md" download><code>kirchenrecht-erzbistum-hamburg-schnellstart.md</code></a> |
| Testakte(n) als ZIP | ZIP | [`alle-testakten.zip`](https://github.com/Klotzkette/claude-fuer-deutsches-recht/releases/latest/download/alle-testakten.zip) und [`alle-testakten-einzelpdfs.zip`](https://github.com/Klotzkette/claude-fuer-deutsches-recht/releases/latest/download/alle-testakten-einzelpdfs.zip) (zentrale Sammlung) |

> Marketplace-Hinweis: Dieses Plugin gehört zum Marketplace mit 234 Plugins. Wer alle Plugins auf einmal will, nimmt `alle-plugins-megazip.zip`. Wer nur einzelne Werkstatt- oder Schnellstart-Prompts will, nimmt die Markdown-Downloads.
<!-- END direkt-loslegen (autogen) -->

Wenn du das hier öffnest, willst du wissen, ob dein Kirchenvorstandsbeschluss eine Genehmigung des Generalvikariats braucht — oder du planst eine Baumaßnahme, eine Wahl oder eine Sitzung in einer Pfarrei des Erzbistums Hamburg.

## Besonderheit: Rechtsgrundlagen liegen bei

Anders als die übrigen Plugins dieses Repositoriums arbeitet dieses Plugin **ohne Internet-Recherche**: Die kirchlichen Gesetze, Ordnungen, Dekrete und Vertragsmuster des Erzbistums Hamburg liegen als Volltexte unter [`references/`](references/QUELLEN.md) bei — über 140 Dokumente von KVVG, VwOBG, StatPG und GTWahlG über die RahO-VIR mit Durchführungsdekreten bis zu MAVO, KDG, Präventionsordnungen und den Bau-Vertragsmustern. Das Register [`references/QUELLEN.md`](references/QUELLEN.md) listet alle Texte mit amtlichem Titel. Maßgeblich bleibt das Kirchliche Amtsblatt für das Erzbistum Hamburg; bei Zweifeln an der Aktualität wird das im Arbeitsprodukt vermerkt.

## Skills der ersten Iteration

**Einstieg**

- `kaltstart-triage` — Rolle, Gremium, Anliegen und Frist klären; Routing zum Fachskill. Fragt immer zuerst die Rolle ab (Ehrenamt, Verwaltung, Jurist) und passt Ton und Tiefe an.
- `rechtsquellen-ueberblick-ebhh` — Normenhierarchie, Organlandschaft, Aufsichtslogik; Einarbeitung neuer Gremienmitglieder.

**Gremien-Kern (Kirchenvorstand, Fachausschüsse, Wahlen, Pastoralgremien)**

- `kv-sitzung-beschluss-protokoll` — Einladung, Tagesordnung, Beschlussfähigkeit, Umlauf, Eilfall, Befangenheit, Protokoll und Sitzungsbuch nach KVVG.
- `genehmigungscheck-50-kvvg` — Der Kernskill: prüft jedes Rechtsgeschäft gegen den Katalog des § 50 KVVG und die laufende Verwaltung nach § 13; erstellt Prüfvermerk und Genehmigungsantrag.
- `fachausschuesse-zustaendigkeit` — Wer entscheidet: Kirchenvorstand oder Fachausschuss (Finanzen, Personal, Bau, KiTa)?
- `kirchenvorstandswahl-fristenplan` — Kompletter Wahlfahrplan nach VwOBG, rückwärts vom Wahltermin gerechnet, samt Anfechtung.
- `gemeindeteam-wahl-fristenplan` — Wahl der Gemeindeteams nach GTWahlG, je Gemeinde ein Team.
- `pastoralgremien-statpg` — Gemeindeteam, Gemeindekonferenz, Pfarrpastoralrat; Vetorecht des Pfarrers und Schnittstelle zum Kirchenvorstand.
- `vertretung-unterschrift-siegel` — Wer unterschreibt wirksam? Gesamtvertretung, Vollmachten, Dienstsiegel nach DiSO.
- `treugut-kollekten-spenden` — Kollekten, Spenden, Erbschaften, Treugut und Treuhandvermögen richtig zuordnen.
- `haushalt-finanzen-anlagerichtlinie` — Haushaltsplan, diözesane Zuweisung (HPZG), Kapitalanlage nach Anlagerichtlinie, Innovationsfonds.

**Bau und Immobilien (Bauausschuss, VIR)**

- `bauausschuss-projektfahrplan` — Baumaßnahme von der Idee bis zur Abnahme: VIR-Status, Beschlüsse, Genehmigungen, Verträge, Ampel je Station.
- `vir-immobilienkonzept-verfahren` — Das sechsphasige Unterscheidungsverfahren Primär-/Sekundärimmobilien, Immobilienkommission, Statusänderung.
- `planer-und-bauvertraege` — Architektenvertrag, TGA-Planervertrag, Tragwerksplanung, Bauvertrag nach VOB/B aus den Mustern des Erzbistums, mit Stufenbeauftragung.
- `abnahme-und-maengel` — Abnahmetermin, Abnahmeprotokoll-Muster, Mängeldokumentation, Fristenkontrolle.

Weitere Themenfelder (Arbeitsrecht/MAVO, Datenschutz/KDG, Prävention, Archiv, Schulwesen, Caritas) liegen bereits als Volltexte bei und erhalten in späteren Iterationen eigene Skills.

## Typischer Ablauf

1. `kaltstart-triage` mit dem Anliegen starten; Rolle angeben (Ehrenamt, Verwaltung, Jurist).
2. Der Fachskill prüft gegen die beiliegenden Volltexte und liefert das Arbeitsprodukt: Prüfvermerk, Beschlussvorlage, Fristenkalender, Vertragsentwurf oder Genehmigungsantrag.
3. Genehmigungspflichtige Geschäfte laufen immer über `genehmigungscheck-50-kvvg` — inklusive Antragsentwurf an das Erzbischöfliche Generalvikariat.

## Grenzen

- Kein Ersatz für die kirchenaufsichtliche Entscheidung des Erzbischöflichen Generalvikariates und keine Rechtsberatung im Einzelfall.
- Staatliches Recht (BGB, VOB/B, HOAI, HBauO, Datenschutz-Staatsrecht) wird benannt, aber nicht aus Modellwissen zitiert; dafür gelten die übrigen Plugins und die Zitierregeln des Repositoriums.
- Die beiliegenden Texte tragen den Stand ihrer Konvertierung; maßgeblich ist das Kirchliche Amtsblatt für das Erzbistum Hamburg.

## Installation in der Plugin-Umgebung

1. ZIP herunterladen (Link oben).
2. Plugin-Menü öffnen, `Install from .zip` wählen und die Datei auswählen.
3. Fertig. Skills sind sofort verfügbar.

> **Hinweis:** Für den ZIP-Upload muss das Archiv direkt `.claude-plugin/plugin.json`, `skills/` und `references/` im ZIP-Root enthalten. **Nicht** das komplette Repository-ZIP aus "Code → Download ZIP" verwenden.
