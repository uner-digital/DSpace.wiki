##### No se ven los cambios realizados en los XSL de OAI
  * Para limpiar la cache sin reiniciar el contenedor web:
    * loguearse como administrador
    * click en "Control Panel"
    * click en el tab "Java Information"
    * click en el link "Clear Cache Immediately"

##### Los documentos borrados siguen apareciendo en los resultados de búsqueda
  * Leer documentación sobre [Mantenimiento del índice de búsqueda](https://github.com/uner-digital/DSpace/wiki/Operaciones-frecuentes#mantenimiento-del-%C3%ADndice-de-b%C3%BAsqueda)

##### Solr no permite ejecutar actualizaciones
  * revisar espacio libre en disco. Tener en cuenta que para el funcionamiento normal se debe tener al menos la misma cantidad de espacio libre que lo que ocupa el core más grande.

##### Un UNER-ADMIN no puede enviar un item a una nueva Comunidad Padre "XXY"
  > Una comunidad padre es aquella que no tiene ancestros, es decir, está "arriba de todo" en la jerarquía.
  * En este caso falta agregar el permiso de **ADMIN** sobre la Comunidad "XXY" para el grupo "UNER-ADMIN".

##### Al ejecutar `rvm` salta la excepción `RVM is not a function`...
  * Setear la terminal (*gnome-terminal* o la que sea) para que ejecute los comandos como una login shell (ver [documentación rvm](https://rvm.io/integration/gnome-terminal)).
  * Si no se puede lo anterior, 
    1. ejecutar el comando`/bin/bash --login` previo al comando `rvm`... ó
    2. ejecutar el comando en alguna terminal no gráfica (`Ctrl`+`Alt`+`F1 a F6`).

##### Error de la base de datos al ejecutar un `ant update` o `ant fresh_install`
* Posiblemente esté faltando instalar la extensión **pgcrypto** en la base de datos utilizada:
```bash
# Login to the database as a superuser, and enable the pgcrypto extension on this database
psql -U postgres -h localhost <dspace_db> -c "CREATE EXTENSION pgcrypto;"
```

##### El home y la busqueda en el repositorio están "vacíos"
* Si se tienen datos en el repositorio y no se ven desde el frontend web, posiblemente puede estar faltando [re-indexar el índice de Discovery](https://github.com/uner-digital/DSpace/wiki/Operaciones-frecuentes#mantenimiento-del-%C3%ADndice-de-b%C3%BAsqueda).

##### Salta una excepción como la siguiente `Exception: Error while configuring authority control, metadata field: dc.type.version could not be found`
* Se olvidó de instalar la registry de metadatos propios de RIUNER
```bash
./[DSPACE_INSTALL]/bin/dspace registry-loader -metadata ../config/registries/uner-types.xml
```