## Estructura de carpetas
```
src/
├── api/         client.ts (fetch con JWT, errores, cliente del bot) · types.ts
├── context/     AuthContext (sesión/JWT) · CatalogContext · CartContext (localStorage) · AlertContext
├── components/  Navbar, Footer, LoginModal, Chatbot, ProductCard, ProductGrid,
│                ProtectedRoute, Layout, AdminLayout, PasswordInput, SortableTh
├── pages/       Home, Category, Search, ProductDetail, Cart, PagoConfirmar,
│                Register, Profile, Nosotros, Mision, Terminos
├── pages/admin/ Productos, Categorias, Ventas, Dashboard, Usuarios
├── styles/      estilos.css · admin.css · chatbot.css
└── utils/       format.ts · categorias.ts
```

## Piezas clave
- **`api/client.ts`:** única puerta de salida a la red. `api` habla con Spring; `bot` habla con el asistente. Si Spring responde 401 con un token guardado, se cierra la sesión.
- **Contextos:** estado global sin librerías extra. El carrito vive en `localStorage`; el token también (`mastertech_token`).
- **`ProtectedRoute`:** exige sesión; con `soloAdmin` exige rol `ADMIN`.
- **`Layout`:** navbar, footer y el chat flotante en todas las páginas de la tienda. `AdminLayout` para `/admin`.

## Flujo de compra
Carrito (navegador) → `POST /api/v1/pedidos/checkout` (el servidor valida precios y stock) → Stripe Checkout → `/pago/confirmar` → `POST /api/v1/pedidos/confirmar` (registra la venta y descuenta stock).