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
Vamos a ver la aplicación analógica y digital del sensor y haremos las pruebas sobre un set preparado con tres grados de turbidez a partir de agua del grifo, turbidez alta y media creadas a partir de la disolución de café en agua. En la figura vemos el aspecto. En los cambios de un vaso a otro se procederá a limpiar el sensor.
[](https://github.com/fgcoca/Prueba-de-placas-shield-y-sensores-para-Arduino/blob/master/1-Sensor-turbidez/vasos.png)

## Lectura básica analógica

## Lectura en Unidades Nefelométricas de turbidez (MNU)

## Lectura digital

 



https://wiki.dfrobot.com/Turbidity_sensor_SKU__SEN0189

https://www.dfrobot.com/product-1394.html

https://www.teachmemicro.com/arduino-turbidity-sensor/
