# 👔 Auditoría de Pipeline de Ventas y Rendimiento Comercial (Sales Pipeline Tracker)

## 📝 Descripción del Proyecto
Este proyecto desarrolla una solución analítica de Business Intelligence enfocada en la monitorización, auditoría y optimización del embudo de ventas comercial (*Sales Pipeline*). 

La herramienta permite a los directores comerciales y ejecutivos analizar la salud de las oportunidades de negocio, identificar cuellos de botella en el ciclo de venta, evaluar el rendimiento individual de los asesores comerciales y predecir el volumen de ingresos en función de la probabilidad de cierre.

---

## 📊 Impacto de Negocio y Resultados Clave

* **Visibilidad del Embudo Comercial:** Detección de etapas críticas donde se produce la mayor tasa de pérdida de oportunidades (*Deal Drag*).
* **Análisis de Tasa de Conversión (*Win Rate*):** Medición precisa del porcentaje de éxito por equipo, línea de producto y origen de la oportunidad.
* **Métricas Avanzadas en DAX:** Creación de indicadores dinámicos de velocidad de ventas, valor promedio del ticket (*Average Deal Size*) y pipeline ponderado (*Weighted Pipeline Value*).
* **Control de Objetivos y Cuotas:** Implementación de métricas de cumplimiento de cuota comercial (*Quota Attainment*) para auditar el desempeño de los agentes en tiempo real.


---

## 🎬 Vista Previa e Interactividad

<img width="2032" height="1080" alt="0814(2)" src="https://github.com/user-attachments/assets/bee4f276-3799-4015-a78d-d0cfe8787e33" />


> 📥 **Acceso al proyecto completo (.pbix):**  
> Puedes descargar el archivo ejecutable de Power BI para explorar el modelo de datos y las medidas DAX directamente desde el siguiente enlace:  
> 🔗 **[Descargar archivo .pbix (Descarga Directa)](https://drive.google.com/uc?export=download&id=1WFta20plsEa__tPwKgN6Uhxi_wFw0bWc)**
>
> ---

## 🛠️ Stack Tecnológico Utilizado

| Área | Tecnología / Herramienta | Aplicación en el Proyecto |
| :--- | :--- | :--- |
| **Orígenes de Datos** | CRM (Salesforce / HubSpot) / Excel | Exportación y estructuración de registros de oportunidades, historial de estados y transacciones comerciales. |
| **Ingeniería de Datos (ETL)** | Power Query | Limpieza de datos, gestión de fechas de cierre, categorización de estados de oportunidad y unificación de dimensiones. |
| **Modelado de Datos** | Power BI (Star Schema) | Construcción de un esquema relacional conectando la tabla de hechos de oportunidades con dimensiones de comerciales, productos y calendario. |
| **Visualización & BI** | Power BI Desktop & DAX | Diseño de dashboard ejecutivo con embudos de conversión, tarjetas KPI dinámicas y análisis de dispersión por representante. |
