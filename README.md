# Buchhaltung-agent
KI-Agent Buchhaltung Projekt
_Fähigkeiten
1. Dokumente Einscannen (PDF hochladen, Papierbelege per Scanner, Bilder verarbeiten)
2. Daten automatisch erkennen (z.B. Rechnnungsnummer, -datum, Beträge)
3. Übertrag Excel (Einnahmen/Ausgaben trennen, Rechnungen kategorisieren, Umsatzsteuer berechnen)
4. Buchhaltung vorbereiten (Fehlende Angaben und doppelte Rechnungen erkennen, ungewöhnliches markieren, offene Rechnungen anzeigen)

_Tech
1. Programmieren -> Claude Code/Codex -> Agent entwickeln
2. KI -> Claude API/OpenAPI -> Dokumente verstehen
3. Texterkennung -> OCR/Azure Document Intelligence ->Scans auslesen
4. Backend -> Python -> Verarbeitung
5. Datenbank -> PostgreSQL -> Buchhaltungsdaten speichern
6. Excel -> openpyxl -> Excel-Dateien erstellen
7. Oberfläche -> Streamlit -> Einfaches Dashboard
8. Dokumentenspeicher -> Lokaler Server/Cloud -> Originalbelege speichern

_GoBD (ordnungsgemäße digitale Buchführung)
-> Belege nachvollziehbar aufbewahren
-> Dokumente dürfen nicht unbemerkt verändert werden
-> Änderungen/Korrektur protokolliert
-> Verarbeitung nachvollziehbar prüfbar sein
-> Verfahrendokumentation erstellt werden 

_DSGVO
-> personenbezogene Daten auf Rechnungen
-> KI-Anbieter und Hosting datenschutzrechtlich geprüft
-> Auftragsverarbeitungsverträge (AVV) erforderlich (?)
-> Zugriffsrechte und Verschlüsselung eingeplant
-> Keine echten Firmenbelege in private KI Accounts (!)

_EXCEL
-> zentrale Mappe mit mehreren Tabellenblättern z.B.
1. Eingangsrechnungen
2. Ausgangsrechnungen
3. Monatsübersicht

-> nicht als eigentliche Datenbank, besser: PostgreSQL (Buchhaltungsdaten), Python (Prüfung, Steuerbeträge)
-> Excel automatisch aus Datenbank erzeugt

_Prüfung
-> unvollständige Rechnugen
-> Doppelte Belege
-> Unklare Steuerbeträge
-> Manuelle Freigaben

leck
