ENIGH 2024 Data Modeling & Business Intelligence Dashboards made by UATx Students

## 📌 Project Overview
This repository hosts a collaborative data engineering and Business Intelligence (BI) project based on the **National Survey of Household Income and Expenditure (ENIGH) 2024**, published by Mexico's National Institute of Statistics and Geography ([INEGI](https://www.inegi.org.mx/programas/enigh/nc/2024/)).

The primary goal of this initiative is to transform raw, unstructured matrix-style INEGI tabulations into normalized relational data structures (*Tidy Data*). These processed datasets serve as the backend for interactive dashboards built in **Looker Studio**, enabling granular socioeconomic, demographic, and financial analysis across Mexican states.

---

## 👥 Authors & Collaborators
* **Project Lead / Lead Instructor:** [Servio Edoardo Lima Fragoso / GitHub Handle]
* **Student Contributors (4th Semester Economics and Finance):**
  * [Student 1 Name] - Tabulation: [Table Name/ID]
  * [Student 2 Name] - Tabulation: [Table Name/ID]

---

## 📁 Repository Structure

```text
├── data/
│   ├── raw/              # Original INEGI tabulations (.xlsx)
│   └── processed/        # Normalized datasets in Tidy Data format (.csv / Google Sheets)
├── docs/
│   └── screenshots/      # Dashboard preview images
└── README.md             # Project documentation and guidelines
# 📊 Análisis de Ingresos, Gastos y Desigualdad por Hogar en México (2016–2024)

Proyecto de análisis de datos y visualización interactiva desarrollado en **Google Sheets** y **Looker Studio** (Google Data Studio). El objetivo es explorar el comportamiento de los ingresos y gastos corrientes promedio por hogar en las 32 entidades federativas de México, así como la evolución de la desigualdad económica mediante el Índice de Gini y la brecha entre deciles.

---

## 🎯 Objetivos del Proyecto
* **Comparar** el ingreso promedio frente al gasto promedio por hogar a nivel nacional y estatal.
* **Analizar** la evolución histórica del ingreso por hogar entre 2016 y 2024 (variación real porcentual).
* **Evaluar** la desigualdad en la distribución del ingreso mediante el **coeficiente de Gini** y la **brecha entre el Decil X y el Decil I**.
* **Proporcionar** tableros interactivos con filtros dinámicos por Entidad Federativa.

---

## 🛠️ Herramientas Utilizadas
* **Google Sheets:** Limpieza, estructuración, cálculo de variaciones reales, brechas de deciles y tablas resumen.
* **Looker Studio (Data Studio):** Diseño de dashboards interactivos, tarjetas de métricas (KPIs), tablas comparativas y gráficos de barras combinados.

---

## 📈 Estructura del Proyecto y Visualizaciones

### 1. Tablero: Ingresos y Gastos por Hogar en México
Enfocado en la estructura financiera de los hogares por entidad federativa:
* **KPIs principales:** Gasto Promedio por Hogar, Ingreso Promedio por Hogar, Ingreso Monetario Promedio y Gasto Monetario Promedio.
* **Gráficos comparativos:** Contraste directo entre ingreso y gasto por estado (destacando entidades de altos ingresos como Nuevo León, Baja California y CDMX frente a estados con menor ingreso como Oaxaca y Guerrero).
* **Interactividad:** Filtro desplegable por `Entidad Federativa` (ej. análisis puntual de Tlaxcala).

### 2. Tablero: Evolución del Ingreso, Brecha de Deciles y Gini (2016–2024)
Enfocado en la movilidad económica y desigualdad:
* **Comparativa Temporal (2016 vs. 2024):** Evolución del ingreso promedio por hogar y tasa de variación real.
* **Análisis de Desigualdad:** Comparación entre el **Decil I** (hogares de menores ingresos) y el **Decil X** (hogares de mayores ingresos) en 2024.
* **Índice de Gini (2016 vs. 2024):** Seguimiento de la reducción o incremento en la concentración del ingreso por entidad.

---

## 📂 Estructura Sugerida del Repositorio
```text
├── README.md
├── datos/
│   ├── resumen_ingreso_gasto.csv      # Datos procesados de ingresos y gastos por estado
│   └── evolucion_gini_deciles.csv     # Datos históricos 2016-2024, brechas y Gini
└── imagenes/
    ├── dashboard_ingresos_gastos.png  # Captura del primer tablero
    └── dashboard_evolucion_gini.png   # Captura del segundo tablero
