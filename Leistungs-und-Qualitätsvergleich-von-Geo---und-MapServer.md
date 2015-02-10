#Leistungs und Qualitätsvergleich von Geo-  und MapServer

Die nachfolgenden Werte baiseren auf einem Artikel ([Link](http://www.esdm.co.uk/mapserver-and-geoserver-and-tilecache-comparison-serving-ordnance-survey-raster-maps)) der Webseite exeGesIS.

##Ausgabequalität und Leistung

 |GeoServer|MapServer
---|---|---
Antwortzeit|0.6 bis 1.3 Sekunden|0.4 bis 0.6 Sekunden
Bildgröße|63kB|78kB
Kachel|![GeoServer](http://www.esdm.co.uk/Data/Sites/1/media/wlw/esdm_uk_basemaps-50krastercolour%5B4%5D_thumb.png)|![GeoServer](http://www.esdm.co.uk/Data/Sites/1/media/wlw/mapserv%5B4%5D_thumb.png)

##Single- und Multitile Vergleich (OpenLayers)
 |GeoServer|MapServer
|---|---|---
|Antwortzeit bei 30 Kacheln (256x256)|0.2 bis 1.2 Sekunden|0.3 bis 0.7 Sekunden
|Antwortzeit einzelne Kachel (1725x1173)|4 bis 6 Sekunden|3 bis 5 Sekunden
|Bildgröße (256x256)|30kB|23kB
|Bildgröße (1725x1173)|647kB|690kB
|Kachel|![GeoServer](http://www.esdm.co.uk/Data/Sites/1/media/wlw/geoserv_256tile_thumb.png)|![GeoServer](http://www.esdm.co.uk/Data/Sites/1/media/wlw/mapserv_256tile_thumb.png)
|Qualität|Sehr gut|Sehr gut

##Ausgabequalität und Leistung bei Koordinatentransformation
 |GeoServer|MapServer
|---|---|---
|Antwortzeit bei 30 Kacheln (256x256)|0.2 bis 1.2 Sekunden|0.1 bis 0.5 Sekunden
|Antwortzeit einzelne Kachel (1725x1173)|10 Sekunden|6 Sekunden
|Bildgröße (256x256)|29kB|37kB
|Bildgröße (1725x1173)|1041kB|982kB
|Kachel|![GeoServer](http://www.esdm.co.uk/Data/Sites/1/media/wlw/geoserv_900913_thumb.png)|![GeoServer](http://www.esdm.co.uk/Data/Sites/1/media/wlw/mapserv_900913_thumb.png)
|Qualität|Schlecht|Sehr gut