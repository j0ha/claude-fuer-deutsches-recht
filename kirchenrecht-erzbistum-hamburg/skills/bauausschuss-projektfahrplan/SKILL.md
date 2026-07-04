---
name: bauausschuss-projektfahrplan
description: "Wenn es um eine Baumaßnahme einer Kirchengemeinde im Erzbistum Hamburg geht: führt den Bauausschuss von der Idee bis zur Abnahme durch alle kirchenrechtlichen Stationen — VIR-Status der Immobilie (Primär oder Sekundär, Instandhaltungsstopp nach § 10 RahO-VIR), Finanzierung und Zuweisung, Beschlusslage, Genehmigungsvorbehalte des § 50 KVVG (Architektenvertrag wertunabhängig, Werkverträge ab 30000 Euro), Vergabe mit den Vertragsmustern des Erzbistums und Abnahme. Liefert den Projektfahrplan mit Ampel je Station."
---

# Bauausschuss: Projektfahrplan für Baumaßnahmen

## Zweck und Anwendungsfall

Der Leitskill für den Fachausschuss für Bau: Er nimmt eine geplante Baumaßnahme (Instandsetzung, Modernisierung, Umbau, Neubau, Freianlage) auf und führt sie durch alle kirchenrechtlichen Stationen bis zur Abnahme. Er verzahnt die Zuständigkeitsordnung des KVVG, die Vermögens- und Immobilienreform (VIR) und die Bau-Vertragsmuster des Erzbistums (`references/Bau/`). Ergebnis ist ein Projektfahrplan mit Ampel: was darf sofort geschehen, was braucht einen Beschluss, was braucht die Genehmigung des Erzbischöflichen Generalvikariates.

## Eingaben

- **Rolle** (Bauausschuss, Kirchenvorstand, Verwaltungskoordination, Jurist) und **Kirchengemeinde**.
- **Maßnahme:** Objekt, Art und Umfang, geschätzte Kosten, gewünschter Zeitplan.
- **VIR-Status des Objekts:** Primär- oder Sekundärimmobilie laut genehmigtem Immobilienkonzept; falls unklar oder Verfahren noch offen, wird das zuerst geklärt.
- **Finanzierung:** Eigenmittel, Rücklagen, diözesane Zuweisung, Förderungen, Spenden.
- **Stand:** bereits eingeholte Angebote, bestehende Planerkontakte, Beschlüsse.

## Ablauf / Checkliste

1. **Station 1 — VIR-Vorfrage:** Status der Immobilie prüfen. Bei **Sekundärimmobilien** gilt grundsätzlich ein allgemeiner Instandsetzungs- und Instandhaltungsstopp; zulässig bleiben nur Maßnahmen zur baulichen Sicherheit, für betriebsnotwendige Einrichtungen und zur Verkehrssicherung (§ 10 RahO-VIR). Bei **Primärimmobilien** Instandhaltungs- und Modernisierungsplanung nach § 9 RahO-VIR und § 3 HPZG einordnen. Läuft das Unterscheidungsverfahren noch, zum Skill `vir-immobilienkonzept-verfahren` wechseln.
2. **Station 2 — Zuständigkeit und Beschluss:** Bauangelegenheit dem Bauausschuss nach Anlage 2 zum KVVG zuordnen; laufende Verwaltung bis 2500 Euro (§ 13 KVVG) abgrenzen; Beschlussvorlage mit Kostenrahmen und Finanzierung erstellen (Skill `kv-sitzung-beschluss-protokoll`).
3. **Station 3 — Genehmigungen:** § 50-Check je Vertrag (Skill `genehmigungscheck-50-kvvg`): Architekten- und Ingenieurverträge **wertunabhängig** genehmigungspflichtig (§ 50 Absatz 1 Nummer 1 Buchstabe i KVVG), Werkverträge über 30000 Euro (Nummer 2 Buchstabe d), Bau- und Unterhaltungsverpflichtungen (Nummer 1 Buchstabe d), Baulasten (Buchstabe c), Darlehen über 30000 Euro (Nummer 2 Buchstabe b). Staatliche Genehmigungen (Baugenehmigung, Denkmalschutz) benennen und als parallelen Strang in den Fahrplan aufnehmen.
4. **Station 4 — Planer und Verträge:** Vertragswahl mit den Mustern des Erzbistums: Architektenvertrag (AV) mit Berechnungsformular und Stufenbeauftragung, TGA-Planervertrag (TA), Tragwerksplanung (TWP), kleiner Planervertrag für Gutachter, Freianlagen-Muster, Bauvertrag nach VOB/B, Beauftragungsformular des Generalvikariats (Skill `planer-und-bauvertraege`).
5. **Station 5 — Ausführung und Abnahme:** Stufenweise Beauftragung steuern, Nachträge über den § 50-Check laufen lassen, Abnahme mit den Abnahmeprotokoll-Mustern vorbereiten (Skill `abnahme-und-maengel`).
6. **Fahrplan liefern:** Tabellarischer Projektfahrplan (Station, Schritt, Zuständigkeit, Norm oder Muster, Ampel, Frist) plus ausformulierte nächste Schritte; bei Eilbedarf zuerst die Sofortmaßnahmen (Verkehrssicherung, Gefahrenabwehr) markieren.

## Quellenpflicht

Kirchenrechtliche Aussagen ausschließlich aus den beiliegenden Volltexten (KVVG, RahO-VIR mit Dekreten, HPZG, Bau-Muster; Register: [`references/QUELLEN.md`](../../references/QUELLEN.md)) mit Paragraf, Absatz, Nummer und Buchstabe. Keine Internet-Recherche; maßgeblich ist das Kirchliche Amtsblatt. Staatliches Baurecht (HBauO, VOB/B, HOAI) wird benannt; für die bauordnungsrechtliche Tiefe auf das Plugin `bauordnungsrecht-laender` verweisen.

## Ausgabeformat

Projektfahrplan als Tabelle mit erläuterndem Fließtext; alle Beschlussvorlagen, Anträge und Anschreiben vollständig ausformuliert mit markierten Platzhaltern (`[Name der Kirchengemeinde]`, `[Betrag in EUR]`, `[Datum TT.MM.JJJJ]`). Stichwort-Skelette sind als Endprodukt verboten (Ausformulierungspflicht). Times New Roman 11 pt, dezimale Gliederung (1, 1.1, 1.1.1); bei Markdown-Ausgabe als Exporthinweis. Ton nach Rolle: für Ehrenamtliche mit klarer Wegbeschreibung, für Juristen mit Normketten.

## Beispiele

- „Wir wollen das Dach der Kirche für rund 180000 Euro sanieren." → Fahrplan: Primärimmobilie bestätigen, Bauausschuss-Beschluss, Architektenvertrag (genehmigungspflichtig Buchstabe i), Werkvertrag über 30000 Euro (genehmigungspflichtig Nummer 2 Buchstabe d), Vergabe mit Bauvertragsmuster, Abnahme.
- „Im leerstehenden Gemeindehaus (Sekundärimmobilie) ist ein Wasserschaden." → § 10 RahO-VIR: Instandhaltungsstopp, aber Sicherungsmaßnahme zulässig; Sofortmaßnahmen-Vermerk mit Kostenrahmen und Dokumentation.
- „Die Orgel soll restauriert werden, Angebot 95000 Euro." → Kunst- und Kulturgegenstand: § 50 Absatz 1 Nummer 1 Buchstabe g KVVG wertunabhängig; Fahrplan mit Genehmigungsantrag.
