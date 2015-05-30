# Serverübersicht
* ohdm.f4.htw-berlin.de (späteres Produktivsystem)
* ohsm.f4.htw-berlin.de (Testsystem)
* hadoop05.f4.htw-berlin.de (ClusterServer, ggf. fürs Rendern)

**Aktuell betreiben wir die zwei Server ohdm, als geplantes Produktivsystem, und ohsm als Testsystem.**

Die Installationen sollten nahezu identisch sein. Die Dokumentation befindet sich u.a. in den Wiki Seiten des OHDM Projektes, sollte jedoch wenn möglich [hier](https://github.com/OpenHistoricalDataMap/OHDMServerDocumentation) zusammen getragen werden.

Auf beiden Systemen läuft, wie der Doku zu entnehmen: PostgreSQL, Tomcat, Apache, GeoServer.

## Laufende Projekte auf ohsm
* Aufbau des Importers
* Darstellung via GeoServer

Der Importer wird momentan auf dem OHSM entwickelt und getestet (ohdm-dev3). Sobald dieser einwandfrei läuft ist eine Portierung auf den OHDM angedacht.

## Laufende Projekte auf ohdm

## Laufende Projekte auf hadoop05
Auf hadoop05.f4. betreiben einige von uns Render Tests. Diese verwaltet jedoch jeder selbständig.