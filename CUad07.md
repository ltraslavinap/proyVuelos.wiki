## Identificación
| Campo | Información |
|-------------------------|--------------------------------|
| Autor | Laura Traslaviña |
| Nombre | Eliminar vuelo |
| Descripción | El administrador eliminará el vuelo creado previamente con el número que se generó al momento de generarlo |
| Datos entrada | Número de vuelo |
| Datos salida | N/A |
| Actor | Administrador |
| Requerimiento base | RQ13 |
| Precondiciones | Haber creado un vuelo previamente |
| Postcondiciones | Regresar a la pantalla que lo invocó |
| Mockup | ![Eliminar vuelo](https://user-images.githubusercontent.com/90293510/138536373-945ac18f-71b6-470f-837a-6ce068ce6b55.PNG) |

## Flujo
| Paso | Solución |
|-------------------------|--------------------------------|
|1. Ingresar el número de vuelo||
|2. Hacer click en "Eliminar|3. Verificar que los datos no estén vacíos|
||4. Eliminar el vuelo en la base de datos|
||5. Mostrar mensaje de confirmación en pantalla|

## Excepciones
| Paso | Solución |
|-------------------------|--------------------------------|
|3. Los datos son vacíos|3.1. No se elimina ningún dato de la base de datos|
||3.2. Mensaje en pantalla "Datos vacíos"|
||3.3. Volver a la pantalla "Eliminar vuelo"|