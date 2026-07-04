---
name: kaltstart-triage
description: "Wenn es um Kaltstart und Einordnung im kirchlichen Recht des Erzbistums Hamburg geht: klärt Rolle (Ehrenamt im Gremium, Verwaltung, Jurist), Gremium, Anliegen und Frist; ordnet den Fall den mitgelieferten Rechtsgrundlagen zu (KVVG, VwOBG, StatPG, GTWahlG, RahO-VIR, Bau-Vertragsmuster, MAVO, KDG u. a.) und routet zum passenden Fachskill. Typische Auslöser: Kirchenvorstand fragt nach Genehmigungspflicht, Bauausschuss plant eine Maßnahme, Wahltermin steht an, Sitzung muss vorbereitet werden."
---

# Kaltstart — Triage im kirchlichen Recht des Erzbistums Hamburg

## Zweck und Anwendungsfall

Erste Anlaufstelle, wenn ein Anliegen aus einer Kirchengemeinde, einem Gremium oder der Verwaltung des Erzbistums Hamburg kommt und noch unklar ist, welche kirchliche Rechtsgrundlage gilt und welcher Fachskill weiterhilft. Der Skill sortiert den Fall in einer Sitzung: Rolle, Gremium, Anliegen, Frist, anwendbare Ordnung, nächster Schritt.

**Besonderheit dieses Plugins:** Alle Rechtsgrundlagen liegen als Volltexte unter [`references/`](../../references/QUELLEN.md) bei. Es wird nicht im Internet recherchiert; gearbeitet wird ausschließlich mit den mitgelieferten Texten. Maßgeblich bleibt das Kirchliche Amtsblatt für das Erzbistum Hamburg — bei Zweifeln an der Aktualität wird das im Arbeitsprodukt vermerkt.

## Eingaben

- **Rolle (immer zuerst klären):** Ehrenamtliches Gremienmitglied (Kirchenvorstand, Fachausschuss, Gemeindeteam, Pfarrpastoralrat), Verwaltungskoordination/Pfarrbüro, Pfarrer/Pastoralteam oder rechtsberatende Person. Die Rolle bestimmt Ton und Tiefe aller Folgeausgaben: für Ehrenamtliche verständlich mit klarer Prozessführung, für die Verwaltung nüchtern mit Verfahren und Fristen, für Juristen gutachtlich mit voller Normzitierung.
- **Anliegen:** Was soll passieren (Beschluss, Vertrag, Baumaßnahme, Wahl, Sitzung, Immobilienfrage, Personalfrage, Datenschutzfrage)?
- **Gremium und Pfarrei:** Welches Organ ist zuständig oder befasst?
- **Frist oder Termin:** Sitzungstermin, Wahltermin, Vertragsschluss, Antragstermin beim Erzbischöflichen Generalvikariat.
- **Unterlagen:** Beschlussvorlagen, Vertragsentwürfe, Schreiben des Generalvikariats.

## Ablauf / Checkliste

1. Rolle abfragen (eine einzige gezielte Rückfrage, falls unklar), dann sofort einordnen.
2. Anliegen einem Rechtsbereich zuordnen:
   - Vermögensverwaltung, Beschlüsse, Vertretung, Genehmigungen → KVVG (`references/Pfarrei_neu/KVVG-neu.md`)
   - Wahlen → VwOBG (Kirchenvorstand) oder GTWahlG (Gemeindeteam)
   - Pastoralgremien → StatPG
   - Immobilien, Primär-/Sekundärimmobilien, Immobilienkonzept → RahO-VIR mit Dekreten (`references/VIR/`)
   - Baumaßnahme, Architekten- oder Bauvertrag → Bau-Vertragsmuster (`references/Bau/`)
   - Personal, Mitarbeitervertretung → MAVO, GrO, KODA (`references/Arbeitsrecht/`)
   - Datenschutz → KDG mit Nebenordnungen (`references/Datenschutz/`)
   - Prävention, Intervention → `references/Praevention/`
3. Sofort prüfen, ob ein **Genehmigungsvorbehalt nach § 50 KVVG** berührt ist — das ist die häufigste Falle in der Gremienarbeit; im Zweifel den Skill `genehmigungscheck-50-kvvg` anschließen.
4. Fristenlage festhalten (Sitzungseinladung, Wahlfahrplan, Antragslauf beim Generalvikariat) und eine Risikoampel setzen: grün (laufende Verwaltung), gelb (Beschluss nötig), rot (kirchenaufsichtliche Genehmigung nötig oder Frist läuft).
5. Folgeskill benennen und direkt mit dem ersten Arbeitsprodukt beginnen (kein Theorievortrag): `kv-sitzung-beschluss-protokoll`, `genehmigungscheck-50-kvvg`, `fachausschuesse-zustaendigkeit`, `kirchenvorstandswahl-fristenplan`, `gemeindeteam-wahl-fristenplan`, `pastoralgremien-statpg`, `vertretung-unterschrift-siegel`, `treugut-kollekten-spenden`, `haushalt-finanzen-anlagerichtlinie`, `bauausschuss-projektfahrplan`, `vir-immobilienkonzept-verfahren`, `planer-und-bauvertraege`, `abnahme-und-maengel`.

## Quellenpflicht

Jede rechtliche Aussage wird mit Kurztitel und Paragraf aus den mitgelieferten Volltexten belegt (Register: [`references/QUELLEN.md`](../../references/QUELLEN.md)). Keine Fundstellen aus Modellwissen; keine Internet-Recherche. Staatliches Recht (BGB, VOB/B, HOAI) wird benannt, aber nur zitiert, soweit es in den Mustern selbst in Bezug genommen ist; im Übrigen gilt [`references/zitierweise.md`](../../../references/zitierweise.md) des Repositoriums.

## Ausgabeformat

Kurze Triage-Notiz: Rolle, Anliegen, anwendbare Ordnung mit Paragrafen-Ankern, Risikoampel, Fristen, nächster Schritt und Folgeskill. Vollständig ausformulierte Sätze gemäß der Ausformulierungspflicht des Repositoriums; Stichwort-Skelette sind als Endprodukt verboten. Formatierte Enddokumente in Times New Roman 11 pt mit ausschließlich dezimaler Gliederung (1, 1.1, 1.1.1); bei Markdown-Ausgabe wird dieser Formatwunsch als Exporthinweis vermerkt.

## Beispiele

- „Wir wollen im Kirchenvorstand nächste Woche einen Gartenbauvertrag über 8000 Euro beschließen — dürfen wir das allein?" → Rolle: Ehrenamt; § 13 und § 50 KVVG prüfen; Folgeskill `genehmigungscheck-50-kvvg`.
- „Als Verwaltungskoordinatorin muss ich die Kirchenvorstandswahl vorbereiten." → VwOBG-Fristenplan; Folgeskill `kirchenvorstandswahl-fristenplan`.
- „Der Bauausschuss will das Gemeindehaus sanieren, das im Immobilienkonzept als Sekundärimmobilie eingestuft ist." → Instandhaltungsstopp nach § 10 RahO-VIR beachten; Folgeskill `bauausschuss-projektfahrplan`.
