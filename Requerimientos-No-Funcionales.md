
## RENDIMIENTO
### RQNF-001: Tiempo de Respuesta

Las consultas deben responder en menos de 3 segundos
La carga de archivos debe mostrar progreso

### RQNF-002: Capacidad

El sistema debe soportar al menos 100 usuarios al mismo tiempo


## SEGURIDAD
### RQNF-003: Contraseñas

Las contraseñas deben encriptarse con BCrypt
Nunca se deben mostrar contraseñas en texto plano

### RQNF-004: Autenticación

Usar tokens JWT para mantener sesión
Los tokens expiran en 24 horas

### RQNF-005: Control de Acceso

Validar permisos en cada operación según el rol
Retornar error 403 si no tiene permiso


## TECNOLOGÍAS
### RQNF-006: Stack Tecnológico

Backend: Spring Boot 3.x
Lenguaje: Java 17
Base de datos: MongoDB
Gestor: Maven

### RQNF-007: Estructura del Código

Usar arquitectura en capas: Controller, Service, Repository
Código y comentarios en español
Métodos no muy largos (máximo 50 líneas)


## USABILIDAD
### RQNF-008: API REST

Usar métodos HTTP: GET, POST, PUT, DELETE
Respuestas en formato JSON
Códigos de estado: 200 (OK), 400 (Error), 401 (No autenticado), 403 (Sin permiso), 404 (No encontrado)

### RQNF-009: Mensajes de Error

Los errores deben ser claros y en español
Formato: {error: true, mensaje: "Descripción del error"}

### RQNF-010: Paginación

Las listas deben tener paginación (10 elementos por página)
Parámetros: page (página) y size (tamaño)