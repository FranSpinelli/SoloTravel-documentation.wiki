# Descripcion de la Entrega
En esta entrega se propuso desglosar al usuario único propuesto en la prueba de concepto, en dos roles. Por un lado aparece la idea del usuario **Traveler**, que es aquel usuario que va a utilizar el sitio para realizar busquedas de los viajes ofrecidos, el marcado de estos viajes como favoritos si le resultan interesantes y la suscripción a estos viajes si asi lo desea. Por el otro lado tenemos la noción del usuario **Travel Agency**, que es aquel tipo de usuario que va a utilizar el sitio para realizar la promoción de sus viajes, logrando asi mayor visibilidad, publicidad y la posibilidad de atraer nuevos clientes.

# Casos de uso
![casos-de-uso-entrega-1](https://github.com/FranSpinelli/SoloTravel-documentation/blob/main/imagenes/casos-de-uso-entrega-1.png)

## `Caso de uso - 3`
> Como usuario **Traveler** quiero poder loguearme utilizando mi cuenta y contraseña de gmail.

### Actores
* Cualquier persona con cuenta de gmail (de ahora en mas denominada `Guest`).

### Descripción del escenario
`Guest` se loguea a SoloTravel a utilizando su cuenta y contraseña de gmail, luego ya esta habilitado a realizar todas las acciones de un Traveler.

### Secuencia de interacciones
1. `Guest` ingresa a la sección de logueo del sitio.
2. `Guest` selecciona la opción para loguearse como **Traveler** utilizando su cuenta de gmail de Google.
3. Se abre una ventana pop-up en donde `Guest` debe elegir con que cuenta de gmail loguearse.
4. Se realiza el login exitoso, se mostrará la página principal de SoloTravel indicando en la esquina superior derecha que el usuario `Guest` ya se encuentra logueado.

## `Caso de uso - 4`
> Como usuario **Travel Agency** quiero poder loguearme utilizando un mail y contraseña a elección.

### Actores
* Cualquier persona en representación de una agencia de viajes (de ahora en mas denominada `GuestTravelAgency`).

### Descripción del escenario
`GuestTravelAgency` se loguea a SoloTravel a utilizando una cuenta y contraseña, luego una snack bar aparece indicando si el logeo fue correcto o no.

### Secuencia de interacciones
1. `GuestTravelAgency` ingresa a la sección de logueo del sitio.
2. `GuestTravelAgency` selecciona la opción para loguearse como **Travel Agency** utilizando el respectivo mail y contraseña.
3. Se abre la respectiva ventana de login en donde se deberán ingresar el mail y la contraseña correspondiente.
4. Se realiza el login exitoso, y se muestra una snack bar indicando que asi lo fue.

### Flujos secundarios
1. Si el mail ingresado no tiene formato de mail, se mostrará un mensaje de error indicándolo.
2. Si alguno de los campos del login (mail y/o contraseña) se encuentran vacios se mostrara un mensaje de error en el campo en cuestión.


