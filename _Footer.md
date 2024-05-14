INDICE 
1.	Introducción
2.	Descripción del Proyecto
2.1	Antecedentes
3.	Objetivos 
3.1	Objetivos Generales
3.2	Objetivos Específicos 
4.	Alcance del proyecto
4.1	Limitaciones
4.2	Restricciones
5.	Requisitos funcionales 

6.	Requisitos no funcionales 
7.	Tecnologías y Herramientas Utilizadas
7.1	Unity
7.2	Arduino Wifi (ESP32)
7.3	Motores DC
7.4	Servomotores
7.5	Cámara para visualizar el entorno
7.6	Impresora 3D
8.	Arquitectura del sistema 
8.1	Descripción de la integración entre Unity y Arduino 
8.2	Diagrama de la arquitectura del sistema
9.	Planificación y Cronograma 
9.1	Etapas del Proyecto
9.2	Actividades por Etapa
9.3	Recursos Necesarios
9.4	Cronograma de Ejecución
10.	Diseño del Tanque con Componentes Electrónicos 
10.1	Estructura del Tanque 
10.2	Integración de componentes electrónicos 
11.	Diseño y fabricación de Piezas con impresoras 3D 
11.1	Selección de Materiales
11.2	Modelado 3D de las piezas
11.3	Proceso de impresión 3D
12.	Visualización del Entorno en Unity
12.1	Integración de la vista de la cámara en Unity
12.2	Configuración de la visualización
13.	Diseño del Sistema de Control
13.1	Configuración del Arduino WiFi 
13.2	Desarrollo del código para la comunicación entre Arduino y Unity
13.3	Implementación de la lógica de control del tanque

1.	Introducción 
En la intersección entre la electrónica y el desarrollo de videojuegos, surge un proyecto: el desarrollo de un tanque que puede ser controlado y gestionado a través de Unity, una popular plataforma de desarrollo de juegos en 3D. Este proyecto fusiona la ingeniería de hardware con la programación de software para crear una experiencia interactiva única.
El objetivo principal de este proyecto es diseñar un sistema que permita a los usuarios controlar un tanque en un entorno virtual creado en Unity. Para lograr esto, se implementarán varios componentes electrónicos, como motores, sensores y controladores, que interactuarán con el software de Unity a través de una conexión bidireccional.
En primer lugar, se abordará la parte de la electrónica, que involucra la construcción del propio tanque. Esto implica la selección de las impresiones en 3D de todas las piezas del tanque, los motores adecuados para el movimiento del tanque, así como la integración de sensores para la detección de obstáculos y la retroalimentación del entorno. Se explorarán diferentes técnicas de control, como PWM (modulación por ancho de pulso) para el control de velocidad de los motores y el uso de sensores ultrasónicos o de infrarrojos para la detección de obstáculos.
Una vez completada la parte de hardware, se procederá a la fase de desarrollo de software utilizando Unity. Aquí, se creará un entorno virtual que simulará el mundo en el que operará el tanque. Se implementarán controles de usuario que permitan al jugador interactuar con el tanque, como la capacidad de moverse, girar y disparar. Además, se integrarán funciones de inteligencia artificial si se desea tener un modo autónomo para el tanque.
La comunicación entre el hardware y el software será crucial para el éxito del proyecto. Se utilizarán protocolos de comunicación estándar, como Wi-Fi, para establecer una conexión confiable entre el tanque y la aplicación de Unity. Esto permitirá que los comandos enviados desde Unity se traduzcan en acciones físicas realizadas por el tanque, y que los datos recopilados por los sensores se utilicen para actualizar el estado del entorno virtual en tiempo real.
En resumen, el desarrollo de un tanque controlado por Unity es un proyecto emocionante que combina los campos de la electrónica y la programación de videojuegos. A través de esta integración de hardware y software, se busca crear una experiencia inmersiva y educativa que demuestre el potencial de la tecnología en la creación de sistemas interactivos y controlados remotamente.



2.	Descripción del Proyecto

El proyecto consiste en el diseño y construcción de un tanque controlado mediante electrónica y software Unity. Este tanque estará compuesto por diversas piezas impresas en 3D, cada una con dimensiones específicas para ensamblarse y formar la estructura completa del vehículo. Además, se incorporarán componentes electrónicos como Arduino Uno, ESP32 (Arduino WiFi), servomotores, motores DC, LED de alta luminosidad, entre otros, para permitir su funcionamiento y control.

El control del tanque se realizará mediante el uso de teclas y el ratón en Unity. Se integrará una cámara al tanque para visualizar su entorno desde la perspectiva del vehículo.

2.1	Antecedentes
Los avances en la tecnología de impresión 3D han permitido la creación de prototipos y proyectos complejos de manera más eficiente y económica. La combinación de electrónica y software de simulación como Unity ha abierto nuevas posibilidades en el campo de la robótica y la realidad virtual.
Existen numerosos proyectos previos que han explorado la construcción de vehículos controlados remotamente, así como la integración de sistemas electrónicos y software para su operación. Estos antecedentes proporcionan una base sólida para el desarrollo del presente proyecto, permitiendo aprovechar y mejorar las soluciones existentes.

3.	Objetivos:

3.1	Objetivos Generales:
El objetivo general del proyecto es diseñar, construir y programar un tanque controlado electrónicamente utilizando componentes impresos en 3D y software Unity. Se busca crear un sistema funcional y adaptable, capaz de ser controlado de forma remota y visualizado en tiempo real.






3.2	Objetivos Específicos:

•	Imprimir en 3D los componentes del tanque, incluyendo el chasis, las ruedas y otros accesorios necesarios, utilizando materiales resistentes y livianos.

•	Integrar una cámara de alta resolución y baja latencia en el diseño del tanque para proporcionar una vista en primera persona del entorno circundante.

•	Seleccionar y configurar una plataforma de microcontrolador compatible con Wifi, como Arduino con módulo ESP8266, para la comunicación inalámbrica entre el tanque y el dispositivo de control.

•	Desarrollar un programa en Unity que permita la visualización del video en tiempo real transmitido por la cámara del tanque, así como el control remoto del vehículo a través de una interfaz gráfica intuitiva.

•	Realizar pruebas exhaustivas para garantizar el funcionamiento correcto de todos los componentes y la comunicación estable entre el tanque y Unity.

•	Optimizar el rendimiento del sistema, minimizando la latencia de la transmisión de video y mejorando la respuesta del control remoto para una experiencia de usuario fluida y satisfactoria.

•	Documentar detalladamente el proceso de diseño, fabricación, programación, pruebas y optimización del proyecto para facilitar su replicación y comprensión por parte de otros entusiastas y educadores.
 
4.	Alcance del proyecto
El alcance del proyecto incluye el diseño, construcción y programación de un tanque controlado electrónicamente utilizando componentes impresos en 3D y software Unity. Se espera lograr un prototipo funcional que pueda ser controlado de forma remota a través de Unity, con capacidad de visualización en tiempo real mediante una cámara integrada. El tanque estará equipado con diversos componentes electrónicos, como servomotores, motores DC, un LED de alta luminosidad y sensores necesarios para su operación.

4.1	Limitaciones


•	Limitación de tiempo: El tiempo disponible para la realización del proyecto puede ser limitado, lo que puede afectar en cuanto a la profundidad de las pruebas y la optimización del sistema.

•	Limitación de habilidades técnicas: El equipo de desarrollo puede enfrentar limitaciones en términos de experiencia y conocimientos, lo que podría influir en la complejidad y el alcance de las soluciones implementadas.

4.2	Restricciones

4.2.1.	Restricción de materiales: La fabricación de las piezas del tanque se realizará exclusivamente mediante impresión 3D, lo que limita la selección de materiales disponibles.

4.2.2.	Restricción de tamaño: Las dimensiones del tanque estarán definidas por las capacidades de la impresora 3D utilizada, lo que puede influir en el diseño y la funcionalidad del vehículo.


4.2.3.	Restricción de peso: El tanque deberá mantener un peso adecuado para garantizar su movilidad y estabilidad, lo que puede limitar la cantidad y el tipo de componentes electrónicos que se pueden integrar.

4.2.4.	Restricción de energía: La energía disponible para alimentar los componentes electrónicos del tanque estará limitada, lo que puede influir en el diseño y la eficiencia energética del sistema.



5.	Requisitos Funcionales

5.1.	Controles del tanque:

•	Permitir al usuario controlar el movimiento del tanque utilizando teclado, mouse.

•	Implementar controles intuitivos para el movimiento hacia adelante, hacia atrás, y giros a la izquierda y a la derecha.


5.2.	Sistema de disparo

•	Permitir al usuario disparar proyectiles desde el tanque.

•	Implementar un sistema de puntería para apuntar y disparar a objetivos enemigos o elementos del entorno.


5.3.	Interacción del entorno

•	Permitir al tanque interactuar con el entorno del juego, como obstáculos, terreno y otros objetos.

•	Implementar físicas realistas para la colisión y la interacción del tanque con los elementos del entorno.


5.4.	Combate y Daño

•	Implementar un sistema de combate que registre los impactos de los proyectiles en el tanque y aplique daño correspondiente.

•	Mostrar efectos visuales y de sonido para indicar los impactos y el estado de salud del tanque.




6.	Requisitos No funcionales

6.1.	Rendimiento 
Mantener una tasa de cuadros por segundo (FPS) adecuada para una experiencia de juego fluida en diferentes plataformas y dispositivos.
Optimizar los recursos del juego, como modelos 3D, texturas y efectos visuales, para minimizar el uso de recursos del sistema.
2.- Compatibilidad
Asegurar la compatibilidad del juego con diferentes dispositivos y resoluciones de pantalla.
   - Probar y garantizar que el juego funcione correctamente en diferentes sistemas operativos, como Windows, macOS y dispositivos móviles como Android y IOS.
3.- Usuabilidad 
Diseñar una interfaz de usuario intuitiva y fácil de usar para que los jugadores puedan comprender y controlar el juego sin dificultad.
   - Proporcionar retroalimentación clara al jugador, como indicadores de salud, munición y estado del tanque.
4.- Integración de electrónica  
Integrar componentes electrónicos, como sensores y actuadores, con Unity para el control físico del tanque.
   - Implementar una comunicación efectiva entre Unity y los dispositivos electrónicos para garantizar un funcionamiento adecuado del tanque en el juego.

7.	Tecnologías y Herramientas Utilizadas

7.1	Unity
Unity servirá como el entorno de desarrollo principal para la creación del software de control del tanque. Se utilizará para programar los comportamientos del tanque y crear la simulación del entorno virtual en el que operará el vehículo. Se aprovecharán las capacidades de Unity para la renderización 3D, la física de simulación y la gestión de activos multimedia.
7.2	Arduino Wifi (ESP32)
El ESP32, un microcontrolador de bajo consumo de energía con conectividad WiFi y Bluetooth, será utilizado como un módulo de comunicación inalámbrica para el tanque. Se programará para establecer una conexión WiFi con el software Unity, permitiendo el control remoto del tanque y la transmisión de datos de telemetría en tiempo real.
7.3	Motores DC
Se utilizarán motores de corriente continua (DC) para la propulsión del tanque. Estos motores proporcionarán el movimiento necesario para desplazar el vehículo en diferentes direcciones, como hacia adelante, hacia atrás y giros. Se integrarán controladores de motores para la gestión de la velocidad y la dirección de cada motor.


7.4	Servomotores
Los servomotores serán empleados para controlar movimientos específicos del tanque con precisión. Se utilizarán para la orientación de la cámara, permitiendo ajustes de panorámica y elevación para obtener diferentes perspectivas del entorno. También se utilizarán para la manipulación de componentes adicionales, como el lanzador de balas, proporcionando control de posición y fuerza.
7.5	Cámara para visualizar el entorno
Se integrará una cámara de video al tanque para la visualización en tiempo real del entorno circundante desde la perspectiva del vehículo. Esta cámara estará montada en una posición estratégica para ofrecer una vista amplia y clara del entorno. Se utilizarán protocolos de comunicación adecuados para la transmisión de video desde la cámara al software Unity.
7.6	Impresora 3D
La impresora 3D será utilizada para la fabricación de las piezas estructurales del tanque. Se imprimirán las diferentes partes del vehículo, como el cuerpo, los costados, la tapa y los soportes, utilizando materiales plásticos resistentes y duraderos. Se emplearán técnicas de modelado y diseño asistido por computadora (CAD) para crear los archivos de diseño necesarios para la impresión 3D.
