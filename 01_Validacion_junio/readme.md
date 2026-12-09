# Etapa 1 — Validación de Familias en Junio (`202106`)

## Objetivo
Evaluar sobre un mes con etiquetas reales (`202106`) qué combinación de meses históricos e ingeniería de atributos maximiza la ganancia antes de entrenar los modelos definitivos de agosto (`202108`).

## Configuración Experimental (`wf-rare`)
* **Entrenamiento y Validación:** Entrenamiento con el 100% de los meses históricos seleccionados hasta `202104` (`undersampling = 0.10` en `CONTINUA`), dejando `202105` como *gap* y evaluando sobre `202106`.
* **Robustez:** `10` semillas primigenias independientes × `10` semillas finales (`100` modelos por familia) y `ksemillerio = 10` dentro de la Optimización Bayesiana (`kmaldicion = 3`).

## Resultados Obtenidos (`202106`)

| Notebook | Familia / Configuración | Columnas | Super-Ensamble (`202106`) | Decisión |
| :--- | :--- | :---: | :---: | :--- |
| `wf-rare_fam1.ipynb` | **Fam 1:** `13m` limpios (`201903–12` + `202102–04`) + Lags `1–2` + Deltas `1–2` + **`AVG-hist`** | `915` | **`513,29 M`** (`100` mod) | **Seleccionada** |
| `wf-rare_fam2.ipynb` | **Fam 2:** Dataset completo (con `2020`) + Lags `1, 2, 12` + `AVG-hist` | `1.219` | `491,97 M` (`50` mod) | **Descartada** *(Wilcoxon `p = 0,012`)* |
| `wf-rare_fam3_lag3.ipynb` | **Fam 3:** `13m` limpios + Lags `1–3` + Deltas `1–3` + **`AVG-hist`** | `1.219` | **`512,45 M`** (`100` mod) | **Seleccionada** *(estabiliza corte temprano)* |

## Conclusión
Se confirmó estadísticamente que conservar el año de pandemia (`2020`) y `Lag 12` degrada la ganancia (`Fam 2`), mientras que podar los meses anómalos y sumar el promedio histórico acumulado (`AVG-hist`) permite superar los `513 M`.
