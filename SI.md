<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
</head>
<body style="font-family:Arial, sans-serif; color:#f5f5f5; background:#1e1e1e;">

<h1>User Story Mapping - Sistema de Gestión de Talleres y Seminarios</h1>

<!-- ================= ACTIVIDADES ================= -->
<h2>1. User activities (Actividades de usuario)</h2>
<ul>
  <li>Gestión de cuentas y acceso</li>
  <li>Explorar y gestionar talleres</li>
  <li>Inscripciones y pagos</li>
  <li>Materiales y certificados</li>
  <li>Gestión administrativa</li>
</ul>

<!-- ================= TABLA PRINCIPAL ================= -->
<table style="width:100%; border-collapse:collapse; margin-top:20px; border:1px solid #444;">
  <thead>
    <tr style="background:#2b2b2b;">
      <th style="padding:8px; border:1px solid #444; width:18%;">User activity</th>
      <th style="padding:8px; border:1px solid #444; width:22%;">User tasks</th>
      <th style="padding:8px; border:1px solid #444;">User stories (Release 1)</th>
    </tr>
  </thead>
  <tbody>

    <!-- ====== 1. GESTIÓN DE CUENTAS Y ACCESO ====== -->
    <tr>
      <td rowspan="3" style="padding:8px; border:1px solid #444; vertical-align:top; background:#1f2933;">
        <strong>Gestión de cuentas y acceso</strong><br/>
        (usuarios crean cuenta e inician sesión)
      </td>

      <!-- Task: Registrarse -->
      <td style="padding:8px; border:1px solid #444; vertical-align:top; background:#111827;">
        <strong>Registrarse</strong><br/>
        Crear una cuenta en el sistema.
      </td>
      <td style="padding:8px; border:1px solid #444; vertical-align:top;">
        <ul>
          <li><strong>HU001</strong> — Registro de Usuario</li>
        </ul>
      </td>
    </tr>

    <tr>
      <!-- Task: Iniciar sesión -->
      <td style="padding:8px; border:1px solid #444; vertical-align:top; background:#111827;">
        <strong>Iniciar sesión</strong><br/>
        Acceder con correo y contraseña.
      </td>
      <td style="padding:8px; border:1px solid #444; vertical-align:top;">
        <ul>
          <li><strong>HU002</strong> — Iniciar Sesión</li>
        </ul>
      </td>
    </tr>

    <tr>
      <!-- Task: Recuperar contraseña -->
      <td style="padding:8px; border:1px solid #444; vertical-align:top; background:#111827;">
        <strong>Recuperar contraseña</strong><br/>
        Restablecer acceso si la olvida.
      </td>
      <td style="padding:8px; border:1px solid #444; vertical-align:top;">
        <ul>
          <li><strong>HU003</strong> — Recuperar Contraseña</li>
        </ul>
      </td>
    </tr>

    <!-- ====== 2. EXPLORAR Y GESTIONAR TALLERES ====== -->
    <tr>
      <td rowspan="3" style="padding:8px; border:1px solid #444; vertical-align:top; background:#1f2933;">
        <strong>Explorar y gestionar talleres</strong><br/>
        (ver catálogo y administración básica de talleres)
      </td>

      <!-- Task: Ver catálogo de talleres -->
      <td style="padding:8px; border:1px solid #444; vertical-align:top; background:#111827;">
        <strong>Ver catálogo de talleres</strong><br/>
        Explorar la oferta disponible.
      </td>
      <td style="padding:8px; border:1px solid #444; vertical-align:top;">
        <ul>
          <li><strong>HU004</strong> — Ver Catálogo de Talleres</li>
        </ul>
      </td>
    </tr>

    <tr>
      <!-- Task: Ver detalle del taller -->
      <td style="padding:8px; border:1px solid #444; vertical-align:top; background:#111827;">
        <strong>Ver detalle de un taller</strong><br/>
        Revisar información completa del taller.
      </td>
      <td style="padding:8px; border:1px solid #444; vertical-align:top;">
        <ul>
          <li><strong>HU005</strong> — Ver Detalle del Taller</li>
        </ul>
      </td>
    </tr>

    <tr>
      <!-- Task: Crear/editar/eliminar taller (Admin) -->
      <td style="padding:8px; border:1px solid #444; vertical-align:top; background:#111827;">
        <strong>Administrar talleres</strong><br/>
        Crear, editar y despublicar talleres.
      </td>
      <td style="padding:8px; border:1px solid #444; vertical-align:top;">
        <ul>
          <li><strong>HU012</strong> — Crear Taller (Administrador)</li>
          <li><strong>HU013</strong> — Editar Taller (Administrador)</li>
          <li><strong>HU014</strong> — Eliminar Taller (Administrador)</li>
          <li><strong>HU019</strong> — Marcar Taller como Finalizado</li>
        </ul>
      </td>
    </tr>

    <!-- ====== 3. INSCRIPCIONES Y PAGOS ====== -->
    <tr>
      <td rowspan="3" style="padding:8px; border:1px solid #444; vertical-align:top; background:#1f2933;">
        <strong>Inscripciones y pagos</strong><br/>
        (reservar cupo, pagar y gestionar estado)
      </td>

      <!-- Task: Inscribirse a un taller -->
      <td style="padding:8px; border:1px solid #444; vertical-align:top; background:#111827;">
        <strong>Inscribirse a un taller</strong><br/>
        Reservar un cupo.
      </td>
      <td style="padding:8px; border:1px solid #444; vertical-align:top;">
        <ul>
          <li><strong>HU006</strong> — Inscribirse a un Taller</li>
        </ul>
      </td>
    </tr>

    <tr>
      <!-- Task: Pagar inscripción -->
      <td style="padding:8px; border:1px solid #444; vertical-align:top; background:#111827;">
        <strong>Pagar inscripción</strong><br/>
        Confirmar el cupo pagando en línea.
      </td>
      <td style="padding:8px; border:1px solid #444; vertical-align:top;">
        <ul>
          <li><strong>HU007</strong> — Pagar Inscripción en Línea</li>
        </ul>
      </td>
    </tr>

    <tr>
      <!-- Task: Ver y gestionar estados de inscripción/pago -->
      <td style="padding:8px; border:1px solid #444; vertical-align:top; background:#111827;">
        <strong>Consultar y gestionar inscripciones</strong><br/>
        Ver estados y cancelaciones.
      </td>
      <td style="padding:8px; border:1px solid #444; vertical-align:top;">
        <ul>
          <li><strong>HU008</strong> — Ver Estado de Inscripción y Pago</li>
          <li><strong>HU017</strong> — Ver Inscritos y Estado de Pago (Instructor/Admin)</li>
          <li><strong>HU018</strong> — Cancelar Inscripción (Administrador)</li>
        </ul>
      </td>
    </tr>

    <!-- ====== 4. MATERIALES Y CERTIFICADOS ====== -->
    <tr>
      <td rowspan="3" style="padding:8px; border:1px solid #444; vertical-align:top; background:#1f2933;">
        <strong>Materiales y certificados</strong><br/>
        (antes y después del taller)
      </td>

      <!-- Task: Subir materiales (Instructor) -->
      <td style="padding:8px; border:1px solid #444; vertical-align:top; background:#111827;">
        <strong>Gestionar materiales del taller</strong><br/>
        Subir y administrar archivos.
      </td>
      <td style="padding:8px; border:1px solid #444; vertical-align:top;">
        <ul>
          <li><strong>HU016</strong> — Subir Materiales (Instructor)</li>
        </ul>
      </td>
    </tr>

    <tr>
      <!-- Task: Descargar materiales (Estudiante) -->
      <td style="padding:8px; border:1px solid #444; vertical-align:top; background:#111827;">
        <strong>Acceder a materiales</strong><br/>
        Descargar recursos del taller.
      </td>
      <td style="padding:8px; border:1px solid #444; vertical-align:top;">
        <ul>
          <li><strong>HU009</strong> — Acceder a Materiales del Taller</li>
        </ul>
      </td>
    </tr>

    <tr>
      <!-- Task: Certificados y verificación -->
      <td style="padding:8px; border:1px solid #444; vertical-align:top; background:#111827;">
        <strong>Gestionar certificados</strong><br/>
        Descargar y validar certificados.
      </td>
      <td style="padding:8px; border:1px solid #444; vertical-align:top;">
        <ul>
          <li><strong>HU010</strong> — Generar y Descargar Certificado</li>
          <li><strong>HU011</strong> — Verificar Certificado</li>
        </ul>
      </td>
    </tr>

    <!-- ====== 5. GESTIÓN ADMINISTRATIVA ====== -->
    <tr>
      <td rowspan="2" style="padding:8px; border:1px solid #444; vertical-align:top; background:#1f2933;">
        <strong>Gestión administrativa</strong><br/>
        (usuarios e instructores)
      </td>

      <!-- Task: Gestionar usuarios -->
      <td style="padding:8px; border:1px solid #444; vertical-align:top; background:#111827;">
        <strong>Gestionar usuarios</strong><br/>
        Mantener cuentas y roles.
      </td>
      <td style="padding:8px; border:1px solid #444; vertical-align:top;">
        <ul>
          <li><strong>HU020</strong> — Gestionar Usuarios (Administrador)</li>
        </ul>
      </td>
    </tr>

    <tr>
      <!-- Task: Asignar instructores -->
      <td style="padding:8px; border:1px solid #444; vertical-align:top; background:#111827;">
        <strong>Asignar instructores</strong><br/>
        Asociar instructores a talleres.
      </td>
      <td style="padding:8px; border:1px solid #444; vertical-align:top;">
        <ul>
          <li><strong>HU015</strong> — Asignar Instructor a Taller (Administrador)</li>
        </ul>
      </td>
    </tr>

  </tbody>
</table>

<!-- Nota opcional de releases -->
<h2 style="margin-top:30px;">Sugerencia de Releases</h2>
<ul>
  <li><strong>Release 1 (MVP):</strong> HU001–HU008, HU012, HU017  
      (registro, login, catálogo, detalle, inscripción, pago básico y creación de talleres).</li>
  <li><strong>Release 2:</strong> HU009–HU011, HU013–HU016, HU018–HU020  
      (materiales, certificados, administración más completa).</li>
</ul>

</body>
</html>