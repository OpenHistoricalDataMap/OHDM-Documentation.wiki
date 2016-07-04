# Dealing with OSM - Features and Tags

OSM geometries are categorized by [features](http://wiki.openstreetmap.org/wiki/Map_Features#Primary_features) and can be specified in more details by means of tags. OHDM has no intention to keep all OSM data. OHDM is an active archive that keeps geometries of most but not all features.

Following list shows what geometries are stores and which not. **Features in bold font are not stored with OHDM**. We follow the [features](http://wiki.openstreetmap.org/wiki/Map_Features#Primary_features) - accessed 2016 June, 28.

* Aerialway
* Aeroway
* **Amenity (not in OHDM)**
* _Barrier (but only cable_barrier, city_wall, ditch, fence, retaining_wall, tank_trap, wall)_ 
* Boundary
* **fireboundary (not in OHDM)**
* Building
* Craft
* **Emergency (not in OHDM)**
* Geological
* Highway
* **sidewalk (not in OHDM)**
* **cycleway handled as highway / path**
* **busway (not in OHDM)**
* **[Other highway features](http://wiki.openstreetmap.org/wiki/Map_Features#Other_highway_features) are not in OHDM**
* Historic (of course :) )
* Landuse
* **Leisure  (not in OHDM)**
* Man Made
* Military
* Natural
* Office
* Places
* Power
* Public Transport
* Railway
* Route
* _Shop (kept as building)_
* _Sport (kept as building)_
* **Tourism (not in OHDM)**
* Waterway

(Internal note: Those classifications are attached to the geographic object. There is a rendering style for
each classification.)

* Historic person
(OHDM add a class _Historic person_. It's meant to connect (external) information with geometries (usually a point).
That connection represents the fact the a historic person spent time at that place.)

OHDM also stores [address tags](http://wiki.openstreetmap.org/wiki/Map_Features#Addresses).

The following [annotations](http://wiki.openstreetmap.org/wiki/Map_Features#Annotation) are kept in OHDM
* description
* image (is renamed in url in OHDM)
* source (all variants)
* url 
* website (is renamed in url in OHDM)
* wikipedia (is renamed in url in OHDM)

(Internal annotation: OHDM stores urls which refer data source describing an historical object. Mime type of that url is described as well. Image, url, website and wikipedia are handled identically.)

All [name](http://wiki.openstreetmap.org/wiki/Map_Features#Name) tags are kept in OHDM.

No further data are stored in OHDM.






