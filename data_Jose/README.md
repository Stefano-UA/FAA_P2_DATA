# FAA - Práctica 3 - T1/T2: Wall-Following Robot Navigation (sensor_readings_4)

Autor: Jose H

Fuente: Freire, A. L., Barreto, G. A., Veloso, M., Varela, A. T. (2009).
Wall-Following Robot Navigation Data. UCI Machine Learning Repository.
https://archive.ics.uci.edu/dataset/194/wall+following+robot+navigation+data
Versión utilizada: sensor_readings_4 (4 lecturas de los sensores del robot).

## Archivos
Los cuatro ficheros tienen 5456 muestras, las mismas filas y el mismo orden.

| Fichero      | Atributos | Descripción                                              |
|--------------|-----------|----------------------------------------------------------|
| original.csv | 4         | Copia exacta de sensor_readings_4.data. SIN estandarizar |
| base.csv     | 4         | Los mismos datos ESTANDARIZADOS (media 0, desviación 1)  |
| pca.csv      | 2         | Componentes principales; varianza acumulada 65.19%       |
| ae.csv       | 2         | Atributos latentes del autoencoder (la mitad de 4)       |

## Formato
- Sin cabecera (header=None). Separador: coma. Punto decimal.
- La última columna es la clase (texto): Move-Forward (2205 muestras),
  Sharp-Right-Turn (2097), Slight-Left-Turn (328), Slight-Right-Turn (826).
- Sin valores perdidos. No se balancearon ni eliminaron muestras
  (dataset desbalanceado, MeanIR = 2.861).

## Cómo cargarlos
    table = pd.read_csv("base.csv", header=None)
    X = table.iloc[:, :-1].values
    y = table.iloc[:, -1].values

## Cómo se generaron
- Estandarización: StandardScaler sobre todo el dataset (base.csv). PCA y
  autoencoder se calcularon a partir de esos datos estandarizados.
- PCA: PCA(n_components=0.60, svd_solver="full") -> 2 componentes, 65.19%
  de varianza acumulada.
- Autoencoder: MLPRegressor entrenado con entrada = salida.
  hidden_layer_sizes=(16, 2, 16), activation='relu', max_iter=500,
  random_state=53. Elegido entre 18 combinaciones por MSE de reconstrucción
  en un 20% de las filas (0.0623, datos estandarizados). Los atributos de
  ae.csv son la salida de la capa de 2 neuronas (cuello de botella),
  calculada a mano con los pesos de las dos primeras capas.
- Semilla: 53.

## Aviso
- Los datos son lecturas consecutivas del robot: hay muchas filas casi
  duplicadas. Una partición aleatoria las reparte entre train y test, lo
  que favorece a los métodos más locales (p. ej. kNN con k=1) y puede
  hacer que los resultados sean optimistas.