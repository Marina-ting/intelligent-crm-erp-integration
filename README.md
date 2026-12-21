# Intelligent CRM & ERP Integration

**Arbeitsprobe von Marina Zaiser · Dezember 2026**  
KI-gestützte Verarbeitung von B2B-Anfragen mit n8n, Claude und Pipedrive.

## Ziel

Ein Handelsunternehmen erhält Angebots- und Produktanfragen in Freitextform. Statt jede Anfrage manuell auszuwerten, einen CRM-Kontakt zu suchen, Artikelstammdaten nachzuschlagen und eine Folgeaufgabe anzulegen, übernimmt der Demonstrator diese Schritte automatisiert. Die kaufmännische Bearbeitung bleibt beim Menschen. Es wird kein verbindliches Angebot versendet, keine Bestellung ausgelöst und keine Ware reserviert.

Die Arbeitsprobe verbindet meine Erfahrung aus Einkauf, SAP, Warenwirtschaft und Stammdatenmanagement mit einer praktisch umgesetzten KI- und REST-API-Integration. Ich habe den Workflow schrittweise in n8n konfiguriert, getestet und mit KI-Unterstützung entwickelt und dokumentiert.

## Architektur

```mermaid
flowchart TD
    A["n8n-Formular"] --> B["Kundendaten normalisieren"]
    B --> C{"Eingaben gültig?"}
    C -->|Nein| X["Kontrollierter Fehlerabbruch"]
    C -->|Ja| D["Claude: strukturierte Extraktion"]
    D --> E["Kunden- und KI-Daten zusammenführen"]
    E --> F["Pipedrive: exakte E-Mail-Suche"]
    F --> G{"Kontakt vorhanden?"}
    G -->|Ja| H["Bestehende Kontakt-ID"]
    G -->|Nein| I["Kontakt per API erstellen"]
    I --> J["Neue Kontakt-ID"]
    H --> K["CRM-Daten vorbereiten"]
    J --> K
    K --> L["Deal und KI-Notiz erstellen"]
    L --> M["n8n Data Table: Artikel suchen"]
    M --> N["JavaScript: Verfügbarkeit, Preis, Lieferzeit"]
    N --> O["Deal aktualisieren; ERP-Notiz erstellen"]
    O --> P["Pipedrive: Folgeaufgabe anlegen"]
```

**Systemgrenzen:** Pipedrive ist ein reales CRM-Testkonto und wurde tatsächlich über seine REST-API angesprochen. Die ERP-Seite ist eine Simulation mit zwei fiktiven Artikeln in einer n8n Data Table; keine Anbindung an SAP oder an eine externe ERP-API. Die KI wurde im ursprünglichen Test über die in n8n angebotenen Gateway-Testcredits als Claude Haiku 5.5 konfiguriert. Modellangebot und Zugangsart können in anderen Instanzen abweichen.

## Dateien

| Datei | Inhalt |
|---|---|
| `intelligent-crm-erp-workflow.json` | Bereinigter Workflow-Export mit 20 Nodes; inaktiv, ohne Credential-Bindungen und fixierte Testdaten |
| `erp-product-master-demo.csv` | Zwei fiktive ERP-Artikeldatensätze; ohne interne IDs und Zeitstempel |
| `Arbeitsprobe_Marina_Zaiser_CRM_Integration.pdf` | Fallstudie und ausgewählte, zugeschnittene Original-Screenshots |

## Einrichtung in einer eigenen Testumgebung

1. Eine kompatible n8n-Instanz mit Form Trigger, Edit Fields, IF, Stop And Error, Anthropic Chat Model, Information Extractor, HTTP Request, Data Table und Code Node bereitstellen. Testkonto bzw. Sandbox in Pipedrive einrichten. Nur fiktive Daten verwenden.
2. Die JSON-Datei als neuen Workflow importieren. Er ist absichtlich inaktiv; nicht ohne weitere Prüfung veröffentlichen.
3. Eigene Pipedrive-API-Credentials in n8n anlegen und in den sieben HTTP-Request-Nodes auswählen. Die im Original verwendete Domainbeschränkung war `api.pipedrive.com`. Keine Tokens in Body, URL, Repository oder Screenshots hinterlegen.
4. Eine eigene Anthropic-Credential bzw. einen verfügbaren n8n-Gateway-Zugang auswählen. Das im Export ausgewählte Modell auf Verfügbarkeit prüfen. Bei einem Modellwechsel die Informationsextraktion erneut testen.
5. Eine Data Table namens **ERP Product Master** anlegen. Die Spalten aus der CSV mit den folgenden Datentypen einrichten; CSV importieren oder die beiden Zeilen manuell erfassen:

| Feld | Typ |
|---|---|
| article_number | String |
| product_name | String |
| stock_quantity | Number (Ganzzahl) |
| unit_price | Number |
| delivery_days | Number |
| replenishment_days | Number |
| active | Boolean |

6. Im Node **Search ERP Product** die neu angelegte Tabelle auswählen. Die dynamische Filterexpression nach Artikelnummer, Limit 1 und Always Output Data aus dem Export beibehalten.
7. Form Trigger im Testmodus ausführen. Die Beispieldaten unten übermitteln und die Node-Ausgaben sowie die angelegten Datensätze im CRM kontrollieren. POST-Nodes nicht blind einzeln wiederholen, da dies zusätzliche Testdatensätze anlegen kann.

Die bereinigte Exportdatei wurde strukturell geprüft. Der praktische Test fand im ursprünglichen Workflow statt; nach dem Import in eine andere Instanz sind Credential-Auswahl, Tabellenbindung und ein eigener Funktionstest erforderlich.

## Technische Umsetzung

### Validierung und KI

Vier Pflichtfelder im Formular, anschließend Normalisierung mit trim() und kleingeschriebener E-Mail als Demo-Abgleichsschlüssel. Ein IF-Node prüft nichtleere Werte und das E-Mail-Format mit Regex. Bei ungültigen Werten wird der Fehlerzweig mit `VALIDATION_ERROR` ausgelöst, bevor ein KI- oder CRM-Aufruf stattfindet.

Der Information Extractor verarbeitet den Anfragetext anhand eines JSON-Schemas: Artikelnummer, ganzzahlige Menge, Anfragetyp, Lieferzeitwunsch, behaupteter Bestandskundenstatus, Priorität, Zusammenfassung, Handlungsempfehlung. E-Mail und andere Formularfelder werden nicht zusätzlich an das Modell übergeben; Freitext kann dennoch personenbezogene Angaben enthalten. Der behauptete Kundenstatus wird nicht mit einer bestätigten Kaufhistorie gleichgesetzt.

### Pipedrive

Im getesteten Workflow verwendete Endpunkte (die jeweiligen API-Versionen sind Bestandteil des Exports):

| Aktion | Methode und Pfad |
|---|---|
| Exakte Kontaktsuche | GET /api/v2/persons/search – term, fields=email, exact_match=true |
| Person erstellen | POST /api/v2/persons |
| Verkaufschance erstellen | POST /api/v2/deals |
| KI- und ERP-Notizen erstellen | POST /v1/notes (je ein Aufruf) |
| Dealwert aktualisieren | PATCH /api/v2/deals/{id} |
| Folgeaktivität erstellen | POST /api/v2/activities |

Aus beiden Kontaktpfaden entsteht ein einheitliches Ergebnis mit contact_id und contact_status. Die Firma wird im Deal-Titel und in der KI-Notiz übernommen; es wird kein eigener Organisationsdatensatz erstellt. Notizinhalte werden vor der HTML-Ausgabe maskiert. Die Aktivität nutzt participants für die Personenzuordnung und wird am folgenden Kalendertag fällig.

### Kaufmännische Regeln (JavaScript)

- Fehlmenge = max(0, Anfragemenge – Lagerbestand).
- Potenzieller Dealwert = Anfragemenge × Stückpreis, auf zwei Dezimalstellen gerundet.
- Ausreichender Bestand: Lieferzeit aus den Produktstammdaten; Aufgabe „Angebot vorbereiten“.
- Teilbestand: Wiederbeschaffungszeit + Lieferzeit als Schätzung für die vollständige Lieferung; Aufgabe „Teillieferung prüfen“.
- Kein Bestand: dieselbe vereinfachte Lieferzeitformel; Aufgabe „Nachbeschaffung prüfen“.
- Artikel nicht gefunden: kein Preis, keine Lieferzeit, keine Fehlmenge; manuelle Artikelprüfung.

Ungültige Mengen, inaktive Artikel und fehlerhafte numerische Stammdaten sind im Code berücksichtigt, jedoch nicht als eigene praktische End-to-End-Fälle verifiziert. Die Priorität und KI-Handlungsempfehlung dienen der Dokumentation; die CRM-Folgeaufgabe richtet sich nach dem ERP-Verfügbarkeitsstatus. Der Prototyp ist auf eine Artikelposition pro Anfrage ausgelegt; andere Anfragetypen oder mehrere Positionen müssen vor Produktiveinsatz gesondert geroutet werden.

## Praktische Testfälle

Alle Namen, E-Mail-Adressen und Produkte in den nachfolgenden Eingaben sind fiktiv. Für einen Neukontakt eine bisher nicht verwendete example.com-Adresse wählen. Für einen Bestandskontakt dieselbe Adresse erneut verwenden.

Beispiel: Unternehmen Testhandel GmbH, Ansprechpartner Alex Muster, E-Mail alex.muster@example.com, Anfrage: „Bitte senden Sie uns ein Angebot für 250 Stück A-1024 inklusive Lieferzeit.“

| Szenario | Artikel / Menge | Fehlmenge | Dealwert | Lieferzeit gesamt | Aufgabe / Ergebnis |
|---|---|---:|---:|---:|---|
| Voll verfügbar | A-1024 / 250 | 0 | 6.225 € | 3 Tage | Angebot vorbereiten |
| Teilverfügbarkeit, bestehender Kontakt | A-1024 / 500 | 120 | 12.450 € | 17 Tage | Teillieferung prüfen |
| Kein Bestand | A-1025 / 100 | 100 | 4.990 € | 26 Tage | Nachbeschaffung prüfen |
| Unbekannter Artikel | A-9999 / 50 | nicht ermittelbar | nicht ermittelbar | nicht ermittelbar | Artikel und Verfügbarkeit prüfen |
| Neuer Kontakt (Gesamttest) | A-1024 / 200 | 0 | 4.980 € | 3 Tage | Angebot vorbereiten |
| Bestehender Kontakt (Abschlusstest) | A-1024 / 150 | 0 | 3.735 € | 3 Tage | Angebot vorbereiten |

Beim unbekannten Artikel scheiterte zunächst PATCH, weil null als Dealwert übergeben wurde. Der Body wurde so angepasst, dass value nur bei einer endlichen Zahl übertragen wird. Die korrigierten Folgeschritte (PATCH, ERP-Notiz, Aktivität) wurden einzeln erfolgreich getestet und das Ergebnis im CRM kontrolliert; ein neuer zusammenhängender Gesamtlauf dieses exakten Sonderfalls steht noch aus. Der anschließende reguläre Abschlusstest verlief erfolgreich. Pipedrive kann beim unbekannten Preis den Standardwert 0 anzeigen; die Notiz kennzeichnet den Preis als nicht verfügbar.

Zusätzlich wurden die Ablehnung einer ungültigen E-Mail und eines leeren Pflichtfeldes im Formular sowie der interne Fehlerabbruch mit gepinnten Testdaten (leeres Unternehmen) geprüft. Das Data Pinning wurde danach entfernt.

## Grenzen und nächste Schritte

- Mehrfachtreffer bei gleicher E-Mail, parallele Anfragen und wiederholte Übermittlungen sind nicht vollständig abgesichert. Die Kontaktprüfung reduziert Dubletten im getesteten sequenziellen Ablauf; sie ist keine allgemeine Idempotenzgarantie. Für Deals, Notizen und Aktivitäten fehlen eindeutige Anfrage-IDs und Wiederholschutz.
- Keine vollständige Retry-/Timeout-, Monitoring-, Rollback- und Wiederanlauflogik für externe API-Ausfälle. Bereits erzeugte CRM-Datensätze können bei einem späteren Fehler bestehen bleiben.
- Artikelstammabfrage liefert höchstens den ersten Treffer; eindeutige Artikelnummern müssen sichergestellt werden. Keine Bestandsreservierung, Echtzeit-ERP-Anbindung, Steuern, Rabatte, Versandkosten oder verbindliche Lieferzusagen.
- Keine produktive Zugriffskontrolle oder umfassende Datenschutz-/Sicherheitsprüfung. Für reale Daten wären u. a. Authentifizierung, Datenminimierung, Aufbewahrung, Rollenrechte und eine KI-Validierung erforderlich.
- Nicht alle Klassifikationen, mehrdeutigen Eingaben und Sonderfälle wurden praktisch getestet.

Der demonstrierte Nutzen ist eine strukturierte Übergabe an den Vertrieb und weniger manuelle Recherche und Datenerfassung. Zeitersparnis und ROI wurden nicht gemessen.

**Status:** Funktionsfähiger Proof of Concept aus einer persönlichen Lern- und Bewerbungsarbeitsprobe; keine produktionsreife Lösung und kein Kundenprojekt.
