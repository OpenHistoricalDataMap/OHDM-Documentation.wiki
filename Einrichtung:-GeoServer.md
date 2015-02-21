# Einrichtung: GeoServer

**Sollte der Tomcat-Server bereits installiert sein, bitte trotzdem den Punkt "Tomcat-Performance optimieren" beachten!**

*Folgende Installationshinweise wurden unter Ubuntu 12.04 getestet*

## Installation von Java 7

    sudo apt-get install python-software-properties
    sudo add-apt-repository ppa:webupd8team/java

Mit Enter bestätigen und anschließend:

    sudo apt-get update

Nun wird Java 7 folgendermaßen installiert:

    sudo apt-get install oracle-java7-installer

Während der Installation die Lizenzbestimmungen mit **Ok** und **Yes** bestätigen. Je nach
Internetverbindung kann die Installation mehrere Minuten dauern.


## Installation von Tomcat
    sudo apt-get install tomcat7 tomcat7-admin

Anschließend muss in der Tomcat Konfiguration der Pfad zur Java-Runtime gesetzt
werden:

    sudo nano /etc/default/tomcat7
    
und dort:

    JAVA_HOME=/usr/lib/jvm/java-7-oracle

ans Ende der Datei anfügen. Speichern mit Strg+X, dann Y und mit Enter bestätigen.

### Tomcat-Performance optimieren

Der Tomcat-Server wird standardmäßig mit sehr wenig Ressourcen ausgeführt. Das führt dazu, dass komplexere Renderanfragen fehlschlagen und die Administrationsoberfläche des GeoServers unerträglich langsam ist. Daher sollten abschließend die JVM-Parameter für den Tomcat optimiert werden.

Zunächst folgende Konfigurationsdatei öffnen:

    sudo vim /etc/default/tomcat7

Anschließend nach folgender Zeile suchen:

    JAVA_OPTS="-Djava.awt.headless=true -Xmx256m -XX:+UseConcMarkSweepGC"

Der **-Xmx256m** Parameter sorgt dafür, dass dem Tomcat und somit dem Geoserver nur **256MB an Arbeitsspeicher** zur Verfügung stehen.

Diese Zeile daher durch folgende Zeilen ersetzen:

    HEAP="-Xms2048m -Xmx2048m"
    NEW="-XX:NewSize=256m -XX:MaxNewSize=256m"
    RMIGC="-Dsun.rmi.dgc.client.gcInterval=600000 -Dsun.rmi.dgc.server.gcInterval=600000"
    PGC="-XX:+UseParallelGC"
    PERM="-XX:PermSize=256m -XX:MaxPermSize=256m"
    DEBUG="-verbose:gc -XX:+PrintTenuringDistribution"
    DUMP="-XX:+HeapDumpOnOutOfMemoryError"
    SERVER="-server"
    JAVA_OPTS="-Djava.awt.headless=true $HEAP $NEW $RMIGC $PGC $PERM $DEBUG $DUMP $SERVER"

Den Tomcat neustarten:

    sudo /etc/init.d/tomcat7 restart
   
Überprüfen, ob der Tomcat mit den geänderten Parametern gestartet wurde:

    ps aux | grep tomcat7

Sollte das nicht der Fall sein, müssen die JAVA_OPTS ggf. irgendwo anders konfiguriert werden. Im Zweifel googlen!

Wenn alles geklappt hat, kann der Geoserver nun auf maximal 2GB Arbeitsspeicher zugreifen. Je mehr Arbeitsspeicher er erhält, desto effizienter kann er rendern. Die **HEAP="-Xms2048m -Xmx2048m"** Zeile sollte daher entsprechend an die Serverhardware angepasst werden. Auf dem Cluster (hadoop05) werden beispielsweise 80GB an Arbeitsspeicher reserviert.






Weitere Informationen zu den einzelnen Parametern finden sich hier:
[http://www.oracle.com/technetwork/java/javase/tech/vmoptions-jsp-140102.html](http://www.oracle.com/technetwork/java/javase/tech/vmoptions-jsp-140102.html)

### Tomcat Admin-Interface zugreifbar machen

Damit auf das das Admin-Interface zugegriffen werden kann, folgende Datei öffnen:

    /var/lib/tomcat7/conf/tomcat-users.xml

**Hinweis: Der Pfad kann ggf. abweichen!**

Am Ende der Datei sollte folgende Zeile zu finden sein:

    </tomcat-users>

Diese mit folgenden Zeilen ersetzen:

    <role rolename="tomcat"/>
    <role rolename="role1"/>
    <role rolename="manager-gui"/>
    <user username="tomcat" password="tomcat"
    roles="tomcat,manager-gui"/>
    <user username="both" password="tomcat"
    roles="tomcat,role1"/>
    <user username="role1" password="tomcat" roles="role1"/>
    </tomcat-users>
   
**Bei einem Produktivsystem bitte unbedingt eine Andere, Sicherere User/Passwort Kombination verwenden!**

Zum Übernehmen der Einstellungen den Tomcat neustarten:

    sudo /etc/init.d/tomcat7 restart

## Installation des Geoservers

Der Geoserver wird als sog. Webarchive installiert.
Dies findet sich auf der Offiziellen Geoserver Website: http://geoserver.org/download/
Dort Stable auswählen. (Beim Entstehungszeitpunkt dieses Dokuments war das Geo-
Server 2.6.2) Anschließend im Bereich **Packages** den Link **Web Archive** auswählen
und herunterladen und entpacken:

    unzip geoserver-2.6.2-war.zip

**Wichtig:** Standardmäßig sind .war Dateien auf 50MB limitiert. Der GeoServer ist jedoch ein wenig größer. Damit man ihn aus dem Webinterface heraus installieren kann, muss noch eine Änderung in der Konfiguration von Tomcat vorgenommen werden:

    /usr/share/tomcat7-admin/manager/WEB-INF/web.xml

Anschließend folgende Zeilen suchen:

    <multipart-config>
      <!-- 50MB max -->
      <max-file-size>52428800</max-file-size>
      <max-request-size>52428800</max-request-size>
      <file-size-threshold>0</file-size-threshold>
    </multipart-config>

Dann die beiden Werte von **52428800** auf **62914560** ändern und speichern.

Anschließend in einem beliebigem Browser den Tomcat-Manager aufrufen:

    http://localhost:8080/manager/html

und dort mit den im vorherigen Schritt festgelegtem Login einloggen. Im Standardfall wäre dies:

    username: tomcat
    passwort: tomcat

Dort beim Punkt **WAR file to deploy** auf **Browse** klicken und dort die entpackte **geoserver.war** Datei auswählen und auf **Deploy** klicken. Dies kann nun ein wenig dauern. Wenn alles geklappt hat, sollte der Geoserver in der Applications Liste aufgelistet werden.

Der Geoserver ist dann unter

    http://localhost:8080/geoserver/

erreichbar und kann Konfiguriert werden. Der Standardzugang ist:

    username: admin
    passwort: geoserver

**Später bitte auch hier Nutzernamen und Passwort ändern!**

## Installation von PostGIS

Eine lokale Installation von PostGIS ist nicht nötig, wenn direkt auf den OHDM Server zugegriffen werden soll. Wer aber lokal mit einer eigenen Datenbank herumexperimentieren möchte, kann sie wie folgt installieren:

### GEOS kompilieren

    sudo apt-get install build-essential postgresql-9.1 postgresql-server-dev-9.1 libxml2-dev
    sudo apt-get install libproj-dev libjson0-dev xsltproc docbook-xsl docbook-mathml
    sudo apt-get install libgdal1-dev

    wget http://download.osgeo.org/geos/geos-3.3.9.tar.bz2
    tar xfj geos-3.3.9.tar.bz2
    cd geos-3.3.9
    ./configure
    make
    sudo make install
    cd ..

### PostGIS kompilieren

    wget http://download.osgeo.org/postgis/source/postgis-2.0.6.tar.gz
    tar xfz postgis-2.0.6.tar.gz
    cd postgis-2.0.6
    ./configure
    make
    sudo make install
    sudo ldconfig
    sudo make comments-install

### Command-line tools verfügbar machen

    sudo ln -sf /usr/share/postgresql-common/pg_wrapper /usr/local/bin/shp2pgsql
    sudo ln -sf /usr/share/postgresql-common/pg_wrapper /usr/local/bin/pgsql2shp
    sudo ln -sf /usr/share/postgresql-common/pg_wrapper /usr/local/bin/raster2pgsql

### PostGIS templates generieren

    sudo -u postgres createdb template_postgis
    sudo -u postgres psql -d template_postgis -c "UPDATE pg_database SET datistemplate=true WHERE datname='template_postgis'"
    sudo -u postgres psql -d template_postgis -f /usr/share/postgresql/9.1/contrib/postgis-2.0/postgis.sql
    sudo -u postgres psql -d template_postgis -f /usr/share/postgresql/9.1/contrib/postgis-2.0/spatial_ref_sys.sql
    sudo -u postgres psql -d template_postgis -f /usr/share/postgresql/9.1/contrib/postgis-2.0/postgis_comments.sql

### Raster Support hinzufügen

    sudo -u postgres psql -d template_postgis -f /usr/share/postgresql/9.1/contrib/postgis-2.0/rtpostgis.sql
    sudo -u postgres psql -d template_postgis -f /usr/share/postgresql/9.1/contrib/postgis-2.0/raster_comments.sql

### Topologie support hinzufügen

    sudo -u postgres psql -d template_postgis -f /usr/share/postgresql/9.1/contrib/postgis-2.0/topology.sql
    sudo -u postgres psql -d template_postgis -f /usr/share/postgresql/9.1/contrib/postgis-2.0/topology_comments.sql

Damit ist der Geoserver vollständig installiert.