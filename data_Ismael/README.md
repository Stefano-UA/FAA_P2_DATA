# FAA - Práctica 3 - T1/T2: (Red) Wine Quality
## Ismael Escribano Orts

## Fuente
Cortez, P., Cerdeira, A., Almeida, F., Matos, T., & Reis, J. (2009). Wine Quality [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C56S3T. (Utilizado únicamente `winequality-red.csv`)

## Archivos
Todos los _Datasets_ contienen 1599 muestras.

| Fichero | Atributos | Descripción |
| -- | -- | -- |
| base.csv | 11 | archivo `winequality-red.csv` original |
| pca.csv | 4 | Componentes principales; Varianza acumulada del 68.84%
| autoencoder.csv | 6 | Atributos latentes con parametros: `{'activation': 'relu', 'hidden_layer_sizes': (6,), 'max_iter': 500}`|

## Formato
- Primera línea de cabecera. Separador: <`,`>. Decimal: <`.`>
- Los valores de las clases están en el rango `[3, 8]`, ambos incluidos.
- Los _Datasets_ no están balanceados. (MeanIR de `base.csv` $\approx$ 20.71)