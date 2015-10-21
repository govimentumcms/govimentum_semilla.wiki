## Presentación de imágenes representativas de la Entidad mediante un slideshow, para destacar las imágenes más representativas de la Entidad, ya sea de un evento, noticia o institucional.

### 1. El slideshow a ser publicados en el portal web deben cumplir las siguientes criterios: 

* Nombre

* Descripción

* Imagen

* Enlace 

### 2. Las imágenes que componen el slideshow se puedan asociar a una  noticia o un evento.

## Accesibilidad web

### 1. Factor perceptible: 

 * Característica Alternativas textuales

  - Proporciona un texto alternativo para las imágenes de contenido
  
 * Característica Adaptable

  - Proporciona otros medios visuales diferentes al color para transmitir la información ya se negrilla subrayado y otro. Uso de etiquetas: strong, em, ul

  - La presentación visual del texto e imágenes del texto proporcionan, una relación de contraste 3:5:1. Pruebas con Contrast Analyser 2,2

  - Todo el texto se puede ajustar hasta un 200% a excepción de subtítulos y las imágenes de texto. Control de Modificación tamaño de fuente.

  - Presenta contenido en imágenes de texto que puede ser reemplazado por texto para transmitir información. Utilización de CSS, reemplazando el fondo del texto o utilizando el atributo “ALT”

### 2. Factor operable:

 * Característica accesible por teclado

  - El foco del teclado debe poder moverse y salirse en cualquier punto de cualquier componente. Para cumplir con este conjunto de requisitos es necesario usar el atributo tabindex o el atributo accesskey en HTML, para poder salir del foco e ir rápidamente al siguiente elemento o localizar rápidamente un elemento definido. Cada elemento debe tener por lo menos uno de los 2 atributos.

 * Característica tiempo

  - El usuario debe poder poner en pausa cualquier contenido que se mueva, parpadee, desplaza y que dure mas de 5 segundos, o que actualice automáticamente. Control de tiempo (detener / reproducir). [Información técnica](http://goo.gl/Ln4h65), [Ejemplo 1 de slide show](http://goo.gl/4jIR8F), [Ejemplo 2 de slide show](http://goo.gl/Ttcirf)

 * Característica navegable

  - La pagina web debe tener un titulo que describa su tema o propósito. Título Descriptivo

  - Los componentes que pueden recibir el foco lo deben hacer en un orden que preserve su significado y operabilidad. Tabindex - ordenado

  - Los encabezados y etiquetas deben describir el tema o propósito atributo title=" "

  - El indicador del foco del teclado debe ser visible a:focus {color:blue;background: yellow}

### 3. Factor comprensible:

 * Característica legible

  - Cualquier componente de la página al recibir el foco no cambia el contenido de la página. Comportamiento del foco

### 4. Factor Robusto:

 * Característica compatible

  - En los contenidos implementados, los elementos están anidados con apertura y cierre de  todas las etiquetas 

  - En los contenidos implementados, los elementos no contienen atributos duplicados 

  - En los contenidos implementados, los elementos no tienen ID repetidos
Los contenidos implementados están empleados de acuerdo a su especificación (HTML)

  - Los componentes de la interfaz de usuario, el nombre y la función deben estar determinados por software, ademas Los estados, propiedades y valores que puedan ser asignados por el usuario deben ser especificados por software