### 📊 INEGI. Encuesta Nacional de Ingresos y Gastos de los Hogares. ENIGH 2024. Tabulados por entidad federativa. 2025.
Cuadro 4.1 - HOGARES POR LA COMPOSICIÓN DE LOS GRANDES RUBROS DEL GASTO CORRIENTE MONETARIO TRIMESTRAL Y ENTIDAD FEDERATIVA SEGÚN TAMAÑO DE LOCALIDAD
- **Authors:** Daniel Flores
- **Processed Data Source:** 🔗 [View Processed Google Sheet](https://docs.google.com/spreadsheets/d/1mZTPpkluaIsoITVotaVXjKLI09lspcLmKKsd21GMq1A/edit?usp=sharing)
- **Interactive Dashboard:** 📊 [View Looker Studio Report](https://datastudio.google.com/reporting/a4cdaefc-9ea3-43b5-b723-4ae14e238b4a)

#### 🛠️ Step-by-Step Data Pipeline & Analytical Process

1. **INEGI Source Table Selection:**
  - Downloaded raw data table: ![INEGI. Encuesta Nacional de Ingresos y Gastos de los Hogares. ENIGH 2024. Tabulados por entidad federativa. 2025.
Cuadro 4.1 - HOGARES POR LA COMPOSICIÓN DE LOS GRANDES RUBROS DEL GASTO CORRIENTE MONETARIO TRIMESTRAL Y ENTIDAD FEDERATIVA SEGÚN TAMAÑO DE LOCALIDAD.
](docs/screenshots/Cuadro_4_1_Gasto_corriente_monetario_trimestral_original_table.png)

2. **Variable Identification (Dimensions vs. Metrics):**
- **`State` (*Entidad Federativa*):**
     *Geographic dimension representing the 32 federal entities/states of Mexico.*

- **`Locality Size` (*Tamaño de Localidad*):**
     *Geographic classification separating urban areas (2,500 y más habitantes) from rural areas (Menos de 2,500 habitantes).*

- **`Hierarchy Level` (*Nivel*):**
     *Categorical classification distinguishing major expenditure categories (Gran Rubro) from specific subcategories (Subrubro).*

- **`Expenditure Category` (*Rubro de Gasto*):**
     *Categorical breakdown of household monetary spending (e.g., Alimentos, bebidas y tabaco; Vestido y calzado; Vivienda y servicios).*

- **`Households` (*Hogares* - Metric):**
     *Numerical field counting the total number of households reporting expenditure in each category.*

- **`Quarterly Monetary Expenditure` (*Gasto (Miles de pesos)* - Metric):**
     *Numerical field measuring total quarterly household monetary spending expressed in thousands of Mexican pesos.*

3. **Tidy Data Transformation:**
- Reshaped and unpivoted the original matrix table (`Cuadro 4.1`) into a normalized flat structure (`Datos Ordenados`) in Google Sheets, separating `Gran Rubro` and `Subrubro` levels and removing merged header overlays and national/total columns to avoid double-counting.
   
   ##### Normalized Dataset Preview:
   ![Tidy Data Screenshot](docs/screenshots/Cuadro_4_1_Gasto_corriente_monetario_trimestral_tidy_format_table.png)

4. **BI Connection:**
- Connected the `Datos Ordenados` tab from the processed Google Sheet directly to Looker Studio as a live data source, validating metric aggregation settings (ensuring `Hogares` and `Gasto (Miles de pesos)` are set to `SUM`, and filtering by `Nivel` when needed to prevent double-counting between `Gran Rubro` and `Subrubro`).

5. **Dashboard Design & Interactive Visuals:**
- Built an interactive dashboard featuring key metrics (KPI scorecards for total households and quarterly monetary expenditure), distribution tables and pie charts by expenditure category, and dynamic slicers/filters for `Entidad Federativa`, `Tamaño de Localidad`, `Nivel`, and `Rubro de Gasto`.

   ##### Final Dashboard Preview:
   ![Dashboard Screenshot](docs/screenshots/Cuadro_4_1_Gasto_corriente_monetario_trimestral_dashboard.png)
