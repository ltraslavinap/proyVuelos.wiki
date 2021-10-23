## Identificación
| Campo | Información |
|-------------------------|--------------------------------|
| Autor | Laura Traslaviña |
| Nombre | Registrar cliente |
| Descripción | El cliente para registrarse ingresará sus datos personales como nombre, apellido, cédula, teléfono y correo. Adicional creará un nombre de usuario y contraseña para tener acceso a la plataforma. Cuando todo esté registrado el cliente le dará click al botón "Crear nueva cuenta", aparecerá un mensaje de confirmación que el usuario se creó correctamente, se le dará click al botón "Aceptar" y redirigirá al cliente a la pantalla de "Administrar cliente" |
| Datos entrada | Nombre, apellido, cédula, teléfono, correo, usuario, contraseña |
| Datos salida | N/A |
| Actor | Cliente |
| Requerimiento base | RQ02 |
| Precondiciones | Todos los espacios deben estar digitados |
| Postcondiciones |  |
| Mockup | ![Registro](https://user-images.githubusercontent.com/90293510/135959764-57ce86cd-8fce-4edb-9ba2-53aeed4dca23.PNG) ![Registro correctamente](https://user-images.githubusercontent.com/90293510/135959771-f634dfb9-974d-4a9a-a9d1-85d068128970.PNG) |

## Flujo
| Paso | Solución |
|-------------------------|--------------------------------|
|1. Ingresar nombre, apellido, cédula, teléfono, correo, usuario y contraseña| |
|2. Hacer click en "Crear nueva cuenta"|3. Validar que los espacios no estén vacíos |
| |4. Validar que la cédula del cliente y el usuario no estén repetidos con otro usuario |
|5. Sale mensaje "Usuario creado correctamente"| |
|6. Hacer click en "Aceptar"| 7. Redirigir a pantalla administrar cliente |

## Excepciones
| Paso | Solución |
|-------------------------|--------------------------------|
|3.  Los datos son vacíos| 3.1. Mensaje en pantalla "Todos los campos deben estar llenos" |
| | 3.2 Volver a la pantalla "Registrar cliente" |
|4. Usuario y/o contraseña están repetidos con otro usuario | 4.1. Mensaje en pantalla "Usuario y/o contraseña ya existen" | 
| |4.2. Volver a la pantalla "Registrar cliente" |