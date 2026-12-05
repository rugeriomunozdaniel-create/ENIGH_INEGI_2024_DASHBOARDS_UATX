### 📊 INEGI. Encuesta Nacional de Ingresos y Gastos de los Hogares. ENIGH 2024.
HOGARES POR ENTIDAD FEDERATIVA, Y TIPO DE VEHÍCULO

* **Authors:** JOE TEPATZI GONZALEZ
* **Processed Data Source:** 🔗 [View Processed Google Sheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vTHPkI2KBs7Gwwqb5iLqedTAMEqw0tGHFcWhVoCxTiXhnkODpf06o8tQYToyaGhCy7GSRDrYjlXwVHl/pubhtml)
* **Interactive Dashboard:** 📊 [View Looker Studio Report](https://datastudio.google.com/u/0/reporting/821565ea-2afd-4506-a228-1faaf870b95f/page/C4DEG)

#### 🛠️ Step-by-Step Data Pipeline & Analytical Process

1. **INEGI Source Table Selection:**
   * Downloaded raw data table: ![HOGARES POR ENTIDAD FEDERATIVA, Y TIPO DE VEHÍCULO](Hogares_entidad_federativa_tipo_vehiculo_original.jpeg)

2. **Variable Identification (Dimensions vs. Metrics):**
   * **`Entidad Federativa` (*Cualitativa / Dimensión*):** Clasificación geográfica de las entidades federativas de México.
   * **`Región` (*Cualitativa / Dimensión*):** Agrupación regional del país para comparar patrones territoriales.
   * **`Automóvil` (*Cuantitativa / Métrica*):** Cantidad de vehículos tipo automóvil reportados en los hogares.
   * **`Motocicleta` (*Cuantitativa / Métrica*):** Cantidad de motocicletas o motonetas reportadas en los hogares.
   * **`Camioneta cerrada` (*Cuantitativa / Métrica*):** Cantidad de camionetas cerradas o de cabina reportadas en los hogares.
   * **`Camioneta de caja` (*Cuantitativa / Métrica*):** Cantidad de camionetas de caja reportadas en los hogares.
   * **`Bicicleta` (*Cuantitativa / Métrica*):** Cantidad de bicicletas reportadas en los hogares.
   * **`Otro vehículo` (*Cuantitativa / Métrica*):** Cantidad de otros medios de transporte reportados en los hogares.

3. **Tidy Data Transformation:**
   * Transformed the original table into a clean structured dataset (*Tidy Data*) in Google Sheets, removing multi-row header overlays and total/subtotal rows to prevent double counting, keeping text dimensions (`Entidad Federativa`, `Región`) as text and vehicle counts as numeric metrics.

   ##### Normalized Dataset Preview:
   ![Tidy Data Screenshot](Hogares_entidad_federativa_tipo_vehiculo_tidy.jpeg)

4. **BI Connection:**
   * Connected the normalized Google Sheet directly to Looker Studio as a live data source, verifying that geographic/text fields were set as dimensions and vehicle categories were configured as numeric metrics.

5. **Dashboard Design & Interactive Visuals:**
   * **Tarjetas de indicadores (KPIs superiores):** Muestran el volumen de distintos medios de transporte (`Motocicleta`, `Camioneta cerrada`, `Camioneta de caja`, `Otro vehículo`) junto con la entidad o ámbito seleccionado para una lectura rápida.
   * **Gráfico de columnas agrupadas por entidad federativa:** Compara la presencia de los distintos tipos de transporte entre entidades federativas para detectar diferencias y patrones regionales en los hogares.
   * **Gráfico circular / de sectores por región:** Muestra la distribución porcentual entre regiones para visualizar la concentración territorial del indicador.
   * **Controles / filtros desplegables:** Permiten filtrar dinámicamente por `Región`, `Entidad Federativa` y categorías de vehículos para explorar el tabulado de forma interactiva.

   ##### Final Dashboard Preview:
   ![Dashboard Screenshot](Hogares_entidad_federativa_tipo_vehiculo_dashboard.jpeg)
