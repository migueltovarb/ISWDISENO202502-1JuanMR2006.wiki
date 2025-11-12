<table border="1" style="border-collapse:collapse; width:100%; text-align:left;">
  <thead style="background-color:#fff3e6;">
    <tr>
      <th>Código</th>
      <th>Categoría</th>
      <th>Descripción</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>RQNF-001</td>
      <td>Rendimiento</td>
      <td>Las consultas deben responder en menos de 3 segundos. La carga de archivos debe mostrar progreso.</td>
    </tr>
    <tr>
      <td>RQNF-002</td>
      <td>Rendimiento</td>
      <td>El sistema debe soportar al menos 100 usuarios conectados simultáneamente sin degradar el rendimiento.</td>
    </tr>
    <tr>
      <td>RQNF-003</td>
      <td>Seguridad</td>
      <td>Las contraseñas deben encriptarse con BCrypt. Nunca se deben mostrar contraseñas en texto plano.</td>
    </tr>
    <tr>
      <td>RQNF-004</td>
      <td>Seguridad</td>
      <td>La autenticación debe realizarse mediante tokens JWT que expiran en 24 horas.</td>
    </tr>
    <tr>
      <td>RQNF-005</td>
      <td>Seguridad</td>
      <td>El sistema debe validar permisos según el rol del usuario y retornar error 403 si no tiene acceso.</td>
    </tr>
    <tr>
      <td>RQNF-006</td>
      <td>Tecnologías</td>
      <td>El sistema debe desarrollarse con Spring Boot 3.x, Java 17, MongoDB y Maven como gestor de dependencias.</td>
    </tr>
    <tr>
      <td>RQNF-007</td>
      <td>Tecnologías</td>
      <td>El código debe seguir una arquitectura en capas: Controller, Service, Repository. Métodos de máximo 50 líneas y comentarios en español.</td>
    </tr>
    <tr>
      <td>RQNF-008</td>
      <td>Usabilidad</td>
      <td>El API REST debe usar métodos HTTP (GET, POST, PUT, DELETE) y retornar respuestas en formato JSON con códigos de estado adecuados.</td>
    </tr>
    <tr>
      <td>RQNF-009</td>
      <td>Usabilidad</td>
      <td>Los mensajes de error deben ser claros y en español, con formato: {error: true, mensaje: "Descripción del error"}.</td>
    </tr>
    <tr>
      <td>RQNF-010</td>
      <td>Usabilidad</td>
      <td>Las listas deben tener paginación de 10 elementos por página con parámetros <i>page</i> y <i>size</i>.</td>
    </tr>
  </tbody>
</table>
