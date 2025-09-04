📊 Análisis de Datos de Amazon (2025)

Este proyecto realiza un análisis exploratorio de datos de productos en Amazon en diferentes países. Se utilizan técnicas de limpieza, transformación y visualización de datos para obtener insights sobre precios, calificaciones, reseñas y categorías de productos.

🗂️ Dataset

El dataset utilizado es Amazon_bestsellers_items_2025.csv, que contiene información de productos como:

Título del producto

Categoría

País de venta

Precio (en distintas monedas y formatos)

Calificación (estrellas)

Número de reseñas

⚙️ Tecnologías utilizadas

Python 3

Pandas → limpieza y manipulación de datos

NumPy → operaciones numéricas

Matplotlib & Seaborn → visualización de datos

Regex (re) → estandarización de precios

🔎 Análisis realizado
1. Precios por país 💲

Limpieza y estandarización de precios en múltiples formatos y monedas.

Conversión de todos los precios a USD usando tasas de cambio aproximadas.

Comparación de la distribución de precios por país mediante boxplots.

Cálculo de precios promedio y mediana por país.

2. Calificaciones y reseñas ⭐

Distribución de las calificaciones de productos.

Relación entre número de reseñas y calificación promedio.

Identificación de los Top 10 productos mejor calificados (con al menos 100 reseñas).

3. Categorías de productos 🏷️

Agrupación de productos por categorías.

Identificación de categorías más populares y su calidad promedio.

Análisis conjunto de popularidad vs. satisfacción.

📈 Valor analítico

Este análisis permite:

Detectar patrones de consumo según país.

Identificar productos que destacan en calidad y popularidad.

Observar diferencias de precios y calificaciones por región.

Filtrar sesgos en productos con pocas reseñas.

🚀 Ejecución

Clonar este repositorio:

git clone https://github.com/tuusuario/amazon-data-analysis.git
cd amazon-data-analysis


Instalar dependencias:

pip install -r requirements.txt


Abrir el notebook:

jupyter notebook Copia_de_analisis_amazon.ipynb

📌 Autor

👤 Diego José Pérez Pulido
📧 ingdiegove@gmail.com
