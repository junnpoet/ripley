# Arquitectura de Big Data con Datos Abiertos: Proyecto Ripley Perú

## 1. Justificación y Selección de la Fuente de Datos Abiertos

### Fuente Seleccionada
* **Entidad emisora:** Servicio Nacional de Meteorología e Hidrología del Perú (**SENAMHI**).
* **Plataforma:** Plataforma Nacional de Datos Abiertos del Perú ([datosabiertos.gob.pe](https://www.datosabiertos.gob.pe/)).
* **Conjunto de datos:** *Datos Horarios de Estaciones Meteorológicas Automáticas (EMAs)* a nivel nacional.
* **Variables clave:** Temperatura del aire (°C), Precipitación/Lluvia acumulada (mm), Humedad relativa (%) y Radiación UV.
* **Formato y frecuencia:** API REST / Archivos CSV actualizados de forma horaria y diaria.

### Sentido y Utilidad para el Objetivo de Ripley
El problema central del proyecto Ripley es la **pérdida de ventas por abandono de compras en horas pico**, originada por una dotación rígida de cajeros y desbordes de aforo no anticipados.

El clima es la variable exógena con mayor impacto directo en la dinámica de visitas al retail físico en Lima y Arequipa:
1. **Efecto Refugio vs. Intención de Compra:** En días con anomalías térmicas (olas de calor o frío brusco), los centros comerciales experimentan alzas súbitas de tráfico peatonal ("efecto refugio" por aire acondicionado). Sin embargo, este flujo no siempre se traduce en compra inmediata. Discriminar este fenómeno evita saturar cajas innecesariamente o, por el contrario, anticipar dotación cuando el clima sí gatilla compra estacional (ej. casacas o ventiladores).
2. **Previsión de Picos de Afluencia Intradía:** Las lluvias atípicas o cambios bruscos de temperatura desplazan las horas pico habituales (retrasando o adelantando la llegada de clientes). Al correlacionar la serie de tiempo climática con el flujo de aforo, el equipo de operaciones puede predecir con 2 a 4 horas de anticipación la necesidad de habilitar cajas adicionales y módulos de *Self-Checkout*.

---

## 2. Arquitectura de Big Data en Google Cloud Platform (GCP)

Se propone una arquitectura moderna de tipo **Lakehouse serverless** sobre Google Cloud Platform, optimizada para procesar simultáneamente flujos en tiempo real (sensores IoT) y cargas analíticas (ventas POS y datos abiertos).

```mermaid
flowchart LR
    subgraph INGESTION["1. Ingesta de Datos"]
        IoT["Sensores IoT / Aforo<br/>(Conteo de personas)"] -->|Streaming JSON| PS["Cloud Pub/Sub"]
        POS["BD Transaccional POS<br/>(Ventas y Tickets)"] -->|CDC en tiempo real| DS["Datastream"]
        SENAMHI["Datos Abiertos SENAMHI<br/>(PNDA API / CSV)"] -->|Batch Horario| CF["Cloud Functions / Run"]
    end

    subgraph STORAGE_PROCESSING["2. Almacenamiento y Procesamiento (GCP)"]
        PS -->|Flujo continuo| DF["Cloud Dataflow<br/>(Apache Beam)"]
        DS -->|Replica cambios| GCS["Cloud Storage (GCS)<br/><i>Zona Raw / Bronze</i>"]
        CF -->|Descarga lotes| GCS
        
        DF -->|Ventanas de 10 min| BQ["BigQuery (Lakehouse)<br/><i>Capas Silver & Gold</i>"]
        GCS -->|Carga externa / ELT| BQ
        
        DFORM["Dataform / SQL ELT"] -->|Transformación dimensional| BQ
    end

    subgraph CONSUMPTION["3. Analítica y Toma de Decisiones"]
        BQ --> BQML["BigQuery ML<br/>(Forecasting de Afluencia)"]
        BQ --> BI["Dashboards Operativos<br/>(Looker / Power BI)"]
        BQML --> ALERT["Alertas a Tienda<br/>(Apertura preventiva de cajas)"]
    end
```

---

## 3. Componentes Tecnológicos y Flujo de Datos

### 3.1. Capa de Ingesta
* **Cloud Pub/Sub:** Ingiere la telemetría continua de los sensores infrarrojos/cámaras de conteo peatonal ubicadas en los accesos de tienda. Maneja picos masivos de eventos por segundo sin degradación.
* **Datastream (CDC):** Captura de datos de cambio (*Change Data Capture*) sin servidor desde el motor transaccional de ventas (POS/ERP). Extrae cada venta emitida sin impactar el rendimiento de las cajas.
* **Cloud Functions + Cloud Scheduler:** Microservicio programado que consulta cada hora la API de datos abiertos del SENAMHI correspondiente a las estaciones de Lima (Jockey Plaza, San Miguel) y Arequipa, depositando los registros climáticos en el lago de datos.

### 3.2. Capa de Almacenamiento y Lago de Datos (Lakehouse)
* **Cloud Storage (GCS) - Capa Bronce (Raw):** Almacenamiento inmutable y de bajo costo para el histórico crudo de archivos de Open Data y logs de eventos.
* **BigQuery - Capas Plata y Oro:** Actúa como el Data Warehouse / Lakehouse central:
  * **Capa Plata (Limpia y Conformada):** Datos limpios, deduplicados y estandarizados. Tablas particionadas por fecha y clusterizadas por tienda (`id_tienda`).
  * **Capa Oro (Modelo Dimensional Kimball):** Tablas de hechos (`FACT_VENTAS`, `FACT_AFLUENCIA_TIENDA`) enriquecidas con la dimensión climática (`DIM_CLIMA`) para análisis analítico rápido.

### 3.3. Capa de Procesamiento y Modelado
* **Cloud Dataflow (Apache Beam):** Pipeline administrado de procesamiento distribuido. Agrupa en ventanas de tiempo (ej. intervalos de 10 minutos) la afluencia de personas y calcula métricas de densidad antes de insertarlas en BigQuery.
* **Dataform (ELT en BigQuery):** Orquesta transformaciones SQL estructuradas para poblar el modelo dimensional y cruzar las lecturas horarias de temperatura/precipitación con la tasa de conversión de cada tienda.

### 3.4. Capa de Analítica y Explotación
* **BigQuery ML:** Entrenamiento de modelos de series temporales (`ARIMA_PLUS`) integrando variables exógenas (temperatura y lluvia) junto al histórico de afluencia para proyectar la demanda de visitas por hora.
* **Looker / Power BI:** Cuadro de mando para jefes de piso y gerentes de tienda:
  * Monitoreo en vivo: ratio visitantes vs. cajas activas.
  * Tasa de conversión horaria castigada por colas.
  * Alertas automáticas para abrir cajas volantes 30 minutos antes del pico previsto.

---

## 4. Estructura de Integración: Modelo de Datos

La integración de los datos abiertos de SENAMHI se acopla de manera natural al modelo dimensional del proyecto:

```
[FACT_AFLUENCIA_TIENDA] ─── (N:1) ───> [DIM_TIENDA]
         │
       (N:1)
         ▼
    [DIM_TIEMPO] (Fecha, Hora, Franja_Pico)
         ▲
       (1:N)
         │
   [DIM_CLIMA_LOCAL] <── Ingestado desde SENAMHI (PNDA)
     ├── id_clima (PK)
     ├── id_estacion_senamhi
     ├── fecha_hora
     ├── temperatura_c
     ├── precipitacion_mm
     ├── sensacion_termica_c
     └── condicion_climatica (Despejado, Nublado, Llovizna)
```

---

## 5. Cuadro Comparativo: Arquitectura Tradicional vs. Propuesta GCP

| Dimensión | Enfoque Anterior (Hadoop / Databricks Genérico) | Propuesta GCP Serverless (BigQuery + Dataflow) | Beneficio para el Proyecto Ripley |
| :--- | :--- | :--- | :--- |
| **Infraestructura** | Requiere gestionar clústeres Spark y brokers Kafka dedicados. | 100% Serverless (sin aprovisionamiento de máquinas). | Cero sobrecarga operativa; costo escalable según demanda real. |
| **Integración Open Data** | Múltiples fuentes dispares sin foco operativo claro. | Una fuente focalizada (SENAMHI) con alto impacto en demanda. | Viabilidad técnica inmediata y valor analítico medible. |
| **Latencia** | Procesamiento por lotes nocturnos o micro-batching complejo. | Streaming continuo mediante Pub/Sub + Dataflow. | Reacción en minutos ante saturación de cajas en horas pico. |
| **Analítica Predictiva** | Exportación de datos a notebooks externos de Python/R. | BigQuery ML directo sobre el almacén de datos. | Predicción de afluencia integrada en el mismo entorno SQL. |

---

## 6. Conclusión
La inclusión de **SENAMHI como fuente de datos abiertos** resuelve la necesidad de anticipar el comportamiento del cliente en el piso de venta, transformando un problema reactivo (colas interminables y clientes frustrados) en una gestión predictiva. El stack de **Google Cloud (Pub/Sub + Dataflow + BigQuery)** proporciona una solución robusta, escalable y pragmática, alineada plenamente a los objetivos de negocio y al modelo dimensional planteado en el proyecto.
