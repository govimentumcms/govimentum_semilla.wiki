## Eventos es un tipo de contenido que permite publicar los eventos que realiza la Entidad, en el que se pueda observar la programación de los eventos a través de un calendario y el detalle de los mismos.

### 1. La información a publicar de los eventos es:

 - Nombre

 - Lugar (Autocompletado)

 - Fecha / hora inicio

 - Fecha / hora finalización

 - Repetición: Lista desplegable con las frecuencias (diaria, semanal, mensual, anual)

 - Descripción

 - Multimedia, imágenes y/o vídeos. (Las fotos deben solicitar por obligación la descripción de la imagen)

 - Antecedentes, para mostrar si dicho evento ya se ha realizado anteriormente.

 - Boletería (descripción de los tipos y precios de la boletería)

 - Archivos adjuntos.

 - Información de contacto

 - Palabras claves, metadatos,etiquetas.

 - Categoria o tag

 - Opción para incluir el enlace a un formulario de inscripción creado previamente,  con la  información básica en el caso que el evento lo requiera (los campos mínimos que debe contener el formulario son: nombres y apellidos (*), correo electrónico (*), teléfono móvil, fecha de nacimiento). Los campos acompañados con un (*) son de obligatorio diligenciamiento.

### 2.  En el detalle del evento  se debe observar el título, la fotografía o video (si existe) se visualiza a través de un slide, fecha/hora de inicio, fecha/hora de finalización, lugar, contacto, botón formulario de inscripción (de ser necesario), la descripción, antecedentes (listado de enlaces de eventos anteriores, palabras claves y una lista de enlaces con las entradas relacionadas.  

### En la parte superior se debe visualizar los botones para ampliar  y disminuir el tamaño de la fuente de la letra del evento, un  botón para imprimir el evento y botón para compartirlo por , redes sociales  y si es un móvil incluir whatsapp.

### 3. Los eventos se visualizarán en el Portal Web en el calendario de eventos. De tal manera, que se destaque con un color el día en el que hay un evento durante el mes que se esta visualizando en el calendario. 

### 4. En el calendario, si el evento ya se ha realizado, el día se debe observar en tonos grises (blanco y negro) como si estuviera inactivo. Sin embargo, no será despublicado para poder ser consultado a pesar de ya haber ocurrido.

## ACCESIBILIDAD WEB
### Vista calendario en el home. [Tipo IDARTES](http://www.idartes.gov.co/)

### 1. Factor perceptible: 

 * Característica Adaptable

  - Proporciona otros medios visuales diferentes al color para transmitir la información ya se negrilla subrayado y otro. Uso de etiquetas: strong, em, ul

  - Todo el texto se puede ajustar hasta un 200% a excepción de subtítulos y las imágenes de texto. Control de Modificacion tamaño de fuente

### 2. Factor operable:

 * Característica accesible por teclado

  - El foco del teclado debe poder moverse y salirse en cualquier punto de cualquier componente.

 * Característica navegable

  - Los encabezados y etiquetas deben describir el tema o propósito atributo title=" "

  - El indicador del foco del teclado debe ser visible a:focus {color:blue;background: yellow}

### 3. Factor comprensible: 

 * Característica legible

  - Proporciona un mecanismo para identificar frases y palabras inusuales, expresiones idiomáticas jergas y abreviaturas. <abbr></abbr> abreviaturas

 * Característica predecible

  - Cualquier componente de la página al recibir el foco no cambia el contenido de la página. Comportamiento del foco.


### 4. Factor Robusto:

 * Característica compatible

  - En los contenidos implementados, los elementos están anidados con apertura y cierre de  todas las etiquetas 

  - En los contenidos implementados, los elementos no contienen atributos duplicados 

  - En los contenidos implementados, los elementos no tienen ID repetidos
Los contenidos implementados están empleados de acuerdo a su especificación (HTML)

  - Los componentes de la interfaz de usuario, el nombre y la función deben estar determinados por software, ademas Los estados, propiedades y valores que puedan ser asignados por el usuario deben ser especificados por software.

### Se específica el código fuente recomendado:

#### <h1>Calendario de eventos accesible</h1>
<table class='calendar' cellspacing="" cellpadding="3" border="1" summary="En este calendario podrá consultar la programación de eventos de IDARTES">
<tr>
<th id="month" class='month' scope="col" colspan="7"> OCTUBRE 2015 </th>
</tr>
 <tr>
   <th id="sun" scope="col" abbr="Domingo">D</th>
   <th id="mon" scope="col" abbr="Lunes">L</th>
   <th id="tue" scope="col" abbr="Martes">M</th>
   <th id="wed" scope="col" abbr="Miércoles">C</th>
   <th id="thu" scope="col" abbr="Jueves">J</th>
   <th id="fri" scope="col" abbr="Viernes">V</th>
   <th id="sat" scope="col" abbr="Sábado">S</th>
 </tr>
 <tr>
   <td>&nbsp;</td>
   <td><a href="" class="mod_events_daylink" title="Ir al calendario - día actual">1</a></td>
   <td>2</td>
   <td>3</td>
   <td>4</td>
   <td>5</td>
   <td>6</td>
 </tr>
 <tr>
   <td>7</td>
   <td>8</td>
   <td>9</td>
   <td>10</td>
   <td>11</td>
   <td>12</td>
   <td>13</td>
 </tr>
 <tr>
   <td>14</td>
   <td>15</td>
   <td>16</td>
   <td>17</td>
   <td>18</td>
   <td>19</td>
   <td>20</td>
 </tr>
 <tr>
   <td>21</td>
   <td>22</td>
   <td>23</td>
   <td>24</td>
   <td>25</td>
   <td>26</td>
   <td>27</td>
 </tr>
 <tr>
   <td>28</td>
   <td>29</td>
   <td>30</td>
   <td>31</td>
   <td>&nbsp;</td>
   <td>&nbsp;</td>
   <td>&nbsp;</td>
 </tr>
</table>


### Vista calendario en el día específico. [Tipo IDARTES](http://www.idartes.gov.co/index.php/artedramatico-eventos/day.listevents/2015/10/08/527%7C528%7C529%7C530%7C531%7C532%7C533%7C534%7C535%7C536%7C537%7C538%7C539%7C540%7C541%7C566%7C567%7C568%7C569%7C570)

### 1. Factor perceptible: 

 * Característica Adaptable

  - Proporciona otros medios visuales diferentes al color para transmitir la información ya se negrilla subrayado y otro. Uso de etiquetas: strong, em, ul

  - Todo el texto se puede ajustar hasta un 200% a excepción de subtítulos y las imágenes de texto. Control de Modificacion tamaño de fuente

### 2. Factor operable:

 * Característica accesible por teclado

  - El foco del teclado debe poder moverse y salirse en cualquier punto de cualquier componente.

 * Característica navegable

  - Los encabezados y etiquetas deben describir el tema o propósito atributo title=" "

  - El indicador del foco del teclado debe ser visible a:focus {color:blue;background: yellow}

### 2. Factor comprensible:

 * Característica legible

  - Proporciona un mecanismo para identificar frases y palabras inusuales, expresiones idiomáticas jergas y abreviaturas. <abbr></abbr> abreviaturas

 * Característica predecible

  - Cualquier componente de la página al recibir el foco no cambia el contenido de la página. Comportamiento del foco.

### 3. Factor Robusto:

 * Característica compatible

  - En los contenidos implementados, los elementos están anidados con apertura y cierre de  todas las etiquetas 

  - En los contenidos implementados, los elementos no contienen atributos duplicados 

  - En los contenidos implementados, los elementos no tienen ID repetidos
Los contenidos implementados están empleados de acuerdo a su especificación (HTML)

  - Los componentes de la interfaz de usuario, el nombre y la función deben estar determinados por software, ademas Los estados, propiedades y valores que puedan ser asignados por el usuario deben ser especificados por software.

### Se específica el código fuente recomendado:

<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<title>Eventos para el día</title>
<style>
.calendar tr td a:focus,
.calendar tr td:focus{
outline:solid;
outline-color:#C0F;
}
</style>
</head>

<body>

<h1>Eventos para el día</h1>
<table class='calendar' cellspacing="" cellpadding="3" border="1" summary="En esta tabla podrá consultar los eventos del día">
<tr>
  <th id="month" class='month' scope="col" colspan="2"> 8 de octubre de 2015 </th>
</tr>
<tr>
  <th id="H" scope="col" abbr="Hora">Hora</th>
  <th id="N" scope="col" abbr="Nombre de la actividad">Nombre de la actividad</th>
</tr>
<tr>
  <td>08:00am</td>
  <td><ul>
<li><a href="" class="mod_events_daylink" title="Consultar esta actividad Cultura en común. San Cristobal">Cultura en común. San Cristobal</a></li>
</ul></td>
</tr>
<tr>
  <td>06:00pm</td>
  <td><ul>
<li><a href="" class="mod_events_daylink" title="Consultar esta actividad Talleres Workshop Vialterna. Danza">Talleres Workshop Vialterna. Danza</a></li>
<li><a href="" class="mod_events_daylink" title="Consultar esta actividad Payambó. El parque">Payambó. El parque</a></li>
</ul></td>
</tr>
</table>
</body>
</html>