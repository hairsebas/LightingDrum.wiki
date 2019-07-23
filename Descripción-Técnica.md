**Sensor Piezoeléctrico **
 
Para la detección de los golpes se usaron sensores piezoeléctricos que generan pequeños voltajes al ser deformados (en este caso al ser golpeados). Si se flexiona mecánicamente el piezoelectrico, este genera una señal eléctrica muy pequeña (del orden de los 60mV), pero proporcional a la flexión producida. Esta característica es el porque se puede utilizar para detectar los golpes sobre el pad. 


**Microcontrolador**
 
Como microcontrolador se utilizo el Arduino UNO, el cual se encarga de recibir las señales análogas de los sensores piezoelectricos y convertirlas a un formato digital para enviarlas a la FPGA. También se encarga de encender las luces LED de los pad's dependiendo las ordenes que reciba de la FPGA.\\
\\
EL controlador también se encarga de reproducir los sonidos de tambor, que están almacenados en una memoria SD y los cuales por medio de un modulo de arduino se logra reproducir en un parlante.

Se usa la biblioteca TMRpcm de Arduino para la reproducción asíncrona de archivos PCM / WAV directamente desde la tarjeta SD, la reproducción es posible gracias a los pines PWM que ofrecen las placas arduino, La ejecución del código se realiza de manera asíncrona lo que permite que el código en el bucle principal se ejecute mientras ocurre la reproducción de audio, lo cual permite disminuir los errores en en la reproduccion de los sonidos y las interrupciones del mismo.


**RTOS**

A nivel de sistema en tiempo real, se implemento la librería FreeRTOS de arduino, donde nos define el trabajo por tareas a los cuales le definimos una determinada prioridad, y el sistema le asigna los recursos necesarios para su correcta ejecución. En est caso se manejan solo dos tareas, la lectura de los sensores y de un botón externo de pausa, que generará un delay en el sistema sin que se pierda información. El botón presenta la mayor prioridad, debido a que en caso de que se genere la orden de pausa, no importa si se están leyendo los sensores y sistema entrara en pausa total.


**FPGA**

Se uso una placa de desarrollo iCEstick la cual proporciona una interfaz programable  para poder implementar comunicación mediante un conector Pmod para que se interconecte con los sensores piezoelectricos de detección de golpes y así poder detectar el momento en que se produzca dicho golpe y determinar : su fue acertado o no y su duración. Como en primera medida las señales de los pads son análogas se hacen pasar primero por el arduino para convertirlas a digital. 

Las rutinas están guardadas en la Raspberry y esta se comunica con la FPGA enviando la rutina y al mismo tiempo esta se comunica con el arduino para la reproducción de las luces y del audio.


**Microprocesador**

Se uso una Raspberry modelo Pi 3 B+. Corresponde al cerebro de nuestro producto, se encarga de ejecutar los diferentes programas necesarios para la lectura de la información proveniente de la FPGA que se comunica con los sensores, el envió de los datos adquiridos para su posterior almacenamiento, comunicación con la pantalla táctil o panel de control para seleccionar los diferentes modos de uso y funcionalidades que desarrollemos.

En la memoria del microprocesador se almacenaran las diferentes canciones y la configuración pertinente de cada nivel de dificultad, esto corresponde a la secuencia de golpes que debe seguir el usuario y al periodo de tiempo que tiene para realizar el golpe.


La pantalla toma valores de configuración y los envia a la Raspberry, la cual analiza la configuración y envía las ordenes al microcontrolador. El arduino ejecuta las ordenes y le va enviando los aciertos a la raspberry, esta envía un mensaje a la pantalla por UART dependiendo a los aciertos o fallos, detallando si la secuencia se ejecuta bien o mal en tiempo real. Cuando se termina la canción,almacena la variable de aciertos y de tiempo en una base de datos, y pregunta al usuario si quiere jugar de nuevo, para reiniciar el proceso.


**Pantalla Táctil**

Para la pantalla se utilizó el programa denominado Nextion, que permite la fácil configuración de la interfaz gráfica por medio de comandos gráficos. Con este programa se programó cada escenario de la pantalla como el inició, dónde se escoge la canción, la dificultad, etc. Estas variables se guardan en la pantalla y luego cuando el usuario da play se envían a la Raspberry que los procesa y comienza a dar ordenes al arduino, por medio de UART.


**Wireless**

A nivel de wireless se desarrolla una app en Android studio, la cual se conecta a la base de datos, y por medio de un código de usuario, este puede hacer consultas y observar los datos de puntaje y fechas en tablas.


**Base de Datos**

Para este proyecto se desarrollo la base de datos en la raspberry, en pocas palabras esta se usa como servidor. 
La misma raspberry hace la actualización de datos a través del puntaje y tiempos que recibe del arduino y esos datosva actualizando la base de datos.//
A la raspberry se le instalo: MariaDB como gestor de bases de datos, Apache como servidor web y Phpmyadmin como administrador de bases. Con estos elementos se logra que la raspberry funcione como punto de acceso para que posteriormente se pueda conectar la app o página web, y así leer los datos. Los datos de puntaje y tiempos se suben a la base desde la propia raspberry a través de un método post de html.//
Con todo esto implementado, se desarrolla una app en Android studio, y se conecta a la base. Desde la app se manda un código del usuario de la batería, su puede hacer una consulta a la base y se muestran los datos de puntaje y fechas en tablas.


**Modelado 3D**

Se realizo un modelo 3D en el programa FreeCAD, de una bateria sencilla con 4 pads y una pantalla táctil. Los pads tienen un diámetro de 8 cm y la tapa una longitud de 28 cm en total, y la caja una altura de 6 cm.
