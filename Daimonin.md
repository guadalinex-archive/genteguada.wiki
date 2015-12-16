  De WikiForja   Saltar a [navegación](#), [búsqueda](#) 
** Segundo motor grafico y cliente/servidor analizado como candidato para la base del juego.**

 
{| border="1"
|-
|
Tabla de contenidos
==

* [1 Batería de test para motores gráficos] (#Bateria)
* [2 Observaciones] (#Observaciones)
* [3 Cliente] (#Cliente)
* [4 Servidor] (#Servidor)
* [5 Pruebas de carga del servidor] (#Pruebas)
* [6 Gráfico] (#Grafico)
* [7 Física] (#Fisica)
* [8 Entrada/salida] (#Entrada/Salida)
* [9 Sonido] (#Sonido)
* [10 Red] (#Red)
* [11 Base de datos] (#BaseDeDatos)
* [12 Interfaz de usuario] (#InterfazUsuario)
* [13 Test en base a los requisitos solicitados por el cliente] (#Test)
* [14 Pantallazos] (#Pantallazos)
 
<a name="Bateria"/>
Batería de test para motores gráficos
=
<a name="Observaciones"/>
Observaciones
=
 
**Nombre del Motor**
DAIMONIN
Tipo (isométrico / 3D)
Isométrico 2D

 <a name="Cliente"/>
Cliente
=
 
**Requisitos mínimos**
Procesador: CPU de 350 Mhz, Conexión a Internet de 56kb, 100MB de Disco Duro, Tarjeta gráfica de 8MB


**¿Necesita la instalación de librerías adicionales o configuración específica?**
Requiere la instalación de librerías SDL y SDL_image, además de acceso como root.

 <a name="Servidor"/>
Servidor
=
 
**Requisitos mínimos**
- CPU de 2.0 Ghz, 80MB libres de HD, 1GB de RAM
- Para Map Editor: X, Java, Ant, CVS

<a name="Pruebas"/> 
Pruebas de carga del servidor=
 
**Máximo número de usuario conectados**
No limitado.


**Máximo número de objetos por estancia**
Limitado por el tamaño de la estancia.


**Máximo número de habitaciones por mundo**
No limitado.


**Máximo número de mundos simultáneos**
No limitado.

<a name="Grafico"/> 
Gráfico
=
 
**Animación personajes (huesos o keyframes)**
Frames 2D

<a name="Fisica"/> 
Física
 
**¿Posee detección de colisiones?**
Los personajes y objetos no pueden entrar en el mismo cuadro que otro item.


**¿Posee sistema de partículas?**
No.

 <a name="Entrada/Salida"/>
Entrada/salida
=
 
**¿Uso de teclado?**
Si.


**¿Uso de ratón?**
Si.


**¿Uso de comandos?**
Si.

<a name="Sonido"/> 
Sonido
=
 
**Formato de audio utilizado**
Ogg.

<a name="Red"/> 
Red
=
 
**Puerto utilizado**
TCP 13327

<a name="BaseDeDatos"/> 
Base de datos
=
 
**Base de datos utilizada**
No emplea base de datos.

<a name="InterfazUsuario"/>
Interfaz de usuario
=
 
**Lenguaje de script utilizado**
Lua 5.0

 <a name="Test"/>
Test en base a los requisitos solicitados por el cliente
=
 
**Desplazamiento**


**¿Se puede desplazar en diagonal?**
Si.


**¿Se pueden coger objetos?**
Si.


**¿Se pueden dejar objetos?**
Si.


**¿Se pueden empujar objetos?**
No.


**¿Se pueden apilar objetos?**
No.


**¿Se pueden recoger objetos?**
Si.


**¿De qué forma se almacenan los objetos recogidos?**
Ficheros de texto en el servidor.


**¿Pueden intercambiar objetos los jugadores?**
No.


**¿Dispone de algún sistema de seguridad en el intercambio de objetos?**
No.


**¿Se puede saltar?**
No.


**¿Se puede dormir?**
No.


**¿Se puede teletransportar?**
Si, mediante comandos.


**¿Dispone de chat?**
Si.


**¿Pueden abrir privados los jugadores?**
Pueden mandarse mensajes privados.


**¿Puede enviar el administrador mensajes a todos los usuarios de todas las salas (broadcast)?**
Si.


**¿Dispone de NPC's?**
Si.


**¿De qué modo se almacenan los diálogos de los NPC's?**
Mediante script.


**¿Pueden añadirse/modificarse nuevos diálogos en tiempo de ejecución?**
No, debe reiniciarse el servidor..


**¿Dispone de sistema de registro y login?**
Si.


**¿Dispone de sistema de selección de avatares?**
Dependiente de la raza y sexo elegidos..


**¿Personajes predeterminados?**
Si.


**¿Aspecto de personajes personalizables?**
No.


**¿Puede asociar el usuario una imagen a su cuenta de usuario/avatar?**
Posibilidad de modificar el cliente


**¿Dispone de un sistema de rango o experiencia?**
Si.


**¿Dispone de retos, misiones...?**
Si.


**¿De qué forma se almacenan los retos, misiones... ?**
En scripts almacenados en el servidor.


**¿Se pueden añadir/borrar retos, misiones... en tiempo real?**
No.


**¿Se puede expulsar a un usuario del juego?**
Si.


**¿Se pueden añadir/borrar estancias en tiempo real?**
No.


**¿De qué forma se almacenan las estancias?**
Ficheros de texto creados manualmente o con el editor de mapas..


**¿Se pueden añadir/borrar objetos en tiempo real?**
Si.


**¿De qué forma se almacenan los objetos?**
Incluidos en los ficheros del mapa en el que se encuentran.


**¿Se puede limitar el número de usuarios por estancia?**
Limitado por el tamaño de la estancia.


**¿Se pueden conocer los usuarios conectados?**
Si.


**¿Dispone de sistema de administración propio?**
Si, mediante comandos.


**¿Dispone de sistema de log?**
Si.


**¿Por usuario?¿Por estancia?¿Por mundo?**
Por usuario y por servidor.


<br>


<br>

  
