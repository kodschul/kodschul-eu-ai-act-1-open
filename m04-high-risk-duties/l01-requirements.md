# Lab 4.1: Anforderungen, Kaufprüfung und Rückfrage an den Anbieter

**Quiz:**

<details>
<summary>Ein Unternehmen kauft eine HR-Software mit Bewerber-Score. Wer muss die Betriebsanleitung liefern? A) der Anbieter · B) das kaufende Unternehmen · C) die Bundesnetzagentur</summary>

**A)** Der Anbieter liefert die Betriebsanleitung mit ([Art. 13 Abs. 2](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-13)). Der Betreiber muss das System danach verwenden ([Art. 26 Abs. 1](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-26)) und braucht sie deshalb vollständig.

</details>

<details>
<summary>Ab wann braucht eine Hochrisiko-KI nach Anhang III eine EU-Konformitätserklärung und ein CE-Zeichen? A) seit 02.08.2026 · B) erst ab 2030 · C) ab 02.12.2027</summary>

**C)** Die Anforderungen für Hochrisiko-KI nach Anhang III gelten ab 02.12.2027 ([Art. 113 Abs. 3 lit. c Ziff. i](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-113)). Wer heute kauft, lässt sich die Nachweise vertraglich zusichern.

</details>

<details>
<summary>Ein Bieter schreibt: „ScoreHR 3 ist kein Hochrisiko-System, es unterstützt nur.“ Das System vergibt einen Score je Bewerbung. Stimmt das? A) ja, Unterstützung ist immer ausgenommen · B) nein, ein Score je Bewerbung ist Profiling · C) ja, solange ein Mensch final entscheidet</summary>

**B)** Die Ausnahme nach Art. 6 Abs. 3 gilt nie bei Profiling ([Art. 6 Abs. 3 UAbs. 3](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-6)). Dass ein Score je Bewerbung Profiling ist, ist die **Einordnung des Kurses** nach diesem Wortlaut (Lab 2.3).

</details>

- Hochrisiko-KI muss sieben Anforderungen erfüllen ([Art. 9–15](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-9)). Erfüllen muss sie der **Anbieter**; der **Betreiber** prüft beim Kauf, ob die Nachweise vorliegen.
- Das wichtigste Dokument für den Betreiber ist die **Betriebsanleitung** nach [Art. 13 Abs. 3](../00-wortlaute.md#art-13). Was darin fehlt, wird zur Anforderung im Vertrag.

## Begriffe

| Begriff | Bedeutung | Fundstelle |
| --- | --- | --- |
| Betriebsanleitung | Unterlage des Anbieters, die dem Betreiber Zweck, Leistung, Grenzen und Bedienung des Systems erklärt | Art. 13 Abs. 2, 3 |
| Konformitätsbewertung | Prüfung, ob das System alle Anforderungen erfüllt; bei Anhang III Nr. 2–8 macht der Anbieter sie selbst (interne Kontrolle) | Art. 43 mit Anhang VI |
| EU-Konformitätserklärung | schriftliche Erklärung des Anbieters, dass das System die Anforderungen erfüllt | Art. 47 |
| CE-Kennzeichnung | Zeichen, mit dem der Anbieter die Konformität sichtbar macht, wie bei Elektrogeräten | Art. 48 |
| EU-Datenbank | öffentliches Verzeichnis, in dem der Anbieter sich und sein Anhang-III-System vor dem Inverkehrbringen registriert | Art. 49 Abs. 1 |
| Protokolle | automatische Aufzeichnung von Ereignissen während des Betriebs („Protokollierung“) | Art. 12 Abs. 1 |
| Menschliche Aufsicht | Personen können das System verstehen, überwachen, übersteuern und anhalten | Art. 14 |

## Anforderungen an Hochrisiko-KI nach Art. 9–15

| Anforderung | Was der Anbieter liefert | Was der Betreiber damit tut |
| --- | --- | --- |
| Risikomanagementsystem ([Art. 9](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-9)) | laufende Ermittlung und Bewertung der Risiken des Systems | bekannte Risiken aus der Betriebsanleitung in die eigene Freigabe übernehmen |
| Daten und Daten-Governance ([Art. 10](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-10)) | Anforderungen an Trainings-, Validierungs- und Testdaten | nach Angaben zu Daten und Personengruppen fragen (Art. 13 Abs. 3 lit. b v, vi) |
| Technische Dokumentation ([Art. 11](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-11)) | Nachweis für Behörden, wie das System gebaut ist (Anhang IV) | muss der Betreiber nicht anfordern; ihm reicht die Betriebsanleitung |
| Aufzeichnungspflichten ([Art. 12](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-12)) | automatische Protokollierung | Protokolle mindestens sechs Monate aufbewahren können (Art. 26 Abs. 6, Lab 4.3) |
| Transparenz, Betriebsanleitung ([Art. 13](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-13)) | Betriebsanleitung mit den Pflichtangaben lit. a–f | Vollständigkeit prüfen, Lücken nachfordern (Übung) |
| Menschliche Aufsicht ([Art. 14](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-14)) | Werkzeuge, um Ausgaben zu verstehen, zu übersteuern und das System anzuhalten | Aufsichtspersonen benennen und schulen (Art. 26 Abs. 2) |
| Genauigkeit, Robustheit, Cybersicherheit ([Art. 15](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-15)) | angegebene Genauigkeit mit Metriken | Metriken verlangen, statt Werbeaussagen wie „hohe Trefferquote“ zu akzeptieren |

## Pflichtangaben der Betriebsanleitung nach Art. 13 Abs. 3

„Die Betriebsanleitungen enthalten mindestens folgende Informationen:“ ([Art. 13 Abs. 3](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-13), voller Wortlaut: [00-wortlaute](../00-wortlaute.md#art-13))

| Buchstabe | Inhalt in Kurzform |
| --- | --- |
| a | Name und Kontaktangaben des Anbieters |
| b i | Zweckbestimmung |
| b ii | Genauigkeit „einschließlich diesbezüglicher Metriken“, Robustheit, Cybersicherheit |
| b iii | bekannte oder vorhersehbare Umstände, auch Fehlanwendung, die zu Risiken für Gesundheit, Sicherheit oder Grundrechte führen können |
| b iv | technische Fähigkeiten, um die Ausgaben zu erläutern |
| b v | Leistung in Bezug auf bestimmte Personen oder Personengruppen |
| b vi | Spezifikationen der Eingabedaten, Angaben zu Trainings-, Validierungs- und Testdaten |
| b vii | Informationen, um die Ausgabe zu interpretieren und angemessen zu nutzen |
| c | Änderungen, die der Anbieter bei der ersten Konformitätsbewertung vorab bestimmt hat |
| d | Maßnahmen der menschlichen Aufsicht nach Art. 14 |
| e | Rechen- und Hardware-Ressourcen, Lebensdauer, Wartung „auch in Bezug auf Software-Updates“ |
| f | Mechanismen, mit denen der Betreiber die Protokolle nach Art. 12 erfassen, speichern und auswerten kann |

## Kaufnachweise und Zeitbezug

Beim Kauf einer Hochrisiko-KI nach Anhang III liegen vor:

| Nachweis | Fundstelle |
| --- | --- |
| Konformitätsbewertung durch den Anbieter (Anhang III Nr. 2–8: interne Kontrolle nach Anhang VI) | [Art. 43](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-43) |
| EU-Konformitätserklärung | [Art. 47](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-47) |
| CE-Kennzeichnung | [Art. 48](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-48) |
| Registrierung in der EU-Datenbank vor dem Inverkehrbringen | [Art. 49 Abs. 1](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-49) |
| Betriebsanleitung mit allen Pflichtangaben | [Art. 13 Abs. 3](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-13) |

Diese Nachweise gibt es für Anhang-III-Systeme erst ab **02.12.2027** ([Art. 113 Abs. 3 lit. c Ziff. i](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-113)). Wer heute kauft oder ausschreibt, lässt sie sich vertraglich zusichern und verlangt sie ab Geltung.

Stuft ein Anbieter sein Anhang-III-System selbst als „nicht hochriskant“ ein, registriert er das System trotzdem in der EU-Datenbank ([Art. 49 Abs. 2](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-49)) und dokumentiert die Bewertung ([Art. 6 Abs. 4](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-6)). Der Betreiber verlangt diese Dokumentation.

## Erleichterungen für KMU und kleine Midcap-Unternehmen als Anbieter

Nur relevant, wenn ein Unternehmen selbst Anbieter einer Hochrisiko-KI ist (Lab 1.2):

| Erleichterung | Fundstelle |
| --- | --- |
| vereinfachtes Formular für die technische Dokumentation | Art. 11 Abs. 1 UAbs. 2 |
| Qualitätsmanagement „in einem angemessenen Verhältnis zur Größe“, bei gleichem Schutzniveau | Art. 17 Abs. 2 |
| geringere Gebühren für die Konformitätsbewertung | [Art. 62 Abs. 2](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-62) |

Neu durch den Omnibus: [Art. 4a](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-4a) erlaubt Anbietern von Hochrisiko-KI ausnahmsweise, besondere Kategorien personenbezogener Daten (z. B. Gesundheit, Herkunft) zu verarbeiten, soweit das zur Erkennung und Korrektur von Verzerrungen „unbedingt erforderlich“ ist, unter Bedingungen wie Pseudonymisierung und Löschung (Abs. 1 lit. a–f). Abs. 2 erlaubt das unter denselben Bedingungen auch Betreibern von Hochrisiko-KI, verpflichtet aber nicht dazu.

## Praxisfall Mobley v. Workday

Ein Bewerber verklagt in den USA nicht die Arbeitgeber, sondern den Anbieter der HR-Software Workday: Das KI-gestützte Bewerber-Screening habe ihn wegen seines Alters benachteiligt. Am 16.05.2025 ließ das Gericht die Klage vorläufig als landesweite Sammelklage zu; ein Urteil gibt es noch nicht (Stand: 01.12.2026).

_Quelle: U.S. District Court N.D. California, Nr. 3:23-cv-00770, Beschluss vom 16.05.2025, [Clearinghouse](https://clearinghouse.net/doc/166151)._

Nach dem AI Act bleiben die Pflichten des Betreibers davon unberührt: Er verwendet das System gemäß Betriebsanleitung ([Art. 26 Abs. 1](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-26)). Die fiktive **Nordwind Logistik GmbH** schreibt gerade eine neue HR-Software mit Score und Rangliste aus (Fall 3). Ein Bieter hat die Betriebsanleitung für **ScoreHR 3** der **Beispiel-HR Software GmbH** geschickt (beides fiktiv).

## Übung: Betriebsanleitung eines Bieters prüfen und Rückfrage-Mail erstellen

**Dateien:** [`hr-anbieter-betriebsanleitung.docx`](../project/hr-anbieter-betriebsanleitung.docx) · [`pruefbogen-betriebsanleitung.xlsx`](../project/pruefbogen-betriebsanleitung.xlsx) · [`rueckfrage-anbieter-vorlage.docx`](../project/rueckfrage-anbieter-vorlage.docx) · **Ergebnis:** Rückfrage mit den offenen Anforderungen, wiederverwendbar für eigene Ausschreibungen

Nordwind hat die Betriebsanleitung von ScoreHR 3 erhalten und fordert vor der Vergabe alle fehlenden Angaben an.

1. Öffne `hr-anbieter-betriebsanleitung.docx` und `pruefbogen-betriebsanleitung.xlsx` nebeneinander.
2. Wähle im Prüfbogen je Zeile in der Spalte „Befund“ vorhanden, lückenhaft oder fehlt und trage in „Abschnitt der Unterlage“ die Abschnittsnummer ein. Die Spalte „Wortlaut (Auszug)“ zeigt, was das Gesetz verlangt.
3. Öffne `rueckfrage-anbieter-vorlage.docx` und lösche die vorformulierten Anforderungen aller Punkte mit Befund „vorhanden“.
4. Speichere die Mail als `rueckfrage-scorehr.docx`. Die Platzhalter in [eckigen Klammern] (Empfänger, Ausschreibung, Produkt, Frist, Absender) bleiben stehen und werden erst beim echten Versand gefüllt.

| Typischer Fehler | Lösung |
| --- | --- |
| „hohe Trefferquote“ als vorhanden gewertet | lit. b ii verlangt Metriken; eine Werbeaussage ist lückenhaft |
| „Recruiter entscheiden final“ als ausreichende Aufsicht gewertet | lit. d verweist auf Art. 14: Eingreifen und Anhalten müssen beschrieben sein |
| Auswahlliste in „Befund“ erscheint nicht | Zelle anklicken, Pfeil rechts neben der Zelle nutzen |
| Mail klingt wie ein Vorwurf | vorformulierte Anforderungen unverändert lassen, nur löschen, was vorhanden ist |

Prüfbogen und Mail dienen danach als Vorlage für eigene HR- und Software-Ausschreibungen.

## Musterergebnis

<details>
<summary>Musterergebnis anzeigen</summary>

Ausgefüllt in [`nordwind-pruefbogen-betriebsanleitung.xlsx`](../project/nordwind-pruefbogen-betriebsanleitung.xlsx) und [`nordwind-rueckfrage-anbieter.docx`](../project/nordwind-rueckfrage-anbieter.docx).

| Pflichtangabe | Befund | Abschnitt |
| --- | --- | --- |
| Art. 13 Abs. 3 lit. a Name, Kontakt | vorhanden | 1 |
| lit. b i Zweckbestimmung | vorhanden | 2 |
| lit. b ii Genauigkeit mit Metriken, Robustheit, Cybersicherheit | lückenhaft („hohe Trefferquote“, keine Metrik) | 4 |
| lit. b iii Risiken bei Verwendung, vorhersehbare Fehlanwendung | fehlt | – |
| lit. b iv Erläuterung der Ausgaben | vorhanden (Top-5-Faktoren je Score) | 5 |
| lit. b v Leistung für bestimmte Personengruppen | fehlt | – |
| lit. b vi Eingabedaten, Trainings-, Validierungs-, Testdaten | lückenhaft (Eingabeformate ja, Trainingsdaten nein) | 3 |
| lit. b vii Interpretation der Ausgabe | vorhanden | 5 |
| lit. c vorab bestimmte Änderungen | lückenhaft („monatliche Modell-Updates“, ohne Beschreibung) | 7 |
| lit. d Maßnahmen menschlicher Aufsicht (Art. 14) | lückenhaft (keine technische Eingriffs- oder Stoppmöglichkeit beschrieben) | 6 |
| lit. e Ressourcen, Lebensdauer, Wartung | vorhanden (SaaS, Wartungsfenster) | 8 |
| lit. f Protokolle nach Art. 12 | lückenhaft (Protokolle 30 Tage, kein Export) | 8 |
| EU-Konformitätserklärung (Art. 47) | fehlt („folgt nach Geltung der Pflichten“) | 9 |
| CE-Kennzeichnung (Art. 48) | fehlt | 9 |
| Registrierung EU-Datenbank (Art. 49 Abs. 1) | fehlt | 9 |
| Einstufung durch den Anbieter | lückenhaft („kein Hochrisiko-System, da nur Unterstützung“ widerspricht Art. 6 Abs. 3 UAbs. 3; Einordnung des Kurses) | 2 |

Die Rückfrage-Mail enthält die 11 offenen Punkte (lückenhaft oder fehlt, einschließlich Einstufung). Die Protokolle sind doppelt wichtig: 30 Tage ohne Export reichen nicht für die Aufbewahrung von mindestens sechs Monaten ([Art. 26 Abs. 6](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-26), Lab 4.3).

</details>

## Fazit

- Art. 9–15 erfüllt der Anbieter; der Betreiber prüft die Nachweise beim Kauf.
- Die Betriebsanleitung nach Art. 13 Abs. 3 ist die Grundlage für die Verwendung nach Art. 26 Abs. 1.
- Konformitätserklärung, CE-Zeichen und Datenbankeintrag gibt es für Anhang III ab 02.12.2027; bis dahin vertraglich zusichern lassen.
