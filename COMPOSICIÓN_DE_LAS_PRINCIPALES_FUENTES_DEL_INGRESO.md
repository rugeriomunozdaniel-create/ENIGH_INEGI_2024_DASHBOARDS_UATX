### 📊 INEGI. Encuesta Nacional de Ingresos y Gastos de los Hogares. ENIGH 2024. Tabulados por entidad federativa. 2025.
Cuadro 6.2 - COMPOSICIÓN DE LAS PRINCIPALES FUENTES DEL INGRESO Y DEL GASTO CORRIENTE TRIMESTRAL POR ENTIDAD FEDERATIVA
- **Authors:** Daniel Flores 
- **Processed Data Source:** 🔗 [View Processed Google Sheet](https://docs.google.com/spreadsheets/d/1AX0ZvS7pCdM5I5KUaSsTiPo3sKmu-Cdpc8QiNFZZPvE/edit?usp=sharing)
- **Interactive Dashboard:** 📊 [View Looker Studio Report](https://datastudio.google.com/reporting/8048ed64-683a-4029-b0c8-111e025e60e1)

#### 🛠️ Step-by-Step Data Pipeline & Analytical Process

1. **INEGI Source Table Selection:**
  - Downloaded raw data table: ![INEGI. Encuesta Nacional de Ingresos y Gastos de los Hogares. ENIGH 2024. Tabulados por entidad federativa. 2025.
Cuadro 6.2 - COMPOSICIÓN DE LAS PRINCIPALES FUENTES DEL INGRESO Y DEL GASTO CORRIENTE TRIMESTRAL POR ENTIDAD FEDERATIVA.
](docs/screenshots/Cuadro_6_2_Fuentes_ingreso_y_gasto_corriente_trimestral_original_table.png)

2. **Variable Identification (Dimensions vs. Metrics):**
- **`State` (*Entidad Federativa*):**
     *Geographic dimension representing the 32 federal entities/states of Mexico, plus the national aggregate (`NACIONAL`).*

- **`Flow Type` (*Tipo*):**
     *Categorical dimension distinguishing household income (`Ingreso`) from household expenditure (`Gasto`).*

- **`Classification` (*Clasificación*):**
     *Categorical breakdown separating monetary flows (`Monetario`) from non-monetary flows (`No Monetario`, such as autoconsumption and imputed rent).*

- **`Main Concept` (*Concepto Principal*):**
     *Detailed categorical breakdown of income sources (e.g., Remuneraciones por trabajo subordinado, Transferencias) and expenditure items (e.g., Alimentos, bebidas y tabaco; Transporte).*

- **`Total Amount` (*Total (Miles de pesos)* - Metric):**
     *Numerical field measuring total quarterly volume in thousands of Mexican pesos.*

- **`Percentage Distribution` (*Distribución Porcentual (%)* - Metric):**
     *Numerical field representing the relative share of each concept within its classification.*

- **`Average per Household` (*Promedio por Hogar (Pesos)* - Metric):**
     *Numerical field measuring the average quarterly amount per household expressed in Mexican pesos.*

3. **Tidy Data Transformation:**
- Reshaped and normalized the original hierarchical table into a flat tabular structure (*Tidy Data*) in Google Sheets, removing header overlays and total/subtotal rows to avoid double-counting.
   
   ##### Normalized Dataset Preview:
   ![Tidy Data Screenshot](docs/screenshots/Cuadro_6_2_Fuentes_ingreso_y_gasto_corriente_trimestral_tidy_format_table.png)

4. **BI Connection:**
- Connected the processed Google Sheet directly to Looker Studio as a live data source, validating metric aggregation settings (ensuring `Total (Miles de pesos)` is set to `SUM` and `Promedio por Hogar (Pesos)` to `AVERAGE`).

5. **Dashboard Design & Interactive Visuals:**
- Built an interactive dashboard featuring key metrics (KPI scorecards), breakdown charts, and dynamic slicers/filters for `State`, `Flow Type`, `Classification`, and `Main Concept`.

   ##### Final Dashboard Preview:
   ![Dashboard Screenshot](docs/screenshots/Cuadro_6_2_Fuentes_ingreso_y_gasto_corriente_trimestral_dashboard.png)
