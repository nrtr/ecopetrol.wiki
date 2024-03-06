Primero trabajaremos con Archivo JSON

**json**

1. Crearemos un directorio que apuntará a la ubicación donde se almacena el archivo de volcado JSON. Para crear directorios utilice el comando CREATE DIRECTORY de la base de datos. Al utilizar CREATE DIRECTORY, especifica la ruta como ruta relativa para el nuevo directorio.

-----------------------------------------------------------------------------------
### _CREATE DIRECTORY staging AS 'stage';_
-----------------------------------------------------------------------------------

2. Listar los archivos en la ruta como ruta relativa :

------------------------------------------------------------------------------------
### _SELECT * FROM DBMS_CLOUD.LIST_FILES('STAGING');_

------------------------------------------------------------------------------------


3. Esta declaración crea una tabla muy simple, PURCHASE_ORDER. La tabla tiene una columna PO_DOCUMENT de tipo CLOB. La restricción IS JSON se aplica a la columna PO_DOCUMENT, lo que garantiza que la columna solo pueda almacenar documentos JSON bien formados. En Oracle no existe un tipo de datos JSON dedicado. Los documentos JSON se almacenan en la base de datos utilizando tipos de datos estándar de Oracle como VARCHAR2, CLOB y BLOB. Para garantizar que el contenido de la columna sean datos JSON válidos, se proporciona una nueva restricción IS JSON que se puede aplicar a una columna. Esta restricción devuelve VERDADERO si el contenido de la columna está bien formado, JSON válido y FALSO en caso contrario. Esta primera declaración en este módulo crea una tabla que se utilizará para contener documentos JSON.

------------------------------------------------------------------------------------


### _create table PURCHASE_ORDER_
### _(_
### _ID RAW(16) NOT NULL,_
### _DATE_LOADED  TIMESTAMP(6) WITH TIME ZONE,_
### _PO_DOCUMENT CLOB CHECK (PO_DOCUMENT IS JSON)_
### _)_
### _/_


------------------------------------------------------------------------------------


4. Esta declaración crea una tabla externa simple que puede leer documentos JSON desde un archivo de volcado generado por una base de datos típica de estilo No-SQL. En este caso, los documentos están contenidos en el archivo PurchaseOrders.dmp. El objeto del directorio SQL ORDER_ENTRY apunta a la carpeta que contiene el archivo de volcado y también apunta a la carpeta de seguimiento de la base de datos que contendrá los archivos "de registro" o "malos" generados cuando se procesa la tabla.


------------------------------------------------------------------------------------

### _CREATE TABLE PURCHASE_EXT(_
### _JSON_DOCUMENT CLOB_
### _)_
### _ORGANIZATION EXTERNAL(_
### _TYPE ORACLE_LOADER_
### _DEFAULT DIRECTORY ORDER_ENTRY_
### _ACCESS PARAMETERS (_
### _RECORDS DELIMITED BY 0x'0A'_
### _DISABLE_DIRECTORY_LINK_CHECK  _
### _BADFILE ORDER_ENTRY: 'PURCHASE_EXT.bad'_
### _LOGFILE ORDER_ENTRY: 'PURCHASE_EXT.log'_
### _FIELDS(_
### _JSON_DOCUMENT CHAR(5000)_
### _)_
### _)_
### _LOCATION (_
###  _ORDER_ENTRY:'PurchaseOrders.dmp'_
### _)_
### _)_
### _PARALLEL_
### _REJECT LIMIT UNLIMITED_
