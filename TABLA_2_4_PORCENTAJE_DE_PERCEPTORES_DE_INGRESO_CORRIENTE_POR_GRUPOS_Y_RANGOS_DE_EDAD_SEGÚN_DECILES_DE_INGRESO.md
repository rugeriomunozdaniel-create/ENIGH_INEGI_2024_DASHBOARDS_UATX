### 📊 INEGI. Encuesta Nacional de Ingresos y Gastos de los Hogares. ENIGH 2024.
PORCENTAJE DE PERCEPTORES DE INGRESO CORRIENTE POR GRUPOS Y RANGOS DE EDAD SEGÚN DECILES DE INGRESO

* **Authors:** JOE TEPATZI GONZALEZ
* **Processed Data Source:** 🔗 [View Processed Google Sheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vQS8awsIMvnYAWxjbZzSLGnhqRFAnOSrKrVf4zNBSKFFCKN88tioecXene_lfzIT5gQ6pBP0yezqizv/pubhtml)
* **Interactive Dashboard:** 📊 [View Looker Studio Report](https://datastudio.google.com/u/0/reporting/225fe718-5b33-453f-a2d7-d372f54beb4a/page/bjBBG)

#### 🛠️ Step-by-Step Data Pipeline & Analytical Process

1. **INEGI Source Table Selection:**
   * Downloaded raw data table: ![PORCENTAJE DE PERCEPTORES DE INGRESO CORRIENTE POR GRUPOS Y RANGOS DE EDAD SEGÚN DECILES DE INGRESO](docs/screenshots/Perceptores_ingreso_corriente_deciles_original.JTG.png)

2. **Variable Identification (Dimensions vs. Metrics):**
   * **`Decil de Ingreso` (*Cualitativa / Dimensión*):** Clasificación ordinal de los hogares o perceptores en deciles de ingreso (del 1 al 10).
   * **`Rango de Edad` (*Cualitativa / Dimensión*):** Grupos etarios que segmentan a los perceptores de ingreso corriente (7 rangos de edad).
   * **`Grupo de Género` (*Cualitativa / Dimensión*):** Categorías de clasificación por género/perceptores (*Perceptoras*, *Combinados*, *Perceptores*).
   * **`Porcentaje (%)` (*Cuantitativa / Métrica*):** Valor porcentual numérico que representa la proporción de perceptores de ingreso corriente para cada combinación de categorías.

3. **Tidy Data Transformation:**
   * Transformed the original matrix table into a normalized flat structure (*Tidy Data*) in Google Sheets, removing multi-row header overlays and total/subtotal rows to prevent double counting, keeping text dimensions in text format and numerical metrics in numeric format.

   ##### Normalized Dataset Preview:
   ![Tidy Data Screenshot](docs/screenshots/Perceptores_ingreso_corriente_deciles_tidy.JTG.png)

4. **BI Connection:**
   * Connected the normalized Google Sheet (`Ejemplo datos ordenados`) to Looker Studio as a live data source, verifying that dimensions (`Decil de Ingreso`, `Rango de Edad`, `Grupo de Género`) were set as text and `Porcentaje (%)` as a numeric metric.

5. **Dashboard Design & Interactive Visuals:**
   * **Tarjetas de indicadores (KPIs superiores):** Muestran el conteo de categorías de `Rango de Edad`, `Grupo de Género` y `Decil de Ingreso`, junto con `Porcentaje (%)`, para verificar rápidamente la cobertura de los datos y un valor de referencia.
   * **Gráfico de columnas agrupadas:** Compara la distribución de categorías entre `Rango de Edad`, `Decil de Ingreso` y `Grupo de Género` a lo largo de los valores porcentuales para detectar patrones y contrastes entre grupos.
   * **Gráfico circular / de sectores:** Muestra la proporción relativa entre los segmentos de `Grupo de Género` para visualizar de forma directa el peso de cada categoría.
   * **Controles / filtros desplegables:** Permiten filtrar dinámicamente por `Decil de Ingreso`, `Rango de Edad` y `Grupo de Género` para explorar segmentos específicos del tabulado.

   ##### Final Dashboard Preview:
   ![Dashboard Screenshot](docs/screenshots/Perceptores_ingreso_corriente_deciles_dashboard.JTG.png)
