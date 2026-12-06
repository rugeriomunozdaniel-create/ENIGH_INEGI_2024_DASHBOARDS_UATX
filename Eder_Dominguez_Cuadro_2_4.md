### 📊 INEGI. Encuesta Nacional de Ingresos y Gastos de los Hogares. ENIGH 2024. Tabulados con enfoque de género. 2025.
Cuadro 2.4 - PORCENTAJE DE PERCEPTORES DE INGRESO CORRIENTE TRIMESTRAL POR SEXO Y RANGOS DE EDAD SEGÚN DECILES DE INGRESO DEL HOGAR

- **Authors:** Eder Javier Domínguez Morales / Servio Edoardo Lima Fragoso
- **Processed Data Source:** 🔗 [View Processed Google Sheet](https://docs.google.com/spreadsheets/d/1YWYgdPQu1Z_CawbArGoZrDRbvD-gco4XPQmoen5JxJQ/edit?usp=sharing)
- **Interactive Dashboard:** 📊 [View Looker Studio Report](https://datastudio.google.com/s/gyDU8zQ0S_4)

#### 🛠️ Step-by-Step Data Pipeline & Analytical Process

1. **INEGI Source Table Selection:**
   * Downloaded raw data table from ENIGH 2024 Gender Tabulations:
   ![Cuadro 2.4 Original Table](docs/screenshots/Cuadro_2_4_Eder_Dominguez_original_table.png)

2. **Variable Identification (Dimensions vs. Metrics):**
   * **`Sexo` (*Sex* - Qualitative Dimension):**
     *Demographic classification dividing income recipients aged 14 and older into Perceptores (men) and Perceptoras (women).*
   * **`Rango de edad` (*Age Group* - Qualitative Dimension):**
     *Age brackets dividing the population into 14-19, 20-29, 30-39, 40-49, 50-64, and 65 years and older.*
   * **`Decil de ingreso` (*Household Income Decile* - Qualitative Dimension):**
     *Socioeconomic classification ordering households from Decile I (lowest income) to Decile X (highest income).*
   * **`Porcentaje de perceptores` (*Percentage of Income Recipients* - Quantitative Metric):**
     *Percentage of individuals receiving quarterly current income relative to the total household members sharing the same demographic characteristics.*

3. **Tidy Data Transformation:**
   * Reshaped and unpivoted the original cross-tabulated matrix into a normalized flat structure (*Tidy Data*) of 120 observations in Google Sheets, removing header overlays and total/subtotal rows to prevent double-counting.

   ##### Normalized Dataset Preview:
   ![Tidy Data Screenshot](docs/screenshots/Cuadro_2_4_Eder_Dominguez_tidy_format_table.png)

4. **BI Connection:**
   * Connected the `Datos ordenados` tab from Google Sheets directly to Looker Studio as a live data source, configuring `Porcentaje de perceptores` aggregation to **Average (Promedio)** to preserve exact rate congruence with INEGI.

5. **Dashboard Design & Interactive Visuals:**
   * Built an interactive dashboard featuring breakdown bar/column charts for each dimension, a full pivot table replicating the INEGI matrix, descriptive analytical notes per visual, and dynamic dropdown filters without record counts.

   ##### Final Dashboard Preview:
   ![Dashboard Screenshot](docs/screenshots/Cuadro_2_4_Eder_Dominguez_dashboard.png)
