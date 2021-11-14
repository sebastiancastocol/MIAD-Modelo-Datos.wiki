# Proceso de Análisis OLAP

Antes de iniciar el proceso para la generación del análisis OLAP, era crucial generar una base de datos completa y correcta que permitiese realizar un análisis oportuno y efectivo. Es por esto que la primera parte del trabajo fue dedicada a agregar unas serie de pasos que permitiese contar con una mejor base de datos. Entre otras cosas, fue agregada la tabla *calendario*, la cual permite relacionar las fechas en las tablas. Una vez mejorado el proceso de *ETL*, se continuó con los siguientes pasos:

1. *Creación de proyecto de análisis multidimensional en Microsoft Visual Studio*. 
2. *Configuración de fuente de datos*: Inicialmente se tuvieron ciertos problemas en este paso, por un lado, el nombre del servidor que se usaba era el *DOMAIN* del computador, sin embargo, el valor correcto era *localhost*. Además, era necesario crear la conexión abriendo *Microsoft Visual Studio* como administrador.
3. *Configuración de vista de fuente de datos*: El único reto o problema en esta parte fue a la hora de implementar la vista, puesto que al final del proceso se solicita la contraseña del usuario de windows, pero el computador no estaba configurado con contraseña, y no fue sino hasta realizar esta configuración que fue posible avanzar.
4. *Creación de dimensiones*: Se creó una a una cada dimensión. Si bien, no eran necesarias varias dimensiones para el análisis OLAP, se cargaron todas las tablas el modelo de análisis.
5. *Creación de Cubo*: Se creó un solo cubo, basado la tabla *vuelos*. 
6. *Despliegue de modelo*: Fue en esta instancia en la que se pudo verificar que la única forma de generar correctamente el proyecto y por ende el despliegue del mismo era elaborar cada paso del 1 al 6 corriendo *Microsoft Visual Studio* como administrador, por lo que al llegar a esta instancia, el proyecto se volvió a crear desde cero.
7. *Cargue de cubo OLAP en Microsoft Excel*: El mayor reto fue detectar que para poder realizar el cargue de información en Excel, era necesario también abrir este programa como administrador. Una vez hecho esto, el cubo se logró cargar correctamente.

El mayor reto en el desarrollo del análisis OLAP, y el cuál terminó inconcluso, fue el de lograr generar una fórmula *MDX* que permitiera calcular la cantidad cada medida del modelo considerando la aparición de un aeropuerto en origen o destino. No se halló información consistente y efectiva, que permitiera generar una medida capaz de modelar a cada dimensión, origen y destino, como uno solo bajo un *OR*, es decir, por ejemplo, que si existen solo dos vuelos, uno BOG - SMR (100 pasajeros) y otro CUC - BOG (50 pasajeros), el modelo arrojara 150 pasajeros de BOG, 100 de SMR y 50 e CUC. A pesar de conocer fórmulas en este lenguaje, incluso se usó una, la fórmula *DIVIDE*, no fue posible realizar este análisis en una sola tabla, y se tuvo que tomar la decisión de recurrir a generar una tabla para el análisis de los aeropuertos como orígenes, y otra como destinos, puesto que la búsqueda de una fórmula acarrearía más tiempo y esto no era viable.

Para concluir, Santa Marta tiene e aeropuerto con mayor aprovechamiento tanto como destino cómo con origen. El aeropuerto *El Dorado* tiene una participación del 47% de los pasajeros transportador (Origen - Destino), con un 79% de aprovechamiento, por lo que si se quiere aumentar dicha cifra, es esta ciudad la que se debe analizar con mayor detenimiento. 

# Cumplimiento de Objetivos

Se escogió elaborar el primer análisis solicitado por el cliente. A continuación la descripción del requerimiento:

* *Análisis del tráfico de pasajeros aéreos en los aeropuertos de Colombia. Esto incluye Número de pasajeros transportados, desaprovechamiento, cantidad de pasajeros entrantes y salientes, entre otros análisis*

El único requerimiento que no se cumplió fue el de el número de pasajeros transportados, el cual no se generó directamente en una única tabla, la información está desagregada en dos, una por origen y otra por destino. 

![Destino](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/semana5-Destino.PNG)
Imagen 1

![Destino](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/semana5-Origen.PNG)
Imagen 2

En las imágenes 1 y 2 se aprecian los respectivos análisis OLAP en las dos tablas mencionadas. Asumiendo que el estudio se realiza a la AeroCivil, el estudio soporta los objetivos del estudio, puesto que le permite a la entidad nacional que rige los aeropuertos en Colombia tener información sucinta sobre las circulación de pasajeros, la cantidad de vuelos y el aprovechamiento de los vuelos en lo que a pasajeros concierne. Por otro lado, el análisis le permite ver rápidamente cuáles son los aeropuertos con mejor y menor aprovechamiento, permitiéndole tomar decisiones sobre, por ejemplo, las frecuencias de los vuelos, intensificación de medidas que promuevan destinos de baja frecuencia, entre otros. 

# Posibles medidas a partir del análisis OLAP

Si bien son varias las medidas de mejora que se pueden tomar a partir del análisis, se evidenciarán dos.

1. Disminuir las frecuencias o los tamaños de los aviones en loas aeropuertos *Tres de Mayo* de *Puerto Asís* y *Vanguardia* de *Villavicencio*.
2. Dado que el *Aeropuerto el Dorado* es el que más personas mueve, con el fin de aumentar el 79% global de aprovechamiento que tienen los vuelos, verificar la necesidad de modificar frecuencias de vuelos a las ciudades principales (Palmira, Montería, Cartagena de Indias, San Andrés, Cúcuta y Santa Marta).

# Otro Análisis OLAP a partir de los datos.

Los datos permiten contienen el código del tipo de avión que realizó el vuelo, por lo que sería posible buscar la capacidad real de dichos aviones medida en pasajeros, y contrastar si el avión escogido para dichos vuelos debió ser uno con menor capacidad, de manera que el aprovechamiento se lograra aumentar.