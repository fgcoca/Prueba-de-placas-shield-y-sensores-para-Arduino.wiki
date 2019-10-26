# Descripción
Se trata del KS0414 Keyestudio Turbidity Sensor V1.0 del que disponemos en su [wiki](https://wiki.keyestudio.com/KS0414_Keyestudio_Turbidity_Sensor_V1.0) de toda la información. El funcionamiento del sensor de turbidez está basado en el efecto Tyndall, el cual describe que la dispersión de la luz proyectada en un líquido con partículas suspendidas será mayor cuanto mayor sea el número de partículas.

El módulo consta de una placa amplificadora y un sensor:

![](https://github.com/fgcoca/Prueba-de-placas-shield-y-sensores-para-Arduino/blob/master/1-Sensor-turbidez/sensor.png)

Tiene un rango de detección de entre 0% y 3.5% (0 y 4550 NTU), con un margen de error de ±0.5%. La turbidez se mide en Unidades Nefelométricas de turbidez, o Nephelometric Turbidity Unit (NTU) y el instrumento usado para su medida es el nefelómetro o turbidímetro.

El sensor dispone de dos modos de operación o dos tipos de señal de salida, analógica y digital. En el modo analógico el cálculo de la turbidez del agua se realiza a partir del nivel de tensión medido por el sensor. 
El modo de operación se selecciona mediante un interruptor deslizante, siendo la posición A la correspondiente al analógico y D el digital. Lógicamente la posición del interruptor determina la patilla a la que debemos conectarlo. La resistencia ajustable de color azul permite ajustar la sensibilidad del sensor.

**Debemos tener muy presente que la parte superior de la sonda no es sumergible.** 

# Especificaciones
  - Tensión de alimentación: 5V DC
  - Consumo: 11mA aproximadamente
  - Rango de detección: 0% a -3.5%（0-4550 NTU）
  - Temperatura de trabajo: -30 ℃~ 80 ℃
  - Temperatura de almacenamiento：-10 ℃ ~ 80 ℃
  - Margen de error: ±0.5%
  - Peso: 18g

# Curvas características
En la imagen vemos dos gráficas que establecen la relación entre la turbidez y la tensión medida por el sensor. La de la derecha es más precisa y además nos da directamente la medida en MNU por lo que será la que usemos en nuestros ejemplos.

![](https://github.com/fgcoca/Prueba-de-placas-shield-y-sensores-para-Arduino/blob/master/1-Sensor-turbidez/relaciones.png)

# Ejemplos de uso del sensor
Vamos a ver la aplicación analógica y digital del sensor y haremos las pruebas sobre un set preparado con tres grados de turbidez a partir de agua del grifo, turbidez alta y media creadas a partir de la disolución de café en agua. En la figura vemos el aspecto. 

![](https://github.com/fgcoca/Prueba-de-placas-shield-y-sensores-para-Arduino/blob/master/1-Sensor-turbidez/vasos.png)

## Lectura digital. Calibración
Vamos a realizar la prueba mas sencilla del sensor que nos servirá para su calibración. Se trata de realizar el siguiente programa:

***
/* ----------------------------------------------------------------------------------------------------------  
// Programa...: Lectura-digital.ino   
// Autor......: @fgcoca (octubre-2019)  
// Descripción: Visualización en el LED onboard (pin 13) del ajuste del potenciometro cómo valor digital.  
// ---------------------------------------------------------------------------------------------------------- */  
#define Turbidy_sensor 2 //Conectamos el sensor al pin digital 2  
//Poner el interruptor el posición D  
const int ledPin = 13; //Led onboard  

void setup() {  
  pinMode(ledPin, OUTPUT); //Configuramos pin 13 como salida  
  pinMode(Turbidy_sensor, INPUT); //Configuramos el pin del sensor de turbidez como entrada  
}  
void loop() {  
  if(digitalRead(Turbidy_sensor)==LOW){  //Lectura de la señal del sensor  
    digitalWrite(ledPin, HIGH);  //Si el sensor indica nivel bajo (LOW) encendemos el LED  
  }  
  else{  
    digitalWrite(ledPin, LOW);    //Si el sensor indica nivel alto (HIGH) encendemos el LED  
  }  
}

***
El montaje lo vemos en la imagen siguiente:

![](https://github.com/fgcoca/Prueba-de-placas-shield-y-sensores-para-Arduino/blob/master/1-Sensor-turbidez/Montaje-digital.png)    
Introducimos el sensor en agua limpia (si es agua destilada será más fiable la calibración) y vamos retocando la posición del potenciometro hasta que el diodo LED asociado al pin 13 se encienda o se apague dependiendo de la posición en la que estuviese. Justo en el momento del cambio debemos girarlo muy suavemente hasta que el LED permanezca apagado. Probamos a introducir el sensor en las muestras turbias para comprobar que el el LED se enciende. Esta será la posición de calibrado que comprobaremos en el siguiente ejemplo.    
Puedes [descargar](https://github.com/fgcoca/Prueba-de-placas-shield-y-sensores-para-Arduino/blob/master/1-Sensor-turbidez/Programas/Lectura-digital/Lectura-digital.ino) el archivo **Lectura-digital.ino** si te resulta más cómodo.  

## Lectura básica analógica
El siguiente código escrito en el IDE de Arduino nos permite obtener lecturas básicas del sensor y enviarlas al monitor serie.

***
/* ----------------------------------------------------------------------------------------------------------   
// Programa...: Lectura-basica.ino   
// Autor......: @fgcoca (octubre-2019)  
// Descripción: Visualización del valor de tensión del sensor de turbidez en el terminal serie.  
// ---------------------------------------------------------------------------------------------------------- */  
#define Turbidy_sensor A0   
int TurbidySensorValue = 0;  
float Tension = 0.0;  
void setup() {  
  Serial.begin(9600); // Velocidad de comunicación  
  Serial.println("Prueba de lectura del sensor de turbidez");  
  Serial.println("========================================");  
  Serial.println(" ");  
  Serial.println("Lectura analogica\tTension");   
  Serial.println("-----------------\t-------");  
}  
void loop() {  
  TurbidySensorValue = analogRead(Turbidy_sensor); // Lectura del pin analógico 0  
  Tension = TurbidySensorValue * (5.0 / 1024.0); // Mapeo de la lectura analógica  
  //Envio de valores y textos al terminal serie  
  Serial.print(TurbidySensorValue);   
  Serial.print("\t\t\t");  
  Serial.print(Tension);  
  Serial.println(" V");  
  delay(3000);  
}
***
Puedes [descargar](https://github.com/fgcoca/Prueba-de-placas-shield-y-sensores-para-Arduino/blob/master/1-Sensor-turbidez/Programas/Lectura-basica/Lectura-basica.ino) el archivo **Lectura-basica.ino** si te resulta más cómodo.
El montaje es el de la imagen siguiente:
![](https://github.com/fgcoca/Prueba-de-placas-shield-y-sensores-para-Arduino/blob/master/1-Sensor-turbidez/Montaje-analog.png)  
Los resultados los vemos en la gráfica siguiente:
![](https://github.com/fgcoca/Prueba-de-placas-shield-y-sensores-para-Arduino/blob/master/1-Sensor-turbidez/Lectura-tension.png)  
Observamos como la tensión está en un valor de 4.1 ± 0.3V para el ajuste del potenciometro realizado en el ejercicio anterior. Si hemos realizado el ajuste con agua pura y una temperatura comprendida entre 15 y 40 ºC tenemos un valor de NTU  < 0.5, lo que indica que el ajuste, y por tanto la calibración son correctos. 

## Lectura en Unidades Nefelométricas de turbidez (MNU)



 



https://wiki.dfrobot.com/Turbidity_sensor_SKU__SEN0189

https://www.dfrobot.com/product-1394.html

https://www.teachmemicro.com/arduino-turbidity-sensor/
