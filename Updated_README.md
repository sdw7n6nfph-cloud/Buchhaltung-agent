
_Fähigkeiten

Dokumente einlesen (E-Rechnung als XML, PDF mit Text, Textdateien; Scans per lokalem OCR nur als letzter Notfall)
Daten automatisch erkennen (Lieferant, Rechnungsnummer, Datum, Netto, USt-Satz, USt-Betrag, Brutto, Fälligkeit, Kategorie)
Zahlungen zuordnen (Kontoauszug gegen Ausgangsrechnungen, Teilzahlung, Überzahlung, Skonto, Mehrfachzahlung)
Übertrag Excel (Eingangs- und Ausgangsrechnungen trennen, Rechnungen kategorisieren, Vorsteuer und Umsatzsteuer berechnen)
Buchhaltung vorbereiten (fehlende Angaben und Dubletten erkennen, Auffälliges markieren, offene Posten mit Altersstruktur, Mahn- und Rückfrage-Entwürfe, Steuerpaket für den Steuerberater)
_Tech

Programmieren -> Claude Code -> Agent entwickeln (Plan-Modus, CLAUDE.md, Tests)
KI -> Ollama lokal (z. B. qwen2.5) -> Text in JSON umwandeln, Entwürfe formulieren. Claude API nur für Tests mit synthetischen Daten.
Texterkennung -> XML und PDF-Text zuerst, lokales OCR (Tesseract) zuletzt -> Scans auslesen
Backend -> Python (pandas, rapidfuzz) -> Verarbeitung, Prüfung, Fuzzy-Matching
Datenbank -> SQLite -> Buchhaltungsdaten speichern (Zugriff über eine Stelle gekapselt, Wechsel auf PostgreSQL später möglich)
Excel -> openpyxl -> Excel-Datei mit mehreren Blättern, Zahlenformat und Filter
Oberfläche -> Streamlit -> Dashboard mit Reitern (Rechnungen, Zahlungen, Offene Posten, Steuerpaket, Export)
Dokumentenspeicher -> Ordner außerhalb des Projekts (DATA_DIR in .env), schreibgeschützt -> Originalbelege speichern
_Module

M1 Eingangsrechnungen -> Extraktion, Summenprüfung, Pflichtangaben nach § 14 UStG, Dublettenprüfung -> Ampel (grün, gelb, rot) mit Begründung, Kontierungsvorschlag SKR03/SKR04
M2 Zahlungszuordnung -> exakt (Nummer und Betrag), unscharf (Name und Betrag), Sonderfälle per Code, LLM nur für den Rest -> drei Listen (sicher, Vorschlag, nicht zugeordnet)
M3 Offene Posten -> Kreditoren und Debitoren getrennt, Fälligkeitsklassen (nicht fällig, 1–30, 31–60, über 60 Tage), Abstimmung gegen Saldo -> Mahnentwurf (Betrag und Datum aus dem Code, das LLM schreibt nur den Textrahmen)
M4 Steuerpaket -> Vorsteuer und Umsatzsteuer pro Zeitraum und Steuersatz, Liste auffälliger Belege, Checkliste für den Steuerberater -> keine Steuererklärung, keine Steuerberatung
M5 Excel-Export -> alles aus der Datenbank, nie von Hand gepflegt
_Grundprinzip -> Der Code rechnet, die KI liest und formuliert -> Der Agent schlägt nur vor, bucht nie -> Ein Mensch prüft jedes Ergebnis

_GoBD (ordnungsgemäße digitale Buchführung)
-> Belege nachvollziehbar aufbewahren
-> Originale werden nur gelesen, nie überschrieben (Hash pro Beleg als Prüfsumme)
-> Änderungen und Freigaben in einer Audit-Tabelle mit Zeitstempel und Nutzer protokollieren
-> Verarbeitung nachvollziehbar und prüfbar, Logs ohne Rechnungsinhalte
-> Verfahrensdokumentation im README (wer prüft was und wann)
-> Hinweis: Der Agent bucht nichts, die Aufbewahrungspflichten bleiben trotzdem beim Betrieb

_DSGVO
-> personenbezogene Daten auf Rechnungen (Namen, IBANs, Adressen)
-> Echtdaten nur lokal mit Ollama, Datenordner außerhalb des Projekts
-> Pseudonymisierung (Platzhalter für Namen und IBANs) vor jedem LLM-Aufruf, danach Rückübersetzung
-> Cloud-KI (Claude, Azure) nur mit synthetischen Daten, mit Echtdaten erst nach AVV, Datenschutzprüfung und Freigabe vom Chef
-> Zugriffsrechte auf den Ordner, Festplattenverschlüsselung (FileVault) eingeplant
-> Keine echten Firmenbelege in private KI-Accounts oder in Claude Code (!)
-> .env und API-Keys nie in Code, Logs oder Commits

_EXCEL -> zentrale Mappe mit mehreren Tabellenblättern, Spalten nach der bisherigen Excel-Vorlage des Betriebs

Eingangsrechnungen
Ausgangsrechnungen
Zuordnungen
OP-Liste
Monatsübersicht (Steuer)
Auffälligkeiten
-> nicht als eigentliche Datenbank, sondern: SQLite (Buchhaltungsdaten), Python (Prüfung, Steuerbeträge) -> Excel automatisch aus der Datenbank erzeugt

_Prüfung

Unvollständige Rechnungen (Pflichtangaben fehlen) -> rot oder gelb
Doppelte Belege (gleiche Nummer und Lieferant, oder gleicher Betrag und Datum)
Unklare Steuerbeträge (Netto + USt ≠ Brutto, Steuersatz passt nicht zum Betrag)
Unklare Zahlungen (Teilzahlung, Überzahlung, ohne Rechnung) -> Vorschlag mit Begründung
Manuelle Freigaben (Bestätigen oder Ablehnen in Streamlit, protokolliert)
_Messung

Vorher: Zeit pro Aufgabe (20 Rechnungen erfassen, 25 Zahlungen zuordnen) und Fehler mit Datum
Test: Trefferquote pro Modul (z. B. Felder 17/20, Zuordnung 23/25), Ollama gegen Claude
Pilot: 2–4 Wochen parallel zum bisherigen Vorgehen, danach Zeit und Fehlerquote vergleichen
_Ausbau (erst nach Pilot und Klärung)
-> PostgreSQL bei mehreren Nutzern
-> Dokumentenspeicher auf Server
-> Cloud-OCR oder Cloud-KI nur mit AVV und Freigabe






DSGVO und GoBD

DSGVO
ANFORDERUNG
LÖST "LOKAL" DAS?
Keine Weitergabe an Cloud-Anbieter, kein AVV nötig, kein Drittlandtransfer	
Ja
Zugriffsschutz (wer darf den Ordner, die Datenbank und die Excel-Dateien öffnen?)	
Nein
Verschlüsselung der Festplatte	
Nein
Löschkonzept (Daten dürfen nicht ewig liegen bleiben)	
Nein
Eintrag im Verzeichnis der Verarbeitungstätigkeiten (Art. 30)	
Nein
Technische und organisatorische Maßnahmen dokumentieren (Art. 32)	
Nein
Auskunft und Löschung auf Anfrage möglich	
Nein


Auf Rechnungen stehen Namen, Adressen und IBANs. Das sind personenbezogene Daten, auch wenn sie den Rechner nie verlassen.

GoBD
Die GoBD verlangen, dass Belege und Buchungsdaten unveränderbar, nachvollziehbar und aufbewahrt sind. Der Plan erfüllt das noch nicht:

GOBD-ANFORDERUNG
STAND IM PLAN
Unveränderbarkeit	
Eine SQLite-Datei und Excel-Dateien kann jeder mit Zugriff ändern. Es gibt noch kein Hash- oder Protokollverfahren.
Nachvollziehbarkeit von Änderungen	
Die Audit-Tabelle ist noch nicht im ursprünglichen Plan, nur in der B-Gliederung ergänzt.
Verfahrensdokumentation	
Nur als README-Abschnitt vorgeschlagen, noch nicht geschrieben.
Aufbewahrung (Belege 8 Jahre, Bücher 10 Jahre)	
Kein Konzept für Backup und Archiv.
Datenzugriff für die Betriebsprüfung	
Nicht geplant.
KI-Ergebnisse nachvollziehbar	
Ein LLM liefert nicht immer dasselbe Ergebnis. Modellversion, Prompt und Freigabe müssten gespeichert werden.


Weil der Agent nichts bucht, ist das Risiko kleiner. Die Prüfungen, Kontierungsvorschläge und Freigaben sind aber Verarbeitungsschritte. Sobald die Excel-Datei oder die Datenbank als Grundlage für die Buchführung dient, müssen sie nachvollziehbar sein.

Was du dafür tust
Hash pro Beleg speichern, damit eine Änderung auffällt.
Audit-Tabelle anlegen: wer, wann, was, Freigabe ja oder nein, Modellversion.
Originalbelege schreibgeschützt ablegen und regelmäßig sichern.
Festplatte verschlüsseln und Zugriff auf den Ordner beschränken.
Verfahrensdokumentation kurz schreiben: Ablauf, Zuständigkeiten, Aufbewahrung.
Mit dem Steuerberater und dem Datenschutzverantwortlichen klären, ob das für euren Betrieb reicht.
Einordnung
Für einen Prototyp mit synthetischen Daten ist das alles noch nicht nötig. Für den Pilot mit echten Daten brauchst du mindestens die Punkte 1 bis 4 und eine Abstimmung mit dem Chef. Was am Ende ausreicht, ist keine Rechtsberatung. Das klärt ihr mit dem Steuerberater oder dem Datenschutzbeauftragten.
