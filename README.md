# Análisis de señales temporales de matrícula en educación superior en Colombia (2016–2025)

**Proyecto final — Procesamiento Digital de Señales (PDS)**  
**Integrantes:** Ediem Valero y Daniel Alegría  
**Fuente principal:** [Sistema Nacional de Información de la Educación Superior (SNIES), Ministerio de Educación Nacional](https://hecaa.mineducacion.gov.co/consultaspublicas/content/poblacional/index.jsf)

## Descripción

Este proyecto analiza la evolución de la matrícula en educación superior en Colombia entre 2016 y 2025 mediante series temporales discretas, transformaciones interanuales, visualización de señales y aprendizaje no supervisado. También explora si las tasas posteriores a 2023 superan el comportamiento histórico de cada departamento y nivel de formación, en el contexto de la **Ley 2307 de 2023**.

El estudio es **descriptivo y exploratorio**: una asociación temporal no demuestra que la ley haya causado los cambios observados.

## Objetivos

- Construir y validar una base anual de matrícula para los 32 departamentos y Bogotá D. C.
- Calcular tasas de crecimiento interanual por nivel de formación y variaciones de participación del sector oficial.
- Representar e interpretar las señales discretas de nueve muestras.
- Agrupar departamentos según la semejanza de sus patrones temporales.
- Contrastar los dos intervalos posteriores a 2023 con el promedio histórico de cada serie.

## Organización del repositorio

```text
PDS-Matricula-Educacion-Superior-Colombia/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── Tarea1_Construccion_Dataset_SNIES.ipynb
│   ├── Tarea2_Ingenieria_Caracteristicas.ipynb
│   ├── Tarea3_Visualizacion_Senales.ipynb
│   ├── Tarea4_Agrupamiento_Departamentos.ipynb
│   └── Tarea5_Analisis_Ley_2307_2023.ipynb
├── datos/
│   ├── Dataset_Matricula_SNIES_2016_2025.csv
│   ├── Dataset_Matricula_SNIES_2016_2025.xlsx
│   ├── Dataset_2_Crecimiento_Interanual.csv
│   └── Dataset_3_Variacion_Porcentaje_Oficial.csv
├── resultados/
│   └── tarea5/
│       ├── Tarea5_Casos_Seleccionados.csv
│       ├── Tarea5_Comparativa_Completa.csv
│       ├── Tarea5_Resumen_Por_Nivel.csv
│       ├── Resultados_Tarea5_Informe.pdf
│       └── Resultados_Tarea5_Completos.zip
└── documentacion/
    ├── Enunciado_Proyecto_PDS.md
    └── imagenes/
        ├── Tarea1.png
        ├── Tarea2.png
        ├── Tarea3.png
        ├── Tarea4.png
        ├── Tarea5.png
        └── Rubrica.png
```

> Los nombres del árbol anterior son los utilizados en el **paquete de repositorio organizado**. No es necesario subir copias duplicadas con sufijos `(1)` o `(2)`.

## Notebooks y tareas

| Tarea | Notebook | Propósito | Entregables principales |
|---|---|---|---|
| **1. Construcción** | [Tarea 1](notebooks/Tarea1_Construccion_Dataset_SNIES.ipynb) | Recopilar y validar matrícula anual del SNIES. | Dataset 1: **330 filas × 7 columnas**. |
| **2. Ingeniería de características** | [Tarea 2](notebooks/Tarea2_Ingenieria_Caracteristicas.ipynb) | Calcular crecimiento por nivel y variación del sector oficial. | Dataset 2: **93 filas × 11 columnas**; Dataset 3: **33 filas × 10 columnas**. |
| **3. Visualización** | [Tarea 3](notebooks/Tarea3_Visualizacion_Senales.ipynb) | Representar ocho señales mediante cuatro figuras `stem` y analizar sus patrones. | Gráficas y análisis de máximos, mínimos, signos, oscilaciones y valores atípicos. |
| **4. Agrupamiento** | [Tarea 4](notebooks/Tarea4_Agrupamiento_Departamentos.ipynb) | Identificar semejanzas entre señales de nueve intervalos. | Cuatro agrupamientos, dendrogramas, visualizaciones y asignaciones. |
| **5. Análisis de la ley** | [Tarea 5](notebooks/Tarea5_Analisis_Ley_2307_2023.ipynb) | Comparar 2023–2024 y 2024–2025 con siete tasas históricas. | Tabla comparativa, casos seleccionados, gráficas y respuestas de análisis. |

## Metodología resumida

### Tarea 1 — Construcción de datos

Se consulta el apartado **Matriculados** del SNIES con periodicidad *Dato estadístico anual*. Se registran, para cada departamento y año, los niveles `tecnica`, `tecnologica`, `universitaria` y los porcentajes `oficial` y `privado`. Se verifican cobertura territorial y temporal, duplicados, tipos numéricos, valores faltantes y suma aproximada del 100 % entre ambos sectores.

### Tarea 2 — Señales de variación interanual

Para cada departamento y nivel, la tasa de crecimiento se calcula como:

\[
g_i=\frac{x_{i+1}-x_i}{x_i}\times100\%
\]

Se aplican las reglas del proyecto para **denominadores iguales a cero**: excluir una serie si contiene más de dos divisiones por cero y estimar las restantes con tasas adyacentes válidas cuando sea posible. El Dataset 2 conserva **93 series** de nueve intervalos. En el sector oficial se calcula:

\[
\Delta O_i=O_{i+1}-O_i
\]

El cambio oficial se expresa en **puntos porcentuales (pp)** y forma el Dataset 3.

### Tarea 3 — Visualización de señales

Cada fila representa una señal discreta de **nueve muestras**, con `n = 1, ..., 9`. Las tasas por nivel se expresan en `%` y las variaciones oficiales en `pp`. La selección de departamentos con tasas altas y bajas utiliza la **mediana** de sus nueve tasas para limitar la influencia de valores extremos; el caso del sector oficial utiliza el cambio acumulado 2016–2025.

### Tarea 4 — Aprendizaje no supervisado

Se utiliza **agrupamiento jerárquico aglomerativo**, con transformación `arcsinh`, **normalización L2 por señal**, **distancia coseno** y **enlace promedio** (*average linkage*). Se exploran distintos números de grupos mediante silueta, estabilidad y tamaños de los grupos. Se realizan cuatro agrupamientos independientes: técnica, tecnológica, universitaria y participación oficial. Los perfiles agrupados describen semejanzas temporales, no causas socioeconómicas probadas.

### Tarea 5 — Ley 2307 de 2023

Para cada par departamento–nivel se calcula el promedio de las siete tasas de **2016–2017 a 2022–2023**. La serie cumple el criterio cuando **ambas** tasas posteriores, 2023–2024 y 2024–2025, son estrictamente mayores que su propio promedio histórico.

En el Dataset 2 analizado se obtuvieron **39 casos de 93 series (41,9 %)**: siete de técnica profesional, dieciocho de tecnológica y catorce de universitaria. De los 39 casos, **34 registraron tasas positivas en ambos intervalos**; los otros cinco superaron su referente histórico, aunque tuvieron alguna tasa negativa. Los resultados deben interpretarse teniendo en cuenta valores extremos, tasas estimadas y políticas de gratuidad previas a 2023.

Consultar los resultados detallados en [la carpeta de resultados](resultados/tarea5/) y el [informe de la Tarea 5](resultados/tarea5/Resultados_Tarea5_Informe.pdf).

## Reproducción del proyecto

**Entorno recomendado:** Google Colab, en el que se desarrollaron los notebooks. Para uso local se requiere Python y las dependencias indicadas en `requirements.txt`.

1. Abrir el notebook de la tarea que se desee ejecutar.
2. Ejecutar las celdas en orden, sin omitir las de importación y validación.
3. Cuando aparezca la ventana de subida de archivos de Colab, seleccionar los CSV indicados a continuación.
4. Revisar las tablas, gráficos y archivos exportados. Las salidas nuevas se generan en la sesión de ejecución: no se guardan automáticamente en GitHub.

| Notebook | Archivos que se deben cargar en Google Colab |
|---|---|
| **Tarea 1** | `Dataset_Matricula_SNIES_2016_2025.xlsx` (con hoja llamada **`Dataset`**). |
| **Tarea 2** | `Dataset_Matricula_SNIES_2016_2025.csv`. |
| **Tarea 3** | `Dataset_2_Crecimiento_Interanual.csv` y `Dataset_3_Variacion_Porcentaje_Oficial.csv` (o el Excel de resultados de Tarea 2, si se dispone de él). |
| **Tarea 4** | Los **tres CSV** de la carpeta `datos/`. |
| **Tarea 5** | `Dataset_2_Crecimiento_Interanual.csv`; Dataset 1 CSV es opcional para el diagnóstico de tasas estimadas. |

**Nota sobre rutas:** los notebooks de las Tareas 1–4 utilizan `google.colab.files.upload()` para cargar los archivos desde el computador; organizar los CSV en `datos/` dentro de GitHub **no los carga automáticamente** en Colab. El notebook de la Tarea 5 busca los archivos en el directorio actual o en `datos/` y, si no encuentra el Dataset 2, solicita cargarlo. Para reproducir en un clon local se deben adaptar las celdas que usan `google.colab`.

**Nota sobre el Excel:** el notebook original de Tarea 1 requiere una hoja llamada `Dataset`. En el paquete organizado se incluye una copia del Excel con esa hoja renombrada, **sin alterar los valores**.

## Limitaciones e interpretación

- Algunas tasas de crecimiento tienen magnitudes extremas, especialmente si el número inicial de matriculados es pequeño.
- La Tarea 2 excluye o estima ciertos valores conforme a las reglas del enunciado; el Dataset 1 no se altera.
- Agrupar señales semejantes no implica que los departamentos compartan una causa económica o institucional.
- Superar un promedio histórico **negativo** no equivale necesariamente a un crecimiento positivo.
- La comparación descriptiva posterior a 2023 **no identifica un efecto causal** de la Ley 2307. El alcance de la ley es principalmente la matrícula de pregrado en instituciones públicas, mientras que las tasas analizadas se encuentran agregadas por nivel y departamento.
- La trazabilidad de las cifras originales debe verificarse frente al portal oficial del SNIES.

## Requisitos académicos y entrega

El trabajo se entrega mediante un repositorio de **GitHub privado** compartido con la docente de la asignatura, con usuario **`@doramariaballesteros`**. El repositorio incluye los notebooks, los tres datasets y la documentación necesaria para revisar o reproducir el procedimiento.

## Fuentes

- Ministerio de Educación Nacional de Colombia. [SNIES — Consultas públicas de población estudiantil](https://hecaa.mineducacion.gov.co/consultaspublicas/content/poblacional/index.jsf).
- Congreso de Colombia. **Ley 2307 de 2023** (gratuidad de matrícula en programas de pregrado de instituciones de educación superior públicas).
- Ministerio de Educación Nacional. **Decreto 1667 de 2021**, antecedente de política de gratuidad.
- [Enunciado, figuras y rúbrica del proyecto](documentacion/Enunciado_Proyecto_PDS.md).

---

*Procesamiento Digital de Señales — análisis cuantitativo, procedimientos reproducibles e interpretación crítica de datos educativos.*