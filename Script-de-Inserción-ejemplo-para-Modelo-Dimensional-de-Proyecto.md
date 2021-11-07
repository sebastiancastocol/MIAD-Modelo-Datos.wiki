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
INSERT INTO aeropuerto(iata,sigla,nombre,gcd_municipio,categoria,latitud,longitud,longitud_pista,ancho_pista,pbmo,elevacion,tipo,clase,explotador,propietario) VALUES(1,'ACP','ACAPULCO','85225',1,5.4086,-71.8694,870,10,2000,656,1,1,1,1);
INSERT INTO empresa(empresa) VALUES('RIO SUR');
INSERT INTO tipo_equipo(tipo) VALUES('BE20');
INSERT INTO tipo_vuelo(tipo) VALUES('T');
INSERT INTO vuelo(mes,ano,origen,destino,tipo_equipo,tipo_vuelo,trafico,sillas,empresa,carga_ofrecida,pasajeros,carga_bordo,vuelos) VALUES(1,2012,1,1,1,1,'N',1,0,0,4,100,1);
INSERT INTO resolucion(resolucion,fecha_vigencia,aeropuerto,fecha_construccion) VALUES('2000','01-02-1987',1,'01-02-2012');
```

# Evidencia del proceso realizado

En la Imagen 1 se puede apreciar la ejecución satisfactoria del script en el numeral anterior en *SQL Management Studio*.

![okInserción](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/okInsert.PNG) 
Imagen 1