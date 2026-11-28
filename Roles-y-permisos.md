El rol viene en la sesión que devuelve `POST /api/auth/login` y se guarda con el token. El front lo usa para mostrar u ocultar pantallas; **la autorización real la hace el backend** (Spring Security), así que ocultar un botón nunca reemplaza la validación en el servidor.

| Rol | Etiqueta | Qué puede hacer |
|---|---|---|
| (sin sesión) | Visitante | Ver tienda, buscar, usar el carrito, registrarse e iniciar sesión |
| `USER` | Cliente | Lo anterior + cotizar y pagar, editar su perfil, cambiar contraseña, ver sus pedidos y su seguimiento, solicitar reembolsos y usar el asistente con IA |
| `DESPACHADOR` | Despachador | Panel `/despacho`: ver pedidos, cambiar su estado y aprobar o rechazar reembolsos |
| `ADMIN` | Administrador | Todo lo anterior + `/admin` (productos, categorías, ventas, dashboard, usuarios y envíos) |

## Dónde se aplica
| Capa | Cómo |
|---|---|
| Front, rutas | `ProtectedRoute` (`soloAdmin` o `roles`) redirige a `/` si no hay permiso |
| Front, menú | `Navbar` muestra el acceso al panel según el rol |
| Backend | `SecurityConfig`: catálogo público (solo lectura); `/api/auth/me`, `/api/v1/me/**` y `/api/v1/pedidos/**` con sesión; `/api/v1/despacho/**` y `/api/v1/reembolsos/**` para `DESPACHADOR` o `ADMIN`; el resto de `/api/v1/**` solo `ADMIN`. Detalle en la [wiki del backend](https://github.com/rosa2323-svg/Master-tech-backend/wiki) |

## Cambiar el rol de un usuario
Un administrador lo hace en `/admin/usuarios` (`PATCH /api/v1/usuarios/{id}` con `{ "rol": ... }`). Por defecto, quien se registra es `USER`.
