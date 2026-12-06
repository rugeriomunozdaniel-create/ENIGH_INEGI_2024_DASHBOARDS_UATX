### 📊 INEGI. Encuesta Nacional de Ingresos y Gastos de los Hogares. ENIGH 2024. Tabulados con enfoque de género. 2025.
Cuadro 2.3 - TASA DE PARTICIPACIÓN DE LAS MUJERES EN EL INGRESO CORRIENTE POR SITUACIÓN CONYUGAL Y NÚMERO DE HIJOS SEGÚN NIVEL DE ESCOLARIDAD

- **Authors:** Eder Javier Domínguez Morales / Servio Edoardo Lima Fragoso
- **Processed Data Source:** 🔗 [View Processed Google Sheet](https://docs.google.com/spreadsheets/d/1YWYgdPQu1Z_CawbArGoZrDRbvD-gco4XPQmoen5JxJQ/edit?usp=sharing)
- **Interactive Dashboard:** 📊 [View Looker Studio Report](https://datastudio.google.com/s/rD4yJrhHQqg)

#### 🛠️ Step-by-Step Data Pipeline & Analytical Process

1. **INEGI Source Table Selection:**
   * Downloaded raw data table from ENIGH 2024 Gender Tabulations:
   ![Cuadro 2.3 Original Table](docs/screenshots/Cuadro_2_3_Eder_Dominguez_original_table.png)

2. **Variable Identification (Dimensions vs. Metrics):**
   * **`Situacion conyugal` (*Marital Status* - Qualitative Dimension):**
     *Demographic classification grouping women aged 12 and older into separated/divorced/widowed, single, and married/cohabiting.*
   * **`Numero de hijos` (*Number of Children* - Qualitative Dimension):**
     *Categorical classification by surviving children: no children, one child, two to three children, and four or more children.*
   * **`Nivel escolar` (*Educational Level* - Qualitative Dimension):**
     *Educational attainment brackets: incomplete primary, complete primary, complete secondary, and upper secondary/higher education.*
   * **`Tasa de participacion` (*Participation Rate* - Quantitative Metric):**
     *Percentage of women receiving current income relative to the total female population sharing the same demographic characteristics.*

3. **Tidy Data Transformation:**
   * Reshaped and unpivoted the original cross-tabulated matrix into a normalized flat structure (*Tidy Data*) of 48 observations in Google Sheets, removing header overlays and total/subtotal rows to prevent double-counting.

   ##### Normalized Dataset Preview:
   ![Tidy Data Screenshot](docs/screenshots/Cuadro_2_3_Eder_Dominguez_tidy_format_table.png)

4. **BI Connection:**
   * Connected the `Datos ordenados` tab from Google Sheets directly to Looker Studio as a live data source, configuring `Tasa de participacion` aggregation to **Average (Promedio)** to preserve exact rate congruence with INEGI.

5. **Dashboard Design & Interactive Visuals:**
   * Built an interactive dashboard featuring breakdown bar/column charts for each dimension, a full pivot table replicating the INEGI matrix, descriptive analytical notes per visual, and dynamic dropdown filters without record counts.

   ##### Final Dashboard Preview:
   ![Dashboard Screenshot](docs/screenshots/Cuadro_2_3_Eder_Dominguez_dashboard.png)
