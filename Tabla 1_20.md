### 📊 INEGI. Encuesta Nacional de Ingresos y Gastos de los Hogares. ENIGH 2024. Tabulados por entidad federativa. 2025.
Cuadro 1.20 - [viviendas por entidad federativa, según combustible mas utilizado para cocinar]
* **Authors:** [Salma Belén Varela]
* **Processed Data Source:** 🔗 [View Processed Google Sheet](https://docs.google.com/spreadsheets/d/1qT9aM0zmtP6Pgi-ZWQ8136nf4UnS2PNJglZfow5uYwA/edit?usp=sharing)
* **Interactive Dashboard:** 📊 [View Looker Studio Report](https://datastudio.google.com/reporting/22db045f-1c79-4f24-89a0-49a9ea065955)

#### 🛠️ Step-by-Step Data Pipeline & Analytical Process

1. **INEGI Source Table Selection:**
   * Downloaded raw data table: ![Tabla original](docs/screenshots/Cuadro_1_20_original_table.png)

2. **Variable Identification (Dimensions vs. Metrics):**
   * **`[Variable 1]`:** *[Descripción]*
   * **`[Variable 2]`:** *[Descripción]*
   * **`[Variable 3]`:** *[Descripción]*

3. **Tidy Data Transformation:**
   * Reshaped and unpivoted the original matrix table into a normalized flat structure (*Tidy Data*) in Google Sheets, removing header overlays and total/subtotal rows to avoid double-counting.
   
   ##### Normalized Dataset Preview:
   ![Tidy Data Screenshot](docs/screenshots/Cuadro_1_20_tidy_format_table.png)

4. **BI Connection:**
   * Connected the processed Google Sheet directly to Looker Studio as a live data source, validating metric aggregation settings.

5. **Dashboard Design & Interactive Visuals:**
   * Built an interactive dashboard featuring key metrics (KPI scorecards), breakdown charts, and dynamic slicers/filters.

   ##### Final Dashboard Preview:
   ![Dashboard Screenshot](docs/screenshots/Cuadro_1_20_dashboard.png)
