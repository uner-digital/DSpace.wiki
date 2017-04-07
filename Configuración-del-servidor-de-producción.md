* [Cronjobs](https://github.com/uner-digital/DSpace/wiki/Configuraci%C3%B3n-del-servidor-de-producci%C3%B3n#cronjobs)
  * [Archivos de cronjobs](https://github.com/uner-digital/DSpace/wiki/Configuraci%C3%B3n-del-servidor-de-producci%C3%B3n#archivos-de-cronjobs)
  * [Validar sintaxis de cronjobs](https://github.com/uner-digital/DSpace/wiki/Configuraci%C3%B3n-del-servidor-de-producci%C3%B3n#validar-sintaxis-de-cronjobs)
  * [Logs de cronjobs](https://github.com/uner-digital/DSpace/wiki/Configuraci%C3%B3n-del-servidor-de-producci%C3%B3n#logs-de-cronjobs)
  * [Cronjobs de DSpace](https://github.com/uner-digital/DSpace/wiki/Configuraci%C3%B3n-del-servidor-de-producci%C3%B3n#cronjobs-de-dspace)
* [Rotación de logs](https://github.com/uner-digital/DSpace/wiki/Configuraci%C3%B3n-del-servidor-de-producci%C3%B3n#rotaci%C3%B3n-de-logs)
  * [logrotate](https://github.com/uner-digital/DSpace/wiki/Configuraci%C3%B3n-del-servidor-de-producci%C3%B3n#logrotate)
  * [Archivos de log](https://github.com/uner-digital/DSpace/wiki/Configuraci%C3%B3n-del-servidor-de-producci%C3%B3n#archivos-de-log)
* [Tomcat web container](https://github.com/uner-digital/DSpace/wiki/Configuraci%C3%B3n-del-servidor-de-producci%C3%B3n#tomcat-web-container)
* [Apache como proxy reverso](https://github.com/uner-digital/DSpace/wiki/Configuraci%C3%B3n-del-servidor-de-producci%C3%B3n#apache-como-proxy-reverso)
* [Base de datos](https://github.com/uner-digital/DSpace/wiki/Configuraci%C3%B3n-del-servidor-de-producci%C3%B3n#base-de-datos)
  * [Configurar database driver](https://github.com/uner-digital/DSpace/wiki/Configuraci%C3%B3n-del-servidor-de-producci%C3%B3n#configurar-database-driver)
  * [pgcrypto](https://github.com/uner-digital/DSpace/wiki/Configuraci%C3%B3n-del-servidor-de-producci%C3%B3n#pgcrypto)
  * [Conexiones](https://github.com/uner-digital/DSpace/wiki/Configuraci%C3%B3n-del-servidor-de-producci%C3%B3n#configuraci%C3%B3n-de-conexiones)
* [Handle (Identificadores persistentes)](https://github.com/uner-digital/DSpace/wiki/Configuraci%C3%B3n-del-servidor-de-producci%C3%B3n#handle)
* [Actualizar aplicación](https://github.com/uner-digital/DSpace/wiki/Configuraci%C3%B3n-del-servidor-de-producci%C3%B3n#actualizar-aplicaci%C3%B3n)
* [Revisión de logs](https://github.com/uner-digital/DSpace/wiki/Configuraci%C3%B3n-del-servidor-de-producci%C3%B3n#revisi%C3%B3n-de-logs)


## Cronjobs

Dentro de las tareas de línea de comandos, existen un conjunto de ellas que necesitan ejecutarse frecuentemente a través del uso de [cronjobs](https://en.wikipedia.org/wiki/Cron#Overview). En sistemas basados en Debian, existen [configuraciones de cronjobs](https://debian-administration.org/article/56/Command_scheduling_with_cron) a distintos niveles, pero en particular, nuestras configuraciones de cronjobs las tendremos *centralizadas* en archivos bajo el directorio `/etc/cron.d/`.

#### Archivos de cronjobs
El sistema ejecutará las cronjobs configuradas bajo el directorio `/etc/cron.d/`. Existen 2 archivos de cronjobs cuyo contenido se encuentran en los siguientes archivos:
* [cron.d-backups](https://github.com/uner-digital/DSpace/blob/master/dspace/config/cron.d-backups)
* [cron.d-dspace](https://github.com/uner-digital/DSpace/blob/master/dspace/config/cron.d-dspace)

#### Validar sintaxis de cronjobs
Para validar las sintaxis de las cronjobs de forma inmediata, podemos utilizar una herramienta llamada [chkcrontab](https://pypi.python.org/pypi/chkcrontab). Por defecto, el script sólo valida sintaxis y retorna los errores encontrados a la salida estándar.

Para usarlo hay que:
1. Descargar el [.tar.gz](https://pypi.python.org/packages/0b/d9/43d725bea993478b12858a3b56de0b97c1f932083372a60ef8f376d5b9fc/chkcrontab-1.7.tar.gz) y descomprimirlo.
2. Ejecutar el siguiente comando en el directorio de descompresión:
```bash
./chkcrontab /path/to/cronjob/file
```

Si hay un error, simplemente lo indicará en la salida sin realizar ninguna otra acción, por ejemplo:
```
Checking correctness of test_crontab
E: 3: Bad comment
e:    LINE_ERROR: Failed to parse line.
W: 7: BAD=$VAR
w:    SHELL_VAR: Variable assignments in crontabs are not like shell.  $VAR is not expanded.

``` 

#### Logs de cronjobs
A medida que las cronjobs se van ejecutando, su salida se guarda en el archivo de log del sistema ubicado en **/var/log/syslog**:
```bash
user@machine:~$ cat /var/log/syslog
Mar 15 07:19:46 machine rsyslogd: [origin software="rsyslogd" swVersion="8.4.2" x-pid="874" x-info="http://www.rsyslog.com"] rsyslogd was HUPed
Mar 15 07:39:01 machine CRON[27669]: (root) CMD (   cd / && run-parts --report /etc/cron.hourly)
Mar 15 08:00:01 machine CRON[27722]: (dspace_user) CMD ($DSPACE/bin/dspace generate-sitemaps > /dev/null)
Mar 15 08:39:01 machine CRON[27848]: (root) CMD (   cd / && run-parts --report /etc/cron.hourly)
Mar 15 09:01:01 machine CRON[27902]: (dspace_user) CMD ($DSPACE/bin/dspace oai import > /dev/null)
Mar 15 09:39:01 machine CRON[28026]: (root) CMD (   cd / && run-parts --report /etc/cron.hourly)
Mar 15 10:39:01 machine CRON[28168]: (root) CMD (   cd / && run-parts --report /etc/cron.hourly)
Mar 15 11:39:01 machine CRON[28312]: (root) CMD (   cd / && run-parts --report /etc/cron.hourly)
```
#### Cronjobs de DSpace
Algunas de las tareas ejecutadas desde las cronjobs son las siguientes
* `./bin/dspace packager -d -a -t AIP -e alira@sedici.unlp.edu.ar -u -i 11746/0 $DSPACE_BACKUP_DIR/backups/aip/aip-site.zip`: a través de este comando se generan AIPs una vez por semana de todos los DSpaceObjects del sitio (11746/0).
* `./bin/dspace generate-sitemaps`: a través de este comando actualizamos el arbol de páginas o [sitemap](https://wiki.duraspace.org/display/DSDOC6x/Installing+DSpace#InstallingDSpace-GoogleandHTMLsitemaps) de nuestro sitio para favorecer una mejor indexación del sitio por parte de los motores de búsqueda como Google, Bing, DuckDuckGo, etc.
* `./bin/dspace index-discovery`: a través de este comando se actualiza el índice de búsqueda ('search') con los últimos cambios sobre los DSpaceObjects en el repositorio.
* `./bin/dspace index-discovery -o`: a través de este comando se optimiza el índice de búsqueda.
* `./bin/dspace sub-daily`: a través de este comando se realiza el envío de emails a los usuarios suscriptos a una colección o comunidad.
* `./bin/dspace filter-media -m100 -q`: a través de este comando se ejecutan "silenciosamente" todos los [filters media](https://wiki.duraspace.org/display/DSDOC6x/Mediafilters+for+Transforming+DSpace+Content) configurados en [dspace.cfg](https://github.com/uner-digital/DSpace/blob/dspace-cic-6.0-rc2.2/dspace/config/dspace.cfg#L334) sobre los primeros 100 bitstreams pendientes de procesar.
* `./bin/dspace oai import`: a través de este comando se actualiza el índice SOLR utilzado por la aplicación OAI 2.1 ('oai') con los últimos cambios sobre los DSpaceObjects en el repositorio.

Para más información dirigirse a la página sobre las [CLI operations](https://wiki.duraspace.org/display/DSDOC6x/Command+Line+Operations) en la documentación de DSpace.

## Rotación de logs

Periódicamente en el servidor es necesario hacer una rotación de los archivos de logs (o [log rotation](https://en.wikipedia.org/wiki/Log_rotation)) debido a que éstos pueden llegar a crecer excesivamente de tamaño (varias decenas de GBs) y consumir el espacio libre disponible. Rotar los archivos significa un conjunto de acciones:
* reducir el tamaño del archivo original
* almacenar antiguas entradas de logs en distintos archivos de rotación
* eliminar archivos de logs rotados a medida que pasa el tiempo
* comprimir archivos de rotación
* etc.

#### logrotate
Mediante [logrotate](https://linux.die.net/man/8/logrotate) se pueden realizar rotaciones de forma automática. Por ejemplo, podemos especificar que se rote periódicamente el archivo `solr.log` (que con el paso del tiempo crece excesivamente):
**/etc/logrotate.d/dspace**
```bash
/path/to/solr.log
{
  su dspace dspace
  missingok
  notifempty
  weekly
  size 100M
  rotate 5
  copytruncate
  compress
  delaycompress
}
```

#### Archivos de log

Los siguientes son archivos de logs a considerar para su rotación cuando se trabaja con DSpace:
* $[DSPACE_INSTALL_DIR]/log/dspace.log
* $[DSPACE_INSTALL_DIR]/log/solr.log
* $[DSPACE_INSTALL_DIR]/log/checker.log
* /var/log/tomcatX/catalina.out 

## Tomcat Web Container

Tomcat es el web container que normalmente se utiliza para hacer un *deploy* de las [aplicaciones](https://github.com/uner-digital/DSpace/wiki/Arquitectura#aplicaciones) que DSpace ofrece. Al momento de instalarlo hay que tener una serie de consideraciones para evitar problemas posteriormente. Leer en la [documentación oficial](https://wiki.duraspace.org/display/DSDOC6x/Installing+DSpace#InstallingDSpace-ServletEngine(ApacheTomcat7orlater,Jetty,CauchoResinorequivalent)) para averiguar las configuraciones recomendadas para Tomcat.

## Apache como Proxy reverso

En un servidor de producción para aplicaciones DSpace, generalmente se utiliza un Apache Web Server como punto de entrada a DSpace. En este caso podemos configurar Apache Web como un *proxy reverso* o *inverso* para ocultar los servidores que contienen realmente las aplicaciones web. En este enfoque, DSpace es levantado por un Web Container, como por ejemplo Apache Tomcat, y todas las solicitudes hacia Tomcat son manejadas primero por Apache Web Server y luego son pasadas a Tomcat.

![Apache como Proxy Reverso](https://cloud.githubusercontent.com/assets/6214284/24049728/aceeb8ca-0b0b-11e7-8433-c81b4eb902bf.png)

Leer en la documentación de DSpace la sección [Using SSL on Apache HTTPD in front of Tomcat (running on ports 80 and 443)](https://wiki.duraspace.org/display/DSDOC6x/Installing+DSpace#InstallingDSpace-UsingSSLonApacheHTTPDinfrontofTomcat(runningonports80and443)).

## Base de datos

#### Configurar database driver
Cuando DSpace utiliza [PostgreSQL](https://www.postgresql.org/) como base de datos, hay que configurar agregar las siguientes configuraciones:
```php
# JDBC Driver
db.driver = org.postgresql.Driver

# Database Dialect (for Hibernate)
db.dialect = org.dspace.storage.rdbms.hibernate.postgres.DSpacePostgreSQL82Dialect
```
Esta configuración es utilizada por [Hibernate](http://hibernate.org/) para saber qué dialecto utilizará para comunicarse con la base de la datos.

#### pgcrypto
Además sera necesario instalar la extensión [pgcrypto](https://www.postgresql.org/docs/9.4/static/pgcrypto.html) en la base de datos creada para DSpace:
```bash
psql -U postgres -h localhost <dspace_database_name> -c "CREATE EXTENSION pgcrypto;"
```

Para poder instalar esta extensión será necesario previamente haberlo instalado las [dependencias](https://github.com/uner-digital/DSpace/wiki/Entorno-de-desarrollo#1-instalaci%C3%B3n-de-dependencias) `postgresql-contrib postgresql-contrib-9.X`

#### Configuración de conexiones

Desde la configuración de DSpace puede configurarse el máximo de conexiones concurrentes y el máximo de conexiones activas pero ociosas (idle). Es necesario configurar estos parámetros considerando la cantidad memoria en el servidor de base de datos, logrando un balance entre la cantidad de conexiones máximas y conexiones idle.
```php
# Maximum number of DB connections in pool (default = 30)
db.maxconnections = 30

# Maximum time to wait before giving up if all connections in pool are busy (milliseconds) (default = 5000ms or 5 seconds)
db.maxwait = 5000

# Maximum number of idle connections in pool (default = -1, unlimited)
db.maxidle = 20
```
En la [documentación](https://wiki.postgresql.org/wiki/Number_Of_Database_Connections) de PostgreSQL puede encontrarse más información.

## Handle

El uso de identificadores persistentes como los de Handle ofrece una identificación estable de los objetos en el repositorio, que pueden ser referenciados a lo largo del tiempo.

El protocolo de Handle esta basado en TCP, es por eso que la instalación en el servidor debe ser capaz de recibir y hacer broadcast en los puertos TCP 2641 y 8000. Si la instalación del servidor se encuentra detrás de un firewall, chequear que el puerto 2641 y el 8000 también estén abiertos en el firewall.

### Activación del servicio de Handle

Para configurar el repositorio para que corra el servidor handle, correr el siguiente comando:
```bash
    [dspace]/bin/dspace make-handle-config [dspace]/handle-server
```
Asegurarse que `[dspace]/handle-server` coincida con el valor de la propiedad `handle.dir` en  `dspace.cfg` 

Editar el archivo resultante `[dspace]/handle-server/config.dct` para incluir las siguientes líneas en `server_config`:
```php
    "storage_type" = "CUSTOM"
    "storage_class" = "org.dspace.handle.HandlePlugin"
```
Esta configuración le dice al servidor Handle que tomé información sobre handles individuales desde el código en DSpace. Una vez creado el archivo de configurar, es necesario ir a http://hdl.handle.net/4263537/5014 para subir el archivo sitebndl.zip generado. 

La página donde se sube el archivo va a preguntar por cierta información de contacto. Luego un administrador va a crear el prefijo(nombre de autoridad) en el servicio raiz (conocido como Global Handle Registry), y le notificará cuando esto ocurra. No se puede continuar con la instalación del servidor hasta que se reciba mas información relacionado al nombre de autoridad

Cuando CNRI le haya enviado el prefijo, sera necesario editar el archivo `config.dct`. Este archivo se puede encontrar en `/[dspace]/handle-server`. Buscar por `"300:0.NA/YOUR_NAMING_AUTHORITY"`. Remplazar `YOUR_NAMING_AUTHORITY` con el prefijo recibido.
Ahora iniciar el servidor de handle:

`[dspace]/bin/start-handle-server`

### Log de handle

Los archivos de log de handle se encuentran en:

    [dspace]/log/handle-server.log
    [dspace]/log/handle-plugin.log

## Actualizar aplicación

Existe un script de actualización automática de la aplicación, ubicado en [`$[DSPACE_SRC_DIR]/build.sh`](https://github.com/uner-digital/DSpace/blob/master/build.sh). Sólo requiere la clave del usuario cada vez que se ejecuta (debido al apagado e reinicio de servidor Tomcat que debe ejecutarse mediante `sudo`).

```bash
##########################
#USO: ./build.sh {dev|prod} 
#
#MODOS DE EJECUCIÓN
#    dev [DESARROLLO]: se compila el proyecto utilizando el profile de desarrollo (development) de Mirage2, y además se ejecutan backups de la base de datos y archivos de configuración del directorio de instalación. En este modo, los archivos CSS y Javascript generados por Mirage2 no pasan por un proceso de 'minification'. 
#    prod [PRODUCCIÓN]: en este modo, todos los archivos CSS y Javascript generados por Mirage2 pasaron por una 'minification'. 
# 
# VARIABLES CONFIGURABLES --> El script cuenta con algunas variables dependientes del entorno de ejecución, por lo que conviene editarlas antes de ejecutarlo... 
# IMPORTANTE --> El script debe ejecutarse configurando la consola como "Login Shell", sino fallará la compilación de Mirage2... Para ésto, ejecutar /bin/bash --login antes de ejecutar el script, ó ejecutar el script de la siguiente forma: /bin/bash --login -c "./build.sh {dev|prod}". 
##########################
```

Para la actualización del entorno de producción solo bastaría con ejecutar
```bash
/bin/bash --login
./build.sh prod
```

El script en modo producción realiza lo siguiente:
  * Backups de base de datos y archivos de configuración [dspace]/config.
  * Actualización de código fuente desde github.
  * Apagado e Inicio de Tomcat
  * Compilación e instalación de las apps.
    * Compilación de Mirage2 en modo producción (minificación de archivos .js y .css).
  * Borrado de antiguos directorios de backups.

## Revisión de logs

* DSpace log: 
  * **[dspace]/log/dspace.log** (generalmente)
* Solr log: 
  * **[dspace]/log/solr.log** (generalmente)
* Tomcat log directory: 
  * **[tomcat]/logs** (generalmente)
  

  > **[tomcat]** instalación de tomcat.

* (Sólo para XMLUI) Cocoon log: 
  * **[dspace]/log/cocoon.log**


Para ver el log de dspace en tiempo real, se puede ejecutar el siguiente comando en linux

```
tail -F /var/logs/dspace.log
```

que dará una salida similar a 

```
2009-05-18 12:52:45,935 WARN  org.dspace.app.webui.servlet.DSpaceServlet @ name\
@place:session_id=F32DD4066DD475B8841A2A2204961B9A:ip_addr=1.2\
.3.4:database_error:org.postgresql.util.PSQLException: ERROR: duplicate key \
violates unique constraint "metadatafieldregistry_pkey"
org.postgresql.util.PSQLException: ERROR: duplicate key violates unique constra\
int "metadatafieldregistry_pkey"
        at org.postgresql.core.v3.QueryExecutorImpl.receiveErrorResponse(QueryE\
xecutorImpl.java:1525)
```