Das Projekt entstand im Rahmen der Lehre im Jahr 2015. Eigentlich wollten wir nur ein
wenig den Umgang mit Karten üben. Das ist sinnvoll, spätestens seitdem Android die
MapActivity eingeführt hat. Dann entwickelte das Projekt ein gewisse Eigendynamik.
Sparen wir uns die Vorgeschichte. Was ist OHDM jetzt und was soll es werden.

OHDM steht für Open Historical Data Map und soll am Ende folgendes leisten:

* OSM-Archiv: [OSM](osm.org) soll jährlich archiviert werden. Damit haben wir einen
zeitlichen Verlauf dieser offenen Kartendaten. Dieses Archiv soll editierbar sein.
* Karten erzeugen: Die Kartendaten werden in einer PostGIS-Datenbank als Vektorgeometrien gespeichert.
Daraus sollen Karten entstehen, d.h. Bilder (zweidimensionale Projektionen der Erde), die 
man mit Webanwendungen und Android anschauen kann. Wir nutzen die Standards Web Map und Feature 
Service (WMS / WFS).