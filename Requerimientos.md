### LISTADO DE REQUERIMIENTOS 

***
|Ingeniero de RQ| Usuario Funcional | Revisado | Fecha |
|-|-|-|-|
|Juan José Pérez Franco|Juan José Pérez Franco||23/04/2026|
| Eileen Saray Cardenas Gil | Eileen Saray Cardenas Gil ||23/04/2026|
| Gilberto Alonso Castillo Cristancho | Gilberto Alonso Castillo Cristancho ||23/04/2026|
| Julian David Martinez Martinez | Julian David Martinez Martinez ||23/04/2026|
| Lady Carolina Duque Delgado | Lady Carolina Duque Delgado ||23/04/2026|

| Nro. | Descripción |
|-----|-|
|RF - 01| .|
|RF - 02| El sistema permitirá registrar nuevos doctores en la plataforma mediante un formulario que solicite los datos personales y profesionales necesarios, como nombre completo, número de cédula, especialidad y correo electrónico. Durante el proceso de registro, el sistema validará que la cédula ingresada no se encuentre previamente registrada en la base de datos, evitando duplicados, y verificará que el correo electrónico tenga un formato válido antes de permitir el guardado. En caso de que algún campo obligatorio esté vacío o los datos no superen las validaciones, el sistema mostrará mensajes de error descriptivos que orienten al usuario en la corrección de la información. Una vez que el registro sea exitoso, los datos del doctor quedarán almacenados en la base de datos y el nuevo registro aparecerá disponible en el listado general de doctores, permitiendo su posterior consulta y asignación a pacientes o consultas dentro del sistema.|
|RF - 03| El sistema debe permitir registrar fórmulas médicas asociadas a un paciente, ingresando datos obligatorios como nombre del paciente, número de identificación, medicamento, dosis y fecha de la fórmula. El sistema debe validar que la fecha no sea futura y almacenar la información en la base de datos para su posterior consulta.|
|RF - 04| El sistema permitirá registrar los medicamentos asociados al paciente en la plataforma, permitiendo colocar nombre, laboratorio, miligramos, dosis, fecha de vencimiento y cantidad de medicamento en la base de datos. Validar que el medicamento no exista en la base de datos y si existe mostrara un mensaje que dira que el medicamento ya esta registrado, poder listar los medicamentos y borrarlos o modificarlos llegado el caso si es necesario.|
|RF - 05| El sistema debe permitir al paciente iniciar sesión mediante usuario y contraseña, validando que las credenciales sean correctas en la base de datos; en caso de error, debe mostrar un mensaje indicando credenciales inválidas, y en caso exitoso, debe permitir el acceso a sus registros de medicamentos, historial y configuraciones..|
