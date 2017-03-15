* [Arquitectura]:(https://github.com/uner-digital/DSpace/wiki/Arquitectura#arquitectura)
  * [Tecnología]:(https://github.com/uner-digital/DSpace/wiki/Arquitectura#tecnología)
  * Modelo (dspace-api)
  * Aplicaciones (rest, xmlui, oai, sword, etc)
  * Módulos (embargo, google-scholar, discovery, auth, estadísticas, etc)
  * Línea de comandos

DSpace es un proyecto Maven escrito mayoritariamente en el lenguaje de programación JAVA. Se divide en varios subproyectos, y generalmente cada uno se corresponde con una aplicación en DSpace.

## Arquitectura

DSpace se divide en varias capas donde se alojan distintas aplicaciones que implementan sus funcionalidades.
 * **Capa de Aplicación**:
   * Incluye todas las herramientas que permiten al exterior (usuarios u otros sistemas) hacer uso del repositorio; por ejemplo XMLUI, JSPUI, módulo OAI, SWORD Server, entre otros.
 * **Capa de lógica de negocios**: 
   * Mantiene la lógica transversal a todas las aplicaciones y que rige el funcionamiento interno del repositorio, estando representada por la API de DSpace. 
 * **Capa de almacenamiento**:
   * Se encarga de todas las tareas específicas de guardado y recuperación desde almacenamiento secundario, es decir, bases de datos y sistema de archivos.

A partir de DSpace 6.X se realizó un refactoring de toda su API de tal forma de integrar [Hibernate](http://hibernate.org/) transformando la API de DSpace en una [API basada en Servicios](https://wiki.duraspace.org/display/DSPACE/DSpace+Service+based+api#DSpaceServicebasedapi-Servicebasedapi), dividiéndola en las siguientes partes:

* **Capa de Servicios**: esta capa es totalmente pública y puede ser utilizada por la Capa de Aplicación. Se divide en 2 _subcapas_:
   * **_Servicios basados en la base de datos_**: servicios que darán acceso a operaciones CRUD sobre los objetos en base de datos y a operaciones propias de la lógica de cada objeto.
   * **_Servicios de la capa de negocios_**: servicios que se corresponden a los antiguos *Managers* en DSpace (p.e. AuthorizationManager).
* **Capa de acceso a la base de datos**: esta capa sólo puede ser accedida únicamente desde alguna de los servicios anteriores, y está habitada para acceder a la base de datos.
* **Objetos de base de datos**: estos son objetos que se corresponden unívocamente con las tablas en la base de datos, y sólo tienen métodos getters y setters sobre las columnas de las tablas.

## Tecnología

**Intefaz gráfica**: actualmente, DSpace posee dos alternativas para la implementación de la GUI: XMLUI y JSPUI. 

 * **[XMLUI](https://wiki.duraspace.org/display/DSDOC5x/XMLUI+Configuration+and+Customization)**:
   * Basado en el framework de aplicaciones web llamado [Apache Cocoon](https://en.wikipedia.org/wiki/Apache_Cocoon), y se divide en capas (estilos, temas y aspectos) que permiten su extensión y modularización mediante el uso de distintos archivos XML.
 * **[JSPUI](https://wiki.duraspace.org/display/DSDOC5x/JSPUI+Configuration+and+Customization)**:
   * Basado en [JavaServer Pages](https://en.wikipedia.org/wiki/JavaServer_Pages), y utiliza JavaServlets para manejar la lógica de negocio y distintas páginas JSP que producen la vista en HTML para el usuario final.

A comienzos del 2016 se comenzó a desarrollar la [nueva interfaz de DSpace](http://www.slideshare.net/tdonohue/introducing-the-new-dspace-user-interface), basada en Angular2.

**Base de datos**: Se puede utilizar alguno de los siguientes DBMS: 
 * [PostgreSQL](https://en.wikipedia.org/wiki/PostgreSQL)
 * [Oracle MySQL](https://en.wikipedia.org/wiki/MySQL)

En la base de datos creada por DSpace se guardan todos los datos correspondientes al modelo de DSpace

**Indexación**: DSpace ofrece la posibilidad de usar un motor de indexación para realizar búsquedas sobre el repositorio. Estos son:
 * ([Apache Solr](https://en.wikipedia.org/wiki/Apache_Solr)
 * [ElasticSearch](https://en.wikipedia.org/wiki/Elasticsearch)[deprecated en DSpace 6.X]). 

Cualquiera de estos motores ofrece características como búsquedas a texto completo (full-text search), resaltado de búsquedas (hit highlighting), búsquedas facetadas (faceted search), indexación en tiempo real, caché, así como una interfaz para su administración y una API REST.

**Compilación e instalación**: Para compilar los distintos proyectos que componen a DSpace, es necesario disponer de [Apache Maven](https://en.wikipedia.org/wiki/Apache_Maven), el cual se encarga de resolver las dependencias de librerías y módulos, de ordenar los proyectos a compilar y de armar los paquetes finales, como WAR o JAR.

Luego, se usan estos paquetes creados por maven para efectuar los procedimientos sobre la instalación final usando [Apache Ant](https://en.wikipedia.org/wiki/Apache_Ant). Ant se ocupa de tareas como migración de base de datos, test, instalación, actualización, entre otras tareas.

### Tecnologías utilizadas en RIUNER

En RIUNER se decidió utilizar la siguiente combinación de tecnologías para trabajar con DSpace:
* **XMLUI** para la interfaz gráfica.
* **PostgreSQL** como DBMS.
* **Apache Solr** como motor de indexación.

***

Para saber más acerca de las distintos componentes en DSpace leer el capítulo [Architechture](https://wiki.duraspace.org/display/DSDOC6x/Architecture) en la wiki de DSpace.

