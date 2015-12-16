
Para hacer el juego genteguada, necesitábamos un sistema de eventos distribuidos, y de RPC (Remote Procedure Call), para conseguir la comunicación entre los clientes o vistas, y el servidor o modelo. Simplificando el funcionamiento que necesitamos es el siguiente:

 
* La vista se registra a eventos en el modelo
 
* La vista ejecuta  métodos del modelo a través del RPC,
 
* Ese método puede disparar eventos, que les llegaran a las vistas que estén registradas a ese evento.
 
<br>
Despues de investigar varias librerias, decidimos crearnos nosotros una que unicamente cumpliera con la funcionalidad necesaria para nosotros, ya que todas las demás abarcaban en exceso y no nos permitian adecuarlas a nuestros requisitos. De aquí nace nuestra librería, que la hemos llamado dMVC (distributed model view controller)


dMVC : es una librería de python creada para el juego genteguada que implementa el patrón MVC (Modelo Vista Controlador) de forma distribuida. Características de la librería.

 
* Disponemos de un Modelo, en el cual se pueden registrar eventos, y al ejecutar métodos del modelo, estos pueden disparar eventos.
 
* El Modelo lo podemos usar tanto de manera remota, como local, y su funcionamiento será el mismo.
 
* En caso de usar el modelo de forma remota, es decir existiendo un servidor donde este el modelo y un cliente donde este la vista, los objetos clientes utilizaran métodos del servidor a través de un RPC.
 
<br>
Todavía la librería esta en desarrollo, nos falta hacer mas robusto el server, pero es una primera versión, mas adelante, desarrollaremos un manual de uso, y se completará la documentación.

  
