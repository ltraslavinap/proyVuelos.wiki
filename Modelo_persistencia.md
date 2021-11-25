El proyecto va a requerir una base de datos de tipo relacional en donde se guardarán datos como la información personal del cliente, los datos de los vuelos, los datos de los tiquetes generados, el listado de ciudades y el motivo de las cancelaciones.

Se usará SQL Manager para la creación de las siguientes tablas:

usuarios:
* REFER
* NOMBRE
* APELLIDO
* CEDULA
* TELEFONO
* CORREO
* CLAVE
* PERFIL
* ESTADO
* FECREG (fecha de registro)

tiquetes
* REFER
* REFE1
* FILA
* PUESTO
* REFE2
* FECREG (fecha de registro)

vuelos
* REFER
* NUMERO
* FECHA
* HORA
* REFE1
* REFE2
* ESTADO

ciudades
* REFER
* NOMBRE

cancelaciones
* REFE
* REFE1
* MOTIVO
* FECREG (fecha de registro)
