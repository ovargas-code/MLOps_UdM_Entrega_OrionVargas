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