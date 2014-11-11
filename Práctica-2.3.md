## Importar datos al proyecto GRASS

Vamos a importar datos a nuestro espacio de trabajo de GRASS. Usamos el botón **Abrir herramientas de GRASS**.

![https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0301.png](https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0301.png)

Se abrirá un cuadro de diálogo, y en la pestaña **Árbol de módulos** y desplegamos el nodo ***Importar vectorial a GRASS***, seleccionamos la primera opción **Importar vectorial cargado** y presionamos el botón **Cerrar**.

![https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0302.png](https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0302.png)

Le damos un nombre para el mapa vectorial de salida, que será *working* y le damos a **Ejecutar**

![https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0303.png](https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0303.png)

La salida en pantalla de este comando deberá darnos el mensaje de ***Finalizado correctamente***. Para terminar le damos al botón **Cerrar** pero del comando que acabamos de ejecutar, no el del cuadro de diálogo.

![https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0304.png](https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0304.png)

Vamos ahora a ejecutar una serie de comandos de corrección. Es importante seguir el orden que se establece puesto que el resultado de cada operación será el fichero de inicio del siguiente comando.

El primer comando que vamos a ejecutar es ***v.clean.break*** cuya función es crear nodos donde hay intersecciones de líneas.
Seleccionamos la capa importada *working* y le damos como nombre de salida al fichero *working_break* y le damos al botón **Ejecutar**.

![https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0305.png](https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0305.png)

El siguiente comando es ***v.clean.snap** que atrapa los nodos situados a una determinada tolerancia (5 cm). Usamos como fichero de entrada el anterior de la operación anterior, este es *working_break* y como nombre de fichero de salida *working_snap* y donde pone **Threshold** y le damos *0.05* de tolerancia. Y pulsamos el botón **Ejecutar**.

![https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0306.png](https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0306.png)

El siguiente comando que vamos a utilizar es ***v.clean.fmdangles*** que sirve para eliminar nodos colgados de una línea. Usamos como fichero de entrada el anterior de la operación anterior, este es *working_snap* y como nombre de fichero de salida *working_rmdangles* y donde pone **Threshold** y le damos *0.15* de tolerancia. Y pulsamos el botón **Ejecutar**.

![https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0307.png](https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0307.png)

El siguiente comando que vamos a utilizar es ***v.clean.rmdupl*** que elimina geometrías duplicadas. Usamos como fichero de entrada el anterior de la operación anterior, este es *working_rmdangles* y como nombre de fichero de salida *working_rmdupl* y pulsamos el botón **Ejecutar**.

![https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0308.png](https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0308.png)

El siguiente comando que vamos a utilizar es ***v.clean.rmline*** que elimina las líneas de longitud 0. Usamos como fichero de entrada el anterior de la operación anterior, este es *working_rmdupl* y como nombre de fichero de salida *working_rmline* y pulsamos el botón **Ejecutar**.

![https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0309.png](https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0309.png)

El siguiente comando que vamos a utilizar es ***v.clean.rmsa*** que elimina pequeños ángulos entre líneas y nodos. Usamos como fichero de entrada el anterior de la operación anterior, este es *working_rmline* y como nombre de fichero de salida *working_rmsa* y pulsamos el botón **Ejecutar**.  Por último cerramos la pestaña usando su botón **Cerrar**.

![https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0310.png](https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0310.png)

La pestaña ***Explorador*** nos muestra las operaciones que acabamos de realizar y para terminar presionamos el botón **Cerrar**.

![https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0311.png](https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0311.png)

Se nos habrán añadido cada una de los ficheros que hemos ido creando en cada operación, y vamos a exportar el resultado a formato shape. Desde el TOC de capas botón derecho del ratón sobre el último fichero que hemos creado, y seleccionamos **Guardar como...**

![https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0312.png](https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0312.png)

El formato que seleccionaremos es ***Archivo shape de ESRI***, de nombre le damos *working_clean* y presionamos el botón **Aceptar**.

![https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0313.png](https://github.com/labgeo/siguatutorial/blob/master/img/qgiswork0313.png)
