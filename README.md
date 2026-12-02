# 🖨️ Control de Impresoras Olivetti — Inventario & ServiceDesk

Aplicación web desarrollada sobre **Google Apps Script** y **Google Sheets** para la gestión integral del inventario de impresoras Olivetti (**PR2E** y **PR2E Plus**), control de puertos USB, traslados entre agencias/proveduría/correspondencia y monitoreo en tiempo real de incidencias desde el ServiceDesk.

---

## ✨ Características Principales

### 1. 📊 Panel General y Búsqueda Global
- **Búsqueda Global Instantánea:** Busca por serial, activo fijo, código, modelo, agencia u observaciones en **Agencias**, **Proveduría** y **Correspondencia** de forma simultánea (detecta si un mismo serial aparece en múltiples ubicaciones).
- **KPIs en Tiempo Real:** Total de equipos en existencia, equipos con/sin puerto USB (con porcentajes y barra de progreso) y agencias cubiertas con desglose operativo.
- **Gráficas Interactivas (Chart.js):** Distribución por modelo y proporción de puerto USB. Al hacer clic en cualquier segmento se abre un modal con las agencias asociadas y acceso directo al detalle de cada una.

### 2. 📋 Inventario de Equipos (CRUD Completo)
- **Registro, Edición y Eliminación** de impresoras con validación y control de concurrencia (`LockService`).
- **Interruptor de Estado Operativo** directamente desde la tabla (`Operativa` / `No operativa`).
- **Filtros Combinados y Chips Activos:** Búsqueda de texto con *debounce*, filtros por Agencia, Modelo, Puerto USB y Estado Operativo, ordenamiento por columnas y paginación (15 registros por página).
- **Detección de Agencias Pendientes:** Identifica automáticamente agencias registradas que aún no envían información de sus equipos.

### 3. 🏢 Resumen por Agencias
- Listado ordenado de todas las agencias con conteo de equipos, disponibilidad de USB y estado de respuesta (*Con información* / *Pendiente*).
- **Modal de Detalle por Agencia:** Tabla filtrable con las impresoras asignadas, acciones rápidas (editar, eliminar, mover) y exportación a CSV individual.

### 4. 🚚 Proveduría, Correspondencia y Traslados
- Vista segmentada para gestionar equipos en **Proveduría** y **Correspondencia** con sus propios KPIs, filtros y switches de estado.
- **Movimiento de Impresoras (`moverImpresora`):** Permite trasladar un equipo entre *Agencia*, *Proveduría* y *Correspondencia*, limpiando el origen e insertando en la primera fila disponible del destino sin dejar huecos.

### 5. 🎧 Integración de Incidencias SDK (ServiceDesk)
- Conexión automática a la hoja de cálculo del ServiceDesk (actualización cada **30 segundos**).
- Filtrado inteligente de incidencias relacionadas con **Olivetti** (excluyendo impresoras láser).
- **Filtros Avanzados:** Por texto, Agencia/Área, Analista, Canal, Semana ISO, Trimestre (`Q1`–`Q4`), Mes y ranking de **Usuarios con más incidencias**.
- **Analítica Visual:**
  - Gráfica de incidencias por agencia con **alerta automática** cuando una agencia supera el límite de 3 incidencias.
  - Gráfica de incidencias por mes y distribución por analista (con reporte detallado al hacer clic).
  - Desglose de impresoras **Configuradas** vs. **Instaladas** con modal de detalle y exportación CSV.

### 6. 🎨 Experiencia de Usuario y Utilidades
- **Modo Oscuro / Claro** persistente mediante `localStorage`.
- **Diseño Responsivo** adaptado a escritorio y dispositivos móviles.
- **Exportación a CSV** (con BOM UTF-8 compatible con Excel) e **Impresión directa**.
- Sistema de caché (`CacheService`, TTL de 30s) para optimizar los tiempos de carga.

---

## 🛠️ Tecnologías Utilizadas

- **Backend:** Google Apps Script (`SpreadsheetApp`, `CacheService`, `LockService`, `PropertiesService`, `HtmlService`).
- **Frontend:** HTML5, CSS3 (Variables CSS + Flexbox/Grid), JavaScript (ES6+).
- **Librerías:** [Chart.js](https://www.chartjs.org/) y [Font Awesome 6.4.0](https://fontawesome.com/).
- **Base de Datos:** Google Sheets.

---

## 🗂️ Estructura de las Hojas de Cálculo (Google Sheets)

### 1. Libro Principal de Inventario (`SPREADSHEET_ID`)

#### Hoja: `Hoja 2` (Inventario por Agencias)
| Columna | Campo | Descripción |
| :---: | :--- | :--- |
| **A** | Agencia | Nombre o código de la agencia / oficina |
| **B** | Serial | Número de serie de la impresora |
| **C** | Puerto USB | `SI` / `NO` / `X` / vacío |
| **D** | Modelo PR2E | Marca o texto si corresponde a PR2E |
| **E** | Modelo PR2E Plus | Marca o texto si corresponde a PR2E Plus |
| **F - H** | Observaciones | Notas concatenadas automáticamente |
| **I** | Estado | `Operativa` / `No operativa` |
| **J** | Activo Fijo | Código de activo fijo |

#### Hoja: `Proveduria` (Almacén y Correspondencia)
Contiene dos bloques en la misma hoja:

- **Proveduría (Columnas A – G):**
  `A`: Código / Activo Fijo · `B`: Serial · `C`: Puerto USB · `D`: PR2E · `E`: PR2E Plus · `F`: Estado · `G`: Observaciones
- **Correspondencia (Columnas I – O):**
  `I`: Código / Activo Fijo · `J`: Serial · `K`: Puerto USB · `L`: PR2E · `M`: PR2E Plus · `N`: Estado · `O`: Observaciones

---

### 2. Libro de ServiceDesk (`SDK_SPREADSHEET_ID`)
Lee automáticamente todas las hojas mensuales cuyo nombre contenga el mes o `2026` (ignorando hojas auxiliares como `manual*`, `valores`, `bs`, `control_migraciones`, `observaciones`):

| Columna | Campo |
| :---: | :--- |
| **A** | Fecha |
| **B** | BS |
| **C** | Nombre del usuario |
| **D** | Área / Agencia |
| **E** | Cargo |
| **F** | Incidente |
| **G** | Canal |
| **H** | Colaborador / Analista |

---

## 🚀 Instalación y Despliegue

1. **Crear proyecto en Google Apps Script:**
   - Ingresa a [script.google.com](https://script.google.com/) y crea un nuevo proyecto.
2. **Agregar los archivos:**
   - Copia el código del servidor en `Código.gs` (o `Code.gs`).
   - Crea un archivo HTML llamado `index` (`index.html`) y pega la interfaz web.
3. **Configurar los IDs de las hojas de cálculo:**
   - En `Código.gs`, configura `SPREADSHEET_ID` y `SDK_SPREADSHEET_ID` con los IDs de tus Google Sheets.
   - *(Recomendado para repositorios públicos)* Configura `SPREADSHEET_ID` desde **Configuración del proyecto → Propiedades de la secuencia de comandos** (`PropertiesService`) para no exponer IDs sensibles en el código fuente.
4. *(Opcional)* Ejecuta una vez la función `formatearHoja()` desde el editor de Apps Script para aplicar formato de encabezados e inmovilizar la primera fila y columna en `Hoja 2`.
5. **Desplegar como Aplicación Web:**
   - Haz clic en **Implementar → Nueva implementación**.
   - Selecciona el tipo **Aplicación web**.
   - Configura quién tiene acceso (por ejemplo, usuarios de tu organización o cualquier usuario con el enlace) y autoriza los permisos de Google Sheets.

---

## 📁 Estructura del Repositorio

```text
├── Código.gs       # Backend GAS: lectura, CRUD, traslados, caché y conexión SDK
├── index.html      # Frontend SPA: Dashboard, tablas, gráficas, modales y estilos
└── README.md       # Documentación del proyecto
