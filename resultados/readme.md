# Resultados y Auditoría Visual

Esta carpeta contiene la evidencia gráfica y tabular tanto de la **producción final en agosto (`202108`)** como de los **experimentos previos de validación (`202106`)**:

## 1. Carpeta Raíz (`resultados/` — Producción Final Tri-Familia `712` Modelos en `202108`)
* `G1_Rare_vs_EPIC_Agosto_712mod.png`: Dispersión de probabilidades entre el bloque `Rare` (`200` modelos) y `Fam 4 EPIC` (`512` modelos) en el Top `20.000` de agosto, evidenciando calibración simétrica y diversidad útil.
* `G2_Perfiles_TriFamilia_712mod.png`: Curvas de probabilidad ordenada en el Top `18.000` para las tres familias (`Fam 1`, `Fam 3`, `Fam 4 EPIC`) y el Super-Ensamble Tri-Familia ponderado (`25% / 25% / 50%`).
* `G1_Top20_Importancia_Variables_EPIC.png` y `Top_Feature_Importance_EPIC_512mod.csv`: Ranking de las 20 variables con mayor ganancia relativa promedio en los `512` modelos de `Fam 4 EPIC` (destacando el ingreso de `ctarjeta_visa_avg_hist` y `Visa_status_avg_hist` al Top 15).
* `G2_Calibracion_Interna_EPIC_512mod.png` y `Resumen_4_Primigenias_EPIC_202108.csv`: Consistencia interna entre las 4 semillas primigenias de `EPIC` (`95,5%` de respaldo mayoritario en el Top `11.200`).

## 2. Subcarpeta `resultados/experimentos/` (Validación y Selección de Familias)
* **Comparativa `Fam 1` vs. `Fam 2` (`202106`):** `G1_Boxplot_y_SuperEnsambles.png`, `G2_Curvas_Suavizadas_Zoom.png`, `G3_Cortes_Fijos_Honestos.png` y `Tabla_SuperEnsambles_y_CortesFijos.csv` (respaldan el descarte estadístico de `Fam 2` por conservar pandemia y `Lag 12`).
* **Comparativa `Fam 1` vs. `Fam 3` (`202106`):** `G1_Boxplot_Fam1_vs_Fam3.png`, `G2_Curvas_Zoom_Fam1_vs_Fam3.png` y `Tabla_SuperEnsambles_Fam1_vs_Fam3.csv` (evalúan el aporte de `Lag 3` y el adelanto del corte óptimo).
* **Auditoría Híbrida `Rare` (`202108`):** `G1_Concordancia_Fam1_vs_Fam3_Agosto.png` y `G3_Validacion_202106_Corridas_Agosto.png`.

