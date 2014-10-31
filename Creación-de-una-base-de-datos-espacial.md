Iniciamos el PgAdmin y en la ventana principal seleccionamos el servidor de base de datos al cual nos queremos conectar, en nuestro caso será localhost.

![https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup01.png](https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup01.png)

Para conectarnos al servidor nos pedirá la password introducido durante la instalación.

![https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup02.png](https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup02.png)

Una vez conectado seleccionamos el nodo del árbol donde pone **Databases**, sobre éste clicamos el botón derecho del ratón y seleccionamos **New database**.

![https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup03.png](https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup03.png)

El nombre de la nueva base de datos, será **sigua**, todo en minúsculas.

![https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup04.png](https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup04.png)

En la pestaña **Definition**, nos aseguramos que la codificación sea UTF8 y clicamos el botón OK para crear la base de datos.

![https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup05.png](https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup05.png)

Una vez creada, seleccionamos el nodo **Extensions**, botón derecho y seleccionamos **New Extension...** y se abrirá una nueva ventana.

![https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup06.png](https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup06.png)

En esta nueva ventana seleccionamos la extensión de **PostGIS** y presionamos el botón **OK**.

![https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup07.png](https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup07.png)

Ya tenemos la base de datos creada y con la extensión de PostGIS cargada. Seleccionamos el nodo de la base de datos **sigua** y luego seleccionamos el botón de **Execute arbitrary SQL queries**.

![https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup08.png](https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup08.png)

Desde el administrador de consultas, seleccionamos

[https://github.com/labgeo/siguatutorial/raw/master/data/sig0015pb.sql](https://github.com/labgeo/siguatutorial/raw/master/data/sig0015pb.sql)

![https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup09.png](https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup09.png)

![https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup10.png](https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup10.png)

![https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup11.png](https://github.com/labgeo/siguatutorial/blob/master/img/dbsetup11.png)