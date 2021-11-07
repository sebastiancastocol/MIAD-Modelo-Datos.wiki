# Diagrama ETL

En la Imagen 1 se aprecia el modelo de ETL realizado. La tabla de *vuelo* no es una entidad, se considera una tabla de hecho. La tabla *aeropuerto* si bien tiene varias llaves secundarias, se considera una dimensión, al igual que el resto de tablas en el *Data Mart*. Todo el Modelo ETL fue realizado en *Python* incluido el cargue de los registros en las respectivas tablas. Las tablas fueron generadas y creadas por medio de *Microsoft SQL Server Management Studio*.

![Modelo ETL](https://github.com/sebastiancastocol/MIAD-Modelo-Datos/blob/main/semana%204%20etl.png)
Imagen 1

# Script de la ETL (Python)

Se generaron las tres etapas de la ETL en Python. Se hizo uso de las siguientes librerías:

* pyodbc 
* pandas 
* os
* numpy

Se cargaron los ficheros *vuelos.csv* y *aeropuertos.csv* como archivos locales. Una vez cargados, se procede a desagregar las tablas en las 13 dimensiones y un tabla de hecho. Se limpiaron los datos y se modificaron los registros *NaN* a *None*. Finalmente, por medio de las librería *pyodbc* se procedió  a realizar el cargue de los registros a la base de datos generada con anticipación.

```

import pyodbc 
import pandas as pd
from pandas import ExcelWriter
import os
import numpy as np

sourcePath = os.path.dirname(os.path.abspath(__file__)).replace('\\','/')

def readCsv(sourcePath, path, sepa):
    data = pd.read_csv(sourcePath + '/' + path, sep = sepa)
    return data
def readXlsx(sourcePath, path, sheetName):
    data = pd.read_excel(sourcePath + '/' + path, sheet_name=sheetName)
    return data
def writerDFXlsx(df,sourcePath,path,sheetName):
    writer = ExcelWriter(sourcePath + '/' + path)
    df.to_excel(writer, sheetName, index=False)
    writer.save()
def extractDepartamento(df):
    departamento = df.drop_duplicates(subset = "departamento")[['departamento','gcd_departamento']]
    departamento = departamento.sort_values('gcd_departamento')
    return departamento
def extractMunicipio(df):
    municipio = df.drop_duplicates(subset = 'municipio')[['municipio','gcd_municipio','gcd_departamento']]
    municipio = municipio.sort_values('gcd_municipio')
    return municipio
def extractDFOneColumn(df,col,col2='|'):
    if col2 == '|':
        col2=col
    data = df.drop_duplicates(subset = col)[[col]]
    data = data.sort_values(col)
    data.dropna(subset=[col],inplace=True)
    data.reset_index(drop=True, inplace=True)
    data['id'] = data.index+1
    data.rename({col:col2}, axis=1, inplace=True)
    return data
def extractIata(df,col):
    data = df.drop_duplicates(subset = col)[[col]]
    data = data.sort_values(col)
    data.dropna(subset=[col],inplace=True)
    data.reset_index(drop=True, inplace=True)
    data['id'] = data.index+1
    return data
def extractExplotador(df,col,df2,col2,col3):
    data = df.drop_duplicates(subset = col)[[col]]
    data = data.sort_values(col)

    data = pd.merge(data, df2, left_on=col,right_on=col2,how='left')
    data.drop(['explotador', 'from'], axis=1,inplace=True)
    data = data.drop_duplicates(subset = col3)[[col3]]
    data = data.sort_values(col3)
    data.rename({col3: col}, axis=1, inplace=True)

    data.reset_index(drop=True, inplace=True)
    data['id'] = data.index+1
    return data
def extractAeropuerto(df,col,iata,categoria,propietario,dicExplotador,explotador,clase,tipo):
    data = df.drop_duplicates(subset = col)
    data = data.sort_values(col)
    data.reset_index(drop=True, inplace=True)
    data['id'] = data.index+1
    data.drop(['Unnamed: 0'], axis=1,inplace=True)

    data = pd.merge(data, iata, left_on='iata',right_on='iata',how='left')
    data.drop(['iata'], axis=1,inplace=True)
    data.rename({'id_x': 'id','id_y':'iata'}, axis=1, inplace=True)

    data.drop(['municipio','departamento','gcd_departamento'], axis=1,inplace=True)

    data = pd.merge(data, categoria, left_on='categoria',right_on='categoria',how='left')
    data.drop(['categoria'], axis=1,inplace=True)
    data.rename({'id_x': 'id','id_y':'categoria'}, axis=1, inplace=True)

    data = pd.merge(data, propietario, left_on='propietario',right_on='propietario',how='left')
    data.drop(['propietario'], axis=1,inplace=True)
    data.rename({'id_x': 'id','id_y':'propietario'}, axis=1, inplace=True)

    data = pd.merge(data, dicExplotador, left_on='explotador',right_on='from',how='left')
    data = pd.merge(data, explotador, left_on='from',right_on='explotador',how='left')
    data.drop(['explotador_x','explotador_y','from','to'], axis=1,inplace=True)
    data.rename({'id_x': 'id','id_y':'explotador'}, axis=1, inplace=True)

    data.drop(['resolucion','fecha_construccion','fecha_vigencia','numero_vuelos_origen'], axis=1,inplace=True)

    data = pd.merge(data, clase, left_on='clase',right_on='clase',how='left')
    data.drop(['clase'], axis=1,inplace=True)
    data.rename({'id_x': 'id','id_y':'clase'}, axis=1, inplace=True)

    data = pd.merge(data, tipo, left_on='tipo',right_on='tipo',how='left')
    data.drop(['tipo'], axis=1,inplace=True)
    data.rename({'id_x': 'id','id_y':'tipo'}, axis=1, inplace=True)

    ##data = data.astype(object).replace(np.nan, None)
    data = data.replace({np.nan: None})
    return data
def extractResolucion(df,aeropuerto):
    data = df[['sigla','resolucion','fecha_construccion','fecha_vigencia']]
    data = data.sort_values('sigla')
    data.reset_index(drop=True, inplace=True)
    data['id'] = data.index+1

    data = pd.merge(data, aeropuerto[['sigla','id']], left_on='sigla',right_on='sigla',how='left')
    data.drop(['sigla'], axis=1,inplace=True)
    data.rename({'id_x': 'id','id_y':'aeropuerto'}, axis=1, inplace=True)

    data['fecha_construccion'] = data['fecha_construccion'].replace({'2007-11-31': '2007-11-30'})
    data['fecha_construccion'] = data['fecha_construccion'].replace({'1996-02-30': '1996-02-29'})
    data = data.replace({np.nan: None})
    return data
def extractVuelo(df,empresa,iata,tipoVuelo,tipoEquipo):
    data = df.sort_values(['ano', 'mes','origen','destino'], ascending = (True, True,True,True))
    data.reset_index(drop=True, inplace=True)
    data['id'] = data.index+1

    data = pd.merge(data, empresa, left_on='empresa',right_on='empresa',how='left')
    data.drop(['empresa'], axis=1,inplace=True)
    data.rename({'id_x': 'id','id_y':'empresa'}, axis=1, inplace=True)

    data = pd.merge(data, iata[['sigla','id']], left_on='origen',right_on='sigla',how='left')
    data.drop(['origen','sigla'], axis=1,inplace=True)
    data.rename({'id_x': 'id','id_y':'origen'}, axis=1, inplace=True)

    data = pd.merge(data, iata[['sigla','id']], left_on='destino',right_on='sigla',how='left')
    data.drop(['destino','sigla'], axis=1,inplace=True)
    data.rename({'id_x': 'id','id_y':'destino'}, axis=1, inplace=True)

    data = pd.merge(data, tipoVuelo, left_on='tipo_vuelo',right_on='tipo',how='left')
    data.drop(['tipo_vuelo','tipo'], axis=1,inplace=True)
    data.rename({'id_x': 'id','id_y':'tipo_vuelo'}, axis=1, inplace=True)

    data = pd.merge(data, tipoEquipo, left_on='tipo_equipo',right_on='tipo',how='left')
    data.drop(['tipo_equipo','tipo'], axis=1,inplace=True)
    data.rename({'id_x': 'id','id_y':'tipo_equipo'}, axis=1, inplace=True)

    data = data.replace({np.nan: None})
    return data

def connectDB(direccion_servidor,nombre_bd,nombre_usuario,password):
    try:
        conexion = pyodbc.connect('DRIVER={ODBC Driver 17 for SQL Server};SERVER=' + direccion_servidor+';DATABASE='+nombre_bd+';UID='+nombre_usuario+';PWD=' + password)
        
    except Exception as e:
        print("Ocurrió un error al conectar a SQL Server: ", e)
    return conexion

def loadDepartamento(df,conexion):
    try:
        with conexion.cursor() as cursor:
            consulta = "INSERT INTO departamento(gcd_departamento, departamento) VALUES (?, ?);"
            # Podemos llamar muchas veces a .execute con datos distintos
            for index, row in df.iterrows(): 
                cursor.execute(consulta, (str(row['gcd_departamento']),row['departamento']))
            
    except Exception as e:
        print("Ocurrió un error al insertar: ", e)
def loadPropietario(df,conexion):
    try:
        with conexion.cursor() as cursor:
            consulta = "INSERT INTO propietario_aeropuerto(propietario) VALUES (?);"
            # Podemos llamar muchas veces a .execute con datos distintos
            for index, row in df.iterrows(): 
                cursor.execute(consulta, (row['propietario']))
            
    except Exception as e:
        print("Ocurrió un error al insertar: ", e)
def loadExplotador(df,conexion):
    try:
        with conexion.cursor() as cursor:
            consulta = "INSERT INTO explotador_aeropuerto(explotador) VALUES (?);"
            # Podemos llamar muchas veces a .execute con datos distintos
            for index, row in df.iterrows(): 
                cursor.execute(consulta, (row['explotador']))
            
    except Exception as e:
        print("Ocurrió un error al insertar: ", e)
def loadClase(df,conexion):
    try:
        with conexion.cursor() as cursor:
            consulta = "INSERT INTO clase_aeropuerto(clase) VALUES (?);"
            # Podemos llamar muchas veces a .execute con datos distintos
            for index, row in df.iterrows(): 
                cursor.execute(consulta, (row['clase']))
            
    except Exception as e:
        print("Ocurrió un error al insertar: ", e)
def loadTipoAeropuerto(df,conexion):
    try:
        with conexion.cursor() as cursor:
            consulta = "INSERT INTO tipo_aeropuerto(tipo) VALUES (?);"
            # Podemos llamar muchas veces a .execute con datos distintos
            for index, row in df.iterrows(): 
                cursor.execute(consulta, (row['tipo']))
            
    except Exception as e:
        print("Ocurrió un error al insertar: ", e)
def loadCategoria(df,conexion):
    try:
        with conexion.cursor() as cursor:
            consulta = "INSERT INTO categoria_aeropuerto(categoria) VALUES (?);"
            # Podemos llamar muchas veces a .execute con datos distintos
            for index, row in df.iterrows(): 
                cursor.execute(consulta, (row['categoria']))
            
    except Exception as e:
        print("Ocurrió un error al insertar: ", e)
def loadmunicipio(df,conexion):
    try:
        with conexion.cursor() as cursor:
            consulta = "INSERT INTO municipio(gcd_municipio,municipio,gcd_departamento) VALUES (?,?,?);"
            # Podemos llamar muchas veces a .execute con datos distintos
            for index, row in df.iterrows(): 
                cursor.execute(consulta, (row['gcd_municipio'],row['municipio'],row['gcd_departamento']))
            
    except Exception as e:
        print("Ocurrió un error al insertar: ", e)
def loadIata(df,conexion):
    try:
        with conexion.cursor() as cursor:
            consulta = "INSERT INTO iata(iata) VALUES (?);"
            # Podemos llamar muchas veces a .execute con datos distintos
            for index, row in df.iterrows(): 
                cursor.execute(consulta, (row['iata']))
            
    except Exception as e:
        print("Ocurrió un error al insertar: ", e)
def loadAeropuerto(df,conexion):
    try:
        with conexion.cursor() as cursor:
            consulta = "INSERT INTO aeropuerto(iata,sigla,nombre,gcd_municipio,categoria,latitud,longitud,longitud_pista,ancho_pista,pbmo,elevacion,tipo,clase,explotador,propietario) VALUES (?,?,?,?,?,?,?,?,?,?,?,?,?,?,?);"
            # Podemos llamar muchas veces a .execute con datos distintos
            for index, row in df.iterrows(): 
                cursor.execute(consulta, (row['iata'],row['sigla'],row['nombre'],row['gcd_municipio'],row['categoria'],row['latitud'],row['longitud'],row['longitud_pista'],row['ancho_pista'],row['pbmo'],row['elevacion'],row['tipo'],row['clase'],row['explotador'],row['propietario']))
            
    except Exception as e:
        print("Ocurrió un error al insertar: ", e)
def loadEmpresa(df,conexion):
    try:
        with conexion.cursor() as cursor:
            consulta = "INSERT INTO empresa(empresa) VALUES (?);"
            # Podemos llamar muchas veces a .execute con datos distintos
            for index, row in df.iterrows(): 
                cursor.execute(consulta, (row['empresa']))
            
    except Exception as e:
        print("Ocurrió un error al insertar: ", e)
def loadTipoEquipo(df,conexion):
    try:
        with conexion.cursor() as cursor:
            consulta = "INSERT INTO tipo_equipo(tipo) VALUES (?);"
            # Podemos llamar muchas veces a .execute con datos distintos
            for index, row in df.iterrows(): 
                cursor.execute(consulta, (row['tipo']))
            
    except Exception as e:
        print("Ocurrió un error al insertar: ", e)
def loadTipoVuelo(df,conexion):
    try:
        with conexion.cursor() as cursor:
            consulta = "INSERT INTO tipo_vuelo(tipo) VALUES (?);"
            # Podemos llamar muchas veces a .execute con datos distintos
            for index, row in df.iterrows(): 
                cursor.execute(consulta, (row['tipo']))
            
    except Exception as e:
        print("Ocurrió un error al insertar: ", e)
def loadVuelo(df,conexion):
    try:
        with conexion.cursor() as cursor:
            consulta = "INSERT INTO vuelo(mes,ano,origen,destino,tipo_equipo,tipo_vuelo,trafico,sillas,empresa,carga_ofrecida,pasajeros,carga_bordo,vuelos) VALUES (?,?,?,?,?,?,?,?,?,?,?,?);"
            # Podemos llamar muchas veces a .execute con datos distintos
            for index, row in df.iterrows():
                cursor.execute(consulta, (row['mes' ],row['ano'],row['origen'],row['destino'],row['tipo_equipo'],row['tipo_vuelo'],row['trafico'],row['sillas'],row['empresa'],row['carga_ofrecida'],row['pasajeros'],row['carga_bordo'],row['vuelos']))
            
    except Exception as e:
        print("Ocurrió un error al insertar: ", e)
def loadResolucion(df,conexion):
    try:
        with conexion.cursor() as cursor:
            consulta = "INSERT INTO resolucion(resolucion,fecha_vigencia,aeropuerto,fecha_construccion) VALUES (?,?,?,?);"
            # Podemos llamar muchas veces a .execute con datos distintos
            for index, row in df.iterrows(): 
                print(row['aeropuerto'])
                cursor.execute(consulta, (row['resolucion'],row['fecha_vigencia'],row['aeropuerto'],row['fecha_construccion']))
            
    except Exception as e:
        print("Ocurrió un error al insertar: ", e)
direccion_servidor = 'LAP-SCASTRO'
nombre_bd = 'semana 4 MIAD ETL'
nombre_usuario = 'sa'
password = '7853'
conexion = connectDB(direccion_servidor,nombre_bd,nombre_usuario,password)

vuelos = readCsv(sourcePath,'csv/vuelos.txt',',')
aeropuertos = readCsv(sourcePath,'csv/aeropuertos.txt',',')
dicExplotador = readXlsx(sourcePath,'diccionarios/explotador.xlsx','Hoja1')

departamento = extractDepartamento(aeropuertos)
loadDepartamento(departamento,conexion)
propietario = extractDFOneColumn(aeropuertos,'propietario')
loadPropietario(propietario,conexion)
explotador = extractExplotador(aeropuertos,'explotador',dicExplotador,'from','to')
loadExplotador(explotador,conexion)
clase = extractDFOneColumn(aeropuertos,'clase')
loadClase(clase,conexion)
tipo = extractDFOneColumn(aeropuertos,'tipo')
loadTipoAeropuerto(tipo,conexion)
categoria = extractDFOneColumn(aeropuertos,'categoria')
loadCategoria(categoria,conexion)
municipio = extractMunicipio(aeropuertos)
loadmunicipio(municipio,conexion)
iata = extractIata(aeropuertos,'iata')
loadIata(iata,conexion)
aeropuerto = extractAeropuerto(aeropuertos,'sigla',iata,categoria,propietario,dicExplotador,explotador,clase,tipo)
loadAeropuerto(aeropuerto,conexion)
empresa = extractDFOneColumn(vuelos,'empresa')
loadEmpresa(empresa,conexion)
tipoEquipo = extractDFOneColumn(vuelos,'tipo_equipo','tipo')
loadTipoEquipo(tipoEquipo,conexion)
tipoVuelo = extractDFOneColumn(vuelos,'tipo_vuelo','tipo')
loadTipoVuelo(tipoVuelo,conexion)
vuelo = extractVuelo(vuelos,empresa,aeropuerto,tipoVuelo,tipoEquipo)
loadVuelo(vuelo,conexion)
resolucion = extractResolucion(aeropuertos,aeropuerto)
loadResolucion(resolucion,conexion)

conexion.close()

```