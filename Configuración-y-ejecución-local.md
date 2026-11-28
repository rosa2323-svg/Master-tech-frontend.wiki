## Requisitos
Node.js 20+ y npm. Backend y bot en marcha (locales o los de Render).

## Pasos
```bash
git clone https://github.com/rosa2323-svg/Master-tech-frontend.git
cd Master-tech-frontend
npm install
cp .env.example .env
npm run dev        # http://localhost:5173
```

## Variables (`.env`)
| Variable | Local | Render | Obligatoria |
|---|---|---|---|
| `VITE_API_URL` | `http://localhost:8089` | `https://master-tech-backend.onrender.com` | Sí |
| `VITE_BOT_URL` | `http://localhost:8090/mastertech` | `https://bot-asitente.onrender.com/mastertech` | Sí |
| `VITE_GOOGLE_MAPS_BROWSER_KEY` | Clave de **navegador** de Google Maps | La misma, con el dominio del front permitido | No (sin ella no hay mapa) |
| `VITE_GOOGLE_MAP_ID` | ID de mapa propio | ídem | No (por defecto `DEMO_MAP_ID`) |

La clave de Google del front es **distinta** a la del servidor: solo con «Maps JavaScript API» y restringida por referente HTTP (`http://localhost:5173/*` y tu dominio).

## Respaldo automático local ↔ Render
El bot atiende a dos proyectos (`mastertech` y `citas`) y cada uno tiene sus sub rutas: la URL del bot **debe terminar en `/mastertech`**.

Cada variable acepta varias URLs separadas por coma, en orden de preferencia:
```
VITE_API_URL=http://localhost:8089,https://master-tech-backend.onrender.com
VITE_BOT_URL=http://localhost:8090/mastertech,https://bot-asitente.onrender.com/mastertech
```
- Se usa la primera que responda; si no hay conexión o responde 502/503/504, se prueba la siguiente (y se recuerda la que funcionó).
- Un 401, 404 o 500 no se reintenta en otro servidor.
- Las lecturas (GET) esperan 6 s por URL; las que modifican datos no se reenvían a otro servidor ni se cortan por tiempo, para no duplicarlas.

**Límites:** el `JWT_SECRET` debe ser el mismo en local y Render (si no, 401); las bases de datos son distintas; en producción deja solo las URLs de Render.

No pongas claves ni secretos en variables `VITE_*`: se ven en el navegador.

## Scripts
- `npm run dev` — servidor de desarrollo
- `npm run build` — `tsc -b` + `vite build` (genera `dist/`)
- `npm run preview` — sirve el build
- `npm test` — pruebas con Vitest (`src/test/`)
