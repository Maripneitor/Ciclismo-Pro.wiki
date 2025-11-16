## Requisitos previos.
* Node.js (versión 18.0 o superior)
* npm (versión 9.0 o superior)
* Instancia de base de datos PostgreSQL
* Extensión PostGIS instalada en PostgreSQL (para el CU-07: Diseñar ruta).
* Git y una cuenta de GitHub.

## Guía paso a paso.
1. Clonar el repositorio: _git clone https://github.com/tu-usuario/ciclismo-pro.git_
2. Navegar a la carpeta del backend: _cd ciclismo-pro/backend_
3. Instalar dependencias: _npm install_
4. Crear un archivo _.env_ a partir del _.env.example._
5. Configurar las variables de entorno, especialmente las de la base de datos PostgreSQL (_DB_HOST, DB_USER, DB_PASS, DB_NAME_).

## Ejecución inicial.
1. Asegurarse de que la base de datos PostgreSQL esté corriendo.
2. Correr el servidor: _npm run dev_ (o _npm start_ según esté configurado su entorno).
3. El servidor se ejecutará en_ http://localhost:3001_ (en este caso se usa como ejemplo la conexión del puerto 3001, pero esto depende de que puerto este usando).
4. (Repetir pasos similares para el _frontend-web_).