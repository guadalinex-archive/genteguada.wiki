  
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
 
El primero de los motores gráficos analizados es Daimonin. Este motor incluye un interfaz gráfico 2D con persepectiva isométrica, arquitectura cliente/servidor, y editor de mapas y contenidos. El código de cliente y servidor está escrito en lenguaje C, y el del editor de mapas en Java.

 <a name="Graficos"/> 
Gráficos
==
 
Los gráficos de Daimonin son 2D con perspectiva isométrica, y los sprites de personajes, items y elementos del decorado se encuentran almacenados en librerías del programa. Los gráficos son sencillos, típicos de los antiguos juegos de aventuras de ordenador, dándoles un aspecto propio de un comic, pero haciendo que sea dificil incluir detalles en los personajes, y haciendo dificil mantener una proporción realista entre tamaños de personajes y objetos.


Los gráficos se encuadran en un rombo (perspectiva propia de los motores gráficos de vista isométrica), y en él se muestra unicamente aquello que el personaje puede ver, de forma que el terreno ocultado por elementos de la escenografía permanece oculto. La fluidez de movimientos es limitada, ya que el juego cuenta con pocas animaciones, y la mayoría de gráficos son estáticos. Esto, junto a la forma que tiene de mostrarse el escenario, hace que el movimiento por el mundo de una cierta sensación de brusquedad.

  <a name="Sonido"/>
Sonido
==
 
El motor incluye varios sonidos en formato Ogg para eventos predeterminados, aunque estos son susceptibles de poder ser cambiados. También permite incluir melodias que serán utilizadas como música de fondo durante el juego.

 <a name="Jugabilidad"/> 
Jugabilidad
==
 
La pantalla normal de juego está compuesta por un rombo central donde se mostrará el mapa y nuestro personaje, y una serie de paneles en las esquinas que contendrán el chat, inventario del personaje, información sobre su progreso, etc. Además, incluyen una serie de botones que se activarán en ciertos momentos para poder interactuar con nuestro entorno.


El sistema de movimiento emplea unicamente el ratón. Para mover el personaje, el usuario deberá hacer varios clic por el camino que deseamos tomar, o mantener el botón del ratón apretado en la dirección deseada. El juego se basa en un sistema de casillas (un personaje/item/mobiliario por casilla), lo que hace dificil en ocasiones indicar con exactitud dónde queremos mover al personaje. Esto, además, dificulta la forma de interactuar con NPCs y recoger objetos, ya que deberemos estar en un cuadro adyacente al NPC o justo encima del objeto para poder interactuar con él.

  <a name="Montaje"/>
Montaje e implementación
==
 
El servidor del juego más actualizado es la Beta 4, de 2006, y son necesarias varias aplicaciones externas para ponerlo en funcionamiento. Este requiere de una compilación de su código fuente antes de poder instalar y ejecutarse. Esta misma operación debe realizarse con el cliente del juego. La herramienta de creación de mapas requiere instalación pero no compilación.

  <a name="Creacion"/>
Creación y mantenimiento de contenidos
==
 
Los nuevos contenidos pueden crearse mediante la herramienta de creación de mapas, empleando los gráficos y elementos que allí se encuentran. Dentro del juego se pueden elaborarse scripts asociados a elementos o zonas de juego que realicen diversas funciones. El servidor permite incluir zonas nuevas y modificar otras ya existentes, pero esto requiere el reinicio del servidor. Además, los cambios relativos a direcciones IP, puertos y otros aspectos similares, deben llevarse a cabo primero en el código fuente del servidor, recompilarlo, instalarlo y lanzarlo de nuevo.

  <a name="Desarrollo"/>
Desarrollo y estado de la comunidad
==
 
El motor y su aplicación como juego continúan en desarrollo aunque de forma lenta. Hay un movimiento limitado en la comunidad de desarrolladores de la aplicación, y los cambios, mejoras y arreglos a la funcionalidad tardan en aparecer.

  <a name="Valoracion"/>
Valoración final
==
 
Daimonin presenta un motor estable probado a lo largo de bastante tiempo. Sin embargo, es su veteranía si mayor virtud y su mayor debilidad. Los gráficos son poco atractivos a ojos actuales y su jugabilidad presenta fallos que otras aplicaciones corrigieron hace años. El editor de mapas es una gran herramienta que facilita el trabajo de creación de nuevos contenidos, pero a su vez limita al creador a aquellos elementos incluidos dentro de sus librerías. En cuanto al servidor, este parece ser robusto y estable, pero la necesidad de reiniciar o incluso modificar el código fuente al introducir cambios en el mundo, añaden problemas a la hora de su mantenimiento y manejo diario.

