Primero trabajaremos con Archivo JSON

**json**

1. Crearemos un directorio que apuntará a la ubicación donde se almacena el archivo de volcado JSON. Para crear directorios utilice el comando CREATE DIRECTORY de la base de datos. Al utilizar CREATE DIRECTORY, especifica la ruta como ruta relativa para el nuevo directorio.


### _CREATE DIRECTORY staging AS 'stage';_

2. Listar los archivos en la ruta como ruta relativa :

### _SELECT * FROM DBMS_CLOUD.LIST_FILES('STAGING');_


