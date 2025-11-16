## Guía para colaboradores.
**1. Hacer Fork del repositorio:**
* Haz un "Fork" del repositorio principal (Maripneitor/Ciclismo-Pro) a tu propia cuenta de GitHub.
**2. Clonar tu Fork:**
* Clona tu fork a tu máquina local: git clone https://github.com/TU_USUARIO/Ciclismo-Pro.git
**3. Mantener tu Fork Sincronizado (Importante):**
* Antes de crear una nueva rama, asegúrate de que tu rama main local esté actualizada con la del repositorio principal.
```
#Agregar el repositorio principal (solo se hace una vez)
git remote add upstream https://github.com/Maripneitor/Ciclismo-Pro.git

#Sincronizar tu 'main' local con el 'main' principal
git checkout main
git pull upstream main
```
**4. Crear una nueva rama:**
* Crea una rama descriptiva para tu nueva función (feature) o corrección de error (bugfix).
```
git checkout -b feature/nombre-de-la-feature
# o
git checkout -b fix/error-en-login
```
**5. Hacer Commits de los cambios:**
* Realiza tus cambios en el código.
* Haz commits claros y descriptivos. Recomendamos seguir la convención de "Conventional Commits".
* Formato del Commit: tipo(alcance): mensaje

**6. Hacer Push a la rama:**
```
git push origin feature/nombre-de-la-feature
```
**7. Abrir un Pull Request (PR):**
* Ve a tu fork en GitHub y haz clic en "Compare & pull request".
* Asegúrate de que la rama base sea la main del repositorio principal (Maripneitor/Ciclismo-Pro).

## Convenciones de código.
Herramientas Automáticas
* Se utiliza un linter (ESLint) y un formateador (Prettier) para mantener un estilo de código consistente.
* Antes de hacer commit, por favor, corre los siguientes comandos para asegurar que tu código cumple las reglas:
```
# Correr el linter y ver errores
npm run lint

# Correr Prettier y formatear el código automáticamente
npm run format
```
Nomenclatura:
* Componentes de React: Usar PascalCase (ej. FormularioInscripcion.jsx, BotonAlerta.jsx).
* Variables y Funciones: Usar camelCase (ej. const usuarioId, function gestionarEventos() {}).
* Archivos (que no son componentes): Usar kebab-case (ej. auth-service.js, evento-controller.js).

## Issues y reportes.
Para reportar errores o sugerir mejoras a través de la pestaña "Issues" del repositorio en GitHub.