---
name: formulierungsvorschlag-aenderung
description: "Wenn aus Kritik am Entwurf zum Bundespolizeigesetz (BT-Drs. 21/3051) konkrete Änderungsvorschläge werden sollen: formuliert Änderungsbefehle in Legistik-Form (Einfügen, Ersetzen, Streichen mit exakter Verortung nach Paragraf, Absatz, Satz, Nummer), liefert zu jedem Vorschlag eine ausformulierte Begründung im Stil einer Ausschussdrucksache und eine Synopse geltende Entwurfsfassung gegen Vorschlagsfassung. Für Verbände, Sachverständige und Fraktionszuarbeit. Typische Auslöser: Änderungsantrag zu § 53 vorbereiten, Formulierungshilfe für den Innenausschuss, Alternativvorschlag zur Menschenrechtsklausel des § 57."
---

# Formulierungsvorschlag und Änderungsantrag zum BPolG-E

## Zweck und Anwendungsfall

Produktskill für den letzten Schritt der Stellungnahme-Arbeit: Aus einem Kritikpunkt wird ein handwerklich sauberer Änderungsvorschlag, den ein Abgeordnetenbüro oder Ausschusssekretariat unmittelbar übernehmen kann — Änderungsbefehl, Begründung, Synopse. Gesetzestechnisches Handwerkszeug liefert das Plugin `legistik-werkstatt`; dieses Skill wendet es auf die konkrete Drucksache an.

## Eingaben

- **Kritikpunkt und Änderungsziel:** Was soll die geänderte Norm anders regeln (aus `paragraf-53-analyse-kritik`, den Übermittlungs-Skills oder eigener Vorgabe)?
- **Zielnorm:** Paragraf, Absatz, Satz, Nummer, Buchstabe im BPolG-E oder in den Artikeln 2 bis 10.
- **Absender und Format:** Verbandsvorschlag, Sachverständigen-Formulierungshilfe oder Zuarbeit für einen Änderungsantrag.

## Ablauf / Checkliste

1. **Ausgangstext sichern:** Die Zielnorm wortgenau aus dem beiliegenden Volltext übernehmen — jeder Änderungsbefehl setzt auf dem exakten Entwurfswortlaut auf.
2. **Änderungsbefehl formulieren** nach den Konventionen der Gesetzgebungstechnik (Handwerkszeug: Plugin `legistik-werkstatt`): Verortung („In § 53 Absatz 3 Nummer 2 werden nach dem Wort ‚…' die Wörter ‚…' eingefügt."), bei mehreren Änderungen nummerierte Befehle in der Reihenfolge der Norm.
3. **Folgeänderungen prüfen:** Querverweise im Entwurf, die auf die geänderte Stelle zeigen (Suche im Volltext), Inhaltsübersicht des Artikels 1, betroffene Artikel des Mantelgesetzes — jede notwendige Folgeänderung als eigener Befehl.
4. **Begründung schreiben:** je Änderung eine ausformulierte Begründung im Stil einer Ausschussdrucksache — Anlass (Kritikbefund mit Fundstelle), Inhalt der Änderung, Vereinbarkeit mit den im Entwurf zitierten verfassungs- und unionsrechtlichen Maßstäben; Erfüllungsaufwand-Folgen über das Plugin `normenkontrollrat-nkr` abschätzen.
5. **Synopse bauen:** zweispaltige Gegenüberstellung Entwurfsfassung / Vorschlagsfassung mit hervorgehobenen Änderungen.
6. **Endkontrolle:** `redteam-qualitygate` — insbesondere: Zitiert der Änderungsbefehl den Entwurfswortlaut exakt? Sind alle Folgeänderungen erfasst?

## Quellenpflicht

Einzige Primärquelle ist [`references/gesetzentwurf-bpolg.md`](../../references/gesetzentwurf-bpolg.md) (BT-Drs. 21/3051; Register: [`references/QUELLEN.md`](../../references/QUELLEN.md)). Der Ausgangswortlaut jedes Änderungsbefehls wird gegen den Volltext geprüft; Begründungen zitieren Norm- und Begründungsfundstellen der Drucksache. Im Übrigen gilt [`references/zitierweise.md`](../../../references/zitierweise.md).

## Ausgabeformat

Änderungsvorschlag als vollständig ausformuliertes Dokument: 1 Änderungsbefehle (nummeriert, wortgenau), 2 Begründung je Befehl in ganzen Sätzen, 3 Synopse, 4 offene Punkte. Es gilt die Ausformulierungspflicht des Repositoriums: Begründungen sind keine Stichwortlisten; jeder Befehl ist ein vollständiger, technisch präziser Satz. Formatstandard Times New Roman 11 pt, ausschließlich dezimale Gliederung (die Nummerierung der Änderungsbefehle folgt daneben der Legistik-Konvention); bei Markdown- oder Chat-Ausgabe als Exporthinweis.

## Beispiele

**Beispiel 1:** „Die Nachweise nach § 53 Abs. 7 sollen länger aufbewahrt werden." → Änderungsbefehl zur Aufbewahrungsregel in Abs. 7 Satz 2, Begründung (Datenschutzkontrolle), Synopse.

**Beispiel 2:** „Die Verweigerungsgründe des § 57 Abs. 2 sollen für alle Auslandsübermittlungen gelten." → Änderungsbefehl zu § 57 Abs. 2 (Streichung der Beschränkung auf die §§ 54 und 55), Prüfung der Folgeänderungen in § 56, Begründung mit Menschenrechtsbezug.

**Beispiel 3:** „Formulierungshilfe: Zustimmung des Ministeriums beim automatisierten Abruf durch Protokollierungspflichten ergänzen." → Einfügungsbefehl in § 53 Abs. 9, Begründung entlang der im Entwurf zitierten Kontrollanforderungen des Bundesverfassungsgerichts.
