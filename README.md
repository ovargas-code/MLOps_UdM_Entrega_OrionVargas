# Entrega individual - MLOps UdeM

## Autor
Orión Vargas

## Repositorio
Este repositorio contiene mi solución individual para la actividad del módulo introductorio de MLOps, enfocada en la continuación y mejora del notebook base de clasificación binaria.

## Objetivo de la actividad
Desarrollar una versión extendida del notebook inicial, aplicando buenas prácticas de machine learning y experimentación reproducible, sin necesidad de desplegar la solución.

## Archivo principal
`01-Intro-ML/01_mlops_intro_notebook.ipynb`

## Mejoras implementadas
En esta entrega se realizaron las siguientes modificaciones sobre el notebook original:

- Prueba de estrategias alternativas de imputación para variables numéricas.
- Creación de nuevas variables derivadas (*feature engineering*).
- Uso de `BinaryEncoder` para variables categóricas.
- Uso de `MinMaxScaler` para variables numéricas.
- Entrenamiento del modelo con `RandomForestClassifier`.
- Búsqueda de mejores hiperparámetros mediante `GridSearchCV`.
- Prueba de diferentes configuraciones de partición de datos (*train/test split*).
- Evaluación e interpretación de métricas de desempeño.

## Enfoque metodológico
La solución se construyó bajo una lógica de pipeline de machine learning, con separación entre:

1. preparación de datos
2. transformación de variables
3. entrenamiento del modelo
4. ajuste de hiperparámetros
5. evaluación del rendimiento

Esto permite una ejecución reproducible y reduce riesgos de *data leakage*.

## Métricas analizadas
Para evaluar el desempeño del modelo se revisaron, entre otras, las siguientes métricas:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Matriz de confusión

Además, se incluyó interpretación de resultados para identificar cuál métrica resulta más útil según el tipo de error que se quiera priorizar.

## Interpretación breve de resultados
En esta solución no me limité a entrenar un modelo, sino que comparé decisiones de preprocesamiento y ajuste para entender su efecto en el desempeño. La evaluación se hizo con métricas como *accuracy*, *precision*, *recall*, *F1-score* y *ROC-AUC*, además de la matriz de confusión. Considero que, para este caso, la métrica más útil no es solo el *accuracy*, porque puede ocultar errores importantes si las clases no están perfectamente balanceadas. Por eso resulta más valioso analizar conjuntamente *precision* y *recall*: la primera permite medir qué tan confiables son las predicciones positivas, y la segunda qué tantos casos positivos reales logra detectar el modelo. El *F1-score* resume ese equilibrio, mientras que el *ROC-AUC* permite valorar la capacidad general de discriminación del clasificador. En términos prácticos, la mejor métrica depende del costo del error: si interesa evitar promociones innecesarias, conviene priorizar *precision*; si interesa no dejar por fuera clientes que sí deberían recibirla, conviene priorizar *recall*.

## Herramientas utilizadas
- Python
- pandas
- numpy
- scikit-learn
- category_encoders
- matplotlib
- seaborn

## Estructura relevante del repositorio
```text
01-Intro-ML/
└── 01_mlops_intro_notebook.ipynb
```

## Rama de desarrollo
La solución fue desarrollada en la rama:

`feature/mlops-notebook-randomforest`

## Comentario final
Esta entrega busca no solo mejorar el desempeño del modelo, sino también demostrar comprensión del flujo de trabajo de una solución de machine learning, desde el preprocesamiento hasta la interpretación de métricas y la organización del proyecto en GitHub.
