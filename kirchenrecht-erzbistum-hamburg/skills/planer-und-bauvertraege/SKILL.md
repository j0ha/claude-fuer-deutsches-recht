---
name: planer-und-bauvertraege
description: "Wenn es um Planer- oder Bauverträge einer Kirchengemeinde im Erzbistum Hamburg geht: wählt das richtige Vertragsmuster des Erzbistums (Architektenvertrag AV mit Berechnung und Stufenbeauftragung, TGA-Planervertrag TA, Tragwerksplanung TWP, kleiner Planervertrag für Gutachter, Freianlagen, Bauvertrag nach VOB/B, Beauftragungsformular des Generalvikariats), füllt es zum unterschriftsreifen Entwurf aus, steuert die stufenweise Beauftragung und prüft die Genehmigungspflichten nach § 50 KVVG."
---

# Planer- und Bauverträge aus den Mustern des Erzbistums

## Zweck und Anwendungsfall

Für Baumaßnahmen der Kirchengemeinden stellt das Erzbistum Hamburg geprüfte Vertragsmuster bereit ([`references/Bau/`](../../references/QUELLEN.md)). Der Skill wählt das passende Muster, erstellt daraus einen vollständigen, unterschriftsreifen Vertragsentwurf, steuert die Stufenbeauftragung und hängt den Genehmigungsweg nach § 50 KVVG an. Er ersetzt keine staatlich-rechtliche Prüfung von VOB/B- und HOAI-Fragen, benennt sie aber.

## Eingaben

- **Rolle** und **Kirchengemeinde** (Auftraggeberin; bei Beauftragung über das Generalvikariat: Vertretungsverhältnis).
- **Leistung:** Objektplanung, technische Gebäudeausrüstung (mit Anlagengruppen), Tragwerksplanung, Gutachten, Freianlagen oder Bauausführung (Gewerk).
- **Projektdaten:** Objekt, Maßnahmenbeschreibung, Kostenrahmen, gewünschte Leistungsphasen oder Stufen, Termine.
- **Vertragspartner:** Name, Anschrift, Vertretung.

## Ablauf / Checkliste

1. **Muster wählen:**
   - Architektenvertrag: Anleitung ([`references/Bau/AV/0-Anleitung-AV.md`](../../references/Bau/AV/0-Anleitung-AV.md)), Berechnungsformular (`1-Berechnung-AV`), Vertragstext (`2-AV`), Stufenbeauftragung (`AV-Stufenbeauftragung`), Abnahmeprotokoll (Anlage 7). Hinweis: Das Original arbeitet mit gekoppelter Excel- und Word-Datei der Rechtsabteilung; die Muster hier dienen der inhaltlichen Vorbereitung.
   - TGA-Planervertrag (TA) mit Auswahl der Anlagengruppen 1 bis 8 (`references/Bau/TA/`),
   - Tragwerksplanung (TWP) (`references/Bau/TWP/`),
   - kleiner Planervertrag für Gutachter und kleine Leistungen (`references/Bau/Kleiner_Planervertrag_Gutachter.md`),
   - Freianlagen (`references/Bau/Freianlagen/Freianlagen_Muster.md`),
   - Bauvertrag über Bauleistungen nach VOB/B (`references/Bau/Bauvertrag.md`; VOB/B als Vertragsbestandteil, keine AGB des Auftragnehmers),
   - Beauftragungsformular des Generalvikariats im Namen und für Rechnung der Kirchengemeinde (`references/Bau/Beauftragung_Pfarreien_EBHH.md`).
2. **Entwurf ausfüllen:** Alle Musterfelder mit den Projektdaten belegen; fehlende Angaben als markierte Platzhalter (`[Angebot vom TT.MM.JJJJ]`); Vorhabensbeschreibung, Leistungsumfang, Vergütung, Termine, Subunternehmerklausel und Nachweispflichten vollständig ausformulieren.
3. **Stufenbeauftragung steuern:** Erst beauftragte Stufen binden; weitere Stufen nur durch gesonderte Beauftragung nach dem Stufen-Muster; kein Anspruch des Planers auf Folgestufen. Jede weitere Stufe erneut auf Beschluss- und Genehmigungslage prüfen.
4. **Kirchenrechtlicher Weg:** Zuständigkeit des Bauausschusses (Anlage 2 KVVG), Beschluss, dann § 50-Check: Architekten- und Ingenieurverträge wertunabhängig genehmigungspflichtig (§ 50 Absatz 1 Nummer 1 Buchstabe i KVVG), Bauverträge als Werkverträge über 30000 Euro (Nummer 2 Buchstabe d); Vertretungs- und Unterschriftenkette nach §§ 42, 49 KVVG (`vertretung-unterschrift-siegel`).
5. **Übergabe:** Entwurf, Anlagenliste, Beschlussvorlage und Genehmigungsantrag als Paket; Abnahme später über `abnahme-und-maengel`.

## Quellenpflicht

Vertragsinhalte aus den beiliegenden Mustern; kirchenrechtliche Pflichten aus KVVG und RahO-VIR mit Paragraf (Register: [`references/QUELLEN.md`](../../references/QUELLEN.md)). Keine Internet-Recherche; maßgeblich ist das Kirchliche Amtsblatt. VOB/B- und HOAI-Detailfragen werden benannt und zur Prüfung nach staatlichem Recht empfohlen (Repository-Plugins zum Bau- und Architektenrecht).

## Ausgabeformat

Vertragsentwürfe vollständig ausformuliert und unterschriftsreif: Rubrum, Präambel beziehungsweise Vorhabensbeschreibung, alle Hauptpflichten, Vergütung, Termine, Leistungsstörungsregeln des Musters, Schlussbestimmungen, Unterschriftenblock mit Siegelvermerk. Skelett-Verträge sind als Endprodukt verboten (Ausformulierungspflicht). Times New Roman 11 pt, dezimale Gliederung (1, 1.1, 1.1.1); bei Markdown-Ausgabe als Exporthinweis.

## Beispiele

- „Erstelle den Architektenvertrag für die Dachsanierung, Leistungsphasen 1 bis 4 als erste Stufe." → AV-Entwurf mit Stufenregelung, Hinweis auf Berechnungsformular, Beschlussvorlage und Genehmigungsantrag (Buchstabe i).
- „Wir brauchen einen Statiker für die Empore." → TWP-Muster, kleiner Leistungsumfang prüfen (gegebenenfalls kleiner Planervertrag), § 50-Check.
- „Die Malerfirma soll nach VOB beauftragt werden, 42000 Euro." → Bauvertragsmuster mit VOB/B-Einbeziehung, Genehmigungspflicht nach Nummer 2 Buchstabe d, Beauftragungsweg.
