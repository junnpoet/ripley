# DISEÑO DEL DASHBOARD ANALÍTICO Y CATÁLOGO DE MEDIDAS DAX — RIPLEY BI

**Proyecto:** *Modelo de Inteligencia de Negocios para el análisis y optimización de la gestión de ventas y afluencia en horas pico de la empresa comercial Ripley*  
**Herramienta:** Power BI Web (Modelo Semántico Kimball — Constelación de Hechos)  
**Período de Datos:** Campaña Comercial Julio 2026 (31 días, 3 sedes: Jockey Plaza, San Miguel, Mall Aventura Arequipa)

Este documento define la arquitectura completa del dashboard en Power BI: **qué páginas, filtros, tarjetas KPI, gráficos y medidas DAX** se implementarán. Cada elemento está explícitamente vinculado a una **pregunta de negocio** derivada de [PROYECT.md](PROYECT.md) y validada contra las columnas reales del modelo semántico documentado en [PROCESO_ETL.md](PROCESO_ETL.md).

---

## 1. Arquitectura General del Dashboard

El reporte se divide en **3 páginas** para mantener baja carga cognitiva y respetar las reglas de filtrado de la Constelación de Hechos:

| Página | Audiencia Principal | Pregunta Rectora | Tablas de Hechos Usadas |
| :--- | :--- | :--- | :--- |
| **1. Resumen Ejecutivo: Afluencia y Conversión** | Gerencia de Tienda / Dirección Comercial | *¿Dónde y cuándo perdemos ventas por saturación en horas pico, y cuánto dinero representa esa brecha?* | `FACT_VENTAS` + `FACT_AFLUENCIA_TIENDA` |
| **2. Operación en Cajas y Capacidad** | Jefatura de Operaciones / Supervisores de Caja | *¿Cómo se degrada la velocidad de atención al subir el aforo y cómo debemos redistribuir turnos y cajas?* | `FACT_VENTAS` + `FACT_AFLUENCIA_TIENDA` |
| **3. Desempeño Comercial y Rentabilidad** | Planificación Comercial / Category Managers | *¿Qué departamentos, marcas, clientes y medios de pago sostienen la facturación y el margen bruto?* | Solo `FACT_VENTAS` |

> [!IMPORTANT]
> **Regla crítica de Constelación de Hechos (Cross-Filtering):**  
> `DIM_FECHA`, `DIM_HORA` y `DIM_TIENDA` son las únicas **3 dimensiones conformadas** que filtran simultáneamente `FACT_VENTAS` y `FACT_AFLUENCIA_TIENDA`.  
> Las dimensiones comerciales (`DIM_PRODUCTO`, `DIM_CLIENTE`, `DIM_METODO_PAGO`, `DIM_CAJA`, `DIM_PERSONAL`) solo filtran `FACT_VENTAS`. Por ello, **nunca** deben colocarse como segmentadores en páginas donde se calcule `Tasa de Conversión (%)` o `Total Visitantes`; su análisis vive exclusivamente en la **Página 3**.

---

## 2. Matriz de Trazabilidad (Objetivo → Pregunta → Visual)

| Objetivo Específico (`PROYECT.md`) | Pregunta de Negocio | Elemento del Dashboard | Página |
| :--- | :--- | :--- | :---: |
| **OE1:** Patrones de venta intradía y semanales | ¿Qué días y horas concentran la mayor facturación? | Heatmap Día × Hora + Evolución Diaria | Pág. 1 y 3 |
| **OE2:** Correlacionar afluencia vs. ventas efectivas | ¿En qué franja horaria cae la conversión y cuánto ingreso se fuga? | Gráfico Combinado (Afluencia vs. Tickets y Conversión) + Tarjeta Oportunidad Perdida | Pág. 1 |
| **OE3:** Monitorear congestión y rendimiento en caja | ¿A partir de qué nivel de aforo colapsa el tiempo de atención? | Evolución Horaria Atención vs. Aforo + Dispersión Saturación vs. Conversión | Pág. 2 |
| **OE4:** Rotación de categorías y rentabilidad | ¿Qué departamentos y marcas lideran facturación, unidades y margen? | Ranking Departamentos/Categorías + Top 10 Marcas + Marca Propia | Pág. 3 |
| **OE5:** Cuadro de mando ejecutivo accionable | ¿Qué sede requiere intervención prioritaria? | Comparativa por Sede + Tarjetas KPI ejecutivas | Pág. 1 y 2 |

> [!NOTE]
> **Alcance honesto del dataset actual:** En los datos cargados en el modelo semántico, las categorías de producto y los tipos de caja (`Tradicional` vs. `Self-Checkout`) se distribuyen de forma homogénea en el tiempo. Por ello, el dashboard prioriza los ejes donde el dataset sí presenta señales reales y contundentes (pico vs. valle, fin de semana vs. laborable, saturación de aforo, caída de conversión, Pareto comercial y Tarjeta Ripley) y evita gráficos comparativos que darían resultados planos.

---

## 3. Diseño Detallado por Página

### Página 1 — Resumen Ejecutivo: Afluencia, Conversión y Cuellos de Botella

#### Filtros (Segmentadores de Página)
* **`DIM_TIENDA[nombre_tienda]`** (Menú desplegable): Permite aislar Jockey Plaza, San Miguel o Mall Aventura Arequipa.
* **`DIM_HORA[tipo_horario]`** (Menú desplegable): Evalúa el peso de Hora Valle, Hora Normal y Hora Pico en los KPIs superiores.
* **`DIM_FECHA[tipo_dia]`** (Mosaico: `Laborable` / `Fin de Semana`): Contrasta días hábiles frente a picos de fin de semana en un clic.

#### Tarjetas KPI (Fila Superior)

| # | Tarjeta KPI | Medida DAX | Pregunta que Responde |
| :-: | :--- | :--- | :--- |
| **1** | **Ventas Netas** | `[Ventas Netas]` | *¿Cuál es la facturación efectiva total en el contexto filtrado?* |
| **2** | **Total Visitantes** | `[Total Visitantes]` | *¿Cuántas personas ingresaron a tienda según los sensores IoT?* |
| **3** | **Tasa de Conversión** | `[Tasa de Conversión %]` | *¿Qué porcentaje de los visitantes que entraron concretó una compra?* |
| **4** | **Tiempo Prom. Atención** | `[Tiempo Promedio Atención (seg)]` | *¿Cuánto tarda en promedio atender un ticket en caja?* |
| **5** | **Venta Potencial Perdida (Pico)** | `[Venta Potencial Perdida Pico]` | *¿Cuánto dinero deja de facturar Ripley en Hora Pico por la caída de conversión frente al horario diurno?* |

#### Visualizaciones Principales

1. **Gráfico Combinado de Columnas Agrupadas y Líneas (Doble Eje)** — *Afluencia Peatonal vs. Tickets Emitidos y Tasa de Conversión por Franja Horaria*
   * **Pregunta:** *¿En qué franjas horarias exactas se dispara la afluencia y se desploma la tasa de conversión por abandono de compra?*
   * **Eje X:** `DIM_HORA[franja_horaria]` (filtrado a `hora_entera` entre `10` y `21`, ordenado por `hora_entera`).
   * **Eje Y de Columnas:** `[Total Visitantes]` y `[Total Tickets]`.
   * **Eje Y de Línea:** `[Tasa de Conversión %]`.
   * **Lectura esperada:** Entre las `18:00` y `20:59`, las columnas de visitantes se triplican/cuadruplican mientras la línea de conversión cae de ~18–20% (diurno) a ~11–12% (pico), evidenciando el cuello de botella.

2. **Matriz con Formato Condicional (Heatmap)** — *Mapa de Calor de Facturación por Día de la Semana y Hora*
   * **Pregunta:** *¿Qué intersecciones específicas de día y hora concentran los picos de ingresos y requieren máxima dotación?*
   * **Filas:** `DIM_HORA[franja_horaria]` (`10:00 - 11:00` a `21:00 - 22:00`).
   * **Columnas:** `DIM_FECHA[nombre_dia]` (ordenado por `numero_dia_semana`, de Lunes a Domingo).
   * **Valores:** `[Ventas Netas]` con escala de color de fondo (claro → rojo/morado intenso).
   * **Lectura esperada:** Sábados y domingos entre `18:00` y `20:59` aparecen como las celdas más calientes del mapa, guiando la asignación de personal de refuerzo.

3. **Gráfico de Anillo (Donut)** — *Participación de Ventas por Sede*
   * **Pregunta:** *¿Qué porcentaje de la facturación concentra cada sede y cómo varían su conversión y saturación?*
   * **Leyenda:** `DIM_TIENDA[sede_corta]` (`Jockey Plaza`, `San Miguel`, `Arequipa`).
   * **Valores:** `[Ventas Netas]` (etiquetas de detalle con categoría, valor y `%` del total).
   * **Información sobre herramientas (Tooltips):** `[Tasa de Conversión %]`, `[Índice de Saturación Aforo %]`, `[Total Visitantes]`.
   * **Lectura esperada:** Jockey Plaza concentra el ~50.4% de la facturación (`S/. 29.1 M`), seguida de San Miguel (~29.6%) y Arequipa (~20.0%), facilitando comparar peso comercial vs. saturación en tooltips.

#### Tarjetas de Hallazgos Ejecutivos (Columna Derecha)

| # | Tarjeta de Hallazgo | Medida Principal | Detalle Dinámico | Pregunta que Responde |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Sede Líder** | `[Insight Sede Líder]` | `[Insight Sede Líder Detalle]` | *¿Qué tienda concentra el mayor volumen de facturación y cuál es su conversión actual?* |
| **2** | **Franja Crítica (menor tasa de conversión)** | `[Insight Franja Crítica]` | `[Insight Franja Crítica Detalle]` | *¿Cuál es el horario más crítico, cuántos puntos porcentuales cae frente al día y cuánto demora la atención?* |
| **3** | **Categoría Top** | `[Insight Categoría Top]` | `[Insight Categoría Top Detalle]` | *¿Qué categoría lidera la rotación física de unidades en piso de venta?* |

---

### Página 2 — Operación en Cajas y Capacidad de Tienda

#### Filtros (Segmentadores de Página)
* **`DIM_TIENDA[nombre_tienda]`**
* **`DIM_FECHA[tipo_dia]`**
* **`DIM_HORA[turno]`** (`Mañana`, `Tarde`, `Noche`)

#### Tarjetas KPI (Fila Superior)

| # | Tarjeta KPI | Medida DAX | Pregunta que Responde |
| :-: | :--- | :--- | :--- |
| **1** | **Atención en Hora Pico** | `[Tiempo Atención Pico (seg)]` | *¿Cuántos segundos tarda en promedio un cobro durante la franja crítica (18:00–20:59)?* |
| **2** | **Atención en Hora Valle** | `[Tiempo Atención Valle (seg)]` | *¿Cuál es la velocidad base de atención cuando no hay congestión (10:00–12:59)?* |
| **3** | **Factor de Congestión** | `[Factor Congestión Pico vs Valle]` | *¿Cuántas veces más lento se vuelve el paso por caja en hora pico respecto a hora valle?* |
| **4** | **Saturación de Aforo** | `[Índice de Saturación Aforo %]` | *¿Qué porcentaje de la capacidad máxima autorizada de tienda se ocupa en promedio?* |

#### Visualizaciones Principales

1. **Gráfico Combinado de Columnas y Línea** — *Tiempo de Atención en Caja (seg) vs. Índice de Saturación de Aforo (%) por Hora*
   * **Pregunta:** *¿A partir de qué hora y porcentaje de ocupación física se dispara el tiempo de atención en caja?*
   * **Eje X:** `DIM_HORA[franja_horaria]` (`10:00` a `21:59`).
   * **Eje Y Columnas:** `[Tiempo Promedio Atención (seg)]` (con línea constante de referencia en `180s` = 3 min).
   * **Eje Y Línea:** `[Índice de Saturación Aforo %]`.
   * **Lectura esperada:** Muestra el acoplamiento directo entre la subida del aforo a partir de las `18:00` y el salto del tiempo de atención por encima de los 200 segundos.

2. **Gráfico de Dispersión (Scatter Plot)** — *Correlación entre Saturación de Aforo (%) y Tasa de Conversión (%)*
   * **Pregunta:** *¿Existe una relación inversa comprobable entre qué tan llena está la tienda y la probabilidad de que el visitante compre?*
   * **Eje X:** `[Índice de Saturación Aforo %]`.
   * **Eje Y:** `[Tasa de Conversión %]`.
   * **Detalles:** `DIM_HORA[franja_horaria]`.
   * **Leyenda:** `DIM_TIENDA[nombre_tienda]`.
   * **Tamaño:** `[Total Visitantes]`.
   * **Lectura esperada:** Nube con pendiente negativa clara: a mayor saturación de aforo (eje X a la derecha), menor tasa de conversión (eje Y abajo), validando la hipótesis de abandono de compras.

3. **Gráfico de Columnas Agrupadas** — *Carga de Tickets por Turno: Días Laborables vs. Fines de Semana*
   * **Pregunta:** *¿Cuánto aumenta la carga transaccional por turno en fines de semana para planificar la dotación de cajeros?*
   * **Eje X:** `DIM_HORA[turno]`.
   * **Leyenda:** `DIM_FECHA[tipo_dia]`.
   * **Eje Y:** `[Tickets Promedio por Día]`.
   * **Lectura esperada:** Evidencia cuánto más demanda absorbe el turno `Noche` y el salto de ~50% de carga diaria los sábados y domingos.

4. **Tabla de Control Operativo** — *Resumen de Capacidad por Sede y Tipo de Horario*
   * **Pregunta:** *¿Cuántos tickets y visitantes atiende cada sede en Hora Pico vs. Hora Valle para dimensionar cajas volantes?*
   * **Columnas:** `DIM_TIENDA[nombre_tienda]`, `DIM_HORA[tipo_horario]`, `[Total Visitantes]`, `[Total Tickets]`, `[Tasa de Conversión %]`, `[Tiempo Promedio Atención (seg)]`, `[Índice de Saturación Aforo %]`.
   * **Lectura esperada:** Tabla ejecutiva lista para tomar decisiones de dotación por sede y franja.

---

### Página 3 — Desempeño Comercial, Rentabilidad y Fidelización

#### Filtros (Segmentadores de Página)
* **`DIM_TIENDA[nombre_tienda]`**
* **`DIM_HORA[tipo_horario]`**
* **`DIM_PRODUCTO[departamento_comercial]`**
* **`DIM_CLIENTE[tipo_cliente]`**

#### Tarjetas KPI (Fila Superior)

| # | Tarjeta KPI | Medida DAX | Pregunta que Responde |
| :-: | :--- | :--- | :--- |
| **1** | **Margen Bruto (S/.)** | `[Margen Bruto]` | *¿Cuánta utilidad bruta generó la campaña después de descontar el costo histórico?* |
| **2** | **Margen Bruto (%)** | `[Margen Bruto %]` | *¿Qué porcentaje de cada sol facturado se convierte en margen bruto?* |
| **3** | **Ticket Promedio** | `[Ticket Promedio]` | *¿Cuál es el valor monetario promedio de cada comprobante emitido?* |
| **4** | **Unidades por Ticket (UPT)** | `[Unidades por Ticket]` | *¿Cuántas unidades compra en promedio cada cliente por visita efectiva?* |
| **5** | **% Ventas Tarjeta Ripley** | `[% Ventas Tarjeta Ripley]` | *¿Qué peso tiene la tarjeta propia en la facturación total de la tienda?* |

#### Visualizaciones Principales

1. **Gráfico de Barras Horizontales con Drill-Down** — *Ventas Netas y Margen Bruto (%) por Departamento Comercial*
   * **Pregunta:** *¿Qué departamentos y categorías generan mayor facturación y rentabilidad para priorizar su reposición?*
   * **Eje Y (Jerarquía):** `DIM_PRODUCTO[departamento_comercial]` → `DIM_PRODUCTO[categoria]` → `DIM_PRODUCTO[subcategoria]`.
   * **Eje X:** `[Ventas Netas]`.
   * **Tooltip / Etiqueta adicional:** `[Margen Bruto %]` y `[Total Unidades Vendidas]`.
   * **Lectura esperada:** Permite descender desde las 6 líneas comerciales hasta las 36 subcategorías para identificar los motores de ingresos y margen.

2. **Gráfico de Barras Horizontales (Top 10)** — *Top 10 Marcas por Unidades Vendidas y Peso de Marca Propia*
   * **Pregunta:** *¿Qué marcas lideran la rotación física en piso de venta y cuál es el aporte de las marcas propias de Ripley?*
   * **Eje Y:** `DIM_PRODUCTO[marca]` (Filtro visual: Top N = 10 por `[Total Unidades Vendidas]`).
   * **Eje X:** `[Total Unidades Vendidas]`.
   * **Leyenda / Color:** `DIM_PRODUCTO[origen_marca]` (`Marca Propia` / `Marca Externa`).
   * **Lectura esperada:** Muestra la concentración Pareto del catálogo y diferencia marcas propias (`Marquis`, `Index`, `Barbados`, etc.) frente a marcas externas.

3. **Gráfico de Columnas Agrupadas + Tabla de Medios de Pago** — *Mix de Medios de Pago y Descuento por Tipo de Cliente*
   * **Pregunta:** *¿Cómo impacta el uso de Tarjeta Ripley y los descuentos promocionales en el ticket promedio y el margen?*
   * **Eje X:** `DIM_METODO_PAGO[tipo_metodo_pago]`.
   * **Eje Y:** `[Ventas Netas]`.
   * **Tabla complementaria:** `DIM_CLIENTE[tipo_cliente]` con `[Total Tickets]`, `[Ticket Promedio]`, `[Tasa de Descuento %]` y `[Margen Bruto %]`.
   * **Lectura esperada:** Confirma la relevancia de `Tarjeta Ripley` en volumen de ventas y cuantifica el costo en descuento promocional frente al mayor ticket/recurrencia de clientes titulares.

4. **Gráfico de Líneas** — *Evolución Diaria de Ventas Netas en Julio 2026*
   * **Pregunta:** *¿Cómo evolucionan los ingresos a lo largo del mes de campaña y qué tan pronunciado es el repunte de fines de semana?*
   * **Eje X:** `DIM_FECHA[fecha]`.
   * **Eje Y:** `[Ventas Netas]` (con línea secundaria opcional de `[Margen Bruto]`).
   * **Lectura esperada:** Serie temporal clara de los 31 días de julio que destaca los picos recurrentes de sábados y domingos.

---

## 4. Catálogo Completo de Medidas DAX

> [!TIP]
> **Buena práctica de organización:** Crea una tabla dedicada llamada **`_Medidas`** (mediante *Especificar datos* / tabla vacía en Power BI) y agrupa todas las fórmulas usando la propiedad **Carpeta para mostrar** (*Display Folder*) según las 4 secciones de abajo.

### Carpeta `01. Ventas y Rentabilidad`

```dax
Ventas Netas =
SUM(FACT_VENTAS[monto_total_venta])
```

```dax
Margen Bruto =
SUM(FACT_VENTAS[margen_bruto])
```

```dax
Margen Bruto % =
DIVIDE([Margen Bruto], [Ventas Netas], 0)
```

```dax
Total Unidades Vendidas =
SUM(FACT_VENTAS[cantidad_unidades])
```

```dax
Total Tickets =
DISTINCTCOUNT(FACT_VENTAS[numero_ticket])
```

```dax
Ticket Promedio =
DIVIDE([Ventas Netas], [Total Tickets], 0)
```

```dax
Unidades por Ticket =
DIVIDE([Total Unidades Vendidas], [Total Tickets], 0)
```

```dax
Total Descuentos =
SUMX(
    FACT_VENTAS,
    FACT_VENTAS[descuento_unitario] * FACT_VENTAS[cantidad_unidades]
)
```

```dax
Tasa de Descuento % =
DIVIDE(
    [Total Descuentos],
    [Ventas Netas] + [Total Descuentos],
    0
)
```

```dax
Ventas Tarjeta Ripley =
CALCULATE(
    [Ventas Netas],
    DIM_METODO_PAGO[codigo_metodo] = "TARJ_RIPLEY"
)
```

```dax
% Ventas Tarjeta Ripley =
DIVIDE([Ventas Tarjeta Ripley], [Ventas Netas], 0)
```

```dax
Tickets Promedio por Día =
DIVIDE(
    [Total Tickets],
    DISTINCTCOUNT(FACT_VENTAS[id_fecha]),
    0
)
```

---

### Carpeta `02. Afluencia y Capacidad`

```dax
Total Visitantes =
SUM(FACT_AFLUENCIA_TIENDA[cantidad_personas_ingreso])
```

```dax
Total Salidas =
SUM(FACT_AFLUENCIA_TIENDA[cantidad_personas_salida])
```

```dax
Aforo Promedio Ocupado =
AVERAGE(FACT_AFLUENCIA_TIENDA[aforo_promedio_ocupado])
```

> [!IMPORTANT]
> **Por qué `Índice de Saturación Aforo %` usa `AVERAGEX` sobre `DIM_TIENDA`:**  
> `aforo_promedio_ocupado` es una medida semiaditiva por sede. Si se dividiera `AVERAGE(aforo)` entre `SUM(aforo_maximo)` cuando no hay una tienda filtrada, se dividiría el promedio de una tienda entre la suma de los aforos de las 3 sedes, subestimando la saturación 3 veces. Iterar por sede resuelve tanto el filtro individual como el consolidado.

```dax
Índice de Saturación Aforo % =
AVERAGEX(
    VALUES(DIM_TIENDA[id_tienda]),
    DIVIDE(
        CALCULATE(AVERAGE(FACT_AFLUENCIA_TIENDA[aforo_promedio_ocupado])),
        CALCULATE(MAX(DIM_TIENDA[aforo_maximo])),
        0
    )
)
```

---

### Carpeta `03. Conversión y Oportunidad Perdida`

```dax
Tasa de Conversión % =
DIVIDE([Total Tickets], [Total Visitantes], 0)
```

```dax
Tasa Conversión Pico % =
CALCULATE(
    [Tasa de Conversión %],
    DIM_HORA[hora_entera] >= 18 && DIM_HORA[hora_entera] <= 20
)
```

```dax
Tasa Conversión Diurna % =
CALCULATE(
    [Tasa de Conversión %],
    DIM_HORA[hora_entera] >= 10 && DIM_HORA[hora_entera] <= 17
)
```

```dax
Brecha Conversión (p.p.) =
[Tasa Conversión Diurna %] - [Tasa Conversión Pico %]
```

```dax
Visitantes en Hora Pico =
CALCULATE(
    [Total Visitantes],
    DIM_HORA[hora_entera] >= 18 && DIM_HORA[hora_entera] <= 20
)
```

```dax
Ticket Promedio Hora Pico =
CALCULATE(
    [Ticket Promedio],
    DIM_HORA[hora_entera] >= 18 && DIM_HORA[hora_entera] <= 20
)
```

```dax
Venta Potencial Perdida Pico =
VAR _Brecha = MAX([Brecha Conversión (p.p.)], 0)
VAR _TicketsPerdidos = [Visitantes en Hora Pico] * _Brecha
RETURN
    _TicketsPerdidos * [Ticket Promedio Hora Pico]
```

> **Interpretación de negocio de `Venta Potencial Perdida Pico`:** Estima los ingresos adicionales que Ripley habría capturado en `18:00–20:59` si lograra sostener en hora pico la misma tasa de conversión que ya consigue durante el horario diurno (`10:00–17:59`), manteniendo el ticket promedio de la franja pico.

---

### Carpeta `04. Operación en Cajas`

> [!IMPORTANT]
> **Por qué `Tiempo Promedio Atención (seg)` usa `AVERAGEX` sobre `numero_ticket`:**  
> `FACT_VENTAS` tiene granularidad de **línea de producto**, por lo que `tiempo_atencion_caja_seg` se repite en cada ítem de un mismo comprobante. Un `AVERAGE` directo sobre la columna sobredimensionaría los tickets de 4–5 ítems. Iterar sobre `VALUES(FACT_VENTAS[numero_ticket])` garantiza exactamente un tiempo por ticket.

```dax
Tiempo Promedio Atención (seg) =
AVERAGEX(
    VALUES(FACT_VENTAS[numero_ticket]),
    CALCULATE(MAX(FACT_VENTAS[tiempo_atencion_caja_seg]))
)
```

```dax
Tiempo Promedio Atención (min) =
DIVIDE([Tiempo Promedio Atención (seg)], 60, 0)
```

```dax
Tiempo Atención Pico (seg) =
CALCULATE(
    [Tiempo Promedio Atención (seg)],
    DIM_HORA[hora_entera] >= 18 && DIM_HORA[hora_entera] <= 20
)
```

```dax
Tiempo Atención Valle (seg) =
CALCULATE(
    [Tiempo Promedio Atención (seg)],
    DIM_HORA[tipo_horario] = "Hora Valle"
)
```

```dax
Factor Congestión Pico vs Valle =
DIVIDE([Tiempo Atención Pico (seg)], [Tiempo Atención Valle (seg)], 0)
```

---

### Carpeta `05. Hallazgos Ejecutivos`

```dax
Insight Sede Líder =
VAR _TopTienda =
    TOPN(1, VALUES(DIM_TIENDA[nombre_tienda]), [Ventas Netas], DESC)
RETURN
    MAXX(_TopTienda, DIM_TIENDA[nombre_tienda])
```

```dax
Insight Sede Líder Detalle =
VAR _TopTienda =
    TOPN(1, VALUES(DIM_TIENDA[nombre_tienda]), [Ventas Netas], DESC)
VAR _VentasTop = CALCULATE([Ventas Netas], _TopTienda)
VAR _Share = DIVIDE(_VentasTop, [Ventas Netas], 0)
VAR _Conv = CALCULATE([Tasa de Conversión %], _TopTienda)
RETURN
    "S/. " & FORMAT(_VentasTop / 1000000, "0.0") & "M (" & FORMAT(_Share, "0.0%") & " ventas) · Conv. " & FORMAT(_Conv, "0.0%")
```

```dax
Insight Franja Crítica =
"18:00 - 20:59 (Hora Pico)"
```

```dax
Insight Franja Crítica Detalle =
"Cae " & FORMAT([Brecha Conversión (p.p.)] * 100, "0.0") & " p.p. frente al día (" & FORMAT([Tasa Conversión Diurna %], "0.0%") & " → " & FORMAT([Tasa Conversión Pico %], "0.0%") & ") · Atención promedio: " & FORMAT([Tiempo Atención Pico (seg)], "0") & " seg/ticket"
```

```dax
Insight Categoría Top =
VAR _TopCat =
    TOPN(1, VALUES(DIM_PRODUCTO[categoria]), [Total Unidades Vendidas], DESC)
RETURN
    MAXX(_TopCat, DIM_PRODUCTO[categoria])
```

```dax
Insight Categoría Top Detalle =
VAR _TopCat =
    TOPN(1, VALUES(DIM_PRODUCTO[categoria]), [Total Unidades Vendidas], DESC)
VAR _UdsTop = CALCULATE([Total Unidades Vendidas], _TopCat)
VAR _Share = DIVIDE(_UdsTop, [Total Unidades Vendidas], 0)
RETURN
    FORMAT(_UdsTop, "#,##0") & " unidades (" & FORMAT(_Share, "0.0%") & " del volumen)"
```

---

## 5. Checklist de Configuración Previa en Power BI

Antes de arrastrar los gráficos al lienzo, verifica estos 5 ajustes en el Modelo Semántico:

- [ ] **Tabla de Fechas:** Marcar `DIM_FECHA` como tabla de fechas usando la columna `fecha`.
- [ ] **Ordenar por Columna (*Sort by Column*):**
  - `DIM_FECHA[nombre_dia]` ordenado por `DIM_FECHA[numero_dia_semana]`.
  - `DIM_HORA[franja_horaria]` ordenado por `DIM_HORA[hora_entera]`.
- [ ] **Filtro de horario comercial:** En los visuales con `DIM_HORA[franja_horaria]` en el eje, aplicar filtro de nivel visual `DIM_HORA[hora_entera] >= 10` y `<= 21` para ocultar horas sin operación (`00:00–09:59` y `22:00–23:59`).
- [ ] **Formato de medidas:**
  - Moneda (`S/. #,##0` o `S/. #,##0.00`): `Ventas Netas`, `Margen Bruto`, `Ticket Promedio`, `Total Descuentos`, `Venta Potencial Perdida Pico`.
  - Porcentaje (`0.0%`): `Margen Bruto %`, `Tasa de Conversión %`, `Índice de Saturación Aforo %`, `Tasa de Descuento %`, `% Ventas Tarjeta Ripley`.
  - Decimal (`0.00x` o `0.0`): `Factor Congestión Pico vs Valle`, `Unidades por Ticket`, `Tiempo Promedio Atención (min)`.
  - Entero (`#,##0`): `Total Tickets`, `Total Visitantes`, `Total Unidades Vendidas`, `Tiempo Promedio Atención (seg)`.
- [ ] **Cuadre rápido de control:** Verificar sin filtros que `Total Tickets = 22,639`, `Total Visitantes (limpio) = 158,049` (`61,192` diurno + `96,857` pico) y `Tasa de Conversión %` caiga de ~`18.7%` (diurno) a ~`11.6%` (pico), replicando el Protocolo 4 de [PROCESO_ETL.md](PROCESO_ETL.md#L372-L391).
