---
name: kurzgutachten-wissenschaft
description: "Wenn ein wissenschaftliches Kurzgutachten zu einer Norm oder Normgruppe des Entwurfs zum Bundespolizeigesetz (BT-Drs. 21/3051) zu erstellen ist — für Aufsatzvorarbeiten, Lehrstuhlprojekte, Gutachtenaufträge oder vertiefte Seminararbeit: ergebnisoffene Prüfung im Gutachtenstil mit sauberer Trennung von Befund (was der Entwurf regelt und begründet) und Bewertung (verfassungs- und unionsrechtliche Maßstäbe), offen ausgewiesenen Streitfragen und einer Verifikationsliste für die Literaturrecherche. Typische Auslöser: Gutachten zur Vereinbarkeit des § 53 BPolG-E mit dem Grundsatz der hypothetischen Datenneuerhebung, Aufsatzskizze zur Übermittlungssystematik, Vorarbeit für eine Kommentierung."
---

# Wissenschaftliches Kurzgutachten zum BPolG-E

## Zweck und Anwendungsfall

Produktskill für die Wissenschaftsperspektive: liefert ein ergebnisoffenes Kurzgutachten im Gutachtenstil — anders als die Stellungnahme (`stellungnahme-anhoerung`) ohne Positionierungsauftrag. Der Skill trennt strikt zwischen dem, was die Drucksache trägt, und dem, was erst die Literatur- und Rechtsprechungsrecherche klären kann, und macht diese Grenze im Text sichtbar.

## Eingaben

- **Gutachtenfrage:** Präzise Fragestellung (zur Not gemeinsam schärfen — eine unscharfe Frage ist der häufigste Mangel).
- **Gegenstand:** Norm oder Normgruppe des BPolG-E; Standard dieses Plugins: §§ 42 ff. und 53 bis 57.
- **Zielformat:** Kurzgutachten, Aufsatzskizze mit Thesen oder Vorarbeit für eine Kommentierung.
- **Beigebrachte Quellen:** Vom Nutzer bereitgestellte Aufsätze, Kommentierungen oder Entscheidungen (nur diese dürfen als Literatur zitiert werden).

## Ablauf / Checkliste

1. **Gutachtenfrage festlegen** und in Obersätze übersetzen (methodische Unterstützung: Plugin `methodenlehre-buergerliches-recht`, dort Obersatzbildung und Auslegungsmethoden entsprechend).
2. **Befund erheben:** Wortlaut, Systematik und Einzelbegründung der geprüften Normen aus dem Volltext; Herkunft (Vorgänger- und Vorbildnormen laut Begründung); im Entwurf zitierte Maßstäbe (BVerfG-Entscheidungen, JI-Richtlinie, Richtlinie (EU) 2023/977) — alles mit Fundstellen der Drucksache.
3. **Maßstab bilden:** Verfassungs- und unionsrechtliche Prüfungsmaßstäbe offenlegen, soweit sie sich aus den im Entwurf zitierten Quellen ergeben; darüber hinausgehende Maßstabsbildung ausdrücklich als These kennzeichnen und in die Verifikationsliste aufnehmen. Vertiefung über die Plugins `verfassungsrecht`, `verhaeltnismaessigkeitspruefer` und `datenschutzrecht`.
4. **Subsumtion und Bewertung:** Gutachtenstil; Gegenpositionen fair darstellen; wo der Entwurf schweigt oder mehrdeutig ist, beide Lesarten durchprüfen.
5. **Streitstand kennzeichnen:** Offene Fragen als solche ausweisen — nicht durch scheinbare Literaturbelege schließen. Keine Kommentar- oder Aufsatzfundstellen aus Modellwissen; das ist in diesem Repositorium strikt verboten.
6. **Verifikationsliste anfügen:** Für jede offene Frage die Rechercherichtung benennen (amtliche und frei zugängliche Quellen: bverfg.de, eur-lex.europa.eu, gesetze-im-internet.de; Anker-Liste [`references/leitentscheidungen-anker.md`](../../../references/leitentscheidungen-anker.md)).
7. **Endkontrolle:** `redteam-qualitygate` vor Weitergabe.

## Quellenpflicht

Einzige Primärquelle ist [`references/gesetzentwurf-bpolg.md`](../../references/gesetzentwurf-bpolg.md) (BT-Drs. 21/3051; Register: [`references/QUELLEN.md`](../../references/QUELLEN.md)). Literatur wird ausschließlich zitiert, wenn der Nutzer die Quelle bereitstellt oder ein lizenzierter Live-Zugriff sie verifiziert; Rechtsprechung darüber hinaus nur mit den im Entwurf enthaltenen Fundstellen. Zitierformat nach [`references/zitierweise.md`](../../../references/zitierweise.md): Rechtsprechung vor Literatur, neueste zuerst.

## Ausgabeformat

Kurzgutachten in vollständigen, ausformulierten Sätzen mit dezimaler Gliederung nach der Memo-Standardstruktur des Repositoriums: 1 Sachverhalt beziehungsweise Regelungslage (knapp), 2 Gutachtenfrage, 3 Kurzantwort (ein Satz), 4 rechtliche Bewertung im Gutachtenstil, 5 Gesamtergebnis, 6 Risiken und offene Punkte (mit Verifikationsliste), 7 Quellenverzeichnis. Es gilt die Ausformulierungspflicht des Repositoriums: keine Skelette, keine Halbsätze. Formatstandard Times New Roman 11 pt, ausschließlich dezimale Gliederung; bei Markdown- oder Chat-Ausgabe als Exporthinweis.

## Beispiele

**Beispiel 1:** „Genügt § 53 Abs. 2 BPolG-E dem Grundsatz der hypothetischen Datenneuerhebung?" → Kurzgutachten: Befund aus § 43 Abs. 2 und § 53 Abs. 2 samt Begründung, Maßstab aus dem im Entwurf zitierten BKAG-Urteil, ergebnisoffene Subsumtion, Verifikationsliste zur Rezeption in der Literatur.

**Beispiel 2:** „Aufsatzskizze: Die Übermittlungssystematik der §§ 53 bis 57 BPolG-E." → Thesenpapier mit Gliederungsvorschlag, je These Befund und offene Forschungsfrage.

**Beispiel 3:** „Prüfe die Kennzeichnungspflicht des § 47 als Funktionsvoraussetzung der Zweckbindung." → Kurzgutachten mit Schwerpunkt Systematik und Vollzugstauglichkeit; Übergabe der Kritikpunkte an `stellungnahme-anhoerung`, falls gewünscht.
