<!-- --- title: Criterios de Accesibilidad web -->

## 1. Factor perceptible

 * **Característica Alternativas textuales**
   * Usa listas reales o las simula de manera correcta
   * Proporciona un texto alternativo para las imágenes de contenido
  
 * **Característica Adaptable**
   * Sigue estándares de diseño que permiten la ubicación intuitiva del contenido.
   * Proporciona otros medios visuales diferentes al color para transmitir la información como negrilla subrayado y otros mediante el uso de etiquetas: `strong`, `em`, `ul`  
   * La presentación visual del texto e imágenes del texto proporcionan, una relación de contraste 3:5:1.
   * Todo el texto se puede ajustar hasta un 200% a excepción de subtítulos y las imágenes de texto. Control de Modificación tamaño de fuente.
   * En la presentación visual de los bloques de texto el ancho no debe ser mayor a 80 caracteres.
   * En la presentación visual de los bloques el texto no debe estar justificado. evitar: `text-align: justify`
   * En la presentación visual de los bloques el interlineado debe  ser al menos de espacio y medio dentro de los párrafos y el espacio entre párrafos 1,5 mayor que el interlineado.

## 2. Factor operable

 * **Característica accesible por teclado**

   * El foco del teclado debe poder moverse y salirse en cualquier punto de cualquier componente.

 * **Característica navegable**

   * Se debe crear un mecanismo para evitar los bloques de contenido que se repitan en múltiples paginas web. Bloques repetidos.
   * El indicador del foco del teclado debe ser visible `a:focus {color:blue;background: yellow}`
   * El texto de cada enlace debe ser claro y tener significado por si solo, además debe saber el propósito de un enlace solo con su nombre a menos que este sea ambiguo mediabte el atributo `title`
   * Se deben usar encabezados de sección para organizar el contenido.

## 3. Factor comprensible

 * **Característica legible**

   * Proporciona detección por software del idioma en partes de un contenido (palabras, frases). `lang="es"`
   * Proporciona un mecanismo para identificar frases y palabras inusuales, expresiones idiomáticas jergas y abreviaturas mediante la etiqueta `<abbr></abbr>`.

 * **Característica predecible**

   * Cualquier componente de la página al recibir el foco no cambia el contenido de la página. Comportamiento del foco

## 4. Factor Robusto

 * **Característica compatible**

   * En los contenidos implementados, los elementos están anidados con apertura y cierre de  todas las etiquetas 
   * En los contenidos implementados, los elementos no tienen atributos `id` repetidos
   * Los contenidos implementados están empleados de acuerdo a su especificación (HTML)
   * Los componentes de la interfaz de usuario, el nombre y la función deben estar determinados por software, ademas Los estados, propiedades y valores que puedan ser asignados por el usuario deben ser especificados por software