Tabla de contenidos
==
* [1 Montando un servidor de GenteGuada](#Montando)
 * [1.1 Hardware](#Hardware)
 * [1.2 Software](#Software)
 * [1.3 Instalación](#Instalacion)
 * [1.4 Interconexión con servidor web](#Interconexion)

 <a name="Montando"/>
Montando un servidor de GenteGuada
=
<a name="Hardware"/> 
Hardware
==
 
Necesitamos un servidor con buena conectividad. No hay grandes necesidades de disco duro, ni -por el momento- de memoria RAM.

 <a name="Software"/>
Software
==
 
Gente Guada está probado sobre servidores Debian 4.0 y sobre Guadalinex V5.


Requiere la presencia de python 2.4


<br>

 <a name="Instalacion"/> 
Instalación
==
 
Lo primero es descargar y descomprimir el archivo [genteguada-server](http://forja.guadalinex.org/frs/?group_id=34).


Lo arrancamos con

 
<pre> ggserver -P puerto

</pre>
 
y podremos ver en la salida estándar los mensajes del servidor.


Para arrancar los servicios de interconexión con el servidor web, el comando es:

 
<pre> ggHttpServer -P puerto

</pre>
 
  <a name="Interconexion"/>
Interconexión con servidor web
==
 
Gente Guada se comunica en ambos sentidos con un servidor web.

 
* Para validar usuarios (Gente Guada ? Web): ggserver accede al servidor web mediante una petición de tipo cgi y obtiene a cambio la aceptación del usuario y datos adicionales sobre si es usuario normal o administrador y su nivel de participación en los foros de Guadalinex.
 
* Para obtener información del juego (Web ? Gente Guada): el servidor web puede obtener información de un usuario concreto y permitir el canje de premios virtuales por reales.
 
<pre> host:puerto/cgi/exportplayer.py?user=nombreusuario

</pre>
 
* Para eliminar un regalo del inventario de un usuario (Web ? Gente Guada): es posible eliminar un regalo canjeado por usuario mediante un usando esta URL.
 
<pre> host:puerto/cgi/removegift?user=nombreusuario&amp;id=idregalo

</pre>
 
* Para eliminar un usuario (Web ? Gente Guada): un usuario se puede eliminar del juego con esta URL.
 
<pre> host:puerto/cgi/removeplayer?user=nombreusuario

</pre>
 
<br>

