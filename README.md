Análisis de Datos de Amazon Bestsellers 2025
Descripción
Este proyecto realiza un análisis exploratorio de los productos más vendidos de Amazon en 2025. El análisis incluye la limpieza y estandarización de precios en diferentes monedas, conversión a USD, y análisis comparativo de precios y calificaciones entre países.

Estructura del Análisis
1. Carga y Exploración Inicial de Datos
Importación de librerías (pandas, numpy, matplotlib, seaborn, re)

Carga del dataset Amazon_bestsellers_items_2025.csv

Exploración inicial:

Dimensiones del dataset (999 productos, 12 columnas)

Primeras filas del dataset

Información de tipos de datos y valores nulos

Estadísticas descriptivas

Valores únicos por columna

2. Limpieza y Estandarización de Precios
Función clean_price para:

Eliminar símbolos de moneda

Reemplazar comas decimales

Manejar formatos numéricos específicos (ej: formato indio)

Conversión a USD usando tasas de cambio aproximadas:

IN (Rupia india): 0.012

US (Dólar estadounidense): 1.0

CA (Dólar canadiense): 0.74

AU (Dólar australiano): 0.67

DE/Euro: 1.08

FR/Euro: 1.08

3. Análisis de Precios por País
Boxplot de distribución de precios por país (excluyendo outliers >500 USD)

Estadísticas descriptivas por país (media, mediana, conteo)

4. Análisis de Calificaciones y Reseñas
Distribución de calificaciones de productos (histograma con KDE)

Relación entre calificaciones y número de reseñas (scatter plot)

Top 10 productos mejor calificados (mínimo 100 reseñas)

Hallazgos Principales
Distribución de Precios:

Gran variación en precios entre países

México (MX) muestra los precios más altos en promedio

India (IN) tiene los precios más bajos

Calificaciones:

Distribución aproximadamente normal

La mayoría de productos tienen calificaciones entre 3.9 y 4.4 estrellas

Relación positiva moderada entre calificaciones y número de reseñas

Productos Mejor Calificados:

Los 10 productos mejor calificados (≥100 reseñas) tienen calificaciones entre 4.7-5.0 estrellas

Incluyen productos de software, seguridad y electrónicos

Tecnologías Utilizadas
Python 3

Pandas para manipulación de datos

Matplotlib y Seaborn para visualizaciones

Expresiones regulares para limpieza de datos

Archivos
Copia_de_analisis_amazon.ipynb: Notebook con el análisis completo

Amazon_bestsellers_items_2025.csv: Dataset original (incluido en este repositorio)

Conclusiones
El análisis demuestra la importancia de estandarizar formatos de precios y monedas para realizar comparaciones internacionales válidas. Los resultados muestran variaciones significativas en precios entre países, así como relaciones interesantes entre calificaciones y volumen de reseñas.

