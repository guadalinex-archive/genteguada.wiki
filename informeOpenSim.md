  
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
 
El segundo de los motores gráficos analizados es Second Life, en concreto los motores de servidor OpenSim y los clientes FirstLook y SecondLife. Esta combinación de motores incluye un interfaz gráfico 3D, arquitectura cliente/servidor, y todas las funcionalidades propias del juego. El código de clientes y servidores están escrito en lenguaje C#.

 <a name="Graficos"/> 
Gráficos
==
 
SecondLife emplea gráficos 3D de corte realista, con la posibilidad de editarlos y darles el tono que se desee. Su motor 3D permite mostrar los elementos con detalle y configurar el grado de detalle deseado. Sin embargo, este motor presenta problemas de rendimiento con tarjetas gráficas ATI. Se prevee que en siguientes versiones de los clientes se comiencen a paliar estos problemas.

 <a name="Sonido"/> 
Sonido
==
 
SecondLife emplea sonidos almacenados en librerías de la aplicación. Además, permite streaming de audio y video configurables por el usuario, aunque estas características presentan algunos problemas.

 <a name="Jugabilidad"/> 
Jugabilidad
==
 
La pantalla normal de juego muestra a nuestro personaje con perspectiva en tercera persona. Mediante el uso de ratón y teclado podemos mover la cámara alrededor de nuestro avatar o de objetos a la vista. En el interfaz encontramos también una serie de botones con comandos básicos, una zona de chat, y un menú superior con varias opciones del juego, susceptible de ser reemplazado con otros botones.


El movimiento del personaje se realiza con las flechas direccionales del teclado, y este puede andar hasta su destino, volar o teleportarse. Esto es una ventaja puesto que permite construir elementos a grandes distancias entre si sin hacer que el usuario tarde en moverse de uno a otro.


El motor de SecondLife también permite la creación de objetos, tanto por parte de un administrador como por un simple usuario. Estos objetos pueden modificarse mediante un panel de propiedades y es posible añadirles scripts para modificar sus acciones o propiedades. Estos objetos pueden ser colocados en el juego, almacenados en el inventario o eliminados después de cierto tiempo.

 <a name="Montaje"/> 
Montaje e implementación
==
 
La última versión del servidor OpenSim es la 0.5, lanzada a finales de 2007, y son necesarias varias aplicaciones externas para ponerla en funcionamiento, incluida una base de datos MySQL. Una vez instalado y creadas las bases de datos, el servidor lanzará 4 servicios para iniciar la aplicación.

 <a name="Creacion"/> 
Creación y mantenimiento de contenidos
==
 
Los datos de los usuarios son almacenados en el servidor en una base de datos MySQL. Cualquier usuario puede crear contenidos en tiempo real, desde un balon hasta un edificio, y la persistencia de estos puede ser configurada por el servidor. Los objetos pueden almacenarse en el inventario o en el terreno, en cuyo caso se almacenarán en MySQL o en un xml.

 <a name="Desarrollo"/> 
Desarrollo y estado de la comunidad
==
 
El desarrollo del servidor OpenSim tiene mucha actividad, con mejoras constantes y una comunidad abierta. En cuanto a los clientes, uno de ellos está desarrollado por los propios creadores de Second Life, que mantienen abierto su foro de desarrollo a la comunidad, con feedback continuo.

 <a name="Valoracion"/>
Valoración final
==
 
Tanto el servidor como los clientes estudiados están en fase de desarrollo, si bien la mayoría de sus funcionalidades ya están implementadas, y la existencia de una comunidad amplia y abierta de desarrolladores facilita la resolución de problemas y la introducción de mejoras. Además, la herramienta de creación de objetos da una gran facilidad a los desarrolladores para introducir nuevos elementos de forma continua y proporciona al usuario la posibilidad de crear objetos para él o para la comunidad. Por último, el caracter del juego, orientado a la colaboración y a la interacción social, parece ajustarse bastante a la idea original de este proyecto.

  
 