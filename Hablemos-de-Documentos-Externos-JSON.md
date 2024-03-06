Primero trabajaremos con Archivo JSON

# **json**

JSON con base de datos Oracle

Los datos JSON se pueden utilizar en bases de datos Oracle de manera similar. A diferencia de los datos relacionales, se pueden almacenar, indexar y consultar sin necesidad de un esquema que defina los datos. Oracle Database admite JSON de forma nativa con funciones de bases de datos relacionales, incluidas transacciones, indexación, consultas declarativas y vistas.

Es probable que queramos enviar y recibir documentos JSON hacia y desde nuestra base de datos, y almacenarlos en tablas. Oracle Database tiene una gran cantidad de funciones que facilitan esta tarea.

La base de datos Oracle proporciona una implementación integral de SQL, tanto para análisis como para procesamiento por lotes. Se puede acceder directamente al JSON contenido en la base de datos Oracle a través de SQL, sin necesidad de convertirlo a un formato intermediario. Las colecciones JSON se pueden unir a otras colecciones JSON o a tablas relacionales mediante consultas SQL estándar.

Almacenamiento y gestión de documentos JSON

Los documentos JSON se pueden almacenar utilizando una columna VARCHAR2, CLOB o BLOB. Una restricción IS JSON SQL garantiza que la columna contenga solo documentos JSON válidos, lo que permite que la base de datos comprenda que la columna se está utilizando como contenedor para documentos JSON.

Las capacidades JSON de Oracle se centran en brindar soporte completo para el desarrollo sin esquemas y el almacenamiento basado en documentos. Los desarrolladores son libres de cambiar la estructura de sus documentos JSON según sea necesario. Con la incorporación de compatibilidad con JSON, Oracle Database ofrece el mismo grado de flexibilidad que un almacén de documentos NoSQL JSON.

Lo primero que hay que tener en cuenta sobre JSON es que sigue siendo un formato de texto simple, relativamente fácil de leer e inspeccionar a simple vista. A nivel de sintaxis, lo que comienza a diferenciar a JSON de otros formatos son los caracteres utilizados para separar los datos, que se limitan principalmente a apóstrofes ', corchetes (), [], {}, dos puntos: y comas.



***
***
Ejercicio 
***
***



1. Crearemos un directorio que apuntará a la ubicación donde se almacena el archivo de volcado JSON. Para crear directorios utilice el comando CREATE DIRECTORY de la base de datos. Al utilizar CREATE DIRECTORY, especifica la ruta como ruta relativa para el nuevo directorio.

-----------------------------------------------------------------------------------
                               CREATE DIRECTORY staging AS 'stage';
-----------------------------------------------------------------------------------

2. Listar los archivos en la ruta como ruta relativa :

------------------------------------------------------------------------------------
                              SELECT * FROM DBMS_CLOUD.LIST_FILES('STAGING');

------------------------------------------------------------------------------------


3. Esta declaración crea una tabla muy simple, PURCHASE_ORDER. La tabla tiene una columna PO_DOCUMENT de tipo CLOB. La restricción IS JSON se aplica a la columna PO_DOCUMENT, lo que garantiza que la columna solo pueda almacenar documentos JSON bien formados. En Oracle no existe un tipo de datos JSON dedicado. Los documentos JSON se almacenan en la base de datos utilizando tipos de datos estándar de Oracle como VARCHAR2, CLOB y BLOB. Para garantizar que el contenido de la columna sean datos JSON válidos, se proporciona una nueva restricción IS JSON que se puede aplicar a una columna. Esta restricción devuelve VERDADERO si el contenido de la columna está bien formado, JSON válido y FALSO en caso contrario. Esta primera declaración en este módulo crea una tabla que se utilizará para contener documentos JSON.

------------------------------------------------------------------------------------


              create table PURCHASE_ORDER
              (
               ID RAW(16) NOT NULL,
               DATE_LOADED  TIMESTAMP(6) WITH TIME ZONE,
               PO_DOCUMENT CLOB CHECK (PO_DOCUMENT IS JSON)
              )
              /


------------------------------------------------------------------------------------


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


5. Insertaremos un documento JSON den la tabla PURCHASE_ORDER.


                  INSERT INTO purchase_order
                  VALUES (
                    SYS_GUID(),
                    to_date('05-MAY-2020'),
                    '{"PONumber"             : 10001,
                      "Reference"            : "SBELL-20141017",
                      "Requestor"            : "Sarah Bell",
                      "User"                 : "SBELL",
                      "CostCenter"           : "A50",
                      "ShippingInstructions" : {"name"    : "Sarah Bell",
                      "Address" : {"street"  : "200 Sporting Green",
                      "city"    : "South San Francisco",
                      "state"   : "CA",
                      "zipCode" : 99236,
                      "country" : "United States of America"},
                      "Phone"   : "983-555-6509"},
                      "Special Instructions" : "Courier",
                      "LineItems"            : [{"ItemNumber" : 1,
                      "Part"       : {"Description" : "Making the Grade",
                      "UnitPrice"   : 20,
                      "UPCCode"     : 27616867759},
                      "Quantity"   : 8.0},
                      {"ItemNumber" : 2,
                      "Part"       : {"Description" : "Nixon",
                                                  "UnitPrice"   : 19.95,
                                                  "UPCCode"     : 717951002396},
                                                   "Quantity"   : 5},
                                                  {"ItemNumber" : 3,
                            "Part"       : {"Description" : "Eric Clapton: Best Of 1981-1999",
                                                 "UnitPrice"   : 19.95,
                                                 "UPCCode"     : 75993851120},
                                                   "Quantity"   : 5.0}
                                                  ]}');


5. Ahora recomiendo corromper el JSON anterior e Insertar el documento JSON que no cumple con la estrutura den la tabla PURCHASE_ORDER.



                        Corromper el archivo JSON


5. Tambien insertar el docuemnto JSON anterior tabla externa PURCHASE_EXT.




              INSERT INTO PURCHASE_EXT
             VALUES (         
             '{"PONumber"             : 10001,
               "Reference"            : "SBELL-20141017",
               "Requestor"            : "Sarah Bell",
               "User"                 : "SBELL",
               "CostCenter"           : "A50",
               "ShippingInstructions" : {"name"    : "Sarah Bell",
               "Address" : {"street"  : "200 Sporting Green",
               "city"    : "South San Francisco",
               "state"   : "CA",
               "zipCode" : 99236,
               "country" : "United States of America"},
               "Phone"   : "983-555-6509"},
               "Special Instructions" : "Courier",
               "LineItems"            : [{"ItemNumber" : 1,
               "Part"       : {"Description" : "Making the Grade",
               "UnitPrice"   : 20,
               "UPCCode"     : 27616867759},
               "Quantity"   : 8.0},
               {"ItemNumber" : 2,
               "Part"       : {"Description" : "Nixon",
                                           "UnitPrice"   : 19.95,
                                           "UPCCode"     : 717951002396},
                                            "Quantity"   : 5},
                                           {"ItemNumber" : 3,
                     "Part"       : {"Description" : "Eric Clapton: Best Of 1981-1999",
                                          "UnitPrice"   : 19.95,
                                          "UPCCode"     : 75993851120},
                                            "Quantity"   : 5.0}
                                           ]}');


                          
   
***
