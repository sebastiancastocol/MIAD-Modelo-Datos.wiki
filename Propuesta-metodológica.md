Cómo se aprecia en la figura 1, Seis etapas en total se plantearon como propuesta para solventar el proceso de análisis sobre los datos proporcionados por *Infraestructura Visible*.

Figura 1
![Infraestructura de Datos Propuesta](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/infraestructura.png)

A continuación una breve descripción de cada etapa.

# Data Source

En total, tres archivos fueron usados para construir el análisis de los datos:

* **aeropuertosEtapa3 (csv)** 
* **vuelosEtapa3 (csv)** 
* **pib (xls)** 

Los dos archivos *csv* fueron provistos por el solicitante del estudio (*Infraestructura Visible*), el otro archivo fue obtenido del sitio web del [*Departamento Administrativo Nacional de Estadística (DANE)*](https://www.dane.gov.co/index.php/estadisticas-por-tema/cuentas-nacionales/cuentas-nacionales-departamentales), responsable de la planificación, compilación, análisis y difusión de las estadísticas oficiales de Colombia. Este último archivo fue buscado y seleccionado con el fin de lograr hallar una variable explicativa para la cantidad de vuelos, pasajeros y carga, de manera que el alcance del análisis aumentara. Las tres fuentes de datos se descargaron y se usaron de manera local como inicio de los procesos para el análisis.

# ETL

Una vez los datos descargados y locales, se procede a realizar la carga en un área temporal, en este caso, en el ambiente de Python. A continuación las librerías usadas para el proceso de ETL:

> from pyspark.sql import SparkSession, DataFrame

> from pyspark.sql import functions as f

> from pyspark import SparkContext, SparkConf, SQLContext

> from pyspark.sql.types import StructType,StructField, StringType, IntegerType

> from pyspark.sql.types import FloatType

> from pyspark.sql.window import Window

> from pyspark.sql.functions import row_number,lit, lead, lag, regexp_replace, array, col, explode, struct

> from typing import Iterable


