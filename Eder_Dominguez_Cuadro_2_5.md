### 📊 INEGI. Encuesta Nacional de Ingresos y Gastos de los Hogares. ENIGH 2024. Tabulados con enfoque de género. 2025.
Cuadro 2.5 - RAZÓN DEL INGRESO POR TRANSFERENCIAS ENTRE HOMBRES Y MUJERES POR TAMAÑO DE LOCALIDAD SEGÚN RANGO DE EDAD

- **Authors:** Eder Javier Domínguez Morales / Servio Edoardo Lima Fragoso
- **Processed Data Source:** 🔗 [View Processed Google Sheet](https://docs.google.com/spreadsheets/d/1tmXHCz_Dozub5uhNaZaHQZazzHT3RCeE/edit?usp=sharing&ouid=115402438294849232229&rtpof=true&sd=true)
- **Interactive Dashboard:** 📊 [View Looker Studio Report](https://datastudio.google.com/s/u-1OPBe5HCE)

#### 🛠️ Step-by-Step Data Pipeline & Analytical Process

1. **INEGI Source Table Selection:**
   * Downloaded raw data table from ENIGH 2024 Gender Tabulations:
   ![Cuadro 2.5 Original Table](docs/screenshots/Cuadro_2_5_Eder_Dominguez_original_table.png)

2. **Variable Identification (Dimensions vs. Metrics):**
   * **`Tamano de localidad` (*Locality Size* - Qualitative Dimension):**
     *Geographic classification separating rural localities (< 2,500 inhabitants) from urban localities (≥ 2,500 inhabitants).*
   * **`Ingresos por transferencias` (*Transfer Income Source* - Qualitative Dimension):**
     *Categorical breakdown of median transfer income sources: pensions/retirements, government/institutional scholarships, monetary donations, remittances from abroad, and government social programs.*
   * **`Rango de edad` (*Age Group* - Qualitative Dimension):**
     *Demographic brackets dividing recipients into 0 to 12 years, 13 to 64 years, and 65 years and older.*
   * **`Razon del ingreso` (*Income Ratio* - Quantitative Metric):**
     *Ratio expressing the median transfer income received by women for every 100 pesos received by men.*

3. **Tidy Data Transformation:**
   * Reshaped and unpivoted the original cross-tabulated matrix into a normalized flat structure (*Tidy Data*) of 30 observations in Google Sheets, removing header overlays and total/subtotal rows to prevent double-counting.

   ##### Normalized Dataset Preview:
   ![Tidy Data Screenshot](docs/screenshots/Cuadro_2_5_Eder_Dominguez_tidy_format_table.png)

4. **BI Connection:**
   * Connected the `Datos ordenados` tab from Google Sheets directly to Looker Studio as a live data source, configuring `Razon del ingreso` aggregation to **Average (Promedio)** to preserve exact congruence with INEGI.

5. **Dashboard Design & Interactive Visuals:**
   * Built an interactive dashboard featuring breakdown bar/column charts for each dimension, a full pivot table replicating the INEGI matrix, descriptive analytical notes per visual, and dynamic dropdown filters without record counts.

   ##### Final Dashboard Preview:
   ![Dashboard Screenshot](docs/screenshots/Cuadro_2_5_Eder_Dominguez_dashboard.png)
