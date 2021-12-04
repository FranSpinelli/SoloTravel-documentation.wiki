# Descripción de la Entrega
Para la entrega 4 nos concentramos en terminar las funcionalidades definidas al momento de diseñar nuestro MVP. Entre ellas se destacan: la posibilidad de reservar un viaje, recibiendo de manera automática un mail notificando ello; agregar la disponibilidad del viaje y todas las validaciones respectivas y por último, la posibilidad de realizar búsquedas filtrando por fecha dei inicio.

# Casos de uso
![casos-de-uso-entrega-4](https://github.com/FranSpinelli/SoloTravel-documentation/blob/main/imagenes/casos-de-uso-entrega-4.png)

## `Caso de uso - 9`
> Como usuario no logeado o **Traveler** quiero poder ver la disponibilidad de un viaje.

### Actores
* Cualquier persona no logeada o **traveler** (de ahora en mas denominada `GuestTraveler`).

### Descripción del escenario
`GuestTraveler`, ya sea que esté en la ventana principal, donde se pueden ver todos los viajes o en el detalle de un viaje específico, se podrá visualizar la cantidad de lugares disponibles que le queda a un viaje.

## `Caso de uso - 10`
> Como usuario **Travel Agency** quiero que no se me permita editar o eliminar viajes una vez que tienen al menos una reserva.

### Actores
* Cualquier persona en representación de una **Travel Agency** (de ahora en mas denominada `GuestTravelAgency`).

### Descripción del escenario
`GuestTravelAgency` en el panel de administracion propio, no podrá editar ni eliminar aquellos viajes que tengan realizada al menos una reserva.

## `Caso de uso - 11`
> Como usuario **Traveler** quiero tener la posibilidad de poder reservar un viaje

### Actores
* Cualquier persona en representación de un **Traveler** (de ahora en mas denominada `GuestTraveler`).

### Descripción del escenario
`GuestTraveler` en la ventana de detalle de un viaje, puede reservar un lugar en dicho viaje siempre y cuando este tenga disponibilidad

## `Caso de uso - 12`
> Como usuario **Traveler** quiero que me llegue automaticamente un mail notificandome que una reserva fue realizada con exito

### Actores
* Cualquier persona en representación de un **Traveler** (de ahora en mas denominada `GuestTraveler`).

### Descripción del escenario
`GuestTraveler` recibirá dichos mails en su casilla de mail con la cual se logeó

## `Caso de uso - 13`
> Como usuario **Travel Agency** quiero que me llegue automaticamente un mail notificando que se realizo una reserva en alguno de mis viajes y el cual contenga los datos de la persona que realizó dicha reserva

### Actores
* Cualquier persona en representación de una **TravelAgency** (de ahora en mas denominada `GuestTravelAgency`).

### Descripción del escenario
`GuestTravelAgency` recibirá dichos mails en la casilla de mail la cual declaró al momento de registrarse en la plataforma

