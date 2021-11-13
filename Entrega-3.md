# Descripción de la Entrega
Para la entrega 3, como feature principal se encuentra la posibilidad de cargar una foto para que sea la portada de un viaje al momento de la creación de este. Ademas, se realizaron diversos fixes que estaban pendientes, como lo es la incorporación del logo de la app en el header de la misma y las verificaciones en el registro de una travel agency, la modificacion de un viaje y la alta de un viaje.

# Casos de uso
![casos-de-uso-entrega-2](https://github.com/FranSpinelli/SoloTravel-documentation/blob/main/imagenes/casos-de-uso-entrega-3.png)

## `Caso de uso - 6`
> Como usuario **Travel Agency** quiero poder cargar una imagen al momento de cargar un nuevo viaje.

### Actores
* Cualquier persona en representación de una agencia de viajes (de ahora en mas denominada `GuestTravelAgency`).

### Descripción del escenario
`GuestTravelAgency`, en la ventana de carga de nuevos viajes, aprieta el boton de carga de imagenes y puede seleccionar una imagen de su ordenador para que esta sea la imagen de portada del nuevo viaje.

## `Caso de uso - 7`
> Como usuario no logeado o **Traveler** puedo ver el detalle de un viaje

### Actores
* Cualquier persona que no este logeada o un traveler (de ahora en mas denominada `GuestTraveler`).

### Descripción del escenario
`GuestTravelAgency` En la pagían principal de la app, se puede apretar la opcion "ver detalle" de cualquier viaje para poder ver la informacion completa de dicho viaje.

## `Caso de uso - 8`
> Como usuario logeado puedo desloguearme de la app.

### Actores
* Cualquier persona que este logeada en la app (de ahora en mas denominada `LoguedUser`).

### Descripción del escenario
`LoguedUser` puede desloguearse de la app a traves de la opcion logout ubicada en el header.