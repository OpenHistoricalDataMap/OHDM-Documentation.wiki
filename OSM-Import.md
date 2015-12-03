# Code
<a href="https://github.com/OpenHistoricalDataMap/osmimport">Sourcecode des Imports auf GitHub</a>

# Links
<ul>
<li>
<a href="http://wiki.openstreetmap.org/wiki/Planet.osm/full">OSM Wiki -- planet.osm Tools</a>
</li>
<li>
<a href="http://download.geofabrik.de/europe/germany.html">OSM-Files für Deutschland</a>
</li>
</ul>

# Importer 2
Es gibt einen <a href="https://github.com/OpenHistoricalDataMap/osmimporter2">zweiten Importer</a> für OSM-Daten.

# Algorithmus
## Initialer Import / Update
Achtung: Das ist ein Skizze des Algorithmus - wir arbeiten dran...

Wir setzen eine Datenbank auf, im folgenden OSM-ImportDB mit folgenden Tabelle:
### OSM Import DB Tabellen
**Nodes**
<table border="1">
<tr>
<th>Name</th>
<th>Type</th>
<th>Bedeutung</th>
</tr>
<tr>
<td>ID</td><td>PRIMARY KEY</td><td>primary key</td>
</tr>
<tr>
<td>Long</td><td></td><td>Longitude</td>
</tr>
<tr>
<td>Lat</td><td></td><td>Latitude</td>
</tr>
<tr>
<td>Tags</td><td>Referenz zu einer Tag-Tabelle oder hstore</td><td>enthält alle Tags, die im OSM-File gefunden werden.</td>
</tr>
<tr>
<td>OHDM-Geom-ID</td><td>Fremdschlüssel</td><td>ID der Geometrie (kann nur ein Punkt sein), die in OHDM gespeichert wurde - kann leer sein.</td>
<tr>
<td>OHDM-Object</td><td>Fremdschlüssel</td><td>Verweis auf OHDM Objekte, dass wegen des Imports in OHDM angelegt wurde (kann leer sein).</td>
</tr>
<tr>
<td>valid</td><td>boolean</td><td>Wird beim Update benötigt, um zu prüfen, ob ein Element in OSM seit dem letztem Update gelöscht wurde</td>
</tr>
</table>

**Ways**
<table border="1">
<tr>
<th>Name</th>
<th>Type</th>
<th>Bedeutung</th>
</tr>
<tr>
<td>ID</td><td>PRIMARY KEY</td><td>primary key</td>
</tr>
<tr>
<td>NodeIDs</td><td>hstore ?</td><td>Liste aller Node-ID aus OSM-File, die den Way beschreiben - als hstore beschreiben oder aber weitere Tabelle anlegen, die Zugehörigkeit Nodes zu Ways speichert.</td>
</tr>
<tr>
<td>Tags</td><td>s.o.</td><td>s.o.</td>
</tr>
<tr>
<td>OHDM-Geom-ID</td><td>Fremdschlüssel</td><td>ID der Geometrie, die in OHDM gespeichert wurde - kann leer sein.</td>
<tr>
<td>OHDM-Geom-Type</td><td></td><td>Typ der Geometrie in OHDM (Linestring, Polygone)</td>
</tr>
<tr>
<td>OHDM-Object</td><td>Fremdschlüssel</td><td>Verweis auf OHDM Objekte, dass wegen des Imports in OHDM angelegt wurde (kann leer sein).</td>
</tr>
<tr>
<td>valid</td><td>boolean</td><td>Wird beim Update benötigt, um zu prüfen, ob ein Element in OSM seit dem letztem Update gelöscht wurde</td>
</tr>
</table>

**Relations**
<table border="1">
<tr>
<th>Name</th>
<th>Type</th>
<th>Bedeutung</th>
</tr>
<tr>
<td>ID</td><td>PRIMARY KEY</td><td>primary key</td>
</tr>
<tr>
<td>IDs</td><td>hstore ?</td><td>Liste aller Node- und Way-IDs aus OSM-File, die die Relation beschreiben - als hstore beschreiben oder aber weitere Tabelle anlegen, die Zugehörigkeit Nodes / Ways zur Relation speichert.</td>
</tr>
<tr>
<td>Tags</td><td>s.o.</td><td>s.o.</td>
</tr>
<tr>
<td>OHDM-Object</td><td>Fremdschlüssel</td><td>Verweis auf OHDM Objekte, dass wegen des Imports in OHDM angelegt wurde (kann leer sein).</td>
</tr>
<tr>
<td>valid</td><td>boolean</td><td>Wird beim Update benötigt, um zu prüfen, ob ein Element in OSM seit dem letztem Update gelöscht wurde</td>
</tr>
</table>

# Initialer Import

## Ansatz, basierend auf OSM-File

1. Alle Informationen einer Node werden in die Node-ImportDB übertragen.
2. Alle Informationen eines Way werden in die Ways-ImportDB übertragen.
3. Alle Informationen eines Relations werden in die Relations-ImportDB übertragen. Damit ist das Parsen beendet.

4. Für alle Einträge in _Nodes_, die Tags enthalten: 
a) Erzeuge ein Geografisches Objekt in OHDM.
b) Erzeuge eine Geometrie in OHDM.
c) Erzeuge einen Eintrag in <Geometrie>-Zeit-Objekt-Tabelle mit aktuellem Datum und unendlichem Endedatum, die Objekt und Geometrie in Relation setzen.
d) Speichere alle Tags in Tags-Tabelle und setze Objekt mit den Tags in Relation (via Tag-Zeit-Objekt-Tabelle)
e) Speichere OHDM-Objekt ID in _Nodes_ Tabelle.

5. Für alle Einträge in Ways:
Schritte analog zu 4 a) - e)

6. Für alle Einträge in Relations:
a) Erzeuge ein OHDM-Objekt.
b) Setze neues OHDM Objekt in Relation zu den anderen OHDM-Objekten, die basierend auf den Nodes / Ways bereits erzeugt wurden.
c) analog zu 4 d) - e)

Damit ist der initiale Import beendet.

## Konkrete implementierung

*Vorbedingung:* Die Zwischendatenbank enthält OSM-Daten

Der Import ist über eine Pipeline organisiert, die von allen OSM-Objekten (Nodes mit Tags, Ways und Relations) durchlaufen wird. Einige Pipeline-Stages behandeln je nach angegebener Prozessbedingung nur bestimmte Objekte. Alle ankommenden Objekte, für die die Prozessbedingung nicht gilt, werden unbehandelt an die nächste Stage weitergeleitet.

###Auslesen der OSM-Objekte

#### 1. OSM-IDs auslesen

Das Auslesen der OSM-IDs hängt von der Art der zu verarbeitenden Objekte ab. Die Folgenden Unterpunkte dienen alle als Einstieg in die Verarbeitungspipeline.

##### 1.1 Node-IDs auslesen

Für den Node-Import werden zunächst alle Node-Ids inklusive der Zugehörigen Long-Lat-Werte aus der Zwischen-Datenbank ausgelesen. Mit den ausgelesenen Daten werden anschließend OHDM-Objekte erzeugt, die die entsprechende Osm-Node-Id und die geografischen Koordinaten enthalten.

##### 1.3 Way-IDs auslesen

Für den Way-Import werden zunächst alle Way-IDs aus der Zwischen-Datenbank ausgelesen. Mit den ausgelesenen IDs werden anschließend leere OHDM-Objekte erzeugt, die ausschließlich die entsprechende Osm-Way-Id enthalten.

##### 1.4 Relation-IDs auslesen
 - TODO -

#### 2. Tags auslesen

*Datenbasis:* OHDM-Objekte mit OSM-IDs

In der 2. Stage werden alle Tags aus der Zwischendatenbank ausgelesen, die zu den in der Pipeline ankommenden OHDM-Objekten gehören. Die ausgelesenen Tags werden den einzelnen OHDM-Objekten zugeordnet und anschließend werden diese zur nächsten Stage weitergereicht.

#### 3. Way-Nodes auslesen

*Prozessbedingung:* OHDM-Objekt ist ein Way

*Datenbasis:* Way-Objekte mit OSM-IDs und Tags

Diese Stage liest alle Nodes aus der Zwischendatenbank aus, die zu den ankommenden Way-Objekten gehören. Jedem Way-Objekt wird eine Node-Liste zugeordnet, aus der später eine Multilinestring- bzw. Multipolygon-Geometrie erzeugt werden kann.

###Datenspeicherung in OHDM

Im Folgenden werden die Pipeline-Stages zur Speicherung der OSM-Objekte in OHDM erläutert.

#### 4. Geo-Objekte erzeugen

*Datenbasis:* OHDM-Objekte mit OSM-IDs

In dieser Stage werden zu den einzelnen OHDM-Objekten geografische Objekte in OHDM angelegt. Die erzeugten Geo-Objekte erhalten eine Gültigkeit vom 1.1.1970 bis zum 1.1.8099 (PgSQL-Maximum). Die neu generierten Geo-Objekt-IDs werden den OHDM-Objekten zugeordnet, diese werden anschließend an die nächste Stage weitergeleitet.

#### 5. Tags speichern

*Prozessbedingung:* Objekt besitzt Tags

*Datenbasis:* OHDM-Objekte mit Geo-Objekt-ID

Hier werden die Tags der OHDM-Objekte in OHDM eingefügt und über die Geo-Objekt-ID mit den Geo-Objekten verknüpft. Die OHDM-Objekte werden unverändert an die nächste Stage weitergeleitet.

#### 6. Nodes Speichern

*Prozessbedingung:* OHDM-Objekt ist ein Node
*Datenbasis:* OHDM-Node-Objekte mit Geo-Koordinaten

Hier werden zu den ankommenden OHDM-Node-Objekten Multipoint-Geometrien in OHDM erzeugt. Die Node-Objekte werden um die entsprechende Geometrie-ID erweitert. Anschließend werden sie zur nächsten Stage weitergeleitet.

#### 7. Linestrings speichern

*Prozessbedingung:* OHDM-Objekt enthält einen Linestring
*Datenbasis:* OHDM-Objekte mit Nodelisten

Hier werden die Multilinestring-Geometrien der OHDM-Objekte in OHDM erzeugt. Die erzeugte Geometrie-ID wird dem OHDM-Objekt zugeordnet, anschließend wird es an die nächste Stage weitergeleitet.

#### 8. Polygone speichern

*Prozessbedingung:* OHDM-Objekt enthält ein Polygon
*Datenbasis:* OHDM-Objekte mit Nodelisten

Hier werden die Multipolygon-Geometrien der OHDM-Objekte in OHDM erzeugt. Die erzeugte Geometrie-ID wird dem OHDM-Objekt zugeordnet, anschließend wird es an die nächste Stage weitergeleitet.

#### 9. Geo-Objekte und Geometrien verknüpfen

*Datenbasis:* OHDM-Objekte mit Geo-Objekt-IDs und Geometrie-IDs

Hier werden Geo-Objekte mit ihren Geometrien in OHDM verknüpft. Dies ist die letzte Pipeline-Stage, der Import der OSM-Objekte ist hiermit abgeschlossen.

# Update basierend auf OSM-File
Überlegungen auf den der folgende Algorithmus beruht:

- Es gibt einen _Update-Tag_ in OHDM. Wir definieren hiermit: Daten in OHDM können nur geändert werden, wenn sie *vor* dem letzten Update Tag entstanden. D.h.: angenommen ein Import fand statt am 1.6.2015.
Danach kann man nur Daten ändern, die *vor* dem 1.6.2015 lagen. Es ist *nicht möglich* Daten einzubringen, die in der Gegenwart und Zukunft von OHDM liegen, das sind alle Zeiten nach dem letzten Import/Update.

- Das impliziert für *OHDM 1.0: OHDM-Daten gelten nicht für die Zukunft. OHMD-Daten sind gültig frühstens bis zum letzten OSM-Import. Die Reichweite in die Vergangenheit ist unbeschränkt.*.

- Mit Geometrien (Nodes, Ways, Relations) in OSM kann in Bezug auf OHDM folgendes geschehen sein:
Sie können
* unverändert geblieben sein,
* komplett neu sein,
* verändert worden sein oder
* gelöscht worden

Aktionen, die sich daraus ergeben sind offensichtlich:
<table>
<tr>
<td>unverändert</td><td>Dauer wird erhöht, d.h. das Gültigkeitsdatum Zuordnung von Geometrie zum geografischen OHDM-Objekt wird verlängert.</td>
</tr>
<tr>
<td>neu</td><td>Hier wird wie im initialen Import gearbeitet: Objekte und Geometrien werden neu angelegt.</td>
</tr>
<tr>
<td>verändert</td><td>Die Gültigkeit der Geometrie zum Objekt wird beendet, d.h. das Endedatum wird festgelegt. Eine neue Geometrie wird angelegt und mit aktuellen Datum mit dem OHDM-Objekt verknüpft.</td>
</tr>
<tr>
<td>gelöscht</td><td>Wie _neu_ - es wird aber keine neue Geometrie angelegt.</td>
</tr>
</table>

Der Update-Algorithmus wird (etwa) wie folgt arbeiten:

1. Valid-Spalte in alle Import-DB Tabelle auf _false_ setzen. Dann läuft der Parser
dreimal durch das OSM-File, um Nodes, Ways und Relations zu parsen - in der Reihenfolge.

2. Node aus OSM - File in ImportDB suchen per OSM-ID. Wenn gefunden: Werte geändert? Gleiche Werte, dann ist die Node _unverändert_. Wenn Wert geändert, dann ist die Node _geändert_. Wenn Node nicht gefunden, dann ist die Node _neu_. Verhalten:
<table>
<tr>
<td>unverändert</td><td>valid auf true setzen.</td>
</tr>
<tr>
<td>geändert</td><td>Hat die Node Tags? Wenn ja: OHDM-Objekt finden. Objekt-Zeit-Geometrie auf beenden. Neue Geometrie anlegen und mit dem OHDM-Objekt verbinden. Analog mit den Tags verfahren. valid auf true setzen.</td>
</tr>
<tr>
<td>neu</td><td>Wie beim initialen Import, s.o. valid auf true setzen.</td>
</tr>
</table>

Nach dem Parser Durchlauf: Für alle Einträge in _Nodes_ mit _valid == false_ gilt: Sie sind im
Zustand _gelöscht_. Verfahren:
<table>
<tr>
<td>gelöscht</td><td>Objekt-Geometrie Relation in OHDM-DB beenden. Eintrag aus der ImportDB löschen.</td>
</tr>
</table>

3. Parsen nach Ways - Verfahren analog zu Nodes.
4. Parsen nach Relation - Verfahren analog zu Nodes.
