## Lista de Endpoints.
Nota: Esta dividido en Método - URL - Descripción (parámetros y respuesta)
1. POST - /api/auth/register - Registra un nuevo Competidor o solicita rol de Organizador.
2. POST - /api/auth/login - Autentifica a un usuario (Competidor, Organizador, Armin) y devuelve un tokenJWT.
3. GET - /api/eventos - Obtiene una lista de todos los eventos publicados.
4. POST - /api/eventos - (Protegido: Organizador) Crea un nuevo evento.
5. GET - /api/eventos/:id - Obtiene los detalles de un evento específico, incluyendo su ruta.
6. POST - /api/eventos/:id/inscribir - (Protegido: Competidor) Inscribe al usuario actual en un evento y procesa el pago.
7. POST - /api/alertas - (Protegido: Competidor) Envía una alerta de pánico desde la app móvil.
8. GET - /api/admin/solicitudes - (Protegido: Admin) Revisa la lista de solicitudes de Organizadores.
9. PUT - /api/admin/solicitudes/:id - (Protegido: Admin) Aprueba o rechaza una solicitud de Organizador.
10. GET - /api/monitoreo/:id - (WebSocket) Endpoint para el monitoreo en vivo de una competencia.

## Ejemplos de llamadas (falta).
Curl, Postman, o código de ejemplo.

## Autenticación y seguridad.
* La API utiliza JSON Web Tokens (JWT) para la gestión de sesiones.
* Las contraseñas se almacenan de forma segura usando bcrypt.
* Para acceder a los endpoints protegidos, se debe incluir el token JWT en el header _Authorization_ de la petición HTTP como el prefijo _Bearer_.