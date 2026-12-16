# 🍔 Pipeline ETL e inteligencia de mercado: Food Delivery

Trabajo Práctico Integrador del módulo **Python para Análisis de Datos (ETL en Databricks)**, dictado por el Ing. Christian Condori.

**Autor:** Liam Sudario

## 🎯 Objetivo

Una startup de food delivery quiere expandirse en Estados Unidos. Este proyecto extrae, limpia y cruza datos de restaurantes y menús, los guarda en Unity Catalog y responde 4 preguntas de negocio para el CEO.

## 📂 Notebooks

| Notebook | Contenido |
|---|---|
| [NB_01_02_03.ipynb](Notebooks/NB_01_02_03.ipynb) | 📥 Extract, 🧹 Transform y 💾 Load |
| [NB_04.ipynb](Notebooks/NB_04.ipynb) | 📊 Business Intelligence: consultas SQL, gráficos y conclusiones |

Se ejecutan en ese orden, porque el segundo lee la tabla que crea el primero. Los datos originales están en las carpetas `restaurants.csv` y `restaurant-menus.csv`.

## 🔄 Flujo de datos

1. **Extract:** 63,469 restaurantes y 836,350 platos leídos desde un Volumen de Databricks.
2. **Transform:** mapeo de rangos de precio, separación de direcciones, conversión de precios a número y filtro de restaurantes con más de 100 calificaciones.
3. **Load:** tabla `master_food_data` en Unity Catalog, con 63,221 platos de 671 restaurantes.
4. **BI:** consultas en Spark SQL y gráficos en Seaborn y Matplotlib.

## 💡 Resultados

- **Ciudades:** Milwaukee (123) y Seattle (119) reúnen el 36% de los restaurantes.
- **Precios:** el 73.6% de los restaurantes con rango registrado es económico y solo el 0.7% es caro.
- **Ciudad más cara:** entre las 3 principales, Seattle, con USD 11.98 por plato en promedio, 26% más que Milwaukee.
- **Precio y calidad:** pagar más no garantiza mejor experiencia. El score es 4.62 en el rango económico y 4.64 en el moderadamente caro.

**Alcance:** los menús disponibles cubren una parte del catálogo, y los restaurantes analizados están casi todos en Washington y Wisconsin. Los resultados describen esta muestra, no todo Estados Unidos.

## 🛠️ Herramientas

Python, Pandas, Spark SQL, Databricks (Unity Catalog), Seaborn y Matplotlib.
