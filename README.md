# 🌍 Análisis de tendencias en emisiones agrícolas globales (FAOSTAT, 1990–2022)

Análisis exploratorio y modelado de la tendencia temporal de emisiones de gases de efecto invernadero en el sector agrícola a nivel mundial, utilizando datos oficiales de la FAO. El objetivo es determinar si existe una tendencia sostenida y modelarla para proyectar valores al año 2030.

---

## 📌 Contexto

La agricultura representa aproximadamente el 18–20% de las emisiones globales de gases de efecto invernadero. La base de datos **FAOSTAT** del Departamento de Estadística de la FAO registra estas emisiones por país, tipo de gas y año, permitiendo analizar su evolución histórica.

Este proyecto trabaja con **2,4 millones de registros** del módulo de emisiones de FAOSTAT, depurados e integrados a partir de cinco tablas de referencia, y filtrados a **1,97 millones de registros** correspondientes a países reconocidos por la ONU.

---

## 🎯 Pregunta central

> ¿Existe una tendencia sostenida en las emisiones agrícolas globales a lo largo del tiempo, y es posible modelarla para proyectar valores futuros?

---

## 📦 Dataset

| Fuente | Descripción |
|---|---|
| [FAOSTAT](https://www.fao.org/faostat/es/#data/GT) | Emisiones totales del sector agropecuario — FAO |
| [ONU M49](https://unstats.un.org/unsd/methodology/m49/) | Códigos de países reconocidos por las Naciones Unidas (web scraping) |

El dataset incluye registros por **país, producto, tipo de gas, año y fuente**, con valores en kilotones. Se integraron cinco archivos CSV del paquete FAOSTAT (áreas, elementos, fuentes, símbolos y datos normalizados) mediante merges sucesivos.

---

## 🛠️ Tecnologías

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.x-F7931E?logo=scikitlearn)
![Seaborn](https://img.shields.io/badge/Seaborn-0.13-4C72B0)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?logo=googlecolab)

```
pandas · numpy · matplotlib · seaborn · scipy
scikit-learn (LinearRegression, r2_score, mean_absolute_error, mean_squared_error)
```

---

## 📊 Metodología

### 1. Carga e integración
- Descarga automática del ZIP desde FAOSTAT y descompresión en runtime.
- Integración de 5 DataFrames mediante joins sucesivos sobre códigos FAO.
- Tabla maestra resultante: **2.397.460 filas × 20 columnas**.

### 2. Filtrado por países reconocidos por la ONU
- Web scraping de la tabla M49 oficial de la ONU (`pd.read_html`).
- Filtrado del dataset contra los códigos M49 para excluir agregados regionales (continentes, bloques).
- Resultado: **1.977.746 registros** correspondientes solo a países.

### 3. Limpieza y reducción de columnas
- Eliminación de columnas redundantes (códigos internos, columnas duplicadas por join).
- Dataset limpio: **8 columnas** — País, Producto, Tipo_de_Emision, Año, Fuente_dato, Unidad, Valor_emision, Descripcion_simbolo.

### 4. Filtrado temporal
- Se excluyeron registros anteriores a **1990** y registros marcados como "Valor previsto".
- Período analizado: **1990–2022** (33 años de datos consistentes).

### 5. Análisis exploratorio
- Tendencia de emisiones globales por año (total y promedio).
- Top 10 países por emisiones acumuladas.
- Distribución por tipo de gas (CH₄, CO₂, N₂O y equivalentes).
- Análisis de asimetría (skew = 0.103), boxplot y KDE.

### 6. Correlación de Pearson
- Cálculo manual del coeficiente entre `Año` y `Promedio_Emisiones`.
- Validación mediante matriz de correlación con heatmap.

### 7. Regresión lineal simple
- Variable predictora: `Año`; variable respuesta: `Promedio_Emisiones`.
- Evaluación con R², MAE y RMSE.
- Análisis de residuos para verificar linealidad del ajuste.
- Proyección al año 2030.

---

## 🔍 Resultados

### Métricas del modelo

| Métrica | Valor |
|---|---|
| R² | **0.9483** |
| MAE | 140.79 kt |
| RMSE | 193.99 kt |
| Pendiente (β₁) | **87.27 kt/año** |
| Intercepto (β₀) | −167.095 |

### Hallazgos principales

- 📈 **Las emisiones crecen ~87 kt por año** en promedio a nivel global desde 1990.
- 🔗 **r de Pearson = 0.9738** entre año y promedio de emisiones — correlación muy fuerte y positiva.
- 🌡️ **Proyección 2030**: ~10.061 kt promedio por registro (≈ 497 millones de kilotones en total).
- 🏭 Los países con mayor emisión acumulada corresponden a las principales economías agrícolas del mundo.
- 🔬 El análisis de residuos no muestra patrones sistemáticos, validando el supuesto de linealidad.

---

## 📁 Estructura del repositorio

```
faostat-emisiones-globales/
│
├── Trabajo_Práctico_Nro_3_Grupo_2.ipynb   # Notebook principal
└── README.md
```

---

## ▶️ Cómo ejecutar

1. Abrí el notebook en **Google Colab**.
2. El dataset se descarga automáticamente desde los servidores de FAOSTAT al ejecutar la primera celda — no requiere descarga manual.
3. Ejecutá las celdas en orden. Las dependencias (`pandas`, `sklearn`, `seaborn`, `scipy`) están disponibles en Colab por defecto.

---

## 📝 Conclusiones

El modelo de regresión lineal explica el **94,83% de la variabilidad** en las emisiones promedio anuales, confirmando una tendencia creciente sostenida en el período 1990–2022. La proyección al año 2030 estima emisiones promedio de aproximadamente **10.061 kt por registro**, lo que subraya la urgencia de políticas de mitigación efectivas.

Como trabajo futuro, incorporar modelos no lineales (regresión polinómica, series de tiempo) permitiría capturar aceleraciones o desaceleraciones en la tendencia, especialmente frente a eventos disruptivos como acuerdos climáticos internacionales o crisis económicas globales.

---

## 👩‍💻 Autora

**Andrea Nuñez** · [LinkedIn](https://www.linkedin.com/in/andreavenunez) · [GitHub](https://github.com/AndreNuez)

*Trabajo Práctico Integrador — Metodología Analítica de Datos - JULIO 2025*
