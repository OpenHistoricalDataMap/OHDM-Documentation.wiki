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

Lets summarize:
* Geographic objects are things that have a footprint on earth.
* Geographic objects have a geometry.
* A geometry describes a geographic object
* Relations between geographic objects and geometry can change over time. That makes up history.

We are going to describe the tables of the OHDM data model.
(Note, that model is used for OHDM editors and is source for
the rendering data base. The [rendering data base](Rendering-data-base) is 
optimized
for it use by [GeoServer](http://geoserver.org/).)

## OHDM tables

### geoobjects
All geographic objects (which ever existed) are stored in that 
table.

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
<td>name</td><td>character varying</td><td>Each object has got a name. (We are going to
introduce mulitlingual aspects into OHDM.. in a subsequent edition.</td>
</tr>
<tr>
<td>classification_id</td><td>bigint</td><td>It a foreign key that refers to an entry in the classification table.
That table names all possible [classes of geographic object](OSM-Import-Rules), like _highways, rivers_ etc.</td>
</tr>
<tr>
<td>source_user_id</td><td>bigint</td><td>Foreing key: refers to external users table that keeps information about
source of those information. Might be people or organizations.</td>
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