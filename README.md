
# Análisis estadístico del riesgo crediticio

## Antecedentes académicos

- Universidad Andrés Bello.
- Magíster en Ciencia de Datos e Inteligencia Artificial.
- Asignatura: Estadística Computacional para la Toma de Decisiones (MCDI501).
- Evaluaciones: Sumativa 1 y Sumativa 2.
- Autor: Fauricio Corona Anfossi.
- Período: diciembre de 2026.

## Objetivo general

Analizar las características demográficas y financieras de los clientes de tarjetas de crédito, mediante técnicas de estadística descriptiva, inferencial y computacional, con el propósito de identificar factores asociados al incumplimiento de pago y evaluar la estabilidad de los resultados obtenidos.

## Descripción de los datos

El estudio utiliza el conjunto de datos Default of Credit Card Clients, compuesto por 30.000 registros y 25 variables, incluyendo el identificador y la variable objetivo.

## Sumativa 1: Análisis exploratorio e inferencial

### Metodología

1. Preparación, revisión y limpieza de datos.
2. Generación artificial de valores faltantes mediante el mecanismo MCAR.
3. Comparación de métodos de imputación mediante MAE y RMSE.
4. Análisis exploratorio univariado y bivariado.
5. Estimación de parámetros e intervalos de confianza.
6. Pruebas de hipótesis y evaluación del tamaño del efecto.
7. Conclusiones, recomendaciones y limitaciones.

### Principales resultados

- Tasa de incumplimiento crediticio del 22,12 %.
- Intervalo de confianza del 95 % para la tasa de incumplimiento: 21,65 % a 22,59 %.
- Límite de crédito promedio un 26,95 % inferior en los clientes con incumplimiento.
- Asociación estadísticamente significativa entre el atraso previo y el incumplimiento posterior.

[Acceder al notebook de la Sumativa 1](02-notebooks/)

## Sumativa 2: Validación estadística, simulación y remuestreo

Esta etapa da continuidad al análisis desarrollado en la Sumativa 1, evaluando la estabilidad, consistencia y robustez de los resultados estadísticos.

### Metodología

1. Reproducción del tratamiento de datos de la Sumativa 1.
2. Estimación de intervalos de confianza mediante bootstrap percentil y BCa.
3. Validación de hipótesis mediante pruebas de permutación.
4. Evaluación de la estabilidad de las correlaciones.
5. Simulación Monte Carlo del incumplimiento crediticio.
6. Comparación de escenarios según el tamaño de la cartera.
7. Análisis de robustez mediante Jackknife, winsorización y exclusión de valores extremos.
8. Evaluación de sensibilidad frente a distintos métodos de imputación.
9. Consolidación de resultados y recomendaciones metodológicas.

### Principales resultados

- Consistencia entre los intervalos de confianza clásicos y bootstrap.
- Confirmación de diferencias estadísticamente significativas en el límite de crédito entre clientes con y sin incumplimiento.
- Estabilidad del signo de las cinco correlaciones evaluadas.
- Tasa media simulada de incumplimiento del 22,0945 % para una cartera de 1.000 clientes y 10.000 simulaciones.
- Probabilidad simulada del 1,22 % de superar una tasa de incumplimiento del 25 % en una cartera de 1.000 clientes.
- Reducción de la variabilidad de la tasa de incumplimiento al aumentar el tamaño de la cartera, bajo los supuestos del modelo binomial.
- Mayor sensibilidad del monto del último pago frente a valores extremos.
- Menor RMSE mediante imputación por regresión en las dos variables evaluadas.

### Archivos de la Sumativa 2

- [Notebook de análisis estadístico](03-sumativa-2/Sumativa-2-Riesgo-Crediticio-Ordenado.ipynb)
- [Informe de resultados en PDF](03-sumativa-2/Informe_Sumativa_2_RiesgoCred.pdf)
- [Resultados estadísticos validados en Excel](03-sumativa-2/Resultados_Validados_Sumativa_2.xlsx)
- [Documentación de la Sumativa 2](03-sumativa-2/README.md)

## Organización del repositorio

- `01-datos/`: conjunto de datos utilizado en el estudio.
- `02-notebooks/`: desarrollo del análisis estadístico de la Sumativa 1.
- `03-sumativa-2/`: notebook, informe y resultados de la segunda evaluación.
- `README.md`: documentación general del proyecto.
- `requirements.txt`: dependencias del proyecto.

## Requisitos de ejecución

- Python 3.
- Jupyter Notebook, JupyterLab o JupyterLite.
- pandas.
- numpy.
- matplotlib.
- seaborn.
- scipy.
- xlrd (versión 2.0.1 o superior).
- openpyxl.

Para entornos locales, las dependencias pueden instalarse mediante:

```bash
pip install -r requirements.txt
```

En JupyterLite, las dependencias adicionales se instalan mediante micropip, según las instrucciones incluidas en el notebook.

Para reproducir el análisis, se debe verificar la ubicación del archivo de datos, disponer de las dependencias necesarias y ejecutar las celdas en orden.

Se utilizaron semillas aleatorias para favorecer la reproducibilidad de los procedimientos estadísticos.

## Limitaciones del estudio

Los resultados se encuentran condicionados por las características del conjunto de datos, los métodos de imputación y los supuestos estadísticos utilizados.

La simulación Monte Carlo considera independencia entre clientes y una probabilidad de incumplimiento constante, sin incorporar factores macroeconómicos ni dependencia entre deudores.

Las asociaciones estadísticas identificadas no implican necesariamente relaciones causales.

## Fuente de datos

Yeh, I. C. (2009). *Default of Credit Card Clients* [Conjunto de datos]. UCI Machine Learning Repository. https://doi.org/10.24432/C55S3H

Licencia del conjunto de datos: Creative Commons Attribution 4.0 International (CC BY 4.0).


## Alcance

Proyecto desarrollado con fines académicos. Los resultados corresponden al conjunto de datos analizado y no permiten establecer relaciones de causalidad.
