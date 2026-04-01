
Probé el modelo con una imagen de un elefante. El modelo predijo correctamente que era un elefante con un nivel de confianza alto. Me sorprendió porque el modelo nunca vio esa imagen específicamente, pero igual pudo reconocer el objeto basándose en lo que aprendió antes.

## Parámetros congelados vs entrenables

En el laboratorio, se congelaron las capas del modelo base usando `base.trainable = False`. Esto significa que la mayoría de los parámetros (más de 3 millones) no se modifican. Solo se entrenan las capas nuevas que agregamos al final, que representan una pequeña parte del total (menos del 5%). Esto ayuda a evitar perder el conocimiento previo del modelo.

## Aplicación potencial

Una aplicación interesante de Transfer Learning sería en el área de salud, por ejemplo para detectar enfermedades en radiografías. Como no siempre hay muchos datos disponibles, se puede usar un modelo pre-entrenado y adaptarlo para identificar patrones específicos en imágenes médicas.

## Dataset recolectado

En la tarea anterior recolecté un dataset de precios de alquileres en distintas zonas de la ciudad. Incluye columnas como zona, tamaño en metros cuadrados, número de habitaciones y precio mensual. Este dataset puede servir para hacer análisis de precios o incluso entrenar un modelo de predicción en el futuro.

## Tu opinión

Lo que más me sorprendió fue que un modelo ya entrenado pueda adaptarse tan rápido a otro problema sin necesidad de tantos datos. También me llamó la atención lo eficiente que es MobileNetV2, considerando la cantidad de parámetros que tiene. Creo que es una herramienta muy potente para resolver problemas reales de manera práctica.
🚀 SOLO TE FALTA
