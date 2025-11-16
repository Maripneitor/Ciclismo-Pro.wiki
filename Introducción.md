## Objetivo del proyecto:
El desarrollo de una aplicación móvil y web que permita a los administradores crear y gestionar competencias de ciclismo, brindando herramientas para la inscripción en línea, seguimiento en tiempo real de la ubicación de los participantes y monitoreo de estadísticas para mejorar la experiencia y seguridad de los usuarios.

Puntos que resalta:
* **Autenticación y Usuarios:** Completar el registro, inicio de sesión y gestión de perfiles de
usuario, con encriptación segura de contraseñas.
* **Gestión de Equipos:** Implementar el CRUD (Crear, Leer, Actualizar, Eliminar) para equipos,
asignación de capitanes y gestión de miembros.
* **Gestión de Eventos:** Permitir la creación de competencias y la definición de rutas en el
mapa usando PostGIS.
* **Monitoreo en Vivo:** Desarrollar el sistema de seguimiento GPS y alertas de emergencia
(pendiente).

Alcance.
El sistema cumple con el ciclo completo de gestionar una competencia, permitiendo:
* CU-01: Gestionar Cuentas (Registro, login, perfiles).
* CU-02: Crear y Administrar Eventos (incluyendo diseño de rutas en mapa).
* CU-03: Inscribirse a Eventos (con flujo de pago).
* CU-04: Monitorear Competencia en Vivo (GPS y alertas).
* CU-05: Participar en Competencia (enviar GPS y usar botón de alerta).
* CU-06: Consultar Resultados.
* CU-07: Moderar Plataforma (aprobar Organizadores).
* CU-08: Consultar Eventos y Rutas.

## Tecnologías usadas.
* **Frontend:** React + Vite, Leaflet.js (para mapas), Axios (para API).
* **Backend:** Node.js, Express, Socket.IO (para tiempo real), bcrypt (seguridad), JWT (sesiones).
* **Base de datos:** PostgreSQL con la extensión PostGIS.
* **Servicios:** APIs de Mapas (externo), Servicio de Notificaciones (externo), Pasarela de Pagos (externo).