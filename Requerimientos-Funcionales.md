# REQUERIMIENTOS FUNCIONALES (RQF)
## MÓDULO 1: AUTENTICACIÓN Y USUARIOS
### 001: Registro de Usuarios

El sistema debe permitir registrar nuevos usuarios
Debe solicitar: nombre, correo, contraseña y rol (Administrador/Instructor/Estudiante)
El correo debe ser único
La contraseña debe tener mínimo 6 caracteres

### RQF-002: Inicio de Sesión

El sistema debe validar usuario y contraseña
Debe identificar el rol del usuario
Debe bloquear cuenta después de 3 intentos fallidos

### RQF-003: Gestión de Usuarios (Administrador)

El administrador debe poder crear, editar y eliminar usuarios
El administrador debe poder ver lista de todos los usuarios
No se puede eliminar un usuario con talleres activos


## MÓDULO 2: GESTIÓN DE TALLERES
### RQF-004: Crear Taller (Administrador)

Debe solicitar: nombre, descripción, duración, fecha inicio, fecha fin, cupo máximo, precio, modalidad (presencial/virtual)
La fecha fin debe ser posterior a fecha inicio
El cupo debe ser mayor a 0

### RQF-005: Editar Taller

El administrador puede editar cualquier taller
El instructor solo puede editar descripción del taller asignado
No se puede reducir el cupo si ya hay inscritos

### RQF-006: Ver Talleres

Los estudiantes ven todos los talleres disponibles
Los instructores ven solo sus talleres asignados
Debe mostrar: nombre, fechas, cupos disponibles, precio

### RQF-007: Eliminar Taller (Administrador)

Solo se puede eliminar si no tiene inscripciones
Se realiza eliminación lógica (marcar como inactivo)


## MÓDULO 3: ASIGNACIONES
### RQF-008: Asignar Instructor a Taller (Administrador)

El administrador asigna instructores a talleres
Un taller puede tener uno o más instructores
Un instructor puede tener varios talleres


## MÓDULO 4: INSCRIPCIONES
### RQF-009: Inscribirse a Taller (Estudiante)

El estudiante puede inscribirse si hay cupo disponible
No puede inscribirse dos veces al mismo taller
El cupo disponible se reduce automáticamente
Si el taller tiene costo, se crea un registro de pago pendiente

### RQF-010: Cancelar Inscripción (Estudiante)

Solo se puede cancelar antes de que inicie el taller
El cupo se libera automáticamente
Si ya pagó, se puede solicitar reembolso

### RQF-011: Ver Inscripciones

El estudiante ve sus talleres inscritos
El instructor ve los estudiantes de sus talleres
Debe mostrar: nombre, correo, fecha de inscripción


## MÓDULO 5: PAGOS
### RQF-012: Registrar Pago

El sistema crea un registro de pago al inscribirse en taller de costo
Debe guardar: monto, fecha, estado (pendiente/completado)
Al confirmar pago, se activa la inscripción

### RQF-013: Ver Pagos (Administrador)

El administrador ve todos los pagos del sistema
Puede filtrar por taller o estudiante
Puede ver: monto total, pagos pendientes y completados


## MÓDULO 6: MATERIALES
### RQF-014: Subir Material (Instructor)

El instructor sube archivos a sus talleres asignados
Formatos permitidos: PDF, DOC, DOCX, PPT, MP4, ZIP
Tamaño máximo: 50MB
Debe agregar título y descripción

### RQF-015: Ver Materiales

Los estudiantes inscritos pueden ver y descargar materiales
Los instructores ven materiales de sus talleres
Se organiza por tipo: material previo, durante el taller, complementario

### RQF-016: Eliminar Material (Instructor)

El instructor puede eliminar materiales de sus talleres
El archivo se elimina del servidor


## MÓDULO 7: CERTIFICADOS
### RQF-017: Generar Certificado (Administrador)

El administrador genera certificados cuando finaliza el taller
Solo para estudiantes que completaron el taller
Debe incluir: nombre estudiante, nombre taller, fecha, duración
Se genera un código único de verificación

### RQF-018: Descargar Certificado (Estudiante)

El estudiante puede descargar sus certificados en PDF
Ve lista de certificados disponibles

### RQF-019: Validar Certificado (Público)

Cualquier persona puede validar un certificado con el código
Muestra: nombre estudiante, taller, fecha, estado (válido/inválido)


## MÓDULO 8: NOTIFICACIONES
### RQF-020: Enviar Correos

Enviar correo al registrarse
Enviar correo al inscribirse a un taller
Enviar recordatorio 24 horas antes del taller
Notificar cuando esté disponible el certificado


## MÓDULO 9: REPORTES
### RQF-021: Dashboard (Administrador)

Mostrar total de usuarios, talleres activos, inscripciones del mes
Mostrar talleres próximos a iniciar
Mostrar ingresos del mes

### RQF-022: Reporte de Talleres (Administrador)

Lista de talleres con: nombre, inscritos, cupo, ingresos
Permite filtrar por fecha
Se puede exportar en CSV

### RQF-023: Reporte de Inscripciones (Administrador)

Total de inscripciones por período
Inscripciones canceladas
Se puede exportar en CSV