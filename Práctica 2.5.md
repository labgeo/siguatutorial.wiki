## Generación del grafo topológico y poligonización  
  
El objetivo de esta práctica es obtener un fichero *shape* de polígonos que representen tanto los cerramientos como las estancias de la ampliación de la planta baja del edificio con el que estamos trabajando.  
Para ello ejecutamos OpenJUMP y cargamos el fichero *shape* creado en la práctica anterior (*working_clean.shp*), es decir, el resultado de la secuencia de comandos GRASS de limpieza topológica.  

![https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0101.png](https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0101.png)  
  
A continuación abrimos desde el menú **Herramientas > Edición Geometría > Convertir** la herramienta ***Grafo Plano***.  
  
![https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0102.png](https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0102.png)  
  
Esta herramienta permite generar en memoria una estructura de tipo *arco/nodo* en la que se almacena topología vectorial. El *input* es la capa **working_clean** que acabamos de cargar y, como parámetro de salida, únicamente marcamos **Calcular caras**. Presionamos **OK**  para ejecutar.  
  
![https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0103.png](https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0103.png)  
  
El resultado es una capa denominada ***working_clean_Cara*** con la representación geométrica de las 72 *caras topológicas* que conforman la ampliación de la planta de nuestro edificio.  
  
![https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0104.png](https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0104.png)  
  
Para terminar, guardamos en disco la capa ***working_clean_Cara*** como un fichero *shape* denominado ***sig0015pb_ampliacion.shp***, donde se almacenarán las 72 *caras topológicas* resultantes como un conjunto de polígonos adyacentes. Este conjunto es válido para representar la ampliación de la planta del edificio en la base de datos geográfica, tanto desde el punto de vista geométrico como desde el  topológico.  
  
![https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0105.png](https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0105.png)  
  
