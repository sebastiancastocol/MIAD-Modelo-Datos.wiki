# Diagrama Relacional

Se hizo la evaluación de las variables que tanto en el mundo real como en los datos, se pueden clasificar como entidades o dimensiones independientes. En la *Imagen 1* se puede apreciar el modelo final generado a partir de los dos archivos existentes (*vuelos.csv* y *aeropuertos.csv*). A continuación una breve descripción de las razones que llevaron a generar cada una de esas dimensiones.

* *Resolución (resolucion):* El archivo de aeropuertos contiene información duplicada, que este caso corresponde a la resolución, más específicamente a lo que concierne a la fecha de vigencia. Es por esto que, para evitar duplicidad, y entendiendo que en la realidad sería una entidad, ambos datos se usaron para la creación de una dimensión. Se colocó llave auto contable.

* *Código IATA (iata):* Se considera una entidad independiente que está relacionada con parte de los aeropuertos de una país. Dada esta particularidad, se generó una dimensión para esta entidad, y como la relación es *uno a uno*, se decidió guardar la relación en la variable aeropuerto. Se colocó llave principal auto contable.

* *Departamento (departamento):* Claramente es una entidad, y dada la clara duplicidad de los datos en *aeropuertos.csv*, se destinó una dimensión para este que cuenta solo con una llave auto contable y la sigla *IATA*. La llave que se usó es la misma que tiene en el archivo *aeropuertos.csv*.

* *Municipio (municipio):* Es una entidad y está relacionada con un *Departamento* (varios a uno). Al igual que *Departamento*, crear una dimensión para esta entidad quita la duplicidad de datos en el archivo *aeropuertos.csv*. La llave que se usó es la misma que tiene en el archivo *aeropuertos.csv*.

* *Propietario de Aeropuerto (propietario_aeropuerto:)* Es una entidad y puede tener duplicidad en el archivo *aeropuertos.csv*, y a pesar de no tener sus propias características, debe ser una dimensión. Tiene llave principal auto contable.

* *Explotador de Aeropuerto (explotador_aeropuerto:)* Es una entidad y puede tener duplicidad en el archivo *aeropuertos.csv*, y a pesar de no tener sus propias características, debe ser una dimensión. Tiene llave principal auto contable.

* *Clase de Aeropuerto (clase_aeropuerto:)* Es una entidad y tiene duplicidad en el archivo *aeropuertos.csv*, y a pesar de no tener sus propias características, debe ser una dimensión. Tiene llave principal auto contable.

* *Tipo de Aeropuerto (tipo_aeropuerto:)* Es una entidad y tiene duplicidad en el archivo *aeropuertos.csv*, y a pesar de no tener sus propias características, debe ser una dimensión. Tiene llave principal auto contable.

* *Categoría de Aeropuerto (categoria_aeropuerto:)* Es una entidad y tiene duplicidad en el archivo *aeropuertos.csv*, y a pesar de no tener sus propias características, debe ser una dimensión. Tiene llave principal auto contable.

* *Aeropuerto (aeropuerto):* Es una entidad no transaccional que está relacionada con el resto de entidades. La segregación de dimensiones que se desarrolló con el archivo *aeropuertos.csv*, permite que esta esta dimensión ya no tenga duplicidad con ella misma, como ocurre con el archivo inicial. Tiene llave principal auto contable.

* *Aerolínea (empresa):* Es una entidad que si bien no tiene características propias aparentes en loas archivos, si podrían tenerlas. Tiene llave principal auto contable.

* *Avión (avion):* Es una entidad que está adscrita a una Aerolínea, de manera que está relacionada *varios a uno* con esta. Se agregó una característica propia, el *Tipo de Equipo*, y se colocó libre. Tiene llave principal auto contable.

* *Tipo de Vuelo (tipo_vuelo):* Si bien podría ser una columna de la dimensión *Vuelo*, dado que sus posibles valores podrían aumentar, es conveniente que sea una dimensión. Tiene llave principal auto contable.

* *Vuelo (vuelo):* Es una entidad y aglomera la información contenida en el archivo *vuelos.csv*, ahora por medio del resto de dimensiones independientes creadas. Está relacionada dos veces con la entidad *Aeropuerto* en origen y destino, sin embargo en el cargue de información será para el tablero, será conveniente crear dos veces los aeropuertos para poder hacer mejor el análisis de la información. Tiene llave principal auto contable.

![Modelo Relacional](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/DatabaseDiagram.svg)
Imagen 1: Diagrama relacional (Modelo dimensional).



# Script de Inserción

A continuación un script ejemplo que crea un registro por cada tabla conforme a las características de las tablas creadas bajo el script del numeral anterior.

```
INSERT INTO departamento(gcd_departamento,departamento) VALUES('85','Casanare');
INSERT INTO propietario_aeropuerto(propietario) VALUES('YOLANDA CAMACHO V.');
INSERT INTO explotador_aeropuerto(explotador) VALUES('MARIA A. PACHECO OCHOA');
INSERT INTO clase_aeropuerto(clase) VALUES('1A');
INSERT INTO tipo_aeropuerto(tipo) VALUES('Fumigación');
INSERT INTO categoria_aeropuerto(categoria) VALUES('Aeródromo');
INSERT INTO municipio(gcd_municipio,municipio,gcd_departamento) VALUES('85225','Nunchía','85');
INSERT INTO iata(iata) VALUES('BOG');
INSERT INTO aeropuerto(sigla,nombre,gcd_municipio,categoria,latitud,longitud,longitud_pista,ancho_pista,pbmo,elevacion,tipo,clase,explotador,propietario,fecha_construccion) VALUES('ACP','ACAPULCO','85225',1,5.4086,-71.8694,870,10,2000,656,1,1,1,1,'01-02-2012');
INSERT INTO empresa(empresa) VALUES('RIO SUR');
INSERT INTO avion(equipo,empresa) VALUES('BE20',1);
INSERT INTO tipo_vuelo(tipo) VALUES('T');
INSERT INTO vuelo(mes,ano,origen,destino,avion,tipo_vuelo,trafico,sillas,carga_ofrecida,pasajeros,carga_bordo,fecha) VALUES(1,2012,1,1,1,1,'N',0,0,4,100,'01-02-2012');
INSERT INTO resolucion(resolucion,fecha_vigencia,aeropuerto) VALUES('2000','01-02-1987',1);
```

* Evidencia del proceso realizado

En la Imagen 2 y 3 se puede apreciar la ejecución satisfactoria de ambos script en *SQL Management Studio*.

![okCreación](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/okCreacion.PNG) 
Imagen 2

![okInserción](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/okInsert.PNG)
Imagen 3