La instalación de PostgreSQL en Windows es sencilla. Descargamos el instalador y lo ejecutamos. Obtendremos entonces una pantalla de bienvenida:

![https://github.com/labgeo/siguatutorial/blob/master/img/pginstall01.png](https://github.com/labgeo/siguatutorial/blob/master/img/pginstall01.png)

Avanzamos en la instalación hasta que nos pregunte por la contraseña del usuario postgres. 

![https://github.com/labgeo/siguatutorial/blob/master/img/pginstall04.png](https://github.com/labgeo/siguatutorial/blob/master/img/pginstall04.png)

Seguimos con la instalación y lo siguiente será instalar el Stack Builder que permite instalar software adicional.

![https://github.com/labgeo/siguatutorial/blob/master/img/pginstall08.png](https://github.com/labgeo/siguatutorial/blob/master/img/pginstall08.png)

Antes de instalar el software adicional deberemos seleccionar en que servidor de PostgreSQL vamos a añadir el nuevo software (si tenemos más de uno). Por defecto nos coge el que acabamos de instalar.

![https://github.com/labgeo/siguatutorial/blob/master/img/pginstall09.png](https://github.com/labgeo/siguatutorial/blob/master/img/pginstall09.png)

Y ahora dentro de la lista de software a instalar que nos muestra vamos a **Spatial Extensions** y seleccionamos **PostgGIS**:

![https://github.com/labgeo/siguatutorial/blob/master/img/pginstall10.png](https://github.com/labgeo/siguatutorial/blob/master/img/pginstall10.png)

Preguntará el usuario y contraseña de la base de datos donde se añadirá la extensión con las funciones espaciales. El usuario postgres, y la contraseña la introducida al inicio de nuestra instalación.

![https://github.com/labgeo/siguatutorial/blob/master/img/pginstall16.png](https://github.com/labgeo/siguatutorial/blob/master/img/pginstall16.png)

Y seguimos avanzando en la instalación presionando el botón siguiente hasta su finalización.