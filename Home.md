# Master Tech — Frontend

Tienda en línea de tecnología con carrito, cotización de envío, pago incrustado con Stripe, reembolsos, paneles de administración y despacho de pedidos, y asistente con IA.

**Stack:** React 19 · TypeScript · Vite · React Router · Bootstrap / React-Bootstrap · Chart.js · Vitest

**Versión actual:** v3.0.0 (migración de HTML/CSS/JS a React + TypeScript, conectada al backend Spring Boot).

## Servicios
| Servicio | Local | Producción |
|---|---|---|
| Frontend (este repo) | http://localhost:5173 | https://herramientas01.onrender.com |
| [Backend Spring Boot](https://github.com/rosa2323-svg/Master-tech-backend) ([wiki](https://github.com/rosa2323-svg/Master-tech-backend/wiki)) | http://localhost:8089 | https://master-tech-backend.onrender.com |
| Asistente IA (servicio compartido, repo aparte) | http://localhost:8090/mastertech | https://bot-asitente.onrender.com/mastertech |

## Qué hace
- **Cliente:** catálogo y búsqueda, carrito, cotización de envío a domicilio o recojo en tienda (con mapa), pago con Stripe, perfil, seguimiento de pedidos, solicitud de reembolso y chat con IA.
- **Despachador:** ve pedidos, avanza su estado y resuelve reembolsos.
- **Administrador:** todo lo anterior + productos, categorías, ventas, dashboard, usuarios y configuración de envíos.

## Índice
- [[Arquitectura]]
- [[Rutas y pantallas]]
- [[Roles y permisos]]
- [[Compra y reembolsos]]
- [[Integración con backend y bot]]
- [[Configuración y ejecución local]]
- [[Despliegue]]
- [[Guía de contribución]]
