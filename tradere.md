# Tradere
OHDM schafft ein System das historische Karten liefert. Es erlaubt das Einspielen von
historischen Dokumenten. Manchmal aber möchte man nur ein Information hinterlassen.
Wie eine Notiz, eine Frage, ein Hinweis - vielleicht undurchdacht, auch nicht für
alle sichtbar.

Technisch soll es einfach sein. Man klickt einen Punkt an, oder markiert eine Fläche.
Dann öffnet sich ein Fenster und man kann etwas notieren und eine anderen Content
hinterlassen.

Jede Information hat
* Autor
* Position / Fläche
* Content

Jede Information soll ihrerseits bewertet werden können. Ich denke derzeit an ein
* falsch / wahr

Jede Information soll eine Lebensdauer haben. Sie beginnt mit dem Einstellen der Information.
Die Lebensdauer erhöht sich, sobald sie jemand als _wahr_ bestätigt und sie wird reduziert, sobald
sie jemand als _falsch_ bewertet.

Dieses Teilprojekt hat den Namen _Tradere_. Es soll mit SQL-Mitteln und mit RDF realisiert werden.
Es soll im Web (OpenLayers) und auf Android arbeiten.

In jedem Fall sollen auch Wikipedia-Artikel mit einem Orts- (und ggf. Zeitbezug) in Tradere eingespielt
werden können. Das kann durch Nutzer direkt geschehen oder automatisch durch ein Parsen von Wikipedia bzw.
der Nutzung von dbpedia.

Ironischerweise muss Tradere nicht einmal zwingend OHDM-Karten nutzen. Es könnte ebenso auf andere
Karten zurück greifen. Es spricht sogar einiges dafür, zunächst mit OSM (oder auf Android mit Google Maps) zu 
arbeiten, um zunächst das System zu bauen und um später die Karten auszutauschen.