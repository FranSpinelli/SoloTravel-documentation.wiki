# Descripcion de la Entrega
Para la entrega 2 del trabajo, se realizó la posibilidad de registrar nuevas agencias de viajes a la plataforma, ya que hasta ese momento solamente existía la posibilidad de loguearse usando datos mockeados en la bbdd al levantar la app. Además, aparece la noción de panel de administración de una **Travel Agency** en donde esta podrá, por lo pronto, ver sus viajes cargados hasta el momento y realizar la carga de nuevos viajes, si asi lo desea.

# Casos de uso
![casos-de-uso-entrega-2](https://github.com/FranSpinelli/SoloTravel-documentation/blob/main/imagenes/casos-de-uso-entrega-2.png)

## `Caso de uso - 5`
> Como usuario **Travel Agency** quiero poder registrarme.

### Actores
* Cualquier persona en representación de una agencia de viajes (de ahora en mas denominada `GuestTravelAgency`).

### Descripción del escenario
`GuestTravelAgency` Se registra a SoloApp ingresando los datos solicitados, luego ya puede usar dichos datos para loguearse.

### Secuencia de interacciones
1. `GuestTravelAgency` ingresa a la sección de logueo y registro del sitio.
2. `GuestTravelAgency` selecciona la opción para registrarse como **Travel Agency** ingresando una serie de datos.
3. Luego de haberse realizado el registro, se le indica a `GuestTravelAgency` mediante una snack bar que el registro fue exitoso y se lo devuelve a la seccion de logueo y registro.

### Flujos secundarios
1. Si alguno de los campos del registro se encuentra vacio se mostrara un mensaje de error en el campo en cuestión.
2. Si alguno de los campos no respeta el formato esperado para dicho campo, se mostrara un mensaje de error en el campo en cuestión.

## `Caso de uso - 6`
> Como usuario **Travel Agency**, luego de loguearme, quiero poder mis viajes cargados hasta el momento y poder cargar nuevos viajes si asi lo deseo.

### Actores
* Cualquier persona en representación de una agencia de viajes (de ahora en mas denominada `GuestTravelAgency`).

### Descripción del escenario
`GuestTravelAgency` luego de loguearse puede ver todos sus viajes cargados hasta el momento y tiene la opcion de cargar nuevos viajes.

### Secuencia de interacciones
1. `GuestTravelAgency` se loguea en Solo Travel con su usuario y contraseña.
2. `GuestTravelAgency` es redirigido a su panel de administración, en donde puede ver todos sus viajes cargados hasta el momento.
3. En la esquina inferior derecha hay un botón que le permitirá cargar nuevos viajes si asi lo desea.
4. Al presionar dicho botón se abrirá una ventana de carga de nuevos viajes.
5. Luego de haber realizado la carga de un nuevo viaje, se redirigirá al `GuestTravelAgency` al panel de administración y allí podrá ver al nuevo viaje cargado.

# Fixes
Se realizaron fixes de la entrega anterior relacionados a la seguridad de la app ya que no se estaban haciendo chequeos de ningún tipo y un usuario no logueado podía hacer acciones que no se esperan que un usuario en tal estado pueda hacer. Para realizar eso se empezó a hacer chequeo del token del usuario **Traveler** logrando asi que solamente un **Traveler** ya logeado pueda hacer las acciones correspondientes.

