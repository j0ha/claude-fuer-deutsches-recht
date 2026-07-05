---
name: redteam-qualitygate
description: "Wenn ein Arbeitsprodukt dieses Plugins vor Abgabe geprüft werden soll — Stellungnahme, Kurzgutachten, Änderungsvorschlag, Prüfvermerk oder Lehrfall zum Entwurf des Bundespolizeigesetzes (BT-Drs. 21/3051): kontrolliert jedes Normzitat wortgenau gegen den beiliegenden Volltext, prüft Begründungs- und Rechtsprechungszitate auf Deckung mit der Drucksache, greift die Argumentation als Gegenseite an (Red Team), erstellt Lückenliste und Risikoampel und gibt erst dann frei. Typische Auslöser: Endkontrolle vor Versand an das Ausschusssekretariat, Zitatecheck vor Veröffentlichung, Gegenprobe vor Abgabe eines Gutachtens."
---

# Red Team und Quality Gate — Endkontrolle vor Abgabe

## Zweck und Anwendungsfall

Letzte Station vor jeder Abgabe: Das Arbeitsprodukt wird gegen die Quelle und gegen die stärkste Gegenargumentation getestet. Der Skill ist bewusst destruktiv angelegt — er sucht Fehler, keine Bestätigung. Freigabe gibt es erst, wenn Zitate, Logik und Vollständigkeit halten.

## Eingaben

- **Arbeitsprodukt:** Der vollständige Text (Stellungnahme, Gutachten, Änderungsvorschlag, Prüfvermerk, Lehrfall).
- **Abgabekontext:** Adressat, Frist, Fallhöhe (Veröffentlichung, Anhörung, interne Vorarbeit) — steuert die Prüftiefe.

## Ablauf / Checkliste

1. **Zitatecheck (hart):** Jedes Normzitat (Paragraf, Absatz, Satz, Nummer, Buchstabe) gegen den Volltext [`references/gesetzentwurf-bpolg.md`](../../references/gesetzentwurf-bpolg.md) prüfen — existiert die Norm, stimmt der wiedergegebene Inhalt wortlautgetreu, stimmt die Binnengliederung? Wörtliche Zitate zeichengenau abgleichen.
2. **Begründungs- und Rechtsprechungscheck:** Jede Aussage „laut Begründung" gegen den Begründungsteil prüfen; jede zitierte Entscheidung und Richtlinie daraufhin, ob der Entwurf sie tatsächlich so wiedergibt („zitiert nach BT-Drs. 21/3051"). Fundstellen ohne Deckung in der Drucksache oder in beigebrachten Quellen: streichen oder als zu verifizieren kennzeichnen — niemals stehen lassen.
3. **Red Team:** Die Argumentation aus der Gegenposition angreifen — bei kritischen Stellungnahmen aus Sicht des Entwurfsgebers (Begründung als Steinbruch für Gegenargumente nutzen), bei zustimmenden Texten aus Sicht der Grundrechtskritik. Die drei stärksten Gegenargumente ausformulieren und prüfen, ob das Produkt ihnen standhält oder nachgebessert werden muss.
4. **Konsistenz- und Vollständigkeitsprüfung:** Widersprüche zwischen Zusammenfassung und Einzelwürdigung, ungedeckte Forderungen (Forderung ohne Befund), fehlende Folgeänderungen bei Änderungsvorschlägen, offene Platzhalter, Verstöße gegen die Formatregeln (dezimale Gliederung, ausformulierte Sätze).
5. **Verbotskontrolle des Repositoriums:** keine Präjudizienbindungs-Argumente, keine halluzinierten Aktenzeichen oder Fundstellen, keine Kommentar- oder Aufsatzzitate aus Modellwissen.
6. **Lückenliste und Ampel:** je Befund Fundstelle im Produkt, Fehlerart, Korrekturvorschlag; Ampel grün (abgabefertig), gelb (abgabefertig nach benannten Korrekturen), rot (nicht abgabefertig — tragende Aussage ungedeckt). Bei gelb und rot: Korrekturen ausformuliert mitliefern, nicht nur benennen.

## Quellenpflicht

Prüfmaßstab ist ausschließlich der beiliegende Volltext [`references/gesetzentwurf-bpolg.md`](../../references/gesetzentwurf-bpolg.md) (BT-Drs. 21/3051; Register: [`references/QUELLEN.md`](../../references/QUELLEN.md)) sowie vom Nutzer beigebrachte Quellen. Für Zitierformat-Fragen gilt [`references/zitierweise.md`](../../../references/zitierweise.md); vertiefte Format-Prüfung über das Plugin `zitierweise-deutsches-recht`.

## Ausgabeformat

Prüfbericht in vollständigen Sätzen mit dezimaler Gliederung: 1 Prüfumfang, 2 Zitatecheck-Befunde, 3 Red-Team-Angriffe und Bewertung, 4 Konsistenzbefunde, 5 Lückenliste mit Korrekturen, 6 Ampel und Freigabeentscheidung. Es gilt die Ausformulierungspflicht des Repositoriums; Korrekturvorschläge werden als einsetzbarer Text geliefert, nicht als Stichwort. Formatstandard Times New Roman 11 pt, ausschließlich dezimale Gliederung; bei Markdown- oder Chat-Ausgabe als Exporthinweis.

## Beispiele

**Beispiel 1:** „Prüfe unsere Stellungnahme vor Versand an den Innenausschuss." → Vollprüfung mit Zitatecheck, drei Red-Team-Angriffen aus Sicht des Entwurfsgebers, Lückenliste, Ampel.

**Beispiel 2:** „Nur Zitatecheck: stimmen alle §-53-Zitate?" → Fokussierte Prüfung aller Normzitate gegen den Volltext, Abweichungstabelle mit Korrekturen.

**Beispiel 3:** „Hält unser Änderungsvorschlag der Gegenargumentation stand?" → Red-Team-Schwerpunkt: Gegenargumente aus der Einzelbegründung, Vollzugs- und Kostenargumente (Plugin `normenkontrollrat-nkr`), Nachbesserungsvorschläge.
