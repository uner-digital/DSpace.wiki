* Grupos, Usuarios y Permisos
* Workflows
  * Workflow autoarchivo
  * Workflow Dependiente
  * Workflow Comunidad Independiente
  * Configuración

## Grupos, Usuarios y Permisos
### Usuario

Los usuarios *(EPerson)* en DSpace son entidades que representan a una persona registrada en el repositorio.
Cada EPerson consta mínimamente de:
* Nombre y Apellido
* Email
* Password
* Conjunto de permisos 
* Los visitantes del repositorio que no fueron autenticados tienen pertenencia a un grupo de usuarios anonymous.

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
