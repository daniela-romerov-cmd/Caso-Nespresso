Nespresso Sales Analysis & ML Prediction | Python
Objetivo: Analizar el comportamiento de ventas 2024-2025 del segmento de cápsulas de café de Nespresso Colombia, identificar patrones por canal, período y método de pago, y construir un modelo predictivo de cantidad vendida (QUANTITY) a partir de variables temporales y comerciales.
Dataset: Data de ventas transaccional de Nespresso Colombia, con información de cantidad, facturación, canal de venta, método de pago, tecnología de pedido y fecha de despacho.
Herramientas: Python · pandas · numpy · scikit-learn · matplotlib · seaborn · scipy
Flujo de trabajo: Limpieza y preparación de datos — tratamiento de problemas de formato (encoding, separadores), eliminación de variables constantes y filtrado del segmento CAPSULES
Transformación de variables — conversión de tipos, extracción de componentes de fecha (año, mes, semana, día), mapeo de canales de venta a nombres descriptivos
Análisis Exploratorio (EDA) — distribución de ventas por canal, período y método de pago, identificación de patrones temporales
Feature Engineering — Label Encoding para variables categóricas, transformación logarítmica de variables con sesgo (QUANTITY y TURNOVER), identificación y corrección de data leakage
Modelado y comparación de modelos — entrenamiento y evaluación de Regresión Lineal, Random Forest y Gradient Boosting
Evaluación — comparativo de modelos por R², MAE y RMSE, análisis de importancia de features del mejor modelo

Resultado: Gradient Boosting obtuvo el mejor desempeño predictivo. Las variables temporales (semana del año, mes) resultaron las más importantes para predecir la cantidad vendida.
