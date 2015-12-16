 Tabla de contenidos
==
* [1 Introducción](#Introduccion)
* [2 Gráficos](#Graficos)
* [3 Sonido](#Sonido)
* [4 Jugabilidad](#Jugabilidad)
* [5 Montaje e implementación](#Montaje)
* [6 Creación y mantenimiento de contenidos](#Creacion)
* [7 Desarrollo y estado de la comunidad](#Desarrollo)
* [8 Valoración final](#Valoracion)
 
 <a name="Introduccion"/>
Introducción
==
 
El tercero de los motores análizados para nuestro proyecto es PlaneShift. Este está compuesto por un motor gráfico 3D basado en Crystal Space y arquitectura cliente/servidor. Su código fuente está escrito en C++.

 <a name="Graficos"/>
Gráficos
==
 
PlaneShift emplea gráficos 3D realistas en un entorno medieval fantástico. Su motor gráfico es menos elaborado que otras alternativas pero es capaz de reflejar correctamente a los personajes y su entorno. Los personajes se mueven de forma más o menos fluida, aunque sus acciones (saltos, colisiones, relación entre el suelo y los pasos) resultan algo toscas.

 <a name="Sonido"/>
Sonido
==
 
El motor del juego incluye varios sonidos en formato Ogg para eventos del juego, además de melodías que pueden ser utilizadas como música de fondo.

 <a name="Jugabilidad"/>
Jugabilidad
==
 
En la pantalla del juego podemos ver a nuestro personaje en tercera persona, sin posibilidad de rotar la cámara o cambiarla de posición. En la zona superior izquierda de la pantalla encontramos una barra con varios botones para acceder a secciones como inventario, diario de quest, paneles de control, etc. Pulsando uno de ellos se puede mostrar la ventana de chat en la zona inferior derecha. En la zona superior derecha de la pantalla se muestra un cuadro con los niveles de salud, maná y experiencia del personaje, asi como otra información relativa a su progresión. Mediante uno de los botones de la barra superior, podremos mostrar una ventana con el registro de quest o misiones de nuestro personaje, algo muy de agradecer.


El movimiento del personaje puede hacerse mediante el teclado (movimiento continuo mientras se pulsen las teclas de dirección, y varias acciones adicionales) o mediante el ratón (el personaje va donde pinchemos con el puntero). La forma de interactuar con otros jugadores o npcs es pulsando el botón derecho del ratón sobre ellos. Al hacerlo aparecerán varias opciones, tales como hablar, mirar o comerciar.

 <a name="Montaje"/>
Montaje e implementación
==
 
La última versión de PlaneShift es la 0.3.020, lanzada a finales de 2007, y son necesarias varias aplicaciones externas para su instalación y funcionamiento, entre ellas una base de datos MySQL. Tras el inicio del servidor es necesario cargar todos los mapas, items y npcs uno a uno, aunque esto puede hacerse empleando un script. El juego viene con un conjunto de imágenes y sonidos, aunque estos no pueden ser empleados en el proyecto.

 <a name="Creacion"/>
Creación y mantenimiento de contenidos
==
 
Todos los datos de los usuarios y la información referente a NPCs y quest se almacena en la base de datos del servidor. Los administradores pueden incluir nuevas búsquedas en la base de datos en cualquier momento, pero requerirán el reinicio de su servicio correspondiente para poder mostrarlas. Los mapas pueden ser creados y almacenados en el servidor, requiriendo imágenes png para mostrarlos e información sobre su contenido.

 <a name="Desarrollo"/>
Desarrollo y estado de la comunidad
==
 
El motor y el juego PlaneShift siguen en desarrollo con una comunidad que se mueve bastante. Aun asi, la reticencia de los creadores de PlaneShift a que existan otros servidores de este hace que la información y la ayuda acerca del montaje y modificación de un servidor sea escasa.

 <a name="Valoracion"/>
Valoración final
==
 
PlaneShift presenta un motor gráfico correcto, con las opciones básicas y algunos detalles adicionales, aunque existen actualmente motores de mejores características en este aspecto. El hecho de llevar debajo una base de datos MySQL y emplearla para almacenar también información de NPCs y quest facilita la labor de mantenimiento y creación de contenidos. En cuanto a su desarrollo y modificación, la falta de ayuda de los creadores a la hora de montar un servidor de PlaneShift diferente al suyo podría dar lugar a problemas, retrasando algunas etapas del proyecto.

  
