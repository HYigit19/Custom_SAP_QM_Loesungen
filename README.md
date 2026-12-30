# Custom SAP QM Lösungen

Eigene Lösungen rund um SAP Quality Management (QM). Jeder Ordner hier ist ein Verweis auf ein eigenständiges
Repository; ein Klick darauf öffnet das Projekt.

| Projekt | Was es macht | Läuft |
|---|---|---|
| [SAP_QM_Migration_Cockpit](https://github.com/HYigit19/SAP_QM_Migration_Cockpit) | Migration von QM-Stammdaten aus Excel nach SAP S/4HANA: Kataloge, Auswahlmengen, Prüfmethoden, Stammprüfmerkmale, Prüfpläne | Weboberfläche und ABAP in SAP |
| [SAP_QM_Dashboards](https://github.com/HYigit19/SAP_QM_Dashboards) | Live-Auswertungen auf QM-Daten: fertige Dashboards und ein Abfrage-Baukasten, in dem man QM-Tabellen mit ein paar Klicks verknüpft | direkt in SAP |
| [SAP_QM_Health_Check](https://github.com/HYigit19/SAP_QM_Health_Check) | 15 Prüfungen auf Schwachstellen in Stammdaten, Prüflosen und Meldungen, mit Bedeutung, Empfehlung und Trefferliste | direkt in SAP |
| [SAP_QM_Fragen](https://github.com/HYigit19/SAP_QM_Fragen) | Fragen an SAP QM in normaler Sprache; die Antwort kommt als Zahl, Diagramm oder Liste direkt aus SAP | direkt in SAP |
| [SAP_QM_Chatbot](https://github.com/HYigit19/SAP_QM_Chatbot) | Wissens-Chatbot für SAP-Anwender: antwortet aus eigenen Dokumenten, mit Screenshots, Videos und Quellenangabe | eigener Server, Sprachmodell lokal oder Claude |
| [SAP_QM_Lieferanten-Cockpit](https://github.com/HYigit19/SAP_QM_Lieferanten-Cockpit) | Qualität je Lieferant: Prüflose, Rückweisequote, Reklamationen und Stand der Qualitätsinfosätze | direkt in SAP (noch nicht installiert) |
| [SAP_QM_Chargen-Verfolgung](https://github.com/HYigit19/SAP_QM_Chargen-Verfolgung) | Herkunft und Verwendung einer Charge als Baum, mit Prüflosen, belieferten Kunden und Lieferanten | direkt in SAP (noch nicht installiert) |
| [SAP_QM_Fristen-Monitor](https://github.com/HYigit19/SAP_QM_Fristen-Monitor) | Überfällige und bald fällige Termine: Haltbarkeit, Nachprüfung, Freigaben, Prüfende, Maßnahmen, Kalibrierung | direkt in SAP (noch nicht installiert) |
| [SAP_QM_Dynamisierungs-Monitor](https://github.com/HYigit19/SAP_QM_Dynamisierungs-Monitor) | Qualitätslagen und Prüfstufen: wo geprüft und wo übersprungen wird, und wann die Stufe wechselt | direkt in SAP (noch nicht installiert) |
| [SAP_QM_Regelkarten](https://github.com/HYigit19/SAP_QM_Regelkarten) | Messwerte je Merkmal als Regelkarte mit Eingriffsgrenzen, Toleranzen, Cp und Cpk | direkt in SAP (noch nicht installiert) |

Was getestet ist und was noch offen ist, steht im README des jeweiligen Projekts.

## Wie die Verweise funktionieren

Die Ordner sind Git-Submodule. Jeder zeigt auf einen festen Stand seines Repositorys; die Projekte selbst bleiben
getrennt und werden dort weiterentwickelt.

Alles auf einmal herunterladen:

```sh
git clone --recurse-submodules https://github.com/HYigit19/Custom_SAP_QM_Loesungen.git
```

Die Verweise auf den neuesten Stand der Projekte bringen:

```sh
git submodule update --remote
git commit -am "Verweise aktualisiert"
```
