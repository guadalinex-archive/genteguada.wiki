Aplicación que gestiona la comunicación y los eventos de los distintos jugadores del sistema. En principio estudiamos la posibilidad de utilizar
alguna librería que nos resolviese el problema, probamos con twisted ([http://www.twistedmatrix.com](http://www.twistedmatrix.com)), pero al final nos hemos decantado por realizar nosotros mismos el servidor de eventos distribuidos (todavía en desarrollo), además también hemos desarrollado un servidor RPC para que los clientes puedan ejecutar métodos del servidor como si estuvieran trabajando en local. Esta aplicación se distribuye en el paquete “genteguada-server” y sus dependencias son las siguientes:

 
* python
* genteguada-common
 
<br>
