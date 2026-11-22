# PROCESO DE EXTRACCIÓN, TRANSFORMACIÓN Y CARGA (ETL) - RIPLEY BI

**Proyecto:** *Modelo de Inteligencia de Negocios para el análisis y optimización de la gestión de ventas y afluencia en horas pico de la empresa comercial Ripley*  
**Herramienta ETL:** Power BI Web (Modelo Semántico con Power Query Online)  
**Ambiente:** Linux / Navegador Web  
**Fuente de Datos:** Libro Microsoft Excel `exports/ripley_oltp_data.xlsx` (Exportación de las 24 entidades OLTP en 3NF)  
**Destino:** Modelo Semántico Dimensional (Data Warehouse Constelación de Hechos Kimball) y Dashboard Analítico

---

## 1. Fundamentos y Arquitectura del Flujo ETL

El proceso de **Extracción, Transformación y Carga (ETL)** materializa la transición entre el sistema transaccional normalizado (3NF) y el modelo analítico dimensional. En este proyecto, el flujo completo se estructura en tres fases canónicas:

```mermaid
flowchart TD
    subgraph FASE1 ["1. EXTRACCIÓN"]
        F1_1["1.1 Identificar Fuentes<br>(Única fuente: exports/ripley_oltp_data.xlsx)"]
        F1_2["1.2 Seleccionar Datos Requeridos<br>(18 tablas seleccionadas vs. 6 descartadas)"]
        F1_3["1.3 Obtener los Datos<br>(Carga en Power Query Online vía conector Excel)"]
        F1_4["1.4 Validar Información Obtenida<br>(Inspección de perfiles, tipos de datos y filas)"]
        F1_1 --> F1_2 --> F1_3 --> F1_4
    end

    subgraph FASE2 ["2. TRANSFORMACIÓN"]
        direction TB
        F2_1["2.1 Estandarización<br>• DNI a Texto (preserva ceros)<br>• Separar Fecha/Hora<br>• Claves inteligentes YYYYMMDD y HHMM<br>• Recortar espacios (Text.Trim)"]
        F2_2["2.2 Limpieza de Datos<br>• Quitar duplicados IoT (Table.Distinct)<br>• Filtrar anulados/devueltos<br>• Reemplazar nulos en contactos y pagos"]
        F2_3["2.3 Corrección<br>• Imputar/etiquetar outliers (>900s)<br>• Integridad condicional de puntos<br>• Margen bruto de línea"]
        F2_4["2.4 Control de Calidad<br>• Validación de 0 nulos en SK/FK<br>• Cuadre de ventas netas<br>• Consistencia de ratios de conversión"]
        F2_5["2.5 Mapeo de Datos<br>• Desnormalización de catálogo y sedes<br>• Consolidación hacia Kimball (6 DIMs, 2 FACTs)"]
        F2_1 --> F2_2 --> F2_3 --> F2_4 --> F2_5
    end

    subgraph FASE3 ["3. CARGA"]
        F3_1["3.1 Exportación hacia Data Warehouse (ripley_dw)"]
        F3_2["3.2 Modelo Semántico para Dashboard Power BI<br>(Relaciones 1 a muchos, DAX y visualizaciones)"]
    end

    F1_4 --> F2_1
    F2_5 --> F3_1
    F2_5 --> F3_2
```

---

## 2. Fase de Extracción

### 2.1 Identificar Fuentes
* **Origen de datos:** Un único archivo consolidado en formato Microsoft Excel: `exports/ripley_oltp_data.xlsx` (6.5 MB).
* **Contenido:** 24 hojas de cálculo independientes, donde cada hoja corresponde a una tabla relacional en Tercera Forma Normal (3NF) extraída de la base de datos `ripley_oltp`.
* **Justificación técnica:** Debido a que el entorno de desarrollo es Linux y no se cuenta con Power BI Desktop nativo ni con una puerta de enlace de datos local (*On-premises Data Gateway*) configurada para conectar Power BI Service directamente al contenedor MySQL, la fuente autoritativa de ingesta para Power Query Online es el libro Excel multi-hoja exportado mediante `make oltp-export`.

### 2.2 Seleccionar Datos Requeridos
A partir de los objetivos de análisis de saturación en cajas, tiempos de atención y conversión de afluencia, se seleccionan exclusivamente las entidades que aportan a las dimensiones y hechos requeridos:

* **Entidades seleccionadas:** (`UBIGEO`, `TIENDA`, `CAJA_POS`, `EMPLEADO`, `ROL_EMPLEADO`, `LINEA_COMERCIAL`, `CATEGORIA`, `SUBCATEGORIA`, `MARCA`, `PRODUCTO`, `TIPO_CLIENTE`, `CLIENTE`, `METODO_PAGO`, `COMPROBANTE_PAGO`, `DETALLE_COMPROBANTE`, `PAGO_COMPROBANTE`, `ZONA_TIENDA`, `DISPOSITIVO_SENSOR`, `LOG_AFLUENCIA_IOT`).
* **Entidades descartadas:** Se excluyen de la extracción las entidades operativas de gestión interna (`INVENTARIO_TIENDA`, `PROVEEDOR`, `ASIGNACION_CAJA`, `TURNO_TRABAJO`, `TIPO_DOCUMENTO`), ya que no intervienen en las dimensiones ni en los hechos analíticos.

### 2.3 Obtener los Datos
Para la ingesta y preparación de los datos en Power BI Web, se utiliza directamente un **Modelo Semántico (Semantic Model)** en Power BI Service como artefacto central:

1. **Creación del Modelo Semántico:** En el área de trabajo (*Workspace*) de Power BI Service, seleccionar **Nuevo elemento** $\rightarrow$ **Modelo semántico**.
2. **Conexión al Origen:** Seleccionar la opción de carga desde archivo **Excel** e importar el libro consolidado `exports/ripley_oltp_data.xlsx` (cargado en OneDrive para la Empresa / SharePoint).
3. **Apertura de Power Query Online:** Al conectar el archivo, Power BI inicia automáticamente el editor web de **Power Query Online**, que opera como el motor de transformación en la nube integrado al modelo semántico.
4. **Selección en el Navegador:** En la ventana de navegación, marcar exclusivamente las **19 hojas seleccionadas** correspondientes al alcance analítico (`UBIGEO`, `TIENDA`, `CAJA_POS`, `EMPLEADO`, `ROL_EMPLEADO`, `LINEA_COMERCIAL`, `CATEGORIA`, `SUBCATEGORIA`, `MARCA`, `PRODUCTO`, `TIPO_CLIENTE`, `CLIENTE`, `METODO_PAGO`, `COMPROBANTE_PAGO`, `DETALLE_COMPROBANTE`, `PAGO_COMPROBANTE`, `ZONA_TIENDA`, `DISPOSITIVO_SENSOR`, `LOG_AFLUENCIA_IOT`).
5. **Configuración de Carga (*Enable/Disable Load*):**
   * **Desmarcar "Habilitar carga" (*Disable Load*) a 11 tablas intermedias:** (`UBIGEO`, `ROL_EMPLEADO`, `LINEA_COMERCIAL`, `CATEGORIA`, `SUBCATEGORIA`, `MARCA`, `TIPO_CLIENTE`, `PAGO_COMPROBANTE`, `COMPROBANTE_PAGO`, `ZONA_TIENDA`, `DISPOSITIVO_SENSOR`). Su nombre aparecerá en cursiva en Power Query; siguen 100% funcionales para transformar y combinar, pero no se cargarán solas al modelo.
   * **Mantener "Habilitar carga" activo únicamente en las 8 tablas destino:**
     * `PRODUCTO` (recibirá el aplanamiento de catálogo $\rightarrow$ `DIM_PRODUCTO`)
     * `TIENDA` (recibirá `UBIGEO` $\rightarrow$ `DIM_TIENDA`)
     * `EMPLEADO` (recibirá `ROL_EMPLEADO` $\rightarrow$ `DIM_PERSONAL`)
     * `CLIENTE` (recibirá `TIPO_CLIENTE` $\rightarrow$ `DIM_CLIENTE`)
     * `CAJA_POS` (pasará directo como `DIM_CAJA`)
     * `METODO_PAGO` (pasará directo como `DIM_METODO_PAGO`)
     * `DETALLE_COMPROBANTE` (recibirá cabecera y pago $\rightarrow$ `FACT_VENTAS`)
     * `LOG_AFLUENCIA_IOT` (recibirá sensor y zona $\rightarrow$ `FACT_AFLUENCIA_TIENDA`)

### 2.4 Validar Información Obtenida
Para evidenciar formalmente la validación de la extracción en el informe de proyecto, se documentan tres componentes de control:

#### 1. Matriz de Reconciliación de Extracción (Cuadre Origen vs. Extraído)
Demuestra que no hubo pérdida, descarte involuntario ni truncamiento de registros entre el archivo Excel y Power Query Online:

| # | Entidad / Hoja en Excel | Filas en Origen (Excel) | Filas en Power Query | Integridad (%) | Observación de Auditoría |
| :-: | :--- | :---: | :---: | :---: | :--- |
| **1** | `DETALLE_COMPROBANTE` | 50,045 | 50,045 | 100% | Grano atómico de ventas completo cargado sin truncamiento. |
| **2** | `COMPROBANTE_PAGO` | 23,664 | 23,664 | 100% | Universo total de tickets del mes de campaña (julio 2026). |
| **3** | `PAGO_COMPROBANTE` | 23,664 | 23,664 | 100% | Tabla puente con medios de pago cargada con integridad 1:1. |
| **4** | `LOG_AFLUENCIA_IOT` | 5,236 | 5,236 | 100% | Lecturas regulares de aforo y duplicados por latencia. |
| **5** | `PRODUCTO` | 5,000 | 5,000 | 100% | Catálogo departamental íntegro de SKUs. |
| **6** | `CLIENTE` | 3,501 | 3,501 | 100% | 3,500 clientes registrados + 1 cliente comodín/genérico. |
| **7** | `MARCA` | 44 | 44 | 100% | Catálogo completo de marcas propias y comerciales. |
| **8** | `SUBCATEGORIA` | 36 | 36 | 100% | Especialidades comerciales cargadas íntegramente. |
| **9** | `ZONA_TIENDA` | 35 | 35 | 100% | Mapeo de sectores físicos, accesos y cajas por tienda. |
| **10** | `EMPLEADO` | 30 | 30 | 100% | Padrón completo de colaboradores de las 3 sedes. |
| **11** | `CATEGORIA` | 16 | 16 | 100% | Segundo nivel de jerarquía comercial sin pérdidas. |
| **12** | `CAJA_POS` | 12 | 12 | 100% | 4 terminales POS registradas por cada una de las 3 tiendas. |
| **13** | `DISPOSITIVO_SENSOR` | 7 | 7 | 100% | Sensores ToF y cámaras 3D instaladas en accesos y cajas. |
| **14** | `LINEA_COMERCIAL` | 6 | 6 | 100% | Divisiones comerciales maestras del negocio. |
| **15** | `METODO_PAGO` | 5 | 5 | 100% | Catálogo maestro de medios de cobro. |
| **16** | `ROL_EMPLEADO` | 4 | 4 | 100% | Cargos y perfiles de personal en tienda. |
| **17** | `TIENDA` | 3 | 3 | 100% | Sedes físicas (Jockey Plaza, San Miguel, Arequipa). |
| **18** | `UBIGEO` | 3 | 3 | 100% | Ubicaciones distritales de las tiendas físicas. |
| **19** | `TIPO_CLIENTE` | 3 | 3 | 100% | Segmentos de clientes (Regular, Tarjeta Ripley, Colaborador). |

#### 2. Evidencia Visual del Perfilado de Datos (*Data Profiling*)
El perfilado visual mediante capturas de pantalla se concentra en las **cuatro entidades críticas** (`CLIENTE`, `COMPROBANTE_PAGO`, `LOG_AFLUENCIA_IOT` y `DETALLE_COMPROBANTE`), las cuales concentran el 99.8% del volumen total (82,446 filas) y contienen las anomalías que justifican la transformación. Las tablas maestras restantes quedan acreditadas en la Matriz de Reconciliación.

A continuación se detalla el análisis de perfilado por entidad, respaldado por las capturas almacenadas en [`screenshots/`](file:///home/lucille/Workspace/4_University/Ciclo_X/IN/screenshots):

##### Perfilado 1: `CLIENTE` (Padrón de Compradores)
* **Evidencias Gráficas:** [screenshot-2026-10-21_18-51-37.png](file:///home/lucille/Workspace/4_University/Ciclo_X/IN/screenshots/cliente/screenshot-2026-10-21_18-51-37.png) (Identificación) y [screenshot-2026-10-21_18-52-22.png](file:///home/lucille/Workspace/4_University/Ciclo_X/IN/screenshots/cliente/screenshot-2026-10-21_18-52-22.png) (Fidelidad).

| Columna Inspeccionada | Métrica Visual Observada | Diagnóstico de Calidad | Acción de Transformación Justificada |
| :--- | :--- | :--- | :--- |
| `numero_documento` | Ícono de texto (`ABC`), 100% válido (3,501 registros). | Formato preservado como cadena alfanumérica, protegiendo ceros iniciales. | **Validación:** Confirmar tipo `Texto` sin necesidad de conversión adicional. |
| `telefono` | Ícono numérico entero (`123`), 94% válido y 6% vacío. | Trata un identificador de contacto como número operable. | **Estandarización:** Forzar tipo de dato a `Texto`. |
| `email` | Barra gris: 94% válido y 6% vacío (216 nulos). | Clientes registrados sin correo de contacto. | **Limpieza:** Imputar nulos con `"sin_correo@ripley.com.pe"`. |
| `puntos_ripley_acumulados` | Distribución con saldo positivo en no titulares. | Inconsistencia de fidelidad en clientes sin Tarjeta Ripley. | **Corrección:** Columna condicional para forzar puntos a 0 si no es titular. |

##### Perfilado 2: `COMPROBANTE_PAGO` (Cabecera de Facturación)
* **Evidencias Gráficas:** [screenshot-2026-10-21_18-55-54.png](file:///home/lucille/Workspace/4_University/Ciclo_X/IN/screenshots/comprobante_pago/screenshot-2026-10-21_18-55-54.png) (Cabecera), [screenshot-2026-10-21_18-56-57.png](file:///home/lucille/Workspace/4_University/Ciclo_X/IN/screenshots/comprobante_pago/screenshot-2026-10-21_18-56-57.png) (Tiempos) y [screenshot-2026-10-21_18-57-55.png](file:///home/lucille/Workspace/4_University/Ciclo_X/IN/screenshots/comprobante_pago/screenshot-2026-10-21_18-57-55.png) (Estados/Montos).

| Columna Inspeccionada | Métrica Visual Observada | Diagnóstico de Calidad | Acción de Transformación Justificada |
| :--- | :--- | :--- | :--- |
| `fecha_hora_emision` | Formato fecha/hora combinado (`datetime`). | Requiere desacople para coincidir con claves dimensionales. | **Estandarización:** Separar en `Fecha` y `Hora` (crear `id_fecha` e `id_hora`). |
| `estado` | Histograma: 22,639 Emitidos, 530 Anulados, 495 Devueltos. | Comprobantes no efectivos que inflarían las ventas netas. | **Limpieza:** Filtrar filas donde `estado = "Emitido"`. |
| `tiempo_atencion_segundos` | Histograma con valores atípicos que superan 900s (hasta 3,600s). | Outliers extremos por congelamiento o desatención en caja. | **Corrección:** Acotar/imputar outliers mediante columna condicional. |

##### Perfilado 3: `LOG_AFLUENCIA_IOT` (Telemetría de Tráfico)
* **Evidencia Gráfica:** [screenshot-2026-10-21_18-58-46.png](file:///home/lucille/Workspace/4_University/Ciclo_X/IN/screenshots/log_afluencia_iot/screenshot-2026-10-21_18-58-46.png).

| Columna Inspeccionada | Métrica Visual Observada | Diagnóstico de Calidad | Acción de Transformación Justificada |
| :--- | :--- | :--- | :--- |
| `fecha_hora_lectura` | Recuento de valores distintos (5,208) menor a filas totales (5,236). | 28 lecturas duplicadas generadas por reintentos de red. | **Limpieza:** Aplicar Quitar Duplicados (`Table.Distinct`). |
| `conteo_entradas` / `salidas` | 100% válidos (barra verde continua, 0% vacíos). | Registra picos nocturnos que cuadriplican las horas valle. | **Estandarización:** Descomponer marca temporal para agregación horaria. |

##### Perfilado 4: `DETALLE_COMPROBANTE` (Líneas de Venta / Grano Atómico)
* **Evidencia Gráfica:** [screenshot-2026-10-21_19-01-19.png](file:///home/lucille/Workspace/4_University/Ciclo_X/IN/screenshots/detalle_comprobante/screenshot-2026-10-21_19-01-19.png).

| Columna Inspeccionada | Métrica Visual Observada | Diagnóstico de Calidad | Acción de Transformación Justificada |
| :--- | :--- | :--- | :--- |
| `id_comprobante` / `id_producto` | 100% válidos (barra verde continua), 0% errores. | Integridad referencial perfecta hacia comprobantes y catálogo. | **Mapeo:** Tabla base para combinación hacia `FACT_VENTAS`. |
| `cantidad` / `precio_unitario_venta` | Valores numéricos positivos, 50,045 filas completas. | Extracción íntegra del grano atómico sin truncamiento. | **Corrección:** Calcular margen bruto `[subtotal] - ([costo] * [cantidad])`. |


---

## 3. Fase de Transformación

La transformación aborda las anomalías y requerimientos de modelado mediante cinco subprocesos secuenciales:

```mermaid
flowchart LR
    T1["3.1 Estandarización"] --> T2["3.2 Limpieza"] --> T3["3.3 Corrección"] --> T4["3.4 Control de Calidad"] --> T5["3.5 Mapeo de Datos"]
```

### 3.1 Estandarización
Garantiza la homogeneidad de tipos de datos, formatos de texto y representaciones temporales en el modelo. Las labores ejecutadas en Power Query Online se detallan a continuación organizadas por cada entidad modificada:

#### 1. Entidad `CLIENTE`

* **Forzado de Teléfono a Texto:**
  * **Columna:** `telefono`
  * **Labor en Power Query:** Clic en el ícono del encabezado (`123`) y cambio de tipo de dato a **Texto** (`ABC`), seleccionando *Reemplazar actual*.
  * **Justificación Técnica:** Evita que el motor analítico trate un identificador de contacto como una magnitud matemática operable (sumas, promedios) o altere prefijos telefónicos.
  * **Acción M:** `Table.TransformColumnTypes(PasoPrevio, {{"telefono", type text}})`

* **Normalización de Formato en Nombres y Apellidos:**
  * **Columnas:** `nombres` y `apellidos`
  * **Labor en Power Query:** Selección de ambas columnas con `Ctrl` y aplicación desde la pestaña *Transformar* > *Formato* de las operaciones **Recortar** (*Trim*) y **Poner en mayúsculas cada palabra** (*Capitalize Each Word* / *Text.Proper*).
  * **Justificación Técnica:** Corrige 171 registros con espacios residuales iniciales o finales e inconsistencias de mayúsculas/minúsculas que fragmentarían los reportes por cliente.
  * **Acción M:** 
    ```powerquery
    Table.TransformColumns(PasoPrevio, {
        {"nombres", each Text.Proper(Text.Trim(_)), type text},
        {"apellidos", each Text.Proper(Text.Trim(_)), type text}
    })
    ```

* **Validación de Identificador de Documento (DNI):**
  * **Columna:** `numero_documento`
  * **Labor en Power Query:** Confirmación de que el tipo inferido por el conector se mantenga como **Texto** (`ABC`) sin aplicar conversión a número.
  * **Justificación Técnica:** Protege la integridad de 502 registros de DNI que inician con el dígito `'0'`, los cuales perderían su longitud legal de 8 caracteres si fuesen interpretados como número entero.

#### 2. Entidad `COMPROBANTE_PAGO`

* **Conversión de Serial Numérico de Excel a Marca Temporal:**
  * **Columna:** `fecha_hora_emision`
  * **Labor en Power Query:** La columna ingresó como número decimal (`1.2`, ej. `46204,82407`) por la serialización interna de fechas de Excel (días desde 1899-12-30). Se hizo clic en el ícono del encabezado y se cambió el tipo a **Fecha y hora** (`datetime`).
  * **Justificación Técnica:** Resuelve el serial numérico y desbloquea el menú superior de operaciones de fecha y hora, que se encontraba deshabilitado en gris.
  * **Acción M:** `Table.TransformColumnTypes(PasoPrevio, {{"fecha_hora_emision", type datetime}})`

* **Descomposición Temporal (Fecha y Hora Independientes):**
  * **Columna:** `fecha_hora_emision`
  * **Labor en Power Query:** Desde la pestaña *Agregar columna*, se aplicó *Fecha* > *Solo fecha* para crear `Fecha_Emision` (`type date`), y *Hora* > *Solo hora* para crear `Hora_Emision` (`type time`).
  * **Justificación Técnica:** Aplica el estándar dimensional Ralph Kimball de desacoplar fecha (para enlazar con el calendario) y hora (para análisis de afluencia intradiaria y horas pico en cajas).
  * **Acción M:**
    ```powerquery
    #"Fecha Agregada" = Table.AddColumn(PasoPrevio, "Fecha_Emision", each DateTime.Date([fecha_hora_emision]), type date),
    #"Hora Agregada" = Table.AddColumn(#"Fecha Agregada", "Hora_Emision", each DateTime.Time([fecha_hora_emision]), type time)
    ```

* **Generación de Claves Dimensionales Sustitutas (`id_fecha` e `id_hora`):**
  * **Columnas creadas:** `id_fecha` e `id_hora`
  * **Labor en Power Query:** Pestaña *Agregar columna* > *Columna personalizada* para crear claves numéricas enteras:
    * `id_fecha`: `Date.Year([Fecha_Emision]) * 10000 + Date.Month([Fecha_Emision]) * 100 + Date.Day([Fecha_Emision])` (tipo entero `123`).
    * `id_hora`: `Time.Hour([Hora_Emision]) * 100 + Time.Minute([Hora_Emision])` (tipo entero `123`).
  * **Justificación Técnica:** Genera claves sustitutas de formato entero (`YYYYMMDD` y `HHMM`) que optimizan el rendimiento en relaciones del motor VertiPaq hacia las dimensiones de tiempo y calendario.

#### 3. Entidad `LOG_AFLUENCIA_IOT`

* **Conversión de Serial y Descomposición Temporal de Telemetría:**
  * **Columna:** `fecha_hora_lectura`
  * **Labor en Power Query:** Conversión de número decimal (`1.2`) a **Fecha y hora** (`datetime`), seguida de la extracción independiente de `Fecha_Lectura` (`type date`) y `Hora_Lectura` (`type time`) desde la pestaña *Agregar columna*.
  * **Justificación Técnica:** Homogeneiza las lecturas de los sensores IoT a la misma estructura y granularidad temporal de los comprobantes de venta.
  * **Acción M:**
    ```powerquery
    #"Tipo DateTime" = Table.TransformColumnTypes(PasoPrevio, {{"fecha_hora_lectura", type datetime}}),
    #"Fecha Agregada" = Table.AddColumn(#"Tipo DateTime", "Fecha_Lectura", each DateTime.Date([fecha_hora_lectura]), type date),
    #"Hora Agregada" = Table.AddColumn(#"Fecha Agregada", "Hora_Lectura", each DateTime.Time([fecha_hora_lectura]), type time)
    ```

* **Generación de Clave Temporal `id_fecha`:**
  * **Columna creada:** `id_fecha`
  * **Labor en Power Query:** Columna personalizada con la misma fórmula de cálculo entero `YYYYMMDD` y tipo `123`.
  * **Justificación Técnica:** Permite realizar el cruce analítico de *fact constellation* entre la tabla de aforo (`FACT_AFLUENCIA_TIENDA`) y las ventas (`FACT_VENTAS`) a través de la dimensión conformada de calendario.

#### 4. Entidades `UBIGEO` y `TIENDA`

* **Forzado de Código de Ubigeo a Texto:**
  * **Columna:** `codigo_ubigeo`
  * **Labor en Power Query:** En ambas consultas se cambió el tipo asignado de número entero (`123`) a **Texto** (`ABC`).
  * **Justificación Técnica:** El código distrital de Cayma (sede Arequipa) es `040103`. La interpretación numérica truncaba el cero inicial (`40103`), lo cual impedía el cruce relacional (*Merge Queries*) con la tabla de tiendas, dejando huérfana la información geográfica de dicha sede.
  * **Acción M:**
    * En `UBIGEO`: `Table.TransformColumnTypes(PasoPrevio, {{"codigo_ubigeo", type text}})`
    * En `TIENDA`: `Table.TransformColumnTypes(PasoPrevio, {{"codigo_ubigeo", type text}})`

### 3.2 Limpieza de Datos
Depura registros inconsistentes, elimina duplicidades por reintentos de telemetría y gestiona valores faltantes en el modelo. Las labores ejecutadas en Power Query Online se detallan a continuación organizadas por cada entidad modificada:

#### 1. Entidad `LOG_AFLUENCIA_IOT`

* **Deduplicación de Telemetría de Tráfico:**
  * **Columnas:** `id_dispositivo` y `fecha_hora_lectura`
  * **Labor en Power Query:** Selección simultánea de las columnas `id_dispositivo` y `fecha_hora_lectura` (con `Ctrl`) $\rightarrow$ clic derecho $\rightarrow$ seleccionar **Quitar duplicados** (*Remove Duplicates*).
  * **Justificación Técnica:** Por latencia de red y reintentos automáticos de los sensores IoT, se originaron 28 registros duplicados exactos (~0.5% del volumen). Eliminarlos evita inflar artificialmente el aforo y la concurrencia, protegiendo el cálculo real de la tasa de conversión en tiendas.
  * **Acción M:** `Table.Distinct(PasoPrevio, {"id_dispositivo", "fecha_hora_lectura"})`

#### 2. Entidad `COMPROBANTE_PAGO`

* **Filtrado de Comprobantes para Hechos de Ventas Netas Efectivas:**
  * **Columna:** `estado`
  * **Labor en Power Query:** Clic en la flecha de filtro del encabezado de la columna `estado` $\rightarrow$ desmarcar `Anulado` y `Devuelto`, manteniendo únicamente **`Emitido`**.
  * **Justificación Técnica:** De los 23,664 tickets totales, 530 figuran como `Anulado` y 495 como `Devuelto`. Para el análisis de venta neta efectiva en `FACT_VENTAS`, estas transacciones no deben computarse como ingreso (se conservan en una consulta técnica secundaria para el análisis aislado de devoluciones).
  * **Acción M:** `Table.SelectRows(PasoPrevio, each ([estado] = "Emitido"))`

#### 3. Entidad `CLIENTE`

* **Imputación de Valores Nulos en Correo de Contacto:**
  * **Columna:** `email`
  * **Labor en Power Query:** Clic derecho sobre la columna `email` $\rightarrow$ **Reemplazar los valores...** (*Replace Values*). En *Valor que buscar*, dejar en blanco o escribir `null`; en *Reemplazar con*, colocar `"sin_correo@ripley.com.pe"`.
  * **Justificación Técnica:** 216 compradores no registraron correo electrónico en caja. La imputación previene valores nulos en el modelo semántico y facilita la segmentación de clientes sin canal digital de contacto.
  * **Acción M:** `Table.ReplaceValue(PasoPrevio, null, "sin_correo@ripley.com.pe", Replacer.ReplaceValue, {"email"})`

* **Imputación de Valores Nulos en Teléfono de Contacto:**
  * **Columna:** `telefono`
  * **Labor en Power Query:** Clic derecho sobre la columna `telefono` $\rightarrow$ **Reemplazar los valores...** $\rightarrow$ Valor a buscar: `null` $\rightarrow$ Reemplazar con: `"S/N"`.
  * **Justificación Técnica:** Los mismos 216 compradores omitieron su número telefónico. Reemplazar los nulos por un valor explícito (`"S/N"`) asegura que la dimensión `DIM_CLIENTE` mantenga un 100% de plenitud en sus atributos de texto y evita filtros vacíos en segmentaciones omnicanal.
  * **Acción M:** `Table.ReplaceValue(PasoPrevio, null, "S/N", Replacer.ReplaceValue, {"telefono"})`

#### 4. Entidad `PAGO_COMPROBANTE`

* **Sustitución de Nulos en Operaciones POS de Pagos en Efectivo:**
  * **Columna:** `numero_operacion_pos`
  * **Labor en Power Query:** Clic derecho sobre `numero_operacion_pos` $\rightarrow$ **Reemplazar los valores...** $\rightarrow$ Valor a buscar: `null` $\rightarrow$ Reemplazar con: `"N/A - EFECTIVO"`.
  * **Justificación Técnica:** 1,958 comprobantes pagados en efectivo carecen naturalmente de código de transacción POS. Asignar un valor explícito previene vacíos ambiguos en las auditorías de cobros y en los reportes por canal de recaudación.
  * **Acción M:** `Table.ReplaceValue(PasoPrevio, null, "N/A - EFECTIVO", Replacer.ReplaceValue, {"numero_operacion_pos"})`

### 3.3 Corrección
Ajusta valores atípicos y subsana incoherencias de lógica de negocio mediante columnas calculadas y condicionales. Las labores ejecutadas en Power Query Online se detallan a continuación organizadas por cada entidad modificada:

#### 1. Entidad `COMPROBANTE_PAGO`

* **Tratamiento y Acotamiento de Outliers en Tiempos de Atención:**
  * **Columna intervenida:** `tiempo_atencion_segundos` $\rightarrow$ Columna creada: `tiempo_atencion_ajustado`
  * **Labor en Power Query:** Pestaña *Agregar columna* $\rightarrow$ **Columna condicional**. Se define la regla:
    * Si `tiempo_atencion_segundos` es mayor que `900`, entonces `180` (o la mediana operacional de caja de 3 minutos).
    * De lo contrario, seleccionar columna `tiempo_atencion_segundos`.
    * Asignar tipo **Número entero** (`123`).
  * **Justificación Técnica:** Existen 215 transacciones con tiempos desproporcionados en el universo total (entre 3,600s y 4,200s, ~1 hora). Al haberse aplicado previamente el filtro de limpieza que conserva únicamente comprobantes emitidos, se acotan exactamente **207 registros** en la tabla activa (los 8 restantes correspondían a 5 comprobantes anulados y 3 devueltos ya depurados). Si no se acotan a la mediana (180s), el promedio de atención general se distorsiona severamente, invalidando los KPIs de productividad por cajero y sede.
  * **Acción M:**
    ```powerquery
    Table.AddColumn(PasoPrevio, "tiempo_atencion_ajustado", each if [tiempo_atencion_segundos] > 900 then 180 else [tiempo_atencion_segundos], Int64.Type)
    ```

#### 2. Entidad `CLIENTE`

* **Garantía de Integridad en Puntos de Fidelidad Ripley:**
  * **Columna intervenida:** `puntos_ripley_acumulados` $\rightarrow$ Columna creada: `puntos_validados`
  * **Labor en Power Query:** Pestaña *Agregar columna* $\rightarrow$ **Columna condicional**:
    * Si `es_titular_tarjeta_ripley` es igual a `0` (o `false`), entonces `0`.
    * De lo contrario, seleccionar columna `puntos_ripley_acumulados`.
    * Asignar tipo **Número entero** (`123`).
  * **Justificación Técnica:** Se detectaron 50 clientes regulares no titulares de Tarjeta Ripley que presentan saldos positivos de puntos por errores de sincronización operativa previa. El programa de fidelidad de Ripley restringe la acumulación de puntos exclusivamente a compras asociadas a la tarjeta; la corrección restablece la coherencia de negocio antes de cargar a `DIM_CLIENTE`.
  * **Acción M:**
    ```powerquery
    Table.AddColumn(PasoPrevio, "puntos_validados", each if [es_titular_tarjeta_ripley] = 0 or [es_titular_tarjeta_ripley] = false then 0 else [puntos_ripley_acumulados], Int64.Type)
    ```

#### 3. Entidad `DETALLE_COMPROBANTE`

* **Cálculo de Métrica Derivada de Margen Bruto a Nivel de Línea:**
  * **Columnas intervenidas:** `subtotal_linea`, `costo_unitario_historico`, `cantidad` $\rightarrow$ Columna creada: `margen_bruto_linea`
  * **Labor en Power Query:** Pestaña *Agregar columna* $\rightarrow$ **Columna personalizada**, con nombre `margen_bruto_linea` y la fórmula:
    ```powerquery
    [subtotal_linea] - ([costo_unitario_historico] * [cantidad])
    ```
    * Asignar tipo **Número decimal** (`1.2` / Moneda).
  * **Justificación Técnica:** Proporciona a nivel de grano atómico la rentabilidad monetaria directa de cada producto comercializado, permitiendo que la tabla de hechos `FACT_VENTAS` agregue el margen comercial sin recalcular costeo histórico dinámicamente en DAX.
  * **Acción M:**
    ```powerquery
    Table.AddColumn(PasoPrevio, "margen_bruto_linea", each [subtotal_linea] - ([costo_unitario_historico] * [cantidad]), type number)
    ```

### 3.4 Control de Calidad
Constituye la compuerta de aseguramiento (*Data Quality Gate*) previa a la combinación y carga hacia el esquema dimensional. Se formaliza mediante cuatro protocolos de control ejecutados directamente sobre el motor de Power Query Online:

#### Cuadro de Verificación de Calidad de Datos

| Protocolo de Calidad | Objeto Auditado | Regla / Métrica de Control | Resultado Esperado | Estado |
| :--- | :--- | :--- | :---: | :---: |
| **1. Integridad Referencial** | `DETALLE_COMPROBANTE` y `COMPROBANTE_PAGO` | Nulos en claves foráneas (`id_producto`, `id_comprobante`, `id_tienda`, `id_caja`, `id_cliente`, `id_empleado`). | 0 nulos (100% plenitud) | Conforme |
| **2. Validez de Rangos Operativos** | `DETALLE_COMPROBANTE` y `COMPROBANTE_PAGO` | `cantidad > 0`, `precio_unitario_venta > 0`, `descuento_unitario >= 0`, `tiempo_atencion_ajustado <= 900`. | 0 violaciones | Conforme |
| **3. Reconciliación de Volúmenes Post-Limpieza** | Todas las consultas transformadas | Cuadre exacto de filas netas efectivas tras aplicar filtros y deduplicación. | Ventas: 50,045 filas<br>Tickets: 22,639 filas<br>IoT: 5,208 filas | Conforme |
| **4. Plenitud de Atributos Críticos** | `CLIENTE` | Cero valores nulos en `email` y `telefono` tras la imputación controlada. | 0% vacíos (3,501 válidos) | Conforme |

---

#### Protocolos Detallados de Ejecución en Power Query Online

##### Protocolo 1: Integridad Referencial (Cero Nulos en Claves Foráneas)
* **Objetivo:** Asegurar que ninguna fila de hechos quede huérfana al cruzarse con las dimensiones.
* **Labor en Power Query:**
  1. En `DETALLE_COMPROBANTE`, inspeccionar la barra verde de perfilado de calidad en las columnas `id_comprobante` e `id_producto`.
  2. En `COMPROBANTE_PAGO`, inspeccionar la barra de calidad en `id_tienda`, `id_caja`, `id_cliente` e `id_empleado`.
* **Criterio de Aceptación:** La barra debe indicar **100% Válido, 0% Error, 0% Vacío**.
* **Acción M de Auditoría:**
  ```powerquery
  // Verificar que el filtro de filas nulas retorne tabla vacía (0 registros)
  Table.SelectRows(PasoPrevio, each [id_producto] = null or [id_comprobante] = null)
  ```

##### Protocolo 2: Validez de Rangos Numéricos de Negocio
* **Objetivo:** Prevenir valores negativos o ceros en importes transaccionales y validar el tope de outliers en tiempos.
* **Labor en Power Query:**
  1. En `DETALLE_COMPROBANTE`, desplegar el filtro de `cantidad`: verificar que el valor mínimo sea $\ge 1$.
  2. En `DETALLE_COMPROBANTE`, desplegar filtro de `precio_unitario_venta`: confirmar que no existan valores $\le 0$.
  3. En `COMPROBANTE_PAGO`, inspeccionar `tiempo_atencion_ajustado`: verificar que el histograma de valores culmine en un máximo de **900 segundos** (confirmando que los 207 registros extremos fueron debidamente acotados).
* **Criterio de Aceptación:** 0 registros con cantidades o importes negativos; tiempo máximo acotado $\le 900$.

##### Protocolo 3: Reconciliación y Balance de Masas (Volumen Origen vs. Limpio)
* **Objetivo:** Cuadrar la contabilidad de registros eliminados e imputados para justificar las cifras del informe.
* **Labor en Power Query:** Aplicar `Transformar` > `Contar filas` en cada consulta crítica para contrastar contra el balance oficial:
  * **`DETALLE_COMPROBANTE`:** Exactamente **50,045 filas** (conserva el 100% del grano de ventas).
  * **`COMPROBANTE_PAGO`:** Pasa de 23,664 originales a **22,639 filas** (se valida el descarte exacto de **1,025 comprobantes**: 530 anulados + 495 devueltos).
  * **`LOG_AFLUENCIA_IOT`:** Pasa de 5,236 a **5,208 filas** (se valida la eliminación exacta de **28 lecturas duplicadas**).
  * **`CLIENTE`:** Mantiene sus **3,501 registros**, pero con 0% de nulos en `email` y `telefono`.
* **Criterio de Aceptación:** Cuadre al 100% sin discrepancias numéricas en ninguna de las consultas.

##### Protocolo 4: Validación del Patrón de Negocio (Consistencia de Ratios)
* **Objetivo:** Verificar que las transformaciones no hayan desvirtuado el comportamiento comercial ni el cuello de botella en cajas modelado para el mes de campaña (julio 2026).
* **Labor en Power Query (Auditoría Temporal):**
  1. En `COMPROBANTE_PAGO`, agregar temporalmente una **Columna personalizada** desde la pestaña *Agregar columna* (se utiliza columna personalizada en lugar de condicional debido a que la interfaz visual de condiciones evalúa cláusulas disyuntivas `"O si"`, requiriendo aquí una condición lógica compuesta con operador `"and"`):
     * **Nombre:** `franja_horaria`
     * **Fórmula M:**
       ```powerquery
       if Time.Hour([Hora_Emision]) >= 18 and Time.Hour([Hora_Emision]) <= 20 then "Pico (18:00-20:59)" else "Diurno (10:00-17:59)"
       ```
  2. En la pestaña *Transformar* $\rightarrow$ **Agrupar por**: agrupar por `franja_horaria` con la operación *Contar filas*. Se obtienen exactamente **11,439 tickets diurnos** y **11,200 tickets en pico**.
  3. En `LOG_AFLUENCIA_IOT`, aplicar la misma **Columna personalizada** sobre `Hora_Lectura`:
     ```powerquery
     if Time.Hour([Hora_Lectura]) >= 18 and Time.Hour([Hora_Lectura]) <= 20 then "Pico (18:00-20:59)" else "Diurno (10:00-17:59)"
     ```
     Agrupar por `franja_horaria` con la operación *Suma* sobre la columna `conteo_entradas`. En la tabla limpia (tras eliminar los 28 registros duplicados en el paso de limpieza) se obtienen exactamente **61,192 visitantes diurnos** y **96,857 visitantes en pico** (frente a los 61,496 y 97,380 brutos de origen, confirmando el descarte de 304 entradas infladas por duplicidad en diurno y 523 en pico).
  4. Eliminar los pasos de prueba de agrupación y columna personalizada en el panel de pasos aplicados para conservar la consulta en su estado de modelado dimensional.
* **Métrica Evaluada (Conversión Neta de Tráfico a Ventas):**
  * **Horario Diurno (10:00 a 17:59):** $\frac{11,439 \text{ tickets}}{61,192 \text{ visitantes}} \rightarrow$ **18.7% de conversión**.
  * **Horario Pico Nocturno (18:00 a 20:59):** $\frac{11,200 \text{ tickets}}{96,857 \text{ visitantes}} \rightarrow$ **11.6% de conversión** (caída de 7.1 puntos porcentuales por saturación de cajas y filas de espera).
* **Criterio de Aceptación:** El ratio de conversión en horas punta cae sensiblemente (~7.1 puntos porcentuales) frente al horario regular, validando la hipótesis de negocio del proyecto sin distorsión por la limpieza de datos.

### 3.5 Mapeo de Datos (Desnormalización hacia Esquema Kimball)
Se aplican operaciones de combinación (*Merge Queries*) en Power Query Online para estructurar las 6 dimensiones conformadas y las 2 tablas de hechos requeridas, integrando exclusivamente las entidades seleccionadas:

#### Matriz de Mapeo de Entidades a Elementos Dimensionales

| Elemento Dimensional | Tipo de Objeto | Entidades Fuente Seleccionadas | Técnica de Transformación / Mapeo | Justificación Técnica de Negocio |
| :--- | :---: | :--- | :--- | :--- |
| **`DIM_PRODUCTO`** | Dimensión | `PRODUCTO`, `SUBCATEGORIA`, `CATEGORIA`, `LINEA_COMERCIAL`, `MARCA` | Combinación jerárquica (*Merge*) en una sola tabla plana. | Elimina múltiples relaciones para análisis ágil por categoría, línea y marcas propias. |
| **`DIM_TIENDA`** | Dimensión | `TIENDA`, `UBIGEO` | Combinación (*Merge*) con departamento, provincia y distrito. | Habilita filtros y segmentaciones geográficas unificadas por sede física. |
| **`DIM_PERSONAL`** | Dimensión | `EMPLEADO`, `ROL_EMPLEADO` | Combinación (*Merge*) de datos personales y cargo. | Permite medir tiempos y rendimiento individual de colaboradores en cajas. |
| **`DIM_CLIENTE`** | Dimensión | `CLIENTE`, `TIPO_CLIENTE` | Combinación (*Merge*) de padrón y segmento de fidelidad. | Permite segmentar el comportamiento de clientes con Tarjeta Ripley vs. regulares. |
| **`DIM_CAJA`** | Dimensión | `CAJA_POS` | Mapeo y tipificación directa. | Segmenta transacciones entre Cajas Tradicionales y terminales Self-Checkout. |
| **`DIM_METODO_PAGO`** | Dimensión | `METODO_PAGO` | Mapeo y tipificación directa. | Cruce de ventas contra el canal de pago (Tarjeta Ripley, Débito, Efectivo, Billetera Digital). |
| **`FACT_VENTAS`** | Tabla de Hechos (Atómica) | `DETALLE_COMPROBANTE`, `COMPROBANTE_PAGO`, `PAGO_COMPROBANTE` | Combinación a nivel de línea con cabecera y puente de pago. | Cada fila representa un ítem vendido con sus tiempos de atención y método de pago heredado. |
| **`FACT_AFLUENCIA_TIENDA`** | Tabla de Hechos (Periódica) | `LOG_AFLUENCIA_IOT`, `DISPOSITIVO_SENSOR`, `ZONA_TIENDA` | Combinación de telemetría por sensor, zona y tienda. | Registra entradas, salidas y aforo instantáneo para cálculo de conversión contra ventas. |

```mermaid
flowchart TD
    subgraph DIMS ["Mapeo de Dimensiones (Merge Queries)"]
        P1["PRODUCTO"] --> D_PROD["DIM_PRODUCTO"]
        P2["SUBCATEGORIA"] --> D_PROD
        P3["CATEGORIA"] --> D_PROD
        P4["LINEA_COMERCIAL"] --> D_PROD
        P5["MARCA"] --> D_PROD

        T1["TIENDA"] --> D_TIENDA["DIM_TIENDA"]
        T2["UBIGEO"] --> D_TIENDA

        E1["EMPLEADO"] --> D_PERS["DIM_PERSONAL"]
        E2["ROL_EMPLEADO"] --> D_PERS

        C1["CLIENTE"] --> D_CLI["DIM_CLIENTE"]
        C2["TIPO_CLIENTE"] --> D_CLI

        CA1["CAJA_POS"] --> D_CAJA["DIM_CAJA"]
        M1["METODO_PAGO"] --> D_PAGO["DIM_METODO_PAGO"]
    end

    subgraph FACTS ["Mapeo de Tablas de Hechos"]
        DC["DETALLE_COMPROBANTE (50k)"] --> F_VENTAS["FACT_VENTAS"]
        CP["COMPROBANTE_PAGO (23k)"] --> F_VENTAS
        PC["PAGO_COMPROBANTE (23k)"] --> F_VENTAS

        IOT["LOG_AFLUENCIA_IOT (5k)"] --> F_AFLU["FACT_AFLUENCIA_TIENDA"]
        SEN["DISPOSITIVO_SENSOR"] --> F_AFLU
        ZON["ZONA_TIENDA"] --> F_AFLU
    end
```

---

#### Procedimiento Técnico Detallado de Mapeo en Power Query Online

A continuación se detalla la secuencia de operaciones paso a paso para construir cada elemento dimensional:

##### 1. Construcción de `DIM_PRODUCTO` (Aplanamiento de Catálogo)
* **Consulta Base:** `PRODUCTO` (renombrar a `DIM_PRODUCTO`).
* **Operaciones de Combinación (*Merge Queries*):**
  1. Pestaña *Inicio* $\rightarrow$ **Combinar consultas**:
     * Tabla izquierda: `DIM_PRODUCTO` (`id_subcategoria`).
     * Tabla derecha: `SUBCATEGORIA` (`id_subcategoria`).
     * Tipo de combinación: **Externa izquierda** (*Left Outer*).
     * Expandir columnas: `nombre_subcategoria`, `id_categoria`.
  2. Combinar con `CATEGORIA`:
     * Clave: `id_categoria`.
     * Expandir columnas: `nombre_categoria`, `id_linea`.
  3. Combinar con `LINEA_COMERCIAL`:
     * Clave: `id_linea`.
     * Expandir columnas: `nombre_linea`.
  4. Combinar con `MARCA`:
     * Clave: `id_marca`.
     * Expandir columnas: `nombre_marca`, `es_marca_propia`.
* **Limpieza y Renombramiento de Columnas:** Eliminar claves foráneas intermedias (`id_subcategoria`, `id_categoria`, `id_linea`, `id_marca`) y atributos sobrantes (`id_proveedor`, `codigo_barras`, `costo_estandar`, `estado`, `requiere_despacho`); renombrar `nombre_linea` $\rightarrow$ **`departamento_comercial`**, conservando `id_producto` como clave principal.

##### 2. Construcción de `DIM_TIENDA` (Jerarquía Geográfica)
* **Consulta Base:** `TIENDA` (renombrar a `DIM_TIENDA`).
* **Operaciones de Combinación:**
  1. *Combinar consultas* con `UBIGEO`:
     * Clave de enlace: `id_ubigeo` (ambas en formato `Texto`).
     * Tipo de combinación: **Externa izquierda**.
     * Expandir columnas: `departamento`, `provincia`, `distrito`.
* **Limpieza y Renombramiento de Columnas:** Quitar `id_ubigeo`, `direccion` y `estado`; renombrar `nombre` $\rightarrow$ **`nombre_tienda`**, dejando los atributos geográficos y físicos asociados a `id_tienda`.

##### 3. Construcción de `DIM_PERSONAL` (Colaboradores y Roles)
* **Consulta Base:** `EMPLEADO` (renombrar a `DIM_PERSONAL`).
* **Operaciones de Combinación:**
  1. *Combinar consultas* con `ROL_EMPLEADO`:
     * Clave de enlace: `id_rol`.
     * Expandir columna: `nombre_rol`.
* **Limpieza y Renombramiento de Columnas:** Combinar `nombres` + `apellidos` en **`nombre_completo`**, renombrar `nombre_rol` $\rightarrow$ **`cargo`**, mantener `dni` y `fecha_ingreso`, y eliminar `id_rol`, `id_tienda_base` y `estado`.

##### 4. Construcción de `DIM_CLIENTE` (Padrón y Segmento)
* **Consulta Base:** `CLIENTE` (renombrar a `DIM_CLIENTE`).
* **Operaciones de Combinación:**
  1. *Combinar consultas* con `TIPO_CLIENTE`:
     * Clave de enlace: `id_tipo_cliente`.
     * Expandir columna: `nombre_tipo`.
* **Limpieza y Renombramiento de Columnas:** Combinar `nombres` + `apellidos` en **`nombre_completo`**, renombrar `nombre_tipo` $\rightarrow$ **`tipo_cliente`**, mantener `numero_documento`, `es_titular_tarjeta_ripley` y `puntos_validados`, y eliminar `id_tipo_cliente`, `id_tipo_doc`, `email`, `telefono`, `fecha_registro` y `puntos_ripley_acumulados`.

##### 5. Dimensiones de Pase Directo (`DIM_CAJA` y `DIM_METODO_PAGO`)
* Renombrar `CAJA_POS` $\rightarrow$ **`DIM_CAJA`**. Eliminar `id_tienda` y `mac_address`; renombrar `piso_ubicacion` $\rightarrow$ **`numero_piso`** y `estado` $\rightarrow$ **`estado_caja`**.
* Renombrar `METODO_PAGO` $\rightarrow$ **`DIM_METODO_PAGO`**. Renombrar `descripcion` $\rightarrow$ **`tipo_metodo_pago`** (conservando `id_metodo_pago`, `codigo_metodo` y `aplica_comision`).

##### 6. Generación de Dimensiones Conformadas Sintéticas (`DIM_FECHA` y `DIM_HORA`)
Las bases transaccionales OLTP no contienen tablas de calendario ni reloj. Para habilitar el cruce analítico (*Drill-Across*) entre ventas y telemetría IoT por día y franja horaria, ambas dimensiones se generan algorítmicamente en Power Query Online mediante **Obtener datos $\rightarrow$ Consulta en blanco** (*Blank Query*) y renombramiento de consulta:

* **`DIM_FECHA` (Julio 2026 - 31 días):** Genera la clave entera `id_fecha` (`YYYYMMDD`) y los atributos `fecha`, `anio`, `trimestre`, `mes`, `nombre_mes`, `dia`, `nombre_dia`, `numero_dia_semana`, `es_fin_de_semana`, `es_feriado` (23, 28 y 29 de julio) y `temporada_comercial` (`Fiestas Patrias` del 15 al 31 de julio / `Regular`).
  ```powerquery
  let
      FechaInicio = #date(2026, 7, 1),
      FechaFin = #date(2026, 7, 31),
      Dias = Duration.Days(FechaFin - FechaInicio) + 1,
      ListaFechas = List.Dates(FechaInicio, Dias, #duration(1, 0, 0, 0)),
      TablaBase = Table.FromList(ListaFechas, Splitter.SplitByNothing(), {"fecha"}, null, ExtraValues.Error),
      TipoFecha = Table.TransformColumnTypes(TablaBase, {{"fecha", type date}}),
      ConIdFecha = Table.AddColumn(TipoFecha, "id_fecha", each Date.Year([fecha]) * 10000 + Date.Month([fecha]) * 100 + Date.Day([fecha]), Int64.Type),
      ConAnio = Table.AddColumn(ConIdFecha, "anio", each Date.Year([fecha]), Int64.Type),
      ConTrimestre = Table.AddColumn(ConAnio, "trimestre", each Date.QuarterOfYear([fecha]), Int64.Type),
      ConMes = Table.AddColumn(ConTrimestre, "mes", each Date.Month([fecha]), Int64.Type),
      ConNombreMes = Table.AddColumn(ConMes, "nombre_mes", each Date.MonthName([fecha], "es-PE"), type text),
      ConDia = Table.AddColumn(ConNombreMes, "dia", each Date.Day([fecha]), Int64.Type),
      ConNombreDia = Table.AddColumn(ConDia, "nombre_dia", each Date.DayOfWeekName([fecha], "es-PE"), type text),
      ConDiaSemana = Table.AddColumn(ConNombreDia, "numero_dia_semana", each Date.DayOfWeek([fecha], Day.Monday) + 1, Int64.Type),
      ConFinSemana = Table.AddColumn(ConDiaSemana, "es_fin_de_semana", each if [numero_dia_semana] >= 6 then true else false, type logical),
      ConFeriado = Table.AddColumn(ConFinSemana, "es_feriado", each Date.Month([fecha]) = 7 and List.Contains({23, 28, 29}, Date.Day([fecha])), type logical),
      ConTemporada = Table.AddColumn(ConFeriado, "temporada_comercial", each if Date.Month([fecha]) = 7 and Date.Day([fecha]) >= 15 then "Fiestas Patrias" else "Regular", type text)
  in
      ConTemporada
  ```
* **`DIM_HORA` (1,440 minutos del día):** Genera la clave entera `id_hora` (`HHMM`) junto con `hora_entera`, `minuto`, `franja_horaria`, `tipo_horario` (`Hora Pico`, `Hora Valle`, `Hora Normal`) y `turno`.
  ```powerquery
  let
      ListaMinutos = {0..1439},
      TablaBase = Table.FromList(ListaMinutos, Splitter.SplitByNothing(), {"minuto_dia"}, null, ExtraValues.Error),
      ConHora = Table.AddColumn(TablaBase, "hora_entera", each Number.IntegerDivide([minuto_dia], 60), Int64.Type),
      ConMinuto = Table.AddColumn(ConHora, "minuto", each Number.Mod([minuto_dia], 60), Int64.Type),
      ConIdHora = Table.AddColumn(ConMinuto, "id_hora", each [hora_entera] * 100 + [minuto], Int64.Type),
      ConFranja = Table.AddColumn(ConIdHora, "franja_horaria", each Text.PadStart(Text.From([hora_entera]), 2, "0") & ":00 - " & Text.PadStart(Text.From([hora_entera] + 1), 2, "0") & ":00", type text),
      ConTipoHorario = Table.AddColumn(ConFranja, "tipo_horario", each if [hora_entera] >= 18 and [hora_entera] <= 20 then "Hora Pico" else if [hora_entera] >= 10 and [hora_entera] <= 12 then "Hora Valle" else "Hora Normal", type text),
      ConTurno = Table.AddColumn(ConTipoHorario, "turno", each if [hora_entera] < 12 then "Mañana" else if [hora_entera] < 18 then "Tarde" else "Noche", type text),
      Final = Table.RemoveColumns(ConTurno, {"minuto_dia"})
  in
      Final
  ```

##### 7. Construcción de `FACT_VENTAS` (Hechos Atómicos de Venta)
* **Consulta Base:** `DETALLE_COMPROBANTE` (renombrar a `FACT_VENTAS`).
* **Operaciones de Combinación:**
  1. **Incorporación de Cabecera:** *Combinar consultas* con `COMPROBANTE_PAGO`:
     * Clave de enlace: `id_comprobante`.
     * Tipo: **Interna** (*Inner* — solo filas coincidentes, descartando automáticamente las líneas de detalle pertenecientes a comprobantes anulados o devueltos filtrados en la limpieza).
     * Expandir columnas: `id_tienda`, `id_caja`, `id_empleado`, `id_cliente`, `id_fecha`, `id_hora`, `tiempo_atencion_ajustado` (asegurando su tipo **Número entero** `123`).
  2. **Incorporación de Medio de Pago:** *Combinar consultas* con `PAGO_COMPROBANTE`:
     * Clave de enlace: `id_comprobante`.
     * Tipo: **Externa izquierda**.
     * Expandir columnas: `id_metodo_pago`.
* **Optimización VertiPaq y Renombramiento:** Eliminar `id_detalle` (alta cardinalidad sin uso analítico) y columnas textuales o temporales redundantes de cabecera; renombrar `id_comprobante` $\rightarrow$ **`numero_ticket`**, `cantidad` $\rightarrow$ **`cantidad_unidades`**, `subtotal_linea` $\rightarrow$ **`monto_total_venta`**, `margen_bruto_linea` $\rightarrow$ **`margen_bruto`** y `tiempo_atencion_ajustado` $\rightarrow$ **`tiempo_atencion_caja_seg`**; conservar todas las llaves foráneas hacia las dimensiones y las métricas (`cantidad_unidades`, `precio_unitario_venta`, `costo_unitario_historico`, `descuento_unitario`, `monto_total_venta`, `margen_bruto`, `tiempo_atencion_caja_seg`).

##### 8. Construcción de `FACT_AFLUENCIA_TIENDA` (Hechos de Telemetría IoT)
* **Consulta Base:** `LOG_AFLUENCIA_IOT` (renombrar a `FACT_AFLUENCIA_TIENDA`).
* **Operaciones de Combinación:**
  1. *Combinar consultas* con `DISPOSITIVO_SENSOR`:
     * Clave de enlace: `id_dispositivo`.
     * Expandir columna: `id_zona`.
  2. *Combinar consultas* con `ZONA_TIENDA`:
     * Clave de enlace: `id_zona`.
     * Expandir columna: `id_tienda`.
* **Limpieza y Renombramiento de Columnas:** Eliminar `id_log`, `id_dispositivo`, `id_zona`, `fecha_hora_lectura`, `Fecha_Lectura` y `Hora_Lectura`; renombrar `conteo_entradas` $\rightarrow$ **`cantidad_personas_ingreso`**, `conteo_salidas` $\rightarrow$ **`cantidad_personas_salida`** y `aforo_instantaneo_calculado` $\rightarrow$ **`aforo_promedio_ocupado`**; conservar `id_fecha`, `id_hora`, `id_tienda`, `cantidad_personas_ingreso`, `cantidad_personas_salida` y `aforo_promedio_ocupado`.

---

#### Política de Carga en el Modelo Semántico (*Enable/Disable Load*)
Para evitar la proliferación de tablas puente o intermedias en la vista de informe, se establece la siguiente directiva técnica:

* **Tablas con Carga Habilitada (10 objetos visibles):**
  * Dimensiones (8): `DIM_PRODUCTO`, `DIM_TIENDA`, `DIM_PERSONAL`, `DIM_CLIENTE`, `DIM_CAJA`, `DIM_METODO_PAGO`, `DIM_FECHA`, `DIM_HORA`.
  * Hechos (2): `FACT_VENTAS`, `FACT_AFLUENCIA_TIENDA`.
* **Consultas Técnicas con Carga Deshabilitada (11 objetos de staging):**
  * Hacer clic derecho sobre la consulta $\rightarrow$ desmarcar **Habilitar carga** (*Enable Load*):
  * `UBIGEO`, `ROL_EMPLEADO`, `LINEA_COMERCIAL`, `CATEGORIA`, `SUBCATEGORIA`, `MARCA`, `TIPO_CLIENTE`, `PAGO_COMPROBANTE`, `COMPROBANTE_PAGO`, `ZONA_TIENDA`, `DISPOSITIVO_SENSOR`.

---

## 4. Fase de Carga

Una vez completadas las etapas de transformación, control de calidad y mapeo en Power Query Online, se procede a materializar los datos en el motor analítico para su consumo en reportes:

### 4.1 Destinos y Ejecución de Carga en Power BI Web
1. **Aplicación de Consultas (*Save & Close*):**
   * Al guardar y cerrar el editor de Power Query Online, Power BI Service ejecuta las transformaciones sobre las **10 tablas habilitadas** (8 dimensiones + 2 tablas de hechos) y las comprime en memoria dentro del motor tabular **VertiPaq** del **Modelo Semántico**.
   * Las 11 consultas intermedias (*staging*) con *Enable Load* desmarcado actúan únicamente en tiempo de evaluación para alimentar los *Merge Queries* y no ocupan espacio en el modelo final.
2. **Destino Físico Opcional (Data Warehouse MySQL `ripley_dw`):**
   * Los datos transformados pueden sincronizarse hacia las tablas físicas correspondientes en `ripley_dw` para persistencia corporativa.

### 4.2 Configuración del Modelo Semántico (Vista de Modelo)
En la **Vista de Modelo** (*Model View*) de Power BI Web se ejecutan tres acciones técnicas clave:

1. **Validación de Unicidad y Tabla de Fechas (Equivalente a Llaves Primarias):**
   * El motor tabular VertiPaq no utiliza restricciones DDL `PRIMARY KEY` explícitas como una base relacional SQL; en su lugar, valida la **unicidad del 100%** en el extremo **`1`** de cada relación (`1` $\rightarrow$ `*`) al momento de conectarla y en cada actualización de datos.
   * **Marcar Tabla de Fechas:** Hacer clic derecho sobre **`DIM_FECHA`** $\rightarrow$ **Marcar como tabla de fechas** (*Mark as date table*) y seleccionar la columna `fecha` para habilitar funciones nativas de inteligencia de tiempo en DAX.

2. **Establecimiento de las 11 Relaciones de la Constelación de Hechos:**
   Conectar únicamente mediante relaciones activas de **Uno a Varios (`1` $\rightarrow$ `*`)** con **dirección de filtro cruzado Única** (*Single* — de dimensión hacia hecho, evitando filtros bidireccionales que generen ambigüedad):

   | # | Tabla Dimensión (Lado `1`) | Columna Llave | Tabla de Hechos (Lado `*`) | Columna Foránea | Filtro Cruzado |
   | :-: | :--- | :--- | :--- | :--- | :---: |
   | **1** | `DIM_FECHA` | `id_fecha` | `FACT_VENTAS` | `id_fecha` | Único |
   | **2** | `DIM_HORA` | `id_hora` | `FACT_VENTAS` | `id_hora` | Único |
   | **3** | `DIM_TIENDA` | `id_tienda` | `FACT_VENTAS` | `id_tienda` | Único |
   | **4** | `DIM_PRODUCTO` | `id_producto` | `FACT_VENTAS` | `id_producto` | Único |
   | **5** | `DIM_CAJA` | `id_caja` | `FACT_VENTAS` | `id_caja` | Único |
   | **6** | `DIM_PERSONAL` | `id_empleado` | `FACT_VENTAS` | `id_empleado` | Único |
   | **7** | `DIM_METODO_PAGO` | `id_metodo_pago` | `FACT_VENTAS` | `id_metodo_pago` | Único |
   | **8** | `DIM_CLIENTE` | `id_cliente` | `FACT_VENTAS` | `id_cliente` | Único |
   | **9** | `DIM_FECHA` | `id_fecha` | `FACT_AFLUENCIA_TIENDA` | `id_fecha` | Único |
   | **10** | `DIM_HORA` | `id_hora` | `FACT_AFLUENCIA_TIENDA` | `id_hora` | Único |
   | **11** | `DIM_TIENDA` | `id_tienda` | `FACT_AFLUENCIA_TIENDA` | `id_tienda` | Único |

3. **Higiene de la Vista de Informe:**
   * Ocultar (*Hide in report view*) todas las llaves foráneas `id_*` en `FACT_VENTAS` y `FACT_AFLUENCIA_TIENDA` para obligar a que todo filtro o segmentación en los gráficos provenga exclusivamente de las 8 dimensiones conformadas.

### 4.3 Modelo Resultante (Fact Constellation) y Consideraciones DAX
* **Dimensiones Conformes Compartidas (*Drill-Across*):** `DIM_FECHA`, `DIM_HORA` y `DIM_TIENDA` filtran simultáneamente a `FACT_VENTAS` y a `FACT_AFLUENCIA_TIENDA`, permitiendo calcular la **Tasa de Conversión (%)** en cualquier franja horaria o sede.
* **Precisión en Métricas Semiaditivas y de Cabecera (DAX):**
  * *Tiempo Promedio de Atención por Ticket:* Al repetirse `tiempo_atencion_caja_seg` en cada línea del mismo comprobante, debe promediarse por ticket único (`AVERAGEX(VALUES(FACT_VENTAS[numero_ticket]), CALCULATE(MAX(FACT_VENTAS[tiempo_atencion_caja_seg])))`).
  * *Saturación de Aforo (%):* Se calcula dinámicamente dividiendo el promedio de `aforo_promedio_ocupado` entre `MAX(DIM_TIENDA[aforo_maximo])`.

---

## 5. Bitácora de Implementación en Power BI Web

A continuación se registrarán las evidencias técnicas, capturas y consultas M conformadas durante la ejecución práctica en la plataforma Power BI Service:

### Registro de Pasos Ejecutados en Power Query Online

| Fecha | Etapa | Tabla / Consulta | Operación Realizada | Estado / Observación |
| :---: | :---: | :--- | :--- | :---: |
| 2026-10-19 | Extracción | `ripley_oltp_data.xlsx` | Conexión e importación de las 18 hojas seleccionadas | Pendiente en UI |
| 2026-10-19 | Estandarización | `CLIENTE` | Conversión de `numero_documento` a tipo Texto | Pendiente en UI |
| 2026-10-19 | Limpieza | `LOG_AFLUENCIA_IOT` | Quitar duplicados por sensor y marca temporal | Pendiente en UI |
| 2026-10-19 | Limpieza | `COMPROBANTE_PAGO` | Filtrado de estado = "Emitido" | Pendiente en UI |
| 2026-10-19 | Corrección | `COMPROBANTE_PAGO` | Imputación de outliers de tiempo > 900s | Pendiente en UI |
| 2026-10-19 | Mapeo | `DIM_PRODUCTO` | Combinación de Producto con Categorías y Marca | Pendiente en UI |
| 2026-10-19 | Mapeo | `FACT_VENTAS` | Fusión de Detalle con Cabecera de Comprobante | Pendiente en UI |
| 2026-10-19 | Carga | Modelo Semántico | Creación de relaciones 1:* en vista de modelo | Pendiente en UI |
