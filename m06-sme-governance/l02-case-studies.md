# Lab 6.2: Fallstudien: HR-Software, Chatbot, GPAI-Einsatz

- Drei Fälle der fiktiven Nordwind Logistik GmbH zeigen, wie aus Rolle, Einstufung und Frist ein Maßnahmenplan wird. Jeder Fall hat ein reales Vorbild.
- Danach entsteht der eigene Plan: Phase 1 der Checkliste, also die Maßnahmen, die sofort fällig sind (die übrigen Phasen: Lab 7.1).

## Aufbau eines Maßnahmenplans

| Spalte | Inhalt | Beispiel |
| --- | --- | --- |
| Maßnahme | eine konkrete Handlung, mit Verb | KI-Hinweis beim Start des Chats einblenden |
| Fundstelle | die Pflicht dahinter | Art. 50 Abs. 1 |
| verantwortlich | Rolle, nicht Name | Leitung Kundenservice |
| Frist | Datum oder Ereignis | sofort; vor der Vergabe |
| Status | offen, in Arbeit, erledigt | offen |

Reihenfolge: Was heute schon gilt und heute schon passiert, kommt zuerst. Was erst mit einem künftigen System gilt, folgt.

Fertiger Plan für alle drei Fälle: [`nordwind-massnahmenplan.xlsx`](../project/nordwind-massnahmenplan.xlsx).

## Fall A: HR-Software mit Score und Copilot in der Personalabteilung

Fallblatt: [`fallblatt-a-hr.md`](../project/fallblatt-a-hr.md)

| | |
| --- | --- |
| Ausgangslage | Nordwind schreibt eine HR-Software mit Score und Rangliste aus (Inbetriebnahme 2028). Die Personalabteilung lässt Lebensläufe schon jetzt in Copilot bewerten und ranken. |
| Rolle | Betreiber der HR-Software; beim Ranking mit Copilot nach dem Wortlaut möglicherweise Anbieter einer Hochrisiko-KI ([Art. 25 Abs. 1 lit. c](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-25), **offen**) |
| Einstufung | Hochrisiko nach Anhang III Nr. 4 lit. a; Score je Bewerbung ist Profiling, keine Ausnahme (Art. 6 Abs. 3 UAbs. 3, **Einordnung des Kurses**) |
| Fristen | Betreiberpflichten ab Inbetriebnahme; Anforderungen jetzt in die Ausschreibung |
| Vorbild | Amazon-Bewerber-Ranking ([Reuters, 10.10.2018](https://www.reuters.com/article/us-amazon-com-jobs-automation-insight-idUSKCN1MK08G)); Mobley v. Workday (Lab 4.1) |

| Nr. | Maßnahme | Fundstelle | verantwortlich | Frist |
| --- | --- | --- | --- | --- |
| A1 | Bewerbungen nicht mehr mit Copilot bewerten oder ranken; Regel in die KI-Richtlinie | Art. 25 Abs. 1 lit. c (offen) | Personalleitung | sofort |
| A2 | Anforderungen nach Art. 13 Abs. 3 und Kaufnachweise in die Ausschreibung; Rückfrage an den Bieter | Art. 13 Abs. 3; Art. 26 Abs. 1; Art. 47–49 | Einkauf | 31.01.2027 |
| A3 | Betriebsrat vor Vertragsschluss informieren, Betriebsvereinbarung abstimmen | Art. 26 Abs. 7; § 87 Abs. 1 Nr. 6, § 95 BetrVG | Personalleitung | 30.06.2027 |
| A4 | Betreiber-Akte ScoreHR 3 anlegen: Aufsicht, Protokolle sechs Monate, Information der Bewerbenden | Art. 26 Abs. 2, 6, 11 | Personalleitung | vor Inbetriebnahme 2028 |
| A5 | Datenschutz-Folgenabschätzung mit den Angaben des Anbieters | Art. 26 Abs. 9; Art. 35 DSGVO | Datenschutzbeauftragte | vor Inbetriebnahme 2028 |
| A6 | Aufsichtspersonen in der Personalabteilung schulen | Art. 4; Art. 26 Abs. 2 | KI-Verantwortliche | vor Inbetriebnahme 2028 |

**Quiz:**

<details>
<summary>Welche Maßnahme kommt in Fall A zuerst? A) Betreiber-Akte für 2028 anlegen · B) Ranken von Lebensläufen mit Copilot beenden · C) CE-Kennzeichnung beim Anbieter anfordern</summary>

**B)** Das Ranking läuft heute und kann Nordwind nach dem Wortlaut zum Anbieter einer Hochrisiko-KI machen ([Art. 25 Abs. 1 lit. c](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-25), offen). Akte und CE-Zeichen betreffen erst das künftige System.

</details>

## Fall B: Website-Chatbot unter eigenem Namen

Fallblatt: [`fallblatt-b-chatbot.md`](../project/fallblatt-b-chatbot.md)

| | |
| --- | --- |
| Ausgangslage | Nordwind hat den Chatbot im Kundenservice selbst auf einem Sprachmodell gebaut und betreibt ihn unter eigenem Namen. |
| Rolle | Anbieter ([Art. 3 Nr. 3](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-3)) |
| Einstufung | Transparenzpflichten: Hinweis auf die KI-Interaktion, maschinenlesbare Kennzeichnung erzeugter Inhalte ([Art. 50 Abs. 1, 2](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-50)); wie das bei Text technisch aussieht, ist **offen** (Kodex Art. 50) |
| Fristen | Art. 50 gilt seit 02.08.2026; für generative Systeme, die vorher auf dem Markt waren, Abs. 2 bis 02.12.2026 ([Art. 111 Abs. 4](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-111)) |
| Vorbild | Moffatt v. Air Canada: Haftung für die falsche Auskunft des Chatbots (Lab 5.2) |

| Nr. | Maßnahme | Fundstelle | verantwortlich | Frist |
| --- | --- | --- | --- | --- |
| B1 | Hinweis „Hier antwortet ein KI-System“ zu Beginn jeder Unterhaltung | Art. 50 Abs. 1, 5 | Leitung Kundenservice | sofort |
| B2 | Maschinenlesbare Kennzeichnung der Chatbot-Texte mit dem Entwicklungsteam klären | Art. 50 Abs. 2; Art. 111 Abs. 4; Kodex Art. 50 | Leitung IT | sofort |
| B3 | Chatbot auf freigegebene Wissensbasis begrenzen: keine Zusagen zu Preisen, Erstattungen, Stornierungen | Vertrags- und Deliktsrecht (Moffatt v. Air Canada, 2024 BCCRT 149) | Leitung Kundenservice | 31.01.2027 |
| B4 | Chatbot im KI-Register mit Rolle Anbieter eintragen | Art. 3 Nr. 3 | KI-Verantwortliche | sofort |
| B5 | Kundenservice zu Grenzen des Chatbots und zum Meldeweg für falsche Antworten schulen | Art. 4 | Leitung Kundenservice | 28.02.2027 |

**Quiz:**

<details>
<summary>Welche Maßnahme kommt in Fall B zuerst? A) Zertifizierung nach ISO/IEC 42001 · B) Grundrechte-Folgenabschätzung · C) KI-Hinweis beim Start des Chats</summary>

**C)** Der Hinweis ist seit 02.08.2026 Pflicht des Anbieters ([Art. 50 Abs. 1](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-50)). ISO 42001 ist freiwillig, eine Grundrechte-Folgenabschätzung gilt nur für bestimmte Betreiber von Hochrisiko-KI (Lab 4.3).

</details>

## Fall C: Texte und Bilder mit Copilot im Marketing

Fallblatt: [`fallblatt-c-gpai.md`](../project/fallblatt-c-gpai.md)

| | |
| --- | --- |
| Ausgangslage | Das Marketing schreibt Texte und erstellt Bilder mit Microsoft 365 Copilot oder ChatGPT für Website, Social Media und Pressemitteilungen. |
| Rolle | Betreiber eines GPAI-Systems ([Art. 3 Nr. 4, 66](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-3)) |
| Einstufung | Offenlegung bei Deepfakes (Bild, Ton, Video) und bei veröffentlichten KI-Texten, die über Themen von öffentlichem Interesse informieren sollen, ohne menschliche Prüfung und redaktionelle Verantwortung ([Art. 50 Abs. 4](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-50)); normale Werbetexte fallen in der Regel nicht darunter |
| Fristen | Art. 50 gilt seit 02.08.2026; Art. 4 seit 02.02.2025 |
| Vorbild | Kodex Art. 50 (freiwillig, 10.06.2026): wie Kennzeichnung praktisch aussieht |

| Nr. | Maßnahme | Fundstelle | verantwortlich | Frist |
| --- | --- | --- | --- | --- |
| C1 | KI-Bilder, -Töne und -Videos, die echt wirken (Deepfakes), kennzeichnen | Art. 50 Abs. 4 UAbs. 1; Art. 3 Nr. 60 | Leitung Marketing | sofort |
| C2 | KI-Texte zu Themen von öffentlichem Interesse redaktionell prüfen und verantworten, sonst kennzeichnen | Art. 50 Abs. 4 UAbs. 2 | Leitung Marketing | sofort |
| C3 | Datenklassen je Werkzeug in der KI-Richtlinie festlegen; keine Kundenlisten in ChatGPT | DSGVO; KI-Richtlinie | KI-Verantwortliche | 31.01.2027 |
| C4 | Marketing-Team zu Kennzeichnung und Datenklassen schulen | Art. 4 | KI-Verantwortliche | 28.02.2027 |
| C5 | Kennzeichnung am freiwilligen Kodex Art. 50 ausrichten | Kodex Art. 50 (10.06.2026; Stand: 01.12.2026) | Leitung Marketing | 31.03.2027 |

**Quiz:**

<details>
<summary>Welche Maßnahme kommt in Fall C zuerst? A) Regel zu Deepfakes und Freigabe in die Richtlinie · B) jeden Werbetext als KI-Text kennzeichnen · C) Copilot im Marketing komplett sperren</summary>

**A)** Art. 50 Abs. 4 verlangt Offenlegung bei Deepfakes und bei Texten von öffentlichem Interesse ohne redaktionelle Verantwortung; normale Werbetexte fallen in der Regel nicht darunter (**Einordnung des Kurses**).

</details>

## Übung: Phase 1 für das eigene Unternehmen

**Datei:** [`ai-act-checkliste.xlsx`](../project/ai-act-checkliste.xlsx), Blatt „Phase 1 – sofort“ · **Ergebnis:** eigener Phase-1-Plan

Das Blatt enthält die Sofort-Maßnahmen mit Fundstelle (verbotene Praktiken ausschließen, KI-Register vervollständigen, Maßnahmen nach Art. 4 dokumentieren, KI-Richtlinie abstimmen, Transparenz bei eigenen Chatbots) und darunter die Maßnahmen der drei Fälle mit Kennung A, B, C.

1. Öffne `ai-act-checkliste.xlsx`, Blatt „Phase 1 – sofort“.
2. Wähle je Maßnahme in „trifft zu?“ ja oder nein für das eigene Unternehmen.
3. Trage für jede zutreffende Maßnahme die verantwortliche Rolle ein und setze ein Zieldatum.
4. Speichere die Datei als `ai-act-plan-<unternehmen>.xlsx`.

| Typischer Fehler | Lösung |
| --- | --- |
| alle Fall-Maßnahmen auf „ja“ gesetzt | nur Fälle übernehmen, die im eigenen Register vorkommen (Personal-Nutzung, eigener Chatbot, Marketing mit KI) |
| Zieldatum fehlt bei Sofort-Maßnahmen | Phase 1 heißt: Datum in den nächsten Wochen |
| Personenname statt Rolle | Rolle eintragen, Namen stehen im Organigramm |

## Musterergebnis

<details>
<summary>Musterergebnis anzeigen</summary>

Vollständig in [`nordwind-massnahmenplan.xlsx`](../project/nordwind-massnahmenplan.xlsx). Für Nordwind treffen alle drei Fälle zu; die erste Maßnahme je Fall ist die dringendste. Auszug:

| Nr. | Maßnahme | verantwortlich (Rolle) | Frist | Status |
| --- | --- | --- | --- | --- |
| A1 | Bewerbungen nicht mehr mit Copilot bewerten oder ranken; Regel in die KI-Richtlinie | Personalleitung | sofort | offen |
| A2 | Anforderungen nach Art. 13 Abs. 3 und Kaufnachweise in die Ausschreibung; Rückfrage an den Bieter | Einkauf | 31.01.2027 | in Arbeit |
| B1 | Hinweis „Hier antwortet ein KI-System“ zu Beginn jeder Unterhaltung | Leitung Kundenservice | sofort | offen |
| B2 | Maschinenlesbare Kennzeichnung der Chatbot-Texte mit dem Entwicklungsteam klären | Leitung IT | sofort | offen |
| B3 | Chatbot auf freigegebene Wissensbasis begrenzen: keine Zusagen zu Preisen, Erstattungen, Stornierungen | Leitung Kundenservice | 31.01.2027 | offen |
| C1 | KI-Bilder, -Töne und -Videos, die echt wirken (Deepfakes), kennzeichnen | Leitung Marketing | sofort | offen |
| C2 | KI-Texte zu Themen von öffentlichem Interesse redaktionell prüfen und verantworten, sonst kennzeichnen | Leitung Marketing | sofort | offen |
| C3 | Datenklassen je Werkzeug in der KI-Richtlinie festlegen; keine Kundenlisten in ChatGPT | KI-Verantwortliche | 31.01.2027 | in Arbeit |

</details>

## Fazit

- Zuerst kommt, was heute gilt und heute passiert; danach, was ein künftiges System betrifft.
- Jede Maßnahme hat Fundstelle, verantwortliche Rolle und Frist.
- Der eigene Phase-1-Plan entsteht aus der Checkliste plus den Fällen, die im eigenen Register vorkommen.
