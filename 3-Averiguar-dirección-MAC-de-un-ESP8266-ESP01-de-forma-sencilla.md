[Acceso al repo](https://github.com/fgcoca/Prueba-de-placas-shield-y-sensores-para-Arduino/tree/master/3-Averiguar-direccion-MAC-ESP8266-ESP-01)

# Introducción  
Pretendemos averiguar la dirección fisica o MAC de un dispositivo de conexión WiFi y para ello vamos a seguir unos sencillo pasos, uqe si los ejecutamos en el orden correcto nos darán el resultado esperado.
 
Yo lo voy a hacer sobre una placa Keyestudio UNO, pero el procedimiento puede ser válido para otros modelos de placa.

## Firmware
Antes de conectar nada a nuestra placa vamos a cargar un programa vacío en el IDE de arduino y grabarlo en la placa Keyestudio UNO. 

***
~~~
void setup() {
  // put your setup code here, to run once:
}
void loop() {
  // put your main code here, to run repeatedly:
}
~~~
***
## Conexionado
Ahora procedemos a conectar nuestro ESP8266 ESP01 para poder comunicar nuestro ordenador con el ESP8266. El esquema es el que vemos en la imagen siguiente:

[[https://github.com/fgcoca/Prueba-de-placas-shield-y-sensores-para-Arduino/blob/master/3-Averiguar-direccion-MAC-ESP8266-ESP-01/image/conexiones.png]]  

## Comunicación entre PC y ESP01
Con un programa vacío en nuestra placa Keyestudio UNO y las conexiones descritas en realidad lo que hacemos es usar la placa UNO como un convertidor bidireccional USB a RS232 que nos permite comunicar el ordenador con la placa ESP8266 ESP01.
Abrimos el monitor serie desde el IDE de Arduino y lo configuramos como vemos en la imagen siguiente:

[[https://github.com/fgcoca/Prueba-de-placas-shield-y-sensores-para-Arduino/blob/master/3-Averiguar-direccion-MAC-ESP8266-ESP-01/image/Config-monitor-serie.png]]

Escribimos AT y pulsamos Enter o clicamos en Enviar y el módulo deberá responder OK si todo es correcto. Si la velocidad por defecto del módulo no es de 115200 no responerá y posiblemente se vean caracteres extraños en el monitor serie. En este caso habrá que probar distintas velocidades hasta conseguir que el módulo responda OK al comando AT. El resultado correcto lo vemos en la imagen siguiente:

[[https://github.com/fgcoca/Prueba-de-placas-shield-y-sensores-para-Arduino/blob/master/3-Averiguar-direccion-MAC-ESP8266-ESP-01/image/AT-OK.png]]

## Dirección MAC
El último paso es teclear el comando AT para conseguir la dirección física o MAC del dispositivo conectado. Este comando es el que vemos en la imagen siguiente:

[[https://github.com/fgcoca/Prueba-de-placas-shield-y-sensores-para-Arduino/blob/master/3-Averiguar-direccion-MAC-ESP8266-ESP-01/image/comando-AT.png]]

El comando AT+CIFSR nos devuelve el siguiente resultado:

[[https://github.com/fgcoca/Prueba-de-placas-shield-y-sensores-para-Arduino/blob/master/3-Averiguar-direccion-MAC-ESP8266-ESP-01/image/MAC.png]]
