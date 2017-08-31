Das Projekt entstand im Rahmen der Lehre im Jahr 2015. Eigentlich wollten wir nur ein
wenig den Umgang mit Karten üben. Das ist sinnvoll, spätestens seitdem Android die
MapActivity eingeführt hat. Dann entwickelte das Projekt ein gewisse Eigendynamik.
Sparen wir uns die Vorgeschichte. Was ist OHDM jetzt und was soll es werden.

OHDM steht für Open Historical Data Map und soll am Ende folgendes leisten:

* OSM-Archiv: [OSM](osm.org) soll jährlich archiviert werden. Damit haben wir einen
zeitlichen Verlauf dieser offenen Kartendaten. Dieses Archiv soll editierbar sein und dazu
sollen offline-Editoren für mobilen Geräte und für das Web entstehen.
* Karten erzeugen: Die Kartendaten werden in einer PostGIS-Datenbank als Vektorgeometrien gespeichert.
Daraus sollen Karten entstehen, d.h. Bilder (zweidimensionale Projektionen der Erde), die 
man mit Webanwendungen und Android anschauen kann. Wir nutzen die Standards Web Map und Feature 
Service (WMS / WFS).
* Import weiterer Geometrien: Es gibt eine Fülle historischer Geometrien, z.B. von archäologischen Arbeiten. 
OHDM soll eine Schnittstelle anbieten, um diese zu importieren und dann zur Anzeige zu bringen.
* Historische Daten: Neben Karten existieren auch viele historische Daten. Die Erzeugung von Statistiken über die Bevölkerungszahl durch Augustus ist beispielsweise Ursache der Weihnachtsgeschichte. Es sollen historische Daten 
(oder Verweise darauf) gespeichert werden können.
