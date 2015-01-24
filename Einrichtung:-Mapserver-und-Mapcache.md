# Einrichtung: Mapserver und Mapcache (in Arbeit)
*Die nachfolgenden Anweisungen gelten mit kleinen Abweichungen für den als stabil geltenden Build von Debian und Ubuntu zum Zeitpunkt der Erstellung dieses Dokumentes*

**Hinweis:** Vorraussetzung für diese Anleitung ist ein bereits installierter Apache Webserver.

## Installation von FastCGI
Zur Leistungssteigerung empfiehlt sich der gegenüber dem klassischen CGI der Einsatz von FastCGI.

    apt-get install libapache2-mod-fcgid libfcgi-dev

Die Installation von FastCGI nimmt die aktivierung des Moduls unter Apache selbstständig vor. Sollte das nicht der Fall sein, kann dieses nachträglich wie folgt gemacht werden.

    a2enmod fcgid

## Kompilieren und einrichten von MapServer
Der Mapserver wird aus dem aktuellen Release selbst kompiliert, da die unter Debian geführte Version (stable) veraltet ist.

Zum kompilieren werden cmake, gcc und g++ benötigt.

    apt-get install cmake gcc g++

Zusätzlich werden folgende Softwarepakte benötigt. Diese sind größtenteils zur Bild- und Textmanipulation notwendig, die beim Erzeugen der Kacheln essenziell sind.

    apt-get install libpng12-0 libpng12-dev libfreetype6 libfreetype6-dev libjpeg8 libjpeg8-dev zlib1g zlib1g-dev libproj0 libproj-dev libcurl3 libcurl4-gnutls-dev gdal-bin libgeos-3.3.3 libgeos-dev libxml2 libxml2-dev libpq5 libpq-dev libcairo2 libcairo2-dev libgdal1 libgdal-dev libfribidi-dev

Zum herunterladen und kompilieren der Quelltexte werden die nachfolgenden Verzeichnisse eingerichtet (diese können nach eigenen Ermessen angepasst werden).

    mkdir -p /mapping/mapserver/build
    mkdir /mapping/mapserver/source

Download und entpacken der aktuellen Version (6.4.1):

    cd /mapping/mapserver/source
    wget http://download.osgeo.org/mapserver/mapserver-6.4.1.tar.gz
    tar -xf mapserver-6.4.1.tar.gz

Kompilieren der Mapserver Quelldateien:

**Hinweis**: Aktuell werden durch das Fehlen des Paketes *harfbuzz* im Stable-Repository von Debian keine Schriften von Rechts nach Links und mit nicht lateinischen Buchstaben (z.B. Arabisch) unterstützt.

    cd /mapping/mapserver/build
    cmake /mapping/mapserver/source[entpacktes Verzeichnis] -DWITH_HARFBUZZ=0 -DWITH_FRIBIDI=0
    make
    make install
    
Der jetzt erstellte Mapserver muss in das aktuelle CGI-BIN Verzeichnis (siehe *cat /etc/apache2/sites-available/default | grep 'cgi-bin'*, bei Bedarf anpassen) gelinkt werden.

    ln -s /usr/local/bin/mapserv /usr/lib/cgi-bin/mapserv

## Kompilieren, einrichten und konfigurieren vom Mapcache
### Mapcache kompilieren und einrichten
Der Mapcache wird aus dem aktuellen Release selbst kompiliert, da die unter Debian geführte Version (stable) veraltet ist.

Zum kompilieren werden cmake, gcc und g++ benötigt.

    apt-get install cmake gcc g++

Zusätzlich werden folgende Softwarepakte benötigt. 

    apt-get install apache2-prefork-dev libpcre3-dev libaprutil1-dev libapr1-dev libpixman-1-dev libsqlite3-dev

Zum herunterladen und kompilieren der Quelltexte werden die nachfolgenden Verzeichnisse eingerichtet (diese können nach eigenen Ermessen angepasst werden).

	mkdir -p /mapping/mapcache/build
    mkdir /mapping/mapcache/source

Download und entpacken der aktuellen Version (1.2.1):

	cd /mapping/mapcache/source
	wget https://github.com/mapserver/mapcache/archive/rel-1-2-1.tar.gz
	tar -xf rel-1-2-1.tar.gz

Kompilieren der Mapcache Quelldateien:

	cd /mapping/mapcache/build
	cmake /mapping/mapcache/source[entpacktes Verzeichnis]
	make
	make install

Erzeugtes Modul in das Apache Modules Verzeichnis linken:

	ln -s /mapping/mapcache/build/apache/mod_mapcache.so /usr/lib/apache2/modules/mod_mapcache.so

Apache Konfiguration ergänzen um:

	LoadModule mapcache_module /usr/lib/apache2/modules/mod_mapcache.so

Den Apache Service anschließend neustarten und kontrollieren, dass das neu erstellte Mapcache-Modul geladen ist.

	service apache2 restart
	apache2ctl -M

### Mapcache konfigurieren

Erzeugen eines Cache-Ordners und Zugriffsrechte gewähren.

	mkdir mkdir /mapping/mapcache/cache
	chown -R www-data:www-data /mapcache/cache

Erzeugen einer Mapcache Konfigurationsdatei unter GitHub entnommen werden):

	cd /mapping/mapcache
	touch mapcache.xml

Eine Beispielhafte und auch notwendige Konfiguration (sonst startet Apache nicht) kann dem [Mapcache-Repository](https://github.com/mapserver/mapcache/blob/master/mapcache.xml.sample) entnommen werden.

Umgebungsvariable in /etc/environment eintrage:

	MAPCACHE_CONFIG_FILE=/mapping/mapcache/mapcache.xml

Apache-Konfiguration erweitern:

	<IfModule mapcache_module>
		<Directory /usr/lib/apache2/modules>
			Order Allow,Deny
			Allow from all
		</Directory>
		MapCacheAlias /mapcache /mapping/mapcache/mapcache.xml"
	</IfModule>
	
	<IfModule mod_fcgid.c>
		IPCCommTimeout 120
		MaxProcessCount 10
		FcgidInitialEnv "MAPCACHE_CONFIG_FILE" "/mapping/mapcache/mapcache.xml"
		<Location /map.fcgi>
			Order Allow,Deny
			Allow from all
			SetHandler fcgid-script
		</Location>
		ScriptAlias /map.fcgi "/usr/local/bin/mapcache"
	</IfModule>

**Hinweis**: Ab Apache 2.4 wird aus *Allow from all* und *Order Allow, Deny* -> der Einzeiler *Require all granted*