## Diagrama de arquitectura.
El sistema sigue una arquitectura de componentes desacoplada, como se detalla en el Diagrama de Componentes. Los componentes principales son:
* App móvil
* Panel Web
* Backend
* Base de datos
* Servicio de mapas
* Servicio notificaciones
* Pagos

## Estructura de carpetas (falta poco).
Se utiliza una estructura de monorepo para gestionar las distintas partes del proyecto.

/ciclismo-pro <br>
|--/backend <br>
|--/frontend-web <br>
|--/frontend-app <br>
|--/docs <br>

Descripción de cada carpeta y archivos importantes.

## Patrones de diseño.
* **Backend:** Sigue el patrón Modelo-Vista-Controlador (MVC) para una clara separación de responsabilidades entre la lógica de negocio (Modelo), los endpoints de la API (Controlador) y la interacción con la base de datos.

* **Frontend:** Utiliza una Arquitectura basada en Componentes para construir la interfaz de usuario de forma modular y reutilizable.