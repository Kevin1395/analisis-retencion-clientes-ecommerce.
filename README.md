# 🛒 Análisis Transaccional de Ventas y Segmentación RFM (E-Commerce)

## 🎯 Objetivo del Proyecto
Analizar más de 390.000 transacciones comerciales para segmentar a los clientes según su comportamiento de compra (Recency, Frequency, Monetary - RFM), identificar patrones de consumo e implementar estrategias para la prevención de la fuga de clientes (Churn).

---

## 🛠️ Stack Tecnológico
* **Lenguajes:** Python 3.x, SQL (DuckDB)
* **Librerías de Analítica:** Pandas, NumPy
* **Visualización:** Seaborn, Matplotlib
* **Fuente de Datos:** Online Retail Dataset (UCI Machine Learning Repository)

---

## 💡 Hallazgos Clave de Negocio
1. **Regla de Pareto en Clientes VIP:** El 30% de la base de clientes (Segmento VIP) genera el **73% de la facturación total** ($6.5M USD de $8.9M USD).
2. **Mercado Internacional:** Reino Unido lidera el volumen total, mientras que **Francia y Alemania destacan en Europa continental con 36 clientes VIP cada uno**.
3. **Estrategia Anti-Churn:** Se identificaron 181 clientes con alto riesgo de abandono. El producto *FAIRY CAKE FLANNEL ASSORTED COLOUR* registró 6.310 unidades vendidas en este segmento, posicionándose como la principal opción para campañas de reactivación.

---

## 🔍 Consultas SQL Destacadas

```sql
-- Identificación de top productos comprados por clientes en riesgo de Churn
SELECT 
    Description AS producto,
    SUM(Quantity) AS unidades_vendidas,
    ROUND(SUM(TOTAL_SALES), 2) AS total_gastado
FROM df_sql
WHERE Segmento = 'En Riesgo de Churn'
GROUP BY Description
ORDER BY unidades_vendidas DESC
LIMIT 5;
