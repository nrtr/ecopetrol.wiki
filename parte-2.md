4. Esta declaración crea una tabla externa simple que puede leer documentos JSON desde un archivo de volcado generado por una base de datos típica de estilo No-SQL. En este caso, los documentos están contenidos en el archivo PurchaseOrders.dmp. El objeto del directorio SQL ORDER_ENTRY apunta a la carpeta que contiene el archivo de volcado y también apunta a la carpeta de seguimiento de la base de datos que contendrá los archivos "de registro" o "malos" generados cuando se procesa la tabla.


------------------------------------------------------------------------------------

CREATE TABLE PURCHASE_EXT(
JSON_DOCUMENT CLOB
)
ORGANIZATION EXTERNAL(
TYPE ORACLE_LOADER
DEFAULT DIRECTORY ORDER_ENTRY
ACCESS PARAMETERS (
RECORDS DELIMITED BY 0x'0A'
DISABLE_DIRECTORY_LINK_CHECK  
BADFILE ORDER_ENTRY: 'PURCHASE_EXT.bad'
LOGFILE ORDER_ENTRY: 'PURCHASE_EXT.log'
FIELDS(
JSON_DOCUMENT CHAR(5000)
)
)
LOCATION (
 ORDER_ENTRY:'PurchaseOrders.dmp'
)
)
PARALLEL
REJECT LIMIT UNLIMITED

------------------------------------------------------------------------------------