## Flujo
1. Toma o crea un **issue** y muévelo a *In progress* en el tablero de GitHub Projects.
2. Crea la rama desde `develop`: `feature/<nombre>-pr<N>-<tema>` (ej. `feature/jheins-pr1-seguridad-jwt`). Para errores usa `bugfix/` y para urgencias `hotfix/`.
3. Haz commits pequeños con prefijo: `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`.
4. Abre el PR hacia `develop` con la plantilla (`.github/pull_request_template.md`) y enlaza el issue: `Closes #N`. Corrige las observaciones de CodeRabbit y Copilot antes de pedir revisión.
5. Mueve el issue a *In review*. Al hacer merge se cierra solo y pasa a *Done*.

## Tablero
Columnas: Backlog → Ready → In progress → In review → Done. Solo issues en el tablero; los PRs se enlazan con `Closes #N`.

## Antes de pedir revisión
- `npm run build` sin errores (incluye `tsc -b`: los errores de tipos rompen el build)
- `npm test` en verde
- Probado en escritorio y móvil
- Sin errores en consola
- Sin secretos en el código

## Integración continua
El workflow `.github/workflows/frontend-ci.yml` corre en cada PR y push a `develop` y `main`: Node 22, `npm ci`, `npm run build` y `npm test`. Un PR con el CI en rojo no se fusiona.

## Ramas y versiones
- `main`: versión estable publicada.
- `develop`: integración; aquí se fusionan los Pull Requests.
- Versionado semántico con tags: `v1.0.0` y `v2.0.0` (HTML/CSS/JS) y `v3.0.0` (React + TypeScript).
