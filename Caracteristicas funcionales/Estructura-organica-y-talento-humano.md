<!-- --- title: Estructura orgánicat talento humano -->

Permite gestionar la información sobre las funciones y la estructura de la Entidad, así como directorios de servidores públicos, entidades y grupos de interés. La información publicada a través de esta característica funcional es agrupada en una misma sección del sitio web institucional.

## Roles de usuarios

* Administrador
* Gestor de contenido
* Ciudadano

## Historias de usuario

| Como | Yo quiero | Para |
| ---  | --------- | ---- |
| Administrador, Gestor de contenido | Crear, editar, eliminar información sobre las funciones y estructura organizacional de la Entidad, así como el directorio de funcionarios, de contratistas y grupos de interés | gestionar y comunicar a los visitantes del Portal Web información institucional acerca de la Entidad | 

### Criterios de aceptación

El tipo de contenido `3. Estructura Orgánica y Talento Humano` debe tener la siguiente estructura de campos:

* `Titulo` (*)
* `Descripción` (*)

**Nota:** Los campos marcados con (*) son obligatorios


| Como | Yo quiero | Para |
| ---  | --------- | ---- |
| Admnistrador | Crear, editar, eliminar el Directorio de Funcionarios de la Entidad | Gestionar y publicar las información de contacto de los funcionarios y contratistas de la Entidad |

El tipo de contenido `3.5. Directorio de Información de servidores públicos y contratistas` debe tener la siguiente estructura de campos:

* Nombre (*)


| Como | Yo quiero | Para |
| ---  | --------- | ---- |
| Ciudadano | Acceder a la información del directorio de funcionarios de la Entidad | Conocer la información de contactou enlace a la plataforma SIGEP donde se amplía su información|

#### Página Estructura orgánica y talento hunano

TODO:

#### Página Directorio de Información de servidores públicos y contratistas

TODO:

### Estructura de datos

#### Tipo de contenido: 3. Estructura orgánica y talento hunano

| Nombre de la etiqueta | Tamaño del campo              | Obligatoriedad | Tipo de campo             | Validación del campo                                  |
|-----------------------|-------------------------------|----------------|---------------------------|-------------------------------------------------------|
|  Titulo               | 150 char                      | Si             | Caja de texto (textfield) | Alfanumérico con texto plano                          |
|  Descripción          | 1024 char                      | Si             | Area de texto (textarea) | Alfanumérico con texto en formato HTML                          |

#### Tipo de contenido: 3.5. Directorio de Información de servidores públicos y contratistas

| Nombre de la etiqueta | Tamaño del campo              | Obligatoriedad | Tipo de campo             | Validación del campo                                  |
|-----------------------|-------------------------------|----------------|---------------------------|-------------------------------------------------------|
|  Nombre               | 150 char                      | Si             | Caja de texto (textfield) | Alfanumérico con texto plano                          |
|  Descripción               | 1024 char                      | Si             | Area de texto (textarea) | Alfanumérico 



