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

8.	Arquitectura del sistema

8.1	Descripción de la integración entre Unity y Arduino 

Para la integración de Unity con Arduino, utilizamos diferentes programas y librerías, primero, usamos Visual Studio para crear una clase llamada conectionArduino.cs, con la finalidad de añadir ahí la conexión que tendrá con el modulo wifi ESP32.
Dentro de la clase, añadimos una un client de tipo TcpCliente, para la conexión con el módulo, después un stream de tipo NetworkStream para enviar y recibir los datos; teniendo esto, pasamos a crear un método Connect, que recibe como parámetros un host (aquí se coloca el nombre del host al que se conectará el cliente TCP)  y un port (aquí se coloca el número del puerto al que el host se conectará el cliente).
Seguimos añadiendo un método llamada SendData, el cual servirá para enviar los datos al módulo ESP32, este método recibe como parámetro data, que es en donde se colocarán los datos para enviarlos al ESP32.
Por último tenemos un método llamado CloseConnection, este método servirá para cerrar la conexión con el módulo ESP32.

using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using System.Net.Sockets;
using System.Text;

/// <summary>
/// Clase conectionArduino para manejar la conexión con el módulo WiFi ESP8266.
/// </summary>
public class conectionArduino
{
    // Cliente TCP para la conexión con el módulo WiFi ESP8266
    private TcpClient client;
    // Flujo de red para enviar y recibir datos
    private NetworkStream stream;
    /// <summary>
    /// Método Connect para establecer la conexión con el módulo WiFi ESP8266.
    /// </summary>
    /// <param name="host">El nombre del host al que se conectará el cliente TCP.</param>
    /// <param name="port">El número de puerto en el host al que se conectará el cliente TCP.</param>
    public void Connect(string host, int port)
    {
        client = new TcpClient(host, port);
        stream = client.GetStream();
    }
    /// <summary>
    /// Método SendData para enviar datos al módulo WiFi ESP8266.
    /// </summary>
    /// <param name="data">Los datos que se enviarán al módulo WiFi ESP8266.</param>
    public void SendData(string data)
    {
        if (client != null)
        {
            byte[] bytes = Encoding.ASCII.GetBytes(data);
            stream.Write(bytes, 0, bytes.Length);
        }
    }
    /// <summary>
    /// Método CloseConnection para cerrar la conexión con el módulo WiFi ESP8266.
    /// </summary>
    public void CloseConnection()
    {
        stream.Close();
        client.Close();
    }
}

8.2	Diagrama de la arquitectura del sistema

9.	Planificación y Cronograma 
En esta etapa, se establecerán los objetivos, las tareas y el calendario del proyecto. Se detallarán las actividades necesarias para completar cada fase, desde el diseño del modelo 3D hasta las pruebas finales del tanque. Se asignarán responsables para cada tarea y se definirán hitos clave para monitorear el progreso. Además, se crearán cronogramas detallados que incluirán fechas de inicio y finalización para cada tarea, permitiendo una gestión eficiente del tiempo y recursos. Esta planificación minuciosa asegurará que el proyecto se mantenga en curso y se cumplan los plazos establecidos.

9.1	Etapas del Proyecto
1.- Diseño del tanque 
El diseño del tanque es una etapa crucial en el proceso de desarrollo de un tanque robótico, ya que establece las bases para su construcción y funcionamiento:

*Definición de requisitos: Antes de comenzar con el diseño, es importante definir claramente los requisitos y objetivos del tanque. Esto incluye determinar su tamaño, peso, velocidad, capacidad de carga, tipo de terreno sobre el que operará, duración de la batería, entre otros. Estos requisitos servirán como guía durante todo el proceso de diseño.

*Diseño conceptual: Con base en los requisitos establecidos y la investigación realizada, se puede comenzar a desarrollar un diseño conceptual del tanque. Esto puede incluir bocetos, diagramas y modelos 3D que representen la apariencia general y la disposición de los componentes principales, como motores, ruedas, chasis, compartimentos de batería, etc.

*Selección de materiales y componentes: Una vez que se tiene un diseño conceptual, se deben seleccionar los materiales y componentes adecuados para su construcción. Esto incluye materiales estructurales para el chasis, ruedas y orugas, motores, baterías, sensores, placas Arduino, etc. Es importante tener en cuenta la calidad, resistencia y compatibilidad de los materiales y componentes seleccionados.

2.- Impresión de las piezas en 3D
* Preparación del Modelo 3D:
Busqueda del tanque: Se buscara un prototipo ya diseñado con las carcateristicas que necesitemos.
Formato de Exportación: Exporta en formatos STL u OBJ.
Escalado: Verifica que las dimensiones estén correctamente escaladas.

* Preparación para la Impresión:
Software de Corte: Importa los archivos en el software de corte (Cura) y ajusta parámetros como resolución y relleno.
Ajustes de Material: Configura la temperatura de la boquilla y cama según el material.

* Proceso de Impresión:
Calibración: Asegúrate de que la impresora esté bien calibrada y que la cama esté nivelada.
Inicio de la Impresión: Monitorea las primeras capas para asegurar la adherencia correcta.
Supervisión Continua: Revisa periódicamente para detectar problemas como desplazamientos de capa o obstrucciones.

* Post-Procesamiento:
Retiro de Soportes: Quita los soportes con cuidado utilizando herramientas adecuadas.
Lijado y Acabado: Lija las superficies y aplica masilla si es necesario para un mejor acabado.
Montaje: Ensambla las piezas utilizando adhesivos si es necesario.

* Validación del Ensamblaje
Pruebas Funcionales: Asegúrate de que las piezas ensambladas funcionen correctamente.
Ajustes Finales: Realiza los ajustes necesarios para corregir problemas detectados.

3.- Programación de unity

4.- Calibración de la SP32

5.- Armado de las orugas y pruebas con motores (solo circuitos con corriente):
* Ensamblaje de las Orugas
Montaje de Componentes: Ensambla las orugas y los componentes mecánicos del sistema de tracción del tanque.
Verificación de Ajustes: Asegúrate de que las orugas estén correctamente alineadas y ajustadas.
* Instalación de Motores
Montaje de Motores: Instala los motores en su posición y conéctalos a la circuitería de control.
Conexión Eléctrica: Realiza las conexiones eléctricas necesarias, asegurando que estén firmes y seguras.
* Pruebas de Movimiento
Pruebas Iniciales: Realiza pruebas de movimiento básicas para asegurar que las orugas se muevan correctamente.
Monitorización de Corriente: Monitorea el consumo de corriente y la temperatura de los motores durante las pruebas.
* Ajustes y Mantenimiento
Ajustes Físicos: Realiza ajustes físicos necesarios en las orugas o motores para mejorar el rendimiento.
Revisión de Circuitos: Verifica que todos los circuitos estén funcionando correctamente y sin sobrecargas.

6.- Implementación Arduino
La implementación de Arduino es importante en el proceso de desarrollo de un tanque robótico, ya que Arduino es la plataforma de hardware que controlará los distintos componentes del tanque, como motores, sensores, luces, etc. Aquí hay algunos aspectos clave a considerar en este proceso:

*Selección de componentes: Antes de comenzar con la implementación, es importante seleccionar los componentes que se utilizarán y asegurarse de que sean compatibles con Arduino. Esto incluye motores, sensores de proximidad, sensores de línea, módulos de comunicación, etc.

*Diseño del circuito: Una vez seleccionados los componentes, se debe diseñar el circuito eléctrico que conectará estos componentes a la placa Arduino. Esto puede implicar el uso de placas de expansión (shields), breadboards y cables para hacer las conexiones necesarias.

*Desarrollo del código: El siguiente paso es escribir el código necesario para controlar los componentes del tanque. Esto puede incluir la configuración de pines, la lectura de sensores, el control de motores, la comunicación con otros dispositivos, etc. Es importante desarrollar un código limpio y modular que sea fácil de entender y mantener.

*Pruebas y depuración: Una vez que se ha escrito el código, se deben realizar pruebas exhaustivas para asegurarse de que el tanque funcione correctamente en diferentes situaciones y condiciones. Durante estas pruebas, es posible que surjan errores o problemas que requieran depuración y ajustes en el código.

*Optimización del código: Una vez que el tanque esté funcionando correctamente, se puede realizar una optimización del código para mejorar su rendimiento y eficiencia. Esto puede incluir la reducción de la cantidad de memoria utilizada, la optimización de algoritmos y la eliminación de código redundante.

*Documentación: Por último, es importante documentar todo el proceso de implementación Arduino, incluyendo el diseño del circuito, el código desarrollado, las pruebas realizadas y cualquier problema encontrado durante el proceso. Esta documentación será útil para futuras referencias y para facilitar la colaboración con otros miembros del equipo.
7.- Alambrado de componentes fuera del prototipo
8.- Prueba de módulos:
* Pruebas Individuales:
Módulos Electrónicos: Prueba cada componente electrónico individualmente (motores, sensores, SP32) para asegurar su correcto funcionamiento.
Firmware Básico: Carga firmware de prueba en el SP32 para verificar la comunicación con cada módulo (p.ej., lectura de sensores, control de motores).

* Integración Parcial:
Sub-sistemas: Integra pequeños grupos de componentes para probar la interacción entre ellos. Por ejemplo, prueba el control de los motores con los sensores de posición.
Diagnóstico: Usa herramientas de diagnóstico y monitoreo para evaluar el rendimiento de cada módulo y su integración.

* Ajustes y Correcciones:
Depuración: Identificar y corrigir cualquier fallo en el funcionamiento de los módulos. Realiza ajustes en el hardware o firmware según sea necesario.
Optimización: Mejora el rendimiento ajustando parámetros y calibraciones.

9.- Pintura del prototipo

10.- Armado del tanque 

11.- Pruebas y depuración finales

12.- Presupuestos y administración de logística

9.2 Actividades por Etapa del Proyecto del Tanque

**1. Planificación y Cronograma**
- Definir objetivos y alcance del proyecto
- Asignar roles y responsabilidades
- Desarrollar cronogramas y hitos clave

**2. Diseño del Modelo 3D**
- Creación del diseño inicial del tanque
- Optimización y división del modelo en piezas imprimibles
- Verificación y ajustes de dimensiones

**3. Impresión de las Piezas en 3D**
- Preparación de archivos para impresión (STL/OBJ)
- Configuración de parámetros de impresión
- Impresión y post-procesamiento de piezas

**4. Programación en Unity**
- Configuración del proyecto en Unity
- Importación y configuración del modelo 3D
- Implementación de física, controles y lógica del tanque

**5. Calibración del SP32**
- Instalación y configuración del entorno de desarrollo
- Programación del firmware del SP32
- Calibración y pruebas de sensores y actuadores

**6. Armado de las Orugas y Pruebas con Motores**
- Ensamblaje de orugas y sistema de tracción
- Instalación y conexión de motores
- Pruebas de movimiento y ajustes de hardware

**7. Alambrado de Componentes Fuera del Prototipo**
- Diseño y construcción del circuito en protoboard
- Conexión y pruebas iniciales de componentes electrónicos
- Verificación de conexiones y continuidad

**8. Prueba de Módulos**
- Pruebas individuales de componentes (motores, sensores, SP32)
- Integración y pruebas parciales de sub-sistemas
- Depuración y optimización de módulos

**9. Pintura del Prototipo**
- Preparación de superficies (limpieza y lijado)
- Aplicación de imprimación y capas de pintura
- Detalles y acabados finales

**10. Armado del Tanque**
- Ensamblaje completo del tanque
- Instalación final de componentes electrónicos y mecánicos
- Verificación de alineación y funcionamiento

**11. Pruebas y Depuración Finales**
- Pruebas funcionales completas en entorno controlado
- Identificación y corrección de errores
- Validación final de todas las funciones

**12. Presupuestos y Administración de Logística**
- Estimación y seguimiento de costos
- Gestión de proveedores y adquisición de materiales
- Coordinación logística y planificación financiera

9.3 Recursos Necesarios del Proyecto del Tanque

**Materiales:**
- Filamento para impresión 3D (PLA, ABS)
- Pintura, imprimación y sellador
- Componentes electrónicos (SP32, motores, sensores, cables)
- Adhesivos y fijaciones (tornillos, bridas, clips)

**Herramientas:**
- Impresora 3D
- Software de diseño 3D (Blender, Tinkercad)
- Herramientas de soldadura y prototipado (soldadores, protoboard)
- Equipos de medición y prueba (multímetro, osciloscopio)

**Software:**
- Unity 3D y Visual Studio
- IDE para SP32 (Arduino IDE, PlatformIO)
- Software de corte para impresión 3D (Cura, PrusaSlicer)

**Recursos Humanos:**
- Diseñadores 3D
- Desarrolladores de software y firmware
- Ingenieros electrónicos
- Técnicos en prototipado y ensamblaje

9.4 Cronograma de Ejecución del Proyecto del Tanque

**Semana 1-2: Planificación y Cronograma**
- Definición de objetivos y alcance
- Asignación de roles y responsabilidades
- Desarrollo del cronograma detallado

**Semana 3-5: Diseño del Modelo 3D**
- Creación y optimización del modelo 3D
- División del modelo en piezas imprimibles
- Verificación y ajustes de dimensiones

**Semana 6-8: Impresión de las Piezas en 3D**
- Preparación y configuración de archivos para impresión
- Impresión de piezas y post-procesamiento

**Semana 9-12: Programación en Unity**
- Configuración y desarrollo en Unity
- Importación y configuración del modelo 3D
- Implementación de física y controles

**Semana 13-15: Calibración del SP32**
- Instalación y programación del firmware
- Calibración y pruebas de sensores y actuadores

**Semana 16-18: Armado de las Orugas y Pruebas con Motores**
- Ensamblaje de orugas y sistema de tracción
- Instalación y pruebas de motores

**Semana 19-21: Alambrado de Componentes Fuera del Prototipo**
- Diseño y construcción del circuito en protoboard
- Conexión y pruebas de componentes

**Semana 22-24: Prueba de Módulos**
- Pruebas individuales y parciales de componentes
- Integración y optimización de módulos

**Semana 25-27: Pintura del Prototipo**
- Preparación de superficies y aplicación de imprimación
- Pintura y detalles finales

**Semana 28-30: Armado del Tanque**
- Ensamblaje completo del tanque
- Instalación final de componentes

**Semana 31-33: Pruebas y Depuración Finales**
- Pruebas funcionales completas
- Identificación y corrección de errores

**Semana 34-36: Presupuestos y Administración de Logística**
- Estimación y seguimiento de costos
- Gestión de proveedores y logística

Resumen de Cronograma:

| Actividad                          | Duración | Tiempo Estimado       |
|------------------------------------|----------|-----------------------|
| Planificación y Cronograma         | 2 semanas| Semana 1-2            |
| Diseño del Modelo 3D               | 3 semanas| Semana 3-5            |
| Impresión de las Piezas en 3D      | 3 semanas| Semana 6-8            |
| Programación en Unity              | 4 semanas| Semana 9-12           |
| Calibración del SP32               | 3 semanas| Semana 13-15          |
| Armado de Orugas y Pruebas         | 3 semanas| Semana 16-18          |
| Alambrado de Componentes           | 3 semanas| Semana 19-21          |
| Prueba de Módulos                  | 3 semanas| Semana 22-24          |
| Pintura del Prototipo              | 3 semanas| Semana 25-27          |
| Armado del Tanque                  | 3 semanas| Semana 28-30          |
| Pruebas y Depuración Finales       | 3 semanas| Semana 31-33          |
| Presupuestos y Administración      | 3 semanas| Semana 34-36          |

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
