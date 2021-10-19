## Identificación
| Campo | Información |
|-------------------------|--------------------------------|
| Autor | Laura Traslaviña |
| Nombre | Consultar compras |
| Descripción | El administrador tendrá acceso a una tabla en la que podrá visualizar la compra de boletos realizadas por todos los clientes hasta el momento. En la tabla se registrarán datos como: cédula del cliente que adquirió el tiquete, el número de tiquete, el consecutivo del vuelo y el valor total que tuvo que pagar. Podrá descargar el reporte de tiquetes comprados en un archivo PDF y podrá actualizar los datos de la tabla. |
| Datos entrada | N/A |
| Datos salida | cédula del cliente, número de tiquete, consecutivo del vuelo, valor total |
| Actor | Administrador |
| Requerimiento base | RQ10 |
| Precondiciones | Tener la lista de las compras registradas |
| Postcondiciones | Regresar a la pantalla que lo invocó|
| Mockup | ![Consulta compras](https://user-images.githubusercontent.com/90293510/137963739-4ea8fb06-b4ac-421a-b643-c625ca9bfaf3.PNG) |

## Flujo
| Paso | Solución |
|-------------------------|--------------------------------|
|1. Hacer click en "Actualizar"|2. Validar en la base de datos si hay compras nuevas|
| |3. Mostrar los nuevos datos a la tabla|
|4. Hacer click en "Descargar en PDF" |5. Descargar archivo con información del vuelo

## Excepciones
| Paso | Solución |
|-------------------------|--------------------------------|
|2. No hay compras nueva |2.1. No actualiza información en la tabla|
| |2.2. Seguir en pantalla "Consultar compras"|