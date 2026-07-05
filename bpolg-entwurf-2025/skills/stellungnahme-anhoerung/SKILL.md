---
name: stellungnahme-anhoerung
description: "Wenn eine Stellungnahme zum Gesetzentwurf zur Modernisierung des Bundespolizeigesetzes (BT-Drs. 21/3051) zu erstellen ist — für eine Sachverständigenanhörung im Innenausschuss, als Verbandsstellungnahme oder als schriftliche Eingabe im Gesetzgebungsverfahren: baut aus den Analysen der Fachskills ein vollständig ausformuliertes, abgabefertiges Dokument mit Zusammenfassung, Einzelwürdigung der ausgewählten Normen, priorisierten Änderungsforderungen und Quellenverzeichnis. Typische Auslöser: Anhörungstermin, Frist des Ausschusssekretariats, Verbandsposition zum BPolG-E, Eingabe zu einzelnen Paragrafen wie § 53."
---

# Stellungnahme zur Anhörung — BPolG-E (BT-Drs. 21/3051)

## Zweck und Anwendungsfall

Produktskill: erzeugt die abgabefertige Stellungnahme für das Gesetzgebungsverfahren — von der Kurzstellungnahme zu einer Einzelnorm bis zur umfassenden Verbandsposition. Die fachliche Substanz kommt aus den Analyse-Skills des Plugins (`normanalyse-bpolg-e`, `paragraf-53-analyse-kritik`, `uebermittlung-eu-schengen-54-55`, `uebermittlung-ausland-56-57`, `datenverarbeitung-grundsaetze-43ff`); dieser Skill formt daraus das Dokument.

## Eingaben

- **Absender und Rolle:** Verband, Sachverständige oder Sachverständiger, Organisation; Positionierung (grundsätzlich kritisch, konstruktiv-begleitend, zustimmend mit Änderungsbedarf).
- **Adressat und Anlass:** Ausschuss, Fraktion, Ministerium; Anhörungstermin oder Abgabefrist; gegebenenfalls Fragenkatalog.
- **Themenzuschnitt:** Zu würdigende Normen oder Normgruppen (Standard dieses Plugins: Datenverarbeitung und Übermittlung, §§ 42 ff. und 53 bis 57 BPolG-E).
- **Vorarbeiten:** Bereits erstellte Analysen, Positionspapiere, frühere Stellungnahmen des Absenders.

## Ablauf / Checkliste

1. **Rahmen klären:** Absender, Anlass, Frist, Themenzuschnitt und Positionierung in höchstens einer Rückfragerunde erheben; fehlende Angaben als Platzhalter setzen und trotzdem liefern.
2. **Substanz sichern:** Für jede zu würdigende Norm die Analyse aus dem passenden Fachskill übernehmen oder — falls noch nicht vorhanden — dort erstellen lassen; jeden Kritikpunkt mit Norm- und Begründungsfundstelle der Drucksache belegen.
3. **Priorisieren:** Kritikpunkte in drei Stufen ordnen (verfassungsrechtlich geboten / rechtspolitisch dringend / redaktionell) und je Punkt eine konkrete Änderungsforderung formulieren; für ausformulierte Änderungsbefehle den Skill `formulierungsvorschlag-aenderung` anschließen.
4. **Dokument bauen:**
   - Zusammenfassung der Kernaussagen in ganzen Sätzen (eine Seite),
   - Einleitung mit Anlass, Absender und Prüfungsmaßstab,
   - Einzelwürdigung je Norm (These, Befund mit Fundstellen, Bewertung, Forderung),
   - gebündelte Änderungsforderungen in Prioritätenreihenfolge,
   - Quellenverzeichnis.
5. **Ton kalibrieren:** sachlich, zugespitzt wo nötig, ohne Polemik; Erfüllungsaufwand- und Bürokratieargumente über das Plugin `normenkontrollrat-nkr`, Rechtsschutzargumente über `fachanwalt-verwaltungsrecht`.
6. **Endkontrolle:** vor Abgabe zwingend `redteam-qualitygate` (Zitatecheck gegen den Volltext, Lückenliste, Konsistenz).

## Quellenpflicht

Einzige Primärquelle ist [`references/gesetzentwurf-bpolg.md`](../../references/gesetzentwurf-bpolg.md) (BT-Drs. 21/3051; Register: [`references/QUELLEN.md`](../../references/QUELLEN.md)). Rechtsprechung und Unionsrecht nur mit den im Entwurf enthaltenen Fundstellen („zitiert nach BT-Drs. 21/3051") oder aus vom Nutzer beigebrachten Quellen; alles Weitere wird als zu verifizieren gekennzeichnet. Zitierformat nach [`references/zitierweise.md`](../../../references/zitierweise.md); Formatfragen über das Plugin `zitierweise-deutsches-recht`.

## Ausgabeformat

Die Stellungnahme wird vollständig ausformuliert geliefert — jede These, jeder Befund und jede Forderung in ganzen, grammatikalisch sauberen Sätzen; Stichwort-Skelette, Halbsätze und reine Aufzählungs-Auswürfe sind als Endprodukt verboten (Ausformulierungspflicht des Repositoriums). Fehlende Angaben werden als klar lesbare Platzhalter gesetzt (`[Name des Verbands]`, `[Datum TT.MM.JJJJ]`). Formatstandard: Times New Roman 11 pt, ausschließlich dezimale Gliederung, Leerzeile zwischen Gliederungspunkt und Inhalt; bei Markdown- oder Chat-Ausgabe wird dieser Formatstandard als Exporthinweis mitgegeben.

## Beispiele

**Beispiel 1:** „Wir sind als Bürgerrechtsorganisation zur Anhörung geladen; Schwerpunkt §§ 53 bis 57." → Vollstellungnahme: Zusammenfassung, Würdigung je Norm auf Basis von `paragraf-53-analyse-kritik` und den Übermittlungs-Skills, priorisierte Forderungen, Quellenverzeichnis.

**Beispiel 2:** „Kurzstellungnahme nur zum automatisierten Abrufverfahren (§ 53 Abs. 9), Frist in fünf Tagen." → Fokussierte Eingabe mit einer Kernforderung und Begründung; Ampel rot wegen Frist — sofort Kernprodukt, Vertiefung markiert.

**Beispiel 3:** „Beantworte den Fragenkatalog des Ausschusses zu Datenübermittlung und Zweckbindung." → Stellungnahme entlang der Fragen, jede Antwort mit Fundstellen und klarer Positionierung.
