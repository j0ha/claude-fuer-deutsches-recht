---
name: kaltstart-triage
description: "Wenn es um den Einstieg in den Gesetzentwurf zur Modernisierung des Bundespolizeigesetzes (BT-Drs. 21/3051) geht: klärt Rolle (Verband/Sachverständiger im Gesetzgebungsverfahren, Wissenschaft/Lehre, sonstige), Anliegen (Stellungnahme, Gutachten, Normfrage, Prüfungsfall), betroffene Normen und Termin (Anhörung, Abgabefrist) und routet zum passenden Fachskill des Plugins. Typische Auslöser: Anhörungstermin im Innenausschuss steht an, eine Verbandsstellungnahme ist zu erarbeiten, eine Norm des Entwurfs soll geprüft werden, ein Lehrfall zum künftigen BPolG wird gebraucht."
---

# Kaltstart — Triage zum Gesetzentwurf BPolG (BT-Drs. 21/3051)

## Zweck und Anwendungsfall

Erste Anlaufstelle, wenn ein Anliegen zum Regierungsentwurf eines Gesetzes zur Modernisierung des Bundespolizeigesetzes eingeht und noch unklar ist, welcher Fachskill weiterhilft. Der Skill sortiert den Fall in einer Sitzung: Rolle, Anliegen, betroffene Normen, Termin, nächster Schritt — und beginnt sofort mit dem ersten Arbeitsprodukt.

**Besonderheit dieses Plugins:** Der Entwurf liegt als Volltext unter [`references/gesetzentwurf-bpolg.md`](../../references/gesetzentwurf-bpolg.md) bei. Es wird nicht im Internet recherchiert; gearbeitet wird ausschließlich mit dem mitgelieferten Text. Maßgeblich bleibt die amtliche Drucksache; spätere Verfahrensschritte (Ausschussfassung, Änderungsanträge) werden im Arbeitsprodukt als Verifikationspunkt vermerkt.

## Eingaben

- **Rolle (immer zuerst klären):** Verband oder Sachverständiger im Gesetzgebungsverfahren, Wissenschaft und Lehre, Rechtsanwältin oder sonstige Person. Die Rolle bestimmt Ton und Tiefe: für Verbände zugespitzt und anhörungstauglich, für die Wissenschaft gutachtlich mit voller Normzitierung, für Dritte verständlich mit Einordnung.
- **Anliegen:** Was soll entstehen — Stellungnahme, Kurzgutachten, Normanalyse, Subsumtion eines Übermittlungsfalls, Änderungsvorschlag, Lehrfall?
- **Betroffene Normen:** Welche Paragrafen des BPolG-E oder welche Artikel des Entwurfs sind berührt? Falls unklar, hilft der Skill `entwurf-navigator`.
- **Termin:** Anhörungstermin, Abgabefrist der Stellungnahme, Redaktionsschluss, Prüfungstermin.
- **Unterlagen:** Vorarbeiten, Positionspapiere, Fragenkataloge des Ausschusses, frühere Stellungnahmen.

## Ablauf / Checkliste

1. Rolle abfragen (eine einzige gezielte Rückfrage, falls unklar), dann sofort einordnen.
2. Anliegen einem Skill zuordnen:
   - Orientierung im Entwurf, Fundstellen, Norm-Begründungs-Zuordnung → `entwurf-navigator`
   - Analyse einer beliebigen Einzelnorm → `normanalyse-bpolg-e`
   - Zulässigkeit einer konkreten innerstaatlichen Datenübermittlung → `paragraf-53-pruefraster-uebermittlung`
   - Bewertung und Kritik des § 53 BPolG-E → `paragraf-53-analyse-kritik`
   - Übermittlung an EU-Mitgliedstaaten und Schengen-assoziierte Staaten (§§ 54 und 55) → `uebermittlung-eu-schengen-54-55`
   - Internationale Übermittlung und Übermittlungsverbote (§§ 56 und 57) → `uebermittlung-ausland-56-57`
   - Zweckbindung, hypothetische Datenneuerhebung, Kennzeichnung (§§ 42 bis 48) → `datenverarbeitung-grundsaetze-43ff`
   - Stellungnahme für Anhörung oder Verband → `stellungnahme-anhoerung`
   - Wissenschaftliches Kurzgutachten → `kurzgutachten-wissenschaft`
   - Änderungsvorschlag in Legistik-Form → `formulierungsvorschlag-aenderung`
   - Prüfungs- oder Lehrfall → `lehrfall-klausur-bpolg-e`
   - Endkontrolle vor Abgabe → `redteam-qualitygate`
3. Terminlage festhalten und Risikoampel setzen: grün (kein Termin), gelb (Termin binnen vier Wochen), rot (Anhörung oder Abgabe binnen einer Woche — sofort mit dem Kernprodukt beginnen, Vertiefung markieren).
4. Fehlende Eingaben als Platzhalterliste notieren, nicht in eine Rückfrage-Schleife gehen.
5. Folgeskill benennen und direkt mit dem ersten Arbeitsprodukt beginnen (kein Theorievortrag).

## Quellenpflicht

Einzige Primärquelle ist der beiliegende Volltext [`references/gesetzentwurf-bpolg.md`](../../references/gesetzentwurf-bpolg.md) (Regierungsentwurf, BT-Drs. 21/3051 vom 03.12.2025; Register: [`references/QUELLEN.md`](../../references/QUELLEN.md)). Jede Aussage zum Entwurf wird mit Artikel, Paragraf, Absatz, Nummer und Buchstabe belegt; Begründungsaussagen mit „Begründung B, Zu § …, BT-Drs. 21/3051". Rechtsprechung und Unionsrecht nur, soweit im Entwurf selbst zitiert. Im Übrigen gilt [`references/zitierweise.md`](../../../references/zitierweise.md); für Formatfragen das Plugin `zitierweise-deutsches-recht`.

## Ausgabeformat

Die Triage endet mit einem kurzen, vollständig ausformulierten Einordnungsvermerk (Rolle, Anliegen, Normen, Termin, Ampel, Folgeskill) und dem Beginn des ersten Arbeitsprodukts. Es gilt die Ausformulierungspflicht des Repositoriums: vollständige Sätze, keine Skelette, keine reinen Stichwortlisten als Endprodukt. Formatierte Dokumente verwenden, soweit technisch möglich, Times New Roman 11 pt und ausschließlich dezimale Gliederung; bei Markdown- oder Chat-Ausgabe wird dieser Formatstandard als Exporthinweis mitgegeben.

## Beispiele

**Beispiel 1:** „Wir sind als Verband zur Anhörung im Innenausschuss geladen, Schwerpunkt Datenübermittlung." → Rolle: Verband; Ampel nach Termin; Route: `paragraf-53-analyse-kritik` für die Substanz, dann `stellungnahme-anhoerung` für das Endprodukt.

**Beispiel 2:** „Ich schreibe einen Aufsatz zur Zweckbindung im neuen BPolG." → Rolle: Wissenschaft; Route: `datenverarbeitung-grundsaetze-43ff`, anschließend `kurzgutachten-wissenschaft`.

**Beispiel 3:** „Darf die Bundespolizei nach dem Entwurf Daten an ein privates Sicherheitsunternehmen geben?" → Route: `paragraf-53-pruefraster-uebermittlung` (§ 53 Abs. 3 BPolG-E, Übermittlung an nicht öffentliche Stellen).
