Se han estudiando dos archivos, uno que contiene información de una tabla transaccional, la cual dispone de información acerca de los vuelos realizados en determinado periodo de tiempo, y el otro, contiene información de los aeropuertos, parte de los cuales están nombrados en la tabla de vuelos.

Antes de analizar los archivos en cuestión, a continuación se aprecia la distribución en tipo de datos de ambos archivos. En la tabla 1 y 2 se aprecia la distribución de tipo de datos de cada archivos. 


<table>
<tr><th> Tabla 1: Tipos de datos de Vuelos </th><th> Tabla 2: Tipos de datos de Aeropuertos </th></tr>
<tr><td>

|Columna|Tipo de Dato|
|--------|--------|
|ano              |   int64|
|mes              |   int64|
|origen           |  object|
|destino          |  object|
|tipo_equipo      |  object|
|tipo_vuelo       |  object|
|trafico          |  object|
|empresa          |  object|
|vuelos           | float64|
|sillas           | float64|
|carga_ofrecida   | float64|
|pasajeros        | float64|
|carga_bordo      | float64|

</td><td>

|Columna|Tipo de Dato|
|--------|--------|
|Unnamed: 0           |     int64|
|sigla                |    object|
|iata                 |    object|
|nombre               |    object|
|municipio            |    object|
|departamento         |    object|
|categoria            |    object|
|latitud              |   float64|
|longitud             |   float64|
|propietario          |    object|
|explotador           |    object|
|longitud_pista       |   float64|
|ancho_pista          |   float64|
|pbmo                 |   float64|
|elevacion            |   float64|
|resolucion           |    object|
|fecha_construccion   |    object|
|fecha_vigencia       |    object|
|clase                |    object|
|tipo                 |    object|
|numero_vuelos_origen |   float64|
|gcd_departamento     |     int64|
|gcd_municipio        |     int64|

</td></tr> </table>


Para efectos prácticos, las columnas tipo entero o float se considerarán numéricas y las tipo Object, categóricas. De acuerdo a esto, en la Tabla 3 se sintetizan algunas características relevantes de cada archivo.

|Archivo|Columnas Numéricas|Columnas Categóricas|Total Columnas|Total Filas|Periodo|
|-------------|-------:|-------:|-------:|-------:|-----------------|
|Vuelos       |       7|       6|      13|   67599|[2010-01,2013-12]|
|Aeropuertos  |      10|      13|      23|     292|               NA|

**Tabla 3: Características generales de archivos**

# Variables numéricas

## Vuelos

### Medidas Descriptivas

En la Tabla 4 se aprecian algunas medidas descriptivas de los datos numéricos contenidos en el archivo de vuelos. Es importante mencionar que algunas columnas no ameritan necesariamente un análisis descriptivo al formar parte de una serie de tiempo, en este caso, las variables *ano* y *mes*. Para el resto de columnas, la mediana difiere considerablemente de la media, lo cuál indica que los datos tiene sesgo, además, las desviación estándar es superior a la media, dejando ver que la dispersión de dichos datos es alta. Cabe resaltar que este archivo, y específico esta tabla, es transaccional, por lo que tiene más sentido realizar un perfilamiento de los datos.

|medida|      ano|         mes|    vuelos|    sillas| carga_ofrecida| pasajeros| carga_bordo|
|------|--------:|-----------:|---------:|---------:|--------------:|---------:|-----------:|
|count | 58971.00|    58971.00|  58971.00|  58971.00|       58971.00|  58971.00|    58971.00|
|mean  |  2011.59|        6.68|     14.30|   1142.34|       46609.17|    913.67|     5266.23|
|std   |     1.12|        3.45|     39.28|   4503.97|      229724.80|   3646.08|    22973.75|
|min   |  2010.00|        1.00|      1.00|      0.00|           0.00|      0.00|        0.00|
|25%   |  2011.00|        4.00|      1.00|      0.00|           0.00|      2.00|        0.00|
|50%   |  2012.00|        7.00|      2.00|      0.00|           0.00|      8.00|      105.00|
|75%   |  2013.00|       10.00|      9.00|    240.00|        9000.00|    186.00|     1300.00|
|max   |  2013.00|       12.00|   2004.00|  79925.00|     7229692.00|  65195.00|  1062015.00|

**Tabla 4: Medidas descriptivas de datos numéricos en Vuelos**

### Gráficos

En las Imágenes 1 a 7 se aprecian los histogramas y diagramas de barras de las variables numéricas del archivo *vuelos*. 

<table>
<tr><th> Imagen 1: Barplot, vuelos por año </th><th> Imagen 2: Barplot, vuelos por mes </th></tr>
<tr><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/bar_ano.png)

</td><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/bar_mes.png)

</td></tr> </table>

<table>
<tr><th> Imagen 3: Histograma, frecuencia de vuelos </th><th> Imagen 4: Histograma, frecuencia de sillas </th><th> Imagen 5: Histograma, frecuencia de carga ofrecida </th></tr>
<tr><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/hist_vuelos.png)

</td><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/hist_sillas.png)

</td><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/hist_carga_ofrecida.png)

</td></tr> </table>

<table>
<tr><th> Imagen 6: Histogramas, frecuencia de número de pasajeros </th><th> Imagen 7: Histograma, frecuencia de carga abordo </th></tr>
<tr><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/hist_pasajeros.png)

</td><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/hist_carga_bordo.png)

</td></tr> </table>



## Aeropuertos

### Medidas descriptivas

|medida| Unnamed: 0|   latitud|  longitud| longitud_pista| ancho_pista|      pbmo| elevacion| numero_vuelos_origen| gcd_departamento| gcd_municipio|
|------|----------:|---------:|---------:|--------------:|-----------:|---------:|---------:|--------------------:|----------------:|-------------:|
|count |     292.00|  292.0000|  292.0000|         292.00|      292.00|    237.00|    292.00|               221.00|           292.00|        292.00|
|mean  |     274.26|    5.5433|  -73.2461|         962.45|       17.63|   5683.34|   1073.31|            185576.40|            63.03|      63341.64|
|std   |     248.70|    2.3827|    2.2961|         540.02|       10.36|   9669.19|   1580.86|            312190.20|            27.46|      27463.26|
|min   |       2.00|   -0.7831|  -81.7113|         200.00|       10.00|    400.00|      0.00|                 1.00|             5.00|       5031.00|
|25%   |     108.25|    4.2232|  -74.9224|         700.00|       10.00|   2000.00|    357.00|                51.00|            50.00|      50001.00|
|50%   |     177.00|    5.3072|  -73.0451|         800.00|       15.00|   2000.00|    597.00|              5850.00|            73.00|      73275.00|
|75%   |     353.00|    6.8223|  -71.6094|        1200.00|       20.00|   4500.00|    870.00|            240331.00|            85.00|      85250.00|
|max   |     862.00|   13.3572|  -67.0776|        3800.00|       75.00|  63196.00|   9740.00|           1804153.00|            99.00|      99773.00|

**Tabla 5: Medidas descriptivas de datos numéricos de Aeropuertos** 

### Gráficos

En las imágenes 8 a 14 se muestran los histogramas de las variables numéricas de del archivo de *Aeropuertos*.

* latitud: Aparentemente sigue el comportamiento de una función *normal*.
* longitud: Aparentemente sigue el comportamiento de una función *beta* o *weibull*.
* longitud de pista: Parece tener un comportamiento errático, no sigue el de una función específica.
* ancho de pista: Parece tener un comportamiento errático, no sigue el de una función específica.
* peso bruto máximo operacional: Aparentemente sigue el comportamiento de una función *gamma* o *lognormal*.
* elevación: Aparentemente sigue el comportamiento de una función *gamma*.
* vuelos: Aparentemente sigue el comportamiento de una función *exponencial*.

<table>
<tr><th> Imagen 8: Histograma, frecuencia de latitudes de Aeropuertos </th><th> Imagen 9: Histograma, frecuencia de longitudes de aeropuertos </th><th> Imagen 10: Histograma, frecuencia de longitud de pista </th><th> Imagen 11: Histograma, frecuencia de ancho de pista </th></tr>
<tr><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/hist_latitud.png)

</td><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/hist_longitud.png)

</td><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/hist_longitud_pista.png)

</td><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/hist_ancho_pista.png)

</td></tr> </table>


<table>
<tr><th> Imagen 12: Histograma, frecuencia de peso bruto máximo operacional </th><th> Imagen 13: Histograma, frecuencia de elevaciones de aeropuertos </th><th> Imagen 14: Histograma, frecuencia de número de vuelos </th></tr>
<tr><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/hist_pbmo.png)

</td><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/hist_elevacion.png)

</td><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/hist_numero_vuelos_origen.png)

</td></tr> </table>

# Variables Categóricas

## Vuelos 

En la Tabla 6 se aprecian cifras relevantes de las variables categóricas de la tabla de *vuelos*. Note que la variables tienen valores únicos superiores a 10, a excepción de la variable *tráfico*. Es por eso que dichas variables se han graficado en barplots únicamente con el top 10 (imagen 15 a 19).

| a      | origen | destino | tipo_equipo | tipo_vuelo | trafico |     empresa |
|--------|-------:|--------:|------------:|-----------:|--------:|------------:|
| count  |  67599 |   67599 |       67599 |      67599 |   66705 |       67599 |
| unique |    111 |     110 |          94 |          4 |       1 |          71 |
| top    |    BOG |     BOG |        B190 |          T |       N | SEARCA S.A. |
| freq   |  18257 |   18161 |        6262 |      41371 |   66705 |        8522 |

**Tabla 6: sumario de variables categóricas de vuelos**

<table>
<tr><th> Imagen 15: Barplot, vuelos por destino </th><th> Imagen 16: Barplot, vuelos por empresa </th><th> Imagen 17: Barplot, vuelos por origen </th></tr>
<tr><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/vue_bar_destino.png)

</td><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/vue_bar_empresa.png)

</td><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/vue_bar_origen.png)

</td></tr> </table>

<table>
<tr><th> Imagen 18: Barplot, vuelos por tipo de equipo </th><th> Imagen 19: Barplot, vuelos por tipo de vuelo </th></tr>
<tr><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/vue_bar_tipo_equipo.png)

</td><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/vue_bar_tipo_vuelo.png)

</td></tr> </table>

## Aeropuertos

En la Tabla 7 se aprecian cifras relevantes de las variables categóricas de la tabla de *aeropuertos*. Note que la variables tienen valores únicos superiores a 10, a excepción de la variable *categoria*. Es por eso que dichas variables se han graficado en barplots únicamente con el top 10 (imagen 19 a 27).

|        | sigla | iata |     nombre |      municipio | departamento | categoria | propietario | explotador | resolucion | fecha_construccion | fecha_vigencia | clase |       tipo |
|--------|------:|-----:|-----------:|---------------:|-------------:|----------:|------------:|-----------:|-----------:|-------------------:|---------------:|------:|-----------:|
| count  |   292 |   83 |        292 |            292 |          292 |       292 |         289 |        292 |        286 |                292 |             71 |   292 |        292 |
| unique |   212 |   61 |        206 |            122 |           30 |         4 |         120 |        103 |        165 |                194 |             55 |    15 |          4 |
| top    |   CUC |  CUC | LAS FLORES | Paz de Ariporo |     Casanare | Aeródromo |   AEROCIVIL |  AEROCIVIL |   4541,000 |         1987-02-02 |     2016-11-07 |    1A | Fumigación |
| freq   |     3 |    3 |          3 |             21 |           82 |       231 |          76 |         60 |         14 |                 14 |              8 |   173 |         94 |

**Tabla 7: sumario de variables categóricas de aeropuertos**


<table>
<tr><th> Imagen 20: Barplot, aeropuertos por categoria </th><th> Imagen 21: aeropuertos por clase </th><th> Imagen 22: aeropuertos por departamento </th></tr>
<tr><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/aer_bar_categoria.png)

</td><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/aer_bar_clase.png)

</td><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/aer_bar_departamento.png)

</td></tr> </table>


<table>
<tr><th> Imagen 23: Barplot, aeropuertos por explotador </th><th> Imagen 24: Barplot, aeropuertos por municipio </th><th> Imagen 25: Barplot, aeropuertos por propietario </th></tr>
<tr><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/aer_bar_explotador.png)

</td><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/aer_bar_municipio.png)

</td><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/aer_bar_propietario.png)

</td></tr> </table>

<table>
<tr><th> Imagen 26: Barplot, aeropuertos por resolución </th><th> Imagen 27: Barplot, aeropuertos por tipo </th></tr>
<tr><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/aer_bar_resolucion.png)

</td><td>

![](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/aer_bar_tipo.png)

</td></tr> </table>