Derzeit wird am verschiedenen Ecken gerarbeitet und verteilen sich auf verschiedene Module in
verschiedenen Studiengängen. Hier ist eine kleine Übersicht der Aktivitäten:

# Sommersemester 2015

***

**Pavel Bayburtyan** (pbayburtyan) und **Alexander Sokolov** (Osokol)

**Task-Beschreibung**

In OHDMAndroidEditor muss die Möglichkeit der Offline-Nutzung anbieten. Dafür muss eine `DownloadActivity` implementiert werden. Die Activity wird über Menu zugänglich sein. Der User erhält die Möglichkeit, die Region, die er offline nutzen möchte, auszuwählen und Download starten.

Donloadvorgang wird mithilfe von `DownloadManager` implementiert werden. Der User muss über den Downloadfortschritt benachrichtigt werden. Dafür wird `AsyncTask` verwendet. Außerdem vermuten wir, dass wir eine Art `FileManager` noch implementieren müssen. 

***
**[Niclas Jagoda](https://github.com/s0534410)**<br/> Weiterentwicklung und technischer Support des Android Editors sind (im Rahmen des "Independet Course Work") dieses Semester meine Aufgabenbereiche.

**Aufgabenbereiche:**
- technischer Support für neue Entwickler/-innen 
- Anzeigen und Bearbeiten von existierenden Geometrien 

***

**[Alexander Czyrny](https://github.com/a-czyrny)**<br/> Ich bin dieses Semester zuständig für die Transformation und Georeferenzierung von Karten die als Rastergrafiken vorliegen.

**Aufgabenbereiche:**
- Zuschnitt (Reduzierung des Materials auf den reinen Kartenbereich) und Rotation (Korrektur von "schiefen" Scanns)
- Verortung deckungsgleicher Punkten mit Referenzkarte
- Entzerrung der Karte mit passenden Algorithmus (Linear, Helmert, Polynomial 1/2/3, Thin Plate Spline, Projektiv)
- Einbindung und Darstellung der georeferenzierten Karten auf dem GeoServer

***

**Tommy Ball**<br/> Ich arbeite am OpenLayers Editor für den Browser

**In diesem sollen:**
- Vorhandene Geometrien gesucht und ausgwählt werden (mithilfe der API von David Hadizadeh)
- gefundene Geometrien eingezeichnet werden
- Gültigkeit (von-bis) und Tags gewählter Geometrien geändert werden


**In diesem könnten:**
- Daten von neuen Geometrien (Koordinaten, Tags ...) eingelesen werden

***

**[David Hadizadeh](https://github.com/davidhadizadeh)**<br/> Ich arbeite dieses Semester weiter an der API (AI Master 3. Semester - Forschungsprojekt B).

**Geplante Aufgabenbereiche:**
- Anpassung des im letzten Semester entstandenen Authentifizierungs-Webservices
- Verknüpfung der API mit der Authentifizierung (Account + Token wird auf Website generiert, API prüft und gewährt Lese/Schreib-Rechte)
- Erstellung von Unit-Tests
- Aufbereitung der API für das kommende Semester (Anleitung zur Einarbeitung da ich voraussichtlich nächstes Semester nicht mehr an der API arbeiten werde)
- Orte in der Nähe (Geometrien liefern), Prototyp davon entstand im letzten Semester -> nicht praktikabel
- Anpassung der API an die neue Datenbank (siehe Änderungen der Datenbank Anfang des Semesters)
- Auslieferung von Tile-URLs zu Zeiträumen (für die JavaScript-Animation)

**Fertig gestellt:**
- Anpassung des im letzten Semester entstandenen Authentifizierungs-Webservices
- Orte in der Nähe -> Erklärung findet sich in nächster Dokumentations-Version (PDF). Tests auf OHDM-Daten stehen noch aus
- Anpassung der API an die neue Datenbank

***

**Adrian Franken** <br/>
Dieses Semester arbeite ich an der Kartendarstellung und Ausgabe des Geoservers/Geowebcache und werde diese weiter optimieren.

**Geplante Aufgabenbereiche:**
- arbeiten an den styled-layer-descriptoren für das Rendering
- generieren der sql views um jedes einzelne Objekt aus der db thematisch einzeln zu rendern
- logische Aufteilung der Zoomstufen, wann welche Objekte gerendert werden sollen
- Areale/Bereiche thematisch eingrenzen und rendern
- Zeiten definieren um weitere Rendering Prozesse zu generieren
- Struktur herstellen um Hirarchie der styled-layer-descriptoren zu erstellen und somit ein arbeiten im Team an den sld's zu ermöglichen

*** 

**Viktor Schneider (s0538316)**<br/>

# Anzeigen der Icons 

Wenn der Benutzer ein Objekt erstellt und speichert, werden diese als JSON an den Server verschickt.
Dabei kann man selbstdefinierte Attribute mit schicken. Durch diese Attribute können dann die Icons mit auf die Karte gerendert werden. Meine Ziel ist es local auf dem Gerät die Icons anzeigen zu lassen. 
Der Benutzer wird sich dann eines aussuchen können.
Die Icons kommen von OSM und auch die Key/Value [Normung](https://wiki.openstreetmap.org/wiki/Map_Features#Building). 


***

**Lucas Solcher** <br/>
Ich arbeite am GPS-Tracking für den Android-Editor.

**In diesem sollen:**
- Wege abgelaufen werden und bei aktiviertem GPS gespeichert werden
- Abgelaufene Wege benannt werden können

***

**[thsc42](https://github.com/thsc42)**<br/> Ich versuche die Fäden zusammen zu halten und Hardware für einen weiteren Server zu besorgen, der vor allem einmal über viel Plattenplatz verfügt.

***

# Wintersemester 2014/15
<ul>
<li>
<a href="http://hadizadeh.de/ohdm/">OHDM Web API</a>
</li>
<li>
<a href="http://141.45.94.68/mapserver/">UMN MapServer</a>
</li>
<li>
<a href="http://ohsm.f4.htw-berlin.de:8080/ohdm/">GeoServer FB4 Server</a>
</li>
<li>
<a href="http://141.45.94.68:8080/geoserver/gwc/demo/OHDM:OHDM%20Berlin?gridSet=EPSG:3857%20%28Mercator%29&format=image/png">GeoServer Cluster (hadoop5) - Nur aus dem HTW-Netz erreichbar!</a>
</li>
</ul>