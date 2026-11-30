# Lab 1.3: AI Act, DSGVO, NIS2 und Produkthaftung

**Quiz:**

<details>
<summary>Ein Website-Chatbot verarbeitet Kundendaten. Welches Gesetz greift dafür schon seit Jahren? A) die DSGVO · B) erst der AI Act ab 2027 · C) keines, solange der Chatbot nur Fragen beantwortet</summary>

**A)** Die DSGVO gilt für jede Verarbeitung personenbezogener Daten, auch durch KI. Der AI Act berührt sie nicht ([Art. 2 Abs. 7](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-2)). Clearview AI erhielt 30,5 Mio. € Bußgeld allein nach der DSGVO.

</details>

<details>
<summary>Eine fehlerhafte Software verletzt einen Menschen. Wer haftet nach dem neuen Produkthaftungsgesetz? A) niemand, Software ist kein Produkt · B) nur das Unternehmen, das die Software einsetzt · C) der Hersteller, gegenüber der verletzten Person</summary>

**C)** Software ist ein Produkt ([§ 2 Abs. 1 Nr. 3 ProdHaftG n. F.](../00-wortlaute.md#prodhaftg)), der Hersteller haftet für Körper- und Gesundheitsschäden natürlicher Personen (§ 1 Abs. 1), für Produkte, die ab 09.12.2026 in Verkehr gebracht oder in Betrieb genommen werden (§ 23).

</details>

- Der AI Act kommt zu bestehenden Gesetzen hinzu, er ersetzt keines. Für KI gelten heute schon DSGVO, NIS2 und das Haftungsrecht.
- Viele Pflichten lassen sich deshalb an vorhandene Strukturen anhängen: Datenschutzmanagement, Informationssicherheit, Einkauf.

## Begriffe

| Begriff | Bedeutung | Fundstelle |
| --- | --- | --- |
| DSGVO | Datenschutz-Grundverordnung: regelt jede Verarbeitung personenbezogener Daten | VO (EU) 2016/679 |
| NIS2 | EU-Richtlinie zur Cybersicherheit wichtiger und besonders wichtiger Einrichtungen; in Deutschland umgesetzt durch das NIS2UmsuCG | RL (EU) 2022/2555; BGBl. 2025 I Nr. 301 |
| ISMS | Informationssicherheits-Managementsystem: feste Regeln und Abläufe, mit denen ein Unternehmen Risiken für seine IT steuert | – |
| Produkthaftung | Haftung des Herstellers für Schäden durch ein fehlerhaftes Produkt, ohne dass ihm ein Verschulden nachgewiesen werden muss | ProdHaftG |
| Datenschutz-Folgenabschätzung | Prüfung der Risiken einer Datenverarbeitung vor ihrem Beginn, wenn ein hohes Risiko für Betroffene droht | Art. 35 DSGVO |

## Vier Gesetze für den Einsatz von KI

| Gesetz | schützt | was es für den Einsatz von KI heißt | Behörde |
| --- | --- | --- | --- |
| KI-VO | Gesundheit, Sicherheit, Grundrechte | Einsatz je nach Risikostufe, Pflichten des Betreibers (Modul 2–5) | Bundesnetzagentur |
| DSGVO | personenbezogene Daten | Rechtsgrundlage für jede Verarbeitung; Recht, keiner ausschließlich automatisierten Entscheidung mit rechtlicher Wirkung unterworfen zu werden (Art. 22); Datenschutz-Folgenabschätzung (Art. 35); Meldung einer Datenpanne binnen 72 Stunden (Art. 33) | Datenschutzaufsicht |
| NIS2 / NIS2UmsuCG (in Kraft 06.12.2025) | Netz- und Informationssicherheit | fällt das Unternehmen nach Sektor und Größe darunter, gehören KI-Dienste in sein Risiko- und Vorfallmanagement (ISMS) | BSI |
| Produkthaftung (RL (EU) 2024/2853, ProdHaftG n. F.) | Leben, Gesundheit, privates Eigentum und private Daten natürlicher Personen | Software ist ein Produkt; der Hersteller haftet für Schäden durch Fehler | Gerichte |

Verhältnis AI Act und DSGVO: Der AI Act „berührt nicht“ die DSGVO; Ausnahmen regeln nur Art. 4a (Daten zur Erkennung und Korrektur von Verzerrungen) und Art. 59 (KI-Reallabore) ([Art. 2 Abs. 7](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-2)). Wer ein KI-System mit Personendaten betreibt, braucht also beides: Einstufung nach AI Act und Rechtsgrundlage nach DSGVO.

## Neues Produkthaftungsgesetz: Software ist ein Produkt

Das Gesetz zur Modernisierung des Produkthaftungsrechts vom 22.10.2026 (BGBl. 2026 I Nr. 321, verkündet 27.10.2026) setzt die Richtlinie (EU) 2024/2853 um. Wortlaut: [00-wortlaute.md](../00-wortlaute.md#prodhaftg), Quelle: [recht.bund.de](https://www.recht.bund.de/bgbl/1/2026/321/VO.html).

| Regel | Inhalt | Fundstelle |
| --- | --- | --- |
| Software ist ein Produkt | „Software mit Ausnahme von freier und Open-Source-Software, die außerhalb einer Geschäftstätigkeit entwickelt oder bereitgestellt wird“ | § 2 Abs. 1 Nr. 3 ProdHaftG n. F. |
| Wer haftet | der Hersteller; als Hersteller gilt auch, wer seinen Namen oder seine Marke auf dem Produkt anbringt | § 1 Abs. 1, § 3 |
| Welche Schäden | nur Schäden einer **natürlichen Person**: Körper oder Gesundheit (auch medizinisch anerkannte psychische Beeinträchtigungen), Tod; beschädigte Sachen, außer das Produkt selbst und ausschließlich beruflich genutzte Sachen; vernichtete oder beschädigte Daten, die nicht beruflich genutzt werden | § 1 Abs. 1 Nr. 1–3 |
| Ab wann | für Produkte, die ab 09.12.2026 in Verkehr gebracht oder in Betrieb genommen werden; für Produkte bis einschließlich 08.12.2026 gilt das alte ProdHaftG weiter | § 23 |
| Beweismittel | das Gericht kann auf Antrag anordnen, dass der Beklagte relevante Beweismittel offenlegt | § 19 Abs. 1 |
| Beweiserleichterung | Fehler oder Ursächlichkeit werden angenommen, wenn der Nachweis „insbesondere aufgrund der technischen oder wissenschaftlichen Komplexität übermäßig schwierig“ ist und der Kläger sie wahrscheinlich macht | § 20 Abs. 3 |

Schäden zwischen Unternehmen und reine Vermögensschäden (z. B. ein entgangenes Geschäft) fallen nicht darunter. Sie laufen weiter über Vertrag und Delikt (Lab 5.2).

## Weitere Rechtsakte am Rand

| Rechtsakt | Bedeutung für KI | Stand |
| --- | --- | --- |
| Produktsicherheitsverordnung (EU) 2023/988 | allgemeine Sicherheitsanforderungen an Verbraucherprodukte, auch mit Software | gilt |
| Maschinenverordnung (EU) 2023/1230 | Sicherheitsanforderungen an Maschinen, auch mit KI-Steuerung | gilt ab 20.01.2027 |
| KI-Haftungsrichtlinie (Vorschlag) | sollte Klagen wegen KI-Schäden erleichtern; die Kommission hat den Vorschlag zurückgenommen | ABl. C/2025/5423 vom 06.10.2025 |

## Praxisfall Clearview AI

Clearview AI baute eine Gesichtsdatenbank aus Milliarden Fotos aus dem Internet. Die niederländische Datenschutzbehörde AP verhängte dafür 30,5 Mio. € nach der **DSGVO** (veröffentlicht 03.09.2024); Clearview legte keinen Einspruch ein. Für KI gilt das Datenschutzrecht längst. Dieselbe Praxis ist heute zusätzlich nach dem AI Act verboten (Lab 2.1).

_Quelle: [EDPB, Meldung der AP](https://www.edpb.europa.eu/news/national-news/2024/dutch-supervisory-authority-imposes-fine-clearview-because-illegal-data_pl), 03.09.2024._

## Praxisfall Nordwind: Unfall oder falsche Auskunft

Nordwind ist fiktiv; die Einordnung ist die des Kurses, keine Rechtsberatung.

| Ereignis | Produkthaftung? | Begründung |
| --- | --- | --- |
| Die nachgerüstete Müdigkeits-App warnt nicht, ein Lkw verursacht einen Unfall mit Verletzten | ja, wenn die App ab 09.12.2026 in Verkehr gebracht wurde: Der Hersteller der App haftet gegenüber den Verletzten | Software ist Produkt, Körperschaden einer natürlichen Person (§ 1 Abs. 1 Nr. 1, § 2 Abs. 1 Nr. 3) |
| Der Chatbot nennt einem Geschäftskunden eine falsche Lieferfrist, der Kunde verliert einen Auftrag | nein | Schaden eines Unternehmens, reiner Vermögensschaden; Vertrag und Delikt (Lab 5.2) |

## Fazit

- Der AI Act ergänzt DSGVO, NIS2 und Haftungsrecht; keines davon fällt weg.
- Datenschutz greift bei KI schon heute, wie der Fall Clearview zeigt.
- Ab 09.12.2026 ist Software ein Produkt: Hersteller haften für Personenschäden, nicht für Schäden zwischen Unternehmen.
- Vorhandene Rollen für Datenschutz und Informationssicherheit sind die ersten Ansprechpartner für KI.
