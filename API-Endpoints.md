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
* Servicio de Autenticación (authService.js):
> import axios from 'axios'; <br>
// Se define la URL base de la API <br>
const API_URL = 'http://localhost:3001/api/auth'; <br>
/** <br>
 *Inicia sesión de un usuario y guarda el token en localStorage. <br>
 */ <br>
const login = async (email, contrasena) => { <br>
  try { <br>
    const response = await axios.post(`${API_URL}/login`, { <br>
      email, <br>
      contrasena, <br>
    }); <br>
    if (response.data.token) { <br>
      // Guarda el token para usarlo en futuras peticiones <br>
      localStorage.setItem('token', response.data.token); <br>
    } <br>
    return response.data; <br>
  } catch (error) { <br>
    console.error("Error al iniciar sesión:", error.response.data); <br>
    throw error; <br>
  } <br>
}; <br>
/** <br>
 *Registra un nuevo usuario. <br>
 */ <br>
const register = (nombre, email, contrasena, rol) => { <br>
  return axios.post(`${API_URL}/register`, { <br>
    nombre, <br>
    email, <br>
    contrasena, <br>
    rol, <br>
  }); <br>
}; <br>
export default { <br>
  login, <br>
  register, <br>
}; <br>

* Servicio de Eventos (eventoService.js):
> import axios from 'axios'; <br>
const API_URL = 'http://localhost:3001/api/eventos'; <br>
/** <br>
 *Crea un nuevo evento, enviando el token de autenticación <br>
 *en los headers de la petición. <br>
 */ <br>
const crearEvento = async (datosDelEvento) => { <br>
  try { <br>
    // Se recupera el token guardado en el login <br>
    const token = localStorage.getItem('token'); <br>
    const response = await axios.post(API_URL, datosDelEvento, { <br>
      headers: { <br>
        // El token se envía en el header 'Authorization' <br>
        'Authorization': `Bearer ${token}` <br>
      } <br>
    }); <br>
    return response.data; <br>
  } catch (error) { <br>
    console.error("Error al crear el evento:", error.response.data); <br>
    throw error; <br>
  } <br>
}; <br>
/** <br>
 *Obtiene la lista de todos los eventos (endpoint público). <br>
 */ <br>
const getEventos = () => { <br>
  return axios.get(API_URL); <br>
}; <br>
export default { <br>
  crearEvento, <br>
  getEventos, <br>
}; <br>

## Autenticación y seguridad.
* La API utiliza JSON Web Tokens (JWT) para la gestión de sesiones.
* Las contraseñas se almacenan de forma segura usando bcrypt.
* Para acceder a los endpoints protegidos, se debe incluir el token JWT en el header _Authorization_ de la petición HTTP como el prefijo _Bearer_.