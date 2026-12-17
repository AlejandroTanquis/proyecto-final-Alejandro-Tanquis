# Analisis comparativo del mercado de alquileres en Argentina

## Descripcion del proyecto

Este proyecto analiza el mercado de alquileres en Argentina para identificar diferencias de precios entre distintas ubicaciones y comparar los valores de alquiler de casas y departamentos.

El objetivo es obtener informacion que permita comprender mejor las variaciones de precios dentro del mercado inmobiliario Argentino.

## Objetivos del analisis

El proyecto busca responder las siguientes preguntas:

1. ¿Que diferencias existen en los precios de alquiler entre las principales ubicaciones de Argentina?
2. ¿Que ubicaciones presentan los precios de alquiler mas altos y mas bajos?
3. ¿Que diferencias existen entre los precios de alquiler de casas y departamentos?

## Dataset

Se utilizo un conjunto de datos de publicaciones inmobiliarias que contiene informacion sobre propiedades en alquiler y venta en Argentina y otros paises dentro del año 2019-2020.

Este dataset fue descargado mediante la web de www.kaggle.com

El link por el que fue descargado el dataset que analizamos fue https://www.kaggle.com/datasets/alejandroczernikier/properati-argentina-dataset/data

Tambien fue añadido a mi perfil de kaggle https://www.kaggle.com/datasets/alejandrotanquis/mercado-inmobiliario-de-argentina

Para este analisis se seleccionaron publicaciones que cumplen con los siguientes criterios:

- Operacion: alquiler.
- Pais: Argentina.
- Moneda: pesos argentinos (ARS).
- Periodo: mensual.
- Ubicaciones con al menos 400 publicaciones.

Despues de aplicar los filtros, se trabajo con **68.282 publicaciones correspondientes a 12 ubicaciones**.

## Metodologia

El analisis se realizo utilizando Python y las siguientes etapas:

1. Carga y exploracion inicial del dataset.
2. Limpieza y filtrado de los datos.
3. Seleccion de publicaciones de alquiler mensual en pesos argentinos.
4. Calculo de medidas estadisticas: promedio, mediana y cantidad de publicaciones.
5. Comparacion de precios entre ubicaciones.
6. Comparacion de precios entre casas y departamentos.
7. Analisis de la relacion entre superficie total y precio.
8. Elaboracion de visualizaciones e interpretacion de resultados.

## Principales hallazgos

- Buenos Aires Costa Atlantica presento el precio mediano mas alto: **$35.000**.
- Entre Rios presento el precio mediano mas bajo: **$9.500**.
- La diferencia entre ambas ubicaciones fue de $25.500.
- Las casas registraron un precio mediano de $30.000, mientras que los departamentos registraron $15.000.

## Librerias y tecnologias utilizadas

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Como ejecutar el proyecto

1. Clonar o descargar este repositorio.
2. Instalar Python y Jupyter Notebook.
3. Instalar las librerias necesarias
4. Colocar el archivo CSV (entrenamiento.csv) del dataset en la ubicacion indicada en el notebook.
5. Abrir el notebook `analisis_inmobiliario.ipynb`.
6. Ejecutar las celdas en orden.

## Estructura del proyecto

```
├── README.md
├── analisis_inmobiliario.ipynb
├── data/
│   └── entrenamiento.csv
├── Images/
│   ├── precio_mediano_ubicacion.png
│   ├── precio_mediano_casas_vs_departamentos.png
│   └── ...
└── presentacion/
    └── Presentacion_mercado_alquileres_Argentina.pptx
```

## Conclusion

El analisis permite observar diferencias importantes en los precios de alquiler segun la ubicacion y el tipo de propiedad. Los resultados muestran la importancia de considerar estas caracteristicas al comparar valores dentro del mercado inmobiliario argentino.