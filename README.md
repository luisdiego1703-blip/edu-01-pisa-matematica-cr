![Rendimiento matemático: PISA 2022](docs/banner.svg)

![R](https://img.shields.io/badge/R-4.x-5A3E2B?style=flat-square&logo=r&logoColor=white)
![Técnica](https://img.shields.io/badge/técnica-regresión_lineal_múltiple-80430C?style=flat-square)
![Técnica](https://img.shields.io/badge/técnica-selección_de_variables-80430C?style=flat-square)
![Estado](https://img.shields.io/badge/estado-terminado-0F663A?style=flat-square)
![Año](https://img.shields.io/badge/año-2025-24689B?style=flat-square)
![UCR](https://img.shields.io/badge/UCR-NP--1601-6E625A?style=flat-square)

> **¿Qué factores socioemocionales, disciplinarios y estructurales explican el rendimiento en matemáticas de los estudiantes costarricenses en PISA 2022?**

---

## ☕ Descripción
Proyecto del curso **NP-1601 Métodos, Regresión y Diseño de Experimentos** (Universidad de Costa Rica). Con los datos públicos de PISA 2022 para Costa Rica, **6 113 estudiantes**, se estima un modelo de regresión lineal múltiple para cuantificar el efecto de la ansiedad matemática, el clima disciplinario, el acoso escolar, el sexo y el tipo de institución sobre el puntaje en matemáticas.

El rendimiento matemático no depende solo de habilidades cognitivas: factores **modificables** como la ansiedad, el clima de aula y la prevención del acoso tienen efectos medibles, lo que aporta evidencia para intervenciones educativas basadas en datos.

## 🎯 Objetivo
Identificar y cuantificar los factores asociados al rendimiento matemático de los estudiantes costarricenses mediante regresión lineal múltiple con diagnóstico completo de supuestos.

## 🗂️ Datos
| Aspecto | Detalle |
|---|---|
| Fuente | PISA 2022, OCDE (datos públicos y anonimizados) |
| País | Costa Rica |
| Muestra | 6 113 estudiantes |
| Archivo | `data/pisa_2022_costarica.csv` |

| Variable | Descripción | Tipo |
|---|---|---|
| `mat` | Puntaje en matemáticas (μ = 500, σ = 100) | Continua |
| `pro_an` | Ansiedad matemática (promedio de 6 ítems) | Continua |
| `pro_cd` | Clima disciplinario (promedio de 6 ítems) | Continua |
| `pro_bu` | Acoso escolar recibido (promedio de 6 ítems) | Continua |
| `sex` | Sexo del estudiante | Categórica |
| `pub` | Tipo de institución (privada/pública) | Categórica |

## 🧪 Metodología
1. Análisis exploratorio: descriptivos, distribuciones, relaciones bivariadas y correlaciones.
2. Regresión lineal múltiple con selección hacia adelante, hacia atrás y por pasos (criterio AIC); los tres métodos convergen en el mismo modelo.
3. Validación de supuestos: normalidad (Q-Q, Shapiro-Wilk, Kolmogorov-Smirnov), homocedasticidad (Breusch-Pagan), independencia (Durbin-Watson), linealidad (regresión parcial) y multicolinealidad (VIF < 5).

**Paquetes:** `tidyverse`, `lmtest`, `car`, `MASS`, `corrplot`, `performance`, `broom`.

## 📈 Resultados principales
**R² = 0,21 · p < 2,2 × 10⁻¹⁶ · AIC ≈ 40 403**

| Predictor | β | Valor p | Interpretación |
|---|---:|---:|---|
| Ansiedad matemática | −14,84 | < 0,001 | Mayor ansiedad → 14,8 puntos menos |
| Clima disciplinario | +3,29 | 0,002 | Mejor clima → 3,3 puntos más |
| Acoso escolar | −3,57 | 0,041 | Más acoso → 3,6 puntos menos |
| Sexo (femenino) | −10,05 | < 0,001 | Brecha de 10 puntos |
| Institución pública | −73,78 | < 0,001 | Brecha de 74 puntos frente al sector privado |

- La **ansiedad matemática** es el predictor socioemocional más fuerte.
- La **brecha institucional** de 74 puntos señala una inequidad estructural importante.
- Se detectó una ligera heterocedasticidad (Breusch-Pagan, p < 0,001), común en muestras educativas grandes; los demás supuestos se cumplen razonablemente.

<p align="center"><img src="outputs/figures/figura9.png" width="80%" alt="Coeficientes del modelo final con intervalos de confianza al 95 por ciento"></p>

## ▶️ Cómo ejecutarlo
```bash
git clone https://github.com/luisdiego1703-blip/edu-01-pisa-matematica-cr.git
```
```r
install.packages(c("tidyverse", "corrplot", "lmtest", "car", "MASS",
                   "performance", "broom", "knitr", "RColorBrewer"))
```
Abra `code/analisis_regresion.Rmd` en RStudio y presione **Knit**. El encabezado del Rmd usa una hoja de estilo `styles.css`; si no la tiene, elimine esa línea del encabezado para compilar con el estilo por defecto.

## 📁 Estructura
```
edu-01-pisa-matematica-cr/
├── code/analisis_regresion.Rmd   # análisis completo
├── data/                         # datos y su documentación
├── outputs/figures/              # 12 figuras del análisis
├── reports/reporte_final.pdf     # informe final
├── docs/                         # banner del repositorio
└── requirements.txt              # paquetes de R utilizados
```

## 🔭 Trabajo futuro
Modelos multinivel (estudiante, escuela), métodos robustos a la heterocedasticidad y variables socioeconómicas más detalladas.

## 👥 Autor
**Luis Diego Chavarría Brenes**: NP-1601 Métodos, Regresión y Diseño de Experimentos · Universidad de Costa Rica · 2025.

## 📄 Licencia
Código bajo licencia [MIT](LICENSE). Los datos de PISA conservan las condiciones de uso de la OCDE.

---
<sub>☕ Parte del portafolio de <a href="https://github.com/luisdiego1703-blip">Luis Diego Chavarría Brenes</a> · Estadística, ciencia de datos y riesgo de crédito.</sub>
