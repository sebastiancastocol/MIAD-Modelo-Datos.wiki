# Script de Creación

A continuación se aprecia el código que se debe usar para generar en *SQL* el modelo relacional mostrado en el numeral anterior. Al inicio del script se declara la eliminación de las tablas en caso de que existan, de manera que este funcione incluso una vez ya estén creadas las tablas siempre. La creación de cada tabla incluye las particularidades de los datos referentes a si puede o no recibir parámetros nulos y a si la columna debe contener valores no repetidos (relaciones uno a uno).

```
DROP TABLE IF EXISTS resolucion;
DROP TABLE IF EXISTS vuelo;
DROP TABLE IF EXISTS aeropuerto;
DROP TABLE IF EXISTS avion;
DROP TABLE IF EXISTS empresa;
DROP TABLE IF EXISTS municipio;
DROP TABLE IF EXISTS departamento;
DROP TABLE IF EXISTS propietario_aeropuerto;
DROP TABLE IF EXISTS explotador_aeropuerto;
DROP TABLE IF EXISTS clase_aeropuerto;
DROP TABLE IF EXISTS tipo_aeropuerto;
DROP TABLE IF EXISTS categoria_aeropuerto;
DROP TABLE IF EXISTS iata;
DROP TABLE IF EXISTS tipo_vuelo;





CREATE TABLE departamento
(
	gcd_departamento varchar(255),
	departamento varchar(255) NOT NULL UNIQUE,
	PRIMARY KEY(gcd_departamento)
);

CREATE TABLE propietario_aeropuerto
(
	id int IDENTITY(1,1),
	propietario varchar(255) NOT NULL UNIQUE,
	PRIMARY KEY(id)
);

CREATE TABLE explotador_aeropuerto
(
	id int IDENTITY(1,1),
	explotador varchar(255) NOT NULL UNIQUE,
	PRIMARY KEY(id)
);

CREATE TABLE clase_aeropuerto
(
	id int IDENTITY(1,1),
	clase varchar(255) NOT NULL UNIQUE,
	PRIMARY KEY(id)
);

CREATE TABLE tipo_aeropuerto
(
	id int IDENTITY(1,1),
	tipo varchar(255) NOT NULL UNIQUE,
	PRIMARY KEY(id)
);

CREATE TABLE categoria_aeropuerto
(
	id int IDENTITY(1,1),
	categoria varchar(255) NOT NULL UNIQUE,
	PRIMARY KEY(id)
);

CREATE TABLE municipio
(
	gcd_municipio varchar(255),
	municipio varchar(255) NOT NULL UNIQUE,
	gcd_departamento varchar(255) NOT NULL,
	PRIMARY KEY(gcd_municipio),
	FOREIGN KEY(gcd_departamento) REFERENCES departamento(gcd_departamento)
);

CREATE TABLE iata
(
	id int IDENTITY(1,1),
	iata varchar(255) NOT NULL UNIQUE,
	PRIMARY KEY(id)
);

CREATE TABLE aeropuerto
(
	id int IDENTITY(1,1),
	sigla varchar(3) NOT NULL UNIQUE,
	nombre varchar(255) NOT NULL,
	gcd_municipio varchar(255) NOT NULL,
	iata int UNIQUE,
	categoria int,
	latitud float(4),
	longitud float(4),
	longitud_pista int,
	ancho_pista int,
	pbmo int,
	elevacion int,
	tipo int NOT NULL,
	clase int NOT NULL,
	explotador int NOT NULL,
	propietario int NOT NULL,
	fecha_construccion date NOT NULL,

	PRIMARY KEY(id),
	FOREIGN KEY(gcd_municipio) REFERENCES municipio(gcd_municipio),
	FOREIGN KEY(iata) REFERENCES iata(id),
	FOREIGN KEY(categoria) REFERENCES categoria_aeropuerto(id),
	FOREIGN KEY(tipo) REFERENCES tipo_aeropuerto(id),
	FOREIGN KEY(clase) REFERENCES clase_aeropuerto(id),
	FOREIGN KEY(explotador) REFERENCES explotador_aeropuerto(id),
	FOREIGN KEY(propietario) REFERENCES propietario_aeropuerto(id)
);

CREATE TABLE empresa
(
	id int IDENTITY(1,1),
	empresa varchar(255) NOT NULL UNIQUE,
	PRIMARY KEY(id)
);

CREATE TABLE avion
(
	id int IDENTITY(1,1),
	equipo varchar(255) NOT NULL UNIQUE,
	empresa int NOT NULL,

	PRIMARY KEY(id),
	FOREIGN KEY(empresa) REFERENCES empresa(id)
);

CREATE TABLE tipo_vuelo
(
	id int IDENTITY(1,1),
	tipo varchar(255) NOT NULL,
	PRIMARY KEY(id)
);

CREATE TABLE vuelo
(
	id int IDENTITY(1,1),
	mes int NOT NULL,
	ano int NOT NULL,
	origen int NOT NULL,
	destino int NOT NULL,
	avion int NOT NULL,
	tipo_vuelo int NOT NULL,
	trafico varchar(255) CHECK(trafico = 'N' OR trafico = 'I') NOT NULL,
	sillas int,
	carga_ofrecida int,
	pasajeros int,
	carga_bordo int,
	fecha date NOT NULL,
	PRIMARY KEY(id),
	FOREIGN KEY(origen) REFERENCES iata(id),
	FOREIGN KEY(destino) REFERENCES iata(id),
	FOREIGN KEY(avion) REFERENCES avion(id),
	FOREIGN KEY(tipo_vuelo) REFERENCES tipo_vuelo(id)
);

CREATE TABLE resolucion
(
	id int IDENTITY(1,1),
	resolucion varchar(255) NOT NULL,
	fecha_vigencia date,
	aeropuerto int NOT NULL,
	PRIMARY KEY(id),
	FOREIGN KEY(aeropuerto) REFERENCES aeropuerto(id)
);

```

* Evidencia del proceso realizado

En la Imagen 1 se puede apreciar la ejecución satisfactoria del script en el numeral anterior en *SQL Management Studio*.

![okCreación](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/okCreacion.PNG) 
Imagen 1
