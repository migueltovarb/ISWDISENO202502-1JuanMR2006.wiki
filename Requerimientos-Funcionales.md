<h1 align="center">🧩 Requerimientos Funcionales</h1>

<table style="width:100%; border-collapse:collapse; font-family:Arial, sans-serif; color:#f5f5f5; background-color:#1e1e1e; border:1px solid #444;">
  <thead style="background-color:#2d2d2d; text-align:left;">
    <tr>
      <th style="padding:10px; border:1px solid #444;">Código</th>
      <th style="padding:10px; border:1px solid #444;">Requisito Funcional</th>
      <th style="padding:10px; border:1px solid #444;">Descripción</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-001</td>
      <td style="padding:10px; border:1px solid #444;">Registro de Usuarios</td>
      <td style="padding:10px; border:1px solid #444;">El sistema debe permitir registrar nuevos usuarios solicitando nombre, correo, contraseña y rol (Administrador/Instructor/Estudiante). El correo debe ser único y la contraseña debe tener mínimo 6 caracteres.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-002</td>
      <td style="padding:10px; border:1px solid #444;">Inicio de Sesión</td>
      <td style="padding:10px; border:1px solid #444;">El sistema debe validar usuario y contraseña, identificar el rol del usuario y bloquear la cuenta después de 3 intentos fallidos.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-003</td>
      <td style="padding:10px; border:1px solid #444;">Gestión de Usuarios (Administrador)</td>
      <td style="padding:10px; border:1px solid #444;">El administrador puede crear, editar y eliminar usuarios, así como visualizar la lista completa. No se permite eliminar usuarios con talleres activos.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-004</td>
      <td style="padding:10px; border:1px solid #444;">Crear Taller (Administrador)</td>
      <td style="padding:10px; border:1px solid #444;">El administrador puede registrar talleres indicando nombre, descripción, duración, fechas, cupo máximo, precio y modalidad. La fecha fin debe ser posterior a la fecha de inicio y el cupo mayor a cero.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-005</td>
      <td style="padding:10px; border:1px solid #444;">Editar Taller</td>
      <td style="padding:10px; border:1px solid #444;">El administrador puede editar cualquier taller; el instructor solo puede modificar la descripción. No se puede reducir el cupo si ya hay inscritos.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-006</td>
      <td style="padding:10px; border:1px solid #444;">Ver Talleres</td>
      <td style="padding:10px; border:1px solid #444;">Los estudiantes visualizan todos los talleres disponibles; los instructores solo los asignados. Se muestran datos como nombre, fechas, cupos y precio.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-007</td>
      <td style="padding:10px; border:1px solid #444;">Eliminar Taller (Administrador)</td>
      <td style="padding:10px; border:1px solid #444;">Solo se puede eliminar un taller sin inscripciones. La eliminación es lógica (marcar como inactivo).</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-008</td>
      <td style="padding:10px; border:1px solid #444;">Asignar Instructor a Taller</td>
      <td style="padding:10px; border:1px solid #444;">El administrador asigna uno o varios instructores por taller. Un instructor puede tener múltiples talleres.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-009</td>
      <td style="padding:10px; border:1px solid #444;">Inscribirse a Taller</td>
      <td style="padding:10px; border:1px solid #444;">El estudiante puede inscribirse si hay cupos disponibles. No puede hacerlo dos veces al mismo taller. El cupo se reduce automáticamente y, si el taller tiene costo, se crea un pago pendiente.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-010</td>
      <td style="padding:10px; border:1px solid #444;">Cancelar Inscripción</td>
      <td style="padding:10px; border:1px solid #444;">El estudiante puede cancelar su inscripción antes del inicio del taller. El cupo se libera y, si ya pagó, puede solicitar reembolso.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-011</td>
      <td style="padding:10px; border:1px solid #444;">Ver Inscripciones</td>
      <td style="padding:10px; border:1px solid #444;">El estudiante visualiza sus talleres inscritos; el instructor ve los estudiantes de sus talleres. Se muestra nombre, correo y fecha de inscripción.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-012</td>
      <td style="padding:10px; border:1px solid #444;">Registrar Pago</td>
      <td style="padding:10px; border:1px solid #444;">El sistema crea un registro de pago al inscribirse en talleres con costo, guardando monto, fecha y estado. Al confirmar el pago, la inscripción se activa.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-013</td>
      <td style="padding:10px; border:1px solid #444;">Ver Pagos (Administrador)</td>
      <td style="padding:10px; border:1px solid #444;">El administrador puede consultar todos los pagos, filtrarlos por taller o estudiante y ver totales, pendientes y completados.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-014</td>
      <td style="padding:10px; border:1px solid #444;">Subir Material (Instructor)</td>
      <td style="padding:10px; border:1px solid #444;">El instructor puede subir archivos (PDF, DOC, PPT, MP4, ZIP) a sus talleres, con límite de 50 MB. Debe añadir título y descripción.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-015</td>
      <td style="padding:10px; border:1px solid #444;">Ver Materiales</td>
      <td style="padding:10px; border:1px solid #444;">Los estudiantes inscritos pueden ver y descargar materiales. Los instructores ven los materiales de sus talleres. Se organizan por tipo.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-016</td>
      <td style="padding:10px; border:1px solid #444;">Eliminar Material (Instructor)</td>
      <td style="padding:10px; border:1px solid #444;">El instructor puede eliminar materiales de sus talleres, y los archivos se eliminan del servidor.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-017</td>
      <td style="padding:10px; border:1px solid #444;">Generar Certificado</td>
      <td style="padding:10px; border:1px solid #444;">El administrador genera certificados al finalizar el taller para estudiantes que lo completaron. Incluye nombre, taller, fecha, duración y código de verificación.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-018</td>
      <td style="padding:10px; border:1px solid #444;">Descargar Certificado</td>
      <td style="padding:10px; border:1px solid #444;">El estudiante puede descargar sus certificados en formato PDF desde la plataforma.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-019</td>
      <td style="padding:10px; border:1px solid #444;">Validar Certificado</td>
      <td style="padding:10px; border:1px solid #444;">Cualquier persona puede validar un certificado mediante código, mostrando nombre, taller, fecha y estado.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-020</td>
      <td style="padding:10px; border:1px solid #444;">Enviar Correos</td>
      <td style="padding:10px; border:1px solid #444;">El sistema envía correos automáticos en eventos como registro, inscripción, recordatorio de taller y disponibilidad de certificado.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-021</td>
      <td style="padding:10px; border:1px solid #444;">Dashboard (Administrador)</td>
      <td style="padding:10px; border:1px solid #444;">El sistema muestra estadísticas de usuarios, talleres activos, inscripciones e ingresos del mes.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-022</td>
      <td style="padding:10px; border:1px solid #444;">Reporte de Talleres</td>
      <td style="padding:10px; border:1px solid #444;">Genera un listado de talleres con inscritos, cupos e ingresos, con opción de filtrar por fecha y exportar en CSV.</td>
    </tr>
    <tr>
      <td style="padding:10px; border:1px solid #444;">RQF-023</td>
      <td style="padding:10px; border:1px solid #444;">Reporte de Inscripciones</td>
      <td style="padding:10px; border:1px solid #444;">Muestra inscripciones por período, cancelaciones y permite exportar los datos en formato CSV.</td>
    </tr>
  </tbody>
</table>
