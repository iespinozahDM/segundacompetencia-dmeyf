# Etapa 2 — Producción Final y Ensamble en Agosto (`202108`)

## Objetivo
Generar las predicciones definitivas de abandono (`BAJA+2`) sobre los `164.647` clientes vigentes en agosto (`202108`), reentrenando las familias seleccionadas mediante esquema *walk-forward* con los **15 meses históricos limpios** (`201903–201912` + `202102–202106`) y combinándolas en un **Super-Ensamble Jerárquico Tri-Familia de 712 modelos LightGBM**.

---

## Composición del Super-Ensamble (`712` Modelos en `202108`)

| Archivo Principal | Familia / Arquitectura | Configuración de Entrenamiento | Modelos Finales (`202108`) | Validación Interna (`202106`) | Peso en Ensamble |
| :--- | :--- | :--- | :---: | :---: | :---: |
| `wf_rare_fam1_agosto.ipynb` + `config_fam1_agosto.yaml` | **Fam 1 (`Rare Limpio`)** (`bynode = 1.0`) | `15m` limpios + Lags `1–2` + Deltas `1–2` + **`AVG-hist`** (`915` cols) | `100` (`10` primigenias × `10` seeds) | Mediana `499,26 M` | **`25%`** |
| `wf_rare_fam3_agosto.ipynb` *(usa `config_fam1_agosto.yaml`)* | **Fam 3 (`Rare Limpio + Lag 3`)** (`bynode = 1.0`) | `15m` limpios + Lags `1–3` + Deltas `1–3` + **`AVG-hist`** (`1.219` cols) | `100` (`10` primigenias × `10` seeds) | Mediana `500,47 M` | **`25%`** |
| `wf_epic_fam4.ipynb` + `config_epic_agosto.yaml` | **Fam 4 (`EPIC Limpio sin Drifting`)** (`bynode = 0.20`, BO `log2`) | `15m` limpios + Lags `1–2` + **`AVG-hist`** − 3 vars *drifting* (`internet`, `tmobile_app`, `cmobile_app_trx`, `896` cols) | `512` (`4` primigenias × `128` seeds) | Mediana **`507,45 M`** *(Máx `515,02 M`)* | **`50%`** |

---

## Consolidación y Entrega Final (`consolidacion_y_entrega_202108.ipynb`)

1. **Promedio Jerárquico Ponderado (`prob_tri_pond`):**
   * Se consolidó primero la probabilidad media de cada familia por separado (todas calibradas bajo `undersampling = 0.10`) y luego se combinaron mediante **`0.25 * Fam1 + 0.25 * Fam3 + 0.50 * Fam4_EPIC`**, equilibrando exactamente `50%` arquitectura `Rare` y `50%` arquitectura `EPIC`.
2. **Consenso y Diversidad en `202108`:**
   * `Fam 4 EPIC` aportó diversidad real frente a `Rare` (`Spearman r = 0,9821`), manteniendo en el corte operativo de **`11.200` envíos** un acuerdo unánime (`3/3` familias) del **`91,1%`** y un respaldo mayoritario (`>= 2/3` familias) del **`99,6%`**.
3. **Exportación Verificada (`espinozaherrera.csv`):**
   * Archivo final con encabezado `numero_de_cliente` y los **`11.200` clientes** de mayor riesgo en `202108` (`probabilidad >= 0,26057`), auditado contra el padrón crudo de agosto.

## Instrucciones de Reproducción (Orden de Ejecución)

1. **Precondición:** Contar con el dataset `competencia_02.csv.gz` en el directorio configurado en los archivos `.yaml` (`directorios$datasets`).
2. **Paso 1 — Entrenar Fam 1 (`100` modelos):** Ejecutar `02_Produccion_Agosto/wf_rare_fam1_agosto.ipynb` (utiliza `config_fam1_agosto.yaml`). Genera las carpetas `fam1_agosto_15m_avghist_rep01` a `rep10`.
3. **Paso 2 — Entrenar Fam 3 (`100` modelos):** Ejecutar `02_Produccion_Agosto/wf_rare_fam3_agosto.ipynb` (utiliza `config_fam1_agosto.yaml`). Genera las carpetas `fam3_agosto_15m_avghist_lag3_rep01` a `rep10`.
4. **Paso 3 — Entrenar Fam 4 EPIC (`512` modelos):** Ejecutar `02_Produccion_Agosto/wf_epic_fam4.ipynb` (utiliza `config_epic_agosto.yaml`). Genera las carpetas `fam4_epic_agosto_rep01` a `rep04`.
5. **Paso 4 — Consolidación y Exportación Final:** Ejecutar `02_Produccion_Agosto/consolidacion_y_entrega_202108.R`. Lee las 24 carpetas generadas, calcula el Super-Ensamble Tri-Familia ponderado (`712` modelos) y exporta `entrega_final_202108/espinozaherrera.csv` (`11.200` clientes).
