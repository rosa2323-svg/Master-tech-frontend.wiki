# Despliegue (Render)

## Frontend — Static Site
- **Build command:** `npm ci && npm run build`
- **Publish directory:** `dist`
- **Redirects/Rewrites:** `/*` → `/index.html` (**Rewrite**), para que React Router funcione al recargar `/producto/5` o `/admin/productos`
- **Node:** 20 o superior (el CI usa 22; si el build falla, define `NODE_VERSION=22`)
- **Variables:**

| Variable | Valor en producción | Obligatoria |
|---|---|---|
| `VITE_API_URL` | `https://master-tech-backend.onrender.com` | Sí |
| `VITE_BOT_URL` | `https://bot-asitente.onrender.com/mastertech` | Sí |
| `VITE_GOOGLE_MAPS_BROWSER_KEY` | Clave de navegador de Google Maps | No |
| `VITE_GOOGLE_MAP_ID` | ID de mapa propio | No |

Vite incorpora las variables **al compilar**: tras cambiarlas hay que hacer *Manual Deploy → Clear build cache & deploy*. Sin ellas, el build apunta a localhost. En producción deja **solo** las URLs de Render (no mezcles localhost).

URL: https://herramientas01.onrender.com

El favicon (`public/favicon.svg`) se publica solo con el build.

## Backend
https://master-tech-backend.onrender.com — debe tener `FRONTEND_URL=https://herramientas01.onrender.com` (CORS y regreso desde Stripe). Todas sus variables están en la [wiki del backend](https://github.com/rosa2323-svg/Master-tech-backend/wiki/Despliegue).

## Google Maps (opcional)
En Google Cloud, agrega `https://herramientas01.onrender.com/*` a las restricciones de referente HTTP de la clave de navegador. Si no, el mapa falla aunque la clave sea correcta.

## Bot (servicio compartido)
https://bot-asitente.onrender.com — vive en **su propio repositorio** y atiende a dos proyectos: `mastertech` y `citas`, cada uno con sus sub rutas (`/mastertech/chat`, `/mastertech/history`, ...). Este repo no incluye el código del bot.
Lo que el bot necesita para funcionar con este front:
- El mismo secreto JWT que el `JWT_SECRET` de Spring.
- CORS con `https://herramientas01.onrender.com` (y `http://localhost:5173` para pruebas locales).
- El proyecto `mastertech` apuntando al backend `https://master-tech-backend.onrender.com`.

## Verificación tras desplegar
1. `https://master-tech-backend.onrender.com/api/health` responde (el plan gratuito puede tardar ~1 min en despertar).
2. `https://bot-asitente.onrender.com/health` responde `{"status":"ok","projects":["mastertech","citas"]}`.
3. Recargar una ruta interna (p. ej. `/carrito`) no da 404.
4. Iniciar sesión, cotizar un envío y escribir en el chat.
5. Consola del navegador sin errores de CORS.
