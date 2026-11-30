# Lab 3.2: Was schon gilt und was bis Dezember 2027 kommt

**Quiz:**

<details>
<summary>Was passiert mit einer Pflicht, deren Stichtag schon verstrichen ist? A) Sie gilt seit dem Stichtag weiter · B) Sie verfällt und muss nicht mehr erfüllt werden · C) Sie verschiebt sich automatisch um ein Jahr</summary>

**A)** Die Stichtage in Art. 113 sind Geltungsbeginne, keine Fristen zum Abwarten. Wer z. B. noch keine Maßnahmen zur KI-Kompetenz ergriffen hat, erfüllt eine Pflicht nicht, die seit 02.02.2025 gilt ([Art. 4](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-4)).

</details>

<details>
<summary>Schreibt der AI Act jedem Unternehmen ein KI-Register vor? A) Ja, für jedes Unternehmen mit KI · B) Nur ab 250 Beschäftigten · C) Nein, aber es ist der einfachste Nachweis</summary>

**C)** Eine Pflicht zum internen KI-Register enthält der AI Act nicht. Empfohlen ist es trotzdem: Jede Pflicht hängt an einem Werkzeug und seiner Einstufung (**Einordnung des Kurses**).

</details>

- Drei Gruppen von Pflichten: schon fällig, empfohlen ohne Pflicht, fällig ab 02.12.2027 bzw. ab Inbetriebnahme eines Hochrisiko-Systems.
- Das eigene KI-Register zeigt die Frist je Werkzeug in der Spalte „gilt ab“; sie ergibt sich aus der Risikostufe.

## Schon fällig (Stand: 01.12.2026)

| Pflicht | gilt seit | Fundstelle |
| --- | --- | --- |
| verbotene Praktiken abgeschaltet, z. B. Emotionserkennung bei Beschäftigten | 02.02.2025 | Art. 5 Abs. 1; Art. 113 Abs. 3 lit. a |
| Maßnahmen zur KI-Kompetenz für alle, die KI im Auftrag des Unternehmens nutzen | 02.02.2025 (neu gefasst 27.07.2026) | Art. 4 |
| Transparenzhinweise: Chatbot als KI erkennbar, Deepfakes offengelegt | 02.08.2026 | Art. 50; Art. 113 Abs. 2 |
| neue Verbote: intime Bilder ohne Zustimmung, Darstellungen sexuellen Kindesmissbrauchs | 02.12.2026 | Art. 5 Abs. 1 lit. ba, bb; Art. 113 Abs. 3 lit. a |

## Empfohlen, keine Pflicht nach dem AI Act

| Maßnahme | warum | Bezug |
| --- | --- | --- |
| KI-Register mit Rolle, Einstufung und Frist je Werkzeug | Grundlage für jede weitere Pflicht und für den Nachweis gegenüber der Bundesnetzagentur | Art. 4, 26, 50 (**Einordnung des Kurses**) |
| eine verantwortliche Person mit Vertretung | jemand muss Freigaben, Schulungen und Register pflegen (Lab 6.1) | Art. 4, 26 (**Einordnung des Kurses**) |

Das interne KI-Register ist nicht die EU-Datenbank für Hochrisiko-Systeme, in die sich Anbieter eintragen (Art. 49, Lab 4.1).

## Fällig ab 02.12.2027 oder ab Inbetriebnahme

| Pflicht | ab | Fundstelle |
| --- | --- | --- |
| Betreiberpflichten für Hochrisiko-KI nach Anhang III (Verwendung gemäß Betriebsanleitung, menschliche Aufsicht, Protokolle, Information) | 02.12.2027 bzw. ab Inbetriebnahme eines neuen Systems danach | Art. 26; Art. 113 Abs. 3 lit. c Ziff. i |
| Unterlagen der Anbieter: Betriebsanleitung, EU-Konformitätserklärung, CE-Kennzeichnung | 02.12.2027 | Art. 13, 47, 48 (Lab 4.1) |
| Hochrisiko-KI in Produkten nach Anhang I | 02.08.2028 | Art. 113 Abs. 3 lit. c Ziff. ii |

Wer heute kauft oder ausschreibt, lässt sich diese Unterlagen schon jetzt vertraglich zusichern (Lab 4.1).

## Verarbeitungsverzeichnis als Quelle für das KI-Register

Viele Unternehmen führen schon eine Liste ihrer Systeme: das Verzeichnis von Verarbeitungstätigkeiten nach Art. 30 DSGVO. Jede Verarbeitung mit KI-Werkzeug (z. B. Bewerbermanagement, Callcenter-Software) ist dort bereits erfasst und lässt sich ins KI-Register übernehmen. Auch Lizenzlisten der IT und das Asset-Verzeichnis eines ISMS (Lab 1.3) sind gute Quellen.

## Spalte „gilt ab“ im KI-Register

Die Vorlage [`ki-register-vorlage.xlsx`](../project/ki-register-vorlage.xlsx) füllt die Spalte „gilt ab“ per Formel aus der Spalte „Risikostufe“ (Blatt „Risikostufen“). Das Datum ist der Stichtag der wichtigsten Pflicht dieser Stufe:

| Risikostufe | gilt ab | Grund | Fundstelle |
| --- | --- | --- | --- |
| verboten | 02.02.2025 | Verbot gilt seit diesem Tag | Art. 5; Art. 113 Abs. 3 lit. a |
| Hochrisiko Anhang III | 02.12.2027 | Hochrisiko-Pflichten für Anhang III | Art. 113 Abs. 3 lit. c Ziff. i |
| Hochrisiko Anhang I | 02.08.2028 | Hochrisiko-Pflichten für Produkte nach Anhang I | Art. 113 Abs. 3 lit. c Ziff. ii |
| Transparenz Art. 50 | 02.08.2026 | Transparenzpflichten | Art. 113 Abs. 2 |
| minimal | 02.02.2025 | nur KI-Kompetenz | Art. 4; Art. 113 Abs. 3 lit. a |
| kein KI-System | – | AI Act gilt nicht | Art. 3 Nr. 1 |

Die KI-Kompetenz (Art. 4) gilt für jede Zeile mit einem KI-System, egal welche Stufe.

## Praxisfall Nordwind-Register mit Frist

Ausschnitt aus [`nordwind-ki-register.xlsx`](../project/nordwind-ki-register.xlsx) (fiktiv; Einstufung aus Lab 2.1–2.3, Einordnung des Kurses):

| Nr. | Werkzeug | Risikostufe | gilt ab | Was das für Nordwind heißt |
| --- | --- | --- | --- | --- |
| 1 | Microsoft 365 Copilot / ChatGPT | Transparenz Art. 50 | 02.08.2026 | Deepfakes und veröffentlichte KI-Texte von öffentlichem Interesse ohne redaktionelle Verantwortung offenlegen (Art. 50 Abs. 4) |
| 2 | Website-Chatbot | Transparenz Art. 50 | 02.08.2026 | Hinweis auf KI-Interaktion und maschinenlesbare Kennzeichnung (Art. 50 Abs. 1, 2) |
| 3 | ScoreHR 3 (geplant) | Hochrisiko Anhang III | 02.12.2027 | Pflichten ab Inbetriebnahme 2028; Anforderungen jetzt in die Ausschreibung |
| 4 | Tourenoptimierung | minimal | 02.02.2025 | KI-Kompetenz |
| 5 | Müdigkeits-App | minimal | 02.02.2025 | KI-Kompetenz; daneben DSGVO und BetrVG |
| 6 | Stimmungsanalyse Callcenter | verboten | 02.02.2025 | Angebot ablehnen, nicht einführen |
| 7 | Zahlungsziel-Scoring | minimal (**offen** bei Einzelkaufleuten) | 02.02.2025 | KI-Kompetenz |
| 8 | Excel-Makro | kein KI-System | – | nicht im Anwendungsbereich |

Im eigenen Register steht das Datum nach der Übung in Lab 2.3 bereits in der Zeile der eingestuften Anwendung.

## Fazit

- Verbote, KI-Kompetenz und Transparenzhinweise sind schon fällig; Verspätung heißt sofort nachholen.
- KI-Register und verantwortliche Person sind keine Pflicht, aber der einfachste Nachweis.
- Hochrisiko-Pflichten kommen am 02.12.2027 oder mit der Inbetriebnahme eines neuen Systems.
- Das Verarbeitungsverzeichnis nach Art. 30 DSGVO liefert die meisten Einträge für das KI-Register.
