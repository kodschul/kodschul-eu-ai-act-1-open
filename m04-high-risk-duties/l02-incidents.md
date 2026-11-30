# Lab 4.2: Meldeweg bei Risiken und Vorfällen

**Quiz:**

<details>
<summary>Eine HR-Software lehnt auffällig viele Bewerbungen von Menschen über 55 ab. Was tut der Betreiber? A) abwarten, bis der Anbieter ein Update liefert · B) nur die Datenschutzbeauftragte informieren · C) Nutzung aussetzen, Anbieter und Behörde informieren</summary>

**C)** Bei Grund zur Annahme eines Risikos informiert der Betreiber unverzüglich Anbieter oder Händler und die Marktüberwachungsbehörde und setzt die Verwendung aus ([Art. 26 Abs. 5](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-26)).

</details>

<details>
<summary>Wie schnell muss eine Datenpanne nach der DSGVO gemeldet werden? A) 72 Stunden · B) 24 Stunden · C) 15 Tage</summary>

**A)** Binnen 72 Stunden an die Datenschutzaufsicht ([Art. 33 DSGVO](https://eur-lex.europa.eu/eli/reg/2016/679/oj/deu), Lab 1.3). Für schwerwiegende KI-Vorfälle gelten eigene Fristen von 2, 10 oder 15 Tagen ([Art. 73](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-73)).

</details>

- Der Betreiber sieht Fehler im Betrieb meist zuerst. Er überwacht das System anhand der Betriebsanleitung und hat bei Risiken und Vorfällen einen festen Meldeweg ([Art. 26 Abs. 5](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-26)).
- Die Meldung an die Behörde macht im Regelfall der Anbieter ([Art. 73 Abs. 1](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-73)). Ist er nicht erreichbar, gilt Art. 73 entsprechend für den Betreiber.

## Begriffe

| Begriff | Bedeutung | Fundstelle |
| --- | --- | --- |
| Schwerwiegender Vorfall | Vorfall oder Fehlfunktion eines KI-Systems, der direkt oder indirekt zu einer der Folgen in Art. 3 Nr. 49 lit. a–d führt (Tabelle unten) | Art. 3 Nr. 49 |
| Risiko im Sinne des Art. 79 Abs. 1 | Risiko eines KI-Systems für Gesundheit, Sicherheit oder Grundrechte von Personen; Auslöser für Aussetzen und Information | Art. 26 Abs. 5 |
| Marktüberwachungsbehörde | Behörde, die prüft, ob KI auf dem Markt den Regeln entspricht; in Deutschland in der Regel die Bundesnetzagentur | KI-MIG, Lab 1.2 |

## Schwerwiegender Vorfall nach Art. 3 Nr. 49

„einen Vorfall oder eine Fehlfunktion bezüglich eines KI-Systems, das bzw. die direkt oder indirekt eine der nachstehenden Folgen hat:“ ([Art. 3 Nr. 49](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-3))

| Buchstabe | Folge |
| --- | --- |
| a | Tod oder schwere gesundheitliche Schädigung einer Person |
| b | schwere und unumkehrbare Störung der Verwaltung oder des Betriebs kritischer Infrastrukturen |
| c | Verletzung von Pflichten aus den Unionsrechtsvorschriften zum Schutz der Grundrechte |
| d | schwere Sach- oder Umweltschäden |

## Meldeweg des Betreibers nach Art. 26 Abs. 5

<img src="https://raw.githubusercontent.com/kodschul/kodschul-eu-ai-act-1-open/df777794a15e7596e9c4e0489f28a8a62651656b/assets/images/m04/meldeweg-betreiber.png" alt="Meldeweg des Betreibers: Risiko oder Vorfall erkennen, Nutzung aussetzen, Anbieter informieren, Behörde informieren, dokumentieren" width="720" />

_Quelle: eigene Darstellung nach Art. 26 Abs. 5 und Art. 73 KI-VO, 01.12.2026._

| Lage | Was der Betreiber tut | Fundstelle |
| --- | --- | --- |
| laufender Betrieb | Betrieb anhand der Betriebsanleitung überwachen, Anbieter gegebenenfalls nach Art. 72 informieren | Art. 26 Abs. 5 Satz 1 |
| Grund zur Annahme eines Risikos | unverzüglich Anbieter oder Händler und Marktüberwachungsbehörde informieren, Verwendung **aussetzen** | Art. 26 Abs. 5 Satz 2 |
| schwerwiegender Vorfall festgestellt | unverzüglich **zuerst den Anbieter**, dann Einführer oder Händler und die Marktüberwachungsbehörden informieren | Art. 26 Abs. 5 Satz 3 |
| Anbieter nicht erreichbar | Meldepflicht nach Art. 73 gilt entsprechend für den Betreiber | Art. 26 Abs. 5 Satz 4 |

Die Protokolle des Systems sollen genau diese Überwachung ermöglichen ([Art. 12 Abs. 2 lit. c](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-12)).

## Meldefristen nach Art. 73

| Fall | Spätestens | Fundstelle |
| --- | --- | --- |
| Regelfall | 15 Tage, nachdem Anbieter oder Betreiber Kenntnis vom Vorfall erlangt hat | Art. 73 Abs. 2 |
| weitverbreiteter Verstoß oder schwere und unumkehrbare Störung kritischer Infrastruktur (Art. 3 Nr. 49 lit. b) | 2 Tage | Art. 73 Abs. 3 |
| Tod einer Person | 10 Tage | Art. 73 Abs. 4 |

Ist das nötig, um die Frist zu halten, reicht zuerst ein unvollständiger Erstbericht, dem ein vollständiger Bericht folgt ([Art. 73 Abs. 5](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-73)).

## Pflichten des Anbieters im Hintergrund

Diese Pflichten erfüllt der Anbieter. Der Betreiber muss sie kennen, weil er dem Anbieter die Informationen dafür liefert.

| Pflicht des Anbieters | Was dahintersteht | Fundstelle |
| --- | --- | --- |
| Beobachtung nach dem Inverkehrbringen | Erfahrungen aus dem Betrieb sammeln und auswerten; Betreiber liefern Hinweise | Art. 72 |
| Qualitätsmanagementsystem | festgelegte Abläufe für Entwicklung, Prüfung, Änderung und Meldung | Art. 17 |
| Technische Dokumentation | Nachweis für Behörden, wie das System gebaut und geprüft ist | Art. 11 mit Anhang IV |
| Meldung schwerwiegender Vorfälle | Meldung an die Behörde, danach Untersuchung, Risikobewertung, Korrekturmaßnahmen | Art. 73 Abs. 1, 6 |

## Praxisfall Nordwind: Bewerbungen über 55

Fiktives Szenario: Die HR-Software der Nordwind Logistik GmbH ist in Betrieb. Die Personalleitung bemerkt im Monatsbericht, dass Bewerbungen von Menschen über 55 Jahre deutlich häufiger einen niedrigen Score bekommen.

| Schritt | Was Nordwind tut | Fundstelle |
| --- | --- | --- |
| 1 | Score-Funktion aussetzen, Bewerbungen bis zur Klärung ohne Score sichten | Art. 26 Abs. 5 Satz 2 |
| 2 | Anbieter schriftlich informieren, Protokolle sichern | Art. 26 Abs. 5, Abs. 6 |
| 3 | Bundesnetzagentur als Marktüberwachungsbehörde informieren | Art. 26 Abs. 5 Satz 2 |
| 4 | Datenschutzbeauftragte einbinden (personenbezogene Daten, mögliche Datenpanne) | Art. 33 DSGVO |
| 5 | Ablauf, Entscheidungen und Fristen dokumentieren | Art. 26 Abs. 5 |

Ob eine Altersbenachteiligung schon ein schwerwiegender Vorfall nach Art. 3 Nr. 49 lit. c ist, hängt vom Einzelfall ab. Mindestens besteht Grund zur Annahme eines Risikos, also gilt Satz 2 (**Einordnung des Kurses**).

## Fazit

- Bei einem Risiko: aussetzen, Anbieter oder Händler und Behörde informieren.
- Bei einem schwerwiegenden Vorfall: zuerst den Anbieter, dann Händler und Behörde; ist der Anbieter nicht erreichbar, meldet der Betreiber.
- Meldefristen nach Art. 73: 15 Tage, 2 Tage oder 10 Tage.
