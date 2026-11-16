El rol viene en la sesión que devuelve `POST /api/auth/login` y se guarda con el token. El front lo usa para mostrar u ocultar pantallas; **la autorización real la hace el backend** (Spring Security), así que ocultar un botón nunca reemplaza la validación en el servidor.

| Rol | Etiqueta | Qué puede hacer |
|---|---|---|
| (sin sesión) | Visitante | Ver tienda, buscar, usar el carrito, registrarse e iniciar sesión |
| `USER` | Cliente | Lo anterior + pagar, ver/editar su perfil, cambiar contraseña, ver sus pedidos y usar el asistente con IA |
| `DESPACHADOR` | Despachador | Panel `/despacho`: ver pedidos y cambiar su estado |
| `ADMIN` | Administrador | Todo lo anterior + `/admin` (productos, categorías, ventas, dashboard y usuarios) |

## Dónde se aplica
| Capa | Cómo |
|---|---|
| Front, rutas | `ProtectedRoute` (`soloAdmin` o `roles`) redirige a `/` si no hay permiso |
| Front, menú | `Navbar` muestra el acceso al panel según el rol |
| Backend | `SecurityConfig`: catálogo público; `/api/auth/me`, `/api/v1/me/**` y `/api/v1/pedidos/**` con sesión; `/api/v1/despacho/**` para `DESPACHADOR` o `ADMIN`; el resto de `/api/v1/**` solo `ADMIN` |

## Cambiar el rol de un usuario
Un administrador lo hace en `/admin/usuarios` (`PATCH /api/v1/usuarios/{id}` con `{ "rol": ... }`). Por defecto, quien se registra es `USER`.
