* No se ven los cambios realizados en los XSL de OAI
  * Para limpiar la cache sin reiniciar el contenedor web:
    * loguearse como administrador
    * click en "Control Panel"
    * click en el tab "Java Information"
    * click en el link "Clear Cache Immediately"

* Los documentos borrados siguen apareciendo en los resultados de búsqueda
  * [Re-indexar cores de discovery y oai](https://github.com/uner-digital/DSpace/wiki/Arquitectura#re-indexar-cores-discovery-y-oai)

* Solr no permite ejecutar actualizaciones
  * revisar espacio libre en disco. Tener en cuenta que para el funcionamiento normal se debe tener al menos la misma cantidad de espacio libre que lo que ocupa el core más grande.

* Un UNER-ADMIN no puede enviar un item a una nueva Comunidad Padre "XXY"
  > Una comunidad padre es aquella que no tiene ancestros, es decir, está "arriba de todo" en la jerarquía.
  * En este caso falta agregar el permiso de **ADMIN** sobre la Comunidad "XXY" para el grupo "UNER-ADMIN".
