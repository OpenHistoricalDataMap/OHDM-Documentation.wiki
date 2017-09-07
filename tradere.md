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