---
name: hh-werbeanlagen
description: "Wenn es um Werbeanlagen und Warenautomaten nach der Hamburgischen Bauordnung (HBauO) geht — Anlagenbegriff, Genehmigungsbedürftigkeit, Zulässigkeit nach Baugebiet, Verunstaltungsverbot und Werbeverbotszonen: prüft materielle Zulässigkeit, Verfahrensart, Zuständigkeit und Frist; liefert eine Fristen- und Risikoampel mit Sofortschritten."
---

# HBauO — Werbeanlagen

## Zweck und Anwendungsfall

Dieser Skill prüft die bauordnungsrechtliche Zulässigkeit von Werbeanlagen und Warenautomaten in Hamburg nach der HBauO: ob eine Werbeanlage im Sinne der Bauordnung vorliegt, ob sie verfahrensfrei oder genehmigungsbedürftig ist, ob sie am vorgesehenen Standort zulässig ist und ob das Verunstaltungsverbot oder eine Werbeverbotszone entgegensteht. Der Skill trennt die bauordnungsrechtliche Prüfung von etwaigen planungsrechtlichen, straßenrechtlichen (Sondernutzung) und denkmalschutzrechtlichen Schnittstellen.

## Eingaben

- Art der Werbeanlage: Schild, Ausleger, Pylon, Leuchtwerbung, Wechsel- oder Digitalwerbung, Fahnenmast, Warenautomat.
- Standort: Gebäudefassade, Dach, freistehend; Baugebiet nach BauNVO; Innenstadt-, Wohn- oder Gewerbelage.
- Maße, Beleuchtung, Bewegtbild; Anbringung an bestehender oder geplanter baulicher Anlage.
- Besonderheiten: Denkmal oder Denkmalensemble, Werbeverbotszone, Sichtbeziehung, Straßenraum.

## Spezialwissen: Hamburger Verwaltungspraxis (Bauprüfdienst 5/2013)

Die Bauaufsicht hat ihre Anwendungspraxis im Bauprüfdienst (BPD) 5/2013 „Werbeanlagen" niedergelegt (siehe [`references/QUELLEN.md`](../../references/QUELLEN.md)). Der BPD ist eine Verwaltungshilfe ohne bindende Außenwirkung; er gibt den Stand 2013 mit den damaligen HBauO-Paragrafen wieder. Jede der folgenden Paragrafennummern ist vor Ausgabe gegen die aktuelle HBauO-Fassung (BauOHA 2025) abzugleichen.

- **Legaldefinition:** Werbeanlagen sind nach § 13 Abs. 1 HBauO alle ortsfesten Einrichtungen, die der Ankündigung oder Anpreisung oder als Hinweis auf Gewerbe oder Beruf dienen und vom öffentlichen Verkehrsraum aus sichtbar sind. Für nicht-bauliche Werbeanlagen gelten die Gestaltungsvorschriften sinngemäß. Abzugrenzen sind Hinweisschilder (bloße Orientierung) und Schaufensterdekoration (§ 13 Abs. 4 HBauO).
- **Verfahrensarten (nach BPD, live prüfen):** verfahrensfreie Werbeanlagen nach § 60 HBauO in Verbindung mit Anlage 2 Ziffer 11 (unter anderem Ansichtsfläche bis 1 m², Automaten, temporär bis zwei Monate, an der Stätte der Leistung in Gewerbe-, Industrie- und Sondergebieten bis 10 m Höhe); vereinfachtes Genehmigungsverfahren nach § 61 HBauO (dort wird § 13 HBauO gerade nicht geprüft, die Verantwortung liegt beim Antragsteller); konzentriertes Baugenehmigungsverfahren nach § 62 HBauO, das die denkmalrechtliche Genehmigung einschließt.
- **Materielle Gestaltungsanforderung:** § 12 Abs. 1 und 2 HBauO (Verunstaltungsabwehr für die Anlage selbst, im Zusammenhang mit dem Gebäude und gegenüber der Umgebung; positive Baupflege). Bei besonders großen Anlagen ist das Verhältnis zur Umgebung entscheidend.
- **Sechs Unzulässigkeitsgruppen nach § 13 Abs. 3 HBauO:** Verkehrsgefährdung (Nr. 1), störende Häufung und Umfang (Nr. 2, in der Regel ab drei Anlagen im Wahrnehmungsbereich), Böschungen/Brücken/Ufer/Bäume (Nr. 3), öffentliche Gebäude (Nr. 4), Wechsellicht (Nr. 5), Vorgärten (Nr. 6).
- **Gebietsbezogene Gestaltungsverordnungen (§ 81 HBauO):** unter anderem RathausmarktVO, BinnenalsterVO, AußenalsterVO, AlsterfleetVO, GestaltungsVO Deichstraße, SpeicherstadtVO, GestaltungsVO Palmaille, GestaltungsVO Neu-Altona, SachsentorVO. Am Belegenheitsort gesondert prüfen.
- **Schnittstellen (BPD Abschnitt 6):** straßenrechtliche Sondernutzungserlaubnis nach § 19 HWG auf öffentlichem Grund und auf öffentlich genutztem Privatgrund (§ 25 Abs. 1 HWG); Denkmalschutz nach §§ 8, 9 HmbDSchG; Bundesfernstraßen nach § 9 FStrG (Anbauverbot 40 m an Autobahnen, 20 m an Bundesfernstraßen; Zustimmungszonen bis 100 m bzw. 40 m; RSA 2/04); Verkehrssicherheit nach § 33 StVO; Natur- und Landschaftsschutz, Wasserrecht (§ 10a HWaG); Hafengebiet nach § 6 Abs. 3 HafenEG mit Zuständigkeit der Hamburg Port Authority.
- **Bauvorlagen:** § 5 BauVorlVO.
- **Wechsellicht, LED und Digitalwerbung** werden im Skill `hh-werbeanlagen-spezial-wechsellicht-led` vertieft (WechsellichtVO, § 13 Abs. 3 Nr. 5 HBauO, Abweichung nach § 69 HBauO außerhalb der Verordnungsgebiete).

## Ablauf / Checkliste

1. **Anlagenbegriff:** Prüfen, ob eine Werbeanlage im bauordnungsrechtlichen Sinne vorliegt (Anlage der Außenwerbung an fester Stätte) und ob Eigen- oder Fremdwerbung.
2. **Verfahrensart:** Klären, ob die Anlage verfahrensfrei ist (typisch: kleinere Anlagen, Werbung an der Stätte der Leistung) oder genehmigungsbedürftig; HBauO-Katalog vor Ausgabe live prüfen.
3. **Materielle Zulässigkeit nach Standort:** Zulässigkeit im jeweiligen Baugebiet; besondere Zurückhaltung in reinen und allgemeinen Wohngebieten; Zulässigkeit in Gewerbe- und Kerngebieten.
4. **Verunstaltungsverbot:** Prüfen, ob die Anlage das Straßen-, Orts- oder Landschaftsbild verunstaltet oder störend häuft.
5. **Verbotszonen und Sonderregime:** Werbeverbots- oder Gestaltungssatzungen, Sichtbeziehungen, Verkehrssicherheit (blend- und ablenkungsrelevante Leucht- und Digitalwerbung).
6. **Schnittstellen:** Denkmalschutz (Plugin `denkmalschutzrecht`), straßenrechtliche Sondernutzung bei Anlagen im oder über dem öffentlichen Verkehrsraum, örtliche Gestaltungsvorschriften.
7. **Zuständigkeit und Frist:** Bauprüfabteilung des Bezirksamts; Rechtsschutz gegen Ablehnung oder Beseitigungsanordnung (Widerspruch, Verpflichtungs- oder Anfechtungsklage, Eilrechtsschutz).

## Fallweichen

1. Liegt überhaupt eine Werbeanlage im Sinne der HBauO vor?
2. Ist die Anlage verfahrensfrei oder genehmigungsbedürftig?
3. In welchem Baugebiet steht sie und passt sie dorthin?
4. Steht das Verunstaltungsverbot oder eine Verbotszone entgegen?
5. Bestehen denkmal- oder straßenrechtliche Schnittstellen?

## Quellenpflicht

Anlagenbegriff, Verfahrensfreiheitskatalog, Zulässigkeitsvoraussetzungen und Verunstaltungsverbot vor Ausgabe an landesrecht-hamburg.de und am Bauprüfdienst (BPD) 5/2013 „Werbeanlagen" abgleichen (siehe [`references/QUELLEN.md`](../../references/QUELLEN.md)); die im BPD genannten Paragrafen gegen die aktuelle HBauO-Fassung (BauOHA 2025) prüfen, da der BPD den Stand 2013 wiedergibt. Örtliche Gestaltungsverordnungen nach § 81 HBauO gesondert prüfen. Rechtsprechung nur mit Aktenzeichen, Datum und frei zugänglicher Fundstelle.

## Ausgabeformat

Prüfvermerk zur Werbeanlage in vollständigen Sätzen: Anlagenbegriff, Verfahrensart, Zulässigkeit nach Standort, Verunstaltungs- und Verbotszonenprüfung, Schnittstellen, Zuständigkeit und nächster Schritt. Auf Wunsch Antrag oder Widerspruch ausformuliert.

<!-- BEGIN ausformulierungspflicht (autogen) -->
> **Ausformulierungspflicht und Formatstandard.** Das Endprodukt wird in **vollständigen, ausformulierten Sätzen** geliefert — keine Stichwortskelette, keine leeren Klauselrümpfe, keine reinen Aufzählungen. Klauseln stehen als ausformulierte Rechtsfolgen-Sätze; Platzhalter wie `[Name der Mandantin]` werden klar markiert, der umgebende Text bleibt vollständig.
>
> **Schriftbild:** Wenn ein Schriftsatz, Vertrag, Memo, Beschluss, Vermerk oder sonstiges Enddokument als DOCX, PDF oder formatierter Text ausgegeben wird, ist **Times New Roman 11 pt** als Grundschrift zu verwenden. Überschriften bleiben in derselben Schrift und dürfen nur fett oder abgestuft sein. Bei reiner Markdown- oder Chat-Ausgabe wird dieser Formatwunsch als Exporthinweis aufgenommen.
>
> **Nummerierung:** Gliederung ausschließlich dezimal (`1`, `1.1`, `1.1.1` und so weiter). Keine römischen Ziffern, keine Buchstaben- oder Mischgliederung.
<!-- END ausformulierungspflicht (autogen) -->

## Beispiel

Ein Betreiber möchte an einer Fassade in einem allgemeinen Wohngebiet in Hamburg-Eimsbüttel eine großformatige Leuchtwerbung für Fremdwerbung anbringen. Der Skill bejaht den Anlagenbegriff, ordnet die Anlage als genehmigungsbedürftig ein, sieht in Fremdwerbung dieser Größe in einem Wohngebiet erhebliche Zulässigkeitszweifel und prüft das Verunstaltungsverbot sowie die Ablenkungswirkung der Leuchtwerbung. Ergebnis: Risikoampel Gelb bis Rot; die einschlägigen HBauO-Vorschriften und eine etwaige Gestaltungssatzung werden vor Ausgabe live verifiziert.
