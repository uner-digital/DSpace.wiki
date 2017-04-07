* [Grupos, Usuarios y Permisos](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#grupos-usuarios-y-permisos)
  * [Usuarios](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#usuario)
  * [Grupos](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#grupos)
  * [Permisos](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#permisos)
* [Workflows](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#workflows)
  * [Workflow autoarchivo](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#workflow-autoarchivo)
  * [Workflow Dependiente](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#workflow-dependiente)
  * [Workflow Comunidad Independiente](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#workflow-comunidad-independiente)
  * [Configuración](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#configuraci%C3%B3n)
* [Backend de administración](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#backend-administraci%C3%B3n---administrador)
  * [Menu administrativo ](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#menu-administrativo)
  * [Panel de control](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#panel-de-control)
  * [Curation tasks](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#curation-tasks)
  * [Estado del Workflow](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#estado-del-workflow)
  * [Grupos y usuarios](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#grupos-y-usuarios)
  * [Autorizaciones](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#autorizaciones)
  * [Autorizaciones avanzadas](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#autorizaciones-avanzadas)
  * [Items](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#items)
  * [Registry de metadatos](https://github.com/uner-digital/DSpace/wiki/Gesti%C3%B3n#registry-de-metadatos)

## Grupos, Usuarios y Permisos
### Usuario

Los usuarios *(EPerson)* en DSpace son entidades que representan a una persona registrada en el repositorio.
Cada EPerson consta mínimamente de:
* Nombre y Apellido
* Email
* Password
* Conjunto de permisos 

Los visitantes del repositorio que no fueron autenticados tienen pertenencia a un grupo de usuarios anonymous.

### Grupos

Los grupos *(Group)* en DSpace son entidades que agrupan usuarios (EPerson) y otros grupos. 

Se componen de
* Nombre
* Conjunto de permisos

Los permisos adjudicados a un grupo son heredados por los usuarios y grupos que lo componen.

En DSpace existen 2 grupos de usuarios por defecto:
* Anonymous
  * Contiene a todos los usuarios que ingresan a DSpace (que hayan sido autenticados o no). Cualquier usuario tiene pertenencia a este grupo, independientemente de su pertenencia a otros grupos o no.
* Administrator
  * Contiene a todos los usuarios que son Administradores del Sistema en DSpace. El usuario que pertenezca a este grupo tiene casi dominio total de la aplicación a través de la backend web.

En RIUNER se crearon varios grupos específicos:
* UNER-ADMIN:  
  * Contiene a los bibliotecarios y responsables principales de la UNER que se encargan de gestionar el contenido del repositorio. Estos usuarios tienen permiso de Administrador sobre todas las colecciones en el sitio.
* ADMINS de Facultad:
  * Se creó un grupo específico por Facultad en la UNER, con el fin de adjudicar permisos de carga a ciertos usuarios del repositorio relacionadas a una Facultad.
Por ejemplo: para la Facultad de Bromatología se creó el grupo “BROMATOLOGIA_ADMIN”
* COMMUNITY_ADMINS
  * Contiene a los grupos UNER-ADMIN y a todos los ADMINS de Facultad. Este grupo existe específicamente para hacer funcionar los workflows de la UNER.

### Permisos 

DSpace tiene un sistema de permisos o authorisation system que permite asociar determinadas acciones sobre determinados tipos de objetos (DSpaceObjects) para determinados usuarios en DSpace.
Las entidades que representan los permisos son llamadas Resource Policies.

Las acciones adjudicadas a un permiso son las que se muestran en la tabla.
Un container es una comunidad o colección.

| Permiso | Acción |
| --- | --- |
|READ (0) | Action of reading, viewing or downloading something|
|WRITE (1) | Action of modifying something|
|ADD (3) | Action of adding something to a container.|
|REMOVE (4) | Action of removing something from a container. Different from deletion.|
|DEFAULT_BITSTREAM_READ (9) | Default Read policies for Bitstreams submitted to container.|
|DEFAULT_ITEM_READ (10) | Default Read policies for Items submitted to container.|
|ADMIN (11) | Administrative actions - System Admin, Community Admin, Collection Admin|
|WITHDRAWN_READ (12) | Action of reading, viewing or downloading an embargoed item.|

Los objetos se referencian desde los permisos mediante las siguientes constantes:

| Objeto | Constante |
| --- | --- |
| BITSTREAM | 0 |
| BUNDLE | 1 |
| ITEM | 2 |
| COLLECTION | 3 |
| COMMUNITY | 4 |
| SITE | 5 |
| GROUP | 6 |
| EPERSON | 7 |

## Workflows

* Submission
  * Proceso que permite enviar un nuevo item al repositorio a través de un formulario de envío. El formulario consta consta de un conjunto de páginas que permiten describir los metadatos de un ítem. 
* Workflow
  * Proceso que permite la revisión de los ítems enviados mediante el Submission. 
  * Determina cuándo un envío está apto o no para su archivo en el repositorio. 
  * Define un conjunto de pasos o steps a seguir. 
  * Cuando todos los pasos son ejecutados sin interrupción hasta el final, entonces el envío es archivado en el repositorio.

En RIUNER se crearon 3 workflows específicos
* Autoarchivo
* Comunidad Dependiente (default)
* Comunidad Independiente

### Workflow autoarchivo 

Un usuario registrado (pero sin ningún tipo de permiso) envía un item al repositorio, y luego es revisado por un UNER-ADMIN.

* La única colección en la que puede realizar envíos es en la llamada "Autoarchivo"

![1](https://cloud.githubusercontent.com/assets/11927172/24769355/9547c582-1adc-11e7-997f-634bb4ca01df.png)

### Workflow Dependiente

Es el workflow por defecto, y presenta un flujo de trabajo mediado, primero, por un ADMIN de FACULTAD y, luego, por un UNER-ADMIN, centralizando la decisión de publicar un ítem en manos de un UNER-ADMIN.

![2](https://cloud.githubusercontent.com/assets/11927172/24769589/685a594e-1add-11e7-9264-6590b8fc5996.png)

### Workflow Comunidad Independiente

Este circuito permite la publicación directa a los ADMIN de FACULTAD, sin la necesidad de una revisión central por parte de un UNER-ADMIN.
Hasta ahora ningun ADMIN de FACULTAD tiene configurado este workflow.

![3](https://cloud.githubusercontent.com/assets/11927172/24769588/685755dc-1add-11e7-948e-558da70876d9.png)

### Configuración

Estos workflows fueron creados mediante el módulo Configurable (XML)Workflow en DSpace.
En el archivo workflow.xml se encuentra documentación sobre los workflows creados.

```xml
<workflow-map>
    <!-- Comunidad Dependiente  -->
    <name-map collection="default" workflow="comm_workflow_dependiente"/>
    <!-- Comunidad Independiente -->
    <name-map collection="123456789/XY" workflow="comm_workflow_independiente"/>
    <!-- Comunidad Autoarchivo -->
    <name-map collection="123456789/XZ" workflow="autoarchive"/>
</workflow-map>
```

### Ejemplo 

> Configurar para la comunidad de Facultad de Cs. Económicas (123456789/7) un workflow del tipo ‘comunidad independiente’ y actualizar el mapeo de autoarchivo a una nueva colección 123456789/222…

Para esto, agregar los siguiente <name-map> en el archivo workflow.xml:
```xml
<workflow-map>
    <!-- … … … -->
    <!-- Facultad Cs. Económicas Comunidad Independiente -->
    <name-map collection="123456789/7" workflow="comm_workflow_independiente"/>
    <!-- Nueva Comunidad de Autoarchivo -->
    <name-map collection="123456789/222" workflow="autoarchive"/>
</workflow-map>
```

## Backend administración - Administrador

Uno de los primeros usuarios creados al instanciar DSpace es el administrador.
Un repositorio puede tener varios administradores (al menos uno), y cada uno pertenece a un grupo especial de sistema llamado Administrator. 
Un administrator tiene permisos de realizar cualquier acción sobre cualquier contenido del repositorio, hasta incluso las más riesgosas, tal cómo eliminar una comunidad entera y todos sus ítems asociados.
Para realizar las operaciones propias de un administrador existe un backend administrativo, disponible a través de las opciones de menú.

La creación de un administrador puede ser:

* desde consola (comando interactivo)
```bash
${dspace.dir}/bin/dspace create-administrator
```

* Desde el menú administrativo
  * Ir al menú Administrativo>>Grupos
  * Buscar grupo de sistema Administrator.
  * Escribir el email del usuario a designar como Administrator (debe ser una cuenta existente).
  * Añadir el usuario al grupo y guardar los cambios. 

### Menu administrativo

Cuando un administrador se loguea, automáticamente se le habilita un menú administrativo.
Contiene enlaces a:
* Panel de control general
* Ejecución de curation tasks
* Evaluación general del estado del workflow
* Gestor de autorizaciones y usuarios
* Gestor de contenidos 
* Gestor de registry de metadatos

![1](https://cloud.githubusercontent.com/assets/11927172/24799428/667236ee-1b71-11e7-97b9-e21d1808eae2.png)

### Panel de control

Muestra información general del sistema operativo y la performance de DSpace.
Expone ciertas configuraciones propias del repositorio (p.e. URL del servidor de base de datos).
Muestra información sobre las actividades de harvesting y de solicitudes HTTP hacia el repositorio.
Permite realizar notificaciones a los usuarios activos sobre alguna tarea de mantenimiento inminente en el sitio.

![2](https://cloud.githubusercontent.com/assets/11927172/24799380/3d76d04c-1b71-11e7-8903-1673dc7eeeef.png)

### Curation Tasks

Las curation tasks son acciones predefinidas que operan sobre el contenido del repositorio. 
Una curation task puede modificar contenidos.
Se puede encolar la ejecución de varias tasks.
Existen varias tasks que vienen con DSpace y se habilitan desde el archivo curate.cfg.
Por defecto están activadas las siguientes:
* Check links in metadata
* Profile Bitstream Formats
* Check for required metadata

![3](https://cloud.githubusercontent.com/assets/11927172/24799381/3d89a7e4-1b71-11e7-930c-8b891e2a4b7f.png)

### Estado del Workflow

El administrador puede revisar globalmente el estado de los envíos en el workflow.
Puede visualizarse:
* En qué etapa del workflow está un envío
* La colección a la cual se realizó un envío
* El usuario que realizó un envío
* El título de un envío
* Los metadatos del ítem asociado al envío

El administrador tiene poder para:
* Eliminar por completo un envío
* Rechazar un envío y devolverlo al usuario que lo envió

![4](https://cloud.githubusercontent.com/assets/11927172/24799384/3d8e64e6-1b71-11e7-804f-c01282dc8525.png)

### Grupos y usuarios

Un administrador puede ver/modificar los datos de todos los usuarios registrados (excepto la contraseña).
Además puede realizar una acción muy importante como es la de restablecer una contraseña. 
Al seleccionar esta opción el usuario recibe un email con un enlace para el cambio de contraseña.
Otra acción disponible es la de acceder como usuario. Mediante esta opción podremos ver lo que experimenta determinado usuario cuando se autentica en el sitio.
La ultima opcion tambien importante es la de borrar un usuario. Solo se la podrá ejecutar si es que el usuario no tiene ningun envio en el repositorio.

![6](https://cloud.githubusercontent.com/assets/11927172/24799385/3d8ed156-1b71-11e7-88fa-23860069688e.png)

Un administrador también puede ver/modificar los datos de los grupos existentes en el sistema.
Además puede modificar la composición del grupo, agregar/eliminar usuarios o subgrupos.
La opcion de eliminacion de un grupo se puede realizar sobre todos los grupos, excepto para Anonymous y Administrator.

![7](https://cloud.githubusercontent.com/assets/11927172/24799383/3d8e15b8-1b71-11e7-931e-51d26b2ccd4d.png)

### Autorizaciones

Desde la vista de autorizaciones se pueden asociar permisos a una determinada Comunidad/Coleccion.
Por cada autorización se selecciona:

* Una acción a realizar
* Un grupo asociado a la acción
* Un nombre y descripción

Además se pueden modificar o eliminar autorizaciones ya existentes.

![8](https://cloud.githubusercontent.com/assets/11927172/24799386/3d96d04a-1b71-11e7-88c8-a724a86212d1.png)

### Autorizaciones avanzadas

Mediante la herramienta avanzada de autorizaciones se pueden crear permisos más complejos:
* Múltiples permisos sobre múltiples comunidades/colecciones.
* Plazo de duración (fechas de comienzo y fin) de las autorizaciones.
* El tipo de DSpaceObject sobre el que se aplican los permisos

![9](https://cloud.githubusercontent.com/assets/11927172/24799391/3daec0d8-1b71-11e7-8f44-8c4e5707eb1a.png)


### Items

El administrador puede buscar un item por su
* UUID
* Handle
Puede ver los ítems eliminados, y puede optar entre “restaurarlos” o eliminarlos del sistema de forma permanente.

Además puede ver todos los ítems privados (aquellos que solo están visibles para algunos).
Otra de las herramientas administrativas es la  importación de metadatos mediante CSV. Permite:
* Eliminar metadatos existentes en un ítem
* Agregar nuevos metadatos a un ítem

![10](https://cloud.githubusercontent.com/assets/11927172/24799387/3dac3e9e-1b71-11e7-8e56-3e678c4aba08.png)

![11](https://cloud.githubusercontent.com/assets/11927172/24799388/3dad4726-1b71-11e7-9de7-c1abf73fc6af.png)

### Registry de metadatos

Un administrador puede modificar la registry de DSpace.
Puede agregar nuevos esquemas y metadatos, además de modificar los existentes.
Si se quiere eliminar un metadato/esquema, antes hay que eliminar todas sus instancias en los ítems del repositorio.
[!] La modificación de la registry desde la interfaz web no refleja estos cambios en los archivos de configuracion de DSpace, simplemente en la base de datos.

![12](https://cloud.githubusercontent.com/assets/11927172/24799389/3dad9c6c-1b71-11e7-8e5f-c9ff6dd026e8.png)
![13](https://cloud.githubusercontent.com/assets/11927172/24799390/3dae006c-1b71-11e7-860c-db43f73e7732.png)

El administrador puede agregar nuevos formatos de archivos para que DSpace los reconozca automáticamente, o también puede eliminar aquellos innecesarios.

![14](https://cloud.githubusercontent.com/assets/11927172/24799392/3db61770-1b71-11e7-83e8-eb7ba04dfd8c.png)

Por ejemplo: si se quisiese comenzar a mostrar mapas y regiones KML en el repositorio, habría que agregar este nuevo tipo de formato en la registry ya que no viene por defecto en DSpace.

![15](https://cloud.githubusercontent.com/assets/11927172/24799842/cbd978e2-1b73-11e7-800f-ccaf43857169.png)
