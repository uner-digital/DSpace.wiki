### [Perfil de metadatos](https://github.com/uner-digital/DSpace/wiki/Operaciones-frecuentes#perfil-de-metadatos-1)
 * Agregar un metadato
 * Eliminar un metadato
 * Modificar metadatos del formulario de carga (intro+links)

### [Modificar mensajes de la aplicación](https://github.com/uner-digital/DSpace/wiki/Operaciones-frecuentes#modificar-mensajes-de-la-aplicación)
 * Plantillas de correo
 * Cambiar mensajes del formulario de carga (poner link a la parte de i18n)
 * Xmlui
 * Discovery
 * Páginas estáticas

### [Discovery](https://github.com/uner-digital/DSpace/wiki/Operaciones-frecuentes#discovery)

 * Cambiar facets (agregar o quitar)
 * Agregar índices de browse
 * Cambiar cantidad de items listados por browse (resultPerPage)

### [OAI](https://github.com/uner-digital/DSpace/wiki/Operaciones-frecuentes#oai)
 * Mapear un nuevo metadato
 * Revisar los datos que estan siendo indexados en el core OAI de solr → uso del prefix XOAI
 * Modificar el mapeo de tipologías para el SNRD u OpenAire
 * Validar perfil de metadatos ante el SNRD

### [Estadísticas](https://github.com/uner-digital/DSpace/wiki/Operaciones-frecuentes#estadísticas)
 * Activar/desactivar estadísticas al público
 * Agregar direcciones de IPs de bots/spiders a la lista de direcciones que deben ser omitidas en las estadísticas
 * Modificar la visualización de la página de estadísticas (mencionar nombre de archivos y no mucho más)

### [Modificación de la vista (Frontend XMLUI)](https://github.com/uner-digital/DSpace/wiki/Operaciones-frecuentes#modificación-de-la-vista)
 * Cambiar layout: header, footer, etc
 * Home
 * Community list
 * Página de un ítem
 * Páginas estáticas
 * Visualización de listados de discovery
 * Cambiar visualización de estadísticas

### [Configuraciones frecuentes](https://github.com/uner-digital/DSpace/wiki/Operaciones-frecuentes#configuraciones-frecuentes)
 * Configuraciones personalizadas del servidor (local.cfg)
 * Cambiar hostname
 * Cambiar URL del servidor
 * Configuración de base de datos.
 * Configuración de emails salientes
 * Configuraciones generales del repositorio (local_custom.cfg)
   * Agregar un idioma.
   * GoogleAnalytics.
### [Otras acciones frecuentes](https://github.com/uner-digital/DSpace/wiki/Operaciones-frecuentes#otras-acciones-frecuentes)
 * Agregar otro administrador del sistema
 * Ver el valor actual de una propiedad de configuración
 * Mantenimiento del índice de búsqueda (Regenerar)
 * Mantenimiento del índice de OAI

## Perfil de metadatos

### Agregar un metadato

> **ADVERTENCIA IMPORTANTE**: antes de realizar cualquier acción es importante hacer un _BACKUP_ de la base de datos!!!!!!

Existen situaciones donde será necesario agregar un nuevo metadato al repositorio, y que no se encuentre en la base de datos. Generalmente, un metadato tiene la siguiente forma: `<schema>.<element>.<qualifier>`. El tercer elemento `<qualifier>` puede ser opcional.

### 1. Agregar el metadato a registries. 

 1. Agregar todos los metadatos propios de la instancia de DSpace actual en [`config/registries/uner-types.xml`](https://github.com/uner-digital/DSpace/blob/master/dspace/config/registries/uner-types.xml)

 2. Si se trata de un schema nuevo, agregar los datos del mismo en una etiqueta `<dc-schema>` similar al siguiente fragmento de XML:
    ```xml
    <dc-schema>
        <name>{nombre_schema}</name>
        <namespace>{url_namespace}</namespace>
    </dc-schema>
    ```
 3. Agregar el metadato en cuestión utilizando una etiqueta `<dc-type>` similar al siguiente fragmento XML:
    
```xml
    <dc-type>
        <schema>{nombre_schema}</schema>
        <element>{nombre_element}</element>
        [<qualifier>{nombre_qualifier}</qualifier>]
        <scope_note>{texto descriptivo del metadato}</scope_note>
    </dc-type>
```
En éste caso, la presencia de corchetes en el elemento `<qualifier>` indica que, durante el agregado de un metadato, este elemento es optativo.

### 2. Agregar metadato en el formulario de Submission
 1. Abrir el archivo [`config/input-forms.xml`](https://github.com/uner-digital/DSpace/blob/master/dspace/config/input-forms.xml).
 2. Ubicar la página (etiqueta `<page>`) en la que el campo debe mostrarse.
 3. Agregar el siguiente fragmento de código, completando u omitiendo según corresponda:

    ```xml
    <field>
        <dc-schema>{schema}</dc-schema>
        <dc-element>{element}</dc-element>
        [<dc-qualifier>{qualifier}</dc-qualifier>]
        <label>{Label para mostrar en el formulario}</label>
        <input-type [value-pairs-name="nombre_del_value_pair"]>{tipo de campo en el formulario}</input-type>
        [<hint>{Texto de ayuda al usuario, para que sepa qué debe cargar en este campo}</hint>]
        [<required>{Texto de error a mostrar si no se completa este campo}</required>]
        [<visibility>{workflow|submit}</visibility>]
        [<vocabulary>{nombre_del_xml_sin_la_extension}</vocabulary>]
        [<type-bind>{valor de dc.type al cual este campo se restringe}</type-bind>]
    </field>
    ```

 4. Si el metadato utiliza un `<value-pairs>`, agregar el atributo `<input-type value-pairs-name="{value-pairs-name}">`. Los `<value-pairs>` se definen en la sección `<form-value-pairs>` al final del archivo, usando la siguiente estructura:
    ```xml
    <value-pairs value-pairs-name="value-pairs-name">
        <pair>
            <displayed-value>{label a mostrar en el formulario}</displayed-value>
            <stored-value>{valor que se almacenará en el metadato}</stored-value>
        </pair>
        ...
        ...
    </value-pairs>
    ```
Para utilizar estos elementos es necesario que el metadato en cuestión este configurado como `<dc-type value-pairs-name="...">dropdown</dc-type>` o `<dc-type value-pairs-name="...">qualdrop-value</dc-type>`.

### 3. Verificar el uso de vocabularios controlados

#### Uso del plugin de DSpace

Si se utiliza un vocabulario controlado usando el plugin de DSpace (elemento <vocabulary>), asegurarse de que exista el xml en el directorio [`config/controlled-vocabularies`](https://github.com/uner-digital/DSpace/tree/master/dspace/config/controlled-vocabularies), con la estructura correspondiente.

#### Uso de Plungins personalizados

Si el metadato será controlado usando otros plugins (Autores, jerarquias, tesauros, etc), hay que configurarlo en el archivo [`config/dspace.cfg`](https://github.com/uner-digital/DSpace/blob/master/dspace/config/dspace.cfg), en la sección Authority Control Settings

### 4. Editar la visualización del ítem
 1. Abrir el archivo [`dspace/modules/xmlui-mirage2/src/main/webapp/themes/Mirage2/xsl/aspect/artifactbrowser/item-view.xsl`](https://github.com/uner-digital/DSpace/blob/master/dspace/modules/xmlui-mirage2/src/main/webapp/themes/Mirage2/xsl/aspect/artifactbrowser/item-view.xsl)
 2. Ubicar el template con nombre itemSummaryView-DIM
 3. Si no se requiere ninguna visualización especial para el metadato, entonces agregar el siguiente fragmento de código en el lugar correspondiente. Ojo de no romper el XSL

    ```xml
    <xsl:call-template name="render-normal-field">
        <xsl:with-param name="name" select="'{class-name}'"/>
        <xsl:with-param name="elements"    select="dim:field[@schema='{schema}' and @element='{element}' and @qualifier='{qualifier}'] "/>
    </xsl:call-template>
    ```
    NOTA: si no aplica, puede omitirse el `@qualifier`.
 4. Agregar las traducciones necesarias (por lo menos el label del campo) en el archivo `dspace/modules/xmlui/src/main/webapp/i18n/messages[_XX].xml` correspondiente. El 'XX' indica el lenguaje en el que se encuentran los traducciones de un archivo en particular, p.e. 'messages_es.xml' contiene las traducciones en español.

### 5. Editar los mapeos o crosswalks de metadatos
 Si corresponde, editar los archivos de mapeos ubicados en [https://github.com/uner-digital/DSpace/tree/master/dspace/config/crosswalks](config/crosswalks) para incluir el nuevo metadato en la lista de mapeos (OAI, Google Scholar, Sword, RSS/Atom/OpenSearch).

### Eliminar un metadato (paso a paso como el anterior)
### Modificar metadatos del formulario de carga (intro+links)

## Modificar mensajes de la aplicación
## Discovery
## OAI
## Estadísticas
## Modificar la vista
## Configuraciones frecuentes
## Otras acciones frecuentes