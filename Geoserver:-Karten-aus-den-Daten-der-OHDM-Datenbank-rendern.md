**ACHTUNG, DIESE VRESION IST NOCH NICHT VOLLSTÄNDIG!**

# GeoServer: Karten aus den Vektordaten der OHDM-Datenbank rendern

**Diese Anleitung setzt voraus, dass der GeoServer installiert und funktionsfähig ist. Ferner ist die OHDM-Datenbank in der aktuellen Konfiguration nur innerhalb des HTW-Netztes erreichbar!**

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

OHDM_Multipolygons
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


OHDM_Multilinestrings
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

OHDM_Multipoints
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

#### Data 

Folgende Daten eintragen:

Bei **declared SRS**: EPSG:3857


**Hinweis: Die Datenbasis basiert auf OpenStreetMap. Diese sind in der Datenbank als EPSG:4326 abgelegt, welches dem GPS-System entspricht. Daher muss sie hier ebenfalls EPSG:4326 verwendet werden, damit die bounding boxen stimmen. Für die Darstellung der Karte wird bei OpenStreetMap EPSG:3857 (Mercator) verwendet.

Bei Bounding Boxes jeweils auf **Compute from data** und **Compute from native bounds** klicken.

#### Publishing

Hier kann entscheidend konfiguriert werden, wie genau die jeweiligen Daten gerendert werden sollen.

Bei den jeweiligen Layern den Punkt **Default Style** folgermaßen konfigurieren:

OHDM_Multipolygons: Polygon
OHDM_Multilinestrings: Line
OHDM_Multipoints: Point


#### Dimensions

Beim **Time** punkt ein Häkchen bei **Enabled** setzen.

**Hinweis: Dieser Punkt ist nur verfügbar, wenn in der Ergebnismenge der SQL-View mindestens eine Spalte mit einem Datentyp 'date' vorhanden ist.**

Hier kann nun der Gültigkeitszeitraum von Geometriedaten festgelegt werden. Der Geoserver unterstützt neben den standardisierten WMS-Parametern einen TIME Parameter. Fügt man diesen an den wms request an, werden nur Geometriedaten gerendert, die sich im Zeitraum zwischen valid_since und valid_until befinden.

Bei **Attribute** die spalte **valid_since** auswählen. Bei **End Attribute (Optional)** die Spalte **valid_until** auswählen.

Beim Punkt **Presentation** den Wert **List** einstellen.

**Tile Caching**

Kann so bleiben, wie es ist.

Abschließend speichern.


**Hinweis: Sollte der Fehler "Validation failed with 1 errors. First error message is: Name is not legal XML'" erscheinen, wurden ungültige Zeichen beim Punkt Data > Name eingegeben. Es darf z.B. kein Leerzeichen im Namen sein!**

### Vorschau der Layer rendern
Um zu überprüfen, ob alles geklappt hat, kann im Menüpunkt **Data > Layer Preview** und einem Klick auf den **OpenLayers** Link eine Vorschau gerendert werden.

**Hinweis: Sollte das Rendern fehlschlagen ist der Tomcat möglicherweise nicht richtig konfiguriert, oder die Maschine hat zu wenig RAM! Bitte überprüfen, ob der Tomcatprozess mit genügend Ram ausgeführt wird! (Siehe auch: [Tomcat Performance Optimieren](https://github.com/OpenHistoricalDataMap/OHDM/wiki/Einrichtung:-GeoServer#tomcat-performance-optimieren))**

Da alle Layer gleichzeitig gerendert werden sollen, müssen sie noch zusammengefasst werden. Dazu im Menü **Layer Groups > Add new layer group** auswählen. Dort folgendermaßen Konfigurieren:

Name: Hier einen Namen für die Layergruppe eingeben. Z.B. 'OHDM'.
Workspace: OHDM
Coordinate Reference System: EPSG:3857

Nun werden die Layer hinzugefügt. Die Absteigende Reihenfolge legt fest, in welcher Reihenfolge die Layer gerendert werden. Die Reihenfolge sollte wie folgt aussehen:

1. OHDM_Multipolygons
2. OHDM_Multilinestrings
3. OHDM_Multipoints

Nun auf den oben befindlichen **Generate Bounds** Button klicken und anschließend speichern.


