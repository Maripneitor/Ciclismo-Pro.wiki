## Cómo ejecutar tests.
Pruebas del Backend (Node.js/Express).

Utilizamos Jest como nuestro framework de pruebas.

1. Navega a la carpeta del backend: cd backend
2. Para ejecutar las pruebas una sola vez:
```
npm test
```
3. Para ejecutar las pruebas en modo "watch" (se reinician automáticamente cada vez que guardas un cambio):
```
npm run test:watch
```
Pruebas del Frontend (React + Vite).

Utilizamos React Testing Library (RTL) y Vitest/Jest para probar nuestros componentes.

1. Navega a la carpeta del frontend: cd frontend-web
2. Para ejecutar las pruebas en modo "watch" (interactivo):
```
npm test
```
3. Para ejecutar todas las pruebas una sola vez:
```
npm test -- --run
```
## Tipos de pruebas.
* **Pruebas Basadas en Casos de Uso:** Se asignan Casos de Prueba manuales basados en los 8 Casos de Uso definidos para asegurar que el flujo completo funcione.
* **Unitarias:** Pruebas de funciones individuales en el backend (ej. validación de datos) y componentes de React en el frontend.
* **Integración:** Pruebas para validar la conexión entre el Backend (API) y la Base de Datos (PostgreSQL/PostGIS).
* **End-to-End (E2E):** Pruebas que simulan el flujo completo del usuario (ej. un Competidor registrándose, inscribiéndose y pagando).

## Cobertura de tests.
* Utilizamos la herramienta de cobertura de código integrada en Jest (basada en Istanbul). Esta herramienta analiza qué porcentaje de nuestro código fuente es ejecutado por nuestras pruebas unitarias y de integración.

¿Cómo generar el reporte de cobertura?
1. Desde la carpeta backend o frontend-web, ejecuta el comando:
```
npm test -- --coverage
```
2. Este comando generará una nueva carpeta llamada /coverage en tu proyecto.
3. Abre el archivo index.html que se encuentra dentro de esa carpeta en tu navegador para ver un reporte interactivo y detallado.