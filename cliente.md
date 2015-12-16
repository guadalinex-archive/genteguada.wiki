Aplicación isométrica realizada con la librería pygame ([http://www.pygame.org](http://www.pygame.org)), la cual le permite al usuario mover su “avatar” en distintas estancias e ir interactuando con los demás jugadores del juego. Al igual que en el servidor, hicimos pruebas con la librería twisted ([[http://www.twistedmatrix.com]]), pero al final hemos creado nuestro propio sistema RPC y de eventos distribuidos. En este modulo podemos encontrar la parte cliente de nuestro sistema de comunicación. Esta aplicación se distribuye en el paquete “genteguada-client” y sus dependencias son las siguientes:

 
* python
 
* python-pygame
 
* genteguada-common
  