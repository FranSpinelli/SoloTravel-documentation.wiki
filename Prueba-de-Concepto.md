# Arquitectura

SoloTravel es un proyecto pensado para que sea ejecutado sobre el navegador web. El cliente de javascipt envía y recibe eventos y respuestas a través de la librería Axios HTTP Library y ésta, a su vez, interactúa con sockets del servidor para recibir o devolver información.

El servidor de Spring Boot está configurado para persistir información a través de una base de datos de MySQL.

![](https://github.com/FranSpinelli/SoloTravel-documentation/blob/main/imagenes/diagrama-arquitectura.png)

# Casos de Uso

![](https://github.com/FranSpinelli/SoloTravel-documentation/blob/main/imagenes/diagrama-casos-de-uso.png)

## `Caso de Uso - 1`
> Como usuario quiero ver todos los viajes ofrecidos y poder filtrarlos por nombre
### Actores
* Usuarix anónimx `Guest`
### Descripción del escenario
`Guest` ingresa a la página principal del sitio web, desde allí puede ver los viajes ofrecidos y filtrarlos por nombre

## `Caso de Uso - 2`
> Como usuario quiero Marcar, desmarcar como favorito un viaje y poder ver todos los viajes marcados como favoritos
### Actores
* Usuarix anónimx `Guest`
### Descripción del escenario
* `Guest` ingresa a la página principal del sitio web, desde allí puede marcar y desmarcar como favoritos los viajes
* `Guest` puede ir a la página _"mis favoritos"_ para poder ver todos los viajes marcados como favoritos hasta el momento, si no tiene favoritos, un mensaje informativo es mostrado desde allí puede desmarcar como favorito y dicha pagina se va a ir actualizando dinamicamente.

