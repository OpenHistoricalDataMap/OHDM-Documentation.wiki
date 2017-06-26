Auf dem Server laufen vier Datenbanken.
Status (last edit: 26.6.)

# laufende Tests - imports
* seit 22.6. Inter->OHDM (Germany) in die ohdm_public mit revision ??
* seit 26.6. OSM->Inter (planet) test ob relations durchlaufen (siehe bugreport) in die inter/planet mit revision 252

# Intermediate
Enthält die Zwischendatenbanken der OSM Importe.

Status (schema):
* **berlin** - gefüllt mit revision ??
* **germany**  - gefüllt mit revision ??
* **planet** - wird testweise befüllt mit revision 252

# OHDM / Rendering
Enthalten die OHDM und Rendering Tabelle. Die OHDM-Tabelle sind jeweils im 
Schema ohdm, die Rendering Tabelle im Schema public.

## ohdm_test
Schema germany (!) gefüllt mit germany durch revision ??

**Achtung: Die aktuellen Styles arbeiten über dieser Datenbank. Wechsel auf public geplant**

## ohdm_integration
Schema berlin (!) gefüllt mit berlin durch revision ??

## ohdm_public
nur Testdaten..