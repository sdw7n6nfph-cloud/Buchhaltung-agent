Wo ein KI-Agent in Ihrer Buchhaltung am meisten bringt
Ihr Engpass ist nicht die Menge der Räder. 30 Räder im Monat schafft das Backoffice von Hand. Der Aufwand liegt in der Vollständigkeit und Richtigkeit pro Rahmennummer: Ankaufbeleg, Steuerkennzeichen, Werkstattkosten, Verkaufsbeleg, § 25a-Marge und Zahlungseingang müssen zusammenpassen. Das sind viele kleine Prüfungen, und ein Fehler wird erst beim Steuerberater oder bei der Betriebsprüfung sichtbar. Dafür eignen sich Agenten gut.

Ranking nach Nutzen
RANG
EINSATZBEREICH
NUTZEN
RISIKO
AUFWAND
1	
Rahmennummer-Akte und Monatsabschluss-Check (Abschnitte 1, 3, 4, 7)	
sehr hoch	
niedrig, wenn der Agent nur prüft und vorschlägt	
mittel
2	
Belegeingang und Vorkontierung (Rechnungen, E-Rechnungen, Ankaufbelege, Zahlungsanbieter-Abrechnungen)	
hoch	
mittel	
mittel
3	
Zahlungsabstimmung (PayPal, Klarna, Ratenfinanzierung, Geldtransit, offene Posten Leasinggeber)	
hoch	
niedrig	
mittel bis hoch (Datenzugang)
4	
Fristen- und Compliance-Wächter (E-Rechnung, OSS-Grenze 10.000 €, Zusammenfassende Meldung, Inventur, Aufbewahrung)	
mittel	
sehr niedrig	
niedrig
5	
Mahnwesen und Standtage-Report	
mittel	
niedrig	
niedrig
✗	
Buchen, Zahlungen freigeben, Steuerentscheidungen	
–	
hoch	
nicht automatisieren


Empfehlung: Agent 1 als Start
„Rahmennummer-Controller" mit diesen Aufgaben:

Vollständigkeitsprüfung je Rahmennummer.
Kein Verkauf ohne Ankauf.
Fehlt ein Beleg, der Eigentumsnachweis oder der Kaufvertrag beim Privatankauf?
Fehlt die Übergabebestätigung beim Dienstrad?
Steuerkennzeichen prüfen.
Passen Regelsteuer, § 25a und EU-Erwerb zum Beleg?
Beispiel: Ein EU-Rad mit steuerfreier Lieferung darf nicht nach § 25a verkauft werden.
Beispiel: Eine § 25a-Rechnung darf keine USt ausweisen und braucht den Hinweistext.
§ 25a-Marge berechnen. USt = (VK − EK) × 19/119, einzeln je Rad und nie negativ. Das ist reine Rechnerei, bei der ein Agent kaum Fehler macht.
Drei-Wege-Abgleich. Bestellung, Wareneingang und Rechnung werden verglichen. Abweichungen gehen als „nicht zahlen" an den Geschäftsführer.
Monatsliste bis zum 5. Der Agent erstellt die Kontrollliste für den Steuerberater: offene Punkte, Standtage über der Grenze, Rahmennummern ohne Marge oder mit negativer Marge.
Frühwarnung. Er meldet Auffälligkeiten wie Doppelrechnungen, Räder mit Standzeit oder fehlende Gutschriftbezüge bei Retouren.
Warum dieser Start?

Er trifft Ihr Kernrisiko: die Differenzbesteuerung und die Rückverfolgbarkeit.
Er braucht nur lesenden Zugriff auf Warenwirtschaft und Beleglisten, keinen Zugriff auf die Bank oder DATEV-Buchungen.
Er entlastet das Backoffice direkt und ist leicht zu testen. Sie können ihn mit den Daten der letzten drei Monate gegen die Ergebnisse des Steuerberaters prüfen.
Agent 2 und 3 als Ausbau
Agent 2 (Belege und Vorkontierung): Er liest Rechnungen und E-Rechnungen (XRechnung/ZUGFeRD), erkennt Lieferant, Betrag, Steuersatz und Rahmennummer und schlägt Konto und Steuerschlüssel vor. Das Backoffice bestätigt. Der Steuerberater bucht weiter selbst. Das hilft auch bei der E-Rechnung ab 2027.
Agent 3 (Abstimmung): Er gleicht Zahlungsanbieter-Abrechnungen mit Umsatz, Gebühr und Auszahlung ab und macht Vorschläge für die Zuordnung offener Posten bei Leasinggebern.
Was der Agent nicht tun sollte
Nicht buchen oder Zahlungen auslösen. Das Vier-Augen-Prinzip bleibt bestehen.
Keine steuerlichen Grundsatzentscheidungen treffen, etwa zur Versicherungsteuer bei Garantiepaketen oder zur Umsatzgrenze. Er soll nur eskalieren.
Ausweisdaten privater Verkäufer nur minimal verarbeiten. Das ist ein Datenschutzthema (DSGVO).
Auffälligkeiten in Ihren Angaben
Konten: Die SKR03-Zuordnung (3400, 3425, 3200) und die Konten für § 25a sollte der Steuerberater bestätigen, bevor der Agent sie als Regeln nutzt.
E-Rechnung: Wenn Sie 2026 über 800.000 € liegen, gilt die Pflicht ab 2027 für B2B-Rechnungen. Der Agent kann dann gleich prüfen, ob Ihre ausgehenden Rechnungen an Leasinggeber das richtige Format haben.
Durchschnittspreis: Die 2.200 € sind eine Annahme. Für den Agenten brauchen Sie echte Werte aus der Warenwirtschaft.
Fragen, damit ich den Agenten konkret ausarbeiten kann
Welche Warenwirtschaft nutzen Sie, und kann sie Daten exportieren oder hat sie eine Schnittstelle (CSV, API)?
Wo sollen Agent und Daten laufen? Zur Wahl stehen eine KI-Plattform wie diese hier mit Wissensbasis, ein Workflow-Tool wie n8n, oder eine Lösung direkt im DATEV-Umfeld.
Sollen wir mit Agent 1 starten? Dann schreibe ich als Nächstes den Systemprompt, die Prüfregeln als Checkliste, das Eingabe- und Ausgabeformat und einen Testplan.








