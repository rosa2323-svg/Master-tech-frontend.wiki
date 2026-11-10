| Ruta | Pantalla | Acceso |
|---|---|---|
| `/` | Home | Público |
| `/categoria/:slug` | Productos por categoría | Público |
| `/buscar?query=` | Resultados de búsqueda | Público |
| `/producto/:id` | Detalle de producto | Público |
| `/carrito` | Carrito | Público |
| `/registro` | Crear cuenta | Público |
| `/nosotros`, `/mision`, `/terminos` | Información | Público |
| `/perfil` | Datos, contraseña y pedidos del cliente | Sesión |
| `/pago/confirmar` | Confirmación tras Stripe | Sesión |
| `/admin/productos` | CRUD de productos e imágenes | ADMIN |
| `/admin/categorias` | CRUD de categorías e imágenes | ADMIN |
| `/admin/ventas` | Consulta de ventas | ADMIN |
| `/admin/dashboard` | Gráficos (Chart.js) | ADMIN |
| `/admin/usuarios` | Usuarios y cambio de rol | ADMIN |

Cualquier ruta desconocida redirige a `/`.
