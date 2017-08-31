Dieses Projekt beschäftigt sich mit der Erzeugung von Karten aus dem Vektorgeometrien heraus.
Die Geometrien werden in der OHDM-Datenbank gespeichert. Die Daten sind allerdings enorm
groß. Es ist notwendig, Tabelle zu erzeugen, die weniger Daten enthalten und besser indizierbar
sind. Die Software für die Erzeugung dieser _Renderingtabellen_ existiert.

Es existieren auch eine Alphaversion der Kartenerzeugung, siehe [hier](ohdm.net). Wir nutzen 
den Geoserver.

# Neue Teilprojekte zu vergeben
* <b>WMS-Web-Cache</b>: Das Rendern dauert sehr lange. Die Daten ändern sich allerdings nicht sehr häufig.
Es liegt nahe, einen Cache zu realisieren, der die generierten Kartendaten speichert. 
Existierenden WMS-Caches eignen sich nicht dazu, da sie keine Zeiten unterstützen. Eine prototypische
Arbeit hat allerdings gezeigt, dass die Implementierung eines Caches mittels Servlets und
Java einfach möglich ist. (Schwierigkeit (Skala 1.. einfach, 3. schwer): 1)

* <b>WFS</b>: Derzeit erzeugen wir nur Karten, d.h. JPEGs oder ähnliches. Oft ist es auch sinnvoll, die Rohdaten, d.h. die Vektordaten zu nutzen. Der Web Feature Service (WFS) ist ein Web-Interface, das die Übertragung von solchen Daten mittels HTTP definiert. Wir nutzen den GeoServer, der ebenfalls WFS unterstützt. Die OHDM-Daten sollen über den GeoServer und WFS 
angeboten werden. (Schwierigkeit (Skala 1.. einfach, 3. schwer): 1)


