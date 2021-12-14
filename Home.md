Hola!! 

****COMO CONECTAR ESP32****

https://drive.google.com/file/d/17BGSBVIzkmssaAzZ3qZYw_J1ImD-_PvE/view?usp=sharing

https://drive.google.com/file/d/177VgW0a0qaHwH_22VhjxBvMyDQ1--b5C/view?usp=sharing



****DATOS DE ACCESO****

Para conectar desde Windows

ssh iotserver@138.219.235.16 -p 6543

**Usuario**: iotserver

**Contraseña**: IOTserver123!

> _**ip**_: 138.219.235.16

> _**ssh:**_ 6543

> _**node-red:**_ 6432

> _**MQTT:**_ 6321

> _**graphana**_: 6321


Datos de Acceso a Graphana


**_Para configurar_**

****Usuario****: admin

****Contraseña****: Sucu123!

**_Para Visualizar_**

****Usuario****: public

****Contraseña****: public



Pasos:
1. Clona el repositorio en donde desees o hacer un fetch total y en lo posible forzado.
2. En el branch master, pasa el código a la ESP32.
3. La primera vez la placa arrancará en modo AP por lo que podrás conectarte a ella por medio de WiFi.
 * Encontrarás la red AP del ESP32 como AP-IOT y la contraseña será iotserver.
 * Una vez conectado, podrás acceder a la pagina de la ESP32 desde cualquier navegador en la ip 192.168.4.1
 * En la web solo podrás configurar un WiFi donde conectarte.
 * Una vez lo hagas la placa se reiniciará. Tendrás que repetir el proceso si por alguna razón no logra conectarse al wifi.
4. Ahora la placa inicia en modo Station.
5. Opcionalmente puedes ver en el monitor serial la ip (en un futuro se puede implementar que la misma sea reproducida por audio a través del ESP32).
6. Opcionalmente puedes ver tu router la ip del ESP32.
7. Tras conectarte a través de la IP local al ESP32 podrás configurar los distintos campos.
8. Configura primero la estación.
9. Configura el broker.
10. COMIENZA A PROBAR EL SENSOR!!! 