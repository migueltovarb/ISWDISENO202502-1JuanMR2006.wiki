Requerimientos Funcionales
Módulo 1: Autenticación y Control de Acceso
### RQF-001: Autenticación de Usuarios

### 1. El sistema debe permitir el inicio de sesión mediante usuario y contraseña
### 2. El sistema debe validar las credenciales contra la base de datos
### 3. El sistema debe identificar el rol del usuario (Administrador/Instructor/Estudiante)
### 4. El sistema debe redirigir al usuario al dashboard correspondiente según su rol
### 5. El sistema debe mostrar mensaje de error si las credenciales son incorrectas
### 6. El sistema debe bloquear temporalmente la cuenta después de 3 intentos fallidos

### RQF-002: Cierre de Sesión

### 1. El sistema debe permitir cerrar sesión desde cualquier pantalla
### 2. El sistema debe eliminar la sesión activa al cerrar
### 3. El sistema debe redirigir a la pantalla de inicio de sesión
### 4. El sistema debe impedir acceso mediante botón "atrás" después del cierre

### RQF-003: Control de Acceso Basado en Roles

### 1. El sistema debe implementar control de permisos según el rol del usuario
### 2. El sistema debe permitir a Administradores acceso total a todas las funcionalidades
### 3. El sistema debe permitir a Instructores solo subir/editar contenido de talleres asignados
### 4. El sistema debe permitir a Estudiantes solo ver contenidos de talleres inscritos
### 5. El sistema debe denegar acceso a funcionalidades no permitidas según el rol


## Módulo 2: Gestión de Usuarios
### RQF-004: Creación de Usuarios

### 1. El sistema debe permitir al administrador crear nuevos usuarios
### 2. El sistema debe solicitar: nombre, usuario, contraseña, correo, rol
### 3. El sistema debe validar que el usuario sea único en el sistema
### 4. El sistema debe validar que el correo sea único y tenga formato válido
### 5. El sistema debe permitir asignar rol: Instructor o Estudiante
### 6. El sistema debe generar un identificador único para cada usuario

### RQF-005: Edición de Usuarios

### 1. El sistema debe permitir al administrador modificar datos de usuarios existentes
### 2. El sistema debe permitir cambiar: nombre, correo, contraseña, estado
### 3. El sistema debe validar unicidad de usuario y correo al editar
### 4. El sistema debe mantener registro de modificaciones

### RQF-006: Eliminación de Usuarios

### 1. El sistema debe permitir al administrador desactivar usuarios
### 2. El sistema debe realizar eliminación lógica (marcar como inactivo)
### 3. El sistema debe permitir reactivar usuarios desactivados


## Módulo 3: Gestión de Talleres
### RQF-007: Creación de Talleres

### 1. El sistema debe permitir al administrador crear nuevos talleres
### 2. El sistema debe solicitar: nombre, duración, fecha inicio, fecha fin, cupo
### 3. El sistema debe validar que todos los campos sean obligatorios
### 4. El sistema debe validar que fecha fin sea posterior a fecha inicio
### 5. El sistema debe validar que el cupo sea número entero mayor a cero
### 6. El sistema debe generar identificador único para cada taller

### RQF-008: Edición de Talleres (Administrador)

### 1El sistema debe permitir al administrador editar cualquier taller
### 2El sistema debe permitir modificar: nombre, duración, fecha inicio, fecha fin, cupo
### 3El sistema debe aplicar las mismas validaciones de la creación
### 4El sistema debe mantener historial de cambios realizados

### RQF-009: Edición de Talleres (Instructor)

### 1El sistema debe permitir al instructor editar solo talleres asignados a él
### 2El sistema debe permitir modificar: nombre, duración, fecha inicio, fecha fin, cupo
### 3El sistema debe impedir reducir cupo por debajo del número actual de inscritos
### 4El sistema debe registrar quién y cuándo realizó la modificación

### RQF-010: Eliminación de Talleres

### 1El sistema debe permitir al administrador eliminar talleres
### 2El sistema debe solicitar confirmación antes de eliminar
### 3El sistema debe impedir eliminar talleres con inscripciones activas
### 4El sistema debe realizar eliminación lógica (marcar como inactivo)

### RQF-011: Consulta de Catálogo de Talleres

### 1El sistema debe mostrar a estudiantes lista de talleres activos
### 2El sistema debe mostrar: nombre, duración, fecha inicio, fecha fin, cupos disponibles
### 3El sistema debe permitir filtrar por nombre o fecha
### 4El sistema debe indicar si hay cupos disponibles
### 5El sistema debe ocultar talleres eliminados o inactivos

### RQF-012: Consulta de Talleres Asignados

### 1El sistema debe mostrar al instructor solo talleres donde está asignado
### El sistema debe mostrar: nombre, duración, fechas, cupo, inscritos actuales
### El sistema debe permitir filtrar por fecha o estado
### El sistema debe proporcionar acceso rápido a gestión de contenido


## Módulo 4: Gestión de Asignaciones
### RQF-013: Asignación de Instructores a Talleres

### El sistema debe permitir al administrador asignar instructores a talleres
### El sistema debe validar que el usuario tenga rol de Instructor
### El sistema debe permitir asignar uno o más instructores por taller
### El sistema debe permitir cambiar o reasignar instructores
### El sistema debe registrar fecha de asignación


## Módulo 5: Gestión de Inscripciones
### RQF-014: Inscripción a Talleres

### El sistema debe permitir a estudiantes inscribirse en talleres disponibles
### El sistema debe validar que haya cupo disponible
### El sistema debe impedir inscripción en talleres con fecha de inicio pasada
### El sistema debe reducir automáticamente el cupo disponible
### El sistema debe impedir inscripciones duplicadas del mismo estudiante
### El sistema debe registrar fecha de inscripción

### RQF-015: Cancelación de Inscripciones

### El sistema debe permitir a estudiantes cancelar inscripciones
### El sistema debe permitir cancelación solo si el taller no ha iniciado
### El sistema debe solicitar confirmación antes de cancelar
### El sistema debe liberar automáticamente el cupo

### RQF-016: Consulta de Talleres Inscritos

### El sistema debe mostrar al estudiante lista de talleres inscritos
### El sistema debe mostrar información básica, fechas e instructor
### El sistema debe permitir acceso directo al contenido del taller
### El sistema debe indicar estado del taller

### RQF-017: Consulta de Estudiantes Inscritos

### El sistema debe permitir al instructor ver estudiantes de sus talleres
### El sistema debe mostrar: nombre y correo de cada estudiante
### El sistema debe indicar cupo total, ocupado y disponible
### El sistema debe permitir exportar lista en formato CSV o PDF


## Módulo 6: Gestión de Contenido Multimedia
### RQF-018: Carga de Contenido Multimedia

### El sistema debe permitir a instructores subir archivos a talleres asignados
### El sistema debe aceptar formatos: PDF, DOC, DOCX, MP4, MP3, JPG, PNG
### El sistema debe validar tamaño máximo de 50MB por archivo
### El sistema debe mostrar progreso de carga
### El sistema debe permitir agregar título y descripción
### El sistema debe asociar el archivo al taller e instructor
### El sistema debe registrar fecha de carga

### RQF-019: Edición de Contenido Multimedia

### El sistema debe permitir a instructores editar contenido de sus talleres
### El sistema debe permitir cambiar título y descripción
### El sistema debe permitir reemplazar archivo existente
### El sistema debe restringir edición solo a contenido propio del instructor

### RQF-020: Eliminación de Contenido Multimedia

### El sistema debe permitir a instructores eliminar contenido de sus talleres
### El sistema debe solicitar confirmación antes de eliminar
### El sistema debe restringir eliminación solo a contenido propio del instructor
### El sistema debe eliminar el archivo del servidor