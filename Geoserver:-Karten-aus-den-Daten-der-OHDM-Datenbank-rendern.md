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

## Layer anlegen

In der OHDM-Datenbank werden die drei fundamentalen Typen: Multipoint, Multilinestring und Multipolygon in verschiedenen Tabellen abgelegt. Ziel sollte sein, alle gemeinsam zu rendern. Dies wird über sog. SQL-Views erreicht.