Dieses Projekt beschäftigt sich mit der Erzeugung von Karten aus dem Vektorgeometrien heraus.
Die Geometrien werden in der OHDM-Datenbank gespeichert. Die Daten sind allerdings enorm
groß. Es ist notwendig, Tabelle zu erzeugen, die weniger Daten enthalten und besser indizierbar
sind. Die Software für die Erzeugung dieser _Renderingtabellen_ existiert.

Es existieren auch eine Alphaversion der Kartenerzeugung, siehe [hier](ohdm.net). Wir nutzen 
den Geoserver.

# Neue Teilprojekte
* Cache: Das Rendern dauert sehr lange. Die Daten ändern sich allerdings nicht sehr häufig.
Es liegt nahe, einen Cache zu realisieren, der die generierten Kartendaten speichert. 
Existierenden WMS-Caches eignen sich nicht dazu, da sie keine Zeiten unterstützen. Eine prototypische
Arbeit hat allerdings gezeigt, dass die Implementierung eines Caches mittels Servlets und
Java einfach möglich ist. (Schwierigkeit: einfach)

* Derzeit erzeugen wir nur Karten.

