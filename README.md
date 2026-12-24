# Youtube-trends
Proyecto de análisis y visualización de datos desarrollado con Tableau como parte de mi formación en Data Analytics en TripleTen. El objetivo fue analizar el historial de videos en tendencia de YouTube para identificar cómo se distribuyen las tendencias según categoría, país y periodo, proporcionando una herramienta visual para apoyar el  analisis.

# Análisis de tendencias de YouTube con Tableau

### Dashboard interactivo

[Explorar dashboard en Tableau Public](https://public.tableau.com/views/ProyectoSP13pendiente/Dashboard1?:language=es-ES&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

Dashboard interactivo desarrollado para analizar el historial de videos en tendencia de YouTube, identificar categorías populares y explorar su distribución entre diferentes regiones geográficas.

Proyecto realizado como parte de mi formación en Data Analytics en TripleTen.

---

## 1. Objetivo / Problema de negocio

La agencia publicitaria Sterling & Draper necesitaba analizar continuamente las tendencias de videos en YouTube para identificar qué categorías de contenido merecían mayor atención en la planificación de campañas publicitarias.

Los gerentes de planificación de videos publicitarios necesitaban responder recurrentemente tres preguntas:

- ¿Qué categorías de videos estaban en tendencia?
- ¿Cómo se distribuían las tendencias entre diferentes países?
- ¿Qué categorías eran particularmente populares en Estados Unidos?

El proceso de consulta y análisis requería tiempo, por lo que el objetivo del proyecto fue desarrollar un dashboard interactivo en Tableau que centralizara la información y facilitara la exploración de las tendencias por periodo, categoría y región.

**Objetivo principal:** transformar los datos históricos de tendencias de YouTube en información visual que facilitara el análisis de contenido y apoyara la planificación publicitaria.

---

## 2. Datos

### Fuente de datos

El proyecto utiliza el dataset `trending_by_time.csv`, que contiene información agregada sobre videos en tendencia de YouTube.

Los requisitos originales describían una tabla de agregación llamada `trending_by_time`, ubicada en la base de datos `youtube`.

El libro de Tableau proporcionado utiliza una fuente de datos empaquetada con el archivo CSV y un extracto de Tableau en formato `.hyper`. No se pudo verificar una conexión activa a la base de datos original.

### Archivos utilizados

- `trending_by_time.csv`: dataset utilizado para el análisis.
- `Dashboard (Proyecto - SP13).twbx`: libro de trabajo de Tableau con las visualizaciones y el dashboard.

### Estructura del dataset

| Variable | Descripción |
|---|---|
| `record_id` | Identificador único del registro. |
| `region` | País o región geográfica. |
| `trending_date` | Fecha en la que se registró la tendencia. |
| `category_title` | Categoría del video. |
| `videos_count` | Número de videos en tendencia para la combinación correspondiente. |

### Dimensiones del análisis

| Característica | Resultado |
|---|---:|
| Registros | 12,343 |
| Países / regiones | 5 |
| Categorías | 18 |
| Fechas observadas | 205 |
| Periodo analizado | 14/11/2017 – 14/06/2018 |
| Suma de `videos_count` | 339,990 |

Los cinco países analizados fueron:

- Estados Unidos.
- Francia.
- India.
- Japón.
- Rusia.

### Consideraciones sobre los datos

- No se identificaron valores faltantes ni registros duplicados.
- Los identificadores `record_id` son únicos.
- No todas las fechas del intervalo tienen registros.
- Japón cuenta con 122 fechas observadas, mientras que los otros cuatro países tienen 205.

**Importante:** `videos_count` representa conteos agregados de videos en tendencia. Su suma no equivale necesariamente al número de videos únicos, ya que un mismo video puede permanecer en tendencias durante varios días.

La diferencia de cobertura temporal de Japón también debe considerarse al comparar los volúmenes acumulados entre países.

---

## 3. Herramientas

- **Tableau:** construcción de visualizaciones y desarrollo del dashboard interactivo.
- **CSV:** formato de los datos utilizados como fuente de análisis.
- **Tableau Hyper:** extracto de datos incluido en el libro de trabajo.

### Técnicas utilizadas

- Agregación de métricas mediante `SUM()`.
- Análisis exploratorio y comparativo de tendencias.
- Análisis de distribución porcentual.
- Segmentación por categoría y región.
- Visualización de datos mediante gráficas de áreas, circular y matriz de calor.
- Filtros temporales.

Se utilizó el cálculo de tabla `Percent of Total` de Tableau para representar distribuciones porcentuales.

---

## 4. Proceso

### 4.1 Preparación e incorporación de datos

Se utilizó el dataset `trending_by_time.csv` como fuente para construir el análisis en Tableau.

Se identificaron las principales dimensiones y métricas:

- Fecha de tendencia: `trending_date`.
- Categoría: `category_title`.
- Región: `region`.
- Cantidad de videos: `videos_count`.

El análisis se construyó utilizando las agregaciones disponibles en el dataset.

### 4.2 Análisis de tendencias históricas

Se desarrollaron dos visualizaciones de áreas para estudiar la evolución de las categorías:

**Historial de tendencias absolutas**

- Agrupación mediante la suma de `videos_count`.
- Desglose por categoría.
- Representación temporal mediante el campo `trending_date`.

**Historial de tendencias porcentuales**

- Aplicación del cálculo `Percent of Total`.
- Distribución proporcional de las categorías.
- Comparación de la composición porcentual de las tendencias.

En el libro de trabajo, el campo temporal está configurado con granularidad anual (`Year-Trunc`), por lo que ambas visualizaciones presentan los resultados agrupados por año.

### 4.3 Análisis de distribución por país

Se creó una gráfica circular para comparar la participación de cada país en el volumen agregado de videos en tendencia.

Se utilizaron:

- `region` para identificar cada país.
- `SUM(videos_count)` para representar el volumen.
- `Percent of Total` para calcular la participación porcentual.

Esto permitió comparar la distribución geográfica de los conteos registrados.

### 4.4 Análisis de categorías por país

Se construyó una matriz de calor para comparar las categorías entre las cinco regiones.

Configuración:

- Filas: `category_title`.
- Columnas: `region`.
- Valores: `SUM(videos_count)`.
- Color: intensidad asociada al volumen agregado.
- Etiquetas: valores absolutos.

Esta visualización permite identificar diferencias en la distribución de las categorías entre países y analizar específicamente el comportamiento de Estados Unidos.

### 4.5 Desarrollo del dashboard

Se integraron las cuatro hojas de trabajo en un dashboard interactivo:

1. Historial de tendencias.
2. Historial de tendencias porcentuales.
3. Tendencias de videos por país.
4. Tendencias de videos por país y categoría.

Se incorporó un filtro temporal por año para facilitar la exploración de los resultados.

Finalmente, el dashboard se publicó en Tableau Public.

---

## 5. Hallazgos principales

### 5.1 Entertainment fue la categoría predominante

La categoría **Entertainment** registró 95,008 conteos de videos en tendencia, equivalentes al **27.94 %** del total analizado.

Otras categorías destacadas fueron:

| Categoría | Videos contabilizados | Participación |
|---|---:|---:|
| Entertainment | 95,008 | 27.94 % |
| People & Blogs | 44,700 | 13.15 % |
| Music | 34,390 | 10.12 % |
| News & Politics | 34,202 | 10.06 % |
| Comedy | 29,470 | 8.67 % |

### 5.2 Estados Unidos registró el mayor volumen agregado

Estados Unidos concentró 80,758 conteos de videos en tendencia, equivalentes al **23.75 %** del total.

Distribución por país:

| País | Videos contabilizados | Participación |
|---|---:|---:|
| Estados Unidos | 80,758 | 23.75 % |
| Francia | 75,404 | 22.18 % |
| Rusia | 73,694 | 21.68 % |
| India | 73,372 | 21.58 % |
| Japón | 36,762 | 10.81 % |

La participación de Japón debe interpretarse considerando que tiene una cobertura temporal menor que los otros países.

### 5.3 Entertainment y Music destacaron en Estados Unidos

Dentro de Estados Unidos, las tres categorías con mayor volumen agregado fueron:

| Categoría | Videos contabilizados | Participación en EE. UU. |
|---|---:|---:|
| Entertainment | 19,638 | 24.32 % |
| Music | 12,874 | 15.94 % |
| Howto & Style | 8,280 | 10.25 % |

En conjunto, estas tres categorías representaron aproximadamente el **50.51 %** de los conteos agregados estadounidenses.

Este resultado identifica las principales categorías que merecen atención en el análisis de contenido dirigido a ese mercado.

---

## 6. Conclusión / Recomendación

El análisis muestra que Entertainment concentra la mayor proporción de los videos contabilizados en tendencias de YouTube.

Estados Unidos registra el mayor volumen agregado entre las cinco regiones analizadas, destacando especialmente las categorías Entertainment, Music y Howto & Style.

### Recomendación de negocio

Si este fuera un problema real dentro de una agencia publicitaria, recomendaría:

1. Dar prioridad al análisis de contenido de las categorías Entertainment y Music, debido a su participación en las tendencias.
2. Considerar Howto & Style como una categoría relevante para la planificación de contenido dirigido a Estados Unidos.
3. Utilizar la matriz de categorías y países para adaptar la selección de contenido a las características de cada región.
4. Mantener un seguimiento periódico de las tendencias para identificar posibles cambios en la distribución de las categorías.

### Mejoras identificadas

El dashboard presenta una limitación respecto al objetivo semanal original: las gráficas temporales utilizan una agrupación anual y no diaria.

Para responder directamente qué categorías estuvieron en tendencia durante la semana anterior, recomendaría:

- Configurar `trending_date` con granularidad diaria.
- Incorporar un filtro de fechas que permita consultar los últimos siete días.
- Configurar y verificar una actualización automática del dataset cada 24 horas, a medianoche UTC.
- Normalizar las comparaciones entre países considerando sus diferentes periodos de cobertura.

Estas mejoras permitirían acercar el dashboard a los requisitos operativos originales.

También es importante considerar que el volumen de videos en tendencia no mide por sí solo el rendimiento de una campaña publicitaria, por lo que los resultados deben utilizarse como referencia para la planificación de contenido y no como una medida directa de efectividad publicitaria.

---

## 7. Visualizaciones

Se seleccionan tres visualizaciones que representan los principales componentes del análisis.

### 7.1 Distribución porcentual de categorías a lo largo del tiempo

**Hoja:** `Historial de tendencias %`

- Muestra la participación porcentual de las categorías a lo largo de los años.
- Permite comparar la composición de las tendencias.
- Ayuda a identificar qué categorías concentran una mayor proporción del volumen analizado.

### 7.2 Distribución de tendencias por país

**Hoja:** `Tendencias de videos por pais`

- Representa la participación de cada país en los conteos agregados.
- Permite comparar la distribución geográfica.
- Identifica a Estados Unidos como la región con mayor volumen acumulado.

### 7.3 Matriz de categorías y países

**Hoja:** `Tendencias de videos por pais y categoria`

- Compara el volumen de cada categoría entre los cinco países.
- Utiliza valores absolutos y una escala de color.
- Facilita la identificación de categorías relevantes en cada región, especialmente en Estados Unidos.

El dashboard también incluye una visualización complementaria del historial de tendencias absolutas.

---

## 8. Proyecto completo

### Dashboard interactivo

[Explorar dashboard en Tableau Public](https://public.tableau.com/views/ProyectoSP13pendiente/Dashboard1?:language=es-ES&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

### Archivos del proyecto

- `Dashboard (Proyecto - SP13).twbx`: libro de trabajo de Tableau con el dashboard y las visualizaciones.
- `trending_by_time.csv`: dataset utilizado para el análisis.

No se proporcionó un notebook Jupyter ni una presentación independiente, ya que los entregables recibidos corresponden a un proyecto desarrollado en Tableau.

### Estructura del proyecto

```text
Proyecto-SP13/
│
├── Dashboard (Proyecto - SP13).twbx
├── trending_by_time.csv
└── README.md
```

---

## Autor

**Mario Eduardo Padilla Pérez**  
Junior Data Analyst
