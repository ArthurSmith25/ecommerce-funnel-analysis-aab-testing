# 🥗 FoodFlow: Análisis de Funnel y Validación Estadística A/A/B

**Proyecto ID:** 11

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Library-Pandas-orange.svg)](https://pandas.pydata.org/)
[![Stats](https://img.shields.io/badge/Stats-SciPy-green.svg)](https://scipy.org/)

## 📝 Descripción del Proyecto

FoodFlow es una startup de productos alimenticios que busca optimizar su conversión mediante el diseño basado en datos. Este proyecto audita el comportamiento del usuario a través de su funnel de ventas y evalúa el impacto de un cambio en la tipografía de la aplicación mediante un experimento **A/A/B**.

El desafío principal consistió en determinar si el cambio visual era seguro para la conversión de negocio, aplicando un rigor estadístico avanzado para evitar decisiones basadas en ruidos o sesgos de muestreo.

## 🚀 Hallazgos Clave e Impacto

- **Cuello de Botella Identificado:** Se detectó una pérdida del **40% de los usuarios** en la transición entre la pantalla principal y el catálogo de ofertas.
- **Veredicto Experimental:** El cambio de fuentes resultó ser **estadísticamente neutral**, sin impacto significativo en el éxito de pago.
- **Integridad de Datos:** Tras aplicar la **Corrección de Bonferroni ($\alpha=0.0025$)**, se identificó una inestabilidad sistémica en los grupos de control, recomendando la invalidación técnica del test para proteger la fiabilidad de futuras pruebas.

## 🗺️ Roadmap Analítico

1. **Auditoría de Integridad:** Limpieza y normalización de logs de eventos.
2. **Análisis de Funnel:** Cálculo de tasas de retención y conversión por hitos.
3. **Validación A/A:** Evaluación de la homogeneidad de los grupos de control.
4. **Experimento A/B:** Test de hipótesis con ajuste de comparaciones múltiples (Bonferroni).
5. **Visualización de Significancia:** Generación de Heatmaps de p-values para toma de decisiones ejecutivas.

## 🛠️ Stack Tecnológico

- **Análisis:** `Pandas`, `NumPy`.
- **Estadística:** `SciPy` (Z-Test, Mann-Whitney U, Bonferroni).
- **Visualización:** `Plotly` (Funnel dinámico), `Seaborn` & `Matplotlib` (Heatmaps).

## 📊 Conclusión Estratégica

Aunque la modificación visual no mostró perjuicios directos, el proyecto concluye con una **invalidación por sesgo de muestreo**. Se recomendó al equipo de ingeniería auditar el motor de _split-testing_ antes de proceder con nuevas implementaciones estéticas.
