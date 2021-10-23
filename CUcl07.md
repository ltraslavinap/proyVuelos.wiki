## Identificación
| Campo | Información |
|-------------------------|--------------------------------|
| Autor | Laura Traslaviña Pinto |
| Nombre | Reprogramar tiquetes |
| Descripción | El programa con el número de tiquete buscará el vuelo a reprogramar. Tendrá opción de modificar solamente la hora y la fecha. Si el tiquete se encuentra en estado cancelado no podrá reprogramar el tiquete. Se descargará un archivo PDF cuando se confirme la modificación de la información del vuelo|
| Datos entrada | Número de tiquete, hora, fecha |
| Datos salida | N/A |
| Actor | Cliente |
| Requerimiento base | RQ06 |
| Precondiciones | El tiquete tiene que estar registrado en la base de datos |
| Postcondiciones | N/A |
| Mockup | ![Reprogramar](https://user-images.githubusercontent.com/90293510/137820455-9468d2f1-1499-4060-91b9-33da06cacb4b.PNG) ![Confirmacion reprogramacion](https://user-images.githubusercontent.com/90293510/137820649-0df52bdb-1511-445a-b0ee-c4af1b757afe.PNG) |

## Flujo
| Paso | Solución |
|-------------------------|--------------------------------|
|1. Ingresar número de tiquete | |
|2. Hacer click en "Buscar" | 3. Validar que el espacio no esté vacío|
| |4. Buscar en la base de datos la información del tiquete
| |5. Verificar que el tiquete esté en estado activo|
| |6. Mostrar la información del tiquete (destino, fecha y hora de salida, estado) si existe en pantalla |
|7. Ingresar hora y fecha de salida nueva| |
|8. Hacer click en "Aceptar"|9. Validar que el espacio no esté vacío|
| |10. Actualizar y guardar la nueva información la base de datos|
| |11. Mostrar en pantalla de confirmación "Tiquete reprogramado"|
|12. Hacer click en "Aceptar"|13. Descargar archivo PDF con información del vuelo|


## Excepciones
| Paso | Solución |
|-------------------------|--------------------------------|
|3. Los datos son vacíos|3.1. Mostrar en pantalla "Ingrese número de tiquete"|
| |3.2. Redirigir a pantalla "Reprogramar tiquete"|
|4. El tiquete no existe en la base de datos|4.1. Mostrar en pantalla "El número de tiquete no existe"|
| |4.2. Redirigir a pantalla "Reprogramar tiquete"|
|5. El tiquete está en estado cancelado|5.1. Mostrar en pantalla "El tiquete se encuentra cancelado. No se puede reprogramar"|
| |5.2. Redirigir a pantalla "Reprogramar tiquete"|
|9. Los datos son vacíos|9.1. Mostrar en pantalla "Ingrese hora y fecha de salida"|
| |9.2. Redirigir a pantalla "Reprogramar tiquete"|