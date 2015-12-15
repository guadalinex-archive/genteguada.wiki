Tabla de contenidos 
==

 * [1 RESUMEN DE REQUISITOS] (#Resumen)
   * [1.1 1. General](#General)
   * [1.2 2. Requerimientos del sistema cliente](#cliente)
   * [1.3 3. Requerimientos del sistema servidor](#servidor)
   * [1.4 4. Arte gráfico](#arte)
   * [1.5 5. Jugabilidad](#jugabilidad)
   * [1.6 6. Administración](#administracion)
   * [1.7 7. Diseño](#diseño)

 
 <a name="Resumen"/>
RESUMEN DE REQUISITOS 
=
 <a name="General"/> 
1. General 
==
 
1.1 Realización de un videojuego colaborativo on line en la que los jugadores formen una comunidad virtual en la que puedan chatear entre ellos y cooperar en la realización de juegos.

<a name="cliente"/>  
2. Requerimientos del sistema cliente
==
 
2.1 Los menos exigentes posibles.
No superiores a los actualmente requeridos para la instalación de Guadalinex V4.

 <a name="servidor"/> 
3. Requerimientos del sistema servidor
==
 
3.1 Aún por determinar. En función del estudio según el game engine seleccionado.

<a name="arte"/>  
4. Arte gráfico 
==
 
4.1 El diseño de los personajes que manejarán los jugadores, así como de los NPC's tendrán un diseño sencillo, del mismo estilo que el aspecto de los Mii (personajes del sistema Wii) o de los personajes del Habbo Hotel. 
Se dará prioridad a la jugabilidad frente a la espectacularidad gráfica.
Antes de proceder al diseño digital se enviarán los bocetos para que lo apruebe la cadena de validaciones.


4.2 El mundo en el que se moverán los personajes e interactuarán con el resto de jugadores, tendrá la forma de la Comunidad Autónoma Andaluza.

 
<pre> 1.¿De cuántos escenarios/habitaciones consta el mundo?
 2.¿Qué temáticas para cada escenario/habitación?

</pre>
 
4.3 Como sabe disponemos de parámetros configurables para la creación del avatar, estos son: género, color de pelo, máscara, tamaño cabeza, color camiseta o color de vestido, camiseta o vestido de manga larga o corta, color de pantalón, pantalón largo o corto y color de zapatos. ¿El estilo de peinado lo quieres también configurable tanto para chico como para chica, además de que se pueda seleccionar el color del pelo? o es suficiente con tener uno por defecto al que se le cambie el color como ya ha sido diseñado. En el caso de que querer diferentes estilos ¿cuántos tipos de peinado para cada personaje?, en caso contrario ¿de cuántos colores dispone el usuario para personalizar el cabello?


4.4 Al igual que con los tipos o estilos de peinados, ¿quieres que haya diferentes diseños de camisetas, vestidos, pantalones y zapatos a los que se les pueda además seleccionar el color? (ejemplo: camiseta con el pingüino de guadalinex, pantalones de chándal, vestido con flores, ...), o es suficiente con cambiar de color estas prendas. En el caso de querer diferentes estilos ¿cúantos diseños para cada prenda?, en caso contrario ¿de cuántos colores dispone el usuario para personalizar estas prendas?


4.5 ¿Cuántas caretas por defecto quieren?


4.6 Pensando en el diseño del entorno de los escenarios ¿Qué temática quieren para los escenarios? ¿urbana?, Con atrezo de árboles, bancos, fuentes, farolas, ...


4.7 ¿Quieren dar la posibilidad que el usuario pueda modificar su avatar en mitad del juego?

 <a name="jugabilidad"/> 
5. Jugabilidad 
==
 
5.1 El usuario deberá registrarse en el sistema, requiriéndose únicamente la posesión de una cuenta en [http://www.guadalinex.org](http://www.guadalinex.org]), y aceptando y comprendiendo las condiciones legales que se mostrarán en la pantalla de registro.


5.2 El jugador podrá personalizar su personaje mediante un sistema de avatares o bien situar una fotografía suya en la zona que corresponde a la cara del personaje.
El requisito de inserción de fotografía sujeto al motor de juego finalmente seleccionado.


5.3 El jugador dispondrá de las siguientes mecánicas de juego: desplazamiento, salto, coger objetos, dejar objetos, recoger objetos, dormitar, chatear e intercambiar objetos con otros jugadores.
El requisito de salto está sujeto al motor de juego finalmente seleccionado.


5.4 Los jugadores dispondrán de un sistema de rangos como indicador de experiencia.

 
<pre> 1.¿De cuántas y de qué categorías se compone el sistema de rango?
 2.¿Qué criterio se utiliza para aumentar de rango? (antigüedad en el registro, horas de juego, puntos conseguidos, puntos canjeados, ...)

</pre>
 
5.5 Se dispondrá de diferentes NPC's repartidos por los escenarios que realizarán al jugador diversas preguntas de trivial.

 
<pre> 1.URL del servicio web que proporciona las preguntas de trivial.
 2.¿Cuántas preguntas proporciona el NPC al jugador?¿una?¿Una serie de cinco preguntas?¿diez?
 3.¿Se asocian puntos ante una respuesta correcta?
 4.¿Qué criterio se utiliza para la obtención de puntos?¿Puntos por serie de preguntas acertadas?¿Puntos por pregunta acertada?

</pre>
 
5.6 Se dispondrá de diferentes objetos coleccionables repartidos por los escenarios ocultos o no. Cada objeto podrá ser un objeto completo o parte de un objeto completo, teniendo asociado un valor en puntos que el usuario podrá canjear por regalos materiales.

 
<pre> 1.¿Qué objetos se quieren dividir?
 2.¿De cuántas partes se compone cada objeto divisible?
 3.¿Los puntos asociados a los objetos son por la posesión de todas las partes que conforman un objeto?¿o se le asocian puntos a cada una de las partes que conforman el objeto?
 4.Aún no siendo objetos divisibles se propone la colección de una cifra significativa asociada a determinados objetos (p.e. doce uvas de la suerte, siete maravillas...)

</pre>
 
5.7 Podrán existir objetos encadenados, es decir, que para el logro de un determinado fin que se plantee en el juego sea necesaria la obtención de una secuencia de objetos.


5.8 Se dispondrá de un sistema de trueque que permita el intercambio de objetos entre jugadores.


5.9 Se dispondrá de un sistema de canjeo de puntos por regalos.
En dicho sistema será únicamente dónde se le solicitarán al usuario sus datos personales con el fin de enviarle los regalos a su domicilio.

 
<pre> 1.¿Desde la vista de administración cómo se desea recibir la información relativa al envío de regalos?¿vía email?¿mediante un log?
 2.¿Con qué frecuencia se le envía dichos datos?¿una vez a la semana?
 3.¿Qué periodo de tiempo se tienen almacenados dichos datos?

</pre>
 
5.10 Se dispondrá de un espacio publicitario en las habitaciones en las que el usuario interesado podrá interactuar con ella abriéndose una ventana del navegador web y redirigiéndolo a una dirección asociada a la imagen mostrada en tal espacio.


5.11 De acuerdo a las especificaciones de utilizar una resolución de 1024x768, que las imágenes para las caretas deben ser identificables y teniendo en cuenta la limitación de 10 jugadores por habitación. ¿De qué tamaño quieren que sean los personajes?


5.12 Tomando la idea tener muchas habitaciones, en las que en cada habitación habrá un máximo de 10 personajes, y las distribuciones del atrezo se realizará de forma pseudo-aletoria. ¿Qué extensión, en celdas, quieren que tenga cada habitación?


5.13 Respecto a la idea de realizar laberintos, ¿cómo quieren que sean? Un único laberinto creado por todas las habitaciones que forman el mundo, o además de éste “gran” laberinto, crear en ciertas habitaciones algún laberinto mas reducido, que ocupe la extensión de una habitación. Si es así ¿cuántos laberintos de este tipo?


5.14 Respecto al chat. Hemos considerado que sea por habitación, en que se mantiene un log de chat por habitación, que funcionaría de la siguiente forma: el usuario al entrar en una habitación, su ventana de chat se limpiaría de las conversaciones mantenidas en la habitación anterior, y pasaría a mostrar las conversaciones de la habitación actual, a partir del momento en el que entra, y las mantenida un tiempo atrás, aún no estando presente. Esta solución proporciona la ventaja de poder enterarse de una conversación mantenida en la ausencia del jugador, pero se “olvida” lo que el personaje dijo o le contestaron en otras habitaciones, ya que se deja de mostrar en el chat. A no ser que el usuario volviese a entrar en dichas habitaciones para volver “recordarlo”.


5.16 Respecto a los NPC que realizan preguntas de trivial ¿qué apariencia quieren que tengan? ¿cuántos personajes de este tipo situamos por habitación? ¿Cual es la URL del servicio web que proporciona las preguntas del trivial?


5.17 En la idea de utilizar objetos encadenados, como son “llave que abre puerta”. ¿Qué otros objetos con este funcionamiento desean utilizar? ¿Todos con dos niveles de encadenamiento?


5.18 ¿Desean utilizar otros NPC con otras funcionalidades? como por ejemplo dar información, consejos o pistas o solo para realizar preguntas de trivial. En caso afirmativo, concretar qué funcionalidades, qué apariencia y cuántos por habitación.


5.18 A parte de las preguntas de trivial y la busqueda de objetos encadenados. ¿Qué otros juegos desean incorporar?


5.19 Ajustándonos a la temática selecionada finalmente para los escenarios, ¿cuántos y qué objetos diferentes dispone el jugador para coleccionar/recoger/intercambiar?


5.20 ¿Cuales de estos objetos serán particionables y cuales mantener como unidad?

 <a name="administracion"/> 
6. Administración 
==
 
6.1 Se dispondrá de un sistema de administración que mediante registro previo del administrador permita las siguientes funcionalidades.


6.2 Ver en cada momento los usuarios conectados.


6.3 Expulsar a un usuario determinado.


6.4 Definir la cantidad de usuarios en cada una de las habitaciones que conforma el mapa.


6.5 Introducir o cambiar la imagen a mostrar y la dirección asociada a los espacios publicitarios.
El requisito de inserción o cambio de anuncio publicitario en tiempo real está en estudio según el motor de juego finalmente seleccionado.


6.6 Insertar objetos o premios en los escenarios mediante un personaje “Todopoderoso” que pueda dirigirse a un escenario/habitación concreto/a.
El requisito inserción de objetos en tiempo real está en estudio según el motor de juego finalmente seleccionado.
1.¿El personaje administrador pasa desapercibido al resto de usuarios? es decir ¿es invisible?


6.7 Enviar mensajes de tipo broadcast a los usuarios conectados.


6.8 Modificación de los puntos asociados a objetos y a regalos.
También los asociados a las preguntas de trivial si se aprueba la cuestión 3 del requisito 5.5.

 <a name="diseño"/> 
7. Diseño 
==
 
7.1 Parte de administración de usuarios realizada en Php o Python.
Este requisito se detallará más adelante, una vez concretadas las tareas a administrar.

