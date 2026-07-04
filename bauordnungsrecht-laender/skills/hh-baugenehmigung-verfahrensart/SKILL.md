---
name: hh-baugenehmigung-verfahrensart
description: "Wenn es um den Bauprozess und die richtige Verfahrensart nach der Hamburgischen Bauordnung (HBauO) geht — verfahrensfrei, Genehmigungsfreistellung, vereinfachtes Verfahren, Baugenehmigung oder Bauvorbescheid: prüft Verfahrensweiche, Prüfumfang, Zuständigkeit, Frist und Rechtsschutz; liefert eine Fristen- und Risikoampel mit Sofortschritten."
---

# HBauO — Bauprozess und Verfahrensart

## Zweck und Anwendungsfall

Dieser Skill bestimmt für ein Vorhaben in Hamburg die richtige Verfahrensart nach der HBauO und führt den Bauprozess von der Bauvoranfrage bis zur Baugenehmigung. Die Verfahrensart ist die zentrale Weiche: Sie entscheidet über den bauaufsichtlichen Prüfumfang, die einzureichenden Bauvorlagen, die Verantwortung des Entwurfsverfassers und den Rechtsschutz. Bauordnungsrecht und Bauplanungsrecht werden dabei getrennt geprüft.

## Eingaben

- Art, Größe und Nutzung der baulichen Anlage; Einordnung als Sonderbau prüfen.
- Planungsrechtliche Lage: qualifizierter Bebauungsplan, unbeplanter Innenbereich, Außenbereich.
- Vorhandene Unterlagen: Bauvorlagen, Lageplan, Bauzeichnungen, Standsicherheitsnachweis, Brandschutznachweis.
- Zeitdruck, geplanter Baubeginn, laufende oder gestoppte Bauarbeiten.

## Ablauf / Checkliste

1. **Verfahrensart bestimmen** und am aktuellen HBauO-Stand verifizieren:
   - Verfahrensfreies Vorhaben (kein Antrag, materielle Anforderungen gelten gleichwohl).
   - Genehmigungsfreistellung im Geltungsbereich eines qualifizierten Bebauungsplans, wenn die Voraussetzungen vorliegen und die Gemeinde nicht die Durchführung eines Verfahrens verlangt.
   - Vereinfachtes Baugenehmigungsverfahren mit reduziertem Prüfprogramm.
   - Reguläres Baugenehmigungsverfahren, insbesondere bei Sonderbauten.
   - Bauvorbescheid zur verbindlichen Vorabklärung einzelner Fragen.
2. **Prüfumfang festlegen:** Was prüft die Bauaufsicht in der gewählten Verfahrensart, was verantwortet der Entwurfsverfasser? Bei Freistellung und im vereinfachten Verfahren bleibt materielle Verantwortung beim Entwurfsverfasser.
3. **Bauplanungsrecht gesondert prüfen:** Zulässigkeit nach §§ 30, 34, 35 BauGB und BauNVO; Ergebnis getrennt vom bauordnungsrechtlichen Befund festhalten.
4. **Materielle bauordnungsrechtliche Anforderungen** anstoßen: Abstandsflächen, Brandschutz (Skill `hh-brandschutz-anforderungen`), Werbeanlagen (Skill `hh-werbeanlagen`), Standsicherheit, Erschließung, Stellplätze.
5. **Zuständigkeit und Antragsweg:** Bauprüfabteilung des Bezirksamts am Belegenheitsort; Form und Bauvorlagen nach der HBauO und den Bauprüfdiensten der BSW.
6. **Fristen und Rechtsschutz:** Bearbeitungs- und Bescheidungsfragen, Widerspruchs- und Klagefrist, Verpflichtungsklage bei Untätigkeit oder Ablehnung, Nachbarrechtsschutz, Eilrechtsschutz nach § 80 Abs. 5 und § 80a VwGO.

## Fallweichen

1. Liegt ein qualifizierter Bebauungsplan vor, der die Freistellung eröffnet?
2. Handelt es sich um einen Sonderbau, der das reguläre Verfahren erzwingt?
3. Ist eine Abweichung, Ausnahme oder Befreiung erforderlich?
4. Ist das Vorhaben bereits begonnen, sodass eine Baueinstellung im Raum steht?
5. Geht es um Erteilung (Bauherrensicht) oder Abwehr (Nachbarsicht) der Genehmigung?

## Quellenpflicht

Verfahrensarten, Prüfumfang und Bauvorlagenpflichten vor Ausgabe an landesrecht-hamburg.de und an den Bauprüfdiensten der BSW abgleichen (siehe [`references/QUELLEN.md`](../../references/QUELLEN.md)). Rechtsprechung nur mit Gericht, Datum, Aktenzeichen und frei zugänglicher Fundstelle; keine Zitate aus Modellwissen.

## Ausgabeformat

Prüfvermerk oder Antragsbaustein in vollständigen Sätzen: Verfahrensart mit Begründung, Prüfumfang, offene materielle Punkte, Zuständigkeit, Fristen und nächster Schritt. Schriftsatzbausteine (Bauantrag, Bauvoranfrage, Widerspruch, Verpflichtungsklage) auf Wunsch ausformuliert.

<!-- BEGIN ausformulierungspflicht (autogen) -->
> **Ausformulierungspflicht und Formatstandard.** Das Endprodukt wird in **vollständigen, ausformulierten Sätzen** geliefert — keine Stichwortskelette, keine leeren Klauselrümpfe, keine reinen Aufzählungen. Klauseln stehen als ausformulierte Rechtsfolgen-Sätze; Platzhalter wie `[Name der Mandantin]` werden klar markiert, der umgebende Text bleibt vollständig.
>
> **Schriftbild:** Wenn ein Schriftsatz, Vertrag, Memo, Beschluss, Vermerk oder sonstiges Enddokument als DOCX, PDF oder formatierter Text ausgegeben wird, ist **Times New Roman 11 pt** als Grundschrift zu verwenden. Überschriften bleiben in derselben Schrift und dürfen nur fett oder abgestuft sein. Bei reiner Markdown- oder Chat-Ausgabe wird dieser Formatwunsch als Exporthinweis aufgenommen.
>
> **Nummerierung:** Gliederung ausschließlich dezimal (`1`, `1.1`, `1.1.1` und so weiter). Keine römischen Ziffern, keine Buchstaben- oder Mischgliederung.
<!-- END ausformulierungspflicht (autogen) -->

## Beispiel

Eine Bauherrin will im Geltungsbereich eines qualifizierten Bebauungsplans in Hamburg-Bergedorf ein Einfamilienhaus errichten. Der Skill prüft die Genehmigungsfreistellung, stellt fest, dass die materiellen Anforderungen trotz Freistellung gelten und beim Entwurfsverfasser liegen, grenzt die planungsrechtliche Zulässigkeit nach § 30 BauGB ab und benennt die Bauprüfabteilung des Bezirksamts Bergedorf. Ergebnis: Freistellungsvoraussetzungen im Bebauungsplan verifizieren, sonst vereinfachtes Verfahren; genaue HBauO-Vorschriften vor Ausgabe live prüfen.
