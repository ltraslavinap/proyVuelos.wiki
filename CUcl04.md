## Identificación
| Campo | Información |
|-------------------------|--------------------------------|
| Autor | Laura Traslaviña Pinto |
| Nombre | Editar perfil cliente |
| Descripción | El usuario cuando ingrese en esta sección va a tener habilitado para modificar los campos de nombre, apellido, teléfono, correo electrónico y contraseña. El número de cédula y el nombre de usuario no podrán ser modificados. Al terminar le dará click al botón "Guardar" para realizar las modificaciones de los campos que 
| Datos entrada | Nombre, apellido, cédula, teléfono, correo, usuario, contraseña |
| Datos salida | N/A |
| Actor | Cliente |
| Requerimiento base | RQ03 |
| Precondiciones | Tener un usuario creado |
| Postcondiciones | Regresar a la pantalla que lo invocó |
| Mockup | ![Registro](https://user-images.githubusercontent.com/90293510/135959764-57ce86cd-8fce-4edb-9ba2-53aeed4dca23.PNG) |

## Flujo
| Paso | Solución |
|-------------------------|--------------------------------|
|1. Ingresar al menos un dato que desee modificar (Nombre, apellido, cédula, teléfono, correo, usuario, contraseña)||
|2. Hacer click en "Guardar"| 3. Validar que los espacios no estén vacíos|
||4. Persistir la información y devolver mensaje de confirmación|
||5. Mostrar mensaje en pantalla "Datos guardados"|

## Excepciones
| Paso | Solución |
|-------------------------|--------------------------------|
|3. Ningún dato fue ingresado|3.1. No almaceno|
||3.2. Mostrar mensaje en pantalla "Datos vacíos"|
||3.3. Volver a la pantalla "Editar perfil cliente"|