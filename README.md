# Segunda Competencia - DM EyF

## Objetivo
Predecir los clientes con mayor probabilidad de abandono (`BAJA+2`) en agosto (`202108`) sobre un padrón de `164.647` clientes, maximizando la ganancia económica esperada (`+$1.072.500` por acierto vs. `-$27.500` por falso positivo).

---

## Estrategia Experimental y Evolución de Familias

### 1. Selección de Familias en Validación (`202106`)

Partiendo de los hallazgos de *Experimentos Colaborativos* (poda de meses anómalos de pandemia `202001–202101` y bordes iniciales `201901–201902`), se evaluaron 3 familias en etapa de validación (`202106`) con `wf-rare` (`10` semillas primigenias × `10` semillas finales) y se incorporó una cuarta familia de alta diversidad basada en `wf-epic` (`4` semillas primigenias × `128` semillas finales) directamente en producción sobre agosto (`202108`):

| Familia | Arquitectura y Datos | Variables (`Cols`) | Mediana Individual | Referencia (`202106`) | Decisión y Peso Final (`202108`) |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Fam 1** | `wf-rare` (`bynode = 1.0`) + Meses limpios + Lags `1–2` + Deltas `1–2` + **`AVG-hist`** | `915` | `499,81 M` | Super-Ensamble: **`513,29 M`** (`100` mod) | **Seleccionada (`25%` en `202108`)** |
| **Fam 2** | `wf-rare` (`bynode = 1.0`) + Dataset completo (con `2020`) + Lags `1, 2, 12` + `AVG-hist` | `1.219` | `485,31 M` | Super-Ensamble: `491,97 M` (`50` mod) | **Descartada** *(Wilcoxon `p = 0,012`)* |
| **Fam 3** | `wf-rare` (`bynode = 1.0`) + Meses limpios + Lags `1–3` + Deltas `1–3` + **`AVG-hist`** | `1.219` | `501,77 M` | Super-Ensamble: **`512,45 M`** (`100` mod) | **Seleccionada (`25%` en `202108`)** *(estabiliza corte temprano)* |
| **Fam 4** | `wf-epic` (`bynode = 0.20`, BO `log2`) + Meses limpios + Lags `1–2` + **`AVG-hist`** − 3 vars *drifting* (`internet`, `tmobile_app`, `cmobile_app_trx`) | `896` | **`507,45 M`** *(Val BO)* | Validación BO (`32` sem): **`507,45 M`** *(Máx `515,02 M`)* | **Seleccionada (`50%` en `202108`, `512` mod)** |

---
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

* **`01_Validacion_junio/`** *(Etapa 1: Selección de familias sobre `202106`)*
  * `wf_rare_fam1.ipynb` + `config_fam1.yaml`: Evaluación de **Fam 1** (`13m` limpios + Lags `1–2` + `AVG-hist`, `100` modelos).
  * `wf_rare_fam2.ipynb` + `config_fam2.yaml`: Evaluación de **Fam 2** (Dataset completo + `Lag 12` + `AVG-hist`, `50` modelos — descartada).
  * `wf_rare_fam3_lag3.ipynb`: Evaluación de **Fam 3** (`13m` limpios + Lags `1–3` + `AVG-hist`, `100` modelos).
  * `readme.md`: Resumen comparativo de los experimentos de validación.

* **`02_Produccion_agosto/`** *(Etapa 2: Entrenamiento final y predicción sobre `202108`)*
  * `wf_rare_fam1_agosto.ipynb` + `config_fam1_agosto.yaml`: Entrenamiento final de **Fam 1** (`15m` limpios, `100` modelos en `202108`).
  * `wf_rare_fam3_agosto.ipynb`: Entrenamiento final de **Fam 3** (`15m` limpios + `Lag 3`, `100` modelos en `202108`).
  * `wf_epic_fam4.ipynb` + `config_epic_agosto.yaml`: Entrenamiento final de **Fam 4 EPIC** (`15m` limpios + `AVG-hist` sin `internet`, `tmobile_app`, `cmobile_app_trx`, `512` modelos en `202108`).
  * `consolidacion_y_entrega_202108.ipynb`: Ensamble Tri-Familia ponderado (`712` modelos), auditoría de perfiles y exportación de `espinozaherrera.csv` (`11.200` envíos).

* **`resultados/`** 
  * Gráficos de auditoría (`Top 20` importancia de variables, calibración interna y correlación entre familias en `202108`).
 

## Instrucciones de Reproducción (Orden de Ejecución)

1. **Precondición:** Contar con el dataset `competencia_02.csv.gz` en el directorio configurado en los archivos `.yaml` (`directorios$datasets`).
2. **Paso 1 — Entrenar Fam 1 (`100` modelos):** Ejecutar `02_Produccion_Agosto/wf_rare_fam1_agosto.ipynb` (utiliza `config_fam1_agosto.yaml`). Genera las carpetas `fam1_agosto_15m_avghist_rep01` a `rep10`.
3. **Paso 2 — Entrenar Fam 3 (`100` modelos):** Ejecutar `02_Produccion_Agosto/wf_rare_fam3_agosto.ipynb` (utiliza `config_fam1_agosto.yaml`). Genera las carpetas `fam3_agosto_15m_avghist_lag3_rep01` a `rep10`.
4. **Paso 3 — Entrenar Fam 4 EPIC (`512` modelos):** Ejecutar `02_Produccion_Agosto/wf_epic_fam4.ipynb` (utiliza `config_epic_agosto.yaml`). Genera las carpetas `fam4_epic_agosto_rep01` a `rep04`.
5. **Paso 4 — Consolidación y Exportación Final:** Ejecutar `02_Produccion_Agosto/consolidacion_y_entrega_202108.R`. Lee las 24 carpetas generadas, calcula el Super-Ensamble Tri-Familia ponderado (`712` modelos) y exporta `entrega_final_202108/espinozaherrera.csv` (`11.200` clientes).
