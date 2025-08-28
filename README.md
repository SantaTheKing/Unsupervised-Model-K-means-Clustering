# Laboratorio no supervisado K-Means Clustering 

Este repositorio contiene un laboratorio práctico de aprendizaje no supervisado utilizando el algoritmo K-Means Clustering.

El objetivo es aprender y aplicar los conceptos de segmentación de clientes, explorando cómo los modelos no supervisados pueden identificar patrones ocultos en los datos sin necesidad de etiquetas previas.

# Contexto

El dataset utilizado es uno de prueba, enfocado en simular características de clientes (edad, género, ingresos anuales y puntaje de gasto).

Este laboratorio no busca predecir, sino agrupar clientes en diferentes segmentos de manera automática, permitiendo entender cómo se forman patrones de comportamiento.

# Dependencias e Importaciones

Para ejecutar este laboratorio necesitas tener instaladas las siguientes librerías de Python:

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score
```


Recomendación: crear un entorno virtual e instalar las dependencias con:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```



# Flujo del laboratorio

1. Carga de datos

Se leen los datos desde un archivo CSV (dataset de clientes).

Se inspeccionan las variables:

CustomerID

Gender

Age

Annual Income (k$)

Spending Score (1-100)

2. Selección de variables

Para los primeros experimentos se usaron Annual Income (k$) y Spending Score (1-100) porque suelen correlacionarse con patrones de consumo.

También se probó un modelo extendido con Age.

3. Definición del número de clusters

Se aplicó el método del codo (inercia) para evaluar cuán compactos son los clusters.

Se utilizó el coeficiente de silueta para validar qué tan separados están los grupos.

4. Entrenamiento con K-Means

Inicialización con k-means++ para mejor distribución inicial de centroides.

Se entrenó el modelo con diferentes valores de k.

Se seleccionó el número de clusters más adecuado.

5. Visualización de resultados

Gráficos 2D mostrando la segmentación de clientes.

Visualización de los centroides.

Interpretación de cada grupo.

# Ejemplo de resultados

Visualización con 5 clusters utilizando Annual Income y Spending Score:

```python
plt.scatter(X[y_kmeans == 0, 0], X[y_kmeans == 0, 1], s=100, c='red', label='Cluster 1')
plt.scatter(X[y_kmeans == 1, 0], X[y_kmeans == 1, 1], s=100, c='blue', label='Cluster 2')
plt.scatter(X[y_kmeans == 2, 0], X[y_kmeans == 2, 1], s=100, c='green', label='Cluster 3')
plt.scatter(X[y_kmeans == 3, 0], X[y_kmeans == 3, 1], s=100, c='cyan', label='Cluster 4')
plt.scatter(X[y_kmeans == 4, 0], X[y_kmeans == 4, 1], s=100, c='magenta', label='Cluster 5')
 

# Centroides
plt.scatter(kmeans.cluster_centers_[:, 0], kmeans.cluster_centers_[:, 1], s = 300, c = 'yellow', label = 'Centroids')

plt.title('Clusters of customers')
plt.xlabel('Annual Income (k$)')
plt.ylabel('Spending Score (1-100)')
plt.legend()
plt.show()
 ```

# Aplicaciones de K-Means

Segmentación de clientes en marketing.

Agrupación de imágenes o reducción de colores.

Detección de patrones en datos sin etiquetar.

Análisis de datos biológicos, como agrupamiento de genes o especies.

## Estructura del repositorio
kmeans-lab/
├── dataset.csv # Datos de clientes
├── kmeans_lab.ipynb # Notebook con el laboratorio completo
└── README.md # Este archivo