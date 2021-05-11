## Listado general de casos de uso.

Casos de Uso

| Código | Nombre Corte | Descripción | Prioridad |
| ------| ------| ------|------|
| CU01 | Registro de Usuarios | Permitir registrarse al usuario como cliente y solicitar los datos básicos (Nombre, Apellido, Correo). | Alta | 
| CU02 | Almacenamiento de Datos | Permitir almacenar los datos del cliente y generar mensaje de registro exitoso; En caso de error podrá reiniciar el proceso y mostrará mensaje de falta de datos obligatorios, entonces el sistema indicará los datos obligatorios que no se diligenciaron | Alta |
| CU03 | Despliegue de Menú | La aplicación debe desplegar un menú donde se visualice las actividades que puede ejecutar el cliente, e informar sobre los servicios que presta la serviteca, además debe tener la opción de solicitar cita. | Medio |
| CU04 | Calendario de Registro | La aplicación debe contar con un calendario que permita el registro de las horas para la próxima sesión. Se dan tres posibles casos para entregar un horario de atención: El cliente solicita una hora de atención por primera vez y es atendido de forma inmediata por el personal que recibió, luego se registra en la agenda una fecha y hora para la próxima sesión. El cliente solicita una hora por primera vez, pero no se puede atender de manera inmediata, el sistema verifica disponibilidad, de tener cupos, le asigna una fecha y hora. De no tener disponibilidad, busca un cupo de otro empleado y le asigna fecha y hora. El cliente está registrado y se le agenda una nueva sesión dando fecha y hora. | Alta |
| CU05 | Agenda Semanal | El sistema debe mostrar una agenda semanal. Se debe registrar en la agenda un cliente cada hora para ser atendido por un empleado. El sistema debe desplegar una tabla donde en las columnas se indique la fecha, y en las filas se indiquen la hora correspondiente a la atención, el cliente a atender y el empleado que atiende a dicho cliente, así también mostrar los bloques disponibles para asignar una nueva cita. | Media |
| CU06 |  | . |  |
