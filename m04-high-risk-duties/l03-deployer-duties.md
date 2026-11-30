# Lab 4.3: Betreiberpflichten nach Art. 26 und vorhandene Strukturen

**Quiz:**

<details>
<summary>Muss ein Arbeitgeber den Betriebsrat informieren, bevor eine Hochrisiko-KI am Arbeitsplatz eingesetzt wird? A) nein, nur wenn sich Beschäftigte beschweren · B) ja, vor dem Einsatz · C) nur ab 250 Beschäftigten</summary>

**B)** Vor der Inbetriebnahme oder Verwendung am Arbeitsplatz informieren Arbeitgeber die Arbeitnehmervertreter und die betroffenen Arbeitnehmer ([Art. 26 Abs. 7](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-26)). In Deutschland kommt die Mitbestimmung nach dem BetrVG hinzu.

</details>

<details>
<summary>Wie lange bewahrt ein Betreiber die automatisch erzeugten Protokolle mindestens auf? A) 30 Tage · B) zehn Jahre · C) sechs Monate</summary>

**C)** Mindestens sechs Monate, soweit die Protokolle seiner Kontrolle unterliegen und kein anderes Recht etwas anderes bestimmt ([Art. 26 Abs. 6](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-26)).

</details>

<details>
<summary>Beweist eine Zertifizierung nach ISO/IEC 42001, dass der AI Act eingehalten ist? A) nein, die Norm ist freiwillig · B) ja, sie gilt als Nachweis der Konformität · C) ja, aber nur für KMU</summary>

**A)** ISO/IEC 42001:2023 ist eine freiwillige Norm für ein KI-Managementsystem. Die Vermutung, dass Anforderungen erfüllt sind, knüpft der AI Act an harmonisierte Normen ([Art. 40](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-40)).

</details>

- [Art. 26](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-26) sammelt die Pflichten des Betreibers einer Hochrisiko-KI. Für Anhang-III-Systeme gelten sie ab 02.12.2027 bzw. ab Inbetriebnahme eines neuen Systems (Lab 3.2).
- Fast jede Pflicht hat schon einen Platz im Unternehmen: Datenschutzmanagement, Informationssicherheit (ISMS) oder internes Kontrollsystem (IKS).

## Begriffe

| Begriff | Bedeutung | Fundstelle |
| --- | --- | --- |
| Internes Kontrollsystem (IKS) | Regeln und Kontrollen, mit denen ein Unternehmen sicherstellt, dass Abläufe richtig und nachweisbar laufen | – |
| Datenschutz-Folgenabschätzung (DSFA) | Prüfung vor einer riskanten Datenverarbeitung, welche Folgen sie für Betroffene hat | Art. 35 DSGVO |
| Grundrechte-Folgenabschätzung | Prüfung vor dem Einsatz, wie sich ein Hochrisiko-System auf Grundrechte auswirken kann; nur für bestimmte Betreiber | Art. 27 |
| Harmonisierte Norm | europäische Norm, im Auftrag der Kommission erarbeitet und im Amtsblatt veröffentlicht; ihre Einhaltung begründet die Vermutung, dass Anforderungen erfüllt sind | Art. 40 |
| Betreiber-Akte | Sammelordner des Betreibers mit allen Nachweisen zu Art. 26 für ein System (Vorlage im Übungspaket) | – |

## Art. 26 als Checkliste

| Pflicht | Absatz | Wo es im Haus schon hingehört |
| --- | --- | --- |
| Verwendung gemäß Betriebsanleitung durch technische und organisatorische Maßnahmen | Abs. 1 | IKS |
| Menschliche Aufsicht durch Personen mit „Kompetenz, Ausbildung und Befugnis“ und Unterstützung | Abs. 2 | Rollen und Schulung (Lab 5.1) |
| Eingabedaten entsprechen der Zweckbestimmung und sind ausreichend repräsentativ, soweit sie der Kontrolle des Betreibers unterliegen | Abs. 4 | Datenqualität im Fachbereich |
| Betrieb überwachen, Meldeweg bei Risiken und Vorfällen | Abs. 5 | Vorfallmanagement im ISMS (Lab 4.2) |
| Automatisch erzeugte Protokolle mindestens sechs Monate aufbewahren, soweit sie seiner Kontrolle unterliegen; bei Cloud-Software vertraglich regeln | Abs. 6 | IKS, Verträge |
| Arbeitnehmervertreter und betroffene Beschäftigte vor dem Einsatz am Arbeitsplatz informieren | Abs. 7 | Personalabteilung, Betriebsrat |
| Angaben des Anbieters nach Art. 13 für die DSFA nach Art. 35 DSGVO nutzen | Abs. 9 | Datenschutzmanagement |
| Betroffene Personen (z. B. Bewerber) informieren, wenn das System Entscheidungen über sie trifft oder dabei unterstützt | Abs. 11 | Datenschutzhinweise, Stellenausschreibung |
| Mit den Behörden zusammenarbeiten | Abs. 12 | Rechtsabteilung, Geschäftsführung |

Voller Wortlaut: [00-wortlaute](../00-wortlaute.md#art-26).

## Grundrechte-Folgenabschätzung und Recht auf Erläuterung

| Regel | Für wen | Fundstelle |
| --- | --- | --- |
| Grundrechte-Folgenabschätzung vor der Inbetriebnahme | Einrichtungen des öffentlichen Rechts, private Einrichtungen, die öffentliche Dienste erbringen, Betreiber nach Anhang III Nr. 5 lit. b (Kreditwürdigkeit) und c (Lebens- und Krankenversicherung) | [Art. 27 Abs. 1](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-27) |
| Verweis auf die DSFA statt Doppelarbeit: Verweise auf deren Abschnitte oder Übernahme der Teile | wer eine DSFA schon gemacht hat | Art. 27 Abs. 4 |
| Recht auf „eine klare und aussagekräftige Erläuterung zur Rolle des KI-Systems im Entscheidungsprozess“ | Personen, die von einer Entscheidung auf Grundlage eines Anhang-III-Systems (außer Nr. 2) rechtlich oder ähnlich erheblich betroffen sind | [Art. 86 Abs. 1](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-86) |

Ein privates Unternehmen wie Nordwind braucht für seine HR-Software keine Grundrechte-Folgenabschätzung. Eine DSFA nach Art. 35 DSGVO ist bei einem Score je Bewerbung in der Regel nötig, und eine Absage ist eine erhebliche Entscheidung im Sinne von Art. 86 (**Einordnung des Kurses**). Nordwind plant deshalb, abgelehnten Bewerbern auf Verlangen die Rolle des Systems zu erläutern.

## Mitbestimmung in Deutschland

Neben Art. 26 Abs. 7 gilt das Betriebsverfassungsgesetz:

| Regel | Bezug zur KI | Fundstelle |
| --- | --- | --- |
| Mitbestimmung bei technischen Einrichtungen, die dazu bestimmt sind, Verhalten oder Leistung der Arbeitnehmer zu überwachen | Leistungs- und Verhaltensauswertung, Kameras, Protokolle mit Personenbezug | [§ 87 Abs. 1 Nr. 6 BetrVG](https://www.gesetze-im-internet.de/betrvg/__87.html) |
| Zustimmung des Betriebsrats zu Auswahlrichtlinien bei Einstellung, Versetzung, Umgruppierung, Kündigung | Score-Regeln und Kriterien einer HR-Software | [§ 95 BetrVG](https://www.gesetze-im-internet.de/betrvg/__95.html) |

## ISO/IEC 42001 und harmonisierte Normen

| | ISO/IEC 42001:2023 | Harmonisierte Normen zum AI Act |
| --- | --- | --- |
| Was | zertifizierbare Norm für ein KI-Managementsystem | europäische Normen im Auftrag der Kommission, im Amtsblatt veröffentlicht |
| Verbindlichkeit | freiwillig | freiwillig, aber mit Rechtswirkung |
| Wirkung | zeigt ein geordnetes Management; beweist nicht, dass der AI Act eingehalten ist | Vermutung, dass die abgedeckten Anforderungen erfüllt sind ([Art. 40](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-40)) |
| Stand | veröffentlicht 2023 | noch in Arbeit (Stand: 01.12.2026, vor Durchführung prüfen) |

## Nordwind-Betreiber-Akte für die HR-Software

Fertiges Beispiel für ScoreHR 3 bei der fiktiven Nordwind Logistik GmbH (Inbetriebnahme geplant 2028): [`nordwind-betreiber-akte-hr.docx`](../project/nordwind-betreiber-akte-hr.docx). Leere Vorlage für das eigene Unternehmen: [`betreiber-akte-vorlage.docx`](../project/betreiber-akte-vorlage.docx).

| Abschnitt der Akte | Grundlage | Was Nordwind festhält |
| --- | --- | --- |
| 1 System und Anbieter | Art. 3 Nr. 4, 12; Anhang III | ScoreHR 3, Version 3.4; Hochrisiko nach Anhang III Nr. 4 lit. a; Inbetriebnahme geplant 2028; verantwortlich: Personalleitung |
| 2 Verwendung gemäß Betriebsanleitung | Art. 26 Abs. 1 | nur Vorauswahl für Stellen in Verwaltung, Logistik und Lager; nicht für Beförderung, Kündigung, Leistungsbewertung; jährliche Kontrolle durch das IKS |
| 3 Menschliche Aufsicht | Art. 26 Abs. 2; Art. 14 | zwei Recruiterinnen, geschult vor Inbetriebnahme; dürfen Score und Rangliste außer Acht lassen und das System anhalten; jede Absage erst nach Lesen der vollständigen Unterlagen, Score unter 40 liest eine zweite Person |
| 4 Eingabedaten | Art. 26 Abs. 4 | Stellenbeschreibungen nur mit stellenbezogenen Anforderungen, ohne Altersgrenzen oder „junges Team“; Freigabe durch Personalleitung |
| 5 Überwachung und Meldeweg | Art. 26 Abs. 5; Art. 73 | monatlicher Bericht je Score-Band und Altersgruppe; Meldeweg aus Lab 4.2 |
| 6 Protokolle | Art. 26 Abs. 6; Art. 12 | sechs Monate, vertraglich mit dem Anbieter vereinbart, monatlicher Export |
| 7 Information Arbeitnehmervertretung und Beschäftigte | Art. 26 Abs. 7; § 87 Abs. 1 Nr. 6, § 95 BetrVG | Betriebsrat in Q2 2027 vor Vertragsschluss; Betriebsvereinbarung zu technischer Einrichtung und Auswahlrichtlinien |
| 8 Datenschutz-Folgenabschätzung | Art. 26 Abs. 9; Art. 35 DSGVO | vor Inbetriebnahme, Datenschutzbeauftragte; Grundlage: Betriebsanleitung und Antworten auf die Rückfrage |
| 9 Information Betroffener | Art. 26 Abs. 11; Art. 86 | Hinweis in jeder Stellenausschreibung; Erläuterung auf Anfrage innerhalb eines Monats |
| 10 Freigabe | Empfehlung | Geschäftsführung vor Inbetriebnahme; Überprüfung jährlich und bei jedem größeren Update |

Hinweis in der Stellenausschreibung (Abschnitt 9): „Wir nutzen bei der Vorauswahl ein KI-System, das Bewerbungen nach ihrer Passung zur Stelle bewertet. Jede Entscheidung trifft eine Person aus unserer Personalabteilung. Auf Anfrage erläutern wir die Rolle des Systems in der Entscheidung.“

## Fazit

- Art. 26 ist eine Checkliste aus neun Pflichten; die meisten passen in Datenschutz, ISMS und IKS.
- Protokolle mindestens sechs Monate, Betriebsrat und Beschäftigte vorher, Betroffene informieren.
- ISO/IEC 42001 hilft beim Ordnen, ersetzt aber nicht die Pflichten aus dem AI Act.
