<!-- --- title: Carrusel de imágenes -->

Esta carcterística funcional implementa un slideshow de imágenes destacadas en la página de inicio del sitio web de la Entidad las cuales pueden enlazarse con páginas internas o externas.

## Roles de usuarios

* Administrador
* Gestor de contenido
* Ciudadano

## Historias de usuario

| Como | Yo quiero | Para |
| ---  | --------- | ---- |
| Administrador, Gestor de contenido | Crear, editar, eliminar y ver imágenes destacadas en el Home | gestionar y comunicar a los visitantes del Portal Web, noticias, eventos, y enlaces externos con información de interés de la Entidad|

### Criterios de aceptación 

El tipo de contenido `Slideshow principal` debe tener la siguiente estructura de campos:

* `Nombre` (*)
* `Descripción`
* `Imagen` (*)
* `Enlace` (*)

**Nota:** Los campos marcados con (*) son obligatorios


| Como | Yo quiero | Para |
| ---  | --------- | ---- |
| Ciudadano | Conocer los eventos, noticias y enlaces destacados en una posición relevante del Portal | Conocer la información de interés publicada por la Entidad|

### Criterios de aceptación 

En el Home del portal se debe presentar un carrusel de imágenes destacadas con `descripción` textual opcional y `título` como texto alternativo. Los enlaces externos deben abrir en una nueba pestaña para no sacar del contexto de navegación al usuario. Asimismo, el usuario debe disponder de controles para pausar cualquier el contenido en desplazamiento, o que actualice automáticamente. Control de tiempo (detener / reproducir). El estado inicial del carrusel es detenido.

## Accesibilidad web

### Criterios de terminación

* [Accesibilidad web](/Accesibilidad+web)
* [Diseño responsivo](https://purecss.io/grids/)
* Navegación consistente en urls, breadcrumbs y contexto

### Estructura de datos

#### Tipo de contenido: Slideshow principal

| Nombre de la etiqueta | Tamaño del campo              | Obligatoriedad | Tipo de campo             | Validación del campo                                  |
|-----------------------|-------------------------------|----------------|---------------------------|-------------------------------------------------------|
| Nombre                | 150 char                      | Si             | Caja de texto (textfield) | Alfanumérico con texto plano                          |
| Descripción                |                               | No             | Area de texto (textarea)  | Alfanumérico con texto enriquecido formato HTML  |
| Banner destacado              | 2MB                       | Si             | Imagen (image)            | Acepta los formatos: png, jpg, gif. , resolución mínima de imágen: 970x270, atributo de texto alternativo habilitado                    |
| Enlace                |                               | No             | Enlace (Link)             | URL Absoluta            |