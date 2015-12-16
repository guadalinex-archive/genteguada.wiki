**Segundo motor grafico y cliente/servidor analizado como candidato para la base del juego.**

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
 
<a name="Bateria"/>
Batería de test para motores gráficos
=
<a name="Observaciones"/>
Observaciones
=
 
**Nombre del Motor**
SWT (isométrico / 3D) Isométrico 2D

<a name="Cliente"/> 
Cliente
=
 
**Requisitos mínimos**
Navegador de internet moderno. (Firefox, Explorer 7, Opera, Safari)


**¿Necesita la instalación de librerías adicionales o configuración específica?**
No, no requiere de ningún tipo de librerías

 <a name="Servidor"/>
Servidor
=
 
**Requisitos mínimos**
- No probado, pequeños.

<a name="Pruebas"/> 
Pruebas de carga del servidor
=
 
**Máximo número de usuario conectados**
No limitado, escala con el número de procesos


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
Gif Animados, huesos

<a name="Fisica"/> 
Física
=
 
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
MP3. wav

<a name="Red"/> 
Red
=
 
**Puerto utilizado**
Dos cualquiera. El de apache y cualquier otro para comet

<a name="BaseDeDatos"/> 
Base de datos
=
 
**Base de datos utilizada**
Cualquiera

 <a name="InterfazUsuario"/>
Interfaz de usuario
=
 
**Lenguaje de script utilizado**
Smalltalk. Traducción a javascript en la parte cliente

 
Test en base a los requisitos solicitados por el cliente=
 
**Desplazamiento**


**¿Se puede desplazar en diagonal?**
Si.


**¿Se pueden coger objetos?**
Si.


**¿Se pueden dejar objetos?**
Si.


**¿Se pueden empujar objetos?**
Si.


**¿Se pueden apilar objetos?**
No, pero se puede programar


**¿Se pueden recoger objetos?**
Si.


**¿De qué forma se almacenan los objetos recogidos?**
Colecciones en el servidor, persistencia en base de datos


**¿Pueden intercambiar objetos los jugadores?**
Si.


**¿Dispone de algún sistema de seguridad en el intercambio de objetos?**
Si.


**¿Se puede saltar?**
No, pero se puede programar


**¿Se puede dormir?**
Si.


**¿Se puede teletransportar?**
Si.


**¿Dispone de chat?**
Si.


**¿Pueden abrir privados los jugadores?**
Pueden mandarse mensajes privados.


**¿Puede enviar el administrador mensajes a todos los usuarios de todas las salas (broadcast)?**
Si.


**¿Dispone de NPC's?**
Si.


**¿De qué modo se almacenan los diálogos de los NPC's?**
En base de datos,


**¿Pueden añadirse/modificarse nuevos diálogos en tiempo de ejecución?**
Si


**¿Dispone de sistema de registro y login?**
Si.


**¿Dispone de sistema de selección de avatares?**
No implementado aún pero lo incluirá


**¿Personajes predeterminados?**
Si.


**¿Aspecto de personajes personalizables?**
Si.


**¿Puede asociar el usuario una imagen a su cuenta de usuario/avatar?**
No implementado, estudiar su aspecto estético


**¿Dispone de un sistema de rango o experiencia?**
No implementado aún, pero fácilmente implementable


**¿Dispone de retos, misiones...?**
No implementado aún, pero fácilmente implementable


**¿De qué forma se almacenan los retos, misiones... ?**
Aun por defenir, se elegira la forma más óptima (Base de datos, ficheros de configuración)


**¿Se pueden añadir/borrar retos, misiones... en tiempo real?**
Si


**¿Se puede expulsar a un usuario del juego?**
Si.


**¿Se pueden añadir/borrar estancias en tiempo real?**
Si


**¿De qué forma se almacenan las estancias?**
Aun por defenir, se elegira la forma más óptima (Base de datos, ficheros de configuración)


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

