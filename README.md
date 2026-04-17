# 🫀 Heart Disease Prediction — UCI Heart Disease Dataset

Proyecto de Machine Learning para predecir la presencia de enfermedad cardíaca usando árboles de decisión. Incluye selección estratégica de características con dos métodos distintos y optimización de hiperparámetros con GridSearchCV.

---

## 📋 Descripción

El objetivo es predecir si un paciente tiene enfermedad cardíaca (clasificación binaria) a partir de variables clínicas como edad, presión arterial, colesterol, y resultados de electrocardiograma.

La variable objetivo original `num` (0–4 niveles de severidad) se convierte a binaria:
- `0` → sin enfermedad cardíaca
- `1` → presencia de enfermedad cardíaca

---

## 📁 Estructura del proyecto

```
heart-disease-prediction/
├── Actividad2_JuanCastano.ipynb    # Notebook principal con todo el análisis
├── heart_disease_uci.csv           # Dataset (descargado de Kaggle)
├── README.md
└── requirements.txt
```

---

## 🔍 Contenido del Notebook

### 1. Carga y EDA
- Inspección del dataset (920 entradas, 16 columnas)
- Tipos de datos y valores faltantes por columna
- Estadísticas descriptivas
- Mapa de calor de correlaciones entre variables numéricas
- Justificación de la binarización de la variable objetivo

### 2. Selección de Características (2 métodos comparados)

| Método | Descripción |
|---|---|
| **SelectKBest** (f_classif) | Selecciona las 10 features con mayor estadístico F de ANOVA — relación estadística directa con la variable objetivo |
| **RFE** (Logistic Regression) | Eliminación recursiva de features — evalúa importancia dentro del contexto de un modelo predictivo, captura interacciones |

### 3. Modelos de Árbol de Decisión (5 variantes)

| Modelo | Features | Hiperparámetros | ROC AUC |
|---|---|---|---|
| Modelo 1 | SelectKBest | Default | 0.6686 |
| Modelo 2 | RFE | Default | 0.8386 |
| Modelo 3 | SelectKBest | Manual (max_depth=5) | 0.8278 |
| Modelo 4 | RFE | Manual (max_depth=4) | 0.8477 |
| **Modelo 5** | **RFE** | **GridSearchCV** | **0.8617** ✅ |

### 4. Optimización con GridSearchCV
- Grid buscado: `max_depth`, `min_samples_split`, `min_samples_leaf`, `criterion`
- Validación cruzada 5-fold, métrica: ROC AUC
- Mejor configuración encontrada: `criterion='entropy'`, `max_depth=7`, `min_samples_leaf=10`, `min_samples_split=2`

### 5. Reflexión sobre Overfitting y Generalización
- Análisis del impacto de la regularización del árbol (profundidad, mínimo de muestras)
- Comparación train vs test para detectar sobreajuste
- Impacto de la selección de features en la capacidad de generalización

---

## 📊 Métricas del mejor modelo (GridSearchCV + RFE)

| Métrica | Valor |
|---|---|
| Accuracy | — |
| Precision | 0.7939 |
| Recall | 0.8397 |
| F1-score | 0.8162 |
| **ROC AUC** | **0.8617** |

> En diagnóstico médico, el **Recall** (sensibilidad) es especialmente importante: preferimos minimizar los falsos negativos (pacientes con enfermedad no detectada).

---

## 📦 Dataset

El dataset es el **UCI Heart Disease Dataset**, combinación de las bases de datos de Cleveland, Hungary, Switzerland y Virginia.

- **Fuente:** [Kaggle — Heart Disease Data](https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data)
- 920 registros · 16 columnas · Variable objetivo: `num` (binarizada)

### Variables principales

| Variable | Tipo | Descripción |
|---|---|---|
| `age` | Numérica | Edad del paciente |
| `sex` | Categórica | Sexo |
| `cp` | Categórica | Tipo de dolor en el pecho |
| `trestbps` | Numérica | Presión arterial en reposo (mm Hg) |
| `chol` | Numérica | Colesterol sérico (mg/dl) |
| `thalch` | Numérica | Frecuencia cardíaca máxima alcanzada |
| `oldpeak` | Numérica | Depresión ST inducida por ejercicio |
| `ca` | Numérica | Número de vasos principales coloreados |
| `thal` | Categórica | Resultado de talasemia |
| `num` | Objetivo | 0 = sin enfermedad, 1–4 = con enfermedad |

---

## 🚀 Cómo ejecutar

1. Clona el repositorio:
   ```bash
   git clone https://github.com/tu-usuario/heart-disease-prediction.git
   cd heart-disease-prediction
   ```

2. Instala las dependencias:
   ```bash
   pip install -r requirements.txt
   ```

3. Descarga el dataset desde [Kaggle](https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data), renómbralo a `heart_disease_uci.csv` y colócalo en la raíz del proyecto.

4. Abre el notebook:
   ```bash
   jupyter notebook Actividad2_JuanCastano.ipynb
   ```

---

## 💡 Conclusiones clave

- **RFE supera a SelectKBest** en este problema: las features seleccionadas con un modelo predictivo de fondo capturan mejor las interacciones relevantes para clasificación binaria.
- **El ajuste de hiperparámetros es esencial**: los modelos por defecto mostraban signos de sobreajuste; limitar `max_depth` y `min_samples_leaf` mejoró la generalización.
- **GridSearchCV** encontró sistemáticamente la mejor configuración (ROC AUC 0.8617), superando el ajuste manual.
- En un contexto médico, el **Recall (0.8397)** es la métrica más crítica: minimiza los casos de enfermedad no detectada.

---

## ⚙️ Dependencias

- Python 3.8+
- pandas · numpy · matplotlib · seaborn · scikit-learn · jupyter

---

## 👤 Autor

**Juan Camilo Castaño Romero**
