<!-- --- title: CMS Mecanismos de contacto -->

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
| Ciudadano | Ver la información de los mecanismos de contacto a través la página con datos de la sede principal, y página con el listado de sucursales, sede principal y pie de página | Conocer en detalle la sede y sucursales de la Entidad|

#### Página sede principal

Esta página presenta de manera organizada los campos: `Dirección`, `Teléfono`, `Fax`, `Línea Gratuita`, `Correo electrónico institucional`, `Correo electrónico de notificaciones judiciales`, `Horario de atención`, `Departamento`, `Ciudad` y `Código postal`. Incluye un enlace llamado "Ver Mapa" que presenta en forma de popup la georrefernciación de la sede a través del visor de mapas del servicio del código postal de Colombia. Este se obtiene a partir del campo `Enlace a mapa`.


