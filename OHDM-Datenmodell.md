The following sketch of the data model is going to be redrawn to satisfy
standards. Take it as a sketch right now:

![OHDM Datenmodell](http://www.sharksystem.net/ohdm/OHDM_Datenmodell.png)

# Principle
OHDM distinguishes between _geometry_ and _geographic objects_.
We store objects in OHDM which have a footprint on mother earth.
Those object have got a *geometry*. That describes e.g. shape and 
position of theat object. The *geographic object* has more features, though.

It has a name. It can be classified. An object can be e.g. a highway, a 
building, a river or just a stop of a bus in public transport.

A classification can change, though. A residential way can become a larger highway.
A building can change its usage. Sometimes a cloister becomes a school. Sometimes
a universities a lodged into a building that used to be a factury. Sometime,
even[highly militarized borders become a park](https://www.bund.net/index.php?id=21228).

A geometry describes shape, position of something that has a footprint on mother earth.

Each geographic object is described by a geometry. A geometry describes aspects of a
geographic object. A geometry can describe several geographic objects when time is passing
by as to be seen with the cloisture.

A geographic object can change geometry. A building can be extended. Offices of a company
can change their position. We assume those offices the _same_ geographic object with 
a changed geometry.

An obelisk can be found in the centre of Paris. That obelisk wath brought from Egypt in
19. century. The object (geographic object) is the same. Its geometry (position) has
changed.

In OHDM wird zwischen **geografischen Objekten** und deren **Geometrie** unterschieden.

Ein geografisches Objekt ist etwas, das zu ein bestimmten Zeit auf der Erde verortet werden kann.
Nehmen wir als Beispiel unsere Hochschule für Technik und Wirtschaft (HTW) in Berlin. Sie ist ein
geografisches Objekt. Die HTW Berlin hat mehrer Gebäude, z.B. auf dem Campus Wilhelminenhofstraße.
Viele Arbeiten an OHDM finden tatsächlich in den Laboren und Seminarräumen im Gebäude C statt.

Das Gebäude lässt sich mittels einer Geometrie darstellen - konkret einem Polygon. In OHDM werden die Punkte des Polygons mit Koordinaten (Länge, Breite) des geografischen Systems, konkret WGS84, beschrieben.

Es existiert eine Beziehung zwischen dem geografischen Objekt HTW/Wilhelminenhofstraße/Gebäude C und dessen Geometrie. Diese Beziehung ist zeitlicher Natur. Man kann sagen: Seit dem Jahr 2012 ist in dem Gebäude - beschrieben durch seine Geometrie - die HTW Berlin. Vor Jahren war das gleiche Gebäude aber Teil des Kabelwerkes Oberspree. Die Geometrie hat sich seitdem nicht verändert, wohl aber das geografische Objekt.

Geografische Objekte haben oft Beziehungen zu vielen Geometrien: die HTW umfasst mehrere Campi auf denen eine Anzahl von Gebäuden steht. Geografische Objekte können aber auch weitere geografische Objekte beinhalten: Wollte man die Verwaltung des Landes Berlins beschreiben, so umfasst diese mehrere Senatsverwaltungen, die wiederum eine Reihe von Gebäuden umfassen.

Es ist also festzuhalten:
* Geografische Objekte sind Dinge, die auf der Erde lokalisiert werden können
* Geografischen Objekten lässt sich (wenigstens) eine Geoemtrie zuordnen
* Geometrien lassen sich geografische Objekten zuordenen
* Die Beziehung zwischen Geometrie und geografischem Objekt ist immer zeitlicher Natur

Im folgenden werden die Tabellen beschrieben, die dieses Prinzip in der OHDM-DB umsetzen.

## Tabellenstruktur OHDM

### geographic_objects
Diese Tabelle beinhaltet die geografischen Objekte von OHDM.

<table border="1">
<tr>
<th>Name</th>
<th>Type</th>
<th>Bedeutung</th>
</tr>
<tr>
<td>id</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>id_external_sources</td><td>bigint</td><td>Verweis auf eine Externe Quelle, wenn die Daten denn importiert wurden</td>
</tr>
<tr>
<td>id_source</td><td>bigint</td><td>Konkrete ID in der externen Quelle, wenn vorhanden</td>
</tr>
<tr>
<td>timestamp</td><td>timestamp</td><td>Zeitpunkt des Anlegens dieses Eintrags</td>
</tr>
<tr>
<td>attributes</td><td>hstore</td><td>zeitlich unveränderliche Attribute des Geoobjektes</td>
</tr>
</table>

Missing: Referenz auf Erzeuger des Eintrags.

### geographic_tag
geographic_tag beinhaltet Tags, die Eigenschaften von Geoobjekten beschreiben. Diese 
Eigenschaften sind zeitlich begrenzt.

**geographic_tag**
<table border="1">
<tr>
<th>Name</th>
<th>Type</th>
<th>Bedeutung</th>
</tr>
<tr>
<td>id</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>key</td><td>character varying(256)</td><td>Key / Name</td>
</tr>
<tr>
<td>value</td><td>text</td><td>Value</td>
</tr>
<tr>
<td>id_geographic_objects</td><td>bigint</td><td>Fremdschlüssel des geografischen Objekts zu dem der Tag gehört</td>
</tr>
<tr>
<td>valid_since</td><td>date</td><td>gültig von</td>
</tr>
<tr>
<td>valid_until</td><td>date</td><td>gültig bis</td>
</tr>
<tr>
<td>valid_since_offset</td><td>date</td><td>Offset für den Zeitpunkt "gültig von"</td>
</tr>
<tr>
<td>valid_until_offset</td><td>date</td><td>Offset für den Zeitpunkt "gültig bis"</td>
</tr>
</table>

### geographic_blob / geographic_blob_dates
Blobs dienen der zeitlichen Zuordnung von Daten zu einem 

<table border="1">
<tr>
<th>Name</th>
<th>Type</th>
<th>Bedeutung</th>
</tr>
<tr>
<td>id_geographic_blob</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>key</td><td>character varying(256)</td><td>Key / Name</td>
</tr>
<tr>
<td>value</td><td>bytea</td><td>Values</td>
</tr>
<tr>
<td>attributes</td><td>hstore</td><td>Attributes für den Key</td>
</tr>
</table>

**geographic_blob_dates**

<table border="1">
<tr>
<th>Name</th>
<th>Type</th>
<th>Bedeutung</th>
</tr>
<tr>
<td>id_geographic_blob_dates</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>id_geographic_blob</td><td>bigint</td><td>Fremdschlüssel in Blob-Tabelle</td>
</tr>
<tr>
<td>id_geographic_objects</td><td>bigint</td><td>Fremdschlüssel in Geografic Object Tabelle</td>
</tr>
<tr>
<td>valid_since</td><td>date</td><td>gültig von</td>
</tr>
<tr>
<td>valid_until</td><td>date</td><td>gültig bis</td>
</tr>
<tr>
<td>valid_since_offset</td><td>date</td><td>Offset für den Zeitpunkt "gültig von"</td>
</tr>
<tr>
<td>valid_until_offset</td><td>date</td><td>Offset für den Zeitpunkt "gültig bis"</td>
</tr>
</table>

### public.geographic_geom_dates
Es gibt eine Reihe von Geometrie-Typen, die in unterschiedlichen Tabellen gespeichert werden. Diese
Tabelle stellt die zeitliche Beziehung zwischen geografischen Objekten und Geometrien dar. Diese Tabelle
kann in zwei Richtungen ausgewertet werden. Anhand der Tabelle können Geometrien ermittelt werden, die
ein geografisches Objekt zu einer bestimmten Zeit ausmachen, z.B.: Zeige die Gebäude (Geometrien) der HTW Berlin im Jahr 2010 an.

Umgekehrt kann man aber ermitteln, welches Objekt zu einer Geometrie zu einer bestimmten Zeit gehört, 
z.B.: Was war in diesem Gebäude (Geometrie) im Jahr 2010?

Die Tabelle erlaubt aber auch die Zuordnung geografischer Objekte zueinander. Das eignet sich für
Untereinheiten gut. Die Senatsverwaltung für Wissenschaft etc. in Berlin kann als geografisches Objekt
beschrieben werden. Sie ist aber auch Teil der gesamten Verwaltung von Berlin. Letztere kann damit als Geoobjekt beschrieben werden, das aus vielen Geoobjekten besteht.

<table border="1">
<tr>
<th>Name</th>
<th>Type</th>
<th>Bedeutung</th>
</tr>
<tr>
<td>id</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>id_multipoint_geom</td><td>bigint</td><td>Fremdschlüssel Point-Tabelle</td>
</tr>
<tr>
<td>id_multilinestring_geom</td><td>bigint</td><td>Fremdschlüssel Linestring-Tabelle</td>
</tr>
<tr>
<td>id_multipolygon_geom</td><td>bigint</td><td>Fremdschlüssel in Polygone-Tabelle</td>
</tr>
<tr>
<td>id_geographic_object_target</td><td>bigint</td><td>Fremdschlüssel in Geografic Object Tabelle auf das referenzierte geografische Objekt</td>
</tr>
<tr>
<td>id_geographic_object_source</td><td>bigint</td><td>Fremdschlüssel in Geografic Object Tabelle auf das referenzierende geografische Objekt</td>
</tr>
<tr>
<td>valid_since</td><td>date</td><td>gültig von</td>
</tr>
<tr>
<td>valid_until</td><td>date</td><td>gültig bis</td>
</tr>
<tr>
<td>valid_since_offset</td><td>date</td><td>Offset für den Zeitpunkt "gültig von"</td>
</tr>
<tr>
<td>valid_until_offset</td><td>date</td><td>Offset für den Zeitpunkt "gültig bis"</td>
</tr>
</table>

### multipoint_geom

<table border="1">
<tr>
<th>Name</th>
<th>Type</th>
<th>Bedeutung</th>
</tr>
<tr>
<td>id_multipoint_geom</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>multipoint_geom</td><td>geometry</td><td>Multipoint</td>
</tr>
<tr>
<td>changed_timestamp</td><td>timestamp</td><td>Letzte Änderung</td>
</tr>
</table>

### multilinestring_geom

<table border="1">
<tr>
<th>Name</th>
<th>Type</th>
<th>Bedeutung</th>
</tr>
<tr>
<td>id_multilinestring_geom</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>multilinestring_geom</td><td>geometry</td><td>Multilinestring</td>
</tr>
<tr>
<td>changed_timestamp</td><td>timestamp</td><td>Letzte Änderung</td>
</tr>
</table>

### multipolygon_geom

<table border="1">
<tr>
<th>Name</th>
<th>Type</th>
<th>Bedeutung</th>
</tr>
<tr>
<td>id_multipolygon_geom</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>multipolygon_geom</td><td>geometry</td><td>Multipolygone</td>
</tr>
<tr>
<td>changed_timestamp</td><td>timestamp</td><td>Letzte Änderung</td>
</tr>
</table>

### geometrycollection_geom (Tabelle ist unklar - entfernen?)

<table border="1">
<tr>
<th>Name</th>
<th>Type</th>
<th>Bedeutung</th>
</tr>
<tr>
<td>id_geometrycollection_geom</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>geometrycollection_geom</td><td>bigint</td><td>Geometriecollection</td>
</tr>
<tr>
<td>changed_timestamp</td><td>timestamp</td><td>Letzte Änderung</td>
</tr>
</table>