## Diagrama de arquitectura.
El sistema sigue una arquitectura de componentes desacoplada, como se detalla en el Diagrama de Componentes. Los componentes principales son:
* App móvil
* Panel Web
* Backend
* Base de datos
* Servicio de mapas
* Servicio notificaciones
* Pagos

## Estructura de carpetas.
Se utiliza una estructura de monorepo para gestionar las distintas partes del proyecto.

```
/cismo-pro
|-- /backend
|   |-- /controllers  # (Manejan la lógica de las peticiones HTTP)
|   |-- /models       # (Interactúan con la Base de Datos - PostgreSQL)
|   |-- /routes       # (Definen los endpoints de la API, ej. /api/auth)
|   |-- /middleware   # (Funciones de autenticación, ej. verificar JWT)
|   |-- index.js      # (Punto de entrada principal del servidor Express)
|   |-- package.json
|
|-- /frontend-web
|   |-- /public       # (Archivos estáticos, como el favicon)
|   |-- /src          # (El código fuente de tu aplicación React)
|   |-- .gitignore     
|   |-- eslint.config.js
|   |-- index.html    # (Plantilla HTML principal)
|   |-- package.json 
|   |-- package-lock.json
|   |-- vite.config.js # (Configuración de Vite)
|
|-- /docs
|   |-- /diagramas    # (Aquí guardas tus diagramas UML)
|
|-- Base_de_datos.sql
|-- README.md
```
## Patrones de diseño.
* **Backend:** Sigue el patrón Modelo-Vista-Controlador (MVC) para una clara separación de responsabilidades entre la lógica de negocio (Modelo), los endpoints de la API (Controlador) y la interacción con la base de datos.

* **Frontend:** Utiliza una Arquitectura basada en Componentes para construir la interfaz de usuario de forma modular y reutilizable.