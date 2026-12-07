# Guion de Exposición — Proyecto de Inteligencia de Negocios (Ripley Perú)

* **Duración calibrada:** **13 minutos** efectivos (~1,750 palabras a ritmo pausado) + **2 minutos** de margen para transiciones = **máximo 15 minutos**.
* **Presentación (Google Slides):** https://docs.google.com/presentation/d/1FCIVnBD1hlyYTDTInK1LsoSiFcjebDyHrELKfJmNNpw/edit
* **Dashboard Público (Power BI):** https://app.powerbi.com/view?r=eyJrIjoiNzhlNzFjNjgtMDk5Mi00Mzg4LTg1MzItMmNmZjU4MTI5YzIxIiwidCI6ImM0YTY2YzM0LTJiYjctNDUxZi04YmUxLWIyYzI2YTQzMDE1OCIsImMiOjR9&pageName=e70d8e900ac50108c89e

> **Nota operativa:** Una sola persona comparte pantalla durante toda la exposición (con el enlace público de Power BI ya abierto en una pestaña lista) y ejecuta las indicaciones entre corchetes `[ACCIÓN EN PANTALLA]`.

---

## Cronograma (13 min efectivos / 15 min máx.)

| Integrante | Qué expone | Minuto | Duración |
| :--- | :--- | :---: | :---: |
| **1. Willian Zdenko** | Slides 1, 2, 3, 4 y apertura en Slide 5 | `00:00 – 02:30` | 2.5 min |
| **2. Juan López** | Dashboard en vivo — Página 1: *Resumen Ejecutivo* | `02:30 – 05:30` | 3.0 min |
| **3. Jhoana Aquino** | Dashboard en vivo — Página 2: *Operación en Cajas* | `05:30 – 08:30` | 3.0 min |
| **4. David Sáenz** | Dashboard en vivo — Página 3: *Desempeño Comercial* | `08:30 – 11:00` | 2.5 min |
| **5. Edwin Stalin** | Slide 6: *Conclusiones y Recomendaciones* | `11:00 – 13:00` | 2.0 min |

---

## INTEGRANTE 1 (Willian Zdenko) — Apertura, Empresa y Objetivos (`00:00 – 02:30`)

`[ACCIÓN EN PANTALLA: Mostrar Slide 1 — Impacto Inicial]`

Buenas noches, profesor y compañeros. Quiero empezar con un dato concreto: en un solo mes de operación —julio de 2026—, Ripley dejó de capturar una oportunidad estimada de **16.22 millones de soles** en apenas tres tiendas, y no por falta de clientes, sino por congestión en cajas durante las horas pico.

Como vemos en pantalla, el **61.3%** de los más de 158 mil visitantes ingresó en una franja de solo tres horas, entre las 6 y las 9 de la noche. En ese horario, el tiempo promedio de atención subió a **228.5 segundos** —más del doble que en hora valle— y la tasa de conversión cayó **6.5 puntos porcentuales**, de 18.1% en horario diurno a 11.6% en hora pico.

Para atacar este problema, diseñamos una solución integral de Inteligencia de Negocios bajo la metodología de Ralph Kimball: conectamos las ventas del sistema POS con los sensores IoT de aforo mediante un esquema Constelación de Hechos, un proceso ETL auditable en Power Query Online y un dashboard ejecutivo en Power BI Service con 34 medidas DAX alineado al Balanced Scorecard.

`[ACCIÓN EN PANTALLA: Pasar a Slide 2 — Equipo y Proyecto]`

Nuestro proyecto se titula *«Análisis y Diseño de un Modelo de Inteligencia de Negocios para la Gestión de Ventas y Afluencia en Horas Pico de la Empresa Ripley»*, y ha sido desarrollado por Juan Andre Lopez Cordova, Jhoana Lizett Aquino Dominguez, David Alexander Sáenz Desposorio, Willian Zdenko Jorkaef Torres Paredes y Edwin Stalin Gonzales Gonzales.

`[ACCIÓN EN PANTALLA: Pasar a Slide 3 — La Empresa y Alcance]`

Brevemente sobre la empresa: Tiendas Peruanas S.A., conocida como Ripley Perú, es una de las principales cadenas de tiendas por departamento del país, con fuerte presencia en vestuario, electro, tecnología, decohogar y su propio ecosistema financiero con la Tarjeta Ripley. Sin embargo, sus sistemas transaccionales de venta y sus sensores de conteo de personas operan de manera aislada, y la asignación de cajeros se hace de forma empírica.

Para este estudio evaluamos la campaña de Fiestas Patrias de **julio de 2026** (31 días) en tres sedes: **Ripley Jockey Plaza**, **Ripley San Miguel** y **Ripley Mall Aventura Arequipa**, abarcando 57.76 millones de soles en ventas netas, 22,639 tickets emitidos, 5,000 productos, 12 cajas POS, 7 sensores IoT y 30 colaboradores.

`[ACCIÓN EN PANTALLA: Pasar a Slide 4 — Objetivos]`

Nuestro **Objetivo General** es analizar y diseñar un modelo de Inteligencia de Negocios que integre ventas y afluencia para identificar patrones de demanda por franja horaria y sustentar la asignación de personal y apertura de cajas mediante un dashboard basado en el Balanced Scorecard. Para lograrlo, nos trazamos cuatro **Objetivos Específicos**: primero, diagnosticar los cuellos de botella en horas pico; segundo, diseñar el modelo dimensional Constelación de Hechos; tercero, construir un proceso ETL auditable; y cuarto, implementar el dashboard ejecutivo en Power BI.

`[ACCIÓN EN PANTALLA: Pasar a Slide 5 y hacer clic en el botón rojo para abrir el Dashboard público en Power BI]`

Ahora pasaremos directamente al enlace público de nuestro dashboard en vivo para responder cada pregunta de negocio con datos reales. Le doy el pase a Juan para presentar la primera página.

---

## INTEGRANTE 2 (Juan López) — Dashboard en Vivo: Página 1 `Resumen Ejecutivo` (`02:30 – 05:30`)

`[ACCIÓN EN PANTALLA: Mostrar Power BI — Página 1: Resumen Ejecutivo]`

Gracias, Willian. Esta primera página, **Resumen Ejecutivo**, responde a la pregunta central de nuestro objetivo general: *¿dónde y cuándo estamos perdiendo ventas por saturación en horas pico, y cuánto dinero representa esa brecha?*

Empecemos por las cinco tarjetas KPI de la parte superior, que resumen el mes completo de julio en las tres tiendas. Tenemos **57.76 millones de soles** en Ventas Netas, **158,049 visitantes** registrados por los sensores IoT, una **Tasa de Conversión global de 14.3%**, un **tiempo promedio de atención de 172 segundos** y, lo más importante, **16.22 millones de soles en Oportunidad Perdida en Hora Pico**. Este último KPI estima cuánto dinero adicional habría facturado Ripley entre las 6 y 9 de la noche si hubiera logrado sostener en esa franja la misma tasa de conversión que ya alcanza durante el día.

Ahora miremos el gráfico combinado de la izquierda: *Visitantes vs. Compras Efectivas por Hora*. Aquí tenemos tres elementos: las **barras lila claro** representan el **Total de Visitantes** que ingresan cada hora, las **barras morado fuerte** muestran las **Compras Efectivas** (tickets emitidos), y la **línea roja** traza la **Tasa de Conversión**. Noten el contraste: entre las 10 de la mañana y las 5 de la tarde, la conversión se mantiene estable alrededor del **18%**. Pero apenas llega las **6 de la tarde**, las barras lila claro de visitantes se triplican —superando las 32 mil personas por hora—, mientras las barras morado fuerte de compras no crecen al mismo ritmo y la línea roja se desploma hasta **11.6%**. Esto cumple directamente nuestro **Objetivo Específico 1**, porque demuestra con evidencia numérica el cuello de botella exacto y el abandono de compra por colas.

Un detalle analítico muy interesante al final del gráfico: en la última franja, de **9 a 10 de la noche**, la línea roja se dispara a **27.6%**. Esto responde a un **efecto de arrastre por cierre de tienda**: en esa última hora casi dejan de ingresar nuevos visitantes (la barra lila claro cae drásticamente a 4,011 entradas), pero en las cajas aún se siguen cobrando **1,107 tickets** de clientes que ingresaron durante la hora pico anterior y recién logran pagar antes del cierre. Por esa misma razón técnica, nuestra medida DAX de *Conversión Diurna* evalúa estrictamente de 10:00 a 17:59 (`18.1%`), excluyendo la hora de cierre para no sesgar el cálculo de la oportunidad perdida.

A nivel técnico, este gráfico también valida nuestro **Objetivo Específico 2**: aquí estamos cruzando dos tablas de hechos de distinto grano —`FACT_VENTAS` a nivel de línea de ticket y `FACT_AFLUENCIA_TIENDA` por hora— gracias a nuestras tres dimensiones conformadas compartidas: `DIM_FECHA`, `DIM_HORA` y `DIM_TIENDA`.

`[ACCIÓN EN PANTALLA: Hacer clic en «Jockey Plaza» en el gráfico de anillo o en «Fin de Semana» en el filtro superior]`

Si filtramos por **Jockey Plaza** —o por **Fin de Semana**— vemos cómo todo el panel responde de inmediato. En el gráfico de anillo confirmamos que Jockey Plaza concentra el **50.4%** de la facturación total (29.1 millones de soles), seguida por San Miguel con 29.6% y Arequipa con 20.0%. Y debajo, el **Mapa de Calor por Día y Franja Horaria** pinta en morado intenso los sábados y domingos entre las 6 y 9 de la noche, señalando con precisión quirúrgica en qué días y horas la gerencia necesita máxima dotación.

`[ACCIÓN EN PANTALLA: Hacer clic en «Limpiar Filtros»]`

Finalmente, en la columna derecha incluimos tres tarjetas dinámicas de hallazgos que sintetizan la lectura para gerencia: **Jockey Plaza** como sede líder, **18:00 a 20:59** como franja crítica con caída de 6.5 puntos porcentuales, y **Moda Mujer** como categoría líder en volumen de unidades.

`[ACCIÓN EN PANTALLA: Hacer clic en la pestaña «Operación en Cajas»]`

Ya sabemos dónde y cuánto dinero se pierde; ahora le doy el pase a Jhoana para ver qué ocurre exactamente dentro de la operación de cajas.

---

## INTEGRANTE 3 (Jhoana Aquino) — Dashboard en Vivo: Página 2 `Operación en Cajas` (`05:30 – 08:30`)

`[ACCIÓN EN PANTALLA: Mostrar Power BI — Página 2: Operación en Cajas]`

Gracias, Juan. Esta segunda página, **Operación en Cajas**, responde a la siguiente pregunta del objetivo general: *¿cómo se degrada la velocidad de atención al subir el aforo y cómo debemos redistribuir los turnos y las cajas?*

En la fila superior tenemos cuatro KPIs operativos que explican las perspectivas de **Procesos Internos** y **Aprendizaje y Crecimiento** de nuestro Balanced Scorecard. Mientras en **Hora Valle** (10:00 a 12:59) atender un ticket toma **90.4 segundos**, en **Hora Pico** (18:00 a 20:59) el tiempo salta a **228.5 segundos**. Eso nos da un **Factor de Congestión de 2.53 veces**: cobrar en hora pico toma más del doble de tiempo que en la mañana. Y la **Saturación Promedio de Aforo** pasa de 17.1% en el día a **35.7%** en hora pico.

Es importante destacar aquí nuestro **Objetivo Específico 3** de calidad de datos: estas cifras son confiables porque en Power Query Online eliminamos **28 lecturas IoT duplicadas**, filtramos **1,025 tickets anulados y devueltos**, y acotamos **207 outliers** con tiempos irreales mayores a 900 segundos. Además, en DAX calculamos el tiempo promedio iterando por ticket único con `AVERAGEX` para evitar que los tickets con varios productos distorsionen el promedio.

Si observamos el gráfico combinado de evolución horaria, esa línea punteada horizontal marca la **meta operativa de 180 segundos** (3 minutos). Durante toda la mañana y la tarde operamos cómodamente por debajo de la meta; sin embargo, a partir de las 6 de la tarde el aforo se dispara y el tiempo de atención rompe el umbral de los 180 segundos durante tres horas seguidas.

`[ACCIÓN EN PANTALLA: Pasar el cursor sobre los puntos más a la derecha del gráfico de dispersión «Saturación vs. Conversión»]`

La prueba definitiva está en el gráfico de dispersión *Saturación de Aforo vs. Tasa de Conversión*. Cada burbuja es una franja horaria por tienda. Se observa una **pendiente negativa clara**: conforme nos movemos a la derecha —mayor saturación física en tienda— las burbujas caen hacia abajo en tasa de conversión. Esto confirma que la congestión en tienda está directamente asociada a la pérdida de ventas.

Por último, en la parte inferior, el gráfico de **Carga de Tickets por Turno** compara días laborables frente a fines de semana, evidenciando cómo el turno **Noche** y los fines de semana absorben la mayor presión, mientras que la **Tabla de Control Operativo** desglosa visitantes, tickets, conversión y saturación por sede y horario. Con una dotación fija de 4 cajas por sede y 30 colaboradores en todo el mes, los turnos actuales no siguen la curva real de demanda, lo que sustenta plenamente el objetivo de reasignar personal y abrir cajas volantes.

`[ACCIÓN EN PANTALLA: Hacer clic en la pestaña «Desempeño Comercial»]`

Ahora le doy el pase a David para revisar la tercera página: el desempeño comercial y la rentabilidad.

---

## INTEGRANTE 4 (David Sáenz) — Dashboard en Vivo: Página 3 `Desempeño Comercial` (`08:30 – 11:00`)

`[ACCIÓN EN PANTALLA: Mostrar Power BI — Página 3: Desempeño Comercial]`

Gracias, Jhoana. Esta tercera y última página, **Desempeño Comercial**, responde a la pregunta: *¿qué departamentos, marcas y medios de pago sostienen la facturación y el margen bruto de Ripley?*

Antes de ver los números, quiero resaltar una decisión clave de nuestro **Objetivo Específico 2** —el modelo Constelación de Hechos—: notarán que recién en esta página aparecen los filtros de **Departamento Comercial** y **Tipo de Cliente**. Eso es intencional: esas dimensiones solo filtran `FACT_VENTAS`, no `FACT_AFLUENCIA_TIENDA`, por lo que separar este análisis en la Página 3 evita distorsionar los cálculos de conversión de las páginas anteriores.

En las cinco tarjetas KPI superiores evaluamos las perspectivas **Financiera** y del **Cliente** del Balanced Scorecard (**Objetivo Específico 4**). Vemos un **Margen Bruto de 26.60 millones de soles**, equivalente al **46.0%**, superando nuestra meta del 45%. El **Ticket Promedio es de 2,551 soles**, también por encima de la meta de 2,500 soles, con **2.64 unidades por ticket** y una participación de la **Tarjeta Ripley del 41.1%** sobre el total facturado.

¿Qué nos dice esta interpretación? Que **Ripley no tiene un problema comercial ni de rentabilidad**: los clientes que logran llegar a caja compran bien y con margen saludable. El problema es estrictamente operativo en la franja nocturna.

`[ACCIÓN EN PANTALLA: Hacer clic para desplegar (drill-down) en «Electro y Tecnología» en el gráfico de barras por departamento]`

En el gráfico de barras por departamento podemos descender mediante *drill-down* hasta categoría y subcategoría. Aquí detectamos un punto de atención financiera: solo dos líneas —**Electro y Tecnología** junto con **Decohogar**— concentran el **76.9%** de las ventas netas, por encima del umbral recomendado del 70%.

A la derecha, el **Top 10 de Marcas** permite contrastar el volumen físico entre **Marca Propia** y **Marca Externa** para priorizar reposición; debajo, el mix de **Medios de Pago** confirma el liderazgo de la Tarjeta Ripley (41.1%) con una tasa de descuento controlada en **5.1%**; y la serie de **Evolución Diaria** muestra con claridad los repuntes recurrentes de cada fin de semana y los feriados de Fiestas Patrias.

`[ACCIÓN EN PANTALLA: Volver a la pestaña de Google Slides y mostrar Slide 6 — Conclusiones y Recomendaciones]`

Con el análisis del dashboard completo, le doy el pase a Edwin para cerrar con nuestras conclusiones y recomendaciones.

---

## INTEGRANTE 5 (Edwin Stalin) — Conclusiones y Recomendaciones (`11:00 – 13:00`)

`[ACCIÓN EN PANTALLA: Mostrar Slide 6 — Conclusiones y Recomendaciones]`

Gracias, David. Para cerrar nuestra exposición, sintetizamos tres **conclusiones** clave alineadas a los objetivos del proyecto:

Primero, confirmamos que **el cuello de botella de Ripley es operativo, no comercial**. El margen bruto del 46.0% y el ticket promedio de 2,551 soles cumplen sus metas; sin embargo, la saturación en cajas entre las 6 y las 9 de la noche provoca la caída de 6.5 puntos porcentuales en conversión y los 16.22 millones de soles en oportunidad perdida.

Segundo, logramos implementar una **arquitectura de Inteligencia de Negocios 100% auditable**: partiendo de 24 tablas operacionales en MySQL 8.0, depuramos duplicados IoT, comprobantes no efectivos y outliers en Power Query Online hasta consolidar un esquema Constelación de 10 tablas, 11 relaciones uno a muchos y 34 medidas DAX.

Tercero, la lectura del **Balanced Scorecard** muestra que de los 14 indicadores evaluados, 3 cumplen la meta, 6 están en riesgo y **5 se encuentran en estado crítico**, todos concentrados en Procesos Internos y Aprendizaje y Crecimiento.

Frente a esto, proponemos tres **recomendaciones** concretas:

1. **En el corto plazo**, rediseñar los turnos de los 30 colaboradores bajo un esquema escalonado y habilitar **cajas volantes** en la franja de 6 a 9 de la noche y fines de semana, iniciando un **piloto en Jockey Plaza** (que concentra el 50.4% de las ventas) para bajar el tiempo de atención por debajo de los 180 segundos. Solo reducir esa brecha a la mitad permitiría recuperar cerca de **8.1 millones de soles al mes**.
2. **En fidelización**, señalizar activamente los módulos **Self-Checkout** y habilitar carriles preferentes para titulares de **Tarjeta Ripley**, acercando su participación del 41.1% hacia la meta del 45.0%.
3. **A mediano plazo**, escalar esta solución hacia una arquitectura **Big Data serverless en Google Cloud Platform** —con Pub/Sub, Dataflow y BigQuery ML (`ARIMA_PLUS`)— integrando datos abiertos horarios del **SENAMHI** (`DIM_CLIMA_LOCAL`) para anticipar picos de afluencia por clima y emitir alertas preventivas de apertura de cajas 30 minutos antes de que se forme la cola.

Con esto concluimos nuestra presentación. Muchas gracias por su atención; quedamos atentos a sus preguntas y comentarios.

---

## Banco Rápido para Preguntas del Docente (Respuestas de 20 s)

* **¿Por qué Constelación de Hechos y no modelo Estrella?**
  *"Porque tenemos dos procesos con distinta granularidad: `FACT_VENTAS` a nivel de línea de ticket y `FACT_AFLUENCIA_TIENDA` por intervalo horario. Unirlos en una sola tabla duplicaría las métricas; la Constelación los relaciona limpiamente a través de `DIM_FECHA`, `DIM_HORA` y `DIM_TIENDA`."*
* **¿Por qué no pusieron filtro de Categoría o Cliente en la Página 1?**
  *"Por la regla de drill-across de Kimball: un visitante detectado por un sensor IoT no tiene categoría ni medio de pago hasta que compra. Filtrar por producto en Página 1 rompería el denominador de la Tasa de Conversión; por eso esas dimensiones se analizan exclusivamente en la Página 3."*
* **¿Cómo se calculan los S/ 16.22 millones de Oportunidad Perdida?**
  *"Tomamos la brecha entre la conversión diurna de 10:00 a 17:59 (18.1%) y la conversión en hora pico (11.6%), es decir 6.5 puntos porcentuales, y la multiplicamos por los 96,857 visitantes de hora pico y el ticket promedio de esa franja."*
* **¿Por qué usaron `AVERAGEX` en el tiempo de atención?**
  *"Porque `FACT_VENTAS` tiene grano de línea de producto y el tiempo de atención se repite en cada ítem del mismo ticket. Iterar sobre `VALUES(numero_ticket)` garantiza contar exactamente un tiempo por comprobante."*
* **¿Cómo cuidaron la privacidad de los datos?**
  *"Cumplimos la Ley N.º 29733: el dashboard no expone datos personales (DNI, correos ni teléfonos) y los sensores IoT solo registran conteos numéricos anónimos, sin reconocimiento facial."*
