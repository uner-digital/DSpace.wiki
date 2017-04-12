 * [Dependencias](https://github.com/uner-digital/DSpace/wiki/Entorno-de-desarrollo#dependencias-dspace)
 * [Descarga de fuentes](https://github.com/uner-digital/DSpace/wiki/Entorno-de-desarrollo#descarga-de-fuentes)
 * [Base de datos](https://github.com/uner-digital/DSpace/wiki/Entorno-de-desarrollo#base-de-datos)
 * [Mirage 2](https://github.com/uner-digital/DSpace/wiki/Entorno-de-desarrollo#mirage2)
 * [Compilación y empaquetado: maven y ant](https://github.com/uner-digital/DSpace/wiki/Entorno-de-desarrollo#compilación-y-empaquetado)
 * [IDE](https://github.com/uner-digital/DSpace/wiki/Entorno-de-desarrollo#ide)
 * [Deploy](https://github.com/uner-digital/DSpace/wiki/Entorno-de-desarrollo#deployment)

## Dependencias DSpace

Los siguientes son los requisitos comúnes de DSpace en su [v6.0](https://wiki.duraspace.org/display/DSDOC6x/Installing+DSpace#InstallingDSpace-PrerequisiteSoftware).

* Sistema Operativo Unix-like
* Oracle Java JDK 8 (ó OpenJDK 8)
  * Configurarlo desde Eclipse.
  * IMPORTANTE: si se instala la _OpenJDK_, instalar el paquete openjdk-8-jdk (_no_ instalar openjdk-8-jre, ya que necesitamos el paquete para desarrollo).
* Apache Maven 3.0.5+
  * JDK 1.6 o superior
  * Internet Connection
* Apache Ant 1.8+
* PostgreSQL 9.4 o superior
  * A partir de DSpace 6.x se necesita esta versión de PostgreSQL para poder instalar [pgcrypto](https://www.postgresql.org/docs/9.4/static/pgcrypto.html) en la base de datos.
* Tomcat 8.x
  * Tener en cuenta que algunas versiones de Tomcat ocasionan algunos [problemas](https://wiki.duraspace.org/display/DSDOC6x/Installing+DSpace#InstallingDSpace-ServletEngine(ApacheTomcat7orlater,Jetty,CauchoResinorequivalent)) en DSpace.

## Descarga de fuentes

> Constantes:
* _[dspace-source]_ → Directorio donde se descomprimió/clonó el código fuente de Dspace del repositorio; por ej: /home/user/dspace/DSpace_master
* _[dspace]_ → Directorio donde se intalará el código DSpace a partir de un paquete de instalación creado a partir del fuente.
* _[tomcat]_ → Directorio de instalación de Tomcat 8.

##### (1) Instalación de dependencias
```bash
sudo apt-get update; sudo apt-get install git maven ant openjdk-8-jdk git postgresql-9.4 tomcat8 postgresql-contrib postgresql-contrib-9.4
```

Tener en cuenta que el nombre de algunos paquetes puede variar en distintas distribuciones Linux, además que pueden cambiar las versiones explícitas en el nombre del paquete.

##### (2) Obtener el código fuente

Para poder obtener el código fuente hay 2 alternativas.

a) Descargar y descomprimir el *.zip* con los archivos del repositorio en Github, en el directorio [dspace-source]. 
> Tener en cuenta que esta forma de conseguir el código fuente no nos sirve para el desarrollo a través de GIT.    

b) Crear el directorio [dspace-source] y hacer un clone del repositorio [uner-digital/DSpace](https://github.com/uner-digital/DSpace.git) en Github
```bash
~$ mkdir [dspace-source]
~$ cd [dspace-source]
~$ git clone https://github.com/uner-digital/DSpace.git
```
Mediante esta forma, podemos mantener sincronizado el código con el repositorio remoto https://github.com/uner-digital/DSpace.git a través de GIT.

## Base de datos
Antes de utilizar DSpace hay que crear y configurar la base de datos.
##### (1) Preparación de la BBDD

Se crea un usuario en PostgreSQL que accederá a la base de datos de DSpace. En este caso de ejemplo, el usuario se llama _"dspace_user"_
```bash
~$ sudo su -c "createuser -d -P -R -S dspace_user" postgres
#Enter password for new role:
#Enter it again:
```

##### (2) Crear la BBDD

Se crea la base de datos en PostgreSQL que usará DSpace. El dueño de la misma es _"dspace_user"_.
```bash
~$ sudo su -c "createdb -U dspace_user -O dspace_user -E UNICODE dspace_repo -h localhost" postgres
#password (de dspace_user)
```
Luego instalamos *pgcrypto* (sólo necesario para DSpace v6.0 o +)
```bash
# Login to the database as a superuser, and enable the pgcrypto extension on this database
psql -U postgres -h localhost dspace_repo -c "CREATE EXTENSION pgcrypto;"
```

*NOTA*: notar que las relaciones/tablas en la BBDD se crean (automáticamente) cuando se inicia por primera vez la aplicación de DSpace.

## Mirage2

Mirage2 es uno de los estilos visuales más modernos que ofrece el frontend de DSpace. Para instalarlo hay que seguir una serie de pasos.

#### Dependencias
**Mirage 2** hace uso de dos importantes dependencias: [Node.js](https://nodejs.org/) y [Ruby](https://www.ruby-lang.org/). Esto se debe a que utiliza un conjunto de librerías que dependen de ellas para el desarrollo de este nuevo tema:
```
NodeJS
  |
   --> Bower
  |
   --> Grunt
  |
   --> HandleBars, Modernizr, etc
Ruby
  |
   --> Sass
  |
   --> Compass
```

> [!] Importante [!]
>
> **El usuario utilizado durante la instalación tiene que pertenecer al grupo `sudoer`**. Este es un requerimiento para poder instalar `rvm`.

#### Instalación de dependencias
*  ```curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.31.7/install.sh | bash```
* Cerrar y abrir nuevamente la terminal
* ```nvm install --lts=boron && nvm alias default lts/boron```

> Si aparece el siguiente error:
```nvm is not compatible with the npm config "prefix" option: currently set to "~/.nvm/versions/node/v6.10.0"```
ejecutar: ```nvm use --delete-prefix v6.10.0```. La v6.10.0 corresponde a una versión lts/boron...

* ```npm install -g bower && npm install -g grunt && npm install -g grunt-cli```
* ```curl -sSL https://get.rvm.io | bash -s stable --ruby``` 

> Si aparece el siguiente error: 
  ```gpg: Can't check signature: No public key```
  ejecutar:  ```gpg2 --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3```
 y luego volver a ejecutar el comando anterior. *Si el comando gpg2 anterior falla*, ejecutar:
```curl -sSL https://rvm.io/mpapis.asc | sudo gpg2 --import```, y luego volver a ejecutar el comando de instalación de rvm.

**NOTA**: *es necesario ejecutar este comando con un usuario que pertenezca a `sudoers` debido a que durante la instalación necesita instalar algunas dependencias en el sistema para que `rvm` se instale correctamente. (P.e. aparecerá un mensaje como el siguiente :`Installing required packages: gawk, g++, gcc, make, libc6-dev, libreadline6-dev, zlib1g-dev, libssl-dev, libyaml-dev, libsqlite3-dev, sqlite3, autoconf, libgmp-dev, libgdbm-dev, libncurses5-dev, automake, libtool, bison, pkg-config, libffi-dev`).*

* Cerrar la termina actual, volver a abrila y ejecutar ```rvm list```. Fijarse que versión de ruby aparece en el output (p.e. imagenemos que diga **ext-ruby-2.2.5-p319**).
*  Ejecutar el comando ```rvm --default use $ruby_version``` (donde dice ```$ruby_version``` habria que poner la version de ruby que en el paso anterior nos salió en el output).

> Si aparece el siguiente eror:
```RVM is not a function, selecting rubies with 'rvm use ...' will not work.```, configurar la terminal previamente como una "Login Shell" (fijarse en https://rvm.io/integration/gnome-terminal). Luego ejecutar el paso anterior nuevamente.

* ```gem install sass -v 3.3.14 && gem install compass -v 1.0.1```

#### Instalación de Mirage2
Para habilitar e instalar el tema de Mirage2 hay que configurar el archivo `dspace/config/xmlui.xconf`:

1. Dejar habilitado únicamente el theme Mirage2 **agregando** la siguiente línea en la sección `<theme>` de este archivo
```xml
<!-- Mirage2 Theme-->
<theme name="Mirage 2" regex=".*" path="Mirage2/" />
```

##### Compilación del theme
Tanto como para la primera compilacion como para posteriores compilaciones debido a cambios en el código, es necesario ejecutar el siguiente comando:
```xml
mvn clean package -Dmirage2.on=true -Dmirage2.deps.included=false -P mirage2_dev
```
El profile **mirage2_dev** sólo es utilizado para nuestro entorno de desarrollo y **NO debe ejecutarse** este profile en un entorno de producción (es decir, hay que *quitarle* el -P).

La documentacion completa se encuentra en https://github.com/DSpace/DSpace/tree/master/dspace-xmlui-mirage2#introduction.
## Compilación y empaquetado

##### Crear el directorio de instalación de Dspace

El directorio de instalación de DSpace contendrá todo el código de DSpace ya montado, con las dependencias resueltas y configurado, luego de ejecutar maven.
```bash
~$ cd [dspace-source]
~$ mkdir install
```

##### Crear y configurar el archivo **local.cfg**

En este archivo se colocan todas las configuraciones propias de la instancia actual de DSpace, por ejemplo: los datos de conexión a la base de datos, la dirección donde levantaremos DSpace, la configuración del servidor de correo para enviar correos desde la aplicación, etc. Este archivo no se encuentra versionado, por lo que para crearlo debemos hacer los siguiente:
```bash
cd [dspace-source]
cp local.cfg.EXAMPLE local.cfg
### Luego debemos editar este archivo con nuestras configuraciones particulares
```
Para más información ir a la [documentación de DSpace](https://wiki.duraspace.org/display/DSDOC6x/Configuration+Reference#ConfigurationReference-Thelocal.cfgConfigurationPropertiesFile).

##### Construir el paquete de instalación

Ahora se prosigue construir el instalador de DSpace. Simplemente se ejecutan los siguientes parámetros.

```bash
~$ cd [dspace-source]
~$ mvn clean package -Dmirage2.on=true -Dmirage2.deps.included=false -P mirage2_dev
```

> Si hay problemas en ésta etapa (puede ser que salte [esta excepción maven](https://cwiki.apache.org/confluence/display/MAVEN/MojoExecutionException)), puede llegar a ser que maven NO está usando la JDK correcta (aunque cuando se ejecute <code>java -version</code> si se indique la versión correcta). En Dspace v6 se necesita instalar la *Java JDK 7* cómo requerimiento mínimo.
Si se tiene un problema similar al de éste [enlace](http://stackoverflow.com/questions/13752519/how-to-change-maven-java-home), ejecutar la siguiente linea:
```bash
~$ JAVA_HOME=path_to_jdk_8 mvn package -Dmirage2.on=true -Dmirage2.deps.included=false -P mirage2_dev
```

Ésto permitirá que durante el tiempo de ejecución de <code>mvn</code> se utilice la JDK indicada en la variable de entorno *JAVA_HOME* (p.e. _/usr/lib/jvm/java-1.8.0-openjdk-i386/_).

**NOTA**: el directorio al que apunta *JAVA_HOME* debe ser el del entorno del desarrollo de java (es decir, debe contener todas las herramientas disponibles en JRE, como _tools.jar_).

##### Instalar el fuente de RIUNER

Ahora se procede a instalar RIUNER a partir del instalador, que se encuentra en el directorio _[dspace-source]/dspace/target/dspace-installer_. 
```bash
~$ cd [dspace-source]/dspace/target/dspace-installer
~$ ant fresh_install
```
En éste paso se ejecuta la orden <code>ant fresh_install</code> definida en el archivo **build.xml** en _[dspace-source]/dspace/target/dspace-installer_.


## IDE

El entorno de desarrollo es una de las cuestiones más importantes a considerar cuando se trabaja, ya que puede facilitarnos mucho las tareas de desarrollo, testing y colaboración.

### Eclipse IDE

[Eclipse](https://www.eclipse.org/) posee algunas variantes para el desarrollo en JAVA:
* _Eclipse IDE for Java EE Developers_: entorno orientado mas que nada para el desarrollo de aplicaciones web.
* _Eclipse IDE for Java Developers_: entorno básico para aplicaciones mas simples.

Podremos utilizar cualquiera de los dos entorno, sin embargo, el primero viene con ciertos paquetes instalados por defecto que nos será útiles, por ejemplo, herramientas para el desarrollo en JavaScript, entre varias mas.

##### Instalación

Para instalar Eclipse disponemos de distintas opciones, entre ellas:

* **Instalar desde consola**: 
  * Instalar (o desinstalar) desde consola usando el gestor de paquetes es una de las formas más fáciles de instalarlo, pero tenemos la contra que la aplicación se distribuye en varios lugares del sistema.
```bash
~$ sudo apt-get install eclipse
```
* **Instalar descargando el paquete**: 
  * Se puede descargar el instalador o el paquete completo de la última versión de eclipse en su [página de descargas](https://www.eclipse.org/downloads/eclipse-packages/). Si obtenemos el paquete completo, tendremos que descomprimir el archivo descargado y ya estaría listo para usarse. Con esta opcion localizamos todo el código en el directorio de nuestra preferencia.

```bash
~$ wget <url_to_eclipse_package>
~$ tar -xvf <eclipse_package>
~$ ./eclipse/eclipse
```

##### Plugin de Tomcat

Eclipse puede integrarse con un servidor web local, de tal forma de levantar aplicaciones que residen en éste, pudiéndo iniciarlo, reiniciarlo y pararlo desde el IDE, además de visualizar cualquier mensaje de log relativo a la actividad en el servidor. Cualquiera de los GUI existentes en DSpace (XMLUI y JSPUI) son aplicaciones web Java y, por lo tanto, deben levantarse en un web container como [Apache Tomcat](https://tomcat.apache.org/) que soporte código Java.

Para levantar Tomcat desde Eclipse, existen 2 maneras: 

* [Configurando un server runtime para Tomcat](http://help.eclipse.org/kepler/index.jsp?topic=%2Forg.eclipse.jst.server.ui.doc.user%2Ftopics%2Ftwtomprf.html), 
* Instalando _Eclipse Tomcat Plugin_.

El **Eclipse Tomcat Plugin** es un controlador simple que permite iniciar, reiniciar y parar una instancia de Tomcat. Para poder instalarlo, habría que:

1. Agregar el repositorio <code>http://tomcatplugin.sf.net/update</code> como un nuevo respositorio en la sección de _Help->Install New Software_ en Eclipse (Para agregar un nuevo "Software Site" en eclipse, leer ésta [guía]( http://help.eclipse.org/mars/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-128.htm.))
2. Luego, en el input de búsqueda, escribir _Eclipse Tomcat Plugin_.
3. Seleccionar el resultado de la búsqueda, y seguir los pasos de instalación.

Una vez instalado, es necesario referenciar la instancia dónde tenemos instalados Tomcat. Para realizar ésto, ir al menu _Window > Preferences_, ir al panel _Tomcat_. En este panel configurar lo siguiente:
* Seleccionar la versión de Tomcat que estamos utilizando (p.e. _Version 8.x_).
* Indicar dónde se encuentra el *Tomcat home* (si tomcat se instaló usando apt-get, entonces el home es /usr/share/tomcatX).
* Seleccionar el _Context Declaration Mode_: cómo XMLUI se instaló como contexto de Catalina, entonces seleccionar _Context files_.

![tomcat-plugin-buttons-menu](https://cloud.githubusercontent.com/assets/6214284/24800745/c474717a-1b77-11e7-86ee-5af7a2441662.png)

![tomcat_plugin_configurar_catalina](https://cloud.githubusercontent.com/assets/6214284/24800874/54f1eeda-1b78-11e7-946f-5f6ec211c4a7.png)

##### Configurando Eclipse

Al iniciar por primera vez eclipse, se nos preguntará dónde queremos crear nuestro workspace. En éste se guardarán información relativa a eclipse. No es necesario que sea el directorio git donde se encuentra el codigo del repositorio, sino que puede ser cualquier directorio en nuestro filesystem.

![eclipse_select_workspace](https://cloud.githubusercontent.com/assets/6214284/24800816/1d139478-1b78-11e7-9c4d-6756fc8389e8.png)

Luego, tendremos que importar los [proyectos de DSpace](https://github.com/uner-digital/DSpace/wiki/Arquitectura#estructura-de-proyectos) sobre los que nos interese trabajar. Para esto usamos la opción *Import* en el tab de _Package Explorer_. Seleccionamos sólo aquellos proyectos sobre los que queremos desarrollar, por ejemplo: dspace-xmlui, dspace-api, etc.

1. Sobre el panel _Package Explorer_, abrir el menú contextual y seleccionar **Import**.
2. Seleccionar _Maven > Existing Maven Projects_.
3. En el input _Root Directory_ localizar el directorio base sobre el que se encuentra el fuente de DSpace. Luego dejar seleccionado todos los proyectos reconocidos, o importar sólo aquellos sobre los que vamos a desarrollar.
4. El siguiente paso es esperar a que Eclipse termine de configurar los proyectos y baje cualquier dependencia restante.

![import_menu_eclipse](https://cloud.githubusercontent.com/assets/6214284/24800982/bcee204e-1b78-11e7-96c9-58ae0e8d3405.png)

Luego, podremos visualizar en nuestro _Package Explorer_ todos los proyectos Maven importados.

##### Atajos Eclipse

Eclipse cuenta con varias combinaciones de teclas que permiten un desarrollo más rápido. Para ver una lista completa de todos los atajos, ver esta página en [eclipse shortcuts](https://www.shortcutworld.com/shortcuts.php?l=en&p=win&application=Eclipse). 

### Otras opciones de IDEs

Una amplia [lista de IDEs](https://en.wikibooks.org/wiki/Java_Programming/Java_IDEs) pueden elegirse a la hora de desarrollar en JAVA, entre ellas:
* [NetBeans](https://netbeans.org/)
* [IntelliJ IDEA](https://www.jetbrains.com/idea/)
* [BlueJ](http://www.bluej.org/about.html)

## Deployment

Una vez instalado, se deben levantar las [aplicaciones](https://github.com/uner-digital/DSpace/wiki/Arquitectura#aplicaciones) de DSpace, existen 2 alternativas:
#### Enlace simbólico en el directorio webapps de Tomcat
```bash
ln -s ${dspace.dir}/webapps/xmlui ${TOMCAT_WEBAPPS}/xmlui
ln -s ${dspace.dir}/webapps/solr ${TOMCAT_WEBAPPS}/solr
ln -s ${dspace.dir}/webapps/oai ${TOMCAT_WEBAPPS}/oai
```

#### Como archivos de contexto en conf/Catalina/localhost
```bash
cat > ${TOMCAT_CONF}/Catalina/localhost/xmlui.xml
 <?xml version='1.0'?>
 <Context path="/xmlui" docBase="${dspace.dir}/webapps/xmlui"/>
```