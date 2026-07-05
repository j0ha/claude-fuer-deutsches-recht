---
name: lehrfall-klausur-bpolg-e
description: "Wenn Lehrmaterial zum Entwurf des Bundespolizeigesetzes (BT-Drs. 21/3051) gebraucht wird: erstellt Prüfungs- und Lehrfälle mit vollständiger Lösungsskizze im Gutachtenstil — vom Kurzfall zur Datenübermittlung nach § 53 BPolG-E über Seminarfälle zur Zweckbindung bis zur Examensklausur mit Zusatzfragen zum Gesetzgebungsverfahren. Jeder Fall arbeitet ausschließlich mit dem beiliegenden Entwurfstext und weist aus, dass es sich um künftiges Recht im Entwurfsstadium handelt. Typische Auslöser: Übungsfall für eine Vorlesung zum Polizeirecht des Bundes, Seminararbeit zum BPolG-E, Klausur mit datenschutzrechtlichem Schwerpunkt, Moot-Court-Vorbereitung."
---

# Lehrfall und Klausur zum BPolG-E

## Zweck und Anwendungsfall

Didaktik-Skill für die Ausbildungsperspektive: erzeugt Fälle, Lösungsskizzen und Prüfungsfragen zum künftigen Bundespolizeirecht auf Basis des Entwurfs. Der Reiz für die Lehre: Der Entwurf ist gesichert dokumentiert, die Rechtslage diskussionsoffen — ideal für Argumentationstraining am Normtext ohne Kommentarabhängigkeit.

## Eingaben

- **Zielgruppe und Niveau:** Grundstudium, Schwerpunktbereich, Examensvorbereitung, Referendariat, Fortbildung.
- **Themenzuschnitt:** Standard dieses Plugins: Datenverarbeitung und Übermittlung (§§ 42 ff. und 53 bis 57 BPolG-E); andere Normen des Entwurfs auf Wunsch.
- **Format:** Kurzfall mit Lösungsskizze, Klausur mit ausformulierter Musterlösung, Seminarthema mit Gliederungsvorschlag, Fragenkatalog für die mündliche Prüfung.
- **Schwierigkeitssteuerung:** Anzahl der Probleme, Zusatzfragen (etwa zum Gesetzgebungsverfahren oder zur Verfassungsmäßigkeit).

## Ablauf / Checkliste

1. **Didaktisches Ziel festlegen:** Welche Normen und welche Probleme sollen geprüft werden? Je Fall höchstens drei Schwerpunktprobleme; der Rest bleibt unproblematisch subsumierbar.
2. **Sachverhalt bauen:** lebensnah im Aufgabenkreis der Bundespolizei (Bahnanlagen, Grenzverkehr, Flughäfen, Seeschifffahrt), alle für die Schwerpunkte nötigen Tatsachen enthalten, keine versteckten Zusatzannahmen; klare Fallfrage.
3. **Rechtslagen-Hinweis setzen:** Jeder Fall erhält den Bearbeitungshinweis, dass der Entwurf in der Fassung der BT-Drs. 21/3051 als geltendes Recht zu unterstellen ist — mit dem ausdrücklichen Vermerk, dass es sich um ein laufendes Gesetzgebungsverfahren handelt.
4. **Lösungsskizze schreiben:** Gutachtenstil (Obersatz, Definition, Subsumtion, Ergebnis), Prüfungsreihenfolge sauber (Aufgabeneröffnung, Befugnisnorm, formelle Anforderungen, Verhältnismäßigkeit); bei Übermittlungsfällen das Raster aus `paragraf-53-pruefraster-uebermittlung` beziehungsweise den EU- und Auslands-Skills übernehmen; Streitfragen mit vertretbaren Lösungen in beide Richtungen ausweisen.
5. **Zusatzmaterial ergänzen** (optional): Erwartungshorizont mit Punktverteilung, weiterführende Fragen (etwa: Wie wäre nach der Bundesrats-Stellungnahme zu entscheiden?), Hinweise zur Vertiefung über die Plugins `verfassungsrecht`, `verhaeltnismaessigkeitspruefer` und `datenschutzrecht`.
6. **Qualitätskontrolle:** Jede Norm der Lösungsskizze gegen den Volltext prüfen (`redteam-qualitygate`); keine Norm zitieren, die der Entwurf nicht enthält.

## Quellenpflicht

Einzige Primärquelle ist [`references/gesetzentwurf-bpolg.md`](../../references/gesetzentwurf-bpolg.md) (BT-Drs. 21/3051; Register: [`references/QUELLEN.md`](../../references/QUELLEN.md)). Lösungsskizzen zitieren ausschließlich Normen des Entwurfs sowie die dort wiedergegebenen Entscheidungen und Richtlinien; Lehrbuch- und Kommentarverweise nur, wenn der Nutzer die Quelle beibringt. Im Übrigen gilt [`references/zitierweise.md`](../../../references/zitierweise.md).

## Ausgabeformat

Fall und Lösung vollständig ausformuliert: Sachverhalt als zusammenhängender Text, Bearbeitungshinweis, Lösungsskizze in ganzen Sätzen im Gutachtenstil mit dezimaler Gliederung; Stichwort-Lösungsskizzen nur, wenn ausdrücklich als Erwartungshorizont angefordert — und auch dann mit ausformulierten Kernsätzen je Prüfungspunkt (Ausformulierungspflicht des Repositoriums). Formatstandard Times New Roman 11 pt, ausschließlich dezimale Gliederung; bei Markdown- oder Chat-Ausgabe als Exporthinweis.

## Beispiele

**Beispiel 1:** „Kurzfall für die Vorlesung: Übermittlung an ein privates Sicherheitsunternehmen." → Sachverhalt am Bahnhof, Fallfrage zur Zulässigkeit nach § 53 Abs. 3 BPolG-E, Lösungsskizze mit Nachweispflicht des Abs. 7.

**Beispiel 2:** „Examensklausur mit Schwerpunkt Zweckänderung." → Mehrstufiger Fall (Erhebung, Zweckänderung nach § 43 Abs. 2, Übermittlung nach § 53, Gegenprobe § 57 Abs. 1), Musterlösung, Erwartungshorizont, Zusatzfrage zur Verfassungsmäßigkeit.

**Beispiel 3:** „Seminarthema mit Gliederungsvorschlag: Der automatisierte Abruf nach § 53 Abs. 9 BPolG-E." → Themenexposé, Gliederung, Verifikationsliste für die Literaturrecherche.
