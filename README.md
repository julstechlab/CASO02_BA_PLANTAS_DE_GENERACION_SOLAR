# 📊 Business Analytics Case — Optimización de Rendimiento en Plantas Solares Fotovoltaicas

En este proyecto desarrollé un caso completo de Business Analytics aplicado al sector energético, donde analicé la generación eléctrica de dos plantas solares con datos de producción y condiciones climáticas.

El objetivo es evaluar la eficiencia operativa, detectar variaciones en el rendimiento y encontrar oportunidades de mejora basadas en datos.

---

## 🎯 Objetivo del Proyecto

> **¿Qué factores influyen en la producción energética de las plantas solares y cómo optimizar su rendimiento?**

Para ello construí un pipeline analítico completo que integra datos crudos, evalúa la calidad, genera un datamart analítico y permite extraer insights accionables.

## 📂 Datos Utilizados

Los datos provienen de mediciones en intervalos de 15 minutos, incluyendo generación eléctrica y clima para dos plantas diferentes.
- Plant_1_Generation_Data.csv
- Plant_1_Weather_Sensor_Data.csv
- Plant_2_Generation_Data.csv
- Plant_2_Weather_Sensor_Data.csv

## 🔄 Flujo del Proyecto / Metodología

**01 — Diseño del proyecto**

	- Contexto del negocio solar
	- Preguntas clave del análisis
	- Variables relevantes y KPIs

**02 — Calidad de datos & Datamart analítico**

	- Carga y exploración de datasets
	- Revisión de valores faltantes, duplicados, formatos
	- Unión de generación + clima
	- Creación del Datamart base

**03 — Transformación de datos**

	- Conversión temporal datetime → hora, día, mes
	- Cálculo de eficiencia energética = AC/DC
	- Agregaciones diarias y horarias
	- Indicadores booleanos para alertas y anomalías

**04 — Análisis & generación de insights**

	- Comparación entre plantas
	- Comportamiento según irradiación y temperatura
	- Producción por día, hora y condiciones ambientales
	- Búsqueda de irregularidades y oportunidades

---
# 🔥 KPIs Principales
   ###    KPI ------------------------- PROPÓSITO
1. Eficiencia AC/DC --------------> Medir conversión energética real
2. Yield diario (kWh) -----------> Producción eléctrica acumulada
3. Curva de generación diaria ---> Identificar patrones operativos
4. Respuesta a irradiación ------> Sensibilidad productiva climática
5. Comparativa entre plantas ----> Benchmark de rendimiento

---
## 📂 Estructura del proyecto

```bash
├── 01_Diseño del proyecto.ipynb
├── 02_Calidad de datos y creacion datamart analitico.ipynb
├── 03_Transformacion de datos.ipynb
├── 04_Analisis e Insights.ipynb
└── README.md
