### 📊 INEGI. Encuesta Nacional de Ingresos y Gastos de los Hogares. ENIGH 2024. Tabulados por entidad federativa. 2025.
Cuadro 5.1 - Viviendas con algún problema estructural por entidad federativa según tipo de problema
* **Authors:** [Salma Belén Varela]
* **Processed Data Source:** 🔗 [View Processed Google Sheet](https://docs.google.com/spreadsheets/d/1qT9aM0zmtP6Pgi-ZWQ8136nf4UnS2PNJglZfow5uYwA/edit?usp=sharing)
* **Interactive Dashboard:** 📊 [View Looker Studio Report](https://datastudio.google.com/reporting/c00842c0-3dc0-439a-aa69-a555570e8f88)

#### 🛠️ Step-by-Step Data Pipeline & Analytical Process

1. **INEGI Source Table Selection:**
   * Downloaded raw data table: ![Tabla original](docs/screenshots/Cuadro_5_1_original_table.png)

2. **Variable Identification (Dimensions vs. Metrics):**
   * **`Entidad federativa`:** *Estado donde se ubica la vivienda*
   * **`Tipo de problema estructural`:** *Grietas, pandeo, hundimiento, filtración, etc.*
   * **`Viviendas`:** *Número de viviendas con algún problema estructural*

3. **Tidy Data Transformation:**
   * Reshaped and unpivoted the original matrix table into a normalized flat structure (*Tidy Data*) in Google Sheets, removing header overlays and total/subtotal rows to avoid double-counting.
   
   ##### Normalized Dataset Preview:
   ![Tidy Data Screenshot](docs/screenshots/Cuadro_5_1_tidy_format_table.png)

4. **BI Connection:**
   * Connected the processed Google Sheet directly to Looker Studio as a live data source, validating metric aggregation settings.

5. **Dashboard Design & Interactive Visuals:**
   * Built an interactive dashboard featuring key metrics (KPI scorecards), breakdown charts, and dynamic slicers/filters.

   ##### Final Dashboard Preview:
   ![Dashboard Screenshot](docs/screenshots/Cuadro_5_1_dashboard.png)
