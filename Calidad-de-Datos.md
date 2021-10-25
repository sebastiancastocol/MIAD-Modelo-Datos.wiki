# Vuelos

En las Imágenes 1 a 7 se aprecian los histogramas y diagramas de barras de las variables numéricas del archivo *vuelos*. Los histogramas no evidencian que existan aoutliers, a pesar de que al usar el método de las 3 desviaciones estándar se logra encontrar, por ejemplo en el caso de las sillas, 12145 outliers. Por otro lado, existe en todos los histogramas una acumulación de los datos en el primer intervalo, lo cual abre la posibilidad, y solo la posibilidad, a que existan valores errados. Existen 12863 datos en los que los vuelos no dispones de sillas (valor = 0.0) pero si tienen pasajeros (valor > 0.0). La variable *trafico* tiene 894 registros incompletos (nan). La variable *empresa* tiene 427 registros en los que el valor es *no figura*, dejando sin algún criterio para asignar un valor a dichas filas. Existen 2705 registros con carga ofrecida igual a o y carga a bordo positiva, indicando un claro error de los datos. Un total de 4016 registros de la variable *sillas* no tiene información, 3482 registros de la variable *pasajeros* no dispone de información. Finalmente, no todos orígenes y destinos tienen su correspondiente registro en la tabla de aeropuertos, así que la tabla de aeropuertos está incompleta. 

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

# Aeropuertos

En las imágenes 8 a 14 se muestran los histogramas de las variables numéricas de del archivo de *Aeropuertos*. Las distribuciones de los datos no permiten identificar la existencia clara de outliers. Se halló que a pesar de ser aparentemente una tabla paramétrica, existen aeropuertos con más de un registro, esto a razón de la fecha de construcción, dejando sin criterio claro la eliminación de parte de los registros aparentemente dobles.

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
