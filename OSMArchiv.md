Ziel ist jährliche Import von OSM Daten in die OHDM - Datenbank. Es existiert eine Alphaversion.

[Hier](https://github.com/OpenHistoricalDataMap/OSMImportUpdate/projects) klicken für die laufenden 
Teilprojekte. Sie können dort gern mitmachen.

## neue Teilprojekte
* <b>OSM-Update</b> implementieren: 
Aktuell existiert ein OSM-Import. Wir können also die OSM-Daten in die OHDM-Datenbank einbringen. Update bedeutet,
dass einmal im Jahr die Daten in OHDM eingefügt werden, die in OSM im letzten Jahr hinzugekommen sind. Außerdem ist
die Gültigkeit der weiterhin existierenden Geometrien zu erhöhen. Der Update-Prozess ist als Algorithmus beschrieben.
Es läuft auf das Schreiben einiger komplexer SQL-Statements hinaus, die zu wesentlichen Teilen auch bereits existieren.
Das Schreiben der SQL-Anweisungen ist nicht kompliziert. Komplizierter ist es eher zu testen, ob die Implementierung korrekt ist. An sich keine schwere Aufgabe, es werden sogar nur sehr wenige Codezeilen entstehen. Man muss nur sehr konzentriert
arbeiten und Freude an der Arbeit mit großen Datenmengen mitbringen, daher Schwierigkeit (Skala 1.. einfach, 3. schwer): 2

## Code
[Hier](https://github.com/OpenHistoricalDataMap/OSMImportUpdate)