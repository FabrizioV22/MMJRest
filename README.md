# MMJRest — ERP Gastronómico Multi-Sede

![React](https://img.shields.io/badge/React-19-20232A?style=flat&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_%2B_RLS-3ECF8E?style=flat&logo=supabase&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-BI_Analytics-22B5BF?style=flat)

Aplicación web SPA **mobile-first** diseñada para la gestión operativa integral de restaurantes multi-sede: control de inventario con Kardex transaccional, cuadre de caja con arqueo ciego, analítica financiera gerencial, control de asistencia RRHH con geocerca GPS y seguridad basada en roles (**RBAC**) directamente sobre PostgreSQL.

> **Nota:** Este repositorio corresponde a la versión de **portafolio / CV** (sin credenciales, sin datos operativos reales y sin la capa comercial privada). La evolución productiva con toma de pedidos POS en sala, pantalla de cocina (KDS), impresión térmica ESC/POS y facturación electrónica SUNAT se mantiene en un repositorio privado independiente.

---

## Módulos Principales

- **Autenticación y RBAC Multi-Sede:** Arreglo de roles (`ADMIN`, `MESERO`, `ALMACEN`, `PENDIENTE`), vistas dedicadas para cuentas pendientes o suspendidas, redirección automática según rol y aislamiento total por sede mediante políticas **Row Level Security (RLS)** y funciones `SECURITY DEFINER`.
- **Inventario y Kardex Transaccional:** Jerarquía *Áreas → Categorías → Productos*, stock independiente por sede, papelera lógica con consulta de historial y RPC PostgreSQL (`registrar_movimiento`) con bloqueo de fila `FOR UPDATE` para prevenir condiciones de carrera.
- **Cuadre de Caja Operativo:** Interfaz en 3 paneles (*Efectivo por denominación*, *Flujos digitales Yape/Plin/Visa/Transferencia* y *Cierre con Arqueo Ciego*), persistencia local de borradores y cierre transaccional en base de datos (`rpc_cerrar_caja_turno`).
- **Finanzas & BI Gerencial:** Dashboard consolidado o filtrado por sede y rango de fechas, gráficos interactivos con Recharts (con manejo inmutable de datos) e historial inmutable de cierres con diferencias de caja.
- **Control de Asistencia y Turnos (RRHH):** Zona horaria estricta `America/Lima` (UTC-5), matriz semanal visual de turnos, supervisión diaria en vivo, justificaciones, exportación CSV (UTF-8 BOM) y marcación dual (*terminal en sede* o *móvil con geocerca GPS Haversine ≤ 100 m* y consentimiento de privacidad).
- **UX Móvil & Tolerancia a Fallos:** Navegación inferior estándar de 5 pestañas con Bottom Sheet (*Más*), modales portaleados (`createPortal`) sin conflictos de apilamiento, `ErrorBoundary` por módulo y code-splitting en Vite.

---

## Arquitectura

```mermaid
flowchart LR
    U["Usuario (Móvil / Desktop)"] --> R["React 19 + Router v7 (RBAC)"]
    R --> C["Contextos (Auth, Sede, Toast)"]
    C --> S["Capa de Servicios (services/)"]
    S --> SB["Supabase Auth & PostgREST"]
    SB --> DB[("PostgreSQL 15+ (RLS + RPCs FOR UPDATE)")]
```

### Estructura del proyecto

```text
src/
├── components/   # Layout responsive, ErrorBoundary, Toast
├── config/       # Enrutamiento centralizado y permisos por rol (navigation.jsx)
├── context/      # AuthContext, SedeContext, ToastContext
├── features/     # Módulos por dominio: Auth, Dashboard, Catalog, Caja, Finanzas, Asistencia, Users
├── lib/          # Cliente Supabase
├── services/     # Acceso a datos desacoplado de la UI
└── utils/        # Zona horaria America/Lima (dateUtils) y cálculo geodésico Haversine (geolocation)
```

---

## Instalación Local

### Requisitos
- **Node.js 22+** (compatible con Vite 8)
- Un proyecto propio de **Supabase** (PostgreSQL + Auth)

### Pasos

1. Clonar el repositorio e instalar dependencias:
   ```bash
   git clone https://github.com/FabrizioV22/MMJRest.git
   cd MMJRest
   npm install
   ```

2. Configurar variables de entorno:
   ```bash
   cp .env.example .env
   ```
   Completa `.env` con la URL y la `anon key` de tu proyecto Supabase:
   ```env
   VITE_SUPABASE_URL=https://tu-proyecto.supabase.co
   VITE_SUPABASE_ANON_KEY=tu-anon-key
   ```

3. Ejecutar en desarrollo o compilar para producción:
   ```bash
   npm run dev     # Servidor local de desarrollo
   npm run lint    # Análisis estático (oxlint)
   npm run build   # Build optimizado en dist/
   ```

---

## Despliegue

El repositorio incluye configuración lista para hosting estático SPA en **Cloudflare Workers Static Assets** (`wrangler.jsonc`) y **Vercel** (`vercel.json`).

---

## Decisiones Técnicas Destacadas

- **Concurrencia segura:** Los ajustes de stock y cierres de caja se ejecutan en funciones PostgreSQL `SECURITY DEFINER` con `FOR UPDATE` en lugar de confiar en cálculos desde el cliente.
- **Integridad de fechas:** Todas las operaciones de asistencia y reportes usan `America/Lima` (UTC-5) para evitar desfases por zona horaria del dispositivo.
- **Seguridad en profundidad:** El frontend usa únicamente la clave pública (`VITE_SUPABASE_ANON_KEY`); la autorización real vive en las políticas RLS por rol y sede.

---

## Autor

Desarrollado por **Fabrizio Valerio** — Portafolio técnico.
