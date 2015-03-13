![OHDM Datenbankmodell](http://i.imgur.com/6oRrlbw.png)

# Prinzip
In OHDM wird zwischen **geografischen Objekten** und deren **Geometrie** unterschieden.

Ein geografisches Objekt ist etwas, das zu ein bestimmten Zeit auf der Erde verortet werden kann.
Nehmen wir als Beispiel unsere Hochschule für Technik und Wirtschaft (HTW) in Berlin. Sie ist ein
geografisches Objekt. Die HTW Berlin hat mehrer Gebäude, z.B. auf dem Campus Wilhelminenhofstraße.
Viele Arbeiten an OHDM finden tatsächlich in den Laboren und Seminarräumen im Gebäude C statt.

Das Gebäude lässt sich mittels einer Geometrie darstellen - konkret einem Polygon. In OHDM werden die Punkte des Polygones mit Koordinaten (Länge, Breite) des geografischen Systems, konkret WGS84, beschrieben.

Es existiert eine Beziehung zwischen dem geografischen Objekt HTW/Wilhelminenhofstraße/Gebäude C und dessen Geometrie. Diese Beziehung ist zeitlicher Natur. Man kann sagen: Seit dem Jahr 2012 ist in dem Gebäude, beschrieben durch die Geometrie die HTW Berlin. Vor Jahren war das gleiche Gebäude aber Teil des Kabelwerkes Oberspree. Die Geometrie hat sich seitdem nicht verändert, wohl aber das geografische Objekt.

Geografische Objekte haben oft Beziehungen zu vielen Geometrien: die HTW umfasst mehrere Campi auf denen eine Anzahl von Gebäuden steht. Geografische Objekte können aber auch weitere geografische Objekte beinhalten: Wollte man die Verwaltung des Landes Berlins beschreiben, so umfasst diese mehrer Senatsverwaltungen, die wiederum eine Reihe von Gebäuden umfassen.

Es ist also festzuhalten:
* Geografische Objekte sind Dinge, die auf der Erde lokalisiert werden können
* Geografischen Objekten lässt sich (wenigstens) eine Geoemtrie zuordnen
* Geometrien lassen sich geografische Objekte zuordenen
* Die Beziehung zwischen Geometrie und geografischem Objekt ist immer zeitlicher Natur

Im folgenden werden die Tabellen beschrieben, die dieses Prinzip in der OHDM-DB umsetzen.

## Tabellestruktur OHDM

### geographic_objects
Diese Tabelle beinhaltet die geografischen Objekte von OHDM.

<table border="1">
<tr>
<th>Name</th>
<th>Type</th>
<th>Bedeutung</th>
</tr>
<tr>
<td>id_geographic_objects</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>id_external_sources</td><td>bigint</td><td>Verweis auf einen Import -_ wird entfernt_</td>
</tr>
<tr>
<td>id_source</td><td>bigint</td><td>Verweis auf einen Import -_ wird entfernt_</td>
</tr>
<tr>
<td>timestamp</td><td>timestamp</td><td>Zeitpunkt des Anlegens dieses Eintrags</td>
</tr>
<tr>
<td>attributes</td><td>hstore</td><td>zeitlich unveränderliche Attribute des Geoobjektes</td>
</tr>
</table>

Missing: Referenz auf Erzeuger des Eintrags.

### geographic_tag / geographic_tag_dates
geographic_tag beinhaltet Tags, die Eigenschaften von Geoobjekten beschreiben. Diese 
Eigenschaften sind zeitlich begrenzt. Diese zeitliche Begrenzung wird durch die
Tabelle geographic_tag_dates repräsentiert.

**geographic_tag**
<table border="1">
<tr>
<th>Name</th>
<th>Type</th>
<th>Bedeutung</th>
</tr>
<tr>
<td>id_geographic_tag</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>key</td><td>character varying(256)</td><td>Key / Name</td>
</tr>
<tr>
<td>value</td><td>text</td><td>Value</td>
</tr>
<tr>
<td>id_geographic_objects</td><td>bigint</td><td>_unklar, entfällt_</td>
</tr>
</table>

**geographic_tag_dates**
<table border="1">
<tr>
<th>Name</th>
<th>Type</th>
<th>Bedeutung</th>
</tr>
<tr>
<td>id_geographic_tag_dates</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>id_geographic_tag</td><td>bigint</td><td>Fremdschlüssel in Tag-Tabelle</td>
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
</table>

Fehlt: Offset für die Zeiten - date ist nicht ausreichend für unsere Zwecke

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
</table>

Fehlt: Offset für die Zeiten - date ist nicht ausreichend für unsere Zwecke

### public.geographic_geom_dates
Es gibt eine Reihe von Geometrie-Typen, die in unterschiedlichen Tabelle gespeichert werden. Diese
Tabelle stellt die zeitliche Beziehung zwischen geografischen Objekte und Geometrien dar. Diese Tabelle
kann in zwei Richtungen ausgewertet werden. Anhand der Tabelle können Geometrien ermittelt werden, die
ein geografischen Objekt zu einer bestimmten Zeit ausmachen, z.B.: Zeige die Gebäude (Geometrien) der HTW Berlin im Jahr 2010 an.

Umgekehrt kann man aber ermittelt, welches Objekt zu einer Geometrie zu einer bestimmten Zeit gehört, 
z.B.: Was war in diesem Gebäude (Geometrie) im Jahr 2010?

Die Tabelle erlaubt aber auch die Zuordnung geografischer Objekte zueinander. Das eignet sich für
Untereinheiten gut. Sie Senatsverwaltung für Wissenschaft etc. in Berlin kann als geografisches Objekt
beschrieben werden. Sie ist aber auch Teil der gesamten Verwaltung von Berlin. Letztere kann damit als Geoobjekt beschrieben werden, das aus vielen Geoobjekten besteht.

<table border="1">
<tr>
<th>Name</th>
<th>Type</th>
<th>Bedeutung</th>
</tr>
<tr>
<td>id_geographic_geom_dates</td><td>bigint</td><td>primary key</td>
</tr>
<tr>
<td>id_multipoint_geom bigint</td><td>bigint</td><td>Fremdschlüssel Point-Tabelle</td>
</tr>
<tr>
<td>id_multipolygon_geom</td><td>bigint</td><td>Fremdschlüssel in Polygone-Tabelle</td>
</tr>
<tr>
<td>id_geometrycollection_geom</td><td>bigint</td><td>Fremdschlüssel in Geometry-Collection-Tabelle</td>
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
</table>

Fehlt: Offset für die Zeiten - date ist nicht ausreichend für unsere Zwecke

**Arbeitsbereich...**

CREATE TABLE public.geographic_objects_relations
(
  id_geographic_objects_relations bigint NOT NULL DEFAULT nextval('geographic_objects_relations_id_geographic_objects_relation_seq'::regclass),
  id_geometrycollection_geom bigint NOT NULL,
  id_geographic_objects bigint NOT NULL,
  CONSTRAINT geographic_objects_relations_pk PRIMARY KEY (id_geographic_objects_relations),
  CONSTRAINT geometry_objects_relations_cstr FOREIGN KEY (id_geographic_objects)
      REFERENCES public.geographic_objects (id_geographic_objects) MATCH SIMPLE
      ON UPDATE NO ACTION ON DELETE NO ACTION,
  CONSTRAINT geometrycollection_geom_relations_cstr FOREIGN KEY (id_geometrycollection_geom)
      REFERENCES public.geometrycollection_geom (id_geometrycollection_geom) MATCH SIMPLE
      ON UPDATE NO ACTION ON DELETE NO ACTION
)

CREATE TABLE public.geometrycollection_geom
(
  id_geometrycollection_geom bigint NOT NULL DEFAULT nextval('geometrycollection_geom_id_geometrycollection_geom_seq'::regclass),
  geometrycollection_geom geometry,
  changed_timestamp timestamp without time zone DEFAULT timezone('utc'::text, now()),
  CONSTRAINT geometrycollection_geom_pk PRIMARY KEY (id_geometrycollection_geom),
  CONSTRAINT enforce_dims_geometrycollection_geom CHECK (st_ndims(geometrycollection_geom) = 3),
  CONSTRAINT enforce_geotype_geometrycollection_geom CHECK (geometrytype(geometrycollection_geom) = 'GEOMETRYCOLLECTION'::text OR geometrycollection_geom IS NULL),
  CONSTRAINT enforce_srid_geometrycollection_geom CHECK (st_srid(geometrycollection_geom) = 4326)
)

CREATE TABLE public.multilinestring_geom
(
  id_multilinestring_geom bigint NOT NULL DEFAULT nextval('multilinestring_geom_id_multilinestring_geom_seq'::regclass),
  multilinestring_geom geometry,
  changed_timestamp timestamp without time zone DEFAULT timezone('utc'::text, now()),
  CONSTRAINT multilinestring_geom_pk PRIMARY KEY (id_multilinestring_geom),
  CONSTRAINT enforce_dims_multilinestring_geom CHECK (st_ndims(multilinestring_geom) = 3),
  CONSTRAINT enforce_geotype_multilinestring_geom CHECK (geometrytype(multilinestring_geom) = 'MULTILINESTRING'::text OR multilinestring_geom IS NULL),
  CONSTRAINT enforce_srid_multilinestring_geom CHECK (st_srid(multilinestring_geom) = 4326)
)

CREATE TABLE public.multilinestring_points
(
  id_multilinestring_points bigint NOT NULL DEFAULT nextval('multilinestring_points_id_multilinestring_points_seq'::regclass),
  id_multilinestring_geom bigint NOT NULL,
  id_geographic_objects bigint NOT NULL,
  sequence_id integer NOT NULL,
  multi_sequence_id integer NOT NULL,
  CONSTRAINT multilinestring_points_pk PRIMARY KEY (id_multilinestring_points),
  CONSTRAINT multilinestring_geom_points_cstr FOREIGN KEY (id_multilinestring_geom)
      REFERENCES public.multilinestring_geom (id_multilinestring_geom) MATCH SIMPLE
      ON UPDATE NO ACTION ON DELETE NO ACTION,
  CONSTRAINT multilinestring_points_cstr FOREIGN KEY (id_geographic_objects)
      REFERENCES public.geographic_objects (id_geographic_objects) MATCH SIMPLE
      ON UPDATE NO ACTION ON DELETE NO ACTION
)

CREATE TABLE public.multipoint_geom
(
  id_multipoint_geom bigint NOT NULL DEFAULT nextval('multipoint_geom_id_multipoint_geom_seq'::regclass),
  multipoint_geom geometry,
  changed_timestamp timestamp without time zone DEFAULT timezone('utc'::text, now()),
  CONSTRAINT multipoint_geom_pk PRIMARY KEY (id_multipoint_geom),
  CONSTRAINT enforce_dims_multipoint_geom CHECK (st_ndims(multipoint_geom) = 3),
  CONSTRAINT enforce_geotype_multipoint_geom CHECK (geometrytype(multipoint_geom) = 'MULTIPOINT'::text OR multipoint_geom IS NULL),
  CONSTRAINT enforce_srid_multipoint_geom CHECK (st_srid(multipoint_geom) = 4326)
)

CREATE TABLE public.multipoint_points
(
  id_multipoint_points bigint NOT NULL DEFAULT nextval('multipoint_points_id_multipoint_points_seq'::regclass),
  id_multipoint_geom bigint NOT NULL,
  id_geographic_objects bigint NOT NULL,
  sequence_id integer NOT NULL,
  CONSTRAINT multipoint_points_pk PRIMARY KEY (id_multipoint_points),
  CONSTRAINT multipoint_geom_points_cstr FOREIGN KEY (id_multipoint_geom)
      REFERENCES public.multipoint_geom (id_multipoint_geom) MATCH SIMPLE
      ON UPDATE NO ACTION ON DELETE NO ACTION,
  CONSTRAINT multipoint_points_cstr FOREIGN KEY (id_geographic_objects)
      REFERENCES public.geographic_objects (id_geographic_objects) MATCH SIMPLE
      ON UPDATE NO ACTION ON DELETE NO ACTION
)

CREATE TABLE public.multipolygon_geom
(
  id_multipolygon_geom bigint NOT NULL DEFAULT nextval('multipolygon_geom_id_multipolygon_geom_seq'::regclass),
  multipolygon_geom geometry,
  changed_timestamp timestamp without time zone DEFAULT timezone('utc'::text, now()),
  CONSTRAINT multipolygon_geom_pk PRIMARY KEY (id_multipolygon_geom),
  CONSTRAINT enforce_dims_multipolygon_geom CHECK (st_ndims(multipolygon_geom) = 3),
  CONSTRAINT enforce_geotype_multipolygon_geom CHECK (geometrytype(multipolygon_geom) = 'MULTIPOLYGON'::text OR multipolygon_geom IS NULL),
  CONSTRAINT enforce_srid_multipolygon_geom CHECK (st_srid(multipolygon_geom) = 4326)
)

CREATE TABLE public.multipolygon_points
(
  id_multipolygon_points bigint NOT NULL DEFAULT nextval('multipolygon_points_id_multipolygon_points_seq'::regclass),
  id_multipolygon_geom bigint NOT NULL,
  id_geographic_objects bigint NOT NULL,
  ering_sequence_id integer NOT NULL,
  iring_num_id integer NOT NULL,
  iring_sequence_id integer NOT NULL,
  multi_sequence_id integer NOT NULL,
  CONSTRAINT multipolygon_points_pk PRIMARY KEY (id_multipolygon_points),
  CONSTRAINT multipolygon_geom_points_cstr FOREIGN KEY (id_multipolygon_geom)
      REFERENCES public.multipolygon_geom (id_multipolygon_geom) MATCH SIMPLE
      ON UPDATE NO ACTION ON DELETE NO ACTION,
  CONSTRAINT multipolygon_points_cstr FOREIGN KEY (id_geographic_objects)
      REFERENCES public.geographic_objects (id_geographic_objects) MATCH SIMPLE
      ON UPDATE NO ACTION ON DELETE NO ACTION
)





















