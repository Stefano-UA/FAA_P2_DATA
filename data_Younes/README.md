# FAA - Práctica 3 - T1/T2: Statlog (Landsat Satellite)
## Younes Laihi

## Fuente
Srinivasan, A. (1993). Statlog (Landsat Satellite) [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C55887. (Licencia CC BY 4.0)

## Descripción
Cada muestra es un cuadrado de 3x3 píxeles de una imagen de satélite. El objetivo es predecir el tipo de suelo del píxel central.

## Archivos
Todos los _Datasets_ contienen 6435 muestras, en el mismo orden, y la clase en la última columna (`Clase`).

| Fichero | Atributos | Descripción |
| -- | -- | -- |
| landsat_original.csv | 36 | _Dataset_ original, sin escalar |
| landsat_pca.csv | 2 | Componentes principales; Varianza acumulada del 85.24% |
| landsat_autoencoder.csv | 18 | Atributos latentes con parámetros: `{'activation': 'tanh', 'hidden_layer_sizes': [...], 'max_iter': [...]}` |

PCA y Autoencoder se han obtenido a partir de los datos estandarizados (media 0 y desviación típica 1).

## Columnas
En `landsat_original.csv` hay 9 píxeles x 4 bandas = 36 columnas, con valores enteros entre 0 y 255 (0 = negro, 255 = blanco).

Los píxeles van de izquierda a derecha y de arriba abajo, con 4 columnas seguidas por píxel:

| Columnas | Píxel | Columnas | Píxel | Columnas | Píxel |
| -- | -- | -- | -- | -- | -- |
| 0-3 | Superior izquierdo | 4-7 | Superior central | 8-11 | Superior derecho |
| 12-15 | Central izquierdo | **16-19** | **Central** | 20-23 | Central derecho |
| 24-27 | Inferior izquierdo | 28-31 | Inferior central | 32-35 | Inferior derecho |

Las 4 columnas de cada píxel son sus bandas espectrales: dos visibles (aproximadamente verde y roja) y dos del infrarrojo cercano.

En `landsat_pca.csv` y `landsat_autoencoder.csv` las columnas son combinaciones de las originales y no tienen un significado directo.

## Clases
| Clase | Código en UCI | Significado | Muestras |
| -- | -- | -- | -- |
| 0 | 1 | Suelo rojo | 1533 |
| 1 | 2 | Algodón | 703 |
| 2 | 3 | Suelo gris | 1358 |
| 3 | 4 | Suelo gris húmedo | 626 |
| 4 | 5 | Suelo con rastrojo | 707 |
| 5 | 7 | Suelo gris muy húmedo | 1508 |

El código 6 de UCI (mezcla de suelos) no tiene ninguna muestra.

## Formato
- Primera línea de cabecera. Separador: <`,`>. Decimal: <`.`>
- Los valores de las clases están en el rango `[0, 5]`, ambos incluidos.
- No hay valores nulos.
- Los _Datasets_ no están balanceados. (MeanIR $\approx$ 1.66)
