# Proyecto-Reconocimiento-de-Patrones

Hola profesor,

Hice 2 notebooks para la competencia de Soil Grain Size Prediction. En el primero (Soil grain size - Random forest.ipynb) se hizo la exploracion y analisis de datos, y compare modelos de KNN, Ridge y Random Forest, todos con y sin PCA, para finalmente decidirme por hacer hyperparameter tuning con el modelo de random forest. Los modelos fueron entrenados con caracteristicas extraidas de las fotografias. Sin embargo, al entregar el notebook a la competicion me dio un score de 80 EMD, lo cual me hubiera puesto en el lugar 800 de 1022 del leaderboard.

Por lo tanto decidi investigar los notebooks publicos del leaderboard para adquirir mas informacion, principalmente que las fotos del set de prueba tienen muchos mas pixeles por milimetro que las del set de entrenamiento, ademas que las fotos del test set son casi todas arenas finas, cuando las del training set son en su mayoria particulas cohesivas, que pueden parecer rocas para nuestro modelo.

El segundo notebook, a manera de experimento, contiene la implementacion de un modelo preentrenado, GRAI3, que es usado para la prediccion de distribuciones granulometricas. Con este se consiguio un EMD de 12 al entregar en notebook en Kaggle.
