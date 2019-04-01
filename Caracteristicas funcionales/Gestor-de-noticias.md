# Gestor de noticias

El propósito de esta característica funcional es el de proveer a las oficinas de comunicaciones de una herramienta que les permita gestionar contenido de noticias enriquecido con múltiples imágenes destacadas, texto principal (lead), cuerpo noticias, enlaces y archivos adjuntos

## Roles de usuarios

* Administrador
* Gestor de contenido
* Ciudadano

## Historias de usuario

| Como | Yo quiero | Para |
| ---  | --------- | ---- |
| Administrador | Crear, editar, eliminar y ver noticias | gestionar y comunicar a los visitantes del Portal Web las información de interés de la Entidad|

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



## Accesibilidad web

### 1. Factor perceptible: 

 * Característica Alternativas textuales

  - Usa listas reales o las simula de manera correcta

  - Proporciona un texto alternativo para las imágenes de contenido
  
 * Característica Adaptable

  - Sigue estándares de diseño que permiten la ubicación intuitiva del contenido.

  - Proporciona otros medios visuales diferentes al color para transmitir la información ya se negrilla subrayado y otro. Uso de etiquetas: strong, em, ul

  - La presentación visual del texto e imágenes del texto proporcionan, una relación de contraste 3:5:1. Pruebas con Contrast Analyser 2,2

  - Todo el texto se puede ajustar hasta un 200% a excepción de subtítulos y las imágenes de texto. Control de Modificación tamaño de fuente.

  - En la presentación visual de los bloques de texto el ancho no debe ser mayor a 80 caracteres.

  - En la presentación visual de los bloques el texto no debe estar justificado. evitar: align=justify

  - En la presentación visual de los bloques el interlineado debe  ser al menos de espacio y medio dentro de los párrafos y el espacio entre párrafos 1,5 mayor que el interlineado.

### 2. Factor operable:

 * Característica accesible por teclado

  - El foco del teclado debe poder moverse y salirse en cualquier punto de cualquier componente.

 * Característica navegable

  - Se debe crear un mecanismo para evitar los bloques de contenido que se repitan en múltiples paginas web. Bloques repetidos.

  - El indicador del foco del teclado debe ser visible a:focus {color:blue;background: yellow}

  - El texto de cada enlace debe ser claro y tener significado por si solo, además debe saber el propósito de un enlace solo con su nombre a menos que este sea ambiguo. Atributo title ““

  - Se deben usar encabezados de sección para organizar el contenido.

### 3. Factor comprensible:

 * Característica legible

  - Proporciona detección por software del idioma en partes de un contenido (palabras, frases). lang="es"

 * Característica predecible

 - Cualquier componente de la página al recibir el foco no cambia el contenido de la página. Comportamiento del foco

### 4. Factor Robusto:

 * Característica compatible

  - En los contenidos implementados, los elementos están anidados con apertura y cierre de  todas las etiquetas 

  - En los contenidos implementados, los elementos no contienen atributos duplicados 

  - En los contenidos implementados, los elementos no tienen ID repetidos
Los contenidos implementados están empleados de acuerdo a su especificación (HTML)

  - Los componentes de la interfaz de usuario, el nombre y la función deben estar determinados por software, ademas Los estados, propiedades y valores que puedan ser asignados por el usuario deben ser especificados por software