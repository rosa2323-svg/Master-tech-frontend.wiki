# Arquitectura

## Estructura de carpetas
```
src/
├── api/         client.ts (fetch con JWT, errores, cliente del bot) · types.ts
├── context/     AuthContext (sesión/JWT) · CatalogContext · CartContext (localStorage) · AlertContext
├── components/  Navbar, Footer, LoginModal, Chatbot, ProductCard, ProductGrid,
│                ProtectedRoute, Layout, AdminLayout, DespachoLayout,
│                PasswordInput, SortableTh
├── pages/       Home, Category, Search, ProductDetail, Cart, PagoConfirmar,
│                Register, Profile, Nosotros, Mision, Terminos
├── pages/admin/ Productos, Categorias, Ventas, Dashboard, Usuarios, Despacho
├── styles/      estilos.css · admin.css · chatbot.css
└── utils/       format.ts · categorias.ts
```

## Piezas clave
- **`api/client.ts`:** única puerta de salida a la red. `api` habla con Spring; `bot` habla con el asistente. Si Spring responde 401 con un token guardado, se cierra la sesión.
- **Contextos:** estado global sin librerías extra. El carrito vive en `localStorage`; el token también (`mastertech_token`).
- **`ProtectedRoute`:** exige sesión; con `soloAdmin` exige rol `ADMIN`; con `roles={[...]}` exige que el rol del usuario esté en la lista (así `/despacho` admite `DESPACHADOR` y `ADMIN`). Si no cumple, redirige a `/`.
- **`Layout`:** navbar, footer y el chat flotante en todas las páginas de la tienda. `AdminLayout` para `/admin` y `DespachoLayout` para `/despacho`. El `Navbar` muestra el acceso al panel que corresponde al rol de la sesión.

## Flujo de compra
Carrito (navegador) → `POST /api/v1/pedidos/checkout` (el servidor valida precios y stock) → Stripe Checkout → `/pago/confirmar` → `POST /api/v1/pedidos/confirmar` (registra la venta y descuenta stock).

## Flujo de despacho
El rol `DESPACHADOR` (o `ADMIN`) abre `/despacho/pedidos`, ve las ventas con `GET /api/v1/despacho/pedidos` y avanza cada pedido un paso con `PATCH /api/v1/despacho/pedidos/{id}/estado`:

`Pagado` → `Preparando` → `Despachado` → `Entregado`

La pantalla permite buscar y filtrar por estado.