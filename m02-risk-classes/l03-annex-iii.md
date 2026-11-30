# Lab 2.3: Hochrisiko-Anwendungen nach Anhang III

**Quiz:**

<details>
<summary>Eine Software gibt jeder Bewerbung einen Score von 0 bis 100. Der Anbieter sagt: „Wir unterstützen nur, entscheiden tut der Mensch.“ Hochrisiko? A) nein, am Ende entscheidet ein Mensch · B) nur in Unternehmen ab 250 Beschäftigten · C) ja, ohne Ausnahme, weil es Profiling ist</summary>

**C)** Bewerbungen sichten, filtern und bewerten steht in [Anhang III Nr. 4 lit. a](https://ai-act-service-desk.ec.europa.eu/de/ai-act/annex-3). Ein Anhang-III-System mit Profiling ist immer hochriskant ([Art. 6 Abs. 3 UAbs. 3](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-6)). Dass ein Score je Bewerbung Profiling ist: Einordnung des Kurses nach dem Wortlaut.

</details>

<details>
<summary>Eine Software schlägt Zahlungsziele für Firmenkunden (GmbH, AG) vor. Fällt sie unter Anhang III Nr. 5 lit. b (Kreditwürdigkeit)? A) nein, erfasst sind nur natürliche Personen · B) ja, weil es um Kreditwürdigkeit geht · C) ja, jede Finanzsoftware ist Hochrisiko</summary>

**A)** Nr. 5 lit. b nennt die „Kreditwürdigkeitsprüfung und Bonitätsbewertung natürlicher Personen“. **Offen:** die Bewertung von Einzelkaufleuten und Freiberuflern.

</details>

<details>
<summary>Wer dokumentiert, dass ein System aus Anhang III ausnahmsweise nicht hochriskant ist? A) das Unternehmen, das es einsetzt · B) der Anbieter, mit Registrierung · C) die Bundesnetzagentur auf Antrag</summary>

**B)** [Art. 6 Abs. 4](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-6) und [Art. 49 Abs. 2](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-49). Der Betreiber verlangt diese Dokumentation beim Kauf.

</details>

- Anhang III listet acht Bereiche, in denen KI über Menschen mitentscheidet. Für Unternehmen zählen vor allem Personal (Nr. 4) und Kreditwürdigkeit (Nr. 5 lit. b).
- Die Prüfung läuft in drei Fragen: Bereich aus Anhang III? Profiling? Nur eine eng begrenzte Aufgabe? Der KI-Compliance-Kompass der Bundesnetzagentur stellt genau diese Fragen.

## Begriffe

| Begriff | Bedeutung | Fundstelle |
| --- | --- | --- |
| Anhang III | Liste der Einsatzbereiche, in denen KI als hochriskant gilt | [Art. 6 Abs. 2](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-6) |
| Profiling | automatisierte Bewertung persönlicher Aspekte eines Menschen, etwa Arbeitsleistung, Eignung, Zuverlässigkeit oder Verhalten | [Art. 3 Nr. 52](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-3) mit Art. 4 Nr. 4 DSGVO |
| Ausnahme nach Art. 6 Abs. 3 | ein System aus Anhang III, das nur eine eng begrenzte Hilfsaufgabe erfüllt und das Ergebnis nicht wesentlich beeinflusst, ist nicht hochriskant | [Art. 6 Abs. 3](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-6) |
| KI-Compliance-Kompass | kostenloses Online-Formular der Bundesnetzagentur mit Ja/Nein-Fragen zur ersten Einordnung; nicht verbindlich | [bundesnetzagentur.de](https://www.bundesnetzagentur.de/DE/Fachthemen/Digitales/KI/2_Risiko/kompass/start.html) |

## Anhang III: Bereiche mit Unternehmensbezug

| Nr. | Wortlaut (Auszug) | Beispiel im Unternehmen |
| --- | --- | --- |
| 4 lit. a | „Einstellung oder Auswahl natürlicher Personen …, insbesondere um gezielte Stellenanzeigen zu schalten, Bewerbungen zu sichten oder zu filtern und Bewerber zu bewerten“ | Bewerbermanagement mit Score oder Rangliste |
| 4 lit. b | „Entscheidungen, die die Bedingungen von Arbeitsverhältnissen, Beförderungen und Kündigungen … beeinflussen, für die Zuweisung von Aufgaben aufgrund des individuellen Verhaltens oder persönlicher Merkmale oder Eigenschaften oder für die Beobachtung und Bewertung der Leistung und des Verhaltens“ | Leistungsbewertung, Schichtzuweisung nach Verhalten |
| 5 lit. b | „Kreditwürdigkeitsprüfung und Bonitätsbewertung natürlicher Personen …, mit Ausnahme von KI-Systemen, die zur Aufdeckung von Finanzbetrug verwendet werden“ | Ratenkauf-Prüfung für Privatkunden |
| 1 lit. c | „KI-Systeme, die bestimmungsgemäß zur Emotionserkennung verwendet werden sollen“ | Stimmungsanalyse bei Kundengesprächen (bei Beschäftigten verboten, Lab 2.1) |

_Quelle: [Anhang III KI-VO](https://ai-act-service-desk.ec.europa.eu/de/ai-act/annex-3), abgerufen am 01.12.2026. Volltext: [Wortlaut Anhang III](../00-wortlaute.md#anhang-iii)._

### Weitere Nummern von Anhang III

| Nr. | Bereich |
| --- | --- |
| 1 lit. a, b | biometrische Fernidentifizierung; biometrische Kategorisierung nach sensiblen Merkmalen |
| 2 | Sicherheitsbauteile kritischer Infrastruktur: digitale Infrastruktur, Straßenverkehr, Wasser, Gas, Wärme, Strom |
| 3 | Bildung: Zulassung, Bewertung von Lernergebnissen, Prüfungsaufsicht |
| 5 lit. a, c, d | öffentliche Unterstützungsleistungen; Risikobewertung und Preisbildung bei Lebens- und Krankenversicherungen; Notrufe und Triage |
| 6, 7, 8 | Strafverfolgung; Migration, Asyl, Grenzkontrolle; Justiz und Wahlen |

## Ausnahme nach Art. 6 Abs. 3 und Profiling

<img src="https://raw.githubusercontent.com/kodschul/kodschul-eu-ai-act-1-open/df777794a15e7596e9c4e0489f28a8a62651656b/assets/images/m02/hochrisiko-pruefweg.png" alt="Prüfweg in drei Fragen: Bereich aus Anhang III, Profiling, Ausnahme nach Art. 6 Abs. 3" width="720" />

_Quelle: eigene Darstellung nach Art. 6 Abs. 2–4 und Anhang III KI-VO, 01.12.2026._

Ein System aus Anhang III ist nicht hochriskant, wenn es „kein erhebliches Risiko der Beeinträchtigung in Bezug auf die Gesundheit, Sicherheit oder Grundrechte natürlicher Personen birgt, indem es unter anderem nicht das Ergebnis der Entscheidungsfindung wesentlich beeinflusst“ (Art. 6 Abs. 3 UAbs. 1). Das gilt nur, wenn eine dieser Bedingungen erfüllt ist (UAbs. 2):

| lit. | Das System ist dazu bestimmt, … | Beispiel im KI-Compliance-Kompass |
| --- | --- | --- |
| a | eine eng gefasste Verfahrensaufgabe durchzuführen | unstrukturierte Daten in strukturierte umwandeln, eingehende Dokumente in Kategorien einordnen, Duplikate erkennen |
| b | das Ergebnis einer zuvor abgeschlossenen menschlichen Tätigkeit zu verbessern | Sprache in zuvor verfassten Dokumenten verbessern, Text in anderen Ton oder Stil umschreiben |
| c | Entscheidungsmuster oder Abweichungen von früheren Entscheidungsmustern zu erkennen, ohne die abgeschlossene menschliche Bewertung ohne angemessene Überprüfung zu ersetzen oder zu beeinflussen | nachträglich prüfen, ob eine Lehrkraft von ihrem bisherigen Benotungsmuster abgewichen ist |
| d | eine vorbereitende Aufgabe für eine Bewertung durchzuführen, die für Anhang III relevant ist | Textverarbeitung, Übersetzung, Sprachverarbeitung |

_Quelle: [Art. 6 Abs. 3 UAbs. 2](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-6); Beispiele aus den Erläuterungen des KI-Compliance-Kompass der Bundesnetzagentur, Stand 01.12.2026._

Dann die Grenze (UAbs. 3): „Ungeachtet des Unterabsatzes 1 gilt ein in Anhang III aufgeführtes KI-System immer dann als hochriskant, wenn es ein Profiling natürlicher Personen vornimmt.“

Ein Score oder eine Rangliste je Bewerbung bewertet Eignung und Leistung eines Menschen automatisiert. Nach dem Wortlaut ist das Profiling, also Hochrisiko ohne Ausnahme (Einordnung des Kurses).

### Prüfung der Ausnahme durch den Anbieter

Die Ausnahme prüft der Anbieter. Er dokumentiert seine Bewertung vor dem Inverkehrbringen und registriert das System in der EU-Datenbank ([Art. 6 Abs. 4](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-6), [Art. 49 Abs. 2](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-49)). Der Betreiber verlangt diese Dokumentation beim Kauf (Lab 4.1).

Die Leitlinien der Kommission zur Einstufung von Hochrisiko-KI (Art. 6 Abs. 5) liegen als Entwurf vom 19.05.2026 vor. Stand: 01.12.2026, vor jeder Nutzung prüfen.

## Praxisfall Amazon-Bewerber-Ranking

Amazon entwickelte ein experimentelles Modell, das Bewerbungen mit 1 bis 5 Sternen bewertete. Es war auf zehn Jahre alten, überwiegend männlichen Bewerbungen trainiert und stufte Lebensläufe mit dem Wort „women's“ ab. Amazon gab das Projekt auf. Heute wäre ein solches System ein typischer Fall von Anhang III Nr. 4 lit. a, mit Profiling, also ohne Ausnahme.

_Quelle: [Reuters (J. Dastin), 10.10.2018](https://www.reuters.com/article/us-amazon-com-jobs-automation-insight-idUSKCN1MK08G)._

## Nordwind: Bewerber-Score und Zahlungsziel-Scoring

Nordwind Logistik GmbH ist fiktiv; die Einstufung ist eine Einordnung des Kurses.

| Frage | Fall 3: ScoreHR 3 (Ausschreibung läuft) | Fall 7: Zahlungsziel-Scoring |
| --- | --- | --- |
| Bereich aus Anhang III? | ja, Nr. 4 lit. a: Bewerbungen sichten und bewerten | nein: Nr. 5 lit. b erfasst natürliche Personen, bewertet werden GmbHs und AGs |
| Profiling? | ja, Score 0–100 und Rangliste je Bewerbung | entfällt |
| Ausnahme? | nicht möglich (Art. 6 Abs. 3 UAbs. 3) | entfällt |
| Ergebnis | Hochrisiko; Nordwind ist Betreiber | minimales Risiko; **offen** bei Einzelkaufleuten und Freiberuflern |

## KI-Compliance-Kompass der Bundesnetzagentur

Der Kompass ist ein Formular mit Ja/Nein-Fragen. Fünf Prüfungsarten stehen zur Wahl: KI-System, verbotene KI-Systeme, Hochrisiko-Systeme, Transparenzverpflichtungen, Gesamtprüfung. Laut Startseite sind die Ergebnisse „rein informativ und nicht bindend“.

### Rechtsstand des Kompass

Die Startseite nennt als Grundlage die veröffentlichte Fassung der Verordnung (ABl. L, 2024/1689, 12.7.2024), nicht die Fassung des Digital Omnibus. Neue Verbote (Art. 5 Abs. 1 lit. ba, bb), verschobene Fristen und der neue Art. 4 sind darin nicht abgebildet; der Kompass zeigt ohnehin keine Fristen. Stand: 01.12.2026.

### Zählung der Unterabsätze im Kompass

Der Kompass nennt die Ausnahmen „Art. 6 Abs. 3 UAbs. 1 lit. a–d“ und Profiling „UAbs. 2“. In der KI-Verordnung sind es UAbs. 2 lit. a–d und UAbs. 3; inhaltlich ist dasselbe gemeint.

### Schaltfläche „Senden“

Die Zusammenfassungsseite hat eine Schaltfläche „Senden“. Sie überträgt die Antworten an die Bundesnetzagentur; für die eigene Einstufung reicht ein Screenshot, deshalb „Senden“ nicht anklicken. Einen Export gibt es nicht.

### Nordwind-Fall 3 im Kompass

<img src="https://raw.githubusercontent.com/kodschul/kodschul-eu-ai-act-1-open/df777794a15e7596e9c4e0489f28a8a62651656b/assets/images/m02/kompass-01-start.png" alt="Kompass, Startseite mit den fünf Prüfungsarten" width="720" />

_Quelle: eigener Screenshot, KI-Compliance-Kompass der Bundesnetzagentur, Startseite, 01.12.2026._

<img src="https://raw.githubusercontent.com/kodschul/kodschul-eu-ai-act-1-open/df777794a15e7596e9c4e0489f28a8a62651656b/assets/images/m02/kompass-02-pruefungsart.png" alt="Kompass, Auswahl der Prüfungsart „Hochrisiko-Systeme“" width="720" />

_Quelle: eigener Screenshot, KI-Compliance-Kompass, Seite 2, 01.12.2026._

<img src="https://raw.githubusercontent.com/kodschul/kodschul-eu-ai-act-1-open/df777794a15e7596e9c4e0489f28a8a62651656b/assets/images/m02/kompass-03-beschaeftigung.png" alt="Kompass, Frage zu Anhang III Nr. 4 „Beschäftigung/Personal“ mit Antwort Ja" width="720" />

_Quelle: eigener Screenshot, KI-Compliance-Kompass, Prüfungsart Hochrisiko-Systeme, 01.12.2026._

<img src="https://raw.githubusercontent.com/kodschul/kodschul-eu-ai-act-1-open/df777794a15e7596e9c4e0489f28a8a62651656b/assets/images/m02/kompass-04-profiling.png" alt="Kompass, Frage „Nimmt das KI-System ein Profiling vor?“ mit Antwort Ja und Ergebnis Hochrisiko" width="720" />

_Quelle: eigener Screenshot, KI-Compliance-Kompass, Prüfungsart Hochrisiko-Systeme, 01.12.2026._

<img src="https://raw.githubusercontent.com/kodschul/kodschul-eu-ai-act-1-open/df777794a15e7596e9c4e0489f28a8a62651656b/assets/images/m02/kompass-06-zusammenfassung.png" alt="Kompass, Zusammenfassung mit vorläufiger Einordnung „Hochrisiko-KI-System gemäß Art. 6 KI-VO“" width="720" />

_Quelle: eigener Screenshot, KI-Compliance-Kompass, Zusammenfassung, 01.12.2026._

| Nr. | Frage im Kompass (Wortlaut) | Fundstelle laut Kompass | Antwort Fall 3 |
| --- | --- | --- | --- |
| 1 | Ist das KI-System ein Sicherheitsbauteil eines EU-Harmonisierungsrechtsakt-Produktes oder selbst ein solches Produkt? | Art. 6 Abs. 1 | Nein |
| 2 | Wird das KI-System zur biometrischen Fernidentifizierung, biometrischen Kategorisierung oder Emotionserkennung genutzt? | Anhang III Nr. 1 | Nein |
| 3 | Wird das KI-System als Sicherheitsbauteil für die Verwaltung und den Betrieb kritischer Infrastrukturen genutzt? | Anhang III Nr. 2 | Nein |
| 4 | Wird das KI-System im Bereich Bildung genutzt? | Anhang III Nr. 3 | Nein |
| 5 | Wird das KI-System im Bereich Beschäftigung/Personal genutzt? | Anhang III Nr. 4 | Ja |
| 6 | Nimmt das KI-System ein Profiling vor? | Art. 6 Abs. 3 UAbs. 2 (KI-VO: UAbs. 3) | Ja → „Ihr KI-System ist ein Hochrisiko-KI-System gemäß Art. 6 KI-VO.“ |
| 7 | Sind Sie Anbieter und/oder Betreiber eines KI-Systems i.S.d. KI-Verordnung? | – | Betreiber |
| 8 | Ist Ihr KI-System ein Emotionserkennungssystem oder ein System zur biometrischen Kategorisierung? | Art. 50 Abs. 3 | Nein |
| 9 | Erzeugt oder manipuliert das KI-System Bild-, Ton- oder Videoinhalte, die ein Deepfake sind? | Art. 50 Abs. 4 | Nein |
| 10 | Erzeugt oder manipuliert das KI-System Text, der veröffentlicht wird, um die Öffentlichkeit über Angelegenheiten von öffentlichem Interesse zu informieren? | Art. 50 Abs. 4 UAbs. 2 | Nein |

Vorläufige Einordnungen auf der Zusammenfassungsseite: „Ihr KI-System ist ein Hochrisiko-KI-System gemäß Art. 6 KI-VO.“, „Keine Transparenzanforderungen nach Art. 50 Abs. 3 KI-VO.“, „Keine Transparenzanforderungen nach Art. 50 Abs. 4 Satz 1 KI-VO.“, „Keine Transparenzanforderungen nach Art. 50 Abs. 4 Satz 2 KI-VO.“ Nach Ja bei Frage 5 springt der Kompass direkt zu Profiling; die Nummern 5–8 von Anhang III fragt er dann nicht mehr ab.

### Ausnahmefragen bei Profiling = Nein

Erst wenn Profiling mit Nein beantwortet wird, fragt der Kompass die vier Ausnahmen einzeln ab, z. B. „Führt das KI-System nur eine eng gefasste Verfahrensaufgabe durch …?“. Werden alle vier verneint, lautet das Ergebnis ebenfalls Hochrisiko.

<img src="https://raw.githubusercontent.com/kodschul/kodschul-eu-ai-act-1-open/df777794a15e7596e9c4e0489f28a8a62651656b/assets/images/m02/kompass-05-ausnahme.png" alt="Kompass, erste Ausnahmefrage „eng gefasste Verfahrensaufgabe“ nach Profiling = Nein" width="720" />

_Quelle: eigener Screenshot, KI-Compliance-Kompass, Prüfungsart Hochrisiko-Systeme mit Profiling = Nein, 01.12.2026._

## Übung: Eigene Anwendung mit dem Kompass einstufen

**Dateien:** [KI-Compliance-Kompass](https://www.bundesnetzagentur.de/DE/Fachthemen/Digitales/KI/2_Risiko/kompass/start.html) · eigenes KI-Register aus Lab 1.2 (Vorlage: [`ki-register-vorlage.xlsx`](../project/ki-register-vorlage.xlsx)) · **Ergebnis:** eigenes Register mit Einstufung, Fundstelle und Stichtag einer Anwendung

Im eigenen Register steht mindestens eine Anwendung, die über Menschen entscheidet oder dabei mitwirkt.

1. Öffne den KI-Compliance-Kompass, klicke auf „Weiter“ und wähle die Prüfungsart „Hochrisiko-Systeme“.
2. Beantworte die Fragen für die Anwendung aus dem eigenen Register, bei der „Entscheidet über Menschen?“ = ja ist. Gibt es keine, nimm die Anwendung mit dem größten Einfluss auf Kundschaft oder Beschäftigte.
3. Sichere die Zusammenfassungsseite als Screenshot (Windows: Windows-Taste + Umschalt + S; macOS: Befehl + Umschalt + 4). Klicke nicht auf „Senden“.
4. Trage im eigenen Register in der Zeile dieser Anwendung „KI-System?“, „Risikostufe“ und „Fundstelle“ ein (z. B. „Anhang III Nr. 4 lit. a; Art. 6 Abs. 3 UAbs. 3“) und speichere. Die Spalte „gilt ab“ füllt sich selbst.

| Typischer Fehler | Lösung |
| --- | --- |
| Formular lädt nicht oder bleibt hängen | Seite neu laden; der Kompass läuft über einen externen Formulardienst (survey123.arcgis.com) |
| Bewerber-Tool landet bei „nicht hochriskant“ | Profiling-Frage prüfen: Score oder Rangliste je Person ist Profiling |
| Kompass-Ergebnis passt in keine Auswahl der Spalte „Risikostufe“ | „Hochrisiko gemäß Art. 6“ nach Frage zu Anhang III → „Hochrisiko Anhang III“; nach Frage zum Sicherheitsbauteil → „Hochrisiko Anhang I“; keine Pflichten → „minimal“ |
| „gilt ab“ bleibt leer | Risikostufe aus der Auswahlliste wählen, nicht von Hand tippen |
| Nur Copilot oder ChatGPT im Haus, Kompass meldet keine Pflichten | Copilot/ChatGPT im normalen Einsatz (Texte, Zusammenfassungen intern) → „minimal“. „Transparenz Art. 50“ erst, wenn damit Deepfakes (Bild, Ton, Video) entstehen oder Texte zu Themen von öffentlichem Interesse ohne menschliche Prüfung und redaktionelle Verantwortung veröffentlicht werden (Art. 50 Abs. 4). Bewertet oder rankt die Personalabteilung damit Bewerbungen: Lab 1.2, Art. 25 Abs. 1 lit. c (**offen**) |

**Fallback:** Ist der Kompass nicht erreichbar, führt der Prüfweg oben (Bild und Tabelle zu Anhang III) durch dieselben Fragen; die Screenshots zeigen Ablauf und Ergebnis.

## Musterergebnis

<details>
<summary>Musterergebnis anzeigen</summary>

Das vollständige Nordwind-Register (fiktiv) steht in [`nordwind-ki-register.xlsx`](../project/nordwind-ki-register.xlsx). Die Spalten aus dieser Übung für alle acht Anwendungen:

| Nr. | Werkzeug | KI-System? | Risikostufe | Fundstelle | gilt ab |
| --- | --- | --- | --- | --- | --- |
| 1 | Microsoft 365 Copilot / ChatGPT | ja | Transparenz Art. 50 | Art. 3 Nr. 66; Art. 4; Art. 50 Abs. 4; Art. 25 Abs. 1 lit. c | 02.08.2026 |
| 2 | Website-Chatbot Kundenservice | ja | Transparenz Art. 50 | Art. 3 Nr. 3; Art. 50 Abs. 1, 2 | 02.08.2026 |
| 3 | HR-Software mit Bewerber-Score (ScoreHR 3) | ja | Hochrisiko Anhang III | Anhang III Nr. 4 lit. a; Art. 6 Abs. 3 UAbs. 3; Art. 26 | 02.12.2027 |
| 4 | Tourenoptimierung | ja | minimal | Art. 3 Nr. 1; Anhang III Nr. 4 lit. b | 02.02.2025 (Art. 4) |
| 5 | Müdigkeits-App im Lkw | ja | minimal | Erwägungsgrund 18; Anhang III Nr. 4 lit. b | 02.02.2025 (Art. 4) |
| 6 | Stimmungsanalyse im Callcenter | ja | verboten | Art. 3 Nr. 39; Art. 5 Abs. 1 lit. f | 02.02.2025 (Verbot) |
| 7 | Zahlungsziel-Scoring für Firmenkunden | ja | minimal | Anhang III Nr. 5 lit. b (natürliche Personen; offen bei Einzelkaufleuten) | 02.02.2025 (Art. 4) |
| 8 | Excel-Makro für Nachbestellungen | nein | kein KI-System | Art. 3 Nr. 1; LL Definition | – |

Nordwind-Fall 1 steht auf „Transparenz Art. 50“, weil Nordwind mit Copilot und ChatGPT auch Bilder erstellt, die als Deepfake gelten können (Art. 50 Abs. 4, **Einordnung des Kurses**); ohne solche Inhalte wäre es „minimal“.

Fall 3 im Kompass: Fragen 1–4 Nein, Frage 5 (Beschäftigung/Personal) Ja, Frage 6 (Profiling) Ja → „Hochrisiko-KI-System gemäß Art. 6 KI-VO“; Rolle Betreiber; keine Transparenzpflichten nach Art. 50 Abs. 3 und 4. Woher die Daten in „gilt ab“ kommen und warum für Fall 3 die Inbetriebnahme 2028 zählt: Modul 3.

</details>

## Fazit

- Anhang III erfasst Einsatzbereiche, nicht Technik: Personal (Nr. 4) und Kreditwürdigkeit natürlicher Personen (Nr. 5 lit. b) sind die typischen Fälle im Unternehmen.
- Profiling schließt jede Ausnahme aus; ein Score oder eine Rangliste je Bewerbung ist nach dem Wortlaut Profiling.
- Die Ausnahme prüft, dokumentiert und registriert der Anbieter; der Betreiber verlangt die Unterlagen.
- Der Kompass gibt eine erste, unverbindliche Einordnung auf Grundlage der Fassung von 2024.
