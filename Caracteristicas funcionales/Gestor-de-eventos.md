<!-- --- title: Calendario de actividades -->


Esta característica funcional incluye campos que brindan una amplia descripción de los eventos de la Entidad tales como: fecha de inicio, fecha fin, carrusel de imágenes, enlaces externos, noticias relacionadas, entre otros.

## Roles de usuarios

* Administrador
* Gestor de contenido
* Ciudadano

## Historias de usuario

| Como | Yo quiero | Para |
| ---  | --------- | ---- |
| Administrador, Gestor de contenido | Crear, editar, eliminar y ver eventos | gestionar y comunicar a los visitantes del Portal Web la información de interés de la Entidad|

### Criterios de aceptación

El tipo de contenido `2.6 Calendario de actividades` debe tener la siguiente estructura de campos:

* `Nombre` (*)
* `Lugar` (*)
* `Fecha` (*)
* `Frecuencia`
* `Descripción` (*) 
* `Galería de imágenes`
* `Antecedentes`
* `Boletería`
* `Archivos adjuntos`
* `Información de contacto` (*)
* `Palabras clave` (*)
* `Inscripción`
* `Video`

**Nota:** Los campos marcados con (*) son obligatorios

| Como | Yo quiero | Para |
| ---  | --------- | ---- |
| Ciudadano | Ver el calendario de actividades destacadas de la Entidad mediante un bloque destacado, lista y detalle | Conocer la información de interés publicada por la Entidad|

### Criterios de aceptación

#### Bloque calendario de eventos

Los eventos se visualizarán en el Home del Portal Web a través de un bloque destacado con el calendario del mes corriente, de tal manera que se destaque con un color el día en el que hay un evento enlazando al usuario con el detalle del evento de su interés.

En el calendario, si el evento ya se ha realizado, el día se debe observar en tonos grises (blanco y negro) como si estuviera inactivo. Sin embargo, no será despublicado para poder ser consultado a pesar de ya haber ocurrido.


#### Página lista de eventos

* En la página de Calendario de eventos del Portal Web se debe visualizar un listado items de contenido con `Nombre` y `Descripción`, `Fecha y Hora` de inicio y un hipervínculo para conocer el detalle del evento. 
* Se mostrará máximo 10 de items de eventos controlados por paginador.

#### Página detalle del evento

En esta página se debe observar el Nombre, la `imágen destacada` que en caso de ser mayor a una se visualiza a través de un slide, `Fecha y hora` de inicio y de finalización, `Lugar`, `Información de contacto`, botón al formulario de `Inscripción` (de ser necesario), la `Descripción`, listado de enlaces de noticias relacionadas o `Antecedentes`, `Palabras clave`, y una lista de `Videos` de youtube con sus imágenes miniatura.  

En la parte inferior se deben visualizar los botones para ampliar  y disminuir el tamaño de la fuente de la letra del evento, un  botón para imprimir el evento y botón para enviarlo por correo electrónico.

### Criterios de terminación

* [Accesibilidad web](/Accesibilidad+web)
* [Diseño responsivo](https://purecss.io/grids/)
* Navegación consistente en urls, breadcrumbs y contexto

### Estructura de datos

#### Tipo de contenido: 2.6 Calendario de actividades

| Nombre de la etiqueta | Tamaño del campo              | Obligatoriedad | Tipo del dato del campo   | Validación del campo                                  |
|-----------------------|-------------------------------|----------------|---------------------------|-------------------------------------------------------|
|  Nombre               | 150 char                      | Si             | Caja de texto (textfield) | Alfanumérico con texto plano                          |
|  Lugar                | 150 char                      | Si             | Término de referencia (Term reference)| Término de referencia del Vocabulario (Eventos lugares) con control de autocompletado|                     
|  Fecha                | Sin límite de registros c/u de 12 Char| Si | Fecha (date)| Popup desplegable con el formato dd/mm/aaaa que recoge fecha de finalización|
|  Frecuencia           | 150 Char                       | No             | Término de referencia (Term reference)| Término de referencia del Vocabulario (Eventos frecuencia) con control de selector|
|  Descripción          | 1024 Char                       | Si             | Fecha (date)              | Popup desplegable con el formato dd/mm/aaaa           |
| Boletería             | 500 char                      | No             | Área de texto (textarea)  | Alfanumérico con texto enriquecido formato HTML       |
| Imagenes destacadas   | 400 Kb                        | No             | Imagen (image)            | Acepta los formatos: png, jpg, gif; Resolución minima de la imagen 310x204px y atributos título y texto alternativo|
| Contenidos relacionados | Sin límite de registros     | No             | Referencia a Entidad (Entity Reference)  | Widget de autocompletado para obtener y relacionar contenidos de eventos y noticias |
| Archivos adjuntos     |  10 archivos 2 MB por archivo | No             | Archivo (File)            |  Acepta formatos: pdf, doc, docx, odt, xls, xlsx, zip |
| Información de contacto | 150 char | Si             | Área de texto (textarea)            |  Alfanumérico con texto plano |
| Palabras clave | Sin límite de valores | Si             | Término de referencia (Term reference)           |  Widget de autocompletado a partir del vocabulario (Eventos Palabras Clave) |
| Inscripción | 150 char | No             | Enlace (Link)           | Validación de URL Absoluta, abre en una nueva ventana,  |
| Video                | 4 registros                          | No             | Video de youtube (Youtube video)             | Recibe la URL absoluta de un video en la plataforma youtube.com          |

#### Vocabulario: Eventos frecuencia

Lista de términos predeterminados

* Anual
* Diaria
* Mensual
* Semanal

### Marcado recomendado para bloque del calendario de eventos 
```html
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
```
El cual se renderiza de la siguiente manera: 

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