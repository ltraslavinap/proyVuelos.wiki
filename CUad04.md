## Identificación
| Campo | Información |
|-------------------------|--------------------------------|
| Autor | Laura Traslaviña |
| Nombre | Administrar vuelos |
| Descripción | El administrador encontrará tres opciones en las podrá añadir, eliminar y modificar vuelos para que la información sea visible para los clientes al momento de querer hacer la compra |
| Datos entrada | N/A |
| Datos salida | N/A |
| Actor | Administrador |
| Requerimiento base | |
| Precondiciones | Haber ingresado a la sesión de administrador |
| Postcondiciones | Regresar a la pantalla que lo invocó |
| Mockup | ![Administrar vuelos](https://user-images.githubusercontent.com/90293510/138372975-e3a36f11-6b03-47ee-9226-8b778d79f72f.PNG) |

## Flujo
| Paso | Solución |
|-------------------------|--------------------------------|
|1. Hacer click en "Crear vuelo"| 1.1. Redirigir a la pantalla "Comprar tiquetes"|
|2. Hacer click en "Cancelar tiquetes"| 2.1. Redirigir a la pantalla "Cancelar tiquetes"|
|3. Hacer click en "Reprogramar tiquetes"|3.1. Redirigir a la pantalla de "Reprogramar tiquetes"|
|4. Hacer click en "Editar perfil"|4.1. Redirigir a la pantalla de "Editar perfil"|
|5. Hacer click en "Eliminar cuenta"|5.1. Mensaje en pantalla "¿Está seguro que desea eliminar su cuenta?"|
| |5.2. Hacer click en "Sí"|
| |5.2.1. Mensaje en pantalla "Cuenta eliminada"|
| |5.3. Hacer click en "No"|
| |5.3.1 Redirigir a pantalla "	Administrar cliente"|
|6. Hacer click en "Cerrar sesión"|6.1. Redirigir a pantalla "Iniciar sesión cliente"|

## Excepciones
| Paso | Solución |
|-------------------------|--------------------------------|
|1. Hacer click en "Comprar tiquetes"| 1.1. Redirigir a la pantalla "Crear vuelo"|
|2. Hacer click en "Modificar vuelo"| 2.1. Redirigir a la pantalla "Modificar vuelo"|
|3. Hacer click en "Eliminar vuelo"|3.1. Redirigir a la pantalla de "Eliminar vuelo"|