## Identificación
| Campo | Información |
|-------------------------|--------------------------------|
| Autor | Laura Traslaviña Pinto |
| Nombre | Cancelar tiquetes |
| Descripción | El usuario digitará el número de tiquete para cargar la información de la compra y seleccionará el motivo de la cancelación. Se le recordará el cobro del 15% sobre el valor total del tiquete antes de confirmar. Al aceptar se mostrará un mensaje "Tiquete cancelado". |
| Datos entrada | Número de tiquete, motivo cancelación |
| Datos salida | N/A |
| Actor | Cliente  |
| Requerimiento base | RQ05 |
| Precondiciones | Haber registrado una compra |
| Postcondiciones | Regresa a la pantalla que lo invocó |
| Mockup | ![Cancelación](https://user-images.githubusercontent.com/90293510/136878996-a667db21-38f0-495f-870a-101ade5ebcf4.PNG) ![Pregunta cancelación](https://user-images.githubusercontent.com/90293510/136869109-c236160f-344c-4215-bc9a-ba1dcab6d6e7.PNG) ![Cancelación correctamente](https://user-images.githubusercontent.com/90293510/136869122-a4afbc12-9e2c-471b-8a0e-e68f3574118d.PNG) |

## Flujo
| Paso | Solución |
|-------------------------|--------------------------------|
|1. Ingresar número de tiquete| |
|2. Hacer click en "Siguiente" | 3. Validar que los espacios no estén vacíos |
| |4. Validar que el número de tiquete exista |
| |5. Mostrar información del tiquete |
|6. Seleccionar motivo de cancelación |7. Persistir la información |
|8. Hacer click en "Aceptar"| |
|9. Hacer click en "Sí"| 10. Mostrar mensaje de éxito|

## Excepciones
| Paso | Solución |
|-------------------------|--------------------------------|
|3. Los datos son vacíos |3.1. No almaceno|
| |3.2. Mostrar mensaje en pantalla "Ingrese número de tiquete"|
| |3.3. Volver a la pantalla "Cancelar tiquetes"|
|4. El número de tiquete no existe |4.1. Validar registros de compras |
| | 4.2. Mostrar mensaje "Número de tiquete no encontrado"|
| | 4.3. Volver a la pantalla "Cancelar tiquetes"|
|5. No selecciona motivo de cancelación|5.1. No almaceno|
| |5.2. Mostrar mensaje "Seleccione motivo de cancelación"|
| |5.3. Volver a la pantalla "Cancelar tiquetes"|