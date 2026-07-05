---
name: entwurf-navigator
description: "Wenn es um Orientierung im Gesetzentwurf zur Modernisierung des Bundespolizeigesetzes (BT-Drs. 21/3051) geht: erschließt den Aufbau der Drucksache (Vorblatt, Artikel 1 bis 12, Begründung Allgemeiner und Besonderer Teil), findet zu jeder Norm des BPolG-E die zugehörige Einzelbegründung und Vorgängernorm, ordnet Abschnitte und Paragrafen zu und liefert zitierfähige Fundstellenkarten. Typische Auslöser: Wo steht die Begründung zu einer Norm, welche Norm ersetzt eine Vorschrift des BPolG 1994, welcher Abschnitt regelt die Datenübermittlung, was ändern die Artikel 2 bis 10 an anderen Gesetzen."
---

# Entwurf-Navigator — Fundstellen und Struktur der BT-Drs. 21/3051

## Zweck und Anwendungsfall

Wer mit dem Entwurf arbeitet, braucht drei Zuordnungen ständig: Norm → Einzelbegründung, Norm-E → Vorgängernorm des BPolG 1994, Thema → Abschnitt. Dieser Skill liefert sie als zitierfähige Fundstellenkarte und erschließt daneben Vorblatt, Allgemeinen Teil der Begründung und die Folgeänderungen der Artikel 2 bis 10.

## Eingaben

- **Suchziel:** Eine Norm (z. B. § 53 BPolG-E), ein Thema (z. B. Datenübermittlung, Zweckbindung, Berichtspflichten) oder ein Artikel des Mantelgesetzes.
- **Gewünschte Tiefe:** Schnelle Fundstelle oder vollständige Karte (Norm, Begründung, Vorgängernorm, Querverweise, unionsrechtlicher Bezug).

## Ablauf / Checkliste

1. Suchziel im Volltext lokalisieren: Inhaltsübersicht des Artikels 1 (Paragrafenliste mit Abschnittsgliederung) und Überschriftenebenen der Datei nutzen.
2. Grundstruktur mitliefern:
   - Vorblatt A bis F (Problem und Ziel, Lösung, Alternativen, Kosten),
   - Artikel 1: BPolG-E in sechs Abschnitten (Aufgaben und Zuständigkeiten; Befugnisse einschließlich Datenverarbeitung; Zwangsanwendung; Schadensausgleich; Organisation; Schlussvorschriften),
   - Artikel 2 bis 10: Folgeänderungen (unter anderem BPolZV, ZFdG, BKAG, AufenthG, ZollVG, NpSG, BSIG, TKÜV),
   - Artikel 11 und 12: Außerkrafttreten des BPolG 1994, Inkrafttreten,
   - Begründung A (Allgemeiner Teil) und B (Besonderer Teil mit Einzelbegründungen „Zu § …").
3. Zu jeder Norm die Einzelbegründung im Besonderen Teil aufsuchen („Zu § …") und prüfen, ob sie eine Vorgängernorm benennt (häufige Formel: „entspricht dem bisherigen § …" oder „entspricht § … BKAG").
4. Querverweise der Norm auflösen (z. B. verweist § 53 BPolG-E auf § 43 Abs. 2 und 4 BPolG-E) und die verwiesenen Normen kurz benennen.
5. Unionsrechtliche und verfassungsgerichtliche Anker aus dem Entwurf notieren (Richtlinie (EU) 2016/680; Richtlinie (EU) 2023/977; BVerfG-Entscheidungen, jeweils zitiert nach der Drucksache).
6. Fundstellenkarte ausgeben; bei Bedarf an `normanalyse-bpolg-e` oder die §-53-Skills übergeben.

## Quellenpflicht

Einzige Primärquelle ist der beiliegende Volltext [`references/gesetzentwurf-bpolg.md`](../../references/gesetzentwurf-bpolg.md) (BT-Drs. 21/3051; Register: [`references/QUELLEN.md`](../../references/QUELLEN.md)). Fundstellen werden nach Artikel, Paragraf, Absatz und Begründungsteil zitiert, nicht nach Zeilennummern der Datei. Aussagen über das geltende BPolG 1994, die über die Wiedergabe im Entwurf hinausgehen, werden als zu verifizieren gekennzeichnet (Livecheck: gesetze-im-internet.de). Im Übrigen gilt [`references/zitierweise.md`](../../../references/zitierweise.md).

## Ausgabeformat

Fundstellenkarte in vollständigen Sätzen mit einer kompakten Tabelle (Norm — Regelungsgegenstand — Einzelbegründung — Vorgängernorm — Querverweise). Es gilt die Ausformulierungspflicht des Repositoriums: keine reinen Stichwortlisten als Endprodukt. Formatierte Dokumente verwenden, soweit technisch möglich, Times New Roman 11 pt und ausschließlich dezimale Gliederung; bei Markdown- oder Chat-Ausgabe wird dieser Formatstandard als Exporthinweis mitgegeben.

## Beispiele

**Beispiel 1:** „Wo finde ich die Begründung zu § 53?" → Karte: § 53 BPolG-E (Abschnitt 2, Unterabschnitt Datenübermittlung) — Einzelbegründung „Zu § 53" im Besonderen Teil — Querverweise § 43 Abs. 2 und 4, §§ 41 und 61 BZRG — Verantwortungsregel in Abs. 6.

**Beispiel 2:** „Was ändert der Entwurf am BKAG?" → Artikel 4 des Entwurfs mit Einzelbegründung „Zu Artikel 4"; Änderungen einzeln benannt und belegt.

**Beispiel 3:** „Welche Norm des Entwurfs entspricht dem alten § 32 BPolG?" → Suche über die Formel „entspricht dem bisherigen § 32" in der Einzelbegründung; Ergebnis mit Fundstelle, Abweichungen laut Begründung benannt.
