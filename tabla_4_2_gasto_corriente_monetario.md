### 📊 INEGI. Encuesta Nacional de Ingresos y Gastos de los Hogares. ENIGH 2024.
Cuadro 4.2 - GASTO CORRIENTE MONETARIO TRIMESTRAL POR LA COMPOSICIÓN DE LOS GRANDES RUBROS DEL GASTO POR ENTIDAD FEDERATIVA

* **Authors:** JOE TEPATZI GONZALEZ
* **Processed Data Source:** 🔗 [View Processed Google Sheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vSZWYqUS50Orm-DYX4r4QgqEuOlH4NsbFrEnLEwKjndJ4jbRhJg02lUV5-ASSYwDtcPr9BgQ_kTfIjb/pubhtml)
* **Interactive Dashboard:** 📊 [View Looker Studio Report](https://datastudio.google.com/u/0/reporting/9d6a9d84-77da-40ae-b0a6-326b75be8aac/page/JPrEG)

#### 🛠️ Step-by-Step Data Pipeline & Analytical Process

1. **INEGI Source Table Selection:**
   * Downloaded raw data table: ![GASTO CORRIENTE MONETARIO TRIMESTRAL POR LA COMPOSICIÓN DE LOS GRANDES RUBROS DEL GASTO POR ENTIDAD FEDERATIVA](Gasto_corriente_monetario_trimestral_rubros_entidad_original.jpeg)

2. **Variable Identification (Dimensions vs. Metrics):**
   * **`Entidad Federativa` (*Cualitativa / Dimensión*):** Clasificación geográfica de los 32 estados de la República Mexicana.
   * **`Total Monetario Trimestral ($)` (*Cuantitativa / Métrica*):** Monto monetario total acumulado del gasto corriente trimestral por entidad federativa.
   * **`Alimentos y Bebidas ($)` (*Cuantitativa / Métrica*):** Gasto corriente monetario trimestral destinado a alimentos, bebidas y tabaco.
   * **`Transporte y Comunicaciones ($)` (*Cuantitativa / Métrica*):** Gasto corriente monetario trimestral destinado a transporte, adquisición/mantenimiento de vehículos y comunicaciones.
   * **`Vivienda y Servicios ($)` (*Cuantitativa / Métrica*):** Gasto corriente monetario trimestral en vivienda, alquileres, energía eléctrica y combustibles.
   * **`Educación y Esparcimiento ($)` (*Cuantitativa / Métrica*):** Gasto corriente monetario trimestral en servicios educativos, artículos escolares y esparcimiento.
   * **`Limpieza, Hogar y Muebles ($)` (*Cuantitativa / Métrica*):** Gasto corriente monetario trimestral en artículos y servicios para la limpieza, cuidados de la casa y enseres domésticos.

3. **Tidy Data Transformation:**
   * Transformed the original hierarchical matrix table into a clean structured dataset (*Tidy Data*) in Google Sheets, removing multi-row header overlays and separating each entity into single standardized rows with clean column headers and numeric currency formatting.

   ##### Normalized Dataset Preview:
   ![Tidy Data Screenshot](Gasto_corriente_monetario_trimestral_rubros_entidad_tidy.jpeg)

4. **BI Connection:**
   * Connected the processed Google Sheet directly to Looker Studio as a live data source, validating that `Entidad Federativa` was configured as a text/geographic dimension and each expenditure category (`$`) was properly recognized as a numeric metric.

5. **Dashboard Design & Interactive Visuals:**
   * **Tarjetas de indicadores (KPIs superiores):** Muestran los montos acumulados de los grandes rubros del gasto (`Vivienda y Servicios ($)`, `Educación y Esparcimiento ($)`, `Limpieza, Hogar y Muebles ($)` y `Alimentos y Bebidas ($)`), brindando una lectura rápida de las cifras clave del tablero.
   * **Gráfico de columnas / barras agrupadas por entidad:** Compara el gasto corriente monetario trimestral entre las entidades federativas y desglosa los rubros dentro de cada estado para detectar brechas regionales en el nivel y composición del gasto de los hogares.
   * **Gráfico circular / de sectores por entidad:** Visualiza la participación porcentual de cada entidad federativa respecto al total representado, destacando la concentración del gasto en las entidades principales.
   * **Controles / filtros desplegables:** Permiten filtrar dinámicamente por `Entidad Federativa` y por cada rubro de gasto (`Transporte`, `Total Monetario`, `Educación`, `Alimentos y Bebidas`, `Vivienda y Servicios`) para explorar segmentos específicos.

   ##### Final Dashboard Preview:
   ![Dashboard Screenshot](Gasto_corriente_monetario_trimestral_rubros_entidad_dashboard.jpeg)
