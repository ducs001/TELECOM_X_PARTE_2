# 📊 Predicción de Cancelación de Clientes (Churn) – Telecom X_parte_2

## 📌 Descripción del Proyecto

Este proyecto tiene como objetivo desarrollar modelos de **Machine Learning** capaces de predecir la cancelación de clientes (churn) en la empresa Telecom X.

La cancelación de clientes es un problema crítico en el sector de telecomunicaciones, ya que impacta directamente en los ingresos de la empresa. Por ello, identificar clientes con alto riesgo de cancelar permite implementar estrategias de retención oportunas.

En este proyecto se realizó un proceso completo de análisis de datos, desde la preparación del dataset hasta la construcción y evaluación de modelos predictivos.

---

# 🎯 Objetivos

- Preparar los datos para el modelado predictivo.
- Analizar las variables que influyen en la cancelación de clientes.
- Construir modelos de clasificación para predecir churn.
- Evaluar el desempeño de los modelos utilizando métricas de machine learning.
- Identificar los factores más importantes asociados a la cancelación.

---

# 🧠 Tecnologías Utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

---

# 📂 Dataset

El dataset contiene información sobre clientes de Telecom X, incluyendo:

- Datos demográficos
- Servicios contratados
- Información de facturación
- Tipo de contrato
- Método de pago
- Cargos mensuales y totales
- Variable objetivo **Churn** (cancelación del servicio)

Fuente del dataset:https://raw.githubusercontent.com/ducs001/TELECOM_X_PARTE_2/refs/heads/main/datos_tratados.csv

---

# ⚙️ Proceso del Proyecto

## 1️⃣ Preparación de los datos

Se realizaron los siguientes pasos de preprocesamiento:

- Eliminación de variables irrelevantes como `customerID`
- Conversión de variables categóricas a variables numéricas mediante **One-Hot Encoding**
- Revisión de tipos de datos
- Análisis del balance de la variable objetivo

---

## 2️⃣ Análisis Exploratorio de Datos

Se analizaron diferentes variables para identificar patrones asociados a la cancelación, incluyendo:

- Tiempo de permanencia del cliente
- Cargos mensuales
- Cargos totales
- Tipo de servicio de internet
- Servicios adicionales

También se generó una **matriz de correlación** para identificar relaciones entre variables.

---

## 3️⃣ División de los datos

El dataset se dividió en:

- **70% datos de entrenamiento**
- **30% datos de prueba**

Esto permite evaluar el desempeño de los modelos con datos no vistos previamente.

---

## 4️⃣ Modelos de Machine Learning

Se implementaron dos modelos de clasificación:

### Regresión Logística

Modelo estadístico utilizado para predecir la probabilidad de cancelación.  
Se aplicó **normalización de datos** utilizando `StandardScaler`.

### Random Forest

Modelo basado en múltiples árboles de decisión que permite capturar relaciones no lineales entre variables.

---

# 📊 Resultados de los Modelos

### Regresión Logística

Accuracy: **0.80**

Clase 0 (clientes que permanecen)

Precision: 0.84  
Recall: 0.90  
F1-score: 0.87  

Clase 1 (clientes que cancelan)

Precision: 0.65  
Recall: 0.54  
F1-score: 0.59  

---

### Random Forest

Accuracy: **0.78**

Clase 0 (clientes que permanecen)

Precision: 0.82  
Recall: 0.90  
F1-score: 0.86  

Clase 1 (clientes que cancelan)

Precision: 0.62  
Recall: 0.47  
F1-score: 0.54  

---

# 🏆 Mejor Modelo

El modelo de **Regresión Logística obtuvo el mejor desempeño general**, con mayor accuracy y mejor capacidad para detectar clientes que cancelan.

Esto lo convierte en el modelo más adecuado para este problema dentro del análisis realizado.

---

# 🔎 Variables más influyentes en la cancelación

Las variables con mayor impacto en la probabilidad de cancelación fueron:

- InternetService_Fiber optic
- Charges_Total
- StreamingTV
- PaymentMethod_Electronic check
- StreamingMovies
- PaperlessBilling
- MultipleLines
- SeniorCitizen

Estas variables muestran una relación significativa con la cancelación de clientes.

---

# 💡 Estrategias de Retención Propuestas

A partir de los resultados obtenidos se proponen las siguientes estrategias:

- Mejorar la experiencia del servicio de internet.
- Implementar programas de fidelización para nuevos clientes.
- Revisar la estructura de precios para clientes con altos cargos.
- Promover métodos de pago automáticos para mejorar la estabilidad del cliente.

---

# 🚀 Conclusión

El proyecto permitió identificar factores clave asociados a la cancelación de clientes en Telecom X y construir modelos predictivos capaces de anticipar este comportamiento.

La implementación de modelos de churn permitiría a la empresa desarrollar estrategias de retención más efectivas y mejorar la satisfacción del cliente.

---

# 👨‍💻 Autor

Proyecto desarrollado por Timoteo Flavio Taya Ramos, Estudiante del Programa ONE-ALURA-LATAM como parte del desafío de **Machine Learning – Telecom X**.

