# Nuevas Fuentes de Datos

La búsqueda de nuevas fuentes de datos se realizó bajo la premisa de lograr obtener variables explicativas para la cantidad de vuelos, pasajeros y carga transportada en el periodo de tiempo de los datos iniciales de estudio. Los datos se buscaron en proveedores de información directa o indirecta con una alta confianza, como universidades y entes gubernamentales. Por otra parte, se búsqueda también se basó en hallar características no contempladas de la relación Departamento - Año de cada vuelo y aeropuerto. A continuación las tres fuentes candidatas y algo de información de dichas fuentes.

1. **Índices socioeconómicos históricos**: Datos consignados acerca de características de los departamentos de Colombia mes a mes. Un total de 269 características de diversas tipologías se denotan en los datos. A continuación algunos temas descritos en las columnas de los datos:
    * Población total.
    * Densidad poblacional.
    * Población por grupos de edad y género.
    * Población e áreas urbanas y rurales.
    * Cobertura de servicios públicos.
    * Cobertura de educación.
    * Tasa de analfabetismo.
    * Resultados de pruebas saber.
    * Afiliados a régimen contributivo y subsidiado.
    * Tasas de fecundidad y mortalidad.
    * Cifras sobre nacidos vivos.
    * Cobertura de vacunación.
    * Cifras de violencia, hurto y homicidios.
    * Cifras de ingresos totales y per cápita.
    * Desempeños fiscales.
    * Inversiones.
    * Cifras de PIB total y por grupos económicos.
    * Incidencia de pobreza.
    * Avalúos catastrales.

    1. *Fuente*: Los datos fueron obtenidos de la sitio web de [*Infraestructura Visible*](https://www.infraestructuravisible.org/datos). Allí, ellos mismos se describen cómo:

    > *una iniciativa sin ánimo de lucro de la Universidad de Los Andes que tiene como objetivo recolectar, analizar y centralizar información de diferentes entes gubernamentales sobre la infraestructura actual y futura del país. En este sitio encontrará noticias, columnas de opinión, documentos legales, reportes técnicos e información sobre diferentes sectores. Adicionalmente, el sitio cuenta con herramientas de análisis de datos que le permitirán al usuario acceder a la información para crear reportes, y descargarlos libremente, según sus intereses particulares. Toda la información que encontrará en este sitio se puede descargar gratuitamente.*

    Infraestructura Visible es una fuente de datos secundaria, a su vez, estados datos proporcionados son obtenidos de [*TerriData*](https://terridata.dnp.gov.co/index-app.html#/descargas), una iniciativa que pretende promover el uso de indicadores estandarizados que den cuenta de los resultados en diversas dimensiones en las entidades territoriales y que está asociada a el *Departamento Nacional de Planeación*.

    2. *Potencial de los datos*: Con estos datos se podría hacer un modelo de regresión lineal muy completo para intentar predecir el comportamientos de los vuelos a partir de variables demográficas. Las medidas de proporción tomarían mayor relevancia para dicho estudio, puesto que las económicas no tienen indicaciones expresas de estar en valores constantes a base de algún año, y sin tener dicha certeza, cualquier estudio que se haga pierde relevancia. Básicamente, todas las variables mencionadas en la descripción de los datos podrían contrastarse para verificar matemáticamente o gráficamente la relación con el número de viajes, pasajeros y carga.

    3. *Características Generales*:
        * *Registros*: 165.852
        * *Filas*: 612
        * *Columnas*: 271
        * *Registros en blanco*: 77.007
    4. *Frecuencia*: Actualización anual.
    5. *Confiabilidad*: Fuente secundaria, los cuáles obtiene los datos de otra fuente no primaria consolidadora.
    6. *Rango fechas*: [2003,2020].
    7. *Granularidad*: Un dato por característica demográfica medida por año y por departamento.

2. **PIB anual por departamento**: Información histórica que relaciona año, departamento y PIB (Producto Interno Bruto) en valores constantes a base 2015. A continuación las columnas o características consideradas en los datos:

    * Año.
    * Departamento.
    * PIB constante.
    * Código divipola del departamento.

    1. *Fuente*: Los datos fueron obtenidos de la sitio web del [*Departamento Administrativo Nacional de Estadística (DANE)*](https://www.dane.gov.co/index.php/estadisticas-por-tema/cuentas-nacionales/cuentas-nacionales-departamentales), responsable de la planificación, compilación, análisis y difusión de las estadísticas oficiales de Colombia.

    2. *Potencial de los datos*: Con estos datos sería posible encontrar año a año, una posible relación entre el PIB por departamento y la cantidad de vuelos, número de pasajeros y carga transportada, todo esto partiendo seguramente de la relación del origen de los vuelos con esta nueva data, y no con el destino.

    3. *Características Generales*:
        * *Registros*: 3936
        * *Filas*: 984
        * *Columnas*: 4
        * *Registros en blanco*: 0
    4. *Frecuencia*: Actualización anual.
    5. *Confiabilidad*: Si bien no es la entidad que directamente administra la economía del país y su información, se puede considerar una fuente primaria de información, esto a razón de ser ente responsable de las estadísticas oficiales de Colombia.
    6. *Rango fechas*: [1980,2020].
    7. *Granularidad*: Un dato de PIB  constante por año y departamento.

3. **Tasa de Ocupación**: Información histórica que relaciona año, departamento y tasa de ocupación, es decir, la porción de la población colombiana con trabajo. A continuación las columnas o características consideradas en los datos:

    * Año.
    * Departamento.
    * Tasa de ocupación.
    * Periodicidad.

    1. *Fuente*: Los datos fueron obtenidos de la sitio web del [*Ministerio de Trabajo*](http://filco.mintrabajo.gov.co/FILCO/faces/indicadores.jsf?nombre=Tasa+de+ocupacion&ind=96), responsable de formular, implementar y orientar la política laboral y las relaciones laborales para estimular el crecimiento del empleo a través de programas de generación de empleo. También se encarga de los derechos laborales, las pensiones y la seguridad y salud ocupacional en Colombia.

    2. *Potencial de los datos*: Con estos datos sería posible encontrar año a año, una posible relación entre el Tasa de Ocupación por departamento y el número de pasajeros, todo esto partiendo seguramente de la relación del origen de los vuelos con esta nueva data, y no con el destino.

    3. *Características Generales*:
        * *Registros*: 1248
        * *Filas*: 312
        * *Columnas*: 4
        * *Registros en blanco*: 0
    4. *Frecuencia*: Actualización anual.
    5. *Confiabilidad*: Fuente primaria, es la entidad que responsable de dicha temática en Colombia.
    6. *Rango fechas*: [2008,2020].
    7. *Granularidad*: Un dato de tasa de ocupación por año y departamento.

# Base de datos escogida y perfilamiento

## Elección

Se decidió trabajar con la base de datos *PIB Anual por Departamento*, esto a razón de: 

* Los datos se extrajeron de una fuente primaria.
* La fuente garantiza la conversión de los valores de PIB anuales a valores constantes a base 2015.
* El poder adquisitivo se considera uno de los factores más determinantes para el crecimiento de las cifras de pasajeros. 

## Perfilamiento

Los datos son una serie de tiempo, es decir, cada dato para cada departamento está igualmente espaciado (un dato por año).

### Número de registros

La base de datos tiene un total de 984 registros.

### Rango de tiempo medido

Los datos tienen información del 1980 al 2020

### Acerca de los campos

La base de datos tiene en total 4 campos o columnas. En la tabla 1 se aprecia un resumen con el tipo de variable y descripción de cada campo.

**Tabla 1**
| Columna                        | Descripción                          | Tipo de variable      |
|--------------------------------|--------------------------------------|-----------------------|
| Código Departamento (DIVIPOLA) | Código divipola de cada departamento | Categórica Ordinal    |
| DEPARTAMENTOS                  | Departamento                         | Categórica Nominal    |
| ano                            | Año del registro                     | Categórica Ordinal    |
| valor                          | PIB constante base 2015              | Cuantitativa Continua |



1. Código divipola y Departamento
  
Si bien son dos campos distintos, están relacionados, es decir, tienen una relación uno a uno, por eso se analizarán como su fueran un único campo. Para ambos casos, el total de valores únicos es 24 y el total de valores faltantes es 0. En la tabla 2 se aprecia la cantidad de registros por cada categoría. Note que para todas las categorías, el número de registros es igual y corresponde al número de años con datos, comportamiento que corresponde a una serie de tiempo.

**Tabla 2**
| Código Divipola | Departamento       | Número de registros |
|-----------------|--------------------|--------------------:|
| 5               | Antioquia          | 41                  |
| 8               | Atlántico          | 41                  |
| 11              | Bogotá D.C.        | 41                  |
| 13              | Bolívar            | 41                  |
| 15              | Boyacá             | 41                  |
| 17              | Caldas             | 41                  |
| 18              | Caquetá            | 41                  |
| 19              | Cauca              | 41                  |
| 20              | Cesar              | 41                  |
| 23              | Córdoba            | 41                  |
| 25              | Cundinamarca       | 41                  |
| 27              | Chocó              | 41                  |
| 41              | Huila              | 41                  |
| 44              | La Guajira         | 41                  |
| 47              | Magdalena          | 41                  |
| 50              | Meta               | 41                  |
| 52              | Nariño             | 41                  |
| 54              | Norte de Santander | 41                  |
| 63              | Quindío            | 41                  |
| 66              | Risaralda          | 41                  |
| 68              | Santander          | 41                  |
| 70              | Sucre              | 41                  |
| 73              | Tolima             | 41                  |
| 76              | Valle del Cauca    | 41                  |


2. Año

Para ambos casos, el total de valores únicos es 41 y el total de valores faltantes es 0. En la tabla 3 se aprecia la cantidad de registros por cada categoría. Note que para todas las categorías, el número de registros es igual al número de departamentos, comportamiento que corresponde a una serie de tiempo.

**Tabla 3**
| Año  | Número registros |
|------|-----------------:|
| 1980 |               24 |
| 1981 |               24 |
| 1982 |               24 |
| 1983 |               24 |
| 1984 |               24 |
| 1985 |               24 |
| 1986 |               24 |
| 1987 |               24 |
| 1988 |               24 |
| 1989 |               24 |
| 1990 |               24 |
| 1991 |               24 |
| 1992 |               24 |
| 1993 |               24 |
| 1994 |               24 |
| 1995 |               24 |
| 1996 |               24 |
| 1997 |               24 |
| 1998 |               24 |
| 1999 |               24 |
| 2000 |               24 |
| 2001 |               24 |
| 2002 |               24 |
| 2003 |               24 |
| 2004 |               24 |
| 2005 |               24 |
| 2006 |               24 |
| 2007 |               24 |
| 2008 |               24 |
| 2009 |               24 |
| 2010 |               24 |
| 2011 |               24 |
| 2012 |               24 |
| 2013 |               24 |
| 2014 |               24 |
| 2015 |               24 |
| 2016 |               24 |
| 2017 |               24 |
| 2018 |               24 |
| 2019 |               24 |
| 2020 |               24 |

3. PIB

En la tabla 4 se aprecian algunas estimaciones puntuales del campo valor, que corresponde al PIB de cada combinación año - Departamento. Por otro lado, la imagen 1 denota el histograma de este mismo campo. Note que tiene un comportamiento exponencial. 

**Tabla 4**
| Item  |                                             Valor |
|-------|--------------------------------------------------:|
| count |                                           984,00  |
| mean  |                            20.228.660.000.000,00  |
| std   |                            30.979.290.000.000,00  |
| min   |                             1.116.686.000.000,00  |
| 25%   |                             5.067.575.000.000,00  |
| 50%   |                             9.286.796.000.000,00  |
| 75%   |                            18.941.440.000.000,00  |
| max   |                           229.512.400.000.000,00  |

Imagen 1
![Histograma de PIB](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/Semana8_hist_PIB.png)

## Calidad de los Datos

Los datos corresponden a una serie de tiempo para cada uno de los 24 departamentos. Hay información desde 1980 hasta 2020. Así pues, las posibles combinaciones son un total de 984, justamente el valor de registros con los que cuenta la tabla. No hay valores negativos de PIB, no hay registros con valores en blanco y los 984 registros existentes corresponden uno a uno a las posibles combinaciones, es decir, tampoco hay registros repetidos 