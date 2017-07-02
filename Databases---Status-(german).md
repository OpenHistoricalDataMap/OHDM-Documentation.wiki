Auf dem Server laufen vier Datenbanken.
Status (last edit: 26.6.)

# laufende Tests - imports
* 28.6. Germany: OSM->Inter(Germany) (done) ->integration(OHDM)->integration(public) mit revision 258
* 28.6. Planet: OSM->Inter(Planet) (done) ->public(OHDM)->public(public) mit revision 258

Folgender Schritte sind asap dran:
* auf public ist ohdm/rendering mit germany zur Demonstration der aktuellen Styles.
Austausch mit planet asap.

* auf test mit der Zeitdimension arbeiten.

* auf integration Bugfixing Inter->OHDM
Test und Integration tauschen damit noch eine kurze Zeit die Rollen.
Die Imports Inter->OHDM dauern Tage.
Wir haben aber Testdaten auf der Test-DB. Damit lässt sich für die Styles
arbeiten. Integration muss sowieso neu befüllt werden und kann daher als Test
dienen. Wechsel auch hier asap.

* Rollentausch von Test und Integration DB

# Intermediate
Enthält die Zwischendatenbanken der OSM Importe.

Status (schema):
* **berlin** - gefüllt mit revision ??
* **germany**  - gefüllt mit revision ??
* **planet** - wird testweise befüllt mit revision 252

# OHDM / Rendering
Enthalten die OHDM und Rendering Tabelle. Die OHDM-Tabelle sind jeweils im 
Schema ohdm, die Rendering Tabelle im Schema public.

## ohdm_public
nur Testdaten.. wird derzeit gefüllt mit germany, dann planet, wenn osm->inter läuft

Demo-Datenbank.

## ohdm_integration
Schema berlin (!) gefüllt mit berlin durch revision ??

Vor allem für die Arbeiten mit den Schemata und Test der Generierung von
Rendering Tabellen.

## ohdm_test
Schema germany (!) gefüllt mit germany durch revision ??
**Achtung: Die aktuellen Styles arbeiten über dieser Datenbank. Wechsel auf public geplant**

Soll vor allem für den Test der Imports dienen. Plan: Je Bug/Issue ein Schema anlegen,
auf dem gearbeitetet wird. Nach Fix Schema löschen.

