# Descripción de la Entrega
Para la entrega 4 nos concentramos en terminar las funcionalidades definidas al momento de diseñar nuestro MVP. Entre ellas se destacan: la posibilidad de reservar un viaje, recibiendo de manera automática un mail notificando ello; agregar la disponibilidad del viaje y todas las validaciones respectivas y por último, la posibilidad de realizar búsquedas filtrando por fecha dei inicio.

# Casos de uso
![casos-de-uso-entrega-4](https://github.com/FranSpinelli/SoloTravel-documentation/blob/main/imagenes/casos-de-uso-entrega-4.png)

## `Caso de uso - 9`
> Como usuario **Travel Agency** quiero poder cargar una imagen al momento de cargar un nuevo viaje.

### Actores
* Cualquier persona en representación de una agencia de viajes (de ahora en mas denominada `GuestTravelAgency`).

### Descripción del escenario
`GuestTravelAgency`, en la ventana de carga de nuevos viajes, aprieta el boton de carga de imagenes y puede seleccionar una imagen de su ordenador para que esta sea la imagen de portada del nuevo viaje.

## `Caso de uso - 10`
> Como usuario no logeado o **Traveler** puedo ver el detalle de un viaje

### Actores
* Cualquier persona que no este logeada o un traveler (de ahora en mas denominada `GuestTraveler`).

### Descripción del escenario
`GuestTravelAgency` En la pagían principal de la app, se puede apretar la opcion "ver detalle" de cualquier viaje para poder ver la informacion completa de dicho viaje.

## `Caso de uso - 11`
> Como usuario logeado puedo desloguearme de la app.

### Actores
* Cualquier persona que este logeada en la app (de ahora en mas denominada `LoguedUser`).

### Descripción del escenario
`LoguedUser` puede desloguearse de la app a traves de la opcion logout ubicada en el header.