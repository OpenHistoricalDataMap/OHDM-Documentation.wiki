**ACHTUNG, DIESE VRESION IST NOCH NICHT VOLLSTÄNDIG!**

# Geoserver: Karten aus den Vektordaten der OHDM-Datenbank rendern

**Diese Anleitung setzt voraus, dass der Geoserver funktionsfähig ist. Ferner ist die OHDM-Datenbank in der aktuellen Konfiguration nur innerhalb des HTW-Netztes erreichbar!**

## OHDM-Datenbank als Store anlegen

Bevor man mit dem Geoserver auf die OHDM-Datenbank zugreifen kann, muss zunächst ein Store angelegt.

**Aus Sicherheitsgründen werden die Zugangsdaten hier nicht aufgeführt.**

Dazu im Menüpunkt **Stores > Add New Stores** auswählen, danach **PostGIS**. Nun bitte folgende Felder ausfüllen:

* Data Source Name: Eine sinnvolle Bezeichnung, z.B. OHDM-PostGIS.
* Host: Die IP der PostGIS-Datenbank.
* Port: Der Port der PostGIS-Datenbank.
* Database: Die Datenbank, in der die OHDM-Vektordaten liegen.
* User: Username, mit dem sich der Geoserver in der Datenbank einloggen soll
* Passwd: Das passende Passwort zum User

Der Rest kann bleiben wie er ist.

## Die Karte aus der Datenbank rendern

In der OHDM-Datenbank werden die drei fundamentalen Typen: **Multipoint**, **Multilinestring** und **Multipolygon** in verschiedenen Tabellen abgelegt. Ziel sollte sein, alle gemeinsam zu rendern. Dies wird über sog. SQL-Views erreicht, die Anschließend in einer Layergroup zusammengefasst und gemeinsam gerendert werden.

### Layer anlegen
Für alle drei Datentypen wird jeweils eine SQL-View angelegt.

Dazu im GeoServer: **Layers > Add a new resource** Dort den Store - also die OHDM PostGIS-Datenbank - auswählen und anschließend auf **Configure new SQL view...**.

Dort jeweils folgende Queries einfügen und speichern:

**Hinweis: Die folgenden Queries sind noch nicht optimal! Vermutlich durch ungeschickte joins sind die gleichen Ergebnisse mehrfach in der Ergebnismenge enthalten. Die Daten werden zwar korrekt gerendert, jedoch werden sie unnötig mehrfach überlagert. Wer tiefer in der SQL-Materie drin steckt, möge die Queries bitte optimieren und hier dokumentieren!**

===========
OHDM Multipoints
===========

    SELECT
        external_sources.title_external_sources,
        multipoint_geom.multipoint_geom,
        geographic_geom_dates.valid_since,
        geographic_geom_dates.valid_until
 
    FROM geographic_objects
        INNER JOIN external_sources
            ON geographic_objects.id_external_sources = external_sources.id_external_sources
        INNER JOIN geographic_geom_dates
            ON geographic_objects.id_geographic_objects = geographic_geom_dates.id_geographic_objects
        INNER JOIN multipoint_geom
            ON multipoint_geom.id_multipoint_geom = geographic_geom_dates.id_multipoint_geom

=============
OHDM Multilinestrings
=============

    SELECT
      external_sources.title_external_sources,
      multilinestring_geom.multilinestring_geom,
      geographic_geom_dates.valid_since,
      geographic_geom_dates.valid_until
 
    FROM geographic_objects
      INNER JOIN external_sources
        ON geographic_objects.id_external_sources = external_sources.id_external_sources
      INNER JOIN geographic_geom_dates
        ON geographic_objects.id_geographic_objects = geographic_geom_dates.id_geographic_objects
      INNER JOIN multilinestring_geom
        ON multilinestring_geom.id_multilinestring_geom = geographic_geom_dates.id_multilinestring_geom

=============
OHDM Multipolygons
=============

    SELECT
      external_sources.title_external_sources,
      multipolygon_geom.multipolygon_geom,
      geographic_geom_dates.valid_since,
      geographic_geom_dates.valid_until
 
    FROM geographic_objects
      INNER JOIN external_sources
        ON geographic_objects.id_external_sources = external_sources.id_external_sources
      INNER JOIN geographic_geom_dates
        ON geographic_objects.id_geographic_objects = geographic_geom_dates.id_geographic_objects
      INNER JOIN multipolygon_geom
        ON multipolygon_geom.id_multipolygon_geom = geographic_geom_dates.id_multipolygon_geom

============

#### Data 

Folgende Daten eintragen:

Bei declared SRS: EPSG:3857


**Hinweis: OpenStreetMap verwendet die EPSG:3857 Projektion. Daher sollte sie hier ebenfalls verwendet werden, damit sich die gerenderten Karten besser vergleichen lassen. 

Bei Bounding Boxes jeweils auf **Compute from data** und **Compute from native bounds** klicken.

#### Publishing

Hier kann entscheidend konfiguriert werden, wie genau die jeweiligen Daten gerendert werden sollen. 


**Hinweis: Sollte das Rendern fehlschlagen ist der Tomcat möglicherweise nicht richtig konfiguriert. Bitte überprüfen, ob der Tomcatprozess mit genügend Ram ausgeführt wird! (Siehe auch: [Tomcat Performance Optimieren](https://github.com/OpenHistoricalDataMap/OHDM/wiki/Einrichtung:-GeoServer#tomcat-performance-optimieren))