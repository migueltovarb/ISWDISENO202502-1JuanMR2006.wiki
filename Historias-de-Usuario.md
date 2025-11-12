<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
</head>
<body>

<h3>HU001 — Registro de Usuario</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite registrar un nuevo usuario ingresando su nombre, correo electrónico y contraseña. El sistema debe validar que el correo no exista previamente.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>El sistema debe validar que el correo sea único.</li>
      <li>La contraseña debe tener mínimo 6 caracteres.</li>
      <li>Si el registro es exitoso, se muestra un mensaje de confirmación.</li>
      <li>Si falla, se muestra el mensaje de error correspondiente.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica (en esta fase solo se desarrolla funcionalidad).</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU002 — Inicio de Sesión</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite a los usuarios iniciar sesión con su correo y contraseña previamente registrados.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>El sistema debe validar que las credenciales sean correctas.</li>
      <li>Debe bloquear el acceso tras 3 intentos fallidos.</li>
      <li>Si la autenticación es exitosa, redirige al feed principal.</li>
      <li>Si las credenciales no son válidas, muestra mensaje de error.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica (solo funcionalidad backend).</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU003 — Recuperación de Contraseña</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite recuperar el acceso a la cuenta mediante un enlace enviado al correo electrónico registrado.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe validar que el correo esté registrado.</li>
      <li>Envía un enlace de restablecimiento válido por tiempo limitado.</li>
      <li>Permite cambiar la contraseña de forma segura.</li>
      <li>Notifica al usuario una vez completado el cambio.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica.</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU004 — Creación de Perfil Profesional</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite al usuario crear su perfil profesional incluyendo datos personales, experiencia, educación, habilidades y foto de perfil.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe permitir cargar foto de perfil y banner.</li>
      <li>Los campos obligatorios deben validarse correctamente.</li>
      <li>Se guarda la información en la base de datos.</li>
      <li>Confirma la creación del perfil con mensaje de éxito.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica (solo lógica de guardado de datos).</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU005 — Edición de Perfil</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite a los usuarios editar la información existente de su perfil profesional.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe permitir modificar cualquier campo del perfil.</li>
      <li>Los cambios se guardan automáticamente al confirmar.</li>
      <li>Si no hay conexión, se debe mostrar un mensaje de error.</li>
      <li>Debe actualizar el perfil en tiempo real en la base de datos.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica.</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU006 — Eliminación de Cuenta</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite al usuario eliminar permanentemente su cuenta y los datos asociados.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe solicitar confirmación antes de eliminar la cuenta.</li>
      <li>El proceso debe eliminar toda la información del usuario.</li>
      <li>El sistema debe enviar correo de confirmación de eliminación.</li>
      <li>No debe permitir recuperar la cuenta eliminada.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica.</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

</body>
</html>
<h3>HU007 — Envío de Solicitud de Conexión</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite a los usuarios enviar solicitudes de conexión a otros profesionales registrados en la plataforma.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>El sistema debe validar que no exista una solicitud pendiente o conexión previa.</li>
      <li>Debe mostrar mensaje de confirmación al enviar la solicitud.</li>
      <li>El destinatario debe recibir una notificación de la solicitud.</li>
      <li>Si ocurre un error, se muestra el mensaje correspondiente.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica (solo funcionalidad de backend).</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU008 — Aceptar o Rechazar Conexión</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite a los usuarios aceptar o rechazar solicitudes de conexión recibidas.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe listar las solicitudes pendientes.</li>
      <li>Permite aceptar o rechazar cada solicitud individualmente.</li>
      <li>Si se acepta, ambos usuarios pasan a estar conectados.</li>
      <li>Si se rechaza, la solicitud se elimina del sistema.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica.</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU009 — Creación de Publicación</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite a los usuarios crear publicaciones con texto, imágenes, videos o documentos para compartir con su red de contactos.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe permitir subir texto y archivos multimedia.</li>
      <li>Debe validar el tamaño y formato de los archivos.</li>
      <li>Al publicar, se muestra en el feed del usuario y sus conexiones.</li>
      <li>Debe notificar a los contactos según la configuración del usuario.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica (solo desarrollo funcional).</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU010 — Interacción con Publicaciones</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite que los usuarios den “me gusta” o comenten en publicaciones de su red profesional.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe permitir agregar o retirar un “me gusta”.</li>
      <li>Debe permitir publicar, editar o eliminar comentarios.</li>
      <li>El sistema actualiza el contador de interacciones en tiempo real.</li>
      <li>El autor de la publicación recibe una notificación por cada interacción.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica.</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU011 — Visualización del Feed de Noticias</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite a los usuarios visualizar un feed actualizado con las publicaciones de sus conexiones y actividades recientes.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe mostrar publicaciones ordenadas por fecha o relevancia.</li>
      <li>El sistema debe actualizar el feed en tiempo real.</li>
      <li>Debe permitir filtrar publicaciones por tipo o usuario.</li>
      <li>Debe incluir opciones para interactuar directamente desde el feed.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica (interfaz en desarrollo posterior).</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU012 — Búsqueda de Perfiles</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite buscar perfiles de usuarios por nombre, ubicación, industria o nivel de experiencia.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe mostrar resultados relevantes según los filtros aplicados.</li>
      <li>El sistema debe manejar búsquedas parciales y exactas.</li>
      <li>Debe incluir botón para enviar solicitud de conexión directamente desde los resultados.</li>
      <li>Debe mostrar mensaje si no se encuentran coincidencias.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica (solo funcionalidad del motor de búsqueda).</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU013 — Búsqueda de Ofertas de Empleo</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite buscar ofertas de empleo disponibles por palabra clave, ubicación o empresa.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe mostrar las ofertas de empleo activas.</li>
      <li>Permite aplicar filtros por área, experiencia y tipo de contrato.</li>
      <li>Debe redirigir al detalle de la oferta seleccionada.</li>
      <li>Debe mostrar mensaje cuando no haya resultados disponibles.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica.</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>
<h3>HU014 — Publicación de Ofertas de Empleo</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite a las empresas registrar nuevas ofertas de empleo especificando cargo, descripción, requisitos y ubicación.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe validar que todos los campos obligatorios estén completos.</li>
      <li>Debe permitir cargar una imagen o logotipo de la empresa.</li>
      <li>La oferta publicada debe ser visible en la sección de empleos.</li>
      <li>Debe mostrar mensaje de confirmación tras la publicación.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica.</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU015 — Postulación a Oferta de Empleo</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite a los usuarios postularse a ofertas de empleo registradas en la plataforma.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>El sistema debe validar que el usuario no haya postulado previamente a la misma oferta.</li>
      <li>Debe permitir adjuntar hoja de vida o carta de presentación.</li>
      <li>Debe notificar a la empresa sobre la nueva postulación.</li>
      <li>Debe mostrar mensaje de confirmación de postulación exitosa.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica (solo backend).</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU016 — Gestión de Postulaciones</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite a las empresas visualizar y gestionar las postulaciones recibidas en sus ofertas publicadas.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe mostrar la lista de postulantes por oferta.</li>
      <li>Debe permitir marcar postulaciones como “revisadas” o “en proceso”.</li>
      <li>Debe poder descargar hojas de vida adjuntas.</li>
      <li>Debe enviar notificación al postulante sobre cambios de estado.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica.</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU017 — Sistema de Mensajería</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite a los usuarios enviar y recibir mensajes directos con otros profesionales de su red de contactos.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe mostrar lista de conversaciones activas.</li>
      <li>Debe permitir enviar texto e imágenes.</li>
      <li>Los mensajes deben guardarse con fecha y hora.</li>
      <li>Debe notificar al receptor en tiempo real.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica (interfaz no incluida en esta fase).</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU018 — Notificaciones en Tiempo Real</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite a los usuarios recibir notificaciones en tiempo real sobre eventos relevantes (mensajes, conexiones, postulaciones, etc.).</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe mostrar las notificaciones sin necesidad de recargar la página.</li>
      <li>Debe permitir marcar notificaciones como leídas.</li>
      <li>Debe registrar las notificaciones en la base de datos.</li>
      <li>Debe ofrecer acceso directo al evento desde la notificación.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica (solo lógica funcional).</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU019 — Configuración de Privacidad</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite a los usuarios definir quién puede ver su perfil, publicaciones o enviarle mensajes.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe permitir cambiar visibilidad del perfil entre público, conexiones o privado.</li>
      <li>Debe guardar la configuración seleccionada en la base de datos.</li>
      <li>Debe aplicar los cambios inmediatamente en todo el sistema.</li>
      <li>Debe mostrar mensaje de confirmación tras guardar cambios.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica (solo backend y configuración).</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU020 — Edición de Perfil</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite al usuario modificar la información de su perfil profesional, incluyendo experiencia, educación y habilidades.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe validar campos obligatorios antes de guardar.</li>
      <li>Debe actualizar la información en tiempo real.</li>
      <li>Debe permitir subir nueva foto de perfil y banner.</li>
      <li>Debe mostrar mensaje de éxito al guardar los cambios.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica (fase de backend).</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU021 — Eliminación de Cuenta</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite al usuario eliminar su cuenta y todos los datos asociados de manera definitiva del sistema.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe solicitar confirmación antes de proceder.</li>
      <li>Debe eliminar publicaciones, mensajes y conexiones relacionadas.</li>
      <li>Debe invalidar las credenciales inmediatamente.</li>
      <li>Debe mostrar mensaje confirmando la eliminación exitosa.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica.</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU022 — Recuperación de Contraseña</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite a los usuarios recuperar el acceso a su cuenta mediante correo electrónico en caso de olvidar la contraseña.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe validar que el correo exista en el sistema.</li>
      <li>Debe enviar enlace de recuperación válido por 24 horas.</li>
      <li>Debe permitir definir una nueva contraseña segura.</li>
      <li>Debe mostrar mensaje de éxito tras el cambio de contraseña.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica (solo funcionalidad de backend).</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU023 — Integración con Plataformas Externas</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite a los usuarios vincular sus perfiles con servicios externos como portafolios digitales o certificaciones.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe permitir al usuario conectar cuentas de terceros mediante API.</li>
      <li>Debe importar información relevante al perfil.</li>
      <li>Debe permitir desconectar servicios cuando el usuario lo desee.</li>
      <li>Debe mostrar notificación al completar la vinculación.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica (solo lógica de conexión externa).</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU024 — Configuración de Notificaciones</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite a los usuarios activar o desactivar distintos tipos de notificaciones (correo, sistema, móvil).</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe listar los tipos de notificaciones disponibles.</li>
      <li>Debe guardar los cambios seleccionados.</li>
      <li>Debe aplicar la configuración inmediatamente.</li>
      <li>Debe mostrar mensaje confirmando la actualización.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica.</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>

<h3>HU025 — Cierre de Sesión</h3>
<table>
<tr>
  <th>Descripción</th>
  <td>Permite al usuario cerrar su sesión actual de forma segura y eliminar los tokens de autenticación activos.</td>
</tr>
<tr>
  <th>Criterios de Aceptación</th>
  <td>
    <ul>
      <li>Debe eliminar el token JWT del cliente.</li>
      <li>Debe invalidar la sesión en el servidor.</li>
      <li>Debe redirigir al usuario a la pantalla de inicio de sesión.</li>
      <li>Debe mostrar mensaje de cierre de sesión exitoso.</li>
    </ul>
  </td>
</tr>
<tr>
  <th>Wireframe</th>
  <td>No aplica (solo funcionalidad backend).</td>
</tr>
<tr>
  <th>Autor</th>
  <td>Juan José Montezuma Rosero</td>
</tr>
</table>
