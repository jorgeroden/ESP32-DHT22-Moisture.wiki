Welcome to the ESP32-DHT22-Moisture wiki!
# Descripción
Montaje para el control del riego para una planta con monitorización de de temperatura, humedad del ambiente y humedad de la tierra con ESP32.

#Materiales:

Placa ESP 32 WEMOS LOLIN 32
Protoboard
* 1 x LED
* 1 x DHT 22
* 1 x SOIL MOISTURE SENSOR

Cuando el sensor de humedad está "seco" se enciende un LED que simula la activación de una electroválvula para iniciar el riego. Cuando la tierra está humeda el LED permanece apagado (no se riega).
Los datos se envían cada 15 segundos a la plataforma Thingspeak para su monitorización. URL: [https://thingspeak.com/channels/1941900](https://thingspeak.com/channels/1941900)

# Programa

https://github.com/jorgeroden/ESP32-DHT22-Moisture/blob/main/irrigation_system.ino

# Esquema eléctrico y tabla de conexiones

ESP32 -> components
--------------------
* D0    -> LED
* D32   -> DHT data pin
* D34   -> Analog output soil moisture sensor

![esquema1](https://user-images.githubusercontent.com/7198454/202787484-e922b0ef-0b00-4bd2-8fa7-e304d6114578.png)
(https://wokwi.com/projects/new/esp32)
# Vídeo del proyecto

[https://www.youtube.com/watch?v=I_y63VFGErQ](https://www.youtube.com/watch?v=I_y63VFGErQ)







