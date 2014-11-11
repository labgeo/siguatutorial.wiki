##  Configuración del esquema de atributos  
  
El resultado de la práctica anterior es un conjunto de datos válidos geométrica y topológicamente, pero no así desde el punto de vista de su esquema de atributos alfanuméricos, que en todo caso debe coincidir con el esquema de la entidad **sig0015pb** definida en la base de datos PostgreSQL / PostGIS. Aunque lo podemos definir de forma manual, en esta última práctica veremos cómo automatizar la configuración de dicho esquema.  
  
Para ello disponemos de una exportación directa de la entidad PostGIS **sig0015pb** a formato *shape*. Descargamos el archivo comprimido haciendo click con el botón derecho y seleccionando ***Guardar enlace como*** en el siguiente enlace:  
[https://github.com/labgeo/siguatutorial/raw/master/data/sig0015pb.zip](https://github.com/labgeo/siguatutorial/raw/master/data/sig0015pb.zip)  
  
A continuación descomprimimos en nuestro directorio de usuario y comprobamos que hemos obtenido un fichero **sig0015pb.shp**.  

Hecho esto, accedemos de nuevo a OpenJUMP y abrimos 2 ficheros *shape*:  
* El que acabamos de descargar y contiene el esquema de atributos de referencia (**sig0015pb.shp**).  
* El resultado de la poligonización de la práctica anterior (**sig0015pb_ampliacion.shp**).  
  
Ponemos la capa **sig0015pb** en modo **Editable**.  
  
![https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0201.png](https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0201.png)  

Hacemos la mismo para la capa **sig0015pb_ampliacion**.  
  
![https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0202.png](https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0202.png)  
  
Accedemos al editor de esquemas de la capa **sig0015pb** desde el menú contextual **Esquema > Vista / Edición del esquema**.  
  
![https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0203.png](https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0203.png)  
  
Borramos el campo ***gid*** y pulsamos **Aplicar** para modificar el esquema. El campo ***gid*** es una secuencia autonumérica que, por convención, constituye la clave primaria de toda entidad PostGIS. A la hora de volcar datos, es nuestro servidor PostgreSQL/PostGIS quien se encarga de generar automáticamente un ***gid*** único para cada registro insertado. Por tanto, dicho campo no debe estar definido en origen.  
  
![https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0204.png](https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0204.png)  
  
Seguidamente, creamos una copia en memoria del esquema de referencia de la base de datos geográfica. Esto se consigue ejecutando **Esquema > Copiar Esquema** desde el menú contextual de la capa **sig0015pb**.  
  
![https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0205.png](https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0205.png)  
  
A continuación aplicamos dicho esquema de referencia a la capa de polígonos de la ampliación de la planta del edificio con el que venimos trabajando. Para ello ejecutamos **Esquema > Pegar Esquema** desde el menú contextual de la capa **sig0015pb_ampliacion**.  
  
![https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0206.png](https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0206.png)  
  
Sólo resta comprobar que el esquema de atributos de la ampliación de la planta de nuestro edificio es conforme al esquema de referencia. Por tanto, accedemos al editor de esquemas de la capa **sig0015pb** desde el menú contextual **Esquema > Vista / Edición del esquema**.  
  
![https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0207.png](https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0207.png)  
  
Por último, comprobaremos que existe un campo ***ID*** que es ajeno al esquema de referencia. Este campo es el identificador de *cara topológica* que se almacena al exportar a formato *shape* la capa resultante de la estructura de *grafo plano*. Borramos el campo ***ID*** y pulsamos **Aplicar** para modificar el esquema.  
  
![https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0208.png](https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0208.png)  
  
