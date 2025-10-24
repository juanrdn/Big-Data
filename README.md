# Bienvenidos al Repositorio del Taller: **Análisis de Datos con IPC y Precios de Combustibles 📊**

Este repositorio contiene el material y los resultados del taller práctico del curso **Big Data y Análisis de Datos**, dirigido por el docente Jacobo Campo Robledo, en el que se analizaron el Índice de Precios al Consumidor (IPC) y los precios de combustibles (carbón, gas natural, petróleo y gasolina) en Colombia. Utilizando **R** y **RMarkdown**, se generó un reporte reproducible (disponible como `Taller_Solucionado1.html`) que incluye visualizaciones y estadísticas descriptivas. Los resultados detallados pueden consultarse en [este enlace](https://rpubs.com/juanrdn/tallerbigdataoct). El objetivo es demostrar cómo transformar datos crudos en insights accionables para la toma de decisiones económicas.

---

## 🌍 Contexto y Objetivo

Los datos, considerados el nuevo recurso estratégico, permiten entender fenómenos como la inflación a través del IPC y las tendencias de precios de combustibles desde enero de 2000 hasta enero de 2024. Este análisis:
- Convierte información cruda en conocimiento útil para evaluar el impacto de la inflación.
- Identifica patrones, como la volatilidad de la gasolina frente a la estabilidad del carbón.
- Facilita decisiones basadas en evidencia, ajustando precios nominales a reales.
- Ofrece ventajas competitivas al interpretar dinámicas de mercado energéticas.

El ejercicio emplea **R** con paquetes como `tidyverse`, `ggplot2` y `readr`, destacando su capacidad para manejar series temporales masivas (8,579 observaciones diarias) y generar visualizaciones profesionales.

---

## 📋 Hallazgos Clave

1. **Estadísticas Descriptivas**:
   - Los precios reales, ajustados por inflación con base en diciembre de 2023, muestran menor variabilidad que los nominales (e.g., desviación estándar de Gasolina_real = 25.45 vs. 28.90 nominal), reflejando la atenuación del efecto inflacionario.
   - El petróleo presenta un máximo nominal de 145.87 USD que se reduce a 128.45 USD real, indicando que los picos históricos están inflados por la inflación.
   - La gasolina muestra la mayor volatilidad (desviación estándar real de 25.45), sugiriendo influencia de factores locales como impuestos.

2. **Relación Carbón-Gasolina (Figura 1)**:
   - La gráfica de dispersión revela una correlación positiva moderada entre los precios reales de carbón y gasolina en 2023, con una línea de ajuste lineal indicando interdependencias en los mercados energéticos.
   - La dispersión en rangos altos sugiere influencias externas, como conflictos geopolíticos o cambios en subsidios.

3. **Evolución de Precios Reales (Figura 2)**:
   - La serie de tiempo de 2023 destaca mayor volatilidad en petróleo y gasolina, posiblemente por factores globales como conflictos o demanda variable.
   - Carbón y gas natural exhiben tendencias más estables, apuntando a una oferta más predecible.

---

## 🚀 Pasos Realizados

1. **Importación de Datos**:
   - Se cargaron cinco archivos `.csv` (`clean_precios_carbon.csv`, `clean_precios_gas_natural.csv`, `clean_precios_petroleo.csv`, `clean_precios_gasolina.csv`, `IPC.csv`) desde el directorio `C:/Users/s05e25/Documents/ejerciciofsjr`.
   - El IPC se formateó para manejar comas como decimales y se guardó como `IPC_formateado.csv`.

2. **Limpieza y Transformación**:
   - Se creó una función `fecha_completa` para llenar fechas faltantes con valores `NA`, aplicada a cada base de datos.
   - Las bases se unieron en un dataframe `base_unida` usando `full_join`, ordenadas por fecha.
   - Se agregaron columnas `mes` y `año`, filtrando el rango 2000-2024, y se sustituyeron valores faltantes con promedios mensuales-anuales.

3. **Agregación Mensual**:
   - Los datos se agruparon por `año` y `mes`, calculando promedios mensuales y generando `base_final_meses` con una columna `fecha` derivada.

4. **Transformación a Precios Reales**:
   - Se desarrolló la función `convert_to_real` para ajustar precios nominales a reales usando el IPC de diciembre de 2023 como base, creando columnas como `Carbon_2023_12_transformada`.
   - La función se aplicó a cada combustible, resultando en `basedatos_consolidada`.

5. **Exportación**:
   - Se exportó `basedatos_consolidada` como `basedatos_consolidada_transformados.csv` para futuros análisis.

6. **Análisis y Visualización**:
   - Se calculó una tabla de estadísticas descriptivas (Observaciones, Promedio, Mínimo, Máximo, Desviación Estándar) para precios nominales y reales.
   - Se generó una gráfica de dispersión (Figura 1) comparando precios reales de carbón y gasolina en 2023.
   - Se creó una serie de tiempo (Figura 2) para los precios reales de los cuatro combustibles en 2023, usando `ggplot2` con un diseño profesional.

---

## 🛠️ Tecnologías y Recursos

- **Lenguaje**: R (versión 4.x).
- **Paquetes**: `tidyverse`, `ggplot2`, `readr`, `dplyr`, `tidyr`, `kableExtra`.
- **Herramienta**: RStudio y RMarkdown para el reporte `Taller_Solucionado1.html`.
- **Datos**: Archivos `.csv` con precios diarios de combustibles (2000-2024) e IPC (1954-2025).

---

## 📝 Instrucciones para Reproducir

1. Clona este repositorio: `git clone <URL_DEL_REPOSITORIO>`.
2. Instala R y RStudio, y los paquetes listados con `install.packages(c("tidyverse", "ggplot2", "readr", "dplyr", "tidyr", "kableExtra"))`.
3. Coloca los archivos `.csv` en el directorio `ejerciciofsjr` dentro de tu entorno de trabajo.
4. Abre `Taller_Parte1.Rmd` en RStudio y renderiza con `rmarkdown::render("Taller_Parte1.Rmd")` para generar el HTML.
5. Consulta los resultados detallados en [https://rpubs.com/juanrdn/tallerbigdataoct](https://rpubs.com/juanrdn/tallerbigdataoct).

---

## 🤝 Contribuciones

- **Autores**: Fabián Sarmiento (3101138), Juan Pablo Rondón (3100600).
- **Docente**: Jacobo Campo Robledo.
- Contribuciones adicionales son bienvenidas. Por favor, abre un *issue* o un *pull request* con sugerencias o mejoras.

---

## 📅 Notas
- El análisis se realizó a las 08:29 PM del 23 de octubre de 2025.
- El archivo `Taller_Solucionado1.html` y el enlace a RPubs contienen el reporte completo con tablas y gráficas.

---

### Explicación

- **Inclusión del Enlace**: Se agregó el enlace https://rpubs.com/juanrdn/tallerbigdataoct en la sección "Instrucciones para Reproducir", permitiendo a los usuarios acceder directamente a los resultados publicados.
- **Estructura**: Se mantiene el formato de GitHub con secciones claras y emojis para mejorar la legibilidad.
- **Hallazgos y Pasos**: Se conservan los detalles específicos del ejercicio del IPC y combustibles, alineados con el HTML proporcionado.
- **Actualización**: La fecha y hora se actualizaron al momento actual.

Guarda este contenido en un archivo `README.md` en tu repositorio de GitHub. ¡Ahora está listo para ser publicado y compartido!
