# Análisis exploratorio e inferencial del riesgo crediticio

## Antecedentes académicos

- Universidad Andrés Bello.
- Magíster en Ciencia de Datos e Inteligencia Artificial.
- Asignatura: Estadística Computacional para la Toma de Decisiones (MCDI501).
- Evaluación: Sumativa 1.
- Autor: Fauricio Corona Anfossi.
- Fecha: 2 de diciembre de 2026.

## Objetivo

Analizar las características demográficas y financieras de los clientes de tarjetas de crédito, mediante técnicas de estadística descriptiva e inferencial, con el propósito de identificar factores asociados al incumplimiento de pago.

## Metodología

El estudio comprende las siguientes etapas:

1. Preparación, revisión y limpieza de datos.
2. Generación artificial de valores faltantes mediante el mecanismo MCAR.
3. Comparación de métodos de imputación mediante MAE y RMSE.
4. Análisis exploratorio univariado y bivariado.
5. Estimación de parámetros e intervalos de confianza.
6. Pruebas de hipótesis y evaluación del tamaño del efecto.
7. Conclusiones, recomendaciones y limitaciones.

## Principales resultados

- Tasa de incumplimiento crediticio del 22,12 %.
- Intervalo de confianza del 95 % para la tasa de incumplimiento: 21,65 % a 22,59 %.
- Límite de crédito promedio un 26,95 % inferior en los clientes con incumplimiento.
- Asociación estadísticamente significativa entre el atraso previo y el incumplimiento posterior.

## Organización del repositorio

- `01-datos/`: conjunto de datos utilizado en el estudio.
- `02-notebooks/`: notebook con el desarrollo del análisis estadístico.

## Requisitos de ejecución

- Python 3.
- Jupyter Notebook o JupyterLab.
- pandas.
- numpy.
- matplotlib.
- seaborn.
- scipy.
- xlrd.

Para reproducir el análisis, se debe conservar la estructura de carpetas, abrir el notebook y ejecutar todas las celdas en orden.

## Fuente de datos

Yeh, I. C. (2009). *Default of Credit Card Clients* [Conjunto de datos]. UCI Machine Learning Repository. https://doi.org/10.24432/C55S3H

Licencia del conjunto de datos: Creative Commons Attribution 4.0 International (CC BY 4.0).

## Alcance

Proyecto desarrollado con fines académicos. Los resultados corresponden al conjunto de datos analizado y no permiten establecer relaciones de causalidad.
