## Estructura de carpetas
```
public/          favicon.svg (se copia tal cual a la raíz del sitio)
src/
├── api/         client.ts (fetch con JWT, errores, respaldo entre URLs, cliente del bot) · types.ts
├── context/     AuthContext (sesión/JWT) · CatalogContext · CartContext (localStorage) · AlertContext
├── components/  Navbar, Footer, LoginModal, Chatbot, ProductCard, ProductGrid, Layout, AdminLayout,
│                DespachoLayout, ProtectedRoute, ErrorBoundary, PasswordInput, SortableTh,
│                EntregaPedido, EntregaDomicilio, EntregaRecojo, MapaEntrega, ResumenCotizacion,
│                HistorialPedido
├── pages/       Home, Category, Search, ProductDetail, Cart, Pago, PagoConfirmar, Register,
│                Profile, Nosotros, Mision, Terminos
├── pages/admin/ Productos, Categorias, Ventas, Dashboard, Usuarios, Despacho, Reembolsos, Envios
│   └── envios/  SedesTab, TarifasTab, CalendarioTab, Aviso
├── styles/      estilos.css · admin.css · chatbot.css
├── utils/       format · categorias · estados · stripe · googleMaps · entregaTipos · distritosLima
└── test/        client · estados · format · stripe (Vitest)
```

## Piezas clave
- **`api/client.ts`:** única puerta de salida a la red. `api` habla con Spring; `bot` habla con el asistente. Si Spring responde 401 con un token guardado, se cierra la sesión. Admite varias URLs por servicio con respaldo automático (ver [[Configuración y ejecución local]]).
- **`api/types.ts`:** tipos que reflejan los DTO del backend (`Producto`, `Categoria`, `Venta`, `Cotizacion`, ...). `Producto` y `Categoria` incluyen `codigo` (lo genera el backend: la categoría usa una abreviatura de su nombre, p. ej. `LAP`, y el producto `LAP-0007`).
- **Contextos:** estado global sin librerías extra. El carrito vive en `localStorage`; el token también (`mastertech_token`).
- **`ProtectedRoute`:** exige sesión; con `soloAdmin` exige rol `ADMIN`; con `roles={[...]}` exige que el rol esté en la lista (así `/despacho` admite `DESPACHADOR` y `ADMIN`). Si no cumple, redirige a `/`.
- **`ErrorBoundary`:** atrapa errores de renderizado para que un fallo no deje la pantalla en blanco; ofrece reintentar o volver al inicio y se reinicia al cambiar de ruta.
- **`Layout`:** navbar, footer y chat flotante en la tienda. `AdminLayout` para `/admin` y `DespachoLayout` para `/despacho`. El `Navbar` muestra el acceso al panel según el rol.
- **`utils/estados.ts`:** colores de cada estado, orden de los estados de despacho y detección de pedidos atrasados.
- **`utils/stripe.ts`:** carga Stripe.js desde su CDN (una sola vez) e inicia el pago incrustado.
- **Favicon:** `public/favicon.svg`, enlazado desde `index.html`.

## Flujos principales
- **Compra:** carrito → elegir entrega y cotizar → pago incrustado de Stripe → confirmación. Detalle en [[Compra y reembolsos]].
- **Despacho:** `DESPACHADOR` o `ADMIN` abre `/despacho/pedidos`, lista las ventas (`GET /api/v1/despacho/pedidos`) y avanza cada pedido un paso (`PATCH /api/v1/despacho/pedidos/{id}/estado`). El flujo depende del tipo de entrega:
  - **Domicilio:** `Pagado` → `Preparando` → `En ruta` → `Entregado`
  - **Recojo en tienda:** `Pagado` → `Preparando` → `Listo para recoger` → `Entregado`
  - Un pedido reembolsado queda `ANULADA`.
  La pantalla permite buscar y filtrar por estado, marca los pedidos atrasados (fecha estimada vencida) y muestra el historial de cada pedido.
