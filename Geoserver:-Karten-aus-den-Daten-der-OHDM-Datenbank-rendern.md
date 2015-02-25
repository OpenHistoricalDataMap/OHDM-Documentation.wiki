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

Bevor die jeweiligen Layer angelegt werden können, sollten zunächst passende Styles definiert werden. Dies ist vor allem Multipointdatentyp besonders wichtig. Wenn man den Standardstyle 'Point' verwendet, schlägt das Rendern mit großer Wahrscheinlichkeit fehl, da dann selbst wenn man komplett herausgezommed hat, versucht wird, alle Punkte von Berlin zu rendern, was wenig Sinn macht.

### TLD-Styles anlegen
Zunächst auf **Data > Styles** klicken. Dann auf **Add a new style** und einen passenden Namen eingeben. z.B. ohdm_multilinestrings. Als **Workspace** den Wert **OHDM** auswählen und folgendes ins Textfeld einfügen:

**Für ohdm_multilinestrings**

    <?xml version="1.0" encoding="ISO-8859-1"?>
    <StyledLayerDescriptor version="1.0.0" 
     xsi:schemaLocation="http://www.opengis.net/sld StyledLayerDescriptor.xsd" 
     xmlns="http://www.opengis.net/sld" 
     xmlns:ogc="http://www.opengis.net/ogc" 
     xmlns:xlink="http://www.w3.org/1999/xlink" 
     xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
      <!-- a Named Layer is the basic building block of an SLD document -->
      <NamedLayer>
        <Name>default_line</Name>
        <UserStyle>
        <!-- Styles can have names, titles and abstracts -->
          <Title>Default Line</Title>
          <Abstract>A sample style that draws a line</Abstract>
          <!-- FeatureTypeStyles describe how to render different features -->
          <!-- A FeatureTypeStyle for rendering lines -->
          <FeatureTypeStyle>
            <Rule>
              <Name>rule1</Name>
              <Title>Black Line</Title>
              <Abstract>A solid black with a 1 pixel width</Abstract>
              <LineSymbolizer>
                <Stroke>
                  <CssParameter name="stroke">#000000</CssParameter>
                </Stroke>
              </LineSymbolizer>
            </Rule>
          </FeatureTypeStyle>
        </UserStyle>
      </NamedLayer>
    </StyledLayerDescriptor>

**Für ohdm_multipoints**

    <?xml version="1.0" encoding="UTF-8"?>
    <StyledLayerDescriptor version="1.0.0" xmlns="http://www.opengis.net/sld" xmlns:ogc="http://www.opengis.net/ogc"
      xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="http://www.opengis.net/sld http://schemas.opengis.net/sld/1.0.0/StyledLayerDescriptor.xsd">
      <NamedLayer>
        <Name>poi</Name>
        <UserStyle>
          <Name>poi</Name>
          <Title>Points of interest</Title>
          <Abstract>Manhattan points of interest</Abstract>
          <FeatureTypeStyle>
            <Rule>
              <MaxScaleDenominator>32000</MaxScaleDenominator>
              <PointSymbolizer>
                <Graphic>
                  <Mark>
                    <WellKnownName>circle</WellKnownName>
                    <Fill>
                      <CssParameter name="fill">#FFFFFF</CssParameter>
                      <CssParameter name="fill-opacity">1.00</CssParameter>
                    </Fill>
                    <Stroke>
                      <CssParameter name="stroke">
                        <ogc:Literal>#000000</ogc:Literal>
                      </CssParameter>
                      <CssParameter name="stroke-width">
                        <ogc:Literal>1.5</ogc:Literal>
                      </CssParameter>
                    </Stroke>
                  </Mark>
                  <Size>5</Size>
                </Graphic>
              </PointSymbolizer>
            </Rule>
            <Rule>
              <MaxScaleDenominator>32000</MaxScaleDenominator>
              <TextSymbolizer>
                <Label>
                  <ogc:PropertyName>value</ogc:PropertyName>
                </Label>
                <Font>
                  <CssParameter name="font-family">Arial</CssParameter>
                  <CssParameter name="font-weight">Bold</CssParameter>
                  <CssParameter name="font-size">14</CssParameter>
                </Font>
                <LabelPlacement>
                  <PointPlacement>
                    <AnchorPoint>
                      <AnchorPointX>0.5</AnchorPointX>
                      <AnchorPointY>0.5</AnchorPointY>
                    </AnchorPoint>
                    <Displacement>
                      <DisplacementX>0</DisplacementX>
                      <DisplacementY>-15</DisplacementY>
                    </Displacement>
                  </PointPlacement>
                </LabelPlacement>
                <Halo>
                  <Radius>
                    <ogc:Literal>2</ogc:Literal>
                  </Radius>
                  <Fill>
                    <CssParameter name="fill">#FFFFFF</CssParameter>
                  </Fill>
                </Halo>
                <Fill>
                  <CssParameter name="fill">#000000</CssParameter>
                </Fill>
              </TextSymbolizer>
            </Rule>
          </FeatureTypeStyle>
        </UserStyle>
      </NamedLayer>
    </StyledLayerDescriptor>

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
      geographic_geom_dates.valid_until,
      geographic_tag.key,
      geographic_tag.value
  
    FROM geographic_objects
    INNER JOIN external_sources
      ON geographic_objects.id_external_sources = external_sources.id_external_sources
    INNER JOIN geographic_geom_dates
      ON geographic_objects.id_geographic_objects = geographic_geom_dates.id_geographic_objects
    INNER JOIN multipoint_geom
      ON multipoint_geom.id_multipoint_geom = geographic_geom_dates.id_multipoint_geom
    INNER JOIN geographic_tag_dates
      ON geographic_tag_dates.id_geographic_objects = geographic_objects.id_geographic_objects
    INNER JOIN geographic_tag
      ON geographic_tag.id_geographic_tag = geographic_tag_dates.id_geographic_tag
      WHERE key = 'name'

#### Data 

Folgende Daten eintragen:

Bei **declared SRS**: EPSG:4326


**Hinweis: Die Datenbasis basiert auf OpenStreetMap. Diese sind in der Datenbank als EPSG:4326 abgelegt, welches dem GPS-System entspricht. Daher muss sie hier ebenfalls EPSG:4326 verwendet werden, damit die bounding boxen stimmen. Für die Darstellung der Karte wird bei OpenStreetMap EPSG:3857 (Mercator) verwendet.**

Bei Bounding Boxes jeweils auf **Compute from data** und **Compute from native bounds** klicken.

#### Publishing

Hier kann entscheidend konfiguriert werden, wie genau die jeweiligen Daten gerendert werden sollen.

Bei den jeweiligen Layern den Punkt **Default Style** folgermaßen konfigurieren:

* OHDM_Multipolygons: **Polygon**
* OHDM_Multilinestrings: **ohdm_multilinestrings**
* OHDM_Multipoints: **ohdm_multipoints**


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
Coordinate Reference System: EPSG:4326

Nun werden die Layer hinzugefügt. Die Absteigende Reihenfolge legt fest, in welcher Reihenfolge die Layer gerendert werden. Die Reihenfolge sollte wie folgt aussehen:

1. OHDM_Multipolygons
2. OHDM_Multilinestrings
3. OHDM_Multipoints

Nun auf den oben befindlichen **Generate Bounds** Button klicken und anschließend speichern.

