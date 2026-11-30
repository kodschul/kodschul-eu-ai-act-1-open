# Lab 2.1: Die vier Risikostufen

**Quiz:**

<details>
<summary>Eine Software wertet im Callcenter die Stimme der Beschäftigten aus, um ihre Stimmung zu bewerten. Was gilt? A) erlaubt, wenn die Beschäftigten einwilligen · B) Hochrisiko, erlaubt mit Dokumentation · C) verboten</summary>

**C)** Emotionserkennung am Arbeitsplatz ist verboten, außer aus medizinischen oder Sicherheitsgründen ([Art. 5 Abs. 1 lit. f](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-5)), seit 02.02.2025. Eine Einwilligung ist keine Ausnahme.

</details>

<details>
<summary>Ein Chatbot beantwortet auf der Website Fragen der Kundschaft. Was verlangt der AI Act? A) nichts, Chatbots sind minimales Risiko · B) den Hinweis, dass die Kundschaft mit einer KI schreibt · C) eine Zulassung durch die Bundesnetzagentur</summary>

**B)** Der Anbieter muss das System so gestalten, dass Menschen erfahren, dass sie mit einem KI-System interagieren, außer es ist offensichtlich ([Art. 50 Abs. 1](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-50)).

</details>

<details>
<summary>Ein Spamfilter sortiert E-Mails. Welche Pflichten hat das Unternehmen, das ihn einsetzt? A) nur KI-Kompetenz des Personals · B) alle Pflichten für Hochrisiko-KI · C) jede gefilterte Mail als KI-Ergebnis kennzeichnen</summary>

**A)** Minimales Risiko: keine besonderen Pflichten außer Maßnahmen zur KI-Kompetenz ([Art. 4](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-4), Modul 5).

</details>

- Der AI Act ordnet KI nicht nach Technik, sondern nach dem Risiko des Einsatzes: Dieselbe Software kann je nach Zweck minimal, hochriskant oder verboten sein.
- Vier Stufen: verboten (Art. 5), hohes Risiko (Art. 6), Transparenzpflichten (Art. 50), minimales Risiko. Stand: 01.12.2026, Fassung des Digital Omnibus.

## Begriffe

| Begriff | Bedeutung | Fundstelle |
| --- | --- | --- |
| Verbotene Praktik | Einsatz von KI, der in der EU gar nicht erlaubt ist, auch nicht mit Dokumentation | [Art. 5](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-5) |
| Hochrisiko-KI-System | KI mit großem Einfluss auf Sicherheit oder Grundrechte; erlaubt, aber mit Anforderungen an Anbieter und Pflichten für Betreiber | [Art. 6](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-6) |
| Biometrische Daten | Daten zu körperlichen oder verhaltenstypischen Merkmalen eines Menschen, z. B. Gesichtsbild, Stimme, Fingerabdruck | [Art. 3 Nr. 34](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-3) |
| Emotionserkennungssystem | KI, die aus biometrischen Daten auf Gefühle oder Absichten eines Menschen schließt | [Art. 3 Nr. 39](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-3) |
| Deepfake | KI-erzeugtes oder -verändertes Bild, Ton oder Video, das echten Personen, Orten oder Ereignissen ähnelt und echt wirkt | [Art. 3 Nr. 60](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-3) |
| Transparenzpflicht | Pflicht, offenzulegen, dass KI im Spiel ist: im Gespräch, im Inhalt oder bei der Auswertung von Menschen | [Art. 50](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-50) |

## Vier Risikostufen der KI-Verordnung

<img src="https://raw.githubusercontent.com/kodschul/kodschul-eu-ai-act-1-open/df777794a15e7596e9c4e0489f28a8a62651656b/assets/images/m02/risikopyramide.png" alt="Die vier Risikostufen als Pyramide mit Fundstelle und je einem Nordwind-Beispiel" width="720" />

_Quelle: eigene Darstellung nach Art. 4, 5, 6, 50 KI-VO, 01.12.2026; Nordwind Logistik GmbH ist fiktiv._

| Stufe | Was gilt | Fundstelle | Beispiel |
| --- | --- | --- | --- |
| Unannehmbares Risiko | verboten | Art. 5 Abs. 1 | Stimmungsanalyse der Beschäftigten im Callcenter |
| Hohes Risiko | erlaubt; Anforderungen an den Anbieter, Pflichten für den Betreiber | Art. 6 mit Anhang I und III | Bewerber-Score mit Rangliste |
| Transparenz | erlaubt; KI offenlegen oder kennzeichnen | Art. 50 | Chatbot, Deepfake |
| Minimales Risiko | erlaubt; nur KI-Kompetenz | Art. 4 | Spamfilter, Tourenoptimierung |

Die Stufen schließen sich nicht aus: Ein Hochrisiko-System kann zusätzlich Transparenzpflichten haben ([Art. 50 Abs. 6](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-50)).

## Verbotene Praktiken nach Art. 5

Verboten ist jeweils das Inverkehrbringen, die Inbetriebnahme oder die Verwendung, also auch der bloße Einsatz durch einen Betreiber.

| Buchstabe | Verboten (Kurzfassung) | gilt ab |
| --- | --- | --- |
| lit. a | unterschwellige, manipulative oder täuschende Techniken, die Entscheidungen verzerren und erheblich schaden | 02.02.2025 |
| lit. b | Ausnutzen von Schwächen wegen Alter, Behinderung oder sozialer oder wirtschaftlicher Lage | 02.02.2025 |
| lit. ba | realistische Bilder, Videos oder Töne mit intimen Körperteilen oder sexuellen Handlungen einer bestimmbaren Person ohne ihre ausdrückliche Zustimmung erzeugen | 02.12.2026 |
| lit. bb | Darstellungen sexuellen Kindesmissbrauchs erzeugen (Material im Sinne der Richtlinie 2011/93/EU) | 02.12.2026 |
| lit. c | Social Scoring: Menschen nach sozialem Verhalten oder Persönlichkeit bewerten und dadurch ungerechtfertigt benachteiligen | 02.02.2025 |
| lit. d | Vorhersage von Straftaten allein auf Grundlage von Profiling oder Persönlichkeitsmerkmalen | 02.02.2025 |
| lit. e | Gesichtsdatenbanken durch ungezieltes Auslesen von Gesichtsbildern aus dem Internet oder von Überwachungsaufnahmen | 02.02.2025 |
| lit. f | Emotionserkennung am Arbeitsplatz und in Bildungseinrichtungen, außer aus medizinischen oder Sicherheitsgründen | 02.02.2025 |
| lit. g | biometrische Kategorisierung nach Rasse, politischer Einstellung, Gewerkschaft, Religion, Sexualleben | 02.02.2025 |
| lit. h | biometrische Echtzeit-Fernidentifizierung im öffentlichen Raum zur Strafverfolgung, mit engen Ausnahmen | 02.02.2025 |

_Fundstelle: [Art. 5 Abs. 1](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-5); Geltung [Art. 113 Abs. 3 lit. a](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-113). Volltext: [Wortlaut Art. 5](../00-wortlaute.md#art-5)._

Wortlaut lit. f: „das Inverkehrbringen, die Inbetriebnahme für diesen spezifischen Zweck oder die Verwendung von KI-Systemen zur Ableitung von Emotionen einer natürlichen Person am Arbeitsplatz und in Bildungseinrichtungen, es sei denn, die Verwendung des KI-Systems soll aus medizinischen Gründen oder Sicherheitsgründen eingeführt oder auf den Markt gebracht werden“.

### Neue Verbote lit. ba und bb durch den Digital Omnibus

Der Omnibus hat zwei Verbote eingefügt, die ab 02.12.2026 gelten. Für Anbieter greifen sie, wenn die Erzeugung der Zweck des Systems ist oder ohne wirksame Schutzvorkehrungen absehbar und reproduzierbar möglich ist ([Art. 5 Abs. 1a lit. a](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-5)). Für Betreiber gilt:

> „Die Verwendung eines KI-Systems, mit dem Material oder Darbietungen im Sinne von Absatz 1 Unterabsatz 1 Buchstaben ba und bb erzeugt oder manipuliert werden, ist nur verboten, wenn der Betreiber das System zum Zwecke der Erzeugung oder der Manipulation solchen Materials oder solcher Darbietungen verwendet.“ ([Art. 5 Abs. 1a lit. b](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-5))

Für ein Unternehmen mit Bildgeneratoren heißt das: diese Nutzung in der KI-Richtlinie ausdrücklich ausschließen (Lab 6.1).

## Hochrisiko-KI auf zwei Wegen

| Weg | Was erfasst ist | Fundstelle |
| --- | --- | --- |
| Anhang I | KI als Sicherheitsbauteil eines Produkts, das schon heute eine EU-Prüfung durch Dritte braucht (z. B. Maschinen, Aufzüge, Medizinprodukte, Spielzeug), oder KI, die selbst ein solches Produkt ist | [Art. 6 Abs. 1](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-6) |
| Anhang III | KI in sensiblen Einsatzbereichen wie Personal, Bildung, Kreditwürdigkeit, Biometrie | [Art. 6 Abs. 2](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-6), [Anhang III](https://ai-act-service-desk.ec.europa.eu/de/ai-act/annex-3) |

Der Omnibus stellt klar: KI, die ausschließlich für nicht sicherheitsrelevante Aspekte wie Nutzerunterstützung, Leistungsoptimierung oder Benutzerfreundlichkeit eingesetzt wird, gilt nicht als Sicherheitsbauteil ([Art. 6 Abs. 1a](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-6), NEU). Anhang III und die Ausnahmen davon: Lab 2.3.

## Transparenzpflichten nach Art. 50

| Absatz | Wer | Pflicht |
| --- | --- | --- |
| Abs. 1 | Anbieter | KI, die direkt mit Menschen interagiert, so gestalten, dass sie erfahren, dass sie mit einer KI sprechen (außer es ist offensichtlich) |
| Abs. 2 | Anbieter | erzeugte Audio-, Bild-, Video- und Textinhalte maschinenlesbar als künstlich erzeugt kennzeichnen |
| Abs. 3 | Betreiber | Betroffene informieren, wenn Emotionserkennung oder biometrische Kategorisierung eingesetzt wird |
| Abs. 4 UAbs. 1 | Betreiber | Deepfakes (Bild, Ton, Video) als künstlich erzeugt oder verändert offenlegen |
| Abs. 4 UAbs. 2 | Betreiber | KI-Texte offenlegen, die veröffentlicht werden, um die Öffentlichkeit über Angelegenheiten von öffentlichem Interesse zu informieren |

Die Textpflicht nach Abs. 4 entfällt, „wenn die durch KI erzeugten Inhalte einem Verfahren der menschlichen Überprüfung oder redaktionellen Kontrolle unterzogen wurden und wenn eine natürliche oder juristische Person die redaktionelle Verantwortung für die Veröffentlichung der Inhalte trägt“ ([Art. 50 Abs. 4](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-50)). Normale Werbetexte informieren in der Regel nicht über Angelegenheiten von öffentlichem Interesse (Einordnung des Kurses).

Die Hinweise kommen spätestens bei der ersten Interaktion oder Aussetzung, klar und eindeutig ([Art. 50 Abs. 5](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-50)). Wie Kennzeichnung praktisch aussieht, zeigt der freiwillige Verhaltenskodex zur Kennzeichnung KI-generierter Inhalte (veröffentlicht 10.06.2026). Art. 50 gilt seit 02.08.2026; Stichtage im Detail: Modul 3.

## Minimales Risiko

- Alles, was weder verboten noch hochriskant noch transparenzpflichtig ist: Spamfilter, Übersetzung, Tourenplanung, Rechtschreibprüfung.
- Einzige Pflicht: Maßnahmen zur KI-Kompetenz des Personals ([Art. 4](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-4), Modul 5).
- Anbieter von KI-Modellen mit allgemeinem Verwendungszweck (z. B. die Hersteller von GPT oder Claude) haben eigene Pflichten (Art. 51–55). Unternehmen, die Werkzeuge auf diesen Modellen nur nutzen, treffen sie nicht.

## Praxisfall Clearview AI

Clearview AI baute eine Gesichtsdatenbank aus Milliarden Fotos aus dem Internet; die niederländische Datenschutzbehörde verhängte dafür 30,5 Mio. € nach der DSGVO (Lab 1.3). Genau dieses ungezielte Auslesen von Gesichtsbildern ist heute zusätzlich nach [Art. 5 Abs. 1 lit. e](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-5) verboten.

_Quelle: [EDPB, Meldung der AP](https://www.edpb.europa.eu/news/national-news/2024/dutch-supervisory-authority-imposes-fine-clearview-because-illegal-data_pl), 03.09.2024._

## Praxisfall Stimmungsanalyse im Callcenter

Die Leitlinien der Kommission zu verbotenen Praktiken (C(2025) 884, 04.02.2025) nennen als Beispiel für lit. f ein Callcenter, das mit Stimmerkennung die Emotionen seiner Beschäftigten verfolgt.

Nordwind (fiktiv) liegt ein Angebot für ein Zusatzmodul der Telefonanlage vor (Fall 6): Es soll die Stimmung der Beschäftigten anhand von Stimmmerkmalen auswerten, um sie zu bewerten.

| Frage | Antwort | Fundstelle |
| --- | --- | --- |
| Emotionserkennung? | ja: Stimme ist ein biometrisches Merkmal, das System leitet Gefühle ab | Art. 3 Nr. 34, 39 |
| Am Arbeitsplatz? | ja, Beschäftigte werden ausgewertet | Art. 5 Abs. 1 lit. f |
| Medizinische oder Sicherheitsgründe? | nein, Zweck ist die Bewertung | Art. 5 Abs. 1 lit. f |
| Ergebnis | verboten seit 02.02.2025; nicht einführen | Art. 113 Abs. 3 lit. a |

Dieselbe Technik bei der **Kundschaft** ist nicht verboten, aber Hochrisiko ([Anhang III Nr. 1 lit. c](https://ai-act-service-desk.ec.europa.eu/de/ai-act/annex-3)), und die Betroffenen sind zu informieren ([Art. 50 Abs. 3](https://ai-act-service-desk.ec.europa.eu/de/ai-act/article-50)).

_Quelle: [Leitlinien der Kommission zu verbotenen Praktiken](https://digital-strategy.ec.europa.eu/de/library/commission-publishes-guidelines-prohibited-artificial-intelligence-ai-practices-defined-ai-act), C(2025) 884, 04.02.2025; Nordwind ist ein fiktives Beispiel, die Einstufung ist eine Einordnung des Kurses._

## Fazit

- Die Risikostufe hängt am Einsatzzweck, nicht an der Technik.
- Verbote gelten auch für Betreiber: Wer ein verbotenes System nur verwendet, verstößt selbst gegen Art. 5.
- Transparenzpflichten treffen Anbieter (Chatbot-Hinweis, Kennzeichnung) und Betreiber (Deepfakes, Texte von öffentlichem Interesse, Emotionserkennung).
- Für die meisten Büro-Werkzeuge bleibt es beim minimalen Risiko und der KI-Kompetenz.
