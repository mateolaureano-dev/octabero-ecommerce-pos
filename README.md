# Octabero · Tienda online, panel de gestión y punto de venta

Sistema completo para una tienda de ropa urbana: **tienda online**, **panel de administración** y **caja (punto de venta) que funciona sin internet**.
Lo desarrollé de punta a punta como freelance, desde las reuniones con el cliente hasta la puesta en producción y la capacitación.

**Tienda en producción:** [octabero.com](https://octabero.com)

![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?logo=firebase&logoColor=white)
![Google Cloud Run](https://img.shields.io/badge/Cloud_Run-4285F4?logo=googlecloud&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?logo=vitest&logoColor=white)

<p>
  <img src="img/escritorio.png" alt="Tienda Octabero en escritorio" width="68%">
  <img src="img/movil.png" alt="Tienda Octabero en el celular" width="28%">
</p>

> 🔒 El código es privado porque pertenece al cliente. Acá documento el proyecto y puedo mostrar el código en una entrevista.

## El problema

La tienda tenía su catálogo en planillas y necesitaba una tienda online propia, recibir pedidos ordenados y una caja para el local que no dependiera de la conexión a internet.

## Mi rol

- Relevamiento con el dueño: cómo vende, cómo cobra y qué referencias le gustaban.
- Diseño de la tienda, del panel y del modelo de datos.
- Carga inicial del catálogo a partir de las planillas del cliente.
- Desarrollo, pruebas, dominio propio, despliegue y capacitación del equipo.
- Soporte y mejoras continuas después del lanzamiento.

## Qué hace

**Tienda online**
- Catálogo con buscador y categorías; el talle se elige desde la tarjeta del producto.
- Carrito con retiro o envío, envío gratis desde cierto monto y descuentos por pago en efectivo o transferencia.
- El pedido se genera con un código único y se envía por WhatsApp.

**Panel de administración**
- Inicio con indicadores y gráficos de ventas.
- Pedidos, productos (con edición rápida de stock), categorías, configuración y equipo con roles (dueño, administrador, vendedor).
- Quitado automático del fondo de las fotos de producto.
- Etiquetas con código QR y código de barras, en hoja A4 o en impresora Bluetooth de etiquetas.

**Caja (punto de venta)**
- Venta escaneando el QR con la cámara, con pistola de código de barras o con búsqueda manual.
- Pago mixto, devoluciones y cambios de talle, cierre de caja diario y tickets.
- **Funciona sin internet** (service worker) para no frenar las ventas en el local.

## Stack

- **Frontend:** React 19, Vite, React Router, Recharts, CSS con variables (tema claro y oscuro).
- **Backend:** Firebase (Firestore, Authentication con Identity Platform, Hosting con 2 sitios, App Check) y Cloud Functions en Node.js 22.
- **Servicio de imágenes:** Python en Google Cloud Run (modelo ONNX para quitar fondos y conversión de fotos HEIC).
- **Hardware:** impresión por Bluetooth y lectura de QR y códigos de barras desde el navegador.

## Arquitectura

```mermaid
flowchart LR
    C[Cliente] --> T[Tienda]
    T -->|crear pedido| F[Cloud Function<br/>valida precio y stock]
    F --> DB[(Firestore)]
    F --> W[Pedido por WhatsApp]
    S[Equipo] --> P[Panel + Caja offline]
    P --> DB
    P -->|fotos| R[Cloud Run<br/>quitar fondo]
```

## Seguridad

- **Panel protegido** con inicio de sesión de Google, **segundo factor (TOTP)** y roles por usuario.
- **Pedidos creados solo en servidor:** la función vuelve a leer precios y stock del catálogo, así que el navegador no puede alterar montos.
- **App Check** con tokens de un solo uso, validación de cada dato y límite de pedidos por IP.
- **Reglas de Firestore estrictas:** cada colección acepta solo sus campos.
- **Encabezados de seguridad** (CSP y otros) por sitio.
- **Servicio de imágenes endurecido:** verifica la sesión, limita tamaño y tipo de archivo y corre sin privilegios.
- **Backups semanales** de la base de datos.

## Calidad

- 28 archivos de tests unitarios con Vitest, tests de reglas de seguridad sobre el emulador y tests del servicio en Python.
- Emuladores de Firebase con datos de demo para probar todo localmente antes de publicar.

## Desarrollo asistido por IA

Desarrollado con **Claude Code** y un `CLAUDE.md` detallado (arquitectura, reglas de seguridad, registro de cambios y pendientes del cliente) que mantiene el contexto entre sesiones. Cada cambio lo reviso y lo pruebo antes de publicarlo.

## Resultado

Tienda en producción desde noviembre de 2026 con dominio propio; la caja funciona en el local desde fines de ese mes.

---

**Mateo Laureano Hernández** · Desarrollador Full Stack · [GitHub](https://github.com/mateolaureano-dev) · [tomcomsoftware.com](https://tomcomsoftware.com)
