# Despliegue (Render)

## Frontend — Static Site
- **Build command:** `npm install && npm run build`
- **Publish directory:** `dist`
- **Redirects/Rewrites:** `/*` → `/index.html` (Rewrite), para que React Router funcione al recargar
- **Variables (obligatorias):** `VITE_API_URL=https://master-tech-backend.onrender.com` y `VITE_BOT_URL=https://bot-asitente.onrender.com/mastertech`. Sin ellas el build apunta a localhost. Tras cambiarlas, vuelve a desplegar.

URL: https://herramientas01.onrender.com

## Backend
https://master-tech-backend.onrender.com — debe tener `FRONTEND_URL=https://herramientas01.onrender.com`.

## Bot (servicio compartido)
https://bot-asitente.onrender.com — vive en **su propio repositorio** y atiende a dos proyectos: `mastertech` y `citas`, cada uno con sus sub rutas (`/mastertech/chat`, `/mastertech/history`, ...). Este repo ya no incluye el código del bot.
Lo que el bot necesita para funcionar con este front:
- El mismo secreto JWT que el `JWT_SECRET` de Spring.
- CORS con `https://herramientas01.onrender.com` (y `http://localhost:5173` para pruebas locales).
- El proyecto `mastertech` apuntando al backend `https://temporal-l5hx.onrender.com`.

## Verificación tras desplegar
1. `https://bot-asitente.onrender.com/health` responde `{"status":"ok","projects":["mastertech","citas"]}`.
2. Iniciar sesión en el front y escribir en el chat.
3. Consola del navegador sin errores de CORS.
