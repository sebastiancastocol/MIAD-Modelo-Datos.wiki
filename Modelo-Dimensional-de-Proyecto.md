# Diagrama Relacional

![Modelo Relacional](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/DatabaseDiagram.svg)

# Script de Creación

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
	id int,
	resolucion varchar(255) NOT NULL,
	fecha_contruccion date NOT NULL,
	fecha_vigencia date,
	aeropuerto int NOT NULL,
	PRIMARY KEY(id),
	FOREIGN KEY(aeropuerto) REFERENCES aeropuerto(id)
);
```
# Script de Inserción

```
DELETE FROM departamento;
DELETE FROM propietario_aeropuerto;
DELETE FROM explotador_aeropuerto;
DELETE FROM clase_aeropuerto;
DELETE FROM tipo_aeropuerto;
DELETE FROM categoria_aeropuerto;
DELETE FROM municipio;
DELETE FROM iata;
DELETE FROM aeropuerto;
DELETE FROM empresa;
DELETE FROM avion;
DELETE FROM tipo_vuelo;
DELETE FROM vuelo;

INSERT INTO departamento(gcd_departamento,departamento) VALUES('85','Casanare');
INSERT INTO propietario_aeropuerto(propietario) VALUES('YOLANDA CAMACHO V.');
INSERT INTO explotador_aeropuerto(explotador) VALUES('MARIA A. PACHECO OCHOA');
INSERT INTO clase_aeropuerto(clase) VALUES('1A');
INSERT INTO tipo_aeropuerto(tipo) VALUES('Fumigación');
INSERT INTO categoria_aeropuerto(categoria) VALUES('Aeródromo');
INSERT INTO municipio(gcd_municipio,municipio,gcd_departamento) VALUES('85225','Nunchía','85');
INSERT INTO iata(iata) VALUES('BOG');
INSERT INTO aeropuerto(sigla,nombre,gcd_municipio,categoria,latitud,longitud,longitud_pista,ancho_pista,pbmo,elevacion,tipo,clase,explotador,propietario) VALUES('ACP','ACAPULCO','85225',1,5.4086,-71.8694,870,10,2000,656,1,1,1,1);
INSERT INTO empresa(empresa) VALUES('RIO SUR');
INSERT INTO avion(equipo,empresa) VALUES('BE20',1);
INSERT INTO tipo_vuelo(tipo) VALUES('T');
INSERT INTO vuelo(mes,ano,origen,destino,avion,tipo_vuelo,trafico,sillas,carga_ofrecida,pasajeros,carga_bordo,fecha) VALUES(1,2012,1,1,1,1,'N',0,0,4,100,'01-02-2012');
```

* Evidencia del proceso realizado

![okCreación](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/okCreacion.PNG) 

![okInserción](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/okInsert.PNG)