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

Um die Abhängigkeit von einem einzelnen KI-Modell zu reduzieren, wurde die Verwendung alternativer Chat-Modelle über die Fallback-Funktion des AI-Agent-Nodes getestet.

Dabei wurde auch ein lokales Modell über Ollama eingebunden. Aufgrund der begrenzten Hardwareleistung war dessen Verarbeitungsgeschwindigkeit für den praktischen Einsatz jedoch nicht ausreichend.

Zusätzlich wurde ein Fehlerausgang am AI-Agent-Node eingerichtet, über den eine Benachrichtigung per E-Mail ausgelöst werden kann. Die zuverlässige Auslösung dieser Benachrichtigung muss noch abschließend getestet werden.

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

### 5.2 KI-Agent und Sprachmodelle

Der AI-Agent übernimmt die inhaltliche Analyse der extrahierten Angebotstexte. Er identifiziert relevante Informationen und überführt diese in die vorgegebene Datenstruktur.

Für die Verarbeitung wurden Sprachmodelle über die Groq-Schnittstelle angebunden. Zusätzlich wurde die Fallback-Funktion des AI-Agent-Nodes verwendet, um bei Problemen mit dem primären Modell alternative Modelle einsetzen zu können.

Ein lokales Sprachmodell wurde testweise über **Ollama** eingebunden. Aufgrund der begrenzten Hardwareleistung des verwendeten Rechners war die Verarbeitung jedoch zu langsam für einen praktikablen Einsatz im Workflow.

### 5.3 Structured Output Parser

Der Structured Output Parser sorgt dafür, dass die Ergebnisse des KI-Agenten in einem festgelegten JSON-Format ausgegeben werden.

Dazu wird ein JSON-Schema definiert, das vorgibt, welche Informationen erwartet werden und in welcher Struktur sie zurückgegeben werden sollen. Dies erleichtert die nachfolgende Verarbeitung und Speicherung der Angebotsdaten.

### 5.4 Notion – Datenhaltung

**Notion** dient als zentrale Datenbank für die erfassten Angebotsinformationen.

Die extrahierten Daten werden dort strukturiert abgelegt und können für den Angebotsvergleich sowie die weitere Auswertung genutzt werden.

### 5.5 Gmail – Benachrichtigungen

Über die Gmail-Anbindung werden automatische E-Mail-Benachrichtigungen für definierte Fehlerfälle versendet. Dazu gehören beispielsweise nicht unterstützte Dateiformate.

### 5.6 Excel – Ergebnisexport

Die aufbereiteten Ergebnisse können zusätzlich in eine Excel-Datei exportiert werden. Dadurch lassen sich die Daten außerhalb des Workflows weiterverwenden und beispielsweise für interne Einkaufsprozesse dokumentieren.
