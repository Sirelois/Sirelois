# Alexis Sircelj

**Data Scientist Jr** en Paraná, Entre Ríos, Argentina. Aplico Python, SQL y Machine Learning a problemas de operaciones, logística, mantenimiento y análisis de imágenes.

Me formé en Data Science en [Henry](https://www.soyhenry.com) y soy Oficial de la Fuerza Aérea Argentina, donde opero drones y sensores de imágenes para relevamientos topográficos, fotográficos y de video. Antes fui instructor militar, y de esa experiencia traigo la facilidad para explicar lo técnico a públicos no técnicos.

- **Busco:** oportunidades como Data Scientist o Data Analyst.
- **Ahora:** trabajo en equipo en un sistema de detección de fraude transaccional, en una simulación laboral de [No Country](https://www.nocountry.tech).
- **Contacto:** [LinkedIn](https://www.linkedin.com/in/alexis-sircelj)

## Tecnologías

- **Lenguajes y análisis:** Python, SQL, Pandas, NumPy, Matplotlib, Seaborn
- **Machine Learning y MLOps:** scikit-learn, XGBoost, LightGBM, CatBoost, Streamlit, FastAPI, Docker
- **Datos y visualización:** PostgreSQL, Power BI, Power Query
- **Fotogrametría y SIG:** Summit Evolution, Agisoft Metashape, RealityScan, ArcGIS, QGIS, MicroStation
- **Herramientas:** Git, GitHub, Jupyter, VS Code

## Proyectos destacados

### [Predicción de retrasos de entrega en Olist](https://github.com/datacraft-henry/proyecto-final-) · _proyecto final de Henry, en equipo_
Clasificador que anticipa qué pedidos del marketplace brasileño Olist van a llegar tarde, con demo en Streamlit. Fue de los proyectos mejor calificados de la cohorte.
- Desarrollé el script de integración de los datasets: modelo estrella para Power BI y tabla plana para el EDA.
- Construí las visualizaciones del análisis exploratorio de la primera demo.
- **Stack:** Python · Pandas · Matplotlib/Seaborn · Power BI · Git/GitHub

### [FinanceGuard: abandono de clientes bancarios](https://github.com/Sirelois/financeguard-churn-prediction)
Modelo para anticipar qué clientes van a dejar el banco y segmentarlos para acciones de retención.
- Comparé 7 modelos; el XGBoost optimizado subió el **recall de churn de 0,20 a 0,53** frente a la regresión logística.
- Con K-Means identifiqué un segmento de clientes mayores con **43 % de abandono**, el doble del promedio.
- **Stack:** Python · scikit-learn · XGBoost · LightGBM · CatBoost

### [MLOps: modelo de riesgo crediticio](https://github.com/Sirelois/mlops-scoring-crediticio)
Modelo que anticipa qué solicitantes de crédito no van a pagar a tiempo, con un pipeline MLOps completo: EDA, feature engineering, entrenamiento, monitoreo de *data drift*, dashboard en Streamlit y API con FastAPI y Docker.
- Detecté y excluí una variable con **data leakage** que habría dado métricas casi perfectas y un modelo inútil en producción.
- Con un Random Forest y un umbral fijado con criterio de negocio, el modelo detecta **63 % de los morosos** (contra 48 % en la primera versión) y rechaza menos clientes buenos.
- **Stack:** Python · scikit-learn · Streamlit · FastAPI · Docker · Git Flow con versionado semántico

### [FleetLogix: datos para una flota logística](https://github.com/Sirelois/fleetlogix-data-pipeline-sql-snowflake-aws)
Base de datos y pipeline para una empresa de transporte con 200 vehículos y 400 conductores.
- Modelé una base de 6 tablas en PostgreSQL y generé **más de 505.000 registros sintéticos**.
- Resolví 12 consultas de negocio con funciones de ventana y las optimicé con índices.
- **Stack:** Python · SQL · PostgreSQL · Faker

### [Detección de fraude transaccional (No Country)](https://github.com/No-Country-simulation/s-1226-equipo-21) · _en curso, en equipo_
Sistema que clasifica transacciones de una fintech en **Aprobada, Revisión manual o Bloqueada** y explica el motivo de cada alerta, con una arquitectura de datos *bronze → silver → gold*.
- **Stack:** Python · Polars · Pandera · DuckDB · Parquet · pytest

### [Segmentación y recomendación de restaurantes](https://github.com/Sirelois/primer-proyecto-python-entregable)
Análisis exploratorio de 30.000 registros de restaurantes de EE. UU., con limpieza de datos, segmentación por variables socioeconómicas y dietarias, y un recomendador conectado a la **API de Yelp**.
- **Stack:** Python · Pandas · APIs REST
