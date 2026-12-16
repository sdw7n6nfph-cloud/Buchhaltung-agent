**_Fähigkeiten**
- Dokumente einlesen -> E-Rechnung (XML), PDF mit Text, Textdateien, Scan-OCR nur im Notfall
- Daten erkennen -> Lieferant, Nummer, Datum, Netto, USt-Satz, USt, Brutto, Fälligkeit, Kategorie
- Zahlungen zuordnen -> Teil-, Über- und Mehrfachzahlung, Skonto
- Excel -> Ein- und Ausgang getrennt, Kategorien, Vorsteuer und USt
- Buchhaltung vorbereiten -> Dubletten, Fehlendes, offene Posten, Mahnentwürfe, Steuerpaket

**_Tech**
- Entwicklung -> Claude Code (Plan-Modus, CLAUDE.md, Tests)
- KI -> Ollama lokal (z. B. qwen2.5), Claude API nur mit synthetischen Daten
- Texterkennung -> XML und PDF-Text zuerst, Tesseract zuletzt
- Backend -> Python (pandas, rapidfuzz)
- Datenbank -> SQLite, gekapselt, später PostgreSQL möglich
- Excel / Oberfläche -> openpyxl / Streamlit
- Belege -> schreibgeschützter Ordner außerhalb des Projekts

**_Module**
- M1 Eingangsrechnungen -> Summen, § 14 UStG, Dubletten, Ampel, SKR03/04-Vorschlag
- M2 Zahlungen -> exakt, unscharf, Sonderfälle, LLM nur für den Rest -> sicher / Vorschlag / offen
- M3 Offene Posten -> Kreditoren/Debitoren, nicht fällig, 1–30, 31–60, über 60 Tage, Saldoabgleich, Mahnentwurf
- M4 Steuerpaket -> Steuer je Zeitraum und Satz, Auffälligkeiten, Checkliste, keine Steuerberatung
- M5 Export -> Excel nur aus der Datenbank

**_Grundprinzip**
- Code rechnet -> KI liest und formuliert
- Agent schlägt vor, bucht nie -> Mensch prüft alles

**_Excel**
- Blätter -> Eingang, Ausgang, Zuordnungen, OP-Liste, Monatsübersicht, Auffälligkeiten
- Spalten nach bisheriger Vorlage, Excel ist nicht die Datenbank

**_Prüfung**
- Pflichtangaben fehlen -> rot/gelb
- Dubletten -> Nummer + Lieferant oder Betrag + Datum
- Steuer unklar -> Netto + USt ≠ Brutto, Satz passt nicht
- Zahlung unklar -> Vorschlag mit Begründung
- Freigaben -> manuell in Streamlit, protokolliert

**_DSGVO**
- Namen, Adressen, IBANs -> personenbezogen, auch lokal
- Lokal löst -> keine Cloud-Weitergabe, kein AVV, kein Drittlandtransfer
- Offen -> Zugriffsschutz, Verschlüsselung (FileVault), Löschkonzept, Art. 30, Art. 32, Auskunft/Löschung
- Vor LLM-Aufruf -> pseudonymisieren, danach zurückübersetzen
- Cloud-KI mit Echtdaten -> erst nach AVV, Datenschutzprüfung, Chef-Freigabe
- Keine echten Belege in private KI-Accounts oder Claude Code (!)
- API-Keys und .env -> nie in Code, Logs, Commits

**_GoBD**
- Anforderung -> unveränderbar, nachvollziehbar, aufbewahrt (Belege 8 Jahre, Bücher 10 Jahre)
- Lücken im Plan -> Änderungsschutz, Verfahrensdoku, Backup/Archiv, Zugriff für Betriebsprüfung
- KI-Ergebnisse -> Modellversion, Prompt, Freigabe speichern
- Audit-Tabelle -> wer, wann, was, Freigabe
- Logs ohne Rechnungsinhalte, Aufbewahrungspflicht bleibt beim Betrieb

**_Vor dem Pilot (Echtdaten)**
- Hash pro Beleg, Audit-Tabelle
- Originale schreibgeschützt + Backup
- Verschlüsselung + Zugriffsschutz
- Abstimmung mit Chef, Klärung mit Steuerberater und Datenschutz

**_Messung**
- Vorher -> Zeit und Fehler (20 Rechnungen, 25 Zahlungen)
- Test -> Trefferquote je Modul, Ollama gegen Claude
- Pilot -> 2–4 Wochen parallel, dann vergleichen

**_Ausbau (nach Pilot)**
- PostgreSQL, Server-Speicher
- Cloud-OCR/KI nur mit AVV und Freigabe
