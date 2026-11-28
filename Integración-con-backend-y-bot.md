## Autenticación (JWT)
1. `POST /api/auth/login` → devuelve la sesión con el `token`.
2. El token se guarda en `localStorage` (`mastertech_token`).
3. Cada petición a Spring y al bot envía `Authorization: Bearer <token>`.
4. Spring responde 401 con token guardado → se cierra la sesión. Un 401 del **bot** no cierra la sesión (puede ser un secreto mal configurado).

## Backend Spring Boot (`VITE_API_URL`)
Referencia completa de endpoints y permisos en la [wiki del backend](https://github.com/rosa2323-svg/Master-tech-backend/wiki/API-REST). Lo que usa el front:

| Área | Endpoints | Acceso |
|---|---|---|
| Auth | `POST /api/auth/login`, `POST /api/auth/registro`, `GET /api/auth/me` | Público / sesión |
| Catálogo | `GET /api/v1/productos`, `GET /api/v1/productos/{id}`, `GET /api/v1/categorias` | Público |
| Admin: catálogo | `POST/PUT /api/v1/productos`, `PATCH /api/v1/productos/{id}/activo`, CRUD `/api/v1/categorias`, imágenes (`/{id}/imagen`) | ADMIN |
| Admin: usuarios y ventas | `/api/v1/usuarios` (incluye `PATCH` para cambiar el rol), `GET /api/v1/ventas` | ADMIN |
| Dashboard | `GET /api/v1/dashboard/tendencias`, `/productos-vendidos`, `/ingreso-diario`, `/ingreso-promedio`, `/concentracion-ingresos` (rango `desde` / `hasta`) | ADMIN |
| Envíos | `/api/v1/envios/puntos-reparto`, `/tarifas` (y `/tarifas/huecos`), `/configuracion`, `/feriados` | ADMIN |
| Despacho | `GET /api/v1/despacho/pedidos`, `PATCH /api/v1/despacho/pedidos/{id}/estado`, `GET /api/v1/despacho/pedidos/{id}/eventos` | DESPACHADOR o ADMIN |
| Reembolsos (gestión) | `GET /api/v1/reembolsos`, `POST /api/v1/reembolsos/{id}/aprobar`, `/rechazar` | DESPACHADOR o ADMIN |
| Cliente | `GET/PUT /api/v1/me`, `PUT /api/v1/me/password`, `GET /api/v1/me/pedidos`, `GET /api/v1/me/pedidos/{id}/seguimiento`, `POST /api/v1/me/pedidos/{id}/reembolso`, `GET /api/v1/me/reembolsos` | Sesión |
| Pago y entrega | `GET /api/v1/pedidos/puntos-recojo`, `POST /api/v1/pedidos/cotizar`, `POST /api/v1/pedidos/checkout`, `POST /api/v1/pedidos/confirmar`, `GET /api/v1/pedidos/direcciones/*` | Sesión |

El backend necesita `FRONTEND_URL` = URL del front (CORS y redirecciones de Stripe).

## Errores de la API
El backend responde todos los errores con el mismo JSON (`status`, `error`, `message`, `path`; en validaciones `fieldErrors` campo → mensaje; en errores inesperados `referencia`). `api/client.ts` lo convierte en un `ApiError` con un mensaje listo para mostrar; si el servidor no responde o está dormido, muestra un mensaje genérico según el código HTTP.

## Asistente IA (`VITE_BOT_URL`)
El bot es un **servicio compartido en otro repositorio** (FastAPI + Gemini) que atiende a dos proyectos, `mastertech` y `citas`. Cada proyecto tiene sus sub rutas, así que `VITE_BOT_URL` debe incluir el prefijo: `https://bot-asitente.onrender.com/mastertech`.

| Método | Ruta (sobre `VITE_BOT_URL`) | Uso |
|---|---|---|
| `GET` | `/history` | Repinta la última conversación al abrir el chat |
| `POST` | `/chat` | Envía un mensaje (`message`, `conversation_id`, `new`) |
| `DELETE` | `/me/data` | Borra historial y preferencias del cliente |

Ejemplo completo: `POST https://bot-asitente.onrender.com/mastertech/chat`.
Comprobación general (sin prefijo): `GET https://bot-asitente.onrender.com/health` → `{"status":"ok","projects":["mastertech","citas"]}`.

**Requisitos en el bot (Render):**
- Mismo secreto JWT que el `JWT_SECRET` de Spring (mín. 32 caracteres)
- CORS con `https://herramientas01.onrender.com` (y `http://localhost:5173` para pruebas locales)
- El proyecto `mastertech` apuntando a `https://master-tech-backend.onrender.com`

**Notas:**
- El chat requiere sesión. Sin sesión muestra "Inicia sesión para chatear".
- Render gratuito duerme el servicio: la primera respuesta puede tardar ~1 min. El front espera hasta 65 s.
- Errores mostrados al usuario: 401 (sesión), 429 (demasiado rápido), 0 (sin conexión).

## Respaldo entre servidores
`VITE_API_URL` y `VITE_BOT_URL` aceptan varias URLs separadas por coma. `src/api/client.ts` prueba en orden y salta a la siguiente solo si no hay respuesta o el servidor devuelve 502/503/504. **Solo las lecturas (GET) saltan de servidor**: pagos, cambios de estado y reembolsos van únicamente al servidor activo para no duplicarse. Ver [[Configuración y ejecución local]].

## Problemas frecuentes
| Síntoma | Causa probable |
|---|---|
| Error CORS en consola | Falta el origen del front en `BOT_CORS_ORIGINS` (bot) o en `FRONTEND_URL` / `CORS_ALLOWED_ORIGINS` (backend) |
| "No pude validar tu sesión con el asistente" | `BOT_JWT_SECRET` distinto de `JWT_SECRET` |
| "No pude comunicarme con el asistente" | Bot dormido o caído; revisar `/health` |
| 404 en `/chat` o `/history` (CORS bloqueado en el navegador) | Falta el prefijo del proyecto: `VITE_BOT_URL` debe terminar en `/mastertech` |
| El front llama a localhost en producción | Faltan `VITE_API_URL` / `VITE_BOT_URL` en Render (o no se volvió a desplegar tras definirlas) |
| El mapa de entrega no aparece | Falta `VITE_GOOGLE_MAPS_BROWSER_KEY`, o la clave no permite el dominio del front |
| Error de TypeScript "Property 'codigo' does not exist" al compilar | Falta `codigo` en `Producto` / `Categoria` de `src/api/types.ts` |
