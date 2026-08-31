# Distribuidora Andina S.A. — Dashboard Comercial y de Logística

Proyecto de Power BI construido como caso integrador de un curso end-to-end (Discovery →
Requerimientos → Modelo de datos → Reporte). Todo el caso —empresa, personas y datos— es
**ficticio**.

## 1. Contexto de negocio

**Distribuidora Andina S.A.** es una distribuidora mayorista de alimentos y bebidas a
comercios de cercanía (kioscos, almacenes de barrio, autoservicios) en la región de Cuyo
(Mendoza y San Juan). Cuenta con una fuerza de ventas por zona, un depósito central y
reparto propio + tercerizado.

### Personas de la reunión de relevamiento

| Nombre | Rol | Aporte |
|---|---|---|
| Sofía Herrera | Data Analyst | Lleva el Discovery |
| Martín Rossi | Gerente Comercial | Pidió el tablero, patrocinador del proyecto |
| Carolina Núñez | Supervisora de Ventas | Usuaria diaria e intensiva; dueña real del dato |
| Diego Ferreyra | Encargado de Depósito y Logística | Aporta stock y entregas |

### Objetivos de negocio identificados

**Explícitos** (dichos en la reunión):
1. Que los vendedores lleguen a la meta de ventas.
2. Controlar el stock (evitar quiebres de alta rotación y sobrestock).
3. Mejorar el cumplimiento de entregas.

**Implícitos** (interpretación del equipo, a validar con el cliente):
4. Eliminar la consolidación manual (~1 hora diaria de Carolina, con errores de copiado).
5. Adelantar el momento de la decisión (detectar desvíos antes de fin de mes).
6. Retener clientes en riesgo por atrasos de entrega recurrentes.

### Fuentes de datos

| Fuente | Contenido | Estado |
|---|---|---|
| ERP "Gestión" (SQL Server) | Pedidos, clientes, ventas por vendedor, stock, vendedores | Confirmada, fuente principal |
| Planilla Excel de metas | Meta mensual por vendedor, carga manual | Confirmada |
| CSV de ruteo (tercerizado) | Estados de entrega | Confirmada, con riesgo de cruce (ver pendientes) |

> El documento de requerimientos deja explícitamente marcados varios puntos como
> **[PENDIENTE DE CONFIRMAR]** en vez de asumirlos (frecuencia de actualización, criterio de
> "alta rotación", meta de % de entregas a tiempo, viabilidad del cruce ERP↔CSV, etc.). El
> detalle completo está en `02_-_Requerimientos_Funcionales_Distribuidora_Andina.txt`.

## 2. Priorización MVP vs. Fase 2

Resumen de `03_-_Priorizacion_MVP_Distribuidora_Andina.txt` — el MVP se apoya casi
enteramente en el eje de **ventas**, porque los ejes de stock y entregas dependen de
definiciones de negocio aún abiertas.

**MVP (debe tener):** ventas contra meta por vendedor, cruce automático planilla de
metas↔ERP, semáforo de cumplimiento con margen de reacción, filtro por vendedor y por zona,
drill al detalle, vista de productos con stock en cero, comparación interanual (condicional
a 24 meses de histórico).

**Fase 2 (podría tener):** eje completo de entregas (% a tiempo, atrasados), ranking de
rotación y alertas de quiebre, sobrestock, separación en tablero ejecutivo/operativo,
actualización en vivo, filtros por producto/cliente, permisos por rol.

## 3. KPIs

Tabla completa en `04_-_KPIs_Distribuidora_Andina.txt`. De 15 KPIs candidatos, 6 son
construibles sin resolver ninguna definición pendiente (mayormente del eje de ventas). Se
clasifican además en **KPIs de resultado** (qué logramos — vista ejecutiva) y **KPIs de
proceso** (sobre qué actuar ahora — vista operativa).

## 4. Modelo de datos (esquema estrella)

Definido en `esquema_modelo_andina.txt`, implementado en `Andina.SemanticModel/`.

```
Fact_Ventas    — grano: línea de pedido
Fact_Entregas  — grano: una entrega = un pedido
Fact_Metas     — grano: vendedor × mes
Fact_Stock     — grano: producto (foto actual, sin historial)

Dim_Calendario — tabla de fechas (marcada como tal)
Dim_Vendedor   — incluye Zona
Dim_Cliente    — incluye Tipo_Comercio y Zona_Cliente
Dim_Producto   — incluye Flag_Alta_Rotacion, Flag_Descontinuado
Dim_Estado_Entrega — incluye Computa_OTD, Es_A_Tiempo
```

Relaciones 1→* en un solo sentido desde cada dimensión hacia los hechos. Deliberadamente
**no** se relaciona `Dim_Calendario` con `Fact_Metas` (distinto grano) ni con `Fact_Stock`
(foto sin fecha).

Número de control para validar el modelo: **facturación total = 7.700.600** (19 meses,
06/01/2025 → 20/07/2026).

### Medidas DAX (`Andina.SemanticModel/definition/tables/Metricas.tmdl`)

Medidas base: `Ventas`, `Unidades vendidas`, `Pedidos`, `Ticket Promedio`. Sobre esa base se
construyen medidas de meta y cumplimiento (`% Cumplimiento`, `Desvio contra meta`,
`Proyeccion cierre`), inteligencia de tiempo (`Ventas ano anterior`, `Variacion
interanual`), stock (`Productos sin stock`, `Quiebres en alta rotacion`) y entregas
(`% Entregas a tiempo`, `Entregas pendientes`, `Demora promedio dias`), además de medidas de
estado para semáforos (`Estado proyeccion*`, `Estado quiebres*`, `Estado entregas*`, etc.).

## 5. Reporte (`Andina.Report/`)

Páginas actuales del `.pbip`:
- **Comercial** — vista de ventas/metas.
- **Resumen Comercial** — página con tarjetas KPI, evolución de ventas y detalle por
  vendedor/categoría.
- **Cinematográfico** — página de presentación/demo.

## 6. Estructura del repositorio

```
Andina.pbip                                Proyecto Power BI (PBIP) — punto de entrada
Andina.Report/                             Definición del reporte (páginas, visuales) en JSON/PBIR
Andina.SemanticModel/                      Modelo semántico (tablas, relaciones, medidas) en TMDL
Andina.pbix                                Binario compilado (ignorado por git, ver .gitignore)

00 - Ficha del caso ficticio...            Ficha del caso y personajes
01 - Transcripcion reunion (cruda)         Insumo crudo del Discovery
02_-_Requerimientos_Funcionales...         Requerimientos funcionales (con pendientes marcados)
03_-_Priorizacion_MVP...                   Priorización MVP vs. Fase 2
04_-_KPIs_Distribuidora_Andina             Objetivos de negocio y tabla de KPIs
Minuta_Relevamiento_Distribuidora_Andina.docx  Minuta formal de la reunión
Documentacion_BD_Andina.pdf                Documentación de la base de datos origen (SQL Server)
Modelo_Datos_PowerBI_Distribuidora_Andina.pdf  Modelo de datos de Power BI
esquema_modelo_andina.txt                  Esquema estrella y relaciones (fuente de este README)
medidas_dax_y_prompts.txt                  Medidas DAX de referencia y prompts de trabajo
Mockup.png / MockupCGPT.jpeg               Mockups de referencia visual del tablero
```

## 7. Cómo trabajar con el proyecto PBIP

1. Power BI Desktop → habilitar en *Opciones → Características de vista previa*: "Power BI
   Project (.pbip) save option" y "Store reports using enhanced metadata format (PBIR)".
2. Abrir `Andina.pbip` desde una ruta local corta (sin OneDrive/SharePoint/Drive de por
   medio) para evitar conflictos de sincronización con git.
3. **Cerrar Power BI Desktop antes de editar los archivos del proyecto por fuera de la
   app** (por ejemplo con Claude Code): Desktop no detecta cambios externos y los
   sobrescribe al guardar.
4. Después de cada cambio relevante, confirmar contra el número de control
   (facturación total = 7.700.600) antes de commitear.

## 8. Versionado

Este repositorio versiona el proyecto en su formato **PBIP** (texto: JSON/PBIR + TMDL),
que es diffeable y mergeable con git. El `.pbix` no se versiona porque es un artefacto
binario derivado — se regenera abriendo el `.pbip` en Power BI Desktop. El historial de
commits documenta la evolución del modelo semántico y del reporte a lo largo del curso.
