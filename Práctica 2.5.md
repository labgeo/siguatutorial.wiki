## Generación del grafo topológico y poligonización  
  
El objetivo de esta práctica es obtener un fichero *shape* de polígonos que representen tanto los cerramientos como las estancias de la ampliación de la planta baja del edificio con el que estamos trabajando.  
Para ello ejecutamos OpenJUMP y cargamos el fichero *shape* creado en la práctica anterior (*working_clean.shp*), es decir, el resultado de la secuencia de comandos GRASS de limpieza topológica.  

![https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0101.png](https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0101.png)  
  
A continuación abrimos desde el menú **Herramientas > Edición Geometría > Convertir** la herramienta ***Grafo Plano***. Esta herramienta permite generar en memoria una estructura de tipo *arco/nodo* en la que se almacena topología vectorial. El *input* es la capa *working_clean* que acabamos de cargar y, como parámetro de salida, únicamente marcamos *Calcular caras*.  
  
![https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0102.png](https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0102.png)  
  
![https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0103.png](https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0103.png)  
  
![https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0104.png](https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0104.png)  
  
![https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0105.png](https://github.com/labgeo/siguatutorial/blob/master/img/openjumpwork0105.png)  
  
