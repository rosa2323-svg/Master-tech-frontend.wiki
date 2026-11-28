Cómo funciona de punta a punta lo que el cliente hace desde el carrito hasta, si hace falta, pedir su dinero de vuelta. La lógica de negocio vive en el backend; ver su [wiki](https://github.com/rosa2323-svg/Master-tech-backend/wiki).

## 1. Elegir entrega y cotizar (`/carrito`)
Componentes: `EntregaPedido` (selector), `EntregaDomicilio`, `EntregaRecojo`, `MapaEntrega` y `ResumenCotizacion`.

| Opción | Qué hace el front | Endpoint |
|---|---|---|
| **Domicilio** | El cliente busca su dirección (autocompletado) o coloca un pin en el mapa; el front pide la cotización | `GET /api/v1/pedidos/direcciones/{disponible,sugerencias,detalle,inversa}` y `POST /api/v1/pedidos/cotizar` |
| **Recojo en tienda** | Lista las sedes que permiten recojo | `GET /api/v1/pedidos/puntos-recojo` + `POST /api/v1/pedidos/cotizar` |

La cotización devuelve la sede que atiende, el costo de envío (puede ser gratis según el monto) y el rango de fechas estimadas de entrega. Si la dirección queda fuera de cobertura, el resumen lo avisa y el botón de pagar queda deshabilitado.

- El **mapa con pin** necesita `VITE_GOOGLE_MAPS_BROWSER_KEY`. Sin ella no se muestra el mapa, pero el buscador de direcciones sigue funcionando (si el backend tiene su clave de servidor).
- El front solo manda ids y cantidades del carrito; **precios y stock los valida siempre el backend**.

## 2. Pago incrustado (`/pago`)
1. `POST /api/v1/pedidos/checkout` crea la sesión de Stripe y devuelve `clientSecret`, `publishableKey` y `expiraEn`.
2. El front navega a `/pago` con esos datos (no se puede abrir directo: sin datos redirige a `/carrito`).
3. `utils/stripe.ts` carga Stripe.js desde su CDN y monta el formulario dentro de la página, con una **cuenta regresiva** (por defecto 30 minutos). Al vencer, el formulario se destruye y se invita a volver al carrito.
4. Stripe solo admite un pago incrustado a la vez; el front destruye el anterior antes de crear otro.

## 3. Confirmación (`/pago/confirmar`)
Al terminar el pago, Stripe vuelve a `/pago/confirmar?session_id=...` y el front llama `POST /api/v1/pedidos/confirmar`. La venta se registra una sola vez aunque además llegue el aviso (webhook) de Stripe: el backend es idempotente. Si el cliente cierra la pestaña antes de volver, el webhook registra la venta igual.

## 4. Seguimiento (`/perfil`)
El cliente ve sus pedidos (`GET /api/v1/me/pedidos`) y, con `HistorialPedido`, la línea de tiempo de cada uno (`GET /api/v1/me/pedidos/{id}/seguimiento`).

## 5. Reembolsos
- **Cliente:** en `/perfil` pide el reembolso de un pedido con un motivo de **mínimo 5 caracteres** (`POST /api/v1/me/pedidos/{id}/reembolso`) y ve el estado de sus solicitudes (`GET /api/v1/me/reembolsos`).
- **Despachador o admin:** en `/despacho/reembolsos` o `/admin/reembolsos` aprueba o rechaza (`POST /api/v1/reembolsos/{id}/aprobar` o `/rechazar`). La nota es opcional al aprobar y **obligatoria al rechazar** (máx. 255 caracteres).
- Reglas (las aplica el backend): solo se reembolsa el **pedido completo** (productos + envío) y **solo en `Pagado` o `Preparando`**. Al aprobar, se devuelve el dinero en Stripe, vuelve el stock y el pedido pasa a `ANULADA`.

## Administración de envíos (`/admin/envios`)
Tres pestañas: **Sedes** (almacenes y si permiten recojo), **Tarifas** (tramos de distancia con costo, envío gratis desde cierto monto y días de entrega; no pueden superponerse y la pantalla avisa de los huecos sin cubrir) y **Calendario** (hora de corte, días de preparación y feriados). Ver [[Rutas y pantallas]].
