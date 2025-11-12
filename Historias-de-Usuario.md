<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Historias de Usuario - Sistema de Gestión de Talleres</title>
</head>
<body>

<h1>Historias de Usuario (HU)</h1>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU001 — Registro de Usuario</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite registrar un nuevo usuario ingresando nombre, correo electrónico, contraseña y rol. El sistema valida que el correo no exista previamente.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>El sistema debe validar que el correo sea único.</li>
          <li>La contraseña debe tener mínimo 6 caracteres.</li>
          <li>Debe seleccionar un rol: Administrador, Instructor o Estudiante.</li>
          <li>Si el registro es exitoso, se muestra un mensaje de confirmación.</li>
          <li>Si falla, se muestra el mensaje de error correspondiente.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica (en esta fase solo se desarrolla funcionalidad).</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU002 — Inicio de Sesión</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite a los usuarios iniciar sesión con su correo y contraseña previamente registrados.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>El sistema debe validar que las credenciales sean correctas.</li>
          <li>Debe bloquear el acceso tras 3 intentos fallidos.</li>
          <li>Si la autenticación es exitosa, redirige al dashboard según el rol.</li>
          <li>Si las credenciales no son válidas, muestra mensaje de error.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica (solo funcionalidad backend).</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU003 — Crear Usuario (Administrador)</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite al administrador crear nuevos usuarios en el sistema especificando nombre, correo, contraseña y rol.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Solo administradores pueden crear usuarios.</li>
          <li>Debe validar que el correo sea único.</li>
          <li>Permite asignar rol: Instructor o Estudiante.</li>
          <li>Muestra mensaje de confirmación tras la creación exitosa.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU004 — Listar Usuarios (Administrador)</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite al administrador visualizar una lista de todos los usuarios registrados en el sistema con opciones de filtrado.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Muestra: nombre, correo, rol y estado (activo/inactivo).</li>
          <li>La lista debe tener paginación (10 usuarios por página).</li>
          <li>Permite filtrar por rol.</li>
          <li>Permite buscar por nombre o correo.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU005 — Editar Usuario (Administrador)</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite al administrador modificar la información de usuarios existentes.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Permite cambiar: nombre, correo, rol y estado.</li>
          <li>Valida que el correo no esté en uso por otro usuario.</li>
          <li>Los cambios se guardan inmediatamente.</li>
          <li>Muestra mensaje de confirmación.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU006 — Eliminar Usuario (Administrador)</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite al administrador desactivar usuarios del sistema.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>No se puede eliminar usuarios con inscripciones activas.</li>
          <li>La eliminación es lógica (se marca como inactivo).</li>
          <li>Debe solicitar confirmación antes de eliminar.</li>
          <li>Muestra mensaje de confirmación.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU007 — Crear Taller (Administrador)</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite al administrador crear nuevos talleres especificando nombre, descripción, duración, fechas, cupo, precio y modalidad.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Todos los campos deben estar completos.</li>
          <li>La fecha fin debe ser posterior a fecha inicio.</li>
          <li>El cupo debe ser mayor a 0.</li>
          <li>El precio debe ser mayor o igual a 0.</li>
          <li>Muestra mensaje de confirmación tras la creación.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU008 — Listar Talleres</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite visualizar la lista de talleres disponibles con información relevante y opciones de filtrado.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Muestra: nombre, descripción, fechas, cupo disponible, precio y modalidad.</li>
          <li>Solo se muestran talleres activos.</li>
          <li>Permite filtrar por modalidad (presencial/virtual).</li>
          <li>Permite buscar por nombre.</li>
          <li>Los estudiantes ven todos los talleres, los instructores solo los asignados.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU009 — Ver Detalle de Taller</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite visualizar información completa de un taller específico.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Muestra toda la información del taller.</li>
          <li>Muestra el nombre del instructor asignado.</li>
          <li>Si el usuario está inscrito, muestra los materiales disponibles.</li>
          <li>Indica si hay cupos disponibles.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU010 — Editar Taller (Administrador)</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite al administrador modificar la información de talleres existentes.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Permite cambiar cualquier campo del taller.</li>
          <li>La fecha fin debe seguir siendo posterior a fecha inicio.</li>
          <li>No se puede reducir el cupo si hay estudiantes inscritos.</li>
          <li>Muestra mensaje de confirmación.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU011 — Editar Taller (Instructor)</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite al instructor modificar la descripción de talleres asignados a él.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Solo puede editar talleres asignados.</li>
          <li>Solo puede cambiar la descripción.</li>
          <li>No puede cambiar: nombre, fechas, cupo ni precio.</li>
          <li>Muestra mensaje de confirmación.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU012 — Eliminar Taller (Administrador)</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite al administrador eliminar talleres del sistema.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>No se puede eliminar talleres con inscripciones activas.</li>
          <li>La eliminación es lógica (se marca como inactivo).</li>
          <li>Debe solicitar confirmación antes de eliminar.</li>
          <li>El taller eliminado no aparece en listas públicas.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU013 — Asignar Instructor a Taller (Administrador)</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite al administrador asignar instructores a talleres para que puedan gestionarlos.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Solo se pueden asignar usuarios con rol de Instructor.</li>
          <li>Un taller puede tener varios instructores.</li>
          <li>No se puede asignar el mismo instructor dos veces al mismo taller.</li>
          <li>Muestra mensaje de confirmación.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU014 — Inscribirse a Taller (Estudiante)</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite a los estudiantes inscribirse en talleres disponibles.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Debe haber cupo disponible.</li>
          <li>El taller no debe haber iniciado.</li>
          <li>No permite inscripciones duplicadas.</li>
          <li>El cupo disponible se reduce automáticamente.</li>
          <li>Si el taller tiene costo, crea registro de pago pendiente.</li>
          <li>Si es gratuito, confirma inscripción inmediatamente.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU015 — Ver Mis Inscripciones (Estudiante)</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite a los estudiantes visualizar la lista de talleres en los que están inscritos.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Muestra: nombre del taller, fechas, instructor, estado de pago.</li>
          <li>Permite acceder directamente a los materiales del taller.</li>
          <li>Indica si el pago está pendiente o completado.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU016 — Cancelar Inscripción (Estudiante)</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite a los estudiantes cancelar su inscripción a un taller.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Solo se puede cancelar antes de que inicie el taller.</li>
          <li>El cupo se libera automáticamente.</li>
          <li>Si ya pagó, puede solicitar reembolso.</li>
          <li>Muestra mensaje de confirmación.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU017 — Ver Estudiantes Inscritos (Instructor)</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite a los instructores visualizar la lista de estudiantes inscritos en sus talleres.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Muestra: nombre, correo, fecha de inscripción.</li>
          <li>Muestra resumen: cupo total, ocupado y disponible.</li>
          <li>Permite exportar la lista en formato CSV.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU018 — Registrar Pago</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite al sistema registrar pagos al inscribirse en talleres de costo.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Al inscribirse en taller con costo, crea registro de pago pendiente.</li>
          <li>Guarda: monto, fecha, estado (pendiente).</li>
          <li>Al confirmar pago, activa la inscripción.</li>
          <li>Muestra mensaje de confirmación.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica (solo backend).</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU019 — Ver Pagos (Administrador)</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite al administrador visualizar y gestionar todos los pagos realizados en el sistema.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Muestra: estudiante, taller, monto, fecha, estado.</li>
          <li>Permite filtrar por taller y estado (pendiente/completado).</li>
          <li>Muestra el total de ingresos.</li>
          <li>La lista tiene paginación.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU020 — Subir Material (Instructor)</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite a los instructores subir materiales de apoyo a sus talleres asignados.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Formatos permitidos: PDF, DOC, DOCX, PPT, MP4, ZIP.</li>
          <li>Tamaño máximo: 50MB.</li>
          <li>Debe agregar título y descripción.</li>
          <li>Debe seleccionar tipo: previo, durante o complementario.</li>
          <li>Muestra mensaje de confirmación.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica (desarrollo funcional).</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU021 — Ver Materiales (Estudiante)</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite a los estudiantes visualizar y descargar materiales de talleres en los que están inscritos.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Solo ve materiales de talleres donde está inscrito.</li>
          <li>Los materiales se organizan por tipo.</li>
          <li>Permite descargar cualquier archivo.</li>
          <li>No puede acceder a materiales de otros talleres.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica (interfaz en desarrollo posterior).</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU022 — Eliminar Material (Instructor)</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite a los instructores eliminar materiales de sus talleres.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Solo puede eliminar materiales de sus talleres.</li>
          <li>Al eliminar, el archivo se borra del servidor.</li>
          <li>Debe solicitar confirmación antes de eliminar.</li>
          <li>Muestra mensaje de confirmación.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Wireframe</td>
      <td>No aplica.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Autor</td>
      <td>Juan José Montezuma Rosero</td>
    </tr>
  </table>
</div>

<div style="border:1px solid #444; margin-bottom:20px; padding:10px;">
  <h3>HU023 — Generar Certificado (Administrador)</h3>
  <table style="width:100%; border-collapse:collapse;">
    <tr>
      <td style="width:20%; font-weight:bold;">Descripción</td>
      <td>Permite al administrador generar certificados para estudiantes que completaron un taller.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Criterios de Aceptación</td>
      <td>
        <ul>
          <li>Solo se genera para estudiantes con inscripción completada.</li>
          <li>Incluye: nombre estudiante, nombre taller, fecha