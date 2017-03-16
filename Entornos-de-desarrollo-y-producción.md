 * [Dependencias](https://github.com/uner-digital/DSpace/wiki/Entornos-de-desarrollo-y-producci%C3%B3n#dependencias)
 * [IDE](https://github.com/uner-digital/DSpace/wiki/Entornos-de-desarrollo-y-producci%C3%B3n#ide)
 * [Descarga de fuentes](https://github.com/uner-digital/DSpace/wiki/Entornos-de-desarrollo-y-producci%C3%B3n#descarga-de-fuentes)
 * [Estructura de proyectos](https://github.com/uner-digital/DSpace/wiki/Entornos-de-desarrollo-y-producci%C3%B3n#estructura-de-proyectos)
 * [Compilación y empaquetado: maven y ant](https://github.com/uner-digital/DSpace/wiki/Entornos-de-desarrollo-y-producci%C3%B3n#compilación-y-empaquetado)
 * Deploy (idealmente eso se podría resolver con docker …)

## Depenedencias

Los siguientes son los requisitos comúnes de DSpace en su [v5.5](https://wiki.duraspace.org/display/DSDOC5x/Installing+DSpace#InstallingDSpace-PrerequisiteSoftware) y en su [v6.0](https://wiki.duraspace.org/display/DSDOC6x/Installing+DSpace#InstallingDSpace-PrerequisiteSoftware). Antes de instalar CICBA-DSpace, verificar cuál es la última sincronización con DSpace/DSpace para instalar las dependencias correctas, p.e. el release [CICBA-DSpace v5.5.0](https://github.com/CICBA/DSpace/releases/tag/dspace-cic-5.5.0) está basado en DSpace v5.5, y el release de CICBA-DSpace v6.0 está basado en DSpace v6.0. 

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
  * Instalar (o desinstalar) desde consola usando el gestor de paquetes es una de las formas más fáciles de instalarlo, pero tenemos la contra de que la aplicación se distribuye en varios lugares del sistema.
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

![tomcat_plugin_panel](http://i570.photobucket.com/albums/ss142/adornofacundo/tomcat_plugin_zpsykqnf3lt.png)

##### Configurando Eclipse

Al iniciar por primera vez eclipse, se nos preguntará dónde queremos crear nuestro workspace. En éste se guardarán información relativa a eclipse. No es necesario que sea el directorio donde se encuentra el repositorio git de CICBA-DSpace, sino que puede ser cualquier directorio en nuestro filesystem.

![seleccionar_eclipse_workspace](http://i570.photobucket.com/albums/ss142/adornofacundo/eclipse_select_workspace_zpskyrhk0so.png)

Luego, tendremos que importar los [proyectos de DSpace](https://github.com/CICBA/DSpace/wiki/Estructura-de-Proyecto-DSpace) sobre los que nos interese trabajar. Para esto usamos la opción *Import* en el tab de _Package Explorer_. Seleccionamos sólo aquellos proyectos sobre los que queremos desarrollar, por ejemplo: dspace-xmlui, dspace-api, etc.

1. Sobre el panel _Package Explorer_, abrir el menú contextual y seleccionar **Import**.
2. Seleccionar _Maven > Existing Maven Projects_.
3. En el input _Root Directory_ localizar el directorio base sobre el que se encuentra el fuente de DSpace. Luego dejar seleccionado todos los proyectos reconocidos, o importar sólo aquellos sobre los que vamos a desarrollar.
4. El siguiente paso es esperar a que Eclipse termine de configurar los proyectos y baje cualquier dependencia restante.


![Import_Menu_eclipse](http://i570.photobucket.com/albums/ss142/adornofacundo/Import_menu_eclipse_zpsj2oq5sj9.png)

Luego, podremos visualizar en nuestro _Package Explorer_ todos los proyectos Maven importados.

##### Atajos Eclipse

Eclipse cuenta con varias combinaciones de teclas que permiten un desarrollo más rápido. Para ver una lista completa de todos los atajos, ver esta página en [eclipse shortcuts](https://www.shortcutworld.com/shortcuts.php?l=en&p=win&application=Eclipse). 

### Otras opciones de IDEs

Una amplia [lista de IDEs](https://en.wikibooks.org/wiki/Java_Programming/Java_IDEs) pueden elegirse a la hora de desarrollar en JAVA, entre ellas:
* [NetBeans](https://netbeans.org/)
* [IntelliJ IDEA](https://www.jetbrains.com/idea/)
* [BlueJ](http://www.bluej.org/about.html)

## Descarga de fuentes

> Constantes:
* _[dspace-source]_ → Directorio donde se descomprimió/clonó el código fuente de Dspace; por ej: /home/user/dspace/cicba_DSpace_master
* _[dspace]_ → Directorio donde se intalará la versión de desarrollo de CICBA-Dspace a partir del paquete de instalación creado.
* _[tomcat]_ → Directorio de instalación de Tomcat 8.

##### (1) Instalación de dependencias
```bash
sudo apt-get update; sudo apt-get install git maven ant openjdk-8-jdk git postgresql-9.4 tomcat8 postgresql-contrib postgresql-contrib-9.4
```

Tener en cuenta que el nombre de algunos paquetes puede variar en distintas distribuciones Linux, además de que pueden cambiar las versiones explícitas en el nombre del paquete.

##### (2) Obtener el código fuente

Para poder obtener el código fuente hay 2 alternativas.

a) Descargar y descomprimir el .zip con los archivos del repositorio de CICBA en Github, en el directorio [dspace-source]. Tener en cuenta que esta forma de conseguir el código fuente no nos sirve para el desarrollo a través de GIT.    

b) Crear el directorio [dspace-source] y hacer un clone del repositorio [CICBA/DSpace](https://github.com/CICBA/DSpace.git) en Github
```bash
~$ mkdir [dspace-source]
~$ cd [dspace-source]
~$ git clone https://github.com/CICBA/DSpace.git
```
Mediante esta forma, podemos mantener sincronizado el código con el repositorio remoto https://github.com/CICBA/DSpace.git a través de GIT.

##### (3) Preparación de la BBDD

Se crea un usuario en PostgreSQL que accederá a la base de datos de DSpace. En este caso de ejemplo, el usuario se llama _"dspace_user"_
```bash
~$ sudo su -c "createuser -d -P -R -S dspace_user" postgres
#Enter password for new role:
#Enter it again:
```

##### (4) Crear la BBDD

Se crea la base de datos en PostgreSQL que usará DSpace. El dueño de la misma es _"dspace_user"_.
```bash
~$ sudo su -c "createdb -U dspace_user -O dspace_user -E UNICODE dspace_cic -h localhost" postgres
#password (de dspace_user)
```
Luego instalamos *pgcrypto* (sólo necesario para DSpace v6.0 o +)
```bash
# Login to the database as a superuser, and enable the pgcrypto extension on this database
psql -U postgres -h localhost dspace_cic -c "CREATE EXTENSION pgcrypto;"
```

*NOTA*: notar que las relaciones/tablas en la BBDD se crean (automáticamente) cuando se inicia por primera vez la aplicación de DSpace.

## Estructura de proyectos

DSpace es una plataforma escrita en JAVA y dividido en una jerarquía de proyectos Maven.

#### Directorios importantes en DSpace

Básicamente se tienen 3 directorios principales:
* **directorio de código fuente**
* **directorio de instalación**
* **directorio de aplicaciones o webapps**

Se puede encontrar una descripción detallada de éstos en la sección [Directory and Files](https://wiki.duraspace.org/display/DSDOC6x/Directories+and+Files) en la documentación oficial.

#### Proyectos Maven

DSpace es un proyecto maven compuesto de otros subproyectos maven.
![Estructura de proyectos Maven](https://cloud.githubusercontent.com/assets/6214284/23761795/c5b83dfc-04d2-11e7-952b-701059367324.png)

Cada proyecto maven tiene un archivo [pom.xml](https://maven.apache.org/guides/introduction/introduction-to-the-pom.html) asociado, que define la configuración del proyecto: nombre, propiedades, dependencias a librerias, dependencias a otros subproyectos, etc...

#### Overlays

Los [overlays](https://maven.apache.org/plugins/maven-war-plugin/overlays.html) permiten reutilizar y sobreescribir con cambios propios el código de otro proyecto maven. Esto sucede, por ejemplo, entre los proyectos **dspace-xmlui** y **dspace/modules/xmlui** en DSpace.

* Permiten "extender" una aplicación web (war), agregando nuevos elementos o redefiniendo los existentes.
* En maven, se hace overlay siempre que una aplicación web depende de otra aplicación web.
* Maven permite configurar explícitamente el orden en el que se realizará el overlay y qué recursos deben considerarse en el proceso

A modo ilustrativo, se muestra un overlay entre dos proyectos maven:

![maven_overlay_pequena](https://cloud.githubusercontent.com/assets/6214284/23913375/92ba5686-08c1-11e7-8699-a75dea44215b.png)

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