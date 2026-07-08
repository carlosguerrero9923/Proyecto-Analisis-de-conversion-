<div align="center">

# 📊 Análisis del Embudo de Conversión y Evaluación A/A/B de la Experiencia de Usuario
### Identificando puntos de fricción en el proceso de compra y midiendo el impacto de un cambio de tipografía

<img src="https://img.shields.io/badge/Python-Data%20Analysis-blue?style=for-the-badge&logo=python">
<img src="https://img.shields.io/badge/Pandas-Data%20Cleaning-black?style=for-the-badge&logo=pandas">
<img src="https://img.shields.io/badge/NumPy-Statistical%20Analysis-blue?style=for-the-badge&logo=numpy">
<img src="https://img.shields.io/badge/Matplotlib-Visualization-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/Scipy-Hypothesis%20Testing-red?style=for-the-badge">
<img src="https://img.shields.io/badge/Statsmodels-A%2FB%20Testing-9cf?style=for-the-badge">

</div>

---

## 📌 Descripción del Proyecto

Este proyecto analiza el comportamiento de los usuarios dentro de una **aplicación móvil de productos alimenticios**, mediante el estudio del **embudo de conversión** y la evaluación de un **experimento A/A/B**.

Se identifican las etapas donde se producen las mayores pérdidas de usuarios durante el proceso de compra y se mide el impacto de un cambio de tipografía en la aplicación. A través de técnicas de análisis exploratorio de datos y pruebas de hipótesis estadísticas, se determina si las nuevas fuentes afectan significativamente el comportamiento de los usuarios y las tasas de conversión.

---

## 🎯 Objetivo del negocio

Determinar en qué punto del recorrido de compra se pierden más usuarios y si un cambio de diseño (tipografía) mejora la experiencia, para ayudar al equipo de producto a:

✔ Priorizar mejoras en las etapas del embudo con mayor abandono
✔ Validar experimentos A/B con criterio estadístico antes de escalarlos
✔ Tomar decisiones de diseño basadas en datos y no en intuición
✔ Incrementar la tasa de conversión final

---

## 🧠 Preguntas de análisis

Durante el proyecto se buscaron respuestas a preguntas clave:

- ¿En qué etapa del embudo se pierde la mayor cantidad de usuarios?
- ¿Cuál es la tasa de conversión total, desde el ingreso a la app hasta el pago?
- ¿El experimento A/A confirma que la división de los grupos de control fue correcta?
- ¿El cambio de tipografía (grupo 248) afecta el comportamiento de los usuarios?
- ¿Las diferencias observadas entre grupos son estadísticamente significativas?

---

## 📂 Dataset utilizado

| Dataset | Descripción |
|---|---|
| `logs_exp_us.csv` | Registro de eventos de usuarios dentro de la app: nombre del evento, ID del dispositivo, marca temporal y grupo de experimento (`ExpId`) |

**Volumen de datos:** 244.126 registros · 7.551 usuarios únicos · 5 eventos distintos
**Periodo cubierto:** 25 de julio de 2019 – 7 de agosto de 2019

---

## ⚙️ Proceso realizado

### 1️⃣ Carga y exploración de datos
- Revisión de estructura y tipos de datos
- Validación de nulos y consistencia del registro

---

### 2️⃣ Limpieza y transformación
✔ Estandarización de nombres de columnas a minúsculas (`event`, `id`, `timestamp`, `exp_id`)
✔ Conversión de `timestamp` a formato `datetime`
✔ Creación de la variable `event_date` para análisis temporal

---

### 3️⃣ Estudio del comportamiento y calidad de los datos
📅 Cálculo del rango temporal de los datos
📊 Conteo de eventos y usuarios únicos (32,33 eventos promedio por usuario)
🔎 Detección de días con actividad anómala mediante el percentil 5
✂️ Exclusión del 25 de julio de 2019 (actividad atípica, <0,004% de los eventos) para trabajar con un periodo confiable a partir del 26 de julio

---

### 4️⃣ Construcción del embudo de conversión
Se definió el embudo con las 4 etapas clave del recorrido de compra:

```
MainScreenAppear → OffersScreenAppear → CartScreenAppear → PaymentScreenSuccessful
```

Para cada etapa se calculó la cantidad de usuarios únicos, la retención respecto a la etapa anterior y la conversión acumulada desde el inicio del embudo.

---

### 5️⃣ Prueba de hipótesis A/A/B
Se aplicó una prueba de proporciones (z-test) para comparar el comportamiento entre grupos de experimento:

```python
from statsmodels.stats.proportion import proportions_ztest
```

- **Test A/A** (grupo 246 vs. grupo 247): valida que la partición de usuarios fue aleatoria y correcta
- **Test A/B** (grupos de control combinados vs. grupo 248, con nueva tipografía): mide si el cambio de diseño impacta la conversión

---

## 📈 Hallazgos principales

### 🔻 Embudo de conversión
La mayor pérdida de usuarios ocurre en la transición entre la página principal y la sección de ofertas:

| Etapa | Usuarios | Retención | Conversión acumulada |
|---|---|---|---|
| MainScreenAppear | 7.439 | 100% | 100% |
| OffersScreenAppear | 4.613 | 62,01% | 62,01% |
| CartScreenAppear | 3.749 | 81,27% | 50,40% |
| PaymentScreenSuccessful | 3.547 | 94,61% | 47,68% |

**Conversión total del embudo: 47,68%**, con la mayor caída (≈38%) al pasar de la pantalla principal a la de ofertas.

---

### 🧪 Test A/A (validación del experimento)
Ningún evento mostró diferencias estadísticamente significativas entre los grupos de control 246 y 247 (todos los p-valores > 0,05). Esto confirma que la asignación de usuarios a los grupos fue correcta y aleatoria, validando la fiabilidad del experimento.

---

### 🧪 Test A/B (nueva tipografía)
Al comparar el grupo experimental (248, nueva tipografía) contra los grupos de control combinados, tampoco se encontraron diferencias significativas en ninguna etapa del embudo. El evento más relevante para el negocio, *PaymentScreenSuccessful*, obtuvo un p-valor de 0,658, el más alto de todos.

---

## 📊 Conclusiones

### ✅ El mayor punto de fricción está al inicio del embudo
La transición entre la pantalla principal y la sección de ofertas concentra la mayor pérdida de usuarios, por delante de las etapas de carrito y pago.

---

### ✅ El experimento fue correctamente diseñado
La prueba A/A no mostró diferencias entre los grupos de control, lo que respalda la validez de la metodología aplicada en el test A/B.

---

### ✅ El cambio de tipografía no afectó la conversión
Ni en la conversión final ni en ninguna etapa intermedia del embudo se observó un efecto estadísticamente significativo atribuible al cambio de fuente.

---

### 🚀 Conclusión final
Los recursos de mejora deberían enfocarse en la transición entre la pantalla principal y la sección de ofertas, ya que es ahí donde se concentra la mayor oportunidad de aumentar la conversión. El cambio de tipografía, si bien no perjudicó la experiencia, tampoco demostró ser una palanca efectiva para mejorar los resultados del negocio.

---

## 🛠 Tecnologías utilizadas

| Herramienta | Uso |
|---|---|
| Python | Análisis |
| Pandas | Manipulación de datos |
| NumPy | Procesamiento numérico |
| Matplotlib | Visualización |
| SciPy | Estadística |
| Statsmodels | Pruebas de hipótesis (proportions_ztest) |
| Jupyter Notebook | Desarrollo |

---

## 📷 Vista del proyecto

<div align="center">

### 📅 Eventos por fecha

<img src="./images3/Eventos_por_fecha.png" width="800">

</div>

---

## 👨‍💻 Autor

**Carlos Guerrero**
Administrador de Negocios Internacionales → Data Analyst
📊 Python | SQL | Visualización | Estadística | Storytelling con datos

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Carlos_Guerrero-0077B5?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/carlosguerrero9923)
[![GitHub](https://img.shields.io/badge/GitHub-carlosguerrero9923-181717?style=flat-square&logo=github)](https://github.com/carlosguerrero9923)
[![Email](https://img.shields.io/badge/Email-carlosguerrero9923@gmail.com-D14836?style=flat-square&logo=gmail)](mailto:carlosguerrero9923@gmail.com)
