# Predicción de la recuperación de oro

## Objetivo

Desarrollar un modelo de regresión que estime la recuperación de oro en dos etapas del proceso: concentrado rougher y concentrado final. Los modelos se comparan con sMAPE, dando un peso de 25 % al objetivo rougher y de 75 % al objetivo final.

## Proceso

- Revisé la calidad, estructura y valores faltantes de los datos.
- Comprobé el cálculo de la recuperación rougher; el error absoluto medio fue prácticamente cero en 14,287 registros válidos.
- Ordené los registros por fecha y completé características con un límite de tres observaciones consecutivas.
- Analicé las concentraciones de oro, plata y plomo, el tamaño de las partículas y los registros con concentraciones totales anómalas.
- Comparé una referencia basada en la mediana, regresión lineal, árboles de decisión y bosque aleatorio mediante validación cruzada temporal.

## Resultados

El bosque aleatorio obtuvo el mejor sMAPE combinado en validación cruzada: **9.000** (6.513 para rougher y 9.828 para la recuperación final).

En la evaluación sobre el conjunto de prueba, el sMAPE combinado fue **7.524** (4.480 para rougher y 8.539 para la recuperación final). La evaluación utilizó únicamente los objetivos disponibles y alineados por fecha.

## Archivos de datos

Los CSV originales no están incluidos en este repositorio. Para ejecutar el notebook, coloca estos archivos en la misma carpeta que el notebook:

- `gold_recovery_train.csv`
- `gold_recovery_test.csv`
- `gold_recovery_full.csv`

## Ejecución

Instala las dependencias:

```bash
pip install pandas numpy matplotlib scikit-learn jupyter