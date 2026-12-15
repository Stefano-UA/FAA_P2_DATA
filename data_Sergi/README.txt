FAA - Practica 3 - T1/T2: Car Evaluation
Fuente: Bohanec, M. (1988). Car Evaluation [Dataset]. UCI Machine Learning Repository.
https://doi.org/10.24432/C5JP48 - CC BY 4.0. Adaptacion numerica del dataset UCI.
https://archive.ics.uci.edu/dataset/19/car+evaluation

car_original.csv: 1728 muestras y 6 atributos ordinales, sin estandarizar.
car_pca.csv: 1728 muestras y 4 componentes; varianza acumulada 66.67%.
car_autoencoder.csv: 1728 muestras y 3 atributos latentes.
Todos los archivos contienen la columna objetivo Class al final (unacc, acc, good, vgood).
Mismas filas y mismo orden. Semilla: 3. No se balancearon ni eliminaron muestras.

Codificacion ordinal: {'buying': {'low': 0, 'med': 1, 'high': 2, 'vhigh': 3}, 'maint': {'low': 0, 'med': 1, 'high': 2, 'vhigh': 3}, 'doors': {'2': 0, '3': 1, '4': 2, '5more': 3}, 'persons': {'2': 0, '4': 1, 'more': 2}, 'lug_boot': {'small': 0, 'med': 1, 'big': 2}, 'safety': {'low': 0, 'med': 1, 'high': 2}}
PCA y autoencoder: StandardScaler previo.
Autoencoder: {'hidden_layer_sizes': (8, 3, 8), 'activation': 'relu', 'max_iter': 700}; MSE de validacion 0.438355.
Los CSV reducidos se ajustaron sobre el conjunto completo para el intercambio T2.
Para una evaluacion inductiva sin fuga de informacion en T3, usar el original y volver
 a ajustar el escalador y las reducciones dentro de cada fold, sin usar el test.
