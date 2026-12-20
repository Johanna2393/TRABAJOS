# Detección de fraude con tarjetas de crédito

Universidad Nacional del Callao. Maestría en Inteligencia Artificial y Ciencia de Datos.
Programación, Estadística y Analítica de Datos (MICD103). Grupo 8, tema 4.

Mariela Angles Mengoa, Wilfredo Castro Cabanillas, Leonardo Chavez Canto, Johanna Condori Gutierrez y Dunker Chuck Chavez Soto.

## Cómo reproducir el análisis

1. Abra [el cuaderno ejecutado](codigo/Fraude_tarjeta_credito_proyecto_(1).ipynb) en Jupyter o súbalo a Google Colab. Las salidas ya están guardadas. Para repetir el cálculo localmente use Python 3.12 y ejecute `python -m pip install -r requirements.txt` en un entorno con Jupyter.
2. Ejecute las celdas en orden. La primera celda de código busca creditcard.csv en el directorio de trabajo. Si no lo encuentra, descarga la [copia pública de TensorFlow](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv) de la [base ULB y Worldline](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud). La huella SHA-256 es `76274b691b16a6c49d3f159c883398e03ccd6d1ee12d9d8ee38f4b4b98551a89`. El CSV de 151 MB se obtiene a demanda.
3. La ejecución crea dos CSV descriptivos en el directorio de trabajo, las tablas en resultados y las figuras de Plotly en graficos. En la entrega se agrupan el diccionario y los descriptivos bajo datos. Conserve plotly.min.js junto a los HTML de graficos. El tablero ejecutivo es autónomo.
4. El tablero y el observatorio contienen una copia de los resultados. Una nueva ejecución actualiza las tablas y escenarios.json, pero no reescribe automáticamente los dos visores. El mapa 3D combina 342 fraudes y 2 000 pagos legítimos del entrenamiento. La proporción de la muestra es ilustrativa.

## Evidencia por sección

| Sección | Material |
|---|---|
| 2 y 3 | Diccionario, estadísticos descriptivos, atípicos y gráficos por hora e importe |
| 4 | Permutaciones, correlaciones, distribuciones e intervalos descriptivos |
| 5.1 y 5.2 | validacion.csv y calibracion.csv |
| 5.3 | costos.csv, sensibilidad.csv y bootstrap_costos.csv |
| 5.4 y 5.5 | clasificacion_05.csv, comparacion_RF_RL.csv, diferencias_RF_RL.csv y montecarlo.csv |
| 5.6 a 5.8 | Diagnóstico del logit, regresión auxiliar del importe, comparación por F1 e intervalos |
| 6 | Fraudes por importe, cruce de alertas, diferencias pareadas en costos y capacidad de revisión |

## Criterios de lectura

Las 283 726 operaciones contienen 473 fraudes. El orden temporal produce 170 235 registros de entrenamiento, 28 373 de calibración y 85 118 de prueba. La segunda frontera comparte el mismo segundo. En la comparación por día se emplea un corte diferente.

AP significa precisión promedio. El cuaderno la identifica como AUPRC y separa el cálculo trapezoidal en D8.2. La comparación por F1 utiliza los puntajes originales para el orden. Solo se recortan valores extremos al calcular logaritmos. El bosque de la comparación D8 tiene 100 árboles. El voto combinado de D5 utiliza un bosque distinto de 200 árboles.

El costo base supone 5 UM por revisión, eficacia completa y capacidad sin límite. El 78,1 % representa ahorro simulado respecto de 14 564,99 UM sin revisión. La regla de menor costo detectó 40 fraudes. El bosque con umbral de costo 0,10 detectó 85. La diferencia de costo fue de 120,16 UM, con intervalo del 95 % de −19,23 a 268,35 UM.

La simulación de Montecarlo se calculó en un proceso paralelo con la misma preparación, modelos y semillas. La celda D8.4 incluye el bucle completo para repetir las 100 iteraciones. El equipo, las versiones y el orden de los empates pueden introducir pequeñas diferencias al repetir la ejecución.
