## ☀️ Análisis de Plantas de Generación Solar — Business Analytics Project

Este proyecto consiste en el análisis del rendimiento operativo de dos plantas solares fotovoltaicas, utilizando datos de generación eléctrica y condiciones climáticas registrados en intervalos de 15 minutos.

El objetivo fue evaluar la eficiencia energética, detectar anomalías en la producción y extraer insights que permitan optimizar el rendimiento de las plantas mediante un enfoque analítico basado en datos.

El flujo completo incluye la construcción de un datamart, limpieza, transformación, análisis exploratorio y extracción de insights accionables para toma de decisiones.

---

## 🎯Objetivo del Proyecto

Responder a la pregunta central:

¿Qué factores influyen en la generación energética de las plantas solares y cómo mejorar su rendimiento operativo?

---

## 📑 Datos Utilizados

- |---------- Dataset / Archivo ----------| ---------- Tipo de Información ----------    | ---------- Descripción ----------|

- Plant_1_Generation_Data.csv -------> Potencia DC/AC, yield diario e histórico -------> Base de generación Planta 1
- Plant_1_Weather_Sensor_Data.csv -----> Temperatura ambiente, módulo e irradiación -----> Condiciones climáticas Planta 1
- Plant_1_Weather_Sensor_Data.csv -----> Temperatura ambiente, módulo e irradiación ------> Condiciones climáticas Planta 1
- Plant_2_Weather_Sensor_Data.csv -----> Temperatura ambiente, módulo e irradiación ------> Condiciones climáticas Planta 2

--- 

## 🧩 Metodología

Pipeline aplicado de forma end-to-end:
	
1. Data Understanding
   - Revisión del contexto energético y variables disponibles.
2. Limpieza y tratamiento de datos
   - Identificación y corrección de nulos, duplicados y formatos.
3. Construcción del Datamart
   - Integración generación + clima para análisis centralizado.
4. Feature Engineering
   - Cálculo de eficiencia energética (AC/DC)
   - Variables temporales (hora/día)
   - Señales de alerta por anomalías
5. Análisis Exploratorio(EDA)
    - Relaciones climáticas–energéticas, curvas horarias, comparativas entre plantas.
6. Insights accionables
    - Hallazgos aplicables en operación y mantenimiento.

---

## 🔎 KPIs del Negocio

- Eficiencia energética (AC/DC)
- Yield diario (kWh)
- Generación por hora del día
- Variación por irradiación
- Comparativa Planta 1 vs Planta 2
- Alertas de rendimiento por desviación

---

## 📸 Insights hallados

Ver el notebook de Análisis e Insights para un obtener todos los detalles de los insights encontrados. Algunos a mencionar son:

- Existen graves problemas de calidad de datos. Se debería revisar en qué parte de la cadena se generan estos problemas, incluyendo los medidores de las plantas.
- El hecho de que la generación en DC sea unas 10 veces superior en la planta 1 que en la 2, sumado al hecho de que la eficiencia en la planta 1 esté sobre el 10% nos lleva a pensar que el dato de generación de DC en la planta 1 puede estar artificialmente escalado por algún motivo.
- Aunque la temperatura ambiente es superior en la planta 2 y sus módulos se calientan más que los de la planta 1 esto no parece tener un impacto significativo

--- 

## 🛠️ Herramientas usadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
