## Identificación
| Campo | Información |
|-------------------------|--------------------------------|
| Autor | Laura Traslaviña |
| Nombre | Iniciar sesión cliente |
| Descripción | El cliente podrá ingresar con un usuario y una contraseña si ya se ha registrado en la plataforma previamente. El usuario ingresará en los respectivos campos el usuario y contraseña que haya creado y se verificará si están correctos al darle click en el botón "Iniciar Sesión". Si la información ingresada es correcta lo redirigirá a la pantalla de administrar cliente si no se le mostrará un mensaje diciendo "Usuario o contraseña incorrectos. Verifique nuevamente" |
| Datos entrada | Usuario del cliente, contraseña |
| Datos salida | N/A |
| Actor | Cliente |
| Requerimiento base | RQ00 |
| Precondiciones | Estar registrado en la base de datos de la aerolínea |
| Postcondiciones | Regresa a la pantalla que lo invocó |
| Mockup | ![Iniciar Sesión](https://user-images.githubusercontent.com/90293510/135953934-ca100ab1-3f11-4609-886a-3abb23c221b9.PNG) |

## Flujo
| Paso | Solución |
|-------------------------|--------------------------------|
|1. Ingresar usuario y contraseña |  |
|2. Hacer click en "Iniciar sesión" | 3. Validar que los espacios no estén vacíos |
|  |4. Validar que el cliente haya estado registrado previamente |
|  |5. Redirigir a pantalla administrar cliente |

## Excepciones
| Paso | Solución |
|-------------------------|--------------------------------|
| 3. Los datos son vacíos | 3.1. Mensaje en pantalla "Ingrese usuario y contraseña" |
| | 3.2. Volver a la pantalla iniciar sesión cliente|
| 4. El cliente no está registrado | 4.1. Mensaje en pantalla "Usuario no existe"
| | 4.2. Volver a la pantalla iniciar sesión cliente|