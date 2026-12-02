# README – Automatisierte Angebotsanalyse mit n8n

## 1. Kurzbeschreibung

Im Rahmen dieser Praxisarbeit wurde ein automatisierter Workflow zur Verarbeitung und Analyse von Lieferantenangeboten entwickelt. Ziel ist es, den Einkauf bei der Erfassung, Auswertung und dem Vergleich eingehender Angebote zu unterstützen.

Der Workflow wurde mit **n8n** umgesetzt. Er kann Angebotsdokumente in verschiedenen Formaten (PDF, Word und Bilddateien) entgegennehmen, deren Inhalte auslesen und mithilfe eines KI-Agenten strukturierte Informationen extrahieren.

Die ermittelten Daten werden in einer Notion-Datenbank gespeichert und anschließend für einen Angebotsvergleich sowie eine Entscheidungsempfehlung weiterverarbeitet. Zusätzlich kann eine Excel-Datei zur weiteren Verwendung erstellt werden.

Ein ergänzendes Fehlerhandling informiert per E-Mail über nicht unterstützte Dateiformate und bestimmte Verarbeitungsfehler.

## 2. Ziel und Nutzen

Der Workflow soll den manuellen Aufwand bei der Bearbeitung von Lieferantenangeboten reduzieren und die Vergleichbarkeit verschiedener Angebote verbessern.

Mögliche Vorteile:

- **Zeitersparnis:** Informationen müssen nicht mehr vollständig manuell aus den Dokumenten übertragen werden.
- **Strukturierte Datenerfassung:** Relevante Angebotsinformationen werden einheitlich aufbereitet.
- **Bessere Vergleichbarkeit:** Leistungen, Mengen und Preise können übersichtlich gegenübergestellt werden.
- **Unterstützung bei Entscheidungen:** Eine KI-gestützte Analyse liefert eine zusätzliche Entscheidungshilfe.
- **Prozesssicherheit:** Fehler und nicht unterstützte Dateiformate werden über definierte Fehlerpfade behandelt.

Die endgültige Bewertung und Lieferantenauswahl verbleiben beim Menschen. Die KI liefert eine Unterstützung, trifft aber keine verbindliche Einkaufsentscheidung.

## 3. Beschreibung der Erweiterungen

Im Verlauf der Entwicklung wurde der ursprüngliche Workflow um mehrere Funktionen ergänzt.

### 3.1 Datenschutz – Schwärzung ausgewählter Daten

Vor der Verarbeitung durch den KI-Agenten werden bestimmte personenbezogene Angaben im extrahierten Text mithilfe von regulären Ausdrücken (Regex) geschwärzt. Dazu gehören insbesondere:

- E-Mail-Adressen
- Telefonnummern
- IBAN-Nummern

Die Schwärzung erfolgt über einen Edit-Fields-Node. Der bereinigte Text wird anschließend an den KI-Agenten übergeben.

Die Funktion stellt keine vollständige Anonymisierung dar. Andere personenbezogene Angaben, beispielsweise Namen, können weiterhin enthalten sein.

### 3.2 Behandlung nicht unterstützter Dateiformate

Der Workflow erkennt die Dateitypen anhand ihrer Dateiendung. Nicht unterstützte Formate werden über einen zusätzlichen Ausgang des Switch-Nodes abgefangen.

In diesem Fall wird automatisch eine E-Mail versendet. Diese enthält Informationen zum Dateinamen, zur Dateiendung und zum MIME-Type der Datei.

### 3.3 Fehlerbehandlung bei der Bildanalyse

Für die Bildanalyse wurde eine Wiederholungsfunktion eingerichtet. Schlägt die Verarbeitung fehl, wird der Versuch bis zu dreimal wiederholt. Zwischen den Versuchen liegen jeweils fünf Sekunden.

Kann das Bild anschließend weiterhin nicht verarbeitet werden, wird ein Ersatztext erzeugt und dem weiteren Workflow übergeben. Dadurch kann der restliche Ablauf grundsätzlich fortgesetzt werden. Die betroffene Position muss jedoch manuell geprüft werden.

### 3.4 Fallback-Modelle und KI-Fehlerbehandlung

Für beide KI-Verarbeitungsschritte wurde jeweils ein alternatives Sprachmodell als Fallback eingerichtet. Dadurch soll der Workflow bei Problemen mit dem primären Modell nicht unmittelbar abbrechen.

Zusätzlich wurde ein lokales Modell über Ollama getestet. Aufgrund der begrenzten Hardwareleistung war dessen Verarbeitungsgeschwindigkeit für den praktischen Einsatz jedoch nicht ausreichend.

Ein separater Fehlerausgang am AI-Agent-Node ermöglicht außerdem die Weiterleitung von Fehlern an eine E-Mail-Benachrichtigung. Die zuverlässige Auslösung dieser Benachrichtigung muss noch abschließend getestet werden.

## 4. Ablauf des Workflows

Der Workflow ist in mehrere aufeinanderfolgende Verarbeitungsschritte unterteilt.

### 4.1 Dateiannahme und Dateityperkennung

Zu Beginn werden die Angebotsdateien über den vorgesehenen Eingang bereitgestellt. Anschließend prüft der Workflow den Dateityp und leitet die Datei an den passenden Verarbeitungszweig weiter.

Unterstützt werden PDF-, Word- und Bilddateien. Nicht unterstützte Formate werden über einen separaten Fehlerpfad behandelt.

### 4.2 Textextraktion

Die Inhalte der Dokumente werden abhängig vom Dateiformat ausgelesen. Ziel ist es, den Angebotsinhalt in eine einheitliche Textform zu überführen.

Bei Bilddateien erfolgt die Texterkennung über einen gesonderten KI-gestützten Verarbeitungsschritt.

### 4.3 Datenschutz und Textvorbereitung

Vor der eigentlichen KI-Analyse wird der extrahierte Text vorbereitet. Dabei werden ausgewählte Angaben wie E-Mail-Adressen, Telefonnummern und IBAN-Nummern geschwärzt.

Der bereinigte Text wird für die weitere Verarbeitung bereitgestellt.

### 4.4 KI-gestützte Angebotsanalyse

Der AI-Agent analysiert den vorbereiteten Angebotstext. Dabei extrahiert er unter anderem:

- Anbieter und Projekt
- Angebotsdatum und Ausführungszeitraum
- angebotene Leistungen
- Mengen und Einheiten
- Einzelpreise und Positionsgesamtpreise
- weitere relevante Hinweise

Die Ergebnisse werden mithilfe eines Structured Output Parsers in ein festgelegtes JSON-Format überführt. Dadurch stehen die extrahierten Informationen in einer einheitlichen Datenstruktur zur Verfügung.

### 4.5 Speicherung und Angebotsvergleich

Die strukturierten Angebotsdaten werden in einer Notion-Datenbank gespeichert. Anschließend können die erfassten Angebote miteinander verglichen und durch eine weitere KI-Analyse bewertet werden.

Die Ergebnisse werden als Entscheidungshilfe aufbereitet und können zusätzlich in eine Excel-Datei exportiert werden.

### 4.6 Fehlerbehandlung und Benachrichtigung

Für bestimmte Fehlerfälle sind gesonderte Verarbeitungspfade eingerichtet:

- Nicht unterstützte Dateiformate lösen eine E-Mail-Benachrichtigung aus.
- Fehler bei der Bildanalyse führen nach mehreren Wiederholungsversuchen zu einem Ersatztext und einer erforderlichen manuellen Prüfung.
- Fehler bei der KI-Analyse können über einen separaten Fehlerausgang an eine E-Mail-Benachrichtigung weitergeleitet werden.

### 4.7 Menschliche Kontrolle

Die automatisiert ermittelten Daten und KI-Empfehlungen müssen vor einer tatsächlichen Einkaufsentscheidung geprüft werden.

Insbesondere bei fehlerhaften Dokumenten, unvollständigen Angaben oder nicht erfolgreich verarbeiteten Dateien ist eine manuelle Nachbearbeitung erforderlich.

## 5. Tools und KI-Modelle

Für die Umsetzung des Workflows wurden verschiedene Automatisierungs-, KI- und Speicherlösungen miteinander kombiniert.

### 5.1 n8n – Workflow-Automatisierung

**n8n** bildet die zentrale technische Grundlage des Projekts. Über die visuelle Workflow-Oberfläche werden die einzelnen Verarbeitungsschritte miteinander verbunden und automatisiert ausgeführt.

Die einzelnen Nodes übernehmen beispielsweise die Dateiannahme, Dateityperkennung, Textextraktion, Datenaufbereitung, KI-Anbindung, Fehlerbehandlung und Weiterleitung der Ergebnisse.

### 5.2 Groq – KI-Modellbereitstellung

Für die KI-gestützte Verarbeitung werden Sprachmodelle über die **Groq-Schnittstelle** eingebunden. Im Workflow gibt es zwei getrennte KI-Prozesse, die jeweils über ein primäres Modell und ein Fallback-Modell verfügen.

**KI-Prozess 1: Angebotsanalyse**

- Primäres Modell: `openai/gpt-oss-120b`
- Fallback-Modell: `openai/gpt-oss-20b`

Dieser Prozess extrahiert die relevanten Informationen aus den einzelnen Lieferantenangeboten und überführt sie in eine strukturierte Datenform.

**KI-Prozess 2: KI-Empfehlung**

- Primäres Modell: `qwen/qwen3.8-27b`
- Fallback-Modell: `openai/gpt-oss-safeguard-20b`

Dieser Prozess erstellt auf Grundlage der erfassten Angebotsdaten einen Angebotsvergleich und formuliert eine Entscheidungsempfehlung.

Die Fallback-Modelle dienen jeweils als alternative Verarbeitungskomponente, falls das primäre Modell nicht verfügbar ist oder die Verarbeitung nicht erfolgreich abgeschlossen werden kann.

Bei den Tests zeigte sich, dass externe KI-Dienste durch Auslastung oder Token-Limits eingeschränkt werden können. Deshalb ist eine geeignete Fehlerbehandlung für den praktischen Betrieb wichtig.

### 5.3 Ollama – lokale KI-Verarbeitung

Zusätzlich wurde **Ollama** getestet, um ein Sprachmodell lokal auf dem eigenen Rechner auszuführen und eine Alternative zu externen KI-Diensten zu untersuchen.

Das eingebundene Modell war für die vorhandene Hardware jedoch zu langsam. Daher wurde diese Variante nicht als praktikable Lösung für den produktiven Workflow bewertet.

### 5.4 Structured Output Parser

Der Structured Output Parser sorgt dafür, dass die Ergebnisse des KI-Agenten in einem festgelegten JSON-Format ausgegeben werden.

Dazu wird ein JSON-Schema definiert, das vorgibt, welche Informationen erwartet werden und in welcher Struktur sie zurückgegeben werden sollen. Dies erleichtert die nachfolgende Verarbeitung und Speicherung der Angebotsdaten.

### 5.5 Notion – Datenhaltung

**Notion** dient als zentrale Datenbank für die erfassten Angebotsinformationen.

Die extrahierten Daten werden dort strukturiert abgelegt und können für den Angebotsvergleich sowie die weitere Auswertung genutzt werden.

### 5.6 Gmail – Benachrichtigungen

Über die Gmail-Anbindung werden automatische E-Mail-Benachrichtigungen für definierte Fehlerfälle versendet. Dazu gehören beispielsweise nicht unterstützte Dateiformate.

### 5.7 Excel – Ergebnisexport

Die aufbereiteten Ergebnisse können zusätzlich in eine Excel-Datei exportiert werden. Dadurch lassen sich die Daten außerhalb des Workflows weiterverwenden und beispielsweise für interne Einkaufsprozesse dokumentieren.

## 6. Daten

Der Workflow verarbeitet sowohl kaufmännische Angebotsdaten als auch technische Dokumentinformationen. Die Daten werden abhängig vom jeweiligen Verarbeitungsschritt ausgelesen, aufbereitet, an die KI-Komponenten übergeben und anschließend zentral in Notion abgelegt.

### 6.1 Eingabedaten

Als Eingabe dienen Lieferantenangebote in folgenden Dateiformaten:

- PDF-Dokumente
- Word-Dokumente
- Bilddateien

Die Dokumente können neben Angebotspositionen und Preisen auch Kontaktdaten, Unternehmensangaben und weitere Informationen enthalten.

### 6.2 Verarbeitete Angebotsdaten

Im Rahmen der KI-gestützten Analyse werden insbesondere folgende Informationen extrahiert:

- Anbieter und Projektbezeichnung
- Angebotsdatum
- Ausführungszeitraum
- angebotene Leistungen und Positionen
- Mengen und Einheiten
- Einzelpreise und Positionsgesamtpreise
- Preisbasis, beispielsweise brutto oder netto
- ergänzende Hinweise und Auffälligkeiten

Die ermittelten Informationen werden in einer strukturierten JSON-Datenform für die weitere Verarbeitung bereitgestellt.

### 6.3 Personenbezogene und vertrauliche Daten

In den ursprünglichen Angebotsdokumenten können personenbezogene und vertrauliche Informationen enthalten sein. Dazu zählen beispielsweise:

- Namen und Kontaktdaten von Ansprechpartnern
- E-Mail-Adressen und Telefonnummern
- Bankverbindungen und IBAN-Nummern
- unternehmensinterne Projekt- und Preisinformationen

Vor der Übergabe des Angebotstextes an den KI-Agenten werden ausgewählte Angaben wie E-Mail-Adressen, Telefonnummern und IBAN-Nummern automatisch geschwärzt.

Die Schwärzung deckt jedoch nicht sämtliche personenbezogenen oder vertraulichen Informationen ab. Eine vollständige Anonymisierung ist damit nicht gewährleistet.

### 6.4 Speicherung und Abruf

Notion ist der zentrale und vorgesehene Speicherort für die verarbeiteten Angebotsdaten.

Die extrahierten Informationen, Angebotspositionen und Ergebnisse der KI-Auswertung werden dort abgelegt. Die Daten können bei Bedarf direkt über Notion abgerufen und für weitere Auswertungen verwendet werden.

Eine dauerhafte Speicherung der Angebotsdaten auf lokalen Endgeräten ist nicht vorgesehen. Auch eine separate lokale Ablage der Verarbeitungsergebnisse gehört nicht zum vorgesehenen Betriebskonzept.

### 6.5 Datenfluss und externe Verarbeitung

Die Verarbeitung erfolgt über mehrere miteinander verbundene Dienste. Dazu gehören n8n als Automatisierungsplattform, Groq für die Bereitstellung der Sprachmodelle, Notion für die Datenhaltung und Gmail für Benachrichtigungen.

Da bei der KI-Analyse Angebotsinhalte an einen externen KI-Dienst übergeben werden, müssen dessen Datenschutzbedingungen, Verarbeitungsstandorte und vertragliche Rahmenbedingungen vor einem produktiven Unternehmenseinsatz geprüft werden.

Die konkrete Speicherdauer und Löschung der Daten in Notion sowie mögliche temporäre Datenverarbeitungen innerhalb der eingesetzten Dienste müssen für einen produktiven Betrieb festgelegt und dokumentiert werden.

## 7. Integration im Unternehmen

Der entwickelte Workflow ist als **Prototyp** zu verstehen. Er dient dazu, die technische Umsetzbarkeit einer KI-gestützten Angebotsanalyse zu demonstrieren und einen möglichen Automatisierungsprozess im Einkauf abzubilden.

Eine unmittelbare Übernahme in den produktiven Unternehmensbetrieb ist in der aktuellen Form nicht vorgesehen. Dafür wären weitere Anpassungen und Prüfungen erforderlich, insbesondere im Hinblick auf IT-Sicherheit, Datenschutz, Infrastruktur und betriebliche Anforderungen.

### 7.1 Verwendung des Prototyps als technische Grundlage

Der entwickelte Prototyp stellt einen wiederverwendbaren technischen Ausgangspunkt dar. Die grundlegende Prozesslogik – von der Dateiannahme über die Textextraktion und KI-Analyse bis zur strukturierten Speicherung und Auswertung – kann als Basis für eine spätere Unternehmensintegration dienen.

Dadurch müsste ein Unternehmen nicht bei null beginnen. Die vorhandenen Workflow-Strukturen, Verarbeitungsschritte und erprobten Ansätze könnten übernommen, angepasst und gezielt weiterentwickelt werden.

### 7.2 Anpassung an die Unternehmensumgebung

Vor einem produktiven Einsatz müsste der Workflow an die vorhandene IT-Infrastruktur und die betrieblichen Abläufe des jeweiligen Unternehmens angepasst werden.

Mögliche Anpassungsbereiche sind:

- Anbindung an vorhandene ERP-, Warenwirtschafts- oder Dokumentenmanagementsysteme
- Anpassung der Datenbankstruktur an bestehende Einkaufsprozesse
- Festlegung von Benutzer- und Zugriffsrechten
- Auswahl geeigneter KI-Modelle und Hosting-Varianten
- Absicherung der Schnittstellen und Zugangsdaten
- Definition von Speicher-, Lösch- und Archivierungsregeln
- Anpassung der Fehlerbehandlung und Überwachung

### 7.3 Datenschutz und IT-Sicherheit

Ein produktiver Einsatz setzt eine gesonderte Prüfung der datenschutzrechtlichen und technischen Rahmenbedingungen voraus.

Dazu gehören unter anderem die Bewertung externer KI-Dienste, die Prüfung der Auftragsverarbeitung, die Absicherung der Datenübertragung sowie ein geeignetes Berechtigungs- und Zugriffskonzept.

Die im Prototyp umgesetzte Schwärzung ausgewählter Daten kann dabei als erster Ansatz dienen, ersetzt jedoch keine umfassende Datenschutz- und Sicherheitskonzeption.

### 7.4 Einführung und betriebliche Nutzung

Nach der technischen Anpassung sollte der Workflow zunächst in einer kontrollierten Testumgebung mit repräsentativen Angebotsdokumenten erprobt werden.

Anschließend kann eine schrittweise Einführung in einem geeigneten Unternehmensbereich erfolgen. Die beteiligten Mitarbeiter müssen mit dem Ablauf, den Ergebnissen und den Grenzen der KI-Analyse vertraut gemacht werden.

Die Prüfung der extrahierten Angebotsdaten sowie die endgültige Einkaufsentscheidung bleiben weiterhin Aufgabe der zuständigen Mitarbeiter.

### 7.5 Übertragbarkeit auf andere Unternehmen

Da der Prototyp auf einem modular aufgebauten Workflow basiert, können einzelne Verarbeitungsschritte grundsätzlich auch für andere Unternehmen und Anwendungsfälle angepasst werden.

Die konkrete Ausgestaltung hängt dabei von den jeweiligen Dokumenten, Datenstrukturen, IT-Systemen und betrieblichen Anforderungen ab. Der Prototyp liefert somit einen technischen Kern, der als Grundlage für individuelle Integrationsprojekte weiterentwickelt werden kann.

## 8. Governance und Compliance

Der entwickelte Workflow ist ein Prototyp und wurde nicht als vollständig geprüfte oder zertifizierte Unternehmenslösung konzipiert. Governance und Compliance müssen deshalb insbesondere im Hinblick auf einen späteren produktiven Einsatz betrachtet werden.

Ziel ist es, einen verantwortungsvollen und nachvollziehbaren Umgang mit den verarbeiteten Angebotsdaten sowie den eingesetzten KI-Systemen sicherzustellen.

### 8.1 Datenschutz und DSGVO

Bei der Verarbeitung von Lieferantenangeboten können personenbezogene Daten und vertrauliche Unternehmensinformationen anfallen.

Im Prototyp wurde deshalb eine erste technische Datenschutzmaßnahme umgesetzt: Ausgewählte Informationen wie E-Mail-Adressen, Telefonnummern und IBAN-Nummern werden vor der KI-Analyse geschwärzt.

Diese Maßnahme stellt keine vollständige Anonymisierung dar. Für einen produktiven Einsatz müssen insbesondere folgende Punkte geprüft und geregelt werden:

- Festlegung der datenschutzrechtlichen Verantwortlichkeiten
- Prüfung der Rechtsgrundlage für die Datenverarbeitung
- Prüfung der Auftragsverarbeitungsverträge mit den beteiligten Dienstleistern
- Prüfung der Verarbeitungsstandorte und möglicher Drittlandübermittlungen
- Festlegung von Lösch- und Aufbewahrungsfristen
- Umsetzung geeigneter technischer und organisatorischer Maßnahmen (TOM)

### 8.2 Verantwortungsbewusster Einsatz von KI

Die KI-Systeme unterstützen die Analyse und den Vergleich von Lieferantenangeboten. Sie treffen jedoch keine verbindlichen Einkaufsentscheidungen.

Die Ergebnisse können fehlerhaft, unvollständig oder missverständlich sein. Deshalb müssen extrahierte Daten und Empfehlungen von einer verantwortlichen Person geprüft werden.

Insbesondere bei Preisangaben, Mengen, Einheiten und Vertragsbedingungen ist eine fachliche Kontrolle erforderlich.

### 8.3 Transparenz und Nachvollziehbarkeit

Die Verarbeitungsschritte des Workflows sind über die einzelnen n8n-Nodes strukturiert abgebildet. Dadurch lässt sich grundsätzlich nachvollziehen, welche Verarbeitungsschritte ein Angebot durchläuft.

Für einen produktiven Betrieb sollte zusätzlich dokumentiert werden:

- welche KI-Modelle eingesetzt werden
- welche Daten an externe Dienste übermittelt werden
- welche Verarbeitungsschritte automatisiert erfolgen
- an welchen Stellen eine menschliche Prüfung erforderlich ist
- wie Fehler und abweichende Ergebnisse behandelt werden

### 8.4 Zugriffsrechte und Datensicherheit

Für den Prototyp wurden externe Dienste wie Groq, Notion und Gmail angebunden. Vor einer produktiven Nutzung müssen die Zugriffe auf diese Dienste sowie die verwendeten Zugangsdaten überprüft und abgesichert werden.

Dazu gehören ein rollenbasiertes Berechtigungskonzept, der Schutz von API-Schlüsseln und Zugangsdaten sowie die Absicherung der Kommunikation zwischen den beteiligten Systemen.

### 8.5 EU AI Act und regulatorische Einordnung

Bei einer späteren Integration in ein Unternehmen muss geprüft werden, welche Anforderungen des europäischen KI-Rechts (EU AI Act) für den konkreten Anwendungsfall gelten.

Die KI-gestützte Analyse von Lieferantenangeboten dient im vorliegenden Fall der Unterstützung eines betrieblichen Einkaufsprozesses. Die konkrete regulatorische Einordnung hängt jedoch von der tatsächlichen Verwendung, den Funktionen und dem organisatorischen Einsatzkontext ab.

Eine verbindliche rechtliche Bewertung ist nicht Bestandteil dieses Prototyps.

### 8.6 Governance als Voraussetzung für den Produktivbetrieb

Vor einer produktiven Einführung sollten klare organisatorische und technische Regeln festgelegt werden. Dazu zählen Verantwortlichkeiten, Zugriffsrechte, Datenverarbeitung, Modellfreigaben, Überwachung und regelmäßige Überprüfung der Ergebnisse.

Der Prototyp zeigt die technische Machbarkeit und bietet eine Grundlage, auf der ein unternehmensspezifisches Governance- und Compliance-Konzept aufgebaut werden kann.

## 9. Risiken und Gegenmaßnahmen

Bei der Entwicklung und beim späteren Einsatz eines KI-gestützten Angebotsanalyse-Workflows müssen verschiedene technische, organisatorische und datenschutzbezogene Risiken berücksichtigt werden.

Da es sich bei der vorliegenden Umsetzung um einen Prototyp handelt, sind nicht alle Risiken bereits vollständig abgesichert. Die folgenden Gegenmaßnahmen beschreiben sowohl vorhandene Funktionen als auch notwendige Maßnahmen für einen späteren Produktivbetrieb.

### 9.1 Fehlerhafte oder unvollständige Datenextraktion

**Risiko:**  
Die KI kann Angebotsinformationen falsch interpretieren, Positionen übersehen oder Mengen und Preise fehlerhaft zuordnen. Besonders bei schlecht lesbaren Dokumenten, uneinheitlichen Tabellen oder unklaren Formulierungen besteht ein erhöhtes Fehlerrisiko.

**Gegenmaßnahmen:**

- Verwendung eines festgelegten JSON-Schemas zur strukturierten Ausgabe.
- Klare Anweisungen im KI-Prompt, fehlende Informationen nicht zu erfinden.
- Keine eigenständige Berechnung fehlender Preisangaben durch den KI-Agenten.
- Fachliche Prüfung der extrahierten Angebotsdaten durch einen Mitarbeiter.
- Ergänzende Tests mit unterschiedlichen Dokumentformaten und Angebotsstrukturen.

### 9.2 Ausfall oder Überlastung von KI-Diensten

**Risiko:**  
Externe KI-Dienste können aufgrund hoher Auslastung, technischer Störungen oder überschrittener Token-Limits zeitweise nicht verfügbar sein. Dadurch kann die Verarbeitung einzelner Angebote scheitern.

**Gegenmaßnahmen:**

- Verwendung eines Fallback-Modells für jeden der beiden KI-Prozesse.
- Einrichtung separater Fehlerpfade am AI-Agent-Node.
- Wiederholungsversuche bei geeigneten temporären Fehlern.
- Benachrichtigung über Fehler, damit eine manuelle Bearbeitung möglich bleibt.
- Prüfung der Verfügbarkeit und Leistungsfähigkeit der eingesetzten Modelle.

### 9.3 Fehler bei der Bildanalyse

**Risiko:**  
Bilddateien können aufgrund schlechter Qualität, ungünstiger Darstellung oder Überlastung des verwendeten KI-Dienstes nicht korrekt analysiert werden.

**Gegenmaßnahmen:**

- Bis zu drei Wiederholungsversuche mit jeweils fünf Sekunden Wartezeit.
- Übergabe eines Ersatztextes an den weiteren Workflow, wenn die Bildanalyse endgültig fehlschlägt.
- Kennzeichnung der betroffenen Verarbeitung zur manuellen Prüfung.
- Bei Bedarf erneute Verarbeitung mit einer besser lesbaren Bilddatei.

### 9.4 Datenschutzverletzungen und Offenlegung vertraulicher Informationen

**Risiko:**  
Angebotsdokumente können personenbezogene Daten und vertrauliche Unternehmensinformationen enthalten. Werden diese unzureichend geschützt oder an nicht freigegebene externe Dienste übermittelt, kann dies zu Datenschutz- und Vertraulichkeitsproblemen führen.

**Gegenmaßnahmen:**

- Schwärzung ausgewählter personenbezogener Daten vor der KI-Analyse.
- Prüfung der externen KI-Dienstleister und ihrer Datenschutzbedingungen.
- Beschränkung der Datenübermittlung auf erforderliche Informationen.
- Absicherung von Zugangsdaten und API-Schlüsseln.
- Einführung eines geeigneten Berechtigungs- und Löschkonzepts vor dem Produktivbetrieb.

### 9.5 Fehlerhafte KI-Empfehlungen

**Risiko:**  
Die KI kann Angebote falsch gewichten oder eine Empfehlung auf Basis unvollständiger beziehungsweise fehlerhafter Informationen erstellen. Ein günstiger Preis bedeutet beispielsweise nicht automatisch das wirtschaftlich beste Angebot.

**Gegenmaßnahmen:**

- Trennung zwischen Datenerfassung und anschließender Bewertung.
- Nachvollziehbare Kriterien für den Angebotsvergleich.
- Kennzeichnung der KI-Empfehlung als Entscheidungshilfe.
- Fachliche Prüfung durch die zuständige Einkaufsabteilung.
- Keine automatische Vergabe oder verbindliche Lieferantenauswahl durch die KI.

### 9.6 Abhängigkeit von externen Plattformen

**Risiko:**  
Der Workflow ist von mehreren externen Diensten abhängig. Änderungen an Schnittstellen, Nutzungsbedingungen, Preisen oder Verfügbarkeiten können die Funktion beeinträchtigen.

**Gegenmaßnahmen:**

- Verwendung austauschbarer KI-Modelle und Fallback-Konfigurationen.
- Regelmäßige Überprüfung der Schnittstellen und Verbindungen.
- Dokumentation der verwendeten Dienste und ihrer Funktionen.
- Prüfung alternativer Hosting- und Speicherlösungen für einen späteren Unternehmenseinsatz.

### 9.7 Unzureichende Absicherung des Prototyps

**Risiko:**  
Die aktuelle technische Umsetzung erfüllt noch nicht automatisch sämtliche Anforderungen an einen sicheren Unternehmensbetrieb. Insbesondere Zugriffsrechte, Zugangsdaten, Datenhaltung und Systemüberwachung müssen vor einer produktiven Nutzung geprüft werden.

**Gegenmaßnahmen:**

- Durchführung einer Sicherheitsprüfung vor der Einführung.
- Einrichtung eines rollenbasierten Berechtigungskonzepts.
- Geschützte Verwaltung von Zugangsdaten und API-Schlüsseln.
- Festlegung von Verantwortlichkeiten und Betriebsprozessen.
- Tests in einer kontrollierten Umgebung vor der Freigabe.

### 9.8 Zusammenfassung

Die Risiken zeigen, dass eine KI-gestützte Automatisierung nicht allein durch die technische Umsetzung zuverlässig wird. Entscheidend sind zusätzlich geeignete Kontrollmechanismen, eine durchdachte Fehlerbehandlung und klare organisatorische Verantwortlichkeiten.

Der Prototyp enthält bereits erste technische Gegenmaßnahmen. Für einen produktiven Einsatz müssen diese erweitert, systematisch getestet und an die Sicherheits- und Datenschutzanforderungen des jeweiligen Unternehmens angepasst werden.

## 10. Menschliche Kontrolle

Der Workflow dient der Unterstützung des Mitarbeiters bei der Analyse und dem Vergleich von Lieferantenangeboten. Die KI übernimmt dabei die Datenextraktion, Aufbereitung und Erstellung einer Entscheidungsempfehlung.

Die Verantwortung für die Prüfung und Bewertung der Ergebnisse sowie für die endgültige Entscheidung verbleibt jederzeit beim Menschen.

### 10.1 Prüfung der extrahierten Daten

Nach der automatisierten Verarbeitung muss der Mitarbeiter die durch die KI ermittelten Informationen überprüfen.

Dabei sind insbesondere folgende Angaben zu kontrollieren:

- Anbieter und Projektzuordnung
- Angebotspositionen und Leistungsbeschreibungen
- Mengen und Einheiten
- Einzelpreise und Positionsgesamtpreise
- Angebotszeiträume und Preisgrundlagen
- Vollständigkeit und Plausibilität der erfassten Informationen

Fehlerhafte oder unvollständige Angaben müssen gegebenenfalls manuell korrigiert oder ergänzt werden.

### 10.2 Bewertung der KI-Empfehlung

Die durch den zweiten KI-Prozess erstellte Empfehlung dient dem Mitarbeiter als Orientierung und zusätzliche Entscheidungshilfe.

Sie kann als Grundlage für eine eigene Bewertung herangezogen werden, ersetzt jedoch keine fachliche und kaufmännische Prüfung.

Der Mitarbeiter muss die Empfehlung anhand der tatsächlichen Anforderungen, der angebotenen Leistungen, der Preise und weiterer relevanter Kriterien selbst bewerten.

### 10.3 Endgültige Entscheidungsverantwortung

Die endgültige Entscheidung über die Auswahl eines Lieferanten und die Vergabe eines Auftrags liegt ausschließlich beim zuständigen Mitarbeiter beziehungsweise der verantwortlichen Einkaufsabteilung.

Der Workflow trifft keine eigenständigen Einkaufsentscheidungen und löst keine automatische Auftragsvergabe aus.

### 10.4 Umgang mit fehlerhaften Ergebnissen

Werden fehlerhafte, unvollständige oder nicht nachvollziehbare Ergebnisse festgestellt, müssen diese vor einer weiteren Verwendung überprüft und gegebenenfalls manuell nachbearbeitet werden.

Insbesondere bei fehlgeschlagener Bildanalyse oder nicht vollständig verarbeiteten Angeboten ist eine manuelle Prüfung erforderlich.

Damit bleibt sichergestellt, dass die KI als unterstützendes Werkzeug eingesetzt wird und die fachliche Kontrolle sowie die Entscheidungsverantwortung beim Menschen verbleiben.

---

## 11. Test und Erfolgsmessung

Der entwickelte Workflow wurde während der Entwicklung schrittweise getestet. Ziel der Tests war es, die einzelnen Verarbeitungsschritte zu überprüfen, unterschiedliche Dokumentformate zu erproben und das Verhalten bei auftretenden Fehlern zu untersuchen.

Dabei wurden sowohl reguläre Verarbeitungsvorgänge als auch gezielte Fehlerfälle berücksichtigt.

### 11.1 Durchgeführte Funktionstests

Im Rahmen der Entwicklung wurden unter anderem folgende Tests durchgeführt:

- **PDF-Verarbeitung:** Prüfung der Textextraktion und anschließenden KI-Analyse von Lieferantenangeboten.
- **Word-Verarbeitung:** Überprüfung der Verarbeitung von Word-Dokumenten.
- **Bildverarbeitung:** Test der KI-gestützten Analyse von Bilddateien.
- **Nicht unterstützte Dateiformate:** Test mit einer TXT-Datei. Der Workflow erkannte das nicht unterstützte Format und versendete eine entsprechende E-Mail-Benachrichtigung.
- **Datenschwärzung:** Überprüfung der automatischen Schwärzung ausgewählter Angaben wie E-Mail-Adressen, Telefonnummern und IBAN-Nummern.
- **Strukturierte Datenausgabe:** Kontrolle der durch den Structured Output Parser erzeugten JSON-Daten.
- **Notion-Integration:** Überprüfung der Übertragung und Speicherung der extrahierten Angebotsinformationen.
- **Angebotsvergleich:** Test der KI-gestützten Gegenüberstellung mehrerer Angebote und Erstellung einer Empfehlung.
- **Fehlerbehandlung:** Untersuchung des Verhaltens bei fehlgeschlagener Bildanalyse und eingeschränkter Verfügbarkeit von KI-Modellen.
- **Fallback-Modelle:** Erprobung alternativer Modelle bei Problemen mit der primären KI-Verarbeitung.

### 11.2 Testergebnisse

In einem umfangreicheren Testlauf wurden insgesamt acht Dateien verwendet:

- 1 Word-Dokument
- 5 PDF-Dokumente
- 1 Bilddatei
- 1 TXT-Datei als Test für ein nicht unterstütztes Dateiformat

Von den sieben Angebotsdokumenten konnten fünf vollständig und korrekt verarbeitet werden. Bei zwei weiteren Angeboten scheiterte die Verarbeitung aufgrund technischer Einschränkungen der eingesetzten Chatmodelle.

Die TXT-Datei wurde korrekt als nicht unterstütztes Format erkannt. Der Workflow versendete daraufhin die vorgesehene E-Mail-Benachrichtigung.

Damit konnten sowohl die regulären Verarbeitungsschritte als auch die vorgesehene Fehlerbehandlung praktisch getestet werden.

### 11.3 Aufgetretene Einschränkungen

Während der Tests wurden insbesondere folgende technische Einschränkungen festgestellt:

- Externe KI-Dienste können durch hohe Auslastung zeitweise nicht verfügbar sein.
- Bei einzelnen KI-Anfragen wurden die verfügbaren Token-Limits überschritten.
- Die Verarbeitung über ein lokal eingebundenes Ollama-Modell war auf der vorhandenen Hardware zu langsam für einen praktikablen Einsatz.
- Die Verfügbarkeit und Leistungsfähigkeit der externen KI-Modelle beeinflusst die Zuverlässigkeit und Geschwindigkeit des Gesamtprozesses.

Die Tests haben gezeigt, dass die Qualität der Workflow-Logik allein nicht ausreicht, um einen störungsfreien Betrieb sicherzustellen. Auch die Auswahl geeigneter KI-Modelle und die verfügbaren API-Kontingente spielen eine wesentliche Rolle.

### 11.4 Bewertung der Funktionalität

Die fünf vollständig verarbeiteten Angebote zeigen, dass die grundlegende Prozesslogik des Workflows funktioniert. Die Dokumente konnten analysiert, strukturiert aufbereitet und in die vorgesehenen Verarbeitungsschritte überführt werden.

Auch die Erkennung nicht unterstützter Dateiformate und die anschließende E-Mail-Benachrichtigung konnten erfolgreich nachgewiesen werden.

Die zwei fehlgeschlagenen Verarbeitungen verdeutlichen dagegen die Abhängigkeit von externen KI-Diensten und deren verfügbaren Ressourcen.

Für einen späteren produktiven Einsatz ist daher eine geeignete Auswahl leistungsfähiger und ausreichend dimensionierter KI-Dienste erforderlich. Mit passenden Modellen und ausreichenden API-Kontingenten ist eine stabilere und leistungsfähigere Verarbeitung zu erwarten. Eine vollständige Ausfallsicherheit kann dadurch jedoch nicht garantiert werden.

### 11.5 Erfolgsmessung und mögliche Kennzahlen

Für eine spätere Bewertung im produktiven Unternehmenseinsatz sollten geeignete Kennzahlen definiert werden.

Mögliche Kriterien sind:

- **Erkennungsgenauigkeit:** Wie viele Angebotsinformationen werden korrekt extrahiert?
- **Vollständigkeit:** Wie viele relevante Angebotspositionen werden vollständig übernommen?
- **Verarbeitungsquote:** Wie viele Angebote können ohne manuelle Nachbearbeitung verarbeitet werden?
- **Fehlerquote:** Wie häufig treten technische oder inhaltliche Verarbeitungsfehler auf?
- **Zeitersparnis:** Wie viel Zeit benötigt die Bearbeitung eines Angebots im Vergleich zum bisherigen manuellen Prozess?
- **Zuverlässigkeit:** Wie stabil läuft der Workflow bei der Verarbeitung mehrerer Angebote?

Diese Kennzahlen bilden eine Grundlage, um den tatsächlichen Nutzen des Systems nach einer Integration in ein Unternehmen messbar zu machen.

### 11.6 Gesamtbewertung

Der Prototyp erfüllt seinen Zweck, indem er die technische Umsetzbarkeit einer automatisierten Angebotsanalyse demonstriert.

Die durchgeführten Tests haben sowohl die grundlegenden Funktionen bestätigt als auch technische Grenzen und Verbesserungspotenziale aufgezeigt.

Für einen produktiven Einsatz sind weitere Tests mit einer größeren Anzahl unterschiedlicher Angebotsdokumente sowie eine systematische Bewertung der Datenqualität, Verarbeitungsgeschwindigkeit und Ausfallsicherheit erforderlich.

---

## 12. Installation und Nutzung

Der Workflow wurde für eine lokal betriebene n8n-Umgebung entwickelt. Die bereitgestellte Workflow-JSON-Datei kann in eine bestehende n8n-Installation importiert und anschließend mit den benötigten externen Diensten verbunden werden.

Die Angebotsdokumente werden über den vorgesehenen Upload-Eingang bereitgestellt. Die Verarbeitung erfolgt anschließend automatisiert.

### 12.1 Voraussetzungen

Für die Einrichtung werden folgende Komponenten benötigt:

- Ein lokal installierter und funktionsfähiger n8n-Dienst.
- Ein Groq-Konto mit API-Zugang für die verwendeten KI-Modelle.
- Ein Notion-Konto mit einer bereits eingerichteten Datenbank für die Angebotsinformationen.
- Eine Gmail-Anbindung für den Versand automatischer Benachrichtigungen.
- Die bereitgestellte Workflow-JSON-Datei.

Zusätzlich müssen ausreichende API-Kontingente für die verwendeten KI-Modelle vorhanden sein.

### 12.2 Import des Workflows

Die Einrichtung erfolgt in folgenden Schritten:

1. Die Workflow-JSON-Datei aus dem Git-Repository herunterladen.
2. Die lokal laufende n8n-Installation im Browser öffnen.
3. Einen neuen Workflow anlegen beziehungsweise die Importfunktion verwenden.
4. Die heruntergeladene JSON-Datei importieren.
5. Die importierten Nodes und deren Verbindungen auf Vollständigkeit überprüfen.
6. Die erforderlichen Zugangsdaten und Verbindungen zu den externen Diensten einrichten.

Nach dem Import sollte der Workflow zunächst im Testmodus überprüft werden.

### 12.3 Einrichtung der externen Verbindungen

Nach dem Import müssen die Verbindungen zu den verwendeten Diensten eingerichtet beziehungsweise den jeweiligen Nodes zugeordnet werden.

**Groq – KI-Modellbereitstellung**

- Groq-Konto und API-Zugang einrichten.
- API-Zugangsdaten als Credentials in n8n hinterlegen.
- Die beiden KI-Prozesse mit ihren jeweiligen primären und alternativen Modellen überprüfen.
- Verfügbarkeit der Modelle und ausreichende API-Kontingente sicherstellen.

**Notion – Datenhaltung**

- Vorhandene Notion-Integration mit n8n verbinden.
- Der Integration die erforderlichen Berechtigungen für die bestehende Datenbank erteilen.
- Datenbankverbindung und Feldzuordnungen überprüfen.
- Sicherstellen, dass die vorgesehenen Datenbankfelder mit den Ausgabedaten des Workflows übereinstimmen.

**Gmail – E-Mail-Benachrichtigungen**

- Gmail-Verbindung in n8n einrichten.
- Erforderliche Berechtigungen für den E-Mail-Versand vergeben.
- Empfänger, Betreff und Inhalt der Benachrichtigungen überprüfen.
- Versand einer Testnachricht durchführen.

### 12.4 Start und Nutzung

Nach erfolgreicher Einrichtung können Angebotsdokumente über den vorgesehenen Upload-Eingang des Workflows bereitgestellt werden.

Unterstützt werden PDF-, Word- und Bilddateien. Der Workflow übernimmt anschließend die Dateityperkennung, Textextraktion, Datenaufbereitung und KI-gestützte Analyse.

Die ermittelten Informationen werden strukturiert an Notion übertragen. Dort können die gespeicherten Angebotsdaten abgerufen und für den Angebotsvergleich sowie die weitere Auswertung verwendet werden.

Nicht unterstützte Dateiformate und bestimmte Verarbeitungsfehler können automatische E-Mail-Benachrichtigungen auslösen.

### 12.5 Sicherheitshinweise

Die im Repository bereitgestellte Workflow-Datei darf keine echten Zugangsdaten oder vertraulichen Informationen enthalten.

Insbesondere API-Schlüssel, Passwörter und persönliche Zugangsdaten müssen ausschließlich über die dafür vorgesehenen Credential-Funktionen von n8n hinterlegt werden.

Da n8n lokal betrieben wird, muss auch der lokale Rechner beziehungsweise Server entsprechend abgesichert werden. Dazu gehören insbesondere Zugriffsschutz, regelmäßige Aktualisierungen und eine geeignete Absicherung der n8n-Installation.

Obwohl die Workflow-Automatisierung lokal ausgeführt wird, werden Daten zur KI-Verarbeitung an Groq und zur Speicherung an Notion übermittelt. Diese externen Datenverbindungen müssen bei der Sicherheits- und Datenschutzbewertung berücksichtigt werden.

### 12.6 Hinweise zur Anpassung

Der Workflow wurde als Prototyp entwickelt. Für eine Nutzung in anderen Umgebungen können Anpassungen an Datenbankstrukturen, Zugangsdaten, KI-Modellen und Schnittstellen erforderlich sein.

Die vorhandene Workflow-Struktur dient dabei als technische Grundlage und kann an die jeweiligen Anforderungen angepasst und erweitert werden.

Vor einem produktiven Einsatz sollten sämtliche Verbindungen, Berechtigungen, Datenübertragungen und Fehlerpfade überprüft und getestet werden.
