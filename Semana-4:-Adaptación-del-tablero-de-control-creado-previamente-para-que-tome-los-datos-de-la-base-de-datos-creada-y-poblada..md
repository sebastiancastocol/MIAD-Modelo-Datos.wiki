# Acerca del Tablero

Fue necesario recurrir a la limpieza de parte de los datos para poder realizar lo análisis escogidos. La información fue cargada de la nueva base de datos almacenada en un servidor local por medio de *Microsoft SQL Server Management Studio*.Se analizaron tres métricas:

1. Pasajeros por mes: En este caso, fue necesario generar una nueva columna concatenando el año y el mes de cada registro, y poniendo por defecto el día 1 para cada registro. En el reporte, fue necesario indicar al programar que se quería graficar solo año y mes de manera que se pudiera tener un gráfico en la escala deseable. Se quitaron reemplazaron los valores *nan* por *null* para que el programa no los colocara como errores. La tendencia de esta gráfica es de crecimiento.

2. Carga por mes: El procedimiento fue similar al de pasajeros por mes. En este caso, no se evidenció una tendencia marcada de los datos, parece un comportamiento más errático.

3. Se discriminó la gráfica de pasajeros por mes de acuerdo a los departamentos por origen y destino. Fue necesario realizar una relación entre ambas tablas, pero esto se realizó después de quitar los valores duplicados de la tabla de aeropuertos.

# Archivo de Power BI

En el siguiente link se puede descargar el archivo *.pbix* para *Power BI*. 

* [Archivo Power BI](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/tableroSem4.pbix)

# Tablero de control

En la imagen 1 se puede apreciar el tablero de control propuesto.

* ![Tablero Semana 4](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/tableroSem4.PNG)
Imagen 1: Tablero de Control

