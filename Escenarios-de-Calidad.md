<html>
<body>
<!--StartFragment--><h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">EC01 - Disponibilidad del Sistema</h2>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Campo | Descripción
-- | --
ID | EC01
Atributo de Calidad | Disponibilidad
Fuente | Usuario o sistema externo
Estímulo | Intento de acceso en horario no laboral o durante mantenimiento programado
Artefacto | Servidor de aplicación
Ambiente | Operación normal o mantenimiento programado
Respuesta | Mostrar mensaje de mantenimiento y restaurar servicio automáticamente
Medida de Respuesta | 99% de disponibilidad mensual medida por monitoreo del sistema

</pre><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">EC02 - Tiempo de Respuesta de Consultas</h2>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Campo | Descripción
-- | --
ID | EC02
Atributo de Calidad | Rendimiento
Fuente | Usuario autenticado
Estímulo | Consulta de lista de talleres disponibles o visualización de inscripciones
Artefacto | API REST del sistema
Ambiente | Operación normal con carga estándar
Respuesta | El sistema procesa la solicitud y retorna los datos solicitados en formato JSON
Medida de Respuesta | Tiempo de respuesta menor a 3 segundos en el 95% de las consultas

</pre><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">EC03 - Gestión de Usuarios Concurrentes</h2>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Campo | Descripción
-- | --
ID | EC03
Atributo de Calidad | Rendimiento
Fuente | Múltiples usuarios simultáneos
Estímulo | 100 usuarios intentan inscribirse a talleres al mismo tiempo
Artefacto | Servidor de aplicación y base de datos MongoDB
Ambiente | Carga alta durante período de inscripciones
Respuesta | El sistema procesa todas las solicitudes sin errores, respetando el control de cupos
Medida de Respuesta | El sistema soporta al menos 100 usuarios concurrentes sin degradación del servicio

</pre><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">EC04 - Protección de Autenticación</h2>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Campo | Descripción
-- | --
ID | EC04
Atributo de Calidad | Seguridad
Fuente | Usuario malintencionado o atacante
Estímulo | Intento de acceso con credenciales incorrectas múltiples veces
Artefacto | Módulo de autenticación
Ambiente | Operación normal
Respuesta | El sistema bloquea la cuenta temporalmente después de 3 intentos fallidos
Medida de Respuesta | La cuenta se bloquea por 30 minutos después del tercer intento fallido

</pre><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">EC05 - Control de Acceso por Roles</h2>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Campo | Descripción
-- | --
ID | EC05
Atributo de Calidad | Seguridad
Fuente | Usuario autenticado con rol no autorizado
Estímulo | Un estudiante intenta acceder al endpoint de creación de talleres
Artefacto | Módulo de control de acceso basado en roles
Ambiente | Operación normal
Respuesta | El sistema deniega el acceso y retorna código HTTP 403 (Forbidden)
Medida de Respuesta | 100% de intentos no autorizados son bloqueados y registrados en el log del sistema

</pre><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">EC06 - Protección de Contraseñas</h2>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Campo | Descripción
-- | --
ID | EC06
Atributo de Calidad | Seguridad
Fuente | Atacante con acceso a la base de datos
Estímulo | Intento de obtener contraseñas de usuarios desde la base de datos
Artefacto | Base de datos MongoDB y módulo de encriptación
Ambiente | Operación normal o ante brecha de seguridad
Respuesta | Las contraseñas están encriptadas con BCrypt y no pueden ser leídas en texto plano
Medida de Respuesta | 100% de las contraseñas almacenadas están encriptadas con al menos 10 rounds de BCrypt

</pre><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">EC07 - Claridad en Mensajes de Error</h2>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Campo | Descripción
-- | --
ID | EC07
Atributo de Calidad | Usabilidad
Fuente | Usuario del sistema
Estímulo | Envío de datos incorrectos o incompletos en un formulario
Artefacto | API REST del sistema
Ambiente | Operación normal
Respuesta | El sistema retorna un mensaje de error claro y descriptivo en español
Medida de Respuesta | 100% de los errores de validación incluyen mensajes descriptivos en español indicando el campo y el problema específico

</pre><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">EC08 - Estandarización de Respuestas API</h2>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Campo | Descripción
-- | --
ID | EC08
Atributo de Calidad | Usabilidad
Fuente | Desarrollador frontend o sistema externo
Estímulo | Consumo de diferentes endpoints de la API
Artefacto | API REST del sistema
Ambiente | Integración con cliente frontend
Respuesta | Todas las respuestas siguen un formato JSON consistente con estructura estándar
Medida de Respuesta | 100% de los endpoints retornan formato JSON con estructura: {success, data/error, message, timestamp}

</pre><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">EC09 - Facilidad de Modificación del Código</h2>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Campo | Descripción
-- | --
ID | EC09
Atributo de Calidad | Mantenibilidad
Fuente | Desarrollador del equipo
Estímulo | Necesidad de agregar un nuevo campo al modelo de Taller
Artefacto | Código fuente del sistema
Ambiente | Fase de desarrollo o mantenimiento
Respuesta | El cambio se realiza modificando solo las capas necesarias sin afectar otras funcionalidades
Medida de Respuesta | Los cambios se implementan modificando máximo 3 clases gracias a la arquitectura en capas (Controller, Service, Repository)

</pre><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">EC10 - Trazabilidad de Operaciones</h2>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Campo | Descripción
-- | --
ID | EC10
Atributo de Calidad | Mantenibilidad
Fuente | Administrador del sistema o desarrollador
Estímulo | Necesidad de identificar la causa de un error en producción
Artefacto | Sistema de logging del servidor
Ambiente | Operación normal o situación de error
Respuesta | El sistema registra todas las operaciones críticas y errores con información contextual
Medida de Respuesta | 100% de errores y operaciones críticas quedan registrados en logs con timestamp, nivel (ERROR/WARN/INFO) y contexto completo

</pre><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">EC11 - Capacidad de Crecimiento del Sistema</h2>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Campo | Descripción
-- | --
ID | EC11
Atributo de Calidad | Escalabilidad
Fuente | Incremento significativo en el número de usuarios
Estímulo | La carga del sistema se triplica debido a nuevos talleres populares
Artefacto | Arquitectura del sistema y servidor de aplicación
Ambiente | Operación bajo alta demanda
Respuesta | El sistema mantiene su funcionalidad mediante escalamiento horizontal con contenedores Docker
Medida de Respuesta | El sistema soporta un incremento del 200% en la carga sin degradación, desplegando instancias adicionales

</pre><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">EC12 - Consistencia en Control de Cupos</h2>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Campo | Descripción
-- | --
ID | EC12
Atributo de Calidad | Integridad de Datos
Fuente | Múltiples estudiantes simultáneos
Estímulo | 50 estudiantes intentan inscribirse en un taller con solo 5 cupos disponibles
Artefacto | Módulo de inscripciones y base de datos
Ambiente | Alta concurrencia durante período de inscripciones
Respuesta | El sistema permite solo 5 inscripciones y rechaza las demás con mensaje apropiado
Medida de Respuesta | 0% de sobre-inscripciones, manteniendo 100% de consistencia en el control de cupos

</pre><!--EndFragment-->
</body>
</html>