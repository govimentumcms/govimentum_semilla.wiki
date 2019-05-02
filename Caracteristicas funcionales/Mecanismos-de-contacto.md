<!-- --- title: Mecanismos de contacto -->

Permite gestionar la información relacionada con los datos básicos de la Entidad, especificando los canales de comunicación para los ciudadanos, usuarios y grupos de interés disponibles.  La información publicada a través de esta característica funcional es agrupada en una misma sección y en el pie de página del sitio web de la Entidad.

## Roles de usuarios

* Administrador
* Gestor de contenido
* Ciudadano

## Historias de usuario

| Como | Yo quiero | Para |
| ---  | --------- | ---- |
| Administrador, Gestor de contenido | Crear, editar, eliminar y ver información de mecanismos de contacto de la Entidad | gestionar y comunicar a los visitantes del Portal Web los datos básicos de la Entidad, así como los canales de comunicación | 

### Criterios de aceptación

El tipo de contenido `1. Mecanismos de contacto` debe tener la siguiente estructura de campos:

* `Nombre` (*)
* `Dirección` (*)
* `Recepción de solicitudes o información` (*)
* `Teléfonos` (*)
* `Fax`
* `Línea gratuita`
* `Correo electrónico institucional`
* `Correo electrónico notificaciones judiciales`
* `Ciudad` (*)
* `Departamento` (*)
* `Horario de atención` (*)
* `Apps`
* Código postal y ubicación geográfica
 * `Código postal`
 * `Enlace a mapa`

**Nota:** Los campos marcados con (*) son obligatorios

| Como | Yo quiero | Para |
| ---  | --------- | ---- |
| Ciudadano | Ver la información de los mecanismos de contacto a través la página con datos de la sede principal, y página con el listado de sucursales, sede principal y bloque en el pie de página | Conocer en detalle la sede y sucursales de la Entidad|

#### Página sede principal

Esta página presenta de manera organizada los campos: `Dirección`, `Teléfono`, `Fax`, `Línea Gratuita`, `Correo electrónico institucional`, `Correo electrónico de notificaciones judiciales`, `Horario de atención`, `Departamento`, `Ciudad` y `Código postal`. Incluye un enlace llamado "Ver Mapa" que presenta en forma de popup la georrefernciación de la sede a través del visor de mapas embebido del servicio del código postal de Colombia. Este se obtiene a partir del campo `Enlace a mapa`.

En las opciones de creación del contenido se puede seleccionar la opción que mantiene el registro en la parte superior de la lista _sticky at top of list_, como elemento destacado que identifica a la sede principal.

#### Página Localización física, sucursales o regionales

Esta página presenta una tabla ordenada con los campos: `Nombre`, `Dirección`, `Ciudad`, `Departamento` y `Horario de atención`. Incluye una columna llamada _Datos de Contacto_, que para cada registro permite ampliar la información a través de un botón _Expandir_, el cual presenta mediante un popup los campos `Nombre`, `telefonos`, `línea gratuita` y `correo electrónico institucional`. 

Esta vista presenta todos los registros incluyendo la sede principal.

#### Bloque en el pie de página

En la parte inferior visible en todas las páginas, se presenta una lista no ordenada con los campos: `Dirección`, `Teléfono`, `Fax`, `Línea gratuita`, `Correo electrónico institucional`, `Horario de atención`, `Departamento, Ciudad y Código postal`.

### Estructura de datos

#### Tipo de contenido: 1. Mecanismos de contacto

| Nombre de la etiqueta | Tamaño del campo              | Obligatoriedad | Tipo de campo             | Validación del campo                                  |
|-----------------------|-------------------------------|----------------|---------------------------|-------------------------------------------------------|
|  Nombre               | 150 char                      | Si             | Caja de texto (textfield) | Alfanumérico con texto plano                          |
|  Direccion               | 150 char                      | Si             | Caja de texto (textfield) | Alfanumérico con texto plano                          |
|  Recepción de solicitudes de información               | 150 char                      | Si             | Caja de texto (textfield) | Alfanumérico con texto plano                          |
|  Teléfonos               | 3 Registros                      | Si             | Caja de texto (textfield) | Alfanumérico con texto plano. Incluye prefijo: +57 1                          |
|  Fax               | 3 Registros                      | No             | Caja de texto (textfield) | Alfanumérico con texto plano.                          |
|  Línea gratuita | 3 Registros                      | No            | Caja de texto (textfield) | Alfanumérico con texto plano.                          |
|  Correo electrónico institucional | 128 char                      | No            | Enlace (Link) | Valida url absoluta                          |
|  Correo electrónico notificaciones judiciales | 128 char                      | No            | Enlace (Link) | Valida url absoluta           |
|  Ciudad               | 60 char                      | Si             | Caja de texto (textfield) | Alfanumérico con texto plano                          |
|  Departamento               | 60 char                      | Si             | Caja de texto (textfield) | Alfanumérico con texto plano                          |
|  Horario de atención               | 60 char                      | Si             | Caja de texto (textfield) | Alfanumérico con texto plano                          |
|  Código postal y ubicación geográfica               | N.A                     | No             | Grupo de campos (fieldset) | Grupo de campos con comportamiento colapsible                          |
|  -- Código postal| 60 char                     | No             | Campo de texto (textfield) | Alfanumérico con texto plano                          |
|  -- Enlace a mapa| 128 char                     | No             | Enlace (Link) | Valida url absoluta                         |




