## Identificación
| Campo | Información |
|-------------------------|--------------------------------|
| Autor | Laura Traslaviña Pinto |
| Nombre | Comprar tiquetes |
| Descripción | En esta pantalla el usuario podrá escoger de un listado de opciones la ciudad de destino, dependiendo de ello escogerá hora y fecha de salida y se valida disponibilidad de asiento en el vuelo. Se le mostrará el valor total a pagar y cuando el cliente confirme la compra se le generará un número de tiquete, se le descargará un archivo PDF con los datos del cliente y la información del vuelo.|
| Datos entrada | Ciudad de destino, hora, fecha,  |
| Datos salida | Número de tiquete  |
| Actor | Cliente |
| Requerimiento base | RQ06 |
| Precondiciones | Cargar listado de ciudades, disponibilidad de asientos |
| Postcondiciones | N/A |
| Mockup | ![Compra tiquetes](https://user-images.githubusercontent.com/90293510/137837543-8db3413e-1b1b-42ad-86dd-840f5b00dc19.PNG) ![Confirmacion compra](https://user-images.githubusercontent.com/90293510/137834486-ead999fe-2814-4301-83c2-ef75330f7ea8.PNG) |

## Flujo
| Paso | Solución |
|-------------------------|--------------------------------|
|1. Seleccionar destino del listado de ciudades disponibles|2. Cargar y mostrar horas y fechas disponibles|
|3. Seleccionar hora y fecha de salida disponible |4. Cargar y mostrar listado de sillas disponibles |
|5. Dar click en "Aceptar"|6. Validar que los datos no estén vacíos|
| |7. Persistir la información y mostrar mensaje de confirmación|
| |8. Mostrar mensaje de confirmación "Tiquete #12345 comprado"|
| |9. Generar archivo PDF con información del vuelo|

## Excepciones
| Paso | Solución |
|-------------------------|--------------------------------|
|6. Los datos no son vacíos|6.1. No almacenar información|
| |6.2. Mostrar mensaje en pantalla "Todos los campo deben estar llenos"|
| |6.3. Redirigir a la pantalla "Comprar tiquetes"|