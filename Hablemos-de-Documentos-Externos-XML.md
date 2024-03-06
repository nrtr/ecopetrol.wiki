Segundo trabajaremos con Archivo XML

# **XML**

Esta práctica de laboratorio utilizará el Taller SQL en Acciones de base de datos desde la página Procesamiento autónomo de transacciones. Aquí exploraremos XQuery para consultar contenido XML almacenado en Oracle XML DB. Es una de las principales formas de interactuar con datos XML en Oracle XML DB. Es el lenguaje W3C diseñado para consultar y actualizar datos XML.

El soporte para el lenguaje XQuery se proporciona a través de una implementación nativa de funciones SQL/XML: XMLQuery, XMLTable, XMLExists y XMLCast. Estas funciones SQL/XML están definidas por el estándar SQL/XML como una interfaz general entre los lenguajes SQL y XQuery.



***
***
Ejercicio 
***
***
1 Crear una tabla con columna XMLType

Crear una tabla simple para registrar las órdenes de compra de muestra. Contiene una columna numérica para el ID de compra y una columna XMLType para los detalles de la compra.


-----------------------------------------------------------------------------------

			CREATE TABLE purchaseorder
			(
			    id  NUMBER,
			    doc XMLTYPE
			);

-----------------------------------------------------------------------------------

			             
			CREATE TABLE PURCHASEORDER_EXT
                        (
			    ID  NUMBER,
			    DOC XMLTYPE
                         ) XMLTYPE DOC STORE AS BINARY XML;


-----------------------------------------------------------------------------------

2. Para documentos XML más pequeños, incluso puede usar las instrucciones "insert into" para insertar los documentos en su tabla.

-----------------------------------------------------------------------------------

		INSERT INTO PURCHASEORDER VALUES (
		    3,
		    '<PurchaseOrder>
				    <Reference>ROY-1PDT</Reference>
				    <Requestor>H. Roy 1</Requestor>
				    <User>ROY-1</User>
				    <CostCenter>H1</CostCenter>
				    <ShippingInstructions>
					<name>H. Roy 1</name>
					<Address>
					    <street>1 Nil Rd, Building 1</street>
					    <city>SFO-1</city>
					    <state>CA</state>
					    <zipCode>99236</zipCode>
					    <country>USA</country>
					</Address>
				    </ShippingInstructions>
				    <SpecialInstructions>Overnight</SpecialInstructions>
				    <LineItems>
					<LineItem ItemNumber="1">
					    <Part Description="Monitor" UnitPrice="350">1</Part>
					    <Quantity>1</Quantity>
					</LineItem>
					<LineItem ItemNumber="2">
					    <Part Description="Headphone" UnitPrice="550">1</Part>
					    <Quantity>1</Quantity>
					</LineItem>
					<LineItem ItemNumber="3">
					    <Part Description="Speaker" UnitPrice="750">1</Part>
					    <Quantity>1</Quantity>
					</LineItem>
				    </LineItems>
				</PurchaseOrder>'
		);



-----------------------------------------------------------------------------------

3. Puede utilizar el método de tabla externa para cargar los documentos XML en su tabla. O si sus documentos XML son más pequeños, incluso puede usar las instrucciones "insertar en" para insertar los documentos en su tabla.

-----------------------------------------------------------------------------------
		INSERT INTO PURCHASEORDER_ECT VALUES (
		    3,
		    '<PurchaseOrder>
				    <Reference>ROY-1PDT</Reference>
				    <Requestor>H. Roy 1</Requestor>
				    <User>ROY-1</User>
				    <CostCenter>H1</CostCenter>
				    <ShippingInstructions>
					<name>H. Roy 1</name>
					<Address>
					    <street>1 Nil Rd, Building 1</street>
					    <city>SFO-1</city>
					    <state>CA</state>
					    <zipCode>99236</zipCode>
					    <country>USA</country>
					</Address>
				    </ShippingInstructions>
				    <SpecialInstructions>Overnight</SpecialInstructions>
				    <LineItems>
					<LineItem ItemNumber="1">
					    <Part Description="Monitor" UnitPrice="350">1</Part>
					    <Quantity>1</Quantity>
					</LineItem>
					<LineItem ItemNumber="2">
					    <Part Description="Headphone" UnitPrice="550">1</Part>
					    <Quantity>1</Quantity>
					</LineItem>
					<LineItem ItemNumber="3">
					    <Part Description="Speaker" UnitPrice="750">1</Part>
					    <Quantity>1</Quantity>
					</LineItem>
				    </LineItems>
				</PurchaseOrder>'
		);









Crear vistas de tipo XML. Generaremos contenido XML a partir de datos relacionales. En muchos sentidos, será útil. Por ejemplo, puede enviar datos de tablas relacionales como respuesta a la solicitud de una aplicación en formato XML. Veamos cómo lograrlo.

1. crearemos dos tablas relacionales y luego las rellenaremos con algunos datos de muestra.

Departamentos

---------------------------------------------------------
--------------------------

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


3. Generar datos XML

Esta consulta transformará datos relacionales en datos XML.



------------------------------------------------------------------------------------

		SELECT
		    XMLELEMENT(
		        "Department",
		        XMLATTRIBUTES(
		            D.DEPARTMENT_ID AS "DepartmentId"
		        ),
		        XMLELEMENT(
		            "Name",
		            D.DEPARTMENT_NAME
		        ),
		        XMLELEMENT(
		            "Location",
		            XMLFOREST(STREET_ADDRESS AS "Address",
		            CITY AS "City",
		            STATE_PROVINCE AS "State",
		            POSTAL_CODE AS "Zip",
		            COUNTRY_ID AS "Country")
		        )
		    ).GETCLOBVAL()
		FROM
		    DEPARTMENTS D,
		    LOCATIONS   L
		WHERE
                D.LOCATION_ID = L.LOCATION_ID;

------------------------------------------------------------------------------------


4. Crear vistas XMLType

Ahora crearemos una vista XMLType persistente y luego ejecutaremos XQuery sobre ella.


------------------------------------------------------------------------------------


		CREATE OR REPLACE VIEW V_DEPARTMENTS_XML OF XMLTYPE 
		WITH OBJECT ID 
		( 
		    XMLCAST(XMLQUERY('/Department/Name' PASSING OBJECT_VALUE
		    RETURNING CONTENT) AS VARCHAR2(30)) 
		) 
		AS
		SELECT
		    XMLELEMENT(
		        "Department",
		        XMLATTRIBUTES(
		            D.DEPARTMENT_ID AS "DepartmentId"
		        ),
		        XMLELEMENT(
		            "Name",
		            D.DEPARTMENT_NAME
		        ),
		        XMLELEMENT(
		            "Location",
		            XMLFOREST(STREET_ADDRESS AS "Address",
		            CITY AS "City",
		            STATE_PROVINCE AS "State",
		            POSTAL_CODE AS "Zip",
		            COUNTRY_ID AS "Country"))
		    )
		FROM
		    DEPARTMENTS D,
		    LOCATIONS   L
		WHERE
                       D.LOCATION_ID = L.LOCATION_ID;

------------------------------------------------------------------------------------

5. Ahora revisar que tiene la Vista  

------------------------------------------------------------------------------------

                SELECT
                V.OBJECT_VALUE.GETCLOBVAL()
                FROM
                V_DEPARTMENTS_XML V;

------------------------------------------------------------------------------------


5. Consulta sobre vistas XMLType

Buscar un departamento llamado "Administración".

------------------------------------------------------------------------------------




                  SELECT
                    T.GETCLOBVAL()
                  FROM
                   V_DEPARTMENTS_XML D,
                    XMLTABLE ( 'for $r in /Department[Name="Administration"]
                         return $r'
                     PASSING OBJECT_VALUE
                      )  T;

------------------------------------------------------------------------------------



5. Ahora buscar la ubicación del departamento de Marketing.


------------------------------------------------------------------------------------

           SELECT
                 T.GETCLOBVAL()
            FROM
               V_DEPARTMENTS_XML D,
               XMLTABLE ( 'for $r in /Department[Name="Marketing"]
                     return $r/Location'
                    PASSING OBJECT_VALUE
                 )   T;

------------------------------------------------------------------------------------

 
***
