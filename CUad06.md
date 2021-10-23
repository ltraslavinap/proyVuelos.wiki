## Identificación
| Campo | Información |
|-------------------------|--------------------------------|
| Autor | Laura Traslaviña |
| Nombre | Modificar vuelo |
| Descripción | El administrador podrá ingresar el número de vuelo a editar para poder cambiar la información como la ciudad, la fecha, la hora y el valor. Al guardar saldrá un mensaje de confirmación|
| Datos entrada | ciudad, fecha, hora, valor|
| Datos salida | N/A |
| Actor | Administrador |
| Requerimiento base | RQ12 |
| Precondiciones | Cargar la  información del vuelo creado|
| Postcondiciones | Regresar a la pantalla que lo invocó |
| Mockup | ![Modificar vuelo](https://user-images.githubusercontent.com/90293510/138385254-abe725c7-e35c-42f5-af5d-f68002ba8fd9.PNG) |

## Flujo
| Paso | Solución |
|-------------------------|--------------------------------|
|1. Ingresar el número de vuelo||
|2. Hacer click en "Siguiente" |3. Validar que los datos no estén vacíos|
||4. Verificar que el número de vuelo exista en la base de datos|
||5. Habilitar espacios de texto para modificar los datos|
|6. Ingresar el dato a modificar (puede ser uno o varios)||
|7. Hacer click en "Añadir"|8. Validar que al menos un dato haya sido ingresado|
||9. En caso de haber modificado la fecha validar que sean mayores a hoy|
||10. Persistir la información y devolver mensaje de confirmación|
||11. Mostrar en pantalla el mensaje de confirmación "Vuelo modificado|

## Excepciones
| Paso | Solución |
|-------------------------|--------------------------------|
|3. Los datos son vacíos|3.1. No realizar búsqueda|
||6.2. Mostrar mensaje en pantalla "Ingrese número de vuelo"|
||6.3. Volver a la pantalla "Modificar vuelo"|
|4. El número de vuelo no existe|4.1. No habilitar espacio de texto para editar el vuelo|
||4.2. Mostrar mensaje en pantalla "Número de vuelo no existe"|
||4.3. Volver a la pantalla "Modificar vuelo"|
|8. No fue ingresado ningún dato|8.1. No almacenar|
||8.2. Mostrar mensaje en pantalla "Ingrese al menos un dato para modificar"|
||8.3. Volver a la pantalla "Modificar vuelo"|
|9. La fecha es menor a hoy|9.1. No almacenar|
||9.2. Mostrar mensaje en pantalla "La fecha debe ser mayor a hoy"|
||9.3. Volver a la pantalla "Modificar vuelo"|