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

TODO:

#### Página de Convocatorias

TODO:

#### Página de Preguntas y respuestas frecuentes

TODO:

#### Página de Información adicional

TODO:

### Estructura de datos

#### Tipo de contenido: 2. Información de interés

| Nombre de la etiqueta | Tamaño del campo              | Obligatoriedad | Tipo de campo             | Validación del campo                                  |
|-----------------------|-------------------------------|----------------|---------------------------|-------------------------------------------------------|
|  Nombre               | 150 char                      | Si             | Caja de texto (textfield) | Alfanumérico con texto plano                          |





