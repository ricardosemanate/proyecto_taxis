# proyecto_taxis
Proyecto exploratorio de la  duración_promedio de los viajes desde el Loop hasta el Aeropuerto Internacional O'Hare
Análisis Exploratorio de Datos (EDA): Duración de Viajes en Taxi - Chicago

Realizamos una inmersión en los datos de transporte de Chicago para entender el comportamiento del mercado antes de las pruebas estadísticas.

#### 1. Principales Empresas de Taxis
Evaluamos qué compañías concentraron la mayor cantidad de servicios en los días analizados, identificando los líderes del sector:

![Empresas Populares de Taxis](empresas_populares.png)

#### 2. Destinos Más Frecuentes
Mapeamos los barrios principales donde finalizan los viajes de manera masiva, destacando las zonas de mayor actividad económica y turística:

![Barrios Populares de Chicago](barrios_populares.png)

### Prueba de Hipótesis Estadística
Evaluamos si la duración promedio de los viajes desde el Loop hasta el Aeropuerto Internacional O'Hare cambia durante los sábados lluviosos en comparación con los días de buen clima.

* **Hipótesis Nula ($H_0$):** La duración promedio de los viajes es igual en días lluviosos y días buenos.
* **Hipótesis Alternativa ($H_1$):** La duración promedio de los viajes cambia según las condiciones climáticas.
* **Metodología:** Prueba $t$ de Student para muestras independientes (Welch's $t\text{-test}$) con un nivel de significancia $\alpha = 0.05$.

#### Resultado:
* **p-valor:** $6.73 \times 10^{-12}$
* **Conclusión:** Rechazamos de manera contundente la hipótesis nula. El análisis demuestra con significancia estadística que las condiciones climáticas adversas los sábados aumentan e influyen directamente en los tiempos de traslado hacia el aeropuerto.

Problema de Negocio y Objetivo

Este proyecto se centra en el Análisis Exploratorio de Datos (EDA) de los viajes de taxi. El objetivo principal fue identificar factores clave que influyen en la duración promedio de los viajes entre una zona de alto tráfico (El Loop) y el principal punto de destino (Aeropuerto Internacional).

La meta es proporcionar información estratégica a las empresas de transporte para:

Optimizar la asignación de recursos (taxis), reduciendo pérdidas de tiempo en esperas.

Mejorar la precisión en la estimación de tiempos para los clientes.

Resumen Ejecutivo y Hallazgos Clave

El análisis detallado, la metodología de prueba de hipótesis y todas las visualizaciones clave se encuentran documentadas en el archivo notebook.ipynb. El flujo del proyecto está diseñado para ser una narrativa de datos clara y fácil de seguir, con explicaciones en celdas Markdown.

Puntos Destacados del Análisis:

Impacto Temporal: Se identificó una variación significativa en la duración promedio de los viajes entre las horas pico y las horas valle.

Congestión Semanal: El análisis exploratorio detectó los días de la semana con mayor congestión en la red de transporte que resultan en tiempos de viaje más largos.

Conclusión Estadística: Se ejecutó y evaluó una prueba de hipótesis para determinar si factores externos (como las condiciones climáticas o el día de la semana) tienen un impacto estadísticamente significativo en la duración de los viajes.



Tecnologías y Metodología

Este proyecto demuestra mi capacidad para transformar datos crudos en inteligencia de negocio.

Lenguaje: Python

Librerías Clave: Pandas (Manipulación y limpieza de datos), Matplotlib / Seaborn (Visualización de datos), SciPy.stats (para la Prueba de Hipótesis).

Metodología de Diseño y Análisis:

Limpieza y Preprocesamiento: Manejo de valores atípicos (outliers) y preparación de variables.

Ingeniería de Características: Creación de variables de tiempo (hora, día, etc.) a partir de la columna timestamp.

Visualización: Uso de gráficos de cajas (boxplots), histogramas y gráficos de dispersión para entender las distribuciones.
