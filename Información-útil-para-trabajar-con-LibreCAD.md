## ¿Qué es LibreCAD?
LibreCAD es una aplicación **CAD 2D** de escritorio multiplataforma (Linux, Windows, OSX).  
Es software libre, se distribuye bajo licencia GPL y se desarrolla de forma colaborativa como proyecto de código abierto en [Github](https://github.com/LibreCAD/LibreCAD).  
LibreCAd no utiliza un formato de datos propio, sino que permite leer y escribir directamente ficheros CAD en formato **DXF** desde la versión R12 hasta la versión 2007. DXF es un estándar *de facto* para el intercambio de datos CAD.  
Para conocer más acerca LibreCAD se puede visitar la [web del proyecto](http://librecad.org).  
También existe un [Manual en línea de la versión 2](http://wiki.librecad.org/index.php/LibreCAD_users_Manual) en desarrollo.  

## Breve guía operativa
A continuación ofrecemos unos cuantas instrucciones simples que nos permitirán operar con el interfaz de usuario y resolver los ejercicios prácticos sin mayores dificultades.

#### Operaciones básicas de visualización
* Haremos girar la rueda del *mouse* para realizar *Zoom acercar* y *Zoom alejar*
* Mantendremos presionada la rueda del *mouse* y moveremos el cursor para desplazar el centro de la vista (*Panning*)
* Para realizar *Zoom* a toda la extensión del dibujo usaremos la herramienta *Ajustar todo* desde el menú *Ver* o desde la barra de botones de visualización

#### Operaciones de selección
* El estado inicial o comando por defecto es escuchar eventos de *click* del *mouse* para **seleccionar geometrías** en la ventana de dibujo
* La selección es acumulativa: si el objeto no estaba previamente seleccionado se añade a la selección; si el objeto estaba previamente seleccionado entonces se deselecciona
* Es posible seleccionar geometrías definiendo una ventana: si la ventana se define de **izquierda a derecha** sólo se seleccionan los objetos totalmente contenidos en la caja; si la ventana se define de **derecha a izquierda** se seleccionan todos los objetos que tocan la caja
* Podemos deseleccionar todo presionando sucesivamente la tecla **[Esc]**

#### Cómo terminar y volver al estado inicial desde un comando activo
Por norma general, cuando estemos ejecutando un comando y necesitemos cancelar o terminar la operativa, presionaremos sucesivamente la tecla **[Esc]** o el **botón derecho** del *mouse* hasta regresar al estado inicial o comando por defecto de la aplicación.

#### ¡Atención a la capa activa!
Los datos CAD suelen estructurarse en **capas**.  
La **capa actual o activa** es la capa de trabajo, es decir, aquella que recibe toda geometría nueva que se digitalice. 
Para completar correctamente los ejercicios prácticos nuestra capa de trabajo es **SIG0015PB_AMPLIACION**. Debemos asegurarnos de que sea siempre nuestra capa actual manteniéndola seleccionada en la *Lista de capas*.  
![https://github.com/labgeo/siguatutorial/blob/master/img/cadwork0001.png](https://github.com/labgeo/siguatutorial/blob/master/img/cadwork0001.png)  
Un simple vistazo a la barra inferior de estado también nos informa en todo momento de cuál es la capa actual.  
![https://github.com/labgeo/siguatutorial/blob/master/img/cadwork0002.png](https://github.com/labgeo/siguatutorial/blob/master/img/cadwork0002.png)
