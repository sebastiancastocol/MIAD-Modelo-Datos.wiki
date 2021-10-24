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

|Archivo|Columnas Numéricas|Columnas Categóricas|Total Columnas|Total Filas|
|-------------|-------:|-------:|-------:|-------:|
|Vuelos       |       7|       6|      13|   67599|
|Aeropuertos  |      10|      13|      23|     292|

**Tabla 3: Características generales de archivos**

# Variables numéricas

## Vuelos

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

