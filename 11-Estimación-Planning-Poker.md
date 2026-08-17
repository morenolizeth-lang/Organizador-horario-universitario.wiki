Se utilizó la técnica de Planning Poker para estimar la complejidad de cada historia de usuario mediante puntos de historia.

| ID | Historia de usuario | Point estimate | Justificación |
|---|---|---:|---|
| OHU-3 | Como estudiante, quiero registrarme con mi correo electrónico para crear una cuenta en la aplicación. | 8 | Requiere un formulario de registro, validación de datos, validación del correo y creación de la cuenta. |
| OHU-4 | Como estudiante, quiero iniciar sesión con mi correo y contraseña para acceder a mi horario y actividades. | 5 | Requiere un formulario de inicio de sesión, validación de credenciales y control del acceso del usuario. |
| OHU-7 | Como estudiante, quiero agregar una materia a mi horario indicando día, hora y salón para organizar mis clases de la semana. | 5 | Requiere un formulario y el registro de varios datos de la materia para incorporarla al horario. |
| OHU-10 | Como estudiante, quiero visualizar mi horario semanal en formato de tabla para tener una vista general de mis clases. | 5 | Requiere organizar las materias por días y horas y mostrarlas correctamente en una tabla semanal. |
| OHU-17 | Como estudiante, quiero crear una actividad académica para registrar mis responsabilidades. | 5 | Requiere un formulario para registrar los datos de una actividad y almacenarla para su posterior consulta. |
| OHU-5 | Como estudiante, quiero cerrar sesión para proteger el acceso a mi cuenta desde dispositivos compartidos. | 3 | Es una funcionalidad sencilla que permite finalizar la sesión activa del usuario. |
| OHU-6 | Como estudiante, quiero recuperar mi contraseña mediante un enlace enviado a mi correo para volver a acceder si la olvido. | 5 | Solicita la recuperación, genera un enlace y permite recuperar la contraseña. |
| OHU-8 | Como estudiante, quiero editar los datos de una materia ya agregada para corregir errores o cambios de horario. | 5 | Requiere localizar una materia, modificar sus datos y guardar los cambios. |
| OHU-9 | Como estudiante, quiero eliminar una materia de mi horario para mantener actualizado mi horario académico. | 3 | Consiste únicamente en seleccionar una materia y eliminarla del horario. |
| OHU-15 | Como estudiante, quiero seleccionar una actividad del calendario para consultar sus detalles. | 5 | Requiere seleccionar y mostrar información de una actividad. |
| OHU-16 | Como estudiante, quiero navegar entre diferentes fechas del calendario para consultar actividades académicas anteriores o próximas. | 3 | Se implementan controles sencillos para avanzar o retroceder entre fechas. |
| OHU-19 | Como estudiante, quiero editar una actividad registrada para corregir o actualizar su información. | 5 | Requiere seleccionar la actividad, modificarla y guardar la información. |
| OHU-11 | Como estudiante, quiero recibir una alerta si intento agregar dos materias que se cruzan en horario para evitar conflictos. | 5 | Compara los días y horarios de las materias y genera una alerta cuando existe un cruce. |
| OHU-14 | Como estudiante, quiero ver mi calendario en vista diaria para revisar las actividades de un día específico. | 5 | Filtra y organiza las actividades correspondientes a una fecha determinada. |
| OHU-44 | Como estudiante, quiero ver mi calendario en vista semanal para revisar mis actividades de la semana. | 3 | Requiere mostrar las actividades correspondientes a una semana y organizarlas por fecha. |
| OHU-45 | Como estudiante, quiero ver mi calendario en vista mensual para tener una visión general del mes. | 3 | Presenta las actividades agrupadas dentro de los días de un mes. |
| OHU-20 | Como estudiante, quiero marcar una actividad como completada para llevar un control de las actividades que ya realicé. | 3 | Consiste en cambiar el estado de una actividad de pendiente a completada. |