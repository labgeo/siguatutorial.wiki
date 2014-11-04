Abrimos QGIS y seleccionamos el botón **Añadir capas PostGIS**:

![https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup01.png](https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup01.png)

Se abrirá un nuevo formulario y vamos a **Nueva**:
![https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup02.png](https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup02.png)

En esta nueva ventana introducimos los parámetros con los que nos vamos a conectar a nuestra base de datos sigua. Los campos deben quedar igual que en la siguiente imagen:

![https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup03.png](https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup03.png)

Una vez configurada la conexión a la base de datos usamos el botón **Conectar** para probar esta conexión, si nos devuelve una tabla es que está correcta, y usamos el botón **Cerrar** de este formulario.

![https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup04.png](https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup04.png)

Vamos ahora al administrador de bases de datos de QGIS, para ello dentro de **Bases de datos** > **Administrador de BBDD** > **Administrador de BBDD**.

![https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup05.png](https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup05.png)

Una vez accedamos desplegamos el nodo ***sigua*** y seleccionamos la tabla ***sig0015pb*** y luego abrimos la **ventana SQL**.

![https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup06.png](https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup06.png)

Una vez dentro escribimos la siguiente sentencia SQL:

`Select gid, st_boundary(geometria) as geom from sig005pb;`

La función [st_boundary](http://postgis.refractions.net/documentation/manual-1.4/ST_Boundary.html) nos devolverá los límites de cada geometría. Para ejecutar la consulta le damos al botón **Ejecutar** o presionamos la tecla F5.

Una vez la tenemos hecha, nos mostrará el resultado. Ahora marcamos la opción **Cargar como capa nueva**, y elegimos *gid* como **Columna con valores enteros únicos** y *geometria* como **Columna con geometría**.

Le damos un nombre al archivo, en este caso ***sig0015pb_boundaries*** y le damos al botón **¡Cargar ahora!**.

![https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup07.png](https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup07.png)

Una vez haya sido cargada, la visualizamos, y en el visor de capas, la seleccionamos con el botón derecho y vamos a **Guardar como...** y se nos abrirá un nuevo cuadro de diálogo.

![https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup08.png](https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup08.png)

En este nuevo formulario seleccionamos el formato

![https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup09.png](https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup09.png)

![https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup11.png](https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup11.png)

![https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup12.png](https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup12.png)

![https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup13.png](https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup13.png)

![https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup14.png](https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup14.png)

![https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup15.png](https://github.com/labgeo/siguatutorial/blob/master/img/basedxfsetup15.png)