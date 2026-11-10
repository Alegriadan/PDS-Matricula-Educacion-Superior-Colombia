# Análisis de señales temporales de matrícula en educación superior en Colombia (2016–2025)

**Proyecto final — Procesamiento Digital de Señales (PDS)**  
**Integrantes:** Ediem Valero y Daniel Alegría  
**Fuente principal:** Sistema Nacional de Información de la Educación Superior (SNIES), Ministerio de Educación Nacional de Colombia.

## Descripción

Este proyecto estudia la evolución de la matrícula en educación superior en Colombia entre 2016 y 2025 mediante el análisis de señales temporales discretas, ingeniería de características y métodos de aprendizaje no supervisado. En la etapa final se explorará si los crecimientos posteriores a 2023 superan el comportamiento histórico de cada territorio y nivel de formación, en el contexto de la Ley 2307 de 2023. El análisis no pretende establecer causalidad únicamente a partir de comparaciones temporales.

## Objetivos

- Construir y validar una base de datos anual de matrícula en educación superior.
- Calcular tasas de crecimiento interanual por nivel de formación y cambios en la participación del sector oficial.
- Visualizar e interpretar las señales temporales resultantes.
- Agrupar departamentos según la semejanza de sus patrones temporales.
- Comparar los resultados posteriores a 2023 con sus referentes históricos.

## Entregas y estado

| Entrega | Fecha límite | Contenido | Estado |
|---|---|---|---|
| Primera | 10 de noviembre de 2026 | Tarea 1: construcción y validación del Dataset 1 | Desarrollada |
| Segunda | 24 de noviembre de 2026 | Tareas 2 a 5: transformaciones, visualización, agrupamiento y análisis de la Ley 2307 | Pendiente |

## Tarea 1 — Construcción del dataset

Se consolidó una base de **330 observaciones** (33 territorios, incluyendo Bogotá D. C., por 10 años) y **7 columnas**. Cada fila corresponde a una combinación de territorio y año.

| Columna | Descripción |
|---|---|
| `departamento` | Departamento o Bogotá D. C. |
| `año` | Año de observación (2016–2025) |
| `tecnica` | Matrícula en formación técnica profesional |
| `tecnologica` | Matrícula en formación tecnológica |
| `universitaria` | Matrícula en formación universitaria |
| `oficial` | Porcentaje de matrícula del sector oficial |
| `privado` | Porcentaje de matrícula del sector privado |

**Procedencia y criterio de consulta:** portal de consultas públicas del SNIES, apartado **Matriculados**, con el filtro **Semestre: Dato estadístico anual**, consultando los niveles de formación y la distribución porcentual por sector para cada territorio y año. Los tres niveles registrados no necesariamente representan la totalidad de la matrícula de educación superior.

### Archivos de la primera entrega

- `Tarea1_Construccion_Dataset_SNIES_EDIEM_ALEGRIA_(1).ipynb`: notebook con metodología, exploración, validaciones, exportación y conclusiones.
- `Dataset_Matricula_SNIES_2016_2025.csv`: conjunto de datos consolidado en formato CSV.
- `Dataset_Matricula_SNIES_2016_2025.xlsx`: versión Excel de los mismos datos, con hoja `Dataset` para la carga en el notebook.

### Validaciones realizadas

El notebook comprueba la estructura y cobertura del dataset, la ausencia de combinaciones duplicadas territorio–año, los valores faltantes, los tipos de datos, la integridad de los conteos de matrícula, la ausencia de valores negativos, los rangos de porcentajes y la coherencia de `oficial + privado ≈ 100 %` con tolerancia por redondeo. La exportación está condicionada a que se aprueben las verificaciones críticas.

Estas validaciones verifican **consistencia interna**, pero no sustituyen el contraste de cada cifra con la consulta original del SNIES. Los valores cero de matrícula se conservan para tratarlos explícitamente en las tareas posteriores.

## Cómo ejecutar la Tarea 1

1. Abrir el notebook `.ipynb` en **Google Colab**.
2. Ejecutar las celdas en orden.
3. Cuando se solicite, cargar `Dataset_Matricula_SNIES_2016_2025.xlsx`.
4. Revisar las tablas de exploración y el resumen de validaciones.
5. Si todas las comprobaciones se aprueban, ejecutar la exportación y descargar los archivos resultantes.

**Bibliotecas utilizadas:** `pandas`, `numpy`, `matplotlib`, `openpyxl` (para leer/escribir Excel) e integración con `google.colab`. El notebook está preparado para Colab; fuera de este entorno se deben adaptar las celdas de carga y descarga.

## Etapas siguientes

- **Tarea 2:** Dataset 2 con tasas de crecimiento interanual por territorio y nivel; Dataset 3 con cambios interanuales de participación oficial en puntos porcentuales.
- **Tarea 3:** visualización de ocho señales discretas mediante cuatro figuras de tipo `stem`.
- **Tarea 4:** cuatro agrupamientos independientes de departamentos según sus variaciones temporales.
- **Tarea 5:** comparación de las tasas de 2023–2024 y 2024–2025 con la media histórica de 2016–2017 a 2022–2023.

Las decisiones metodológicas, exclusiones y estimaciones se documentarán a medida que se desarrollen estas etapas.

## Fuente de información

Ministerio de Educación Nacional de Colombia. *Sistema Nacional de Información de la Educación Superior (SNIES), consultas públicas*.  
https://hecaa.mineducacion.gov.co/consultaspublicas/content/poblacional/index.jsf

## Nota académica

Los resultados deben ser reproducibles y trazables. Las asociaciones observadas entre la matrícula y el periodo posterior a la Ley 2307 de 2023 no deben interpretarse automáticamente como efectos causales de la ley.
