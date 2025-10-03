# 📡 Guía de Manejo de Respuestas de Webhook

Este documento sirve como referencia para entender y manejar las respuestas que puede entregar un **webhook** dentro de nuestras aplicaciones.

---

## ✅ Respuestas Exitosas (2xx)

| Código | Descripción        | Ejemplo JSON |
|--------|--------------------|--------------|
| 200 OK | Operación exitosa | ```json { "status": "success", "message": "Operación completada correctamente" } ``` |
| 201 Created | Recurso creado con éxito | ```json { "status": "created", "resource_id": 67890 } ``` |
| 204 No Content | Operación exitosa sin contenido | ```json { "status": "success", "message": "Sin contenido" } ``` |

---

## ⚠️ Errores del Cliente (4xx)

| Código | Descripción | Ejemplo JSON |
|--------|-------------|--------------|
| 400 Bad Request | Petición inválida | ```json { "error": { "type": "BadRequest", "message": "Faltan parámetros" } } ``` |
| 401 Unauthorized | Token inválido o expirado | ```json { "error": { "type": "Unauthorized", "message": "Token inválido" } } ``` |
| 403 Forbidden | No tienes permisos | ```json { "error": { "type": "Forbidden", "message": "Acceso denegado" } } ``` |
| 404 Not Found | Recurso no encontrado | ```json { "error": { "type": "NotFound", "message": "No existe el recurso" } } ``` |
| 405 Method Not Allowed | Método HTTP incorrecto | ```json { "error": { "type": "MethodNotAllowed", "message": "Método no permitido" } } ``` |
| 409 Conflict | Conflicto con el recurso | ```json { "error": { "type": "Conflict", "message": "Conflicto detectado" } } ``` |
| 422 Unprocessable Entity | Error de validación | ```json { "error": { "type": "ValidationError", "message": "Formato inválido", "details": { "field": "email", "issue": "Formato incorrecto" } } } ``` |
| 429 Too Many Requests | Límite de peticiones alcanzado | ```json { "error": { "type": "RateLimitExceeded", "message": "Intenta más tarde" } } ``` |

---

## 💥 Errores del Servidor (5xx)

| Código | Descripción | Ejemplo JSON |
|--------|-------------|--------------|
| 500 Internal Server Error | Error inesperado | ```json { "error": { "type": "ServerError", "message": "Error interno" } } ``` |
| 502 Bad Gateway | Respuesta inválida de un servicio intermedio | ```json { "error": { "type": "BadGateway", "message": "Respuesta inválida" } } ``` |
| 503 Service Unavailable | Servicio no disponible | ```json { "error": { "type": "ServiceUnavailable", "message": "Fuera de servicio temporalmente" } } ``` |
| 504 Gateway Timeout | Timeout en servicio intermedio | ```json { "error": { "type": "GatewayTimeout", "message": "No hubo respuesta a tiempo" } } ``` |

---

## 🛠️ Recomendaciones de Manejo

- **2xx** → Procesar normalmente y actualizar UI.
- **4xx** → Validar datos antes de enviar y mostrar errores claros al usuario.
- **401 / 403** → Refrescar el token de autenticación o redirigir a login.
- **404** → Notificar que el recurso no existe.
- **422** → Mostrar errores de validación en el formulario.
- **429** → Implementar reintentos con *backoff exponencial*.
- **5xx** → Mostrar un mensaje genérico de error y permitir reintento.

---

## 📌 Ejemplo de Consumo en Angular

```ts
this.http.get('https://webhook.miapi.com/resource')
  .subscribe({
    next: (res) => console.log('✅ Éxito:', res),
    error: (err) => {
      switch (err.status) {
        case 400:
          console.error('⚠️ Petición inválida:', err.error.message);
          break;
        case 401:
        case 403:
          console.warn('🔑 Token inválido o sin permisos');
          break;
        case 404:
          console.warn('❌ Recurso no encontrado');
          break;
        case 422:
          console.error('📋 Error de validación:', err.error.details);
          break;
        case 500:
        default:
          console.error('💥 Error inesperado:', err.message);
      }
    }
  });
