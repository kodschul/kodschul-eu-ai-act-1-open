# Lab 1.2: Rollen: Anbieter, Betreiber, Aufsicht

**Quiz:**

<details>
<summary>Ein Unternehmen kauft eine Software für Bewerbungen und setzt sie unverändert ein. Welche Rolle hat es? A) Anbieter · B) Händler · C) Betreiber</summary>

**C)** Wer ein KI-System „in eigener Verantwortung verwendet“, ist Betreiber ([Art. 3 Nr. 4](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-3)). Anbieter ist der Hersteller, der es unter eigenem Namen auf den Markt bringt (Art. 3 Nr. 3).

</details>

<details>
<summary>Ein zugekauftes Hochrisiko-System läuft künftig unter dem eigenen Logo. Was ändert sich? A) Das Unternehmen gilt selbst als Anbieter · B) Nichts, solange der Hersteller es weiter pflegt · C) Der Hersteller wird dadurch zum Betreiber</summary>

**A)** Wer ein bereits in Verkehr gebrachtes Hochrisiko-System mit seinem Namen oder seiner Marke versieht, gilt als Anbieter ([Art. 25 Abs. 1 lit. a](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-25)); Verträge können die Pflichten anders aufteilen.

</details>

<details>
<summary>Die Personalabteilung lässt ein Chat-Werkzeug Lebensläufe bewerten und eine Rangliste erstellen. Was kann daraus folgen? A) Nichts, das Werkzeug ist gekauft und unverändert · B) Das Unternehmen kann selbst Anbieter werden · C) Nur der Hersteller des Werkzeugs muss handeln</summary>

**B)** Wer die Zweckbestimmung eines Systems, ausdrücklich auch eines KI-Systems mit allgemeinem Verwendungszweck, so verändert, dass es hochriskant wird, gilt als Anbieter (Art. 25 Abs. 1 lit. c). Ob schon die bloße Nutzung genügt, ist **offen**.

</details>

- Pflichten hängen an der Rolle: Wer entwickelt und unter eigenem Namen vertreibt, ist Anbieter; wer einsetzt, ist Betreiber.
- Die meisten Unternehmen sind Betreiber. Zum Anbieter werden sie durch Eigenbau unter eigenem Namen oder durch die Fälle des Art. 25 Abs. 1.

## Begriffe

| Begriff | Bedeutung | Fundstelle |
| --- | --- | --- |
| Anbieter | entwickelt ein KI-System oder lässt es entwickeln und bringt es unter eigenem Namen oder eigener Marke in Verkehr oder in Betrieb, entgeltlich oder unentgeltlich | [Art. 3 Nr. 3](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-3) |
| Betreiber | verwendet ein KI-System in eigener Verantwortung, außer rein privat; die Kursbeschreibung nennt ihn „Verwender“ | Art. 3 Nr. 4 |
| Einführer | in der EU ansässig, bringt ein KI-System mit dem Namen eines Herstellers aus einem Drittland in Verkehr | Art. 3 Nr. 6 |
| Händler | stellt ein KI-System in der Lieferkette auf dem EU-Markt bereit, ohne Anbieter oder Einführer zu sein | Art. 3 Nr. 7 |
| GPAI-Modell | „general purpose AI“: KI-Modell, das sehr viele Aufgaben erfüllen kann und in andere Systeme eingebaut wird, z. B. GPT oder Claude | Art. 3 Nr. 63 |
| GPAI-System | KI-System, das auf einem GPAI-Modell beruht und vielen Zwecken dient, z. B. ChatGPT oder Copilot Chat | Art. 3 Nr. 66 |
| Zweckbestimmung | die Verwendung, für die der Anbieter ein KI-System vorsieht, laut Betriebsanleitung, Werbung und Unterlagen | Art. 3 Nr. 12 |
| Marktüberwachungsbehörde | Behörde, die prüft, ob KI auf dem nationalen Markt den Regeln entspricht; in Deutschland die Bundesnetzagentur | Art. 3 Nr. 26; KI-MIG |

## Wertschöpfungskette: wer welche Rolle hat

<img src="https://raw.githubusercontent.com/kodschul/kodschul-eu-ai-act-1-open/df777794a15e7596e9c4e0489f28a8a62651656b/assets/images/m01/rollen-anbieter-betreiber.png" alt="Rollen entlang der Kette: Anbieter, Einführer und Händler, Betreiber, betroffene Personen; Pfeil nach Art. 25: Betreiber wird Anbieter" width="720" />

_Quelle: eigene Darstellung nach Art. 3 Nr. 3, 4, 6, 7 und Art. 25 KI-VO, 01.12.2026._

Ein Unternehmen kann mehrere Rollen zugleich haben: Betreiber von Copilot und Anbieter des eigenen Website-Chatbots.

## GPAI: Modell, System, Betreiber

<img src="https://raw.githubusercontent.com/kodschul/kodschul-eu-ai-act-1-open/df777794a15e7596e9c4e0489f28a8a62651656b/assets/images/m01/gpai-modell-system-betreiber.png" alt="Kette: GPAI-Modell wie GPT oder Claude, darauf ein GPAI-System wie ChatGPT oder Copilot Chat, genutzt vom Betreiber Nordwind" width="720" />

_Quelle: eigene Darstellung nach Art. 3 Nr. 63, 66 KI-VO, 01.12.2026._

| Ebene | Beispiel | Wer ist verantwortlich |
| --- | --- | --- |
| GPAI-Modell | GPT, Claude | Modellanbieter (eigene Pflichten, Art. 51–55) |
| GPAI-System | ChatGPT, Copilot Chat | Anbieter des Systems |
| Einsatz im Unternehmen | Nordwind nutzt Copilot für Texte | Nordwind als Betreiber |

## Wann ein Betreiber zum Anbieter wird

[Art. 25 Abs. 1](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-25) nennt drei Fälle, in denen Händler, Einführer, Betreiber oder Dritte „als Anbieter eines Hochrisiko-KI-Systems“ gelten (Wortlaut: [00-wortlaute.md](../00-wortlaute.md#art-25)):

| Buchstabe | Fall | Beispiel |
| --- | --- | --- |
| lit. a | eigenen Namen oder eigene Marke auf ein bereits in Verkehr gebrachtes Hochrisiko-System setzen | zugekaufte Bewerbersoftware als „Nordwind Talent“ betreiben |
| lit. b | ein Hochrisiko-System wesentlich verändern, sodass es hochriskant bleibt | eigene Bewertungsregeln in das Bewerber-Scoring einbauen |
| lit. c | die Zweckbestimmung eines bisher nicht hochriskanten Systems, „einschließlich eines KI-Systems mit allgemeinem Verwendungszweck“, so verändern, dass es hochriskant wird | Personalabteilung lässt Copilot Lebensläufe bewerten und ranken |

Zu lit. c: Nach dem Wortlaut wird das Unternehmen damit Anbieter eines Hochrisiko-Systems (**Einordnung des Kurses**). Ob schon die bloße Nutzung eines Chat-Werkzeugs die Zweckbestimmung „verändert“, klären erst Leitlinien oder Gerichte: **offen**. Was „hochriskant“ genau heißt, zeigt Modul 2.

Für KI, die nicht hochriskant ist, gilt allein Art. 3 Nr. 3: Wer selbst baut und unter eigenem Namen betreibt, ist Anbieter.

## Praxisfall Nordwind-Chatbot in zwei Varianten

Nordwind (fiktiv) will einen Chatbot im Kundenservice:

| Variante | Rolle von Nordwind | Fundstelle |
| --- | --- | --- |
| (a) fertiges Produkt eines Herstellers, unverändert auf der Website eingebunden | Betreiber | Art. 3 Nr. 4 |
| (b) selbst auf einem Sprachmodell gebaut und unter dem Namen Nordwind betrieben | Anbieter, mit Pflichten aus Art. 50 Abs. 1 und 2 (Hinweis auf die KI-Interaktion, maschinenlesbare Kennzeichnung erzeugter Inhalte; erklärt in Lab 2.1) | Art. 3 Nr. 3 |

Nordwind betreibt Variante (b). Für den Chatbot gelten deshalb Anbieterpflichten, obwohl Nordwind keine Software verkauft.

## Übung: KI-Register mit Rollen

**Dateien:** [`ki-register-vorlage.xlsx`](../project/ki-register-vorlage.xlsx) · **Ergebnis:** eigenes KI-Register mit Werkzeugen, Rollen und Personal-Nutzungen

Das KI-Register ist die Liste aller KI-Werkzeuge im eigenen Haus. Es wächst im Kurs weiter: Einstufung in Lab 2.3, Frist in Modul 3.

1. Öffne `ki-register-vorlage.xlsx`, Blatt „Register“, und trage 3–5 KI-Werkzeuge des eigenen Unternehmens mit Zweck und Hersteller ein (Ideen: Werkzeuge aus der Vorstellungsrunde, Blatt „Typische Werkzeuge“).
2. Wähle je Zeile in der Spalte „Rolle“ Betreiber, Anbieter oder prüfen; die Prüffragen dazu stehen im Blatt „Rollen“.
3. Trage in „Begründung Rolle“ ein Stichwort ein, z. B. „zugekauft, unverändert“ oder „selbst gebaut, eigener Name“.
4. Setze „Entscheidet über Menschen?“ auf ja, wenn das Werkzeug bei Bewerbung, Leistung, Kündigung oder Kredit mitwirkt.
5. Speichere die Datei unter eigenem Namen, z. B. `ki-register-<unternehmen>.xlsx`.

Nur allgemeine Angaben eintragen (Werkzeugname, Zweck), keine vertraulichen Daten.

| Typischer Fehler | Lösung |
| --- | --- |
| Auswahlliste erscheint nicht | Zelle in der Spalte „Rolle“ anklicken, Pfeil rechts neben der Zelle nutzen; im Browser-Excel funktioniert die Auswahl ebenso |
| Copilot als „Anbieter“ eingetragen | Anbieter ist Microsoft; das eigene Unternehmen setzt es ein, also Betreiber |
| unsicher, ob ein Werkzeug KI ist | trotzdem eintragen; ob es ein KI-System ist, klärt Lab 2.2 |

## Musterergebnis

<details>
<summary>Musterergebnis anzeigen</summary>

Das ausgefüllte Register für Nordwind (fiktiv) steht in [`nordwind-ki-register.xlsx`](../project/nordwind-ki-register.xlsx). Die Spalten aus dieser Übung:

| Nr. | Werkzeug | Zweck | Hersteller | Rolle | Begründung Rolle | Entscheidet über Menschen? |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Microsoft 365 Copilot / ChatGPT | Texte, Zusammenfassungen, Bilder | Microsoft / OpenAI | Betreiber | zugekauft, unverändert genutzt | nein (ja, sobald HR Bewerbungen damit rankt) |
| 2 | Website-Chatbot | Kundenservice | Nordwind (Eigenbau auf einem Sprachmodell) | Anbieter | selbst gebaut, unter eigenem Namen | nein |
| 3 | ScoreHR 3 (geplant) | Bewerber-Score und Rangliste | Beispiel-HR Software GmbH (fiktiv) | Betreiber | zugekauft, Einsatz ab 2028 | ja |
| 4 | Tourenoptimierung | Routen nach Verkehr, Ladung, Lieferfenstern | Softwarehersteller (Zukauf) | Betreiber | zugekauft | nein |
| 5 | Müdigkeits-App im Lkw | warnt den Fahrer bei Müdigkeit | App-Hersteller (Zukauf) | Betreiber | nachgerüstet, unverändert | nein |
| 6 | Stimmungsanalyse Callcenter | wertet Stimmen der Beschäftigten aus | Callcenter-Softwarehersteller (Zusatzmodul) | Betreiber | zugekauft | ja |
| 7 | Zahlungsziel-Scoring | Zahlungsziel für Firmenkunden (GmbH, AG) | Softwarehersteller (Zukauf) | Betreiber | zugekauft | nein (bewertet Unternehmen, keine Menschen) |
| 8 | Excel-Makro Bestellungen | feste Bestellregeln | Nordwind (eigenes Makro) | prüfen | selbst gebaut; ob KI-System, klärt Lab 2.2, danach Rolle „entfällt“ | nein |

Personal-Nutzungen (Nr. 1 bei Ranking, Nr. 3, Nr. 6) werden in Lab 2.3 eingestuft; dort zeigt Nr. 7, wo die Grenze bei der Kreditwürdigkeit liegt.

</details>

## Aufsicht und Anlaufstellen

| Stelle | Zuständig für | Fundstelle |
| --- | --- | --- |
| Bundesnetzagentur | Marktüberwachung in Deutschland, auch die Pflichten der Betreiber (z. B. Art. 4, Art. 26, Art. 50 Abs. 4); für Art. 4 bestätigt in der FAQ der Kommission | KI-MIG; FAQ Art. 4, Stand 26.11.2026 |
| AI Office der Kommission | Anbieter von GPAI-Modellen und KI-Systeme, die ein Modellanbieter auf seinem eigenen Modell baut | Art. 88 Abs. 1; Art. 75 Abs. 1 lit. a i. d. F. Omnibus |
| BaFin | Sonderzuständigkeit für beaufsichtigte Finanzinstitute | KI-MIG (Stand: 01.12.2026, prüfen) |
| Datenschutzaufsicht | bleibt für die DSGVO zuständig, auch bei KI | Art. 2 Abs. 7 |

Anlaufstellen für Fragen:

- [KI-Service-Desk der Bundesnetzagentur](https://www.bundesnetzagentur.de/ki): deutsch, mit dem KI-Compliance-Kompass (Lab 2.3).
- [AI Act Service Desk der Kommission](https://ai-act-service-desk.ec.europa.eu/de): Artikeltexte auf Deutsch; der Compliance-Checker dort ist nur englisch und Beta (Stand: 01.12.2026).

## Fazit

- Rolle zuerst klären: Betreiber setzt ein, Anbieter entwickelt und vertreibt unter eigenem Namen.
- Eigenbau unter eigenem Namen und die drei Fälle des Art. 25 Abs. 1 machen Betreiber zu Anbietern.
- Bewerbungen mit einem Chat-Werkzeug bewerten und ranken ist der häufigste Weg in die Anbieterrolle (**offen**, Einordnung des Kurses).
- Die Bundesnetzagentur überwacht die Betreiberpflichten in Deutschland.
