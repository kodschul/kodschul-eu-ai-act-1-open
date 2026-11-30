# Lab 2.2: Wann ein Tool ein KI-System ist

**Quiz:**

<details>
<summary>Nordwind-Fall 8: Ein Excel-Makro bestellt Ware nach, sobald der Mindestbestand unterschritten ist. KI-System? A) nein, es folgt festen Regeln von Menschen · B) ja, es entscheidet selbstständig · C) ja, weil es automatisch arbeitet</summary>

**A)** Systeme, die „auf ausschließlich von natürlichen Personen definierten Regeln für das automatische Ausführen von Operationen beruhen“, sind keine KI-Systeme ([Erwägungsgrund 12](https://ai-act-service-desk.ec.europa.eu/de/ai-act/recital-12); Leitlinien zur Definition, C(2025) 924).

</details>

<details>
<summary>Nordwind-Fall 4: Eine Tourenoptimierung leitet aus Verkehrs-, Ladungs- und Termindaten die Routen der Fahrzeuge ab. Was ist sie? A) kein KI-System · B) Hochrisiko-KI, weil sie die Arbeit der Fahrer steuert · C) KI-System mit minimalem Risiko</summary>

**C)** Das System leitet aus Eingaben ab, wie Ausgaben (Routen) erzeugt werden ([Art. 3 Nr. 1](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-3)). Hochrisiko erst, wenn es Touren nach Verhalten oder persönlichen Merkmalen der Fahrer zuweist ([Anhang III Nr. 4 lit. b](https://ai-act-service-desk.ec.europa.eu/de/ai-act/annex-3)). Einordnung des Kurses.

</details>

<details>
<summary>Nordwind-Fall 5: Eine Kamera-App im Lkw erkennt Müdigkeit am Gesicht und warnt nur den Fahrer. Was gilt? A) verbotene Emotionserkennung am Arbeitsplatz · B) KI-System, aber keine Emotionserkennung · C) kein KI-System</summary>

**B)** Ermüdung ist ein physischer Zustand, keine Emotion; das Erkennen von Ermüdung bei Berufsfahrern zur Unfallvermeidung nennt [Erwägungsgrund 18](https://ai-act-service-desk.ec.europa.eu/de/ai-act/recital-18) ausdrücklich.

</details>

- Der AI Act gilt nur für KI-Systeme. Bevor eine Risikostufe zählt, steht deshalb die Frage: Ist dieses Werkzeug überhaupt ein KI-System?
- Maßstab sind die Definition in Art. 3 Nr. 1 und die Leitlinien der Kommission zur Definition eines KI-Systems (C(2025) 924, 06.02.2025).

## Begriffe

| Begriff | Bedeutung | Fundstelle |
| --- | --- | --- |
| Ableiten | Die Software erzeugt ihre Ausgabe aus gelernten oder kodierten Zusammenhängen, statt nur fest programmierte Schritte abzuarbeiten | Art. 3 Nr. 1; Erwägungsgrund 12 |
| Autonomie | Das System arbeitet bis zu einem gewissen Grad ohne menschliches Zutun | Erwägungsgrund 12 |
| Anpassungsfähigkeit | Das System kann sich durch Lernen während der Nutzung verändern; kein Muss | Erwägungsgrund 12 |
| Leitlinien zur Definition | Auslegungshilfe der Kommission mit Beispielen, was als KI-System gilt; nicht verbindlich, aber der wichtigste Maßstab für Behörden | C(2025) 924 |

## Definition des KI-Systems nach Art. 3 Nr. 1

> „KI-System“ ein maschinengestütztes System, das für einen in unterschiedlichem Grade autonomen Betrieb ausgelegt ist und das nach seiner Betriebsaufnahme anpassungsfähig sein kann und das aus den erhaltenen Eingaben für explizite oder implizite Ziele ableitet, wie Ausgaben wie etwa Vorhersagen, Inhalte, Empfehlungen oder Entscheidungen erstellt werden, die physische oder virtuelle Umgebungen beeinflussen können;

_Quelle: [Art. 3 Nr. 1 KI-VO](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-3), AI Act Service Desk, abgerufen am 01.12.2026._

Die Leitlinien zerlegen die Definition in sieben Merkmale:

| Merkmal | Bedeutung | Frage für die Praxis |
| --- | --- | --- |
| 1 maschinengestützt | läuft auf Hardware und Software | Ist es eine Software? (fast immer ja) |
| 2 gewisser Grad an Autonomie | arbeitet ohne Eingriff bei jedem Schritt | Muss ein Mensch jeden Schritt anstoßen? |
| 3 ggf. Anpassungsfähigkeit | kann nach dem Start dazulernen; nicht zwingend | Ändert sich das Verhalten mit neuen Daten? |
| 4 explizite oder implizite Ziele | verfolgt vorgegebene oder aus Daten gelernte Ziele | Wofür ist es optimiert? |
| 5 leitet aus Eingaben ab | erzeugt Ausgaben aus gelernten oder kodierten Zusammenhängen | Hat jemand jede Regel selbst geschrieben? |
| 6 Ausgaben: Vorhersagen, Inhalte, Empfehlungen, Entscheidungen | liefert ein Ergebnis, nicht nur gespeicherte Daten | Was kommt heraus? |
| 7 beeinflusst Umgebungen | die Ausgabe wirkt auf die reale oder digitale Welt | Handelt jemand auf Grundlage der Ausgabe? |

Das entscheidende Merkmal ist das Ableiten (Nr. 5). Dazu gehören maschinelles Lernen und logik- und wissensgestützte Ansätze ([Erwägungsgrund 12](https://ai-act-service-desk.ec.europa.eu/de/ai-act/recital-12)).

## Software, die kein KI-System ist

Erwägungsgrund 12: Die Definition soll KI von „einfacheren herkömmlichen Softwaresystemen und Programmierungsansätzen abgrenzen“ und sich „nicht auf Systeme beziehen, die auf ausschließlich von natürlichen Personen definierten Regeln für das automatische Ausführen von Operationen beruhen“. Die Fähigkeit abzuleiten „geht über die einfache Datenverarbeitung hinaus“.

| Typ | Beispiel | KI-System? |
| --- | --- | --- |
| feste Wenn-dann-Regeln, von Menschen geschrieben | Excel-Makro, Workflow-Regel im ERP | nein |
| einfache Datenverarbeitung | Sortieren, Filtern, Summen, Berichte | nein |
| gelerntes Modell | Spamfilter, Bilderkennung, Sprachmodell | ja |
| Software, die mit „intelligent“ wirbt | je nach Technik | Hersteller fragen |

_Quelle: [Leitlinien der Kommission zur Definition eines KI-Systems](https://digital-strategy.ec.europa.eu/en/library/commission-publishes-guidelines-ai-system-definition-facilitate-first-ai-acts-rules-application), C(2025) 924, 06.02.2025._

Ist ein Werkzeug kein KI-System, gilt der AI Act nicht. DSGVO, Arbeitsrecht und Produkthaftung gelten trotzdem (Lab 1.3).

## Drei Nordwind-Grenzfälle

Nordwind Logistik GmbH ist fiktiv; die Einstufung ist eine Einordnung des Kurses.

| Fall | Anwendung | KI-System? | Risikostufe | Begründung | Fundstelle |
| --- | --- | --- | --- | --- | --- |
| 4 | Tourenoptimierung | ja | minimal | leitet aus Verkehr, Ladung und Lieferfenstern die Routen ab; weist keine Touren nach Fahrerverhalten zu | Art. 3 Nr. 1; Anhang III Nr. 4 lit. b |
| 5 | Müdigkeits-App im Lkw | ja | minimal | erkennt Ermüdung, einen physischen Zustand, keine Emotion; warnt nur den Fahrer | Erwägungsgrund 18 |
| 8 | Excel-Makro für Nachbestellungen | nein | kein KI-System | führt nur von Menschen festgelegte Regeln aus | Erwägungsgrund 12; LL Definition |

Fall 6 (Stimmungsanalyse im Callcenter) ist ein KI-System, aber verboten (Lab 2.1).

### Grenzen der drei Fälle

- **Tourenoptimierung:** Weist das System Touren nach dem Verhalten oder persönlichen Merkmalen der Fahrer zu, ist es Hochrisiko ([Anhang III Nr. 4 lit. b](https://ai-act-service-desk.ec.europa.eu/de/ai-act/annex-3)). Ein Routenrechner, der nur feste Regeln abarbeitet, wäre kein KI-System.
- **Müdigkeits-App:** Gehen Warnungen oder Daten an den Arbeitgeber, um Fahrer zu bewerten, ist Anhang III Nr. 4 lit. b zu prüfen. Eine Kamera auf Beschäftigte berührt immer DSGVO und Mitbestimmung (§ 87 Abs. 1 Nr. 6 BetrVG). Ab Werk verbaute Systeme fallen unter das Fahrzeugrecht nach Anhang I Abschnitt B; dafür gelten nur ausgewählte Artikel der KI-Verordnung ([Art. 2 Abs. 2](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-2)).
- **Excel-Makro:** Wird das Makro durch ein gelerntes Prognosemodell ersetzt (z. B. Bedarfsvorhersage), ändert sich die Antwort.

### Erwägungsgrund 18: Ermüdung ist keine Emotion

> Dies umfasst nicht physische Zustände wie Schmerz oder Ermüdung, einschließlich beispielsweise Systeme, die zur Erkennung des Zustands der Ermüdung von Berufspiloten oder -fahrern eigesetzt werden, um Unfälle zu verhindern. Es geht dabei auch nicht um die bloße Erkennung offensichtlicher Ausdrucksformen, Gesten und Bewegungen, es sei denn, sie werden zum Erkennen oder Ableiten von Emotionen verwendet.

_Quelle: [Erwägungsgrund 18](https://ai-act-service-desk.ec.europa.eu/de/ai-act/recital-18), Schreibweise wie im amtlichen Text, abgerufen am 01.12.2026. Volltext: [Wortlaut](../00-wortlaute.md#eg-18)._

## Fragen an den Hersteller

Was in einer gekauften Software steckt, steht selten im Prospekt. Diese Fragen klären es beim Einkauf:

| Frage | Hinweis auf ein KI-System |
| --- | --- |
| Wurde ein Modell mit Daten trainiert? | ja → KI-System |
| Wer hat die Entscheidungsregeln geschrieben: Menschen oder ein Lernverfahren? | Lernverfahren → KI-System |
| Ändert sich das Ergebnis mit neuen Daten, ohne dass jemand Regeln anpasst? | ja → KI-System |
| Ist ein Sprachmodell eines Drittanbieters eingebaut (z. B. für Texte oder Zusammenfassungen)? | ja → KI-System, oft mit GPAI-Modell (Lab 1.2) |

## Fazit

- Erst die Definition, dann die Risikostufe: Ohne Ableiten kein KI-System, ohne KI-System kein AI Act.
- Feste, von Menschen geschriebene Regeln und einfache Datenverarbeitung sind keine KI.
- Ermüdung ist keine Emotion: Müdigkeitswarner fallen nicht unter das Verbot der Emotionserkennung.
- Im eigenen Register wird die Spalte „KI-System?“ in Lab 2.3 gesetzt, zusammen mit der Risikostufe.
