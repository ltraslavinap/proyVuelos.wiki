## Identificación
| Campo | Información |
|-------------------------|--------------------------------|
| Autor | Laura Traslaviña |
| Nombre | Crear vuelo |
| Descripción | El administrador podrá añadir por medio de esta opción un vuelo habilitado para que los clientes puedan comprar un tiquete. En la información de los vuelos tendrá que especificar la ciudad de destino, fecha, hora y va a definir el costo de dicho tiquete|
| Datos entrada | ciudad, fecha, hora, costos |
| Datos salida | N/A |
| Actor | Administrador |
| Requerimiento base | RQ11 |
| Precondiciones | N/A|
| Postcondiciones | Regresar a la pantalla que lo invocó |
| Mockup | ![Crear vuelo](https://user-images.githubusercontent.com/90293510/138379229-a6f137cf-5efe-444d-8f16-d91652e27224.PNG) |

## Flujo
| Paso | Solución |
|-------------------------|--------------------------------|
|1. Ingresar la ciudad||
|2. Ingresar la fecha||
|3. Ingresar la hora||
|4. Ingresar el costo||
|5. Hacer click en "Añadir"| 6. Validar que los datos no estén vacíos|
||7. Validar que las fechas sean mayores a hoy|
||8. Persistir la información y devolver mensaje de confirmación|
||9. Mostrar mensaje en pantalla "Vuelo registrado"|

## Excepciones
| Paso | Solución |
|-------------------------|--------------------------------|
|6. Los datos son vacíos|6.1. No almacenar|
||6.2. Mostrar mensaje en pantalla "Ingrese todos los datos"|
||6.3. Volver a la pantalla "Crear vuelo"|
|7. La fecha es menor a hoy|7.1. No almacenar|
||7.2. Mostrar mensaje en pantalla "La fecha debe ser mayor a hoy"|
||7.3. Volver a la pantalla "Crear vuelo"|
