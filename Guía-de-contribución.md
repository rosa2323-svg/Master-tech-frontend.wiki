## Flujo
1. Toma o crea un **issue** y muévelo a *In progress* en el tablero de GitHub Projects.
2. Crea la rama desde `main`: `feature/<nombre>-pr<N>-<tema>` (ej. `feature/jheins-pr1-seguridad-jwt`).
3. Haz commits pequeños con prefijo: `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`.
4. Abre el PR con la plantilla y enlaza el issue: `Closes #N`.
5. Mueve el issue a *In review*. Al hacer merge se cierra solo y pasa a *Done*.

## Tablero
Columnas: Backlog → Ready → In progress → In review → Done. Solo issues en el tablero; los PRs se enlazan con `Closes #N`.

## Antes de pedir revisión
- `npm run build` sin errores
- Probado en escritorio y móvil
- Sin errores en consola
- Sin secretos en el código
