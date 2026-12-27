# Analítica de clientes y recomendación de artículos de H&M

Trabajo de Fin de Máster en Ciencia de Datos de la **Universitat Oberta de Catalunya (UOC)**.  
**Autor:** Gonzalo Antón Bernat

A partir del histórico de compras de H&M, se analizan patrones de consumo, se segmentan clientes y productos y se comparan cuatro métodos de recomendación de artículos. Los resultados se exportan a Power BI para explorar los segmentos y consultar las recomendaciones de cada cliente.

## Cuadernos

| Orden | Cuaderno | Qué hace |
| --- | --- | --- |
| 00 | [Descarga de datos](00_TFM_Code/00_get_data.ipynb) | Descarga desde Kaggle los CSV de artículos, clientes y transacciones. |
| 01 | [Análisis exploratorio](00_TFM_Code/01_Analisis_Exploratorio.ipynb) | Revisa la calidad de los datos, explora los patrones de compra, integra las tres tablas y genera un maestro con variables de comportamiento. |
| 02 | [Segmentación](00_TFM_Code/02_Segmentacion.ipynb) | Compara K-means y DBSCAN, representa los grupos mediante PCA y añade una clasificación ABC por importe acumulado. |
| 03 | [Recomendadores](00_TFM_Code/03_Recomendadores.ipynb) | Compara popularidad reciente, filtrado colaborativo por artículos (Item-based), ALS implícito y Transformer. |

## Datos

Se utiliza el dataset de [H&M Personalized Fashion Recommendations](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations/data). El histórico cubre del **20 de septiembre de 2018 al 22 de septiembre de 2020**.
| Archivo local | Contenido |
| ---  | --- |
| `articles.csv` | Catálogo y atributos de los artículos. |
| `customers.csv` | Atributos e identificadores de clientes. |
| `transactions.csv` | Líneas de compra, fecha, artículo, cliente, precio y canal. |

## Cómo reproducir el análisis

Se recomienda **Python 3.13**. El histórico contiene más de 31 millones de líneas. La creación del maestro, el entrenamiento y las exportaciones completas requieren memoria y espacio en disco suficientes. Se ha ejecutado en un ordenador con un procesador M4 Pro, 512 GB de memoria SSD y 24 GB de memoria RAM

1. Abre JupyterLab desde `00_TFM_Code` e instala las librerías necesarias. Los cuadernos resuelven sus rutas desde esta carpeta.

2. Inicia sesión en Kaggle, ten la clave API disponible y ejecuta `00_get_data.ipynb`.

3. Ejecuta `01_Analisis_Exploratorio.ipynb` para crear el maestro. A continuación ejecuta los cuadernos `02` y `03`. Ambos leen el maestro y pueden ejecutarse de forma independiente.

### Archivos generados

Los cuatro archivos se crean en `00_TFM_Code/00_Data/Processed/`.

| Archivo | Qué contiene |
| --- | --- |
| `maestro_hm.csv` | Una fila por línea de compra tras la limpieza, con atributos de clientes y artículos y variables de comportamiento. |
| `segmentacion_clientes.csv` | Una fila por `customer_id`, con segmentos K-means, DBSCAN y ABC. |
| `segmentacion_productos.csv` | Una fila por `article_id`, con segmentos K-means, DBSCAN y ABC. |
| `recomendaciones_top12.csv` | Una fila por cliente, modelo y posición. El CSV incluye Item-based, ALS y Transformer. |


## Power BI

El diseño del informe contempla dos vistas, **Clientes** y **Recomendaciones por cliente**. La primera permite explorar perfiles y compras por segmento. La segunda permite seleccionar un cliente, consultar los artículos recomendados por modelo y distinguir los que ya figuran en su histórico.

El archivo pbix tiene un peso aproximado de 1 GB y supera el máximo de GitHub. Quedo a disposición de compartir el archivo de cualquier otro modo.
