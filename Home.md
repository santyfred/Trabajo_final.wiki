1. Introducción
En este proyecto abordamos la visualizacion de varias metricas respecto a las ventas a la largo del tiempo, asi como las ventas generadas con promociones como sin promociones.

2. Marco teórico de las tecnologías/librerías usadas
Python & pandas
Transformación y limpieza de datos; manejo de DataFrames.

NumPy
Generación de datos sintéticos y operaciones numéricas eficientes.

Matplotlib
Creación de gráficos estáticos: series de tiempo, diagramas de dispersión, boxplots y barras.

Seaborn 
Visualizaciones estadísticas más refinadas (boxplots con estilo, distribuciones).

PostgreSQL
Almacenamiento y consulta de la tabla de promociones

3. Descripción del dataset usado

3.1 Ventas (ventas.csv)
fecha: Fecha de la venta (formato YYYY-MM-DD).

sku: Identificador del producto (e.g. P001).

unidades_vendidas: Cantidad vendida ese día.

precio: Precio unitario (en USD).

canal: Canal de distribución (farmacia, hospital, directo).

region: Zona geográfica asociada a la venta (generada en función de promociones).

3.2 Promociones (tabla promociones en PostgreSQL)
promotion_id: Identificador único.

sku: Producto promocionado.

promo_start / promo_end: Fechas de inicio y fin.

promo_type: Tipo de promoción (descuento, 2x1, regalo).

discount_pct: Porcentaje de descuento aplicado.

region: Región geográfica donde se activó la promoción.

4. Descripción de los pasos realizados en el proyecto

Extracción de datos

Exportación de la tabla promociones a CSV mediante \copy.

Generación del CSV de ventas sintéticas (ventas.csv) integrando el efecto de promociones.

Carga y preprocesado

Lectura de ambos CSV con pandas.

Conversión de columnas de fecha a tipo datetime.

Merge de ventas y promociones (expandiendo rangos de fecha) para asignar región y tipo de promo a cada venta.

Creación de variables explicativas

Indicador binario is_promo.

Día de la semana (day_of_week) y mes (month).

One-hot encoding de canal, promo_type y region.

Análisis exploratorio y visualizaciones

Series de tiempo de ventas diarias.

Distribución de ventas con y sin promoción.

Boxplots por día de la semana y por tipo de promo.

Barras de ventas totales por región y comparación promo vs. no promo.

4.1 Breve descripción de las visualizaciones generadas

Ventas diarias totales: Línea con ticks espaciados y fechas formateadas para evitar solapamientos.

Boxplot Día de la semana: Comparación de la distribución de ventas según el día (Lun–Dom).

Boxplot Tipo de promoción: Muestra el rango intercuartílico de ventas para cada tipo (descuento, 2×1, regalo).

Ventas por región: Gráfico de barras que muestra las ventas totales en cada zona geográfica.

Promo vs No promo por región: Barras agrupadas que comparan volumen vendido con y sin campaña en cada región.

5. Conclusiones

Las promociones en este caso no tienen efecto positivo en el volumen de ventas, pero su impacto varía según el tipo y la región.

La estacionalidad semanal y las características del canal aportan valor explicativo, aunque la correlación lineal es moderada.

Modelos no lineales (e.g. XGBoost) pueden capturar mejor interacciones complejas.

Este pipeline permite calcular puntos de pedido y optimizar inventario, sentando las bases para un sistema de forecasting automático.
