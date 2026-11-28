# Segmentación de Clientes con Clustering — Online Retail

## Objetivo

Aplicar técnicas de aprendizaje no supervisado para segmentar clientes de una tienda online según su comportamiento de compra, con el fin de mejorar la efectividad de campañas de marketing personalizadas.

## Dataset

- **Fuente:** UCI Machine Learning Repository — Online Retail Dataset
- **Registros:** 541,909 transacciones entre diciembre 2010 y diciembre 2011
- **Variables:** InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country

## Metodología

### 1. Preparación de los datos
- Eliminación de valores nulos y transacciones con cantidades o precios negativos
- Construcción de variables RFM (Recency, Frequency, Monetary) por cliente
- Eliminación de outliers por percentil 99
- Estandarización de variables con StandardScaler

### 2. Modelos evaluados

Se compararon tres algoritmos de clustering:

| Modelo | Descripción |
|--------|-------------|
| **K-Means** | Clusters esféricos, simple e interpretable |
| **DBSCAN** | Detección de outliers automática, clusters de densidad variable |
| **GMM (Gaussian Mixture Models)** | Clusters elípticos con asignación probabilística |

Para K-Means se determinó el número óptimo de clusters mediante el **Método del Codo (Elbow)** y el **Silhouette Score**, seleccionando **k = 4**.

### 3. Resultados (K-Means — modelo seleccionado)

| Cluster | Recency | Frequency | Monetary | Nº Clientes | Perfil |
|---------|---------|-----------|----------|-------------|--------|
| 0 | 244 días | 1.5 | €443 | 998 | Clientes inactivos |
| 1 | 49 días | 2.5 | €784 | 2,393 | Clientes moderadamente activos |
| 2 | 26 días | 8.3 | €3,186 | 701 | Clientes leales |
| 3 | 13 días | 17.9 | €9,221 | 142 | Clientes VIP |

### 4. Recomendaciones por segmento

- **Inactivos:** Campañas de reactivación con descuentos de regreso
- **Moderados:** Promociones estándar, refuerzo de relación
- **Leales:** Programas de fidelización e incentivos
- **VIP:** Trato preferencial, acceso exclusivo, beneficios premium

## Conclusiones

- **K-Means** ofrece la segmentación más clara y accionable desde el punto de vista del negocio
- **DBSCAN** no fue adecuado: identificó un solo cluster con 31 outliers
- **GMM** logra resultados similares a K-Means con mayor flexibilidad, útil cuando los segmentos se solapan

## Tecnologías utilizadas

- Python · pandas · numpy · scikit-learn
- KMeans · DBSCAN · GaussianMixture · PCA
- matplotlib · seaborn

## Autora

Roxana Siu Loo — [linkedin.com/in/roxana-siu-loo](https://linkedin.com/in/roxana-siu-loo)
