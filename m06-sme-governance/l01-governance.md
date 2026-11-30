# Lab 6.1: KI-Governance für KMU: Rollen, Richtlinie, Freigabe

**Quiz:**

<details>
<summary>Schreibt der AI Act eine KI-Richtlinie oder eine KI-beauftragte Person vor? A) ja, beides ist Pflicht · B) nur eine KI-beauftragte Person · C) nein, keines von beiden</summary>

**C)** Weder eine Richtlinie noch eine beauftragte Person steht als Pflicht in der KI-VO. Beide machen nachweisbar, dass Maßnahmen nach [Art. 4](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-4) und [Art. 26](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-26) getroffen wurden (**Einordnung des Kurses**).

</details>

<details>
<summary>Beschäftigte geben vertraulichen Quellcode in ChatGPT ein. Welche Regel fehlte bei Samsung 2023? A) welche Daten in welches Werkzeug dürfen · B) eine CE-Kennzeichnung für ChatGPT · C) eine Grundrechte-Folgenabschätzung</summary>

**A)** Samsung verbot generative KI erst nach dem Vorfall. Eine Richtlinie mit Datenklassen je Werkzeug regelt das vorher ([Bloomberg, 02.05.2023](https://www.bloomberg.com/news/articles/2023-05-02/samsung-bans-chatgpt-and-other-generative-ai-use-by-staff-after-leak)).

</details>

- KI-Governance heißt: Es ist klar, wer KI-Werkzeuge freigibt, welche erlaubt sind und welche Daten hinein dürfen.
- Für ein KMU reichen eine verantwortliche Person, eine kurze KI-Richtlinie und ein Freigabeprozess, der an den vorhandenen Software-Freigabeprozess angehängt wird.

## Begriffe

| Begriff | Bedeutung | Fundstelle |
| --- | --- | --- |
| KI-Governance | Regeln, Rollen und Abläufe, mit denen ein Unternehmen den Einsatz von KI steuert | – |
| KI-Richtlinie | interne Anweisung, welche KI-Werkzeuge wofür und mit welchen Daten genutzt werden dürfen | – |
| Datenklasse | Einstufung von Informationen nach Schutzbedarf, z. B. öffentlich, intern, vertraulich, personenbezogen | – |
| Freigabeprozess | fester Ablauf, bevor ein neues KI-Werkzeug genutzt werden darf | – |

## Mindestgerüst nach Unternehmensgröße

| Größe | Rolle | Einbinden |
| --- | --- | --- |
| bis ca. 100 Beschäftigte | eine verantwortliche Person mit Vertretung | IT, Datenschutz, Betriebsrat bei Freigaben |
| größere Unternehmen | ein kleines Gremium (z. B. IT, Personal, Datenschutz, Fachbereich) mit einer federführenden Person | Betriebsrat, Einkauf |

Das Gerüst ist eine **Einordnung des Kurses**; der AI Act schreibt keine Organisationsform vor.

## Inhalte einer KI-Richtlinie

| Abschnitt | Inhalt | Fundstelle |
| --- | --- | --- |
| 1 Zweck und Geltungsbereich | für wen die Richtlinie gilt, auch Dienstleister im Auftrag | Art. 4 |
| 2 Freigegebene Werkzeuge | Werkzeug, Zweck, freigegeben für wen; Quelle ist das KI-Register | – |
| 3 Datenklassen | welche Datenklasse in welches Werkzeug darf | DSGVO |
| 4 Verbotene Nutzungen | Emotionserkennung am Arbeitsplatz; Bewerbungen oder Leistung mit Chat-Werkzeugen bewerten oder ranken; Social Scoring; vertrauliche Daten in nicht freigegebene Werkzeuge | Art. 5 Abs. 1 lit. c, f; Art. 25 Abs. 1 lit. c (**offen**) |
| 5 Kennzeichnung von KI-Inhalten | Deepfakes offenlegen; KI-Texte zu Themen von öffentlichem Interesse ohne redaktionelle Verantwortung offenlegen | Art. 50 Abs. 4 |
| 6 Neue KI-Werkzeuge | Freigabeprozess in vier Schritten | – |
| 7 Verantwortlich und Vertretung | Name der Rolle, Vertretung, Erreichbarkeit | – |
| 8 Schulung | Pflichtschulung je Rollenprofil (Lab 5.1) | Art. 4 |
| 9 Verstöße und Vorfälle melden | an wen, wie, ohne Nachteile für Meldende | – |

Kurz bleibt gelesen: zwei Seiten reichen.

## Freigabeprozess in vier Schritten

```mermaid
flowchart LR
  A[1 Antrag<br/>Werkzeug, Zweck, Daten] --> B[2 Einstufung<br/>KI-Compliance-Kompass]
  B --> C[3 Prüfung<br/>Datenschutz und IT]
  C --> D[4 Freigabe<br/>Eintrag ins KI-Register]
```

| Schritt | Wer | Ergebnis |
| --- | --- | --- |
| 1 Antrag | Fachbereich | Werkzeug, Zweck, Datenklassen, Nutzende |
| 2 Einstufung | KI-Verantwortliche | Rolle, Risikostufe mit dem Kompass (Lab 2.3) |
| 3 Prüfung | Datenschutz und IT, bei Beschäftigtenbezug Betriebsrat | Auftragsverarbeitung, Sicherheit, Mitbestimmung |
| 4 Freigabe | KI-Verantwortliche oder Gremium | Eintrag ins KI-Register, Aufnahme in die Richtlinie |

Der Prozess wird an den vorhandenen Freigabeprozess für Software angehängt, nicht neu erfunden.

## Unterstützung für KMU

| Angebot | Fundstelle |
| --- | --- |
| Mitgliedstaaten führen Sensibilisierungs- und Schulungsmaßnahmen für KMU und Betreiber durch und richten Kanäle für Fragen ein | [Art. 62 Abs. 1 lit. b, c](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-62) |
| Das AI Office stellt standardisierte Muster und eine zentrale Informationsplattform bereit | Art. 62 Abs. 3 lit. a, b |
| KI-Service-Desk der Bundesnetzagentur: Informationen, Kompass, Kontakt (deutsch) | [bundesnetzagentur.de/ki](https://www.bundesnetzagentur.de/ki), Stand: 01.12.2026 |

## Praxisfall Samsung: vertraulicher Code in ChatGPT

Im April 2023 gaben Beschäftigte von Samsung internen Quellcode in ChatGPT ein. Samsung verbot daraufhin generative KI auf Firmengeräten. Erst kam der Vorfall, dann die Regel. Eine Richtlinie mit Datenklassen hätte vorher festgelegt, welche Daten in welches Werkzeug dürfen.

_Quelle: [Bloomberg, 02.05.2023](https://www.bloomberg.com/news/articles/2023-05-02/samsung-bans-chatgpt-and-other-generative-ai-use-by-staff-after-leak)._

## Übung: KI-Richtlinie für das eigene Unternehmen

**Datei:** [`ki-richtlinie-vorlage.docx`](../project/ki-richtlinie-vorlage.docx) · **Ergebnis:** Entwurf einer KI-Richtlinie für das eigene Unternehmen

Abschnitte und Standardtexte sind vorgegeben, die verbotenen Nutzungen bereits eingetragen. Grundlage ist das eigene KI-Register aus Lab 1.2 und 2.3.

1. Öffne `ki-richtlinie-vorlage.docx` und trage in Abschnitt 1 Firmenname und Geltungsbereich ein.
2. Übernimm in Abschnitt 2 „Freigegebene Werkzeuge“ die Werkzeuge aus dem eigenen Register mit Zweck und Nutzergruppe.
3. Setze in Abschnitt 3 in der Tabelle „Datenklassen“ je Werkzeug ja oder nein für öffentlich, intern, vertraulich und personenbezogen.
4. Trage in Abschnitt 7 die verantwortliche Rolle und die Vertretung ein, fülle die übrigen Platzhalter (freigebende Rolle in Abschnitt 6, Meldeadresse in Abschnitt 9, „Gültig ab“) und speichere als `ki-richtlinie-<unternehmen>.docx`.

| Typischer Fehler | Lösung |
| --- | --- |
| Werkzeug mit Risikostufe „verboten“ als freigegeben eingetragen | in Abschnitt 4 „Verbotene Nutzungen“ belassen, nicht in Abschnitt 2 |
| personenbezogene Daten für ein frei genutztes Chat-Werkzeug auf „ja“ | „ja“ nur, wo ein Vertrag zur Auftragsverarbeitung (Art. 28 DSGVO) besteht |
| Name einer Person statt einer Rolle eingetragen | Rolle eintragen („Leitung IT“), damit die Richtlinie Personalwechsel übersteht |

## Musterergebnis

<details>
<summary>Musterergebnis anzeigen</summary>

Vollständig in [`nordwind-ki-richtlinie.docx`](../project/nordwind-ki-richtlinie.docx). Die entscheidenden Teile der fiktiven Nordwind Logistik GmbH:

| Abschnitt | Nordwind |
| --- | --- |
| 1 Geltungsbereich | alle Beschäftigten und Personen im Auftrag, alle Standorte |
| 2 Freigegebene Werkzeuge | Microsoft 365 Copilot (alle Büroarbeitsplätze), ChatGPT Unternehmenskonto (Marketing, Vertrieb), Website-Chatbot (Kundenservice), Tourenoptimierung (Disposition), Zahlungsziel-Scoring (Finanzbuchhaltung) |
| 4 Verbotene Nutzungen | Stimmungsanalyse zur Bewertung Beschäftigter (Art. 5 Abs. 1 lit. f); Social Scoring (lit. c); Bewerbungen oder Leistung mit Copilot oder ChatGPT bewerten oder ranken (Art. 25 Abs. 1 lit. c, offen); Daten in nicht freigegebene Werkzeuge; KI-Ausgaben ungeprüft weitergeben |
| 7 Verantwortlich | KI-Verantwortliche: Leitung IT; Vertretung: Leitung Qualitätsmanagement; bei Freigaben: Datenschutzbeauftragte, Informationssicherheit, Betriebsrat |

Abschnitt 3, Datenklassen je Werkzeug:

| Werkzeug | öffentlich | intern | vertraulich | personenbezogen |
| --- | --- | --- | --- | --- |
| Microsoft 365 Copilot | ja | ja | ja | nur eigene Vorgänge, keine Bewerbungen |
| ChatGPT (Unternehmenskonto) | ja | ja | nein | nein |
| Website-Chatbot | ja | nein | nein | nur Sendungsdaten der anfragenden Person |
| Tourenoptimierung | ja | ja | ja | Lieferadressen |
| Zahlungsziel-Scoring | ja | ja | ja | nein |

</details>

## Fazit

- Der AI Act verlangt keine Richtlinie, aber sie ist der einfachste Nachweis für Art. 4 und Art. 26.
- Eine Richtlinie regelt Werkzeuge, Datenklassen, verbotene Nutzungen, Kennzeichnung und Freigabe.
- Der Freigabeprozess hängt am vorhandenen Software-Prozess und endet mit dem Eintrag ins KI-Register.
