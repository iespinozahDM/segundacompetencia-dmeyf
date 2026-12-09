# Segunda Competencia - DM EyF

## Objetivo
Predecir los clientes con mayor probabilidad de abandono (`BAJA+2`) en agosto (`202108`) sobre un padrón de `164.647` clientes, maximizando la ganancia económica esperada (`+$1.072.500` por acierto vs. `-$27.500` por falso positivo).

---

## Estrategia Experimental y Evolución de Familias

### 1. Selección de Familias en Validación (`202106`)
Partiendo de los hallazgos de *Experimentos Colaborativos* (poda de meses anómalos de pandemia `202001–202101` y bordes iniciales `201901–201902`), se evaluaron distintas familias de modelos sobre el workflow base (`wf-rare`), utilizando **10 semillas primigenias independientes**, **`ksemillerio = 10` en Optimización Bayesiana** (`kmaldicion = 3`) y **`10` semillas finales en producción** (`100` modelos por familia):

| Familia | Arquitectura y Datos | Variables (`Cols`) | Mediana Individual | Super-Ensamble (`202106`) | Decisión |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Fam 1** | `wf-rare` + Meses limpios + Lags `1–2` + Deltas `1–2` + **`AVG-hist`** | `915` | `499,81 M` | **`513,29 M`** (`100` mod) | **Seleccionada** |
| **Fam 2** | `wf-rare` + Dataset completo (con `2020`) + Lags `1, 2, 12` + `AVG-hist` | `1.219` | `485,31 M` | `491,97 M` (`50` mod) | **Descartada** *(Wilcoxon `p = 0,012`)* |
| **Fam 3** | `wf-rare` + Meses limpios + Lags `1–3` + Deltas `1–3` + **`AVG-hist`** | `1.219` | **`501,77 M`** | **`512,45 M`** (`100` mod) | **Seleccionada** *(estabiliza corte temprano)* |

---

### 2. Modelos de Producción en Agosto (`202108`) y Ensamble Tri-Familia (`712` Modelos)
Para la predicción final sobre `202108`, se entrenaron las familias seleccionadas incorporando los meses recientes (`202105` y `202106`, completando **15 meses limpios**: `201903–201912` + `202102–202106`) y se sumó una tercera familia de alta diversidad basada en `wf-epic`:

* **Fam 1 (`Rare Limpio`, `100` modelos):** `10` semillas primigenias × `10` semillas finales (`ksemillerio = 10` en BO). Validación `202106`: mediana `499,26 M`.
* **Fam 3 (`Rare Limpio + Lag 3`, `100` modelos):** `10` semillas primigenias × `10` semillas finales (`ksemillerio = 10` en BO). Validación `202106`: mediana `500,47 M`.
* **Fam 4 (`EPIC Limpio sin Drifting`, `512` modelos):** `4` semillas primigenias × **`128` semillas finales** (`ksemillerio = 32` en BO con `kmaldicion = 3`, `feature_fraction_bynode = 0.20` y búsqueda logarítmica `log2` en `min_sum_hessian_in_leaf`), eliminando previamente las 3 variables con *data drifting* severo (`internet`, `tmobile_app`, `cmobile_app_trx`, quedando `896` columnas). Validación `202106`: mediana **`507,45 M`** (máximo **`515,02 M`**).

#### Combinación Final y Corte de Envío (`EspinozaHerrera.csv`)
* **Ponderación del Super-Ensamble (`712` modelos):** `25% Fam 1 + 25% Fam 3 + 50% Fam 4 EPIC` (equilibrando `50%` arquitectura `Rare` y `50%` arquitectura `EPIC`).
* **Corte seleccionado:** **`11.200` envíos**, respaldado por una coincidencia unánime (`3/3` familias) del **`91,1%`** y un consenso mayoritario (`>= 2/3` familias) del **`99,6%`**.

---

## Estructura del Repositorio
* `01_fam1_rare_agosto.ipynb` (o `.R`) + `config_fam1_agosto.yaml`: Entrenamiento de `Fam 1` (`100` modelos en `202108`).
* `02_fam3_rare_lag3_agosto.ipynb` (o `.R`): Entrenamiento de `Fam 3` con `Lag 3` (`100` modelos en `202108`).
* `03_fam4_epic_agosto.ipynb` (o `.R`) + `config_epic_agosto.yaml`: Entrenamiento de `Fam 4 EPIC` sin variables de *drifting* (`512` modelos en `202108`).
* `04_consolidacion_y_entrega_202108.ipynb` (o `.R`): Consolidación del Super-Ensamble de `712` modelos, auditoría de perfiles y exportación de `espinozaherrera.csv`.
* `resultados/`: Gráficos de auditoría, correlación entre familias e importancia de variables (`Top 20`).
