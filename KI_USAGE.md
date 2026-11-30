# KI-Einsatz

| Datum | Werkzeug | Zweck | Was wurde übernommen | Wie geprüft |
|---|---|---|---|---|
|10.10.2026|Claude (Anthropic)|Analyse des Modells 02_BIMcollab_Example_ARC.ifc (Wände, Türen, Fenster, Psets, Datentypen)|Befundliste (171 Wände, 2 ohne Length, FireRating als IfcText|Selber im Viewer geprüft|
|12.10.2026|Claude (Anthropic)|AIA-BEP-Matrix U-Wert, IDS-Light (YAML), IDS 1.0|Matrixentwurf, YAML; IDS 1.0 von Hand erstellt|ifc-lite: 171 Wände geprüft, 70 mit IsExternal = True, 0 Mit U-Wert|
|13.10.2026|Claude (Anthropic)|U-Wert Analyse für die Projektwahl|Befunde mit GlobalIDs (70/70 Außenwänden ohne ThermalTransmittance Wert)|Im Viewer geprüft|
|25.10.2026|Claude (Anthropic)|IDS uwert_aussenwand.ids + Skripte|Dateien übernommen|IDS gegen das IDS-1.0 schema validiert, Lauf in ifc-lite selbst durchgeführt|
|02.11.2026|Claude (Anthropic)|Repository MVP v0.1:README, IDSv1.1, aufbau.csv|Repository-Struktur und csv übernommen|Skript mit Kurs-Demodateien gegegeprüft, Test durchlauf mit csv-Datei gemacht|
|30.11.2026|Claude (Anthropic)|Recherche zur Fundstelle des U-Werts für Außenwände|Referenzwert U=0,28 W/(m²K) nach GModG Anlage 1 Nr. 1.1; Hinweis zur Umbennenung GEG zu GModG (29.07.2026)|Nachgeschlagen bzw. nachgelesen und abgeglichen|
|---|---|---|---|---|
