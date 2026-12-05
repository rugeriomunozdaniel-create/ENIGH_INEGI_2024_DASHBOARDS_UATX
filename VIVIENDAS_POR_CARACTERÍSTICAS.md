### 📊 INEGI. Encuesta Nacional de Ingresos y Gastos de los Hogares. ENIGH 2024. Tabulados con enfoque de género. 2025.
Cuadro 1.3 - VIVIENDAS POR CARACTERÍSTICAS SELECCIONADAS SEGÚN SEXO DEL PROPIETARIO Y TAMAÑO DE LOCALIDAD
- **Authors:** Daniel Flores 
- **Processed Data Source:** 🔗 [View Processed Google Sheet](https://docs.google.com/spreadsheets/d/1HtkwCr7o-xwc3YeGrPB5dG8b5u3KjWDsvebLDribTzE/edit?usp=sharing)
- **Interactive Dashboard:** 📊 [View Looker Studio Report](https://datastudio.google.com/reporting/dcf8fb49-917d-4ae3-8003-d0141ed2f9e8)

#### 🛠️ Step-by-Step Data Pipeline & Analytical Process

1. **INEGI Source Table Selection:**
  - Downloaded raw data table: ![INEGI. Encuesta Nacional de Ingresos y Gastos de los Hogares. ENIGH 2024. Tabulados con enfoque de género. 2025.
Cuadro 1.3 - VIVIENDAS POR CARACTERÍSTICAS SELECCIONADAS SEGÚN SEXO DEL PROPIETARIO Y TAMAÑO DE LOCALIDAD.
](docs/screenshots/Cuadro_1_3_Viviendas_por_caracteristicas_original_table.png)

2. **Variable Identification (Dimensions vs. Metrics):**
- **`Locality Size` (*Tamaño de Localidad*):**
     *Geographic classification separating urban areas (2,500 y más habitantes) from rural areas (Menos de 2,500 habitantes).*

- **`Owner Gender` (*Sexo del Propietario*):**
     *Demographic breakdown comparing male (`Hombre`) and female (`Mujer`) primary homeowners.*

- **`Housing Characteristic` (*Característica*):**
     *Categorical grouping distinguishing structural and ownership attributes (e.g., Rango de edad del propietario, Tipo de vivienda, Tipo de financiamiento).*

- **`Main Concept` (*Concepto Principal*):**
     *Specific subcategories within each characteristic (e.g., Casa independiente, Departamento en edificio; Hasta 35 años, De 36 a 50 años, 51 años y más; Crédito de INFONAVIT, FOVISSSTE, FONHAPO o PEMEX).*

- **`Percentage` (*Porcentaje (%)* - Metric):**
     *Numerical field representing the relative percentage distribution of owned or mortgaged dwellings within each demographic group.*

3. **Tidy Data Transformation:**
- Reshaped and unpivoted the original matrix table (`Cuadro 1.3`) into a normalized flat structure (`Datos Ordenados`) in Google Sheets, removing header overlays, descriptive metadata rows, and total/subtotal columns to avoid double-counting.
   
   ##### Normalized Dataset Preview:
   ![Tidy Data Screenshot](docs/screenshots/Cuadro_1_3_Viviendas_por_caracteristicas_tidy_format_table.png)

4. **BI Connection:**
- Connected the `Datos Ordenados` tab from the processed Google Sheet directly to Looker Studio as a live data source, validating metric aggregation settings (ensuring `Porcentaje (%)` is properly formatted and aggregated using `AVERAGE` when comparing categories).

5. **Dashboard Design & Interactive Visuals:**
- Built an interactive dashboard featuring key KPI scorecards, gender and locality comparison charts, and dynamic slicers/filters for `Tamaño de Localidad`, `Sexo del Propietario`, `Característica`, and `Concepto Principal`.

   ##### Final Dashboard Preview:
   ![Dashboard Screenshot](docs/screenshots/Cuadro_1_3_Viviendas_por_caracteristicas_dashboard.png)
