Primero trabajaremos con Archivo XML

# **XML**


***
***
Ejercicio 
***
***



Crear vistas de tipo XML. Generaremos contenido XML a partir de datos relacionales. En muchos sentidos, será útil. Por ejemplo, puede enviar datos de tablas relacionales como respuesta a la solicitud de una aplicación en formato XML. Veamos cómo lograrlo.

1. crearemos dos tablas relacionales y luego las rellenaremos con algunos datos de muestra.

Departamentos

-----------------------------------------------------------------------------------

                                            CREATE TABLE DEPARTMENTS 
                                              (
					       DEPARTMENT_ID   NUMBER(4),
					       DEPARTMENT_NAME VARCHAR2(30),
					       MANAGER_ID      NUMBER(6),
					       LOCATION_ID     NUMBER(4)
                                              );


-----------------------------------------------------------------------------------



					CREATE TABLE LOCATIONS (
					    LOCATION_ID    NUMBER(4),
					    STREET_ADDRESS VARCHAR2(40),
					    POSTAL_CODE    VARCHAR2(12),
					    CITY           VARCHAR2(30),
					    STATE_PROVINCE VARCHAR2(25),
					    COUNTRY_ID     CHAR(2)
					);


-----------------------------------------------------------------------------------


2. Insertar datos en las tablas  :

------------------------------------------------------------------------------------

					
				insert into departments values (10, 'Administration', 200, 1100);
				insert into departments values (20, 'Human Resources', 203, 1200);
				insert into departments values (30, 'Shipping', 121, 1300);
				insert into departments values (40, 'Purchasing', 114, 1400);
				insert into departments values (50, 'Marketing', 201, 1500);

------------------------------------------------------------------------------------
					
					
				insert into locations values (1100, '1291 Abc', '94061', 'Redwood City', 'CA', 'US');
				insert into locations values (1200, '1292 Abc', '94061', 'Redwood City', 'CA', 'US');
				insert into locations values (1300, '1293 Abc', '94061', 'Redwood City', 'CA', 'US');
				insert into locations values (1400, '1294 Abc', '94061', 'Redwood City', 'CA', 'US');
				insert into locations values (1500, '1295 Abc', '94061', 'Redwood City', 'CA', 'US');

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
