## Identificación
| Campo | Información |
|-------------------------|--------------------------------|
| Autor | Laura Traslaviña |
| Nombre | Motivos cancelaciones |
| Descripción | Listado en una tabla con el registro de los motivos por los que los clientes cancelaron la compra junto con el número de cédula del usuario correspondiente para saber quién fue el que decidió anularlo y número de tiquete, podrá actualizar la información para que aparezcan los nuevos datos. El administrador podrá descargar un archivo PDF con esa información |
| Datos entrada | N/A |
| Datos salida | cédula, número de tiquete, motivo de cancelación|
| Actor | Administrador |
| Requerimiento base | RQ09|
| Precondiciones | Cargar los motivos de cancelaciones registrados por los clientes |
| Postcondiciones | Regresar a la pantalla que lo invocó |
| Mockup | ![Motivo cancelaciones](https://user-images.githubusercontent.com/90293510/138362791-26759911-8dde-454d-a651-f8500d52ddb3.PNG)|

## Flujo
| Paso | Solución |
|-------------------------|--------------------------------|
|1. Hacer click en "Actualizar"|2. Validar en la base de datos si hay cancelaciones nuevas|
| |3. Mostrar los nuevos datos a la tabla|
|4. Hacer click en "Descargar en PDF" |5. Descargar archivo con información de las cancelaciones|

## Excepciones
| Paso | Solución |
|-------------------------|--------------------------------|