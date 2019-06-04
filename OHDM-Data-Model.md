The following sketch of the data model is going to be redrawn to satisfy
standards. Take it as a sketch right now:

![OHDM Datenmodell](http://www.ohdm.net/publicPictures/OHDM_Datenmodell.png)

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
even [highly militarized borders become a park](https://www.bund.net/index.php?id=21228).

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

OHDM will have several source:
* OSM will be major source for very young history. We are going to make an annual import
of all OSM data
* We are working on extracting geometries from digitized old maps
* Volunteers can add information.

OHDM will keep those source information. There are two tables: external users stores an id and
a reference to source systems. We keep a (growing) list of source systems in another table.

We keep source information on both. geometries and geographic objects.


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
<th>Typ</th>
<th>Description</th>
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
That table names all possible classes of geographic object, like _highways, rivers_ etc.</td>
</tr>
<tr>
<td>source_user_id</td><td>bigint</td><td>Foreing key: refers to external users table that keeps information about
source of those information. Might be people or organizations.</td>
</tr>
</table>

### classification
Each geographic object must be classified. Classification describes type (and subtype) of
the object. Object-classification is a n-1 relation: Each object has onlyl one class but
each class can have multiple objects. Of course, there can be numerous highways but each
object can only be e.g. either a highway or a river.

Classification can change over time. In that case, a new object must be created which
get that new classification. (We had some discussion about that point. That's our
decision).

The table contains classes and subclasses which are actually a subset of OSM 
map features, see [our OSM-Import-Rules](OSM-Import-Rules).

<table border="1">
<tr>
<th>Name</th>
<th>Typ</th>
<th>Description</th>
</tr>
<tr>
<td>classcode</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>class</td><td>character varying</td><td>name of a class of object</td>
</tr>
<tr>
<td>subclass</td><td>character varying</td><td>name of a subclass</td>
</tr>
</table>

### content
OHDM allows to attach arbitrary content to geographic objects.
That table contains the content. Relation between content and object depends on
time of course. There is another table the represents that relationship.

<table border="1">
<tr>
<th>Name</th>
<th>Typ</th>
<th>Description</th>
</tr>
<tr>
<td>id</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>name</td><td>character varying</td><td>a name of that content</td>
</tr>
<tr>
<td>value</td><td>bytea</td><td>Arbitrary content of arbitrary format</td>
</tr>
<tr>
<td>mime type</td><td>character varying</td><td>MIME type of that content</td>
</tr>
</table>

### geoobject_content
That table describes relationsship between content and objects and 
validity in time.

<table border="1">
<tr>
<th>Name</th>
<th>Typ</th>
<th>Description</th>
</tr>
<tr>
<td>id</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>valid_since</td><td>date</td><td>First date that content is valid for that object</td>
</tr>
<tr>
<td>valid_until</td><td>date</td><td>Last date that content is valid for that object</td>
</tr>
<tr>
<td>valid_since_offset</td><td>bigint</td><td>We need an offset to go back in time even before 3.00 b.c. which is the end of date</td>
</tr>
<tr>
<td>valid_until_offset</td><td>bigint</td><td>We need an offset to go back in time even before 3.00 b.c. which is the end of date</td>
<tr>
<td>geoobject_id</td><td>bigint</td><td>Foreign key: Geoobject</td>
</tr>
<tr>
<td>content_id</td><td>bigint</td><td>Foreign key: Content</td>
</tr>
</table>

### url
OHDM allows to attach arbitrary content to geographic objects.
That content can either kept in the OHDM data base or outside.
URL table keeps references to information outside OHDM. The
geoobject_url table represents relationship between geoobject
and those external information.

<table border="1">
<tr>
<th>Name</th>
<th>Typ</th>
<th>Description</th>
</tr>
<tr>
<td>id</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>url</td><td>character varying</td><td>The URL</td>
</tr>
</table>

### url_content
That table describes relationsship between url and objects and 
validity in time.

<table border="1">
<tr>
<th>Name</th>
<th>Typ</th>
<th>Description</th>
</tr>
<tr>
<td>id</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>valid_since</td><td>date</td><td>First date that url is valid for that object</td>
</tr>
<tr>
<td>valid_until</td><td>date</td><td>Last date that url is valid for that object</td>
</tr>
<tr>
<td>valid_since_offset</td><td>bigint</td><td>Offset to go beack to stone age.</td>
</tr>
<tr>
<td>valid_until_offset</td><td>bigint</td><td>Offset to go beack to stone age.</td>
</tr>
<tr>
<td>geoobject_id</td><td>bigint</td><td>Foreign key: Geoobject</td>
</tr>
<tr>
<td>url_id</td><td>bigint</td><td>Foreign key: URL</td>
</tr>
</table>

### external_systems
Each line in this table describe a system that is source of our OHDM data.

<table border="1">
<tr>
<th>Name</th>
<th>Typ</th>
<th>Description</th>
</tr>
<tr>
<td>id</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>name</td><td>geometry</td><td>Systeme name</td>
</tr>
<tr>
<td>description</td><td>geometry</td><td>Brief description</td>
</tr>
</table>

### external_users
Each line describes a user that was source of OHDM data.

<table border="1">
<tr>
<th>Name</th>
<th>Typ</th>
<th>Description</th>
</tr>
<tr>
<td>id</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>userid</td><td>bigint</td><td>Foreign key: user id in that external system (if available)</td>
</tr>
<tr>
<td>username</td><td>character varying</td><td>Username (if available)</td>
</tr>
<tr>
<td>external_system_id</td><td>bigint</td><td>Foreign key to external_system table: id of the external system</td>
</tr>
</table>

### points
The points table contains all geometrical description which descibe a single point.
Each point in that table describe the actual position of at least one geographic
object that was valid at least a single day. In other words: That table _does not_
contain points which are only required to describe a line or polygone. At least
one object can be found that existed on that point and was worth to be stored in
OHDM.

Multipoints are allowed.

<table border="1">
<tr>
<th>Name</th>
<th>Typ</th>
<th>Description</th>
</tr>
<tr>
<td>id</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>point</td><td>geometry</td><td>The point</td>
</tr>
<tr>
<td>source_user_id</td><td>bigint</td><td>Foreing key: refers to external users table that keeps information about
source of those information. Might be people or organizations.</td>
</tr>
</table>

### lines
Similar to points but for lines.
Multilines are allowed.

<table border="1">
<tr>
<th>Name</th>
<th>Typ</th>
<th>Description</th>
</tr>
<tr>
<td>id</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>line</td><td>geometry</td><td>The line</td>
</tr>
<tr>
<td>source_user_id</td><td>bigint</td><td>Foreing key: refers to external users table that keeps information about
source of those information. Might be people or organizations.</td>
</tr>
</table>

### polygones
Similar to points but for lines.
Multipolygones are allowed.

<table border="1">
<tr>
<th>Name</th>
<th>Typ</th>
<th>Description</th>
</tr>
<tr>
<td>id</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>polygone</td><td>geometry</td><td>The polygone</td>
</tr>
<tr>
<td>source_user_id</td><td>bigint</td><td>Foreing key: refers to external users table that keeps information about
source of those information. Might be people or organizations.</td>
</tr>
</table>

### geoobject_geometry
WE have already discussed the temporal relationsship between 
geographic objects and geometries. That table actually 
keeps those information. Each lines describes when that
relationship was true. In other words, it describes when
an object had that shape and position as described by the
geometry.

That table allows also to describe a relationsship between
two _geographic objects_. Sometimes, objects have a relationsship.
E.g. a company can have a subsidiary company. Those, the 
subsidiary company _is a part of_ the huger company. 
Each geometry of the subsidiary company is also a geometry
of the mother company. Those relationsship have temporal aspects.
(E.g. there was once a fusion between Daimler and Crysler. They
split again years later.) OHDM allows to describe those kinds
of relationsships.

<table border="1">
<tr>
<th>Name</th>
<th>Typ</th>
<th>Description</th>
</tr>
<tr>
<td>id</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>id_geoobject_source</td><td>bigint</td><td>Forein key: The geographic object that has a connection
the either geometry (geometries) or other geographic objects</td>
</tr>
<tr>
<td>id_point</td><td>bigint</td><td>Forein key: Point that describes the geographic object</td>
</tr>
<tr>
<td>id_line</td><td>bigint</td><td>Forein key: Line that describes the geographic object</td>
</tr>
<tr>
<td>id_polygone</td><td>bigint</td><td>Forein key: Polygone that describes the geographic object</td>
</tr>
<tr>
<td>id_geoobject_target</td><td>bigint</td><td>Forein key: Another geographic object that is part of the source object. That could be the subsidiary conpany in our previous example</td>
</tr>
<tr>
<td>valid_since</td><td>date</td><td>First date that relationsship is valid</td>
</tr>
<tr>
<td>valid_until</td><td>date</td><td>Last date that relationsship is valid</td>
</tr>
<tr>
<td>valid_since_offset</td><td>bigint</td><td>Offset to go beack to stone age.</td>
</tr>
<tr>
<td>valid_until_offset</td><td>bigint</td><td>Offset to go beack to stone age.</td>
</tr>
</table>
