| Ruta | Pantalla | Acceso |
|---|---|---|
| `/` | Home | Público |
| `/categoria/:slug` | Productos por categoría | Público |
| `/buscar?query=` | Resultados de búsqueda (nombre, marca y código) | Público |
| `/producto/:id` | Detalle de producto | Público |
| `/carrito` | Carrito | Público |
| `/registro` | Crear cuenta | Público |
| `/nosotros`, `/mision`, `/terminos` | Información | Público |
| `/perfil` | Datos, contraseña, pedidos con seguimiento y solicitudes de reembolso | Sesión |
| `/pago` | Elección de entrega, cotización y pago incrustado de Stripe | Sesión |
| `/pago/confirmar` | Confirmación tras Stripe | Sesión |
| `/admin/productos` | CRUD de productos, imágenes y habilitar/inhabilitar | ADMIN |
| `/admin/categorias` | CRUD de categorías e imágenes | ADMIN |
| `/admin/ventas` | Consulta de ventas | ADMIN |
| `/admin/dashboard` | Indicadores y gráficos (Chart.js): tendencias, productos vendidos, ingreso diario, ingreso promedio y concentración de ingresos | ADMIN |
| `/admin/usuarios` | Usuarios y cambio de rol (Cliente, Despachador, Administrador) | ADMIN |
| `/admin/envios` | Configuración de envíos: sedes, tarifas por tramo de distancia, hora de corte y feriados | ADMIN |
| `/admin/reembolsos` | Solicitudes de reembolso: aprobar o rechazar | ADMIN |
| `/despacho/pedidos` | Seguimiento y cambio de estado de pedidos | DESPACHADOR o ADMIN |
| `/despacho/reembolsos` | Solicitudes de reembolso: aprobar o rechazar | DESPACHADOR o ADMIN |

`/admin` redirige a `/admin/productos` y `/despacho` a `/despacho/pedidos`. Cualquier ruta desconocida, o una ruta a la que el rol no tiene acceso, redirige a `/`.

Ver también [[Roles y permisos]].
