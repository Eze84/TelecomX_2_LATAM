# 📡 Telecom X — Parte 2: Predicción de Cancelación (Churn)

## 📋 Descripción

Segunda etapa del proyecto de Data Science de **Telecom X**. A partir del dataset
limpio generado en la Parte 1, se desarrollaron modelos de Machine Learning para
predecir qué clientes tienen mayor probabilidad de cancelar el servicio, permitiendo
a la empresa anticiparse al problema con estrategias de retención proactivas.

---

## 🎯 Objetivos

- Preparar los datos para el modelado (encoding, balanceo, split)
- Analizar correlaciones y seleccionar variables relevantes
- Entrenar y comparar dos modelos de clasificación
- Evaluar el rendimiento con métricas especializadas
- Interpretar la importancia de variables
- Generar conclusiones y estrategias de retención

---

## 🗂️ Estructura del Proyecto
```
telecomx-churn/
│
├── TelecomX_Analisis_Churn.ipynb      # Parte 1 — EDA y limpieza
├── TelecomX_Prediccion_Churn.ipynb    # Parte 2 — Modelado predictivo
├── TelecomX_cleaned.csv               # Dataset limpio generado en Parte 1
└── README.md                          # Este archivo
```

---

## 🔄 Pipeline de Modelado

### 1. Preprocesamiento
| Etapa | Detalle |
|---|---|
| Eliminación de columnas | `customerID` removido |
| One-Hot Encoding | Variables categóricas con `pd.get_dummies(drop_first=True)` |
| Desbalance de clases | Ratio 2.7:1 tratado con `class_weight='balanced'` |
| Normalización | No aplicada (modelos basados en árboles) |
| Split | 80% train / 20% test con `stratify=y` |

### 2. Modelos Entrenados
| Modelo | Normalización | Observaciones |
|---|---|---|
| 🌿 Árbol de Decisión | No requerida | Tendencia a overfitting sin restricciones |
| 🌲 Random Forest | No requerida | Mejor generalización por bagging (100 árboles) |

### 3. Métricas de Evaluación
- Accuracy, Precision, Recall, F1-Score
- Matriz de confusión
- Comparación train vs test para detectar overfitting

---

## 💡 Principales Hallazgos

### 🔴 Factores de alto riesgo
- **Contrato mes a mes** → ~42% de churn
- **Fiber Optic** → mayor tasa de evasión entre los tipos de internet
- **Electronic check** → ~45% de churn asociado
- **Tenure < 12 meses** → período de mayor riesgo
- **Cargos mensuales elevados** → correlación positiva con churn
- **Adultos mayores** → tasa de churn ~41%

### 🟢 Factores protectores
- **Contrato bianual** → churn < 5%
- **Alta antigüedad** → clientes con +3 años raramente cancelan
- **Pago automático** → mayor retención
- **Servicios adicionales** → actúan como ancla de fidelización

---

## 🚀 Estrategias de Retención

1. Incentivar migración de contratos mensuales a anuales
2. Auditar y mejorar la experiencia del servicio Fiber Optic
3. Promover el débito automático con beneficios económicos
4. Implementar onboarding intensivo en los primeros 3 meses
5. Diseñar planes especiales para adultos mayores
6. Ofrecer bundles con servicios adicionales desde el inicio

---

## 📊 Modelo Recomendado

**Random Forest** — mejor equilibrio entre precisión y recall, menor overfitting
y mayor robustez ante ruido en los datos. Recomendado para implementación en
producción como sistema de scoring mensual de riesgo de churn.

---

## 🛠️ Tecnologías Utilizadas

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-green?logo=pandas)
![Scikit--learn](https://img.shields.io/badge/Scikit--learn-1.3+-orange?logo=scikitlearn)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7+-red)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12+-teal)
![Colab](https://img.shields.io/badge/Google%20Colab-notebook-yellow?logo=googlecolab)

---

## ▶️ Cómo ejecutar

1. Asegurate de tener `TelecomX_cleaned.csv` en el mismo directorio
2. Abrí `TelecomX_Prediccion_Churn.ipynb` en Google Colab
3. Ejecutá las celdas en orden

---

## 🔗 Proyecto completo

| Parte | Descripción |
|---|---|
| [Parte 1 — EDA](./TelecomX_Analisis_Churn.ipynb) | Extracción, limpieza y análisis exploratorio |
| [Parte 2 — ML](./TelecomX_Prediccion_Churn.ipynb) | Modelado predictivo y estrategias de retención |

---

## 👤 Autor

Desarrollado como parte del programa de formación en Data Science — Alura LATAM.
