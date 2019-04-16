<!-- --- title: Gestor de noticias -->

El propósito de esta característica funcional es el de proveer a las oficinas de comunicaciones de una herramienta que les permita gestionar contenido de noticias enriquecido con múltiples imágenes destacadas, texto principal (lead), cuerpo noticias, enlaces y archivos adjuntos

## Roles de usuarios

* Administrador
* Gestor de contenido
* Ciudadano

## Historias de usuario

| Como | Yo quiero | Para |
| ---  | --------- | ---- |
| Administrador, Gestor de contenido | Crear, editar, eliminar y ver noticias | gestionar y comunicar a los visitantes del Portal Web las información de interés de la Entidad|

### Criterios de aceptación

El tipo de contenido `Noticia` debe tener la siguiente estructura de campos:

* `Título` (*)
* `Fecha de publicación` (*)
* `Texto lead` (*)
* `Imágenes destacadas`
* `Cuerpo` (*)
* `Palabras clave, o etiquetas`
* `Archivos adjuntos`
* `Enlace`
* `Autor` (**)
* `Destacar` (**)

**Nota:** Los campos marcados con (*) son obligatorios

**Nota:** Los campos marcados con (**) son obtenidos por la configuración del sistema 

| Como | Yo quiero | Para |
| ---  | --------- | ---- |
| Ciudadano | Ver noticias destacadas, lista y detalle | Conocer y compartir en redes sociales la información de interés de la Entidad|

### Criterios de aceptación



#### Bloque de Noticias destacadas

* En la página principal o el Home del Portal Web se presenta una noticia destacada principal, cuyo tamaño de `imagen destacada` es 310x140 px acompañada de los campos `titulo` y `texto lead`. Para conocer su detalle se debe seleccionar el titulo de la noticia o la imagen.
* En la página principal o el Home del Portal Web se presenta además un listado de (3) noticias destacadas secundarias. cuya `imagen destacada` en miniatura mide 70x70 px, que a su vez presenta el `texto lead`. Para conocer su detalle se debe seleccionar el titulo de la noticia o la imagen.

#### Página lista de noticias

* En la página de noticias del Portal Web, se debe visualizar un listado de noticias. En ada una de ellas se muestra el `título` y `texto lead` con un hipervínculo para conocer su detalle. 
* Se mostrará máximo 10 de items de noticias controladas por paginador.
* Esta página cuenta con un bloque para filtrar noticias por `titulo`, y `fecha de publicación`

#### Página detalle de la noticia 

* En el detalle de la noticia se debe observar el `título`, `autor`, la `fecha de publicación`, el `texto lead`, la `imagen` ( si existe) se visualiza a través de un slide, el `cuerpo`, las `palabras claves`, `archivos adjuntos` y un `enlace` con temas relacionados.  
* En la parte superior se debe visualizar los botones para ampliar  y disminuir el tamaño de la fuente de la letra de la noticia,  botón para imprimir la noticia y botón para compartir por correo electrónico, redes sociales  y si es un móvil incluir whatsapp.
* Así mismo, en la parte superior se ubican los íconos de redes sociales (facebook, twitter, google+) para compartir la noticia.
* En la parte final del detalle de la noticia se debe mostrar una lista de los enlaces a  noticias relacionadas. 


### Criterios de terminación

* [Accesibilidad web](/Accesibilidad+web)
* [Diseño responsivo](https://purecss.io/grids/)
* Navegación consistente en urls, breadcrumbs y contexto


### Estructura de datos

#### Tipo de contenido: Noticia

| Nombre de la etiqueta | Tamaño del campo              | Obligatoriedad | Tipo de campo             | Validación del campo                                  |
|-----------------------|-------------------------------|----------------|---------------------------|-------------------------------------------------------|
|  Título               | 150 char                      | Si             | Caja de texto (textfield) | Alfanumérico con texto plano                          |
| Fecha de publicación  | 12 Char                       |  Si            | Fecha (date)              | Popup desplegable con el formato dd/mm/aaaa           |
| Texto lead            | 500 char                      | Si             | Area de texto (textarea)  | Alfanumérico con texto enriquecido formato HTML       |
| Imagenes destacadas   | 400 Kb                        | No             | Imagen (image)            | Acepta los formatos: png, jpg, gif                    |
| Cuerpo                |                               | Si             | Area de texto (textarea)  | Alfanumérico con texto enriquecido formato HTML       |
| Archivos adjuntos     |  10 archivos 2 MB por archivo | No             | Archivo (File)            | Acepta formatos: pfd, doc, docx, odt, xls, xlsx, zip  |
| Enlace                |                               | No             | Enlace (Link)             | URL Absoluta, abrir enlace en nueva página            |


