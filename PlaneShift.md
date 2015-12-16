
** Tercer motor grafico y cliente/servidor analizado como candidato para la base del juego.**

 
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
PlaneShift Tipo (isométrico / 3D)3D

 <a name="Cliente"/> 
Cliente
=
 
**Requisitos mínimos**
Linux (2.6 kernel, glibc 2.4), T.Grafica acel. 3D Geforce 4 o superior, CPU de 1.5 GHz, 1 GB de RAM, 1 GB de HD, Conexión de banda ancha


**¿Necesita la instalación de librerías adicionales o configuración específica?**
No.

 <a name="Servidor"/> 
Servidor
=
 
**Requisitos mínimos**
Linux (2.6 kernel, glibc 2.4), CPU de 2.66 GHz, 1GB de RAM, 80 MB de HD; Jam, Cal3D, Crystal Space, Crystal Entity Layer, MySQL 5.0, WordNet 2.1

  <a name="Pruebas"/>
Pruebas de carga del servidor
=
 
**Máximo número de usuario conectados**
No limitado.


**Máximo número de objetos por estancia**
No limitado.


**Máximo número de habitaciones por mundo**
No limitado.


**Máximo número de mundos simultáneos**
No limitado.

 <a name="Grafico"/> 
Gráfico
=
 
**Animación personajes (huesos o keyframes)**
3D

 <a name="Fisica"/> 
Física
=
 
**¿Posee detección de colisiones?**
Si.


**¿Posee sistema de partículas?**
Si.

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
UDP 7777

 <a name="BaseDeDatos"/> 
Base de datos
=
 
**Base de datos utilizada**
MySQL 5.0

 <a name="InterfazUsuario"/> 
Interfaz de usuario
=
 
**Lenguaje de script utilizado**
Lenguaje propio.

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
Si.


**¿Se pueden apilar objetos?**
En el inventario si, pero no en el mundo.


**¿Se pueden recoger objetos?**
Si.


**¿De qué forma se almacenan los objetos recogidos?**
Base de datos MySQL en el servidor.


**¿Pueden intercambiar objetos los jugadores?**
Si.


**¿Dispone de algún sistema de seguridad en el intercambio de objetos?**
No.


**¿Se puede saltar?**
Si.


**¿Se puede dormir?**
Si.


**¿Se puede teletransportar?**
Si.


**¿Dispone de chat?**
Si.


**¿Pueden abrir privados los jugadores?**
Si.


**¿Puede enviar el administrador mensajes a todos los usuarios de todas las salas (broadcast)?**
Si.


**¿Dispone de NPC's?**
Si.


**¿De qué modo se almacenan los diálogos de los NPC's?**
En la base de datos del servidor.


**¿Pueden añadirse/modificarse nuevos diálogos en tiempo de ejecución?**
No. Requiere reiniciar el servidor.


**¿Dispone de sistema de registro y login?**
Si.


**¿Dispone de sistema de selección de avatares?**
Si.


**¿Personajes predeterminados?**
Si.


**¿Aspecto de personajes personalizables?**
Si.


**¿Puede asociar el usuario una imagen a su cuenta de usuario/avatar?**
Posibilidad de modificar el interfaz.


**¿Dispone de un sistema de rango o experiencia?**
Si.


**¿Dispone de retos, misiones...?**
Si.


**¿De qué forma se almacenan los retos, misiones... ?**
En la base de datos del servidor.


**¿Se pueden añadir/borrar retos, misiones... en tiempo real?**
No. Requiere reiniciar el servidor.


**¿Se puede expulsar a un usuario del juego?**
Si.


**¿Se pueden añadir/borrar estancias en tiempo real?**
No.


**¿De qué forma se almacenan las estancias?**
Mediante imágenes .png.


**¿Se pueden añadir/borrar objetos en tiempo real?**
Si.


**¿De qué forma se almacenan los objetos?**
Base de datos MySQL en el servidor.


**¿Se puede limitar el número de usuarios por estancia?**
No limitado.


**¿Se pueden conocer los usuarios conectados?**
Si.


**¿Dispone de sistema de administración propio?**
Si, mediante comandos.


**¿Dispone de sistema de log?**
Si.


**¿Por usuario?¿Por estancia?¿Por mundo?**
Por usuario y por servidor.


<br>

  
