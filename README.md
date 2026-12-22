# 📦 BoxStore — Control Interno e Inventario para Comercios en Venezuela

> 🚀 **Estado del proyecto:** Versión 1.0.52 en producción / MVP operativo avanzado con soporte multi-tienda, offline-first, sincronización en la nube y tres modos especializados de operación (**BoxStore**, **MicroBox** y **BoxServices**).

**BoxStore** es una plataforma SaaS integral y aplicación web progresiva (PWA / Android / Windows) diseñada específicamente para bodegas, abastos, minimarkets, microtiendas y negocios de servicios (talleres, autolavados, peluquerías y oficios) en Venezuela. Permite llevar el control absoluto y en tiempo real del punto de venta, inventario multimoneda, cuentas por cobrar, gastos, proveedores y servicios de forma intuitiva, rápida y sin enredos contables.

---

## 🌟 Resumen Completo: ¿Qué puede hacer BoxStore?

BoxStore centraliza todas las operaciones diarias del comercio minorista y de servicios en un ecosistema moderno y robusto, adaptándose a través de sus tres modos de operación:

### 1. 💱 Caja Rápida / Punto de Venta (POS) Multimoneda
* **Cobros Simultáneos:** Recibe pagos en Dólares (USD) en efectivo, Bolívares (Bs.) en efectivo, Pago Móvil, Punto de Venta (POS bancario), Transferencias, Zelle, Binance/Crypto o Cuentas por Cobrar (Fiados).
* **Tasa Oficial BCV:** Sincronización automática con la tasa oficial del Banco Central de Venezuela para cálculos precisos de conversión y vueltos en la moneda que elija el cliente.
* **Venta por Peso / Balanza:** Integración para artículos vendidos por peso (`ScaleWeightModal`).
* **Servicio Personalizado (Modo BoxServices):** Cobro directo de trabajos puntuales o servicios libres con descripción, precio y la opción de guardarlos automáticamente en el catálogo de servicios (`sinControlStock: true`) sin tocar el inventario físico de productos.
* **Arqueo de Caja (Cierre):** Cuadre de caja diario con conteo físico de billetes/monedas y control de efectivo esperado vs. real.
* **Redondeo controlado:** tolerancias de `±0.10 USD` / `±200 Bs` para registrar faltantes o sobrantes mínimos sin bloquear el cobro, conciliados en reportes y arqueos.
* **Historial y Anulación:** Consulta de tickets anteriores, reimpresión y anulación controlada de ventas.

### 2. 📊 Inventario Inteligente, Catálogo y Presentaciones
* **Semáforo de Stock:** Alertas visuales automáticas para productos con stock saludable, por agotarse, agotados o próximos a vencer.
* **Asistente de Alta de Productos:** Carga guiada con soporte para lector de códigos de barras, precarga desde el **Catálogo Maestro de Venezuela**, búsqueda inteligente de imágenes por IA (Gemini Vision) y selector de categoría/subcategoría con creación inline.
* **Presentaciones Múltiples:** Soporte para empaques (unidades, bultos, cajas, docenas) con cálculo automático de equivalencias y costos unitarios.
* **Listas de Reabastecimiento:** Generación automática de listas de compra para reponer mercancía faltante (`RestockListModal`).
* **Precios y Márgenes:** Asignación rápida de precios en USD/Bs. y control de márgenes de ganancia.

### 3. 📒 Control de Fiados y Cuentas por Cobrar
* **Cartera de Clientes y Clientes Frecuentes (BoxServices):** Registro de clientes, límites de crédito, saldos pendientes y, en el modo servicios, bitácora de vehículos/equipos con notas fechadas y autor.
* **Abonos y Liquidación:** Registro de pagos parciales (abonos) y abono total de deudas.
* **Aplicación FIFO de abonos:** cada abono se aplica al cargo más antiguo y se distingue el cobro del mismo día de la recuperación de deuda anterior.
* **Anulación controlada de cargos y abonos:** Dueño y Encargado anulan directamente con motivo; los demás empleados envían una solicitud que el Encargado o el Dueño aprueban en tiempo real. Cada reversión ajusta la deuda, la caja y queda en el libro append-only de auditoría; el Cajero ve el estado de su solicitud (Pendiente/Aprobada/Rechazada) junto al movimiento.
* **Fechas límite de fiado:** `dias_credito_default` por cliente (0–365) para derivar la fecha límite de cada cargo cuando no se indica; estados **Vence hoy** / **Vencido** y avisos operativos.
* **Alerta persistente de doble fiado:** si dos ventas fiadas parecidas entran tras una sincronización offline, el Dueño/Encargado puede **Confirmar ambas ("Mantener ambos", persistente)** o **Anular duplicada**. La anulación es idempotente y no descuenta dos veces el saldo.
* **Recordatorios por WhatsApp:** Envío directo de estados de cuenta actualizados y comprobantes internos de venta o abono a los clientes mediante enlaces automatizados de WhatsApp.

### 4. 💸 Gastos Operativos y Proveedores
* **Gastos multi-ítem:** Registro de salidas de dinero por servicios, alquileres, proveedores o caja chica en USD y Bs., con opción de descontar **uno o varios productos** del inventario en una sola operación y cálculo automático del monto sugerido por costo unitario (no por precio de venta).
* **Anulación auditada:** los gastos se anulan con motivo y reversión de stock; Dueño y Encargado pueden hacerlo y cada anulación queda registrada en `anulaciones` con **autor y rol** (la vista muestra "Anulado por {nombre} ({rol})"). Los gastos anulados se excluyen de caja y reportes.
* **Gestión de Proveedores:** Administración de contactos y recepción de mercancía (`RecepcionMercanciaModal`) con actualización directa de costos e inventario; incluye lotes cárnicos (vaca en pie/canal) cuando la tienda tiene habilitado el modo carnicería.
* **Calculadora de merma:** en Inventario se estima la merma por peso (kg) o unidad, su pérdida en USD/Bs y el nuevo stock antes de aplicarla; el producto se elige con un buscador (lupa) y la merma aplicada se refleja en Reportes.

### 5. 📈 Reportes, Kardex y Consejero Inteligente
* **Análisis Financiero:** Reportes detallados de ventas, utilidad bruta, métodos de pago más utilizados y productos estrella. Exportación de resumen a CSV (BOM UTF-8 + `;`).
* **Fiados separados:** el reporte distingue el fiado cobrado el mismo día (afecta utilidad del período) de la recuperación de deuda anterior (suma caja, no utilidad).
* **Kardex / Movimientos (Plan Pro, Fase A + Fase B):** movimiento por producto derivado de ventas y anulaciones, fusionado con movimientos reales persistidos (`movimientos_inventario`: compras, recepciones, desglose cárnico, merma y ajustes), con exportación CSV y XLSX. Cada producto se marca como **Real (Persistido)** o **Estimado (Pre-Fase B)**.
* **Consejero Inteligente:** Alertas y sugerencias automáticas ante situaciones críticas (gastos elevados frente a ganancias, productos estrella con stock bajo, y fiados con más de 15 días sin abonos).

### 6. 👥 Equipo, Permisos y Notificaciones Operativas
* **Roles y Permisos Granulares:** Asignación de roles flexibles (**Dueño**, **Encargado**, **Auditor**, **Cajero**, **Almacenista** y perfil combinado Cajero + Almacenista). El Encargado puede gestionar operaciones y asignar precio/costo inicial a productos en 0; el Auditor tiene acceso de lectura a reportes e inventario. Kardex, Encargado y Auditor are exclusivos del **Plan Pro**.
* **Notificaciones Operativas Internas:** Campana de avisos, centro operativo y banner superior para aprobaciones de anulación de venta/fiado y alertas de fiado vencido/vence hoy, con sonido sintetizado y persistencia por tienda/usuario.
* **Aislamiento por Tienda y Modo Demo:** Separación estricta de datos entre comercios y Modo Demo aislado de producción con selector de modalidad en Súper Admin.
* **Bóveda Offline y Autenticación:** Seguridad con Supabase Auth y encriptación local robusta.

### 7. 🎓 Academia Administrativa
* Guías prácticas y consejos de educación financiera, manejo de márgenes y rotación de mostrador en lenguaje sencillo para comerciantes venezolanos.

### 8. 🌐 Arquitectura Offline-First y Multiplataforma
* **Funcionamiento sin Internet:** Opera 100% offline gracias a un snapshot local en IndexedDB y `localStorage`.
* **Sincronización en la Nube:** Sincronización automática de operaciones con Supabase en cuanto se restablece la conexión.
* **Multiplataforma:** Disponible como Web/PWA, app de escritorio para Windows (Electron) y aplicación móvil para Android (Capacitor).

---

## 🗺️ Hoja de Ruta
Consulta el plan detallado de ingeniería, estado de tareas y requerimientos futuros en [`ROADMAP.md`](./ROADMAP.md).

## 📚 Documentación Técnica y de Usuario
* [`docs/manual/README.md`](./docs/manual/README.md): kit del manual de usuario (completo y resumen operativo) para Dueños y empleados, incluido el capítulo de notificaciones operativas.
* [`arquitectura.md`](./arquitectura.md): arquitectura, módulos, servicios y decisiones técnicas.
* [`docs/desarrollo/guia-modulos.md`](./docs/desarrollo/guia-modulos.md): guía rápida de archivos y flujos por módulo.
* [`docs/sql/README.md`](./docs/sql/README.md): orden de migraciones SQL y scripts validados en Supabase.

## ⚖️ Aviso Legal
BoxStore funciona exclusivamente como **Software de Control Interno Administrativo**. Los comprobantes y reportes generados son de uso interno y **no sustituyen la facturación fiscal** exigida por el SENIAT (incluye rótulo legal visible en recibos y reportes).

## 🛠️ Stack Tecnológico
* **Frontend:** React + TypeScript + Vite + Tailwind CSS + Lucide Icons + Motion
* **Backend & Base de Datos:** Node.js / Express (`server.ts`), Serverless API (`api/`), Supabase (PostgreSQL + Auth + Realtime)
* **Inteligencia Artificial:** `@google/genai` (Gemini Vision para análisis de facturas y búsqueda de imágenes)
* **Monitoreo y Observabilidad:** Sentry (`@sentry/react`) con Session Replay y contexto por tienda
* **Multiplataforma:** Capacitor (Android) & Electron (Windows)

## ⚙️ Configuración y Variables de Entorno

1. Copia `.env.example` como `.env`.
2. Configura las variables obligatorias de Supabase, Gemini e incluye `VITE_SENTRY_DSN` para el monitoreo de errores en producción.
3. El archivo `.npmrc` (`legacy-peer-deps=true`) asegura la compatibilidad de dependencias durante los builds en Vercel y pipelines de CI.
