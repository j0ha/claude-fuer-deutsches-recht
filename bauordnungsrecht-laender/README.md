# Bauordnungsrecht der Länder — erste Iteration: Hamburg (HBauO)

<!-- BEGIN direkt-loslegen (autogen) -->
## Was ist das hier?

Öffentliches Bauordnungsrecht der Länder. Erste Iteration mit der Hamburgischen Bauordnung (HBauO): Bauprozess und Verfahrensarten, Brandschutz und Werbeanlagen. Landesrecht strikt getrennt vom bundesrechtlichen Bauplanungsrecht; alle Paragrafen live an landesrecht-hamburg.de zu verifizieren. Weitere Länder werden nachgezogen.

Dieses Plugin gehört zum Marketplace für deutsches Recht. Es bündelt die zugehörigen Skills, Prüfraster und Arbeitsroutinen in einem installierbaren Plugin. Die zwei Markdown-Prompts sind vollwertige Ein-Datei-Starts für den Fall, dass kein Plugin-Setup genutzt werden soll: Werkstatt für den ausführlichen Arbeitsmodus, Schnellstart für den kompakten Einstieg.

Schneller Weg: Für eine erste Ergebnisrichtung den Schnellstart laden, für einen tragfähigen Arbeitsmodus die Werkstatt. Beide Prompts sollen mit einem konkreten Arbeitsprodukt beginnen, nur eng nachfragen und nicht in einer Materialinventur hängen bleiben.

## Downloads

| Was | Format | Direkt-Download |
| --- | --- | --- |
| Plugin als Komplett-ZIP (Hauptweg) | ZIP | [`bauordnungsrecht-laender.zip`](https://github.com/Klotzkette/claude-fuer-deutsches-recht/releases/latest/download/bauordnungsrecht-laender.zip) |
| Großer Prompt (Werkstatt) | Markdown | <a href="https://raw.githubusercontent.com/Klotzkette/claude-fuer-deutsches-recht/main/bauordnungsrecht-laender/bauordnungsrecht-laender-werkstatt.md" download><code>bauordnungsrecht-laender-werkstatt.md</code></a> |
| Kleiner Prompt (Schnellstart) | Markdown | <a href="https://raw.githubusercontent.com/Klotzkette/claude-fuer-deutsches-recht/main/bauordnungsrecht-laender/bauordnungsrecht-laender-schnellstart.md" download><code>bauordnungsrecht-laender-schnellstart.md</code></a> |
<!-- END direkt-loslegen (autogen) -->

Wenn du das hier öffnest, willst du einen bauordnungsrechtlichen Fall in Hamburg strukturieren, die einschlägigen Normen der HBauO prüfen und ein verwertbares Arbeitsprodukt erhalten.

## Aufbau und Anwendung

Das Plugin ist in zwei Schichten organisiert:

1. **Einstieg und Orientierung** — `kaltstart-triage` sortiert einen eilbedürftigen Fall und wählt den Folgeskill; `bauordnung-hamburg-hbauo` erdet den Fall im Landesrecht, benennt die zuständige Behördenkette und die Verfahrensarten.
2. **Hamburger Fachskills** — je ein Skill für Bauprozess und Verfahrensart, Brandschutz und Werbeanlagen. Sie enthalten die landestypischen Verfahrensweichen und die Prüfpunkte, nicht aber halluzinierte Paragrafennummern.

Sobald klar ist, dass das Vorhaben in Hamburg belegen ist, wird der passende Hamburger Fachskill zugeschaltet. Weitere Bundesländer folgen nach demselben Muster (`bauordnung-<land>-<gesetzkuerzel>`).

## Quellenhygiene

Konkrete Paragrafenzitate, Fristen, Zuständigkeiten und Aktenzeichen werden ausnahmslos in der amtlichen Landesgesetz-Datenbank `landesrecht-hamburg.de` und über die Bauprüfdienste der Behörde für Stadtentwicklung und Wohnen live verifiziert (siehe [`references/QUELLEN.md`](./references/QUELLEN.md)). Das Plugin nennt Gesetz, Behörden, Verfahrensarten und das verbindliche Suchregime, nicht aber Randnummern oder Fundstellen aus Modellwissen.

## Sicherheitsabstand

Bauordnungsrecht ist Landesrecht und vom bundesrechtlichen Bauplanungsrecht (BauGB, BauNVO) sowie vom privaten Bau- und Architektenrecht (Bauvertrag, VOB/B, HOAI) strikt zu trennen. Bei jedem Mandat ist als erstes die Belegenheit — hier: Hamburg — und die anwendbare Bauordnung zu bestätigen; danach erst die einschlägigen Paragrafen live prüfen. Für privates Baurecht ist das Plugin `fachanwalt-bau-architektenrecht`, für Bauleitplanung das Plugin `normenkontrolle-bauleitplanung` zuständig.
