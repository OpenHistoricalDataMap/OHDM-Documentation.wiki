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