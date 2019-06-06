<!-- --- title: Información de Interés -->

Permite gestionar los conjuntos de datos abiertos que publica la Entidad, así como aquella información adicional de interés para los ciudadanos, usuarios y grupos de interés disponibles. La información publicada a través de esta característica funcional se encuentra agrupada en una misma sección del sitio web institucional.

## Roles de usuarios

* Administrador
* Gestor de contenido
* Ciudadano

## Historias de usuario

| Como | Yo quiero | Para |
| ---  | --------- | ---- |
| Administrador, Gestor de contenido | Crear, editar, eliminar los documentos relacionados con Estudios, Investigaciones, Otras Publicaciones e información adicional de A Entidad | gestionar y comunicar a los visitantes del Portal Web información de interés, datos abiertos o otro tipo de información que aporte valor a la ciudadanía | 

### Criterios de aceptación

El tipo de contenido `2. Información de interés` debe tener la siguiente estructura de campos:

* `Titulo` (*)
* `Descripción` (*)
* `Categorización`
 * `Fecha` (*)
 * `Periodicidad` (*)
 * `Clasificación del documento` (*)
* Recurso
 * `Tipo de recurso` (*)
 * `Adjunto` (*)
 * `Enlace` (*)

**Nota:** Los campos marcados con (*) son obligatorios


| Como | Yo quiero | Para |
| ---  | --------- | ---- |
| Admnistrador | Crear, editar, eliminar Convocatorias de la Entidad | Gestionar y publicar las convocatorias  dirigidas a ciudadanos, usuarios y grupos de interés de la Entidad |

El tipo de contenido `2.3. Convocatoria` debe tener la siguiente estructura de campos:

* Nombre (*)
* DEscripción (*)
* Objetivos (*)
* Requsitos (*)
* Fechas (*)
* Periodicidad
* Clasificación (*)
* Tipo de recurso (*)
* Enlace
* Archivo adjunto


| Como | Yo quiero | Para |
| ---  | --------- | ---- |
| Admnistrador | Crear, editar, eliminar preguntas y respuestas frecuentes | Gestionar este tipo de información que brinde orientación al ciudadano sobre las principales inquietudes en materia de la misión de la Entidad|

El tipo de contenido `2.4. Preguntas y respuestas frecuentes` debe tener la siguiente estructura de campos:

* `Pregunta` (*)
* `Respuesta` (*)
* `Clasificación`

**Nota:** Los campos marcados con (*) son obligatorios

| Como | Yo quiero | Para |
| ---  | --------- | ---- |
| Admnistrador | Crear, editar, eliminar Glosario de términos | Gestionar este tipo de información que brinde orientación al ciudadano sobre los términos especializados relacionados con la misión de la Entidad |

El tipo de contenido `2.5. Glosario` debe tener la siguiente estructura de campos:

* `Término` (*)
* `Definición` (*)
* `Referencia` (***)
* `Link de referencia`
* `Texto de referencia`

**Nota:** Los campos marcados con (*) son obligatorios
**Nota:** Los campos marcados con (***) controlan campos condicionales


| Como | Yo quiero | Para |
| ---  | --------- | ---- |
| Ciudadano | Acceder a la información de interés de publicada por la Entidad | Conocer publicaciones, investigaciones, preguntas frecuentes, glosario de términos entre otros con usabilidad, y accesibilidad |

#### Página de Estudios, investigaciones y otras publicaciones

Esta página presenta una descripción de la categoría de información con un listado de documentos organizados a través de un acordeon que los agrupa de acuerdo con su clasificación. Por tanto la metadata de los documentos que se presenta en esta página es la siguiente: `Clasificación del documento`, `Titulo`, `Descripción`, `Periodicidad` 
Cada documento cuenta con on boton que permite descargar el archivo adjunto o enlazar con la referencia externa al mismo.
El titulo del documento enlaza con el detalle del contenido, que adicionalmente incluye la `Fecha de publicación` y un botón para regresar a la página anterior.

Esta página cuenta con una navegación de tercer nivel con los enlaces a los demás temas relacionados con esta categoría de información.

#### Página de Convocatorias

Esta página presenta una descripción de la categoría de información con un listado de documentos organizados a través de un acordeon que los agrupa de acuerdo con su clasificación. Por tanto la metadata de los documentos que se presenta en esta página es la siguiente: `Clasificación del documento`, `Titulo`, `Descripción`, `Periodicidad` 
Cada documento cuenta con on boton que permite descargar el archivo adjunto o enlazar con la referencia externa al mismo.
El titulo del documento enlaza con el detalle del contenido, que adicionalmente incluye la `Fecha de la convocatoria`, `Descripción`, `Objetivos`, `Requisitos` y un botón para regresar a la página anterior.

#### Página de Preguntas y respuestas frecuentes

Esta página presenta una descripción de la categoría de información con un listado de contenidos organizados a través de un acordeon que los agrupa de acuerdo con su clasificación. Por tanto la metadata de los contenidos que se presenta en esta página es la siguiente: `Clasificación`, `Pregunta`, `Respuesta`. 

El titulo del contenido enlaza con el detalle del contenido sin cambios en la metadata, y un botón para regresar a la página anterior.

#### Página de Información adicional

Esta página presenta una descripción de la categoría de información con un listado de documentos organizados a través de un acordeon que los agrupa de acuerdo con su clasificación. Por tanto la metadata de los documentos que se presenta en esta página es la siguiente: `Clasificación del documento`, `Titulo`, `Descripción`, `Periodicidad` 
Cada documento cuenta con on boton que permite descargar el archivo adjunto o enlazar con la referencia externa al mismo.
El titulo del documento enlaza con el detalle del contenido, que adicionalmente incluye la `Fecha de publicación` y un botón para regresar a la página anterior.

### Estructura de datos

#### Tipo de contenido: 2. Información de interés

| Nombre de la etiqueta | Tamaño del campo              | Obligatoriedad | Tipo de campo             | Validación del campo                                  |
|-----------------------|-------------------------------|----------------|---------------------------|-------------------------------------------------------|
|  Titulo               | 150 char                      | Si             | Caja de texto (textfield) | Alfanumérico con texto plano                          |
|  Descripción          | 1024 char                      | Si             | Area de texto (textarea) | Alfanumérico con texto en formato HTML                          |
|  Categorización       |N.A.                      |     N.A           | Grupo de campos (fieldset)| Grupo de campos colapsible con estado incial abierto                           |
|  -- Fecha       | 12 char                      |              | Fecha (date) | Campo de fecha con el formato YYYY/MM/DD                          |
|  -- Periodicidad       | 150 char                      | Si             | Término de referencia (termreference) | Lista de términos asociados al vocabulario Periodicidad con los valores: Anual, Bimensual, Cuatrienial, Custrimestral, Diaria, Mensual, Semanal, Semestral, Trimestral                          |
|  -- Clasificación del documento       | 150 char                      | Si             | Término de referencia (termreference) | Lista de chequeo de términos asociados al vocabulario: Clasificación Documentos con los valores Estudios, Información Adicional, Investigaciones, Otras Publicaciones                          |
|  Recurso       |N.A.                      |     N.A           | Grupo de campos (fieldset)| Grupo de campos colapsible con estado incial abierto                           |
|  -- Tipo de recurso       | 10 char                      |              | Lista (list) | Lista de chequeo con los valores: Documento adjunto y Enlace externo                          |
|  -- Adjunto       | 150 char                      | Si             | Archivo (managed_file) | Campo para subir archivos que acepta los formatos: txt, pdf, xls, xlsx, ppt, pptx, doc, docx; los cuales son almacenados en el directorio Documentos                          |
|  -- Enlace       | 256 char                      | Si             | Enlace (link) | Campo de enlace que valida URL absoluta                          |

#### Tipo de contenido: 2.3. Convocatoria

| Nombre de la etiqueta | Tamaño del campo              | Obligatoriedad | Tipo de campo             | Validación del campo                                  |
|-----------------------|-------------------------------|----------------|---------------------------|-------------------------------------------------------|
|  Nombre               | 150 char                      | Si             | Caja de texto (textfield) | Alfanumérico con texto plano                          |
|  Descripción               | 1024 char                      | Si             | Area de texto (textarea) | Alfanumérico con formato HTML                          |
|  Objetivos               | 1024 char                      | Si             | Area de texto (textarea) | Alfanumérico con formato HTML                          |
|  Fechas               | 32 char                      | Si             | Fecha (Date) |  Campo de fecha con el formato YYYY/MM/DD que colecta fecha de finalización                         |                          |
|  Periodicidad       | 150 char                      | No             | Término de referencia (termreference) | Lista de términos asociados al vocabulario Periodicidad con los valores: Anual, Bimensual, Cuatrienial, Custrimestral, Diaria, Mensual, Semanal, Semestral, Trimestral                          |
| Clasificación       | 150 char                      | Si             | Término de referencia (termreference) | Lista de chequeo de términos asociados al vocabulario: Clasificación convocatoria con los valores Cultural, Deportiva, Económica, Empleo                          |
|  Tipo de recurso       | 10 char                      |              | Lista (list) | Lista de chequeo con los valores: Documento adjunto y Enlace externo                          |
|  Adjunto       | 150 char                      | Si             | Archivo (managed_file) | Campo para subir archivos que acepta los formatos: txt, pdf, xls, xlsx, ppt, pptx, doc, docx; los cuales son almacenados en el directorio Documentos                          |
|  Enlace       | 256 char                      | Si             | Enlace (link) | Campo de enlace que valida URL absoluta                          |

#### Tipo de contenido: 2.4. Preguntas y respuestas frecuentes`

| Nombre de la etiqueta | Tamaño del campo              | Obligatoriedad | Tipo de campo             | Validación del campo                                  |
|-----------------------|-------------------------------|----------------|---------------------------|-------------------------------------------------------|
|  Pregunta               | 150 char                      | Si             | Caja de texto (textfield) | Alfanumérico con texto plano                          |
|  Respuesta               | 1024 char                      | Si             | Área de texto (textarea) | Alfanumérico con formato html                          |
| Clasificación       | 150 char                      | Si             | Término de referencia (termreference) | Lista de chequeo de términos asociados al vocabulario: Clasificación FAQS con el valor General                          |

#### Tipo de contenido: 2.5. Glosario

| Nombre de la etiqueta | Tamaño del campo              | Obligatoriedad | Tipo de campo             | Validación del campo                                  |
|-----------------------|-------------------------------|----------------|---------------------------|-------------------------------------------------------|
|  Término               | 150 char                      | Si             | Caja de texto (textfield) | Alfanumérico con texto plano                          |
|  Definición               | 1024 char                      | Si             | Área de texto (textarea) | Alfanumérico con formato html                          |
|  Referencia               | 12 char                      | No             | Lista (list), Campo condicional | Lista de chequeo con los valores: Enlace, Texto                          |
|  Link Referencia               | 256 char                      | No             | Enlace (Link) | Campo de enlace que valida url absoluta                          |
|  Texto               | 1024 char                      | No             | Área de texto (textarea) | Alfanumérico con formato html                          |




