# 💧 Calidad del Agua — Ríos de la India
### Machine Learning con PySpark · MLlib · Keras

> Proyecto individual — Procesamiento de Alto Volumen de Datos  
> Pontificia Universidad Javeriana · Master en HPC · 2026

---

## 📋 Descripción

Implementación de un pipeline completo de Machine Learning distribuido para diagnosticar la **calidad del agua en ríos de la India**, ejecutado sobre un cluster real **Hadoop + Spark Standalone v3.5.5**.

El proyecto calcula el **Índice de Calidad del Agua (WQI)** a partir de parámetros fisicoquímicos de 534 estaciones de monitoreo distribuidas en 15 estados, y entrena tres modelos predictivos para clasificar y/o predecir la calidad del agua.

---

## 📊 Dataset

| Característica | Detalle |
|----------------|---------|
| Fuente | Central Pollution Control Board — [RiverIndia](https://www.cpcb.nic.in) |
| Registros originales | 534 |
| Registros tras limpieza | 447 (87 eliminados por nulos — 16.3%) |
| Estados cubiertos | 15 |
| Parámetros | TEMP, DO, pH, CONDUCTIVITY, BOD, NITRATE\_N\_NITRITE\_N, FECAL\_COLIFORM |
| Almacenamiento | HDFS → `hdfs://10.195.34.34:9000/csv/waterquality.csv` |

---

## 🏗️ Estructura del Repositorio

```
📦 calidad-agua-india/
├── 📓 Clean_ML_Water.ipynb      ← Cuaderno principal con todo el pipeline
├── 📄 waterquality.csv          ← Dataset local (también disponible en HDFS)
├── 📄 README.md                 ← Este archivo
└── 📄 requirements.txt          ← Dependencias del entorno
```

---

## 🔬 Pipeline de Procesamiento

```
HDFS ──► Carga PySpark ──► EDA & Limpieza ──► Cálculo WQI ──► ML ──► Evaluación
         (Celda 1-2)        (Celda 3-4)        (Celda 5-6)   (C7-11)  (Celda 12-13)
```

### Celdas del cuaderno

| Celda | Descripción |
|-------|-------------|
| 1 | Importación de bibliotecas y sesión Spark |
| 2 | Carga del CSV desde HDFS |
| 3 | EDA: tipos de datos, estadísticas y limpieza de nulos |
| 4 | Visualización de parámetros fisicoquímicos |
| 5 | Cálculo de rangos de calidad por parámetro (qrPH, qrDO, ...) |
| 6 | Ponderación WQI, índice final y etiqueta CALIDAD |
| 7 | Histograma WQI por estado y matriz de correlación |
| 8 | Preparación de datos para ML (split 80/20, VectorAssembler) |
| 9 | Modelo 1 — Red Neuronal Keras (Regresión WQI) |
| 10 | Modelo 2 — Random Forest MLlib (Clasificación CALIDAD) |
| 11 | Modelo 3 — Regresión Logística MLlib (Clasificación CALIDAD) |
| 12 | Comparación final de modelos y veredicto |
| 13 | Conclusiones, hallazgos y recomendaciones |

---

## 🤖 Modelos Implementados

### Modelo 1 — Red Neuronal Keras
- **Tarea**: Regresión → predice el valor numérico del WQI
- **Arquitectura**: 3 capas Dense (350 neuronas, ReLU) + Dropout(0.2)
- **Optimizador**: Adam (LR=0.001) · 200 épocas · Batch=81
- **Parámetros**: 248,501
- **Resultado**: R²=−0.7545 · RMSE=19.52 ⚠️ *Overfitting severo*

### Modelo 2 — Random Forest (MLlib) ✅ Modelo seleccionado
- **Tarea**: Clasificación → predice categoría CALIDAD
- **Config**: 100 árboles · maxDepth=10 · featureSubset=sqrt
- **Resultado**: **Accuracy=96.9% · F1=0.9685**
- **Feature más importante**: qrFecal (42.7%)

### Modelo 3 — Regresión Logística Multinomial (MLlib)
- **Tarea**: Clasificación → predice categoría CALIDAD
- **Config**: StandardScaler + regParam=0.01 (L2) · 42 iteraciones
- **Resultado**: Accuracy=89.1% · F1=0.8650 ⚠️ *Falla en clase Excelente*

---

## 📈 Comparación de Modelos

| Modelo | Tarea | Accuracy | F1-Score | RMSE | R² |
|--------|-------|----------|----------|------|----|
| Red Neuronal Keras | Regresión | — | — | 19.52 | −0.7545 |
| **Random Forest ✅** | Clasificación | **96.9%** | **0.9685** | — | — |
| Reg. Logística | Clasificación | 89.1% | 0.8650 | — | — |

---

## 🌊 Escala WQI y Resultados

| Categoría | Rango WQI | Estaciones | % |
|-----------|-----------|------------|---|
| 🟢 Excelente | [0 – 25) | 11 | 2.5% |
| 🔵 Buena | [25 – 50) | 95 | 21.3% |
| 🟠 Baja | [50 – 75) | 271 | 60.6% |
| 🔴 Muy Baja | [75 – 100] | 70 | 15.7% |

**WQI promedio: 61.34** · Mín: 10.12 · Máx: 95.12

> Referencia metodológica: Tyagi et al. (2020) — [IntechOpen](https://www.intechopen.com/chapters/69568)

---

## 🔑 Hallazgos Principales

- **FECAL_COLIFORM** es el parámetro más crítico: outliers hasta **310,000 UFC/100mL** (límite OMS: 500). El 35.8% de estaciones con puntaje 0.
- **CONDUCTIVITY**: el 61.9% de muestras superan los 300 µS/cm → alta mineralización estructural.
- **NITRATE_N_NITRITE_N**: irrelevante (importancia = 0.000 en todos los modelos) — el 99.8% de muestras en rango seguro.
- **DO** tiene la mayor correlación positiva con el WQI (+0.44).
- **Kerala** mayor WQI promedio (83.88) pero solo 2 estaciones — dato no representativo.
- **Bihar** el estado más crítico representativo: 60 estaciones con WQI promedio 55.3.

---

## ⚙️ Infraestructura

```
Cluster Spark Standalone v3.5.5
Master: spark://10.195.34.34:7077
HDFS  : hdfs://10.195.34.34:9000
Python: 3.12.3 (Anaconda)
IDE   : JupyterLab (acceso vía VPN)
```

---

## 🚀 Cómo Ejecutar

### Requisitos previos

```bash
# El entorno ya está configurado en el cluster de la universidad.
# Acceder vía VPN + JupyterLab:
http://10.195.34.34:8000/jupyter/user/usuarioXX/lab
```

### Orden de ejecución

```
1. Ejecutar las celdas en orden secuencial (Celda 1 → Celda 13)
2. La sesión Spark se crea automáticamente en la Celda 1
3. Los datos se cargan desde HDFS en la Celda 2
4. No modificar el orden — cada celda depende de variables de la anterior
```

### Dependencias Python

```python
pyspark      # >= 3.5.5  (disponible en el cluster)
keras        # >= 3.x    (TensorFlow backend)
scikit-learn # >= 1.4
numpy
pandas
matplotlib
seaborn
findspark
```

---

## 📚 Referencias

1. Tyagi, S., Sharma, B., Singh, P., & Dobhal, R. (2020). *Water Quality Assessment in Terms of Water Quality Index*. IntechOpen. https://www.intechopen.com/chapters/69568

2. Apache Spark (2024). *MLlib Machine Learning Library — Documentation v3.5*. https://spark.apache.org/docs/latest/ml-guide.html

3. Chollet, F. (2021). *Deep Learning with Python*, 2nd ed. Manning Publications.

4. World Health Organization (2022). *Guidelines for Drinking-water Quality*, 4th ed. https://www.who.int/publications/i/item/9789240045064

5. Central Pollution Control Board, India. *River Water Quality Monitoring Data (RiverIndia)*. https://www.cpcb.nic.in

---

## 👤 Autor

**Jhonathan Murcia**  
Master en Inteligencia Artificial  
Pontificia Universidad Javeriana · 2026

---

<div align="center">
  <sub>Proyecto desarrollado sobre infraestructura HPC real — Cluster Hadoop/Spark · Pontificia Universidad Javeriana</sub>
</div>
